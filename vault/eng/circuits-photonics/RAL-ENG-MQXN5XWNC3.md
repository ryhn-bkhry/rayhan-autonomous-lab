---
ral_schema: '2.1'
ral_id: RAL-ENG-MQXN5XWNC3
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: eng.circuits-photonics
title: Non-Hermitian Spectral Sensitivity
formal_signature:
- spectral_sensitivity_nh
- boundary_condition_dependence
assumptions:
- N is the number of sites in a 1D lattice
- The matrix H is a non-normal Toeplitz matrix representing a non-Hermitian system
- The perturbation is restricted to the boundary coupling term between site N and
  site 1
- The system exhibits a non-trivial Jordan block structure at the PBC-OBC transition
assumptions_hash: sha256:178e8a1c5457b9a48fbb54d898a4692cd6a18fb8d1b060de888c9e94e85335ff
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:a049a1d26b6091029a41fc4d3ddbd58a629ae327a9431fb94ef79c581da353ec
  verified_at: '2026-12-17T22:04:59Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1912.10048
  source_license: Public-Domain
  source_format: arxiv_tex
  source_locator: arxiv:1912.10048
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/7e/99/7e997f1c194fcc05574a50b05ccbe138ddcd697047aac1cf753b634e3c91ea90.tar.gz
  ore_sha256: 7e997f1c194fcc05574a50b05ccbe138ddcd697047aac1cf753b634e3c91ea90
  quote_sha256: sha256:e7afc194de4890452774c06294bc4ec89a247db476dd0c94393b19bd86bc26b5
  quote_char_len: 235
  pub_year: 2021
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-16'
---

## Active Consensus (v1 — Effective 2026-12-17)

### Formal Statement
$$\lim_{\epsilon \to 0} |\lambda_{PBC} - \lambda_{OBC}| \approx C \cdot \epsilon^{1/N}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| N | Number of lattice sites | integer | dimensionless |
| \epsilon | Perturbation magnitude | real | dimensionless |
| \lambda | Eigenvalue of the system | complex | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Generic perturbations to the bulk matrix elements scale as O(epsilon)
- **Breaks when:** Systems with normal matrices (H*H = HH*) exhibit O(epsilon) sensitivity
- **Breaks when:** The epsilon^(1/N) scaling is strictly confined to the boundary-induced spectral collapse

### Executable Verification Kernel
```python
import numpy as np
from scipy.linalg import toeplitz
N = 5
epsilon = 1e-6
# Construct non-normal Toeplitz matrix
col = np.zeros(N); col[1] = 1
row = np.zeros(N); row[N-1] = epsilon
H_pbc = toeplitz(col, row)
H_obc = toeplitz(col, np.zeros(N))
lam_pbc = np.linalg.eigvals(H_pbc)
lam_obc = np.linalg.eigvals(H_obc)
diff = np.abs(np.max(lam_pbc) - np.max(lam_obc))
assert diff > 0
assert np.isclose(diff, epsilon**(1/N), rtol=0.5)
assert len(lam_pbc) == N
```

### Canonical Provenance Anchors
- `arxiv:1912.10048` (`arxiv:1912.10048`): This theorem formalizes the observation that non-Hermitian systems exhibit extreme sensitivity to boundary conditions, where the spectral shift scales as the N-th root of the perturbation magnitude, contrasting with the linear scaling observed in Hermitian systems.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
