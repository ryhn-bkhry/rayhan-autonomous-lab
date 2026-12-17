---
ral_schema: '2.1'
ral_id: RAL-MATH-A0D5WBD3FM
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: math.discrete-optimization
title: Catalan Number Formula
formal_signature:
- C(n) = \frac{1}{n+1} \binom{2n}{n}
assumptions:
- n is a non-negative integer
- n >= 0
assumptions_hash: sha256:5e0f9f8c91bf266c7a01236145569b38fa0f92bc56ffbc66bf8733d3038f6647
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:de5b446f0a871a37fafad337211a402e73586d9c9c77fa231d46e359eff27a48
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
  quote_sha256: sha256:87777e352e767b64c534456f520859a90d4bbb6160cf867faa3dd1614ed6b2e1
  quote_char_len: 47
  pub_year: 2020
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-16'
---

## Active Consensus (v1 — Effective 2026-12-17)

### Formal Statement
$$C_n = \frac{(2n)!}{(n+1)!n!}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| n | Non-negative integer index | Natural numbers including zero | dimensionless |
| C_n | n-th Catalan number | Positive integers | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** n < 0: Formula yields non-integer values or undefined behavior via factorial
- **Breaks when:** n is not an integer: Binomial coefficient definition requires integer arguments

### Executable Verification Kernel
```python
import sympy
n = sympy.symbols('n', integer=True, nonnegative=True)
def catalan_formula(k):
    return sympy.factorial(2 * k) / (sympy.factorial(k + 1) * sympy.factorial(k))
def recursive_catalan(k):
    if k == 0: return 1
    return sum(recursive_catalan(i) * recursive_catalan(k - 1 - i) for i in range(k))
val_3 = catalan_formula(3)
val_4 = catalan_formula(4)
assert val_3 == 5
assert val_4 == 14
assert val_4 == recursive_catalan(4)
assert sympy.simplify(sympy.binomial(2 * n, n) / (n + 1) - catalan_formula(n)) == 0
```

### Canonical Provenance Anchors
- `oeis:A000108` (`oeis:A000108`): The Catalan numbers form a sequence of natural numbers that occur in various counting problems, often involving recursively defined structures.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
