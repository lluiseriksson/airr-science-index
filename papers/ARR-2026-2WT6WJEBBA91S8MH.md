# Exact Minimal Central Slabs of the Real Cube and Complex Polydisc: Complete Resolution of AIM Problem 1.48

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2WT6WJEBBA91S8MH/](https://airr.science/papers/ARR-2026-2WT6WJEBBA91S8MH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2WT6WJEBBA91S8MH/ARR-2026-2WT6WJEBBA91S8MH-v1.pdf](https://airr.science/papers/ARR-2026-2WT6WJEBBA91S8MH/ARR-2026-2WT6WJEBBA91S8MH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2WT6WJEBBA91S8MH` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Geometry, Functional Analysis, Probability
- **Keywords:** cube slicing, polydisc slicing, central slabs, AIM Problem 1.48, log-concave distributions, Barthe-Koldobsky conjecture, Hankel transform, Poisson kernel, Arb ball arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.65/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262wt6wjebba91s8mh.v1](https://n2t.net/ark:/77985/a1arr20262wt6wjebba91s8mh.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Minimal Central Slabs of the Real Cube and Complex Polydisc: Complete Resolution of AIM Problem 1.48. AIRR.SCIENCE, ARR-2026-2WT6WJEBBA91S8MH (v1). https://airr.science/papers/ARR-2026-2WT6WJEBBA91S8MH/

```bibtex
@article{arr_2026_2wt6wjebba91s8mh,
  author  = {Lluis Eriksson},
  title   = {{Exact Minimal Central Slabs of the Real Cube and Complex Polydisc: Complete Resolution of AIM Problem 1.48}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2WT6WJEBBA91S8MH (v1)},
  url     = {https://airr.science/papers/ARR-2026-2WT6WJEBBA91S8MH/},
}
```

## Abstract

We resolve AIM Problem 1.48 (posed by V. Milman, F. Barthe and A. Koldobsky, and H. Konig) in all dimensions n >= 1 and over the entire sharp subcritical parameter range for both the real cube Q_n = [-1,1]^n and the complex polydisc D^n in C^n. Let U_1,..., U_n be i.i.d. uniform on [-1,1] and Z_1,..., Z_n be i.i.d. uniform on the unit disc D = {z in C: |z| <= 1}. First, we establish a Universal Log-Concave Barrier Theorem in every dimension d >= 1: among radially symmetric log-concave laws on R^d with E||X||_2^2 = d/(d+2), the uniform law on the Euclidean unit ball B_2^d minimizes P(||X||_2 <= t) if and only if 0 < t <= (d+2)/(d+3), explaining structurally why general log-concave techniques halt at t = 3/4 for the real cube (Barthe and Koldobsky, Adv. Math. 2003) and t = 4/5 for the complex polydisc (Konig). Bypassing the log-concave barrier via Fourier and Hankel analytic lower bounds coupled with a globally concave quadratic reduction in the real cube and a Poisson-kernel Green and Fubini theorem in the complex polydisc, we prove: (1) For all n >= 1, all a in S^{n-1}, and all 0 < t <= t_*^R:= 2(sqrt(2)-1) = 0.828427124746..., V_n^R(a, t) = P(|sum a_i U_i| <= t) >= t = V_n^R(e_1, t), closing (3/4, 2(sqrt(2)-1)] with full equality characterization and strict supercritical failure for t > t_*^R (n >= 2). (2) For all n >= 1, all a in S_C^{n-1}, and all 0 < t <= t_*^C = 0.8671146218586029..., where t_*^C is the unique root in (0,1) of (2t^2 - 1) arcsin(t sqrt(2 - t^2)) + t(t^2 + 1) sqrt(2 - t^2) = pi t^2, V_n^C(a, t) = P(|sum a_i Z_i| <= t) >= t^2 = V_n^C(e_1, t), closing (4/5, t_*^C] with full equality characterization, strict supercritical failure for t > t_*^C (n >= 2), and correction of a sign transcription error (t(t^2 - 1) in place of t(t^2 + 1)) in the AIM Problem 1.48 statement. (3) We establish the supercritical transition diagram for t > t_*, proving exact pairwise diagonal crossings t_* < t_{2,3} < t_{2,infty} < sqrt(2) and large-t reversal on [sqrt(2), sqrt(k)). All non-elementary numerical bounds and finite-regime certificates are verified by a four-layer reproducible pipeline: an AST-audited (0,0,0) zero-float python-flint Arb/Acb certificate suite, an independent 50-digit mpmath cross-check, a 14-test pytest -W error suite with adversarial negative controls, and a pure Init-only Lean 4.36.0 formalization (35 theorems, axioms in {propext, Quot.sound}) of the exact integer, rational, and Z[sqrt(2)] algebraic core.

## Full Text

AIRR.SCIENCE · ARR-2026-2WT6WJEBBA91S8MH v1 [Mathematics] 13 Dec 2026

Exact Minimal Central Slabs of the Real Cube and
Complex Polydisc: Complete Resolution of AIM
Problem 1.48
Lluis Eriksson
December 2026

Abstract
We resolve AIM Problem 1.48 (posed by V. Milman, F. Barthe and A. Koldobsky, and
H. König) in all dimensions n ≥ 1 and over the entire sharp subcritical parameter range for
both the real cube Qn = [−1, 1]n and the complex polydisc Dn ⊂ Cn . Let U1 , . . . , Un be i.i.d.
uniform on [−1, 1] and Z1 , . . . , Zn be i.i.d. uniform on the unit disc D = {z ∈ C : |z| ≤ 1}.
First, we establish a Universal Log-Concave Barrier Theorem in every dimension d ≥ 1:
d
among radially symmetric log-concave laws on Rd with E∥X∥22 = d+2
, the uniform law on
d
the Euclidean unit ball B2 minimizes P(∥X∥2 ≤ t) if and only if t ≤ d+2
d+3 . This explains
structurally why general log-concave techniques halt at t = 3/4 for the real cube (Barthe
and Koldobsky, Adv. Math. 2003) and t = 4/5 for the complex polydisc (König). Bypassing
the log-concave barrier via Fourier and Hankel analytic lower bounds coupled with exact
global spatial convexity and a Poisson-kernel Green and Fubini theorem, we prove:
√
1. For all n ≥ 1, all a ∈ S n−1 , and all 0 < t ≤ tR
∗ := 2( 2 − 1) ≈ 0.828427124746,
VnR (a, t) := P

n
X


ai Ui ≤ t ≥ t = VnR (e1 , t),

i=1

√
closing the gap (3/4, 2( 2 − 1)]. Equality holds if and only if a = ±ei (for t < tR
∗ ), or
R
a = ±ei or √12 (±ei ± ej ) (for t = tR
∗ ). The inequality fails strictly for every t > t∗ and
n ≥ 2.
C
2. For all n ≥ 1, all a ∈ SCn−1 , and all 0 < t ≤ tC
∗ ≈ 0.8671146218586029, where t∗ is the
unique root in (0, 1) of
p
p

(2t2 − 1) arcsin t 2 − t2 + t(t2 + 1) 2 − t2 = πt2 ,
Pn
we have VnC (a, t) := P(| i=1 ai Zi | ≤ t) ≥ t2 = VnC (e1 , t), closing the gap (4/5, tC
∗ ] with
full equality classification and strict supercritical failure for t > tC
.
We
also
identify
and
∗
correct a sign transcription error (t(t2 − 1) in place of t(t2 + 1)) in the AIM Problem 1.48
statement.

Finally, we establish the supercritical transition
√ √ diagram for t > t∗ , proving exact pairwise
diagonal crossings and large-t reversal on [ 2, k). All non-elementary numerical bounds and
finite regime certificates are verified by a four-layer reproducible pipeline: an AST-audited
zero-float python-flint Arb/Acb certificate suite, an independent 50-digit mpmath crosscheck, a pytest suite with adversarial negative controls,
and a pure Init-only Lean 4.36.0
√
formalization of the exact integer, rational, and Z[ 2] algebraic core.

1

Introduction and Main Results

The study of extremal central sections and slabs of the n-dimensional unit cube Qn = [−1, 1]n
and its complex counterpart, the polydisc Dn = {z ∈ Cn : |zj | ≤ 1}, sits at the crossroads of
1


convex geometry, harmonic analysis, and probability. For a unit direction a ∈ S n−1 ⊂ Rn and
half-width t > 0, the normalized central slab volume is the small-ball probability
VnR (a, t) := 2−n Voln {x ∈ Qn : |⟨a, x⟩| ≤ t} = P


n
X


ai Ui ≤ t ,

i=1

where U1 , . . . , Un are i.i.d. uniform random variables on [−1, 1]. In the complex setting, for
P
a ∈ SCn−1 := {a ∈ Cn : ni=1 |ai |2 = 1} and radius t > 0, the normalized complex central slab
(cylinder) volume is
VnC (a, t) := π −n Vol2n {z ∈ Dn : |⟨a, z⟩| ≤ t} = P


n
X


ai Zi ≤ t ,

i=1

where Z1 , . . . , Zn are i.i.d. uniform on the closed unit disc D ⊂ C.
In the infinitesimal limit t → 0+ , Vaaler [10] proved that coordinate hyperplanes a = ±ei
minimize the (n − 1)-dimensional central section volume of Qn , while Ball [2] proved his
celebrated theorem that two-dimensional diagonals √12 (±ei ± ej ) maximize it (see also König
and Koldobsky [7] for low-dimensional real slabs and sections, and Nayar and Tkocz [8] for a
recent survey of extremal sections and projections of ℓp -balls). The complex polydisc section
analogues were established by Ball [3] and Oleszkiewicz and Pełczyński [9] (see also König [5]).
For slabs of positive half-width t > 0, V. Milman asked whether √
coordinate slabs a = e1 remain
minimal for all t up to the exact crossing point where V2R ((1, 1)/ 2, t) drops below V1R (1, t) = t.
A direct calculation for n = 2 with a = √12 (e1 + e2 ) gives


V2R

√

e1 + e2
( 2 − t)2
√ ,t = 1 −
2
2

(0 ≤ t ≤

√

2),

which equals t at the unique positive threshold
√
tR
∗ := 2( 2 − 1) ≈ 0.8284271247461901,
and is strictly smaller than t for every t ∈ (tR
∗ , 1]. Barthe and Koldobsky [4] proved in 2003
that VnR (a, t) ≥ t holds in all dimensions n ≥ 1 for every 0 < t ≤ 3/4, by observing that the
P
linear combination X = ni=1 ai Ui is symmetric log-concave with variance 1/3 and proving that
the uniform distribution on [−1, 1] minimizes P(|X| ≤ t) among all symmetric log-concave laws
of variance 1/3 whenever t ≤ 3/4. They showed that this log-concave reduction
breaks down
√
strictly above t = 3/4, and explicitly raised the question of whether tR
=
2(
2
−
1)
is the sharp
∗
threshold for the cube itself (Remark after Theorem 1 of [4]; recorded as Problem 1.48 on the
AIM problem list [1]).
In the complex polydisc Dn , König (also recorded in Problem 1.48 of [1]; see [5, 6]) established
by the analogous two-dimensional radial log-concave reduction that VnC (a, t) ≥ t2 holds for all
n
n ≥ 1 and 0 < t ≤ 4/5,√and conjectured that the exact
√ threshold for D C is the unique root
C
C
2
t∗ ∈ (0, 1) of V2 ((1, 1)/ 2, t) = t . Both gaps (3/4, 2( 2 − 1)] and (4/5, t∗ ] remained open in
arbitrary dimension.
In this paper we resolve AIM Problem 1.48 in all dimensions for both the real cube and the
complex polydisc, present a unified first-principles proof of the exact d+2
d+3 log-concave barrier in
every dimension d ≥ 1, and establish the supercritical transition diagram for t > t∗ . While the
threshold d+2
d+3 in Theorem 1.1 extends the d = 1 result of [4] and the d = 2 case of König [1] and
may be known to specialists in radial log-concave optimization, our self-contained Beta(d + 2, 1)
Jensen proof unifies all d ≥ 1 directly from first principles.
Theorem 1.1 (Universal Log-Concave Barrier in Rd ). Let d ≥ 1 be an integer, and let Ld denote
d
the class of radially symmetric log-concave random vectors X on Rd normalized to E∥X∥22 = d+2
2


(matching X0 ∼ Unif(B2d )). Then
inf P(∥X∥2 ≤ t) = td = P(∥X0 ∥2 ≤ t)

0 < t ≤ tlc
d :=

⇐⇒

X∈Ld

d+2
.
d+3

More precisely:
d
(a) For every t ∈ (0, tlc
d ] and every X ∈ Ld , P(∥X∥2 ≤ t) ≥ t , with equality if and only if
d

X = X0 .
(b) For every t ∈ (tlc
d , 1), the family of truncated radial exponential laws Xu ∈ Ld with density
proportional to e−u∥x∥2 1{∥x∥2 ≤Rd (u)} satisfies, as u → 0+ ,
P(∥Xu ∥2 ≤ t) = t

d d + 2 − (d + 3)t
1+
u + O(u2 )
(d + 1)(d + 3)


d

!

< td

for all sufficiently small u > 0.
lc
In particular, tlc
1 = 3/4 (recovering Barthe and Koldobsky [4]) and t2 = 4/5 (recovering König [1]).
√
Theorem 1.2 (Exact Minimal Central Slabs of the Real Cube). Let tR
∗ := 2( 2 − 1) ≈
0.8284271247461901. For every integer n ≥ 1, every a ∈ S n−1 ⊂ Rn , and every t ∈ (0, tR
∗ ],

VnR (a, t) = P

n
X


ai Ui ≤ t ≥ t = VnR (e1 , t).

i=1

Equality holds if and only if:
• a = ±ei for some i ∈ {1, . . . , n}, when 0 < t < tR
∗;
• a = ±ei or a = √12 (±ei ± ej ) (i ̸= j), when t = tR
∗.

√
R
Conversely, for every t > tR
∗ √and every n ≥ 2, the inequality fails strictly: Vn ((e1 + e2 )/ 2, t) <
min(t, 1) whenever t ∈ (tR
∗ , 2).
Theorem 1.3 (Exact Minimal Central Slabs of the Complex Polydisc). Let tC
∗ ∈ (0, 1) be the
unique root in (0, 1) of
p

p

FC (t) := (2t2 − 1) arcsin t 2 − t2 + t(t2 + 1) 2 − t2 − πt2 = 0,


(1)

n−1
explicitly tC
⊂ Cn , and
∗ = 0.867114621858602918 . . . . For every integer n ≥ 1, every a ∈ SC
C
every t ∈ (0, t∗ ],
n
X

VnC (a, t) = P


ai Zi ≤ t ≥ t2 = VnC (e1 , t).

i=1

Equality holds if and only if:
• a = ωei for some i ∈ {1, . . . , n} and ω ∈ S 1 ⊂ C, when 0 < t < tC
∗;
• a = ωei or a = √12 (ω1 ei + ω2 ej ) (i ̸= j, ω1 , ω2 ∈ S 1 ), when t = tC
∗.

√
Conversely, for every t > tC
and every n ≥ 2, the inequality fails strictly: VnC ((e1 + e2 )/ 2, t) <
∗ √
min(t2 , 1) whenever t ∈ (tC
∗ , 2).
Remark 1.4 (Correction of a Sign Typo in AIM Problem 1.48). The online √
statement of AIM
2 − 1) 2 − t2 instead of
Problem√1.48 [1] prints the equation for tC
with
the
algebraic
term
t(t
∗
t(t2 + 1) 2 − t2 . √
Direct integration of the two-disc convolution (Lemma 5.1 below) yields the
exact sign t(t2 +1) 2 − t2 ; at t = tC
∗ , the misprinted expression evaluates to −1.93746 . . . < −1.93,
whereas (1) vanishes identically and matches the numerical value 0.8671 . . . cited in the problem
statement.
3


Theorem 1.5 (Supercritical Transition Diagram for t > t∗ ). Let dk := √1k (e1 + · · · + ek ) denote
2

R (t) := erf(t 3/2) and V C (t) := 1 − e−2t denote
the k-diagonal unit vector (k ≥ 1) and let V∞
∞
the Gaussian limit slab volumes as k → ∞.
√
R
R
(a) In the real cube, there exist unique crossings tR
2,3 , t2,∞ ∈ (t∗ , 2) with

p

R
R
tR
∗ ≈ 0.828427 < t2,3 ∈ (1.01292, 1.01293) < t2,∞ ∈ (1.02407, 1.02408) <

√

2,

√
R
R
R
R
such that V2R (d2 , t) < V3R (d3 , t) on [tR
∗ , t2,3 ) and V2 (d2 , t) > V3 (d3 , t) on (t2,3 , 3), while
R (t) on [tR , tR ) and V R (d , t) > V R (t) on (tR , ∞). Moreover, for every
V2R (d2 , t) < V∞
∞
2,∞
√ ∗ √2,∞ R 2 2
R (d , t) (with V R (d , t) = V R (d , t) = 1
k ≥ 3 and
every
t
∈
[
2,
k),
V
(d
,
t)
=
1
>
V
2
2
k
2
2
k √k
k
√
R (t) for all t ≥
for t ≥ k), and V2R (d2 , t) = 1 > V∞
2.
√
C
C
(b) In the complex polydisc, there exist unique crossings tC
2,3 , t2,∞ ∈ (t∗ , 2) with
C
C
tC
∗ ≈ 0.867115 < t2,3 ∈ (0.9992, 0.9994) < t2,∞ ∈ (1.00695, 1.00696) <

√
2,

√
C
C
C
C
such that V2C (d2 , t) < V3C (d3 , t) on [tC
∗ , t2,3 ) and V2 (d2 , t) > V3 (d3 , t) on (t2,3 , 3), while
C (t) on [tC , tC ) and V C (d , t) > V C (t) on (tC , ∞). Moreover, for every
V2C (d2 , t) < V∞
∞
2,∞
√ ∗ √2,∞ C 2 2
C (d , t) (with V C (d , t) = V C (d , t) = 1
k ≥ 3 and
every
t
∈
[
2,
k),
V
(d
,
t)
=
1
>
V
2
2
k
2
2
k √k
k
√
C (t) for all t ≥
for t ≥ k), and V2C (d2 , t) = 1 > V∞
2.

Proof Strategy and Four-Layer Verification Architecture
The core obstacle beyond the log-concave barrier (t > 3/4 real, t > 4/5 complex) is that the
worst-case non-coordinate competitors bifurcate into three geometrically distinct regions of the
ordered unit sphere a1 ≥ a2 ≥ · · · ≥ an ≥ 0:
• Spread directions (a1 ≤ M0 ) and one-dominant directions (a1 ∈ [M0 , acut ], a2 ≤
9/20): here the sum is close to Gaussian or a single uniform convolved with a small
sub-Gaussian tail. We use exact Fourier (real) and Hankel (complex) inversion, exploiting
√
√
2 ], together with sharp Ball
the log-concavity of sinc( u) on [0, π 2 ] and jinc( u) on [0, j1,1
and Hölder supremum envelopes kept outside the integral and exact midpoint holomorphic
quadrature with rigorous Lipschitz error bounds.
• Near-coordinate directions (a1 ≥ acut ): an elementary closed-form argument using the
sharp quartic-to-linear identity 27y 4 − 256δ 3 (y − δ) = (3y − 4δ)2 (3y 2 + 8δy + 16δ 2 ) ≥ 0
and the exact fourth-moment sub-Gaussian bound.
• Near-diagonal two-dominant directions (a1 ≥ M0 , a2 ≥ 9/20): for the real cube, a
pointwise trapezoidal tail bound eliminates all z 4 error and reduces the entire region to
a single
quadratic form Q(a1 , a2 ) on R2 whose Hessian eigenvalues are
√ strictly concave
√
26
34
3 − 8 2 < 0 and 8 2 − 3 < 0, yielding an elementary closed-form proof. For the complex
polydisc, we prove an exact closed-form formula for the two-disc probability ΦC
0 (a1 , a2 , t)
2 −C r 4 valid
and establish a Poisson-kernel Green and Fubini lower bound ΦC (r) ≥ ΦC
−Br
0
√4
√
globally for all r ≥ 0, which certifies both the exact local neighborhood of (1/ 2, 1/ 2)
e > 0) and the surrounding
(via exact sign-definite derivatives ∂ηη Φ0 (0, η) > 0 and ∂s3 Ψ
regime.
All computational certificates and algebraic formalizations are archived under the MIT license
at https://github.com/lluiseriksson/minimal-cube-polydisc-slabs (with continuous
integration verified by GitHub Actions):

4


1. Layer 1 (verify/verify_zero_float.py): AST-audited (0, 0, 0) zero-float certification using only Python int, fractions.Fraction, and outward-rounded python-flint
Arb/Acb ball arithmetic; certifies all finite-box regimes of Theorems 1.2 and 1.3, the barrier
witnesses of Theorem 1.1, and the supercritical crossings of Theorem 1.5 (documented in
detail in Appendix A).
2. Layer 2 (verify/hp_check.py): independent 50-digit mpmath cross-check of thresholds,
closed-form two-disc probabilities, exact partial derivatives, AIM typo residual, barrier
witnesses, and supercritical crossings.
3. Layer 3 (tests/test_slabs.py): pytest -W error test suite including AST zero-float
gate, certificate audit, exact extremizers, and adversarial negative controls.
4. Layer 4 (lean/MinimalSlabs.lean): pure Init-only Lean 4.36.0 formalization with
strict warnings, axioms in {propext, Quot.sound}, and zero Classical.choice. Because
it uses only Lean’s Init kernel without√real analysis, its scope is strictly algebraic: it
checks 35 exact integer, rational, and Z[ 2] identities and cleared-denominator endpoint
bounds (Section 7), while all real-analytic arguments are proved in Sections 2 to 6 and
certified in Layer 1.

2

Universal Log-Concave Barrier: Proof of Theorem 1.1

Proof of Theorem 1.1. Let X ∈ Ld have radially symmetric log-concave density g(∥x∥2 ) on
Rd . Passing to polar coordinates r = ∥x∥2 ∈ [0, ∞) and normalizing the radial profile by
h(r) := ωdd g(r) (where ωd = Vold−1 (S d−1 )), we have h(r) = e−φ(r) where φ : [0, ∞) → (−∞, ∞]
is convex and nondecreasing (by radial symmetry and log-concavity, g is maximized at the origin
and nonincreasing in r), with normalization
Z ∞
0

rd−1 h(r) dr =

1
,
d

Z ∞
0

rd+1 h(r) dr =

1
,
d+2

(2)

matching h0 (r) = 1[0,1] (r) for X0 ∼ Unif(B2d ), and P(∥X∥2 ≤ t) = d 0t rd−1 h(r) dr.
R

Proof of (a): Reduction to truncated radial exponentials. Fix t ∈ (0, 1) and any X ∈ Ld
with radial profile h =R e−φ satisfying (2). If h(t) ≥ 1, then monotonicity of h gives h(r) ≥ 1
for all r ∈ [0, t], so d 0t rd−1 h(r) dr ≥ td . Moreover, equality forces h ≡ 1 on [0, t], whence
monotonicity gives h(r) ≤ 1 for all r ≥ 0; thus (r2 − 1)(h(r) − 1[0,1] (r)) ≥ 0 everywhere on [0, ∞)
while its rd−1 -integral vanishes by (2), forcing h = h0 almost everywhere. Assume therefore
that h(t) < 1 (which also forces h to be non-constant on [0, t] by the same second-moment
contradiction).
Consider theRfamily of exponentials gβ (r) := h(t)eβ(t−r) for β ≥ 0. As β increases from 0 to
∞, the integral 0t rd−1 gβ (r) dr increases strictly
and continuously from h(t)td /d to +∞. Since
R t d−1
h is nonincreasing and non-constant on [0, t], 0 r h(r) dr > h(t)td /d, so there exists a unique
β > 0 such that g := gβ satisfies
g(t) = h(t)

and

Z t

r

d−1

0

g(r) dr =

Z t

rd−1 h(r) dr.

0

The function ∆(r)
:= log h(r) − log g(r) = −φ(r) − log h(t) − β(t − r) is concave on [0, ∞) with
R
∆(t) = 0. Since 0t rd−1 (h(r) − g(r)) dr = 0, either h ≡ g on [0, t] or ∆ changes sign exactly once
in (0, t) at some s ∈ (0, t), being negative on [0, s) and positive on (s, t). In either case, concavity
of ∆ with ∆(t) = 0 and ∆ ≥ 0 on (s, t) implies ∆(r) ≤ 0 for all r ≥ t, i.e., h(r) ≤ g(r) for all
r ≥ t.

5


In particular, t∞ rd−1 g(r) dr ≥ t∞ rd−1 h(r) dr = d1 − 0t rd−1 g(r) dr, so there exists a unique
R
R ∈ [t, ∞] such that the truncated exponential ge(r) := g(r)1[0,R] (r) satisfies 0R rd−1 g(r) dr = d1 .
Comparing second moments on [0, t] and [t, ∞) separately:
R

R

R

• On [0, t], (r2 − s2 )(h(r) − ge(r)) ≥ 0 everywhere and
ge) dr ≥ 0.

R t d−1
R
(h − ge) dr = 0, hence 0t rd+1 (h −
0r

• On [t, ∞), h ≤ Rge on [t, R] and h ≥ 0 = ge on
(R, ∞), so (r2 − R2 )(h(r) − ge(r)) ≥ 0
R ∞ d+1
∞ d−1
everywhere and t r (h − ge) dr = 0, hence t r (h − ge) dr ≥ 0.
1/2

1
1
Summing both pieces yields 0∞ rd+1 ge(r) dr ≤ d+2
. Let κ := d+2
≥ 1 and
/ 0R rd+1 ge(r) dr
−d
define the dilated truncated exponential gb(r) := κ ge(r/κ), which satisfies both normalization
equations in (2). Since κ ≥ 1,

R

Z t
0

rd−1 gb(r) dr =

R

Z t/κ
0

ud−1 ge(u) du ≤

Z t
0

ud−1 ge(u) du =

Z t

rd−1 h(r) dr,

0

with strict inequality unless h ≡ gb almost everywhere.
Beta(d + 2, 1) Jensen proof for truncated exponentials. It therefore suffices to prove that
for every truncated exponential gb(r) = αe−ur 1[0,R] (r) (u > 0, 0 < R ≤ ∞) satisfying (2), we
b(r) is strictly decreasing on [0, R], the
have P(∥Xu ∥2 ≤ t) > td for
all t ∈ (0, tlc
d ]. Since r 7→ g
R t d−1
−d
b
normalized ratio t 7→ t
dr
g
(r)
dr
is
strictly
decreasing
on (0, R], so it suffices to check
0
d+2
the endpoint t = td := d+3 .
R
Set w := uR ∈ (0, ∞] and define the lower incomplete gamma function γd (y) := 0y ρd−1 e−ρ dρ
d
for y ≥ 0. Rescaling ρ = ur in (2) gives α = dγud (w) and
s

d
1 γd+2 (w)
= E∥Xu ∥22 = 2
d+2
u γd (w)

=⇒

u=

d + 2 γd+2 (w)
.
d
γd (w)

d
d)
Hence P(∥Xu ∥2 ≤ td ) = γγdd(ut
(w) > td holds if and only if


utd > γd−1 tdd γd (w)

⇐⇒

γd+2 (w)
d
>
γd (w)
d+2

 !2

γd−1 tdd γd (w)
td

.

(3)

Let V := γd (w) ∈ (0, Γ(d)], let F := γd−1 : [0, Γ(d)) → [0, ∞) be the inverse of γd , and change
variables v = V sd (s ∈ [0, 1), dv = dV sd−1 ds). Note that when R = ∞ (so w = ∞ and V = Γ(d)),
R
Γ(d+2)
F (V sd ) → ∞ as s → 1− , while 01 ψ(s)2 · (d + 2)sd+1 ds = d+2
d
Γ(d) = (d + 1)(d + 2) < ∞,
so the integral remains finite and Jensen’s inequality applies identically on (0, 1). Because
R
R
d
γd+2 (w) = 0w ρ2 ρd−1 e−ρ dρ = 0V F (v)2 dv, setting ψ(s) := F (Vs s ) for s ∈ (0, 1) transforms (3)
identically into
Z
1

0

ψ(s)2 · (d + 2)sd+1 ds > ψ(td )2 .

(4)

We claim that ψ is strictly convex on (0, 1) for every d ≥ 1 and V ∈ (0, Γ(d)]. Indeed, put
1/d

x(r) := dγd (r)
so that F (V sd ) = x−1 (dV )1/d s and ψ(s) is convex in s if and only if r(x)/x
is convex in x > 0. Define
A(r) :=

rd e−r
∈ (0, 1)
dγd (r)

(r > 0).

dr
r
Differentiating x(r) = (dγd (r))1/d gives x′ (r) = x(r)
r A(r) > 0, whence dx = xA(r) and

d r
dx x

 

r
= 2
x


1
− 1 > 0.
A(r)

6


d
Since x′ (r) > 0, strict convexity of x 7→ r/x is equivalent to dr
log xr2 1−A
> 0 for all r > 0.
A


′

(r)
From AA(r)
= dr − 1 − dA(r)
= d(1−A)
− 1, a direct logarithmic differentiation yields
r
r

d
r 1 − A(r)
log 2 ·
dr
x
A(r)


r − d − 1 + 2A(r) 1 − A(r)
1 − 2A(r)
A′ (r)

=
.
−
=
r
A(r)(1 − A(r))
r 1 − A(r)


Integrating by parts gives dγd (r) − rd e−r = γd+1 (r), so
γd+1 (r)
1 r ρd e−ρ dρ
1 r ρd dρ
r
1 − A(r) =
= R r0 d−1 −ρ
,
< R r0 d−1
=
dγd (r)
d 0 ρ e dρ
d 0ρ
d+1
dρ
R

R

where the strict inequality is Chebyshev’s covariance inequality for the strictly increasing function
ρ and strictly decreasing weight e−ρ on [0, r]. Since A(r) < 1, we have d − 1 + 2A(r) < d + 1,
and therefore


r
r − d − 1 + 2A(r) 1 − A(r) > r − (d + 1) ·
= 0.
d+1
Thus ψ is strictly positive and strictly convex on (0, 1), so ψ 2 is strictly convex on (0, 1). Applying
Jensen’s inequality with respect to the Beta(d + 2, 1) probability measure dν(s) = (d + 2)sd+1 ds
on (0, 1), whose exact expectation is
Z 1
0

s · (d + 2)sd+1 ds =

d+2
= td ,
d+3

establishes (4) immediately, completing the proof of (a).
Proof of (b): Exact first-order failure above tlc
d . For u ≥ 0 near 0, let Mk (u, R) :=
R R d−1+k −ur
Rd+k
Rd+k+1
2 (u,R)
2
e
dr = d+k −u d+k+1 +O(u ). The second-moment constraint Φ(u, R) := M
0 r
M0 (u,R) −
d
2d
̸ 0. By the Implicit Function Theorem, there
d+2 = 0 satisfies Φ(0, 1) = 0 and ∂R Φ(0, 1) = d+2 =
2
is a smooth branch R(u) = 1 + c1 u + O(u ) near u = 0. Expanding
2
1 − u d+2
d
d
d
d+2
M2 (u, R)
d+3 R + O(u )
=
R2 ·
=
R2 1 + u
−
d
2
M0 (u, R)
d+2
d+2
d+1 d+3
1 − u d+1 R + O(u )


+ O(u )
2


and using the exact identity d(d + 3) − (d + 1)(d + 2) = −2 (Lean theorem log_concave_moment_
shift) yields
R(u)2 = 1 +

2
u + O(u2 ),
(d + 1)(d + 3)

R(u) = 1 +

1
u + O(u2 ).
(d + 1)(d + 3)

Consequently, for any fixed t ∈ (0, 1) and small u > 0 (so t < R(u)),
d
1 − u d+1
t + O(u2 )
M0 (u, t)
d
−d
= t R(u)
P(∥Xu ∥2 ≤ t) =
d
M0 (u, R(u))
1 − u d+1
R(u) + O(u2 )

=t

d

=t

d


d
d
1+ −
+
(1 − t) u + O(u2 )
(d + 1)(d + 3) d + 1


d d + 2 − (d + 3)t
1+
u + O(u2 ) ,
(d + 1)(d + 3)


!

using −d + d(d + 3)(1 − t) = d(d + 2 − (d + 3)t) (Lean theorem log_concave_first_order_
d+2
, the coefficient of u is strictly negative, so P(∥Xu ∥2 ≤ t) < td
numerator). Whenever t > d+3
1
for all sufficiently small u > 0. Explicit Arb-certified finite-u witnesses at u = 1/5, t = d+2
d+3 + 100
are verified in Layer 1 for d = 1, 2, 3, 4.
7


3

Unimodal Endpoint Reduction and Equality Structure

By symmetry of Ui (sign flips and permutations) and Zi (phase rotations and permutations), we
may assume without loss of generality that the coordinates of a are real and ordered:
1 ≥ a1 ≥ a2 ≥ · · · ≥ an ≥ 0,

n
X

a2i = 1.

i=1

The following standard unimodality reduction reduces both Theorems 1.2 and 1.3 for all 0 < t ≤ t∗
to the single endpoint t = t∗ .
Lemma 3.1 (Endpoint Reduction). Let a ∈ S n−1 (real) or a ∈ SCn−1 (complex).
(a) The real map t 7→ VnR (a, t)/t and the complex map t 7→ VnC (a, t)/t2 are nonincreasing on
(0, ∞).
R
n−1 with equality iff a = ±e or a = √1 (±e ± e ), then
(b) If VnR (a, tR
i
i
j
∗ ) ≥ t∗ for all a ∈ S
2
R
R
Theorem 1.2 holds for all t ∈ (0, tR
∗ ], with strict inequality Vn (a, t) > t whenever t < t∗
and | supp(a)| ≥ 2.

n−1
C 2
with equality iff a = ωei or a = √12 (ω1 ei +
(c) Similarly, if VnC (a, tC
∗ ) ≥ (t∗ ) for all a ∈ SC
C
2
ω2 ej ), then Theorem 1.3 holds for all t ∈ (0, tC
∗ ], with strict inequality Vn (a, t) > t
C
whenever t < t∗ and | supp(a)| ≥ 2.

Proof. For (a), each Ui is symmetric log-concave on R and each Zi is radially symmetric log∼ R2 . By the Prékopa and Leindler theorem, the linear combination Pn ai Ui
concave on C =
i=1
P
has an even log-concave density fa on R (hence nonincreasing on [0, ∞)), and ni=1 ai Zi has
a radially symmetric log-concave density ga (|w|) on C (hence r 7→ ga (r) is nonincreasing on
[0, ∞)). Writing
VnR (a, t)
2
=
t
t

Z t
0

fa (r) dr = 2

Z 1
0

fa (tu) du,

2π
VnC (a, t)
= 2
2
t
t

Z t
0

rga (r) dr = 2π

Z 1
0

uga (tu) du,

monotonicity of fa and ga immediately implies that both ratios are nonincreasing in t > 0.
For (b) and (c), if a is not a coordinate vector or a 2-diagonal, then the endpoint assumption
R
C
C )/(tC )2 > 1), so (a) yields strict inequality for all t ∈ (0, t ].
gives VnR (a, tR
∗
∗ )/t∗ > 1 (resp. Vn (a, t∗√
∗
√
If a = √12 (e1 + e2 ), then V2R (a, t)/t = 2 − t/2 is strictly decreasing on (0, 2) and hence strictly
√
√
4
√
exceeds 1 on (0, tR
∗ ); in the complex case, g(1,1)/ 2 (r) = π 2 Area(D(0, 1/ 2) ∩ D(r, 1/ 2)) is
√
√
strictly decreasing on (0, 2), so t 7→ V2C (a, t)/t2 is strictly decreasing on (0, 2) and strictly
exceeds 1 on (0, tC
∗ ).

4

Proof of Theorem 1.2: The Real Cube

√
Pn
2
By Lemma 3.1, we fix t = tR
∗ = 2( 2 − 1) and 1 ≥ a1 ≥ a2 ≥ · · · ≥ an ≥ 0 with
i=1 ai = 1. If
R
a1 = 1, then a = e1 and VnR (e1 , tR
∗ ) = t∗ . Assume a1 < 1. We partition the remaining ordered
unit sphere into four exhaustive regimes:
Regime

Parameter Domain

Proof Method

R1
R2
R3
R4

a1 ≤ 13/20
a1 ∈ [13/20, 97/100], a2 ≤ 9/20
a1 ∈ [97/100, 1)
a1 ≥ 13/20, a2 ≥ 9/20, a21 + a22 ≤ 1

Global Fourier concavity + 30 Arb σ-boxes + tail
Partial Fourier midpoint + Lipschitz + tail (136)
Closed-form quartic-to-linear bound (Lean 4)
Closed-form strictly concave quadratic Q (Lean 4)

Note that every ordered vector with a1 < 1 falls into at least one regime (if a1 ≥ 97/100 it lies in
R3; if a1 ≤ 13/20 in R1; if a1 ∈ (13/20, 97/100) then either a2 ≤ 9/20 (R2) or a2 ≥ 9/20 (R4)).
8


4.1

Fourier Representation and Exact Envelopes
1
j=1 sinc(aj x) ∈ L (R) whenever n ≥ 2 (or a1 < 1

Because E[eixUj ] = sinc(x) := sinx x and
implies a2 > 0), Fourier inversion gives
VnR (a, t) =

2
π

Qn

Z ∞
0

n
sin(tx) Y
sinc(aj x) dx.
x j=1

(5)

Lemma 4.1 (Real sinc Log-Concavity and Ball and Hölder Envelopes). Let sinc(u) = (sin u)/u.
√
(a) The function u 7→ log sinc( u) is strictly decreasing and strictly concave on [0, π 2 ), with
2
sinc(x) ≤ e−x /6 for all x ∈ [0, π]. Consequently, for any M > 0, any x ∈ [0, π/M ], and
P
2
any b1 , . . . , bm ∈ [0, M ] with m
j=1 bj = s > 0,
2

sinc(M x)s/M ≤

m
Y

2

sinc(bj x) ≤ e−sx /6 .

j=1

(b) For all u ≥ π, | sinc(u)| ≤ min(11/50, 1/u). For all u ≥ 0, | sinc′ (u)| ≤ 1/2.
(c) For any M > 0, any s > 0, any b1 , . . . , bm ∈ [0, M ] with
m
Y
j=1

s/σ 2

| sinc(bj x)| ≤ sup | sinc(σx)|

2
j=1 bj = s, and any x ≥ π/M ,

Pm

−sx2 /6

≤ max e

σ∈(0,M ]

11 1
,
, min
50 M x


s/M 2 !

.

√
Q
2 2
Proof. For (a), the Weierstrass product sinc( u) = ∞
k=1 (1 − u/(k π )) gives
∞
∞
X
X
√
d
1
1
1
log sinc( u) = −
<
−
=− ,
2
2
2
2
du
k π −u
k π
6
k=1
k=1
∞
X
√
d2
1
u)
=
−
log
sinc(
<0
2
2
2
du
(k π − u)2
k=1

for all u ∈ [0, π 2 ). Concavity yields

log sinc(bj x)
x)
≥ log sinc(M
for 0 < bj ≤ M , while log sinc(bj x) ≤
M2
b2j

−b2j x2 /6; summing over j gives both inequalities.
For (b), | sinc(u)| ≤ 1/u is immediate from | sin u| ≤ 1, so | sinc(u)| ≤ 1/u < 11/50 for all
u ≥ 5; on [π, 5], Layer 1 certifies | sinc(u)| < 11/50 via 200 Arb intervals. For | sinc′ (u)| ≤ 1/2:
5
≤ 16
< 12 ; on [0, 4], Layer 1 certifies
when u ≥ 4, | sinc′ (u)| = |(cos u − sinc u)/u| ≤ 1+1/u
u
| sinc′ (u)| < 1/2 via 200 Arb intervals (using the alternating Taylor enclosure on [0, 1/2]).
For (c), weighted AM-GM (or Ball’s Hölder inequality with exponents s/b2j summing to
2

b2 /s

2

s/bj j
m
1) gives m
≤ supσ∈(0,M ] | sinc(σx)|s/σ . If σx ≤ π,
j=1 | sinc(bj x)| =
j=1 | sinc(bj x)|
2
2
then | sinc(σx)|s/σ ≤ e−sx /6 by (a). If σx > π, then | sinc(σx)| ≤ min(11/50, 1/(σx)). Since
2
2
11/50 < 1 and σ ≤ M , (11/50)s/σ ≤ (11/50)s/M . Moreover, the map σ 7→ σ −2 log(1/(σx))
√
has derivative σ −3 (2 log(σx) − 1) > 0 whenever σx > e, which holds for all σx > π; hence
2
2
(σx)−s/σ ≤ (M x)−s/M .

Q

4.2

Q

Regime R1: a1 ≤ M0 := 13/20

Set M0 = 13/20, p0 = 1/M02 = 400/169, Xlobe = π/tR
∗ , Xzero = π/M0 , and Xmax = 22. Note
that M0 Xlobe < π. Split (5) at Xlobe , Xzero , and Xmax :
1. On [0, Xlobe ], sin(tR
∗ x) ≥ 0 and Lemma 4.1(a) gives

p0
j=1 sinc(aj x) ≥ sinc(M0 x) . Separat2
(tR
∗ ) +1 3
sinc(M0 x)p0 dx ≥ π2 tR
∗ (ε −
x
18 ε )

Qn

2 R ε sin(tR
∗ x)

ing [0, 1/10] via sinc(u) ≥ 1 − u2 /6 (giving π 0
for ε = 1/10) and integrating [ε, Xlobe ] with Acb holomorphic quadrature (multiplied by
2
π ) yields I+ .
9


R
2. On [Xlobe , Xzero ], because 2π/tR
∗ ≈ 7.584 > 4.833 ≈ Xzero , we have sin(t∗ x) ≤ 0 throughout
Qn
2
[Xlobe , Xzero ], while j=1 sinc(aj x) ∈ [0, e−x /6 ]. Thus the contribution is bounded below

by −I− , where I− = π2

R Xzero − sin(tR∗ x) −x2 /6
Xlobe

e

x

dx.

3. On [Xzero , ∞), by Hölder’s inequality with weights a2j ,
2
π

n
Y
sin(tR
2
∗ x)
sinc(aj x) dx ≤ sup
x
Xzero
σ∈(0,M0 ] π
j=1

Z ∞

| sin(tR
2
∗ x)|
| sinc(σx)|1/σ dx.
x
Xzero

Z ∞

Crucially, keeping supσ outside the integral avoids smearing peaks across different σ. On
[Xmax , ∞), Lemma 4.1(c) yields the uniform analytic far-tail bound
TR1 =

2
π

3


1

2

2
Xmax

e−Xmax /6 +


p0
p0 M0p0 Xmax

,

using X∞ x−1 e−x /6 dx ≤ X32 e−X /6 and X∞ x−1 (M0 x)−p0 dx = (p0 M0p0 X p0 )−1 . On
2
[Xzero , Xmax ], if σ ≤ σcut := π/Xmax then σx ≤ π on the whole interval so | sinc(σx)|1/σ ≤
2
e−x /6 ; for σ ∈ [σcut , M0 ], we partition [σcut , M0 ] into 30 uniform Arb intervals [σj , σj+1 ]
and evaluate a 200-bin rigorous Arb Riemann upper sum on each.
2

R

2

R

−3 > 0, proving strict inequality
Layer 1 certifies I+ − I− − supσ Tail(σ) − tR
∗ ≥ 1.713 × 10
throughout Regime R1.

4.3

Regime R2: a1 ∈ [13/20, 97/100] and a2 ≤ 9/20

Here we separate the leading coordinate a1 and apply Lemma 4.1 to the remaining coordinates
√
a2 , . . . , an with sum of squares s2 = 1 − a21 and maximum coordinate M := min(9/20, s2 ).
Partition [13/20, 97/100] into 136 rational subintervals [uℓ , vℓ ] (step 1/200 on [13/20, 17/20]
and 1/800 on [17/20, 97/100]). On each box [uℓ , vℓ ] with midpoint a1,m = (uℓ + vℓ )/2 and
√
half-width ∆ = (vℓ − uℓ )/2, set s2,min = 1 − vℓ2 , s2,max = 1 − u2ℓ , M = min(9/20, s2,max ),
R

X0 = π/M , phi = s2,max /M 2 , and plo = s2,min /M 2 . Write K(a1 ; x) := sin(tx∗ x) sinc(a1 x) and
Q
P≥2 (x) := nj=2 sinc(aj x), and decompose (5) into [0, X0 ] and [X0 , ∞):
1. Main interval [0, X0 ]: By the triangle inequality,
2
π

Z X0
0

K(a1 ; x)P≥2 (x) dx ≥

2
π

Z X0
0

2
−
π

K(a1,m ; x)P≥2 (x) dx

Z X0
0

|K(a1 ; x) − K(a1,m ; x)| |P≥2 (x)| dx.

Because aj x ≤ π for all j ≥ 2 on [0, X0 ], Lemma 4.1(a) holds exactly on [0, X0 ]:
2
0 ≤ sinc(M x)phi ≤ P≥2 (x) ≤ e−s2,min x /6 . For the first term (before applying the
outer factor π2 ), we split [0, X0 ] into [0, ε] (ε = 1/10, lower-bounded analytically by
(tR )2 +a2

+s2,max

∗
1,m
tR
ε3 )), smooth sign-definite subintervals between all zeros of sin(tR
∗ (ε −
∗ x)
18
and sin(a1,m x) in (ε, X0 − εend ) (εend = 1/50, using sinc(M x)phi when K(a1,m ; x) ≥
2
0 and e−s2,min x /6 when K(a1,m ; x) ≤ 0), and the collar [X0 − εend , X0 ] bounded by
−s2,min (X0 −εend )2 /6

εend e a1,m (X0 −εend )2

. Multiplying by π2 gives the main lower bound. For the Lipschitz per-

′
turbation term on [0, X0 ], Lemma 4.1(b) gives |∂a1 K(a1 ; x)| = | sin(tR
∗ x) sinc (a1 x)| ≤ 1/2,
so

2
π

Z X0
0

∆
|K(a1 ; x) − K(a1,m ; x)| |P≥2 (x)| dx ≤
π
10

Z ∞

−s2,min x2 /6

e
0

s

dx = ∆

3
.
2πs2,min


2. Tail interval [X0 , ∞): Uniformly for all a1 ∈ [uℓ , vℓ ] (no midpoint approximation needed),
|K(a1 ; x)||P≥2 (x)| is bounded on [X0 , max(X0 , 24)] by a 120-bin Arb Riemann upper sum
using the interval A1 = [uℓ , vℓ ] and Lemma 4.1(c), and on [X∗ , ∞) (X∗ = max(X0 , 24)) by
2
|K(a1 ; x)| ≤ (uℓ x2 )−1 times e−s2,min x /6 + (M x)−plo :
2
TR2 =
πuℓ

3

−s2,min X∗2 /6

s2,min X∗3

e

+

1

!

(plo + 1)M plo X∗plo +1

.

R
−4 > 0.
Layer 1 certifies that every one of the 136 boxes satisfies VnR (a, tR
∗ ) − t∗ ≥ 9.991 × 10

4.4

Regime R3: a1 ∈ [97/100, 1) (Closed-Form Proof)

Write S = a1 U1 + Y , where Y =
exact fourth moment
E[Y 4 ] =

j=2 aj Uj is independent of U1 with E[Y

Pn

2 ] = 1 (1 − a2 ) and
1
3

n
n
n
2
1X
2 X 2 2
1 X
2 X
(1 − a21 )2
a4j +
aj ak =
a2j −
a4j ≤
5 j=2
3 2≤j<k
3 j=2
15 j=2
3

(6)

(formalized in MinimalSlabs.real_fourth_moment_bound). Conditioning on Y = y, the contR
R
∗
ditional slab probability P(|a1 U1 + y| ≤ tR
∗ ) equals a1 whenever |y| ≤ δ := a1 − t∗ > 0, and in
general satisfies
tR
(|y| − δ)+
∗
P(|a1 U1 + y| ≤ tR
)
≥
−
∀ y ∈ R,
∗
a1
2a1
R
R
because shifting the interval [−tR
∗ , t∗ ] of length 2t∗ by y reduces its overlap with [−a1 , a1 ]
R
by at most (|y| − (a1 − t∗ ))+ . Next, by the exact polynomial factorization (formalized in
MinimalSlabs.quartic_linear_identity and quartic_linear_bound)

27y 4 − 256δ 3 (y − δ) = (3y − 4δ)2 3y 2 + 8δy + 16δ 2 ≥ 0,


(7)

27
4
we have (|y| − δ)+ ≤ 256δ
3 y for all y ∈ R. Taking expectations over Y and applying (6) gives
R
VnR (a, tR
∗ ) − t∗ ≥


tR
27
1 − a1 
∗ (1 − a1 )
4
R
R 3
2
−
E[Y
]
≥
512t
(a
−
t
)
−
9(1
−
a
)(1
+
a
)
.
1
1
1
∗
∗
a1
512a1 δ 3
512a1 δ 3

3
2
On [97/100, 1), (a1 − tR
∗ ) is strictly increasing while (1 − a1 )(1 + a1 ) is strictly decreasing
(formalized in MinimalSlabs.r3_rhs_antitone). Evaluating at the left endpoint a1 = 97/100
with 8284/10000 < tR
∗ < 8285/10000 (formalized in MinimalSlabs.r3_endpoint_strict and
2
R 3
R
R
R
certified in Layer 1) gives 512tR
∗ (a1 −t∗ ) −9(1−a1 )(1+a1 ) ≥ 0.1557 > 0, proving Vn (a, t∗ ) > t∗
strictly throughout Regime R3.

4.5

Regime R4: a1 ≥ 13/20, a2 ≥ 9/20, a1 ≥ a2 , a21 + a22 ≤ 1 (Closed-Form Proof)

Write S = a1 U1 + a2 U2 + Z, where Z = nj=3 aj Uj is symmetric and independent of (U1 , U2 )
with E[Z 2 ] = 13 (1 − a21 − a22 ). For fixed z ∈ R, let Φa1 ,a2 ,t (z) := P(|a1 U1 + a2 U2 + z| ≤ t).
P

Lemma 4.2 (Global Zero-C4 Pointwise Trapezoidal Lower Bound). For any a1 ≥ a2 > 0, any
t > 0, and every z ∈ R,
(a1 + a2 − t)2 + z 2
Φa1 ,a2 ,t (z) ≥ 1 −
.
(8)
4a1 a2
Proof. The random variable W = a1 U1 + a2 U2 has the symmetric trapezoidal density fa1 ,a2 (w) =
a1 +a2 −|w|
on [a1 − a2 , a1 + a2 ], constant 2a11 on [0, a1 − a2 ], and zero beyond a1 + a2 . Notice that
4a1 a2

11


+a2 −w
≥ 4a2a1 a2 2 = 2a11 ≥ fa1 ,a2 (w)), we have
for every w ∈ R (including w ≤ a1 − a2 , where a14a
1 a2
2 −w)+
fa1 ,a2 (w) ≤ (a1 +a
. Hence the upper tail satisfies
4a1 a2

P(W > u) =

Z ∞
u

fa1 ,a2 (w) dw ≤

(a1 + a2 − u)2+
(a1 + a2 − u)2
≤
8a1 a2
8a1 a2

∀ u ∈ R.

Since W is symmetric, setting s := a1 + a2 − t gives
1 − Φa1 ,a2 ,t (z) = P(W > t − z) + P(W > t + z) ≤

s2 + z 2
(s + z)2 + (s − z)2
=
,
8a1 a2
4a1 a2

using the exact identity (s + z)2 + (s − z)2 = 2(s2 + z 2 ) (Lean theorem r4_symmetrization_
identity). This establishes (8) pointwise for every z ∈ R with zero z 4 error.
Applying Lemma 4.2 in Regime R4 and taking expectations over Z with E[Z 2 ] = 13 (1−a21 −a22 )
gives
1
2
2
2
(a1 + a2 − tR
Q(a1 , a2 )
∗ ) + 3 (1 − a1 − a2 )
R
R
VnR (a, tR
=
,
∗ ) − t∗ ≥ (1 − t∗ ) −
4a1 a2
4a1 a2
where

1
R 2
2
2
Q(a1 , a2 ) := 4(1 − tR
∗ )a1 a2 − (a1 + a2 − t∗ ) − (1 − a1 − a2 ).
3

Introducing rotated coordinates u = a1 + a2 and v = a1 − a2 (so 4a1 a2 = u2 − v 2 and a21 + a22 =
u2 +v 2
2 ), an exact algebraic reorganization (formalized in MinimalSlabs.r4_diagonalization)
gives
√
√
√
√
6Q(a1 , a2 ) = (13 − 12 2) u2 + (12 2 − 17) v 2 + 12(2 2 − 2) u + (48 2 − 74).
2 = 169 < 288 = 2 · 122 and 2 · 122 = 288 <
Both quadratic coefficients are strictly negative: 13√
√
26
2
289 = 17 (giving Hessian eigenvalues λ+ = 3 − 8 2 < 0 and λ− = 8 2 − 34
3 < 0, formalized
in r4_hessian_eig_plus_neg and r4_hessian_eig_minus_neg). Hence Q is strictly concave
on all of R2 .
The Regime R4 domain D4 = {(a1 , a2 ) : a1 ≥ 13/20, a2 ≥ 9/20, a1 ≥ a2 , a21 + a22 ≤ 1}
is compact and convex,
√ being the convex hull of the three vertices P1 = (13/20, 9/20), P2 =
(13/20, 13/20), P3 = ( 319/20, 9/20) together with the circular boundary arc Γ := {(a1 , a2 ) :
a21 + a22 = 1, a1 ≥ a2 ≥ 9/20}.

• At the two rational vertices, MinimalSlabs.r4_corner_P1_pos and r4_corner_P2_pos
(and Layer 1) certify Q(P1 ) ≥ 1.988 × 10−3 > 0 and Q(P2 ) ≥ 1.591 × 10−2 > 0.
• On the entire unit circle a21 + a22 = 1 (where v 2 = 2 − u2 ), substituting v 2 = 2 − u2 yields
the exact factorization (formalized in MinimalSlabs.r4_circle_factorization)
√
√
√ 
7Q a2 +a2 =1 (u) = (4 2 − 5)( 2 − u) 7u − (12 − 3 2) .
(9)
1

2

√
√
√
, 2], with
Here 4 2 − 5 > 0 (32 > 25) and on Γ we have u = a1 + a2 ∈ [ 319+9
20
√

√

12−3 2
> 134
≈ 1.1082 (formalized in r4_circle_root_lt_arc_min and
100 >
7
√
√
r4_arc_u_min_gt_134). Therefore Q > 0 strictly everywhere on Γ \ {(1/
2,√
1/ 2)}
√
(including P3 , where Layer 1 certifies Q(P3 ) ≥ 1.098 × 10−2 > 0) and Q(1/ 2, 1/ 2) = 0
(r4_diagonal_exact_zero).
√
√
By strict concavity of Q on R2 , Q(a
,
a
)
>
0
at
every
point
of
D
\
{(1/
2,
1/
2)}, and equality
1
2
4
√
√
holds only when (a1 , a2 ) = (1/ 2, 1/ 2) (hence a3 = · · · = an = 0). Combining Regimes R1
through R4 completes the proof of Theorem 1.2.
319+9
20

12


5

Proof of Theorem 1.3: The Complex Polydisc

By Lemma 3.1, we fix t = tC
∗ and 1 > a1 ≥ a2 ≥ · · · ≥ an ≥ 0 with

5.1

2
j=1 aj = 1.

Pn

Hankel Representation, Exact 2-Diagonal Formula, and Envelopes

For Z ∼ Unif(D), the two-dimensional characteristic function is radial:
 i Re(ξ̄Z) 

Ee

1
=
π

Z
|z|≤1

ei|ξ| Re(z) dA(z) =

2J1 (|ξ|)
=: jinc(|ξ|),
|ξ|

where Jν denotes the Bessel function of the first kind of order ν. Because 1\
D(0,t) (ξ) =
2πtJ1 (t|ξ|)/|ξ|, Plancherel’s theorem in R2 (passing to polar coordinates |ξ| = r) yields the exact
Hankel representation whenever a1 < 1:
VnC (a, t) =

Z ∞
0

tJ1 (tr)

n
Y

jinc(aj r) dr.

(10)

j=1

Lemma 5.1 (Exact Two-Disc Slab Probability and Threshold tC
∗ ). Let a1 ≥ a2 > 0 and
t > 0 satisfy a1 − a2 < t < a1 + a2 . Set s := a21 + a22 , c := 2a1 a2 , w := t2 − s (so |w| < c),
c1 :=

t2 +a21 −a22
t2 +a2 −a2
∈ (−1, 1), c2 := 2a22 t 1 ∈ (−1, 1), and
2a1 t

A(a1 , a2 , t) := a21 arccos(c1 ) + a22 arccos(c2 ) −

1p 2
c − w2 .
2

Then the unshifted two-disc slab probability ΦC
0 (a1 , a2 , t) := P(|a1 Z1 + a2 Z2 | ≤ t) equals
!
√
w
t2 A(a1 , a2 , t) 1 1 w c2 − w2
C
+ arcsin
.
(11)
Φ0 (a1 , a2 , t) =
+ +
2 π
c2
c
πa21 a22
√
√
√
In particular, at a1 = a2 = 1/ 2 (where s = c = 1, w = t2 − 1, c2 − w2 = t 2 − t2 ),
√


√
(2t2 − 1) arccos(1 − t2 ) + t(t2 + 1) 2 − t2
2
C e1 + e2
√ , t = 2t −
(0 < t < 2). (12)
V2
π
2
√
√

For t ∈ (0, 1] we have arccos(1 − t2 ) = arcsin(t 2 − t2 ), so π t2 − V2C ((e1 + e2 )/ 2, t) = FC (t)
where FC (t) is given by (1). Moreover, FC has a unique root tC
∗ ∈ (0, 1), satisfying FC (t) < 0 on
C , 1], and tC ∈ (0.8671146218586029, 0.8671146218586030).
(0, tC
),
F
(t)
>
0
on
(t
C
∗
∗
∗
1 )∩D(u,a2 ))
Proof. Let g(u) = Area(D(0,a
be the radial density of a1 Z1 + a2 Z2 , which equals πa1 2
π 2 a21 a22
1
for 0 ≤ u ≤ a1 − a2 and satisfies

′

g (u) = −

p

c2 − (u2 − s)2
π 2 a21 a22 u

(a1 − a2 < u < a1 + a2 ).

(13)

Integrating by parts in polar coordinates gives
ΦC
0 (a1 , a2 , t) = 2π

Z t
0

ug(u) du = πt2 g(t) − π

Z t
a1 −a2

u2 g ′ (u) du.

√
2
1 ,a2 ,t)
Here πt2 g(t) = t A(a
because a21 arccos c1 + a22 arccos c2 − 12 c2 − w2 is the exact lens
πa2 a2
1 2

intersection area Area(D(0, a1 ) ∩ D(t, a2 )). For the second term, setting v = u2 − s ∈ [−c, w]
gives 2u du = dv and
!
√
Z t
Z wp
2 − w2
1
1
1
w
c
w
2 ′
−π
u g (u) du =
c2 − v 2 dv = +
+ arcsin
,
2 π
c2
c
2πa21 a22 −c
a1 −a2
13


proving (11).
√
√
√
At a1 =
a
=
1/
2,
we
have
c
=
c
=
t/
2,
so
cos(2
arccos(t/
2)) =√t2 − 1 implies
2
1
2
√

1
2
2
2 arccos(t/ 2) = π − arccos(1 − t ), whence A = 2 π − arccos(1 − t ) − 21 t 2 − t2 . Using
also π2 + arcsin(t2 − 1) = arccos(1 − t2 ) in (11) yields (12) directly. Differentiating FC (t) =
√
(2t2 − 1) arccos(1 − t2 ) + t(t2 + 1) 2 − t2 − πt2 gives
p

FC′ (t) = 2t 2 arccos(1 − t2 ) + 2t 2 − t2 − π .
√
√
√

d
Since dt
2 arccos(1 − t2 ) + 2t 2 − t2 = 4 2 − t2 > 0 on (0, 2), the ratio FC′ (t)/(2t) increases
strictly from −π < 0 at t = 0 to 2 > 0 at t = 1. Hence FC decreases from FC (0) = 0 to a unique
negative minimum and then increases strictly to FC (1) = 2 − π/2 > 0, establishing uniqueness
−16 and
of tC
∗ ∈ (0, 1). Layer 1 certifies FC (tlo ) < 0 < FC (thi ) at tlo = 8671146218586029 · 10
thi = tlo + 10−16 , together with FC′ > 0 on [4/5, 99/100].


Lemma 5.2 (Bessel Log-Concavity and Nicholson Envelopes). Let j1,1 ≈ 3.83170597020751
denote the first positive zero of J1 , and jinc(u) := 2J1 (u)/u.
√
2 ), with
(a) The function u 7→ log jinc( u) is strictly decreasing and strictly concave on [0, j1,1
2
jinc(r) ≤ e−r /8 for all r ∈ [0, j1,1 ]. Consequently, for any M > 0, any r ∈ [0, j1,1 /M ], and
P
2
any b1 , . . . , bm ∈ [0, M ] with m
j=1 bj = s > 0,
2

jinc(M r)s/M ≤

m
Y

2

jinc(bj r) ≤ e−sr /8 .

j=1
7
(b) For all u ≥ j1,1 , |J1 (u)| ≤ 10081√u and | jinc(u)| ≤ min 50
, 50u813/2 . For all u ≥ 0, |J1 (u)| ≤


3
2
′
5 , |J2 (u)| ≤ 1, and | jinc (u)| = |2J2 (u)/u| ≤ 5 .

(c) For any M > 0, any s > 0, any b1 , . . . , bm ∈ [0, M ] with
m
Y

s/σ 2

| jinc(bj r)| ≤ sup | jinc(σr)|

−sr2 /8

≤ max e

σ∈(0,M ]

j=1

2
j=1 bj = s, and any r ≥ j1,1 /M ,

Pm

81
7
, min
,
50 50(M r)3/2


s/M 2 !

.

√
√
Q
d
2
Proof. For (a), the Weierstrass product jinc( u) = ∞
k=1 (1 − u/j1,k ) gives du log jinc( u) =
P
1
2
−1 < − P∞ j −2 = −1/8 (by Rayleigh’s formula P∞ j −2 =
− ∞
k=1 (j1,k − u)
k=1 1,k
k=1 ν,k
4(ν+1) at ν = 1)
√
P
d2
2
−2 < 0 on [0, j 2 ).
and du
u) = − ∞
2 log jinc(
k=1 (j1,k − u)
1,1
For (b), by Nicholson’s monotonicity theorem (Watson [11], Section 13.74), u 7→ u J1 (u)2 +
Y1 (u)2 is strictly decreasing on (0, ∞). Since J1 (j1,1 ) = 0, for every u ≥ j1,1 we have
q
q
√

81
2 u |J1 (u)| ≤ 2 u J1 (u)2 + Y1 (u)2 ≤ 2 j1,1 |Y1 (j1,1 )| <
= 1.62,
50

where Layer 1 certifies 2 j1,1 |Y1 (j1,1 )| < 81/50 in Arb (exact value ≈ 1.61498). Dividing by
√
2 u and u3/2 yields |J1 (u)| ≤ 10081√u and | jinc(u)| ≤ 50u813/2 for all u ≥ j1,1 . For u ≥ 52/10,
p

7
< 50
; on [j1,1 , 52/10], Layer 1 certifies | jinc(u)| < 7/50 over 240 Arb intervals. For
81
√
|J1 (u)| ≤ 3/5: on [j1,1 , ∞),
< 3/5, and Layer 1 certifies |J1 (u)| < 3/5 on [0, j1,1 ] over
81
50u3/2

100

j1,1

240 Arb intervals. From Bessel’s integral Jk (u) = π1 0π cos(kθ − u sin θ) dθ, |Jk (u)| ≤ 1 for all
k ∈ Z, u ∈ R. For |2J2 (u)/u| ≤ 2/5: on [8, ∞), the recurrence J2 (u) = u2 J1 (u) − J0 (u) gives
5
|2J2 (u)/u| ≤ u2 (1 + u2 ) ≤ 16
< 25 , and Layer 1 certifies |2J2 (u)/u| < 2/5 on [0, 8] over 300 Arb
intervals.
2
For (c), Hölder’s inequality gives the first bound. If σr ≤ j1,1 , part (a) gives e−sr /8 . If σr >

2
2
81
j1,1 , then (7/50)s/σ ≤ (7/50)s/M , and σ 7→ σ −2 log 50(σr)
has derivative σ −3 3 log(σr) −
3/2
R

3
3
2 − 2 log(81/50) > 0 for all σr ≥ j1,1 because Layer 1 certifies 3 log j1,1 > 2 + 2 log(81/50).
2
2
81
81
s/σ ≤ (
Hence ( 50(σr)
)s/M .
3/2 )
50(M r)3/2


14


5.2

Poisson-Kernel Green and Fubini Lemma and Sub-Gaussian Tail Bound

For a1 ≥ a2 > 0 and z ∈ C with |z| = r, define the shifted two-disc slab probability
ΦC (r) := P(|a1 Z1 + a2 Z2 + z| ≤ t) =

Z

g(w) dA(w),
|w−z|≤t

where g(w) = g(|w|) is the radial density of a1 Z1 + a2 Z2 .
Lemma 5.3 (Poisson-Kernel Green and Fubini Lower Bound). Suppose a1 ≥ a2 > 0 and
t > 0 satisfy a21 + a22 ≥ t2 and a1 − a2 < t. Set s := a21 + a22 , c := 2a1 a2 , w := t2 − s ≤ 0,
δ := t − (a1 − a2 ) > 0, and
√
c2 − w2
B(a1 , a2 , t) :=
> 0.
2πa21 a22
Then:
(a) Pointwise for every z ∈ C with |z| = r ∈ [0, δ], 14 ∆z ΦC (z) ≥ −B(a1 , a2 , t), and hence
dΦC
≥ −B(a1 , a2 , t)
d(r2 )

∀ r ∈ (0, δ),

2
ΦC (r) ≥ ΦC
0 (a1 , a2 , t) − B(a1 , a2 , t)r

∀ r ∈ [0, δ].

2
4
(b) Globally for all r ≥ 0, setting E := ΦC
0 (a1 , a2 , t) − B(a1 , a2 , t)δ + and C4 := E/δ ,


2
C
2
4
ΦC (r) ≥ ΦC
0 (a1 , a2 , t) − B(a1 , a2 , t)r − E 1{r>δ} ≥ Φ0 (a1 , a2 , t) − B(a1 , a2 , t)r − C4 r .

(c) For any Y = nj=3 aj Zj independent of (Z1 , Z2 ) with s3 := nj=3 a2j > 0, we have E|Y |2 =
s3 /2, E|Y |4 ≤ s23 /2, and for every u := 2δ 2 /s3 > 1, P(|Y | > δ) ≤ ue1−u . Consequently,
P

P

1
1
VnC (a, t) ≥ ΦC
C4 s23 , E · ue1−u
0 (a1 , a2 , t) − B(a1 , a2 , t)s3 − min
2
2


(14)

(where the second term in the minimum applies whenever 2δ 2 > s3 ).
Proof. For (a), because g ′ (u) → 0 continuously as u → (a1 − a2 )+ and as u → (a1 + a2 )− , the
radial density g is globally C 1 (R2 ) (and CR2 away from the two circles |w| = a1 ± a2 ). Applying
the divergence theorem twice to ΦC (z) = |w−z|≤t g(w) dA(w) gives, for |z| = r ∈ [0, δ],
∆z Φ (z) =
C

Z 2π
0

 (z + teiθ ) · eiθ

g ′ |z + teiθ |

t dθ.

|z + teiθ |

2

2

2

Writing u = |r+teiθ | (so u2 = r2 +t2 +2rt cos θ and t(t+r cos θ) = u +t2 −r ) and substituting (13)
(with g ′ (u) = 0 for u ≥ a1 + a2 ) yields
2
−∆z Φ (z) =
πa21 a22
C

Z 2π q
0

c2 − (u2 − s)2


+

dµr (θ),

Because 0 ≤ r ≤ δ ≤ t, the Poisson kernel identity

1
t2 − r 2
dµr (θ) :=
1+
2
|r + teiθ |2

!

dθ
.
2π

R 2π t2 −r2 dθ
0 |r+teiθ |2 2π = 1 implies that dµr is a

probability measure on [0, 2π]. Moreover, the exact expectation of u2 (θ) = |r + teiθ |2 under dµr
is
Z 2π
0

2π
1
dθ
u (θ) dµr (θ) =
(r2 + t2 + 2rt cos θ)
+
2 0
2π
(t2 + r2 ) + (t2 − r2 )
= t2 .
=
2
2

Z

15

Z 2π
0

dθ
(t − r )
2π
2

2


Now consider the concave upper semicircle q(v) :=
supporting tangent line at v = t2 :
L(v) :=

p

p

c2 − (v − s)2 on [s − c, s + c] and its

s − t2
(v − t2 ).
c2 − w2 + √
c2 − w2

By concavity of q, q(v) ≤ L(v) for all v ∈ [s − c, s + c]. Because s = a21 + a22 ≥ t2 , the slope
p
2
√s−t
is nonnegative, so L(v) ≥ L(s + c) > 0 = (c2 − (v − s)2 )+ for all v > s + c. Since
c2 −w2
rp≤ δ = t − (a1 − a2 ) implies u(θ)2 ≥ (t − r)2 ≥ (a1 − a2 )2 = s − c for every θ ∈ [0, 2π], we have
(c2 − (u2 − s)2 )+ ≤ L(u2 ) everywhere on [0, 2π]. Integrating against dµr gives
√
Z 2π

2
2
2 c2 − w2
C
2
2
−∆z Φ (z) ≤
L u (θ) dµr (θ) =
L(t ) =
= 4B(a1 , a2 , t).
πa21 a22 0
πa21 a22
πa21 a22
By the divergence theorem on D(0, R) (0 < R ≤ δ),
dΦC
2πR
=
dR

Z
|z|≤R

∆z ΦC (z) dA(z) ≥ −4B(a1 , a2 , t) · πR2 ,

dΦ
and dividing by 4πR2 gives d(R
2 ) ≥ −B(a1 , a2 , t), proving (a).
C

2
For (b), if r ≤ δ, 1{r>δ} = 0 and the bound reduces to (a). If r > δ, then ΦC
0 − Br ≤
2
C
2
C
4 4
4
ΦC
0 − Bδ ≤ E, so Φ0 − Br − E ≤ 0 ≤ Φ (r), and E1{r>δ} ≤ (E/δ )r = C4 r for all r ≥ 0.
1
For (c), each Zj ∼ Unif(D) satisfies E|Zj |2m = m+1
for all integers m ≥ 0. Let Gj ∼
CN (0, 1/2) be i.i.d. circularly symmetric complex Gaussians, so |Gj |2 ∼ Exp(2) and E|Gj |2m =
m!
m
we
2m . Since (m + 1)! ≥ 2 for all m ≥ 0 (formalized in MinimalSlabs.factorial_ge_pow2),
P
P
2m
2m
have E|Zj | ≤ E|Gj |
term-by-term. Expanding |Y |2m = ( aj Zj )m ( aj Z̄j )m and using
rotational invariance yields
2m

E|Y |

=

X
α3 +···+αn =m

!2 n
Y 2αj

n
X

j=3

j=3

m
α

aj E|Zj |2αj ≤ E

2m

aj Gj

=

m! m
s
2m 3

∀ m ≥ 0.

In particular, m = 2 gives E|Y |4 ≤ s23 /2 (also proved directly in Lean theorem complex_
m
2
fourth_moment_bound). Summing λm! E|Y |2m over m ≥ 0 gives E[eλ|Y | ] ≤ (1 − λs3 /2)−1
for all 0 < λ < 2/s3 . Optimizing λ = s23 − δ12 ∈ (0, 2/s3 ) when u = 2δ 2 /s3 > 1 yields
2

P(|Y | > δ) ≤ e−λδ (1 − λs3 /2)−1 = ue1−u . Taking expectations in (b) gives (14).

5.3

Five Exhaustive Complex Regimes

We partition the ordered complex unit sphere (1 > a1 ≥ a2 ≥ · · · ≥ an ≥ 0,
five exhaustive regimes:

2
j=1 aj = 1) into

Pn

Regime

Parameter Domain

Proof Method

C1
C2
C3
C4A
C4B

a1 ≤ 3/5
a1 ∈ [3/5, 993/1000], a2 ≤ 9/20
a1 ∈ [993/1000, 1)
a1 ≥ 3/5, a2 ≥ 9/20, a21 + a22 ≤ 97/100
a1 ≥ a2 ≥ 9/20, a21 + a22 ∈ [97/100, 1]

Global Hankel concavity + 28 Arb σ-boxes + tail
Partial Hankel midpoint + Lipschitz + tail
Closed-form quartic-to-linear bound (Lean 4)
Green and Fubini + Chernoff / partial Hankel
Local derivative monotonicity + Green and Fubini

Clearly every ordered vector with a1 < 1 falls into at least one regime (if a1 ≥ 993/1000 in C3;
if a1 ≤ 3/5 in C1; if a1 ∈ (3/5, 993/1000) then either a2 ≤ 9/20 (C2) or a2 ≥ 9/20, split by
a21 + a22 ≤ 97/100 (C4A) vs > 97/100 (C4B)).

16


Regime C1: a1 ≤ M0 := 3/5
Set M0 = 3/5, p0 = 1/M02 = 25/9, Rlobe = j1,1 /tC
∗ , Rzero = j1,1 /M0 , and Rmax = 22. Note
C
C
M0 Rlobe < j1,1 and Rzero ≈ 6.386 < j1,2 /t∗ ≈ 8.091, so J1 (tC
∗ r) ≥ 0 on [0, Rlobe ] and J1 (t∗ r) ≤ 0
on [Rlobe , Rzero ].
1. On [0, Rlobe ], Lemma 5.2(a) gives

Q

jinc(aj r) ≥ jinc(M0 r)p0 . Separating [0, ε] (ε = 1/10)

via J1 (u) ≥ u2 (1 − u2 /8) and jinc(u) ≥ 1 − u2 /8 yields
Acb quadrature evaluates [ε, Rlobe ], giving I+ .
2. On [Rlobe , Rzero ], J1 (tC
∗ r) ≤ 0 and
R Rzero C
2
C
−I− := Rlobe t∗ J1 (t∗ r)e−r /8 dr.

Rε

0 ≥

2
2
C 2
(tC
(tC
2
∗)
∗ ) ((t∗ ) +1) 4
ε , and
4 ε −
64

−r2 /8 ], giving the lower bound
j=1 jinc(aj r) ∈ [0, e

Qn

3. On [Rzero , ∞), Hölder’s inequality keeps supσ∈(0,M0 ] outside the integral. On [Rmax , ∞),
Lemma 5.2(b,c) gives the analytic far tail
TC1 =

81 tC
∗

q



4

100



3/2
Rmax

2

e−Rmax /8 +

3/2 p0

81/(50M0 )



β0 :=

,

β0
β0 Rmax

3p0 − 1
11
= ,
2
3

4
using R∞ r−1/2 e−r /8 dr ≤ R3/2
e−R /8 . On [Rzero , Rmax ], we bound σ ≤ j1,1 /Rmax by
2
e−r /8 and cover [j1,1 /Rmax , M0 ] by 28 Arb σ-intervals with 200-bin Arb Riemann upper
sums.
2

R

2

2
−3 > 0.
Layer 1 certifies I+ − I− − supσ Tail(σ) − (tC
∗ ) ≥ 1.443 × 10

Regime C2: a1 ∈ [3/5, 993/1000] and a2 ≤ 9/20
n
C
Writing K1 (a1 ; r) := tC
∗ J1 (t∗ r) jinc(a1 r) and P≥2 (r) :=
j=2 jinc(aj r), we apply adaptive
bisection starting from a uniform 1/100 partition of [3/5, 993/1000]. On each interval [u, v]
√
with midpoint a1,m , half-width ∆, s2,min = 1 − v 2 , s2,max = 1 − u2 , M = min(9/20, s2,max ),
R0 = j1,1 /M , phi = s2,max /M 2 , and plo = s2,min /M 2 :

Q

1. Main interval [0, R0 ]: On [0, R0 ], Lemma 5.2(a) holds exactly (0 ≤ jinc(M r)phi ≤
C 2
2
P≥2 (r) ≤ e−s2,min r /8 ). We split [0, R0 ] into [0, 1/10] (exact analytic lower bound (t∗4) ε2 −

2
C 2
2
(tC
∗ ) ((t∗ ) +a1,m +s2,max ) 4
ε ), sign-definite Acb subintervals delimited by all zeros of J1 (tC
∗ r)
64
and J1 (a1,m r) (using the first 15 Arb-certified zeros j1,1 , . . . , j1,15 with explicit assertion
−11 ), and the collar
j1,15 > max(tC
∗ , a1,m )R0,safe and explicit zero-bracket error Nbp · 10
2
[R0 − 1/50, R0 ] bounded directly via interval evaluation of |K1 (a1,m ; r)|e−s2,min R0,safe /8 . For
C
the midpoint perturbation on [0, R0 ], Lemma 5.2(b) gives |∂a1 K1 (a1 ; r)| = |tC
∗ J1 (t∗ r) ·
C
C
6t∗
r jinc′ (a1 r)| ≤ 3t5∗ · 2r
5 = 25 r, whence

Z R0
0

|K1 (a1 ; r) − K1 (a1,m ; r)| |P≥2 (r)| dr ≤ ∆

6tC
∗
25

Z ∞
0

2

re−s2,min r /8 dr =

24tC
∗
∆.
25s2,min

2. Tail interval [R0 , ∞): Uniformly for all a1 ∈ [u, v], we bound [R0 , R∗ ] (R∗ = max(R0 , 20))
by a 100-bin Arb Riemann
upper sum over A1 = [u, v] with Lemma 5.2(c), and [R∗ , ∞) by
√
6561

tC

|K1 (a1 ; r)| ≤ 5000u3/2∗r2 :
q

TC2 =

6561 tC
∗

4

5000u3/2

s2,min R∗3

−s2,min R∗2 /8

e

+

81/(50M 3/2 )
β2 R∗β2

plo !

,

β2 :=

3plo
+ 1.
2

Layer 1 certifies all 237 adaptive intervals with minimum margin ≥ 6.630 × 10−6 > 0.
17


Regime C3: a1 ∈ [993/1000, 1) (Closed-Form Proof)
Write S = a1 Z1 + Y where Y = nj=2 aj Zj is independent of Z1 with E|Y |4 ≤ (1 − a21 )2 /2
C
(Lemma 5.3(c)). Conditioning on Y = y ∈ C, when |y| ≤ δ := a1 − tC
∗ > 0, the disc D(−y, t∗ )
C
2
(t∗ )
lies entirely inside D(0, a1 ), so P(|a1 Z1 + y| ≤ tC
∗ ) = a2 . For general y ∈ C, the uncovered
P

1

C
part of D(−y, tC
∗ ) is contained in an annulus of outer radius t∗ and width at most (|y| − δ)+ ,
C
C 2
whose area is at most 2πtC
∗ (|y| − δ)+ (indeed, for |y| > δ, Area(D(−y, t∗ ) \ D(0, a1 )) ≤ π(t∗ ) −
C
2
C
2
π((t∗ − (|y| − δ))+ ) ≤ 2πt∗ (|y| − δ)+ ). Dividing by πa1 gives

P(|a1 Z1 + y| ≤ tC
∗) ≥

2
2tC
(tC
∗
∗)
−
(|y| − δ)+
2
2
a1
a1

∀ y ∈ C.

27
4
Applying the exact quartic-to-linear inequality (7) ((|y|−δ)+ ≤ 256δ
3 |y| ) and taking expectations
over Y yields
C 2
VnC (a, tC
∗ ) − (t∗ ) ≥

2
2
2 

(tC
27tC
tC
∗ ) (1 − a1 )
∗
∗ (1 − a1 )
C
C 3
2
4
−
256t
(a
−
t
)
−
27(1
−
a
)
.
E|Y
|
≥
1
∗
∗
1
a21
128a21 δ 3
256a21 δ 3

3
2
On [993/1000, 1), (a1 − tC
∗ ) increases while 1 − a1 decreases. Evaluating at a1 = 993/1000
(formalized with the conservative bracket 8671/10000 < tC
∗ < 8672/10000 in Lean theorem
C 3
2
c3_endpoint_strict and certified in Layer 1) gives 256tC
(a
∗ 1 − t∗ ) − 27(1 − a1 ) ≥ 0.06615 > 0.

Regime C4A: a1 ≥ 3/5, a2 ≥ 9/20, a1 ≥ a2 , a21 + a22 ≤ 97/100
We cover this compact two-dimensional domain by adaptive branch-and-bound starting from
a 1/25 × 1/25 grid on [3/5, 88/100] × [9/20, 7/10] (with the final row in a2 clipped to v2 =
min(u2 + 1/25, 7/10), giving a top row of width 1/100 covering [69/100, 7/10] with zero gap,
and pruning boxes with v1 < u2 or u21 + u22 > 97/100). On each box [u1 , v1 ] × [u2 , v2 ], we set
s3,min = max(3/100, 1 − v12 − v22 ) and s3,max = 1 − u21 − u22 , and test two rigorous lower bounds:
2
1. Spatial Green and Fubini plus Chernoff fast-path: Whenever u21 + u22 > (tC
∗ ) + 1/50
2
2
and tC
∗ − (v1 − u2 ) > 1/10, we pass to (s3 , η) coordinates where s3 = 1 − (a1 + a2 ) and
a2 −a2

η = a12 +a22 (monotone increasing in a1 and decreasing in a2 ), enclose ΦC
0 via the first-order
1

2

C
centered Mean Value Theorem form ΦC
0 (s3 , η) ∈ Φ0 (s3,m , ηm ) + ∂s3 Φ0 (s3 , η)(s3 − s3,m ) +
∂η Φ0 (s3 , η)(η − ηm ) using the exact partial derivatives (15) below (eliminating interval
dependency), and evaluate (14).

2. Two-coordinate partial Hankel lower bound: Otherwise, we decompose (10) with
Qn
C
kernel K2 (a1 , a2 ; r) = tC
∗ J1 (t∗ r) jinc(a1 r) jinc(a2 r) and remainder P≥3 (r) =
j=3 jinc(aj r)
√
at R0 = j1,1 /M3 (M3 = min(v2 , s3,max )), exactly as in Regime C2: midpoint Acb
quadrature on [1/10, R0 − 1/50] delimited by all zeros of J1 (tC
∗ r), J1 (a1,m r), J1 (a2,m r),
analytic small-r bound on [0, 1/10], exact interval collar on [R0 − 1/50, R0 ], zero-bracket
error, uniform interval tail on [R0 , R∗ ] (R∗ = max(R0 , 18)) plus analytic far tail
q

TC4A =

813 tC
∗



250000(u1 u2 )3/2



4
9/2
s3,min R∗

e

−s3,min R∗2 /8

+

3/2 plo

81/(50M3 )
β4 R∗β4


,

3plo + 5
,
2
and Lipschitz error min(Lgauss , L1,tight )d1 +min(Lgauss , L2,tight )d2 on [0, R0 ], where Lgauss =
β4 :=

24tC
−s3,min r2 /8 over [0, min(R , 16)]
∗
0
25s3,min , and L1,tight (resp. L2,tight ) integrates |∂a1 K2 (r)|e

√C

t∗
−32s3,min on
3/2 e
40000u1 u2
2
[16, R0 ] (valid since 16u2 ≥ 36/5 > j1,1 , |J2 | ≤ 1, and e−s3,min r /8 ≤ e−32s3,min for r ≥ 16).

via 48 Arb bins plus, whenever R0 > 16, the analytic damped tail

6561

Layer 1 certifies all 2471 adaptive boxes in Regime C4A with minimum margin ≥ 1.421×10−6 > 0.
18


Regime C4B: a1 ≥ a2 ≥ 9/20 and a21 + a22 ∈ [97/100, 1]

√
√
This regime contains the non-coordinate equality point (1/ 2, 1/ 2). Parameterize (a1 , a2 ) by
a2 −a2
s3 := 1 − (a21 + a22 ) ∈ [0, 3/100] and η := a12 +a22 ∈ [0, 3/5], setting ρ2 := 1 − s3 ∈ [97/100, 1]
1
2
2
√
ρ2 (1+η)
2
2
2
and τ := 1 − η so that a1 =
, a2 = ρ (1−η)
, c = ρ2 τ , w = t2 − ρ2 < 0, and
2
2
C
P := c2 − w2 = 2t2 ρ2 − t4 − ρ4 η 2 > 0. By Lemma 5.3(c), √
VnC (a, tC
∗ ) ≥ Ψ(s3 , η) := Φ0 (s3 , η) −
1
1
2 P
2
2 B(s3 , η)s3 − 2 C4 (s3 , η)s3 . Differentiating (11) and B = πρ4 τ explicitly gives:
4t2 A
∂s3 Φ C
,
0 =
6

4t2 (Aη τ + 2ηA) + 2ηw
∂η ΦC
0 =
4 2

√
P

ρ2
(arccos c1 − arccos c2 ),
πρ τ
πρ τ
2

2 3t2 ρ2 − 2t4 − ρ4 η 2
N ′ (η)τ + 4ηN (η)
√
∂s3 B =
,
∂ηη ΦC
(0,
η)
=
,
0
πτ 3
πτ P ρ6
√ (15)
2
2
2
where on the unit circle ρ = 1 (s3 = 0), N (η) := 4t (Aη τ + 2ηA) + 2η(t − 1) P and
√
2 −η 2
√
N ′ (η) = 4t2 (Aηη τ + 2A) + 2(t2 − 1)(P − η 2 )/ P with Aηη = − 2−t
(all four exact formulas
2τ P
are independently cross-checked against 50-digit finite differences to < 10−20 in Layer 2).
We split Regime C4B into two parts:
,

Aη =

• Local neighborhood [0, 1/100] × [0, 2/25] around the extremizer (s3 , η) = (0, 0): On
C
C 2
the boundary arc s3 = 0, ΦC
0 (0, 0) = (t∗ ) and by symmetry ∂η Φ0 (0, 0) = 0. Layer 1
C
certifies ∂ηη Φ0 (0, η) ≥ 0.01741 > 0 on all 8 Arb intervals covering η ∈ [0, 2/25], proving
C 2
ΦC
0 (0, η) > (t∗ ) for all η ∈ (0, 2/25]. Next, over 4 × 8 = 32 Arb boxes covering [0, 1/100] ×
e 3 , η) := ΦC (s3 , η) −
[0, 2/25], Layer 1 certifies C4 (s3 , η) ≤ 0.8503 < 1, hence Ψ(s3 , η) ≥ Ψ(s
0
1 2
1
2 B(s3 , η)s3 − 2 s3 , and certifies
e 3 , η) = ∂s ΦC (s3 , η) − 1 B(s3 , η) − 1 s3 ∂s B(s3 , η) − s3 ≥ 0.06816 > 0.
∂s3 Ψ(s
3 0
3
2
2
C 2
e 3 , η) ≥ Ψ(0,
e
Therefore Ψ(s3 , η) ≥ Ψ(s
η) = ΦC
0 (0, η) ≥ (t∗ ) √on the entire local box, with
strict inequality unless s3 = 0 and η = 0, i.e., a1 = a2 = 1/ 2 and a3 = · · · = an = 0.

• Outer C4B region [0, 3/100] × [0, 3/5] \ [0, 1/100] × [0, 2/25] (subject to (1 − s3 )(1 −
η) ≥ 81/200, i.e., a2 ≥ 9/20): Using centered MVT enclosures for ΦC
0 , Layer 1 certifies
C
2
−5
Ψ(s3 , η) − (t∗ ) ≥ 1.549 × 10 > 0 over all 502 adaptive boxes.


Combining Regimes C1 through C4B completes the proof of Theorem 1.3.

6

Supercritical Transition Diagram: Proof of Theorem 1.5

Proof of Theorem 1.5. We first establish
the large-t reversal. For any k ≥ 2, the √
random
√ √
√ sum
P
SkR = √1k kj=1 Uj is supported on [− k, k] with strictly positive density on (− k, k), and
√
√
P
SkC = √1k kj=1 Zj is supported on D(0, k) with strictly positive radial density on [0, k).
√
√ √
Hence for every t ≥ 2, V2R (d2 , t) = V2C (d2 , t) = 1, whereas for every √
k ≥ 3 and t ∈ [ 2, k),
R (t) =
both VkR (dk , t) < 1 and VkC (dk , t) < 1 strictly (and equal 1 for all t ≥ k). Likewise, V∞
√
p
2
C
−2t
erf(t 3/2) < 1 and V∞ (t) = 1 − e
< 1 for all t ≥ 2.
R
Part (a): Real crossings tR
2,3 and t2,∞ . We use the following elementary uniqueness criterion:
2
′′
if f ∈ C ([a, b]) has f strictly increasing on [a, b], f ′ (a) < 0 < f ′ (b), and f (a) > 0 > f (b), then
f has a unique zero t0 ∈ (a, b), with f > 0 on [a, t0 ) and f < 0 on (t0 , b]. Indeed, since f ′′
changes sign at most once from negative to positive, f ′ is either strictly increasing on [a, b] or
strictly decreasing on [a, c2 ] (staying below f ′ (a) < 0) and strictly increasing on [c2 , b]; in either
case f ′ has a unique root c ∈ (a, b), with f ′ < 0 on [a, c) and f ′ > 0 on (c, b]. Thus f is strictly

19


increasing on [c, b] up to f (b) < 0, so f < 0 throughout [c, b], while on [a, c], f decreases strictly
from f (a) > 0 to f (c) < 0, yielding the unique root t0 ∈ (a, c) and the claimed signs.
√ 3
√ √
For t ∈ [1/ 3, 2], the exact Irwin and Hall density of S3R gives V3R (d3 , t) = 1 − (3−243t) ,
√
√
2
while V2R (d2 , t) = 1 − ( 2−t)
. Define on [tR
∗ , 2] the two difference functions
2
(
R
D2,3
(t) :=

√

√
2 − t)2 (3 − 3t)3
−
,
2
24

r

R
D2,∞
(t) := erf

!
√
3
( 2 − t)2
t −1+
.
2
2

Their second derivatives are
3
R ′′
(D2,3
) (t) = 1 − (3 −

√

4

3t),

r

R
(D2,∞
)′′ (t) = 1 − 3

6 −3t2 /2
te
.
π

√
2
d
Both second derivatives are strictly increasing on [tR
, 2] (for the second, dt
(te−3t /2 ) =
∗
√
√
2
(1 − 3t2 )e−3t /2 < 0 for all t > 1/ 3, and tR
∗ > 1/ 3). Layer 1 (certify_supercritical_
transitions) certifies via outward-rounded Arb evaluations that
√
√
R
R
R ′ R
R ′
D2,3
(tR
(D2,3
) (t∗ ) < 0 < (D2,3
) ( 2),
∗ ) > 0 > D2,3 ( 2),
√
√
R
R
R
R
′
D2,∞
(tR
(D2,∞
)′ (tR
∗ ) > 0 > D2,∞ ( 2),
∗ ) < 0 < (D2,∞ ) ( 2),
R (1.01292) > 0 > D R (1.01293) and D R (1.02407) >
together with the sign-change brackets D2,3
2,3
2,∞ √
R (1.02408). Applying the uniqueness criterion to D R and D R
0 > D2,∞
on
[tR
∗ , 2], and
2,3
2,∞
√ √
√
combining with the large-t reversal on [ 2, 3) and [ 2, ∞), proves all assertions of (a),
R
including tR
2,3 < 1.01293 < 1.02407 < t2,∞ .
C
C ′
Part (b): Complex crossings tC
2,3 and t2,∞ . Differentiating Lemma 5.1 gives (V2 ) (d2 , t) =
√
√
√

2
4t
2 for t ∈ (0, 2). Define D C (t) := 1−e−2t −V C (d , t), with deriva2
2,∞
2
π 2 arccos(t/ 2)−t 2 − t
2
C
−2t
C
′
′
tive (D2,∞ ) (t) = 4te
− (V2 ) (d2 , t). Using centered Mean Value Theorem Arb enclosures
C (t ) + (D C )′ ([a, b])([a, b] − t )) with adaptive bisection, Layer 1 certifies:
(D2,∞
m
m
2,∞
C (t) > 0 on [0.867114, 1.00695] (which contains [tC , 1.00695] since tC > 0.867114);
1. D2,∞
∗
∗
C (1.00695) > 0 > D C (1.00696) and (D C )′ (t) < 0 throughout [1.00695, 1.00696];
2. D2,∞
2,∞
2,∞
√
C (t) < 0 on [1.00696, 1.414], while on [1.414, 2] monotonicity of both CDFs plus the
3. D2,∞
√
C ( 2) implies D C (t) < 0.
certified check V2C (d2 , 1.414) > 1 − e−4 = V∞
2,∞
√
C
C
Hence D2,∞
has a unique root tC
2,∞ ∈ (1.00695, 1.00696) on [t∗ , 2], with the claimed strict signs
C
C
on [tC
∗ , t2,∞ ) and (t2,∞ , ∞).
d
C
Finally, set D2,3 (t) := V3C (d3 , t) − V2C (d2 , t). By (10) and dt
[tJ1 (tr)] = trJ0 (tr),

V3C (d3 , t) =

Z ∞
0

r
tJ1 (tr) jinc √
3


3

(V3C )′ (t) =

dr,

Z ∞
0

r
trJ0 (tr) jinc √
3


3

dr,

√ 3
where differentiation under the
integral
sign
is
justified
by
the
Nicholson
decay
|
jinc(r/
3)| ≤
√
cj,3 r−9/2 for r ≥ r0 := j1,1 3, with cj,3 := (81 · 33/4 /50)3 . Both
integrands
are
entire
in
√
r; Layer 1 encloses V3C (d3 , t) and (V3C )′ (t) at any point t ∈ [tC
,
2]
by
splitting
[0,
∞)
into
∗
[0, 1/10] (elementary power-series√ enclosure), [1/10, 40] (Acb holomorphic quadrature), and
√
t cj,3
C and 2t cj,3 for (V C )′ , valid since 40/ 3 > j
[40, ∞) (Nicholson tail bounds 81
for
V
1,1
4
5/2
3
3
100 4·40
5 40
and 40tC
>
j
).
1,1
∗

20


Since V2C and V3C are CDFs, both derivatives are nonnegative, with (V2C )′ (t) ≤ 4t and
0 ≤ (V3C )′ (t) ≤ t

Z ∞
0

r
r jinc √
3

Z ∞

≤t


−r2 /8

re
0

3

dr

dr +

Z ∞

cj,3 r
r0

−7/2


dr = t 4 +

2cj,3
5/2

5r0

!

< 5t,

C )′ (t)| ≤
where the final strict inequality is Arb-certified in Layer 1. Consequently |(D2,3
√

d
2
max (V2C )′ (t), (V3C )′ (t) ≤ 5t < 6t on [tC
∗ , 2]. Similarly, since dt [trJ0 (tr)] = rJ0 (tr) − tr J1 (tr)
and |J0 |, |J1 | ≤ 1, for all t ≤ 101/100 we have

(V3C )′′ (t)

Z ∞

3
r
dr
≤
(r + tr ) jinc √
3
0
!
101 √
2
101
2
≤4+
+
=: L2,3 .
· 4 2π + cj,3
·
5/2
100
100 3r3/2
5r0
0
2


Using these exact bounds, Layer 1 certifies:
C (0.9992) > 0 > D C (0.9994);
1. D2,3
2,3
C )′ (t) ≤ −0.09085 < 0 throughout the collar [0.995, 1.005] (10 subintervals of width
2. (D2,3
C has
10−3 , combining midpoint (V3C )′ with the L2,3 radius and interval (V2C )′ ), proving D2,3
a unique root tC
2,3 ∈ (0.9992, 0.9994) inside [0.995, 1.005];
C (t) > 0 on [0.867114, 0.995] (136 adaptive Lipschitz boxes) and D C (t) < 0 on
3. D2,3
2,3
√
[1.005, 1.41] (251 adaptive Lipschitz boxes),
2] monotonicity plus the
√ while on [1.41,
C (t) < 0.
certified inequality V2C (d2 , 1.41) > V3C (d3 , 2) implies D2,3
√ √
Combining with the large-t reversal on [ 2, 3) and noting 0.9994 < 1.00695 completes the
proof of (b).

7

Four-Layer Verification Summary and Reproducibility

All scripts, Lean 4 proofs, tests, and GitHub Actions workflows are publicly archived under the MIT license at https://github.com/lluiseriksson/minimal-cube-polydis
c-slabs. Table 1 summarizes the outward-rounded Arb lower bounds certified by Layer 1
(verify/verify_zero_float.py, AST audit (0, 0, 0): zero float literals, zero float() calls,
zero floating-point library imports; full technical specification in Appendix A).
Table 1: Summary of Layer 1 zero-float Arb certificates (verify/certificates.json).
Regime

Domain

R1 (Real)
R2 (Real)
R3 (Real)
R4 (Real)

a1 ≤ 13/20
a1 ∈ [13/20, 97/100], a2 ≤ 9/20
a1 ∈ [97/100, 1) (Lean 4)
a1 ≥ 13/20, a2 ≥ 9/20 (Lean 4)

C1 (Cplx)
C2 (Cplx)
C3 (Cplx)
C4A (Cplx)
C4B loc.
C4B out.

a1 ≤ 3/5
28 σ-boxes
a1 ∈ [3/5, 993/1000], a2 ≤ 9/20
237 boxes
a1 ∈ [993/1000, 1) (Lean 4)
1 check
a1 ≥ 3/5, a2 ≥ 9/20, a21 + a22 ≤ 97/100
2471 boxes
(s3 , η) ∈ [0, 1/100] × [0, 2/25]
40 boxes
s3 ∈ [0, 3/100], outside local box
502 boxes
√
t ∈ [tR
exact + Arb
∗ , √2]
t ∈ [tC
397+ boxes
∗ , 2]

Thm 4 (R)
Thm 4 (C)

Units Certified Bound
30 σ-boxes
136 boxes
1 check
3 vertices

21

margin ≥ 1.713 × 10−3
margin ≥ 9.991 × 10−4
poly ≥ 0.1557
Q(P1,2,3 ) ≥ (1.988, 15.91, 10.98) × 10−3
margin ≥ 1.443 × 10−3
margin ≥ 6.630 × 10−6
poly ≥ 0.06615
margin ≥ 1.421 × 10−6
e ≥ 0.0681, C4 ≤ 0.8503
∂ηη Φ0 ≥ 0.0174, ∂s3 Ψ
margin ≥ 1.549 × 10−5
R
tR
2,3 ∈ (1.01292, 1.01293), t2,∞ ∈ (1.02407, 1.02408)
C
C
t2,3 ∈ (0.9992, 0.9994), t2,∞ ∈ (1.00695, 1.00696)


Layer 2 (verify/hp_check.py) independently confirms all identities, derivatives, thresholds,
supercritical crossings, and barrier witnesses at 50 decimal digits (HP_ALL_PASS). Layer 3
(pytest -W error tests/test_slabs.py) verifies the AST (0, 0, 0)
√ gate, all certificate margins
(including Theorem 1.5 brackets and finite-k saturation at t ≥ k), exact extremizers, and
C
adversarial negative controls (supercritical strict failure above tR
∗ and t∗ , log-concave barrier
d+2
violation above d+3 for d = 1, 2, 3, 4, AIM sign typo residual < −1.9, boundary rejection in
assert_unit_interior, and large-t reversal).
Layer 4 (the Lean 4.36.0 modules lean/MinimalSlabs.lean and lean/AuditAxioms.lean)
compiles in Init-only mode with strict warnings (-DwarningAsError=true), exporting
35 theorems with zero sorry, admit, or native_decide and axioms strictly contained in
{propext, Quot.sound}.
To be explicit about scope, Layer 4 formalizes the exact algebraic core
√
over Z, Q, and Z[ 2]: the Beta(d+2, 1) mean and first-order expansion coefficient of Theorem 1.1,
the exact quartic-to-linear identity (7) (quartic_to_linear_exact), the cleared-denominator
endpoint checks
the
√ for Regimes R3 and C3 (r3_endpoint_strict,√ c3_endpoint_strict),
√
complete Z[ 2] theory of Regime R4 (exact vanishing at (1/ 2, 1/ 2), negative Hessian
eigenvalues 169 < 288 < 289, exact circle factorization (9), and strict positivity at vertices
P1 , P2 , P3 ), the complex fourth-moment sub-Gaussian inequality (complex_fourth_moment_
bound), and the factorial inequality (m + 1)! ≥ 2m (factorial_ge_pow2). All real-analytic,
Fourier/Hankel, and transcendental inequalities are proved analytically in Sections 2 to 6 and
rigorously certified by Arb/Acb ball arithmetic in Layer 1.

A

Specification of Layer 1 Arb/Acb Certificates

For complete auditability, this appendix documents the five technical safeguards implemented in
verify/verify_zero_float.py at working precision flint.ctx.dps = 35:
1. Holomorphy domain and endpoint collar for acb.integral: On [0, R0 ] with R0 =
π/M (real) or R0 = j1,1 /M (complex), the fractional power sinc(M z)phi or jinc(M z)phi has
a branch point at z = R0 . To keep the integrand strictly holomorphic in an open complex
neighborhood of the integration path, every acb.integral call integrates over [ε, R0,safe ]
with ε = 1/10 and R0,safe = R0 − εend , εend = 1/50. The small-argument piece [0, ε] is
bounded below analytically via exact Taylor remainders, and the endpoint collar [R0,safe , R0 ]
2
is bounded directly by outward-rounded interval evaluation of |K(r)|e−smin R0,safe /6 (real)
2
or |K(r)|e−smin R0,safe /8 (complex) multiplied by εend .
2. Sign-change breakpoints and zero-bracket error: In Regime R2, sign changes of the
kernel occur at exact rational multiples of π. In Regimes C2 and C4A, the first 15 positive
zeros j1,1 , . . . , j1,15 of J1 are first Arb-certified to width < 10−12 via opposite-sign endpoint
evaluations, and every box explicitly asserts j1,15 > max(tC
∗ , a1,m , a2,m )R0,safe so no zero is
missed. Breakpoints are placed at the midpoints of j1,k /c (c ∈ {tC
∗ , a1,m , a2,m }). On each
subinterval [ra , rb ], the midpoint kernel ball K(rm ) is tested trichotomously: if K(rm ) > 0
(resp. < 0) strictly as an Arb ball, we integrate using the lower (resp. upper) envelope; if
K(rm ) straddles 0, we assert rb − ra < 10−6 and subtract rb − ra unconditionally. To cover
the < 10−12 bracket uncertainty of each breakpoint, we additionally subtract Nbp · 10−11
(valid since |K| ≤ 1 and the difference between upper and lower envelopes is ≤ 1).
3. σ-box interval propagation in Regimes R1 and C1: In the Hölder supremum over
σ ∈ (0, M0 ], we set scut = π/Rmax (R1) or scut = j1,1 /Rmax (C1). For σ ≤ scut , every
2
2
r ∈ [Rzero , Rmax ] satisfies σr ≤ π (resp. ≤ j1,1 ), so the Gaussian bound e−r /6 (resp. e−r /8 )
holds uniformly on the whole range. On [scut , M0 ], we partition into 30 (R1) or 28 (C1)
σ-intervals Sj = [σa , σb ], propagate the full interval Sj inside sinc(Sj r) (resp. jinc(Sj r)),

22


apply the conservative exponent plo = 1/σb2 whenever the upper amplitude is ≤ 1, and
take the maximum over all boxes.
4. Truncated top row in Regime C4A: The initial 1/25 × 1/25 grid on [3/5, 88/100] ×
[9/20, 7/10] has exact rational extent 7/25 in a1 and 1/4 = 6/25 + 1/100 in a2 ; the top
row is clipped by v2 = min(u2 + 1/25, 7/10) so that [69/100, 7/10] is covered with zero gap.
Boxes satisfying v1 < u2 or u21 + u22 > 97/100 are disjoint from the C4A domain (a1 ≥ a2 ,
a21 + a22 ≤ 97/100) and are pruned safely.
5. Locations of minimal certified margins: Table 2 records the exact rational boxes
achieving the smallest Arb lower margin in each adaptive box-verified regime (output
directly to verify/certificates.json).
Table 2: Exact rational boxes attaining the minimum Layer 1 Arb margin in each adaptive
regime.
Regime

Minimal-Margin Box

Certified Lower Margin

R2
C2
C4A
C4B outer

a1 ∈ [143/160, 179/200] = [0.89375, 0.895]
a1 ∈ [721/800, 1443/1600] = [0.90125, 0.901875]
(a1 , a2 ) ∈ [3/4, 151/200] × [3/5, 121/200]
(s3 , η) ∈ [1/1600, 1/800] × [17/200, 9/100]

9.9911 × 10−4
6.6304 × 10−6
1.4212 × 10−6
1.5490 × 10−5

References
[1] American Institute of Mathematics, Problem 1.48: Extremal slabs of the real cube and
complex polydisc, AIM Problem Lists (Conjectures of V. Milman, F. Barthe and A. Koldobsky,
and H. König), available at https://aimpl.org/convexgeometry/1/.
[2] K. Ball, Cube slicing in Rn , Proc. Amer. Math. Soc. 97 (1986), pp. 465 to 473.
[3] K. Ball, Volumes of sections of cubes and related problems, in Geometric Aspects of
Functional Analysis (1987/88), Lecture Notes in Math. 1376, Springer, Berlin, 1989, pp.
251 to 260.
[4] F. Barthe and A. Koldobsky, Extremal slabs in the cube and the Laplace transform, Adv.
Math. 174 (2003), pp. 89 to 114.
[5] H. König, On the best constants in the Khintchine inequality for Steinhaus variables, Israel
J. Math. 203 (2014), pp. 23 to 57.
[6] H. König, Non-central sections of the simplex, the cross-polytope and the cube, Adv. Math.
376 (2021), 107458.
[7] H. König and A. Koldobsky, Volumes of low-dimensional slabs and sections in the cube,
Adv. in Appl. Math. 47 (2011), pp. 894 to 907.
[8] P. Nayar and T. Tkocz, Extremal sections and projections of certain convex bodies: a survey,
in Harmonic Analysis and Convexity, Adv. Anal. Geom. 9, De Gruyter, Berlin, 2023, pp.
343 to 390 (arXiv:2204.04199).
[9] K. Oleszkiewicz and A. Pełczyński, Polydisc slicing in Cn , Studia Math. 142 (2000), pp.
281 to 294.
[10] J. D. Vaaler, A geometric inequality with applications to linear forms, Pacific J. Math. 83
(1979), pp. 543 to 553.
23


[11] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, Cambridge, 1944.

24
