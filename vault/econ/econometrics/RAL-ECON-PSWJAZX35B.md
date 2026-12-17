---
ral_schema: '2.1'
ral_id: RAL-ECON-PSWJAZX35B
node_type: EMPIRICAL_LAW
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: econ.econometrics
title: Continuous Ranked Probability Score Definition
formal_signature:
- 'CRPS: (F, x) -> R'
assumptions:
- F is a cumulative distribution function
- x is the observed value
- The integral converges
assumptions_hash: sha256:24b07b2a5f065704ca4b77f80a6ffd33750985805fbf1972fee13cd204c485f5
verification:
  oracle_plugin: empirical_stats
  oracle_status: PASS
  oracle_script_sha256: sha256:fa4f9f1ddf712359cac41ba8b7eb6320d286f9a59754fa0f9418e7c0a93b1c03
  verified_at: '2026-12-17T00:10:21Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:2407.01392
  source_license: CC-BY-4.0
  source_format: arxiv_tex
  source_locator: arxiv:2407.01392, appendix:theory
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/fd/a3/fda300a59e004ab522d2e8ed9c62b1fb0d1ee49fb34f93ba178ed2ff01d418c6.tar.gz
  ore_sha256: fda300a59e004ab522d2e8ed9c62b1fb0d1ee49fb34f93ba178ed2ff01d418c6
  quote_sha256: sha256:a51df421a8086e48a002c1ac4af876b8902acec762f9dfead650d07acaac41b8
  quote_char_len: 117
  pub_year: 2024
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-15'
---

## Active Consensus (v1 — Effective 2026-12-17)

### Formal Statement
$$\text{CRPS}(F, x) = \int_{-\infty}^{\infty} \left(F(z) - \mathbb{I}\{x \leq z\}\right)^2 \dd{z}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| F | Cumulative distribution function of the forecast | Real-valued functions | dimensionless |
| x | Observed scalar value | Real numbers | arbitrary |
| z | Integration variable | Real numbers | arbitrary |
| I | Indicator function | Boolean to {0, 1} | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Non-convergent integrals for heavy-tailed distributions
- **Breaks when:** Undefined behavior for non-monotonic F
- **Breaks when:** Numerical instability when F is near step-function limits

### Executable Verification Kernel
```python
import numpy as np
from scipy.stats import norm
from scipy.integrate import quad

def crps_normal(mu, sigma, x):
    z = (x - mu) / sigma
    return sigma * (z * (2 * norm.cdf(z) - 1) + 2 * norm.pdf(z) - 1 / np.sqrt(np.pi))

def integrand(z, mu, sigma, x):
    cdf_val = norm.cdf(z, mu, sigma)
    indicator = 1.0 if x <= z else 0.0
    return (cdf_val - indicator)**2

mu, sigma, x = 0.0, 1.0, 0.5
integral_val, _ = quad(integrand, -20, 20, args=(mu, sigma, x))
analytical_val = crps_normal(mu, sigma, x)

assert np.isclose(integral_val, analytical_val, atol=1e-5)
assert integral_val > 0
assert not np.isnan(analytical_val)
assert np.isclose(crps_normal(0, 1, 0), 2 * (1 / np.sqrt(2 * np.pi)) - 1 / np.sqrt(np.pi), atol=1e-7)
```

### Canonical Provenance Anchors
- `arxiv:2407.01392` (`arxiv:2407.01392, appendix:theory`): The CRPS is a standard proper scoring rule in probabilistic forecasting, measuring the distance between a predictive distribution and the realized observation.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
