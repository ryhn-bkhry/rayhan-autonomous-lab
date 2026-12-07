---
ral_schema: '2.1'
ral_id: RAL-ENG-52D9G195DB
node_type: EMPIRICAL_LAW
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: eng.signal-processing
title: Two-Ray Ground Reflection Path Loss
formal_signature:
- Pr(d) = Pt * Gt * Gr * (ht^2 * hr^2) / d^4
assumptions:
- d >> h_t + h_r
- R approx -1
- d approx l approx r1+r2
assumptions_hash: sha256:3d0352f09064d31540f3191a44785d682562fc4f45f9e37e6086c4ff312eeaf6
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:92a9748c24083d6e3e343923614025d12f168ff8f5ed04c51cb28474fea8f9c7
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
  quote_sha256: sha256:9a88a6028437a62564a70b7cc83b819f40fb3acb8a805dc63b20006184e3248d
  quote_char_len: 176
  pub_year: 2019
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-06'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$P_r \propto P_t \left( \frac{h_t h_r}{d^2} \right)^2 = P_t \frac{h_t^2 h_r^2}{d^4}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| P_r | Received signal power | real | W |
| P_t | Transmitted signal power | real | W |
| d | Distance between transmitter and receiver | real | m |
| h_t | Transmitter antenna height | real | m |
| h_r | Receiver antenna height | real | m |

### Failure Boundaries & Known Pathologies
- **Breaks when:** d < 5 * (h_t + h_r) (Near-field effects dominate)
- **Breaks when:** Non-flat terrain (Fresnel zone obstruction)
- **Breaks when:** Significant atmospheric attenuation at high frequencies
- **Breaks when:** R != -1 (Non-perfectly conducting ground)

### Executable Verification Kernel
```python
import sympy as sp
d, Pt, ht, hr = sp.symbols('d Pt ht hr', positive=True)
Pr = Pt * (ht**2 * hr**2) / d**4
Pr_double = Pr.subs(d, 2*d)
ratio = Pr / Pr_double
assert sp.simplify(ratio - 16) == 0
assert sp.simplify(sp.diff(Pr, d) + 4 * Pr / d) == 0
assert sp.simplify(Pr.subs(d, 1) - Pt * ht**2 * hr**2) == 0
```

### Canonical Provenance Anchors
- `arxiv:1906.09490` (`arxiv:1906.09490`): The two-ray ground reflection model is a standard propagation model in wireless communications, derived from the interference between the direct line-of-sight path and the ground-reflected path, resulting in a fourth-power path loss exponent.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
