---
{"dg-publish":true,"permalink":"/sennun/radical-list-tagged/","tags":["Sennun"],"dg-note-properties":{"tags":["Sennun"]}}
---

> [!info] Comprehensive list of radicals grouped by category.

[[Sennun/Radical List (A-Z)\|Sort: Only by A-Z]]
[[Sennun/Glossary/Glossary (Tagged)\|Show All Words]]


```base
views:
  - type: cards
    name: Table
    filters:
      and:
        - file.path.startsWith("Sennun/Glossary/")
        - file.tags.contains("radical")
    groupBy:
      property: tags
      direction: ASC
    order:
      - file.name
      - keyword
      - kanji
      - symbol
    sort: []
    image: note.feature
    imageFit: contain
    imageAspectRatio: 0.65
    cardSize: 140

```
