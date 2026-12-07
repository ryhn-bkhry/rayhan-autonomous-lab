---
ral_schema: '2.1'
ral_id: RAL-ENG-ATS2BWQ6ER
node_type: ALGORITHM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: eng.signal-processing
title: Recursive Estimation of Time-Varying Spatial Covariance Matrices
formal_signature:
- R_est(t) = beta * R_est(t-1) + R_inst(t)
- R_est(t) = sum_{tau=1}^t beta^{t-tau} * R_inst(tau)
assumptions:
- 0 < beta < 1
- First-order recursive filter model
- Stationarity holds locally within the effective window defined by beta
- The initial state of the covariance estimate at t=0 is defined as R_hat_0 = 0
assumptions_hash: sha256:5a8385a0d63bf829c562ae57d7475a77a05d8045a0b88123b3b0512797984857
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:e5c44f1a328d80c4cd12f94a85cc3f88668df2a1dbcf5836008d6abb1bcdc6d1
  verified_at: '2026-12-07T00:13:23Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:2501.07215v1
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:2501.07215v1
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/d9/d4/d9d420ed0c04c367766d571e4e36f99e4af14a7c5a2967fc20917d6473903180.tar.gz
  ore_sha256: d9d420ed0c04c367766d571e4e36f99e4af14a7c5a2967fc20917d6473903180
  quote_sha256: sha256:d837e27025f7f52d1febe0f1fa3543c343b0c9aba596881518533bc69be462f9
  quote_char_len: 401
  pub_year: 2025
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-05'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$\hat{\mathbf{R}}_t = \beta \hat{\mathbf{R}}_{t-1} + \tilde{\mathbf{R}}_t = \sum_{\tau = 1}^t \beta^{t-\tau}\tilde{\mathbf{R}}_{\tau} + \beta^t \hat{\mathbf{R}}_0$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| \hat{\mathbf{R}} | Estimated spatial covariance matrix | complex-matrices | dimensionless |
| \beta | Forgetting factor | real-scalar | dimensionless |
| \tilde{\mathbf{R}} | Instantaneous spatial covariance matrix | complex-matrices | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Non-zero initialization of R_hat_0 leads to a bias term beta^t * R_hat_0 not captured by the summation
- **Breaks when:** Numerical instability if beta is extremely close to 1 without regularization
- **Breaks when:** Violation of positive semi-definiteness if R_tilde_t is not computed via outer product

### Executable Verification Kernel
```python
import sympy as sp
beta, t = sp.symbols('beta t')
R_tilde = sp.symbols('R_tilde')
R_hat_0 = sp.symbols('R_hat_0')
def recursive_step(n, r_prev):
    return beta * r_prev + R_tilde
r_1 = recursive_step(1, R_hat_0)
r_2 = recursive_step(2, r_1)
r_3 = recursive_step(3, r_2)
summation_3 = R_tilde * (1 + beta + beta**2) + (beta**3) * R_hat_0
assert sp.simplify(r_3 - summation_3) == 0
assert sp.simplify(r_2 - (R_tilde * (1 + beta) + beta**2 * R_hat_0)) == 0
assert sp.simplify(r_1 - (R_tilde + beta * R_hat_0)) == 0
```

### Canonical Provenance Anchors
- `arxiv:2501.07215v1` (`arxiv:2501.07215v1`): The recursive estimation of spatial covariance matrices is a standard technique in adaptive beamforming and acoustic signal processing to track non-stationary statistics in time-varying environments.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
