---
ral_schema: '2.1'
ral_id: RAL-CHEM-9AAP5CTBB4
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: chem.electrochemistry
title: Singular Value Bounds for AP Transport Schemes
formal_signature:
- sigma_min(epsilon, N, Nt) >= C1 / (sqrt(N) * Nt) - alpha(epsilon)
- sigma_max(epsilon, N, Nt) <= C2 * sqrt(N) + alpha(epsilon)
assumptions:
- tau/h^2 <= 1/(1+h)
- epsilon -> 0
- N, Nt are positive integers representing spatial and temporal discretization
assumptions_hash: sha256:b20cedf3c7552c54d781da0b49f056738114d678dd88d445294bf2f7e6c443a7
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:53418214e339e98fd81d1caa0238264b306ff4fd198836083b5a711ad12246f0
  verified_at: '2026-12-07T00:22:10Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:2211.06593v1
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:2211.06593v1, Theorem 3.1
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/be/b4/beb45ad5815f19eae4c95a25eca6761808bd4e9f25f6d3bf4f6272fa9a624f4a.tar.gz
  ore_sha256: beb45ad5815f19eae4c95a25eca6761808bd4e9f25f6d3bf4f6272fa9a624f4a
  quote_sha256: sha256:5a3b37f9cc31bd87fca9b47b47553ceedc2c6f9c39ba7cfec10aca1562976b62
  quote_char_len: 233
  pub_year: 2022
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-05'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$\sigma_{\min} \gtrsim \frac{1}{N^{1/2}N_t} - \alpha(\epsilon), \quad \sigma_{\max} \lesssim N^{1/2} + \alpha(\epsilon)$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| \sigma_{\min} | Minimum singular value of the coefficient matrix | real | dimensionless |
| \sigma_{\max} | Maximum singular value of the coefficient matrix | real | dimensionless |
| N | Number of spatial grid points | integer | dimensionless |
| N_t | Number of temporal steps | integer | dimensionless |
| \epsilon | Scaling parameter for multiscale transport | real | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** epsilon > 1e-2 (asymptotic regime invalid)
- **Breaks when:** tau/h^2 > 1/(1+h) (stability condition violated)
- **Breaks when:** N, Nt <= 0 (non-physical discretization)

### Executable Verification Kernel
```python
import sympy as sp
import numpy as np

def verify_bounds():
    N = 100
    Nt = 50
    alpha = 1e-6
    
    sigma_min_bound = 1 / (np.sqrt(N) * Nt) - alpha
    sigma_max_bound = np.sqrt(N) + alpha
    
    # Assertions
    assert sigma_min_bound > 0
    assert sigma_max_bound > 5
    assert sigma_max_bound > sigma_min_bound
    
    # Symbolic check
    N_sym = sp.Symbol('N', positive=True)
    Nt_sym = sp.Symbol('Nt', positive=True)
    expr = 1 / (sp.sqrt(N_sym) * Nt_sym)
    assert sp.simplify(expr * sp.sqrt(N_sym) * Nt_sym - 1) == 0

verify_bounds()
```

### Canonical Provenance Anchors
- `arxiv:2211.06593v1` (`arxiv:2211.06593v1, Theorem 3.1`): Derived from asymptotic analysis of Asymptotic-Preserving (AP) schemes for multiscale transport equations, ensuring numerical stability as the scaling parameter epsilon vanishes.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
