# 合规禁用词规则库（跨境模式强制）

> 来源：ecom-agent-v5.0 `config/compliance/rules.json`（规则数据驱动，可扩展）
> 用法：跨境模式下，标题、副标题、图片文字、alt text **全部**过此表；命中 `high` 必须改写，命中 `medium` 必须改写或标注条件。

## 一、双层审查架构（必须两层都过）

**Layer 1 — 关键词规则匹配**
- 按 `市场 × 品类` 选规则集，再做 `平台 override`
- **整词边界匹配**：`beverage` 不应触发 `best`；先 tokenize 再比对
- 命中 `high` → 阻断改写；命中 `medium` → 改写或补充限定；命中 `low` → 记录

**Layer 2 — 语义/隐喻违规审查**
- 关键词拦不住的**变相违规**必须靠语义判断，例如：
  - `best` → 改写成 `unbeatable value` / `nothing compares` / `the only one you need` → **仍违规**
  - `cheapest` → `prices others can't match` / `why pay more` → **仍违规**
  - `free shipping` → `shipping is on us` / `zero delivery cost` → **仍违规**
  - `100%` → `totally` / `completely` / `full stop` → 视语境，绝对化仍违规
  - 假紧迫：`limited time only` → `before it's gone` / `last chance` / `don't miss out` → **仍违规**（除非有真实截止日）
- 判定原则：**能不能举证**。无第三方报告、无认证、无明确条款 → 不写。

## 二、市场规则集

### US（依据 FTC 广告规则 / FDA / Amazon 政策）
| 规则 | 级别 | 禁用词 |
|------|------|--------|
| absolute_claims | high | best, cheapest, #1, number one, guaranteed, 100%, perfect, miracle, cure, world's best, top rated, lowest price |
| false_urgency | medium | limited time only, act now, once in a lifetime, buy now or lose |
| unsubstantiated_free | medium | free gift, free shipping（无条款披露时） |
| medical_unsubstantiated | high | fda approved, cures, treats disease, medical grade, clinically proven to cure |

US 品类加严：
- **health**（high）：cures, treats, prevents disease, fda approved, miracle cure, heals, therapeutic, anti-cancer, kills virus, boosts immunity
- **beauty**（medium）：anti-aging, wrinkle cure, fda approved, heals scars, permanent results, clinically proven

### EU（依据 UCPD 2005/29/EC、Empowering Consumers Directive、Green Claims Directive、EU MDR）
| 规则 | 级别 | 禁用词 |
|------|------|--------|
| absolute_claims | high | best, guaranteed, 100%, miracle, cure, cheapest, number one, free |
| greenwashing | high | eco-friendly, carbon neutral, zero emission, 100% sustainable, green, environmentally safe, biodegradable（无认证/证据时） |
| medical_unsubstantiated | high | cures, fda approved, treats disease, miracle cure |

### UK（依据 CMA / ASA）
| 规则 | 级别 | 禁用词 |
|------|------|--------|
| absolute_claims | high | best, guaranteed, 100%, miracle, cure, cheapest |

### JP（依据 景品表示法 — 不当表示）
| 规则 | 级别 | 禁用词 |
|------|------|--------|
| absolute_claims | high | best, no.1, 100%, guaranteed, perfect, miracle |

> 注意：此处禁用词是**英文**词表。目标市场语言（日/德/法/西/阿/泰/越/印尼）需按同义改写规则本地化判断——**语义等价即同等禁止**。

## 三、平台覆盖规则（优先级高于市场规则，取更严）

| 平台 | 级别 | 禁用词 | 依据 |
|------|------|--------|------|
| Amazon | high | free shipping, sale, discount, best price, on sale, lowest price, bestseller | 标题禁价格/可得性/保证类表述 |
| TikTok Shop | medium | best, 100%, miracle, cure, guaranteed, cheapest | 禁误导性促销与绝对化 |
| Temu | medium | best, 100%, guaranteed, luxury, genuine leather | 禁无依据最高级与品牌/材质不实指称 |
| eBay | medium | authentic, genuine, warranty, guaranteed | 禁误导保证与未授权品牌引用 |
| Walmart | high | best, 100%, free shipping, sale, guaranteed | 禁无依据声明与促销词入标题 |

## 四、扩展方式

新增市场/品类/平台时，**不改逻辑只加数据**。参考结构：

```json
{
  "markets": {"<CODE>": {"name": "", "default_set": "general",
    "rule_sets": {"<category>": {"<rule_id>": {
      "severity": "high|medium|low",
      "rationale": "法规依据",
      "terms": ["..."]}}}}},
  "platform_overrides": {"<platform>": {
    "severity": "medium", "rationale": "", "terms": ["..."]}}
}
```

机器可读版见同目录 `compliance-rules.json`。

## 五、使用清单

- [ ] 已确认目标市场（US/EU/UK/JP/其他）与品类（general/health/beauty）
- [ ] 已套用平台 override，取更严者
- [ ] Layer 1 全词表扫描完毕，high 全部改写
- [ ] Layer 2 隐喻改写检查：把"绝对化/价格/紧迫/免费/环保/医疗"六类换成**可举证的具体事实**
- [ ] 改写后不再出现同义替换的变相违规
