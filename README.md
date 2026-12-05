# 🛒 Ecom Listing Pro — 跨境电商图片与标题智能优化 Skill

> **AI-driven e-commerce listing optimization: auto-diagnose product images, rewrite titles for max conversion, design 5-6 image carousels with intelligent style matching, detect watermarks — with a built-in two-layer compliance engine (US/EU/UK/JP rules × platform overrides), claim grounding that blocks impossible specs, and market profiles that catch cultural taboos before you ship.**
>
> **AI 驱动的跨境电商图片与标题智能优化系统：自动诊断商品图片、重写爆款标题、智能匹配轮播图设计风格、检测水印 —— 并内置双层合规引擎（美/欧/英/日规则 × 平台覆盖）、声明接地（拦截不合常识的规格声明）、市场画像（发货前拦下文化禁忌）。**

---

## ✨ English Highlights / 英文亮点

- 🧠 **Smart Product Recognition** — Auto-identifies product subject from uploaded images; asks for confirmation when uncertain
- 🌐 **Cross-Border Mode** — Strictly no Chinese, no faces, no pricing text. Promotional cues conveyed through emotional metaphor (gift wrap, ribbon, scene atmosphere)
- 🏷️ **Title Optimization Formula** — `[Emotional hook] + [Core material/feature] + [Category keyword] + [Specs] + [Use case] + [Trust signal]` — embeds 5-7 search keywords
- 🎨 **Intelligent Style Matching** — Analyzes product category/material and automatically selects best design style from 8 curated styles, with decision tree and checklist
- 🖼️ **6-Image Carousel Narrative** — Hero → Size → Material → Features → Use Cases → Gift/Heritage
- 💧 **Auto Watermark Detection & Removal** — Supports AI watermark (reverse alpha blending) and traditional watermark (LaMa inpainting)
- ✅ **Built-in Self-Check** — Validates spelling, style consistency, logical accuracy, compliance verification
- 🛡️ **Two-Layer Compliance Engine** — Layer 1 keyword rules (US FTC/FDA · EU UCPD/greenwashing · UK CMA/ASA · JP 景品表示法 × Amazon/TikTok/Temu/eBay/Walmart overrides) + Layer 2 semantic review that still catches disguises like `unbeatable value` or `shipping is on us`
- 🔒 **Claim Grounding** — Ordered capability ladders (splash-proof < water-resistant < waterproof < swimmable < divable, auto-mapped from IPX/IP ratings), independent gates (microwave-safe / military-grade / hypoallergenic), and numeric provenance — stops "40h battery → 99h" style hallucinations
- 🌍 **Market Profiles & Cultural Taboos** — 5 markets (US/SEA/NEA/EU/ME) with palette, aspect ratio, subtitle language and taboos: no soles facing camera (TH/ID), no left-hand presentation (ID/MY/ME), no 4-packs (JP/KR), no unproven eco claims (EU)
- 🆎 **Title Variant Sets** — 3 variants by angle (pain point / benefit / social proof / urgency) × tone, with A/B split advice; `urgency` gated to real deadlines only

## ✨ 中文亮点

- 🧠 **智能主体识别** — 上传商品图即自动分析，不确定时主动询问确认
- 🌐 **跨境/国内双模式** — 跨境严限中文/人脸/促销字眼；国内模式自由使用
- 🏷️ **标题优化公式** — 情感钩子 + 材质 + 品类词 + 规格 + 场景 + 信任锚点
- 🎨 **智能风格匹配系统** — 根据品类自动从8种流行设计风格中匹配最佳方案（不再硬套单一风格）
- 🖼️ **6图叙事结构** — 主图→规格→材质→卖点→场景→情感
- 💧 **自动水印检测** — 支持AI水印和传统水印去除方案
- ✅ **自检+迭代** — 自动检查文字/风格/逻辑/合规，最多3轮微调
- 🛡️ **双层合规引擎** — 第一层关键词规则（美 FTC/FDA · 欧 UCPD/绿色声明 · 英 CMA/ASA · 日 景品表示法 × Amazon/TikTok/Temu/eBay/Walmart 平台覆盖）+ 第二层语义审查，仍能拦下 `unbeatable value`、`shipping is on us` 这类换皮违规
- 🔒 **声明接地** — 有序能力阶梯（防泼溅<抗水<防水<可游泳<可潜水，IPX/IP 等级自动映射）、独立能力开关（可微波/军工级/低致敏）、数字可溯源 —— 拦住"40h 续航写成 99h"这类幻觉
- 🌍 **市场画像与文化禁忌** — 5 大市场（US/SEA/NEA/EU/ME）的配色、画幅、字幕语言与禁忌：脚底不朝镜头（泰/印尼）、左手不递物（印尼/马来/中东）、避开 4 件装（日韩）、欧洲禁无证据环保声明
- 🆎 **标题多变体交付** — 按 角度（痛点/利益/信任状/紧迫）× 语气 给 3 条变体 + A/B 分流建议；`urgency` 仅在真实截止时启用

---

## 🎨 Design Style Matching / 设计风格智能匹配

**Not a one-size-fits-all approach.** The system selects the optimal style based on product category:

| 品类 | 推荐风格 | 说明 |
|------|---------|------|
| Musical instruments, natural materials | **Glassmorphism + Isometric 3D** | Frosted glass panels, warm wood tones |
| Electronics, gadgets | **Minimalist Clean** | White bg, sharp product silhouette |
| Gaming, RGB peripherals | **Cyberpunk / Futuristic Tech** | Neon gradients, glowing edges |
| Food, wine, luxury beauty | **Cinematic / Editorial** | Film-grain, dramatic rim lighting |
| Traditional crafts, tea, stationery | **Japanese Hand-Drawn** | Watercolor, washi paper texture |
| Kids toys, pets, organic | **Soft 3D Clay** | Pastel palette, playful rounded shapes |
| Vinyl, vintage, retro | **Vintage / Retro** | Desaturated, halftone dots, aged paper |
| Skincare, essential oils, tea | **Nature / Botanical** | Green accents, organic shapes |

> **Full 8-style catalog with color palettes, fonts, reference cases → `references/carousel-design-spec.md`**

---

---

## 🛡️ Compliance & Claim Grounding / 合规与声明接地

**Two layers, both required in cross-border mode / 跨境模式两层都要过：**

| Layer | What it catches | 拦截什么 |
|-------|-----------------|---------|
| **L1 Keyword rules** | `best / #1 / 100% / guaranteed / free shipping / eco-friendly / fda approved` per market × category × platform, with severity + regulatory basis | 禁用词（带法规依据与严重级别） |
| **L2 Semantic review** | Disguised violations: `unbeatable value`, `nothing compares`, `prices others can't match`, `shipping is on us`, `before it's gone` | 换皮违规（关键词拦不住的） |

**Claim grounding / 声明接地** — three hard rules: no evidence → don't write；capability tiers never escalate；every number traceable to input or computed value.

| Files | 用途 |
|-------|------|
| `references/compliance-rules.md` | Human-readable rule library + six categories that must be implicitized |
| `references/compliance-rules.json` | Machine-readable (markets × rule sets × platform overrides) |
| `references/claim-grounding.md` | Capability ladders, numeric verification, provenance tags |
| `references/market-profiles.md` | 5-market visual direction, taboos, seasons, regulatory notes |

---

## 📦 Install / 安装

```bash
# Via skill-installer
codex skills install ecom-listing-pro
```

## 🚀 Usage / 使用

1. **Upload product images** (at least 1, more = better diagnosis)
2. **Provide title** (optional — helps with analysis)
3. System auto-completes: subject recognition → mode detection → market research → image diagnosis → watermark handling
4. **Confirm product subject** if uncertain
5. **Receive results**: optimized title + 6-image carousel prompts + optional image generation

---

## 🗂️ Project Structure / 项目结构

```
ecom-listing-pro/
├── SKILL.md                          # Main skill file (core workflow + design system)
├── README.md                         # This file
├── agents/
│   └── openai.yaml                   # UI metadata
├── references/
│   ├── amazon-listing-best-practices.md   # Amazon listing methodology
│   ├── carousel-design-spec.md            # Design spec v2 (8-style catalog + category mapper)
│   ├── prompt-templates.md                # Prompt templates + style anchors
│   ├── compliance-rules.md                # 2-layer compliance library (US/EU/UK/JP × platforms)
│   ├── compliance-rules.json              # Machine-readable rule library
│   ├── claim-grounding.md                 # Capability ladders + numeric provenance
│   ├── market-profiles.md                 # 5 markets: visuals, taboos, seasons, regulations
│   └── external-insights.md               # Absorbed external projects (5 total) + rejection rationale
└── scripts/                          # Utility scripts (WIP)
```

## 🔗 Related Projects / 相关项目

- [gpt-image2-ecommerce](https://github.com/buluslan/gpt-image2-ecommerce) (229⭐) — GPT-Image-2 电商素材生成
- [Ozon-Profit-Skills](https://github.com/coral870921-source/Ozon-Profit-Skills) (12⭐) — 跨境电商自动化
- [gemini-watermark-remover](https://github.com/GargantuaX/gemini-watermark-remover) (4.9k⭐) — AI水印去除

## 🏷️ Tags / 标签

`codex-skill` `ecommerce` `cross-border-ecommerce` `跨境电商` `product-listing` `image-optimization` `title-optimization` `amazon-listing` `shopify` `carousel-design` `glassmorphism` `isometric-3d` `ai-agent` `watermark-removal` `product-photography` `a9-algorithm` `seo` `ecommerce-automation` `dropshipping` `compliance` `ftc-compliance` `claim-verification` `anti-hallucination` `market-localization` `cultural-taboos` `product-safety-claims`

## 📄 License

MIT — Made for Codex. 让每一个商品 listing 都成为爆款。

---

**GitHub 🌟 Welcome! / 欢迎 Star！**
