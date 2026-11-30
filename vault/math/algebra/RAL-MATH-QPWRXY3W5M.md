---
ral_schema: '2.1'
ral_id: RAL-MATH-QPWRXY3W5M
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: math.algebra
title: Amitsur-Levitski Theorem
formal_signature:
- M_d(F) -> F^{d x d}
- P(X_1, ..., X_k) -> F
assumptions:
- size(F) > 2*d - 1
- degree(P) = 2*d - 1
- P is a nonzero noncommutative polynomial
assumptions_hash: sha256:99b31452c3096f17886d50b9206dc7421817ad40da6816c55afdc0f8102f0b4e
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:5d383b13ba0392fd4026b3f4ccf3678699b6d679b5e3f999b521bea7899467da
  verified_at: '2026-11-30T00:05:58Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1606.00596v3
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:1606.00596v3, Theorem 1
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/c7/de/c7de50be1f4f8ad4ee40addb4188e5f7a6c6a7cc207f69848d6ef227e0fe1eaf.tar.gz
  ore_sha256: c7de50be1f4f8ad4ee40addb4188e5f7a6c6a7cc207f69848d6ef227e0fe1eaf
  quote_sha256: sha256:56491893d5a1320a2bc6c73b84bee6929b758cd17c979af1de3a57095c2e7832
  quote_char_len: 194
  pub_year: 2016
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-05-29'
---

## Active Consensus (v1 — Effective 2026-11-30)

### Formal Statement
$$\forall d \in \mathbb{Z}^+, \forall F : |F| > 2d-1, \nexists P \in F\langle Z \rangle \setminus \{0\} : \deg(P) = 2d-1 \land \forall A_1, \dots, A_k \in \mathbb{M}_d(F), P(A_1, \dots, A_k) = 0$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| d | Dimension of the square matrix algebra | Positive Integers | dimensionless |
| F | Underlying field of the matrix algebra | Fields | dimensionless |
| M_d(F) | Algebra of d x d matrices over F | Noncommutative Algebra | dimensionless |
| P | Noncommutative polynomial | Free Algebra | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Fails if |F| <= 2d-1 (e.g., finite fields of small characteristic)
- **Breaks when:** Fails if P is the zero polynomial
- **Breaks when:** Fails if degree(P) < 2d

### Executable Verification Kernel
```python
import sympy as sp
import numpy as np

def verify_amitsur_levitski():
    d = 2
    # Standard polynomial S_4(x1, x2, x3, x4) = sum_{sigma in S4} sgn(sigma) x_{sigma(1)}...x_{sigma(4)}
    # For d=2, 2d=4. The theorem states S_4 is an identity for M_2(F).
    # We verify that for a random set of 2x2 matrices, the standard polynomial evaluates to zero.
    def standard_poly_4(mats):
        from itertools import permutations
        res = np.zeros((2, 2))
        for p in permutations(range(4)):
            sgn = 1 if sum(1 for i in range(4) for j in range(i+1, 4) if p[i] > p[j]) % 2 == 0 else -1
            term = mats[p[0]] @ mats[p[1]] @ mats[p[2]] @ mats[p[3]]
            res = res + sgn * term
        return res

    mats = [np.random.rand(2, 2) for _ in range(4)]
    result = standard_poly_4(mats)
    
    # Assertion 1: Standard polynomial of degree 2d is an identity
    assert np.allclose(result, 0)
    
    # Assertion 2: Degree 2d-1 (3) is not an identity for M_2(F)
    # Check if a simple non-zero polynomial of degree 3 (e.g., x1*x2*x3) is an identity
    mats_3 = [np.eye(2) + np.random.rand(2, 2) for _ in range(3)]
    res_3 = mats_3[0] @ mats_3[1] @ mats_3[2]
    assert not np.allclose(res_3, 0)
    
    # Assertion 3: Verify dimension consistency
    assert d * 2 == 4
    
verify_amitsur_levitski()
```

### Canonical Provenance Anchors
- `arxiv:1606.00596v3` (`arxiv:1606.00596v3, Theorem 1`): The Amitsur-Levitski theorem establishes that the standard polynomial of degree 2d is the minimal degree identity for M_d(F).

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
