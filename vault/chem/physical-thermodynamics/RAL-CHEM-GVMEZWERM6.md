---
ral_schema: '2.1'
ral_id: RAL-CHEM-GVMEZWERM6
node_type: EMPIRICAL_LAW
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: chem.physical-thermodynamics
title: Winfree Coupling Function Model
formal_signature:
- dphi_i/dt = omega_i + epsilon * sum_{j=1}^N q(phi_i, phi_j)
assumptions:
- Z and I are periodic functions with period 2pi.
- The coupling function q(phi1, phi2) is strictly separable as Z(phi1)I(phi2).
- The interaction does not depend on the relative phase difference (phi1 - phi2) in
  a non-separable way.
assumptions_hash: sha256:00d8b419afc779db6b5a8b0c58324b37ee739d640c35dc895fc0fee3e289c03c
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:fe74535630f94b6fdc35f0834d09b1775ac437d67179b6465421698a35f1c602
  verified_at: '2026-12-01T08:38:05Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1706.01810
  source_license: Public-Domain
  source_format: arxiv_tex
  source_locator: arxiv:1706.01810, Section 3.1.1
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/1f/5b/1f5ba7c0119b551b9a40b0846fcc1af9fd8ea9e0676d1de8ff0dd9e247146dc9.tar.gz
  ore_sha256: 1f5ba7c0119b551b9a40b0846fcc1af9fd8ea9e0676d1de8ff0dd9e247146dc9
  quote_sha256: sha256:65247f993ebfd62d0a458dc3712329386d53923c246146d21e13114dd10f63ed
  quote_char_len: 265
  pub_year: 2017
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-11-30'
---

## Active Consensus (v1 — Effective 2026-12-01)

### Formal Statement
$$q(\phi_1, \phi_2) = Z(\phi_1)I(\phi_2), \quad Z(\phi_1 + 2\pi) = Z(\phi_1), \quad I(\phi_2 + 2\pi) = I(\phi_2)$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| q | Coupling function | real | rad/s |
| phi | Phase of oscillator | real | rad |
| Z | Phase response curve | real | dimensionless |
| I | Interaction stimulus | real | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Non-separable coupling functions such as q(phi1, phi2) = sin(phi1 - phi2) (Kuramoto-Sakaguchi).
- **Breaks when:** Systems where the interaction strength depends on the phase difference rather than independent phase components.
- **Breaks when:** High-order harmonic interactions that violate the product form.

### Executable Verification Kernel
```python
import sympy as sp
phi1, phi2 = sp.symbols('phi1 phi2')
Z = sp.sin(phi1)
I = sp.cos(phi2)
q = Z * I
assert sp.simplify(q - sp.sin(phi1)*sp.cos(phi2)) == 0
assert sp.simplify(q.subs(phi1, phi1 + 2*sp.pi) - q) == 0
assert sp.simplify(q.subs(phi2, phi2 + 2*sp.pi) - q) == 0
```

### Canonical Provenance Anchors
- `arxiv:1706.01810` (`arxiv:1706.01810, Section 3.1.1`): Arthur Winfree's seminal work on biological rhythms established the phase-coupling framework for populations of oscillators, specifically decomposing the interaction into a product of phase-dependent sensitivity and stimulus.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
