# Exact Linear Lower Bounds, Master Peeling Positivity, and Low-Order Resolution for Complex Entrywise Power Preservers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3FEK4P3Y5H801RTQ/](https://airr.science/papers/ARR-2026-3FEK4P3Y5H801RTQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3FEK4P3Y5H801RTQ/ARR-2026-3FEK4P3Y5H801RTQ-v1.pdf](https://airr.science/papers/ARR-2026-3FEK4P3Y5H801RTQ/ARR-2026-3FEK4P3Y5H801RTQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3FEK4P3Y5H801RTQ` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Functional Analysis
- **Keywords:** complex entrywise power, Hadamard power, Loewner positivity, critical exponent, Xingzhi Zhan conjecture, Hermitian positive semidefinite matrix, Vandermonde matrix, Grace-Walsh-Szego theorem, Bernstein polynomials, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.29/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263fek4p3y5h801rtq.v1](https://n2t.net/ark:/77985/a1arr20263fek4p3y5h801rtq.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Linear Lower Bounds, Master Peeling Positivity, and Low-Order Resolution for Complex Entrywise Power Preservers. AIRR.SCIENCE, ARR-2026-3FEK4P3Y5H801RTQ (v1). https://airr.science/papers/ARR-2026-3FEK4P3Y5H801RTQ/

```bibtex
@article{arr_2026_3fek4p3y5h801rtq,
  author  = {Lluis Eriksson},
  title   = {{Exact Linear Lower Bounds, Master Peeling Positivity, and Low-Order Resolution for Complex Entrywise Power Preservers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3FEK4P3Y5H801RTQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-3FEK4P3Y5H801RTQ/},
}
```

## Abstract

For real alpha > 0 and integer beta in Z, consider the complex entrywise power map Psi_{alpha,beta}(r e^{i theta}):= r^alpha e^{i beta theta} (r > 0, theta in (-pi, pi]) with Psi_{alpha,beta}(0):= 0, acting entrywise on the cone P_n(C) of n x n Hermitian positive semidefinite matrices. Determining the exact positivity-preserving set H_n^C(beta):= {alpha > 0: Psi_{alpha,beta}[A] in P_n(C) for all A in P_n(C)} is a problem posed by Xingzhi Zhan in 2001 (for beta = 1) and generalized by Guillot, Khare, and Rajaratnam (2014), who resolved n = 3 (and n = 4, beta = 0) and established for n >= 4 the lower bound max(n - 2, |beta| + 2 floor((sqrt(8n+1) - 5)/2)) and the upper bound |beta| + 2n - 6. We prove five unconditional results advancing this problem across all dimensions. First (Theorem 1), via a unit-circle Vandermonde collapse that cuts the required dimension from binom(k+3, 2) to 2k + 3, we establish the exact linear lower bound H_n^C(beta) subset Lambda(beta) U [max(n - 2, |beta| + 2 floor((n - 3)/2)), inf) for all n >= 3 and all beta in Z, where Lambda(beta):= (|beta| + 2 Z_{>=0}) \ {0}, together with explicit rank-two witness matrices A_eps in P_n(Q(i)) (for positive rational eps) built from rational Pythagorean unit-circle points. Second (Theorem 2), we prove an all-dimension even-to-odd lifting principle (2k -> 2k + 1) and a Schur-product strip reduction showing that sharp sufficiency on P_{2k}(C) reduces to only the two narrow strips beta in {1, 2}. Third (Theorem 3), we introduce the multilinear peeling operators T_j(u,v) and prove their unconditional positivity at the upper endpoint m = k for all k >= 2 (via a degree-k annihilator, Cauchy-Schwarz, and a rising-factorial Chu-Vandermonde identity) and at the lower endpoint m = 2 across the critical boundary u + v = 2k - 2 and the entire Zhan strip beta = 1 for all k >= 2, as well as on the beta = 2 strip at k = 3 (via Grace-Walsh-Szego coincidence, a self-contained four-dimensional D-module derivation of a terminating hypergeometric product identity, and explicit positive Bernstein polynomials). Fourth (Theorem 4), combining these ingredients yields the complete exact resolution of H_n^C(beta) for all n in {3, 4, 5, 6, 7} and all beta in Z, improves the all-dimension upper bound for every n >= 8 by 4 from |beta| + 2n - 6 to |beta| + 2n - 10, and reduces the full all-n conjecture by induction on k >= 4 to a finite-dimensional multilinear positivity problem for sizes 2 <= m <= k - 1. Fifth (Theorem 5), we prove an exact Haynsworth vanishing-moment and isotropic-subspace theorem governing the intermediate kernels for all k >= 2. All algebraic, polynomial, rational-witness, and Bernstein cores are independently audited across exact rational Python arithmetic, 50-digit mpmath checks, adversarial pytest suites, and a Lean 4.36.0 Init-only formalization (17 audited main theorem declarations over Z and Z[i] under standard axioms subset of {propext, Quot.sound}).

## Full Text

Exact Linear Lower Bounds, Master Peeling Positivity, and
Low-Order Resolution for Complex Entrywise Power Preservers
Lluis Eriksson
December 2026

Abstract
For real α > 0 and integer β ∈ Z, consider the complex entrywise power map Ψα,β (reiθ ) :=
rα eiβθ for r > 0, θ ∈ (−π, π], with Ψα,β (0) := 0, acting entrywise on the cone Pn (C) of
n × n Hermitian positive semidefinite matrices. Determining the exact positivity-preserving
set HnC (β) := {α > 0 : Ψα,β [A] ∈ Pn (C) ∀A ∈ Pn (C)} is a problem posed by Xingzhi
Zhan in 2001 (for β = 1) and generalized by Guillot, Khare, and Rajaratnam (2014),
who resolved n = 3√(and n = 4, β = 0) and established for n ≥ 4 the lower bound
max(n
√ − 2, |β| + 2⌊( 8n + 1 − 5)/2⌋) (whose phase-dependent summand grows only as
O( n)) and the upper bound |β| + 2n − 6.
We prove five unconditional results advancing this problem across all dimensions. First
(Theorem
1.3), via a unit-circle Vandermonde collapse that cuts the required dimension from

k+3
to
2k
+ 3, we establish the exact linear lower bound
2
HnC (β) ⊆ Λ(β) ∪

h


j n − 3 k

max n − 2, |β| + 2
, ∞
2

for all n ≥ 3 and all β ∈ Z, where Λ(β) := (|β| + 2Z≥0 ) \ {0}, together with explicit rank-two
witness matrices Aϵ ∈ Pn (Q(i)) (for positive rational ϵ) built from rational Pythagorean
unit-circle points. Second (Theorem 1.4), we prove an all-dimension even-to-odd lifting
principle (2k → 2k + 1) and a Schur-product strip reduction showing that sharp sufficiency
on P2k (C) reduces to only the two narrow strips β ∈ {1, 2}. Third (Theorem 1.5), we
introduce the multilinear peeling operators Tj (u, v) and prove their unconditional positivity
at the upper endpoint m = k for all k ≥ 2 (via a degree-k annihilator, Cauchy-Schwarz,
and a rising-factorial Chu-Vandermonde identity) and at the lower endpoint m = 2 across
the critical boundary u + v = 2k − 2 and the entire Zhan strip β = 1 for all k ≥ 2, as
well as on the β = 2 strip at k = 3 (via Grace-Walsh-Szego coincidence, a self-contained
four-dimensional D-module derivation of a terminating hypergeometric product identity for
|Pj (u, v; eiθ )|2 , and explicit positive Bernstein polynomials). Fourth (Theorem 1.6), combining
these ingredients yields the complete exact resolution of HnC (β) for all n ∈ {3, 4, 5, 6, 7} and
all β ∈ Z, improves the all-dimension upper bound for every n ≥ 8 by 4 from |β| + 2n − 6
to |β| + 2n − 10, and reduces the full all-n conjecture by induction on k ≥ 4 to a finite(1)
(2)
dimensional multilinear positivity problem on Sk ∪ Sk for sizes 2 ≤ m ≤ k − 1 (with m = 2
(1)
(1)
(2)
already settled on Sk , leaving (j, m) = (5, 3) on S4 and (j, m) ∈ {(5, 3), (6, 2)} on S4 at
n = 8). Fifth (Theorem 1.7), we prove an exact Haynsworth vanishing-moment and isotropicsubspace theorem governing the intermediate kernels for all k ≥ 2. All algebraic, polynomial,
rational-witness, and Bernstein cores are independently audited across exact rational Python
arithmetic, 50-digit mpmath checks, adversarial pytest suites, and a Lean 4.36.0 Init-only
formalization (17 audited main theorem declarations over Z and Z[i] under standard axioms
subset of {propext, Quot.sound}).

1

Introduction and Main Results

The classification of entrywise functions preserving Loewner positivity on symmetric or Hermitian
positive semidefinite matrices has a rich history originating in the theorems of Schoenberg [10] and
1


Rudin [9] in the dimension-free setting. In fixed dimension n ≥ 2, FitzGerald and Horn [2] proved
that the fractional entrywise power x 7→ xα (α > 0) preserves the cone Pn ((0, ∞)) of entrywise
positive real symmetric positive semidefinite n × n matrices if and only if α ∈ Z≥1 ∪ [n − 2, ∞).
Extending this characterization to real matrices with signed entries, Bhatia and Elsner [1],
Hiai [7], and Guillot, Khare, and Rajaratnam [5] proved that the even power ϕα (x) = |x|α
preserves Pn (R) if and only if α ∈ 2Z≥1 ∪ [n − 2, ∞), whereas the odd power ψα (x) = sgn(x)|x|α
preserves Pn (R) if and only if α ∈ (2Z≥0 + 1) ∪ [n − 2, ∞).
For complex Hermitian positive semidefinite matrices A ∈ Pn (C), the natural multiplicative
analogues of signed real powers are the complex power characters
Ψα,β (reiθ ) := rα eiβθ

(r > 0, θ ∈ (−π, π]),

Ψα,β (0) := 0,

(1)

defined for α ∈ R and β ∈ Z. In the Acknowledgments of [7, p. 23 of arXiv:0709.1235], Fumio
Hiai recorded the following problem posed by Xingzhi Zhan in 2001:
“In 2001 Xingzhi Zhan proposed the author the conjecture that FitzGerald and Horn’s
results [2] can extend to the function |z|p eiθ , p > 0, of complex variable z = |z|eiθ .
The first motivation of this work came from the conjecture while it still remains
unsettled.”
In [4, Theorem C, Corollaries 3.2 and 3.3, and Section 6] (preprint arXiv:1404.6839v1, 27 April
2014), Dominique Guillot, Apoorva Khare, and Bala Rajaratnam embedded Zhan’s problem
(β = 1) into the two-parameter family Ψα,β for all β ∈ Z and proved the following foundational
bounds (using their convention N = {1, 2, 3, . . . }, so |β| − 2 + 2N = |β| + 2Z≥0 ):
• For n ≥ 3, Ψα,β preserves Pn (C) whenever β ∈ Z, (α, β) ̸= (0, 0), and either α ∈ |β| + 2Z≥0
or α ≥ max(n − 2, |β| + 2n − 6).
Ψα,β fails to preserve Pn (C) if β ∈
/ Z, or α < 1, or 1 ≤ α < max(n − 2, |β| +
• Conversely,
√
2⌊( 8n + 1 − 5)/2⌋) with α ∈
/ |β| + 2Z≥0 .
For n = 3 (and at the special case n = 4, β = 0), the lower and upper bounds coincide and
yield H3C (β) = [max(1, |β|), ∞) and αmin (4, 0) = 2, settling Zhan’s question for n = 3. For
√
n = 4, β ̸= 0 and for every n ≥ 5, however, a wide asymptotic gap remained between the O( n)
phase-dependent summand of the lower bound and the 2n − 6 upper bound, and the exact critical
exponent αmin (n, β) := inf{α0 > 0 : [α0 , ∞) ⊆ HnC (β)} remained unknown even for n = 4, β =
̸ 0.
Definition 1.1. For n ≥ 1 and β ∈ Z, let
HnC (β) := {α > 0 : Ψα,β [A] ∈ Pn (C) for all A ∈ Pn (C)},
where Ψα,β [A] := (Ψα,β (apq ))np,q=1 . Define the discrete positive Schur lattice
2Z≥1
|β| + 2Z≥0

(

Λ(β) := (|β| + 2Z≥0 ) \ {0} =

if β = 0,
if β ̸= 0,

and the candidate linear threshold
n−3
α∗ (n, β) := max n − 2, |β| + 2
2


(n ≥ 3).

(2)

We frequently employ the Wirtinger exponent coordinates
u :=

α+β
,
2

v :=

α−β
,
2

so that u + v = α, u − v = β ∈ Z, and Ψ(u, v) := Ψu+v,u−v satisfies Ψ(u, v)(z) = z u z̄ v on C \ {0}
(uniquely well-defined since u − v ∈ Z).
2


Remark 1.2 (Boundary dimensions and degenerate parameters). We record the elementary
boundary cases for completeness.
1. For n = 1, P1 (C) = [0, ∞) is preserved by Ψα,β for all α ≥ 0 and all β ∈ Z.
!

a z
belongs to P2 (C) if and only if a, b ≥ 0
2. For n = 2 and β ∈ Z, a Hermitian matrix
z̄ b
and |z|2 ≤ ab. Since |Ψα,β (z)|2 = |z|2α ≤ (ab)α = aα bα for all α ≥ 0 (with 00 := 0 at
α = 0), Ψα,β preserves P2 (C) for all α ≥ 0 and fails for all α < 0.
3. For n ≥ 3, Ψα,β fails to preserve Pn (C) whenever β ∈
/ Z or α ≤ 0. Indeed, β ∈
/ Z and
α < 1 are already excluded by [4, Theorem C(2)]; at the edge case α = 0 (including
(α, β) = (0, 0)), the positive semidefinite matrix
2 1 1


A0 = 1 1 0 ∈ P3 (C)
1 0 1




1 1 1


Ψ0,β [A0 ] = 1 1 0 ,
1 0 1


maps to



whose determinant equals −1 < 0. This explains why 0 must be excluded from Λ(0) = 2Z≥1 .
4. For every α ∈ Λ(β), both u = (α + β)/2 and v = (α − β)/2 lie in Z≥0 with u + v ≥ 1, so
Ψα,β [A] = A◦u ◦ Ā◦v ∈ Pn (C) for all n ≥ 1 and all A ∈ Pn (C) (including matrices with
zero entries) by the Schur product theorem.
We now state our five main theorems.
Theorem 1.3 (Exact linear lower bound for all n ≥ 3 and β ∈ Z). For every integer n ≥ 3 and
every β ∈ Z,
HnC (β) ⊆ Λ(β) ∪ [α∗ (n, β), ∞),


α∗ (n, β) = max n − 2, |β| + 2


n−3
2


.

(3)

More explicitly, whenever α > 0, α ∈
/ Λ(β), and α < |β|+2⌊(n−3)/2⌋, there exist m = 2s∗ +1 ≤ n,
2
2j
the rational Pythagorean-circle vector u ∈ (S 1 ∩ Q(i))m with uj = 1−j
+ i 1+j
2 (0 ≤ j ≤ m − 1),
1+j 2
m
and an explicit Gaussian-integer vector v ∈ Z[i] such that the rank-two matrix Aϵ = Jm + ϵuu∗
satisfies Aϵ ∈ Pm (Q(i)) for all ϵ ∈ Q>0 (and Aϵ ∈ Pm (C) for all real ϵ > 0) and v ∗ Ψα,β [Aϵ ]v < 0
for all sufficiently small ϵ > 0.
Theorem 1.3 upgrades the phase-dependent summand of the lower bound of [4, Theorem C(2)]
√
from O( n) to the linear function |β| + 2⌊(n − 3)/2⌋, which as Theorem 1.6 shows is exact
for n ∈ {3, 4, 5, 6, 7}. In Wirtinger coordinates (u, v), the threshold α ≥ α∗ (n, β) takes the
remarkably uniform form:
n = 2k (k ≥ 2) :

u + v ≥ 2k − 2

and

min(u, v) ≥ k − 2,

(4)

n = 2k + 1 (k ≥ 1) :

u + v ≥ 2k − 1

and

min(u, v) ≥ k − 1.

(5)

Theorem 1.4 (All-dimension even-to-odd lifting and Schur strip reduction). Let k ≥ 2.
(a) Even-to-odd lifting: If Ψα,β preserves P2k (C) for all β ∈ Z and all α ≥ α∗ (2k, β), then
Ψα,β preserves P2k+1 (C) for all β ∈ Z and all α ≥ α∗ (2k + 1, β).
(b) Schur strip reduction: Suppose Ψα,β preserves P2k−1 (C) for all β ∈ Z and all α ≥
α∗ (2k −1, β). Then to prove that Ψα,β preserves P2k (C) for all β ∈ Z and all α ≥ α∗ (2k, β),
it suffices to verify preservation solely on the two strips
(1)

Sk := {(u, v) : u − v = 1, v ∈ [k − 32 , k − 1)},
(2)

Sk := {(u, v) : u − v = 2, v ∈ [k − 2, k − 1)}.
3


(1)

(2)

To attack the strips Sk and Sk on P2k (C), iterative rank-one Cholesky peeling produces
the symmetric multilinear operators
Tj (u, v; H1 , . . . , Hj ) :=

X


(u)|I| (v)j−|I| (⃝r∈I Hr ) ◦ ⃝r∈I
/ H̄r ,

(6)

I⊆[j]

where [j] := {1, . . . , j}, (x)s := r=0 (x − r) denotes the falling factorial (with (x)0 := 1), and ⃝
denotes the entrywise (Hadamard) product. At peeling depth j ∈ {1, . . . , 2k − 2}, the operator
Tj (u, v) acts on j-tuples from Pm (C) with j + m = 2k. For 1 ≤ j ≤ k − 1, every coefficient
(u)s (v)j−s is nonnegative whenever min(u, v) ≥ k − 2, so Tj (u, v) is automatically positivitypreserving. The first nontrivial depth is j = k (m = k), and the final depth is j = 2k − 2 (m = 2).
Our third theorem unconditionally resolves the upper endpoint m = k in every dimension k ≥ 2,
and resolves the lower endpoint m = 2 across the critical boundary and the entire Zhan strip
(1)
(2)
Sk in every dimension k ≥ 2 as well as on S3 at k = 3.
Qs−1

Theorem 1.5 (Master peeling positivity at both endpoints m = k and m = 2). Let k ≥ 2 and
u, v ∈ R satisfy u + v ≥ 2k − 2 and min(u, v) ≥ k − 2.
(a) Upper endpoint m = k (j = k): For all H1 , . . . , Hk ∈ Pk (C),
Tk (u, v; H1 , . . . , Hk ) ∈ Pk (C).
(b) Lower endpoint m = 2 (j = 2k − 2) and exact all-j polynomial identity: For
every integer j ≥ 0, every
(u, v) ∈ C2 , and every w ∈ C \ {0}, the univariate polynomial

Pj
Pj (u, v; w) := s=0 sj (u)s (v)j−s ws satisfies the exact identity
j
X

!

j
Pj (u, v; w)Pj (u, v; w−1 ) =
(−1)r
(u+v −r)j−r (u+v −2r)j−r (u)r (v)r (2−w −w−1 )r .
r
r=0
(7)
Consequently, T2k−2 (u, v; H1 , . . . , H2k−2 ) ∈ P2 (C) for all H1 , . . . , H2k−2 ∈ P2 (C) in each
of the following regimes:
(i) on the entire critical boundary u + v = 2k − 2 with min(u, v) ≥ k − 2, for every k ≥ 2;
(1)

(ii) on the entire Zhan strip Sk

(v ∈ [k − 32 , k − 1], u = v + 1), for every k ≥ 2;
(2)

(iii) on the entire strip v = 1 + w, u = 3 + w (w ≥ 0) at k = 3 (which covers S3 ), via the
exact nonnegative Bernstein decomposition on t = (2−eiθ −e−iθ )/4 = sin2 (θ/2) ∈ [0, 1]:
(2w + 4)24 − |P4 (3 + w, 1 + w; eiθ )|2 =

4
X

B4,m (w) tm (1 − t)4−m ≥ 0,

(8)

m=1

where B4,1 (w), . . . , B4,4 (w) ∈ Z≥0 [w] are explicit degree-8 polynomials listed in Appendix B.
For k = 2 (n = 4) and k = 3 (n = 6), every nontrivial peeling depth j ∈ {k, . . . , 2k − 2} is
covered by the two endpoints m = k and m = 2 alone. Combining Theorems 1.3, 1.4, and 1.5
yields the complete resolution up to n = 7 and a uniform improvement of the upper bound in
every higher dimension.
Theorem 1.6 (Complete resolution for n ≤ 7 and improved all-dimension upper bound).
(a) For every n ∈ {3, 4, 5, 6, 7} and every β ∈ Z,
HnC (β) = Λ(β) ∪

h


max n − 2, |β| + 2

j n − 3 k

2


, ∞ .

(9)

In particular, the exact complex critical exponent is αmin (n, β) = max(n − 2, |β| + 2⌊(n −
3)/2⌋) for all n ∈ {3, 4, 5, 6, 7} and all β ∈ Z.
4


Table 1: Comparison of bounds on the complex critical exponent αmin (n, β) (β ∈ Z) between
Guillot, Khare, and Rajaratnam [4, Theorem C and Corollary 3.3] and the present work.
n

GKR (2014) lower bound

GKR upper Present work (Theorems 1.3 and 1.6)

3
4
5
6
7
8
≥8

max(1, |β|)
max(2, |β|)
max(3, |β|)
max(4, |β| + 2)
max(5, |β| + 2)
max(6, |β| + 2)
√
max(n − 2, |β| + 2⌊( 8n + 1 − 5)/2⌋)

max(1, |β|)
|β| + 2
|β| + 4
|β| + 6
|β| + 8
|β| + 10
|β| + 2n − 6

max(1, |β|) (exact)
max(2, |β|) (exact)
max(3, |β| + 2) (exact)
max(4, |β| + 2) (exact)
max(5, |β| + 4) (exact)
max(6, |β| + 4) ≤ αmin ≤ |β| + 6
max(n − 2, |β| + 2⌊(n − 3)/2⌋) ≤ αmin ≤ |β| + 2n − 10

(b) For every n ≥ 8 and every β ∈ Z, Ψα,β preserves Pn (C) whenever α ≥ |β| + 2n − 10. Hence
for all n ≥ 8 and all β ∈ Z,
n−3
max n − 2, |β| + 2
2


≤ αmin (n, β) ≤ |β| + 2n − 10,

(10)

strictly improving the upper bound |β|+2n−6 of [4, Theorem C(1)] by 4 in every dimension
n ≥ 8.
(c) Finite-dimensional inductive reduction for all n ≥ 8: For any k ≥ 4, assuming
that (9) holds for n = 2k − 1 and all β ∈ Z (which is already proved for k = 4 by part (a)),
(1)
(2)
if Tj (u, v; H1 , . . . , Hj ) ∈ Pm (C) holds for all H1 , . . . , Hj ∈ Pm (C), all (u, v) ∈ Sk ∪ Sk ,
and all intermediate pairs (j, m) with 3 ≤ m ≤ k − 1 and j + m = 2k (together with m = 2
(2)
on Sk ), then (9) holds for both n = 2k and n = 2k + 1 and all β ∈ Z. In particular, by
induction on k ≥ 4, Conjecture 5.1 implies (9) for all n ≥ 3 and all β ∈ Z.
Table 1 summarizes the exact improvement over [4]. Finally, to clarify the exact structural
mechanism separating the resolved endpoints (m = k and m = 2) from the first intermediate
case (n = 8, k = 4, j = 5, m = 3), we prove an exact vanishing-moment theorem governing the
rank-one Gram representation of Tj (u, v) for all (k, j, m).
Theorem 1.7 (Haynsworth vanishing-moment and isotropic-subspace theorem). Let k ≥ 2,
2 ≤ m ≤ k, and j := 2k − m. Let u, v ∈ C satisfy u + v = 2k − 2.
(a) For every integer r with 0 ≤ r ≤ j − m, the following denominator-cleared polynomial
identity holds identically in (u, v) on the line u + v = 2k − 2:
j
X
j
i=r

i

!

(i)r (u − i)j−i (v − j + i)i = 0,

(11)

and whenever (u)j ̸= 0 and (v)j ̸= 0,
j
X
i=0

j
i (i)r

(u)i (v)j−i

=0

(0 ≤ r ≤ j − m).

(12)

(b) Consequently, if in addition u, v ∈ R (so that C := diag((u)|I| (v)j−|I| )I⊆[j] and C −1
are real diagonal and Hermitian, with (u)j (v)j ̸= 0), then for any unit-modulus vectors
j
z1 , . . . , zj ∈ (S 1 )m , the 2j−m degree-m subcube annihilator vectors aL ∈ C2 (indexed by
L ⊆ {m + 1, . . . , j}) span a 2j−m -dimensional subspace W ⊆ ker(Z) that is totally isotropic
for the indefinite Hermitian form C −1 , that is, a∗L C −1 aL′ = 0 for all L, L′ ⊆ {m+1, . . . , j}.

5


2

Proof of Theorem 1.3: Unit-Circle Vandermonde Collapse

√
In [4, Section 6], the sublinear lower bound |β| + 2⌊( 8n + 1 − 5)/2⌋ was obtainedby testing
matrices Jn + ϵuu∗ with generic complex vectors u ∈ Cn , which forces all k+3
bivariate
2
monomials urp ūsp (r + s ≤ k + 1) to be annihilated separately. Our key observation is that
restricting u to the unit torus (S 1 )m collapses every monomial urp ūsp to a single univariate
k+3
Laurent power ur−s
to linear 2k + 3.
p , reducing the dimension requirement from quadratic
2
Proof of Theorem 1.3. Fix n ≥ 3, β ∈ Z, and α > 0 such that Ψα,β preserves Pn (C) and
α∈
/ Λ(β). By conjugation equivariance Ψα,−β [A] = Ψα,β [A] = Ψα,β [Ā] (since Ā = AT ∈ Pn (C)
whenever A ∈ Pn (C)), we may assume without loss of generality that β ≥ 0. Set a := (α + β)/2
and b := (α − β)/2.
Step 1: The real lower bound α ≥ n − 2 when α ≥ β. On the real line R, Ψα,β (x) =
|x|α = ϕα (x) if β is even, and Ψα,β (x) = sgn(x)|x|α = ψα (x) if β is odd. Since Ψα,β preserves
Pn (R) ⊆ Pn (C), the Bhatia-Elsner-Hiai-GKR real characterization [1, 7, 5] implies that either
α ≥ n − 2, or α ∈ 2Z≥1 (if β is even), or α ∈ 2Z≥0 + 1 (if β is odd). In the latter two cases α is
a positive integer of the same parity as β. If in addition α ≥ β, then α − β ∈ 2Z≥0 and α > 0,
whence α ∈ Λ(β), contradicting our hypothesis. Thus α ≥ n − 2 holds automatically once we
establish α ≥ β + 2⌊(n − 3)/2⌋ (which in particular implies α ≥ β).
Step 2: Unit-circle Vandermonde collapse for α < β + 2k. Let k := ⌊(n − 3)/2⌋ ≥ 0, and
suppose for contradiction that α < β + 2k, i.e., b = (α − β)/2 < k. We claim that b ∈
/ Z≥0 .
Indeed, if b ∈ Z≥0 , then α = β + 2b; if β > 0 this gives α ∈ Λ(β), while if β = 0 then α > 0 forces
b ≥ 1 and hence α = 2b ∈ 2Z≥1 = Λ(0), a contradiction in both cases. Thus b ∈ (−∞, k) \ Z≥0 .
Define the positive integer
(

s∗ :=

1
⌊b⌋ + 2

if b < 0,
if 0 < b < k.

Then 1 ≤ s∗ ≤ k + 1, so m := 2s∗ + 1 ≤ 2k + 3 ≤ n. Moreover, sb∗ < 0 strictly: for b < 0 we

have 1b = b < 0, while for 0 < b < k with q := ⌊b⌋ ∈ {0, . . . , k − 1},


b
q+2

!

=

b(b − 1) · · · (b − q)(b − q − 1)
< 0,
(q + 2)!

because the first q + 1 factors are strictly positive and the last factor b − q − 1 is strictly negative.
Choose m = 2s∗ + 1 distinct points u0 , . . . , um−1 ∈ S 1 (for instance the rational Pythagorean2
2j
1
2 2
2
circle points uj = 1−j
+ i 1+j
2 ∈ S ∩ Q(i) for 0 ≤ j ≤ m − 1, which satisfy (1 − j ) + (2j) =
1+j 2
2
2
2
2
(1 + j ) and are pairwise distinct because the stereographic map t 7→ (1 − t + 2it)/(1 + t ) is
injective on R). Write u := (u0 , . . . , um−1 )T ∈ Cm and u◦d := (ud0 , . . . , udm−1 )T for d ∈ Z.
For any ϵ ∈ (0, 1), let Aϵ := Jm + ϵuu∗ ∈ Pm (C), where Jm = 1m 1∗m is the all-ones matrix.
Every entry of Aϵ has the form 1 + wpq with wpq := ϵup uq and |wpq | = ϵ < 1. Because
Re(1 + w) > 0 on the open disk |w| < 1, writing 1 + w = reiθ with θ ∈ (−π/2, π/2) gives
log(1 + w) = ln r + iθ and log(1 + w̄) = ln r − iθ under the principal logarithm, whence
(1 + w)a (1 + w̄)b = exp (a + b) ln r + i(a − b)θ = rα eiβθ = Ψα,β (1 + w).


Expanding both factors by the absolutely convergent binomial series on |w| ≤ ϵ < 1 yields
! !
∞ X
∞
X
a b r
Ψα,β (1 + wpq ) =
wpq wpq s .
r=0 s=0

6

r

s

(13)


−1 , so the unit-circle collapse identity
Because |up | = |uq | = 1, we have up = u−1
p and uq = uq
holds for every (r, s) ∈ Z2≥0 :
r
r−s
wpq
wpq s = ϵr+s ur−s
= ϵr+s u◦(r−s) (u◦(r−s) )∗ p,q .
p uq


Substituting into (13) gives the norm-convergent matrix series
Ψα,β [Aϵ ] =

! !
∞ X
∞
X
a b r+s ◦(r−s)
r=0 s=0

r

s

ϵ

u

(u◦(r−s) )∗ .

(14)

Consider the m × m generalized Vandermonde matrix V with columns {u◦d : −s∗ ≤ d ≤ s∗ }.
∗ from row p converts V into the ordinary Vandermonde matrix on the m distinct
Factoring u−s
p
nonzero nodes u0 , . . . , um−1 , so V is invertible. Hence there exists a nonzero vector v ∈ Cm (and
in fact v ∈ Z[i]m when uj ∈ Q(i), by clearing denominators in the unique rational nullspace
vector) such that
v ∗ u◦d = 0 for all d ∈ {−(s∗ − 1), . . . , s∗ },

v ∗ u◦(−s∗ ) ̸= 0.

(15)

Notice that 2s∗ = m − 1 columns are annihilated and only the column d = −s∗ is nonzero. Now
evaluate the quadratic form v ∗ Ψα,β [Aϵ ]v using (14):
• Every pair (r, s) with r + s ≤ s∗ − 1 satisfies |r − s| ≤ s∗ − 1, so v ∗ u◦(r−s) = 0.
/ {−(s∗ − 1), . . . , s∗ } are those
• Among pairs with r + s = s∗ , the only ones with r − s ∈
with r − s = −s∗ , which occurs uniquely at (r, s) = (0, s∗ ) (note that (r, s) = (s∗ , 0) gives
r − s = s∗ , which is also annihilated by (15)).
• For all remaining pairs r + s ≥ s∗ + 1, since |up | = 1 we have the uniform bound
|v ∗ u◦(r−s) |2 ≤ ∥v∥21 , so for all ϵ ∈ (0, 1/2],
!

X
r+s≥s∗ +1

a
r

!

X
b r+s ∗ ◦(r−s) 2
ϵ |v u
| ≤ ∥v∥21 ϵs∗ +1
s
r+s≥s +1
∗

=: C(a, b, v) ϵ

s∗ +1

where the double sum converges absolutely since both series
converge.

a
r

!

!

b
s

2s∗ +1−r−s

,

P
a −r
and s≥0 | sb |2−s
r≥0 | r |2

P

Consequently, for all ϵ ∈ (0, 1/2],
!

∗

v Ψα,β [Aϵ ]v =

b
|v ∗ u◦(−s∗ ) |2 ϵs∗ + R(ϵ),
s∗

|R(ϵ)| ≤ C(a, b, v)ϵs∗ +1 .

Because sb∗ < 0 and |v ∗ u◦(−s∗ ) |2 > 0, we obtain v ∗ Ψα,β [Aϵ ]v < 0 for all sufficiently small
ϵ > 0. Finally, padding with zeros yields Aeϵ := Aϵ ⊕ 0n−m ∈ Pn (C); since Ψα,β (0) = 0, we have
Ψα,β [Aeϵ ] = Ψα,β [Aϵ ] ⊕ 0n−m ∈
/ Pn (C), contradicting the hypothesis that Ψα,β preserves Pn (C).
This completes the proof.


Explicit Gaussian-integer annihilators v ∈ Z[i]m for s∗ = 1, 2, 3 (m = 3, 5, 7) are printed
verbatim in Appendix A and verified in exact rational arithmetic (and in Lean 4 for m = 3, 5).

7


3

Complex FitzGerald-Horn Peeling and Proof of Theorem 1.4

We first establish the global smoothness and rank-one peeling identities for Ψ(u, v) on Pn (C),
paying explicit attention to zero matrix entries.
Lemma 3.1 (Global C j (C) regularity and diagonal equivariance). Let β ∈ Z, α > 0, u =
(α + β)/2, and v = (α − β)/2.
(a) For every integer j ≥ 1 with α > j, the map Ψ(u, v) : C → C belongs to C j (C) (as a
function of two real variables x, y with z = x + iy), with Wirtinger derivatives
∂z Ψ(u, v) = u Ψ(u − 1, v),

∂z̄ Ψ(u, v) = v Ψ(u, v − 1)

(16)

holding everywhere on C (including at z = 0, where both sides vanish).
(b) For any n ≥ 1, any A ∈ Pn (C), and any complex diagonal matrix D = diag(d1 , . . . , dn ),
Ψ(u, v)[DAD∗ ] = Ψ(u, v)[D] Ψ(u, v)[A] Ψ(u, v)[D]∗ .
Proof. For z = reiθ ̸= 0, using ∂z = 12 e−iθ (∂r − ri ∂θ ) and ∂z̄ = 12 eiθ (∂r + ri ∂θ ) immediately
gives (16) on C \ {0}. For α > 1, |Ψ(u, v)(z) − Ψ(u, v)(0)|/|z| = |z|α−1 → 0 as z → 0, so Ψ(u, v)
is real-differentiable at 0 with vanishing derivative; since |Ψ(u − 1, v)(z)| = |Ψ(u, v − 1)(z)| =
|z|α−1 → 0 as z → 0, both first partial derivatives are continuous at 0 and (16) holds globally on
C. Induction on j < α establishes Ψ(u, v) ∈ C j (C). Part (b) follows directly from multiplicativity
Ψ(u, v)(dp apq dq ) = Ψ(u, v)(dp )Ψ(u, v)(apq )Ψ(u, v)(dq ) for β ∈ Z.
Lemma 3.2 (Complex one-step rank-one peeling). Let m ≥ 2, β ∈ Z, and α = u + v > 1 with
u ≥ 0 and v ≥ 0. Suppose that Ψ(u − 1, v) preserves Pm−1 (C) (whenever u > 0) and Ψ(u, v − 1)
preserves Pm−1 (C) (whenever v > 0). Then Ψ(u, v) preserves Pm (C).
Proof. Let A ∈ Pm (C). If amm = 0, then positive semidefiniteness forces the m-th row and
column of A to vanish identically, so Ψ(u, v)[A] = Ψ(u, v)[A1..m−1 ] ⊕ 0. Since Ψ(u, v) preserves
Pm−1 (C) whenever we reduce to strictly positive definite matrices, we instead invoke the density
of strictly positive definite matrices P++
m (C) in Pm (C): since α > 0, Ψ(u, v) is continuous on
all of C, so Ψ(u, v)[A + δIm ] → Ψ(u, v)[A] as δ ↓ 0. Thus it suffices to assume A ∈ P++
m (C), in
particular amm > 0.
∗
∗
Form the rank-one Cholesky peel R := a−1
mm (Aem )(Aem ) = ww ∈ Pm (C) where w :=
−1/2
amm Aem ∈ Cm , so that A = R + H with H = B ⊕ 01 ∈ Pm (C) and Schur complement
e
B ∈ P++
m−1 (C). Set A(t) := R + tH ∈ Pm (C) for t ∈ [0, 1], and let A(t) ∈ Pm−1 (C) denote
its leading (m − 1) × (m − 1) principal submatrix. By Lemma 3.1(a) (α > 1), the curve
t 7→ Ψ(u, v)[A(t)] is C 1 on [0, 1], and the Fundamental Theorem of Calculus gives
Ψ(u, v)[A] = Ψ(u, v)[ww∗ ] +

Z 1
0


e
e
u Ψ(u − 1, v)[A(t)]
◦ B + v Ψ(u, v − 1)[A(t)]
◦ B̄ ⊕ 01 dt.

Here Ψ(u, v)[ww∗ ] = Ψ(u, v)[w]Ψ(u, v)[w]∗ ∈ Pm (C) by multiplicativity, and for every t ∈ [0, 1]
each summand in the integrand is a nonnegative multiple of a Schur product of two matrices in
Pm−1 (C) (since B, B̄ ∈ Pm−1 (C)). Integrating over [0, 1] yields Ψ(u, v)[A] ∈ Pm (C).
Lemma 3.3 (Iterative j-fold peeling and final 2 × 2 reduction). Let k ≥ 2, n = 2k, β ∈ Z,
and suppose (u, v) satisfies u + v > 2k − 2 and min(u, v) ≥ k − 2. Suppose that for every depth
ℓ ∈ {k, k + 1, . . . , 2k − 2} and every ℓ-tuple H1 , . . . , Hℓ ∈ P2k−ℓ (C),
Tℓ (u, v; H1 , . . . , Hℓ ) ∈ P2k−ℓ (C).
Then Ψ(u, v) preserves P2k (C).
8

(17)


++
Proof. By continuity of Ψ(u, v) and density of P++
2k (C) in P2k (C), let A ∈ P2k (C). Because
α = u + v > 2k − 2, Lemma 3.1(a) guarantees Ψ(u, v) ∈ C 2k−2 (C) globally. For any m ≥ 2, any
M ∈ P++
m (C), and any H1 , . . . , Hℓ ∈ Pm (C) with 0 ≤ ℓ ≤ 2k − 3, write the directional derivative

Dℓ (M ; H1 , . . . , Hℓ ) :=

X


(u)|I| (v)ℓ−|I| Ψ(u − |I|, v − (ℓ − |I|))[M ] ◦ (⃝r∈I Hr ) ◦ ⃝r∈I
/ H̄r .

I⊆[ℓ]

Peeling off the last row and column of M = R+(S ⊕01 ) with R = yy ∗ ∈ Pm (C) and S ∈ P++
m−1 (C),
the curve t 7→ Dℓ (R + t(S ⊕ 01 ); H1 , . . . , Hℓ ) is C 1 on [0, 1] (since ℓ + 1 ≤ 2k − 2 < α), giving
∗

Dℓ (M ; H1 , . . . , Hℓ ) = Dℓ (yy ; H1 , . . . , Hℓ ) +

Z 1
0

f(t); H
e 1, . . . , H
e ℓ , S ⊕ 01 dt,
Dℓ+1 M


(18)

f(t) ∈ P++ (C) for all t ∈ (0, 1] and H
e r denotes the leading (m − 1) × (m − 1) principal
where M
m−1
submatrix of Hr .
We verify positivity of the rank-one boundary term Dℓ (yy ∗ ; H1 , . . . , Hℓ ) for every 0 ≤ ℓ ≤
2k−3 (with m = 2k−ℓ). For ℓ = 0, D0 (yy ∗ ) = Ψ(u, v)[y]Ψ(u, v)[y]∗ ∈ P2k (C). For 1 ≤ ℓ ≤ 2k−3:
if yp = 0 for some index p, then since α − ℓ > 0 we have Ψ(u − |I|, v − (ℓ − |I|))(0) = 0 for
every I ⊆ [ℓ], so row p and column p of Dℓ (yy ∗ ; H1 , . . . , Hℓ ) vanish identically. Restricting to
the support Ω := {p : yp ̸= 0} (of size m′ ≤ m), for all p, q ∈ Ω we have

Ψ(u − |I|, v − (ℓ − |I|))(yp yq ) = Ψ(u, v)(yp )Ψ(u, v)(yq ) · yp−|I| yp −(ℓ−|I|) · yq −|I| yq−(ℓ−|I|) .
Setting Dy := diag(Ψ(u, v)(yp ))p∈Ω and Kr := diag(yp−1 )p∈Ω (Hr )Ω,Ω diag(yp −1 )p∈Ω ∈ Pm′ (C),
we obtain the exact congruence
Dℓ (yy ∗ ; H1 , . . . , Hℓ ) Ω,Ω = Dy Tℓ (u, v; K1 , . . . , Kℓ ) Dy∗ .

(19)


For 1 ≤ ℓ ≤ k − 1, since min(u, v) ≥ k − 2 and every s ∈ {0, . . . , ℓ} satisfies s ≤ k − 1 and
ℓ−s ≤ k−1, all falling factorials (u)s and (v)ℓ−s are nonnegative, so Tℓ (u, v; K1 , . . . , Kℓ ) ∈ Pm′ (C)
immediately by the Schur product theorem. For k ≤ ℓ ≤ 2k − 3, padding Kr with zeros to
size m = 2k − ℓ and applying hypothesis (17) gives Tℓ (u, v; K1 , . . . , Kℓ ) ∈ Pm′ (C). Thus every
boundary term in (18) is positive semidefinite.
Iterating (18) for ℓ = 0, 1, . . . , 2k − 3 reduces positivity of Ψ(u, v)[A] to positivity of the final
integrand D2k−2 (M ; H1 , . . . , H2k−2 ) for M ∈ P++
2 (C) and H1 , . . . , H2k−2 ∈ P2 (C). Write the
Cholesky peel M = yy ∗ + cE11 with y ∈ C2 , c > 0, and E11 = diag(1, 0). For every (p, q) ̸= (1, 1),
Mpq = (yy ∗ )pq . At (p, q) = (1, 1), both M11 = |y1 |2 + c > 0 and (yy ∗ )11 = |y1 |2 ≥ 0 are real
nonnegative, so for every I ⊆ [2k − 2],
Ψ(u − |I|, v − (2k − 2 − |I|))(M11 ) − Ψ(u − |I|, v − (2k − 2 − |I|))(|y1 |2 )
= (|y1 |2 + c)α−(2k−2) − |y1 |2(α−(2k−2)) =: ∆ ≥ 0,
independent of I. Since (H
) = (Hr )11 ≥ 0, summing over I ⊆ [2k − 2] and using ChuP2k−2 2k−2 r 11
Vandermonde s=0
(u)s (v)2k−2−s = (u + v)2k−2 = (α)2k−2 > 0 yields
s
∗

D2k−2 (M ; H1 , . . . , H2k−2 ) = D2k−2 (yy ; H1 , . . . , H2k−2 ) + ∆ (α)2k−2

2k−2
Y

!

(Hr )11 E11 .

r=1

The second term is a nonnegative multiple of E11 ⪰ 0. For the first term, if y1 = 0 or
y2 = 0 then yy ∗ is diagonal and D2k−2 (yy ∗ ; H1 , . . . , H2k−2 ) is diagonal with nonnegative
Q
entries |yp |2(α−(2k−2)) (α)2k−2 r (Hr )pp ≥ 0; if both y1 , y2 ̸= 0, then (19) expresses it as a
congruence of T2k−2 (u, v; K1 , . . . , K2k−2 ) ∈ P2 (C) by hypothesis (17) at ℓ = 2k − 2. Hence
D2k−2 (M ; H1 , . . . , H2k−2 ) ∈ P2 (C), and therefore Ψ(u, v)[A] ∈ P2k (C).
9


Proof of Theorem 1.4. (a) Even-to-odd lifting (2k → 2k + 1). Suppose Ψ(u′ , v ′ ) preserves
P2k (C) for all (u′ , v ′ ) satisfying (4), namely u′ + v ′ ≥ 2k − 2, min(u′ , v ′ ) ≥ k − 2, and u′ − v ′ ∈ Z.
Let (u, v) satisfy (5), namely u + v ≥ 2k − 1, min(u, v) ≥ k − 1, and u − v ∈ Z. Since k ≥ 2, we
have u + v ≥ 3 > 1 and u, v ≥ 1 > 0. Moreover, both shifted pairs (u − 1, v) and (u, v − 1) have
integer difference and satisfy
(u−1)+v = u+(v −1) = u+v −1 ≥ 2k −2,

min(u−1, v) ≥ k −2,

min(u, v −1) ≥ k −2.

Hence both Ψ(u − 1, v) and Ψ(u, v − 1) preserve P2k (C) by hypothesis, and Lemma 3.2 (with
m = 2k + 1) implies that Ψ(u, v) preserves P2k+1 (C).
(b) Schur strip reduction on P2k (C). Suppose Ψ(u′ , v ′ ) preserves P2k−1 (C) for all (u′ , v ′ )
with u′ + v ′ ≥ 2k − 3, min(u′ , v ′ ) ≥ k − 2, and u′ − v ′ ∈ Z. Let (u, v) satisfy (4) (u + v ≥ 2k − 2,
min(u, v) ≥ k − 2, u − v = β ∈ Z). By conjugation symmetry Ψ(u, v)[A] = Ψ(v, u)[A], assume
β ≥ 0, so u ≥ v ≥ k − 2.
• Case 1: v ≥ k − 1. Then u ≥ v ≥ k − 1 ≥ 1 and u + v ≥ 2k − 2 ≥ 2 > 1. Both shifted pairs
(u − 1, v) and (u, v − 1) satisfy sum ≥ 2k − 3 and min ≥ k − 2, so both preserve P2k−1 (C).
Lemma 3.2 (with m = 2k) implies Ψ(u, v) preserves P2k (C).
• Case 2: k − 2 ≤ v < k − 1. Because 2v + β = u + v ≥ 2k − 2 and 2v < 2k − 2, we must
have β ≥ 1.
(1)

– If β = 1, then 2v + 1 ≥ 2k − 2 gives v ∈ [k − 32 , k − 1), i.e., (u, v) ∈ Sk .
(2)

– If β = 2, then 2v + 2 ≥ 2k − 2 holds for all v ∈ [k − 2, k − 1), i.e., (u, v) ∈ Sk .
(2)

– If β ≥ 3, set u0 := v + 2. Then (u0 , v) ∈ Sk and u − u0 = β − 2 ∈ Z≥1 , so for every
A ∈ P2k (C),
Ψ(u, v)[A] = Ψ(u0 , v)[A] ◦ A◦(β−2) .
Since A◦(β−2) ∈ P2k (C) by the Schur product theorem, positivity of Ψ(u0 , v)[A]
implies positivity of Ψ(u, v)[A].
(1)

(2)

Thus preservation on Sk ∪ Sk

4

suffices for all β ∈ Z and all α ≥ α∗ (2k, β).

Proof of Theorem 1.5: Master Peeling Positivity at Both
Endpoints

We begin with a rising-factorial Chu-Vandermonde identity that powers both Theorem 1.5(a)
Q
0
and Theorem 1.7. Write xd := d−1
r=0 (x + r) for the rising factorial (with x := 1).
Lemma 4.1 (Rising-factorial Chu-Vandermonde identity). For every integer d ≥ 0 and all
x, y ∈ C,
!
d
X
d
(x − s)d−s (y − d + s)s = (x + y − 2d + 2)d .
(20)
s
s=0
Consequently, whenever (x)d ̸= 0 and (y)d ̸= 0,
d
X
s=0

d
s

(x)s (y)d−s

=

(x + y − 2d + 2)d
.
(x)d (y)d

(21)

Proof. Reversing the order of factors in each falling factorial gives (x − s)d−s = (x − d + 1)d−s
and (y − d + s)s = (y − d + 1)s . Applying the standard rising-factorial Chu-Vandermonde identity


Pd
d d−s s
d 
b = (a + b)d (proved directly by induction on d using d+1
= ds + s−1
and
s=0 s a
s
(a + d − s) + (b + s) = a + b + d) with a = x − d + 1 and b = y − d + 1 yields (20). Dividing (20)
by (x)d (y)d and noting (x)d /(x − s)d−s = (x)s and (y)d /(y − d + s)s = (y)d−s gives (21).
10


Proof of Theorem 1.5(a) (Endpoint m = k). Let k ≥ 2 and let u, v ∈ R satisfy u + v ≥ 2k − 2
and min(u, v) ≥ k − 2. By symmetry u ↔ v (replacing each Hr by H̄r ), assume u ≥ v ≥ k − 2.
If v ≥ k − 1 or v = k − 2, then (u)s ≥ 0 and (v)k−s ≥ 0 for all 0 ≤ s ≤ k (note (k − 2)k =
(k − 2)k−1 = 0), so every coefficient in (6) is nonnegative and Tk (u, v; H1 , . . . , Hk ) ∈ Pk (C) by
the Schur product theorem.
Assume therefore that k − 2 < v < k − 1, so u ≥ 2k − 2 − v > k − 1. Then (u)s > 0 for all
0 ≤ s ≤ k, (v)t > 0 for all 0 ≤ t ≤ k − 1, and (v)k = (v)k−1 (v − k + 1) < 0 is the unique negative
falling factorial. Hence cI := (u)|I| (v)k−|I| satisfies c∅ = (v)k < 0 and cI > 0 for all ∅ =
̸ I ⊆ [k].
Because Tk (u, v; H1 , . . . , Hk ) is multilinear in (H1 , . . . , Hk ) and every Hr ∈ Pk (C) is a
nonnegative sum of rank-one matrices zr zr∗ , it suffices to treat Hr = zr zr∗ (zr ∈ Ck ). Write
each coordinate in polar form zr,p = ρr,p ζr,p with ρr,p = |zr,p | ≥ 0 and |ζr,p | = 1. Setting
Q
Dρ := diag( kr=1 ρr,p )kp=1 gives
Tk (u, v; z1 z1∗ , . . . , zk zk∗ ) = Dρ Tk (u, v; ζ1 ζ1∗ , . . . , ζk ζk∗ ) Dρ∗ ,
because the modulus factor is independent of I. Thus we may assume |zr,p | = 1 for all
r, p ∈ {1, . . . , k}.
P
k
∗
∗
∗
Set wI := (⃝r∈I zr ) ◦ (⃝r∈I
/ z̄r ) ∈ C , so that Tk (u, v; z1 z1 , . . . , zk zk ) =
I⊆[k] cI wI wI . For
2
2
each r ∈ {1, . . . , k}, since |zr,r | = 1, the r-th entry of z̄r − zr,r zr equals zr,r (1 − |zr,r | ) = 0.
Therefore the entrywise Hadamard product of all k vectors vanishes identically in Ck :
⃝kr=1 z̄r − zr,r 2 zr = 0k .


Expanding over I ⊆ [k] yields w∅ = − ∅̸=I⊆[k] αI wI , where αI := r∈I (−zr,r 2 ) satisfies |αI | = 1.
For any test vector x ∈ Ck , Cauchy-Schwarz (since cI > 0 for I ̸= ∅) gives
P

Q

2

|x∗ w∅ |2 =

X
∅̸=I⊆[k]

αI (x∗ wI )







1  X
cI |x∗ wI |2  .
≤
c
I
∅̸=I⊆[k]
∅̸=I⊆[k]
X

By Lemma 4.1 with d = k, since u + v − 2k + 2 ≥ 0, (u)k > 0, and (v)k < 0, we have
k
k
X
X 1
1
(u + v − 2k + 2)k
s
=
=
≤ 0,
+
c∅ ∅̸=I⊆[k] cI
(u)
(v)
(u)
(v)
s
k−s
k
k
s=0


and hence

−1
−1
I̸=∅ cI ≤ −c∅ . Substituting into the Cauchy-Schwarz inequality yields

P

x∗ Tk (u, v; z1 z1∗ , . . . , zk zk∗ )x = c∅ |x∗ w∅ |2 +

X

cI |x∗ wI |2 ≥ 0.

∅̸=I⊆[k]

Next we give the complete, self-contained proof of Theorem 1.5(b) via the four-dimensional
D-module and Grace-Walsh-Szego coincidence.
Proof of Theorem 1.5(b) (Endpoint m = 2 and all-j identity). Step 1: Self-contained proof
of the all-j identity (7). We note that writing Pj (u, v; w) = (s)j 2 F1 (−j, −u; −s; 1 − w)
(with s := u + v) identifies (7) as a terminating specialization of a known hypergeometric
product identity (recorded, for example, as Wolfram Functions formula 07.28.03.0067.01 with
parameters a = −j, b = j − s, c = −u, and z = 1 − w). Below we provide a direct, self-contained
four-dimensional D-module derivation requiring no external hypergeometric tables. Fix j ∈ Z≥0
and set s := u + v. Because both sides of (7) are polynomials in (u, v) ∈ C2 (for any fixed
w ∈ C \ {0}), it suffices to prove (7) for generic (u, v) with s ∈
/ Z.
Pj
j
d
m
Let D := w dw , P1 (w) := Pj (u, v; w) =
with cm := m
(u)m (v)j−m , and
m=0 cm w
P2 (w) := Pj (u, v; w−1 ). The coefficients cm (extended by cm = 0 for m ∈
/ {0, . . . , j}) obey
11


(m + 1)(v − j + m + 1)cm+1 = (j − m)(u − m)cm for all m ∈ Z. Multiplying by wm+1 and
summing over m ∈ Z gives D(D + v − j)P1 = w(j − D)(u − D)P1 , that is,
(1 − w)D2 P1 + (v − j) + (j + u)w DP1 − juwP1 = 0.

(22)


Replacing w 7→ w−1 sends D 7→ −D and D2 7→ D2 , yielding after multiplication by −w:
(1 − w)D2 P2 + (j + u) + (v − j)w DP2 + juP2 = 0.

(23)


Write P1′′ = −a1 P1′ − b1 P1 and P2′′ = −a2 P2′ − b2 P2 (with ′ := D), where
a1 =

(v − j) + (j + u)w
,
1−w

b1 = −

juw
,
1−w

a2 =

(j + u) + (v − j)w
,
1−w

b2 =

ju
.
1−w

1+w
Define S := 1−w
and δ := v − u − 2j. Direct addition and subtraction give the four exact
cancellations

a1 + a2 = sS,

a1 − a2 = δ,

b1 + b2 = ju,

b2 − b1 = juS.

Introduce the symmetric Laurent variable y := 2 − w − w−1 = −(1 − w)2 /w and its Euler
2
d
operator θ := y dy
. Observe that S 2 = (1+w)
= 1 − y4 , Dy = −w + w−1 = −Sy, D = −Sθ, and
(1−w)2
2
2w
DS = (1−w)
2 = −y.
Define the four functions h := P1 P2 , g := Dh = P1′ P2 + P1 P2′ , g̃ := S −1 g = −θh, q :=
′
P1 P2 − P1 P2′ , and r := P1′ P2′ . Differentiating g, q, r by D and substituting P1′′ , P2′′ yields:

Dg = − 2s Sg − 2δ q − juh + 2r,
Dq = − 2δ g − 2s Sq + juSh,
ju
Dr = −sSr − ju
2 g − 2 Sq.

Because g = Sg̃ and D = −Sθ, the factor −S divides out completely from the second and third
equations, giving the polynomial-free relations
ju
(θ − s)r = ju
2 (g̃ + q) = 2 (q − θh).

θ − 2s q = 2δ g̃ − juh = − 2δ θ + ju h,


(24)

For the first equation, Dg = D(Sg̃) = − y2 g̃ − S 2 θg̃ = − y2 g̃ − (1 − y4 )θg̃; equating this to
− 2s (1 − y4 )g̃ − 2δ q − juh + 2r and multiplying by y gives


2(2θ − s − 1)g̃ = y θ − 2s g̃ + 2r − 2δ q − juh .


(25)

Using the commutation identity (θ − c)(yF ) = y(θ + 1 − c)F , apply (θ − s − 1) to (25) and
substitute (θ − s)(2r) = ju(q − θh) from (24) to eliminate r:


2(θ − s − 1)(2θ − s − 1)g̃ = y (θ − s) θ − 2s g̃ + ju − 2δ (θ − s) q − ju(2θ − s)h .


Now apply (θ − 2s − 1) and substitute (θ − 2s )q = −( 2δ θ + ju)h from (24) and g̃ = −θh:
θ(s + 1 − θ)(s + 2 − 2θ)(s + 1 − 2θ)h = y M (θ)h,
where the polynomial M (t) in t is
M (t) = −t(t − s) t − 2s

2

− 2ju t − 2s

2

− ju − 2δ (t − s)

2 t + ju .

 δ


2

Writing X := t(t − s) so that (t − 2s )2 = X + s4 , we collect powers of X:
!

−M (t) = X +
2

s2 − δ 2
+ 2ju X +
4
12


jus(s + δ)
+ (ju)2 .
2


Since s+δ = 2(v −j) and s−δ = 2(u+j), the coefficient of X is (v −j)(u+j)+2ju = uv +j(s−j),
and the constant term is jus(v − j) + j 2 u2 = ju(sv − jv) = j(s − j)uv. Therefore
−M (t) = X + j(s − j) (X + uv) = (j − t)(s − j − t)(u − t)(v − t).


Hence h(y) = P1 (w)P2 (w) = jr=0 dr y r (a polynomial of degree at most j in y, since P1 P2 is a
symmetric Laurent polynomial in w of degree at most j) satisfies the fourth-order differential
equation
P

h

i

θ(s + 1 − θ)(s + 2 − 2θ)(s + 1 − 2θ) + y(j − θ)(u − θ)(v − θ)(s − j − θ) h(y) = 0.

(26)

Extracting the coefficient of y r (1 ≤ r ≤ j) in (26) yields
r(s + 1 − r)(s + 2 − 2r)(s + 1 − 2r)dr = −(j − r + 1)(u − r + 1)(v − r + 1)(s − j − r + 1)dr−1 .
Because s ∈
/ Z, the left prefactor is nonzero for every r ≥ 1, so dr is uniquely
determined from d0 =

h(0) = Pj (u, v; 1)2 = (s)2j . Direct division shows that d∗r := (−1)r rj (s − r)j−r (s − 2r)j−r (u)r (v)r
satisfies d∗0 = (s)2j and the exact same two-term ratio
d∗r
j−r+1
1
s−j−r+1
=−
·
·
· (u − r + 1)(v − r + 1).
∗
dr−1
r
s − r + 1 (s − 2r + 2)(s − 2r + 1)
Thus dr = d∗r for all 0 ≤ r ≤ j, proving (7) for generic (u, v) and hence by polynomial continuity
for all (u, v) ∈ C2 .
Step 2: Reduction of T2k−2 (u, v) ⪰ 0 on P2 (C) via Grace-Walsh-Szego. Set j :=
2k − 2. As in Theorem 1.5(a), multilinearity, spectral decomposition, and modulus congruence
reduce Tj (u, v; H1 , . . . , Hj ) ∈ P2 (C) to rank-one matrices Hr = zr zr∗ with zr = (1, wr )T and
|wr | = 1 (normalizing the first coordinate of each zr to 1 by a unit-modulus phase). Let
M := Tj (u, v; z1 z1∗ , . . . , zj zj∗ ). Its diagonal entries equal
M11 = M22 =

j
X
j
s=0

s

!

(u)s (v)j−s = (u + v)j > 0

(since u + v ≥ 2k − 2 = j, so (u + v)j ≥ j! > 0). Its off-diagonal entry is
!

M12 =

X
I⊆[j]

(u)|I| (v)j−|I|

Y
r∈I

wr−1 


Y



wr  = 

r∈I
/

j
Y



wr  Pej (u, v; ζ1 , . . . , ζj ),

r=1

where ζr := wr−2 ∈ S 1 and Pej (u, v; ζ1 , . . . , ζj ) := js=0 (u)s (v)j−s es (ζ1 , . . . , ζj ) is the unique multiaffine symmetric polarization of Pj (u, v; w) (with es the s-th elementary symmetric polynomial).
Suppose now that |Pj (u, v; w)| ≤ (u+v)j for all w ∈ S 1 . By the Maximum Modulus Principle,
|Pj (u, v; w)| ≤ (u + v)j holds throughout the closed unit disk D = {w ∈ C : |w| ≤ 1}. For any
λ ∈ C with |λ| > (u + v)j , the polynomial Qλ (w) := Pj (u, v; w) − λ has no zeros in the compact
convex circular region D. By the Grace-Walsh-Szego Coincidence Theorem [3, 12, 11, 8] (which
applies to all polynomials of degree at most j on a convex circular region, and can equally be
j
verified by perturbing u 7→ u + ε so (u + ε)j ̸= 0 and passing to ε → 0), for every (ζ1 , . . . , ζj ) ∈ D
there exists ζ ∈ D with Pej (u, v; ζ1 , . . . , ζj ) − λ = Qλ (ζ) ̸= 0. Since |λ| > (u + v)j was arbitrary,
|Pej (u, v; ζ1 , . . . , ζj )| ≤ (u + v)j , hence |M12 | ≤ M11 and M ∈ P2 (C).
P

Step 3: Verification of |P2k−2 (u, v; w)|2 ≤ (u + v)22k−2 on S 1 in regimes (i), (ii), (iii). For
w ∈ S 1 , we have w̄ = w−1 and y := 2 − w − w−1 = |1 − w|2 ∈ [0, 4]. By (7),
(u + v)22k−2 − |P2k−2 (u, v; w)|2 =

2k−2
X
r=1

13

Ar (u, v) y r ,

(27)


where Ar (u, v) := (−1)r−1 2k−2
(u + v − r)2k−2−r (u + v − 2r)2k−2−r (u)r (v)r .
r


Regime (i): Boundary u + v = 2k − 2, min(u, v) ≥ k − 2 (all k ≥ 2). By u ↔ v symmetry,
assume k − 2 ≤ v ≤ k − 1 ≤ u ≤ k. For 1 ≤ r ≤ k − 1, the falling factorial (2k − 2 − 2r)2k−2−r
starts at the nonnegative integer 2k − 2 − 2r and has length 2k − 2 − r > 2k − 2 − 2r, so it
contains the factor 0 and Ar (u, v) = 0. For k ≤ r ≤ 2k − 2, set p := r − k ∈ {0, . . . , k − 2}. Then
(2k − 2 − r)2k−2−r = (2k − 2 − r)! > 0, while (2k − 2 − 2r)2k−2−r is a product of 2k − 2 − r
strictly negative numbers (starting at −2p − 2 < 0), hence has sign (−1)2k−2−r = (−1)r . If
v ∈ {k − 2, k − 1} then (v)r = 0 so Ar = 0. If k − 2 < v < k − 1 (so k − 1 < u < k), then (u)r
has p negative factors and (v)r has p + 1 negative factors, giving sgn((u)r (v)r ) = (−1)2p+1 = −1.
Multiplying signs gives sgn(Ar ) = (−1)r−1 · (−1)r · (−1) = +1, so Ar (u, v) ≥ 0 for all 1 ≤ r ≤
2k − 2.
Regime (ii): Zhan strip v ∈ [k− 23 , k−1], u = v+1 (all k ≥ 2). Write u+v = 2v+1 = 2k−2+θ
with θ ∈ [0, 1]. The endpoint θ = 0 is already proved in Regime (i). For θ = 1 (v = k − 1,
u = k), (v)r = 0 for r ≥ k, (2k − 1 − 2r)2k−2−r = 0 for 2 ≤ r ≤ k − 1 (since its last factor is
2 − r ≤ 0 and its first is 2k − 1 − 2r ≥ 1), and A1 (k, k − 1) > 0. Now suppose θ ∈ (0, 1), so
k − 32 < v < k − 1 and k − 12 < u < k. Since 2k − 2 + θ − r − (2k − 2 − r − 1) = 1 + θ > 0, we
have (u + v − r)2k−2−r > 0 for all 1 ≤ r ≤ 2k − 2. The factor (2k − 2 − 2r + θ)2k−2−r is the
product of m + θ over integers m from 2k − 2 − 2r down to 1 − r:
• For 1 ≤ r ≤ k −1: 2k −2−2r ≥ 0 and 1−r ≤ 0, so the strictly negative factors are precisely
m ∈ {−1, . . . , −(r − 1)}, giving sign (−1)r−1 . Meanwhile, since v > k − 23 > k − 2, all
factors of (v)r and (u)r are strictly positive. Thus sgn(Ar ) = (−1)r−1 · (−1)r−1 · (+1) = +1.
• For k ≤ r ≤ 2k −2: the largest factor is 2k −2−2r +θ ≤ −2+θ < 0, so all 2k −2−r factors
are strictly negative, giving sign (−1)r . As in Regime (i), since k − 2 < v < k − 1 < u < k,
we have sgn((u)r (v)r ) = −1. Thus sgn(Ar ) = (−1)r−1 · (−1)r · (−1) = +1.
Hence every coefficient Ar (v +1, v) ≥ 0 individually for all 1 ≤ r ≤ 2k −2 and all v ∈ [k − 32 , k −1].
Regime (iii): Strip k = 3, β = 2 (v = 1 + w, u = 3 + w, w ≥ 0). Set t := y/4 ∈ [0, 1],
so y r = 4r tr . In (27), write C4,r (w) := 4r Ar (3 + w, 1 + w) (r = 1, 2, 3, 4). Substituting
tr = tr (t + (1 − t))4−r and expanding in the degree-4 Bernstein basis {tm (1 − t)4−m }4m=1 gives
the exact polynomial identity in Z[w, t]:
4
X

C4,r (w) tr = B4,1 (w)t(1 − t)3 + B4,2 (w)t2 (1 − t)2 + B4,3 (w)t3 (1 − t) + B4,4 (w)t4 ,

r=1

where
B4,1 (w) = C4,1 (w)
= 128w(w + 1)3 (w + 3)(2w + 1)2 (2w + 3),
B4,2 (w) = 3C4,1 (w) + C4,2 (w)
= 384w(w + 1)2 (w + 3)(2w + 1)(2w3 + 9w2 + 13w + 3),
B4,3 (w) = 3C4,1 (w) + 2C4,2 (w) + C4,3 (w)
= 128w(w + 1)2 (w + 3)(2w + 1)(4w3 + 18w2 + 33w + 17),
B4,4 (w) = C4,1 (w) + C4,2 (w) + C4,3 (w) + C4,4 (w)
= 128w(w + 1)2 (w + 3)(w2 + w + 1)(2w2 + 8w + 11).
Every factor of B4,1 , B4,2 , B4,3 , B4,4 has strictly positive coefficients (expanded forms appear
in Appendix B; the four polynomial identities in Z[w, a, b] are formally certified in Lean 4 by
bernstein_k3_beta2_identity, hence hold over R[w, a, b] as well). Hence B4,m (w) ≥ 0 for all
real w ≥ 0 and t ∈ [0, 1], proving (8) and completing Theorem 1.5.
14


5

Proofs of Theorem 1.6 and Theorem 1.7

Proof of Theorem 1.6. (a) Exact resolution for n ∈ {3, 4, 5, 6, 7}. The necessity inclusion ⊆
in (9) holds for every n ≥ 3 by Theorem 1.3, and Λ(β) ⊆ HnC (β) by Remark 1.2(4). It remains
to prove sufficiency of α ≥ α∗ (n, β) for n = 3, 4, 5, 6, 7.
• n = 3: Known from [4, Corollary 3.2], and also recovered directly by Lemma 3.2 with
m = 3 (for α > max(1, |β|), we have u, v > 0 and α − 1 > 0, so both Ψ(u − 1, v) and
Ψ(u, v − 1) preserve P2 (C) by Remark 1.2(2); the boundary α = max(1, |β|) follows by
entrywise continuity of Ψα,β [A] as α ↓ max(1, |β|)).
• n = 4 (k = 2): By Theorem 1.4(b) (using the n = 3 base case), it suffices to prove
(1)
(2)
preservation on S2 ∪ S2 . For any strictly interior point (u, v) with u + v > 2 and
min(u, v) ≥ 0, the only nontrivial depth in Lemma 3.3 is ℓ = 2 (m = 2 = k), where
T2 (u, v) preserves P2 (C) by Theorem 1.5(a). Hence Ψ(u, v) preserves P4 (C) for all u + v >
2, min(u, v) ≥ 0. For the boundary u+v = 2 (where α = 2 > 0), taking α′ = 2+δ ↓ 2 (fixing
β, so u′ = u + δ/2, v ′ = v + δ/2) gives Ψα′ ,β [A] → Ψ2,β [A] entrywise, so Ψ2,β [A] ∈ P4 (C)
by closedness of P4 (C).
• n = 5 (k = 2): Immediate from the n = 4 result and Theorem 1.4(a).
• n = 6 (k = 3): By Theorem 1.4(b) (using the n = 5 result), it suffices to prove preservation
(1)
(2)
on S3 (v ∈ [3/2, 2), u = v + 1) and S3 (v ∈ [1, 2), u = v + 2). For any strictly interior
(1)
(2)
point u + v > 4 in S3 ∪ S3 , the nontrivial depths in Lemma 3.3 are precisely ℓ = 3
(m = 3 = k) and ℓ = 4 (m = 2). At ℓ = 3, Theorem 1.5(a) gives T3 (u, v) ⪰ 0 on
(1)
P3 (C). At ℓ = 4, Theorem 1.5(b)(ii) gives T4 (u, v) ⪰ 0 on P2 (C) throughout S3 , and
(2)
Theorem 1.5(b)(iii) (with w = v − 1 ∈ [0, 1)) gives T4 (u, v) ⪰ 0 on P2 (C) throughout S3 .
(1)
(2)
Thus Lemma 3.3 yields preservation for all u + v > 4 in S3 ∪ S3 , and boundary points
u + v = 4 follow by continuity as α′ ↓ 4 (fixing β).
• n = 7 (k = 3): Immediate from the n = 6 result and Theorem 1.4(a).
(b) Improved all-dimension upper bound for n ≥ 8. We prove by induction on n ≥ 8
that Ψα,β preserves Pn (C) whenever β ∈ Z and α ≥ |β| + 2n − 10. Note that for every n ≥ 8,
|β| + 2n − 10 ≥ 2n − 10 ≥ n − 2 ≥ 6 > 1 and u, v = (α ± β)/2 ≥ n − 5 ≥ 3 > 0.
• Base case n = 8: Let α ≥ |β| + 6. Both shifted pairs (u − 1, v) and (u, v − 1) have
sum α′ = α − 1 ≥ |β| + 5 and difference β ′ = β ∓ 1. Since |β ′ | ≤ |β| + 1, we have
|β ′ | + 4 ≤ |β| + 5 ≤ α′ and α′ ≥ 5, so α′ ≥ max(5, |β ′ | + 4) = α∗ (7, β ′ ). By part (a)
at n = 7, both Ψ(u − 1, v) and Ψ(u, v − 1) preserve P7 (C), so Lemma 3.2 implies Ψα,β
preserves P8 (C).
• Induction step n − 1 → n (n ≥ 9): Let α ≥ |β| + 2n − 10. Both shifted pairs have
α′ = α − 1 ≥ |β| + 2n − 11 and |β ′ | ≤ |β| + 1, whence α′ ≥ |β ′ | + 2(n − 1) − 10. By the
induction hypothesis both preserve Pn−1 (C), and Lemma 3.2 implies Ψα,β preserves Pn (C).
Combining this with Theorem 1.3 yields (10).
(c) Finite-dimensional inductive reduction. Assuming that (9) holds for n = 2k − 1 and all
(1)
(2)
β ∈ Z (established at k = 4 by part (a)), if the stated positivity of Tj (u, v) holds on Sk ∪ Sk
(2)
(1)
for 3 ≤ m ≤ k − 1 (and at m = 2 on Sk , since m = k and m = 2 on Sk are already proved
in Theorem 1.5), then Lemma 3.3, boundary continuity as α′ ↓ 2k − 2, and Theorem 1.4(b)
establish (9) for n = 2k, and Theorem 1.4(a) lifts it immediately to n = 2k + 1. Inducting over
k = 4, 5, . . . from the base case n = 7 in part (a), Conjecture 5.1 implies (9) for all n ≥ 3 and all
β ∈ Z.
15


Theorem 1.6(c) isolates the exact finite-dimensional barrier to resolving Zhan’s conjecture
for all n ≥ 8:
Conjecture 5.1 (Master Peeling Positivity Conjecture). For every k ≥ 4, every (u, v) ∈
(1)
(2)
Sk ∪ Sk , and every pair (j, m) with 2 ≤ m ≤ k − 1 and j + m = 2k, the multilinear operator
Tj (u, v; H1 , . . . , Hj ) preserves Pm (C) for all H1 , . . . , Hj ∈ Pm (C).
Proof of Theorem 1.7. (a) Exact vanishing moments. Fix k ≥2, 2 ≤ m ≤ k, j = 2k − m,
and 0 ≤ r ≤ j − m. First assume (u)j ̸= 0 and (v)j ̸= 0. Using ji (i)r = (j)r j−r
i−r (for i ≥ r)
′
and substituting i := i − r ∈ {0, . . . , j − r}, we factor (u)i = (u)r (u − r)i′ and apply Lemma 4.1
with d = j − r, x = u − r, and y = v:
j
X

j−r

j−r
(j)r (u − r) + v − 2(j − r) + 2
(j)r X
i′
=
=
(u)i (v)j−i
(u)r i′ =0 (u − r)i′ (v)(j−r)−i′
(u)j (v)j−r
i=0
j
i (i)r


j−r

.

Now substitute u + v = 2k − 2 and j = 2k − m. The base of the rising factorial simplifies to
(u + v) − 2j + r + 2 = 2k − 2j + r = m − j + r.
Because 0 ≤ r ≤ j − m, the starting integer satisfies m − j + r ≤ 0, while the ending integer
satisfies (m − j + r) + (j − r) − 1 = m − 1 ≥ 0 (since m ≥ 2). Therefore 0 is one of the factors
in (m − j + r)j−r , so this rising factorial vanishes identically. This proves (12). Multiplying (12)
by (u)j (v)j yields (11) on the dense open set {(u, v) : u + v = 2k − 2, (u)j (v)j ̸= 0}, and hence
identically as a polynomial identity on u + v = 2k − 2.
(b) Totally C −1 -isotropic subspace of degree-m subcube annihilators. Assume u, v ∈ R
with (u)j (v)j ̸= 0, so that C = diag((u)|I| (v)j−|I| )I⊆[j] and C −1 are real diagonal and hence
j
Hermitian. Let z1 , . . . , zj ∈ (S 1 )m and let Z ∈ Cm×2 be the matrix whose I-th column (I ⊆ [j])
∗
∗
∗
is wI := (⃝r∈I zr ) ◦ (⃝r∈I
/ z̄r ), so that Tj (u, v; z1 z1 , . . . , zj zj ) = ZCZ . As in Theorem 1.5(a),
2
the first m vectors satisfy ⃝m
r=1 (z̄r − zr,r zr ) = 0m . Multiplying this zero vector entrywise by
⃝r∈L zr ◦ ⃝r∈{m+1,...,j}\L z̄r for any subset L ⊆ {m + 1, . . . , j} yields 2j−m linearly independent
j
vectors aL ∈ ker(Z) ⊆ C2 supported on disjoint subcubes {I0 ∪ L : I0 ⊆ [m]} of the Boolean
cube 2[j] , with entries
(aL )I0 ∪L =

Y

(−zr,r 2 )

(I0 ⊆ [m]),

(aL )I = 0 if I ∩ {m + 1, . . . , j} =
̸ L.

r∈I0

For L ̸= L′ , the supports of aL and aL′ are disjoint, so a∗L C −1 aL′ = 0 immediately. For L = L′
of cardinality ℓ := |L| ∈ {0, . . . , j − m}, since |(aL )I0 ∪L |2 = 1, we have
a∗L C −1 aL =

m
m
X
1
s
=
.
(u)
(v)
(u)
(v)
(u
−
ℓ)
(v
−
(j
− m − ℓ))m−s
s
s+ℓ
j−s−ℓ
ℓ
j−m−ℓ
s=0
s=0
m
X

m
s


Applying Lemma 4.1 with d = m, x = u − ℓ, and y = v − (j − m − ℓ) gives numerator
((u − ℓ) + (v − j + m + ℓ) − 2m + 2)m = (u + v − j − m + 2)m = 0m = 0 (using j + m = 2k and
P
m
u + v = 2k − 2). (Equivalently, m
s=0 s g(s + ℓ) is a linear combination of the first j − m + 1
factorial moments (12).) Hence a∗L C −1 aL′ = 0 for all L, L′ ⊆ {m + 1, . . . , j}, so W = span{aL }
is a 2j−m -dimensional totally C −1 -isotropic subspace of ker(Z).
Remark 5.2 (Haynsworth inertia interpretation of the n = 8 barrier). Restrict to real parameters
on the critical boundary satisfying k − 2 < v < k − 1 < u < k (for instance the Zhan boundary
(1)
point (u, v) = (k − 21 , k − 32 ) of Sk ). By Haynsworth’s inertia theorem [6] applied to ZCZ ∗ ,
when m = k we have j = k, the negative inertia of C is n− (C) = 1 (at |I| = 0), and W has
dimension 20 = 1, which matches n− (C) and makes Cauchy-Schwarz exact (Theorem 1.5(a)).
16


At the first intermediate case k = 4, j = 5, m = 3 (n = 8) with 2 < v < 3 < u < 4 (such as
(u, v) = (7/2, 5/2)), the negative diagonal
entries of C occur precisely at levels |I| = 1 (where

(u)1 > 0 and (v)4 < 0, contributing 51 = 5 entries) and |I| = 5 (where (u)5 < 0, contributing
5
5−3 = 4 < 6. Thus this particular
5 = 1 entry), giving n− (C) = 6, whereas dim(W ) = 2
four-dimensional subcube annihilator family alone does not saturate the negative inertia of C at
(k, j, m) = (4, 5, 3), motivating the need for richer phase-coupled constructions in Conjecture 5.1.

6

Multi-Layer Verification and Honest Lean 4 Scope

To guarantee full auditability and zero arithmetic or transcription errors, the algebraic, rationalwitness, polynomial, and numerical components of this paper are accompanied by an open-source
MIT-licensed verification suite at
https://github.com/lluiseriksson/complex-entrywise-powers-critical-exponents
organized into four independent verification layers:
1. Zero-float exact rational layer (verify/verify_zero_float.py): Pure Python standard library (fractions.Fraction only; verified by AST audit to contain 0 floatingpoint imports, 0 floating-point literals, and 0 floating-point calls). Certifies the rational
Pythagorean witnesses for n = 3, 5, 7, exact Chu-Vandermonde identities for k = 2, . . . , 7,
the Laurent polynomial identity (7) at four exact rational parameter pairs (u, v) per
j ∈ {1, . . . , 6} (plus exact fourth-order Taylor-jet D-module checks), the exact Bernstein decomposition and nonnegativity for k = 3, β = 2, and the Haynsworth vanishing
moments (12) for k = 2, . . . , 5.
2. High-precision numerical layer (verify/hp_check.py): 50-digit mpmath (mp.dps =
50) checks of actual Ψα,β [Aϵ ] matrices (confirming negative quadratic forms for n = 3, 5, 7
below α∗ ) and deterministic phase-configuration extreme-point tests of Tk and T2k−2 on
Pk (C) and P2 (C).
3. Adversarial test suite (tests/test_suite.py): Executed under pytest -W error,
combining the AST zero-float gate, exact signed digit and polynomial parity checks
(verify/check_tex_parity.py), and five adversarial negative controls (Chu-Vandermonde
positivity violation below u + v = 2k − 2, violation of |P4 (eiθ )| ≤ (u + v)4 at v = 1/2 < 1,
Haynsworth nonvanishing at r = j − m + 1, witness non-orthogonality at exponent −(k + 1),
and D-module perturbation breakage).
4. Formal Lean 4.36.0 layer: Inside lean/, ComplexPowers.lean and AuditAxioms.lean
build from Lean 4 Init alone with zero Mathlib dependencies, warnings treated as errors
(-DwarningAsError=true), and zero sorry, admit, or native_decide. All 17 audited
main theorem declarations in AuditAxioms.lean (distinct from the internal polynomialreflection helper lemmas in Section 0 of ComplexPowers.lean) depend only on standard
axioms subset of {propext, Quot.sound} (specifically either [propext] or empty, with
zero Classical.choice).
Table 2 states the exact correspondence between manuscript theorems and Lean 4 declarations.
We emphasize explicitly that the Lean 4 declarations verify the exact algebraic, integer-arithmetic
(over Z and Z≥0 ), Gaussian-integer witness, Chu-Vandermonde, Bernstein polynomial (over
Z[w, a, b]), and Haynsworth polynomial cores; the corresponding real-parameter inequalities over
R and R≥0 (which follow directly from those polynomial and linear identities) together with all
analytic steps (Wirtinger C j (C) differentiation, rank-one integral peeling, boundary continuity
as α′ ↓ α∗ , density of P++
n (C), and the Grace-Walsh-Szego coincidence theorem) are proved
analytically in Sections 2 through 5.
17


Table 2: Exact theorem-to-declaration map for the 17 audited main theorem declarations in
lean/ComplexPowers.lean (Lean 4.36.0 Init-only; audited via lean/AuditAxioms.lean with
standard axioms subset of {propext, Quot.sound}).
Manuscript Result

Lean 4 Declaration (ComplexPowers.*)

Verified Core (over Z / Z[i])

Theorem 1.3
Theorem 1.3
Theorem 1.4(a)
Theorem 1.4(b)
Theorem 1.4(b)
Theorem 1.6(b)
Theorem 1.5(a)
Theorem 1.5(a)
Theorem 1.5(b)(iii)
Theorem 1.5(b)(iii)
Theorem 1.5(b)(iii)
Theorem 1.7(a)

pythagorean_circle_id
pythagorean_witness_n3, n5
even_to_odd_threshold_shift
odd_to_even_large_v_shift
schur_beta_strip_reduction
improved_upper_bound_strict
k2_peeling_identity
chu_vandermonde_k2, k3, k4
bernstein_k3_beta2_nonneg
bernstein_k3_beta2_coeff_identities
bernstein_homog_basis, identity
haynsworth_j4_m2, haynsworth_j5_m3

(1 − t2 )2 + (2t)2 = (1 + t2 )2 ∀t ∈ Z
Exact Z[i] annihilator orthog. & norm (n = 3, 5)
Doubled-coordinate 2k → 2k + 1 shift over Z
Large-v shift 2k − 1 → 2k over Z
Schur strip reduction β ≥ 2 → β = 2 over Z
β + 2n − 10 ≥ n − 2 and < β + 2n − 6 (n ≥ 8, Z)
Exact k = 2 peeling polynomial identity over Z
Boundary Chu-Vandermonde identities (k = 2, 3, 4, Z)
B4,1 (w), . . . , B4,4 (w) ≥ 0 for w ∈ Z≥0
Exact Z[w] identities C4,r ↔ B4,m
Full homogenized Bernstein identity in Z[w, a, b]
Vanishing moments r = 0, 1, 2 at (4, 2) and (5, 3) (Z)

A

Exact Rational Pythagorean-Circle Witnesses (n = 3, 5, 7)
2

2j
1
In Theorem 1.3, take uj = 1−j
+ i 1+j
Below we record
2 ∈ S ∩ Q(i) for 0 ≤ j ≤ 2s∗ .
1+j 2
T
2s
+1
explicit Gaussian-integer annihilators v = (v0 , . . . , v2s∗ ) ∈ Z[i] ∗ satisfying v ∗ u◦d = 0 for all
−(s∗ − 1) ≤ d ≤ s∗ , together with the exact nonzero inner product v ∗ u◦(−s∗ ) and squared norm
|v ∗ u◦(−s∗ ) |2 (all verified digit-for-digit with signs against verify/verify_zero_float.py). For
convenience each vector is normalized so that its final entry equals (1 + (2s∗ )2 )s∗ ∈ Z>0 rather
than dividing out the common Gaussian-integer factor 1 − (2s∗ )i ∈ Z[i]; removing that factor
yields a primitive Z[i]-annihilator with identical orthogonality and rescaled nonzero norm.

• n = 3 (s∗ = 1, rules out b < 0, i.e., α < |β|):
v = (1 − 2i, −6 + 2i, 5)T ,

v ∗ u◦(−1) = −4 + 4i,

|v ∗ u◦(−1) |2 = 32.

• n = 5 (s∗ = 2, rules out 0 < b < 1, i.e., |β| < α < |β| + 2):
v = (1 − 4i, −40 + 24i, 270 − 60i, −520 + 40i, 289)T ,
v ∗ u◦(−2) = −

192
,
5

|v ∗ u◦(−2) |2 =

36864
.
25

• n = 7 (s∗ = 3, rules out 1 < b < 2, i.e., |β| + 2 < α < |β| + 4):
v = 1 − 6i, −168 + 120i, 4875 − 1500i, −38000 + 6000i,
108375 − 8670i, −125736 + 4056i, 50653
v ∗ u◦(−3) = −

B

43776 20736
−
i,
221
221

T

|v ∗ u◦(−3) |2 =

,

10616832
.
221

Exact Bernstein Polynomials for k = 3, β = 2

For k = 3, β = 2 (v = 1 + w, u = 3 + w, w ≥ 0), the four degree-8 Bernstein polynomials in (8)
(with B4,0 (w) ≡ 0) have the following exact factored and expanded forms, each with strictly

18


positive coefficients on w, w2 , . . . , w8 :
B4,1 (w) = 128w(w + 1)3 (w + 3)(2w + 1)2 (2w + 3)
= 1024w8 + 8704w7 + 29440w6 + 52096w5 + 52480w4 + 30208w3 + 9216w2 + 1152w,
B4,2 (w) = 384w(w + 1)2 (w + 3)(2w + 1)(2w3 + 9w2 + 13w + 3)
= 1536w8 + 15360w7 + 62592w6 + 132864w5 + 154752w4 + 97152w3 + 29952w2 + 3456w,
B4,3 (w) = 128w(w + 1)2 (w + 3)(2w + 1)(4w3 + 18w2 + 33w + 17)
= 1024w8 + 10240w7 + 43520w6 + 101248w5 + 135680w4 + 103168w3 + 40960w2 + 6528w,
B4,4 (w) = 128w(w + 1)2 (w + 3)(w2 + w + 1)(2w2 + 8w + 11)
= 256w8 + 2560w7 + 10880w6 + 25600w5 + 36224w4 + 32128w3 + 17152w2 + 4224w.

References
[1] R. Bhatia and L. Elsner, Positivity preserving Hadamard matrix functions, Positivity 11(4)
(2007), 583-588.
[2] C. H. FitzGerald and R. A. Horn, On fractional Hadamard powers of positive definite
matrices, J. Math. Anal. Appl. 61 (1977), 633-642.
[3] J. H. Grace, The zeros of a polynomial, Proc. Cambridge Philos. Soc. 11 (1902), 352-357.
[4] D. Guillot, A. Khare, and B. Rajaratnam, On fractional Hadamard powers of positive
block matrices, preprint arXiv:1404.6839v1 (27 April 2014, 17 pages).
[5] D. Guillot, A. Khare, and B. Rajaratnam, Complete characterization of Hadamard powers
preserving Loewner positivity, monotonicity, and convexity, J. Math. Anal. Appl. 425(2)
(2015), 1089-1107 (preprint arXiv:1311.1581).
[6] E. V. Haynsworth, Determination of the inertia of a partitioned Hermitian matrix, Linear
Algebra Appl. 1(1) (1968), 73-81.
[7] F. Hiai, Monotonicity for entrywise functions of matrices, Linear Algebra Appl. 431(8)
(2009), 1125-1146 (preprint arXiv:0709.1235).
[8] Q. I. Rahman and G. Schmeisser, Analytic Theory of Polynomials, London Mathematical
Society Monographs, New Series, Vol. 26, Oxford University Press, Oxford, 2002.
[9] W. Rudin, Positive definite sequences and absolutely monotonic functions, Duke Math. J.
26 (1959), 617-622.
[10] I. J. Schoenberg, Positive definite functions on spheres, Duke Math. J. 9 (1942), 96-108.
[11] G. Szegő, Bemerkungen zu einem Satz von J. H. Grace über die Wurzeln algebraischer
Gleichungen, Math. Z. 13 (1922), 28-55.
[12] J. L. Walsh, On the location of the roots of certain types of polynomials,
Trans. Amer. Math. Soc. 24(3) (1922), 163-180.

19
