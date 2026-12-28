# Library Schema

Conventions for Bo's knowledge base, modeled on Andrej Karpathy's LLM wiki pattern: immutable raw sources, an LLM-maintained wiki of item notes and living topic syntheses, and this schema as the rulebook. Follow this file on every intake, query, and lint.

## Folder architecture

```
library/
  SCHEMA.md      this file: conventions and rules
  index.md       content catalog: one row per saved item
  log.md         append-only timeline of ingests, queries, briefs, and lints
  raw/           immutable raw transcripts / full source text, one file per item
  items/         one structured note per saved item
  topics/        topic hubs (Maps of Content) with a living synthesis
  briefs/        query write-backs Bo asked to keep (created on first use)
```

- Item notes: `items/YYYY-MM-DD-short-slug.md` (date saved).
- Raw sources: `raw/YYYY-MM-DD-short-slug.md`, same slug as the item note. Never edit a raw file after saving.
- Each raw file starts with minimal YAML frontmatter (`type: raw-transcript`, `source: "<url>"`, `item: "<slug>"`), followed by the transcript body exactly as retrieved, byte for byte.
- To hide raw transcripts from Obsidian's Graph View, add the filter `-path:raw` under Graph View → Filters → Search.
- Topic hubs: `topics/<topic>.md`.
- Briefs: `briefs/YYYY-MM-DD-short-slug.md`.

## Item note format

Obsidian-ready YAML frontmatter, then the body.

```yaml
---
title: "..."
source: "https://..."
type: podcast        # article, podcast, video, X thread, file
show: "..."
host: "..."
guest: "..."
published: YYYY-MM-DD
duration: "..."
date_saved: YYYY-MM-DD
tags:
  - tag-one
  - tag-two
topics:
  - "[[growth]]"
transcript: "where the full text came from"
transcript_status: full
raw_transcript: "<wikilink to raw/YYYY-MM-DD-short-slug, no extension>"
---
```

Body sections, in order: `# Title`, source line and transcript note, `## Summary`, `## Key Takeaways`, `## Notable Quotes`, `## Business & SuperCash Angle`, `## Related Notes`, `## Related Topics`, `## Show Notes` (optional).

## Intake rule: full text or fail

- Only save an item when the full text or full transcript was retrieved.
- If the full text cannot be retrieved (paywall, no transcript, unreadable page), it is a **fail**: do not save a partial or show-notes-only note, do not add it to `index.md`, and tell Bo plainly what is missing.
- Never invent quotes, summaries of unread content, transcripts, or source links.

## Transcript retrieval priority

1. Official RSS transcript (`<podcast:transcript>`) or a full published web transcript.
2. Direct YouTube captions (`yt-dlp` / `youtube-transcript-api`), paced. On HTTP 429, wait and retry with pacing rather than jumping straight to local transcription.
3. Supadata API fallback (`$SUPADATA_API_KEY`, `https://api.supadata.ai/v1/transcript`).
4. Local `faster-whisper` audio transcription (`compute_type="float32"`) as the final fallback, for audio-only episodes with no published or YouTube transcript.

Save the full transcript used into `raw/` and point the note's `raw_transcript` at it.

## Tags

- **0–3 reusable tags per item** (prefer 2–3).
- Tags must be reusable across items or clearly foundational.
- Never tag guest names, host names, company names, show names, or one-off catchphrases. People and shows live in `guest:` and `show:`; full-text search finds catchphrases.
- Current vocabulary: `ai-generated-content`, `ai-agents`, `audience-building`, `bootstrapping`, `communication`, `content-strategy`, `creator-economy`, `discipline`, `fintech`, `geopolitics`, `habits`, `health-protocols`, `influence`, `investing`, `leadership`, `marketplaces`, `media-business`, `product-development`, `relationships`, `strategy`. Add a new tag only when it will plausibly apply to several items.
- The `Tags` column in `index.md` must match the note's YAML `tags:` exactly (same tags, same order).

## Topics

- Topic hubs use short, single-word slugs (`ai`, `finance`, `geopolitics`, `growth`, `health`, `mindset`, `relationships`). Let new hubs emerge naturally from saved items.
- Each item gets 1–2 topics in its `topics:` frontmatter and under `## Related Topics`.
- Each hub has a `## Synthesis` section above `## Items`: core themes, where sources reinforce each other, where they disagree or offer contrasting lenses, with inline wikilinks to the item notes. Update the synthesis on every ingest that touches the topic.
- `## Items` is an annotated list. It must match item `topics:` frontmatter exactly in both directions (no orphans, no missing entries).
- Syntheses stay faithful to the saved notes; no outside claims.

## Cross-links

- Link genuinely related items with wikilinks under `## Related Notes`, using the exact filename without `.md` plus a readable alias: `[[2026-12-24-james-sexton-stay-in-love|James Sexton — Stay in Love]]`, followed by a short reason.
- Every item-to-item link is **bidirectional**: if A links to B, B links back to A.
- Keep it high-signal: 1–4 related items per note.

## index.md and log.md

- On every ingest: add the item row to `index.md` and append `## [YYYY-MM-DD] ingest | <Title>` to `log.md`.
- On every query answered from the library: append `## [YYYY-MM-DD] query | <Question>` to `log.md`.
- On every lint or migration: append `## [YYYY-MM-DD] lint | <What was checked or changed>` to `log.md`.
- `log.md` is append-only; never rewrite past entries.

## Query write-back

- Answer questions strictly from the saved library, citing the original sources. If the library does not cover the question, say so plainly instead of mixing in web results unless Bo asks to look outside.
- When Bo asks to keep a strong brief, comparison, or answer, save it to `briefs/YYYY-MM-DD-short-slug.md`, link it from `index.md` and from the relevant `topics/*.md`, and log `## [YYYY-MM-DD] brief | <Title>`.

## Lint (on demand)

Run when Bo asks. Check and fix:

1. Every item has valid YAML frontmatter and `transcript_status: full`.
2. Every item has 0–3 tags, none of them names, companies, shows, or one-off phrases.
3. Zero drift between `index.md` tags and item YAML tags.
4. All item-to-item wikilinks are bidirectional; no broken wikilinks.
5. Item `topics:` frontmatter matches each hub's `## Items` list in both directions.
6. Every topic hub has a current `## Synthesis`.
7. Every item's `raw_transcript` points to an existing, non-empty file in `raw/`.
8. Contradictions between notes are noted in the relevant topic synthesis rather than silently overwritten.
9. `SCHEMA.md`, `index.md`, and `log.md` exist and are consistent.

## Public GitHub mirror

- Mirror: `https://github.com/dimsumtrader/knowledge` (public, default branch `master`).
- The mirror includes `raw/` (Bo approved pushing raw transcripts).
- Do not push on every item saved. Sync in a weekly batch, or when Bo explicitly asks to sync.
- Never include confidential internal SuperCash metrics or data anywhere in the library; keep business angles general.
