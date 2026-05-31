# Renewable Energy Journal Style

Target: *Renewable Energy* (Elsevier, ISSN 0960-1481)

## Journal profile

- Interdisciplinary journal covering wind, solar, biomass, geothermal, hydrogen, and hybrid energy systems
- Publishes original research, reviews, and case studies
- Audience: engineers, researchers, and policy analysts in renewable energy
- Typical article length: 6000-10000 words (excluding references)
- Format: Elsevier numbered reference style

## Writing conventions

### Tone and register
- Direct, precise, engineering-oriented academic English
- Avoid literary or journalistic flourishes
- Prefer active voice for methods and results
- Use passive voice only when the agent is obvious or unimportant
- No mandatory British or American English; be consistent within the manuscript

### Sentence length
- Target average: 20-25 words per sentence
- Maximum recommended: 35 words; longer sentences should be split
- Energy papers tend to be more direct than biomedical Nature papers
- Quantitative claims benefit from shorter, crisper sentences

### Hedging calibration
Energy research claims should match evidence strength:

| Evidence strength | Typical phrasing |
|---|---|
| Strong quantitative result | "achieves", "demonstrates", "reduces RMSE by X%" |
| Comparative result | "outperforms", "shows improvement over" |
| Limited dataset result | "suggests", "indicates", "on the tested datasets" |
| Generalization claim | "may be applicable to", "is expected to generalize" |
| Mechanism speculation | "could be attributed to", "may reflect" |

### Section tense conventions
- **Abstract**: present tense for context and conclusions; past tense for methods and results
- **Introduction**: present tense for general facts; past tense for prior work findings
- **Methods**: past tense for what was done; present tense for established equations/models
- **Results**: past tense for findings
- **Discussion**: present tense for interpretation; past tense for referencing own results
- **Conclusion**: present tense for implications; past tense for summarizing findings

## Formatting specifics

### Figures and tables
- Numbered sequentially: Fig. 1, Fig. 2, Table 1, Table 2
- Color figures accepted and encouraged
- High resolution (300 dpi minimum for raster)
- Captions should be self-contained and descriptive
- Prefer vector formats (PDF, EPS) for line art

### Equations
- Numbered sequentially: (1), (2), (3)
- Define all symbols immediately after first use
- Use consistent notation throughout

### Units
- SI units throughout
- Wind speed: m/s
- Power: W, kW, MW
- Energy: Wh, kWh, MWh, GWh
- Air density: kg/m^3
- Rotor diameter: m
- Hub height: m

### References
- Elsevier numbered style: [1], [2], [3]
- Full author list (no et al. in reference list)
- Include DOI when available

### Common terminology conventions

| Preferred | Avoid |
|---|---|
| wind turbine | wind generator (unless specifically a generator) |
| wind farm / wind plant | wind park (unless quoting) |
| wind power forecasting | wind power prediction (acceptable but less standard) |
| wake effect / wake losses | turbulence behind turbine (imprecise) |
| rated power / rated wind speed | nominal power (context-dependent) |
| SCADA data | monitoring data (too vague when SCADA is used) |
| Mean Absolute Error (MAE) | absolute error (too vague) |
| Root Mean Square Error (RMSE) | root mean squared error (both acceptable) |

## Common overclaim patterns in energy papers

Watch for and flag these:

1. **Unwarranted generalization**: "can be applied to any wind farm" when only tested on 1-2 sites
2. **Overstated novelty**: "For the first time..." without thorough literature verification
3. **Cherry-picked metrics**: reporting only MAE when RMSE is worse
4. **Unfair baselines**: comparing against outdated methods while ignoring recent ones
5. **Implicit assumption of stationarity**: claiming long-term performance from short-term test data
6. **Conflating correlation with causation**: where a physical relationship exists, name it directly
