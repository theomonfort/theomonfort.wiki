Welcome to the wiki for **Théo Monfort's AI-Driven Development Playbook**, a bilingual (Japanese primary, English mirror) site about GitHub Copilot, Agentic Workflows, hands-on workshops, and equipment, with a retro JRPG look.

- Live site (Japanese): https://theomonfort.github.io/theomonfort/
- Live site (English): https://theomonfort.github.io/theomonfort/en/

## Navigation

| Page | What it covers |
|---|---|
| [[Architecture and UI\|Architecture-and-UI]] | Astro stack, routing, content collections, presentation mode, design system |
| [[Authoring Guide\|Authoring-Guide]] | Rules for writing Playbook, Hands-on, Changelog, and Equipment content |
| [[Playbook Catalog\|Playbook-Catalog]] | Every Playbook deck by category |
| [[Hands-On and Equipment\|Hands-On-and-Equipment]] | Workshop steps, equipment, local Copilot customizations |
| [[Changelog Highlights\|Changelog-Highlights]] | How the Changelog works and the latest entries |
| [[Agentic Workflows and Automation\|Agentic-Workflows-and-Automation]] | GitHub Actions, gh-aw workflows, supply-chain safety |

## At-a-Glance Repository Snapshot (as of 2026-11-14)

| Item | Count |
|---|---:|
| Playbook decks | 39 |
| Hands-on steps | 15 |
| Equipment items | 32 |
| Changelog entries | 55 |
| Agentic workflow sources (`.md`) | 5 |
| Standard Actions workflows (`.yml`) | 3 |

## Quick start

```bash
pnpm install
pnpm dev     # local dev server
pnpm build   # validate content and build static output
```

## Repository map

| Path | Purpose |
|---|---|
| `src/pages/` | Japanese routes at `/`, English mirror under `src/pages/en/` |
| `src/components/` | Layout, pages, interactive React islands, retro UI, handson helpers |
| `src/content/` | `playbook`, `handson`, `equipment`, `changelog` collections |
| `src/lib/` | Helpers: i18n, playbook metadata, galaxy, audio, video |
| `src/styles/` | Design tokens and slide stylesheets |
| `public/` | Static assets and media |
| `.github/` | Workflows, agents, skills, instructions, hooks |
