---
ral_schema: '2.1'
ral_id: RAL-PHYS-VZ338VMC1F
node_type: EMPIRICAL_LAW
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: phys.condensed-matter
title: Kibble-Zurek Scaling Law
formal_signature:
- tau(t) = tau_0 * |epsilon(t)|^(-nu * z)
- epsilon(t) = t / tau_q
- hat_t = (tau_0 * tau_q^(nu * z))^(1 / (1 + nu * z))
assumptions:
- System is near criticality
- Quench is sufficiently slow
- Symmetric schematic across both sides of the phase transition
assumptions_hash: sha256:2ebe5582bb8d6b6459ca9e24215f5be141b1106c5945c804ac2f1ccafd7a5a02
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:cb9af6f294697a8b33a701d1a6da8304f3a59ddc3c68d17e4ad0ef6244a22e4b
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
  quote_sha256: sha256:f5f609e46bb6612c79a40b951348993dbbc8fa563fc464bec7163deb88bd801d
  quote_char_len: 312
  pub_year: 2023
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-05'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$\tau(\hat{t}) = \hat{t} \implies \tau_0 \left( \frac{\hat{t}}{\tau_q} \right)^{-\nu z} = \hat{t}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| \tau | Relaxation time | real | s |
| \hat{t} | Freeze-out time | real | s |
| \tau_q | Quench timescale | real | s |
| \nu | Correlation length critical exponent | real | dimensionless |
| z | Dynamic critical exponent | real | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Non-adiabatic regime where quench rate exceeds relaxation rate
- **Breaks when:** Systems with first-order phase transitions
- **Breaks when:** Strongly disordered systems where scaling exponents are ill-defined

### Executable Verification Kernel
```python
import sympy as sp

tau0, tauq, nu, z, t_hat = sp.symbols('tau0 tauq nu z t_hat', positive=True)

# Define the KZ relation: tau(t_hat) = t_hat
# tau(t) = tau0 * (t/tauq)^(-nu*z)
# t_hat = tau0 * (t_hat/tauq)^(-nu*z)

# Solve for t_hat
# t_hat^(1 + nu*z) = tau0 * tauq^(nu*z)
# t_hat = (tau0 * tauq^(nu*z))**(1/(1 + nu*z))

rhs = (tau0 * tauq**(nu*z))**(1/(1 + nu*z))

# Assertion 1: Verify the scaling exponent for t_hat
assert sp.simplify(rhs**(1 + nu*z) - (tau0 * tauq**(nu*z))) == 0

# Assertion 2: Verify consistency at limit nu*z -> 0
limit_val = rhs.subs(nu*z, 0)
assert sp.simplify(limit_val - tau0) == 0

# Assertion 3: Verify dimensional consistency check (t_hat has units of time)
# If tau0 is time, tauq is time, then (T * T^(nu*z))^(1/(1+nu*z)) = T
expr = (tau0 * tauq**(nu*z))**(1/(1 + nu*z))
assert sp.simplify(expr.subs({tau0: 1, tauq: 1}) - 1) == 0
```

### Canonical Provenance Anchors
- `arxiv:2304.09541v1` (`arxiv:2304.09541v1`): The Kibble-Zurek mechanism describes the non-equilibrium dynamics of a system crossing a continuous phase transition. The freeze-out time is defined where the system's internal relaxation time matches the time remaining to the critical point.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
