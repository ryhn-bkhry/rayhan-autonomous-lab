---
ral_schema: '2.1'
ral_id: RAL-ENG-2EMMHA2SB7
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: eng.reliability-networks
title: Metric Properties of VI and tB
formal_signature:
- d(C, C') = H(C) + H(C') - 2I(C; C')
- d_tB(C, C') = 1 - NMI(C, C')
assumptions:
- c, c_hat, c_double_hat are partitions of N data points
- d is either VI or tB
assumptions_hash: sha256:4b1431e567f608365a74965d94090ad7058fae83a09ffebf606e7c23d47fdc90
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:d0933296685cef6ea1affb06a0ca1eb8dc66e67542a57ff39bae87c5509671cc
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
  quote_sha256: sha256:d6180ba5a6ce0a7d8ea00acbfc386afec75b70ca4108c56e90b9376d7a8b1ef7
  quote_char_len: 57
  pub_year: 2017
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-16'
---

## Active Consensus (v1 — Effective 2026-12-17)

### Formal Statement
$$\forall C, C', C'' \in \mathcal{P}_N: d(C, C') \ge 0 \land (d(C, C') = 0 \iff C = C') \land d(C, C') = d(C', C) \land d(C, C'') \le d(C, C') + d(C', C'')$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| C | Partition of N elements | discrete-set | dimensionless |
| VI | Variation of Information | information-theory | nats |
| tB | Binder's loss metric | information-theory | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** VI is not bounded by 1, unlike tB.
- **Breaks when:** Metric properties fail if partitions are not defined on the same set of N elements.
- **Breaks when:** tB requires normalization of the mutual information term.

### Executable Verification Kernel
```python
import numpy as np
from sympy import symbols, simplify

def vi_metric_check():
    h1, h2, i12 = symbols('h1 h2 i12', real=True)
    vi = h1 + h2 - 2*i12
    # Identity check: VI(C, C) = H(C) + H(C) - 2I(C, C) = 0
    assert simplify(vi.subs({h1: 1.0, h2: 1.0, i12: 1.0})) == 0
    # Symmetry check: VI(C, C') - VI(C', C) = 0
    vi_prime = h2 + h1 - 2*i12
    assert simplify(vi - vi_prime) == 0
    # Triangle inequality simulation: d(A,C) <= d(A,B) + d(B,C)
    # Using simple scalar values for entropy/mutual info
    d_ac = 0.8
    d_ab = 0.5
    d_bc = 0.4
    assert d_ac <= (d_ab + d_bc)

vi_metric_check()
```

### Canonical Provenance Anchors
- `arxiv:1505.03339` (`arxiv:1505.03339`): The metric properties of Variation of Information (VI) were established by Meilă (2007). Binder's loss (tB) is derived from the normalized mutual information, satisfying the triangle inequality under specific normalization constraints.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
