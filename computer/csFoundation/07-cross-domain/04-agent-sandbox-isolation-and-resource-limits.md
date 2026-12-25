---
title: X.4 Agent 执行沙箱的底层隔离与资源控制
domain: 07-跨领域综合知识
priority: P1
status: 已理解 / 待复习
tags: [cross-domain, sandbox, namespace, cgroups-v2, seccomp, capabilities, lsm, egress-proxy, ssrf, gvisor, firecracker, kata, hitl]
updated: 2026-12-25
verified: false
quiz_result: 完成 X.4 五个部分及纵深防御边界学习与验收，标为已理解 / 待复习
---

# X.4 Agent 执行沙箱的底层隔离与资源控制

> **一句话定位**：在 Coding Agent / MCP Tool 执行不可信代码的威胁模型下，将 OS 内核隔离五件套、网络 Egress/SSRF 防护、强隔离运行时（gVisor / Firecracker / Kata）与软件工程纵深防御（Ephemeral / 凭据隔离 / HITL + 审计）组合成真正可信的安全边界。

---

## 1. Agent 不可信代码的攻击面

- **威胁模型本质差异**：传统微服务运行的是**开发团队自己编写的可信代码**，主要防御外部畸形输入；而 Coding Agent / Code Interpreter 直接在运行时执行**由 Prompt Injection 或大模型幻觉生成的任意代码与 Shell 命令**。
- **典型攻击面**：
  1. **凭据与敏感信息窃取**：读取环境变量中的 API Key、数据库密码或本地配置文件；
  2. **SSRF 与内网横向探测**：访问内网服务、云厂商 **Metadata API（`169.254.169.254`）** 获取临时宿主机 IAM 凭证；
  3. **资源耗尽型拒绝服务（DoS）**：**Fork Bomb** 耗尽进程数、恶意申请内存触发 OOM、写爆磁盘；
  4. **内核漏洞与容器逃逸**：利用共享内核的系统调用漏洞突破容器边界控制宿主机。

> **核心红线**：**Prompt 约束（如“请勿执行危险命令”）绝对不能替代操作系统与网络层的安全隔离**。

---

## 2. OS 内核隔离基石（五种机制职责边界）

| 机制 | 一句话定位 | 核心能力与关键配置边界 |
| :--- | :---: | :--- |
| **Namespace** | **能看到什么**（视图隔离） | 隔离 `PID`、`MNT`（只读根文件系统 + 有限临时工作区）、`NET`、`USER`（容器内 `root` 映射为宿主机普通非特权 UID）、`IPC`、`UTS`；**严禁挂载敏感宿主机目录与 `docker.sock`**（否则等同把宿主机 root 控制权交给沙箱） |
| **Cgroups v2** | **最多消耗多少**（资源配额） | 控制 `cpu.max`、**`memory.max`**、**`memory.swap.max`**（通常设为 `0` 禁用 Swap）、**`pids.max`**（进程/线程上限，超限创建新进程失败返回 **`EAGAIN`**），以及磁盘空间与 I/O 配额。<br>**边界**：区分 **CPU 配额（时间片配额，不等于永久绑定固定核心）**；区分 **内存限制与磁盘空间限制** |
| **Seccomp** | **能调用什么系统调用** | 按 syscall 编号与参数过滤高危系统调用（如禁用 `mount`、`ptrace`、`kexec_load` 等），缩小内核攻击面。<br>**边界**：**Seccomp 不是文件路径级权限控制** |
| **Linux Capabilities** | **拥有哪些特权** | 将传统 `root` 超级权限拆分为细粒度能力（如 `CAP_SYS_ADMIN`、`CAP_NET_ADMIN` 等），按**最小权限原则**全部丢弃非必要 Capabilities |
| **LSM**（AppArmor / SELinux） | **能访问哪些资源** | 基于强制访问控制（MAC）策略，精细约束文件、路径与内核资源访问权限 |

*(基础机制另见 [7.4 容器与沙箱隔离基石](../03-operating-systems/16-containers-namespace-cgroups-seccomp.md)。)*

---

## 3. 网络层隔离与防数据外泄（Egress & SSRF 防护）

- **默认断网原则（`--network=none`）**：纯本地代码计算、数据转换或单元测试沙箱**不应开放任何网络**。
- **受控出网代理（Egress Proxy）**：确需联网（如安装白名单依赖包、调用受控 API）时，所有流量必须强制经可信 Egress Proxy 出口：
  - **域名白名单** + **DNS 解析结果 IP 校验**，严禁访问**私有网段（RFC 1918）、`loopback`（`127.0.0.0/8`）、`link-local`（`169.254.0.0/16`）与云 Metadata API**；
  - **防 DNS Rebinding**：必须在建立实际 TCP 连接前对解析出的真实 IP 做校验与固定，防止第一次校验合法、实际建连时解析变为内网 IP；
  - **HTTP 重定向重新校验**：对 `301`/`302`/`307` 跳转目标 URL 必须重新走完整白名单与 IP 校验；
  - **速率限制与流量审计**：**TLS 审计需要受控 TLS 终止**（普通透明代理无法直接读取 HTTPS 加密明文载荷）；
  - **DNS 隧道外泄防护**：即使封禁 HTTP 出网，若放行任意外网 DNS 查询，恶意代码仍可通过编码子域名发起 **DNS 隧道外泄数据**，因此也应阻断直连任意外部 DNS。
- **核心边界**：**SSRF 防护绝对不能仅依靠 URL 字符串校验**（易被编码绕过、DNS Rebinding 或 HTTP 重定向击穿）。

---

## 4. 容器共享内核局限与强隔离运行时选型

| 运行时方案 | 核心原理 | 优势 | 代价与适用边界 |
| :--- | :--- | :--- | :--- |
| **普通容器**（Docker / containerd） | 依托宿主机 Namespace + Cgroups + Seccomp 隔离 | **性能损耗极低、启动快、资源密度最高** | **仍然共享宿主机内核**，内核漏洞仍可能引发容器逃逸 |
| **gVisor** | 在用户态运行 **Sentry 内核（Go 实现）**，拦截并代为处理绝大多数 Linux 系统调用 | **大幅减少宿主机内核直接暴露** | 存在一定**系统调用兼容性差异与 I/O 性能代价**；**不是完整 VM** |
| **Firecracker / MicroVM** | 基于 **KVM** 的轻量级 VMM，极简虚拟设备模型，每个沙箱拥有**独立 Guest Kernel** | **虚拟化硬件边界 + 独立内核**，安全性极高，启动快且资源开销远小于传统重型 VM | 相比普通容器仍有一定内存与启动开销 |
| **Kata Containers** | 让标准容器工作负载透明运行在**轻量 VM 隔离边界**中 | 兼顾容器生态与强 VM 隔离；**可使用不同虚拟化后端，Firecracker 不是唯一选择**（如 QEMU / Cloud Hypervisor） | 需宿主机支持嵌套/硬件虚拟化 |

---

## 5. 软件工程纵深防御（Ephemeral、凭据隔离与 HITL）

1. **Ephemeral（短暂无状态沙箱）**：
   - 为**每个任务或会话**按需创建一次性沙箱，执行完成后立即销毁（搭配临时卷与短生命周期），彻底防止跨任务文件/进程污染；
   - 必要 **Checkpoint 保存在沙箱外部**（[X.3 一致性谱系](./03-consistency-spectrum-and-agent-memory.md)），恢复时创建**全新沙箱**并注入经验证的安全状态。
2. **Credential Isolation（凭据不进沙箱）**：
   - 真实 API Key、数据库密码保存在沙箱外部的可信 **Java Gateway / Proxy**，**绝不直接注入沙箱环境变量**；
   - 沙箱或 Agent Runtime 仅持有**短期最小权限 Token**（绑定用户、任务、资源范围、操作权限与有效期）；
   - **Gateway 必须校验 Tool 权限和业务参数**，不能沦为替沙箱无条件转发任意请求的“万能代理”。
3. **HITL + 全链路审计**：
   - 对删除生产数据、上线部署、外发敏感文件等高风险操作引入 **HITL 人工审批**（详见 [4.2 HITL 编排](../06-software-engineering/06-fsm-workflow-dag-and-hitl.md)）；
   - **审批绑定具体操作和参数，且在真正执行前必须重新验证审批内容**（结合 X.3 Tool 幂等防重）；
   - 结合 [7.1 可观测性](../06-software-engineering/10-observability-and-context-propagation.md) 审计用户、任务、命令、Tool、资源、审批人、结果与时间，对文件变更记录 **Diff / Hash**，并严格执行**日志脱敏**避免泄露密钥。
