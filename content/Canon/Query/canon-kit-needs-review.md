---
type: Query
canon.Query.id: <canon/Query/canon-kit-needs-review>
canon.Query.title: "Documents that need a human"
canon.Query.description: "Every document flagged as ambiguous, waiting for a human to look."
canon.Query.cue:
  - "Looking for what needs a human's review"
canon.Query.service: "git-lex"
canon.Query.kitManaged: true
---

# Documents that need a human

> **Delivered by the canon kit.** `git lex kit-update` replaces this file, so do not edit it. To
> change it, copy it to a new name of your own.

Run it as `git lex query '<canon/Query/canon-kit-needs-review>'`. One row per document whose `canon.stage.needsReview` is true.

```sparql
PREFIX canon: <https://repolex.ai/ontology/kit/canon/>
SELECT ?document
WHERE {
  ?document canon:stageNeedsReview true .
}
ORDER BY ?document
```
