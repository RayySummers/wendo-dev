# 尼日利亚 · 3C 数码品类规则 v0.2

本文件是 `knowledge/ng/nigeria.md`（国家知识库）的 3C 品类补充，供 retrieve_kb 在「尼日利亚 ×
3C 数码」场景检索。结构化规则与逐条来源见 `index.consumer-electronics.json`（40 条，含来源 URL
与访问日期 2026-11-29）。本文件与索引一一对应，不引入索引外的新规则 id。

置信标注：`已核实`＝依据官方来源（FCCPA 2018、SON、FCCPC、ARCON、NCC、NDPC）；`佐证`＝复用团队
国家知识库；`编辑判断`＝行业经验，不得表述为法规；`待核`＝来源不足，仅作建议。

## 1. 语言与本地化表达（NG-CE-LANG-01~05）

- **[佐证] 英式拼写**：尼日利亚是英联邦成员，WAEC 与 JAMB 以英式英语为准。规格表、保修卡与包装标签统一
  colour / aluminium / licence / centre / organise；型号与系列名保持原文不译，包装、保修卡与页面三处写法一致。
  同一机型出现 color 与 colour 两种写法，会被读成水货或翻新页。
- **[已核实] 英文资料为准**：NCC 型式认可要求提交的 RF / SAR / EMC / 健康安全测试报告必须使用英文，
  面向消费者的通信设备资料实际上也以英文为准。随箱给英文 Quick Start 与 Safety Guide，中文只作附加页。
- **[编辑判断] 品类词**：hand machine、digital product、machine king、charging treasure 这类直译搜不到；
  统一用 Smartphone、Tablet、Laptop、Smartwatch、Earbuds、Power Bank、Charger、Smart TV。
- **[编辑判断] 版本标注**：尼日利亚同时流通国际版、中国版与 fairly used 的欧美机，双卡、频段与插头差异大。
  规格区固定写 Model（International / NG set）、Dual SIM、Supported bands、Plug type，二手另标来源国与保修归属。
- **[佐证] 本地英语边界**：discuss about、reply back、informations、equipments、I am having a car 属应避免
  的非标准用法；正式文案写 discuss、reply、information、information、I have a car。

## 2. 规格与兼容性（NG-CE-SPEC-01~05）

- **[已核实] NCC 型式认可**：通信设备在进口、营销、供应、销售、部署或接入公共通信网络之前须取得
  NCC Equipment Type Approval；制造商、授权代表、进口商、分销商与授权卖家均可申请。蜂窝设备获批后还可
  能需完成 Device Checker 的 IMEI/TAC 登记，未登记机器在本地网络上可能被拦。
- **[已核实] 电源类与 SONCAP**：市电 230V / 50Hz，插座以 Type G（BS 1363 三方脚）为主，部分地区仍有
  Type D；电源类 3C 属 SONCAP 管制，须在出口国取得 Product Certificate 与 SONCAP Certificate 才能清关。
  写 Input: 100–240V, 50/60Hz · Type G plug · SONCAP cert. no.，并提示配合稳压器使用。
- **[编辑判断] 频段兼容**：本地运营商为 MTN、Airtel、Glo 与 9mobile，只写 global bands 回答不了能不能用
  4G / 5G。列 LTE B1/B3/B7/B20/B28 与 5G n78 等具体频段，不确定的不要写。
- **[已核实] 电视能效**：SONMELS Phase II 把电视列入强制贴标范围，自 2026 年 12 月起须加贴能效标签方可
  入市；能效宣称须与标签等级一致，自封节能百分比同时违反 FCCPA 2018 s.123(1)(c) 的功效表述要求。
- **[编辑判断] 参数化**：写 5,000 mAh (19.5 Wh), 65 W USB-C PD, IP68；续航写测试条件（up to 12 h video
  playback at 50% brightness）。all-day battery 与 fast charge 无法横向比较。

## 3. 保修与售后（NG-CE-WAR-01~04）

- **[已核实] 免责边界**：保修与退货条款属商品说明，FCCPA 2018 s.116(2) 禁止明知而使用可能误导消费者的
  商品说明；写 no refund / sold as is 会与 s.125(1) 的赔偿责任冲突。加一句 this warranty is in addition to
  your rights under the FCCPA 2018。
- **[已核实] 二手与翻新**：s.117 要求以显著方式标示已使用、二手、翻新或再制状态。英国 used 与 tokunbo
  市场体量大，标题写 Fairly used (UK used) — 128 GB，并列电池健康度、使用痕迹与卖家保修。
- **[编辑判断] 条款完整性**：写 12-month local warranty covering manufacturing defects in battery and
  internals; excludes accidental damage; claim at our Lagos or Abuja service centre with proof of purchase。
  只写 1-year warranty 不算完成。
- **[编辑判断] 维修时效**：原厂备件常需进口，屏幕与主板维修等待可达数周。写 Screen replacement: ₦XX,000
  excess, 5–10 working days subject to parts availability; loaner phone on request。

## 4. 支付、分期与 trade-in（NG-CE-PAY-01~04）

- **[佐证] 本地支付**：Paystack 与 Flutterwave 是主流网关，OPay、PalmPay、Moniepoint、Paga 普及度高。
  3C 客单价高，只放国际信用卡与 PayPal 会让没有美元卡的买家在结算前流失；图标只放真实接入的渠道。
- **[佐证] BNPL**：增长最快（复合年增长率 28.4%），本地玩家有 CredPal、FairMoney。写 3 × ₦43,300 ·
  0% interest · minimum ₦50,000，并说明逾期费用与对征信的影响。
- **[编辑判断] COD 验机**：COD 仍占 POS 交易约 55%。高单价 3C 的验机诉求强，写 Pay on delivery in Lagos,
  Abuja and Kano · ₦2,000 COD fee · device may be powered on for a 2-minute check before payment。
- **[编辑判断] Trade-in**：写 Estimated trade-in value ₦XX,000–₦XXX,000 depending on model and condition;
  final value confirmed after inspection; we wipe your device before resale。最高估价不能写成保证价。

## 5. 配送、退换与渠道（NG-CE-LOG-01~05）

- **[编辑判断] 高单价配送**：3C 是盗损与丢件高风险品类，州际干线中转环节多。写 Free delivery within Lagos
  on orders over ₦300,000; Abuja and Kano 2–4 working days; signature required; insured up to ₦500,000。
- **[编辑判断] 自提与转运**：拉各斯与阿布贾的通勤与门禁让白天派送经常失败，自提点能降低二次派送。写
  Collect at our Ikeja pickup point，5-day collection window 与逾期退回；州际转运责任要写清归属。
- **[已核实] 危险公告**：FCCPA 2018 s.135(1) 要求知悉未预见危险时立即向公众告知并使商品退出市场。电池
  鼓包与充电器过热在本地社媒扩散极快，设 Safety notice 页写批次、问题、处理方式并主动通知已购买家。
- **[编辑判断] 退货条件**：尼日利亚线上交易没有通用法定冷静期。写 7-day returns for unopened items;
  activated devices are eligible for warranty service only unless faulty on arrival，并写退货运费与退款天数。
- **[佐证] 渠道归属**：销售同时发生在 Jumia、Konga、自营站与 WhatsApp；平台店与自营站退换规则不同。写
  Orders placed on Jumia follow Jumia's return policy，并在两个渠道页脚互相链接。

## 6. 认证、隐私与本地信任（NG-CE-TRUST-01~04）

- **[已核实] NDPA 告知**：s.27(1)(a)-(b) 与 s.27(3) 要求收集前告知控制者身份与联系方式、处理依据与目的
  等事项，并以隐私政策形式用清晰简明、透明易懂且易获取的格式呈现。账号注册要收集手机号、地址与设备标识。
- **[已核实] 同意质量**：s.26(7)(a)、s.26(3) 与 s.26(6) 要求同意是肯定行为，预勾选无效，沉默或不作为不构成
  同意，控制者对已取得同意负举证责任。账号注册与结算的订阅框默认不勾选、与下单分开；短信与 WhatsApp 群发
  保留同意记录（时间戳与来源页），并写发送者身份与 STOP 退订。
- **[已核实] 不能到港补证**：SONCAP FAQ 明确离港后无法补办证书，只能按 SONCAP Default 征收 CIF 货值 20%
  或 200 万奈拉（取较高者）。不要承诺到港再补证，清关时效要计入到货时间。
- **[佐证] 本地主体**：页脚写 CAC 注册名与 RC 编号、本地地址与可回拨电话，且与 Jumia 店铺主体、保修页
  一致。主体名称对不上会直接被怀疑是骗子。

## 7. 客服与联络（NG-CE-SVC-01~04）

- **[佐证] 双渠道**：WhatsApp Business 接售前问型号与成色，电话接保修与投诉，两端都是真人，写服务时间
  WAT。售前咨询集中在 WhatsApp，只给邮件表单会觉得没人管，只给机器人则直接被当成骗子。
- **[编辑判断] 本地维修点**：3C 维修需原厂备件与刷机工具，没有本地维修点，买家会去 Computer Village 找
  第三方摊位，修坏后变成责任争议。给拉各斯与阿布贾地址、寄修方式与营业时间。
- **[编辑判断] 响应时效**：保修索赔写 1 business day（Mon–Fri 9:00–17:00 WAT，不含公共假日），寄修另写
  assessment within 5 working days；开斋节与圣诞前一周挂 banner 预告停摆，否则会被当成跑路。
- **[编辑判断] 投诉升级**：公开写 support 1 business day → service centre 5 working days → 未解决可向
  FCCPC 投诉，并保留工单编号。只私聊补偿而不留记录，监管投诉时无法证明已处理。

## 8. 品牌语气与本地化边界（NG-CE-BRAND-01~04）

- **[已核实] ARCON 事前审查**：广告在尼日利亚曝光前须经 Advertising Standards Panel 事前审查取得
  Certificate of Approval，未取得不得投放，批准可被随时撤回。页面写 ARCON approved 必须有证书，不写 endorsed。
- **[已核实] 检测与证言**：FCCPA 2018 s.126(1)-(2) 要求宣称经他人检测或发布证言时，须能证明确由声称的人
  作出并获书面许可。tested by international lab 通常查不到出处，属高风险表述。
- **[已核实] 跨境表述归属**：s.125(3) 规定境外经营者的表述视为由将商品进口到尼日利亚的经营者作出。
  页脚写 Imported and distributed in Nigeria by [company], RC 1234567，跨境直邮另写本地支持方。
- **[编辑判断] 全球 master**：产品名、系列名与功能名保留原文，只翻译描述性文字；本地化预算放在价格、
  保修与支付上，不机翻 slogan，也不给型号起本地昵称。

## 9. 信息层级（NG-CE-CONT-01~05）

- **[佐证] 移动优先首屏**：82.3% 的订单来自移动端。首屏给产品名加一句核心差异加 ₦ 价格加主 CTA 与次
  CTA（Chat on WhatsApp）；主图压到 200 KB 以内并懒加载。
- **[已核实] 去空话术**：100% original、factory price、cheapest in Nigeria 属 FCCPA 2018 s.123(1)(a)-(b)
  禁止的误导表述；尼日利亚 3C 水货与翻新机混杂，这些话术恰是买家判定骗局的高危词。改成 Original sealed pack
  with 12-month local warranty、NCC type approval no. XXXXX，拿不出证据的形容词删掉。
- **[已核实] 结算价一致**：FCCPA 2018 s.115(3) 不得要求支付高于展示价的价格，多价时取较低或最低者。
  结算页分项列商品小计、运费、分期手续费、折扣与应付总额。
- **[编辑判断] 规格对比**：3C 决策是参数对比，长段落会把人推到竞品页。做成可截图的表格，列屏幕、芯片、
  电池、相机与支持频段，给同系列并排对比并加一行与上代相比的差异——买家常把图转给亲友参谋。
- **[已核实] CTA 克制**：s.124(1)(a) 禁止以压力、骚扰或不公平手段促成交易。新品与闪购写 Buy now /
  Chat on WhatsApp / Reserve in store 加 Save ₦25,000 until 30/11/2026 与真实库存，不用倒计时插件，也不写
  Last 3 units —— 对 419 诈骗的警觉会让稀缺话术起反效果。

## 10. 3C 不应套用小家电规则（防误报）

- **厨房场景与食品接触**：只适用于食品接触小家电；3C 页面没有这些证据时不得判断。
- **SONMELS 品类范围**：3C 只对电视等明确列入 Phase II 的品类核对能效标签，不整体套用家电清单。
- **售后基准**：Apple 的全球门店与保修网络不是中小企业必须项，benchmark 只用于发现规则缺口。
- **COD 与验机**：小家电的 COD 规则不区分验机，3C 高单价场景必须单独写能否开机检查。

## 11. 已知不确定项（待核）

- NCC Type Approval Regulations 2024 全文未取得，型式认可的罚则与代理要求未核；Device Checker 的
  IMEI/TAC 登记是否对所有蜂窝设备强制，需按型号向 NCC 确认。
- SONCAP 受管制 HS 清单由 CISS 与 CBN 动态增删，具体 SKU 是否受管制须逐型号确认。
- SONMELS Phase II 强制日期以 2026 年 12 月起算，但相关规例仍为征求意见稿，日期可能调整。
- ARCON Act 2022 正文未取得，vetting 的适用范围是否覆盖品牌自建站与社媒贴文，无官方条文可引。
- 跨境卖家以美元或人民币标价是否满足 s.115(2) 的奈拉要求，未找到监管口径。
