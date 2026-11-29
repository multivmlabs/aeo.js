---
name: aeo
description: Make a website discoverable by AI answer engines (ChatGPT, Claude, Perplexity, Gemini). Use when a project needs llms.txt, AI-crawler robots.txt, sitemap.xml, JSON-LD schema, ai-index.json, or an AI-readiness score. Works via npx, framework plugins (Next, Astro, Vite, Nuxt, SvelteKit, Remix, Angular), or an MCP server.
---

# aeo.js — Answer Engine Optimization

Open-source library that makes sites readable and citable by AI answer engines.
npm: `aeo.js` · docs: https://aeojs.org · repo: https://github.com/rubenmarcus/aeo.js

The commands below run against npm release `0.0.16`.

## When to use

- The user wants their site to show up in ChatGPT, Claude, Perplexity or Google AI answers.
- The project is missing `llms.txt`, `robots.txt` AI-crawler rules, `sitemap.xml`, or JSON-LD structured data.
- The user asks "is my site visible to AI?" or wants an AI-readiness score.

## Quick audit (no install)

```bash
npx --yes aeo.js@0.0.16 check https://example.com
```

Prints a 0-100 readiness score across AI Access, Content Structure, Schema
Presence, Meta Quality, and Citability. Use `--json` for machine-readable
output. The sixth category, Agent Protocols, is on `main` for the unreleased
`0.0.17`.

## Set up a project

```bash
npx --yes aeo.js@0.0.16 init
npx --yes aeo.js@0.0.16 generate --url https://example.com --title "My Site" --out dist
```

`init` writes an `aeo.config.ts` starter file for framework integrations.
`generate` takes its settings from flags and defaults. Check your output for
`robots.txt`, `llms.txt`, `llms-full.txt`, `sitemap.xml`, `ai-index.json`,
`schema.json`, `docs.json`, and Markdown copies of any pages it found.

Framework-aware scaffolding and the `init --yes` flag are on `main` for the
unreleased `0.0.17`. The `--yes` before the package name above belongs to `npx`.

## Framework integration

| Framework | Import |
|-----------|--------|
| Next.js | `aeo.js/next` (`withAeo()`) |
| Astro | `aeo.js/astro` (`aeoAstroIntegration()`) |
| Vite | `aeo.js/vite` (`aeoVitePlugin()`) |
| Nuxt | `aeo.js/nuxt` |
| SvelteKit | `aeo.js/sveltekit` |
| Remix | `aeo.js/remix` |
| Angular | `aeo.js/angular` |

## MCP server

Expose audit/generate as MCP tools for Claude Code, Cursor, etc.:

```bash
claude mcp add aeo -- npx -y aeo.js@0.0.16 mcp
```

Tools: `audit_url`, `score_citability` (score draft content before
publishing), `generate_aeo_files`.

## Reading the audit

- **AI Access low**: robots.txt blocks AI crawlers (GPTBot, ClaudeBot,
  PerplexityBot, Google-Extended) or llms.txt/sitemap missing.
- **Schema Presence low**: missing Organization/FAQPage JSON-LD, no `sameAs`
  social profiles, no Person author schema.
- **Content Structure low**: client-rendered only (crawlers fetch raw HTML
  without JavaScript) or thin content. Fix by prerendering/server-rendering.
- **Citability low**: no direct-answer paragraphs, no stats, no FAQ patterns.

Every failing check ships with a concrete fix suggestion in the report.
