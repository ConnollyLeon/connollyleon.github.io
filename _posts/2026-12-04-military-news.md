---
layout: post
title: "军事应用：陆军GOAT数据骨干、DISA印太边缘云扩容与空军可穿戴战术计算"
date: 2026-12-04
author: "云原生观察"
source: "https://www.missiledefenseadvocacy.org/alerts/mdaa-alert-the-goat-combat-deployed-data-backbone-efdivcrt-executive-summary-and-transcript/"
categories:
  - military
tags:
  - edge-computing
  - defense-cloud
  - kubernetes
  - data-fabric
  - disa
---

# 军事应用：陆军GOAT数据骨干、DISA印太边缘云扩容与空军可穿戴战术计算

12月1日至2日的军事技术新闻指向同一个方向：把计算和数据推向战场边缘，同时保持与后方的同步能力。美国陆军在国会圆桌会上介绍GOAT开放架构数据骨干在罗马尼亚的部署；DISA计划在2027财年把印太边缘云的GPU能力提升三到十倍；空军特种作战司令部则发布可穿戴战术边缘计算平台的SBIR需求。

## 主要新闻

### 陆军GOAT数据骨干：为北约东翼提供厂商无关的数据底座

导弹防御倡导联盟（MDAA）12月2日发布12月1日第108届虚拟国会圆桌会的摘要与文字记录，主题为“The GOAT: Combat-Deployed Data Backbone EFDI”。MDAA创始人Riki Ellison与美国驻欧非陆军（USAREUR-AF）软件作战军官Benjamin E. Schiff少校讨论了GOAT（Global Open Architecture Transformation）的起源、部署和战略意义。

GOAT是陆军开发的开放架构数据骨干，支持北约“东翼威慑倡议”（EFDI），近期已在罗马尼亚部署。讨论强调从乌克兰战场汲取的经验，尤其是2022年两次反攻如何推动对实时数据共享和厂商无关集成的需求。Ellison把现代作战的基础概括为四层：以MAVEN为代表的指挥控制、云提供商、跨盟友的数据骨干，以及数据采集。他认为云提供商这一层“还没有完全解决”，而GOAT正是第三层的关键。

圆桌会还讨论了GOAT对“金穹”（Golden Dome）导弹防御和更广泛美国国防企业的潜在适用性。核心主张是：如果数据骨干依赖单一厂商或单一国家的技术栈，盟友之间的互操作性、快速升级和供应链韧性都会受限。开放架构的价值在于让不同厂商的传感器、指挥系统和AI应用在同一数据平面上协同。

**Source:** [MDAA Alert: “The GOAT: Combat-Deployed Data Backbone EFDI”](https://www.missiledefenseadvocacy.org/alerts/mdaa-alert-the-goat-combat-deployed-data-backbone-efdivcrt-executive-summary-and-transcript/)

### DISA扩大印太边缘云：JOE的GPU能力将提升三到十倍

ExecutiveGov 12月1日报道，美国国防信息系统局（DISA）J-9混合云解决方案局的混合云经纪人Trisha Huffer介绍了面向印太前沿部队的边缘计算、主权云托管和应用现代化服务。DISA在LinkedIn文章中称，这些能力旨在降低延迟、抵御电子干扰，并支持分散部署的部队。

核心服务是“联合作战边缘”（JOE），专为通信中断、间歇或受限（DDIL）环境设计。DISA作为托管云提供商，负责网络路由、供电、冷却、硬件以及租户边界以内的网络安全；任务伙伴则可在本地运行AI模型和高性能计算工作负载，而不必依赖连接美国本土的链路。通信降级时JOE节点可独立运行，连接恢复后再与通用作战图景双向同步。指挥官可在夏威夷的太平洋司令部总部建立基线工作负载，再把标准配置推送到关岛、日本和韩国的节点。

DISA计划在2027财年把JOE硬件的GPU容量提升三到十倍，以支持边缘AI工作负载。Stratus私有云已在夏威夷提供Impact Level 5和6授权的环境，采用按使用量计费；DCE-Private则增加零信任控制、AI运维和Morpheus控制平面，用于多云管理。上述能力与6月国防部CIO要求把作战司令部IT资产移交DISA的指令相衔接，也与会话中的JWCC统一云市场核心合同（潜在规模约216亿美元）和9.7亿美元VMware Cloud Foundation采购BPA形成配套。

**Source:** [DISA's Trisha Huffer Details Edge, Private Cloud Offerings for Indo-Pacific Forces](https://www.executivegov.com/articles/disa-trisha-huffer-edge-sovereign-cloud-indo-pacific)

### 空军特种作战司令部征集可穿戴战术边缘计算平台

GovTribe 12月2日显示，美国空军特种作战司令部（AFSOC）发布SBIR Direct-to-Phase II预先征集，编号DAF27BX03-DV003，寻求“可穿戴战术边缘计算平台”，集成自主系统与传感器融合，面向多域作战中的操作员和现场人员。响应截止日期为2027年2月3日，属于总小型企业预留，CMMC等级为Level 2（Self），不受ITAR管制。

需求强调未来系统必须与现有特种作战流程和外设集成，并承受AI、VR和XR带来的更高功耗与重量要求。技术领域涵盖电子、人机系统、信息系统和传感器，重点方向包括先进计算与软件、人机接口、任务准备与灾难响应。平台被描述为可扩展的态势感知与通信系统，能与多种态势感知、通信和传感应用对接；商业应用包括急救、灾害响应、执法、公用事业、关键基础设施、能源、交通和工业现场作业。

AFSOC希望通过Phase III合同、OTA项目、作战实验和未来空军现代化计划实现转化。该征集的意义在于把“边缘AI”从车载或固定节点进一步推进到单兵可穿戴形态，同时要求满足军用加固、安全认证和与现有战术外设的兼容性。

**Source:** [Wearable tactical edge computing platform integrating autonomous systems and sensor fusion](https://govtribe.com/opportunity/federal-contract-opportunity/wearable-tactical-edge-computing-platform-integrating-autonomous-systems-and-sensor-fusion-for-operators-and-field-personnel-in-multi-domain-operations-daf27bx03-dv003)

## 分析

三条新闻共同说明，军事云建设的重心正在从“把数据集中到大型数据中心”转向“在断连条件下仍能计算和共享”。GOAT的价值不在于某一个应用，而在于定义跨盟友、跨厂商的数据交换规范。乌克兰战场的经验表明，传感器数量和武器精度都不是唯一瓶颈，真正的瓶颈是能否把正确数据在正确时间送到正确节点。开放架构如果只停留在接口文档，而没有认证、测试和版本治理，仍会退化为事实上的厂商锁定。GOAT在罗马尼亚的部署是一个可观察的样本，后续应关注其能否扩展到更多北约国家和“金穹”等新任务。

DISA的JOE则把云原生运维模式带到战术边缘。DISA负责基础设施和租户边界以内的安全，任务伙伴专注应用和本地AI模型，这种责任切分与平台工程中的“平台团队/应用团队”分工相似。三到十倍的GPU提升意味着边缘推理将从试验走向常态，但也会带来功耗、散热、备件和模型更新的新问题。夏威夷的IL5/IL6 Stratus环境与关岛、日本、韩国的节点形成纵深，真正的考验是跨域数据同步、密钥管理和在电子战条件下的网络韧性。JWCC合同和VMware BPA则决定了商业云与边缘节点之间的供应链和许可成本。

空军的可穿戴平台把边缘计算推到了最前端的单兵尺度。可穿戴设备的SWaP（尺寸、重量、功耗）约束远严于车载系统，而AI、VR、XR又会进一步抬高功耗。SBIR Direct-to-Phase II说明空军希望跳过早期可行性研究，直接进入原型和作战实验。这里的风险在于“演示成功但列装困难”：军用加固、电池安全、网络安全认证、与现有无线电和态势感知系统的集成，任何一项都可能拖延进度。商业领域的急救、执法和公用事业需求可以提供规模经济，但军用与商用对可靠性、供应链和保密性的要求并不相同。

把三条线放在一起看，未来的军事云架构更像是“核心—雾—边缘”三层：核心负责训练、治理和长期数据留存，雾层提供战区级弹性，边缘层支持断连作战。云原生技术（Kubernetes、GitOps、声明式配置、零信任网络）在其中扮演的是统一运维和策略分发角色，而不是简单地把公有云搬到战场。接下来值得观察：JWCC统一云市场核心合同的授予结果，JOE在2027财年的GPU实际部署规模，GOAT能否形成北约标准，以及可穿戴平台能否从SBIR走向量产。

## 结论

当天的军事技术新闻表明，边缘计算和开放数据架构正在成为作战能力的一部分。企业若参与国防项目，应重点证明断连运行、跨域同步、厂商无关集成和军用安全认证能力，而不是只展示AI模型或硬件参数。
