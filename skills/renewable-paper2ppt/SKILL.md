---
name: renewable-paper2ppt
description: Build a complete but efficient Chinese PPTX presentation from a scientific paper in renewable energy, wind power, energy forecasting, or AI-for-energy research. Use this skill whenever the user asks to make slides/PPT/PPTX for journal club, group meeting, paper sharing, thesis seminar, department report, or academic presentation from a research paper in energy systems.
---

# Purpose
Transform a scientific paper or paper-derived notes into a complete Chinese, figure-integrated PPTX presentation package for renewable energy and wind power research.

The skill must not stop at an outline or script. The expected end product is a real `.pptx` deck.

Use this skill for papers across energy research fields, including:
- wind power forecasting and resource assessment
- solar energy prediction and optimization
- renewable energy integration and grid stability
- AI/ML applications in energy systems
- wind turbine performance and condition monitoring
- wake effect modelling and wind farm layout optimization
- energy storage and hybrid systems
- smart grid and demand response
- reviews and perspectives on renewable energy topics

# Core Principle
Use the paper's scientific argument as the presentation spine.

The default slide logic should help the audience answer, in order:
1. Why does this problem matter?
2. What gap or bottleneck does the paper address?
3. What did the authors do?
4. What is the key evidence?
5. Why should we trust the result?
6. What is new, reusable, or broadly meaningful?
7. Where are the boundaries and open questions?

# Lean Operating Mode
Default to the lowest-overhead workflow that still produces a usable PPTX.

Do:
- read only the source material needed to understand the paper's argument,
- extract only figures/tables that will actually appear in the deck,
- create the PPTX as the primary deliverable,
- design slides with varied, evidence-led composition,
- prevent text overflow by writing shorter on-slide copy,
- run at least one self-audit and correction pass,
- write a short QA report.

## Toolchain Policy
Use a cross-platform Python-first stack:
- PyMuPDF for metadata, text extraction, page rendering, and page-level crops,
- Pillow for figure crops and lightweight preview images,
- python-pptx for slide authoring and PPTX-safe editing,
- zipfile plus a reopen pass through python-pptx for package validation.

# Accepted Inputs
The skill may receive:
- a full paper PDF
- supplementary figures or tables
- Word or markdown converted paper text
- abstract + results + figure legends
- structured reading notes
- manually pasted article content
- a user-provided PPTX template

Default output language is simplified Chinese. Preserve technical terms, abbreviations, model names, dataset names (SCADA, ERA5, NREL, EIA, etc.), equations, and statistical terms in English.

# Workflow

## Step 1. Read and extract source material
Extract: title, authors, journal, year, DOI, paper type, central problem, main claim, study design, key methods, main results, key figures/tables, validation analyses, limitations, and broader meaning.

Do not invent missing numbers, mechanisms, datasets, or figure details.

## Step 2. Classify the paper before designing slides
Identify the paper type:
- forecasting / prediction paper
- methods / algorithm / tool paper
- resource assessment / dataset paper
- wind turbine performance / condition monitoring study
- wake effect / wind farm optimization study
- energy system integration study
- benchmark / evaluation paper
- review / perspective / commentary

Choose the best presentation logic:
- `claim-first`: one strong central claim
- `question-to-evidence`: mechanism and discovery
- `problem-to-solution`: methods and engineering
- `workflow-to-validation`: datasets and benchmarks
- `evidence-map`: reviews and perspectives

## Step 3. Build the Chinese presentation plan
Default length: 12-16 slides for a 15-20 minute report.

Structure:
1. 标题页
2. 研究背景
3. 知识缺口 / 技术瓶颈
4. 论文核心问题与主张
5. 研究设计 / 技术路线
6. 关键证据1
7. 关键证据2
8. 关键证据3
9. 验证或稳健性证据
10. 方法优势 / 综合框架
11. 创新点与可复用价值
12. 局限性与未解决问题
13. 总结与讨论

## Step 4. Select figures as evidence, not decoration
Prioritize:
- wind rose diagrams, power curves, turbulence intensity maps
- prediction vs. actual time-series plots
- error distribution and benchmark comparison plots
- heatmaps (feature importance, spatial/temporal patterns)
- model architecture diagrams
- ablation study tables
- wind farm layout and wake effect visualizations

## Step 5. Extract and prepare figure assets
- extract only selected figures from the PDF
- crop relevant panels when full figures are too dense
- save under `output/assets/figures/`
- record traceability in `output/asset_manifest.md`

## Step 6. Write slide-by-slide content
For each slide: Chinese title, purpose, layout, 3-4 concise Chinese bullets, figure asset, Chinese caption, core takeaway, speaker note.

### Text budget
- title: one line
- normal slide: 2-3 bullets, ~18 Chinese chars each
- result slide: 1 interpretation sentence + 2 callouts max

### Layout rules
- no fixed 50/50 split
- asymmetric when one side dominates
- let figures own the page when they carry evidence
- vary composition across slides

### Title rule
Use conclusion-style titles. Prefer "所提方法在多步预测中显著优于基准模型" over "Results".

## Step 7. Build the actual PPTX deck
- use python-pptx
- 16:9 widescreen
- Chinese titles, bullets, captions, speaker notes
- source labels for figure slides
- consistent typography

## Step 8. Self-review and revision loop
1. Inspect generated PPTX and assets
2. Write defect list (high/medium/low severity)
3. Correct all high and medium issues
4. Regenerate PPTX
5. Update `output/qa_report.md`

## Step 9. Final verification
- reopen PPTX, check slide count, embedded media, notes, shape bounds

# Paper-Type Guidance

## Forecasting / prediction papers
problem-to-solution arc: bottleneck → method → architecture → evaluation → baselines → ablation → implications

## Resource assessment / dataset papers
workflow-to-validation arc: need → design → workflow → landscape → validation → insights → access

## Reviews and perspectives
evidence-map arc: why now → framework → themes → controversy → synthesis → future

# Style Rules
- clean white or light background
- dark readable text, 1-2 muted accent colors
- figure-first result slides
- no decorative stock images or gradients
- Chinese for oral academic reporting
- preserve technical English terms

# Output Files
1. `output/final_presentation_cn.pptx` — main deliverable
2. `output/qa_report.md` — quality report
3. `output/assets/figures/` — extracted figure assets
4. `output/asset_manifest.md` — figure traceability (omit if no external assets)

# Quality Rules
- Build the `.pptx` whenever tooling is available
- Do not fabricate results, methods, numbers, or figure details
- Do not overload slides with text
- Ensure figures are readable at presentation scale
- Run at least one self-review pass
