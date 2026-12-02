# Composition Archetypes and Asset Craft

Reference guide for choosing format-appropriate structures, handling typography precisely, and preparing authentic visual assets without defaulting to template mockups.

## 1. Format-Adaptive Composition (Without Forced Mockups)

Select the composition archetype from the communication job, not from habit:

| Medium / Goal | When to Use What | Device Mockups? |
| :--- | :--- | :--- |
| **Print / Event Banner** | Strong vertical or horizontal hierarchy: concise masthead, 1 dominant visual stage (photo, artwork, map, data figure, or UI showcase), supporting proof blocks, and clear footer action/metadata. | Optional. Only if demonstrating software itself. |
| **Presentation / Pitch Deck (16:9)** | One core claim per slide. Vary visual rhythm across consecutive slides (cover title stage, data comparison split, pipeline/architecture diagram, quantitative evaluation chart + callout metrics, crisp closing takeaway). | Rare. Usually 0 to 1 slide needs UI screens; lead with data, diagrams, and thesis. |
| **Instagram Feed (4:5 or 1:1)** | Single-screen hook visible while scrolling: large readable headline, strong visual anchor (photo, quote contrast, single bold chart, or tactile graphic), clean brand signature. | Optional. Avoid tiny unreadable UI text on mobile feeds. |
| **Instagram Carousel** | Narrative arc across cards: Slide 1 hook with generous negative space; middle slides alternating typography-led insight, comparison visual, and step diagram; final slide single clear takeaway or prompt. | Optional. Consistent safe margins and running slide index help pacing. |
| **App / Product Launch Graphic** | Show real product screens or cropped high-clarity UI modules when demonstrating interface workflows, paired with concrete capability callouts grounded in real features. | Yes, when the UI itself is the proof. Keep screens readable at target scale. |
| **Academic / Data Poster & Card** | Lead with the finding or comparison chart as the hero graphic. Pair the chart with tight takeaway numbers and source attribution rather than walls of paragraphs. | Usually no. Let real plotted evidence carry visual authority. |

### Platform-Adaptive Framing (For Software and App Visuals)

When designing a visual for an existing application or tool, never pick hardware ornaments blindly. Inspect the codebase and running UI first, then adapt dynamically:

- **Inspect Primary Form Factor First:** Check `package.json`, responsive breakpoints, navigation shell (desktop sidebar/topbar vs mobile bottom tab bar), and build targets (web SaaS, Electron/macOS/Windows desktop, iOS/Android/Flutter mobile, or CLI/API/ML service).
- **Desktop-Focused App:** Use a clean MacBook/laptop ornament, minimalist desktop browser window chrome, edge-bleeding widescreen stage, or sharp cropped desktop workspace modules. Avoid shrinking a dense multi-column desktop dashboard into a tiny frame where labels turn illegible.
- **Mobile-Focused App:** Use a crisp phone frame, angled multi-screen stack, or floating cropped mobile cards that align with the canvas rhythm.
- **Cross-Platform App:** Feature the primary hero platform clearly; add a secondary companion screen (for example, laptop + phone) only when multi-device workflow is central to the message.
- **CLI, API, Library, or ML Tool:** Skip phone and laptop hardware frames completely. Lead with sharp terminal captures, architecture diagrams, or palette-matched evaluation plots.
- **Dynamic, Never Static:** Vary crop ratio, angle, partial bleed, borderless window chrome, or exploded UI callouts to serve the canvas dimensions rather than repeating one rigid mockup box.

## 2. Layout Rhythm and Whitespace Rules

- **Budget Zones Before Placing Elements:** Split the canvas into named vertical or horizontal zones (for example: Masthead Zone, Focal Stage, Proof/Context Zone, Footer Anchor) and sum heights/widths so no zone steals breathing room from another.
- **Keep Safe Margins Consistent:**
  - Social / Feed (1080px base): minimum 64px to 80px outer safe padding; keep text away from UI crop edges in 9:16 stories (top ~180px, bottom ~220px).
  - 16:9 Presentation (1920x1080 base): minimum 72px to 96px side margins and 64px top/bottom clearance.
  - Banners & Posters: reserve dedicated outer quiet margin plus print bleed where applicable; maintain large focal headline hierarchy visible from several meters.
- **Break Card-Grid Monotony:** Never give every slide or section an identical 3-column grid of equal rounded cards with small circular icons. Mix full-bleed insight slides, asymmetric 60/40 splits, clean comparison tables, and high-impact stat callouts.
- **25% to 35% Open Ground:** Treat empty canvas ground as structural framing, not wasted space that needs decorative pills or floating sparkles.

## 3. Typography Craft

- **Clear Scale Ratios:** Separate display headlines, section titles, body labels, and micro-metadata decisively (for example, 3x+ ratio between slide/banner display headline and metadata caption) so hierarchy works instantly.
- **Mixed-Weight Inline Headlines:** When combining two weights or placing one phrase inside an accent highlight block, compute total inline width carefully before placing coordinates so the combined line stays optically centered inside the canvas.
- **Prevent Text Container Overflows:**
  - Set container widths explicitly with safety buffer (at least 10% to 15% extra horizontal slack for font metric variance across renderers).
  - Prefer separate positioned text elements for multi-row lists, table columns, and stacked key-value pairs rather than relying on `\n` inside JSON/script payloads that may render literally or collapse line spacing.
- **Respect Sentence Case & Tracking:** Reserve uppercase for short structural eyebrows or tags (1 to 4 words with subtle positive tracking). Keep long titles and prose in natural sentence case or title case with comfortable line height (1.1x to 1.2x display, 1.35x to 1.5x body).

## 4. Authentic Asset Preparation

- **Real Data Charts in Brand Palette:** When presenting quantitative comparisons, time series, distributions, or model results, generate high-DPI vector/raster plots (e.g., 300 DPI PNG or clean SVG) styled with the exact canvas ground, ink, and semantic accents of the design rather than pasting mismatched default spreadsheet charts.
- **Mathematical Aspect-Ratio Fitting:**
  - Compare image natural ratio (`img_w / img_h`) against container ratio (`box_w / box_h`).
  - Pre-crop or fit cleanly around the primary focal area before embedding so important UI headers, faces, or chart axes are never clipped off.
- **Crisp Contrast Treatment for Highlights:**
  - Dark canvas ground: high-contrast warm white ink (`>= 10:1`), muted cool/warm grey secondary text (`>= 4.5:1`), vibrant accent strictly for primary callouts.
  - Light/warm editorial ground: deep obsidian ink (`>= 12:1`), muted slate secondary text (`>= 4.5:1`), vibrant accent used behind dark ink or darkened into an accessible ink tone so small labels remain sharp.
