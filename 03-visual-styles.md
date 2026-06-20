# Visual Style Library

Eight named visual identities grounded in real graphic design traditions. Use these to give a website a specific visual personality — not generic "clean" or "bold."

**How to pick:** Match mood first, content second. Ask: *"What should the visitor FEEL in the first 3 seconds?"*

---

## Quick Reference

| Style | Mood | Best for | Avoid using for |
|-------|------|----------|-----------------|
| Swiss Pulse | Clinical, precise | SaaS, data, APIs, developer tools | Wellness, food, consumer |
| Velvet Standard | Premium, timeless | Luxury, enterprise, high-ticket | Budget brands, startups |
| Deconstructed | Industrial, raw | Tech launches, security, punk | Healthcare, family services |
| Maximalist Type | Loud, kinetic | Product launches, announcements | Premium, subtle, editorial |
| Data Drift | Futuristic, immersive | AI, ML, cutting-edge tech | Local services, SMBs |
| Soft Signal | Intimate, warm | Wellness, personal brands, coaching | B2B SaaS, enterprise |
| Folk Frequency | Cultural, vivid | Consumer apps, food, community | Corporate, finance |
| Shadow Cut | Dark, cinematic | Security, dramatic reveals, film | Upbeat consumer brands |

---

## 1. Swiss Pulse — Josef Müller-Brockmann

**Mood:** Clinical, precise | **Best for:** SaaS, developer tools, APIs, metrics

**Palette:** Black `#1a1a1a`, white `#ffffff`, ONE accent — electric blue `#0066FF` or amber `#FFB300`

**Typography:** Heavy weight for headlines (700–900), regular for labels. Numbers dominate at 80–120px equivalent. ALL CAPS for category labels with wide tracking.

**Layout:**
- Grid-locked — every element snaps to an invisible 12-column grid
- Hard edges, no organic shapes
- Numbers are the hero, not photography
- Generous whitespace between sections — let the grid breathe

**Interaction:** Hard cuts, precise hover states (border color shift, not scale). No decorative transitions.

**Anti-patterns:** No gradients. No rounded hero images. No warm colors. No centered-and-floating layouts.

```
Swiss Pulse: Black/white + one electric accent. Grid-locked.
Numbers dominate at large sizes. Precise, no decoration.
```

---

## 2. Velvet Standard — Massimo Vignelli

**Mood:** Premium, timeless | **Best for:** Luxury products, enterprise, high-ticket services, investor-facing

**Palette:** Black `#0a0a0a`, white `#fafafa`, ONE rich accent — deep navy `#1a237e` or gold `#c9a84c`

**Typography:** Thin sans-serif (weight 200–300), ALL CAPS, `letter-spacing: 0.15em+`. No bold headlines — confidence through restraint, not weight.

**Layout:**
- Generous negative space — content is sparse by design
- Symmetrical, centered, architectural precision
- Single element per screen is acceptable
- Full-bleed imagery with text overlaid on dark panels

**Interaction:** Slow, deliberate hover states (150ms+). Sequential reveals with long holds. Nothing snaps — everything glides.

**Anti-patterns:** No rounded cards. No bright colors. No crowded layouts. No "above-the-fold CTA buttons."

```
Velvet Standard: Black, white, one rich accent. Thin ALL CAPS, wide tracking.
Generous negative space. Sequential reveals. Luxury takes its time.
```

---

## 3. Deconstructed — Neville Brody

**Mood:** Industrial, raw | **Best for:** Tech news, developer launches, security products, disruptive brands

**Palette:** Dark grey `#1a1a1a`, rust orange `#D4501E`, raw white `#f0f0f0`

**Typography:** Bold industrial weight, type at angles, letters escaping the frame. Mix of size extremes (very large / very small on same screen).

**Layout:**
- Elements at angles, overlapping edges, breaking grid
- Gritty textures: scan-line effects, noise overlays
- Structural lines and rules as design elements
- Asymmetric, intentionally uncomfortable

**Interaction:** Text SLAMS and snaps into place. Scramble effects on hover. Aggressive transitions.

**Anti-patterns:** No smooth curves. No pastel. No centered symmetry. No "friendly" imagery.

```
Deconstructed: Dark grey + rust orange. Type at angles, escaping frames.
Text slams into place. Industrial and raw — nothing should feel polished.
```

---

## 4. Maximalist Type — Paula Scher

**Mood:** Loud, kinetic | **Best for:** Product launches, milestone announcements, hype-energy brands

**Palette:** Bold saturated — red `#E63946`, yellow `#FFD60A`, black `#0a0a0a`, white `#ffffff`. Maximum contrast.

**Typography:** Text IS the visual. Overlapping type layers at different scales and angles. 2–3 type sizes on the same screen at extreme contrast (e.g., 8px label next to 200px number).

**Layout:**
- Text fills 50–80% of the frame
- Layered type OVER imagery, not beneath it
- Dense — every pixel has something in it
- No whitespace for its own sake

**Interaction:** Everything is kinetic: slamming, sliding, scaling. Rapid-fire transitions.

**Anti-patterns:** No negative space. No subtle anything. No thin weights. No single-element layouts.

```
Maximalist Type: Red, yellow, black, white. Text IS the visual.
Overlapping layers, filling the frame. Kinetic throughout.
```

---

## 5. Data Drift — Refik Anadol

**Mood:** Futuristic, immersive | **Best for:** AI products, ML platforms, data companies, speculative tech

**Palette:** Deep black `#0a0a0a`, electric purple `#7c3aed`, cyan `#06b6d4`. Optional: iridescent gradients.

**Typography:** Thin futuristic sans-serif — floating, weightless, minimal text. Let the visual breathe.

**Layout:**
- Fluid, morphing compositions
- Extreme scale shifts (micro → macro) within a screen
- Particles, grids, and data visualization as primary decoration
- Background animation or subtle gradient movement

**Interaction:** Smooth, continuous, organic. Nothing hard. Hover states that ripple outward.

**Anti-patterns:** No warm colors. No illustrations. No human photography. No static solid backgrounds.

```
Data Drift: Deep black + electric purple + cyan. Thin type, minimal text.
Particles and data as decoration. Fluid, immersive, otherworldly.
```

---

## 6. Soft Signal — Stefan Sagmeister

**Mood:** Intimate, warm | **Best for:** Wellness, personal brands, coaches, lifestyle products, human-centered apps

**Palette:** Warm amber `#F5A623`, cream `#FFF8EC`, dusty rose `#C4A3A3`, sage green `#8FAF8C`

**Typography:** Handwritten-style or humanist serif fonts. Personal, lowercase where appropriate. Delicate line weights.

**Layout:**
- Single element fills the frame — intimate framing
- Nothing feels corporate or grid-locked
- Close-crop photography with warm tones
- Organic shapes: blobs, circles, curved dividers

**Interaction:** Slow drifts and floats. Soft hover states (shadow + slight lift). Everything breathes.

**Anti-patterns:** No dark backgrounds. No aggressive CTAs. No technical language. No grid rigidity.

```
Soft Signal: Warm amber, cream, dusty rose, sage green. Humanist or handwritten type.
Intimate framing, organic shapes. Everything breathes.
```

---

## 7. Folk Frequency — Eduardo Terrazas

**Mood:** Cultural, vivid | **Best for:** Consumer apps, food platforms, community products, festive launches

**Palette:** Hot pink `#FF1493`, cobalt blue `#0047AB`, sun yellow `#FFE000`, emerald `#009B77`

**Typography:** Bold warm rounded type. Pattern and repetition — folk art rhythm and density.

**Layout:**
- Layered compositions with rich visual texture
- Pattern fills, repeating motifs, border decorations
- Every frame feels handcrafted, not digitally sterile
- Dense but joyful — never oppressive

**Interaction:** Elements bounce, pop, and spin into place. Overshoots feel intentional. Color is active (background color shifts on section scroll).

**Anti-patterns:** No corporate grey. No restrained whitespace. No neutral palette.

```
Folk Frequency: Hot pink, cobalt, yellow, emerald. Bold rounded type.
Pattern and repetition. Layered, dense, handcrafted. Joyful energy.
```

---

## 8. Shadow Cut — Hans Hillmann

**Mood:** Dark, cinematic | **Best for:** Security products, dramatic brand stories, film/media companies, intense launches

**Palette:** Near-monochrome — deep blacks `#0a0a0a`, cold greys `#3a3a3a`, stark white + blood red `#C1121F` or toxic green `#39FF14`

**Typography:** Sharp angular type — film noir title cards. Heavy contrast, no softness. Extended or condensed to feel editorial.

**Layout:**
- Elements emerge from darkness — reveal is the narrative
- Heavy shadow treatment on all panels
- Asymmetric composition, dramatic use of negative space
- Hero image: high contrast black & white photography or none

**Interaction:** Slow creeping push-ins. Dramatic scale reveals. Pause before the hit. Exits with `ease-in`.

**Anti-patterns:** No warm colors. No friendly rounded elements. No illustrations. No cheerful copy.

```
Shadow Cut: Deep blacks + cold greys + one sharp accent. Elements emerge from darkness.
Slow push-ins, dramatic reveals. The anticipation IS the design.
```

---

## Mood → Style Lookup

| If the client feels... | Use |
|------------------------|-----|
| Data-driven, analytical, technical | Swiss Pulse |
| Premium, enterprise, luxury | Velvet Standard |
| Raw, punk, aggressive, rebellious | Deconstructed |
| Hype, loud, high-energy launch | Maximalist Type |
| AI, ML, speculative, futuristic | Data Drift |
| Human, warm, personal, wellness | Soft Signal |
| Cultural, fun, consumer, festive | Folk Frequency |
| Dark, dramatic, intense, cinematic | Shadow Cut |

---

## Creating a Custom Style

When a brief doesn't fit any of the 8:

1. **Name it** after a designer, art movement, or cultural reference
2. **Palette:** 2–3 colors max. Declare explicit hex values
3. **Typography:** One family (or two if paired), two weights. State the role of each
4. **Layout rules:** Grid or organic? Dense or sparse? Centered or edge-anchored?
5. **Interaction:** How fast? Snappy or fluid? Overshoot or precision?
6. **Avoids:** 2–3 explicit anti-patterns for this style

The pattern: **named style → palette → typography → layout → interaction → avoids.**
