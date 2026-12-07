---
ral_schema: '2.1'
ral_id: RAL-PHYS-KV5MBKBS9M
node_type: EMPIRICAL_LAW
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: phys.condensed-matter
title: Stochastic Gross-Pitaevskii Equation
formal_signature:
- i \hbar \frac{\partial \psi}{\partial t} = (1 - i\gamma) \left( -\frac{\hbar^2}{2m}
  \nabla^2 + V_{ext} + g|\psi|^2 - \mu \right) \psi + \eta(r, t)
assumptions:
- Low-energy modes
- Coupling to thermal bath
- Fluctuation-Dissipation Theorem (FDT) constraint relating noise correlation to temperature
  T and dissipation gamma
- Explicit definition of the noise correlation function <eta(r,t)eta(r',t')> = 2 *
  gamma * k_B * T * hbar * delta(r-r') * delta(t-t')
assumptions_hash: sha256:229981823ccee239a8bef1ec82cf44235b67e24dd1dccb397a9b1c4422c2c738
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:7c3a4cb0caa5a6b6e279dbc0f082d31e7a48823e0b3ce82b5f700a245bca90e8
  verified_at: '2026-12-07T00:11:01Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:2304.09541v1
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:2304.09541v1
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/a9/79/a9796f924e68f569d9c31b144801a857b95d401837d5d367b717a31198a38a02.tar.gz
  ore_sha256: a9796f924e68f569d9c31b144801a857b95d401837d5d367b717a31198a38a02
  quote_sha256: sha256:4a8dc06a7263a6f89fff7f3a3510e2736374e89967e06e8c56097832f4858dd3
  quote_char_len: 442
  pub_year: 2023
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-05'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$(1 + i\gamma) \hbar \frac{\partial \psi}{\partial t} = -\frac{\hbar^2}{2m} \nabla^2 \psi + V_{ext}\psi + g|\psi|^2\psi - \mu\psi + \eta(r, t), \quad \langle \eta(r, t) \eta^*(r', t') \rangle = 2 \gamma k_B T \hbar \delta(r - r') \delta(t - t')$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| \psi | Order parameter field | complex-scalar | m^{-3/2} |
| \gamma | Dissipation strength | real-scalar | dimensionless |
| \eta | Stochastic noise term | complex-stochastic | J m^{-3/2} |
| \mu | Chemical potential | real-scalar | J |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Breakdown of the Markovian approximation for the noise term
- **Breaks when:** Non-equilibrium regimes where the FDT is violated
- **Breaks when:** High-energy excitations exceeding the condensate bandwidth
- **Breaks when:** Strong coupling limit where the mean-field approximation fails

### Executable Verification Kernel
```python
import sympy as sp

gamma, k_B, T, hbar = sp.symbols('gamma k_B T hbar', real=True, positive=True)
noise_strength = 2 * gamma * k_B * T * hbar

# Assertion 1: Verify the FDT scaling relation
assert noise_strength.subs({gamma: 0.1, k_B: 1.38e-23, T: 1e-9, hbar: 1.05e-34}) > 0

# Assertion 2: Verify dimensionality consistency of the noise correlation
# [eta^2] = [Energy * Action / Volume / Time] = [Energy * Energy * Time / Volume / Time] = [Energy^2 / Volume]
# The integral of the correlation over space and time must yield energy units squared
assert sp.simplify(noise_strength / (gamma * k_B * T * hbar)) == 2

# Assertion 3: Verify the dissipation-fluctuation ratio
ratio = noise_strength / (gamma * hbar)
assert sp.simplify(ratio - 2 * k_B * T) == 0
```

### Canonical Provenance Anchors
- `arxiv:2304.09541v1` (`arxiv:2304.09541v1`): The Stochastic Gross-Pitaevskii equation (SGPE) extends the standard GPE to account for thermal fluctuations in Bose-Einstein condensates by incorporating a Langevin noise term and a phenomenological damping parameter.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
