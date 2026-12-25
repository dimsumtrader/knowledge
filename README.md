# Bo's Knowledge Base

A personal knowledge base: an Obsidian-ready, Karpathy-style LLM wiki that compiles podcasts, articles, videos, and essays into linked summaries, living topic syntheses, and immutable raw transcripts.

Currently **21 items** across **7 topic hubs**, all ingested 2026-12-24.

## Start Here

| File | What it is |
| --- | --- |
| [`library/index.md`](library/index.md) | Master catalog of all saved items |
| [`library/SCHEMA.md`](library/SCHEMA.md) | Wiki conventions, intake rules, and lint checklist |
| [`library/log.md`](library/log.md) | Chronological ingest and maintenance log |

## Topic Hubs

Living Maps of Content. Each hub has a `## Synthesis` plus an annotated `## Items` list. Item counts are from those lists; some notes sit on more than one hub.

| Hub | Scope | Items |
| --- | --- | --- |
| [`ai`](library/topics/ai.md) | Models, agents, AI-native products, and how AI is changing work, teams, and companies | 3 |
| [`finance`](library/topics/finance.md) | Bootstrapping, fundraising and secondaries, ownership, founder liquidity, investing, and wealth | 4 |
| [`geopolitics`](library/topics/geopolitics.md) | World order, wars and alliances, trade and sanctions, and the strategic concepts used to analyze them | 3 |
| [`growth`](library/topics/growth.md) | Personal growth, habits, compounding, and business growth | 9 |
| [`health`](library/topics/health.md) | Sleep, exercise, nutrition, stress, longevity, and health protocols | 1 |
| [`mindset`](library/topics/mindset.md) | Mindset, discipline, habits, decision-making, and leadership | 8 |
| [`relationships`](library/topics/relationships.md) | Marriage, partnerships, communication, and connection | 3 |

## Architecture

Three content layers, plus the catalog files that keep them consistent:

```
library/
  raw/           immutable full transcripts / source text (one file per item)
  items/         one structured note per saved item
  topics/        living topic hubs (Maps of Content)
  briefs/        query write-backs kept on request (created on first filed brief)
  index.md       one row per saved item
  log.md         append-only ingest, query, brief, and lint timeline
  SCHEMA.md      conventions, intake rules, and lint checklist
```

- Item notes: `library/items/YYYY-MM-DD-short-slug.md`
- Raw sources: `library/raw/YYYY-MM-DD-short-slug.txt` (same slug as the note; never edited after save)
- Topic hubs: `library/topics/<topic>.md`

## Core Principles

From [`library/SCHEMA.md`](library/SCHEMA.md):

- **Full transcript or fail.** Save an item only when the full text or full transcript was retrieved. Partial or show-notes-only notes are not filed.
- **0–3 reusable tags.** Prefer 2–3. No guest, host, company, show names, or one-off catchphrases.
- **Living syntheses.** Each topic hub's `## Synthesis` is updated on every ingest that touches that topic.
- **Bidirectional `[[wikilinks]]`.** If note A links to note B, B links back to A.
- **Weekly GitHub sync.** This repo is the public mirror. Sync in a weekly batch, or when asked — not on every save.

## Using in Obsidian

```bash
git clone https://github.com/dimsumtrader/knowledge.git
```

Open the `library/` folder as a vault in Obsidian to browse graph view, wikilinks, and frontmatter.
