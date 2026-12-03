---
layout: post
title: "军事应用：DIU舰载AI编排、战术边缘去中心化学习与欧洲蜂群作战云"
date: 2026-12-03
author: "云原生观察"
source: "https://militaryai.ai/us-ai-ships-limited-connectivity/"
categories:
  - military
tags:
  - defense
  - edge-computing
  - ai
  - drones
  - command-control
---

# 军事应用：DIU舰载AI编排、战术边缘去中心化学习与欧洲蜂群作战云

12月2日至3日的军事技术新闻指向同一挑战：作战数据产生在连接受限、被干扰甚至完全断开的边缘，而AI能力却必须持续可用。美国DIU征集跨舰艇和跨域的AI编排层，Oracle与Scaleout展示去中心化学习原型，芬兰Patria发布由NestOS驱动的SWARMR蜂群系统，德国则准备投入5.8亿欧元建设独立作战云。

## 主要新闻

### 美国DIU征集舰载AI编排软件Gambit

Military AI 12月2日报道，美国国防创新单元（DIU）发布名为Gambit的征集，寻求商业软件来管理舰艇和其他军事单位上受限连接环境中的AI模型、算力和数据。核心问题是传感器数据无法在采集地处理，也很难离开平台。DIU希望获得一个编排层，决定每个AI工作负载在哪里运行、如何部署、如何监控，并在硬件或网络故障时调整。

征集分两条线：一是美国海军“数据困在船上”场景，覆盖声呐与声学流、机械维护数据、光电与红外图像、电子战数据和战术消息流；二是联合场景，接收空、面、地和天基传感器数据，把工作负载分配到边缘节点和云资源，并在不同密级网络间共享数据。软件需完成发现、决策、部署、执行、观察和适应的闭环，并在断连时支持重启、迁移、复制或降级，边缘节点可排队数据、彼此同步，并在链路恢复后与主云对账。响应截止2026年12月15日，理想候选需具备或能快速达到Impact Level 5以上授权。

**Source:** [US Seeks Software to Run AI Models on Ships With Limited Connectivity](https://militaryai.ai/us-ai-ships-limited-connectivity/)

### Oracle与Scaleout展示战术边缘去中心化AI

Oracle 12月2日发布与Scaleout合作的国防生态案例，介绍在NATO DIANA原型中，如何把AI学习下沉到数据产生地。传统做法是中心训练、边缘推理，但在带宽受限、数据分类或主权要求限制数据流动的DDIL环境中难以持续。Scaleout的平台让每个边缘节点在本地数据上训练，只共享模型更新而非原始数据，从而在保持敏感信息就近的同时持续改进全局模型。

原型在Oracle Roving Edge Infrastructure和OCI上评估了三种部署模式：边缘设备作为客户端为传感器或无人机提供算力；边缘设备作为本地聚合点，汇集多架无人机、车辆或传感器的模型更新；边缘设备承载完整去中心化AI栈，在完全断连时独立运行。实验显示去中心化学习性能接近集中训练，并验证了模型量化和聚合节点故障时的自动重路由。

**Source:** [Bringing adaptive AI to the tactical edge with Scaleout and Oracle](https://blogs.oracle.com/cloud-infrastructure/adaptive-ai-tactical-edge-scaleout-oracle)

### Patria发布由NestOS驱动的SWARMR蜂群系统

NestAI 12月2日宣布，其自适应操作系统NestOS为芬兰防务公司Patria当天发布的SWARMR无人航空系统提供智能。SWARMR把侦察无人机和打击无人机组合成可按任务配置的蜂群，NestOS运行在每架无人机上，负责发现和定位目标、把无人机协调为一个蜂群，使单一操作员能够指挥整个任务，并在卫星导航被干扰时维持运行。交战必须经过人工批准，这一约束内置于架构中。

NestAI称，现代战场上对手可能在数周内学会对抗某套系统，优势属于能更快适应的一方。SWARMR采用开放、模块化架构，硬件和AI均在欧洲开发，使使用方保留能力演进的控制权。该系统把NestOS从实验室软件带入欧洲老牌防务制造商的产品。

**Source:** [NestAI's adaptive intelligence powers Patria SWARMR through NestOS](https://www.nestai.com/blog-posts/nestais-adaptive-intelligence-powers-patria-swarmr-through-nestos)

### 德国拟投入5.8亿欧元建设独立作战云

Ilke News Agency 12月3日援引POLITICO获得的德国国防部文件报道，德国准备启动一项5.8亿欧元的防务计划，开发独立的下一代空战云，把战斗机、无人机、卫星和战场传感器连接为统一作战架构。该计划被视为德国在FCAS项目多年工业分歧和延误后的国家替代方案。

根据草案，慕尼黑防务科技公司Helsing预计开发“作战战斗机系统核心”（CFSN）的软件和测试基础设施，并建造两架实验性无人作战飞机、两个地面控制站、配套地面设施、操作系统、自主任务软件，以及可集成未来军事平台的政府所有参考架构。国防部据称希望以国家安全为由豁免欧盟标准采购规则，并避免为2027年开始的第二阶段寻求额外议会批准。

**Source:** [Germany unveils €580 million plan for independent next-generation air cloud system](https://www.ilkha.com/english/world/germany-unveils-%E2%82%AC580-million-plan-for-independent-next-generation-air-cloud-system-543650)

## 分析

DIU的Gambit把云原生的编排问题原封不动搬到了战术环境：不是缺少模型，而是缺少一个能在断连、异构硬件和多密级网络之间调度工作负载的控制面。征集要求软件厂商保持框架无关，并兼容现有GPU和MLOps工具，说明美军不希望再建一个封闭栈。真正的难点在“降级”语义：当算力或带宽不足时，哪些推理可以重启、迁移、复制或降级，必须有任务级的优先级和可验证的服务水平。IL5授权要求也意味着安全边界和供应链审查将与功能同等重要。

Oracle与Scaleout的原型提供了另一种思路：与其把原始数据传回中心，不如把学习移到边缘，只交换模型更新。这种方式在DDIL环境中能降低通信签名和数据暴露风险，但也带来模型一致性、恶意更新和聚合节点信任问题。实验中的自动重路由证明了韧性，但战场上的对手可能主动攻击聚合节点或注入 poisoned updates。去中心化学习要真正用于作战，需要可验证的更新来源、差分隐私或鲁棒聚合机制，以及与指挥链一致的人工监督。

Patria SWARMR和德国CFSN则显示欧洲正在把“作战云”和“蜂群”作为独立能力建设。SWARMR强调开放架构、欧洲控制和人工批准交战，回应了对自主武器伦理和供应商锁定的担忧。德国的CFSN更宏大：它不只是采购一架飞机，而是建设连接有人机、无人机、卫星和传感器的数字骨干，并试图绕开欧盟采购规则和议会审批。这种“先建架构、再接平台”的路径能加快迭代，但也带来治理、互操作和成本控制风险。

四条新闻的共同点是软件定义作战。谁能在边缘提供可编排的算力、可验证的模型更新和可审计的指挥控制，谁就能更快把传感器数据转化为决策。接下来值得观察Gambit的授标结果和IL5落地情况、去中心化学习能否通过安全认证，以及德国CFSN能否在FCAS之外形成可与其他北约系统互操作的架构。

## 结论

当天的军事技术新闻表明，云原生能力正在成为作战基础设施：编排层决定AI能否在断连边缘持续运行，去中心化学习决定数据能否留在前线，蜂群与作战云决定有人与无人系统能否协同。各国在追求速度的同时，必须把安全认证、人工监督和联盟互操作纳入设计，而不是事后补丁。
