# Indxel — Troubleshooting & Common Fixes

## Fix: Missing Title (title-present, title-length)

**Error:** `title-present: Page has no title`

Every `page.tsx` or `layout.tsx` needs either:

```ts
// Option A: Static metadata export
export const metadata = { title: 'My Page' }

// Option B: Dynamic metadata with indxel
export function generateMetadata() {
  return createMetadata({ title: 'My Page', description: '...', path: '/my-page' }, seoConfig)
}
```

**Warning:** `title-length: Title is too short/long (30-60 chars recommended)`

Aim for 30-60 characters. Include the primary keyword near the beginning.

---

## Fix: Missing Description (description-present, description-length)

```ts
createMetadata({
  title: 'My Page',
  description: 'A clear, compelling description between 120-160 characters that includes your target keyword and tells users what they will find on this page.',
  path: '/my-page',
}, seoConfig)
```

---

## Fix: Missing OG Image (og-image)

Option 1 — Per-page:
```ts
createMetadata({
  title: 'My Page',
  description: '...',
  path: '/my-page',
  ogImage: '/my-page/og.png',  // 1200x630 recommended
}, seoConfig)
```

Option 2 — Default for all pages:
```ts
defineSEO({
  siteName: 'MonSaaS',
  siteUrl: 'https://monsaas.fr',
  defaultOGImage: '/og-default.png',  // Fallback
})
```

Option 3 — Next.js `opengraph-image.tsx` route:
Create `app/opengraph-image.tsx` to generate dynamic OG images.

---

## Fix: Missing Canonical (canonical)

Normally handled automatically by `createMetadata()` (siteUrl + path).

If you need to override:
```ts
createMetadata({
  title: 'My Page',
  description: '...',
  path: '/my-page',
  canonical: 'https://monsaas.fr/preferred-url',
}, seoConfig)
```

---

## Fix: Missing Structured Data (structured-data-*)

Add JSON-LD to your page:

```tsx
import { generateLD } from 'indxel'

export default function Page() {
  const ld = generateLD('WebPage', {
    name: 'My Page',
    description: 'Page description.',
    url: 'https://monsaas.fr/my-page',
  })

  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(ld) }}
      />
      {/* Page content */}
    </>
  )
}
```

---

## Fix: Missing Twitter Card (twitter-card)

Set twitter config in `defineSEO()`:
```ts
defineSEO({
  siteName: 'MonSaaS',
  siteUrl: 'https://monsaas.fr',
  twitter: {
    handle: '@monsaas',
    cardType: 'summary_large_image',
  },
})
```

---

## Fix: Missing Alternates (alternates)

Only relevant for multilingual sites:
```ts
createMetadata({
  title: 'Home',
  description: '...',
  path: '/',
  alternates: {
    en: '/en',
    fr: '/fr',
  },
}, seoConfig)
```

To disable this rule if you don't have multiple languages:
```json
// .indxelrc.json
{ "disabledRules": ["alternates"] }
```

---

## Fix: Dynamic Pages Skipped

Pages using `generateMetadata()` with `params` are detected as dynamic and skipped in static analysis.

To validate these:
1. Use `npx indxel crawl <url>` to crawl the live site (requires indxel-pro)
2. Or validate programmatically in tests:

```ts
import { validateMetadata, createMetadata } from 'indxel'
import seoConfig from '@/seo.config'

test('blog post SEO', () => {
  const metadata = createMetadata({
    title: 'Test Post',
    description: 'A test blog post with proper description length for SEO.',
    path: '/blog/test-post',
    article: { publishedTime: '2026-01-01', author: 'Test' },
  }, seoConfig)

  const result = validateMetadata(metadata)
  expect(result.score).toBeGreaterThanOrEqual(80)
  expect(result.errors).toHaveLength(0)
})
```

---

## Common Mistakes

1. **Forgetting to pass `seoConfig` to `createMetadata()`** — Without it, no OG image, no Twitter card, no title template.

2. **Using `metadata` export AND `generateMetadata()` in the same file** — Next.js uses one or the other, not both.

3. **Relative OG image path without `siteUrl`** — OG images need absolute URLs. `createMetadata` resolves them against `siteUrl`.

4. **Title template applied twice** — If `layout.tsx` AND `page.tsx` both use `createMetadata()` with the same config, the template applies in both. Use static `metadata` in layout, `createMetadata()` in pages.

5. **Canonical URL mismatch** — Ensure `siteUrl` in config matches your production domain exactly (protocol, www vs non-www).
