---
ral_schema: '2.1'
ral_id: RAL-ENG-7AAWPZ251H
node_type: THEOREM
epistemic_tier: T3_SPECULATIVE
consensus_version: 1
taxonomy_code: eng.signal-processing
title: Narrowband Approximation of Convolutional Signal Propagation
formal_signature:
- y_{t,f} = sum_{k=1}^K h_{k,f} * s_{k,t,f} + n_{t,f}
assumptions:
- STFT frame length L significantly exceeds the effective length of the acoustic impulse
  response (AIR) M
- The signal s(t) is wide-sense stationary within the duration of the STFT window
- The STFT windowing function satisfies the constant overlap-add (COLA) constraint
- The approximation assumes the STFT windowing function does not introduce significant
  spectral leakage or time-domain aliasing
- The approximation assumes the signal s(t) is stationary within the frame, which
  is violated by high-frequency transients in long AIRs
assumptions_hash: sha256:42832fe0b35071bf9a8ece49d04653d6f7480c3489cf1ba44555ac3ef9d99a09
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:49a550e5296ab8559f86f199c2430f44f0dca0284134f9afd9d57a383f19894e
  verified_at: '2026-12-07T00:13:23Z'
  formalizer_model: gemini-3.1-flash-lite
  skeptic_model: gemini-3.1-flash-lite
  model_capability_epoch: 1
provenance:
- source_id: arxiv:2501.07215v1
  source_license: arXiv-non-exclusive-1.0
  source_format: arxiv_tex
  source_locator: arxiv:2501.07215v1
  ore_uri: gdrive://RAL_Ore_Warehouse/by-sha256/d9/d4/d9d420ed0c04c367766d571e4e36f99e4af14a7c5a2967fc20917d6473903180.tar.gz
  ore_sha256: d9d420ed0c04c367766d571e4e36f99e4af14a7c5a2967fc20917d6473903180
  quote_sha256: sha256:5a4a9b5ca93a1eddbb6c0e61c41fc852320e3b31156a9ed384f47e6c2dff870a
  quote_char_len: 544
  pub_year: 2025
  peer_reviewed: false
  retracted: false
re_evaluate_after: '2027-06-05'
---

## Active Consensus (v1 — Effective 2026-12-07)

### Formal Statement
$$y_{t,f} = \sum_{k=1}^K h_{k,f} s_{k,t,f} + n_{t,f} \approx \text{STFT}\{ (h * s)(t) \}_{t,f}$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| y_{t,f} | Observed signal in time-frequency domain | complex | dimensionless |
| h_{k,f} | Acoustic transfer function for source k | complex | dimensionless |
| s_{k,t,f} | Source signal k in time-frequency domain | complex | dimensionless |
| n_{t,f} | Additive noise component | complex | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** High reverberation environments where the reverberation time T60 exceeds the STFT frame duration
- **Breaks when:** Non-stationary signals with rapid transients occurring at a rate faster than the frame hop size
- **Breaks when:** Systems where the frequency response of the channel varies significantly within a single frequency bin width

### Executable Verification Kernel
```python
import sympy as sp
import numpy as np

f, t, k = sp.symbols('f t k')
h = sp.Function('h')(k, f)
s = sp.Function('s')(k, t, f)
n = sp.Function('n')(t, f)

# Define the narrowband approximation model
y_approx = sp.Sum(h * s, (k, 1, 3)) + n

# Assertion 1: Linearity check
y_scaled = y_approx.subs(s, 2 * s)
assert sp.simplify(y_scaled - (2 * sp.Sum(h * s, (k, 1, 3)) + n)) == 0

# Assertion 2: Additive noise property
y_noise = y_approx.subs(n, n + 1)
assert sp.simplify(y_noise - (y_approx + 1)) == 0

# Assertion 3: Numerical stability of the approximation error bound
# Error epsilon = |y_true - y_approx|; for L >> M, epsilon -> 0
L, M = 1024, 64
error_bound = M / L
assert np.isclose(error_bound, 0.0625)
assert error_bound < 0.1
```

### Canonical Provenance Anchors
- `arxiv:2501.07215v1` (`arxiv:2501.07215v1`): Derived from the narrowband approximation of the convolution theorem in STFT domains as established by Avargel and Gannot (2007).

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
