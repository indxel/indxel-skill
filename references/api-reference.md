# Indxel SDK — API Reference

## Exports

```ts
// Core
import { defineSEO, createMetadata, generateLD, validateMetadata } from 'indxel'

// Types
import type {
  SEOConfig, PageSEO, StructuredDataType, StructuredDataInput,
  ValidationResult, ValidationRule, ValidateOptions,
  ResolvedMetadata, RuleDefinition, RuleCheckResult, RuleSeverity,
  MetadataOutput,
} from 'indxel'

// HTML parsing (advanced)
import { extractMetadataFromHtml, extractInternalLinks, extractExternalLinks, extractImages } from 'indxel'

// Rules (for custom rule composition)
import { allRules } from 'indxel'
```

---

## defineSEO(config: SEOConfig): Readonly<SEOConfig>

Creates a frozen, validated global SEO config.

- Throws if `siteName` is missing
- Throws if `siteUrl` is missing
- Strips trailing slashes from `siteUrl`
- Returns an immutable (Object.freeze) config

---

## createMetadata(page: PageSEO, config?: SEOConfig): MetadataOutput

Generates a Next.js Metadata-compatible object.

**What it does:**
1. Applies `titleTemplate` to page title (e.g. `%s | Site` → `Page Title | Site`)
2. Resolves canonical URL from `siteUrl + path`
3. Resolves OG image (falls back to `defaultOGImage`)
4. Builds OpenGraph object (title, description, url, siteName, locale, type)
5. Builds Twitter card if `config.twitter` is set
6. Builds alternates/hreflang if `page.alternates` is set
7. Adds noindex robots directive if `page.noindex` is true
8. Adds verification meta tags if `config.verification` is set

**Returns:** An object structurally compatible with Next.js `Metadata` type.

---

## generateLD(type: StructuredDataType, data: Record<string, unknown>): Record<string, unknown>

Generates a JSON-LD object with `@context` and `@type` set.

**Supported types and their key fields:**

### Article
- `headline` (or `title`), `description`, `image`
- `datePublished` (or `publishedTime`), `dateModified`
- `author` (string or `{ name, url, type }`)
- `publisher` (string or `{ name, url, logo }`)
- `url`, `section`, `tags`

### Product
- `name`, `description`, `image`, `brand`
- `price`, `currency` (default: EUR), `availability`
- `url`, `offers`, `rating: { value, count }`

### FAQ
- `questions` (or `items`): `[{ question (or q), answer (or a) }]`

### HowTo
- `name` (or `title`), `description`, `image`, `totalTime`
- `steps`: `[{ name (or title), text (or description), image, url }]`

### Breadcrumb
- `items`: `[{ name (or title), url (or href) }]`

### Organization
- `name`, `url`, `logo`, `description`
- `sameAs`, `contactPoint`, `knowsAbout`

### WebPage
- `name` (or `title`), `description`, `url`
- `isPartOf`, `breadcrumb`, `mainEntity`

### SoftwareApplication
- `name`, `description`, `url`
- `category` (default: DeveloperApplication)
- `operatingSystem` (default: All)
- `price`, `currency`, `offers`, `rating`

### WebSite
- `name`, `url`, `description`
- `searchUrl` (generates SearchAction with urlTemplate)

---

## validateMetadata(metadata, options?): ValidationResult

Accepts either `MetadataOutput` or `ResolvedMetadata`.

**ValidationResult:**
```ts
{
  score: number      // 0-100
  grade: 'A' | 'B' | 'C' | 'D' | 'F'
  passed: ValidationRule[]
  warnings: ValidationRule[]
  errors: ValidationRule[]
}
```

**ValidationRule:**
```ts
{
  id: string          // e.g. 'title-present'
  name: string        // e.g. 'Title Present'
  description: string
  weight: number      // Points (out of 100 total)
  severity: 'critical' | 'optional'
  status: 'pass' | 'warn' | 'error'
  message?: string
  value?: string | number
  expected?: string | number
}
```

---

## CLI Commands

| Command | Description |
|---------|-------------|
| `npx indxel init` | Scaffold seo.config, sitemap, robots |
| `npx indxel init --hook` | + git pre-push guard |
| `npx indxel init --force` | Overwrite existing files |
| `npx indxel check` | Audit all pages |
| `npx indxel check --ci` | CI mode (strict, exit 1) |
| `npx indxel check --diff` | Compare with previous run |
| `npx indxel check --json` | JSON output |
| `npx indxel check --strict` | Warnings → errors |
| `npx indxel check --min-score 80` | Fail below threshold |
| `npx indxel check --fix` | Show fix suggestions |

---

## HTML Parsing (Advanced)

```ts
import { extractMetadataFromHtml } from 'indxel'

// Extract SEO metadata from raw HTML string
const metadata = extractMetadataFromHtml(htmlString)
// Returns: ResolvedMetadata
```

```ts
import { extractInternalLinks, extractExternalLinks, extractImages } from 'indxel'

const internal = extractInternalLinks(html, 'https://example.com')
const external = extractExternalLinks(html, 'https://example.com')
const images = extractImages(html)
// images: Array<{ src: string, alt: string | null }>
```
