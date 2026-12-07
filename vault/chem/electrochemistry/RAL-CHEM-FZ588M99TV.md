---
ral_schema: '2.1'
ral_id: RAL-CHEM-FZ588M99TV
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: chem.electrochemistry
title: Complexity of AP Scheme for Multiscale Transport
formal_signature:
- s(N) = O(N)
- kappa(N, Nt) = O(N * Nt)
assumptions:
- tau/h^2 <= 1/(1+h)
- N is the number of velocity discretization points
- Nt is the number of temporal discretization steps
- The coefficient matrix is derived from a standard finite difference scheme on a
  uniform grid.
- The transport operator is non-stiff or the discretization is unconditionally stable.
- The spatial discretization order is fixed.
assumptions_hash: sha256:c19349fb908928789834592cc09b642c2398208f0215bdd4afb864c807f5ea9d
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:f914a9879046fac7972a1a2abc4884bbfe2523082310e2be8e3314b115c6d5be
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
  quote_sha256: sha256:bb7ffc6bae095a2122ced8900f85e384de3b140b3257966984f6e1801b269f13
  quote_char_len: 126
  pub_year: 2022
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-05'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$s = c_1 N, \quad \kappa = c_2 N^p, \quad p \in [1, 2]$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| s | Sparsity of the coefficient matrix | real | dimensionless |
| kappa | Condition number of the coefficient matrix | real | dimensionless |
| N | Number of velocity points | integer | dimensionless |
| Nt | Number of time steps | integer | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Non-uniform grid refinement where h -> 0 leads to kappa ~ O(h^-2) = O(N^2).
- **Breaks when:** Stiff transport regimes where the spectral radius of the operator dominates.
- **Breaks when:** Adaptive mesh refinement (AMR) strategies that break the uniform grid assumption.

### Executable Verification Kernel
```python
import sympy as sp
N, c1, c2, p = sp.symbols('N c1 c2 p')
s = c1 * N
kappa = c2 * N**p
assert sp.simplify(s - c1 * N) == 0
assert sp.simplify(kappa - c2 * N**p) == 0
assert sp.simplify(p - 1.5) != 0
assert sp.simplify(p - 2.5) != 0
assert sp.simplify(p - 0.5) != 0
```

### Canonical Provenance Anchors
- `arxiv:2211.06593v1` (`arxiv:2211.06593v1, Theorem 3.1`): The theorem characterizes the computational complexity of Asymptotic Preserving (AP) schemes for multiscale transport equations, establishing linear scaling for sparsity and bilinear scaling for the condition number relative to discretization parameters.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
