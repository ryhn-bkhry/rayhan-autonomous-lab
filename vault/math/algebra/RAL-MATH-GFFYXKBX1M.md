---
ral_schema: '2.1'
ral_id: RAL-MATH-GFFYXKBX1M
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: math.algebra
title: Inverse of a quaternion
formal_signature:
- x \in \mathbb{H}
- x \neq 0
assumptions:
- x is a quaternion
- '|x| is the norm of the quaternion'
- x is non-zero
assumptions_hash: sha256:644d5ddc620759b467b5e41bbf4ea534e23f7fbf9ee89c05b6d2edbbfa0c9f19
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:75446d3e91044eb59ad5d3e7100fc64713e5c8841f0f5f81294b8c589880b900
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
  quote_sha256: sha256:c7eb6f737fb83f639ea1960ad151da78b631d80680a231cfdb312d216a7a679d
  quote_char_len: 26
  pub_year: 2010
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-05-29'
---

## Active Consensus (v1 — Effective 2026-11-30)

### Formal Statement
$$x^{-1} = \frac{\overline{x}}{|x|^2}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| x | Quaternion element | H | dimensionless |
| x^{-1} | Multiplicative inverse of x | H | dimensionless |
| \overline{x} | Quaternion conjugate | H | dimensionless |
| |x| | Euclidean norm of quaternion | R | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** x = 0 (undefined inverse)
- **Breaks when:** Numerical precision loss for extremely small norms
- **Breaks when:** Non-commutativity of general quaternion multiplication

### Executable Verification Kernel
```python
import sympy as sp
a, b, c, d = sp.symbols('a b c d', real=True)
x = sp.Quaternion(a, b, c, d)
norm_sq = a**2 + b**2 + c**2 + d**2
conj_x = sp.Quaternion(a, -b, -c, -d)
inv_x = conj_x / norm_sq
prod = x * inv_x
assert sp.simplify(prod.a - 1) == 0
assert sp.simplify(prod.b) == 0
assert sp.simplify(prod.c) == 0
assert sp.simplify(prod.d) == 0
```

### Canonical Provenance Anchors
- `arxiv:1003.1544v2` (`arxiv:1003.1544v2`): The definition of the quaternion inverse follows from the property that the product of a quaternion and its conjugate is the square of its norm, x * conj(x) = |x|^2.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
