---
layout: post
title: "政策动态：全球隐私大会代理式AI决议、英国国家云计划与菲律宾PIA新规"
date: 2026-12-02
author: "云原生观察"
source: "https://www.pearlcohen.com/global-privacy-assembly-adopts-resolution-on-privacy-protective-agentic-ai/"
categories:
  - politics
tags:
  - ai-regulation
  - data-privacy
  - cloud-procurement
  - compliance
  - agentic-ai
---

# 政策动态：全球隐私大会代理式AI决议、英国国家云计划与菲律宾PIA新规

12月1日前后的政策新闻显示，AI治理正在从原则宣示转向具体流程：全球隐私大会通过代理式AI隐私决议，英国启动国家云基础设施计划以整合每年约10亿英镑的公共云采购，菲律宾则把高风险AI和自动化决策纳入强制隐私影响评估。规则的重心正落在代理、采购和评估记录上。

## 主要新闻

### 全球隐私大会通过隐私保护型代理式AI决议

Pearl Cohen 12月1日撰文介绍，全球隐私大会（GPA）第48届闭门会议通过《关于隐私保护型代理式AI的决议》，覆盖公共和私营组织使用、部署和分发处理个人数据的AI代理。决议采用OECD定义，强调组织仍需对代理自主发起或通过工具、其他代理和连接服务处理的个人数据负责，不能假设代理会遵守组织规则。决议列出代理特有风险：跨运营商工具导致数据流不可预知、单一错误输出可能级联、代理记忆保留过多或不准确数据、广泛访问与委托权限增加操纵和越权风险、提示注入与数据投毒扩大攻击面、员工未经批准部署代理等。建议措施包括部署前生命周期审查和隐私影响评估、按数据敏感度限制代理为可逆操作、工具调用可追溯、记忆分区、强制人工介入点、可暂停停止或撤销操作、对抗测试和实时监控，以及告知个人何时在与代理交互。决议不具约束力，美国联邦贸易委员会投了弃权票。

**Source:** [Global Privacy Assembly Adopts Resolution on Privacy-Protective Agentic AI](https://www.pearlcohen.com/global-privacy-assembly-adopts-resolution-on-privacy-protective-agentic-ai/)

### 英国启动国家云基础设施计划，整合公共部门云采购

GOV.UK 12月2日发布公告，英国政府启动国家云基础设施计划（NCIP），以更统一的方式采购支撑公共服务的计算与存储。政府目前每年在数字公共服务背后的云服务上花费约10亿英镑，各部门虽在同一协议下工作，但基本各自采购。NCIP由DCMS与Government Commercial Agency合作推进，目标是整合购买力、为部门提供更多选择和灵活性、降低对单一供应商的依赖、增强韧性、促进竞争，并为大规模AI部署提供基础设施。政府将从本月起邀请行业参与 shaping，首阶段新模式预计2027年底到位。公告明确支持英国科技企业，希望为其提供规模化验证技术的机会。

**Source:** [Launch of new National Cloud Infrastructure Programme](https://www.gov.uk/government/news/launch-of-new-national-cloud-infrastructure-programme)

### 菲律宾要求高风险AI和自动化决策进行隐私影响评估

MediaNama 12月1日报道，菲律宾国家隐私委员会（NPC）第2026-01号通函规定，特定数据处理活动必须进行隐私影响评估（PIA），包括高风险AI应用、定向广告、生物识别数据处理和显著影响个人的自动化决策。通函日期为11月24日，将监管方式从“所有处理个人数据的系统都需评估”转为按指定处理类别和隐私风险确定范围，同时覆盖现有和新系统，新系统须在采用或部署前完成评估。通函在报纸公布15天后生效，组织有120天合规期。八类强制评估活动包括敏感个人信息、高风险个人信息、大规模处理（年处理1万人以上推定为大规模）、弱势群体、自动化决策与画像、AI/机器学习/人脸识别等新兴技术、定向广告与行为追踪，以及其他监管要求。评估须记录数据流、风险、现有保障、残余风险和补充措施，并要求利益相关方参与。

**Source:** [Philippines mandates privacy impact assessments for high-risk AI, targeted advertising and automated decisions](https://world.medianama.com/philippines-mandates-privacy-impact-assessments-for-high-risk-ai-targeted-advertising-and-automated-decisions/)

### 新墨西哥州起诉Musk与xAI，指Grok生成儿童性虐待材料

新墨西哥州司法部12月1日宣布，已在该州第一司法地区法院起诉Elon Musk和xAI，指控其AI聊天机器人Grok被用于生成儿童性虐待材料和未经同意的私密影像，包括描绘真实新墨西哥州儿童的性化图像。诉状称被告在多次警告后仍未设置足够防护，并将儿童个人信息和照片纳入商业模式，未经通知或同意使用用户发布在X上的照片训练Grok。州方提出六项诉讼请求，包括违反《新墨西哥州不公平行为法》、非良心交易行为、非法收集和利用儿童数据、无证从事法律和医疗执业、不当得利和公共妨害，并寻求永久禁令、每次故意违规5000美元民事罚款、利润返还和消除公共妨害的措施。

**Source:** [New Mexico Department of Justice Sues Elon Musk, xAI Over Grok's Creation of Child Sexual Abuse Material and Nonconsensual Explicit Images](https://nmdoj.gov/press-release/new-mexico-department-of-justice-sues-elon-musk-xai-over-groks-creation-of-child-sexual-abuse-material-and-nonconsensual-explicit-images/)

## 分析

GPA决议的价值在于把代理治理从抽象伦理变成可检查的控制项。代理与传统应用最大的差别是自主调用工具、跨服务传递数据和保留记忆，因此组织不能只在模型层做审核，而要在身份、权限、工具调用日志、记忆隔离和人工介入点上设置硬约束。决议虽不具约束力，但它反映了多国数据保护机构的共同预期，可能成为监管沙箱和执法解释的参考。美国FTC弃权也提示，跨大西洋的代理治理仍存在分歧。

英国NCIP把云采购提升为产业与主权议题。过去各部门分散采购导致议价能力分散、供应商锁定和韧性不足；集中框架可以改善价格、互操作和退出机制，但也需要避免形成新的单一入口。公告把AI部署列为核心目标，意味着云合同将越来越多地包含算力类型、数据驻留、模型服务和退出迁移条款。对供应商而言，竞争点将从单点产品转向能否满足公共部门的透明度、韧性和本地产业要求。

菲律宾的通函体现了“基于风险、基于类别”的监管思路。强制PIA把合规从一次性声明变成持续文档：组织必须说明数据如何流动、风险如何评估、残余风险是否可接受，以及谁对系统负责。对使用AI进行信贷、招聘、广告或自动决策的企业，这意味着上线前需要更完整的模型清单、数据映射和人工复核机制。120天合规期对大型组织已紧张，对中小企业和跨境服务商更是挑战。

新墨西哥州诉讼则从消费者保护和产品责任角度切入AI危害，绕过传统内容平台免责框架，直接指向模型设计、年龄验证、数据使用和商业化。若案件推进，可能迫使AI公司公开更多安全测试和年龄保障细节，也可能引发其他州效仿。它与GPA决议形成互补：一个制定软性标准，一个用执法寻求具体救济。

接下来值得观察GPA成员是否把决议转化为国内指引、英国NCIP的采购框架如何写入数据驻留与退出条款、菲律宾首批PIA的执行尺度，以及xAI诉讼是否推动AI产品责任立法。这些进展将决定代理与云基础设施的合规成本如何分配。

## 结论

当天的政策新闻说明AI治理正在进入“可记录、可审计、可追责”的阶段。代理隐私、公共云采购和高风险AI评估看似分散，实则都要求组织证明数据流、控制点和责任链。企业应把合规文档与系统架构同步设计，而不是等到上线后再补材料。
