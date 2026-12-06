---
layout: project
title: "robustmargin: robustness margins with confidence intervals (Python, PyPI)"
description: "robustmargin is an open-source Python package on PyPI by Babak Badkoubeh: robustness margins and failure thresholds with confidence intervals, by dose-response threshold estimation."
permalink: /projects/robustmargin/
software:
  name: robustmargin
  description: "Dose-response threshold and robustness-margin estimation for any severity-outcome dataset. Binomial and Gaussian dose-response fits, isotonic fits, thresholds with profile-likelihood, delta or bootstrap intervals, censoring, Fieller and log-delta intervals on threshold ratios, clustered and paired inference, design planning, fit diagnostics."
  repo: https://github.com/robustmargin/robustmargin
  pypi: https://pypi.org/project/robustmargin/
  doi: https://doi.org/10.5281/zenodo.23585829
  license: https://spdx.org/licenses/Apache-2.0.html
  version: "0.4.0"
  status: Alpha
---

# robustmargin

<p class="subtitle">Failure thresholds with confidence intervals, for any system</p>

**[robustmargin on PyPI](https://pypi.org/project/robustmargin/)** · [Source on GitHub](https://github.com/robustmargin/robustmargin) · [Zenodo DOI](https://doi.org/10.5281/zenodo.23585829)

`robustmargin` is an open-source Python package I wrote and maintain. It takes success counts at increasing levels of stress and returns the severity at which performance crosses a level you choose — with an interval around it. When the data can't support a number, it says so: a threshold beyond the tested range is reported as a censored bound, and a failed fit carries a status flag instead of an estimate.

```bash
pip install robustmargin
```

Python 3.11 or later, Apache-2.0. The latest release is 0.4.0; while the version is below 1.0, a minor release may change the API.

<div class="code-label">Worked example — Finney's (1971) toxicity data</div>

```python
from robustmargin import Axis, Definition, Observations, fit_dose_response, threshold

# Finney (1971): insects exposed to increasing doses; the outcome is survival.
obs = Observations.from_counts(
    Axis(name="dose", unit="mg", scale="log"),
    severity=[0.0, 2.6, 3.8, 5.1, 7.7, 10.2],
    successes=[49, 44, 32, 22, 7, 6],
    trials=[49, 50, 48, 46, 49, 50],
    outcome="survival",
    direction="decreasing",
)

# The link and the asymptotes are chosen up front; nothing is auto-selected.
fit = fit_dose_response(obs, model="binomial", link="probit", upper=1.0, lower=0.0)
t50 = threshold(fit, definition=Definition.absolute(0.5),
                interval_method="profile", level=0.95)
# t50.value, t50.lo, t50.hi: the dose at which survival falls to 50%,
# with a 95% profile-likelihood interval
```

## What 0.4.0 does

- Binomial dose-response fits with a probit, logit or complementary log-log link, each asymptote fixed or estimated, for pass/fail outcomes that fall or rise with severity.
- Continuous outcomes: Gaussian least-squares curves for real-valued scores.
- Model-free isotonic fits, with bootstrap threshold intervals.
- Thresholds under three definitions: a fixed performance level, a fraction of control performance, or a fraction of the fitted dynamic range.
- Profile-likelihood, delta-method or bootstrap confidence intervals.
- Censoring, so a system that never breaks in range gets a one-sided bound rather than a silently-reported last grid point, and a failed fit reports exact bounds where the data support them and no estimate.
- **Fieller or log-delta intervals on the ratio of two thresholds**, for testing whether one failure mode has a lower threshold than another, or whether a training intervention moved the margin.
- Clustered and paired inference for outcomes measured on shared scenarios: cluster-robust intervals and paired ratios.
- Simulation-based design planning: size a sweep from a pilot fit for the interval width you need.
- Goodness-of-fit, dispersion and link-comparison diagnostics, plus a monotonicity check on the raw counts. They're reported, never acted on: nothing is rescaled, and the link you chose is never swapped for a better-scoring one.
- A grid break-point rule — the first tested severity at which observed performance falls below a criterion — labelled as an observed grid statistic, not an estimated threshold.
- Frozen, self-checking result objects, written to a JSON score card against a versioned JSON Schema that ships in the package.

## What it deliberately doesn't do

It has no GPU dependency, no ML-framework dependency, and no idea what a vehicle is. `numpy`, `scipy`, `statsmodels`, nothing else. Fits, thresholds and ratio intervals are tested against reference results from R's `drc` package.

## Where it came from

The grid break-point rule started in [zeta-bench](https://github.com/badkoubeh/zeta-bench) — a control-theory benchmark whose reference environment is 6-DOF rocket landing — and zeta-bench's per-controller robustness cards call it from the package today. The second consumer, [marginbench]({{ '/projects/marginbench/' | relative_url }}), is being built on it in an unrelated problem domain, which makes it a real test of whether the statistics core is genuinely domain-agnostic. (Both consumers share an author — that's evidence of domain-generality, not of external adoption.)

Install it from [PyPI](https://pypi.org/project/robustmargin/), read the source on [GitHub](https://github.com/robustmargin/robustmargin), or cite it through [Zenodo](https://doi.org/10.5281/zenodo.23585829).
