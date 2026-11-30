---
ral_schema: '2.1'
ral_id: RAL-PHYS-Q1PBN22X58
node_type: AXIOM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: phys.classical-continuum
title: Risk Functional Definition
formal_signature:
- 'R: W -> R'
- 'L: Y x Y -> R'
- 'p: X x Y -> [0, 1]'
assumptions:
- The loss functional L is integrable over the domain of x and y
- The joint probability distribution p(x, y) is well-defined
assumptions_hash: sha256:31a28a37a637eca40387b955453fae7452076673e737ae0dadaa3d3973e86d11
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:ca5e68eb6a6f8f5454ba33dc94dbf5d620ea0674019b3d14d4ae66ce8382a2e0
  verified_at: '2026-11-30T00:17:10Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1905.11075v3
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:1905.11075v3
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/5b/79/5b796a7c2d48912c4060da8d053cf8eabce0e81b59bbe2791fe4f92e47acf277.tar.gz
  ore_sha256: 5b796a7c2d48912c4060da8d053cf8eabce0e81b59bbe2791fe4f92e47acf277
  quote_sha256: sha256:7dc42e407d98ee45f5d4087b5d5f3b2b005215d8ad2ceea6422b993631c87743
  quote_char_len: 116
  pub_year: 2019
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-05-29'
---

## Active Consensus (v1 — Effective 2026-11-30)

### Formal Statement
$$R(\mathbf{w}) = \int_{\mathcal{X} \times \mathcal{Y}} L(\mathbf{y}, \boldsymbol{\phi}(\mathbf{x}, \mathbf{y}, \mathbf{w})) p(\mathbf{x}, \mathbf{y}) d\mathbf{x} d\mathbf{y}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| R | Risk functional | Real | dimensionless |
| L | Loss functional | Real | dimensionless |
| p | Joint probability density function | Real | 1/units(x)units(y) |
| w | Weight parameter vector | Real | arbitrary |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Non-integrability of the loss function L over the support of p
- **Breaks when:** Discontinuity in the joint probability distribution p(x, y) leading to non-measurable sets
- **Breaks when:** Divergence of the integral in unbounded domains

### Executable Verification Kernel
```python
import sympy as sp
w, x, y = sp.symbols('w x y')
L = (y - w*x)**2
p = 1
R = sp.integrate(L * p, (x, 0, 1), (y, 0, 1))
expected_R = sp.Rational(1, 3)*w**2 - sp.Rational(1, 2)*w + sp.Rational(1, 3)
assert sp.simplify(R - expected_R) == 0
assert sp.simplify(R.subs(w, 0) - sp.Rational(1, 3)) == 0
assert sp.simplify(sp.diff(R, w) - (sp.Rational(2, 3)*w - sp.Rational(1, 2))) == 0
```

### Canonical Provenance Anchors
- `arxiv:1905.11075v3` (`arxiv:1905.11075v3`): This definition establishes the expected loss as the foundational objective function in statistical learning theory and classical decision theory.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
