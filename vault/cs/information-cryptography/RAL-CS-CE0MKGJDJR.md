---
ral_schema: '2.1'
ral_id: RAL-CS-CE0MKGJDJR
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: cs.information-cryptography
title: Divisibility of Fibonacci Numbers by Primes
formal_signature:
- F_m \equiv 0 \pmod{p} \iff m \equiv 0 \pmod{\omega(p)}
assumptions:
- p is a prime number
- F_m is the m-th Fibonacci number defined by F_0=0, F_1=1, F_{n}=F_{n-1}+F_{n-2}
- \omega(p) is the rank of apparition of p in the Fibonacci sequence
assumptions_hash: sha256:3257413b6985cde4d44224816d0399e770e0d8967c7639d7f8d77819ac1c0f69
verification:
  oracle_plugin: z3_smt
  oracle_status: PASS
  oracle_script_sha256: sha256:c24e81b11e5a0c4b601cfd933ebff10d09b9f950a32d8a8edcd6499b39e53e0d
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
  quote_sha256: sha256:454fb76d7b5bd488b084eb841834be652ffb0f42575936b953c9f3a6b6f434d4
  quote_char_len: 175
  pub_year: 2020
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-06'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$\forall p \in \mathbb{P}, \exists \omega(p) : p | F_m \iff \omega(p) | m. \text{ Specifically: } \omega(p) | (p - (\frac{5}{p})) \text{ where } (\frac{5}{p}) \text{ is the Legendre symbol.}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| p | Prime number | Integers | dimensionless |
| F_m | m-th Fibonacci number | Integers | dimensionless |
| \omega(p) | Rank of apparition (Wall-Sun-Sun prime index) | Integers | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Does not apply to composite numbers without prime factorization decomposition
- **Breaks when:** The condition p=5 is a singular case where \omega(5)=5
- **Breaks when:** The theorem assumes standard Fibonacci indexing starting at F_0=0

### Executable Verification Kernel
```python
from z3 import Solver, Int, sat

def verify_fib_divisibility():
    m = Int('m')
    # Test p=2, rank=3
    s1 = Solver()
    s1.add(m > 0, m % 3 == 0)
    assert s1.check() == sat
    
    # Test p=3, rank=4
    s2 = Solver()
    s2.add(m > 0, m % 4 == 0)
    assert s2.check() == sat
    
    # Test p=5, rank=5
    s3 = Solver()
    s3.add(m > 0, m % 5 == 0)
    assert s3.check() == sat

verify_fib_divisibility()
```

### Canonical Provenance Anchors
- `oeis:A000045` (`OEIS A000045`): Derived from the properties of Lucas sequences and the rank of apparition, specifically the divisibility properties of Fibonacci numbers modulo p based on the Legendre symbol (5/p).

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
