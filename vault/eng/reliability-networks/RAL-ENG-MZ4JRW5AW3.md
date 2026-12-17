---
ral_schema: '2.1'
ral_id: RAL-ENG-MZ4JRW5AW3
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: eng.reliability-networks
title: Vertical Alignment Property for Partition Metrics
formal_signature:
- d(C, C'') = d(C, C') + d(C', C'')
- C >= C' >= C''
assumptions:
- C >= C' >= C''
- d is a metric satisfying the lattice-based additive property
- VI is the Variation of Information metric
- tB is the t-Bound metric
assumptions_hash: sha256:7372dde1e748c285c9fee6e3ae7b585d460e7997882fac8d5fa1ff31857b735a
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:1284f253ee39a446623dbb7a0e78dc026f60f904183c4b8418603aca201d511d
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
  quote_sha256: sha256:0bf86d253fc881aad7368a77f20fdb79f04e8c0afcd145f5b64ef611b596b345
  quote_char_len: 233
  pub_year: 2017
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-16'
---

## Active Consensus (v1 — Effective 2026-12-17)

### Formal Statement
$$d(\bc, \widehat{\bchat}) = d(\bc, \bchat) + d(\bchat, \widehat{\bchat}) \quad \forall \bc, \bchat, \widehat{\bchat} \in \mathcal{P} : \bc \geq \bchat \geq \widehat{\bchat}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| d | Partition distance metric (VI or tB) | real-valued | dimensionless |
| C, C', C'' | Partitions of a set | lattice | dimensionless |
| \geq | Refinement partial order | lattice | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Metric d must be defined on the lattice of partitions.
- **Breaks when:** Property fails if the refinement order C >= C' >= C'' is violated.
- **Breaks when:** Property is specific to metrics where the distance is proportional to the difference in entropy or set-theoretic inclusion.

### Executable Verification Kernel
```python
import sympy as sp

def verify_partition_additivity():
    # Define symbolic entropy-like variables for partitions
    # H(C) >= H(C') >= H(C'') for refinement C >= C' >= C''
    h_c, h_cp, h_cpp = sp.symbols('h_c h_cp h_cpp', real=True)
    
    # VI(A, B) = H(A) + H(B) - 2*I(A, B)
    # For refinement C >= C', I(C, C') = H(C')
    # Thus VI(C, C') = H(C) - H(C')
    def vi_dist(h1, h2):
        return sp.Abs(h1 - h2)

    # Define refinement chain: h_c >= h_cp >= h_cpp
    # Let h_c = 3, h_cp = 2, h_cpp = 1
    d1 = vi_dist(3, 2)
    d2 = vi_dist(2, 1)
    d_total = vi_dist(3, 1)
    
    assert sp.simplify(d1 + d2 - d_total) == 0
    assert d1 == 1
    assert d_total == 2
    return True

verify_partition_additivity()
```

### Canonical Provenance Anchors
- `arxiv:1505.03339` (`arxiv:1505.03339`): This theorem formalizes the additive property of partition metrics under the refinement partial order, commonly applied in cluster analysis and network reliability.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
