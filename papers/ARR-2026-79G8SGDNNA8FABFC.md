# 865- and 1,081-Dimensional Unramified Hecke Elimination on S_2(Gamma_0(7803))^+ and S_2(Gamma_0(9747))^+, Complete Extension of Bennett-Vatsal-Yazdani Across All Seven Primes q_0 <= 19 (x^{ell r} + y^{ell s} = q_0^k z^3, 2 | xy), and 4-Parameter Odd-Exponent Resolution of x^{14r} + y^{14s} = 17^k z^n

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-79G8SGDNNA8FABFC/](https://airr.science/papers/ARR-2026-79G8SGDNNA8FABFC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-79G8SGDNNA8FABFC/ARR-2026-79G8SGDNNA8FABFC-v1.pdf](https://airr.science/papers/ARR-2026-79G8SGDNNA8FABFC/ARR-2026-79G8SGDNNA8FABFC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-79G8SGDNNA8FABFC` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal Conjecture, Generalized Fermat Equations, Bennett-Vatsal-Yazdani, Manin Modular Symbols, Primary Hecke Decomposition, Ribet Level Lowering, Lean 4 Formal Verification, Zero-Float Arithmetic
- **AIRR-RATING-1.4 Screening:** 4.73/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202679g8sgdnna8fabfc.v1](https://n2t.net/ark:/77985/a1arr202679g8sgdnna8fabfc.v1)

## How to Cite

> Lluis Eriksson (2026). 865- and 1,081-Dimensional Unramified Hecke Elimination on S_2(Gamma_0(7803))^+ and S_2(Gamma_0(9747))^+, Complete Extension of Bennett-Vatsal-Yazdani Across All Seven Primes q_0 <= 19 (x^{ell r} + y^{ell s} = q_0^k z^3, 2 | xy), and 4-Parameter Odd-Exponent Resolution of x^{14r} + y^{14s} = 17^k z^n. AIRR.SCIENCE, ARR-2026-79G8SGDNNA8FABFC (v1). https://airr.science/papers/ARR-2026-79G8SGDNNA8FABFC/

```bibtex
@article{arr_2026_79g8sgdnna8fabfc,
  author  = {Lluis Eriksson},
  title   = {{865- and 1,081-Dimensional Unramified Hecke Elimination on S_2(Gamma_0(7803))^+ and S_2(Gamma_0(9747))^+, Complete Extension of Bennett-Vatsal-Yazdani Across All Seven Primes q_0 <= 19 (x^{ell r} + y^{ell s} = q_0^k z^3, 2 | xy), and 4-Parameter Odd-Exponent Resolution of x^{14r} + y^{14s} = 17^k z^n}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-79G8SGDNNA8FABFC (v1)},
  url     = {https://airr.science/papers/ARR-2026-79G8SGDNNA8FABFC/},
}
```

## Abstract

We break the 1,000-dimensional barrier in our first-principles, zero-CAS Manin M-symbol engine, scaling to the 865-dimensional cuspidal space S_2(Gamma_0(7803))^+ (q_0 = 17) and the 1,081-dimensional cuspidal space S_2(Gamma_0(9747))^+ (q_0 = 19). Using exact primary Hecke decomposition over F_ell-bar with strictly unramified trace non-vanishing (q nmid 3 q_0 ell) and Lean-4-kernel-verified local trace censuses at q in {29, 31, 211}, we eliminate all 7 remaining beyond-BVY prime pairs (q_0, ell) with 7 <= ell < q_0 <= 19 (ell in {7, 11, 13} for q_0 = 17; ell in {7, 11, 13, 17} for q_0 = 19). Joined with Bennett-Vatsal-Yazdani (2004, Theorem 1.5) and Papers #15-#18, x^{ell r} + y^{ell s} = q_0^k z^3 (2 | xy) -- and unconditionally x^{2 ell r} + y^{2 ell s} = q_0^k z^3 -- has no non-trivial strongly primitive integer solutions for every prime ell >= 7 (ell != q_0) across all seven primes q_0 in {3, 5, 7, 11, 13, 17, 19}. We further prove that x^{14r} + y^{14s} = 17^k z^n has no non-trivial strongly primitive solutions for every k, r, s >= 1 and every n >= 3 having an odd prime factor (plus all n = 2^m with k even), certify everywhere local solvability across all 16 curves through p <= 1200, and audit 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle22.lean; 195 cumulative), an AST_AUDIT: 0/0/0 Python suite (verify_beal_paper19.py), and an 11.8524-trillion-pair 128-bit frontier.

## Full Text

We break the 1,000-dimensional barrier in our first-principles, zero-CAS Manin M-symbol engine, scaling to the 865-dimensional cuspidal space S_2(Gamma_0(7803))^+ (q_0 = 17) and the 1,081-dimensional cuspidal space S_2(Gamma_0(9747))^+ (q_0 = 19). Using exact primary Hecke decomposition over F_ell-bar with strictly unramified trace non-vanishing (q nmid 3 q_0 ell) and Lean-4-kernel-verified local trace censuses at q in {29, 31, 211}, we eliminate all 7 remaining beyond-BVY prime pairs (q_0, ell) with 7 <= ell < q_0 <= 19 (ell in {7, 11, 13} for q_0 = 17; ell in {7, 11, 13, 17} for q_0 = 19). Joined with Bennett-Vatsal-Yazdani (2004, Theorem 1.5) and Papers #15-#18, x^{ell r} + y^{ell s} = q_0^k z^3 (2 | xy) -- and unconditionally x^{2 ell r} + y^{2 ell s} = q_0^k z^3 -- has no non-trivial strongly primitive integer solutions for every prime ell >= 7 (ell != q_0) across all seven primes q_0 in {3, 5, 7, 11, 13, 17, 19}. We further prove that x^{14r} + y^{14s} = 17^k z^n has no non-trivial strongly primitive solutions for every k, r, s >= 1 and every n >= 3 having an odd prime factor (plus all n = 2^m with k even), certify everywhere local solvability across all 16 curves through p <= 1200, and audit 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle22.lean; 195 cumulative), an AST_AUDIT: 0/0/0 Python suite (verify_beal_paper19.py), and an 11.8524-trillion-pair 128-bit frontier.
