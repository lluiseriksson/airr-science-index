# Explicit Universal Constants, Tensor-Power Stationary Chaining, Exact Tail-to-MGF Equivalence, and Strict Dimensional Separation for van Handel's Sub-Gaussian Convex-Order Comparison Theorem

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-27GQPERYZH9D1V2B/](https://airr.science/papers/ARR-2026-27GQPERYZH9D1V2B/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-27GQPERYZH9D1V2B/ARR-2026-27GQPERYZH9D1V2B-v1.pdf](https://airr.science/papers/ARR-2026-27GQPERYZH9D1V2B/ARR-2026-27GQPERYZH9D1V2B-v1.pdf)
- **AIRR Identifier:** `ARR-2026-27GQPERYZH9D1V2B` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability (math.PR), Functional Analysis (math.FA), Metric Geometry (math.MG)
- **Keywords:** sub-Gaussian random vectors, convex order, Gaussian comparison, Fernique theorem, Dudley chaining, Birkhoff polytope, tail-to-MGF equivalence, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202627gqperyzh9d1v2b.v1](https://n2t.net/ark:/77985/a1arr202627gqperyzh9d1v2b.v1)

## How to Cite

> Lluis Eriksson (2026). Explicit Universal Constants, Tensor-Power Stationary Chaining, Exact Tail-to-MGF Equivalence, and Strict Dimensional Separation for van Handel's Sub-Gaussian Convex-Order Comparison Theorem. AIRR.SCIENCE, ARR-2026-27GQPERYZH9D1V2B (v1). https://airr.science/papers/ARR-2026-27GQPERYZH9D1V2B/

```bibtex
@article{arr_2026_27gqperyzh9d1v2b,
  author  = {Lluis Eriksson},
  title   = {{Explicit Universal Constants, Tensor-Power Stationary Chaining, Exact Tail-to-MGF Equivalence, and Strict Dimensional Separation for van Handel's Sub-Gaussian Convex-Order Comparison Theorem}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-27GQPERYZH9D1V2B (v1)},
  url     = {https://airr.science/papers/ARR-2026-27GQPERYZH9D1V2B/},
}
```

## Abstract

Van Handel's sub-Gaussian convex-order comparison theorem (arXiv:2512.18588) establishes that every centered 1-sub-Gaussian random vector X in R^d is dominated in convex order by a universal, dimension-free multiple of a standard Gaussian vector G ~ N(0, I_d): E[f(X)] <= E[f(c G)] for all convex f: R^d -> R. While the sharp one-dimensional constants were recently determined -- c_tail(1) = c_0 ~ 2.30952 under tail sub-Gaussianity (Davis-Power, 2026) and c_mgf(1) = sqrt(pi/2) ~ 1.25331 under MGF sub-Gaussianity (Zhang, 2026) -- higher dimensions (d >= 2) have remained completely open quantitatively, with no explicit universal numerical upper bound and no proof of whether the one-dimensional constants persist in R^d. We resolve both questions via four self-contained theorems proved from classical first principles (Birkhoff's theorem, Slepian's lemma, and Borell-TIS concentration). First, introducing a tensor-power stationary chaining method on (T^P, d_P) as P -> infinity, we simultaneously eliminate the metric factor-of-2 covering loss via Lovasz-Stein random covering (C_up = e sqrt(2) ~ 3.84423) and all finite-cardinality Slepian and Borell-TIS penalties in Fernique's stationary Gaussian lower bound (C_Fern^* = sup_{rho > 1+sqrt(2)} (1 - sqrt(sqrt(2)/(rho-1)))^2 / ln rho ~ 0.178498, giving 1/C_Fern^* < 5.6024). This yields the explicit universal stationary comparison ratio C_DF^* = e sqrt(2)/C_Fern^* = 21.53653694... < 21.54. Second, combining this with a self-contained Birkhoff-Wasserstein stationary lifting -- using the fact that MGF sub-Gaussianity tensorizes with exact constant 1 -- yields the first explicit dimension-free universal constant for van Handel's theorem in all dimensions d >= 1: c_mgf^inf:= sup_{d>=1} c_mgf(d) <= C_DF^* < 21.54, together with the explicit Strassen martingale coupling X = C_DF^* E[G | X]. Third, we determine the exact sharp constants converting 1-tail-sub-Gaussianity (P(|X|>t) <= min(1, 2 exp(-t^2/2)), E[X]=0) into MGF sub-Gaussianity: for symmetric laws, a three-line moment identity E[X_sym^{2k}] = 2^k k! e_k(ln 2) proves the exact sharp constant sigma_sym^* = sqrt(2 + 2 ln 2) ~ 1.840189; for general centered laws, a Lagrange-multiplier rearrangement proves that a single lambda-independent bang-bang extremal X^* (threshold r_* ~ 1.803338) uniquely maximizes E[e^{lambda X}] simultaneously for every lambda > 0, yielding sigma_{tail->mgf}^* in [1.8769904, 1.8769907] (improving by 18.73% on the naive MGF proxy sigma <= c_0 implied by X <=cx c_0 G). This produces explicit dimension-free constants c_tail^{sym,inf} < 39.64 and c_tail^inf < 40.43. In addition, a five-line single-crossing proof determines the exact sharp one-dimensional symmetric tail constant c_tail^sym(1) = sqrt(pi ln 2) + 2 pi (1 - Phi(sqrt(2 ln 2))) ~ 2.226605 < sigma_sym^* sqrt(pi/2) < c_0, proving strict non-factorization through MGF sub-Gaussianity. Fourth, we prove strict multidimensional separation, refuting the possibility that c_mgf(d) equals sqrt(pi/2) for d >= 2 (using canonical monotonicity c_mgf(d) <= c_mgf(d+1)): via an exact term-by-term factorial proof for the symmetric octahedron X = +/- sqrt(3) e_I in R^3 together with the closed-form identity E[||G||_{inf,3}] = (12 / pi^{3/2}) arctan(1/sqrt(2)), we obtain a completely computer-free proof that c_mgf^sym(d) >= sqrt(3) pi^{3/2} / (12 arctan(1/sqrt(2))) ~ 1.305841 > sqrt(pi/2) for all d >= 3 (+4.19%); via a Newton-identities positivity theorem for the regular triangle in R^2, we certify c_mgf(d) >= c_mgf(2) >= 1.311696 > sqrt(pi/2) for all d >= 2 (+4.66%); and for the symmetric 4D cross-polytope, c_mgf^sym(d) >= c_mgf^sym(4) >= 1.326455 for all d >= 4 (+5.84% certified). Every numerical enclosure is certified by an AST-audited zero-float 35-digit interval verifier (C01-C05) and 8/8 adversarial pytest checks, with the inductive algebraic engines and rational headline bounds formalized in 45/45 standalone Init-only Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-27GQPERYZH9D1V2B v1 [Probability (math.PR)] 11 Dec 2026

Explicit Universal Constants, Tensor-Power
Stationary Chaining,
Exact Tail-to-MGF Equivalence, and Strict
Dimensional Separation
for van Handel’s Sub-Gaussian Convex-Order
Comparison Theorem
Lluis Eriksson∗
December 11, 2026

Abstract
Van Handel’s sub-Gaussian convex-order comparison theorem (arXiv:2512.18588) establishes that every centered 1-sub-Gaussian random vector X in Rd is dominated in convex
order by a universal, dimension-free multiple of a standard Gaussian vector G ∼ N (0, Id ):
E[f (X)] ≤ E[f (cG)] for all convex f : Rd → R. While the sharp one-dimensional constants
were recently determined—c
tail (1) = c0 ≈ 2.30952 under tail sub-Gaussianity (Davis–Power,
p
2026) and cmgf (1) = π/2 ≈ 1.25331 under MGF sub-Gaussianity (Zhang, 2026)—higher
dimensions (d ≥ 2) have remained completely open quantitatively, with no explicit universal
numerical upper bound and no proof of whether the one-dimensional constants persist in Rd .
We resolve both questions via four self-contained theorems proved from classical first
principles (Birkhoff’s theorem, Slepian’s lemma, and Borell–TIS concentration). First, introducing a tensor-power stationary chaining method on (T P , dP ) as P → ∞, we simultaneously
eliminate
the metric factor-of-2 covering loss via Lovász–Stein random covering (Cup =
√
e 2 ≈ 3.84423) and all finite-cardinality Slepian and Borell–TIS
penalties in Fernique’s
q√
⋆
stationary Gaussian lower bound (CFern
= supρ>1+√2 (1 −
2/(ρ − 1))2 / ln ρ ≈ 0.178498,
⋆
giving 1/CFern < 5.6024). This yields the explicit universal stationary comparison ratio
√
e 2
⋆
CDF
= ⋆
= 21.53653694 . . . < 21.54.
CFern
Second, combining this with a self-contained Birkhoff–Wasserstein stationary lifting—using
the fact that MGF sub-Gaussianity tensorizes with exact constant 1—yields an explicit
dimension-free universal constant for van Handel’s theorem in all dimensions d ≥ 1:
⋆
c∞
mgf := sup cmgf (d) ≤ CDF < 21.54,
d≥1

⋆
together with the explicit Strassen martingale coupling X = CDF
E[G | X].
Third, we determine the exact sharp constants converting 1-tail-sub-Gaussianity (P(|X| >
2
2 2
t) ≤ min(1, 2e−t /2 ), E[X] = 0) into MGF sub-Gaussianity (E[eλX ] ≤ eσ λ /2 ∀λ ∈ R): for
2k
symmetric laws, a three-line moment identity E[Xsym
] = 2k k! ek (ln 2) proves the exact sharp
√
⋆
constant σsym
= 2 + 2 ln 2 ≈ 1.840189; for general centered laws, a Lagrange-multiplier
rearrangement proves that a single λ-independent bang-bang extremal X ⋆ (threshold r⋆ ≈
∗
Independent researcher. Companion AST-audited zero-float certifier and standalone Lean 4.36.0 formalization archived at https://github.com/lluiseriksson/subgaussian-convex-order-constants. AI-assisted
preparation and verification are disclosed in Section 6.

1


1.803338) uniquely maximizes E[eλX ] simultaneously for every λ > 0, yielding the exact
⋆
sharp constant σtail→mgf
∈ [1.8769904, 1.8769907] (improving by 18.73% on the naive MGF
p
⋆
proxy σ ≤ c0 ≈ 2.30952 implied by X ⪯cx c0 G, while σtail→mgf
π/2 ≈ 2.352 > c0 ). This
produces explicit dimension-free tail-sub-Gaussian convex-order constants csym,∞
< 39.64
tail
and c∞
<
40.43.
In
addition,
a
five-line
single-crossing
proof
determines
the
exact
sharp
tail
√
√
sym
one-dimensional
symmetric
tail
constant
c
(1)
=
π
ln
2+2π(1−Φ(
2
ln
2))
≈
2.226605
<
tail
p
⋆
π/2 < c0 , proving strict non-factorization through MGF sub-Gaussianity.
σsym
Fourth,
p we prove strict multidimensional separation, refuting the possibility that cmgf (d)
equals π/2 for d ≥ 2 (using canonical monotonicity cmgf (d) ≤ c√
mgf (d + 1)): via an exact
term-by-term factorial proof for the symmetric octahedron
X
=
±
3 eI in R3 together with
√
12
the closed-form identity E[∥G∥∞,3 ] = π3/2 arctan(1/ 2), we obtain a completely computer√ 3/2
p
3π
√
free proof that csym
(d)
≥
≈ 1.305841 > π/2 for all d ≥ 3 (+4.19%); via
mgf
12 arctan(1/ 2)
a Newton-identities positivity
theorem for the regular triangle in R2 , we certify cmgf (d) ≥
p
cmgf (2) ≥ 1.311696 > π/2 for all d ≥ 2 (+4.66%); and for the symmetric 4D crosssym
polytope, csym
mgf (d) ≥ cmgf (4) ≥ 1.326455 for all d ≥ 4 (+5.84% certified). Every numerical
enclosure is certified by an AST-audited zero-float 35-digit interval verifier (C01–C05) and
8/8 adversarial pytest checks, and the inductive algebraic engines and rational headline
bounds are formalized in 45/45 standalone Init-only Lean 4.36.0 theorems.

1

Introduction and Main Results

Let G ∼ N (0, Id ) denote a standard Gaussian random vector in Rd . For two integrable random
vectors X, Y in Rd , we say that X is dominated by Y in the convex order, written X ⪯cx Y , if
E[f (X)] ≤ E[f (Y )]

(1)

for every convex function f : Rd → R for which E[f (Y )] < ∞ (since every convex function is
bounded below by an affine function, E[f (X)] ∈ (−∞, ∞] is always well defined). By Strassen’s
theorem [8], X ⪯cx Y holds if and only if X and Y can be realized on a common probability
space as a two-step martingale X = E[Y | X].
Two standard notions of 1-sub-Gaussianity appear throughout high-dimensional probability:
1. MGF sub-Gaussianity: X ∈ Rd is 1-MGF-sub-Gaussian if
2

E e⟨a,X⟩ ≤ E e⟨a,G⟩ = e∥a∥2 /2


for all a ∈ Rd .

(2)

Differentiating at a = 0 automatically forces E[X] = 0 and Cov(X) ⪯ Id .
2. Tail sub-Gaussianity: X ∈ Rd is 1-tail-sub-Gaussian if E[X] = 0 and
2

P |⟨v, X⟩| > t ≤ sG (t) := min 1, 2e−t /2


for all v ∈ S d−1 and t ≥ 0.

(3)

For 1-homogeneous convex functions f (x) = supt∈T ⟨t, x⟩ (seminorms), Talagrand’s majorizing
measure theorem [9, 10] established that E[f (X)] ≤ c E[f (G)] for a universal constant c > 0. In
a recent breakthrough, van Handel [11] observed that a stationary lifting principle of Liu [5]
combined with Fernique’s theorem for stationary Gaussian processes [3] upgrades Talagrand’s
comparison from seminorms to arbitrary convex functions—establishing X ⪯cx cG for a universal
dimension-free constant c < ∞ (see also the short tensor-power proof by Song and Talagrand [7],
and the key role of this theorem in the resolution of Talagrand’s convexity conjecture [4]).
Define the optimal d-dimensional and dimension-free convex-order comparison constants:
cmgf (d) := inf c > 0 : X ⪯cx cG for all 1-MGF-sub-Gaussian X ∈ Rd , c∞
mgf := sup cmgf (d),


d≥1

(4)
ctail (d) := inf c > 0 : X ⪯cx cG for all 1-tail-sub-Gaussian X ∈ R ,
d


c∞
tail

:= sup ctail (d),
d≥1

(5)
2


sym
sym,∞ sym,∞
and let csym
, ctail
denote the corresponding suprema restricted to centrally
mgf (d), ctail (d), cmgf
d

symmetric laws (X = −X).
In dimension d = 1, where convex order reduces to one-dimensional stop-loss transforms
u 7→ E[(X − u)+ ], the sharp constants were determined in 2026:
• Davis and Power [2] solved the tail problem in d = 1, proving ctail (1) = c0 ≈ 2.309515
(c20 ≈ 5.33386, corresponding to constant C48 in [6]).
• Zhang [12] solved the MGF problem in d = 1, proving cmgf (1) =
(attained by Rademacher X ∼ Unif{±1} and f (x) = |x|).

p

π/2 ≈ 1.253314

∞
By contrast, for d ≥ 2 the literature provides only the qualitative finiteness c∞
mgf , ctail <
∞ [11, 7, 2]: no explicit universal upper bound has been recorded in any dimension
p d ≥ 2, and it
has remained open whether cmgf (d) strictly exceeds its one-dimensional value π/2 once d ≥ 2.

1.1

Statement of Main Theorems

Our first theorem establishes a self-contained, sharp explicit comparison between stationary
1-MGF-sub-Gaussian processes and stationary Gaussian processes by passing to P -fold tensor
powers (T P , dP ) as P → ∞.
Theorem 1.1 (Tensor-Power Stationary Dudley–Fernique Comparison). Let T be a finite set,
let (Gt )t∈T be a centered stationary Gaussian process (meaning a group Γ acts transitively on T
preserving the law of (Gt )t∈T ) with canonical metric d(s, t) := ∥Gs − Gt ∥L2 , and let (Xt )t∈T be
a centered process satisfying
2

2

E eλ(Xs −Xt ) ≤ eλ d(s,t) /2


(6)

for all s, t ∈ T and λ ∈ R.

1/2

For each integer P ≥ 1, equip T P with the ℓ2 -averaged metric dP (x, y) := P1 Pi=1 d(xi , yi )2
and normalized uniform ball-volume function vP (r) := |T |−P |{y ∈ T P : dP (x0 , y) ≤ r}| (independent of x0 ∈ T P ), and put gP (r) := P1 ln 1/vP (r) . Then:
P

(a) (Tensor-Power Random-Covering Upper Bound)
Z diam(T ) q
√
gP (r) dr.
E sup Xt ≤ e 2 lim inf
P →∞

t∈T

0

(7)

(b) (Tensor-Power Slepian–Borell–TIS Lower Bound)
⋆
E sup Gt ≥ CFern
lim sup
P →∞

t∈T

Z diam(T ) q
0

gP (r) dr,

(8)

where

⋆
CFern

:=

sup√

ρ>1+ 2

1−

q √ 2
2
ρ−1

ln ρ

= 0.1784981048 . . . ,

1
⋆
CFern

≤ 5.6023004 < 5.61,
(9)

attained uniquely at ρ⋆ ≈ 29.792656.
(c) (Universal Stationary Comparison Constant)
√
e 2
⋆
⋆
E sup Xt ≤ CDF E sup Gt ,
CDF := ⋆
= 21.53653694 . . . < 21.54.
CFern
t∈T
t∈T

3

(10)


Combining Theorem 1.1 with a self-contained Birkhoff-polytope stationary lifting (Section 3)
yields the first explicit dimension-free constant for van Handel’s comparison theorem.
Theorem
√ 1.2 (Explicit Universal Constant for van Handel’s Comparison Theorem). Let
⋆ = e 2/C ⋆
CDF
Fern ≤ 21.536537 < 21.54.
(a) For every finite index set T , every centered Gaussian process (Gt )t∈T with metric d(s, t) =
∥Gs − Gt ∥L2 , every centered process (Xt )t∈T obeying (6), and every shift vector (mt )t∈T ∈
RT ,
h
i
h
i
⋆
E sup(Xt + mt ) ≤ E sup(CDF
Gt + mt ) .
(11)
t∈T

t∈T

(b) For every dimension d ≥ 1 and every 1-MGF-sub-Gaussian random vector X in Rd ,
⋆
hence c∞
mgf ≤ CDF ≤ 21.536537 < 21.54.

⋆
X ⪯cx CDF
G,

(12)

Equivalently, by Strassen’s theorem, there exists a coupling of X and G ∼ N (0, Id ) on a
⋆ E[G | X].
common probability space such that X = CDF
To transfer Theorem 1.2 cleanly to 1-tail-sub-Gaussian random vectors with minimal loss,
we determine the exact sharp conversion constants between tail sub-Gaussianity (3) and MGF
sub-Gaussianity (2).
Theorem
1.3 (Exact Sharp Tail-to-MGF Equivalence and Universal Tail Constant). Let
√
t0 := 2 ln 2 and let Xsym be the symmetric random variable saturating (3), i.e. P(|Xsym | > t) =
2
sG (t) = min(1, 2e−t /2 ) for all t ≥ 0.
(a) (Exact Symmetric Sharp Constant) For every symmetric 1-tail-sub-Gaussian real
random variable X and every λ ∈ R,
E eλX


 (σ ⋆

≤ E cosh(λXsym ) ≤ exp


2 2
sym ) λ

2

,

⋆
σsym
:=

√

2 + 2 ln 2 ≈ 1.840189,
(13)

⋆
and the constant σsym
is sharp (attained as λ → 0 by X = Xsym ).

(b) (Exact General Centered Sharp Constant) Let r⋆ = 1.803338389684 · · · > t0 be the
unique root of
√
√


1
2
2r⋆ e−r⋆ /2 + 2 2π 1 − Φ(r⋆ ) =
t0 + 2 2π 1 − Φ(t0 ) ,
2

(14)
d

and define the λ-independent bang-bang random variable X ⋆ with |X ⋆ | = |Xsym | and
sgn(X ⋆ ) = +1 on {|X ⋆ | > r⋆ }, sgn(X ⋆ ) = −1 on {t0 ≤ |X ⋆ | ≤ r⋆ }. Then X ⋆ is centered,
1-tail-sub-Gaussian, and uniquely maximizes E[eλX ] over all centered 1-tail-sub-Gaussian
random variables simultaneously for every λ > 0. Consequently, the sharp tail-to-MGF
constant is

2
⋆
ln E eλX ∈ [3.52309309, 3.52309400],
2
λ>0 λ

⋆
(σtail→mgf
)2 := sup

(15)

⋆
giving σtail→mgf
∈ [1.87699043, 1.87699068] (improving by 18.73% on the naive MGF proxy
p
⋆
σ ≤ c0 ≈ 2.309515 implied by X ⪯cx c0 G, while σtail→mgf
π/2 ≈ 2.352 > c0 ).

(c) (Explicit Universal Tail-Sub-Gaussian Convex-Order Constants) For all dimensions d ≥ 1,
⋆
⋆
csym,∞
≤ σsym
CDF
≤ 39.631292 < 39.64,
tail

c∞
tail

≤

⋆
⋆
σtail→mgf
CDF

4

≤ 40.423880 < 40.43.

(16)
(17)


(d) (Exact Sharp 1D Symmetric Tail Constant and Non-Factorization) In dimension
d = 1, the sharp symmetric tail convex-order constant is given in exact closed form by
csym
tail (1)

=

r

√
√


π 
E |Xsym | = π ln 2 + 2π 1 − Φ( 2 ln 2) = 2.22660546 . . . ,
2

⋆
satisfying the strict non-factorization chain csym
tail (1) < σsym cmgf (1) =
2.306334 < ctail (1) ≈ 2.309515 (3.59% strictly below Davis–Power’s c0 ).

p

(18)

π(1 + ln 2) ≈

Finally, we show that Zhang’s one-dimensional constant π/2 does not extend to any higher
dimension d ≥ 2, nor to centrally symmetric distributions in any dimension d ≥ 3—including a
completely computer-free closed-form proof in d ≥ 3.
p

Theorem 1.4 (Strict Multidimensional Separation Above π/2). Let cmgf (1) = π/2 =
1.253314137 . . . denote the sharp one-dimensional MGF comparison constant [12]. Both d 7→
cmgf (d) and d 7→ csym
mgf (d) are nondecreasing in d ≥ 1 (Lemma 5.1), and:
p

p

(a) (Dimension d ≥ 2, Regular Equilateral Triangle) Let v0 , v1 , v2 ∈ S 1 be the vertices
of a regular equilateral triangle and R3 := 135955
100000 . Then X = R3 vI (I ∼ Unif{0, 1, 2}) is
2
1-MGF-sub-Gaussian in R , and testing f (x) = maxk=0,1,2 ⟨vk , x⟩ yields for all d ≥ 2,
cmgf (d) ≥ cmgf (2) ≥ R3

r

8π
> 1.311696 >
27

r

π
2

(+4.66%).

(19)

√
(b) (Dimension d ≥ 3, Exact Computer-Free Symmetric Octahedron) Let X = ε 3 eI
with independent ε ∼ Unif{±1} and I ∼ Unif{1, 2, 3}. Then X is centrally symmetric and
k
k−1 ≤ (2k)!
1-MGF-sub-Gaussian in R3 (by exact term-by-term Taylor
√ domination 2 k! 3
12
for all k ≥ 1). Moreover, E[∥G∥∞,3 ] = π3/2 arctan(1/ 2) in exact closed form, whence
testing f (x) = ∥x∥∞ gives for all d ≥ 3,
√ 3/2
√
r
3π
5 6 π 3/2
π
sym
sym
√
cmgf (d) ≥ cmgf (3) ≥
= 1.305841 . . . >
>
. (20)
53
2
12 arctan(1/ 2)
√

This exceeds π/2 by 4.19%; moreover, the strict inequality 5 653π
300π 2 > 532 = 2809 and requires no computer assistance.
p

3/2

>

p

π/2 reduces to

(c) (Dimension d ≥ 4, Symmetric Cross-Polytope) Let X = εR4 eI with R4 := 194555
100000
and I ∼ Unif{1, 2, 3, 4}. Then X is centrally symmetric and 1-MGF-sub-Gaussian in R4 ,
and testing f (x) = ∥x∥∞ yields for all d ≥ 4,
c∞
mgf

2

≥

csym,∞
mgf

≥

csym
mgf (d)

≥

csym
mgf (4)

> 1.326455 >

r

π
2

(+5.84% certified). (21)

Proof of Theorem 1.1: Tensor-Power Stationary Chaining

If diam(T ) = 0, then d(s, t) = 0 for all s, t ∈ T , so Gs = Gt and Xs = Xt a.s. (by (6)), whence
E supT Xt = E supT Gt = 0 and all assertions of Theorem 1.1 hold trivially. Assume henceforth
that D := diam(T ) > 0, and let δ0 := min{d(s, t) : s, t ∈ T, d(s, t) > 0} > 0 (which is strictly
positive because T is finite). Without loss of generality, by identifying points at distance 0, we
may assume d is a metric on T (if d(s, t) = 0, then Gs = Gt and Xs = Xt a.s., and quotienting
by {d = 0} preserves transitivity of Γ and uniform ball volumes vP (r)).

5


Table 1: Summary of certified constants established in Theorems 1.1–1.4 (all enclosures
verified by the AST-audited zero-float certifier verify_zero_float.py and Lean 4.36.0
SubgaussianConvexOrder.lean).
Quantity

Prior Literature

⋆
Stationary Fernique 1/CFern
⋆
Stationary ratio CDF
Universal MGF c∞
mgf
⋆
Sym. tail-to-MGF σsym
⋆
Gen. tail-to-MGF σtail→mgf
1D sym. tail csym
tail (1)
Universal sym. tail csym,∞
tail
Universal gen. tail c∞
tail

Implicit (< ∞)
≤ 5.6023004 < 5.61
C01, Lean
Implicit (< ∞)
≤ 21.536537 < 21.54
C01, Lean
< ∞ [11, 7]
∈ [1.326455,
21.536537]
C01, C05
√
Non-sharp
= 2 + 2 ln 2 = 1.840189 . . .
C02, Lean
Naive proxy ≤ c0 [2]
∈ [1.8769904, 1.8769907] (exact)
C03, Lean
≤ c0 ≈ 2.30952 [2]
= 2.22660546 . . . (−3.59%, exact)
C02, Lean
< ∞ [11]
≤ 39.631292 < 39.64
C02, Lean
<∞
[11]
≤
40.423880
<
40.43
C03, Lean
p
≥ pπ/2 ≈ 1.25331 [12] ≥ 1.311696 (+4.66%, triangle)
C04, Lean
≥ 1.305841 (+4.19%, exact)
C05, Lean
≥ π/2 ≈ 1.25331
p
≥ π/2 ≈ 1.25331
≥ 1.326455 (+5.84%, cross-polytope) C05, Lean

2D lower bound cmgf (2)
3D sym. csym
mgf (3)
4D sym. csym
mgf (4)

2.1

This Paper (Certified)

Cert.

Tensor-Power Invariance

Fix an integer P ≥ 1. Let (X (1) , . . . , X (P ) ) and (G(1) , . . . , G(P ) ) be independent copies of (Xt )t∈T
and (Gt )t∈T , respectively. On the product space T P , define for x = (x1 , . . . , xP ) ∈ T P :
P
1 X
Xx(P ) := √
Xx(i) ,
P i=1 i

P
1 X
)
√
G(P
:=
G(i)
x
x .
P i=1 i

Four properties hold verbatim:
1. Transitivity and metric: The product group ΓP acts transitively on T P preserving the
law of G(P ) , and its canonical metric is
)
(P )
∥G(P
x − Gy ∥L2

=

P
1 X
∥Gxi − Gyi ∥2L2
P i=1

!1/2

= dP (x, y),

√
with diameter diam(T P , dP ) = D and minimum nonzero distance dmin (T P , dP ) = δ0 / P .
2. Exact constant-1 MGF sub-Gaussianity: By independence and (6), for all x, y ∈ T P
and λ ∈ R,
(P )

E eλ(Xx


(P )

−Xy

)

=

P
P
√
Y
Y


2
2
2
2
eλ d(xi ,yi ) /(2P ) = eλ dP (x,y) /2 . (22)
E e(λ/ P )(Xxi −Xyi ) ≤
i=1

i=1

3. Exact scaling of expectations: Because the coordinates x1 , . . . , xP ∈ T vary independently,
P
P
1 X
1 X
(i)
(i)
)
√
sup Xx(P ) = √
sup Xt ,
sup G(P
=
sup Gt ,
x
P i=1 t∈T
P i=1 t∈T
x∈T P
x∈T P
so taking expectations gives
1
E sup Xt = √ E sup Xx(P ) ,
P x∈T P
t∈T

1
)
E sup Gt = √ E sup G(P
x .
P
P x∈T
t∈T

(23)

4. Uniform ball volume: For every r ≥ 0, every closed ball BP (x0 , r) := {y ∈ T P :
dP (x0 , y) ≤ r} has the same cardinality |T |P vP (r) ≥ 1, and gP (r) := P1 ln(1/vP (r)) ≥ 0 is
non-increasing with gP (r) = 0 for all r ≥ D.
6


Figure 1: Visual overview of the four main results. (a) Optimization of the tensor-power
⋆ ≈ 21.5365
stationary chaining constant CDF (ρ) and Fernique constant 1/CFern (ρ), attaining CDF
2
⋆
λX
at ρ ≈ 29.79. (b) Exact tail-to-MGF curves S(λ) = λ2 ln E[e ] for the symmetric saturating
√
⋆
⋆
law Xsym (σsym
= 2 + 2 ln 2) and general bang-bang extremal X ⋆ (σtail→mgf
≈ 1.8770), strictly
p
18.73% below Davis–Power’s c0 . (c) Strict multidimensional separation cmgf (d) > π/2 for
regular simplices (d ≥ 2) and symmetric cross-polytopes (d ≥ 3), peaking at d = 4. (d) Certified
⋆
log-MGF deficits ln E[et⟨a ,X⟩ ] − t2 /2 ≤ 0 for all t ≥ 0.

2.2

Lovász–Stein Random Covering and Single-Parent Tree Chaining

The standard deterministic packing-covering bound on a stationary metric space loses a factor
of 2 in the radius (N (X , d, r) ≤ 1/v(r/2)). Passing to T P removes this factor of 2 completely
via probabilistic covering.
Lemma 2.1 (Lovász–Stein Covering Bound for Finite Transitive Metric Spaces). Let (X , d) be
a finite metric space of cardinality M := |X | ≥ 1 admitting a transitive group of isometries, and
let v(r) := M −1 |B(x0 , r)| ∈ [M −1 , 1] for r ≥ 0. Then the covering number N (X , d, r) (minimum
S
cardinality of a subset N ⊂ X such that X = z∈N B(z, r)) satisfies
N (X , d, r) ≤

2 + ln M
.
v(r)

(24)

Proof. Since M v(r) = |B(x0 , r)| ≥ 1, we have ln(M v(r)) ≥ 0. Set k := ⌈ln(M v(r))/v(r)⌉ ≥ 0
S
and draw Z1 , . . . , Zk independently and uniformly from X . Let U := X \ kj=1 B(Zj , r) be the
random set of uncovered points. Then {Z1 , . . . , Zk } ∪ U is an r-net of X . For every x ∈ X ,
transitivity implies |B(x, r)| = M v(r), so
P(x ∈ U ) = 1 − v(r)

k

≤ e−kv(r) ≤ e− ln(M v(r)) =
7

1
.
M v(r)


Summing over all x ∈ X gives E[|U |] ≤ 1/v(r), hence there exists a realization with
N (X , d, r) ≤ k +

1
ln(M v(r))
1
2 + ln M
<
+1+
≤
,
v(r)
v(r)
v(r)
v(r)

using v(r) ≤ 1 in the final step.
Lemma 2.2 (Single-Parent Tree Chaining). Let (X , d) be a finite metric space of diameter D > 0,
let (Yx )x∈X be a centered 1-MGF-sub-Gaussian process, and let D = a0 ≥ a1 ≥ · · · ≥ aK ≥ 0 be
any sequence with aK < min{d(x, y) : x ̸= y}. Then
E sup Yx ≤
x∈X

K
q
√ X
2
ak−1 ln N (X , d, ak ).

(25)

k=1

Proof. For each 0 ≤ k ≤ K, choose an ak -net Nk ⊂ X of cardinality Nk := N (X , d, ak ); since
a0 = D we may take N0 = {x0 } (N0 = 1), and since aK < minx̸=y d(x, y) we have NK = X . For
each k ∈ {1, . . . , K} and each y ∈ Nk , fix a parent pk (y) ∈ Nk−1 with d(y, pk (y)) ≤ ak−1 (which
exists because Nk−1 is an ak−1 -net of X ).
For every x ∈ X , define recursively πK (x) := x and πk−1 (x) := pk (πk (x)) ∈ Nk−1 for
k = K, K − 1, . . . , 1, so π0 (x) = x0 . Telescoping gives
Yx − Yx0 =

K
X

Yπk (x) − Ypk (πk (x))


≤

k=1

K
X
k=1

max Yy − Ypk (y) .


y∈Nk

Notice that at level k, the maximum runs over at most Nk increments Yy − Ypk (y) , each satisfying
2 2

E[eλ(Yy −Ypk (y) ) ] ≤ eλ ak−1 /2 . By the standard Pisier–Jensen maximal bound, for any λ > 0,
E max Yy − Ypk (y)


y∈Nk

X  λ(Y −Y

λa2
ln Nk
1
E e y pk (y) ) ≤
ln
+ k−1 .
λ y∈N
λ
2

≤

k

√

Optimizing at√λ = 2 ln Nk /ak−1 (or letting λ → ∞ when Nk = 1) gives E maxy∈Nk (Yy −
Ypk (y) ) ≤ ak−1 2 ln Nk . Summing over k = 1, . . . , K and using E[Yx0 ] = 0 proves (25).
Proof of Theorem 1.1(a). Fix q > 1 (we will take q = e) and P ≥ 1. For any log-shift u ∈ [0, 1),
set a0 (u) := D and√ak (u) := Dq u−k for√k = 1, . . . , K, where K ≥ 1 is the smallest integer
with Dq 1−K < δ0 / P (so aK (u) < δ0 / P = dmin (T P , dP ) for every u ∈ [0, 1)). Note that
a0 (u) = D ≤ q a1 (u) since a1 (u) = Dq u−1 ≥ D/q, and ak−1 (u) = q ak (u)
√ 2. Applying
√
√ for all k ≥
Lemma 2.2 and Lemma 2.1 on (T P , dP ) (where M = |T |P ), and using A + B ≤ A + B, we
obtain for every u ∈ [0, 1):
s
√ K
X
2
1
1
E sup Xt = √ E sup Xx(P ) ≤ √
+ ln(2 + P ln |T |)
q ak (u) ln
vP (ak (u))
P x∈T P
P k=1
t∈T
≤

√

2q

K
X

ak (u)

q

gP (ak (u)) +

√

K
X

2q

k=1

!s

ak (u)

k=1

ln(2 + P ln |T |)
.
P

∞
1−k = Dq independently of P and u.
The geometric sum satisfies K
k=1 ak (u) ≤ D
k=1 q
q−1
Integrating over u ∈ [0, 1) and making the change of variable r = Dq u−k (dr = (ln q) r du,
covering (Dq −K , D] disjointly as k runs over 1, . . . , K and u ∈ [0, 1)) gives

P

√

2q
E sup Xt ≤
ln
q
t∈T

P

Z Dq
0

√
gP (r) dr +

2 Dq 2
q−1

s

ln(2 + P ln |T |)
.
P

Setting q = e (which minimizes q/ ln q at e) and taking lim inf P →∞ yields (7).
8


2.3

Tensor-Power Slepian–Borell–TIS Stationary Lower Bound

We first record two completely
uniform finite-m Gaussian lemmas whose additive
√ elementary,
P
constants vanish at rate O(1/ P ) on T .
Lemma 2.3 (Uniform Finite-m Lower Bound for Gaussian Maxima). There exists an explicit
constant C0 := 3 such that for every integer m ≥ 1 and i.i.d. standard normal random variables
Z1 , . . . , Zm ∼ N (0, 1),
√
E max Zj ≥ 2 ln m − C0 .
(26)
1≤j≤m

√
Proof. For 1 ≤ m ≤ 90, 2 ln m < 3 = C0 , while E max1≤j≤m Zj ≥ E[Z1 ] = 0, so (26) holds
√
trivially. Assume m ≥ 91, so L := 2 ln m > 3, and set u′ := L − ln(16L)
. Since x 7→ ln(16x)
is
L
x
ln 48
′
decreasing on [1, ∞) with value 3 < 1.30, we have u > L − 1.30 > 1.70, and u′2 + 1 < 2u′2 <
′2
u′
−u′2 /2 ≥ √ 1
2L2 . By the standard Mills ratio lower bound 1 − Φ(u′ ) ≥ √2π(u
e−u /2
′2 +1) e
2 2π L
(since u′ /(u′2 + 1) ≥ 1/(2L) for u′ ≥ 1 and u′ < L):
16
(ln(16L))2
m
′2
e−u /2 = √
exp −
m 1 − Φ(u ) ≥ √
2L2
2 2π L
2 2π

!

′ 

8
2
≥ √ e−1.30 /2 > 1.37.
2π

′

Hence P(max1≤j≤m Zj < u′ ) = Φ(u′ )m ≤ e−m(1−Φ(u )) < e−1.37 < 0.26 < 21 , so the median
of Mm := max1≤j≤m Zj satisfies Med(Mm ) ≥ u′ > L − 1.30. Because z 7→ max1≤j≤m zj is
1-Lipschitz on Rm with respect to the Euclidean norm, the one-sided Gaussian isoperimetric
2
inequality [1] gives P(Med(Mm ) − Mm ≥ t) ≤ 21 e−t /2 for all t ≥ 0, whence
Med(Mm ) − E[Mm ] ≤ E (Med(Mm ) − Mm )+


1
≤
2


√

Z ∞

e

−t2 /2

0

dt =

2π
< 0.63.
4

Therefore E[Mm ] > (L − 1.30) − 0.63 > L − 2 > L − 3 for every m ≥ 91.
Lemma 2.4 (Uniform Finite-m Borell–TIS Maximal Bound). Let s > 0 and let W1 , . . . , Wm be
2
2
real random variables satisfying P(Wj ≥ u) ≤ e−u /(2s ) for all u ≥ 0 and 1 ≤ j ≤ m. Then
r
√
π
E max Wj ≤ s 2 ln m +
s.
1≤j≤m
2

Proof. √
For m = 1, E[W1 ] ≤ 0∞ P(W1 ≥ u) du ≤
u0 := s 2 ln m > 0. By union bound,
R

E max Wj ≤ u0 +
1≤j≤m

Z ∞ 
u0

≤ u0 + m

p
R ∞ −u2 /(2s2 )
e
du = s π/2. For m ≥ 2, set
0


P max Wj ≥ u du ≤ u0 + m
1≤j≤m

Z ∞
u0

(27)

Z ∞
u0

2

2

e−u /(2s ) du

√
u −u2 /(2s2 )
s
2
2
e
du = u0 +
e−u0 /(2s ) = s 2 ln m + √
,
u0
u0
2 ln m
ms2

and since m ≥ 2 implies √2 1ln m ≤ √21ln 2 < 0.85 <

p

π/2, (27) holds for all m ≥ 1.

Lemma 2.5 (One-Step Stationary Fernique Increment on T P ). For P ≥ 1 and r ≥ 0, define
√
(P )
EP (r) := E supx∈BP (x0 ,r) Gx (independent of x0 ∈ T P by transitivity). Fix any ρ > 1 + 2,
√
any θ ∈ ( 2/ρ, 1 − 1/ρ), and any r > 0. Set s := r/ρ and δ := θr. Then
EP (r) − EP (s) ≥ (δ −
√
3θ
where C1 := √
+
2

√

2 s)

q

P gP (δ) − gP (r − s) − C1 r,

π/2
ρ .

9


(28)


Proof. Choose a maximal δ-separated subset {x1 , . . . , xm } ⊂ BP (x0 , r −s), meaning dP (xi , xj ) ≥
S
δ for all i ̸= j and BP (x0 , r − s) ⊂ m
j=1 BP (xj , δ). By transitivity and union bound on
cardinalities, vP (r − s) ≤ m vP (δ), hence
ln m ≥ ln


vP (r − s)
= P gP (δ) − gP (r − s) .
vP (δ)

If m = 1, then gP (δ) − gP (r − s) ≤ 0 (hence = 0 since δ < r − s), and EP (r) − EP (s) ≥ 0 ≥ −C1 r
trivially. Assume m ≥ 2. Since xj ∈ BP (x0 , r − s), the triangle inequality gives BP (xj , s) ⊂
(P )
(P )
BP (x0 , r) for every j = 1, . . . , m. Writing Yj := supx∈BP (xj ,s) (Gx − Gxj ), transitivity yields
E[Yj ] = EP (s) for all j, and
sup
x∈BP (x0 ,r)

)
)
G(P
≥ max G(P
x
xj + Yj
1≤j≤m


)
≥ EP (s) + max G(P
xj − max EP (s) − Yj .


1≤j≤m

1≤j≤m

We bound the two maxima separately:
√
√
(P )
(P )
1. For all i ̸= j, ∥Gxi − Gxj ∥L2 = dP (xi , xj ) ≥ δ = ∥(δ/ 2)Zi − (δ/ 2)Zj ∥L2 for i.i.d.
Zj ∼ N (0, 1). By the Sudakov–Fernique (Slepian) comparison inequality [3, 10] and
Lemma 2.3,
√
δ
3δ
)
E max G(P
xj ≥ √ E max Zj ≥ δ ln m − √ .
1≤j≤m
1≤j≤m
2
2
(P )

(P )

2. For each j, the centered Gaussian process (Gx − Gxj )x∈BP (xj ,s) has maximum pointwise
variance supx∈BP (xj ,s) dP (x, xj )2 ≤ s2 . By the Borell–TIS Gaussian concentration inequal2

2

ity [1, 10], Wj := EP (s) − Yj satisfies P(Wj ≥ u) ≤ e−u /(2s ) for all u ≥ 0. Applying
Lemma 2.4 gives
r
√ √

π
E max EP (s) − Yj ≤ 2 s ln m +
s.
1≤j≤m
2
√
√
Combining both bounds and noting δ − 2 s = (θ − 2/ρ)r > 0 yields (28).
√
√
Proof of Theorem 1.1(b)–(c). Fix ρ > 1 + 2 and θ ∈ ( 2/ρ, 1 − 1/ρ). For any P ≥ 1 and
u ∈ [0, 1), define the bi-infinite geometric ladder rk (u) := Dρu−k (k ∈ Z). Observe two boundary
facts:
• Set kmin := −⌈logρ (1/θ)⌉ ≤ 0. For every k ≤ kmin and every u ∈ [0, 1), we have
θrk (u) = θDρu−k ≥ θDρ⌈logρ (1/θ)⌉ ≥ D, hence also (1 − 1/ρ)rk (u) > θrk (u) ≥ D and
rk (u) > D. In particular EP (rkmin (u)) = EP (D) = E supT P G(P ) , while gP (θrk (u)) =
gP ((1 − 1/ρ)rk (u)) = 0 for all k ≤ kmin .
√
√
• Set KP (u) := ⌊logρ (D P /δ0 )+u⌋ ≥ 0. For every k ≥ KP (u)+1, we have rk (u) < δ0 / P =
dmin (T P , dP ), so the ball BP (x0 , rk (u)) = {x0 } is a singleton; hence EP (rKP (u)+1 (u)) = 0,
√
while for all k ≥ KP (u) + 1 both θrk (u) and (1 − 1/ρ)rk (u) lie strictly below δ0 / P , giving
gP (θrk (u)) = gP ((1 − 1/ρ)rk (u)) = ln |T | and difference 0.
Applying Lemma 2.5 to the finitely many active indices k ∈ {kmin , . . . , KP (u)} and telescoping the
PKP (u)
exact identity EP (D) = EP (rkmin (u)) − EP (rKP (u)+1 (u)) = k=k
(EP (rk (u)) − EP (rk+1 (u)))
min
gives
EP (D) ≥


√ 
KP (u)
q
X

2 X
θ−
rk (u) P gP (θrk (u)) − gP ((1 − 1/ρ)rk (u)) − C1
rk (u).
ρ k∈Z
k=k
min

10


2−kmin

The error sum is bounded uniformly in P and u by k≥kmin Dρ1−k = Dρρ−1 =: C2 (D, ρ, θ) <
√
∞. Dividing by P , using (23), and integrating over u ∈ [0, 1) (via r = Dρu−k , dr = (ln ρ) r du)
yields
√
Z

θ − 2/ρ ∞ q
C1 C2
E sup Gt ≥
gP (θr) − gP (1 − 1/ρ)r dr − √ .
ln ρ
P
0
t∈T
√
√
√
Now apply the elementary inequality A − B ≥ A − B for all A ≥ B ≥ 0 (verified
algebraically as (a − b)2 ≤ a2 − b2 in Lean sub_sq_le_sq_sub):
P

Z ∞q
0

gP (θr) − gP (1 − 1/ρ)r dr ≥


=
Setting a :=

Z ∞q
0


Z ∞q

gP (θr) dr −

1
1
−
θ 1 − 1/ρ

0

Z D q
0

√

gP (1 − 1/ρ)r dr


gP (x) dx.

2/ρ and b := 1 − 1/ρ, the prefactor is ln1ρ (θ − a) 1θ − 1b . By AM–GM (formalized
√
in Lean fernique_theta_opt_alg), its maximum over θ ∈ (a, b) is attained at θ = ab, with
value
q √ 2

p
2
2
1
−
ρ−1
(1 − a/b)
CFern (ρ) :=
=
.
ln ρ
ln ρ
√
Thus for every P ≥ 1 and every ρ > 1 + 2,


E sup Gt ≥ CFern (ρ)
t∈T

Z Dq

C1 C2
gP (r) dr − √ .
P

0

(29)

Taking lim supP →∞ and then supρ>1+√2 yields (8). Moreover, combining (29) directly with the
fixed-P upper bound from the proof of part (a) eliminates
√
e 2
E sup Xt ≤
E sup Gt + OT,ρ 
CFern (ρ) t∈T
t∈T

RD p
0

s

gP (r) dr before taking any limit:


ln P 
P

∀ P ≥ 1.

Letting P → ∞ and optimizing over ρ (certified at the explicit rational ρ0 = 29792656/106 in
Certificate C01) proves (10).

3

Proof of Theorem 1.2: Self-Contained Stationary Lifting

To keep our proof of Theorem 1.2 completely self-contained without importing unrefereed
results as black boxes, we present the full stationary lifting from [5, 11] adapted to the MGF
assumption (6), highlighting why MGF sub-Gaussianity incurs zero tensorization constant loss.
For a finite set T , a centered integrable process Y = (Yt )t∈T with law PY on RT , and a
probability measure µ on T , define Fernique’s coupling functional
F(PY , µ) := sup E[YZ ],
(Y,Z)

where the supremum ranges over all couplings of Y ∼ PY and Z ∼ µ.
Lemma 3.1 (Variational ShiftR Identity and Continuity). Let T be finite and let PY be a
probability measure on RT with ∥y∥∞ PY (dy) < ∞.
(a) For every shift vector m = (mt )t∈T ∈ RT ,
h

i

E sup(Yt + mt ) =
t∈T

sup

n

µ∈P(T )

11

F(PY , µ) +

X
t∈T

o

mt µ({t}) .


(b) For any probability measures PY , PY ′ on RT and µ ∈ P(T ), |F(PY , µ) − F(PY ′ , µ)| ≤
W1 (PY , PY ′ ), where W1 is the 1-Wasserstein distance with respect to ∥ · ∥∞ .
(c) For any µ, µ′ ∈ P(T ) and any r > 0,
|F(PY , µ) − F(PY , µ′ )| ≤ 2r∥µ − µ′ ∥TV + 2E[∥Y ∥∞ 1∥Y ∥∞ >r ];
hence µ 7→ F(PY , µ) is continuous on P(T ).
Proof. (a) For any coupling (Y, Z) with Z ∼ µ, YZ + mZ ≤ supt∈T (Yt + mt ), giving ≥. Equality
is attained by taking Z ∈ arg maxt∈T (Yt + mt ) and setting µ := Law(Z).
(b) For any coupling (Y, Y ′ ) of PY , PY ′ and any coupling with Z ∼ µ, E[YZ ] − E[YZ′ ] ≤
E[∥Y − Y ′ ∥∞ ]; taking suprema over Z and infimum over (Y, Y ′ ) yields the W1 -Lipschitz bound.
(c) Fix any coupling (Y, Z) of (PY , µ) and extend it by a maximal coupling (Z, Z ′ ) of
(µ, µ′ ) satisfying P(Z ̸= Z ′ ) = ∥µ − µ′ ∥TV (using the gluing lemma on the finite space T ).
Since |YZ − YZ ′ | ≤ 2∥Y ∥∞ 1{Z̸=Z ′ } ≤ 2r 1{Z̸=Z ′ } + 2∥Y ∥∞ 1{∥Y ∥∞ >r} , taking expectations gives
E[YZ ] ≤ E[YZ ′ ] + 2r∥µ − µ′ ∥TV + 2E[∥Y ∥∞ 1{∥Y ∥∞ >r} ]. Taking the supremum over couplings of
(PY , µ) and reversing the roles of µ, µ′ yields the inequality; since E[∥Y ∥∞ ] < ∞, letting r → ∞
after ∥µ − µ′ ∥TV → 0 proves continuity.
Proposition 3.2 (Birkhoff–Wasserstein Stationary Lifting [5, 11]). Let µ ∈ P(T ) have rational
P
weights µ({t}) = kt /K (kt ∈ N≥0 , t∈T kt = K). For each N ≥ 1, let TN (µ) ⊂ T N K be the set
of all tuples s = (s1 , . . . , sN K ) in which each t ∈ T appears exactly N kt times. Let Y (1) , Y (2) , . . .
be i.i.d. copies of Y ∼ PY , and define the process on TN (µ) by
Yes(N ) := √

K
X
1 N
Ys(i)
N K i=1 i

(s ∈ TN (µ)).

Then the symmetric group SN K acts transitively on TN (µ) preserving the law of Ye (N ) , and
F(PY , µ) = lim √
N →∞

h
i
1
E sup Yes(N ) .
N K s∈TN (µ)

(30)

Proof. Transitivity of SN K on TN (µ) and law-invariance of Ye (N ) follow immediately from
exchangeability of the i.i.d. copies Y (i) . Fix a reference tuple s◦ ∈ TN (µ) and let PbN K :=
1 PN K
T
b
i=1 δY (i) be the empirical measure on R . Any coupling of PN K with µ is represented
NK
by an N K × N K doubly stochastic matrix Π assigning probability N1K Πij to (Y (i) , s◦j ). By
Birkhoff’s theorem (every doubly stochastic matrix is a convex combination of permutation
matrices),
F(PbN K , µ) =

K
K
X
X
1 N
1 N
1
(i)
(i)
Πij Ys◦ = max
Ys◦ = √
sup Yes(N ) .
j
σ(i)
σ∈SN K N K
Π doubly stoch. N K
N K s∈TN (µ)
i,j=1
i=1

max

By the strong law of large numbers, PbN K → PY weakly a.s. Rand ∥y∥∞ PbN K (dy) → E[∥Y ∥∞ ]
a.s., whence W1 (PbN K , PY ) → 0 a.s. Since W1 (PbN K , PY ) ≤ ∥y∥∞ PbN K (dy) + E[∥Y ∥∞ ], uniform integrability yields convergence in L1 . Taking expectations and applying Lemma 3.1(b)
proves (30).
R

⋆ F(P , µ)
Proof of Theorem 1.2. (a) By Lemma 3.1(a), (11) reduces to showing F(PX , µ) ≤ CDF
G
for every µ ∈ P(T ), since F(PcG , µ) = c F(PG , µ) for c > 0. By Lemma 3.1(c) and density of
rational probability measures on the finite set T , it suffices to prove this when µ has rational
weights kt /K.

12


e (N ) and G
e (N ) on TN (µ) as in
For each N ≥ 1, form the stationary lifted processes X
e (N ) is
Proposition 3.2. The canonical metric of G
)
e (N ) − G
e (N
G
s
s′
L2

dN (s, s′ ) =

K
X
1 N
d(si , s′i )2
N K i=1

=

!1/2

.

e (N ) obeys the exact same
Crucially, because X obeys the MGF bound (6), the lifted process X
1-MGF-sub-Gaussian bound with respect to dN with constant 1 (zero Vershynin loss):
) 
e (N ) −X
e (N
′ )

E eλ(Xs


s

=

N
K
Y

√

 (λ/ N K)(Xsi −Xs′ ) 

Ee

i

N
K
Y

≤

i=1

2

′ 2

2

′ 2

eλ d(si ,si ) /(2N K) = eλ dN (s,s ) /2 .

i=1

e (N ) , G
e (N ) ) on TN (µ) gives E sup
e (N ) ≤ C ⋆ E sup
e (N )
Applying Theorem 1.1(c) to (X
TN (µ) X
TN (µ) G
DF
√
for every N ≥ 1. Dividing by N K and letting N → ∞ via Proposition 3.2 proves F(PX , µ) ≤
⋆ F(P , µ), establishing (11).
CDF
G
(b) Let X ∈ Rd be 1-MGF-sub-Gaussian and let f : Rd → R be any convex function
⋆ G)] < ∞. If f (x) = max
d
with E[f (CDF
t∈T (⟨t, x⟩ + mt ) for a finite subset T ⊂ R , setting
Xt := ⟨t, X⟩ and Gt := ⟨t, G⟩ gives d(s, t) = ∥s − t∥2 and E[eλ(Xs −Xt ) ] = E[e⟨λ(s−t),X⟩ ] ≤
2
2
⋆ G)]. For a general convex f : Rd → R,
eλ ∥s−t∥2 /2 , so (11) immediately yields E[f (X)] ≤ E[f (CDF
choose a supporting affine function ℓ0 (x) = ⟨a0 , x⟩ + b0 ≤ f (x) and an increasing sequence
fk (x) = max1≤j≤k (⟨aj , x⟩ + bj ) ↑ f (x) pointwise with f1 = ℓ0 . Then fk (x) − ℓ0 (x) ≥ 0 increases
⋆ G)], monotone convergence
monotonically to f (x) − ℓ0 (x), and since E[ℓ0 (X)] = b0 = E[ℓ0 (CDF
⋆ G)]. Finally, Strassen’s theorem [8] yields the martingale coupling
gives E[f (X)] ≤ E[f (CDF
⋆
X = CDF E[G | X].

4

Proof of Theorem 1.3: Exact Sharp Tail-to-MGF Equivalence

4.1

Proof of Theorem 1.3(a): Exact Symmetric Sharp Constant
2

Let X be a symmetric real random variable satisfying P(|X| > t) ≤ sG (t) = min(1, 2e−t /2 )
for all t ≥ 0, and let Xsym be the symmetric random variable with P(|Xsym | > t) = sG (t). By
P
λ2k
2k
symmetry, E[eλX ] = E[cosh(λX)] = ∞
k=0 (2k)! E[|X| ]. For every integer k ≥ 1, layer-cake
integration yields
E[|X| ] =
2k

Z ∞
0

2k t

2k−1

P(|X| > t) dt ≤

Z ∞
0

2k ] in exact closed form. With t =
We evaluate E[Xsym
0
2
(t0 /2 = ln 2):
2k
E[Xsym
] = t2k
0 +2

Z ∞
t0

√

2 ln 2 and the substitution u = t2 /2

2

2k t2k−1 e−t /2 dt = (2 ln 2)k + 2 · 2k k

= (2 ln 2)k + 2 · 2k k! e− ln 2
where ek (x) :=

2k
2k t2k−1 sG (t) dt = E[Xsym
].

Z ∞
ln 2

uk−1 e−u du

k−1
X

k
X
(ln 2)j
(ln 2)j
= 2k k!
= 2k k! ek (ln 2),
j!
j!
j=0
j=0

j
x
j=0 x /j! is the k-th Taylor partial sum of e . Now compare each term of
2k ]

P∞ E[Xsym
P
(1+ln 2)k 2k
E[cosh(λXsym )] = k=0 (2k)! λ2k against exp (1 + ln 2)λ2 = ∞
λ :
k=0
k!

Pk

• For k = 0: 1 = 1.
1

1

2)
2)
= 1 + ln 2 = (1+ln
(exact equality!).
• For k = 1: 2 ·1! (1+ln
2!
1!

13


• For every k ≥ 2: we have ek (ln 2) < eln 2 = 2, and the elementary binomial bound 2k (k!)2 ≤
(2k)! (formalized universally in Lean pow2_mul_fact_sq_le_fact_two, since 2k
=
k
Qk k+j
k ), together with 2 < (1 + ln 2)2 ≈ 2.8668 (Lean one_plus_ln2_sq_gt_two),
2
≥
j=1 j
gives
2k k! ek (ln 2)
2 · 2k k!
2
(1 + ln 2)2
(1 + ln 2)k
<
≤
<
≤
.
(2k)!
(2k)!
k!
k!
k!
2+2 ln 2 2
λX
Summing over
λ for all λ ∈ R. Sharpness
sym )] ≤ exp
2
√ k ≥ 0 proves E[e ] ≤ E[cosh(λX
2
⋆
of σsym = 2 + 2 ln 2 follows from limλ→0 λ2 ln E[cosh(λXsym )] = Var(Xsym ) = 2 + 2 ln 2.


4.2

Proof of Theorem 1.3(b)–(c): Bang-Bang Global Optimality and Certification

First, verify existence and uniqueness of r⋆ . Let F (r) := r∞ 2t2 e−t /2 dt for r ≥ t0 . Integration
√
2
by parts yields the closed form F (r) = 2re−r /2 + 2 2π(1 − Φ(r)), which
√ is continuous and
strictly decreasing on [t0 , ∞) with F (t0 ) = M1 := E[|Xsym |] = t0 + 2 2π(1 − Φ(t0 )) and
limr→∞ F (r) = 0. Hence (14) has a unique root r⋆ ∈ (t0 , ∞) (enclosed in Certificate C03 to 18
2
digits as r⋆ = 1.80333838968402637 . . . ). By construction, X ⋆ has Lebesgue density 2te−t /2 on
2

R

d

[−r⋆ , −t0 ] ∪ [r⋆ , ∞) (where x = −t on [−r⋆ , −t0 ]), so |X ⋆ | = |Xsym | and
E[X ⋆ ] =

Z ∞
r⋆

2

2t2 e−t /2 dt −

Z r⋆
t0

2

2t2 e−t /2 dt = F (r⋆ ) − M1 − F (r⋆ ) = 0.


Lemma 4.1 (Simultaneous Bang-Bang Optimality and Uniqueness for All λ > 0). For every
centered 1-tail-sub-Gaussian real random variable X and every λ > 0,
E eλX


⋆

(31)

≤ E eλX ,


d

with equality if and only if X = X ⋆ .
2k

⋆)
u
Proof. Fix λ > 0 and define the Lagrange multiplier µ := sinh(λr
. Since sinh(u)
= ∞
k=0 (2k+1)!
r⋆
u
is strictly increasing on (0, ∞) with limit 1 at 0, we have µ > λ. Define ϕµ (x) := eλx − µx on R,
and set hλ (t) := max{ϕµ (t), ϕµ (−t)} for t ≥ 0. Observe:

P

⋆)
1. For all t > 0, ϕµ (t) − ϕµ (−t) = 2 sinh(λt) − 2µt = 2t sinh(λt)
− sinh(λr
, which is strictly
t
r⋆
negative on (0, r⋆ ) and strictly positive on (r⋆ , ∞). Hence hλ (t) = ϕµ (−t) on [0, r⋆ ] and
hλ (t) = ϕµ (t) on [r⋆ , ∞).


d
2. On [0, r⋆ ], dt
ϕµ (−t) = −λe−λt + µ ≥ −λ + µ > 0.
⋆)
d
3. On [r⋆ , ∞), dt
ϕµ (t) = λeλt − µ ≥ λeλr⋆ − sinh(λr
> 0, because ueu > sinh u for all u > 0
r⋆
d
(indeed, du
(ueu − sinh u) = ueu + eu − cosh u = ueu + sinh u > 0 on (0, ∞) and the value
at u = 0 is 0).

Therefore hλ : [0, ∞) → R is continuous, piecewise C 1 , and strictly increasing on [0, ∞) with
h′λ (t) > 0 everywhere on (0, ∞) \ {r⋆ }, and by definition of X ⋆ we have ϕµ (X ⋆ ) = hλ (|X ⋆ |)
d

almost surely. Because |X| ⪯st |Xsym | = |X ⋆ | and E[X] = E[X ⋆ ] = 0,
E eλX


⋆

= E ϕµ (X) ≤ E hλ (|X|) ≤ E hλ (|X ⋆ |) = E ϕµ (X ⋆ ) = E eλX .


For uniqueness, suppose equality holds for some λ > 0. Then both intermediate inequalities
must be equalities. First, by integration by parts,
0 = E hλ (|X ⋆ |) − hλ (|X|) =


Z ∞
0

14

P(|X ⋆ | > t) − P(|X| > t) h′λ (t) dt.


Since the integrand is nonnegative and h′λ (t) > 0 for all t ∈ (0, ∞) \ {r⋆ }, right-continuity of
d

survival functions forces P(|X| > t) = P(|X ⋆ | > t) = sG (t) for all t ≥ 0, so |X| = |X ⋆ | (and in
particular P(|X| = r⋆ ) = 0 because |X ⋆ | is continuous). Second, E[hλ (|X|) − ϕµ (X)] = 0 with
hλ (|x|) ≥ ϕµ (x) forces ϕµ (X) = hλ (|X|) a.s. Since ϕµ (t) < ϕµ (−t) on (0, r⋆ ) and ϕµ (t) > ϕµ (−t)
on (r⋆ , ∞), this forces X = −|X| a.s. on {|X| < r⋆ } and X = +|X| a.s. on {|X| > r⋆ }, whence
d

X = X ⋆.
⋆

⋆
Global Certification of (σtail→mgf
)2 over λ ∈ (0, ∞) (Certificate C03). Let M (λ) := E[eλX ]
and S(λ) := λ22 ln M (λ). For any interval [a, b] ⊂ [t0 , ∞) and s ∈ R, repeated integration by
R
2
parts evaluates the moment integrals Ik (a, b, s) := ab tk e−t /2+st dt (k = 0, 1, 2, 3) in closed form:

I0 (a, b, s) =

√

2

2π es /2 Φ(b − s) − Φ(a − s) ,


b

2

I1 (a, b, s) = −e−t /2+st a + sI0 (a, b, s),


b

2

I2 (a, b, s) = −te−t /2+st a + I0 (a, b, s) + sI1 (a, b, s),


b

2

I3 (a, b, s) = −t2 e−t /2+st a + 2I1 (a, b, s) + sI2 (a, b, s).


Then M (λ) = 2I1 (t0 , r⋆ , −λ) + 2I1 (r⋆ , ∞, λ) and M ′′ (λ) = 2I3 (t0 , r⋆ , −λ) + 2I3 (r⋆ , ∞, λ). We
certify S(λ) < Sub := 3523094
on the entire half-line (0, ∞) in three exhaustive regions:
106
2

3

1
1. Small λ ∈ (0, λmin ] with λmin = 100
: Using eλx ≤ 1 + λx + λ2 x2 + λ6 |x|3 eλ|x| , E[X ⋆ ] = 0,
E[(X ⋆ )2 ] = 2 + 2 ln 2, and Cauchy–Schwarz,

E |Xsym |3 eλmin |Xsym | ≤


6
E[Xsym
] E e2λmin |Xsym |


1/2

= M3,ub ,

2

6 ] = 48 e (ln 2) and E[e2λmin |Xsym | ] ≤ 2e4(1+ln 2)λmin by Theorem 1.3(a). Comwhere E[Xsym
3
bined with ln(1 + u) ≤ u, this gives S(λ) ≤ 2 + 2 ln 2 + λmin
3 M3,ub < 3.45 < Sub .

2. Large λ ∈ [λmax , ∞) with λmax = 4: Since M (λ) ≤ E[eλ|Xsym | ] ≤ 2E[cosh(λXsym )] ≤
2
2e(1+ln 2)λ ,
S(λ) ≤ 2 + 2 ln 2 +

2 ln 2
ln 2
≤ 2 + 2 ln 2 +
< 3.473 < Sub .
2
λ
8

3. Compact region [1/100, 4]: Set g(λ) := ln M (λ) − S2ub λ2 , so S(λ) < Sub ⇐⇒ g(λ) < 0.
On any subinterval [a, b] ⊂ [1/100, 4], M is strictly increasing (M ′ (0) = 0, M ′′ > 0), so
g ′′ (λ) =

M ′′ (λ)
−
M (λ)


M ′ (λ)
M (λ)

2

− Sub ≤

2I3 (t0 , r⋆ , −a) + 2I3 (r⋆ , ∞, b)
− Sub =: Ka,b .
M (a)

2
max(0,Ka,b )
(λ − a)(λ − b) is convex on [a, b] and −(λ − a)(λ − b) ≤ (b−a)
2
4
max(0,Ka,b )
(Lean quadratic_secant_arch), we have max[a,b] g ≤ max{g(a), g(b)}+
(b−a)2 .
8

Because λ 7→ g(λ) −

Adaptive bisection certifies max[a,b] g < 0 across [1/100, 4] in just 47 leaves (Certificate C03),
⋆
while evaluating S at λ0 = 26723347/108 certifies (σtail→mgf
)2 > 3.52309309.

Finally, for part (c), if X ∈ Rd is 1-tail-sub-Gaussian, then every one-dimensional projection
⋆
⟨v, X⟩ (v ∈ S d−1 ) is centered 1-tail-sub-Gaussian, so X/σtail→mgf
is 1-MGF-sub-Gaussian (and
sym,∞
⋆
⋆ C ⋆ < 39.64 and
X/σsym if X is symmetric). Applying Theorem 1.2(b) yields ctail
≤ σsym
DF
∞
⋆
⋆
ctail ≤ σtail→mgf CDF < 40.43.

15


4.3

Proof of Theorem 1.3(d): Exact 1D Symmetric Tail Constant

Let X be any symmetric 1-tail-sub-Gaussian real random variable. For every convex f : R → R,
symmetry gives E[f (X)] = E[f˜(|X|)] where f˜(u) := 12 (f (u)+f (−u)) is convex and nondecreasing
on [0, ∞). Since |X| ⪯st |Xsym |, we have E[f (X)] ≤ E[f (Xsym )], so X ⪯cx Xsym universally.
Hence csym
tail (1) = inf{c > 0 : Xsym ⪯cx cG}.
p
Testing f (x) = |x| gives the lower bound csym
(1) ≥ c⋆ := E[|Xsym |]/E[|G|] = π/2 t0 +
tail
√
√
√

2 2π(1 − Φ(t0 )) = π ln 2 + 2π(1 − Φ( 2 ln 2)) = 2.22660546 . . . (enclosed in Certificate C02).
To prove Xsym ⪯cx c⋆ G, by Strassen’s theorem for symmetric laws on R it suffices to verify
Z ∞

D(u) := E (c⋆ |G|−u)+ −E (|Xsym |−u)+ =


u


2 1−Φ(t/c⋆ ) −sG (t) dt ≥ 0


∀ u ≥ 0.

Clearly D(0) = c⋆ E[|G|] − E[|Xsym |] = 0 and limu→∞ D(u) = 0. On (0, t0 ], sG (u) = 1 >
2
2(1−Φ(u/c⋆ )), so D′ (u) = sG (u)−2(1−Φ(u/c⋆ )) > 0. On [t0 , ∞), write D′ (u) = 2e−u /2 (1−h(u))
2
where h(u) := eu /2 (1 − Φ(u/c⋆ )). Using the standard Mills lower bound 1 − Φ(z) > z 2z+1 ϕ(z)
(z > 0) with z = u/c⋆ ,
2

′

h (u) = e

u2 /2


1
eu /2 ϕ(u/c⋆ )
u 1 − Φ(u/c⋆ ) − ϕ(u/c⋆ ) >
c⋆
c⋆

!

c2⋆ u2
−1 .
u2 + c2⋆


c2 t2

2 2

u
⋆ 0
Since u 7→ uc2⋆+c
2 is increasing on [t0 , ∞) and at u = t0 takes the value t2 +c2 > 1.08 > 1 (verified
⋆

0

⋆

in Certificate C02 and Lean headline_mills_single_crossing_gt_one), we have h′ (u) > 0
on [t0 , ∞). Because h(t0 ) = 2(1 − Φ(t0 /c⋆ )) < 1 and limu→∞ h(u) = +∞, D′ (u) changes sign
exactly once on (0, ∞), from positive to negative. Combining this with D(0) = limu→∞ D(u) = 0
proves D(u) > 0pfor all u > 0, establishing Xsym ⪯cx c⋆ G and (18). Strict non-factorization
⋆
csym
tail (1) < σsym π/2 < c0 is verified in C02 and Lean headline_c_tail_sym_1d_strict_
nonfactor.

5

Proof of Theorem 1.4: Strict Multidimensional Separation

We first record the elementary monotonicity of all convex-order constants in the dimension d.
Lemma 5.1 (Dimensional Monotonicity). For every integer d ≥ 1, cmgf (d) ≤ cmgf (d + 1) and
sym
sym
sym
csym
mgf (d) ≤ cmgf (d + 1) (and likewise ctail (d) ≤ ctail (d + 1) and ctail (d) ≤ ctail (d + 1)).
Proof. Let ι : Rd ,→ Rd+1 , ι(x) := (x, 0), and π : Rd+1 → Rd , π(x, xd+1 ) := x. If X is
1-MGF-sub-Gaussian in Rd , then for any v = (v ′ , vd+1 ) ∈ Rd+1 we have ∥v ′ ∥2 ≤ ∥v∥2 , so
′
′ 2
2
E[e⟨v,ι(X)⟩ ] = E[e⟨v ,X⟩ ] ≤ e∥v ∥2 /2 ≤ e∥v∥2 /2 ; hence ι(X) is 1-MGF-sub-Gaussian in Rd+1 (and
similarly for 1-tail-sub-Gaussianity and central symmetry). If ι(X) ⪯cx cGd+1 with Gd+1 ∼
N (0, Id+1 ), then for every convex f : Rd → R the composition f ◦ π is convex on Rd+1 , giving
E[f (X)] = E[(f ◦ π)(ι(X))] ≤ E[(f ◦ π)(cGd+1 )] = E[f (cGd )]. Taking the infimum over c yields
cmgf (d) ≤ cmgf (d + 1).

5.1

Dimension d = 2: Regular Equilateral Triangle and Newton Identities

Let vk := (cos(2πk/3), sin(2πk/3)) ∈ S 1 (k = 0, 1, 2), and let X = RvI with I ∼ Unif{0, 1, 2}
and R > 0.
Lemma 5.2 (Newton-Identities Maximization of Triangle Power Sums). For every angle
ϕ ∈ R, every integer m ≥ 0, and zk (ϕ) := cos(ϕ − 2πk/3) (k = 0, 1, 2), the power sum
P
pm (ϕ) := 2k=0 zk (ϕ)m is maximized at ϕ = 0:
 1 m

pm (ϕ) ≤ pm (0) = 1 + 2 −

2

16

for all ϕ ∈ R, m ≥ 0.

(32)


Consequently, for all a ∈ S 1 and all t ≥ 0,
E etR⟨a,vI ⟩ ≤ Φ3 (t; R) :=


1 tR 2 −tR/2
e + e
.
3
3

(33)

Proof. The elementary symmetric polynomials of (z0 (ϕ), z1 (ϕ), z2 (ϕ)) satisfy the classical trigonometric identities e1 = z0 +z1 +z2 = 0, e2 = z0 z1 +z1 z2 +z2 z0 = − 43 , and e3 = z0 z1 z2 = 14 cos(3ϕ) ∈
[− 41 , 14 ]. Hence p0 = 3, p1 = 0, p2 = 23 , and Newton’s identities give the linear recurrence
pm+3 (ϕ) =

3
cos(3ϕ)
pm+1 (ϕ) +
pm (ϕ)
4
4

(m ≥ 0).

Clearing denominators via Pm (c) := 4m pm (ϕ) with c = cos(3ϕ) ∈ [−1, 1] yields P0 = 3, P1 = 0,
P2 = 24, and Pm+3 (c) = 12Pm+1 (c) + 16cPm (c) (Lean triNewtonPoly_recurrence). By
induction on m, every Pm (c) is a polynomial in c with nonnegative coefficients. Since |c| ≤ 1,
each monomial satisfies cj ≤ 1, so Pm (c) ≤ Pm (1) for all c ∈ [−1, 1] (Lean triNewtonPoly_max_
m
at_one), proving (32). Multiplying by (tR)
3·m! ≥ 0 and summing over m ≥ 0 yields (33).
Proof of Theorem 1.4(a). Put R3 := 135955/100000. By Lemma 5.2 and symmetry t 7→ −t
2
(since −a ∈ S 1 ), X = R3 vI is 1-MGF-sub-Gaussian if and only if Φ3 (t; R3 ) ≤ et /2 for all t ≥ 0.
We certify this globally over [0, ∞) in Certificate C04:
2

2

3

• On (0, ta ] with ta = 1/10: using et /2 ≥ 1 + t2 /2, etR3 ≤ 1 + tR3 + (tR23 ) + (tR63 ) eta R3 ,
2

2

and the alternating bound e−tR3 /2 ≤ 1 − tR2 3 + (tR83 ) , we get (et /2 − Φ3 (t; R3 ))/t2 ≥
R2

t R3

( 21 − 43 ) − a18 3 eta R3 > 0.0218 > 0.
2

• On [2R3 , ∞): t2 /2 ≥ tR3 gives Φ3 (t; R3 ) ≤ 31 etR3 + 23 ≤ etR3 ≤ et /2 .
2

• On [1/10, 2R3 ]: adaptive 35-digit interval subdivision verifies et /2 − Φ3 (t; R3 ) > 0 across
15,434 leaves.
Now test the convex function f (x) := maxk=0,1,2 ⟨vk , x⟩. For X = R3 vI , f (X) = R3 almost
surely. For G ∼ N (0, I2 ) in
p polar coordinates G = (RG cos θ, RG sin θ) with independent
RG ∼ Rayleigh(1) (E[RG ] = π/2) and θ ∼ Unif[−π, π), 3-fold symmetry gives
√
r
r
Z
3 π/3
π 3 3
27
E[f (G)] = E[RG ] ·
cos θ dθ =
·
=
.
2π −π/3
2 2π
8π
Therefore cmgf (d) ≥ cmgf (2) ≥ E[f (X)]/E[f (G)] = R3 8π/27 > 1.311696 > π/2 for all d ≥ 2
by Lemma 5.1 (certified in C04 and Lean headline_d2_triangle_gt_sqrt_pi_2).
p

5.2

p

Dimensions d = 3 and d = 4: Symmetric Cross-Polytopes

For any d ≥ 1 and R > 0, let X = εReI with independent ε ∼ Unif{±1} and I ∼ Unif{1, . . . , d}.
For every unit vector a = (a1 , . . . , ad ) ∈ S d−1 and every t ∈ R, expanding cosh and applying
Pd
Pd
2 k
2 k
i=1 (ai ) ≤ ( i=1 ai ) = 1 for all k ≥ 1 (formalized in Lean listPowSum_le_pow_listSum)
gives
 t⟨a,X⟩ 

Ee

d X
∞
∞
1X
(tR)2k 2 k
1X
(tR)2k
d−1 1
=
(ai ) ≤ 1 +
=
+ cosh(tR).
d i=1 k=0 (2k)!
d k=1 (2k)!
d
d

(34)

√
Proof of Theorem√1.4(b)–(c). Part (b) (d = 3, R = 3, completely
computer-free):
√
2
2
1
t
By (34), X = ε 3 eI is 1-MGF-sub-Gaussian once 3 + 3 cosh( 3 t) ≤ e /2 for all t ∈ R.
k−1
Comparing coefficients of t2k reduces this to 3(2k)! ≤ 2k1k! , i.e. 2k k! 3k−1 ≤ (2k)! for all k ≥ 1,
which holds with exact equality at k = 1, 2 and strictly for all k ≥ 3 by elementary induction:
17


passing from k to k + 1 multiplies the left-hand side by 6(k + 1) and the right-hand side by
(2k + 2)(2k + 1) ≥ 6(k + 1) for all k ≥ 1 (formalized in Lean octahedron_taylor_domination).
We next evaluate E[∥G∥∞,3 ] in exact closed form. By symmetry of (|G1 |, |G2 |, |G3 |),
r

E ∥G∥∞,3 = 3


2
π

Z ∞

−u2 /2

ue
0

2

u 2
erf √
du.
2


2

Integrating
by parts
with ue−u /2 du = −d(e−u /2 ) (both boundary terms vanish) and using
√
p
2
d
2/π e−u /2 yields
du erf(u/ 2) =
r

E ∥G∥∞,3 = 3


2
·2
π

r

2
π

Z ∞
0

u
12
1
2
e−u erf √ du =
J √ ,
π
2
2


R
2
where J(a) := 0∞ e−u erf(au) du. Since J(0) = 0 and differentiating under the integral sign
2 R∞
1
1
′
−(1+a2 )u2

gives J (a) = √π

0

du = √π(1+a2 ) , we have J(a) = √π arctan(a), and hence

ue

1
12
E ∥G∥∞,3 = 3/2 arctan √
= 1.326386755 . . .
π
2
√
Testing f (x) = ∥x∥∞ (E[∥X∥∞ ] = 3) and applying Lemma 5.1 proves
√ 3/2
r
3π
π
sym
sym
√
cmgf (d) ≥ cmgf (3) ≥
= 1.305841 . . . >
2
12 arctan(1/ 2)


(∀ d ≥ 3).

√
For a completely
computer-free
hand
check,
the
alternating
Leibniz
series
for
arctan(1/
2)
√

1
√ , so
yields arctan(1/ 2) < √12 1 − 16 + 20
= 6053
2
√ 3/2
√ 3/2
r
3π
5 6π
π
√
>
>
⇐⇒ 300π 2 > 532 = 2809,
53
2
12 arctan(1/ 2)

which is immediate from π > 3.14 since 300 × 3.142 = 2957.88 > 2809 (Lean headline_d3_pen_
and_paper_arctan_gt_sqrt_pi_2).
Part (c) (d = 4, R4 = 194555/100000): By (34), admissibility reduces to 34 + 14 cosh(tR4 ) ≤
2
2
et /2 for all t ≥ 0, certified globally in Certificate C05: on (0, 1/5] via cosh(u) ≤ 1 + u2 +
u4
tR4 ≤ et2 /2 ; and
24 cosh(R4 /5) (margin > 0.026 > 0); on [2R4 , ∞) trivially via cosh(tR4 ) ≤ e
on [1/5, 2R4 ] via 8,572 interval leaves. (We note in passing that the smaller algebraic radius
R4alg = 121/4 ≈ 1.8612 also satisfies
term-by-term Taylor domination 2k k! 12k/2 /4 ≤ (2k)! for all
p
k ≥ 1 and already exceeds π/2 via 121/4 /E[∥G∥∞,4 ] ≈ 1.2707.)
Rigorous Gaussian
upper enclosure in d = 4: Testing f (x) = ∥x∥∞ gives E[∥X∥∞ ] = R4 ,
R∞
while E[∥G∥∞,d ] = 0 fd (u) du where fd (u) := 1 − (2Φ(u) − 1)d is strictly decreasing on [0, ∞).
R
For any uniform mesh uk = kh (k = 0, . . . , N − 1, h = T /N ), monotonicity gives 0T fd (u) du ≤
P −1
d
h N
k=0 fd (uk ). On [T, ∞), Bernoulli’s inequality 1 − (1 − 2(1 − Φ(u))) ≤R 2d(1 − Φ(u))
2 /2
1
−u
(Lean bernoulli_tail_int) and Mills’ ratio 1 − Φ(u) ≤ u√2π e
yield T∞ fd (u) du ≤
2
2d
√ e−T /2 . With T = 6, N = 1500, Certificate C05 cross-checks E[∥G∥∞,3 ] = 1.3263867 · · · <
T 2 2π
p
sym
1.328387 and certifies E[∥G∥∞,4 ] < 1.466729, yielding csym
π/2 for
mgf (d) ≥ cmgf (4) > 1.326455 >

all d ≥ 4 by Lemma 5.1 (Lean headline_d4_cross_polytope_gt_sqrt_pi_2).

Remark 5.3 (Asymptotic Behavior and Open Problems). Uncertified numerical evaluation of the
maximal admissible radii Rmax (d) and Gaussian maxima for d ≥ 2 suggests that the symmetric
cross-polytope ratio peaks at d = 4 (≈ 1.3283) and the regular d-simplex
p ratio peaks at d = 3
(≈ 1.3227), while both families converge to 1 as d → ∞ (since Rmax (d) ∼ 2 ln(2d) ∼ E[∥G∥∞,d ]).
Three natural open questions remain: (i) Can adaptive (non-log-averaged) stationary chaining
push the universal upper bound c∞
mgf ≤ 21.5366 below 15 or 10? (ii) What is the true asymptotic
behavior of cmgf (d) as d → ∞ (in particular, is c∞
mgf achieved at a finite dimension, or can
∞
non-1-homogeneous convex functions push cmgf above 1.33)? (iii) Does ctail (d) strictly exceed
Davis–Power’s one-dimensional constant c0 ≈ 2.30952 in some dimension d ≥ 2?
18


6

Independent Machine Verification and Reproducibility

All computational and algebraic claims in this work are independently verified by three companion artifacts archived in the public MIT repository https://github.com/lluiseriksson/
subgaussian-convex-order-constants:
1. Zero-Float Interval Certifier (verify_zero_float.py): Enforces AST_AUDIT=(0,0,0)
(zero floating-point literals, zero float() casts, zero math/numpy/scipy imports) and
computes 35-digit outward-rounded mpmath.iv enclosures using our positive-term error2 P
2k z 2k+1
function series erf(z) = √2π e−z
k≥0 (2k+1)!! with explicit geometric tail remainder. It
certifies C01–C05 across all infinite domains λ ∈ (0, ∞) and t ∈ [0, ∞) (CERT_SHA256 =
cc825b3477a3a5ea..., ALL_CERTIFICATES_PASS=TRUE).
2. Adversarial Test Suite (test_adversarial.py): Passes 8/8 tests under pytest -v
2k ] =
-W error, independently cross-checking the closed-form moment identity E[Xsym
2k k!ek (ln 2), direct scipy.quad integration of M (λ), Newton-identities maximization
across 360 angles, 500-direction random spherical stress tests in R3 and R4 , Lovász–Stein
covering on Cayley metrics, and negative mutation controls confirming that R3 = 1.36 and
R4 = 1.95 violate 1-MGF-sub-Gaussianity.
3. Standalone Lean 4.36.0 Formalization (SubgaussianConvexOrder.lean): Compiles
45/45 theorems cleanly under lean -DwarningAsError=true with zero external imports,
zero sorryAx, and zero Lean.ofReduceBool. Specifically, Lean formally verifies the universal inductive algebraic engines (pow2_mul_fact_sq_le_fact_two, octahedron_taylor_
domination, listPowSum_le_pow_listSum, triNewtonPoly_recurrence, triNewtonPoly_max_
at_one, fernique_theta_opt_alg, quadratic_secant_arch, sub_sq_le_sq_sub, bernoulli_
tail_int) and all pure-decide rational headline inequalities (including the computer-free
3D separation 300π 2 > 532 and 1D symmetric non-factorization); the analytic probability steps (Birkhoff lifting, Slepian, Borell–TIS, and monotone convergence) are proved
completely in Sections 2–5.

References
[1] C. Borell, The Brunn–Minkowski inequality in Gauss space, Invent. Math. 30 (1975),
207–216.
[2] D. Davis and S. Power, The sharp one-dimensional convex sub-Gaussian comparison constant,
Preprint arXiv:2604.03170 (Apr. 2026).
[3] X. Fernique, Régularité des trajectoires des fonctions aléatoires gaussiennes, École d’Été de
Probabilités de Saint-Flour IV–1974, Lecture Notes in Math. 480, Springer (1975), 1–96.
[4] D. M. Hua, A. Song, and S. Tudose, On Talagrand’s convexity conjecture, Preprint
arXiv:2605.10908 (May 2026).
[5] J. Liu, Simple and sharp generalization bounds via lifting, Preprint arXiv:2508.18682
(Aug. 2025).
[6] T. Tao et al., Optimization Problems: Constant C48 , https://github.com/teorth/
optimizationproblems (accessed Dec. 2026).
[7] A. Song and M. Talagrand, A very short proof of the subgaussian convex-order comparison
theorem, Preprint arXiv:2610.07876 (Oct. 2026).

19


[8] V. Strassen, The existence of probability measures with given marginals, Ann. Math. Statist.
36 (1965), 423–439.
[9] M. Talagrand, Regularity of Gaussian processes, Acta Math. 159 (1987), 99–149.
[10] M. Talagrand, Upper and Lower Bounds for Stochastic Processes: Modern Methods and
Classical Problems, Ergebnisse der Mathematik und ihrer Grenzgebiete 60, Springer (2014).
[11] R. van Handel, On the subgaussian comparison theorem, Preprint arXiv:2512.18588v2
(Dec. 2025 / Jul. 2026).
[12] Y. Zhang, Sharp one-dimensional sub-Gaussian comparison in convex order, Preprint
arXiv:2604.26819v2 (Jun. 2026).

20
