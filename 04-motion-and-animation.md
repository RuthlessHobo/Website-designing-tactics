# Motion & Animation Principles

For websites and web animations. These apply to scroll reveals, hover states, GSAP timelines, and CSS transitions.

---

## The Rules You Keep Breaking

- **Don't use the same ease on everything.** `ease-out` on every element is as monotonous as using one font size. Vary eases like you vary font weights.
- **Don't use the same speed on everything.** The slowest interaction should be 3× slower than the fastest. Vary duration deliberately.
- **Don't enter everything from the same direction.** Default of `translateY(20px)` on everything is boring. Vary: from left, from right, from scale, opacity-only, letter-spacing expand.
- **Don't start at t=0.** Offset the first animation 0.1–0.3s. Zero-delay feels like a jump cut.
- **Don't use ambient zoom everywhere.** Stillness after motion is powerful. Not every section needs to be animated.

---

## Easing as Emotion

The transition is the verb. The easing is the adverb.

- `expo.out` = confident, snappy — best for UI elements entering
- `power2.out` = smooth, professional — best for most content reveals
- `sine.inOut` = dreamy, continuous — best for ambient/floating motion
- `back.out(1.6)` = bouncy, playful — best for consumer/fun contexts
- `elastic.out` = lively, energetic — use sparingly, max once per screen
- `steps(5)` = mechanical, digital — best for counters, glitch effects
- `power4.in` = dramatic exit — elements leaving urgently

**Direction rules (non-optional):**
- `.out` for elements **entering** — starts fast, decelerates. Feels responsive.
- `.in` for elements **leaving** — starts slow, accelerates away.
- `.inOut` for elements **moving between positions.**

Ease-in for entrances feels sluggish. Ease-out for exits feels reluctant. Get this right.

---

## Speed Communicates Weight

| Speed | Duration | Meaning |
|-------|----------|---------|
| Fast | 0.15–0.3s | Energy, urgency, confidence |
| Medium | 0.3–0.5s | Professional, most UI |
| Slow | 0.5–0.8s | Gravity, luxury, consideration |
| Very slow | 0.8–2.0s | Cinematic, emotional, atmospheric |

---

## Scene / Section Structure: Build → Breathe → Resolve

Every section has three phases. Most websites dump everything at once in the build:

- **Build (0–30%)** — elements enter, staggered. Don't dump everything at once.
- **Breathe (30–70%)** — content visible, alive with ONE ambient motion (float, glow, counter).
- **Resolve (70–100%)** — exit or decisive end. Exits are faster than entrances.

---

## Choreography is Hierarchy

The element that animates first is perceived as most important. Stagger in order of importance, not DOM order. Don't wait for completion — overlap entries. Total stagger sequence under 500ms regardless of item count.

---

## Scroll Reveal Pattern (IntersectionObserver)

```js
const reveals = document.querySelectorAll('[data-reveal]');

const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('revealed');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.15 });

reveals.forEach(el => observer.observe(el));
```

```css
[data-reveal] {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

[data-reveal].revealed {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger with delay attribute */
[data-reveal][data-delay="1"] { transition-delay: 0.1s; }
[data-reveal][data-delay="2"] { transition-delay: 0.2s; }
[data-reveal][data-delay="3"] { transition-delay: 0.3s; }

/* Respect reduced motion */
@media (prefers-reduced-motion: reduce) {
  [data-reveal] {
    opacity: 1;
    transform: none;
    transition: none;
  }
}
```

---

## Common Animation Patterns (Copy-Paste)

### Counter Animation (GSAP)

```js
const counterObj = { v: 0 };
gsap.to(counterObj, {
  v: 150,
  duration: 2.0,
  ease: 'power2.out',
  onUpdate() {
    document.getElementById('stat-value').textContent = Math.round(counterObj.v) + '%';
  }
});
```

### Staggered Card Reveal

```js
gsap.from('.card', {
  y: 40,
  autoAlpha: 0,
  duration: 0.5,
  ease: 'power2.out',
  stagger: { each: 0.08, from: 'start' }
});
```

### SVG Line Draw

```html
<svg viewBox="0 0 400 2" style="width:100%;">
  <line id="divider" x1="0" y1="1" x2="400" y2="1"
    stroke="var(--border)" stroke-width="1"
    stroke-dasharray="400" stroke-dashoffset="400"/>
</svg>
```

```js
gsap.to('#divider', { strokeDashoffset: 0, duration: 0.8, ease: 'power2.out' });
```

### Breathing Float

```js
gsap.to('#hero-image', {
  y: -8,
  duration: 2.5,
  ease: 'sine.inOut',
  yoyo: true,
  repeat: -1
});
```

### Highlight Sweep

```css
.highlight-word {
  background: linear-gradient(var(--accent), var(--accent)) no-repeat 0 85% / 0% 30%;
  transition: background-size 0.4s ease-out;
}

.highlight-word.active {
  background-size: 100% 30%;
}
```

---

## CSS Hover Micro-Interactions

```css
/* Card lift */
.card {
  transition: transform 0.2s ease-out, box-shadow 0.2s ease-out;
}
.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 32px rgba(0,0,0,0.1);
}

/* Button press */
.btn:active {
  transform: scale(0.97);
  transition: transform 0.1s ease-in;
}

/* Link underline sweep */
.nav-link {
  position: relative;
}
.nav-link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 1px;
  background: var(--heading);
  transition: width 0.2s ease-out;
}
.nav-link:hover::after { width: 100%; }
```

---

## Performance Rules

- **GPU-only properties:** animate only `transform` and `opacity`. Never `width`, `height`, `top`, `left`, `margin`, or `padding` in animations.
- **`will-change: transform`** on elements that will animate, set before the animation starts, removed after.
- **`contain: layout style paint`** on animation containers to prevent reflow.
- **Always implement `prefers-reduced-motion`** — Claude should include it by default.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```
