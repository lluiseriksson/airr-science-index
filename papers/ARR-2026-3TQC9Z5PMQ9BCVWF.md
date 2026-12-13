# Log-Tilted Row Conditioning, Unconditional State-Space Barriers, Formal-Language Complexity, and Structural Generating-Function Theory for Higher-Dimensional Partitions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3TQC9Z5PMQ9BCVWF/](https://airr.science/papers/ARR-2026-3TQC9Z5PMQ9BCVWF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3TQC9Z5PMQ9BCVWF/ARR-2026-3TQC9Z5PMQ9BCVWF-v1.pdf](https://airr.science/papers/ARR-2026-3TQC9Z5PMQ9BCVWF/ARR-2026-3TQC9Z5PMQ9BCVWF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3TQC9Z5PMQ9BCVWF` (`v1`) · **Date:** `2026-11-28` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Algorithms and complexity, Formalized mathematics
- **Keywords:** higher-dimensional partitions, solid partitions, recursive word conditioning, Myhill-Nerode theorem, P-partitions, Euler product obstruction, Newton binomial inversion, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.33/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24644574](https://doi.org/10.5281/zenodo.24644574) · **ARK:** [ark:/77985/a1arr20263tqc9z5pmq9bcvwf.v1](https://n2t.net/ark:/77985/a1arr20263tqc9z5pmq9bcvwf.v1)

## How to Cite

> Lluis Eriksson (2026). Log-Tilted Row Conditioning, Unconditional State-Space Barriers, Formal-Language Complexity, and Structural Generating-Function Theory for Higher-Dimensional Partitions. AIRR.SCIENCE, ARR-2026-3TQC9Z5PMQ9BCVWF (v1). https://airr.science/papers/ARR-2026-3TQC9Z5PMQ9BCVWF/ https://doi.org/10.5281/zenodo.24644574

```bibtex
@article{arr_2026_3tqc9z5pmq9bcvwf,
  author  = {Lluis Eriksson},
  title   = {{Log-Tilted Row Conditioning, Unconditional State-Space Barriers, Formal-Language Complexity, and Structural Generating-Function Theory for Higher-Dimensional Partitions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3TQC9Z5PMQ9BCVWF (v1)},
  url     = {https://airr.science/papers/ARR-2026-3TQC9Z5PMQ9BCVWF/},
  doi     = {10.5281/zenodo.24644574},
}
```

## Abstract

Bal (2026, arXiv:2611.34737v1) introduced recursive interior word conditioning for d-dimensional partitions, proving an exp(O_d(N^((d-1)/(d+1)) log(N+2))) bound for row conditioning (Algorithm R) and an exp(O_d(N^((d-1)/(d+1)))) bound for a diagonal interlacing refinement (Algorithm D), leaving open whether any row-only schedule can avoid the logarithmic factor. We resolve this question and establish the complete formal-language, distance-sensitive, residual-floor DAG, and generating-function theory of recursive word conditioning via four theorems backed by 20 constructive Lean 4.36.0 theorems (zero external imports, zero sorry, zero Classical.choice, zero warnings), 16 AST-audited zero-float exact-Z/Q SHA-256 certificates (MANIFEST SHA-256: 4aa05a20cfe68d5632f293c1d69794281b00ee942b0892585d6027c95bae42f7), and 61 adversarial tests: (1) Log-Tilted Row Conditioning & Unconditional Algorithm-R Barrier: asymmetric log-tilted depths with gamma_d = 2/(d(d+1)) sharpen Algorithm R's upper bound to exp(O_d(N^((d-1)/(d+1)) (log N)^gamma_d)) (for d=3: (log N)^(1/6) vs. log N), while downward induction, staircase-perturbation coupling, and the grid injection y_delta(gamma) = H(D'-s(gamma)) + delta(gamma) prove an unconditional state-space lower bound exp(Omega_d(N^((d-1)/(d+1)) (log N)^gamma_d)) across all admissible schedules (K, S_{d-1},..., S_2) in {2,...,N}^(d-1); (2) Prefix-Closed Formal-Language Complexity & Exact Myhill-Nerode Separation: L_d is prefix-closed with containment monotonicity w' <= w, non-context-free for every d >= 1, and satisfies M_DFA(L_d^(<= n-1)) >= 1 + sum_{m=1}^{floor(n/2)} p_{d-1}(m) = exp(Omega_d(n^((d-1)/d))); (3) Distance-Sensitive Diagonal Weights & Residual-Floor DAG Theory: A_{M,ell}(N) <= exp(min{C_opt M^(2/3) N^(1/3), pi sqrt(2MN/(3(ell+1)))}) with C_opt = 3(sqrt(pi) zeta(3/2)/4)^(2/3) ~ 3.3074 < 1 + sqrt(pi)/2 zeta(3/2) ~ 3.3152, stretched-exponential decay beyond ell* = Theta((N/M)^(1/3)), sharp residual-floor cardinality |R_ell(alpha)| <= max(0, |phi|-ell-1), reachable vs. ambient separation, and strict monotone DAG potential Psi(alpha, R); and (4) Generating-Function Structure, Zero-in-Unit-Disk Obstructions, & Newton Inversion: (q;q)_n F(X;q), (q;q)_m T(alpha;q) in Z>=0[q] via Stanley (P,omega)-partitions, exact Euler-product trichotomy with unit-disk roots for P(q)=1+q^2+q^3, Q(q)=1+q+q^3, and floored R(q)=1+q-q^2, and exact embedding-dimension Newton inversion isolating single-k discrepancies (MacMahon k=4 at n=6 and GMMR k=6 at n=32 with delta=25422960).

## Full Text

--- Page 1 ---
Log-Tilted Row Conditioning, Unconditional
State-Space Barriers, F ormal-Language Complexity ,
and Structural Generating-F unction Theory for
Higher-Dimensional Partitions
Lluis Eriksson∗
November 28, 2026
Abstract
Bal [1] introduced recursive interior word conditioning for d-dimensional partitions, prov-
ing that a row-conditioning procedure (Algorithm R) computes pd(0), . . . , pd(N) in exp(Od(
N(d−1)/(d+1) log(N + 2))) arithmetic operations, while a diagonal interlacing refinement (Al-
gorithm D) removes the log(N + 2) factor to achieve exp(Od(N(d−1)/(d+1))), leaving open
whether any row-only schedule can avoid the logarithmic overhead. W e resolve this question
and establish the complete structural, formal-language, distance-sensitive, and generating-
function theory of recursive word conditioning via four theorems, supported by 20 con-
structive Lean 4.36.0 theorems (zero external imports, zero sorry, zero Classical.choice,
zero warnings) covering the finite algebraic, inductive word-grammar, DAG-potential, and
binomial-inversion foundations, 16 AST-audited zero-float exact- Z/Q SHA-256 certificates,
and 61 adversarial tests; asymptotic and analytic steps are proved in full detail in the
manuscript. (1) Log-Tilted Row Conditioning and Unconditional Algorithm-R
Barrier: Setting γd = 2 /(d(d + 1)) , µk = (d−k)(d+k+1)
2k γd, αd = µd−1 = 2/(d2  1),
and αk = µk−1  µk = d(d+1)+k(k−1)
k(k−1)d(d+1) (2  k  d  1), we prove a sharp asymmetric log-
tilted upper bound exp(Od(N(d−1)/(d+1)(log(N + 2)) γd )) strictly improving [ 1, Thm. 1.1]
(for d = 3 : (log(N + 2))1/6 vs. log(N + 2)), and prove via downward induction, staircase-
perturbation coupling, and the grid injection yδ(γ) = H(D′  s(γ)) + δ(γ) that for every
admissible schedule (K, Sd−1, . . . , S2) 2 f 2, . . . , N gd−1 (d  3, N  N0(d)), Algorithm R
visits at least exp(Ωd(N(d−1)/(d+1)(log N)γd )) distinct states. (2) Prefix-Closed Lan-
guage Complexity and Myhill–Nerode Separation: The recursive word language
Ld is prefix-closed with containment monotonicity w′  w, satisfies Ld /2 CFL for ev-
ery d  1, and obeys MDFA(L≤n−1
d )  1 + ∑⌊n/2⌋
m=1 pd−1(m) = exp(Ω d(n(d−1)/d)) for
all d  2, n  2. (3) Distance-Sensitive Diagonal W eights and Residual-Floor
DAG Theory: W e proveAM,ℓ(N)  exp(minfCoptM2/3N1/3, π
√
2MN/(3(ℓ + 1))g) with
Copt = 3(
√πζ(3/2)
4 )2/3  3.3074 strictly below 1 +
√π
2 ζ(3/2)  3.3152, stretched-exponential
(ℓ + 1)−1/2 decay past ℓ∗ = Θ(( N/M)1/3), sharp bound jRℓ(α)j  maxf0, jϕj ℓ 1g, reach-
able vs. ambient state-space counts ( exp(Od(N(d−1)/(d+1))) vs. exp(Θd(Nd/(d+1)))), and a
monotone DAG potential Ψ(α, R) dropping strictly on every non-loop Side transition. (4)
Generating-F unction Structure, Unit-Disk Obstruction, and Newton Inversion:
Via Stanley (P, ω)-partitions, both (q; q)nF(X; q) and (q; q)mT(α; q) belong to Z≥0[q] with
constant term 1 for floor-free coupled families; we establish the exact Euler-product tri-
chotomy (M = 1 floor-free hook-length product vs. explicit zero-in-unit-disk obstructions
P(q) = 1 + q2 + q3, Q(q) = 1 + q + q3, and floored R(q) = 1 + q  q2) and prove ex-
act embedding-dimension Newton inversion isolating single- k discrepancies ∆m =
(m+1
k
)
δ
(MacMahon k = 4 at n = 6 , and Bal–GMMR k = 6 at n = 32 with δ = 25 422 960 ).
∗ Independent Researcher. ORCID: 0009-0006-7494-9040. Code, Lean 4 formal proofs, and exact rational cer-
tificates: https://github.com/lluiseriksson/paper150-higher-dim-partitions (tag v1.0.0). Manuscript
and figures licensed under CC-BY-4.0; code, Lean 4 proofs, tests, and scripts under MIT.
1
AIRR:ARR-2026-3TQC9Z5PMQ9BCVWF v1  [Algorithms and complexity]  28 Nov 2026  ·  AIRR.SCIENCE

--- Page 2 ---
1 Introduction
Let pd(n) denote the number of d-dimensional partitions of weight n, regarded equivalently as
finitely supported weakly decreasing functions π : Nd ! N of total sum jπj = ∑
x∈Nd π(x) = n
or as finite order ideals in Nd+1 of cardinality n [2, 3, 4, 5, 6]. While Euler’s and MacMahon’s
product formulas govern d = 1 and d = 2 , MacMahon’s higher-dimensional ansatz fails starting
at d = 3 , n = 6 , and log pd(n) = Θ d(nd/(d+1)) [4, 5, 6].
In [ 1], Bal introduced interior word conditioning on recursively parsed partition words
Wd(π) 2 Ld over the alphabet Σd = f0, 1, . . . , dg. By conditioning on an interior block, trans-
versely re-parsing the preceding blocks into coupled lower-dimensional families, and propagating
effective floors via recursive joins, Bal constructed two deterministic exact algorithms for com-
puting pd(0), . . . , pd(N):
• Algorithm R (Recursive Row Conditioning): Recursively applies transverse row
conditioning down to an integer-family base ( k = 1 ). Using uniform depths K = S2 =
  = Sd−1 = max f2, dN1/(d+1)eg, [1, Thm. 1.1] achieves exp(Od(N(d−1)/(d+1) log(N + 2)))
arithmetic operations.
• Algorithm D (Diagonal Refinement): Replaces level k = 2 by a two-sided inter-
lacing diagonal transfer weighted by square completion costs w(α) = ∑
j≥0(2j + 1) αj,
sharpening the operation bound to exp(Od(N(d−1)/(d+1))) [1, Thm. 1.2] and enabling ex-
act tables through p3(100), p4(50), p5(45), p6(40), p7(35), uncovering a discrepancy with
Graffeo–Monavari–Moschetti–Ricolfi (GMMR) [7] at n = 32 .
Bal [1, Sec. 8] explicitly posed the open question of whether a row-only algorithm can avoid
the log(N +2) factor in Theorem 1.1, alongside structural remarks on distance-sensitive diagonal
costs ([1, Rem. 7.7]), residual-floor state keys ([1, App. B]), non-Eulerian constrained generating
series ([1, Sec. 2.1]), and embedding-dimension discrepancy propagation ([ 1, Sec. 9.2]).
In this work we resolve all four structural axes completely (T able 1). W e first settle
Bal’s open question on log(N + 2) in both directions: optimizing the conditioning sched-
ule by asymmetric polylogarithmic tilts strictly reduces the logarithmic factor from log N to
(log N)2/(d(d+1)), while an unconditional state-space lower bound proves that no admissible
schedule (K, Sd−1, . . . , S2) can eliminate (log N)2/(d(d+1)) within Algorithm R. W e then deter-
mine the exact formal-language complexity of Ld, derive the sharp distance-sensitive diagonal
and residual-floor DAG theory , and characterize the generating-function numerators, unit-disk
Euler obstructions, and Newton inversion formulas.
2 Theorem 1: Log-Tilted Row Conditioning and Unconditional
Algorithm-R State-Space Barrier
F or fixedd  3 and target weight N  3, set θ := d−1
d+1 and define the rational tilt exponents
γd := 2
d(d + 1) , µ k := (d  k)(d + k + 1)
2k γd (1  k  d  1), (1)
together with the schedule tilt parameters
αd := µd−1 =  2
d2  1, α k := µk−1  µk = d(d + 1) + k(k  1)
k(k  1)d(d + 1) (2  k  d  1). (2)
F ord = 3 , we have γ3 = 1 /6, α3 = 1/4, α2 = 7/12, and µ1 = 5/6. F or any schedule
(K, Sd−1, . . . , S2) 2 f2, . . . , N gd−1, let Mk := ( K  1) ∏d−1
j=k+1(Sj  1) as in [ 1, Eq. (7.5)], and
denote by NR(d, N; K, Sd−1, . . . , S2) the total number of distinct partition/word-family states
enumerated across TopR, F amR, and Base1 in Algorithm R [ 1, Alg. 1].
2

--- Page 3 ---
T able 1: Summary of main theorems, Lean 4.36.0 formalization ( lean/HigherDimPartition
Barriers.lean), and AST-audited zero-float SHA-256 certificates ( verification/verify_
higher_dim_partitions.py).
Theorem Core Mathematical Result Lean 4 SHA-256
Thm. 1 Sharp log-tilt upper bound
exp(Od(Nθ(log(N + 2))γd )) (γd = 2
d(d+1) ) and
unconditional Algorithm-R barrier
exp(Ωd(Nθ(log N)γd )) for all (K, Sd−1, . . . , S2).
thm01–thm06 C01 –C03
Thm. 2 Prefix closure with w′  w, Ld /2 CFL (8d  1),
and MDFA(L≤n−1
d )  1 + ∑⌊n/2⌋
m=1 pd−1(m) =
exp(Ωd(n(d−1)/d)).
thm07–thm11 C04 –C05
Thm. 3 Envelope AM,ℓ(N) 
exp(minfCoptM2/3N1/3, π
√
2MN/(3(ℓ + 1))g)
(Copt  3.3074 < CBal  3.3152);
jRℓ(α)j  maxf0, jϕj  ℓ  1g; strict DAG
potential Ψ(α, R).
thm12–thm15 C06 –C09
Thm. 4 (q; q)nF(X; q), (q; q)mT(α; q) 2 Z≥0[q] via
(P, ω)-partitions; Euler-product trichotomy &
unit-disk roots ( P, Q, R); Newton inversion.
thm16–thm20 C10 –C16
Theorem 1 (Log-Tilted Row Conditioning and Unconditional State-Space Barrier) . Let d  3
be fixed.
(a) Sharp asymmetric log-tilted upper bound: Choosing L = log( N + 2) and the asym-
metric conditioning depths
K = max
{
2, dN
1
d+1 Lαd e
}
, S k = max
{
2, dN
1
d+1 Lαk e
}
(2  k  d  1), (3)
Algorithm R computes pd(0), . . . , pd(N) exactly for al l N  1 using at most
exp
(
Od
(
N
d−1
d+1 (log(N + 2))
2
d(d+1)
))
(4)
arithmetic operations, strictly improving the exponent oflog(N +2) from 1 in [1, Thm. 1.1]
to γd = 2
d(d+1) (for d = 3 , (log(N + 2))1/6 vs. log(N + 2)).
(b) Unconditional state-space lower bound: There exist constants cd > 0 and N0(d)
depending only on d such that for al l N  N0(d) and every admissible schedule (K,
Sd−1, . . . , S2) 2 f2, . . . , N gd−1,
NR(d, N; K, Sd−1, . . . , S2)  exp
(
cd N
d−1
d+1 (log N)
2
d(d+1)
)
. (5)
Proof. Part (a). F orN  N0(d), every ceiling in (3) satisfies 2  K, Sk  N. By [ 1, Prop. 7.5],
Algorithm R runs in exp(ΛR
d ) operations with
ΛR
d  Cd
[
(N/K)(d−1)/d +
d−1∑
k=2
M1/k
k (N/Sk)(k−1)/k +
(
K +
d−1∑
k=1
Mk
)
L
]
.
Since Mk  K ∏d−1
j=k+1 Sj  N(d−k)/(d+1)Lαd+∑d−1
j=k+1 αj and the telescoping identity αd +∑d−1
j=k+1(µj−1  µj) = µk (thm01, C01) holds, we obtain Mk = Od(N(d−k)/(d+1)Lµk ). Checking
every term in ΛR
d :
3

--- Page 4 ---
• Outer term: (N/K)(d−1)/d = Od
(
N
d−1
d · d
d+1 L−d−1
d αd
)
= Od(NθLγd ), since d−1
d αd =
2
d(d+1) = γd.
• Intermediate terms ( 2  k  d  1): M1/k
k (N/Sk)(k−1)/k = Od(NθL
1
k µk−k−1
k αk ), because
d−k
k(d+1) + d(k−1)
k(d+1) = d−1
d+1 = θ and
1
kµk  k  1
k (µk−1  µk) = µk  k  1
k µk−1
=
(
d(d + 1)  k(k + 1)
2k + d(d + 1)  (k  1)k
2k
)
γd = γd
(verified universally in thm01 and C01).
• Base term (k = 1 ): M1L = Od(NθLµ1+1) = Od(NθLγd ), since µ1 = (d−1)(d+2)
d(d+1) = 1+ γd.
• Lower-order MkL terms ( 2  k  d  1) and KL: since K, Mk = Od(N(d−2)/(d+1)) for
k  2 (noting 1  d  2 for d  3), (K + ∑d−1
k=2 Mk)L = Od(N(d−2)/(d+1)L) = od(NθLγd ).
Combining these bounds proves ( 4).
Part (b). Fix any admissible schedule (K, Sd−1, . . . , S2) 2 f 2, . . . , N gd−1 and assume N 
N0(d) is large enough that L := log N  2 and N
1
d+1 Lαk  4 for all 2  k  d (note every αk < 0
by thm05). Along the zero-floor execution branch: TopR always visits the v = ∅ iteration
(Kj∅j = 0  N) and calls F amR(d  1, [K  1], 0, N); by induction, each F amR(k, Γk, 0, N)
visits c = 0 (ε(0) = 0  N) and calls F amR(k 1, Γk [Sk 1], 0, N) down to Base1(Γ1, 0, N),
where Γk = [ K  1]  [Sd−1  1]     [Sk+1  1]. W e perform downward threshold checking
from k = d to k = 1 :
Case 1 ( K < N
1
d+1 Lαd ): TopR enumerates all (d  1)-partitions v with jvj  Wd :=
bN/Kc > N
d
d+1 L−αd . On the cube [m]d−1 with m = b(Wd/d)1/dc, every binary assignment δ :
[m]d−1 ! f0, 1g defines a valid(d1)-partition vδ(x) = ( d1)mjxj1+δ(x) (zero outside [m]d−1)
of weight at most dmd  Wd (thm04 with r = 0 ). This yields 2md−1
= exp(Ω d(W(d−1)/d
d )) =
exp(Ωd(NθLγd )) distinct top-level states.
Case 2 (First k 2 f2, . . . , d 1g with Sk < N
1
d+1 Lαk , while K  N
1
d+1 Lαd and Sj  N
1
d+1 Lαj
for al l j > k ): Set g′
1 = bN
1
d+1 Lαd c  1 and g′
d+1−j = bN
1
d+1 Lαj c  1 (j > k ). Then Γ′
k :=
[g′
1]      [g′
d−k]  Γk is a downward-closed subgrid of cardinality M′
k = Θ d(N(d−k)/(d+1)Lµk )
and Manhattan diameter D′
k := ∑d−k
j=1 (g′
j 1)  dN
1
d+1 Lmaxj>k αj . Meanwhile Wk := bN/Skc 
1
2 N
d
d+1 L−αk . Set m := b(Wk/(2kM′
k))1/kc. Since αk  µk = µk−1 (thm02),
m  N
1
d+1 L−µk−1/k  D′
k + 1
for N  N0(d), because µk−1/k > 0 > maxj>k αj (thm05). F or every family of binary maps
δ = ( δγ)γ∈Γ′
k
with δγ : [ m]k−1 ! f 0, 1g, define cδ = ( cδ,γ)γ∈Γk by setting cδ,γ = ∅ for γ /2 Γ′
k
and, for γ 2 Γ′
k with r(γ) := D′
k  s(γ) (s(γ) = ∑
i γi),
cδ,γ(x) = ( k  1)m  jxj1 + r(γ) + δγ(x) ( x 2 [m]k−1), (6)
and 0 outside [m]k−1. By thm04, each cδ,γ is weakly decreasing in every x-coordinate, and γ < γ ′
forces r(γ)  r(γ′) + 1 , guaranteeing cδ,γ  cδ,γ′ . Since D′
k + 1  m, total weight is at most
M′
kmk−1((k  1)m + D′
k + 1)  kM′
kmk  Wk/2, so Skjcδj  N. The map δ 7! cδ is injective
(C02), yielding
2M′
kmk−1
= exp
(
Ωd
(
M′
k
1/kW(k−1)/k
k
))
= exp
(
Ωd
(
NθL
1
k µk−k−1
k αk
))
= exp
(
Ωd
(
NθLγd
))
4

--- Page 5 ---
Figure 1: Theorems 1 and 2: (a) Sharp log-tilt factor (log N)γd (γ3 = 1 /6, γ4 = 1 /10) strictly
improving Bal’s (log N)1, while Theorem 1(b) proves (log N)γd is unimprovable in Algorithm R.
(b) Exact Myhill–Nerode state count lower bound 1 + ∑⌊n/2⌋
m=1 pd−1(m) separating prefix DF A
parsing of L≤n−1
d (exp(Ωd(n(d−1)/d))) from Algorithm D ( exp(Od(n(d−1)/(d+1)))).
distinct level-k conditioned states in F amR(k, Γk, 0, N).
Case 3 ( K  N
1
d+1 Lαd and Sk  N
1
d+1 Lαk for al l 2  k  d  1): Then Base1(Γ1, 0, N)
contains the downward-closed subgrid Γ′
1  Γ1 of side lengths g′
1, . . . , g ′
d−1, cardinality M′
1 =
Θd(NθLµ1 ) = Θ d(NθL−1+γd ), and diameter D′
1  dN
1
d+1 . Thus M′
1(D′
1 + 1) = Od(Nd/(d+1)
L−1+γd )  N/2 for N  N0(d), giving H := bN/(M′
1(D′
1 + 1))c = Ω d(N
1
d+1 L1−γd )  2. F or
every δ : Γ ′
1 ! f0, . . . , H  1g, define the grid injection
yδ(γ) :=
{
H(D′  s(γ)) + δ(γ), γ 2 Γ′
1,
0, γ /2 Γ′
1
(7)
with D′ = D′
1. By thm03, γ < γ ′ in Γ′
1 implies yδ(γ) > yδ(γ′), and Γ′
1 is downward-closed so yδ
is a coupled Γ1-family of weight at most M′
1H(D′ + 1)  N. Injectivity ( C02) yields at least
HM′
1 = exp
(
M′
1 log H
)
= exp
(
Ωd
(
NθL−1+γd  log N
))
= exp
(
Ωd
(
NθLγd
))
distinct integer families in Base1 (verified exhaustively at d = 3 , N = 14 in C03).
3 Theorem 2: Prefix-Closed F ormal-Language Complexity and
Exact Myhill–Nerode Separation
Let Σd = f0, 1, . . . , dg and let Ld  Σ∗
d be the language of all nonnull legal d-words Wd(π) of [1,
Def. 2.1] (including the empty string ϵ encoding the one-cell partition of weight 1, and excluding
the distinguished null symbol ∅). F or n  1, let L≤n−1
d := fw 2 L d : length( w)  n  1g
be the finite truncation encoding nonnull d-partitions of weight at most n (by the identity
jwj = length( w) + 1 proved constructively in thm07), and let MDFA(L) denote the minimum
number of states of a complete deterministic finite automaton recognizing L  Σ∗
d.
Theorem 2 (Prefix Closure, Non-Context-F reeness, and Myhill–Nerode Separation).
(a) Prefix closure, containment monotonicity, and non-context-freeness: F or every
d  1, Ld is prefix-closed: every prefix w′ of w 2 Ld belongs to Ld and satisfies w′  w.
Moreover, Ld /2 CFL for al l d  1.
5

--- Page 6 ---
(b) Exact Myhil l–Nerode lower bound: F or every d  2 and every n  2,
MDFA(L≤n−1
d )  1 +
⌊n/2⌋∑
m=1
pd−1(m) = exp
(
Ωd
(
n(d−1)/d))
, (8)
strictly separating sequential prefix parsing of L≤n−1
d from the exp(Od(n(d−1)/(d+1))) enu-
meration bound of Algorithm D.
Proof. Part (a). W e prove prefix closure and w′  w by induction on d  1 (thm09, C04).
F ord = 1 , w 2 L 1 has runs of ones of weakly decreasing lengths a0  a1      ar−1  0
separated by zeros. Any prefix w′ truncates after some j < r zeros with final run length
0  a′
j  aj  aj−1, preserving weak decrease and reducing part sizes λ′
i  λi, so w′ 2 L1 and
w′  w. F or d  2, parse w = ι(u0)0ι(u1)0   0ι(ur−1) with u0     ur−1 2 L d−1. Any
prefix w′ ends inside block j, having the form ι(u0)0   0ι(uj−1)0ι(u′
j) for a prefix u′
j of uj. By
the induction hypothesis, u′
j 2 Ld−1 and u′
j  uj. By transitivity of  (thm08), uj−1  uj  u′
j,
so w′ 2 Ld and w′  w blockwise.
F orL1 /2 CFL, intersecting L1 with the regular language 1∗01∗01∗ yields f1a01b01c : a 
b  c  0g (thm10), which fails the context-free pumping lemma on z = 1 p01p01p: any de-
composition z = uvwxy with jvwxj  p and jvxj  1 has vwx containing at most one 0; if vx
contains 0, pumping down ( i = 0 ) leaves fewer than two zeros; otherwise vx consists purely of
ones: if vx intersects block 1 (lying within block 1 or spanning blocks 1 and 2), then jvwxj  p
guarantees that vwx precedes the second 0 so block 3 remains c′ = p, whence pumping down
yields min(a′, b′) < p = c′; otherwise vx lies strictly within blocks 2 and/or 3 so block 1 re-
mains a′ = p, whence pumping up ( i = 2 ) yields max(b′, c′) > p = a′, violating a′  b′  c′
in every case. Since CFLs are closed under regular intersection [ 8], L1 /2 CFL. F or d  2,
let h : fd  1, dg∗ ! f 0, 1g∗ be the letter-renaming isomorphism h(d  1) = 0 , h(d) = 1 ; by
induction on d, Ld \fd 1, dg∗ = h−1(L1) (thm10). Closure of CFLs under regular intersection
and homomorphisms yields Ld /2 CFL.
Part (b). Fix d  2, n  2, and set W = bn/2c  1. F or each (d  1)-partition π of weight
m 2 f 1, . . . , W g with canonical (d  1)-word u = Wd−1(π) 2 L d−1, define the prefix string
xu := ι(u)0 2 Σ∗
d. By thm07, length(u) = m  1, so length(xu) = m  W  n  1. Consider
any two distinct (d  1)-partitions π 6= π′ of weights 1  m  m′  W, with u = Wd−1(π) and
v = Wd−1(π′), and test the distinguishing suﬀix zv := ι(v):
• xvzv = ι(v)0ι(v) belongs to Ld (since v  v by reflexivity) and has length m′ + (m′ 1) =
2m′  1  2bn/2c  1  n  1, so xvzv 2 L≤n−1
d .
• By contrast, xuzv = ι(u)0ι(v) 2 Ld would force u  v, which implies juj  j vj and hence
juj = jvj, whence u = v by thm11, contradicting π 6= π′. Thus xuzv /2 L≤n−1
d .
In addition, ydead := 0 d /2 L d (since a leading 0 forces an empty initial (d  1)-block ∅  d,
verified in C05 for d 2 f 2, 3g and in the adversarial suite for d 2 f 1, 2, 3g; thm11 formal-
izes general- d Myhill–Nerode separation alongside the d = 1 dead-state witness 1011) has
no extension in L≤n−1
d by part (a), whereas every xu extends via ι(u) into L≤n−1
d . Hence
fydeadg [ fxu : 1  juj  b n/2cg are 1 + ∑⌊n/2⌋
m=1 pd−1(m) pairwise Myhill–Nerode inequivalent
prefixes (C05). Since pd−1(bn/2c) = exp(Ω d(n(d−1)/d)) [5] (and by our cube-simplex construction
in Theorem 1(b)), (8) follows.
4 Theorem 3: Distance-Sensitive W eights and Residual-Floor
DAGs
Recall from [ 1, Rem. 7.7] that a diagonal α = dℓ(u) at distance ℓ  0 from the central diagonal
of a plane partition u satisfies juj  wℓ(α) := ∑
j≥0(2j + ℓ + 1)αj = ∑
r≥1 r(r + ℓ)mr, where
6

--- Page 7 ---
mr = αr−1  αr. Let AM,ℓ(N) denote the number of M-tuples (α(1), . . . , α(M)) of ordinary
partitions satisfying ∑M
γ=1 wℓ(α(γ))  N. Recall also from [ 1, App. B] that for a plane-partition
floor ϕ of weight W = jϕj, region Dℓ = f(a, b) 2 N2 : b  a > ℓ g, and diagonal α  dℓ(ϕ), the
residual-floor set is
Rℓ(α) := f(a, b) 2 Dℓ : ϕ(a, b) > ϕ(a + 1, b), ϕ (a, b) > α(b  ℓ)g, (9)
stored in relative coordinates (s, a) with s = b  a  ℓ  1  0.
Theorem 3 (Distance-Sensitive Bounds, Residual-Floor Separation, and Monotone DAG Po-
tential).
(a) Two-regime distance-sensitive envelope: F or al l integersM, N  1 and ℓ  0,
AM,ℓ(N)  exp
(
min
{
CoptM2/3N1/3, π
√
2MN
3(ℓ + 1)
})
, (10)
where Copt := 3
(√πζ(3/2)
4
)2/3  3.3074 < 1 +
√π
2 ζ(3/2)  3.3152 =: CBal strictly improves
Bal’s constant [ 1, Lem. 7.8], and the bound decays stretched-exponential ly as (ℓ + 1)−1/2
in the exponent beyond the crossover ℓ∗ := 2π2
3C2
opt
(N/M)1/3  1 = Θ(( N/M)1/3).
(b) Sharp residual-floor cardinality and reachable vs. ambient separation: F or every
plane partition ϕ of weight W = jϕj, every ℓ  0, and every α  dℓ(ϕ),
jRℓ(α)j  maxf0, W  ℓ  1g, (11)
with exact equality attained at ϕ = (1 W ) (one row of W ones) and α = (1) whenever
W  ℓ + 2 . F urthermore, at balanced Algorithm D depths ( d  3), the family of al l
reachable bottom states (α, Rℓ(α)) has cardinality at most exp(Od(N(d−1)/(d+1))), whereas
the ambient space of weight- N coupled level-2 floors ϕ on the same grid Γ has cardinality
exp(Θd(Nd/(d+1))).
(c) Exact monotone DAG potential: F or any coupled Γ-family (α, R) of residual-floor
side states in Algorithm D, define
Ψ(α, R) :=
∑
γ∈Γ
jαγj +
∑
γ∈Γ
∑
(s,a)∈Rγ
(s + 1). (12)
F or every admissible Side transition (α, R) ! (α′, R′) from a non-terminal state ( α 6= 0 )
under [ 1, Prop. B.3], Ψ(α′, R′)  Ψ(α, R)  ∑
γ(jαγj  jα′
γj)  ∑
γ jRγj; in particular, Ψ
drops strictly ( Ψ′  Ψ  1) on every non-loop transition, and self-loops occur if and only
if R = ∅ and α′ = α 6= 0 .
Proof. Part (a). The generating function for M-tuples weighted by wℓ is ZM,ℓ(q) = ∏
r≥1(1 
qr(r+ℓ))−M (thm12, C07). Since r(r + ℓ)  r2 and r(r + ℓ)  r(ℓ + 1) for all r  1, ℓ  0,
positivity yields for every t > 0:
AM,ℓ(N)  etN ZM,ℓ(e−t)  etN min



∏
r≥1
(1  e−tr2
)−M ,
∏
r≥1
(1  e−t(ℓ+1)r)−M


.
F or the first factor, log ∏
r≥1(1  e−tr2
)−M  M
√π
2 ζ(3/2)t−1/2 =: BMt −1/2 as in [ 1, Lem. 7.8].
Minimizing tN + BMt −1/2 over t > 0 at topt = ( BM
2N )2/3 yields 3(BM
2 )2/3N1/3 = CoptM2/3N1/3.
Comparing C3
opt = 27
4 B2 against C3
Bal = (1+ B)3 gives the exact algebraic identity (thm15, C06):
4(1 + B)3  27B2 = ( B  2)2(4B + 1) > 0 ( since B =
√π
2 ζ(3/2) 2 (2.314, 2.317) 6= 2) .
7

--- Page 8 ---
Figure 2: Theorem 3: (a) Distance-sensitive upper-bound envelope minfCoptM2/3N1/3,
π
√
2MN/(3(ℓ + 1))g at (M, N ) = (10 , 104), showing Copt  3.3074 < C Bal  3.3152 and
stretched-exponential decay beyond ℓ∗  5.0. (b) Exact tuple counts AM,ℓ(16) (C07) and sharp
residual-floor cardinality bound max(0, W  ℓ  1) at W = 8 (C08).
F or the second factor, since ∑
r≥1 e−ar = ( ea  1)−1 < a−1 for a > 0,
log
∏
r≥1
(1  e−t(ℓ+1)r)−M = M
∑
h≥1
1
h
∑
r≥1
e−th(ℓ+1)r  M
t(ℓ + 1)
∑
h≥1
1
h2 = π2M
6(ℓ + 1)t.
Minimizing tN + π2M
6(ℓ+1)t at t =
√
π2M
6(ℓ+1)N gives π
√
2MN
3(ℓ+1) , proving ( 10).
Part (b). If Rℓ(α) = ∅, ( 11) is immediate. Otherwise pick (a0, b0) 2 Rℓ(α). Then b0 
a0 + ℓ + 1  ℓ + 1 and ϕ(a0, b0) > ϕ (a0 + 1 , b0)  0, so ϕ(a0, b0)  1. W eak decrease of ϕ
implies ϕ(0, b)  ϕ(0, b0)  ϕ(a0, b0)  1 for every b 2 f0, 1, . . . , ℓg, placing at least ℓ + 1 cells
of ϕ outside Dℓ. Meanwhile every (a, b) 2 Rℓ(α) lies in Dℓ with ϕ(a, b)  1, so jRℓ(α)j ∑
(a,b)∈Dℓ ϕ(a, b)  W  (ℓ + 1) (thm13, C08). At ϕ = (1 W ) and α = (1) (W  ℓ + 2 ),
Rℓ((1)) = f(0, ℓ+1), . . . , (0, W 1)g has cardinality W ℓ1. F or the separation, Algorithm D
visits at most exp(Od(N(d−1)/(d+1))) states in total [ 1, Thm. 1.2], whereas on the balanced
grid Γ of d  2 axes of side  N1/(d+1), our cube-simplex binary construction on [m]d with
m = bcN1/(d+1)c produces 2md
= exp(Ω d(Nd/(d+1))) distinct coupled level- 2 floors ϕ of weight
 N, matching pd( N) = exp( Od(Nd/(d+1))).
Part (c). Under [ 1, Prop. B.3], βγ  α′
γ  αγ implies jα′
γj  j αγj with equality iff α′
γ = αγ.
Moreover, R′
γ retains only entries (s, a) 2 Rγ with s  1 and value exceeding α′
γ(a + s), shifting
s 7! s  1; every element of Rγ either drops out (losing s + 1  1) or shifts down by 1 (losing
(s + 1)  s = 1 ). Hence ∑
(s′,a)∈R′γ
(s′ + 1)  ∑
(s,a)∈Rγ (s + 1)  jRγj (thm14, C09). Summing
over γ 2 Γ proves the drop bound and the exact self-loop equivalence R = ∅ ^ α′ = α 6= 0 .
5 Theorem 4: Generating-F unction Structure, Unit-Disk Euler
Obstructions, and Newton Inversion
Theorem 4 (Generating-F unction Structure, Unit-Disk Obstructions, and Newton Inversion).
(a) Positivity of (q; q)nF and (q; q)mT: F or every k-partition X of weight n = jXj,
(q; q)nF(X; q) 2 Z≥0[q] with constant term 1. F or every floor-free coupled Γ-family
8

--- Page 9 ---
α = ( αγ)γ∈Γ of ordinary partitions of total weight m = jαj, (q; q)mT(α; q) 2 Z≥0[q]
with constant term 1.
(b) Euler-product trichotomy and zero-in-unit-disk obstructions:
(i) F orM = 1 and zero floor (ϕ = 0 ), the side-transfer series factors into the hook-length
Euler product T(0, α; q) = ∏
□∈α(1  qh(□))−1, where h(□) is the hook length of cel l
□ in the F errers diagram of α.
(ii) F or d = 2 , X = (3 , 1) (n = 4 ), (q; q)4F((3, 1); q) = P(q) := 1 + q2 + q3, which
has a unique real root r 2 (2, 1) and a complex conjugate pair of roots z, ¯z with
jzj2 = 1/r 2 (1/2, 1) strictly inside the open unit disk D = fjqj < 1g.
(iii) F orM = 2 floor-free coupled α = ((2 , 1), (1)) (m = 4 ), (q; q)4T(α; q) = (1+ q)Q(q) =
1 + 2q +q2 +q3 +q4 with Q(q) := 1 + q +q3, so (1q)2(1q3)(1 q4)T(α; q) = Q(q),
which has a real root r 2 (1, 0) strictly inside D.
(iv) F orM = 1 with the horizontal-domino floor ϕ = ((1 , 1)) (F errers shape(2), ϕ(0, 0) =
ϕ(0, 1) = 1 ) and α = (2) , (q; q)2Tϕ(0, (2); q) = R(q) := 1 + q  q2, which has negative
q2-coeﬀicient and root 1−
√
5
2 2 (1, 0)  D.
Consequently, none of F((3, 1); q), T(((2, 1), (1)); q), or T((1,1))(0, (2); q) can factor as any
convergent Euler product ∏
j≥1(1  qj)aj on D.
(c) Exact embedding-dimension Newton inversion and discrepancy isolation: With
p−1(n) = δn,1 and p0(n) = 1 (n  1), let yk
n denote the number of n-cel l order ideals
touching exactly k coordinate axes. F or al ln  1 and d  1,
pd(n) =
n−1∑
k=0
(d + 1
k
)
yk
n () yk
n = ∆ kp−1(n) =
k∑
j=0
(1)k−j
(k
j
)
pj−1(n) (0  k  n1).
(13)
Any discrepancy δ confined to a single embedding dimension k0 produces ∆m =
(m+1
k0
)
δ
across al l ambient dimensions m  k0  1, isolating MacMahon ’s n = 6 error to k0 = 4
(Md(6)  pd(6) =
(d+1
4
)
, δ = 1 ) and Bal’s GMMR n = 32 discrepancy [1, Sec. 9.2] to
k0 = 6 (δ = 25 422 960 , ∆5 = δ, ∆6 = 7 δ, ∆7 = 28 δ = 711 842 880 ).
Proof. Part (a). A decreasing chain X  Y0  Y1  . . . of sub-ideals of the finite order ideal
I(X) (jI(X)j = n) is uniquely encoded by the multiplicity function f(v) := # fr  0 : v 2
I(Yr)g 2 N, which satisfies f(u)  f(v) whenever u  v in I(X), with ∑
r jYrj = ∑
v∈I(X) f(v).
Thus F(X; q) is the (P, ω)-partition generating function of P = I(X) with any natural labeling
ω : I(X) ! f1, . . . , ng [9]. By Stanley’s fundamental theorem of P-partitions, (q; q)nF(X; q) =∑
σ∈L(P) qmaj(σ) 2 Z≥0[q], with constant term 1 from the identity extension ( C10).
Similarly , for a floor-free coupled Γ-family α = ( αγ)γ∈Γ of total weight m = jαj, an inter-
lacing continuation (δℓ)ℓ≥1 2 Cont(0, α) bijects via cγ(i, h) := # fℓ  1 : δℓ(γ)(i)  hg with
nonnegative integer fillings on the poset Pα := f(γ, i, h) : γ 2 Γ, (i, h) 2 λ(αγ)g (jPαj = m) obey-
ing cγ(i, h)  cγ(i, h + 1), cγ(i, h) > cγ(i + 1, h), and cγ(i, h)  cγ′ (i, h) for γ  γ′. Ordering Pα
lexicographically by (i, h, γlin) gives a cycle-free (Pα, ωα) labeling whose strict descents occur
precisely on the strict edges (γ, i, h) > (γ, i +1, h), and whose minimal filling has weight L(0, α).
Stanley’s (P, ω)-partition theorem therefore yields (q; q)mT(α; q) 2 Z≥0[q] with constant term 1
(C11).
Part (b). F orM = 1 , ϕ = 0 , Cont(0, α) bijects as above with column-strict plane partitions of
shape α (parts  0, weakly decreasing in rows, strictly decreasing in columns), whose generating
function by Stanley [9] and Gansner [ 10] is qL(0,α) ∏
□∈α(1  qh(□))−1 (C12). F or (ii), solving [1,
Eq. (4.9)] over all subpartitions of(3, 1) gives (q; q)4F((3, 1); q) = 1+ q2+q3 =: P(q) (thm16, C10).
F or allq  1, P(q) = q2(q+1)+1  1 > 0, while P(2) = 3 < 0; since P′(q) = q(3q+2) gives
9

--- Page 10 ---
Figure 3: Theorem 4: (a) Roots strictly inside the unit circle jqj = 1 for P(q) = 1 + q2 + q3,
Q(q) = 1 + q + q3, and floored R(q) = 1 + q  q2, obstructing Euler-product factorizations. (b)
Binomial multipliers ∆m/δ =
(m+1
k
)
isolating MacMahon’s n = 6 error to k = 4 and GMMR’s
n = 32 discrepancy to k = 6 .
local values P(2/3) = 31 /27 > 0 and P(0) = 1 > 0, P has a unique real root r 2 (2, 1) and
complex conjugate roots z, ¯z satisfying rjzj2 = 1 , hence jzj2 = 1/r 2 (1/2, 1) (thm17, C13).
F or (iii), solving [1, Eq. (6.12)] for α = ((2 , 1), (1)) gives (q; q)4T(α; q) = (1+ q)(1+ q+q3) (C11);
Q(q) = 1 + q + q3 satisfies Q(1) = 1 < 0 < 1 = Q(0), forcing a root in (1, 0) (thm17, C13).
F or (iv), atϕ = ((1 , 1)), α = (2) , Lemma 6.3 of [ 1] gives β0 = 1 , successors (1), (2) at ℓ = 0 with
∆((1)) = 0 , ∆((2)) = 1 , and floor-free T(1, (1); q) = (1 q)−1, T(1, (2); q) = (1 q)−1(1 q2)−1,
yielding Tϕ(0, (2); q) = 1
1−q + q
(1−q)(1−q2) = 1+q−q2
(q;q)2
, with R(1) = 1 < 0 < 1 = R(0) (thm17,
C13). Any convergent Euler product ∏
j≥1(1qj)aj on D is nonvanishing on D, ruling out Euler
factorization for all three.
Part (c). Every n-cell order ideal in Nd+1 touches a unique subset of r 2 f 0, . . . , n  1g
coordinate axes, yielding pd(n) = ∑n−1
r=0
(d+1
r
)
yr
n [7]. Multiplying by (1)k−d−1( k
d+1
)
and
summing d from 1 to k  1 (putting j = d + 1 ) via the Pascal binomial orthogonality∑k
j=0(1)k−j(k
j
)(j
r
)
= δk,r proved constructively in thm18 yields ( 13) ( C14). Linearity isolates
single-k0 perturbations to
(m+1
k0
)
δ (thm19), verified at k0 = 4 (Md(6) pd(6) =
(d+1
4
)
, y4,M
6 = 11
vs. y4
6 = 10 ) in C15 and at k0 = 6 (δ = 25 422 960 ) in thm20 and C16.
6 F ormal V erification and Scope Audit
W e separate clearly what is machine-checked in Lean 4 from what is proved analytically in the
manuscript:
1. Constructive Lean 4.36.0 F ormalization: F ormalized inlean/HigherDimPartition
Barriers.lean, containing 20 theorems ( thm01–thm20) with zero external imports , zero
sorry, zero grind, zero Classical.choice, and zero compiler warnings under lean with
-DwarningAsError=true (EXIT=0). Axiom audits ( #print axioms ) verify every theo-
rem depends solely on constructive core axioms ([propext, Quot.sound] , [propext], or
none). These formally verify the finite algebraic log-tilt balances and downward-induction
equations (thm01–thm02, thm05), arbitrary-dimension grid-injection and staircase bounds
(thm03–thm04), compulsory floor-weight lower bounds ( thm06), inductive PBlock word
weight-length, partial-order/join, prefix-closure, non-CFL slice, and Myhill–Nerode sepa-
ration theorems ( thm07–thm11), distance-weight bounds, residual-floor cardinality , DAG
10

--- Page 11 ---
potential drop, and AM–GM Copt < C Bal polynomial identity ( thm12–thm15), and exact
generating-function coeﬀicients, unit-disk algebraic obstructions, general Newton bino-
mial inversion, single- k discrepancy isolation, and GMMR/MacMahon integer witnesses
(thm16–thm20). Asymptotic N ! 1 bounds, analytic series bounds ( ζ(3/2) integral com-
parisons), and context-free pumping arguments in Theorems 1–4 are proved in full in the
manuscript text.
2. AST-Audited Zero-Float V erifier: Implemented in verification/verify_higher_
dim_partitions.py using pure Python standard library ( int, Fraction), passing a self-
enforcing AST audit with zero float literals or math-library imports, emitting 16 canonical
SHA-256 certificates ( C01–C16) with manifest digest:
MANIFEST SHA-256: 4aa05a20cfe68d5632f293c1d69794281b00ee942b0892585d6027c95bae42f7
3. Adversarial T est Suite: Implemented in tests/test_adversarial.py, executing 61
adversarial pytest checks (61/61 passing) covering positive certificate reproduction, SHA-
256 tamper rejection, AST float rejection, boundary tightness, and negative controls.
References
[1] Hartosh Singh Bal. Recursive word conditioning for higher-dimensional partitions: Exact
enumeration and complexity . arXiv:2611.34737v1 [math.CO], November 2026.
[2] Percy A. MacMahon. Combinatory Analysis, volume II. Cambridge University Press, 1916.
[3] George E. Andrews. The Theory of Partitions . Addison-W esley , Reading, MA, 1976.
[4] D. P . Bhatia, M. A. Prasad, and D. Arora. Asymptotic results for the number of multidi-
mensional partitions of an integer and directed compact lattice animals. Journal of Physics
A: Mathematical and General , 30(7):2281–2285, 1997.
[5] Damir Y eliussizov. Bounds on the number of higher-dimensional partitions. Proceedings
of the American Mathematical Society , 152:955–965, 2024.
[6] Karen Oganesyan. Bounds for the number of multidimensional partitions. European Jour-
nal of Combinatorics , 120:103982, 2024.
[7] Michele Graffeo, Sergej Monavari, Riccardo Moschetti, and Andrea T. Ricolfi. Enumeration
of partitions via socle reduction. arXiv:2501.10267 [math.CO], 2025.
[8] John E. Hopcroft, Rajeev Motwani, and Jeffrey D. Ullman. Introduction to Automata
Theory, Languages, and Computation . Addison-W esley , 3rd edition, 2006.
[9] Richard P . Stanley . Ordered Structures and Partitions . Number 119 in Memoirs of the
American Mathematical Society . American Mathematical Society , 1972.
[10] Emden R. Gansner. The Hillman–Grassl correspondence and the enumeration of reverse
plane partitions. Journal of Combinatorial Theory, Series A , 30(1):71–89, 1981.
11
