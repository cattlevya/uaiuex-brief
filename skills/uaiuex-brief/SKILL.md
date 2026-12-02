---
name: uaiuex-brief
description: >-
  Guides visual design craft across banners, posters, flyers, pitch and presentation decks (PPT/PDF), Instagram posts and carousels, thumbnails, social cards, and product showcases using any canvas tool (FigCraft, Figma, HTML/CSS, SVG, PPTX, Matplotlib, ReportLab). Use this skill whenever the user asks to design, lay out, or generate any visual graphic, marketing asset, social media visual, banner, or slide deck so the output is grounded in real brand or product context, free of AI slop, and visually verified pixel by pixel.
---

# uaiuex-brief

A methodology-first skill for crafting visual assets that read as deliberate human design work rather than machine-generated templates.

## Core Philosophy

- **Process over fixed templates.** Never lock onto a single wireframe, dimension, or decorative trick. Derive structure, scale, and visual devices directly from the subject, audience, and medium.
- **No forced or static device mockups.** Do not insert phone frames, laptop mockups, or tilted UI cards unless showing an actual screen genuinely helps the viewer understand the product. Posters, Instagram posts, data cards, editorial graphics, and topic slide decks often work far better with typography, photography, diagrams, or real charts. Even when displaying an app, adapt the hardware or window framing dynamically to the app's real form factor and canvas rather than defaulting to one static mockup style.
- **Avoid both extremes.** Stripping away visual noise is only half the work. A flat, lifeless white box fails just as badly as a neon gradient glow. Pair strict restraint with a clear focal point, intentional rhythm, and recognizable character.

---

## Phase 0: Mandatory Anti-Slop Gate

Before sketching concepts, choosing colors, or drafting headlines, load and apply the `antislop` skill suite if installed:

1. `antislop` (Core filter: Purpose Test, Liveliness bar, Craftsmanship Standard C-1 through C-5, Delivery Gate)
2. `antislop-ui` (Color restraint, anti-template layout rhythm, purpose-tested decoration)
3. `antislop-copywriting` (Direct human prose, zero fabricated claims or numbers, no inflated marketing tropes)
4. `antislop-human` (WCAG contrast compliance, readable scale, visual accessibility)
5. `antislop-layoutmobile` (Add whenever designing mobile-first visuals, vertical feeds, or responsive layouts)

### Standalone Guardrails (Always Enforce)

Even if the `antislop` plugin is unavailable in the active environment, enforce these hard gates throughout the workflow:

- **Purpose Test:** Every gradient, shadow, blur, border, icon, or badge must serve a concrete hierarchy, identity, or legibility function. Remove purely ornamental filler.
- **No AI Default Visuals:** Never fall back to blue-to-purple or cyan-to-pink glow gradients, radial hero orbs, glassmorphic frosted cards everywhere, or stock blueprint grid backgrounds without explicit domain purpose.
- **Zero Fabricated Evidence:** Never invent metrics, percentages, user counts, testimonials, partner logo bars, or feature claims not verified in the source material or supplied by the user.
- **Clean Typography & Prose:** Never use em-dashes in display or body copy, avoid ALL-CAPS shouting in long text, and replace vague hype words with concrete facts about what the subject does.

---

## Phase 1: Context-Adaptive Brief and Grounding

Determine whether the asset belongs to an existing product/brand or is a standalone visual piece.

### Path A: Existing App, Product, Brand, or Project

Inspect actual project artifacts before proposing a single visual element:

1. **Design Tokens & Theme:** Read stylesheet tokens (`globals.css`, `tailwind.config.*`, theme files, `DESIGN.md`, or existing brand files) to extract exact canvas grounds, ink tones, surface colors, radii, and font families.
2. **Platform & Form Factor Detection:** Check whether the app is desktop-focused (web dashboard, SaaS, Electron, macOS/Windows), mobile-first (iOS, Android, Flutter, mobile PWA), cross-platform, or non-UI (CLI, API, library, ML pipeline) by inspecting `package.json`, layout breakpoints, navigation shells (sidebar vs bottom tab bar), or native build targets before deciding on visual props or framing.
3. **Real Product Evidence:** Capture or inspect real screenshots, vector logos, architecture, and verified metrics from code, docs, or running builds.
4. **Domain Personality:** Note the functional tone (for example, field operations console, developer tool, editorial publication, academic report) so the visual matches how the real product behaves.

### Path B: Standalone Visual (Instagram Post, Carousel, Poster, Flyer, Topic Deck)

When no existing app or brand repository defines the visual system, audit the prompt for missing essentials before generating anything:

1. **Format & Target Dimensions:** Exact medium and aspect ratio (for example, 4:5 Instagram feed, 9:16 story, 16:9 slide deck, A3/X-banner print).
2. **Audience, Goal & Viewing Distance:** Who reads it, what single action or takeaway matters most, and whether it is viewed on a phone screen, projector, or standing banner.
3. **Color Palette & Visual Mood:** Base ground preference (warm paper, crisp dark slate, high-contrast editorial), brand/event colors, and tone (calm, urgent, playful, formal, technical).
4. **Verified Content & Assets:** Exact headlines, dates, speaker/event names, data points, photos, or logos to include.

If palette, mood, format dimensions, or essential facts are missing, ask the user concisely (3 to 5 tight bullet questions or interactive choices) before designing. Never guess a generic AI palette or invent placeholder facts silently.

### Reference Synthesis Rule

When the user supplies reference images for inspiration:

- Extract only underlying craft signals: pacing, typographic scale contrast, depth layering, focal framing, or color discipline.
- Never copy the wireframe box-for-box. Synthesize an original composition tuned to the user's real content and medium.

---

## Phase 2: Visual Direction, Color Restraint, and Architecture

State your design direction explicitly before creating nodes or markup:

- **Design Dials:** Define the visual mood, layout rhythm (asymmetric editorial, modular data grid, focal stage, narrative deck), primary/display type voice, and one domain-authentic visual motif.
- **Palette Budget:** Limit active colors to **1 canvas ground + 1 surface + 1 primary ink + 1 signature accent** (plus up to 1 or 2 high-contrast semantic tones strictly for data comparison or status states).
- **Accent Discipline:** Reserve the signature accent for focal moments only: a highlighted headline phrase, a winning metric, an active marker, or one primary action. When the accent appears everywhere, hierarchy disappears.
- **WCAG Contrast Pre-Check:** Verify ink-to-background contrast mathematically before layout (`>= 4.5:1` for body and captions; `>= 3.0:1` for large display headlines and key graphical markers). Never place bright lime, yellow, or pastel text directly on a light ground; either place dark ink inside an accent highlight block or darken the semantic tone until contrast passes.
- **Content-Driven Composition:** Choose structure to serve the message, never to fill a generic checklist. Keep 25% to 35% intentional whitespace so key elements can breathe. Across multi-slide decks or carousels, vary compositions slide by slide to match each slide's role. When framing software UI, match the prop or ornament dynamically to the primary platform (for instance, a MacBook silhouette, minimalist desktop browser chrome, or cropped edge-bleed workspace for desktop apps; a phone frame or floating mobile card for mobile apps; or clean terminal/data visuals for CLI and backend tools) instead of forcing a single static template.

See [composition-and-assets.md](./references/composition-and-assets.md) for format-specific patterns, typography math, and asset preparation rules.

---

## Phase 3: Authentic Asset Preparation and Execution

1. **Real Visuals Over Clipart:** Use genuine product screenshots, real high-DPI charts generated directly from source data in the canvas palette, crisp vector icons/logos, or clean geometric primitives. Avoid generic AI-illustrated filler people or floating 3D blobs.
2. **Zone Budgeting & Grid Math:** Partition the canvas into explicit safe zones, outer margins, and gutters before placing any node. Confirm headline height, image stage, and metadata footer fit inside the frame budget with zero overflow.
3. **Exact Aspect-Ratio Fitting:** When placing images or screenshots inside containers, compute the container aspect ratio first and crop/fit (`cover` behavior) programmatically so subjects remain centered without stretching or clipped edges.
4. **Clean Text Node Geometry:** When driving vector/canvas tools (FigCraft, Figma, SVG, HTML, PPTX), avoid embedding fragile newline escape sequences inside monolithic single text nodes. Use separate, coordinate-aligned text elements per row, table cell, or line block, and check bounding-box width against font metrics.
5. **Anti-Slop Copy Pass:** Edit every headline, subheadline, badge, chart label, and CTA to match the user's chosen language naturally. Keep lines concise for viewing distance, preserve sentence case where readability benefits, cut redundant filler, and eliminate em-dashes and unverified claims.

---

## Phase 4: Mandatory Visual Inspection and Micro-Audit Loop

Never treat an initial render or script run as finished.

1. **Render Real Pixels:** Export previews or take high-resolution screenshots of every banner, poster, slide, or carousel card.
2. **Inspect Every Output Directly:** Visually inspect the rendered images frame by frame before delivering anything to the user.
3. **Run the Visual QA Gate:** Check every item in [visual-qa-gate.md](./references/visual-qa-gate.md), paying special attention to:
   - Text clipping, overlapping labels, horizontal overflow, or leaked escape characters.
   - Mixed-weight inline headline centering and optical balance inside containers.
   - Thumbnail-scale clarity (squint test: is the #1 focal message unmistakable in 2 seconds?).
   - Strict contrast compliance, palette restraint, and absence of repetitive template cards.
   - Swap-Logo Identity Test: if the brand name or logo were replaced, would the layout still feel specific and authored rather than generic?
4. **Fix and Re-Inspect:** Resolve every spotted defect, re-render, and re-inspect updated frames until zero layout, legibility, or copy faults remain.
5. **Clean Final Export:** Export in production dimensions suited to the medium (for example, 1x and 2x crisp PNG for social/web/banner review, print-ready high-DPI output, or multi-page PDF/PPTX for decks).
