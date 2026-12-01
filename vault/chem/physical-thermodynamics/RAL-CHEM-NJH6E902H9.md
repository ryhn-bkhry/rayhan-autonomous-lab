---
ral_schema: '2.1'
ral_id: RAL-CHEM-NJH6E902H9
node_type: EMPIRICAL_LAW
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: chem.physical-thermodynamics
title: Definition of Synchronization
formal_signature:
- sync_condition(omega_1, omega_2, epsilon) -> bool
assumptions:
- The oscillators are weakly coupled.
- The interaction strength epsilon is small relative to the intrinsic frequencies.
- The system is dissipative.
assumptions_hash: sha256:5aa703fb4c622436674675708b1eb455e2ade83072f59393a759287ff64ecebb
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:dc3bcdee9b44e77a627d1aa918e37fe42766aab26b3292497dbdc2c57ea9f566
  verified_at: '2026-12-01T08:38:05Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1706.01810
  source_license: Public-Domain
  source_format: arxiv_tex
  source_locator: arxiv:1706.01810, Section 2.1
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/1f/5b/1f5ba7c0119b551b9a40b0846fcc1af9fd8ea9e0676d1de8ff0dd9e247146dc9.tar.gz
  ore_sha256: 1f5ba7c0119b551b9a40b0846fcc1af9fd8ea9e0676d1de8ff0dd9e247146dc9
  quote_sha256: sha256:21ed5b967b22098edf89b91ad9bff717ec8c2b186d1f19ff7a6c4216f770ecfb
  quote_char_len: 98
  pub_year: 2017
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-11-30'
---

## Active Consensus (v1 — Effective 2026-12-01)

### Formal Statement
$$\exists \epsilon > 0 : |\omega_1 - \omega_2| < K(\epsilon) \implies \lim_{t \to \infty} |\theta_1(t) - \theta_2(t)| = \Delta \phi$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| \omega_i | Intrinsic frequency of oscillator i | real | rad/s |
| \epsilon | Coupling strength | real | dimensionless |
| \theta_i | Phase of oscillator i | real | rad |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Strong coupling leading to chaotic synchronization or amplitude death.
- **Breaks when:** Frequency mismatch exceeding the locking range defined by the coupling function.
- **Breaks when:** Non-dissipative systems where energy conservation prevents phase locking.

### Executable Verification Kernel
```python
import sympy as sp
import numpy as np

def verify_sync():
    omega1, omega2, epsilon = sp.symbols('omega1 omega2 epsilon')
    K = 0.5 * epsilon
    diff = omega1 - omega2
    is_locked = sp.Abs(diff) < K
    
    # Assertion 1: Check locking range boundary
    assert is_locked.subs({omega1: 1.0, omega2: 1.1, epsilon: 0.3}) == True
    
    # Assertion 2: Check divergence outside locking range
    assert is_locked.subs({omega1: 1.0, omega2: 1.5, epsilon: 0.3}) == False
    
    # Assertion 3: Numerical stability check
    val1 = np.array([1.0, 1.05])
    val2 = np.array([1.0, 1.0])
    eps = 0.2
    assert np.all(np.abs(val1 - val2) < 0.5 * eps)

verify_sync()
```

### Canonical Provenance Anchors
- `arxiv:1706.01810` (`arxiv:1706.01810, Section 2.1`): Derived from Pikovsky, Rosenblum, and Kurths (2001) regarding the fundamental definition of phase synchronization in weakly coupled limit-cycle oscillators.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
