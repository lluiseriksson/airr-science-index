# Polymer Reblocking Phase Transitions, Reflection-Positivity Obstructions, Perturbed Spectral Ceilings, and Quantitative OS-to-Wightman Continuation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7FRNZM9HPF8R1R27/](https://airr.science/papers/ARR-2026-7FRNZM9HPF8R1R27/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7FRNZM9HPF8R1R27/ARR-2026-7FRNZM9HPF8R1R27-v1.pdf](https://airr.science/papers/ARR-2026-7FRNZM9HPF8R1R27/ARR-2026-7FRNZM9HPF8R1R27-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7FRNZM9HPF8R1R27` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Functional analysis, Operator algebras
- **Keywords:** constructive quantum field theory, Balaban reblocking, polymer cluster expansion, Kotecky-Preiss condition, reflection positivity, Hankel inertia, improved lattice actions, Osterwalder-Schrader reconstruction, spectral gap, Wick rotation, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.71/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267frnzm9hpf8r1r27.v1](https://n2t.net/ark:/77985/a1arr20267frnzm9hpf8r1r27.v1)

## How to Cite

> Lluis Eriksson (2026). Polymer Reblocking Phase Transitions, Reflection-Positivity Obstructions, Perturbed Spectral Ceilings, and Quantitative OS-to-Wightman Continuation. AIRR.SCIENCE, ARR-2026-7FRNZM9HPF8R1R27 (v1). https://airr.science/papers/ARR-2026-7FRNZM9HPF8R1R27/

```bibtex
@article{arr_2026_7frnzm9hpf8r1r27,
  author  = {Lluis Eriksson},
  title   = {{Polymer Reblocking Phase Transitions, Reflection-Positivity Obstructions, Perturbed Spectral Ceilings, and Quantitative OS-to-Wightman Continuation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7FRNZM9HPF8R1R27 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7FRNZM9HPF8R1R27/},
}
```

## Abstract

We establish four sharp, quantitative, non-asymptotic theorems governing consecutive stages of the constructive four-dimensional renormalization-group (RG) and Osterwalder-Schrader (OS) to Wightman bridge, verified across four independent layers: an AST-enforced exact-rational Python checker (AST=(0,0,0)), an 85-digit strict mpmath.iv interval certification suite plus 10-test pytest -W error regression suite, 34 audited Lean 4.36.0 declarations (zero sorry, zero native_decide, standard axioms propext, Classical.choice, Quot.sound only), and a self-contained 19-page manuscript with explicit statement concordance. First (Polymer Reblocking Phase Transitions), for L-block coarse-graining of lattice polymers in Z^d (d >= 2), we prove an exact L^infty connectivity phase transition at L_c(d) = 2^{d-1} + 1 (L_c(4) = 9): for L <= 2^{d-1} an explicit supercritical Seam Zig-Zag family escapes blocking with contraction ratio 1, whereas for L >= 2^{d-1} + 1 every multi-block polymer incurs a strict disjoint-moat penalty yielding the exact contraction factor alpha_inf(L, d) = min(L/2^{d-1}, 1 + (L-2)/(2^d - 1)) > 1 (in 4D, Seam Zig-Zag governs 9 <= L <= 16 while the Diagonal-Corner chain takes over at L >= 17), contrasting with universal L^1 contraction for all L >= 2, and lifting to an all-scale Kotecky-Preiss pinned-sum stability ball with explicit operator norm L^d exp(-kappa (alpha - 1) M_0) < 1. Second (Reflection-Positivity Obstructions and Three-Phase Pole Diagram), we determine the exact signature and determinant (-1)^{R(R-1)/2} J_R^R of the R x R anti-upper-triangular link-reflection Hankel matrix via explicit linear inertia embeddings, prove universal R >= 2 link-RP impossibility, establish an exact Kadison-Hansen-Pedersen n = 2 vs. universal n >= 3 non-Markovian failure dichotomy on a single rational 2 x 2 contraction (explicit y_2 = (37/3456, 59/6912) and n = 3 flip -1/41472), and classify the complete three-phase pole diagram of range-2 improved lattice temporal symbols (including tree-level Symanzik M^2 <= 1/24 vs. Luscher-Weisz ghost threshold arccosh(7)). Third (Perturbed Spectral Ceilings), under a persistent additive floor G(t) <= C e^{-gamma t} + eps, we prove the exact sharp Holder sub-gap spectral-weight ceiling Phi(C, eps, gamma, E), its single-atom saturation, the asymptotically sharp discrete-time e^E penalty factor, perturbed effective-mass monotonicity/log-convexity envelopes, and exact Klein-Landau finite-torus spectral brackets. Fourth (Quantitative OS-to-Wightman Continuation), on the slit right half-plane Omega = C_+ \ [tau_0, infinity) we derive the exact conformal harmonic measure omega(tau, t), prove the exact H^infty(Omega) vs. H^infty(C_+) slit-extremal phase jump ||g_*^+ - g_*^-|| = 2 eps, and establish the two-regime analytic-continuation stability dichotomy: stretched-logarithmic decay at fixed shift tau versus adaptive power-law Holder stability with exponent 3/16 in Regime B (omega >= 1/4). Constructing a non-trivial continuum 4D SU(N) Yang-Mills theory and proving its mass gap remain open; these results isolate four exact structural mechanisms and sharp quantitative thresholds along the constructive RG-to-Wightman pipeline.

## Full Text

AIRR.SCIENCE · ARR-2026-7FRNZM9HPF8R1R27 v1 [Mathematical physics] 16 Dec 2026

Polymer Reblocking Phase Transitions,
Reflection-Positivity Obstructions, Perturbed
Spectral Ceilings, and Quantitative OS-to-Wightman
Continuation
Lluis Eriksson
December 2026
Abstract
We prove four non-asymptotic structural theorems along the analytic chain linking
multi-scale lattice polymer expansions on Zd to Osterwalder–Schrader (OS) spectral-gap
reconstruction and real-time Minkowski Wightman correlators. First, for coarse L-blocking
L
X 7→ X := {⌊x/L⌋ : x ∈ X} on Zd (d ≥ 1, L ≥ 2), L∞ -connected polymers undergo
(∞)
an exact phase transition at Lc (d) = 2d−1 + 1 (9 in d = 4): for 2 ≤ L ≤ 2d−1 , an
L
explicit Seam Zig-Zag polymer satisfies |X| = |X | = M for all M ≥ 1, whereas for
L ≥ 2d−1 + 1 (and for all L ≥ 2 under L1 connectivity), every 1-cell-per-block connected
L
polymer lies in a 2d -corner box. For large polymers (|X | > 2d ), we prove multi-cell
L
deletion and universal disjoint-moat bounds |X| ≥ ⌊L/2⌋+1
|X |, construct supercritical
2d
d
Seam Zig-Zag (L/2d−1 ) and Diagonal-Corner (1 + 2L−1
d −1 ) upper families crossing at L = 2
d+1

(large-L ratio 22d −1 = 32/15 in d = 4), and derive a Kotecký–Preiss pinned-sum reblocking
contraction ∥Blg K∥κ ≤ Ld e−κ(α−1)M0 ∥K∥κ . Second, we establish three reflection-positivity
(RP) obstructions: (i) every R×R anti-upper-triangular link-reflection Hankel matrix (JR ̸= 0)
R
has det H = (−1)R(R−1)/2 JR
, an ⌊R/2⌋-dimensional isotropic subspace, injective linear maps
⌊R/2⌋
R
2
Φ± : R
→ R with Φ± (x)T HΦ± (x) = ±2∥x∥22 , and witness v T Hv = −4JR
< 0
(R ≥ 2); (ii) a single explicit rational 3 × 3 rank-2 contraction T (0 ≤ T ≤ I) and fixed vector
v = (1, −1, 0)T satisfy v T (P T 2 P − (P T P )2 )v = 1/576 > 0 yet v T (P T n P − (P T P )n )v < 0
for every n ≥ 3; and (iii) the discriminant ∆ = 4(1 + 4M 2 c1 ) classifies the stable region
2
(c1 < 14 + M
16 , c1 ̸= 0) of the range-2 temporal symbol into three spectral phases. Third,
for perturbed RP correlations G(t) ≤ Ce−γt + ε, we prove a binary-entropy Hölder spectral
ceiling µ([e−E , 1]) ≤ (C/θ)θ (ε/(1 − θ))1−θ (θ = E/γ) saturated by a single-atom measure
(with asymptotically sharp discrete-time factor eE ), plus exact cosh-ratio brackets for the
vacuum-channel (Gaussian) periodic-torus T2M correlation. Fourth, for OS-to-Wightman
continuation from τ ≥ τ0 > 0, we derive the slit harmonic measure ωτ0 (τ + is), show that the
two-constants bound is attained pointwise in H ∞ (C+ \ [τ0 , ∞)) yet strictly unattainable in
H ∞ (C+ ) for 0 < ε < 2M0 , and prove two Gaussian contour-shift bounds: fixed shift τ∗ = mσ 2
2 2
0 2/3
(m > 0) yields prefactor e−m σ /2 < 1 and stretched-log decay exp(−γ1 (ln 2M
), while
ε )
q
2M
σ
ε
adaptive shift τ (ε) = 2√
ln ε 0 yields explicit power-law decay 4M0 ( 2M
)3/16 whenever
0
2
τ (ε) ≥ 4 max(τ0 , |s0 |). The combinatorics, linear algebra, measure-theoretic ceilings, and
conformal algebra/limits (34 audited Lean 4.36.0 declarations, zero sorry, standard axioms
only) are machine-checked alongside an exact-rational verifier (AST=(0,0,0)) and an 85-digit
mpmath.iv suite; classical complex-analytic and Fourier steps are proved in prose (Table 2).

1

Introduction

Constructive four-dimensional quantum field theory and the renormalization group (RG) approach
to lattice Yang–Mills theory rest on a four-stage analytic chain connecting ultraviolet lattice
1


regularizations to relativistic Minkowski quantum field theory:
(I) Multi-scale polymer reblocking (Balaban [1, 2, 3], Brydges–Dimock–Hurd [4, 5], Brydges [6],
Dimock [9, 10]), where fine-scale connected polymers X ⊂ Zd are reblocked to coarse
L
L-closures X so that large-polymer activities contract uniformly across all RG scales
k ≥ 0;
(II) Reflection positivity (RP) of improved and RG actions (Osterwalder–Seiler [29], Lüscher–
Weisz [22], Menotti–Pelissetto [24], Jaffe–Janssens [17, 18]), which governs whether finiterange or RG-blocked actions retain a positive physical Hilbert space and self-adjoint transfer
matrix;
(III) Spectral-gap extraction under Euclidean error and finite volume (Osterwalder–Schrader [27,
28], Glimm–Jaffe [14], Klein–Landau [20], Lüscher–Wolff [23], and Neeb–Ólafsson [25]),
where polymer truncation remainders and periodic temporal boundaries perturb the infinitevolume transfer-matrix spectrum; and
(IV) Quantitative Osterwalder–Schrader to Wightman analytic continuation (Osterwalder–
Schrader [27, 28], Glaser [13], Nevanlinna [26], Cuniberti–De Micheli–Viano [7], Epstein–
Schotland [11]), which propagates Euclidean error above an ultraviolet cutoff τ ≥ τ0 > 0
into real-time Minkowski correlators W2 (s).
Even where quantitative bounds exist on individual stages, sharp non-asymptotic thresholds
and exact converse obstructions along this four-stage bridge have not been pinned down uniformly.
In polymer reblocking, Brydges’ large-set regulator lemma [6] establishes explicit contraction
for L ≥ 2d + 1 with a constant of order (1 + 2d+1 )−1 , leaving open the exact minimal scale
Lc (d) at which contraction begins, the contrast between L∞ and L1 connectivity, and the
linear-in-L scaling of the contraction slope. In improved and RG-blocked actions, the algebraic
inertia of finite-range link-reflection cross-coupling matrices, the boundary between Kadison–
Hansen–Pedersen n = 2 operator dominance [19, 8, 15, 16] and universal n ≥ 3 non-Markovian
failure on a single finite-dimensional contraction, and the three-phase pole diagram of the
range-2 temporal symbol are rarely assembled with explicit rational witnesses. In OS spectral
reconstruction, qualitative exponential decay G(t) ≤ Ce−γt is classical, yet an optimal bound on
sub-gap spectral weight under a persistent floor G(t) ≤ Ce−γt + ε with exact saturation and
asymptotically sharp discrete-time penalty has been missing. Finally, quantitative Wick-rotation
estimates with simultaneous ultraviolet cutoff τ0 > 0 and mass gap m > 0 require separating
the slit-domain extremal space H ∞ (C+ \ [τ0 , ∞)) from H ∞ (C+ ) and distinguishing fixed-shift
stretched-logarithmic decay from adaptive-shift power-law Hölder stability.

1.1

Summary of Main Results

This paper establishes four quantitative structural results along the stages above:
 Theorem 2.1 (Polymer Reblocking Phase Transition & Kotecký–Preiss Stability):
For L∞ -connected polymers in Zd , fine-to-coarse cardinality contraction undergoes an exact
(∞)
phase transition at Lc (d) = 2d−1 + 1 (lowering the sufficient blocking scale from 2d + 1
in Brydges’ large-set lemma [6] to 2d−1 + 1, approximately a factor of 2, while noting the
different small-set definitions and constant trade-off in Remark 2.2). For every 2 ≤ L ≤ 2d−1
L
(L = 2, . . . , 8 in d = 4), the explicit Seam Zig-Zag polymer satisfies |X| = |X | = M for
arbitrary M ≥ 1 (zero contraction). For every L ≥ 2d−1 + 1 (and for all L ≥ 2 under L1
(1)
face-connectivity, Lc (d) = 2), every 1-cell-per-block connected polymer is trapped inside
L
L
a single 2d -corner box (|X | ≤ 2d ). For every large polymer (|X | > 2d ), we prove both
an immediate multi-cell deletion bound and a universal linear-in-L disjoint-moat bound

2


L

|X |, construct explicit supercritical Seam Zig-Zag (L/2d−1 ) and Diagonal|X| ≥ ⌊L/2⌋+1
2d
d (Figure 1) with exact asymptotic
Corner (1 + 2L−1
d −1 ) chains crossing uniquely at L = 2
d+1

upper-to-lower ratio 22d −1 = 2 + 2d2−1 (32/15 in d = 4, uniformly ≤ 4 for all d ≥ 1), and
derive the Kotecký–Preiss pinned-sum reblocking contraction ∥Blg K∥κ ≤ Ld e−κ(α−1)M0 ∥K∥κ
alongside the corresponding pointwise animal-sum threshold.
 Theorem 3.2 (Reflection-Positivity Obstructions, Non-Markovian Compression,
and 3-Phase Temporal Symbol): Every R × R real symmetric anti-upper-triangular
link-reflection Hankel matrix Hij = Ji+j+1 (Jr = 0 for r > R, JR ̸= 0) satisfies det H =
(−1)R(R−1)/2 JRR , admits an ⌊R/2⌋-dimensional totally isotropic subspace and explicit injective
linear maps Φ± : R⌊R/2⌋ → RR with Φ± (x)T HΦ± (x) = ±2∥x∥22 , and has a universal witness
v T Hv = −4JR2 < 0 for all R ≥ 2 (complementing the one-line positive-semidefiniteness
obstruction HR−1,R−1 = 0, H0,R−1 = JR ̸= 0). For coarse-grained transfer operators P T L P ,
we recall v T (P T 2 P − (P T P )2 )v = ∥(I − P )T P v∥22 ≥ 0 (Kadison–Hansen–Pedersen [19, 15])
and λmax (P T L P ) ≤ λmax (T L ) whenever λmax (T L ) ≥ 0; while the existence of an n ≥ 3
failure follows from non-operator-convexity of xn [15, 16], our contribution is a single
1
explicit exact rational 3 × 3 rank-2 contraction T = uuT + 16
wwT (0 ≤ T ≤ I) and
T
n
T
n
fixed vector v = (1, −1, 0) for which v (P T P − (P T P ) )v < 0 simultaneously for every
integer n ≥ 3. For the canonical O(a2 )-normalized range-2 temporal symbol A(p) =
M 2 + (1 − 4c1 )(2 − 2 cos p) + c1 (2 − 2 cos 2p), the exact discriminant ∆(c1 , M 2 ) = 4(1 + 4M 2 c1 )
2
1
classifies the stable region c1 < 14 + M
16 (c1 ̸= 0, away from c1 = − 4M 2 ) into three spectral
phases, evaluated explicitly for both unimproved and isotropically improved 3D scalar spatial
dispersions.
 Theorem 4.1 (Perturbed-RP Binary-Entropy Hölder Ceiling & Vacuum-Channel
Torus Brackets): For any positive finite Borel spectral measure µ on [0, 1] whose correlation
satisfies G(t) ≤ Ce−γt + ε, we prove the sharp non-asymptotic ceiling on sub-gap weight at
every energy E ∈ (0, γ) (θ = E/γ):
−E

µ([e


, 1]) ≤ Φ(C, γ, E, ε) :=

C
θ

θ 

ε
1−θ

1−θ

= eH2 (θ) C θ ε1−θ

in continuous time, saturated identically by G∗ (t) = Φe−Et via weighted AM–GM at

t∗ = γ1 ln C(γ−E)
, and bounded by eE Φ(C, γ, E, ε) on the discrete lattice t ∈ N with
Eε
the factor eE proved asymptotically sharp as γ → ∞. We also prove perturbed effectivemass bounds, log-convexity, and exact cosh-ratio brackets (with O(e−2kmL ) thermal-shift
error)
for the vacuum-channel (and exact Gaussian) periodic-torus T2M correlation GL (t) =
R
t
2M −t ) dµ(λ) (see Remark 4.2 on excited-to-excited thermal terms in interacting
−m
L ] (λ +λ
[0,e
trace correlators).
 Theorem 5.2 (Quantitative OS-to-Wightman Real-Time Analytic Continuation
(1)
(2)
Stability): For two reflection-positive Schwinger functions S2 , S2 with common mass
(1)
(2)
gap m ≥ 0, spectral mass ≤ M0 , and Euclidean control |S2 (τ ) − S2 (τ )| ≤ εe−mτ for
τ ≥ τ0 > 0, we establish the exact closed-form conformal harmonic measure
!


τ + is
2
2τ
2
p
ωτ0 (τ + is) = Re
arcsin
= arcsin p
π
τ0
π
(τ + τ0 )2 + s2 + (τ − τ0 )2 + s2
(1)

on Ω := C+ \ [τ0 , ∞) and prove the quantitative Wick-rotation bound |S2 (τ + is) −
(2)
S2 (τ + is)| ≤ e−mτ εωτ0 (τ,s) (2M0 )1−ωτ0 (τ,s) . We show a sharp Hardy-space dichotomy:
this bound is attained pointwise throughout Ω within the slit-domain space H ∞ (Ω) by
3


g∗ (z) = exp(Wτ0 (z) ln ε + (1 − Wτ0 (z)) ln(2M0 )), yet for 0 < ε < 2M0 is strictly unattainable
at every z ∈ Ω within H ∞ (C+ ) (since g∗ exhibits an explicit phase jump ∥g∗+ − g∗− ∥ = 2ε > 0
(j)
across (τ0 , ∞)). Finally, for Gaussian-smeared real-time correlators W2 (φσ,s0 ), we prove
two distinct stability regimes: fixed optimal mass-gap shift τ∗ = mσ 2 (m > 0) strictly
2 2
suppresses the contour prefactor to e−m σ /2 < 1 and yields explicit stretched-logarithmic
0 2/3
decay exp(−γ1 (ln 2M
) (the fixed-τ bound integral itself being sub-polynomial as ε ↓ 0),
ε )
q
σ
0
whereas adaptive shift τ (ε) = 2√
ln 2M
yields explicit power-law Hölder convergence
ε
2
ε 3/16
4M0 ( 2M
)
whenever τ (ε) ≥ 4 max(τ0 , |s0 |).
0

1.2

Verification Architecture and Honest Scope

Our results follow a four-layer verification pipeline detailed in Section 6: (1) an AST-enforced
exact-rational Python verifier (src/verify_zero_float.py, AST=(0,0,0)); (2) an 85-digit
strict mpmath.iv interval consistency and bound-certification suite (src/hp_certify.py, plus
an explicitly separated 95-digit numerical quadrature cross-check) and 10-test pytest -W error
regression and negative-control suite; (3) 34 audited Lean 4.36.0 declarations (RGFrontier10, zero
sorry, zero native decide, standard axioms only) covering the combinatorial, linear-algebraic,
measure-theoretic, and conformal-algebra/limit core of the paper; and (4) this self-contained
manuscript with an explicit statement concordance table (Table 2) explicitly separating the
Lean-checked declarations from the classical complex-analytic and Fourier-inversion bridging
steps proved in prose. Constructing a non-trivial continuum 4D SU (N ) Yang–Mills theory
and proving its mass gap remain open; our contribution isolates four quantitative structural
mechanisms along the constructive RG-to-Wightman pipeline.

2

Exact Polymer Reblocking Phase Transition and Kotecký–
Preiss Stability

Let d ≥ 1 and let L ≥ 2 be an integer blocking scale. For each fine lattice cube x ∈ Zd , its coarse
L-block index is defined by componentwise Euclidean floor division:
πL (x) := (⌊x1 /L⌋, . . . , ⌊xd /L⌋) ∈ Zd .
L

For any finite subset X ⊂ Zd , its coarse L-closure is X := πL (X) ⊂ Zd . Two cubes x, y ∈ Zd
are L∞ -adjacent (the cube-touching adjacency of Balaban [1] and Dimock [9]) if ∥x − y∥∞ ≤ 1,
and L1 -adjacent (face-adjacent) if ∥x − y∥1 = 1. A finite set X ⊂ Zd is connected (under L∞ or
L1 ) if every pair x, y ∈ X is joined by a finite path of adjacent steps inside X. A polymer X is
L
L
called small if |X | ≤ 2d and large if |X | > 2d .
Theorem 2.1 (Polymer Reblocking Phase Transition and Kotecký–Preiss Stability). Let d ≥ 1
and L ≥ 2.
(∞)

(a) Exact L∞ critical threshold Lc

(d) = 2d−1 + 1.

(i) (Subcritical zero contraction, 2 ≤ L ≤ 2d−1 , d ≥ 2): For every integer M ≥ 1, the
Seam Zig-Zag polymer XM = {p(0), . . . , p(M − 1)} ⊂ Zd defined by

d−1
i−1

L − 1 if i < d and ⌊(t mod 2 )/2 ⌋ ≡ 0 (mod 2),
p(t)i = L
if i < d and ⌊(t mod 2d−1 )/2i−1 ⌋ ≡ 1 (mod 2),


t
if i = d,
L

is L∞ -connected and satisfies |XM | = |X M | = M . In four dimensions (d = 4), L∞
cardinality contraction fails completely for all blocking scales L ∈ {2, 3, 4, 5, 6, 7, 8}.
4


(ii) (Supercritical trapping, L ≥ 2d−1 + 1): Every finite L∞ -connected polymer X ⊂ Zd
Q
L
with |X| = |X | lies inside a 2d -corner box di=1 {mi , mi + 1} in coarse coordinates
L
and satisfies |X| = |X | ≤ 2d .
(1)

(b) Universal L1 trapping threshold Lc (d) = 2. For every d ≥ 1 and every L ≥ 2, every
L
finite L1 -connected polymer X ⊂ Zd with |X| = |X | lies inside a 2d -corner box in coarse
L
coordinates and satisfies |X| = |X | ≤ 2d .
L

(c) Quantitative large-polymer contraction bounds (|X | > 2d ) and extremal upper
L
families. Let X ⊂ Zd be any finite connected polymer with |X | > 2d .
(i) (Immediate multi-cell deletion bound):


1
L
|X |,
|X| ≥ 1 +
1 + 2d+1 Dconn
where Dconn = 2d − 1 for L∞ (L ≥ 2d−1 + 1) and Dconn = d for L1 (L ≥ 2). In d = 4,
L
L
130
∞
1
this gives |X| ≥ 482
481 |X | at L ≥ 9 (L ) and |X| ≥ 129 |X | at L ≥ 2 (L ).
(ii) (Universal linear-in-L disjoint-moat bound): For both L∞ and L1 connectivity and
every L ≥ 2,
⌊L/2⌋ + 1 L
|X| ≥
|X |.
2d
(iii) (Constructive upper-bound families, crossover at L = 2d , and exact asymptotic ratio):
For every d ≥ 2, L > 2d−1 , and k ≥ 1, the supercritical Seam Zig-Zag XkL is L∞ L
connected with |XkL | = kL and |XkL | = k2d−1 , realizing exact ratio L/2d−1 . For
S
every d ≥ 1, L ≥ 2, and k ≥ 1, the Diagonal-Corner chain Xkdiag := km=1 {mL −
S
∞
1, mL}d ∪ k−1
m=1 {(mL + r, . . . , mL + r) : 1 ≤ r ≤ L − 2} is L -connected with exact
cardinalities
|Xkdiag | = k · 2d + (k − 1)(L − 2),

L

|Xkdiag | = 1 + k(2d − 1),

converging as k → ∞ to the ratio 1 + 2L−1
d −1 . The two upper ratios obey the exact identity


L−1
(2d−1 − 1)(L − 2d )
−
1
+
=
,
2d−1
2d − 1
2d−1 (2d − 1)
L

so for d ≥ 2, Seam Zig-Zag is strictly tighter for 2d−1 < L < 2d , they tie at L = 2d ,
and Diagonal-Corner is strictly tighter for L > 2d . In the large-L limit, the ratio
of the tighter upper bound to the disjoint-moat lower bound converges to the exact
dimension-dependent constant

L
min 2d−1
, 1 + 2L−1
2d+1
2
d −1
lim
=
=2+ d
∈ (2, 4]
d
⌊L/2⌋+1
L→∞
2 −1
2 −1
d
2

(specifically 4 in d = 1, 8/3 in d = 2, 16/7 in d = 3, 32/15 ≈ 2.1333 in d = 4,
approaching 2+ as d → ∞).
(d) Exact Kotecký–Preiss pinned-sum reblocking contraction and all-scale stability

> 1 for supercritical (d, L), and set
ball. Let α(d, L) := max 1 + 1+2d+11 Dconn , ⌊L/2⌋+1
d
2
d
M0 := 2 + 1.

5


(i) (Pinned-sum operator norm contraction): For any finite family F of large fine polymers
L
L
(|X | ≥ M0 and |X| ≥ α|X |), any activity K : F P
→ R, any κ ≥ 0, and any coarse
d
block y0 ∈ Z , the reblocked activity (Blg K)(Y ) := X∈F :X L =Y K(X) satisfies, with
qKP := Ld e−κ(α−1)M0 ,
X
|(Blg K)(Y )| eκ|Y | ≤ qKP
Y ∋y0

X

max

−1
x0 ∈πL
(y0 )

|K(X)| eκ|X| .

X∈F :x0 ∈X

d ln L
(ii) (All-scale invariant stability ball): Whenever κ > κKP
crit (d, L) := (α−1)M0 , we have
0 < qKP < 1. Consequently, any multi-scale pinned norm sequence ρk ≥ 0 obeying
ρk+1 ≤ qKP ρk + ε (ε ≥ 0) satisfies
k
k
ρk ≤ qKP
ρ0 + (1 − qKP
)ρ∗ ,

ρ∗ :=

ε
1 − qKP

(∀k ≥ 0),

so [0, ρ∗ ] is invariant across all RG scales k ≥ 0 uniformly in volume.
Remark 2.2 (Comparison with Brydges (2009) and norm-dependent contraction thresholds).
Brydges’ large-set regulator lemma [6] gives an explicit sufficient condition for reblocking
contraction at scale L ≥ 2d + 1 (17 in d = 4) with an excess constant of order (1 + 2d+1 )−1 ,
using a fine-cardinality definition of small sets with an additive correction. Theorem 2.1(a)
lowers the sufficient blocking scale for coarse-cardinality contraction to the exact threshold
(∞)
Lc (d) = 2d−1 +1 (9 in d = 4, approximately a factor of 2), trading the smaller blocking scale for a
weaker immediate excess αdel −1 = 1/(1+2d+1 (2d −1)) (1/481 in d = 4). Regarding
the two norms
P
in Table 1, the Kotecký–Preiss pinned sum norm [21, 12] ∥K∥κ := supx0 X∋x0 |K(X)|eκ|X|
dominates the pointwise norm supX |K(X)|eκ|X| ; finiteness ∥K∥κ < ∞ is therefore a stronger
hypothesis that absorbs the lattice-animal entropy into the norm itself (passing from a pointwise
bound |K(X)| ≤ ρe−κ0 |X| to ∥K∥κ < ∞ requires κ0 > κ + cent , where cent = 1 + ln zd , with
lattice coordination number z4 = 34 − 1 = 80 for L∞ ). If one works directly in the pointwise
norm without absorbing entropy into ∥K∥κ , summing over x0 ∈ πL−1 (y0 ) and n = |X| ≥ ⌈α|Y |⌉
yields
|(Blg K)(Y )| eκ|Y | ≤ Ld eκ|Y |

X

e(cent −κ)n ρ ≤

n≥⌈α|Y |⌉

Ld
1 − e−(κ−cent


 
exp
−
(α
−
1)κ
−
αc
|Y | ρ
ent
)

α
for κ > cent , requiring κ > α−1
cent > cent plus root and geometric-tail factors. Table 1
pw
KP
reports κcrit and κcrit side by side as distinct thresholds in their respective Banach norms
(not as an improvement within the same norm). Moreover, near the critical scale (L = 9, 16),
αdel − 1 = 1/481 yields very large thresholds (κKP
crit ≈ 249, 314), so the stability ball is practically
effective only at larger scales in the linear-moat regime (L ≥ 32; at L = 64, κKP
crit ≈ 0.921,
corresponding to pointwise decay κ0 > 0.921 + cent ≈ 6.303; see also Figure 1).

Proof of Theorem 2.1. Part (a)(i): Consecutive points p(t), p(t + 1) satisfy |p(t)i − p(t + 1)i | ≤ 1
in every coordinate (the first d − 1 coordinates toggle in {L − 1, L} and the d-th coordinate
increments by 1), so XM is L∞ -connected. If πL (p(t1 )) = πL (p(t2 )), the d-th coordinate
gives ⌊t1 /L⌋ = ⌊t2 /L⌋, so |t1 − t2 | < L ≤ 2d−1 , while the first d − 1 coordinates satisfy
⌊(L − 1)/L⌋ = 0 ̸= 1 = ⌊L/L⌋ and recover every binary bit of t mod 2d−1 , forcing t1 = t2 . Thus
L
|XM | = |X M | = M .
Part (a)(ii): By induction on d ≥ 1. Suppose X ⊂ Zd is L∞ -connected, πL is injective on
X, and L ≥ 2d−1 + 1. If some coordinate i0 had coarse diameter ≥ 2, choose x0 , x1 ∈ X with
πL (x0 )i0 + 2 ≤ πL (x1 )i0 and let c := πL (x0 )i0 + 1. Taking the first arrival of an L∞ -path in X at
[Lc + L − 1, ∞) and backtracking to its last preceding visit to (−∞, Lc] gives a connected subset
S ⊂ X inside the slab {πL (z)i0 = c} with two points u, v ∈ S satisfying |ui0 − vi0 | = L − 1. A
6


shortest path in S yields L − 1 < |S|. For d = 1, injectivity forces |S| ≤ 1, contradicting L ≥ 2.
For d ≥ 2, dropping coordinate i0 maps S injectively onto an L∞ -connected 1-cell-per-block
set S ′ ⊂ Zd−1 ; since L ≥ 2d−1 + 1 > 2d−2 + 1, induction gives |S| = |S ′ | ≤ 2d−1 , contradicting
L − 1 < |S|. Hence every coarse coordinate takes at most two consecutive values {mi , mi + 1},
L
giving |X| = |X | ≤ 2d .
Part (b): Fix i0 ∈ {1, . . . , d}. Along any L1 -edge {a, b} ⊂ X, if πL (a)i0 = πL (b)i0 then
ai0 = bi0 (otherwise L1 -adjacency forces ak = bk for all k ̸= i0 , contradicting injectivity of πL ).
If πL (a)i0 < πL (b)i0 , then ai0 = Lq + L − 1 and bi0 = L(q + 1), so Ii0 (z) := ⌊(zi0 + 1)/L⌋ equals
q + 1 at both a and b (since L ≥ 2). By connectivity, Ii0 is constant on X, confining πL (x)i0 to
two consecutive integers {mi0 , mi0 + 1} and yielding |X| ≤ 2d .
L
Part (c)(i): Partition Y := X = Y1 ⊔ Y2 into 1-cell and multi-cell blocks, with X = X1 ⊔ X2
and excess E := |X| − |Y | = |X2 | − |Y2 | ≥ |Y2 |, so |X2 | ≤ 2E. By Parts (a)(ii) and (b), X2 =
̸ ∅.
Every x ∈ X1 connects inside X1 to some u ∈ B := {u ∈ X1 : ∃v ∈ X2 , v ∼ u}, and each
component C(u) of X1 has |C(u)| ≤ 2d , so |X1 | ≤ 2d |B|. For each v ∈ X2 , since L ≥ 2, the
residue vi mod L cannot equal both 0 and L − 1, so neighbors of v outside πL (v) meet at
most Dconn distinct coarse blocks (2d − 1 for L∞ , d for L1 ). Injectivity of πL on X1 yields
|B| ≤ Dconn |X2 | ≤ 2Dconn E, whence |Y | = |X1 | + |Y2 | ≤ (2d+1 Dconn + 1)E.
Part (c)(ii): Partition Y into 2d parity classes Yσ := {y ∈ Y : y mod 2 = σ}. By pigeonhole,
some Yσ satisfies 2d |Yσ | ≥ |Y | > 2d , so |Yσ | ≥ 2. Distinct y, y ′ ∈ Yσ satisfy ∥y − y ′ ∥∞ ≥ 2, so
their moats U (y) := {x ∈ X : Lyi − r ≤ xi ≤ Lyi + L − 1 + r ∀i} (r := ⌊L/2⌋) are pairwise
disjoint (as 2r ≤ L). Along an L∞ -path from πL−1 (y) to πL−1 (y ′ ), the L∞ -distance to πL−1 (y)
changes by at most 1 per step from 0 to ≥ r + 1, placing at least r + 1 cells in each U (y).
Summing over Yσ gives |X| ≥ (r + 1)|Yσ | ≥ r+1
|Y |. Since L1 -adjacency implies L∞ -adjacency,
2d
1
the same bound holds for L -connected polymers.
Part (c)(iii): For the supercritical Seam Zig-Zag XkL (L > 2d−1 ), injectivity of the dth coordinate gives |XkL | = kL. For each coarse slice q ∈ {0, . . . , k − 1}, the interval t ∈
L
[qL, qL + L − 1] has length L > 2d−1 and therefore hits every residue modulo 2d−1 , so XkL =
{0, 1}d−1 × {0, . . . , k − 1} has exact cardinality k2d−1 . For the Diagonal-Corner chain Xkdiag ,
each corner Cm = {mL − 1, mL}d has 2d pairwise L∞ -adjacent cells with coarse image {m −
1, m}d , and each interior diagonal bridge Bm = {(mL + r, . . . , mL + r) : 1 ≤ r ≤ L − 2}
has L − 2 cells linking (mL, . . . , mL) ∈ Cm to ((m + 1)L − 1, . . . , (m + 1)L − 1) ∈ Cm+1
with πL (Bm ) = {(m, . . . , m)} ⊂ πL (Cm ). Since C1 , B1 , . . . , Bk−1 , Ck are pairwise disjoint and
S
diag
πL (Cm+1 ) ∩ m
| =
j=1 πL (Cj ) = {(m, . . . , m)} (a single block), induction on k gives |Xk
L

k · 2d + (k − 1)(L − 2) and |Xkdiag | = 1 + k(2d − 1). The crossover identity follows from
d+1
⌊L/2⌋+1
2d = 2 · 2d−1 , and dividing 1 + 2L−1
gives the exact limit 22d −1 = 2 + 2d2−1 as L → ∞.
d −1 by
2d
L

Part (d): For any coarse block y0 ∈ Zd , every X ∈ F with X = Y ∋ y0 satisfies
|X| − |Y | ≥ (α − 1)|Y | ≥ (α − 1)M0 , so eκ|Y | ≤ e−κ(α−1)M0 eκ|X| . Applying the triangle inequality,
L
L
collapsing the disjoint union over Y = X , and noting that y0 ∈ X implies X meets at least
one fine cell x0 ∈ πL−1 (y0 ) (of which there are exactly Ld ), we obtain
X

X

|(Blg K)(Y )| eκ|Y | ≤ e−κ(α−1)M0

X

|K(X)| eκ|X|

−1
x0 ∈πL
(y0 ) X∈F :x0 ∈X

Y ∋y0

≤ Ld e−κ(α−1)M0

max

X

−1
x0 ∈πL
(y0 )
X∋x0

|K(X)| eκ|X| .

d ln L
When κ > (α−1)M
, ln qKP = d ln L − κ(α − 1)M0 < 0, so 0 < qKP < 1, and induction on k gives
0
ε
k ρ + (1 − q k )
ρk ≤ qKP
0
KP 1−qKP .

7


L

Fine-to-coarse ratio |X|/|X |

Seam Zig-Zag upper bound max(1, L/8)
Diagonal-Corner upper bound 1 + (L − 1)/15
Disjoint-Moat lower bound (⌊L/2⌋ + 1)/16

4

Crossover (16, 2)

2

(∞)

Lc

0

5

10

(4) = 9

15

20

25

30

35

Blocking scale L (in d = 4 dimensions)

Figure 1: Exact four-dimensional (d = 4) L∞ -polymer reblocking phase diagram. For L ∈
L
{2, . . . , 8}, Seam Zig-Zag achieves |X| = |X | (zero contraction). Strict contraction activates at
(∞)
Lc (4) = 9 via multi-cell deletion, Seam and Diagonal-Corner cross uniquely at L = 24 = 16,
and the Disjoint-Moat lower bound exceeds 1 for L ≥ 32 with large-L upper-to-lower ratio
converging to 32/15 ≈ 2.1333.
Table 1: Exact four-dimensional (d = 4, M0 = 17) L∞ -reblocking constants and 85-digit
interval-certified contraction thresholds in two distinct Banach norms (Remark 2.2): pinned-sum
pw
4 ln L
κKP
crit = (α−1)M0 (absorbing animal entropy into ∥K∥κ < ∞) and pointwise κcrit (cent = 1+ln 80 ≈
5.3820266). Note that κKP
crit ≈ 249, 314 near Lc = 9 are practically large, while linear-moat scaling
(L ≥ 32) lowers κKP
sharply.
crit
Scale L
2, . . . , 8
9
16
32
64
→∞

3

Regime

α

Best Upper

Subcritical
none
1 (Seam)
(∞)
Critical Lc (4) 482/481 9/8 = 1.125 (Seam)
Crossover 24
482/481
2 (Seam = Diag)
Linear-Moat
17/16
46/15 ≈ 3.067 (Diag)
Linear-Moat
33/16
78/15 = 5.200 (Diag)
Asymptotic
∼ L/32
∼ L/15 (Diag)

Upper / αmoat

κKP
crit (Pinned)

κpw
crit (Pointwise)

≥ 3.200
3.600
3.556
2.886
2.521
→ 32/15 ≈ 2.133

∞ (fails)
248.6741
313.7918
13.0475
0.9210
→ 0+

∞ (fails)
2842.811
2907.929
104.5419
11.3686
→ cent ≈ 5.382

Reflection-Positivity Obstructions and the 3-Phase Temporal
Symbol

When a reflection-positive lattice action undergoes Symanzik improvement or multi-scale RG
blocking, the resulting effective action acquires temporal range R ≥ 2, and coarse-grained
observables act through a compressed transfer operator P T L P . We establish three sharp
algebraic and spectral obstructions.
Definition 3.1 (Anti-upper-triangular link-reflection Hankel matrix). For an integer range
R ≥ 1 and real couplings J1 , . . . , JR ∈ R (with Jr = 0 for r > R), the R × R link-reflection
cross-coupling Hankel matrix H (R) (J) ∈ RR×R across the link hyperplane t = −1/2 is defined by
(
Ji+j+1 if i + j + 1 ≤ R,
(R)
Hij (J) :=
0 ≤ i, j ≤ R − 1.
0
if i + j + 1 > R,
Theorem 3.2 (Reflection-Positivity Obstructions and 3-Phase Temporal Symbol).
(a) Exact Hankel determinant, linear inertia subspaces, and cross-coupling RP
obstruction. Let R ≥ 1 and JR ̸= 0, and set k := ⌊R/2⌋. Then H := H (R) (J) is symmetric
and satisfies:
8


(i) (Exact determinant): det H = (−1)R(R−1)/2 JRR ̸= 0.
(ii) (Isotropic subspace): Every vector v ∈ RR with vi = 0 for i < R − k satisfies v T Hv = 0.
(iii) (Linear negative- and positive-definite subspaces): There exist explicit injective linear
maps Φ− , Φ+ : Rk → RR such that for every x ∈ Rk ,
Φ− (x)T HΦ− (x) = −2∥x∥22 ,

Φ+ (x)T HΦ+ (x) = +2∥x∥22 .

By Sylvester’s law of inertia and (i), H has at least k strictly negative and at least k
strictly positive eigenvalues, with exact negative inertia n− (H) = R/2 for R even and
(R − sgn(JR ))/2 for R odd.
(iv) (Universal R ≥ 2 obstruction): For every R ≥ 2, the explicit vector v = 2JR e0 −
(J1 + 1)eR−1 satisfies v T Hv = −4JR2 < 0 (complementing the one-line positivesemidefiniteness obstruction that HR−1,R−1 = 0 would force the last row of any PSD matrix to vanish, contradicting H0,R−1 = JR ̸= 0). Consequently, no finite-range quadratic
cross-coupling matrix of temporal range R ≥ 2 (JR ̸= 0) is positive semidefinite across a
link reflection (nor across a site reflection for R ≥ 3, where Hijsite = Ji+j+2 has the same
anti-upper-triangular structure). In the quantum spin/Majorana framework of Jaffe–
Janssens [17] (for RP across all β > 0), this obstructs positive cross-coupling link-RP
(R ≥ 2) and site-RP (R ≥ 3). Independently, for any bosonic Gaussian temporal action
with real polynomial symbol Q(cos p) of degree R ≥ 2 P
whose roots r1 , . . . , rR ∈ R\[−1, 1]
are real and simple, the residue-at-infinity identity R
j=1 Resrj (1/Q) = 0 implies that
either at least one reduced spectral weight wj := − sgn(rj ) Resrj (1/Q) (propagator
q
weight wj / rj2 − 1) is negative (breaking both link-RP and site-RP, as happens whenever all rj > 1) or at least one pole lies in (−∞, −1) carrying a negative transfer-matrix
eigenvalue λj = −e− arccosh(−rj ) < 0 (breaking link-RP, as in Phase I below); likewise,
non-real complex-conjugate roots violate both link-RP and site-RP.
(b) Non-Markovianity of RG transfer-matrix compression (n = 2 vs. all n ≥ 3). Let
T, P ∈ Rm×m be symmetric with P 2 = P .
(i) (n = 2 operator dominance and spectral-gap monotonicity): For every v ∈ Rm ,

v T P T 2 P − (P T P )2 v = ∥(I − P )T P v∥22 ≥ 0.
Moreover, if λ ≥ 0 and wT T w ≤ λ∥w∥22 for all w ∈ Rm , then v T (P T P )v ≤ λ∥v∥22
for all v ∈ Rm (note that λ ≥ 0 is sharp: for T = −I, L odd, and P = diag(1, 0),
λmax (P T L P ) = 0 > −1 = λmax (T L )).
(ii) (Universal n ≥ 3 breakdown): Define the orthonormal pair u = 13 (2, 2, 1)T , w =
1
1
T
T
T
3 (2, −1, −2) , the symmetric rank-2 contraction T = uu + 16 ww (0 ≤ T ≤ I), the
orthogonal projection P = diag(1, 1, 0), and the fixed vector v = (1, −1, 0)T . Then


1
1
v T P T 2 P − (P T P )2 v =
> 0,
v T P T 3 P − (P T P )3 v = −
< 0,
576
41472

and strictly v T P T n P − (P T P )n v < 0 for every integer n ≥ 3.
(c) Exact 3-phase diagram of the O(a2 )-normalized range-2 temporal symbol. Consider
the canonical O(a2 )-normalized range-2 temporal-channel symbol with effective spatial mass
squared M 2 > 0:


1
2
2
2
A(p) := M + (1 − 4c1 )(2 − 2 cos p) + c1 (2 − 2 cos 2p) = M + p + − − c1 p4 + O(p6 ).
12

9


Setting u = cos p, we have A(p) = Q(u) := −4c1 u2 + (8c1 − 2)u + (M 2 + 2 − 4c1 ), with exact
2
discriminant ∆(c1 , M 2 ) = 4(1 + 4M 2 c1 ). Excluding the unstable region c1 ≥ 14 + M
16 (where
1
Q(−1) ≤ 0), the Wilson line c1 = 0, and the critical curve c1 = − 4M
2 , this classifies the
stable region into three exact algebraic phases:
2

(i) Phase I (0 < c1 < 14 + M
16 ): Q(u) has two real roots r1 > 1 and r2 < −1, and


1
1
1
1
1
,
=
+
> 0.
Q(u)
4c1 (r1 − r2 ) r1 − u u − r2
4c1 (r1 − r2 )
By Fourier inversion, the real-space propagator decomposes into two positive spectral
weights at λ1 = e− arccosh(r1 ) ∈ (0, 1) and λ2 = −e− arccosh(−r2 ) ∈ (−1, 0) (yielding exact
site-RP and T 2 > 0, while link-RP fails due to λ2 < 0).
1
(ii) Phase II (− 4M
2 < c1 < 0): Q(u) has two real roots 1 < r1 < r2 and


1
1
1
1
1
,
=
−
> 0,
Q(u)
(−4c1 )(r2 − r1 ) r1 − u r2 − u
(−4c1 )(r2 − r1 )

yielding a physical pole at m1 = arccosh(r1 ) and a negative-norm Ostrogradsky ghost
at mghost = arccosh(r2 ) (violating link-RP, site-RP, and T 2 ≥ 0). In the M 2 ↓ 0 limit
for tree-level Symanzik (c1 = −1/12),
r2 = 7, reproducing the exact Lüscher–Weisz
√
ghost mass arccosh(7) = 2 ln(2 + 3) ≈ 2.6339158 [22].
1
(iii) Phase III (c1 < − 4M
2 ): ∆ < 0 and Q(u) > 0 for all u ∈ R, so both poles are non-real
complex conjugates.

Remark 3.3 (Spatial-dispersion scope for 4D improved lattice actions). Theorem 3.2(c) (illustrated
in Figure 2) characterizes the exact temporal-channel symbol A(p) for arbitrary effective spatial
parameter M 2 > 0. For an additive scalar action with unimproved 3D spatial Laplacian
M 2 = p̂2⊥ ∈ [0, 12], Phase III is entered universally once c1 < −1/48: for M 2 > 3 at the
Symanzik value c1 = −1/12, M 2 > 250/331 ≈ 0.7553 at the Iwasaki value c1 = −0.331, and
M 2 > 1250/7044 ≈ 0.1775 at the DBW2 value c1 = −1.4088. If the
P3 3D spatial Laplacian is
2
instead isotropically improved with the same c1 < 0, then Miso (p⊥ ) = j=1 [(1−4c1 )(2−2 cos pj )+
c1 (2 − 2 cos 2pj )] attains a strictly larger Brillouin-zone ceiling 12(1 − 4c1 ) (16 for Symanzik,
27.888 for Iwasaki, 79.6224 for DBW2), pushing these actions even deeper into Phase III. Full
4D SU (N ) rectangle-improved gauge actions further couple temporal and spatial polarizations
beyond the additive scalar symbol, so Theorem 3.2(c) serves as the exact temporal-channel
prototype.
Proof of Theorem 3.2. Part (a): For (i), induction on R using Laplace expansion along
the last row i = R − 1 (whose only nonzero entry is HR−1,0 = JR ) yields det H (R) (J) =
(−1)R−1 JR det H (R−1) (J(· + 1)) = (−1)R(R−1)/2 JRR . For (ii), if vi = 0 for i < R − k, every
pair (i, j) with vi vj ̸= 0 has i + j + 1 ≥ 2(R − k) + 1 ≥ R + 1 > R, so Hij = 0 and
v T Hv = 0. For (iii), the upper-right k × k block Ml,m := Hl,R−1−m vanishes for l > m and
has constant diagonal Ml,l = JR ̸= 0, hence det M = JRk =
̸ 0 and M −1 exists as a linear
matrix. For s ∈ {−1, +1}, setting Al,j := Hl,j (0 ≤ l, j < k) and Bs := M −1 (sIk − 12 A),
the explicit linear map Φs (x) ∈ RR placing x in the top k entries, Bs x in the reversed
bottom k entries, and 0 in the middle entry (when R is odd) is manifestly injective and
satisfies Φs (x)T HΦs (x) = 2s∥x∥22 since the bottom-bottom block vanishes and the top-top
block cancels the cross terms. Combining dim im Φ± = k with det H = (−1)R(R−1)/2 JRR and
Sylvester’s law of inertia fixes n− (H) for both even and odd R. For (iv), direct expansion
gives (2JR e0 − (J1 + 1)eR−1 )T H(2JR e0 − (J1 + 1)eR−1 ) = −4JR2 < 0. For the bosonic Gaussian
symbol 1/Q(u) of degree R ≥ 2 with simple real roots rj ∈ R \ [−1, 1], Cauchy’s residue
Rπ
PR
sgn(r ) |t|
1
eipt
q j λ
theorem at ∞ gives
j=1 Resrj (1/Q) = 0; Fourier inversion 2π −π rj −cos p dp =
j
2
rj −1

10


Rectangle coupling c1

1

Unstable (Q(−1) < 0)
Phase I: Site-RP & T 2 > 0

0 Phase II: Real Ghost

Symanzik (−1/12) crosses at M 2 = 3
Iwasaki (−0.331) at M 2 ≈ 0.755
2

Stability edgePoles
c1 = 14 + M
16
Phase III: Complex-Conjugate
Wilson action c1 = 0 (exact link-RP)
1
DBW2 (−1.4088) at M 2 ≈ 0.177
Phase II/III boundary c1 = − 4M
2

−1

0

1

2

3

4

5

6

3D spatial momentum squared M

7
2

8

9

10

11

12

= p̂2⊥ (unimproved 3D BZ [0, 12])

Figure 2: Exact three-phase diagram of the O(a2 )-normalized range-2 temporal-channel symbol
A(p) = M 2 + (1 − 4c1 )(2 − 2 cos p) + c1 (2 − 2 cos 2p) across M 2 ∈ [0, 12] (unimproved spatial
Laplacian; see Remark 3.3 for isotropically improved spatial ceilings). At M 2 = 1, c1 = −1/12
lies in Phase II with exact physical mass m1 ≈ 1.006296 and Ostrogradsky ghost mass mghost ≈
2.551083; at M 2 = 0, mghost = arccosh 7 ≈ 2.633916.
with λj = sgn(rj )e− arccosh |rj | yields reduced spectral weight wj = − sgn(rj ) Resrj (1/Q)
q
P − Resrj (1/Q)
1
(propagator coefficient wj / rj2 − 1) (since Q(u)
= j
). Thus if all rj > 1, then
rj −u
P
P
j wj = −
j Resrj (1/Q) = 0 forces some wj < 0 (breaking link-RP and site-RP), while any
rj < −1 produces λj < 0 (breaking link-RP).
Part (b): Setting Q := I −P , we have QT = Q = Q2 and P T 2 P −(P T P )2 = (QT P )T (QT P ),
yielding v T (P T 2 P − (P T P )2 )v = ∥QT P v∥22 ≥ 0 (the Kadison–Choi–Hansen–Pedersen operator
Jensen inequality [19, 8, 15, 16]). For λ ≥ 0, v T (P T P )v = (P v)T T (P v) ≤ λ∥P v∥22 ≤ λ∥v∥22 .
For the universal n ≥ 3 counterexample, completing {u, w} with z = 13 (1, −2, 2)T gives xT T x =
1
(u · x)2 + 16
(w · x)2 ∈ [0, ∥x∥22 ]. Orthonormality gives T n = uuT + 16−n wwT for n ≥ 1, and


17/36 31/72
T
n
−n
v ⊥ P u, v · P w = 1 give v (P T P )v = 16 . Meanwhile (P T P )|R2 = A2 :=
31/72 65/144
T
has positive entries with both row sums exceeding 1/2. Writing yn = (an , bn ) := An2 (1, −1)T ,
1
1 T
37
59 T
5
exact rational arithmetic gives y1 = ( 24
, − 48
) and y2 = ( 3456
, 6912
) , so a2 − b2 = 2304
, yielding
−2
−3
16 − (a2 − b2 ) = 1/576 and 16 − (a3 − b3 ) = −1/41472. Since both entries of y2 are strictly
11
at least 11/1296 > 0, induction gives ak+2 , bk+2 ≥ 2−k · 1296
for all k ≥ 0. Symmetry of A2
121
1
T
2(k+2)
2
2
−k
v = ak+2 + bk+2 ≥ 4 · 1679616 > 256−k · 65536
then yields v (P T P )
= 16−2(k+2) and
17 2
2057
1
T A y
−k ·
−k ·
−(2(k+2)+1)
v T (P T P )2(k+2)+1 v = yk+2
2 k+2 ≥ 36 ak+2 ≥ 4
60466176 > 256
1048576 = 16
for all k ≥ 0.
Part (c): Using cos 2p = 2 cos2 p − 1 yields A(p) = Q(cos p) and ∆ = 4(1 + 4M 2 c1 ). Writing
√
2
4c1 −1+s
s = 1 + 4M 2 c1 when 1 + 4M 2 c1 > 0, Phase I (0 < c1 < 14 + M
> 1 and
16 ) gives r1 =
4c1
4c1 −1−s
1−4c1 −s
1−4c1 +s
1
< −1; Phase II (− 4M 2 < c1 < 0) gives 1 < r1 = −4c1 < r2 = −4c1 ; and
r2 = 4c1
Phase III (1 + 4M 2 c1 < 0) gives (−4c1 )Q(u) = ((−4c1 )u + 4c1 − 1)2 − (1 + 4M 2 c1 ) > 0 for all
u ∈ R.

4

Perturbed-RP Spectral Ceilings and Vacuum-Channel Torus
Brackets

We nextR analyze quantitative spectral-gap reconstruction from a Euclidean two-point function
G(t) = [0,1] λt dµ(λ) generated by a positive finite Borel measure µ on [0, 1] (where λ = e−E
is the vacuum-subtracted transfer-matrix spectral parameter), both in infinite Euclidean time

11


with an explicit error floor ε > 0 and in the vacuum-channel (exact Gaussian) periodic temporal
torus model T2M of even length 2M [20].
Theorem 4.1 (Binary-Entropy Hölder Spectral Ceiling and Vacuum-Channel Torus Brackets).
Let µ be a positive finite Borel measure on R.
(a) Binary-entropy Hölder spectral-weight ceiling and sharp saturation. Let
C, γ, E, ε > 0 with E < γ, set θ := E/γ ∈ (0, 1), and define
1−θ

 θ 

ε
C
1
C(γ − E)
H2 (θ) θ 1−θ
,
Φ(C, γ, E, ε) :=
=e
C ε ,
t∗ := ln
θ
1−θ
γ
Eε
where H2 (θ) := −θ ln θ − (1 − θ) ln(1 − θ) is the binary Shannon entropy. Assume Eε ≤
C(γ − E) (equivalently t∗ ≥ 0).
R
(i) (Continuous Euclidean time): If [0,1] λt dµ(λ) ≤ Ce−γt + ε for all real t ≥ 0, then
µ([e−E , 1]) ≤ Φ(C, γ, E, ε).
(ii) (Discrete lattice time and asymptotic sharpness of eE ): If
for all n ∈ N, then
µ([e−E , 1]) ≤ eE Φ(C, γ, E, ε).

R

[0,1] λ

n dµ(λ) ≤ Ce−γn + ε

Moreover, the factor eE is asymptotically sharp as a supremum over parameters:
for fixed E, ε > 0 and C := ε(eE − 1), the single-atom discrete correlation G∗ (n) =
(εeE )e−En satisfies G∗ (n) ≤ Ce−γn + ε for every γ > E and every n ∈ N, while
(εeE )/Φ(C, γ, E, ε) → eE as γ → ∞.
(iii) (Exact continuous-time single-atom saturation): For every C, γ, E, ε > 0 with E < γ,
the single-atom correlation G∗ (t) := Φ(C, γ, E, ε)e−Et satisfies G∗ (t) ≤ Ce−γt + ε for
all t ∈ R, with exact equality G∗ (t∗ ) = Ce−γt∗ + ε at t = t∗ .
effective-mass upper bound and log-convexity. Let m ≥ 0 and G(t) :=
(b) Perturbed
R
t dµ(λ) (t ∈ N). Then:
λ
−m
[0,e
]
(i) G(t + 1) ≤ e−m G(t) and G(t + 1)2 ≤ G(t)G(t + 2) for all t ∈ N;
e − G(t)| ≤ ηt and |G(t
e + 1) − G(t + 1)| ≤ ηt+1 with G(t
e + 1) > ηt+1 and
(ii) if |G(t)
e + ηt > 0, then
G(t)
!
e + 1) − ηt+1
G(t
m ≤ − ln
.
e + ηt
G(t)
(c) Vacuum-channel (Gaussian) periodic-torus T2M spectral-gap brackets. Let M ≥ 1,
mL ≥ 0, and define the vacuum-channel (single-wrap) periodic-torus correlation on T2M by
Z

GL (t) :=
λt + λ2M −t dµ(λ)
(0 ≤ t ≤ 2M ).
[0,e−mL ]

Then:
(i) (Midpoint bracket): cosh(M mL ) GL (M ) ≤ GL (0).
(ii) (All-slice cosh-ratio bracket): For every 0 ≤ t < M ,


cosh (M − t)mL GL (t + 1) ≤ cosh (M − t − 1)mL GL (t).
(iii) (Exact thermal-shift identity and exponential convergence): For every integer k ≥ 1,
0≤

cosh((k − 1)mL )
e−mL (e2mL − 1)
− e−mL =
≤ 2 sinh(mL ) e−2kmL .
cosh(kmL )
e2kmL + 1
12


R
Remark 4.2 (Scope on interacting periodic tori). The representation GL (t) = [0,e−mL ] (λt +
λ2M −t ) dµ(λ) is exact for free/Gaussian periodic fields on T2M and captures the vacuum-toexcited channel of a transfer matrix T . By contrast, a general interacting finite-temperature trace
2M −t OT t O)/Z − ⟨O⟩2 also contains excited-to-excited thermal wrapcorrelator CL (t)
P= Tr(T 2 −(2M
−t)Ei −tEj /Z, including constant-in-t diagonal terms O =
around terms i,j≥1 |Oij | e
0
ii ̸
that can violate the vacuum-channel midpoint bracket cosh(M mL )CL (M ) ≤ CL (0) at small
M . Theorem 4.1(c) therefore applies strictly to the vacuum-channel (and exact Gaussian)
periodic-torus model; in interacting trace correlators, multiplying by cosh(M mL ) causes excitedto-excited diagonal
thermal contributions to enter the midpoint bracket at order O(e−M mL )
P
(weighted by i≥1 |Oii |2 /Z).
Proof. Part (a): For (i), Markov’s inequality on [e−E , 1] ⊆ [0, 1] at t∗ ≥ 0 gives e−Et∗ µ([e−E , 1]) ≤
C/θ θ
ε
Ce−γt∗ + ε = 1−θ
, and multiplying by eEt∗ = ε/(1−θ)
yields Φ(C, γ, E, ε). For (ii), evaluating
−γn
−γt
∗ ≤ e
∗ and eEn∗ ≤ eE eEt∗ , producing the factor
Markov at n∗ := ⌈t∗ ⌉ ∈ [t∗ , t∗ + 1) gives e
eE . For asymptotic sharpness, take C = ε(eE − 1): at n = 0, G∗ (0) = εeE = C + ε, while
for every n ≥ 1, G∗ (n) = εeE(1−n) ≤ ε ≤ Ce−γn + ε. Meanwhile, as γ → ∞ (θ = E/γ ↓ 0),
ln Φ = ln ε + θ ln(eE − 1) − θ ln θ − (1 − θ) ln(1 − θ) → ln ε, so Φ → ε and (εeE )/Φ → eE . For
(iii), weighted AM–GM aθ b1−θ ≤ θa + (1 − θ)b with a = (C/θ)e−γt and b = ε/(1 − θ) gives
Φe−Et ≤ Ce−γt + ε for all t ∈ R with equality at t = t∗ .
Part (b): Monotonicity G(t+1) ≤ e−mRG(t) is immediate from λ ≤ e−m , giving the perturbed
upper bound; log-convexity follows from [0,e−m ] (s + λ)2 λt dµ(λ) ≥ 0 for all s ∈ R.
Part (c): Set r := e−mL ∈ (0, 1], so 2 cosh((M − s)mL )rM = rs + r2M −s . Multiplying the
midpoint bracket by 2rM yields the integral of 2(rM − λM )(1 − (λr)M ) ≥ 0. Multiplying the
all-slice bracket by 2rM yields the integral of the exact nonnegative factorization
(λt + λ2M −t )(rt+1 + r2M −t−1 ) − (λt+1 + λ2M −t−1 )(rt + r2M −t )


= (r − λ)(λr)t 1 − (λr)k + (λr)t (1 − λr) rk − λk ≥ 0,
where k := 2(M − t) − 1 ≥ 1. Expanding cosh in exponentials gives the exact thermal-shift
identity and bound.

5

Quantitative Osterwalder–Schrader to Wightman Analytic
Continuation

We now connect Euclidean control above an ultraviolet cutoff τ ≥ τ0R > 0 and a mass gap
m ≥ 0 to real-time Minkowski Wightman two-point functions W2 (s) = [m,∞) e−isE dρ(E). Let
C+ := {z = τ + is ∈ C : τ > 0} and define the slit right half-plane Ω := C+ \ [τ0 , ∞).
Definition 5.1 (Conformal harmonic measure on Ω = C+ \ [τ0 , ∞)). For τ0 > 0, τ ≥ 0, and
s ∈ R, set
p
p
D(τ0 , τ, s) := (τ + τ0 )2 + s2 + (τ − τ0 )2 + s2 ,
2τ
D(τ0 , τ, s)
u(τ0 , τ, s) :=
,
v(τ0 , τ, s) :=
,
D(τ0 , τ, s)
2τ0
and define the harmonic measure and complex conformal coordinate
ωτ0 (τ, s) :=


2
arcsin u(τ0 , τ, s) ,
π

Wτ0 (τ, s) :=

where sgn(s) = 1 for s ≥ 0 and −1 for s < 0.

13


2
arcsin u + i sgn(s) arccosh v ,
π


Theorem 5.2 (Quantitative OS-to-Wightman Stability and Two-Regime Smeared Decay). Let
τ0 > 0, M0 > 0, m ≥ 0, and 0 < ε ≤ 2M0 .
(a) Exact conformal harmonic measure. For every τ ≥ 0 and s ∈ R, u ∈ [0, 1], v ≥ 1,
ωτ0 (τ, s) ∈ [0, 1], ωτ0 (τ, −s) = ωτ0 (τ, s), and (u, v) satisfy the exact conformal equations
τ
uv = ,
τ0

2

2


(1 − u )(v − 1) =

s
τ0

2
,

π
 τ + is
sin Wτ0 (τ, s) =
.
2
τ0

Consequently, ωτ0 (τ, s) = Re Wτ0 (τ, s) is harmonic on Ω = C+ \ [τ0 , ∞) with exact boundary
values and limits:
(i) ωτ0 (0, s) = 0 for all s ∈ R (Minkowski axis);
(ii) ωτ0 (τ, 0) = 1 for all τ ≥ τ0 (Euclidean ray);
(iii) ωτ0 (τ, 0) = π2 arcsin(τ /τ0 ) for 0 ≤ τ ≤ τ0 (UV gap);
(iv) ω0 (τ, s) = 1 − π2 arctan(|s|/τ ) for τ > 0 (zero-cutoff limit τ0 ↓ 0).
(b) Wick-rotation stability and exact H ∞ (Ω) vs. H ∞ (C+ ) attainment dichotomy. Let
R
(j)
S2 (z) = [m,∞) e−zE dρj (E) (j = 1, 2) be two reflection-positive Schwinger functions with
(1)

(2)

ρj ([m, ∞)) ≤ M0 satisfying |S2 (τ ) − S2 (τ )| ≤ εe−mτ for all τ ≥ τ0 . Then for every
z = τ + is ∈ C+ ,
(1)

(2)

S2 (τ + is) − S2 (τ + is) ≤ e−mτ εωτ0 (τ,s) (2M0 )1−ωτ0 (τ,s) .
Furthermore, for the normalized class of bounded holomorphic functions g obeying |g(is)| ≤
2M0 and |g(τ )| ≤ ε on [τ0 , ∞):
∞
(i) (Pointwise attainment in the slit space
explicit function g∗ (z) :=
 H (Ω)): The
∞
exp Wτ0 (z) ln ε + (1 − Wτ0 (z)) ln(2M0 ) belongs to H (Ω) and attains exact equality
|g∗ (τ +is)| = εωτ0 (τ,s) (2M0 )1−ωτ0 (τ,s) at every point of Ω and both boundary components.

(ii) (Strict non-attainment in H ∞ (C+ )): Whenever 0 < ε < 2M0 , g∗ ∈
/ H ∞ (C+ ): specif
π2
ically, at τjump := τ0 cosh 4 ln(2M0 /ε) > τ0 , the upper and lower slit limits satisfy
g∗ (τjump ±i0+ ) = ∓iε and |g∗+ −g∗− | = 2ε > 0. More generally, no function g ∈ H ∞ (C+ )
attains equality at any point z0 ∈ Ω.
(c) Two-regime Gaussian contour-shift stability for smeared real-time Wightman
2
2
1
functions. For any Gaussian Minkowski test function φσ,s0 (s) := √2πσ
e−(s−s0 ) /(2σ )
(σ > 0, s0 ∈ R) and any contour shift τ > 0, the smeared real-time difference Iσ,s0 (ε) :=
(1)
(2)
|W2 (φσ,s0 ) − W2 (φσ,s0 )| obeys
τ2
Iσ,s0 (ε) ≤ 2M0 exp
− mτ
2σ 2


Z ∞


φσ,s0 (s)

−∞

ε
2M0

ωτ (τ,s)
0

ds.

For 0 < ε < 2M0 , set Lε := ln(2M0 /ε) > 0. This yields two distinct quantitative regimes:
(i) (Regime A: fixed shift τ > 0 and optimal mass-gap shift τ∗ = mσ 2 ): For m > 0,
τ2
2 with
the prefactor exp( 2σ
2 − mτ ) is uniquely minimized over τ > 0 at τ∗ = mσ
2
2
strict suppression e−m σ /2 < 1. For any fixed τ > 0, splitting the integral at R∗ :=
1/3
4τ√
σ2
L
gives, for all ε with R∗ ≥ |s0 | + τ + τ0 , the explicit stretched-logarithmic
ε
π 5
bound
 2


τ
2/3
Iσ,s0 (ε) ≤ 4M0 exp
−
mτ
exp
−γ
(τ,
σ)
L
,
1
ε
2σ 2
14


2/3
where γ1 (τ, σ) := 12 π√4τ5 σ
. Conversely, at any fixed τ > 0, the right-hand integral
bound itself decays strictly slower than every power εα (α > 0) as ε ↓ 0 (staying
2/3
≥ c0 exp(−CLε )), even though Iσ,s0 (ε) obeys the polynomial bound in (ii).
√
σ
(ii) (Regime B: adaptive shift τ (ε) = 2√
L and power-law Hölder stability): Choos2√ ε
σ
√
ing the ε-dependent shift τ (ε) := 2 2 Lε and splitting at |s − s0 | ≤ 2τ (ε), we have
ωτ0 (τ (ε), s) ≥ 1/4 throughout the inner interval whenever τ (ε) ≥ 4 max(τ0 , |s0 |) (equivalently ε ≤ 2M0 exp(−128 max(τ0 , |s0 |)2 /σ 2 )), yielding the explicit power-law Hölder
bound

3/16

3/16
ε
ε
−mτ (ε)
Iσ,s0 (ε) ≤ 4M0 e
≤ 4M0
.
2M0
2M0
p
p
Proof. Part (a): Let A :=
(τ + τ0 )2 + s2 and B :=
(τ − τ0 )2 + s2 , so D = A + B ≥
max(2τ, 2τ0 ), giving u ∈ [0, 1], v ≥ 1, ωτ0 ∈ [0, 1], and uv = τ /τ0 . Since A2 + B 2 = 2(τ 2 + τ02 + s2 )
and A2 − B 2 = 4τ τ0 , direct expansion gives D4 − 4(τ 2 + τ02 )D2 + 16τ 2 τ02 = 4s2 D2 , which divides
by 4τ02 D2 to yield (1 − u2 )(v 2 − 1) = (s/τ0 )2 . With αp
:= arcsin u and β := sgn(s) arccosh v,
sin(α + iβ) = sin α cosh β + i cos α sinh β = uv + i sgn(s) (1 − u2 )(v 2 − 1) = (τ + is)/τ0 . Thus
Wτ0 (z) = π2 arcsin(z/τ0 ) is holomorphic on Ω and its real part ωτ0 is harmonic on Ω. The
boundary values (i)–(iv) follow by direct evaluation.
(1)
(2)
Part (b): Set g(z) := emz (S2 (z) − S2 (z)), which lies in H ∞ (C+ ) with |g(z)| ≤ 2M0 and
|g(τ )| ≤ ε for τ ≥ τ0 . On Ω, the subharmonic function h(z) := ln |g(z)| − ωτ0 (z) ln ε − (1 −
ωτ0 (z)) ln(2M0 ) is bounded above by ln(2M0 /ε) and satisfies lim supz→ζ h(z) ≤ 0 on ∂Ω \ {∞}.
√
√
√
For any δ > 0, hδ (z) := h(z) − δ Re z → −∞ as |z| → ∞ in Ω (since Re z ≥ |z|1/2 / 2), so
hδ ≤ 0 on Ω; letting δ ↓ 0 yields h ≤ 0, proving the stability bound. For (i), g∗ ∈ H ∞ (Ω) satisfies
|g∗ (z)| = exp(Re Wτ0 (z) ln ε + (1 − Re Wτ0 (z)) ln(2M0 )) = εωτ0 (z) (2M0 )1−ωτ0 (z) identically. For
(ii), along the slit τ > τ0 we have Wτ0 (τ ± i0+ ) = 1 ± i π2 arccosh(τ /τ0 ), so at τjump the exponent
imaginary part is ∓ π2 , giving g∗ (τjump ± i0+ ) = ∓iε and |g∗+ − g∗− | = 2ε > 0. More generally,
if any g ∈ H ∞ (C+ ) attained h(z0 ) = 0 at some z0 ∈ Ω, the strong maximum principle on the
connected domain Ω would force h ≡ 0 on Ω, so ln |g(z)| ≡ ωτ0 (z) ln ε + (1 − ωτ0 (z)) ln(2M0 ) on
Ω (in particular g has no zeros in Ω, and by continuity |g(τ )| = ε > 0 on [τ0 , ∞), so ln |g| is
harmonic across (τ0 , ∞)). This would force ωτ0 to be harmonic on a neighborhood of (τ0 , ∞),
contradicting that ωτ0 ≤ 1 attains its strict interior maximum 1 along (τ0 , ∞).
Part (c): For each E ≥ m, Fubini’s theorem and the Gaussian Fourier transform yield
R∞
R
−(τ +is)E ds = e−is0 E− 21 σ 2 E 2 = ∞ φ
−isE ds, whence integrating against
−∞ φσ,s0 (s−iτ )e
−∞ σ,s0 (s)e
dρj (E) and inserting Part (b) gives the stated integral bound. Note the Rone-line Gaussian tail
inequality: for any R ≥ 0, since u2 ≥ (u − R)2 + R2 for u ≥ R, we have |s−s0 |>R φσ,s0 (s) ds ≤
2 2

(τ −mσ )
τ
e−R /(2σ ) . For (i), completing the square yields 2σ
− m 2σ , uniquely minimized
2 −mτ =
2σ 2
2
at τ∗ = mσ . When
R ≥ |s0 | + τ + τ0 and |s − s0 | ≤ R, we have |s| ≤ 2R and |τ ± τ0 | ≤ R, so
√
D(τ0 , τ, s) ≤ 2 5 R; since arcsin x ≥ x on [0, 1], ωτ0 (τ, s) ≥ π√2τ5 R . Splitting at R = R∗ equalizes
2

2

2

2

2 2

2/3

R∗
the inner exponent π√2τ
, giving the bound with
L and the tail exponent 2σ
2 at γ1 (τ, σ)Lε
5 R∗ ε
factor 2M0 (1 + 1) = 4M0 . Conversely, for fixed τ > 0 and s ≥ 2τ , D(τ0 , τ, s) ≥ 2s and arcsin x ≤
π
τ
2
1/3 ) gives
2 x give ωτ0 (τ, s) ≤ s ; restricting the integral to [R, R + σ] with R = max(2τ, (τ σ Lε )
2

2/3

2

a lower bound ≥ √12π e−(R+σ+|s0 |) /(2σ ) e−(τ /R)Lε ≥ c0 e−CLε , which dominates every power
εα (α > 0) as ε ↓ 0. For (ii), when τ ≥ 4 max(τ0 , |s0 |) and |s − s0 | ≤ 2τ , we have |s| ≤ 94 τ ,
p
p
τ + τ0 ≤ 54 τ , and |τ − τ0 | ≤ τ , whence D(τ0 , τ, s) ≤ ( (5/4)2 + (9/4)2 + 1 + (9/4)2 )τ < 5.05 τ .
2
Since π < 3.15 and 5.05 × 3.15 = 15.9075 < 16, we obtain ωτ0 (τ, s) ≥ π2 · 5.05
> 14 . Choosing
√
σ
τ2
1
τ2
3
τ (ε) = 2√
Lε gives 2σ
2 = 16 Lε , so both the inner exponent 2σ 2 − ωτ0 Lε ≤ − 16 Lε and the
2
2

2

(2τ )
τ
3
−mτ (ε) (ε/(2M ))3/16 .
Gaussian tail exponent 2σ
0
2 − 2σ 2 = − 16 Lε yield Iσ,s0 (ε) ≤ 4M0 e

15


6

Four-Layer Machine Verification and Statement Concordance

The formal, exact-rational, numerical, and bibliographic components of this manuscript are verified across four explicit verification layers on an isolated Linux compute environment (Lean 4.36.0
with Mathlib, Python 3.12, pdflatex):
Layer 1: Exact-rational zero-float verifier (src/verify_zero_float.py): Self-audited via
Python’s ast module to enforce AST=(0, 0, 0) (zero float/complex literals, zero
true divisions, zero float/complex calls). Verifies the subcritical and supercritical
Seam Zig-Zag polymers, the Diagonal-Corner chains (d ∈ {1..4}), the crossover and
d+1
exact asymptotic ratio 22d −1 , the Hankel determinant (−1)R(R−1)/2 JRR , linear back37
59 T
substitution and −4JR2 witness (R ∈ {1..8}), exact y2 = ( 3456
) and T n through
, 6912
n = 20, Symanzik/Iwasaki/DBW2 discriminants, isotropic ceilings, the Lüscher–Weisz
root r2 = 7, the Klein–Landau factorization, Pythagorean quartics, and the rational
inequalities behind Theorem 5.2(c)(ii).
Layer 2: 85-digit strict interval suite and regression tests (src/hp_certify.py and
tests/test_m4_paper10.py): Uses strict mpmath.iv endpoint separation and zerocontainment (zero .mid comparisons, zero float casts on interval endpoints) to certify
pw
the numerical inequalities of Table 1 (κKP
crit and κcrit ), Phase II Symanzik masses
√
(m1 = 1.00629593 . . . , mghost = 2.55108307 . . . at M 2 = 1; arccosh 7 = 2 ln(2 + 3) =
2.63391579 . . . at M 2 = 0), and ωτ0 > 1/4 on the Regime B boundary, together
with 85-digit interval consistency checks for the algebraic partial-fraction, single-atom
tangency, and complex conformal sin identities (< 10−84 , < 10−92 , and < 3 × 10−83 );
an explicitly separated non-interval mp.quad cross-check at 95-digit guard precision
confirms the contour-shift integral identity to < 10−80 . Ten pytest -W error tests
include adversarial negative controls (L = 9 Seam collision, T = −I failure when λ < 0,
slit phase jump ∥g∗+ − g∗− ∥ = 2ε, and fixed-τ sub-polynomial decay).
Layer 3: Lean 4.36.0 formalization (lean/RGFrontier10/*.lean and lean/Audit.lean):
Builds with zero warnings under lake build --wfail on RGFrontier10, with zero
sorry, zero admit, zero native decide, and zero custom axioms. All 34 audited
declarations depend strictly on propext, Classical.choice, and Quot.sound.
Layer 4: LaTeX build hygiene and exact statement concordance (paper/main.tex
and STATEMENT_CONCORDANCE.md): Compiles in three passes with zero warnings, zero
overfull/underfull boxes, zero undefined references, and zero em-dashes; Table 2 maps
every manuscript theorem to its exact Lean declarations and classical prose steps.

7

Discussion, Limitations, and Open Problems

We demarcate clearly what is proved here from what remains open in constructive fourdimensional Yang–Mills theory:
∗ (d, L). Theorem 2.1 establishes the exact phase transition
(1) Exact optimal reblocking slope α∞
(∞)
at Lc (d) = 2d−1 + 1 and traps the optimal large-L contraction slope between ⌊L/2⌋+1
and
2d

L
L−1
2d+1
min 2d−1 , 1 + 2d −1 (with asymptotic ratio 2d −1 , equal to 32/15 in d = 4). Determining the
∗ (d, L) remains open across all supercritical scales L ≥ 2d−1 + 1,
exact optimal constant α∞
including the large-L asymptotic constant.

(2) Non-Abelian gauge-covariant large-field stability. Theorem 2.1(d) controls abstract pinnedsum polymer norms under reblocking once a per-scale nonlinear source ε is supplied; proving
16


uniform large-field estimates for 4D SU (N ) gauge theories across the infrared strong-coupling
regime remains the core open obstacle to the Yang–Mills mass gap problem.
(3) Interacting range-R gauge reflection positivity. Theorem 3.2(a) obstructs positive crosscoupling matrices for all R ≥ 2 (link-RP) and R ≥ 3 (site-RP), and Theorem 3.2(c)
characterizes the additive temporal-channel quadratic symbol; extending the complete phase
diagram to non-perturbative coupled 4D SU (N ) rectangle-improved gauge actions remains
open.
(4) Multi-point OS-to-Wightman quantitative stability. Extending Theorem 5.2’s two-regime
conformal harmonic-measure stability theorem from two-point functions S2 (τ ) to n-point
Schwinger functions Sn (τ1 , . . . , τn−1 ) on the Bargmann–Hall–Wightman tube domain is a
natural next step.

References
[1] T. Balaban, Averaging operators for lattice gauge theories, Commun. Math. Phys. 98 (1985),
17–51; Propagators and renormalization transformations for lattice gauge theories I, II,
Commun. Math. Phys. 95 (1984), 17–40; 96 (1984), 223–250.
[2] T. Balaban, Convergent renormalization expansions for lattice gauge theories, Commun.
Math. Phys. 119 (1988), 243–285.
[3] T. Balaban, Large field renormalization I, II, Commun. Math. Phys. 122 (1989), 175–202;
122 (1989), 355–392.
[4] D. C. Brydges, J. Dimock, and T. R. Hurd, The short distance behavior of (ϕ4 )3 , Commun.
Math. Phys. 172 (1995), 143–186.
[5] D. C. Brydges, J. Dimock, and T. R. Hurd, Estimates on renormalization group transformations, Canad. J. Math. 50 (1998), 756–793.
[6] D. C. Brydges, Lectures on the renormalisation group, in Statistical Mechanics, IAS/Park
City Math. Ser. 16, Amer. Math. Soc., 2009, pp. 7–93.
[7] G. Cuniberti, E. De Micheli, and G. A. Viano, Reconstructing the thermal Green functions
at real times from those at imaginary times, Commun. Math. Phys. 216 (2001), 59–83.
[8] M.-D. Choi, A Schwarz inequality for positive linear maps on C ∗ -algebras, Illinois J. Math.
18 (1974), 565–574.
[9] J. Dimock, The renormalization group according to Balaban I. Small fields, Rev. Math.
Phys. 25 (2013), 1330010.
[10] J. Dimock, The renormalization group according to Balaban II. Large fields, J. Math. Phys.
54 (2013), 092301; III. Convergence, Ann. Henri Poincaré 15 (2014), 2133–2175.
[11] C. L. Epstein and J. Schotland, The bad truth about Laplace’s transform, SIAM Rev. 50
(2008), 504–520.
[12] R. Fernández and A. Procacci, Cluster expansion for abstract polymer models. New bounds
from an old approach, Commun. Math. Phys. 274 (2007), 123–140.
[13] V. Glaser, On the equivalence of the Euclidean and Wightman formulation of field theory,
Commun. Math. Phys. 37 (1974), 257–272.

17


[14] J. Glimm and A. Jaffe, Quantum Physics: A Functional Integral Point of View, 2nd ed.,
Springer, New York, 1987.
[15] F. Hansen and G. K. Pedersen, Jensen’s inequality for operators and Löwner’s theorem,
Math. Ann. 258 (1982), 229–241.
[16] F. Hansen and G. K. Pedersen, Jensen’s operator inequality, Bull. London Math. Soc. 35
(2003), 553–564.
[17] A. Jaffe and B. Janssens, Characterization of reflection positivity: Majoranas and spins,
Commun. Math. Phys. 346 (2016), 1021–1050.
[18] A. Jaffe and B. Janssens, Reflection positive doubles, J. Funct. Anal. 272 (2017), 3506–3543.
[19] R. V. Kadison, A generalized Schwarz inequality and algebraic invariants for operator
algebras, Ann. of Math. 56 (1952), 494–503.
[20] A. Klein and L. J. Landau, Periodic Gaussian Osterwalder–Schrader positive processes and
the two-sided Markov property on the circle, Pacific J. Math. 94 (1981), 341–367; Stochastic
processes associated with KMS states, J. Funct. Anal. 42 (1981), 368–428.
[21] R. Kotecký and D. Preiss, Cluster expansion for abstract polymer models, Commun. Math.
Phys. 103 (1986), 491–498.
[22] M. Lüscher and P. Weisz, Definition and general properties of the transfer matrix in
continuum limit improved lattice gauge theories, Nucl. Phys. B 240 (1984), 349–361; Onshell improved lattice gauge theories, Commun. Math. Phys. 97 (1985), 59–77.
[23] M. Lüscher and U. Wolff, How to calculate the elastic scattering matrix in two-dimensional
quantum field theories by numerical simulation, Nucl. Phys. B 339 (1990), 222–252.
[24] P. Menotti and A. Pelissetto, General proof of Osterwalder–Schrader positivity for the
Wilson action, Commun. Math. Phys. 113 (1987), 369–373.
[25] K.-H. Neeb and G. Ólafsson, Reflection Positivity: A Representation Theoretic Perspective,
SpringerBriefs in Mathematical Physics 32, Springer, 2018.
[26] R. Nevanlinna, Eindeutige analytische Funktionen, Springer, Berlin, 1936.
[27] K. Osterwalder and R. Schrader, Axioms for Euclidean Green’s functions, Commun. Math.
Phys. 31 (1973), 83–112.
[28] K. Osterwalder and R. Schrader, Axioms for Euclidean Green’s functions II, Commun.
Math. Phys. 42 (1975), 281–305.
[29] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978),
440–471.

18


Table 2: Explicit statement concordance between manuscript theorems, Lean 4.36.0 declarations,
and classical prose steps.
Manuscript
Result

Machine-Checked Lean 4.36.0 Declarations

Classical Prose / External Scope

Thm. 2.1(a)–(c)

thm1a_subcritical_seam_zigzag,
thm1a_supercritical_trapping (incl. corner box),
thm1b_L1_universal_trapping (incl. corner box),
thm1c_disjoint_moat_bound,
thm1c_disjoint_moat_bound_L1,
thm1c_linf_strict_contraction,
thm1c_l1_strict_contraction,
thm1c_seam_supercritical_ratio,
thm1c_diagonal_corner_ratio,
thm1c_seam_vs_diagonal_crossover

Core combinatorics, both upper families,
and crossover machine-checked for all
d ≥ 1, L ≥ 2; L → ∞ ratio limit
2d+1 /(2d − 1) is immediate elementary
calculus in prose.

Thm. 2.1(d)

thm1d_kp_pinned_reblocking_contraction,
thm1d_allscale_kp_stability_ball

Both the pinned-sum reblocking operator
norm bound and the all-scale stability ball
are machine-checked in Lean 4.36.0;
Remark 2.2’s pointwise animal-sum
comparison is prose + 85-dps interval
check.

Thm. 3.2(a)

thm2a_hankel_totally_isotropic,
thm2a_hankel_det, thm2a_exact_half_dim_
negative_and_positive_subspaces (LinearMap),
thm2a_universal_link_rp_impossibility

Determinant, isotropic subspace, injective
2 witness
linear maps Φ± , and −4JR
machine-checked for all R ≥ 1; Sylvester
eigenvalue count and Gibbs/Gaussian RP
link invoke classical linear algebra and [17].

Thm. 3.2(b)–(c)

thm2b_n2_dominance (exact norm-sq. equality),
thm2b_spectral_gap_monotonicity,
thm2b_all_n_ge_3_counterexample (incl.
−1/41472), thm2c_symanzik_cosine_identity,
thm2c_symanzik_discriminant,
thm2c_symanzik_three_phase_diagram,
thm2c_lattice_qcd_action_thresholds

Part (b) is 100% machine-checked; in
Part (c), cosine polynomial, discriminant,
root ordering, partial fractions, and
threshold inequalities are machine-checked,
while Fourier inversion to real space and
site-RP / T 2 > 0 / ghost interpretations
are classical prose.

Thm. 4.1(a)–(c)

thm3a_exact_single_atom_saturation,
thm3a_holder_spectral_weight_ceiling_cont,
thm3a_holder_spectral_weight_ceiling_
discrete,
thm3a_discrete_factor_asymptotically_sharp,
thm3b_perturbed_effective_mass_and_log_
convexity, thm3c_klein_landau_torus_brackets

Machine-checked in Lean 4.36.0 for general
finite Borel measures Measure R
(including discrete eE asymptotic
sharpness and vacuum-channel torus
brackets; the elementary rewrite
Φ = eH2 (θ) C θ ε1−θ and Remark 4.2 are
prose).

Thm. 5.2(a)–(c)

thm4a_omega_bounds_and_symmetry,
thm4a_omega_boundary_and_limits (incl. τ0 ↓ 0
Tendsto), thm4a_conformal_arcsin_identities
(incl. Complex.sin),
thm4b_slit_extremal_and_branch_cut_jump (incl.
s → 0± Tendsto),
thm4c_two_regime_contour_stability

Conformal Complex.sin identity,
boundary values and genuine τ0 ↓ 0 limit,
slit extremal modulus and genuine s → 0±
limit jump (2ε), mass-gap prefactor
suppression, Regime A ω-floor and
exponent balance, and Regime B ω ≥ 1/4
and 3/16 exponents machine-checked;
harmonicity, H ∞ (Ω) holomorphy,
Phragmén–Lindelöf inequality, strong
maximum principle non-attainment in
H ∞ (C+ ), Fubini contour shift, Gaussian
tail integration, and Regime A
sub-polynomial integral lower bound are
proved in prose (Sec. 5).

19
