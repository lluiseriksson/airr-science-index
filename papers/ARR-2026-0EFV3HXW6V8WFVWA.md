# Surpassing the Zero-Dimensional Fourier Plateau for Autoconvolutions: C_{1a} >= 263/200 via Hybrid Moment-Conditioned Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0EFV3HXW6V8WFVWA/](https://airr.science/papers/ARR-2026-0EFV3HXW6V8WFVWA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0EFV3HXW6V8WFVWA/ARR-2026-0EFV3HXW6V8WFVWA-v1.pdf](https://airr.science/papers/ARR-2026-0EFV3HXW6V8WFVWA/ARR-2026-0EFV3HXW6V8WFVWA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0EFV3HXW6V8WFVWA` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Analysis, Number Theory, Combinatorics
- **Keywords:** autoconvolution inequalities, C_1a constant, generalized Sidon sets, B_2[g] sets, Fourier-moment duality, piecewise-linear torus kernels, interval arithmetic, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260efv3hxw6v8wfvwa.v1](https://n2t.net/ark:/77985/a1arr20260efv3hxw6v8wfvwa.v1)

## How to Cite

> Lluis Eriksson (2026). Surpassing the Zero-Dimensional Fourier Plateau for Autoconvolutions: C_{1a} >= 263/200 via Hybrid Moment-Conditioned Duality. AIRR.SCIENCE, ARR-2026-0EFV3HXW6V8WFVWA (v1). https://airr.science/papers/ARR-2026-0EFV3HXW6V8WFVWA/

```bibtex
@article{arr_2026_0efv3hxw6v8wfvwa,
  author  = {Lluis Eriksson},
  title   = {{Surpassing the Zero-Dimensional Fourier Plateau for Autoconvolutions: C_{1a} >= 263/200 via Hybrid Moment-Conditioned Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0EFV3HXW6V8WFVWA (v1)},
  url     = {https://airr.science/papers/ARR-2026-0EFV3HXW6V8WFVWA/},
}
```

## Abstract

We consider the extremal autoconvolution constant C_{1a}:= inf { ||f * f||_infty: f in L^1(R), f >= 0, supp(f) subset [-1/4, 1/4], int f = 1 }, equivalently 2 sup(g * g) >= C_{1a} for probability densities g supported on [-1/2, 1/2]. We prove the new rigorous lower bound C_{1a} >= 263/200 = 1.315, improving the previous world record C_{1a} >= 65379/50000 = 1.30758 (Suleman, October 2026) by +0.00742 and the bound C_{1a} >= 1.28 (Cloninger-Steinerberger, 2017) by +0.035, while decisively crossing the ~1.308 saturation barrier observed for zero-dimensional torus Fourier methods. By the Cilleruelo-Vinuesa reduction, this yields the new sharpest asymptotic upper bound for generalized Sidon (B_2[g]) sets: sigma <= sqrt(800/263) < 1.744083. Our proof introduces a four-mechanism Hybrid Fourier-Moment Duality over an explicit 864-leaf binary dyadic partition of the first six real Fourier moments (c_1, s_1, c_2, s_2, c_3, s_3) in [0, 1]^2 x [-1, 1]^4: (i) continuum-verified separating hyperplanes (INFEAS, 20 hyperplanes covering 195 leaves), (ii) periodically positive piecewise-linear torus spline kernels with a square-root-free AM-GM linearization (LEMMA2, 3 Suleman kernels covering 37 leaves), (iii) even-moment-conditioned Fourier multipliers (COND_G, 8 multipliers covering 143 leaves) exploiting the invariance of cosine moments under symmetrization f_e = (f+tilde{f})/2 in a division-free parametrization a_j = w_j z_j, and (iv) moment-coupled pointwise kernel duality (CERT, 159 kernels covering 489 leaves) verified on [-1/4, 1/4]^2 via a sharp barycentric right-triangle Taylor interpolation lemma using the exact algebraic factorization h^3 - u^2(3h - 2u) = (h - u)^2(h + 2u) >= 0. The complete rational certificate (cert_1315_rat.json) is independently audited across three stacks plus an adversarial pytest suite (11/11 passed): an AST-audited zero-float scaled-integer verifier (AST = (0,0,0,0), scale 10^18, 5,045,798 adaptive right-triangle checks, 329s), a 30-digit mpmath.iv interval verifier (1254.4s), and a standalone Init-only Lean 4.36.0 formalization (0 sorryAx, 0 Lean.ofReduceBool) machine-checking the algebraic/barycentric lemmas, full 864-leaf dyadic tree coverage, exact kernel integrals, and all 864 rational leaf inequalities via kernel rfl.

## Full Text

AIRR.SCIENCE · ARR-2026-0EFV3HXW6V8WFVWA v1 [math.CA] 13 Dec 2026

Surpassing the Zero-Dimensional Fourier Plateau for
Autoconvolutions:
C1a ≥ 263/200 via Hybrid Moment-Conditioned Duality
Lluis Eriksson
December 2026
Abstract
We consider the extremal autoconvolution constant
(
C1a := inf

)
i Z 1/4
∥f ∗ f ∥∞ : f ∈ L1 (R), f ≥ 0, supp(f ) ⊂ − 41 , 14 ,
f (x) dx = 1 ,
h

−1/4

equivalently 2 sup(g ∗ g) ≥ C1a for probability densities g supported on [−1/2, 1/2]. We prove
the new rigorous lower bound
263
C1a ≥
= 1.315,
200
improving the best refereed lower bound C1a ≥ 1.28 (Cloninger–Steinerberger, 2017) by +0.035
and the recent unrefereed bound C1a ≥ 65379/50000 = 1.30758 (Suleman, October 2026) by
+0.00742, while moving cleanly past the ≈ 1.308 empirical saturation plateau observed for
zero-dimensional torus Fourier methods. By the Cilleruelo–Vinuesa reduction for unordered
B2 [g] representations, this yields the sharpest asymptotic upper bound for generalized Sidon
sets:
r
800
< 1.744083.
σ≤
263
Our proof introduces a four-mechanism Hybrid Fourier-Moment Duality over an explicit 864leaf binary dyadic partition of the first six real Fourier moments (c1 , s1 , c2 , s2 , c3 , s3 ) ∈ [0, 1]2 ×
[−1, 1]4 : (i) continuum-verified separating hyperplanes (‘INFEAS‘), (ii) periodically positive
piecewise-linear torus kernels with a square-root-free AM–GM linearization (‘LEMMA2‘), (iii)
even-moment-conditioned Fourier multipliers (‘COND_G‘) exploiting the invariance of cosine
moments under symmetrization fe = 12 (f + f˜), and (iv) moment-coupled pointwise kernel
duality (‘CERT‘) verified via a sharp barycentric right-triangle Taylor interpolation lemma.
The complete rational certificate is independently audited by a zero-float scaled-integer verifier
(AST = (0, 0, 0, 0)), a 30-digit mpmath.iv interval verifier, and an adversarial pytest suite. In
addition, a standalone Init-only Lean 4.36.0 library (zero sorryAx, zero Lean.ofReduceBool)
formally verifies the algebraic and barycentric lemmas, the 864-leaf dyadic tree coverage, exact
kernel normalizations, and all 864 rational leaf inequalities, taking conservative 10−9 -rounded
trigonometric enclosures verified by the two interval checkers as explicit inputs.

MSC 2020: Primary 42A85, 11B13; Secondary 11P70, 42A05, 68V15.
Keywords: Autoconvolution inequalities, B2 [g] sets, generalized Sidon sets, Fourier duality,
interval arithmetic, Lean 4 formal verification.

1

Introduction and Main Results

Let F denote the class of nonnegative measurable functions f ∈ L1 (R) supported in [−1/4, 1/4]
R 1/4
with −1/4 f (x) dx = 1. The autoconvolution of f is
(f ∗ f )(x) :=

Z

f (t)f (x − t) dt,

R

1

h

i

supp(f ∗ f ) ⊂ − 21 , 12 ,


and its supremum problem asks for the universal sharp constant
C1a := inf ∥f ∗ f ∥∞ .

(1)

f ∈F

Under the rescaling g(x) := 12 f (x/2) (so supp(g) ⊂ [−1/2, 1/2] and g = 1), we have (g ∗ g)(x) =
1
2
2 (f ∗ f )(x/2), hence C1a = inf g 2∥g ∗ g∥∞ . Notice that no extra L regularity hypothesis on
f is needed in our Fourier arguments: if f ∈ F satisfies M := ∥f ∗ f ∥∞ < ∞, then f ∗ f ∈
P
L∞ ([−1/2, 1/2]) ⊂ L2 ([−1/2, 1/2]) directly gives the Parseval identity n∈Z |fˆ(n)|4 = ∥f ∗ f ∥22 ≤
∥f ∗ f ∥∞ ∥f ∗ f ∥1 = M . Furthermore, every test kernel K used below is continuous and piecewise
c
linear on compact support, so |K(ξ)|
= O((1 + |ξ|)−2 ) is absolutely summable on both Z and
−1
u Z; hence the 1-periodic and u-periodic Fourier series of K converge absolutely and uniformly,
justifying term-by-term integration against the L1 functions f ∗ f˜ and fe ∗ fe unconditionally.
The constant C1a occupies a central role in additive combinatorics because it governs the
asymptotic density of generalized Sidon sets. Following the counting convention of [2, 1], for
integers g ≥ 1 and N ≥ 1, a subset A ⊂ {1, . . . , N } is a B2 [g] set (or g-Sidon set) if every integer
n has at most g unordered representations n = a + b with a, b ∈ A and a ≤ b (equivalently, at
2
most
√ 2g ordered pairs (a, b) ∈ A with a + b = n up to the diagonal a = b, whose contribution is
o( gN )). Writing βg (N ) for the maximum cardinality of a B2 [g] subset of {1, . . . , N }, Cilleruelo,
Ruzsa, and Vinuesa [2, 1] proved that the double limit
R

βg (N )
σ := lim lim √
g→∞ N →∞
gN
exists and satisfies the fundamental inequality
σ2 ≤

4
.
C1a

(2)

(Note that under the alternative convention
at most g ordered representations a + b = n,
√ counting
p
the corresponding constant is σord = σ/ 2 ≤ 2/C1a .) Our main theorem improves both the
lower bound on C1a and the corresponding upper bound on σ.
Theorem 1.1 (Main Result). For every nonnegative f ∈ L1 (R) supported in [−1/4, 1/4] with
R 1/4
−1/4 f (x) dx = 1,
263
∥f ∗ f ∥∞ ≥
= 1.315.
200
Consequently, C1a ≥ 263/200 = 1.315.
Corollary 1.2 (Generalized Sidon / B2 [g] Sets). The asymptotic B2 [g] constant σ satisfies
r

σ≤

800
1744083
<
= 1.744083.
263
1000000

Proof. Combining Theorem 1.1 with (2) gives σ 2 ≤ 4/(263/200) = 800/263. Since
800 · 1012 = 800 000 000 000 000 < 800 000 109 363 807 = 263 · 1 744 0832 ,
taking positivepsquare roots yields σ < 1.744083 (whereas 263 · 1 744 0822 = 799 999 191 976 412 <
800 · 1012 , so 800/263 = 1.74408288 . . . ).
Table 1 places Theorem 1.1 and Corollary 1.2 in the chronological progression of bounds on
C1a and σ.

2


Table 1: Chronological progression of rigorous bounds for C1a and the B2 [g] constant σ ≤
Reference

Lower bound on C1a

Upper on σ Method

Green (2001) [4] / Yu (2007) [10]
Martin–O’Bryant (2009) [5]
Matolcsi–Vinuesa (2010) [6]
Cloninger–Steinerberger (2017) [3]
Suleman (Oct 2026, unrefereed note) [9]
Present work (Theorem 1.1)

1.2580
1.262
1.2748
1.28
65379/50000 = 1.30758
263/200 = 1.315

1.7832
1.7804
1.7714
1.7678
1.74903
1.744083

p

4/C1a .

Fourier convolution test
Continuous Fourier test
Bessel u-torus kernel (0D)
Discretized branch-and-bound
Spline u-torus kernel (0D)
Hybrid 6D moment duality

Best known upper bounds on C1a : 1.5098 (Matolcsi–Vinuesa [6]), 1.5029 (AlphaEvolve [7]).

2

Analytic Ceilings and the Zero-Dimensional Empirical Plateau

Before presenting our moment-coupled proof, we distinguish two proved analytic ceilings for
elementary unconditioned relaxations from the empirical plateau near 1.308 observed for zerodimensional torus Fourier methods.
Proposition 2.1 (Analytic Ceilings of Unconditioned Relaxations).
(a) Single-kernel pointwise
R
barrier. Let H ∈ L1 ([−1/2, 1/2]) satisfy H ≥ 0 and H = 1. If H(x + y) ≥ c a.e. on
[−1/4, 1/4]2 , then c ≤ 1.
(b) (L2 -norm relaxation barrier.) Any lower bound on C1a deduced solely from ∥f ∗f ∥∞ ≥ ∥f ∗f ∥22
cannot exceed I2 := inf f ∈F ∥f ∗ f ∥22 ≤ 1.1506.
Proof. For (a), integrating c ≤ H(x+y) against fa (x)fa (y) for narrow nonnegative approximations
fa → δa (a ∈ (−1/4, 1/4)) gives c ≤ H(2a) for almost every a ∈ (−1/4, 1/4); integrating over
R 1/2
a ∈ (−1/4, 1/4) yields 12 c ≤ 12 −1/2 H(z) dz = 12 , so c ≤ 1. For (b), taking f = 21[−1/4,1/4]
already gives ∥f ∗ f ∥22 = 4/3, while the known step-function minimizers of the L2 autoconvolution
functional [6] satisfy ∥f ∗ f ∥22 ≤ 1.1506.
Classical Fourier methods on the dilated torus uT (u = 1/2 + δ) bypass both barriers by pairing
f ∗ f with its autocorrelation f ∗ f˜ through a single even kernel K supported in [−δ, δ] whose
u-periodic Fourier coefficients are nonnegative [10, 6, 9]. Writing M := ∥f ∗ f ∥∞ , one derives the
scalar inequality
Λ(K) ≤ 2

Z

(fe ∗ fe )(x)K(x) dx =

Z

R


(f ∗ f )(x) + (f ∗ f˜)(x) K(x) dx

R

≤M +1+

√

M −1

q

(3)

∥K∥22 − 1,

where Λ(K) := inf f ∈F 2 (fe ∗ fe )K. Optimizing K as a smooth Bessel autocorrelation gives
c
1.2748 [6], and optimizing K directly as a nonnegative piecewise-linear kernel with K(j/u)
≥0
raises this to 1.30758 [9].
However, our exploratory experiments across natural zero-dimensional generalizations of (3)
(including asymmetric kernel pairs K1 ̸= K2 , signed kernels K, and positive-part Parseval
P
2 ) all plateau empirically in the narrow band 1.304–1.308, consistent
c
relaxations n≥1 max(0, K(n))
with the heuristic saturation observed in [9]. While we do not prove a formal impossibility
theorem ruling out all single-kernel 0D bounds above 1.308, the geometric mechanism behind this
plateau is transparent: in (3), Cauchy–Schwarz in frequency space assumes that the excess mass
P
c
M − 1 ≥ 2 n≥1 |fˆ(n)|4 Raligns perfectly with the decaying spectrum K(n),
while simultaneously
the u-torus minimizer of (fe ∗ fe )K concentrates near a completely different low-frequency profile
(c1 , c2 , c3 ). Decoupling those two regimes by conditioning on the low-order Fourier moments of f
is what carries the lower bound cleanly past 1.315.
R

3


3

Hybrid Fourier-Moment Duality Framework

For f ∈ F with ∥f ∗ f ∥∞ < ∞, define the real trigonometric basis on [−1/4, 1/4]:
ϕ0 (x) := 1,

ϕ2k−1 (x) := cos(2πkx),

ϕ2k (x) := sin(2πkx)

(k = 1, 2, 3),

with frequency multipliers (f0 , f1 , . . . , f6 ) := (0, 1, 1, 2, 2, 3, 3), and define the d-dimensional moment
vector (d ∈ {2, 4, 6})

md (f ) := c1 , s1 , . . . , cd/2 , sd/2 ∈ Rd ,
where
ck :=

Z 1/4
−1/4

f (x) cos(2πkx) dx,

sk :=

Z 1/4
−1/4

f (x) sin(2πkx) dx.

e (x) := (1, ϕ1 (x), . . . , ϕ (x))⊤ ∈ Rd+1 .
We write Φd (x) := (ϕ1 (x), . . . , ϕd (x))⊤ ∈ Rd and Φ
d
d

Lemma 3.1 (Support and Symmetry Reduction). To prove C1a ≥ C∗ , it suffices to prove
∥f ∗ f ∥∞ ≥ C∗ for all f ∈ F with ∥f ∗ f ∥∞ < ∞ whose moment vector satisfies
m6 (f ) ∈ Q6 := [0, 1]2 × [−1, 1]4 .
Proof. For x ∈ [−1/4, 1/4], cos(2πx) ∈ [0, 1], so c1 ∈ [0, 1], while | cos(2πkx)|, | sin(2πkx)| ≤ 1 gives
ck , sk ∈ [−1, 1]. Replacing f by its reflection f˜(x) := f (−x) ∈ F satisfies (f˜ ∗ f˜)(x) = (f ∗ f )(−x),
leaving ∥f ∗ f ∥∞ and all ck unchanged while negating s1 . Choosing between f and f˜ enforces
s1 ≥ 0, hence m6 (f ) ∈ Q6 .
We partition Q6 via an explicit binary dyadic-and-lift tree whose leaves are boxes B =
d
6−d ⊂ Q ). To refute the
6
j=1 [ℓj , rj ] ⊂ R (d ∈ {2, 4, 6}, representing the cylinder B × [−1, 1]
contradiction hypothesis M := ∥f ∗ f ∥∞ < C∗ on a box B, we deploy four complementary,
continuum-rigorous mechanisms.
Qd

3.1

Mechanism 1: Separating Hyperplanes (INFEAS)

Lemma 3.2 (Moment-Cone Infeasibility). Let a ∈ Qd and b ∈ Q. Subdivide [−1/4, 1/4] uniformly
into Nsep = 512 intervals of length hsep = 1/1024 with grid points xm = −1/4 + mhsep . If
d
h2sep X
max a · Φd (xm ) +
|aj | (2πfj )2 ≤ b
0≤m≤Nsep
8 j=1

and

d
X

min(aj ℓj , aj rj ) > b,

(4)

(5)

j=1

then no f ∈ F satisfies md (f ) ∈ B.
Proof. Let g(x) := a · Φd (x). Since |ϕ′′j (x)| = (2πfj )2 |ϕj (x)| ≤ (2πfj )2 , we have ∥g ′′ ∥∞ ≤
2
j=1 |aj |(2πfj ) . On each subinterval [xm , xm+1 ] of length hsep , linear interpolation Lm (g) satisfies

Pd

h2

′′
max[xm ,xm+1 ] |g − Lm (g)| ≤ sep
8 ∥g ∥∞ and Lm (g) ≤ max(g(xm ), g(xm+1 )). RThus (4) implies
g(x) ≤ b for all x ∈ [−1/4, 1/4]. Integrating against f ∈ F yields a · md (f ) = f (x)g(x) dx ≤ b,
contradicting (5) whenever md (f ) ∈ B.

4


3.2

Mechanism 2: Periodically Positive Spline Kernels and Square-Root-Free
AM–GM (LEMMA2)

Fix integers P, Q, mR ≥ 1 with Q even and δ := P/Q ≤ 1/4. Set u := 12 + δ = U/Q where
U := Q/2 + P , R := P mR , Mper := U mR , and knot spacing h := δ/R = 1/(QmR ), so that
crucially
h
1
.
(6)
=
u
Mper
Given nonnegative rational knot values y0 , . . . , yR−1 ∈ Q≥0 (with yR := 0) satisfying the exact
trapezoidal normalization


h y0 + 2

R−1
X


ym = 1,

(7)

m=1

define the continuous, even, piecewise-linear kernel K : R → R≥0 supported in [−δ, δ] by
K(x) := y0 Λh (x) +

R−1
X

ym Λh (x − mh) + Λh (x + mh) ,


Λh (x) := max 0, 1 −

m=1

|x| 
.
h

Proposition 3.3 (Exact Spectrum, Rational L2 Norm, and Finite Periodicity Reduction). For
K constructed as above:
(a)

Rδ

2
−δ K(x) dx = 1, and its L norm squared is the exact rational number

∥K∥22 =

X

2h R−1
2
2
ym
+ ym ym+1 + ym+1
∈ Q.
3 m=0

(b) Its Fourier transform is
c
K(ξ)
:=

Z

K(x)e

−2πiξx


dx = h sinc (hξ) y0 + 2
2

R

R−1
X


ym cos(2πmhξ) ,

m=1

where sinc(t) := sin(πt)/(πt) (sinc(0) = 1).
(c) Define the finite cosine polynomial PK (r) := y0 + 2 R−1
m=1 ym cos 2πmr/Mper . If PK (r) ≥ 0
c
for all r ∈ {0, 1, . . . , ⌊Mper /2⌋}, then K(j/u)
≥ 0 for all infinitely many integers j ∈ Z.


P

Proof. Part (a) follows immediately from R Λh = h and 0h (a(1−t/h)+b(t/h))2 dt = h3 (a2 +ab+b2 )
on each subinterval [mh, (m + 1)h] together with symmetry K(−x) = K(x). Part (b) follows from
c (ξ) = h sinc2 (hξ) and linearity. For (c), setting ξ = j/u and using (6) yields mhξ = mj/M .
Λ
per
h
Let q := j mod Mper ∈ {0, . . . , Mper − 1} and r := min(q, Mper − q) ∈ {0, . . . , ⌊Mper /2⌋}. Because
cos(2πm(Mper − q)/Mper ) = cos(2πmq/Mper ), we obtain
R

R

c
K(j/u)
= h sinc2 (j/Mper ) PK (r) ≥ 0

∀j ∈ Z.

Now let f ∈ F with M := ∥f ∗ f ∥∞ < ∞, set fe (x) := 12 (f (x) + f (−x)), and write un :=
c
|fˆ(n)|2 = c2n + s2n and kn := K(n)
for n ≥ 1.
Proposition 3.4 (Square-Root-Free AM–GM Moment-Stratified Lemma 2). Let K satisfy
Proposition 3.3(c), let r ∈ {1, 2, 3}, and suppose f ∈ F has M := ∥f ∗ f ∥∞ < C∗ with A :=
+
C∗ − 1 > 0 and ui ∈ [u−
i , ui ] for 1 ≤ i ≤ r.
(a) (Direct Parseval cutoff.) If 1 + 2

− 2
i=1 (ui ) ≥ C∗ , then no such f exists.

Pr

5


(b) (AM–GM bound.) For every rational parameter τ > 0, letting Sr2 := ∥K∥22 − 1 − 2
+
and u∗i := clip(ki τ, u−
i , ui ), we have
r
A
τ S2 X
(u∗ )2
2 (fe ∗ fe )(x)K(x) dx < C∗ + 1 +
+ r +
2ki u∗i − i
2τ
2
τ
R
i=1

Z

2
i=1 ki ≥ 0

Pr

!

(8)

.

Proof. Since supp(f ∗ f ) ⊂ [−1/2, 1/2], Parseval on period 1 gives
1+2

∞
X

u2n =

n=1

X

|fˆ(n)|4 = ∥f ∗ f ∥22 ≤ ∥f ∗ f ∥∞ ∥f ∗ f ∥1 = M < C∗ ,

n∈Z

which immediately
proves (a)R and implies R := M − 1 − 2
R
since K is even, (f˜ ∗ f˜)K = (f ∗ f )K, hence
2

Z

(fe ∗ fe )K =

R

Z

(f ∗ f )K +

Z

R

P∞
2
2
i=1 ui ≥ 2
n=r+1 un ≥ 0.

Pr

Next,

(f ∗ f˜)K.

R

R
R
The first term satisfies (f ∗ f )K ≤ M K = M . For the second term, since supp(f ∗ f˜) ⊂
[−1/2, 1/2] and supp(K) ⊂ [−δ, δ] ⊂ [−1/2, 1/2], Parseval on period 1 and Cauchy–Schwarz over
n ≥ r + 1 yield
Z

(f ∗ f˜)K = 1 + 2

R

r
X

∞
X

ki ui + 2

kn un ≤ 1 + 2

n=r+1

i=1

r
X

ki ui +

q

R Sr2 ,

i=1
2

R
2
2
using 2 ∞
1 − 2 ri=1 ki2 = Sr2 . By AM–GM, R Sr2 ≤ 2τ
+ τ S2 r for every τ > 0.
n=r+1 kn = ∥K∥2 − P
Substituting R = M − 1 − 2 ri=1 u2i and M < C∗ (hence M − 1 < A) produces

P

p

P

r
A
τ S2 X
u2
2 (fe ∗ fe )K < C∗ + 1 +
+ r +
2ki ui − i
2τ
2
τ
R
i=1

Z

!

.

Finally, for each i, pi (u) := 2ki u − u2 /τ is strictly concave with unique global maximum at ki τ ;
− +
+
∗
hence on [u−
i , ui ] its maximum is attained at ui = clip(ki τ, ui , ui ), proving (8).
Notice that (8) is completely free of square roots and depends monotonically on upper bounds
for ki (since ui ≥ 0) and lower bounds for ki2 inside Sr2 , making it ideally suited to exact rational
arithmetic and Lean 4 verification.

3.3

Mechanism 3: Even-Moment-Conditioned Fourier Multipliers (COND_G)

To lower-bound the left-hand side of (8), observe that because supp(fe ∗ fe ) ⊂ [−1/2, 1/2] and
P
supp(K) ⊂ [−δ, δ] with u = 1/2 + δ, the u-periodization Kper (x) := m∈Z K(x − mu) coincides
identically with K(x) on [−1/2, 1/2] (as u − δ = 1/2 and K(±δ) = 0). Expanding Kper in its
R 1/4
u-periodic Fourier series and using fbe (j/u) = −1/4 f (x) cos(2πjx/u) dx ∈ R gives
∞
2 4X
2 (fe ∗ fe )(x)K(x) dx = +
wj
u u j=1
R

Z

Z 1/4
−1/4

 2πjx 

f (x) cos

u

!2

dx

,

c
wj := K(j/u)
≥ 0. (9)

Theorem 3.5 (Even-Moment-Conditioned Multiplier Bound). Let K satisfy Proposition 3.3(c),
let N ≥ 1 (we take N = 200), and let z1 , . . . , zN ∈ Q be arbitrary rational weights with D(z) :=
PN
2
j=1 wj zj > 0. Define the trigonometric polynomial
G(x) :=

N
X

 2πjx 

wj zj cos

j=1

6

u

.


Suppose there exist β0 , β1 , . . . , βr ∈ Q (r = d/2 ∈ {1, 2, 3}) such that
G(x) ≥ β0 +

r
X

βk cos(2πkx)

h

i

(10)

∀x ∈ 0, 14 .

k=1

Then for every f ∈ F with ∥f ∗ f ∥∞ < ∞ and md (f ) ∈ B, defining
r
X

Lmin (B) := β0 +

min(βk ℓ2k−1 , βk r2k−1 ),

k=1

whenever Lmin (B) > 0 we have
2

Z

(fe ∗ fe )(x)K(x) dx ≥

R

2
4 Lmin (B)2
+
.
u u D(z)

(11)

Proof. Since wj ≥ 0 for all j ≥ 1, discarding modes j > N in (9) and applying Cauchy–Schwarz
√
√
to the N -term sum with weights wj zj and wj fbe (j/u) yields
∞
X

wj fbe (j/u)2 ≥

N
X
j=1

j=1

b

R 1/4

2

j=1 wj zj fe (j/u)
PN
2
j=1 wj zj

PN

wj fbe (j/u)2 ≥

=

−1/4 f (x)G(x) dx

2

D(z)

,

without ever dividing by wj (valid even if wj = 0). Because both
G(x) and cos(2πkx) are even, (10)
R
holds on all of [−1/4, 1/4]. Integrating against f ≥ 0 with f = 1 gives
Z 1/4
−1/4

f (x)G(x) dx ≥ β0 +

r
X

βk ck ≥ Lmin (B) > 0,

k=1

and squaring yields (11).
Note that the special case β1 = · · · = βr = 0 recovers the unconditioned Suleman lower
β02
bound Λ(K) = u2 + u4 D(z)
used in Mechanism 2 (‘LEMMA2‘). Allowing nonzero β1 , . . . , βr
couples the u-torus multiplier directly to the cosine coordinates (c1 , c2 , c3 ) of the dyadic box B,
boosting ΛB substantially in boxes where c2 or c3 is bounded away from the global minimizer. In
verification, (10) is certified on [0, 1/4] over NG = 2000 intervals (hG = 1/8000) with the exact 1D
Taylor remainder


N
h2G X
2πj
|wj zj |
8 j=1
u


3.4

2

+

r
X

|βk |(2πk)2  .

k=1

Mechanism 4: Moment-Coupled Pointwise Kernel Duality (CERT)

To close boxes where Fourier modes are strongly aligned (e.g. large |fˆ(1)|), we dualize directly
e (x). Let H : [−1/2, 1/2] → R≥0 be
in physical space while coupling to quadratic forms in Φ
d
continuous and piecewise-linear on 2Mcert + 1 = 65 equidistant knots zk = −1/2 + k/(2Mcert )
64
(Mcert = 32) with rational knot values Hk ≥ 0 satisfying exact normalization 2M1cert H0 +H
+
2

P63
(d+1)×(d+1)
be symmetric, defining Q(x, y) :=
k=1 Hk = 1, and let C = (Cab )0≤a,b≤d ∈ Q
⊤
e
e
Φd (x) C Φd (y).
If H(x + y) ≥ Q(x, y) for all (x, y) ∈ [−1/4, 1/4]2 , then integrating against f (x)f (y) ≥ 0
immediately gives
∥f ∗ f ∥∞ = ∥f ∗ f ∥∞

Z 1/2

H(z) dz ≥

−1/2

Z 1/2
−1/2

=

(f ∗ f )(z)H(z) dz

ZZ
[−1/4,1/4]2

7

fd (f )⊤ C m
fd (f ),
H(x + y)f (x)f (y) dx dy ≥ m

(12)


fd (f ) := (1, md (f ))⊤ . To certify H(x + y) ≥ Q(x, y) on the entire continuum [−1/4, 1/4]2
where m
with minimal margin loss, we triangulate each square cell along the diagonal x + y = const so that
H(x + y) is exact affine on every triangle, and apply the following sharp barycentric interpolation
bound.

Theorem 3.6 (Sharp Right-Triangle Barycentric Taylor Lemma). Let T1 = {(s, t) : s ≥ 0, t ≥
0, s + t ≤ h} be a right isosceles triangle of leg length h > 0, and let Q ∈ C 2 (T1 ) satisfy
|Qxx | ≤ Mxx , |Qxy | ≤ Mxy , |Qyy | ≤ Myy on T1 . Let LT1 (Q) denote the unique affine function
agreeing with Q at the three vertices v0 = (0, 0), v1 = (h, 0), v2 = (0, h). Then for every (s, t) ∈ T1 ,
Q(s, t) − LT1 (Q)(s, t) ≤


h2
Mxx + 2Mxy + Myy .
8

(13)

By the symmetry (s, t) 7→ (h − s, h − t), the same bound holds on the complementary triangle
T2 = {(s, t) : s ≤ h, t ≤ h, s + t ≥ h}.
Proof. Set g := Q − LT1 (Q), so g(v0 ) = g(v1 ) = g(v2 ) = 0 and ∇2 g = ∇2 Q. Fix p = (s, t) ∈ T1
with barycentric coordinates λ1 = s/h, λ2 = t/h, λ0 = 1 − λ1 − λ2 ≥ 0. Applying Taylor’s formula
with integral remainder from p to each vertex vi ,
0 = g(vi ) = g(p) + ∇g(p) · (vi − p) +

Z 1
0

(1 − θ)(vi − p)⊤ ∇2 g p + θ(vi − p) (vi − p) dθ.


Multiplying by λi ≥ 0 and summing over i = 0, 1, 2 eliminates the gradient term sinceR 2i=0 λi (vi −
P
p) = 0 and 2i=0 λi = 1. Bounding each Hessian entry by Mxx , Mxy , Myy and using 01 (1 − θ) dθ =
1/2 yields
|g(p)| ≤ cxx (s, t) Mxx + cxy (s, t) (2Mxy ) + cyy (s, t) Myy ,
P

with explicit weights:
2

cxx (s, t) = 21 λ0 s2 + λ1 (h − s)2 + λ2 s2 = 21 s(h − s) ≤ h8 ,


2

cyy (s, t) = 21 λ0 t2 + λ1 t2 + λ2 (h − t)2 = 12 t(h − t) ≤ h8 ,


cxy (s, t) = 21 λ0 st + λ1 (h − s)t + λ2 s(h − t)


st 3h − 2(s + t)
=
.
2h


For the mixed weight, set u := s + t ∈ [0, h]. Since 4st ≤ u2 and 3h − 2u ≥ h > 0, we have
cxy (s, t) ≤

u2 (3h − 2u)
h3 − (h − u)2 (h + 2u)
h2
=
≤
,
8h
8h
8

completing the proof.
Corollary 3.7 (Adaptive Exact Verification of H(x + y) ≥ Q(x, y)). Let
Q(x, y) =

X

qab ϕa (x)ϕb (y) + 1a<b ϕb (x)ϕa (y) .


0≤a≤b≤d

Then we have
Mxx + 2Mxy + Myy ≤ M2 (Q) := (2π)2

X

|qab |(1 + 1a<b )(fa + fb )2 .

0≤a≤b≤d

Subdivide [−1/4, 1/4]2 at base resolution Mfine = 512 (hf = 1/1024, so Mfine /Mcert = 16). On
any aligned square [xi , xi+s ] × [xj , xj+s ] of side shf with s ∈ {16, 8, 4, 2, 1}, the diagonal x + y =
xi + xj + shf splits the square into two right triangles T1 , T2 on each of which H(x + y) is affine.
(sh )2

Consequently, if minv∈V (Tν ) (H(v) − Q(v)) ≥ 8f M2 (Q) for ν = 1, 2, then H(x + y) ≥ Q(x, y)
holds on the entire square; otherwise we recurse to the four sub-squares of side (s/2)hf .
8


Proof. For a product term ϕa (x)ϕb (y), the second partial derivatives are bounded in magnitude
by (2πfa )2 , (2π)2 fa fb , and (2πfb )2 , whose combination Mxx + 2Mxy + Myy equals (2π)2 (fa + fb )2 .
Since s | 16 = Mfine /Mcert , the values of x + y on T1 lie within a single knot interval [zk , zk+1 ] of
H (and similarly on T2 ), so H(x + y) = LTν (H)(x, y) identically on Tν . Theorem 3.6 therefore
(sh )2
implies H(x, y) − Q(x, y) ≥ minv∈V (Tν ) (H(v) − Q(v)) − 8f M2 (Q) ≥ 0.
fd (f )⊤ C m
fd (f ) from below uniformly over a dyadic box B =
Finally, to bound m
ℓd +rd ⊤
rd −ℓd ⊤
ℓ1 +r1
1
let m0 := (1, 2 , . . . , 2 ) and r := (0, r1 −ℓ
2 ,...,
2 ) .

j=1 [ℓj , rj ],

Qd

f = m0 + δ with |δa | ≤ ra
Lemma 3.8 (Centered Quadratic Box Lower Bound). For every m
(0 ≤ a ≤ d),
f⊤ C m
f ≥ m0⊤ Cm0 − 2
m

d
X

(Cm0 )a ra −

a=0

d X
d
X

ra |Cab |rb .

a=0 b=0

f⊤ C m
f = m0⊤ Cm0 + 2(Cm0 )⊤ δ + δ ⊤ Cδ and applying the triangle inequality
Proof. Expanding m
coordinatewise gives the stated bound immediately.

3.5

Explicit Rational Leaf Inequalities and Conservative Enclosures

2
c
c
Because ki = K(i),
wj = K(j/u),
gmin , and D(z) = N
j=1 wj zj involve trigonometric functions at
rational fractions of π, exact rational leaf verification uses rigorously enclosed rational bounds.
Q
For a dyadic box B = dj=1 [ℓj , rj ] (d = 2r, endpoints in 2−10 Z), define the exact rational
+
squared-modulus enclosure ui = c2i + s2i ∈ [u−
i , ui ] by

P

0
min(ℓ2 , r2 )

(

sq− (ℓ, r) :=

if ℓ ≤ 0 ≤ r,
otherwise,

sq+ (ℓ, r) := max(ℓ2 , r2 ),

and u±
i := sq ± (ℓ2i−1 , r2i−1 ) + sq ± (ℓ2i , r2i ) (1 ≤ i ≤ r).
Suppose the continuum interval verifiers certify conservative rational enclosures (with ki− ≥ 0,
D+ > 0, Λlo > 0)
c ≤ k+
ki− ≤ K(i)
i

(i = 1, 2, 3),

Λlo ≤

2
2
4 gmin
+
,
u u D(z)

D(z) ≤ D+ .

(14)

Specifically, our Lean 4.36.0 bridge exports the outward-rounded 10−9 -scaled rationals
⌊109 ki,lo ⌋
ki− :=
,
9
10

(18)

⌊109 Λlo ⌋
Λlo :=
,
109

⌈109 ki,hi ⌉
ki+ :=
,
9
10

(18)

⌈109 Dhi ⌉
D :=
109
+

P
from the 1018 -scale enclosures of verify_zero_float.py. Setting (Sr2 )+ := ∥K∥22 −1−2 ri=1 (ki− )2 ≥
Sr2 and noting that ui ≥ 0 implies 2ki ui − u2i /τ ≤ 2ki+ ui − u2i /τ , the rational upper bound
r
A
τ (Sr2 )+ X
(u∗ )2
+
+
2ki+ u∗i − i
RHSup (τ ) := C∗ + 1 +
2τ
2
τ
i=1

!

,

+
u∗i := clip(ki+ τ, u−
i , ui ), (15)

is a strict rational upper bound on the right-hand side of (8). Each leaf ℓ in cert_1315_rat.json
is therefore closed by one of four purely rational inequalities:
(i) INFEAS:

j=1 min(aj ℓj , aj rj ) > b;

Pd

2
(ii) LEMMA2: either 1 + 2 ri=1 (u−
i ) ≥ C∗ (direct Parseval), or RHSup (τ ) < Λlo for a specified
kernel K ∈ {K0 , K1 , K2 } and τ ∈ 10−5 Z>0 ;

P

2

(B)
(iii) COND_G: Lmin (B) > 0 and RHSup (τ ) < u2 + u4 Lmin
for a specified multiplier (K, z, β) and
D+
−5
τ ∈ 10 Z>0 ;

(iv) CERT: m0⊤ Cm0 − 2

a=0 |(Cm0 )a |ra −

Pd

a,b=0 ra |Cab |rb ≥ C∗ .

Pd

9


4

Certificate Construction and Partition Anatomy

4.1

Certificate Discovery, Compression, and Rationalization

The proof certificate for C∗ = 263/200 was constructed in three stages:
1. Bank of three Suleman torus kernels. For δ ∈ {18/100, 21/100, 23/100} (mR = 2, Mper ∈
{136, 142,R146}), we solved the minimax problem maximizing Λ(K) over the linear polytope
{y ≥ 0, K = 1, PK (r) ≥ 0} via exact Frank–Wolfe updates using the singularity-free
Danskin gradient ∇y Λ.
2. Pure dyadic branch-and-lift search. Starting from B0 = [0, 1]2 (d = 2), each box is tested
sequentially against ‘INFEAS‘, ‘LEMMA2‘, ‘COND_G‘, and ‘CERT‘ (reusing existing banks
before solving a fresh HiGHS linear program). Uncertified boxes are bisected along their
widest axis until reaching width 2−4 = 1/16 in 2D (lifting to 4D with c2 , s2 ∈ [−1, 1]) and
width 2−4 in 4D (lifting to 6D with c3 , s3 ∈ [−1, 1]). Every box in 6D closes with zero
uncertified survivors (‘UNCERTIFIED = 0‘).
3. Greedy set-cover pruning and exact rationalization. We reconstructed the explicit binary-lift
tree from the 864 dyadic leaves (confirming zero gaps and zero overlaps), compressed each
bank via greedy set-cover (reducing unique pointwise certificates from 185 → 159, ‘COND_G‘
multipliers from 13 → 8, and ‘INFEAS‘ hyperplanes from 23 → 20), rounded all continuous
parameters
to exact rationals
with common denominator 107 (preserving exact integral
R
R
equalities K = 1 and H = 1 by exact integer adjustment, and absorbing continuum safety
margins into q00 , b, and β0 ), and optimized every AM–GM parameter τ ∈ 10−5 Z>0 by 1D
convex golden-section search.
The complete anatomy of the resulting rational certificate cert_1315_rat.json is summarized
in Tables 2 and 3.
Table 2: Anatomy of the 864-leaf explicit dyadic partition certifying C1a ≥ 263/200 = 1.315.
Numbers in parentheses denote the pruned unique certificate count in each bank.
Dimension d

INFEAS

LEMMA2

COND_G

CERT

Total leaves

2D (c1 , s1 )
4D (c1 , s1 , c2 , s2 )
6D (c1 , . . . , s3 )

0 (0)
29 (9)
166 (11)

5
21
11

3 (1)
27 (2)
113 (5)

9 (5)
115 (38)
365 (116)

17
192
655

Total

195 (20)

37 (3 kernels)

143 (8)

489 (159)

864

Table 3: Exact rational parameters of the three Suleman torus kernels (Yden = Zden = 107 ,
mR = 2). All values are rigorously verified in zero-float interval arithmetic at scale 1018 ; exact
rational fractions for ∥K∥22 are given in Appendix A.
Kernel δ = P/Q u = U/Q

R

Mper minr PK (r) ∥K∥22 (approx.)

18/100
21/100
23/100

36
42
46

136
142
146

K0
K1
K2

68/100
71/100
73/100

> 4.43
> 4.52
> 4.75

4.197504
3.855622
3.732219

Λlo
3.274063317
3.226603106
3.207949223

Proof of Theorem 1.1. Let f ∈ F with M := ∥f ∗ f ∥∞ < 263/200, reduced via Lemma 3.1
so that m6 (f ) ∈ Q6 = [0, 1]2 × [−1, 1]4 . Because the 864-leaf explicit binary-lift tree in
cert_1315_rat.json partitions Q6 completely (verified structurally in both Python verifiers
and inside the Lean 4.36.0 kernel by every_moment_vector_covered), m6 (f ) lies in the cylinder
10


Bℓ × [−1, 1]6−dℓ of at least one leaf ℓ ∈ {0, . . . , 863}. Each leaf satisfies one of the four exact
rational inequalities (i)–(iv) of Section 3.5, yielding a contradiction in every case: Lemma 3.2
on the 195 INFEAS leaves; Propositions 3.3–3.4 and Theorem 3.5 (β1 = · · · = βr = 0) on the 37
LEMMA2 leaves; Proposition 3.4 and Theorem 3.5 on the 143 COND_G leaves; and (12), Corollary 3.7,
and Lemma 3.8 on the 489 CERT leaves. Hence ∥f ∗ f ∥∞ ≥ 263/200.

5

Triple Independent Verification and Explicit Trust Boundary

To eliminate any possibility of floating-point rounding bugs, discretization gaps, or software
defects, we independently verified the complete certificate cert_1315_rat.json across three
distinct verification stacks plus an adversarial test suite:
1. Zero-Float Scaled-Integer Verifier (verify_zero_float.py, 329 s). Written exclusively
with Python arbitrary-precision integers and fractions.Fraction, its built-in AST selfaudit confirms (banned_imports, float_literals, float_calls, true_divisions) =
(0, 0, 0, 0). Transcendental values (π via Machin’s formula, cos, sin, sinc2 ) are enclosed
in rigorous integer intervals at scale S = 1018 using alternating
√ N Taylor series of degree 38
with exact remainder bounds. Crucially, to avoid the O(( 2) ) interval wrapping effect of
sequential complex rotations over N = 200 modes, cos(2πjx/u) is evaluated via a binarydoubling recurrence of depth ≤ 15 (c2k = 2c2k − 1, s2k = 2sk ck ), keeping interval widths below
10−15 . All 159 pointwise certificates are verified over [−1/4, 1/4]2 via Corollary 3.7 using
5 045 798 adaptive right-triangle checks.
2. Independent 30-Digit mpmath.iv Verifier (verify_mpmath_iv.py, 1254.4 s). An independent implementation using mpmath.iv interval arithmetic at 30 decimal digits of precision
verifies the explicit dyadic tree, all 3 Suleman kernels, all 20 INFEAS hyperplanes, all 8 COND_G
multipliers, all 159 pointwise certificates on [−1/4, 1/4]2 , and all 864 leaf inequalities.
3. Standalone Lean 4.36.0 Verification of the Rational and Combinatorial Layer
(lean_verify/, Init-only). Built with zero external libraries (no Mathlib), zero sorryAx,
zero Lean.ofReduceBool, and zero native_decide. Rather than formalizing transcendental
analysis inside Lean, this layer machine-checks the entire algebraic, combinatorial, and rational
proof skeleton, taking the conservative 10−9 -rounded enclosures (ki− , ki+ , Λlo , D+ ) of (14) and
the continuum inequalities (4), (10), H ≥ Q, and PK (r) ≥ 0 (each doubly certified by the
zero-float and mpmath.iv verifiers) as explicit external inputs:
• AnalyticReductions.lean:
machine-checked proofs of amgm_sq_int (Proposition 3.4), sq_range_sound, centered_abs_mul_bound (Lemma 3.8), parabola_clip_int,
right_triangle_barycentric_int (Theorem 3.6 algebraic core), periodic_fold_range
(Proposition 3.3(c)), b2g_sidon_corollary (Corollary 1.2, 0 axioms), and
tree_covers_all_moments.
• SulemanCheck.lean & CertIntegrals.lean: kernel
rfl checks of ym ≥ 0, K = 1,
R
2
exact ∥K∥2 for all 3 Suleman kernels, and Hk ≥ 0, H = 1 for all 159 pointwise kernels
(10 335 knots).
R

• TreeCheck.lean & Leaves00.lean–Leaves11.lean: kernel rfl verification of the entire
864-leaf explicit binary-lift partition and all 864 rational leaf inequalities.
• AuditAxioms.lean: #print axioms confirms zero sorryAx, zero Lean.ofReduceBool,
and zero custom axioms on every theorem:
b2g_sidon_corollary and
dyadic_tree_leaf_count depend on no axioms; the five core algebraic and barycentric
lemmas depend only on [propext, Quot.sound]; and the kernel Int-decision theorems
depend only on Lean’s standard [propext, Classical.choice, Quot.sound].

11


4. Adversarial pytest -W error Suite (test_c1a_verifier.py, 11/11 passed). In addition to the AST audit and both positive verifiers, 8 negative mutation tests
confirm that the
R
verifier rejects: a deleted leaf (tree gap), an inflated target, a perturbed H ̸= 1,Ra negative
knot H0 < 0, a violated pointwise inequality H(x + y) < Q(x, y), a perturbed K =
̸ 1, a
weakened INFEAS hyperplane, and an invalid COND_G multiplier.
Table 4 states the exact trust boundary transparently so a referee can see which proof
obligations are checked inside the Lean 4.36.0 kernel and which are doubly checked by the two
independent interval verifiers.
Table 4: Explicit trust boundary across the three independent verification layers.
Proof obligation

Zero-float (1018 ) mpmath.iv (30 dps)

Algebraic / AM–GM / triangle /
B2 [g] lemmas
Dyadic coverage
of Q6 (864 leaves)
R
K ≥ 0, K = 1, exact ∥K∥22 (3
kernels)R
H ≥ 0, H = 1 (159 kernels, 10 335
knots)
All 864 rational leaf inequalities
Continuum trig checks (PK , G, H ≥
Q, INFEAS)

Lean 4.36.0 kernel

Implicit

Implicit

Proved (Init-only)

Verified
Verified

Verified
Verified

Proved (rfl + ind.)
Proved (rfl)

Verified

Verified

Proved (rfl)

Verified
Verified

Verified
Verified

Proved (rfl)
External inputs (14)

All code, rational certificates, Lean 4 sources, and test scripts are archived under the MIT
license at https://github.com/lluiseriksson/autoconvolution-c1a-moment-duality. Key
SHA-256 digests:
• cert_1315_rat.json: cb3d7057a410eaa37d12aeda5d1d6886098f341740d77dd271a4f96fc13d0303
• verify_zero_float.py: 02f03cb12fa2576b55bdc5b59314ed2cab7d638bbeed0c0f98e394c05774114b
• verify_mpmath_iv.py: 0462d0db569f25f3adae16b459e401bdc2dca56e73c44902202252616ec00088
• test_c1a_verifier.py: 738fd0738237c1a948f3822bf26e79f6715a26980c0bc33a9f7bf135eb3578b4

6

Discussion and Outlook

Our experiments indicate that at Fourier dimension d = 6 with Mcert = 32, the hybrid method
closes cleanly at C∗ = 1.315 (864 leaves) and begins to encounter a small cluster of persistent 6D
boxes around C∗ = 1.320 (where 30 boxes of width 2−6 survive after 1500 6D nodes). Pushing
further into the open interval [1.315, 1.5029] is a clear and structured path:
1. Higher Fourier moment dimension (d = 8) and finer pointwise kernels (Mcert = 48 or
64). Lifting the 30 residual 6D boxes of C∗ = 1.320 to (c4 , s4 ) directly resolves the phase
degeneracies that appear at width 2−6 .
2. Jointly optimizing Suleman kernels for specific moment regimes. Our proof uses only three
globally optimized kernels K0 , K1 , K2 across all 864 leaves; specializing K directly to the
active c1 -band should widen the margin of both ‘LEMMA2‘ and ‘COND_G‘.
3. Full trigonometric certification inside Lean 4. Replacing the conservative 109 external
trigonometric bounds in Table 4 by an in-kernel rational Taylor evaluator for cos / sin would
make the entire analytic chain single-kernel without changing a single certificate number.

12


A

Leading Rational Knots of the Three Suleman Kernels

For direct human inspection, we list the exact rational L2 norms, the truncated Fourier coefficients
(k1 , k2 , k3 ), and the first ten numerator knot values y0 , . . . , y9 (with common denominator Yden =
107 ) of the three exact piecewise-linear Suleman kernels K0 , K1 , K2 from Table 3 (the full vectors
of lengths 36, 42, 46, together with all 20 INFEAS hyperplanes, 8 COND_G multipliers, 159 pointwise
kernels, and 864 leaves, are in cert_1315_rat.json):
1049376073134181
,
250000000000000
115668662634977767
,
∥K1 ∥22 =
30000000000000000
111966565486755599
∥K2 ∥22 =
,
30000000000000000
∥K0 ∥22 =

(k1 , k2 , k3 )K0 ≈ (0.896144819, 0.643055609, 0.373145153),
(k1 , k2 , k3 )K1 ≈ (0.873411572, 0.583166212, 0.314189137),
(k1 , k2 , k3 )K2 ≈ (0.863930096, 0.561469623, 0.299625318),

and
K0 (R = 36) : y0..9 = (128556508, 71466462, 64812742, 57070604, 51466995,
47226419, 43650289, 40824333, 38712522, 36068361),
K1 (R = 42) : y0..9 = (121736580, 68259665, 61894038, 54492310, 49084564,
44938973, 41692010, 39024345, 36515430, 34217204),
K2 (R = 46) : y0..9 = (119087320, 66562237, 60447526, 53675265, 48150389,
44018346, 40943167, 38452389, 36055358, 33575924).

Illustrative Hand-Checkable Leaves (One per Mechanism)
To allow direct hand verification of all four rational leaf checks (i)–(iv) from Section 3.5, we print
one representative leaf of each mechanism from cert_1315_rat.json:
• Leaf 0 (CERT, d = 2): B = [0, 41 ] × [0, 12 ], so m0 = (1, 81 , 14 )⊤ , r = (0, 18 , 14 )⊤ . Certificate 3 has
upper-triangular coefficients q·107 = (31916353, −35981448, 539687, 19678690, 0, −2158747),
giving m0⊤ Cm0 ≈ 2.336339, linear plus quadratic error ≈ 0.882280, and box lower bound
≈ 1.454059 > 1.315.
1 13
• Leaf 1 (LEMMA2, d = 2): B = [ 14 , 83 ] × [0, 14 ], giving u1 ∈ [ 16
, 64 ] = [0.0625, 0.203125]. Using
+
2
+
kernel K2 (Λlo = 3.207949223, k1 ≈ 0.863930097, (S1 ) ≈ 1.239468) and τ = 40380/100000 =
0.4038 gives RHSup (τ ) ≈ 3.204086 < 3.207949 = Λlo .
7
5 65
] × [ 18 , 14 ], u1 ∈ [ 32
, 256 ]. Multiplier 0 on kernel K1
• Leaf 3 (COND_G, d = 2): B = [ 38 , 16
+
(u = 71/100) has β = (0.1911024, −0.2315033) and D = 0.093672138, giving Lmin (B) =
7
400 Lmin (B)2
0.1911024 − 0.2315033 · 16
= 0.0898197 > 0 and ΛB ≥ 200
≈ 3.302117, strictly
71 + 71
D+
exceeding RHSup (0.37404) ≈ 3.255973.
9
3 1
• Leaf 17 (INFEAS, d = 4): B = [ 12 , 16
] × [ 16
, 4 ] × [−1, − 12 ] × [−1, 0]. Hyperplane 2 has
a = (1, 0.1233382, −0.4852933, −0.1215596) and b = 0.7539610, yielding minm∈B a · m =
1
3
1
2 + 0.1233382 · 16 + 0.4852933 · 2 = 0.7657726 > 0.7539610 = b.

References
[1] J. Cilleruelo, I. Z. Ruzsa, and C. Vinuesa, Generalized Sidon sets, Adv. Math. 225 (2010),
no. 5, 2786–2807.
[2] J. Cilleruelo and C. Vinuesa, B2 [g] sets and a conjecture of Schinzel and Schmidt, Combin.
Probab. Comput. 17 (2008), no. 6, 741–747.
13


[3] A. Cloninger and S. Steinerberger, On suprema of autoconvolutions with an application to
Sidon sets, Proc. Amer. Math. Soc. 145 (2017), no. 8, 3191–3200 (arXiv:1403.7988).
[4] B. Green, The number of squares and Bh [g] sets, Acta Arith. 100 (2001), no. 4, 365–390.
[5] G. Martin and K. O’Bryant, The supremum of autoconvolutions, with applications to additive
number theory, Illinois J. Math. 53 (2009), no. 1, 219–235 (arXiv:0807.5121).
[6] M. Matolcsi and C. Vinuesa, Improved bounds on the supremum of autoconvolutions, J. Math.
Anal. Appl. 372 (2010), no. 2, 439–447 (arXiv:0907.1379).
[7] A. Novikov, N. Vũ, M. Eisenberger, E. Dupont, P.-S. Huang, A. Z. Wagner, S. Shirobokov,
B. Kozlovskii, F. J. R. Ruiz, A. Mehrabian, M. P. Kumar, A. See, S. Chaudhuri, G. Holland,
A. Davies, S. Nowozin, P. Kohli, and M. Balog, AlphaEvolve: A coding agent for scientific
and algorithmic discovery, arXiv:2506.13131 (2025); see also B. Georgiev, J. Gómez-Serrano,
T. Tao, and A. Z. Wagner, Mathematical exploration and discovery at scale, arXiv:2511.02864
(2025).
[8] A. Schinzel and W. M. Schmidt, Comparison of L1 - and L∞ -norms of squares of polynomials,
Acta Arith. 104 (2002), no. 3, 283–296.
[9] A. Suleman, New lower bound for the supremum of autoconvolutions: C1a ≥ 65379/50000 =
1.30758, research note, https://payne.so, October 2026.
[10] G. Yu, An upper bound for B2 [g] sets, J. Number Theory 122 (2007), no. 1, 211–220.

14
