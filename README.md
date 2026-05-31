# renewable-skills

一套面向 **风电 + AI / 可再生能源** 研究者的 Claude Code 技能包，帮助完成学术论文的全流程：阅读、写作、润色、图表、文献检索、审稿回复和 PPT 制作。

改编自 [nature-skills](https://github.com/Yuan1z0825/nature-skills)（上海交大袁一哲），将其生物医学/Nature 系期刊定位替换为 **Renewable Energy** 等 Elsevier 能源期刊风格，并补充了风电领域的术语、图表类型和写作范式。

## Skill Index

| Skill | Status | Purpose | Trigger Keywords |
|-------|--------|---------|-----------------|
| [`renewable-reader`](skills/renewable-reader/README.md) | Stable | Full-paper bilingual Markdown reader with source anchors and figure grounding | "renewable reader", "中英文对照", "全文翻译", "原文对照" |
| [`renewable-polishing`](skills/renewable-polishing/README.md) | Stable | Academic prose polishing to *Renewable Energy* / Elsevier style | "polish", "润色", "academic writing", "RE style" |
| [`renewable-writing`](skills/renewable-writing/README.md) | Stable | Draft manuscript sections (abstract, intro, method, experiments) with wind energy templates | "write abstract", "draft introduction", "写论文", "论文写作" |
| [`renewable-figure`](skills/renewable-figure/README.md) | Stable | Publication-quality figures: wind roses, power curves, forecast plots, heatmaps, multi-panel layouts | "wind rose", "power curve", "forecast plot", "科研图" |
| [`renewable-citation`](skills/renewable-citation/README.md) | Beta | Citation search across energy journals, export BibTeX/RIS/ENW | "find citations", "search references", "找文献", "引用" |
| [`renewable-data`](skills/renewable-data/README.md) | Beta | Data Availability statements, FAIR checks, SCADA/ERA5 repository guidance | "data availability", "FAIR", "数据可用性" |
| [`renewable-response`](skills/renewable-response/README.md) | Beta | Point-by-point reviewer response letters for energy journal revisions | "response to reviewers", "审稿意见回复", "逐点回复", "修回信" |
| [`renewable-paper2ppt`](skills/renewable-paper2ppt/README.md) | Beta | Chinese PPTX decks from renewable energy research papers | "paper PPT", "journal club", "论文PPT", "汇报" |
| [`renewable-academic-search`](skills/renewable-academic-search/README.md) | Beta | Multi-source literature search (CrossRef, Scopus, arXiv) with MCP server | "search papers", "find articles", "搜论文", "文献检索" |

---

## Installation

### Claude Code

**Manual installation:**

```bash
git clone https://github.com/YOUR_USERNAME/renewable-skills.git
cd renewable-skills

# Install all skills
mkdir -p ~/.claude/skills
for d in skills/renewable-*; do
  cp -R "$d" ~/.claude/skills/
done

# Install shared core
cp -R skills/_shared ~/.claude/skills/
```

Then restart Claude Code and invoke naturally:

```text
Use the renewable-polishing skill to polish this abstract.
```

### Codex

```bash
mkdir -p ~/.codex/skills
for d in skills/renewable-*; do
  cp -R "$d" ~/.codex/skills/
done
```

### Other agents

Copy the whole skill directory into your prompt library. Each skill is self-contained with `SKILL.md` and `references/`.

---

## Skill Overview

### renewable-reader

Full-paper Chinese-English side-by-side Markdown reader. Reads PDFs, DOIs, or pasted text and produces `paper.md` with bilingual paragraph pairs, `source_map.json`, and extracted figures/tables. Preserves wind energy terminology (Cp, tip-speed ratio, SCADA, RMSE, etc.).

### renewable-polishing

Modular academic prose polishing targeting *Renewable Energy* journal style. Uses a static/dynamic split: versioned fragments for paper types, sections, languages, and journals; dynamic router loads only relevant fragments per request.

Key rules: direct engineering English, ≤35 word sentences, SI units, Elsevier numbered references [1][2][3], wind energy terminology consistency, 6-category overclaim detection.

### renewable-writing

Draft or rebuild manuscript sections from author-provided claims, results, notes, or Chinese drafts. Wind energy specific templates for:

- **Abstract**: 3 templates (challenge-contribution, insight-driven, multi-contribution)
- **Introduction**: 4 opening versions + 4 technical challenge patterns + 4 pipeline patterns
- **Method**: problem formulation, module triad (motivation/design/advantage), wind energy architecture
- **Experiments**: dataset description, baseline selection (persistence→LSTM→Transformer→SOTA), ablation design, wind energy visualizations

### renewable-figure

Publication-quality scientific figures for energy journals. Supports wind roses, power curves, forecast vs. actual plots, error distributions, benchmark comparison bars, feature importance heatmaps, and turbine layout visualizations. Multi-panel GridSpec layouts with consistent color palettes. Python (matplotlib/seaborn) and R (ggplot2/patchwork).

### renewable-citation

Search and add citations from Elsevier Energy series, IEEE, and cross-disciplinary sources via CrossRef. Segments text into citable units, grades support level, exports in BibTeX/RIS/ENW/Zotero RDF. Elsevier numbered reference format with full author lists and DOIs.

### renewable-data

Data Availability statements, FAIR metadata checks, and repository selection for energy research. Covers SCADA data (often restricted), ERA5/NREL (public), and code sharing. Includes Chinese author alignment for common data-sharing phrases.

### renewable-response

Point-by-point reviewer response letter drafting for energy journal revisions. Every comment gets a stable ID, classification, action mapping, and manuscript cross-reference. Supports Chinese author notes.

### renewable-paper2ppt

Transforms a research paper into a Chinese `.pptx` for journal club, group meeting, or seminar. Identifies paper type, selects key figures (wind roses, forecast plots, benchmark tables), writes Chinese slide content, runs self-review loop.

### renewable-academic-search

Multi-source literature search with MCP server. Searches CrossRef, arXiv, and Scopus in parallel. Citation verification, deduplication, and format conversion (.bib/.ris/.enw). Domain-specific keyword routing for wind power, forecasting, and energy system queries.

---

## Differences from nature-skills

| Aspect | nature-skills | renewable-skills |
|--------|--------------|-----------------|
| Target journal | Nature / Nature Communications | Renewable Energy / Applied Energy |
| Domain | Biomedical AI | Wind power + AI |
| Writing style | Nature lean, British English | Engineering direct, consistent English |
| Sentence limit | ≤30 words | ≤35 words |
| Reference style | Nature abbreviated | Elsevier numbered [1][2][3] |
| Figure types | Microscopy, cell imaging, survival curves | Wind roses, power curves, forecast plots, heatmaps |
| Data sources | PubMed, MeSH | Scopus, IEEE, CrossRef |
| Data repos | GenBank, GEO, SRA | Zenodo, NREL, Copernicus, figshare |
| Terminology | Gene/protein, clinical | Cp, SCADA, RMSE, wake effect, CRPS |

---

## Project Structure

```
renewable-skills/
├── README.md
├── LICENSE
├── skills/
│   ├── _shared/core/                # shared ethics, reader workflow, paper taxonomy
│   ├── renewable-reader/            # bilingual paper reader
│   ├── renewable-polishing/         # modular prose polishing (static/dynamic)
│   ├── renewable-writing/           # manuscript section drafting (static/dynamic)
│   ├── renewable-figure/            # scientific figure generation
│   ├── renewable-citation/          # citation search and export
│   ├── renewable-data/              # data availability and FAIR checks
│   ├── renewable-response/          # reviewer response letters
│   ├── renewable-paper2ppt/         # paper to Chinese PPTX
│   └── renewable-academic-search/   # multi-source literature search + MCP server
```

---

## Acknowledgements

- **nature-skills** by [Yuan Yizhe](https://github.com/Yuan1z0825) — original framework and skill architecture
- This project adapts the structure for renewable energy / wind power + AI

## License

MIT License
