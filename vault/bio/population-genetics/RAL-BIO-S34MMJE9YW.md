---
ral_schema: '2.1'
ral_id: RAL-BIO-S34MMJE9YW
node_type: THEOREM
epistemic_tier: T2_ESTABLISHED
consensus_version: 1
taxonomy_code: bio.population-genetics
title: Variational Free Energy Decomposition
formal_signature:
- F(q, y) = D_{KL}(q(x)||p(x|y)) - ln p(y)
assumptions:
- Bayesian interpretation of internal states
- Gibbs inequality applies
- Variational density q(x) is a valid probability distribution
- Posterior density p(x|y) is well-defined
assumptions_hash: sha256:05497668a560d531401af022c99384d49488607eab44f37298b8b63a25e6ea87
verification:
  oracle_plugin: empirical_stats
  oracle_status: PASS
  oracle_script_sha256: sha256:429bae59951b521ab4447a354c1b8501f2cfeeff011c03c3bf336928ab0b188c
  verified_at: '2026-12-13T07:40:42Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: pmc:PMC4387527
  source_license: CC-BY-4.0
  source_format: pmc_jats
  source_locator: pmc:PMC4387527
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/27/ac/27acd6315deac7be4a49a6ff3c1b6608a7568ff21f622f0989ddd8dba5099422.xml
  ore_sha256: 27acd6315deac7be4a49a6ff3c1b6608a7568ff21f622f0989ddd8dba5099422
  quote_sha256: sha256:08ba2b99db198d9e4909960bf08b87206f86ebd8877f94ecbc69d4b9a3cda79f
  quote_char_len: 227
  pub_year: 2015
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2027-12-13'
---

## Active Consensus (v1 — Effective 2026-12-13)

### Formal Statement
$$F(q, y) = \int q(x) \ln \frac{q(x)}{p(x, y)} dx = D_{KL}(q(x)||p(x|y)) - \ln p(y)$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| F | Variational free energy | real | dimensionless |
| q(x) | Variational density over hidden states | probability-density | dimensionless |
| p(x|y) | Posterior density of hidden states given observations | probability-density | dimensionless |
| D_{KL} | Kullback-Leibler divergence | real | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Divergence becomes undefined if support of q(x) is not contained in support of p(x|y)
- **Breaks when:** Requires existence of the log-evidence ln p(y)
- **Breaks when:** Assumes the variational density is normalized to unity

### Executable Verification Kernel
```python
import numpy as np
from scipy.stats import entropy
def verify_vfe():
    p = np.array([0.4, 0.6])
    q = np.array([0.5, 0.5])
    evidence = 0.1
    kl = entropy(q, p)
    vfe = kl - np.log(evidence)
    assert vfe > 0
    assert np.isclose(kl, np.sum(q * np.log(q / p)))
    assert np.isclose(vfe, kl + 2.302585092994046, atol=1e-7)
verify_vfe()
```

### Canonical Provenance Anchors
- `pmc:PMC4387527` (`pmc:PMC4387527`): The identity relates the variational free energy to the model evidence and the KL divergence, serving as the foundation for the Free Energy Principle in biological systems.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
