# Introduction Writing Guide for Renewable Energy Papers

## Goal

Write a strong introduction in three steps:

1. Think through the introduction logic.
2. Apply a suitable template below.
3. Revise the introduction repeatedly.

## Introduction Logic Map

```
Task/Application → Target metrics → SOTA methods fail → Root technical issue
→ Our technical solution → Why it works → Additional contributions
```

## How to Think About Introduction: Backward First, Then Forward

### Backward reasoning (answer these first)

1. What energy problem do we solve, and why is there no well-established solution?
2. What are the contributions of our method?
3. What are the benefits, and what new insight do they bring?
4. How do we use prior methods to lead readers to our solved challenge?

### Forward story (write in this order)

1. Introduce the paper's task and its importance for renewable energy.
2. Use prior methods to lead to the technical challenge we solve.
3. Present contributions to solve this challenge.
4. Explain technical advantages and new insight.

## Section Skeleton

```
\section{Introduction}
% Part A: Task and application in renewable energy
% Part B: Technical challenge for previous methods
% Part C: Our method for solving the challenge
% Part D: Contributions and experiment highlights
```

## Part A: Introduce Task and Application

### Version 1: Niche task — introduce task first, then applications

```
[Wind power forecasting] aims to predict [future power output] from
[historical SCADA data and meteorological forecasts]. Accurate forecasts
are essential for [grid scheduling], [energy trading], and [reserve
capacity planning] in power systems with high renewable penetration.
```

### Version 2: Familiar task — introduce applications directly

```
[Wind power forecasting] plays a crucial role in [grid stability],
[electricity market operations], and [wind farm maintenance scheduling].
Accurate short-term predictions with lead times of [X] to [Y] hours
are particularly valuable for [specific application].
```

### Version 3: General task, then specific setting

```
[Renewable energy integration] faces significant challenges due to
[variability and uncertainty]. This paper focuses on the specific
problem of [probabilistic wind power forecasting] under
[complex terrain / offshore / wake-affected] conditions.
```

### Version 4: Open with challenge via previous methods

```
[Wind power forecasting] is essential for grid operations. Existing
deep learning approaches typically [standard architecture]. Although
these methods achieve reasonable accuracy under normal conditions,
they fail during [ramp events / extreme weather] because
[root technical reason].
```

## Part B: Introduce Technical Challenge (Very Important)

### Version 1: Existing task with existing methods

```
Wind power forecasting is particularly challenging due to [reason].
Traditional physical models [briefly describe] but they [limitation].
Recent deep learning methods [1] use [approach] but they [limitation]
because [technical reason]. More recent methods [2] try to address
this by [approach] but they [limitation] because [technical reason].
```

### Version 2: Insight from traditional methods

```
Physical models based on [CFD / wake models] have long recognized that
[spatial correlations / atmospheric stability] strongly influence wind
power output. However, integrating such physical knowledge into
data-driven models remains challenging because [reason]. Recent deep
learning approaches still [limitation] because [technical reason].
```

### Version 3: Novel task, no direct methods

```
This problem is challenging for three reasons. First, [temporal
non-stationarity] makes it difficult to [reason]. Second, [spatial
wake coupling] introduces [reason]. Finally, [data scarcity under
extreme conditions] limits [reason].
```

## Part C: Introduce Our Method

### Version 1: One contribution with multiple advantages

```
In this paper, we propose [Method Name], a [key mechanism] framework
for [task]. Our key innovation is [novelty]. Specifically, we
[implementation]. In contrast to previous methods that [limitation],
our approach [advantage 1]. Another advantage is [advantage 2].
```

### Version 2: Two contributions

```
We propose [Method Name] through two key designs. First, [contribution 1]
that [advantage]. However, this alone does not fully solve [remaining
challenge]. To address this, we further design [contribution 2] that
[advantage].
```

### Version 3: Build on prior pipeline + new module

```
Building upon the [prior architecture] framework, we introduce a
novel [module] that [function]. We observe that [key observation].
Motivated by this, we design [mechanism] that captures [capability].
```

### Version 4: Observation-driven

```
Our key insight is [observation]. We observe that [specific pattern].
This motivates [module] that [mechanism], leading to [benefit] and
achieving [quantitative gain].
```

## Part D: Contributions and Experiments

```
Our main contributions are:
(1) We propose [contribution 1], which [advantage].
(2) We design [contribution 2], enabling [capability].
(3) Experiments on [X] real-world wind farm datasets demonstrate
    [Method] outperforms [Y] baselines, reducing RMSE by [Z]%.
```

## Quick Quality Checklist

1. Does the first sentence of each paragraph state its message?
2. Are technical challenge, reason, and solved mechanism all explicit?
3. Are claims aligned with experiment evidence?
4. Is terminology stable across all sections?
5. Is practical relevance to wind energy operations clear?
