Rules for contributing content. Always run `pnpm build` before finishing; it validates frontmatter against `src/content.config.ts`.

## Playbook (`src/content/playbook/`)

- Files live in `ja/` and `en/` with matching slugs. Japanese is primary; keep the English mirror aligned.
- Required frontmatter: `title`, `summary`, `icon`, `color`, `order`, `category`. Optional: `titleEn`, `related`, `links`.
- `titleEn` is the short English title. In Japanese presentation mode, the left TOC and first-slide H1 use it.
- One H2 (`##`) is one slide. Do not add body-level `#` headings. Keep each section slide-sized.
- `links` use official, fully-qualified URLs, grouped with emoji prefixes such as `📖 Official Documentation` and `📰 Recent Changelog`.
- Flag new or updated entries and navigation hints in `src/lib/playbook-meta.ts` (`NEW_PLAYBOOK_SLUGS`, `NAV_HINT_SLIDES`).
- The `md-slides-creator` skill (`.github/skills/`) helps produce schema-correct decks.
- Presentation target: a 15-inch Mac, Chrome at 125% zoom, TOC hidden. Each slide must fit without vertical scrolling in both locales and both themes (check 1360 x 740 and 1280 x 720 viewports).

## Hands-on Workshop (`src/content/handson/`)

- MDX steps in `ja/` and `en/` (for example `01-intro.mdx`).
- Frontmatter: `title`, `order`, `stepSlug`, optional `duration` and `summary`.
- Use components from `src/components/handson/`: `MonaDialog` for guide dialogue and `Aside` for callouts.

## Changelog (`src/content/changelog/`)

- Entries in `ja/` and `en/`, named `YYYY-MM-DD-slug.md`.
- Required: `title`, `date`, `summary`, `category` (`review`, `security`, `copilot`, `actions`, `administration`, `issues`), `source` (official URL).
- Use `event: universe-2026` for Universe entries.
- `demoUrl` is a single demo link; `demoLinks` is a list of `{label, url}`.
- The presentation selection is stored in localStorage key `akq:changelog:selection:v1`.

## Equipment (`src/content/equipment/`)

- One Markdown file per item, named like `skills--md-slides-creator.md`.
- `section` is one of `skills`, `workflows`, `custom-agents`, `mcp-servers`, `cli-plugins`, `vscode-extensions`.
- Fields: `name`, `icon`, `description`, optional `descriptionEn`, `badge`, `group`, `url`, `install`.

## Validation and hygiene

```bash
pnpm install
pnpm build
```

- Do not commit generated build output.
- Update both locales when changing shared content.
