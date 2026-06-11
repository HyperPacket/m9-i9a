# Integration 9A — Query Suite Notes

---

## Q1 — Authors at NeurIPS

**Intent:** Find every author who has at least one paper published at NeurIPS.

**Result:** 17 authors.
- :author000
- :author001
- :author100
- :author004
- :author111

## Q2 — Papers per topic

**Intent:** Summarize how many papers are tagged with each research topic.

**Result:** 24 topics.
- :topic_question-answering — 3 papers
- :topic_language-models — 6 papers
- :topic_vision-transformers — 8 papers
- :topic_summarization — 3 papers
- :topic_reinforcement-learning — 4 papers

## Q3 — Canonical coauthor pairs

**Intent:** List each unique pair of authors who co-authored at least one paper, once per unordered pair.

**Result:** 215 canonical pairs.
- (:author000, :author001)
- (:author000, :author100)
- (:author000, :author004)
- (:author000, :author111)
- (:author000, :author039)

## Q4 — Papers and DOIs

**Intent:** List every paper with its DOI when available, without dropping papers that lack a DOI.

**Result:** 80 papers (several with unbound DOI).
- :paper000 — 10.1000/p000
- :paper001 — (unbound)
- :paper002 — (unbound)
- :paper003 — 10.1000/p003
- :paper004 — (unbound)

## Q5 — Prolific authors (ASK)

**Intent:** Check whether any author has published more than 10 papers in the dataset.

**Result:** `true` — at least one author exceeds the 10-paper threshold.

## Q6 — 2023 papers with authors (CONSTRUCT)

**Intent:** Build a subgraph linking each 2023 paper to its authors via `:authoredBy` triples.

**Result:** 31 triples emitted.
- :paper004 :authoredBy :author100
- :paper026 :authoredBy :author071
- :paper004 :authoredBy :author001
- :paper021 :authoredBy :author011
- :paper033 :authoredBy :author061

## Q7 — Top 5 most-cited

**Intent:** Rank papers by their stored citation-count literal and return the top five.

**Result:** 5 rows (descending by `:citationCount`).
- :paper063 — 485
- :paper043 — 475
- :paper004 — 473
- :paper007 — 470
- :paper048 — 470

## Q8 — "Hinton" via SKOS

**Intent:** Find authors whose canonical or alternate SKOS label is exactly "Hinton".

**Result:** 2 authors.
- :author000 — matched via `skos:prefLabel "Hinton"`
- :author007 — matched via `skos:altLabel "Hinton"` (canonical name is "Noah salakhutdinov")
