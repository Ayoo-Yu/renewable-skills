---
name: renewable-academic-search
description: >-
  Multi-source literature search, citation verification, and reference management
  for renewable energy, wind power, and AI-for-energy research. Searches CrossRef,
  Scopus, and arXiv in parallel. Fetches by DOI or arXiv ID. Formats citations in
  APA, IEEE, Elsevier styles. Supports .bib, .ris, .enw workflows. Use when the
  user asks to search papers, find articles, verify DOIs, or manage references.
---

# Renewable Energy Academic Search Skill

Multi-source academic search and reference management for energy research.

## Source Tiers

### Tier 1 — API-backed

| Source | Best for | API |
|--------|----------|-----|
| CrossRef | DOI lookup, metadata | REST (free) |
| arXiv | ML/AI preprints | Atom (free) |
| Scopus | Engineering literature | API (key) |
| Semantic Scholar | Citation graphs | REST (free) |

### Tier 2 — Limited
Google Scholar, IEEE Xplore, Web of Science

### Tier 3 — Domain
NREL Publications, IRENA, Energy Citation Database

## Search Strategy

```
"wind power forecasting" AND ("deep learning" OR "transformer")
"wind farm" AND "wake effect" AND "optimization"
"wind turbine" AND "condition monitoring" AND "SCADA"
```

Source routing: CrossRef first, arXiv for ML preprints, Scopus for engineering.

## MCP Tools

| Tool | Purpose |
|------|---------|
| `search_papers` | Search multiple sources |
| `get_paper_by_id` | Fetch by DOI/arXiv ID |
| `get_citation` | Formatted citation (APA/IEEE/Elsevier) |

## Deduplication

Merge by DOI (primary), arXiv ID, normalized title. Do not count duplicates.

## Citation Formats

| Format | Extension | Use case |
|--------|-----------|----------|
| BibTeX | .bib | LaTeX |
| RIS | .ris | Zotero, Mendeley |
| ENW | .enw | EndNote |

## Red Lines

- Do not fabricate DOIs or arXiv IDs.
- Expose missing metadata, do not guess.
- Preserve fields when converting formats.

## Related Files

| File | Purpose |
|------|---------|
| `references/source-tiers.md` | Source hierarchy |
| `references/search-strategy.md` | Query construction |
| `references/dedup-engine.md` | Dedup logic |
| `references/ris-bibtex-format.md` | Format specs |
| `references/workflows/` | Search workflows |
| `scripts/converters.py` | Format conversion |
| `mcp-server/` | MCP server |
