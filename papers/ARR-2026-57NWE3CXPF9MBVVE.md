# A Certified Upper Bound C_41b <= 431/250 = 1.724 for the Ambidextrous Moving Sofa Constant via Time-Reversal Symmetry and Staged Five-Corridor Clamping

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-57NWE3CXPF9MBVVE/](https://airr.science/papers/ARR-2026-57NWE3CXPF9MBVVE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-57NWE3CXPF9MBVVE/ARR-2026-57NWE3CXPF9MBVVE-v2.pdf](https://airr.science/papers/ARR-2026-57NWE3CXPF9MBVVE/ARR-2026-57NWE3CXPF9MBVVE-v2.pdf)
- **AIRR Identifier:** `ARR-2026-57NWE3CXPF9MBVVE` (`v2`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Geometry
- **Keywords:** Ambidextrous moving sofa, Moving sofa problem, Computational geometry, Brunn-Minkowski inequality, Branch-and-bound, Pythagorean triples, Exact rational verification, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202657nwe3cxpf9mbvve.v2](https://n2t.net/ark:/77985/a1arr202657nwe3cxpf9mbvve.v2)

## How to Cite

> Lluis Eriksson (2026). A Certified Upper Bound C_41b <= 431/250 = 1.724 for the Ambidextrous Moving Sofa Constant via Time-Reversal Symmetry and Staged Five-Corridor Clamping. AIRR.SCIENCE, ARR-2026-57NWE3CXPF9MBVVE (v2). https://airr.science/papers/ARR-2026-57NWE3CXPF9MBVVE/

```bibtex
@article{arr_2026_57nwe3cxpf9mbvve,
  author  = {Lluis Eriksson},
  title   = {{A Certified Upper Bound C_41b <= 431/250 = 1.724 for the Ambidextrous Moving Sofa Constant via Time-Reversal Symmetry and Staged Five-Corridor Clamping}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-57NWE3CXPF9MBVVE (v2)},
  url     = {https://airr.science/papers/ARR-2026-57NWE3CXPF9MBVVE/},
}
```

## Abstract

We prove that every ambidextrous moving sofa navigating a unit-width Z-shaped corridor under an arbitrary continuous rigid motion (monotone or non-monotone, with unrestricted rotation, for corner separation M - 1 > diam(S)) has area at most 431/250 = 1.724, establishing C_41b <= 431/250 = 1.724 (Constant 41b of teorth/optimizationproblems). This improves the standing unrefereed bound 4317/2500 = 1.7268* [Feng2026c41b] by 0.0028 (and 1727/1000 = 1.727* [Pinho2026], 433/250 = 1.732* [Kir2026], and 2*sqrt(2) - 1 [Pat2026]), while remaining strictly above Romik's lower bound 1.64495521... [Romik2016]. Prior finite-angle relaxations were trapped inside the symmetric strip-crossing window [arcsin(1/T), arccos(1/T)] with a hard two-angle floor near 1.72666. We break this barrier via two structural reductions: (1) a 180-degree Z-corridor time-reversal isometry rho_M(x,y) = (1 - x, M + 1 - y) proving without loss of generality that the net exit orientation satisfies e <= 0, completely eliminating the lower strip-crossing cutoff theta_- and allowing arbitrary angles in (0, theta_+] for both turns; and (2) a 180-degree rotational symmetry tau_{x_1}(x,y) = (x_1 - x, 1 - y) on a three-angle Pythagorean family {theta_+, theta_1, theta_2} followed by an asymmetric fifth-corridor reduction F_6 subset F_5 on h_0 + h_1 <= 1, coupled with an exact surviving-hull clamping theorem in rotated (A, B) coordinates that lifts the branch-and-bound adaptively through dimensions 3 -> 7 -> 9. With exact Pythagorean angles theta_+ = arccos(504/865) (~54.36 deg, 1/cos = 865/504 ~ 1.71627), theta_1 = arcsin(60/109) (~33.40 deg), and theta_2 = arcsin(20/29) (~43.60 deg), the five-corridor supremum drops to ~1.71673 (strictly below the four-corridor ceiling ~1.72569 > 1.724). The staged certificate closes in 1,939,052 leaves (1.1 MB gzipped) -- smaller than every prior 7D two-angle certificate -- and is independently verified in 100% exact rational arithmetic with zero floating-point operations by two clean-room verifiers sharing zero code and zero multiprecision libraries: Verifier 1 (AST-pure (0,0,0) Python / flint.fmpq, 0 fails, 1912.4s) and Verifier 2 (zero-dependency C++20 arbitrary-precision BigRat, 0 fails, 1119s), matching bit-for-bit on all 282,905 U_fat leaves, 1,656,147 U_tan leaves, 123,073 strict symmetry prunes, and 457 + 4,823 hull-clamping promotes. Twelve adversarial negative controls are rejected (17/17 pytest -W error PASS), a 50-digit mpmath audit matches [Pat2026] to 3.11e-61, and all 26 core algebraic, symmetry, clamping, Brunn-Minkowski, and tree-soundness theorems compile in standalone pure-Init Lean 4.36.0 (-DwarningAsError=true, 0 Mathlib, 0 sorryAx, 0 Classical.choice, 0 native_decide; public MIT GitHub repo CI run 49055986580 GREEN).

## Full Text

AIRR.SCIENCE · ARR-2026-57NWE3CXPF9MBVVE v2 [Mathematics] 13 Dec 2026

431
A Certified Upper Bound C41b ≤
= 1.724 for the
250
Ambidextrous Moving Sofa Constant via Time-Reversal
Symmetry and Staged Five-Corridor Clamping
Lluı́s Eriksson
December 13, 2026
Abstract
We prove that every ambidextrous moving sofa navigating a unit-width Z-shaped corridor
under an arbitrary continuous rigid motion (monotone or non-monotone, with unrestricted
rotation) has area at most 431
250 = 1.724, establishing
431
= 1.724.
250
This improves the standing unrefereed bound 4317/2500
√ = 1.7268 [2] by 0.0028 (and the
prior 1727/1000 = 1.727 [8], 433/250 = 1.732 [6], and 2 2 − 1 ≈ 1.8284 [7]), while remaining
strictly above Romik’s lower bound 1.64495521 . . . [9].
Prior finite-angle relaxations [6, 8, 2] were restricted to a symmetric two-angle window
[arcsin(1/T ), arccos(1/T )], whose exact two-angle supremum hits a hard floor near 1.72666.
We break this barrier via two structural reductions: (1) a 180◦ Z-corridor time-reversal
isometry ρM (x, y) = (1 − x, M + 1 − y) showing that the net exit orientation satisfies e ≤ 0
without loss of generality, completely eliminating the lower strip-crossing cutoff θ− and
permitting arbitrary angles in (0, θ+ ] for both turns; and (2) a 180◦ rotational symmetry
τx1 (x, y) = (x1 − x, 1 − y) on a three-angle Pythagorean family {θ+ , θ1 , θ2 } followed by an
asymmetric fifth-corridor reduction F6 ⊆ F5 on the half-domain h0 + h1 ≤ 1, combined
with an exact surviving-hull clamping theorem in rotated (A, B) coordinates that lifts the
branch-and-bound adaptively through dimensions 3 → 7 → 9.
With exact Pythagorean angles θ+ = arccos(504/865) ≈ 54.36◦ , θ1 = arcsin(60/109) ≈
33.40◦ , and θ2 = arcsin(20/29) ≈ 43.60◦ , diagnostic multi-start optimization gives a fivecorridor maximum near 1.71673 (strictly below the four-corridor maximum ≈ 1.72569 > 1.724
for {θ+ , θ1 }). The staged certificate closes in 1,939,052 leaves (1.1 MB compressed)—smaller
than every prior two-angle certificate—and is verified in 100% exact rational arithmetic
with zero floating-point operations by two completely independent checkers (AST-pure
Python/flint.fmpq and clean-room zero-dependency C++20 arbitrary-precision BigRat),
alongside 12/12 adversarial negative controls, a 50-digit mpmath calibration audit, and a
constructive pure-Init Lean 4.36.0 formalization of all 26 core algebraic, symmetry, clamping,
rationalized tangent-squaring, and tree-soundness lemmas (0 sorryAx, 0 Classical.choice,
0 native decide).
C41b ≤

1

Introduction and Prior Landscape

The ambidextrous moving sofa problem, introduced by Conway and studied extensively by Gibbs
[3] and Romik [9] (cataloged as constant C41b in [11]), asks for the supremum of the planar
area of a compact connected set S ⊂ R2 that can be moved continuously and rigidly through a
unit-width Z-shaped corridor consisting of a left 90◦ turn followed by a right 90◦ turn separated
by a sufficiently long middle arm. Romik [9] constructed an explicit sofa with closed-form area
!
p
p
√
√
q
q
3
3
√
√
2+1−
2−1
3
3
CRomik = 3 + 2 2 + 3 − 2 2 − 1 + arctan
≈ 1.6449552184,
2
1


Table 1: Known upper bounds for the ambidextrous moving sofa constant C41b (lower bound
1.64495521 . . . [9]). Entries marked ∗ are unrefereed preprints/certificates as cataloged in [11].
Bound
√
2 2
2.2195
...
√
2 2 − 1∗
433/250∗
1727/1000∗
4317/2500∗
431/250

Decimal

Reference

Relaxation

Leaves

2.8284271
2.2195317
1.8284271
1.7320000
1.7270000
1.7268000
1.7240000

[4]
[1]
[7]
[6]
[8]
[2]
This work

Single-turn
Trivial C41b ≤ C41a
1 angle/turn (45◦ , 3D)
2 angles/turn ({36.87◦ , 53.13◦ }, 7D)
2 angles/turn ({35.40◦ , 54.60◦ }, 7D)
Refined Pinho partition (7D)
Staged 5-corridor (3 → 7 → 9D)

analytic
analytic
analytic
3,593,466
2,633,672
2,914,790
1,939,052

conjectured to be optimal. While Baek [1] recently settled the single-corner moving sofa constant
C41a = µGerver ≈ 2.2195, the ambidextrous constant C41b remains open.
Over 2026, rapid progress lowered the upper bound on C41b via finite-angle Kallus–Romikstyle relaxations [5]. Table 1 summarizes the known upper
√ bounds. Patankar [7] introduced the
one-angle (45◦ ) relaxation, yielding the sharp bound 2 2 − 1 ≈ 1.8284271. Kirschenman [6]
introduced the two-angles-per-turn Pythagorean relaxation on {arcsin(3/5), arccos(3/5)}, combining a horizontal-slice argument at −π/4, 3π/4 (removing all monotonicity and ≤ 90◦ rotation
restrictions) with a 7-dimensional Brunn–Minkowski tangent branch-and-bound certificate closing
at 433/250 = 1.732. Pinho [8] pushed the symmetric angle pair to the strip-crossing boundary
arcsin(705/1217) ≈ 35.40◦ (1/ sin = 1217/705 ≈ 1.72624), closing at 1727/1000 = 1.727 (and
repairing the crossing-time argument to require only a single sofa diameter between corners), and
Feng [2] refined Pinho’s partition to 4317/2500 = 1.7268, within 0.00014 of the exact numerical
supremum ≈ 1.7266638 of that two-angle relaxation.
Why did the symmetric two-angle approach stall near 1.7267? As explicitly noted in [6],
bounding partial exit rotations e > θ− via the horizontal-strip intersection 1/ sin e ≤ T forced
every angle used in the relaxation to lie inside [arcsin(1/T ), arccos(1/T )]. Even at the boundary
of that window, any two-angle relaxation has supremum ≥ 1.72666, while a flat three-angle
relaxation in 11 dimensions would incur a prohibitive combinatorial blowup.
In this paper we overcome both obstacles simultaneously:
1. 180◦ Time-Reversal Symmetry (e ≤ 0 WLOG, Theorem 2.2): Because the Z-corridor
is invariant under 180◦ rotation about its midpoint, reversing time and applying this rotation
negates the net exit orientation e 7→ −e while preserving area and diameter. Thus we
may assume e ≤ 0 without loss of generality, eliminating the lower strip-crossing bound θ−
altogether and allowing any angles in (0, θ+ ] for both turns.
2. Asymmetric Five-Corridor Reduction on h0 + h1 ≤ 1 (Theorem 3.1): Taking three
Pythagorean angles θ+ ≈ 54.36◦ , θ1 ≈ 33.40◦ , θ2 ≈ 43.60◦ , the six-corridor intersection F6 is
invariant under 180◦ rotation about (x1 /2, 1/2), mapping h0 + h1 7→ 2 − (h0 + h1 ). Restricting
to h0 + h1 ≤ 1 and dropping L2 (θ2 ) preserves soundness (F6 ⊆ F5 ) while halving the domain
and cutting dimension from 11 to 9.
3. Exact Surviving-Hull Clamping in Rotated (A, B) Coordinates (Theorem 4.1):
For corridors C2 , C3 , C4 whose lower angle θ1 ≈ 33.40◦ has 1/ sin θ1 = 109/60 ≈ 1.8167 >
T , classical split-case height bounds [6, Lemma 2] do not apply. Instead, we prove an
exact clamping theorem directly in rotated offset coordinates (Ak , Bk ) requiring neither
connectedness nor 1/ sin θk ≤ T : clamping (Ak , Bk ) to the exact extrema of the surviving
fattened hull FbK (P ) always yields a superset. Staged promotion K = 2 → 4 → 5 (3D →
7D → 9D) keeps over 81% of leaves in 7D or 3D, promoting only 4,823 peak boxes to 9D
and closing the entire proof at 431/250 = 1.724 in 1,939,052 leaves.

2


2

Unrestricted Continuous Motions and Time-Reversal Symmetry

Let H = R × [0, 1] and V = [0, 1] × R be the unit-width horizontal and vertical strips, and define
the two unit-width L-corridors
L1 = {x ≤ 1, y ≥ 0} \ {x < 0, y > 1},

L2 = {x ≥ 0, y ≤ 1} \ {x > 1, y < 0}.

For a corner separation M > 1, the Z-shaped corridor is
ZM = Hin ∪ VM ∪ Hout ,
where Hin = (−∞, 1] × [0, 1], VM = [0, 1] × [0, M + 1], and Hout = [0, ∞) × [M, M + 1]. Write
L′2 = (0, M ) + L2 = {x ≥ 0, y ≤ M + 1} \ {x > 1, y < M } for the second corner in ZM . Let
Rϕ denote counter-clockwise rotation by ϕ.
Lemma 2.1 (Two-strip and horizontal-slice bounds [6, Lemmas 1–2]).
(a) Two strips of width 1 whose directions meet at angle α ∈ (0, π/2] intersect in a parallelogram
of area 1/ sin α. In particular, for any v ∈ R2 and θ ∈ R,

area H ∩ (v + R−θ V ) =

1
,
| cos θ|


area H ∩ (v + R−θ H) =

1
.
| sin θ|

(b) For every v ∈ R2 , i ∈ {1, 2}, and
√ ϕ ∈ {−π/4, 3π/4}, every horizontal slice
√ of H ∩(v +R−ϕ Li )
at height y ∈ [0, 1] has length 2, whence area(H ∩ (v + R−ϕ Li )) = 2.
Proof. For (a), the two strips intersect in a parallelogram of height 1 and base 1/ sin α (measured
along the boundary of the first strip), giving area 1/ sin α; R−θ V meets H at angle π/2 − θ
(sin(π/2 − θ) = | cos θ|) and R−θ H meets H at angle |θ|.
√
√
For (b), write (x′ , y ′ ) = q − v. At ϕ = −π/4, R−π/4 (x′ , y ′ ) = ((x′ + y ′ )/ 2, (−x′ + y ′ )/ 2)
√
√
lies in L1 iff x′ + y ′ ≤ 2, −x′ + y ′ ≥ 0, and ¬(x′ + y ′ < 0 ∧ −x′ + y ′ > 2), which rearranges to
√
√
min(−y ′ , y ′ − 2) ≤ x′ ≤ min( 2 − y ′ , y ′ ).
√
For every fixed y ′ ∈ R, both minima switch at the√same √
threshold y ′ =√ 2/2, so √
the upper
′ ) − (y ′ − 2) =
′ ≤
endpoint√minus the lower
endpoint
equals
(y
2
when
y
2/2
and
(
2 − y′) −
√
√
√
′
′
(−y ) = 2 when y ≥ 2/2. Integrating
length 2 over y ∈ [0,
area 2. At ϕ = 3π/4,
√
√ 1] gives
′
′
′
′
′
R3π/4 = −R−π/4 gives max(− 2 − y , y ) ≤ x ≤ max(−y , 2 + y ), again of constant slice
√
length 2. Since L2 = (1, 1) − L1 and −R3π/4 = R−π/4 , both L2 cases reduce to the L1 cases
up to translation.
Theorem 2.2 (180◦ Time-Reversal Reduction, e ≤ 0 WLOG). Let S ⊂ R2 be a compact
connected set with a continuous rigid motion M (t) = Rθ(t) (S) + p(t) ⊂ ZM on [t0 , t3 ] starting
completely in Hin at t0 and ending completely
in Hout at t3 , where M − 1 > diam(S). Fix
√
any θ+ ∈ (π/4, π/2) (so 1/ cos θ+ > 2) and any finite angle set 0 < θ1 < · · · < θm ≤ θ+ .
e = area(S)) and
If area(S) > 1/ cos θ+ , then there exists a rigid image Se of S (hence area(S)
2
vectors v1 , . . . , vm , w1 , . . . , wm ∈ R such that
Se ⊆ H ∩

m
\

m
 \

vj + R−θj L1 ∩
wj + R−θj L2 .

j=1

j=1

3


Proof. By choosing the initial frame of S, we may assume θ(t0 ) = 0 and S ⊂ H. Let e := θ(t3 )
be the net exit orientation. If e > 0, apply the orientation-preserving 180◦ rotation
ρM (x, y) := (1 − x, M + 1 − y)
about (1/2, (M + 1)/2). Direct algebraic inspection (formalized constructively in Lean 4.36.0
as rho involution, rho preserves sq dist, and rho maps *) shows that ρM is an isometric
involution mapping Hin ↔ Hout , VM → VM , and L1 ↔ L′2 , hence ρM (ZM ) = ZM . Define the
f(s) := ρM (M (t3 − s)) ⊂ ZM for
congruent set Se := Rπ+e (S) and the time-reversed motion M
s ∈ [0, t3 − t0 ]. Since ρM (q) = Rπ (q) + (1, M + 1),
f(s) = Rπ+θ(t −s) (S) + (1, M + 1) − p(t3 − s) = Rθ(t −s)−e (S)
e + pe(s).
M
3
3
e
e
f(0) ⊂ Hin ) and
Its orientation function θ(s)
:= θ(t3 − s) − e satisfies θ(0)
= 0 (with M
e
f
e
f
θ(t3 − t0 ) = −e < 0 (with M (t3 − t0 ) ⊂ Hout ). Replacing (S, M ) by (S, M ) when e > 0, we
henceforth assume without loss of generality that θ(t0 ) = 0 and e = θ(t3 ) ≤ 0.
Now define the continuous extremal heights ymin (t) := min(x,y)∈M (t) y and ymax (t) :=
max(x,y)∈M (t) y. Since ymax (t) − ymin (t) ≤ diam(S) < M − 1, at every time t ∈ [t0 , t3 ] we
cannot have both ymin (t) < 1 and ymax (t) > M√; hence every M (t) lies completely in L1 or
completely in L′2 . Because area(S) > 1/ cos θ+ > 2, Lemma 2.1(b) implies θ(t) ∈
/ {−π/4, 3π/4}
for all t ∈ [t0 , t3 ]. Continuity from θ(t0 ) = 0 forces θ(t) ∈ (−π/4, 3π/4) on all of [t0 , t3 ].
Following the one-diameter crossing-time argument [8], set
t1 := inf{t ∈ [t0 , t3 ] : ymin (t) ≥ 1},

t2 := sup{t ∈ [t0 , t3 ] : ymax (t) ≤ M }.

Because M (t0 ) ⊂ Hin has ymin (t0 ) ≤ 1 and M (t3 ) ⊂ Hout has ymin (t3 ) ≥ M > 1, both sets
are nonempty and t1 , t2 ∈ [t0 , t3 ]. For every t ∈ [t0 , t1 ] we have ymin (t) ≤ 1, so ymax (t) ≤
1 + diam(S) < M and therefore M (t) ⊂ L1 ; at t1 we also have ymin (t1 ) = 1, hence M (t1 ) ⊂
[0, 1] × [1, M ] ⊂ V . Symmetrically, for every t ∈ [t2 , t3 ] we have ymax (t) ≥ M , so ymin (t) ≥
M − diam(S) > 1 and M (t) ⊂ L′2 ; at t2 we have M (t2 ) ⊂ V .
At both t1 and t2 , S lies in H ∩ (v + R−θ(tj ) V ), so Lemma 2.1(a) yields 1/| cos θ(tj )| ≥
area(S) > 1/ cos θ+ . Within (−π/4, 3π/4), | cos θ| < cos θ+ holds precisely on (θ+ , π − θ+ ),
forcing θ(t1 ) > θ+ and θ(t2 ) > θ+ . Finally, since θ(t0 ) = 0 < θ+ and θ(t3 ) = e ≤ 0 < θ+ ,
the intermediate value theorem guarantees that θ([t0 , t1 ]) ⊇ [0, θ+ ] (inside L1 ) and θ([t2 , t3 ]) ⊇
[e, θ+ ] ⊇ [0, θ+ ] (inside L′2 ). Passing to the sofa frame gives the claimed intersection.
Remark 2.3. Theorem 2.2 completely removes the lower strip-crossing restriction θj ≥ arcsin(1/T )
that constrained [6, 8, 2]. In diagnostic multi-start coordinate-and-pattern searches (reported
solely for context and not used in any proof step), freeing θ1 below 35.4◦ lowers the 4-corridor
(7D) numerical maximum from 1.72666 to ≈ 1.72554 at (33.40◦ , 54.51◦ ) and ≈ 1.72569 at our
chosen pair (33.40◦ , 54.36◦ ), while adding a fifth corridor L1 (43.60◦ ) lowers the 5-corridor (9D)
numerical maximum to ≈ 1.71673.

3

Three-Angle Pythagorean Family, 180◦ Symmetry, and Compact Domain

We select three exact primitive Pythagorean triples in (0, π/2):


504
504 703
◦
θ+ = arccos
≈ 54.3622 :
(c+ , s+ ) =
,
,
865
865 865


60
91 60
◦
,
θ1 = arcsin
≈ 33.3985 :
(c1 , s1 ) =
,
109
109 109
 


20
21 20
θ2 = arcsin
≈ 43.6028◦ :
(c2 , s2 ) =
,
,
29
29 29
4

5042 + 7032 = 8652 ,
912 + 602 = 1092 ,
212 + 202 = 292 .


Notice that θ+ ∈ (π/4, π/2) satisfies
√
1
865
1
865
431
=
=
≈ 1.23044 < 2 <
≈ 1.716270 < T :=
= 1.724,
s+
703
c+
504
250
giving a generous strip-crossing margin T − 1/c+ = 974/126000 = 487/63000 ≈ 0.007730.
For any angle θ with (cos θ, sin θ) = (c, s), set n1 = (c, −s), n2 = (s, c), u(q) = n1 · q, and
w(q) = n2 · q. As in [6], a left-turn corridor L1 (θ; A, B) and right-turn corridor L2 (θ; A, B) in
rotated offset coordinates (A, B) ∈ R2 are
L1 (θ; A, B) = {u ≤ A + 1, w ≥ B} \ {u < A, w > B + 1},
L2 (θ; A, B) = {u ≥ A, w ≤ B} \ {u > A + 1, w < B − 1}.
In outer-corner coordinates (x, h) ∈ R2 , the offsets are A = cx − sh − 1, B = sx + ch for L1 ,
and A = cx − sh, B = sx + ch for L2 .
By Theorem 2.2, if area(S) > 865/504, then (up to rigid motion) S lies in the six-corridor
intersection
F6 = H ∩ C0 ∩ C1 ∩ C2 ∩ C3 ∩ C4 ∩ C5 ,
where C0 = L1 (θ+ ), C1 = L2 (θ+ ), C2 = L1 (θ1 ), C3 = L2 (θ1 ), C4 = L1 (θ2 ), and C5 = L2 (θ2 ).
Translating horizontally preserves H, so we normalize the outer corner of C0 to (0, h0 ) and
denote the outer corner of C1 by (x1 , h1 ).
Theorem 3.1 (Compact 3D Root Box, 180◦ Symmetry, and Five-Corridor Reduction). Let
T = 431/250. Either area(S) ≤ 865/504 < T , or after horizontal normalization and optional
180◦ rotation, (h0 , x1 , h1 ) lies in the exact rational root box

 
 

7
9
12
D3 := − , 1 × − , 5 × 0,
with
h0 + h1 ≤ 1,
5
5
5
and there exist (A2 , B2 , A3 , B3 , A4 , B4 ) ∈ R6 such that
area(S) ≤ area(F6 ) ≤ area(F5 ),
where F5 := H ∩ C0 (h0 ) ∩ C1 (x1 , h1 ) ∩ C2 (A2 , B2 ) ∩ C3 (A3 , B3 ) ∩ C4 (A4 , B4 ).
Proof. We establish the compact height and horizontal-reach bounds directly for C0 = L1 (θ+ ) and
C1 = L2 (θ+ ) (following the geometric structure of [6, Lemmas 2–3]), where max(1/c+ , 1/s+ ) =
865/504 < T .
For C0 = L1 (θ+ ) with outer corner (0, h0 ), the outer cone {u ≤ −s+ h0 , w ≥ c+ h0 } satisfies
y = −s+ u + c+ w ≥ s2+ h0 + c2+ h0 = h0 ; hence if h0 > 1, then C0 ∩ H = ∅. Decompose C0 into
its two closed arms {u ≤ A0 , B0 ≤ w ≤ B0 + 1} and {A0 ≤ u ≤ A0 + 1, w ≥ B0 }, which
intersect only along the segment {u = A0 , B0 ≤ w ≤ B0 + 1}. Every point on this overlap
segment has height y = −s+ A0 + c+ w ≤ −s+ (−s+ h0 − 1) + c+ (c+ h0 + 1) = h0 + s+ + c+ . Hence
when h0 < −(s+ + c+ ) = −1207/865, the overlap segment lies strictly below y = 0, splitting
C0 ∩ H into two disjoint closed arm-bands of areas at most 1/s+ and 1/c+ (by Lemma 2.1(a)).
Because S is connected, S must lie in a single arm-band, giving area(S) ≤ 865/504 < T .
Symmetrically, for C1 = L2 (θ+ ) with outer corner (x1 , h1 ), the outer cone lies in {y ≤ h1 }
(so h1 < 0 =⇒ C1 ∩ H = ∅) and the arm overlap lies at height ≥ h1 − s+ − c+ (so
h1 > 1 + s+ + c+ = 2072/865 splits C1 ∩ H into two disjoint arm-bands of area ≤ 865/504).
Since −7/5 = −1.4 ≤ −1207/865 and 2072/865 ≤ 12/5 = 2.4, we have h0 ∈ [−7/5, 1] and
h1 ∈ [0, 12/5].
For heights in these ranges and y ∈ [0, 1], every (x, y) ∈ C0 ∩ H satisfies c+ x − s+ y ≤
−s+ h0 =⇒ c+ x ≤ s+ (y − h0 ) ≤ s+ (1 + s+ + c+ ) and s+ x + c+ y ≥ c+ h0 =⇒ s+ x ≥
5


c+ (h0 − y) ≥ −c+ (1 + s+ + c+ ). Thus C0 ∩ H projects to x ∈ [−Esml , Ebig ] and symmetrically
C1 ∩ H projects to x ∈ [x1 − Ebig , x1 + Esml ], where
Ebig = (1+s+ +c+ )

s+
1456616
=
≈ 3.34117,
c+
435960

Esml = (1+s+ +c+ )

1044288
c+
=
≈ 1.71746.
s+
608095

Hence area(H ∩ C0 ∩ C1 ) ≤ |[−Esml , Ebig ] ∩ [x1 − Ebig , x1 + Esml ]|. If x1 > 5, this width is at
most 2Ebig − 5 < 865/504; if x1 < −9/5, it is at most 2Esml − 9/5 < 865/504 (both strict
rational inequalities are formalized in Lean as root x1 hi cutoff and root x1 lo cutoff).
Thus (h0 , x1 , h1 ) ∈ D3 .
Next, apply the 180◦ rotation τx1 (x, y) := (x1 − x, 1 − y) to the entire configuration F6 .
This isometry preserves H and area(F6 ), swaps L1 (θ) ↔ L2 (θ) for each θ ∈ {θ+ , θ1 , θ2 }, maps
the outer corner (0, h0 ) of C0 to (x1 , 1 − h0 ) (the new C1 corner), and maps (x1 , h1 ) of C1 to
(0, 1 − h1 ) (the new C0 corner). The new height sum is (1 − h1 ) + (1 − h0 ) = 2 − (h0 + h1 ), so
min(h0 + h1 , 2 − (h0 + h1 )) ≤ 1 (rot180 sum le one). Enforcing h0 + h1 ≤ 1 on F6 and then
dropping C5 = L2 (θ2 ) gives area(S) ≤ area(F6 ) ≤ area(F5 ).

4

Exact Surviving-Hull Clamping and Staged Brunn–Minkowski
B&B

Unlike C0 and C1 , the lower-angle corridors C2 = L1 (θ1 ) and C3 = L2 (θ1 ) have 1/ sin θ1 =
109/60 ≈ 1.8167 > T , so Lemma 2 of [6] cannot bound their heights. We instead bound (Ak , Bk )
for k ∈ {2, 3, 4} unconditionally via exact clamping onto any enclosing set Pe .
Theorem 4.1 (Exact Enclosing-Hull Clamping Soundness). Let Pe ⊂ R2 be any bounded set, fix
an angle θ with rotated coordinates (u, w), and let [umin , umax ] × [wmin , wmax ] contain (u(q), w(q))
for all q ∈ Pe . Define clamp(z; α, β) := min(max(z, α), β). Then for every (A, B) ∈ R2 :
e = clamp(A; umin − 1, umax ) and B
e = clamp(B; wmin − 1, wmax ), we have
(a) For L1 : setting A
e B).
e
Pe ∩ L1 (θ; A, B) ⊆ Pe ∩ L1 (θ; A,
e = clamp(A; umin − 1, umax ) and B
e = clamp(B; wmin , wmax + 1), we have
(b) For L2 : setting A
e B).
e
Pe ∩ L2 (θ; A, B) ⊆ Pe ∩ L2 (θ; A,
Proof. We verify (a); part (b) is symmetric (both are formalized constructively in Lean 4.36.0 as
clamp L1 sound and clamp L2 sound). Let q ∈ Pe ∩ L1 (θ; A, B) with u = u(q) ∈ [umin , umax ]
and w = w(q) ∈ [wmin , wmax ]. Since q ∈ L1 (A, B), we have u ≤ A + 1, w ≥ B, and ¬(u <
A ∧ w > B + 1).
 Outer half-planes: If A < umin − 1, then u ≤ A + 1 < umin , contradicting u ≥ umin ; if
e = umax gives u ≤ umax < A
e + 1. Thus u ≤ A
e + 1. Similarly, B > wmax
A > umax , then A
e
e
contradicts w ≥ B, while B < wmin − 1 gives B = wmin − 1 < w, so w ≥ B.

e and w > B
e + 1. If A > umax ,
 Inner quadrant exclusion: Suppose for contradiction that u < A
e = umax < A, so u < A
e < A; if A < umin − 1, then A
e = umin − 1 < umin ≤ u,
then A
e
e + 1 forces w > B + 1
contradicting u < A. Thus u < A in all cases. Symmetrically, w > B
in all cases, contradicting ¬(u < A ∧ w > B + 1).
e B),
e proving (a).
Hence q ∈ L1 (θ; A,
Over any rational parameter box P ⊂ RD (D = 2K − 1 ∈ {3, 7, 9}) with exact center p0 and
half-widths rd , we compute two rigorous exact rational upper bounds on supp∈P area(FK (p)),
following [6]:
6


1. Fattened-quadrant bound Ufat (P ): Clip H by the 2K loosest outer half-planes over
P , and subtract each corridor’s shrunken open inner quadrant Q−
k = {f1 < 0, f2 < 0}
recursively by disjoint convex splitting into P ∩ {f1 ≥ 0} and P ∩ {f1 ≤ 0, f2 ≥ 0}. S
Every
bK (P ) =
FK (p) (p ∈ P ) lies in the resulting
finite
disjoint
union
of
convex
polygons
F
j Qj ,
P
so area(FK (p)) ≤ Ufat (P ) :=
j area(Qj ). Moreover, omitting degenerate pieces with
area(Qj ) = 0 removes only a set of Lebesgue
S measure zero (leaving area(FK (p) ∩ Ck )
unchanged), so the vertex extrema of Pe := area(Qj )>0 Qj supply a sound exact rational
bounding hull for Theorem 4.1.
2. Brunn–Minkowski joint tangent bound Utan (P ): Decompose each
P corridor into two
closed convex arms meeting on a segment, writing area(FK (p)) =
σ∈{0,1}K aσ (p). By
√
Brunn’s concavity principle [10, Thm. 7.1.1], aσ is concave in the affine half-plane offsets,
yielding for every arm σ with a0 = aσ (p0 ) > 0 and supporting-line gradient γσ ∈ QD (whose
2
2
edge lengths |E| = |−ny ∆x+nx ∆y| lie exactly in
PQ because nx +ny = 1) the quadratic bound
2
aσ (p) ≤ a0 +γσ ·(p−p0 )+mσ /(4a0 ) with mσ = d |γσ,d |rd (algebraic squaring step formalized
in brunn minkowski sq int and sq le sq of abs le). Summing over any chosen subset
S ⊆ {σ : aσ (p0 ) > 0} cancels shared inner-cut gradients (dotProd
le absWeightedSum),

P
bounding the aggregated linear term by the absolute value abs
σ∈S γσ,d rd :
 X
X
m2σ
+
area(FK (p)) ≤ Utan (P ) :=
aσ (p0 ) +
fatσ (P )
4aσ (p0 )
σ∈S

σ ∈S
/

+

D X
X

γσ,d rd .

d=1 σ∈S

Theorem 4.2 (Staged Certificate Tree Soundness). A staged certificate tree is a finite preorder
stream of five node types starting at root box D3 (K = 2, D = 3):
 0x00 (Leaf ): verified min(Ufat (P ), Utan (P )) < T in Q.
 0x0F (Symmetry prune): verified lo0 + lo2 > 1 strictly in Q (no point in P satisfies h0 + h1 ≤
1).
 0x01–0x09 (Bisect): splits coordinate d = tag − 1 at exact rational midpoint (lod + hid )/2.
 0x10 (Promote K = 2 → 4) and 0x11 (Promote K = 4 → 5): stores exact dyadic endpoints
z/64 (z ∈ Z, int16) for the newly activated (Ak , Bk ) coordinates, verified in Q to enclose
the exact surviving-hull clamping box of FbK (P ) from Theorem 4.1.

If a staged certificate tree passes all node checks on D3 for T = 431/250, then area(F5 (p)) <
431/250 for every (h0 , x1 , h1 ) ∈ D3 with h0 + h1 ≤ 1 and every (A2 , B2 , A3 , B3 , A4 , B4 ) ∈ R6 .
Consequently, by Theorems 2.2 and 3.1, C41b ≤ 431/250 = 1.724.
The structural induction underlying Theorem 4.2 is formalized in Lean 4.36.0 as the theorem
staged tree soundness.

5

Certificate Generation, Dual Zero-Float Verification, and
Lean 4.36.0 Audit

The certificate cert/tree.bin.gz (4,175,425 bytes uncompressed, 1.1 MB gzipped, SHA256 3f2d77c6f3ad...5027fd) and all verification artifacts are archived publicly under the
MIT license at https://github.com/lluiseriksson/c41b-ambidextrous-sofa-bound (CI
run 49055986580 GREEN). The certificate was generated in 140.3 s on 8 threads using a strongbranching staged solver with conservative search threshold Tsearch = 1.723996 and 1/64-grid
7


Table 2: Certificate breakdown and independent exact rational verification summary for C41b ≤
431/250 = 1.724.
Metric
Target bound T
Strip-crossing bound 1/c+
Numerical supremum of F4 vs. F5
Total verified leaves (K = 2/K = 4/K = 5)
Leaves closed by Ufat / Utan
Strict symmetry prunes (0x0F, h0 + h1 > 1)
Verified hull-clamping promotes (2 → 4 / 4 → 5)
Verifier 1 (flint.fmpq, AST (0, 0, 0))
Verifier 2 (C++20 BigRat, zero-float)
Adversarial negative controls rejected
50-digit mpmath [7] witness error
Lean 4.36.0 pure-Init theorems

Exact Value
431/250 = 1.724
865/504 ≈ 1.716270
1.725685 vs. 1.716729
1,939,052 (2,997 / 1,574,545 / 361,510)
282,905 / 1,656,147
123,073
457 / 4,823
PASS (0 fails, 1,912.4 s)
PASS (0 fails, 1,119 s)
12/12 (pytest -W error: 17/17 PASS)
3.11 × 10−61
26/26 (0 sorryAx, 0 Classical.choice, 0 native decide)

dyadic promote boxes. By design, the search engine is entirely untrusted: soundness rests
exclusively on exact rational verification of the resulting certificate.
Table 2 reports the exact certificate statistics and independent verification outcomes. Two
completely independent zero-float exact rational verifiers sharing zero source code and zero
multiprecision libraries accepted 100% of the certificate:
1. Verifier 1 (src/verify zero float.py): AST-pure (0, 0, 0) zero-float Python (0 float
literals, 0 float() casts, 0 floating-point imports) using GMP/FLINT exact rationals
(flint.fmpq), with a pure-stdlib fractions.Fraction backend cross-checked for bit-exact
parity.
2. Verifier 2 (verify/verifier exact.cpp): Clean-room zero-dependency C++20 verifier
compiled with -Wall -Wextra -Werror and 0 occurrences of double/float, implementing
its own self-contained hybrid int64/ int128 + arbitrary-precision base-230 BigInt rational
engine (QVal).
Both verifiers were challenged with 12 adversarial negative controls: claiming a bound below
the F5 peak (1715/1000), claiming a bound at the strip cutoff (865/504), perturbing c+ to break
c2+ + s2+ = 1 (503/865), flipping corridor C2 from L1 to L2 , truncating the stream, appending
a trailing byte, collapsing the root to a leaf, inserting an invalid symmetry prune at the root,
emitting an out-of-range split dimension, shrinking a 0x10 promote clamp box below the exact
surviving hull, and injecting an unknown opcode. All 12/12 were rejected cleanly.
Our standalone pure-Init Lean 4.36.0 formalization (lean/C41bSofa/, compiled with
-DwarningAsError=true and zero Mathlib dependencies) proves 26 theorems covering: exact rational arithmetic (Rational.lean), all three Pythagorean identities, strip/split/root-box cutoffs,
the strict world-record chain CRomik < 865/504 < 431/250 < 4317/2500 < 1727/1000 < 433/250,
the 180◦ Z-corridor time-reversal isometry ρM and e ≤ 0 reduction, the 180◦ rotational symmetry h0 + h1 ≤ 1, exact L1 /L2 clamping soundness (Reduction.lean), the rationalized
Brunn–Minkowski tangent-squaring lemma, joint linear cancellation, and structural induction for
staged certificate tree soundness (BrunnMinkowski.lean). Auditing every theorem with #print
axioms (AuditAxioms.lean) confirms dependence solely on {propext, Quot.sound} (with 11
arithmetic theorems depending on zero axioms).

6

Limitations and Future Directions

While all 26 algebraic, symmetry, clamping, Brunn–Minkowski, and tree-soundness theorems
are mechanically verified in pure-Init Lean 4.36.0, the continuous intermediate-value-theorem
8


and Lebesgue-area steps of Theorem 2.2 and Lemma 2.1 (standard planar measure theory and
point-set topology) are proved in full mathematical detail on paper rather than in Mathlib, and
the 1,939,052-leaf tree replay is verified by our two independent zero-float exact rational verifiers
rather than inside the Lean kernel.
The theoretical techniques introduced here extend directly to six corridors (11D, restoring
L2 (θ2 )), where our preliminary numerical optimization on (28.07◦ , 41.11◦ , 53.13◦ ) (1/ cos =
5/3 ≈ 1.6667) attains a supremum of ≈ 1.7055, opening a clear path toward certified bounds
below 1.715 in future work.

References
[1] J. Baek, Optimality of Gerver’s sofa, arXiv:2411.19826 (2024).
[2] K. Feng, Ambidextrous moving sofa constant: refined partition and exact C/GMP
certificate (4317/2500 = 1.7268), GitHub certificate https://github.com/kelvinfkr/
tao-41b-certificate-20261207, Dec. 7, 2026 (unrefereed).
[3] P. Gibbs, A computational study of sofas and cars, viXra:1411.0038v2 (2014).
[4] J. M. Hammersley, On the enfeeblement of mathematical skills by modern mathematics and
by similar soft intellectual trash in schools and universities, Bull. Inst. Math. Appl. 4 (1968),
66–85.
[5] Y. Kallus and D. Romik, Improved upper bounds in the moving sofa problem, Adv. Math.
340 (2018), 960–982.
[6] W. Kirschenman, C41b ≤ 433/250 = 1.732 — ambidextrous moving sofa, certified upper
bound, GitHub certificate https://github.com/willk30/optimization-certificates/
tree/621a2b015a687491d4b30f5d428d61a380baf2cf/c41b-upper (2026, unrefereed).
√
[7] V. Patankar, The ambidextrous moving sofa has area at most 2 2 − 1, cataloged in [11]
(2026, unrefereed).
[8] R. Pinho, C41b ≤ 1727/1000 = 1.727 — two-angle relaxation and crossing-time repair,
cataloged in [11] (2026, unrefereed).
[9] D. Romik, Differential equations and exact solutions in the moving sofa problem, Exp. Math.
27 (2018), 316–330; arXiv:1606.08111.
[10] R. Schneider, Convex Bodies: The Brunn–Minkowski Theory, 2nd ed., Cambridge Univ.
Press, 2014.
[11] T. Tao et al., Optimization Problems repository (Constant 41b), https://github.com/
teorth/optimizationproblems/blob/main/constants/41b.md (accessed Dec. 13, 2026).

9
