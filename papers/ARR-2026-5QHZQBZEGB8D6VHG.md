# Universal Strict Subset Utility Monotonicity, Capped-Score Bounds, Exact Delegated-Choice Rational-Order Constants, and Arbitrary-Degree Homogeneous Bernstein Lower Bounds in Lean 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5QHZQBZEGB8D6VHG/](https://airr.science/papers/ARR-2026-5QHZQBZEGB8D6VHG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5QHZQBZEGB8D6VHG/ARR-2026-5QHZQBZEGB8D6VHG-v2.pdf](https://airr.science/papers/ARR-2026-5QHZQBZEGB8D6VHG/ARR-2026-5QHZQBZEGB8D6VHG-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5QHZQBZEGB8D6VHG` (`v2`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics
- **AIRR-RATING-1.4 Screening:** 3.53/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24648083](https://doi.org/10.5281/zenodo.24648083) · **ARK:** [ark:/77985/a1arr20265qhzqbzegb8d6vhg.v2](https://n2t.net/ark:/77985/a1arr20265qhzqbzegb8d6vhg.v2)

## How to Cite

> Lluis Eriksson (2026). Universal Strict Subset Utility Monotonicity, Capped-Score Bounds, Exact Delegated-Choice Rational-Order Constants, and Arbitrary-Degree Homogeneous Bernstein Lower Bounds in Lean 4. AIRR.SCIENCE, ARR-2026-5QHZQBZEGB8D6VHG (v2). https://airr.science/papers/ARR-2026-5QHZQBZEGB8D6VHG/ https://doi.org/10.5281/zenodo.24648083

```bibtex
@article{arr_2026_5qhzqbzegb8d6vhg,
  author  = {Lluis Eriksson},
  title   = {{Universal Strict Subset Utility Monotonicity, Capped-Score Bounds, Exact Delegated-Choice Rational-Order Constants, and Arbitrary-Degree Homogeneous Bernstein Lower Bounds in Lean 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5QHZQBZEGB8D6VHG (v2)},
  url     = {https://airr.science/papers/ARR-2026-5QHZQBZEGB8D6VHG/},
  doi     = {10.5281/zenodo.24648083},
}
```

## Abstract

Upgrades ARR-2026-5QHZQBZEGB8D6VHG v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/DelegatedMenuCore.lean, 5/5 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an AST-clean (0/0/0) stdlib-only exact-Z/Q Python verifier (src/verify_menu_v2.py, 4/4 pytest -W error).

## Full Text

Universal Strict Subset Utility Monotonicity, Capped-Score
Bounds, Exact Delegated-Choice Rational-Order Constants, and
Arbitrary-Degree Homogeneous Bernstein Lower Bounds in Lean 4
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
2026-12-05
AIRR.SCIENCE · ARR-2026-5QHZQBZEGB8D6VHG v2 [Mathematics] 2026-12-05
Abstract
Version 2 upgradesARR-2026-5QHZQBZEGB8D6VHG v1 to a standalone, zero-import, uni-
versally quantified Lean 4.36.0 mechanization (lean/DelegatedMenuCore.lean, 5/5 audited
public theorems: 4 core theorems + 1 strict finite-sum lemma, 0sorry, 0 warnings under
-DwarningAsError=true, 0 custom axioms) paired with an AST-clean (0/0/0) stdlib-only
exact-Z/Q Python verifier (src/verify_menu_v2.py, 4/4 pytest -W error). Motivated
by downward-closed delegated choice [2, 1], we prove universally in Lean 4: (1) strict sub-
set monotonicity of additive positive utilities over Bool-encoded subsets ofFin n; (2) uni-
versal scalar capped-score monotonicity and domination; (3) verified exact integer-scaled
rational-order inequalities for constants extracted from Abdi et al. [1, Section 4] (29/70 <
48105/100000 < 30/61 < 500/1011 < 5011/10110 < 1/2, positivity of 168034/70785, and
1874/1000 < 15/8); and (4) an arbitrary-degree integer homogeneous Bernstein weighted
lower boundm ∑d
k=0 Bd,k(x, y) ≤∑d
k=0 ckBd,k(x, y).
1 Introduction and Formal-vs-Computational Scope
Delegated-choice mechanisms under downward-closed constraints rely on inclusion-maximality of
positive-utility best responses, capped-menu monotone scores, and Bernstein-basis lower bounds
[2, 1].
Remark 1.1 (Scope Calibration). Every universal theorem in Section 2 is machine-checked
directly in standalone Lean 4.36.0 (lean/ DelegatedMenuCore. lean, 5/5 audited public theo-
rems). Full stochastic menu optimization, randomized utility-aware delegation impossibility
proofs, and probabilistic Efron–Stein arguments are cited from Abdi et al. [1] as motivating
context and are not formalized in Lean. Companion recordsARR-2026-33WRPE9H2N84PR9Q and
ARR-2026-3H5P6W2XWQ98K81C target the same source preprint and are cross-linked for scope trans-
parency. Concrete exact-Z/Q checks are executed insrc/ verify_ menu_ v2. py.
2 Universally Quantified Lean 4 Theorems
Inside namespace DelegatedMenuCore, we definesumFin, setUtil, imin, binom, ipow, sumTo, and
bernTerm.
Theorem 2.1 (Universal Strict Subset Utility Monotonicity). Formalized as best_ response_
strict_ inclusion (via sumFin_ lt_ of_ le_ and_ strict): for everyn ∈N, strictly positive utilities
u : Finn →Z, and Bool-indicator subsetsS, T : Finn →Bool with S ⊊ T, setUtil(u, S) <
setUtil(u, T) strictly.
1

Theorem 2.2 (Universal Scalar Capped-Score Monotonicity). Formalized as capped_ menu_
monotone : for all v1, v2, C∈Z with v1 ≤v2, min(v1, C) ≤min(v2, C), min(v1, C) ≤C, and
min(v1, C) ≤v1.
Theorem 2.3 (Exact Rational-Order Comparisons for Constants from Abdi et al. [1, Sec-
tion 4]). Formalized asknapsack_ and_ section4_ margins: for every positive integer scaleS ≥1,
the cleared-denominator strict inequalities for the rational constants extracted from Abdi et al.
[1, Section 4] hold: 29/70 < 48105/100000 < 30/61 < 500/1011 < 5011/10110 < 1/2, to-
gether with positivity of the margin numerator168034 S >0 (matching the exact rational margin
168034/70785 > 0 verified insrc/ verify_ menu_ v2. py) and1874/1000 < 15/8.
Theorem 2.4 (Universal Arbitrary-Degree Homogeneous Bernstein Weighted Lower Bound).
Formalized asbernstein_ convex_ lower_ bound: for everyd ∈N, integersx, y, m∈Z with x, y≥
0, and integer weightsc : N →Z satisfying ck ≥m for all 0 ≤k ≤d, the unnormalized homoge-
neous Bernstein termsBd,k(x, y) =
(d
k
)
xkyd−k satisfy m ∑d
k=0 Bd,k(x, y) ≤∑d
k=0 ckBd,k(x, y).
3 Exact- Z/Q Verification and Reproducibility
All 5 public Lean theorems compile under lean -DwarningAsError=true on lean/
DelegatedMenuCore.lean with zero warnings and zero custom axioms (audited in
data/lean_axioms_audit.txt). Table 1 summarizes the companion stdlib-only exact- Z/Q
suite (src/verify_menu_v2.py, tests/test_menu_v2.py, AST 0/0/0, 4/4pytest -W error).
Table 1: Summary of exact-Z/Q verification checks for ARR-2026-5QHZQBZEGB8D6VHG v2.
Verification Component Exact Result Artifact
Inclusion & capped
menus
Strict gap+5 on Fin 5+ 9/9 cap checks Thms. 2.1–2.2 +
Python
Knapsack separation Exact Q strict chain29/70 < ··· < 1/2 Thm. 2.3 + Python
Bernstein lower bound 28/28 degree d ∈[1, 7] convex lower bounds Thm. 2.4 + Python
References
[1] Hamed Abdi, Kiarash Banihashem, MohammadTaghi Hajiaghayi, and Danny Mittal. Im-
proved downward-closed delegation bounds. arXiv:2611.33095 [cs.GT], November 2026.
[2] Jon Kleinberg and Robert Kleinberg. Delegated search approximates efficient search. In
Proceedings of the 2018 ACM Conference on Economics and Computation (EC), pages 287–
302, 2018.
2
