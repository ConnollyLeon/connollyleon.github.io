---
layout: post
title: "云原生技术动态：Calico漏洞可逃逸至节点root、Ray 2.61默认启用令牌认证与Kubernetes 1.38进入RC"
date: 2026-12-06
author: "云原生观察"
source: "https://kubernetes.stencel.academy/news/2026-12-05/market/"
categories:
  - cloud-native
tags:
  - calico
  - kubernetes
  - security
  - ray
  - cni
---

# 云原生技术动态：Calico漏洞可逃逸至节点root、Ray 2.61默认启用令牌认证与Kubernetes 1.38进入RC

12月4日至5日，云原生领域同时踩下“安全”和“规模”两个油门：Calico的FlexVolume驱动被披露存在可让有建Pod权限者一路拿到节点root的路径穿越漏洞；Ray 2.61把令牌认证改为默认开启；Kubernetes 1.38进入首个RC；而搁置一年多的KEP-4080重新推进，试图把容器层从Kubernetes核心里拆出去。几条线共同指向一个事实——平台的控制面与信任边界正在被重新划定。

## 主要新闻

### Calico FlexVolume路径穿越：从建Pod到节点root

Tigera于12月4日发布CVE-2026-129109，这是Calico FlexVolume驱动中的路径穿越问题，按CVSS 4.0评分为9.4（严重）。该驱动在Linux节点上默认安装，任何能在未启用restricted Pod Security Standard的命名空间中创建Pod的人，都可以以读写方式挂载宿主机目录，包括根文件系统。官方给出的修复版本包括开源Calico 3.32.4或3.33.1及更高版本、Calico Enterprise 3.22.9或3.23.4、Calico Cloud 24.1.2。

同日还披露了两个相关漏洞。CVE-2026-16789（7.0，高危）允许Pod创建者在Calico IPAM与Kubernetes API数据存储同时使用时，通过Pod注解释放并接管其他工作负载的IP地址，开源版在3.32.3修复；CVE-2026-41188（6.0，中危）会在Dikastes策略服务器以`--debug`运行时把请求头中的凭据写入日志，3.31.6修复。企业版与云版的修复版本各不相同，需要逐条核对。若曾把`flexVolumePath`设为`None`后又以自定义路径安装驱动，3.33.1的发布说明要求先驱逐挂载`nodeagent/uds`的Pod，再逐节点手动移除旧驱动。

**Source:** [CVE-2026-129109: Calico FlexVolume driver path traversal](https://cveawg.mitre.org/api/cve/CVE-2026-129109)

### Ray 2.61把令牌认证变成默认行为

Ray 2.61.0于12月5日（UTC）发布，除非显式设置`RAY_AUTH_MODE=disabled`，否则每个集群都会启用令牌认证。没有配置令牌的节点、客户端和Prometheus抓取任务都需要补上令牌，或者明确选择退出。升级顺序也出现了分叉：在KubeRay 1.7.x及更早版本上，RayCluster如果没有`authOptions: {mode: token}`，head节点会启动失败；而KubeRay 1.8.0及以后在`authOptions`未设置时反而会禁用认证，集群能起来，但会保持未认证状态，直到运维显式配置。该版本还停止发布Python 3.10的wheel和镜像。

**Source:** [Ray 2.61.0 release](https://github.com/ray-project/ray/releases/tag/ray-2.61.0)

### Kubernetes 1.38发布首个RC

Kubernetes v1.38.0-rc.0于12月4日发布，按发布计划rc.1在12月9日，正式版定于12月16日。变更日志中几个升级陷阱值得提前检查：Windows kubelet的working-set内存指标改为报告committed memory，读数可能上升，相关仪表盘、告警和基于内存的自动扩缩都需要复核；新的admission webhook拒绝与fail-open指标取代了被弃用的指标；调度器框架的签名变更会影响部分out-of-tree插件；`DRANodeAllocatableResources`背后的alpha状态字段转入beta，使用旧字段的Pod必须重建。

**Source:** [Kubernetes v1.38.0-rc.0 release](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.0)

### KEP-4080重启：把容器从核心里拆出去

12月2日，Sergiusz Urbaniak提交了KEP-4080的完成方案PR，计划建立独立的`k8s.io/generic-controlplane`仓库、约十个PR，并在Kubernetes 1.41完成。需要澄清的是，KEP-4080拆的是kube-apiserver的源码，而不是API：一部分是通用能力（对象存储、命名空间、RBAC、CRD、审计、watch），另一部分是容器相关类型（Pod、Node、Service、Volume）。拆分后可以构建完全没有容器类型的API server，但标准Kubernetes发行版仍同时包含两部分，Pod、Node、Service照旧内建。

Ænix公布的实验把generic control plane用于路由器和工业网关，API资源类型从80降到39，空闲内存从285MB降到203MB，压缩系统镜像从316MB降到233MB；他们还用独立的container module，通过自定义的ResourceDelegation对象把Pod、Node、Service请求代理回核心，官方一致性测试通过461/462项。这说明“核心不含容器、容器作为可插拔模块”在工程上已经跑通，尽管距离产品化仍有距离。

**Source:** [KEP-4080: Kubernetes without containers in its core](https://aenix.io/blog/2026/12/kep-4080-kubernetes-without-containers/)

## 分析

Calico漏洞的危险在于它是一条完整的权限提升链，而不是单点缺陷。创建Pod在很多CI/CD和多租户平台里是开发者的日常权限，并非管理员权限；一旦所在命名空间没有强制restricted PSS，这个“日常权限”就能变成宿主机root。默认安装的FlexVolume驱动与历史兼容性叠加，形成了隐式攻击面。运维应当立即盘点`flexVolumePath`、禁用不需要的FlexVolume、对能创建Pod的ServiceAccount和RBAC做审计，并把restricted PSS当作真正的隔离边界，而不是可选项。CVE-2026-16789的IP接管则说明CNI层的“网络身份”同样可以被伪造，直接影响租户隔离与审计可信度。

Ray默认开启令牌认证，反映AI基础设施正在补上“默认安全”这一课。Ray早期为了易用性在认证上做了妥协，head与dashboard暴露在集群网络内是常见事故源。2.61的破坏性主要来自升级顺序：KubeRay 1.7与1.8的行为相反，运维必须先决定`authOptions`再滚动升级，否则要么head起不来，要么集群静默地保持未认证。对平台团队而言，这意味着RayCluster的GitOps模板要显式声明认证模式，Prometheus抓取配置也要携带令牌，否则监控会在升级后无声失效。

Kubernetes 1.38 RC里的Windows内存指标变化，是典型的“升级即告警”陷阱：committed memory与working set语义不同，基于内存的HPA/VPA可能误判并触发不必要的扩缩。DRA相关字段转beta则提醒我们，GPU与加速器调度仍在快速演进，使用alpha字段的团队需要为重建Pod预留窗口。这些都不是惊天动地的功能，却决定了升级窗口是否平滑。

KEP-4080的意义不在短期功能，而在治理边界。把容器层模块化，可以让Kubernetes API服务于虚拟机、网络设备、工业网关等非容器对象，降低对Linux的绑定，也符合社区常说的“复杂度预算”。但真正困难的不是拆代码，而是让Helm、operator和策略生态在“没有Pod的核心”上继续工作。未来一年值得关注三件事：generic-controlplane仓库能否落地、Pod级checkpoint/restore（KEP-5823）如何与CRI-O的安全收口汇合，以及多模块Pod API是否会带来新的兼容性分裂。

## 结论

本周云原生的关键词是“边界”：Calico对应安全边界，Ray对应认证边界，1.38 RC对应版本边界，KEP-4080对应架构边界。对一线运维而言，最紧急的是打上Calico补丁并理清Ray的升级顺序；对架构师而言，KEP-4080提示我们把“控制面”与“工作负载运行时”分开思考，而不是继续把所有能力塞进同一个二进制。接下来两周，1.38正式版、Calico修复验证和KubeRay兼容性将成为落地重点。
