# AGENTS.md

This repo is a source of truth that AI agents use to choose between overlapping Cloudflare options. Accuracy matters more than coverage: a missing row is better than a wrong one.

## Layout

- `README.md`: index of all Cloudflare topics and their announcement inboxes.
- `topics/<topic>/README.md`: curated decision tables (Approach Matrix, Current Feature Support, When To Use What), Cloudflare Names, the category index, and Related But Not Core.
- `topics/<topic>/docs/<category>.md`: one file per base model, in this order: one-paragraph summary, `## Timeline`, an optional notice section for non-Changelog sources, then one `## <Name> Indicators` table.
- `news/<topic>.md`: automated announcement inbox filtered daily from `garysassano/news-archive` through `news/filters.yaml` by the shared inbox workflow; see `news/README.md`.
- `scripts/check-links.sh`: checks every markdown link in curated docs.

## Changing facts

- Every claim in `topics/` must come from an official Cloudflare source: Cloudflare Docs, Cloudflare Developer Changelog, the Cloudflare Blog, pricing pages, or an official Cloudflare GitHub repository. If a cell is an inference, say so in the cell. If Cloudflare sources disagree, record both and name them.
- Timeline rows in `topics/` use `| Date | Item | Cloudflare Changelog | Cloudflare Blog | Cloudflare Docs | Notes |`, sorted by date. The date is the Cloudflare Changelog publication date in `YYYY-MM-DD`; use `YYYY-MM` only when no source gives the day.
- Write `Not found` in a link column only after searching for that source. When a Cloudflare page has been retired, say so in Notes and give the source used for the date.
- A fact can appear in several tables (Approach Matrix, Current Feature Support, Category Timelines, a docs file). Update all of them together.
- A new base model gets its own docs file, a matrix column, a Cloudflare Names row, and a Category Timelines row. A feature that depends on an existing model belongs in Related But Not Core.
- When documenting or ruling out an announcement from `news/<topic>.md`, update its status (`✅`, `👀`, or `➖`) in the same PR.
- Bump `Last updated` in `topics/<topic>/README.md` and run `scripts/check-links.sh`, `../news-archive/inbox/check.sh --news-dir news`, and `biome check .` before committing.

## Adding a new topic

1. Create `topics/<topic>/README.md` and `topics/<topic>/docs/` following the layout above, and add a row to the root `README.md`.
2. Add an entry for `<topic>` in `news/filters.yaml`, create the header file `news/<topic>.md`, exclude `!news/<topic>.md` in `biome.json`, and run `../news-archive/inbox/update.sh --news-dir news <topic>`.

## Style

Write one sentence or paragraph per line and never hard-wrap prose. Biome formats Markdown and YAML (`biome check --write .`), skipping only the generated inbox tables in `news/`.
