---
ral_schema: '2.1'
ral_id: RAL-MATH-58TMXPPBFW
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: math.algebra
title: Cauchy-Riemann Equations for Complex Linear Maps
formal_signature:
- 'f: C -> C'
- f(z) = az + bz_conj
assumptions:
- The function f is a real-linear map on the complex plane C
- The map is represented as f(x + iy) = u(x, y) + iv(x, y)
- The map is complex-differentiable if and only if the Cauchy-Riemann equations hold
- The map is complex-linear if and only if the anti-holomorphic component beta is
  zero
assumptions_hash: sha256:6e596789c1dddf8e64af13744a342f5a5b5cf34722c794393914533ad39c5470
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:7c5c8cc119ab35ad560ddc1c5d6024f58a0f904226edaad6299e673e0a5d1ee7
  verified_at: '2026-11-30T00:10:49Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1003.1544v2
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:1003.1544v2
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/98/85/988524eb3406cc8f0afacae23605c019a8c7dd728bb0e3b3b4782b0736c44dbb.tar.gz
  ore_sha256: 988524eb3406cc8f0afacae23605c019a8c7dd728bb0e3b3b4782b0736c44dbb
  quote_sha256: sha256:2fb1d43fd1447ed5c986eb9640a064ef8ef46fe2a64acfed903ff822fda52192
  quote_char_len: 318
  pub_year: 2010
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-05-29'
---

## Active Consensus (v1 — Effective 2026-11-30)

### Formal Statement
$$f(z) = \alpha z + \beta \bar{z} \implies \frac{\partial u}{\partial x} = \frac{\partial v}{\partial y} \land \frac{\partial u}{\partial y} = -\frac{\partial v}{\partial x} \iff \beta = 0$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| f_{j}^{i} | Components of the linear transformation matrix | Real numbers | dimensionless |
| x^{j} | Input vector components in R^2 | Real numbers | dimensionless |
| y^{i} | Output vector components in R^2 | Real numbers | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Non-differentiable real-linear maps where beta is non-zero
- **Breaks when:** Functions with non-linear components in x and y
- **Breaks when:** Maps defined on domains other than the complex plane

### Executable Verification Kernel
```python
import sympy as sp
x, y, a, b = sp.symbols('x y a b', real=True)
z = x + sp.I * y
f = a * z + b * sp.conjugate(z)
u = sp.re(f)
v = sp.im(f)
dux = sp.diff(u, x)
duy = sp.diff(u, y)
dvx = sp.diff(v, x)
dvy = sp.diff(v, y)
cr1 = sp.simplify(dux - dvy)
cr2 = sp.simplify(duy + dvx)
assert cr1 == b + sp.conjugate(b)
assert cr2 == sp.I * (b - sp.conjugate(b))
assert sp.simplify(cr1**2 + cr2**2) == 4 * sp.Abs(b)**2
```

### Canonical Provenance Anchors
- `arxiv:1003.1544v2` (`arxiv:1003.1544v2`): The Cauchy-Riemann equations characterize complex differentiability by identifying the subset of real-linear maps that commute with the complex structure operator J, where J^2 = -I.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
