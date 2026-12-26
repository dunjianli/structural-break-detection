# Real-time structural break detection

**ADIA Lab × CrunchDAO · 2026 · Two-person quantitative research project**

Developed an online time-series classification system that detects changes in the underlying data-generating process without using future observations. Our final submission achieved **62.32% time-stratified AUC (TS-AUC)** on the competition's out-of-sample evaluation.

[Competition: Structural Break Real-Time](https://hub.crunchdao.com/competitions/structural-break-real-time)

## Problem

Given a historical reference segment and an incoming stream of observations, the objective is to assign a score at each online time step indicating whether a structural break has already occurred. A break may alter the distribution or dependence structure, rather than simply shift the mean. Every prediction must use only the historical segment and observations available at that time.

## Approach

We developed a hybrid statistical and machine-learning pipeline. The key idea was to remove predictable historical dependence, then model how evidence of a change accumulates across time.

```mermaid
flowchart TD
  A[Historical reference + new observation] --> B[Autoregressive whitening]
  B --> C[Multiscale statistical change evidence]
  C --> D[CatBoost · 96 features]
  C --> E[Stateful GRU · 88 features]
  D --> F[Nonnegative weighted logit ensemble]
  E --> F
  F --> G[Online break score]
```

- **Time-series modelling:** fitted autoregressive models to the historical reference, estimated residual behaviour, and used residual-based statistics to detect departures from the historical regime.
- **Feature engineering:** incorporated multiscale changes in location, volatility, autocorrelation, tail behaviour and distributional distances.
- **Machine learning:** combined a gradient-boosted tree model with a gated recurrent unit (GRU). The tree captures nonlinear interactions among statistical indicators, while the GRU tracks their evolution through its recurrent state.
- **Ranking objective:** trained the recurrent model with a same-time pairwise logistic loss, aligning its objective with the ranking structure of TS-AUC. Combined the two model outputs using nonnegative weights on their raw scores.
- **Evaluation protocol:** kept entire time series together when splitting data, performed controlled incremental experiments and refitted the final model family on 9,000 time series, using a separate 1,000-series development/calibration population for the ensemble.

## Why time-stratified AUC?

The metric compares positive and negative observations **at the same online time**, weighting time steps by their numbers of eligible positive–negative pairs. Unlike pooled ROC-AUC, it cannot reward a model merely for assigning higher scores to all series as time progresses.

## Competition performance

Both runs below were displayed under the same competition submission page. The final out-of-sample score is a platform-reported result, not a local reproduction.

| Evaluation | TS-AUC |
|---|---:|
| Submission-phase evaluation (1 Oct 2026) | 61.71% |
| Final out-of-sample evaluation (3 Oct 2026) | **62.32%** |

A random ranking has expected TS-AUC of 50%.

## Research decisions and model selection

Our workflow included testing traditional statistical baselines, alternative feature families, neural architectures and ensemble combinations. More complexity did not necessarily provide incremental signal.

The table below shows an **earlier internal experiment** on a reused 1,000-series audit split, with the original 6,000-series training population. This is separate from the final competition evaluation.

| Model | Internal AUDIT TS-AUC |
|---|---:|
| CatBoost | 60.934% |
| GRU | 61.639% |
| CatBoost + GRU | **62.033%** |
| Ensemble + additional raw-input GRU | 61.970% |

The two principal models provided complementary ranking evidence, but an additional neural model did not improve the audit result. An additional third-tree screen also failed its predefined development-fold advancement rule. These results motivated retaining the simpler two-component ensemble rather than adding models solely for architectural diversity.

The internal audit population was reused during research, so these numbers should not be treated as independent external test estimates.

## Synthetic illustration

![Matched synthetic AR(1) paths and their residual-based change indicators, with the change occurring at online step 48](figures/synthetic-variance-shift.png)

Two simulated AR(1) paths have the same historical data and innovation sequence. One undergoes an increase in innovation volatility at online step 48. The standardised residuals and rolling squared Gaussianised residual statistic illustrate how change evidence becomes visible after the break. The paths are identical before the break, and all shown features are computed causally.

**This figure uses independently generated synthetic observations, not the competition dataset.** It illustrates the statistical methodology; it does not show ensemble predictions or demonstrate competition performance.

## Availability

This repository is a public research overview, not an open-source distribution of our competition submission. The original implementation, training artifacts, model weights, feature definitions and competition data are not included.
