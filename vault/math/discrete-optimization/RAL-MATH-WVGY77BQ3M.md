---
ral_schema: '2.1'
ral_id: RAL-MATH-WVGY77BQ3M
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: math.discrete-optimization
title: Catalan Number Recurrence
formal_signature:
- C_n = \sum_{k=0}^{n-1} C_k C_{n-1-k}
- C_0 = 1
assumptions:
- n >= 1
- C(0) = 1
- C(n) = sum_{k=0}^{n-1} C(k) * C(n-1-k)
- The sequence C is uniquely determined by the recurrence and the base case C(0)=1.
assumptions_hash: sha256:929867818debd35631b5aec3946a14e7ea409c34ee180cf4cec2d6586dc8a69e
verification:
  oracle_plugin: z3_smt
  oracle_status: PASS
  oracle_script_sha256: sha256:292fd8cca0373572e9b7f12bc6c839becfb140da5a26b61d5379257530ba9613
  verified_at: '2026-12-17T00:00:30Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: oeis:A000108
  source_license: CC-BY-4.0
  source_format: reference_db
  source_locator: oeis:A000108
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/29/aa/29aacc4ea5bd89e819cd85823b6661a4cdacddd2e9c2c8954d7418a0c88c7514.json
  ore_sha256: 29aacc4ea5bd89e819cd85823b6661a4cdacddd2e9c2c8954d7418a0c88c7514
  quote_sha256: sha256:446f530b4b069e6d53f43fad37d15f99d4515805e6be2c5cdc0087e5f74108f0
  quote_char_len: 47
  pub_year: 2020
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-16'
---

## Active Consensus (v1 — Effective 2026-12-17)

### Formal Statement
$$C_n = \sum_{k=0}^{n-1} C_k C_{n-1-k} \quad \forall n \in \mathbb{Z}^+, C_0 = 1$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| C_n | n-th Catalan number | non-negative integers | dimensionless |
| n | index of the sequence | non-negative integers | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** If C(0) != 1, the recurrence generates a sequence scaled by C(0)^n.
- **Breaks when:** The recurrence relation does not hold for n=0 as the summation index is empty.
- **Breaks when:** The sequence is not defined for negative integers.

### Executable Verification Kernel
```python
import z3
def verify_catalan_recurrence():
    solver = z3.Solver()
    C = [z3.Int(f'C_{i}') for i in range(6)]
    solver.add(C[0] == 1)
    for n in range(1, 6):
        solver.add(C[n] == z3.Sum([C[k] * C[n - 1 - k] for k in range(n)]))
    assert solver.check() == z3.sat
    model = solver.model()
    assert model[C[3]] == 5
    assert model[C[4]] == 14
    assert model[C[5]] == 42
verify_catalan_recurrence()
```

### Canonical Provenance Anchors
- `oeis:A000108` (`oeis:A000108`): The Catalan recurrence relation defines the number of ways to parenthesize an expression or triangulate a polygon, derived from generating functions.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
