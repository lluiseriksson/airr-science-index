# Sharp Phase Transitions, Universal Logarithmic Bounds, and Exact Structural Resolutions of Borcea's L1-Variance Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6G4VMGFC1Z9SVA3M/](https://airr.science/papers/ARR-2026-6G4VMGFC1Z9SVA3M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6G4VMGFC1Z9SVA3M/ARR-2026-6G4VMGFC1Z9SVA3M-v1.pdf](https://airr.science/papers/ARR-2026-6G4VMGFC1Z9SVA3M/ARR-2026-6G4VMGFC1Z9SVA3M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6G4VMGFC1Z9SVA3M` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** math.CV, Mathematical Analysis
- **Keywords:** Borcea variance conjecture, Sendov conjecture, critical points of polynomials, geometric median, Cartan covering lemma, Mobius circle inversion, Grace apolarity theorem, Szego curve, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.40/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266g4vmgfc1z9sva3m.v1](https://n2t.net/ark:/77985/a1arr20266g4vmgfc1z9sva3m.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Phase Transitions, Universal Logarithmic Bounds, and Exact Structural Resolutions of Borcea's L1-Variance Conjecture. AIRR.SCIENCE, ARR-2026-6G4VMGFC1Z9SVA3M (v1). https://airr.science/papers/ARR-2026-6G4VMGFC1Z9SVA3M/

```bibtex
@article{arr_2026_6g4vmgfc1z9sva3m,
  author  = {Lluis Eriksson},
  title   = {{Sharp Phase Transitions, Universal Logarithmic Bounds, and Exact Structural Resolutions of Borcea's L1-Variance Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6G4VMGFC1Z9SVA3M (v1)},
  url     = {https://airr.science/papers/ARR-2026-6G4VMGFC1Z9SVA3M/},
}
```

## Abstract

For a complex polynomial P(z) = prod_{j=1}^n (z - z_j) of degree n >= 2 and exponent p in (0, infty], the p-variance of its root multiset is sigma_p(P):= inf_{c in C} ((1/n) sum_{j=1}^n |z_j - c|^p)^{1/p}. Borcea's p-variance conjecture (Khavinson-Pereira-Putinar-Saff-Shimorin, 2011) asserts that every root a of P has a critical point of P within distance sigma_p(P), i.e., h(P,P') <= sigma_p(P). Following the late-2026 resolutions of Sendov's conjecture (p = infty) and Borcea's quadratic variance conjecture (p = 2), the L1-variance conjecture (p = 1) and the sub-quadratic range 1 <= p < 2 remain the final open frontier of the hierarchy. We establish six unconditional all-degree theorems: (1) a self-contained universal logarithmic bound h(P,P') <= (1 + 2(16 H_{n-1} + 1)^{1/p}) sigma_p(P) across all p in [1, 2] (giving (32 H_{n-1} + 3) sigma_1(P) <= 35 H_{n-1} sigma_1(P) at p = 1), improving the O(n^{1/p - 1/2}) baseline from p = 2 to O((log n)^{1/p}) via an elementary Cartan greedy harmonic-sum covering lemma, exact Mobius circle inversion, and the Argument Principle; (2) the exact critical growth-rate threshold p* = 1 separating polynomial blowup n^{1/p - 1} <= sup h(P,P')/sigma_p(P) <= 35 n^{1/p - 1} H_{n-1} for p in (0, 1) from at most logarithmic growth for p >= 1; (3) an elementary all-degree resolution and complete equality rigidity characterization (n = 2 or (z - alpha)(z - beta)^{n-1}) for all real-rooted polynomials; (4) a complete all-degree resolution for all complex polynomials supported on at most three distinct points with arbitrary multiplicities via shifted Rouche localization and a concave cubic/quartic reduction; (5) a Grace-Beta apolarity bound for single-cluster polynomials and the exact scaling limit Lambda_m:= (1/m) max_{e_m(w)=0} |w| < 1 governed by Szego's curve |w e^{1-w}| = 1; and (6) exact resolutions with rigidity for centered unitary polynomials, central roots, and perturbative outlier stability. Core algebraic identities and rational closure inequalities are certified across three layers: AST-pure zero-float exact-Q/Z (12/12 certificates, 932 checks), 53 constructive Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 0 ofReduceBool), and 10 adversarial 60-digit mpmath/pytest suites.

## Full Text

AIRR.SCIENCE · ARR-2026-6G4VMGFC1Z9SVA3M v1 [math.CV] 13 Dec 2026

Sharp Phase Transitions, Universal Logarithmic
Bounds,
and Exact Structural Resolutions of Borcea’s
L1-Variance Conjecture
Lluis Eriksson
December 10, 2026

Abstract
Qn
For a complex polynomial P (z) = j=1 (z − zj ) of degree n ≥ 2 and exponent p ∈
1/p
Pn
(0, ∞], the p-variance of its root multiset is σp (P ) := inf c∈C n1 j=1 |zj − c|p
(with
σ∞ (P ) := inf c∈C maxj |zj − c|). Borcea’s p-variance conjecture (Khavinson–Pereira–Putinar–
Saff–Shimorin, 2011) asserts that every root a of P lies within distance σp (P ) of some critical
point ζ of P ′ , i.e., h(P, P ′ ) := maxP (a)=0 minP ′ (ζ)=0 |a − ζ| ≤ σp (P ). Following the late-2026
resolutions of Sendov’s conjecture (p = ∞) and Borcea’s quadratic variance conjecture (p = 2,
Zhang; Bouthat–Fallat), the L1 -variance conjecture (p = 1) and the sub-quadratic range
1 ≤ p < 2 remain the final open frontier of the hierarchy.
We establish six unconditional, all-degree results on this frontier. First (Theorem 2.4),
we improve the O(n1/p−1/2 ) comparison bound inherited from p = 2 to logarithmic degree
dependence across the entire range p ∈ [1, 2], proving the self-contained universal bound

1/p 
h(P, P ′ ) ≤ 1 + 2 16Hn−1 + 1
σp (P )
(∀n ≥ 2, ∀P ∈ Pn (C)),
Pn−1
where Hn−1 = j=1 j −1 , giving h(P, P ′ ) ≤ (32Hn−1 + 3) σ1 (P ) ≤ 35Hn−1 σ1 (P ) at p = 1,
via an elementary Cartan greedy harmonic-sum covering lemma, exact Möbius circle inversion,
and the Argument Principle. Second (Theorem 3.1), we show that p∗ = 1 marks the exact
critical growth-rate threshold of the hierarchy: for every p ∈ (0, 1), Pn (z) = z(z − 1)n−1
satisfies h(Pn , Pn′ )/σp (Pn ) = n1/p−1 → ∞, matching our upper bound 35 n1/p−1 Hn−1 up to
a single logarithmic factor. Third (Theorem 4.1), we give an elementary all-degree proof
and complete equality characterization of Borcea’s L1 -variance conjecture for all real-rooted
polynomials (P ∈ Pn (R), n ≥ 2). Fourth (Theorem 5.1), we completely resolve Borcea’s
L1 -variance conjecture for all complex polynomials supported on at most three distinct points
with arbitrary multiplicities P (z) = (z − z1 )m1 (z − z2 )m2 (z − z3 )m3 (n = m1 + m2 + m3 ≥ 3),
via shifted Rouché factorizations in the dominant-weight regime and a concave cubic/quartic
reduction in the balanced-weight regime. Fifth (Theorem 6.1), we prove an all-degree Grace–
Beta apolarity bound for single-cluster polynomials P (z) = (z − c)n−m Q(z) and establish the
1
′
exact scaling limit supdeg Q=m limM →∞ h(PM , PM
)/σ1 (PM ) = Λm := m
maxem (w)=0 |w| < 1,
1−w
governed asymptotically by Szegő’s curve |we
| = 1. Sixth (Theorem 7.1), we resolve
P Borcea’s
L1 -variance conjecture with exact rigidity for all centered unitary polynomials ( zj = 0 on
T), establish an unconditional central-root theorem for all complex polynomials, and derive the
exact perturbative outlier expansion. Core algebraic identities and rational closure inequalities
are independently certified across three layers: an AST-pure zero-float exact-Q/Z verifier
(12/12 certificates, 932 checks), 53 constructive Init-only Lean 4.36.0 theorems with zero bad
axioms, and an adversarial 60-digit mpmath/pytest suite.

MSC 2020: 30C15 (Primary); 30C10, 26C10, 31A15 (Secondary).
Keywords: Borcea variance conjecture, Sendov conjecture, critical points of polynomials, geometric median, Cartan lemma, Grace apolarity theorem, Szegő curve, Lean 4 formalization.
1


1

Introduction

Let Pn (C) denote the space of monic complex polynomials P (z) = nj=1 (z − zj ) of degree n ≥ 2,
with root multiset V (P ) = {z1 , . . . , zn } and critical-point multiset V (P ′ ) = {ζ1 , . . . , ζn−1 }. We
write Pn (R) ⊂ Pn (C) for the subset of real-rooted monic polynomials (z1 , . . . , zn ∈ R) and
Pn (T) ⊂ Pn (C) for the subset of unitary monic polynomials (|z1 | = · · · = |zn | = 1). For any root
a ∈ V (P ), define its nearest critical-point distance and the worst-case directed Hausdorff distance
from V (P ) to V (P ′ ) by
Q

h(P, P ′ ) := max dmin (a, P ).

dmin (a, P ) := min ′ |a − ζ|,
ζ∈V (P )

a∈V (P )

For every exponent p ∈ (0, ∞), the p-variance radius (or centered Lp root dispersion) of P is
1/p



n
1X

σp (P ) := inf
|zj − c|p 
c∈C n
j=1

,

(1)

while for p = ∞, σ∞ (P ) := inf c∈C max1≤j≤n |zj − c| is the Chebyshev radius of the smallest closed
P
disk containing V (P ). By continuity and coercivity of c 7→ nj=1 |zj − c|p , the infimum in (1) is
P
always attained at some optimal center c∗ ∈ C; for p = 2, c∗ is uniquely the centroid z̄ = n1 nj=1 zj
and σ2 (P ) is the root-mean-square standard deviation, whereas for p = 1, c∗ is a geometric median
(Fermat–Torricelli point) of V (P ) and σ1 (P ) is the mean absolute deviation.
Motivated by Julius Borcea’s program connecting the geometry of polynomials with matrix
compressions and Sendov’s conjecture, Khavinson, Pereira, Putinar, Saff, and Shimorin [3]
systematically formulated the hierarchy of Borcea p-variance conjectures:
Conjecture 1.1 (Borcea’s p-Variance Conjecture [3]). For every n ≥ 2, every P ∈ Pn (C), and
every p ∈ [1, ∞],
h(P, P ′ ) ≤ σp (P ).
By Jensen’s inequality (monotonicity of normalized ℓp means), σp (P ) ≤ σq (P ) whenever
0 < p ≤ q ≤ ∞. Consequently, Conjecture 1.1 forms a nested chain of inequalities strengthening
as p decreases:
• At p = ∞, Conjecture 1.1 is equivalent to Sendov’s conjecture (1959), which was resolved for
sufficiently large degrees by Tao [8] and completely settled in 2026 [6].
• At p = 2, Conjecture 1.1 is Borcea’s quadratic variance conjecture (h(P, P ′ ) ≤ σ2 (P )), which
implies all p ≥ 2 including Sendov’s conjecture. In October 2026, the p = 2 case was
independently resolved in full by Teng Zhang [9] (with a Lean 4 formalization) and by Ludovick
Bouthat and Shaun Fallat [2] (combining analytic integration identities for n ≥ 2048 with
directed integer certificates for 4 ≤ n ≤ 2047).
• At p = 1, Borcea’s L1 -variance conjecture (h(P, P ′ ) ≤ σ1 (P )) is the strongest possible statement
in the entire hierarchy, strictly implying every p ∈ [1, ∞]. Beyond degree n ≤ 3 [3], both the
sharp p = 1 conjecture and even the existence of sub-polynomial bounds across 1 ≤ p < 2 have
remained open.
Indeed, directly combining the newly settled p = 2 theorem h(P, P ′ ) ≤ σ2 (P ) with the sharp
1
−1
ℓp -comparison σ2 (P ) ≤ n p 2 σp (P ) (attained up to 1 − O(n−1 ) on z(z − 1)n−1 ) yields only the
polynomial growth bound
1

h(P, P ′ ) ≤ n p

− 12

σp (P )

√
which degrades to O( n) σ1 (P ) at p = 1.
2

(p ∈ [1, 2)),


1.1

Summary of Main Results

We attack the 1 ≤ p < 2 frontier from six complementary directions—analytic localization, phasetransition sharpness, real-rooted geometry, low-support complex algebra, Grace–Szegő apolarity,
and unitary/asymptotic rigidity—establishing six unconditional all-degree theorems.
1. Universal Logarithmic Complex Bounds (Theorem 2.4): For every n ≥ 2, every
p ∈ [1, 2], and every P ∈ Pn (C),
h(P, P ′ ) ≤


1 + 2 16Hn−1 + 1

1/p 

σp (P ),

Hn−1 :=

n−1
X

1
≤ 1 + ln(n − 1).
j
j=1

At p = 1, this gives h(P, P ′ ) ≤ (32Hn−1 + 3) σ1 (P ) ≤ 35Hn−1 σ1 (P ), improving the p = 2
comparison bound O(n1/p−1/2 ) to O((log n)1/p ) across all p ∈ [1, 2). The proof is completely
self-contained (requiring neither Sendov’s theorem nor the p = 2 theorem).
2. Critical Growth-Rate Threshold at p∗ = 1 (Theorem 3.1): For every p ∈ (0, 1) and
1
−1
every n ≥ 2, Pn (z) = z(z − 1)n−1 satisfies h(Pn , Pn′ )/σp (Pn ) = n p → ∞, while Theorem 2.4
1

combined with σ1 (P ) ≤ n p
P ∈ Pn (C) (σp (P ) > 0):
1

np

−1

≤

−1

σp (P ) gives the matching upper bound over non-degenerate

1
h(P, P ′ )
−1
≤ 35 n p Hn−1
P ∈Pn (C) σp (P )

sup

(∀p ∈ (0, 1), ∀n ≥ 2).

σp (P )>0

Thus p∗ = 1 separates polynomial divergence (Ω(n1/p−1 )) for p < 1 from at most logarithmic growth (O((log n)1/p )) for p ≥ 1 (while whether supn h(P, P ′ )/σ1 (P ) = 1 remains
Conjecture 1.1).
3. All-n Real-Rooted Resolution and Rigidity (Theorem 4.1): For every real-rooted
polynomial P ∈ Pn (R) (n ≥ 2), h(P, P ′ ) ≤ σ1 (P ) holds unconditionally via an 8-line elementary
proof (median shift, Rolle’s theorem, Cauchy–Schwarz, and AM–GM), with equality for nondegenerate P (σ1 (P ) > 0) if and only if n = 2 or P (z) = (z − α)(z − β)n−1 (α ̸= β).
4. Complete All-n Resolution for 3-Support Complex Polynomials (Theorem 5.1):
For every complex polynomial P (z) = (z − z1 )m1 (z − z2 )m2 (z − z3 )m3 supported on at most
three distinct points with arbitrary multiplicities m1 , m2 , m3 ≥ 1 (n = m1 + m2 + m3 ≥ 3),
h(P, P ′ ) ≤ σ1 (P ) holds unconditionally. Extending the cubic base case (n = 3 [3]) to all
degrees n ≥ 4 splits cleanly into a dominant-weight regime (µ ≥ ν + 1), resolved by an exact
shifted Rouché factorization, and a balanced-weight regime (µ = ν = m ≥ 2), resolved via
homogeneity reduction, strict concavity of an explicit cubic Qm (u), and the strictly positive
shifted quartic 4k 4 + 26k 3 + 59k 2 + 54k + 18 > 0 (k = m − 2 ≥ 0).
5. Grace–Beta Single-Cluster Theorem and Exact Szegő-Curve Limit (Theorem 6.1):
For every P (z) = (z − c)n−m Q(z) (1 ≤ m < n, deg Q = m) and every
root a ̸= c of Q,
R
z−c m
exact apolarity with the Beta-integral polynomial An,m (z) = (−1)m 01 tn−m−1 (t − a−c
) dt
m
and Eneström–Kakeya yield dmin (a, P ) ≤ n−m+1 |a − c| (with the exact m = 2 refinement
q

2
2
n(n−1) |a − c| < n |a − c|).
z M Q(M (z − 1)) (M → ∞),

Furthermore, in the exact asymptotic scaling limit PM (z) =

′ )
h(PM , PM
1
= Λm :=
max |w| < 1
M
→∞
σ
(P
)
m
em (w)=0
1 M
deg Q=m

sup

lim

(∀m ≥ 2),

attained sharply on the truncated exponential polynomial em (−v) =
√
Λ2 = 1/ 2 and limm→∞ Λm = 1 along Szegő’s curve |we1−w | = 1.
3

j
j=0 (−v) /j!, with

Pm


6. Centered Unitary, Central-Root, and Perturbative Outlier Resolutions (TheP
orem 7.1): For every unitary polynomial P ∈ Pn (T) with zero mean ( nj=1 zj = 0),
σ1 (P ) = 1 and h(P, P ′ ) ≤ 1 = σ1 (P ), with equality if and only if P (z) = z n − eiϕ . For
every complex P ∈ Pn (C), every root a in the central ball |a − c∗ | ≤ (κ−1
n − 1)σ1 (P ) (where
κn := n1−1/(n−1) /(n − 1) < 1 for n ≥ 3) satisfies dmin (a, P ) ≤ σ1 (P ) unconditionally. Finally,
an explicit M → ∞ outlier expansion confirms strict interior stability at the z(z − 1)n−1
boundary.

2

Universal Logarithmic Complex Bounds Across p ∈ [1, 2]

In this section we prove Theorem 2.4 from first principles via three self-contained lemmas: an
AM–GM bound for central roots, an exact Möbius circle inversion bound for the inner logarithmic
derivative, and a 12-line Cartan greedy covering lemma for harmonic sums.
1−1/(n−1)

Lemma 2.1 (Central-Root AM–GM Bound). Let n ≥ 2 and define κn := n n−1 . Then κ2 = 1
and κn < 1 for all n ≥ 3. Moreover, for every P ∈ Pn (C), every root a ∈ V (P ), and every center
c ∈ C,


dmin (a, P ) ≤ κn ·

n
n
1X
1X
|zj − a| ≤ κn 
|zj − c| + |a − c| .
n j=1
n j=1

(2)

Proof. For κn ≤ 1, raising both sides to the (n−1)-th power yields the equivalent integer inequality
1 n−2
nn−2 ≤ (n − 1)n−1 , i.e., (1 + n−1
)
≤ n − 1. At n = 2 both sides equal 1. For n ≥ 4, the
binomial expansion gives
1
1+
n−1


n−2

=

n−2
X
j=0

∞
X
1
n−2
(n − 1)−j <
= e < 3 ≤ n − 1,
j
j!
j=0

!

while at n = 3 directly 31 = 3 < 4 = 22 ; hence κn < 1 for every n ≥ 3.
Q
Q
Write P (z) = (z − a) j̸=k (z − zj ) and P ′ (z) = n n−1
ℓ=1 (z − ζℓ ). Evaluating at z = a yields
Qn−1
Q
n ℓ=1 (a − ζℓ ) = P ′ (a) = j̸=k (a − zj ). Taking moduli and applying the geometric–arithmetic
mean inequality gives
dmin (a, P ) ≤

n−1
Y

1
! n−1

= n

|a − ζℓ |

n−1

Y


|a − zj |

j̸=k

ℓ=1

≤

 1


1
− n−1

1
n
− n−1
X

n
X

n
1
|zj − a| = κn ·
|zj − a|.
n − 1 j=1
n j=1

The second inequality in (2) follows immediately from the triangle inequality |zj − a| ≤ |zj − c| +
|a − c|.
Lemma 2.2 (Exact Möbius Circle Inversion and Inner Logarithmic Derivative).
(i) Let R > d ≥ 0 and w = x + iy ∈ C satisfy |w − R| ≤ d. Then w ̸= 0 and
1
Re
w


=

x
x2 + y 2

≥

1
.
R+d

(3)

(ii) Let R > 0, 0 < ρ < R/2, and let Pin (z) = n−m
j=1 (z − uj ) (n − m ≥ 1) have all roots in the
1 Pn−m
′ are zero-free on D(R, ρ),
open disk D(0, R/2), with Sin := n j=1 |uj |. Then Pin and Pin
and for every z ∈ D(R, ρ),
Q

′ (z)
Pin
P ′ (z)
≥ Re in
Pin (z)
Pin (z)


≥

(n − m)2
=: δ > 0.
(n − m)(R + ρ) + nSin
4

(4)


Proof. (i) Since |w − R| ≤ d < R, we have x ≥ R − d > 0 and x ≤ R + d. The exact algebraic
identity
(R + d)x − (x2 + y 2 ) = d2 − ((x − R)2 + y 2 ) + (R − d)(R + d − x) ≥ 0


divides by (R + d)(x2 + y 2 ) > 0 to yield (3).
(ii) For any z ∈ D(R, ρ) and any root uj with |uj | < R/2, the difference wj := z − uj satisfies
|wj − R| ≤ |z− R| + |uj | ≤ ρ + |uj | < R/2 + R/2 = R. Applying (3) with dj = ρ + |uj |
1
1
> 0. Summing over j = 1, . . . , n − m and applying the Cauchy–
gives Re z−u
≥ R+ρ+|u
j
j|
tj ) ≥ (n − m)2 to tj := R + ρ + |uj | > 0 yields (4). In particular,
Schwarz inequality ( t−1
j )(
′ /P ) ≥ δ > 0 on D(R, ρ), so both P and P ′ are zero-free on D(R, ρ).
Re(Pin
in
in
in
P

P

Lemma 2.3 (Cartan Greedy Harmonic-Sum Disk Covering). Let w1 , . . . , wm ∈ C (m ≥ 1) be
arbitrary (not necessarily distinct) points and let H > 0. There exists a finite collection of open
disks D1 , . . . , Ds with radii 2r1 , . . . , 2rs > 0 such that:
(i)

i=1 rad(Di ) = 2H (hence

Ps

i=1 diam(Di ) = 4H);

Ps

(ii) every point wj lies in some closed concentric half-disk B i of radius ri (hence at distance
S
≥ ri > 0 from ∂Di and in particular wj ∈ Ω := si=1 Di );
(iii) for every z ∈ C \ Ω,

m
X

mHm
1
≤
,
|z − wj |
H
j=1

Hm :=

m
X
1
j=1

j

.

(5)

Proof. We execute Cartan’s greedy disk extraction on the finite multiset W0 = {w1 , . . . , wm }.
At step i ≥ 1, while the remaining pool Wi−1 is nonempty, choose the largest integer ki ∈
{1, . . . , |Wi−1 |} for which there exists a closed disk B i of radius ri := kmi H containing at least ki
points (counted with multiplicity) of Wi−1 . (Since k = 1 always works with a disk centered at any
remaining point, ki ≥ 1 is well-defined.) Remove exactly ki points of Wi−1 ∩ B i from the pool to
form Wi , and let Di be the open disk concentric with B i of radius 2ri .
Ps
P
P
The process terminates in s ≤ m steps with si=1 ki = m, so si=1 ri = H
i=1 ki = H,
m
proving (i) and (ii).
To prove (iii), fix any z ∈ C \ Ω. We claim that for every r > 0, the open disk D(z, r) contains
m
strictly fewer than H
r points of W0 (counted with multiplicity). Suppose to the contrary that
m
k
D(z, r) contains k ≥ 1 points of W0 with k ≥ H
r, i.e., r ≤ m
H. Let i be the smallest step index
at which at least one of these k points is removed from the pool. Immediately prior to step i, all
k points lie in Wi−1 ∩ D(z, r), so by maximality of ki we must have ki ≥ k, hence ri = kmi H ≥ r.
Because B i (with center ci and radius ri ) contains at least one of these k points w ∈ D(z, r), the
triangle inequality gives
|z − ci | ≤ |z − w| + |w − ci | < r + ri ≤ 2ri ,
whence z ∈ Di ⊂ Ω, a contradiction.
Now order the distances 0 < |z − w(1) | ≤ |z − w(2) | ≤ · · · ≤ |z − w(m) | (each strictly positive
since z ∈
/ Ω and every wj ∈ Ω). For each j ∈ {1, . . . , m} and every η > 0, the open disk
m
D(z, |z − w(j) | + η) contains at least j points of W0 , so by the claim j < H
(|z − w(j) | + η). Letting
j
+
η → 0 yields |z − w(j) | ≥ m H. Summing reciprocals over j = 1, . . . , m proves (5).
We now assemble Lemmas 2.1, 2.2, and 2.3 into our main universal bound.
Theorem 2.4 (Universal Logarithmic Complex Bound Across p ∈ [1, 2]). For every integer n ≥ 2,
every exponent p ∈ [1, 2], every polynomial P ∈ Pn (C), and every root a ∈ V (P ),
dmin (a, P ) ≤


1 + 2 16Hn−1 + 1
5

1/p 

σp (P ),

(6)


where Hn−1 =

Pn−1 −1
j=1 j . In particular, at p = 1,

h(P, P ′ ) ≤ (32Hn−1 + 3) σ1 (P ) ≤ 35 Hn−1 σ1 (P ).

(7)

Proof. If σp (P ) = 0, all roots coincide and dmin (a, P ) = 0. If a is a multiple root of P , then
P ′ (a) = 0 and dmin (a, P ) = 0. Assume therefore that a is a simple root of P and σp (P ) > 0. By
affine invariance of dmin (a, P )/σp (P ), translate an optimal p-variance center to c∗ = 0, scale so
P
P
that σp (P ) = 1 (hence n1 nj=1 |zj |p = 1 and by Jensen σ1 (P ) ≤ n1 nj=1 |zj | ≤ 1), and rotate so
that a = R ≥ 0. Set
1/p
R0 := 2 16Hn−1 + 1
.
√
Note that Hn−1 ≥ 1 for all n ≥ 2, and for p ∈ [1, 2] we have R0 ≥ 2 17 > 8.
Case 1: R ≤ R0 . By Lemma 2.1 with c = 0, κn ≤ 1, and n1


j=1 |zj | ≤ σp (P ) = 1,

Pn



n
1X

dmin (a, P ) ≤ κn
|zj | + R ≤ 1 + R ≤ 1 + R0 ,
n j=1

which is (6).
Case 2: R > R0 . Factor P = Pin · Pout , where Pin carries the n − m roots with |zj | < R/2 and
Pout carries the m roots with |zj | ≥ R/2. Clearly a = R is a root of Pout , so m ≥ 1. By Markov’s
inequality,
R
m
2


p

≤

X

p

|zj | ≤ n

m
α :=
≤
n

=⇒

|zj |≥R/2


2
R

p


≤

2
R0

p

=

1
16Hn−1 + 1

≤

1
.
17

16
In particular, m < n (so n − m ≥ 1 and m ≤ n − 1, hence Hm ≤ Hn−1 ), and 1 − α ≥ 17
. Define

k :=

4Hm α
4Hn−1 α
≤
.
1−α
1−α

α
1
k
4
1
1
1
Because α ≤ 16Hn−1
+1 , we have 1−α ≤ 16Hn−1 , so k ≤ 4 identically! Thus 1−k ≤ 3 k ≤ 3 .
P
Now let Sin := n1 |zj |<R/2 |zj | ≤ 1, and define the active radius ρ > 0 as the exact solution of
Sin 
, namely
ρ = k R + ρ + 1−α


k
Sin
ρ :=
R+
.
1−k
1−α

We verify two explicit bounds on ρ:
k
1
(a) Strict separation from the inner disk (ρ < R/2): Using 1−k
≤ 13 , Sin ≤ 1, 1−α
≤ 17
16 , and
17
R > R0 > 8 > 8 ,


1
17
1
R
R
ρ ≤
R+
<
R+
=
.
3
16
3
2
2
k
α
17
17
p
(b) Uniform upper bound (ρ < 12 R0 ): Using 1−k
≤ 43 k ≤ 16
3 Hn−1 1−α ≤ 3 Hn−1 α ≤ 3 Hn−1 (2/R)
17
, we obtain
and Sin /(1 − α) ≤ 16

17
2
ρ ≤
Hn−1
3
R


p 

17
R+
16


17
17
=
Hn−1 · 2p R1−p 1 +
.
3
16R


17
Since p ≥ 1, both R1−p and 1 + 16R
are non-increasing on [R0 , ∞). Evaluating at R = R0 =
17
17
2(16Hn−1 + 1)1/p > 8 gives 2p R01−p = R0 /(16Hn−1 + 1) and 1 + 16R
< 1 + 128
= 145
128 , whence
0

ρ <

17 145
Hn−1
17 · 145
2465
1
·
·
· R0 <
R0 =
R0 < R0 .
3 128 16Hn−1 + 1
3 · 128 · 16
6144
2
6


′ are zero-free on D(R, ρ) and satisfy |P ′ (z)/P (z)| ≥ δ
By (a) and Lemma 2.2(ii), Pin and Pin
in
in
there, where
1−α
(n − m)2
=
δ :=
· n.
(n − m)(R + ρ) + nSin
R + ρ + Sin /(1 − α)
m
Set H := mH
δ . By the defining equation of ρ,

Sin
4Hm α
4mHm
R+ρ+
=
4H =
δ
1−α
1−α


Sin
= k R+ρ+
1−α


= ρ.

Choose η > 0 small enough that ρ′ := 4(1 + 3η)H = (1 + 3η)ρ < min(R/2, R0 /2) (possible since
ρ < min(R/2, R0 /2)). Apply Lemma 2.3 once to the m roots of Pout at the fixed parameter
H ′′ := (1 + 2η)H, obtaining a fixed finite collection of open disks Di = D(ci , 2ri ) (i = 1, . . . , s)
P
with si=1 2ri = 2H ′′ . Keeping the centers c1 , . . . , cs fixed, choose generic tiny enlargements
P
η1 , . . . , ηs > 0 with si=1 ηi < 2ηH such that the enlarged open disks Di′ := D(ci , 2ri + ηi ) are
pairwise distinct and have neither pairwise-tangent boundary circles (|ci −cj | =
̸ |(2ri +ηi )±(2rj +ηj )|
for all i ̸= j, ensuring any two distinct circles intersect in at most two transverse points) nor triple
boundary concurrences (each condition eliminates a hypersurface of measure zero in (0, ∞)s ). Set
P
P
S
Ω′ := si=1 Di′ ⊃ Ω. Then si=1 diam(Di′ ) = 4H ′′ + 2 si=1 ηi < 4(1 + 3η)H = ρ′ .
Let Ua be the connected component of the open set Ω′ containing a = R. Because Ua is a
connected union of finitely many open disks from {Di′ }, any two points of Ua can be joined by a
chain of overlapping disks, so
diam(Ua ) ≤

s
X

diam(Di′ ) < ρ′ < min

i=1


R R0
,
.
2 2


In particular, Ua ⊂ D(R, ρ′ ) ⊂ D(R, R/2), so Lemma 2.2(ii) applies on Ua with lower bound
(n−m)2
2Sin
R
δ(ρ′ ) := (n−m)(R+ρ
′ )+nS . Moreover, because 2R + 1−α > 2 > ρ, we have the exact algebraic
in
inequality
Sin
(1 + 2η) R + ρ +
1−α


> R + (1 + 3η)ρ +

Sin
Sin
= R + ρ′ +
,
1−α
1−α

δ(ρ)
′
m
which rearranges immediately to mH
H ′′ = 1+2η < δ(ρ )!
Since Ua is a connected component of the open set Ω′ , its boundary ∂Ua is disjoint from
Ω′ ⊃ Ω and consists of finitely many disjoint positively oriented piecewise-circular Jordan curves.
By Lemma 2.3(ii)–(iii), no root of Pout lies on ∂Ua , and for every z ∈ ∂Ua ,
m
′ (z)
′ (z)
X
Pout
1
mHm
Pin
′
≤
≤
<
δ(ρ
)
≤
.
Pout (z)
|z − wj |
H ′′
Pin (z)
j=1
P ′ (z)/P

′

(z)

(z)/P (z)
Consider the meromorphic function W (z) := PP′ (z)/P
= 1 + Pout′ (z)/Pout
on Ua . On ∂Ua ,
in (z)
in (z)
in
in
|W (z) − 1| < 1, so W (∂Ua ) ⊂ {Re w > 0}, where the principal logarithm Log W (z) is single-valued
W ′ (z)
1 R
and continuous. Hence 2πi
∂Ua W (z) dz = 0. By the Argument Principle on the finitely connected
domain Ua , the number of zeros of W in Ua equals the number of poles of W in Ua (counted
′ /P is holomorphic and zero-free on U , the poles of W in U
with multiplicity). Because Pin
in
a
a
are precisely the roots of Pout in Ua (each contributing a simple pole of P ′ /P , including a ∈ Ua ),
while the zeros of W in Ua are critical points of P in Ua . Thus Ua contains at least one critical
point ζ ∈ V (P ′ ), and

dmin (a, P ) ≤ |a − ζ| ≤ diam(Ua ) < ρ′ <

1
R0 < 1 + R0 .
2

Finally, at p = 1, 1 + R0 = 32Hn−1 + 3 ≤ 35Hn−1 since Hn−1 ≥ 1.
7


Remark 2.5 (Logarithmic Scaling and Cauchy-Transform Coverings). Classical metric estimates
for the logarithmic derivative go back to Macintyre and Fuchs [4]. More recently, Anderson and
Eiderman [1] proved that the 1-dimensional Hausdorff content of the exceptional set {z ∈ C :
1/2 (and up to
|Q′m (z)/Qm (z)| > δ} for degree-m polynomials can grow at least as c m
δ (log m)
cm
δ log m for general point-mass Cauchy transforms). Thus the logarithmic factor Hn−1 ∼ ln n
′ /P
in Theorem 2.4 is natural to global 1D covering estimates on Pout
out ; removing it to obtain
O(1) σ1 (P ) will require arguments that bypass global Cauchy-transform coverings.

Exact Sharp p∗ = 1 Phase Transition

3

Theorem 2.4 establishes logarithmic control down to p = 1. We now show that p = 1 is the exact
sharp critical threshold of Borcea’s variance hierarchy: for every p < 1, the worst-case ratio blows
1
−1
up polynomially at the exact rate n p (Figure 1).
Theorem 3.1 (Sharp p∗ = 1 Phase Transition and Sub-L1 Blowup Dichotomy). For every integer
n ≥ 2 and every exponent p ∈ (0, 1), the real-rooted polynomial Pn (z) := z(z − 1)n−1 satisfies
σp (Pn ) = n−1/p and h(Pn , Pn′ ) = n−1 , whence
1

np

−1

1
h(P, P ′ )
−1
≤ 35 n p Hn−1 .
P ∈Pn (C) σp (P )

sup

≤

(8)

σp (P )>0

In particular, Borcea’s p-variance conjecture fails for every p ∈ (0, 1) and every n ≥ 2, while at
p = 1 the polynomial Pn achieves exact equality h(Pn , Pn′ )/σ1 (Pn ) = 1.
Proof. For Pn (z) = z(z − 1)n−1 , Pn′ (z) = (z − 1)n−2 (nz − 1), so V (Pn′ ) = {1/n, 1, . . . , 1}, giving
dmin (0, Pn ) = 1/n, dmin (1, Pn ) = 0 (for n ≥ 3; for n = 2, dmin (1, P2 ) = 1/2 = dmin (0, P2 )), and
h(Pn , Pn′ ) = 1/n.
To compute σp (Pn ) for p ∈ (0, 1), recall that t 7→ tp is strictly subadditive on [0, ∞): for any
u, v ≥ 0, (u + v)p ≤ up + v p with equality if and only if u = 0 or v = 0. Therefore, for every c ∈ C,
|c|p +(n−1)|1−c|p = |c|p +|1−c|p +(n−2)|1−c|p ≥ (|c|+|1−c|)p +(n−2)|1−c|p ≥ 1p +0 = 1,


with equality at c = 1 (and uniquely at c = 1 for n ≥ 3). Dividing by n and taking the p-th root
gives σp (Pn ) = n−1/p for all p ∈ (0, 1] and all n ≥ 2. Hence
1
h(Pn , Pn′ )
n−1
−1
= −1/p = n p ,
σp (Pn )
n
1

−1

which equals 1 at p = 1 and diverges as n p → ∞ for every p ∈ (0, 1).
For the matching upper bound in (8), let P ∈ Pn (C) and let c∗ attain σp (P ). By subadditivity
of t 7→ tp (0 < p < 1),


n
X


j=1

p

|zj − c∗ | ≤

n
X

|zj − c∗ |p = n σp (P )p =⇒ σ1 (P ) ≤

j=1

n
1
1X
−1
|zj − c∗ | ≤ n p σp (P ).
n j=1
1

Combining this with Theorem 2.4 at p = 1 yields h(P, P ′ ) ≤ 35Hn−1 σ1 (P ) ≤ 35 n p

8

−1

Hn−1 σp (P ).


(a) Exact Ratio on ( ) = ( − 1) − 1 Across
Pn z

z z

n

p

* =1

(b) Logarithmic vs. Polynomial Scaling (Theorem 2.4)

=4
=8
= 16
= 64
Threshold * = 1
Conjectured ceiling = 1

103

n

103

n

P
P

C

Conjectured = 1 regime
( drops < 1 for > 1;
1 ≤ < 2 open in general)

P

h Pn

p

p

h P

102

p

n

p

Pn

Exact ratio ( , ′ )/σ ( )

n

≥ 1/ − 1 → ∞
n

Upper bound factor on ( , ′ )/σ ( )

n

1 blowup
Sub-L

C

Pn

101

p

p

100

102

101

Trivial = 2 → = 1: √
Thm 2.4 scaling ( = 1): − 1 ∼ ln
Thm 2.4 explicit ( = 1): 32 − 1 + 3
Trivial = 2 → = 3/2: 1/6
Thm 2.4 explicit ( = 3/2): 1 + 2(16 − 1 + 1)2/3
Real / 3-Support / Unitary: 1
p

p

0.6

0.8

1.0

1.2

Variance exponent

1.4

1.6

1.8

2.0

p

n

Hn

n

p

100
0.4

Hn

p

p

10−1

n

p

101

102

p

103

Polynomial degree

104

Hn

105

106

n

Figure 1: (a) Exact ratio h(Pn , Pn′ )/σp (Pn ) on Pn (z) = z(z − 1)n−1 across the growth-rate
threshold p∗ = 1 (Theorem 3.1): the ratio diverges as n1/p−1 for p < 1, equals 1 at p = 1,
1/p
and drops strictly below 1 for p > 1. (b) Logarithmic (O(Hn−1 ), Theorem 2.4) vs. polynomial
(O(n1/p−1/2 ), from p = 2) degree scaling for p = 1 (explicit crossover near n ≈ 1.7 × 105 ) and
p = 3/2 (asymptotic crossover at larger n).

4

All-n Real-Rooted Resolution and Rigidity

Theorem 4.1 (Real-Rooted Borcea L1 -Variance Theorem and Rigidity). For every n ≥ 2 and
every real-rooted polynomial P ∈ Pn (R),
h(P, P ′ ) ≤ σ1 (P ).

(9)

Moreover, for non-degenerate P (σ1 (P ) > 0), equality h(P, P ′ ) = σ1 (P ) holds if and only if either
n = 2 or P (z) = (z − α)(z − β)n−1 for some distinct α, β ∈ R.
Proof. Order the roots x1 ≤ x2 ≤ · · · ≤ xn . A real median m := x⌈(n+1)/2⌉ minimizes c 7→
1 Pn
j=1 |xj − c| over all c ∈ C (since |xj − c| ≥ |xj − Re c|). Translating m = 0, we have
n
P
σ1 (P ) = n1 nj=1 |xj |, and at least ⌈n/2⌉ roots satisfy xj ≤ 0 while at least ⌈n/2⌉ roots satisfy
xj ≥ 0. Fix any root a = xk . If a is a multiple root, dmin (a, P ) = 0 ≤ σ1 (P ). Assume a = xk is
simple.
Case 1: xk = 0. By Lemma 2.1 with c = 0, dmin (0, P ) ≤ κn σ1 (P ) ≤ σ1 (P ), with strict inequality
for every n ≥ 3 (whenever σ1 (P ) > 0).
Case 2: xk > 0. Since xk is simple and strictly positive, every root with xj ≤ 0 has index
j < k. Because at least ⌈n/2⌉ roots satisfy xj ≤ 0 (a property preserved under z 7→ −z), we have
k − 1 ≥ ⌈n/2⌉ ≥ n/2, hence
n−k+1
≤ 1.
(10)
k−1
By Rolle’s theorem, there exists a critical point ζ ∈ (xk−1 , xk ). Let r := xk − ζ > 0. Since
x1 ≤ · · · ≤ xk−1 < ζ < xk ≤ · · · ≤ xn , the critical-point equation P ′ (ζ)/P (ζ) = 0 reads
k−1
X

n
X
1
1
=
.
ζ − xj
x −ζ
j=1
j=k j

Each term on the right satisfies xj − ζ ≥ xk − ζ = r, so the right-hand side is at most n−k+1
. On
r
the left, Cauchy–Schwarz gives
k−1
X
n−k+1
1
(k − 1)2
(k − 1)2
≥
≥ Pk−1
=
.
P
r
ζ − xj
(k − 1)(xk − r) − k−1
j=1 (ζ − xj )
j=1 xj
j=1

9


Clearing positive denominators and collecting r (exact identity (k−1)2 +(n−k+1)(k−1) = n(k−1))
yields
X
n−k+1
n − k + 1 k−1
r ≤
xk +
(−xj ).
(11)
n
n(k − 1) j=1
Observe first that k−1
xj ≤0 |xj | (since any j < k with xj > 0 contributes negatively
j=1 (−xj ) ≤
Pk−1
P
n−k+1
to j=1 (−xj )). Because n(k−1) > 0 and xj ≤0 |xj | ≥ 0, applying this bound first and then (10)
together with xj ≥ xk > 0 for all j ≥ k gives
P

dmin (xk , P ) ≤ r ≤

P

n
n
1X
n−k+1 X
1X
1 X
|xj | +
|xj | ≤
|xj | +
|xj | ≤ σ1 (P ). (12)
n j=k
n(k − 1) x ≤0
n j=k
n x ≤0
j

j

Case 3: xk < 0. Replacing P (z) by (−1)n P (−z) preserves the condition that at least ⌈n/2⌉ roots
lie in (−∞, 0] and at least ⌈n/2⌉ lie in [0, ∞), reducing immediately to Case 2.
Equality characterization. At n = 2, P (z) = (z − α)(z − β) always has dmin = |α−β|
= σ1 (P ).
2
Suppose n ≥ 3 and σ1 (P ) > 0 with dmin (a, P ) = σ1 (P ) at some simple root a = xk . Case 1
gives strict inequality since κn < 1. By reflection symmetry assume xk > 0 (Case 2). Equality
throughout (11)–(12) forces simultaneously:
(a) xj − ζ = r for all j ≥ k, so xk = xk+1 = · · · = xn ; because xk is simple, this forces k = n
(hence n − k + 1 = 1);
(b) Cauchy–Schwarz equality on j ≤ k − 1 = n − 1, forcing x1 = x2 = · · · = xn−1 =: β;
1
(c) since n−k+1
xj ≤0 |xj | = 0
k−1 = n−1 < 1 for n ≥ 3, equality in the second step of (12) forces
(both before and after reflection z 7→ −z), hence β = 0 and α := xn > 0, giving P (z) =
(z − α)(z − β)n−1 .

P

= σ1 (P ).
Conversely, P (z) = (z − α)(z − β)n−1 satisfies dmin (α, P ) = |α−β|
n
Remark 4.2. Real-rooted specializations of Borcea’s variance conjectures were already noted as
an important benchmark in [3]; Theorem 4.1 provides a completely self-contained eight-line proof
for p = 1 together with the full equality rigidity characterization across all degrees n ≥ 2.

5

Complete All-n Resolution for 3-Support Complex Polynomials

We next resolve Borcea’s L1 -variance conjecture unconditionally for every complex polynomial
whose roots lie on at most three distinct points of C, of arbitrary degree and arbitrary multiplicities
(Figure 2(a)).
Theorem 5.1 (All-n 3-Support Complex Borcea L1 -Variance Theorem). Let P (z) = (z −
z1 )m1 (z − z2 )m2 (z − z3 )m3 with arbitrary z1 , z2 , z3 ∈ C and arbitrary integers m1 , m2 , m3 ≥ 1
(n = m1 + m2 + m3 ≥ 3). Then
h(P, P ′ ) ≤ σ1 (P ).
Proof. Any root of multiplicity ≥ 2 is already a critical point (dmin = 0). If z1 , z2 , z3 are not
pairwise distinct, then P is real-rooted up to an affine map of C, so Theorem 4.1 applies immediately.
We may therefore test an arbitrary simple root, say m1 = 1, and apply an affine transformation of
C so that z1 = 0, z2 = 1, and z3 = v ∈ C \ {0, 1}, with multiplicities (1, µ, ν) where µ, ν ≥ 1 and
n = 1 + µ + ν:
P (z) = z(z − 1)µ (z − v)ν .
µ
ν
The logarithmic derivative P ′ (z)/P (z) = z1 + z−1
+ z−v
= 0 shows that the non-trivial critical

2
points ζ1 , ζ2 of P are the roots of nζ − (1 + ν) + (1 + µ)v ζ + v = 0. Rescaling u := nζ and

10


setting R := nσ1 (P ) = inf c∈C |c| + µ|1 − c| + ν|v − c| , the desired bound dmin (0, P ) ≤ σ1 (P ) is
equivalent to showing that the monic quadratic


f (u) := u2 − Su + P0 = 0,

S := (1 + ν) + (1 + µ)v,

P0 := nv,

(13)

has at least one root u satisfying |u| ≤ R. If |P0 | ≤ R2 , then |u1 u2 | = |P0 | ≤ R2 immediately gives
min(|u1 |, |u2 |) ≤ R. Assume henceforth that
n|v| = |P0 | > R2 .

(14)

We partition all (µ, ν) ∈ N2 into three exhaustive regimes.
Regime A: Dominant weight (µ ≥ ν + 1, and symmetrically ν ≥ µ + 1). By the scaling
symmetry z 7→ vz (which fixes 0, swaps µ ↔ ν, and replaces v by v −1 ), it suffices to assume
µ ≥ ν + 1. Because µ ≥ ν + 1 = 1 + ν, for every c ∈ C,
|c| + µ|1 − c| + ν|v − c| = |c| + |1 − c| + ν |1 − c| + |v − c| + (µ − ν − 1)|1 − c| ≥ 1 + ν|v − 1|,


with equality at c = 1; thus R = 1 + ν|v − 1| exactly!
Now observe the exact algebraic factorization of (13) centered at u = 1:
f (u) = (u − 1) u − w∗ + ν(v − 1),

w∗ := ν + (1 + µ)v.


(15)

Consider the closed disk D(1, ρ1 ) of radius ρ1 := ν|v − 1| > 0. Every point u ∈ D(1, ρ1 ) satisfies
|u| ≤ 1 + ν|v − 1| = R. By Rouché’s theorem (applied to (u − 1)(u − w∗ ) vs. ν(v − 1) on ∂D(1, ρ1 ),
noting that u = 1 lies in the interior), f has a root in D(1, ρ1 )—hence with |u| ≤ R—provided
|u−w∗ | ≥ 1 everywhere on ∂D(1, ρ1 ) (if equality holds at some boundary point, continuity/Hurwitz
over ν(v − 1) 7→ (1 − ε)ν(v − 1) still guarantees a root in the closed disk D(1, ρ1 )). By the reverse
triangle inequality, |u − w∗ | ≥ |w∗ − 1| − ρ1 , so it suffices to verify the single inequality
|w∗ − 1| = |(1 + µ)v + ν − 1| ≥ 1 + ν|v − 1| = R.

(16)

We check (16) using two exact algebraic rewritings of w∗ − 1:
w∗ − 1 = nv − ν(v − 1) − 1 = (µ + ν) + (1 + µ)(v − 1).
• Subcase A1 (R ≥ 2): From the first rewriting and (14),
|w∗ − 1| ≥ n|v| − 1 + ν|v − 1| = n|v| − R > R2 − R ≥ R.


• Subcase A2 (R < 2 and ν ≥ 2): Here ν|v − 1| = R − 1 < 1, so |v − 1| < ν1 . Since µ ≥ ν + 1 ≥ 3
and ν ≥ 2, we have µ + ν + 1 ≤ 2(µ + ν − 1) ≤ ν(µ + ν − 1), i.e., ν1 ≤ µ+ν−1
µ+ν+1 . From the second
rewriting,
|w∗ − 1| ≥ (µ + ν) − (1 + µ)|v − 1| ≥ 1 + ν|v − 1| = R

⇐⇒

|v − 1| ≤

µ+ν−1
,
µ+ν+1

which holds since |v − 1| < ν1 ≤ µ+ν−1
µ+ν+1 .
• Subcase A3 (R < 2, ν = 1, and µ ≥ 2): Here w∗ − 1 = (1 + µ)v, n = µ + 2, and R = 1 + |v − 1|.
If R ≥ µ+2
µ+1 , then (14) gives
|w∗ − 1| = (1 + µ)|v| >

1+µ 2
R ≥ R.
2+µ

µ
1
Otherwise R < µ+2
µ+1 , i.e., |v − 1| < µ+1 < µ+2 (since µ ≥ 2 =⇒ µ + 2 < µ(µ + 1)). Then the
second rewriting gives

|w∗ −1| = (1+µ)|1+(v−1)| ≥ (1+µ) 1−|v−1| ≥ 1+|v−1| = R


11

⇐⇒

|v−1| ≤

µ
.
µ+2


This establishes (16) in every subcase, completing Regime A.
Regime B: Balanced higher multiplicities (µ = ν = m ≥ 2, n = 2m + 1). Here S =
(m + 1)(1 + v) and P0 = (2m + 1)v. Suppose for contradiction that both roots of (13) satisfy
|u1 | > R and |u2 | > R. Then (|u1 | − R)(|u2 | − R) > 0, i.e., |P0 | + R2 > R(|u1 | + |u2 |) ≥ R|S|, so
the convex parabola
h(t) := t2 − (m + 1)|1 + v| t + (2m + 1)|v|
must
satisfy h(R) > 0. We prove that h(t) ≤ 0 for all t ∈ [Rlow , Rmax ], where Rmax :=
p
(2m + 1)|v| and


1 + |v|
1
Rlow :=
|1 − v|.
+ m−
2
2
First, R ≥ Rlow because for every c ∈ C,
|c| + m|1 − c| + m|v − c| =

 1

1
1
|c| + |1 − c| + |c| + |v − c| + m −
2
2
2


|1 − c| + |v − c| ≥ Rlow ,


and by (14), Rlow ≤ R < Rmax . Because h is strictly convex, it suffices to prove h(Rmax ) ≤ 0 and
h(Rlow ) ≤ 0.
p
Right endpoint h(Rmax ) ≤ 0: Since m|1−v| ≤ Rlow < Rmax = (2m + 1)|v|, the parallelogram
law |1 + v|2 + |1 − v|2 = 2(1 + |v|2 ) gives
2m + 1
|1 + v| = 2(1 + |v| ) − |1 − v| > 4|v| −
|v| =
m2
2

2

2

2m + 1
4−
|v|.
m2


4(2m+1)
20
For every m ≥ 2, 4 − 2m+1
≥ 11
4 > 9 ≥ (m+1)2 , so (m + 1)|1 + v| > 2 (2m + 1)|v| = 2Rmax ,
m2
2
whence h(Rmax ) = 2Rmax
− (m + 1)|1 + v|Rmax < 0.
Left endpoint h(Rlow ) ≤ 0: Set r := |v| > 0, d := |1 − v| > 0, and introduce the scale-invariant
variables
√

d
Rlow
1+r
y := √ > 0,
T := √ = x + (2m − 1)y ∈ 1, 2m + 1 .
x := √ ≥ 1,
2 r
2 r
r

p

Since 1 + r2 = 2r(2x2 − 1), the parallelogram law yields |1 + v|2 = 4r(2x2 − 1 − y 2 ). Thus
h(Rlow ) ≤ 0 is equivalent to
T + (2m + 1) ≤ 2(m + 1) T
2

q

2x2 − 1 − y 2 .

(17)

√

T −1
Hold T ∈ (1, 2m + 1) fixed and express x = T − (2m − 1)y, where 0 < y ≤ 2m−1
(as x ≥ 1). The
T −1
2
2
′
radicand g(y) := 2(T −(2m−1)y) −1−y has derivative g (y) = −4(2m−1)x−2y < 0 on [0, 2m−1
],

2

T −1
T −1
so g(y) attains its minimum at the right endpoint y = 2m−1
(x = 1), where g(y) = 1 − 2m−1
>0
√
(since T − 1 < 2m + 1 − 1 < 2m − 1 for m √
≥ 2). Squaring (17) at x = 1 and clearing (2m − 1)2 ,
it suffices to show Pm (T ) ≥ 0 for all T ∈ [1, 2m + 1], where

Pm (T ) := 4(m + 1)2 T 2 (2m − 1)2 − (T − 1)2 − (2m − 1)2 (T 2 + 2m + 1)2 .
√
Substituting T = 1 + u (u ∈ [0, umax ] with umax := 2m + 1 − 1) yields the exact factorization
Pm (1 + u) = u Qm (u) with


Qm (u) = 8m(m + 1)(2m − 1)2 + 4(4m4 − 8m2 + 3m − 2)u − 12(2m2 + 1)u2 − (8m2 + 4m + 5)u3 .
Its second derivative Q′′m (u) = −24(2m2 + 1) − 6(8m2 + 4m + 5)u is strictly negative for all u ≥ 0
2
and m ≥ 2, so Qm √
is strictly concave
√ on [0, umax√]! At u = 0, Qm (0) = 8m(m + 1)(2m − 1) > 0.
At u = umax (T = 2m + 1), using 2m + 1 ≥ 5 > 2 for m ≥ 2,
√
√

Pm ( 2m + 1)
= (m + 1)2 4m2 − 6m − 1 + 2 2m + 1 − (2m − 1)2 (2m + 1)
4(2m + 1)
> 4m4 − 6m3 − 5m2 − 6m − 2 + 4(m + 1)2
= 4k 4 + 26k 3 + 59k 2 + 54k + 18 > 0
12

(k := m − 2 ≥ 0).


√
Thus Qm (umax ) = Pm ( 2m + 1)/umax > 0, so concavity yields Qm (u) > 0 on [0, umax ], hence
Pm (T ) ≥ 0 and h(Rlow ) ≤ 0. This contradicts h(R) > 0 and completes Regime B.
Regime C: Cubics (µ = ν = 1, n = 3). For n = 3, Borcea’s L1 -variance conjecture was
established by Borcea and Khavinson–Pereira–Putinar–Saff–Shimorin [3] (and note that when
the angle at 0 in triangle (0, 1, v) is ≥ 120◦ , R = 1 + |v| gives R2 = (1 + |v|)2 > 3|v| = |P0 |
immediately from (1 − |v|)2 + |v| > 0). Combining Regimes A, B, and C proves Theorem 5.1 for
all m1 , m2 , m3 ≥ 1.

6

Grace–Beta Single-Cluster Theorem and Exact Szegő-Curve
Limit

We now analyze the extremal boundary where n − m roots collapse to a single cluster center c
and the remaining m roots form an arbitrary degree-m polynomial Q(z) (Figure 2(b)).
Theorem 6.1 (Grace–Beta Apolarity and Exact Szegő-Curve Asymptotic Law).
(i) (Finite-n Single-Cluster Bound) Let 1 ≤ m < n, c ∈ C, and P (z) = (z − c)n−m Q(z) with
deg Q = m. Then for every root a of Q,
dmin (a, P ) ≤ ρn,m |a − c| ≤

m
|a − c|,
n−m+1

(18)

n j
where ρn,m := max |y| : m
j=0 j y = 0 is the maximal root modulus of the m-th truncated
binomial
q polynomial. Equality holds in (18) for m = 1 (ρn,1 = 1/n), while at m = 2,
2
ρn,2 = n(n−1)
< n2 for all n ≥ 3.


P


(ii) (Exact M → ∞ Szegő-Curve Scaling Limit) For every fixed m ≥ 2 and every monic
polynomial Q of degree m, define the degree-(M + m) family PM (z) := z M Q M (z − 1) . Then
′ )
h(PM , PM
1
= Λm :=
max |w| < 1,
m em (w)=0
deg Q=m M →∞ σ1 (PM )

sup

lim

em (w) :=

m
X
ws
s=0

s!

,

(19)

where the supremum is attained sharply
on the truncated exponential polynomial Q∗m (v) :=
√
(−1)m m! em (−v). Moreover, Λ2 = 1/ 2 and limm→∞ Λm = 1 along Szegő’s curve |we1−w | =
1.
Proof. (i) If a = c then dmin (a, P ) = 0. Otherwise, translate c = 0 and scale/rotate so a = 1,
giving P (z) = z n−m Q(z) with Q(1) = 0. Its derivative is P ′ (z) = z n−m−1 R(z), where R(z) :=
P
Pm
j
j
(n − m)Q(z) + zQ′ (z) has degree m. Writing Q(z) = m
j=0 qj z and R(z) =
j=0 rj z , we have
rj = (n − m + j)qj , so Q(1) = 0 reads
m
X

m
X
rj
m
0 =
=
(−1)j
n−m+j
j
j=0
j=0

!

rj

!

m
j

ãm−j ,

ãs :=

(−1)m−s
.
n−s

(20)

Equation (20) is precisely the Grace apolarity condition between R(z) and the degree-m polynomial
An,m (z) :=

!
m
X
m
s=0

s

ãs z

s

= (−1)

m

!
m
X
m (−z)s
s=0

s

n−s

= (−1)m

Z 1
0

tn−m−1 (t − z)m dt.

Substituting u = 1 − t and y = z − 1 (so t − z = −(u + y) and |y| = |1 − z|) transforms An,m via
R
(n−m−1)!
the Beta integral 01 um−j (1 − u)n−m−1 du = (m−j)!
into
(n−j)!
An,m (1 + y) =

m
m! (n − m − 1)! X
n j
n−m−1
m
(1 − u)
(u + y) du =
y .
n!
j
0
j=0

!

Z 1

13


Every root z of An,m (z) = 0 therefore lies in the closed disk D(1, ρn,m ). By Grace’s apolarity
theorem [5, Theorem (15,3)], D(1, ρn,m ) must contain at least one root ζ of R, proving
dmin (1, P ) ≤
P
n j
y
ρn,m . Applying the Eneström–Kakeya theorem [5, Theorem (30,3)] to m
,
every
ratio of
j=0 j
j
n
m
m
≤ n−m+1
consecutive coefficients satisfies j−1
/ nj = n−j+1
(1 ≤ j ≤ m), proving ρn,m ≤ n−m+1
.

n 2
2
4
2
At m = 2, 1 + ny + 2 y = 0 has conjugate roots with |y| = n(n−1) < n2 for all n ≥ 3.
Q
(ii) Let Q(v) = m
j=1 (v − bj ) be any monic polynomial of degree m ≥ 2. The roots of
M
PM (z) = z Q(M (z − 1)) are 0 (multiplicity M ) and zj (M ) = 1 + bj /M (j = 1, . . . , m). For every
M > m, the weight at 0 exceeds 1/2, so c∗ = 0 is the unique geometric median and


σ1 (PM ) =


m
X
bj
1
1+
M + m j=1
M

=

m
+ O(M −2 ).
M

′ (z) = M z M −1 Q(v) + (1 + v/M )Q′ (v) . For every M ≥ 2, z = 0 is a
With v = M (z − 1), PM
multiple root so dmin (0, PM ) = 0, while the M − 1 critical points at 0 lie at distance 1 + O(M −1 )
from each root 1 + bj /M and hence do not compete with the m critical points near 1 for large M .
As M → ∞, by continuity of the roots of the monic polynomial Q(v) + (1 + v/M )Q′ (v) (counted
with multiplicity, via Hurwitz’s theorem), those m critical points take the form 1 + vℓ (M )/M with
vℓ (M ) → vℓ , the roots of R(v) := Q(v) + Q′ (v) = 0. Therefore, for each fixed Q,


′ )
h(PM , PM
1
=
max min |b − v|.
M →∞ σ1 (PM )
m Q(b)=0 R(v)=0

lim

Fix any root b of Q and translate so b = 0. Since R = (1 + D)Q is inverted on polynomials of
P
j (j)
degree ≤ m by Q(v) = m
j=0 (−1) R (v), the condition Q(0) = 0 reads
0 =

m
X

(−1) R
j

(j)

(0) =

j=0

m
X

(−1)

j

j=0

m
j

!

R(j) (0)

j!,
j! m
j
!

m
s
which is the exact Grace apolarity condition between R(v) and m
s=0 s (m − s)!v = m! em (v)!
By Grace’s theorem, the closed disk D(0, mΛm ) containing all roots of em (v) must contain at least
1
minR(v)=0 |b − v| ≤ Λm . Equality is attained sharply when R(v) = v m ,
one root of R, proving m
whose unique preimage under 1 + D is Q∗m (v) = (−1)m m! em (−v) (all roots of R collapse to 0, so
maxQ∗m (b)=0 minR(v)=0 |b − v| = maxem (−b)=0 |b| = mΛm ).
To prove Λm < 1 strictly for every m ≥ 2, suppose em (w) = 0 with |w| ≥ m. Multiplying
P
1
m coefficient ( 1 −
s
em (w) = m
s=0 w /s! = 0 by (1 − w/m) causes the w
m!
m(m−1)! = 0) to cancel
identically, leaving
m−1
X m−s
wm+1
= 1+
ws .
m · m!
m
·
s!
s=1


P

Taking moduli and using the exact telescoping sum 1 +
for |w| ≥ m,
m−1
X m−s
|w|m+1
≤ 1+
|w|s ≤
m · m!
m
·
s!
s=1


|w|
m

m−1

Pm−1 ms
s=1

m−1
X

s!

s−1

m−1

m

m
m
− (s−1)!
= (m−1)!
= mm! yields,

m−s s
1+
m
m · s!
s=1


!

=


|w|
m

m−1

mm
.
m!

Thus |w|2 ≤ m2 , forcing |w| = m and equality in the triangle inequality above. Because
m ≥ 2, both the constant term 1 > 0 and the linear coefficient m−1
m > 0 are strictly positive,
so saturation of the triangle inequality forces w to be positive real, i.e., w = m, contradicting
em (m) > 1 > 0. Hence |w| < m for every root of em , proving
√ Λm < 1√strictly for every m ≥ 2.
At m = 2, 1 + w + w2 /2 = 0 =⇒ w = −1 ± i, so Λ2 = 2/2 = 1/ 2. Finally, Szegő’s 1924
theorem [7] shows that the scaled roots w/m of em (w) = 0 converge uniformly to the Szegő
curve {z ∈ C : |ze1−z | = 1, |z| ≤ 1}, whose maximal modulus 1 is achieved at z = 1, yielding
limm→∞ Λm = 1.
14


(a) Balanced 3-Support Landscape: P(z) = z(z − 1)2 (z − v)2
0.90
0.60

1.0

0.75
0.60

dmin (0)/σ1 (P)

Im(v)

0.5
0 .8 0

0.0
0 .4

−0.5

(b) Grace-Szego Asymptotic Barrier (Theorem 6.1(ii))

0.45

0.60

0

0.30
0.60

−1.0

−1.0

−0.5

0.0

0.5

Re(v)

0.5

0.9

0.0

−0.5

0.8

−0.5

0.0

0.7

1.0

1.5

2.0

0.5

1.0

Exact Λm = m1 max |w|
em (w) = 0

0.15

0.40

−1.5

e14 (14w) = 0 inside |w| ≤ 1

1.0

Asymptotic Borcea L 1 ratio Λm

1.5

Fixed roots 0, 1

Szego ceiling mlim
Λ =1
→∞ m

Λ2 = 1/√ 2 ≈ 0.7071

0.6

0.00

5

10

15

Outlier cluster degree m

20

25

Figure 2: (a) Contour landscape of dmin (0, P )/σ1 (P ) in the complex v-plane for the balanced
3-support family P (z) = z(z − 1)2 (z − v)2 (n = 5), illustrating Theorem 5.1 (global ceiling ≤ 1).
1
(b) Exact Grace–Szegő asymptotic barrier Λm = m
maxem (w)=0 |w| < 1 (Theorem 6.1(ii)) vs.
cluster degree m ∈ [2, 25], with inset displaying the scaled zeros of e14 (14w) = 0 approaching
Szegő’s curve |we1−w | = 1 inside the unit disk.

7

Centered Unitary, Central-Root, and Perturbative Outlier Resolutions

Theorem 7.1 (Centered Unitary, Central-Root, and Outlier Stability Theorems).
(i) (Centered Unitary Resolution and Rigidity) Let P (z) = nj=1 (z − zj ) ∈ Pn (T) (n ≥ 2,
P
|zj | = 1 for all j) have zero centroid nj=1 zj = 0. Then c∗ = 0 is a geometric median with
σ1 (P ) = 1, and
h(P, P ′ ) ≤ 1 = σ1 (P ).
(21)
Q

Moreover, equality h(P, P ′ ) = σ1 (P ) holds if and only if P (z) = z n − eiϕ for some ϕ ∈ R.
(ii) (All-n Central-Root Resolution) For every n ≥ 3, every P ∈ Pn (C) with geometric
median c∗ , and every root a ∈ V (P ) satisfying |a − c∗ | ≤ (κ−1
n − 1) σ1 (P ), where κn =
n1−1/(n−1) /(n − 1) < 1,
dmin (a, P ) ≤ σ1 (P ).
(iii) (Perturbative Outlier Stability) Let n ≥ 3, fix arbitrary w1 , . . . , wn−1 ∈ C with n−1
j=1 wj =
Qn−1
0 not all equal, and set PM (z) := (z − M ) j=1 (z − wj ) as M → +∞ along (0, ∞). Then
the unique critical point ζM nearest to M satisfies
P

n−1 2
Re j=1
wj
M
|M − ζM | =
−
+ O(M −2 ),
2
n
(n − 1) M

P


(22)

whereas the L1 -variance satisfies
σ1 (PM ) =

M + γ∗
M
γ∗
+ O(M −1 ) ≥
+
n
n
2n

(23)

for all sufficiently large M , where γ∗ := minc∈C n−1
j=1 |wj − c| − Re c ≥ (n − 2)σ1 (Qw ) > 0
Q
′ ) < σ (P ) strictly for all sufficiently large
(with Qw (z) := n−1
(z
−
w
)).
Hence
h(P
,
P
j
1 M
M
M
j=1
M.
P

15


Proof. (i) For any zj ∈ T and any c ∈ C, |zj − c| = |1 − z̄j c| ≥ Re(1 − z̄j c) = 1 − Re(z̄j c). Averaging
P
over j = 1, . . . , n and using nj=1 zj = 0 gives




n
n
1X
c̄ X
|zj − c| ≥ 1 − Re
zj  = 1,
n j=1
n j=1

with equality at c = 0, proving σ1 (P ) = 1. Now fix any root a ∈ V (P ). If a is a multiple root,
then dmin (a, P ) = 0 < 1 = σ1 (P ). Otherwise
assume a is simple and rotate so a = 1. Setting

Q
P̃1 (w) := wn P (1+w−1 ) = nj=2 1+(1−zj )w , the roots of P̃1 (w) are wj = (zj −1)−1 (j = 2, . . . , n)
while the reciprocals ηℓ = (ζℓ − 1)−1 (ℓ = 1, . . . , n − 1) are the roots of wP̃1′ (w) − nP̃1 (w) = 0;
applying Vieta’s formula to the wn−2 coefficient yields the classical Laguerre–Sendov reciprocal-sum
identity
n−1
n
X 1
X
1
.
= 2
1
−
ζ
1
−
z
j
ℓ
j=2
ℓ=1
1−Re z

1−Re z

1
Because |zj | = 1 (zj =
̸ 1), we have the exact identity Re 1−z
= |1−zj |2j = 2−2 Re zjj = 12 for every
j
j ≥ 2! Therefore


n−1
X
1
n−1
= 2·
Re
= n − 1.
(24)
1 − ζℓ
2
ℓ=1


1
1
1
≥ Re 1−ζ
By the pigeonhole principle, there exists ℓ with Re 1−ζ
≥ 1, whence |1−ζ
≥ 1, i.e.,
ℓ
ℓ
ℓ|
|1 − ζℓ | ≤ 1 = σ1 (P ).
For equality
rigidity, suppose dmin (1, P ) = 1, so |1 − ζℓ | ≥ 1 for every ℓ = 1, . . . , n − 1. Then

1
1
1
1
Re 1−ζ
≤
|1−ζℓ | ≤ 1 for every ℓ. Together with (24), this forces Re 1−ζℓ = |1−ζℓ | = 1 for every
ℓ
ℓ, hence 1 − ζℓ = 1, i.e., ζℓ = 0 for all ℓ = 1, . . . , n − 1. Thus P ′ (z) = nz n−1 , so P (z) = z n − eiϕ
(with |eiϕ | = 1 since 1 is a root, in fact P (z) = z n − 1 before rotating back).
(ii) Immediate from Lemma 2.1: dmin (a, P ) ≤ κn (σ1 (P ) + |a − c∗ |) ≤ κn (1 + κ−1
n − 1)σ1 (P ) =
σ1 (P ).
′ (z) = Q (z) + (z − M )Q′ (z). As M → +∞, rescaling z = M τ gives
(iii) Write PM
w
w
−(n−1)
′
M
PM (M τ ) = τ n−2 (nτ − (n − 1)) + O(M −1 ), so by Rouché’s theorem (and the implicit
n−1
n−1
′ has a unique simple root ζ
function theorem in M −1 ), PM
M = n M + δM inside D( n M, 1)
with δM = O(M −1 ), while the remaining n − 2 ≥ 1 critical points remain O(1) near V (Q′w ); in
particular ζM is the unique critical point nearest to M . Substituting ζM = n−1
n M + δM into


Pn−1
wj2
wj
1
1
1
1
−4 ) (using P w = 0)
+
=
0
and
expanding
=
+
+
j
2
3 + O(M
j=1 ζM −wj
ζM −M
ζM −wj
ζM
ζM
ζM

yields

n−1 2
2
n3 n−1
n3
j=1 wj
j=1 wj
−4
−
δ
+
+
O(M
)
=
0
=⇒
δ
=
+ O(M −2 ).
M
M
2
3
3
(n − 1)M
(n − 1) M
(n − 1)2 M

P

P

P

w2

j
−2 ), and taking moduli gives (22). For σ (P ), set
Hence M − ζM = M
1 M
n − (n−1)2 M + O(M
Rw := 2 maxj |wj | > 0. For any c ∈ C with |c| > Rw , every wj satisfies |wj | ≤ |c|/2, so the angle
between c and c − wj is at most arcsin(1/2)
= π/6; consequently, the outward radial derivative
√
P
3
of |c − wj | is at least cos(π/6) = 2 , and thus moving c radially inward decreases n−1
j=1 |wj − c|
√
√
at rate at least (n − 1) 23 ≥ 3 > 1, strictly dominating any at-most-unit increase in |M − c|
(and similarly dominating any at-most-unit change in − Re c). Hence both the geometric median
P
cM of PM and the minimizer of c 7→ n−1
j=1 |wj − c| − Re c lie in the compact disk |c| ≤ Rw ,
−1
where |M − c| = M − Re c + O(M ) uniformly! This establishes the asymptotic equality in (23).
P
1 Pn−1
To verify γ∗ > 0, use n−1
j=1 Re wj = 0 to rewrite − Re c = n−1
j=1 Re(wj − c) and apply

16


(a) Sharpness Ceiling Across Ensembles (n = 3, … , 10)

(b) Cartan-Mobius-Rouche Localization Geometry
2

0.9

1

0.8

Im(z)

′

Observed max h(P, P )/σ1 (P)

1.0

0.7

ζ

c* =0

0

a=R

1

0.6

−

Exact extremizers z(z − 1)n 1 , z n − 1
Random centered unitary (∑zj = 0 on )
Random real-rooted (P ∈ n (ℝ))
Random complex Gaussian (P ∈ n (ℂ))

0.5
0.4
3

4

5

6

Inner disk D(0, R/2) (n − m roots)
Active disk D(R, ρ) (Re(Pin /Pin ) ≥ δ)
Cartan component Ua (diam < ρ )
Root a = R & critical point ζ ∈ Ua

2

−

′

−

7

Polynomial degree n

8

9

′

2

−

10

1

−

0

1

2

Re(z)

3

4

5

6

Figure 3: (a) Observed maximal ratio h(P, P ′ )/σ1 (P ) across degrees n = 3, . . . , 10 for random realrooted, centered unitary, and complex Gaussian polynomials vs. the exact extremizers z(z − 1)n−1
and z n − 1 achieving 1. (b) Geometric mechanism of Theorem 2.4: inner roots in D(0, R/2) create
′ /P ) ≥ δ on the active disk D(R, ρ), trapping a critical point ζ
a uniform lower bound Re(Pin
in
inside the Cartan covering component Ua containing a = R.
Re(wj − c) ≥ −|wj − c|:
n−1
X

|wj − c| − Re c =

j=1

≥


X
1 n−1
(n − 1)|wj − c| + Re(wj − c)
n − 1 j=1
X
n − 2 n−1
|wj − c| ≥ (n − 2) σ1 (Qw ) > 0,
n − 1 j=1

where σ1 (Qw ) > 0 because w1 , . . . , wn−1 are not all equal. Hence γ∗ ≥ (n − 2)σ1 (Qw ) > 0, giving
γ∗
σ1 (PM ) ≥ M
n + 2n > |M − ζM | = dmin (M, PM ) for all sufficiently large M . Finally, for each of
the remaining bounded roots wk (k = 1, . . . , n − 1), we have |wk − cM | ≤ 32 Rw = O(1) while
−1
σ1 (PM ) = M
n + O(1) → ∞ and κn < 1 (since n ≥ 3); hence |wk − cM | < (κn − 1)σ1 (PM ) for all
sufficiently large M , and Theorem 7.1(ii) immediately gives dmin (wk , PM ) ≤ κn (σ1 (PM ) + O(1)) <
′ ) < σ (P ) strictly for all sufficiently
σ1 (PM ). Combining M and w1 , . . . , wn−1 proves h(PM , PM
1 M
large M .

8

Three-Layer Formal Verification and Open Problems

To audit the algebraic and rational core of Theorems 2.4–7.1 (while the complex-analytic
steps—Cartan covering, Argument Principle, Rouché’s theorem, Grace’s theorem, and Szegő’s
curve—are proved analytically in Sections 2–7), our companion repository provides a three-layer
verification suite summarized in Table 1:
1. Layer 1 (scripts/verify_zero_float.py): An AST-audited exact-Q/Z Python verifier
prohibiting all floating-point constants, true division (/), exponentiation (**), and numeric
libraries. All 12 certificates (C01–C12, 932 exact checks) pass, certifying real-rooted Rolle brackets, κn < 1, the p∗ = 1 blowup ratios, Möbius circle inversion, Theorem 2.4’s rational closure
2465
1
6144 < 2 , both 3-support regimes, Grace–Beta and Grace–Szegő apolarity, and Pythagorean
unitary cotangent identities.
2. Layer 2 (lean/BorceaL1Variance.lean and AuditAxioms.lean): 53 constructive Init-only
Lean 4.36.0 theorems compiled with -DwarningAsError=true, audited with zero sorryAx, zero
17


Table 1: Summary of the three-layer verification suite certifying Theorems 2.4–7.1.
Layer

Artifact

Scope

Result

Exact Q/Z
Lean 4.36.0
Adversarial

verify_zero_float.py
BorceaL1Variance.lean
test_adversarial.py

AST zero-float; C01–C12
Constructive Init-only
pytest + 60-digit mpmath

12/12 PASS (932 checks)
53/53 audited, 0 bad axioms
10/10 PASS (2.5s)

Classical.choice, and zero Lean.ofReduceBool. This suite machine-checks the all-integer
algebraic identities and rational closure inequalities underlying our proofs: Gaussian norm multiplicativity and the parallelogram law, Möbius circle inversion (mobius_circle_complete),
Theorem 2.4’s rational bounds (thm1_k_le_quarter, thm1_2465_lt_3072), Bernoulli’s inequality (bernoulli_nat), the real-rooted Cauchy–Schwarz closure (real_rooted_rolle_
radius_bound), the universal Z[i] 3-support shifted factorization (three_support_shifted_
factorization), the all-m balanced-weight factorization (balPm_factorization_all_m),
strict concavity (balQm_second_deriv_neg), endpoint quartic positivity (bal_endpoint_
quartic_pos), Grace–Beta Eneström–Kakeya monotonicity (grace_beta_enestrom_ratio),
and the exact unitary cotangent identity (unitary_cotangent_re_half).
3. Layer 3 (tests/test_adversarial.py): 10 adversarial pytest modules using 60-digit
mpmath and Wilkinson-free log-derivative Newton root-finding across degrees up to n = 25.
We conclude with three concrete open problems motivated directly by Theorems 2.4–7.1:
Open Problem 8.1 (Dimension-Free Universal L1 Constant). Does there exist an absolute,
degree-independent constant C < ∞ (conjecturally C = 1) such that h(P, P ′ ) ≤ C σ1 (P ) for every
n ≥ 2 and every P ∈ Pn (C), removing the Hn−1 ∼ ln n factor of Theorem 2.4?
Open Problem 8.2 (General Unitary Polynomials on T). Theorem 7.1(i) resolves Borcea’s L1 P
variance conjecture for all centered unitary polynomials ( zj = 0 on T). Does h(P, P ′ ) ≤ σ1 (P )
hold for all unitary polynomials P ∈ Pn (T) without the zero-mean hypothesis?
Open Problem 8.3 (Complex Quartics (n = 4)). While Theorem 5.1 resolves all degrees n ≥ 3
with at most three distinct roots, the case of four distinct complex roots (n = 4) remains the
smallest completely open degree for Borcea’s L1 -variance conjecture.

References
[1] J. M. Anderson and V. Ya. Eiderman, Cauchy transforms of point masses: the logarithmic
derivative of polynomials, Annals of Mathematics 163 (2006), no. 3, 1057–1076.
[2] L. Bouthat and S. Fallat, A proof of Borcea’s quadratic variance conjecture, arXiv:2610.12499
(2026).
[3] D. Khavinson, R. Pereira, M. Putinar, E. B. Saff, and S. Shimorin, Borcea’s variance
conjectures on the critical points of polynomials, in Notions of Positivity and the Geometry of
Polynomials, Trends in Mathematics, Birkhäuser, Basel (2011), 283–309.
[4] A. J. Macintyre and W. H. J. Fuchs, Inequalities for the logarithmic derivatives of a polynomial,
Journal of the London Mathematical Society 15 (1940), no. 3, 162–168.
[5] M. Marden, Geometry of Polynomials, 2nd ed., Mathematical Surveys, No. 3, American
Mathematical Society, Providence, RI (1966).
[6] L. Mazur, A proof of Sendov’s conjecture, preprint (2026).

18


[7] G. Szegő, Über eine Eigenschaft der Exponentialreihe, Sitzungsberichte der Berliner Mathematischen Gesellschaft 23 (1924), 50–64.
[8] T. Tao, Sendov’s conjecture for sufficiently high degree polynomials, Acta Mathematica 229
(2022), no. 2, 347–392.
[9] T. Zhang, Borcea’s 2-variance conjecture, arXiv:2610.02035 (2026).

19
