---
name: b2b-brochure
description: "Generate Chinese B2B product brochures (彩页) with anti-slop design. Brand-agnostic and backend-agnostic — any theme, any OpenAI-compatible image endpoint."
version: 1.2.0
---

# B2B Product Brochure Generation

Generate professional Chinese B2B product brochures (产品彩页/单页). Brand-agnostic and backend-agnostic: abstract company identity into a pluggable "Theme", connect to any OpenAI-compatible image generation endpoint, then construct anti-slop-infused prompts.

## Why This Skill Exists

AI image models default to a "slop aesthetic": dark gradient heroes, neon purple/blue glow, emoji-heavy iconography, centered card grids. Chinese B2B audiences expect clean, corporate, information-dense print materials. This skill encodes real-world pitfalls from dozens of generations — model name quirks, Chinese text rendering limits, prompt length ceilings, API parameter gotchas. One-shot quality relies on accumulated trial-and-error, now packaged for reuse.

Built on the [taste-skill](https://github.com/Leonxlnx/taste-skill) framework (MIT) for anti-slop design.

## Architecture

```
User says: "给XX产品做一个YY场景的彩页，数据是ZZ"
                │
                ▼
┌──────────────────────────────────────┐
│  1. THEME (brand identity)           │
│     - From user input OR             │
│     - From brand website extraction  │
│     - Fallback: sensible defaults    │
├──────────────────────────────────────┤
│  2. CONTENT (scenario + data)        │
│     - User provides in natural lang  │
│     - Agent maps to brochure sections│
├──────────────────────────────────────┤
│  3. PROMPT ENGINE (anti-slop)        │
│     - Inject theme into template     │
│     - Apply 6 anti-slop rules        │
│     - Under 4000 chars               │
├──────────────────────────────────────┤
│  4. GENERATION + QA                  │
│     - Any OpenAI-compatible images API│
│     - vision_analyze quality check   │
└──────────────────────────────────────┘
```

---

## Theme System

### Theme Structure

A Theme captures a company's visual identity. The agent constructs it from user input, then uses it to fill prompt placeholders.

```
Theme {
  company: str           # Company name
  product: str           # Product name
  tagline: str           # One-line positioning
  colors: {
    dark: str            # header/footer bg, main title. Used SPARINGLY.
    primary: str         # accent: left-border decorations, links, icon fills
    success: str         # KPI numbers, cost/efficiency/ROI highlights
    warning: str         # security/compliance (optional)
    bg_light: str        # section alternation background (default: #F5F7FA)
    card_bg: str         # card backgrounds (default: #FFFFFF)
    border: str          # card borders, dividers (default: #E4E7ED)
  }
  website: str           # optional, for footer URL
}
```

### Theme Color Semantics

| Role | Where it appears | Narrative function |
|------|------------------|--------------------|
| **dark** | Footer bar, h1 title, provider boxes | Trust anchor, brand skeleton |
| **primary** | 4px left-borders, subtitle, tags, icons | Technology, innovation, action |
| **success** | KPI numbers, cost drops, efficiency | Growth, savings, positive metrics |
| **warning** | Security guardrails, compliance | Caution, protection, governance |

### How to Get the Theme

**Method 1: User provides it explicitly.**
```
User: "主色蓝#2563EB，深色#1E3A5F，绿色#16A34A"
-> agent fills Theme directly
```

**Method 2: User references a known brand.**
```
User: "用上次XX公司那个风格"
-> agent loads the saved theme file
```

**Method 3: Agent extracts from brand website.**
```
User: "做个XX公司的彩页"
-> agent visits the official site, extracts CSS variables via browser console
-> maps extracted colors to Theme.color semantics
```

**Method 4: User provides nothing — agent uses safe defaults.**
```
dark: #1a1a2e, primary: #2563eb, success: #16a34a, warning: #e6a23c
```

### Theme Validation Checklist

Before generating, verify:
- [ ] All 4 key colors (dark, primary, success, warning) are distinct
- [ ] No two colors are <30 hue degrees apart
- [ ] Success color is green-ish (for ROI intuition)
- [ ] Primary is NOT purple/neon (LILA BAN)

---

## Anti-Slop Design Rules

From [taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT). Apply to EVERY prompt.

| # | Rule | Never | Always |
|---|------|-------|--------|
| 1 | **NO EMOJI** | 🔍💰🛡️🏢🤖 in prompts or content | Geometric markers: ▸ ◆ ▪ — |
| 2 | **Anti-center bias** | Centered hero, centered sections | Asymmetric: left-title + right-KPI |
| 3 | **LILA BAN** | Purple/blue glow, neon gradients | Neutral base + single brand accent |
| 4 | **Single accent** | 3+ competing accent colors | ONE primary + ONE success color |
| 5 | **No dark hero** | Dark navy gradient hero | White/light hero, dark reserved for footer |
| 6 | **Section variety** | All sections same card layout | Mix: split-screen, flowchart, banner, cards |

---

## Workflow

### Step 0: Assemble Theme + Content

1. Extract or ask for the Theme
2. Extract content from user's message:
   - Scenario title
   - Key data points with numbers
   - Section topics if specified
3. Design brochure sections:
   - Hero: scenario title + product name + tagline + 3 KPI highlights
   - Up to 3 content sections matching the narrative
   - Footer: company + product + URL

### Step 1: Call the Image API

This skill uses any OpenAI-compatible `/v1/images/generations` endpoint. Pick whatever backend you have available — no vendor lock-in.

**Two calling paths:**

1. **`image_generate` tool available** → use it directly (`prompt`, `size="1024x1536"`, `n=1`).
2. **Tool absent** → use `execute_code` + `requests` to POST directly to any OpenAI-compatible endpoint.

**OpenAI-compatible API format:**

```python
# Standard OpenAI-compatible Images API
requests.post(
    f"{base_url}/v1/images/generations",
    headers={"Authorization": f"Bearer {api_key}"},
    json={
        "model": "{model_name}",
        "prompt": "{prompt}",
        "n": 1,
        "size": "1024x1536"  # portrait for brochures
    },
    timeout=300
)
# Response: data[0].b64_json or data[0].url
```

**Backend quirks to watch for** (vary by provider — test before assuming):
- Some backends reject `response_format: "b64_json"` — omit it; b64_json often returns by default.
- Model name suffixes like `-medium` or `-preview` may or may not be required — check with `GET /v1/models` first.
- Prompt length limits vary (some disconnect above ~4000 chars) — keep prompts concise.

### Step 2: Build the Prompt

Replace `{placeholders}` with Theme and Content values.

**Template:**

```
Style: Clean modern Chinese enterprise product brochure. White/light background. Single accent: {colors.primary}. Brand dark {colors.dark} used only in footer and headings. KPI numbers in {colors.success}. NO emojis, NO purple/blue glow gradients, NO dark hero section. Minimalist professional B2B aesthetic. Sans-serif Chinese typography. Generous spacing. Portrait orientation.

Layout TOP to BOTTOM with section VARIETY (no two sections same layout):

SECTION 1 - HERO (asymmetric split, white background):
Left (60%): Large bold title "{scenario_title}" in {colors.dark}. Subtitle "{product}" in medium gray. Tagline "{tagline}".
Right (40%): Vertical divider. Three KPI numbers in {colors.success} stacked: "{kpi_1_value}" (label: {kpi_1_label}), "{kpi_2_value}" (label: {kpi_2_label}), "{kpi_3_value}" (label: {kpi_3_label})

SECTION 2 - {section_2_title} (left-anchored on {colors.bg_light} background):
Title with {colors.primary} 4px left border. Left text block with subtitle + bullet specs. Right side: abstract illustration or diagram. Include numeric formula if applicable in bordered white box with {colors.success} result.

SECTION 3 - {section_3_title} (right-anchored variation, white background):
Title with {colors.primary} 4px left border. Left side: chart or data visualization. Right text block with subtitle + mechanism description + highlighted result in large {colors.success}.

SECTION 4 - FOOTER:
Full-width {colors.dark} bar across bottom. Left: "{company} {product}" in white. Right: "{tagline} | {website}" in light gray. Clean, minimal.
```

**Rules:**
- Total prompt MUST be under 4000 characters. Trim aggressively.
- Use pipe-delimited lists: `item1 | item2 | item3`
- No emojis anywhere.
- Numbers in KPI must use Chinese units: 万, 亿, 元/人/年.
- Every section title gets a {colors.primary} left-border decoration.

### Step 3: Generate

Send the filled prompt to the image backend discovered in Step 1.

### Step 4: Quality Check

Use `vision_analyze` with the generated image:

```
Check:
1) Chinese text accuracy — any garbled or wrong characters?
2) Contrast — is all text readable? Especially {colors.success} on white?
3) Data accuracy — are all numbers correct?
4) Layout — is the reading flow clear? Are sections distinct?
5) Professional quality — does this look like a real B2B brochure?
```

**Common failure patterns:**
- Green KPI text on white: contrast can be low if success color is too bright.
- Chinese characters: minor errors acceptable for draft; reject for final output.
- "PPT aesthetic": too slide-like, not print-brochure enough.

---

## Adding Brand Themes

To save a brand theme for reuse:

1. Create a theme file with the Theme structure
2. Include verified brand colors (extracted from official site, not guessed)
3. Save where the agent can reference it in future sessions

---

## Pitfalls (backend-agnostic)

1. **Model names vary by provider** — always verify with `GET /v1/models` before generating.
2. **response_format may not be supported** — omit it; check if b64_json returns by default.
3. **Prompt length ceilings** — some models disconnect above ~4000 chars. Simplify ruthlessly.
4. **Chinese text ~90-95% accurate** across image models. For print-critical output, verify each character.
5. **Dark hero = AI default** — always explicitly request light/white hero.
6. **Emojis degrade quality** — strip ALL emojis from prompts.
7. **Centered everything = generic** — force asymmetric layouts in prompt.
8. **Colors must have semantic roles** — no "nice blue" without a narrative purpose.

---

## References

- `references/taste-skill-principles.md` — Full anti-slop framework
- `references/openai-images-api.md` — OpenAI-compatible Images API reference with common quirks
