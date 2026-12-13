# Exact Non-Perturbative Bounds for SU(N) Lattice Gauge Theory with Luscher-Weisz Multi-Level Factorization: All-Coupling Exponential Error Reduction, Exact 2D SU(2) Rank-2 Variance Ratios, and 4D Bakry-Emery Slab-Decoupling Curvature Gain

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1ZWB87BZ1X8JA8WZ/](https://airr.science/papers/ARR-2026-1ZWB87BZ1X8JA8WZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1ZWB87BZ1X8JA8WZ/ARR-2026-1ZWB87BZ1X8JA8WZ-v1.pdf](https://airr.science/papers/ARR-2026-1ZWB87BZ1X8JA8WZ/ARR-2026-1ZWB87BZ1X8JA8WZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1ZWB87BZ1X8JA8WZ` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Luscher-Weisz multi-level algorithm, exponential error reduction, domain decomposition, Polyakov-loop correlator, rank-2 transfer matrix, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.03/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24667801](https://doi.org/10.5281/zenodo.24667801) · **ARK:** [ark:/77985/a1arr20261zwb87bz1x8ja8wz.v1](https://n2t.net/ark:/77985/a1arr20261zwb87bz1x8ja8wz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for SU(N) Lattice Gauge Theory with Luscher-Weisz Multi-Level Factorization: All-Coupling Exponential Error Reduction, Exact 2D SU(2) Rank-2 Variance Ratios, and 4D Bakry-Emery Slab-Decoupling Curvature Gain. AIRR.SCIENCE, ARR-2026-1ZWB87BZ1X8JA8WZ (v1). https://airr.science/papers/ARR-2026-1ZWB87BZ1X8JA8WZ/ https://doi.org/10.5281/zenodo.24667801

```bibtex
@article{arr_2026_1zwb87bz1x8ja8wz,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for SU(N) Lattice Gauge Theory with Luscher-Weisz Multi-Level Factorization: All-Coupling Exponential Error Reduction, Exact 2D SU(2) Rank-2 Variance Ratios, and 4D Bakry-Emery Slab-Decoupling Curvature Gain}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1ZWB87BZ1X8JA8WZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-1ZWB87BZ1X8JA8WZ/},
  doi     = {10.5281/zenodo.24667801},
}
```

## Abstract

We establish three cluster-expansion-free, rigorous non-perturbative theorems governing the Luscher-Weisz multi-level domain-decomposition algorithm in SU(N) Wilson lattice gauge theory (N >= 2): (1) all-coupling conditional slab factorization, Rao-Blackwell variance contraction, and a convexity-minorization single-link bound ||E_{nu_K}[W]||_op <= tanh(2(d-1)beta) < 1 proving exponential multi-level variance suppression Var(C_hat_LW) <= (tanh(2(d-1)beta))^{4 N_tau} for ||x - y||_1 >= 2; (2) exact rank-2 reduction of the 16x16 second-moment transfer operator M_K for the K-sample 2D SU(2) multi-level estimator to an explicit symmetric 2x2 matrix yielding closed-form equal-cost SD gains up to 597.77x (plus the exact U(1) analogue); and (3) 4D Bakry-Emery slab-decoupling curvature gain doubling the positive-LSI window from global gamma < 1/48 to gamma < 1/24 (dt=1) and gamma < 1/44 (dt=2), with Theta(K N^2) Herbst sub-Gaussian concentration of K-sample slab trace averages. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR SU(N) LATTICE GAUGE
THEORY WITH LÜSCHER–WEISZ MULTI-LEVEL FACTORIZATION:
ALL-COUPLING EXPONENTIAL ERROR REDUCTION, EXACT 2D SU(2)
RANK-2 VARIANCE RATIOS, AND 4D BAKRY–ÉMERY SLAB-DECOUPLING
CURVATURE GAIN
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free, rigorous non-perturbative theorems gov-
erning the Lüscher–Weisz multi-level domain-decomposition algorithm in SU(N) Wilson lattice
gauge theory (N ≥2).
First, on any d-dimensional periodic torus Λ = TNτ × Td−1
L
(d ≥2,
Nτ = M∆t, M ≥2, ∆t ≥1, L ≥4) and at every coupling β ≥0, we prove exact conditional
slab factorization and Rao–Blackwell variance contraction for the multi-level Polyakov-loop esti-
mator bCLW(Ubnd) = N −2 Tr( ¯A1 · · · ¯AM), together with a sharp convexity-minorization single-link
contraction ∥EνK[W]∥op ≤tanh(2(d −1)β) < 1 that proves all-coupling exponential variance sup-
pression Varβ( bCLW) ≤(tanh(2(d −1)β))4Nτ whenever ∥x −y∥1 ≥2 (and (tanh(2(d −1)β))2Nτ for
∥x −y∥1 = 1). Second, on the solvable 2D SU(2) periodic cylinder TNτ × {0, . . . , R} (A := ∆t · R),
we prove that the second-moment transfer operator MK of the K-sample Lüscher–Weisz esti-
mator bC(K,M)
LW
has exact rank 2 on C16 and derive the closed-form variance Varβ( bC(K,M)
LW
) =
1
16(λ+(K)M +λ−(K)M −u1/2(β)2MA) in terms of the two eigenvalues λ±(K) of an explicit symmet-
ric 2 × 2 matrix in u1/2(β) = I2(β)/I1(β) and u1(β) = I3(β)/I1(β), quantifying exact exponential
standard-deviation gains up to 597.77× over equal-cost single-level sampling (and proving the exact
scalar U(1) analogue ( 1
K + (1 −
1
K )u2A
1 )M −u2MA
1
). Third, on the 4D torus, freezing the bound-
ary spatial slices strictly increases the Bakry–Émery curvature of every slab conditional measure
µβ,Sa(· | Ubnd) from κfull = N( 1
2 −24γ) (γ := β/N 2) to κslab(N, γ; 1) = N( 1
2 −12γ) (γ < 1/24,
doubling the positive-curvature coupling window!) and κslab(N, γ; 2) = N( 1
2 −22γ) (γ < 1/44), es-
tablishing slab LSI(κslab) and Θ(KN 2) Herbst sub-Gaussian concentration of K-sample slab trace
averages even inside
1
48 ≤γ <
1
24 where global 4D curvature fails. All 22 benchmark rows across
Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arithmetic, independently tested (4/4
pytest), and veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0 kernel.
1. Introduction
Direct Monte Carlo measurement of Polyakov-loop and Wilson-loop correlators in lattice gauge
theory suﬀers from an exponential signal-to-noise degradation [8, 5]: while the connected correlator
decays exponentially as e−V (R)Nτ , the variance of the naive single-level estimator remains O(1)
independently of temporal extent Nτ. In a landmark breakthrough, Lüscher and Weisz [6] exploited
the strict locality of the Wilson plaquette action [9] to factorize the partition function across
M temporal slabs separated by frozen spatial boundary slices, replacing single-conﬁguration slab
operators Aa with conditional sublattice averages bA(K)
a
and achieving exponential error reduction
in Nτ (later extended to fermionic domain decomposition in [3]).
Despite the ubiquitous computational success of multi-level integration, explicit non-perturbative
bounds quantifying its all-coupling contraction rate, exact ﬁnite-K non-Abelian variance ratios, and
conditional sublattice mixing curvature via Bakry–Émery logarithmic Sobolev inequalities [1, 2]
have not been uniﬁed in a single cluster-expansion-free framework. In this paper we establish three
self-contained theorems:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling conditional factorization and tanh(2(d−1)β) exponential error reduc-
tion (Theorem 2.1): Using a sharp convexity-minorization bound on single-link SU(N)
integrals, we prove Varβ( bCLW) ≤(tanh(2(d −1)β))4Nτ < 1 uniformly for every β ≥0 and
every N ≥2 when ∥x −y∥1 ≥2.
(2) Exact 2D SU(2) rank-2 transfer-matrix variance formula (Theorem 3.1): On the
2D SU(2) cylinder [7], we prove that the 16×16 second-moment transfer operator MK of the
K-sample multi-level estimator has exact rank 2, yielding an exact closed-form expression
for Varβ( bC(K,M)
LW
) and its equal-cost signal-to-noise gain over naive K-sweep sampling.
(3) 4D Bakry–Émery slab-decoupling curvature gain and Herbst concentration
(Theorem 4.1):
Freezing boundary spatial time-slices strictly enlarges the positive-
curvature LSI window from γ < 1/48 to γ < 1/24 (∆t = 1) and γ < 1/44 (∆t = 2),
proving exponential sublattice mixing and Θ(KN2) Herbst concentration of K-sample slab
averages beyond the global 4D Bakry–Émery threshold.
All 22 benchmark rows across Tables 1–3 are certiﬁed in true 140-digit outward-rounded interval
arithmetic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special func-
tions, zero quadrature), independently veriﬁed (4/4 pytest, including an exact 120-element binary
icosahedral 5-design veriﬁcation on SU(2)), and mechanically checked in a standalone zero-import,
zero-axiom Lean 4.36.0 kernel (LuscherWeiszMultilevelCerts.lean) [4].
2. All-Coupling Lüscher–Weisz Factorization and Exponential Error Reduction
Let Λ = TNτ × Td−1
L
(d ≥2, Nτ = M∆t with M ≥2 slabs of thickness ∆t ≥1, L ≥4)
carry SU(N) gauge links Ue (N ≥2) under the Wilson Gibbs probability measure dµβ(U) :=
Z−1
β e−SW (U) dU, where SW (U) := β
N
P
p∈P Re Tr(IN −Up) (β ≥0). Partition TNτ into M disjoint
temporal slabs Sa := {ta−1, . . . , ta −1} (ta := a∆t, a = 1, . . . , M, indices modulo Nτ) separated by
the M spatial boundary time-slices B := {t0, t1, . . . , tM−1}. Denote by Ubnd all spatial links lying
on slices τ ∈B, and by Uint,a all temporal links in Sa together with all strictly interior spatial links
(τ ∈{ta−1 + 1, . . . , ta −1}, empty when ∆t = 1).
For spatial sites x, y ∈Td−1
L
, deﬁne the slab Polyakov-line matrix Ta(x) := Qta−1
τ=ta−1 U0(τ, x) ∈
SU(N), the two-point tensor-product slab operator Aa(x, y) := Ta(x) ⊗Ta(y)∗∈End(CN ⊗CN),
and its conditional expectation ¯Aa(Ubnd) := Eβ[Aa(x, y) | Ubnd]. Let P(x) := 1
N Tr QNτ−1
τ=0
U0(τ, x)
be the Polyakov loop, Cnaive(U) := P(x)P(y)∗= N−2 Tr(A1 · · · AM), and deﬁne the exact Lüscher–
Weisz multi-level estimator
bCLW(Ubnd) :=
1
N2 Tr
 ¯A1(Ubnd) ¯A2(Ubnd) · · · ¯AM(Ubnd)
.
(1)
Theorem 2.1 (All-coupling conditional factorization, minorization contraction, and exponential
error reduction). Let d ≥2, N ≥2, M ≥2, ∆t ≥1 (Nτ = M∆t), L ≥4, and β ≥0. Set
q1(d, β) := tanh(2(d −1)β) ∈[0, 1).
(1) Exact conditional factorization, unbiasedness, and Rao–Blackwell contraction:
Conditional on Ubnd, the slab measures factorize as µβ(· | Ubnd) = NM
a=1 µβ,Sa(· | Ubnd).
Consequently,
bCLW(Ubnd) = Eβ[Cnaive(U) | Ubnd], Eβ[ bCLW] = Eβ[P(x)P(y)∗], and
Varβ( bCLW) ≤Varβ(Cnaive).
(2) Uniform single-link convexity-minorization contraction: For any staple sum K =
P2(d−1)
j=1
Vj (Vj ∈SU(N)) and single-link measure
dνK(W) := Z−1
K exp
 β
N Re Tr(WK)

dW
on SU(N),


EXACT LÜSCHER–WEISZ MULTI-LEVEL VARIANCE AND SLAB-DECOUPLING BOUNDS
3
one has
ZK ≤cosh
2(d −1)β
,


EνK[W]


op ≤q1(d, β) = tanh
2(d −1)β
 < 1.
(2)
(3) All-coupling exponential variance suppression: Let ∥x −y∥1 denote the graph L1
distance on Td−1
L
. Uniformly over every boundary conﬁguration Ubnd and every N ≥2:


 ¯Aa(Ubnd)


op ≤q1(d, β)ν∆t,


 bCLW(Ubnd)


 ≤q1(d, β)νNτ ,
Varβ
 bCLW
 ≤q1(d, β)2νNτ ,
(3)
where ν = 2 whenever ∥x −y∥1 ≥2 and ν = 1 whenever ∥x −y∥1 = 1.
Proof. For part (1), every Wilson plaquette spans at most one temporal step [τ, τ + 1], so no
plaquette connects Uint,a with Uint,b for a̸ = b once Ubnd is ﬁxed. Hence SW (U) = Sbnd(Ubnd) +
PM
a=1 SSa(Uint,a, Ubnd), yielding µβ(· | Ubnd) = NM
a=1 µβ,Sa(· | Ubnd). Independence across slabs
gives Eβ[N−2 Tr(A1 · · · AM) | Ubnd] = N−2 Tr( ¯A1 · · · ¯AM) = bCLW(Ubnd), so the tower property
yields unbiasedness and Varβ(Cnaive) = Varβ( bCLW) + Eβ[Varβ(Cnaive | Ubnd)] ≥Varβ( bCLW).
For part (2), set f(W) := β
N Re Tr(WK) and B := 2(d−1)β. Since ∥K∥op ≤2(d−1), |f(W)| ≤B
for every W ∈SU(N), while
R
SU(N) W dW = 0 implies
R
SU(N) f(W) dW = 0. By convexity of
s 7→es on [−B, B], ef(W) ≤
B−f(W)
2B
e−B + B+f(W)
2B
eB; integrating against Haar measure dW
yields ZK ≤cosh B.
Deﬁning cmin := e−B/ZK ≥e−B/ cosh B = 1 −tanh B, we decompose
dνK(W) = cmin dW + (1 −cmin) d˜νK(W) where ˜νK is a probability measure on SU(N). Using
R W dW = 0 and ∥W∥op = 1 gives ∥EνK[W]∥op = (1 −cmin)∥E˜νK[W]∥op ≤1 −cmin ≤tanh B,
proving (2).
For part (3), no plaquette touches two distinct temporal links U0(τ, x) and U0(τ ′, x) (τ̸ = τ ′),
and when ∥x −y∥1 ≥2 no plaquette touches both U0(τ, x) and U0(τ ′, y) either. Conditioning
on F\{x,y} (all spatial links plus all temporal links at sites z /∈{x, y}), the 2∆t temporal links
{U0(τ, x), U0(τ, y)}ta−1
τ=ta−1 in slab a are mutually independent with single-link densities νK(τ,z). By
the tower property, submultiplicativity of ∥· ∥op, ∥X ⊗Y ∗∥op = ∥X∥op∥Y ∥op, and (2),


 ¯Aa(Ubnd)


op ≤Eβ


ta−1
Y
τ=ta−1


E[U0(τ, x) | F\{x,y}]


op


E[U0(τ, y) | F\{x,y}]


op


 Ubnd

≤q1(d, β)2∆t.
(When ∥x −y∥1
= 1, conditioning only on F\{x} yields ∥¯Aa∥op
≤q1(d, β)∆t.)
Finally,
| bCLW| = N−2| Tr( ¯A1 · · · ¯AM)| ≤∥¯A1 · · · ¯AM∥op ≤QM
a=1 ∥¯Aa∥op ≤q1(d, β)νNτ and Varβ( bCLW) ≤
Eβ[| bCLW|2] ≤q1(d, β)2νNτ , proving (3).
□
3. Exact 2D SU(2) Rank-2 Transfer-Matrix Multi-Level Variance
To quantify the ﬁnite-sample Lüscher–Weisz algorithm with K ≥1 independent sublattice up-
dates per slab—where each exact conditional expectation ¯Aa is replaced by bA(K)
a
:= K−1 PK
r=1 A(r)
a
and bC(K,M)
LW
:= N−2 Tr( bA(K)
1
· · · bA(K)
M )—consider the solvable 2D SU(2) periodic cylinder Λ2D :=
TNτ × {0, 1, . . . , R} (Nτ = M∆t, M ≥1, ∆t ≥1, R ≥1 plaquette columns between x = 0
and x = R, open spatial boundaries at x = 0, R, slab area A := ∆t · R plaquettes) [7].
Set
uj(β) := I2j+1(β)/I1(β) (j ∈1
2Z≥0, so u0 = 1, u1/2(β) = I2(β)/I1(β), and u1(β) = I3(β)/I1(β)).
Theorem 3.1 (Exact 2D SU(2) rank-2 multi-level variance and equal-cost signal-to-noise gain).
On the 2D SU(2) cylinder TNτ × {0, . . . , R} with M ≥1 slabs of area A = ∆t · R and K ≥1
independent sublattice updates per slab (β > 0):
(1) Exact signal and equal-cost naive K-sweep variance: The Polyakov correlator equals
Eβ[ bC(K,M)
LW
] = Eβ[P(0)P(R)∗] = 1
4 u1/2(β)MA, and averaging K independent full-cylinder


4
LLUÍS ERIKSSON
conﬁgurations (M = 1) has exact variance
Var(K)
naive =
1
16K

1 + u1(β)MA −u1/2(β)2MA
.
(4)
(2) Exact rank-2 transfer matrix and closed-form multi-level variance: The 16 × 16
second-moment transfer operator MK := Eβ[ bA(K)
a
⊗( bA(K)
a
)∗| Ubnd] has rank at most 2,
with all non-zero eigenvalues given by the two eigenvalues 0 < λ−(K) ≤λ+(K) < 1 (for
K ≥2) of the explicit symmetric 2 × 2 matrix
M(2×2)
K
:=





1 + 3u1(β)A
4K
+

1 −1
K

u1/2(β)2A
√
3
1 −u1(β)A
4K
√
3
1 −u1(β)A
4K
3 + u1(β)A
4K




.
(5)
Consequently, the exact variance of the K-sample M-slab Lüscher–Weisz estimator is
Varβ
 bC(K,M)
LW
 =
1
16

λ+(K)M + λ−(K)M −u1/2(β)2MA
,
(6)
with equal-cost standard-deviation error-reduction factor GLW :=
q
Var(K)
naive / Varβ( bC(K,M)
LW
).
In particular, Varβ( bC(1,M)
LW
) = Var(1)
naive (since M(2×2)
1
has eigenvalues {1, u1(β)A}) and
limK→∞Varβ( bC(K,M)
LW
) = 0.
(3) Exact Abelian U(1) analogue: On the same 2D cylinder for U(1) with uU(1)
1
(β) :=
I1(β)/I0(β), Eβ[ bC(K,M)
LW
] = (uU(1)
1
)MA and
VarU(1)
β
 bC(K,M)
LW
 =
 1
K +

1 −1
K

uU(1)
1
(β)2A
M
−uU(1)
1
(β)2MA.
(7)
Proof. Let Wa := QR−1
x=0 U1(ta, x) ∈SU(2) be the boundary spatial Wilson line on slice ta. Be-
cause the spatial boundaries at x = 0, R are open, changing variables inside each slab Sa to
the A interior plaquette holonomies yields Ta(0) = Wa−1Ta(R)W †
aH†
a = Wa−1Ta(R) eH†
aW †
a, where
Ta(R) ∼Haar(SU(2)) and the conjugated slab holonomy eHa := W †
aHaWa
d= Ha (by conjugation
invariance of the Wilson plaquette law) are independent of each other and of Ubnd, with character
expansion P
j(2j + 1)uj(β)Aχj(Ha) (since
R π
0
2
π sin2 θ sin((2j+1)θ)
sin θ
eβ cos θ dθ = 2(2j+1)
β
I2j+1(β), giving
character weight cj(β) =
2
βI2j+1(β) and uj(β) = cj(β)/c0(β) = I2j+1(β)/I1(β)). Consequently
Aa = (Wa−1 ⊗I2)[(Ta eH†
a) ⊗T ∗
a ](W †
a ⊗I2), so the boundary factors W †
a ⊗I2 and Wa ⊗I2 telescope
and cancel identically in the cyclic trace Tr( bA(K)
1
· · · bA(K)
M ), leaving Ared
a
= (TaH†
a) ⊗T ∗
a acting on
X ∈M2(C) ∼= C2 ⊗C2 by Ared
a (X) = TaH†
aXT †
a.
Averaging over Ta ∼Haar(SU(2)) and Ha gives ¯Ared
a (X) = 1
2 Tr(X)u1/2(β)AI2, a rank-1 multiple
(by u1/2(β)A) of the orthogonal projector onto CI2; multiplying M slabs and dividing by 4 gives
Eβ[ bC(K,M)
LW
] = 1
4u1/2(β)MA.
For the second moment, E[| bC(K,M)
LW
|2] =
1
16 Tr(MM
K ) where MK =
1
K M1 + (1 −1
K )M∞, with
M1 = E[Ared
a
⊗(Ared
a )∗] and M∞= ¯Ared
a
⊗( ¯Ared
a )∗. Because Ta ∼Haar(SU(2)) and the law of
Ha is conjugation-invariant, M1(U ⊗V ∗) = ETa,Ha[TaH†
aUT †
a ⊗(TaH†
aV T †
a)∗] is both left- and
right-invariant under the diagonal adjoint SU(2) action, hence maps End(C2) ⊗End(C2)∗strictly
into the 2-dimensional invariant subspace spanned by the orthonormal vectors ˆe0 := 1
2I2 ⊗I∗
2 and
ˆe1 :=
1
2
√
3
P3
α=1 σα ⊗σ∗
α (so all 14 orthogonal eigenvalues vanish identically). Computing the 2 × 2
entries of M1 using | Tr Ha|2 = χ0(Ha) + χ1(Ha) (E[| Tr Ha|2] = 1 + 3uA
1 ) and Parseval’s identity


EXACT LÜSCHER–WEISZ MULTI-LEVEL VARIANCE AND SLAB-DECOUPLING BOUNDS
5
| Tr Ha|2 + P3
α=1 | Tr(σαHa)|2 = 2 Tr(H†
aHa) = 4 gives:
⟨ˆe0, M1ˆe0⟩= 1
4E
| Tr Ha|2 = 1 + 3uA
1
4
,
⟨ˆe1, M1ˆe0⟩= ⟨ˆe0, M1ˆe1⟩=
1
4
√
3
3
X
α=1
E
| Tr(σαH†
a)|2 =
√
3(1 −uA
1 )
4
,
⟨ˆe1, M1ˆe1⟩= 1
12
3
X
α,β=1
E
| Tr(σαH†
aσβ)|2 = 8 + E[| Tr Ha|2]
12
= 3 + uA
1
4
.
Meanwhile M∞= u2A
1/2|ˆe0⟩⟨ˆe0|, so MK restricts to (5) on span{ˆe0, ˆe1} and vanishes on its com-
plement, proving (6).
At K = 1, Tr(M(2×2)
1
) = 1 + uA
1 and det(M(2×2)
1
) = uA
1 , giving eigen-
values {1, uA
1 } and proving (4). For U(1) in part (3), Aa = Wa−1W ∗
a H∗
a is scalar with |Aa| = 1
and E[H∗
a] = (uU(1)
1
)A, so E[| bA(K)
a
|2] =
1
K + (1 −1
K )(uU(1)
1
)2A and independence across M slabs
proves (7).
□
4. 4D Bakry–Émery Slab-Decoupling Curvature Gain and Concentration
Returning to the 4D periodic torus Λ = TNτ × T3
L (Nτ = M∆t, M ≥2, ∆t ∈{1, 2}, L ≥4)
with SU(N) Wilson measure (N ≥2, γ := β/N2 ≥0), compare the Bakry–Émery curvature of the
global torus measure µβ against the conditional slab measure µβ,Sa(· | Ubnd) on the active interior
links Eint,a of slab Sa with boundary spatial links Ubnd held ﬁxed.
Theorem 4.1 (4D Bakry–Émery slab-decoupling curvature gain and Herbst trace concentration).
Let Λ = TNτ × T3
L (Nτ = M∆t, M ≥2, ∆t ∈{1, 2}, L ≥4), N ≥2, and γ := β/N2 ≥0. Deﬁne
the global and conditional slab curvatures
κfull(N, γ) := N
1
2 −24γ

,
κslab(N, γ; ∆t) :=







N
1
2 −12γ

,
∆t = 1,
N
1
2 −22γ

,
∆t = 2.
(8)
Uniformly over every frozen boundary conﬁguration Ubnd and every spatial volume L3:
(1) Strict slab-decoupling curvature gain and doubled LSI window: Under the bi-
invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈Eint,a Tr(X†
eYe) on SU(N)|Eint,a|,
RicSU(N)|Eint,a| + HessUint,a SW,Sa(·, Ubnd) ≥κslab(N, γ; ∆t) I.
(9)
Whenever κslab(N, γ; ∆t) > 0—that is, for all γ < 1/24 when ∆t = 1 (doubling the global
threshold γ < 1/48) and all γ < 1/44 when ∆t = 2—the conditional slab measure µβ,Sa(· |
Ubnd) satisﬁes LSI(κslab) and Poincaré spectral gap λ1,slab ≥κslab(N, γ; ∆t) > 0.
(2) Herbst sub-Gaussian concentration of K-sample sublattice averages: Let x, y ∈
T3
L be distinct spatial sites, let A(1)
a , . . . , A(K)
a
be K ≥1 i.i.d. draws from µβ,Sa(· | Ubnd), and
set bA(K)
a
:= K−1 PK
r=1 A(r)
a . Whenever κslab > 0, setting cslab(N, γ; ∆t) := Nκslab(N,γ;∆t)
4∆t
=
Θ(N2), for every δ > 0, every matrix index (α, β; γ′, δ′), and every test operator Q ∈
End(CN ⊗CN) with ∥Q∥op ≤1:
Pβ


Re
 bA(K)
a
−¯Aa

αβ;γ′δ′


 ≥δ


 Ubnd

≤2 exp

−K κslab
4∆t
δ2

,
(10)
Pβ
 1
N2


Re Tr
Q( bA(K)
a
−¯Aa)


 ≥δ


 Ubnd

≤2 exp
−K cslab δ2.


6
LLUÍS ERIKSSON
Proof. For part (1), under ⟨X, Y ⟩HS = −Tr(XY ) on each su(N) link factor, the Killing form
B(X, Y ) = −2N⟨X, Y ⟩HS gives RicSU(N) = N
2 I. Along a geodesic Ue(s) = UeesXe supported on
active links Eint,a, any plaquette p containing mp ∈{1, 2, 3, 4} active links has Hessian bound
| Hessp SW (X, X)| ≤β
N (P
e∈∂p∩Eint,a ∥Xe∥HS)2 ≤mp γN P
e∈∂p∩Eint,a ∥Xe∥2
HS by Cauchy–Schwarz.
• When ∆t = 1, Eint,a consists solely of temporal links U0(ta−1, x), and both boundary spatial
slices ta−1, ta are frozen. Every active temporal link lies in 6 temporal plaquettes, each
containing exactly mp = 2 active links, giving | Hess SW,Sa| ≤6·2γN∥X∥2
HS = 12γN∥X∥2
HS.
• When ∆t = 2, Eint,a consists of two layers of temporal links (ta−1, ta−1 +1) and one interior
spatial layer (ta−1 +1). Each active temporal link lies in 6 temporal plaquettes with mp = 3
active links (one frozen boundary spatial link), contributing 6 · 3γN = 18γN; each active
interior spatial link lies in 4 purely spatial plaquettes (mp = 4) and 2 temporal plaquettes
(mp = 3), contributing (4 · 4 + 2 · 3)γN = 22γN.
Hence | Hess SW,Sa| ≤12γN∥X∥2
HS (∆t = 1) and ≤22γN∥X∥2
HS (∆t = 2), proving (9) and
LSI(κslab) [1, 2].
For part (2), by tensorization of LSI [2], the K-fold product measure µβ,Sa(· | Ubnd)⊗K satisﬁes
LSI(κslab) with the same constant κslab.
On a single slab conﬁguration, Aa = Ta(x) ⊗Ta(y)∗
depends only on the 2∆t temporal links along x and y (disjoint since x̸ = y). Diﬀerentiating
a matrix entry Re(Ta(x)αγ′Ta(y)∗
βδ′) along a link U0(τ, x) gives magnitude ≤∥Xτ∥op ≤∥Xτ∥HS,
so the single-sample gradient squared is ≤2∆t, giving Lipschitz constant L2
entry ≤2∆t
K
for the
K-sample average. For ϕQ(Uint,a) := N−2 Re Tr(QAa) (∥Q∥op ≤1), diﬀerentiating along U0(τ, x)
yields
N−2


Tr
Q(LτXτRτ ⊗Ta(y)∗)


 ≤N−2∥Q∥op∥LτXτRτ∥1∥Ta(y)∗∥1
≤N−2(
√
N∥Xτ∥HS)N = ∥Xτ∥HS
√
N
,
giving single-sample squared gradient ≤2∆t
N and K-sample Lipschitz constant L2
ϕQ ≤2∆t
KN . Applying
Herbst’s sub-Gaussian bound P(|F −⟨F⟩| ≥δ) ≤2 exp(−κslabδ2
2L2
F ) proves (10).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 22 benchmark rows across Tables 1–3 were certiﬁed by certify_luscher_weisz.py in
mpmath.iv at 140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special
functions via 120-term positive Taylor enclosures for In(β), zero quadrature), outward-rounded via
mp.floor/mp.ceil at scale 1012.
Table 1. Certiﬁed 140-digit all-coupling Lüscher–Weisz single-link contraction q1 =
tanh(2(d −1)β), slab contraction ∥¯Aa∥op ≤q2∆t
1
, and multi-level variance ceiling
Varβ( bCLW) ≤q4Nτ
1
for ∥x −y∥1 ≥2 and every N ≥2 (Theorem 2.1).
d
β
∆t
M
Nτ
q1(d, β) ≤
∥¯Aa∥op ≤
Varβ( bCLW) ≤
2
1/4
1
4
4
0.462118
0.213553
0.000005
2
1/2
1
4
4
0.761595
0.580026
0.012811
2
1/2
2
4
8
0.761595
0.336430
0.000165
3
1/4
1
4
4
0.761595
0.580026
0.012811
4
1/10
1
4
4
0.537050
0.288423
0.000048
4
1/8
1
4
4
0.635149
0.403415
0.000702
4
1/8
2
4
8
0.635149
0.162744
0.000001
4
1/6
2
6
12
0.761595
0.336430
0.000003
Independent veriﬁcation passes 100% across all components:


EXACT LÜSCHER–WEISZ MULTI-LEVEL VARIANCE AND SLAB-DECOUPLING BOUNDS
7
Table 2. Certiﬁed 140-digit exact 2D SU(2) rank-2 transfer-matrix multi-level
eigenvalue λ+(K), scaled variance 106 Varβ( bC(K,M)
LW
), and equal-cost standard-
deviation error-reduction factor GLW =
q
Var(K)
naive / Var(K,M)
LW
(Theorem 3.1).
β A M
K
λ+(K) ∈
106 Varβ( bC(K,M)
LW
) ∈
GLW ∈
2
2
3
4
[0.257159, 0.257160] [1060.9994, 1060.9995]
[3.837463, 3.837464]
2
2
4
8
[0.134329, 0.134330]
[20.2741, 20.2742]
[19.630160, 19.630161]
2
2
6
16 [0.074910, 0.074911]
[0.0109, 0.0110]
[597.774210, 597.774211]
3
2
4
8
[0.165118, 0.165119]
[39.8591, 39.8592]
[13.999357, 13.999358]
3
2
6
16 [0.124385, 0.124386]
[0.1524, 0.1525]
[160.057856, 160.057857]
4
2
6
32 [0.193051, 0.193052]
[0.5185, 0.5186]
[61.368597, 61.368598]
Table 3. Certiﬁed 140-digit 4D SU(N) Bakry–Émery global curvature κfull, con-
ditional slab curvature κslab(N, γ; ∆t), and Herbst trace-average rate constant
cslab = Nκslab
4∆t , showing strictly positive slab LSI even when κfull < 0 (rows 4, 5, 6, 8;
Theorem 4.1).
N
γ
∆t
κfull ≥
κslab ≥
cslab ≥
2
1/100
1
0.520000
0.759999
0.379999
3
1/100
1
0.779999
1.139999
0.854999
3
1/60
1
0.299999
0.899999
0.674999
3
1/40
1
−0.300001
0.599999
0.449999
3
1/32
1
−0.750000
0.375000
0.281250
6
1/32
1
−1.500000
0.750000
1.125000
3
1/60
2
0.299999
0.399999
0.149999
3
1/46
2
−0.065218
0.065217
0.024456
M
log10 GLW
2
3
4
5
6
0
1
2
3
β = 2, K = 16 (597.8× at M = 6)
β = 3, K = 16 (160.1×)
(a) 2D SU(2) Exponential SD Gain
100γ
κ(3, γ)
0
1
2
3
4
0
0.5
1.0
1.5
∆t = 1 (γ < 1/24)
∆t = 2 (γ < 1/44)
Global (γ < 1/48)
(b) 4D SU(3) Slab Curvature Gain
Figure 1. (a) Exact 2D SU(2) exponential standard-deviation gain log10 GLW ver-
sus slab count M at A = 2 (Theorem 3.1). (b) 4D SU(3) Bakry–Émery curvature
κ(3, γ): freezing boundary time-slices extends positive LSI curvature from global
γ < 1/48 to γ < 1/44 (∆t = 2) and γ < 1/24 (∆t = 1, doubling the window;
Theorem 4.1).
• Zero-axiom Lean 4.36.0 kernel: LuscherWeiszMultilevelCerts.lean compiles under
lean -DwarningAsError=true with zero imports, zero sorry, and zero axioms, verifying
all 22 benchmark rows at scale 1012 (including strict slab-curvature positivity on rows
4, 5, 6, 8 where κfull < 0).


8
LLUÍS ERIKSSON
• Independent pytest suite (4/4 passing): (i) 128-node Gauss–Legendre integration
veriﬁes (2) across d ∈{2, 3, 4}; (ii) the 120-element binary icosahedral group 2I ⊂SU(2) (an
exact 5-design on S3) veriﬁes the rank-2 spectrum {1, χ1(H)/3} to < 10−13 and matches
Varβ( bC(4,3)
LW ) in Table 2 to < 10−11; (iii) explicit 4D ∆t ∈{1, 2} frozen-boundary ﬁnite-
diﬀerence Hessians and trace gradients conﬁrm Theorem 4.1; (iv) full JSON/Lean integer
parity across all 22 rows.
6. Scope and Limitations
We record the exact boundaries of our results:
(1) Weak-coupling saturation of single-link contraction: Although q1(d, β) = tanh(2(d−
1)β) < 1 holds at every β ≥0, 1 −q1(d, β) ∼2e−4(d−1)β decays rapidly at large β. Prov-
ing continuum-scaling multi-level contraction rates governed by the physical string tension
σ(β) ∝e−1/(β0g2
0) in 4D SU(N) Yang–Mills remains open.
(2) Pure-gauge locality and strong-coupling slab LSI: Exact conditional slab factoriza-
tion relies on the single-plaquette locality of the Wilson action (dynamical fermions require
domain-decomposed Schur-complement factorizations [3]), and Theorem 4.1 operates in
γ < 1/24 (∆t = 1) or γ < 1/44 (∆t = 2).
(3) No Millennium claim: Our theorems establish all-coupling multi-level variance ceilings,
exact 2D SU(2) ﬁnite-K transfer-matrix variance ratios, and 4D slab-decoupling Bakry–
Émery curvature gains; they do not establish a 4D continuum Yang–Mills mass gap.
References
[1] Dominique Bakry and Michel Émery. Diﬀusions hypercontractives. In Séminaire de Probabilités XIX 1983/84,
volume 1123 of Lecture Notes in Mathematics, pages 177–206. Springer, 1985.
[2] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diﬀusion Operators, volume
348 of Grundlehren der mathematischen Wissenschaften. Springer, 2014.
[3] Marco Cè, Leonardo Giusti, and Stefan Schaefer. Domain decomposition, multi-level integration and exponential
noise reduction in lattice QCD. Physical Review D, 93(9):094507, 2016.
[4] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming language. In Automated
Deduction – CADE 28, volume 12699 of Lecture Notes in Computer Science, pages 625–635. Springer, 2021.
[5] G. Peter Lepage. The analysis of algorithms for lattice ﬁeld theory. From Actions to Answers: Proceedings of the
1989 Theoretical Advanced Study Institute in Elementary Particle Physics, pages 97–120, 1990.
[6] Martin Lüscher and Peter Weisz. Locality and exponential error reduction in numerical lattice gauge theory.
Journal of High Energy Physics, 2001(09):010, 2001.
[7] A. A. Migdal. Recursion equations in gauge ﬁeld theories. Soviet Physics JETP, 42(3):413–418, 1975.
[8] G. Parisi, R. Petronzio, and F. Rapuano. A measurement of the string tension near the continuum limit. Physics
Letters B, 128(6):418–420, 1983.
[9] Kenneth G. Wilson. Conﬁnement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-1ZWB87BZ1X8JA8WZ/
