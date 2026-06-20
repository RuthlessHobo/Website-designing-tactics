# Landing Page Structure

Section-by-section blueprint for conversion-focused landing pages. Applies to agency/service sites, lead-gen pages, and SMB client websites.

The order below is not arbitrary — it follows the psychological sequence a cold visitor needs to move from "who are you?" to "take my money."

---

## The Sequence

```
1. Nav           — orientation + trust
2. Hero          — the hook, the promise, the CTA
3. Problem       — name the pain (makes them feel understood)
4. Solution      — the mechanism (how you solve it)
5. Features      — what's inside
6. Social Proof  — testimonials, logos, numbers
7. How It Works  — reduce complexity, reduce fear
8. FAQ           — kill remaining objections
9. CTA Section   — close the page with urgency
10. Footer       — trust, links, legal
```

Don't skip sections. Each one answers a specific objection. A visitor who hits the CTA without seeing social proof is being asked to trust someone they don't know yet.

---

## 1. Navigation

**Goal:** Orientation and trust signal. Not a menu.

**Rules:**
- Logo left, CTA button right — always
- Max 4 nav links (more = decision paralysis)
- The nav CTA should be the same offer as the hero CTA
- Sticky on scroll, with backdrop blur (`backdrop-filter: blur(12px)`)
- No dropdown menus on landing pages — they create exits

**Copy pattern:**
- Logo or brand name
- `[Product / Services / About / Contact]`
- `[Book a Call →]`

```html
<nav class="site-nav">
  <a href="/" class="nav-brand">BrandName</a>
  <ul class="nav-links">
    <li><a href="#services">Services</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#about">About</a></li>
  </ul>
  <a href="#book" class="btn-primary">Book a Call →</a>
</nav>
```

---

## 2. Hero Section

**Goal:** Answer "what is this and why should I care?" in under 5 seconds.

**The 4-part hero:**
1. **Eyebrow** — who this is for (small label above headline)
2. **Headline** — the promise or the transformation (not what you do, but what they get)
3. **Sub-headline** — the mechanism in one sentence
4. **CTA** — one action, not three

**Rules:**
- Headline is the most important copy on the page. Rewrite it 10 times minimum.
- Sub-headline ≤ 20 words
- One primary CTA. If you need a secondary, make it text-only below the button
- Social proof near the CTA ("Trusted by 40+ businesses" / "5 spots left this month")
- Above-the-fold hero image or visual — not stock photography

**Headline formulas:**
- `[Who] get [Outcome] without [Pain]`
- `The [Adjective] [Category] for [ICP]`
- `[Desired Outcome] — guaranteed in [Timeframe]`
- `Stop [Current Problem]. Start [Better State].`

**Weak hero:** "We build websites for businesses."
**Strong hero:** "Your website should be booking you clients while you sleep. Most aren't."

```html
<section class="hero">
  <span class="eyebrow">For roofing companies in the UK</span>
  <h1>Turn your website into a lead machine.<br>Or keep watching the phone stay quiet.</h1>
  <p class="subhead">We build, manage, and automate lead-capture systems for trades businesses — so you get more booked jobs without touching a screen.</p>
  <div class="hero-cta">
    <a href="#book" class="btn-primary btn-lg">Book a free strategy call →</a>
    <span class="social-proof-note">No commitment. 30 minutes. Real feedback.</span>
  </div>
</section>
```

---

## 3. Problem Section

**Goal:** Make the visitor feel deeply understood. Named pain = trust.

**Rules:**
- Name the exact problem in their language (not yours)
- Be specific — "£4,000/month in unbooked leads" beats "losing revenue"
- This section makes the visitor say "yes, exactly" — that's the metric
- Optional: a "before/after" contrast or a list of symptoms

**Format options:**
- 3-column "symptom" cards
- A frustrated quote/scenario (2–3 sentences)
- A numbered list of pain points

```
"You're getting traffic. Maybe you're even getting enquiries.
But most of them ghost after the first message,
your follow-up is inconsistent,
and you're spending money on ads that convert nobody.

It's not your fault. You're running a business, not a marketing department."
```

---

## 4. Solution Section

**Goal:** Introduce the mechanism — HOW you solve it.

**Rules:**
- Don't just say "we help you grow" — explain the mechanism
- Use a simple before/after or process framing
- The mechanism should sound proprietary even if it's not ("our 3-step conversion system")
- Keep it outcome-focused, not feature-focused

**Copy pattern:**
- `"We built a [system/process] that [does X] so you can [get outcome]"`

---

## 5. Features / Services Section

**Goal:** Show what's included. Answer "what exactly do I get?"

**Rules:**
- Lead with the outcome, not the feature name
- 3–6 features max on a landing page (more = paralysis)
- Each feature card: icon + title (outcome) + 1-sentence description
- No bullet-point walls

**Feature card pattern:**
```
[Icon]
Automated Follow-Up Sequences
Your leads get 7-touch follow-up automatically — no manual chasing.
```

Not:
```
Email Marketing Module
Our email module allows you to send automated follow-up emails to your leads.
```

---

## 6. Social Proof Section

**Goal:** Prove the claims. Kill skepticism.

**Hierarchy of proof (most to least persuasive):**
1. Video testimonial with name + company
2. Written testimonial with photo + real numbers ("we booked 12 jobs in 30 days")
3. Written testimonial with name + location
4. Logo wall (brand names, not unknown SMBs)
5. Stats ("40+ clients, £2M in tracked revenue")

**Rules:**
- Use real numbers when you have them
- First-name-only testimonials = fake. Full name + company = real.
- If you're new: get 2–3 case studies from early clients before building this section
- Place one testimonial near the CTA section (reinforces the close)

---

## 7. How It Works

**Goal:** Make the path forward feel simple and low-risk.

**Rules:**
- 3 steps only (the magic number — anything more creates cognitive load)
- Each step has a number, a short title, and one sentence
- Avoid technical language — describe what THEY experience, not what you do

**Pattern:**
```
1. Book a call        — 30 minutes, no commitment.
2. We build the system — you approve it before it goes live.
3. Leads start flowing  — we manage it, you focus on the work.
```

---

## 8. FAQ Section

**Goal:** Kill the 5–7 most common objections before they kill the conversion.

**Rules:**
- Answer the real objections, not the safe ones
- Common objections: "How much does it cost?", "How long does it take?", "What if it doesn't work?", "Do I need to sign a long contract?", "What do you need from me?"
- Use honest, confident language — not hedging

**Objection to answer:**
- Price: give a range or explain the logic, even if you're not listing prices
- Risk: what's the guarantee? What happens if it doesn't work?
- Time: how long to see results?
- Effort: what will I need to do?
- Trust: why you vs. anyone else?

---

## 9. CTA Section (Close)

**Goal:** Final push. Remove the last excuse not to act.

**Rules:**
- Repeat the primary offer but add urgency or scarcity (real, not fake)
- Include one testimonial near the CTA (social proof at the point of commitment)
- One action only
- Reduce friction: "takes 30 seconds", "no credit card", "free strategy call"

**Pattern:**
```html
<section class="cta-section">
  <h2>Ready to stop guessing and start closing?</h2>
  <p>Book a free 30-minute call. We'll audit your current setup,
     identify the gaps, and tell you exactly what a lead system
     would look like for your business. No pitch. Just answers.</p>
  <a href="#book" class="btn-primary btn-xl">Book Your Free Call →</a>
  <p class="cta-note">2 spots remaining this month.</p>
</section>
```

---

## 10. Footer

**Goal:** Trust, navigation, legal. Not a design showcase.

**Minimum required:**
- Logo / brand name
- Core links (Privacy, Terms, Contact)
- Location or serving area (builds local trust)
- Copyright
- Optional: social links (don't make them the focus)

---

## Page Length Guidelines

| Page type | Scroll depth | Why |
|-----------|-------------|-----|
| Cold traffic (ads) | Long (all 10 sections) | Visitor knows nothing — needs to be convinced |
| Warm traffic (referral) | Medium (skip problem section) | Already sold on the category |
| Hot traffic (proposal follow-up) | Short (hero + proof + CTA) | Just needs the close |
| Service page (SEO) | Medium-long | Needs to rank AND convert |

---

## What to Measure

These are the only metrics that matter for a landing page:

1. **Bounce rate** — does the hero hook them or lose them? (Target: < 60%)
2. **Time on page** — are they reading? (Target: > 90 seconds)
3. **CTA click rate** — does the page create desire? (Target: > 3%)
4. **Conversion rate** — do clicks become booked calls/leads? (Target: > 20% of CTA clicks)

If bounce rate is high: fix the hero.
If time on page is low: fix the problem/solution section.
If CTA clicks are low: fix the offer.
If conversion rate is low: fix the booking page friction.
