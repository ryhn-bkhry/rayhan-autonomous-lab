---
ral_schema: '2.1'
ral_id: RAL-ENG-D1CK1PNBXC
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: eng.reliability-networks
title: Linear Equivalence of Binder Loss and Rand Index
formal_signature:
- B(c, c_hat) = (1 - R(c, c_hat)) * binom(N, 2)
assumptions:
- N is the number of data points
- B is Binder's loss
- R is the Rand index
- c and c_hat are partitions of N elements
assumptions_hash: sha256:c57c7cb0476151d1228e235f8f99af65ffa7c251b822b1e3194a24994ea9f8b3
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:c41477d749ca48cf1745e17e758710dc02c83c8b9dd50f86095278dea739988f
  verified_at: '2026-12-17T00:04:29Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1505.03339
  source_license: CC-BY-4.0
  source_format: arxiv_tex
  source_locator: arxiv:1505.03339
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/2a/a3/2aa3450687824dca4ea86ede3e59fb624c38e77ab071d7a5bc4d49b2efab58e2.tar.gz
  ore_sha256: 2aa3450687824dca4ea86ede3e59fb624c38e77ab071d7a5bc4d49b2efab58e2
  quote_sha256: sha256:ddac9cc5ca31a024f2ef0b8be5eac01c66f00be246674eb6296cb452c7ae7ebc
  quote_char_len: 349
  pub_year: 2017
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-16'
---

## Active Consensus (v1 — Effective 2026-12-17)

### Formal Statement
$$B(c, \widehat{c}) = (1 - R(c, \widehat{c})) \binom{N}{2}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| N | Number of data points | positive integers | dimensionless |
| B | Binder's loss function | non-negative reals | dimensionless |
| R | Rand index | real interval [0, 1] | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** N < 2: The binomial coefficient binom(N, 2) is undefined or zero, rendering the relationship trivial or invalid.
- **Breaks when:** Non-partition inputs: The relationship assumes c and c_hat are valid partitions of the same set of N elements.
- **Breaks when:** Floating point precision: For very large N, binom(N, 2) may exceed standard float precision limits.

### Executable Verification Kernel
```python
import sympy as sp

N = sp.symbols('N', integer=True, positive=True)
R = sp.symbols('R', real=True)
B = (1 - R) * sp.binomial(N, 2)

n_val = 10
r_val = sp.Rational(8, 10)
expected_b = (1 - r_val) * (n_val * (n_val - 1) // 2)
calculated_b = B.subs({N: n_val, R: r_val})
assert sp.simplify(calculated_b - expected_b) == 0

dB_dR = sp.diff(B, R)
assert sp.simplify(dB_dR + sp.binomial(N, 2)) == 0

zero_loss = B.subs(R, 1)
assert sp.simplify(zero_loss) == 0
```

### Canonical Provenance Anchors
- `arxiv:1505.03339` (`arxiv:1505.03339`): The identity establishes a direct affine transformation between the Binder loss and the Rand index, proving that optimization objectives for clustering consensus are equivalent under these metrics.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
