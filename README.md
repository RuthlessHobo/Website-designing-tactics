# Website Designing Tactics

Portable design system and instruction set for **Rhyne Murray (RuthlessHobo)** — operator of Rade Systems.

Load this repo into any Claude Project (or paste the relevant files at the start of a session) to give Claude the full context it needs to design and build intuitive, conversion-focused, visually distinct websites without hand-holding.

---

## What's in this repo

| File | What it is |
|------|------------|
| [`01-design-system.md`](./01-design-system.md) | Color tokens, spacing scale, border radii, shadows — the base design language |
| [`02-typography.md`](./02-typography.md) | Font selection principles, banned fonts, weight contrast rules, pairing logic |
| [`03-visual-styles.md`](./03-visual-styles.md) | 8 named visual identities (Swiss Pulse, Velvet Standard, etc.) with palette, type, and motion rules |
| [`04-motion-and-animation.md`](./04-motion-and-animation.md) | GSAP/CSS animation principles, easing as emotion, scene structure |
| [`05-css-patterns.md`](./05-css-patterns.md) | Copy-paste CSS: highlights, circles, bursts, scribble underlines, sketchout — for emphasis and polish |
| [`06-landing-page-structure.md`](./06-landing-page-structure.md) | Section-by-section blueprint for conversion-focused landing pages |
| [`07-conversion-principles.md`](./07-conversion-principles.md) | CRO tactics: hero copy, CTA placement, trust signals, friction reduction, social proof |
| [`08-component-library.md`](./08-component-library.md) | Reusable HTML/CSS patterns: nav, hero, cards, testimonials, pricing, forms, footers |
| [`09-claude-instructions.md`](./09-claude-instructions.md) | System-level instructions — how Claude should behave when building Rhyne's websites |
| [`operator-profile.md`](./operator-profile.md) | Who Rhyne is, what he builds, how to advise him — the business lens |

---

## How to use it

**Claude Project (recommended):**
Add all files as project knowledge. Claude will pull from the design system and instructions automatically on any web design request.

**One-off chat:**
Upload `09-claude-instructions.md` + the specific reference file you need (e.g. `06-landing-page-structure.md` for a landing page build).

**As a skill (Claude Code):**
Drop the folder into your `skills/` directory.

---

## The philosophy in three sentences

Websites are conversion machines, not brochures. Every design decision — color, type, spacing, copy, CTA placement — either moves a visitor toward booking or moves them away. Claude should treat visual design and commercial outcome as the same problem.
