---
ral_schema: '2.1'
ral_id: RAL-ENG-D8BDMQZ4C8
node_type: THEOREM
epistemic_tier: T1_CANONICAL
consensus_version: 1
taxonomy_code: eng.circuits-photonics
title: Exceptional point eigenvalue coalescence
formal_signature:
- H(alpha) = [[0, alpha], [1, 0]]
- alpha in C
- det(H - lambda*I) = 0
assumptions:
- The Hamiltonian H is defined as [[0, alpha], [1, 0]]
- alpha is a complex parameter
- The exceptional point occurs at alpha = 0
- H(0) is non-diagonalizable and possesses a geometric multiplicity of 1
- Similarity transformation P exists such that P^{-1}H(0)P = J
assumptions_hash: sha256:2524a97a064bbf1c5e2a1a098d62254a1f72f7e3e3c8e97d48b21ccb4214a5f9
verification:
  oracle_plugin: sympy_numeric
  oracle_status: PASS
  oracle_script_sha256: sha256:6fbe0bbc40c7ff40011a84ce48cb9d193a9bb15650a3978a2974424e6403778d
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
  quote_sha256: sha256:25922e6e5d19565572caa1adce44e256caa4b36c1e77e6afedb2d6c2b29261f8
  quote_char_len: 247
  pub_year: 2021
  peer_reviewed: true
  retracted: false
re_evaluate_after: '2028-12-16'
---

## Active Consensus (v1 — Effective 2026-12-17)

### Formal Statement
$$H(\alpha) = \begin{pmatrix} 0 & \alpha \\ 1 & 0 \end{pmatrix} \implies \det(H - \lambda I) = \lambda^2 - \alpha = 0. \text{ At } \alpha = 0, \lambda_1 = \lambda_2 = 0, \text{ and } H(0) \text{ is similar to the Jordan block } J = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \text{ via similarity transformation } P^{-1}H(0)P = J.$$

| Symbol | Meaning | Domain | SI Units |
| :--- | :--- | :--- | :--- |
| H | Hamiltonian matrix | complex-matrices | dimensionless |
| alpha | Coupling parameter | complex-numbers | dimensionless |
| lambda | Eigenvalue | complex-numbers | dimensionless |

### Failure Boundaries & Known Pathologies
- **Breaks when:** H(0) is not identical to the Jordan block J in the standard basis
- **Breaks when:** The statement does not imply H(0) = J, only that they share the same Jordan canonical form
- **Breaks when:** The algebraic multiplicity of lambda=0 is 2, while the geometric multiplicity is 1

### Executable Verification Kernel
```python
import sympy as sp
alpha = sp.Symbol('alpha')
H = sp.Matrix([[0, alpha], [1, 0]])
H0 = H.subs(alpha, 0)
J = sp.Matrix([[0, 1], [0, 0]])
P = sp.Matrix([[0, 1], [1, 0]])
assert H0.eigenvals() == {0: 2}
assert sp.simplify(P.inv() * H0 * P - J) == sp.zeros(2, 2)
assert H0.is_diagonalizable() == False
```

### Canonical Provenance Anchors
- `arxiv:1912.10048` (`arxiv:1912.10048`): The theorem describes the transition of a non-Hermitian system into a defective state where the geometric multiplicity of the eigenvalue is strictly less than the algebraic multiplicity.

## Active Challenges & Open Anomalies
- *(None)*

## Superseded & Archived
*(None)*
