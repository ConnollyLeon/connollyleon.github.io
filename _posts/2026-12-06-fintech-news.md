---
layout: post
title: "金融科技：Thunes收购Januar补齐MiCA与SEPA、Stripe推托管稳定币卡与FDIC就GENIUS法案划清救助边界"
date: 2026-12-06
author: "云原生观察"
source: "https://www.asiafintech.com/2026/12/05/thunes-acquire-januar-stablecoin-sepa/"
categories:
  - fintech
tags:
  - stablecoins
  - mica
  - cross-border-payments
  - card-issuing
  - regulation
---

# 金融科技：Thunes收购Januar补齐MiCA与SEPA、Stripe推托管稳定币卡与FDIC就GENIUS法案划清救助边界

12月2日至5日，稳定币继续从“发行”走向“分发、结算与监管边界”的深水区。新加坡跨境支付网络Thunes宣布收购持有MiCA牌照的丹麦公司Januar，把稳定币托管、换汇与SEPA通道纳入同一结算体系；Stripe推出托管的稳定币卡计划，让金融科技公司能把用户余额直接变成可刷卡消费的资金；美国FDIC主席则明确表示，存款保险基金不应为未投保的稳定币银行兜底。三条新闻分别对应牌照、场景与风险处置。

## 主要新闻

### Thunes收购Januar：买的不是产品，而是MiCA与SEPA牌照

Thunes于12月3日签署协议收购哥本哈根的Januar，交易金额未披露，仍需监管批准。Januar是一家依据欧盟《加密资产市场条例》（MiCA）获得授权的数字资产与支付公司，由丹麦金融监管局同时授权为支付机构，可在30个欧洲经济区国家通行，并直接参与SEPA。它通过一个平台和API把加密资产托管、兑换与商业支付账户、嵌入式IBAN连接起来。

Thunes称，Januar为150多家机构和企业的客户处理数十亿美元的稳定币与法币交易量，同比增长120%。交易完成后，Thunes Direct全球网络的成员将能够用稳定币为支付注资、持有数字资产、跨境发送稳定币付款，并在同一结算系统内完成法币与数字资产之间的兑换。Thunes的网络覆盖140多个国家和90种货币，自2024年10月起已使用数字资产进行跨境结算。

**Source:** [Thunes agrees to buy Januar to add stablecoin payouts and SEPA access](https://www.asiafintech.com/2026/12/05/thunes-acquire-januar-stablecoin-sepa/)

### Stripe推出托管稳定币卡：让稳定币余额可直接刷卡消费

Stripe于12月2日发布托管的稳定币卡计划，允许金融科技公司和新型银行发行与客户稳定币余额绑定的品牌虚拟卡。Stripe称，持卡人可在30多个市场通过Apple Pay和Google Pay等进行日常消费；其文档则写明可向60多个国家的持卡人发卡。发卡与交易处理运行在Stripe Issuing上，后者已在全球发行超过4亿张卡。

在该托管模式下，Stripe负责KYC、身份验证、资金流转、货币转换、通过Stripe Radar进行欺诈评分，以及由Managed Support处理丢卡、争议和交易查询；发卡企业保留符合条件消费的100%交换费收入。资金可来自Bridge托管钱包、用户或平台控制的非托管钱包，私有预览阶段也可来自Stripe金融账户中的稳定币余额。早期采用者包括新型银行Artisan Cash和自由职业平台Contra。官方明确该能力处于公开预览阶段，市场覆盖与资格仍可能变化。

**Source:** [Launch global cards faster with Stripe's managed stablecoin card program](https://stripe.com/blog/launch-global-cards-faster-with-stripes-managed-stablecoin-card-program)

### FDIC主席：存款保险基金不应为未投保的稳定币银行兜底

FDIC主席Travis Hill在12月1日提交给美国众议院金融服务委员会的书面证词中表示，存款保险基金（DIF）不应用于救助发行未投保稳定币的倒闭银行。他指出《GENIUS法案》第11(g)条存在缺口：该条描述了FDIC如何接管这类国家银行，却没有说明处置资金的来源，而DIF是由投保银行缴纳的评估费构成，这些银行并未发行相关稳定币。

《GENIUS法案》于2025年签署，主要条款将在2027年1月生效。FDIC正在赶在生效前敲定审慎标准与申请要求，包括一比一流动资产储备、按面值赎回、资本与风险管理规则。货币监理署（OCC）已在2026年10月完成首轮规则，鼓励社区银行探索稳定币发行。Hill希望国会修改第11(g)条，明确DIF不承担此类处置成本，以减少未来法律挑战；FDIC也在考虑自行制定处置规则。

**Source:** [FDIC Chair: Stablecoin Banks Shouldn't Get DIF Bailouts](https://blockcynic.com/regulation-policy/2026/12/05/fdic-stablecoin-banks-chair-shouldnt-get/)

## 分析

Thunes收购Januar的关键，是“买牌照、买通道”而不是买一个产品。MiCA授权加SEPA直接参与资格，是短期内自建难以获得的稀缺资产；对亚洲的银行、钱包和汇款公司而言，欧元腿与稳定币腿可以由同一个对手方处理，减少结算环节和差错。但交易仍需监管批准，整合期的托管、流动性管理、反洗钱与外汇风险都不会因为一纸收购而消失。这笔交易也说明，稳定币支付网络的竞争正从“谁能发行”转向“谁能用更少的集成覆盖更多钱包、链和本地清算通道”。

Stripe的托管稳定币卡，是把稳定币接入了现有的商户受理网络：资金在消费时自动换成法币，商户收到的是一笔普通卡支付。对希望快速上线的金融科技公司，托管模式显著降低了KYC、风控、卡运营和客服的门槛；但代价是把关键运营能力集中到Stripe，并依赖其Bridge完成持卡人验证与稳定币资金划转。30个市场与60个国家的差异提醒集成方，覆盖范围要按“发卡国”和“可用市场”分别核对，且公开预览意味着条款和资格仍可能调整。经济性最终取决于交换费与未公开的托管费用。

FDIC的表态指向稳定币监管的下一道裂缝：不是“能不能发”，而是“失败后谁付钱”。如果未投保的稳定币银行倒闭却由投保银行出资的DIF承担处置成本，等于让传统银行替新业务兜底，既不公平也可能引发道德风险。Hill的立场会影响银行牌照策略，也会影响稳定币发行方在联邦与州路径之间的选择。市场需要开始区分“稳定币银行”和“投保存款银行”，并对前者要求更明确的处置与储备披露。

把三条新闻放在一起，2027年正在成为监管与基础设施同时收敛的年份：欧盟MiCA已经落地，美国GENIUS法案即将生效，亚洲多地的稳定币规则仍在成形。真正的赢家不是发行最多代币的机构，而是能在多个受监管辖区同时运营牌照、清算与风控的主体。接下来值得关注：Thunes交易能否获批、Stripe何时从公开预览转为正式可用，以及美国国会是否回应第11(g)条的缺口。

## 结论

本周金融科技的主线是“稳定币的基础设施化”：Thunes用收购补齐欧洲合规通道，Stripe用托管卡打通消费场景，FDIC则试图在风险处置上划清公共安全网与私人创新的边界。对从业者而言，牌照、清算通道与处置机制的重要性正在超过单纯的代币发行；对监管者而言，如何在鼓励创新与隔离风险之间取得平衡，将决定稳定币能否真正进入主流支付体系。
