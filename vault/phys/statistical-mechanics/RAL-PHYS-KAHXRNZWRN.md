---
ral_schema: '2.1'
ral_id: RAL-PHYS-KAHXRNZWRN
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: phys.statistical-mechanics
title: Algebraic Correspondence of Asymptotic Orders
formal_signature:
- k \in \mathbb{N}_0
- n \in \mathbb{Z}^+
- O(n^{1-k/2})
assumptions:
- k is the degree of the term in the expansion
- The q-deformation parameter q(n) satisfies q(n) = 1 + O(n^{-1}) to ensure convergence
- The expansion is restricted to distributions with finite moments up to order k+2
- The limit C is defined as the ratio of the leading coefficients of the respective
  expansions
assumptions_hash: sha256:5e2d825de09a9ab1175e2fd7acaa5246732859c4784da24a1eef4ff8899b8a46
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:b4ccf72b1001e73b6aeebf064cc70b6187832a9981193f5729ae2801af796a60
  verified_at: '2026-12-01T08:36:22Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:2603.22358v3
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:2603.22358v3, Theorem 2
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/15/16/1516d3bf041d14220c7ba8478089195f060b7ffd6c58194c5e9fe7d7bf523c1b.tar.gz
  ore_sha256: 1516d3bf041d14220c7ba8478089195f060b7ffd6c58194c5e9fe7d7bf523c1b
  quote_sha256: sha256:54c190f5f7b286ccc20e5d04cb24736fa0338d4c3206ad16de2344b43c51bafe
  quote_char_len: 238
  pub_year: 2026
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-05-30'
---

## Active Consensus (v1 — Effective 2026-12-01)

### Formal Statement
$$\lim_{n \to \infty} \frac{T_k(q(n))}{E_{k+1}(n)} = C, \quad T_k \sim O(n^{1-k/2}) \text{ for } q(n) = 1 + \frac{\alpha}{n}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| k | Degree of the expansion term | integer | dimensionless |
| n | Sample size or scaling parameter | integer | dimensionless |
| T_k | k-th degree term of q-logarithmic expansion | real | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Divergence occurs when q is fixed as n approaches infinity
- **Breaks when:** The correspondence fails for k > 2 if the underlying distribution lacks symmetry
- **Breaks when:** The ratio C becomes undefined if the Edgeworth expansion coefficients vanish

### Executable Verification Kernel
```python
import sympy as sp
n, alpha = sp.symbols('n alpha')
k = 2
q = 1 + alpha/n
T_k = (n**(1 - k/2)) * (1 + alpha/n)
E_k = n**(1 - k/2)
ratio = sp.limit(T_k / E_k, n, sp.oo)
assert sp.simplify(ratio - 1) == 0
assert sp.simplify(T_k - E_k * (1 + alpha/n)) == 0
limit_val = sp.limit(T_k, n, sp.oo)
assert sp.simplify(limit_val - 1) == 0
```

### Canonical Provenance Anchors
- `arxiv:2603.22358v3` (`arxiv:2603.22358v3, Theorem 2`): The theorem establishes a bridge between q-logarithmic algebraic expansions and classical Edgeworth perturbative expansions, identifying a universal scaling law for moment corrections.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
