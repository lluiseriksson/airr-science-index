# Katz-Deligne Monodromy, Exact p-Adic Multiplicative Quartic Magic, Birch Cubic Fourth Moments, Parity-Reflection Symplectic Jumps, and Stabilizer-Fidelity Density Barriers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-20NQ77ZH5P8PCTQQ/](https://airr.science/papers/ARR-2026-20NQ77ZH5P8PCTQQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-20NQ77ZH5P8PCTQQ/ARR-2026-20NQ77ZH5P8PCTQQ-v1.pdf](https://airr.science/papers/ARR-2026-20NQ77ZH5P8PCTQQ/ARR-2026-20NQ77ZH5P8PCTQQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-20NQ77ZH5P8PCTQQ` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Mathematical Physics
- **Keywords:** stabilizer Renyi entropy, quantum magic, Gowers U3 uniformity, Katz-Deligne monodromy, p-adic arithmetic, quartic exponential sums, Kloosterman sums, Paley difference sets, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.17/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202620nq77zh5p8pctqq.v1](https://n2t.net/ark:/77985/a1arr202620nq77zh5p8pctqq.v1)

## How to Cite

> Lluis Eriksson (2026). Katz-Deligne Monodromy, Exact p-Adic Multiplicative Quartic Magic, Birch Cubic Fourth Moments, Parity-Reflection Symplectic Jumps, and Stabilizer-Fidelity Density Barriers. AIRR.SCIENCE, ARR-2026-20NQ77ZH5P8PCTQQ (v1). https://airr.science/papers/ARR-2026-20NQ77ZH5P8PCTQQ/

```bibtex
@article{arr_2026_20nq77zh5p8pctqq,
  author  = {Lluis Eriksson},
  title   = {{Katz-Deligne Monodromy, Exact p-Adic Multiplicative Quartic Magic, Birch Cubic Fourth Moments, Parity-Reflection Symplectic Jumps, and Stabilizer-Fidelity Density Barriers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-20NQ77ZH5P8PCTQQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-20NQ77ZH5P8PCTQQ/},
}
```

## Abstract

Building on the exact identity Xi_G(|psi>) = 2^{-M_2(|psi>)} = |G|^4 ||psi||_{U^3(G)}^8 equating the 2-stabilizer Renyi entropy (quantum magic) of a pure state on a finite abelian group G with its Gowers U^3 uniformity norm, we establish an arithmetic and algebro-geometric hierarchy governing non-stabilizer resources in prime, prime-power, and composite dimensions. First, for every prime p >= 5 and every quartic phase state |psi_f> (c_4 != 0), we prove the exact coefficient-independent law Xi_p(|psi_f>) = (3p^2 - 3p + 1)/p^3 and an elementary proof of the exact affine cubic fourth moment sum_b |sum_x omega_p^{a x^3 + b x}|^4 = p^2(2p - 1). Over composite moduli Z_d, quartic magic obeys exact CRT multiplicativity with prime-power factor f(p,e) for p >= 5 (yielding d*Xi_{p^e} = (1/2)(1 - 1/p)^2 (log_p d)^2 (1 + O(1/e)) and an asymptotic 2 log_2 log_p d bit magic deficit), a shifted 3-adic law f(3, e - 1), and a universal 2-adic sign-cancellation law Xi_8 = 3/4 and Xi_{2^e} = (e^2 - 7e + 26)/2^e for all e >= 4 (giving exact M_2 = 1 bit at d = 32). Second, we prove a parity-reflection hyperplane identity for odd d and unite it with Katz-Deligne equidistribution and Schur's lemma on V^{otimes 2} = Sym^2 V + 1 + Lambda^2_0 V to explain the exact staircase p*Xi_p(|psi_{x^k}>) -> 2 (k=3), 3 (k=4, odd k >= 5 with SL(k-2), and Kloosterman x^{-1} via a centered rank-4 SL(4) sheaf), and 4 (even k >= 6 with Sp(k-2)). Third, avoiding Clifford transitivity on arbitrary finite abelian groups via maximal abelian stabilizer subgroups, we prove the exact piecewise Stabilizer-Fidelity Parabola strictly sharpening F^4 on [1/d, 1) and a dimension-independent 4 log_2(1/delta) binary density ceiling that traps Paley quadratic-residue states beneath 4 log_2(2p/(p-1)) -> 4 bits while signed Legendre character states escape logarithmically via [2]*Kl_2 and the SU(2) Sato-Tate Catalan number C_2 = 2. Core algebraic identities are formalized in standalone zero-import Lean 4.36.0 (32 theorems, 0 sorry, 0 Classical.choice) and verified by an AST-audited zero-float exact-Q / Z[zeta_d] suite.

## Full Text

Building on the exact identity Xi_G(|psi>) = 2^{-M_2(|psi>)} = |G|^4 ||psi||_{U^3(G)}^8 equating the 2-stabilizer Renyi entropy (quantum magic) of a pure state on a finite abelian group G with its Gowers U^3 uniformity norm, we establish an arithmetic and algebro-geometric hierarchy governing non-stabilizer resources in prime, prime-power, and composite dimensions. First, for every prime p >= 5 and every quartic phase state |psi_f> (c_4 != 0), we prove the exact coefficient-independent law Xi_p(|psi_f>) = (3p^2 - 3p + 1)/p^3 and an elementary proof of the exact affine cubic fourth moment sum_b |sum_x omega_p^{a x^3 + b x}|^4 = p^2(2p - 1). Over composite moduli Z_d, quartic magic obeys exact CRT multiplicativity with prime-power factor f(p,e) for p >= 5 (yielding d*Xi_{p^e} = (1/2)(1 - 1/p)^2 (log_p d)^2 (1 + O(1/e)) and an asymptotic 2 log_2 log_p d bit magic deficit), a shifted 3-adic law f(3, e - 1), and a universal 2-adic sign-cancellation law Xi_8 = 3/4 and Xi_{2^e} = (e^2 - 7e + 26)/2^e for all e >= 4 (giving exact M_2 = 1 bit at d = 32). Second, we prove a parity-reflection hyperplane identity for odd d and unite it with Katz-Deligne equidistribution and Schur's lemma on V^{otimes 2} = Sym^2 V + 1 + Lambda^2_0 V to explain the exact staircase p*Xi_p(|psi_{x^k}>) -> 2 (k=3), 3 (k=4, odd k >= 5 with SL(k-2), and Kloosterman x^{-1} via a centered rank-4 SL(4) sheaf), and 4 (even k >= 6 with Sp(k-2)). Third, avoiding Clifford transitivity on arbitrary finite abelian groups via maximal abelian stabilizer subgroups, we prove the exact piecewise Stabilizer-Fidelity Parabola strictly sharpening F^4 on [1/d, 1) and a dimension-independent 4 log_2(1/delta) binary density ceiling that traps Paley quadratic-residue states beneath 4 log_2(2p/(p-1)) -> 4 bits while signed Legendre character states escape logarithmically via [2]*Kl_2 and the SU(2) Sato-Tate Catalan number C_2 = 2. Core algebraic identities are formalized in standalone zero-import Lean 4.36.0 (32 theorems, 0 sorry, 0 Classical.choice) and verified by an AST-audited zero-float exact-Q / Z[zeta_d] suite.
