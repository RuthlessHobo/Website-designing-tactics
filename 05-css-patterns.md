# CSS Patterns — Emphasis & Polish

Copy-paste implementations of common UI emphasis patterns. Use these for highlighting key words, drawing attention to stats, and adding hand-crafted texture to otherwise digital-feeling designs.

---

## 1. Highlight Sweep — Yellow marker behind text

```html
<span class="hl-wrap">
  <span class="hl-bar" id="hl-1"></span>
  <span class="hl-text">key phrase</span>
</span>
```

```css
.hl-wrap {
  position: relative;
  display: inline;
}
.hl-bar {
  position: absolute;
  top: 0; left: -6px; right: -6px; bottom: 0;
  background: #fdd835;
  opacity: 0.35;
  transform: scaleX(0);
  transform-origin: left center;
  border-radius: 3px;
  z-index: 0;
}
.hl-text {
  position: relative;
  z-index: 1;
}
```

```js
// CSS transition version (no GSAP needed)
document.querySelector('#hl-1').style.transform = 'scaleX(1)';
document.querySelector('#hl-1').style.transition = 'transform 0.5s ease-out';

// Or trigger on scroll
observer.observe(document.querySelector('.hl-wrap'));
// on intersection: el.querySelector('.hl-bar').classList.add('active')
```

```css
/* Scroll-triggered version */
.hl-bar { transition: transform 0.5s ease-out; }
.hl-wrap.active .hl-bar { transform: scaleX(1); }
```

---

## 2. Circle Emphasis — Hand-drawn ring around text

```html
<span class="circle-wrap">
  <span class="circle-text" id="circle-word">IMPORTANT</span>
  <span class="circle-ring" id="circle-1"></span>
</span>
```

```css
.circle-wrap { position: relative; display: inline; }
.circle-text { position: relative; z-index: 1; }
.circle-ring {
  position: absolute;
  top: 50%; left: 50%;
  width: 130%; height: 160%;
  transform: translate(-50%, -50%) rotate(-3deg) scale(0);
  border: 3px solid currentColor;
  border-radius: 50%;
  pointer-events: none;
  z-index: 0;
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.circle-wrap.active .circle-ring {
  transform: translate(-50%, -50%) rotate(-3deg) scale(1);
}
```

Variations:
```css
/* Rounded rectangle */
.circle-ring.squared { border-radius: 30%; width: 120%; height: 140%; }
/* Ellipse */
.circle-ring.ellipse { width: 150%; height: 130%; border-radius: 50%; }
```

---

## 3. Scribble Underline — SVG wave draws itself

```html
<span class="scribble-wrap">
  <span class="scribble-text">key word</span>
  <svg class="scribble-svg" viewBox="0 0 500 24" preserveAspectRatio="none">
    <path id="scribble-path"
      d="M0,12 Q31,0 62,12 Q93,24 125,12 Q156,0 187,12 Q218,24 250,12 Q281,0 312,12 Q343,24 375,12 Q406,0 437,12 Q468,24 500,12"
      fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
  </svg>
</span>
```

```css
.scribble-wrap { position: relative; display: inline; }
.scribble-text { position: relative; z-index: 1; }
.scribble-svg {
  position: absolute;
  left: 0; bottom: -6px;
  width: 100%; height: 24px;
  z-index: 0;
}
#scribble-path {
  stroke-dasharray: 520;
  stroke-dashoffset: 520;
  transition: stroke-dashoffset 0.8s ease-in-out;
}
.scribble-wrap.active #scribble-path {
  stroke-dashoffset: 0;
}
```

---

## 4. Burst Lines — Radiating lines from a word

```html
<span class="burst-wrap">
  <span class="burst-text">WOW</span>
  <span class="burst-container" id="burst-1">
    <span class="burst-line" style="--a: 0deg; --l: 70px;"></span>
    <span class="burst-line" style="--a: 30deg; --l: 55px;"></span>
    <span class="burst-line" style="--a: 60deg; --l: 80px;"></span>
    <span class="burst-line" style="--a: 90deg; --l: 45px;"></span>
    <span class="burst-line" style="--a: 120deg; --l: 65px;"></span>
    <span class="burst-line" style="--a: 150deg; --l: 75px;"></span>
    <span class="burst-line" style="--a: 180deg; --l: 50px;"></span>
    <span class="burst-line" style="--a: 210deg; --l: 60px;"></span>
    <span class="burst-line" style="--a: 240deg; --l: 80px;"></span>
    <span class="burst-line" style="--a: 270deg; --l: 40px;"></span>
    <span class="burst-line" style="--a: 300deg; --l: 70px;"></span>
    <span class="burst-line" style="--a: 330deg; --l: 55px;"></span>
  </span>
</span>
```

```css
.burst-wrap { position: relative; display: inline; }
.burst-text { position: relative; z-index: 2; }
.burst-container { position: absolute; top: 50%; left: 50%; width: 0; height: 0; z-index: 1; }
.burst-line {
  position: absolute;
  display: block;
  width: 3px;
  height: var(--l);
  background: currentColor;
  left: -1.5px;
  top: calc(-1 * var(--l));
  transform: rotate(var(--a));
  transform-origin: bottom center;
  opacity: 0;
  scale: 0;
  transition: scale 0.3s ease-out, opacity 0.3s ease-out;
}
.burst-wrap.active .burst-line {
  scale: 1;
  opacity: 1;
}
/* Stagger via nth-child */
.burst-wrap.active .burst-line:nth-child(2) { transition-delay: 0.03s; }
.burst-wrap.active .burst-line:nth-child(3) { transition-delay: 0.06s; }
/* ...continue for all 12 */
```

Vary line lengths (40–80px) for organic, hand-drawn feel. Equal lengths look mechanical.

---

## 5. Crossout — Sketchout strikethrough

```html
<span class="crossout-wrap">
  <span class="crossout-text">old price</span>
  <span class="crossout-lines" id="crossout-1">
    <span class="crossout-line fwd"></span>
    <span class="crossout-line bwd"></span>
  </span>
</span>
```

```css
.crossout-wrap { position: relative; display: inline; }
.crossout-lines {
  position: absolute;
  top: 0; left: -4px; right: -4px; bottom: 0;
  overflow: hidden;
}
.crossout-line {
  position: absolute;
  top: 50%; left: 0;
  width: 100%; height: 2px;
  background: currentColor;
  transform-origin: left center;
  transform: scaleX(0);
  transition: transform 0.3s ease-out;
}
.crossout-line.fwd { transform: scaleX(0) rotate(-8deg); }
.crossout-line.bwd { transform: scaleX(0) rotate(8deg); transition-delay: 0.12s; }
.crossout-wrap.active .crossout-line.fwd { transform: scaleX(1) rotate(-8deg); }
.crossout-wrap.active .crossout-line.bwd { transform: scaleX(1) rotate(8deg); }
```

---

## 6. Number Counter

```html
<span class="counter" data-target="150" data-suffix="%">0%</span>
```

```js
function animateCounter(el) {
  const target = parseInt(el.dataset.target);
  const suffix = el.dataset.suffix || '';
  const duration = 2000;
  const start = performance.now();

  function tick(now) {
    const elapsed = now - start;
    const progress = Math.min(elapsed / duration, 1);
    // ease-out curve
    const eased = 1 - Math.pow(1 - progress, 3);
    el.textContent = Math.round(eased * target) + suffix;
    if (progress < 1) requestAnimationFrame(tick);
  }

  requestAnimationFrame(tick);
}

// Trigger on scroll
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      animateCounter(e.target);
      observer.unobserve(e.target);
    }
  });
}, { threshold: 0.5 });

document.querySelectorAll('.counter').forEach(el => observer.observe(el));
```

---

## 7. Noise / Grain Texture Overlay

Use CSS radial-gradient grain — NOT SVG filter data URLs (breaks Safari cross-origin).

```css
.grain-overlay {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 9999;
  opacity: 0.04;
  background-image:
    radial-gradient(rgba(255,255,255,0.08) 1px, transparent 1.2px),
    radial-gradient(rgba(0,0,0,0.18) 1px, transparent 1.2px);
  background-size: 3px 3px, 5px 5px;
  background-position: 0 0, 1px 2px;
  mix-blend-mode: overlay;
}
```

---

## 8. Gradient Text

```css
.gradient-text {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

Use sparingly — gradient text on every heading is as overused as the banned fonts.

---

## 9. Glass / Frosted Panel

```css
.glass {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: var(--radius-lg);
}

/* Dark mode glass */
[data-theme="dark"] .glass {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.08);
}
```

---

## 10. Divider with Label

```html
<div class="section-divider">
  <span class="divider-label">HOW IT WORKS</span>
</div>
```

```css
.section-divider {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin: 3rem 0;
}
.section-divider::before,
.section-divider::after {
  content: '';
  flex: 1;
  height: 1px;
  background: var(--border);
}
.divider-label {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  color: var(--text-tertiary);
  text-transform: uppercase;
  white-space: nowrap;
}
```
