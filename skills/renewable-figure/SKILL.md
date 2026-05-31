---
name: renewable-figure
description: >-
  Submission-grade Renewable Energy / Elsevier journal figure workflow for Python or R.
  Use whenever the user asks to create, revise, audit, or polish manuscript figures for
  wind power, energy forecasting, or renewable energy papers. Supports wind roses, power
  curves, forecast plots, heatmaps, error distributions, and standard scientific chart types.
  If the user has not chosen Python or R, ask "Python or R?" and stop. Not for dashboards.
---

# Renewable Energy Figure Making Skill

A guide for producing publication-quality scientific figures for Renewable Energy and
other Elsevier energy journals. Every figure starts from a claim, an evidence hierarchy,
and a review-risk check before code or aesthetics.

## First move: figure contract before plotting

1. **What claim does this figure support?**
2. **What is the evidence hierarchy (overview -> deviation -> relationship)?**
3. **What chart type best serves this evidence?**
4. **Export format:** SVG primary, PNG at 300 dpi secondary.
5. **Backend:** Python or R? (ask if unclear)

## Mandatory rcParams (Python)

```python
plt.rcParams['font.family'] = 'sans-serif'
plt.rcParams['font.sans-serif'] = ['Arial', 'DejaVu Sans', 'Liberation Sans']
plt.rcParams['svg.fonttype'] = 'none'
plt.rcParams['figure.dpi'] = 150
plt.rcParams['savefig.dpi'] = 300
plt.rcParams['savefig.bbox'] = 'tight'
```

## Renewable Energy Chart Types

### Wind Rose
```python
from windrose import WindroseAxes
ax = WindroseAxes.from_ax()
ax.bar(wind_direction, wind_speed, normed=True, opening=0.8, edgecolor='white')
ax.set_legend(title='Wind speed (m/s)')
```

### Power Curve
```python
plt.scatter(wind_speed, power_output, s=1, alpha=0.3, c='steelblue')
plt.xlabel('Wind speed (m/s)'); plt.ylabel('Power output (kW)')
plt.axhline(y=rated_power, color='red', linestyle='--', label='Rated power')
```

### Forecast vs Actual
```python
plt.plot(time, actual, label='Actual', color='black', linewidth=0.8)
plt.plot(time, forecast, label='Forecast', color='steelblue', linewidth=0.8)
plt.fill_between(time, lower, upper, alpha=0.2, color='steelblue', label='95% CI')
plt.xlabel('Time'); plt.ylabel('Wind power (MW)')
```

### Error Distribution
```python
plt.boxplot(errors, labels=methods)
plt.ylabel('Absolute Error (MW)')
```

### Benchmark Comparison Bars
```python
fig, ax = plt.subplots(figsize=(10, 5))
for i, method in enumerate(methods):
    ax.bar(x + i*width, rmse_values[i], width, label=method)
ax.set_ylabel('RMSE (MW)'); ax.legend()
```

### Scatter (Predicted vs Actual)
```python
plt.scatter(actual, predicted, s=5, alpha=0.5, c='steelblue')
plt.plot(lims, lims, 'r--', linewidth=1, label='Perfect prediction')
plt.xlabel('Actual (MW)'); plt.ylabel('Predicted (MW)')
```

### Heatmap (Feature Importance)
```python
sns.heatmap(data, cmap='YlOrRd', annot=True, fmt='.2f')
```

## Multi-Panel Rules

1. Three-level hierarchy: overview -> deviation -> relationship
2. GridSpec for flexible layouts
3. Panel labels: (a), (b), (c) top-left
4. Shared legend for same method colors
5. Consistent color scheme across panels

## Export Standards

| Format | Settings |
|--------|----------|
| SVG | Primary vector format |
| PDF | Alternative vector |
| PNG | 300 dpi minimum |

## QA Checklist

- [ ] Every panel supports a specific claim
- [ ] No redundant panels
- [ ] Axis labels include units (m/s, MW, %)
- [ ] Fonts readable at journal column width
- [ ] Legend does not overlap data
- [ ] Color not the only encoding
- [ ] Caption self-contained

## Related Files

| File | Purpose |
|------|---------|
| `references/api.md` | Color palette, helper functions |
| `references/design-theory.md` | Typography, layout rules |
| `references/chart-types.md` | Detailed chart reference |
| `references/common-patterns.md` | Common patterns |
| `references/tutorials.md` | End-to-end walkthroughs |
