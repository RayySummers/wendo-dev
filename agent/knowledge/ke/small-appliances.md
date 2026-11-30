# 肯尼亚 · 小家电品类规则 v0.2

本文件是 `knowledge/ke/kenya.md`（国家知识库）的品类补充，供 retrieve_kb 在「肯尼亚 × 小家电」
场景检索。结构化规则与逐条来源见 `index.json`（36 条，含来源 URL + 访问日期 2026-11-29）。

置信标注：`已核实`=直接落在肯尼亚法条或官方来源上；`佐证`=复用团队国家知识库；
`编辑判断`=行业经验，不得表述为法规；`待核`=来源不足，仅作建议。

## 1. 语言与本地化表达（KE-LANG-01~05）

- **[佐证] 英式拼写统一**：colour / centre / organise / catalogue / travelled；日期写 12/03/2026
  或 12 March 2026。同一页混用 color 与 colour，本地读者会当成没校对过的机翻稿。
- **[已核实] 标签语言**：WMA 1999 标签规则 r.7(2)(a) 要求法定声明用英文或斯瓦希里语。
  只印中文的包装在清关与零售抽检都会被拦；主标签用英文，可并列 Swahili（Net weight / Uzito halisi）。
- **[已核实] 公制单位**：r.3(2) 下受管制商品只能按公制标注。写 1.8 L、700 W、2.4 kg、30 cm；
  英制可在公制之后括注（30 cm (12 in)），顺序不能颠倒。
- **[佐证] 斯瓦希里语问候**：Karibu 放首屏欢迎、Asante 放订单完成页即可；Sawa / Pole pole
  适合客服语气。不要把这几个词混进规格、保修与结算流程，年长受众尤其反感。
- **[佐证] Sheng 边界**：Fiti / Hapo sawa 只出现在面向城市青年的短视频里，配英文小字；
  商品页、客服话术与保修条款一律恢复标准英语。

## 2. 信任与合规资质（KE-TRUST-01~05）

- **[已核实] KEBS 标准标志**：Standards Act Cap. 496 s.10(6) 规定未获许可或不符合 KS 标准
  不得使用 standardization mark，s.10(8) 把违反许可条件定为犯罪。写许可号 + 品牌型号，
  并附包装实拍；未取证先删标志图，不要写「KEBS certified」。
- **[已核实] PVoC / CoC**：VoC Order 2005 要求清单内进口商品在原产国完成符合性验证并取得
  CoC，不合规批次由进口商承担费用退运或销毁（para. 6(2)）。预售页写 CoC 号与预计清关周数，
  不写 ready to ship。
- **[已核实] KS 标准号**：s.9(2) 允许部长以公报命令指定日期后禁止销售不符合 KS 的商品。
  引用前核对标准号与版本年份（Conforms to KS 1234:2020）；不确定就写 internal spec。
- **[已核实] 标签四要素**：r.7(1) 与 r.7(1) proviso (iii) 要求制造商名称地址、商品通用名、
  净含量；境外制造再进口的还须标肯尼亚进口商名称地址。四项与详情页参数表逐项对齐。
- **[已核实] DPA 2019 告知**：s.29 要求收集前告知目的、第三方接收方、控制者联系方式与
  数据主体权利；s.25(b)/s.26(a) 的透明性不能用「we value your privacy」打发。表单下给三行
  短说明 + 隐私政策链接 + privacy@[brand].co.ke。

## 3. 价格、税与促销表达（KE-PRICE-01~04）

- **[已核实] 价格指示**：TDA Cap. 505 s.4(2) 禁止任何可能被理解为「现价低于实际售价」的指示。
  划线价旁写 Was KSh 8,999 — now KSh 6,499 (valid 1–30 June 2026)，并保留同期成交记录。
- **[已核实] 6 个月 / 28 天推定**：s.4(3)(a)(ii) 对原价、建议零售价、此前售价设定推定，
  举证责任在作出指示的一方。留 6 个月价签与成交截图；做不到就改用 Launch price。
- **[已核实] 价格优势**：CPA 2012 s.12(2)(k) 禁止表示并不存在的价格优势。比价宣称要有同日、
  同型号、带时间戳的截图；否则删掉「最便宜」「比 Jumia 便宜」。
- **[编辑判断] 先令计价**：统一 KSh 12,999 (VAT included)，结算页分列 Subtotal / Delivery /
  Total。混用 USD 报价、或把 VAT 与运费留到 STK Push 才显示，是本地弃购与投诉的高发点。

## 4. 支付与结算习惯（KE-PAY-01~04）

- **[佐证] M-Pesa 优先**：M-Pesa 占本地移动支付交易量九成以上、用户超 4500 万；未集成
  M-Pesa 的平台面临极高弃购率。结算首屏并列 Lipa na M-Pesa 与 Pay with M-Pesa。
- **[编辑判断] STK Push 告知**：触发前在页面显示应付金额、收款方名称与 till / paybill 号，
  例：you will receive a prompt for KSh 6,499 to [Business Name] (Till 123456)。超时与取消给重试入口。
- **[佐证] 支付矩阵**：并列 M-Pesa、Airtel Money、Visa/Mastercard；货到付款设地域与金额上限
  （Available in Nairobi, Mombasa, Kisumu up to KSh 15,000），全额 COD 在本地拒收率高。
- **[已核实] 成交前更正**：CPA 2012 s.31(2) 要求订立互联网协议前给明确接受或拒绝机会，
  并提供更正错误的机会。保留可编辑地址与数量、二次确认页，写清取消窗口。

## 5. 配送与退换（KE-LOG-01~05）

- **[编辑判断] 分区时效**：Nairobi 1–2 working days；Mombasa & Kisumu 2–4；other counties
  3–7，注明截单时间（EAT）。统一写 2–3 days 会在雨季与选举期失守。
- **[佐证] 自提与 boda boda**：2024 年 Jumia 近六成订单来自农村，自提站是关键触点；城市里
  boda boda 是最常见的最后一公里。写取件码与逾期退回（held 7 days）。
- **[已核实] 交付时间**：CPA 2012 s.12(2)(i) 禁止明知无法按时交付却承诺具体时间。用区间并
  写影响因素：Estimated 3–5 working days after PVoC clearance。
- **[已核实] 退换条款**：s.5(3) 规定排除或变更法定默示担保的条款无效，写「不退不换」本身
  就是可被指出的条款问题。写 7-day return for unused items，并声明不影响法定权利。
- **[已核实] 可获得性**：s.12(2)(h) 禁止明知无法交付时表示可获得。库存用三态：In stock
  (Nairobi) / Pre-order (arrives in 3 weeks) / Out of stock，与仓库数量同步。

## 6. 客服与联络渠道（KE-SVC-01~04）

- **[佐证] WhatsApp Business**：本地消费者习惯在 WhatsApp 上确认细节、议价并下单。放 wa.me
  链接与 Typically replies in 10 minutes (Mon–Sat, 8:00–18:00 EAT)，配自动回复与离线留言。
- **[编辑判断] 本地联络信息**：页脚给 +254 电话、内罗毕实体地址、营业时间（EAT）。只留中国
  号码或 Gmail 邮箱会被当成一次性卖家。
- **[已核实] 备件与维修**：Competition Act 2010 s.55(b)(ii) 禁止就维修设施或备件可获得性
  作虚假表示。写清服务点与备件供应年限（parts stocked for 5 years）；没有就删宣称。
- **[佐证] 客服语言**：至少英语 + 斯瓦希里语（Support in English & Kiswahili）。只有中文的
  售后入口会把语言障碍变成 CPA 2012 s.13 显失公平判断里的不利因素。

## 7. 文化语境与节庆（KE-CUL-01~04）

- **[佐证] 宗教日历**：约 85% 基督徒 + 11% 穆斯林。复活节与圣诞做送礼与家庭场景，斋月做
  晚间与开斋时段 offer；不在大斋期与斋月日间推餐饮类硬促销。
- **[佐证] 民族呈现**：40 多个民族（基库尤、卢希亚、卡伦金、卢奥等）。素材混排不同面孔与
  姓名，文案写 Kenyan communities；删掉 tribe / tribal 的形容。
- **[佐证] 马赛与野生动物**：马赛珠饰、服饰需尊重且具体，与社区或授权方合作并注明来源；
  狮象意象用于国家自豪语境，但要搭配内罗毕城市生活，避免过度 safari 化。
- **[佐证] Harambee 叙事**：品牌故事用 we / together 框架，主视觉用多代家庭或社区共用场景。
  个人主义式的 win alone 叙事在本地共鸣很弱。

## 8. 信息层级与表达自然度（KE-CONT-01~05）

- **[佐证] 首屏三问**：约四分之三用户用手机访问。首屏给产品图、一句卖点、价格与
  Order on WhatsApp；公司故事与资质移到第二屏。
- **[佐证] 柔和 CTA**：用 Let's find the right one for you / Get your free quote /
  Chat with us on WhatsApp；删掉 Hurry、Last chance、act fast。
- **[编辑判断] 参数表**：固定行 Capacity / Power / Voltage / Dimensions / Noise / Warranty，
  每行一个数值加单位。这也是讲清 240V / 50Hz 与 Type G 插头的唯一位置。
- **[编辑判断] 品类词**：Health Pot → electric kettle，Stew Cooker → slow cooker，
  Food Menu → recipes。标题写 Electric Kettle (1.8 L)，原厂型号名保留原文。
- **[已核实] 数量声明确切**：WMA 1999 标签规则 r.8(1) 禁止暗示约数的词。写 1.8 L
  (measured to the fill line)、6 pieces；不用 about / up to / approx.。

## 9. 已知不确定项（待核）

- KEBS 强制标准清单与各品类对应 KS 标准号未取得（kebs.org 证书异常），只能写到「须核对标准号」。
- PVoC 适用 HS 编码与品类清单未取得，无法判断单个 SKU 是否在清单内，需逐批向检验机构确认。
- WMA 1999 r.3(1) 附表覆盖范围未逐 SKU 核对，公制要求的适用边界仍待核。
- CA 与 KEBS 对带无线模块小家电的管辖分界（是否需型式核准）需按型号向两机构确认。
- 本地小家电退货率与 COD 拒收率无公开统计，相关表述不写具体数字。
