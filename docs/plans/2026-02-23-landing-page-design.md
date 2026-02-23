# Vibe Influencer Marketing — Landing Page Design

**Date:** 2026-02-23
**Status:** Approved
**Target Audience:** Tech (including AI) brands looking to work with influencers
**Approach:** Problem-Agitation-Solution (PAS) with product visuals and data

---

## Overview

Single-page static landing page (HTML/CSS/JS) for Vibe Influencer Marketing — an AI-powered SaaS that automates influencer vetting by analyzing real Instagram content against brand values. Hosted on the same server as the main app via Docker.

**Primary CTA:** Sign up for free trial (15 credits) → `/signup`

---

## Target Keywords

- Primary: "AI influencer vetting tool"
- Secondary: "influencer brand alignment analysis", "influencer marketing for tech brands"
- Long-tail: "AI influencer marketing platform", "influencer content analysis tool", "AI-powered influencer vetting for tech brands"

---

## Page Sections

### 1. Hero

- **Headline:** "Know If an Influencer Fits Your Brand — Before You Pay Them"
- **Subheadline:** "Vibe uses AI to analyze real influencer content against your brand values. Get an alignment score, risk flags, and verified findings in minutes — not weeks."
- **Primary CTA:** "Start Free — 15 Credits Included" → `/signup`
- **Secondary CTA:** "See How It Works" → scrolls to Section 3
- **Visual:** Abstract/stylized illustration of an alignment report with a score gauge

### 2. Problem / Pain Points

**Headline:** "Influencer Marketing Shouldn't Be a Guessing Game"

Three cards:

1. **"Manual Vetting Takes Forever"** — "The average brand spends 5+ hours vetting a single influencer. Scrolling through posts, reading comments, checking for red flags — it doesn't scale."
2. **"Misalignment Costs Real Money"** — "71% of marketers say finding the right influencer is their biggest challenge. One bad partnership can damage years of brand equity."
3. **"Gut Feeling Isn't a Strategy"** — "Without data-driven analysis, you're betting your brand reputation on intuition. Tech brands need precision, not guesswork."

### 3. How It Works (3 Steps)

**Headline:** "From Brand Profile to Alignment Report in 3 Steps"

1. **Set Up Your Brand Profile** — "Enter your brand values, guidelines, and tone of voice — or just paste your website URL and our AI fills it in automatically."
2. **Pick an Influencer** — "Enter an influencer's Instagram handle. Vibe scrapes their real posts and videos, transcribes spoken content, and analyzes every piece of content."
3. **Get Your Alignment Report** — "Receive a detailed report with an alignment score (0-100), sentiment breakdown, risk flags, and verification quotes pulled directly from posts."

### 4. Key Features Grid

**Headline:** "Built for Brands That Take Partnerships Seriously"

| Feature | Description |
|---------|------------|
| AI Alignment Scoring | 0-100 score powered by Claude AI comparing real content against your brand values |
| Real Content Analysis | Scrapes actual Instagram posts and Reels — no simulated data |
| Video Transcription | Analyzes what influencers say in videos, not just captions |
| Auto Brand Profiling | Paste your URL, AI extracts your brand identity automatically |
| Verification Quotes | Every finding backed by direct quotes from posts with full context |
| Shareable Reports | Share reports via public links with prospects and stakeholders |

### 5. Social Proof (Placeholders)

**Headline:** "Trusted by Forward-Thinking Tech Brands"

- 3 placeholder testimonial cards
- Row of placeholder brand logos
- Stats bar: "500+ Reports Generated | 150+ Brands | 2,000+ Influencers Analyzed"

### 6. FAQ (AI-SEO Optimized)

**Headline:** "Frequently Asked Questions"

Doubles as FAQPage schema:

1. "What is AI influencer vetting?"
2. "How does Vibe analyze influencer content?"
3. "What platforms does Vibe support?"
4. "How accurate is the alignment score?"
5. "How many credits do I get for free?"
6. "Can I share reports with my team?"
7. "Is Vibe designed for tech and AI brands?"
8. "How is Vibe different from other influencer marketing tools?"

### 7. Final CTA

- **Headline:** "Stop Guessing. Start Analyzing."
- **Subheadline:** "Try Vibe free with 15 credits — no credit card required."
- **CTA:** "Get Started Free" → `/signup`

### 8. Footer

- Logo + tagline
- Navigation links
- Legal links (Privacy, Terms — placeholder)
- Social links (placeholder)
- Copyright

---

## SEO & AI-SEO Implementation

### Schema Markup (JSON-LD)
- **FAQPage** — FAQ section (8 questions)
- **SoftwareApplication** — Product details (name, category, offers)
- **Organization** — Brand entity (name, URL, logo)

### Meta Tags
- Title tag with primary keyword
- Meta description (150-160 chars)
- Open Graph tags (title, description, image, URL, type)
- Twitter Card tags (summary_large_image)

### AI Bot Access
- robots.txt allowing: GPTBot, ChatGPT-User, PerplexityBot, ClaudeBot, anthropic-ai, Google-Extended, Bingbot
- sitemap.xml

### Content Optimization (Princeton GEO Methods)
- Statistics with sources (+37% AI visibility)
- Authoritative tone (+25%)
- Answer-first structure in every section
- FAQ blocks for direct Q&A extraction
- Clear H1 > H2 > H3 hierarchy
- 40-60 word answer passages for optimal snippet extraction

---

## Technical Stack

- **Static HTML5** — Semantic elements (header, main, section, footer)
- **CSS** — Custom properties, modern layouts (Grid/Flexbox), animations
- **JavaScript** — Minimal: smooth scroll, mobile menu, FAQ accordion
- **No build step** — Plain files served directly
- **Docker** — Containerized alongside main app
- **Performance** — Inline critical CSS, lazy-load images, minimal JS

---

## Design Style

- Fresh modern SaaS aesthetic
- Dark/gradient hero transitioning to light sections
- Generous whitespace
- Subtle animations on scroll
- Mobile-first responsive design
- Accessibility: ARIA labels, alt text, keyboard navigation, 4.5:1 contrast ratio
