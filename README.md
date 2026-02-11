# indxel-skill

Claude Code skill for **[indxel](https://indxel.com)** — SEO infrastructure for developers.

## What it does

This skill teaches Claude Code how to set up and configure SEO in Next.js projects using the indxel SDK and CLI. It covers:

- `defineSEO()` — global SEO configuration
- `createMetadata()` — per-page metadata generation
- `generateLD()` — type-safe JSON-LD structured data
- `validateMetadata()` — programmatic validation (17 rules, 0-100 scoring)
- CLI commands: `init`, `check`, `check --ci`, `check --diff`
- CI/CD integration (GitHub Actions, Vercel build guard)

## Install

```bash
claude install-skill indxel/indxel-skill
```

## Trigger phrases

The skill activates when you mention:
- "SEO setup", "meta tags", "structured data", "JSON-LD"
- "seo config", "seo check", "broken SEO", "metadata validation"
- "OG image", "canonical URL", "defineSEO"

## Related

- [indxel](https://github.com/indxel/indxel) — the SDK, CLI, and MCP server
- [indxel-pro-skill](https://github.com/indxel/indxel-pro-skill) — crawling, keyword research, indexation
- [indxel.com](https://indxel.com) — documentation and dashboard

## License

MIT
