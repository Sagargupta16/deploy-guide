# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Public, MIT repo of step-by-step deployment guides for students and indie developers; it accepts outside PRs. Read on GitHub or on the docs site, https://sagargupta.online/deploy-guide/, which `docs.yml` publishes from `main`.

## Run and check

```
pnpm install
pnpm check            # snippets parse and lint; README tables match data/platforms.yml
pnpm smoke <test>     # after editing a guide block marked <!-- smoke: ... -->; needs uv
pnpm docs:build       # the site; also checks that every page rendered
pnpm docs:dev         # http://localhost:5173/deploy-guide/
lychee --no-progress --exclude-all-private --accept 200..=299,403,429 "**/*.md"   # the CI link check
```

## Not visible in the code

- The two Cost Comparison tables in `README.md` are generated from `data/platforms.yml`. To change a price, check the live pricing page, edit the yml (bump that row's `verified_on`), then run `pnpm gen:tables`. Never hand-edit between the `generated:` markers.
- The docs sidebar is read from the README's Platforms, Frameworks, Databases and Reference Guides tables, so a guide without a row is missing from it. Adding or renaming a guide means its row and the counts line at the top of `README.md`. File names are lowercase kebab-case.
- The Monday jobs file their findings as issues: `price-check` (rows older than 90 days), `pin-drift`, `link-rot` and `guide-smoke`.

## Gotchas

- VitePress compiles Markdown as Vue templates: `{{ }}` outside code and bare `<word>` tags in prose break the build. Inline code is safe.
- Removing or moving a `<!-- smoke: ... -->` marker breaks that test.
- When the link check fails on a valid page that blocks bots, add a regex to `.lycheeignore` instead of removing the link.
- `pnpm-workspace.yaml` overrides vite to 6.4 because vitepress 1.6.4 pins vite 5, which has unfixed advisories. Drop it when vitepress 2 is stable.
- `.prettierrc` sets `tabWidth: 3`; keep it.

## Rules here

- Every guide follows the template in `CONTRIBUTING.md`, and every command in it is run on a fresh project before it ships.
- Third-party actions in this repo's workflows are pinned to a commit SHA with a `# vX.Y.Z` comment (bump both together; `pnpm check:pins` reports drift). First-party `actions/*` stay on major tags, as the guides teach.
- `guides-ci.yml` checks the actionlint download against `ACTIONLINT_SHA256`: bump it with the version.
