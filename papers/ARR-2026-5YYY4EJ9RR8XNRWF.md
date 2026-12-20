# Two-Moment Log-Determinant Sandwiches, Fourth-Order Loewner Operator-Mean Enclosures, Maclaurin-Schur Resolvent Bounds, and Rebalanced Perron-Root Brackets

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5YYY4EJ9RR8XNRWF/](https://airr.science/papers/ARR-2026-5YYY4EJ9RR8XNRWF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5YYY4EJ9RR8XNRWF/ARR-2026-5YYY4EJ9RR8XNRWF-v2.pdf](https://airr.science/papers/ARR-2026-5YYY4EJ9RR8XNRWF/ARR-2026-5YYY4EJ9RR8XNRWF-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5YYY4EJ9RR8XNRWF` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Algebra, Applied mathematics
- **Keywords:** log-determinant bounds, Gauss-Radau quadrature, Kubo-Ando geometric mean, arithmetic-harmonic mean, Loewner order, Maclaurin inequality, Schur decomposition, resolvent bounds, Perron-Frobenius theorem, Collatz-Wielandt, Lean 4, zero-float verification
- **AIRR-RATING-1.4 Screening:** 5.20/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731759](https://doi.org/10.5281/zenodo.24731759) · **ARK:** [ark:/77985/a1arr20265yyy4ej9rr8xnrwf.v2](https://n2t.net/ark:/77985/a1arr20265yyy4ej9rr8xnrwf.v2)

## How to Cite

> Lluis Eriksson (2026). Two-Moment Log-Determinant Sandwiches, Fourth-Order Loewner Operator-Mean Enclosures, Maclaurin-Schur Resolvent Bounds, and Rebalanced Perron-Root Brackets. AIRR.SCIENCE, ARR-2026-5YYY4EJ9RR8XNRWF (v2). https://airr.science/papers/ARR-2026-5YYY4EJ9RR8XNRWF/ https://doi.org/10.5281/zenodo.24731759

```bibtex
@article{arr_2026_5yyy4ej9rr8xnrwf,
  author  = {Lluis Eriksson},
  title   = {{Two-Moment Log-Determinant Sandwiches, Fourth-Order Loewner Operator-Mean Enclosures, Maclaurin-Schur Resolvent Bounds, and Rebalanced Perron-Root Brackets}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5YYY4EJ9RR8XNRWF (v2)},
  url     = {https://airr.science/papers/ARR-2026-5YYY4EJ9RR8XNRWF/},
  doi     = {10.5281/zenodo.24731759},
}
```

## Abstract

We present a unified framework of algebraic spectral certificate enclosures that bound four fundamental matrix functionals---symmetric positive definite (SPD) log-determinants and inverse traces, geometric operator means A # B, non-normal Schur nilpotent powers N^k and resolvents, and Perron-Frobenius spectral radii rho(A)---using only low-order algebraic invariants computable without O(n^3) eigendecompositions. Every algebraic identity and inequality across all four pillars is formalized and machine-checked in a standalone, zero-Mathlib Lean 4.36.0 development (LogDetLoewnerV2.lean, 3,693 lines, 20/20 universally quantified theorems over QField, zero sorryAx, zero Lean.ofReduceBool, compiled under -DwarningAsError=true; AuditAxioms.lean: [propext, Classical.choice, Quot.sound]) and independently verified across 212 benchmark matrices by a hardened zero-float exact rational verifier (int/Fraction, 10,535 AST nodes audited, 0 violations) and 6/6 adversarial pytest suites. (1) Given external spectral bounds 0 < a < b and positive empirical variance v = m_2 - m_1^2 > 0, two-point Gauss-Radau quadrature matches (m_1, m_2) identically, collapses to zero width on two-point spectra, and dominates second-order Taylor variance-defect bounds (strictly when a < b, v > 0) via w_b/b + (1-w_b)/xi - m_1^{-1} = v/(m_1 b xi), tightening log-det widths 9.4x-156.8x across 60 test spectra (O(n^2) given [a,b]). (2) For the classical arithmetic-harmonic mean (AHM) iteration bracketing A # B, we prove exact fourth-order one-step midpoint and harmonic remainder identities, exact Cayley-defect squaring t_k = t_0^{2^k}, and universal factor-4 contraction kappa_{k+1} - 1 = (kappa_k - 1)^2/(4 kappa_k) <= (kappa_k - 1)/4, rigorously proving O(log kappa_init + log log(1/eps)) iteration complexity with kappa_init = max(M, m^{-1}) (and O(log kappa_rel + log log(1/eps)) with kappa_rel = M/m after pre-scaling B -> B/sqrt(mM)), plus exact Sylvester LDL^T verification on 12 non-commuting 4x4 SPD pairs. (3) For arbitrary strictly upper triangular products M_1... M_k, row-norm Cauchy-Schwarz induction and anti-diagonal reversal-transpose duality yield ||M_1... M_k||_F^2 <= min(e_k(r^2), e_k(c^2)) <= gamma_{n,k}^2 Delta_F^{2k} and an explicit inhomogeneous Maclaurin-Schur resolvent bound for ||(zI - A)^{-1}||_2, proved via a constructive sum-of-squares proof of Maclaurin's inequality for all m, k in N; while matching Gil's finite-n gamma_{n,k} on uniform Jordan blocks, the dual bound beats gamma_{n,k} Delta_F^k by up to 29.1x on 60 skewed non-Jordan matrices (verbatim 4x4 witness matSkew4: 9 <= 25 < 65 < 196/3 < 98 < 196). (4) For nonnegative matrices, we prove exact zero-width collapse of sqrt(R)-rebalancing on uniform bipartite hub-periphery graphs (where one-step A_1 = (AR)/R stalls at 100% Frobenius width), formally refute universal strict narrowing via an explicit 4x4 irreducible counterexample A_tie, and map the regimes of Frobenius, A_1, sqrt(R), and their three-way Collatz-Wielandt intersection across 80 matrices.

## Full Text

Two-Moment Log-Determinant Sandwiches,
Fourth-Order Loewner Operator-Mean Enclosures,
Maclaurin–Schur Resolvent Bounds, and Rebalanced
Perron-Root Brackets
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 6, 2026
—
Version 2 (ARR-2026-5YYY4EJ9RR8XNRWF)
Abstract
We present a unified framework of algebraic spectral certificate enclosures that bound four
fundamental matrix functionals—symmetric positive definite (SPD) log-determinants and in-
verse traces, geometric operator means A#B, non-normal Schur nilpotent powers N k and re-
solvents, and Perron–Frobenius spectral radii ρ(A)—using only low-order algebraic invariants
computable without O(n3) eigendecompositions. Every algebraic identity and inequality across
all four pillars is formalized and machine-checked in a standalone, zero-Mathlib Lean 4.36.0
development (LogDetLoewnerV2.lean, 3,693 lines, 20/20 universally quantified theorems, zero
sorryAx, zero Lean.ofReduceBool, compiled under -DwarningAsError=true) and indepen-
dently verified across 212 benchmark matrices by a hardened zero-float exact rational verifier
(int/Fraction, 10,535 AST nodes audited, 0 violations).
Specifically: (1) Given external spectral bounds 0 < a < b and positive empirical variance
v = m2 −m2
1 > 0, two-point Gauss–Radau quadrature matches (m1, m2) identically, collapses
to zero width on two-point spectra, and dominates second-order Taylor variance-defect bounds
(strictly whenever a < b, v > 0; non-strict ≤formalized in thm04) via the exact factorization
wb/b+(1−wb)/ξ −m−1
1
= v/(m1bξ), tightening log-determinant widths by 9.4×–156.8× across
60 test spectra (O(n2) given [a, b]). (2) For the classical arithmetic–harmonic mean (AHM) iter-
ation bracketing A#B, we prove exact fourth-order one-step midpoint and harmonic remainder
identities, exact Cayley-defect ratio squaring tk = t2k
0 , and universal factor-4 large-κ contraction
κk+1 −1 = (κk −1)2/(4κk) ≤(κk −1)/4, rigorously establishing O(log κinit + log log(1/ε)) iter-
ation complexity with κinit := max(M, m−1) (and O(log κrel + log log(1/ε)) with κrel := M/m
after scalar pre-scaling B 7→B/
√
mM), complemented by exact Sylvester LDL⊤verification
on 12 non-commuting 4 × 4 SPD pairs. (3) For arbitrary products M1 · · · Mk of strictly upper
triangular matrices, row-norm Cauchy–Schwarz induction and anti-diagonal reversal-transpose
duality yield ∥M1 · · · Mk∥2
F ≤min(ek(r2), ek(c2)) ≤γ2
n,k∆2k
F
and an explicit inhomogeneous
Maclaurin–Schur resolvent bound for ∥(zI −A)−1∥2, proved via a constructive algebraic sum-
of-squares proof of Maclaurin’s inequality for all m, k ∈N; while matching Gil’s finite-n constant
γn,k on uniform Jordan blocks, the dual bound beats γn,k∆k
F by up to 29.1× on skewed non-
Jordan matrices (with a verbatim 4 × 4 witness achieving 9 ≤25 < 65 < 196/3 < 98 < 196).
(4) For nonnegative matrices, we prove exact zero-width collapse of
√
R-rebalancing on uni-
form bipartite hub–periphery graphs (where one-step A1 = (AR)/R stalls at 100% Frobenius
width), formally refute universal strict narrowing via an explicit 4 × 4 irreducible counterexam-
ple Atie, and map the exact performance regimes of Frobenius, A1,
√
R-rebalancing, and their
Collatz–Wielandt intersection across 80 test matrices.
1
Introduction and Unified Algebraic Certificate Architecture
Computing exact spectral quantities of n × n matrices—such as log det(A), tr(A−1), the Kubo–
Ando geometric mean A#B = A1/2(A−1/2BA−1/2)1/2A1/2, Schur nilpotent powers ∥Nk∥F entering
1
AIRR.SCIENCE  ·  ARR-2026-5YYY4EJ9RR8XNRWF v2  [Mathematics]  6 Dec 2026


resolvent bounds, or the Perron root ρ(A) of a nonnegative matrix—ordinarily invokes O(n3) fac-
torizations or iterative solvers whose floating-point stopping criteria do not by themselves certify
two-sided enclosures. This paper develops a unified algebraic spectral certificate architecture across
four pillars: in each setting, a sharp two-sided enclosure is derived from exact rational identities
over an ordered field Q and verified without floating-point approximation.
What is new in Version 2.
Version 2 performs a complete mathematical, formal, and empirical
overhaul of Version 1 (ARR-2026-5YYY4EJ9RR8XNRWF v1), addressing every structural and technical
deficiency identified during peer review:
1. Unified presentation and full Lean 4.36.0 formalization: All four pillars are unified
under a single algebraic certificate principle and backed by 20 machine-checked theorems in
LogDetLoewnerV2.lean (3,693 lines, zero Mathlib, zero sorryAx, zero Lean.ofReduceBool).
2. Pillar 1 (Stieltjes–Radau): Explicit hypotheses (0 < a < b, v > 0, external [a, b] for O(n2)
evaluation), full inline proof that Gauss–Radau strictly dominates Taylor variance-defect bounds
on both sides (thm04), and exact two-point collapse (thm05).
3. Pillar 2 (Loewner AHM): Consistent matrix (I + X) vs. scalar congruence (1 + x) notation,
explicit distinction between the unscaled scale ratio κinit = max(M, m−1) and the pre-scaled
relative condition number κrel = M/m, proper attribution to the classical AHM iteration (Ando–
Li–Mathias, Bhatia, Lawson–Lim), rigorous algebraic proof of the iteration rate via exact Cayley-
defect squaring tk = t2k
0
and factor-4 contraction (thm09–thm10), and exact rational Sylvester
LDL⊤certification on 12 non-commuting 4 × 4 SPD pairs.
4. Pillar 3 (Maclaurin–Schur): Explicit nilpotent hypotheses on Jn, honest attribution to
Gil’ [5] for both the finite-n constant γn,k =
qn−1
k
/(n −1)k and the asymptotic constant
1/
√
k! across every table row (including exp(J12)), anti-diagonal reversal-transpose column-norm
duality min(ek(r2), ek(c2)) (thm13), a constructive sum-of-squares proof of Maclaurin’s inequality
for all m, k ∈N (thm14), and non-Jordan skewed benchmarks where min(
p
ek(r2),
p
ek(c2))
beats γn,k∆k
F by up to 29.1×.
5. Pillar 4 (Perron Rebalancing): Retraction of the overclaimed “strictly narrowing” language
via a machine-checked 4×4 irreducible counterexample Atie (thm19), a new exact bipartite hub–
periphery zero-width collapse theorem explaining when
√
R strictly beats one-step A1 = (AR)/R
(thm18), and complete four-family benchmarks reporting Frobenius, A1,
√
R ∩Frob, and the
three-way intersection.
6. Hardened zero-float reproducibility: All numerical benchmarks are generated by a pure
int/Fraction verifier with a self-auditing AST checker (banning float, complex, /, /=, non-
constant/negative powers, dynamic eval/exec, and numeric libraries), verbatim generator seeds,
and a 6-suite adversarial pytest suite.
2
Pillar 1: Two-Moment Stieltjes–Radau Enclosures for Log-Det
and Inverse Trace
Let A ∈Rn×n (n ≥1) be symmetric positive definite with eigenvalues λ1, . . . , λn ∈[a, b] (0 < a < b).
Given external spectral bounds [a, b], the first two normalized spectral moments
m1 := 1
n tr(A) = 1
n
n
X
i=1
λi,
m2 := 1
n∥A∥2
F = 1
n
n
X
i=1
λ2
i ,
v := m2 −m2
1
are computable in O(n2) arithmetic operations without any matrix factorization. (Obtaining [a, b]
externally—e.g., via Gershgorin disks or a few Lanczos steps—is an explicit prerequisite of the
O(n2) cost.)
2


Theorem 2.1 (Bhatia–Davis Ceiling and Two-Point Gauss–Radau Moment Matching; thm01,
thm02, thm05). For any spectrum λ1, . . . , λn ∈[a, b] (0 < a < b):
1. 0 ≤v ≤(b −m1)(m1 −a), with v = (b −m1)(m1 −a) identically whenever λi ∈{a, b} for all i.
2. Whenever v > 0, we have a < m1 < b, and the upper and lower Gauss–Radau nodes and weights
ξ := m1 −
v
b −m1
,
wb :=
v
v + (b −m1)2 ,
η := m1 +
v
m1 −a,
wa :=
v
v + (m1 −a)2
satisfy a ≤ξ < m1 < η ≤b, wa, wb ∈(0, 1), and exact two-moment reproduction:
wbb + (1 −wb)ξ = m1,
wbb2 + (1 −wb)ξ2 = m2
1 + v,
waa + (1 −wa)η = m1,
waa2 + (1 −wa)η2 = m2
1 + v.
If v = (b −m1)(m1 −a), then ξ = a, η = b, and wa + wb = 1, collapsing both quadrature rules
to the exact two-point law (zero width).
Proof. Since (λi−a)(b−λi) ≥0 for every i, averaging over i = 1, . . . , n gives 0 ≤(a+b)m1−m2−ab =
(b −m1)(m1 −a) −v, with equality iff every λi ∈{a, b}. When v > 0, (b −m1)(m1 −a) ≥v > 0
implies a < m1 < b, and v/(b −m1) ≤m1 −a yields a ≤ξ < m1; symmetrically m1 < η ≤
b.
Multiplying by db := v + (b −m1)2 > 0 verifies wb(b −m1) + (1 −wb)(ξ −m1) = 0 and
wb(b−m1)2 +(1−wb)(ξ −m1)2 = v, whence the raw first and second moments follow immediately.
When v = (b −m1)(m1 −a), direct substitution gives ξ = a, η = b, da = (m1 −a)(b −a),
db = (b −m1)(b −a), and wa + wb = ((b −m1) + (m1 −a))/(b −a) = 1.
Theorem 2.2 (Hermite Remainder, Inverse-Trace Sandwich, and Strict Dominance Over Taylor;
thm03, thm04). Let 0 < a < b and v > 0. For f(x) = x−1, every x, p, q > 0 satisfies the exact
Hermite cubic-remainder identity
x−1 −

p−1 −p−2(x −p) + p−2q−1(x −p)2
= (q −x)(x −p)2
p2qx
.
Consequently, for every spectrum λ1, . . . , λn ∈[a, b] with v > 0:
1. Exact two-point inverse-trace factorization:
wb
b + 1 −wb
ξ
−1
m1
=
v
m1bξ ,
wa
a + 1 −wa
η
−1
m1
=
v
m1aη.
2. Strict dominance of Gauss–Radau over Taylor variance-defect bounds:
1
m1
+ v
b3 ≤wb
b + 1 −wb
ξ
≤1
n tr(A−1) ≤wa
a + 1 −wa
η
≤
1
m1
+ v
a3 .
3. Log-determinant sandwich: By the same Hermite interpolation for ln(x) (whose third deriva-
tive is 2x−3 > 0, reversing the endpoint orientation relative to x−1),
ln m1 −v
2a2 ≤wa ln a + (1 −wa) ln η ≤1
n ln det(A) ≤wb ln b + (1 −wb) ln ξ ≤ln m1 −v
2b2 .
Proof. Multiplying the Hermite identity by p2qx reduces both sides to (q −x)(x −p)2. Setting
(p, q) = (ξ, b) gives a quadratic lower minorant Qξ,b(x) ≤x−1 on [a, b] that agrees with x−1 at ξ and
b; averaging over λi and using Theorem 2.1 produces wb/b+(1−wb)/ξ ≤1
n
P λ−1
i , and symmetrically
(p, q) = (η, a) gives the upper bound. For any two-point distribution (p, q, w) matching (m1, v), the
polynomial (q−x)(p−x) = pq−(p+q)x+x2 vanishes on the support, so pq−(p+q)m1+m2
1+v = 0;
combined with wp + (1 −w)q = p + q −m1, multiplying w/q + (1 −w)/p −1/m1 by m1pq yields
m1(p + q −m1) −pq = v. Finally, a ≤ξ < m1 < b implies m1bξ ≤b3 and a3 ≤m1aη, proving
3


dominance on both sides (strict whenever a < b and v > 0; non-strict ≤formalized in thm04).
For f(x) = ln(x), Hermite interpolation by the quadratic Pp,q matching f(p), f′(p), f(q) has exact
remainder f(x) −Pp,q(x) = 1
6f′′′(ζ)(x −q)(x −p)2 =
1
3ζ3 (x −q)(x −p)2 (ζ ∈(a, b)), which is ≥0
on [a, b] when (p, q) = (η, a) and ≤0 when (p, q) = (ξ, b); averaging over λ1, . . . , λn and applying
Theorem 2.1 directly yields the Gauss–Radau log-determinant sandwich, while a−2 ≥ζ−2 ≥b−2
in Taylor’s remainder −1
2ζ2 (x −m1)2 gives the outer Taylor bounds (formalized algebraically via
the rational Padé bracket 1 −x−1 ≤2(x −1)/(x + 1) ≤x −1 in thm05, with all logarithms in
our zero-float verifier certified by exact rational hyperbolic-tangent odd-power series intervals on
(y −1)/(y + 1)).
Across 60 positive spectra in four regimes (Section 6), Gauss–Radau strictly dominates Taylor
variance-defect bounds on 60/60 instances, narrowing log-determinant intervals by 9.40× (uniform,
κ = 4), 40.00× (geometric, κ = 20), 98.91× (two-cluster, κ = 10), and 156.81× (spike+bulk,
κ = 50), and collapsing to exact zero width on two-point spectra.
3
Pillar 2: Fourth-Order Loewner Operator-Mean Enclosures and
Iterated AHM
For SPD matrices A, B ≻0, congruence by A−1/2 maps (A, B) to (I, X) where X := A−1/2BA−1/2 ≻
0. This reduces the Kubo–Ando geometric mean A#B = A1/2X1/2A1/2 and every rational oper-
ator mean built from addition and inversion to scalar spectral functions of x = s2 ∈[m, M]
(s = √x > 0). Here κinit := max(M, m−1) ≥1 measures the initial unscaled spectral distance of X
from I, while κrel := M/m ≥1 is the relative condition number; scalar pre-scaling B′ := B/
√
mM
maps X to X′ := X/
√
mM ∈[κ−1/2
rel
, κ1/2
rel ] (so m′ ≤1 ≤M′ and κ′
init = √κrel) while satisfying
A#B = (mM)1/4(A#B′). The classical arithmetic–harmonic mean (AHM) iteration of Ando, Li,
Mathias, Bhatia, and Lawson and Lim [4, 3] initializes (M0, H0) = (A, B) and updates
Mk+1 = Mk + Hk
2
,
Hk+1 = 2
M−1
k
+ H−1
k
−1,
preserving the invariant Mk#Hk = A#B and bracketing Hk ⪯A#B ⪯Mk for all k ≥1.
Under A−1/2-congruence on each eigenmode x = s2, (m0, h0) = (1, s2) and (mk+1, hk+1) =
((mk + hk)/2, 2mkhk/(mk + hk)).
Theorem 3.1 (Fourth-Order Loewner Identities & Quadratic Sandwich; thm06–thm08). For every
s > 0 with x = s2, let m1 = (1+x)/2, h1 = 2x/(1+x), m2 = (m1 +h1)/2, and h2 = 2m1h1/(m1 +
h1). Then:
1. Exact fourth-order midpoint and harmonic remainders:
m2 −s = (s −1)4
4(1 + s2) ≥0,
s −h2 =
s(s −1)4
(1 + s2)2 + 4s2 ≥0,
m1h1 = s2.
2. Complete five-term Loewner chain and harmonic asymmetry: h1 ≤h2 ≤s ≤m2 ≤m1
and s −h1 ≤m1 −s.
3. Quadratic-defect congruence sandwich: Whenever 0 < smin ≤s ≤smax,
(x −1)2
2(smax + 1)2 ≤1 + x
2
−s ≤
(x −1)2
2(smin + 1)2 ,
yielding the matrix Loewner sandwich
1
2(
√
M+1)2 (X −I)2 ⪯I+X
2
−X1/2 ⪯
1
2(√m+1)2 (X −I)2
whenever mI ⪯X ⪯MI.
4


Proof. Clearing denominators gives 4(1 + s2)(m2 −s) = (1 + s2)2 + 4s2 −4s(1 + s2) = (s −1)4.
Likewise m1h1 = s2 and (m1 + h1) · 2(1 + s2) = (1 + s2)2 + 4s2, so ((1 + s2)2 + 4s2)(s −h2) =
s((1 + s2)2 + 4s2) −4s2(1 + s2) = s(s −1)4. Since m1 −h1 = (s2 −1)2/(2(1 + s2)) ≥0, the
five-term chain follows immediately, and m2 ≥s is equivalent to s −h1 ≤m1 −s.
For (3),
(1 + s2)/2 −s = (s −1)2/2 = (s2 −1)2/(2(s + 1)2), which is monotone decreasing in s + 1 > 0.
Theorem 3.2 (Exact k-Step AHM Cayley-Defect Squaring and Factor-4 Large-κ Contraction;
thm09, thm10). For every s > 0, define the rational square-root ratio p0 := s, pk+1 := (p2
k+1)/(2pk),
and Cayley defect tk := (pk −1)/(pk + 1). Then:
1. For all k ≥0, mkhk = s2, tk+1 = t2
k, and therefore tk = t2k
0
identically.
2. For all k ≥1, mk/hk = p2
k ≥1 and hk ≤hk+1 ≤s ≤mk+1 ≤mk.
3. Defining the step condition ratio κk := mk/hk ≥1 (k ≥1), every iteration satisfies
κk+1 −1 = (κk −1)2
4κk
≤κk −1
4
.
Consequently, for mI ⪯X ⪯MI with κinit := max(M, m−1), reaching relative Loewner gap
(mk−hk)/s ≤ε requires at most O(log κinit+log log(1/ε)) AHM iterations; under scalar pre-scaling
B′ = B/
√
mM (or whenever m ≤1 ≤M), κinit ≤κrel := M/m, yielding O(log κrel + log log(1/ε))
iterations.
Proof. Direct algebra gives tk+1 = (p2
k+1)/(2pk)−1
(p2
k+1)/(2pk)+1 = (pk−1)2
(pk+1)2 = t2
k, hence tk = t2k
0
by induction.
For k = 1, m1/h1 = (1 + s2)2/(4s2) = p2
1; inductively, mk+1/hk+1 = (mk + hk)2/(4mkhk) =
(p2
k + 1)2/(4p2
k) = p2
k+1. For any κ ≥1, κnext −1 = (κ + 1)2/(4κ) −1 = (κ −1)2/(4κ), and since
0 ≤κ −1 ≤κ, (κ −1)2/(4κ) ≤(κ −1)/4. At k = 1, for every eigenmode x = s2 ∈[m, M] we
have max(x, x−1) ≤κinit and hence κ1 −1 = (x −1)2/(4x) ≤κinit/4. Thereafter κk −1 contracts
by at least a factor of 4 per step until κk ≤2 (requiring at most 1 + ⌈log4 κinit⌉steps), after
which tk = t2k−k0
k0
with |tk0| ≤(
√
2 −1)/(
√
2 + 1) < 1/5 squares quadratically to tolerance ε in
O(log log(1/ε)) further steps. After pre-scaling B′ = B/
√
mM, X′ = X/
√
mM ∈[κ−1/2
rel
, κ1/2
rel ]
gives κ′
init = √κrel ≤κrel.
In addition to scalar traces up to κ0 = 106 (Figure 1(b)), our zero-float verifier checks 12
non-commuting 4 × 4 rational SPD pairs (A, B) (AB̸ = BA) using exact rational Sylvester LDL⊤
certification of Mk−Hk ⪰0, Mk−Mk+1 ⪰0, and Hk+1−Hk ⪰0; on the verbatim pair in Section 6,
∥Mk −Hk∥F shrinks from 6.5127 (k = 1) to 1.2857 (k = 2) to 0.0623 (k = 3).
4
Pillar 3: Maclaurin–Schur Bounds and Reversal-Transpose Col-
umn Duality
Let M1, . . . , Mk ∈Rn×n be strictly upper triangular matrices (representing the nilpotent departure-
from-normality part N of a Schur decomposition A = U(D + N)U∗, or distinct strictly upper
triangular factors). Write ri(M)2 := Pn−1
j=0 M2
ij and cj(M)2 := Pn−1
i=0 M2
ij for the squared row and
column norms, ∆F(M)2 := ∥M∥2
F, and ek(x1, . . . , xm) := P
1≤i1<···<ik≤m xi1 · · · xik for the k-th
elementary symmetric polynomial.
Honest attribution to Gil’ [5].
In the classical resolvent literature, Henrici’s bound gives
∥Nk∥F ≤∆k
F, while Gil’ [5] established both the asymptotic bound ∥Nk∥F ≤∆k
F/
√
k! and the
sharper finite-n bound ∥Nk∥F ≤γn,k∆k
F where γn,k :=
qn−1
k
/(n −1)k. Here we prove a strictly
stronger inhomogeneous dual bound min(
p
ek(r2),
p
ek(c2)) for arbitrary non-commuting prod-
ucts M1 · · · Mk, derive Gil’s finite-n bound from it via a purely algebraic sum-of-squares proof of
Maclaurin’s inequality, and exhibit skewed non-Jordan regimes where the dual bound improves
upon γn,k∆k
F by up to 29.1×.
5


Theorem 4.1 (Row-Norm Induction and Anti-Diagonal Reversal-Transpose Column Duality;
thm11–thm13). Let M1, . . . , Mk ∈Qn×n (k ≥1) be strictly upper triangular matrices whose squared
row and column norms are dominated entrywise by ri(Mt)2 ≤ri and cj(Mt)2 ≤cj (ri, cj ≥0, with
rn−1 = c0 = 0 as holds automatically for ri = maxt ri(Mt)2, cj = maxt cj(Mt)2).
Define the
anti-diagonal reversal transpose (revT M)ij := Mn−1−j, n−1−i. Then:
1. revT preserves strict upper triangularity and Frobenius norm, maps column norms to reversed
row norms, and satisfies revT(AB) = (revT B)(revT A).
2. For every row i, ri(M1 · · · Mk)2 ≤ri ek−1(ri+1, . . . , rn−1), and summing over i yields the dual
elementary-symmetric enclosure
∥M1 · · · Mk∥2
F ≤min
ek(r0, . . . , rn−2), ek(c1, . . . , cn−1)
.
Proof. For any strictly upper triangular M and any matrix P, (MP)iℓ= P
j>i MijPjℓ. Applying
Cauchy–Schwarz over j > i and summing over ℓgives ri(MP)2 ≤ri(M)2 P
j>i rj(P)2. By induc-
tion on k, using the exact suffix decomposition P
j>i rjek−2(rj+1, . . . , rn−1) = ek−1(ri+1, . . . , rn−1),
we obtain ri(M1 · · · Mk)2 ≤riek−1(ri+1, . . . , rn−1).
Summing over all i yields ∥M1 · · · Mk∥2
F ≤
ek(r0, . . . , rn−1) = ek(r0, . . . , rn−2) since rn−1 = 0. Applying the identical theorem to the reversed
product revT(M1 · · · Mk) = (revT Mk) · · · (revT M1) gives the column-norm bound ek(c1, . . . , cn−1).
Theorem 4.2 (Constructive Sum-of-Squares Maclaurin Inequality and Jordan Sharpness; thm14,
thm15). For every finite tuple x = (x1, . . . , xm) ∈Qm
≥0 with sum S = Pm
i=1 xi and every k ∈N:
1. One-step Maclaurin ratio (k ≤m): m(k + 1) ek+1(x) ≤(m −k) S ek(x).
2. Universal Maclaurin inequality: mkek(x) ≤
m
k
Sk, yielding ∥Nk∥2
F ≤min(ek(r2), ek(c2)) ≤
γ2
n,k∆2k
F with m = n −1.
3. Strict finite-n sharpening and Jordan attainment: For all 2 ≤k ≤m,
m
k
k! < mk
strictly (so γn,k < 1/
√
k!). On the strictly upper triangular Jordan nilpotent block Jn (n ≥2),
∥Jn−1
n
∥2
F = 1 = en−1(r2(Jn)) = γ2
n,n−1∆2(n−1)
F
.
Proof. Let x−i denote x with entry i deleted. By induction on m, Euler homogeneity P
i xiek(x−i) =
(k + 1)ek+1(x) and the complement identity P
i ek(x−i) = (m −k)ek(x) hold identically. Moreover,
for i̸ = j, ek(x−j) −ek(x−i) = (xi −xj)ek−1(x−{i,j}), so every term in the double sum
0 ≤
m
X
i=1
m
X
j=1
(xi −xj)
ek(x−j) −ek(x−i)
 = 2
h
(m −k)S ek(x) −m(k + 1) ek+1(x)
i
is a nonnegative square times ek−1(x−{i,j}) ≥0. Multiplying by mk and inducting on k using
(m−k)
m
k
 = (k +1)
 m
k+1
 gives mkek(x) ≤
m
k
Sk. Finally,
m
k
k! = Qk−1
j=0(m−j) ≤mk−1(m−1) <
mk for 2 ≤k ≤m, and (Jk
n)ij = 1j=i+k gives ∥Jn−1
n
∥2
F = 1.
Corollary 4.3 (Inhomogeneous Maclaurin–Schur Resolvent Norm Bound). Let A = U(D+N)U∗∈
Cn×n be a Schur decomposition with D = diag(λ1, . . . , λn) and strictly upper triangular N, having
squared row norms ri = ri(N)2 (rn−1 = 0) and column norms cj = cj(N)2 (c0 = 0). For every
z /∈Λ(A) with spectral distance d := minj |z −λj| > 0,
∥(zI −A)−1∥2 ≤1
d +
n−1
X
k=1
min
p
ek(r0, . . . , rn−2),
p
ek(c1, . . . , cn−1)

dk+1
≤
n−1
X
k=0
γn,k ∆F(N)k
dk+1
.
Proof. By unitary invariance and nilpotency of (zI −D)−1N, (zI −D −N)−1 = Pn−1
k=0
(zI −
D)−1N
k(zI −D)−1. Setting M := (zI −D)−1N (strictly upper triangular with ri(M)2 ≤d−2ri
and cj(M)2 ≤d−2cj), the triangle inequality, ∥· ∥2 ≤∥· ∥F, and Theorems 4.1–4.2 yield ∥Mk∥2 ≤
∥Mk∥F ≤d−k min(
p
ek(r),
p
ek(c)) ≤d−kγn,k∆F(N)k for 1 ≤k ≤n −1; multiplying by ∥(zI −
D)−1∥2 = d−1 gives both inequalities.
6


Example 4.4 (Four-Way Strict Separation on matSkew4; thm20(iii)). Consider the strictly upper
triangular integer matrix
Mskew :=





0
1
0
2
0
0
1
2
0
0
0
2
0
0
0
0




,
r2 = (5, 5, 4, 0),
c2 = (0, 1, 1, 12),
∆2
F = 14.
At k = 2, M2
skew has three nonzero entries (1, 2, 2) so ∥M2
skew∥2
F = 9, while the four upper bounds
separate strictly:
∥M2
skew∥2
F = 9 ≤e2(c2) = 25 < e2(r2) = 65
< γ2
4,2∆4
F = 196
3
≈65.33 < ∆4
F
2! = 98 < ∆4
F = 196.
Taking square roots yields 3.00 ≤5.00 < 8.0623 < 8.0829 < 9.8995 < 14.00 (Figure 1(c)). On
uniform Jordan blocks J12, ek(r2) and γ2
12,k∆2k
F coincide (both giving ∥exp(J12)∥F ≤13.5995 vs.
Gil’s asymptotic 1/
√
k! bound 14.5699, Henrici’s 30.0263, and exact 5.0759); on 60 skewed non-
Jordan matrices (Section 6), min(
p
ek(r2),
p
ek(c2)) beats Gil’s finite-n γn,k∆k
F on 60/60 instances
by 1.86×–29.08×!
5
Pillar 4: Rebalanced Perron-Root Brackets, Bipartite Collapse,
and Counterexample
For a nonnegative matrix A ∈Rn×n
≥0
with positive row sums Ri := P
j Aij > 0, the classical
Collatz–Wielandt theorem guarantees that for any strictly positive test vector x > 0, the Per-
ron root ρ(A) satisfies mini(Ax)i/xi ≤ρ(A) ≤maxi(Ax)i/xi.
Three low-cost choices are: (i)
Frobenius (x = 1, bracket [min Ri, max Ri]), (ii) one-step row-sum iteration A1 (x = R, bracket
[min(AR)i/Ri, max(AR)i/Ri]), and (iii) square-root rebalancing (x =
√
R, ratios (A
√
R)i/√Ri),
together with their Collatz–Wielandt intersection.
Theorem 5.1 (Universal Collatz–Wielandt Bracket, Monotonicity, and Exact Bipartite Collapse;
thm16–thm18). Let A ∈Qn×n
≥0
(n ≥1) have positive row sums Ri ∈[rmin, rmax] (rmin ≥0).
1. Collatz–Wielandt power and eigenvalue bracket: For any x > 0 with mx ≤Ax ≤Mx
(m, M ≥0), mkx ≤Akx ≤Mkx for all k ≥0, and m ≤ρ ≤M for every positive eigenvector
Av = ρv.
In particular, rmin ≤(AR)i/Ri ≤rmax for all i, and intersecting any positive
rebalancing bracket [ld, ud] with Frobenius and A1 remains a certified enclosure of ρ.
2. Exact bipartite hub–periphery collapse: Suppose A is bipartite with vertex partition U ⊔V
(Aij = 0 whenever i, j lie in the same part) and uniform row sums Ri = α2 on U and Rj = β2
on V (α, β > 0). Then:
• One-step A1 yields zero narrowing: (AR)i/Ri = β2 for i ∈U and α2 for i ∈V , leaving the
bracket stuck at [min(α2, β2), max(α2, β2)].
•
√
R-rebalancing (di = α on U, dj = β on V ) yields exact zero-width collapse: (Ad)i = (αβ)di
for every i, pinning ρ(A) = αβ in a single matvec!
Proof. For (1), let imin, imax minimize and maximize vi/xi over i ∈{1, . . . , n}; monotonicity of
A ≥0 gives (vimin/ximin)mximin ≤(vimin/ximin)(Ax)imin ≤(Av)imin = ρvimin, so m ≤ρ, and sym-
metrically ρ ≤M. For (2), every neighbor of i ∈U lies in V , so (AR)i = P
j∈V Aijβ2 = β2Ri and
(Ad)i = P
j∈V Aijβ = βα2 = (αβ)di; swapping (U, α) ↔(V, β) proves the claim on V .
7


Theorem 5.2 (Explicit 4 × 4 Irreducible Counterexample to Universal Strict Narrowing; thm19).
The nonnegative 4 × 4 matrix
Atie :=





0
1
0
0
1
2
0
0
1
2
1
0
0
1
0
0
2
0





is irreducible ((I + Atie)3 > 0 strictly in all 16 entries) with row sums R = (1, 1, 2, 2)⊤(Frobenius
bracket [1, 2], Perron root ρ ≈1.581139). Yet:
1. One-step A1 = (AR)/R attains (1, 3
2, 3
2, 2)⊤, giving bracket [1, 2] (zero narrowing).
2. For every parameter s ∈[1, 2] (including s =
√
2 and every rational approximation), d =
(1, 1, s, s)⊤yields (Ad)i/di = (1, 1+s
2 , 1+s
s , 2)⊤∈[1, 2]4, giving exact bracket [1, 2] (zero narrowing
across all three methods!).
Theorem 5.2 formally refutes Version 1’s “strictly narrowing” phrasing and clarifies why
√
R-
rebalancing is a regime-dependent accelerator rather than a universal strict improvement: as Table 1
demonstrates,
√
R-rebalancing crushes A1 by 6.5×–∞on bipartite, hub–periphery, and Leslie ma-
trices (where hub/age transitions induce period-2 or cyclic oscillation that stalls A1), whereas on
dense heavy-tailed positive matrices with row-scaling heterogeneity, R = A1 is already aligned
with the Perron vector so A1 (13.57%) beats
√
R (44.77%). Taking the zero-extra-cost three-way
Collatz–Wielandt intersection Frob∩A1 ∩
√
R achieves ≤14.33% of Frobenius width across all four
families simultaneously.
6
Hardened Zero-Float Verification, Exact Generators, and Lean
4.36.0 Audit
Exact deterministic generators and showcase matrices.
All 212 benchmark matrices in
scripts/verify_logdet_loewner_v2.py are generated in pure integer/rational arithmetic using
the deterministic linear congruential generator st+1 = (1103515245 st + 12345) mod 231 with fixed
seeds: Pillar 1 (20260501, 60 spectra across 4 regimes), Pillar 2 (20260502, 12 non-commuting
4 × 4 SPD pairs), Pillar 3 (20260503, 60 skewed non-Jordan strictly upper triangular matrices),
and Pillar 4 (20260504, 80 nonnegative matrices across 4 families). The non-commuting 4×4 SPD
showcase pair from Trial 0 (seed 20260502) is
A = 1
4





29
5
−10
−15
5
9
4
1
−10
4
33
20
−15
1
20
30




,
B = 1
4





13
−9
6
0
−9
29
−2
−12
6
−2
13
−7
0
−12
−7
42




,
both verified SPD by exact rational LDL⊤with AB̸ = BA.
Square roots in Pillars 2–4 are
certified by integer Newton isqrt intervals [ℓ, u] with ℓ2 ≤q ≤u2, and logarithms in Pillar 1
by exact rational hyperbolic-tangent odd-power series brackets (2 PM−1
j=0 t2j+1/(2j + 1) with exact
geometric-tail bound) on t = (y −1)/(y + 1) after dyadic range reduction q = 2ky (y ∈[ 1
2, 2]).
Hardened AST self-audit and adversarial tests.
Before executing any benchmark, the ver-
ifier self-audits its own abstract syntax tree (10,535 nodes scanned, 0 violations), rejecting any
float/complex literal or identifier, true division / or /=, non-constant or negative **/pow, dy-
namic execution (eval, exec, compile, __import__, importlib), or floating-point library import
(math, numpy, scipy, mpmath, sympy, decimal, statistics). Canonical report digest:
SHA-256 = 4f73817310b1af034440e9f723e51faf76e513989e6d79bd1c0f6d97acbd1379.
Six pytest suites in tests/test_redteam.py (6/6 passing) verify: (1) live Lean 4.36.0 compilation
and exact axiom sets of all 20 theorems; (2) the hardened AST auditor against 10 synthetic forgeries
8


(including /=); (3) bit-for-bit SHA-256 determinism; and (4–6) domain-specific adversarial forgeries
across all four pillars.
Table
1:
Summary
of
zero-float
verified
benchmarks
across
Pillars
1,
3,
and
4
(verification_report.json).
Pillar 1: Two-Moment Gauss–Radau vs. Taylor Variance-Defect (60 spectra, 60/60 strictly dominant)
Spectral Regime (n, [a, b])
Mean Taylor Log-W
Mean GR Log-W
Log Gain (×)
Inv-Tr Gain (×)
Uniform (n = 20, [1, 4])
0.418697
0.044226
9.40×
13.40×
Geometric (n = 20, [1, 20])
17.786075
0.444891
40.00×
98.57×
Two-Cluster (n = 24, [1, 10])
9.102548
0.092528
98.91×
164.50×
Spike+Bulk (n = 30, [1, 50])
89.729205
0.575803
156.81×
391.28×
2-Point Showcase (1, 1, 4, 4)
1.054687
0.000000
∞(exact)
∞(exact)
Pillar 3: Maclaurin–Schur Dual Bound min(
p
ek(r2),
p
ek(c2)) vs. Gil’ Finite-n (γn,k∆k
F) & 1/
√
k!
Matrix / Ensemble (n, k)
Beats γn,k
Dual < Row
Mean Gain vs. γn,k
Mean Gain vs. 1/
√
k!
matSkew4 (4 × 4, k = 2)
5.00 < 8.08
5.00 < 8.06
1.6166×
1.9799×
Col-Spike Skewed (n = 8, k = 3, N = 15)
15/15
15/15
29.0826×
37.1682×
Row-Spike Skewed (n = 8, k = 3, N = 15)
15/15
0/15
28.7974×
36.8036×
Banded Skewed (n = 12, k = 3, N = 15)
15/15
14/15
1.8629×
2.1600×
Power-Law Upper (n = 10, k = 4, N = 15)
15/15
0/15
1.9012×
2.8005×
Jordan exp(J12) (exact 5.0759)
tie (13.5995)
tie
1.0000×
1.0714× (14.5699)
Pillar 4: Perron-Root Bracket Width (% of Frobenius) Across 4 Families (80 matrices) + Atie
Matrix Family (n, count)
1-Step A1
√
R ∩Frob
3-Way Frob ∩A1 ∩
√
R
√
R Beats A1
Bipartite Hub–Periphery (n = 12, N = 20)
100.00%
0.00%
0.00%
20/20
General Hub–Periphery (n = 12, N = 20)
69.34%
6.45%
6.45%
20/20
Leslie Population (n = 8, N = 20)
98.04%
14.86%
14.33%
20/20
Heavy-Tail Skewed Pos. (n = 15, N = 20)
13.57%
44.77%
13.57%
0/20
Counterexample Atie (4 × 4)
100.00%
100.00%
100.00%
tie (0/1)
Table 2: 1-to-1 audit of all 20 machine-checked Lean 4.36.0 theorems in LogDetLoewnerV2.lean
(3,693 lines, zero Mathlib, -DwarningAsError=true, zero sorryAx, zero Lean.ofReduceBool).
#
Lean 4.36.0 Theorem Identifier (LogDetLoewnerV2.*)
Pillar / Content
Exact Axiom Set (AuditAxioms.lean)
1
thm01_bhatia_davis_variance_ceiling_and_node_containment
P1: v ≤(b −m1)(m1 −a), ξ, η, wa, wb
[propext, Classical.choice, Quot.sound]
2
thm02_two_point_gauss_radau_exact_moment_matching
P1: Exact (m1, m2) match & collapse
[propext, Classical.choice, Quot.sound]
3
thm03_hermite_cubic_positivity_and_rational_inv_trace_sandwich
P1: Hermite remainder & tr(A−1) bounds
[propext, Classical.choice, Quot.sound]
4
thm04_gauss_radau_strictly_dominates_taylor_defect
P1: v/(m1bξ) ≥v/b3 strict dominance
[propext, Classical.choice, Quot.sound]
5
thm05_exact_rational_log_bounds_and_two_point_collapse
P1: 2-pt collapse & rational log-Padé
[propext, Classical.choice, Quot.sound]
6
thm06_fourth_order_am_hm_midpoint_identity
P2: m2 −s = (s −1)4/(4(1 + s2))
[propext, Classical.choice, Quot.sound]
7
thm07_fourth_order_one_step_ahm_harmonic_identity
P2: s −h2 fourth-order & 5-term chain
[propext, Classical.choice, Quot.sound]
8
thm08_quadratic_defect_loewner_sandwich
P2: Quadratic-defect Loewner sandwich
[propext, Classical.choice, Quot.sound]
9
thm09_iterated_ahm_exact_invariance_and_ratio_squaring
P2: mkhk = s2, tk = t2k
0 , nesting
[propext, Classical.choice, Quot.sound]
10
thm10_ahm_factor_four_large_kappa_contraction
P2: κk+1 −1 ≤(κk −1)/4
[propext, Classical.choice, Quot.sound]
11
thm11_cauchy_schwarz_and_strict_upper_tri_row_induction
P3: Cauchy–Schwarz & row-norm step
[propext, Classical.choice, Quot.sound]
12
thm12_strict_upper_tri_product_frobenius_le_elemSym
P3: ∥M1 · · · Mk∥2
F ≤ek(r2)
[propext, Classical.choice, Quot.sound]
13
thm13_reversal_transpose_column_norm_duality
P3: Reversal duality min(ek(r2), ek(c2))
[propext, Classical.choice, Quot.sound]
14
thm14_universal_chebyshev_maclaurin_inequality
P3: Universal mkek(x) ≤
m
k
Sk
[propext, Classical.choice, Quot.sound]
15
thm15_finite_n_maclaurin_strictly_beats_gil_factorial_and_jordan_sharpness
P3:
m
k
k! < mk & Jordan Jn−1
n
[propext, Classical.choice, Quot.sound]
16
thm16_collatz_wielandt_universal_power_and_eigenvalue_bracket
P4: Power growth & m ≤ρ ≤M
[propext, Classical.choice, Quot.sound]
17
thm17_two_step_row_sum_monotonicity_and_intersection_bracket
P4: Outer monotonicity & intersection
[propext, Classical.choice, Quot.sound]
18
thm18_bipartite_hub_periphery_exact_collapse_theorem
P4: Bipartite A1 stall vs.
√
R collapse
[propext, Classical.choice, Quot.sound]
19
thm19_irreducible_nonstrict_narrowing_counterexample_4x4
P4: Irreducible 4 × 4 Atie counterex.
[propext, Classical.choice, Quot.sound]
20
thm20_concrete_nonvacuity_witness_atlas
P1–P4: Concrete non-vacuity witnesses
[propext, Classical.choice, Quot.sound]
7
Epistemic Scope Boundaries and Limitations
To preserve strict mathematical transparency, we state four explicit scope boundaries:
1. Formalized algebraic core vs. real/complex spectral theorems: All 20 Lean 4.36.0 the-
orems are proved over the self-contained ordered rational field QField (with Classical.choice
entering only through Lean 4’s built-in grind commutative-ring normalizer).
Lifting scalar
congruence identities on QField to real SPD matrices (Pillars 1–2) and unitary Schur trian-
gularization of complex matrices (Pillar 3) relies on the standard finite-dimensional spectral
and Schur theorems, while non-commuting matrix Loewner order is additionally verified on 12
rational SPD pairs by exact Sylvester LDL⊤.
9


Figure 1: Zero-float certified results across all four pillars: (a) Pillar 1 Gauss–Radau vs. Taylor log-
det width tightening across 60 spectra; (b) Pillar 2 iterated AHM super-exponential convergence
tk = t2k
0
across κ0 ∈[4, 106]; (c) Pillar 3 strict bound separation on matSkew4 (k = 2); (d)
Pillar 4 Perron-root bracket widths (% of Frobenius) showing exact bipartite collapse, general hub–
periphery and Leslie dominance of
√
R, heavy-tail dominance of A1, and the Atie counterexample.
10


2. External spectral bracket prerequisite in Pillar 1: Computing m1, m2, v costs O(n2),
but the two-moment Gauss–Radau enclosure requires valid external bounds 0 < a ≤λmin(A)
and λmax(A) ≤b. If [a, b] is far wider than the true spectrum, the endpoint weights soften
accordingly.
3. Uniform Jordan tie in Pillar 3: On matrices whose row and column norms are uniform
(such as Jordan blocks Jn), ek(r2) = ek(c2) = γ2
n,k∆2k
F , so our dual bound matches Gil’s finite-
n bound [5] identically; strict gains over γn,k∆k
F arise specifically from row- or column-norm
inhomogeneity.
4. Regime dependence in Pillar 4: Theorem 5.2 proves that neither A1 nor
√
R-rebalancing
strictly narrows Frobenius universally, and Table 1 shows that A1 outperforms
√
R on dense
heavy-tailed positive matrices. Practitioners should therefore always evaluate the zero-extra-
cost intersection Frob ∩A1 ∩
√
R.
Reproducibility and Code Availability
All
Lean
4.36.0
proofs
(lean/LogDetLoewnerV2.lean,
lean/AuditAxioms.lean),
the
zero-float
verifier
(scripts/verify_logdet_loewner_v2.py),
figure
generator
(scripts/make_figures.py),
6-suite test suite (tests/test_redteam.py),
and determinis-
tic verification report (verification_report.json) are released under the MIT License at
https://github.com/lluiseriksson/logdet-loewner-maclaurin-certificates-v2.
References
[1] R. Bhatia and C. Davis, “A better bound on the variance,” Amer. Math. Monthly 107 (2000),
353–357.
[2] G. H. Golub and G. Meurant, Matrices, Moments and Quadrature with Applications, Princeton
University Press, 2009.
[3] T. Ando, C.-K. Li, and R. Mathias, “Geometric means,” Linear Algebra Appl. 385 (2004),
305–334.
[4] R. Bhatia, Positive Definite Matrices, Princeton University Press, 2007.
[5] M. I. Gil’, Operator Functions and Localization of Spectra, Lecture Notes in Mathematics 1830,
Springer, 2003.
[6] P. Henrici, “Bounds for iterates, inverses, spectral variation and fields of values of non-normal
matrices,” Numer. Math. 4 (1962), 24–40.
[7] A. Berman and R. J. Plemmons, Nonnegative Matrices in the Mathematical Sciences, SIAM,
1994.
11
