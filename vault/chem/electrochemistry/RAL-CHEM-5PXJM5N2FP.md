---
ral_schema: '2.1'
ral_id: RAL-CHEM-5PXJM5N2FP
node_type: EMPIRICAL_LAW
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: chem.electrochemistry
title: Freeze Out Escape Probability
formal_signature:
- P_esc(x, p, dsigma) -> float
assumptions:
- FO layer has finite thickness L
- Collision rate is proportional to 1/lambda(x_bar1)
- Hypersurface element dsigma is locally flat
- Particle momentum p is on-shell
assumptions_hash: sha256:a18d0bcb91bee9134ee38cfe306db1137fe080433037a519c976c924abc31fe9
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:be7d127f5357708996ba3aa287fea9787e9b8681816694a08c18992fd849e524
  verified_at: '2026-12-07T00:22:10Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:hep-ph/0406082v2
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:hep-ph/0406082v2
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/23/e9/23e90f85e97d7ff7472b59fc53f93253b3f80832007adfbad0772f5a17ab1392.tar.gz
  ore_sha256: 23e90f85e97d7ff7472b59fc53f93253b3f80832007adfbad0772f5a17ab1392
  quote_sha256: sha256:8977f0b94646b2f8d9a536e9e643dfda372f70591046dc37dd0afe8f00dbfe4d
  quote_char_len: 171
  pub_year: 2004
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-05'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$P^*_{esc} = \frac{1}{\lambda(\bar{x}_1)} \left( \frac{L}{L-x^\mu d\sigma_\mu} \right)^a \left(\frac {p^\mu d\sigma_\mu}{p^\mu u_\mu}\right)^a \Theta(p^\mu d\sigma_\mu)$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| P^*_{esc} | Invariant escape probability | dimensionless | dimensionless |
| \lambda | Mean free path | length | m |
| L | Layer thickness | length | m |
| p^\mu | Four-momentum | momentum | kg*m/s |
| d\sigma_\mu | Hypersurface normal vector | area | m^2 |

### Failure Boundaries & Known Pathologies
- **Breaks when:** L <= x^mu dsigma_mu (singularity in geometric factor)
- **Breaks when:** lambda -> 0 (divergent collision rate)
- **Breaks when:** p^mu dsigma_mu < 0 (particle directed into the bulk)
- **Breaks when:** Relativistic limit where p^mu u_mu -> 0

### Executable Verification Kernel
```python
import sympy as sp

L, x_mu, dsigma_mu, lam, a, p_mu, u_mu = sp.symbols('L x_mu dsigma_mu lam a p_mu u_mu')

def calc_p_esc(lam, L, x_mu, dsigma_mu, p_mu, u_mu, a):
    geom = (L / (L - x_mu * dsigma_mu))**a
    flux = (p_mu * dsigma_mu / (p_mu * u_mu))**a
    return (1 / lam) * geom * flux

# Test 1: Identity check for a=0
res_a0 = calc_p_esc(lam, L, x_mu, dsigma_mu, p_mu, u_mu, 0)
assert sp.simplify(res_a0 - 1/lam) == 0

# Test 2: Scaling check
res_scale = calc_p_esc(lam, L, x_mu, dsigma_mu, p_mu, u_mu, 1)
expected = (L * p_mu * dsigma_mu) / (lam * (L - x_mu * dsigma_mu) * (p_mu * u_mu))
assert sp.simplify(res_scale - expected) == 0

# Test 3: Limit check as L -> infinity
res_inf = sp.limit(calc_p_esc(lam, L, x_mu, dsigma_mu, p_mu, u_mu, a), L, sp.oo)
assert sp.simplify(res_inf - (1/lam) * (p_mu * dsigma_mu / (p_mu * u_mu))**a) == 0
```

### Canonical Provenance Anchors
- `arxiv:hep-ph/0406082v2` (`arxiv:hep-ph/0406082v2`): Derived from kinetic theory of freeze-out layers in relativistic heavy-ion collisions, modeling the probability of particle escape through a hypersurface.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
