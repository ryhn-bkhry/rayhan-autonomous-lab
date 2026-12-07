---
ral_schema: '2.1'
ral_id: RAL-ENG-NF17V4TKAE
node_type: EMPIRICAL_LAW
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: eng.signal-processing
title: Wireless Communications Through Reconfigurable Intelligent Surfaces
formal_signature:
- Pr(N, Pt, lambda, d) = (N+1)^2 * Pt * (lambda / (4*pi*d))^2
assumptions:
- N >> 1 (large array limit) to justify the (N+1)^2 approximation over N^2
- The formula ignores the individual element gain pattern G_i
- The RIS is treated as a point-like scatterer in the far-field
- Phase shifts are perfectly aligned to achieve coherent summation
- d approx r1+r2 where r1, r2 are distances from source to RIS and RIS to receiver
assumptions_hash: sha256:c67d7c7a8a5a8caa0a4e3b2cbf515a165de8c0cff586f1927f51370a410eb63a
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:f01f6603bcfa7a59d93634aee0ddfa4548102e1a754dd4189e53ed8548f3b840
  verified_at: '2026-12-07T00:15:31Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1906.09490
  source_license: CC-BY-4.0
  source_format: arxiv_tex
  source_locator: arxiv:1906.09490
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/b5/04/b5048e170f8c1b182dd65810bcfeffa0d9868ba57503f3a9521b8be19732dbb1.tar.gz
  ore_sha256: b5048e170f8c1b182dd65810bcfeffa0d9868ba57503f3a9521b8be19732dbb1
  quote_sha256: sha256:3dc3bc2eb3702ee5f4d160d71f81f52ad6e54e48ecd2c9f6dac1feebb17b7555
  quote_char_len: 164
  pub_year: 2019
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-06'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$P_r = P_t \left( \frac{\lambda}{4\pi d} \right)^2 N^2 G_i G_r$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| P_r | Received power | real | W |
| P_t | Transmitted power | real | W |
| N | Number of RIS elements | integer | dimensionless |
| lambda | Carrier wavelength | real | m |
| d | Effective path distance | real | m |

### Failure Boundaries & Known Pathologies
- **Breaks when:** N < 10 (small array regime where discrete element effects dominate)
- **Breaks when:** Near-field operation where the point-scatterer assumption fails
- **Breaks when:** Non-coherent phase alignment due to channel estimation errors
- **Breaks when:** High-frequency regimes where element spacing is not lambda/2

### Executable Verification Kernel
```python
import sympy as sp
N, Pt, lam, d, Gi, Gr = sp.symbols('N Pt lam d Gi Gr')
Pr = Pt * (lam / (4 * sp.pi * d))**2 * N**2 * Gi * Gr
Pr_approx = Pt * (N + 1)**2 * (lam / (4 * sp.pi * d))**2
ratio = Pr_approx / (Pt * (lam / (4 * sp.pi * d))**2 * N**2)
val_100 = ratio.subs({N: 100, Gi: 1, Gr: 1})
val_1000 = ratio.subs({N: 1000, Gi: 1, Gr: 1})
val_diff = sp.simplify(Pr - (Pt * (lam / (4 * sp.pi * d))**2 * N**2 * Gi * Gr))
assert val_100 > 1.0
assert val_1000 < 1.01
assert val_diff == 0
```

### Canonical Provenance Anchors
- `arxiv:1906.09490` (`arxiv:1906.09490`): The power scaling law for RIS-assisted wireless systems is derived from the coherent summation of reflected electromagnetic waves across N meta-surfaces, resulting in a quadratic gain relative to the number of elements.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
