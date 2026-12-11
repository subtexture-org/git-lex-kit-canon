---
type: Query
canon.Query.id: <canon/Query/canon-kit-texts-to-summarize>
canon.Query.title: "Texts waiting for a summary"
canon.Query.description: "Every converted Text not yet summarized: the summarizer's inbox."
canon.Query.cue:
  - "Looking for Texts to summarize"
canon.Query.service: "git-lex"
canon.Query.kitManaged: true
---

# Texts waiting for a summary

> **Delivered by the canon kit.** `git lex kit-update` replaces this file, so do not edit it. To
> change it, copy it to a new name of your own.

Run it as `git lex query '<canon/Query/canon-kit-texts-to-summarize>'`. One row per Text that is converted but whose `canon.stage.summarized` is not true.

```sparql
PREFIX canon: <https://subtexture.org/ontology/canon/>
SELECT ?text
WHERE {
  ?text a canon:Text ;
        canon:stageConverted true .
  FILTER NOT EXISTS { ?text canon:stageSummarized true }
}
ORDER BY ?text
```
