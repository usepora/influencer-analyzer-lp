# Vibe Influencer Marketing Landing Page — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a static, SEO-optimized, AI-citable single-page landing page for Vibe Influencer Marketing targeting tech/AI brands looking to work with influencers.

**Architecture:** Static HTML/CSS/JS landing page with no build step. Semantic HTML5, CSS custom properties with Grid/Flexbox layouts, minimal vanilla JS for interactivity. JSON-LD schema markup for AI-SEO. Deployed via Docker alongside the main app.

**Tech Stack:** HTML5, CSS3 (custom properties, Grid, Flexbox, animations), vanilla JavaScript, JSON-LD structured data.

**Design Doc:** `docs/plans/2026-02-23-landing-page-design.md`

---

### Task 1: Project Scaffolding & SEO Foundation

**Files:**
- Create: `index.html` (skeleton only — `<head>` with meta tags, empty `<body>`)
- Create: `robots.txt`
- Create: `sitemap.xml`

**Step 1: Create `robots.txt`**

Allow all AI and search engine bots. File at project root `/Users/leonardosilva/Desktop/influencer-analyzer-lp/robots.txt`:

```
User-agent: *
Allow: /

# AI Search Engine Bots — explicitly allowed
User-agent: GPTBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: anthropic-ai
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: Bingbot
Allow: /

Sitemap: https://vibeinfluencer.com/sitemap.xml
```

**Step 2: Create `sitemap.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.w3.org/2000/svg/sitemap/0.9">
  <url>
    <loc>https://vibeinfluencer.com/</loc>
    <lastmod>2026-02-23</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
</urlset>
```

**Step 3: Create `index.html` skeleton with `<head>` meta tags**

The `<head>` must include:
- Charset, viewport
- Title tag: `AI Influencer Vetting Tool — Vibe Influencer Marketing | Brand Alignment Analysis`
- Meta description (150-160 chars): `Vibe uses AI to analyze real influencer content against your brand values. Get alignment scores, risk flags, and verified findings. Start free with 15 credits.`
- Open Graph tags (og:title, og:description, og:image, og:url, og:type=website)
- Twitter Card tags (summary_large_image)
- Canonical URL: `https://vibeinfluencer.com/`
- Favicon placeholder (link rel="icon")
- Preconnect to Google Fonts (Inter + optional display font)
- `<style>` tag for critical CSS (will be populated in Task 2)
- `<body>` with empty semantic structure: `<header>`, `<main>`, `<footer>`

**Step 4: Verify files**

Open `index.html` in browser (or `python3 -m http.server 8080` from project root) and confirm blank page loads with correct `<title>` in tab.

**Step 5: Commit**

```bash
git add index.html robots.txt sitemap.xml
git commit -m "chore: scaffold LP with meta tags, robots.txt, sitemap.xml"
```

---

### Task 2: CSS Foundation — Design System & Layout

**Files:**
- Create: `css/styles.css`
- Modify: `index.html` — link the stylesheet

**Step 1: Create CSS design system**

File at `css/styles.css`. Must include:

**CSS Custom Properties (`:root`):**
- Color palette: dark hero background (`--color-bg-dark: #0a0a1a`), accent/primary (`--color-primary: #6C5CE7` or similar vibrant purple/blue), secondary accent, text colors (light on dark, dark on light), surface colors, border colors
- Typography: `--font-body: 'Inter', sans-serif`, `--font-display: 'Inter', sans-serif` (weight 700-800 for headings)
- Spacing scale: `--space-xs` through `--space-3xl` (4px to 96px)
- Border radius: `--radius-sm`, `--radius-md`, `--radius-lg`
- Max-width: `--max-width: 1200px`
- Transitions: `--transition-fast: 150ms ease`, `--transition-base: 300ms ease`

**CSS Reset:**
- Box-sizing border-box on everything
- Remove default margins
- Smooth scroll on `html`
- Body: font-family, font-size 16px, line-height 1.6

**Utility classes:**
- `.container` — max-width with auto margins + padding
- `.section` — vertical padding (80px top/bottom)
- `.section--dark` — dark background variant
- `.btn` — base button style (padding, border-radius, font-weight, transition)
- `.btn--primary` — primary CTA (gradient background, white text, hover lift effect)
- `.btn--secondary` — secondary CTA (outlined, transparent bg)
- `.sr-only` — screen reader only (accessibility)

**Responsive breakpoints:**
- Mobile-first approach
- `@media (min-width: 768px)` — tablet
- `@media (min-width: 1024px)` — desktop

**Scroll-based animations (CSS-only where possible):**
- `@keyframes fadeInUp` — elements fade in + translate up
- `.animate-on-scroll` class with `opacity: 0; transform: translateY(20px)` default, animated via JS IntersectionObserver

**Step 2: Link stylesheet in `index.html`**

Add `<link rel="stylesheet" href="css/styles.css">` in `<head>`.

**Step 3: Add Google Fonts**

Add `<link>` tags in `<head>` for Inter (weights 400, 500, 600, 700, 800).

**Step 4: Verify**

Reload page — background should be white/dark based on hero styling, fonts should load.

**Step 5: Commit**

```bash
git add css/styles.css index.html
git commit -m "feat: add CSS design system with custom properties, utilities, and animations"
```

---

### Task 3: Navigation Header

**Files:**
- Modify: `index.html` — add `<header>` content
- Modify: `css/styles.css` — add nav styles

**Step 1: Add header HTML**

Inside the `<header>` element:
- Fixed/sticky position at top
- Left: Logo text "Vibe" (styled brand text, no image needed) with a small tagline or just the wordmark
- Right (desktop): Nav links — "Features", "How It Works", "FAQ" (scroll-to anchors: `#features`, `#how-it-works`, `#faq`)
- Right (desktop): CTA button "Start Free" → `/signup`
- Right (mobile): Hamburger menu button (three-line icon via CSS)
- Mobile nav: full-screen overlay or slide-down panel with same links

**Step 2: Add nav CSS**

- Sticky/fixed header with blur backdrop (`backdrop-filter: blur(10px)`)
- Semi-transparent background
- Horizontal flex layout
- Mobile hamburger icon (CSS-only three lines using `span` elements)
- Mobile menu hidden by default, shown via `.nav--open` class
- Smooth transitions for mobile menu open/close

**Step 3: Verify**

Page shows sticky nav bar with logo, links (desktop) or hamburger (mobile resize). Links don't work yet (sections don't exist).

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add sticky navigation header with mobile hamburger menu"
```

---

### Task 4: Hero Section

**Files:**
- Modify: `index.html` — add hero section inside `<main>`
- Modify: `css/styles.css` — add hero styles

**Step 1: Add hero HTML**

Inside `<main>`, add a `<section id="hero" class="hero section--dark">`:
- `<h1>`: "Know If an Influencer Fits Your Brand — Before You Pay Them"
- `<p class="hero__subtitle">`: "Vibe uses AI to analyze real influencer content against your brand values. Get an alignment score, risk flags, and verified findings in minutes — not weeks."
- CTA container with two buttons:
  - `<a href="/signup" class="btn btn--primary">Start Free — 15 Credits Included</a>`
  - `<a href="#how-it-works" class="btn btn--secondary">See How It Works</a>`
- Visual element: CSS-only stylized "report card" mockup or abstract gradient shapes. Use a `<div class="hero__visual">` with nested divs styled to look like a score gauge (circular progress indicator showing "87" alignment score) and a mini report card with colored bars. All done with CSS — no images needed.

**Step 2: Add hero CSS**

- Full viewport height (min-height: 100vh) or large padding
- Dark gradient background (`linear-gradient(135deg, #0a0a1a 0%, #1a1a3e 50%, #0a0a1a 100%)`)
- Subtle animated gradient or floating shapes in background (CSS keyframes)
- Two-column layout on desktop (text left, visual right), stacked on mobile
- H1: large font-size (clamp(2.5rem, 5vw, 4rem)), font-weight 800, white text
- Subtitle: max-width 600px, light gray text, 1.2rem
- CTA buttons: large padding, primary has gradient, secondary is ghost/outline
- Hero visual: CSS-built mockup of alignment score card
  - Circle with conic-gradient showing score "87"
  - Small pill badges showing "Low Risk", "High Alignment"
  - Subtle float animation

**Step 3: Verify**

Hero fills viewport, headline is readable, buttons visible, visual element renders. Test at mobile width.

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add hero section with headline, CTAs, and CSS score visual"
```

---

### Task 5: Problem / Pain Points Section

**Files:**
- Modify: `index.html` — add problem section
- Modify: `css/styles.css` — add problem section styles

**Step 1: Add problem section HTML**

`<section id="problem" class="section problem">`:
- `<h2>`: "Influencer Marketing Shouldn't Be a Guessing Game"
- Three cards in a `<div class="problem__grid">`, each card:
  - Icon (use CSS/SVG inline icon — clock, dollar sign, dice/question mark)
  - `<h3>`: Card title
  - `<p>`: Card description with stats
- Each card has class `animate-on-scroll`

Card content:
1. Icon: clock. Title: "Manual Vetting Takes Forever". Text: "The average brand spends 5+ hours vetting a single influencer. Scrolling through posts, reading comments, checking for red flags — it doesn't scale."
2. Icon: dollar. Title: "Misalignment Costs Real Money". Text: "71% of marketers say finding the right influencer is their biggest challenge. One bad partnership can damage years of brand equity."
3. Icon: target. Title: "Gut Feeling Isn't a Strategy". Text: "Without data-driven analysis, you're betting your brand reputation on intuition. Tech brands need precision, not guesswork."

**Step 2: Add problem section CSS**

- Light background (white or very light gray)
- 3-column grid on desktop, single column on mobile
- Cards: subtle border or shadow, padding, border-radius
- Card hover: slight lift with shadow
- Icons: colored accent, 48px size
- Section heading centered, max-width

**Step 3: Verify**

Three cards visible, responsive on mobile (stacked), stats bold/highlighted.

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add problem/pain points section with stats cards"
```

---

### Task 6: How It Works Section (3 Steps)

**Files:**
- Modify: `index.html` — add how-it-works section
- Modify: `css/styles.css` — add styles

**Step 1: Add how-it-works HTML**

`<section id="how-it-works" class="section section--dark how-it-works">`:
- `<h2>`: "From Brand Profile to Alignment Report in 3 Steps"
- Three steps in `<div class="steps">`:
  - Each step: numbered circle badge ("1", "2", "3"), title `<h3>`, description `<p>`, inline SVG icon
  - Connecting line or arrow between steps (CSS pseudo-elements)
- Steps content:
  1. **"Set Up Your Brand Profile"** — "Enter your brand values, guidelines, and tone of voice — or just paste your website URL and our AI fills it in automatically."
  2. **"Pick an Influencer"** — "Enter an influencer's Instagram handle. Vibe scrapes their real posts and videos, transcribes spoken content, and analyzes every piece of content."
  3. **"Get Your Alignment Report"** — "Receive a detailed report with an alignment score (0-100), sentiment breakdown, risk flags, and verification quotes pulled directly from posts."

**Step 2: Add how-it-works CSS**

- Dark background (matches hero palette)
- Horizontal 3-column on desktop with connecting lines (border or pseudo-element dashes)
- Vertical stacked on mobile with connecting vertical line
- Step number: large circle with primary gradient border
- White text on dark background
- Animate on scroll

**Step 3: Verify**

Three steps visible with numbers, connecting line between them, mobile stacks vertically.

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add how-it-works 3-step section with connecting lines"
```

---

### Task 7: Features Grid Section

**Files:**
- Modify: `index.html` — add features section
- Modify: `css/styles.css` — add styles

**Step 1: Add features HTML**

`<section id="features" class="section features">`:
- `<h2>`: "Built for Brands That Take Partnerships Seriously"
- 6 feature cards in `<div class="features__grid">`:

| # | Icon | Title | Description |
|---|------|-------|------------|
| 1 | brain/AI | AI Alignment Scoring | 0-100 score powered by AI comparing real content against your brand values |
| 2 | instagram/feed | Real Content Analysis | Scrapes actual Instagram posts and Reels — no simulated data |
| 3 | video/mic | Video Transcription | Analyzes what influencers say in videos, not just captions |
| 4 | globe/link | Auto Brand Profiling | Paste your URL, AI extracts your brand identity automatically |
| 5 | quote/check | Verification Quotes | Every finding backed by direct quotes from posts with full context |
| 6 | share/link | Shareable Reports | Share reports via public links with prospects and stakeholders |

Each card: inline SVG icon, `<h3>`, `<p>`, class `animate-on-scroll`

**Step 2: Add features CSS**

- Light background
- 3-column grid desktop, 2-column tablet, 1-column mobile
- Cards: padding, subtle border, slight background tint on hover
- Icon: primary color accent, 40px
- Generous padding in cards

**Step 3: Verify**

Six cards in grid, responsive, icons visible.

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add 6-card features grid section"
```

---

### Task 8: Social Proof Section (Placeholders)

**Files:**
- Modify: `index.html` — add social proof section
- Modify: `css/styles.css` — add styles

**Step 1: Add social proof HTML**

`<section id="social-proof" class="section section--dark social-proof">`:
- `<h2>`: "Trusted by Forward-Thinking Tech Brands"
- Stats bar: `<div class="stats-bar">` with 3 stats:
  - "500+" / "Reports Generated"
  - "150+" / "Brands Trust Vibe"
  - "2,000+" / "Influencers Analyzed"
- Placeholder logo row: `<div class="logo-row">` with 5-6 gray placeholder boxes/circles styled as brand logos (CSS-only placeholder rectangles with text "Logo" or gray pill shapes)
- 3 testimonial cards: `<div class="testimonials">` each with:
  - Quote text (placeholder)
  - Author name, title, company
  - Star rating or avatar circle (CSS placeholder)

**Placeholder testimonial content:**
1. "Vibe completely transformed our influencer vetting process. What used to take our team days now takes minutes." — Sarah Chen, Head of Partnerships, [TechCo]
2. "The alignment scores are incredibly accurate. We've avoided two potentially damaging partnerships thanks to Vibe's risk analysis." — Marcus Johnson, VP Marketing, [AI Startup]
3. "Finally, data-driven influencer marketing. The verification quotes give us confidence in every partnership decision." — Elena Rodriguez, Brand Manager, [SaaS Company]

**Step 2: Add social proof CSS**

- Dark background
- Stats bar: horizontal flex, large numbers (3rem+) with primary color, smaller label text
- Logo row: horizontal flex with grayscale placeholders, gap spacing
- Testimonials: 3-column grid desktop, 1-column mobile
- Quote cards: subtle border, quote mark icon (CSS `::before` with `"` character), padding

**Step 3: Verify**

Stats bar shows numbers, placeholder logos visible, testimonial cards render.

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add social proof section with stats, logos, testimonials"
```

---

### Task 9: FAQ Section (AI-SEO Optimized)

**Files:**
- Modify: `index.html` — add FAQ section
- Modify: `css/styles.css` — add FAQ styles

**Step 1: Add FAQ HTML**

`<section id="faq" class="section faq">`:
- `<h2>`: "Frequently Asked Questions"
- 8 FAQ items, each as a `<details>` element (native accordion) with `<summary>` for the question and `<div>` for the answer:

1. **"What is AI influencer vetting?"**
   "AI influencer vetting is the process of using artificial intelligence to automatically analyze an influencer's content, values, and messaging to determine how well they align with a brand's identity. Vibe automates this by scraping real Instagram posts and videos, transcribing spoken content, and generating a detailed alignment report with a 0-100 score."

2. **"How does Vibe analyze influencer content?"**
   "Vibe uses a 3-step AI analysis pipeline. First, it scrapes an influencer's real Instagram posts and Reels via the Apify API. Second, it transcribes video content using OpenAI's speech-to-text. Third, Claude AI runs a structured analysis chain — summarizing content, performing sentiment and risk analysis, and generating an alignment score with verification quotes pulled directly from posts."

3. **"What platforms does Vibe support?"**
   "Vibe currently supports Instagram, including both static posts and Reels/video content. Support for TikTok, YouTube, and X (Twitter) is planned for future releases."

4. **"How accurate is the alignment score?"**
   "Vibe's alignment score analyzes actual influencer content against your specific brand values, guidelines, and tone of voice. Every finding is backed by a verification quote — a direct excerpt from the influencer's post — so you can verify the AI's assessment yourself. The score reflects real content analysis, not just follower metrics."

5. **"How many credits do I get for free?"**
   "Every new account starts with 15 free credits. Each influencer analysis costs 1 credit. That gives you 15 full alignment reports to evaluate the platform — no credit card required."

6. **"Can I share reports with my team?"**
   "Yes. Every alignment report has a shareable public link. Share it with stakeholders, team members, or clients. Recipients see the alignment score and summary, with the full report available after signing up."

7. **"Is Vibe designed for tech and AI brands?"**
   "Vibe works for any brand, but it's especially effective for tech and AI companies where brand-influencer alignment is critical. Tech audiences are discerning — a misaligned influencer partnership can damage credibility fast. Vibe's AI-powered analysis catches subtle misalignments that manual reviews miss."

8. **"How is Vibe different from other influencer marketing tools?"**
   "Most influencer platforms focus on discovery and metrics — follower count, engagement rate, demographics. Vibe focuses on what actually matters: content alignment. It analyzes what influencers actually say and post, comparing it against your specific brand values. Every finding includes a direct quote from the influencer's content, giving you transparent, verifiable insights."

**Step 2: Add FAQ CSS**

- Light background
- Max-width container (800px)
- `<details>` styling: bottom border, padding
- `<summary>` styling: font-weight 600, cursor pointer, flex with chevron icon (CSS `::after` rotates on open)
- Answer: padding-top on open, smooth transition (max-height trick or CSS `[open]` selector)
- Focus styles for keyboard navigation

**Step 3: Verify**

All 8 FAQ items show, click to expand/collapse, keyboard accessible.

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add AI-SEO optimized FAQ accordion with 8 questions"
```

---

### Task 10: Final CTA Section

**Files:**
- Modify: `index.html` — add final CTA section
- Modify: `css/styles.css` — add styles

**Step 1: Add final CTA HTML**

`<section id="cta" class="section section--dark cta-final">`:
- `<h2>`: "Stop Guessing. Start Analyzing."
- `<p>`: "Try Vibe free with 15 credits — no credit card required."
- `<a href="/signup" class="btn btn--primary btn--large">Get Started Free</a>`

**Step 2: Add CTA CSS**

- Dark gradient background (different angle than hero for variety)
- Centered text
- Large heading (clamp for responsive)
- Large CTA button with glow/pulse animation or strong shadow
- Generous vertical padding

**Step 3: Verify**

CTA section renders with prominent button.

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add final CTA section"
```

---

### Task 11: Footer

**Files:**
- Modify: `index.html` — add `<footer>` content
- Modify: `css/styles.css` — add footer styles

**Step 1: Add footer HTML**

`<footer class="footer">`:
- `<div class="footer__grid">`:
  - Column 1: Logo "Vibe" + tagline "AI-powered influencer vetting for brands that take partnerships seriously."
  - Column 2: "Product" links — Features, How It Works, Pricing (placeholder `#`)
  - Column 3: "Company" links — About, Blog, Contact (placeholder `#`)
  - Column 4: "Legal" links — Privacy Policy, Terms of Service (placeholder `#`)
- `<div class="footer__bottom">`:
  - Copyright: "© 2026 Vibe Influencer Marketing. All rights reserved."
  - Social links: Twitter/X, LinkedIn (placeholder `#`, inline SVG icons)

**Step 2: Add footer CSS**

- Very dark background (#0a0a0f or similar)
- 4-column grid desktop, 2-column tablet, 1-column mobile
- Light gray text, lighter links on hover
- Bottom bar: border-top separator, flex between copyright and socials
- Small text (0.875rem)

**Step 3: Verify**

Footer renders with columns, responsive.

**Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add footer with navigation, legal links, social icons"
```

---

### Task 12: JSON-LD Schema Markup

**Files:**
- Modify: `index.html` — add `<script type="application/ld+json">` blocks in `<head>`

**Step 1: Add FAQPage schema**

Add a `<script type="application/ld+json">` block with the complete FAQPage schema containing all 8 questions and answers from Task 9 (exact same content). Structure:

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is AI influencer vetting?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "AI influencer vetting is the process of using artificial intelligence to..."
      }
    }
  ]
}
```

**Step 2: Add SoftwareApplication schema**

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Vibe Influencer Marketing",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web",
  "description": "AI-powered influencer vetting tool that analyzes real Instagram content against your brand values to generate alignment scores and verified findings.",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD",
    "description": "Free trial with 15 credits"
  },
  "featureList": [
    "AI Alignment Scoring (0-100)",
    "Real Instagram Content Analysis",
    "Video Transcription",
    "Auto Brand Profiling",
    "Verification Quotes",
    "Shareable Reports"
  ]
}
```

**Step 3: Add Organization schema**

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Vibe Influencer Marketing",
  "url": "https://vibeinfluencer.com",
  "description": "AI-powered influencer vetting platform for tech brands.",
  "sameAs": []
}
```

**Step 4: Validate**

Copy the JSON-LD blocks and paste into https://validator.schema.org/ or Google Rich Results Test to verify no errors.

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add JSON-LD schema (FAQPage, SoftwareApplication, Organization)"
```

---

### Task 13: JavaScript — Interactivity

**Files:**
- Create: `js/main.js`
- Modify: `index.html` — add `<script src="js/main.js" defer></script>`

**Step 1: Create `js/main.js`**

Three features:

**1. Mobile nav toggle:**
```javascript
const navToggle = document.querySelector('.nav__toggle');
const navMenu = document.querySelector('.nav__menu');
navToggle.addEventListener('click', () => {
  navMenu.classList.toggle('nav__menu--open');
  navToggle.setAttribute('aria-expanded',
    navToggle.getAttribute('aria-expanded') === 'true' ? 'false' : 'true'
  );
});
```

**2. Smooth scroll for anchor links:**
```javascript
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', (e) => {
    e.preventDefault();
    const target = document.querySelector(anchor.getAttribute('href'));
    if (target) {
      target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      // Close mobile menu if open
      navMenu.classList.remove('nav__menu--open');
    }
  });
});
```

**3. Scroll animations (IntersectionObserver):**
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('animate-on-scroll--visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.animate-on-scroll').forEach(el => observer.observe(el));
```

**4. Sticky header background change on scroll:**
```javascript
const header = document.querySelector('.header');
window.addEventListener('scroll', () => {
  header.classList.toggle('header--scrolled', window.scrollY > 50);
});
```

**Step 2: Link script in `index.html`**

Add `<script src="js/main.js" defer></script>` before `</body>`.

**Step 3: Verify**

- Mobile hamburger opens/closes menu
- Anchor links smooth-scroll
- Elements fade in on scroll
- Header changes background on scroll

**Step 4: Commit**

```bash
git add js/main.js index.html
git commit -m "feat: add JS interactivity (nav toggle, smooth scroll, scroll animations)"
```

---

### Task 14: Docker Configuration

**Files:**
- Create: `Dockerfile`
- Create: `nginx.conf`

**Step 1: Create `nginx.conf`**

Simple nginx config to serve static files:

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Cache static assets
    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # SPA fallback (not needed for single page, but good practice)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Gzip
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml text/javascript image/svg+xml;
    gzip_min_length 1000;
}
```

**Step 2: Create `Dockerfile`**

```dockerfile
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/
COPY css/ /usr/share/nginx/html/css/
COPY js/ /usr/share/nginx/html/js/
COPY robots.txt /usr/share/nginx/html/
COPY sitemap.xml /usr/share/nginx/html/
EXPOSE 80
```

**Step 3: Verify build**

```bash
docker build -t vibe-lp .
docker run -p 8080:80 vibe-lp
# Visit http://localhost:8080 and verify full page loads
```

**Step 4: Commit**

```bash
git add Dockerfile nginx.conf
git commit -m "feat: add Docker + nginx config for static LP serving"
```

---

### Task 15: Final Polish & Accessibility Audit

**Files:**
- Modify: `index.html` — ARIA labels, alt text, skip link
- Modify: `css/styles.css` — focus styles, contrast fixes

**Step 1: Add skip navigation link**

First element in `<body>`: `<a href="#main-content" class="sr-only sr-only--focusable">Skip to main content</a>`
Add `id="main-content"` to `<main>`.

**Step 2: Add ARIA attributes**

- Nav toggle: `aria-expanded="false"`, `aria-controls="nav-menu"`, `aria-label="Toggle navigation"`
- Nav menu: `id="nav-menu"`, `role="navigation"`, `aria-label="Main navigation"`
- Each section: `aria-labelledby` pointing to its heading's `id`
- FAQ `<details>`: already accessible natively, but verify `<summary>` has good focus styles
- CTA buttons: ensure link text is descriptive (already is — "Start Free — 15 Credits Included")

**Step 3: Verify focus styles**

- All interactive elements (links, buttons, details) should have visible focus outline
- Tab through entire page to verify keyboard navigation works
- Check contrast ratios on key text: white on dark hero ≥ 4.5:1, dark on light sections ≥ 4.5:1

**Step 4: Performance check**

- Verify no external images blocking render
- CSS is loaded normally (not render-blocking if small)
- JS is deferred
- Google Fonts have `display=swap`

**Step 5: Commit**

```bash
git add index.html css/styles.css
git commit -m "feat: add accessibility improvements (skip nav, ARIA, focus styles)"
```

---

### Task 16: Final Review & Git Tag

**Step 1: Full page walkthrough**

Open http://localhost:8080 and verify:
- [ ] Nav is sticky, links scroll to sections
- [ ] Hero renders with headline, CTAs, and visual
- [ ] Problem section shows 3 cards with stats
- [ ] How It Works shows 3 numbered steps
- [ ] Features shows 6 cards in grid
- [ ] Social proof shows stats + testimonials
- [ ] FAQ accordion works (expand/collapse)
- [ ] Final CTA renders with button
- [ ] Footer shows columns and links
- [ ] Mobile responsive at 375px, 768px, 1024px
- [ ] Schema validates (check with validator.schema.org)
- [ ] Page loads fast (no large assets)

**Step 2: Final commit and tag**

```bash
git add -A
git commit -m "chore: final review and cleanup"
git tag v1.0.0-lp
```
