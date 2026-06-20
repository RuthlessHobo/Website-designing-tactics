# Typography Principles

Font selection is a design decision, not a default. Every LLM reaches for the same 20 fonts. That's the baseline to escape from.

---

## Banned Fonts

These are training-data defaults. Using them signals "AI made this."

**Banned:** Inter, Roboto, Open Sans, Noto Sans, Lato, Poppins, Outfit, Sora, Fraunces, Playfair Display, Cormorant Garamond, EB Garamond, Cinzel, Prata, Syne, Bodoni Moda, Nunito, Source Sans, PT Sans, Arimo

**Syne in particular** is the most overused "distinctive" display font. Instant AI design tell.

**Banned pairings:** Fraunces + JetBrains Mono, Inter + anything, Playfair + Lato

---

## The Hard Rules

Stop violating these:

- **Don't pair two sans-serifs.** One for headlines, one for body — but cross the boundary: serif + sans, or sans + mono.
- **One expressive font per context.** Picking two interesting fonts makes them fight. One performs, one recedes.
- **Weight contrast must be extreme.** Don't use 400 vs 700. Use 300 vs 900. The difference must be visible at a glance.
- **Web sizes for web, video sizes for video.** Body text minimum: 16px web, 20px video. Headlines: 2rem+ web, 60px+ video.
- **Tracking tighter than you think.** Display sizes: `-0.02em` to `-0.04em`. Web encoding compresses letter detail.
- **Light on dark = heavier.** Increase line-height by 0.05–0.1 beyond light-background value. Use 350 weight instead of 400 for body on dark backgrounds.

---

## Selection Thinking (The Real Process)

1. **Name the register first.** What voice is the content speaking in? Institutional authority? Personal confession? Technical precision? Casual irreverence? Register narrows the field more than font category.
2. **Think physically.** Imagine the font as a physical object — a museum caption, a hand-painted shop sign, a 1970s mainframe manual, a fabric label, a children's book on newsprint. The physical object points at the right kind of typeface.
3. **Reject your first instinct.** The first font that "feels right" is usually the training-data default for that register. If you'd have picked it last time, find something else.
4. **Cross-check the assumption.** Editorial ≠ serif. Technical ≠ sans. Children's ≠ rounded. The most distinctive choice often contradicts the category expectation.

---

## Pairing Principles

**Similar-font pairing is the most common mistake.** Two geometric sans-serifs, two transitional serifs, two humanist sans — creates visual friction without hierarchy. The viewer senses "off" but can't articulate why.

**What actually works:**
- Serif + sans (cross the boundary)
- Condensed + wide (contrast on proportion axis)
- Geometric + humanist (contrast on design axis)
- One font at two extreme weights (same letterforms, different weight)

**Tension should mean something.** Don't pattern-match pairings. Ask WHY these two fonts disagree. The pairing should embody the content's contradiction — mechanical vs human, public vs private, institutional vs personal. If you can't articulate the tension, it's arbitrary.

**Double personality works** when two expressive fonts share an attitude (both irreverent, both precise) even when their forms are completely different.

---

## Register → Font Type Quick Reference

| Register | What to look for | What to avoid |
|----------|-----------------|---------------|
| Luxury / enterprise | Thin geometric sans, wide tracking, all-caps | Warm humanist, rounded |
| Technical / data | Monospace, condensed, tabular figures | Casual scripts, decorative |
| Human / wellness | Humanist serif, handwritten, lowercase | Cold geometric, corporate |
| Aggressive / launch | Heavy condensed, slab serif | Thin elegant, refined |
| Cultural / consumer | Bold rounded sans, decorative | Neutral grotesque |
| Editorial / press | Transitional serif, optical sizing | Sans-serif defaults |

---

## OpenType Features for Data

Turn these on whenever displaying numbers or abbreviations:

```css
/* Tabular numbers — digits align vertically in columns */
.stat, .price, .timer, .table-number {
  font-variant-numeric: tabular-nums;
}

/* Diagonal fractions */
.ratio, .fraction {
  font-variant-numeric: diagonal-fractions;
}

/* Small caps for abbreviations */
.unit, .abbreviation {
  font-variant-caps: all-small-caps;
}

/* Disable ligatures in code */
code, .code {
  font-variant-ligatures: none;
}
```

`tabular-nums` is non-negotiable any time numbers are stacked vertically — stat callouts, pricing tables, data columns. Without it, digits have proportional widths and columns won't align.

---

## Time is Hierarchy (for animated/interactive contexts)

The element that appears first is perceived as most important. In animated sections and scroll reveals, sequence replaces position in the hierarchy. Animate in order of importance, not DOM order.

**Motion is typography.** How a word enters carries as much meaning as the font:
- `0.1s slam` = urgency, confidence
- `2s fade` = contemplative, considered

Same font, completely different message.

---

## Finding Fonts Without Defaulting

Run this to get fresh, non-default options from Google Fonts metadata:

```bash
curl -s 'https://fonts.google.com/metadata/fonts' > /tmp/gfonts.json
python3 /tmp/fontquery.py /tmp/gfonts.json
```

Categories returned: Trending Sans, Trending Serif, Monospace, Impact/Condensed, Script/Handwriting — all filtered to exclude the banned list. Cross classification boundaries when pairing.
