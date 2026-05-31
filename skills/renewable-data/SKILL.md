---
name: renewable-data
description: >-
  Prepare, audit, or revise Data Availability statements, data repository plans,
  dataset citations, and FAIR metadata checks for Renewable Energy and Elsevier
  energy journal submissions. Use when the user asks about data availability,
  repository selection, FAIR compliance, SCADA data sharing, or dataset citation.
---

# Renewable Energy Data Availability Skill

Prepare and audit data statements, repository plans, and FAIR checks for energy journals.

## Energy Data Sources

| Data type | Typical source | Access |
|-----------|---------------|--------|
| SCADA data | Wind farm operator | Often restricted |
| NWP forecasts | ECMWF, GFS, ERA5 | Public (licensed) |
| Wind resource | NREL WIND Toolkit, Global Wind Atlas | Public |
| Power system | ENTSO-E, EIA, grid operators | Varies |
| Meteorological | NOAA, Copernicus | Public |
| Reanalysis | ERA5, MERRA-2 | Public |

### Recommended repositories

Zenodo, figshare, Dryad, NREL Data, Copernicus Data Store, IEEE DataPort, Mendeley Data.

## Data Availability Statement Patterns

### Fully public
```
Data are publicly available from [repository] (doi: [DOI]).
ERA5 data accessed via Copernicus Climate Data Store.
```

### Partially restricted (SCADA)
```
SCADA data are proprietary, provided by [operator] under NDA.
Aggregated statistics in Supplementary Material. Public
meteorological data from ERA5 (doi: [DOI]).
```

### Code available
```
Source code at [GitHub] (doi: [Zenodo DOI]) under MIT license.
```

## FAIR Checklist

- [ ] **Findable:** DOI, descriptive title, energy keywords
- [ ] **Accessible:** HTTPS, clear access conditions
- [ ] **Interoperable:** CSV/NetCDF/HDF5, SI units, variable definitions
- [ ] **Reusable:** CC-BY/MIT license, data dictionary, provenance, version

## Chinese Author Alignment

| Chinese | English | Avoid |
|---------|---------|-------|
| 数据可应要求获取 | Available from [repo] at [DOI] | "on request" |
| 原始数据 | Raw data | original data |
| 公开数据库 | [Database name] with DOI | just "public" |
| 限制数据 | Restricted due to [reason] | just "restricted" |

## Red Lines

- Do not fabricate DOIs or repository URLs.
- Do not promise public access for proprietary data.
- Flag unshareable data with restriction reason.
- Every dataset in the paper must appear in Data Availability.

## Related Files

| File | Purpose |
|------|---------|
| `references/fair-metadata-checklist.md` | FAIR checklist |
| `references/repository-and-identifiers.md` | Repository guide |
| `references/statement-patterns.md` | Templates |
| `references/policy-principles.md` | Elsevier data policy |
| `references/chinese-author-alignment.md` | Translation guide |
