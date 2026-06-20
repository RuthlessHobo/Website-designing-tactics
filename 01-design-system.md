# Design System — Base Tokens

The foundation every website Rhyne builds should start from. Adapt per project — but always start here, not from scratch.

---

## Color Palette

### Light Mode

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg` | `#f6f5f1` | Page background (warm off-white, not pure white) |
| `--surface` | `#ffffff` | Cards, panels, elevated surfaces |
| `--surface2` | `#eeedea` | Secondary surfaces, subtle backgrounds |
| `--border` | `#e0dfdb` | Default borders |
| `--border-hover` | `#d0cfcb` | Hover/active borders |
| `--text` | `#1a1a1a` | Primary body text |
| `--text-secondary` | `#6b6b6b` | Secondary/muted text |
| `--text-tertiary` | `#999999` | Placeholder, caption text |
| `--heading` | `#0a0a0a` | Headings, nav brand, primary buttons |

#### Accent Colors (Light)

| Token | Hex | Usage |
|-------|-----|-------|
| `--accent-green` | `#1a7a0a` | Success, recommended |
| `--accent-blue` | `#2563eb` | Links, info |
| `--accent-purple` | `#7c3aed` | Highlights, special |

### Dark Mode

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg` | `#0a0a0a` | Page background |
| `--surface` | `#141414` | Cards, panels |
| `--surface2` | `#1a1a1a` | Secondary surfaces |
| `--border` | `#2a2a2a` | Default borders |
| `--border-hover` | `#3a3a3a` | Hover/active |
| `--text` | `#e5e5e5` | Primary body text |
| `--text-secondary` | `#a0a0a0` | Secondary text |
| `--heading` | `#f5f5f5` | Headings |

#### Accent Colors (Dark)

| Token | Hex | Usage |
|-------|-----|-------|
| `--accent-green` | `#22c55e` | Success |
| `--accent-blue` | `#3b82f6` | Links, info |
| `--accent-purple` | `#a78bfa` | Highlights |

---

## Typography

### Font Families

| Role | Stack | Usage |
|------|-------|-------|
| Display | `'ABC Solar Display', 'Inter', -apple-system, sans-serif` | Headlines, hero text, nav brand |
| Body | `'Inter', -apple-system, 'Segoe UI', sans-serif` | Body text, UI elements |
| Mono | `'IBM Plex Mono', 'SF Mono', 'Fira Code', monospace` | Code, terminals, data |

### Google Fonts Import

```css
@import url("https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=Inter:wght@300;400;500;600;700&display=swap");
```

### Type Scale

| Element | Size | Weight | Letter Spacing | Line Height |
|---------|------|--------|----------------|-------------|
| H1 | `clamp(2.6rem, 6vw, 4.5rem)` | 400 | `-0.02em` | 1.0 |
| H2 | `clamp(1.6rem, 3.5vw, 2.2rem)` | 400 | `-0.02em` | 1.2 |
| H3 | `1rem` | 600 | `-0.01em` | 1.4 |
| Body | `1rem` | 400 | `normal` | 1.6 |
| Body Small | `0.95rem` | 400 | `normal` | 1.7 |
| Caption | `0.82rem` | 400 | `normal` | 1.6 |
| Code | `0.75rem` | 400 | `normal` | 1.9 |

---

## Spacing Scale

| Token | Value | Usage |
|-------|-------|-------|
| `xs` | `0.25rem` (4px) | Tight gaps |
| `sm` | `0.5rem` (8px) | Small gaps |
| `md` | `1rem` (16px) | Default gaps |
| `lg` | `1.5rem` (24px) | Section gaps |
| `xl` | `2rem` (32px) | Large spacing |
| `2xl` | `4rem` (64px) | Section padding |
| `3xl` | `8rem` (128px) | Hero/footer padding |

---

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `sm` | `4px` | Badges, small elements |
| `md` | `6px` | Buttons, inputs |
| `lg` | `8px` | Cards, panels |
| `xl` | `10px–12px` | Large cards, modals |

---

## Shadows & Effects

- **Minimal shadows** — use borders over box-shadows where possible
- **Backdrop blur** for sticky nav: `backdrop-filter: blur(12px)`
- **Subtle hover shadow:** `box-shadow: 0 4px 24px rgba(0,0,0,0.08)`
- **Strong card shadow:** `box-shadow: 0 8px 40px rgba(0,0,0,0.12)`

---

## CSS Custom Properties (Root Block)

```css
:root {
  /* Colors */
  --bg: #f6f5f1;
  --surface: #ffffff;
  --surface2: #eeedea;
  --border: #e0dfdb;
  --border-hover: #d0cfcb;
  --text: #1a1a1a;
  --text-secondary: #6b6b6b;
  --text-tertiary: #999999;
  --heading: #0a0a0a;
  --accent: #2563eb;

  /* Typography */
  --font-display: 'Inter', -apple-system, sans-serif;
  --font-body: 'Inter', -apple-system, sans-serif;
  --font-mono: 'IBM Plex Mono', monospace;

  /* Spacing */
  --space-xs: 0.25rem;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;
  --space-2xl: 4rem;
  --space-3xl: 8rem;

  /* Radius */
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;
  --radius-xl: 12px;
}
```

---

## Component Patterns

### Cards

```css
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: var(--space-xl);
  transition: border-color 0.2s, box-shadow 0.2s;
}

.card:hover {
  border-color: var(--border-hover);
  box-shadow: 0 4px 24px rgba(0,0,0,0.06);
}
```

### Buttons

```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.25rem;
  background: var(--heading);
  color: #fff;
  border: none;
  border-radius: var(--radius-md);
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: opacity 0.15s;
}

.btn-primary:hover { opacity: 0.85; }

.btn-secondary {
  background: transparent;
  color: var(--text);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 0.65rem 1.25rem;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: border-color 0.15s;
}

.btn-secondary:hover { border-color: var(--border-hover); }
```

### Badges

```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: 0.2rem 0.6rem;
  border-radius: var(--radius-sm);
  font-size: 0.75rem;
  font-weight: 500;
}

.badge-green {
  color: var(--accent-green);
  background: rgba(26,122,10,0.07);
  border: 1px solid rgba(26,122,10,0.25);
}

.badge-blue {
  color: var(--accent-blue);
  background: rgba(37,99,235,0.06);
  border: 1px solid rgba(37,99,235,0.2);
}
```

### Code Blocks

```css
.code-block {
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
}

.code-block-header {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
}

.code-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--border-hover);
}

.code-block-body {
  padding: 1rem 1.25rem;
  font-family: var(--font-mono);
  font-size: 0.8rem;
  line-height: 1.8;
  overflow-x: auto;
}
```

---

## Animation Guidelines

- **Duration:** 150–200ms for micro-interactions; 400–600ms for reveals
- **Easing:** `ease-out` for entrances, `ease-in` for exits, `ease` for transitions
- **Hover:** use `opacity: 0.85` or border color shifts — not scale
- **Scroll reveals:** `translateY(20px)` + opacity, triggered with IntersectionObserver
- **No animation on mobile** unless explicitly designed for it — reduce-motion media query always
