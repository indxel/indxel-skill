# SEO Best Practices — What Actually Matters

This is the foundational SEO knowledge base. These are the rules and patterns
that matter for ranking in 2026, both in traditional search and in AI-generated
answers (GEO — Generative Engine Optimization).

---

## Critical SEO Rules (Must Fix)

These issues will actively hurt rankings. They must block a deploy.

### 1. Accidental noindex in Production

The single most destructive SEO bug. A `noindex` directive on a production page
removes it from Google entirely. Often caused by:
- A staging `robots` meta tag leaking to prod
- A layout component that applies `noindex` globally
- Environment-based logic that fails to detect production

**What to check:**
- `<meta name="robots" content="noindex">` must NOT exist on public pages
- The `robots` field in `createMetadata()` should only use `noindex: true` on
  authenticated/private pages (dashboard, settings, admin)
- Check `robots.txt` for `Disallow: /` on production builds

### 2. Missing or Duplicate Titles

Every page needs a unique `<title>`. This is the #1 signal Google uses to
understand what a page is about.

**Rules:**
- Exactly one `<title>` per page (not zero, not two)
- Length: 30-60 characters (Google truncates at ~60)
- Put the primary keyword near the beginning
- Each page must have a DIFFERENT title — duplicate titles signal thin content
- The title template (`%s | SiteName`) should only add the brand suffix once

**Common dev mistakes:**
- Layout AND page both setting title → double template
- Dynamic pages returning the same title for every slug
- Title is the site name only, no page-specific content

### 3. Missing Canonical URL

Without a canonical, Google guesses which URL version is authoritative. This
leads to:
- Duplicate content issues (www vs non-www, trailing slash vs no slash)
- Query parameter pollution (?utm_source, ?ref)
- Paginated content confusion

**Rules:**
- Every indexable page must have `<link rel="canonical" href="...">`
- The canonical must be an absolute URL (https://..., not /page)
- The canonical must match the URL Google should index
- `createMetadata()` handles this automatically via `siteUrl + path`

### 4. Soft 404s

A page that returns HTTP 200 but shows error content ("Page not found",
empty state, or a spinner that never resolves). Google will eventually
detect and demote these.

**What to check:**
- If an API/CMS returns 404, the page must return HTTP 404 (not 200)
- Dynamic routes (`/blog/[slug]`) must call `notFound()` for missing slugs
- Never render a "Not Found" UI component while returning 200 status

### 5. Broken Internal Links

Links to pages that return 404 waste crawl budget and break link equity flow.

**What to check:**
- All internal `<a href>` should resolve to 200 status
- No redirect chains (A → B → C; should be A → C directly)
- Links to deleted pages must be removed or redirected

---

## Important SEO Rules (Should Fix)

These impact ranking quality but aren't catastrophic.

### 6. Meta Description

Google uses this in search snippets. A missing description means Google
generates its own (often poorly).

**Rules:**
- Length: 120-160 characters (Google truncates at ~160)
- Must be unique per page (no duplicates across the site)
- Should contain the primary keyword naturally
- Should be a compelling summary that drives clicks
- Avoid generic descriptions ("Welcome to our site")

### 7. Open Graph Image

Controls how your page looks when shared on social media, Slack, Discord,
and in AI chat previews.

**Rules:**
- Recommended size: 1200x630 pixels
- Must be an absolute URL
- Every public page should have one (use `defaultOGImage` as fallback)
- Alt text should be set on the OG image
- File size: < 1MB (ideally < 300KB)

### 8. Heading Hierarchy

Search engines and AI agents use heading structure to understand page
organization. A broken hierarchy confuses them.

**Rules:**
- Exactly one `<h1>` per page — this is the main topic signal
- `<h2>` sections should be direct subtopics of `<h1>`
- Never skip levels: H2 → H4 is wrong (must go H2 → H3 → H4)
- Don't use heading tags for styling — use CSS instead
- Heading text should be descriptive (not "Section 1" or "Click here")

### 9. Image Alt Text

Alt text serves accessibility AND SEO. Google Image Search drives
significant traffic for many sites.

**Rules:**
- Every `<img>` must have an `alt` attribute
- Alt text should describe the image content, not stuff keywords
- Decorative images: use `alt=""` (empty, not missing)
- Avoid "image of..." or "photo of..." prefix — just describe it
- Length: 5-15 words that add context

### 10. Structured Data (JSON-LD)

Structured data feeds Google's Knowledge Graph and enables rich results
(stars, FAQs, breadcrumbs, product info in search).

**Rules:**
- Use JSON-LD format (not Microdata or RDFa)
- Must be valid JSON and valid Schema.org
- Use specific types (not just `WebPage` for everything)
- Required fields must be present (see type-specific rules below)
- Test with Google's Rich Results Test

---

## Structured Data — Which Type for Which Page

| Page Type | Required Schema | Key Fields |
|-----------|----------------|------------|
| Homepage | `Organization` + `WebSite` | name, url, logo, sameAs, searchUrl |
| Blog post | `Article` | headline, datePublished, author, image |
| Product page | `Product` | name, price, currency, availability, image |
| FAQ section | `FAQPage` | questions array with Q&A pairs |
| Tutorial/guide | `HowTo` | name, steps with position/name/text |
| Pricing page | `SoftwareApplication` or `Product` | name, offers with price |
| About page | `Organization` | name, url, logo, sameAs, description |
| Author page | `Person` + `ProfilePage` | name, url, sameAs, jobTitle |
| Category page | `CollectionPage` | name, description |
| Deep pages | `BreadcrumbList` | items with name and URL |

### The @graph Pattern (Best Practice 2026)

Instead of multiple separate JSON-LD blocks, use a single `@graph` array
that connects all entities on the page:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#org",
      "name": "Example Corp",
      "url": "https://example.com",
      "logo": "https://example.com/logo.png",
      "sameAs": [
        "https://www.linkedin.com/company/example",
        "https://twitter.com/example",
        "https://github.com/example"
      ]
    },
    {
      "@type": "WebSite",
      "@id": "https://example.com/#website",
      "url": "https://example.com",
      "name": "Example",
      "publisher": { "@id": "https://example.com/#org" }
    },
    {
      "@type": "WebPage",
      "@id": "https://example.com/pricing",
      "url": "https://example.com/pricing",
      "name": "Pricing",
      "isPartOf": { "@id": "https://example.com/#website" }
    }
  ]
}
```

**Why this matters:** AI agents and Google traverse the graph to understand
entity relationships. Separate blocks force them to guess connections.
The `@id` + `@graph` pattern makes relationships explicit.

### The sameAs Property

`sameAs` links your entity to the global Knowledge Graph (Wikipedia, Wikidata,
LinkedIn, Crunchbase). This is the strongest signal for Entity Authority.

**Rules:**
- `Organization` type MUST have `sameAs` with at least 2-3 authoritative links
- `Person` type (authors) SHOULD have `sameAs` linking to professional profiles
- Accepted sources: LinkedIn, Wikipedia, Wikidata, Crunchbase, GitHub, Twitter/X
- Do NOT link to random/obscure profiles — only authoritative sources

---

## GEO — Generative Engine Optimization

In 2026, search is no longer just "ten blue links." AI models (Google AI
Overviews, Perplexity, ChatGPT Search, Claude) synthesize answers from
multiple sources. To be cited, your content needs to be machine-optimized.

### Semantic HTML for AI Agents

AI crawlers extract content from HTML structure. They rely on semantic tags
to understand which text belongs together.

**Rules:**
- Use `<article>`, `<section>`, `<aside>`, `<nav>` — not a "soup of divs"
- Group related content in semantic containers
- Use `<table>` for comparison data (NOT CSS grid/flex that looks like a table)
- Use `<ul>`/`<ol>` for lists (NOT paragraphs that enumerate items)
- Use `<blockquote>` for quotes and citations
- Use `<strong>` for semantic emphasis (not `<b>` for visual bold)

**Why this matters:** RAG systems chunk content by headings and semantic
containers. If related paragraphs are separated by non-semantic divs,
the vectorial relationship is destroyed during ingestion.

### The Inverted Pyramid

AI models weight the first 100-200 tokens of a section heavily. The core
answer or definition must appear immediately after the heading.

**Rules:**
- The first paragraph after any `<h2>` should directly answer the implied
  question of that heading
- Don't start with long introductions or storytelling
- Put the definition/answer first, then context and details
- TL;DR or summary at the top of long-form content

### Factual Density

AI models prefer sources with verifiable, extractable claims. Content
with specific data points is more likely to be cited.

**Signals of high factual density:**
- Specific numbers and statistics (with sources)
- Named entities (people, companies, tools)
- Dates and timeframes
- Direct quotes from experts (`<blockquote>` with attribution)
- Comparisons with concrete data

**Signals of low factual density (avoid):**
- Vague claims ("boost your results")
- Filler words and marketing speak
- Restating the same point in different words
- Long introductions before the actual content

### llms.txt — The New robots.txt for AI

`llms.txt` is an emerging standard (2025-2026) that guides AI agents to
the most relevant content on your site. Think of it as a curated map
for AI context windows.

**What to check:**
- File at `/llms.txt` (or `/public/llms.txt` in the source)
- Formatted as Markdown
- Lists only high-value, evergreen content (NOT every page)
- Includes: documentation, pricing, key features, API reference
- Excludes: marketing fluff, duplicate pages, auth-gated content

**Example:**
```markdown
# MySaaS

> Developer-first SEO validation for Next.js projects.

## Docs
- [Getting Started](https://example.com/docs/getting-started)
- [API Reference](https://example.com/docs/api)
- [CLI Reference](https://example.com/docs/cli)

## Pages
- [Pricing](https://example.com/pricing)
- [Integrations](https://example.com/integrations)
- [Changelog](https://example.com/changelog)
```

### AI Bot Governance in robots.txt

AI crawlers have specific user-agents. Accidentally blocking them means
zero visibility in AI-generated answers.

**Key user-agents to know:**
| User-Agent | Service |
|------------|---------|
| `GPTBot` | ChatGPT / OpenAI |
| `ChatGPT-User` | ChatGPT browsing |
| `ClaudeBot` | Claude / Anthropic |
| `CCBot` | Common Crawl (used by many AI models) |
| `Google-Extended` | Google AI features (Gemini, AI Overviews) |
| `PerplexityBot` | Perplexity AI |
| `Bytespider` | TikTok / ByteDance |

**Rules:**
- Check if `robots.txt` blocks any of these with `Disallow: /`
- Blocking these means 0% visibility in their respective AI products
- You CAN selectively block specific bots while allowing others
- If you want AI visibility, ensure these are NOT blocked

---

## Mobile-First and Performance

Google uses the mobile version of your site for indexing. Always.

### Core Web Vitals (2026)

| Metric | Good | Needs Work | Poor | What it measures |
|--------|------|------------|------|-----------------|
| LCP (Largest Contentful Paint) | < 2.5s | 2.5-4s | > 4s | Loading speed |
| INP (Interaction to Next Paint) | < 200ms | 200-500ms | > 500ms | Responsiveness |
| CLS (Cumulative Layout Shift) | < 0.1 | 0.1-0.25 | > 0.25 | Visual stability |

**INP replaced FID** as the responsiveness metric. It measures the worst-case
interaction delay, not just the first one.

**TBT (Total Blocking Time)** is the lab proxy for INP. If TBT > 200ms,
INP will likely be poor.

### Common Performance Killers

1. **Full-library imports** — `import _ from 'lodash'` instead of
   `import debounce from 'lodash/debounce'`
2. **No image optimization** — Missing `next/image`, no WebP/AVIF, no lazy loading
3. **Client-side data fetching for SEO content** — Content invisible to crawlers
4. **No code splitting** — Single giant JS bundle instead of route-based chunks
5. **Web fonts blocking render** — Use `font-display: swap` or `optional`
6. **Third-party scripts in `<head>`** — Analytics, chat widgets blocking paint

---

## Rendering Strategy Validation

How your pages are rendered determines whether AI crawlers can even see
the content.

| Strategy | Bot sees content? | Best for |
|----------|-------------------|----------|
| **SSG (Static)** | Immediately | Marketing pages, docs, blog |
| **ISR (Incremental)** | Immediately (cached) | E-commerce, large content sites |
| **SSR (Server)** | Immediately | Real-time data, personalized content |
| **CSR (Client-only)** | Often NOT | Dashboards, internal tools (not for SEO) |

**Critical rule:** If a page returns `<div id="root"></div>` with only a
JS bundle (CSR), most AI crawlers will see an empty page. Public,
indexable pages MUST use SSG, ISR, or SSR.

### What to check in Next.js:
- Pages in `app/` directory default to SSR (Server Components) — good
- `'use client'` at the top level means CSR for that component
- Check for `revalidate` in page exports (indicates ISR)
- Dynamic pages with `generateStaticParams()` = SSG at build time
- Pages without server data fetching = static by default — good
