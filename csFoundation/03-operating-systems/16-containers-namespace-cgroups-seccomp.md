---
title: 7.4 容器与沙箱隔离基石（Namespace、Cgroups、Seccomp）
domain: 03-操作系统
priority: P1
status: 已理解 / 待复习
tags: [containers, namespace, cgroups, seccomp, sandbox, coding-agent, firecracker, gvisor]
updated: 2026-12-04
verified: false
quiz_result: 完成第 7 章学习，标为已理解/待复习
---

# 7.4 容器与沙箱隔离基石（Namespace、Cgroups、Seccomp）

> **一句话定位**：理解 Linux 容器与 Coding Agent 沙箱如何通过 Namespace（视图隔离）、Cgroups（资源配额）与 Seccomp（系统调用过滤）协同构建基础安全边界，以及共享内核沙箱的局限性。

## 1. 三大内核基石的职责边界

| 机制 | 核心职责 | 关键细节与常见误区 |
| :--- | :--- | :--- |
| **Namespace** | **资源视图隔离**（让进程以为自己独占系统） | 常见类型：**PID**（进程号视图）、**NET**（网卡/端口/路由表）、**MNT**（文件系统挂载点）、**USER**（UID/GID 映射）、**IPC**（信号量/共享内存）、**UTS**（主机名）、**CGROUP**、**TIME**。<br>**边界**：**不能将 Namespace 描述为资源用量限制机制**。 |
| **Cgroups** | **资源计量与用量限制** | 核心控制项：CPU（如 `cpu.max`）、Memory（如 `memory.max`）、进程数量（`pids.max`）。<br>**边界**：CPU quota 是**时间配额限制，不等于永久绑定某个物理 CPU 核心**；进程/线程数达到 `pids.max` 限制后，创建新进程/线程可能失败并返回 **`EAGAIN`**。 |
| **Seccomp** | **Linux 系统调用（Syscall）过滤** | 可依据系统调用编号及其参数设置过滤策略（如禁用 `mount()`、`ptrace()`、`reboot()` 等高危系统调用）。<br>**边界**：**不能将 Seccomp 误解为文件系统隔离、网络隔离或资源用量限制的替代品**。 |

## 2. Coding Agent 沙箱的风险控制组合
在 Coding Agent 执行模型生成的不可信代码或 Shell 命令时，三者协同分工：

| 沙箱风险或需求 | 对应机制 |
| :--- | :--- |
| 隔离进程树与网络端口视图（防看到宿主机进程/内网接口） | **Namespace**（PID / NET / MNT 等） |
| 限制 CPU 时间配额（防死循环打满宿主机） | **Cgroups**（`cpu.max`） |
| 限制内存用量（防内存泄漏/恶意分配拖垮宿主机） | **Cgroups**（`memory.max`） |
| 限制进程/线程数量（防 Fork 炸弹） | **Cgroups**（`pids.max`） |
| 禁止危险系统调用（缩小内核攻击面） | **Seccomp** |

## 3. 纵深防御与沙箱安全边界
- **补充系统级防护措施**：
  - **Linux Capabilities**（精细化拆分 `root` 特权，丢弃不必要权限）；
  - **AppArmor / SELinux**（强制访问控制 MAC）；
  - **只读根文件系统**（Read-only Rootfs，仅挂载有限可写工作区）；
  - **网络策略**（禁出网或白名单代理，防数据外泄与 SSRF）。
- **核心安全边界**：**`Namespace + Cgroups + Seccomp` 是容器沙箱的基础防护组合，但所有容器仍共享同一个宿主机内核，因此不应将其宣传为绝对安全边界**；对高风险不可信代码执行场景，工程上常进一步采用**微虚拟机或更强隔离运行时**（如 **Firecracker**、**gVisor**）。
