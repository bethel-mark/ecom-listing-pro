---
name: ecom-listing-pro
description: >-
  AI-driven optimization of e-commerce product images and titles. Use when users upload product photos or screenshots, or provide titles for optimization: (1) carousel image design and image-generation prompts, (2) conversion-oriented title rewriting, (3) watermark detection and removal, (4) consistent design styles (glassmorphism, isometric 3D, cinematic, cyberpunk and more), (5) two-layer compliance review of banned wording (US FTC/FDA, EU UCPD and green claims, UK CMA/ASA, JP 景品表示法, Amazon/TikTok/Temu/eBay/Walmart rules), (6) claim grounding against unverifiable capabilities and specs, (7) market localization with cultural taboos for US/SEA/NEA/EU/ME, (8) agent-readable product facts so shopping agents can parse and recommend the listing (AEO, JSON-LD, answer-first Q&A, return-prevention fields). Triggers: 优化商品图, 优化标题, 优化首图, 做轮播图, 优化listing, 合规检查, 违禁词, 市场禁忌, Agent 可读, AEO, optimize listing, carousel images, agent-readable. Domestic (Chinese allowed) vs cross-border (no Chinese, no faces, no promo pricing).
metadata:
  short-description: "Listing optimization: titles, carousels, compliance, agent facts"
---

# Ecom Listing Pro — 跨境电商图片与标题智能优化系统

## 核心原则

### 1. 智能主体识别
- 接收用户上传的商品图片后，自动分析图片识别商品主体
- 使用视觉分析判断：这是什么产品？材质？风格？目标市场？
- 若无法明确判断商品主体（多个物体、抽象产品等），**必须主动询问用户确认**
- 确认主体后，标记该产品的关键属性（品类、材质、风格、规格、目标市场）

### 2. 跨境 vs 国内模式感知
**跨境模式**（用户提及 "跨境"、"export"、"global"、"international"、"amazon"、"shopify"、"独立站" 或产品图无中文字样时自动触发）：
- ❌ 严禁中文汉字出现在标题和图片中
- ❌ 严禁华人面孔/写实人像特写
- ❌ 严禁直接显示价格、SALE、Free Shipping 等促销文字
- ❌ 严禁过曝炫光、写实摄影贴片
- ✅ 促销信息通过情感隐喻传达（礼物绑带、礼盒包装、场景氛围）

**国内模式**（无以上触发词时）：
- 可以使用中文
- 可以使用常规促销文字
- 可以使用模特实拍
- 仍然需要专业优化

### 3. 搜索成熟方案
- 对于确认的商品主体，搜索该品类在电商平台上的成熟优化方案
- 参考 Amazon Best Seller、跨境大卖的同类产品 listing 结构
- 提炼关键词策略、卖点排列、图片叙事逻辑
- 将搜索到的成熟方案结构化为输出

### 4. 原图诊断（结构化输出）

对每张图输出**固定 JSON 结构**，便于逐项核对与卡点：

```json
{
  "index": 0,
  "ocr_text": "画面中出现的全部文字（逐字抄，含拼写错误）",
  "detected_objects": ["产品", "包装", "道具"],
  "semantic_summary": "25 字以内描述",
  "promo_text": false,
  "prohibited_overlay": false,
  "watermark": false,
  "compliance_marks": ["FDA", "CE", "WARNING"],
  "quality": "high | medium | low",
  "flags": ["promo_text", "prohibited_overlay", "watermark", "low_resolution", "blank", "text_upside_down", "spec_mismatch"]
}
```

诊断五项：
- **水印检测**：可见半透明 Logo/文字、AI 水印、平台水印 → 记录位置与类型，走第 10 节去水印
- **OCR 逐字核对**：拼写、大小写、数字、单位、文字是否倒置/镜像（本项最容易被跳过，必须做）
- **逻辑错误**：尺寸标注是否与型号对应（如 5A=16.0in/406mm、7A=15.5in/394mm）、数量/规格是否自相矛盾
- **合规标识扫描**：FDA / CE / FCC / RoHS / WARNING / CAUTION / CERTIFIED / APPROVED / 警告 / 认证 / 保质期 等标签 → 有则记录级别（high: WARNING/KEEP OUT OF REACH；medium: CE/FCC/APPROVED；low: CERTIFIED/RoHS）并核对是否真实可举证
- **设计缺失与风格一致性**：首图有无钩子、有无规格/卖点可视化、6 图是否同一设计语言

`compliant = false` 的充分条件：`promo_text`、`prohibited_overlay`、`watermark` 任一为真，或 OCR 命中合规禁用词。

### 5. 标题优化 Formula
采用跨境电商标题结构化公式：
```
[情感钩子/品质词] + [核心材质/特征] + [品类关键词] + [规格/配置] + [场景/用途] + [信任锚点]
```
- 标题长度控制在 80-150 字符（亚马逊标准 200 字符以内）
- 埋入 5-7 个搜索关键词
- 情感词在前，规格词在后
- 大写关键词突出，介词小写

### 6. 6张轮播图标准结构
标准电商轮播图 5-6 张，每张聚焦一个信息层：
1. **Hero 主图**（首图）—— 产品悬浮展示，大标题情感钩子，双型号/多规格并列出镜
2. **尺寸/规格对比** —— 多型号对比，精确尺寸标注，信息卡可视化
3. **材质故事** —— 微距/细节展示，材质情感文案，工艺品质背书
4. **卖点网格** —— 2×2 或 3 列卖点卡片，图标 + 标题 + 一句话说明
5. **使用场景** —— 三场景联排，展示产品的多功能适用性
6. **情感礼物/传承** —— 礼盒包装隐喻，情感文案收尾

#### 6.1 封面风格锚点（7 种，可单选或组合）

写 prompt 时优先用下列**命名锚点**，比"好看一点/高级一点"有效得多：

| 锚点 | 视觉要点 | 适配单图 |
|------|---------|---------|
| `bold` 编辑式大字 | 满幅产品 + 左上大标题 + 单一强调色 + 高对比 | 首图 |
| `artistic` 自然编辑 | 生活/自然场景 + 柔和暖调 + 优雅衬线标题 + 大留白 | 场景图 |
| `comparison` 前后对比 | 左右分割（问题 vs 解决）+ 清晰标签 + 分隔线/箭头 | 卖点图 |
| `authentic` 真实生活 | 真实使用 + 手写感标签 + 暖调 + 不精修 | UGC/社媒 |
| `spec_card` 规格卡 | 纯色底产品 + 3–4 条 label/value 对齐规格 | 规格图 |
| `feature_card` 卖点卡 | 产品居中 + 3 张几何图标卡环绕 | 卖点网格 |
| `material` 材质故事 | 材质微距作背景 + 短感官标题 | 材质图 |

### 7. 设计风格智能匹配系统

**核心原则：不硬套单一风格。** 每次必须按品类智能匹配合适的设计风格。

#### 7.1 决策流程

```
Step 1: 确认商品主体 → 品类 / 材质 / 风格 / 目标人群
Step 2: 参考该品类 Top 100 大卖主流风格
Step 3: 从流行风格库中选用最匹配的方案
Step 4: 风格规范贯穿全部 6 张轮播图（禁止混搭）
Step 5: 自检 → 该风格是否有 ≥3 个同类对标案例？符合大众审美？
```

#### 7.2 品类→风格快速映射

| 品类示例 | 首选风格 | 备选风格 |
|---------|---------|---------|
| 乐器（鼓棒/吉他） | **玻璃拟态+等距3D** | Futuristic 科技 |
| 数码配件/消费电子 | **极简白底科技风** | 赛博霓虹 |
| 游戏外设/电竞 | **赛博霓虹/未来科技** | 极简+发光 |
| 食品/酒类/高端美妆 | **拟真杂志/电影级** | 自然植物系 |
| 手工/传统工艺/茶道 | **日式手绘插画** | 玻璃拟态 |
| 儿童/玩具/宠物 | **软3D黏土风** | 手绘插画 |
| 护肤品/精油/天然 | **自然植物系** | 拟真摄影 |
| 黑胶/古着/复刻 | **复古做旧风** | 日式插画 |
| 木制家具/家居 | **玻璃拟态+等距3D** | 复古风 |
| 时尚/配饰 | **极简白底** | 杂志风 |
| 健身/运动器材 | **极简白底** | 赛博科技 |
| 文具/办公用品 | **日式手绘** | 软3D黏土 |

> **详细 8 种流行风格完整规范、色板、字体、参考案例 → 见 `references/carousel-design-spec.md`**

#### 7.3 默认首推：玻璃拟态 + 等距3D + 软3D（Style A）

当品类符合下列任一条件时，优先使用此方案：

- ✅ 商品主体为**天然材质**（木、竹、石、麻、棉、陶）
- ✅ 商品强调**手工工艺/匠人精神**
- ✅ 商品具有**自然纹理/独特材质感**
- ✅ 乐器类产品（鼓棒、吉他拨片、琴弦）
- ✅ 品类 Top 100 卖家中使用 ≥3 个对标案例

**色板（以温感材质为例，按实际适配）：**
- 暖木色：`#F4E3C8 / #D6A972 / #7A4A24`
- 玻璃层：`rgba(255,255,255,0.18)` + 1px 高光 `rgba(255,255,255,0.6)`
- 背景：暖灰→深炭 `#1A1A22` 渐变
- 强调色：`#3FA9F5`（≤5%面积）
- 字体色：`#FFFFFF`（深底）/ `#1A1A22`（浅底），规格文 `#5A5A66`

**玻璃拟态规范：**
- 圆角：16/24/32px 三档，根据信息层级选择
- backdrop-filter: blur(20px)
- 投影：近层 `0 8px 24px rgba(0,0,0,0.18)` + 远层 `0 24px 48px rgba(0,0,0,0.10)`

**3D 规范：**
- 主图视角 30°/15° 等距，产品占画面 55-60%
- 产品保留材质纹理 + 柔光（无硬反射）
- 悬浮感：2层柔影 + 1层地面反光
- 字体：Bold Sans（标题）/ Light Condensed（规格）/ Tabular（数字）

#### 7.4 禁止项（跨境模式，所有风格通用）
- ❌ 任何中文
- ❌ 价格 / SALE / Free Shipping
- ❌ 写实人脸/手部特写
- ❌ 过曝炫光、写实摄影贴片

#### 7.5 选择检查清单

每次选择风格前逐项确认：
- [ ] 该风格在品类 Top 100 中有 ≥3 个对标案例？
- [ ] 符合大众审美而非个人偏好？
- [ ] 与商品材质/气质一致？
- [ ] 跨境模式下无中文/人像/价格问题？
- [ ] 能在一套 6 张图中保持风格一致性？
- [ ] 参考了 ≥2 个同类大卖的实际 listing？
- [ ] 最终方案比原图有明显提升？

### 8. 图片 Prompt 生成模式

根据用户输入的不同场景，支持三种 Prompt 生成模式（参考自 Ozon-Profit-Skills 的设计）：

#### 模式 A — 自定义模版（用户提供模版）
用户提供自己的 Prompt 模版 → 填入商品标题/规格/卖点 → 生成最终 Prompt
```
适用场景：用户有成熟的视觉风格偏好，希望复用固定模版
模版由用户在 prompt_template 参数中提供
技能负责将标题/规格/卖点填入模版对应位置
```

#### 模式 B — 参考图反推（用户提供参考图）
用户提供参考图/参考风格 → 分析视觉风格 → 结合商品信息生成 Prompt
```
分析内容：
1. 图片结构：商品位置、标题位置、卖点标签位置、整体构图
2. 文字内容与样式：标题/副标题/卖点标签的具体内容，文字颜色/大小/样式
3. 背景：颜色和质感描述
4. 风格：整体视觉风格定位（极简/奢华/自然/科技等）
5. 视觉效果：光影方向、立体感、投影等
6. 商品信息：规格和卖点的目标语言翻译
```

#### 模式 C — 竞品首图模仿（用户提供竞品链接）
用户提供竞品链接 → 抓取竞品首图 → 分析其视觉风格 → 生成类似风格的 Prompt
```
适用场景：对标竞品，快速出同级别视觉素材
需配合 Web Reader 能力抓取竞品商品页首图
生成的 Prompt 与原竞品风格一致但商品信息不同
避免直接抄袭，保持视觉层级相似但内容独创
```

### 9. 随机刷新灵感（Anti-AI Countermeasure）

当生成以下类型图片时，必须应用反 AI 感处理，使图片更真实（参考自 gpt-image2-ecommerce）：

#### 9.1 触发场景
- **UGC 买家秀** — 用户自拍/生活场景
- **直播间场景** — 真人直播背景
- **社交媒体** — 小红书/Instagram/TikTok 帖
- **使用场景** — 真实使用环境

#### 9.2 反 AI 处理规则

```
规则 1：指定具体型号
   ❌ 不要: "a smartphone"
   ✅ 要用: "iPhone 14 Pro, slightly dusty camera module"

规则 2：增加可见瑕疵
   ❌ 不要: "perfect, smooth, flawless"
   ✅ 要用: "visible pores, slight noise, warm color cast, imperfect framing"

规则 3：真实环境描述
   ❌ 不要: "minimal white studio"
   ✅ 要用: "real environment, slightly messy, water stains, used towel on counter"

规则 4：胶片质感参考
   ❌ 不要: "hyper-realistic, professional photography"
   ✅ 要用: "Kodak Portra 400 color feel, natural grain, NOT retouched"

规则 5：避免 AI 签名词
   ❌ 不要: perfect, flawless, stunning, hyper-realistic, ethereal
   ✅ 要用: real, natural, candid, everyday, lived-in, unposed

规则 6：不完美构图
   ❌ 不要: perfectly centered, symmetrical
   ✅ 要用: slightly off-center, taken in a hurry, casual framing
```

### 10. 水印自动检测与处理（增强版）

#### 10.1 水印检测策略
1. **EXIF/元数据检测** — 读取图片 EXIF 元数据，检测 Gemini / AI 生成水印标记
2. **视觉锚点检测** — 基于已知水印目录（Gemini 右下角半透明LOGO、Midjourney 左下角文字等）进行位置搜索
3. **本地锚点搜索** — 在图片已知区域（右下/左下/中心）检测半透明叠加层

#### 10.2 水印去除算法选择

| 水印类型 | 推荐方案 | 原理 |
|---------|---------|------|
| AI 生成水印（Gemini等） | **Reverse Alpha Blending** | 数学精确的 Alpha 反向混合，无损还原原始像素，参考 GargantuaX/gemini-watermark-remover |
| 传统高频水印 | **LaMa Inpainting + OpenCV** | 基于深度学习的修复方案，参考 D-Ogi/WatermarkRemover-AI |
| 半透明叠加文字 | **LaMa** | 图像补全，基于周围像素推算 |
| 视频水印 | **帧级 Reverse Alpha Blending** | 逐帧处理，利用时间冗余做跨帧修复 |

#### 10.3 去水印流程
```
检测到水印
  ├─ → AI水印 → Reverse Alpha Blending → 校验质量 → 通过则完成
  ├─ → 传统水印 → LaMa Inpainting → 校验质量 → 通过则完成
  └─ → 处理失败 → 提示用户手动处理或更换工具
```

#### 10.4 参考开源工具
- **AI 水印**: [GargantuaX/gemini-watermark-remover](https://github.com/GargantuaX/gemini-watermark-remover) (4.9k⭐) — CLI + SDK + Chrome Ext
- **通用水印**: [D-Ogi/WatermarkRemover-AI](https://github.com/D-Ogi/WatermarkRemover-AI) (1.5k⭐) — 图片/视频
- **批处理**: [jferments/watermark_remover](https://github.com/jferments/watermark_remover) (46⭐) — 多 GPU 批量

### 11. 参考图一致性方案

为保持品牌和产品外观一致性，支持传入参考图（吸取自 gpt-image2-ecommerce 的模式）：

#### 11.1 参考图类型
- **产品白底图** — 传入产品白底/透明图，AI 在各场景中保持产品外观一致
- **风格参考图** — 传入想要的视觉风格参考，AI 模仿整体氛围
- **场景参考图** — 传入布局/构图参考

#### 11.2 调用方式
```bash
# Codex CLI 带参考图（参考 gpt-image2-ecommerce 的 --image 模式）
codex exec --ephemeral --image /path/to/product.png <<< "Use imagegen to create..."
```

### 12. Excel 驱动模式（可选增强工作流）

当用户提供商品 Excel 表格时，启用此模式（参考自 Ozon-Profit-Skills 的设计）：

#### 12.1 Excel 输入规范
| 列 | 内容 | 用户填写 |
|----|------|---------|
| A | 商品名称（中文） | ✅ 用户填 |
| B | 商品规格 | ✅ 用户填 |
| C | 商品卖点 | ✅ 用户填 |
| D | 商品图片URL | ✅ 用户填（可选） |
| E | Prompt 生成方式 | ✅ 用户选（1=自定义模版/2=参考图反推/3=竞品模仿） |

#### 12.2 输出列
| 列 | 内容 | AI 生成 |
|----|------|---------|
| F | 优化后标题（目标语言） | ✅ 自动生成 |
| G | 商品描述（目标语言） | ✅ 自动生成，上目标语言下中文对照 |
| H | SEO Tags | ✅ 按平台规则生成 |
| I | 图片生成 Prompt | ✅ 合并商品信息后生成 |

#### 12.3 增量处理原则
- 只处理新增或修改的行，已生成内容不重复覆盖
- 通过检测输入列是否更新来判断哪些行需重新处理
- 保留用户填写的内容不变，只覆盖生成区

### 13. 图片 Prompt 工程化

每张图的 prompt 必须包含以下结构：
1. **场景描述**（产品位置、视角、环境）
2. **材质/光照**（纹理、光源方向、氛围）
3. **文字层**（标题、副标题、规格信息的位置和内容）
4. **风格锚点**（所选风格的完整锚点字符串）
5. **反AI处理**（UGC/社媒场景应用第9节规则）
6. **参考图**（如有，标记传入）
7. **禁止项**（跨境模式附加）

#### Prompt 编写通用原则
- **简洁为王**：只传核心信息，不过度约束（gpt-image2-ecommerce 信条）
- **自然语言优先**：描述性句子优于关键词堆砌
- **材质描述**：明确写出纹理（磨砂玻璃、拉丝金属、哑光质感）
- **光照很重要**：始终包含光照方向和质感
- **善用参考图**：传入产品图可显著提升一致性

### 14. 风格变体系统

每个设计风格可提供多种变体选择（参考自 gpt-image2-ecommerce 的4变体设计）：

- **Variant 1** — 产品主视觉（标准版，产品占主导）
- **Variant 2** — 动态场景感（加入运动/使用元素）
- **Variant 3** — 三联画/信息分层（并列多个信息面）
- **Variant 4** — 氛围感/情绪版（偏重情绪和氛围）

在 Prompt 中通过 `variant` 字段指定。

### 15. 自检与迭代
- 生成图片后必须 self-check
  - 文字是否正确（拼写、大小写）
  - 风格是否一致
  - 是否有中文字样（跨境模式）
  - 是否有逻辑错误（尺寸/型号对应）
  - 卖点是否清晰传达
  - 所选风格是否与品类匹配
  - 水印是否完全清除
  - 合规双层审查已过（第 17 节）：无禁用词、无隐喻变相违规
  - 声明已接地（第 18 节）：能力未越级、数字可溯源
  - 市场禁忌已核对（第 19 节）：无脚底/左手/数字4/着装/酒猪/宗教冲突
  - Agent-Readable 验收通过（第 21.4 节）：10–15 条 Agent 问题全部"直接命中"，五处数值一致
  - 视觉-字段映射齐全（第 22.1 节）：每张图至少对应 1 个 L1/L4 字段
- 发现问题后自动微调生成
- 迭代次数不超过 3 次

### 16. 平台适配规则

| 平台 | 标题上限 | 必填字段 | Tags / 要点 | 图片要求 |
|------|---------|---------|------------|---------|
| Amazon | ≤200 | title, price, description, brand, category | 后端 Search Term；标题禁价格/可得性/保证 | 纯白底主图 |
| Shopify | ≤255 | title, sku, price | tags + collections | 多角度+场景 |
| eBay | ≤80（最严） | title, price, sku | 禁 authentic/genuine/warranty/guaranteed | item specifics 对齐 |
| TikTok Shop | ≤255（推荐≤100） | title, price, description, images | #兴趣标签 | 竖版 9:16 |
| Temu | ≤100 | title, price, description, main_image | 禁 best/luxury/genuine leather 等 | 白底主图+SKU图 |
| Walmart | ≤200（推荐 50–75） | title, price, description, brand, sku, category | 标题禁 best/sale/free shipping | ProductHeader 规范 |
| Shopee | ≤120 | title, price, description, images | #标签 ≤15 | 多角度展示 |
| Lazada | ≤200 | title, price, description, images | 关键词标签 | 6–8 张 |
| Ozon | ≤1000 | title, price, description | #俄语标签 ≈30 | 白底+场景 |
| AliExpress | ≤128 | title, price, images | 后端关键词 | 纯白底主图 |

> 同一标题要跨多个平台时，以**最严上限**为准（如 eBay ≤80 与 TikTok 推荐 ≤100 并存时取 80）。
### 17. 合规审查（双层，跨境模式强制）

跨境模式下，标题/副标题/图片文字/alt text **全部**过两层，缺一层不算完成。

**Layer 1 — 规则库关键词**
- 按 `市场 × 品类(general/health/beauty)` 取规则集，再叠 `平台 override`，**取更严者**
- **整词边界匹配**：`beverage` 不得触发 `best`
- `high` → 必须改写；`medium` → 改写或补充硬性限定；`low` → 记录
- 详细词表：`references/compliance-rules.md`（人读）／`references/compliance-rules.json`（机器读）

**Layer 2 — 隐喻/变相违规（关键词拦不住的部分）**
- 绝对化换皮：`best` → `unbeatable value` / `nothing compares` → **仍违规**
- 价格换皮：`cheapest` → `prices others can't match` → **仍违规**
- 免运费换皮：`free shipping` → `shipping is on us` → **仍违规**
- 假紧迫换皮：`limited time only` → `before it's gone` / `last chance` → **仍违规**（除非有真实截止日）
- 判定尺子：**能不能举证**。无第三方报告/无认证/无条款 → 不写。

**六类必须隐晦化的内容**（用户"促销要隐晦"的落地口径）
| 类型 | 禁止直写 | 合规替代方向 |
|------|---------|------------|
| 绝对化 | best / #1 / 100% / guaranteed | 具体工艺与实测（hand-sanded, laser-pair matched） |
| 价格 | sale / discount / cheapest | 删掉，靠规格与质感表达价值 |
| 免费 | free shipping / free gift | 删掉或写清条款（跨境图内一律不写） |
| 紧迫 | limited time / last chance | 用场景氛围（礼盒、季节光），不写字面倒计时 |
| 环保 | eco-friendly / carbon neutral | 已有认证才写认证名 |
| 医疗 | cure / treats / fda approved | 完全删除 |

### 18. 声明接地（Claim Grounding）

写文案前先做这一步，比写完再改便宜。

1. **无依据不写**：输入资料里没有的能力，一个字不写
2. **不越级**：有序能力不得超 ground truth（防水：防泼溅0 < 抗水1 < 防水2 < 可游泳3 < 可潜水4，IP 等级自动映射 IPX7→3、IP68→4）
3. **数字可溯源**：续航/容量/尺寸/数量/百分比/IP 等级必须来自输入或确定性换算，禁止顺口写
4. **独立能力不推导**：可微波 / 可冷冻 / 可烤箱 / 可洗碗机 / 军工级 / 低致敏 / 婴儿可用 / 食品级 —— 输入明确写了才能出现

内部溯源标签（不进成品）：`input` / `tool_result` / `computed` / `reasoning` / `unverifiable`（后者必须删除或改写）。
常见漏洞写法与改法、完整能力阶梯见 `references/claim-grounding.md`。

### 19. 市场画像与文化禁忌（跨境必查）

确认目标市场后**必查**，直接决定配色、模特/场景、画幅、字体与禁忌：

| 市场 | 审美风格 | 画幅 | 关键禁忌 |
|------|---------|------|---------|
| US | clean_direct 干净直白 | 16:9 / 9:16，大号粗字幕 | 绝对化、医疗声明 |
| SEA | vibrant_promo 活力促销 | 9:16 竖版 | **脚底朝镜头**、**左手递物**、斋月酒猪暴露 |
| NEA(JP/KR) | minimal_refined 极简精致 | 16:9 详细演示 | **4 件装/价格尾数 4**、夸张承诺 |
| EU | eco_modern 自然现代 | 16:9 电影感 | 无证据环保声明、假倒计时 |
| ME | luxury_gold 奢华金调 | 9:16 竖版，阿英双语 | 暴露着装、酒猪同框、**左手递物**、宗教符号滥用 |

完整画像（配色/字体/模特/旺季/监管）见 `references/market-profiles.md`。

### 20. 标题多版本交付（可选，默认开）

单条标题容易过拟合。默认给 **3 条变体**，按 `角度 × 语气` 组合，并说明各自适用场景：

- **角度**：`pain_point`（痛点）｜`benefit`（利益）｜`social_proof`（信任状）｜`urgency`（紧迫）
- **语气**：`conservative`（保守）｜`bold`（大胆）｜`playful`（轻快）
- ⚠️ `urgency` 角度**只有在存在真实截止/真实库存事实时**才允许使用，否则跳过该角度
- 交付格式：`变体1｜角度｜语气｜适用平台｜一句话理由`
- 若用户要 A/B：给出 50/50 流量分配建议与观察指标（CTR / CVR）
### 21. Agent-Readable 商品层（AEO for Listings）

**这是本 skill 的重心收敛点。** 曝光入口正从货架迁移到购物 Agent（千问 Go / 京东东东 / 豆包帮你选 等）——Agent 读不到的字段，等于在 AI 推荐里不存在。

#### 21.1 六层模型

```
L0 人读层  title / bullets / description / images
L1 结构层  canonical attributes + JSON-LD
L2 问答层  answer-first chunks（一问一答 ≤60 词）
L3 证据层  claim → 支撑字段（溯源）
L4 边界层  compatibility / 不合适场景 / 测量基准 / 预期管理
L5 视觉层  image ↔ field 映射（哪张图证明哪个字段）
```

**铁律**：L1–L4 只写可核验值，`premium / high-quality / best` 一律留在 L0。

#### 21.2 必填字段（缺一即不合格）

- **身份**：canonical name / brand / model / SKU / 变体轴 / `pack_quantity`（`6 pairs = 12 sticks` 必须写清）
- **分类**：类目路径 / target_user / use_environment
- **规格**：每个数值带 **单位 + 测量基准**（`length 16.0 in / 406 mm (tip-to-end)`）
- **能力**：只列有依据的，且标注支撑字段；不得越级或推导（对接第 18 节）
- **包装内容**：逐项 + 数量
- **条款**：availability / lead_time / return_policy / warranty（**有才写**），`last_verified` 日期
- `gtin` / 评分：**没有就留空，绝不编造**

#### 21.3 退货预防字段（Expectation Matching）

退货本质是预期不匹配。必须填 ≥6 项，其中 `not_suitable_for` **必填**：

`size_reference`（日常物体类比）· `material_feel` · `break_in_period` · `tolerance_note` · `color_variance` · `not_suitable_for` · `compatibility_matrix` · `care_instructions`

> `not_suitable_for` 同时降退货、降差评，并让 Agent 在"这款适合我吗"里给出可信回答。

#### 21.4 验收（不许推理）

写 10–15 条购物 Agent 会问的问题 → 逐条标注 `直接命中 / 需推理 / 不能` → 只要出现后两者就补字段或拆 chunk，**不许用文案补救**。
另做**五处一致性检查**：title / bullets / JSON-LD / Q&A / 图片文字里同一数值必须完全一致。

> 完整字段表、JSON-LD 骨架、12 个必备意图、平台映射与反模式 → `references/agent-readable-spec.md`
> 可直接填写的机器模板 → `references/agent-readable-template.json`

### 22. 视觉转化延伸（Arena → Conversion）

视觉不再只追求"好看"，而是**可转化 + 可核验**。每张图必须承担明确职能：

| 职能 | 对应图位 | 判定标准 |
|------|---------|---------|
| **吸引**（CTR） | 首图 | 缩略图尺寸下 1 秒内能认出"是什么 + 差异点" |
| **解释** | 规格图 / 结构图 | 能把 L1 的数值讲清楚，不靠脑补 |
| **证明** | 材质图 / 实测图 / 尺寸对照图 | 每个卖点有画面证据，对应 L3 溯源字段 |
| **防退货** | 兼容性图 / "不适合" 提示图 | 直接呈现 L4 边界，不回避 |

#### 22.1 视觉-字段映射（L5，硬要求）

- 每张图必须能对应 **≥1 个 L1 或 L4 字段**；对不上的图就是装饰，删掉或改造
- 图中出现的每个数值，都要能在 L1 找到同值（否则视为逻辑漏洞）
- `not_suitable_for` 至少有一张图或一个视觉分区承载

#### 22.2 转化检查

- **5 秒测试**：只给首图，5 秒后能否复述"这是什么 / 给谁用 / 和别家差在哪"
- **缩略图测试**：缩到手机列表宽度仍可辨识主体与差异
- **决策前置**：核心决策信息（尺寸/兼容/数量）必须出现在第 2–3 图，不能藏到第 6 图
- **Agent 一致性**：Agent 口述的卖点与落地页首图/前两图必须一致 —— 不一致会显著抬高跳出与退货
- **静音测试**（视频）：无声也能看懂主线

> 与第 6 节 6 图叙事、第 6.1 封面锚点、`carousel-design-spec.md` 的风格库配合使用：风格决定"看起来像什么"，本节决定"这张图证明什么"。

### 23. 趋势依据（使用边界）

本 skill 的方向来自行业观察：曝光入口向购物 Agent 迁移；AI 辅助优化详情页可降低退货；平台 AI 托管提升成交。

**约束**：这些是**方向性判断**，不是本 skill 的产出承诺。禁止把"降低退货四成""成交 +70%"等第三方数字写进商品文案，也禁止向用户承诺使用本 skill 会带来具体增幅。任何量化效果必须由用户自有数据验证。

## 完整工作流程

### Step 1: 输入接收
接收用户输入：商品图片文件路径 + 商品标题/描述文字（如有）

### Step 2: 主体识别
- 分析所有输入图片，识别商品主体
- 判断品类、材质、风格、规格
- 如无法确定 → 请求用户确认商品主体是什么

### Step 3: 模式判断
- 检测是否触发跨境模式条件
- 锁定语言和视觉限制
- 确认**目标市场**（US/SEA/NEA/EU/ME/其他）→ 载入第 19 节市场画像
- 确认**目标平台** → 载入第 16 节平台上限（多平台取最严）
- 确认品类子集（general/health/beauty）→ 载入第 17 节合规规则集
- 判断是否启用 Excel 驱动模式

### Step 4: 搜索成熟方案
- 搜索该品类在 Amazon/Shopify/跨境平台的标题和图片优化方案
- 整理关键词策略
- 搜索网络上该品类大卖的 listing 分析

### Step 5: 原图诊断
- 按第 4 节输出**固定 JSON 结构**（OCR 逐字 / 检测对象 / 促销词 / 违禁叠加层 / 水印 / 合规标识 / 质量 / flags）
- 检测水印（按第 10 节策略）
- OCR 逐字核对：拼写、大小写、数字、单位、文字是否倒置/镜像
- 检查逻辑错误（尺寸↔型号、数量↔规格）
- 评估设计质量和风格一致性

### Step 6: 水印处理（如需）
- 按水印类型选择合适算法
- 调用去水印工具
- 验证去水印质量（迭代≤3次）

### Step 7: 标题优化
- 先过第 18 节**声明接地**：能力不越级、数字可溯源
- 再按跨境/国内模式输出优化后的标题
- 确保嵌入 5-7 个搜索关键词
- 标题结构符合公式
- 按第 16 节平台规则调整长度（多平台取最严）和风格
- 过第 17 节**双层合规审查**（关键词 + 隐喻变相违规）
- 默认输出 3 条变体（第 20 节：角度 × 语气）

### Step 8: Prompt 模式选择
- 用户是否提供了自定义模版？（模式 A）
- 用户是否提供了参考图？（模式 B）
- 用户是否提供了竞品链接？（模式 C）
- 默认模式 → 按标准 6 图结构生成

### Step 9: 设计风格决策
- 按设计风格智能匹配系统选择最佳风格
- 参考品类→风格映射表
- 执行风格选择检查清单
- 选择风格变体

### Step 10: 轮播图方案设计
- 按标准 6 图结构设计每张图的视觉方案
- 每张图写完整 prompt（含所选风格锚点 + 反AI处理 + 参考图 + 风格变体）
- 统一风格规范贯穿全部图片

### Step 11: 自检
- 文字正确性（OCR 逐字）／风格一致性／水印清除
- 合规双层审查（第 17 节）／声明接地（第 18 节）／市场禁忌（第 19 节）
- Agent-Readable 验收（第 21.4 节）／视觉-字段映射（第 22.1 节）
- 如有问题 → 微调后重新生成（≤3次）

### Step 12: 人读层输出 / 生图
- 输出优化后标题（中/英文双版本，含 3 条变体）
- 输出 6 张图 prompt（含视觉-字段映射说明）
- 如有 image_gen/imagegen 能力 → 按顺序生成图片
- 清理临时文件

### Step 13: Agent-Readable 层交付（默认交付，非可选）
- 按第 21 节产出：L1 字段表 + L2 answer-first chunks + L4 边界层
- 机器格式：`product-facts.md`（必出）+ JSON-LD（需上站时）+ 平台属性映射
- 跑 21.4 验收：10–15 条 Agent 问题 + 五处一致性检查
- 跑 22.1 视觉-字段映射检查：每张图至少对应 1 个字段
- 交付最终结果（人读层 + 机器层 一并给出）

## 脚本

安装依赖脚本（Python 去水印等）：

```bash
# 传统水印去除基于 OpenCV
pip install opencv-python pillow numpy
```

## 参考资源

- `references/amazon-listing-best-practices.md` — Amazon Listing 优化最佳实践
- `references/prompt-templates.md` — Prompt 模板库
- `references/carousel-design-spec.md` — 轮播图设计规范（含流行方案库和品类映射决策系统）
- `references/external-insights.md` — 外部项目吸收分析报告
- `references/compliance-rules.md` — 合规禁用词规则库（US/EU/UK/JP × 平台 override × 双层审查）
- `references/compliance-rules.json` — 上述规则库的机器可读版
- `references/claim-grounding.md` — 声明接地：能力阶梯、数字核验、溯源标签
- `references/market-profiles.md` — 5 大市场画像、视觉指导、文化禁忌、旺季
- `references/agent-readable-spec.md` — Agent 可读层：六层模型、必填字段、退货预防字段、12 意图、验收与反模式
- `references/agent-readable-template.json` — Agent 可读层的可填写机器模板

## 代理元数据

对应的 agents/openai.yaml 文件提供了 UI 层面的技能描述和触发提示。
