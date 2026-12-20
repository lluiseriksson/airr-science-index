# Sharp Dimension-Free Upper Bounds and Phase-Transition Geometry for Gaussian Hyperplane Sections of the Cube

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3TSPHGNZ1V8Y7T9E/](https://airr.science/papers/ARR-2026-3TSPHGNZ1V8Y7T9E/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3TSPHGNZ1V8Y7T9E/ARR-2026-3TSPHGNZ1V8Y7T9E-v1.pdf](https://airr.science/papers/ARR-2026-3TSPHGNZ1V8Y7T9E/ARR-2026-3TSPHGNZ1V8Y7T9E-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3TSPHGNZ1V8Y7T9E` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Convex Geometry, Functional Analysis, Probability Theory
- **Keywords:** Gaussian hyperplane sections, cube slicing, AIM Problem 1.34, Ball integral inequality, Hubbard-Stratonovich contraction, truncated Gaussian, platykurticity, Borell Gaussian isoperimetry, phase transition, zero-float FLINT-Arb verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.15/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263tsphgnz1v8y7t9e.v1](https://n2t.net/ark:/77985/a1arr20263tsphgnz1v8y7t9e.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Dimension-Free Upper Bounds and Phase-Transition Geometry for Gaussian Hyperplane Sections of the Cube. AIRR.SCIENCE, ARR-2026-3TSPHGNZ1V8Y7T9E (v1). https://airr.science/papers/ARR-2026-3TSPHGNZ1V8Y7T9E/

```bibtex
@article{arr_2026_3tsphgnz1v8y7t9e,
  author  = {Lluis Eriksson},
  title   = {{Sharp Dimension-Free Upper Bounds and Phase-Transition Geometry for Gaussian Hyperplane Sections of the Cube}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3TSPHGNZ1V8Y7T9E (v1)},
  url     = {https://airr.science/papers/ARR-2026-3TSPHGNZ1V8Y7T9E/},
}
```

## Abstract

We determine the sharp dimension-free upper bound for central Gaussian hyperplane sections of the n-cube r B_infty^n = [-r, r]^n across all dimensions n >= 2 and all radii r >= 0, addressing the dimension-free upper bound side of the problem posed by Barthe, Guedon, Mendelson, and Naor (2005), Zvavitch (2008; AIM Problem 1.34), and Konig and Koldobsky (2013), and we establish key local and asymptotic phase-transition theorems. Parameterizing by b = r^2/2 > 0, let Z_b = int_{-1}^1 exp(-b s^2) ds, eps(b) = 2 exp(-b)/Z_b, sigma^2(b) = (1 - eps(b))/(2b), and A(u, gamma_n[b]) = (r/sqrt(2 pi)) erf(r/sqrt(2))^{-n} gamma_{n-1}(r B_infty^n cap u^perp). Let M_2(b) = A(u_2, gamma_n[b]) and L(b) = (sqrt(2 pi) sigma(b))^{-1}, which intersect at a unique threshold lambda_0 = 0.196262745577... (r_0 = 0.626518548133...). Our main theorem proves self-containedly that A(u, gamma_n[b]) <= max{M_2(b), L(b)} for every b >= 0, every n >= 2, and every u in S^{n-1}. For the standard cube B_infty^n = [-1,1]^n (r = 1, b = 1/2), this strictly improves the Barthe, Guedon, Mendelson, and Naor / Zvavitch upper bound for every n >= 3, reducing the asymptotic prefactor from 2.0878871026... to 1.8533616766... (an 11.233% reduction). We also prove via monotone Gaussian transport and Borell's isoperimetric inequality that coordinate hyperplanes uniquely minimize gamma_{n-1}(r B_infty^n cap u^perp) for all b >= 0 and n >= 2, and establish four phase-transition results: exact negative cusp slope at u_2 for all b >= 0 and n >= 2, instantaneous 3D stabilization at u_3 with tangential Hessian -(3 sqrt(3)/8) b I_2 + O(b^2), large-b global maximality of u_n for every fixed n >= 3, and the exact standard-cube dimension threshold n = 6 across all n >= 2. Every compact interval estimate is certified with zero-float FLINT-Arb ball arithmetic and cross-checked with 50-digit arithmetic, adversarial tests, and 21 Init-only Lean 4.36.0 integer/rational kernel theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-3TSPHGNZ1V8Y7T9E v1 [Mathematics] 14 Dec 2026

SHARP DIMENSION-FREE UPPER BOUNDS AND PHASE-TRANSITION
GEOMETRY FOR GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE
LLUIS ERIKSSON
Abstract. We determine the sharp dimension-free upper bound for central Gaussian hypern
plane sections of the n-cube rB∞
= [−r, r]n across all dimensions n ≥ 2 and all radii r ≥ 0,
addressing the dimension-free upper bound side of the problem posed by Barthe, Guédon,
Mendelson, and Naor (2005), Zvavitch (2008; AIM Problem 1.34), and König and Koldobsky
(2013), and we establish key local and asymptotic phase-transition theorems. Parameterizing by
R1
2
b = r2 /2 > 0, let Zb = −1 e−bs ds, ε(b) = 2e−b /Zb , σ 2 (b) = (1−ε(b))/(2b), and consider the nor√
√
n
malized section density A(u, γn [b]) = (r/ 2π) erf(r/ 2)−n γn−1 (rB∞
∩ u⊥ ) for u ∈ S n−1 (with
continuous extension at b = 0). Let √
M2 (b) = A(u2 , γn [b]) be the two-coordinate diagonal value
and L(b) = limn→∞ A(un , γn [b]) = ( 2π σ(b))−1 be the asymptotic
main-diagonal limit, which
√
intersect at a unique threshold λ0 = 0.196262745577 . . . (r0 = 2λ0 = 0.626518548133 . . .). Our
main theorem proves self-containedly that for every b ≥ 0, every n ≥ 2, and every u ∈ S n−1 ,
A(u, γn [b]) ≤ max{M2 (b), L(b)},
with A(u, γn [b]) ≤ L(b) throughout the supercritical regime b ≥ λ0 (asymptotically sharp as n →
∞ along the main diagonal un ) and A(u, γn [b]) ≤ M2 (b) throughout the subcritical regime b ∈
n
[0, λ0 ] (sharp at u2 ). For the standard cube B∞
= [−1, 1]n (r = 1, b = 1/2),pthis strictly improves
n−1
) for
the Barthe, Guédon, Mendelson, and Naor / Zvavitch upper bound γn−1 ( n/(n − 1) B∞
every n ≥ 3, reducing the asymptotic prefactor from 2.0878871026 . . . to 1.8533616766 . . . (an
11.233% reduction; the prior bound exceeds the sharp limit by 12.654%). We also give a short
self-contained proof via monotone Gaussian transport and Borell’s isoperimetric inequality that
n
coordinate hyperplanes uniquely minimize γn−1 (rB∞
∩ u⊥ ) for all b ≥ 0 and n ≥ 2, and we
prove four phase-transition results: u2 remains an isolated strict cusp local maximizer for every
b ≥ 0 and n ≥ 2 with an exact negative directional derivative, precluding any continuous
bifurcation from u2 ; u3 undergoes instantaneous stabilization from
a degenerate cubic saddle
√
at b = 0 to a strict local maximizer with tangential Hessian − 3 8 3 bI2 + O(b2 ) for small b > 0;
for every fixed n ≥ 3, un is the unique global maximizer (up to signs) for all sufficiently large
b ≥ b∗ (n); and at r = 1, A(un , γn [1/2]) > A(u2 , γn [1/2]) holds if and only if n ≥ 6 across all
n ≥ 2. Every compact interval estimate is certified with zero-float FLINT-Arb ball arithmetic
and cross-checked with 50-digit arithmetic, adversarial tests, and a constructive Lean 4.36.0
formalization of 21 integer/rational algebraic cores.

1. Introduction and Main Results
Ball’s celebrated cube slicing theorem [2] states that every central hyperplane
√ section of the
n
unit cube Qn = [−1/2, 1/2] has (n−1)-dimensional Lebesgue volume at most 2, with equality
attained at two-coordinate diagonal hyperplanes u2 = √12 (1, 1, 0, . . . , 0) (and their signed coordinate permutations), while the minimum volume 1 is uniquely attained at coordinate hyperplanes
e1 = (1, 0, . . . , 0) [6, 7]. Extending Ball’s sharp section inequalities from Lebesgue measure to
the standard Gaussian measure γn−1 on u⊥ ⊂ Rn has been a central open problem in convex
geometry for over two decades.
Formally, for any radius r > 0, dimension n ≥ 2, and unit normal u ∈ S n−1 , consider the
(n − 1)-dimensional standard Gaussian measure of the central hyperplane section of the dilated
n = [−r, r]n :
cube rB∞
Z
2
n
(1.1)
γn−1 (rB∞
∩ u⊥ ) = (2π)−(n−1)/2
e−∥x∥2 /2 dHn−1 (x).
[−r,r]n ∩u⊥

Date: December 2026.

1


2

LLUIS ERIKSSON

Barthe, Guédon, Mendelson, and Naor [3] introduced this problem in connection with
q extremal
n
n
n
⊥
n−1 )
sections of ℓp balls and proved the general upper bound γn−1 (B∞ ∩ u ) ≤ γn−1 ( n−1
B∞
n ∩ u⊥ ),
for r = 1. Zvavitch [9] proved that for sufficiently small radii r, u2 maximizes γn−1 (rB∞
1
whereas for sufficiently large radii r the main diagonal un = √n (1, . . . , 1) strictly exceeds u2 ,
n
and posed as AIM Problem 1.34 [1] the determination of maximal Gaussian sections of rB∞
and sharper upper bounds at r = 1. Subsequently, König and Koldobsky [8] studied central
2
sections of the cube under Gaussian-type product weights e−b∥x∥ via Fourier-analytic methods
and established Ball-type bounds for sufficiently small parameters b, leaving open the sharp
dimension-free upper bound across all r > 0 as well as the local and asymptotic phase-transition
geometry. Recent work by Fodor and González Merino [5] computed the exact asymptotic limit
L(b) along the main diagonal un and noted that determining maximal Gaussian central sections
for larger radii and n ≥ 3 remains open. Here we give a completely self-contained proof of the
sharp dimension-free upper bound across all b ≥ 0 (covering both b ≥ λ0 and b ∈ [0, λ0 ]) and
establish four structural phase-transition theorems; determining exact finite-n maximizers at
intermediate supercritical parameters b ∈ (λ0 , b∗ (n)) remains open (Section 8).

1.1. Fourier-Analytic Normalization
and Key Quantities. Throughout the paper we pa√
rameterize the radius r = 2b by b = r2 /2 ≥ 0. For b > 0, let X (b) be a symmetric truncated
Gaussian random variable on [−1, 1] with probability density
r
Z 1
√
π
1 −bx2
−bs2
e
1[−1,1] (x),
Zb =
e
ds =
erf( b),
(1.2)
gb (x) =
Zb
b
−1
(b)

(b)

and for b = 0 let X (0) ∼ Unif[−1, 1] with Z0 = 2. Let X1 , . . . , Xn be independent copies
R1
2
of X (b) , and let φb (t) = E[cos(tX (b) )] = Z2b 0 cos(ts)e−bs ds be the characteristic function of
P
(b)
X (b) . By Fourier inversion of the density of nj=1 uj Xj at 0, the normalized Gaussian section
functional is
Z
n
1 ∞Y
(1.3)
A(u, γn [b]) := pPn u X (b) (0) =
φb (uj t) dt
j=1 j j
π 0
j=1

(where A(±ej , γn [b]) = gb (0) = √
1/Zb ). Substituting
x = ry in (1.1) scales dHn−1 (x) =
√
n−1
n−1
r
dH
(y), and using rZb = 2π erf(r/ 2) yields the exact equivalence for every r > 0
2
(b = r /2):
√

 
 2 
2π
r n
r
n
⊥
(1.4)
γn−1 (rB∞ ∩ u ) =
erf √
A u, γn
.
r
2
2
√
√
n ∩ e⊥ ) =
(As a √
check, at u = e1 , A(e1 , γn [b]) = 1/Zb = r/( 2π erf(r/ 2)), recovering γn−1 (rB∞
1
erf(r/ 2)n−1 .) Define the boundary-density ratio ε(b), variance σ 2 (b) = m2 (b), two-coordinate
diagonal value M2 (b), and asymptotic main-diagonal limit L(b) by
√
2e−b
2 b e−b
1 − ε(b)
√ ,
(1.5)
=√
,
ε(b) :=
σ 2 (b) = m2 (b) := E[(X (b) )2 ] =
Zb
2b
π erf( b)
s
r
√
b erf( 2b)
1
b
√ ,
(1.6)
M2 (b) := A(u2 , γn [b]) =
L(b) := √
=
,
π erf( b)2
π(1
−
ε(b))
2π σ(b)
p
√
with continuous extensions ε(0) = 1, m2 (0) = 1/3, M2 (0) = 1/ 2, and L(0) = 3/(2π). The
limit limn→∞ A(un , γn [b]) = L(b) follows directly from the local central limit theorem for i.i.d.
bounded densities.
1.2. Statements of the Main Theorems.
Theorem 1.1 (Sharp Global Dimension-Free
Upper Bound). Let λ0 be the unique positive
√
solution of M2 (b) = L(b), with radius r0 = 2λ0 , namely
λ0 = 0.196262745577431823778117585 . . . ,

r0 = 0.626518548133144776057378303 . . . .


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

3

(i) For every b ≥ λ0 , every dimension n ≥ 2, and every unit vector u ∈ S n−1 ,
1
(1.7)
A(u, γn [b]) ≤ L(b) = √
,
2π σ(b)
and the bound L(b) is asymptotically sharp as n → ∞ along the main diagonal un =
√1 (1, . . . , 1).
n
(ii) Subcritical and global sharp bound. For every b ∈ [0, λ0 ], every n ≥ 2, and every
u ∈ S n−1 , A(u, γn [b]) ≤ M2 (b) (attained at u2 ). Combining both regimes yields, selfcontainedly for every b ≥ 0, every n ≥ 2, and every u ∈ S n−1 ,
(1.8)

(1.9)

A(u, γn [b]) ≤ max{M2 (b), L(b)},
or equivalently in standard Gaussian measure for every radius r > 0,
√


  2   2 
r
r n
r
2π
n
⊥
,L
.
erf √
γn−1 (rB∞ ∩ u ) ≤
max M2
r
2
2
2

Corollary 1.2 (Strict Improvement over the BGMN / Zvavitch Bound at r = 1). For the
n = [−1, 1]n (r = 1, b = 1/2), Theorem 1.1 yields for every n ≥ 2 and every
standard cube B∞
n−1
u∈S
:
√


√
1 n erf(1/ 2)n
n
⊥
(1.10)
γn−1 (B∞ ∩ u ) ≤ 2π L(1/2) erf √
,
=
σ(1/2)
2
√
where 2π L(1/2) = 1.85336167662218651324109263 . . .. For every dimension n ≥ 3, this bound
is strictly smaller q
than the Barthe, Guédon,
Mendelson, and Naor (2005) / Zvavitch (2008)
q
√
n
n
n−1
upper bound γn−1 ( n−1 B∞ ) = erf( 2(n−1) )n−1 , whose asymptotic ratio to erf(1/ 2)n is
q
!
n
erf( 2(n−1)
)n−1
1
e−1/2
√
√ exp √
√
lim
=
n→∞
erf(1/ 2)n
erf(1/ 2)
2π erf(1/ 2)
= 2.08788710258573549069503037 . . . ,
representing an 11.233% reduction in the asymptotic prefactor
the BGMN/Zvavitch
√ −n(equivalently,
n
bound exceeds the sharp asymptotic limit limn→∞ erf(1/ 2) γn−1 (B∞ ∩ u⊥
n ) by 12.654%).
The proof of Theorem 1.1 rests on three structural analytic properties of the truncated Gaussian family {X (b) }b>0 established in our second theorem.
Theorem 1.3 (Threshold Uniqueness, Universal Platykurticity, and Characteristic ODE). The
truncated Gaussian family {X (b) }b≥0 satisfies:
(i) Threshold uniqueness. Both M2 (b) and L(b) are strictly increasing on [0, ∞), and the
ratio R(b) = M2 (b)/L(b) crosses 1 at a unique point λ0 enclosed by
λ0 ∈ [0.196262745577431823778117584, 0.196262745577431823778117586],
with M2 (b) > L(b) for all b ∈ [0, λ0 ) and M2 (b) < L(b) for all b > λ0 .
(ii) Universal strict platykurticity. For every b > 0, the fourth cumulant κ4 (X (b) ) = m4 (b) −
3m2 (b)2 satisfies the exact identity

(1.11)
4b2 κ4 (X (b) ) = ε(b) 3 − 2b − 3ε(b) < 0
(∀b > 0),
and at b = 0, κ4 (X (0) ) = −2/15 < 0.
(iii) Exact characteristic ODE and decay. For every b > 0, the characteristic function φb
satisfies the linear first-order differential equation
ε(b)
t
φb (t) =
sin t,
φb (0) = 1,
(1.12)
φ′b (t) +
2b
2b
with explicit integral and complex error-function representations
√

it


Z
√
t
Re
erf
b
+
s2
t2
t2
ε(b)
2 b
√
(1.13)
φb (t) = e− 4b 1 +
e 4b sin s ds = e− 4b
.
2b 0
erf( b)


4

LLUIS ERIKSSON
1

2

2

Consequently, for all b > 3/2 and all t ∈ (0, 2π], φb (t) < e− 2 σ (b)t ; for all b > 0 and
2
t > 0, |φb (t)| ≤ e−t /(4b) + ε(b)/b; and for all b ≥ 1/2 and t > 0,
p
ε(b) 4 2b/e
(1.14)
|φb (t)| ≤
+
.
t
Zb t 2
On the opposite side of the extremal problem, we give a short, completely self-contained proof
of the universal sharp lower bound for all b ≥ 0 and n ≥ 2 (recovering and unifying the minimalsection results of Hadwiger [6], Hensley [7], and Barthe, Guédon, Mendelson, and Naor [3] with
a strict equality characterization).
Theorem 1.4 (Universal Strict Minimality of Coordinate Hyperplanes). For every b ≥ 0, every
dimension n ≥ 2, and every unit vector u ∈ S n−1 ,


r n−1
1
n
⊥
,
γn−1 (rB∞ ∩ u ) ≥ erf √
(1.15)
A(u, γn [b]) ≥
,
Zb
2
with equality if and only if u = ±ej for some coordinate basis vector ej .
Finally, we determine the exact local and global geometry of the phase transition between the
two-coordinate diagonal u2 and the main diagonal un .
Theorem 1.5 (Phase-Transition Geometry and Exact Standard-Cube Threshold n = 6). Let
n ≥ 2 and b ≥ 0.
(i) Universal first-order cusp local maximality of u2 . For every b ≥ 0, every
P n ≥ 2, and
every unit tangent vector v = (v1 , −v1 , v3 , . . . , vn ) ∈ Tu2 S n−1 (so 2v12 + nj=3 vj2 = 1),
the one-sided directional derivative at u2 = √12 (1, 1, 0, . . . , 0) is given exactly by





n
−2b
X
d
u2 + δv
2e
(b)
(1.16)
A √
, γn [b] = − 2 Emax2|v1 |,
vj Xj  < 0.
2
dδ δ=0+
Zb
1+δ
j=3
In particular, u2 is an isolated strict local maximizer of A(·, γn [b]) uniformly on compact
b-intervals for every n ≥ 2, precluding any continuous bifurcation from u2 .
(ii) Instantaneous 3D stabilization. For n = 3, at b = 0 the main diagonal u3 = √13 (1, 1, 1)
has identically vanishing tangential√ Hessian HessS 2 A(u3 , γ3 [0]) = 0 (a degenerate cubic
saddle with quartic coefficient − 2764 3 along v = √12 (1, −1, 0)). As b → 0+ ,
√
3 3
(1.17)
HessS 2 A(u3 , γ3 [b]) = −
b I2 + O(b2 ),
8
so u3 becomes a strict nondegenerate local maximizer instantaneously for all sufficiently
small b > 0.
(iii) Large-b global maximality of un . For every fixed dimension n ≥ 3, there exists a finite
threshold b∗ (n) < ∞ such that for all b ≥ b∗ (n), the main diagonal un = √1n (1, . . . , 1)
(and its 2n signed unit normals, representing 2n−1 distinct central hyperplanes) is the
unique global maximizer of A(·, γn [b]) on S n−1 .
(iv) Exact standard-cube (r = 1, b = 1/2) dimension threshold n = 6. At b = 1/2, across all
dimensions n ≥ 2,
(1.18)

A(un , γn [1/2]) > A(u2 , γn [1/2]) ⇐⇒ n ≥ 6.
Moreover, for each n ∈ {3, . . . , 10} there is a certified root bc (n) of A(un , γn [b]) = M2 (b)
(with bc (5) > 1/2 > bc (6)), and
bmin
c (n) := inf{b ≥ λ0 : A(un , γn [b]) = M2 (b)} −→ λ0

(n → ∞).


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

5

1.3. Proof Architecture and Five-Layer Verification. The proof of Theorem 1.1 splits the
unit sphere S n−1 by the largest squared coordinate s = maxj u2j :
• Core regime (s ≤ 1/2, Section 3). Ball’s Hölder bound [2] gives A(u, γn [b]) ≤ supp≥2 Ψb (p),
√ R
p ∞
where Ψb (p) = π 0 |φb (t)|p dt. We prove Ψb (p) ≤ L(b) for all b ≥ λ0 and all p ≥ 2 via
three complementary regimes: (a) an analytic proof for all b ≥ 5 and all p ≥ 2 using the
2
ODE (1.12) and the Weierstrass bound sin s/s ≤ e−s /6 ; (b) an analytic large-p proof for
all p ≥ 14 and b ∈ [λ0 , 5] using universal platykurticity (1.11); and (c) a rigorous continuum
FLINT-Arb certification on [λ0 , 5] × [2,p14], combining ∂p Ψb (p) < 0 near the corner (λ0 , 2),
the zero-cost Parseval bound Ψb (p) ≤ p/2 M2 (b), composite trapezoidal integration, and
a cancellation-free deficit-versus-tail reformulation.
• Dominant-coordinate regime (s ∈ (1/2, 1), Section 4). Because 1/s < 2, Ball’s Hölder
inequality cannot be applied directly. We introduce a Hubbard-Stratonovich Weighted Hölder
2
Contraction that drops only the indicator 1|x1 |≤1 while retaining the Gaussian factor e−bx1 ,
2
rewrites e−bY as a Gaussian Fourier transform, and absorbs the resulting Gaussian damping
2
e−st /(4b) into the remaining (n−1) characteristic factors. A one-line Sign-Change Weighting
Lemma reduces every s ∈ (1/2, 1) to the single endpoint s = 1/2, closing all (b, s) except
the tiny corner (b, s) ∈ [λ0 , 11/50] × [1/2, 503/1000].
• Tiny-corner closure (Section 5). On (b, s) ∈ [λ0 , 11/50] × [1/2, 503/1000], we split by the
2
2
second-largest relative weight vmax
= maxj≥2 u2j /(1 − s) ∈ (0, 1]: Case A (vmax
≤ 1/20) uses
2
a direct Fourier-Gaussian comparison; Case B (vmax ∈ [1/20, 39/40]) uses Cauchy-Schwarz
2
followed by Ball-Hölder; and Case C (vmax
∈ [39/40, 1]) uses exact 2D orthogonal completion
of the square to show that the negative cusp drop from u2 strictly beats the quadratic radial
scaling.
All computational certifications are reproducible via five independent verification layers (Section 8) hosted in the public MIT repository https://github.com/lluiseriksson/gaussia
n-cube-sections-aim134.
2. Structural Properties: Proof of Theorem 1.3
2.1. Monotonicity, Platykurticity, and Threshold Uniqueness.
Lemma 2.1 (Moment Recurrence and Monotonicity). For every b > 0, let m2k (b) = E[(X (b) )2k ].
Then:
(i) Zb , ε(b), m2 (b), and m4 (b) are strictly decreasing functions of b on [0, ∞), while M2 (b)
and L(b) are strictly increasing on [0, ∞).
(ii) The moments satisfy the exact integration-by-parts identities
(2.1)

2b m2 (b) = 1 − ε(b),

2b m4 (b) = 3m2 (b) − ε(b).

(iii) For every b > 0,

d
m4 (b) − m2 (b)2
d
log M2 (b) = 2 m2 (b) − m2 (2b) > 0,
log L(b) =
> 0.
db
db
2m2 (b)
R1
2
Proof. Differentiating Zb = −1 e−bs ds gives Zb′ = −Zb m2 (b) < 0. For any increasing function
d
f (s2 ) on [0, 1], db
E[f ((X (b) )2 )] = − Cov((X (b) )2 , f ((X (b) )2 )) < 0 by Chebyshev’s association
inequality; taking f (y) = y and f (y) = y 2 proves m′2 (b) = − Var((X (b) )2 ) < 0 and m′4 (b) < 0.
d
Similarly, db
log ε(b) = −1 + m2 (b) < 0 since (X (b) )2 < 1 almost surely.
For (2.1), integrating by parts gives
Z 1
Z 1
 2k−1 −bs2 1
2
2k −bs2
2b
s e
ds = −s
e
+ (2k − 1)
s2k−2 e−bs ds = −2e−b + (2k − 1)Zb m2k−2 (b).
−1

(2.2)

−1

−1

Dividing by Zb yields 2bm2k (b) = (2k − 1)m2k−2 (b) − ε(b), giving (2.1) for k = 1, 2.


6

LLUIS ERIKSSON

√

d
For (2.2), note that M2 (b) = 2 Z2b /Zb2 ; since db
Z2b = −2Z2b m2 (2b) and Zb′ = −Zb m2 (b),
d
we obtain db log M2 (b) = 2(m2 (b) − m2 (2b)) > 0 because m2 is strictly decreasing. Likewise,
m′ (b)

2

d
2 (b)
log L(b) = − 2m22 (b) = m4 (b)−m
> 0.
L(b) = (2πm2 (b))−1/2 implies db
2m2 (b)

□

Proof of Theorem 1.3(ii) (Universal Strict Platykurticity). Using (2.1), we compute


2
4b2 κ4 (X (b) ) = 4b2 m4 (b) − 3m2 (b)2 = 2b 3m2 (b) − ε(b) − 3 2bm2 (b)

= 3(1 − ε(b)) − 2bε(b) − 3(1 − ε(b))2 = ε(b) 3 − 2b − 3ε(b) .
Since ε(b) > 0, it suffices to show 3 − 2b − 3ε(b) < 0 for all b > 0. When b ≥ 3/2, 3 − 2b ≤ 0 and
−3ε(b) < 0, so the inequality is immediate. When 0 < b < 3/2, the inequality 3 − 2b < 3ε(b) =
R1
2
3/ 0 eb(1−s ) ds is equivalent to

Z 1
2
2
1− b
eb(1−s ) ds < 1.
3
0
R1
2k (k!)2
P
k
2
∞ b
b(1−s
)
2
k
, we
Expanding e
= k=0 k! (1 − s ) and using Wallis’s integral 0 (1 − s2 )k ds = 2(2k+1)!
obtain


Z 1

∞ 
X
2
22k k!
2 2
2 22k−2 (k − 1)! k
b(1−s2 )
1− b
b+
b .
e
ds = 1 +
−
− ·
3
3 3
(2k + 1)! 3
(2k − 1)!
0
k=2

The linear term vanishes identically, and for every k ≥ 2 the k-th coefficient equals


22k−2 (k − 1)!
4k
2
4(k − 1) 22k−2 (k − 1)!
−
=−
·
< 0.
(2k − 1)!
2k(2k + 1) 3
3(2k + 1)
(2k − 1)!
Hence the entire sum for k ≥ 2 is strictly negative for every b ∈ (0, 3/2).

□

Proof of Theorem 1.3(i). Consider the ratio

√ p
erf( 2b) 1 − ε(b)
M2 (b)
√
R(b) =
=
.
L(b)
erf( b)2

We determine the sign of R(b) − 1 across four contiguous intervals covering [0, ∞):
(1) On [0, 3/20]:√Since M2 and L are strictly increasing, for every b ∈ [0, 3/20] we have M2 (b) ≥
M2 (0) = 1/ 2 = 0.707106 . . . > L(3/20) = 0.705023 . . . ≥ L(b) (certified in Check 1 of
verify zero float.py). Thus R(b) > 1 on [0, 3/20].
d
(2) On [3/20, 1/2]: By (2.2), db
log R(b) = 2(m2 (b) − m2 (2b)) − (m4 (b) − m2 (b)2 )/(2m2 (b)).
d
log R(b) < 0 on 70 uniform
Using the monotonicity of m2 and m4 , Check 1 certifies db
subintervals covering [3/20, 1/2]. Hence R is strictly decreasing on [3/20, 1/2], and since
R(0.19626) > 1 > R(0.19627), R(b) = 1 has a unique solution λ0 on [0, 1/2]. Bisection in
Check 1 encloses
λ0 ∈ [0.196262745577431823778117585 ± 1.62 × 10−28 ],
r0 =

p

2λ0 ∈ [0.626518548133144776057378303 ± 5.20 × 10−28 ].

(3) On [1/2, 2]: By monotonicity of M2 and L, Check 1 certifies M2 (bi+1 ) < L(bi ) across 30
uniform subintervals covering [1/2, 2], proving R(b) < 1 throughout [1/2, 2].
√
√
R∞
−b
2
ε(b)
e−b
(4) On [2, ∞): By Mills’ ratio √b e−s ds < 2e√b , we have 1 − erf( b) < √
=
erf(
b), so
2b
πb
for all b ≥ 2:
1
ε(b)
ε(b)
√ <1+
≤1+
.
2b
4
erf( b)
√
Since erf( 2b) < 1, squaring R(b) yields for all b ≥ 2:


ε 4
ε2
(2.3)
R(b)2 < 1 +
(1 − ε) = 1 −
160 + 80ε + 15ε2 + ε3 < 1,
4
256
an exact polynomial identity formalized in Lean 4 (large b ratio lt one). Thus R(b) < 1
for all b ≥ 2.
□


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

7

2.2. Characteristic ODE, Complex Error-Function Form, and Decay Bounds.
R1
2
Proof of Theorem 1.3(iii). Integrating φ′b (t) = − Z2b 0 s sin(ts)e−bs ds by parts with u = sin(ts)
2

and dv = −2bse−bs ds gives
i1 2t Z 1
2 h
2
−bs2
′
cos(ts)e−bs ds = ε(b) sin t − t φb (t),
sin(ts)e
−
2b φb (t) =
Zb
Zb 0
0
which is (1.12). Solving this first-order linear ODE with initial condition φb (0) = 1 using the
2
integrating factor et /(4b) immediately yields the first equality in (1.13). Completing the square
R1
2
it 2
t2
in −bs2 + its = −b(s − 2b
) − 4b
inside φb (t) = Zb−1 −1 e−bs +its ds gives the second equality in
(1.13).
1 2
2
For Gaussian sub-dominance on (0, 2π] when b > 3/2: compare (1.13) with Gb (t) := e− 2 σ (b)t ,
2
2
2
ε(b)t
2
Q∞
t
t
sin s
s2
which equals e− 4b e 4b ≥ e− 4b (1 + ε(b)t
k=1 (1 − k2 π 2 ) ≤
4b ). By the Weierstrass product s =
2
e−s /6 on (0, π], we have for all s ∈ (0, π] and b > 3/2:
1
1
s2 sin s
2
e 4b
≤ e−( 6 − 4b )s < 1,
s
R t s2
Rt
2
so 0 e 4b sin s ds < 0 s ds = t2 for all t ∈ (0, π]. For t ∈ (π, 2π], sin s ≤ 0 on [π, t], so
2
2
Rπ s
Rt s
ε(b) −t2 /(4b)
π2
t2
4b sin s ds ≤
4b sin s ds <
proves φb (t) < Gb (t) for
2 ≤ 2 . Multiplying by 2b e
0 e
0 e
all b > 3/2 and all t ∈ (0, 2π].
2
2
For the ODE-Bonnet bound |φb (t)| ≤ e−t /(4b) + ε(b)/b: since s 7→ es /(4b) is positive and
increasing on [0, t], Bonnet’s second mean value theorem yields ξ ∈ [0, t] such that
Z t 2
Z t
t2
s
e− 4b
e 4b sin s ds =
sin s ds = | cos ξ − cos t| ≤ 2,
0

ξ

2
ε(b)
so |φb (t) − e−t /(4b) | ≤ ε(b)
2b · 2 = b .

Finally, for the second-order integration-by-parts decay (1.14) when b ≥ 1/2: integrating
R1
2
φb (t) = Z2b 0 cos(ts)e−bs ds by parts twice yields
Z 1
ε(b) sin t
4b
2
φb (t) =
+
se−bs sin(ts) ds
t
Zb t 0
Z 1
ε(b) sin t 4be−b cos t
4b
2
=
−
+
(1 − 2bs2 )e−bs cos(ts) ds.
2
2
t
Zb t
Zb t 0
2

2

d
Since ds
(se−bs ) = (1 − 2bs2 )e−bs changes sign once at s∗ = (2b)−1/2 ∈ (0, 1] for all b ≥ 1/2, we
have
r
Z 1
Z s∗
Z 1
2
2 −bs2
2 −bs2
2 −bs2
− e−b .
(1 − 2bs )e
cos(ts) ds ≤
(1 − 2bs )e
ds −
(1 − 2bs )e
ds =
eb
0
0
s∗

Taking absolute values and applying | cos t| ≤ 1, the −e−b term cancels the boundary
contribution
√
q
−b
4
2b/e
ε(b)
ε(b)
2
4be
in the triangle inequality, yielding |φb (t)| ≤ t + Z4bt2 eb
= t + Z t2 .
□
Z t2
b

b

b

We also record the elementary monotonicity and Lipschitz bounds used by our interval verifier.
Lemma 2.2 (Chebyshev Monotonicity and Global Derivative Bounds). For all b ≥ 0 and t ≥ 0:
(i) |φ′b (t)| ≤ E[|X (b) |] ≤ 21 , |φ′′b (t)| ≤ m2 (b) ≤ 31 , and

1
|∂b φb (t)| = Cov (X (b) )2 , cos(tX (b) ) ≤ .
2
(ii) On t ∈ [0, 3] (below π), φb (t) is strictly decreasing in t and strictly increasing in b.
(iii) Bonnet’s second mean value theorem gives |φb (t)| ≤ Z2b t for all b ≥ 0, t > 0.


8

LLUIS ERIKSSON
2

Proof. Since |x| is increasing in |x| and e−bx is decreasing in |x|, Chebyshev’s inequality gives
E[|X (b) |] ≤ E[|X (0) |] = 1/2, hence |φ′b (t)| = |E[X (b) sin(tX (b) )]| ≤ 1/2. Likewise, |φ′′b (t)| =
|E[(X (b) )2 cos(tX (b) )]| ≤ m2 (b) ≤ m2 (0) = 1/3. By Popoviciu’s bound, Var((X (b) )2 ) ≤ 1/4
(values in [0, 1]) and Var(cos(tX (b) )) ≤ 1 (values in [−1, 1]), so
q

(b) 2
(b)
|∂b φb (t)| = Cov (X ) , cos(tX ) ≤ 14 · 1 = 12 .
On t ∈ (0, 3], x sin(tx) > 0 on (0, 1] implies φ′b (t) < 0, and 1 − cos(tx) is strictly increasing in
2
x2 ∈ [0, 1], so ∂b φb (t) = Cov((X (b) )2 , 1−cos(tX (b) )) > 0. Finally, e−bs is positive and decreasing
R1
R
2
ξ
on [0, 1], so Bonnet’s theorem gives | 0 cos(ts)e−bs ds| = | 0 cos(ts) ds| ≤ 1/t, yielding |φb (t)| ≤
2/(Zb t).
□
3. Core Regime (maxj u2j ≤ 1/2): Proof of Ball’s Integral Inequality
P
When max1≤j≤n u2j ≤ 1/2, set pj = u−2
≥ 2 for each nonzero uj so that j p−1
= 1. By
j
j
Hölder’s inequality and the substitution y = |uj |t,
Z
n
Y
1 ∞Y
|φb (uj t)| dt ≤
Ψb (pj )1/pj ,
(3.1)
A(u, γn [b]) ≤
π 0
j=1

uj ̸=0

where for p ≥ 2 we define Ball’s Lp integral functional

√ Z ∞
p
|φb (t)|p dt.
(3.2)
Ψb (p) :=
π 0
√
Notice Ψb (2) = M2 (b) by Parseval’s identity and limp→∞ Ψb (p) = L(b) since |φb (t/ p)|p →
1 2
2
e− 2 σ (b)t . Thus Theorem 1.1(i) for maxj u2j ≤ 1/2 reduces to proving:
Proposition 3.1 (Global Supercritical Ball-Hölder Inequality). For every b ≥ λ0 and every real
p ≥ 2, Ψb (p) ≤ L(b), with strict inequality except at (b, p) = (λ0 , 2).
We prove Proposition 3.1 completely in three exhaustive regimes: (1) all b ≥ 5 and all p ≥ 2
(purely analytic); (2) all b ∈ [λ0 , 5] and all p ≥ 14 (purely analytic given Check 3); and (3) the
compact rectangle [λ0 , 5] × [2, 14] (certified continuum Arb enclosures).
√
2b y
3.1. Regime 1: Universal
Analytic
Proof
for
All
b
≥
5
and
All
p
≥
2.
Rescale
t
=
√
√

2
2
and define φ̃b (y) := φb ( 2b y) = e−y /2 1 + ε(b)Hb (y) and G̃b (y) := Gb ( 2b y) = e−(1−ε(b))y /2 ,
where
Z √2b y 2
s
1
Hb (y) =
e 4b sin s ds.
2b 0
R∞
Then Ψb (p) < L(b) is equivalent to 0 (G̃b (y)p − |φ̃b (y)|p ) dy > 0. By the ODE-Bonnet bound
2
2
in Theorem 1.3(iii), |Hb (y)| ≤ 1b ey /2 for all y ≥ 0, so |φ̃b (y)| ≤ e−y /2 + ε(b)
b .
ew+
For each b ≥ 5, let w+ (b) > 1 be the unique solution larger than 1 of w+ = b, and set Y+ (b) :=
p
2w+ (b). Since w 7→ ew /w is strictly increasing on (1, ∞) and e2.54 /2.54 = 4.9919 . . . < 5 ≤ b,
we have w+ (b) > w∗ := 2.54 for all b ≥ 5. Moreover, since e−w+ (b) = bw+1 (b) ,
√
(1) Zero-crossing-free inner dominance on (0, Y+ (b)]. For y ∈ √
(0, π/ 2b], Theorem 1.3(iii)
2
gives φ̃b (y) < G̃b (y) and φ̃b (y) > e−y /2 > 0. For y ∈ (π/ 2b, Y+ (b)], set x = y 2 /2 ∈
[π 2 /(4b), w+ (b)]. Since x 7→ ex /x is decreasing on (0, 1] and increasing on [1, ∞), its maximum on [π 2 /(4b), w+ (b)] is attained at an endpoint: at x = w+ (b) it equals b, while at x0 =
2
2
2
π 2 /(4b) ∈ (0, 1) we have ex0 /x0 = π4b2 eπ /(4b) ≤ b because eπ /(4b) ≤ eπ /20 < 1.65 < π 2 /4 for
2

2

2

2

εy 2 /2

all b ≥ 5. Hence 1b ey /2 ≤ y2 , which gives |Hb (y)| ≤ 1b ey /2 ≤ y2 < e ε −1 and therefore
|φ̃b (y)| < G̃b (y) on all of (0, Y+ (b)].
−w∗ +
(2) Uniform outer maximum on [Y+ (b), ∞). On [Y+ (b), ∞), |φ̃b (y)| ≤ e−w+ (b) + ε(b)
b ≤ e
ε(5)
5 =: M5 < 1/10 (certified in Check 4).


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

9
2

(3) Exact Parseval-weighted tail bound for all p ≥ 2 and b ≥ 5. Write φ̃b (y) = e−y /2 + ∆b (y),
2
2
where |∆b (y)| ≤ ε(b)/b. Since G̃b (y) = e−(1−ε)y /2 > e−y /2 everywhere, we have |φ̃b (y)| −
G̃b (y) ≤ |∆b (y)| and therefore


2
2
|φ̃b (y)|2 − G̃b (y)2 + ≤ |φ̃b (y)| + e−y /2 |∆b (y)| ≤ 2e−y /2 + |∆b (y)| |∆b (y)|.
For every p ≥ 2 and all a > c ≥ 0, setting r = c/a ∈ [0, 1), the function g(r) = p2 (1 − r2 ) −
(1 − rp ) satisfies g(1) = 0 and g ′ (r) = −pr(1 − rp−2 ) ≤ 0 on [0, 1], so ap − cp ≤ p2 ap−2 (a2 − c2 ).
Applying this pointwise on [Y+ (b), ∞) where |φ̃b (y)| ≤ M5 yields


p
2
|φ̃b (y)|p − G̃b (y)p + ≤ M5p−2 2e−y /2 |∆b (y)| + |∆b (y)|2 .
2
√
√
R∞
2
2 ε(b)
2 ε(b)
e−w+ (b)
For the first term, Y+ (b) 2e−y /2 |∆b (y)| dy ≤ 2ε(b)
·
=
≤
√ 3/2 . For the
3/2
3/2
2
b
Y+ (b)
b w+ (b)
w∗
5b
p
2
2
−bx
−t
/(4b)
\
on R, Parseval’s
second term, since φb (t) − e
= gb − hb (t) where hb (x) = b/π e
identity gives
Z ∞
Z ∞
2
π
2
|∆b (y)| dy ≤ √
gb (x) − hb (x) dx
2b −∞
Y+ (b)


√ !2 r
Z ∞
√
1 − erf( b)
π
b
2b
2
√
=√ 
e−2bx dx
erf( 2b) +
2π
π
2b
erf( b)
1
! √
r

π
b
π
π
ε(b)2
ε(b)2
ε(b)
√ + √
≤√
+
≤
ε(5) 3/2 ,
2
4b
2π
8b
b
8 5 8 2
2b
√
√
√
R
∞ −2bx2
π erf( b)2 ε(b)2
e−2b
erf(
e
dx
≤
=
using Mills’ ratio 1 − erf( b) < ε(b)
b)
and
. Com2b
4b
1
16b2
bining both terms yields the uniform outer tail bound
Z ∞

ε(b)
p
(3.3)
|φ̃b (y)|p − G̃b (y)p + dy ≤ M5p−2 Ctail 3/2 ,
2
b
Y+ (b)
√
√

π
ε(5) ≈ 0.1626.
where Ctail := 3/22√ + 8√π5 + 8√
2
w∗
5
√
2
(4) Explicit inner deficit lower bound on [0, π/ 2b]. On s ∈ [0, π], since sins s ≤ e−s /6 and b ≥ 5,
1
7
we have 16 − 4b
≥ 60
(formalized in Lean 4: large b sin gauss exponent), whence
7

2

7 2
sin s
1 − e− 60 π
≥ 1 − e− 60 s ≥ csin s2 ,
csin :=
> 0.069.
s
π2
√
2
2
b 4
Integrating s(1 − es /(4b) sin s/s) from 0 to 2b y yields y2 − Hb (y) ≥ csin
2 y for all y ∈
√
√
2
2
2
[0, π/ 2b]. Since φ̃b (y) ≥ e−y /2 on [0, π/ 2b] and G̃b (y) − φ̃b (y) ≥ ε(b)e−y /2 ( y2 − Hb (y)),
the convexity inequality ap − cp ≥ pcp−1 (a − c) gives
Z π/√2b
Z π

p 2
csin b
p
p
−5/2
(3.4)
G̃b (y) − φ̃b (y) dy ≥ p ε(b)
(2b)
e− 4b s s4 ds.
2
0
0
R π −γs2 4
Let J4 (γ) := 0 e
s ds. Comparing (3.3) with (3.4) across four exhaustive subcases in
Check 4 (note that p cancels identically on [2, 2b]):
p
23
tail /2
• p ∈ [2, 23/10]: 4b
≤ 200
, and Check 4 certifies (c /(8√C2))J
< 0.49 < 1.
(23/200)
s2

1 − e 4b

sin

4

3/10
p
3
≤ 20
and M5p−2 ≤ M5 , certified in Check 4.
• p ∈ [23/10, 3]: 4b
p
• p ∈ [3, 2b]: 4b
≤ 21 and M5p−2 ≤ M5 , certified in Check 4.
p
Rπ
p 2
5/2 J (1/2), so
p/(4b) s gives 0 e− 4b s s4 ds ≥ ( 2b
• p > 2b ≥ 10: substituting u =
4
p)
tail/def is bounded by a multiple of p5/2 M5p−2 b−5/2 , which is strictly decreasing for
5
p ≥ 10 (since 20
+ log M5 < 0) and b ≥ 5, and is certified < 1 at (b, p) = (5, 10) in

Check 4.
This proves Ψb (p) < L(b) for every b ≥ 5 and every p ≥ 2.


10

LLUIS ERIKSSON

3.2. Regime 2: Analytic Large-p Proof for All b ∈ [λ0 , 5] and p ≥ 14. We partition
[λ0 , 5] into R1 = [λ0 , 2] (with inner cutoff t0 = 7/2 and tail cap ρ1 = 26/100) and R2 = [2, 5]
(with t0 = 6 and ρ2 = 18/100). On [λ0 , 5], Check 3 certifies on 485 uniform intervals that
m22 4
m32 6
m2 2
4 4
|κ4 (X (b) )|/m2 (b)3 > 1. Since φb (t) ≤ 1 − m22 t2 + m
24 t and Gb (t) ≥ 1 − 2 t + 8 t − 48 t , we
obtain analytically
|κ4 | 4 m32 6
t −
t ,
Gb (t) − φb (t) ≥
24
48
which is strictly positive on all of (0, 7/5] (since t2 ≤ 49/25 < 2 < 2|κ4 |/m32 ) and satisfies the
quantitative lower bound Gb (t) − φb (t) ≥ |κ484 | t4 on (0, 1] (since t2 ≤ 1 < |κ4 |/m32 ). Check 3
then certifies |φb (t)| < Gb (t) on R1 × [7/5, 7/2] and φb (t) > −Gb (t) on R2 × [3, 6] (recall
Theorem 1.3(iii) already gives φb (t) < Gb (t) analytically on R2 × (0, 6]), together with |φb (t)| <
ρk on Rk ×[t0 , ∞) (closed beyond t = 8 on R1 and t = 20 on R2 by Bonnet’s bound 2/(Zb t) < ρk ).
Check 3 also certifies |φb (t)| < Gb (t) on [1, 2] × [7/2, 9/2] and [7/2, 5] × [6, 15/2] for later use in
Checks 5 and 6.
√
Now let p ≥ 14 and b ∈ Rk . Since pm2 (b) > 1, the interval Ip = [(2 pm2 )−1 , (pm2 )−1/2 ] lies
inside (0, 1] ⊂ (0, 7/5]. Setting c4 = |κ4 |/48, on Ip we have Gb (t) − φb (t) ≥ c4 t4 and hence, via
(1 − u)p ≤ (1 + pu)−1 ,
Gb (t)p − φb (t)p ≥ Gb (t)p

x(p)
pc4 t4
≥ e−1/2
,
1 + pc4 t4
1 + x(p)

x(p) :=

c4
.
16pm22
−1/2

x(p)
1
Integrating over Ip (of length 2√pm
) gives the deficit lower bound def(p) ≥ 2e√pm2 1+x(p)
, while
2
Bonnet’s bound on [t0 , ∞) gives the tail upper bound

Z ∞
Z ∞
4
2 2
p−2
p
dt = ρp−2
=: tail(p).
|φb (t)| dt ≤ ρk
k
Zb t
t0 Zb2
t0
t0

Since x(p)/(1 + x(p)) is bounded below by const/p, the ratio tail(p)/def(p) is bounded by a
3
3
+ log ρk ≤ 28
+ log ρk < 0 is strictly negative for all
multiple of p3/2 ρpk , whose log-derivative 2p
p ≥ 14. Check 4 certifies at p = 14:
tail(14)
tail(14)
≤ 0.02395 < 1 (on R1 ),
≤ 0.00224 < 1 (on R2 ).
def(14)
def(14)
Thus Ψb (p) < L(b) for all b ∈ [λ0 , 5] and all p ≥ 14.
3.3. Regime 3: Continuum FLINT-Arb Certification on [λ0 , 5] × [2, 14]. Every compact
box B × P = [b0 , b1 ] × [p0 , p1 ] ⊂ [λ0 , 5] × [2, 14] is certified in Check 5 of verify zero float.py
using rigorous ball arithmetic (zero IEEE floats) via three exact mechanisms:
(1) Corner derivative certification (Check 5a). Differentiating (3.2) gives


Z ∞
∂Ψb (p)
1
p 1
= √
fp (|φb (t)|) dt,
fp (u) := u
+ p log u .
∂p
π p 0
2
For fixed p ≥ 2, fp is strictly decreasing on [0, e−3/(2p) ] and strictly increasing on [e−3/(2p) , 1],
so its exact maximum over any subinterval [ulo , uhi ] ⊂ [0, 1] equals max{fp (ulo ), fp (uhi )}.
Moreover, whenever 2/(Zb Tcut ) < e−1/(2p0 ) , we have fp (|φb (t)|) < 0 for all t ≥ Tcut , so
dropping [Tcut , ∞) yields a valid upper bound. On 15 adaptive continuum Arb boxes covering
[λ0 , 11/50]×[2, 23/10] and [11/50, 3/10]×[2, 43/20] (with Tcut = 10 and 400 panels), Check 5a
certifies
∂Ψb (p)
(3.5)
≤ −0.0004410248 < 0,
∂p
which simultaneously proves Ψb (p) < Ψb (2) = M2 (b) ≤ L(b) on these two corner regions and
provides the quantitative mean-value slope cdp ≥ 0.0004410248 on [λ0 , 11/50] × [2, 23/10]
used in Section 5.


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

11

p
(2) Direct quadrature with Parseval shortcut (Check 5b-A/B). Whenever pp
1 /2 M2 (b1 ) < L(b0 ),
the trivial inequality |φb (t)|p ≤ φb (t)2 immediately certifies Ψb (p) ≤ p/2 M2 (b) < L(b)
with zero numerical integration. Otherwise, on [0, 3], φb (t)p ≤ φb1 (t)p0 is integrated by composite trapezoidal rule (N1 = 72) with exact C 2 remainder |(φp )′′ | ≤ p(p−1)
+ p3 (Lemma 2.2).
4
On [3, Tcut ], |φb (t)|p is C 2 everywhere for p ≥ 2; bounding |φb (t)|p0 ≤ |φbmid (t)|p0 +p0 Wkp0 −1 rb
(where rb = (b1 − b0 )/2 and Wk ≥ max |φb | on panel k) allows composite trapezoidal integration at bmid plus the Parseval and Bonnet tails on [Tcut , ∞).
(3) Cancellation-free deficit-versus-tail certification (Check 5b-C/D). On [λ0 , 2] × [4, 14] (w0 =
7/2), [2, 7/2] × [2, 14] (w0 =
the strictly
R ∞6), and [7/2, 5] × [2, 14] (w0 = 15/2), discardingR w
positive outer Gaussian tail w0 Gb (t)p dt > 0 reduces Ψb (p) < L(b) to certifying 0 0 (Gb (t)p −
R∞
√
|φb (t)|p ) dt > w0 |φb (t)|p dt, which cancels both L(b) and p. Using Gp − |φ|p ≥ Gp1 (1 −
(|φ|/G)p0 ) whenever |φ| < G, together with the wrapping-free ODE lower bound on [0, 6] for
p−1 ) = θ(1−θ p−2 ) ≥ 0 for all p ≥ 2 and θ ∈
b ≥ 2 (using the exact identity (1−θp )−(1−θ)(1+θ
R∞
[0, 1]) and the closed-form second-IBP tail T (A/t + B/t2 )2 dt = A2 /T + AB/T 2 + B 2 /(3T 3 )
from (1.14), Check 5 certifies the entire rectangle [λ0 , 5]×[2, 14] in 1733 continuum Arb boxes
(see Table 2 for the exact sub-rectangle partition; the tightest margin 3.449 × 10−8 occurs
in Check 5b-A immediately adjacent to the tangency corner (λ0 , 2) where M2 (λ0 ) = L(λ0 )).
This completes the proof of Proposition 3.1.
4. Dominant-Coordinate Regime (s = u21 ∈ (1/2, 1)): Hubbard-Stratonovich
Contraction
Without loss of generality assume u1 ≥ u2 ≥ · · · ≥ un ≥ 0 with s := u21 ∈ (1/2, 1) (if
P
u
(b)
s = 1, then A(e1 , γn [b]) = 1/Zb < M2 (b) ≤ L(b) by Theorem 1.4). Write Y := nj=2 u1j Xj .
(b)

(b)

Conditioning on (X2 , . . . , Xn ) gives
h
i
h
i
1
1
1
2
2
E[gb (Y )] = √
E e−bY 1|Y |≤1 ≤ √
E e−bY .
(4.1)
A(u, γn [b]) =
u1
s Zb
s Zb
2

The decisive idea is that dropping only 1|Y |≤1 retains the Gaussian weight e−bY . Applying the
R ∞ − ξ2 iξY
√
2
1
4b e
Hubbard-Stratonovich Fourier identity e−bY = √4πb
dξ and substituting ξ = s t
−∞ e
yields
Z ∞
n
st2 Y
1
(4.2)
A(u, γn [b]) ≤ √
e− 4b
φb (uj t) dt.
Zb πb 0
j=2
P
Set vj2 := u2j /(1 − s) for j = 2, . . . , n so that nj=2 vj2 = 1, and define pj := vj−2 ≥ 1. Applying
1/pj
√
Q  st2
and substituting y =
Hölder’s inequality with exponents pj to nj=2 e− 4b |φb ( 1 − s vj t)|pj
√
1 − s vj t in each factor yields:
Lemma 4.1 (Hubbard-Stratonovich Weighted Hölder Contraction). For every b > 0, every
n ≥ 2, and every u ∈ S n−1 with s = u21 ∈ (1/2, 1),
n
Y
(4.3)
A(u, γn [b]) ≤
Φb,s (pj )1/pj ≤ sup Φb,s (p),
j=2
uj ̸=0

p≥1

s
1
where for p ≥ 1 and α(b, s) := 4b(1−s)
≥ α0 (b) := 4b
,
Z ∞
r
1
p
2
(4.4)
Φb,s (p) :=
e−p α(b,s) t |φb (t)|p dt,
Zb πb(1 − s) 0

whose p → ∞ limit is
(4.5)

Φb,s (∞) := lim Φb,s (p) =
p→∞

1
1
p
= p
.
Zb s + 2bm2 (b)(1 − s)
Zb 1 − (1 − s)ε(b)


12

LLUIS ERIKSSON

Remarkably, Φb,s (p) < Φb,s (∞) for all s ∈ [1/2, 1) reduces in one line to the single endpoint
s = 1/2.
Lemma 4.2 (Sign-Change Weighting Lemma). Suppose b > 0 and w0 > 0 satisfy |φb (t)| <
1
2
Gb (t) = e− 2 m2 (b)t for all t ∈ (0, w0 ], and suppose that for a given p ≥ 1 the positive-part
1
endpoint inequality holds at s = 1/2 (α0 = 4b
):
Z ∞
Z w0


2
−pα0 t2
p
p
e−pα0 t |φb (t)|p − Gb (t)p + dt.
e
Gb (t) − |φb (t)| dt >
(4.6)
w0

0

Then Φb,s (p) < Φb,s (∞) holds for EVERY s ∈ [1/2, 1). (In particular, since (|φb |p − Gpb )+ ≤
|φb |p , the stronger full-tail inequality with |φb (t)|p on the right-hand side of (4.6) also implies
Φb,s (p) < Φb,s (∞) for every s ∈ [1/2, 1).)
2

2s−1
Proof. For any s ∈ [1/2, 1), ∆α := α(b, s) − α0 = 4b(1−s)
≥ 0, so the weight W (t) := e−p ∆α t is
positive and nonincreasing on [0, ∞): W (t) ≥ W (w0 ) > 0 for t ∈ [0, w0 ] and 0 < W (t) ≤ W (w0 )
for t ≥ w0 . Since Gb (t)p − |φb (t)|p > 0 on (0, w0 ] and Gb (t)p − |φb (t)|p ≥ − |φb (t)|p − Gb (t)p +
on [w0 , ∞),
Z ∞

2
e−pα(b,s)t Gb (t)p − |φb (t)|p dt
0
Z w0

2
≥
W (t) e−pα0 t Gb (t)p − |φb (t)|p dt
0
Z ∞

2
−
W (t) e−pα0 t |φb (t)|p − Gb (t)p + dt
w0
Z w0

2
≥ W (w0 )
e−pα0 t Gb (t)p − |φb (t)|p dt
0

Z ∞

2
−
e−pα0 t |φb (t)|p − Gb (t)p + dt > 0.
w0

q
R∞
2
π
yields Φb,s (p) < Φb,s (∞). (The abstract
Evaluating 0 e−pα(b,s)t Gb (t)p dt = 21 p(α(b,s)+m
2 (b)/2)
weighting inequality w1 Iin − w2 Iout > 0 for Iin > Iout ≥ 0 and w1 ≥ w0 ≥ w2 ≥ 0, w0 > 0, is
formalized in Lean 4 as sign change weighting core.)
□
Proposition 4.3 (Dominant-Coordinate Closure Outside the Tiny Corner). For every b ≥ λ0 ,
every s ∈ [1/2, 1), and every p ≥ 1, we have Φb,s (p) < Φb,s (∞). Moreover:
(i) Φb,s (∞) < L(b) for all b ≥ 11/50 and all s ∈ [1/2, 1);
(ii) Φb,s (∞) < L(b) for all b ∈ [λ0 , 11/50] and all s ∈ [503/1000, 1).
Consequently, A(u, γn [b]) < L(b) whenever s = maxj u2j ∈ (1/2, 1) and (b, s) ∈
/ [λ0 , 11/50] ×
(1/2, 503/1000).
Proof. Step 1: Verification of (4.6) for all b ≥ λ0 and all p ≥ 1.
√
2
2
2b, e−pα0 t = e−py /2 , so the inner deficit
• For b ≥ 5 and all
p
≥
1:
in
rescaled
y
=
t/
√
R
p
2
b
−5/2 π e− 2b s s4 ds, while on [Y (b), ∞)
integral on [0, π/ 2b] satisfies defHS ≥ pε(b) csin
+
2 (2b)
0
the convexity bound ap − cp ≤ pap−1 (a − c)+ together with |φ̃b (y)| − G̃b (y) ≤ ε(b)/b and
R∞
1
−y 2 /2 dy ≤ e−w+ (b) = √
yields
Y+ (b) e
Y+ (b)
2 b w+ (b)3/2
Z ∞

1
ε(b)
2
e−py /2 |φ̃b (y)|p − G̃b (y)p + dy ≤ p (M5 e−w∗ )p−1 √ 3/2 √ 3/2 .
Y+ (b)
2 w∗
5 b
Check 4 certifies all three subcases p ∈ [1, 3/2] (ratio < 0.59 < 1), p ∈ [3/2, b], and p > b ≥ 5
5
(since 10
+ log(M5 e−w∗ ) < 0).
1
• For b ∈ [λ0 , 5] and p ≥ 14: setting m̃2 (b) = m2 (b) + 2b
, the same large-p argument
2
−pα
t
0
0 in the tail, and Check 4 certifies
of Section 3.2 gains the extra damping factor e
tailHS (14)/def HS (14) ≤ 2.89 × 10−9 on R1 and ≤ 2.03 × 10−13 on R2 .


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

13

• For b ∈ [λ0 , 5] and p ∈ [1, 14]: Check 6 certifies (4.6) in 167 continuum Arb boxes covering
[λ0 , 5] × [1, 14] (using w0 = 7/2 on [λ0 , 1], w0 = 9/2 on [1, 2], w0 = 6 on [2, 7/2], and
2
p0 −p0 αlo Tfar

w0 = 15/2 on [7/2, 5], with the exact Gaussian-damped Bonnet tail (2/(Zmin T2pfar0 α))lo Tefar
).
Crucially, because |φb (t)|p is not C 2 at zeros of φb when p ∈ [1, 2), Check 6 does not use the
C 2 trapezoid rule: on [0, 3] it uses direct point-monotonicity Riemann lower bounds (using
φb (t) > 0, decreasing in t, increasing in b), and on [3, w0 ] and [w0 , Tfar ] it uses direct interval
Riemann enclosures of |φb (t)| on each subpanel [tk , tk+1 ], requiring zero smoothness of |φb |p .
By Lemma 4.2, Φb,s (p) < Φb,s (∞) for all b ≥ λ0 , s ∈ [1/2, 1), and p ≥ 1.
Step 2: Comparison Φb,s (∞) < L(b). Since Φb,s (∞) is strictly decreasing in s, it suffices
to check s = 1/2 for b ≥ 11/50 and s = 503/1000 for b ∈ [λ0 , 11/50]. For all b ≥ 2, using
1√
< 1 + ε(b)
4 from the proof of Theorem 1.3(i),
erf( b)


Φb,1/2 (∞) 2
(1 + ε/4)2 (1 − ε)
1 − ε(b)
ε2 (14 + 2ε)
√
<
(4.7)
=
=1−
< 1,
L(b)
1 − ε/2
16(2 − ε)
erf( b)2 (1 − ε(b)/2)
an exact polynomial identity formalized in Lean 4 (large b hs contraction). On [11/50, 2]
(at s = 1/2) and [λ0 , 11/50] (at s = 503/1000), Check 6 certifies Φb,s (∞) < L(b) via adaptive
monotonicity enclosures (62 + 12 intervals).
□
5. Tiny-Corner Closure: (b, s) ∈ [λ0 , 11/50] × (1/2, 503/1000)
To finish the proof of Theorem 1.1, it remains only to
< L(b) when b ∈
√ show A(u, γn [b])P
2
[λ0 , 11/50] and s = u1 ∈ (1/2, 503/1000). Let vj := uj / 1 − s for j ≥ 2 ( nj=2 vj2 = 1), and
2
let vmax
:= maxj≥2 vj2 ∈ (0, 1]. We exhaust (0, 1] by three complementary cases, all certified in
Check 7 of verify zero float.py.
Pn
(b)
2
5.1. Case A: Small Second Coordinate (vmax
≤ 1/20). Let W :=
j=2 vj Xj , R :=
p
√
2
2
s/(1 − s), and define h(y) := ( s Zb )−1 e−by /R 1|y|≤R , so that A(u, γn [b]) = E[h(W )]. Let
G ∼ N (0, m2 (b)). Direct Gaussian integration gives
√ 
1
1
b(1 − s)
p
erf R ceff ,
+
.
E[h(G)] = √
ceff :=
s
2m
s Zb 2m2 (b) ceff
2 (b)
RR
1
The Fourier transform of h is ĥ(t) = −R eity h(y) dy = √Rs φb (Rt) = √1−s
φb (Rt). By Plancherel’s
identity,
Z ∞
1
1
2
|E[h(W )] − E[h(G)]| ≤ √
|φb (Rt)| φW (t) − e− 2 m2 t dt.
π 1−s 0
√
√
√
7
Set tcut := 2 20 = 7 5. For t ∈ [0, tcut ], every argument |vj |t ≤ √120 · 7 5 = 7/2 lies in
the sub-dominance region of Check 3, where 0 ≤ Gb (τ ) − φb (τ ) ≤ C4 τ 4 with C4 = 8/1000
(proved analytically on [0, 1] via |κ4 |/24 + 1/720
<Q
8/1000, and
on [1, 7/2] in Check 7a).
Q
P certifiedQ
Using the telescoping product inequality | j aj − j cj | ≤ j |aj − cj | k̸=j ak (valid whenever
1

2 2

19

2

|ck | ≤Pak , which holds on [0, 7/2] P
by Check 3) with ak = e− 2 m2 vk t and ck = φb (vk t), together
n
2
4
with j=2 vj ≤ vmax ≤ 1/20 and k̸=j vk2 ≥ 1 − 1/20 = 19/20, we get on [0, tcut ]:
1

2

2
φW (t) − e− 2 m2 t ≤ C4 vmax
t4 e− 40 m2 t .
R∞
p
1
2
Using |φb (Rt)| ≤ 1 and 0 t4 e− 2 βt dt = 3 π2 β −5/2 gives the inner error bound
r 
−5/2
C4
π 19
√
errin ≤
·3
m2
.
2 20
20π 1 − s
For t ≥ tcut , split {2, . . . , n} into Iin := {j : |vj |t ≤ 7/2} and Iout := {j : |vj |t > 7/2}. By
P
1
2 2
Check 3, |φb (vj t)| ≤ e− 2 m2 vj t on Iin and |φb (vj t)| ≤ 0.26 on Iout . If j∈Iin vj2 ≥ 1/2, then
P
1
2
|φW (t)| ≤ e− 4 m2 tcut ; otherwise j∈Iout vj2 > 1/2 strictly, which since vj2 ≤ 1/20 forces |Iout | ≥ 11
1

2

and hence |φW (t)| ≤ 0.2611 < 0.2610 . Thus |φW (t)| ≤ Stail := max(e− 4 m2 tcut , 0.2610 ) for all


14

LLUIS ERIKSSON

R∞
(b)
√2 , and Proposition 3.1
t ≥ tcut . By Cauchy-Schwarz, Parseval’s identity π1 0 φb (Rt)2 dt = M
2R
R
∞
applied to W ( π1 0 |φW (t)| dt ≤ supp≥2 Ψb (p) ≤ L(b)),
√
 Z
1/2  Z ∞
1/2
Z ∞
1
1
Stail 1 ∞
2
√
|φb (Rt)| |φW (t)| dt ≤ √
φb (Rt) dt
|φW (t)| dt
π 0
π 1 − s tcut
1−s π 0
s
√
Stail
M2 (b) L(b)
√
,
≤√
1−s
2R
R∞
1
1
2
2
1
while π√11−s tcut e− 2 m2 t dt ≤ √1−s
e− 2 m2 tcut (since πm2 tcut > 1). Splitting [λ0 , 11/50] into 4
subintervals for E[h(G)], Check 7a certifies over the entire tiny corner:
A(u, γn [b]) ≤ E[h(G)] + errin + errtail ≤ 0.68924 < 0.70944 ≤ L(b).
2
5.2. Case B: Intermediate
√ Second Coordinate (vmax ∈ [1/20, 39/40]). Apply CauchySchwarz to separate u
P1 = s from the remaining coordinates, followed by Hölder’s inequality
with exponents vj−2 ( nj=2 vj2 = 1):
1/2

1/2
 Z ∞
Z ∞Y
n
√
√ 2
1
1

φb ( s t) dt
|φb ( 1 − s vj t)|2 dt
A(u, γn [b]) ≤
π 0
π 0
j=2


(5.1)

≤

M2 (b)
√
2s

1/2



n
Y

1/2

2
p 1
Ψb (2/vj2 )vj 
2(1 − s) j=2

n
2
M2 (b)1/2 Y
=
Ψb (2/vj2 )vj /2 .
1/4
(4s(1 − s)) j=2

2
2
Let j ∗ achieve vj2∗ = vmax
∈ [1/20, 39/40], so p∗ := 2/vmax
∈ [80/39, 40]. Since M2 (b) ≤ L(b)
2
∗
and Ψb (2/vj ) ≤ L(b) for every j ̸= j (Proposition 3.1), (5.1) implies
 ∗

Ψb (p∗ ) 1/p
.
A(u, γn [b]) ≤ L(b) (4s(1 − s))−1/4
L(b)
∗

Thus A(u, γn [b]) < L(b) holds whenever Ψb (p∗ ) < L(b) (4s(1 − s))p /4 . Since 4s(1 − s) ≥
p/4
4(0.503)(0.497) = 0.999964 =: ηs on [1/2, 503/1000], Check 7b certifies Ψb (p) < L(b) ηs across
all p ∈ [80/39, 40] on [λ0 , 11/50]:
• On p ∈ [80/39, 23/10]: by Check 5a (3.5) and the mean value theorem, Ψb (p) ≤ M2 (b) −
23/40
2
< L(b) ηs
(2.26 × 10−5 > 1.47 × 10−5 ).
cdp (p − 2) ≤ L(b) − cdp · 39
• On p ∈ [23/10, 4]: certified via adaptive continuum Arb quadrature (certify caseB psi).
• On p ∈ [4, 12]: certified via cancellation-free deficit-versus-tail (certify deficit rect) with
p/4
extra margin √πp L(b)(1 − ηs ).
• On p ∈ [12, 40]: certified via the exact Taylor-deficit lower bound on [0, 1], using Gb (t) −
m3
φb (t) ≥ ( |κ244 | − 482 )t4 (margins 3.8× to 12.6×).
2
5.3. Case C: Near-u2 Cusp Neighborhood
[39/40, 1]). Set ρ2 := 1 − u21 − u22 =
p (vmax ∈ p
2 ) ≤ 1/80, and write u = ( 1 − ρ2 a ,
2 = 1,
(1 − s)(1 − vmax
1 − ρ2 a2 , ρw) where a21 + a√
1
2
n−3
a1 ≥ a2 > 0, and w ∈ S
(if n = 2, then ρ = 0 and s > 1/2 implies a1 > 1/ 2, so
∆ := a1 − a2 > 0 and A(u, γ2 [b]) = Fa (0) < M2 (b) ≤ L(b) directly by (5.4) below). Assuming
0.503
ρ > 0, we have a21 = s/(1 − ρ2 ) ≤ 79/80
< 51/100, so a22 ≥ 49/100 and a2 ≥ 7/10. Setting
p
√
Pn
(b)
W := j=3 wj Xj , c := ρ/ 1 − ρ2 > 0, and ∆ := a1 −a2 ≥ 0, we have 4c ≤ 4/ 79 < 7/10 ≤ a2
(certified in Check 7c).
Conditioning on W and using the exact 2D orthogonal completion-of-square identity

(a21 + a22 )(x21 + x22 ) = (a1 x1 + a2 x2 )2 + (a2 x1 − a1 x2 )2


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

15

(formalized in Lean 4 as completion of square 2d), we write


1
E Fa (cW ) ,
(5.2)
A(u, γn [b]) = p
1 − ρ2
−bz 2 R
2
where Fa (z) := pa X (b) +a X (b) (z) = e Z 2 Ia (z) e−by dy, with the integration interval Ia (z) =
1

1

2

b

2

+
[ℓ−
[−1, 1] and x
2 = a2 z − a1 y ∈ [−1, 1]. For
a (z), ℓa (z)] determined by x1 = a1 z + a2 y ∈ 
1+a
z
−1+a2 z
1−a
z
2
1
, so the
and ℓ−
z ∈ [0, a2 ], direct calculation gives ℓ+
a (z) =
a (z) = min
a2 ,
a1
a1
−
length ℓa (z) = ℓ+
a (z) − ℓa (z) satisfies the exact identity
(
2
,
ℓa (z) = aa11 +a2 −z
= a21 − z−∆
a1 a2
a1 a2 ,

0 ≤ z ≤ ∆,
∆ < z ≤ a2 .
2

By Hardy-Littlewood symmetric decreasing rearrangement applied to y 7→ e−by , every interval
R
R ℓ/2
R 1/a
R 1/a
2
2
2
2
I of length ℓ ≤ 2/a1 satisfies I e−by dy ≤ −ℓ/2 e−by dy = −1/a1 1 e−by dy − 2 ℓ/2 1 e−by dy.
√
2
2
Since a1 ≥ 1/ 2 implies 1/a21 ≤ 2 and hence e−by ≥ e−2b on [0, 1/a1 ], and since e−bz ≤ 1 and
Fa is even, we obtain for all |z| ≤ a2 :
Fa (0) − Fa (z) ≥

(5.3)

e−2b (|z| − ∆)+
.
a1 a2
Zb2

On the other hand, comparing Fa (0) with M2 (b) = F1/√2 (0) = Z22
M2 (b) − Fa (0) =

2
Zb2

Z √2

b

2

e−by dy ≥

1/a1

2e−2b
Zb2


√
1
2−
a1


=

R √2 −by2
dy directly yields
0 e

e−2b 2a2 (a1 + a2 ) ∆
√
,
Zb2
2a1 + 1 a1 a2

where we used 2a21 − 1 = a21 − a22 = (a1 + a2 )∆. Letting cgeom :=

2a2,min (a1,min +a2,min )
√
2 a1,max +1

19
> 20

(certified in Check 7c), adding this to (5.3), and using a1 a2 ≤ 1/2 together with ∆ + (|z| − ∆)+ =
max(∆, |z|) ≥ |z| gives the unified cusp lower bound for all |z| ≤ a2 :
M2 (b) − Fa (z) ≥

(5.4)

2cgeom e−2b
e−2b cgeom
max(∆,
|z|)
≥
|z|.
Zb2 a1 a2
Zb2

Because 4c < a2 , the event {|W | ≤ 4} ensures |cW | ≤ a2 , while Fa (z) ≤ Fa (0) ≤ M2 (b) holds
for all z ∈ R by symmetric rearrangement. Therefore


2cgeom e−2b
M2 (b) − E[Fa (cW )] ≥
c
E
|W
|
1
.
|W
|≤4
Zb2
We lower-bound E[|W | 1|W |≤4 ] universally for any w ∈ S n−3 using only E[W 2 ] = m2 (b) and
4
2
E[W
|] ≥ E[W 2 ]3/2 /E[W 4 ]1/2 ≥
p ] ≤ 3m2 (b) (Theorem 1.3(ii)). By Hölder’s inequality, E[|W
4
m2 (b)/3, while Markov’s inequality yields E[|W | 1|W |>4 ] ≤ E[W ]/64 ≤ 3m2 (b)2 /64 < m2 (b)/8
p
(since m2 (b) ≤ 1/3). Hence E[|W | 1|W |≤4 ] ≥ m2 (b)/3 − m2 (b)/8. Combining this with (1 −
2

ρ
ρ2 )−1/2 − 1 ≤ 2(1−ρ
2 ) and M2 (b) ≤ L(b) yields

ρ

A(u, γn [b]) − L(b) ≤ p
1 − ρ2

2cgeom e−2b
M2 (b)
ρ
−
2(1 − ρ2 )
Zb2

r

m2 (b) m2 (b)
−
3
8

!!
.

Check 7c certifies that the cusp drop coefficient
(≥ 0.10185) strictly exceeds the radial scal√
ing term (≤ 0.04020) across all ρ ≤ 1/ 80. This closes Case C and completes the proof of
Theorem 1.1(i).


16

LLUIS ERIKSSON

5.4. Self-Contained Subcritical Closure on [0, λ0 ]. To make Theorem 1.1(ii) completely
self-contained across all b ≥ 0, Check 11 of verify zero float.py extends the same threeregime architecture down to b ∈ [0, bsub ] (with bsub = 19627/100000 > λ0 ), using the smooth
alternating series
Z 1
∞
X
(−b)k
2j −bs2
Ij (b) =
s e
ds = 2
k!(2k + 2j + 1)
−1
k=0

near b = 0:
(1) Core regime (s ≤ 1/2, b ∈ [0, λ0 ]): Check 11a certifies |κ4 |/m32 > 1, |φb (t)| < Gb (t) on
(0, 7/2], and |φb (t)| < 26/100 on [7/2, ∞) across [0, bsub ]. Check 11b certifies the large-p
analytic bound (p ≥ 14), ∂p Ψb (p) < −0.00044 on [0, bsub ] × [2, 23/10] (proving Ψb (p) ≤
p/4
Ψb (2) = M2 (b)), Ψb (p) < M2 (b) ηs < M2 (b) on [0, bsub ] × [23/10, 4], and Ψb (p) < L(b) ≤
M2 (b) on [0, bsub ] × [4, 14].
1
(2) Dominant-coordinate regime (s ∈ [503/1000, 1), b ∈ [0, λ0 ]): At b = 0, A(u, γn [0]) ≤ 2√
<
s
√1 = M2 (0) for all s > 1/2. For b ∈ (0, 1/20] and all p ≥ 1, setting α̃ := 1 + m2 ≤ 1 and
4b
2
3b
2
√ −1 −1/2
e−1 c4
5/2
5/2
λ := pα̃ ≥ 5, integrating over [(2 λ) , λ
] ⊂ (0, 1] yields def HS ≥ 32(1+c4 ) · 3 b p−3/2 ,
2
R∞
pt
4b − 49p
e 16b ; using p1/2 ≤ p3/2 (since p ≥ 1), the tail-towhile Mills’ ratio gives 7/2 e− 4b dt ≤ 7p
49
deficit ratio is bounded by Chs,0 (p/b)3/2 e− 16 (p/b) , strictly decreasing in p/b ≥ 20 and certified
< 10−6 at p/b = 20 in Check 11c. On [1/20, bsub ], Check 11c certifies (4.6) for p ∈ [1, 14]

and p ≥ 14, and certifies Φb,503/1000 (∞) < M2 (b) on [0, bsub ].
(3) Subcritical tiny corner (b ∈ [0, λ0 ], s ∈ (1/2, 503/1000)): Check 11d runs the exact same
Cases A (C4 = 9/1000), B (using M2 (b) and ∂p Ψb < −0.00044), and C (cusp drop vs. radial
scaling), proving A(u, γn [b]) < M2 (b) throughout.
This completes the self-contained proof of Theorem
q 1.1 for all b ≥ 0. √
n
1
> 0,
)n−1 / erf(1/ 2)n and x := n−1
Finally, for Corollary 1.2, write f (n) := erf( 2(n−1)
p
√ 
so that log f (n) erf(1/ 2) = g(x)−g(0)
where g(x) := log erf( (1 + x)/2). Because erf(s) is
x
p
strictly log-concave and increasing on (0, ∞) while s(x) = (1 + x)/2 is strictly concave and
increasing, the chain rule gives g ′′ (x) < 0 for all x ≥ 0. Hence (g(x)−g(0))/x is strictly decreasing
in x, so f (n) is strictly increasingpin n ≥ 2 toward
for
√ its limit 2.0878871026 . . .. In particular,
√
every n ≥ 3, f (n) ≥ f (3) = erf( 3/4)2 / erf(1/ 2)3 = 1.90876 . . . > 1.85336 . . . = 2π L(1/2)
(certified across n = 3, . . . , 20 and asymptotically in Check 2).
6. Universal Minimality of Coordinate Hyperplanes: Proof of Theorem 1.4
Proof of Theorem 1.4. Fix b ≥ 0 and n ≥ 2. Let Tb : (−1, 1) → R be the unique strictly increasing smooth odd map pushing forward the truncated Gaussian law µb of X (b) Ronto the standard
2
y
Gaussian law γ1 , defined by Φstd (Tb (x)) = µb ((−∞, x]) where Φstd (y) = √12π −∞ e−t /2 dt.
Step 1: Strict slope comparison Tb′ (x) > Tb′ (0) for all x ∈ (−1, 1) \ {0}. For b > 0 and any
x ∈ (0, 1),
√
Z x
√
√
1
1
1
erf( b x)
1
−bs2
√ > erf( b x) = Φstd ( 2b x) − ,
Φstd (Tb (x)) − =
e
ds =
2
Zb 0
2
2
2 erf( b)
√
√
because
0 < erf( b) < 1. Hence Tb (x) > 2b x for every x ∈ (0, 1) (and for b = 0, T0 (x) > 0 =
√
2
2
2 · 0 x trivially). Differentiating the pushforward identity √12π e−Tb (x) /2 Tb′ (x) = Z1b e−bx yields
√

 √
2π
Tb (x)2
2π
′
2
(6.1)
Tb (x) =
exp
− bx >
= Tb′ (0)
(∀x ∈ (−1, 1) \ {0}).
Zb
2
Zb
Step 2: Coarea and P
Borell’s Gaussian isoperimetric inequality. Define the smooth map Fu :
Rn → R by Fu (g) := nj=1 uj Tb−1 (gj ). By pushforward, the law of Fu (G) for G ∼ γn equals
P
(b)
the law of nj=1 uj Xj , and the sublevel set H := {g ∈ Rn : Fu (g) ≤ 0} satisfies γn (H) = 1/2


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

17

b
by odd symmetry of Tb−1 . By (6.1), the inverse map Sb := Tb−1 satisfies 0 < Sb′ (gj ) ≤ √Z2π
everywhere, with strict inequality whenever gj ̸= 0. Hence

1/2
n
X
Zb
(∀g ∈ Rn ),
(6.2)
∥∇Fu (g)∥2 = 
u2j Sb′ (gj )2  ≤ √
2π
j=1

with strict inequality at every g ∈ {Fu = 0} having at least one nonzero coordinate gj with
2
uj ̸= 0. Letting ϕn (g) := (2π)−n/2 e−∥g∥2 /2 be the standard n-dimensional Gaussian density, the
coarea formula for the density of Fu (G) at 0 and Borell’s Gaussian isoperimetric inequality [4]
(among all Borel sets of Gaussian measure 1/2, half-spaces minimize Gaussian perimeter with
minimum γn+ (∂H) = √12π ) yield
√
√
Z
ϕn (g)
2π +
2π
1
1
n−1
A(u, γn [b]) =
dH
(g) ≥
γn (∂H) ≥
·√ =
.
Zb
Zb
Zb
2π
{Fu =0} ∥∇Fu (g)∥2
If u has at least two nonzero coordinates, then {Fu = 0} has positive Hn−1 -measure on the
open set where at least one active coordinate gj is nonzero, so (6.2) is strict on a set of positive
Hn−1 -measure and hence A(u, γn [b]) > 1/Zb . Equality holds if and only if u = ±ej .
□
7. Phase-Transition Geometry: Proof of Theorem 1.5
7.1. Universal First-Order Cusp Local Maximality of u2 .
Proof of Theorem 1.5(i). Let v = (v1 , −v1 , v3 , . . . , vn ) ∈ Tu2 S n−1 be any unit tangent vector at
Pn
(b)
u2 +δv
for
δ
>
0.
Conditioning
on
W
:=
u2 = √12 (1, 1, 0, . . . , 0), and set u(δ) = √
2
j=3 vj Xj and
1+δ

parameterizing the line ( √12 + δv1 )x1 + ( √12 − δv1 )x2 + δW = 0 by x1 = s gives
√
√
√
(1 + 2δv1 )s + 2δW
√
x2 (s) = −
= −s − 2δ(2v1 s + W ) + O(δ 2 ),
1 − 2δv1
√
√
√

2
with Jacobian factor √1 1+δ
=
2
1
+
2δv1 + O(δ 2 ). The box constraints |s| ≤ 1 and
−δv
2

1

|x2 (s)| ≤ 1 restrict s to [ℓ− (δ, W ), ℓ+ (δ, W )], where
√
ℓ+ (δ, W ) = 1 − 2δ (2v1 + W )+ + O(δ 2 ),
√
ℓ− (δ, W ) = −1 + 2δ (2v1 − W )+ + O(δ 2 ),
√
since√x2 (1) = −1 − 2δ(2v1 + W ) + O(δ 2 ) violates x2 ≥ −1 when 2v1 + W > 0 and x2 (−1) =
1+ √
2δ(2v1 − W ) + O(δ 2 ) violates x2 ≤ 1 when 2v1 − W > 0. Along the line, x2 (s)2 =
s2 + 2 2δs(2v1 s + W ) + O(δ 2 ), so


√
2
2
2
e−b(s +x2 (s) ) = e−2bs 1 − 2 2 bδ (2v1 s2 + W s) + O(δ 2 ) .
Integrating over [ℓ− (δ, W ), ℓ+ (δ, W )], the odd W s term vanishes over [−1, 1], while integration
by parts gives


Z 1
Z 1
√
√
2
2
−4 2 bδv1
s2 e−2bs ds = 2 δv1 2e−2b −
e−2bs ds .
−1

−1

√
R1
2
Adding the Jacobian variation + 2δv1 −1 e−2bs ds, the bulk integral cancels identically, leaving
√
√
only the boundary term +2 2δv1 e−2b
and the two endpoint contributions − 2δe−2b ((2v1 +
√
W )+ + (2v1 − W )+ ). Multiplying by Z 22 and taking expectation over W yields
b

i
d
2e−2b h
A(u(δ), γn [b]) =
E
2v
−
(2v
+
W
)
−
(2v
−
W
)
1
1
+
1
+ .
dδ δ=0+
Zb2
Applying the identity a − (a + w)+ − (a − w)P
+ = − max(|a|, |w|) (valid for all a, w ∈ R) with
a = 2v1 and w = W yields (1.16). Since 2v12 + nj=3 vj2 = 1, either v1 ̸= 0 or W is nondegenerate,
so v 7→ E[max(2|v1 |, |W |)] is continuous and strictly positive on the compact unit tangent sphere


18

LLUIS ERIKSSON

S n−2 ⊂ Tu2 S n−1 , attaining a strictly positive minimum m∗ (n, b) > 0. Moreover, since |v1 | ≤
√
√
P
(b)
1/ 2 and |W | = | nj=3 vj Xj | ≤ n − 2 almost surely, the line endpoints, Jacobian, and
Gaussian integrand admit uniform C 2 bounds in δ ∈ [0, δ0 (n)] independent of v, so the O(δ 2 )
−2b
error is uniform over v ∈ Tu2 S n−1 . Thus A(u(δ), γn [b]) ≤ A(u2 , γn [b])− 2eZ 2 m∗ (n, b) δ+Cn,b δ 2 <
b

A(u2 , γn [b]) for all small δ > 0, proving that u2 is an isolated strict local maximizer; since
m∗ (n, b) and Cn,b vary continuously with b ≥ 0, isolation holds uniformly on compact b-intervals,
precluding any continuous bifurcation from u2 .
□
7.2. Instantaneous 3D Stabilization at u3 .
Proof of Theorem 1.5(ii). For n = 3, the subgroup S3 of coordinate permutations fixes u3 =
√1 (1, 1, 1) and acts irreducibly on the two-dimensional tangent space Tu S 2 . Hence the tangen3
3
tial Hessian HessS 2 A(u3 , γ3 [b]) is necessarily a scalar multiple µ(3, b) I2 of the identity, deteru3 +δv
mined completely by the single direction v = √12 (1, −1, 0) with u(δ) = √
.
1+δ 2
For small δ > 0, we have u1 (δ) > u3 (δ) > u2 (δ) > 0 and u1 (δ) < u2 (δ) + u3 (δ), so the
central slice Hu(δ) = [−1, 1]3 ∩ u(δ)⊥ is a hexagon. Parameterizing Hu(δ) by (x2 , x3 ) with x1 =
√
−(u2 x2 +u3 x3 )/u1 and surface
Jacobian
1 + δ 2 /u1 , the domain splits cleanly at x2 = ±c where
√

2
√ into three strips: x2 ∈ [−1, −c] with x3 ∈ [(−u1 − u2 x2 )/u3 , 1],
c = (u1 − u3 )/u2 = 1/√δ/
3−δ/ 2

x2 ∈ [−c, c] with x3 ∈ [−1, 1], and x2 ∈ [c, 1] with x3 ∈ [−1, (u1 − u2 x2 )/u3 ]. Direct polynomial
integration over these three strips yields the exact Taylor expansions
√
√
1 2
3 3
27 3 4
2
H (Hu(δ) ) =
+0·δ −
δ + O(δ 5 ),
8
8
64
√
√
√
Z
5 3 3 3 2 105 3 4
1
2
2
2
2
(x + x2 + x3 ) dH (x) =
+
δ −
δ + O(δ 5 ).
8 Hu(δ) 1
16
16
128
2

Since Zb−3 = 18 (1 + b + O(b2 )) and e−b∥x∥2 = 1 − b∥x∥22 + O(b2 ) uniformly on [−1, 1]3 ,
!
!
√
√
√
5
3
3 3
3
3
+ O(δ 4 ) − b
+
δ 2 + O(δ 4 ) + O(b2 ).
A(u(δ), γ3 [b]) = (1 + b)
8
16
16
Since u3 is a critical point of A(·, γ3 [b]) on S 2 (by S3 -symmetry) and u(δ) = cos(arctan δ) u3 +
sin(arctan δ) v agrees with the unit-speed geodesic through u3 in direction v to order O(δ 3 ),
d2
taking µ(3, b) = dδ
A(u(δ), γ3 [b]) = HessS 2 A(u3 , γ3 [b])(v, v) yields µ(3, 0) = 0 and µ(3, b) =
2

δ=0
√
3 3
2
− 8 b + O(b ) as b → 0+ .

□

Remark 7.1. High-precision real-space numerical evaluation in hp check.py at seven sample
parameters b ∈ {0.01, 0.05, 0.1, 0.2, 0.5, 1.0, 2.0} yields strictly negative values throughout (e.g.,
µ(3, 0.01) = −0.006456, µ(3, 0.5) = −0.233283, µ(3, 1.0) = −0.316548), suggesting that u3
remains a strict local maximizer for all b > 0.
7.3. Fixed-Dimension Large-b Global Maximality of un (n ≥ 3).
√
Proof of Theorem 1.5(iii). Fix n ≥ 3 and set r = 2b. By sign symmetry, restrict without loss
n−1
of generality to the nonnegative orthant S+
:= {u ∈ S n−1 : uj ≥ 0 ∀j}. Maximizing A(u, γn [b])
is equivalent to minimizing the Gaussian complement probability


(u)
n
Pr (u) := 1 − γn−1 (rB∞
∩ u⊥ ) = P max |Gj | > r ,
1≤j≤n

(u)

(u)

(u)

where G(u) = (G1 , . . . , Gn ) ∼ N (0, In − uu⊤ ). Each marginal Gj has variance 1 − u2j , and


1 − u2i −ui uj
(u)
(u)
for i ̸= j the pair (Gi , Gj ) has covariance matrix Σij =
with det Σij =
−ui uj 1 − u2j
1 − u2i − u2j .


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

19

Step 1: Bivariate quadratic-form lower bound. We claim that for every i ̸= j with u2i + u2j < 1,
⊤
the quadratic form Qij (xi , xj ) := 12 (xi , xj )Σ−1
ij (xi , xj ) satisfies
min Qij (xi , xj ) ≥ r2 .

(7.1)

|xi |≥r
|xj |≥r

Since Qij is positive definite and radially increasing, on each quadrant {ϵi xi ≥ r, ϵj xj ≥ r}
(ϵi , ϵj ∈ {±1}) its minimum is attained either at the corner (ϵi r, ϵj r) or on one of the two open
boundary rays:
• At any corner (ϵi r, ϵj r),
Qij (ϵi r, ϵj r) =

r2 2 − (ui − ϵi ϵj uj )2
r2 2 − u2i − u2j + 2ϵi ϵj ui uj
=
≥ r2 ,
2
2
1 − u2i − u2j
1 − u2i − u2j

since (2 − (ui ± uj )2 ) − 2(1 − u2i − u2j ) = (ui ∓ uj )2 ≥ 0 (formalized in Lean 4; see Section 8).
ui uj
• On the open ray xi = ϵi r, |xj | > r, unconstrained minimization over xj yields x∗j = − 1−u
2 ϵi r
i

2

r
An interior minimizer |x∗j | > r occurs only if |ui uj | > 1 − u2i , i.e.,
with value 2(1−u
2) .
i

2

r
2
u2i + |ui uj | > 1; since |ui uj | ≤ 21 (u2i + u2j ) < 21 , this forces u2i > 12 and hence 2(1−u
2) > r .
i
The symmetric ray xj = ϵj r, |xi | > r is identical.
This proves (7.1) unconditionally.
√
Step 2: Exclusion outside a geodesically convex ball Bρ (un ). Let q(t) := 2Φ̄(r/ 1 − t) for
R∞
2
1
t ∈ [0, 1), where Φ̄(z) = √12π z e−s /2 ds. Set η := 8n(n−1)
and ρ := η/2 < π/2, so that the
n−1
closed geodesic ball Bρ (un ) := {u ∈ S
: dS n−1 (u, un ) ≤ ρ} is geodesically convex and satisfies
uj > 0 and |u2j − n1 | ≤ 2|uj − √1n | ≤ 2ρ = η for every u ∈ Bρ (un ). In particular, on Bρ (un ) we
1
1
1
1
7
31
2
2
have 1− n1 −η = n−1
n − 8n(n−1) ≥ 48 > 2 for all n ≥ 3 and det Σij = 1−ui −uj ≥ 3 − 24 = 24 > 0.
n−1
√ and hence
For any u ∈ S+
\ Bρ (un ), we have ∥u − un ∥2 ≥ π2 ρ, so maxj |uj − √1n | ≥ π2ρ
n
P
2ρ
=: η1 > 0. Since nj=1 (u2j − n1 ) = 0, the pigeonhole
maxj |u2j − n1 | = maxj (uj + √1n )|uj − √1n | ≥ πn
principle implies that whether the maximum is achieved below or above 1/n, we always have
η1
. Therefore
mink u2k ≤ n1 − n−1


1
η1
(u)
2
Pr (u) ≥ max P(|Gk | > r) = q min uk ≥ q
−
.
1≤k≤n
k
n n−1
n
1
is strictly smaller than 2(n−1)
while Pr (un ) ≤
Because the decay exponent 2(1−1/n+η
1 /(n−1))
n−1
n q(1/n), there exists r1 (n) such that Pr (u) > Pr (un ) for every u ∈ S+
\ Bρ (un ) and all
r ≥ r1 (n).
Step 3:PStrict geodesic convexityPof Pr on Bρ (un ). Write Pr (u) = S(u) − Rr (u), where
S(u) := nj=1 q(u2j ) and Rr (u) := nj=1 q(u2j ) − Pr (u). Let u0 ∈ Bρ (un ), v ∈ Tu0 S n−1 with
∥v∥2 = 1, and u(t) := cos t u0 + sin t v be the unit-speed geodesic. Direct differentiation of q
gives
2
r
− r
q ′ (t) = − √ (1 − t)−3/2 e 2(1−t) < 0,
2π

 2
r2
r
r
3
′′
−7/2 − 2(1−t)
q (t) = √ (1 − t)
e
− (1 − t) .
2
2
2π

Since (u2j )′ (0) = 2uj vj and (u2j )′′ (0) = 2(vj2 − u2j ), we have
n 
n
 X
X
d2
2 2 ′′ 2
2 ′ 2
S(u(t)) =
4uj vj q (uj ) + 2vj q (uj ) +
(−2u2j q ′ (u2j )).
dt2 t=0
j=1

j=1

The second sum is strictly positive because q ′ < 0. In the first sum, each j-th summand equals
2

− r 2 
2vj2 r
2(1−u )
2 −7/2
j
√ (1 − uj )
e
u2j r2 − (1 − u2j )(1 + 2u2j ) .
2π


20

LLUIS ERIKSSON

1
On Bρ (un ) we have u2j ≥ n1 − η ≥ 2n
, while (1 − u2j )(1 + 2u2j ) = 1 + u2j − 2u4j ≤ 89 (maximized at
1 2 2
2
2
uj = 1/4). Hence for all r ≥ 5n, 2 uj r ≥ 54 > 98 ≥ (1 − u2j )(1 + 2u2j ), so each bracket is at least
P 2
r2
1
31
1 2 2
2
j vj = 1 yields the uniform lower bound
2 uj r ≥ 4n , while 1 − uj ≥ 1 − n − η ≥ 48 . Summing
!
24 2
r2
d2
r3
r3
√
√ e− 31 r .
exp
−
(7.2)
S(u(t))
≥
≥
1
2
dt t=0
2(1 − n − η)
2n 2π
2n 2π
2

d
To bound dt
2 t=0 Rr (u(t)) explicitly without inclusion-exclusion, pick constant orthonormal
vectors e2 , . . . , en−1 ∈ {u0 , v}⊥ so that (u′ (t), e2 , . . . , en−1 ) is a parallel-transported orthonormal
frame of u(t)⊥ , where u′ (t) = − sin t u0 + cos t v. Parametrizing
u(t)⊥ via x(y, t) = y1 u′ (t) +
R
Pn−1
k=2 yk ek preserves ∥x∥2 = ∥y∥2 , so 1 − Pr (u(t)) = K(t) ϕn−1 (y) dy on

K(t) = {y ∈ Rn−1 : |⟨y, aj (t)⟩| ≤ r ∀j},
p
with aj (t) := (u′j (t), e2,j , . . . , en−1,j ), norm ∥aj (t)∥ = 1 − uj (t)2 , and a′j (t) = (−uj (t), 0, . . . , 0).
Applying Reynolds transport to K(t) and subtracting the boundary formula for each slab
{|⟨y, aj (t)⟩| ≤ r} (whose measure is 1 − q(uj (t)2 )) cancels the facet integrals over Fj,ϵ (t) =
P
P
d
Hj,ϵ (t) ∩ K(t), leaving dt
Rr (u(t)) = − nj=1 ϵ∈{±1} Ij,ϵ (t), where
Z
ϵuj (t)y1
p
Ij,ϵ (t) :=
ϕn−1 (y) dHn−2 (y).
2
1 − uj (t)
Hj,ϵ (t)\Fj,ϵ (t)
p
Fix (j, ϵ) and set νj (t) := aj (t)/∥aj (t)∥ (smooth with ∥aj (t)∥ ≥ 31/48 on Bρ (un )). Rotating a
fixed orthonormal basis of νj (0)⊥ ⊂ Rn−1 by the minimal rotation Oj (t) ∈ SO(n − 1) mapping
νj (0) 7→ νj (t) yields a smooth orthonormal frame (bj,1 (t), . . . , bj,n−2 (t)) of νj (t)⊥ with uniformly
bounded derivatives at t = 0. Every y ∈ Hj,ϵ (t) is uniquely and isometrically parametrized by
z ∈ Rn−2 via
n−2
X
r2
ϵr
zℓ bj,ℓ (t),
∥y(z, t)∥22 =
νj (t) +
+ ∥z∥22 .
y(z, t) =
∥aj (t)∥
1 − uj (t)2
ℓ=1

In these coordinates, Pj,ϵ (t) :=√{z ∈ Rn−2 : |⟨y(z,Rt), ak (t)⟩| ≤ r ∀k ̸=R j} is a compact convex
polytope (since K(t) ⊂ B2 (0, r n)), and Ij,ϵ (t) = Rn−2 ψj,ϵ (z, t) dz − Pj,ϵ (t) ψj,ϵ (z, t) dz, where


ϵuj (t) y1 (z, t)
r2
∥z∥22
−(n−1)/2
ψj,ϵ (z, t) := p
(2π)
exp −
−
.
2(1 − uj (t)2 )
2
1 − uj (t)2
Because ψj,ϵ decays Gaussianly as ∥z∥2 → ∞ and Pj,ϵ (t) is a compact convex polytope, differentiating at t = 0 via dominated convergence on Rn−2 and Reynolds transport on Pj,ϵ (t)
yields
Z
X X Z
′
∂t ψj,ϵ (z, 0) dz −
wjk,ϵ,ϵ′ (z) ψj,ϵ (z, 0) dHn−3 (z),
Ij,ϵ (0) =
Rn−2 \Pj,ϵ (0)

k̸=j ϵ′ ∈{±1} Fjk,ϵ,ϵ′ (0)

where Fjk,ϵ,ϵ′ (0) := Pj,ϵ (0) ∩ {z : gjk (z, 0) = ϵ′ r}, gjk (z, t) := ⟨y(z, t), ak (t)⟩, and wjk,ϵ,ϵ′ (z) :=
−ϵ′ ∂t gjk (z, 0)/∥∇z gjk (z, 0)∥2 . On Bρ (un ), every derivative of uj , ∥aj ∥−1 , νj , bj,ℓ , ak at t = 0 is
bounded by a constant depending only on n, while
s
r
q
det
Σ
7
1
jk
sjk := ∥∇z gjk (z, 0)∥2 = ∥ak (0)∥22 − ⟨ak (0), νj (0)⟩2 =
≥
> .
2
24
2
1 − uj
Direct differentiation of ψj,ϵ and gjk therefore gives uniform constants C1 (n), C2 (n) (independent
of u0 ∈ Bρ (un ) and v) such that for all z ∈ Rn−2 :
|∂t ψj,ϵ (z, 0)| ≤ C1 (n) (1 + r2 ) (r + ∥z∥2 ) ϕn−1 (y(z, 0)),
|wjk,ϵ,ϵ′ (z) ψj,ϵ (z, 0)| ≤ C2 (n) (r + ∥z∥2 )2 ϕn−1 (y(z, 0)).
We now bound both integrals for all r ≥ 2:


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

21

S
• Bulk term: Cover Rn−2 \ Pj,ϵ (0) = k̸=j {z : |gjk (z, 0)| > r}. On the k-th piece, write
z = (z1 , z⊥ ) ∈ R × Rn−3 with z1 along ∇z gjk (z, 0), so xk := gjk (z, 0) satisfies dxk = sjk dz1
(hence dz1 ≤ 2 dxk ) and 12 ∥y(z, 0)∥22 = Qjk (ϵr, xk ) + 21 ∥z⊥ ∥22 . Since Σjk ⪯ I2 implies Qjk ≥
1 2
2
2 (xj + xk ), combining with (7.1) gives


r2 + x2k
1
1
Qjk (ϵr, xk ) = 1 − 2 Qjk + 2 Qjk ≥ r2 − 1 +
.
r
r
2r2
Because det Σjk ≥ 7/24 implies ∥z∥2 ≤ ∥y∥2 ≤ C3 (n)(r + |xk | + ∥z⊥ ∥2 ), integrating (r + |xk | +
2
2
2
2
∥z⊥ ∥2 )e−xk /(2r )−∥z⊥ ∥2 /2 dxk dz⊥ yields On (r2 ), and multiplying by (1 + r2 )e−(r −1) gives at
2
most C4 (n) (1 + r4 ) e−r .
• Facet term: On Fjk,ϵ,ϵ′ (0) ⊂ {xj = ϵr, xk = ϵ′ r}, z ranges over an (n − 3)-plane parametrized
isometrically by z⊥ ∈ Rn−3 with 21 ∥y∥22 = Qjk (ϵr, ϵ′ r) + 21 ∥z⊥ ∥22 ≥ r2 + 21 ∥z⊥ ∥22 and (r +
2
∥z∥2 )2 ≤ C5 (n)(r2 + ∥z⊥ ∥22 ). Integrating over z⊥ ∈ Rn−3 yields at most C6 (n) (1 + r2 ) e−r .
Summing over all 2n pairs (j, ϵ) yields a uniform constant Cn′ < ∞ such that
d2
2
Rr (u(t)) ≤ Cn′ (1 + r4 ) e−r .
2
dt t=0

√
24
< 1, there exists a threshold r∗ (n) ≥ max{r1 (n), 5n, 2} such
Comparing with (7.2), since 31
d2
that dt
2 t=0 Pr (u(t)) > 0 for every u0 ∈ Bρ (un ), every unit tangent v, and all r ≥ r∗ (n). Because
Bρ (un ) is geodesically convex and ∇S n−1 Pr (un ) = 0 by coordinate-permutation symmetry, un
n−1
is the unique global minimizer of Pr on S+
(hence its 2n signed unit normals, representing
2n−1 distinct hyperplanes, are the unique global maximizers of A(·, γn [b]) on S n−1 ) for all b ≥
b∗ (n) := r∗ (n)2 /2.
□
7.4. Exact Standard-Cube (r = 1, b = 1/2) Dimension Threshold n = 6.
Proof of Theorem 1.5(iv). Fix b = 1/2, where M2 (1/2) = 0.721335044224356 . . . and L(1/2) =
0.739384333680278 . . ..
(1) Finite dimensions √n = 3, . . . , 12 (Check 8a). Using composite trapezoidal integration of
R∞
+
A(un , γn [1/2]) = πn 0 φ1/2 (t)n dt with exact local C 2 remainder |(φn1/2 )′′ | ≤ ( n(n−1)
4
n−2
n
3 )Uk

(N = 600 panels on [0, Tc ] with Tc = 24 for n ≤ 4 and Tc = 14 for n ≥ 5)
)n

(2/Z

1/2
plus Bonnet’s tail (n−1)T
n−1 , Check 8a certifies the strict enclosures in Table 1, proving
c

A(un , γn [1/2]) < M2 (1/2) for n ∈ {3, 4, 5} and A(un , γn [1/2]) > M2 (1/2) for n ∈ {6, . . . , 12}.
(2) All dimensions n ≥ 13 (Check 8b). We prove an explicit analytic lower bound for every
n ≥ 13. Set m2 := m2 (1/2) = 0.291124 . . . and clo := 56/10000. By Taylor’s theorem
1 6
2
4 4
and m6 (1/2) ≤ 1, φ1/2 (t) ≥ 1 − u where u := m22 t2 − m
24 t + 720 t . On [0, 3/4] (t ≤ 9/16),
2

3

2

3

m2

m3

1
u
< 12 , so log(1−u) ≥ −u− u2 − 3(1−u)
0 ≤ u ≤ m22 t2 < 10
≥ −u− u2 − u2 ≥ −u− 82 t4 − 162 t6 ,
whence


1
|κ4 |
9
1
m32
1
2
log φ1/2 (t) ≥ − m2 t −
+
+
t4 > − m2 t2 − clo t4
2
24
16 720
16
2

(certified in Check 8b). On [3/4, 3/2], Check 8b certifies log φ1/2 (t) + 21 m2 t2 + clo t4 >
0 on 450 point-monotonicity panels. Moreover, φ1/2 (t) > 0 on [3/2, 3] (Check 8b), so
R3
n
3/2 φ1/2 (t) dt ≥ 0. On [3, 7/2], Gaussian sub-dominance from Check 3 gives |φ1/2 (t)| <
9

G1/2 (t) ≤ e− 2 m2 < 0.271, while on [7/2, ∞) Check 3 gives |φ1/2 (t)| < 0.26; thus Check 8b
certifies |φ1/2 (t)| ≤ ρ1/2 := 28/100 on all of [3, ∞). Dropping the positive [3/2, 3] integral


22

LLUIS ERIKSSON
4

and using e−nclo t ≥ 1 − nclo t4 on [0, 3/2] yields for EVERY n ≥ 13:
√ Z 3/2
√ Z ∞
n
n
2
−n
m
t
4
2
e 2
|φ1/2 (t)|n dt
A(un , γn [1/2]) ≥
(1 − nclo t ) dt −
π 0
π 3

 √ − 9 nm2
√
3clo
ne 8
n n−2 4
ρ
−
−
≥ L(1/2) 1 −
2 .
π 32 nm2
π 1/2 3Z1/2
nm22
Every subtracted term is strictly decreasing in n for n ≥ 13, and Check 8b certifies that
at n = 13 this lower bound is ≥ 0.725248 > 0.721335 = M2 (1/2). Hence A(un , γn [1/2]) >
M2 (1/2) for all n ≥ 13 as well.
The finite-n crossing brackets for n = 3, . . . , 10 are certified via sign changes in Check 8c and
cross-checked in hp check.py (Table 1). Finally, for any ϵ > 0, limn→∞ A(un , γn [λ0 + ϵ]) =
L(λ0 + ϵ) > M2 (λ0 + ϵ) (Theorem 1.3(i)), so A(un , γn [λ0 + ϵ]) > M2 (λ0 + ϵ) for all large n,
whereas Theorem 1.1(ii) gives A(un , γn [λ0 ]) ≤ M2 (λ0 ). By continuity and the Intermediate
Value Theorem, there exists a root b ∈ [λ0 , λ0 + ϵ] of A(un , γn [b]) = M2 (b) for all large n, proving
limn→∞ bmin
□
c (n) = λ0 .
Table 1. Certified standard-cube (r = 1, b = 1/2) section values A(un , γn [1/2])
compared to M2 (1/2) = 0.7213350442 . . . (and L(1/2) = 0.7393843337
p. . .), together with certified finite-dimension crossing roots bc (n) and rc (n) = 2bc (n).
p
2bc (n)

n

A(un , γn [1/2]) (12-dig.)

Relation to M2 (1/2)

bc (n) (13-dig.)

rc (n) =

3
4
5

0.704054376342
0.714845105283
0.719432066710

< M2 (1/2)
< M2 (1/2)
< M2 (1/2)

0.9144801166684
0.6467491278148
0.5391221477272

1.3523905624252
1.1373206476758
1.0383854272160

6
7
8
9
10
≥ 13

0.722847275359
0.725227127547
0.727015551565
0.728402089297
0.729509432338
≥ 0.725248323

> M2 (1/2)
> M2 (1/2)
> M2 (1/2)
> M2 (1/2)
> M2 (1/2)
> M2 (1/2)

0.4700389463404
0.4250311619955
0.3926639501939
0.3683913046403
0.3494732071924
bmin
c (n) → λ0

0.9695761407341
0.9219882450395
0.8861872829079
0.8583604192183
0.8360301516003
rcmin (n) → r0

8. Reproducible Five-Layer Verification Architecture
Every numerical enclosure, continuum box decomposition, and algebraic identity in this paper
is verified by five independent, automated layers hosted under the MIT license at https://gi
thub.com/lluiseriksson/gaussian-cube-sections-aim134 (all passing in continuous
integration):
(1) Layer 1 (verify/verify zero float.py): A self-auditing zero-float verifier using FLINTArb (arb/acb at 30 decimal digits) and exact fractions.Fraction arithmetic. Its AST
self-audit guarantees AST AUDIT=(0,0,0) (zero float literals, zero float/complex casts, zero
floating-point math imports). It executes Checks 1 through 11 in ≈ 105 s (certifying λ0 , r0 ,
BGMN improvement, Gaussian sub-dominance on [0, 5], universal b ≥ 5 and p ≥ 14 analytic bounds, continuum boxes for Ψb (p) ≤ max{M2 , L}, continuum boxes for HubbardStratonovich, tiny-corner Cases A, B, and C on both [0, λ0 ] and [λ0 , 11/50], the r = 1
dimension threshold n = 6 for all n ≥ 2, and cusp slopes at u2 ).
(2) Layer 2 (verify/hp check.py): Independent 50-digit mpmath cross-check verifying λ0 , r0 ,
BGMN ratio, direct moment integration of κ4 (X (b) ), ODE vs. quadrature vs. complex-erf
representations of φb , A(un , γn [1/2]) for n = 3, . . . , 12, crossover curve bc (3), . . . , bc (10),
real-space finite-difference cusp slopes at u2 , and real-space 3D tangential Hessian µ(3, b)
(HP ALL PASS).


SHARP GAUSSIAN HYPERPLANE SECTIONS OF THE CUBE

23

(3) Layer 3 (tests/test gaussian cube.py): Seven pytest -W error unit tests including
adversarial negative controls (subcritical b < λ0 =⇒ M2 (b) > L(b), standard-cube n ≤
5 =⇒ A(un ) < M2 vs. n ≥ 6 =⇒ A(un ) > M2 , cusp local maximality of u2 inside
the supercritical regime, random directions testing 1/Zb < A(u) ≤ max{M2 , L}, and the
zero-float AST audit).
(4) Layer 4 (lean/GaussianCubeSections.lean): Constructive Lean 4.36.0 Init-only formalization (zero Mathlib, -DwarningAsError=true, zero sorry, admit, or native decide)
proving 21 exact integer (Int) and cleared-denominator rational algebraic kernel theorems:
the platykurticity identity and Wallis-series sign bounds, the large-b threshold contraction
(2.3), the Hubbard-Stratonovich contraction (4.7), the Bonferroni quadratic-form bound
n
(7.1) and exponent separation 2(n−1)
≤ 34 < 1, 2D completion of the square, the abstract Sign-Change Weighting core, the large-b sin-Gaussian exponent, and 7 exact rational witnesses. (Real-analytic and transcendental estimates are certified by Layers 1 and 2
rather than Lean.) Every theorem is audited by AuditAxioms.lean to use only axioms in
{propext, Quot.sound} (zero Classical.choice).
(5) Layer 5 (paper/main.tex, paper/main.pdf): This manuscript, compiled with zero warnings and zero overfull or underfull boxes.
Table 2 documents the complete partition of every compact and unbounded parameter domain
certified in Layer 1 (verify/verify zero float.py).
Table 2. Complete partition of parameter domains, certification mechanisms,
box counts, and verified margins in Layer 1 (verify/verify zero float.py,
AST AUDIT=(0,0,0)).
Check

Domain

Mechanism

Boxes / Margin

1
2
3
4
5a
5b-A/B
5b-C/D
6
7a-c
8a-c
11a-d

b ∈ [0, ∞)
r = 1, n ≥ 3
[λ0 , 5] × [0, ∞)
b ≥ 5 or p ≥ 14
[λ0 , 0.22] × [2, 2.3], [0.22, 0.3] × [2, 2.15]
[λ0 , 0.3] × [·, 4], [0.3, 2] × [2, 4]
[λ0 , 2] × [4, 14], [2, 5] × [2, 14]
[λ0 , 5] × [1, 14], s ≥ 1/2
[λ0 , 0.22] × (0.5, 0.503)
b = 1/2 (n ≥ 2); bc (3..10)
b ∈ [0, 0.19627], all p, s

Monotonicity + (2.3)
Direct n ≤ 20 + concavity
Sub-dom. + Bonnet tail
Analytic Parseval + platykurt.
∂p Ψb < 0 (exact endpoint)
Parseval + C 2 trapezoid
Deficit vs. 2nd-IBP tail
Interval Riemann (no C 2 )
Cases A, B, C
C 2 trap + analytic n ≥ 13
Self-contained subcritical

100 ivs; λ0 ± 3.7 × 10−28
1.85336 < 1.90876 ≤ f (n)
485 ivs; ρ1 = 0.26, ρ2 = 0.18
Ψ ≤ 0.488, HS ≤ 0.588
15 boxes; ≤ −4.41 × 10−4
1570 boxes; ≥ 3.45 × 10−8
163 boxes (total 1733)
167 boxes; 62 + 12 Φ∞ ivs
A: 0.689 < 0.709; C: 2.53×
n ≥ 13 ≥ 0.7252 > 0.7213
A: 0.689 < 0.707; C: 2.33×

9. Concluding Remarks
Theorem 1.1 determines the sharp dimension-free upper bound for central Gaussian hypern across all radii r ≥ 0 and all dimensions n ≥ 2, settling the dimension-free
plane sections of rB∞
upper bound question arising from Barthe, Guédon, Mendelson, and Naor [3], Zvavitch [9, 1],
and König and Koldobsky [8]. Theorem 1.5 further elucidates the phase-transition geometry:
because u2 retains a strictly negative cusp slope uniformly on compact b-intervals, no continuous bifurcation occurs from u2 ; along the main diagonal un , the crossing through r = 1 occurs
precisely between n = 5 and n = 6; and for every fixed n ≥ 3, un becomes the unique global
maximizer for all sufficiently large b ≥ b∗ (n). Determining exact finite-n global maximizers at
intermediate supercritical radii b ∈ (λ0 , b∗ (n)) (in particular, whether any intermediate support
direction uk , 3 ≤ k ≤ n − 1, ever beats both u2 and un ) remains an intriguing open problem.
References
[1] American Institute of Mathematics, Problem List: Fourier Analytic Methods in Convex Geometry, AIM
Workshop, Palo Alto, CA, 2008 (Problem 1.34, proposed by A. Zvavitch).
[2] K. Ball, Cube slicing in Rn , Proc. Amer. Math. Soc. 97 (1986), no. 3, 465-473.
[3] F. Barthe, O. Guédon, S. Mendelson, and A. Naor, A probabilistic approach to the geometry of the ℓn
p -ball,
Ann. Probab. 33 (2005), no. 2, 480-513.


24

LLUIS ERIKSSON

[4] C. Borell, The Brunn-Minkowski inequality in Gauss space, Invent. Math. 30 (1975), no. 2, 207-216.
[5] F. Fodor and B. González Merino, Central diagonal sections of Gaussian cubes, preprint, arXiv:2511.01504,
2025.
[6] H. Hadwiger, Gitterperiodische Punktmengen und Isoperimetrie, Monatsh. Math. 76 (1972), 410-418.
[7] D. Hensley, Slicing the cube in Rn and probability (bounds for the measure of a central cube slice in Rn by
probability methods), Proc. Amer. Math. Soc. 73 (1979), no. 1, 95-100.
[8] H. König and A. Koldobsky, On the maximal measure of sections of the n-cube, in Geometric Analysis,
Mathematical Relativity, and Nonlinear Partial Differential Equations, Contemp. Math. 599, Amer. Math.
Soc., Providence, RI, 2013, 123-155.
[9] A. Zvavitch, Gaussian measure of sections of dilates and shifts of convex bodies, Adv. in Appl. Math. 41
(2008), no. 2, 247-254.
AIRR Research, Limburgo Sovereign Compute Archive
Email address: contact@airr.science
