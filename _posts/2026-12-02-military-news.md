---
layout: post
title: "军事应用：自主无人机蜂群、DARPA Albatross与MQ-28对地打击"
date: 2026-12-02
author: "云原生观察"
source: "https://uk.leonardo.com/en/news-and-stories-detail/-/detail/leonardo-advances-sovereign-drone-swarming-capability-through-sovereign-hunter-trials"
categories:
  - military
tags:
  - drone-swarm
  - edge-computing
  - autonomous-systems
  - defense-ai
  - cca
---

# 军事应用：自主无人机蜂群、DARPA Albatross与MQ-28对地打击

12月1日的军事技术新闻集中在自主系统的三个层面：Leonardo在英国完成多平台无人机蜂群试验，DARPA寻求把自主翱翔软件推广到工业无人机以延长航程，Boeing的MQ-28则完成自主对地武器投放。蜂群协同、边缘智能和无人作战飞机的能力正在从演示走向可集成的工程模块。

## 主要新闻

### Leonardo完成Sovereign Hunter蜂群试验，展示边缘智能

Leonardo UK 12月1日宣布，Sovereign Hunter项目完成最新阶段试验，联合Volander、Faculty AI、Applied AGI和Uplift 360等英国中小企业，在真实作战条件下演示自主无人机蜂群任务。试验于夏季在康沃尔Predannack机场的国家无人机中心进行，重点是“边缘智能”：多架自主平台可执行高层指令、相互协作和交接任务，并在没有持续人工控制的情况下适应变化。系统能力包括目标探测识别、自主决策和多平台蜂群协同。Applied AGI的BEACONN机器学习自动目标识别产品与合作伙伴的平台及任务规划软件集成，实现目标检测和地理定位，支持自主任务规划。Leonardo称Sovereign Hunter是英国首个全域分散式自主协同平台蜂群演示，从概念到演示仅用六个月。

**Source:** [Leonardo advances sovereign drone swarming capability through Sovereign Hunter trials](https://uk.leonardo.com/en/news-and-stories-detail/-/detail/leonardo-advances-sovereign-drone-swarming-capability-through-sovereign-hunter-trials)

### DARPA寻求工业伙伴测试Albatross自主翱翔软件

Defense War Room 12月1日报道，DARPA在11月30日公布Albatross自主翱翔项目飞行测试结果，称算法使2米和4米级无人机的航程与续航提升一倍以上，且无需增加传感器。DARPA战略技术办公室于11月18日发布特别通知DARPA-SN-27-04，征集早期接入伙伴把政府拥有的软件集成到私营无人机系统，回复截止12月17日。Albatross包含两部分：离机软件用高空风模型规划航线，机载软件在NVIDIA Jetson计算机和PX4/Pixhawk兼容飞控上运行，利用热气流和山脊升力减少电池消耗。代码存放在政府Git仓库，按Distribution C限制分发，仅限美国政府机构及其承包商访问。RFI要求回应平台集成、源代码反馈和产品转化，且明确这不是招标，不会据此授标。

**Source:** [DARPA Seeks Industry Partners to Test Albatross Soaring Software That More Than Doubled Small Drone Range](https://defensewarroom.com/2026/12/01/darpa-albatross-autonomous-soaring-drones/)

### Boeing MQ-28完成自主对地武器投放

Boeing 12月1日宣布，MQ-28 Ghost Bat协同作战飞机在加利福尼亚Point Mugu成功执行空对地武器交战，距其完成空对空导弹发射不到一年。任务中，MQ-28自主起飞和运行，升空后机动到最佳防区外投放位置以降低模拟威胁暴露，在获得地面控制站Boeing操作员授权后投放GBU-39/B小直径炸弹，命中指定地面目标。Boeing称这验证了MQ-28执行精确打击任务的能力，以及在恶劣环境和天气条件下昼夜攻击目标的自主任务能力。任务亮点包括自主飞行、防区外投放机动和人在回路的交战授权。

**Source:** [MQ-28 air-to-ground strike: Another 'first' in under a year](https://www.boeing.com/features/2026/12/mq-28-air-to-ground-strike-another-first-in-under-a-year)

### DISA扩展印太边缘云，支持本地AI推理

ExecutiveGov 12月1日报道，DISA混合云经纪人Trisha Huffer介绍，联合操作边缘（JOE）云能力使印太地区部队可在本地运行AI模型，而不依赖连接美国本土的链路。报道称DISA正在扩展面向印太部队的边缘云服务，把计算和数据存储推向战术边缘，以降低延迟、提高在有争议网络环境下的可用性。该方向与军方对边缘AI、断连运行和本地数据处理的需求一致。

**Source:** [DISA's Trisha Huffer Details Indo-Pacific Cloud Offerings](https://www.executivegov.com/articles/disa-trish-huffer-edge-sovereign-cloud-indo-pacific)

## 分析

Leonardo的试验说明蜂群能力的关键已从“飞多少架”转向“如何分工与交接”。真正的难点在通信受限、平台异构和目标动态变化时，蜂群能否保持任务连续性。边缘智能把部分决策放在机上，减少对地面站的依赖，但也带来目标识别误判、交战规则嵌入和人为监督如何保留的问题。英国强调主权能力和中小企业协作，反映欧洲在无人系统供应链上追求自主可控。

DARPA Albatross走的是另一条路：不改造机体，而用软件从环境中获取能量。对小型无人机而言，续航是最硬的约束，航程翻倍意味着同样的电池可以覆盖更大区域或执行更久的情监侦任务。政府拥有代码、依托Jetson和PX4/Pixhawk等通用硬件，理论上能降低集成门槛；但Distribution C限制把许多盟友企业排除在外，与“开源工具箱”的表述存在张力。夜间热气流减弱、天气与地形依赖也是实际限制。

MQ-28的进展把自主协同飞机从概念推向武器系统集成。自主飞行和防区外机动降低了飞行员风险，但最终的武器投放仍由地面操作员授权，体现当前“人在回路”的作战伦理与法律框架。对军方而言，真正的评估点不只是命中精度，还包括在电子战、通信中断和复杂空域下的生存性，以及与其他有人机、无人机和指挥系统的互操作。

DISA的边缘云扩展补上了使能层。蜂群、自主飞机和边缘AI都需要在断连或低带宽条件下处理传感器数据、共享态势并执行任务。把云能力推到战术边缘，意味着身份、数据分级、更新和零信任控制必须适应 intermittently connected 环境。接下来值得观察Leonardo蜂群是否进入采办、DARPA是否发布后续招标、MQ-28与CCA项目的整合进度，以及边缘云能否在真实演习中证明韧性。

## 结论

当天的军事新闻显示，自主系统竞争正在从单平台性能转向“蜂群协同、环境取能、武器集成和边缘算力”的组合能力。各国军方需要在提升自主性的同时，明确授权边界、通信降级方案和供应链主权，避免演示能力无法转化为可持续的作战系统。
