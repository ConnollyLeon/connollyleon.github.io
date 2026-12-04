---
layout: post
title: "云原生技术动态：KubeVirt迁移2500台虚拟机、Docker VMM正式GA与OpenShell智能体沙箱"
date: 2026-12-04
author: "云原生观察"
source: "https://www.cncf.io/blog/2026/12/03/rebuilding-2500-vm-test-lab-on-kubevirt/"
categories:
  - cloud-native
tags:
  - kubevirt
  - docker
  - kubernetes
  - ai-agents
  - platform-engineering
---

# 云原生技术动态：KubeVirt迁移2500台虚拟机、Docker VMM正式GA与OpenShell智能体沙箱

12月初的云原生新闻从三个层面回答同一个问题：如何把平台底层做得更可控。CNCF社区用KubeVirt与Metal3把约2500台测试虚拟机从vSphere迁到Kubernetes，且不改变既有测试流程；Docker VMM在Docker Desktop 4.101正式GA，把不再使用的内存归还主机；进入CNCF Sandbox的OpenShell则为不可信的AI智能体提供策略强制边界。

## 主要新闻

### CNCF：用KubeVirt迁移2500台VM且不改变IPMI流程

CNCF博客12月3日刊发KubeVirtBMC维护者的案例。一家未具名的大型工程组织把约10个团队自有的vSphere集群、约300台主机和约2500台测试VM整合到Kubernetes上，目标是让测试VM与云原生工作负载运行在同一平台。关键约束是原有部署与端到端测试通过IPMI把测试机当作物理服务器管理，因此迁移不能只搬虚拟机和磁盘，还必须保留带外管理路径。

原环境用VirtualBMC把IPMI命令翻译成vCenter操作，Metal3（Ironic）通过BareMetalHost资源对VM执行开关机和设置启动设备。迁移后由KubeVirtBMC为每台VM提供虚拟BMC，Metal3继续通过IPMI lanplus向623端口发命令，virtbmc Pod再把命令转成KubeVirt API调用。磁盘由CDI以DataVolume导入，Forklift负责从vSphere迁移，证书由cert-manager签发，两个Helm chart完成安装。

迁移采用原地、分批方式，而不是一次性切换：先把第一批主机移出vSphere以引导Kubernetes，每批验收后释放更多主机加入集群。验收标准是Metal3能像操作原vSphere VM一样，通过新端点完成power status、power off、power on、power reset和bootdev pxe等命令。最终测试套件没有改动，BMC则从主机脚本变成了可由kubectl或GitOps创建、审计和删除的Kubernetes资源。

**Source:** [Rebuilding a 2,500-VM test lab on KubeVirt: Keeping IPMI provisioning with KubeVirtBMC](https://www.cncf.io/blog/2026/12/03/rebuilding-2500-vm-test-lab-on-kubevirt/)

### Docker VMM正式GA：常见任务约快一倍，内存可回收

Docker于12月1日宣布Docker VMM正式GA，随Docker Desktop 4.101提供给macOS（Apple silicon）、Windows（x86_64）和Linux（需Docker Desktop 4.98以上及KVM访问）。Docker称常见真实任务约快一倍，容器结束后VM占用的内存会自动归还主机。新安装会逐步默认使用Docker VMM，已有用户保持当前后端不变，也可手动切换，Apple Virtualization、WSL 2、Hyper-V和QEMU仍受支持。

Docker VMM是Docker自建的虚拟化层，不再依赖第三方VMM，因此可以针对容器工作负载调优文件共享、磁盘和内存。官方基准显示，在Mac上首次搜索大型代码库比Apple Virtualization快2.6倍，第二次git worktree检出快2.2倍；在Windows上首次搜索比WSL 2快19.5倍、比Hyper-V快7.0倍，worktree检出分别快6.8倍和3.7倍。Windows上它试图同时提供WSL 2的内存回收行为和Hyper-V的隔离边界。

使用门槛是给Docker VM至少分配4GB内存。已有容器不会因切换被删除，但不同VMM使用各自磁盘镜像，切换后原容器不可见，切回即可恢复。对经常运行大型镜像构建、带数据库的测试套件或本地Kubernetes集群的开发者而言，内存回收比单纯的启动速度更实际。

**Source:** [Announcing Docker VMM GA](https://www.docker.com/blog/announcing-docker-vmm-ga/)

### OpenShell：把AI智能体的安全边界放进基础设施

CNCF 12月1日刊文介绍OpenShell。该项目由NVIDIA在2026年3月GTC发布，Red Hat为创始贡献者，Docker、GitHub、SAP、Google和Dell等参与，9月26日以Sandbox级别进入CNCF。它的核心原则是安全控制应属于智能体运行的基础设施，而不是依赖模型或提示词自我约束。

OpenShell由Gateway、Agent Sandbox和Supervisor三部分组成。智能体在隔离沙箱中运行，被视为不可信代码，没有直接外部网络访问；Supervisor位于可信侧，按二进制、目标、方法和路径检查每个出站请求，代理凭据并只向获批端点注入真实密钥。内核层限制文件访问和系统调用，Gateway负责沙箱生命周期、身份认证和策略分发。Policy Prover使用形式化验证检查策略变更是否超出既定权限边界，最终批准权保留在人工操作员手中。

OpenShell采用Cedar策略语言，可运行Claude Code、Codex、GitHub Copilot CLI、OpenClaw和OpenCode等智能体框架，并通过基础设施驱动接入Kubernetes、VM、Docker或机密计算环境。项目目前为v0.1.x预发布版本，强调默认拒绝、可审计和策略热更新，而不是替代Agent Sandbox或Kyverno等既有控制。

**Source:** [Building secure AI agent infrastructure with OpenShell](https://www.cncf.io/blog/2026/12/01/building-secure-ai-agent-infrastructure-with-openshell/)

## 分析

这三条新闻看似分散，实际都指向平台工程最“无聊”却最决定成败的部分：控制面是否统一、资源是否可回收、权限是否可验证。KubeVirt案例的价值不在于“VM也能跑在Kubernetes上”这个早已成立的命题，而在于它暴露了迁移中最容易被低估的依赖——带外管理和测试保真度。团队真正迁移的是BMC端点、启动顺序、电源状态和验收脚本，而不是磁盘文件。把BMC变成Kubernetes资源后，审计、复制和权限管理都能复用GitOps流程，这对受监管行业尤其重要。

Docker VMM则提醒我们，开发者体验也是平台成本的一部分。AI辅助编码、本地Kubernetes和大型单体仓库让桌面虚拟机的内存与文件I/O成为日常瓶颈。Docker选择自研VMM，意味着它可以在文件共享、内存气球和磁盘格式上针对容器做取舍，而不受第三方后端路线图约束。代价是平台矩阵更复杂：不同操作系统、不同CPU架构、不同后端之间的行为差异需要文档和测试来兜底。企业在制定开发环境标准时，应把VMM后端纳入版本基线和故障排查手册。

OpenShell代表另一条正在加速的战线：智能体安全从“提示词约束”转向“基础设施强制”。当智能体能执行shell、安装软件包、读取文件并持有凭据时，它本质上就是持有真实权限的不可信代码。把策略执行放在沙箱外、用形式化验证约束策略变更、把每次允许与拒绝写入审计日志，这些做法与零信任和策略即代码一脉相承。但项目仍处于0.1.x，策略生命周期、凭据轮换、多租户隔离和大规模运维经验都需要时间验证。企业应先在高风险、低权限的只读场景试点，再逐步扩展到可写操作。

把三条线放在一起看，云原生的边界正在从“容器编排”扩展到“虚拟机、开发环境和AI智能体”三类异构工作负载。平台团队需要统一身份、策略、可观测性和供应链安全，而不是为每类负载再建一套孤岛。接下来值得观察：KubeVirt在大规模VM场景下的存储与实时迁移表现，Docker VMM在Linux和Windows企业镜像中的采用率，以及OpenShell能否与Cedar、Kyverno、OpenFGA等策略生态形成稳定的标准组合。

## 结论

当天的云原生新闻说明，成熟平台的竞争力体现在三件基础能力上：异构负载能否用同一控制面管理，资源能否按需归还，智能体权限能否被基础设施强制执行。企业在引入新工具前，应先梳理带外管理、开发环境基线、凭据与策略审计链路，否则迁移和自动化只会把隐藏依赖放大成新的运维风险。
