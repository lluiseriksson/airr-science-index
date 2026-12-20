# Sharper All-Dimension Komlós Discrepancy Bounds via Log-Concave z-Shifted Fiber-Weighted Epigraph Lifts and Two-Sided Cosine-Transform Fourier Enclosures

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5Q8FWAWMWD8TN986/](https://airr.science/papers/ARR-2026-5Q8FWAWMWD8TN986/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5Q8FWAWMWD8TN986/ARR-2026-5Q8FWAWMWD8TN986-v2.pdf](https://airr.science/papers/ARR-2026-5Q8FWAWMWD8TN986/ARR-2026-5Q8FWAWMWD8TN986-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5Q8FWAWMWD8TN986` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Convex Geometry, Harmonic Analysis, Discrepancy Theory
- **Keywords:** Komlos discrepancy constant, Vector balancing, Log-concave epigraph lift, Steiner-epigraph barycenter induction, Cosine-transform Fourier enclosure, Chebyshev first variation, Zero-float exact verification, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265q8fwawmwd8tn986.v2](https://n2t.net/ark:/77985/a1arr20265q8fwawmwd8tn986.v2)

## How to Cite

> Lluis Eriksson (2026). Sharper All-Dimension Komlós Discrepancy Bounds via Log-Concave z-Shifted Fiber-Weighted Epigraph Lifts and Two-Sided Cosine-Transform Fourier Enclosures. AIRR.SCIENCE, ARR-2026-5Q8FWAWMWD8TN986 (v2). https://airr.science/papers/ARR-2026-5Q8FWAWMWD8TN986/

```bibtex
@article{arr_2026_5q8fwawmwd8tn986,
  author  = {Lluis Eriksson},
  title   = {{Sharper All-Dimension Komlós Discrepancy Bounds via Log-Concave z-Shifted Fiber-Weighted Epigraph Lifts and Two-Sided Cosine-Transform Fourier Enclosures}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5Q8FWAWMWD8TN986 (v2)},
  url     = {https://airr.science/papers/ARR-2026-5Q8FWAWMWD8TN986/},
}
```

## Abstract

Let C_24:= sup_{n,d>=1} sup_{||v_j||_2<=1} min_{eps in {-1,1}^n} ||sum_{j=1}^n eps_j v_j||_infty denote the universal Komlos discrepancy constant. Following the landmark resolution of the Komlos conjecture by Guo, Fang, and Lu (C_24 <= 3*sqrt(2*pi) ~ 7.5199, Sept. 2026), Karingula and Lovett established an elementary proof (C_24 <= 36, formalized in Lean 4 by Dahia), and Akbas and Sra (arXiv:2609.27172v2, Sept. 29, 2026) sharpened the constant to C_AS = 6.9012574... < 6.9013 via a uniform-fiber convex epigraph lift combined with a Gaussian comparison for the product-cosine density p_C(x) = prod_{j=1}^d C^{-1} cos^2(pi x_j / (2C)) 1_{|x_j|<C}. We prove that uniform fiber weighting is strictly suboptimal and establish the unconditional all-dimension bound C_24 <= 683885/100000 = 6.83885 < 68389/10000 = 6.8389 for every d >= 1 and every n >= 1, improving Akbas-Sra by > 0.0624 and the previously Lean-verified bound by 5.26x. Our proof introduces four components: (1) a log-concave z-shifted fiber-weighted epigraph lift replacing J_y = {s in (-3,3): y + su in C} with J~_y = {s in (-3,3): y + su + (log w(s)) e_z in C} for any even continuous log-concave probability density w on (-3,3), preserving openness, convexity, upward-closure in z, total measure, exact spatial barycenters, and pointwise weighted-overlap monotonicity O_T(w_1,w_2;(v,0)) >= O_C(w_1,w_2;v); (2) an elementary four-line two-sided cosine-transform Fourier enclosure pairing the Gaussian lower bound A_delta(xi) >= exp(-(1/2)(1+4*xi^2)delta^2) on {cos(xi*kappa) >= 0} with -log A_delta(xi) >= (1+4*xi^2)delta^2 psi(2*lambda*|xi|*delta) (psi(t)=(t-log(1+t))/t^2, lambda=1004/1000 > coth(pi)) on {cos(xi*kappa) < 0}, yielding a dimension-free lower bound valid for all d >= 1; (3) exact double diagonal cancellation for the truncated Gaussian weight w_a(s) = Z_a^{-1} exp(-a s^2), collapsing both 2D integrals analytically to smooth 1D integrals (since C > 6 implies r < pi/2 everywhere) and giving a purely analytic, computer-free Chebyshev proof that C_24 < C_AS; and (4) machine-checked verification via a standalone zero-float exact-Z interval verifier (AST_AUDIT: 0/0/0, < 9s), 18 standalone Init-only Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool, 0 Lean.trustCompiler), and 10/10 adversarial pytest tests.

## Full Text

AIRR.SCIENCE · ARR-2026-5Q8FWAWMWD8TN986 v2 [Mathematics] 10 Dec 2026

Sharper All-Dimension Komlós Discrepancy Bounds
via
Log-Concave z-Shifted Fiber-Weighted Epigraph Lifts
and Two-Sided Cosine-Transform Fourier Enclosures
Lluis Eriksson
December 10, 2026

Abstract
Pn
Let C24 := supn,d≥1 sup∥vj ∥2 ≤1 minε∈{−1,1}n ∥ j=1 εj vj ∥∞ denote the universal Komlós
discrepancy constant. Following
the landmark resolution of the Komlós conjecture by
√
Guo, Fang, and Lu (C24 ≤ 3 2π ≈ 7.5199, Sept. 2026), Karingula and Lovett established
an elementary proof (C24 ≤ 36, formalized in Lean 4 by Dahia), and Akbas and Sra
(arXiv:2609.27172v2, Sept. 29, 2026) sharpened the constant to CAS = 6.9012574 . . . <
6.9013 via a uniform-fiber convexQepigraph lift combined with a Gaussian comparison for the
πx
d
product-cosine density pC (x) = j=1 C −1 cos2 ( 2Cj )1|xj |<C .
We prove that uniform fiber weighting is strictly suboptimal and establish the unconditional all-dimension bound
C24 ≤

683885
68389
= 6.83885 <
= 6.8389
100000
10000

for every d ≥ 1 and every n ≥ 1, improving Akbas–Sra by > 0.0624 and the previously
Lean-verified bound by a factor of 5.26×. Our proof introduces four components:
1. Log-concave z-shifted fiber-weighted epigraph lift (Theorem 1.1): Replacing
the uniform fiber Jy = {s ∈ (−3, 3) : y + su ∈ C} with the z-shifted fiber Jey = {s ∈
(−3, 3) : y +su+(log w(s))ez ∈ C} for any even continuous log-concave probability density
w on (−3, 3) preserves openness, convexity, upward-closure in z, total measure, exact
spatial barycenters, and pointwise weighted-overlap monotonicity OT (w1 , w2 ; (v, 0)) ≥
OC (w1 , w2 ; v).
2. Elementary two-sided cosine-transform Fourier enclosure (Theorem 1.2):
For unequal weights w1 ̸= w2 , the Plancherel integral acquires an oscillatory factor
2
2
1
cos(ξ log(w1 /w2 )). Pairing the lower bound Aδ (ξ) ≥ e− 2 (1+4ξ )δ on {cos ≥ 0} with a
2 2
four-line elementary upper bound − log Aδ (ξ) ≥ (1 + 4ξ )δ ψ(2λ|ξ|δ) (ψ(t) = (t − log(1 +
2
t))/t
, λ = 1004/1000 > coth π) on {cos < 0} yields a dimension-free lower bound on
R
min(w
1 pC (x), w2 pC (x − h)) dx valid for all d ≥ 1.
Rd
3. Exact diagonal cancellation and computer-free non-stationarity (Theorem 1.3):
2
For the truncated Gaussian fiber weight wa (s) = Za−1 e−as on (−3, 3), the difference
s′ − s cancels identically in both the Gaussian overlap argument and the all-dimension
′
Fourier defect exponent (since C > 6 implies r = π(s2C−s) < π2 everywhere), collapsing
both two-dimensional integrals analytically to smooth, non-oscillatory one-dimensional
d
integrals. By Chebyshev’s inequality, da
h∗ (wa ; CAS ) > 0, giving a purely analytic
a=0
proof that C24 < CAS .
4. Dual-verifier certification and Lean 4.36.0 audit (Section 6): Two zero-codesharing interval verifiers—a standalone zero-float exact-Z verifier (AST_AUDIT: 0/0/0)
68389
and an independent 100-digit mpmath.iv verifier—jointly certify C24 ≤ 683885
100000 and 10000
(with a 6-block intermediate audit table reported in Section 6), while a standalone Initonly Lean 4.36.0 development (0 sorryAx, 0 Classical.choice, 0 native_decide)

1


formally verifies all 18 combinatorial, convex-lifting, backward-unpacking, finite-sum
overlap-monotonicity, algebraic diagonal-cancellation, and rational threshold theorems
(with the continuous measure-theoretic and Fourier ODE steps proved analytically in
Sections 2–4 and stress-tested by 10/10 adversarial pytest checks).

1

Introduction

For vectors v1 , . . . , vn ∈ Rd satisfying ∥vj ∥2 ≤ 1, the Komlós discrepancy problem asks for
the smallest universal constant C24 (independent of both n and d) such that there exist signs
ε1 , . . . , εn ∈ {−1, +1} satisfying
n
X
j=1

(1)

≤ C24 .

ε j vj
∞

Equivalently, C24 = supn,d≥1 sup{disc(A) : A ∈ Rd×n , ∥A∗j ∥2 ≤ 1 ∀j} (recorded as constant C24
in [12]). For decades,
√ the best upper bounds grew with n: O(log n) by Beck [5], Spencer [14],
and Gluskin [7]; O( log n) by Banaszczyk [2] (and algorithmically by Bansal–Dadush–Garg
√[3]);
1/4
e
and O(log
n) by Bansal and Jiang [4]. From below, Kunisky [11] established C24 ≥ 1 + 2 ≈
2.41421.
In September 2026, Guo,√
Fang, and Lu [8] resolved the Komlós conjecture with the dimensionfree upper bound C24 ≤ 3 2π ≈ 7.5199 (followed by a polynomial-time algorithm in [9]),
combining Banaszczyk-style backward convex-body propagation with a directional total-variation
invariant and the product-cosine initialization of Smirnov and Vershynin [13]. Shortly thereafter,
Karingula and Lovett [10] gave an elementary proof yielding C24 ≤ 36 (formally verified in
Lean 4 by Dahia [6]), and Akbas and Sra [1] streamlined the existence argument via an epigraphbarycenter induction (their Lemma 2.5) and a sharp Gaussian comparison for the product-cosine
⊗d
density pC = qC
, where
qC (x) :=

1
πx
cos2
C
2C


1{|x|<C} ,

pC (x) :=

d
Y

qC (xj ).

(2)

j=1

Their uniform fiber lift over s ∈ (−3, 3) yields C24 ≤ CAS = 6.9012574015 . . . < 6.9013, where
CAS is the unique positive root of
!
√ Z 

r 2
π2 r2
3 2π 3
1−
exp −
dr = 1.
(3)
C
3
2C 2
0

1.1

Main results

In this paper, we identify and remove the chief remaining slack in the convex-epigraph induction
of [1]: the assumption of a uniform fiber weight w(s) ≡ 16 on (−3, 3). By encoding an arbitrary
even log-concave fiber density w : (−3, 3) → (0, ∞) directly as a vertical translation (log w(s))ez
in the epigraph coordinate z, we preserve every convex-geometric invariant of the induction while
concentrating fiber mass toward the center s = 0, where translation overlap is strictly larger.
Theorem 1.1 (Log-concave z-shifted fiber-weighted epigraph lift). Let K ⊂ Rd be a bounded,
open, convex, centrally symmetric
set, and let p ∈ C(K) be an even, strictly positive, log-concave
R
probability density on K with K p(x) | log p(x)| dx < ∞. Let w : (−3, 3) → (0, ∞) be any even,
R3
continuous, log-concave probability density with −3
w(s) ds = 1 and inf s∈(−3,3) w(s) > 0. Define
the weighted overlap functional
h∗ (p, w; v) :=

1
2

Z 3 Z 3 Z
−3 −3 Rd

min w(s) p(x), w(s′ ) p(x − (s′ − s)v) dx ds ds′ .


2

(4)


If v1 , . . . , vn ∈ Rd satisfy h∗ (p, w; vj ) ≥ 2 for every j ∈ {1, . . . , n}, then there exist signs
P
ε1 , . . . , εn ∈ {−1, +1} such that nj=1 εj vj ∈ K.
Setting w(s) ≡ 61 recovers
Lemma 2.5 of [1] identically. When w is non-constant, bounding
R
the inner weighted overlap Rd min(w1 pC (x), w2 pC (x − h)) dx uniformly over all dimensions d ≥ 1
requires new analytic input, because the Fourier integrand acquires the sign-changing factor
cos(ξ log(w1 /w2 )). Our second main result provides an elementary, dimension-free two-sided
Fourier enclosure.
Theorem 1.2 (Two-sided cosine-transform Fourier enclosure). Let C > 0, d ≥ 1, h ∈ Rd
P
π|h |
2
with ∥h∥∞ ≤ C, and set δj := 2Cj ∈ [0, π2 ] and r := ( dj=1 δj2 )1/2 = π∥h∥
2C . Let w1 , w2 > 0,
1004
κ := log(w1 /w2 ), and λ := 1000 > coth(π). Define the Gaussian weighted overlap
κ
−r −
2r

κ
−r +
2r

+ w2 Φ N


with OGauss (w1 , w2 ; 0) := min(w1 , w2 ), where ΦN (z) := √12π
and every h with r > 0 and |κ| ≤ π2 ,

Rz

OGauss (w1 , w2 ; r) := w1 ΦN

Z


(r > 0),

(5)

−t2 /2 dt. Then for every d ≥ 1
−∞ e

min w1 pC (x), w2 pC (x − h) dx ≥ OGauss (w1 , w2 ; r)
Rd
√
Z
w1 w2
−
ξ>0
π


| cos(ξκ)|
Uelem (ξ, r) dξ,
ξ 2 + 41
cos(ξκ)<0

(6)

where dmax := min(r, π2 ), ψ(t) := t−log(1+t)
for t > 0, and
t2
Uelem (ξ, r) := exp −(1 + 4ξ 2 ) r2 ψ(2λξ dmax )


!


r2 
2λξdmax − log(1 + 2λξdmax ) .
≤ exp − 2 2
λ dmax

(7)

Specializing Theorems 1.1 and 1.2 to the truncated Gaussian fiber density
2

wa (s) :=

e−as
1
,
Za {|s|<3}

Za :=

Z 3

2

e−as ds

−3

(a > 0),

(8)

triggers a remarkable double algebraic cancellation: the factor t = s′ −s cancels identically in both
the Gaussian overlap argument and the all-dimension Fourier defect exponent (whenever C > 6,
πt
so r = 2C
< π2 everywhere on t ∈ (0, 6) and dmax ≡ r). Consequently, both two-dimensional
integrals collapse analytically to smooth one-dimensional integrals.
Theorem 1.3 (Exact 1D collapse and computer-free non-stationarity of uniform lifts). Let
π
π
aC
2aC
C > 6 and a > 0 satisfy α− := 2C
− aC
π > 0, and set α+ := 2C + π , c := π , and
2
G(u) := uΦN (u) + φN (u) where φN (u) := √12π e−u /2 .
(i) Exact 1D main term: The two-dimensional Gaussian overlap integral equals
1
h∗Gauss (wa ; C) :=
2

=

Z 3 Z 3


−3 −3
Z 3
2

α+ Za

OGauss
−as2

e

π|s′ − s|
wa (s), wa (s );
ds ds′
2C
′

H(s) ds,

0

where H(s) := G(cs) + G(−cs) − G(−3α+ + α− s) − G(−3α+ − α− s).

3


(9)


(ii) Exact 1D all-dimension defect (unit vectors): For any rational partition 1 = m0 <
π
m1 < · · · < mM = 3 of the first negative lobe [ξ0 , 3ξ0 ] and λ = 1004
1000 , if 9a ≤ 2 then for
d
every d ≥ 1 and every unit vector v ∈ R with ∥v∥2 = 1,
h∗ (pC , wa ; v) ≥ h∗Gauss (wa ; C) − E1D (a, C),

(10)

2

where, with τ (m, u) := λmπ
2aCu and g(τ ) := τ − log(1 + τ ),
4
π 2 Za

E1D (a, C) :=
B(u) :=

M
−1 
X
k=0

Z 6
0

a

2

a


1
1
g(τ (mk , u))
−
exp −
mk
mk+1
λ2


2

u e− 4 u 1 − e− 4 (6−u)


+


(11)

B(u) du,

1
g(τ (5, u))
.
exp −
5
λ2


(iii) Purely
analytic proof of C24 < CAS : For any even perturbation η on (−3, 3) with
R3
η
=
0
that is non-constant and non-increasing on [0, 3],
−3


d
h∗Gauss 16 + ϵη; C =
dϵ ϵ=0

where VC (s) :=

R3

−3 ΦN


′

Z 3
−3

η(s) VC (s) ds > 0,

(12)


|
ds′ is strictly decreasing in |s|. Moreover, for every
− π|s−s
2C
2

2

1 λπ
π
, 48C , E1D (a, C) ≤ π722 exp − 24λaC
C > 6 and 0 < a ≤ min 10
, whereas h∗Gauss (wa ; CAS ) =
2 + c1 a + O(a2 ) with c1 > 0; hence C24 < CAS holds purely analytically (without computer
assistance).


Corollary 1.4 (Reduction from ∥vj ∥2 ≤ 1 to unit vectors). If C > 6 and a > 0 satisfy the
hypotheses of Theorem 1.3(ii) together with h∗Gauss (wa ; C) − E1D (a, C) ≥ 2, then for every d ≥ 1,
every n ≥ 1, and every v1 , . . . , vn ∈ Rd with ∥vj ∥2 ≤ 1, there exist signs ε1 , . . . , εn ∈ {−1, +1}
P
such that ∥ nj=1 εj vj ∥∞ < C.
3
Evaluating both independent interval verifiers at the rational parameter a = 100
yields our
quantitative world record.

Theorem 1.5 (Certified all-dimension Komlós upper bound). For every d ≥ 1, every n ≥ 1,
and every v1 , . . . , vn ∈ Rd with ∥vj ∥2 ≤ 1, there exist signs ε1 , . . . , εn ∈ {−1, +1} such that
n
X
j=1

εj v j

<
∞

683885
68389
= 6.83885 <
= 6.8389.
100000
10000

(13)

Consequently, the Komlós discrepancy constant satisfies C24 ≤ 683885
100000 = 6.83885.

2

Proof of Theorem 1.1: Log-Concave z-Shifted Epigraph Lift

We work on Rd × R × Rk with coordinates y = (x, z, η), where x ∈ Rd , z ∈ R, and η ∈ Rk
(k ≥ 0), equipped with the product measure
dνk (x, z, η) := e−z dx dz dη.
Let ez := (0, 1, 0) ∈ Rd × R × Rk denote the unit vector in the z-direction. We say an open set
C ⊂ Rd × R × Rk is upward-closed in z if (x, z, η) ∈ C and z ′ ≥ z imply (x, z ′ , η) ∈ C.

4


Table 1: Progression of unconditional bounds on the Komlós discrepancy constant C24 (C24 ).
Asterisks (∗ ) denote computer-assisted upper bounds without prior formalization of their analytic
core.
Bound on C24
√
1 + 2 ≈ 2.41421
36
3π
√ ≈ 9.42478
3 2π ≈ 7.51988∗
6.9012574 . . . < 6.9013∗
68389/10000 = 6.8389
683885/100000 = 6.83885

Dir.

Reference

Method / Verification

Lower
Upper
Upper
Upper
Upper
Upper
Upper

Kunisky (2023) [11]
Karingula–Lovett / Dahia [10, 6]
Akbas–Sra (2026) [1]
Guo–Fang–Lu (2026) [8]
Akbas–Sra (2026) [1]
This work (Primary)
This work (Sharp)

Unsatisfiable matrices
Elementary lift (Lean 4)
Quadratic Dirichlet energy
Directional TV + cosine
Uniform lift (w ≡ 1/6)
Weighted lift, Z-cert + Lean
Weighted lift, Z-cert + Lean

Definition 2.1 (Weighted overlap of an upward-closed epigraph). For an open convex upwardclosed-in-z set C ⊂ Rd × R × Rk with 0 < νk (C) < ∞, any w1 , w2 > 0, and any shift vector v
with zero z-coordinate, define
1
OC (w1 , w2 ; v) :=
νk (C)

Z

1C y + (log w1 )ez 1C y + v + (log w2 )ez dνk (y).


Rd+1+k


(14)

For the initial epigraph C0 := {(x, z) ∈ K × R : z > − log p(x)}, note that (x, z + log w1 ) ∈
C0 ⇐⇒ e−z < w1 p(x) and (x + v, z + log w2 ) ∈ C0 R⇐⇒ e−z < w2 p(x + v). Integrating e−z dz
over e−z < min(w1 p(x), w2 p(x + v)) gives ν0 (C0 ) = K p(x) dx = 1 and
OC0 (w1 , w2 ; (v, 0)) =

Z
Rd

min w1 p(x), w2 p(x + v) dx.


(15)

Moreover, C0 |z| e−z dz dx ≤ K p(x)(| log p(x)| + 1) Rdx < ∞, K is bounded, and p is even, so
C0 has finite first moment and x-barycenter bC0 ,x = K xp(x) dx = 0.
R

R

Lemma 2.2 (Single-step log-concave z-shifted lift). Let C ⊂
Rd ×R×Rk be open, convex, upwardR
closed in z, with 0 < νk (C) < ∞ and finite first moment C ∥y∥ dνk (y) < ∞. Let w : (−3, 3) →
R3
(0, ∞) be even, continuous, log-concave, with −3
w(s) ds = 1 and mw := inf (−3,3) w > 0. Fix a
d
k
vector u ∈ R × {0} × R and define
Jey :=


s ∈ (−3, 3) : y + su + (log w(s))ez ∈ C ,

T :=


(y, h) ∈ Rd+1+k × R : 0 < h < ℓ(y)

ℓ(y) := |Jey |,

⊂ Rd × R × Rk+1 ,

equipped with dνk+1 (y, h) := dνk (y) dh. Then:
(a) T is open, convex, and upward-closed in z, with νk+1 (T ) = νk (C) and finite first moment.
(b) The barycenter bT = (bT,x , bT,z , bT,η , h∗ ) of T under νk+1 satisfies bT,x = bC,x , bT,η = bC,η ,
and
Z Z

1 3 3
∗
h =
OC w(s), w(s′ ); (s′ − s)u ds ds′ .
(16)
2 −3 −3
(c) For every vector v ∈ Rd × {0} × Rk and every w1 , w2 > 0, extending v to v̄ := (v, 0),
OT (w1 , w2 ; v̄) ≥ OC (w1 , w2 ; v).

(17)

e :=
Proof. (a) Convexity, openness, upward-closure, and measure. Consider the auxiliary set B
{(y, s) ∈ Rd+1+k × (−3, 3) : y + su + (log w(s))ez ∈ C}. Since C is open and (y, s) 7→
e is open. To prove convexity of B,
e let (y1 , s1 ), (y2 , s2 ) ∈ B
e
y + su + (log w(s))ez is continuous, B
and θ ∈ (0, 1), and set y = θy1 + (1 − θ)y2 , s = θs1 + (1 − θ)s2 ∈ (−3, 3). By convexity of C,

y + su + θ log w(s1 ) + (1 − θ) log w(s2 ) ez ∈ C.


5


By concavity of log w, we have log w(s) ≥ θ log w(s1 )+(1−θ) log w(s2 ). Since C is upward-closed
e
in z, it follows that y + su + (log w(s))ez ∈ C, so (y, s) ∈ B.
e
e is an open interval, and ℓ(y) =
Consequently, each fiber Jy = {s ∈ (−3, 3) : (y, s) ∈ B}
e and Fatou’s lemma), so T is open. For any
|Jey | is lower semicontinuous (by openness of B
e
e
e implies
(y1 , h1 ), (y2 , h2 ) ∈ T , both Jy1 and Jy2 are nonempty open intervals, and convexity of B
e
e
e
Jθy1 +(1−θ)y2 ⊇ θJy1 + (1 − θ)Jy2 . Since the Lebesgue measure of the Minkowski sum of two
nonempty intervals equals the sum of their lengths, ℓ(θy1 + (1 − θ)y2 ) ≥ θℓ(y1 ) + (1 − θ)ℓ(y2 ) >
θh1 + (1 − θ)h2 , proving that T is convex. Upward-closure of T in z is immediate: if z ′ ≥ z then
Jey+(z ′ −z)ez ⊇ Jey , hence ℓ(y + (z ′ − z)ez ) ≥ ℓ(y) > h.
For the total measure, Tonelli’s theorem and the substitution y ′ = y + su + (log w(s))ez
′
(which has Jacobian 1 in (x, z, η) and satisfies e−z = w(s)e−z ) give
νk+1 (T ) =
=

Z
Rd+1+k
Z 3
−3

Z 3 Z

ℓ(y) dνk (y) =

−3 Rd+1+k

1C (y ′ ) w(s) dνk (y ′ ) ds


w(s) ds νk (C) = νk (C).

Since w is continuous and log-concave with inf (−3,3) w = mw > 0 and sup
w = w(0) < ∞,
R (−3,3)
| log w(s)| is uniformly
bounded
on
(−3,
3),
|s|
<
3,
and
0
<
h
<
6;
thus
(∥y∥
+
h) dνk+1 < ∞
T
R
follows from C ∥y∥ dνk < ∞.
(b) Barycenter coordinates. Using the same substitution y ′ = y + su + (log w(s))ez , for the
(x, η)-coordinates we obtain
Z
T

because

(x, η) dνk+1 =

Z 3

Z

′

R3

−3 w(s) ds = 1 and

′


(x , η ) − s(ux , uη ) dνk (y ) ds = νk (C) (bC,x , bC,η ),

w(s)
−3

′

C


R3

−3 s w(s) ds = 0 by evenness of w. For the h-coordinate,

1
1
ℓ(y)2 dνk (y)
νk+1 (T ) Rd+1+k 2
Z 3Z 3Z


1
1C y + su + (log w(s))ez 1C y + s′ u + (log w(s′ ))ez dνk (y) ds ds′ .
=
d+1+k
2νk (C) −3 −3 R

h∗ =

Z

Translating the inner integral by ỹ = y + su (which leaves the z-coordinate and dνk invariant
since uz = 0) yields (16).
(c) Pointwise weighted-overlap monotonicity. Integrating out h ∈ (0, ∞) in Definition 2.1
gives
1
OT (w1 , w2 ; v̄) =
νk (C)

Z


Rd+1+k

min ℓ y + (log w1 )ez , ℓ y + v + (log w2 )ez


dνk (y).

3
3
3
By concavity of min, min −3
f (s) ds, −3
g(s) ds ≥ −3
min(f (s), g(s)) ds for any nonnegative
measurable f, g. Applying this to the two indicator integrals defining ℓ(y + (log w1 )ez ) and
ℓ(y + v + (log w2 )ez ) yields

R

OT (w1 , w2 ; v̄) ≥

1
νk (C)


R

Z 3 Z
−3 Rd+1+k

R

1C y + su + (log(w(s)w1 ))ez


× 1C y + v + su + (log(w(s)w2 ))ez dνk (y) ds.


Substituting ỹ = y + su + (log w(s))ez (so dνk (y) = w(s) dνk (ỹ)) produces
OT (w1 , w2 ; v̄) ≥

Z 3
−3


w(s) ds OC (w1 , w2 ; v) = OC (w1 , w2 ; v).

6


Proof of Theorem 1.1. Start with C0 = {(x, z) ∈ K × R : z > − log p(x)}, whose x-barycenter is
bC0 ,x = 0. Inductively construct C1 , C2 , . . . , Cn by applying Lemma 2.2 to Ck−1 with the extended
vector uk := (vk , 0, . . . , 0) ∈ Rd × {0} × Rk−1 . By Lemma 2.2(c) and (15), for every 1 ≤ k ≤ n
and every s, s′ ∈ (−3, 3) we have OCk−1 (w(s), w(s′ ); (s′ − s)uk ) ≥ OC0 (w(s), w(s′ ); (s′ − s)vk ),
and therefore by Lemma 2.2(b),
h∗k ≥ h∗ (p, w; vk ) ≥ 2

(k = 1, . . . , n).

Furthermore, bCn = (0, zn∗ , h∗1 , . . . , h∗n ) for some zn∗ ∈ R. Since Cn is open and convex with
0 < νn (Cn ) < ∞ and finite first moment, Hahn–Banach separation guarantees bCn ∈ Cn (as
in [1], Lemma 2.5).
We now unpack signs εn , εn−1 , . . . , ε1 ∈ {−1, +1} backwards from Cn down to C0 . Suppose
at level k ∈ {1, . . . , n} we have a point (xk , zk , h∗1 , . . . , h∗k ) ∈ Ck . By definition of Ck , the
open interval Jek (xk , zk , h∗1 , . . . , h∗k−1 ) ⊂ (−3, 3) has length ℓk > h∗k ≥ 2. Any open interval
in (−3, 3) of length strictly exceeding 2 must contain −1 or +1 (since the three complementary components (−3, −1), (−1, 1), (1, 3) each have length 2; formally verified in Lean as
interval_length_gt_two_hits_pm_one). Choosing εk ∈ Jek ∩ {−1, +1} gives
xk + εk vk , zk + log w(εk ), h∗1 , . . . , h∗k−1


∈ Ck−1 .

Notice that the z-coordinate shifts freely by log w(εk ) without affecting any height coordinate
h∗j . After n steps (formally verified in Lean as backward_sign_unpacking), we reach
n
X

εk vk , zn∗ +

k=1

whence

3

n
X


log w(εk )

∈ C0 ⊂ K × R,

k=1

Pn

k=1 εk vk ∈ K.

Proof of Theorem 1.2: Two-Sided Cosine-Transform Enclosure

Let q(x) := π2 cos2 (x)1{|x|<π/2} , and for δ ∈ [0, π/2] and ξ ∈ R recall the cosine Mellin–Fourier
transform of [1, Lemma 2.7]:
Aδ (ξ) :=

Z (π−δ)/2
−(π−δ)/2

1

1

q(x + δ/2) 2 +iξ q(x − δ/2) 2 −iξ dx
(18)

cos δ sinh(b(π − δ)) + b sin δ cosh(b(π − δ))
=
,
sinh(πb)

where b := 2|ξ| > 0 (extending continuously to Aδ (0) = (1 − πδ ) cos δ + sinπ δ ). By [1, Lemma 2.7],
Aδ (ξ) > 0 on [0, π/2], satisfies the exact differential equation
−

d
1 + b2
log Aδ (ξ) =
dδ
cot δ + b coth(b(π − δ))

(0 < δ ≤ π/2),

(19)

(∀ δ ∈ [0, π/2], ∀ ξ ∈ R).

(20)

and obeys the universal Gaussian lower bound
1
Aδ (ξ) ≥ exp − (1 + 4ξ 2 )δ 2
2


Lemma 3.1 (Elementary four-line upper bound on
b = 2|ξ| ≥ 2 and every δ ∈ (0, π/2],
− log Aδ (ξ) ≥ (1 + b2 ) δ 2 ψ(λbδ),

ψ(t) :=
7

1004
j=1 Aδj (ξ)). Let λ := 1000 .

Qd

Z 1
0

For every

u du
t − log(1 + t)
=
.
1 + ut
t2

(21)


Moreover, ψ(t) is strictly decreasing on (0, ∞). Consequently, for every d ≥ 1 and every
P
δ1 , . . . , δd ∈ [0, π/2] with dj=1 δj2 = r2 and dmax := min(r, π2 ),
d
Y

Aδj (ξ) ≤ exp −(1 + b2 ) r2 ψ(λb dmax )


(∀ b = 2|ξ| ≥ 2).

(22)

j=1

Proof. Since e2π > 501 (verified both in exact-Z and in Lean as exp_two_pi_gt_501), we have
2π
coth(π) = ee2π +1
< 1004
1000 = λ (coth_pi_equiv_exp_gt_501). For all b ≥ 2 and u ∈ (0, π/2],
−1
we have b(π − u) ≥ π, so coth(b(π − u)) ≤ coth(π) < λ; also tan u > u implies cot u < u1 .
Substituting both inequalities into (19) gives
−

(1 + b2 ) u
d
1 + b2
1 + b2
=
log Au (ξ) =
> 1
.
du
cot u + b coth(b(π − u))
1 + λbu
u + λb

Integrating from u = 0 to u = δ (with A0 (ξ) = 1) and substituting u = δs yields
− log Aδ (ξ) ≥ (1 + b2 ) δ 2

Z 1
0

s ds
= (1 + b2 ) δ 2 ψ(λbδ).
1 + (λbδ)s

s
Since the integrand 1+ts
is strictly decreasing in t > 0 for every s ∈ (0, 1], ψ(t) is strictly decreasing
on (0, ∞). Finally, every coordinate satisfies δj ≤ min(r, π2 ) = dmax , so ψ(λbδj ) ≥ ψ(λbdmax )
whenever δj > 0. Summing (21) over j = 1, . . . , d produces

−

d
X

log Aδj (ξ) ≥ (1 + b ) ψ(λbdmax )
2

j=1

d
X

δj2 = (1 + b2 ) r2 ψ(λbdmax ),

j=1

which is (22).
√
1
Proof of Theorem 1.2. For any a, b > 0, using min(a, b) = ab e− 2 | log(a/b)| and the Fourier
R
iξL
e
1
identity e−|L|/2 = 2π
R ξ 2 +1/4 dξ with L = log(w1 pC (x)/(w2 pC (x − h))) = κ + log(pC (x)/pC (x −
√
h)), Fubini’s theorem (justified since |p1/2+iξ p̃1/2−iξ | = pp̃ ∈ L1 (Rd ) and (ξ 2 + 1/4)−1 ∈ L1 (R))
yields
√
Z
Z
d

w1 w2
eiξκ Y
min w1 pC (x), w2 pC (x − h) dx =
Aδj (ξ) dξ
1
2π
Rd
R ξ 2 + 4 j=1
√
Z
d
w1 w2 ∞ cos(ξκ) Y
Aδ (ξ) dξ,
=
π
ξ 2 + 14 j=1 j
0
since Aδj (ξ) is real and even in ξ. Let L(ξ, r) := exp(− 12 (1 + 4ξ 2 )r2 ). By the identical Fourier
representation applied to the 1D Gaussian densities N (0, 1) and N (2r, 1),
√
Z
w1 w2 ∞ cos(ξκ)
L(ξ, r) dξ = OGauss (w1 , w2 ; r).
π
ξ 2 + 14
0
Subtracting the two identities gives
Z
Rd

√
min(w1 pC , w2 pC (·−h))−OGauss (w1 , w2 ; r) =

w1 w2
π

Z ∞
0



d
Y



cos(ξκ) 
Aδ (ξ) − L(ξ, r) dξ.
ξ 2 + 14 j=1 j

By (20), dj=1 Aδj (ξ) − L(ξ, r) ≥ 0 for every ξ ≥ 0. Hence the contribution of the set {ξ > 0 :
cos(ξκ) ≥ 0} is nonnegative and may be dropped. On the complementary set {ξ > 0 : cos(ξκ) <
0}, we have |κ|ξ > π2 , and since |κ| ≤ π2 , this forces ξ > 1 and b = 2ξ > 2. Lemma 3.1 therefore
Q
applies throughout {cos(ξκ) < 0}, giving dj=1 Aδj (ξ) − L(ξ, r) ≤ Uelem (ξ, r) (as L > 0). Finally,
dropping the ‘1’ in 1 + 4ξ 2 > 4ξ 2 yields the second inequality in (7).
Q

8


4

Proof of Theorem 1.3: 1D Collapse and Non-Stationarity

Proof of Theorem 1.3. (i) Exact 1D reduction of h∗Gauss (wa ; C). By symmetry of the integrand
in (s, s′ ), folding (−3, 3)2 onto the upper triangle ∆ := {−3 < s < s′ < 3} cancels the factor 12 :
h∗Gauss (wa ; C) =


ZZ 
∆

wa (s) ΦN −r −

κ
2r


+ wa (s′ ) ΦN −r +

κ
2r


ds ds′ ,

′

where r = π(s2C−s) and κ = log(wa (s)/wa (s′ )) = a((s′ )2 −s2 ) = a(s′ −s)(s′ +s). The factor (s′ −s)
cancels identically (formally verified in Lean as gaussian_diagonal_cancellation_minus and
gaussian_diagonal_cancellation_plus):
−r −

κ
= −α+ s′ + α− s,
2r

−r +

κ
= −α− s′ + α+ s.
2r

In the second term, applying the measure-preserving involution (u, v) = (−s′ , −s) on ∆ (which
satisfies wa (s′ ) = wa (−u) = wa (u) by evenness and −α− s′ + α+ s = −α+ v + α− u, Lean theorem
gaussian_symmetry_involution) shows that the two integrals over ∆ are identical! Thus
h∗Gauss (wa ; C) = 2

Z 3
−3

wa (s)

Z 3
s

′

′

ΦN (−α+ s + α− s) ds


ds.

Since G′ (u) = ΦN (u) and α+ > 0, integrating in s′ gives
Z 3
s

i

1 h
G (−α+ + α− )s − G(−3α+ + α− s)
α+
i
1 h
=
G(−cs) − G(−3α+ + α− s) .
α+

ΦN (−α+ s′ + α− s) ds′ =

Folding [−3, 3] onto [0, 3] via wa (−s) = wa (s) yields (9).
(ii) Exact 1D collapse of the all-dimension Fourier defect for unit vectors. Let v ∈ Rd satisfy
∥v∥2 = 1, let (s, s′ ) ∈ ∆, set t := s′ − s ∈ (0, 6) and u := |s + s′ | ∈ (0, 6 − t), and note r =
π∥tv∥2
πt
= 2C
. Because C > 6 and t < 6, we have r < π2 everywhere on ∆, so dmax = min(r, π2 ) = r
2C
identically and ∥tv∥∞ ≤ ∥tv∥2 = t < 6 < C. Also |κ| = atu ≤ 9a ≤ π2 . For u > 0, the first zero
π
of cos(ξκ) is ξ0 := 2atu
. By the exact t-cancellation (fourier_t_cancellation),
2λmξ0 r = 2λm ·

π
πt
λmπ 2
·
=
= τ (m, u),
2atu 2C
2aCu

independent of t! Since g(τ ) = τ − log(1+ τ ) is strictly increasing on (0, ∞), the second inequality
of (7) implies that ξ 7→ exp(−g(2λξr)/λ2 ) is strictly decreasing in ξ. On the first negative lobe
1
[ξ0 , 3ξ0 ] partitioned at mk ξ0 , bounding | cos(ξκ)| ≤ 1 and ξ2 +1/4
< ξ12 yields
Z 3ξ0
ξ0

−1
g(τ (mk , u))
| cos(ξκ)|
1 MX
1
1
U
(ξ,
r)
dξ
≤
−
exp −
.
elem
1
2
ξ
m
m
λ2
ξ +4
0 k=0
k
k+1


On [3ξ0 , 5ξ0 ], cos(ξκ) ≥ 0, so this interval contributes zeroR to the negative-lobe integral. On
∞ dξ
[5ξ0 , ∞), bounding Uelem (ξ, r) ≤ exp(−g(τ (5, u))/λ2 ) and 5ξ
= 5ξ10 gives the final term of
0 ξ2
B(u).
Changing coordinates on ∆ to (t, s + s′ ) (Jacobian 12 ) and folding s + s′ 7→ u = |s + s′ | (factor
p
a 2
2
2), with s2 + (s′ )2 = 12 (t2 + u2 ), wa (s)wa (s′ ) = Za−1 e− 4 (t +u ) , and ξ10 = 2atu
π , we integrate
over t ∈ (0, 6 − u) in closed form:
Z 6−u
0

a 2


a

2at e− 4 t dt = 4 1 − e− 4 (6−u)
9

2


,


producing (10)–(11).
(iii) Purely analytic Chebyshev first-variation proof of C24 < CAS . Write OGauss (w1 , w2 ; r) =
R∞
log(w1 /w2 )
1
∗
−∞ min(w1 φN (x), w2 φN (x − 2r)) dx. At w1 = w2 = 6 , the crossing point x = r +
2r
equals r, and by the envelope theorem the derivative with respect to x∗ vanishes identically:
∂OGauss (w1 , w2 ; r)
= ΦN (−r).
∂w2
w1 =w2

∂OGauss (w1 , w2 ; r)
= ΦN (−r),
∂w1
w1 =w2
R3

Hence for wϵ = 61 + ϵη with

−3 η = 0,

1
d
h∗Gauss (wϵ ; C) =
dϵ ϵ=0
2

Z 3 Z 3

′ 

η(s) + η(s ) ΦN

−3 −3

For 0 ≤ s < 3, differentiating VC (s) =
VC′ (s)

= ΦN


π(3 + s)
−
2C

π|s − s′ |
−
ds ds′ =
2C


Z 3
−3

η(s) VC (s) ds.

π|t|
−3−s ΦN (− 2C ) dt gives

R 3−s


− ΦN


π(3 − s)
−
2C


< 0

(∀ s ∈ (0, 3)),

so VC (s) is even and strictly decreasing on [0, 3]. RBy Chebyshev’s integral inequality (since η is
even, non-constant, non-increasing on [0, 3], and 03 η = 0),
Z 3
−3

η(s) VC (s) ds =

1
3

Z 3Z 3
0

2

0

η(s) − η(s′ ) VC (s) − VC (s′ ) ds ds′ > 0.


2

3 3−s
For wa at a ↓ 0, η(s) = 3−s
gives c1 = −3
6
6 VCAS (s) ds ≈ 0.50872 > 0. To bound E1D (a, C)

R 3 −as2
1 λπ 2
e
ds ≥ 6e−9a ≥ 6e−0.9 > 2,
explicitly as a ↓ 0, take any 0 < a ≤ min 10 , 48C . Then Za = −3
2
2
and for every u ∈ (0, 6) we have u e−au /4 (1 − e−a(6−u) /4 ) ≤ 6 and (for every m ≥ 1)

τ (m, u) =

R

λmπ 2
λπ 2
≥
=: τ0 (a) ≥ 4.
2aCu
12aC

τ
Since g ′ (τ ) = 1+τ
> 0, g(τ ) ≥ g(τ0 ) uniformly for all u ∈ (0, 6) and m ≥ 1 (including as u → 0+ ,
where τ → +∞); moreover log(1 + τ ) ≤ τ /2 for all τ ≥ 4 (as e2 > 5), so g(τ0 ) ≥ 21 τ0 . Hence

π2
B(u) ≤ (1 − 13 ) + 15 exp(−g(τ0 )/λ2 ) < exp(− 24λaC
) for every u ∈ (0, 6), and integrating over
(0, 6) yields

4
π2
E1D (a, C) ≤ 2
· 6 · 6 exp −
π ·2
24λaC

!

72
π2
= 2 exp −
π
24λaC

!

.

This vanishes faster than every power of a as a ↓ 0. Thus for sufficiently small a > 0,
h∗Gauss (wa ; CAS )−E1D (a, CAS ) > 2; by continuity in C, there exists C < CAS with h∗Gauss (wa ; C)−
E1D (a, C) > 2, and Corollary 1.4 gives C24 ≤ C < CAS .
Proof of Corollary 1.4. Given v1 , . . . , vn ∈ Rd with ∥vj ∥2 ≤ 1, pad each vector vj with its own
orthogonal auxiliary coordinate in RD , where D := d + n:
ṽj := vj , 0, . . . , 0,

q

1 − ∥vj ∥22 , 0, . . . , 0 ∈ RD ,

|


{z

coord. d+j

}

so that ∥ṽj ∥2 = 1 for every j = 1, . . . , n. By Theorem 1.3(ii) applied in dimension D,
⊗D
h∗ (pC , wa ; ṽj ) ≥ h∗Gauss (wa ; C) − E1D (a, C) ≥ 2 for every j. Theorem 1.1 applied to pC = qC
Pn
D
n
D
on (−C, C) therefore produces signs ε ∈ {−1, +1} with j=1 εj ṽj ∈ (−C, C) ; projecting
P
onto the first d coordinates gives ∥ nj=1 εj vj ∥∞ < C.

10


6.88
6.87
6.86
6.85
6.84

2.1
0.17

2.0
1.9

0.16

1.8

0.15

Uniform w0(s) = 1/6
Log-concave w3/100(s) = Z −1e−0.03s
Overlap potential VC (s)

0.14
0.00

Overlap potential VC(s)

6.89

2.2

0.18

Fiber probability density w(s)

Gaussian d → ∞ limit CGauss(a)
Rigorous all-d bound Call-d(a)
Akbas--Sra (2026): 6.90126 *
Certified record: a = 3/100, C ≤ 6.83885

6.90

Komlós upper bound C

(b) Weight concentration aligned with VC(s)

(a) Fiber-weighted Komlós bound C(a)

6.91

1.6

AS

−3

0.01
0.02
0.03
0.04
0.05
Gaussian fiber concentration parameter a

1.7
2

−2

−1
0
1
2
Fiber coordinate s ∈ (−3, 3)

3

Figure 1: (a) Komlós upper bound C(a) versus Gaussian fiber concentration a ∈ [0, 0.055]: dashed
blue shows the d → ∞ Gaussian limit CGauss (a), solid red shows the rigorous all-dimension bound
from Theorem 1.3, and the green marker indicates our certified world record C ≤ 6.83885 at
a = 3/100. (b) Alignment of the concentrated fiber density w3/100 (s) with the overlap potential
VCAS (s), visually illustrating the Chebyshev first-variation gain (12).

5

Structural Observations and Variational Benchmarks

To gauge how close Theorem 1.5 lies to the practical ceiling of the fiber-weighted epigraph-lift
framework, we record three structural observations and numerical benchmarks (none of which is
used in the proof of Theorems 1.1–1.5):
1. Product-cosine Fisher minimizer in the d → ∞ dense-direction limit: For any
√
probability density p supported on (−C, C)d with p ∈ H01 ((−C, C)d ), its Fisher information
R √
√ T
matrix I(p) = 4 ∇ p ∇ p satisfies
λmax (I(p)) ≥

1
4
tr(I(p)) =
d
d

π2
π2
4
√
|∇ p|2 ≥
·d
=
,
d
4C 2
C2
(−C,C)d

Z

⊗d
by the first Dirichlet eigenvalue of −∆ on (−C, C)d , with equality uniquely for pC = qC
.
⊗d
−1/2
For product densities q , dense unit directions v = d
(1, . . . , 1) converge as d → ∞ to
p

2
the Gaussian overlap kernel OGauss w1 , w2 ; 2t I(q) with I(q) ≥ Cπ 2 , so qC is optimal for
the d → ∞ dense-direction Gaussian limit among product densities.

2. Covering-threshold kink at R = 3: For any fiber interval (−R, R) with R > 1, an open
interval Jy ⊂ (−R, R) is guaranteed to intersect {−1, +1} if and only if |Jy | > max(2, R − 1)
(proved in Lean as general_R_interval_hits_pm_one). The covering threshold has a sharp
branch switch at R = 3 where 2 = R − 1. In our numerical sweep over R ∈ [2.35, 4.2]
(Figure 3(a)), the uniform-lift bound Cunif (R) attains a sharp cusp minimum at R = 3 (e.g.,
Cunif (2.8) ≈ 7.70, Cunif (3.0) ≈ 6.901, and Cunif (3.2) ≈ 7.94).
3. Variational benchmark against higher-dimensional log-concave splines: In a finitedimensional variational benchmark optimizing a 12-segment piecewise-quadratic even convex
log-potential ϕ(s) on [0, 3], the d → ∞ Gaussian limit improves only from 6.8383236 (1parameter truncated Gaussian a = 0.0307) to 6.8382716 (a difference of 5.2 × 10−5 ; see
Figure 3(b)). Thus the single closed-form parameter a = 3/100 already captures the bulk of
the available gain within this log-concave variational class.

11


(a) Two-sided bounds L ≤ Aδ ≤ Uelem

(b) Collapsed 1D all-d Fourier defect density

10−1
10−2
10−3
10−4
10−5
10−6

Exact Aδ(ξ), b = 2
Exact Aδ(ξ), b = 6
Exact Aδ(ξ), b = 15

10−7
10−8

= 0.020
= 0.030 (record)
a = 0.040

14

1D defect integrand (×10−5)

Cosine transform Aδ(ξ) (log scale)

100

0.0

0.2

0.4

0.6

a
a

12
10
8
6
4
2
0

0.8

1.0

Shift angle δ ∈ (0, π/2]

1.2

1.4

1.6

0

1

2
3
4
5
Sum coordinate u = |s1 + s2| ∈ (0, 6)

6

Figure 2: (a) Exact cosine transform Aδ (ξ) (solid) bracketed between Akbas–Sra’s lower
bound (20) (dotted) and our four-line elementary upper bound (21) (dashed) for b = 2, 6, 15. (b)
Integrand of the collapsed 1D all-dimension Fourier defect E1D (a, C) on u ∈ (0, 6) at C = 6.8389,
peaking near u ≈ 3.8 with total integral ≈ 5.5 × 10−5 .

6

Machine-Checked Zero-Float Exact-Z and Lean 4.36.0 Verification

6.1

Zero-float exact-Z interval certification

To eliminate every source of floating-point rounding or quadrature uncertainty in Theorem 1.5,
we implemented a standalone Python standard-library verifier (verify_komlos_exact.py)
using outward-rounded fixed-point integer intervals at scale S = 1045 . A built-in AST selfaudit confirms AST_AUDIT: 0/0/0 (zero floating-point literals, zero float/complex calls, zero
math/numpy/scipy/decimal imports):
• π is enclosed via Machin’s alternating series to width < 10−40 ; exp, log, ΦN , φN , and G use
certified Taylor/argument-reduction brackets with exact remainder bounds; coth(π) < 1004
1000
is certified via e2π ∈ [535.49165552, 535.49165553] > 501.
• The 1D integrals Za and Imain in (9) are enclosed on [0, 3] via midpoint quadrature over N1
3
uniform subintervals plus the exact Peano remainder h24 max[sk ,sk+1 ] |f ′′ (s)|, where f ′′ (s) is
computed in closed form and evaluated by interval arithmetic on every cell [sk , sk+1 ].
• The 1D all-dimension defect E1D (a, C) in (11) is bounded from above on [0, 6] by a monotone
upper Riemann sum over N2 uniform subintervals using the exact 10-knot rational partition
27 59 13 29 33 19 11 51
m = (1, 25
, 50 , 10 , 20 , 20 , 10 , 5 , 20 , 3) of the first negative lobe (since on each cell [uL , uR ],
2
2 /4
2
2
−au
u ≤ uR , e
≤ e−auL /4 , 1 − e−a(6−u) /4 ≤ 1 − e−a(6−uL ) /4 , and B(u) ≤ B(uR )).
Table 2 reports the exact outward-rounded enclosures from two zero-code-sharing implementations: Verifier 1 (verify_komlos_exact.py, stdlib-only exact-Z at S = 1045 , runtime
< 9 s) and Verifier 2 (verify_komlos_mpmath_iv.py, independent 100-digit mpmath.iv interval
arithmetic with N1 = 480 cells on [0, 3] and N2 = 300 cells on [0, 6]). Both verifiers agree on
683885
every overlapping enclosure and certify both C = 68389
10000 and C = 100000 with strictly positive
6838
margins while rejecting the negative control C = 1000 .
To make the sharp certificate C = 683885
from the manuscript alone,
100000 directly auditable
R 3 −as2
R
2
Table 3 lists the certified 6-block decomposition of Za /2 = 0 e
ds, Imain = 03 e−as H(s) ds,
the curvature ceiling max |f ′′ (s)| on each half-unit block, and the 6-block upper decomposition of
3 683885
E1D ( 100
, 100000 ) on [0, 6]. Summing the six blocks directly verifies Za ∈ [5.50106948, 5.50107038],
12


(a) Sharpness of R = 3 (kink at 2 = R − 1)
12
11
10
9
8

6.91

Komlós constant bound C

13

Komlós upper bound C

(b) Weight-class saturation on (−3, 3)

Uniform lift Cunif(R)
Unique kink optimum R = 3
Weighted lift (R = 3): 6.83885

6.90

6.90126

6.89
6.88
6.87
6.86
6.85

6.84453

6.84

7
2.50

2.75

3.00 3.25 3.50
Fiber half-width R

3.75

4.00

6.83

4.25

Uniform
(AS 2026)

Laplace
e −c|s|

6.83885

6.83832

6.83827

Gaussian Gaussian
(all-d cert.) (d → ∞)

12-seg.
spline

Figure 3: (a) Sharpness of R = 3: the uniform-lift constant Cunif (R) exhibits a sharp cusp
minimum at R = 3 where the covering threshold max(2, R−1) switches branches. (b) Comparison
of Komlós bounds across even log-concave weight classes on (−3, 3): the 1-parameter truncated
Gaussian captures > 99.9% of the 12-segment free log-concave spline optimum.
Table 2: Cross-checked outward-rounded interval enclosures from two zero-code-sharing verifiers
at a = 3/100 and λ = 1004/1000: Verifier 1 (exact-Z stdlib, AST_AUDIT: 0/0/0) and Verifier 2
(100-digit mpmath.iv).
Certificate (a = 3/100)

Za enclosure

h∗Gauss enclosure

E1D upper

Net margin

Primary 68389/10000 (Exact-Z)
Primary 68389/10000 (mpmath.iv)

[5.50106948, 5.50107307]
[5.50106948, 5.50107108]

[2.000063897, 2.000066544]
[2.000064623, 2.000065798]

5.7666 × 10−5
5.6908 × 10−5

≥ +6.231 × 10−6
≥ +7.715 × 10−6

Sharp 683885/100000 (Exact-Z)
Sharp 683885/100000 (mpmath.iv)

[5.50106948, 5.50107150]
[5.50106948, 5.50107038]

[2.000058406, 2.000059894]
[2.000058814, 2.000059475]

5.6905 × 10−5
5.6455 × 10−5

≥ +1.500 × 10−6
≥ +2.359 × 10−6

Neg. ctrl 6838/1000 (Exact-Z)
Neg. ctrl 6838/1000 (mpmath.iv)

[5.50106946, 5.50108385]
[5.50106948, 5.50107307]

[1.999950825, 1.999961451]
[1.999954761, 1.999957408]

5.9752 × 10−5
5.7624 × 10−5

Rejected (False)
Rejected (False)

Imain ∈ [1.622827229, 1.622827481], and E1D ≤ 5.6455 × 10−5 , while the global curvature ceiling
|f ′′ (s)| ≤ 0.0365 bounds the total midpoint Peano remainder on N1 = 480 cells (h = 1/160) by
3h2
−7
−6
24 (0.0365) < 1.8 × 10 —over 13× smaller than the certified sharp margin +2.359 × 10 .

6.2

Standalone Init-only Lean 4.36.0 formalization and scope boundary

In lean/KomlosWeightedLift.lean (compiled under Lean 4.36.0 with -DwarningAsError=true
and zero Mathlib dependency), we formally prove 18 core theorems:
• Combinatorial fiber covering:
interval_length_gt_two_hits_pm_one, sharpness of
(−3, −1), (−1, 1), (1, 3) (sharp_intervals_miss_pm_one), and the general-R threshold
max(2, R − 1) (general_R_interval_hits_pm_one).
• Convex z-shifted lifting and backward induction: midpoint convexity and upward-closure
(z_shifted_lift_midpoint_convex, z_shifted_lift_upward_closed) and n-step backward sign
unpacking (backward_sign_unpacking).
• Overlap monotonicity: exact finite-sum concavity of min underlying OT ≥ OC (sum_min_
le_min_sum).
• Algebraic diagonal cancellations: Gaussian cancellation identities (gaussian_diagonal_
cancellation_minus,
gaussian_diagonal_cancellation_plus),
symmetry involution
(gaussian_symmetry_involution), and Fourier t-cancellation (fourier_t_cancellation).
13


Table 3: Checkable 6-block intermediate audit table for the sharp certificate C = 683885/100000,
a = 3/100 (Verifier 2, 100-digit mpmath.iv, N1 = 480, N2 = 300). Each row is outward-rounded;
the Total row outward-rounds the exact 100-digit sum of the six block enclosures.
[sL , sR ]

R sR −as2
ds
sL e

R sR −as2
H(s) ds
sL e

max |f ′′ |

[uL , uR ]

E1D block upper

[0.0, 0.5]
[0.5, 1.0]
[1.0, 1.5]
[1.5, 2.0]
[2.0, 2.5]
[2.5, 3.0]

[0.49875280, 0.49875291]
[0.49133655, 0.49133665]
[0.47683323, 0.47683332]
[0.45587700, 0.45587708]
[0.42936097, 0.42936104]
[0.39837417, 0.39837422]

[0.294958826, 0.294958886]
[0.290453881, 0.290453938]
[0.281644914, 0.281644966]
[0.268919390, 0.268919435]
[0.252823901, 0.252823937]
[0.234026314, 0.234026341]

≤ 0.0365
≤ 0.0357
≤ 0.0333
≤ 0.0295
≤ 0.0246
≤ 0.0188

[0, 1]
[1, 2]
[2, 3]
[3, 4]
[4, 5]
[5, 6]

≤ 5.29 × 10−14
≤ 2.49 × 10−8
≤ 2.180 × 10−6
≤ 1.568 × 10−5
≤ 2.808 × 10−5
≤ 1.051 × 10−5

Total

[2.75053474, 2.75053519]

[1.622827229, 1.622827481]

≤ 0.0365

[0, 6]

≤ 5.6455 × 10−5

(a) Landscape of Komlós constant C24 bounds
Karingula--Lovett
(Lean 4)

10.0

36.0

Certified margin (×10−5)

Akbas--Sra
(energy)

7.5

9.4248

Guo--Fang--Lu
(Sep 2026)*

7.5199

Akbas--Sra
(Sep 2026)*

6.9013

This work
(all-d, cert.)

6.8388

Kunisky (2023)
lower bound

2.4142

0

5

5.0

(b) Certified threshold crossing at C ≈ 6.83881
*
Net margin (hGauss
− E1D − 2) × 105
Tight cert. C = 6.83885
Primary cert. C = 6.83890

2.5
0.0

−2.5
−5.0
−7.5
−10.0

10

15

20

25

Constant value

30

35

40

6.83806.83826.83846.83866.83886.83906.83926.83946.8396

Candidate Komlós bound C (at a = 3/100)

Figure 4: (a) Comparison of lower and upper bounds on the Komlós constant C24 (C24 ). (b)
Certified net margin (h∗Gauss − E1D − 2) × 105 versus C at a = 3/100, crossing zero at C ≈ 6.83881
and certifying both C = 6.83885 and C = 6.83890.
• Chebyshev first-variation and rational certificates: chebyshev_pair_nonneg, chebyshev_pair_
pos, chebyshev_two_point_identity, e2π > 501
=⇒ coth(π) < 1004
1000 (exp_two_pi_
gt_501, coth_pi_equiv_exp_gt_501), parameter admissibility and world-record inequalities
(params_and_world_record_exact), and strictly positive certified margins (certified_margins_
positive).
Running lake env lean AuditAxioms.lean confirms that all 18 theorems depend only
on [propext, Quot.sound] (zero sorryAx, zero Classical.choice, zero Lean.ofReduceBool,
zero Lean.trustCompiler). To keep the verification boundary completely transparent: the
continuous measure-theoretic steps of Lemma 2.2 (Tonelli/Fubini, Hahn–Banach barycenter
inclusion, and the cosine-transform Fourier ODE (19)) are proved analytically in Sections 2–4 and
independently stress-tested in our 10-test adversarial pytest suite (including direct numerical
verification of OT ≥ OC on concrete epigraphs and direct all-dimension Fourier checks across
d ∈ {1, 2, 3, 5, 10, 50}), while all transcendental 1D enclosures are machine-certified by the
zero-float exact-Z verifier.

Code and Data Availability
All source code, both independent verifiers (verify_komlos_exact.py and verify_komlos_mpmath_iv.py),
the standalone Init-only Lean 4.36.0 formalization, the adversarial pytest suite, and the figure
14


generator are publicly available under the MIT License at https://github.com/lluiseriksson/
komlos-weighted-epigraph-lift.

References
[1] E. Akbas and S. Sra, Tighter bounds on Komlós discrepancy: existence and algorithmic
results, arXiv:2609.27172v2 (Sept. 29, 2026).
[2] W. Banaszczyk, Balancing vectors and Gaussian measures of n-dimensional convex bodies,
Random Structures & Algorithms 12 (1998), no. 4, 351–360.
[3] N. Bansal, D. Dadush, and S. Garg, An algorithm for Komlós conjecture matching Banaszczyk’s bound, SIAM J. Comput. 48 (2019), no. 2, 534–553.
[4] N. Bansal and H. Jiang, Decoupling via affine spectral-independence: Beck–Fiala and Komlós
bounds beyond Banaszczyk, Proc. 58th Annual ACM Symposium on Theory of Computing
(STOC), 432–442 (2026), arXiv:2508.03961.
[5] J. Beck, Roth’s estimate of the discrepancy of integer sequences is nearly sharp, Combinatorica 1 (1981), no. 4, 319–325.
[6] G. Dahia, Komlós conjecture (Lean 4 formalization of [10]), Palomar Registry entry
PALOMAR-2026-09-18-000003 v1 (Sept. 2026).
[7] E. D. Gluskin, Extremal properties of orthogonal parallelepipeds and their applications to
the theory of Banach spaces, Math. USSR-Sb. 64 (1989), 85–96.
[8] S. Guo, E. X. Fang, and J. Lu, Vector balancing via directional total variation,
arXiv:2609.11189 (Sept. 2026).
[9] S. Guo, E. X. Fang, and J. Lu, Vector balancing in polynomial time, arXiv:2609.23540 (Sept.
2026).
[10] S. R. Karingula and S. Lovett, An elementary proof of the Komlós conjecture,
arXiv:2609.20979 (Sept. 2026).
[11] D. Kunisky, The discrepancy of unsatisfiable matrices and a lower bound for the Komlós
conjecture constant, SIAM J. Discrete Math. 37 (2023), no. 2, 586–603.
[12] T. Tao, D. Davis, P. Ivanisvili, and contributors, Optimization Constants in Mathematics, Constant C24 (Komlós discrepancy constant), https://teorth.github.io/
optimizationproblems/constants/24a.html, accessed Dec. 2026.
[13] G. Smirnov and R. Vershynin, Discrepancy and Fisher information, arXiv:2605.13107v1
(2026).
[14] J. Spencer, Six standard deviations suffice, Trans. Amer. Math. Soc. 289 (1985), no. 2,
679–706.

15
