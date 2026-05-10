---
title: Persistent Compounding Wiki
date: 2026-05-09
tags: [knowledge-base, rag, llm-workflow, memex]
type: concept
status: active
source: n/a
related: ["[[2026-05-09-llm-wiki-core-idea]]"]
---

# Persistent Compounding Wiki

A **persistent compounding wiki** is an LLM-maintained layer of interlinked markdown pages that sits between the user and a collection of raw sources. Unlike retrieval-time RAG, the wiki is *built* on ingest and *kept current* over time, so the cost of synthesis is paid once and amortized across every future query.

## Defining properties

1. **Persistent.** The wiki is an artifact on disk, version-controlled, browsable in Obsidian. It outlives any single chat session.
2. **Compounding.** Each new source updates the wiki rather than being filed away separately. Cross-references, contradictions, and syntheses accumulate.
3. **LLM-owned.** The user does not write wiki pages. The user curates sources, asks questions, and steers; the LLM writes, links, and maintains.
4. **Mediating.** Queries hit the wiki first, raw sources second. The wiki is what the LLM reads at query time, which keeps answers consistent with prior synthesis.

## Contrast with RAG-over-documents

| Aspect              | Retrieval-time RAG                    | Persistent compounding wiki              |
|---------------------|---------------------------------------|------------------------------------------|
| When work happens   | At query time, every time             | At ingest time, once                     |
| Cross-references    | Re-derived per question               | Stored as wikilinks                      |
| Contradictions      | Hidden in the chunks                  | Surfaced and flagged in pages            |
| Synthesis           | Per-answer, ephemeral                 | Persistent on the page                   |
| Failure mode        | Knowledge never accumulates           | Maintenance burden if neglected          |

## Maintenance economics

The reason humans abandon traditional wikis is that bookkeeping — updating cross-references, revising summaries, reconciling contradictions across dozens of pages — grows faster than the perceived value. The compounding wiki only works because an LLM can touch 10–15 files per ingest without fatigue, making the marginal cost of maintenance near zero. This is the load-bearing assumption of the entire pattern.

## Lineage

The pattern is in the spirit of Vannevar Bush's Memex: a private, actively curated knowledge store where the associative trails between documents are as valuable as the documents themselves. Bush's open question — *who maintains the trails* — is what the LLM answers here.

## Sources

- [[2026-05-09-llm-wiki-core-idea]] — Original argument and framing from `llm-wiki.md`.
