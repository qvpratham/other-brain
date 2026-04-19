# Second Brain Template

A personal knowledge vault that compounds as you feed it. You ingest raw sources; an LLM builds and maintains a structured, cross-linked wiki on top of them. You read the wiki, query the wiki, and guide the LLM as it grows.

Inspired by Andrej Karpathy's LLM Wiki pattern. This repo is one practical scaffolding of that idea. Fork it, rename what you want, delete what you don't need.

> **This is a template, not a product.** Everything here is subjective and intentionally incomplete. The whole point is that you edit `CLAUDE.md` and the folder conventions until they fit how you think.

---

## The problem this solves

The default way to use an LLM against your own documents is RAG. You drop files into a folder, ask a question, and the model chunks, embeds, retrieves, and synthesises on the fly. It works, but it has one big flaw: the model rediscovers your knowledge from scratch on every query. Nothing accumulates.

If a subtle question needs five sources stitched together, that stitching happens again, from zero, on every ask. Your "knowledge base" is really a pile of chunks, not knowledge.

## How this pattern fixes it

Two layers, kept strictly separate:

1. **`raw/` is immutable.** Every source you ingest (article, transcript, PDF, documentation) lives here in its original form. You never edit files in `raw/`. If a source gets updated, you add a new dated version alongside the old one.

2. **`wiki/` is LLM-maintained.** The agent builds and maintains summaries, entity pages, concept pages, and cross-topic syntheses here. You read and guide; the agent does the structural editing and cross-linking.

When you ask a question, you query the wiki, not the raw sources. The wiki is a **compounding artifact**: cross-references are already in place, contradictions have already been flagged, synthesis already reflects everything you've fed it. After 50 sources you have a rich, cross-linked knowledge base. After 500, you have something you could not build by hand.

A single file at the repo root, `CLAUDE.md`, is the schema. It tells the agent how to ingest, how to query, how pages should look, and how to maintain links. Without the schema the agent edits randomly. With it, the wiki stays coherent across hundreds of sources.

---

## Vault structure

```
.
├── CLAUDE.md           # schema that governs the agent (rename per tool; see below)
├── README.md           # this file
├── raw/                # immutable sources
│   ├── articles/
│   ├── docs/
│   ├── transcripts/
│   └── assets/
├── wiki/               # LLM-maintained
│   ├── sources/        # one page per ingested source
│   ├── entities/       # people, orgs, products, tools
│   ├── concepts/       # ideas, patterns, frameworks
│   ├── synthesis/      # cross-topic analyses, evolving views
│   ├── index.md        # high-level map
│   └── log.md          # append-only ingest log
├── global/             # cross-project wisdom (your own, not from sources)
│   ├── patterns.md
│   ├── gotchas.md
│   └── prompts.md
└── projects/           # per-project research (same shape as wiki/ if needed)
```

Two rules keep this sane. Break either one and the system drifts:

1. `raw/` is immutable. Never edit a source after ingesting. New version means new dated file.
2. `wiki/` is LLM-maintained. You read and guide; the agent does the bulk of structural edits.

---

## Setup

Works on any OS (Windows, macOS, Linux), with any markdown editor, with any agent that can read and write files.

### 1. Clone the vault

```bash
git clone <your-fork-url> brain
cd brain
```

Call the folder whatever you want. `brain`, `vault`, `notes`, whatever. It's just a directory of markdown files.

### 2. Pick a markdown editor (optional)

Anything that reads markdown works:

- **Obsidian**: nice backlinks and graph view, strong fit for this pattern. Open the folder as a vault.
- **VS Code** with a markdown extension: good if you already live there.
- **Logseq**: if you prefer outline-style.
- **Typora, iA Writer, plain Notepad, vim**: all fine.

The vault has no editor-specific config, so you can switch editors without touching any files.

### 3. Pick an AI agent and rename the schema file

The schema file is named `CLAUDE.md` because that's what Claude Code reads. If your agent reads a different file, just rename it. The contents stay the same.

| Agent              | Rename `CLAUDE.md` to        |
| ------------------ | ---------------------------- |
| Claude Code        | `CLAUDE.md` (keep)           |
| Cursor             | `.cursorrules` or `AGENTS.md`|
| Aider              | `CONVENTIONS.md`             |
| Gemini CLI         | `AGENTS.md`                  |
| Codex / Copilot CLI| `AGENTS.md`                  |
| Continue.dev       | see their docs               |

`AGENTS.md` is becoming a cross-tool convention, so when in doubt, use that.

### 4. Launch your agent from the vault root

```bash
cd brain
claude           # or: cursor ., aider, gemini, etc.
```

The agent loads the schema, and you're ready to ingest.

---

## How ingestion works

This is where the wiki compounds.

### The loop

1. You drop a source into `raw/`. Say a paper PDF into `raw/articles/2026-04-some-paper.pdf`, or a podcast transcript into `raw/transcripts/`.
2. You tell the agent: "Ingest this." The agent reads `CLAUDE.md` to know how.
3. The agent reads the full source.
4. The agent creates `wiki/sources/<slug>.md` with a structured summary (TL;DR, key claims, evidence, links back to the raw file).
5. The agent extracts entities (people, orgs, products, tools) and concepts (ideas, patterns). For each, it creates a new page under `wiki/entities/` or `wiki/concepts/`, or updates an existing one.
6. The agent adds **bidirectional** wiki links between the source page, the entities, and the concepts.
7. If the new source contradicts something already in the wiki, the agent flags it in the affected page under an "Open questions" or "Contested" heading instead of silently overwriting.
8. The agent appends one line to `wiki/log.md` recording what was ingested and what pages changed.
9. The agent shows you a summary and asks you to verify before committing.

### Why this compounds

Every ingest adds to the entity and concept pages that already exist. A page on "vector databases" gets denser and more connected with every new source that mentions them. Over time:

- Entity pages accumulate multi-source biographies and positions.
- Concept pages accumulate definitions, variants, contested points.
- Synthesis pages capture your evolving view, grounded in everything you've read.

None of this is possible with plain RAG, because plain RAG has nothing persistent to write to.

---

## How querying works

You ask the agent a question. It searches the **wiki, not the raw sources**, and answers with citations back to wiki pages (which in turn link back to the raw source they came from).

### Example

```
You: What are the main criticisms of RAG across the sources I've ingested?

Agent:
Three main criticisms show up across your wiki.

1. Rediscovery overhead: every query re-does synthesis from raw chunks.
   See [[concepts/rag-limitations]], drawn from [[sources/karpathy-llm-wiki-post]]
   and [[sources/rag-critique-2025]].

2. Chunking boundary problems: important context falls between chunks.
   See [[concepts/chunking-failure-modes]].

3. Retrieval relevance vs. semantic relevance: embedding similarity does not
   equal usefulness for the task. See [[concepts/embedding-pitfalls]].

The wiki has nothing on evaluation methods for RAG. If you want coverage there,
ingest a source on that topic.
```

Notice the last line. The agent is honest about what the wiki does not yet cover. That honesty is enforced by the schema in `CLAUDE.md` and is one of the main upgrades over a RAG system that will confidently hallucinate around gaps.

---

## Evolving the schema

The `CLAUDE.md` in this repo is a starter. It is **intentionally opinionated and intentionally incomplete**. You should edit it.

The schema co-evolves with your vault. The first version will feel rough. After a few ingests, you'll notice things going awkwardly: entity pages too sparse, summaries too long, cross-links not bidirectional, concept slugs inconsistent. Fix the schema, not the individual pages. The next ingest will be better. That feedback loop is the whole craft of this setup.

Things worth editing freely:

- Page templates and frontmatter fields.
- Ingest and query procedures.
- Tone, verbosity, and length rules for generated content.
- What counts as an entity vs. a concept in your domain.
- How strictly you want `raw/` treated.
- Your personal voice and preferences.

Treat `CLAUDE.md` like a living document, not a config file.

---

## Credits

The core idea is Andrej Karpathy's LLM Wiki pattern. This repo is one practical scaffolding of it. Variations are welcome and expected.

## License

MIT. Fork it, break it, tune it.
