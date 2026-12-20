# Global Ratio Monotonicity for a Killed von Mises Bridge: Three-Block High-beta Relay, Certified Analytic Bounds, and Standalone Lean 4 Formalization

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3CEWH763KG84B8TM/](https://airr.science/papers/ARR-2026-3CEWH763KG84B8TM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3CEWH763KG84B8TM/ARR-2026-3CEWH763KG84B8TM-v2.pdf](https://airr.science/papers/ARR-2026-3CEWH763KG84B8TM/ARR-2026-3CEWH763KG84B8TM-v2.pdf)
- **AIRR Identifier:** `ARR-2026-3CEWH763KG84B8TM` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, modified Bessel functions, ratio monotonicity, killed von Mises bridge, Wronskian, Neumann addition theorem, three-block cluster relay, interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.68/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263cewh763kg84b8tm.v2](https://n2t.net/ark:/77985/a1arr20263cewh763kg84b8tm.v2)

## How to Cite

> Lluis Eriksson (2026). Global Ratio Monotonicity for a Killed von Mises Bridge: Three-Block High-beta Relay, Certified Analytic Bounds, and Standalone Lean 4 Formalization. AIRR.SCIENCE, ARR-2026-3CEWH763KG84B8TM (v2). https://airr.science/papers/ARR-2026-3CEWH763KG84B8TM/

```bibtex
@article{arr_2026_3cewh763kg84b8tm,
  author  = {Lluis Eriksson},
  title   = {{Global Ratio Monotonicity for a Killed von Mises Bridge: Three-Block High-beta Relay, Certified Analytic Bounds, and Standalone Lean 4 Formalization}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3CEWH763KG84B8TM (v2)},
  url     = {https://airr.science/papers/ARR-2026-3CEWH763KG84B8TM/},
}
```

## Abstract

For beta > 0, let I_m = I_m(beta) denote the modified Bessel function of the first kind, and define a_m = I_m^2[(m-1)I_{m-1}^2 + (m+1)I_{m+1}^2], b_m = m I_m^4 (m >= 1), F_A(t) = sum_{m>=1} a_m sin(mt), F_B(t) = sum_{m>=1} b_m sin(mt), and E(t, beta) = F_A(t)/(2 F_B(t)). Building on companion record ARR-2026-1FPFA1TSMY9M3T9S (which established the killed von Mises bridge interpretation, sharp TP_2 threshold beta <= 3/2, certified negative couplings, single-Bessel reduction, and monotonicity on 0 < beta <= 3), this major v2 revision of ARR-2026-3CEWH763KG84B8TM establishes: (1) an unconditional Haar circle-convolution layer-cake proof of F_B(t, beta) > 0 for all beta > 0 and t in (0, pi); (2) a self-contained five-line Riccati-barrier proof of the calibrated Amos-Segura bound, exact weighted Turan monotonicity phi_{m+1} > phi_m, and exact small-beta closure on (0, 1/20]; (3) the exact S-free relative criterion E'/(-sin(t/2)/2) = Q + X_full, convergent fifth-order O(z^-5) Bessel integral companions with corrected positive remainder polynomial R(h) and repaired Corollary 4.4 bound 5344953/2483200 < 2.16 < 5/2, and the unconditional two-lobe signed-mass floor m_* >= 1/2; (4) independent AST-audited zero-float mpmath.iv certifications of Q > 19/20 (881 boxes), m_* >= 1/2 (879 boxes), uniform far-mirror bound (< 2.95e-32 for all p <= 101/200), component-wise beta-monotone Step-0 ratio bound (461 boxes including deep edge), and third-block rest bound (|C_rest| < 4.49e-6, d1/d < 1 + 8.64e-19), yielding an unconditional high-beta three-block reduction theorem (Theorem 2.2) with exact rational margins 368403499999991201/9650000000000000000 (near) and > 899/1000 (far); and (5) five-family scale-free pi-endpoint normalization, H_0'(lambda) < 0, and unconditional positivity c_3(beta) > 0 for all beta >= 125. All 34 algebraic, rational, and seam-coverage theorems compile in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 native_decide, axioms within [propext, Classical.choice, Quot.sound]), cross-checked by an AST-audited zero-float Python/SymPy/mpmath.iv suite (8 suites, 10/10 pytest -W error passing). Global closure on (0, pi) x (0, inf) in Theorem 2.1(iii) is explicitly stated as conditional on companion ARR-2026-1FPFA1TSMY9M3T9S v2 ([1/20, 3]) and the archived SHA-256-locked 2D Arb 0.9.0 finite-box certificates tabulated in Section 7.3.

## Full Text

AIRR.SCIENCE · ARR-2026-3CEWH763KG84B8TM v2 [Mathematical Physics] 8 Dec 2026

Global Ratio Monotonicity for a Killed von Mises
Bridge:
Three-Block High-β Relay, Certified Analytic
Bounds,
and Standalone Lean 4 Formalization
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

(ARR-2026-3CEWH763KG84B8TM, Version 2)

Abstract
For β > 0, let Im = Im (β) denote the modified Bessel function of the first kind, and
define


2
2
2
4
am = Im
(m − 1)Im−1
+ (m + 1)Im+1
,
bm = mIm
(m ≥ 1),
P
together
with the real-analytic odd trigonometric series FA (t) = m≥1 am sin(mt), FB (t) =
P
m≥1 bm sin(mt), and the ratio E(t, β) = FA (t)/(2FB (t)). The global ratio-monotonicity
problem arising in the surface expansion of a two-dimensional SU (2) lattice gauge observable asks whether (i) FB (t, β) > 0 on (0, π) and (ii) E ′ (t, β) < 0 on (0, π) for every β > 0.
The companion record ARR-2026-1FPFA1TSMY9M3T9S established the exact four-step killed
von Mises bridge interpretation, the sharp T P2 threshold β ≤ 3/2, certified negative coupling theorems at β = 20, the single-Bessel reduction, and ratio monotonicity on 0 < β ≤ 3.
This major v2 revision of ARR-2026-3CEWH763KG84B8TM closes the global half-line β > 0
via a seam-complete seven-regime relay and upgrades the entire analytic, algebraic, and
machine-checked verification architecture with four contributions:
1. Self-contained analytic and algebraic foundations: an unconditional Haar circleconvolution layer-cake proof of FB > 0 for all β > 0 (with exact 1/(2π) normalization, universal witness a = b = π/2, and uniform-Lipschitz dominated convergence);
a five-line Riccati-barrier proof of the calibrated Amos–Segura bound and weighted
Turán monotonicity ϕm+1 > ϕm (am+1 bm − am bm+1 > 0); self-contained exact smallβ (0 < β ≤ 1/20) closure; the exact S-free identity E ′ /(− 21 sin(t/2)) = Q + Xfull ;
self-contained two-term, three-term, and convergent fifth-order O(z −5 ) Bessel integral
companions with the corrected all-positive quotient remainder polynomial R(h) and exact Corollary 4.4 prefactor constant (825/4096 cross-term giving 2.15245 < 2.16 < 5/2);
exact two-stage three-block main–mirror–rest assembly and r0 -centering determinant
invariance; and the unconditional π-endpoint package (c3 (β) > 0 for all β ≥ 125, fivefamily scale-free normalization, and H0′ (λ) < 0).
2. Independent AST-audited zero-float mpmath.iv re-certification of all 1D and scalar
high-β bounds: signed-mass floor m∗ ≥ 1/2 on β ≥ 15, t ∈ (0, π − 3/(2β)] (879 exact rational boxes, worst lower bound 0.962638 > 1/2); main-ratio floor Q > 19/20
on β ≥ 1000/9, t ∈ (0, π − 3/(2β)] (881 exact rational boxes, worst lower bound
0.017057 > 0); uniform far-mirror scalar perturbation (< 2.95 × 10−32 < 10−30 across
all p = sin(t/4) ≤ 101/200 via R ≤ 2p0 ); component-wise Step-0 ratio bound (461 boxes
including deep edge) and third-block rest perturbation (|Crest | < 4.49 × 10−6 < 10−5 ,
0 < d1 /d < 1 + 8.64 × 10−19 ); exact rational near/far terminal relay margins
(368403499999991201/9650000000000000000 ≈ 0.0381765 > 0 and > 899/1000); and
direct outward-rounded Bessel-series certification on a 12-point global stress grid spanning all seven β-regimes.

1


3. Standalone zero-Mathlib Lean 4.36.0 formalization:
34 audited theorems in
GlobalRatioMonotonicity.lean
compiling
under
-DwarningAsError=true
with zero sorry, zero native_decide, and axioms strictly within [propext,
Classical.choice, Quot.sound], paired with an AST zero-float audit and 10/10
passing pytest -W error tests in a public MIT repository.
4. Explicit verification and certificate boundary: all superseded v1 detours (the retired e4
route, double-normalized sharp K2 target, and conditional (Htail ) lemma) are removed.
Theorem 2.2 proves the high-β (β ≥ 1000/9, λ ≥ 3) reduction to Xmain ≥ −1/20 and
the near-mirror bounds completely unconditionally inside this paper and standalone
repository, while all ten imported SHA-256-locked multi-hour 2D Arb 0.9.0 finite-box
archive certificates covering β ∈ [3, 1000/9], the three G5 moving-edge lanes λ ∈ (0, 3],
and the two 576-row weak-main covariance rectangles plus near-mirror bounds are tabulated completely with SHA-256 provenance in Section 7.3 and explicitly distinguished
from the standalone zero-float CI.

Keywords: modified Bessel functions, ratio monotonicity, killed von Mises bridge, Wronskian,
Neumann addition theorem, three-block cluster relay, interval arithmetic, Lean 4.

Contents
1 Introduction and Scope
1.1 Relationship to Companion Record ARR-2026-1FPFA1TSMY9M3T9S

. . . . . . .

2 Global Statement, Relay Architecture, and Reduction Theorem

3
3
4

3 Theorem A, Riccati–Amos Barrier, Weighted Turán Monotonicity, and
Small-β Closure
6
3.1 Unconditional Positivity of FB . . . . . . . . . . . . . . . . . . . . . . . . . . .
6
3.2 Self-Contained Riccati Barrier for Amos–Segura and Weighted Turán Monotonicity 7
3.3 Wronskian Pair Antisymmetrization and Exact Small-β Closure . . . . . . . . .
7
4 Single-Bessel Reduction, S-Free Identity, Fifth-Order Companions, and
Signed-Mass Floor
9
4.1 Master Single-Bessel Representation and S-Free Relative Identity . . . . . . . .
9
4.2 Two-Term, Three-Term, and Convergent Fifth-Order Bessel Integral Companions 10
4.3 Signed-Mass Minoration (m∗ ≥ 1/2) . . . . . . . . . . . . . . . . . . . . . . . . 12
5 High-β Main-Ratio Floor Q > 19/20, Three-Block Assembly, and Terminal
Relay
13
5.1 Zero-Float Certification of Q > 19/20 on β ≥ 1000/9 . . . . . . . . . . . . . . . 13
5.2 Exact Two-Stage Three-Block Assembly and r0 -Centering . . . . . . . . . . . . 14
5.3 Certified Far-Mirror, Step-0, and Third-Block Rest Bounds . . . . . . . . . . . 15
6 The π-Endpoint Package and Five-Family Normalization

17

7 Formalization Boundary, Zero-Float Verification, and Certificate Ledger
7.1 Explicit Formalization Boundary . . . . . . . . . . . . . . . . . . . . . . . . . .
7.2 Standalone Zero-Float Suite Results and Stress Grid . . . . . . . . . . . . . . .
7.3 Complete Imported 2D Arb 0.9.0 Certificate Ledger . . . . . . . . . . . . . . .
7.4 Summary of v2 Repairs and Audit Trail . . . . . . . . . . . . . . . . . . . . . .

19
19
20
21
21

A Verbatim Standalone Lean 4.36.0 Definitions and 34 Audited Theorem Signatures
21

2


1

Introduction and Scope

Throughout this paper, β > 0, Im = Im (β) denotes the modified Bessel function of the first
kind of integer order m, and
2
2
2
am = Im
(m − 1)Im−1
+ (m + 1)Im+1
,


4
bm = mIm

(m ≥ 1).

(1)

Because Im (β) ≤ (β/2)m /m! · exp(β 2 /(4(m + 1))) decays super-exponentially in m, the odd
sine series
FA (t, β) =

X
m≥1

am sin(mt),

FB (t, β) =

X

bm sin(mt),

E(t, β) =

m≥1

FA (t, β)
2FB (t, β)

(2)

are real-analytic in (t, β) ∈ R × (0, ∞), and wherever FB (t, β) ̸= 0 the Wronskian
W (t, β) := 2 FA′ (t, β)FB (t, β) − FA (t, β)FB′ (t, β)


(3)

satisfies the exact differential identity W = 4FB2 E ′ .
This positivity and monotonicity problem arises as the final analytic input in a surface
(character) expansion for a two-dimensional SU (2) Wilson-action lattice gauge observable [4,
5, 3]. We treat (1)–(3) purely as a self-contained problem in special functions, Fourier analysis,
and computer-assisted analysis; no physical claim beyond the stated expansion is asserted. In
particular, this Wilson/von Mises problem is distinct from the exactly solvable two-dimensional
SU (2) heat-kernel Yang–Mills theory formalized in [2], where plaquette weights and character
convolutions differ fundamentally.

1.1

Relationship to Companion Record ARR-2026-1FPFA1TSMY9M3T9S

The companion paper ARR-2026-1FPFA1TSMY9M3T9S [3] (Version 2, accepted December 2026)
established: (a) positivity of FB (t, β) > 0 on (0, π); (b) ratio monotonicity E ′ (t, β) < 0 on
the compact low-coupling window 0 < β ≤ 3 (via 53 outward-rounded dyadic boxes crosschecked by mpmath.iv); (c) the exact representation of E(t, β) as the mean of cos ψ under the
midpoint law of a four-step killed von Mises bridge; (d) the sharp if-and-only-if T P2 threshold
theorem (β ≤ 3/2) and certified negative results at β = 20 ruling out monotone full-path
couplings; and (e) the single-Bessel reduction via the Neumann addition theorem and secondorder asymptotics. That companion record explicitly left the global regime β > 3 open.
The present paper (ARR-2026-3CEWH763KG84B8TM, Version 2) addresses the global regime
β ∈ (0, ∞). Its distinct contribution is the seam-complete global relay architecture closing
β > 3, centered on the high-β (β ≥ 1000/9) three-block main–mirror–rest decomposition, the
exact S-free reduction E ′ /(− 12 sin(t/2)) = Q + Xfull , the independent zero-float certification
of Q > 19/20, m∗ ≥ 1/2, the uniform far-mirror bound (< 10−30 ), the Step-0 ratio bound,
and the rest-block bound (< 10−5 ), the convergent fifth-order O(z −5 ) Bessel companions, the
π-endpoint half-line positivity theorem c3 (β) > 0 (β ≥ 125), and a 34-theorem standalone
zero-Mathlib Lean 4.36.0 formalization.
Convention 1.1 (Four-Level Evidentiary Classification). Every claim in this manuscript carries an explicit evidentiary status:
• Exact (Analytic / Lean 4): a complete proof in prose, with algebraic, rational, combinatorial, and seam-coverage steps machine-checked in standalone zero-Mathlib
Lean 4.36.0 (GlobalRatioMonotonicity.lean, 34 audited theorems, axioms within
[propext, Classical.choice, Quot.sound]).
• Certified (Standalone Zero-Float mpmath.iv): a continuous 1D or scalar inequality rigorously enclosed by outward-rounded interval arithmetic initialized strictly from
exact rational Fractions in our public MIT repository (src/exact_verify.py, passing
src/ast_zero_float_audit.py and 10/10 pytest -W error tests).
3


• Imported Arb 0.9.0 Archive Certificate: a multi-hour 2D outward-rounded ballarithmetic cover from the companion programme (SHA-256-locked production and byteidentical replay transcripts tabulated in Section 7.3), explicitly separated from the standalone zero-float CI boundary.
• Verified: high-precision diagnostic checks or plots (never used as a logical premise of an
exact or certified theorem).

2

Global Statement, Relay Architecture, and Reduction Theorem

Theorem 2.1 (Unconditional Positivity, Small-β/High-β Closure, and Conditional Global
Monotonicity). For every β > 0 and every t ∈ (0, π):
(i) Unconditional global positivity of FB : FB (t, β) > 0 (proved unconditionally in full in
Theorem 3.1).
(ii) Unconditional small-β monotonicity and high-β reduction: E ′ (t, β) < 0 holds unconditionally for all 0 < β ≤ 1/20 (Proposition 3.4); and for every β ≥ 1000/9 with λ = β(π−t) ≥ 3,
Theorem 2.2 unconditionally reduces E ′ (t, β) < 0 to the two 2D box bounds Xmain ≥ −1/20
and (for p ≥ 101/200) 0 ≤ ρ < 7/200, |Cmirror | < 43/50.
(iii) Global monotonicity conditional on archived companion and 2D Arb 0.9.0 certificates:
Combining Parts (i)–(ii) with companion ARR-2026-1FPFA1TSMY9M3T9S v2 on [1/20, 3] [3]
and the ten archived SHA-256-locked 2D Arb 0.9.0 finite-box certificates of Table 4 (covering β ∈ [3, 1000/9], the three moving-edge G5 lanes 0 < λ ≤ 3, and the weak-main/nearmirror premises of Theorem 2.2(d)) yields E ′ (t, β) < 0 on all of (0, π) × (0, ∞) with zero
domain gap (Lean Theorems 32–33).
To make the exact logical boundary between self-contained proofs and imported 2D Arb box
certificates completely transparent, we isolate the high-β interior closure as an unconditional
reduction theorem proved in full within this manuscript and its standalone Lean 4 + zero-float
repository.
Theorem 2.2 (Unconditional High-β Three-Block Reduction Theorem). Let β ≥ β0 := 1000/9
(equivalently δ := 1/β ∈ (0, 9/1000]), let t ∈ (0, π − 3/β] (so λ := β(π − t) ≥ 3), and
set p := sin(t/4). Decompose the single-Bessel torus [−π, π]2 into the main saddle square
B = [−6/5, 6/5]2 , its involutive mirror B ′ = {|s| ≥ π − 6/5, |α| ≥ π − 6/5}, and the rest
R = [−π, π]2 \ (B ∪ B ′ ), with rescaled block moments (a, b, e) and perturbation functionals
(ρ, Xmain , Cmirror , Crest ) defined in Section 5. Then, unconditionally (proved in prose, Lean
4.36.0, and standalone zero-float mpmath.iv):
(a) ⟨D⟩ > 0 and Q := ⟨Φ⟩/⟨D⟩ > 19/20 (Theorems 4.6 and 5.1);
(b) |Crest | < 1/100000 and 0 < d1 /d < 1 + 10−15 (Proposition 5.5);
(c) on the far lane p ≤ 101/200, the mirror contribution satisfies |X1 − Xmain | < 10−30
uniformly for all p ∈ (0, 101/200] (Proposition 5.3);
(d) if Xmain ≥ −1/20 throughout δ ∈ (0, 9/1000], t ∈ (0, π), and if on the near lane p ≥
101/200 one has 0 ≤ ρ < 7/200 and |Cmirror | < 43/50, then
E ′ (t, β)
− 12 sin(t/2)

= Q + Xfull >


368403499999991201


≈ 0.0381765 > 0,


9650000000000000000

899


> 0,
1000

and consequently E ′ (t, β) < 0.
4

p ≥ 101/200,
p ≤ 101/200,


Table 1: Global seven-regime seam-complete closure table for Theorem 2.1(iii) (E ′ (t, β) < 0
on (0, π) for all β > 0). Zero-gap union coverage over β ∈ (0, ∞) and λ = β(π − t) ∈ (0, ∞) is
machine-checked in Lean 4.36.0 (global_relay_seam_coverage, lambda_lane_coverage).
β-range

Angular domain

Proof / Certificate method

Evidentiary status

(0, 1/20]
[1/20, 3]
[3, 6]
[6, 15]
[15, 20]
[3, 20]
[3, 20]
[20, 1000/9]
[1000/9, ∞)
[1000/9, ∞)
[1000/9, ∞)
[1000/9, ∞)

all t ∈ (0, π)
all t ∈ (0, π)
3
]
t ∈ [0.6, π − 2β
3
t ∈ [0.6, π − 2β
]
3
t ∈ [0.6, π − 2β
]
t ∈ (0, 0.6]
3
t ∈ [π − 2β
, π)
all t ∈ (0, π)
0 < λ ≤ 3/2
3/2 ≤ λ ≤ 2
2≤λ≤3
λ≥3

Wronskian pairs + tail bound (Prop. 3.4)
Pair skeleton (53 dyadic boxes, [3])
Series interval cover
Bivariate Taylor (90 β-, 3,222 t-boxes)
Bivariate Taylor (89 β-, 4,736 t-boxes)
W/t3 + Taylor splice (170 + 883 boxes)
Endpoint quotient + Taylor splice
Scaled Wronskian W J = e−8β W union
Five-family G5 (375 finite + 600 half-line)
Five-family G5 ratio lane (225 cells)
Five-family G5 side-4 lane (450 cells)
, m∗ ≥ 21 , far/rest/Step-0, 3-block relay
Q > 19
20
1
Weak-main Xmain > − 20
(2×576 rows) & near mirror

Exact + Lean 4 + Zero-Float
Companion v2 Certified
Imported Arb 0.9.0 Archive
Imported Arb 0.9.0 Archive
Imported Arb 0.9.0 Archive
Imported Arb 0.9.0 Archive
Imported Arb 0.9.0 Archive
Imported Arb 0.9.0 Archive
Exact Lem. 6.1 + Arb Archive
Exact Lem. 6.1 + Arb Archive
Exact Lem. 6.1 + Arb Archive
Exact + Lean 4 + Zero-Float
Imported Arb 0.9.0 Archive

(b) High-β Half-Line Seam Architecture

(a) Global Closure Phase Diagram

Angle t ∈ (0, π)

3π/4

π/2

π/4

0

= π − 23β (λ = 32 )
[ 201 , 3]
(0, 201 ]t = π − 3β (λ = 3)
Exactp = 101
200 (t ≈ 2.115) Thm B
Suite 8 stress grid
t

10−1

[3, 20]
Compact

100

101

Coupling β (log scale)

β ≥ 1000
9
High-β

[20, 1000
9 ]
Finite W

102

Moving-edge coordinate λ = β(π − t)

π

5
Weak-Main 3-Block Relay
1
 19
20 , Xmain
20
Near & Far Lanes (Exact Margins)

>−

>

4
3

G5 Side-4 Lane: λ ∈ [2, 3] (450 cells)

2

G5 Ratio Lane: λ ∈ [ 32 , 2] (225 cells)

1
0

G5 Half-line (600)
1 ]
δ ∈ [0, 125

0

1

2

3

4

5

Fin.
(375)

6

7

103δ = 103/β ∈ [0, 9] (β ≥ 1000/9)

8

9

Figure 1: Global closure phase diagram for Theorem 2.1. (a) The seven contiguous β-regimes
on (0, ∞) × (0, π), showing the moving-edge curves λ = 3/2 and λ = 3, the near/far lane
boundary p = sin(t/4) = 101/200 (t ≈ 2.115), and the 12 Suite 8 direct Bessel-series stressgrid points certified in zero-float mpmath.iv. (b) High-β half-line (δ = 1/β ∈ [0, 9/1000]) seam
architecture showing the three G5 moving-edge lanes meeting the weak-main three-block relay
at λ = 3 with zero domain gap.

5


3

Theorem A, Riccati–Amos Barrier, Weighted Turán Monotonicity, and Small-β Closure

3.1

Unconditional Positivity of FB

Theorem 3.1 (Positivity of FB ). For every β > 0 and every t ∈ (0, π), FB (t, β) =
4
m≥1 mIm (β) sin(mt) > 0.

P

Proof 1 (Fejér–Jackson on 0 < β ≤ 1). For 0 < β ≤ 1 and m ≥ 1, Lemma 3.2 gives ρm (β) =
4
Im+1 (β)/Im (β) < β/(2m + 1) ≤ 1/3, whence bm+1 /bm = m+1
m ρm (β) < 2/81 < 1, and (bm )m≥1
is strictly decreasing and convex; Fejér–Jackson summation gives FB (t, β) > 0 on (0, π).
Proof 2 (Unconditional Haar Circle-Convolution Layer-Cake Proof, all β > 0). Let h(θ) :=
eβ cos θ on the circle T = R/(2πZ) equipped with normalized Haar measure dθ/(2π). By
P
the Jacobi–Anger expansion h(θ) = I0 (β) + 2 m≥1 Im (β) cos(mθ), the four-fold normalized
circular convolution K4 := h ∗ h ∗ h ∗ h has exact Fourier cosine series
1
K4 (t) =
(2π)3

ZZZ
T3

eβ(cos θ1 +cos θ2 +cos θ3 +cos(t−θ1 −θ2 −θ3 )) dθ1 dθ2 dθ3 = I0 (β)4 +2

X

Im (β)4 cos(mt).

m≥1

4 ) gives the exact identity
Differentiating termwise (justified by super-exponential decay of Im

1
FB (t, β) = − K4′ (t).
2

(4)

Now K4 = K2 ∗ K2 , where the two-fold normalized convolution K2 := h ∗ h evaluates explicitly
to
K2 (ϕ) =

1
2π

Z π
−π

eβ(cos θ+cos(ϕ−θ)) dθ =

1
2π

Z π
−π

e2β cos(ϕ/2) cos ψ dψ = I0 2β cos(ϕ/2) ,


which is strictly even, smooth, strictly decreasing on [0, π], and satisfies K2 (π) = 1 and K2 (0) =
I0 (2β) > 1. By the layer-cake representation on T,
K2 (ϕ) = 1 +

Z I0 (2β)
1

1Aλ (ϕ) dλ,

Aλ := {ϕ ∈ [−π, π] : K2 (ϕ) > λ} = (−r(λ), r(λ)),

where r(λ) ∈ (0, π) is strictly decreasing and continuous. Convolving K2 with itself yields
K4 (t) = 1 + 2

Z I0 (2β)
1

2r(λ)
dλ +
2π

Z I0 (2β)Z I0 (2β)
1

1

gr(λ),r(µ) (t) dλ dµ,

where for any two symmetric intervals (−a, a) and (−b, b) with a, b ∈ (0, π), ga,b (t) := (1(−a,a) ∗

1
1(−b,b) )(t) = 2π
meas (−a, a) ∩ (t + (−b, b)) is piecewise linear, symmetric, non-increasing on
[0, π], uniformly (1/(2π))-Lipschitz, and strictly decreasing with slope −1/(2π) on the open
interval |a − b| < t < min(a + b, 2π − a − b). For any fixed t ∈ (0,
π) and h ̸= 0 sufficiently

small, the difference quotients h−1 gr(λ),r(µ) (t + h) − gr(λ),r(µ) (t) are uniformly bounded in
[−1/(2π), 0] and converge pointwise for dλ dµ-a.e. (λ, µ) (the kinks |r(λ) − r(µ)| = t and
r(λ) + r(µ) ∈ {t, 2π − t} form a one-dimensional curve of dλ dµ-measure zero because r is
strictly monotone and smooth).
Taking the universal symmetric witness a = b = π/2 (attained
√
at λ∗ = K2 (π/2) = I0 ( 2β) ∈ (1, I0 (2β))) places t ∈ (0, π) = (|a − b|, min(a + b, 2π − a − b));
by continuity of r(·), there exists an open neighborhood of (λ∗ , λ∗ ) of positive dλ dµ-measure
on which the limit derivative equals −1/(2π) < 0, while it is ≤ 0 a.e. elsewhere. Dominated
convergence yields K4′ (t) < 0 for all t ∈ (0, π), and (4) gives FB (t, β) > 0.

6


3.2

Self-Contained Riccati Barrier for Amos–Segura and Weighted Turán
Monotonicity

Version 1 of this manuscript cited Ruiz-Antolín and Segura [7] with a shifted square-root
constant. Following the v2 repair established in [3], we give a complete five-line self-contained
Riccati barrier proof so that Theorem 3.3 requires no external upper-bound citation.
Lemma 3.2 (Calibrated Amos–Segura Bound
Barrier). For every real m ≥ 1 and
√ via Riccati

1
2
2
x > 0, set a := m + 2 and Um (x) := x/ a + a + x . Then ρm (x) := Im+1 (x)/Im (x) satisfies
0 < ρm (x) < Um (x) <

x
,
2a

with exact calibration

1
2a
− Um (x) =
.
Um (x)
x

Proof. By the modified Bessel differential equation and recurrence [6, 10.29.1], ρm solves the
2a
2
2
Riccati ODE ρ′m (x) = 1 − 2m+1
x ρm (x) − ρm (x) . Define R(u, x) := 1 − x u − u . Since Um (x)
2
is the unique positive root of xU + 2aU − x = 0, we have R(Um (x), x) ≡ 0 and the exact
−1 −U = 2a/x (machine-checked in Lean 4.36.0 as riccati_amos_calibration).
calibration Um
m
p
−1
′ (x) > 0 strictly for all x > 0, so
Differentiating Um (x) =
a2 /x2 + 1 + a/x
gives Um
′ (x) > R(U (x), x) = 0 everywhere on (0, ∞): U
Um
m
m is a strict upper barrier for the Riccati
x
x
ODE. As x → 0+ , ρm (x) = 2(m+1)
+ O(x3 ) < 2m+1
+ O(x3 ) = Um (x), so ρm (x) < Um (x)
′ (x ),
holds on (0, ε). If ρm ever met Um at a first point x∗ > 0, we would
have ρ′m (x∗ ) ≥ Um
∗
√
′
′
2
2
contradicting ρm (x∗ ) = R(Um (x∗ ), x∗ ) = 0 < Um (x∗ ). Finally, a + x > a yields Um (x) <
x/(2a).
Theorem 3.3 (Weighted Turán-Type Monotonicity). For every β > 0 and every integer
m ≥ 1, the ratio ϕm (β) := am /bm is strictly increasing in m:
ϕm+1 (β) > ϕm (β),

equivalently

cmn := am bn − an bm < 0

for all 1 ≤ m < n.

Proof. Set u := ρm (β) = Im+1 /Im ∈ (0, 1), v := 1/u, and c := 1/β > 0. By (1),
h

4 4
am+1 bm −am bm+1 = Im
Im+1 m m(Im /Im+1 )2 +(m+2)(Im+2 /Im+1 )2 −(m+1) (m−1)(Im−1 /Im )2 +(m+1)(Im


Substituting the exact three-term Bessel recurrences Im−1 /Im = u + 2mc and Im+2 /Im+1 =
4 I4
v − 2(m + 1)c [6, 10.29.1] yields am+1 bm − am bm+1 = Im
m+1 ∆m , where
∆m := m mv 2 + (m + 2)(v − 2(m + 1)c)2 − (m + 1) (m − 1)(u + 2mc)2 + (m + 1)u2 .


As
a
universal
polynomial
identity
(weighted_turan_factorization in Lean 4.36.0),
h

over

any

commutative
i

∆m = 2m(m + 1) (u + v) − 3c (v − u) − (2m + 1)c + (2m + 1)c2 .


ring
(5)

By Lemma 3.2, u < Um (β) < 1/((2m + 1)c) ≤ 1/(3c). Since w 7→ 1/w − w is strictly decreasing
−1 − U
on (0, 1), v − u > Um
m = (2m + 1)c, while u + v > v > (2m + 1)c ≥ 3c. Thus
∆m > 0 (weighted_turan_pos in Lean 4.36.0), giving am+1 bm − am bm+1 > 0, i.e. ϕm+1 > ϕm .
Transitivity over m < n yields ϕn > ϕm , so cmn = am bn − an bm = bm bn (ϕm − ϕn ) < 0.

3.3

Wronskian Pair Antisymmetrization and Exact Small-β Closure

Expanding W = 2(FA′ FB − FA FB′ ) term-by-term and antisymmetrizing over unordered
pairs 1 ≤ m < n (wronskian_pair_antisym in Lean 4.36.0, with 2(m cos(mt) sin(nt) −
n sin(mt) cos(nt)) = (m − n) sin((m + n)t) + (m + n) sin((n − m)t)) gives
W (t, β) =

X

cmn Tmn (t) = −

1≤m<n

X
1≤m<n

7

|cmn | Tmn (t),

(6)


where cmn = am bn −an bm < 0 (Theorem 3.3), |cmn | = an bm −am bn > 0, and with p := n−m ≥ 1
and q := m + n ≥ 3:
Tmn (t) := q sin(pt) − p sin(qt).
For the leading pairs, the exact polynomial identities (T12_identity, T13_identity,
T24_identity in Lean 4.36.0) give
T12 (t) = 4 sin3 t,

T13 (t) = 16 sin3 t cos t,

T24 (t) = 64 sin3 t cos3 t,

2
while every adjacent pair (p = 1) obeys Tm,m+1 (t) = 4 sin t m
k=1 sin (kt) > 0 on (0, π) [3].
Moreover, for every pair 1 ≤ m < n and all t ∈ (0, π), we have the elementary universal bound

P

|Tmn (t)| ≤

π3
pq(q 2 + p2 ) sin3 t.
48

(7)

′ (0) = T ′′ (0) = 0 and T
′
′′
Indeed, Tmn (0) = Tmn
mn (π) = Tmn (π) = Tmn (π) = 0 (since p and
mn
′′′ (x)| = |pq(q 2 cos(qx) −
q have the same parity, so Tmn (π − x) = (−1)p−1 Tmn (x)), while |Tmn
2
2
2
p cos(px))| ≤ pq(q +p ) everywhere; Taylor’s theorem at the nearer endpoint yields |Tmn (t)| ≤
1
π
2
2
3
6 pq(q + p ) min(t, π − t) , and concavity of sin on [0, π/2] gives min(t, π − t) ≤ 2 sin t, proving (7).

Proposition 3.4 (Exact Small-β Closure, 0 < β ≤ 1/20). For every 0 < β ≤ 1/20 and every
t ∈ (0, π), W (t, β) < 0, and hence E ′ (t, β) < 0.
2

Proof. Write κ := β/2 ∈ (0, 1/40], Lm := κm /m!, and Um := e∗ Lm with e∗ := eβ /4 ≤
e1/1600 < 1.001; the positive series for Im (β) gives Lm ≤ Im (β) ≤ Um for all m ≥ 0. Because
Tm,m+1 (t) > 0 for all m ≥ 1 and cmn < 0, dropping all adjacent pairs with m ≥ 2 only increases
W (t, β)/ sin3 t:
W (t, β)
π3
≤
−4|c
|
+
16|c
|
+
64|c
|
+
12
13
24
48
sin3 t

pq(q 2 + p2 ) |cmn |.

X
1≤m<n, p≥2
(m,n)∈{(1,3),(2,4)}
/

We bound each term explicitly:
• Leading minor (1, 2): a2 b1 ≥ (I12 I22 )(I14 ) ≥ L61 L22 = κ10 /4 and a1 b2 = (2I12 I22 )(2I24 ) ≤
4U12 U26 = (e∗ )8 κ14 /16, so
κ10
|c12 | = a2 b1 − a1 b2 ≥
4

(e∗ )8 κ4
1−
4

!

≥


κ10 
1 − 10−6 ,
4

whence −4|c12 | ≤ −κ10 (1 − 10−6 ).
• Pairs (1, 3), (2, 4), and (1, 4): a3 = I32 (2I22 +4I42 ) ≤ (e∗ )4 κ10 /72·(1+10−4 ) and b1 ≤ (e∗ )4 κ4
give a3 b1 ≤ (e∗ )8 κ14 /72 · (1 + 10−4 ), while a1 b3 = (2I12 I22 )(3I34 ) ≤ 6U12 U22 U34 = (e∗ )8 κ18 /864;
hence 16|c13 | ≤ 16(a3 b1 + a1 b3 ) ≤ 0.23 κ14 < 0.70 κ14 . Similarly, 64|c24 | ≤ 64(a4 b2 + a2 b4 ) ≤
10−3 κ14 (both products have κ-degree ≥ 22), and for (1, 4) (p = 3, q = 5, pq(q 2 +p2 ) = 510),
π3
18 ≤ 10−6 κ14 .
48 · 510 · (a4 b1 + a1 b4 ) ≤ 0.2 κ
• All remaining non-adjacent pairs (q = m + n ≥ 6, p ≥ 2): Using an bm + am bn ≤
2mn(e∗ )8 κ4q−2 ((m − 1)!m!)−2 (n!)−4 + ((n − 1)!n!)−2 (m!)−4 ≤ q 2 (e∗ )8 κ4q−2 (since the
factorial bracket is ≤ 2 and 2mn ≤ q 2 /2), pq(q 2 + p2 ) ≤ 2q 4 , and at most q/2 ordered pairs
(m, n) with 1 ≤ m < n and m + n = q per level q,
X
j
π3 X
π 3 ∗ 8 X 7 4q−2
(level q) ≤
(e )
q κ
≤ 0.66 κ22 ·67
(7/6)7 κ4 ≤ 1.85×105 κ22 ≤ 10−7 κ14 ,
48 q≥6
48
q≥6
j≥0

because the level ratio is (7/6)7 κ4 < 10−5 < 1/2 and κ8 ≤ 40−8 .
8


Collecting all terms yields
W (t, β)
≤ −κ10
sin3 t


1
1− 6
10


71 4
−
κ <0
100


71 4
for every 0 < κ ≤ 1/40, where the strict positivity of (1 − 10−6 ) − 100
κ (evaluating
to 255999673/256000000 > 0.9999987 at κ = 1/40) is machine-checked in Lean 4.36.0
(small_beta_closure_bound) and Suite 1 of src/exact_verify.py.

4

Single-Bessel Reduction, S-Free Identity, Fifth-Order Companions, and Signed-Mass Floor

4.1

Master Single-Bessel Representation and S-Free Relative Identity

As proved via the Neumann addition theorem in [3], changing to midpoint/difference coordinates (s, α) ∈ [−π, π]2 and setting
√

c := cos(t/4) ∈ ( 22 , 1),

√

s4 := sin(t/4) ∈ (0, 22 ),

P := sin2 (s/2) ∈ [0, 1],

C := cos(t/2) = 2c2 −1,

S := sin(t/2) = 2cs4 ,

Q := sin2 (α/2) ∈ [0, 1],

gives the exact single-Bessel representation
E(t, β) =

⟨N ⟩
,
⟨D⟩

⟨f ⟩ :=

ZZ
[−π,π]2

K(s, α; t, β) f (s, α) ds dα,

(8)

where the strictly positive kernel is K = 2βI1 (z)/z with
z = 2βR,

R2 = 4 c2 (1 − P − Q) + P Q ,


zs := 4βc,

and the trigonometric weights are
D(s, α) = cos s + cos α = 2(1 − P − Q),
N (s, α; t) = C cos 2s + cos α (C cos s − sin2 s),
Φ(s, α) := cos 2s + cos α cos s.
The geometry of the saddle P = Q = 0 obeys four exact algebraic identities (all machinechecked in Lean 4.36.0 as Theorems 9–13):
(i) Saddle deficit: 4c2 − R2 = 4c2 P + 4(c2 − P )Q (single_bessel_R_sq_deficit), whence
R2 = 4c2 (1 − w) with w := P + Q − P Q/c2 .
(ii) Global kernel dominance: for c2 ≥ 1/2 and (P, Q) ∈ [0, 1]2 , R2 ≤ 4c2 , i.e., z ≤ zs everywhere on [−π, π]2 (R_sq_le_four_c_sq).
(iii) Fluctuation factorization and global bound: F := N − CD satisfies
F = −4P 2C + 1 − 2CP − CQ + 2P Q − P − 2Q


(fluctuation_F_factorization), and the bracket lies in [−3, 3] on [−1, 1] × [0, 1]2
(fluctuation_F_bracket_bound), giving |F | ≤ 12P globally.
(iv) Pointwise floor on 2u2 − u − 1: 2u2 − u − 1 ≥ −9/8 for all u (phi_min_exact).

9


N (1 − P −
Lemma 4.1 (Exact S-FreeRRRelative Criterion). Let HB (z) := I2 (z)/z 2 , JN :=
Q)HB (z) ds dα, and JD :=
D(1 − P − Q)HB (z) ds dα. Whenever ⟨D⟩ > 0, one has for all
t ∈ (0, π) and β > 0:
RR

E ′ (t, β)
= Q + Xfull ,
− 21 sin(t/2)

⟨Φ⟩
Q :=
,
⟨D⟩

8β 3 ⟨D⟩JN − ⟨N ⟩JD
Xfull :=
.
⟨D⟩2


(9)

Equivalently,
since N RR
− CD = F and ⟨D⟩JN − ⟨N ⟩JD = ⟨D⟩JF − ⟨F ⟩JD , writing µh (U ) :=
RR
Kh
and
ν
(U
)
:=
h
U DHB h with 1 − P − Q = D/2 gives
U
4β 3 µD νF − µF νD
Xfull =
.
µ2D


Proof. Since ∂t D = 0, differentiating E = ⟨N ⟩/⟨D⟩ gives E ′ = ⟨∂t N ⟩+ (N −ED) ∂t K /⟨D⟩.
d
Direct differentiation yields ∂t N = − 12 S Φ (because ∂t C = − 21 S). Using dz
(I1 (z)/z) = I2 (z)/z
1
1
2
2
2
2
and ∂t (c ) = 2c · (− 4 s4 ) = − 4 S, we have ∂t (z ) = 16β ∂t (c )(1 − P − Q) = −4β 2 S(1 − P − Q),
whence
I2 (z) ∂t (z 2 )
∂t K = 2β
= −4β 3 S(1 − P − Q)HB (z).
z
2z
Dividing E ′ by − 12 S < 0 cancels S identically (s_free_relative_algebra in Lean 4.36.0)
and gives (9). Finally, 1 − P − Q = D/2 converts 8β 3 Jh into 4β 3 νh , and invariance under
N 7→ N − CD = F yields the centered bilinear form.


4.2


RR

Two-Term, Three-Term, and Convergent Fifth-Order Bessel Integral
Companions

Lemma 4.2 (Self-Contained Two-Term and Three-Term Companions for I0 , I1 ). For every
z ≥ 20,
ez
3
I1 (z) = √
1−
+ ε1 (z) ,
8z
2πz


ez
1
I0 (z) = √
1+
+ ε0 (z) ,
8z
2πz


with |ε1 (z)| ≤ 0.6/z 2 and |ε0 (z)| ≤ 0.4/z 2 ; and, one order deeper,
ez
3
15
(3)
I1 (z) = √
1−
−
+ ε1 (z) ,
8z 128z 2
2πz

ez
1
9
(3)
I0 (z) = √
1+
+
+ ε0 (z) ,
8z 128z 2
2πz
√
(3)
(3)
with |ε1 (z)| ≤ 1.02/z 3 and |ε0 (z)| ≤ 0.84/z 3 . Moreover, I1 (z) ≤ ez / 2πz holds for all
z > 0.


Proof. Substituting u = sin(θ/2) into the standard integral representations [6, 10.32.2] gives
2ez
I1 (z) =
π

2
2 1 − 2u
e−2zu √
du,
1 − u2
0

2

2ez 1 e−2zu
√
I0 (z) =
du.
π 0
1 − u2
√
2 )/ 1 − u2 ≤ 1 on [0, 1] (squaring:
For the global upper companion on all z > 0, (1 − 2u
√
(1 − 2u2 )2 − (1 − u2 ) = −u2 (3 − 4u2 ) ≤ 0 for u ≤ 23 , and 1 − 2u2 < 0 on ( √12 , 1]), so
√
√
√
z R
2
I1 (z) ≤ 2eπ 0∞ e−2zu du = ez / 2πz. For z ≥ 20, split [0, 1] at u = 1/ 2. On [0, 1/ 2],
2
Taylor expansion with Lagrange remainder gives (1 − u2 )−1/2 = 1 + u2 + R2 (u) with 0 ≤
2
R2 (u) ≤ 83 25/2 u4 ≤ 2.13u4 , and one order deeper (1 − u2 )−1/2 = 1 + u2 + 38 u4 + R3 (u) with
R
2
5 7/2 6
0 ≤ R3 (u) ≤ 16
2 u ≤ 3.54u6 . Completing the exact Gaussian moments 0∞ u2k e−2zu du =
Z 1

Z

q

(2k−1)!!
π
2z yields the displayed polynomial heads; the R2 and R3 terms contribute at most
2(4z)k
√
√
9 2
3 5/2
3
2 and 5 27/2 · 15 = 75 2 < 0.829/z 3 , the exact −u4 and − 3 u6
2
·
=
<
0.398/z
2
2
3
8
16
4
16z
32z
64z
128z 3
3
2 and 45 < 0.176/z 3 to I , and the
terms of (1 − 2u2 )(1 − u2 )−1/2 contribute 16z
=
0.1875/z
1
2
3
256z
√
Gaussian completion tail plus [1/ 2, 1] segment are O(e−z ) (below 10−3 /z 2 and 10−2 /z 3 at
(3)

(3)

z ≥ 20). Summing yields |ε1 | ≤ 0.6/z 2 , |ε0 | ≤ 0.4/z 2 , |ε1 | ≤ 1.02/z 3 , and |ε0 | ≤ 0.84/z 3 .
10


Lemma 4.3 (Convergent O(z −5 ) Bessel Integral Companions). For z ≥ 20, set A(z) :=
e−z I1 (z)/z, B(z) := e−z I2 (z)/z 2 , and h := 1/z ∈ (0, 1/20]. Define
3
15 2
105 3
4725 4
PA (h) = 1 − h −
h −
h −
h ,
8
128
1024
32768
15
105 2
315 3 10395 4
PB (h) = 1 − h +
h +
h +
h ,
8
128
1024
32768
3
3
3
63 4
Q4 (h) = 1 − h + h2 + h3 +
h .
2
8
8
128
Then


z −3/2
A(z) = √
PA (h) + εA (z) ,
2π


z −5/2
B(z) = √
PB (h) + εB (z) ,
2π

with |εA (z)| ≤ 0.635/z 5 and |εB (z)| ≤ 2.427/z 5 . Moreover, PB (h) − PA (h)Q4 (h) = h5 R(h)
identically with the strictly positive-coefficient polynomial
R(h) =

39375
27405 2
297675 3
3321
+
h+
h +
h ,
65536 262144
262144
4194304

(10)

and consequently zB(z)/A(z) − Q4 (1/z) ≤ 3.181/z 5 for all z ≥ 20.
ν

(z/2)
1
zx
2 ν−1/2 dx, substituting u =
Proof. From the Poisson integral Iν (z) = √πΓ(ν+1/2)
−1 e (1 − x )
z(1 − x) yields for α ∈ {1/2, 3/2}:
√ Z
Z 2z


2z
u 1/2
u 3/2
2
23/2
−u 1/2
−u 3/2
e
u
1
−
e
u
1
−
A(z) =
du,
B(z)
=
du.
2z
2z
πz 3/2 0
3πz 5/2 0

R

Split at u = z. On [0, z], setting ck = (−1)k αk , the omitted binomial tail has consecutive
term ratio < 1/2, so the degree-4 remainder is bounded by 2|c5 |(u/(2z))5 . Completing the five
retained Gamma moments to ∞ yields PA (h) and PB (h), with normalized error bounded by


4
X
1
2|c5 |Γ(α + 6)
|ck |Γ(α + k + 1, z)
+
Γ(α
+
1,
z)
+
.
5
Γ(α + 1)
(2z)
(2z)k
k=0

"

#

Using Γ(a, z) ≤ e−z z a /(z − a + 1) for z > a − 1 (via u = z + v and (1 +
v/z)a−1 ≤ e(a−1)v/z ), after multiplying by z 5 each incomplete-Gamma term decreases
for z ≥ 20. Outward-rounded 180-bit mpmath.iv evaluation at z = 20 (Suite 7 of
src/exact_verify.py) certifies z 5 |εA (z)| ≤ 0.634032 < 0.635 and z 5 |εB (z)| ≤ 2.426710 <
2.427. The exact polynomial identity PB − PA Q4 = h5 R(h) with (10) is machine-checked in
Lean 4.36.0 (lemma23_polynomial_quotient_identity). Evaluating (R(h) + 2.427 + Q4 (h) ·
0.635)/(PA (h) − 0.635h5 ) over h ∈ [0, 1/20] in 180-bit mpmath.iv yields 3.180431 < 3.181.
Corollary 4.4 (Measure Ratio r(z) = I2 (z)/(zI1 (z)) and Repaired Three-Term Bound). Set
r(z) := I2 (z)/(zI1 (z)) = B(z)/A(z) so that HB (z) = r(z)K/(2β) pointwise. For every z ≥ 20,
r(z) =

1
3
3
− 2 + 3 + η (4) (z),
z 2z
8z

|η (4) (z)| ≤

2.16
5
< 4,
4
z
2z

and at fifth order r(z) = z1 Q4 (1/z) + η (6) (z) with |η (6) (z)| ≤ 3.181/z 6 .
Proof. The fifth-order bound is immediate from Lemma 4.3. For the three-term companion
(3)
1
3
15
from Lemma 4.2, write I0 /I1 = 1+ 2z
+ 8z32 +η3′ . Clearing the denominator 1− 8z
− 128z
≥
2 +ε1
97/100 (at z ≥ 20) yields the exact identity
(3)  ′
(3)
η 3 = ε0 −

3
15
1 − 8z
− 128z
2 + ε1

 (3)

1
1 + 2z
+ 8z32 ε1 +

11

51
45
+
.
256z 3 1024z 4


51
45
825
At z ≥ 20, the exact cubic cross-term is bounded by 256
+ 1024·20
= 4096
≈ 0.201416, so
1
3
restoring the prefactor 1 + 2z + 8z 2 gives

z |η3′ | ≤
3

3
102
84
825
1
+ 3200
· 100
+ 100
+ 4096
1 + 40


97
100

=

5344953
216
5
≈ 2.152446 <
< ,
2483200
100
2

machine-checked in Lean 4.36.0 (cor24_corrected_constant). Since r(z) = z1 (I0 /I1 ) − z22 ,
dividing by z yields |η (4) (z)| ≤ 2.16/z 4 < 5/(2z 4 ).

4.3

Signed-Mass Minoration (m∗ ≥ 1/2)

Because D(s, α) = 2(1 − P − Q) changes sign under the exact involution T (s, α) = (π − s, π − α)
(which satisfies D ◦ T = −D and Kc ◦ T = Ks4 ), lower-bounding ⟨D⟩ requires controlling all
three torus regions: the main square B = [−r, r]2 (r = 6/5), the mirror square B ′ = T (B), and
the rest R = [−π, π]2 \ (B ∪ B ′ ).
Lemma 4.5 (Two-Lobe Sublevel Area Bound for the Saddle Deficit w). Let g(s, α) := P +
Q − 2P Q on [−π, π]2 . Then for every c2 ≥ 1/2 and every v ∈ (0, 1), {w ≤ v} ⊂ {g ≤ v} and
Area[−π,π]2 {g ≤ v} ≤ Ā(v) :=



16πv

3
min √
, 4π v ,

0 < v < 21 ,

1 − 2v




4π 3 v,

1
2 ≤ v < 1.

Moreover, the open disk s2 + α2 ≤ 4 sin2 (3/5) lies strictly inside B = [−6/5, 6/5]2 , satisfies
P + Q ≤ sin2 (3/5), and has area 4π sin2 (3/5) > 4.006; hence for every v ≥ sin2 (3/5),
Area(R ∩ {w ≤ v}) ≤ Ār (v) := Ā(v) − 4.006.
Proof. Since c2 ≥ 1/2, 1/c2 ≤ 2, whence g = P + Q − 2P Q ≤ P + Q − P Q/c2 = w everywhere
and {w ≤ v} ⊂ {g ≤ v}. Under the mirror involution T (s, α) = (π − s, π − α), (P, Q) 7→
(P̃ , Q̃) := (1 − P, 1 − Q) leaves g invariant. Where P + Q ≤ 1, 2P Q ≤ 12 (P + Q)2 ≤ 21 (P + Q),
so g ≥ 12 (P + Q); where P + Q > 1, P̃ + Q̃ < 1, so gp≥ 21 (P̃ + Q̃). Thus {g ≤ v} ⊂ {P + Q ≤
2v} ∪ {P̃ + Q̃ ≤ 2v}. On [0, π]2 , substituting dP = P (1 − P ) ds yields for u ∈ (0, 1):
Area[0,π]2 {P +Q ≤ u} =

ZZ
P +Q≤u

p

dP dQ
1
≤√
1−u
P Q(1 − P )(1 − Q)

ZZ

dP dQ
πu
√
=√
PQ
1−u
P +Q≤u

(using (1 − P )(1 − Q) ≥ 1 − u and the Beta integral Γ( 12 )2 /Γ(2) = π). Multiplying by 4
2
for [−π,
√ π] and by 2 for the two mirror-symmetric lobes with u =2 2v gives Area{g ≤ v} ≤
16πv/ 1 − 2v for v < 1/2. Globally, concavity of sin gives P ≥ (s/π) on [−π, π], so P +Q ≤ 2v
lies in the disk s2 + α2 ≤ 2π 2 v of area 2π 3 v; doubling for the mirror lobe gives Area{g ≤ v} ≤
4π 3 v. Finally, on the disk s2 + α2 ≤ 4 sin2 (3/5) ⊂ B, P + Q ≤ (s2 + α2 )/4 ≤ sin2 (3/5) ≤ v, so
the entire disk lies in B ∩{w ≤ v} (disjoint from R) and its area 4π sin2 (3/5) ≈ 4.00642 > 4.006
subtracts cleanly from Ā(v).
Theorem 4.6 (Certified Signed-Mass Floor). Define the rescaled denominator mass m(β, c) :=
β 3/2 e−4βc ⟨D⟩. For every β ≥ 15 and every t ∈ (0, π − 3/(2β)],

1
m(β, c) ≥ mlow (β, c) := 2 L − G − M − Rmass > ,
2

(11)

where L, G, M, Rmass are the four explicit analytic charges displayed below. In particular, ⟨D⟩ >
0 and m∗ := inf β≥15, t≤π−3/(2β) m(β, c) ≥ 1/2 unconditionally.

12


′ , R, using KD = 2K − 2K(P + Q) on B and |D| ≤ 2
Proof. Splitting the torusR into B, B
R
R
R
on B ′ ∪ R, gives ⟨D⟩ ≥ 2 B K − 2 B K(P + Q) − 2 B ′ K − 2 R K. Multiplying by β 3/2 e−zs
(zs = 4βc) yields (11) with the four explicit charges (setting r = 6/5, pedge := sin2 (3/5),
wmax := 2pedge , cp := 0.2214, flb := 0.6811, CB := 1.089, CM := 1.230, and δ4 := c − s4 =
√
2 sin π−t
4 ):
√
(i) Main mass lower charge L: On B, w ≤ wmax < 0.6377, so z = zs 1 − w ≥ 0.6019zs ≥
√
2
25.5. Applying Lemma 4.2, frozen-prefactor monotonicity at zs , 1 − w ≥ 1 − w2 − w4 ,
w2 ≤ 2(P 2 + Q2 ), P ≤ s2 /4, and exact Gaussian moments gives
√ 


3
2π
3
3 2
−18βc/25
−
.
L := 5/2 1 −
1−e
−
8zs 5zs2
8βc
4c

(ii) Main weighted-mass
upper charge G: Using Lemma 4.2’s global upper
bound K ≤
√
√
2βez /( 2πz 3/2 ), (1−w)−3/4 e−β1 c1 w/10 ≤ CB on [0, wmax ] at β1 c1 = 15/ 2, w ≥ flb (P +Q)
on B, and P ≥ cp s2 on |s| ≤ 6/5, exact Gamma integration gives
β
CB (π/4)
G := √
.
·
3/2
(cp · 1.9 · flb βc)2
4 2π c
(iii) Mirror-box upper charge M : Under the exact chart identity 1 − w = (s4 /c)2 (1 − w′ ) with
w′ = P ′ + Q′ − P ′ Q′ /s24 , the three zones define explicitly

M :=


β
CM π



·
e−4βδ4 ,
√

max
3/2

cp · 1.9 1 − w4s
βs4

2
 4 2π s4
4

4r β e
,





 2 5/2 −4β∆
2 5/2 −4βδ4

4r β

e

far

,

∆far := c −

q

c2 p2edge + s24 ,

s4 ≥ 0.58,
0.40 ≤ s4 < 0.58,
s4 < 0.40,

bounding β e s B ′ K ≤ M (the middle and lower zones use K ≤ βez and R2 ≤
4c2 p2edge + 4s24 on B ′ ).
R
3/2 −z

(iv) Rest-region upper charge Rmass : Outside B ∪ B ′ , w ≥ g ≥ sin2 (3/5) > v0 := 159/500 =
0.318. Using Lemma 4.5 on the grid vk = min(v0 + k/50, 9/10) (k = 0, . . . , 30, stepping
by ∆v = 1/50 with final clamped step 0.002 to V = 9/10) with the decreasing profile
−3/4 e−2βcv , plus the small-z shard {w > 9/10} bounded via K ≤ βez and
φ(v) :=
p(1 − v)
z ≤ zs 1/10, Abel summation gives
"
#
K−1
√
X

β
2 5/2 −(1− 1/10)zs
Rmass := √
φ(v
)
Ā
(v
)
+
φ(v
)
Ā
(v
)
−
Ā
(v
)
+4π
β
e
.
r
r
0
r
1
k
k+1
k
4 2π c3/2
k=1
For fixed t, L increases in β while G, M, Rmass decrease in β, so the infimum lies on βmin (t) =
max(15, 3/(2(π − t))). Suite 3 of src/exact_verify.py independently certifies mlow > 1/2 in
160-bit outward-rounded mpmath.iv across: Segment A (800 exact rational t-boxes at β = 15,
worst lower bound 1.036114075 > 1/2), Segment B (78 exact rational moving-edge boxes on
x = π − t ∈ [1/1000, 1/10], worst lower bound 0.9626386729 > 1/2), and Segment C (deep edge
x ∈ (0, 1/1000], enclosure [2.204424864, 2.21398 . . .] > 1/2).

5

High-β Main-Ratio Floor Q > 19/20, Three-Block Assembly,
and Terminal Relay

5.1

Zero-Float Certification of Q > 19/20 on β ≥ 1000/9

Theorem 5.1 (Certified Main-Ratio Floor Q > 19/20). For every β ≥ β0 = 1000/9 and every
t ∈ (0, π − 3/(2β)],
⟨Φ⟩
19
Q(t, β) =
> .
⟨D⟩
20
13


Proof. Because K(s, α) is symmetric in (s, α), we replace Φ(s, α) = cos 2s + cos α cos s inside
⟨Φ⟩ by its symmetrization
Φsym (P, Q) :=

Φ(s, α) + Φ(α, s)
= 2 − 6(P + Q) + 4(P 2 + Q2 + P Q).
2

Set h := 19/20. Three exact polynomial identities (machine-checked in Lean 4.36.0 as Theorems 15–18) govern Φsym − hD on the three torus blocks:
(i) Main block B: Dropping the nonnegative quadratic form 4(P 2 + Q2 + P Q) ≥ 0 in
phi_sym_minus_hD_main gives
Φsym −

19
1
41
1
41
D=
− (P + Q) + 4(P 2 + Q2 + P Q) ≥
− (P + Q).
20
10 10
10 10

(ii) Mirror block B ′ : In mirror coordinates P ′ = 1 − P, Q′ = 1 − Q ∈ [0, sin2 (3/5)] ⊂ [0, 8/25],
phi_sym_minus_hD_mirror and phi_sym_minus_hD_mirror_pos prove
Φsym (1−P ′ , 1−Q′ )−

19
39 79 ′
7
D(1−P ′ , 1−Q′ ) =
− (P +Q′ )+4(P ′2 +Q′2 +P ′ Q′ ) >
>0
20
10 10
100

′ = 8/25, and
everywhere on [0, 8/25]2 (exact corner value 91/1250 = 0.0728 at P ′ = QRR
′
′
2
0.082389 at P = Q = sin (3/5)). Because K > 0, the entire mirror integral B ′ K(Φsym −
19
20 D) is strictly positive and may be dropped.

(iii) Rest block R: Writing x = 1 − 2P = cos s and y = 1 − 2Q = cos α, Φsym − hD =
x2 + y 2 + xy − 1 − h(x + y). Completing the positive-definite quadratic form in
2
phi_sym_minus_hD_global_square gives Φsym − 19
20 D ≥ −(1 + h /3) = −1561/1200 globally on [−π, π]2 .
Integrating against K and scaling by β 3/2 e−zs yields, using the exact analytic charges
(L, G, Rmass ) of Theorem 4.6 and Lemma 4.5,


β 3/2 e−zs ⟨Φ⟩ −


1
41
1561
19
⟨D⟩ ≥
L−
G−
Rmass .
20
10
10
1200

The right-hand side is strictly increasing in β at fixed t, so its infimum lies on βmin (t) =
max(1000/9, 3/(2(π − t))). Suite 4 of src/exact_verify.py certifies strict positivity in 160bit zero-float mpmath.iv across: Segment A (800 exact rational boxes at β = 1000/9, worst
lower bound 0.018397458 > 0), Segment B (80 exact rational moving-edge boxes on x ∈
[1/1000, 27/2000], worst lower bound 0.017057842 > 0), and Segment C (x ∈ (0, 1/1000],
enclosure [0.13927958, 0.13927959] > 0). Dividing by ⟨D⟩ > 0 (Theorem 4.6) gives Q >
19/20.

5.2

Exact Two-Stage Three-Block Assembly and r0 -Centering

Partition the torus into B, B ′ , R as in Theorem 2.2, set κ := 4β 3 , and define the rescaled block
moment functionals
µ̃h (U ) := β

3/2 −4βc

ZZ

e

Kh,
U

ν̃h (U ) := β

3/2 −4βc

ZZ

e

DHB h.
U

Note that every ratio Xmain , X1 , Xfull , ρ, Cmirror , Crest , d1 /d below is homogeneous of degree zero
in the common positive rescaling β 3/2 e−4βc , while d = µ̃D ([−π, π]2 ) = m(β, c) ≥ 1/2 directly
by Theorem 4.6. Define the twelve rescaled block moments
(a, f, u, w) := (µ̃D , µ̃F , ν̃D , ν̃F )(B),

(b, g, v, x) := (µ̃D , µ̃F , ν̃D , ν̃F )(B ′ ),
14

(e, k, y, z) := (µ̃D , µ̃F , ν̃D , ν̃F )(R),


(a) Certified Signed-Mass Floor (mlow > 1/2)

3.0
2.5
2.0
1.5
1.0
0.5
0.0

(b) Certified  > 19/20 Margin (β ≥ 1000/9)

0.16

mlow(15, t) (Seg A)
mlow(1000/9, t)
Certified floor m * = 1/2

1561
Scaled excess 101 L − 41
G − 1200
R
10

Scaled signed-mass lower bound mlow

3.5

Seg A: β = 1000/9
Seg B: moving edge λ = 3/2
Strict positivity threshold 0

0.14
0.12
0.10
0.08
0.06
0.04
0.02
0.00

0.0

0.5

1.0

1.5

2.0

2.5

Angle t ∈ (0, π − 23β ]

3.0

0.0

0.5

1.0

1.5

Angle t

2.0

2.5

3.0

Figure 2: Independent zero-float 160-bit mpmath.iv 1D certifications on the high-β half-line
(Suites 3 and 4). (a) Signed-mass lower bound mlow (β, t) strictly exceeding the floor m∗ = 1/2
1
1561
across the full window t ∈ (0, π−3/(2β)]. (b) Scaled main-ratio excess 10
L− 41
10 G− 1200 Rmass >
0 at β = 1000/9 and along the moving edge λ = 3/2, proving Q > 19/20 unconditionally.
together with d1 := a + b, d := d1 + e, u1 := u + v, and ρ := −b/a. Set
κ d1 (w + x) − (f + g)(u + v)
X1 :=
,
d21


κ(aw − f u)
Xmain :=
,
a2

and define the exact mirror and rest perturbation functionals
κ
f
κ(u + v) bf
x− v +
−g ,
d1
a
a
d21


κ
f +g
κ(u + v + y) e(f + g)
Crest :=
z−
y +
−k .
d
d1
d2
d1

Cmirror :=


(12)
(13)

Theorem 5.2 (Exact Two-Stage Three-Block Assembly and r0 -Centering). Whenever
a, d1 , d ̸= 0, the following identities hold identically:
X1 =

Xmain
+ Cmirror ,
1−ρ

Xfull =

d1
a
d1
X1 + Crest = Xmain + Cmirror + Crest .
d
d
d

(14)

Moreover, letting P denote the probability measure on B with density KD/µD (B), Xmain admits
the division-free covariance form
Xmain = 4β CovP
3


F HB
,
D ,
D K


and for any centering constant r0 , shifting (w, u) 7→ (w − r0 f, u − r0 a) leaves the numerator
determinant aw − f u identically invariant.
Proof. Clearing denominators, Stage 1 is a2 X1,num = ad1 Xmain,num + Cmir,num and
Stage 2 is d21 Xfull,num = d1 dX1,num + Crest,num ; both polynomial identities and
the r0 -centering invariance a(w − r0 f ) − f (u − r0 a) = aw − f u are machinechecked in Lean 4.36.0 (three_block_stage1_identity, three_block_stage2_identity,
r0_centering_determinant_invariant) and SymPy (Suite 6).

5.3

Certified Far-Mirror, Step-0, and Third-Block Rest Bounds

Proposition 5.3 (Certified Uniform Far-Mirror Scalar Bound, p ≤ 101/200). For every β ≥
β0 = 1000/9 and every t ∈ (0, π) with p = sin(t/4) ≤ p0 := 101/200, the mirror perturbation
satisfies |X1 − Xmain | < 2.95 × 10−32 < 10−30 .
15


Proof. On
the mirror box B ′ , writing
P ′ = 1 − P, Q′ = 1 − Q ∈ [0, pedge ] ⊂ [0, 8/25] gives


R2 = 4 p2 (1 − P ′ − Q′ ) + P ′ Q′ . Lean 4.36.0 (far_mirror_R_sq_uniform_bound) proves
unconditionally that for every p ∈ [0, p0 ] (including all p < 0.40) and every (P ′ , Q′ ) ∈ [0, 8/25]2 ,
p2 (1 − P ′ − Q′ ) + P ′ Q′ ≤ p20 ,
Simultaneously, c =

p

1 − p2 ≥

whence R ≤ 2p0 uniformly on B ′ .

q

1 − p20 > p0 + 7/20 (since (p0 + 7/20)2 < 1 − p20 ,
q

far_mirror_gap_and_decay_rate). Therefore z − zs = 2β(R − 2c) ≤ −4β( 1 − p20 − p0 ) <
−4(7/20)β = −(7/5)β uniformly on B ′ for every p ∈ (0, p0 ], yielding uniform exponential suppression ϵ := e−(7/5)β on every rescaled mirror moment (b, g, v, x). Using K ≤ βez , HB ≤ 81 ez ,
|D| ≤ 2, |F | ≤ 12, and Area(B), Area(B ′ ) ≤ 4π 2 < 40, the crude rescaled moment bounds
|a|, |b/ϵ| ≤ 160β 5/2 , |f |, |g/ϵ| ≤ 480β 5/2 , u, v/ϵ ≤ 40β 3/2 , |w|, |x/ϵ| ≤ 120β 3/2 , and the denominator floors d1 ≥ 49/100 and a = d1 − b > d1 ≥ 49/100 (since D = 2(1 − P − Q) =
−2(1 − P ′ − Q′ ) < 0 on B ′ gives b = µ̃D (B ′ ) < 0, while d1 ≥ 49/100 by Theorem 4.6 and
Proposition 5.5) give |X1 − Xmain | ≤ Cfar β 12 e−(7/5)β , where the exact rational assembled coefficient is
2304000000000001275989841
Cfar =
≈ 2.04629 × 1011 < 3 × 1011
11259376953125
(far_mirror_gap_and_decay_rate). Since 12/β0 < 4(7/20) = 7/5, the upper bound
β 12 e−(7/5)β is strictly decreasing on β ≥ β0 . Outward-rounded 180-bit mpmath.iv evaluation at β0 = 1000/9 (Suite 5 of src/exact_verify.py) certifies 3 × 1011 β012 e−(7/5)β0 ≤
2.9464002 × 10−32 < 10−30 .
Lemma 5.4 (Certified Step-0 Ratio Bound and u1 Ceiling). For every β ≥ β0 = 1000/9 and
every t ∈ (0, π − 3/(2β)]:
µ̃F ([−π, π]2 )
29.4
≤
+ 36 e−2βδ4
2
µ̃D ([−π, π] )
βc

0 ≤ u1 = ν̃D (B ∪ B ′ ) ≤ 2π 2 β 3/2 < 20 β 3/2 .

and

Proof. By symmetry of K in (s, α), B KP = 12 B K(P + Q), while |F | ≤ 12P globally
and P ≤ 1 on B ′ ∪ R. Hence |µ̃F ([−π, π]2 )| ≤ 12( 12 G + M + Rmass ), while µ̃D ([−π, π]2 ) ≥
mlow (β, c) > 1/2 by Theorem 4.6. To propagate the bound from the lower boundary βmin (t) =
max(β0 , 3/(2(π − t))) to all β ≥ βmin (t) without mixing decay rates, we certify the polynomial
and mirror components separately. Recall that mlow (β, c) increases with β, βc G(β, c) is independent of β, and βc Rmass (β, c) decreases with β. On s4 ≥ 0.40, M carries the exponential
factor e−4βδ4 , so both βc (6G + 12Rmass )/mlow and e2βδ4 (12M )/mlow are strictly decreasing in
β; on s4 < 0.40, M = 4r2 β 5/2 e−4β∆far (∆far > 0.4211), so βc (6G + 12M + 12Rmass )/mlow
is strictly decreasing for β ≥ β0 . Suite 5 of src/exact_verify.py certifies in 180-bit
mpmath.iv that these monotone quantities stay strictly below 29.4 and 36, respectively,
across 400 exact rational boxes at β = β0 , 60 moving-edge boxes on x ∈ [1/1000, 27/2000],
and Segment C √
(x ∈ (0, 1/1000], where βc G is x-independent and e2βδ4 M carries the uni3
2
form factor e− 4 2(1−x /96) ). Adding the two separated inequalities proves the displayed
bound for every β ≥ β0 and every t ∈ (0, π − 3/(2β)]. For u1 , the positive power series
P
P
(z/2)2k
z 2k
≤ 81 k≥0 (2k)!
≤ 81 ez ≤ 18 ezs (since z ≤ zs globally),
HB (z) = I2 (z)/z 2 = k≥0 4k!(k+2)!
RR

RR

together with D2 ≤ 4 and Area(B ∪ B ′ ) ≤ (2π)2 , gives u1 = β 3/2 e−zs
4 · 81 · 4π 2 β 3/2 = 2π 2 β 3/2 < 20β 3/2 .

2
B∪B ′ D HB

RR

≤

Proposition 5.5 (Certified Third-Block Rest Perturbation Bound). For every β ≥ β0 =
1000/9 and every t ∈ (0, π − 3/(2β)],
0<

d1
< 1 + 10−15
d

and

|Crest | < 4.49 × 10−6 <

16

1
.
100000


√
Proof. Since c = cos(t/4) > 1/ 2 > c0 := 7/10, the rest-mass majorant Lrest (β, c) :=
Rmass (β, c) of Theorem 4.6 satisfies |e| ≤ 2Lrest , |k| ≤ 12Lrest , |y| ≤ Lrest /(2β), and
|z| ≤ 3Lrest /β (using |D| ≤ 2, |F | ≤ 12, and termwise series comparison HB (z) = I2 (z)/z 2 =
P
(z/2)2k
(z/2)2k
1P
1 I1 (z)
= K(z)
k≥0 4k!(k+2)! ≤ 4
k≥0 2k!(k+1)! = 4 z
8β for all z > 0 (since k + 2 ≥ 2). Thus
K
K
K
D2 HB ≤ 4 · 8β
= 2β
and |DF |HB ≤ 24 · 8β
= 3K
β , giving |y| ≤ Lrest /(2β) and |z| ≤ 3Lrest /β
9/2
unconditionally). Multiplying Lrest by β
yields Abel-layer terms of polynomial power
11/2 decaying at rate ≥ 2c0 v0 and a shard of power 7 decaying at rate ≥ 83 c0 (using
1/10 < 1/9). Lean 4.36.0 (rest_block_monotonicity_rates) verifies (11/2)/β0 < 2c0 v0
and 7/β0 < (8/3)c0 , so β 9/2 Lrest is strictly decreasing for β ≥ β0 and attains its supremum at
(β0 , c0 ). Suite 5 evaluates the Abel-layer majorant at (β0 , c0 ) in 180-bit mpmath.iv, certifying
Lrest ≤ 2.157792 × 10−19 < 10−18 . Since d ≥ 1/2 (Theorem 4.6), d1 ≥ 1/2 − 2Lrest > 49/100
and d1 /d ≤ (1 − 4Lrest )−1 < 1 + 8.6312 × 10−19 < 1 + 10−15 . Using Lemma 5.4 (with
βδ4 ≥ β(π − t)/π ≥ 3/(2π) so e−2βδ4 ≤ e−3/π and u1 ≤ 20β 3/2 ) inside (13) yields
|Crest | ≤ 4.488917 × 10−6 < 1/100000.

Proof of Theorem 2.2. Parts (a), (b), and (c) are Theorems 4.6, 5.1 and Propositions 5.5, 5.3.
For part (d), on the near lane p ≥ 101/200, Theorem 5.2 yields
Q + Xfull = Q +

d1 /d
d1
Xmain +
Cmirror + Crest .
1−ρ
d

Under Q > 19/20, Xmain ≥ −1/20, 0 ≤ ρ < 7/200, Cmirror > −43/50, Crest >
−1/100000, and 0 < d1 /d < 1 + 10−15 , Lean 4.36.0 (near_relay_exact_rational_margin
and near_relay_propagation) proves unconditionally that
Q + Xfull >

19 1 + 10−15 1
43
1
368403499999991201
−
·
− (1 + 10−15 ) ·
−
=
> 0.
20 1 − 7/200 20
50 100000
9650000000000000000

1
− 10−30 , and multiplying by
On the far lane p ≤ 101/200, X1 ≥ Xmain − |X1 − Xmain | > − 20
d1
−15
0 < d1 /d < 1 + 10
(Proposition 5.5) in Xfull = d X1 + Crest gives

Q + Xfull >

 1
19
1
899
− 1 + 10−15
+ 10−30 −
>
>0
20
20
100000
1000


(far_relay_exact_rational_margin in Lean 4.36.0).
Lemma 4.1 yields E ′ (t, β) < 0.

6

Since − 12 sin(t/2) < 0 on (0, π),

The π-Endpoint Package and Five-Family Normalization

Near t = π, set d := π − t, x := d/2, y := x2 , and λ := βd = 2βx. Because sin(m(π − d)) =
(−1)m−1 sin(md), the Taylor expansion of FA (π − d) at d = 0 has linear coefficient
A1 =

X

(−1)m−1 mam =

m≥1

X

2
2
2 2
(−1)m−1 m(m − 1)Im−1
Im
+ m(m + 1)Im
Im+1 = 0


m≥1

by exact telescoping. Hence FA (π − d) = c3 (β) d3 + O(d5 ) with the exact alternating-telescoped
cubic coefficient
1 X
1 X
c3 (β) := −
(−1)m−1 m3 am =
(−1)m−1 (2m + 1)m(m + 1) Im (β)2 Im+1 (β)2 . (15)
6 m≥1
6 m≥1
Lemma 6.1 (Exact Integral Form of c3 (β) and Five-Family Scale-Free Normalization). (a)
Writing f (x) := I1 (x)/2, y(u) := 2β sin u, and z(u) := 2β cos u, Parseval/Neumann integration
and exact parity yield
c3 (β) =

1
6π

Z π/2
0

J(u, β) du,

J(u, β) := −z 2 f ′ (y)f ′ (z) + zy 2 f ′ (y)f ′′ (z) + yf (y)f ′ (z).
17


(b) Set hn := In (β)In+1 (β), pm := Im (β)2 , and define the odd and even shifted correlation
functions
2
S(x) :=
(−1)n h2n sin((2n + 1)x) =
π
n≥0
X

Rev (d) :=

Z π
0

X

g( π2 − u)g(u − x) du

(g(u) := 21 I1 (2β cos u)),

(−1)m p2m cos(md),

m≥1

together with the smooth functions U (y), V (y) and entire elementary functions s(y), j(y) defined
by S(x) = xU (x2 ), Rev (2x) = V (x2 ), s(y) := sin(x)/x, and j(y) := (sin x − x cos x)/x3
(with removable values at y = 0). Then FA (π − 2x) = x3 a(y) and FB (π√− 2x) = xb(y)
where a(y) := j(y)U (y) + 2s(y)Uy (y) and b(y) := Vy (y). Defining ρ := e−2 2β and the five
exponentially normalized families
b0 = ρβ 1/2 U,
U

b1 = ρβ −3/2 Uy ,
U

b2 = ρβ −7/2 Uyy ,
U

b0 = ρβ −1/2 b,
B

b1 = ρβ −5/2 by ,
B
2

b0 + λ (A
b0 +2sU
b1 , A
b1 = jy δ 4 U
b0 +(j +2sy )δ 2 U
b1 +2sU
b2 , and Pb = A
b0 B
b0 −
b1 B
and setting Ab0 = jδ 2 U
4
b1 ), all exponential and polynomial β-factors cancel identically:
Ab0 B

−

Et
Pb
=
.
b2
λ
4B
0

(16)

2
Moreover,
√ on the δ = 0 candidate face, the limiting ratio H0 (λ) = (sinh z cosh z−z)/(2λ sinh z)
(z = λ/ 2) is strictly decreasing on (0, ∞) because its derivative numerator has Taylor coefficients 8n2 − 6n − (9n − 1)/4 ≤ 0 for all n ≥ 1 (strictly negative for n ≥ 3).
2 I2
Proof. Part (a) follows by applying the Neumann product identity to Im
m+1 and exploiting
u 7→ π/2 − u symmetry. In part (b), direct summation yields FA (π − d) = sin(d/2)S ′ (d/2) −
′ (d) = xV (x2 ) = xb(y); differentiating
cos(d/2)S(d/2) = x3 (jU + 2sUy ) and FB (π − d) = Rev
y
E = x2 a(y)/(2b(y)) with respect to x and using Et = −Ex /2 gives −Et /λ = 4δ (ab + y(ay b −
aby ))/b2 . Substituting y = λ2 δ 2 /4 gives Ab0 = ρβ −3/2 a, Ab1 = ρβ −7/2 ay , and Pb = ρ2 β −2 P
(five_family_scale_cancellation in Lean 4.36.0). The universal inequality 4(8n2 −6n)+1 ≤
9n for all n ≥ 1 is proved by induction in Lean 4.36.0 (delta0_H0_coeff_nonpos).

Proposition 6.2 (Unconditional Half-Line Positivity of c3 (β) for β ≥ 125). For every β ≥ 125,
c3 (β) > 0. In addition, outward-rounded zero-float mpmath.iv evaluation of (15) certifies
c3 (β) > 0 at β ∈ {1, 5, 20, 40}.
Remark 6.3 (Scope of c3 (β) > 0). Proposition 6.2 proves the strict positivity of the leading cubic
coefficient of FA (π − d) at t = π. Passing to E ′ (t, β) < 0 on the moving-edge strip 0 < λ ≤ 3
uses the cancellation-free five-family quotient (16) directly, whose G5 archive validators certify
b0 > 0 (encoding −F ′ (π) > 0) and Pb > 0.
both B
B
Proof of Proposition 6.2. Setting ℓ(x) := f ′ (x)/f (x) = I1′ (x)/I1 (x) = I0 (x)/I1 (x) − 1/x and
applying the modified Bessel ODE z 2 f ′′ (z)+zf ′ (z)−(z 2 +1)f (z) = 0 together with y 2 +z 2 = 4β 2
yields
J(u, β)
= 8 sin2 u cos u ℓ(y) + β −2
f (y)f (z)β 3

2 sin2 u
ℓ(y) + 2 sin u ℓ(z) − 4β −1 ℓ(y)ℓ(z).
cos u
!

For every x > 0, I1 (x) < I0 (x)
√ implies I0 (x)/I1 (x) > 1, while Lemma 4.2 (or the Amos lower
bound I1 (x)/I0 (x) > x/(1+ 1 + x2 ) > x/(x+2) from [1, 8]) gives I0 (x)/I1 (x) < 1+2/x; hence
1−1/x < ℓ(x) < 1+1/x. On [π/8, 3π/8], β ≥ 125 implies y, z > 250· 83 = 375/4, so 1−4/375 >
97/100 and 1 + 4/375 < 51/50, proving 97/100 < ℓ(y), ℓ(z) < 51/50. Since sin u, cos u > 3/8,
18


97
4
51 2
3
the normalized integrand exceeds 27
64 · 100 − 125 · ( 50 ) > 8 (c3_halfline_rational_margins
√
in Lean 4.36.0). Integrating
over I = [3π/16, 5π/16] with Lemma 4.2, 2 > 707/500, and
R
3
2 2 277β/100 , while on X = [0, π/8] ∪ [3π/8, π/2]
cos(π/16) > 49/50 gives I J du > 1024
( 622
625 ) β e
R
3 131β/50 . Using π <
the bound f, f ′ , f ′′ ≤ ex /2 and sin u+cos u < 131/100 give X |J| du < 7π
8 β e
22/7, the exterior-to-inner ratio is < 948βe−3β/20 , which decreases for β ≥ 125 and is < 1 at β =
125 because e75/4 > e18 > 187 /7! > 948 · 125 (c3_halfline_rational_margins). The positive
values at β ∈ {1, 5, 20, 40} are independently certified by Suite 8 of src/exact_verify.py.

(a) Strict Monotonicity of E(t, β) Across β

3.5

Rescaled fifth-order remainder z5|ε|

Ratio E(t, β) = FA/(2FB)

1.0
0.8
0.6
0.4
Limit cos(t/2) (β → ∞)

0.2

E(t, β = 1)
E(t, β = 5)
E(t, β = 20)

0.0
0

π/4

π/2
Angle t (0, π)

∈

3π/4

3.0
2.5

z 5|zB/A

− Q4|

z 5|εB(z)|

2.0

z 5|εA(z)|

Certified ceiling 3.181
Certified ceiling 2.427
Certified ceiling 0.635

1.5
1.0
0.5
0.0 1
2 × 10

π

(b) Convergent O(z−5) Bessel Companion Bounds

3 × 101 4 × 101

6 × 101

102

Scaled Bessel argument z ≥ 20 (log scale)

2 × 102

Figure 3: (a) Exact ratio profiles E(t, β) = FA /(2FB ) for β ∈ {1, 5, 20} compared against the
β → ∞ limit cos(t/2), illustrating strict global monotonicity on (0, π). (b) Rescaled fifthorder remainder envelopes z 5 |εA (z)|, z 5 |εB (z)|, and z 5 |zB(z)/A(z) − Q4 (1/z)| on z ∈ [20, 200]
compared against the certified Lemma 4.3 ceilings 0.635, 2.427, and 3.181.

7

Formalization Boundary, Zero-Float Verification, and Certificate Ledger

All standalone artifacts for this v2 revision (Lean 4.36.0 sources, AST zero-float verifier, 10-test
pytest suite, figure scripts, and manuscript source) are publicly archived under the MIT license
at
https://github.com/lluiseriksson/global-ratio-monotonicity-von-mises-v2
and verified automatically by GitHub Actions CI on both main and release tag v1.0.2.

7.1

Explicit Formalization Boundary

To avoid any overstatement of what the Lean 4 kernel verifies, we state the exact boundary
cleanly:
• Checked by the Lean 4.36.0 kernel (lean/GlobalRatioMonotonicity.lean, zero
Mathlib, Init.Grind + Rat/Nat only, 34 audited theorems in Appendix A): Riccati–Amos
calibration; weighted Turán polynomial factorization and strict positivity; Wronskian pair
antisymmetrization; exact T12 , T13 , T24 identities; small-β rational closure bound; singleBessel R2 deficit, R2 ≤ 4c2 , fluctuation factorization F = N − CD, |F | ≤ 12P , and
2
ϕmin ≥ −9/8; exact S-free algebra; Φsym − 19
20 D main, mirror (> 7/100 on [0, 8/25] ),
and global-square identities; two-stage three-block assembly and r0 -centering determinant
invariance; exact near-lane and far-lane rational relay margins and general monotonic propagation; uniform far-mirror R2 ≤ 4p20 bound across all p ∈ [0, 101/200], gap/decay rate,
19


and assembled denominator-safe coefficient < 3 × 1011 ; rest-block monotonicity rates; exact
Lemma 4.3 polynomial quotient PB − PA Q4 = h5 R(h) and repaired Corollary 4.4 constant
(with exact 825/4096 cross-term); five-family scale cancellation, 4(8n2 − 6n) + 1 ≤ 9n , and
c3 (β) > 0 rational margins; and complete zero-gap seam coverage over β ∈ (0, ∞) and
λ ∈ (0, ∞).
• Proved in prose (outside the zero-Mathlib kernel): real analyticity and termwise
differentiation of Bessel series, Haar circle-convolution layer-cake representation, Riccati
ODE barrier comparison, Neumann addition theorem, Poisson/Gamma integral identities,
two-lobe area lemma, and monotonicity in β of transcendental charges (L, G, M, Rmass ).
• Certified in standalone zero-float mpmath.iv (src/exact_verify.py): all 1D continuous sweeps (mlow > 1/2 on 879 boxes; Q > 19/20 on 881 boxes; component-wise Step-0
ratio bound on 461 boxes including Segment C), scalar endpoint evaluations (uniform farmirror < 2.95 × 10−32 , rest block |Crest | < 4.49 × 10−6 , 2π 2 < 20, Lemma 4.3 constants
0.634032, 2.426710, 3.180431), c3 (β) > 0 at β ∈ {1, 5, 20, 40}, and the 12-point direct Besselseries global stress grid.
• Imported from companion programme Arb 0.9.0 archives (not re-executed in
standalone CI): the ten 2D multi-hour finite-box covers listed completely in Table 4.

7.2

Standalone Zero-Float Suite Results and Stress Grid

Running the standalone reproduction pipeline on Lean 4.36.0 and Python 3.12:
cd lean && lean -DwarningAsError=true -o GlobalRatioMonotonicity.olean \
GlobalRatioMonotonicity.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
python src/ast_zero_float_audit.py && python src/exact_verify.py && pytest -W error -v
produces zero Lean warnings, 34/34 axiom-clean theorems, zero AST float violations, and 10/10
passing pytest tests. Table 2 summarizes all eight verification suites, and Table 3 reports the
12-point outward-rounded direct Bessel-series stress grid spanning all seven β-regimes.
Table 2:
Summary
src/exact_verify.py.

of

the

eight

AST-audited

zero-float

verification

suites

Suite

Target verified

Certified output

Suite 1
Suite 2
Suite 3
Suite 4
Suite 5
Suite 6
Suite 7
Suite 8

Turán (ϕm+1 > ϕm ), T12 , T13 , T24 , small-β
Saddle deficit, F = N − CD, mirror/global Φsym
Signed-mass floor mlow > 1/2 (β ≥ 15)
Main-ratio floor Q > 19/20 (β ≥ 1000/9)
Uniform far-mirror, Step-0 (461 boxes), rest block
Three-block Stage 1–2, r0 -centering, relay margins
Lemma 4.3 O(z −5 ) & Cor. 4.4 (825/4096)
c3 (β) > 0 (β ≥ 125 & {1, 5, 20, 40}) + 12-pt grid

Margin 255999673/256000000 > 0.999998
Corner 91/1250 = 0.0728 > 7/100; loss 1561/1200
800+78+1 boxes; worst lower 0.962638 > 1/2
800+80+1 boxes; worst lower 0.017057 > 0
Far ≤ 2.9464 × 10−32 ; |Crest | ≤ 4.4889 × 10−6
368403499999991201
899
Near 9650000000000000000
; Far > 1000
0.634032, 2.426710, 3.180431; Cor. 4.4: 2.15245
All 4 c3 > 0; all 12 points FB > 0, E ′ < 0

in

Table 3: Suite 8 independent outward-rounded direct Bessel-series stress grid across all seven
β-regimes (all points certified FB (t, β) > 0 and W (t, β) < 0 at 200–790 bit precision).
β

t

Certified E ′ (t, β)

β

t

Certified E ′ (t, β)

1/20
1/20
1
3
3
6

1/2
5/2
3/2
1/2
5/2
3/2

−7.4894625 × 10−5
−9.3491797 × 10−5
−0.056991827
−0.096792835
−0.20533113
−0.30242169

15
20
20
50
1000/9
1000/9

3/2
1/2
5/2
3/2
1/2
3/2

−0.32524415
−0.11982368
−0.45439040
−0.33611286
−0.12299942
−0.33869801

20


7.3

Complete Imported 2D Arb 0.9.0 Certificate Ledger

Table 4 records all ten imported SHA-256-locked multi-hour Arb 0.9.0 production and byteidentical replay certificates from the companion programme that supply the 2D finite-box inputs
to Theorem 2.1(iii) and the weak-main/near-mirror premises of Theorem 2.2(d). Every row
corresponds 1:1 to Table 1 and carries the SHA-256 prefix of its archived script or production
transcript.
Table 4: Complete ledger of all ten imported 2D Arb 0.9.0 finite-box archive certificates (companion programme provenance with full 64-character SHA-256 digests; not re-executed inside
the standalone zero-float CI).
Regime / Premise

Partition / Audit

Full 64-char SHA-256 Digest (Script or Production Transcript)

3 ]
Compact bulk: [3, 6] × [0.6, π − 2β

Adaptive series (Arb 0.9.0)

370ae701548344aa173603774b8c9fb260eb085bc352032418f28c089ac6efa8

90 β-, 3,222 t-boxes (130b)

f69cfaadd311218a749039a64ad4ae3a68e4bd3e0527be5ac75744955f97b9aa

89 β-, 4,736 t-boxes (130b)
170 norm. + 883 reg. (140b)
Endpoint quotient + splice

f69cfaadd311218a749039a64ad4ae3a68e4bd3e0527be5ac75744955f97b9aa
1ea85d53518f71dd4a1986e91b8b3c8df56fa9eaad01b462be2c5862019d6ddc
7a00430e81b149ceaf02f79b399c67e61c3b66aa1beb00c22b809df4c763894e

3 adjacent t-zones (W J )
375 + 600 cells (replay)
δ ∈ [0, 1/125]
225 + 450 cells (replay)
λ ∈ [2, 3]
576 rows, t ∈ [0, 21/10]
576 rows, t ∈ [21/10, π]
Arb + byte-exact replay
Arb + byte-exact replay

08703e338e71ebeb9c9be47796ec659d87edeccf3aeef9376519d2db333625a7
d5d3f713c57517aee23405f0bcb11322dd925e5a339d8298f42dfd2c9fecf71a
6865b020e480bbe21b7a5a0e111c96e2ae51ac19cb88f39a3eb2c4e78581e553
3ff5be74d8acc56e86513f6a33ef6f4147b843623c48e3dbb162d8b59c4a52ed
c5b71099865c9835c08ff78ea5549d5a976ddac28efc6c4452a646c704984299
c093bf9be0bb9cd4ff45bd280772554cfb511e060faf3720a9dab6689786b734
4a032dc53e758e7332e208786e0e7aa84279232cc408f8fdda799b27f1c7b863
8968a0f5ac113cacda586cae59b75527d8d4035e4d54272d8ca3630edecc56eb
fef7275dd58e3c7497b956e739083049706f455197a40f69a7931089084ceb93

3 ]
Compact bulk: [6, 15] × [0.6, π − 2β

3 ]
Compact ext.: [15, 20] × [0.6, π − 2β
Compact left edge: [3, 20] × (0, 0.6]
3 , π)
Compact right edge: [3, 20] × [π − 2β

Finite Wronskian: [20, 1000
] × (0, π)
9
3 ]): finite / half-line
G5 lane 1 (λ ∈ (0, 2
(G5 lane 1 half-line validator)
3 , 2]) / lane 3 ([2, 3])
G5 lane 2 (λ ∈ [ 2
(G5 lane 3 ratio-side4 validator)
1 (near rect.)
Weak-main Xmain > − 20
1 (far rect.)
Weak-main Xmain > − 20
Near relay (p ≥ 101
; ρ, Cmirror )
200
Far relay (p ≤ 101
)
200

7.4

Summary of v2 Repairs and Audit Trail

Relative to archived v1 (ARR-2026-3CEWH763KG84B8TM v1), this major v2 upgrade resolves six
concrete mathematical and engineering issues: (1) corrects the degree-3 quotient remainder
1
polynomial R(h) in Lemma 4.3 (caught by Lean 4.36.0); (2) restores the omitted (1 + 2z
+
3
) prefactor and exact 825/4096 cross-term in Corollary 4.4, yielding 5344953/2483200 ≈
8z 2
2.15245 < 2.16 < 5/2 with self-contained Lemma 4.2; (3) replaces v1’s misquoted Ruiz-Antolín–
Segura citation with the self-contained five-line Riccati barrier proof (Lemma 3.2) and repairs
Theorem 3.1 Proof 2 with exact 1/(2π) Haar normalization, witness a = b = π/2, and uniformLipschitz dominated convergence; (4) makes the uniform far-mirror bound valid for all p ∈
(0, 101/200] (including p < 0.40) via Lean Theorem 34 (far_mirror_R_sq_uniform_bound)
and self-contained Step-0 certification (Lemma 5.4); (5) removes all superseded v1 detours
(retired e4 route, double-normalized sharp K2 target, conditional (Htail ) lemma, and dormant
square-root guard), replacing them with Theorem 2.2 and an explicit certificate boundary;
and (6) replaces all legacy external links with canonical airr.science citations, upgrades
the formalization to 34 standalone zero-Mathlib Lean 4.36.0 theorems, and independently recertifies all 1D/scalar high-β bounds in AST-audited zero-float mpmath.iv.

A

Verbatim Standalone Lean 4.36.0 Definitions and 34 Audited
Theorem Signatures

The complete file lean/GlobalRatioMonotonicity.lean compiles cleanly under
leanprover/lean4:v4.36.0 with -DwarningAsError=true and zero external imports.
Running lean/AuditAxioms.lean confirms that every one of the 34 theorems below depends strictly on [propext, Classical.choice, Quot.sound] with zero sorryAx, zero
Lean.ofReduceBool, and zero Lean.trustCompiler.
All helper definitions and local
let-bindings are printed verbatim below.
-- Helper definitions
def deltaExpanded (m u v c : Rat) : Rat :=

21


let lhs := (m + 1) * ((m - 1) * (u + 2 * m * c) * (u + 2 * m * c) + (m + 1) * u * u)
let rhs := m * (m * v * v + (m + 2) * (v - 2 * (m + 1) * c) * (v - 2 * (m + 1) * c))
rhs - lhs
def deltaFactored (m u v c : Rat) : Rat :=
2 * m * (m + 1) * (((u + v) - 3 * c) * ((v - u) - (2 * m + 1) * c) + (2 * m + 1) * c * c)
def phiSym (P Q : Rat) : Rat := 2 - 6 * (P + Q) + 4 * (P * P + Q * Q + P * Q)
def dPoly (P Q : Rat) : Rat := 2 * (1 - P - Q)
-- Section 1: Riccati-Amos Barrier, Weighted Turan, Wronskian, Small-beta (Theorems 1-8)
theorem riccati_amos_calibration {U a x : Rat} (hU : U ̸=0) (hx : x ̸=0)
(hquad : x * U * U + 2 * a * U - x = 0) : U−1 - U = 2 * a / x
theorem weighted_turan_factorization (m u v c : Rat) :
deltaExpanded m u v c = deltaFactored m u v c
theorem weighted_turan_pos {m u v c : Rat} (hm : 1 ≤m) (hc : 0 < c)
(hS : 3 * c < u + v) (hP : (2 * m + 1) * c < v - u) : 0 < deltaExpanded m u v c
theorem wronskian_pair_antisym (am an bm bn Gmn : Rat) :
2 * (am * bn * Gmn + an * bm * (-Gmn)) = (am * bn - an * bm) * (2 * Gmn)
theorem T12_identity (s : Rat) : 3 * s - (3 * s - 4 * s * s * s) = 4 * s * s * s
theorem T13_identity (s c : Rat) (hpyth : s * s + c * c = 1) :
4 * (2 * s * c) - 2 * (4 * s * c * (2 * c * c - 1)) = 16 * s * s * s * c
theorem T24_identity (s c : Rat) :
6 * (2 * s * c) - 2 * (3 * (2 * s * c) - 4 * (2 * s * c) * (2 * s * c) * (2 * s * c)) =
64 * s * s * s * c * c * c
theorem small_beta_closure_bound {k : Rat} (hk0 : 0 < k) (hk : k ≤1 / 40) :
0 < (1 - (1 : Rat) / 1000000) - (71 / 100 : Rat) * (k * k * k * k)
-- Section 2: Single-Bessel Reduction, Fluctuation, S-Free Identity (Theorems 9-14)
theorem single_bessel_R_sq_deficit (c P Q : Rat) :
4 * c * c - 4 * (c * c * (1 - P - Q) + P * Q) = 4 * c * c * P + 4 * (c * c - P) * Q
theorem R_sq_le_four_c_sq {c2 P Q : Rat} (hc2 : 1 / 2 ≤c2)
(hP0 : 0 ≤P) (hP1 : P ≤1) (hQ0 : 0 ≤Q) (hQ1 : Q ≤1) :
4 * (c2 * (1 - P - Q) + P * Q) ≤4 * c2
theorem fluctuation_F_factorization (C P Q : Rat) :
let cs := 1 - 2 * P; let ca := 1 - 2 * Q
let c2s := 1 - 8 * P + 8 * P * P; let s2s := 4 * P * (1 - P)
let N := C * c2s + ca * (C * cs - s2s); let D := cs + ca
N - C * D = -4 * P * (2 * C + 1 - 2 * C * P - C * Q + 2 * P * Q - P - 2 * Q)
theorem fluctuation_F_bracket_bound {C P Q : Rat} (hC1 : -1 ≤C) (hC2 : C ≤1)
(hP0 : 0 ≤P) (hP1 : P ≤1) (hQ0 : 0 ≤Q) (hQ1 : Q ≤1) :
(-3 : Rat) ≤(2 * C + 1 - 2 * C * P - C * Q + 2 * P * Q - P - 2 * Q) ∧
(2 * C + 1 - 2 * C * P - C * Q + 2 * P * Q - P - 2 * Q) ≤3
theorem phi_min_exact (u : Rat) : -9 / 8 ≤2 * u * u - u - 1
theorem s_free_relative_algebra (S beta mD mN mPhi JN JD : Rat) :
let Eprime_num := (-S / 2) * (mD * mPhi + 8 * beta * beta * beta * (mD * JN - mN * JD))
let Q_num := mD * mPhi
let Xfull_num := 8 * beta * beta * beta * (mD * JN - mN * JD)
Eprime_num = (-S / 2) * (Q_num + Xfull_num)
-- Section 3: Analytic Q > 19/20 Reduction Identities (Theorems 15-18)
theorem phi_sym_minus_hD_main (P Q : Rat) :
phiSym P Q - (19 / 20 : Rat) * dPoly P Q =
1 / 10 - (41 / 10 : Rat) * (P + Q) + 4 * (P * P + Q * Q + P * Q)
theorem phi_sym_minus_hD_mirror (Pp Qp : Rat) :
phiSym (1 - Pp) (1 - Qp) - (19 / 20 : Rat) * dPoly (1 - Pp) (1 - Qp) =
39 / 10 - (79 / 10 : Rat) * (Pp + Qp) + 4 * (Pp * Pp + Qp * Qp + Pp * Qp)
theorem phi_sym_minus_hD_mirror_pos {Pp Qp : Rat}
(hP0 : 0 ≤Pp) (hP1 : Pp ≤8 / 25) (hQ0 : 0 ≤Qp) (hQ1 : Qp ≤8 / 25) :
7 / 100 < phiSym (1 - Pp) (1 - Qp) - (19 / 20 : Rat) * dPoly (1 - Pp) (1 - Qp)
theorem phi_sym_minus_hD_global_square (x y h : Rat) :
-(1 + h * h / 3) ≤x * x + y * y + x * y - 1 - h * (x + y)
-- Section 4: Three-Block Assembly and Terminal Relay Margins (Theorems 19-26, 34)
theorem three_block_stage1_identity (kap a b f g u v w x : Rat) :
let d1 := a + b; let Xmain_num := kap * (a * w - f * u)
let Cmir_num := kap * (a * d1 * (a * x - f * v) + a * (u + v) * (b * f - a * g))
let X1_num := kap * (d1 * (w + x) - (f + g) * (u + v))
a * a * X1_num = a * d1 * Xmain_num + Cmir_num
theorem three_block_stage2_identity (kap a b e f g k u v y w x z : Rat) :
let d1 := a + b; let d := d1 + e
let X1_num := kap * (d1 * (w + x) - (f + g) * (u + v))
let Crest_num := kap * (d1 * d * (d1 * z - (f + g) * y) + d1 * (u + v + y) * (e * (f + g) - d1 * k))
let Xfull_num := kap * (d * (w + x + z) - (f + g + k) * (u + v + y))
d1 * d1 * Xfull_num = d1 * d * X1_num + Crest_num
theorem r0_centering_determinant_invariant (kd kf hdd hdf r0 : Rat) :

22


kd * (hdf - r0 * kf) - kf * (hdd - r0 * kd) = kd * hdf - kf * hdd
theorem near_relay_exact_rational_margin :
let qLo : Rat := 19 / 20; let mainBudget : Rat := 1 / 20; let rhoHi : Rat := 7 / 200
let mirHi : Rat := 43 / 50; let restHi : Rat := 1 / 100000
let d1dHi : Rat := 1 + (1 : Rat) / 1000000000000000
qLo - (d1dHi / (1 - rhoHi)) * mainBudget - d1dHi * mirHi - restHi =
368403499999991201 / 9650000000000000000
theorem near_relay_propagation {Q Xmain rho Cmir Crest d1d : Rat}
(hQ : 19 / 20 < Q) (hX : -1 / 20 ≤Xmain) (hrho0 : 0 ≤rho) (hrho1 : rho < 7 / 200)
(hCmir : -43 / 50 < Cmir) (hCrest : -1 / 100000 < Crest)
(hd0 : 0 < d1d) (hd1 : d1d < 1 + (1 : Rat) / 1000000000000000) :
0 < Q + (d1d / (1 - rho)) * Xmain + d1d * Cmir + Crest
theorem far_relay_exact_rational_margin :
let d1dHi : Rat := 1 + (1 : Rat) / 1000000000000000
(899 / 1000 : Rat) <
(19 / 20 : Rat) - d1dHi * ((1 / 20 : Rat) + (1 : Rat) / 1000000000000000000000000000000) - (1 /
100000 : Rat)
theorem far_mirror_gap_and_decay_rate :
let p0 : Rat := 101 / 200; let gap : Rat := 7 / 20; let beta0 : Rat := 1000 / 9
let d1Floor : Rat := 49 / 100
let detCoeff : Rat := 4 * (160 * 120 + 480 * 40) / (d1Floor * d1Floor)
let crossCoeff : Rat := 6 * 19200; let denChgCoeff : Rat := 160 * 480
let assembled : Rat := 4 * crossCoeff / (d1Floor * d1Floor * beta0^5) + detCoeff * denChgCoeff / (
d1Floor * d1Floor)
(p0 + gap) * (p0 + gap) < 1 - p0 * p0 ∧(12 : Rat) / beta0 < 4 * gap ∧assembled < 300000000000
theorem far_mirror_R_sq_uniform_bound {p Pp Qp : Rat}
(hp0 : 0 ≤p) (hp1 : p ≤101 / 200)
(hP0 : 0 ≤Pp) (hP1 : Pp ≤8 / 25) (hQ0 : 0 ≤Qp) (hQ1 : Qp ≤8 / 25) :
p * p * (1 - Pp - Qp) + Pp * Qp ≤(101 / 200 : Rat) * (101 / 200)
theorem rest_block_monotonicity_rates :
let beta0 : Rat := 1000 / 9; let c0 : Rat := 7 / 10; let v0 : Rat := 159 / 500
c0 * c0 < 1 / 2 ∧(11 / 2 : Rat) / beta0 < 2 * c0 * v0 ∧(1 / 10 : Rat) < 1 / 9 ∧(7 : Rat) / beta0 < (8
/ 3 : Rat) * c0
-- Section 5: Bessel Companions, Five-Family Cancellation, pi-Endpoint (Theorems 27-31)
theorem lemma23_polynomial_quotient_identity (h : Rat) :
let PA := 1 - (3 / 8) * h - (15 / 128) * h^2 - (105 / 1024) * h^3 - (4725 / 32768) * h^4
let PB := 1 - (15 / 8) * h + (105 / 128) * h^2 + (315 / 1024) * h^3 + (10395 / 32768) * h^4
let Q4 := 1 - (3 / 2) * h + (3 / 8) * h^2 + (3 / 8) * h^3 + (63 / 128) * h^4
let R := (3321 / 65536 : Rat) + (39375 / 262144) * h + (27405 / 262144) * h^2 + (297675 / 4194304) * h
^3
PB - PA * Q4 = h^5 * R
theorem cor24_corrected_constant :
let invz : Rat := 1 / 20; let pref : Rat := 1 + invz / 2 + (3 / 8) * invz * invz
let cross : Rat := (51 / 256 : Rat) + (45 / 1024 : Rat) * invz
let num : Rat := pref * (102 / 100) + (84 / 100) + cross; let den : Rat := 97 / 100
cross = (825 / 4096 : Rat) ∧num / den = (5344953 / 2483200 : Rat) ∧num / den < (216 / 100 : Rat) ∧
(216 / 100 : Rat) < (5 / 2 : Rat)
theorem five_family_scale_cancellation (beta d lam j jy s sy U0 U1 U2 B0 B1 : Rat)
(hdb : d * beta = 1) :
let y := lam * lam * d * d / 4
let A0hat := j * d * d * U0 + 2 * s * U1
let A1hat := jy * d * d * d * d * U0 + (j + 2 * sy) * d * d * U1 + 2 * s * U2
let Phat := A0hat * B0 + (lam * lam / 4) * (A1hat * B0 - A0hat * B1)
A0hat * B0 + y * beta * beta * (A1hat * B0 - A0hat * B1) = Phat
theorem delta0_H0_coeff_nonpos (n : Nat) (hn : 1 ≤n) : 4 * (8 * n * n - 6 * n) + 1 ≤9 ^ n
theorem c3_halfline_rational_margins :
(3 / 8 : Rat) < (27 / 64 : Rat) * (97 / 100) - (4 / 125 : Rat) * ((51 / 50) * (51 / 50)) ∧
948 * 125 * 5040 < 18 ^ 7
-- Section 6: Global Relay Seam-Union Coverage (Theorems 32-33)
theorem global_relay_seam_coverage (beta : Rat) (hb : 0 < beta) :
(0 < beta ∧beta ≤1/20) ∨(1/20 ≤beta ∧beta ≤3) ∨(3 ≤beta ∧beta ≤6) ∨
(6 ≤beta ∧beta ≤15) ∨(15 ≤beta ∧beta ≤20) ∨(20 ≤beta ∧beta ≤1000/9) ∨
(1000/9 ≤beta)
theorem lambda_lane_coverage (lam : Rat) (hlam : 0 < lam) :
(0 < lam ∧lam ≤3/2) ∨(3/2 ≤lam ∧lam ≤2) ∨(2 ≤lam ∧lam ≤3) ∨(3 ≤lam)

23


References
[1] D. E. Amos. Computation of modified Bessel functions and their ratios. Mathematics of
Computation, 28(125):239–251, 1974.
[2] Lluis Eriksson.
Exact two-dimensional SU (2) Yang–Mills in Lean: Weyl integration, heat-kernel convolution, Migdal invariance, and the exact simple-loop area
law. AIRR.SCIENCE, ARR-2026-1DNF7Z9F579X8SQA, https://airr.science/papers/
ARR-2026-1DNF7Z9F579X8SQA/, 2026.
[3] Lluis Eriksson. Ratio monotonicity for a killed von Mises bridge: Exact bridge structure,
sharp T P2 threshold, certified negative couplings, single-Bessel reduction, and a two-scale
closure map. AIRR.SCIENCE, ARR-2026-1FPFA1TSMY9M3T9S (Version 2), https://airr.
science/papers/ARR-2026-1FPFA1TSMY9M3T9S/, 2026.
[4] Lluis Eriksson.
Recurrence–Amos proof of the unit-step order-monotonicity of
(log iν )′ , with a Feynman–Hellmann application to two-dimensional lattice gauge theory. AIRR.SCIENCE, ARR-2026-5PXDYNR2ER89HTQG, https://airr.science/papers/
ARR-2026-5PXDYNR2ER89HTQG/, 2026.
[5] Lluis Eriksson. A weighted Turán-type monotonicity lemma for modified Bessel functions
via the calibrated Amos bound. AIRR.SCIENCE, ARR-2026-72G1SSCNNG8YDVC2, https:
//airr.science/papers/ARR-2026-72G1SSCNNG8YDVC2/, 2026.
[6] NIST Digital Library of Mathematical Functions. Release 1.2.1. https://dlmf.nist.gov/,
2024.
[7] D. Ruiz-Antolín and J. Segura. A new type of sharp bounds for ratios of modified Bessel
functions. Journal of Mathematical Analysis and Applications, 443(2):1232–1246, 2016.
[8] J. Segura. Bounds for ratios of modified Bessel functions and associated Turán-type inequalities. Journal of Mathematical Analysis and Applications, 374(2):516–528, 2011.

24
