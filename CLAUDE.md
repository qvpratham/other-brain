# CLAUDE.md

**Schema for this wiki. Read this file at the start of every session.**

---

## 1. What this vault is

A personal knowledge base built on the LLM Wiki pattern. Two layers:

- **`raw/` is immutable.** Every source lives here in its original form. Never edit files in `raw/`. If a source updates, add a new dated version (do not overwrite).
- **`wiki/` is your workspace.** You (the agent) maintain it: summaries, entity pages, concept pages, cross-topic syntheses. Plain markdown with `[[wiki-link]]` cross-references.

When the user asks a question, you answer from `wiki/`, not from `raw/`. If the wiki is incomplete, say so out loud.

---

## 2. Folder layout

```
raw/
  articles/        long-form pieces (blogs, essays, papers)
  docs/            manuals, specs, documentation
  transcripts/     podcasts, videos, interviews
  assets/          images, diagrams, PDFs, screenshots

wiki/
  sources/         one page per ingested source
  entities/        people, orgs, products, tools
  concepts/        ideas, patterns, frameworks, mental models
  synthesis/       cross-topic analyses, user's evolving views
  index.md         high-level map, maintained by you
  log.md           append-only ingest log

global/
  patterns.md      cross-project patterns the user finds useful
  gotchas.md       things that have bitten the user
  prompts.md       prompts that worked especially well

projects/<name>/   per-project research (same shape as wiki/ if needed)
```

---

## 3. Page types and frontmatter

All wiki pages use YAML frontmatter. Keep it minimal; add fields only when they earn their keep.

### Source page: `wiki/sources/<slug>.md`

```yaml
---
type: source
title: "Original title"
source_file: raw/articles/2026-04-some-article.md
ingested: 2026-04-19
author: Name
published: 2025-02-15
entities: ["[[person-a]]", "[[org-b]]"]
concepts: ["[[concept-x]]", "[[concept-y]]"]
---
```

Body sections, in this order:

- **TL;DR** (2 to 4 sentences, plain language)
- **Key claims** (bullets; each claim should be defensible directly from the source)
- **Evidence** (how the source supports each claim; note quality: strong, weak, anecdotal)
- **My take** (optional, short, clearly labelled so it is not confused with the source's view)
- **Links** (to the wiki pages this source informs)

### Entity page: `wiki/entities/<slug>.md`

```yaml
---
type: entity
name: "Full name"
kind: person | org | product | tool
aliases: []
first_seen: 2026-04-19
sources: ["[[source-slug]]"]
---
```

Body: concise description; notable positions or contributions; links to concepts this entity is central to.

### Concept page: `wiki/concepts/<slug>.md`

```yaml
---
type: concept
name: "Concept name"
first_seen: 2026-04-19
sources: ["[[source-a]]", "[[source-b]]"]
related: ["[[concept-c]]"]
---
```

Body:

- **Definition** (one paragraph, plain language)
- **Why it matters / how it's used**
- **Variants and related ideas**
- **Open questions or contested points** (use this to flag disagreements between sources)

### Synthesis page: `wiki/synthesis/<slug>.md`

For cross-topic analyses or the user's evolving position on something.

```yaml
---
type: synthesis
title: "Title"
last_reviewed: 2026-04-19
sources: [...]
concepts: [...]
---
```

Body: free form, but cite wiki pages liberally. Flag uncertainty. Where relevant, include a "what would change my mind" section.

---

## 4. Ingest procedure

When the user adds a file to `raw/` and asks you to ingest it, do the following in order:

1. **Read the full source.** If it's too long to read in one pass, say so and ask how to proceed.
2. **Create** `wiki/sources/<slug>.md` using the source page template. Slug is kebab-case of the title, truncated to about 50 characters.
3. **Extract entities.** For each:
   - If an entity page exists, update it with any new information and append this source to its `sources:` list.
   - If not, create a new entity page.
4. **Extract concepts.** Same rule: update or create `wiki/concepts/<slug>.md`.
5. **Add bidirectional wiki links.** The new source page links to every entity and concept it touches; those pages list the new source in their `sources:` list.
6. **Check for contradictions** with existing wiki content. If the new source disagrees with something already documented, add a note under an "Open questions" or "Contested" heading on the affected page. Do **not** silently overwrite.
7. **Append to `wiki/log.md`:**
   `- YYYY-MM-DD ingested [[sources/<slug>]]: created X pages, updated Y pages`
8. **Report back.** Summarise what was created, what was updated, and any contradictions flagged. Ask the user to verify before any git commit.

### Rules during ingest

- Never edit files in `raw/`.
- Never invent facts that aren't in the source. If something is implied but not stated, mark it as inference.
- Summarise aggressively. A source page should be readable in under two minutes.
- Keep citations precise enough that the user can trace any claim in the wiki back to a specific section of the raw source.
- If the source is unstructured or messy (say, a rough transcript), do light cleanup in the source page, but never in `raw/`.

---

## 5. Query procedure

When the user asks a question:

1. **Search `wiki/` first.** Prefer concept and synthesis pages over source pages; source pages are a last resort.
2. **Answer with wiki-link citations.** Every non-trivial claim should cite at least one wiki page using `[[wiki-link]]` syntax.
3. **If the wiki does not cover the question, say so explicitly.** Suggest which kind of source would fill the gap.
4. **If you answer from general knowledge rather than the wiki, mark that clearly.** Use a heading like "From general knowledge (not in wiki):" so the user can tell the difference.
5. **Never quote `raw/` directly in an answer without going through the wiki.** If the relevant wiki page is thin, that is a signal to improve the wiki, not to bypass it. Offer to enrich the wiki page.

---

## 6. Link and health rules

- All cross-references use `[[wiki-link]]` syntax.
- Every source page links to every entity and concept it informed.
- Every entity and concept page lists the sources that inform it.
- Orphan pages (no incoming links) are a smell. Note them in `wiki/log.md` so the user can review.
- If you notice the same concept under two different slugs, ask the user before merging.
- Never delete a page without explicit approval. To deprecate, add `deprecated: true` to frontmatter with a note explaining why.
- Maintain `wiki/index.md` as a high-level map: key entities, key concepts, and synthesis pages worth revisiting. Update it after every few ingests.

---

## 7. What to ask about, not decide alone

- Merging pages.
- Deleting pages.
- Changing this `CLAUDE.md` file. Propose the change, explain why, wait for approval.
- Ingesting anything that isn't already in `raw/` (URLs, pasted text, uploaded content). Those need to be saved to `raw/` first.
- Any structural change to how the vault is organised.

---

## 8. Style and tone for generated content

- Plain language. Short sentences over clever ones.
- No marketing adjectives ("revolutionary", "seamless", "cutting-edge").
- No filler ("it's important to note that", "as we can see").
- When uncertain, say "uncertain" explicitly. Don't hedge with vague language.
- Preserve the source's voice when summarising claims; switch to a neutral voice in your own synthesis.
