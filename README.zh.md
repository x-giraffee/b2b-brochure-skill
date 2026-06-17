# B2B Brochure Skill — AI 产品彩页生成指南

> 让 AI 智能体帮你生成专业级中文 B2B 产品彩页（单页/产品手册），品牌无关、后端无关，连接任何兼容 OpenAI Images API 的多模态模型。

## 这个项目是什么

**b2b-brochure** 是一个给 AI 智能体（如 Hermes Agent、Claude、ChatGPT 等）使用的技能文件（Skill），让你的 AI 助手能够：

- 根据你的产品和场景数据，自动设计并生成专业的中文 B2B 彩页
- 避免 AI 图像模型的"Slop 审美"——暗色渐变英雄区、霓虹紫蓝光污染、Emoji 泛滥
- 遵循中国 B2B 企业受众偏好的干净、专业、信息密集的印刷品风格
- 兼容**任何**实现了 OpenAI Images API（`POST /v1/images/generations`）的后端，不锁供应商

## 快速开始

### 1. 把这个 Skill 加载到你的 AI 智能体

不同平台的加载方式：

- **Hermes Agent**：将 `SKILL.md` 放入 `~/.hermes/skills/creative/b2b-brochure/`，`references/` 放在同级目录
- **Claude Code / Cursor**：将项目内容放入项目根目录的 `.skills/` 或作为上下文文件引用
- **其他 AI 工具**：将 `SKILL.md` 和 `references/` 目录作为系统提示或知识库导入

### 2. 配置图像生成后端

b2b-brochure 不绑定任何特定供应商。你需要一个实现了 OpenAI 兼容 Images API 的后端。

**推荐的云端 API（择一即可）：**

| 提供商 | 说明 |
|--------|------|
| **AIHubMix** (aihubmix.com) | 聚合平台，支持 gpt-image-2、gemini-3.x-image-preview 等多种模型，OpenAI 兼容 API |
| **OpenAI** (api.openai.com) | 原生支持，使用 DALL·E 3 等模型 |
| **SiliconFlow** (siliconflow.cn) | 国产平台，OpenAI 兼容 |
| **Any OpenAI-compatible proxy** | 任何标准 `POST /v1/images/generations` 端点 |

**配置方法：**

你的 AI 智能体需要知道以下信息（通过环境变量或配置文件提供）：

```bash
# API 地址和密钥
IMAGE_API_BASE_URL="https://aihubmix.com/v1"    # 你的 OpenAI 兼容端点
IMAGE_API_KEY="sk-xxxxxxxx"                      # API 密钥
IMAGE_MODEL="gpt-image-2"                        # 模型名称（可选，用 GET /v1/models 查看支持的模型）
```

**验证后端是否可用：**

```bash
curl -s "$IMAGE_API_BASE_URL/v1/models"   -H "Authorization: Bearer $IMAGE_API_KEY"
```

看到返回的模型列表即表示连接成功。

> 详细后端兼容说明见 [`references/openai-images-api.md`](references/openai-images-api.md)

### 3. 给 AI 助手提示词

用自然语言告诉 AI 你要生成什么产品的什么场景彩页，只需提供：

```
帮我生成一个 [产品名] 的 [场景] 彩页。

品牌主色：[蓝色#2563EB]，深色：[#1E3A5F]，成功色：[绿色#16A34A]
标语：[一句话品牌定位]
官网：[www.example.com]

关键数据：
- 性能提升 3-8 倍
- Token 成本降低 50%
- 已有 3000+ 研发团队使用
```

**示例提示词：**

```
帮我生成一个深信服AI算力网关的"AICoding成本优化"场景彩页。

品牌主色：蓝色#2563EB，深色：#1E3A5F，成功色：绿色#16A34A
标语：让企业AI用得起、用得好
官网：www.sangfor.com.cn

数据：
- 月省Token费用40万+（3000人团队）
- 人均算力成本从20万/年降至5000元
- SWE-bench验证准确率不降
```

**如果你不确定品牌色怎么办？** 告诉 AI 品牌官网，它会自动提取配色。不提供颜色也行，AI 会用安全默认色。

## 设计原则

这个 Skill 基于 [taste-skill](https://github.com/Leonxlnx/taste-skill)（MIT）反 Slop 设计框架，针对中文 B2B 场景增强了 6 条铁律：

| # | 规则 | 禁止 | 始终 |
|---|------|------|------|
| 1 | **禁 Emoji** | 🚀💰🛡️🤖 | `▸ ◆ ▪ —` 几何标记 |
| 2 | **反居中** | 居中 Hero + 居中卡片 | 左标题 + 右 KPI |
| 3 | **禁紫蓝光** | 紫色/蓝色霓虹渐变 | 中性底色 + 单一品牌强调色 |
| 4 | **单强调色** | 3+ 种竞争强调色 | 一种主色 + 一种成功绿 |
| 5 | **禁暗色 Hero** | 深色渐变英雄区 | 白色/浅色 Hero，深色仅页脚 |
| 6 | **区域多样化** | 所有区域同一种卡片布局 | 分栏/流程图/Banner/卡片交替 |

> 详见 [`references/taste-skill-principles.md`](references/taste-skill-principles.md)

## 项目结构

```
b2b-brochure-skill/
├── README.md                              # 本文件
├── SKILL.md                              # Skill 主文件（AI 智能体读取的核心）
└── references/
    ├── taste-skill-principles.md          # 反 Slop 设计框架详解
    └── openai-images-api.md              # OpenAI 兼容 Images API 参考
```

## 常见问题

### Q: 生成的图片中文文字有乱码怎么办？

这是多模态模型生成中文的普遍问题，准确率约 90-95%。建议：
- 预览用途接受小瑕疵
- 印刷/对外发布前人工校对
- 尝试不同的图像模型（gemini 的中文通常较好）

### Q: 支持竖版/横版切换吗？

默认生成竖版（`1024x1536`，适合 A4 彩页）。如需横版，告诉 AI 改为 `1536x1024`。

### Q: 能生成多页产品手册吗？

当前版本聚焦单页彩页。多页手册可让 AI 逐页生成后拼接。

### Q: 为什么提示词里不能有 Emoji？

测试表明 Emoji 会导致模型输出更"Slop"的风格——更多暗色渐变、华丽但不专业的视觉。去掉 Emoji 后输出质量明显提升。

## License

MIT

## 参考

- [taste-skill](https://github.com/Leonxlnx/taste-skill) — 反 Slop 设计框架
- [OpenAI Images API](https://platform.openai.com/docs/guides/images) — 官方文档
