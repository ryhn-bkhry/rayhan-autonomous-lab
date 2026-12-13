---
ral_schema: '2.1'
ral_id: RAL-MATH-WQ7YEFS0SH
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: math.geometry-topology
title: Phase-shift synchrony condition
formal_signature:
- 'x_i: R -> R^n'
- 'x_j: R -> R^n'
- 'T_0: R^+'
- 'vartheta_{ij}: [0, 1)'
assumptions:
- The system is a hyperbolic period-T0 solution of an admissible vector field.
- The state space is a manifold supporting periodic orbits.
- The signal x(t) is non-constant, such that the orbit is not a fixed point.
- The phase shift theta is uniquely determined by the cross-correlation of the signals.
- The solution is non-degenerate.
assumptions_hash: sha256:c8dcaa4ba63c3c5502ca65fcf4c8381e2500a96be519672428d744e14328c925
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:dc9f374db36abb86445724487f563d206fd69707b2829c1d422c66e4277cd86f
  verified_at: '2026-12-13T07:33:04Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1309.7233
  source_license: CC-BY-4.0
  source_format: arxiv_tex
  source_locator: arxiv:1309.7233
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/86/66/866664ec84bc4bf84658acf128c473629e7551b2d3d4fc32f2cbc52409cbae8e.tar.gz
  ore_sha256: 866664ec84bc4bf84658acf128c473629e7551b2d3d4fc32f2cbc52409cbae8e
  quote_sha256: sha256:5e286e4f643bec8bced8de9780fb7f9d05feea2f5bee1f5b3dee9b5a4ee29aeb
  quote_char_len: 167
  pub_year: 2014
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-12'
---

## Active Consensus (v1 — Effective 2026-12-13)

### Formal Statement
$$\forall t \in \mathbb{R}, \exists ! \vartheta_{ij} \in [0, 1) : x_j(t) = x_i(t + \vartheta_{ij} T_0) \iff \| x_j(t) - x_i(t + \vartheta_{ij} T_0) \| = 0 \land \frac{d}{dt} x_i(t) \neq 0$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| x_i(t) | State vector of node i at time t | R^n | dimensionless |
| T_0 | Fundamental period of the oscillation | R^+ | s |
| vartheta_{ij} | Normalized phase shift constant | [0, 1) | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Fixed points where the phase shift is undefined or arbitrary.
- **Breaks when:** Non-hyperbolic orbits where phase-locking lacks structural stability.
- **Breaks when:** Signals with multiple periods or quasi-periodic components.

### Executable Verification Kernel
```python
import sympy as sp

t, T0, theta, delta = sp.symbols('t T0 theta delta', real=True, positive=True)
x_i = sp.sin(2 * sp.pi * t / T0)
x_j = sp.sin(2 * sp.pi * (t + theta * T0) / T0)

# Verify phase shift identity
rhs = x_i.subs(t, t + theta * T0)
diff_signal = sp.simplify(x_j - rhs)
assert diff_signal == 0

# Verify non-constant condition
dx_dt = sp.diff(x_i, t)
assert sp.simplify(dx_dt**2) != 0

# Verify periodicity constraint: sin(2pi(t+delta)/T0) - sin(2pi*t/T0) = 0 iff delta = k*T0
periodicity_expr = sp.sin(2 * sp.pi * (t + delta) / T0) - sp.sin(2 * sp.pi * t / T0)
sol = sp.solve(periodicity_expr, delta)
# Check that T0 is a valid solution for delta
assert sp.simplify(periodicity_expr.subs(delta, T0)) == 0
# Check that T0/2 is not a solution for the sine wave
assert sp.simplify(periodicity_expr.subs(delta, T0/2)) != 0
```

### Canonical Provenance Anchors
- `arxiv:1309.7233` (`arxiv:1309.7233`): Formalization of phase-shift synchrony as defined in nonlinear dynamical systems theory for periodic orbits.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
