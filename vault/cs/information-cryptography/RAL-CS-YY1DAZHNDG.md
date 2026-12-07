---
ral_schema: '2.1'
ral_id: RAL-CS-YY1DAZHNDG
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: cs.information-cryptography
title: Strong Divisibility Property of Fibonacci Sequence
formal_signature:
- gcd(F_n, F_m) = F_{gcd(n, m)}
assumptions:
- n, m are positive integers
- F_n denotes the n-th Fibonacci number where F_1=1, F_2=1, F_n = F_{n-1} + F_{n-2}
assumptions_hash: sha256:280fe9be82437138c4a37c64fc54be3f8e9decec309c2d8958df629b41a0da86
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:1aba707315b1f1468f2f241831fab0c3dfdf63edebd7045190a23a5e1e4454bd
  verified_at: '2026-12-07T00:17:44Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: oeis:A000045
  source_license: CC-BY-4.0
  source_format: reference_db
  source_locator: OEIS A000045
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/bb/ce/bbcef208b90b98d0ac715b3508852730afc1e88c32a27821262746d296b3e766.json
  ore_sha256: bbcef208b90b98d0ac715b3508852730afc1e88c32a27821262746d296b3e766
  quote_sha256: sha256:5e5616a65aef59051e6fdb416bf5ea136b2f0afda47e490fb3d0d2c6ba07d1d9
  quote_char_len: 106
  pub_year: 2020
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-06'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$\forall n, m \in \mathbb{Z}^+, \gcd(F_n, F_m) = F_{\gcd(n, m)}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| F_n | n-th Fibonacci number | integers | dimensionless |
| gcd(a, b) | greatest common divisor of a and b | integers | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Does not hold for non-positive integers n, m where F_n is not defined by standard recurrence
- **Breaks when:** Requires standard indexing F_1=1, F_2=1
- **Breaks when:** Numerical overflow for large n, m in computational implementations

### Executable Verification Kernel
```python
import sympy
from sympy import fibonacci, gcd

def verify_strong_divisibility():
    n1, m1 = 6, 9
    n2, m2 = 10, 5
    n3, m3 = 12, 8
    
    res1 = gcd(fibonacci(n1), fibonacci(m1))
    target1 = fibonacci(gcd(n1, m1))
    
    res2 = gcd(fibonacci(n2), fibonacci(m2))
    target2 = fibonacci(gcd(n2, m2))
    
    res3 = gcd(fibonacci(n3), fibonacci(m3))
    target3 = fibonacci(gcd(n3, m3))
    
    assert sympy.simplify(res1 - target1) == 0
    assert sympy.simplify(res2 - target2) == 0
    assert sympy.simplify(res3 - target3) == 0

verify_strong_divisibility()
```

### Canonical Provenance Anchors
- `oeis:A000045` (`OEIS A000045`): The strong divisibility property is a fundamental identity in number theory regarding Lucas sequences, specifically the Fibonacci sequence, established via the Euclidean algorithm applied to the recurrence relation.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
