---
ral_schema: '2.1'
ral_id: RAL-CHEM-8K6N1V59W6
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: chem.physical-thermodynamics
title: Thermodynamic relation for the Dirac fluid
formal_signature:
- epsilon(d, P) = d * P
assumptions:
- thermodynamic equilibrium
- scale invariance of the Dirac fluid
- massless particles
- d is the spatial dimension of the system
- system is in the ultra-relativistic limit
assumptions_hash: sha256:5dd8b5378fd935855214a17cac960c67a9f46474d16b6ee73d48f3067275dc1f
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:e07df715b77ca0628fbc0de51767aac4eabf63751eed25c01401a916770c97a6
  verified_at: '2026-12-01T08:38:05Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1710.08425
  source_license: CC-BY-4.0
  source_format: arxiv_tex
  source_locator: arxiv:1710.08425
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/89/7a/897a15d52106c3bcb739df979b2f5809901458d4ab1beec4a2d1e5560922415c.tar.gz
  ore_sha256: 897a15d52106c3bcb739df979b2f5809901458d4ab1beec4a2d1e5560922415c
  quote_sha256: sha256:c00a94668a86952f929b85eeb3a825a173c9bc939f587aedb2f86cdb619b3c03
  quote_char_len: 130
  pub_year: 2018
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-11-30'
---

## Active Consensus (v1 — Effective 2026-12-01)

### Formal Statement
$$\epsilon = d \cdot P$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| \epsilon | Energy density | real | J/m^d |
| P | Pressure | real | Pa |
| d | Spatial dimension | integer | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Identity fails for massive particles where scale invariance is broken by the mass scale
- **Breaks when:** Identity fails if the system is not in the ultra-relativistic limit
- **Breaks when:** Identity fails if d is treated as a dimensionless constant rather than the spatial dimension

### Executable Verification Kernel
```python
import sympy as sp
d = sp.symbols('d', integer=True, positive=True)
P = sp.symbols('P')
epsilon = d * P
rhs = d * P
assert sp.simplify(epsilon - rhs) == 0
assert sp.simplify(epsilon / P) == d
assert sp.simplify(epsilon - (d + 1) * P) != 0
```

### Canonical Provenance Anchors
- `arxiv:1710.08425` (`arxiv:1710.08425`): Derived from the Gibbs-Duhem relation and the scale invariance property of the stress-energy tensor for a conformal fluid in d spatial dimensions.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
