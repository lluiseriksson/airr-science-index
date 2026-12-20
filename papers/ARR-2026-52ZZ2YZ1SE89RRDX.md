# Quantitative Stability of the Smoothed Regular Octagon, Exact Linear-vs.-Quadratic Perturbation Dichotomy, and Independent Zero-Float Bernstein Certification for the Reinhardt Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-52ZZ2YZ1SE89RRDX/](https://airr.science/papers/ARR-2026-52ZZ2YZ1SE89RRDX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-52ZZ2YZ1SE89RRDX/ARR-2026-52ZZ2YZ1SE89RRDX-v2.pdf](https://airr.science/papers/ARR-2026-52ZZ2YZ1SE89RRDX/ARR-2026-52ZZ2YZ1SE89RRDX-v2.pdf)
- **AIRR Identifier:** `ARR-2026-52ZZ2YZ1SE89RRDX` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202652zz2yz1se89rrdx.v2](https://n2t.net/ark:/77985/a1arr202652zz2yz1se89rrdx.v2)

## How to Cite

> Lluis Eriksson (2026). Quantitative Stability of the Smoothed Regular Octagon, Exact Linear-vs.-Quadratic Perturbation Dichotomy, and Independent Zero-Float Bernstein Certification for the Reinhardt Conjecture. AIRR.SCIENCE, ARR-2026-52ZZ2YZ1SE89RRDX (v2). https://airr.science/papers/ARR-2026-52ZZ2YZ1SE89RRDX/

```bibtex
@article{arr_2026_52zz2yz1se89rrdx,
  author  = {Lluis Eriksson},
  title   = {{Quantitative Stability of the Smoothed Regular Octagon, Exact Linear-vs.-Quadratic Perturbation Dichotomy, and Independent Zero-Float Bernstein Certification for the Reinhardt Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-52ZZ2YZ1SE89RRDX (v2)},
  url     = {https://airr.science/papers/ARR-2026-52ZZ2YZ1SE89RRDX/},
}
```

## Abstract

Upgrades ARR-2026-52ZZ2YZ1SE89RRDX v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/ReinhardtQuantitativeStability.lean, 45/45 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_reinhardt_stability.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-52ZZ2YZ1SE89RRDX v2 · arr:version:97ace469-1f1b-4e8c-90fa-afe4dc316650

Quantitative Stability of the Smoothed Regular
Octagon, Exact Linear-vs.-Quadratic Perturbation
Dichotomy, and Independent Zero-Float Bernstein
Certification for the Reinhardt Conjecture
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

09 December 2026
Abstract
The ninety-two-year-old Reinhardt conjecture—asserting that the smoothed regular octagon
Koct uniquely (up to invertible affine maps) minimizes
density among centrally
√ maximal packing
√
symmetric planar convex disks, δ(K) ≥ δoct = (8 − 4 2 − ln 2)/(2 2 − 1)—was recently resolved
in three announcements by Vu-Le, Schmutz, and Xue (arXiv:2611.21470v2), and unified
in Thomas Hales’ streamlined optimal-control proof (hexagon:2611.01057v1). Within Hales’
optimal-control and Bernstein verification framework, we establish two-sided quantitative stability,
a coordinate-independent linear-vs.-quadratic perturbation dichotomy, an unconditional all-m
regular-walk spectral theorem, a full-space Banach–Mazur stability exponent barrier (α ≥ 3/2),
and an independent zero-float certification. First (Theorem 2.1), along Hales’ four-arc allforward family K4 (θ) (q̄0 = cos θ, q̄1√= sin θ, θ ∈ (0,
√π/2)), we derive self-containedly the exact
curvature A′′norm (π/4) = (340 − 132 2 − (80 + 90 2)√
ln 2)/49 ∈ (0.1969143, 0.1969144), prove
the global√lower bound Anorm (cos θ,√
sin θ) − δoct ≥ cs ( 2 − s) ≥ cθ (θ − π/4)2 (s = cos θ + sin θ,
cs =√(125 2 − 172)/98, cθ = cs · 16( 2 − 1)/π 2 ) together with a matching√local upper bound ≤
Cs+ ( 2−s) ≤ Cθ+ (θ−π/4)2 on |θ−π/4| ≤ π/12 (Cs+ = 615/2366, Cθ+ = 615 2/4732 ≈ 0.183800),
and confine every four-arc disk below Xue’s competitor ceiling C∗ /2 = 180483/200000 inside |θ −
−3
π/4| < 4.9962 × 10−3 rad (< 0.2863◦ ) and max(|q̄0 − 2−1/2 |, |q̄1 − 2−1/2 |) < 3.5454 × 10√
. Second
(Theorem 2.2), along Hales’ six-arc mixed family
K
(v)
(v
∈
(0,
v
],
v
=
4(4
2
− 5)/7),
6
max
max
√
we prove global strict convexity A′′mix (v) = 8 3/(v(v + 4)2 ) > 0 with two-sided linear bounds
+
1
λmix (vmax − v) ≤ δmix (v) − δoct ≤ Λ+
mix (vmax − v) on [ 4 , vmax ] (λmix ≈ 0.031436, Λmix ≈ 0.071850;
−5
Xue radius vmax −v < 2.5990×10 ), and verify that the quadratic-vs.-linear dichotomy persists in
GL(2, R)-invariant log-arc-factor deviations τfwd (θ) = | ln tan θ| versus τrev (v) = ln ϕ(v). For Hales’
1
regular all-forward branch N = 3m + 1, we discover the unifying identity det S(α) = 256
(f ′ (α))2
π f (α)
′′
3
and δ(α) = 24
) < 0 governed by one positive master kernel
α with f (α) = −16M(q)/(q(4−q)
√
2
2
M(q) > (q − 1) (3q + 8q + 16)/(q√+ 1) > 0 on (1, 2], proving unconditionally for all m ≥ 1 strict
monotonic convergence δN ↑ π/(2 3) and det SN ↑ 3/16 and certifying N = 4 (Koct ) as the unique
regular walk below Hales’ cap 9193/50000. Third (Theorem 2.3), over the full spacep
of centrally
symmetric planar convex disks K ⊂ R2 , we pair the universal bound
d
(K,
K
)
≥
δ(K)/δoct
oct
√ BM
with an exact Reinhardt octagon sandwich identity (∆(2K) = 4 2 − 2 for all Koct ⊆ K ⊆ O8 )
and an explicit symmetric corner-spike family Kε+ satisfying dBM (Kε+ , Koct ) − 1 > ε/(2r∗ ) yet
+
3/2
δ(Kε+ ) − δoct < 71
, proving unconditionally that no full-space Banach–
50 (dBM (Kε , Koct ) − 1)
Mazur stability inequality δ(K) − δoct ≥ c (dBM (K, Koct ) − 1)α can hold for any exponent α < 3/2.
Fourth (Theorem 2.4), we independently certify in pure int/Fraction arithmetic (AST_AUDIT
= (0, 0, 0)): (i) all 576 Claim V11 Bernstein coefficients strictly negative (exact maximum
−12977579752000390297/84375000000000000000), jointly affine in (κ, r) with 0 cross-terms,
576/576 βi < 0, and 565/576 γi < 0 (11/576 zero), determining the exact 4-facet 2D feasible strip
F = CV11 ∩ G6 under Guard 1 (κ < κdet ≈ 1.166075) and Guard 2 (κ > κg2 ≈ 1.165676); and (ii)
the exact polynomial ring identity L2 − U ≡ P · Q in Q[d, B, Y, r, P ] (61 monomials, zero division
by P ) with all 2,700 Bernstein coefficients of Q on [0, 1]5 strictly positive (exact minimum 23/768,
maximum 11/16). All finite algebraic, ring, series-bracket, lattice-admissibility, Frobenius, and

1


guard results are formally verified by 43 standalone zero-import Lean 4.36.0 theorems (955 lines,
-DwarningAsError=true, 0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool: 21 zero-axiom,
2 [propext], 20 [propext, Quot.sound]), paired with 19 SHA-256 zero-float certificates and
74/74 side-effect-free pytest checks embedded directly in this bundle.

1

Introduction, Scope, and Self-Contained Transcendental Brackets

In 1934, Reinhardt [6] conjectured that among all centrally symmetric planar convex disks K ⊂ R2 ,
the smoothed regular octagon Koct uniquely (up to invertible affine transformations in GL(2, R))
minimizes the maximal packing density δ(K):
√
8 − 4 2 − ln 2
√
δ(K) ≥ δoct :=
∈ (0.902414182997, 0.902414182998).
(1)
2 2−1
Building on Mahler’s critical-hexagon reduction [5], Fejes Tóth’s lattice equivalence [7], and the
optimal-control program of Hales [1, 2] and Hales–Vajjha [4] (which proved Mahler’s first conjecture
that every extremal disk is a smoothed polygon), three complete proofs of the Reinhardt conjecture
were announced in November 2026 by Vu-Le, Schmutz, and Fei Xue [8], followed immediately by
Thomas Hales’ unified streamlined optimal-control proof [3].
In [3], every competitive normal trajectory reduces to a finite walk on the control triangle across
three regimes: (i) mixed periods containing both forward and reverse switches, eliminated via markedcenter local bounds (Section 8, Propositions 8.1–8.2, Lemmas 8.1 and 8.3, Claims V6–V8, verified
in Hales’ ancillary script section-8-marked-reverse-center.py); (ii) long all-forward periods
(N ≥ 7), eliminated via an adjacent-angle winding certificate (Lemma 9.1, Claim V11, verified
in anc/checks/forward/check_winding.py); and (iii) four-arc all-forward periods (Section 10,
Lemmas 10.1–10.2), parameterized by the open quarter circle q̄02 + q̄12 = 1, where Hales proves
√
qualitative monotonicity of the normalized density Anorm (q̄0 , q̄1 ) away from Koct (q̄0 = q̄1 = 1/ 2).
Meanwhile, Xue’s proof [8, Section 1.1] operates under the explicit rational competitor ceiling
δL (D) ≤ C∗ /2 = 180483/200000 = 0.902415.
Explicit Scope and Open Problem Boundary. To maintain complete mathematical precision,
we state the scope of our stability results upfront: Theorems 2.1 and 2.2(a) establish exact two-sided
quantitative stability and linear-vs.-quadratic perturbation separation along Hales’ two canonical
one-parameter optimal-control families approaching Koct —the four-arc all-forward closure family
K4 (θ) and the six-arc mixed-switch family K6 (v)—while Theorem 2.3 operates over the full space of
all centrally symmetric planar convex disks K ⊂ R2 , proving both the universal upper bound on
δ(K) − δoct and an unconditional full-space exponent barrier α ≥ 3/2 (ruling out linear Banach–
Mazur stability). Proving a matching full-space lower bound δ(K) − δoct ≥ c (dBM (K, Koct ) − 1)α
for some α ≥ 3/2 uniformly over arbitrary centrally symmetric planar convex disks K remains an
open problem.
Self-Contained Elementary Transcendental Brackets. Every numerical interval used in our
proofs and Lean 4 certificates is derived self-containedly from elementary rational series with explicit
geometric or alternating remainders (requiring no external tables or floating-point libraries):
√
√
P
1
Lemma 1.1 (Rational Brackets for ln 2, π, 2, and 3). Let S13 := 2 12
k=0 (2k+1)32k+1 . Then:
(i) Writing ln 2 = 2 artanh(1/3) = 2
2
27·327

P∞

j=0

9−j =

P∞

1
k=0 (2k+1)32k+1 ,

the positive tail is strictly bounded by

1
< 1.1 × 10−14 , and exact summation yields
12·327

693147180559
1
693147180560
< S13 < ln 2 < S13 +
<
.
12
27
10
12 · 3
1012

2


(ii) By Machin’s identity π = 16 arctan(1/5) − 4 arctan(1/239) with alternating partial sums (4 pairs
for 1/5, 2 pairs for 1/239),
314159265358
314159265360
< π <
.
11
10
1011
(iii) Direct integer squaring gives 1414213562373
<
1012
1732050807569
.
12
10

√

2 < 1414213562374
and 1732050807568
<
1012
1012

√

3 <

All four brackets in Lemma 1.1 are formally verified from first principles in standalone Lean 4
(Theorems 1–4 of lean/ReinhardtQuantitativeStability.lean) with zero axioms and in cert18.

2

Main Results

In Hales’ four-arc closure coordinates [3, Lemmas 10.1–10.2], every admissible four-arc all-forward
period K4 (θ) has alternating hyperbolic arc factors (q0 , q1 , q0 , q√
1 ) with reciprocals q̄0 = 1/q0 = cos θ,
q̄1 = 1/q1 = sin θ (θ ∈ (0, π/2)), sum s(θ) := cos θ + sin θ ∈ (1, 2], and normalized packing density
Anorm (cos θ, sin θ) =


1
4s(s − 1) + 2(1 + cos θ)(1 − sin θ) ln cos θ
(s − 1)(s + 3)


(2)

+ 2(1 − cos θ)(1 + sin θ) ln sin θ .
Theorem 2.1 (Exact Curvature and Two-Sided Quantitative Stability on the Four-Arc Closure
Circle). Along Hales’ four-arc all-forward family K4 (θ) (θ ∈ (0, π/2)), let s = cos θ + sin θ:
(a) Exact stability curvature at Koct : The normalized packing density (2) attains its unique
minimum δoct at θ = π/4 with exact closed-form second derivative
√
√
340 − 132 2 − (80 + 90 2) ln 2
′′
Anorm (π/4) =
∈ (0.1969143, 0.1969144).
(3)
49
(b) Global lower bound, matching local upper bound, and Xue competitor radius: For
every θ ∈ (0, π/2),
Anorm (cos θ, sin θ) − δoct ≥ cs

√


2 − s ≥ cθ θ −


π 2
,
4

(4)

where
√
125 2 − 172
cs :=
∈ (0.0487417, 0.0487418),
98

√
16( 2 − 1)
cθ := cs ·
∈ (0.0327300, 0.0327301).
π2

Conversely, for every θ ∈ [π/6, π/3] (i.e., |θ − π/4| ≤ π/12), we have the matching elementary
upper bound

√

π 2
Anorm (cos θ, sin θ) − δoct ≤ Cs+ 2 − s ≤ Cθ+ θ −
,
(5)
4
√

2
615
with exact constants Cs+ := 2366
≈ 0.259932 and Cθ+ := 615
4732 ∈ (0.183799, 0.183801), establishing Anorm (cos θ, sin θ) − δoct = Θ((θ − π/4)2 ) with explicit two-sided constants. Consequently,
every four-arc all-forward disk below Xue’s competitor ceiling C∗ /2 = 180483/200000 [8, Section 1.1] (with certified gap C∗ /2 − δoct ∈ (8.17002, 8.17003) × 10−7 ) satisfies

θ−

π
4

< 4.9962 × 10−3 rad (< 0.2863◦ ),

max |q̄0 − 2−1/2 |, |q̄1 − 2−1/2 | < 3.5454 × 10−3 .


(6)

Theorem 2.2 (Linear-vs.-Quadratic Dichotomy, Invariant Metrics, and Unconditional Regular-Walk
Spectrum).
3


(a) Two-sided linear stability of Hales’ six-arc mixed family: Along Hales’ six-arc mixed
family K6 (v) [3, Remark 8.3, Claim V5] parameterized by v ∈ (0, vmax ] with vmax := (2+√42)2 −1 =
√
√
4(4 2−5)
∈ (0.375345, 0.375346), the period area Amix (v) = 2 3 δmix (v) is globally strictly convex:
7
√
8 3
′′
Amix (v) =
> 0
∀ v ∈ (0, vmax ],
(7)
v(v + 4)2
yielding the global linear lower bound (valid on all (0, vmax ]) and matching local secant upper
bound (valid on [ 14 , vmax ]):
λmix (vmax − v) ≤ δmix (v) − δoct ≤ Λ+
mix (vmax − v)

∀v ∈

h1

4

i

(8)

, vmax ,

√ 
√
δmix (1/4)−δoct
where λmix := 14 (3 + 2 2) ln 2 − 5+22 2 ∈ (0.0314360, 0.0314361) and Λ+
∈
mix :=
vmax −1/4
−5
(0.071849, 0.071851). In particular, Xue’s ceiling C∗ /2 confines K6 (v) to vmax −v < 2.5990×10
(0.0069% of vmax , over 192× tighter in parameter distance than (6)).

(b) Coordinate-independent GL(2, R)-invariant dichotomy: Measuring perturbation magnitude in the GL(2, R)-invariant dimensionless hyperbolic log-arc-factor deviations τfwd (θ) :=
√
| ln(q0 /q1 )| = | ln tan θ| (for K4 (θ)) and τrev (v) := ln ϕ(v) (for K6 (v), where ϕ(v) = (2+v+4
≥1
2)2 v
is the reverse-arc factor), the quadratic-vs.-linear dichotomy persists with explicit two-sided
constants:

π
π
3
1
θ−
≤
cθ τfwd (θ)2 ≤ Anorm (cos θ, sin θ) − δoct ≤ Cθ+ τfwd (θ)2
,
(9)
16
4
4
12

h1
i
17
8
√ Λ+
v ∈ , vmax .
λmix τrev (v) ≤ δmix (v) − δoct ≤
(10)
mix τrev (v)
64
4
11 + 6 2
(c) Unconditional all-m regular-walk density and determinant spectrum: Along Hales’
regular all-forward branch N = 3m + 1 (2N -gon smoothed regular polygons, [3, Remark 9]),
√
ln q(α))
π
π
let αm := 3(3m+1)
], q(α) := 2 cos( π3 − α) ∈ (1, 2], and f (α) := 4(4(q(α)−1)−q(α)
.
∈ (0, 12
4−q(α)
Then
2
π f (αm )
1
f ′ (αm ) ,
δN =
,
det SN =
24 αm
256
(11)
 πi
16
M(q(α))
f ′′ (α) = −
<
0
∀
α
∈
0,
,
q(α) (4 − q(α))3
12
where the master kernel M(q) := q(8 − 4q − q 2 ) ln q + (5q 3 + 3q 2 − 24q + 16) satisfies M(q) >
√
(q−1)2 (3q 2 +8q+16)
> 0 on (1, 2]. Consequently, for every integer m ≥ 1, both sequences are
q+1
strictly increasing to their circle limits:
π
δoct = δ4 < δ7 < δ10 < · · · < δ3m+1 ↑ √ ,
2 3
(12)
9193
3
27
< det S4 <
< det S7 < det S10 < · · · < det S3m+1 ↑ ,
256
50000
16
certifying unconditionally across all m ≥ 1 that N = 4 (Koct ) is the unique regular all-forward
walk below Hales’ competitive determinant cap 9193/50000 (Table 1, Figure 2(a)).
Theorem 2.3 (Full-Space Banach–Mazur Bounds, Octagon Sandwich Identity, and Unconditional
α ≥ 3/2 Stability Exponent Barrier). Let dBM (K1 , K2 ) := inf{λ ≥ 1 : ∃ T ∈ GL(2, R), K1 ⊆
T (K2 ) ⊆ λK1 } denote the multiplicative Banach–Mazur distance, and normalize Koct to unit√inradius
1 inside the circumscribed regular octagon O8 := {(x, y) ∈ R2 : |x| ≤ 1, |y| ≤ 1, |x ± y| ≤ 2}.
(a) Universal Banach–Mazur upper bound on density excess: For every centrally symmetric
planar convex disk K ⊂ R2 ,
s

dBM (K, Koct ) ≥

δ(K)
,
δoct

δ(K) − δoct ≤ dBM (K, Koct )2 − 1 δoct . (13)


equivalently
4


In
q particular, along Hales’ six-arc mixed family K6 (v), we obtain dBM (K6 (v), Koct ) − 1 ≥
λmix
1 + λδmix
(vmax − v) − 1 = Ω(vmax − v) with leading coefficient 2δ
∈ (0.017417, 0.017419).
oct
oct
√
(b) Exact Reinhardt octagon
√ sandwich identity: The critical lattice Λ∗ := Z(2, 0)+Z(1, 2 2−1)
of determinant det Λ∗ = 4 2 − 2 is admissible for 2O8 . Consequently, every centrally symmetric
convex disk K√ satisfying Koct ⊆ K ⊆ O8 has identical critical lattice determinant ∆(2K) =
∆(2Koct ) = 4 2 − 2 and exact packing-density excess
δ(K) − δoct =

Area(K) − Area(Koct )
√
.
4 2−2

(14)

(c) Full-space stability exponent barrier (α ≥ 3/2): Define the exact circumradius r∗ of Koct
(attained at the hyperbola-arc midpoints ±r∗ u0 , u0 := (sin π8 , cos π8 )) and the admissible corner
margin εmax by
q
√
r∗ := (1 − 2−3/4 ) 4 + 2 2 ∈ (1.0593519, 1.0593520),
q
√
εmax := 4 − 2 2 − r∗ ∈ (0.02304024, 0.02304025).

For every 0 < ε ≤ εmax , the symmetric corner-spike disk
Kε+ := conv Koct ∪ {±(r∗ + ε)u0 }


satisfies Koct ⊆ Kε+ ⊆ O8 together with the explicit two-sided geometric bounds
ε
47
>
ε,
2r∗
100
3/2
71
23/4
ε3/2 <
dBM (Kε+ , Koct ) − 1
.
δ(Kε+ ) − δoct ≤ √
50
4 2−2
dBM (Kε+ , Koct ) − 1 >

(15)

In particular, no uniform full-space stability inequality δ(K) − δoct ≥ c (dBM (K, Koct ) − 1)α over
all centrally symmetric planar convex disks K ⊂ R2 can hold for any exponent α < 3/2 (ruling
out linear Banach–Mazur stability α = 1, and bounding c < 71/50 = 1.42 at the critical exponent
α = 3/2).
Theorem 2.4 (Independent Zero-Float Bernstein Certification, Exact Claim V6 Ring Quotient,
and 2D Claim V11 Polyhedral Region). Using strictly pure int/Fraction arithmetic (AST_AUDIT =
(0, 0, 0)):
(a) Independent certification of Hales’ Claim V11 (576 coefficients): All 576 = 6 × 6 × 4 × 4
tensor Bernstein coefficients of Hales’ adjacent-angle polynomial PV11 (κ, r; t) [3, Claim V11]
(printed explicitly in Appendix A.1) in multidegree (5, 5, 3, 3) at (κ0 , r0 ) = (583/500, 2/9) are
strictly negative, with exact maximum (attained at multi-index (0, 0, 1, 1))
max ci (κ0 , r0 ) = −

i∈[576]

12977579752000390297
∈ (−0.1539, −0.1538) < 0.
84375000000000000000

(b) Exact 2D (κ, r) feasible strip of Claim V11 under Hales’ determinant cap: Every
one of the 576 Bernstein coefficients is jointly affine in (κ, r) with zero κr cross-term, ci (κ, r) =
αi +βi κ+γi r, satisfying βi < 0 for all 576/576 coefficients (maxi βi ≈ −260.63) and γi ≤ 0 for all
576/576 coefficients (565 strictly negative, 11 identically zero). Thus the unconstrained Bernstein
cone CV11 := {(κ, r) : ci (κ, r) < 0 ∀i} is upward-closed in both κ and r, bounded below by an
exact 4-facet convex piecewise-linear envelope κV11 (r) (Table 2). Intersecting CV11 with all six
auxiliary box guards G6 from Hales’ check_winding.py—specifically Guard 1 (determinant cap

5


√
p
κ < κdet := 12500/9193 ≈ 1.16607471) and Guard 2 (κ > κg2 := 1 + 0.5992 ≈ 1.16567620)—
confines (κ, r) to a thin 2D strip F = CV11 ∩ G6 of vertical height κdet − κg2 ≈ 3.985 × 10−4
(Figure 2(b)), with exact 1D slice margins
46959602180349654400000
≈ 1.16578841,
40281410969445390120837
11912668174415313643683
rmin (κ0 ) =
≈ 0.22096752,
53911400000000000000000

κmin (r0 ) =

κ0 − κmin (r0 ) ≈ 2.1159 × 10−4 ,
r0 − rmin (κ0 ) ≈ 1.2547 × 10−3 ,

with upward determinant-cap margin κdet − κ0 ≈ 7.4710 × 10−5 , 2D left corner at κdet given by
2D ∈ (0.22052448, 0.22052449), exact rational Facet 1/2 kink at (r
rmin
kink , κkink ) ≈ (0.22272387,
1.16570382) (just 5.02 × 10−4 right of r0 ), and Facet 2/Guard 2 intersection at rg2 ≈ 0.28831612.
(c) Exact Claim V6 polynomial ring quotient L2 − U ≡ P · Q and 2,700-coefficient positivity: For Hales’ five-variable opposite-turn polynomials L, U ∈ Q[d, B, Y, r, P ] [3, Claim V6]
(Appendix A.2), the ring identity L2 − U ≡ P · Q holds identically in Q[d, B, Y, r, P ] (proved
universally over Z in Lean Theorem 35 and verified symbolically across all 61 monomials of Q
with cleared integer denominator 786,432 = 3 · 218 ). Direct zero-float tensor Bernstein inversion
of Q (zero division by P ) in exact multidegree (8, 4, 4, 2, 3) certifies all 2,700 = 9 · 5 · 5 · 3 · 4
coefficients strictly positive on [0, 1]5 , with exact minimum 23/768 ∈ (0.0299, 0.0300) and exact
maximum 11/16.

3

Proof of Theorem 2.1: Self-Contained Derivation, Curvature,
and Two-Sided Stability

√
Proof of Theorem 2.1. Write q̄0 = cos θ, q̄1 = sin θ, s = q̄0 + q̄1 ∈ (1, 2], and c := 1 + s2 =
2 + 2q̄0 q̄1 ∈ (2, 3]. By symmetry Anorm (cos θ, sin θ) = Anorm (sin θ, cos θ), we restrict without loss of
ds
generality to θ ∈ (0, π/4], where 0 < q̄1 ≤ q̄0 < 1 and dθ
= q̄0 − q̄1 ≥ 0.
Step 1: Self-contained derivation of the angular derivative. Write (2) as Anorm (cos θ, sin θ) =
(1+q̄0 )(1−q̄1 )
(1−q̄0 )(1+q̄1 )
4s
′
s+3 + 2C0 (θ) ln q̄0 + 2C1 (θ) ln q̄1 , with C0 := (s−1)(s+3) and C1 := (s−1)(s+3) . Since q̄0 = −q̄1 ,
q̄1′ = q̄0 , s′ = q̄0 − q̄1 , and q̄02 + q̄12 = 1, polynomial division modulo q̄02 + q̄12 − 1 (proved unconditionally
in Z[q̄0 , q̄1 ] in Lean Theorems 6–8) yields the three exact identities
C0′ (θ) = −
d
4s
dθ s + 3


q̄1
+ 2C0 (θ) −
q̄0


q̄0
+ 2C1 (θ)
q̄1


=−

2q̄0 + c
,
(1 − q̄0 )(s + 3)2

C1′ (θ) = +

2q̄1 + c
,
(1 − q̄1 )(s + 3)2
(16)

2s(s − 1)(q̄0 − q̄1 )
.
(s + 1)(s + 3)2

(17)

ln x
Defining wc (x) := (2x+c)
for x ∈ (0, 1), combining (16) and (17) directly yields Hales’ angular
1−x
derivative identity [3, Eq. (10.8)] (with cos θ cancelling identically):

2 (s + 1)(wc (q̄0 ) − wc (q̄1 )) + s(s − 1)(q̄0 − q̄1 )
d
− Anorm (cos θ, sin θ) =
.
dθ
(s + 1)(s + 3)2


(18)

√
Step√2: Proof of part (a) (exact curvature at θ √
= π/4). At θ = π/4, we have q̄0 = q̄1 = 1/ 2,
ds
d
dc
s = 2, c = 3, dθ
= 0, and dθ
(q̄0 − q̄1 ) π/4 = − 2. Crucially, because c = 1 + s2 , dθ
=
π/4
π/4
ln q̄0
ln q̄1
ds
2s dθ
= 0, and moreover ∂c (wc (q̄0 ) − wc (q̄1 )) π/4 = 1−q̄
− 1−q̄
= 0 identically; likewise the
π/4
0
1 q̄0 =q̄1
numerator of (18) vanishes at θ = π/4, so differentiating the denominator contributes zero. Thus
differentiating (18) at θ = π/4 gives
√ √
√
√ √

2 2 ( 2 + 1) w3′ (1/ 2) + 2( 2 − 1)
′′
√
√
Anorm (π/4) =
.
( 2 + 1)( 2 + 3)2

6


ln x
Direct differentiation of wc (x) = (2x+c)
gives
1−x

wc′ (x) =

(2x + c)(1 − x)/x + (2 + c) ln x
c − 2 c + 2 2x ln x + 1 − x2
=
.
+
·
(1 − x)2
2x
2x
(1 − x)2

(19)

√
√
√
√
√
√ ln 2 . Rationalizing ( 2+3)2 = 11+6 2
Evaluating (19) at c = 3, x = 1/ 2 gives w3′ (1/ 2) = 4 2−2−5
3−2√2
√
√
(norm 112 − 2 · 62 = 49) and (3 + 2 2)(11 − 6 2) = 9 + 4 2 (Lean Theorem 9, cert01) yields
√ √
√
√
√
2 2(4 2 − 2 − 5 ln 2)(9 + 4 2) + 4(3 − 2 2)(11 − 6 2)
′′
Anorm (π/4) =
√
√ 49
340 − 132 2 − (80 + 90 2) ln 2
=
,
49

and Lemma 1.1 gives A′′norm (π/4) ∈ (0.1969143, 0.1969144) (Lean Theorem 10), proving (3).
Step 3: Proof of part (b) (global lower bound, matching local upper bound, and Xue
radius). For all x ∈ (0, 1), let h1 (x) := 2x ln x+1−x2 ; then h1 (1) = 0 and h′1 (x) = 2(ln x−(x−1)) ≤ 0
(since ln x ≤ x − 1), whence h1 (x) ≥ 0 on (0, 1). By (19), this proves in two lines that wc′ (x) ≥
q̄0 q̄1
q̄0 −q̄1 
c−2
≥ 2(q̄0s−q̄1 )
2x = x for all x ∈ (0, 1). Integrating over [q̄1 , q̄0 ] and using ln(q̄0 /q̄1 ) = 2 artanh
s
(strictly > for θ ∈ (0, π/4), equality at θ = π/4) together with 2q̄0 q̄1 = s2 − 1 (Lean Theorem 5) gives
Z q̄0

wc (q̄0 ) − wc (q̄1 ) =

q̄1

wc′ (x) dx ≥ q̄0 q̄1 ln

q̄0
(s2 − 1)(q̄0 − q̄1 )
.
≥
q̄1
s

Substituting into (18), factoring (s + 1)(s2 − 1) + s2 (s − 1) = (s − 1)(2s2 + 2s + 1) (Lean Theorem 11),
ds
and noting q̄0 − q̄1 = dθ
yields
−

ds
d
Anorm (cos θ, sin θ) ≥ g(s) (s − 1) ,
dθ
dθ
4

3

g(s) :=

2(2s2 + 2s + 1)
.
s(s + 1)(s + 3)2

2

+8s +9s+3)
Differentiating gives g ′ (s) = − 2(4ss2+8s
< 0 for all s > 0 (Lean Theorem 12, cert12), so
(s+1)2 (s+3)3
√
√
√
R√
g(s) ≥ g( 2) on [1, 2]. √
Integrating from θ to π/4 (i.e., u ∈ [s, 2]) and using s 2 (u − 1) du =
√
√
√
2−1
1
(
2
−
s)(
2
+
s
−
2)
≥
(
2 − s) (Lean Theorem 13) yields
2
2
√
√
2−1 √ √
125 2 − 172 √
Anorm (cos θ, sin θ) − δoct ≥
g( 2) ( 2 − s) =
( 2 − s)
2
98
√
√

(Lean Theorem 14, cert02–cert03). Writing 2 − s = 2 2 sin2 π/4−θ
and using concavity of sin
2
√ √
√
√
4 2− 2
u) gives 2 − s ≥ 16( π2−1)
(θ − π/4)2 , proving (4).
on [0, π/8] (sin u ≥ sin(π/8)
2
π
π/8 u =
For the matching local upper bound (5) on θ ∈ [π/6, π/4], note that x ∈ [q̄1 , q̄0 ] ⊆ [ 12 , 1],
√

c = 1 + s2 ≤ 3, and s ≥ 1+2 3 > 34 (since 27 > 25). Define m(x) := 4 ln x + x1 + 3 − 5x + x2 on [ 12 , 1];
3

2

2

then m(1) = 0 and m′ (x) = 2x −5xx2+4x−1 = (x−1)x(2x−1)
≥ 0 (Lean Theorem 15), so m(x) ≤ 0 for
2
1
2x ln x+1−x2
1
all x ∈ [ 2 , 1]. Multiplying by x rearranges to
≤ 1−x
2 on [ 2 , 1]. Substituting into (19),
(1−x)2
c+2
1
and noting that ∂c 3c−2
= 3−x
4x − 4
4x > 0 on x ∈ [ 2 , 1] makes the bound increasing in c ∈ [2, 3] and
1
decreasing in x (hence maximized at (c, x) = (3, 2 )), yields


wc′ (x) ≤

c − 2 (c + 2)(1 − x)
3c − 2 c + 2
7 5
9
+
=
−
≤ − =
2x
4x
4x
4
2 4
4

∀x ∈

h1

2

i

,1 .

ds
ds
d
Hence wc (q̄0 ) − wc (q̄1 ) ≤ 94 (q̄0 − q̄1 ) = 94 dθ
. Plugging into (18) gives − dθ
Anorm (cos θ, sin θ) ≤ U (s) dθ
,
2s(s−1)
9
+ s+1
2
(s+3)2

2

+4)
has U ′ (s) = − (2s+3)((s−1)
< 0 for all s > 0 (Lean Theorem 16).
(s+1)2 (s+3)3
√
√
4
615
4
+
Thus U (s) ≤ U ( 3 ) = 2366 =: Cs on [ 3 , 2]. Integrating from θ to π/4 and using 2 − s =
√
√

2 2 sin2 π/4−θ
≤ 22 (θ − π/4)2 yields (5) (cert17, Figure 1(a)).
2

where U (s) :=

7


(a) Two-sided four-arc stability on |θ − π/4| ≤ π/12

(b) Linear-vs.-quadratic dichotomy in invariant metric τ
10−2

Exact Anorm(cos θ, sin θ) − δoct

0.012

00
Local 12 Anorm
(π/4)(θ − π/4)2

Packing density excess Δδ

Packing density excess Δδ

Global lower cs(√ 2 − s)

0.010

Global lower cθ(θ − π/4)2
Local upper Cθ+ (θ − π/4)2

0.008

0.006

0.004

0.002

10−4

10−6

10−8

Six-arc mixed K6(v) vs τrev = ln ϕ(v) (slope 1)

10−10

Four-arc forward K4(θ) vs τfwd = |ln tan θ| (slope 2)
Xue ceiling gap C * /2 − δoct ≈ 8.17 × 10−7

0.000
0.00

0.05

0.10

0.15

0.20

0.25

10−5

Angular displacement |θ − π/4| (rad)

10−4

10−3

10−2

10−1

GL(2, ℝ)-invariant log-arc-factor deviation τ

Figure 1: (a) Exact four-arc density excess Anorm (cos θ, sin θ) − δoct bracketed between our global
lower bounds (4) and matching local upper bound (5) on |θ − π/4| ≤ π/12 (cert01–cert03, cert17).
(b) Exact linear-vs.-quadratic dichotomy on log–log axes in the GL(2, R)-invariant dimensionless
log-arc-factor coordinates τrev (v) = ln ϕ(v) (slope 1) versus τfwd (θ) = | ln tan θ| (slope 2) relative to
Xue’s competitor gap 8.17 × 10−7 (cert04–cert06, cert17).
Finally, substituting Xue’s certified
gap C∗ /2 − δoct < 8.17003 × 10−7 (cert04, Lean Theorem 17)
p
into (4) gives δ := |θ − π/4| ≤ (C∗ /2 − δoct )/cθ < 4.9962 × 10−3 rad (< 0.2863◦ ). To convert to
δ
√
(q̄0 , q̄1 ), write cos( π4 ± δ) − √12 = (cos δ−1)∓sin
and use | sin δ| ≤ δ and |1 − cos δ| ≤ 21 δ 2 :
2
max |q̄0 − 2−1/2 |, |q̄1 − 2−1/2 | ≤


δ + δ 2 /2
δ
δ2
√
< √ +
< 3.5454 × 10−3 ,
2
2
2

proving (6) (both the tight bound < 3.5417 × 10−3 and conservative bound < 3.5454 × 10−3 are
certified in cert04 and Lean Theorem 17).

4

Proof of Theorems 2.2 and 2.3: Dichotomy, Regular Walks, and
Full-Space Exponent Barrier

Proof of Theorem 2.2. Part (a) (two-sided linear stability of K6 (v)). Along Hales’
six-arc
√
√
4(4 2−5)
4
mixed family [3, Remark 8.3, Claim V5], with ρ := 1 + 2, vmax = (1+ρ)2 −1 =
, and
7
v+4
reverse-arc factor ϕ(v) := (1+ρ)
2 v ≥ 1, the period area and its derivatives are

√ 
√ 


3
3
4
2
′
2
Amix (v) =
4 + v 3 − ρ ln 2 − ln ϕ(v) ,
Amix (v) =
3 − ρ ln 2 − ln ϕ(v) +
,
2
2
v+4
√ 
√
√

3 1
1
4
3 (v + 4)2 − v(v + 4) − 4v
8 3
A′′mix (v) =
−
−
=
·
=
>0
2
2
2 v v + 4 (v + 4)
2
v(v + 4)
v(v + 4)2
√

for all v > 0 (Lean Theorem 20), proving (7). At v = vmax , ϕ(vmax ) = 1 and vmax4 +4 = 2 22−1 (Lean
√
′ (v
Theorem 19), so dividing A′mix (vmax ) by 2 3 gives δmix
max ) = −λmix < 0 (Lean Theorem 21). By
global strict convexity (7), the supporting tangent at vmax lies strictly below δmix on (0, vmax ), while
on [ 14 , vmax ] the secant chord from v0 = 14 to vmax lies strictly above δmix , proving (8) (cert05–cert06,
cert17).
Part (b) (GL(2, R)-invariant log-arc-factor dichotomy). For K4 (θ) on
|θ − π/4| ≤ π/12,
√
3
d
2
4
τfwd (θ) = | ln tan θ| has derivative dθ ln tan θ = sin 2θ ∈ [2, √3 ] (since sin 2θ ∈ [ 2 , 1] on [π/6, π/3]),
so 2|θ − π/4| ≤ τfwd (θ) ≤ √43 |θ − π/4|. Substituting into (4) and (5) yields (9). For K6 (v),
8


2

2

4((v+4) −v )
4
′ (v) = −
′′
τrev (v) = ln ϕ(v) satisfies τrev
= v8(v+2)
2 (v+4)2 > 0 (Lean
v(v+4) and τrev (v) =
v 2 (v+4)2
√

√

√

(2 2−1)(5+4 2)
2
′ (v
Theorem 22), so τrev is globally strictly convex with |τrev
= 11+6
(Lean
max )| =
8
8
√

1
64
′ ( 1 )| = 64 . Hence 11+6 2 (v
Theorem 22) and |τrev
max − v) ≤ τrev (v) ≤ 17 (vmax − v) on [ 4 , vmax ],
4
17
8
which combined with (8) yields (10) (cert17, Figure 1(b)).

Part (c) (unconditional all-m monotonicity of regular all-forward walks). On Hales’ regular
mπ
all-forward branch N = 3m + 1 (m ≥ 1) [3, Remark 9], set φm := 3m+1
∈ [ π4 , π3 ) and αm := π3 − φm =
√
π
π
π
π
α ∈ (0, 12 ], let q(α) := 2 cos( π3 − α) ∈ (1, 2] and
3N ∈ (0, 12 ], so N = 3αm . For any continuous
p
4q
p2 := 4−q
. Then q ′ (α) = 2 sin( π3 − α) = 4 − q 2 > 0 and q ′′ (α) = −q. Define
4 4(q − 1) − q ln q
,
H(q) := 3p − 4 − p ln q =
4−q


2

2

f (α) := H q(α) ,


so that f (0) = H(1) = 0 and Hales’ density formula δN = N8 (3p2 − 4 − p2 ln q) reads identically
π f (αm )
δN = 24
αm . Differentiating H(q) twice gives
H ′ (q) =

4(8 + q − 4 ln q)
,
(4 − q)2

H ′′ (q) =

4(q 2 − 8q ln q + 24q − 16)
.
q(4 − q)3

q)
Notice first that H ′ (q) = 8 µ0 σ0 where µ0 σ0 = 2(2+q/4−ln
is Hales’ determinant factor, and
(4−q)2

sin φ = 12

p

4 − q 2 , whence
q

f ′ (α) = H ′ (q) 4 − q 2 = 16 µ0 σ0 sin φ > 0

=⇒

det S(α) = (µ0 σ0 sin φ)2 =

2
1
f ′ (α)
256

(cleared polynomial identity verified in Lean Theorem 27)! Differentiating f ′ (α) = H ′ (q) 4 − q 2
once more eliminates all trigonometric functions via (q ′ )2 = 4 − q 2 and q ′′ = −q:
p

f ′′ (α) = H ′′ (q)(4 − q 2 ) − q H ′ (q)
=

4(q 2 − 8q ln q + 24q − 16)(4 − q 2 ) − 4q 2 (4 − q)(8 + q − 4 ln q)
16 M(q)
= −
,
3
q(4 − q)
q(4 − q)3

where M(q) := q(8 − 4q − q 2 ) ln q + (5q 3 + 3q 2 − 24q + 16)
identity
√(exact universal polynomial
√
√ over
Z[q, L] proved in Lean Theorem 26). Now for every q ∈ (1, 2], 8−4q−q 2 ≥ 8−4 2−2 = 6−4 2 > 0
q−1 
(since 36 > 32) and ln q = 2 artanh q+1
> 2(q−1)
q+1 . Substituting this elementary lower bound into
M(q) yields the exact identity (Lean Theorem 25)
2(q − 1)
+ (5q 3 + 3q 2 − 24q + 16)
q+1
√
(q − 1)2 (3q 2 + 8q + 16)
=
> 0
∀ q ∈ (1, 2].
q+1

M(q) > q(8 − 4q − q 2 )

π
π
Therefore f ′′ (α) < 0 on (0, 12
], i.e., f is strictly concave on [0, 12
] with f (0) = 0 and f ′ (α) > 0.
Immediately:
π
1
], hence det S(α) = 256
(f ′ (α))2 is strictly decreasing in α, so
(i) f ′ (α) is strictly decreasing on (0, 12
√
1
1
48
3
det S3m+1 is strictly increasing for all m ≥ 1 with limit 256
(f ′ (0))2 = 256
(H ′ (1) 3)2 = 256
= 16
.
π
(ii) Since f (0) = 0 and f is strictly concave, f (α)
is strictly decreasing on (0, 12
] (for α > 0,
α
d
π f (αm )
′
2
Theorem), so δ3m+1 = 24
dα (f (α)/α) = (αf (α) − f (α))/α < 0 by the Mean Value
αm is
√
π
π ′
π
strictly increasing for all m ≥ 1 with limit 24 f (0) = 24 · 4 3 = 2√3 .

Combining this unconditional all-m monotonicity with the certified finite evaluations det S4 ∈
9193
(0.180196099, 0.180196100) < 50000
= 0.18386 < det S7 ∈ (0.186108069, 0.186108070) (cert07,
cert13, Table 1, Lean Theorem 28) proves (12) for all m ≥ 1.
9


Proof of Theorem 2.3. Part (a). For any λ ≥ 1 and T ∈ GL(2, R) satisfying Koct ⊆ T (K) ⊆ λKoct ,
let h(D) := min{Area(H) : H ⊇ D, H centrally symmetric hexagon}. Monotonicity of area gives
Area(T (K)) ≤ λ2 Area(Koct ), while Koct ⊆ T (K) implies every symmetric hexagon containing T (K)
also contains Koct , hence h(T (K)) ≥ h(Koct ). By Mahler–Fejes Tóth [5, 7] and GL(2, R)-invariance
of δ,
Area(T (K))
λ2 Area(Koct )
δ(K) = δ(T (K)) =
≤
= λ2 δoct
h(T (K))
h(Koct )
(cross-multiplied inequality proved in Lean Theorem 39). Taking the infimum over all admissible
(λ, T ) proves (13); applying (13) to (8) yields the stated linear lower bound on dBM (K6 (v), Koct ) − 1
(cert17).
Part (b). Under Mahler–Fejes Tóth [5, 7], δ(K) = Area(K)/∆(2K) where
∆(2K) := min{det
√
√Λ:
Λ admissible for 2K}. Consider any nonzero vector v = m(2, 0) + n(1, 2 2 − 1) = (2m + n, n(2 2 −
1)) ∈ Λ∗ √
with (m, n) ∈√Z2 \ {(0, 0)}: (i) if n = 0, then |x| = 2|m| ≥ 2; (ii) if |n| ≥ 2,
√ then
|y| = |n|(2 2 − 1) ≥ 2(2 2 − 1) > 2; (iii) if√|n| = 1, then 2m + n is odd so |x| ≥ 1 and |y| = 2 2 − 1,
giving max(|x + y|, |x − y|) = |x| + |y| ≥ 2√ 2 (Lean Theorem 41). In all three cases v ∈
/ int(2O8 ), so
Λ∗ is admissible for 2O8 with det
Λ
=
4
2
−
2.
Since
Reinhardt’s
smoothed
octagon
of inradius
√ ∗
√
1 satisfies Area(Koct ) = 16 − 8 2 − 2 ln 2 and ∆(2Koct ) = 4 2 − 2, monotonicity of ∆ across
Koct ⊆ K ⊆ O8 forces
√
√
4 2 − 2 = ∆(2Koct ) ≤ ∆(2K) ≤ ∆(2O8 ) ≤ det Λ∗ = 4 2 − 2,
√
proving ∆(2K) = 4 2 − 2 identically and (14).
√
Part (c). The corner of Koct between the flat edges y = 1 and x + y = 2 is parameterized by
Reinhardt’s tangent hyperbola arc

h 1
√

1
1i
p(s) = x(s), y(s) = 1 + s, 1 + 2 + s +
,
s ∈ −√ , − ,
2s
2
2
√
which joins (1 − 2−1/2 , 1) (slope 0) smoothly to ( 12 , 2 − 12 ) (slope −1) and is symmetric across the
√ q
√
ray u0 = (sin π8 , cos π8 ) = (1, 1 + 2)/ 4 + 2 2. Setting t = −s ∈ [ 12 , √12 ], direct differentiation and
√
exact factorization over Z[ 2][t] (Lean Theorem 42) give
√

√ 2
√
(2 2 t2 − 1) −Q2 (t)
d
2
2
x(s) + y(s) =
,
Q
(t)
:=
2
2
t
−
2(1
+
2)t + 1.
2
ds
2t3
√

Since Q2 is strictly convex with Q2 ( 12 ) = − 22 < 0 and Q2 ( √12 ) = −1 < 0, we have −Q2 (t) > 0
on [ 12 , √12 ], so ∥p(s)∥2 attains its unique global maximum on ∂Koct at s∗ = −2−3/4 , where p(s∗ ) =
q
√
√
√
(1 − 2−3/4 )(1, 1 + 2) = r∗ u0 with r∗ = (1 − 2−3/4 ) 4 + 2 2 and p′ (s∗ ) = (1, 1 − 2) ⊥ u0 . Hence
B2 (0, 1) ⊆ Koct ⊆ B2 (0, r∗ ), so its support function hKoct (v) := maxz∈Koct ⟨z, v⟩ satisfies ∥v∥2 ≤
hKoct (v) ≤ r∗ ∥v∥2 for all v ∈ R2 , with hKoct (e1 ) = hKoct (e2 ) = 1 and hKoct (u0 ) = hKoct (u2 ) = r∗
(u2 := (− cos π8 , sin π8 ) ⊥ u0 ).
√
Because sec( π8 )u0 is the vertex of O8 where y = 1 and x + y = 2 intersect (with sec( π8 ) =
q
√
4 − 2 2 > r∗ ), for every 0 < ε ≤ εmax = sec( π8 ) − r∗ we have ±(r∗ + ε)u0 ∈ O8 , hence Koct ⊆
Kε+ ⊆ O8 by convexity of O8 . Therefore hKε+ (e1 ) = hKε+ (e2 ) = 1, hKε+ (u0 ) = r∗ + ε, and hKε+ (u2 ) =
max(r∗ , (r∗ + ε)|⟨u0 , u2 ⟩|) = r∗ . Now let T ∈ GL(2, R) and λ ≥ 1 satisfy T (Koct ) ⊆ Kε+ ⊆ λT (Koct ),
and set M := T ⊤ . Applying support-function monotonicity hT (Koct ) (v) = hKoct (M v) to the two
orthonormal pairs (e1 , e2 ) and (u0 , u2 ) yields
∥M ∥2F = ∥M e1 ∥22 + ∥M e2 ∥22 ≤ hKoct (M e1 )2 + hKoct (M e2 )2 ≤ hKε+ (e1 )2 + hKε+ (e2 )2 = 2,
λ2 r∗2 ∥M ∥2F = λ2 r∗2 ∥M u0 ∥22 + ∥M u2 ∥22


≥ λ2 hKoct (M u0 )2 + hKoct (M u2 )2
2

ε
Combining the two bounds gives λ2 ≥ 1 + rε∗ + 2r
1 + 2rε∗
2 >
∗

2


≥ (r∗ + ε)2 + r∗2 .

(exact integer core proved in

47
Lean Theorem 42), hence taking the infimum over (λ, T ) proves dBM (Kε+ , Koct ) − 1 > 2rε∗ > 100
ε
(cert19).

10


Table 1: Certified regular all-forward walk spectrum N = 3m + 1 (m = 1, . . . , 12; outward-rounded
pure-integer intervals of width < 10−10 in cert07, cert13). Strict monotonicity for all m ≥ 1 is
proved analytically in Theorem 2.2(c) via f ′′ (α) = −16M(q)/(q(4 − q)3 ) < 0.
m

N (2N -gon)

Certified density δN

Certified det SN

Above cap 9193/50000?

1
2
3
4
5
6
7
8
9
10
11
12

4 (8-gon, Koct )
7 (14-gon)
10 (20-gon)
13 (26-gon)
16 (32-gon)
19 (38-gon)
22 (44-gon)
25 (50-gon)
28 (56-gon)
31 (62-gon)
34 (68-gon)
37 (74-gon)

0.1801960993
0.1861080691
0.1870179882
0.1872793158
0.1873811560
0.1874288232
0.1874540495
0.1874686316
0.1874776413
0.1874835056
0.1874874858
0.1874902817

No (unique ∀m ≥ 1)
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes

∞

Circle limit

0.9024141830
0.9060517532
0.9066066235
0.9067656455
0.9068275491
0.9068565024
0.9068718167
0.9068806654
0.9068861308
0.9068896871
0.9068921003
0.9068937951
√
π/(2 3) ≈ 0.9068996821

3/16 = 0.1875000000

Yes

For the matching area upper bound, write the curvature of p(s) in w := 2s2 ∈ [ 12 , 1]: since
x′ (s) = 1, y ′ (s) = 1 − w−1 , and |y ′′ (s)| = |s|−3 = 23/2 w−3/2 , we obtain
3/2
√
√ 
|y ′′ (s)|
w
κ(s) =
2
2,
≥
2
=
2
2w2 − 2w + 1
(1 + y ′ (s)2 )3/2

because w − (2w2 − 2w + 1) = (2w − 1)(1 − w) ≥ 0 on [ 12 , 1] (Lean Theorem 42). Parameterize the
hyperbola arc near s∗ as an even convex graph yloc = f (u) in orthonormal coordinates u = ⟨p −
′
′′
′
2 3/2
p(s
√ ∗ ), u2 ⟩, yloc = ⟨p(s∗ )−p, u0 ⟩ ≥ 0, where f (0) = f (0) = 0 and f (u) = κ(s)(1+f (u) ) ≥ κ(s) ≥
2 2. Because (r∗ + ε)u0 lies inside O8 , the tangent lines from (0, −ε) touch
the arc at√symmetric
R
points ±t strictly inside the hyperbola arc, satisfying ε = tf ′ (t) − f (t) = 0t uf ′′ (u) du ≥ 2 t2 , hence
t ≤ 2−1/4 ε1/2 . Integrating the area of each half-fin between the tangent line ytan (u) = −ε + f ′ (t)u
and f (u) by parts gives
t
1 2 ′
f (u) du
t f (t) − tf (t) +
2
0
0
Z
Z
1 t 2 ′′
t t ′′
tε
2−1/4 3/2
=
u f (u) du ≤
uf (u) du =
≤
ε .
2 0
2 0
2
2

Ahalf =

Z t

f (u) + ε − f ′ (t)u du =


Z

Summing all four symmetric half-fins (two at +Pε , two at −Pε ) gives Area(Kε+ ) − Area(Koct ) ≤
23/4 ε3/2 . Substituting into (14) and combining with ε < 2r∗ (dBM (Kε+ , Koct ) − 1) yields
δ(Kε+ )−δoct ≤

3/2
3/2
23/4
23/4 (2r∗ )3/2
71
√
√
ε3/2 <
dBM (Kε+ , Koct )−1
<
dBM (Kε+ , Koct )−1
50
4 2−2
4 2−2

(all numerical inequalities certified in cert19 and Lean Theorem 43). Letting ε → 0+ immediately
rules out any uniform bound δ(K) − δoct ≥ c (dBM (K, Koct ) − 1)α with α < 3/2.

5

Proof of Theorem 2.4: Exact Ring Quotients and 2D Claim V11
Polyhedron

Proof of Theorem 2.4.
For any univariate degree n ≥ 1, let Bn ∈ Q(n+1)×(n+1) be the collocation
n
matrix (Bn )ij = j (i/n)j (1 − i/n)n−j (0 ≤ i, j ≤ n). Since the Bernstein polynomials form a basis
of Q≤n [t], Bn is invertible over Q (verified explicitly via Bn Bn−1 = I for n ∈ {2, 3, 4, 5, 8} in pure
Fraction Gauss–Jordan elimination, test_57, and formally for n = 3, 5 in Lean Theorem 38). For
11


ir
Table 2: Exact four-facet global upper envelope κV11 (r) = maxi∈[576] (− αi +γ
βi ) over r ∈ R (cert09,
Lean Theorem 33). Inside Hales’ six auxiliary box guards G6 (κg2 < κ < κdet , r > rg4 ), only Facets 1
and 2 are active.

Facet

Active multi-indices

κ at left kink

Role in F = CV11 ∩ G6

0
1

(0, 0, 3, 3)
(0, 4, 2, 3), (4, 0, 3, 2)

(−∞, 0.21589146]
−0.29450432
[0.21589146, 0.22272387] −0.16863452

—
1.16685600

2

(4, 4, 0, 0)

[0.22272387, 1.33097446] −0.00042108

1.16570382

3

(4, 5, 0, 0), (5, 4, 0, 0)

Inactive (r < rg4 = 0.2162806)
2D , r
Active on [rmin
kink ]; hits κdet
at 0.22052449
Active on [rkink , rg2 ]; hits κg2 at
0.28831612
Inactive
(κfloor < κg2 = 1.16567620)

Active r-interval

Slope mi

[1.33097446, +∞)

0

1.16523715

any polynomial F of multidegree (d1 , . . . , dk ) on [0, 1]k , applying Bd−1
sequentially along each axis
r
Qk
r = 1, . . . , k to the exact rational evaluations of F on r=1 {0, 1/dr , . . . , 1} recovers its unique exact
tensor Bernstein coefficients.
Parts (a)–(b) (Claim V11 and its exact 2D feasible strip). In Hales’ anc/checks/forward/
check_winding.py [3, Section 11, Claim V11], the four sign polynomials s1 , . . . , s4 on the box
[alo , ahi ]2 × [mlo , chi ]2 = [0.577, 0.81]2 × [0.599, 1.1]2 and their four multiaffine corner-interpolated
nonnegative weight polynomials ω1 , . . . , ω4 (all 64 integer weights printed explicitly in Appendix A.1)
P
combine into PV11 (κ, r; t) = 4ℓ=1 sℓ (κ, r; t) ωℓ (t) of exact multidegree (5, 5, 3, 3) (576 coefficients).
Pure-rational tensor inversion at (κ0 , r0 ) = (583/500, 2/9) recovers all 576 coefficients strictly negative
with exact maximum − 12977579752000390297
84375000000000000000 (cert08, Lean Theorem 31).
Inspecting Appendix A.1, s1 is affine in r (independent of κ), s2 , s3 , s4 are affine in κ (independent
of r), and ω1 , . . . , ω4 are independent of (κ, r). Thus PV11 (κ, r; t) is jointly affine in (κ, r) with zero
κr cross-term, so every Bernstein coefficient takes the exact form ci (κ, r) = αi + βi κ + γi r (verified
by ci (1, 1) − ci (1, 0) − ci (0, 1) + ci (0, 0) = 0 across all 576 multi-indices in cert09). Evaluating all
576 pairs (βi , γi ) over Q proves:
• βi < 0 for all 576/576 multi-indices, with maxi βi = − 260627628011129808821
≈ −260.63 < 0 and
1018
mini βi ≈ −1826.84;
• γi ≤ 0 for all 576/576 multi-indices (565 strictly negative with mini γi = −1177/5 = −235.4, and
11 identically zero, cert09, Lean Theorem 34).
Because every βi < 0 and γi ≤ 0, the unconstrained Bernstein feasibility cone CV11 = {(κ, r) : κ >
(−αi − γi r)/βi ∀i ∈ [576]} is upward-closed in both κ and r. Computing the exact convex upper
envelope κV11 (r) := maxi∈[576] (mi r + y0,i ) (mi = −γi /βi ≤ 0) over all r ∈ R in pure Fraction
arithmetic reveals that out of 576 linear inequalities, exactly four facets define ∂CV11 globally (Table 2).
Intersecting CV11 with Hales’ six auxiliary box guards G6 (Appendix A.1,
p Lean Theorems 30, 32–33)
imposes the competitive
determinant
ceiling
Guard
1
(κ
<
κ
=
12500/9193 ≈ 1.16607471),
det
√
Guard 2 (κ > κg2 = 1 + 0.5992 ≈ 1.16567620), and Guard 4 (r > rg4 = 1081403/5000000 =
0.2162806), which eliminates Facet 0 and Facet 3 and yields the thin 2D feasible strip F = CV11 ∩ G6
plotted in Figure 2(b).
Part (c) (exact Claim V6 polynomial ring quotient L2 − U ≡ P · Q). In Hales’ section8-marked-reverse-center.py [3, Section 11, Claim V6], the five-variable polynomials L, U ∈
7
Q[d, B, Y, r, P ] are defined in Appendix A.2 with a = 1−d
2 , b = aB, g = abr, y = P y1 (y1 = 8 Y ),
1 2
2
j = P j1 (j1 = dy1 ), M = 1 − P + 3 P , and cceil = 1 − b + b . Instead of inferring divisibility from
pointwise vanishing at P = 0 or dividing by P on a collocation grid, we factor P out symbolically
in the polynomial ring Q[d, B, Y, r, P ]. Since L = 12 − ary1 P − 21 gdy12 P 2 , 1 − M = P (1 − P/3), and
2 − d(1 + M ) = 4a + dP (1 − P/3), the constant terms 14 cancel identically and every remaining
term of L2 − U carries an explicit factor P , giving the exact polynomial ring identity L2 − U ≡

12


(b) Exact 2D Claim V11 feasible strip  near (κ0, r0)

(a) Unconditional regular-walk spectrum det SN ↑ 3/16 (∀m ≥ 1)
0.188
1.1661

0.186

1.1660

0.185

Parameter κ

Determinant invariant det SN

0.187

0.184
0.183

Feasible 2D strip  = V11 ∩ 6

1.1658

Unifying curve det S(α) = (f 0(α))2/256

0.182

1.1659

Facet 1: (0, 4, 2, 3), (4, 0, 3, 2)
Facet 2: (4, 4, 0, 0)

N = 4 (Koct, unique below cap)

Guard 1 det cap κdet ≈ 1.166075

N = 3m + 1 (m = 2, … , 12)

0.181
0.180

Guard 2 floor κg2 ≈ 1.165676

1.1657

Hales det cap 9193/50000 = 0.18386

Hales (κ0, r0) = (583/500, 2/9)

Circle limit 3/16 = 0.1875

5

10

15

20

25

30

Exact kink (0.22272, 1.16570)

35

0.220

0.222

0.224

0.226

0.228

0.230

0.232

Parameter r

Regular-walk arc count N = 3m + 1 (2N-gon)

Figure 2: (a) Unconditional regular-walk determinant spectrum det SN ↑ 3/16 (N = 3m + 1,
cert07) alongside the unifying curve det S(α) = (f ′ (α))2 /256 proving N = 4 is the unique regular
walk below 9193/50000 for all m ≥ 1. (b) Exact 2D (κ, r) feasible strip F = CV11 ∩ G6 (cert09)
bounded above by Guard 1 (κdet ≈ 1.166075), below by Guard 2 (κg2 ≈ 1.165676), and on the
lower-left by Facets 1 and 2 meeting at the exact rational kink (0.22272, 1.16570), showing Hales’
point (κ0 , r0 ) = (583/500, 2/9).
P · Q(d, B, Y, r, P ) where
1
P
Q(d, B, Y, r, P ) =
1−
4
3

1
+ y1 ar(1 − b) + P 2 agdry13 + P 3 g 2 d2 y14
4


3
1
+ P a2 r2 y12 − gdy12 − y12 g (2 − a)b −
2
2


1
P
P 
+ y1 r 2d 1 −
+ bj1 4a + dP 1 −
4
3
3


3
− (y1 ar)2 (2 + P bj1 )2 (1 − b + b2 ) − b2 (2 + P j1 )2 .
4


(20)

We prove the cleared ring identity 48(L2 − U ) = P · (48Q) universally for all ring elements in
Lean Theorem 35 (and verify the P = 0 slice 32Q(d, B, Y, r, 0) = 8 + 7Y r(1 − d)(2 − (1 − d)B) ≥
8 > 0 in Lean Theorem 37). Independently, our pure-Fraction sparse multivariate polynomial
ring engine (src/verify_reinhardt_stability.py, cert10) constructs L2 − U in Q[d, B, Y, r, P ],
divides symbolically by P with zero remainder, verifies (L2 − U ) − P · Q ≡ 0 identically across all
61 monomials of Q (cleared integer denominator 786,432 = 3 · 218 ), reads the exact multidegree
(8, 4, 4, 2, 3), and evaluates Q directly (zero division by P ) on the 9 · 5 · 5 · 3 · 4 = 2,700-point tensor
grid to recover all 2,700 Bernstein coefficients strictly positive with exact minimum 23/768 and exact
maximum 11/16 (Lean Theorem 36).

6

Formal Verification, Division of Labor, and Embedded Bundle
Audit

All verification artifacts are embedded directly inside this AIRR v2 bundle with exact SHA-256
digests recorded in Table 3 and a transparent division of labor between formal machine checking
and prose calculus:
• Standalone zero-import Lean 4.36.0 (lean/ReinhardtQuantitativeStability.lean, 955
lines): 43 theorems compiling under lean -DwarningAsError=true with zero imports, zero
sorry, zero Classical.choice, zero Lean.ofReduceBool (0 native_decide), and zero custom
13


Table 3: Embedded formal and computational verification artifacts in this AIRR v2 bundle with
exact SHA-256 digests.
Bundle Artifact Path

Exact SHA-256 Digest

lean/ReinhardtQuantitativeStability.lean
data/lean_axioms_audit.txt
src/verify_reinhardt_stability.py
data/verification_report.json
tests/test_reinhardt_stability.py

cc47616bfa2917679ee56dd6ee4e589d572aca68c508edfa3fb365b4e2bb610f
41a27b7c555a4d5cf92fb7b3f598c0412419186f92de91a80e9e3c90da700360
7e7a6339bc209d859f3ddda96df2211c7ce265e023e01defbfc433a1fdeab1e2
867bbcbc262e35afb4d2ea87aec504dee0e18eb7b74f34711294c2cac46160bc
0558c7b86158a24cb3d7c35a506cdb97abcb4fcc550ae7ecbf5e4434b24bfcb6

axioms (21 zero-axiom, 2 [propext], 20 [propext, Quot.sound]; verbatim #print axioms
archived in data/lean_axioms_audit.txt, summarized in Table 4). Specifically,
√ √ Lean formally
verifies: (1) self-contained rational series brackets for ln 2 and π plus 2, 3; (2) all exact
polynomial ring identities over Z (including the three Eq. (2)→(18) derivative identities, the
master regular-walk kernel M(q) and f ′′ (α) concavity identities, the full five-variable Claim V6
quotient identity 48(L2 −
√ U ) = P · (48Q), and strict positivity of Q|P =0 over all rational points in
([0, 1] ∩ Q)4 ); (3) all Q( 2) rationalizations, interval brackets, guard inequalities, 2D Claim V11
strip orderings, and B3 , B5 collocation invertibility; and (4) the full-space Banach–Mazur upperbound core, Λ∗ admissibility for 2O8 , hyperbola radius/curvature factorizations, Frobenius
Banach–Mazur bound, and certified α ≥ 3/2 barrier constants of Theorem 2.3.
• Proved analytically in prose (Sections 1–5): Continuous calculus steps (differentiation
and integration on R, Mean Value Theorem, concavity of sin on [0, π/8], ln x ≤ x − 1, ln q >
2(q − 1)/(q + 1), and geometric area/support-function steps in Theorem 2.3) are proved in full
detail in the text rather than imported from Mathlib.
• Pure exact-int/Fraction Python verifier (src/verify_reinhardt_stability.py): strictly
AST_AUDIT = (0, 0, 0) (zero float literals, zero banned imports including math, numpy, scipy,
sympy, and random, zero float() or limit_denominator calls), sealing 19 deterministic LF-only
JSON certificates in data/certs/ and master ledger data/verification_report.json.
• Side-effect-free adversarial test suite (tests/test_reinhardt_stability.py): 74/74
checks passing under pytest -W error, auditing AST compliance, byte-for-byte in-memory
recomputation of all 19 certificates, exact symbolic Claim V6 ring division, adversarial Claim V11
boundary violations, Theorem 2.3 lattice admissibility and Frobenius bounds, interval widths
(< 10−8 globally, < 10−10 on Table 1), and verbatim cached Lean 4.36.0 compilation and axiom
purity.
AI Disclosure. Authored by Lluis Eriksson with AI-assisted mathematical drafting, standalone
Lean 4.36.0 formalization, and exact-int/Fraction verification via Google Antigravity. All mathematical proofs, Lean theorems, certificates, and claims were audited and verified by Lluis Eriksson.

A

Explicit Polynomials and Auxiliary Guards for Claims V11 and
V6

For full self-containedness, we record verbatim the exact polynomial definitions and box guards from
Hales’ ancillary verification scripts accompanying [3].

A.1

Claim V11 Sign Polynomials, Weights, and Six Auxiliary Box Guards

From Hales’ anc/checks/forward/check_winding.py [3, Section 11, Claim V11], fix the box
577
81
599
4
corners alo = 1000
, ahi = 100
, mlo = 1000
, chi = 11
10 , and map t = (t1 , t2 , t3 , t4 ) ∈ [0, 1] affinely
to (a, b, c, d) = (alo + t1 (ahi − alo ), alo + t2 (ahi − alo ), mlo + t3 (chi − mlo ), mlo + t4 (chi − mlo )). Set

14


Table 4: Complete 1:1 index of all 43 standalone Lean 4.36.0 theorems (0 sorry, 0 Classical.choice,
0 Lean.ofReduceBool).
Thms
1–4
5–8
9–14
15–18
19–24
25–29
30–34
35–38
39–40
41–43

Group / Manuscript Result
Key Formalized Statements
√ √
Transcendental brackets
13-term ln 2, Machin π, 12-digit 2, 3
(Lem. 1.1)
Eq. (2)→(18) ring identities
2q̄0 q̄1 = s2 − R2 ; C0′ , C1′ , alg. deriv. mod
(Sec. 3)
q̄02 + q̄12 − 1
′
Four-arc curvature & lower
A′′
norm (π/4) conj. & interval; g (s) < 0; cs , cθ
bound (Thm. 2.1)
615
Four-arc upper bound, Xue
m′ (x), U ′ (s) factors, U ( 34 ) = 2366
,
radius, quadric
|θ − π4 | < 4.9962e−3
Six-arc convexity, τrev , turn gaps vmax , A′′
mix num. = 16, λmix , ln ϕ convex, turn
(Thm. 2.2)
gaps
All-m regular walks
Master kernel M(q), f ′′ (α) num.,
(Thm. 2.2(c))
det S = (f ′ )2 /256, caps
Claim V11 guards, 576 signs, 2D 6 guards at (κ0 , r0 ) & endpoints; 4-facet kink
strip (Thm. 2.4)
ordering
−1
Claim V6 ring quotient & Bn
48(L2 − U ) = P (48Q) over Z; Q|P =0 > 0 on
(Thm. 2.4)
([0, 1] ∩ Q)4 ; B3 , B5 inv.
π
Banach–Mazur core & master
Thm. 2.3(a) core; δoct < C∗ /2 < δ7 < √
,
2 3
ordering
> 192× ratio
Full-space α ≥ 3/2 barrier
Λ∗ adm. for 2O8 ; quartic radius/curv./Frobenius;
71
(Thm. 2.3(b)–(c))
CBM < 50

Axiom Footprint
4×∅
4 × [p, Q]
3 × ∅, 3 × [p, Q]
1 × ∅, 3 × [p, Q]
2 × ∅, 4 × [p, Q]
2 × ∅, 1 × [p], 2 × [p, Q]
5×∅
1 × ∅, 1 × [p], 2 × [p, Q]
2×∅
1 × ∅, 2 × [p, Q]

Notation: ∅ = zero axioms; [p] = [propext]; [p, Q] = [propext, Quot.sound]. Total: 21 ∅ + 2 [p] + 20 [p, Q] = 43 theorems.

u := a + b, v := c + d, Z := 1 − ab, and

3
arm(a, b, c, d) := bu2 (1 + c2 ) − κ b(1 + a2 )2 v − κ av(u2 + Z) + au a(1 + d2 ) + b(1 + c2 ) + aZv 2 .
4

The four sign polynomials are
s1 = 1 − cd − rv,

s2 = v − κ(a2 + ab + b2 ),

s3 = arm(a, b, c, d),

s4 = arm(b, a, d, c).

Ordering the 16 cube corners ε ∈ {0, 1}4 lexicographically from (0, 0, 0, 0) to (1, 1, 1, 1) with multiaffine
Q
Lagrange basis ℓε (t) = 4k=1 tεkk (1 − tk )1−εk , the four nonnegative corner-interpolated weights are
P
ωj (t) = ε∈{0,1}4 Wj,ε ℓε (t) with integer vectors
W1 = (6, 27, 27, 69, 0, 30, 25, 83, 0, 25, 30, 83, 0, 6, 6, 107),
W2 = (35, 10, 10, 8, 43, 25, 3, 0, 43, 3, 25, 0, 70, 8, 8, 0),
W3 = (49, 70, 38, 60, 54, 90, 39, 70, 59, 91, 48, 79, 77, 112, 52, 102),
W4 = (49, 38, 70, 60, 59, 48, 91, 79, 54, 39, 90, 70, 77, 52, 112, 102).
The combined certificate polynomial is PV11 (κ, r; t) := 4j=1 sj (κ, r; t) ωj (t) of multidegree (5, 5, 3, 3).
The six auxiliary box guards G6 in check_winding.py (lines 14–18) are:
P

9193
< 1,
50000
1 + m2lo
5
(G4)
< ,
mlo + r
3
(G1) 4κ2 ·

A.2

(G2) κ2 − 1 > m2lo ,
(G5)

5
− mlo < chi ,
3

(G3) 3a2lo < 1,

5
(G6) κ a2hi + ahi alo + a2lo > .
3

Claim V6 Five-Variable Opposite-Turn Polynomials

From Hales’ section-8-marked-reverse-center.py [3, Section 11, Claim V6], for (d, B, Y, r, P ) ∈
[0, 1]5 , define
a :=

1−d
,
2

b := aB,

g := abr,

7
y := P Y,
8

M := 1 − P +

15

P2
,
3

j := dy,

cceil := 1 − b + b2 ,


and set
1
1
− ary − gdy 2 ,
2
2


3  1
M
− yr(2 + bj) 2 − d(1 + M )
+ yg 1 + y (2 − a)b −
U :=
4
2
4


3 2
2
2
+ (yar) (2 + bj) cceil − b (2 + j)2 .
4
L :=

Then L2 − U ≡ P · Q(d, B, Y, r, P ) identically in Q[d, B, Y, r, P ], with Q given explicitly in (20) (61
monomials, exact multidegree (8, 4, 4, 2, 3), all 2,700 Bernstein coefficients on [0, 1]5 strictly positive
with minimum 23/768 and maximum 11/16).

References
[1] T. C. Hales. On the Reinhardt conjecture. Vietnam Journal of Mathematics, 39:287–307, 2011.
arXiv:1103.4518.
[2] T. C. Hales. The Reinhardt conjecture as an optimal control problem. Preprint
arXiv:1703.01352, 2017.
[3] T. C. Hales. Streamlining three recent proofs of the Reinhardt conjecture. Hexagon preprint
hexagon:2611.01057v1 (with ancillary verification scripts
anc/checks/forward/check_winding.py and section-8-marked-reverse-center.py),
November 2026.
[4] T. C. Hales and K. Vajjha. Packings of smoothed polygons. Preprint arXiv:2405.04331, 2024.
[5] K. Mahler. On the minimum determinant and the circumscribed hexagons of a convex domain.
Proc. Kon. Ned. Akad. Wet., 50:692–703, 1947.
[6] K. Reinhardt. Über die dichteste gitterförmige Lagerung kongruenter Bereiche in der Ebene und
eine besondere Art konvexer Kurven. Abhandlungen aus dem Mathematischen Seminar der
Universität Hamburg, 10:216–230, 1934.
[7] L. Fejes Tóth. Some packing and covering theorems. Acta Scientiarum Mathematicarum
(Szeged), 12A:62–67, 1950.
[8] F. Xue. A proof of the Reinhardt conjecture. Preprint arXiv:2611.21470v2, November 2026.

16
