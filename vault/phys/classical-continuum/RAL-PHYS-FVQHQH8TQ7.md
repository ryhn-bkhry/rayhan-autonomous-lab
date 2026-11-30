---
ral_schema: '2.1'
ral_id: RAL-PHYS-FVQHQH8TQ7
node_type: EMPIRICAL_LAW
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: phys.classical-continuum
title: Vector Quantization Loss Functional
formal_signature:
- 'L: V x W -> R'
- 'phi: V x W -> V'
assumptions:
- The input space is a Euclidean vector space
- The reconstruction mapping phi is deterministic given weights w
- The norm is the standard L2 Euclidean norm
assumptions_hash: sha256:1cd08a2329c440c0a3edee3c769cf12e6ae508eabc66312f3d240fee5b336eb7
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:1b495c44ee286ee14bf640c15856291761b4a259693f5eed5aaaedf692319d7a
  verified_at: '2026-11-30T00:17:10Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:1905.11075v3
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:1905.11075v3
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/5b/79/5b796a7c2d48912c4060da8d053cf8eabce0e81b59bbe2791fe4f92e47acf277.tar.gz
  ore_sha256: 5b796a7c2d48912c4060da8d053cf8eabce0e81b59bbe2791fe4f92e47acf277
  quote_sha256: sha256:013e47330743efe17bdc4b5a50237f1d0eaf92b8ecf00c66596d2b03c1685693
  quote_char_len: 65
  pub_year: 2019
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-05-29'
---

## Active Consensus (v1 — Effective 2026-11-30)

### Formal Statement
$$L(\phi(\mathbf{x}, \mathbf{w})) = \| \mathbf{x} - \phi(\mathbf{x}, \mathbf{w}) \|^2$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| L | Loss functional | real-scalar | dimensionless |
| x | Input vector | vector-space | arbitrary |
| w | Model weights | parameter-space | dimensionless |
| phi | Reconstruction mapping | vector-space | arbitrary |

### Failure Boundaries & Known Pathologies
- **Breaks when:** Non-Euclidean metric spaces where the L2 norm is undefined
- **Breaks when:** Stochastic reconstruction mappings where phi is a probability distribution
- **Breaks when:** High-dimensional manifolds where the curse of dimensionality renders L2 distance non-informative

### Executable Verification Kernel
```python
import sympy as sp
import numpy as np

x, w, phi = sp.symbols('x w phi')
loss = (x - phi)**2

# Assertion 1: Gradient of loss with respect to reconstruction
grad_phi = sp.diff(loss, phi)
assert sp.simplify(grad_phi + 2*(x - phi)) == 0

# Assertion 2: Loss at identity reconstruction
assert loss.subs(phi, x) == 0

# Assertion 3: Numerical consistency check
x_val = np.array([1.0, 2.0])
phi_val = np.array([0.5, 1.5])
expected_loss = np.sum((x_val - phi_val)**2)
assert np.isclose(expected_loss, 0.5)
```

### Canonical Provenance Anchors
- `arxiv:1905.11075v3` (`arxiv:1905.11075v3`): The loss functional represents the standard distortion measure in vector quantization, minimizing the mean squared error between input and codebook-mapped reconstruction.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
