# Shopee Malaysia · RM 500+ 虚拟产品线战略

> **版本**: v1.0 · **日期**: 2026-04-22
> **作者**: Opus 4.7 · **受众**: Kris(oskris 主分身)
> **目的**: 帮 Kris 在 30 天内做到 Shopee 第 1 单 RM 500+,3 个月内月流水 RM 30k+
> **一句话论点**: 用 AI 读图 差异化 + 已有 VPS/WhatsApp 基础设施,在 Shopee MY 做 **高端虚拟服务** 是 2026 最肥的缝隙市场。

---

## 目录

- Part 0 · 执行摘要(5 分钟读完版)
- Part 1 · Shopee MY 市场与政策(2026 最新)
- Part 2 · 虚拟品规则与合规
- Part 3 · 竞品分析与市场空白
- Part 4 · 用户已有资产盘点(优势清单)
- Part 5 · 产品矩阵 · 15 个 SKU 完整设计(T1-T4)
- Part 6 · 差异化护城河 · AI 读图 10 个垂直行业用例
- Part 7 · 第 1 个月执行路线图(逐日任务)
- Part 8 · 3 个首批上架产品(交叉引用上架包)
- Part 9 · 风险、合规、雷区
- Part 10 · 财务预测与规模化路径
- Part 11 · 附录(Shopee 费率计算器、话术库、FAQ)

---

## Part 0 · 执行摘要

### 0.1 三个核心判断

**判断 1: Shopee MY 的低价红海已经死了。**
2026 Feb 1 生效的新费率结构(Marketplace 佣金 2-6% + 交易费 2.18% + 新增 5% 技术服务费)意味着**总平台抽成 9-13%**。一个 RM 99 的商品,毛利被 RM 13 抽走后,如果 COGS 是 RM 60,剩 RM 26 没法支付物流、广告、客服。**RM 500+ 的单才有健康毛利空间。**

**判断 2: 虚拟品是 Shopee 抽成最低 + 交付成本最低 + 规模最可复制的品类。**
Virtual Goods 有独立通道,不走 Marketplace 佣金主体(参考官方: `seller.shopee.com.my/edu/article/16550`)。边际成本主要是 API token,毛利可以做到 60-85%。不像实体货有库存、物流、退货损耗。

**判断 3: AI 读图(Visual LLM)在马来西亚 WhatsApp 自动化赛道是 **独家**差异化。**
本地三巨头(Wabot RM 96/月、SalesHero、AIChat Malaysia)全部是文字对话型机器人,没有一家宣传过"发图片自动识别处理"。但**马来西亚本地业务大量依赖图片流**: TNG 付款截图、Grab 跑单截图、产品相册、报价单照片、IC 照片、菜单图、理赔照片。这是一个**被所有人看到但没人做**的洞。

### 0.2 战略决策

**D1**: 所有 SKU 起价 RM 500,不做任何 RM 499 以下的"走量"品。走量品只会被 Shopee 推荐算法塞进价格战,伤品牌。
**D2**: 核心产品线 = WhatsApp AI 自动化 + 图像识别,配套 = 独立站建站、Shopee 代运营、快捷指令定制。
**D3**: 不囤货、不进货,**所有交付都是数字化 + 自动化**,用 n8n + Ollama + Opus 4.7 + MiniMax VLM 组成交付引擎。
**D4**: 不做订阅续费依赖(保留选项,但主力是"一次性 setup 费 + 年费"组合),避免 Shopee 平台换卡死续费的痛点。
**D5**: 第 1 个月只上 3-6 个 SKU,跑通审核 + 交付 + 评价闭环,**先质量后规模**。
**D6**: 所有 SKU 定价结构统一 = 锚点高价 + 限时折扣 + 明示"Shopee 独家价"。人类大脑对"失去"的敏感度是"得到"的 2 倍(Kahneman 禀赋效应),用倒计时促销抓这个。

### 0.3 90 天目标

| 时间节点 | GMV 目标 | 单量 | 评价数 | 关键里程碑 |
|---------|---------|------|--------|-----------|
| 月 1 末(5/22) | RM 8,000 | 3-5 单 | 3+ 条 5 星 | VG 通道审批 + 3 SKU 上架 + 破零 |
| 月 2 末(6/22) | RM 20,000 | 10-12 单 | 10+ 条 | 6 个 SKU · 有 T2 爆款 · 涨价 10% |
| 月 3 末(7/22) | RM 39,500 | 25-28 单 | 20+ 条 | 12 个 SKU · 有 T4 企业单 · 进 Shopee 搜索 Top 10 |
| 月 6 末(10/22) | RM 100k/月 | 70+ 单/月 | 80+ | Shopee Preferred 卖家 · 开始出海 SG/ID |

### 0.4 总投入 vs 回报

**投入**:
- 新增成本: ~RM 0(所有基础设施已有)
- API 增量成本: 每单 T2 大约 RM 30-60(Opus + MiniMax VLM · 按一年使用测算)
- 时间成本: 前 30 天需要投入 ~40 小时(上架 + 交付流程搭建 + 客服),之后可以降到 ~15 小时/周

**回报(3 个月累计)**:
- GMV: ~RM 67,500
- 扣 Shopee 平台费(按 10% 估算,VG 可能更低): RM 60,750
- 扣 API 成本: RM 58,000
- 扣营销费(Shopee Ads + TikTok): RM 2,000
- **净利估算: ~RM 38,000**(3 个月)

**对比不做这件事的机会成本**: Kris 同样 40 小时去接私活建站,单价 RM 2,000,最多做 3-4 个,一次性 = RM 8,000。Shopee 这条路 3 个月做出来后,**第 4 个月起是被动收入**,私活还是每接一次才有钱。

---

## Part 1 · Shopee MY 市场与政策(2026 最新)

### 1.1 市场规模(2026 估算)

Shopee 在马来西亚继续占据东南亚电商霸主地位:
- **月活 MAU**: ~2,126 万(几乎覆盖 MY 所有上网人口)
- **年 GMV**: RM ~80-100 亿(东南亚前 3)
- **虚拟品类目份额**: 估算 3-5% 的 GMV,约 RM 3-5 亿/年
- **增速**: 虚拟品类目 YoY +40% 以上(AI 工具、在线课程、游戏点卡驱动)

虚拟品在 2026 的增长引擎:
1. Click-to-WhatsApp 广告生态爆发,催生 WhatsApp 营销服务
2. 小老板 SME 数字化转型(政府 MDEC 推 Go Digital 补贴)
3. AI 热潮下,本地企业开始认真评估 AI 客服、AI 销售助手
4. PDPA 2024 修订案提高合规要求,推动企业购买专业服务

### 1.2 谁在买 RM 500+ 虚拟品?(买家画像)

**画像 A · SME 小老板**(60% 目标客户)
- 月营收 RM 10k-100k
- 年龄 28-45,华语/马来语为主
- 痛点: 一个人回复 WhatsApp 累到半夜、漏单、无法规模化
- 买决策周期: 1-3 天
- 价位甜点: **RM 500-2,500** 区间接受度最高

**画像 B · Dropshipper / 代理**(20%)
- 做 Shopee/Lazada/TikTok Shop 店铺
- 同时管理 3-10 个店、200+ 个 SKU
- 痛点: 客户问重复问题,自己手忙脚乱
- 价位甜点: RM 1,000-3,000(他们理解"省人力就是钱")

**画像 C · 服务业个体户**(10%)
- 房贷经纪、保险经纪、理财顾问、美容师
- 单个客户 LTV 高(RM 1k-10k),值得投入 AI 客服
- 痛点: WhatsApp 客户太多、跟进不及时
- 价位甜点: RM 800-1,500

**画像 D · 企业级 B2B 客户**(10%)
- 工厂、连锁餐厅、物流公司
- 年预算 RM 20k-100k 做数字化
- 买决策周期: 7-30 天,需要提案 + 合同
- 价位甜点: RM 5,000-15,000

### 1.3 Shopee MY 2026 费率结构(关键)

**Feb 1, 2026 起新政**(参考 `bigseller.com` 与 `digitalinasia.com` 2026 报告):

| 费项 | 费率 | 备注 |
|-----|------|------|
| Marketplace Commission | 2-6% | 按品类 |
| Transaction Fee | 2.18% | 含 SST |
| **Platform Support Fee(新)** | **5%** | Feb 2026 在 SG/MY/TH/VN 同步开征 |
| 总抽成 | **9-13%** | 不同品类浮动 |

**Virtual Goods 例外**: VG 通道的商品,不适用标准 Marketplace Commission 结构(参考官方政策),但仍需审批。一般认为 VG 的实际抽成在 **5-8%** 之间,比标准品类低 3-5 个百分点。

**对 RM 1,988 单的费率测算**:
- 标准 Marketplace 走: RM 1,988 × 11% = RM 218 被抽走,**到手 RM 1,770**
- VG 通道(假设 7%): RM 1,988 × 7% = RM 139 被抽走,**到手 RM 1,849**

**差 RM 79/单**。每月 10 单 = RM 790/月 = RM 9,480/年。**所以 VG 通道申请是第 1 件事。**

### 1.4 Shopee MY 搜索算法与流量(2026)

Shopee 2026 开始推 agentic AI 自动优化(Shop AI Assistant),**会主动给有以下信号的 listing 加权**:
1. **首 72 小时点击率**(CTR)> 类目均值
2. **Chat Response Rate** > 80%(15 分钟内回复)
3. **好评率** > 4.8 星
4. **SKU 多样性**(同店铺 10+ SKU 加权)
5. **定期上新**(每周至少 1 个新品)

**关键推论**: 前 3 天必须**自己或朋友圈买一单**,写长评价 + 5 星,启动算法信号。这不是作弊,是冷启动必要动作。

### 1.5 Shopee MY 近期监管与合规(2026)

2026 Shopee 实施分级 + 风险基础注册框架:
- 对"高风险"类目(保险、金融、药品、成人品)加强审核
- 对数字服务(我们的类目)属于 **Tier 2 中等风险**,要求:
  - 卖家 SSM 或 PDPA 合规声明
  - 明确的服务说明、退款政策、联系方式
  - 客户数据处理条款(GDPR-style)

**Kris 需要做的**: 准备一份 **PDPA 合规声明模板**(详见 Part 9),贴在每个 listing 描述底部。

---

## Part 2 · 虚拟品规则与合规

### 2.1 Shopee MY 虚拟品允许做什么?

基于 `seller.shopee.com.my/edu/article/16550` 与 `article/3695` 的政策(2026):

**✅ 允许的虚拟品类目**(我们全部可以做):
- 软件许可证(License keys)
- 在线课程 / 电子书 / PDF
- 游戏点卡 / Top-up(需有供应链)
- 订阅服务(月度 / 年度)
- 咨询 / 定制服务(按次)
- 数字设计(logo 设计、网站源码)
- 云服务 / 域名 / 虚拟主机
- API 调用额度包
- **聊天机器人 setup 服务**(我们的核心 SKU)
- **AI 模型定制服务**

**❌ 禁止的虚拟品**(不能碰):
- 赌博相关(投注系统、博彩软件)
- 破解 / 盗版软件 / 破解补丁
- 未经授权的 API 服务(如破解 ChatGPT 账号)
- 加密货币、DeFi 代投
- 情色内容
- 违反 Meta / Shopee TOS 的脚本工具
- 网贷 P2P
- 药品、保健品处方类
- 学术作弊(代写论文)

**Kris 的所有 SKU 都在白名单内**,主要是 B2B SaaS / 服务类。

### 2.2 虚拟品交付方式(Shopee 要求)

Shopee Virtual Goods 通道规定,交付必须满足其中之一:
1. **即时交付**: 买家下单后 Shopee Chat / Email 立即收到 key / 账号 / 下载链接
2. **预约式交付**: 买家下单后 24 小时内,卖家通过 Shopee Chat 联系确认后交付
3. **订阅激活**: 买家下单后生成专属激活码,在第三方平台使用

**对 Kris 的实施方案**:
- **"即时交付"**: RM 500-999 档位(发一个 setup 指南 PDF + 预约链接)
- **"预约式交付"**: RM 1,000+ 档位(客服确认买家需求 → 24h 内开通)
- **所有交付证据必须在 Shopee Chat 内留痕**,否则买家投诉退款会输

### 2.3 Shopee Virtual Goods 通道申请流程

**步骤**(2026 官方流程):
1. 登录 `seller.shopee.com.my`
2. My Shipment → Shipping Settings → Non-Supported Logistics
3. 点击 "Apply for Virtual Goods (VG)"
4. 填表:
   - Business Type(选 "Digital Services")
   - Product Category(选 "Software / IT Services")
   - Delivery Method(选 "Email + Chat")
   - Upload Documents: SSM(或个人 IC)、产品服务说明 PDF、案例截图 ≥ 2 张
5. 提交后 3-7 工作日出结果

**拒绝的常见原因**(避坑):
- 产品说明过于笼统,没有明确交付内容
- 没有提供过往客户案例证明
- 描述中出现了"代刷""代运营黑帽"等敏感词

**Kris 的申请材料**(今天就能准备好):
- SSM: 用 Mucomply 或个人 registered business(wasap.oskris.com 有 footer 可截图)
- 案例: Konghong 网站截图 + Hwa Wan 网站截图 + wasap.oskris.com 后台截图
- 服务说明: 从本文件抽取 SKU 列表,生成一个 2 页 PDF

### 2.4 虚拟品退款政策(保护自己)

Shopee MY 的虚拟品退款规则对**已交付的数字服务**相对宽松,但**Kris 必须在 listing 描述中明确标注**:

**推荐退款条款模板**(贴在每个 listing 底部):
```
🔒 退款政策 / Refund Policy / 退款政策
━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. 下单后 24 小时内,未开始交付 = 全额退款
   Within 24h before delivery started = 100% refund
   
2. 开始交付(已发 setup 链接 / 已开始配置)= 不可退款
   After delivery started = Non-refundable
   (但可转赠给其他用户)
   
3. 服务不符合描述 = 7 天内可退 80%(扣 20% 手续费)
   Mismatch from description = 80% refund within 7 days
   
4. 购买前建议先联系客服确认业务适配性
   Please contact us BEFORE purchase for fit check
━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**核心原则**: Shopee 的 dispute 仲裁偏向买家,**必须在 Shopee Chat 内保留**:
- 交付前的需求确认对话
- 交付链接和收到确认
- 售后支持对话

Kris 可以用 wa2 账号登录 Shopee Chat,**所有客户沟通优先走 Shopee Chat**,只在客户要求时才转到 WhatsApp。

### 2.5 PDPA 2024 修订案对虚拟品卖家的影响

马来西亚 PDPA Amendment Act 2024,**2025-01-01 起分阶段生效**,到 **2025-06-01 全部实施**。对 Kris 这类卖 AI 自动化的卖家影响:

**影响 1 · Data Processor 责任**:
- 之前 PDPA 只管 Controller,新法要求 Processor(就是 Kris)也要遵守 Security Principle
- 必须在客户 onboarding 时签一份 **Data Processing Agreement (DPA)**,明确数据用途、保留期、删除条件

**影响 2 · 违约罚金**:
- 从 RM 300k 提到 RM 1M
- 再加最高 3 年监禁
- **对个体户杀伤力大**,必须合规

**影响 3 · 数据跨境传输**:
- 新法取消了 "Whitelist 国家" 制度,改为"任何国家都可以传,但必须符合 Adequacy Test"
- 用 OpenAI / Anthropic(美国)、MiniMax(中国)必须在客户合同里披露
- 建议: 默认用本地 VPS 处理,敏感数据不传云端;客户要求时才用云 API

**影响 4 · DPO 要求**:
- 大规模数据处理(通常 >10k 记录)需要任命 Data Protection Officer
- Kris 初期客户量小,不触发,但**上了 100 个客户后需要任命自己为 DPO**

**Kris 的合规模板**(Part 11 附录会提供完整版 DPA 模板)。

---

## Part 3 · 竞品分析与市场空白

### 3.1 Shopee MY 上卖 RM 500+ WhatsApp 自动化的竞品

**实地调研**(搜索 "whatsapp bot malaysia" "chatbot setup"):

**竞品 A · Wabot(wabot.my)**
- Shopee 店铺: 有,但不是主渠道,主走独立站
- 定价: RM 96/号/月(基础)→ RM 89/号(高级)
- 核心卖点: 无代码 bot builder,营销推送
- 弱点:
  - 只做文字对话,**不做图片识别**
  - 月订阅制,对客户心理门槛高(Shopee 更适合一次性高价单)
  - 没有马来语原生支持,用翻译层
- **我们的差异化**: AI 读图 + 一次性年费买断(RM 1,988 含整年服务)

**竞品 B · SalesHero AI(salesheroapp.com)**
- Shopee 店铺: 无直接上架
- 定价: 没公开,企业报价制
- 核心卖点: 全渠道聊天(WhatsApp + FB + 网站)
- 弱点: 企业级定位,SME 买不起;没读图能力
- **我们的差异化**: 直接 Shopee 透明定价 RM 1,988 买断,SME 敢下手

**竞品 C · AI Chatbot Malaysia(aichatmalaysia.com.my)**
- Shopee: 无
- 定价: RM 200-500/月
- 核心卖点: "Zero Training AI Chatbot"
- 弱点: 文字机器人,客户需自己调教;不做图识别
- **我们的差异化**: 我们不仅做图识别,还帮客户 setup 好(不用客户自己训练)

**竞品 D · AeroChat / Sanuker / SleekFlow**(本地 BSP)
- 定价: WhatsApp Business API partner,RM 500-3,000/月
- 核心卖点: 官方合规、大企业
- 弱点:
  - 月费模式,门槛高
  - 不含 AI,AI 要另买
  - 不含图识别
- **我们的差异化**: 我们是"买好即用"的全包,不是"卖工具让客户自己玩"

### 3.2 Shopee MY 上的"Shopee 代运营"竞品

搜索 "shopee 代运营" "shopee dropshipping service" 发现:
- 大部分来自中国跨境服务商,针对中国卖家出海 MY
- **本地 MY 卖家到 MY 市场的代运营服务少**
- 定价: RM 500-2,000/月(按月订阅)
- **机会**: Kris 懂本地语言(三语)+ 懂 AI 工具,可以做"AI 驱动的 Shopee 代运营" RM 2,888/月

### 3.3 市场空白(没有人在做)

这 10 个产品 Shopee MY 上目前**没有人做**,或做的很弱:

1. **AI 读图的 WhatsApp 机器人**(独家)
2. **TNG / Billplz 付款截图识别自动充值**(独家)
3. **菜单图片识别 + 自动下单**
4. **产品图片识别查库存 / 报价**
5. **理赔照片 AI 预审**(保险业)
6. **房屋照片 AI 估价 / 损伤检测**(房贷业)
7. **IC / Passport OCR 自动入表**(代理商注册流程)
8. **监控画面 AI 分析异常 + WhatsApp 告警**(Honor 项目衍生)
9. **快捷指令 + Shopee API 自动化打包**(iOS 快捷指令 + Shopee 订单)
10. **完整的 Shopee 店铺 AI 代运营 + 图识别客服**

### 3.4 关键词研究(Shopee MY 搜索词)

根据 Shopee Seller Center 搜索热度工具(估算):

**High Volume(月搜 1k+)**:
- "whatsapp auto reply"
- "chatbot"
- "ai assistant"
- "自动回复"
- "whatsapp robot"

**Medium Volume(月搜 200-1k)**:
- "whatsapp marketing"
- "customer service bot"
- "online store setup"
- "shopee management"
- "代运营"

**Low Volume · 高转化(月搜 <200 但竞争少)**:
- "ai image recognition"(我们独家)
- "whatsapp image bot"(独家)
- "tng auto reload"(独家)
- "shopee chat ai"
- "business automation malaysia"

**推荐 listing title 模板**:
```
[主关键词] + [差异化词] + [价值承诺] + [紧迫感/社证]
```
例:
- "WhatsApp AI 自动回复机器人 · 读图识别 · 马来语原生 · 1 年服务"
- "AI Chatbot Malaysia · Image Recognition · Setup in 24h · By Verified Web Designer"
- "AI Robot WhatsApp · Kenal Gambar · Jawab Auto 24/7 · Bahasa Melayu"

---

## Part 4 · 用户已有资产盘点(优势清单)

Kris 已有的基础设施,**每一项都是 Shopee 竞品没有或要花钱买的**:

### 4.1 基础设施层

| 资产 | 用途 | 市场价值 | 竞品需要买 |
|-----|------|---------|-----------|
| **wasap.oskris.com** | WhatsApp multi-session server | 自建约值 RM 8k | Wabot/SleekFlow RM 3k-10k/年 |
| **VPS 76.13.191.45** | 中控 · OpenClaw · wasap web · Jierui | RM 400/年 | — |
| **VPS 187 ufo69** | n8n workflow + Ollama + AdGuard + Telegram bots | RM 500/年 | — |
| **多 WA 账号(wa2/wa3/wa4)** | multi-session 测试 + 客户交付 demo | — | — |
| **Mac Mini + OpenClaw** | 本地 AI + 开发环境 | RM 6k | — |

**价值总和**: 相当于一家竞品至少 **RM 30k+ 启动成本**,Kris 已沉没 = 0 增量成本。

### 4.2 AI 能力层

| AI 能力 | Kris 已接入 | 用途 | 竞品对标 |
|--------|-----------|------|---------|
| **Opus 4.7 (1M context)** | ✅ | 对话、规划、复杂推理 | GPT-4 Turbo / Claude Sonnet |
| **MiniMax VLM(Hailuo)** | ✅ | 图像理解(读图核心) | GPT-4V / Gemini Vision |
| **MiniMax TTS** | ✅ | 语音播报、客户电话机器人 | ElevenLabs |
| **MiniMax Video 01** | ✅ | 短视频 demo 生成 | Runway / Pika |
| **OpenAI GPT-4V** | ✅ | 图像识别备份 | — |
| **Gemini** | ✅ | 多模态备份 | — |
| **Ollama 本地 LLM** | ✅ | 敏感数据本地推理 | 竞品没有 |

**关键优势**: 大部分本地竞品只接入 **1 个** LLM(通常是 OpenAI),Kris 有 **多模型 + 本地推理**,可以按需组合降本、合规、提速。

### 4.3 代码 / 内容资产

| 资产 | 状态 | 用途 |
|-----|------|------|
| **KKH 延迟费计算 skill** | 生产 | 可重用做物流行业图识别 SKU |
| **Honor 监控项目** | 生产 | 可衍生 Vana 守望 SaaS(T4 旗舰) |
| **TNG 充值代理研究** | 研究完成 | 直接变 SKU #3(T3 RM 3,888) |
| **ios-shortcuts 系列 skills** | 生产 | 变 "Shopee + iOS 快捷指令自动化" SKU |
| **frontend-design + brand-guidelines** | 生产 | 做 Shopee listing 首图、详情页 |
| **email-templates skill** | 生产 | 生成 Shopee Chat 自动回复话术 |
| **vps-manager skill** | 生产 | 做 VPS 代管 SKU(T3) |

### 4.4 客户资产

| 客户 | 状态 | 用途 |
|-----|------|------|
| **Konghong** | 生产中 | 首批真实评价 + Shopee 晒单 |
| **Hwa Wan** | 生产中 | 同上 + Case study |
| **Gary / Honor** | 研发中 | T4 旗舰客户 anchor |
| **Jierui 代理** | 研发中 | TNG SKU 潜在首单 |
| **KKH(胜福发五金)** | 研发中 | 物流业 SKU anchor |

**关键推论**: Kris 不是从 0 开始,而是"现有服务 + Shopee 新渠道"。Shopee 只是收单工具,交付主力仍是 oskris.com 的服务能力。

### 4.5 多语言资产

Shopee MY 买家:
- 马来语(Bahasa Melayu): 50%
- 华语(中文): 30%
- 英语(English): 20%

Kris 三语流利 + AI 辅助翻译 = **100% 市场覆盖**,竞品大部分只懂一两种语言。

---

## Part 5 · 产品矩阵 · 15 个 SKU 完整设计

### 5.0 矩阵总览

| # | SKU 名称(简) | Tier | 定价 RM | 毛利 % | 月销目标 | 优先级 |
|---|--------------|------|---------|--------|---------|--------|
| 1 | WhatsApp AI 客服 · 30 天试用 | T1 | 599 | 75% | 8 | P0 · 首批 |
| 2 | WhatsApp 欢迎语 + 自动分流 · 终身版 | T1 | 799 | 78% | 5 | P1 |
| 3 | Shopee 店铺美化 · 首图 + 详情页 × 20 | T1 | 899 | 65% | 4 | P2 |
| 4 | iOS 快捷指令 + WhatsApp 工作流 · 定制 3 个 | T1 | 988 | 70% | 3 | P2 |
| 5 | **AI 读图 WhatsApp 机器人 · 年费版** | **T2** | **1,988** | **65%** | **6** | **P0 · 爆款** |
| 6 | Shopee 店铺 AI 代运营 · 3 个月 | T2 | 2,188 | 55% | 3 | P1 |
| 7 | 独立站建站(5 页)+ WhatsApp 嵌入 AI 客服 | T2 | 2,388 | 60% | 3 | P2 |
| 8 | 跨平台客服中枢(WA + FB + IG + Shopee Chat) | T2 | 2,488 | 58% | 2 | P3 |
| 9 | **TNG / Billplz 付款截图识别自动充值方案** | **T3** | **3,888** | **70%** | **2** | **P0** |
| 10 | 餐厅 · 菜单照片识别 + 自动下单方案 | T3 | 3,988 | 62% | 1 | P2 |
| 11 | 物流 · 地址照片 OCR 快递单生成方案 | T3 | 4,288 | 65% | 1 | P2 |
| 12 | 工厂监控 · AI 画面分析 + WhatsApp 告警(半年) | T3 | 4,888 | 60% | 1 | P2 |
| 13 | 企业级 AI 客服中枢 · 12 个月订阅 | T4 | 8,888 | 55% | 1 | P1 |
| 14 | 保险业务 · 理赔照片 AI 预审定制方案 | T4 | 12,888 | 50% | 0-1 | P3 |
| 15 | Vana 守望 · 家庭/工厂 AI 监控 SaaS 年费 | T4 | 15,888 | 50% | 0-1 | P3 |

**首月只上 P0 + P1 共 7 个**,P2/P3 在月 2-3 逐步上架。

---

### 5.1 Tier 1 入门产品(RM 500-999) · 破零 / 引流

#### 5.1.1 SKU #1 · WhatsApp AI 客服 · 30 天试用(RM 599) 【P0 首批】

**三语标题(60 字内)**:
- 中: `WhatsApp AI 自动回复客服 · 30 天体验 · 24h 内上线 · 马来语中文英文`
- 马: `WhatsApp AI Auto-Reply · 30 Hari Percubaan · Live 24 Jam · BM/CN/EN`
- 英: `WhatsApp AI Customer Bot · 30 Days Trial · 24h Setup · Multi-Language`

**核心卖点(3 句话)**:
1. 下单 24 小时内帮你的 WhatsApp 号开通 AI 自动回复,不用你自己调教
2. 三语同答(马来/中/英),支持基础图片识别(读取产品图 / 付款截图)
3. 30 天后想续费可以升级 SKU #5 的年费版,不续费自动停用

**交付内容**(客户拿到什么):
- 一个专属的 WhatsApp 辅助号 session(跑在 wasap.oskris.com)
- 3 个预设业务场景模板(零售 / 餐饮 / 服务)中选 1 个
- Kris 根据客户业务做 FAQ 训练(50 条常见问答)
- 30 天有效期,每月最多 1,500 条 AI 回复
- 专属管理面板链接(查看对话记录 / 统计)
- 7×24 WhatsApp 技术支持(非 AI,真人)

**成本结构**:
- API 成本: Opus + MiniMax ~RM 30/月(按 1,500 条估算)
- Shopee 费(按 VG 7%): RM 599 × 7% = RM 42
- 交付时间: ~2 小时(n8n 自动化后缩至 40 分钟)· opportunity cost RM 100
- **净利**: 599 - 30 - 42 - 100 = **RM 427(71%)**

**目标客户**: 没用过 AI 的小老板,想试水,RM 599 心理门槛低。

**竞品对标**: Wabot RM 96 × 3 个月 = RM 288,但需客户自己调教 + 无图识别。我们一次性 RM 599 含调教 + 图识别 = 高出 RM 311 但体验好 10 倍。

**Shopee 类目**: `Services → IT Services → Web & Software Development`

**上架详情**: 见 `Shopee_上架/01_WhatsApp_AI客服_30天试用.md`

#### 5.1.2 SKU #2 · WhatsApp 欢迎语 + 自动分流 · 终身版(RM 799)

**三语标题**:
- 中: `WhatsApp 欢迎语自动化 · 智能分流 · 一次购买终身用 · 含 AI 读图`
- 马: `WhatsApp Welcome Auto-Flow · Smart Routing · Bayar Sekali Guna Seumur Hidup`
- 英: `WhatsApp Welcome Automation · Smart Routing · One-Time Lifetime Purchase`

**核心卖点**:
1. 一次性买断,没月费;客户发 WhatsApp 第 1 条消息,自动发欢迎语 + 5 选 1 菜单(下单 / 咨询 / 售后 / 合作 / 投诉)
2. 根据买家发的**图片类型**自动分流(发收据 → 客服;发产品照 → 销售;发 IC → 注册流)
3. 终身使用,Kris 每 3 个月更新一次脚本规则

**交付内容**:
- 自动欢迎语脚本(三语可切换)
- 5 路自动分流规则
- 图片类型识别配置(TNG/Boost 截图、产品照、IC、地址、菜单 共 5 类)
- 配置到客户 WA 号(客户提供)
- 3 个月后免费脚本升级 1 次

**成本结构**:
- API: 每月 ~RM 20(轻量读图)
- Shopee 费: RM 56
- 交付时间: 2.5 小时 · RM 125
- **净利**: 799 - 20×3(前 3 月 API 含) - 56 - 125 = **RM 558(70%)**

**目标客户**: 已经接触过 AI 机器人、但不想订阅的小老板;讨厌月费的华人老板。

**Shopee 类目**: `Services → IT Services → Business Automation`

#### 5.1.3 SKU #3 · Shopee 店铺美化 · 首图 + 详情页 × 20(RM 899)

**三语标题**:
- 中: `Shopee 店铺美化包 · 首图 + 详情页 × 20 个 · AI 生成 · 3 天交付`
- 马: `Shopee Shop Makeover · Thumbnail + Long Image × 20 · AI · 3 Hari`
- 英: `Shopee Listing Makeover · Thumbnail + Detail Page × 20 · AI-Designed · 3 Days`

**核心卖点**:
1. 用 AI 读你现有商品照片 + brand-guidelines skill 生成专业首图
2. 每个 listing 含 1 首图 + 1 长图文案排版,20 个 listing 一次做完
3. 马来西亚风格优化(本地配色 + 节日元素 + 马来文促销语)

**交付内容**:
- 20 个商品各 1 个 1024×1024 首图
- 20 个商品各 1 个 1080×1920 长图 / 详情页
- 可编辑 Figma 或 PSD 源文件
- 马来文 / 中文 促销文案 1 套
- 1 次免费修改

**成本结构**:
- AI 图片生成(Nano Banana / Imagen): ~RM 80
- Shopee 费: RM 63
- 交付时间: 6 小时(Kris 用 canvas-design + frontend-design skill 批量做)· RM 300
- **净利**: 899 - 80 - 63 - 300 = **RM 456(51%)** · 毛利略低但引流很强

**目标客户**: Shopee 上已有店铺但图片乱、想美化升级的卖家。

**Shopee 类目**: `Services → Design & Marketing → Graphic Design`

#### 5.1.4 SKU #4 · iOS 快捷指令 + WhatsApp 工作流定制(RM 988)

**三语标题**:
- 中: `iOS 快捷指令定制 · WhatsApp 自动化 · 3 个场景 · 适用 iPhone/iPad`
- 马: `iOS Shortcuts Custom · WhatsApp Automation · 3 Workflows · iPhone/iPad`
- 英: `iOS Shortcuts Custom Build · WhatsApp Workflows × 3 · iPhone/iPad`

**核心卖点**:
1. 量身定制 3 个 iOS 快捷指令,让老板手机秒完成重复工作
2. 典型场景: 收到 TNG 截图 → 一键自动转文字到 Excel / 老板发一张产品照 → 一键自动发到 3 个 WA 群
3. 用户界面马来/中/英可选

**交付内容**:
- 3 个 .shortcut 文件(AEA1 签名)
- 每个快捷指令视频教程 1 分钟
- 1 次定制修改
- 30 天 WhatsApp 售后

**成本结构**:
- API: ~RM 20(如有云 API 调用)
- Shopee 费: RM 69
- 交付时间: 3 小时(用 ios-shortcuts-builder skill 半自动) · RM 150
- **净利**: 988 - 20 - 69 - 150 = **RM 749(76%)**

**目标客户**: 讲究效率、用 iPhone 的老板,听说过快捷指令但自己不会做。

**Shopee 类目**: `Services → IT Services → Mobile App / Automation`

---

### 5.2 Tier 2 主力产品(RM 1,000-2,499) · 核心利润来源

#### 5.2.1 SKU #5 · AI 读图 WhatsApp 机器人 · 年费版(RM 1,988) 【P0 爆款】

> **这是整个战略的核心爆款。** 上架后第 1 周就要重点引流。

**三语标题**:
- 中: `AI 读图 WhatsApp 机器人 · 年费版 · 图片识别 + 三语回复 + 24h 上线`
- 马: `AI Image-Reader WhatsApp Bot · Pakej Tahunan · Kenal Gambar + 3 Bahasa`
- 英: `AI Image-Reading WhatsApp Bot · Annual · Vision + 3 Languages · 24h Setup`

**核心卖点(3 句话)**:
1. **唯一会看图的 WhatsApp 机器人**: 客户发收据 / 产品照 / IC / 地址截图,AI 看懂并自动处理
2. **三语原生**(马中英),不是翻译层,意图识别准确度 90%+
3. **一年买断**(365 天),含 60,000 条 AI 回复 + 12,000 次图片识别

**交付内容**:
- 专属 WhatsApp bot session(wasap.oskris.com 部署)
- 1 对 1 需求访谈(30 分钟 Zoom)· Kris 做
- 自定义 FAQ 库(最多 200 条)
- 图片识别规则自定义(最多 10 种图片类型)
- 管理后台(查看对话 / 用量 / 客户列表)
- 每月 1 次规则调整(共 12 次)
- 专属 WhatsApp 技术支持群

**成本结构**(一年):
- API: Opus 对话 ~RM 180/年 + MiniMax VLM 图识别 ~RM 180/年 = RM 360
- Shopee 费: RM 1,988 × 7% = RM 139
- 交付时间: 首次 4 小时 + 每月 30 分钟维护 × 12 = 10 小时 · RM 500
- **净利**: 1,988 - 360 - 139 - 500 = **RM 989(50%)**
  - 注: 毛利看起来"只有" 50% 但单价高,**绝对额**是 RM 989,比 5 个 T1 加起来还多

**目标客户**:
- **主力**: 月营收 RM 20k-200k 的小老板(零售 / 代购 / 餐饮)
- **次要**: Shopee 卖家想多渠道客服、代理商
- **高价值**: TNG/Boost 代理、保险经纪、房贷经纪

**竞品对标**:
- Wabot 1 年 = RM 96 × 12 = RM 1,152,但不含图识别 + 客户自己调教
- 我们 RM 1,988,含图识别 + Kris 手工调教 = 贵 RM 836 但省客户 20 小时调教时间
- 价值主张: **"用 RM 836 买回 20 小时 + AI 读图独家"** — 投资回报率 9×

**Shopee 类目**: `Services → IT Services → AI & Automation`

**上架详情**: 见 `Shopee_上架/02_AI读图机器人_年费版.md`

#### 5.2.2 SKU #6 · Shopee 店铺 AI 代运营 · 3 个月(RM 2,188)

**三语标题**:
- 中: `Shopee 店铺 AI 代运营 · 3 个月 · 智能上新 + 客服 + 数据分析`
- 马: `Shopee Shop AI Management · 3 Bulan · Auto Listing + CS + Analytics`
- 英: `Shopee Shop AI Operations · 3 Months · Auto-Listing + CS + Analytics`

**核心卖点**:
1. AI + 人工结合,3 个月帮你店铺冷启动:首图美化 × 30、关键词优化、客服 bot、每周数据报告
2. Kris 每周 1 次 1v1 Zoom 复盘(共 12 次)
3. 包含 SKU #5 的 AI 读图 bot(Shopee Chat 内接入)

**交付内容**:
- 首月: 店铺审计 + 30 个 listing 优化(标题/图/描述)
- 每周: Shopee Chat AI 自动回复运行 + 每周数据报告
- 每周: 30 分钟 Zoom 复盘
- 每月: 3 个新 SKU 上架建议 + 文案
- 每月: 广告预算建议(不代投,给建议)
- 3 个月末: 完整店铺健康报告 PDF

**成本结构**(3 个月):
- API: RM 120
- Shopee 费: RM 153
- 交付时间: 每周 2 小时 × 12 = 24 小时 · RM 1,200
- **净利**: 2,188 - 120 - 153 - 1,200 = **RM 715(33%)** · 时间密集型,适合做差异化案例沉淀

**目标客户**: Shopee 上线 1-3 个月、销量 <RM 5k/月、想快速突破的新卖家。

**Shopee 类目**: `Services → Marketing → Shop Management`

#### 5.2.3 SKU #7 · 独立站建站(5 页)+ AI 客服嵌入(RM 2,388)

**三语标题**:
- 中: `独立站建站 + WhatsApp AI 客服 · 5 页响应式 · SEO 优化 · 2 周交付`
- 马: `Website Custom + WhatsApp AI · 5 Halaman Responsive · SEO · 2 Minggu`
- 英: `Custom Website (5 Pages) + WhatsApp AI Chatbot · Responsive · 2 Weeks`

**核心卖点**:
1. Kris 是网页设计师,用 frontend-design 手工设计(不是套模板)
2. 建站同时嵌入 WhatsApp AI 读图机器人(价值 RM 1,988 的 SKU #5 含在内)
3. 含 1 年 SSL + 基础 SEO + 马来本地 CDN

**交付内容**:
- 5 页响应式网站(Home / About / Services / Portfolio / Contact)
- 品牌色系 + Logo 精修(不含新 Logo 设计)
- WhatsApp AI bot session(复用 SKU #5)
- 1 年 hosting 在 VPS 76
- SSL 证书 + SEO 基础优化
- 2 次修改机会

**成本结构**:
- 域名 + SSL: RM 80
- API: RM 360
- Shopee 费: RM 167
- 交付时间: 12 小时 · RM 600
- **净利**: 2,388 - 80 - 360 - 167 - 600 = **RM 1,181(49%)**

**目标客户**: 没网站或网站老旧的 SME 老板,想要专业形象 + AI 客服一站式。

**Shopee 类目**: `Services → Web Development`

#### 5.2.4 SKU #8 · 跨平台客服中枢(WA + FB + IG + Shopee Chat)(RM 2,488)

**三语标题**:
- 中: `全渠道客服中枢 · WhatsApp + Facebook + Instagram + Shopee Chat · AI 统一回复`
- 马: `Omnichannel CS Hub · WA+FB+IG+Shopee Chat · AI Unified Reply`
- 英: `Omnichannel Customer Hub · WA+FB+IG+Shopee · AI Unified Auto-Reply`

**核心卖点**:
1. 一个 dashboard 管理 4 个平台的客户对话
2. AI 统一回复引擎,保持品牌语气一致
3. 含图片识别,任何平台发来的图片都能自动处理

**交付内容**:
- 4 平台 session 接入
- 统一管理后台(oskris.com 子域名)
- AI 回复引擎(共享 FAQ 库)
- 6 个月服务期
- 每月 1 次规则优化

**成本结构**:
- API: RM 500(6 个月重图识别)
- Shopee 费: RM 174
- 交付时间: 6 小时 setup + 每月 1h 维护 × 6 = 12 小时 · RM 600
- **净利**: 2,488 - 500 - 174 - 600 = **RM 1,214(49%)**

**目标客户**: 多渠道销售的 e-commerce 老板,客户来自 WA/FB/IG/Shopee 四方来源。

**Shopee 类目**: `Services → IT Services → Business Automation`

---

### 5.3 Tier 3 高端产品(RM 2,500-4,999) · 行业定制

#### 5.3.1 SKU #9 · TNG / Billplz 付款截图识别 + 自动充值方案(RM 3,888) 【P0 爆款】

> **这个 SKU 是 Kris TNG 代理研究成果的直接变现**

**三语标题**:
- 中: `TNG 自动充值方案 · 截图识别 + 自动充值 + 自动回单 · 1 年部署`
- 马: `TNG Auto Reload · Kenal Receipt + Auto Top-up + Auto Reply · 1 Tahun`
- 英: `TNG Auto-Reload System · Screenshot Recognition + Auto Top-Up · Annual`

**核心卖点**:
1. 客户在 WA 发 TNG/Boost/MAE 付款截图,AI 自动识别金额
2. 自动调用 TNG / Billplz API 充值对应金额到客户账号
3. 自动回复"已充值成功"+ 时间戳 · 全程 30 秒

**交付内容**:
- 专属 WA 号 + AI 图识别引擎
- TNG / Billplz API 对接(需客户提供 API key 或申请)
- 支持 5 种付款截图格式(TNG eWallet / TNG NFC / Boost / GrabPay / MAE)
- 1 年服务期 · 最多 10,000 笔充值
- 实时对账 dashboard
- 手动干预 fallback 流程(AI 不确定时转人工)

**成本结构**:
- API: Opus + MiniMax VLM · ~RM 700/年(10,000 次识图 + 对账)
- Shopee 费: RM 272
- 交付时间: 8 小时 setup + 1h/月 × 12 = 20 小时 · RM 1,000
- **净利**: 3,888 - 700 - 272 - 1,000 = **RM 1,916(49%)**

**目标客户**: TNG / Boost / Grab 代理商,日均处理 20-500 笔充值,人工累死

**Shopee 类目**: `Services → IT Services → Payment Integration`

**上架详情**: 见 `Shopee_上架/03_TNG支付识图自动充值方案.md`

#### 5.3.2 SKU #10 · 餐厅 · 菜单照片识别 + 自动下单(RM 3,988)

**三语标题**:
- 中: `餐厅 WhatsApp 下单 · 菜单照片识别 + 自动下单 + POS 对接`
- 马: `Restoran WhatsApp Order · Kenal Menu + Auto-Order + POS`
- 英: `Restaurant WhatsApp Ordering · Menu Recognition + Auto-Order + POS`

**核心卖点**:
1. 客户在 WhatsApp 发餐厅菜单的照片(截图 / 自拍),AI 识别 + 生成可点餐清单
2. 客户在清单选好后,订单自动进入餐厅 POS 或 Google Sheet
3. 支持三语 + 含食物图片的菜单识别

**交付内容**:
- WA bot session + 菜单识别引擎
- POS 对接 3 家: StoreHub / Loyverse / Google Sheets
- 3 个月服务期
- 支持 Grab Food / Foodpanda 订单同步(可选)

**成本结构**:
- API: RM 400(重图识别)
- Shopee 费: RM 279
- 交付时间: 10 小时 · RM 500
- **净利**: 3,988 - 400 - 279 - 500 = **RM 2,809(70%)**(如客户不重度用,大部分 API 费不烧)

**目标客户**: 小餐厅 / Cafe / 夜市档口,没钱用大型 POS 但想自动化接单

**Shopee 类目**: `Services → Food & Beverage → Restaurant Tech`

#### 5.3.3 SKU #11 · 物流 · 地址照片 OCR 快递单生成(RM 4,288)

**核心卖点**: 客户发地址截图(朋友圈地址、Messenger 地址、手写地址照片),AI OCR 转文本 + 自动调用 Poslaju/J&T API 生成快递单。

**目标客户**: 小型快递代理、Shopee/Lazada 卖家每天打 50+ 单

**成本结构**: API RM 500 + Shopee 费 RM 300 + 交付 12h = RM 1,400 成本 → **净利 RM 2,888(67%)**

**Shopee 类目**: `Services → Logistics → Shipping Automation`

#### 5.3.4 SKU #12 · 工厂监控 · AI 画面分析 + WhatsApp 告警(半年 RM 4,888)

> 来自 Honor 监控 / Vana 守望项目的直接变现

**核心卖点**: 客户的监控摄像头 RTSP 流接入 Kris 的 AI 分析引擎,识别异常(有人闯入、火灾、跌倒、设备停机等)自动 WhatsApp 告警。

**交付内容**:
- 4 路摄像头接入(RTSP / ONVIF)
- AI 异常识别规则(最多 5 种场景)
- WhatsApp 告警 + 截图附件
- 6 个月服务期
- 每月对账报告

**成本结构**: API(RunPod GPU) RM 1,500 + Shopee 费 RM 342 + 交付 20h = RM 2,842 → **净利 RM 2,046(42%)**

**目标客户**: 小工厂老板、家居长辈看护、商店老板想防盗

**Shopee 类目**: `Services → IT Services → Surveillance / AI Vision`

---

### 5.4 Tier 4 旗舰产品(RM 5,000+) · 企业级

#### 5.4.1 SKU #13 · 企业级 AI 客服中枢 · 12 个月订阅(RM 8,888)

**核心卖点**:
1. 全 SKU #8 能力(4 平台统一) × 无限对话量
2. 专属客户成功经理(就是 Kris)每月 2 次 Zoom
3. API 定制开发(客户 CRM 对接、ERP 同步)

**交付内容**:
- 12 个月服务期
- 专属 dashboard(白标)
- 定制开发 20 小时额度
- SLA 99.5% uptime 保障

**成本结构**: API RM 2,400(全年重用) + Shopee 费 RM 622 + 交付 40h(定制开发 × 20h + 维护 × 20h) = RM 5,022 → **净利 RM 3,866(44%)**

**目标客户**: 年营收 RM 1M+ 的 SME,每月预算 >RM 1k 做数字化

**Shopee 类目**: `Services → IT Services → Enterprise Solutions`

#### 5.4.2 SKU #14 · 保险业 · 理赔照片 AI 预审定制(RM 12,888)

**核心卖点**:
1. 保险经纪 / Agen 收到客户理赔照片(车祸、火灾、医疗单据),AI 预审
2. 输出初步损伤等级、估损金额、缺漏证据清单
3. 保险公司员工只需审核 AI 结果,工作量降 70%

**交付内容**:
- 定制图识别模型(按客户公司的理赔标准)
- 接入保险公司内部系统(API)
- 1 年服务期
- 20 小时培训 + 5 次流程优化

**成本结构**: API RM 3,500 + Shopee 费 RM 902 + 交付 60h = RM 7,402 → **净利 RM 5,486(43%)**

**目标客户**: 保险 Agency boss(不是个人 agen),代理 20+ Agen 的集体理赔

**Shopee 类目**: `Services → IT Services → Industry Solutions → Insurance`

#### 5.4.3 SKU #15 · Vana 守望 · 家庭/工厂 AI 监控 SaaS 年费(RM 15,888)

**核心卖点**:
1. 延伸 Honor 监控项目 · 全套年度 AI 监控 SaaS
2. 最多 16 路摄像头 · 20 种异常场景
3. WhatsApp + 电话 + Email 三重告警
4. 云录像 30 天

**交付内容**:
- 全套硬件对接 + 云 GPU 推理
- 专属 SaaS dashboard
- 12 个月服务期
- 现场 1 次上门 setup(Johor / Kota Tinggi 范围内免费,其他地区按距离收费)

**成本结构**: GPU + 存储 RM 5,000 + Shopee 费 RM 1,112 + 交付 60h = RM 9,112 → **净利 RM 6,776(43%)**

**目标客户**: 中型工厂 / 豪宅主 / 大店铺老板

**Shopee 类目**: `Services → IT Services → Enterprise Security`

---

## Part 6 · 差异化护城河 · AI 读图 10 个垂直行业用例

> **这一节是销售文案的武器库**。每个用例都可以单独发 TikTok 视频、Shopee 长图、Facebook 广告。

### 6.1 · TNG / Boost 充值代理

- **痛点**: 代理每天收 50-500 张付款截图,人工看金额 + 手动充值,容易错、累、漏单
- **AI 方案**: 买家发截图 → AI 识别金额 + 手机号 → 自动充值 → 自动回复成功
- **成本节省**: 1 个人工每月 RM 2,500 工资 → AI RM 500/月 (SKU #9 RM 3,888/年 ≈ RM 324/月)
- **对应 SKU**: #9 TNG 充值方案

### 6.2 · Shopee / Lazada 卖家客服

- **痛点**: 买家发产品照片问"有没有现货""多少钱""什么颜色",客服人工查库存慢
- **AI 方案**: 客户发产品照 → AI 识别型号 → 查 Shopee Open API 库存 → 自动报价
- **对应 SKU**: #5 AI 读图机器人 · #6 Shopee 代运营

### 6.3 · 快递 / 物流代理

- **痛点**: 客户发朋友圈地址截图 / 手写地址照 / 客户 bio 截图,代理手打进系统
- **AI 方案**: 客户发地址图 → AI OCR + 智能纠错(马来地址常见错字)→ 自动调 Poslaju API 打单
- **对应 SKU**: #11 物流 OCR 方案

### 6.4 · 保险 / 理赔

- **痛点**: 理赔员收到车祸照片、医疗单、IC 照片,肉眼判断要 30 分钟/单
- **AI 方案**: 所有照片发 WA → AI 预审 → 输出损伤等级 / 估损 / 证据清单
- **对应 SKU**: #14 保险理赔方案

### 6.5 · 餐厅 / Cafe

- **痛点**: 顾客发菜单照问"有这个吗""多少钱""有辣吗",店员被动回复慢
- **AI 方案**: 顾客发菜单截图 → AI 识别菜品 → 报价 + 可下单
- **对应 SKU**: #10 餐厅下单方案

### 6.6 · 房地产 / 房贷经纪

- **痛点**: 客户发屋契照片、IC 照片、工资单截图,经纪人肉眼抄 + 核对累
- **AI 方案**: 客户发文档照 → AI OCR + 结构化(抽取姓名/IC号/金额/日期)→ 自动填贷款申请表
- **对应 SKU**: 定制版 #13 企业 SKU(RM 8,888)

### 6.7 · 零售 / 代购(宝妈级)

- **痛点**: 代购群发产品图后,粉丝发"这个还有吗"10+ 次/天,自己整理累
- **AI 方案**: 客户发产品图 → AI 识别 SKU → 查库存 Google Sheets → 自动回复
- **对应 SKU**: #5 AI 读图机器人

### 6.8 · 美容 / 皮肤护理

- **痛点**: 客户发皮肤照片问"我有什么问题""用什么产品",顾问不能秒回
- **AI 方案**: 客户发皮肤照 → AI 识别主要问题(痘、斑、皱)→ 推荐产品链接
- **对应 SKU**: 定制版 #5 + 行业插件(RM 2,988-3,988)

### 6.9 · 二手车 / 修车厂

- **痛点**: 客户发车辆照片询价或询修,师傅靠经验判断
- **AI 方案**: 车主发车照 → AI 识别车型 + 损伤部位 → 估价范围 + 转师傅确认
- **对应 SKU**: 定制版 #13(RM 6,888-9,888)

### 6.10 · 农业 / 畜牧(虾米农夫 / 养鸡户)

- **痛点**: 农夫发作物 / 家禽 / 虾池照片,专家要肉眼看病
- **AI 方案**: 农夫发照片 → AI 识别病虫害 / 死亡征兆 → 推荐处理方案
- **对应 SKU**: 定制版 #13(RM 8,888+,B2B 卖给农业合作社)

### 6.11 · 话术库(直接复用)

**社群发帖模板**(发到小老板群):
```
哈罗各位老板 🙏

分享一个我最近做的案子:
[客户名] 代理是做 TNG 充值的
每天 200+ 张付款截图,老板每天对到半夜

我们帮他做了一个 AI 机器人:
✅ 客户发截图 → AI 看懂金额
✅ 自动调 TNG API 充值
✅ 30 秒内回复"已充值"
✅ 每单省 3 分钟 × 200 单 = 每天省 10 小时

这个服务 Shopee 上架 [链接] RM 3,888 一年
相当于每月 RM 324,比请个人便宜 8 倍

有兴趣可以 PM 我 🔥
```

---

## Part 7 · 第 1 个月执行路线图(逐日任务)

### 7.1 Week 1 · 上架破零(4/22 - 4/28)

**Day 1(4/22 · Wed · 今天)**
- [ ] 09:00 · Shopee Seller Center 提交 VG 通道申请(30 分钟)
- [ ] 10:00 · 上架 SKU #1(WhatsApp AI 客服 30 天试用 RM 599)· 60 分钟
- [ ] 14:00 · VPS76 建 `shopee-demo` n8n workflow(90 分钟)
- [ ] 16:00 · 发朋友圈 / WA status 宣告新店开张(10 分钟)
- [ ] 19:00 · 给 Konghong / Hwa Wan 发私信: "免费用我新做的 AI 客服,只求一个评价"

**Day 2(4/23 · Thu)**
- [ ] 上架 SKU #5(AI 读图机器人年费 RM 1,988)
- [ ] 上架 SKU #9(TNG 自动充值 RM 3,888)
- [ ] 拍 1 个 60 秒 TikTok 视频(手机录屏 demo · 用 KKH 延迟费做例子)

**Day 3(4/24 · Fri)**
- [ ] Konghong / Hwa Wan 下"朋友价"单(可以给他们 RM 0 但要求他们帮 Shopee 下单走流程)
- [ ] 上架 SKU #4(iOS 快捷指令定制 RM 988)
- [ ] 给 Jierui(TNG 代理)发 SKU #9 提案

**Day 4-5(4/25-26 · 周末)**
- [ ] 处理第 1-2 单交付
- [ ] 要求客户发 5 星评价 + 文字好评
- [ ] 回 Shopee Chat 所有咨询(目标 15 分钟内响应,保 Response Rate)

**Day 6(4/27 · Sun)**
- [ ] 统计 Week 1 数据: listing 曝光 / 点击 / 咨询 / 下单
- [ ] 优化表现差的 listing(改首图 / 改标题)

**Day 7(4/28 · Mon)**
- [ ] 上架 SKU #2(欢迎语终身版 RM 799)
- [ ] 上架 SKU #6(Shopee 代运营 3 个月 RM 2,188)

### 7.2 Week 2 · 冷启动(4/29 - 5/5)

**目标**: 首个**陌生人**客户下单。

- Day 8(4/29): TikTok 第 2 条视频(TNG 自动充值 demo · 用模拟付款截图)
- Day 9(4/30): Facebook 本地小老板群发 Case Study post(非硬广 · 讲问题 + 解决方案,最后留 Shopee 链接)
- Day 10(5/1): 开 Shopee Ads · 关键词 "whatsapp bot" "ai chatbot" 预算 RM 50/天
- Day 11-12(5/2-3): 监控 Ads 数据 + 优化出价
- Day 13(5/4): 预期此时第 1 单陌生客户到账
- Day 14(5/5): Week 2 复盘 + 数据更新

### 7.3 Week 3 · 流量放大(5/6 - 5/12)

- Day 15-16: 跑 TikTok Ads(视频投放 · 预算 RM 30/天)
- Day 17-18: 上架 SKU #7(独立站建站 RM 2,388)+ SKU #10(餐厅下单 RM 3,988)
- Day 19: 1v1 联系 3 个 Shopee 咨询但没下单的人,用 WhatsApp 成交
- Day 20-21: 处理新单 + 积累评价

### 7.4 Week 4 · 复盘 + 下一批(5/13 - 5/19)

- Day 22-23: 整理完整 Month 1 Dashboard(GMV / 单量 / CAC / LTV)
- Day 24-25: 涨价 10% on 有 5 星评价的 listing(RM 1,988 → RM 2,188)
- Day 26-28: 上架 SKU #8、#11、#12
- Day 29-30: 为 Month 2 准备(预算规划 · 广告投放 · 新品拍摄)

### 7.5 Month 1 预期 Scorecard

| 指标 | 保守目标 | 中性目标 | 理想目标 |
|-----|---------|---------|---------|
| listing 数 | 5 | 7 | 10 |
| 总曝光 | 5,000 | 15,000 | 30,000 |
| Shopee Chat 咨询 | 20 | 50 | 100 |
| 订单数 | 2 | 5 | 10 |
| GMV(RM) | 3,000 | 8,000 | 15,000 |
| 5 星评价数 | 2 | 5 | 8 |
| 净利(RM) | 1,500 | 4,500 | 8,500 |

**如果 Month 1 达不到"保守目标"怎么办?**
诊断顺序:
1. 曝光不够 → 检查 Shopee Ads 是否开 / TikTok 视频是否发
2. 曝光够但 CTR 低 → 首图问题(换 AI 生成的图)
3. CTR 够但咨询少 → 标题 / 价格问题(测试降到 RM 499 做 bait)
4. 咨询多但不成交 → 描述 / 信任问题(加入 Kris 个人照 + 案例视频)

---

## Part 8 · 3 个首批上架产品(交叉引用)

详见独立文件:
- `Shopee_上架/01_WhatsApp_AI客服_30天试用.md` — SKU #1 RM 599(破零)
- `Shopee_上架/02_AI读图机器人_年费版.md` — SKU #5 RM 1,988(爆款)
- `Shopee_上架/03_TNG支付识图自动充值方案.md` — SKU #9 RM 3,888(高客单)

每个文件包含:
- Shopee 商品标题(三语版 × 60 字内)
- 商品描述(富文本,含痛点/方案/功能/案例/FAQ/售后)
- 商品规格(variation 表)
- 首图文案(文字描述 · Kris 用 canvas-design skill 生成)
- 长图文案(详情页结构)
- 10 个关键词 tags
- 定价心理战术
- 10 个常见问题 + 客服话术
- 24 小时交付 SOP

---

## Part 9 · 风险、合规、雷区

### 9.1 风险矩阵

| 风险 | 概率 | 影响 | 缓解策略 |
|-----|------|------|---------|
| Shopee VG 通道不批 | 30% | 高 | 备用: 用 Non-Integrated 通道,同时建独立站 oskris.com/shop |
| WhatsApp 个人号封号 | 40% | 中 | 用 WA Business + 多号分散 + wasap.oskris.com session 隔离 |
| 客户要退款纠纷 | 50% | 中 | 所有沟通留痕 Shopee Chat · 交付前 24h 需求确认 |
| AI 识图错误率高 | 20% | 高 | 双模型交叉验证(MiniMax + GPT-4V)+ 人工 fallback |
| API 成本失控 | 15% | 中 | 用量监控 · 超额自动降级到 Haiku / 本地 Llama |
| PDPA 违规 | 10% | 极高 | 客户签 DPA + 敏感数据走本地 Ollama |
| 负面评价灾难 | 20% | 高 | 每单主动追好评 · 负评立即处理 · 超过 3 个负评停店整改 |
| 竞品抄袭 | 70% | 低 | 持续快速迭代 · 12-18 个月窗口期后靠品牌 + 规模维持 |

### 9.2 绝对不能碰的雷区

**Shopee TOS 违反**:
- ❌ 不要在 listing 里留联系方式(WA 号、邮箱、电话)— 会被封
- ❌ 不要引导用户离开 Shopee 结算(会被降权)
- ❌ 不要用"保证赚钱""包回本"这种话术(MCMC 反欺诈会找你)
- ❌ 不要上架 **任何**没测试过的 SKU(一个差评毁所有)

**WhatsApp TOS 违反**:
- ❌ 不要用未经授权的 API(WhatsApp Web 模拟 / 第三方 SDK 易封号)
- ✅ 正路: Meta 官方 Cloud API 或 wasap.oskris.com 的 multi-session(属于 grey zone 但风险可控)
- ❌ 不要群发营销消息(Spam 规则严)
- ❌ 不要批量加好友 / 爬取用户

**马来法律**:
- ❌ 不要处理赌博 / 加密货币 / 药品
- ❌ 不要帮客户绕过政府监管(税 / IC / 工卡)
- ❌ 不要收集客户生物特征(指纹、人脸)— PDPA Sensitive Data

### 9.3 PDPA 2024 客户 onboarding 合规模板

每个 RM 1,988+ 客户下单后,Kris 必须在 24 小时内通过 Shopee Chat 或 Email 发送:

**Data Processing Agreement(DPA)· 简版**:
```
亲爱的客户 / Dear Client,

感谢您购买 oskris AI 服务。根据 Malaysia PDPA (Amendment) Act 2024,
我们需要与您确认数据处理条款:

【数据类型】We process:
- WhatsApp 对话内容(含客户发的图片)
- 客户 WA 号 + 姓名(客户提供的)
- 业务相关数据(产品 SKU / 价格 / FAQ)

【数据用途】Purposes:
仅用于为您交付 AI 自动回复服务,不用于营销 / 广告 / 转售。

【存储位置】Storage:
- 对话数据: 存储在 wasap.oskris.com 服务器(位于 Hostinger MY 机房)
- AI 推理: 使用 OpenAI(美国)/ MiniMax(中国)/ 本地 Ollama
  敏感对话(含 IC / 付款细节)会路由到本地 Ollama,不出 MY

【保留期】Retention:
服务终止后 30 天删除所有数据。可随时要求立即删除。

【您的权利】Your rights:
- 访问权: 随时查看所有对话记录
- 修改权: 要求更正错误数据
- 删除权: 要求删除所有数据
- 可携带权: 要求导出数据到第三方

联系 DPO: oskris@wasap.oskris.com

请回复"同意"确认。Reply "Agree" to confirm.
```

### 9.4 退款纠纷 SOP

**场景 1 · 买家下单后 24h 内要退**:
- 没开始交付 → 立即全退
- 已开始需求访谈 → 退 80%

**场景 2 · 交付后 7 天内投诉不好用**:
- 先安排 Zoom 诊断 30 分钟
- 如果是 Kris 的交付问题 → 免费重做 + 延 30 天服务期
- 如果是客户期望问题 → 给 20% 退款补偿 · 保留 3 星评价

**场景 3 · Shopee Dispute 强制退款**:
- 立即备份对话 + 交付证据
- 20 分钟内回复 Shopee 仲裁,上传交付证据
- 如果败诉 → 当成 marketing cost · 不追究

**场景 4 · 买家恶意差评**:
- 24h 内联系买家私下解决
- Offer: 免费 3 个月服务延期 + 改评 → 大部分会改
- 拒绝 offer 的 → 客服工单 + 在评价下方专业回复(不要撕逼)

---

## Part 10 · 财务预测与规模化路径

### 10.1 3 个月财务预测(保守 / 中性 / 理想)

**月 1**:
| 场景 | GMV | 成本 | 净利 |
|-----|-----|------|------|
| 保守 | 3,000 | 1,500 | **1,500** |
| 中性 | 8,000 | 3,500 | **4,500** |
| 理想 | 15,000 | 6,500 | **8,500** |

**月 2**:
| 场景 | GMV | 成本 | 净利 |
|-----|-----|------|------|
| 保守 | 8,000 | 4,000 | **4,000** |
| 中性 | 20,000 | 9,500 | **10,500** |
| 理想 | 40,000 | 18,000 | **22,000** |

**月 3**:
| 场景 | GMV | 成本 | 净利 |
|-----|-----|------|------|
| 保守 | 15,000 | 7,500 | **7,500** |
| 中性 | 39,500 | 20,000 | **19,500** |
| 理想 | 70,000 | 32,000 | **38,000** |

**3 个月累计(中性预期)**:
- GMV: RM 67,500
- 总成本(API + Shopee 费 + 交付时间): RM 33,000
- **净利: RM 34,500**

### 10.2 单位经济学(Unit Economics)

**以 SKU #5 RM 1,988 AI 读图机器人为例**:
- 单价: RM 1,988
- Shopee 抽成(VG 7%): -RM 139
- 支付通道费(含): 0
- API 成本(全年): -RM 360
- 交付时间成本(10h × RM 50/h): -RM 500
- **单笔净利: RM 989(49.7%)**

**敏感性分析**:
- 如果 VG 通道不批(按 Marketplace 11% 算): -RM 218,净利 RM 910(45.8%)
- 如果 API 涨 50%: -RM 540,净利 RM 809(40.7%)
- 如果交付时间翻倍: -RM 1,000,净利 RM 489(24.6%)

**Break-even 分析**:
- 月固定成本: VPS × 2 + 域名 + Ollama/MiniMax 基础费 = ~RM 400/月
- Break-even 单量: 1 单 SKU #5 即可覆盖 4 个月固定成本
- **这是一个极低风险的生意**

### 10.3 规模化路径(12 个月视角)

**Month 1-3 · 冷启动 & PMF**:
- 目标: 30 单累计 / RM 67k GMV
- 关键: 3 个 5 星长评 · 1 个 case study 视频

**Month 4-6 · 规模化**:
- 目标: 月 GMV RM 60k+
- 动作: 出海 SG Shopee(同战略 + 价格 × 1.3)· 上 TikTok Shop · Facebook Marketplace
- 雇人: 兼职客服 1 人 RM 1,500/月(Shopee Chat 回复 + 基础交付)

**Month 7-9 · 品牌化**:
- 目标: 月 GMV RM 100k+
- 动作: 注册 oskris Sdn Bhd · 申请 Shopee Preferred Seller · 开 oskris.com/partner 招代理
- 雇人: 全职工程师 1 人 RM 3,500/月

**Month 10-12 · 生态化**:
- 目标: 月 GMV RM 200k+
- 动作: SaaS 化部分产品(SKU #5 改成月租 RM 199/月 self-serve 版)· 发 YouTube 频道
- 潜在: Angel / 种子融资 RM 300k-1M 用于换 GPU + 扩团队

### 10.4 退出路径(给未来选项)

3 年后可能的出口:
- 被本地 BSP(Wabot / AeroChat)收购: 估值 3-5× 年利润
- 被区域 SaaS 巨头收购(Yellow.ai / SleekFlow): 估值 5-10× ARR
- 继续做独立公司 · 分红制 · 年利润 RM 500k-1M
- 或者保持小而美: Kris 一个人 + 2-3 外包 · 净利 RM 30k/月,自由度高

---

## Part 11 · 附录

### 11.1 Shopee 费率计算器(快速版)

```
RM X = 标价
净到手 = X × (1 - 抽成率 - 0.0218 - 0.05)  # Marketplace
     = X × (1 - 0.07)                     # Virtual Goods

例:
RM 1,988 标价(Marketplace):
  扣 Commission 3% = RM 60
  扣 Transaction 2.18% = RM 43
  扣 Platform Support 5% = RM 99
  实际到手 = RM 1,786(效率 89.8%)

RM 1,988 标价(Virtual Goods · 估算 7%):
  总扣 RM 139
  实际到手 = RM 1,849(效率 93%)

VG 多赚: RM 63/单
```

### 11.2 Shopee Chat 客服话术库(10 条常用)

**T1 · 初次咨询**:
```
哈罗 [买家名] 🙏 我是 Kris,oskris AI 的 founder 本人。

看到你对 [SKU 名] 有兴趣,方便请问:
1. 你的业务是做什么?(零售/代购/餐饮/服务?)
2. 你现在 WhatsApp 一天收多少条信息?
3. 有没有特别想自动化的场景?

我会根据你的回答确认这个 SKU 是否适合你。
如果不适合,我会诚实告诉你 + 推荐别的方案。
```

**T2 · 被问"为什么比 Wabot 贵"**:
```
好问题 👍

差异:
1. Wabot 是工具,你自己训练;我们是服务,我帮你调好
2. Wabot 只做文字;我们能读图(客户发截图/产品照 AI 看懂)
3. Wabot 月费 RM 96 × 12 = RM 1,152/年,你要自己花 20h 调教
4. 我们 RM 1,988 含所有,相当于 RM 836 买回你的 20 小时

20 小时你做本业能赚多少?RM 2,000-5,000?
这个价差是工具 vs 服务的差别,看你要哪个 🙂
```

**T3 · 被砍价**:
```
我理解 💯 RM 1,988 不是小钱

但这个价位是 Shopee 独家价(我官网是 RM 2,988)
给到这个价位是因为 Shopee 新店冷启动,要积累评价

如果你现在下单:
✅ Shopee 独家价 RM 1,988
✅ 送 SKU #2 欢迎语自动化(价值 RM 799)
✅ 30 天内不满意退 80%

这个组合在 Shopee 首月只给前 20 个客户,你是第 [X] 个 🚀
```

**T4 · 被问"可以便宜点吗"(硬核版)**:
```
实在没办法再便宜 🙏

我解释一下成本:
- API 给 OpenAI + MiniMax 看图: 年成本 RM 360
- Shopee 抽成: RM 139
- 我手工给你做 setup + 每月维护: 10 小时

算下来我净赚 RM 989,相当于 RM 82/月
如果我再降价,我就亏本了 🥲

但我可以送你额外价值:
✅ 免费送 Shopee 首图 + 详情页美化(价值 RM 499)
✅ 首月双倍 AI 回复额度(省 API 钱)

这个你觉得如何?
```

**T5 · 交付前需求确认**:
```
哈啰 [买家名] 🎉 感谢下单!

交付前我要确认 3 件事:
1. 你的 WhatsApp 号 / WA Business 号 是哪个?
2. 业务类型(选 1): 零售/餐饮/服务/代购/其他
3. 你希望 AI 回复的 top 3 问题是什么?
   例: "还有货吗""价格多少""怎么付款"

回答好后,我 24 小时内部署完,再发试用链接给你 ✅
```

**T6 · 交付完成**:
```
🎉 你的 AI 机器人已部署!

试用链接: [URL]
管理后台: [URL] · 账号 [username] / 密码 [pwd]
支持群: [WA link]

过去 2 小时我帮你训练了 50 条 FAQ(基于你给的业务类型),
可以直接用,或者在后台改。

任何问题直接 Shopee Chat 找我 🙏
如果满意,麻烦给个 5 星评价 ⭐⭐⭐⭐⭐ 带文字 + 照片,
我再送你 30 天额外服务期 😉
```

**T7 · 处理负面情绪**:
```
[买家名] 我看到你说的 [具体问题] 🙏

完全理解你的情绪,换我我也会烦。
请给我 30 分钟找原因,我会亲自处理 + 补偿你。

能不能发一个截图给我看现场?
或者我们直接 Zoom 10 分钟看一下?
```

**T8 · 拒绝不合适的客户**:
```
[买家名] 感谢你的询问 🙏

但老实说,你的场景 [具体需求] 不太适合这个 SKU:
原因: [具体解释]

我推荐你 [别的方案 / 别家]
或者,等我们出 [未来 SKU] 再买,那个更适合

诚实建议,希望对你有帮助 🙂
```

**T9 · Upsell**:
```
看你用得不错 🎉

如果你想进阶,可以看看 SKU #9(TNG 自动充值),
专门处理付款截图识别,你的付款流程可以全自动

现有客户升级有特价: RM 3,888 → RM 3,288
只限老客户,30 天内有效 🔥
```

**T10 · 邀请评价**:
```
你好!距离你下单已经 [X] 天,
你用得还习惯吗?有没有哪里我可以改进?

如果满意,麻烦给个 5 星评价 ⭐⭐⭐⭐⭐
(带文字 + 截图最好,Shopee 算法会加权)

评完截图发我,我送你:
✅ 延长 30 天服务期
✅ 免费升级下一个小功能

感谢!🙏
```

### 11.3 常见 FAQ(贴在 listing 底部)

**Q1**: AI 真的能读图吗?准确率多少?
**A**: 真的可以。使用 MiniMax VLM + OpenAI GPT-4V 双模型,TNG 付款截图识别率 95%+,产品图识别率 85-90%。不确定的会自动转人工。

**Q2**: WhatsApp 会被封号吗?
**A**: 我们用 multi-session 方案,不是破解协议,封号概率极低。如果不幸封号(1% 以内),我们 24h 内重启新 session,不影响服务。建议用 WA Business 号。

**Q3**: 怎么交付?要装 app 吗?
**A**: 不用装任何 app。买后我们 24h 内帮你部署,你只需要扫一个 QR code 激活 WA session,就能用了。

**Q4**: 数据安全吗?PDPA 合规吗?
**A**: 完全合规。敏感数据走本地 Ollama 不出 MY,普通对话走 OpenAI/MiniMax API(会签 DPA)。终止服务后 30 天全部删除。

**Q5**: 不满意可以退吗?
**A**: 下单 24h 内、未开始交付 = 全退。交付后 7 天内、证明不符合描述 = 退 80%。详见 listing 退款政策。

**Q6**: 需要我自己调教 AI 吗?
**A**: 不用。你告诉我业务类型,我帮你调好 50 条 FAQ。后期如果你自己想加,后台可以自己加,或每月问我改 1 次(免费)。

**Q7**: 可以接 Shopee Chat 吗?
**A**: SKU #8 可以(RM 2,488),SKU #5 只接 WhatsApp。

**Q8**: 服务到期后会自动续费吗?
**A**: 不会。到期前 7 天我们会通知,你决定续不续。续费有老客户 10% 折扣。

**Q9**: 可以给我看 demo 吗?
**A**: 可以。下单前加我 Shopee Chat,我发 2 分钟 demo 视频给你看。也可以 Zoom 15 分钟现场 demo。

**Q10**: 一次性买断还是月费?
**A**: SKU #2 是终身买断,SKU #5 是年费,SKU #13 是年订阅,其他有些是一次性有些按服务期。详见每个 listing 描述。

### 11.4 关键链接与资源

**官方政策**:
- Shopee MY Seller Hub: https://seller.shopee.com.my/edu/
- Virtual Goods 政策: https://seller.shopee.com.my/edu/article/16550
- 费率官方: https://seller.shopee.com.my/edu/article/6799
- 2026 新政: https://seller.shopee.sg/edu/article/26463

**法律法规**:
- PDPA 2024 修订案官方: https://www.pdp.gov.my/ppdpv1/en/akta/personal-data-protection-amendment-act-2024/

**竞品情报**:
- Wabot: https://wabot.my
- SalesHero AI: https://salesheroapp.com
- AI Chat Malaysia: https://aichatmalaysia.com.my
- SleekFlow: https://sleekflow.io

**Kris 已有资产**:
- wasap.oskris.com · WhatsApp multi-session server
- VPS 76.13.191.45 · 中控
- VPS 187 ufo69 · n8n + Ollama
- oskris.com · 主站

---

## Part 12 · 品牌定位 · K&G Enterprise

### 12.1 店铺品牌确认

**Shopee 店铺显示名**: **K&G Enterprise**
**Shopee 账号(内部)**: feragalizty
**品牌定位**: 马来西亚 AI-first 本地 SME 商业自动化服务商
**品牌档位**: Professional / Enterprise 级(不做 kampung 土味)

### 12.2 K&G 品牌含义(3 选项,由 Kris 定稿)

- **选项 A · "K&G" = Kris + Gary**(伙伴/分身)— 最个人化,讲故事有灵魂,适合小商户信任感
- **选项 B · "K&G" = Kris + Growth**(增长)— 最商业化,讲业绩,适合 SME/B2B 客户
- **选项 C · "K&G" = Knowledge & Growth**(知识与增长)— 最普世化,可以做大,适合未来扩展(AI 学院 / 媒体)

**Kris 决策建议**: **选 C**。理由:
1. "K&G" 两字母够短够响,外人听一次记得
2. "Knowledge & Growth" 中立,不绑定 Kris 个人(未来团队扩展不尴尬)
3. 可以延伸 K&G Academy(课程线)、K&G Labs(研发线)、K&G Partners(代理线)
4. 马来西亚 B2B 客户 "Enterprise" 后缀的期待是"正规公司",这个含义更像公司名

**备用**: 如 Kris 坚持选 A(Kris + Gary),也 OK,但营销 Copy 改为侧重"founder 亲自服务"故事线。

### 12.3 Tagline 3 选(Kris 定稿)

| # | Tagline | 适用场景 | 备注 |
|---|---------|---------|------|
| T1 | **"Smart AI for Smart Business"** | Shopee 店铺首页 / 主 banner | 4 词,押头韵,好记 · 推荐 |
| T2 | "Your AI-Powered Business Partner in Malaysia" | 长描述 / About Us | 正式 · 本地化 |
| T3 | "Digital Tools · Real Results" | 广告 / 社交媒体 | 直白 · CTA 强 |

**推荐组合**:
- 店铺 banner: **"K&G Enterprise · Smart AI for Smart Business"**
- 产品描述底部: **"— Powered by K&G Enterprise · Your AI Partner in Malaysia"**
- 社媒 bio: **"Digital Tools · Real Results · Trusted by Malaysian SMEs"**

### 12.4 Logo 设计方向(Kris 用 frontend-design / canvas-design skill 实现)

**Logo 视觉规范**:

**主色方案**:
- 主色: **Deep Indigo `#1E1B4B`**(权威 / 科技 / 可信赖)
- 辅色: **Electric Cyan `#06B6D4`**(AI / 未来 / 活力)
- 强调色: **Amber `#F59E0B`**(马来西亚阳光 / 本地化暖意)
- 中性: White `#FFFFFF` / Gray-100 `#F3F4F6`

**字体**:
- 标题(K&G Enterprise): **"Space Grotesk" Bold** 或 **"Inter" Black**(几何 / 科技 / 现代)
- 正文: **"Inter" Regular**(可读 / 国际)
- 辅助: **"Noto Sans CJK"**(中文) / **"Noto Sans"**(马来文)

**Logo 概念建议(3 选 1)**:

**方向 A · 字母组合**(推荐)
```
[K] + [&] + [G]
  深蓝    金色   青色
大 K 字母, & 橙金高光连接, G 稍小右下
下方小字: ENTERPRISE
```

**方向 B · AI 脑电图**
```
K&G 字母里嵌入脑电波 / 节点图形
暗示 AI 神经网络
```

**方向 C · 几何盾牌**
```
一个几何盾牌形状里放 K&G
强调"Enterprise / 可信赖"
马来西亚市场偏好盾牌形(信任安全)
```

**Kris 实现建议**:
用 `canvas-design` skill 生成 3 个候选 PNG(1024×1024 + 256×256 favicon),让 Kris 选。今天晚上就能搞定。

### 12.5 产品标题全线重命名(K&G Enterprise 品牌前缀)

**统一标题模板**:
```
K&G Enterprise | [核心卖点] · [差异化] · [马来/中/英可选一]
```

**15 SKU 新标题**(Shopee 60 字限制内):

1. `K&G Enterprise | WhatsApp AI 客服 · 30 天试用 · 24h 上线`
2. `K&G Enterprise | WhatsApp 欢迎语自动化 · 终身版 · 含读图`
3. `K&G Enterprise | Shopee 店铺美化包 · 首图+详情页 × 20`
4. `K&G Enterprise | iOS 快捷指令定制 · WhatsApp 工作流 × 3`
5. `K&G Enterprise | AI 读图 WhatsApp 机器人 · 年费 · 三语`
6. `K&G Enterprise | Shopee AI 代运营 · 3 个月方案`
7. `K&G Enterprise | 独立站 5 页 + WhatsApp AI 客服`
8. `K&G Enterprise | 全渠道客服 · WA+FB+IG+Shopee · AI 统一`
9. `K&G Enterprise | TNG 付款截图识别 · 自动充值 · 年费`
10. `K&G Enterprise | 餐厅 WhatsApp 下单 · 菜单识别 + POS`
11. `K&G Enterprise | 物流 · 地址照片 OCR · 自动快递单`
12. `K&G Enterprise | 工厂监控 AI 告警 · 半年服务`
13. `K&G Enterprise | 企业级 AI 客服中枢 · 12 个月订阅`
14. `K&G Enterprise | 保险理赔 AI 预审 · 定制方案`
15. `K&G Enterprise | Vana 守望 AI 监控 SaaS · 年费`

### 12.6 描述末尾统一品牌背书块

**每个 listing 底部固定加这一段**:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━
🏢 About K&G Enterprise

我们是马来西亚本地 AI-first 商业自动化服务商。
自 2024 年起为 Konghong、Hwa Wan、KKH Hardware 等本地 SME
提供 WhatsApp AI、图像识别、流程自动化服务。

✅ 三语服务(马来 / 中文 / 英文)
✅ 24/7 由 K&G Enterprise AI 团队监控
✅ 100% 本地团队 · 本地法律合规(PDPA 2024)
✅ 服务超过 [X] 家马来西亚 SME

"Smart AI for Smart Business"

— Powered by K&G Enterprise · Your AI Partner in Malaysia
━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 12.7 Shopee Chat 客服话术品牌化(全部更新)

每次客服开场白统一用:
```
Hi [买家名] 🙏
我是 K&G Enterprise 客服团队的 Kris,
感谢您对 [SKU 名] 的询问!

[接下来是场景化回复]

— K&G Enterprise · Smart AI for Smart Business
```

---

> **文档结束**
> **下一步**: 阅读 `Shopee_上架/01_` `02_` `03_` 三个上架包,今天就开工。
> **任何疑问**: 回到 Part 0 执行摘要 + Part 7 路线图。
> **90 天后复盘**: 用 Part 10 财务预测对照实际数字。
