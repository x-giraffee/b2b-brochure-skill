# Taste-Skill Anti-Slop Framework

Condensed from [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT), adapted for Chinese B2B enterprise brochures.

## Core Directive

> "Awwwards-level design engineering. Aggressively break default LLM behaviors."

Chinese B2B brochures are especially susceptible to AI slop because models default to:
- Dark hero sections with neon blue/purple glow (the "AI aesthetic")
- Centered layouts with symmetrical card grids
- Emoji-heavy iconography
- Generic "dashboard card" aesthetic
- Weak typography, cramped spacing

## The Six Anti-Slop Rules

### Rule 1: NO EMOJIS (CRITICAL)

Emojis in prompts produce sloppier AI output. Strip ALL emojis.
- No: `🔍 Token治理 · 💰 成本治理 · 🛡️ 安全治理`
- Yes: `Token治理 · 成本治理 · 安全治理`
- Use geometric markers: `▸`, `◆`, `▪`, `—`

### Rule 2: Anti-Center Bias

Models default to centered hero + centered sections. Force asymmetry:
- Hero: left-aligned title, right-side KPI metrics
- Sections: alternate left-heavy / right-heavy / split-screen
- Never: all cards centered in a row

### Rule 3: LILA BAN

"The AI Purple/Blue aesthetic is strictly BANNED."
- Use absolute neutral bases (white, #F5F7FA, #FAFBFC) 
- SINGLE accent color from the brand
- Dark colors ONLY where brand demands it (header/footer bars)

### Rule 4: Single Accent Color

Max 1 accent color. Saturation <80%. The accent should be the BRAND color, not a "cool AI color."
- One primary accent + one success/green for KPIs only
- Never: blue + green + gold + purple all competing

### Rule 5: Section Variety

Every section should feel like a distinct chapter:
- Hero → Asymmetric split
- Architecture → Clean flowchart, light bg
- Features → Cards with DIFFERENT widths/heights
- Case study → Full-width banner
- Footer → Brand bar

### Rule 6: Spacing Generosity

B2B brochures need breathing room:
- Generous vertical whitespace between sections
- Cards should not crowd each other
- Text in cards: short labels, not paragraphs
- Chinese text needs MORE leading than English

## Design Baselines

| Parameter | Value | Meaning |
|-----------|-------|---------|
| DESIGN_VARIANCE | 6 | Moderate variation (B2B can't be too artsy) |
| VISUAL_DENSITY | 4 | Airy, not packed (Chinese text needs space) |
| ART_DIRECTION | 7 | Premium but not avant-garde |
| IMPLEMENTATION_CLARITY | 9 | Must be clearly readable as a brochure |
