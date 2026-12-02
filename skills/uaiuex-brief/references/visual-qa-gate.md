# Visual QA Gate (Pre-Delivery Pixel Audit)

Never mark a visual deliverable done from code or node trees alone. Render/export the actual image or PDF pages, open them visually, and verify every section below.

## 1. Layout and Text Integrity

- [ ] **Zero clipping:** No headline, subheadline, stat value, table cell, or caption cuts off at frame edges or container bounds.
- [ ] **Zero overlaps:** No badge, floating tag, watermark, axis label, or icon collides with adjacent text or visuals.
- [ ] **No escaped characters:** Zero raw `\n`, markdown symbols (`**`, `##`), or broken encoding characters rendered visibly on canvas.
- [ ] **Consistent grid alignment:** Left edges, gutters, card baselines, and multi-column headers align cleanly to an invisible grid.
- [ ] **Inline highlight alignment:** Any mixed-weight or pill-highlighted headline phrase sits at exact baseline parity and optical center.

## 2. Contrast and Viewing-Distance Legibility

- [ ] **Contrast passes WCAG AA:** Body and metadata text achieve at least `4.5:1`; display headlines and focal graphics achieve at least `3.0:1`.
- [ ] **No washed-out bright text on light ground:** Bright accents (lime, cyan, amber, pastel tints) on light surfaces either carry dark ink inside an accent fill or use an accessible dark shade.
- [ ] **Squint / thumbnail test passes:** Viewed at small preview size (25% zoom or phone thumbnail), the #1 visual anchor and primary headline remain immediately readable and unambiguous.

## 3. Color and Accent Discipline

- [ ] **Palette within budget:** 1 ground + 1 surface + 1 primary ink + 1 signature accent (+ at most 1 to 2 functional data tones).
- [ ] **Zero generic AI color tropes:** No unmotivated blue-purple glow gradients, no blurred radial hero orbs, no rainbow badges everywhere.
- [ ] **Accent scarcity works:** The signature accent draws the eye to only 1 to 3 key moments per frame instead of coloring every icon, border, and link.

## 4. Rhythm, Composition, and Medium Fit

- [ ] **Intentional whitespace:** Roughly 25% to 35% of the frame reads as calm open ground, with zero crowded corners.
- [ ] **Non-repetitive multi-frame flow:** Consecutive slides or carousel cards vary structure genuinely instead of repeating one copy-pasted card layout.
- [ ] **Platform-appropriate, non-forced framing:** Device or window ornaments (MacBook/browser frame, phone bezel, terminal chrome) appear only when showing real UI serves the message, match the app's actual primary platform, read crisply at target scale, and avoid static template repetition.
- [ ] **Clean asset framing:** Embedded screenshots, photos, and plots show zero stretching, awkward edge crops, or mismatched background boxes.

## 5. Copy and Factual Honesty

- [ ] **Anti-slop prose check:** Headlines and captions sound crisp, natural, and concrete in the user's target language.
- [ ] **Zero banned punctuation or buzzwords:** No em-dashes and no hollow hype adjectives masking missing substance.
- [ ] **100% factual grounding:** Every metric, label, date, feature name, and chart number traces directly to verified project data, user input, or cited evidence.

## 6. Swap-Logo Identity Test

Ask before exporting finals:

> If the product name, event title, and logo were swapped out for an unrelated brand, would this design still show clear character, intentional hierarchy, and craft suited to its domain?

If the answer is **no**, diagnose whether direction (Phase 2) or restraint/polish (Phase 3) failed, rework the weak area, and re-run the pixel check.

## 7. Export Readiness by Medium

- **Social / Web / Showcase Banner:** Export clean 1x and 2x crisp PNGs (or lossless target format) matching requested pixel dimensions exactly, with zero unintended canvas artifacts outside the artboard.
- **Presentation Deck:** Verify every slide renders cleanly in exact 16:9 aspect ratio, assemble into ordered multi-page PDF/PPTX without page-margin borders or cropped edges, and re-inspect the assembled pages.
- **Print Graphic:** Verify high-resolution raster/vector export, intact safe zones, and readable minimum font size at physical viewing distance.
