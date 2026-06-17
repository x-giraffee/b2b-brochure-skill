# B2B Brochure Skill — AI Product Brochure Generator

> Let your AI agent generate professional Chinese B2B product brochures. Brand-agnostic. Backend-agnostic. Connect any OpenAI-compatible image API.

## What is this?

**b2b-brochure** is a skill file for AI agents (Hermes Agent, Claude, ChatGPT, etc.) that enables them to:

- Auto-generate professional Chinese B2B product brochures from your product data and scenario descriptions
- Avoid the "Slop aesthetic" that plagues AI image models — dark gradient heroes, neon purple/blue glow, emoji overload
- Follow clean, corporate, information-dense print design principles preferred by Chinese B2B audiences
- Work with **any** backend that implements the OpenAI Images API (`POST /v1/images/generations`) — no vendor lock-in

## Quick Start

### 1. Load the Skill into Your AI Agent

**Hermes Agent:** Place `SKILL.md` in `~/.hermes/skills/creative/b2b-brochure/` with `references/` alongside.

**Claude Code / Cursor:** Add to your project's `.skills/` directory or include as context.

**Other AI tools:** Import `SKILL.md` and the `references/` directory as system prompts or knowledge base.

### 2. Configure Your Image Backend

b2b-brochure is backend-agnostic. You need any endpoint implementing the OpenAI-compatible Images API.

**Recommended providers (pick one):**

| Provider | Notes |
|----------|-------|
| **AIHubMix** (aihubmix.com) | Aggregator: gpt-image-2, gemini image models via OpenAI-compatible API |
| **OpenAI** (api.openai.com) | Native DALL·E 3 support |
| **SiliconFlow** (siliconflow.cn) | China-based, OpenAI-compatible |
| **Any OpenAI-compatible proxy** | Any endpoint at `POST /v1/images/generations` |

**Configuration:**

```bash
export IMAGE_API_BASE_URL="https://aihubmix.com/v1"
export IMAGE_API_KEY="sk-xxxxxxxx"
export IMAGE_MODEL="gpt-image-2"  # optional, check with GET /v1/models
```

### 3. Craft Your Prompt

Tell your AI agent what to generate in natural language:

```
Generate a B2B product brochure for [Product] in the [Scenario] context.

Brand primary: [blue #2563EB], dark: [#1E3A5F], success: [green #16A34A]
Tagline: [one-line positioning]
Website: [www.example.com]

Key data points:
- Performance improvement: 3-8x
- Token cost reduction: 50%
- 3000+ R&D team users
```

**Example:**

```
Generate a B2B brochure for Sangfor AI Compute Gateway in the "AICoding Cost Optimization" scenario.

Brand primary: blue #2563EB, dark: #1E3A5F, success: green #16A34A
Tagline: Enterprise AI that's affordable and reliable
Website: www.sangfor.com.cn

Data:
- Monthly Token cost savings: 400K+ RMB (3000-person team)
- Per-developer compute cost: from 200K/year to 5K/year
- SWE-bench verified: no accuracy loss
```

**Don't know your brand colors?** Tell the AI your website URL — it'll extract them. No colors at all? Sensible defaults will be used.

## Design Principles

Built on the [taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT) anti-slop framework, with 6 iron rules for Chinese B2B:

| # | Rule | Never | Always |
|---|------|-------|--------|
| 1 | **No Emoji** | 🚀💰🛡️🤖 | `▸ ◆ ▪ —` geometric markers |
| 2 | **Anti-Center** | Centered hero + card grids | Left title + right KPI split |
| 3 | **LILA Ban** | Purple/blue neon glow | Neutral base + single brand accent |
| 4 | **Single Accent** | 3+ competing colors | ONE primary + ONE success green |
| 5 | **Light Hero** | Dark gradient hero | White hero, dark only in footer |
| 6 | **Section Variety** | Same card layout everywhere | Mix split-screen, flow, banner, cards |

> See [`references/taste-skill-principles.md`](references/taste-skill-principles.md) for the full framework.

## Project Structure

```
b2b-brochure-skill/
├── README.md                         # English README (this file)
├── README.zh.md                      # Chinese README (中文说明)
├── SKILL.md                         # Core skill file (what the AI agent reads)
└── references/
    ├── taste-skill-principles.md     # Anti-slop design framework
    └── openai-images-api.md          # OpenAI-compatible Images API reference
```

## FAQ

### Q: Chinese text comes out garbled?

This is a universal challenge with image models generating CJK text — accuracy is ~90-95%. Suggestions:
- Accept minor errors for draft/preview use
- Proofread manually before print/publishing
- Try different image models (Gemini models tend to handle Chinese better)

### Q: Can I generate landscape/portrait?

Default is portrait (`1024x1536`, suits A4 brochures). For landscape, tell the AI to use `1536x1024`.

### Q: Multi-page brochures?

Current version focuses on single-page product sheets. For multi-page, generate page by page and combine.

### Q: Why ban emojis in prompts?

Testing shows emojis trigger the model's "slop" aesthetic — more dark gradients, flashy but unprofessional visuals. Stripping emojis consistently improves output quality.

## License

MIT

## References

- [taste-skill](https://github.com/Leonxlnx/taste-skill) — Anti-slop design framework
- [OpenAI Images API](https://platform.openai.com/docs/guides/images) — Official docs
