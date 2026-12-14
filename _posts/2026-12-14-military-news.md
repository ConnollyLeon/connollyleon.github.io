---
layout: post
title: "军事应用动态：一人控群软件落地，定向能反无人机进入常驻试点"
date: 2026-12-14
author: "云原生观察"
source: "https://dronexl.co/2026/12/12/pentagon-avo-challenge-winners-anduril-palantir-spacex/"
categories:
  - military
tags:
  - military
  - drones
  - autonomy
  - counter-uas
  - directed-energy
  - defense
---

# 军事应用动态：一人控群软件落地，定向能反无人机进入常驻试点

美国国防部于 12 月 11 日公布“自主载具编排器”（AVO）挑战赛结果，Anduril、Palantir 与 SpaceX 胜出，目标是用一套软件让单个操作员通过语音、文本与智能体规划指挥跨域无人集群；与此同时，定向能反无人机系统开始进驻五个基地开展为期一年的试点，Dugway 的激光“比武”也给出首批百万美元级奖励。软件编排与低成本拦截，正成为无人作战与反无人机防御的两条主线。

## 主要新闻

### 国防部公布 AVO 挑战赛结果：Anduril、Palantir、SpaceX 胜出

美国国防部在 12 月 11 日宣布，Anduril Industries、Palantir Technologies 与 SpaceX 赢得“自主载具编排器”（Autonomous Vehicle Orchestrator，AVO）挑战赛。AVO 是一层位于单个无人载具之上的软件，旨在让单个操作员通过语音、文本与智能体规划工具，跨域指挥由不同厂商、不同类型无人系统组成的混合集群，而不再需要为每种载具配备独立控制系统。

该挑战赛由国防创新单元（DIU）联合“国防自主战争小组”与美国海军于今年 1 月发起，最初承诺最高 1 亿美元的奖励，并预期产生多个赢家。国防部称共收到 200 多份提交，由 30 多名评估人员评审，受邀厂商在无人水面艇上进行了实况与仿真测试；未能完成某一冲刺阶段的厂商即被淘汰。官员强调，传统上运行一个无人系统需要多人，“这种模式无法扩展”，而 AVO 的目标是把这一关系倒转——让一个操作员调度整支集群。官方未披露三家各自获得的合同金额，下一步重点是降低新载具接入成本、扩展至空中/水面/地面多域，并推动原型走向量产。

**Source:** [Pentagon's $100M Drone Fleet Contest Goes to Anduril, Palantir, SpaceX](https://dronexl.co/2026/12/12/pentagon-avo-challenge-winners-anduril-palantir-spacex/)

### 定向能反无人机进驻五座基地，Dugway 激光比武发放首批百万奖励

在反无人机方向，五角大楼的定向能（激光与高功率微波）项目正从试验走向常驻。据 12 月 10 日的报道，JIATF-401 将在 12 月 18 日前把 Epirus 的 Leonidas 高功率微波、20 千瓦级 Kord Firefly 激光以及 AeroVironment 的托盘式高能激光部署到五座基地：得州 Fort Bliss、亚利桑那州 Fort Huachuca、密苏里州 Whiteman 空军基地、北达科他州 Grand Forks 空军基地以及华盛顿州 Naval Base Kitsap，开展为期 12 个月的试点并即时采集数据。Boeing 的紧凑型激光武器系统则改为在海外使用。

与此同时，于 12 月 9 日结束的犹他州 Dugway 试验场“定向能比武”，JIATF-401 向四家厂商各发放 100 万美元以继续开发高能激光：Allen Control Systems 的 Bullfrog、Aurelius Systems 的 Archimedes、Lockheed Martin 与 IPG Photonics 合作的 Crossbow，以及 KORD Technologies 的 Firefly。测试针对 Group 1/2 小型与中型无人机，涵盖烧穿定点、击落悬停目标、拦截固定翼、交叉航路跟踪与同时应对三架目标等场景。官员直言，“用百万美元级的拦截弹去打数万美元的无人机是亏本策略”，定向能的价值在于把单次交战成本压到极低。

**Source:** [Dugway Laser Gauntlet: 4 Counter-Drone Vendors Win $1M](https://www.thedroneu.com/blog/directed-energy-gauntlet-dugway-four-laser-vendors-1-million-counter-drone-pilot-five-bases/)

### 美陆军在中央司令部测试 AI 目标指示系统用于反无人机

在软件与算法层面，美国陆军正在中央司令部（CENTCOM）责任区测试名为 AiTR 的 AI 目标指示系统，用于辅助击落无人机。该系统将传感器探测与 AI 识别、跟踪结合，帮助操作员更快地在复杂环境中区分威胁与背景目标，缩短从发现到交战的决策链条。相关测试反映出军方正在把 AI 从“后台分析”推向“实时火控辅助”，但同时强调人类仍在决策回路之中。

将 AiTR 与 AVO 放在一起看，可以清晰看到无人机作战的两端：一端是“如何用更少的人指挥更多的无人系统”，另一端是“如何用更快的识别与更低的成本拦截来袭无人机”。两者都指向同一个趋势——软件、算法与数据链，正在成为无人作战体系的核心竞争力。

**Source:** [Army tests AI targeting system to down drones in CENTCOM](https://breakingdefense.com/2026/12/army-tests-ai-targeting-system-to-down-drones-in-centcom)

## 分析

AVO 的真正意义不在于“又一场挑战赛”，而在于它试图解决无人作战的规模化瓶颈。过去一个操作员往往只能管一个系统，集群越大、异构程度越高，人力需求就越呈线性膨胀；AVO 用“意图到任务”的软件层，把指挥关系从“人对载具”转为“人对集群”，让语音、文本乃至智能体规划去分配具体任务。这种“载具无关”的设计，理论上能兼容不同厂商、不同域的装备，降低被单一供应商锁定的风险。但也要看到，官方并未公布合同金额与交付节点，200 多份提交最终只留下三家，说明从演示到量产仍有不小距离。

定向能的进展，则回应了反无人机最现实的痛点——成本不对称。用价值上百万美元的拦截弹去打廉价无人机，在消耗战中难以为继；激光与微波的“单发成本”极低，且不产生未爆弹药，适合基地等固定目标的近程防御。五座基地的一年期试点，重点不是“打得多漂亮”，而是“能否维护、能否持续在线”——这正是定向能过去难以实战化的软肋。Dugway 比武把供应商拉到真实环境里验证白皮书承诺，并对表现优异者直接下单建产线，体现了“边试验边采购”的思路。

AiTR 这类 AI 目标指示系统，则把竞争引向“决策速度”。在无人机饱和攻击场景下，谁能更快、更准地从杂乱背景中识别威胁并完成交战，谁就能占据主动。但速度与审慎之间存在天然张力：把 AI 推进到火控辅助，必须配套严格的人在回路、交战规则与误伤防范，否则技术优势可能转化为误判风险。

综合来看，无人作战正在形成“软件编排 + 低成本拦截 + AI 辅助决策”的三层结构。软件层决定能否以少控多，拦截层决定能否承受消耗，决策层决定能否先敌一步。三者相互依赖，任何一环的短板都会限制整体效能。

## 结论

本周的关键词是“规模化”与“降成本”。AVO 用一套软件让一人指挥混合集群，定向能以常驻试点验证低成本拦截，AiTR 则把 AI 推进到实时目标指示。对军方而言，真正的挑战不在单点技术演示，而在于把软件、拦截与决策整合成可持续、可维护、可扩展的体系；对产业而言，谁能降低集成成本、证明可靠性与量产能力，谁就能在下一轮无人作战采购中占据先机。
