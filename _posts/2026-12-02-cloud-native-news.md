---
layout: post
title: "云原生技术动态：AI代理沙箱标准、EKS工作负载身份与KubeRay入沙箱"
date: 2026-12-02
author: "云原生观察"
source: "https://www.cncf.io/blog/2026/12/01/building-secure-ai-agent-infrastructure-with-openshell/"
categories:
  - cloud-native
tags:
  - ai-agents
  - kubernetes
  - eks
  - cncf
  - security
---

# 云原生技术动态：AI代理沙箱标准、EKS工作负载身份与KubeRay入沙箱

12月1日前后的云原生新闻集中在同一个命题：当AI代理成为集群里的常规工作负载，平台必须同时提供隔离运行时、可验证身份和分布式算力编排。CNCF的OpenShell把安全控制下沉到基础设施层，AWS为每个工作负载发放SPIFFE身份，KubeRay则把Ray集群纳入CNCF沙箱治理。

## 主要新闻

### CNCF介绍OpenShell：把AI代理安全控制放进基础设施

CNCF博客12月1日刊发NVIDIA工程师Alex Sandu的文章，介绍CNCF沙箱项目OpenShell的架构。该项目的原则是安全控制应属于代理运行的基础设施，而不是依赖代理自我约束。代理运行在不可信的隔离沙箱中，与可信的Supervisor通过受控通道通信；Supervisor执行内核级系统调用限制、按策略检查网络请求、代理凭证并转发被允许的流量，代理本身看不到凭证。Gateway作为控制面负责沙箱生命周期。OpenShell使用OCSF格式输出结构化安全事件，并通过Policy Prover用形式化方法验证策略变更不会超出操作者设定的权限上限。扩展点包括基础设施驱动、Gateway拦截器和Supervisor中间件，已有Canonical LXD、Bedrock Data、1Password和Monad等集成。

**Source:** [Building secure AI agent infrastructure with OpenShell](https://www.cncf.io/blog/2026/12/01/building-secure-ai-agent-infrastructure-with-openshell/)

### Amazon EKS推出代理与工作负载身份预览

AWS于12月1日宣布，Amazon EKS Pod Identity开始支持面向代理和工作负载的身份功能，目前为预览。每个代理或工作负载可获得独立、可验证的身份，并遵循SPIFFE标准；身份不随所使用IAM角色变化而改变，因此可以针对具体工作负载授权并按单一身份审计其行为。AWS仅在EKS验证请求Pod后才签发身份，工作负载获得自动续期的短期JWT和X.509证书，可用于AWS访问控制、工作负载间双向认证以及调用自有或第三方API而无需存储密钥。该功能在除中东（巴林）和中东（阿联酋）外的所有商业区域免费提供。

**Source:** [Amazon EKS announces support for agent and workload identity (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/)

### CNCF接纳KubeRay为沙箱项目

TechGig 12月1日报道，CNCF已接纳KubeRay为沙箱项目，将这一管理Ray集群的Kubernetes Operator纳入基金会治理。KubeRay以Pod方式运行Ray节点，通过RayCluster自定义资源管理生命周期与自动扩缩，RayJob处理批处理任务，RayService管理带Ray Serve部署的在线推理并支持零停机升级。项目可与Kueue、Volcano等调度工具集成，支持分布式训练所需的gang scheduling；Ray暴露Prometheus格式指标，Fluent Bit可收集日志。安全方面支持Ray集群通信的双向TLS和Kubernetes网络策略，自动mTLS在KubeRay 1.7中仍为需显式开启的alpha特性。维护者于11月10日宣布捐赠，沙箱仅是CNCF入门成熟阶段，并不代表生产就绪认证。

**Source:** [CNCF accepts KubeRay as sandbox project for Kubernetes Ray clusters](https://techgig.com/news/software-devops/cncf-accepts-kuberay-as-sandbox-project-for-kubernetes-ray-clusters/136311531)

## 分析

OpenShell代表的是一种架构转向：代理安全不再靠提示词约束或应用层自查，而是通过沙箱、系统调用限制、网络策略和凭证代理构成强制边界。这与容器时代从“可信应用”转向“零信任工作负载”的路径一致。对平台团队而言，真正需要评估的是策略执行点是否在代理控制之外、凭证是否始终不可见、审计事件是否可被现有SIEM消费，而不是新增了哪个CRD。

EKS的工作负载身份补齐了代理规模化的身份短板。此前Pod通常共享节点或服务账户身份，难以区分同一角色下的不同代理，也难以在代理调用外部API时避免长期密钥。SPIFFE身份加短期证书使授权、双向认证和审计可以绑定到具体工作负载，这为多代理系统和跨集群调用提供了更细的信任粒度。企业应关注身份命名规范、证书轮换和与现有IAM策略的映射关系。

KubeRay进入CNCF沙箱说明AI算力编排正在被纳入云原生治理框架。Ray本身解决分布式训练与推理的任务调度，Kubernetes解决资源与生命周期，两者结合后的难点在队列、配额、gang scheduling和故障恢复。沙箱身份意味着项目仍需证明多租户隔离、升级兼容性和生产运维能力。对采用Ray的团队来说，短期价值在于统一调度接口，长期价值在于避免被单一厂商的托管服务锁定。

接下来值得观察三条线能否汇合：代理运行时是否形成可移植的隔离与策略标准，工作负载身份是否在EKS之外被更多平台采用，以及KubeRay能否在CNCF社区中补齐高可用与安全默认值。三者共同决定AI代理能否以可审计、可迁移的方式运行在生产集群中。

## 结论

当天的云原生新闻显示，AI代理正在推动平台工程重画三条边界：运行时隔离、工作负载身份和算力编排。企业不应只追逐新项目名称，而应围绕强制隔离、短期凭证、策略可验证性和跨集群可移植性建立评估清单。
