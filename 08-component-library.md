# Component Library

Reusable HTML/CSS patterns. Copy-paste ready. Designed to match the base design system in `01-design-system.md`.

---

## Navigation

```html
<nav class="site-nav">
  <a href="/" class="nav-brand">BrandName</a>
  <ul class="nav-links">
    <li><a href="#services">Services</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#about">About</a></li>
  </ul>
  <a href="#book" class="btn-primary nav-cta">Book a Call →</a>
  <button class="nav-toggle" aria-label="Menu">☰</button>
</nav>
```

```css
.site-nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 2rem;
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(246,245,241,0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}

.nav-brand {
  font-weight: 600;
  font-size: 1rem;
  color: var(--heading);
  text-decoration: none;
}

.nav-links {
  display: flex;
  gap: 2rem;
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-links a {
  font-size: 0.875rem;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.15s;
}

.nav-links a:hover { color: var(--heading); }

.nav-toggle { display: none; }

@media (max-width: 768px) {
  .nav-links { display: none; }
  .nav-toggle { display: block; background: none; border: none; cursor: pointer; }
}
```

---

## Hero Section

```html
<section class="hero">
  <div class="hero-inner">
    <span class="eyebrow">For roofing companies in South Africa</span>
    <h1 class="hero-headline">Your website should book jobs while you sleep.<br>Most don't.</h1>
    <p class="hero-sub">We build, automate, and manage lead-capture systems for trades businesses — so enquiries become booked jobs without you chasing anyone.</p>
    <div class="hero-actions">
      <a href="#book" class="btn-primary btn-lg">Book a Free Call →</a>
      <span class="hero-social-proof">No commitment • 30 minutes • Real feedback</span>
    </div>
  </div>
</section>
```

```css
.hero {
  padding: 6rem 2rem 5rem;
  max-width: 820px;
  margin: 0 auto;
  text-align: center;
}

.eyebrow {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--text-tertiary);
  margin-bottom: 1.25rem;
}

.hero-headline {
  font-size: clamp(2.2rem, 5vw, 3.8rem);
  font-weight: 400;
  line-height: 1.1;
  letter-spacing: -0.02em;
  color: var(--heading);
  margin-bottom: 1.5rem;
}

.hero-sub {
  font-size: 1.1rem;
  line-height: 1.65;
  color: var(--text-secondary);
  max-width: 560px;
  margin: 0 auto 2rem;
}

.hero-actions {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
}

.btn-lg {
  padding: 0.85rem 1.75rem;
  font-size: 1rem;
}

.hero-social-proof {
  font-size: 0.78rem;
  color: var(--text-tertiary);
}
```

---

## Feature Cards (3-column grid)

```html
<section class="features">
  <div class="features-grid">
    <div class="feature-card">
      <div class="feature-icon">→</div>
      <h3>Automated Follow-Up</h3>
      <p>Your leads get 7-touch follow-up automatically. No manual chasing required.</p>
    </div>
    <div class="feature-card">
      <div class="feature-icon">◈</div>
      <h3>Lead Capture System</h3>
      <p>Every enquiry is captured, tagged, and routed to the right pipeline in seconds.</p>
    </div>
    <div class="feature-card">
      <div class="feature-icon">▲</div>
      <h3>Conversion-First Design</h3>
      <p>Built to turn visitors into booked calls — not to win design awards.</p>
    </div>
  </div>
</section>
```

```css
.features { padding: 5rem 2rem; }

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
  max-width: 1100px;
  margin: 0 auto;
}

.feature-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 2rem;
  transition: border-color 0.2s;
}

.feature-card:hover { border-color: var(--border-hover); }

.feature-icon {
  font-size: 1.25rem;
  margin-bottom: 1rem;
  color: var(--heading);
}

.feature-card h3 {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: var(--heading);
}

.feature-card p {
  font-size: 0.9rem;
  color: var(--text-secondary);
  line-height: 1.65;
}
```

---

## Testimonial Card

```html
<div class="testimonial-card">
  <div class="testimonial-stars">★★★★★</div>
  <blockquote class="testimonial-quote">
    "We booked 9 jobs in the first 30 days. Genuinely didn't expect it to work this fast."
  </blockquote>
  <div class="testimonial-author">
    <img src="/avatars/john-smith.jpg" alt="John Smith" class="testimonial-avatar">
    <div>
      <strong>John Smith</strong>
      <span>Smith Roofing, Johannesburg</span>
    </div>
  </div>
</div>
```

```css
.testimonial-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.testimonial-stars { color: #f59e0b; font-size: 0.9rem; letter-spacing: 0.1em; }

.testimonial-quote {
  font-size: 1rem;
  line-height: 1.7;
  color: var(--text);
  border: none;
  padding: 0;
  margin: 0;
  font-style: italic;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-top: 0.5rem;
}

.testimonial-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}

.testimonial-author strong {
  display: block;
  font-size: 0.875rem;
  color: var(--heading);
}

.testimonial-author span {
  font-size: 0.78rem;
  color: var(--text-secondary);
}
```

---

## Stats Row

```html
<section class="stats-row">
  <div class="stat-item">
    <span class="stat-number counter" data-target="40" data-suffix="+">40+</span>
    <span class="stat-label">Clients served</span>
  </div>
  <div class="stat-item">
    <span class="stat-number counter" data-target="90" data-suffix="%">90%</span>
    <span class="stat-label">Close rate on discovery calls</span>
  </div>
  <div class="stat-item">
    <span class="stat-number">£2M+</span>
    <span class="stat-label">Revenue attributed</span>
  </div>
</section>
```

```css
.stats-row {
  display: flex;
  justify-content: center;
  gap: 4rem;
  padding: 4rem 2rem;
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
}

.stat-number {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 600;
  color: var(--heading);
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.02em;
}

.stat-label {
  font-size: 0.8rem;
  color: var(--text-secondary);
  text-align: center;
  max-width: 120px;
}

@media (max-width: 600px) {
  .stats-row { flex-direction: column; gap: 2rem; }
}
```

---

## How It Works (3-Step)

```html
<section class="how-it-works">
  <h2>How it works</h2>
  <div class="steps">
    <div class="step">
      <span class="step-number">01</span>
      <h3>Book a call</h3>
      <p>30 minutes, no commitment. We audit your current setup and identify the biggest gap.</p>
    </div>
    <div class="step-arrow">→</div>
    <div class="step">
      <span class="step-number">02</span>
      <h3>We build the system</h3>
      <p>You approve every piece before it goes live. Typical turnaround: 7–10 days.</p>
    </div>
    <div class="step-arrow">→</div>
    <div class="step">
      <span class="step-number">03</span>
      <h3>Leads start flowing</h3>
      <p>We manage and optimise the system. You focus on the work.</p>
    </div>
  </div>
</section>
```

```css
.how-it-works { padding: 5rem 2rem; text-align: center; }
.how-it-works h2 { margin-bottom: 3rem; }

.steps {
  display: flex;
  align-items: flex-start;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
  max-width: 900px;
  margin: 0 auto;
}

.step {
  flex: 1;
  min-width: 200px;
  max-width: 260px;
  text-align: center;
}

.step-number {
  display: inline-block;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  color: var(--text-tertiary);
  margin-bottom: 0.75rem;
}

.step h3 {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.step p {
  font-size: 0.875rem;
  color: var(--text-secondary);
  line-height: 1.65;
}

.step-arrow {
  color: var(--text-tertiary);
  font-size: 1.5rem;
  padding-top: 1rem;
}

@media (max-width: 640px) { .step-arrow { display: none; } }
```

---

## FAQ Accordion

```html
<section class="faq">
  <h2>Common questions</h2>
  <div class="faq-list">
    <details class="faq-item">
      <summary>How much does it cost?</summary>
      <p>It depends on the scope. Most clients are on a monthly retainer of R8,000–R25,000/month. We discuss specifics on the discovery call once we understand your situation.</p>
    </details>
    <details class="faq-item">
      <summary>How long until I see results?</summary>
      <p>Most clients book their first leads within 2–3 weeks of the system going live. Meaningful volume typically starts in month 2.</p>
    </details>
    <details class="faq-item">
      <summary>What if it doesn't work?</summary>
      <p>We offer a 30-day performance guarantee. If you don't see results in the first month, we work for free until you do.</p>
    </details>
  </div>
</section>
```

```css
.faq { padding: 5rem 2rem; max-width: 720px; margin: 0 auto; }
.faq h2 { margin-bottom: 2rem; }

.faq-list { display: flex; flex-direction: column; gap: 0; }

.faq-item {
  border-bottom: 1px solid var(--border);
}

.faq-item summary {
  padding: 1.25rem 0;
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  list-style: none;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: var(--heading);
}

.faq-item summary::-webkit-details-marker { display: none; }

.faq-item summary::after {
  content: '+';
  font-size: 1.2rem;
  color: var(--text-tertiary);
  transition: transform 0.2s;
}

.faq-item[open] summary::after {
  transform: rotate(45deg);
}

.faq-item p {
  padding: 0 0 1.25rem;
  font-size: 0.9rem;
  color: var(--text-secondary);
  line-height: 1.7;
}
```

---

## CTA Section

```html
<section class="cta-section">
  <div class="cta-inner">
    <h2>Ready to turn your website into a booking machine?</h2>
    <p>Book a free 30-minute strategy call. We'll tell you exactly what's holding your site back and what a full lead system would look like for you. No pitch — just answers.</p>
    <a href="#book" class="btn-primary btn-xl">Book Your Free Call →</a>
    <p class="cta-subtext">Only 3 spots remaining this month.</p>
  </div>
</section>
```

```css
.cta-section {
  background: var(--heading);
  color: #fff;
  padding: 6rem 2rem;
  text-align: center;
}

.cta-inner { max-width: 640px; margin: 0 auto; }

.cta-section h2 {
  font-size: clamp(1.6rem, 4vw, 2.8rem);
  font-weight: 400;
  color: #fff;
  margin-bottom: 1rem;
}

.cta-section p {
  color: rgba(255,255,255,0.7);
  margin-bottom: 2rem;
  line-height: 1.7;
}

.btn-xl {
  padding: 1rem 2rem;
  font-size: 1.05rem;
  background: #fff;
  color: var(--heading);
}

.btn-xl:hover { opacity: 0.9; }

.cta-subtext {
  font-size: 0.78rem;
  color: rgba(255,255,255,0.4);
  margin-top: 1rem;
  margin-bottom: 0;
}
```

---

## Footer

```html
<footer class="site-footer">
  <div class="footer-inner">
    <div class="footer-brand">
      <a href="/" class="nav-brand">BrandName</a>
      <p>Lead-capture systems for trades businesses in South Africa and the UK.</p>
    </div>
    <div class="footer-links">
      <a href="/privacy">Privacy</a>
      <a href="/terms">Terms</a>
      <a href="mailto:hello@brand.com">Contact</a>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2026 BrandName. All rights reserved.</span>
  </div>
</footer>
```

```css
.site-footer {
  border-top: 1px solid var(--border);
  padding: 3rem 2rem 2rem;
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 2rem;
  max-width: 1100px;
  margin: 0 auto 2rem;
  flex-wrap: wrap;
}

.footer-brand p {
  font-size: 0.85rem;
  color: var(--text-secondary);
  margin-top: 0.5rem;
  max-width: 280px;
  line-height: 1.6;
}

.footer-links {
  display: flex;
  gap: 1.5rem;
}

.footer-links a {
  font-size: 0.85rem;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.15s;
}

.footer-links a:hover { color: var(--heading); }

.footer-bottom {
  font-size: 0.78rem;
  color: var(--text-tertiary);
  text-align: center;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border);
  max-width: 1100px;
  margin: 0 auto;
}
```
