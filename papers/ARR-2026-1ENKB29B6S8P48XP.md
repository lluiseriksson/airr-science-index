# Erdős Problem 1085: Planar (d = 2) and Lenz (d >= 4) Unit-Distance Lower Bounds in Lean 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1ENKB29B6S8P48XP/](https://airr.science/papers/ARR-2026-1ENKB29B6S8P48XP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1ENKB29B6S8P48XP/ARR-2026-1ENKB29B6S8P48XP-v1.pdf](https://airr.science/papers/ARR-2026-1ENKB29B6S8P48XP/ARR-2026-1ENKB29B6S8P48XP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1ENKB29B6S8P48XP` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Drew Garman
- **Subjects:** Discrete geometry, Number theory, Formal verification
- **Keywords:** Erdos Problem 1085, unit distance problem, Lenz construction, Gaussian integers, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.65/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261enkb29b6s8p48xp.v1](https://n2t.net/ark:/77985/a1arr20261enkb29b6s8p48xp.v1)

## How to Cite

> Drew Garman (2026). Erdős Problem 1085: Planar (d = 2) and Lenz (d >= 4) Unit-Distance Lower Bounds in Lean 4. AIRR.SCIENCE, ARR-2026-1ENKB29B6S8P48XP (v1). https://airr.science/papers/ARR-2026-1ENKB29B6S8P48XP/

```bibtex
@article{arr_2026_1enkb29b6s8p48xp,
  author  = {Drew Garman},
  title   = {{Erdős Problem 1085: Planar (d = 2) and Lenz (d >= 4) Unit-Distance Lower Bounds in Lean 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1ENKB29B6S8P48XP (v1)},
  url     = {https://airr.science/papers/ARR-2026-1ENKB29B6S8P48XP/},
}
```

## Abstract

Let f_d(n) denote the maximum number of unordered pairs of points at Euclidean distance 1 among n points in R^d. We present a self-contained, unconditional Lean 4.35.0 formalization (against pinned Mathlib, 0 sorry, 0 admit, 0 native_decide, standard kernel axioms propext, Classical.choice, Quot.sound only, with complete #print axioms audit and pinned lake-manifest.json) of two classical lower-bound families for Erdos Problem 1085 across both the planar case d = 2 and all higher dimensions d >= 4. In dimension d = 2 (Erdos1085LowerD2.lean), we formalize Erdos's 1946 superlinear lower bound c > 0, for large n, n^(1 + c/log log n) < f_2(n) from first principles by combining: (i) a finite-prime-product scaled-lattice engine proving f_2(n) >= (n/8)* 2^|S| for any finite set S of primes p = 1 (mod 4) with n >= 64 prod_{p in S} p via unique factorization in Z[i]; (ii) an elementary Gauss circle error bound ||B(N)| - pi*N| <= 32*sqrt(N) proved via Lebesgue measure on C; and (iii) Gaussian-valuation counting yielding Mertens' theorem |sum_{p <= N, p = 1 (mod 4)} (log p)/p - (1/2) log N| <= 500 and an explicit Chebyshev-type lower bound pi(N; 4, 1) >= c_1 N / log N. (We also note the May 2026 disproof of Erdos Problem #90, which supersedes Erdos's 1946 conjectured upper bound in R^2 by proving f_2(n) >= n^(1+c) for infinitely many n.) In dimensions d >= 4 (Erdos1085Lenz.lean), we formalize Lenz's orthogonal-circle construction with the explicit Turan-sharp constant f_d(n) >= ((p-1)/(2p)) n^2 - p/8 (p = floor(d/2)) for all n in N, together with an inscribed-square refinement in R^4 giving f_4(n) >= n^2/4 + n whenever 8 | n and the exact n = 8 16-cell count f_4(8) >= 24.

## Full Text

Erdős Problem 1085: Planar (d = 2) and Lenz (d ≥ 4)
Unit-Distance Lower Bounds in Lean 4
Drew Garman
BeaconLight Research, Phoenix, AZ
dru@drewgarman.dev
December 2026∗
Abstract
Let fd(n) denote the maximum number of unordered pairs of points at Euclidean
distance 1 among n points in Rd. We present a self-contained, unconditional Lean 4.35.0
formalization (against pinned Mathlib, 0 sorry, 0 admit, 0 native_decide, standard
kernel axioms propext, Classical.choice, Quot.sound only, with complete #print axioms
audit and pinned lake-manifest.json) of two classical lower-bound families for Erdős
Problem 1085 across both the planar case d = 2 and all higher dimensions d ≥ 4. In
dimension d = 2 (Erdos1085LowerD2.lean), we formalize Erdős’s 1946 superlinear lower bound
∃c > 0, ∀∞n, n1+c/ log log n < f2(n) from first principles by combining: (i) a finite-prime-product
scaled-lattice engine proving f2(n) ≥ (n/8) · 2|S| for any finite set S of primes p ≡ 1 (mod 4)
with n ≥ 64 ∏ p∈S p via unique factorization in Z[i]; (ii) an elementary Gauss circle error bound⏐⏐|B(N )| − πN ⏐⏐ ≤ 32 √ N proved via Lebesgue measure on C; and (iii) Gaussian-valuation
counting yielding Mertens’ theorem
⏐⏐∑ p≤N, p≡1 (mod 4)(log p)/p − 1 2 log N ⏐⏐ ≤ 500 and an
explicit Chebyshev-type lower bound π(N ; 4, 1) ≥ c1N/ log N . (We also note the May 2026
disproof of Erdős Problem #90, which supersedes Erdős’s 1946 conjectured upper bound in R2
by proving f2(n) ≥ n1+c for infinitely many n.) In dimensions d ≥ 4 (Erdos1085Lenz.lean),
we formalize Lenz’s orthogonal-circle construction with the explicit Turán-sharp constant
fd(n) ≥ p−1 2p n2 − p 8 (p = ⌊d/2⌋) for all n ∈ N, together with an inscribed-square refinement in
R4 giving f4(n) ≥ n2/4 + n whenever 8 | n and the exact n = 8 16-cell count f4(8) ≥ 24.
arXiv Categories: math.CO (primary), math.MG (cross-list).
MSC 2020: 52C10 (primary), 05C35, 11N05, 68V20 (secondary).
Keywords: unit-distance problem, Erdős Problem 1085, Gaussian integers, Mertens’ theorem,
Lenz construction, 16-cell, formal verification, Lean 4.
1 Introduction
In 1946, Erdős [1] posed the unit-distance problem (subsequently generalized to arbitrary dimension
d ≥ 2 as Erdős Problem 1085): determine the maximum number fd(n) of unordered pairs of points
at Euclidean distance 1 among n points in Rd. The known landscape varies sharply by dimension
(see [9]):
• Dimension d = 2 (Erdős Problem #90): Erdős [1] used a scaled integer lattice built
from products of primes p ≡ 1 (mod 4) to establish the lower bound
f2(n) > n1+c/ log log n (1)
1

for a positive constant c > 0 and all suﬀiciently large n, and conjectured f2(n) ≤
n1+O(1/ log log n). Spencer, Szemerédi, and Trotter [4] proved the landmark upper bound
f2(n) = O(n4/3). In May 2026, Erdős’s 1946 conjecture (Problem #90) was disproved:
algebraic number-theoretic constructions yield an absolute constant c > 0 such that
f2(n) ≥ n1+c for infinitely many n (Sawin [12], giving an explicit exponent, and Alon et
al. [13]). Determining the true growth exponent of f2(n) between 1 + c and 4/3 remains
open.
• Dimension d = 3: Erdős [2] disproved the bound f3(n) ≪ n4/3 by proving f3(n) =
Ω(n4/3 log log n) via the three-dimensional integer lattice. The open conjecture in R3 is
whether f3(n) = O(n4/3 log log n), while the best known upper bound is Zahl [11], f3(n) =
O(n295/197+ε) (breaking the classical 3/2 barrier).
• Even dimensions d ≥ 4: Lenz (1955; reported in [2]) placed points on p := ⌊d/2⌋ mutually
orthogonal circles of radius 1/
√
2 in Rd to obtain fd(n) ≥ p−1 2p n2 − O(1). Erdős [2] proved the
matching asymptotic upper bound fd(n) ≤
( p−1
2p + o(1)
)
n2 via the Erdős–Stone theorem, and
Erdős [3] determined fd(n) up to O(1) for all even d ≥ 4 (and exactly for suﬀiciently large
multiples of 2d using inscribed unit squares). Following further 4-dimensional computational
and combinatorial geometry analyses (see also van Kreveld [6]), the even-dimensional problem
was completely settled: Brass [7] determined f4(n) exactly for all suﬀiciently large n (extended
to all n ≥ 5 by van Wamelen [8]), and Swanepoel [10] determined fd(n) exactly for all even
d ≥ 6 and all suﬀiciently large n.
• Odd dimensions d ≥ 5: Erdős and Pach [5] proved that there exist constants c1(d), c2(d) > 0
such that p − 1
2p n2 + c1n4/3 ≤ fd(n) ≤ p − 1 2p n2 + c2n4/3 (p = ⌊d/2⌋).
Formalization context and concurrent work. The benchmark repository google-deepmind/
formal-conjectures [14] encodes Erdős Problem 1085 in FormalConjectures/ErdosProblems/
1085.lean via
unitDistNum(s) := #
{
p ∈ s.sym2 : dist(p.out.1, p.out.2) = 1
}
,
f (d, n) :=
⨆
s⊂Rd, |s|=n
unitDistNum(s).
Our two standalone Lean 4.35.0 modules, Erdos1085LowerD2.lean and Erdos1085Lenz.lean,
define local copies of unitDistNum and f matching these definitions (without importing
FormalConjecturesUtil) and prove the classical planar bound (1) (erdos_1085.variants.lower_
d2) and the d ≥ 4 Lenz bound (erdos_1085.variants.lower_d4_lenz) unconditionally. Notably, in
standard Mathlib neither Dirichlet’s theorem in quantitative Chebyshev form for p ≡ 1 (mod 4) nor
Mertens’ estimate in arithmetic progressions is available out of the box, so Erdos1085LowerD2.lean
builds the full Gaussian-integer analytic pipeline from scratch. For completeness, we credit con-
current Lean 4 formalizations of Problem 1085 in google-deepmind/formal-conjectures: merged
PR #8599 (merged 2026-12-01, PALOMAR-2026-11-28-000059, xccElephant/erdos-lean-proofs) [15]
formalizes Erdős’s asymptotic upper bound erdos_1085.variants.upper_d4_erdos, open PR #8347
proposes an independent proof of lower_d4_lenz, and open PR #8123 documents the May 2026
drift on erdosproblems.com/1085 for lower_d2.
2

2 Main Results
Theorem 2.1 (Planar Erdős 1946 lower bound; erdos_1085.variants.lower_d2). There exists an
explicit constant c > 0 such that for all suﬀiciently large n ∈ N,
n1+c/ log log n < f2(n).
Theorem 2.1 combines three modular intermediate results in Erdos1085LowerD2.lean:
Proposition 2.2 (Finite-prime-product engine; erdos_1085_finite_prime_product). Let S be any
finite set of rational primes p ≡ 1 (mod 4) and put M := ∏ p∈S p. Then for every n ∈ N with
n ≥ 64M , n
8 · 2|S| ≤ f2(n).
Proposition 2.3 (Elementary Gauss circle estimate; gaussBall_card_error). Let B(N ) := {z ∈
Z[i] : 0 < |z|2 ≤ N } denote the set of nonzero Gaussian integers of norm at most N . For every
integer N ≥ 1, ⏐⏐ |B(N )| − πN ⏐⏐ ≤ 32 √ N .
Proposition 2.4 (Mertens and Chebyshev estimates for p ≡ 1 (mod 4); mertens_primesMod1,
primesMod1_card_lower_bound). For every integer N ≥ 1,
⏐⏐⏐⏐⏐⏐⏐⏐⏐ ∑ p≤N p≡1 (mod 4) log p p − 1 2 log N ⏐⏐⏐⏐⏐⏐⏐⏐⏐ ≤ 500.
Consequently, setting K := ⌈e3000⌉ + 1 and c1 := 500/K > 0, the prime counting function
π(N ; 4, 1) := #{p ≤ N : p prime, p ≡ 1 (mod 4)} satisfies
π(N ; 4, 1) ≥ c1
N
log N for all N ≥ max(K, 2).
In higher dimensions (d ≥ 4), Erdos1085Lenz.lean proves the explicit Turán-sharp Lenz bound
together with the inscribed-square R4 family (matching Erdős [3] and Brass [7] for 8 | n) and the
exact 16-cell count:
Theorem 2.5 (Explicit Lenz lower bound; erdos_1085_lower_d4_lenz_explicit, erdos_
1085.variants.lower_d4_lenz). For every integer d ≥ 4, let p := ⌊d/2⌋. Then for all n ∈ N,
fd(n) ≥ p − 1 2p n2 − p 8 .
In particular, ∃C ∈ R, ∀n ∈ N, ⌊d/2⌋−1 2⌊d/2⌋ n2 − C ≤ fd(n).
Theorem 2.6 (Inscribed squares in R4 and 16-cell; erdos_1085_d4_eight_div, unitDistNum_16cell_
exact). For every n ∈ N divisible by 8,
f4(n) ≥ n2 4 + n.
At n = 8, the configuration sqConfig 1 is the 8-vertex 16-cell (4-dimensional orthoplex) and realizes
the exact unit-distance count unitDistNum(sqConfig 1) = 24, whence f4(8) ≥ 24.
3

3 Proof Architecture for the Planar Bound (d = 2)
3.1 Gaussian-integer splitting and the scaled lattice
In Erdos1085LowerD2.lean, each rational prime p ≡ 1 (mod 4) is split in Z[i] via Fermat’s two-square
theorem as p = πpπp (splitPrime), where πp and πp are non-associate Gaussian primes (not_dvd_
star_of_normNat_prime_mod_four_eq_one). Given any finite set S of primes p ≡ 1 (mod 4), every
subset T ⊆ S defines
g(T ) :=
( ∏
p∈T
πp
)( ∏
p∈S\T
πp
)
∈ Z[i]
with norm N (g(T )) = M := ∏ p∈S p. By unique factorization in Z[i], the map T ↦→
(Re g(T ), Im g(T )) is injective on P(S), yielding a set V ⊂ Z2 of cardinality 2|S| such that
u2 + v2 = M for all (u, v) ∈ V (representations_of_prod_primes_mod_four_eq_one).
To turn V into unit distances in R2 (scaled_lattice_lower_bound), set L := ⌊√n⌋ and R :=
⌊
√
M ⌋, and map (a, b) ∈ Z2 injectively to gridPt(M, a, b) := (a/ √ M , b/ √ M ) ∈ R2. Take the
L × L integer grid {0, . . . , L − 1}2 together with n − L2 padding points (L + 1 + j, 0) to form an
exact n-point set s ⊂ R2. Whenever n ≥ 64M , we have 8R ≤ L and L ≥ 8. Every interior point
(a, b) ∈ [R, L − 1 − R]2 has (a + u, b + v) ∈ [0, L − 1]2 for all (u, v) ∈ V , producing (L − 2R)2 · |V |
directed unit-distance pairs. Since L − 2R ≥ 3 4 L and L2 ≥ n 2 (as L ≥ 8 implies n < (L + 1)2 ≤ 2L2),
dividing by 2 for unordered pairs gives
unitDistNum(s) ≥ (L − 2R)2|V | 2 ≥ n 8 |V | = n 8 · 2|S|.
3.2 Self-contained Gauss circle, Mertens, and Chebyshev pipeline
To obtain enough primes p ≡ 1 (mod 4) without appealing to external analytic number theory
libraries, we derive Mertens’ estimate directly inside Z[i]:
1. Gauss circle bound via Lebesgue measure on C. Associate to each z ∈ Z[i] the half-
open unit square Qz := [Re z, Re z + 1) × [Im z, Im z + 1) of planar Lebesgue measure 1. For
z ∈ B(N ) and w ∈ Qz , we have |w − z| ≤ 2, so ⋃ z∈B(N ) Qz ⊆ B(0, √ N + 2), giving the
upper bound |B(N )| ≤ π(
√
N + 2)2 ≤ πN + 32 √ N . A symmetric containment for the closed
ball B(0,
√
N − 2) (when N ≥ 4, and direct verification for N ≤ 3) gives the matching lower
bound, proving Proposition 2.3 with constant 32.
2. Gaussian valuation identity (sum_log_normNat_gaussBall). For N ≥ 2, decomposing∑
z∈B(N ) log N (z) over the prime factorization of each z ∈ B(N ) in Z[i] (the ramified prime
π2 = 1 + i of norm 2, split prime pairs πp, πp for p ≡ 1 (mod 4), and inert primes q ≡ 3
(mod 4) of norm q2) yields
∑
z∈B(N )
log N (z) = log 2
∑
k≥1
|B(⌊N/2k⌋)| + 2 ∑
p≤N
p≡1 (mod 4)
log p
∑
k≥1
|B(⌊N/pk⌋)|
+ 2
∑
q≤N
q≡3 (mod 4)
log q
∑
k≥1
|B(⌊N/q2k⌋)|.
Comparing this against the Abel-summation estimate ∑ z∈B(N ) log N (z) = πN log N + O(N )
obtained from Proposition 2.3 and bounding the p = 2, k ≥ 2 higher-power, and inert-prime
4

sums by explicit dyadic constants yields
⏐⏐⏐⏐⏐⏐⏐⏐⏐ 2πN ∑ p≤N p≡1 (mod 4) log p p − πN log N ⏐⏐⏐⏐⏐⏐⏐⏐⏐ ≤ 1000πN,
and dividing by 2πN gives Proposition 2.4.
3. Chebyshev lower bound and asymptotic assembly. Applying Proposition 2.4 at N and
⌊N/K⌋ with K = ⌈e3000⌉ + 1 forces
500 ≤
∑
N/K<p≤N
p≡1 (mod 4)
log p
p ≤ π(N ; 4, 1) · K log N N ,
yielding π(N ; 4, 1) ≥ (500/K)N/ log N for all N ≥ max(K, 2). Finally, given large n, we
choose N := ⌊log(n/64)/ log 4⌋ and S := {p ≤ N : p prime, p ≡ 1 (mod 4)}. Since ∏ p∈S p ≤
primorial(N ) ≤ 4N ≤ n/64, Proposition 2.2 applies with |S| = π(N ; 4, 1) ≥ c1 8 log n log log n . Setting
c := c1 log 2/16 > 0 gives (n/8) · 2|S| > n1+c/ log log n for all n ≥ n0, completing Theorem 2.1.
4 Proof Architecture for Higher Dimensions (d ≥ 4)
4.1 General Lenz bound for d ≥ 4
Let d ≥ 4 and p := ⌊d/2⌋ ≥ 2. For each i ∈ {0, . . . , p − 1} and θ ∈ R, define lenzPoint x(i, θ) ∈ Rd
with coordinates cos θ/
√
2 in slot 2i, sin θ/
√
2 in slot 2i + 1, and 0 elsewhere. For distinct circles
i ⁄= j and arbitrary angles θ, φ, the supports are disjoint and
‖x(i, θ) − x(j, φ)‖2 = cos2 θ + sin2 θ 2 + cos2 φ + sin2 φ 2 = 1.
Choosing angles θk := 1/(k + 1) ∈ (0, π/2) (k ∈ N) guarantees cos θk > 0, sin θk > 0, and injectivity
of (i, k) ↦→ x(i, θk) via strict antitonicity of cos on [0, π]. Distributing n points as evenly as possible
across the p circles (with r := n mod p circles receiving q + 1 points and p − r circles receiving
q := ⌊n/p⌋ points) yields an exact edge-count identity
2pE + r(p − r) = (p − 1)n2.
Because 4r(p − r) ≤ p2 for all integers r, p, we immediately obtain E ≥ p−1 2p n2 − p 8 for every n ∈ N,
establishing Theorem 2.5.
4.2 Inscribed unit squares in R4 and the 16-cell
In R4 (p = 2), a circle of radius 1/ √ 2 admits inscribed squares of side length 1, because two
vertices separated by π/2 lie at squared distance 2(1/
√
2)2 = 1. For any m ∈ N, sqConfig m places
m rotated unit squares on each of the two orthogonal circles {x2 = x3 = 0} and {x0 = x1 = 0} at
base angles αt := 1/(t + 1) ∈ (0, π/2) (0 ≤ t < m), producing 8m distinct points. Every inter-circle
pair has distance 1 (16m2 pairs), and each of the 2m inscribed squares contributes 4 intra-circle
unit edges (8m pairs), giving
unitDistNum(sqConfig m) ≥ 16m2 + 8m = (8m)2
4 + 8m.
5

When m = 1 (n = 8), the 8 points are the vertices of the 4-dimensional cross-polytope (16-cell),
and checking that the 4 square diagonals have squared distance 2 ⁄= 1 yields the exact count
unitDistNum(sqConfig 1) = 16 + 8 = 24 (unitDistNum_16cell_exact).
5 Lean 4 Verification, Axiom Audit, and Data Availability
Both modules compile cleanly in Lean 4.35.0 (leanprover/lean4:v4.35.0, commit eb6cafb7
290e8bd5f2937522d8d804f58f02bafc) against pinned Mathlib (v4.35.0, commit 56a005855ea17e0b
0958f73ec801ae140b0a1679 in lake-manifest.json). Running #print axioms on all 8 public theo-
rems/lemmas in Erdos1085Lenz.lean and all 48 public theorems/lemmas in Erdos1085LowerD2.lean
confirms that every declaration depends solely on a subset of the three standard Lean 4 kernel
axioms [propext, Classical.choice, Quot.sound] (with normNat_pi2 depending on no
axioms), with 0 sorry, 0 admit, 0 native_decide, and 0 custom axioms. The complete
56-declaration axiom transcript is archived in LEAN_AXIOMS.txt. Table 1 summarizes the main
exported theorems.
Table 1: Summary of key verified Lean 4.35.0 declarations for Erdős Problem 1085 (all 8/8 public
declarations in Erdos1085Lenz.lean and 48/48 in Erdos1085LowerD2.lean depend only on subsets
of [propext, Classical.choice, Quot.sound]).
Module Exported declaration Result proved
Erdos1085LowerD2.lean representations_of_prod_primes_mod_
four_eq_one
≥ 2|S| sum-of-two-squares reps of∏
p∈S p
Erdos1085LowerD2.lean scaled_lattice_lower_bound f2(n) ≥ (n/8)|V | for n ≥ 64M
Erdos1085LowerD2.lean erdos_1085_finite_prime_product f2(n) ≥ (n/8) · 2|S| for n ≥ 64 ∏ p∈S p
Erdos1085LowerD2.lean gaussBall_card_error ||B(N )| − πN | ≤ 32
√
N (N ≥ 1)
Erdos1085LowerD2.lean mertens_primesMod1 |
∑
p≤N,p≡1(4)
log p
p − 1 2 log N | ≤ 500
Erdos1085LowerD2.lean primesMod1_card_lower_bound π(N ; 4, 1) ≥ c1N/ log N (N ≥ N0)
Erdos1085LowerD2.lean erdos_1085.variants.lower_d2 ∃c > 0, ∀∞n, n1+c/ log log n < f2(n)
Erdos1085Lenz.lean erdos_1085_lower_d4_lenz_explicit fd(n) ≥ p−1 2p n2 − p 8 (d ≥ 4, p = ⌊d/2⌋)
Erdos1085Lenz.lean erdos_1085.variants.lower_d4_lenz ∃C ∈ R, ∀n, p−1 2p n2 − C ≤ fd(n)
Erdos1085Lenz.lean erdos_1085_d4_eight_div f4(n) ≥ n2/4 + n for 8 | n
Erdos1085Lenz.lean unitDistNum_16cell_exact unitDistNum(sqConfig 1) = 24
Erdos1085Lenz.lean erdos_1085_d4_16cell 24 ≤ f4(8)
Scope, open problems, and data availability. All 8 public declarations in Erdos1085Lenz.lean
and all 48 public declarations (plus 22 private helper lemmas) in Erdos1085LowerD2.lean are
completely unconditional. What remains open mathematically is determining the exact
asymptotic growth rate of f2(n) (now known to lie between n1+c [12, 13] and O(n4/3) [4]),
settling whether f3(n) = O(n4/3 log log n) (between Erdős’s [2] Ω(n4/3 log log n) lower bound
and Zahl’s [11] O(n295/197+ε) upper bound), and sharpening the leading constant of the n4/3
second-order term for odd d ≥ 5 [5] (whereas even d ≥ 4 was completely settled by Brass [7], van
Wamelen [8], and Swanepoel [10]). All source files (Erdos1085Lenz.lean, Erdos1085LowerD2.lean,
lean-toolchain, lakefile.toml, pinned lake-manifest.json, and LEAN_AXIOMS.txt) are archived
at https://github.com/BeaconLight-Research/beaconlight-lean4-preprints-2027 under
2027-05-erdos-1085-lenz/ (commit 83fc8af8d93df772aee0929e43ec7c97ebaadecf).
6

References
[1] P. Erdős, On sets of distances of n points, Amer. Math. Monthly 53 (1946), 248–250.
[2] P. Erdős, On sets of distances of n points in Euclidean space, Magyar Tud. Akad. Mat.
Kutató Int. Közl. 5 (1960), 165–169.
[3] P. Erdős, On some applications of graph theory to geometry, Canad. J. Math. 19 (1967),
968–971.
[4] J. Spencer, E. Szemerédi, and W. T. Trotter, Jr., Unit distances in the Euclidean plane, in
Graph Theory and Combinatorics (Cambridge, 1983), B. Bollobás (ed.), Academic Press,
London, 1984, pp. 293–303.
[5] P. Erdős and J. Pach, Variations on the theme of repeated distances, Combinatorica 10
(1990), 261–269.
[6] M. J. van Kreveld, New Results on Data Structures in Computational Geometry, Ph.D.
dissertation, Department of Computer Science, Utrecht University, Utrecht, 1992.
[7] P. Brass, On the maximum number of unit distances among n points in dimension four, in
Intuitive Geometry (Budapest, 1995), I. Bárány and K. Böröczky (eds.), Bolyai Soc. Math.
Stud. 6, János Bolyai Mathematical Society, Budapest, 1997, pp. 277–290.
[8] P. van Wamelen, The maximum number of unit distances among n points in dimension four,
Beiträge Algebra Geom. 40 (1999), no. 2, 475–477.
[9] P. Brass, W. Moser, and J. Pach, Research Problems in Discrete Geometry, Springer, New
York, 2005.
[10] K. J. Swanepoel, Unit distances and diameters in Euclidean spaces, Discrete Comput. Geom.
41 (2009), no. 1, 1–27.
[11] J. Zahl, Breaking the 3/2 barrier for unit distances in three dimensions, Int. Math. Res. Not.
IMRN 2019 (2019), no. 20, 6235–6284.
[12] W. Sawin, An explicit lower bound for the unit distance problem, arXiv:2605.20579 (May
2026).
[13] N. Alon, T. F. Bloom, W. T. Gowers, D. Litt, W. Sawin, A. Shankar, J. Tsimerman,
V. Wang, and M. Matchett Wood, Remarks on the disproof of the unit distance conjecture,
arXiv:2605.20695 (May 2026).
[14] Google DeepMind, Formal Conjectures (FormalConjectures/ErdosProblems/1085.lean),
https://github.com/google-deepmind/formal-conjectures.
[15] Google DeepMind Formal Conjectures, Erdős Problem 1085 formalization pull requests:
merged PR #8599 (upper_d4_erdos, PALOMAR-2026-11-28-000059, xccElephant/
erdos-lean-proofs, merged 2026-12-01), open PR #8347 (concurrent lower_d4_lenz), and
open PR #8123 (lower_d2 drift note),
https://github.com/google-deepmind/formal-conjectures/pull/8599.
7

[16] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, in
Automated Deduction – CADE 28, Lecture Notes in Comput. Sci. 12699, Springer, 2021,
pp. 625–635.
Version History
• v2.0 (December 2026∗): Corrected three literature statements (Erdős 1960 disproof of f3 ≪ n4/3, May
2026 disproof of Erdős #90, and Brass 1997 / Swanepoel 2009 resolution of even d ≥ 4), added missing
classical references and concurrent Lean formalizations, aligned the 32
√
N constant across prose and Lean
comments, added pinned lake-manifest.json and 56/56 #print axioms transcripts, and pinned artifacts to
commit 83fc8af8d93df772aee0929e43ec7c97ebaadecf.
• v1.0 (December 2026): Initial preprint release.
8
