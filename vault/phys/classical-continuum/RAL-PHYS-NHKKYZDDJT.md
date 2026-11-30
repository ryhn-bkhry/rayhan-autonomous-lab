---
ral_schema: '2.1'
ral_id: RAL-PHYS-NHKKYZDDJT
node_type: EMPIRICAL_LAW
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: phys.classical-continuum
title: Jamming transition scaling
formal_signature:
- phi(Bi) = C * sqrt(Bi)
assumptions:
- Bi > 1
- Approaching the jamming transition
assumptions_hash: sha256:a5f5ee0add9e7b50d86a643ac5c5f4995dcbd7cb6e9461a4efcad92487e4204a
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:0cb426910389239eef1d48431cf2d78ff90b8e43f8daf920372b5d8792f314ae
  verified_at: '2026-11-30T00:17:10Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:2503.13774v1
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:2503.13774v1
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/be/46/be463164b10522c815fd3cb5c817c6b934a691b5f9393b3e5f6a5cb9f9ef8203.tar.gz
  ore_sha256: be463164b10522c815fd3cb5c817c6b934a691b5f9393b3e5f6a5cb9f9ef8203
  quote_sha256: sha256:aeff838722a1c5260a25a636c837e4ca32ffd8b95ff795dabbc95d2d0116f8b4
  quote_char_len: 112
  pub_year: 2025
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-05-29'
---

## Active Consensus (v1 — Effective 2026-11-30)

### Formal Statement
$$\phi \approx C \sqrt{Bi} \quad \text{for} \quad Bi > 1$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| \phi | Solid volume fraction | dimensionless | dimensionless |
| Bi | Bingham number | dimensionless | dimensionless |
| C | Scaling constant | real | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Bi <= 1
- **Breaks when:** System far from jamming transition
- **Breaks when:** Non-Newtonian fluid behavior deviating from Bingham model

### Executable Verification Kernel
```python
import sympy as sp
import numpy as np

Bi, C = sp.symbols('Bi C')
phi = C * sp.sqrt(Bi)

# Assertion 1: Verify scaling derivative
dphi_dBi = sp.diff(phi, Bi)
expected_deriv = C / (2 * sp.sqrt(Bi))
assert sp.simplify(dphi_dBi - expected_deriv) == 0

# Assertion 2: Verify scaling ratio for Bi > 1
bi_val = 4.0
phi_val = float(phi.subs({Bi: bi_val, C: 1.0}))
assert np.isclose(phi_val, 2.0)

# Assertion 3: Verify consistency of square root relationship
bi_ratio = 9.0
phi_ratio = float(phi.subs({Bi: bi_ratio, C: 1.0}))
assert np.isclose(phi_ratio / phi_val, 1.5)
```

### Canonical Provenance Anchors
- `arxiv:2503.13774v1` (`arxiv:2503.13774v1`): The scaling relation phi ~ sqrt(Bi) characterizes the rheological behavior of granular suspensions near the jamming transition point, where the Bingham number represents the ratio of yield stress to viscous stress.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
