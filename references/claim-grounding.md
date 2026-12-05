# 声明接地（Claim Grounding）— 防"不符合常识/逻辑漏洞"

> 来源：ecom-agent-v5 定性声明接地（capability_rules.json）+ HallucinationGuard + ClaimVerifier
> 用途：写标题、卖点、图片文字**之前**先过这一层。写出来再改，代价更大。

## 一、三条硬规则

1. **无依据不写**：商品输入的 `description / features / specs` 里没有的能力，一个字都不写。
2. **不越级**：有序能力（防水等）不得写到超过 ground truth 的层级。
3. **数字可溯源**：任何数字（续航、容量、尺寸、数量、百分比、IP 等级）必须来自输入规格或明确计算，禁止"顺口写"。

## 二、有序能力阶梯（ordered）

### 防水等级（只能同级或降级描述）

| 层级 | 允许表述 | 对应 IP |
|------|---------|---------|
| 0 | splash-proof / 防泼溅 | — |
| 1 | water resistant / 抗水 | IPX4·IPX5·IP54·IP55 |
| 2 | waterproof / 防水 | IPX6·IP65·IP66 |
| 3 | for swimming / 可游泳佩戴 | IPX7·IP67 |
| 4 | diving / 潜水 | IPX8·IP68 |

> 违规示例：防泼溅产品（level 0）写 `perfect for swimming laps`（level 3）→ **tier_escalation，必须拦截**。
> 反例也要防：IPX7 产品只写 `splash-proof` 属于自我贬低，可提级表述但不许超过 IPX7 对应层级。

## 三、独立能力开关（independent）

以下能力**互不推导**，ground truth 明确写了才能出现：

**耐温**
- 可冷冻 / freezer-safe
- 可微波 / microwave-safe
- 可烤箱 / oven-safe
- 可洗碗机 / dishwasher-safe
- 耐高温 / heat-resistant

> 违规示例：普通饭盒写 `microwave safe` → 拦截。

**抗摔**
- 军工级 / military-grade / MIL-STD
- 防摔测试 / drop-tested（如 `8ft drop` 需有实测依据）
- 防震 / shockproof

> 违规示例：普通手机壳写 `military-grade protection` → 拦截。

**肤体安全（高监管敏感，最严）**
- 低致敏 / hypoallergenic
- 婴儿可用 / baby-safe
- 食品级 / food-grade
- 皮肤科测试 / dermatologist-tested

> 违规示例：无报告写 `hypoallergenic` → 拦截。食品级/婴儿可用需对应检测报告。

## 四、数字声明核验

抽取文案中所有数字声明，逐条对照输入：

| 声明类型 | 示例 | 处理 |
|---------|------|------|
| 时长 | 40h 续航写成 99h | 拦截，改为 ground truth 值 |
| 容量 | 500ml 写成 750ml | 拦截 |
| 尺寸/重量 | 16.0 in 写成 16.5 in | 拦截（单位也要一致） |
| 百分比 | "99% 用户满意" 无调研 | 拦截，删除 |
| 数量 | 6 pairs 写成 12 pairs | 拦截 |
| 年份/寿命 | "70 年树龄" 无依据 | 删除或改为 "slow-grown hardwood" |
| 等级 | IPX4 写成 IPX8 | 拦截 |

单位换算要显式：
- 英寸 → 毫米 ≈ ×25.4（16.0 in ≈ 406 mm，15.5 in ≈ 394 mm）
- 直径 0.56 in ≈ 14.3 mm，0.54 in ≈ 13.7 mm

## 五、溯源标注（内部检查用，不写进成品）

每条事实性表述归到一个来源，否则视为 `unverifiable` 并删除：

| 来源标签 | 含义 |
|---------|------|
| `input` | 来自商品资料/用户提供字段 |
| `tool_result` | 来自抓取或工具返回 |
| `computed` | 由输入确定性计算得出（换算、合计） |
| `reasoning` | 建议/主张（不含事实断言，安全） |
| `unverifiable` | 无来源 → **删除或改写为不含断言的表达** |

强断言词（出现即需举证，否则改写）：
`best / #1 / number one / guaranteed / zero risk / 100% / clinically proven / fda approved / leading / top-rated / world's best / most popular / most effective / lowest price / highest quality / unmatched / unbeatable / unrivaled / cure(s)`

## 六、常见"看起来没问题但其实是漏洞"的写法

| 写法 | 问题 | 改法 |
|------|------|------|
| "Professional-grade" | 无标准定义，等同绝对化 | 改为具体工艺：`hand-sanded, laser-pair matched` |
| "Perfect for beginners and pros" | `perfect` 绝对化 | `suited to both practice and stage` |
| "Lasts a lifetime" | 不可举证 | `built to hold shape under regular play` |
| "Eco-friendly packaging" | EU greenwashing | `packed in FSC-certified kraft sleeve`（有认证才写） |
| "Doctor recommended" | 医疗暗示 | 删除 |
| "Award-winning" | 需奖项名 | 写具体奖项或删除 |

## 七、检查清单

- [ ] 标题/卖点里的每个形容词都能在输入里找到依据
- [ ] 能力词未越级（防水/耐温/抗摔/肤体）
- [ ] 每个数字都来自 input 或 computed，换算显式
- [ ] 无 `unverifiable` 断言残留
- [ ] 绝对化词零命中（配合 compliance-rules.md Layer 1）
