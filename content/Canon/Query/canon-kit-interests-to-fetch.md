---
type: Query
canon.Query.id: <canon/Query/canon-kit-interests-to-fetch>
canon.Query.title: "Interests waiting to be fetched"
canon.Query.description: "Every Interest not yet fetched: the librarian's inbox."
canon.Query.cue:
  - "Looking for Interests to search and fetch"
canon.Query.service: "git-lex"
canon.Query.kitManaged: true
---

# Interests waiting to be fetched

> **Delivered by the canon kit.** `git lex kit-update` replaces this file, so do not edit it. To
> change it, copy it to a new name of your own.

Run it as `git lex query '<canon/Query/canon-kit-interests-to-fetch>'`. One row per Interest whose `canon.stage.fetched` is not true.

```sparql
PREFIX canon: <https://subtexture.org/ontology/canon/>
SELECT ?interest
WHERE {
  ?interest a canon:Interest .
  FILTER NOT EXISTS { ?interest canon:stageFetched true }
}
ORDER BY ?interest
```
