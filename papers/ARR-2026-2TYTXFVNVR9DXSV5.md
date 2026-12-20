# Attainment of the Exact John-Nirenberg Constant in BMO^p for All p >= 1 and the Structural Obstruction to A_infty Bellman Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2TYTXFVNVR9DXSV5/](https://airr.science/papers/ARR-2026-2TYTXFVNVR9DXSV5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2TYTXFVNVR9DXSV5/ARR-2026-2TYTXFVNVR9DXSV5-v1.pdf](https://airr.science/papers/ARR-2026-2TYTXFVNVR9DXSV5/ARR-2026-2TYTXFVNVR9DXSV5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2TYTXFVNVR9DXSV5` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem27
- **AIRR-RATING-1.4 Screening:** 7.95/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262tytxfvnvr9dxsv5.v1](https://n2t.net/ark:/77985/a1arr20262tytxfvnvr9dxsv5.v1)

## How to Cite

> Lluis Eriksson (2026). Attainment of the Exact John-Nirenberg Constant in BMO^p for All p >= 1 and the Structural Obstruction to A_infty Bellman Duality. AIRR.SCIENCE, ARR-2026-2TYTXFVNVR9DXSV5 (v1). https://airr.science/papers/ARR-2026-2TYTXFVNVR9DXSV5/

```bibtex
@article{arr_2026_2tytxfvnvr9dxsv5,
  author  = {Lluis Eriksson},
  title   = {{Attainment of the Exact John-Nirenberg Constant in BMO^p for All p >= 1 and the Structural Obstruction to A_infty Bellman Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2TYTXFVNVR9DXSV5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2TYTXFVNVR9DXSV5/},
}
```

## Abstract

We resolve the open conjecture of Slavin and Vasyunin (St.\ Petersburg Math.\ J.\ 28, 2017; arXiv:1601.03848) by proving that for every p > 2, the exact John-Nirenberg constant _0(p) of ^p((0,1)) is attained in the weak-type John-Nirenberg inequality. Our proof is Bellman-free and applies uniformly to all p 1, unifying the known regime 1 p 2 with p > 2. Starting from a modified one-sided Riesz rising sun decomposition with exact component averages, we pass via conditional expectation with respect to the sunrise height to a one-variable L^p-oscillation constraint on (0,1], change variables to the exponential half-line, and combine shift-averaged Jensen convexity with an exact integration-by-parts sign cancellation governed by the strictly increasing dual kernel _p(r) = e^r _r^ |z-1|^p-2(z-1)e^-z\,dz. For every p 1, finite interval Q, nonconstant ^p(Q), subinterval J Q, and 0, setting Y = _0(p) /\| \|_ ^p(Q), we obtain \[ 1|J| |\t J: (t) - J \ | \1,\; e^2p e^-Y,\; (-(Y^p - p B_p Y^p-1)_+^1/p) \, \] where B_p = _c \| _p - c\|_L^p'(_+, e^-rdr) / _0(p)^p-1 <. The asymptotic prefactor e^B_p equals e^1 - 1/e at p = 1, equals e at p = 2, and obeys _p B_p / p = 1 - e^-1. Corollaries include a unified Bellman-free proof of _0(p) and the sharp Garnett-Jones distance bound for all p 1, plus explicit sharp-pole bounds for the integral constant C(, p) when p > 2. Finally, building on the four-regime Bellman representation of Slavin and Vasyunin (2017), we prove the exact asymptotic expansion as C: \[ b_p,C(0,C) = (_0(p))^p - 2p(p-2)3e(p+1)\, (p)^ p+1p-2\,(1-)^ p+1p-2 + O_p ((1-)^ p+2p-2 + (1-)^ p+1p-2 + 1), \] and derive the exact ^(p-2)/(p+1) e^- _0(p) asymptotic envelope of the single-interval A_ duality method for every p > 2. The continuous proofs of attainment, explicit integral bounds, and exact constants in Sections~2 through~4 are completely self-contained; a c

## Full Text

AIRR.SCIENCE · ARR-2026-2TYTXFVNVR9DXSV5 v1 [Mathematics] 19 Dec 2026

ATTAINMENT OF THE EXACT JOHN-NIRENBERG CONSTANT IN BMOP
FOR ALL P ≥ 1 AND THE STRUCTURAL OBSTRUCTION TO A∞ BELLMAN
DUALITY
LLUIS ERIKSSON
Abstract. We resolve the open conjecture of Slavin and Vasyunin (St. Petersburg Math. J. 28,
2017; arXiv:1601.03848) by proving that for every p > 2, the exact John-Nirenberg constant ε0 (p)
of BMOp ((0, 1)) is attained in the weak-type John-Nirenberg inequality. Our proof is Bellman-free
and applies uniformly to all p ≥ 1, unifying the known regime 1 ≤ p ≤ 2 with p > 2. Starting from
a modified one-sided Riesz rising sun decomposition with exact component averages, we pass via
conditional expectation with respect to the sunrise height to a one-variable Lp -oscillation constraint
on (0, 1], change variables to the exponential half-line, and combine shift-averaged Jensen convexity
with an exact
integration-by-parts sign cancellation governed by the strictly increasing dual kernel
R∞
Φp (r) = er r |z − 1|p−2 (z − 1)e−z dz. For every p ≥ 1, finite interval Q ⊂ R, nonconstant
φ ∈ BMOp (Q), subinterval J ⊆ Q, and λ ≥ 0, setting Y = ε0 (p)λ/∥φ∥BMOp (Q) , we obtain
o
n
1
1/p 
,
{t ∈ J : φ(t) − ⟨φ⟩J ≥ λ} ≤ min 1, e2p e−Y , exp −(Y p − pBp Y p−1 )+
|J|
where Bp = inf c∈R ∥Φp − c∥Lp′ (R+ ,e−r dr) /ε0 (p)p−1 < ∞. The asymptotic prefactor eBp equals
e1−1/e at p = 1, equals e at p = 2, and obeys limp→∞ Bp /p = 1 − e−1 . Corollaries include a unified
Bellman-free proof of ε0 (p) and the sharp Garnett-Jones distance bound for all p ≥ 1, plus explicit
sharp-pole bounds for the integral constant C(ε, p) when p > 2. Finally, building on the four-regime
Bellman representation of Slavin and Vasyunin (2017), we prove the exact asymptotic expansion
as C → ∞:
p+1
p+1
p+2
p+1
p 2p(p − 2)
+1 
Γ(p) p−2 (1 − ξ) p−2 + Op (1 − ξ) p−2 + (1 − ξ) p−2
,
bp,C (0, C) = ε0 (p)ξ −
3e(p + 1)
and derive the exact λ(p−2)/(p+1) e−ε0 (p)λ asymptotic envelope of the single-interval A∞ duality
method for every p > 2. The continuous proofs of attainment, explicit integral bounds, and
exact constants in Sections 2 through 4 are completely self-contained; a companion MIT repository
provides zero-float rational interval certificates for the explicit constants and finite-C obstructions,
65-digit cross-checks, adversarial tests, and a constructive Init-only Lean 4.36.0 formalization of
the discrete and algebraic pillars.

1. Introduction and Main Results
For a finite open interval Q ⊂ R and a locally integrable
real-valued function φ ∈ L1 (Q), denote
R
−1
its average on any subinterval J ⊆ Q by ⟨φ⟩J = |J|
J φ(t) dt. For each p ∈ [1, ∞), the p-based
BMO seminorm on Q is defined by
 1 Z
1/p
p
∥φ∥BMOp (Q) :=
sup
φ(t) − ⟨φ⟩J dt
.
(1.1)
interval J⊆Q |J| J
The celebrated John-Nirenberg theorem [3] asserts that functions in BMO(Q) have exponentially
decaying distribution functions: for each p ≥ 1 there exist constants c0 > 0 and K < ∞ such that
for every interval Q, every φ ∈ BMOp (Q) with ∥φ∥BMOp (Q) > 0, every subinterval J ⊆ Q, and
2020 Mathematics Subject Classification. Primary 42B35; Secondary 42A05, 46E30, 49K20.
Key words and phrases. BMO, John-Nirenberg inequality, weak-type attainment, Riesz rising sun lemma, Bellman
functions, A∞ weights.
1


2

LLUIS ERIKSSON

every λ ≥ 0,


1
c0 λ
.
{t ∈ J : |φ(t) − ⟨φ⟩J | ≥ λ} ≤ K exp −
|J|
∥φ∥BMOp (Q)

(1.2)

Equivalently, in integral form, there is a critical threshold ε0 (p) > 0 (the John-Nirenberg constant
of BMOp on an interval) such that for every ε ∈ [0, ε0 (p)) there exists a smallest finite constant
C(ε, p) satisfying
⟨eφ ⟩J ≤ C(ε, p)e⟨φ⟩J

whenever ∥φ∥BMOp (Q) ≤ ε.

(1.3)

In other words, ε0 (p) is the supremum of all exponents c0 for which (1.2) holds with some finite
prefactor K = K(c0 , p). A subtle and fundamental question is whether this critical exponent ε0 (p)
is actually attained in the weak-type inequality (1.2), that is, whether (1.2) holds with c0 = ε0 (p)
itself and a finite constant K = K(p) independent of φ, J, and λ.
The determination of ε0 (p) and its weak-type attainment on intervals has a rich history over
more than three decades. Korenovskii [5] established ε0 (1) = 2/e and weak-type attainment for
p = 1 via equimeasurable rearrangements, and Lerner [6] later gave a short stopping-time proof
yielding sharp constants for p = 1. For p = 2, Slavin and Vasyunin [8] solved the integral-form
Bellman problem to obtain ε0 (2) = 1 and C(ε, 2) = e−ε /(1 − ε), while Vasyunin and Volberg [11]
determined the exact weak-type Bellman function for BMO2 , proving (1.2) at c0 = ε0 (2) = 1 with
optimal global constant K(2) = e (see also [7, Section 1]). Extending the Bellman method beyond
p = 2 required passing to the dual A∞ domain ΩC = {(x1 , x2 ) ∈ R2 : ex1 ≤ x2 ≤ Cex1 } and
computing the lower Bellman function
n
o
bp,C (x) := inf ⟨|φ|p ⟩Q : ⟨φ⟩Q = x1 , ⟨eφ ⟩Q = x2 , [eφ ]A∞ (Q) ≤ C ,
(1.4)
where [w]A∞ (Q) := supJ⊆Q ⟨w⟩J e−⟨log w⟩J . Using this duality, Slavin [7] proved that for all p ∈ [1, 2],

1/p Z ∞
1/p
 
Z 1
p
p−1 t
p −z
Γ(p) −
t e dt + 1
=
|z − 1| e dz
,
(1.5)
ε0 (p) =
e
0
0
and deduced weak-type attainment for p ∈ (1, 2] with prefactor (p − 1)−1/(2−p) (which blows up
as p → 1+ ). Subsequently, Slavin and Vasyunin [10] constructed an intricate four-regime Bellman
function (combining tangential foliations, an affine transition strip, and a chordal cup) to prove
that the exact same formula (1.5) holds for all p > 2. However, their duality argument failed to
establish weak-type attainment for p > 2, and they stated explicitly in [10, Section 1]:
“It was shown in [7] that the constant ε0 (p) is attained in the weak-type JohnNirenberg inequality for 1 < p ≤ 2 (the case p = 1 was treated in [5] and [6], while
the case p = 2 had been previously addressed in [11]). However, the method used to
show this fact for p ≤ 2 fails for p > 2, and we do not actually know if the constant
is attained (though we conjecture that it is).”
They also remarked that, unlike the case 1 < p ≤ 2 where C(ε, p) = e−ε/ε0 (p) /(1 − ε/ε0 (p)) near
ε0 (p), no usable explicit estimate for C(ε, p) was known for p > 2.
The purpose of this paper is threefold: first, to prove the Slavin-Vasyunin attainment conjecture
completely for all p > 2 via a unified, Bellman-free argument valid simultaneously for all p ≥ 1;
second, to derive explicit sharp-pole bounds for C(ε, p) and exact properties of the resulting dual
constants; and third, to establish the exact asymptotic obstruction showing quantitatively why the
A∞ Bellman duality method breaks down for every p > 2.
To state our main result, define for p ≥ 1 and r ≥ 0 the dual kernel
Z ∞
r
Φp (r) := e
|z − 1|p−2 (z − 1)e−z dz,
(1.6)
r


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

3

with the convention |z − 1|−1 (z − 1) := sgn(z − 1) when p = 1. Let p′ = p/(p − 1) for p > 1 and
p′ = ∞ for p = 1, and define
Ap
Ap := inf ∥Φp − c∥Lp′ (R+ ,e−r dr) ,
Bp :=
,
(1.7)
c∈R
ε0 (p)p−1
R∞
′
′
where R+ = [0, ∞) and ∥g∥Lp′ (R+ ,e−r dr) = ( 0 |g(r)|p e−r dr)1/p for p′ < ∞.
Theorem 1.1 (Weak-type attainment for all p ≥ 1 and resolution of the Slavin-Vasyunin conjecture for p > 2). Let p ∈ [1, ∞), let Q ⊂ R be a finite interval, and let φ ∈ BMOp (Q) with
∥φ∥BMOp (Q) > 0. Then Bp < ∞, and for every subinterval J ⊆ Q and every λ ≥ 0, setting
Y := ε0 (p)λ/∥φ∥BMOp (Q) ,
n
o
1
1/p 
.
(1.8)
{t ∈ J : φ(t) − ⟨φ⟩J ≥ λ} ≤ min 1, e2p e−Y , exp −(Y p − pBp Y p−1 )+
|J|
Consequently, for every λ ≥ 0,
1
{t ∈ J : φ(t) − ⟨φ⟩J ≥ λ} ≤ min(e2p , epBp ) e−Y ,
|J|

(1.9)

and the two-sided distribution function satisfies the same estimate with an additional factor of 2,
namely


1
ε0 (p)λ
2p pBp
{t ∈ J : |φ(t) − ⟨φ⟩J | ≥ λ} ≤ 2 min(e , e ) exp −
.
(1.10)
|J|
∥φ∥BMOp (Q)
In particular, ε0 (p) is attained in the weak-type John-Nirenberg inequality (1.2) for every p ≥ 1
(resolving the Slavin-Vasyunin conjecture for all p > 2). Furthermore, in the large-deviation regime
λ → ∞,
1
{t ∈ J : φ(t) − ⟨φ⟩J ≥ λ} ≤ eBp .
(1.11)
lim sup eY
|J|
λ→∞
Remark 1.2 (Sharpness and unified recovery of classical results). The exponent ε0 (p) in Theorem 1.1
is sharp for every p ≥ 1: for φ∗ (t) = log(1/t) on Q = (0, 1), one has ∥φ∗ ∥BMOp (Q) = ε0 (p),
⟨φ∗ ⟩Q = 1, and |{t ∈ (0, 1) : φ∗ (t) − 1 ≥ λ}| = e−1 e−λ = e−1 e−Y for all λ ≥ 0. Thus Theorem 1.1
simultaneously yields a self-contained, Bellman-free proof of the exact John-Nirenberg constant
(1.5) for all p ≥ 1, unifying [5, 8, 7, 10], as well as the sharp Garnett-Jones distance lower bound
inf

f ∈L∞ (Q)

∥φ − f ∥BMOp (Q) ≥

ε0 (p)
min{εφ , ε−φ }

(1.12)

for all p ≥ 1, where εφ = sup{ε > 0 : eεφ ∈ A∞ (Q)}. Moreover, the global prefactor e2p in (1.9)
stays bounded uniformly as p → 1+ , while the one-sided asymptotic prefactor eBp in (1.11) equals
e1−1/e ≈ 1.8816 at p = 1 and equals e at p = 2 (matching the optimal global constant K(2) = e
of [11] in (1.2)).
Integrating (1.8) via the layer-cake representation immediately resolves the lack of explicit
integral-form bounds for p > 2 noted in [10].
Corollary 1.3 (Explicit sharp-pole integral John-Nirenberg constant for all p ≥ 1). For every p ≥ 1
and every ε ∈ [0, ε0 (p)), the optimal integral John-Nirenberg constant C(ε, p) in (1.3) satisfies
min(e2p , epBp ) ε/ε0 (p)
e−ε/ε0 (p)
≤ C(ε, p) ≤ 1 +
,
1 − ε/ε0 (p)
1 − ε/ε0 (p)
and its sharp-pole residue as ε ↑ ε0 (p) satisfies


ε 
ε 
e−1 ≤ lim inf 1 −
C(ε, p) ≤ lim sup 1 −
C(ε, p) ≤ eBp .
ε0 (p)
ε
(p)
ε↑ε0 (p)
0
ε↑ε0 (p)

(1.13)

(1.14)


4

LLUIS ERIKSSON

Next, we record exact structural properties of ε0 (p) and Bp across p ∈ [1, ∞), including a
p
curious
Pp exactj connection between ε0 (p) at integer p and derangement (subfactorial) numbers !p :=
p! j=0 (−1) /j!.
Proposition 1.4 (Exact integer formulas and large-p asymptotics of ε0 (p) and Bp ). The constants
ε0 (p) and Bp satisfy the following exact identities and bounds:
(i) For every integer p ≥ 1,

!p,
if p is even,
ε0 (p)p = 2 p!

−!p, if p is odd.
e
In particular, ε0 (1) = 2/e, ε0 (2) = 1, ε0 (3)3 = 12/e − 2, ε0 (4)4 = 9, ε0 (5)5 = 240/e − 44,
and ε0 (6)6 = 265.
(ii) At p = 1, B1 = 1 − e−1 . At p = 2, Φ2 (r) = r for all r ≥ 0, A2 = 1, and B2 = 1.
(iii) Let Bp (0) := ∥Φp ∥Lp′ (R+ ,e−r dr) /ε0 (p)p−1 ≥ Bp . Then both Bp and Bp (0) satisfy the exact
large-p limit
Bp (0)
Bp
= lim
= 1 − e−1 .
(1.15)
lim
p→∞
p→∞ p
p
Finally, we explain quantitatively why the A∞ Bellman approach of Slavin [7] succeeds for
1 < p ≤ 2 and fails for every p > 2. For C > 1, let ξ = ξ + (C) ∈ (0, 1) and ξ − = ξ − (C) < 0 denote
the unique positive and negative roots of (1 − ξ)eξ = 1/C. In [7], Slavin proved two key facts: first,
a sharp p-independent distribution bound for logarithms of AC
∞ weights,
−

+

1
ξ + e−ξ /ξ −λ/ξ+
{t ∈ J : φ(t) − ⟨φ⟩J ≥ λ} ≤ +
e
|J|
ξ − ξ−

(λ ≥ −ξ − , [eφ ]A∞ (Q) ≤ C),

(1.16)

and second, for p ∈ (1, 2] and C ≥ ep−2 /(p − 1), the exact single-interval Bellman identity
bp,C (0, C) = (ε0 (p)ξ + (C))p . Rescaling φ to βφ with β = ε0 (p)ξ + (C) cancels ξ + in the exponent of (1.16) at a fixed finite C, immediately yielding weak-type attainment for 1 < p ≤ 2. In [10],
Slavin and Vasyunin proved that for every p > 2 and every C > C0 (p), bp,C (0, C) = bp,C (0, C) is
given explicitly by a four-regime formula (reviewed in Section 5). Our third main theorem gives
the exact leading asymptotic defect between bp,C (0, C) and (ε0 (p)ξ)p as C → ∞.
Theorem 1.5 (Exact asymptotic obstruction to A∞ Bellman duality for p > 2). Fix p > 2, let
C > C0 (p), and set ξ = ξ + (C) ∈ (0, 1) and δ = 1 − ξ. As C → ∞ (equivalently δ ↓ 0), Slavin and
Vasyunin’s exact lower Bellman function (1.4) satisfies
p+2
p+1
p+1
p
+1 
,
(1.17)
bp,C (0, C) = ε0 (p)ξ − κp δ p−2 + Op δ p−2 + δ p−2
where the leading defect coefficient is strictly positive and given in closed form by
κp :=

p+1
2p(p − 2)
Γ(p) p−2 > 0.
3e(p + 1)

(1.18)

Consequently:
(i) For every p > 2, there exists C1 (p) > C0 (p) such that bp,C (0, C)1/p < ε0 (p)ξ + (C) strictly
for all C ≥ C1 (p), in contrast to the exact equality bp,C (0, C)1/p = ε0 (p)ξ + (C) for 1 < p ≤ 2
and C ≥ ep−2 /(p − 1).
(ii) Define the single-interval A∞ tail envelope generated by (1.16) under the sharp Bellman
duality restriction β ≤ bp,C (0, C)1/p :


−
+
bp,C (0, C)1/p
ξ + (C)e−ξ (C)/ξ (C)
Mp (λ) := inf
exp −
λ .
(1.19)
ξ + (C) − ξ − (C)
ξ + (C)
C>C1 (p)


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

Setting cp := κp /(p ε0 (p)p ) > 0, one has the exact large-deviation asymptotics

 p−2
 − 3 (p + 1)ε0 (p)cp p+1 p−2 −ε0 (p)λ
Mp (λ) = 1 + o(1) e p+1
λ p+1 e
(λ → ∞).
p−2

5

(1.20)

In particular, limλ→∞ eε0 (p)λ Mp (λ) = +∞ with exact algebraic growth order λ(p−2)/(p+1) .
The exponent (p + 1)/(p − 2) in (1.17) diverges to +∞ as p ↓ 2+ , reflecting an infinite-order
flat transition at p = 2 where the chordal cup R4 and affine trolleybus R2 of [10] collapse into the
uniform tangential foliation of [7].
Structure of the paper. Section 2 establishes the modified one-sided Riesz rising sun decomposition and the exact conditional-expectation reduction to the exponential half-line, including the
self-contained linear growth bound U (x + 1) − U (x) ≤ e. Section 3 proves the shift-averaging identity, the exponential Hardy inequality, the strict monotonicity Φ′p (r) > 0 and sign cancellation, and
completes the proofs of Theorem 1.1 and Corollary 1.3. Section 4 proves Proposition 1.4. Section 5
proves Theorem 1.5. Section 6 documents our five-layer computational and formal verification suite
(exact zero-float rational interval arithmetic, 65-digit precision cross-checks, adversarial tests, and
constructive Init-only Lean 4.36.0 formalization of the discrete and algebraic pillars).
2. One-Sided Riesz Sunrise Decomposition and Conditional-Expectation Reduction
By affine invariance of the BMOp seminorm (1.1) and the distribution function in (1.8), it
suffices to work on the unit interval Q = (0, 1) with a function φ ∈ BMOp ((0, 1)) normalized so
that ⟨φ⟩(0,1) = 0 and ∥φ∥BMOp ((0,1)) ≤ 1.
Our first lemma constructs a nested one-parameter family of open subsets Eh ⊆ (0, 1) whose
connected components all carry the exact average h, including any component touching the left
endpoint 0.
Lemma 2.1 (Modified one-sided Riesz rising sun decomposition). Let φ ∈ L1 ((0, 1)) satisfy
Rt
R1
0 φ(t) dt = 0, and put F (t) := 0 φ(r) dr for t ∈ [0, 1]. For each h > 0, define gh (t) := F (t) − ht
on [0, 1],

b∗ (h) := max s ∈ [0, 1] : gh (s) ≥ 0 ,
(2.1)
and the open set
 
Eh := 0, b∗ (h) ∪ t ∈ (b∗ (h), 1) : ∃ s ∈ (t, 1] such that gh (s) > gh (t) .
(2.2)
Then for every h > 0:
(a) b∗ (h) ∈ [0, 1) is well-defined and satisfies gh (b∗ (h)) = 0.
(b) Eh is open,
R and every connected component I = (a, b) of Eh satisfies ⟨φ⟩I = h. Consequently, Eh φ(t) dt = h|Eh |.
(c) Every Lebesgue point t ∈ (0, 1) of φ with φ(t) > h belongs to Eh ∪ {b∗ (h)}. In particular,
|{t ∈ (0, 1) : φ(t) > h} \ Eh | = 0.
(d) If 0 < h1 < h2 , then b∗ (h2 ) ≤ b∗ (h1 ) and Eh2 ⊆ Eh1 .
Proof. Since F is absolutely continuous on [0, 1] with F (0) = F (1) = 0, the function gh is continuous
on [0, 1] with gh (0) = 0 and gh (1) = −h < 0. Hence the closed set {s ∈ [0, 1] : gh (s) ≥ 0}
is nonempty and excludes 1, so its maximum b∗ (h) lies in [0, 1) and satisfies gh (b∗ (h)) = 0 by
continuity, proving (a).
For (b), Eh is clearly open in (0, 1) by continuity of gh , and (0, b∗ (h)) (when b∗ (h) > 0) is a
R b∗ (h)
connected component of Eh because b∗ (h) ∈
/ Eh . On this component, 0
(φ − h) = gh (b∗ (h)) −
gh (0) = 0, so ⟨φ⟩(0,b∗ (h)) = h. Now let I = (a, b) be any connected component of Eh contained
in (b∗ (h), 1). We claim gh (a) = gh (b). Because b ∈
/ Eh (either b = 1 or b ∈ (b∗ (h), 1) \ Eh ),
we have gh (s) ≤ gh (b) for every s ∈ [b, 1]. Let t ∈ (a, b) be arbitrary, and let s0 ∈ [t, 1] attain


6

LLUIS ERIKSSON

max[t,1] gh . Since t ∈ Eh , gh (s0 ) > gh (t). If s0 ≥ b, then gh (t) < gh (s0 ) ≤ gh (b). If s0 ∈ (t, b), then
gh (s0 ) ≥ gh (s) for all s ∈ [s0 , 1], contradicting s0 ∈ Eh . Hence gh (t) < gh (b) for every t ∈ (a, b),
and letting t ↓ a gives gh (a) ≤ gh (b). Note that necessarily a > b∗ (h): since b > b∗ (h), maximality
of b∗ (h) yields gh (b) < 0 = gh (b∗ (h)), contradicting gh (a) ≤ gh (b) if a = b∗ (h). If gh (a) < gh (b),
then a ∈ (b∗ (h), 1) would lie in Eh (witnessed by s = b > a), contradicting a ∈
/ Eh . Therefore
gh (a) R= gh (b), so ⟨φ⟩I = h. Summing over the at most countably many disjoint components of Eh
gives Eh φ = h|Eh |.
For (c), if t ∈ (0, 1) \ (Eh ∪ {b∗ (h)}) is a Lebesgue Rpoint of φ, then t > b∗ (h) and gh (s) ≤ gh (t)
s
for all s ∈ (t, 1]. Dividing by s − t > 0 gives (s − t)−1 t φ ≤ h, and letting s ↓ t yields φ(t) ≤ h.
For (d), if 0 < h1 < h2 , then gh2 (s) = F (s) − h2 s < F (s) − h1 s = gh1 (s) for all s > 0,
whence b∗ (h2 ) ≤ b∗ (h1 ). If t ∈ Eh2 and t < b∗ (h1 ), then t ∈ (0, b∗ (h1 )) ⊆ Eh1 . If t ∈ Eh2 and
t ≥ b∗ (h1 ) ≥ b∗ (h2 ), then there exists s ∈ (t, 1] with gh2 (s) > gh2 (t), and hence

gh1 (s) − gh1 (t) = gh2 (s) − gh2 (t) + (h2 − h1 )(s − t) > 0,
so t ∈ Eh1 .

□

We now pass from the two-sided spatial structure of φ on (0, 1) to a canonical one-variable
function ψ on (0, 1] via conditional expectation with respect to the sunrise height. This completely
avoids mesh refinement, Fatou limits, or ad hoc treatment of discontinuities and atoms.
Proposition 2.2 (Conditional-expectation reduction). Let p ≥ 1 and let φ ∈ BMOp ((0, 1)) satisfy
⟨φ⟩(0,1) = 0 and ∥φ∥BMOp ((0,1)) ≤ 1. Define the measurable sunrise height H : (0, 1) → [0, ∞) by
H(t) := sup{h > 0 : t ∈ Eh }
(with sup ∅ := 0), and for every a ≥ 0 set Ea+ := {t ∈ (0, 1) : H(t) > a} =
µ+ (a) := |Ea+ |. Define the non-increasing quantile function u : (0, 1] → [0, ∞) by
u(s) := inf{h ≥ 0 : µ+ (h) ≤ s}.

S

h>a Eh

and
(2.3)

Then there exists a Borel function ψ ∈ Lp ((0, 1)) such that:
(i) For every s ∈ (0, 1],
Z
1 s
ψ(τ ) dτ = u(s)
s 0

and

1
s

Z s

|ψ(τ ) − u(s)|p dτ ≤ 1.

(2.4)

0

(ii) u(1) = 0, u is continuous and non-increasing on (0, 1], and lims→0+ su(s) = 0.
(iii) For every λ > 0, |{t ∈ (0, 1) : φ(t) > λ}| ≤ µ+ (λ). Moreover, whenever µ+ (λ) > 0, one has
u(µ+ (λ)) = λ.
Proof. We first establish the properties of Ea+ and µ+ . By Lemma 2.1(d), for any a ≥ 0 and any
sequence hn ↓ a with hn > a, the open sets Ehn increase to Ea+ . Since φ ∈ L1 ((0, 1)), dominated
convergence and Lemma 2.1(b) yield
Z
Z
φ(t) dt = lim
φ(t) dt = lim hn |Ehn | = a µ+ (a)
∀ a ≥ 0.
(2.5)
Ea+

n→∞ E
hn

n→∞

R
p
Likewise, on every connected component I of Ehn we have
⟨φ⟩
=
h
,
and
therefore
n
I
I |φ − hn | ≤
R
p
|I| ∥φ∥BMOp ≤ |I|. Summing over all components gives Eh |φ − hn |p ≤ |Ehn |. Since φ ∈ Lp ((0, 1))
n
(as ∥φ∥BMOp ≤ 1 and ⟨φ⟩(0,1) = 0), dominated convergence as hn ↓ a yields
Z
|φ(t) − a|p dt ≤ µ+ (a)
∀ a ≥ 0.
(2.6)
Ea+

Next, µ+ is right-continuous and non-increasing on [0, ∞) with µ+ (0) ≤ 1, and µ+ is strictly
+
+
decreasing on {a ≥ 0 : µ+ (a) > 0}: indeed,
R if 0 ≤R a1 < a2 and µ (a1 ) = µ (a2 ) = s > 0,
+
+
then |Ea1 \ Ea2 | = 0, so (2.5) gives a1 s = Ea+ φ = Ea+ φ = a2 s, a contradiction. Similarly, for
1

2


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

7

T
−
−
−
+
every a > 0, setting
R Ea := {H−≥ a} = 0<h<a Eh and µ (a) := |E−a | =+limh↑a µ (h), dominated
convergence gives Ea− φ = a µ (a), so on any atom {H = a} = Ea \ Ea of positive measure we
have
Z

φ(t) dt = a µ− (a) − µ+ (a) = a |{H = a}|.
(2.7)
{H=a}
R
R
R
At a = 0, since (0,1) φ = 0 and E + φ = 0 by (2.5), we also have {H=0} φ = 0.
0
Now consider the conditional expectation φ̃ := E[φ | σ(H)] on ((0, 1), dt). By the Doob-Dynkin
lemma, there exists a Borel function η : [0, ∞) → R such that φ̃ = η(H) a.e. on (0, 1). By (2.7)
and the a = 0 identity, whenever |{H = a}| > 0 we necessarily have η(a) = a; modifying η on the
null set of a’s where |{H = a}| = 0 does not affect η(H), so we may set η(a) = a at every jump
point a > 0 where µ+ (a) < µ− (a) and η(0) = 0.
Define ψ(s) := η(u(s)) for s ∈ (0, 1]. By standard properties of quantile functions, if S is uniform
on (0, 1), then u(S) has the exact same distribution as H (since {s ∈ (0, 1) : u(s) > a} = (0, µ+ (a))
for every a ≥ 0). Therefore ψ ∈ Lp ((0, 1)) and for every a ≥ 0,
Z µ+ (a)
Z
Z
ψ(τ ) dτ =
η(H) dt =
φ dt = a µ+ (a).
{H>a}

0

Ea+

Furthermore, by Jensen’s inequality for conditional expectation and (2.6), since Ea+ ∈ σ(H),
Z µ+ (a)
Z
Z
p
p
|ψ(τ ) − a| dτ =
|φ̃(t) − a| dt ≤
|φ(t) − a|p dt ≤ µ+ (a).
(2.8)
Ea+

0

Ea+

Now let s ∈ (0, 1] be arbitrary, and put a := u(s) ≥ 0. By right-continuity and monotonicity of µ+ ,
we have µ+ (a) ≤ s ≤ µ− (a) (with µ− (0) := 1). On the open interval (µ+ (a), s) (if nonempty), we
have u(τ ) = a, so ψ(τ ) = η(a) = a. Hence
Z s
Z µ+ (a)
ψ(τ ) dτ =
ψ(τ ) dτ + (s − µ+ (a))a = a µ+ (a) + a(s − µ+ (a)) = sa = su(s),
0

0

and by (2.8),
Z s

p

Z µ+ (a)

|ψ(τ ) − u(s)| dτ =
0

|ψ(τ ) − a|p dτ ≤ µ+ (a) ≤ s,

0

proving (i).
For (ii), since µ+ (0) ≤ 1, we have u(1) = 0. Since µ+ is strictly decreasing on {a ≥ 0 : µ+ (a) > 0},
its generalized inverse u has
R s no jump discontinuities and is therefore continuous on (0, 1]. Moreover,
lims→0+ su(s) = lims→0+ 0 ψ(τ ) dτ = 0 because ψ ∈ L1 ((0, 1)).
For (iii), let t ∈ (0, 1) be any Lebesgue point of φ with φ(t) > λ, and choose two numbers h1 , h2
with λ < h1 < h2 < φ(t). By Lemma 2.1(c), t ∈ Eh2 ∪ {b∗ (h2 )}. If t ∈ Eh2 , then t ∈ Eλ+ . If
t = b∗ (h2 ), then gh1 (t) = F (t) − h1 t > F (t) − h2 t = 0 (since t > 0), so by continuity b∗ (h1 ) > t,
whence t ∈ (0, b∗ (h1 )) ⊆ Eh1 ⊆ Eλ+ . Thus every Lebesgue point with φ(t) > λ belongs to Eλ+ ,
proving |{t ∈ (0, 1) : φ(t) > λ}| ≤ |Eλ+ | = µ+ (λ). Finally, if µ+ (λ) > 0, then for every h ∈ [0, λ)
strict monotonicity of µ+ gives µ+ (h) > µ+ (λ), whereas at h = λ we have µ+ (λ) ≤ µ+ (λ), so
u(µ+ (λ)) = λ.
□
We next transfer (2.4) to the exponential half-line [0, ∞) via s = e−x and prove an elementary,
completely self-contained linear growth bound on U (x) = u(e−x ).
Lemma 2.3 (Exponential half-line formulation and linear growth bound). Under the hypotheses
of Proposition 2.2, define for x ≥ 0 and y ≥ 0,
U (x) := u(e−x ),
Then:

f (y) := ψ(e−y ).


8

LLUIS ERIKSSON

(a) U is continuous, non-decreasing, and locally absolutely continuous on [0, ∞) with U (0) = 0,
and satisfies
Z ∞

d −x
e−x U (x) =
f (y)e−y dy,
e U (x) = −e−x f (x) a.e. x ≥ 0.
(2.9)
dx
x
(b) For every x ≥ 0,
Z ∞
f (x + z)e−z dz = U (x)

Z ∞

p

f (x + z) − U (x) e−z dz ≤ 1.

and

(2.10)

0

0

(c) For every x ≥ 0, 0 ≤ U (x + 1) − U (x) ≤ e. In particular, 0 ≤ U (x) ≤ e(x + 1) for all x ≥ 0.
Proof. SubstitutingR τ = e−y (dτ = −e−y dy) in Proposition 2.2(i) at s = e−x gives immedi∞
ately e−x U (x) = x f (y)e−y dy and (2.10). Because y 7→ f (y)e−y belongs to L1 ([0, ∞)) (as
ψ ∈ L1 ((0, 1))), x 7→ e−x U (x) is absolutely continuous on [0, ∞) with derivative −e−x f (x) a.e., and
therefore U (x) = ex (e−x U (x)) is locally absolutely continuous on [0, ∞) with U ′ (x) = U (x) − f (x)
a.e., proving (a) and (b).
d
For (c), fix x ≥ 0. Integrating dz
(e−z U (x + z)) = −e−z f (x + z) over z ∈ [0, 1] gives
e

−1

Z 1
U (x + 1) − U (x) = −

f (x + z)e−z dz.

0

R1
Adding U (x) 0 e−z dz = U (x)(1 − e−1 ) to both sides yields
e

−1


U (x + 1) − U (x) =

Z 1


U (x) − f (x + z) e−z dz.

0

By Hölder’s inequality and (2.10),
e

−1


U (x + 1) − U (x) ≤

Z 1

p −z

f (x + z) − U (x) e

1/p Z 1
dz

e

−z

1−1/p
dz

≤ 1 · 1 = 1,

0

0

so 0 ≤ U (x + 1) − U (x) ≤ e. Since U (0) = 0 and U is non-decreasing, iterating gives U (x) ≤
U (⌊x⌋ + 1) ≤ e(⌊x⌋ + 1) ≤ e(x + 1).
□
3. Shift-Averaged Convexity, Sign Cancellation, and Proof of Theorem 1.1
The heart of our proof is an exact averaging identity over shifts x ∈ [0, X] applied to (2.10).
Lemma 3.1 (Exact shift-averaging identity). Let U and f be as in Lemma 2.3. For every X > 0,
define g0 (r) := f (r) and gX (r) := f (X + r) − U (X) for r ≥ 0, and put
Z z
Z z
∆0 (z) :=
g0 (r) dr,
∆X (z) :=
gX (r) dr
(z ≥ 0).
0

Then g0 and gX each satisfy
Z X

0

R∞
0

g(r)e−r dr = 0 and ∥g∥Lp (R+ ,e−r dr) ≤ 1, and for every z ≥ 0,


f (x + z) − U (x) dx = (z − 1)U (X) + ∆X (z) − ∆0 (z).

(3.1)

0

Proof. The mean-zero and Lp properties of g0 and gX are immediate from (2.10) at x = 0 and
x = X (since U (0) = 0). By Lemma 2.3(a), f (y) = U (y) − U ′ (y) for a.e. y ≥ 0. Integrating over


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

9

x ∈ [0, X] gives
Z X
Z X


f (x + z) − U (x) dx =
U (x + z) − U ′ (x + z) − U (x) dx
0

0

Z X+z
=


U (y) dy − U (X + z) − U (z) −

Z X
U (y) dy
0

z

Z z

Z X+z

U (y) dy − U (X + z) + U (z).

U (y) dy −

=

0

X

R X+z
Rz
Rewriting X U (y) dy = zU (X) + 0 (U (X + r) − U (X)) dr and U (X + z) = U (X) + (U (X +
z) − U (X)), we obtain
Z X

˜ X (z) − ∆
˜ 0 (z),
f (x + z) − U (x) dx = (z − 1)U (X) + ∆
0

Rz

Rz
˜ 0 (z) :=
˜
where ∆
U (X)).
0 U (r) dr − U (z) and ∆X (z) := 0 (U (X + r) − U (X)) dr −
R z(U (X + z)R−
z
Finally, integrating U ′ (r) = U (r)−f (r) on [0, z] with U (0) = 0 gives U (z) = 0 U (r) dr− 0 f (r) dr,
R
˜ 0 (z) = z f (r) dr = ∆0 (z). Applying the same calculation to Ũ (r) := U (X + r) − U (X) (which
so ∆
0
R
˜ X (z) = z gX (r) dr = ∆X (z).
□
satisfies Ũ (0) = 0 and Ũ ′ (r) = Ũ (r) − gX (r) a.e.) gives ∆
0
We now extract two complementary bounds from (3.1): a simple global linear bound via an
exponential Hardy inequality (giving the e2p prefactor across all p ≥ 1), and a sharper tangent-line
bound with exact sign cancellation (giving the asymptotic prefactor eBp and exact recovery of e at
p = 2).
Lemma 3.2 (Exponential Hardy inequality). For
R zevery p ≥ 1 and every measurable g : [0, ∞) → R
with ∥g∥Lp (R+ ,e−r dr) < ∞, the primitive h(z) := 0 |g(r)| dr satisfies
∥h∥Lp (R+ ,e−z dz) ≤ p ∥g∥Lp (R+ ,e−r dr) .
(3.2)
R min(z,R)
|g(r)| dr. Since |g| ∈ L1 ([0, R]), the function
Proof. Fix any cutoff R > 0 and set hR (z) := 0
hR is absolutely continuous and bounded on [0, ∞) by h(R) < ∞, so hR (z)p e−z → 0 as z → ∞,
hR (0) = 0, and hR ∈ Lp (R+ , e−z dz). Integrating by parts on [0, ∞) gives
Z R
Z R
Z ∞


p−1
−z
p −z
p −z ∞
hR (z)p−1 |g(z)|e−z dz.
hR (z) |g(z)|e dz = p
hR (z) e dz = −hR (z) e 0 + p
0

0

0

RR

When p = 1, this directly yields ∥hR ∥L1 (e−z ) = 0 |g(z)|e−z dz ≤ ∥g∥L1 (e−r ) . When p > 1, Hölder’s
inequality with exponents (p/(p − 1), p) yields
Z ∞
1−1/p Z R
1/p
Z ∞
p −z
p −z
p −z
hR (z) e dz ≤ p
hR (z) e dz
|g(z)| e dz
.
0

0

0

R∞

Since 0 hR (z)p e−z dz < ∞, dividing through (or observing the inequality is trivial when hR ≡ 0)
yields ∥hR ∥Lp (R+ ,e−z dz) ≤ p ∥g∥Lp (R+ ,e−r dr) . Letting R → ∞ via monotone convergence completes
the proof.
□
Lemma 3.3 (Strict monotonicity of Φp and exact sign cancellation). Let p ≥ 1 and let Φp (r) be
defined by (1.6). Then:
(a) Φp is locally absolutely continuous and non-decreasing on [0, ∞). Specifically, for p = 1,
(
2er−1 − 1, 0 ≤ r < 1,
Φ1 (r) =
1,
r ≥ 1,


10

LLUIS ERIKSSON

while for every p > 1 and every r ≥ 0,
Z ∞
′
r
|z − 1|p−2 e−z dz > 0.
Φp (r) = (p − 1)e

(3.3)

r

Moreover, Φp (r) = Op (rp−1 + 1) as r → ∞, and Ap < ∞ in (1.7).
(b) With g0 , gX , ∆0 , ∆X as in Lemma 3.1, we have
Z ∞
Z ∞
p−2
−z
g0 (r)Φp (r)e−r dr ≤ Ap ,
|z − 1| (z − 1)∆0 (z)e dz =
and

(3.4)

0

0

Z ∞

p−2

|z − 1|

(z − 1)∆X (z)e

−z

Z ∞
dz =

gX (r)Φp (r)e−r dr ≥ 0.

(3.5)

0

0

R∞
Proof. For (a), the formula for Φ1 (r) follows by direct evaluation of er r sgn(z − 1)e−z dz, giving
Φ′1 (r) = 2er−1 1[0,1) (r) ≥ 0 and A1 = inf c ∥Φ1 − c∥∞ = 1 − e−1 (attained at c = e−1 ). Now let
p > 1. Differentiating (1.6) directly yields
Φ′p (r) = Φp (r) − |r − 1|p−2 (r − 1).
For r ≥ 1, integrating

R∞

(z − 1)p−1 e−z dz by parts once gives
Z ∞
p−1
r
(z − 1)p−2 e−z dz,
Φp (r) = (r − 1)
+ (p − 1)e
r

r

R∞ R1 R∞
which immediately yields (3.3) for r ≥ 1. For 0 ≤ r < 1, split r = r + 1 and integrate each
piece by parts:
Z 1
Z 1
p−1 −z
p−1 −r
(1 − z)p−2 e−z dz,
(1 − z) e dz = −(1 − r) e + (p − 1)
−
r
Z r∞
Z ∞
p−1 −z
p−2 −z
(z − 1) e dz = (p − 1)
(z − 1) e dz.
1
1
R∞
Adding these two identities and multiplying by er yields Φp (r) = −(1 − r)p−1 + (p − 1)er r |z −
1|p−2 e−z dz, which again yields (3.3) since |r − 1|p−2 (r − 1) = −(1 − r)p−1 for r < 1. For the growth
bound at r ≥ 1, the substitution z = r + s gives
Z ∞

0 ≤ Φp (r) =
(r − 1 + s)p−1 e−s ds ≤ 2p−1 rp−1 + Γ(p) ,
0
′

so for p > 1 (with p′ = p/(p − 1)) we have |Φp (r)|p e−r ≤ Cp (rp + 1)e−r ∈ L1 ([0, ∞)), proving
Ap ≤ ∥Φp ∥Lp′ (R+ ,e−r dr) < ∞.
Rz
For (b), let g denote either g0 or gX , and ∆(z) = 0 g(r) dr. To justify Fubini’s theorem, observe
R∞
′
that Ψp (r) := er r |z − 1|p−1 e−z dz satisfies Ψp ∈ Lp (R+ , e−r dr) by the exact same growth
estimate Ψp (r) = Op (rp−1 + 1) (and Ψ1 ≡ 1 ∈ L∞ ). By Tonelli’s theorem and Hölder’s inequality,
Z z

Z ∞
Z ∞
p−1 −z
|z − 1| e
|g(r)| dr dz =
|g(r)|Ψp (r)e−r dr
0

0

0

≤ ∥g∥Lp (R+ ,e−r dr) ∥Ψp ∥Lp′ (R+ ,e−r dr) < ∞.
Fubini’s theorem applies and gives the equality in both (3.4) and (3.5). For g = g0 , since
RHence
∞
−r dr = 0, Hölder’s inequality gives for every c ∈ R
g
(r)e
0
0
Z ∞
Z ∞

−r
g0 (r)Φp (r)e dr =
g0 (r) Φp (r) − c e−r dr
0

0

≤ ∥g0 ∥Lp (R+ ,e−r dr) ∥Φp − c∥Lp′ (R+ ,e−r dr) ≤ ∥Φp − c∥Lp′ (R+ ,e−r dr) .
Taking the infimum over c ∈ R yields (3.4).


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

11

d
Finally, for g = gX , recall Ũ (r) = U (X + r) − U (X) ≥ 0, which satisfies Ũ (0) = 0, dr
(e−r Ũ (r)) =
−e−r gX (r) a.e. (by Lemma 2.3(a)), and 0 ≤ Ũ (r) ≤ e(r + 1) (by Lemma 2.3(c)). Integrating by
parts on [0, R] for any R > 0 gives
Z R
Z R
Z R
′
e−r Ũ (r) Φp (r) dr = −e−R Ũ (R)Φp (R) +
e−r Ũ (r)Φ′p (r) dr.
gX (r)Φp (r)e−r dr = −
0

0

0

Since 0 ≤ e−R Ũ (R)|Φp (R)| = Op ((R + 1)(Rp−1 + 1)e−R ) → 0 as R → ∞, while e−r Ũ (r)Φ′p (r) ≥ 0
a.e. by part (a), letting R → ∞ yields
Z ∞
Z ∞
gX (r)Φp (r)e−r dr =
e−r Ũ (r)Φ′p (r) dr ≥ 0,
0

0

which proves (3.5).

□

We also record the elementary algebraic root lemma linking Y p − pBY p−1 ≤ X p to Y ≤ X + pB
and the asymptotic prefactor eB .
Lemma 3.4 (Algebraic root bound). Let p ≥ 1, B ≥ 0, and X, Y ≥ 0 satisfy Y p − pBY p−1 ≤ X p .
Then:
1/p
(a) X ≥ (Y p − pBY p−1 )+ and Y ≤ X + pB.
(b) For every Y > pB,
 B2 
Y − (Y p − pBY p−1 )1/p = B + Op
as Y → ∞,
(3.6)
Y
1/p 
so in particular limY →∞ Y − (Y p − pBY p−1 )+ = B.
Proof. The first inequality in (a) is immediate since X ≥ 0. For Y ≤ X + pB, suppose for
contradiction that Y > X + pB. Then Y > X ≥ 0 and Y − pB > X ≥ 0, so Y p−1 (Y − pB) >
X p−1 · X = X p , contradicting Y p − pBY p−1 ≤ X p . Part (b) follows directly from the Taylor
expansion (1 − u)1/p = 1 − u/p + Op (u2 ) applied to u = pB/Y → 0.
□
Proof of Theorem 1.1. By affine rescaling of J to (0, 1) and replacing φ by (φ − ⟨φ⟩J )/∥φ∥BMOp (Q) ,
we may assume without loss of generality that Q = J = (0, 1), ⟨φ⟩(0,1) = 0, and ∥φ∥BMOp ((0,1)) ≤ 1,
so that Y = ε0 (p)λ. Let U, f be given by Proposition 2.2 and Lemma 2.3.
Fix any X > 0. Averaging the Lp oscillation bound (2.10) over x ∈ [0, X] and applying Tonelli’s
theorem gives


Z ∞ Z X
Z Z ∞
1
1 X
p −z
p
f (x + z) − U (x) e dz dx =
f (x + z) − U (x) dx e−z dz.
1≥
X 0
X
0
0
0
Applying Jensen’s inequality to the inner x-average for each fixed z ≥ 0 and substituting the exact
shift-averaging identity (3.1) yields
Z ∞
U (X) ∆X (z) − ∆0 (z) p −z
1≥
(z − 1)
+
e dz.
(3.7)
X
X
0
From (3.7), we deduce both upper bounds in (1.8):
Step 1 (Global exponential Hardy bound). Taking the p-th root of (3.7) and applying the reverse
triangle inequality in Lp (R+ , e−z dz) together with ∥z − 1∥Lp (R+ ,e−z dz) = ε0 (p) and Lemma 3.2
(applied to gX and g0 , each of norm at most 1) yields
1≥

ε0 (p)U (X) ∥∆X ∥Lp (e−z ) + ∥∆0 ∥Lp (e−z )
ε0 (p)U (X) 2p
−
≥
− ,
X
X
X
X

and therefore
ε0 (p)U (X) ≤ X + 2p

∀ X > 0.

(3.8)


12

LLUIS ERIKSSON

Step 2 (Tangent-line bound with exact sign cancellation). For every p ≥ 1 and all a, b ∈ R, convexity
of t 7→ |t|p gives the supporting-line inequality |a + b|p ≥ |a|p + p|a|p−2 ab (with |a|−1 a = sgn(a) at
p = 1). Applying this to (3.7) with a = (z − 1)v̄, v̄ := U (X)/X ≥ 0, and b = (∆X (z) − ∆0 (z))/X,
and invoking (3.4) and (3.5) from Lemma 3.3(b), we obtain
Z

pv̄ p−1 ∞
p p
|z − 1|p−2 (z − 1) ∆X (z) − ∆0 (z) e−z dz
1 ≥ ε0 (p) v̄ +
X
0
p−1
pv̄
Ap .
≥ ε0 (p)p v̄ p −
X
Multiplying through by X p and setting Ỹ := ε0 (p)U (X) ≥ 0 (so Ap U (X)p−1 = Bp Ỹ p−1 ) gives
Ỹ p − pBp Ỹ p−1 ≤ X p

∀ X > 0.

(3.9)

1/p
By Lemma 3.4(a), (3.9) implies both X ≥ (Ỹ p − pBp Ỹ p−1 )+ and Ỹ ≤ X + pBp .

Step 3 (Passing from U (X) to the distribution function). Fix λ > 0. If µ+ (λ) = 0, then Proposition 2.2(iii) gives |{φ > λ}| = 0, so the strict-inequality counterpart of (1.8) holds trivially. If
µ+ (λ) > 0, put X := log(1/µ+ (λ)) ≥ 0. By Proposition 2.2(iii), U (X) = u(µ+ (λ)) = λ, so
Ỹ = ε0 (p)λ = Y . If X = 0, then µ+ (λ) = 1 and U (0) = 0, contradicting λ > 0; thus X > 0, so
both (3.8) and (3.9) apply. Hence
n
1/p o
X ≥ max 0, Y − 2p, Y p − pBp Y p−1 + ,
and exponentiating −X yields
o
n
1/p 
.
{t ∈ (0, 1) : φ(t) > λ} ≤ µ+ (λ) = e−X ≤ min 1, e2p e−Y , exp −(Y p − pBp Y p−1 )+
For any λ > 0 and η ∈ (0, λ), we have |{φ ≥ λ}| ≤ |{φ > λ − η}|; letting η ↓ 0 and using
continuity of the right-hand side establishes (1.8) for all λ > 0. At λ = 0, one has Y = 0 and
min{1, e2p , 1} = 1, so (1.8) holds trivially.
1/p
Estimate (1.9) follows immediately from (1.8) and Lemma 3.4(a), since (Y p − pBp Y p−1 )+ ≥
Y − pBp whenever Y ≥ pBp and 1 ≤ epBp e−Y whenever 0 ≤ Y ≤ pBp . Applying (1.9) to both φ
and −φ yields (1.10). Finally, (1.11) follows directly from (1.8) and (3.6).
□
Proof of Corollary 1.3 and Remark 1.2. Fix p ≥ 1 and ε ∈ [0, ε0 (p)). The case ε = 0 is trivial with
C(0, p) = 1, so assume ε > 0. Let φ ∈ BMOp (Q) with ∥φ∥BMOp (Q) ≤ ε, and let J ⊆ Q. Put
Ra
ψ := φ − ⟨φ⟩J , so ∥ψ∥BMOp (Q) ≤ ε. Since ea ≤ 1 + 0 + eλ dλ for every a ∈ R (with equality for
a ≥ 0 and ea ≤ 1 for a < 0), Tonelli’s theorem gives
Z ∞
1
⟨eψ ⟩J ≤ 1 +
eλ
{t ∈ J : ψ(t) ≥ λ} dλ.
|J|
0
Substituting (1.9) with Y = ε0 (p)λ/∥ψ∥BMOp ≥ (ε0 (p)/ε)λ yields
Z ∞
min(e2p , epBp ) ε/ε0 (p)
ψ
2p pBp
⟨e ⟩J ≤ 1 + min(e , e )
e(1−ε0 (p)/ε)λ dλ = 1 +
,
1 − ε/ε0 (p)
0
which proves the upper bound in (1.13). For the lower bound in (1.13) and the lower residue bound
in (1.14), test φ(t) = (ε/ε0 (p)) log(1/t) on Q = (0, 1), which has ∥φ∥BMOp (Q) = ε, ⟨φ⟩Q = ε/ε0 (p),
−ε/ε (p)

0
e
and ⟨eφ ⟩Q e−⟨φ⟩Q = 1−ε/ε
. For the upper residue bound in (1.14), fix any η > 0; by (1.8) and
0 (p)

1/p

Lemma 3.4(b), there exists Y0 (η, p) > 0 such that for all Y ≥ Y0 (η, p), exp(−(Y p − pBp Y p−1 )+ ) ≤
(1 + η)eBp e−Y . Splitting the layer-cake integral at λ0 = εY0 (η, p)/ε0 (p), the part on [0, λ0 ] is
ε/ε0 (p)
bounded by eλ0 = Oη,p (1) as ε ↑ ε0 (p), while the tail on [λ0 , ∞) is bounded by (1 + η)eBp 1−ε/ε
.
0 (p)
Multiplying by 1 − ε/ε0 (p), taking lim supε↑ε0 (p) , and letting η ↓ 0 yields (1.14).


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

13

Finally, the Garnett-Jones distance bound (1.12) follows immediately from Corollary 1.3: for any
f ∈ L∞ (Q) and any α < ε0 (p)/∥φ − f ∥BMOp (Q) , Corollary 1.3 gives e±α(φ−f ) ∈ A∞ (Q), and since
e±αf is bounded above and below away from 0, e±αφ ∈ A∞ (Q) as well, whence min{εφ , ε−φ } ≥
ε0 (p)/∥φ − f ∥BMOp (Q) . Taking the infimum over f ∈ L∞ (Q) yields (1.12). On φ∗ (t) = log(1/t)
(where εφ∗ = 1, ε−φ∗ = ∞, and ∥φ∗ ∥BMOp (Q) = ε0 (p)), choosing f ≡ 0 gives inf f ∈L∞ (Q) ∥φ∗ −
f ∥BMOp (Q) ≤ ε0 (p), while (1.12) gives the matching lower bound ε0 (p), establishing sharpness. □
4. Exact Formulas and Large-p Asymptotics of ε0 (p) and Bp
R∞
p =
p −z dz =
Proof of Proposition 1.4. Part (i). For any integer p ≥ 1, split
ε
(p)
0
0 |z − 1| e
R ∞ p −u
−1
I− (p) + I+ (p) at z = 1. Substituting u = z − 1 gives I+ (p) = e
du = p!/e. Substituting
0 u e
R1 p u
−1
u = 1 − z gives I− (p) = e
0 u e du. Repeated integration by parts yields the exact elementary
antiderivative
 X

Z 1
p

(−1)j
up eu du = (−1)p p! e
− 1 = (−1)p e · (!p) − p! ,
j!
0
j=0

so I− (p) = (−1)p (!p − p!/e). Adding I+ (p) = p!/e gives I− (p) + I+ (p) =!p when p is even (the p!/e
terms cancel identically) and 2p!/e−!p when p is odd. Evaluating !1 = 0, !2 = 1, !3 = 2, !4 = 9,
!5 = 44, !6 = 265 gives the listed values.
Part (ii). For p = 1, Lemma 3.3(a) gives Φ1 (r) = 2er−1 − 1 ∈ [2e−1 − 1, 1] on [0, 1] and Φ1 (r) = 1
on [1, ∞). The minimal L∞ distance to constants is half the oscillation, A1 = 21 (1 − (2e−1 − 1)) =
1 − e−1 , attainedR at c = e−1 , and B1 = A1 /ε0 (1)0 = 1 − e−1 . For p = R2, direct integration
∞
∞
−r dr = 1 and
gives
= er r (z − 1)e−z dz = er [−ze−z ]∞
r = r for all r ≥ 0. Since 0 re
R ∞ Φ2 (r)2 −r
dr = 1, we have A2 = 1, ε0 (2) = 1, and B2 = 1.
0 (r − 1) e
Part (iii). Let p > 2 and put q := p/(p − 1), so q − 1 = 1/(p − 1) and 1/q = 1 − 1/p. First, by (1.5),
Γ(p + 1)
+ O(1)
(p → ∞),
e
and by Stirling’s formula Γ(p + 1)1/p = (p/e)(1 + o(1)), so
ε0 (p)p =

ε0 (p)p−1 =


Γ(p + 1)/e
ε0 (p)p
=
= Γ(p) 1 + o(1) .
ε0 (p)
(p/e)(1 + o(1))

(4.1)

R∞
Next, split Jp := 0 |Φp (r)|q e−r dr = Jp,1 + Jp,2 + Jp,3 over [0, 1], [1, 1 + p], and [1 + p, ∞).
R1
R1
On [0, 1], since 0 up−1 eu du < 0 ueu du = 1 < Γ(p) for all p > 2, we have Φp (0) = e−1 (Γ(p) −
R 1 p−1 u
e du) > 0, and because Φp is increasing, 0 ≤ Φp (r) ≤ Φp (1) = Γ(p) on [0, 1], giving
0 u
0 ≤ Jp,1 ≤ Γ(p)q = o(pΓ(p)q ).
On [1, 1 + p], substitute r = 1 + αp with α ∈ [0, 1]. For r ≥ 1, Φp (r) = er−1 Γ(p, r − 1) =
αp
e Γ(p) Pp (α), where Pp (α) := Γ(p, αp)/Γ(p) = P(Gp ≥ αp) for Gp ∼ Gamma(p, 1). Thus
Z 1
p
α
−1
q
Jp,2 = pe Γ(p)
e p−1 Pp (α)q dα.
0
q
For every fixed α ∈ [0, 1), 0 ≤ Pp (α) ≤ 1 and Pp (α) → 1 as p → ∞ by the weak law of large

numbers (as E[Gp ] = p and Var(Gp ) = p). By the dominated convergence theorem,
Z 1
Jp,2
lim
=
eα dα = e − 1.
p→∞ pe−1 Γ(p)q
0

(4.2)

On [1 + p, ∞), substitute r = 1 + αp with α ≥ 1. For any α ≥ 1, changing variables z = 1 + αp + s
gives
Z
∞

Φp (1 + αp) =
0

(αp + s)p−1 e−s ds.


14

LLUIS ERIKSSON

We split [1, ∞) at α0 = 1 + p−1/4 . On [1, α0 ], since Pp (α) ≤ 1,
Z α0
p
p
α
α
e p−1 Pp (α)q dα ≤ p−1/4 e p−1 0 = o(1).
1

On [α0 , ∞), since (αp + s)p−1 = (αp)p−1 (1 + s/(αp))p−1 ≤ (αp)p−1 es/α and 1 − 1/α ≥ 1 − 1/α0 ≥
1 −1/4
for large p,
2p
Z ∞
(αp)p−1
e−(1−1/α)s ds =
Φp (1 + αp) ≤ (αp)p−1
.
1 − 1/α
0
Raising to the power q = p/(p − 1) and multiplying by e−1−αp gives
Φp (1 + αp)q e−1−αp ≤ e−1
2

Using αe−α ≤ e−1 exp − (α−1)
2α
2


pp
−α p
αe
.
(1 − 1/α)q
2

for all α ≥ 1 (since h(α) := log α − α2α−1 satisfies h(1) = 0 and

h′ (α) = − (α−1)
≤ 0), together with Robbins’ explicit Stirling lower bound Γ(p) = Γ((p − 1) + 1) ≥
2α2
p
p−1
2π(p − 1) (p − 1)/e
which upon raising to q = p/(p − 1) yields (for all p ≥ 3, using p − 1 ≥ 23 p
and (1 − 1/p)p ≥ (2/3)3 )
1/2  p − 1 p √  2 7/2 1/2  p p
Γ(p)q ≥ 2π(p − 1)
≥ 2π
p
,
e
3
e
and observing that q ≤ 3/2 and (1 − 1/α)−q ≤ (2p1/4 )3/2 = 23/2 p3/8 on [α0 , ∞), we obtain


Z ∞
Z ∞
23/2
p
(α − 1)2
q −1−αp
−1/8
Φp (1 + αp) e
dα ≤ √
dα = o(1),
exp −p
p
pe−1 Γ(p)q α0
2α
2π(2/3)7/2
α0
because on [α0 , 2] the integrand is at most exp(−p1/2 /4) and on [2, ∞) it is at most exp(−pα/8).
Combining Jp,1 , Jp,2 , Jp,3 yields

Jp = pe−1 (e − 1)Γ(p)q 1 + o(1) .
Taking the 1/q = (p − 1)/p power gives
∥Φp ∥Lq (R+ ,e−r dr) = p(1 − e−1 )

1−1/p


Γ(p) 1 + o(1) = (1 − e−1 ) p Γ(p) 1 + o(1) .

Dividing by p ε0 (p)p−1 = p Γ(p)(1 + o(1)) from (4.1) establishes limp→∞ Bp (0)/p = 1 − e−1 .
Finally, to prove the same limit for Bp ≤ Bp (0), for each p > 2 choose cp ∈ R such that
∥Φp − cp ∥Lq (e−r dr) ≤ Ap + Γ(p) ≤ ∥Φp ∥Lq (e−r dr) + Γ(p). By the reverse triangle inequality, |cp | ≤
∥Φp − cp ∥Lq (e−r dr) + ∥Φp ∥Lq (e−r dr) ≤ 2∥Φp ∥Lq (e−r dr) + Γ(p) = O(p Γ(p)). Hence for every fixed
α ∈ (0, 1), we have |cp |/(eαp Γ(p)) = O(pe−αp ) → 0 as p → ∞, while Pp (α) → 1. Restricting the
integral to [1, 1 + p] and applying Fatou’s lemma yields
Z 1

∥Φp − cp ∥qLq (e−r dr) Z 1
p
|cp | q
α
p−1
lim inf
≥
lim inf e
Pp (α) − αp
dα =
eα dα = e − 1.
p→∞
pe−1 Γ(p)q
e Γ(p) +
0 p→∞
0
Taking the 1/q power and dividing by p ε0 (p)p−1 gives lim inf p→∞ Bp /p ≥ 1 − e−1 , completing the
proof of (1.15).
□
5. Exact Structural Obstruction to A∞ Bellman Duality for p > 2
In this section we prove Theorem 1.5. We first recall the exact four-regime Bellman representation
proved by Slavin and Vasyunin [10, Section 2 and Theorem 3.1]. For fixed p > 2 and every
C > C0 (p) (equivalently ξ = ξ + (C) > ξ0 (p)), the exact lower Bellman function bp,C (x) = bp,C (x)
p−1
on ΩC is determined by a unique pair (v, w) with w ∈ (0, p−2
3p ) and v ∈ (−w, − p w) solving


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

15

1
δ
two coupled equations. Setting w := w > 0, u := −v ∈ ( p−1
p w, w), and S := ξ − 1 = ξ (where
δ = 1 − ξ ↓ 0), these equations are [10, (2.6) and (2.11)]:


F (−u, w) := (ew − e−u ) wp − up − pwp−1 − pup−1 + p(w + u) wp−1 e−u + up−1 ew = 0, (5.1)

and the trolleybus matching equation

w
wp−1 + up−1
S p(p − 1)ewS ξ p−1 Γ p − 1,
= D(w) := p
,
ξ
ew − e−u

(5.2)

R∞
where we used w sp−2 e−s/ξ ds = ξ p−1 Γ(p − 1, w/ξ). Moreover, in [10, Section 2], the point x =
(0, C) lies in the tangentially foliated region R3 = {x ∈ ΩC : x1 ≤ v + ξ, x2 ≥ k(v)(x1 − v) + ev }
(since u = −v < w < ξ gives v+ξ > 0, and (0, C) lies on the upper boundary ΓC above every tangent
to Γ1 ) with tangent contact point u(0, C) = −ξ, and bp,C (x) = m3 (u(x))(x1 − u(x)) + (−u(x))p on
R3 , where [10, (2.14), (2.15), and (2.16)] give
Z
 w
p w/ξ ∞ p−1 −s/ξ
s e
ds = pξ p−1 ew/ξ Γ p,
m1 (w) = e
,
ξ
ξ
w
Z


p −u
(−s)p−1 e−s/ξ ds + e−1+u/ξ e−u−w m1 (w) − pwp−1 − pup−1 .
m3 (−ξ) = −
ξe −ξ
Substituting t = −s in the integral, using u/ξ −u−w +w/ξ = (w +u)S, and evaluating bp,C (0, C) =
ξ p + ξm3 (−ξ) yields directly
Z
 w
i
1h
p ξ p−1 t/ξ
p
t e dt + e(w+u)S pξ p Γ p,
− pξ eu/ξ−u−w wp−1 + eu/ξ up−1 . (5.3)
bp,C (0, C) = ξ −
e u
e
ξ
Lemma 5.1 (Exact cancellation identity for the Bellman defect). For every p > 2 and every
C > C0 (p), with w = w, u = −v, ξ = ξ + (C), and S = 1/ξ − 1,
p 

e
euS − e−wS
bp,C (0, C) − ε0 (p)ξ
= D(w)
− p wp−1 e−w/ξ + up−1 eu/ξ
ξ
S

Z u
Z w
p−1 s(1+S)
p−1 −s(1+S)
s e
ds −
s e
ds .
(5.4)
+ p(1 + S)
0

0

Proof. Using (1.5), write


Z 1
pξ p
Γ(p) −
tp−1 et dt .
e
0
R1
Rξ
Subtracting this from (5.3), changing variables t = ξτ in u tp−1 et/ξ dt = ξ p ( 0 τ p−1 eτ dτ −
R u/ξ p−1 τ
R w/ξ
τ
e dτ ), and splitting Γ(p) = Γ(p, w/ξ) + 0 τ p−1 e−τ dτ , we obtain
0

p 
  w

e bp,C (0, C) − ε0 (p)ξ
= pξ p e(w+u)S − 1 Γ p,
− pξ eu/ξ−u−w wp−1 + eu/ξ up−1
ξ

Z u/ξ
Z w/ξ
p
p−1 τ
p−1 −τ
+ pξ
τ
e dτ −
τ
e dτ .
ε0 (p)ξ

p

= ξp +

0

0

Now insert the incomplete gamma identity Γ(p, w/ξ) = (p − 1)Γ(p − 1, w/ξ) + (w/ξ)p−1 e−w/ξ into
the first term and use (5.2) to replace p(p − 1)ξ p Γ(p − 1, w/ξ) by (ξ/S)e−wS D(w):
  w

euS − e−wS
pξ p e(w+u)S − 1 Γ p,
= ξD(w)
+ pξwp−1 e−w/ξ e(w+u)S − 1 .
ξ
S
Since −w/ξ + (w + u)(1/ξ − 1) = u/ξ − u − w, the term +pξwp−1 eu/ξ−u−w cancels identically with
−pξeu/ξ−u−w wp−1 . Finally, dividing by ξ and substituting s = ξτ (so ξ p−1 τ p−1 dτ = (1/ξ)sp−1 ds =
(1 + S)sp−1 ds) yields (5.4).
□


16

LLUIS ERIKSSON

Lemma 5.2 (Small-w asymptotic expansion of the cup boundary). Fix p > 2. As w ↓ 0, the
unique solution u = u(w) ∈ ( p−1
p w, w) of (5.1) satisfies u = w(1 − η) with
η = a1 w + a2 w2 + Op (w3 ),

a1 =

2
,
3(p − 2)

a2 = −

4
,
9(p − 2)2

and the function D(w) in (5.2) satisfies


1
p
p−2
2
3
1− w−
D(w) = pw
w + Op (w ) .
3
18(p − 2)

(5.5)

(5.6)

Proof. Write u = w(1 − η) and divide (5.1) by wp−1 to define the smooth function G(η, w) :=
A(η, w)B(η, w) + pw(2 − η)D0 (η, w), where
A(η, w) := ew − e−w(1−η) ,


B(η, w) := w 1 − (1 − η)p − p 1 + (1 − η)p−1 ,
D0 (η, w) := e−w(1−η) + (1 − η)p−1 ew .
Setting η = αw and expanding each factor in powers of w around w = 0 gives

1  3 α(α + 1) 4
w −
w + Op (w5 ),
A(αw, w) = 2w − αw2 + α +
3
2

(p − 1)(p − 2) 2  2
B(αw, w) = −2p + p(p − 1)αw + p α −
α w
2
 (p − 1)(p − 2)(p − 3)
p − 1 2 3
+p
α3 −
α w + Op (w4 ),
6
2

(p − 1)(p − 2) 2  2
D0 (αw, w) = 2 − (p − 1)αw + 1 − (p − 2)α +
α w
2
 p+1
(p − 1)(p − 2) 2 (p − 1)(p − 2)(p − 3) 3  3
+ −
α+
α −
α w + Op (w4 ).
2
2
6
Multiplying out AB + pw(2 − αw)D0 , the w1 and w2 coefficients vanish identically, the α3 w4 terms
cancel identically between 2w · B and 2pw · D0 , and collecting the remaining w3 and w4 coefficients
gives


2p
p
G(αw, w) = −
3(p − 2)α − 2 w3 + 3p(p − 2)α2 − 2(p + 2)α w4 + Op (w5 ).
3
3
More precisely, define G̃(α, w) := w−3 G(αw, w) for w > 0, extending smoothly to w = 0 with
G̃(α, 0) = − 2p
3 (3(p − 2)α − 2). At (α, w) = (a1 , 0) with a1 = 2/(3(p − 2)), we have G̃(a1 , 0) = 0
and ∂α G̃(a1 , 0) = −2p(p − 2) ̸= 0. By the implicit function theorem, there is a unique smooth
branch α(w) = a1 + a2 w + Op (w2 ) solving G̃(α(w), w) = 0 for small w > 0; since u(w) is unique in
( p−1
p w, w) by [10, Lemma 2.2] and 0 < a1 w < w/p for small w, this branch coincides with η(w)/w.
Computing the w4 coefficient of G(a1 w + a2 w2 , w) = 0 gives
3(p − 2)a21 p − 2(p + 2)a1 − 6(p − 2)a2 = 0,
and substituting a1 = 2/(3(p − 2)) yields
a2 =

pa21 (p + 2)a1
2p
2(p + 2)
4
−
=
−
=−
.
2
2
2
3(p − 2)
9(p − 2)
9(p − 2)
9(p − 2)2

Substituting (5.5) into D(w)/(pwp−2 ) = w(1 + (1 − η)p−1 )/(ew − e−w(1−η) ) gives
 (p − 1)(p − 2)

a21 − (p − 1)a2 w2 + Op (w3 ),
1 + (1 − η)p−1 = 2 − (p − 1)a1 w +
2


w
−w(1−η)
e −e
1
= 2 − a1 w +
+ a1 − a2 w2 + Op (w3 ).
w
3


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

17

Taking the quotient and substituting a1 = 2/(3(p − 2)) and a2 = −4/(9(p − 2)2 ) yields
 1 (p − 2)2
D(w)
(p − 2)a1
p−2
a1  2
2
=
1
−
w
+
−
+
a
−
a
−
w + Op (w3 )
2
1
pwp−2
2
6
4
2
2
p
1
w2 + Op (w3 ),
=1− w−
3
18(p − 2)
establishing (5.6).

□

Proof of Theorem 1.5. Let Enorm (w, S) denote the right-hand side of (5.4), and split Enorm (w, S) =
E0 (w) + R(w, S), where
Z u

Z w

p−1 −w
p−1 u
p−1 s
p−1 −s
E0 (w) := D(w)(w + u) − p w e + u e + p
s e ds −
s e ds
0

0

is the S = 0 evaluation and R(w, S) := Enorm (w, S) − E0 (w).
Step 1 (Expansion of E0 (w)). Writing u = w(1−η) with η = a1 w +a2 w2 +Op (w3 ) from Lemma 5.2,
we expand E0 (w)/wp−1 through O(w2 ):


1
p
D(w)(w + u)
2
=
p
1
−
w
−
w
2 − a1 w − a2 w2 + Op (w3 )
p−1
w
3
18(p − 2)


a
 
2
p
1
+ a1 w +
− a2 −
w2 + Op (w3 ),
=p 2−
3
3
9(p − 2)

− p e−w + (1 − η)p−1 ew(1−η)

 

(p − 1)(p − 2) 2
a1 − (p − 1)a2 w2 + Op (w3 ),
= −p 2 − (p − 1)a1 w + 1 − pa1 +
2
Z u

Z w
p
p−1 s
p−1 −s
s e ds −
s e ds
wp−1 0
0


(1 − η)p+1 + 1 2
2  2
(1 − η)p − 1
w+
w + Op (w3 ) = p −a1 +
w + Op (w3 ).
=p
p
p+1
p+1
Summing the three expansions:
• The w0 coefficient is 2p − 2p = 0.


• The w1 coefficient is p −2/3 − a1 + (p − 1)a1 = p (p − 2)a1 − 2/3 = 0 because (p − 2)a1 = 2/3.
• The w2 coefficient is


p
(p − 1)(p − 2) 2
2
a1
− a2 −
− 1 + pa1 −
a1 + (p − 1)a2 − a1 +
c2 (p) = p
3
9(p − 2)
2
p+1


(p − 1)(p − 2) 2
2
p
2
= p (p − 2)a2 −
a1 + p −
a1 −
−1+
.
2
3
9(p − 2)
p+1
Substituting a1 = 2/(3(p − 2)) and a2 = −4/(9(p − 2)2 ) gives
(p − 1)(p − 2) 2  2 
p
−4 − 2(p − 1) + 2(3p − 2) − p
3p − 6
1
(p−2)a2 −
a1 + p− a1 −
=
=
= ,
2
3
9(p − 2)
9(p − 2)
9(p − 2)
3
and therefore


1
2
c2 (p) = p
−1+
3
p+1


2
2
2p(p − 2)
=p − +
=−
.
3 p+1
3(p + 1)

Hence
E0 (w) = −

2p(p − 2) p+1
w
+ Op (wp+2 ).
3(p + 1)

(5.7)


18

LLUIS ERIKSSON

Step 2 (Uniform smallness of S-corrections for all p > 2). We show that R(w, S) = Op (wp+1 S)
as w, S ↓ 0 (which is o(wp+1 ) for every p > 2, even when 2 < p ≤ 3 where S ≫ w). Write
R(w, S) = R1 + R2 + R3 corresponding to the three terms of (5.4):
(1) For the first term,

euS − e−wS
u2 − w2
− (w + u) =
S + O (w3 + u3 )S 2 .
S
2
Since u2 − w2 = (u − w)(u + w) = Op (w3 ) and D(w) = Op (wp−2 ), we get R1 = Op (wp+1 S).
(2) For the second term,


R2 = −p wp−1 e−w (e−wS − 1) + up−1 eu (euS − 1) = pS wp e−w − up eu + Op (wp+1 S 2 ).
Since wp e−w − up eu = wp (1 − w) − wp (1 − pη)(1 + w) + Op (wp+2 ) = Op (wp+1 ), we get
R2 = Op (wp+1 S).
(3) For the third term, writing es(1+S) = es + sSes + O(s2 S 2 ) and e−s(1+S) = e−s − sSe−s +
O(s2 S 2 ), we have
Z u

Z u

Z w
Z w
p−1 s
p−1 −s
p s
p −s
R3 = pS
s e ds −
s e ds + p(1 + S)S
s e ds +
s e ds + Op (wp+2 S 2 ).
0

0

The first difference is
R3 = Op (wp+1 S).

0
up −wp
p

0

+ Op (wp+1 ) = Op (wp+1 ), and the second sum is Op (wp+1 ), so

Thus R(w, S) = Op (wp+1 S) uniformly for all p > 2.
Step 3 (Relating w to δ = 1 − ξ). First observe that w → 0 as δ ↓ 0: since u ∈ ( p−1
p w, w) and
p −w p−2
w
−u
w
−(w+u)
w
on
e −e
= e (1 − e
) < 2we , we have the uniform lower bound D(w) > 2 e w
p−2
p−2
wS
(0, 3p ), while the left-hand side of (5.2) is at most S pΓ(p)e
→ 0 uniformly on (0, 3p ) (see
1/(p−2)
also [10, Lemma 2.4], which bounds w < c2 = ξ[2eδΓ(p)]
). Consequently, as δ ↓ 0 we
have S = δ/(1 − δ) = δ(1 + O(δ)), ξ p−1 = 1 + Op (δ), ewS = 1 + O(wδ), and Γ(p − 1, w/ξ) =
Γ(p − 1) − Op (wp−1 ). Combined with (5.6), (5.2) becomes


δ Γ(p) 1 + Op (δ + wp−1 ) = wp−2 1 + Op (w) ,

 1
so w = Γ(p)δ p−2 1 + Op (w + δ) . Substituting this into (5.4) and (5.7) (recalling ξ = 1 − δ) yields
bp,C (0, C) − ε0 (p)ξ

p

=

p+1
p+1
p+2
p+1

ξ
2p(p − 2)
+1 
E0 (w) + Op (wp+1 δ) = −
Γ(p) p−2 δ p−2 + Op δ p−2 + δ p−2
,
e
3e(p + 1)

proving (1.17) and (1.18).
p
Part (i) is immediate since κp > 0. For part (ii), set γ := p+1
p−2 > 1 and cp := κp /(p ε0 (p) ) > 0.
For C > C1 (p), parametrize C by δ = 1 − ξ + (C) ∈ (0, δ1 ), where δ1 := 1 − ξ + (C1 (p)) > 0, and
denote the objective inside (1.19) multiplied by eε0 (p)λ by


−
bp,C (0, C)1/p 
ξe−ξ /ξ
Fλ (δ) :=
exp ε0 (p) −
λ .
ξ − ξ−
ξ
By (1.17), as δ ↓ 0 we have
ε0 (p) −


1
bp,C (0, C)1/p
= ε0 (p)cp δ γ 1 + Op (δ p−2 + δ) .
ξ
−

Furthermore, from (1 − ξ − )eξ = (1 − ξ)eξ = 1/C, as δ ↓ 0 one has C = (eδ)−1 (1 + O(δ)),
−
−
−
e−ξ = C(1 − ξ − ), and −ξ − = log(1/δ) + log log(1/δ) + O(1). Hence e−ξ /ξ = (e−ξ )1+δ/ξ =


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

19

C(1 − ξ − )(1 + O(δ log(1/δ))) and ξ/(ξ − ξ − ) = (1 − ξ − )−1 (1 + O(δ)), so
−

ξe−ξ /ξ
1 + O(δ log(1/δ))
=
.
ξ − ξ−
eδ
For any fixed η ∈ (0, 1), choose δ2 ∈ (0, δ1 ] small enough that for all δ ∈ (0, δ2 ),


1−η
1+η
exp (1 − η)ε0 (p)cp λδ γ ≤ Fλ (δ) ≤
exp (1 + η)ε0 (p)cp λδ γ .
eδ
eδ
On the compact interval [δ2 , δ1 ], since w(ξ) and u(ξ) depend continuously on ξ ∈ (ξ0 (p), 1) (by the
monotonicity and uniqueness of the solutions of (5.1) and (5.2) in [10, Lemmas 2.2, 2.3, and 2.4]),
δ 7→ bp,C (0, C) is continuous on [δ2 , δ1 ]. Part (i) therefore implies


bp,C (0, C)1/p
> 0,
ν := min ε0 (p) −
ξ
δ∈[δ2 ,δ1 ]
so inf δ∈[δ2 ,δ1 ] Fλ (δ) grows exponentially in λ (at least ceνλ for a constant c > 0). By contrast,
minimizing fA (δ) := (eδ)−1 exp(Aδ γ ) over δ > 0 gives the unique minimum at δ∗ = (Aγ)−1/γ with
value
p−2
1
1
−1
− 3
fA (δ∗ ) = (Aγ)1/γ e1/γ = e γ (Aγ)1/γ = e p+1 (Aγ) p+1 .
e
Since δ∗ = Op (λ−1/γ ) < δ2 for all sufficiently large λ (and also satisfies the threshold condition
bp,C (0, C)1/p λ ≥ −ξ − ≍ log λ of (1.16)), applying the above upper and lower envelopes with
A = (1 ± η)ε0 (p)cp λ and letting η ↓ 0 yields (1.20). This completes the proof of Theorem 1.5. □
6. Computational and Formal Verification
The continuous proofs of attainment, explicit integral bounds, and exact constants in Sections 2
through 4 are completely self-contained and human-checkable within this manuscript (while Section 5 builds directly on the four-regime Bellman representation of [10]). To additionally certify
the explicit numerical bounds in Table 1, the truncated series cancellations, the finite-C Bellman
obstructions, and the discrete algebraic pillars without floating-point artifacts, the accompanying open-source MIT repository (https://github.com/lluiseriksson/bmo-p-jn-attainment)
provides a companion verification suite:
(a) Zero-float exact rational interval certification (verify/verify zero float.py). An
automated AST check confirms (0, 0, 0): zero floating-point literals, zero float conversions, and zero floating-point library imports (only fractions.Fraction is used). Every
exponential evaluation exp(x) reduces x = 2k y with explicit precondition assert abs(y)
< 1 (in fact |y| < 1/2) and uses the exact geometric Taylor remainder bound |RN (y)| ≤
|y|N /(N !(1−|y|/(N
+1))) followed by k outward-rounded intervalP
squarings. Every integral
Ra
p+k /(k!(p + k)) ≤
Ip (a) = 0 up−1 eu du (0 ≤ a ≤ 1) uses the exact series tail 0 ≤ ∞
k=N a
ap+N /(N !(p + N )(1 − a/(N + 1))). For integer p ∈ {3, 4, 5, 6}, the certified upper bound on
Bp splits [0, ∞) into [0, 1], [1, R], and [R, ∞) using monotonicity Φ′p (r) > 0 on subintervals
Pp−1
and the exact polynomial majorant Φp (r) ≤ Mp rp−1 (Mp = (p − 1)! j=0
(j! Rp−1−j )−1 )
R ∞ p −r
P
p
−R
k
together with the closed-form tail integral R r e dr = e p! k=0 R /k!. The script
also verifies the exact truncated power-series cancellations of Lemma 5.2 and Theorem 1.5
over Q at 8 distinct rational values p ∈ {5/2, 3, 7/2, 4, 9/2, 5, 11/2, 6}, and certifies strictly
bp,C (0, C) < (ε0 (p)ξ)p at concrete finite C > C0 (p) for p ∈ {3, 4, 5, 6} via exact interval
bracketing of w∗ , w, and v.
(b) 65-digit precision cross-verification (verify/hp check.py). Using mpmath at 65 decimal digits of working precision, the script independently cross-checks ε0 (p) against direct
quadrature of (1.5) and Proposition 1.4(i) for p ∈ {1, 2, 3, 4, 5, 6, 8, 10}, verifies Φ′p (r) > 0
against central finite differences to 18+ digits across p ∈ {1.5, 2, 2.5, 3, 4, 6}, confirms


20

LLUIS ERIKSSON


the asymptotic ratio (ε0 (p)ξ)p − bp,C (0, C) / κp δ (p+1)/(p−2) → 1 of Theorem 1.5 across
p ∈ {2.5, 3, 3.5, 4, 5, 6}, and checks that every high-precision obstruction value lies strictly
inside its exact rational enclosure from layer (a).
(c) Adversarial test suite (tests/test verify.py). Runs under pytest -W error with 8
tests, including five adversarial negative controls: failure of (1.2) above ε0 (p) on φ∗ (t) =
log(1/t); failure of (3.5) when monotonicity of Ũ is violated; certified failure of bp,C (0, C) ≥
(ε0 (p)ξ)p for p ∈ {3, 4, 5, 6}; breakdown of the w3 cancellation in F (−u, w) when a1 is
perturbed away from 2/(3(p − 2)); and sharpness of the pB shift at X = 0 in Lemma 3.4.
(d) Constructive Init-only Lean 4.36.0 formalization of discrete and algebraic pillars (lean/BmoPAttainment.lean). Compiled with -DwarningAsError=true, zero sorry,
zero admit, zero native decide, and axioms audited by lean/AuditAxioms.lean strictly
within {propext, Quot.sound}. Rather than formalizing the continuous Lebesgue-measure
theory (which is proved self-containedly in Sections 2 and 3), this module machine-checks
12 discrete and algebraic pillars: the universal algebraic root bound (Lemma 3.4) for all
p ≥ 1 and its homogeneous rational scaling, the subfactorial recurrence and exact values
!2 = 1, !4 = 9, !6 = 265, !8 = 14833, the universal discrete shift-averaging telescoping
identity (discrete counterpart of Lemma 3.1), the universal discrete summation-by-parts
positivity identity (discrete counterpart of Lemma 3.3), and the polynomial cancellation
and prefactor positivity identities of Theorem 1.5.
Table 1 summarizes the exact values of ε0 (p)p , high-precision values of ε0 (p) and Bp , conservative
certified rational upper bounds on Bp (obtained via rigorous coarse-grid monotonicity enclosure in
verify/verify zero float.py), and certified finite-C Bellman defect upper bounds across representative exponents p.
Table 1. Exact values and certified bounds for ε0 (p), Bp , and the finite-C Bellman obstruction.
p ε0 (p)p (exact) ε0 (p) (approx.) Bp (HP) Cert. Bp ≤
1
2
3
4
5
6

2/e
1
12/e − 2
9
240/e − 44
265

0.735759
1.000000
1.341567
1.732051
2.134338
2.534395

0.632121
1.000000
1.727724
2.450633
3.114919
3.749823

0.6322
1.0000
1.8875
2.7380
3.5653
4.3849

Cert. obstruction (δ)
N/A (p ≤ 2)
0 (p = 2, exact)
−4.68 × 10−11 (δ = 1/500)
−1.96 × 10−8 (δ = 1/5000)
−3.53 × 10−8 (δ = 1/105 )
−1.16 × 10−7 (δ = 1/106 )

References
[1] J. B. Garnett and P. W. Jones, The distance in BMO to L∞ , Ann. of Math. (2) 108 (1978), no. 2, 373-393.
[2] P. Ivanishvili, N. N. Osipov, D. M. Stolyarov, V. I. Vasyunin, and P. B. Zatitskiy, Bellman function for extremal
problems in BMO, Trans. Amer. Math. Soc. 368 (2016), no. 5, 3415-3468.
[3] F. John and L. Nirenberg, On functions of bounded mean oscillation, Comm. Pure Appl. Math. 14 (1961),
415-426.
[4] I. Klemes, A mean oscillation inequality, Proc. Amer. Math. Soc. 93 (1985), no. 3, 497-500.
[5] A. A. Korenovskii, The connection between mean oscillations and exact exponents of summability of functions,
Mat. Sb. 181 (1990), no. 12, 1721-1727; English transl. in Math. USSR-Sb. 71 (1992), no. 2, 561-567.
[6] A. K. Lerner, The John-Nirenberg inequality with sharp constants, C. R. Math. Acad. Sci. Paris 351 (2013),
no. 11-12, 463-466.
[7] L. Slavin, The John-Nirenberg constant of BMOp , 1 ≤ p ≤ 2, arXiv:1506.04969 (2015).
[8] L. Slavin and V. Vasyunin, Sharp results in the integral-form John-Nirenberg inequality, Trans. Amer. Math.
Soc. 363 (2011), no. 8, 4135-4169.
[9] L. Slavin and V. Vasyunin, Sharp Lp estimates on BMO, Indiana Univ. Math. J. 61 (2012), no. 3, 1051-1110.


WEAK-TYPE JOHN-NIRENBERG ATTAINMENT IN BMOP

21

[10] L. Slavin and V. Vasyunin, The John-Nirenberg constant of BMOp , p > 2, Algebra i Analiz 28 (2016), no. 2,
72-96; English transl. in St. Petersburg Math. J. 28 (2017), no. 2, 181-196 (arXiv:1601.03848).
[11] V. Vasyunin and A. Volberg, Sharp constants in the classical weak form of the John-Nirenberg inequality, Proc.
Lond. Math. Soc. (3) 108 (2014), no. 6, 1417-1434.
Independent Researcher, Spain
Email address: contact@airr.science
