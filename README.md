# uaiuex-brief

A methodology-first visual design craft skill for AI coding and design agents. Instead of forcing fixed templates, hardcoded sizes, or obligatory phone and laptop mockups, `uaiuex-brief` encodes the design reasoning, brief grounding, typography discipline, and pixel-level QA workflow used to craft banners, presentation decks, posters, social graphics, and product showcases without AI slop.

## What It Enforces

1. **Mandatory Anti-Slop Filtering (Phase 0):** Requires loading the `antislop` suite (`antislop`, `antislop-ui`, `antislop-copywriting`, `antislop-human`, plus `antislop-layoutmobile` when responsive) before generating layouts or copy, with standalone fallback guardrails.
2. **Context-Adaptive Grounding (Phase 1):**
   - For existing apps or brands, extracts real palette tokens, typography, logos, screenshots, and verified metrics straight from the project.
   - For standalone assets (Instagram posts, carousels, posters, event graphics, topic decks), asks the user for missing color palette, mood, format dimensions, and factual content before building.
3. **Format-Driven Architecture (Phase 2):** Picks composition, grid rhythm, and visual focal devices from the medium and message rather than repeating template card grids or forcing device mockups.
4. **Authentic Assets & Clean Typography (Phase 3):** Pairs real screenshots or data charts in the brand palette with explicit zone budgeting, aspect-ratio cover fitting, and crisp human copy.
5. **Visual QA Loop (Phase 4):** Requires rendering actual pixels, inspecting every frame for clipping, contrast, spacing, and narrative honesty, and iterating until defects reach zero.

## Recommended Companion

Install the `antislop` skill suite alongside `uaiuex-brief` so Phase 0 loads the full filter and delivery gate rules automatically:

```bash
npx skills add miqdadbadjuber/anti-slop
```

## Repository Structure

```text
uaiuex-brief/
├── README.md
└── skills/
    └── uaiuex-brief/
        ├── SKILL.md
        └── references/
            ├── composition-and-assets.md
            └── visual-qa-gate.md
```

## Installation

### Via Skills CLI

```bash
npx skills add cattlevya/uaiuex-brief
```

### Manual Installation (Antigravity / Local Agents)

Copy `skills/uaiuex-brief` into your global or workspace skills folder:

- **Antigravity global skills (Windows):** `%USERPROFILE%\.gemini\config\skills\uaiuex-brief\`
- **Antigravity global skills (macOS/Linux):** `~/.gemini/config/skills/uaiuex-brief/`
- **Workspace skills:** `<repo>/.agents/skills/uaiuex-brief/`

## Example Prompts

- **App Showcase Banner:** "Use the uaiuex-brief skill to design a vertical showcase banner for this repository's web app, pulling its palette and real metrics directly from the codebase."
- **Topic Presentation Deck:** "Use uaiuex-brief to create an 8-slide 16:9 PDF deck explaining our LSTM model evaluation results, with varied slide layouts and palette-matched charts."
- **Instagram Carousel / Poster:** "Use uaiuex-brief to design a 4:5 Instagram carousel announcing our community workshop. Ask me first if any color palette, mood, or event details are missing."
