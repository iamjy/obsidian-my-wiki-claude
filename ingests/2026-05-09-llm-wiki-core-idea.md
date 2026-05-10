---
title: "llm-wiki.md — The core idea"
date: 2026-05-09
tags: [meta, llm-wiki, knowledge-base, rag, memex]
type: ingest
status: active
source: llm-wiki.md#the-core-idea
related: ["[[persistent-compounding-wiki]]"]
---

# llm-wiki.md — The core idea

## Summary

The "core idea" section of `llm-wiki.md` argues that the dominant LLM-plus-documents pattern (RAG over a file collection) is structurally wasteful: the model rediscovers the same knowledge from raw chunks on every query, so nothing accumulates across questions. The author proposes a different shape — instead of querying raw documents, the LLM **incrementally builds and maintains a persistent wiki** of structured, interlinked markdown files that sits between the user and the sources. New sources are not just indexed; they are read, integrated, and used to update entity pages, revise summaries, and flag contradictions with prior claims.

The consequence is that the wiki becomes a compounding artifact. Cross-references, contradictions, and synthesis are computed once and kept current, not re-derived per query. The user's role narrows to curation, exploration, and judgment; the LLM does the bookkeeping that humans abandon when wikis grow. The author frames the human–LLM relationship as "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

## Key points

- Conventional RAG (NotebookLM, ChatGPT file uploads, generic vector DBs) treats every query as a fresh retrieval problem; nothing carries over between questions.
- The proposed alternative: a persistent wiki layer between raw sources and queries, owned and maintained by the LLM.
- Ingestion is not indexing — it is integration. A new source updates affected pages across the wiki, including contradictions with earlier claims.
- The wiki is a compounding artifact: cross-references already exist, contradictions are already flagged, synthesis already reflects everything read.
- The user does sourcing, exploration, and asks questions; the LLM does summarizing, cross-referencing, filing, and bookkeeping.
- The pattern is domain-agnostic: personal life-tracking, long-running research, book companion wikis, internal team wikis, competitive analysis, due diligence, trip planning, etc.

## Quotes

> "The LLM doesn't just index it for later retrieval. It reads it, extracts the key information, and integrates it into the existing wiki — updating entity pages, revising topic summaries, noting where new data contradicts old claims, strengthening or challenging the evolving synthesis."

> "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

## Connections

- [[persistent-compounding-wiki]] — Direct concept extraction. This ingest is the originating source for that concept page.
- `llm-wiki.md` (design spec, not modified) — The full pattern document. Subsequent ingests of other sections (Architecture, Operations, Indexing and logging, Why this works) will share this `related` link until each becomes its own concept.
