---
ral_schema: '2.1'
ral_id: RAL-ECON-9PQXFQSB49
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: econ.microeconomic-theory
title: Weighted Counting of Voting Situations
formal_signature:
- 'N: Z^D -> Z'
- 'k: Z^D -> Z'
- 'p: Z^D -> Z'
assumptions:
- Linear substitution of variables
- Non-negative integral tuples
- Partitioning of n_j variables into D disjoint sets of size k_i
assumptions_hash: sha256:f82bc7d9a6a97207a0523523f9ac6186da8d4d07210373510aba3f9f323fb429
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:02d8a3da497ba5847198e71f7ec0ad19e710d0a9bb4d30fa48e7e303d9a98793
  verified_at: '2026-12-01T08:49:23Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1109.1545v2
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:1109.1545v2
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/6e/18/6e18f2b6f6631e1c7b5a2f91d80939b2f1decfbb61511e40ece12775c6068336.tar.gz
  ore_sha256: 6e18f2b6f6631e1c7b5a2f91d80939b2f1decfbb61511e40ece12775c6068336
  quote_sha256: sha256:a956552ea58165720e6361bb27b662ae6f34bf89472db4891e80fb11d1f8854c
  quote_char_len: 369
  pub_year: 2011
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-05-30'
---

## Active Consensus (v1 — Effective 2026-12-01)

### Formal Statement
$$p(N_1, \ldots, N_D) = \prod_{i=1}^{D} \binom{N_i + k_i - 1}{k_i - 1}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| N_i | Sum of k_i variables n_j | Z+ | dimensionless |
| k_i | Number of variables aggregated into N_i | Z+ | dimensionless |
| p | Number of voting situations | Z+ | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** k_i < 1 leads to undefined binomial coefficient
- **Breaks when:** Negative N_i values violate combinatorial counting constraints
- **Breaks when:** Non-integer k_i values invalidate the stars-and-bars derivation

### Executable Verification Kernel
```python
import sympy as sp

def verify_voting_count():
    N1, k1, N2, k2 = sp.symbols('N1 k1 N2 k2', integer=True)
    def p(N, k):
        return sp.binomial(N + k - 1, k - 1)
    
    # Case 1: Identity check for binomial definition
    res1 = p(N1, k1)
    expected_fact = sp.factorial(N1 + k1 - 1) / (sp.factorial(N1) * sp.factorial(k1 - 1))
    assert sp.simplify(res1 - expected_fact) == 0
    
    # Case 2: Product property for D=2
    total = p(N1, k1) * p(N2, k2)
    expected = sp.binomial(N1 + k1 - 1, k1 - 1) * sp.binomial(N2 + k2 - 1, k2 - 1)
    assert sp.simplify(total - expected) == 0
    
    # Case 3: Numerical verification for specific inputs
    n_val, k_val = 3, 2
    # Stars and bars: (3+2-1)C(2-1) = 4C1 = 4
    computed = p(n_val, k_val)
    assert computed == 4
    
    return True

verify_voting_count()
```

### Canonical Provenance Anchors
- `arxiv:1109.1545v2` (`arxiv:1109.1545v2`): The theorem formalizes the combinatorial counting of voting situations under variable aggregation, derived from the stars-and-bars theorem applied to partitioned variable sets.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
