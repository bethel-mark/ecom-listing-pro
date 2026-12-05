# 外部项目吸收分析报告

> 对三个相关开源项目的深度分析，提取可吸收的能力，完善 ecom-listing-pro 技能

---

## 项目 1：GargantuaX/gemini-watermark-remover ⭐4953

**项目地址：** https://github.com/GargantuaX/gemini-watermark-remover

### 可吸收的核心能力

| 能力 | 说明 | 吸收方式 |
|------|------|---------|
| **Reverse Alpha Blending** | 数学精确的去水印公式，非 AI inpainting | 在 skill 水印章节增加算法选择建议 |
| **自动水印检测机制** | Gemini 已知输出目录 + 本地锚点搜索 | 作为参考方案加入文档 |
| **SDK 化封装** | createWatermarkEngine() 重用 alpha 缓存，批量处理性能优化 | 在设计 API 时参考 |
| **多形态交付** | Online / Chrome Ext / Userscript / CLI / Skill / SDK | 参考扩展模式 |
| **视频水印去除** | 支持视频帧级去除 | 作为扩展方向 |
| **防指纹干扰提示** | Canvas Fingerprint Defender 兼容性检查 | 加入处理环境检查清单 |
| **CLI 批处理** | gwr.mjs remove <input> --output <file> | 参考设计脚本化工作流 |

### 对我 skill 的价值 ★★★★☆

核心价值在于**水印去除的精确算法策略**，可直接引用作为技术方案备选。

---

## 项目 2：coral870921-source/Ozon-Profit-Skills ⭐12

**项目地址：** https://github.com/coral870921-source/Ozon-Profit-Skills

### 可吸收的核心能力

| 能力 | 说明 | 吸收方式 |
|------|------|---------|
| **Excel 驱动工作流** | 填中文→AI自动翻译/生成/回写，增量处理不重复覆盖 | 新增 Excel 驱动模式 |
| **三种图片 Prompt 模式** | 自定义模版 / 参考图反推 / 竞品首图模仿 | 加入 prompt 模式章节 |
| **多平台适配** | Ozon / TikTok Shop / Amazon / AliExpress / Shopee | 加入平台适配章节 |
| **增量处理机制** | 只处理新增或修改的行，已生成不重复覆盖 | 加入工作流处理原则 |
| **SEO Tag 生成规则** | 按平台规则生成合规标签，禁止营销词 | 作为标题优化补充 |
| **三列输出结构** | 上目标语言下中文对照 | 对比原有双语方案 |
| **用户可配置模版** | 图片 Prompt 模版完全由用户自定义 | 新增"用户模版"模式 |
| **Claude Code Command** | 以 /command 触发 | 参考设计 CLI 触发方式 |

### 对我 skill 的价值 ★★★★★

核心价值在于**Excel 驱动的跨境电商自动化工作流**，这是非常实用的模式，用户只需填中文 Excel 即可。

---

## 项目 3：buluslan/gpt-image2-ecommerce ⭐229

**项目地址：** https://github.com/buluslan/gpt-image2-ecommerce

### 可吸收的核心能力

| 能力 | 说明 | 吸收方式 |
|------|------|---------|
| **25 个电商场景模板** | 白底/场景/平铺/微距/海报/社交媒体/UGC/模特/对比/包装/信息图等 | 新增场景模板分类 |
| **智能模板匹配** | 自然语言→自动匹配最佳模板 | 改善 prompt 组合逻辑 |
| **参考图一致性** | --image 传入产品图保持一致性 | 加入参考图章节 |
| **反 AI 感处理** | CCD 胶片质感/可见瑕疵/不完美构图 | 新增反AI感处理章节 |
| **4 种风格变体** | 每场景 4 种 style variant | 加入风格变体系统 |
| **HTTP 服务模式** | curl POST 调用替代 CLI | 增加可选调用模式 |
| **Prompt 编写原则** | 简洁为王/自然语言优先/材质描述 | 整合到 Prompt 工程化章节 |
| **模板 JSON 结构化** | 每模板含 keywords/trigger_phrases/variants | 参考设计 JSON 结构 |
| **结果清理机制** | 自动清理临时文件 | 加入工作流清理步骤 |
| **多 Agent 兼容** | Claude Code / OpenClaw / Cursor / Windsurf | 扩展兼容说明 |

### 对我 skill 的价值 ★★★★★

核心价值在于**25 个电商场景的模板分类 + 风格变体 + 反 AI 感处理**，直接提升图片生成的多样性和真实感。

---

## 综合吸收清单

### 立即吸收到 SKILL.md 的内容

- [ ] **1. 新增「Prompt 生成模式」章节** — 自定义模版 / 参考图反推 / 竞品首图模仿
- [ ] **2. 新增「25 场景模板触发词」映射表** — 白底/场景/微距/社交媒体/UGC/等
- [ ] **3. 新增「反 AI 感处理」章节** — UGC/直播间/社媒场景 CCD 质感
- [ ] **4. 新增「水印去除算法策略」** — Reverse Alpha Blending / LaMa / 自动检测
- [ ] **5. 新增「Excel 驱动模式」选项** — 填中文→自动多列生成
- [ ] **6. 新增「平台适配」章节** — Amazon / Shopee / Lazada / Ozon / TikTok Shop
- [ ] **7. 新增「风格变体系统」** — 每场景多种变体可选
- [ ] **8. 新增「增量处理原则」** — 避免重复工作
- [ ] **9. 新增「参考图一致性」方案** — 传入白底图保品牌一致
- [ ] **10. 新增「HTTP 服务模式」** — 可选 CLI 或 HTTP 调用

### 储备到 references/ 目录

- [ ] **external-insights.md** — 本文件（已完成）
- [ ] **scene-templates/目录** — 25 场景 JSON 模板（借鉴 gpt-image2-ecommerce）
- [ ] **platform-rules/目录** — 多平台标题/Tag 规则（借鉴 Ozon-Profit-Skills）

---

## 项目 4：ecom-agent-v5.0（千问 Arena 提交）⭐ 内部素材

**来源**：`~/Downloads/千问arena提交/ecom-agent-v5.0.zip`（279 行 README，75 单元测试，纯标准库）
**性质**：Python Agent **框架/应用**，不是 Codex skill —— 不能直接安装，只能提取知识资产。

### 可吸收（已吸收）

| 能力 | 原实现 | 吸收落点 |
|------|--------|---------|
| 合规规则库 | `config/compliance/rules.json`：US/EU/UK/JP × general/health/beauty × 5 平台 override，含 severity / rationale / 法规依据 | `references/compliance-rules.md` + `.json`；SKILL 第 17 节 |
| 双层合规审查 | 规则关键词 + LLM 语义（拦 `unbeatable value` 这类换皮） | SKILL 第 17 节（Layer 1/2 + 六类隐晦化口径） |
| 图片诊断 JSON | ImageAgent vision schema：promo_text / prohibited_overlay / watermark / quality / flags | SKILL 第 4 节结构化诊断 |
| 图片合规标识扫描 | VisionBridge `_COMPLIANCE_MARKERS`：FDA/CE/FCC/RoHS/WARNING/警告/认证…带级别 | SKILL 第 4 节合规标识扫描 |
| 7 种封面风格 | bold / artistic / comparison / authentic / spec_card / feature_card / material | SKILL 第 6.1 节命名锚点 |
| 平台上限与必填 | Amazon ≤200 … eBay ≤80 … Temu ≤100 … Walmart ≤200(rec 50-75) + required_fields | SKILL 第 16 节平台表补全 |
| 标题多变体 | 4 角度 × 3 语气 + A/B 建议 | SKILL 第 20 节 |

### 未吸收（明确不做）

| 内容 | 原因 |
|------|------|
| Kernel / Seam / PluginRegistry / SideEffect Saga / Trajectory DB | 是**应用运行时**的工程骨架；skill 是指令层，无运行时，套用只增加噪音 |
| ModelRouter / Batch workers / PTC 动作白名单 | 同上，属执行引擎职责 |
| Metrics / FeedbackLoop KPI 基准（吉宏数据） | 需要真实运营数据喂养；skill 内写死基准会变成虚假指标 |
| 75 个单元测试 / app.py / main.py CLI | 不进 skill；如要复用框架，应以独立项目方式使用该 zip |

---

## 项目 5：ecom-agent-v5-4（v5 分支）⭐ 内部素材

**来源**：`~/Downloads/千问arena提交/ecom-agent-v5.zip`（v5.0 的更早分支，v5.0 是其超集）

### 可吸收（已吸收）

| 能力 | 原实现 | 吸收落点 |
|------|--------|---------|
| 定性声明接地 | `config/capability_rules.json`：ordered 阶梯（防泼溅<抗水<防水<可游泳<可潜水，IP 映射）+ independent 开关（耐温/抗摔/肤体安全） | `references/claim-grounding.md`；SKILL 第 18 节 |
| 数字声明核验 | ClaimVerifier：续航/容量/百分比对照 ground truth | 同上（第 18 节第 3 条） |
| 事实溯源 | HallucinationGuard：input/trajectory/tool_result/computed/reasoning/unverifiable | 同上（溯源标签） |
| 市场画像 | `market_profiles.json`：5 市场 aesthetic_style / visual_direction / cultural_taboos / platform_mix | `references/market-profiles.md`；SKILL 第 19 节 |
| 本地化视觉指导 | LocalizationAgent：模特族裔/配色/画幅/字幕语言/文化敏感点 | 同上 |

### 未吸收

同项目 4（框架骨架、PTC 参数 schema 预检、KPI 飞轮、8 Agent 编排）——属运行时，非指令层。

---

## 本轮吸收判据（为什么 >50% 就收）

对每条候选内容问四个问题，**中 2 条以上即吸收**：
1. 填补现有 skill 的**明显缺口**？ → 合规词表（原只有"禁止促销词"一句）、市场禁忌（原完全没有）、声明接地（原只有"检查逻辑错误"）
2. 能否**直接变成可执行清单**而非口号？ → 能（词表带 severity 与法规依据；禁忌带具体动作）
3. 是否与已有内容**冲突或重复**？ → 不冲突；平台表是补全，风格锚点是补充
4. 是否引入**运行时依赖**？ → 不引入（纯 JSON/规则/清单）

结论：合规库、声明接地、市场画像、图片诊断 schema、平台补全、标题多变体 → **全部吸收**；
框架工程骨架、KPI 基准、单元测试 → **不吸收**（保持 skill 轻量）。
