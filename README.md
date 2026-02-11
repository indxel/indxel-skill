<p align="center">
  <a href="https://indxel.com">
    <img src="https://raw.githubusercontent.com/indxel/indxel/main/assets/logo.png" alt="Indxel" width="80" />
  </a>
</p>

<h1 align="center">indxel-skill</h1>

<p align="center">
  <strong>Claude Code skill for SEO setup, validation, and structured data.</strong>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/indxel"><img src="https://img.shields.io/npm/v/indxel?style=flat-square&color=C25E45" alt="npm version" /></a>
  <a href="https://github.com/indxel/indxel-skill/blob/main/SKILL.md"><img src="https://img.shields.io/badge/skill-Claude_Code-7C3AED?style=flat-square" alt="Claude Code Skill" /></a>
  <a href="https://indxel.com"><img src="https://img.shields.io/badge/docs-indxel.com-blue?style=flat-square" alt="Docs" /></a>
</p>

<br />

## Install

```bash
claude install-skill indxel/indxel-skill
```

Then ask Claude Code to set up SEO in your Next.js project.

## What it does

This skill teaches Claude Code how to use the [indxel](https://github.com/indxel/indxel) SDK and CLI to ship production-ready SEO. It covers:

| Feature | Description |
|---------|-------------|
| `defineSEO()` | Global SEO config — site name, URLs, defaults |
| `createMetadata()` | Per-page metadata generation for Next.js |
| `generateLD()` | Type-safe JSON-LD structured data |
| `validateMetadata()` | 17 rules, 0-100 scoring, A-F grading |
| CLI `check` | Static analysis of your metadata files |
| CI/CD guard | Build fails on broken SEO (GitHub Actions + Vercel) |

## Example prompts

```
"Set up SEO for my Next.js app"
"Add JSON-LD structured data to my homepage"
"Check my meta tags for issues"
"Add a CI guard so broken SEO fails the build"
"Fix the missing og:image on my pricing page"
"Generate a sitemap.ts and robots.ts"
```

## How it works

When triggered, Claude Code will:

1. Install `indxel` and `indxel-cli` in your project
2. Run `npx indxel init` to scaffold `seo.config.ts`, `sitemap.ts`, `robots.ts`
3. Configure `defineSEO()` with your site info
4. Add `createMetadata()` calls to your page files
5. Generate JSON-LD structured data where needed
6. Run `npx indxel check` to validate everything scores 90+

## Trigger phrases

The skill activates when you mention:
- "SEO setup", "meta tags", "structured data", "JSON-LD"
- "seo config", "seo check", "broken SEO", "metadata validation"
- "OG image", "canonical URL", "defineSEO"

## Related

| Resource | Link |
|----------|------|
| Indxel SDK + CLI + MCP | [github.com/indxel/indxel](https://github.com/indxel/indxel) |
| Indxel Pro skill | [github.com/indxel/indxel-pro-skill](https://github.com/indxel/indxel-pro-skill) |
| Documentation | [indxel.com](https://indxel.com) |

## License

[MIT](https://github.com/indxel/indxel/blob/main/LICENSE)

<p align="center">
  <sub>Built by <a href="https://indxel.com">Indxel</a> — ESLint for SEO.</sub>
</p>
