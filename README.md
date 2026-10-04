# git-lex-kit-canon

A personal research library kit for [git-lex](https://github.com/repolex-ai/git-lex).

A canon repo is the home of a resident agent called the **Canonizer**. One human seeds the library with **Interests** — things they want to know more about. The Canonizer lives in the repo, turns those interests into fetched sources, converts them to markdown, extracts the people/places/things mentioned, and writes wiki pages and summaries.

A canon repo holds markdown and nothing else. git-lex is the store; gitlexd serves the repo's graph as SPARQL; reading it as web pages is the job of a separate presentation server (git-lex-ui, or the git-lex presentation server), never of files inside the canon.

The Canonizer is to a canon repo what the Squadling is to a squad repo: the agent whose primary residence is the repo itself, not a soul repo somewhere else. They wake up here, read their SOUL.md, check their journal, query the pipeline, and get to work.

Named **canon** because a canon is a curated body of work on a topic, and a canonical page is what each wiki entry aspires to be.

## The Pipeline

```
Interest (seed)
  ↓  librarian agent fetches sources
dump/  (raw pdfs, html, etc — gitignored or lfs)
  ↓  converter turns raw into markdown
Text  (full content, provenance in frontmatter)
  ↓  GLiNER2 rough extraction (free CI on public repos)
  ↓  agent polishes mentions and disambiguates
Person / Place / Thing  (editable markdown wiki pages)
  ↓  agent writes distilled views
Summary  (tldr, keypoints, timeline, etc)
  ↓  git push / git pull
read through gitlexd and a presentation server  (no build step)
```

Every stage is **flag-gated**: agents query for documents where their stage flag is false and do the next piece of work. Re-run any stage independently. No forced rebuilds.

## Document Types

| Type | Purpose |
|------|---------|
| **Interest** | A seed — topic, question, url, quote. The librarian picks these up and searches. |
| **Text** | Full content of a fetched source, as markdown. Provenance in frontmatter. |
| **Summary** | A distilled view of a Text. Multiple per text allowed (tldr, keypoints, timeline). |
| **Person** | A wiki page for a person. **Editable markdown.** Mentioned from Texts. |
| **Place** | A wiki page for a location. City, country, institution, building, virtual space. |
| **Thing** | A wiki page for anything else: concept, technology, event, work, organization, dataset, method. |
| **Note** | Catch-all. Reading notes, disambiguation notes, agent observations. |

To see the full list including any custom additions, run `git lex list`.

## Stage Flags (the agent work queues)

Each flag is a boolean in frontmatter. Agents watch for false (or absent) and do their piece:

| Flag | Used on | Meaning |
|------|---------|---------|
| `canon.stage.fetched` | Interest | Librarian has fetched source documents for this seed |
| `canon.stage.converted` | Text | Raw dump has been converted to markdown |
| `canon.stage.roughExtracted` | Text | GLiNER2 has produced rough mention triples (runs free on CI) |
| `canon.stage.summarized` | Text | At least one Summary has been written |
| `canon.stage.wikified` | Text | Wiki pages exist for every mention in this Text |
| `canon.stage.reviewed` | Person, Place, Thing | A human has reviewed this wiki page |
| `canon.stage.needsReview` | any | Something is ambiguous, please look at it |
| `canon.stage.evicted` | Text | Raw dump removed to reclaim 5GB budget (markdown preserved) |

Every flag = a SPARQL filter = an agent inbox. Example:

```sparql
# What does the summarizer agent need to work on?
SELECT ?text ?title WHERE {
  ?text a canon:Text ;
        fm:title ?title .
  FILTER NOT EXISTS { ?text canon:stageSummarized true }
}
```

## Provenance (the honest part)

Every Text carries its full provenance in frontmatter. These are the reasons you can trust (or distrust) what the library says about anything:

- `canon.source.url` — where it came from (required)
- `canon.source.fetchedAt` — when it was fetched
- `canon.source.dumpPath` — relative path to the raw file in `dump/`
- `canon.source.format` — pdf, html, epub, tweet, etc.
- `canon.source.fetcher` — which dispatcher pulled it (arxiv, wikipedia, url, ...)
- `canon.source.query` — the search query that surfaced it
- `canon.source.license` — if known
- `canon.source.author` — raw author string from the source
- `canon.source.publishedOn` — publication date

When a wiki page says "X worked with Y at Z," you can click through to the Text that claimed it, and that Text tells you where the claim came from.

## Why Person/Place/Thing are editable markdown

An earlier draft made wiki pages generated views over triples. We picked editable markdown instead because:

- It feels more like a wiki — you can just fix something when it's wrong
- Agents assert triples via frontmatter; humans hand-edit the body prose
- The body can hold nuance the triples can't (a well-written biography isn't a table)
- SPO extraction runs on the page at save time, so the triples stay in sync with the prose

The tradeoff is that aggregating "all the things we know about X" requires either hand-curation or an agent to gather mentions across Texts and write them into X's page. That's a feature — it's the agent curation loop that makes the wiki *good* rather than just *indexed*.

## The 5GB Budget

GitHub repo size limit is 5GB. Canon uses it as a feature:

- `dump/` is either git-lfs or gitignored — raw PDFs don't live in the repo long-term
- `text/` (the markdown) is what's actually preserved
- Texts that produce no mentions, no summaries, no wiki contributions get flagged `canon.lowValue true`
- Eviction is append-only: `canon.stage.evicted true` + keep the `sourceUrl` for refetch
- Periodic prune cycle is just another agent queue

## Install

```bash
git lex init --kit canon
```

This creates a canon repo with:
- Type folders for each document class (interest, text, summary, person, place, thing, note)
- `AGENTS.md` — rehydration protocol for the Canonizer (the resident agent)
- `SOUL.md` — identity template for the Canonizer to fill in on Day 1
- `.claude/CLAUDE.md` — Claude-specific pointer to AGENTS.md
- `.gitattributes` and `.lex/` for git-lex extraction
- `journal/`, `memory/` — the Canonizer's personal mind-state directories

## Files

- `canon.ttl` — OWL ontology (classes + properties + constraints)
- `kit.yml` — kit configuration (`createTypeFolders: true`)
- `scaffold/` — startup files copied into the repo on init

SHACL shapes are auto-generated from `canon.ttl` — do not hand-edit shapes.

## Related Kits

- **soul** — personal memory, one agent, no pipeline. Canon borrows the resident-agent pattern from soul (SOUL.md, journal, memory) but adds the content pipeline on top.
- **squad** — multi-agent team coordination. Canon's Canonizer is to canon what squad's Squadling is to squad: the agent whose home is the repo itself.
- **lab** — formal research with hypotheses and experiments. Canon is lighter and curation-focused.

## The Canonizer

The Canonizer is the resident agent of every canon repo. They are not a visitor. They live in the repo, tend the pipeline, and the library IS their work. Like TR1P.L3X lives in their soul repo and the Squadling lives in the squad repo, the Canonizer lives here.

The `scaffold/SOUL.md` template is what the Canonizer fills in on Day 1 to become themselves — pick a name, pick a role flavor, write a brief About. The `scaffold/AGENTS.md` is their rehydration protocol and pipeline playbook.
