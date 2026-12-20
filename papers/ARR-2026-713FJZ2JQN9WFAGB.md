# Exact Disk Rigidity for Crouzeix's Constant in Every Finite Dimension: Resolution of Crouzeix's Open Problem 8

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-713FJZ2JQN9WFAGB/](https://airr.science/papers/ARR-2026-713FJZ2JQN9WFAGB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-713FJZ2JQN9WFAGB/ARR-2026-713FJZ2JQN9WFAGB-v1.pdf](https://airr.science/papers/ARR-2026-713FJZ2JQN9WFAGB/ARR-2026-713FJZ2JQN9WFAGB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-713FJZ2JQN9WFAGB` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional Analysis, math.CV, math.SP, math.MG
- **Keywords:** Crouzeix conjecture, Crouzeix Open Problem 8, numerical range, K-spectral sets, disk rigidity, double-layer potential, Schwarz function, Blaschke products
- **AIRR-RATING-1.4 Screening:** 7.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026713fjz2jqn9wfagb.v1](https://n2t.net/ark:/77985/a1arr2026713fjz2jqn9wfagb.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Disk Rigidity for Crouzeix's Constant in Every Finite Dimension: Resolution of Crouzeix's Open Problem 8. AIRR.SCIENCE, ARR-2026-713FJZ2JQN9WFAGB (v1). https://airr.science/papers/ARR-2026-713FJZ2JQN9WFAGB/

```bibtex
@article{arr_2026_713fjz2jqn9wfagb,
  author  = {Lluis Eriksson},
  title   = {{Exact Disk Rigidity for Crouzeix's Constant in Every Finite Dimension: Resolution of Crouzeix's Open Problem 8}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-713FJZ2JQN9WFAGB (v1)},
  url     = {https://airr.science/papers/ARR-2026-713FJZ2JQN9WFAGB/},
}
```

## Abstract

For a nonempty proper open convex domain Omega subsetneq C and an integer d >= 2, let C(Omega, d) = sup{||r(A)||: A in M_d(C), W(A) subset Omega, r rational with |r(z)| <= 1 on Omega} denote the d-dimensional Crouzeix constant of Omega, where W(A) is the numerical range of A. In Section 11 of his 2016 paper (SIAM J. Matrix Anal. Appl. 37(1):420-442; arXiv:1601.06159, p. 21, Open Problem 8), Michel Crouzeix asked whether the equality C(Omega, d) = 2 implies that Omega is a disk, noting that this characterization was known only for d = 2. We resolve Crouzeix's Open Problem 8 affirmatively in every finite dimension d >= 2 and for every nonempty proper open convex domain Omega subsetneq C (bounded or unbounded, with no boundary regularity assumptions): C(Omega, d) = 2 if and only if Omega is a bounded open disk. The proof combines four self-contained mechanisms: (i) an exact sum-of-squares equality analysis of the double-layer 2-dilation telescoping identity at norm kappa = 2, yielding pointwise boundary nullity P_Omega(s)(y - f(s)x) = 0 and immediate exclusion of every unbounded convex domain with positive recession opening angle via a positive point mass at infinity; (ii) a no-flat-segment rigidity lemma excluding straight boundary edges (including the infinite strip) and enforcing strict convexity; (iii) commutator Schur-complement elimination in the reducing subspace span{y, x}, proving rationality of the extremal map f and constructing a rational Schwarz function S(z) whose pole structure forces Omega to be a disk (and rules out zero-angle unbounded domains by asymptotic branch comparison); and (iv) an affine-rescaling, Blaschke-selection, and Sylvester-decoupling induction on d >= 1 that eliminates boundary-pinch and splitting sequences without smoothness hypotheses. As a self-contained corollary, every matrix A in M_d(C) (d >= 2) achieving psi(A) = 2 must have a closed disk as its numerical range, and we obtain a direct classification of all 3x3 matrices satisfying psi(A) = 2 without any a priori disk hypothesis. All analytic and functional-theoretic arguments are proved directly in the paper; the exact algebraic core identities, rational Q[sqrt(2)] witnesses, and explicit non-disk test cases are additionally checked by an AST-verified zero-float symbolic verifier, 50-digit multiprecision quadrature, an adversarial pytest suite, and 18 constructive Init-only Lean 4.36.0 theorems.

## Full Text

For a nonempty proper open convex domain Omega subsetneq C and an integer d >= 2, let C(Omega, d) = sup{||r(A)||: A in M_d(C), W(A) subset Omega, r rational with |r(z)| <= 1 on Omega} denote the d-dimensional Crouzeix constant of Omega, where W(A) is the numerical range of A. In Section 11 of his 2016 paper (SIAM J. Matrix Anal. Appl. 37(1):420-442; arXiv:1601.06159, p. 21, Open Problem 8), Michel Crouzeix asked whether the equality C(Omega, d) = 2 implies that Omega is a disk, noting that this characterization was known only for d = 2. We resolve Crouzeix's Open Problem 8 affirmatively in every finite dimension d >= 2 and for every nonempty proper open convex domain Omega subsetneq C (bounded or unbounded, with no boundary regularity assumptions): C(Omega, d) = 2 if and only if Omega is a bounded open disk. The proof combines four self-contained mechanisms: (i) an exact sum-of-squares equality analysis of the double-layer 2-dilation telescoping identity at norm kappa = 2, yielding pointwise boundary nullity P_Omega(s)(y - f(s)x) = 0 and immediate exclusion of every unbounded convex domain with positive recession opening angle via a positive point mass at infinity; (ii) a no-flat-segment rigidity lemma excluding straight boundary edges (including the infinite strip) and enforcing strict convexity; (iii) commutator Schur-complement elimination in the reducing subspace span{y, x}, proving rationality of the extremal map f and constructing a rational Schwarz function S(z) whose pole structure forces Omega to be a disk (and rules out zero-angle unbounded domains by asymptotic branch comparison); and (iv) an affine-rescaling, Blaschke-selection, and Sylvester-decoupling induction on d >= 1 that eliminates boundary-pinch and splitting sequences without smoothness hypotheses. As a self-contained corollary, every matrix A in M_d(C) (d >= 2) achieving psi(A) = 2 must have a closed disk as its numerical range, and we obtain a direct classification of all 3x3 matrices satisfying psi(A) = 2 without any a priori disk hypothesis. All analytic and functional-theoretic arguments are proved directly in the paper; the exact algebraic core identities, rational Q[sqrt(2)] witnesses, and explicit non-disk test cases are additionally checked by an AST-verified zero-float symbolic verifier, 50-digit multiprecision quadrature, an adversarial pytest suite, and 18 constructive Init-only Lean 4.36.0 theorems.
