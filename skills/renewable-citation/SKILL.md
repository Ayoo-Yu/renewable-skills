---
name: renewable-citation
description: >-
  Add Renewable Energy / Elsevier style citations to manuscript text by searching
  accepted energy journal titles from Elsevier Energy series, IEEE, and cross-disciplinary
  sources via CrossRef. Exports in ENW, RIS, BibTeX, or Zotero RDF. Use when the user
  asks for citations, references, supporting literature, or citation export for energy papers.
---

# Renewable Energy Citation Skill

Add well-targeted citations to manuscript text for Renewable Energy and other energy journals.

## Scope Filtering

Restrict to these journal families unless the user explicitly broadens:

**Tier 1 — Primary energy journals:**
- Renewable Energy, Applied Energy, Energy, Energy Conversion and Management
- Energy Policy, Journal of Cleaner Production, Solar Energy, Wind Energy
- IEEE Transactions on Sustainable Energy, IEEE Transactions on Power Systems
- IET Renewable Power Generation

**Tier 2 — AI/ML methodology journals:**
- Applied Soft Computing, Expert Systems with Applications, Neural Networks

**Tier 3 — Cross-disciplinary:**
- Nature Energy, Nature Communications, Science, Renewable and Sustainable Energy Reviews

## Workflow

1. Split text into citable claim units with segment IDs.
2. Translate Chinese claims into English concepts.
3. Search CrossRef for matching DOIs within scope.
4. Grade support: strong / partial / background / limiting.
5. Export in preferred format.

## Reference Format (Elsevier numbered)

```
[1] A. Author, B. Author, C. Author, Title, Journal Name Volume (Year) Pages.
    https://doi.org/10.xxxx/xxxxx
```

Rules: full author list, include DOI, abbreviated journal names per Elsevier.

## Red Lines

- Do not fabricate DOIs, volume, issue, pages, or journal names.
- Do not claim support that the citation does not provide.
- Flag predatory or low-quality sources.

## Related Files

| File | Purpose |
|------|---------|
| `references/journal-scope.md` | Accepted journal list |
| `references/search-strategy.md` | Search query construction |
| `references/ris-endnote.md` | RIS/ENW format specs |
| `scripts/nature_citation.py` | Citation search script |
