# 肯尼亚 · 3C 数码品类规则 v0.2

本文件是 `knowledge/ke/kenya.md`（国家知识库）的 3C 品类补充，供 retrieve_kb 在「肯尼亚 × 3C 数码」
场景检索。结构化规则见 `index.consumer-electronics.json`（40 条，来源 URL + 访问日期 2026-11-29）。

置信标注：`已核实`=直接落在肯尼亚法条或官方来源上；`佐证`=复用团队国家知识库；
`编辑判断`=行业经验，不得表述为法规；`待核`=来源不足，仅作建议。

## 1. 语言与本地化表达（KE-CE-LANG-01~05）

- **[佐证] 英式拼写**：colour / centre / organise / catalogue / travelled；日期 12/03/2026。
  3C 页面里 color 与 colour 交替出现，本地买家会当成机翻预览，直接影响对正品的判断。
- **[编辑判断] 电压与公制**：写 Input 100–240V, 50/60Hz，主参数标 240V / 50Hz；尺寸让公制
  在前（15.6 in (39.6 cm)），重量 1.4 kg。只写 110V 或 lbs 会被判「不能用」。
- **[编辑判断] 型号与地区版本**：Model: [exact model code] (Kenya version)，并与 CA 核准证书、
  包装条码、保修卡四处一致。型号对不上时，CA 标签与实际设备不符，售后也无法按型号索赔。
- **[佐证] 斯瓦希里语问候**：Karibu 放首页，Asante 放订单完成页；条款保持英文。
  把 Swahili 混进保修条款会降低可执行性。
- **[佐证] Sheng 边界**：Fiti / Hapo sawa 只用于青年向短视频，配英文小字；
  商品页与售后话术恢复标准英语。

## 2. 产品规格与兼容性（KE-CE-SPEC-01~05）

- **[已核实] CA 型式核准**：KICA 设备条例 2010 reg. 12(2) 要求通信设备持有有效型式核准证书，
  并清晰粘贴 CA 签发的标签（CA 标志、设备类型、字母数字标识）。写 CA type approved —
  approval no. XXXXX，附机身或包装标签实拍。
- **[已核实] PVoC / CoC**：VoC Order 2005 要求清单内进口商品在原产国完成符合性验证并取得 CoC，
  不合规商品不得进入肯尼亚、须由进口商承担费用退运或销毁（para. 6(2)）。3C 空运与快递比例高，
  先卖后补证会把销毁成本转给买家。写 PVoC Certificate of Conformity on request — CoC no. XXXXX,
  issued [date]；预售页写预计清关周数，不写 ready to ship。
- **[编辑判断] 盒内清单**：肯尼亚插座为 Type G（BS 1363 三方脚），很多进口机配 EU/US 插头。
  写 In the box: handset, Type G charger (240V), USB-C cable, case；不含充电器要显著标注。
- **[编辑判断] 频段与运营商**：写 4G LTE bands 3/7/20、5G n78、dual SIM (nano + eSIM)，并注明
  与 Safaricom、Airtel、Telkom Kenya 兼容。只写 4G/5G 而不写频段等于没回答。
- **[编辑判断] 电池与防护**：5,000 mAh (19.5 Wh)、33W fast charge、IP54；
  续航写 tested 12 h video playback，不用 all-day 代替数字。

## 3. 保修与售后服务（KE-CE-WAR-01~04）

- **[已核实] 保修条款**：写 12-month manufacturer warranty covering handset and battery、
  送修点、所需凭证（手机、收据、CA 标签照片）与 5–7 working days 时限。只写 1-year warranty
  无法执行；CPA 2012 s.5(3) 下默示担保也不能被条款削减。
- **[已核实] 水货与序列号**：本地市场水货比例高，无本地保修的机器常被当行货卖。
  Competition Act 2010 s.55(b)(ii) 禁止就维修设施与备件可获得性作误导表示。写
  Authorised by [brand] Kenya — verify your IMEI；水货标注 Seller warranty only。
- **[编辑判断] 延保与碎屏险**：写 Covers 2 screen replacements per year; excess KSh 2,500 per
  claim; claim within 48 h via WhatsApp; exclude water damage。条款差异大，不写清必成争议。
- **[已核实] 翻新机与退换边界**：CPA 2012 s.5(3) 规定排除法定默示担保的条款无效，把翻新机
  按新机卖还会落入 s.12 虚假表示。写 Refurbished — Grade A, 6-month seller warranty,
  battery health ≥ 85%，并声明不影响法定权利。

## 4. 支付、分期与 trade-in（KE-CE-PAY-01~04）

- **[佐证] M-Pesa 主通道**：3C 客单价高，M-Pesa 占本地移动支付交易量九成以上。结算首屏写
  Pay with M-Pesa — you will receive a prompt for KSh 54,999 to [Business] (Paybill 123456)，
  再列 Airtel Money 与银行卡。
- **[编辑判断] 分期披露**：写 12 months at KSh 4,999/month with 20% deposit via [partner];
  total payable KSh 59,988; late payment fee applies。只放 logo 回答不了「每月付多少」。
- **[编辑判断] 以旧换新**：写 Estimated value up to KSh 18,000 — final price confirmed after
  inspection; we wipe your device with you present。把最高估价写成保证价属误导。
- **[已核实] 成交前接受与更正**：CPA 2012 s.31(2) 要求互联网协议订立前给接受或拒绝机会与
  更正机会。3C 订单含机型、容量、颜色多个变量，保留可编辑项与二次确认页，并列 2 小时内免费取消。

## 5. 配送、退换与渠道（KE-CE-LOG-01~05）

- **[编辑判断] 高单价配送**：写 Signature required on delivery; insured up to KSh 100,000;
  report damage within 24 h with photos。boda boda 与自提环节的丢件争议大，没有保价说明难举证。
- **[佐证] 自提网络**：2024 年 Jumia 近六成订单来自农村，自提是触达无门牌地址买家的关键。
  写 Collect at [pick-up station] within 7 days — bring your order code and ID。
- **[已核实] 已激活设备**：手机、耳机激活后价值骤降，限制须以明示条款呈现，且不能剥夺
  CPA 2012 下对缺陷商品的救济。写 Unopened: 7-day return；Activated: exchange only for
  manufacturing defects within 7 days, subject to inspection。
- **[已核实] 库存状态**：s.12(2)(h) 禁止明知无法交付时表示可获得。写 In stock — Nairobi
  warehouse (ships today) / Pre-order — arrives in 3 weeks / Out of stock，门店库存分列。
- **[编辑判断] 订单追踪**：页脚放 Track order（订单号 + 手机号即可查），状态含 Confirmed /
  Cleared customs / Out for delivery / Delivered。

## 6. 认证、隐私与本地信任（KE-CE-TRUST-01~04）

- **[已核实] CA 标签真实性**：reg. 12(2) 要求 CA 标签真实对应已核准型号。把 CA 标志当装饰图
  用，属于对监管批准的虚假表示，也会触发 CPA 2012 s.12(2)(a)。未核准型号整段删掉，不写 CA ready。
- **[已核实] DPA 2019 注册告知**：s.29 要求在收集前告知目的、接收方、控制者联系方式与权利；
  注册页写 We collect your name, phone and IMEI to activate warranty and process M-Pesa payments，
  并给 ODPC 投诉渠道。
- **[编辑判断] 本地主体**：页脚写 [Company] Ltd · [Building], Nairobi · +254 20 XXX XXXX ·
  CA licensed dealer no. XXXXX。只有海外地址与 Gmail 的页面会被当成一次性卖家。
- **[已核实] 评分与背书**：CPA 2012 s.12(2)(a)/(n) 禁止虚构背书与以歧义表述重大事实。显示
  4.6/5 from 218 verified buyers (Jumia, last 90 days) 并链到原始评价页；没有就整块不展示。

## 7. 客服与联络渠道（KE-CE-SVC-01~04）

- **[佐证] WhatsApp 售后**：本地 3C 用户习惯用 WhatsApp 报修、传照片、确认取件。放 wa.me
  链接写 Report a fault on WhatsApp — replies in 10 minutes (Mon–Sat, 8:00–18:00 EAT)。
- **[编辑判断] 电话与时区**：客服电话须为 +254 号码，并注明 Mon–Fri 8:30–17:30 EAT。
  写海外号码或不写时区，会让「几点有人」变成投诉点。
- **[编辑判断] 维修时效**：写 Diagnosis within 48 h; repair 5–7 working days; loan phone
  available on request; we notify you by SMS and WhatsApp。
- **[佐证] 客服语言**：Support in English & Kiswahili；说明书给英文 PDF 与 Swahili 摘要。
  只有中文的入口会放大 CPA 2012 s.13(2) 里语言障碍导致显失公平的判断风险。

## 8. 品牌语气与本地化边界（KE-CE-BRAND-01~04）

- **[编辑判断] 全球语气可保留**：3C 品牌资产来自一致的全球语气与产品名，本地化预算投在价格、
  库存、保修、支付与客服上回报最高；改 slogan 反而损失识别度。
- **[编辑判断] 不机翻**：产品名与系列名保留原文，只翻译描述性文字。写
  [Original model name] — 6.7-inch display, 5,000 mAh battery；机型名被机翻后搜不到也对不上 CA 型号。
- **[已核实] 最高级宣称**：CPA 2012 s.12(2)(c)/(n) 禁止声称并不具备的标准或品质。改成
  DxOMark score 148 (tested March 2026) 或 33W charge, 0–60% in 30 min (internal test)，保留报告。
- **[佐证] 节庆排期**：12 月 Christmas gifting、1 月与 9 月 back-to-school、斋月做晚间 offer；
  约 85% 基督徒 + 11% 穆斯林，宗教符号不做装饰，宗教梗不用作卖点。

## 9. 信息层级与表达自然度（KE-CE-CONT-01~05）

- **[佐证] 首屏给三件事**：约四分之三用户用手机访问。首屏写 [Model] · KSh 54,999 ·
  12-month warranty · Pay with M-Pesa，配正面产品图与 Compare 入口。
- **[佐证] 柔和 CTA**：用 See the phone / Compare models / Chat with us on WhatsApp；
  删掉 Hurry、Last chance、click here。
- **[编辑判断] 对比表**：固定行 Display / Chipset / Camera / Battery / Charging / SIM / Warranty，
  每格一个数值加单位。统一表格也能避免漏掉 240V 与 Type G 这类本地关键信息。
- **[已核实] 数量声明确切**：WMA 1999 标签规则 r.8(1) 禁止约数词。写 256 GB storage
  (usable 238 GB)、2 pieces in box、1.2 kg；不用 up to / approx.。
- **[已核实] 结算前可见条款**：CPA 2012 s.31(2) 要求在订立协议前提供接受与更正机会。
  Place order 上方放三行摘要并链接 Returns / Warranty / Privacy / Terms，勾选前可见。

## 10. 3C 不应套用小家电规则（防误报）

- **食品接触 / BPA / 厨房场景**：只适用于食品接触小家电；3C 页面没有这些证据时不得判断。
- **KEBS 标准标志**：3C 的电源类配件若在 KEBS 强制清单内才核对标准标志，不整体套用；
  无线与通信模块的准入看 CA，不看 KEBS。
- **公制与净含量**：净含量、公制标注只对预包装商品成立；裸机重量与屏幕尺寸属参数，不作标签判定。
- **规模基准**：Apple、Samsung 有全球门店与保修网络，不是中小企业必须项；benchmark 只用于找规则缺口。

## 11. 已知不确定项（待核）

- CA 已核准设备清单未抓取，单个型号是否已获型式核准需逐型号比对 CA 数据库。
- PVoC 适用 HS 编码清单未取得，3C 配件是否需 CoC 需逐批向检验机构确认。
- KEBS 强制标准对充电器、移动电源、电池的适用范围未逐项取得，只能写到「需核对标准号」。
- DPA 2019 一般条例（2021）与 ODPC 登记义务的具体门槛未核对，隐私表述只作最低限度告知。
- 本地分期合作方与设备融资利率无公开统一口径，示例金额仅作写法示范，不作报价。
