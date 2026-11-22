The site is a static Astro 5 build using Tailwind and React islands. `astro.config.mjs` sets `site: https://theomonfort.github.io` and `base: /theomonfort`, and enables the React, MDX, and Tailwind integrations.

## Architecture

```mermaid
flowchart LR
  C["src/content"] --> CC["content.config.ts"]
  CC --> P["src/pages"]
  P --> E["src/pages/en"]
  P --> CMP["src/components"]
  CMP --> L["src/lib"]
  CMP --> S["src/styles"]
  P --> B["Static build"]
  E --> B
  B --> GH["GitHub Pages"]
```

| Directory | Role |
|---|---|
| `src/pages/` | Japanese routes: `index`, `playbook/`, `handson/`, `changelog`, `skills`, `ws`, `secret`, `404` |
| `src/pages/en/` | English mirror of the same routes |
| `src/components/` | `layout/`, `pages/` (shared page bodies), `interactive/` (React islands), `retro/`, `room/`, `handson/`, `ui/` |
| `src/lib/` | `i18n`, `playbook`, `playbook-meta`, `playbook-categories`, `playbook-video`, `playbook-galaxy*`, `audio`, `sfx`, `konami`, `theme`, `handson`, `zettelkasten/` |
| `src/styles/` | `tokens.css`, `globals.css`, and per-topic slide CSS |

## Bilingual routing

- `/` is Japanese (primary); `/en/` is the English mirror.
- Most pages share a component in `src/components/pages/` used by both locales.
- The Playbook deck renderer is duplicated in `src/pages/playbook/[slug].astro` and `src/pages/en/playbook/[slug].astro`. Keep behavior in sync.

## Content collections (`src/content.config.ts`)

| Collection | Source | Key fields |
|---|---|---|
| `playbook` | `src/content/playbook/**/*.md` | `title`, `titleEn`, `summary`, `icon`, `color`, `order`, `category`, `related`, `links` |
| `equipment` | `src/content/equipment/*.md` | `section`, `order`, `name`, `icon`, `description`, `badge`, `group`, `url`, `install` |
| `handson` | `src/content/handson/**/*.{md,mdx}` | `title`, `order`, `stepSlug`, `duration`, `summary` |
| `changelog` | `src/content/changelog/**/*.md` | `title`, `date`, `summary`, `category`, `source`, `event`, `demoUrl`, `demoLinks` |

## Presentation Mode

- Enabled with `?present=1&slide=N`.
- Every `##` (H2) heading starts a new slide; the title slide is generated from frontmatter.
- Mermaid diagrams render client-side. Presentation mode hides content until Mermaid is ready so diagrams appear complete.
- Video is loaded lazily and can go fullscreen (`src/lib/playbook-video.ts`).
- `.demo-panel` provides presenter overlays; `ctl-widget` panels offer compact/stable accordions.
- The 3D Playbook Galaxy is built from `src/lib/playbook-galaxy*.ts`; Escape returns from the 3D galaxy to the 2D catalogue.
- Slide navigation hints and "new" flags come from `src/lib/playbook-meta.ts`.
- A read-only Zettelkasten slide overlay lives under `src/lib/zettelkasten/`.

## Retro JRPG design system

- Tokens live in `src/styles/tokens.css`; rules are in `.github/instructions/frontend.instructions.md`.
- A CRT scanline overlay (`CRTOverlay.tsx`), audio/SFX (`audio.ts`, `sfx.ts`), a boot sequence (`BootSequence.tsx`), and a Konami code listener (`konami.ts`, `KonamiListener.tsx`) complete the theme. The earlier `BGMPlayer.tsx` island has been removed.
