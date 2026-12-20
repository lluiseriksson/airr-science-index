# Primal-Dual Moving-Frame Barriers, Parity Jumps, and Constructive Upper Bounds for the Tensor Rank of <3, 2, m>

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2RB6E9VZMG86RT9Z/](https://airr.science/papers/ARR-2026-2RB6E9VZMG86RT9Z/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2RB6E9VZMG86RT9Z/ARR-2026-2RB6E9VZMG86RT9Z-v1.pdf](https://airr.science/papers/ARR-2026-2RB6E9VZMG86RT9Z/ARR-2026-2RB6E9VZMG86RT9Z-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2RB6E9VZMG86RT9Z` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computational Complexity, Algebraic Complexity, Formal Verification
- **Keywords:** matrix multiplication tensor rank, moving-frame lower bounds, Hopcroft-Kerr upper bound, LP dual certificates, parity obstruction, Lean 4 formal verification, zero-float exact arithmetic
- **AIRR-RATING-1.4 Screening:** 3.85/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262rb6e9vzmg86rt9z.v1](https://n2t.net/ark:/77985/a1arr20262rb6e9vzmg86rt9z.v1)

## How to Cite

> Lluis Eriksson (2026). Primal-Dual Moving-Frame Barriers, Parity Jumps, and Constructive Upper Bounds for the Tensor Rank of <3, 2, m>. AIRR.SCIENCE, ARR-2026-2RB6E9VZMG86RT9Z (v1). https://airr.science/papers/ARR-2026-2RB6E9VZMG86RT9Z/

```bibtex
@article{arr_2026_2rb6e9vzmg86rt9z,
  author  = {Lluis Eriksson},
  title   = {{Primal-Dual Moving-Frame Barriers, Parity Jumps, and Constructive Upper Bounds for the Tensor Rank of <3, 2, m>}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2RB6E9VZMG86RT9Z (v1)},
  url     = {https://airr.science/papers/ARR-2026-2RB6E9VZMG86RT9Z/},
}
```

## Abstract

We establish the exact linear-programming ceilings, integer parity obstructions, characteristic != 2 slope escalations, and universal constructive upper bounds surrounding the tensor rank R_K(<3, 2, m>) of multiplying 3x2 by 2xm matrices over arbitrary rings and fields K. Analyzing the 32-variable moving-frame polyhedron MovingFrameState formalized in Justus42/matmul-rank-n2m (commit f7252d9a, which proved 63m <= 13R, Yang's bound + 1, and D' = 0 for char K != 2), we prove four sharp structural results: (i) an unconditional moving-frame parity jump over all fields K forcing r >= 63(2t+1) + 1 = 126t + 64 whenever m = 13(2t+1) (t >= 0), strictly beating 63m <= 13R (126t + 63) and Yang's bound + 1 across m in {39, 65, 91,...}; (ii) when D' = 0 (char K != 2), an exact 1380-scaled dual certificate using only existing Justus42 moving-frame inequalities proves 223m <= 46r (~4.847826m, improving at m = 26: 127 vs 126) along with odd-x parity jumps at m = 46(2t+1) and m = 79 (384 vs 383), while conditionally adding the exploratory Koszul syzygy hypothesis Q20: q_Y <= 4*nu + h* sharpens this via an exact 125-scaled certificate to 606m <= 125r (= 4.848m); (iii) explicit extremal primal witnesses P*_{63/13} (m=130), P*_{223/46} (m=460), and P*_{606/125} (m=1250) satisfy all 37 moving-frame constraints, proving LP no-go completeness; and (iv) an Init-only Lean 4.36.0 construction certifies Hopcroft-Kerr's universal upper bound R_K(<3, 2, m>) <= 5m for every m >= 3 and every unital associative ring K from kernel-decided integer tensors ({-1,0,1} at m in {2,3,4}; u,v in {-1,0,1}, w in {-1,0,1,2} at m = 5) via inductive direct sums. All 39 Lean 4.36.0 theorems (0 sorryAx, with all 20 moving-frame barrier theorems needing only [propext, Quot.sound]), 16 SHA-256-sealed pure integer/Fraction certificates (zero floats), and 58 pytest checks pass.

## Full Text

IRR.SCIENCE · ARR-2026-2RB6E9VZMG86RT9Z v1 [Computational Compl...] 10
13 Dec 202

Primal–Dual Moving-Frame Barriers, Parity Jumps, and
Constructive Upper Bounds for the Tensor Rank of ⟨3, 2, m⟩
Lluı́s Eriksson
December 2026
Abstract
We establish the exact linear-programming ceilings, integer parity obstructions, characteristic̸= 2 slope escalations, and universal constructive upper bounds surrounding the tensor rank
RK (⟨3, 2, m⟩) of multiplying 3 × 2 by 2 × m matrices over arbitrary rings and fields K. Analyzing the 32-variable moving-frame polyhedron MovingFrameState formalized in Justus42/
matmul-rank-n2m (commit f7252d9a, which proved 63m ≤ 13R, Yang’s bound +1, and D′ = 0
for char K =
̸ 2), we prove four sharp structural results: (i) an unconditional moving-frame parity
jump over all fields K forcing r ≥ 63(2t + 1) + 1 = 126t + 64 whenever m = 13(2t + 1) (t ≥ 0),
strictly beating 63m ≤ 13R (126t + 63) and Yang’s bound +1 across m ∈ {39, 65, 91, . . . }; (ii)
when D′ = 0 (char K ̸= 2), an exact 1380-scaled dual certificate using only existing Justus42
moving-frame inequalities proves 223m ≤ 46r (≈ 4.847826m, improving at m = 26: 127 vs
126) along with odd-x parity jumps at m = 46(2t + 1) and m = 79 (384 vs 383), while
conditionally adding the exploratory Koszul syzygy hypothesis Q20 : qY ≤ 4ν + h∗ sharpens
this via an exact 125-scaled certificate to 606m ≤ 125r (= 4.848m); (iii) explicit extremal
∗
∗
∗
primal witnesses P63/13
(m = 130), P223/46
(m = 460), and P606/125
(m = 1250) satisfy all 37
moving-frame constraints, proving LP no-go completeness; and (iv) an Init-only Lean 4.36.0
construction certifies Hopcroft–Kerr’s universal upper bound RK (⟨3, 2, m⟩) ≤ 5m for every
m ≥ 3 and every unital associative ring K from kernel-decided integer tensors ({−1, 0, 1} at
m ∈ {2, 3, 4}; u, v ∈ {−1, 0, 1}, w ∈ {−1, 0, 1, 2} at m = 5) via inductive direct sums. All
39 Lean 4.36.0 theorems (0 sorryAx, with all 20 moving-frame barrier theorems needing only
[propext, Quot.sound]), 16 SHA-256-sealed pure integer/Fraction certificates (zero floats),
and 58 pytest checks pass.

1

Introduction

The bilinear complexity RK (⟨3, 2, m⟩) of multiplying a 3 × 2 matrix by a 2 × m matrix over a field
K is a canonical frontier benchmark separating substitution-based moving-frame rank methods from
algebraic geometry lower bounds [1, 3, 5]. Classical constructions of Hopcroft and Kerr [2] yield
upper bounds RK (⟨3, 2, 2⟩) ≤ 11 and RK (⟨3, 2, m⟩) ≤ 5m for all m ≥ 3 over every ring and field K,
while Tsyganov et al. [4] and Yang [5] established lower bounds of asymptotic slope 24/5 = 4.8.
The Lean 4 + Mathlib repository Justus42/matmul-rank-n2m [6] machine-checked three escalating moving-frame slopes over arbitrary fields: an intermediate benchmark 1647m ≤ 340R (stage
B-041), Claim A (24m + 7 ≤ 5R for m ≥ 12, “Yang+1”), and Claim B (63m ≤ 13R for all m ≥ 0).
Crucially, [6] explicitly documented two open boundary limitations: (a) whether their moving-frame
inequality system admits any slope above 63/13 ≈ 4.846154 or whether 63/13 is sharp, and (b) the
Hopcroft–Kerr upper bound 5m (m ≥ 3) remained unformalized for general m.
In this paper we resolve both boundaries with complete self-contained transparency regarding
scope:
1


1. Moving-Frame Parity Jumps Beyond 63/13 (Theorem 3.1): Although 63/13 is the
sharp continuous LP optimum over general fields, integrality forces r ≥ 63(2t+1)+1 = 126t+64
whenever m = 13(2t + 1) (t ≥ 0), strictly beating Claim B at every odd 13-multiple and
strictly beating Claim A (⌈(24m + 7)/5⌉) whenever t ≥ 1 (m ∈ {39, 65, 91, . . . }).
2. Characteristic-̸= 2 Slope Escalations (223/46 Unconditional in Moving Frame, Conditional 606/125 with Q20 , Theorems 3.2–3.3): In [6], SlopeQuadraticBound.lean proves
that the quadratic return defect D′ vanishes when char K =
̸ 2 (quadratic dimension budget
yields δ = 0 in LPQ). Using zero new inequalities beyond MovingFrameState, an exact 1380scaled dual certificate yields 223m ≤ 46r (≈ 4.847826m, improving at m = 26: 127 vs 126)
with odd-x parity jumps at m = 46(2t + 1) and m = 79 (384 vs 383). Conditionally adding
the unformalized Koszul syzygy hypothesis Q20 : qY ≤ 4ν + h∗ sharpens this via an exact
125-scaled certificate to 606m ≤ 125r (= 4.848m, plus m = 79 → 384).
3. Primal–Dual LP No-Go Completeness and Pure-Integer Bounds (Theorem 4.1):
∗
∗
∗
Explicit integral primal rays P63/13
(m = 130), P223/46
(m = 460), and P606/125
(m = 1250)
satisfy all 7 dimension equalities and all 30 moving-frame inequalities identically, proving LP
optimality of 63/13, 223/46, and 606/125. For all m ∈ [3, 95], exact pure-integer witnesses
and dual-parity certificates determine the sharp integer polyhedral minima across all three
regimes without floating-point solvers.
4. Constructive Lean Kernel Formalization of Hopcroft–Kerr 5m (Theorem 5.1):
Working strictly in Lean 4.36.0 Init (zero Mathlib, zero sorryAx), we kernel-decide exact
Brent tensor triples for m ∈ {2, 3, 4, 5} ({−1, 0, 1} at m ∈ {2, 3, 4}; u, v ∈ {−1, 0, 1} and
w ∈ {−1, 0, 1, 2} at m = 5), formalize horizontal direct-sum composition and mod-3 Frobenius
induction m = 3a + 4b + 5c, and lift the resulting rank-5m compact-supported schemes to
every unital associative ring α.

2

Self-Contained Moving-Frame Polyhedron Specification

We model the moving-frame rank-profile parameters of a ⟨3, 2, m⟩ bilinear algorithm of length r as
a structure MovingFrameState (lean/Matmul32m/Defs.lean) encoding the 32 integer parameters
summarized in Table 1, all nonnegative except possibly the excess rank x ∈ Z. Note carefully that
Matmul32m treats MovingFrameState axiomatically from the Mathlib formalization in [6] rather
than re-formalizing rational-function linear algebra on RatFunc K; Table 2 maps every relation to
its upstream declaration in [6].
Table 1: All 32 variables of the moving-frame polyhedron MovingFrameState (grouped by geometric
role in [6]).
Symbols

Role in Moving Frame [6]

r, m, x
n, s, v
g, d, e, h∗
bE, N, N0 , a∗
r1 , r2 , R, EE
aS , dS , uS , uU , ν
qΩ , qY , ℓ, L
D0 , D′ , αE , κ, Tsp

Algorithm length r, column width m, normalized excess x = 5r − 24m
Matrix subspace rank n = dim H, quotient support rank s, co-rank v = n − s
Koszul/syzygy rank defects entering DIM1 and DIM2
Splittings N + bE = n and N0 + a∗ = N along moving-frame kernel
Directional ranks rE (1, t) (R), coordinate directional ranks (r1 , r2 ), dim EE
Pair-space, difference-space, and ν-profile dimensions
Quadratic evaluation dimensions qΩ , qY , defect ℓ, target dim HP2 (L)
Quadratic return D0 , D′ (D′ = 0 when char K ̸= 2), αE , κ-pair, Tsp

2


Seven exact linear equalities.
DIM1 : x = v + g + 2d + 2e + h∗ ,

x = 5r − 24m,
∗

DIM2 : 5s = 3m − 8x + 10g + 15d + 15e + 5h ,
ℓ = g + d + qΩ − uU ,

v = n − s,
N + bE = n,

(1)
(2)

N0 + a∗ = N.

(3)

Table 2: All 30 moving-frame inequalities in MovingFrameState and their upstream [6] source
modules (YangBounds/*.lean).
Label

Inequality (Nonnegative Slack ≥ 0)

Upstream Source [6]

qY ≤ ℓ, EE ≤ 2R, bE ≤ n
Q19 , qΩ , uS + ν
dS , rE ≤ aS , N0 -mov
Q12 , LPQ, RETv
Return bounds
Pair & κ-bounds
Rank coupling

qY ≤ ℓ, dim EE ≤ 2R, bE ≤ n
bE + R + ν ≤ 2g + 4d, qΩ ≤ g + d, uS + ν ≤ d + qΩ
dS ≤ uU + d + qΩ , R ≤ aS , 2s + bE + R + 2aS ≤ 3dS + uS + 3ν
L ≤ n + 5v, 6(n − bE) ≤ L + qY + 3EE + D′ , D′ ≤ (n − bE) + 4v + qY + 4R − 2EE + 2ν
D′ + r1 + r2 ≤ D0 + 3a∗ , a∗ + EE ≤ R + r1 + r2 , D0 ≤ N0 + 3αE + v + qY , αE ≤ v
uS ≤ uU , uU + ν ≤ g + d + qΩ , κ ≤ bE, κ + 2Tsp ≤ bE + EE, s ≤ Tsp + 3κ + 4ν, s ≤ Tsp + bE
3s + 2ν + R ≤ 8g + 16d, R ≤ EE, r1 , r2 ≤ R, EE, a∗ ≤ r1 + r2 , r1 , r2 ≤ a∗

SlopeSixteen, Quadratic, SixtyThree
SlopeKappa, SlopePairSpace
SlopePairSpace
Quadratic, QuadraticBound, Final
SixtyThreeFinal, QuadReturn
SlopePairSpace, SlopeKappa
SlopeKappa, SixtyThreeFinal

3

Exact Dual Certificates and Parity Jumps

3.1

All-Characteristic Parity Jump on Odd Multiples of 13

Theorem 3.1 (All-Characteristic Odd-13-Multiple Jump). Every moving-frame state with m =
13(2t + 1) (t ∈ Z≥0 ) satisfies r ≥ 63(2t + 1) + 1 = 126t + 64. Consequently, across every field K
admitting a moving-frame state per [6], RK (⟨3, 2, 13(2t + 1)⟩) ≥ 126t + 64.
Proof. Combining weighted Z63 in [6] (weighted Z63 slack identity in Lean) gives
160(63m) + 10v + 20g + 800e + 320h∗ + 5 dim EE + 30ν ≤ 160(13r).

(4)

Suppose m = 13(2t + 1) and r = 63(2t + 1). Then x = 5r − 24m = (315 − 312)(2t + 1) = 3(2t + 1)
is odd. From DIM1 : x = v + g + 2d + 2e + h∗ , it follows that v + g + h∗ ≡ x ≡ 1 (mod 2).
Since v, g, h∗ ≥ 0, at least one of v, g, h∗ is at least 1, forcing 10v + 20g + 800e + 320h∗ ≥ 10 > 0.
Substituting into (4) yields 160(63m) < 160(13r) = 160(63m), a contradiction. Since 63m ≤ 13r
already forces r ≥ 63(2t + 1), we obtain r ≥ 126t + 64.
Over 3 ≤ m ≤ 95, Theorem 3.1 yields strict jumps over ⌈63m/13⌉ at m ∈ {13, 39, 65, 91}
(63 → 64, 189 → 190, 315 → 316, 441 → 442), strictly beating both Claim A (⌈(24m + 7)/5⌉ =
189, 314, 439) and Claim B at m ∈ {39, 65, 91}.

3.2

Characteristic-̸= 2 Escalations: Unconditional 223/46 and Conditional 606/125

In [6], SlopeQuadraticBound.quadratic dimension budget proves that when char K ̸= 2, the
LPQ inequality holds with D′ = 0. Setting D′ = 0 inside MovingFrameState unlocks 223/46
without adding any new inequalities.
Theorem 3.2 (Zero-New-Axiom Escalation for char K ̸= 2). Every moving-frame state with D′ = 0
satisfies 223m ≤ 46r. Moreover:
1. At m = 26, r ≥ 127 (strictly exceeding 126 from 63m ≤ 13r).
2. For every t ≥ 0 with m = 46(2t + 1), r ≥ 223(2t + 1) + 1 = 446t + 224
(odd 46 multiple 223 lower bound).
3


3. At m = 79, r ≥ 384 (vs. ⌈223 · 79/46⌉ = 383, m79 char ne two jump).
Proof. Multiplying 46r − 223m by 30 produces an exact nonnegative integer combination of the
moving-frame rows in Table 2 with D′ = 0: weights wbE+R+ν≤2g+4d = 115, wEE≤2R = 60, wqΩ ≤g+d =
35, wQ12 = wLPQ = wqY ≤ℓ = 20, wdS = 15, wR≤aS = 10, and wN0 -mov = wuS ≤uU = 5, yielding
35g + 530e + 210h∗ + 10R + 100ν + 100v ≤ 30(46r − 223m)

(5)

identically by Lean’s omega (dual identity 223 46 and slope 223 46 char ne two). For m =
46(2t+1) and r = 223(2t+1), x = 5r−24m = 11(2t+1) is odd, forcing v+g+h∗ ≥ 1, so the left-hand
side of (5) is at least 35 > 0 = 30(46r − 223m), a contradiction. Similarly at m = 79, r = 383,
x = 5 · 383 − 24 · 79 = 19 is odd, forcing left-hand side ≥ 35 > 30 = 30(46 · 383 − 223 · 79).
Theorem 3.3 (Conditional Koszul-Syzygy 606/125 Escalation). Suppose a moving-frame state
satisfies D′ = 0 and the external/unformalized Koszul syzygy hypothesis Q20 : qY ≤ 4ν + h∗ . Then
606m + 5g + 48e + 17h∗ + 4ν + 9v ≤ 125r,
yielding 606m ≤ 125r (=
(m79 char ne two q20 jump).

4.848m) and an odd-x jump r

(6)
≥

384 at m

=

79

Proof. Using D′ = 0, the exact algebraic sum of equalities and inequalities:
− 25(x − 5r + 24m) − 9(v + g + 2d + 2e + h∗ − x) − 2(3m − 8x + 10g + 15d + 15e + 5h∗ − 5s)
+ 10(n − s − v) + 6(2R − dim EE) + 12(2g + 4d − bE − R − ν) + 2(n + 5v − L)
+ 2(L + qY + 3 dim EE + D′ − 6n + 6bE) + 2(4ν + h∗ − qY )
collapses identically to (125r − 606m) − (5g + 48e + 17h∗ + 4ν + 9v) ≥ 0, verified in Lean
(dual identity 606 125) and Fraction audit (C04). At m = 79, r = 383, x = 19 is odd
(v + g + h∗ ≥ 1), forcing 5g + 17h∗ + 9v ≥ 5 > 1 = 125 · 383 − 606 · 79.

Figure 1: Normalized rank lower/upper envelope R − 4.8m (m = 12 . . . 95) shading the verified
all-characteristic open rank gap, alongside discrete integer jumps strictly above ⌈63m/13⌉.

4


Figure 2: Moving-frame slope hierarchy above Yang’s 24/5 (left, showing [6] B-041 1647/340, 63/13,
D′ = 0 223/46, and conditional 606/125) and the odd-13-multiple jump Theorem 3.1 outperforming
both Claim A and Claim B of [6] (right).

4

Primal–Dual No-Go Completeness and Pure-Integer Bounds

∗
Theorem 4.1 (Sharpness of 63/13, 223/46, and 606/125). The three extremal primal states P63/13
,
∗
∗
P223/46 , and P606/125 listed in Table 3 satisfy all 7 dimension equalities and all 30 moving-frame
inequalities of MovingFrameState with nonnegative variables. Consequently:

1. No linear inequality valid on all MovingFrameState can exceed slope 63/13.
2. No linear inequality valid when D′ = 0 can exceed slope 223/46.
3. No linear inequality valid when D′ = 0 and Q20 hold can exceed slope 606/125.
For every integer column width m ∈ [3, 95] across all three regimes, Table 4 records all 13 sizes improving on ⌈63m/13⌉. In verify matmul 32m.py (C09–C10), every entry is certified doubly without
floating-point arithmetic: lower-bound impossibility of r − 1 follows from Theorem 3.1, Theorem 3.2,
and Theorem 3.3, while achievability of r inside the integer polyhedron is confirmed by evaluating all
37 constraints on explicit integer primal witnesses stored in data/milp witnesses m3 to m95.json.
Table 3: Exact integral extremal primal witnesses proving LP sharpness across the 32-variable
moving-frame polyhedron (all remaining variables equal 0).
Ray
∗
P63/13
∗
P223/46
∗
P606/125

5

Regime

m

r

x

n=s=L

d

bE

N = N0

dS

uS = uU

qΩ

qY

ℓ

D0

D′

κ

Tsp

All-char
̸= 2, D′ = 0
Cond. ̸= 2 + Q20

130
460
1250

630
2230
6060

30
110
300

75
265
720

15
55
150

60
220
600

15
45
120

60
215
585

30
105
285

15
55
150

0
5
0

0
5
15

15
50
120

15
0
0

18
62
168

21
79
216

Constructive Machine-Checked Universal Upper Bound 5m

Addressing the explicit open formalization gap in [6], Matmul32m/HopcroftKerrUpper.lean provides
a complete Init-only Lean 4.36.0 construction:

5


Table 4: Exact integer moving-frame bounds for all m ∈ [3, 95] strictly beating ⌈63m/13⌉, certified
doubly by pure-integer witnesses and dual-parity proofs.
m

Yang+1

⌈63m/13⌉

Exact (All K)

Exact (D′ = 0)

Cond. (D′ = 0 + Q20 )

HK71 5m

13
26
39
46
52
59
65
72
78
79
85
91
92

64
127
189
223
251
285
314
347
376
381
410
439
443

63
126
189
223
252
286
315
349
378
383
412
441
446

64
126
190
223
252
286
316
349
378
383
412
442
446

64
127
190
224
253
287
316
350
379
384
413
442
446

64
127
190
224
253
287
316
350
379
384
413
442
447

65
130
195
230
260
295
325
360
390
395
425
455
460

1. Explicit integer Brent tensor triples raw322 (rank 11, entries in {−1, 0, 1}), raw323 (rank 15,
Hopcroft–Kerr 3-cycle block, entries in {−1, 0, 1}), raw324 (rank 20, cyclic 4-cycle construction,
entries in {−1, 0, 1}), and raw325 (rank 25, u, v ∈ {−1, 0, 1} and w ∈ {−1, 0, 1, 2}) are verified
directly by Lean’s kernel decide via checkRawBrentBool sound.
2. Horizontal direct sum hconcatBil shifts compact-supported column blocks cleanly, proving
rank additivity and CompactSupport preservation.
3. Strong induction modulo 3 yields an explicit integer algorithm of rank 5m for every m ≥ 3
(exists hopcroft kerr upper), and our ring homomorphism zcast lifts the exact Kroneckerdelta identity into every unital associative ring RingOps α preserving CompactSupport
(hopcroft kerr universal over rings and hopcroft kerr m2 over rings).
Theorem 5.1 (Constructive Hopcroft–Kerr Rank Bound Over All Rings). For every unital associative ring RingOps α (including all fields K of arbitrary characteristic) and every natural number
m ≥ 3, there exists a compact-supported bilinear algorithm of length 5m satisfying the exact ⟨3, 2, m⟩
Kronecker-delta Brent identity over α. At m = 2, hopcroft kerr m2 over rings achieves length
11.

6

Machine Verification Ledger

All 39 Lean 4.36.0 theorems compile cleanly with -DwarningAsError=true, zero sorryAx, and
zero Mathlib: all 20 moving-frame barrier and LP no-go theorems depend at most on [propext,
Quot.sound] (with slope hierarchy empty), while the 19 Hopcroft–Kerr verification and ringlifting theorems depend only on the standard Lean 4 triple [propext, Classical.choice,
Quot.sound] (confirmed by AuditAxioms.lean). Deterministic verification runs 100% in pure
integer/Fraction arithmetic (0 float literals, 0 float(), 0 ast.Div, and zero floating-point solver
calls), generating 16 SHA-256-sealed certificates (C01–C16) and 58 passing pytest checks.

6


Figure 3: Constructive Hopcroft–Kerr direct-sum tiling of m = 3 . . . 24 from kernel-decided base
schemes m ∈ {3, 4, 5} plus m = 2 rank-11 (left), and normalized percentages across the three primal
extremal rays (right).

7


References
[1] V. Strassen, Gaussian elimination is not optimal, Numer. Math. 13 (1969), 354–356.
[2] J. E. Hopcroft and L. R. Kerr, On minimizing the number of multiplications necessary for matrix
multiplication, SIAM J. Appl. Math. 20 (1971), no. 1, 30–36.
[3] J. M. Landsberg, Geometry and Complexity Theory, Cambridge Studies in Advanced Mathematics, Vol. 169, Cambridge University Press, 2017.
[4] A. Tsyganov, U. Parkina, S. Samsonov, and M. Rakhuba, A lower bound for ⟨3, 2, m⟩ matrix
multiplication, arXiv:2609.22054, 2026.
[5] J. Yang, New lower bounds on tensor rank of (n, 2, m) matrix multiplication with GPT-6,
arXiv:2609.14393, 2026.
[6] Justus42, matmul-rank-n2m: Two lower bounds for the tensor rank of 3 × 2 × m matrix
multiplication over every field: Yang’s bound plus one for m ≥ 12, and 63m ≤ 13R, GitHub
repository, commit f7252d9a, December 2026.

8
