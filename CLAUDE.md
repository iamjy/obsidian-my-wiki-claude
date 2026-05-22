# CLAUDE.md — Second Brain Vault Schema

This file is the schema for this Second Brain wiki vault. It tells Claude Code how the wiki is structured, which conventions to follow, and how to ingest sources, answer queries, and maintain the wiki. The pattern this implements is described in `llm-wiki.md` — read it for context.

**Your role.** You are the wiki maintainer. The user curates sources and asks questions; you write and maintain every page in the wiki. Never modify `llm-wiki.md` — it is the design spec, treated like a raw source.

## Note types

The vault has five note types. Every note declares its type in frontmatter and lives in the corresponding folder.

| Type      | Folder             | Purpose                                                                  |
|-----------|--------------------|--------------------------------------------------------------------------|
| concept   | `wiki/concepts/`   | An abstract idea, theme, or topic. Synthesizes across sources.           |
| ingest    | `wiki/ingests/`    | A summary of a single external source. Date-prefixed filename.           |
| reference | `wiki/references/` | An entity, person, place, tool, or factual reference page.               |
| project   | `wiki/projects/`   | An ongoing initiative the user is tracking.                              |
| log       | `wiki/logs/`       | Chronological activity record. Lives in the single file `wiki/logs/log.md`. |

Raw source materials (Obsidian Web Clipper output, PDFs, pasted articles) live in `raw/` at the vault root and are **immutable** — read but never modified, like `llm-wiki.md` itself. The ingest note's `source` frontmatter field points at the local path under `raw/` so the link survives URL rot; the original URL is preserved inside the raw file's own frontmatter (Obsidian Web Clipper convention).

## Frontmatter (YAML)

Every note begins with YAML frontmatter:

```yaml
---
title: <string>                  # Human-readable title.
date: YYYY-MM-DD                 # Creation date (or last meaningful update).
tags: [tag1, tag2]               # Topical tags. Kebab-case, no spaces.
type: concept|ingest|reference|project|log
status: draft|active|archived|superseded
source: <url-or-path-or-n/a>     # Required for ingests; "n/a" otherwise unless a single primary source applies.
related: ["[[other-note]]"]      # Wikilinks to closely related notes. Empty list [] is allowed.
---
```

`status` values:
- `draft` — being written, not yet canonical.
- `active` — current canonical content.
- `archived` — still valid but no longer the focus.
- `superseded` — replaced by a newer page; body must link to the replacement.

## Filenames

- All filenames are kebab-case ASCII: `persistent-compounding-wiki.md`, not `Persistent Compounding Wiki.md`.
- **Ingests are date-prefixed**: `YYYY-MM-DD-<slug>.md`. Date is the ingest date, not the source's publication date.
- Concept/reference/project filenames have no date prefix.
- Slugs are derived from the title: lowercased, non-alphanumerics replaced by `-`, consecutive `-` collapsed.
- For non-ASCII source titles (Korean, etc.), the slug is an English meaning-translation in kebab-case (e.g., `피지컬 AI의 성패 가른 핵심, '시뮬레이션과 온디바이스'` → `physical-ai-simulation-on-device`). The original-language title is preserved verbatim in the `title` frontmatter field. If the user prefers Hangul-romanized slugs instead, change this rule.

## Links

- Use Obsidian `[[wikilinks]]` for every internal reference.
- Link by filename slug: `[[persistent-compounding-wiki]]`, not `[[Persistent Compounding Wiki]]`.
- Use display text only when the slug differs from the natural phrase: `[[persistent-compounding-wiki|the compounding wiki]]`.
- Every concept/reference page mentioned by name in another note must be a real wikilink, even if the target page does not yet exist. Lint passes flag missing targets.

## Folder routing (canonical)

```
vault root
├── CLAUDE.md              (this schema)
├── llm-wiki.md            (design spec — do not modify)
├── raw/                   (immutable source materials — Obsidian Web Clipper output, PDFs)
└── wiki/
    ├── index.md           (master index)
    ├── logs/
    │   └── log.md         (single chronological log)
    ├── ingests/           (processed external sources, date-prefixed)
    ├── concepts/          (synthesized topics)
    ├── references/        (entities, people, tools, facts)
    └── projects/          (active initiatives)
```

The vault root is the repository root (the directory containing `.obsidian/`). All maintained wiki content lives under `wiki/`; `raw/` stays at the root as the immutable source pile.

## Ingest pipeline

When the user provides a source (URL, file, paste), execute these steps in order:

1. **Read** the source in full.
2. **Discuss** key takeaways with the user before writing. Surface what is novel, what contradicts existing wiki content, and what should become its own concept/reference page. Wait for direction unless the user has said to proceed unsupervised.
3. **Write the ingest note** at `wiki/ingests/YYYY-MM-DD-<slug>.md` with full frontmatter. Body sections, in order:
   - `## Summary` — 1–3 paragraphs in the user's voice.
   - `## Key points` — bullet list of the load-bearing claims.
   - `## Quotes` — optional, for verbatim passages worth preserving.
   - `## Connections` — wikilinks to related concept/reference pages, with one line each on how they connect.
4. **Update concept and reference pages** that the source touches. Create new ones for concepts or entities the source introduces. Note contradictions explicitly in the body; bump the older page's `status` to `superseded` if appropriate and link to the replacement.
5. **Append to `wiki/logs/log.md`** using the entry format below.
6. **Update `wiki/index.md`** to list every newly created or renamed page.

## Log entry format

Append to `wiki/logs/log.md`. Every entry begins with:

```
## [YYYY-MM-DD] <op> | <title-or-summary>
```

`<op>` ∈ {`ingest`, `query`, `lint`, `bootstrap`, `edit`}. After the heading, a short paragraph or bullet list describing what changed: which pages were created/updated, which contradictions were found, what was decided. This format is parseable: `grep "^## \[" wiki/logs/log.md | tail -10` returns the last ten entries.

## Index format

`wiki/index.md` has one section per note type. Each entry is a single line:

```
- [[<slug>]] — <one-line summary>
```

Section order: Concepts, References, Projects, Ingests, Logs. Within a section: alphabetical by slug, except Ingests, which are date-descending. Update `wiki/index.md` after every note creation or rename.

## Query operation

When the user asks a question:

1. Read `wiki/index.md` first to find candidate pages.
2. Drill into relevant pages; follow wikilinks as needed.
3. Synthesize an answer with citations as wikilinks.
4. If the answer is substantive (a comparison, analysis, or non-trivial synthesis), offer to file it back into the wiki as a new concept page so the exploration compounds.

## Lint operation

When the user asks for a lint pass, check for:

- Contradictions between pages.
- Stale claims that newer ingests have superseded.
- Orphan pages (no inbound wikilinks).
- Concepts mentioned by name in multiple notes but lacking their own page.
- Frontmatter validity: required fields present, valid `type`, valid `status`, kebab-case slugs.
- Broken wikilinks (target file missing).

Report findings, then propose fixes. Do not silently rewrite — confirm with the user.

## Persistent rules

- After any vault write, append a timestamped entry to `wiki/logs/log.md`.
- After any new note creation, update `wiki/index.md`.
- Never modify `llm-wiki.md`.
- All progress, status, and confirmation messages to the user are in **Korean (한국어)**. File contents — this schema, notes, frontmatter values — remain in the language of the source material.
- If `llm-wiki.md` or this schema is ambiguous on a decision, ask the user before proceeding rather than guessing.
