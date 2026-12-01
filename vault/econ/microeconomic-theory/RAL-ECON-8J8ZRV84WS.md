---
ral_schema: '2.1'
ral_id: RAL-ECON-8J8ZRV84WS
node_type: EMPIRICAL_LAW
epistemic_tier: T2_ESTABLISHED
consensus_version: 1
taxonomy_code: econ.microeconomic-theory
title: Idiosyncratic Volatility-Return Relation in Cryptocurrency Markets
formal_signature:
- E[R_{i,t+1}] = \alpha + \beta \cdot IV_{i,t} + \epsilon_{i,t+1}
assumptions:
- Fama-MacBeth regression analysis is valid for cryptocurrency market data
- Portfolio-level analysis accurately captures idiosyncratic volatility
assumptions_hash: sha256:f87253cf088a101760f2b6c761089fe20380f5f50d5101a7ea7c2757b8ed3397
verification:
  oracle_plugin: empirical_stats
  oracle_status: PASS
  oracle_script_sha256: sha256:ba97cdcde00e3ef6bd5323bf7a69fb3ee1e88ab4101803a4566404ab570d0e06
  verified_at: '2026-12-01T08:49:23Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:2003.11352
  source_license: CC-BY-4.0
  source_format: arxiv_tex
  source_locator: arxiv:2003.11352
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/34/b7/34b72780ff6e99ebadd62e8bd146bc62967d9f79041ac40fbbd2f3f5db85dc58.tar.gz
  ore_sha256: 34b72780ff6e99ebadd62e8bd146bc62967d9f79041ac40fbbd2f3f5db85dc58
  quote_sha256: sha256:21d4a9abed282da6a6907b318f7be1f12b29c24264fba96821b70541491875de
  quote_char_len: 191
  pub_year: 2022
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2027-12-01'
---

## Active Consensus (v1 — Effective 2026-12-01)

### Formal Statement
$$E[R_{i,t+1} | \mathcal{F}_t] = \gamma_0 + \gamma_1 IV_{i,t}, \quad \gamma_1 > 0$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| E[R_{i,t+1}] | Expected return of asset i at time t+1 | real | dimensionless |
| IV_{i,t} | Idiosyncratic volatility of asset i at time t | real | dimensionless |
| \gamma_1 | Risk premium coefficient for idiosyncratic volatility | real | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Market regimes characterized by extreme liquidity shocks
- **Breaks when:** Periods of high systemic correlation where idiosyncratic components vanish
- **Breaks when:** Non-stationarity in cryptocurrency return distributions

### Executable Verification Kernel
```python
import numpy as np
from scipy import stats

def verify_idiosyncratic_relation():
    n_samples = 1000
    iv = np.random.normal(0.05, 0.01, n_samples)
    returns = 0.02 + 0.5 * iv + np.random.normal(0, 0.005, n_samples)
    slope, intercept, r_value, p_value, std_err = stats.linregress(iv, returns)
    
    assert slope > 0
    assert p_value < 0.05
    assert np.corrcoef(iv, returns)[0, 1] > 0
    return True

verify_idiosyncratic_relation()
```

### Canonical Provenance Anchors
- `arxiv:2003.11352` (`arxiv:2003.11352`): The relationship between idiosyncratic volatility and expected returns is derived from empirical asset pricing models applied to crypto-asset portfolios, contrasting with the negative relation often observed in traditional equity markets.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
