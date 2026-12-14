---
ral_schema: '2.1'
ral_id: RAL-ENG-V86XPVMSC4
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: eng.solid-fluid-mechanics
title: Asymptotic properties of bound states in finite volume
formal_signature:
- 'L: float'
- 'kappa: float'
- 'C: float'
- 'DeltaE: float'
assumptions:
- L >> R (box size much larger than interaction range)
- Two-body s-wave state
- Cubic periodic boundary conditions
assumptions_hash: sha256:892b0a75b0001199ff9e7b7c17f628baccdabf42ab215bc1b8b5a250df3fdfae
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:4dcdc2ee0c2edb46d48228bcb249fb82b3fd13d3792df42dcbbbae50bdf162e2
  verified_at: '2026-12-14T07:56:55Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1912.00451v4
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:1912.00451v4
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/75/75/75755d078867bade197b4ccfbc1b36c3149742554fae2288a8edad7d810f0b8b.tar.gz
  ore_sha256: 75755d078867bade197b4ccfbc1b36c3149742554fae2288a8edad7d810f0b8b
  quote_sha256: sha256:789aaf1837bc05ffdfa9787b5ad63149c1739f6552ce9fc4492c429345b2bbd6
  quote_char_len: 325
  pub_year: 2019
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-12'
---

## Active Consensus (v1 — Effective 2026-12-14)

### Formal Statement
$$\Delta E(L) = -\frac{3C^2}{m} \frac{e^{-\kappa L}}{L} + \mathcal{O}(e^{-\sqrt{2}\kappa L})$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| L | Side length of the cubic periodic box | real | m |
| kappa | Binding momentum of the two-body state | real | m^{-1} |
| C | Asymptotic normalization constant | real | m^{-1/2} |
| DeltaE | Energy shift relative to infinite volume | real | J |

### Failure Boundaries & Known Pathologies
- **Breaks when:** L < R: The asymptotic expansion fails when the box size is comparable to the interaction range.
- **Breaks when:** Non-s-wave states: The exponential decay rate and prefactors differ for higher angular momentum states.
- **Breaks when:** Strongly coupled systems: The derivation assumes a well-defined asymptotic tail for the wavefunction.

### Executable Verification Kernel
```python
import sympy as sp
import numpy as np

L, kappa, C, m = sp.symbols('L kappa C m')
def delta_e_func(L_val, kappa_val, C_val, m_val):
    return -3 * (C_val**2) * sp.exp(-kappa_val * L_val) / (m_val * L_val)

# Assertions
# 1. Verify scaling behavior with respect to L
val1 = delta_e_func(10, 0.5, 1.0, 1.0)
val2 = delta_e_func(20, 0.5, 1.0, 1.0)
assert val1 < val2, 'Energy shift magnitude must decrease as L increases'

# 2. Verify sensitivity to binding momentum kappa
val_k1 = delta_e_func(10, 0.5, 1.0, 1.0)
val_k2 = delta_e_func(10, 0.6, 1.0, 1.0)
assert abs(val_k1) > abs(val_k2), 'Higher binding momentum leads to faster exponential suppression'

# 3. Verify symbolic identity for derivative
dE_dL = sp.diff(delta_e_func(L, kappa, C, m), L)
expected_deriv = (3 * C**2 * sp.exp(-kappa * L) * (kappa * L + 1)) / (m * L**2)
assert sp.simplify(dE_dL - expected_deriv) == 0, 'Derivative of energy shift formula is incorrect'
```

### Canonical Provenance Anchors
- `arxiv:1912.00451v4` (`arxiv:1912.00451v4`): The result formalizes the Lüscher-type finite volume energy shift, demonstrating that the volume dependence of bound states is dominated by the long-range tail of the wavefunction, characterized by the binding momentum and the ANC.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
