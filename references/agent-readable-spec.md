# Agent-Readable 商品层（AEO for Listings）

> **为什么有这一层**：商品曝光入口正在从"货架"迁移到"购物 Agent"（千问 Go / 京东东东 / 豆包帮你选 等）。
> Agent 读不到、读错、不敢引用的字段，等于在 AI 推荐里**不存在**。
> 本层目标：让商品成为 Agent 的**一手事实源**——可解析、可引用、可核验、可搬运。
>
> 趋势依据（用户提供的行业摘要，**未独立核验**，仅作方向参考）：AI 反向优化详情页可降退货约四成；速卖通 AI 托管成交 +70%。
> 按本 skill 自身规则，上述数字不得写入商品文案，只能作为内部方向依据。

---

## 一、六层模型（人读层 + 五层机器层）

```
L0 人读层  title / bullets / description / images      ← 传统 listing
L1 结构层  canonical attributes + JSON-LD schema.org    ← Agent 用来抽事实
L2 问答层  answer-first Q&A chunks（一问一答，≤60 词）   ← Agent 用来直接回答
L3 证据层  claim → 支撑字段（溯源）                      ← Agent 用来判断可信度
L4 边界层  compatibility / exclusions / 测量基准 / 预期管理 ← 降低退货
L5 视觉层  image ↔ field 映射（哪张图证明哪个字段）        ← Agent 与人都能核验
```

**铁律**：L1–L4 **不写形容词**，只写可核验值。`premium / high-quality / best` 一律移到 L0。

---

## 二、必填字段（缺失即视为不合格交付）

### 2.1 身份（Identity）
| 字段 | 说明 | 关键陷阱 |
|------|------|---------|
| `product_name_canonical` | 唯一标准名（不含营销词） | 一个商品只能有一个标准名 |
| `brand` | 品牌 | 无品牌写 `unbranded`，不要编 |
| `model` / `sku` | 型号/SKU | 变体必须共享父 SKU + 独立子 SKU |
| `gtin_upc_ean` | 条码（有则填） | **没有就留空，绝不编造** |
| `variant_axes` | 变体维度：size / color / pack_count | 变体差异必须进表格，不能只在图里 |
| `pack_quantity` | 包装数量 + 单位 | `6 pairs = 12 sticks` 必须写清 |

### 2.2 分类（Taxonomy）
- `category_path`：平台类目路径（Amazon browse node / Google Product Category / 平台类目 ID）
- `target_user`：适用人群（beginner / intermediate / professional / kids 6+ …）
- `use_environment`：studio / stage / practice pad / home / outdoor …

### 2.3 规格（Specs，**必须带单位与测量基准**）
| 字段 | 要求 |
|------|------|
| `dimensions` | 每个数值给 `value + unit + basis`，例：`length 16.0 in / 406 mm (tip-to-end)` |
| `weight` | 单品 + 包装分列 |
| `material` | 成分/树种 + 处理工艺，例：`northern hard maple, sand-sealed` |
| `finish` | 表面处理 |
| `color` | 色名 + 可选色系（供 Agent 匹配"深色/浅色"意图） |

> **测量基准是退货第一杀手**：长度是否含棒头、直径量哪一段、容量是否含盖 —— 不写清楚，Agent 转述时必然偏差。

### 2.4 能力（Capability，须与 `claim-grounding.md` 对齐）
- 只列**已有依据**的能力，并写证据字段：`capability: waterproof(IPX7) ← spec.ip_rating`
- 有序能力（防水）、独立能力（可微波/军工级/低致敏）**不得跨级或推导**
- 没有的能力写进 L4 边界层（`not_suitable_for`），而不是删掉

### 2.5 包装内容（In the box）
- 逐项 + 数量，例：`12 x drumsticks (6 pairs), 1 x kraft sleeve`
- Agent 高频问题："几支？""含收纳袋吗？" → 必须能一问即答

### 2.6 可用性与条款（只写事实）
- `availability`、`lead_time`、`ships_to`、`return_policy`、`warranty`（**有才写**）
- `last_verified`：每条事实组的核验日期（价格/库存尤其需要）

---

## 三、退货预防字段（Expectation Matching）★ 本层最有商业价值的部分

退货的本质是**预期与实物不匹配**。以下字段专门消灭"和想的不一样"：

| 字段 | 作用 | 示例 |
|------|------|------|
| `size_reference` | 用日常物体类比尺寸 | `16.0 in ≈ 一支标准筷子长度的 1.4 倍` |
| `material_feel` | 触感/手感预期 | `light and lively, less dense than hickory` |
| `break_in_period` | 磨合期预期 | `no break-in required` / `2–3 sessions to settle` |
| `tolerance_note` | 天然材料合理公差 | `natural grain varies; ±1 mm on diameter` |
| `color_variance` | 色差预期 | `wood tone varies from pale to amber` |
| `not_suitable_for` | **明确不是什么** | `not intended for heavy metal or marching battery` |
| `compatibility_matrix` | 适配/不适配清单 | 表格：设备/型号 → fits / partial / no |
| `care_instructions` | 养护，直接影响寿命投诉 | `wipe dry; avoid prolonged soaking` |

> `not_suitable_for` 是最被低估的字段：它同时**降退货**、**降差评**、并让 Agent 在"这款适合我吗"的对话里给出可信回答（可信度 → 推荐权重）。

---

## 四、机器格式（同一事实源，五种渲染）

| 渲染目标 | 用途 | 要点 |
|---------|------|------|
| `product-facts.md` | Agent 抓取 / 人工复核 | 纯文本、answer-first、chunk 友好、每段一个事实 |
| JSON-LD `Product` | Google / 通用 Agent | `additionalProperty` 承载自定义属性；变体用 `hasVariant` / `isVariantOf` |
| 平台属性表 | Amazon / Shopify metafield / TikTok | 字段名按平台映射，值不变 |
| CSV 属性表 | 批量处理 / Excel 模式 | 一行一 SKU，一列一属性，禁止合并单元格 |
| Q&A chunks | 对话式 Agent | 一问一答，≤60 词 |

**JSON-LD 最小骨架**

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "<canonical name>",
  "brand": {"@type": "Brand", "name": "<brand>"},
  "sku": "<sku>",
  "gtin": "<仅在真实存在时填写>",
  "material": "<material>",
  "additionalProperty": [
    {"@type": "PropertyValue", "name": "length", "value": "16.0", "unitText": "in"}
  ],
  "isVariantOf": {"@type": "ProductGroup", "name": "<parent>"},
  "offers": {"@type": "Offer", "priceCurrency": "<cur>", "availability": "https://schema.org/InStock"}
}
```
> `aggregateRating` / `review` **只在真实存在时**输出。编造评分属于虚假结构化数据，比文案违规更严重。

---

## 五、Answer-First 分块规范（L2）

每条 chunk 结构固定三段：

```
Q: <用户/Agent 会问的原话>
A: <第一句直接给答案>  <第二句限定条件>  <第三句出处字段>
```

规则：
- 一 chunk 一事实，≤60 词
- 第一句必须是答案本身，不能是"这取决于…"（限定放第二句）
- 禁止跨 chunk 引用（Agent 可能只取到一块）
- 数字必须与 L1 完全一致（不一致 = 最高危错误）

**必备 12 个意图（缺一即扣分）**

| # | 意图 | 典型问法 |
|---|------|---------|
| 1 | 是什么 | "这是什么产品？" |
| 2 | 给谁用 | "适合新手吗？" |
| 3 | 尺寸型号 | "5A 和 7A 差多少？" |
| 4 | 材质工艺 | "什么木头？" |
| 5 | 变体差异 | "6 对和 10 对有什么区别？" |
| 6 | 数量 | "一共几支？" |
| 7 | 兼容性 | "能用在电子鼓上吗？" |
| 8 | 养护 | "要怎么保养？" |
| 9 | 寿命预期 | "能用多久？" |
| 10 | 包装内容 | "有收纳袋吗？" |
| 11 | 物流退货 | "能退吗？多久到？" |
| 12 | 不适合什么 | "重击金属能用吗？" |

---

## 六、Agent 可读性验收（Acceptance Test）

交付前自测，**逐条必须只靠字段就能回答，不许推理**：

1. 写 10–15 条"购物 Agent 会问的问题"（含上表 12 意图）
2. 每条标注：能否在 L1/L2 中**直接命中**？（能 / 需推理 / 不能）
3. 出现"需推理"或"不能" → 补字段或拆 chunk，**不许靠文案补**
4. 交叉一致性检查：同一事实在 title / bullets / JSON-LD / Q&A / 图片文字中出现时，数值必须完全一致
5. 单位双写：英制 + 公制同时出现（`16.0 in / 406 mm`）

**不合格的典型信号**
- 需要"看图片才知道"的事实（Agent 可能看不到图）
- 同一属性有两个值（`15.5 in` vs `394 mm` 写成 `395 mm`）
- 只有"pairs"没有"sticks"
- 变体差异只在图里，不在表里
- 用 `premium` 替代具体工艺

---

## 七、多平台字段映射（一份事实源 → 各平台）

| 事实源字段 | Amazon | Shopify | Google Merchant | JSON-LD |
|-----------|--------|---------|-----------------|---------|
| `product_name_canonical` | item_name | title | title | name |
| `brand` | brand | vendor | brand | brand.name |
| `sku` | seller_sku | variant.sku | offerId | sku |
| `dimensions` | item_dimensions | metafield | productDetail | additionalProperty |
| `material` | material_type | metafield | material | material |
| `pack_quantity` | unit_count | metafield | multipack | additionalProperty |
| `not_suitable_for` | 写入 bullet + A+ | metafield | — | additionalProperty |

> 原则：**上游只维护一份**；平台差异只在映射层，不要在 5 个平台各写一版事实（必然漂移）。

---

## 八、反模式清单

| 反模式 | 后果 | 修正 |
|--------|------|------|
| 把营销词塞进属性字段 | Agent 抽到噪声，推荐置信度下降 | 属性只放可核验值 |
| 图片承载关键信息 | 纯文本 Agent 完全读不到 | 关键信息必须进 L1 |
| 变体差异藏在描述里 | Agent 无法比较变体 | 建变体对比表 |
| 数值口径不一（含/不含棒头） | 转述错 → 退货 | 写 `measurement_basis` |
| 编造 GTIN / 评分 | 平台下架 + 信任崩塌 | 留空 |
| 只写"适合所有人" | Agent 无法匹配意图 | 写清 `target_user` + `not_suitable_for` |
| 声称 AI 优化能保证销量 | 违反 claim-grounding | 只描述机制，不承诺结果 |

---

## 九、交付检查清单

- [ ] L1 必填字段齐全（身份/分类/规格/能力/包装/条款）
- [ ] 每个数值带单位 + 测量基准；英制与公制双写
- [ ] 能力字段与 `claim-grounding.md` 一致，无越级、无推导
- [ ] 退货预防字段（8 项）至少填 6 项，`not_suitable_for` 必填
- [ ] 12 个必备意图各有 1 条 answer-first chunk
- [ ] JSON-LD 通过 schema 校验，`aggregateRating` 仅在有真实评价时出现
- [ ] Agent 验收 10–15 条问题全部"直接命中"
- [ ] title / bullets / JSON-LD / Q&A / 图片文字 五处数值完全一致
- [ ] 无中文（跨境模式）、无促销词、无绝对化
