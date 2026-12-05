---
layout: post
title: "云原生技术动态：CRI-O停止容器级恢复、GKE五分钟左右扩至5000节点与Kubeflow正式毕业"
date: 2026-12-05
author: "云原生观察"
source: "https://www.cncf.io/blog/2026/12/04/cri-o-ended-support-for-container-level-restore/"
categories:
  - cloud-native
tags:
  - cri-o
  - kubernetes
  - gke
  - kubeflow
  - security
---

# 云原生技术动态：CRI-O停止容器级恢复、GKE五分钟左右扩至5000节点与Kubeflow正式毕业

12月4日前后的云原生新闻分别从安全边界、规模弹性和AI工作负载三个方向推进。CRI-O宣布停止支持容器级恢复，理由是这条路径无法强制“只接受可信检查点”并落实目的地的安全策略；GKE把5000节点的自助扩容压缩到五分钟以内；KubeCon北美站则见证Kubeflow从CNCF毕业，以及推理与智能体流量成为Kubernetes上的主流生产负载。

## 主要新闻

### CRI-O停止容器级恢复：检查点不是普通镜像

CRI-O维护者Ayato Tokubi在12月4日的CNCF博客中宣布，所有受支持版本的CRI-O都不再支持容器级恢复（container-level restore）。该功能借助CRIU从保存的进程状态重建单个容器，使应用从检查点继续运行，而不是从头启动。停止支持的原因不是发现CRIU本身的漏洞，而是现有集成路径无法在上游强制“只允许可信检查点输入”，也无法保证恢复后的进程权限符合目的地的安全策略。

文章解释，检查点与普通容器镜像的性质不同。普通镜像只提供文件系统和启动配置，而检查点还包含序列化的执行状态，例如进程内存、寄存器、打开的资源以及安全属性。恢复时，CRI-O可能从检查点重建凭据、Linux capabilities和seccomp状态，而不是应用目标容器请求的securityContext。结果是，一个在Kubernetes配置里看起来受限的工作负载，可能以配置未授权的权限运行。CRI-O已将这一权限错配列入安全公告。

配置项`container_level_enabled`提供三个取值：默认的`checkpoint_only`允许创建检查点但禁用恢复，`none`同时关闭两者，`checkpoint_restore`则启用但不受支持的恢复。该默认值在CRI-O 1.35.9、1.36.6和1.37.0及后续补丁版本中引入；更早的1.35和1.36补丁在CRIU可用时仍默认开启恢复。维护者建议用`crio status config`核对每个节点的实际配置，运营方若手动开启恢复，需自行承担可信输入和权限适配的责任。项目正推进KEP-5823的Pod级检查点与恢复，目标是引入命名空间级资源、独立恢复授权，并校验恢复工作负载与捕获的Pod规格一致。

**Source:** [CRI-O ended support for container-level restore](https://www.cncf.io/blog/2026/12/04/cri-o-ended-support-for-container-level-restore/)

### GKE支持五分钟内自助扩容至5000节点

Google Cloud在12月3日发布博客，宣布GKE客户可以自助把集群扩展到5000个节点，无需提交支持工单，并能在五分钟以内完成。此前要达到这种规模，需要GKE工程团队修改默认配置和隐藏参数，企业跨多个集群管理时很容易拖慢业务。新能力主要面向高性能计算和大型批处理：数据团队早上把集群从基线扩到5000节点，白天处理数据，晚上再缩容。

底层有三项改动。第一是控制平面预测性扩容：GKE的控制平面会依据滚动八天的历史规模窗口动态调整虚拟机规格；对于每天或每周出现的尖峰负载，系统不会把控制平面缩得太小，从而在突发时无需等待逐级扩容。第二是高Pod吞吐默认开启：集群一旦超过1000节点，系统会自动启用更高的Pod吞吐配置，省去人工调整API Server QPS和调度器参数。第三是集群自动扩缩器与节点就绪路径的优化，包括提高单次扩容的节点上限、扩大托管实例组规模、引入快速装箱路径，以及提升cloud-controller-manager等组件的并发度。

Google同时提醒，Pod反亲和性若被用来强制“每节点一个业务Pod”，在大集群里会显著拖慢调度器和自动扩缩器，建议改用资源请求或hostPort等手段。对运行HPC、批处理和AI训练的团队而言，这次更新的意义不只是“能到5000节点”，而是把过去依赖人工豁免的规模门槛变成了产品默认行为。

**Source:** [Fast, self-service GKE scaling to 5,000 nodes](https://cloud.google.com/blog/products/containers-kubernetes/fast-self-service-gke-scaling-to-5000-nodes)

### KubeCon北美站：Kubeflow毕业，推理与智能体成为主流负载

PyTorch基金会12月3日的博客总结了KubeCon + CloudNativeCon北美2026的关键信号。大会开场给出的数字是：过去八个月行业推理流量增长四倍，智能体已占全部推理流量的70%以上。CNCF执行董事Jonathan Bryce称，推理不再只是云原生的“机会”，而是已经变成云原生的生产工作负载。训练、强化学习、推理和智能体都依赖PyTorch基金会托管的项目，而这些项目又都运行在Kubernetes上。

Kubeflow在主题演讲中宣布正式从CNCF毕业，这是基金会最高成熟度级别。项目自2017年启动以来下载量超过5亿次，贡献者接近9000人，子项目覆盖Spark Operator数据处理、Trainer分布式训练与强化学习、Katib超参数优化、Notebooks、Pipelines和Hub模型目录。演讲还强调PyTorch与Kubeflow的协作：TorchElastic进入Kubernetes后成为torchrun的一部分，NVIDIA Run:ai团队则基于Kubeflow Trainer和KAI Scheduler实现带拓扑感知的PyTorchJob gang scheduling。

同一场演讲宣布KubeRay以Sandbox级别加入CNCF，Ray作为Kubernetes内部的作业运行时负责进程调度、协调、数据移动和故障处理；vLLM与llm-d则展示了生产推理的调优细节。Red Hat和Oracle的讲者介绍用KServe缓存编译后的GPU内核，并以签名OCI工件分发，在突发流量测试中把vLLM Pod就绪时间缩短30%至70%。这说明云原生AI的竞争点正从“能否跑起来”转向冷启动、吞吐和成本。

**Source:** [PyTorch Foundation Projects Featured in the Cloud Native AI Stack at KubeCon + CloudNativeCon North America 2026](https://pytorch.org/blog/pytorch-foundation-projects-featured-in-the-cloud-native-ai-stack-at-kubecon-cloudnativecon-north-america-2026/)

## 分析

CRI-O的决定值得放在更大的供应链安全背景中理解。检查点恢复本质上是在“复活”一段已有的进程状态，而不是从一个已知镜像重新构建环境。CRIU的文档明确假设输入镜像可信、机密且未被篡改，但CRI-O此前把检查点当作带特殊注解的普通镜像，通过常规容器创建路径交付，无法证明检查点由谁创建、是否被修改、保存的权限是否被目的地允许。停止支持是一种“缩小可信计算基”的做法：与其在运行时猜测输入是否安全，不如让不受支持的路径退出漏洞响应范围，并把资源集中到带显式授权和策略校验的Pod级设计上。企业应尽快检查节点配置，确认默认的`checkpoint_only`确实生效，而不是只在文档层面假设。

GKE的5000节点能力则说明规模问题正在从“容量”转向“控制面工程”。很多团队并非买不到机器，而是卡在调度队列、API Server限流、节点就绪时间和控制平面规格的连锁瓶颈上。用八天历史窗口预判尖峰、在超过1000节点时自动提高Pod吞吐，本质上是把运维经验编码成默认策略。但这也意味着平台团队需要重新审视反亲和性、镜像拉取、网络地址分配和可观测性采样率等在大规模下会被放大的设计选择。自助扩容降低了门槛，却不会自动消除“扩得快、坏得也快”的风险。

Kubeflow毕业和KubeRay进入CNCF，标志着云原生与AI社区的边界进一步融合。过去企业常把AI平台当作独立栈建设，现在训练、推理和智能体都落在同一套Kubernetes控制面上，身份、策略、GPU调度和可观测性可以复用。但AI负载对冷启动、内核编译、模型加载和网络带宽的要求远高于传统微服务，单纯套用微服务的扩缩容策略往往得不偿失。缓存编译内核、gang scheduling和拓扑感知调度这些“细节”，正在成为平台竞争力的核心。

把三条新闻放在一起看，云原生正在同时向内收紧安全边界、向外扩展规模上限，并向上承接AI工作负载。接下来值得观察：KEP-5823能否形成可用的Pod级恢复标准，其他运行时是否会跟随CRI-O收紧检查点策略，GKE的大规模默认配置在真实企业集群中的稳定性，以及Kubeflow毕业后的治理节奏能否跟上推理流量的增长速度。

## 结论

当天的云原生动态表明，成熟平台的进步不再只体现在新功能数量，而体现在能否守住安全边界、把规模经验产品化，并让AI负载以可预测的成本运行。企业应优先核对CRI-O检查点配置、重审大规模调度约束，并把AI推理的冷启动与资源效率纳入平台基线，而不是等到故障或审计时再补课。
