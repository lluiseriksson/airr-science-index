# Refutation of Both Extreme-Point Conjectures of Hiai, Kosaki, Petz, and Ruskai for Completely Positive Monotone-Metric Maps and All-Order Extreme-Point Families of K+

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3HQ0QT1F6Q9W3BGF/](https://airr.science/papers/ARR-2026-3HQ0QT1F6Q9W3BGF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3HQ0QT1F6Q9W3BGF/ARR-2026-3HQ0QT1F6Q9W3BGF-v1.pdf](https://airr.science/papers/ARR-2026-3HQ0QT1F6Q9W3BGF/ARR-2026-3HQ0QT1F6Q9W3BGF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3HQ0QT1F6Q9W3BGF` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem122
- **AIRR-RATING-1.4 Screening:** 7.75/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263hq0qt1f6q9w3bgf.v1](https://n2t.net/ark:/77985/a1arr20263hq0qt1f6q9w3bgf.v1)

## How to Cite

> Lluis Eriksson (2026). Refutation of Both Extreme-Point Conjectures of Hiai, Kosaki, Petz, and Ruskai for Completely Positive Monotone-Metric Maps and All-Order Extreme-Point Families of K+. AIRR.SCIENCE, ARR-2026-3HQ0QT1F6Q9W3BGF (v1). https://airr.science/papers/ARR-2026-3HQ0QT1F6Q9W3BGF/

```bibtex
@article{arr_2026_3hq0qt1f6q9w3bgf,
  author  = {Lluis Eriksson},
  title   = {{Refutation of Both Extreme-Point Conjectures of Hiai, Kosaki, Petz, and Ruskai for Completely Positive Monotone-Metric Maps and All-Order Extreme-Point Families of K+}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3HQ0QT1F6Q9W3BGF (v1)},
  url     = {https://airr.science/papers/ARR-2026-3HQ0QT1F6Q9W3BGF/},
}
```

## Abstract

In their study of completely positive multiplication maps associated with quantum monotone Riemannian metrics, Hiai, Kosaki, Petz, and Ruskai (Linear Algebra Appl. 439, 2013, pp.\ 1749-1791) introduced the compact convex set ^+ of normalized symmetric operator convex functions k:(0,) (0,) for which _D^k is completely positive for every positive definite matrix D of every finite dimension, and conjectured that two distinguished boundary points of ^+ are extreme points: the Bogoliubov-Kubo-Mori (BKM) function k_1^ (x)=(x)/(x-1) (Example~4.8) and the dual Stolarsky function k_-2^ (x)=(2/(x(1+x)))^1/3 (Example~4.9). We unconditionally refute both conjectures and establish a general harmonic-analytic structure theory for ^+. First, we prove an exact Bochner-L\"owner Fourier duality g_k(s)= (s)\, _k(s) linking the L\"owner representing measure of k ^+ to the Fourier transform of g_k(t)=e^t/2k(e^t), and deduce a universal logarithmic-convolution non-extremality criterion showing that whenever k ^+ satisfies _k()< and _k* C _k for an even probability measure _0, k decomposes as a nontrivial midpoint in ^+. Second, using an explicit elementary shift family h_, we decompose k_1^ (with concrete rational-parameter witness =4, =1/3) and prove _ ^+(k_p^)= for every p. Third, using the exact Stieltjes density F_ (u)= 32 ((|u|/2))^-1/3 and an elementary boxcar convolution bound (concrete witness a=1, =1/3), we decompose k_-2^ in ^+ and prove _ ^+(k_-2^)=. Fourth, we completely classify extreme points across all five classical families of Hiai, Kosaki, Petz, and Ruskai (Heinz, binomial, power-difference, Wigner-Yanase-Dyson and dual Wigner-Yanase-Dyson, and Stolarsky and dual Stolarsky): the only extreme points of ^+ among all five families (including their dual branches in ^+) are the two universal endpoints 2/(1+x) and x^-1/2. Fifth, complementing the non-extremality of

## Full Text

AIRR.SCIENCE · ARR-2026-3HQ0QT1F6Q9W3BGF v1 [Mathematics] 19 Dec 2026

Refutation of Both Extreme-Point Conjectures of Hiai,
Kosaki, Petz, and Ruskai for Completely Positive
Monotone-Metric Maps and All-Order Extreme-Point
Families of K+
Lluis Eriksson
December 2026

Abstract
In their study of completely positive multiplication maps associated with quantum monotone Riemannian metrics, Hiai, Kosaki, Petz, and Ruskai (Linear Algebra Appl. 439, 2013, pp.
1749-1791) introduced the compact convex set K+ of normalized symmetric operator convex
functions k : (0, ∞) → (0, ∞) for which ΩkD is completely positive for every positive definite
matrix D of every finite dimension, and conjectured that two distinguished boundary points of
K+ are extreme points: the Bogoliubov-Kubo-Mori (BKM) function k1WYD (x) = (log x)/(x − 1)
St
(Example 4.8) and the dual Stolarsky function b
k−2
(x) = (2/(x(1 + x)))1/3 (Example 4.9). We
unconditionally refute both conjectures and establish a general harmonic-analytic structure theory for K+ . First, we prove an exact Bochner-Löwner Fourier duality gbk (s) = π sech(πs) σ
bk (s)
linking the Löwner representing measure of k ∈ K+ to the Fourier transform of gk (t) = et/2 k(et ),
and deduce a universal logarithmic-convolution non-extremality criterion showing that whenever k ∈ K+ satisfies σk (R) < ∞ and σk ∗ ψ ≤ Cσk for an even probability measure ψ ̸= δ0 ,
k decomposes as a nontrivial midpoint in K+ . Second, using an explicit elementary shift
family hλ , we decompose k1WYD (with concrete rational-parameter witness λ = 4, ε = 1/3)
and prove dim faceK+ (kpWYD ) = ∞ for every p ∈ [0, 1]. Third, using the exact Stieltjes density
√

FSt (u) = 2π3 (sinh(|u|/2))−1/3 and an elementary boxcar convolution bound (concrete witness
St
St
a = 1, ε = 1/3), we decompose b
k−2
in K+ and prove dim faceK+ (b
k−2
) = ∞. Fourth, we completely classify extreme points across all five classical families of Hiai, Kosaki, Petz, and Ruskai
(Heinz, binomial, power-difference, Wigner-Yanase-Dyson and dual Wigner-Yanase-Dyson,
and Stolarsky and dual Stolarsky): the only extreme points of K+ among all five families
(including their dual branches in K+ ) are the two universal endpoints 2/(1 + x) and x−1/2 .
Fifth, complementing the non-extremality of these classical densities, we construct explicit
multi-atom extreme-point families of K+ of arbitrary finite Löwner support size D + 1 (D ≥ 1)
via nonnegative cosine polynomials with prescribed roots in [−1, 0), recovering the nontrivial
two-atom family in Theorem 6.2 of Hiai, Kosaki, Petz, and Ruskai as the D = 1 case. Rational
witness margins, outward-rounded interval enclosures, Schur-matrix leading principal minors,
and exact cosine expansions are certified in zero-float exact rational arithmetic; representative
parameter samples, Schur minors, and Fourier-zero residuals are cross-checked at 50-digit
working precision; and 20 cleared-denominator integer and integer-list algebraic cores are
machine-checked in pure Init-only Lean 4.36.0.

1

Introduction and Main Results

By Petz’s classification theorem [2], normalized monotone Riemannian metrics (that is, equivalence
classes up to positive scalar multiplication) on the manifold of faithful finite-dimensional quantum
states are in one-to-one correspondence with the Bauer simplex K of normalized symmetric
operator convex functions k : (0, ∞) → (0, ∞) satisfying k(1) = 1 and xk(x) = k(x−1 ). By the
Löwner-Hansen integral representation ([4, Corollary 2.4]; Hiai, Kosaki, Petz, and Ruskai [1,
1


Theorem 2.3]; cf. [3]), every k ∈ K admits a unique Borel probability measure m on [0, 1] such that


Z
1+ν
1
1
ext
ext
k(x) =
kν (x) dm(ν),
kν (x) :=
,
x > 0.
(1)
+
2
x+ν
1 + νx
[0,1]
For each d ∈ N and each positive definite matrix D ∈ Pd , let LD (X) = DX and RD (X) = XD
denote left and right multiplication on Md (C), and consider the metric operator
−1
−1
ΩkD := RD
k(LD RD
).

(2)

In an eigenbasis of D = diag(λ1 , . . . , λd ), the map ΩkD acts as Schur multiplication by the symmetric
matrix Aij = λ−1
j k(λi /λj ) [1, Theorem 2.6]. Motivated by contraction coefficients and quantum
data processing inequalities, Hiai, Kosaki, Petz, and Ruskai [1] defined the compact convex subset

K+ := k ∈ K : ΩkD is completely positive for all D ∈ Pd , d ∈ N
(3)
and established the fundamental harmonic-analytic equivalence [1, Theorem 3.4]: a function k ∈ K
belongs to K+ if and only if the even continuous function
gk (t) := et/2 k(et ),

t ∈ R,

(4)

is positive definite on R in the sense of Bochner. Under the affine isomorphism k ↔ xk(x), K+
1/f
corresponds to the convex set F − of operator monotone functions f with (ΩD )−1 completely
positive [1, Section 2.5].
Because K+ is compact and convex in the topology of pointwise convergence, the Krein-Milman
theorem expresses K+ as the closed convex hull of its extreme points. However, identifying the
extreme points of K+ was highlighted in [1] as a challenging open problem. Beyond the two
universal endpoints k1ext (x) = 2/(1+x) (the smallest element of K+ ) and x−1/2 (the largest element
of K+ , unique in K+ ∩ K− by [1, Theorem 3.5]), Hiai, Kosaki, Petz, and Ruskai constructed a
single one-parameter family of nontrivial extreme points supported on two Löwner atoms {1, ν}
([1, Example 4.3 and Theorem 6.2]):
√
2
2 ν
ext
√ ,
a1,ν,λ(ν) (x) = λ(ν)kν (x) + (1 − λ(ν))
,
λ(ν) :=
ν ∈ (0, 1).
(5)
1+x
(1 + ν)2
In addition, examining the classical families of monotone metrics in Section 4.2 of [1], they
identified two prominent boundary points of K+ and posed two explicit conjectures (which we
label HKPR Conjecture 1 and HKPR Conjecture 2 below):
1. HKPR Conjecture 1 ([1, Section 3.2 and Example 4.8]): The Bogoliubov-KuboMori (BKM) function k1WYD (x) = (log x)/(x − 1), which forms the boundary p = 1 of the
Wigner-Yanase-Dyson (WYD) family kpWYD ∈ K+ (p ∈ [0, 1]), is an extreme point of K+ .
St (x) =
2. HKPR Conjecture 2 ([1, Example 4.9]): The dual Stolarsky function b
k−2
(2/(x(1 + x)))1/3 , which lies on the boundary of both K+ and K (as b
kαSt ∈ K+ if and only if
+
α ∈ [−2, −1]), is an extreme point of K .

The purpose of this paper is to completely resolve both conjectures in the negative, classify
extreme points across all five classical families in [1, Section 4.2], and construct new explicit
multi-atom extreme-point families of K+ of arbitrary finite Löwner support order D + 1.

1.1

Statement of Main Theorems

Throughout, for k ∈ K with Löwner probability measure m on [0, 1] satisfying m({0}) = 0 (which
is necessary for k ∈ K+ by [1, Example 4.2]), let m
e be the pushforward of m onto [0, ∞) via
u = − log ν, and define the symmetrized Borel measure σk on R by
Z
u

σk (E) :=
cosh
1E (u) + 1E (−u) dm(u),
e
E ⊆ R Borel.
(6)
2
[0,∞)
2


Note that an atom at u = 0 (ν = 1) receives weight 2m({0})
e
in σk , while for a density dm(u)
e
=
w(u) du on (0, ∞), σk has even Lebesgue density Fk (u) = cosh(u/2) w(|u|) on R \ {0}. For
any k ∈ K+ , let faceK+ (k) denote the smallest face of K+ containing k, and dim faceK+ (k) the
dimension of its affine hull.
Theorem 1.1 (Bochner-Löwner Fourier Duality and Universal Convolution Non-Extremality).
Let k ∈ K have Löwner probability measure m on [0, 1] with m({0}) = 0, and let gk (t) = et/2 k(et ).
(a) Three-way finiteness equivalence and exact Fourier duality. The following three conditions
are equivalent:
Z
σk (R) < ∞ ⇐⇒
ν −1/2 dm(ν) < ∞ ⇐⇒ gk ∈ L1 (R),
(0,1]

R∞
and when they hold, ∥gk ∥L1 (R) = π σk (R) and the Fourier transform gbk (s) := −∞ gk (t)eist dt
satisfies
Z ∞
π
gbk (s) =
σ
bk (s),
σ
bk (s) :=
eisu dσk (u),
s ∈ R.
(7)
cosh(πs)
−∞
In particular, k ∈ K+ if and only if σ
bk (s) ≥ 0 for all s ∈ R.
(b) Universal midpoint decomposition. Suppose k ∈ K+ satisfies σk (R) < ∞, and let ψ be an
even Borel probability measure on R with ψ ̸= δ0 such that σk ∗ ψ ≤ Cσk as Rpositive Borel
measures on R for some constant C < ∞. Then C ≥ 1, the constant cψ := R gk (γ) dψ(γ)
satisfies 0 < cψ < 1, the normalized function kψ : (0, ∞) → (0, ∞) defined by
Z
1
t/2
t
gk (t − γ) dψ(γ),
t ∈ R,
(8)
e kψ (e ) :=
cψ R
b bk (s), and for every ε
belongs to K \ {k} with σkψ = c−1
bkψ (s) = c−1
ψ (σk ∗ ψ) and g
ψ ψ(s) g
satisfying the guaranteed admissible threshold


cψ
cψ
0 < ε ≤ εmax (ψ, C) := min
,
,
(9)
1 + cψ C − cψ
the two functions k± := (1 ∓ ε)k ± εkψ are distinct elements of K+ with k = 12 (k+ + k− ).
Hence k is not an extreme point of K+ .
(c) Infinite-dimensional minimal face. Suppose k ∈ K+ satisfies σk (R) < ∞. If {ψα }α∈I is a
family of even Borel probability measures on R with ψα ̸= δ0 , each satisfying σk ∗ ψα ≤ Cα σk
for some Cα < ∞, such that the functions {1} ∪ {ψbα }α∈I are linearly independent on every
nonempty open interval (−δ, δ), then dim faceK+ (k) ≥ |I|. In particular, if I is infinite, then
dim faceK+ (k) = ∞.
Theorem 1.2 (Refutation of HKPR Conjecture 1: BKM and the Complete WYD Family).
The Bogoliubov-Kubo-Mori function k1WYD (x) = (log x)/(x − 1) is not an
extreme point of K+ .
√
γ
log λ
Specifically, for every λ > 1 (with γ := log λ > 0 and cγ := 2 sinh(γ/2)
= λλ−1
∈ (0, 1)), define
the elementary function


λ − 1 log(λx) log(x/λ)
hλ (x) :=
+
,
x > 0,
(10)
2 log λ λx − 1
x−λ

understood continuously at x = λ−1 and x = λ. Then hλ ∈ K \ {k1WYD }, and for every


cγ
cγ
0 < ε ≤ εBKM
(γ)
:=
min
,
,
max
1 + cγ cosh(γ/2) − cγ
3

(11)


(λ,ε)

the pair k± := (1 ∓ ε)k1WYD ± εhλ consists of two distinct elements of K+ with midpoint k1WYD .
In particular, λ = 4 and ε = 1/3 yield the concrete elementary decomposition


log(4x) log(x/4)
1 log x
1
(4,1/3)
∈ K+ .
k±
(x) = 1 ∓
±
+
3 x − 1 4 log 2 4x − 1
x−4
More generally, every member kpWYD (p ∈ [0, 1]) of the Wigner-Yanase-Dyson family in K+ is
non-extreme and satisfies dim faceK+ (kpWYD ) = ∞.
St ). The dual
Theorem 1.3 (Refutation of HKPR Conjecture 2: Dual Stolarsky Function b
k−2

St (x) = 2/(x(1 + x)) 1/3 is not an extreme point of K+ , and satisfies
k−2
Stolarsky function b
k St ) = ∞. Its symmetrized Löwner measure σSt is absolutely continuous on R with
dim faceK+ (b
−2

exact density

√
FSt (u) =

−1/3
3
sinh(|u|/2)
,
2π

u ∈ R \ {0}.

(12)

1
For every a > 0, the boxcar probability measure ψa (dv) = 2a
1[−a,a] (v) dv satisfies σSt ∗ ψa ≤
M (a) σSt with the elementary uniform bound

!1/3 

1/3
a/2
3 2 sinh a
e
 < ∞.
M (a) := max
,
(13)
2
a
1 − e−a

R1
In particular, at a = 1, we have M (1) < 2 and c1 := 0 (cosh(t/2))−1/3 dt > 19/20, so ε = 1/3
St,1,1/3
yields two distinct functions k
:= (1 ∓ 1 )b
k St ± 1 kψ ∈ K+ with midpoint b
k St .
±

3

−2

3

−2

1

Theorem 1.4 (Complete Classification of Extreme Points Across All Five Classical HKPR
Families). Consider the five classical families of functions in K+ (including all dual branches lying
in K+ , with removable singularities in parameter or variable understood by continuity) catalogued
in [1, Section 4.2, Examples 4.5 to 4.9 and Table 1]:
(i) Heinz family kαH (x) = 2/(xα + x1−α ) for α ∈ [0, 1];
(ii) Binomial (power-mean) family kαB (x) = (2/(xα + 1))1/α for α ∈ [0, 1];
α−1

−1
1
α x
(iii) Power-difference (A-L-G) family kαPD (x) = α−1
xα −1 for α ∈ [ 2 , 2];
p

1−p

(1−x )(1−x
)
1
(iv) Wigner-Yanase-Dyson family kpWYD (x) = p(1−p)
for p ∈ [0, 1] and dual Wigner(1−x)2
2
(1−x)
1
3
Yanase-Dyson family b
k WYD (x) = p(1 − p)
1−p
p for p ∈ [−1, − ] ∪ [ , 2];
p

(x−x

)(x−x )

2

2


xα −1 1/(1−α)
for α ∈ [−1, 2] and dual Stolarsky family b
kαSt (x) =
(v) Stolarsky family kαSt (x) = α(x−1)

x1−α −x 1/(α−1)
for α ∈ [−2, −1].
α(1−x)
Within the union of all five families (and their dual branches) in K+ , the only extreme points of
K+ are the two universal endpoints k1ext (x) = 2/(1 + x) and x−1/2 . Every other function k in
these five families is non-extreme and satisfies dim faceK+ (k) = ∞. Equivalently, via the affine
isomorphism k ↔ xk(x), the only extreme points of F − among the corresponding five families are
2x/(1 + x) and x1/2 .
The contrast between Theorem 1.4 and HKPR’s two-atom family (5) reflects the multiplicative
mechanism of Theorem 1.1(b): whenever σk admits a bounded logarithmic convolution σk ∗ψ ≤ Cσk
(as holds for every strictly positive continuous density with two-sided exponential comparability
+
b
Fk (u) ≍ e−β|u| ), multiplying gbk (s) by 1 ∓ ε ± εc−1
ψ ψ(s) stays in K while preserving all zeros of
gbk . By contrast, continuous Löwner densities with super-exponential decay can still yield extreme
4


2

points of K+ (for instance, a Gaussian measure dσk (u) = Ae−u du gives a smooth, zero-free
extreme point by Hardy’s uncertainty principle; cf. [5, Proposition 4.1]). On the discrete side,
pairing a finitely supported Löwner measure (unique in the Bauer simplex K, [4, Corollary 2.4])
with nonnegative trigonometric polynomials of maximal zero multiplicity (cf. [6, Proposition 1.1.7])
yields explicit all-order extreme-point families of K+ .
Theorem 1.5 (All-Order Multi-Atom Extreme-Point Families of K+ ). Let D ≥ 1 be an integer,
set m := ⌊D/2⌋, let ν ∈ (0, 1) with α := − log ν > 0, and let r = (r1 , . . . , rm ) be any multiset of
real numbers in [−1, 0) (empty if D = 1). Define the real nonnegative trigonometric polynomial
PD,r (θ) := (1 + cos θ)D mod 2

m
Y

(cos θ − rj )2 =

D
X

cn cos(nθ).

(14)

n=0

j=1

Then:
(a) Every Fourier cosine coefficient c0 , c1 , . . . , cD is strictly positive.
P
(b) Setting wn := cn / cosh(nα/2) > 0 for 0 ≤ n ≤ D, Z := D
n=0 wn , and pn := wn /Z, the
(D + 1)-atom function
D
X
kD,ν,r (x) :=
pn kνext
(15)
n (x)
n=0

is an extreme point of K+ with exact Löwner support {1, ν, ν 2 , . . . , ν D }.
(c) Distinct triples (D, ν, r) (with r viewed as an unordered multiset in [−1, 0)) produce pairwise
distinct extreme points of K+ .
(d) For D = 1 (r = ∅), (15) reduces identically to HKPR’s nontrivial two-atom family a1,ν,λ(ν)
in (5). Taking r1 = · · · = rm = −1 gives the explicit binomial
 extreme-point family
−(D−1) 2D
P (θ) = (1 + cos θ)D with c0 = 2−D 2D
and
c
=
2
n
D
D−n (1 ≤ n ≤ D) for every
D ≥ 1.

2

Bochner-Löwner Fourier Duality and Stieltjes Inversion

We first give a self-contained contour-integral proof of the fundamental Fourier transform of the
extreme points kνext of K.
Lemma 2.1 (Fourier Transform of Löwner Extreme Points). For every u ≥ 0 (with ν := e−u ∈
(0, 1]) and every s ∈ R,
Z ∞
u
2π
t ist
et/2 keext
(e
)
e
dt
=
cosh
cos(us).
(16)
−u
cosh(πs)
2
−∞
R∞
t
In particular, −∞ et/2 keext
−u (e ) dt = 2π cosh(u/2).
Proof. For ν = e−u , we rewrite the integrand in (1) as
!
−u
t/2
t/2
1
+
e
e
e
cosh(u/2)
t
+
=
et/2 keext
−u (e ) =
t
−u
−u
t
2
e +e
1+e e
2

1
cosh t+u
2

+

Indeed, directly expanding the right-hand side gives
eu/2 + e−u/2
1
1 + e−u
et/2
· (t+u)/2
=
·
,
2
2
et + e−u
e
+ e−(t+u)/2

5

!

1
cosh t−u
2


.


−u

t/2

e
and replacing u by −u yields the second term 1+e2 1+e
−u et . Now recall the standard contour
integral
Z ∞
eist
2π
dt =
,
s ∈ R,
(17)
cosh(πs)
−∞ cosh(t/2)

which follows by integrating f (z) = eisz / cosh(z/2) around the rectangular contour [−R, R] ∪
[R, R + 2πi] ∪ [R + 2πi, −R + 2πi] ∪ [−R + 2πi, −R] enclosing the unique simple pole z = πi with
residue e−πs /(i/2) = −2ie−πs and letting R → ∞, giving (1+e−2πsR)I(s) = 2πi(−2ie−πs ) = 4πe−πs
and hence I(s) = 2π/ cosh(πs). Applying the translation identity R h(t ± u)eist dt = e∓isub
h(s) to
(17) yields
Z ∞
u
 2π
cosh(u/2) −isu
2π
t ist
et/2 keext
dt =
e
+ eisu
=
cosh
cos(us).
−u (e ) e
2
cosh(πs)
cosh(πs)
2
−∞
R
t
Setting s = 0 gives R et/2 keext
−u (e ) dt = 2π cosh(u/2).
R
R
Proof of Theorem 1.1. Part (a). By (6), σk (R) = 2 [0,∞) cosh(u/2) dm(u)
e
= (0,1] (ν −1/2 +
ν 1/2 ) dm(ν).R Since 0 < ν 1/2 ≤ 1 on (0, 1] and m is a probability measure, σk (R) < ∞ if
t
and only if (0,1] ν −1/2 dm(ν) < ∞. Because et/2 keext
−u (e ) > 0 everywhere on R × [0, ∞), Tonelli’s
theorem together with Lemma 2.1 gives
Z ∞

Z
Z
u
t/2 ext
t
dm(u)
e
= π σk (R).
∥gk ∥L1 (R) =
e ke−u (e ) dt dm(u)
e
= 2π
cosh
2
[0,∞)
[0,∞)
−∞
Thus
gk ∈ L1 (R) if and only if σk (R) < ∞. When this holds, Fubini’s theorem applies to
R
ist dt and Lemma 2.1 gives
R gk (t)e
Z
Z ∞
u
π
π
2π
cosh
cos(us) dm(u)
e
=
eisu dσk (u) =
σ
bk (s),
gbk (s) =
cosh(πs) [0,∞)
2
cosh(πs) −∞
cosh(πs)
where the second equality uses the symmetry of σk in (6) (including the factor 2 at u = 0).
In particular, |b
gk (s)| ≤ πσk (R) sech(πs) implies gbk ∈ L1 (R). Since gk ∈ L1 (R) is continuous,
Bochner’s theorem and Fourier inversion imply that gk is positive definite if and only if gbk (s) ≥ 0
for all s ∈ R, which by (7) is equivalent to σ
bk (s) ≥ 0 for all s ∈ R. Combined with [1, Theorem 3.4],
this proves (a).
Part (b). Integrating σk ∗ ψ ≤ Cσk over R and noting that (σk ∗ ψ)(R) = σk (R)ψ(R) = σk (R) ∈
(0, ∞) gives C ≥ 1. Because gk ∈ L1 (R) is continuous, positive definite, and strictly positive on R
with gk (0) = k(1) = 1, Fourier inversion yields
Z ∞
1
gk (t) =
gbk (s) cos(st) ds,
t ∈ R,
2π −∞
with gbk ≥ 0 continuous and gbk (0) = πσk (R) > 0. Hence gbk > 0 on an open interval (−δ, δ), so for
every t ̸= 0 we have 1 − cos(st) > 0 on a nonempty open subset of (−δ, δ) and therefore
0 < gk (t) <
R
gk (0) = 1. Integrating against the probability measure ψ ̸= δ0 gives 0 < cψ = R gk (γ) dψ(γ) < 1,
and consequently C − cψ ≥ 1 − cψ > 0.
Now define the finite positive Borel measure m
e ψ on [0, ∞) by
m
e ψ ({0}) :=

1
(σk ∗ ψ)({0}),
2cψ

dm
e ψ (u) :=

1
d(σk ∗ ψ)(u)
cψ cosh(u/2)

on (0, ∞),

R
and let mψ be its pushforward onto (0, 1] under ν = e−u . Set e
kψ (x) := (0,1] kνext (x) dmψ (ν) and
geψ (t) := et/2 e
kψ (et ). By construction, the symmetrized measure of m
e ψ is c−1 (σk ∗ ψ), which is
ψ

6


finite since σk (R) < ∞. Applying the same Fubini computation as in (a) shows that geψ ∈ L1 (R)
is continuous and satisfies
c
ge
ψ (s) =

π
−1
b = c−1\
c−1 σ\
bk (s) ψ(s)
k ∗ ψ(s) = cψ g
ψ (gk ∗ ψ)(s),
cosh(πs) ψ

s ∈ R.

1
Since c−1
eψ (t) = c−1
ψ (gk ∗ψ) is also continuous and in L (R), Fourier uniqueness gives g
ψ (gk ∗ψ)(t) for
−1
e
e
all t ∈ R, i.e., kψ = kψ . Evaluating at x = 1 (t = 0) yields mψ ((0, 1]) = kψ (1) = c (gk ∗ ψ)(0) = 1,
ψ

b
so mψ is a probability measure and kψ ∈ K. Moreover, kψ =
̸ k: if kψ = k, then gbk (s)(c−1
ψ ψ(s)−1) =
b = cψ on (−δ, δ) where gbk (s) > 0, which contradicts ψ(0)
b
0 for all s ∈ R, forcing ψ(s)
= 1 ̸= cψ .

Finally, let ε satisfy (9) and define k± := (1 ∓ ε)k ± εkψ . Since cψ ∈ (0, 1), we have
c
ε ≤ 1+cψ ψ < 12 < 1. The signed symmetrized measures σk± := (1 ∓ ε)σk ± εc−1
ψ (σk ∗ ψ) satisfy:
σk+ = (1 − ε)σk + εc−1
ψ (σk ∗ ψ) ≥ (1 − ε)σk ≥ 0,

−1
σk− = (1 + ε)σk − εc−1
ψ (σk ∗ ψ) ≥ 1 + ε − εCcψ σk ≥ 0,
c

ψ
the last inequality holding because ε ≤ C−c
. Hence the corresponding Löwner measures
ψ
m± = (1 ∓ ε)m ± εmψ are nonnegative with total mass (1 ∓ ε) ± ε = 1, so k± ∈ K. On the Fourier
b ∈ [−1, 1] for all s ∈ R, so
side, because ψ is an even probability measure, ψ(s)


b
gbk+ (s) = gbk (s) 1 − ε + εc−1
bk (s) 1 − ε(1 + c−1
ψ ψ(s) ≥ g
ψ ) ≥ 0,


b
gbk− (s) = gbk (s) 1 + ε − εc−1
bk (s) 1 + ε − εc−1
≥ 0,
ψ ψ(s) ≥ g
ψ

c

c

since ε ≤ 1+cψ ψ < 1−cψ ψ . By part (a), k± ∈ K+ . Clearly 12 (k+ +k− ) = k and k+ −k− = 2ε(kψ −k) ̸=
0.
Part (c). By part (b), for each α ∈ I there exists εα > 0 such that k ± εα (kψα − k) ∈ K+ , so
k
P±r εα (kψα − k) ∈ faceK+ (k) and hence kψα − k lies in the linear span of faceK+ (k) − k. Suppose
t/2 ,
j=1 βj (kψαj − k) = 0 for distinct α1 , . . . , αr ∈ I and scalars βj ∈ R. Multiplying by e
t
substituting x = e , and taking the Fourier transform gives
gbk (s)

r
X
j=1


b
βj c−1
ψα ψαj (s) − 1 = 0,
j

s ∈ R.

Restricting to the nonempty open interval (−δ, δ) on which gbk (s) > 0 gives


r
r
X
X

b

βj c−1
βj  · 1 = 0,
s ∈ (−δ, δ).
ψα ψαj (s) −
j=1

j

j=1

By the assumed linear independence of {1} ∪ {ψbα }α∈I on (−δ, δ), every coefficient βj c−1
ψα = 0,
j

hence βj = 0 for all j. Therefore {kψα − k}α∈I is linearly independent, so dim faceK+ (k) ≥ |I|.
Next we record the exact Stieltjes-inversion formula for the density of σk , which makes
computing σk effortless for every analytic function k ∈ K.
Lemma 2.2 (Logarithmic Stieltjes Inversion for σk ). Let k ∈ K extend analytically to C \ (−∞, 0].
Suppose that − Im k(−ν +iη) converges locally uniformly on (0, 1) as η ↓ 0 to a continuous function
v : (0, 1) → [0, ∞), and that limη↓0 η Im k(−ν0 + iη) = 0 for ν0 ∈ {0, 1}. Then m({0}) = m({1}) =
0, m is absolutely continuous on (0, 1) with zero singular part, and σk is absolutely continuous on
R with even Lebesgue density
Fk (u) =

 e−|u|/2

e−|u|/2
v e−|u| =
lim − Im k(−e−|u| + iη) ,
η↓0
π
π
7

u ∈ R \ {0}.

(18)


R
1
Proof. From (1), write k(z) = [0,1] 1+ν
2 z+ν dm(ν) + h(z) for z ∈ C \ (−∞, 0], where h(z) :=
R
R
η2
1+ν 1
1+ν
+
[0,1] 2 1+νz dm(ν). At z = iη (η ∈ (0, 1]), multiplying − Im k(iη) by η gives [0,1] 2
ν 2 +η 2
νη 2 
1
dm(ν), whose integrand is bounded by 2 and converges pointwise to 2 1{ν=0} ; dominated
1+ν 2 η 2
convergence yields limη↓0 (−η Im k(iη)) = 12 m({0}), so m({0}) = 0. Similarly, at z = −1 +

R
η2
νη 2
iη (η ∈ (0, 1]), −η Im k(−1 + iη) = [0,1] 1+ν
+
dm(ν), whose integrand
2
2
2
2
2
2
(ν−1) +η
(1−ν) +ν η
is bounded by 3 on [0, 1] and converges pointwise to 21{ν=1} ; dominated convergence yields
limη↓0 (−η Im k(−1 + iη)) = 2m({1}), so m({1}) = 0.
Now let ϕ ∈ Cc (0, 1) be any continuous compactly supported test function (extended by 0
η
outside (0, 1)), and let Pη (x) := π1 x2 +η
2 be the Poisson kernel. Because 1 + νz ̸= 0 for all ν ∈ [0, 1]
and z in a neighborhood of − supp(ϕ) ⊂ (−1, 0), h is holomorphic on a neighborhood of − supp(ϕ)
and real on (−1, 0), so − Im h(−ν + iη) → 0 uniformly on supp(ϕ) as η ↓ 0. By Fubini’s theorem,
for every η > 0,
Z
Z
Z


1+ν
1 1
1 1
dm(ν) +
(Pη ∗ ϕ)(ν)
ϕ(ν) − Im k(−ν + iη) dν =
ϕ(ν) − Im h(−ν + iη) dν.
π 0
2
π 0
[0,1]
R1
As η ↓ 0, the left-hand side converges to π1 0 ϕ(ν)v(ν) dν by uniform convergence on supp(ϕ), the
second term on the right-hand side vanishes, and Pη ∗ϕ → ϕ uniformly on [0, 1] with |Pη ∗ϕ| ≤ ∥ϕ∥∞ ,
R
R
1 1
so dominated convergence gives (0,1) ϕ(ν) 1+ν
2 dm(ν) = π 0 ϕ(ν)v(ν) dν. By Riesz representation
2
uniqueness on (0, 1), m is absolutely continuous on (0, 1) with density dm
dν (ν) = π(1+ν) v(ν) and
zero singular component. Substituting ν = e−u (u > 0, |dν| = e−u du) and multiplying by
u/2 (1+e−u )

cosh(u/2) = e

2

gives

u
2e−u
e−u/2
−u
Fk (u) = cosh
·
v(e
)
=
v(e−u ).
2
π(1 + e−u )
π
Since Fk is even by (6) and m({0}) = m({1}) = 0, this yields (18).

3

Refutation of HKPR Conjecture 1: BKM and the WYD Family

We now prove Theorem 1.2 with completely elementary closed-form calculations.
Proof of Theorem 1.2. We first construct the explicit decomposition of k1WYD (x) = (log x)/(x − 1),
extended continuously at x = 1 by k1WYD (1) = 1.
StepR 1: Exact Löwner and Fourier formulas for k1WYD . For x > 0, the elementary integral
∞
log x
ds
−1 on (1, ∞) into
x−1 = 0 (x+s)(1+s) splits at s = 1 via s 7→ s
k1WYD (x) =

Z 1
0

1
1
+
x+ν
1 + νx


dν
=
1+ν

Z 1

kνext (x)

0

2
dν.
(1 + ν)2

2
Hence the Löwner measure of k1WYD is dm(ν) = (1+ν)
2 dν on (0, 1] (with m({0}) = 0; cf. [4,
−u

2e
du
Theorem 2.5]). Under u = − log ν, dm(u)
e
= (1+e
on (0, ∞), so (6) gives
−u )2 du =
2 cosh2 (u/2)

dσBKM (u) = FBKM (u) du =
R∞

du
,
2 cosh(u/2)

u ∈ R.

du
t
t/2 k WYD (et ) =
1
−∞ 2 cosh(u/2) = π < ∞ and gBKM (t) = e
2 sinh(t/2) .
2
π
and Theorem 1.1(a), σ
bBKM (s) = cosh(πs)
and gbBKM (s) = coshπ2 (πs) > 0 for all s ∈ R.

Notice σBKM (R) =

8

(19)
By (17)


Step 2: Exact two-point shift convolution. Fix λ > 1 and set γ := log λ > 0. Let ψγ :=
1
b
2 (δγ +δ−γ ), an even probability measure on R with ψγ ̸= δ0 and Fourier transform ψγ (s) = cos(γs).
For every u ∈ R, the convolution density of σBKM ∗ ψγ is
(FBKM ∗ ψγ )(u) =

1
4


1
1
+
cosh((u − γ)/2) cosh((u + γ)/2)


.

Writing x = u/2 and y = γ/2, the hyperbolic identities cosh(x + y) + cosh(x − y) = 2 cosh x cosh y
and cosh(x − y) cosh(x + y) = cosh2 x + sinh2 y yield the exact pointwise ratio


(FBKM ∗ ψγ )(u)
1
cosh(u/2)
1
=
+
FBKM (u)
2
cosh((u − γ)/2) cosh((u + γ)/2)
(20)
γ 
cosh2 (u/2)
=
.
cosh
2
cosh2 (u/2) + sinh2 (γ/2)
Consequently, for every u ∈ R,
γ 
(FBKM ∗ ψγ )(u)
1
≤
< cosh
,
cosh(γ/2)
FBKM (u)
2
so σBKM ∗ ψγ ≤ Cγ σBKM with the sharp constant Cγ := cosh(γ/2).
Next compute cψγ and kψγ from (8):
√
Z
γ
λ log λ
cγ :=
gBKM (τ ) dψγ (τ ) = gBKM (γ) =
=
.
2
sinh(γ/2)
λ
−1
R
For x = et > 0, we have
√
λ log(λx)
t+γ
,
=
e
gBKM (t + γ) = γ/2 t
−γ/2
λx − 1
e e −e
√
t−γ
λ log(x/λ)
e−t/2 gBKM (t − γ) = −γ/2 t
=
.
γ/2
x−λ
e
e −e
√
Averaging the two terms and dividing by cγ = λ(log λ)/(λ − 1) gives precisely kψγ (x) = hλ (x) in
(10). Applying Theorem 1.1(b) with C = Cγ = cosh(γ/2) proves that for every 0 < ε ≤ εBKM
max (γ)
(λ,ε)
WYD
+
WYD
in (11), k± = (1 ∓ ε)k1
± εhλ are distinct elements of K with midpoint k1
.
Step 3: Concrete rational-parameter witness λ = 4, ε = 1/3. At λ = 4 (γ = 2 log 2), we
√
2+1/2
4 log 2
5
have λ = 2, Clog 4 = cosh(log
the elementary bound
P2) = 2 1 = 4 , and1 clog14 = 13 . Using
693
842
log 2 > 1000 (indeed log 2 = 2 j≥0 (2j+1)32j+1 > 2( 3 + 81 + 1215 ) = 1215 > 0.693004), we obtain
−t/2

693
924
clog 4 > 34 · 1000
= 1000
. For ε = 13 , this implies


1
3
1000
212
−1
1 − ε 1 + clog 4 > 1 −
1+
=
>
> 0,
3
924
693
10
5/4
4
5 1000
2446
1223
4
1+ε−ε
> −
·
=
=
> > 0.
clog 4
3 12 924
2772
1386
5
(4,1/3)

BKM
Thus 13 < εBKM
max (log 4) (with εmax (log 4) ∈ [0.480302487436, 0.480302487437]), and k±
are explicitly separated at x = 2:
(4,1/3)

k+

(4,1/3)

(2) ∈ [0.694240977516, 0.694240977517],

k−

∈ K+

(2) ∈ [0.692053383603, 0.692053383604].

Step 4: Extension to the full WYD family kpWYD (p ∈ [0, 1]) and infinite-dimensional faces.
p

(1−z )(1−z
1
For p ∈ (0, 1), recall from [1, Example 4.8] that kpWYD (z) = p(1−p)
(1−z)2
z = −ν + i0 (ν ∈ (0, 1)), (1 − z)2 = (1 + ν)2 > 0 and

(1 − z p )(1 − z 1−p ) = 1 − ν − ν p eiπp − ν 1−p eiπ(1−p) ,
9

1−p )

∈ K+ . Along


p

1−p

ν +ν
so − Im kpWYD (−ν + i0) = sin(πp)
p(1−p) (1+ν)2 (locally uniformly on (0, 1), with no poles at ν ∈ {0, 1}).
By Lemma 2.2 with ν = e−u ,

e−|u|/2 sin(πp) e−p|u| + e−(1−p)|u|
sin(πp) cosh (p − 12 )u
WYD
Fp
(u) =
=
·
·
·
,
u ∈ R, (21)
π
p(1 − p)
πp(1 − p) 2 cosh2 (u/2)
(1 + e−|u| )2
1
which converges smoothly to FBKM (u) = 2 cosh(u/2)
as p → 0+ or p → 1− . For every p ∈ [0, 1],
FpWYD is continuous, strictly positive on R, and satisfies

FpWYD (u) ∼ Ap e−βp |u|

(|u| → ∞),

βp :=

1
1
+ min(p, 1 − p) ≥ > 0,
2
2

sin(πp)
with Ap > 0 (Ap = πp(1−p)
for p ∈ (0, 1) \ { 12 }, A1/2 = π8 , A0 = A1 = 1). Hence σkpWYD (R) < ∞,
and for every γ > 0 there exists C(p, γ) < ∞ such that (FpWYD ∗ ψγ )(u) ≤ C(p, γ)FpWYD (u) for all
u ∈ R (proved generally in Lemma 5.1 below). Since the uncountable family {1} ∪ {cos(γs)}γ>0 is
linearly independent on every nonempty open interval (−δ, δ) (by real analyticity of entire functions
and distinctness of complex exponentials {e±iγs }), Theorem 1.1(c) implies dim faceK+ (kpWYD ) = ∞
for every p ∈ [0, 1].

4

Refutation of HKPR Conjecture 2: Dual Stolarsky Function
St
b
k−2

We now prove Theorem 1.3. Unlike k1WYD , the density FSt (u) has an integrable |u|−1/3 singularity
at u = 0, so a discrete two-point shift ψγ would create a singularity at u = ±γ where FSt is finite.
Replacing the two-point shift by a boxcar average ψa removes the unbounded singularity at the
origin while preserving bounded Fourier multipliers |ψba (s)| = | sin(as)/(as)| ≤ 1.
St (z) = 21/3 z −1/3 (1 +
Proof of Theorem 1.3. Step 1: Exact Stieltjes density FSt . The function b
k−2
−1/3
z)
is analytic on C \ (−∞, 0] and real positive on (0, ∞), where the principal branches of z −1/3
and (1 + z)−1/3 are taken on C \ (−∞, 0] and C \ (−∞, −1], respectively. For z = −ν + iη with
ν ∈ (0, 1) and η ↓ 0, we have z → νeiπ and 1 + z → 1 − ν > 0, so
St
lim b
k−2
(−ν + iη) = 21/3 ν −1/3 (1 − ν)−1/3 e−iπ/3 .
η↓0

√

St (−ν + i0) = 21/3 3 ν(1 − ν) −1/3 locally uniformly on (0, 1). Because |b
St (z)| =
Thus − Im b
k−2
k−2
2
St (−ν + iη) = 0 for
O(|z|−1/3 ) as z → 0 and O(|1 + z|−1/3 ) as z → −1, we have limη↓0 η Im b
k−2
0
−u
ν0 ∈ {0, 1}, so m({0}) = m({1}) = 0. Substituting ν = e (u > 0) into Lemma 2.2 gives
!−1/3 √
√
√
−1/3
e−u/2 1/3 3 u/3
3 eu/2 − e−u/2
3
−u −1/3
FSt (u) =
·2
· e (1 − e )
=
=
sinh(u/2)
.
π
2
2π
2
2π

Extending evenly to R \ {0} yields (12) (equivalently recovering the γ = 13 representing measure
√

of Hansen’s increasing bridge in [4, Theorem 2.5]). Since FSt (u) ∼ 2π3 (|u|/2)−1/3 as u → 0
√

1/3

2
and FSt (u) ∼ 32π
e−|u|/6 as |u| → ∞, we have FSt ∈ L1 (R), so σSt (R) < ∞. Moreover,
−1/3
gSt (t) = et/2 b
k St (et ) = cosh(t/2)
is positive definite [1, Example 4.9] (explicitly gbSt (s) =
−2
21/3
1
2 > 0).
+
is)|
|Γ(
6
Γ(1/3)

Step 2: Elementary four-line uniform bound for the boxcar ratio. Fix a > 0 and let ψa (dv) =
1
2a 1[−a,a] (v) dv. Since FSt is even, it suffices to bound the ratio

Ra (u) :=

1/3 1
(FSt ∗ ψa )(u)
= sinh(u/2)
·
FSt (u)
2a

for all u > 0. We split into two regimes:
10

Z u+a

dv

u−a

1/3
sinh(|v|/2)


 Regime 0 < u ≤ 2a: The integrand v 7→ (sinh(|v|/2))−1/3 is even and strictly decreasing on
(0, ∞), so shifting an interval of length 2a away from the origin cannot increase its integral:
Z u+a
Z a
Z a
dv
dv
dv
1/3 ≤
1/3 = 2
1/3 .
u−a
−a sinh(|v|/2)
0
sinh(|v|/2)
sinh(v/2)

Using sinh(v/2) ≥ v/2 for all v ≥ 0, we obtain
1
2a

Z u+a

dv

1
1/3 ≤ a
sinh(|v|/2)

u−a

 
Z a  1/3
2
21/3 3 2/3 3 2 1/3
dv =
· a =
.
v
a
2
2 a
0

Since u ≤ 2a implies sinh(u/2) ≤ sinh a, multiplying gives
3
Ra (u) ≤
2


2 sinh a
a

1/3
0 < u ≤ 2a.

,

 Regime u ≥ 2a: For every v ∈ [u − a, u + a], we have v ≥ u − a ≥ a > 0, and therefore

1
ea/2
1 − e−u
sinh(u/2)
a/2
≤
e
≤
.
= e(u−v)/2
sinh(v/2)
1 − e−v
1 − e−a
1 − e−(u−a)
Taking cube roots and averaging over v ∈ [u − a, u + a] gives
ea/2
1 − e−a

Ra (u) ≤

!1/3
u ≥ 2a.

,

Combining both regimes proves σSt ∗ ψa ≤ M (a) σSt with M (a) given by (13).
Step 3: Concrete rational witness a = 1, ε = 1/3. At a = 1, standard Taylor bounds give
sinh 1 < 1.175201193644 < 32
27 and hence


3
(2 sinh 1)1/3
2

3
=

27
27 32
sinh 1 <
·
= 8 = 23 ,
4
4 27
1/2

−1 > 3 (more sharply, e
while the elementary Taylor bounds e1/2 < 33
<
20 and 1 − e
5
1−e−1
1/2

e
11
3
2.608238646368) give 1−e
−1 < 4 < 8 = 2 . Thus M (1) < 2, so σSt ∗ ψ1 ≤ 2 σSt . For the
R
R1
1
normalization constant c1 = 12 −1 (cosh(t/2))−1/3 dt = 0 (cosh(t/2))−1/3 dt, monotonicity of cosh

20 3
on [0, 1/2] and the Taylor bound cosh(1/2) < 1.127625965207 < 8000
=
yield
6859
19

c1 > (cosh(1/2))−1/3 >

19
.
20

Applying Theorem 1.1(b) with C = 2 and ε = 31 , both margins are strictly positive:


1
1
1
20
6
1 1 2
4 40
12
1−
1+
>1−
1+
=
> 0,
1+ − ·
> −
=
> 0.
3
c1
3
19
19
3 3 c1
3 57
19
St,1,1/3
St ± 1 k
+
bSt
Hence k±
= (1 ∓ 31 )b
k−2
3 ψ1 ∈ K are distinct and average to k−2 .
Step 4: Infinite-dimensional minimal face. For any distinct a1 , . . . , ar > 0, the Fourier
sin(a s)
transforms ψbaj (s) = aj sj together with the constant function 1 are linearly independent on
P
sin(a s)
every nonempty open interval (−δ, δ): if β0 + rj=1 βj aj sj = 0 on (−δ, δ), then by analytic
P
β
continuation the identity holds for all s ∈ R; multiplying by s yields β0 s + rj=1 ajj sin(aj s) = 0
for all s ∈ R, which forces β0 = 0 (as s → ∞) and then β1 = · · · = βr = 0 (by linear independence
St ) = ∞.
of {sin(aj s)} for distinct aj > 0). Theorem 1.1(c) therefore gives dim faceK+ (b
k−2

11


5

Complete Classification Across All Five Classical HKPR Families

We first isolate a general exponential-tail corollary of Theorem 1.1 that simultaneously resolves
every smooth positive-density member of the five classical families in [1, Section 4.2].
Lemma 5.1 (Exponential-Tail Non-Extremality Criterion). Let k ∈ K+ have absolutely continuous
symmetrized Löwner measure dσk (u) = Fk (u) du on R such that Fk is continuous and strictly
positive on R and satisfies
lim eβ|u| Fk (u) = A ∈ (0, ∞)
|u|→∞

for some β > 0. Then σk (R) < ∞, and for every γ > 0 the two-point shift ψγ = 12 (δγ + δ−γ )
satisfies σk ∗ ψγ ≤ C(γ)σk for a finite constant C(γ). Consequently, k is not an extreme point of
K+ and dim faceK+ (k) = ∞.
Proof. Define h(u) := eβ|u| Fk (u) on R. Since h is continuous, strictly positive on R, and converges
to A > 0 as |u| → ∞, there exist constants 0 < m ≤ M < ∞ such that me−β|u| ≤ Fk (u) ≤ M e−β|u|
for all u ∈ R. In particular σk (R) ≤ 2M/β < ∞. For every γ > 0 and u ∈ R, the triangle inequality
|u ± γ| ≥ |u| − γ gives
Fk (u ± γ) ≤ M e−β(|u|−γ) =

M βγ
M βγ
e me−β|u| ≤
e Fk (u).
m
m

βγ
Averaging the two signs yields (Fk ∗ ψγ )(u) ≤ M
m e Fk (u) for all u ∈ R. Since {1} ∪ {cos(γs)}γ>0
is linearly independent on every nonempty open interval (−δ, δ), Theorem 1.1(b),(c) gives
dim faceK+ (k) = ∞.

Proof of Theorem 1.4. That k1ext (x) = 2/(1 + x) and x−1/2 are extreme points of K+ is already
established in [1, Sections 2.5 and 3.2] (k1ext is extreme in K ⊃ K+ , while gx−1/2 (t) ≡ 1 has
distributional Fourier transform 2πδ0 , which cannot be split into distinct nonnegative measures
of equal total mass 2π). The WYD family kpWYD (p ∈ [0, 1]) was already settled in Theorem 1.2,
St was settled in Theorem 1.3. It remains to handle the dual WYD family b
and b
k−2
kpWYD (p ∈
[−1, − 12 ] ∪ [ 32 , 2]) and to verify the hypotheses of Lemma 5.1 (using Lemma 2.2) for every nonendpoint parameter in each of the remaining families. In every Stieltjes-inversion case below, the
boundary limit − Im k(−ν + iη) → v(ν) converges locally uniformly on (0, 1), |k(z)| = O(|z|−1+δ )
as z → 0 (for some δ > 0), and k extends continuously along the upper bank to z = −1, so
limη↓0 η Im k(−ν0 + iη) = 0 for ν0 ∈ {0, 1} and Lemma 2.2 applies directly.
Family (i): Heinz kαH (x) = 2/(xα + x1−α ), α ∈ (0, 1) \ { 12 }. By symmetry α ↔ 1 − α, assume
α ∈ (0, 12 ). For z = −ν + i0 (ν ∈ (0, 1]), z α + z 1−α = ν α eiπα − ν 1−α e−iπα , whose squared modulus
ν 2α +ν 2−2α −2ν cos(2πα) = (ν α −ν 1−α )2 +4ν sin2 (πα) > 0 is strictly positive on (0, 1]. Lemma 2.2
gives

e−u/2 e−αu + e−(1−α)u
2 sin(πα)
H
,
u ≥ 0.
Fα (u) =
π
e−2αu + e−2(1−α)u − 2e−u cos(2πα)
1
Clearly FαH is continuous and strictly positive on R, with FαH (0) = π sin(πα)
> 0. Factoring
1

e−( 2 +α)u from the numerator and e−2αu from the denominator (using 0 < 2α < 1 < 2 − 2α) gives
FαH (u) =

2 sin(πα) −( 1 −α)u
1 + e−(1−2α)u
2 sin(πα) −( 1 −α)u
e 2
∼
e 2
−2(1−2α)u
−(1−2α)u
π
π
1+e
− 2e
cos(2πα)

as u → ∞. By symmetry α ↔ 1−α, for every α ∈ (0, 1)\{ 12 } the exact decay rate is β = | 12 −α| > 0,
so Lemma 5.1 applies.
Family (ii): Binomial kαB (x) = (2/(xα + 1))1/α , α ∈ (0, 1). Along z = −ν + i0 (ν ∈ (0, 1]),
1 + z α = 1 + ν α cos(πα) + iν α sin(πα) = R(ν)eiθ(ν) lies strictly in the upper half-plane (bounded
12


away from 0, since Im(1 + z α ) = ν α sin(πα) > 0 for ν > 0 and 1 + z α → 1 as ν → 0). Moreover,
0 < θ(ν) < πα for all ν ∈ (0, 1] (since 1 + ν α eiπα is a positive linear combination of 1 and eiπα ),
so 0 < θ(ν)/α < π and therefore sin(θ(ν)/α) > 0 everywhere on (0, 1]. Lemma 2.2 yields

1/α  −u 
2
e−u/2
θ(e )
B
,
u ≥ 0,
Fα (u) =
sin
−u
π
R(e )
α
iπα/2 , so θ(1)/α = π
which is continuous and strictly positive on R (at u = 0, 1 + eiπα = 2 cos( πα
2 )e
2
−1/α > 0). As u → ∞, R(e−u ) → 1 and θ(e−u ) ∼ sin(πα)e−αu , so
and FαB (0) = π1 (cos( πα
))
2
1/α

1

sin(πα) −( +α)u
with β = 12 + α > 0. Lemma 5.1 applies.
FαB (u) ∼ 2 πα
e 2
α xα−1 −1
1
WYD ,
Family (iii): Power-difference kαPD (x) = α−1
xα −1 , α ∈ ( 2 , 2). The case α = 1 is k1
already handled in Theorem 1.2. For α ∈ ( 12 , 2) \ {1} and z = −ν + i0 (ν ∈ (0, 1]), we have
z α − 1 = ν α eiπα − 1 and z α−1 − 1 = −ν α−1 eiπα − 1. Since cos(πα) < 1 for α ∈ ( 12 , 2), the
denominator |z α − 1|2 = ν 2α − 2ν α cos(πα) + 1 is strictly positive on [0, 1]. Direct expansion gives

− Im kαPD (−ν + i0) =

α sin(πα)
ν α−1 (1 + ν)
.
1 − α ν 2α − 2ν α cos(πα) + 1

1
Because sin(πα)
1−α > 0 for all α ∈ ( 2 , 2) \ {1}, Lemma 2.2 yields
1

e−(α− 2 )u (1 + e−u )
,
π(1 − α) e−2αu − 2e−αu cos(πα) + 1

α sin(πα)
FαPD (u) =

u ≥ 0,
1

sin(πα) −(α− )u
2
which is continuous and strictly positive on R with FαPD (u) ∼ απ(1−α)
as u → ∞
e
1
(β = α − 2 > 0). Lemma 5.1 applies.
(1−x)2
1
3
Family (iv-b): Dual WYD b
k WYD (x) = p(1 − p)
1−p
p , p ∈ [−1, − ] ∪ [ , 2]. By the
p

(x−x

2

)(x−x )

2

WYD = b
symmetry b
k1−p
kpWYD , it suffices to consider p = 1 + q with q ∈ [ 21 , 1], where
WYD
b
k1+q
(x) = q(1 + q)xq−1

(1 − x)2
.
(1 − x1+q )(1 − xq )

k2WYD (x) = 2/(1 + x) = k1ext (x) is the universal lower
At q = 1 (p = 2, equivalently p = −1), b
√
√
1
3
endpoint. At q = 2 (p = 2 , equivalently p = − 12 ), factoring 1 − x = (1 − x)(1 + x) and
√
√
1 − x3/2 = (1 − x)(1 + x + x) gives the exact convex decomposition in K+ :
√
3 −1/2 (1 + x)2
1
3
1 PD
3
3
WYD
b
√
√
k3/2 (x) = x
(x).
= x−1/2 + ·
= x−1/2 + k3/2
4
4
4 1+ x+x
4
4
1+ x+x
PD are distinct elements of K+ , b
WYD is non-extreme; moreover, any midpoint
Since x−1/2 and k3/2
k3/2

k WYD = 1 ( 3 x−1/2 + 1 h+ ) + ( 3 x−1/2 + 1 h− ) ,
decomposition k PD = 1 (h+ + h− ) in K+ lifts to b
3/2

2

2

3/2

4

4

4

4

WYD ) ⊇ 3 x−1/2 + 1 face
PD
so faceK+ (b
k3/2
K+ (k3/2 ), which has infinite dimension by Family (iii).
4
4
Finally, for q ∈ ( 12 , 1) and z = −ν + i0 (ν ∈ (0, 1]), we have z q−1 = −ν q−1 eiπq , 1 − z 1+q =
1 + ν 1+q eiπq , and 1 − z q = 1 − ν q eiπq . Since sin(πq) > 0, neither denominator vanishes on
WYD (z)| = O(|z|q−1 ) as z → 0 with q − 1 ∈ (− 1 , 0). Expanding the numerator of
[0, 1], and |b
k1+q
2

− Im −eiπq (1 + ν 1+q e−iπq )(1 − ν q e−iπq ) = sin(πq)(1 + ν 1+2q ) and applying Lemma 2.2 gives

π

−(q− 21 )u

(1 + e−u )2 (1 + e−(1+2q)u )
,
|1 + e−(1+q)u eiπq |2 |1 − e−qu eiπq |2

q(1 + q) sin(πq) e
\
WYD
F1+q
(u) =

u ≥ 0.

WYD (0) = 2q(1+q) > 0), and satisfies
This density is continuous and strictly positive on R (with F1+q
π sin(πq)
\
q(1+q) sin(πq) −(q− 1 )u
1
3
WYD
2
F1+q (u) ∼
e
as u → ∞ (β = q − 2 = p − 2 > 0). By Lemma 5.1, every b
kpWYD
π
(p ∈ (−1, − 1 ) ∪ ( 3 , 2)) is non-extreme with dim faceK+ (b
k WYD ) = ∞.
\

2

p

2

13


xα −1 1/(1−α)
, α ∈ (−1, 2). The case α = 0 is k1WYD
α(x−1)
log z
(Theorem 1.2). For α = 1 (the identric mean reciprocal k1St (z) = e exp( z1−z
)), at z = −ν + i0 we
−ν(log ν+iπ)
z log z
have 1−z =
, hence
1+ν
Family (v-a): Stolarsky kαSt (x) =

F1St (u) =

 


e1−u/2
πe−u
ue−u
sin
,
exp
π
1 + e−u
1 + e−u

u ≥ 0.

−u

e
1
St
St
Since 0 < 1+e
−u ≤ 2 for all u ≥ 0, F1 is continuous and strictly positive on R (F1 (0) = e/π > 0),
3

with F1St (u) ∼ e e− 2 u as u → ∞ (β = 32 > 0).
1−z α
For α ∈ (−1, 2) \ {0, 1}, write w(z) := α(1−z)
. On z = reiϕ with r ∈ (0, 1] and ϕ ∈ [0, π], we
have Re(1 − z) = 1 − r cos ϕ > 0 (except z = 1 where w(1) = 1), and at ϕ = π (z = −ν + i0,
ν = e−u ∈ (0, 1]) we obtain
w(−ν + i0) =

1 − ν α eiπα
= Rα (ν)eiθα (ν) ,
α(1 + ν)

where θα (ν) ∈ (−π, π) is the continuous argument along ϕ ∈ [0, π] starting from θ = 0 at ϕ = 0.
Note that w(−ν + i0) ̸= 0 for all ν ∈ (0, 1] (as α ∈
/ 2Z). We check the three subintervals:
−γ

−γ −iπγ

sin(πγ)
e
−1
 If α ∈ (−1, 0), set γ := −α ∈ (0, 1). Then w(−ν+i0) = ν γ(1+ν)
has Im w = − ν γ(1+ν)
<
π
0 for all ν ∈ (0, 1], so θα (ν) ∈ (−π, 0) with θα (1) = − 2 (1 + γ) and limν→0+ θα (ν) = −πγ.
α (ν)
α (ν)
π
Since 1 − α = 1 + γ > 1, we have θ1−α
) > 0 strictly
∈ (− 1+γ
, 0) ⊂ (−π, 0), so − sin( θ1−α
on (0, 1]. As u → ∞, Rα (e−u ) ∼ γ −1 eγu , giving

γ
FαSt (u) ∼

1
− 1+γ

π


πγ
− 1−γ u
sin
e 2(1+γ) ,
1+γ

β=

1+α
> 0.
2(1 − α)
α

α

ν sin(πα)
sin(πα)
 If α ∈ (0, 1), then Im w(−ν + i0) = − ν α(1+ν)
< 0, and tan(−θα (ν)) = 1−ν
α cos(πα)
α ∈ (0, 1]. Hence −θ (ν) increases
has positive derivative (1−νsin(πα)
α
α cos(πα))2 > 0 in r = ν
α (ν)
monotonically from 0 (at ν = 0) to −θα (1) = π2 (1 − α) (at ν = 1). Thus − π2 ≤ θ1−α
<0
α (ν)
for all ν ∈ (0, 1], so − sin( θ1−α
) ∈ (0, 1] strictly on (0, 1] (equals 1 at u = 0). As u → ∞,
Rα (e−u ) → α−1 and −θα (e−u ) ∼ sin(πα)e−αu , giving

α
FαSt (u) ∼

1
− 1−α

sin(πα) −( 1 +α)u
e 2
,
π(1 − α)

β=

1
+ α > 0.
2

α

sin(πα))
> 0. Along ϕ ∈ [0, π],
 If α ∈ (1, 2), then sin(πα) < 0, so Im w(−ν + i0) = ν (−
α(1+ν)

1 − ν α eiαϕ crosses the positive real axis at ϕ = π/α (value 1 + ν α > 0) and ends in the
α (− sin(πα))
upper half-plane, so the continuous argument θα (ν) ∈ (0, π) satisfies tan θα (ν) = ν1−ν
α cos(πα) ,
which is strictly increasing in r = ν α ∈ (0, 1] with maximum θα (1) = π2 (α − 1) at ν = 1.
α (ν)
α (ν)
Since 1 − α < 0, we again obtain − π2 ≤ θ1−α
< 0 for all ν ∈ (0, 1], so − sin( θ1−α
) ∈ (0, 1]
strictly on (0, 1], and as u → ∞,
α
FαSt (u) ∼

1
− 1−α

(− sin(πα)) −( 1 +α)u
e 2
,
π(α − 1)

β=

1
+ α > 0.
2

In all subcases, FαSt satisfies Lemma 5.1.
1−α −x 1/(α−1)
Family (v-b): Dual Stolarsky b
kαSt (x) = xα(1−x)
, α ∈ (−2, −1). Write b := −α ∈ (1, 2),

1/(b+1)
b(1−z)
so b
k St (z) =
. Along z = νeiϕ (ν ∈ (0, 1], ϕ ∈ [0, π]), arg(z) increases to π, arg(1−z)
b
−b

z(1−z )

14


returns to 0, and 1 − z b crosses the positive real axis at ϕ = π/b before ending at 1 − ν b eiπb
in the open upper half-plane (since sin(πb) < 0 for b ∈ (1, 2)), never vanishing on [0, 1]. Thus
θb (ν) := arg(1−ν b eiπb ) ∈ (0, π) (strictly bounded away from π since b < 2), and the total argument
π
2π
b (ν)
of z(1 − z b ) is π + θb (ν) ∈ (π, 2π). Since b + 1 ∈ (2, 3), we have π+θ
) ⊂ (0, π)
∈ ( b+1
, b+1
b+1
strictly on (0, 1], so Lemma 2.2 yields
e−u/2
b
St
F−b
(u) =
π


b(1 + e−u )
e−u |1 − e−bu eiπb |

 1

b+1


π + θb (e−u )
,
sin
b+1

u ≥ 0.

This function is continuous and strictly positive on R, and as u → ∞ we have θb (e−u ) → 0, so
1


b b+1
b
St
F−b
(u) ∼
sin
π

π
b+1


b−1
− 2(b+1)
u

e

,

β=

−α − 1
> 0.
2(1 − α)

By Lemma 5.1, every b
kαSt (α ∈ (−2, −1)) is non-extreme with dim faceK+ (b
kαSt ) = ∞. The
statement for F − follows immediately from the affine isomorphism k ↔ xk(x) between K+ and
F − [1, Section 2.5].

Table 1: Complete extreme-point classification and exact Löwner-density decay rates β (Fk (u) ≍
e−β|u| as |u| → ∞) across all five classical families of Hiai, Kosaki, Petz, and Ruskai [1, Section 4.2].
Family in K+

Non-endpoint range

Asymptotic decay rate β

Extreme points in family

Heinz kαH

α ∈ (0, 1) \ { 12 }

| 12 − α|
1
2 +α
α − 21
1
2 + min(p, 1 − p)
|p − 12 | − 1 (p ̸= − 12 , 23 )†
1+α
2(1−α)
1
2 +α
−α−1
2(1−α)

α ∈ {0, 21 , 1} (k1ext , x−1/2 )
α ∈ {0, 1} (x−1/2 , k1ext )
α ∈ { 12 , 2} (x−1/2 , k1ext )
None (incl. BKM p = 0, 1)
p ∈ {−1, 2} (k1ext )
α ∈ {−1, 2} (x−1/2 , k1ext )
(same family)
α = −1 (x−1/2 ; not α = −2)

Binomial kαB
Power-Diff. kαPD
WYD kpWYD
Dual WYD b
kpWYD
St
Stolarsky kα
Stolarsky kαSt
Dual Stol. b
kαSt
†

6

α ∈ (0, 1)
α ∈ ( 21 , 2)
p ∈ [0, 1] (all)
p ∈ (−1, − 12 ] ∪ [ 32 , 2)
α ∈ (−1, 0)
α ∈ [0, 2)
α ∈ [−2, −1)

WYD
PD
At p ∈ {− 12 , 23 }, b
k3/2
= 34 x−1/2 + 14 k3/2
decomposes directly in K+ with dim faceK+ = ∞.

All-Order Multi-Atom Extreme-Point Families of K+

We now prove Theorem 1.5, showing that finitely supported Löwner measures paired with maximalmultiplicity boundary zeros of σ
bk produce rich new extreme-point families of K+ at every order
D ≥ 1.
Lemma
6.1 (Strict Positivity Preservation for Cosine-Polynomial Products). Let A(θ) =
Pp
with an > 0 for all 0 ≤ n ≤ p, and let β0 , β1 > 0.
n=0 an cos(nθ) (p ≥ 0) be a cosine polynomial
P
Then the product A(θ)(β0 + β1 cos θ) = p+1
d
n=0 n cos(nθ) has dn > 0 for all 0 ≤ n ≤ p + 1.
Proof. Using cos(0) cos θ = cos θ and cos(nθ) cos θ = 12 cos((n − 1)θ) + 12 cos((n + 1)θ) for n ≥ 1,
with the zero-padding convention an := 0 for n > p, the coefficients d0 , . . . , dp+1 are explicitly:
d0 = β0 a0 + 12 β1 a1 ,
d1 = β0 a1 + β1 a0 + 12 β1 a2 ,
dn = β0 an + 21 β1 an−1 + 12 β1 an+1
dp+1 = β1 a0 if p = 0,

(2 ≤ n ≤ p),

and 12 β1 ap if p ≥ 1.

Since β0 , β1 > 0 and an > 0 for all 0 ≤ n ≤ p, every summand is nonnegative and at least one
summand in each dn (0 ≤ n ≤ p + 1) is strictly positive.
15


Qs
µ0
µi be a
Lemma 6.2 (Domination Divisibility
on
[−1,
1]).
Let
Q(x)
=
(x
+
1)
i=1 (x − ρi )
Ps
real polynomial of degree D = µ0 + i=1 µi with distinct roots ρ1 , . . . , ρs ∈ (−1, 1) (and µ0 ≥ 0,
µi ≥ 1). If R ∈ R[x] has deg R ≤ D and satisfies 0 ≤ R(x) ≤ 2Q(x) for all x ∈ [−1, 1], then
R(x) = λQ(x) for some constant λ ∈ [0, 2].
P
k
Proof. Let ρ ∈ [−1, 1] be any root of Q of multiplicity µ ≥ 1, and expand R(x) = D
k=0 bk (x − ρ) .
µ
Since Q(x) = O(|x − ρ| ) as x → ρ, the inequality 0 ≤ R(x) ≤ 2Q(x) on [−1, 1] forces |R(x)|/|x −
ρ|k → 0 as x → ρ inside [−1, 1] for every 0 ≤ k ≤ µ − 1. By induction on k = 0, 1, . . . , µ − 1, we
obtain b0 = b1 = · · · = bµ−1 = 0, so (x − ρ)µ divides R(x) in R[x]. Because the linear factors
(x + 1) and (x − ρi ) are pairwise coprime, Q(x) divides R(x). Since deg R ≤ D = deg Q, the
quotient R/Q is a constant λ ∈ R; evaluating at any point x0 ∈ (−1, 1) with Q(x0 ) > 0 yields
λ ∈ [0, 2].
Proof of Theorem
Since each rj ∈ [−1, 0), we have −rj > 0, so PD,r (θ) = (1 +
Q 1.5. Part (a).
2 is a product of D linear factors of the form β + β cos θ with
cos θ)D mod 2 m
(−r
+
cos
θ)
j
0
1
j=1
β0 > 0 and β1 = 1 > 0. Starting from A0 (θ) ≡ 1 (a0 = 1 > 0) and applying Lemma 6.1 inductively
D times shows that c0 , c1 , . . . , cD > 0.
Part (b). Because cn > 0 and cosh(nα/2) ≥ 1, all weights pn = wn /Z are strictly positive
and sum to 1, so k := kD,ν,r ∈ K with exact Löwner support {1, ν, . . . , ν D }. By Lemma 2.1 and
linearity, for every s ∈ R,
D

 nα 
X
2π
2π
cos(nαs) =
gbk (s) =
pn cosh
PD,r (αs) ≥ 0.
cosh(πs)
2
Z cosh(πs)

(22)

n=0

By Theorem 1.1(a), k ∈ K+ .
To prove extremality, suppose k = 12 (k+ + k− ) with k± ∈ K+ , and let m± denote the unique
Löwner probability measures of k± on [0, 1]. By uniqueness in (1) (the Bauer simplex property
of K [1, Section 2.5]), m = 12 (m+ + m− ), so supp(m± ) ⊆ supp(m) = {1, ν, . . . , ν D }. Thus
P
PD
± ext
±
±
+
−
k± (x) = D
n=0 pn kν n (x) with pn ≥ 0,
n=0 pn = 1, and pn + pn = 2pn . Define the cosine
polynomials
D
 nα 
X
P± (θ) := Z
p±
cos(nθ).
n cosh
2
n=0

By Lemma 2.1 and Theorem 1.1(a), k± ∈ K+ implies P± (αs) ≥ 0 for all s ∈ R, hence P± (θ) ≥ 0
for all θ ∈ R, and P+ (θ) + P− (θ) = 2PD,r (θ). Rewriting cos(nθ) = Tn (cos θ) via Chebyshev
polynomials gives real polynomials QQ
± (x) of degree at most D satisfying 0 ≤ Q± (x) ≤ 2Q(x) on
2
[−1, 1], where Q(x) := (x + 1)D mod 2 m
j=1 (x − rj ) has degree D and all roots in [−1, 0) ⊂ [−1, 1].
By Lemma 6.2, Q± (x) = λ± Q(x) for constants λ± ≥ 0, so P± (θ) = λ± PD,r (θ) identically. By
D , we obtain p± = λ p for every 0 ≤ n ≤ D. Summing over
linear independence of {cos(nθ)}
± n
n
n=0 P
PD
D
n = 0, . . . , D gives 1 = n=0 p±
n = λ±
n=0 pn = λ± , so λ+ = λ− = 1 and k+ = k− = k. Hence
kD,ν,r is an extreme point of K+ .
Part (c). By uniqueness of the Löwner measure m, the support supp(m) = {1, ν, . . . , ν D }
has exact cardinality D + 1 (since pn > 0 for all 0 ≤ n ≤ D), which uniquely determines D
and ν (the second largest point of supp(m)). The coefficients cn = Zpn cosh(nα/2) are then
determined upQto the positive scalar Z, uniquely determining the monic polynomial Q(x) =
2
(x + 1)D mod 2 m
j=1 (x − rj ) and therefore the unordered multiset r = {r1 , . . . , rm } of roots in
[−1, 0).
√
1
Part (d). When D = 1, P1,∅ (θ) = 1 + cos θ has c0 = c1 = 1, w0 = 1, and w1 = cosh(α/2)
= 21+νν .
√

√

√

2

Hence Z = 1 + 21+νν = (1+1+νν) and p1 = wZ1 = (1+2 √νν)2 = λ(ν), recovering (5) identically. When

P
2D i(D−k)θ
r1 = · · · = rm = −1, P (θ) = (1 + cos θ)D = 2−D (eiθ/2 + e−iθ/2 )2D = 2−D 2D
e
=
k=0
k
 PD

2D
2D
−D
−(D−1)
2
n=1 2
D +
D−n cos(nθ).

16


Example 6.3 (Explicit Multi-Atom Extreme Points for D = 2, 3, 4). Choosing simple rational
roots in (−1, 0) yields immediate closed-form extreme points of K+ for every ν ∈ (0, 1):
 D = 2, r1 = − 21 : P (θ) = (cos θ + 12 )2 = 34 + cos θ + 12 cos(2θ), giving k2,ν,(−1/2) (x) =
√

2 ν ext
1 3 ext
ν
1
3
4
4
607
ext
(x)
+
k
Z 4 1
1+ν kν (x) + 1+ν 2 kν 2 (x) . At ν = 4 , Z = 4 + 5 + 17 = 340 ≈ 1.785294117647.
55
5
1
 D = 3, r1 = − 13 : P (θ) = (1 + cos θ)(cos θ + 31 )2 = 17
18 + 36 cos θ + 6 cos(2θ) + 4 cos(3θ).
15
19
 D = 4, r = (− 14 , − 34 ): P (θ) = (cos θ + 14 )2 (cos θ + 34 )2 = 281
256 + 8 cos θ + 16 cos(2θ) +
1
1
2 cos(3θ) + 8 cos(4θ).

7

Formal Verification and Reproducible Computation

To maximize auditability and reproducibility, the computational and algebraic components of
this paper are verified across four complementary components in the accompanying MIT-licensed
repository https://github.com/lluiseriksson/hkpr-monotone-metric-extremes:
1. Zero-float exact rational and interval verifier (verify/verify zero float.py): Enforces AST check (0, 0, 0) (zero float literals, zero float/complex calls, zero floating-point
library imports), using only pure fractions.Fraction Taylor series with rigorous remainder
bounds and outward-rounded decimal formatting (fmt down/fmt up) to certify all witness
inequalities, Schur-matrix leading principal minors via Sylvester’s criterion on Λ = {1, 2, 4, 8},
exact rational cosine expansions for D ≤ 12, the D = 2 normalization Z(ν = 14 ) = 607
340 , and
six rational sample checks of the dual WYD q = 12 identity (proved universally in Section 5).
2. High-precision numerical cross-check (verify/hp check.py): Independently evaluates
Löwner integral representations, Fourier transforms, Schur-matrix eigenvalues and all eight
leading principal minors, Stieltjes densities on representative parameter samples across all
five HKPR families (including dual WYD and dual Stolarsky), and numerical Fourier-zero
residuals (below 10−30 ) for D = 2, 3, 4 in Example 6.3 using mpmath at 50-digit working
precision with explicit assertion tolerances 10−18 to 10−35 (HP ALL PASS).
3. Adversarial test suite (tests/test hkpr.py): Imports and exercises the exact verifier
above under pytest -W error (11 tests), including outward-rounding soundness checks,
rational sample checks of the dual WYD endpoint identity, and negative controls confirming
that exceeding the BKM threshold violates Fourier or Löwner positivity, that ε = 1/2
violates the conservative Stolarsky sufficient margin 1 − ε(1 + c−1
1 ) ≥ 0, and that placing a
root r ∈ (0, 1) can produce negative cosine coefficients (showing the restriction rj ∈ [−1, 0)
cannot be dropped unconditionally).
4. Pure Init-only Lean 4.36.0 formalization: Files HKPR.lean and AuditAxioms.lean
in lean/ build with -DwarningAsError=true and no sorry, admit, or native decide. All
20 public theorems formalize the cleared-denominator integer and integer-list algebraic cores
listed in Table 2, and depend only on axioms in {propext, Quot.sound}, with zero use of
Classical.choice.
Table 2 records the exact boundary between machine-checked Lean 4.36.0 theorems and
analytical paper proofs.

A

Certified Rational Parameters and Witness Values

Table 3 collects every exact parameter, certified outward-rounded rational interval bound, and
Schur-matrix leading principal minor reproduced by verify/verify zero float.py, with the
BKM witness values, all eight Schur minors, Stolarsky c1 , and the D = 2 normalization additionally
cross-checked at 50-digit working precision by verify/hp check.py.
17


Table 2: Exact correspondence between paper results and all 20 public Lean 4.36.0 declarations
in lean/HKPR.lean (formalizing cleared-denominator integer and integer-list algebraic cores; no
transcendental enclosures or interval determinants are formalized in Lean). Analytic ingredients
(contour integration, invocation of Bochner’s theorem, Stieltjes inversion, real-analytic linear
independence, and R[x] root-multiplicity divisibility) are established analytically in Sections 2 to
6.
Paper result (algebraic core)

Lean 4.36.0 declaration(s) (all 20 public theorems)

Audited axioms

Theorem 1.1(b) midpoint &
margins

midpoint identity, fourier margin kplus nonneg,
fourier margin kminus nonneg,
lowner margin kminus nonneg, one minus eps pos
bkm witness margins,
stolarsky cubic certificates,
stolarsky witness margins,
paper rational identities
listAdd length, listAdd pos of pos nonneg,
listAdd nonneg, mulLinearCos2 length,
mulLinearCos2 all pos, cosineProduct length,
cosineProduct all pos, binomial all pos
listSum map mul, extremality scalar uniqueness

⊆ {propext, Quot.sound}

Theorem 1.2 & 1.3 rational
bounds

Lemma 6.1 &
Theorem 1.5(a)

Theorem 1.5(b) weight
uniqueness
Theorem 1.5(d) HKPR Thm.
6.2

hkpr thm62 exact match

⊆ {propext, Quot.sound}

⊆ {propext, Quot.sound}

⊆ {propext, Quot.sound}
{propext, Quot.sound}

References
[1] F. Hiai, H. Kosaki, D. Petz, and M. B. Ruskai, Families of completely positive maps associated
with monotone metrics, Linear Algebra and its Applications 439 (2013), pp. 1749-1791;
arXiv:1212.1337v3.
[2] D. Petz, Monotone metrics on matrix spaces, Linear Algebra and its Applications 244 (1996),
pp. 81-96.
[3] F. Hansen, Characterizations of symmetric monotone metrics on the state space of quantum systems, Quantum Information and Computation 6 (2006), pp. 597-605; arXiv:math-ph/0601056.
[4] F. Hansen, Metric adjusted skew information, Proceedings of the National Academy of Sciences
of the United States of America 105 (2008), pp. 9909-9916; arXiv:math-ph/0607049.
[5] P. Jaming, M. Matolcsi, and S. G. Révész, On the extremal rays of the cone of positive, positive
definite functions, Journal of Fourier Analysis and Applications 15 (2009), pp. 561-582.
[6] M. Bakonyi and H. J. Woerdeman, Matrix Completions, Moments, and Sums of Hermitian
Squares, Princeton University Press, Princeton, NJ, 2011.
[7] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics 169, Springer, New York, 1997.
[8] F. Hiai and H. Kosaki, Means of Hilbert Space Operators, Lecture Notes in Mathematics 1820,
Springer, Berlin, 2003.
[9] H. Kosaki, On infinite divisibility of positive definite functions arising from operator means,
Journal of Functional Analysis 254 (2008), pp. 84-108.

18


Table 3: Certified exact rational bounds and outward-rounded decimal enclosures reproduced
digit for digit by verify/verify zero float.py (AST (0, 0, 0)).
Quantity

Certified value / interval

BKM witness (λ = 4, ε = 13 )
BKM threshold εBKM
max (log 4)

Schur minors of k+ , Λ = {1, 2, 4, 8}
Schur minors of k− , Λ = {1, 2, 4, 8}
Stolarsky bounds (a = 1, ε = 31 )

2
Clog 4 = 54 , clog 4 = 4 log
∈ [0.924196240746, 0.924196240747]
3
[0.480302487436, 0.480302487437]
> 0.305992906444 (Fourier), > 0.882491133055 (Löwner)
(4,1/3)
(2) ∈ [0.694240977516, 0.694240977517];
k+
(4,1/3)
(2) ∈ [0.692053383603, 0.692053383604]
k−
≥ [0.9999999999, 0.0180294651, 0.0000168381, 0.0000000015]
≥ [0.9999999999, 0.0210621142, 0.0000288989, 0.0000000050]
sinh 1 < 1.175201193644 < 32
, 27
sinh 1 < 7.932608057096 < 8;
27
4

Stolarsky c1 (Riemann 64-grid)

e1/2
< 2.608238646368 < 11
< 8,
4
1−e−1
1
cosh( 2 ) < 1.127625965207 < 8000
6859
c1 ∈ [0.986296966205, 0.986910204214] (50-digit:

)
Stolarsky margins (c1 > 19
20
Multi-atom D = 2, r1 = − 12
Multi-atom D = 3, r1 = − 13
Multi-atom D = 4, r = (− 41 , − 34 )

0.986605090680 . . . )
6
≈ 0.315789473684 (Fourier), 12
≈ 0.631578947368 (Löwner)
19
19
607
coeffs [ 43 , 1, 12 ], Z(ν = 14 ) = 340
≈ 1.785294117647
17
coeffs [ 18
, 55
, 56 , 14 ]
36
281
15
coeffs [ 256 , 8 , 19
, 12 , 18 ]
16

BKM Fourier / Löwner margin bounds
BKM separation at x = 2

19
