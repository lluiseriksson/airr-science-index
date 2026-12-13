# Exact Quantum Measurement Incompatibility Geometry: Multi-Phase Clifford Soft-Thresholding, Jordan-Lemma Universal Ratios, Second-Order Weight Transitions, Planar Polygons, and MUB Submultiplicativity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1BPQVSPEG19QF9D4/](https://airr.science/papers/ARR-2026-1BPQVSPEG19QF9D4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1BPQVSPEG19QF9D4/ARR-2026-1BPQVSPEG19QF9D4-v1.pdf](https://airr.science/papers/ARR-2026-1BPQVSPEG19QF9D4/ARR-2026-1BPQVSPEG19QF9D4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1BPQVSPEG19QF9D4` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Mathematical Physics, Convex Optimization, Operator Theory
- **Keywords:** quantum measurement incompatibility, joint measurability, incompatibility robustness, incompatibility weight, Clifford soft-thresholding, Jordan lemma, second-order phase transition, Sion minimax, mutually unbiased bases, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.33/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261bpqvspeg19qf9d4.v1](https://n2t.net/ark:/77985/a1arr20261bpqvspeg19qf9d4.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantum Measurement Incompatibility Geometry: Multi-Phase Clifford Soft-Thresholding, Jordan-Lemma Universal Ratios, Second-Order Weight Transitions, Planar Polygons, and MUB Submultiplicativity. AIRR.SCIENCE, ARR-2026-1BPQVSPEG19QF9D4 (v1). https://airr.science/papers/ARR-2026-1BPQVSPEG19QF9D4/

```bibtex
@article{arr_2026_1bpqvspeg19qf9d4,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantum Measurement Incompatibility Geometry: Multi-Phase Clifford Soft-Thresholding, Jordan-Lemma Universal Ratios, Second-Order Weight Transitions, Planar Polygons, and MUB Submultiplicativity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1BPQVSPEG19QF9D4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1BPQVSPEG19QF9D4/},
}
```

## Abstract

Quantum measurement incompatibility--the impossibility of realizing a tuple of positive operator-valued measures (POVMs) as marginals of a single parent POVM--is a fundamental resource underlying Bell nonlocality, Einstein-Podolsky-Rosen steering, and quantum state discrimination. We establish five exact all-d, all-m, all-k structural theorems unifying five canonical measures: generalized robustness R_g, compatible-noise robustness R_JM, random robustness R_r, operator-norm distance D_JM^inf, and incompatibility weight W_inc. First, for m >= 2 anticommuting Clifford observables {P_1,...,P_m} with arbitrary nonuniform visibilities 1 >= v_1 >=... >= v_m >= 0 (||v||_2 > 1), we prove that R_g(v), 2*D_JM^inf(v), and W_inc(v) are the minimal positive roots of one master m-phase soft-thresholding equation sum_{x=1}^m (v_x - tau)_+^2 = (1 + kappa*tau)^2 (kappa in {+1, 0, -1}; unique positive root for kappa in {+1, 0} and unique root in (0, 1) for kappa = -1 whenever v_1 < 1, with sharp-endpoint regimes W_inc = v_2 at v_1 = 1 > v_2 > 0 via limiting dual b(a) = (2a-1)/(2(a-1)) and W_inc = 1 at v_1 = v_2 = 1), uncovering threshold decoupling of weak observables, universal strict ordering R_g < 2*D_JM^inf < W_inc <= 1 and R_g < R_JM = R_r/2 < R_r, universal ceiling R_g < 1, and the complete (m, k)-compatibility hierarchy (Theorem 2.1 and Corollary 2.1). Second, via Jordan's lemma and block-pinching reduction, we prove that for every pair of orthogonal projections (P, Q) in any dimension d >= 2 with maximum acute Bloch angle theta_max = arcsin(2||[P, Q]||_inf) = max_j min(2*gamma_j, pi - 2*gamma_j) in [0, pi/2] and visibility eta in [0, 1], R_g(eta; P, Q) = (sqrt(2) - 1)*R_r, D_JM^inf = R_r/(2*sqrt(2)), and R_JM = R_r/2 where R_r = (eta*sqrt(1 + sin(theta_max)) - 1)_+, proving that orthogonal tilted noise strictly beats unit antipodal noise t_anti(eta, theta_max) = R_r/(sqrt(1+sin(theta_max))+1) if and only if R_r > 0 and theta_max < pi/2, and extending via Sion-minimax orthogonality to arbitrary asymmetric unbiased qubit pairs (Theorem 3.1 and Corollary 3.1). Third, we uncover an exact second-order (C^1-smooth) phase transition of W_inc(eta; P, Q) at eta_c(theta_max) = (cos(theta_max/2) + (sqrt(2) - 1)*sin(theta_max/2))^{-1} between (sqrt(2) + 1)*R_r and the commuting-collapse rational branch 1 - (1 - eta^2)/(2*(1 - eta*cos(theta_max/2))), closed primal-dual via a Weierstrass perfect-square identity with exact second-derivative jump ((sqrt(2) + 1)*cos(phi) + sin(phi))^3 / sin(phi) (Theorem 4.1). Fourth, we construct an explicit 2m-effect rank-1 parent POVM for every planar regular m-gon (even and odd m >= 2) via an exact parity obstruction, establishing exact equatorial-circle (S^1) and Bloch-sphere (S^2) limits and sharp dimensional separations: three Pauli observables strictly beat all of S^1, four Clifford observables match S^2, and five beat S^2 in all four measures (Theorem 5.1). Fifth, we prove a universal arbitrary-basis overlap bound 1 + R_g(U, V) >= 2/(1 + sqrt(c)), exact two-MUB separation R_r - R_g = 2/((sqrt(d)+1)*(sqrt(d)+2)), and exact multi-copy tensor-product strict submultiplicativity 2*sqrt(d_1*d_2)*(sqrt(d_1)-1)*(sqrt(d_2)-1)/((sqrt(d_1)+1)*(sqrt(d_2)+1)*(sqrt(d_1*d_2)+1)) > 0 (Theorem 6.1). All 25 core algebraic, Cauchy-Schwarz, constructive Z[sqrt(2)], homogenized-Pythagorean Weierstrass C^1, parity, and submultiplicativity theorems are formally proved in standalone zero-Mathlib Lean 4.36.0 (25/25 axiom-audited, -DwarningAsError=true, 0 sorry, core axioms only) alongside an AST-audited zero-float SymPy matrix verification suite (6/6 pytest, ZERO_FLOAT_AST_CLEAN).

## Full Text

AIRR.SCIENCE · ARR-2026-1BPQVSPEG19QF9D4 v1 [Quantum Information] 6 Dec 2026

Exact Quantum Measurement Incompatibility
Geometry:
Multi-Phase Clifford Soft-Thresholding,
Jordan-Lemma Universal Ratios,
Second-Order Weight Transitions, Planar Polygons,
and MUB Submultiplicativity
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
Quantum measurement incompatibility—the impossibility of realizing a tuple of positive
operator-valued measures (POVMs) as marginals of a single parent POVM—is a fundamental resource underlying Bell nonlocality, Einstein–Podolsky–Rosen steering, and quantum
state discrimination. While semidefinite programs (SDPs) compute incompatibility quantifiers numerically in fixed dimensions, exact non-asymptotic closed formulas across nonuniform weights, arbitrary projection angles, incompatible-weight regimes, and multi-copy tensor products have remained largely fragmented. We establish five exact all-d, all-m, all-k
structural theorems unifying five canonical measures: generalized robustness Rg , compatible∞
noise robustness RJM , random robustness Rr , operator-norm distance DJM
, and incompatibility weight Winc . First, for m ≥ 2 anticommuting Clifford observables {P1 , . . . , Pm }
with arbitrary nonuniform visibilities 1 ≥ v1 ≥ · · · ≥ vm ≥ 0 (∥⃗v ∥2 > 1), we prove that
∞
(⃗v ), and W
(⃗v ) are the minimal positive roots of one master m-phase softRg (⃗v ), 2DJM
Pinc
m
2
2
thresholding equation
x=1 (vx − τ )+ = (1 + κτ ) (κ ∈ {+1, 0, −1}; unique positive root
for κ ∈ {+1, 0} and unique root in (0, 1) for κ = −1 whenever v1 < 1, with sharp-endpoint
regimes Winc = v2 at v1 = 1 > v2 > 0 and Winc = 1 at v1 = v2 = 1), uncovering thresh∞
old decoupling of weak observables, universal strict ordering Rg < 2DJM
< Winc ≤ 1 and
1
Rg < RJM = 2 Rr < Rr , universal ceiling Rg < 1, and the complete (m, k)-compatibility
hierarchy (Theorem 2.1 and Corollary 2.1). Second, via Jordan’s lemma, we prove that
for every pair of orthogonal projections (P, Q) in any dimension d ≥ 2 with maximum
acute Bloch angle θmax := arcsin(2∥[P, Q]∥∞ ) = maxj min(2γj , π − 2γj ) ∈ [0, π/2]
√ (where
γj are the nontrivial
principal
angles)
and
visibility
η
∈
[0,
1],
R
(η;
P,
Q)
=
(
2 − 1)Rr ,
g
√
√
∞
DJM
= Rr /(2 2), and RJM = Rr /2 where Rr = (η 1 + sin θmax − 1)+ , √
proving that orthogonal tilted noise strictly beats unit antipodal noise tanti (η, θmax ) = Rr /( 1 + sin θmax + 1) if
and only if Rr > 0 and θmax < π/2, and extending via Sion-minimax orthogonality to arbitrary asymmetric unbiased qubit pairs (Theorem 3.1 and Corollary 3.1). Third, we uncover an
exact second-order (C 1 -smooth)
weight Winc (η; P, Q)
√
√ phase transition of the incompatibility
at ηc (θmax ) = (cos(θmax /2)+( 2−1) sin(θmax /2))−1 between ( 2+1)Rr and the commutingcollapse rational branch 1−(1−η 2 )/(2(1−η cos(θmax /2))), closed
√ primal–dual via a Weierstrass
perfect-square identity with exact second-derivative jump (( 2 + 1) cos ϕ + sin ϕ)3 / sin ϕ (Theorem 4.1). Fourth, we construct an explicit 2m-effect rank-1 parent POVM for every planar
regular m-gon (even and odd m ≥ 2), establishing exact equatorial-circle (S 1 ) and Blochsphere (S 2 ) limits and sharp dimensional separations: three Pauli observables strictly beat all
of S 1 , four Clifford observables match S 2 , and five beat S 2 (Theorem
5.1). Fifth, we prove a
√
universal arbitrary-basis overlap bound 1+Rg (U, V) ≥ 2/(1+ c), exact two-MUB separation

1


√
√
Rr − R√
multi-copy
g = 2/((
√ d + 1)(√ d + 2)), and
√ exact √
√ tensor-product strict submultiplicativity 2 d1 d2 ( d1 − 1)( d2 − 1)/(( d1 + 1)( d2√
+ 1)( d1 d2 + 1)) > 0 (Theorem 6.1). All 25
core algebraic, Cauchy–Schwarz, constructive Z[ 2], homogenized-Pythagorean Weierstrass
C 1 , parity, and submultiplicativity theorems are formally proved in standalone zero-Mathlib
Lean 4.36.0 (zero sorry) alongside an AST-audited zero-float SymPy matrix verification suite.

1

Introduction and Preliminaries

d
A collection (assemblage) M = {M
Pa|x }a,x of m positive operator-valued measures (POVMs) on C
(d ≥ 2, satisfying Ma|x ≥ 0 and a Ma|x = Id for each x ∈ {1, . . . , m}) is jointly measurable
(or
P
compatible, written M ∈ JM) if there exists a single parent POVM {G⃗a }⃗a (G⃗a ≥ 0, ⃗a G⃗a = Id )
reproducing every marginal [2, 6, 5]:
X
G⃗a
∀ a, x.
(1)
Ma|x =
⃗a:ax =a

Joint measurability is operationally equivalent to the unsteerability of the corresponding steering
assemblage [10] and forms the free set of the resource theory of measurement incompatibility [4,
3, 9]. To quantify how far an assemblage M lies from JM, we study five canonical geometric
resource measures simultaneously:


M + tN
Rg (M) := min t ≥ 0 : ∃ POVM tuple N,
∈ JM ,
(2)
1+t


M + tN
RJM (M) := min t ≥ 0 : ∃ N ∈ JM,
∈ JM ,
(3)
1+t


M + tU
Id 
Rr (M) := min t ≥ 0 :
∈ JM
Ua|x :=
,
(4)
1+t
ox
∞
DJM
(M) := min max ∥Ma|x − Ca|x ∥∞ ,
(5)
C∈JM

x,a

Winc (M) := min {ν ∈ [0, 1] : ∃ C ∈ JM, ∃ POVM tuple N, M = (1 − ν)C + ν N} ,

(6)

where ox is the number of outcomes of setting x. Following Designolle, Farkas, and Kaniewski [4],
Rg , RJM , and Rr correspond to visibility thresholds η = (1 + R)−1 , while Winc is the incompatibility weight [8, 4]. By standard
conic duality [4, 9, 5], Rg and Winc admit exact semidefinite
P
duals (writing ⟨Z, M⟩ := x,a Tr(Za|x Ma|x )):
(
1 + Rg (M) = max ⟨Z, M⟩ : Za|x ≥ 0,

m
X

)
Zax |x ≤ Y ∀ ⃗a, Tr(Y ) = 1 ,

(7)

x=1

(
Winc (M) = 1 − inf

⟨Z, M⟩ : Za|x ≥ 0,

m
X

)
Zax |x ≥ Y ∀ ⃗a, Tr(Y ) = 1 .

(8)

x=1

Note that the P
primal condition M+tN
1+t = C ∈ JM for Rg is equivalent to (1 + t)Ca|x ≥ Ma|x for
all a, x (since a ((1 + t)Ca|x − Ma|x ) = tId automatically).
Foundational works established the Bloch-ball compatibility condition for unbiased qubit
pairs [2] and biased qubit pairs [11], characterized uniform anticommuting Clifford compatibility and (m, k)-compatibility thresholds [7], proved incompatibility robustness bounds and
planar/S 1 /S 2 visibility thresholds via operator spaces and matrix convexity [1], unified robustness
and weight quantifiers and determined symmetric two-MUB thresholds [4], and linked generalized
robustness to state-discrimination advantages [3, 9]. Building on these foundations, we establish
exact, non-asymptotic closed formulas across all five geometric regimes summarized in Table 1,
spotlighting new nonuniform soft-thresholding, Jordan-lemma universal ratio and C 1 weighttransition, explicit parity-obstruction m-gon, and arbitrary-basis/tensor-submultiplicativity laws.
2


Table 1: Summary of the five exact all-d, all-m, all-k theorems established in Sections 2–6.
Result / Regime

Exact Closed Formula

Key Geometric
Feature

Proof Mechanism

Thm. 2.1 Clifford
{Px }m
x=1 , nonuniform
⃗v

2
2
x (vx − τ )+ = (1 + κτ )
(κ = +1, 0, −1 for
∞
Rg , 2DJM
, Winc ); RJM = 21 Rr
√
∞
Rg = ( 2 − 1)Rr , DJM
= 2R√r2 ,

m-phase threshold
decoupling; Rg < 1;
exact (m, k)-compat.

2m involution POVM +
Cauchy–Schwarz dual

Universal
√ constant
ratio 2 − 1; tilted
beats antipodal

Jordan’s lemma +
orthogonal dual + Sion
minimax

Second-order C 1
transition at
ηc (θmax ); commuting
collapse

Linear ν 2 -cancellation +
Weierstrass square dual

Thm. 3.1 Binary
proj. (P, Q) in all
d≥2
Thm. 4.1 Weight
Winc (η; P, Q) (all
d ≥ 2)

P

r
RJM = R2√
(Rr = (η 1 + sin θmax − 1)+ )
√
( 2 + 1)Rr (η ≤ ηc );
1−η 2
(η ≥ ηc )
1 − 2(1−η cos(θ
max /2))

(ηµ

−1)

Thm. 5.1 Planar
m-gon, S 1 , S 2 (all
m ≥ 2)

π
+
Rg = µm
(µm = m sin 2m
);
m +1
1
2
π−2
1
Rg (S ) = π+2 ; Rg (S ) = 3

3 Pauli > S 1 ; 4
Clifford = S 2 ; 5
Clifford > S 2

2m-effect rank-1 POVM +
parity obstruction

Thm. 6.1 All-d
MUBs & tensor copies

1 + Rg (U, V) ≥ 1+2√c ;
2√
Rr − Rg = (√d+1)(
d+2)

Exact strict tensor
submultiplicativity;
1 + Rg (M⊗n
d ) → 2

Weyl–Heisenberg
covariant POVM + rank-1
dual

2

Clifford Soft-Thresholding and (m, k)-Compatibility

Let P1 , . . . , Pm (m ≥ 2) be Hermitian involutions on Cd satisfying the Clifford anticommutation
relations {Px , Py } = 2δxy Id (realizable on (C2 )⊗⌊m/2⌋ via the Jordan–Wigner representation).
For arbitrary nonuniform visibilities 1 ≥ v1 ≥ v2 ≥ · · · ≥ vm ≥ 0, define the binary unbiased
assemblage M(⃗v ) by M±|x := 21 (Id ± vx Px ).
Theorem 2.1 (Unified Multi-Phase Clifford Soft-Thresholding Geometry). Let {Px }m
x=1 (m ≥ 2)
d
be anticommuting Hermitian involutions on C and let 1 ≥ v1 ≥ · · · ≥ vm ≥ 0 (setting vm+1 := 0).
Pm 2 1/2
≤ 1.
(a) Exact Joint Measurability: M(⃗v ) ∈ JM if and only if ∥⃗v ∥2 :=
x=1 vx
(b) Unified m-Phase Soft-Thresholding Law: Whenever ∥⃗v ∥2 > 1, the generalized robust∞ (⃗
v ), and incompatibility weight
ness Rg (⃗v ), operator-norm incompatibility distance 2DJM
∗
Winc (⃗v ) are the minimal positive roots τκ > 0 of the single master equation

∗

m
κ = +1 : τ+1 = Rg (⃗v ),
X
2
2
∞ (⃗
vx − τ + = (1 + κ τ ) ,
(9)
κ=0:
τ0∗ = 2DJM
v ),


∗
x=1
κ = −1 : τ−1 = Winc (⃗v ).
Pr
P
More explicitly, writing Sr := x=1 vx and Qr := rx=1 vx2 :
(i) For κ ∈ {+1, 0} (all ∥⃗v ∥2 > 1) and for κ = −1 whenever v1 < 1, (9) has a unique root
τκ∗ in (0, 1) (which is also the unique positive root for κ ∈ {+1, 0}, whereas for κ = −1
the boundary point τ = 1 is an additional trivial root), and there is a unique active
phase r∗ ∈ {2, . . . , m} with vr∗ +1 ≤ τκ∗ < vr∗ on which weak observables (x > r∗ )
decouple completely from both the optimal dual witness and the optimal compatible
marginal, given in closed form by
p
(Sr∗ + κ) − (Sr∗ + κ)2 − (r∗ − κ2 )(Qr∗ − 1)
∗
τκ =
.
(10)
r∗ − κ2
∗ = 1 is the unique
(ii) For κ = −1 at the sharp endpoint v1 = 1: if v1 = v2 = 1, then τ−1
positive root of (9) on (0, 1] and Winc (⃗v ) = 1; if v1 = 1 > v2 > 0, then (9) vanishes
∗ = v ∈ (0, 1)
identically on [v2 , 1] and its minimal positive root gives Winc (⃗v ) = τ−1
2
(attained by a finite primal decomposition and a limiting dual sequence).

3


(c) Compatible-Noise & Random Robustness, Universal Strict Ordering, and Ceiling: For every ⃗v with ∥⃗v ∥2 > 1,
1
∥⃗v ∥2 − 1
Rr (⃗v ) =
,
2
2
∞
Rg (⃗v ) < 2DJM
(⃗v ) < Winc (⃗v ) ≤ 1,
Rg (⃗v ) < RJM (⃗v ) < Rr (⃗v ),
RJM (⃗v ) =

(11)

with the universal strict ceiling Rg (⃗v ) < 1 for every m ≥ 2 and every ⃗v ∈ [0, 1]m . For
√
uniform visibilities v1 = · · · = vm = η ∈ (1/ m, 1],
√
√
mη − 1
1
mη − 1
∞
Rg = √
,
2DJM = η − √ ,
Winc = √
,
m+1
m
m−1
(12)
√
√
mη − 1
RJM =
,
Rr = m η − 1.
2
2
P
Proof. Part P
(a). For any ⃗c ∈ Rm and ε ∈ {±1}m , anticommutation gives P m
=
x=1 εx cx Px
m
m
−m I +
ε
v
P
≥
0
=
∥⃗
c
∥
.
If
∥⃗
v
∥
≤
1,
then
G
:=
2
ε
c
P
∥⃗c∥22 Id , so
x
x
x
2
2
ε
x
x
x
d
x=1
x=1
∞
P
P
satisfies ε Gε = Id and ε εx Gε = vx Px , proving M(⃗v ) ∈ JM (extending the uniform case
of [7]). Conversely, for any compatible
P binary assemblage C ∈ JM with parent POVM {Gε } and
any ⃗c ∈ Rm , since C+|x − C−|x = ε εx Gε ,
!
m
m
X
 1 X
1X
1X
cx Tr Px (C+|x − C−|x ) =
Tr Gε
cx εx Px ≤
Tr(Gε ) ∥⃗c∥2 = ∥⃗c∥2 . (13)
d
d
d ε
m
x=1

x=1

ε∈{±1}

Specializing (13) to C = M(⃗v ) (where d1 Tr(Px (M+|x − M−|x )) = vx ) with cx = vx gives ∥⃗v ∥22 ≤
∥⃗v ∥2 , i.e., ∥⃗v ∥2 ≤ 1.
Part (b).
P Fix ∥⃗v ∥2 2 > 1 (which 2implies v2 > 0 since v1 ≤ 21). For κ ∈ {+1, 0, −1}, define
v ∥2 − 1 > 0. For κ ∈ {+1, 0}, hκ is
hκ (τ ) := m
x=1 (vx − τ )+ − (1 + κτ ) on [0, 1], with hκ (0) = ∥⃗
strictly decreasing on [0, v1 ] and strictly negative on [v1 , 1] (with hκ (v1 ) = −(1 + κv1 )2 < 0 and
hκ (1) = −(1 + κ)2 < 0), so hκ (τ ) = 0 has a unique positive root τκ∗ ∈ (0, 1) (and
r∗ ≥ 2 since
P

(v1 − τ )2 ≤ (1 − τ )2 < (1 + κτ )2 for all τ > 0). For κ = −1, consider ρ(τ ) :=
[0, 1), whose piecewise derivative satisfies
m

m

m

x=1

x=1

x=1

m
2
x=1 (vx −τ )+
(1−τ )2

on

X
X
X
(1 − τ )3 ′
ρ (τ ) =
(vx − τ )2+ − (1 − τ )
(vx − τ )+ = −
(1 − vx )(vx − τ )+ ≤ 0.
2
Three exhaustive regimes arise:
 If v1 = v2 = 1, then h−1 (τ ) ≥ 2(1 − τ )2 − (1 − τ )2 = (1 − τ )2 > 0 on [0, 1) and h−1 (1) = 0,
∗ = 1 is the unique root on (0, 1].
so τ−1
 If v1 = 1 > v2 > 0, then for τ ∈ [0, v2 ), h−1 (τ ) ≥ (1−τ )2 +(v2 −τ )2 −(1−τ )2 = (v2 −τ )2 > 0,
while for every τ ∈ [v2 , 1], h−1 (τ ) = (1 − τ )2 − (1 − τ )2 = 0; hence the minimal positive root
∗ = v ∈ (0, 1).
is τ−1
2
2

1 −v2 )
 If v1 < 1, then ρ′ (τ ) < 0 strictly wherever ρ(τ ) > 0, ρ(0) = ∥⃗v ∥22 > 1, and ρ(v2 ) = (v(1−v
2 <
2)
∗
∗
1 (since v1 < 1), so h−1 (τ ) = 0 has a unique root τ−1 ∈ (0, v2 ) ⊂ (0, 1) with r ≥ 2.

Whenever r∗ ≥ 2 (κ ∈ {+1, 0}, or κ = −1 with v1 < 1), solving hκ (τ ) = 0 on [vr∗ +1 , vr∗ ] gives
the quadratic (r∗ − κ2 )τ 2 − 2(Sr∗ + κ)τ + (Qr∗ − 1) = 0, whose smaller root (the unique root
below vr∗ since r∗ − κ2 ≥ 1) is (10).
∗ . For the primal, define valid noise
Primal–dual closure for Rg (κ = +1): Set t := τ+1
−t)+
+tnx
POVMs N±|x := 21 (Id ± nx Px ) with nx := − min(1, vx /t) ∈ [−1, 0]. Then ṽx := vx1+t
= (vx1+t
4


Pm 2
satisfies
v˜) ∈ JM by Part (a), giving Rg (⃗v ) ≤ t. For the dual (7), set
x=1 ṽx = 1, so M(⃗
m
x
αx := (vx − t)+ ≥ 0 and Z±|x := d(∥⃗α∥1α+∥⃗
α∥2 ) (Id ± Px ) ≥ 0. For every ε ∈ {±1} ,
!
m
m
X
X
∥⃗
α∥1 + ∥⃗
α ∥2
Id
1
∥⃗
α∥1 Id +
εx αx Px ≤
Id = ,
Zεx |x =
d(∥⃗
α∥1 + ∥⃗
α ∥2 )
d(∥⃗
α∥1 + ∥⃗
α ∥2 )
d
x=1
x=1
qP
P
2
so Z is dual-feasible with Y = Id /d. Since ∥⃗
α∥2 =
x (vx − t)+ = 1 + t and
x αx vx =
P
2
α∥2 + t∥⃗
α∥1 , the dual objective equals
x αx (αx + t) = ∥⃗
Pm
αx (1 + vx )
(1 + t)∥⃗
α∥1 + (1 + t)2
=
⟨Z, M(⃗v )⟩ = x=1
= 1 + t,
∥⃗
α∥1 + ∥⃗
α ∥2
∥⃗
α∥1 + (1 + t)
∗ .
proving Rg (⃗v ) = τ+1
∞ (κ = 0): Set δ := τ ∗ /2. Setting ṽ := (v − 2δ) gives ∥⃗
Primal–dual closure for DJM
v˜∥2 = 1,
x
x
+
0
∞ (⃗
hence M(⃗v˜) ∈ JM with ∥M±|x (⃗v ) − M±|x (⃗v˜)∥∞ = 21 |vx − ṽx | ≤ δ, so DJM
v ) ≤ δ. Conversely,
′
for any C ∈ JM with maxx,a ∥Ma|x − Ca|x ∥∞ ≤ δ , we have M+|x − M−|x − (C+|x − C−|x ) =

2(M+|x − C+|x ), so d1 Tr Px (C+|x − C−|x ) ≥ vx − 2δ ′ . Setting αx := (vx − 2δ)+ ≥ 0 (with
∥⃗
α∥2 = 1) and applying (13) to C yields
m
m
 X
1X
1 = ∥⃗
α ∥2 ≥
αx Tr Px (C+|x − C−|x ) ≥
αx (vx − 2δ ′ )
d
x=1

=

m
X

x=1

αx2 + 2(δ − δ ′ )∥⃗
α∥1 = 1 + 2(δ − δ ′ )∥⃗
α ∥1 ,

x=1

forcing δ ′ ≥ δ.
Primal–dual closure for Winc (κ = −1):
 If v1 = v2 = 1, then M±|1 and M±|2 are sharp anticommuting projections; any decomposition M+|x = (1 − ν)C+|x + νN+|x with ν < 1 forces C+|x = M+|x (x ∈ {1, 2}) by extremality
∗ .
of projections in effect space, contradicting (C1 , C2 ) ∈ JM, so Winc (⃗v ) = 1 = τ−1
 If v1 = 1 > v2 > 0, then for the primal set ν := v2 , n1 := 1, nx := vx /v2 ∈ [0, 1]
(x ≥ 2), ṽ1 := 1, and ṽx := 0 (x ≥ 2); then M(⃗v˜) ∈ JM (all settings commute) and
M(⃗v ) = (1 − v2 )M(⃗v˜) + v2 M(⃗n), giving Winc (⃗v ) ≤ v2 . For the matching lower bound, in
any decomposition M(⃗v ) = (1 − ν)C + νN (C ∈ JM, ν < 1), extremality of M+|1 forces
C+|1 = M+|1 ( d1 Tr(P1 (C+|1 − C−|1 )) = 1); applying (13) to C with ⃗c = (1, ε, 0, . . . , 0)
√
yields 1 + εṽ2 ≤ 1 + ε2 for all ε ∈ R, forcing ṽ2 := d1 Tr(P2 (C+|2 − C−|2 )) = 0, whence
v2 = ν · d1 Tr(P2 (N+|2 − N−|2 )) ≤ ν. Equivalently, in the dual (8), for every a > 1, setting
2a−1
b(a) := 2(a−1)
, Z±|1 := ad (Id ∓ P1 ), Z±|2 := b(a)
d (Id ∓ P2 ), and Z±|x := 0 (x ≥ 3) satisfies
p
(a + b(a) − 1)2 = a2 + b(a)2 identically, so a + b(a) − a2 + b(a)2 = 1, making Z dualfeasible with Y = Id /d and 1 − ⟨Z, M(⃗v )⟩ = 1 − b(a)(1 − v2 ) → v2 as a → ∞. Thus
∗ .
Winc (⃗v ) = v2 = τ−1
∗ ∈ (0, v ) ⊂ (0, 1) with r ∗ ≥ 2. For the primal, set n :=
 If v1 < 1, then ν := τ−1
2
x
(vx −ν)+
vx −νnx
˜
min(1, vx /ν) ∈ [0, 1] and ṽx := 1−ν = 1−ν ; then ∥⃗v ∥2 = 1, so M(⃗v ) = (1 − ν)M(⃗v˜) +
νM(⃗n) proves Winc (⃗v ) ≤ ν. For the dual (8), set αx := (vx − ν)+ (with ∥⃗
α ∥2 = 1 − ν > 0
αx
∗
and ∥⃗
α∥1 > ∥⃗
α∥2 since r ≥ 2) and Z±|x := d(∥⃗α∥1 −∥⃗α∥2 ) (Id ∓Px ) ≥ 0. For every ε ∈ {±1}m ,
P
P
∥⃗
α∥1 Id − x εx αx Px
Z
=
≥ Idd , while
x εx |x
d(∥⃗
α∥1 −∥⃗
α∥2 )
P
P
αx vx − ∥⃗
α∥2
ν∥⃗
α∥1 + (1 − ν)2 − (1 − ν)
x αx (1 − vx )
1 − ⟨Z, M(⃗v )⟩ = 1 −
= x
=
= ν,
∥⃗
α∥1 − ∥⃗
α ∥2
∥⃗
α∥1 − ∥⃗
α ∥2
∥⃗
α∥1 − (1 − ν)
∗ .
proving Winc (⃗v ) = τ−1

5


v )+tU
⃗v
Part (c). For random robustness, M(⃗1+t
= M 1+t
∈ JM ⇐⇒ ∥⃗v ∥2 ≤ 1 + t ⇐⇒
t ≥ ∥⃗v ∥2 − 1. For compatible-noise robustness RJM , taking N = M(−⃗v /∥⃗v ∥2 ) ∈ JM gives ⃗v˜ =
∥⃗v ∥2 −t ⃗v
∥⃗v ∥2 −1
; conversely, if M(⃗v )+tN = (1+t)C with N, C ∈ JM,
1+t ∥⃗v ∥2 , which has norm ≤ 1 at t =
2
applying (13) with ⃗c = ⃗v to both C and N gives ∥⃗v ∥22 ≤ (1 + t)∥⃗v ∥2 + t∥⃗v ∥2 = (1 + 2t)∥⃗v ∥2 , forcing
∗ < τ ∗ < τ ∗ : since h (τ ) < h (τ ) < h (τ ) for all τ ∈ (0, 1),
t ≥ ∥⃗v∥22 −1 . For the strict chain τ+1
+1
0
−1
0
−1
∗
∗
∗ < τ ∗ < 1; and for τ ∗ < τ ∗ , when v = v = 1 we
we have h+1 (τ0 ) < h0 (τ0 ) = 0 =⇒ τ+1
1
2
0
0
−1
∗ , when v = 1 > v > 0 we have h (v ) = (1 − v )2 − 1 = −v (2 − v ) <
have τ0∗ < 1 = τ−1
1
2
0 2
2
2
2
∗ , and when v < 1 we have h (τ ∗ ) > h (τ ∗ ) = 0 =⇒ τ ∗ < τ ∗ < 1. For
0 =⇒ τ0∗ < v2 = τ−1
1
−1 0
0 0
0
−1
Rg (⃗v ) < RJM (⃗v ), set tJM := ∥⃗v∥22 −1 ∈ (0, ∥⃗v ∥2 ) and compare the compatible noise nx = −vx /∥⃗v ∥2
against the general noise n′x = − min(1, vx /tJM ). Since ∥⃗v ∥2 > P
1 ≥ vx and ∥⃗v ∥2 > tJM
P, every
′
′
2
coordinate with vx > 0 satisfies |nx | > |nx | strictly, yielding
x (vx + tJM nx ) <
x (vx +
tJM nx )2 = (∥⃗v ∥2 − tJM )2 = (1 + tJM )2 , hence Rg (⃗v ) < tJM = RJM (⃗v ) < Rr (⃗v ) strictly for every
incompatible ⃗v .
Recall that an m-tuple M is k-compatible (2 ≤ k ≤ m) if every subset of size k is jointly
(k)
measurable [5], with k-compatibility robustness Rg (M) defined by replacing JM with the set
JMk of k-compatible tuples.
Corollary 2.1 (Exact All-(m, k) k-Compatibility Hierarchy). For anticommuting Clifford observables {Px }m
1 ≥ v1 ≥ · · · ≥ P
vm ≥ 0 and any 2 ≤ k ≤ m: M(⃗v ) is
x=1 with ordered
Pk weights
2
k-compatible if and only if x=1 vx ≤ 1, and whenever kx=1 vx2 > 1, the exact k-compatibility
P
(k)
∞,(k)
(k)
quantifiers Rg (⃗v ), 2DJM (⃗v ), and Winc (⃗v ) are the minimal positive roots of kx=1 (vx − τ )2+ =
(1 + κτ )2 (with the identical three-regime classification for κ = −1). In particular:
√
√
(k)
(a) At uniform visibility η ∈ (1/ m,√1/ k], M(η1) is strictly k-compatible (Rg = 0) yet
(m)
η−1
globally incompatible with Rg = √mm+1
> 0.
(b) For sharp Clifford observables (⃗v = 1), the exact k-vs.-m incompatibility gap is
√
√
2( m − k)
(m)
(k)
√
Rg (1) − Rg (1) = √
>0
(2 ≤ k < m).
( m + 1)( k + 1)
P
Proof. By Theorem 2.1(a), every k-subset S ⊂ {1, . . . , m} is compatible iff x∈S vx2 ≤ 1, whose
P
(k)
maximum over |S| = k is kx=1 vx2 . For the primal of Rg , taking nx = − min(1, vx /t) preserves
P
k
2
2
monotonicity ṽ1 ≥ · · · ≥ ṽm , so M(⃗v˜) ∈ JMk ⇐⇒
x=1 (vx − t)+ ≤ (1 + t) . For the dual,
the witness Z±|x of Theorem 2.1(b) supported exclusively on {1, . . . , k} (Z±|x = 0 for x > k) is
dual-feasible against all of JMk because every C ∈ JMk admits a parent POVM on {1, . . . , k}.
∞,(k)
(k)
Identical truncation closes DJM and Winc .

3

All-d Jordan-Lemma Universal Ratio Law and Asymmetric
Sion Orthogonality

We now move from orthogonal anticommuting observables to arbitrary pairs of binary projective measurements in any dimension d ≥ 2. Let P, Q be two orthogonal projections on Cd
(P 2 = P = P † , Q2 = Q = Q† ). By Jordan’s lemma (Halmos’s two-subspace theorem), Cd decomposes orthogonally into 1-dimensional common eigenspaces of (P, Q) and 2-dimensional invariant
subspaces Hj ∼
= C2 (j = 1, . . . , r) characterized by the nontrivial Hilbert-space principal angles
γ1 , . . . , γr ∈ (0, π/2) between range(P ) and range(Q) (cos γj = σj (P Q) ∈ (0, 1)), on which the
Bloch vectors of 2P |Hj − I2 and 2Q|Hj − I2 form angle 2γj ∈ (0, π). For any block with γj > π/4,
relabeling the binary outcomes Q|Hj ↔ I2 −Q|Hj replaces γj by π2 −γj ∈ (0, π/4) without altering
any block incompatibility quantifier. Defining the folded half-angle ϕj := min(γj , π2 −γj ) ∈ (0, π/4]
6


and the acute Bloch angle θj := 2ϕj = min(2γj , π − 2γj ) ∈ (0, π/2], each 2 × 2 block takes the
canonical form (after outcome relabeling on blocks with γj > π/4)
I2 + cos ϕj X + sin ϕj Z
,
2

I2 + cos ϕj X − sin ϕj Z
,
2

θj  π i
∈ 0,
.
2
4
(14)
1
1
Since ∥[P |Hj , Q|Hj ]∥∞ = cos γj sin γj = 2 sin(2γj ) = 2 sin θj , the maximum acute Bloch angle is
directly spectral:
 h πi
θmax := max θj = arcsin 2∥[P, Q]∥∞ ∈ 0,
j
2
P |Hj =

Q|Hj =

ϕj =

(setting θmax := 0 when [P, Q] = 0). For visibility η ∈ [0, 1], define the noisy binary pair Mη (P, Q)
by M±|1 := 12 (Id ± η(2P − Id )) and M±|2 := 12 (Id ± η(2Q − Id )).
Theorem 3.1 (All-d Jordan-Lemma Universal Ratio Law & Tilted-vs.-Antipodal Separation).
For every dimension d ≥ 2, every pair of orthogonal projections (P, Q) on Cd with maximum acute
Bloch
√ angle θmax = arcsin(2∥[P, Q]∥∞ ) ∈ [0, π/2], and every η ∈ [0, 1], set Rr := Rr (η; P, Q) =
η 1 + sin θmax − 1 + . Then
√
Rg (η; P, Q) = ( 2 − 1) Rr ,

Rr
Rr
∞
DJM
(η; P, Q) = √ ,
RJM (η; P, Q) =
.
(15)
2
2 2
√
∞ /R =
In particular, whenever Rr > 0, the ratios Rg /Rr = 2 − 1, RJM /Rr = 21 , and 2DJM
r
1
√ are universal constants independent of d, ranks, and all principal angles, obeying Rg <
2
∞ < R . Moreover, orthogonal tilted noise strictly outperforms unit antipodal noise
RJM < 2DJM
r
r
(tanti (η, θmax ) := √1+sinRθr +1 , which reduces to RRr +2
at η = 1) by the exact separation
max

√
√

√
( 2 − 1) Rr
2 − 1 + sin θmax
√
tanti (η, θmax ) − Rg (η; P, Q) =
>0
1 + sin θmax + 1

(16)

if and only if Rr > 0 and θmax < π/2 (while
at θmax = π/2, unit antipodal noise coincides with
√
orthogonal tilted noise for every η ∈ (1/ 2, 1]).
Proof. Let Πk denote the orthogonal P
projections onto the 1- and 2-dimensional Jordan invariant
subspaces of (P, Q), and let E(A) := k Πk AΠk be the associated block-pinching channel. Since
E(Ma|x ) = Ma|x , E is completely positive and unital (hence contractive in operator norm and
∞ ,W
preserving POVMs and parent POVMs), every quantifier Rg , RJM , Rr , DJM
inc of Mη (P, Q)
equals the maximum over its Jordan blocks Hk ; in particular, blockwise outcome relabeling
Q|Hj ↔ I2 − Q|Hj on any block with γj > π/4 leaves all five global quantifiers unchanged, and
any dual witness supported on a single maximal 2 × 2 block Hj ∗ attaining θmax = 2ϕ (padded
with zeros on Hj⊥∗ ) is globally dual-feasible on Cd . On a single 2 × 2 block in canonical form (14)
with Bloch vectors ⃗a = η(cos ϕj , 0, sin ϕj ) and ⃗b = η(cos ϕj , 0, − sin ϕj ), Busch’s criterion [2]
states that unbiased qubit observables (⃗u, ⃗v ) are jointly measurable iff 21 (∥⃗u + ⃗v ∥ + ∥⃗u − ⃗v ∥) ≤ 1.
p
Here 21 (∥⃗a + ⃗b∥ √
+ ∥⃗a − ⃗b∥) = η(cos ϕj + sin ϕj ) = η 1 + sin θj , maximized at θmax , proving
Rr (η; P, Q) = (η 1 + sin θmax√− 1)+ . Assume Rr > 0.
Primal for Rg : Set t := ( 2 − 1)Rr . On every 1 × 1 block, (P, Q) commute so trivial noise
suffices. On any 2 × 2 block with angle θj = 2ϕj ≤ 2ϕ:
√
 If η sin ϕj ≥ t/ 2, choose the orthogonal unit tilted noise vectors ⃗n1 = (− √12 , 0, − √12 )
⃗

n1
n2
and ⃗n2 = (− √12 , 0, + √12 ). Then ⃗u = ⃗a+t⃗
v = b+t⃗
1+t and ⃗
1+t have nonnegative coordinates
√
√
η cos ϕj −t/ 2
η sin ϕj −t/ 2
ux = vx =
and
u
=
−v
=
, so
z
z
1+t
1+t

η(cos ϕj + sin ϕj ) −
∥⃗u + ⃗v ∥ + ∥⃗u − ⃗v ∥
= ux + uz =
2
1+t
7

√

2t

√
1 + Rr − 2 t
≤
= 1,
1+t


√
since (1 + 2)t = Rr , realized explicitly by the 4-effect parent POVM G±± = u2x (I2 ± X),
G±∓ = u2z (I2 ± Z) (adding (1 − ux − uz ) I42 when ux + uz < 1). Crucially, on the maximal
√
√
block ϕj = ϕ, the condition η sin ϕ ≥ t/ 2 is equivalent to ( 2 − 1)(η cos ϕ − 1) ≤ η sin ϕ,
which holds universally for all η ∈ [0, 1] and ϕ ∈ [0, π/4] because η cos ϕ ≤ 1.
√
η sin ϕ
 If η sin ϕj < t/ 2 (possible only on a smaller block ϕj < ϕ), choose ⃗n1 = − t j ẑ and
η cos ϕ
η sin ϕj
ẑ, valid since ∥⃗ni ∥ < √12 < 1. Then ⃗u = ⃗v = 1+t j x̂ commute and are jointly
⃗n2 =
t
measurable.
√
Thus Rg (η; P, Q) ≤ ( 2 − 1)Rr .
Matching dual for Rg : On the maximal 2 × 2 block Hj ∗ (angle θmax = 2ϕ), define orthogonal
unit vectors ⃗z1 := ( √12 , 0, √12 ), ⃗z2 := ( √12 , 0, − √12 ), and Z±|x := 2(2+1√2) (I2 ± ⃗zx · ⃗σ ) ⊕ 0H⊥∗ ≥ 0.
j
√
√
2+ √2
For all four outcome pairs (a, b) ∈ {±1}2 , ∥a⃗z1 + b⃗z2 ∥ = 2, so Za|1 + Zb|2 ≤ 2(2+
(I
⊕ 0) =
2) 2
1
2 IHj ∗ ⊕ 0 =: Y

with Tr(Y ) = 1. Its dual objective in (7) is
√
√
2 + ⃗z1 · ⃗a + ⃗z2 · ⃗b
2 + 2 η(cos ϕ + sin ϕ)
√
√
⟨Z, Mη (P, Q)⟩ =
=
= 1 + ( 2 − 1)Rr ,
2+ 2
2+ 2
√
proving Rg (η; P, Q) = ( 2 − 1)Rr .
Rr
∞ and R
∞
Exact DJM
zx (or collapsing
JM : For DJM , shifting each block’s Bloch vectors by − √2 ⃗
uz 7→ 0 on subdominant blocks with η sin ϕj < R2r ) achieves maxx,a ∥Ma|x − Ca|x ∥∞ ≤ 2R√r2 ,
√
while on Hj ∗ , any C ∈ JM obeys ⃗z1 · ⃗c1 + ⃗z2 · ⃗c2 ≤ 2 (by (13) on ⃗z1 ⊥ ⃗z2 ), giving 4δ ≥
√
√
√
⃗z1 · (⃗a − ⃗c1 ) + ⃗z2 · (⃗b − ⃗c2 ) ≥ 2(1 + Rr ) − 2 = 2 Rr , hence δ ≥ 2R√r2 . For RJM , on every
block with η sin ϕj ≥ R4r (which holds automatically on Hj ∗ since 1 + 3η sin ϕ ≥ η cos ϕ), taking
compatible noise ⃗nx = − √12 ⃗zx = (− 21 , 0, ∓ 12 ) (with 21 (∥⃗n1 + ⃗n2 ∥ + ∥⃗n1 − ⃗n2 ∥) = 1, so N ∈ JM)
achieves t = R2r ; on any subdominant block with η sin ϕj < R4r , taking compatible noise ⃗n1 =
2η sin ϕ
2η sin ϕ
− Rr j ẑ, ⃗n2 = + Rr j ẑ ( 12 (∥⃗n1 + ⃗n2 ∥ + ∥⃗n1 − ⃗n2 ∥) = ∥⃗n1 ∥ < 21 < 1, so N ∈ JM) collapses
η cos ϕ
⃗u = ⃗v = 1+Rr /2j x̂ to commuting observables. This matches the dual bound ⃗z1 · ⃗a + ⃗z2 · ⃗b ≤
√
(1 + 2t) 2 ⇐⇒ t ≥ R2r . Finally, unit antipodal noise ⃗n1 = −⃗a/η, ⃗n2 = −⃗b/η (∥⃗ni ∥ = 1)
√
Rr
Rr
√
gives η−t
1+t 1 + sin θmax ≤ 1 ⇐⇒ t ≥ tanti (η, θmax ) := 1+sin θmax +1 (reducing to Rr +2 at η = 1).
√
√
√
√
Writing S := 1 + sin θmax ∈ (1, 2] and using ( 2 − 1)( 2 + 1) = 1, we obtain
√
√
√
√
1
1 − ( 2 − 1)(S + 1)
( 2 − 1)( 2 − S)
− ( 2 − 1) =
=
,
S+1
S+1
S+1
yielding (16), which is strictly positive if and only if Rr > 0 and θmax < π/2.
Even when two unbiased qubit observables have unequal Bloch lengths a ̸= b at an arbitrary
angle θ, the optimal noise vectors remain strictly orthogonal:
Corollary 3.1 (Asymmetric Unbiased Qubit Pair Exact Orthogonal Duality). For any pair of
incompatible unbiased qubit observables M±|1 = 12 (I2 ±⃗a ·⃗σ ), M±|2 = 21 (I2 ±⃗b·⃗σ ) with ∥⃗a∥ = a ≤ 1,
∥⃗b∥ = b ≤ 1, and angle θ ∈ (0, π/2] (⃗a · ⃗b = ab cos θ ≥ 0),
√
√
a2 + r2 b2 + 2rab sin θ − 1 + r2
⃗
√
Rg (⃗a, b) = max
.
(17)
r≥0
1 + r + 1 + r2
Proof. By Busch’s criterion and outcome-swapping σy -transposition symmetry (averaging M±|x
T σ preserves unbiased Bloch vectors while eliminating any biases of N and C),
with σy M∓|x
y
⃗
Rg (⃗a, b) ≤ t iff


ê1 + ê2
ê1 − ê2 ⃗
· (⃗a + t⃗n1 ) +
· (b + t⃗n2 ) ≤ 1 + t.
min
max
2
2
∥⃗
n1 ∥,∥⃗
n2 ∥≤1 ∥ê1 ∥,∥ê2 ∥≤1
8


By Sion’s minimax theorem on the compact convex balls B12 , swapping min and max yields
max

∥ê1 ∥,∥ê2 ∥≤1

Φ(ê1 , ê2 ) ≤ 1 + t,

Φ(ê1 , ê2 ) := w
⃗ 1 · ⃗a + w
⃗ 2 · ⃗b − t(∥w
⃗ 1 ∥ + ∥w
⃗ 2 ∥),

2
2
where w
⃗ 1 := ê1 +ê
and w
⃗ 2 := ê1 −ê
2
2 . Suppose at a maximizer achieving Φ = 1 + t > 1 we had
2∥
> 0,
∥ê2 ∥ < 1 = ∥ê1 ∥ (by positive homogeneity, max(∥ê1 ∥, ∥ê2 ∥) = 1). Then ∥w
⃗ 1 ∥, ∥w
⃗ 2 ∥ ≥ 1−∥ê
2
so Φ is continuously differentiable in the interior variable ê2 , and stationarity forces ⃗a − ⃗b =
t(ŵ1 − ŵ2 ) (ŵi := w
⃗ i /∥w
⃗ i ∥). Substituting into Φ cancels ê2 identically and gives


1
1
+
ê
·
ê
a+b
t
1
−
ê
·
ê
1
2
1
2
Φ = ê1 · (⃗a + ⃗b) −
≤
+
≤ 1 < 1 + t,
2
2 ∥ê1 + ê2 ∥
∥ê1 − ê2 ∥
2

contradiction (since 1 ± ê1 · ê2 ≥ 1 − ∥ê2 ∥ > 0). By symmetry, ∥ê1 ∥ = ∥ê2 ∥ = 1, forcing
⃗1 ⊥ w
⃗ 2 !) and ∥w
⃗ 1 ∥2 + ∥w
⃗ 2 ∥2 = 1. Writing
w
⃗1 · w
⃗ 2 = 41 (∥ê1 ∥2 − ∥ê2 ∥2 ) = 0 (exact orthogonality w
r
1
⃗z , w
⃗ 2 = √1+r
⃗z with orthogonal unit vectors ⃗z1 ⊥ ⃗z2 , maximizing ⃗z1 ·⃗a + r⃗z2 · ⃗b over
w
⃗ 1 = √1+r
2 1
2 2
√
the SO(2) rotation angle yields a2 + r2 b2 + 2rab sin θ, and solving Φ ≤ 1 + t for t gives (17).

4

Exact All-d Second-Order C 1 Phase Transition of Incompatibility Weight

∞ all scale linearly in R (η; P, Q) throughout the incompatible
Whereas Rg , RJM , Rr , and DJM
r
regime (Theorem 3.1), the incompatibility weight Winc (η; P, Q) exhibits a nontrivial second-order
phase transition driven by the extreme-point boundary of the Bloch ball.

Theorem 4.1 (Exact All-d Two-Phase Second-Order C 1 Weight Transition). For every dimension d ≥ 2, every pair of non-commuting orthogonal projections (P, Q) on Cd with maximum acute
Bloch
arcsin(2∥[P,
Q]∥∞ ) ∈ (0, π/2] (ϕ := θmax /2 ∈ (0, π/4]), and every visibility
 angle θmax =

−1/2
η ∈ (1 + sin θmax )
, 1 , define the critical visibility


1
1
√
ηc (θmax ) :=
∈ √
, 1 .
(18)
1 + sin θmax
cos ϕ + ( 2 − 1) sin ϕ
Then the exact incompatibility weight Winc (η; P, Q) is

√

√



( 2 + 1) η 1 + sin θmax − 1 , √
Winc (η; P, Q) =

1 − η2



1
−

2 1 − η cos(θ

1
≤ η ≤ ηc (θmax )
1 + sin θmax

ηc (θmax ) ≤ η ≤ 1

,

max /2)

(Phase I),

(Phase II).

(19)
For every θmax ∈ (0, π/2), Winc (η; P, Q) undergoes a second-order (C 1 -smooth) phase transition
at ηc (θmax ) with exact strictly positive second-derivative jump
√
3
( 2 + 1) cos ϕ + sin ϕ
′′
′′
′′
∆W (ηc ) := WII (ηc ) − WI (ηc ) =
> 0,
(20)
sin ϕ
and rises continuously to Winc (1; P, Q) = 1 as η → 1− .
Proof. By Jordan’s lemma (Section 3), it suffices to construct a valid decomposition Mη =
(1 − ν)C + νN (C ∈ JM) on every 2 × 2 block with angle θj = 2ϕj ≤ 2ϕ at ν = Winc (η; P, Q),
and a matching dual witness (8) on the maximal block Hj ∗ (ϕj = ϕ).
Dual lower bound (both phases unified via Weierstrass substitution): On Hj ∗ , for any angle
1
> 0, and define
α ∈ (0, π/4], set u := cos α, v := sin α (so u ≥ v > 0, u2 + v 2 = 1), cα := 4(1−u)
rank-1 dual operators (padded with 0 on Hj⊥∗ ):

Z±|1 := cα I2 ∓ (uX + vZ) ≥ 0,


Z±|2 := cα I2 ∓ (uX − vZ) ≥ 0.
9


For the four joint outcome pairs (a, b) ∈ {±1}2 , we have Z±|1 + Z±|2 = 2cα (I2 ∓ uX) ≥ 2cα (1 −
u)I2 = 21 I2 and Z±|1 + Z∓|2 = 2cα (I2 ∓ vZ) ≥ 2cα (1 − v)I2 ≥ 12 I2 (since v ≤ u). Hence Z is
dual-feasible in (8) with Y = 21 IHj ∗ ⊕ 0 (Tr(Y ) = 1), yielding for every α ∈ (0, π/4]:
1 − η(u cos ϕ + v sin ϕ)
η(u cos ϕ + v sin ϕ) − u
=
.
1−u
1−u
√
2
2t
, v = 1+t
Applying the Weierstrass substitution t := tan(α/2) ∈ (0, 2 − 1] (u = 1−t
2, 1 − u =
1+t2
Winc (η; P, Q) ≥ 1 − ⟨Z, Mη (P, Q)⟩ = 1 −

2t2
) transforms this dual lower bound into
1+t2


η 2t sin ϕ + (1 − t2 ) cos ϕ + t2 − 1
g(t) :=
2t2

√

t ∈ (0, 2 − 1] .

Using cos2 ϕ + sin2 ϕ = 1, direct algebraic expansion establishes the exact perfect-square identity
2


η sin ϕ · t − (1 − η cos ϕ)
1 − η2
1−
− g(t) =
≥ 0.
(21)
2(1 − η cos ϕ)
2t2 (1 − η cos ϕ)
cos ϕ
∗
 In Phase II (η ≥ ηc (θmax )): the unique global maximizer t∗ := 1−η
η sin ϕ satisfies 0 < t ≤
√
√
√
2 − 1 (since t∗ ≤ 2 − 1 ⇐⇒ 1 ≤ η(cos ϕ + ( 2 − 1) sin ϕ) ⇐⇒ η ≥ ηc ), so t∗ is feasible
1−η 2
and (21) yields Winc ≥ g(t∗ ) = 1 − 2(1−η
cos ϕ) !

√
 In Phase I (η ≤ ηc (θmax )): evaluating g at the boundary t = 2 − 1 (α = π/4, u = v = √12 )
√
√
√
yields Winc ≥ g( 2 − 1) = ( 2 + 1)(η(cos ϕ + sin ϕ) − 1) = ( 2 + 1)Rr .
Matching primal construction (both phases, all blocks ϕj ≤ ϕ): First construct the exact
optimal primal decomposition at weight ν(η, ϕ) on a single 2 × 2 block of arbitrary angle 2ϕ ∈
(0, π/2]:
√
 Phase
I
(η
≤
η
(2ϕ)
and
η
<
1,
where
ν
=
(
2 + 1)(η(cos ϕ + sin ϕ) − 1) < 1 satisfies
c
√
ν/ 2 ≤ η sin ϕ; the sharp endpoint η = 1 at θmax = π/2 has ν = 1 directly by projection
extremality): Set ⃗n1 := ( √12 , 0, √12 ), ⃗n2 := ( √12 , 0, − √12 ), and (1−ν)⃗c1 = ⃗a −ν⃗n1 = (ax , 0, az ),
(1 − ν)⃗c2 = (ax , 0, −az ) with ax = η cos ϕ − √ν2 ≥ az = η sin ϕ − √ν2 ≥ 0. Since ax + az =
√
ax
az
η(cos ϕ+sin ϕ)− 2ν = 1−ν, C ∈ JM via G±± = 2(1−ν)
(I2 ±X) and G±∓ = 2(1−ν)
(I2 ±Z),
giving Mη = (1 − ν)C + νN.
2

1−η
 Phase II (η ≥ ηc (2ϕ), where ν = 1 − 2(1−η
cos ϕ) ): At the sharp endpoint η = 1, ν = 1
holds directly (since P, Q are non-commuting projections, Winc (1; P, Q) = 1 by extremality
of projections). For ηc (2ϕ) ≤ η < 1, collapse the compatible component C to commuting
rank-1 observables ⃗c1 = ⃗c2 = x̂ (realized by the parent POVM G++ = 12 (I2 + X), G−− =
1
n1 = (nx , 0, nz ) and ⃗n2 = (nx , 0, −nz )
2 (I2 −X), G+− = G−+ = 0), forcing the noise vectors ⃗
to satisfy νnx = η cos ϕ − (1 − ν) and νnz = η sin ϕ. Validity ∥⃗ni ∥2 = 1 holds identically
because the ν 2 terms cancel:
2
η cos ϕ − (1 − ν) + η 2 sin2 ϕ − ν 2 = (1 − 2η cos ϕ + η 2 ) − 2ν(1 − η cos ϕ) = 0.

To lift from a single 2×2 block to an arbitrary multi-block Jordan decomposition on Cd with ϕj ≤

1−η 2
∂
∂
ϕ, note that both Phase I ( ∂ϕ
(cos ϕ + sin ϕ) = cos ϕ − sin ϕ ≥ 0) and Phase II ( ∂ϕ
− 2(1−η
cos ϕ) =
η(1−η 2 ) sin ϕ
2(1−η cos ϕ)2

≥ 0) are non-decreasing in ϕ ∈ (0, π/4], and the piecewise function is continuous
across ηc (2ϕ). Hence every subdominant block ϕj ≤ ϕ has νj := Winc (η, 2ϕj ) ≤ ν := Winc (η, 2ϕ)
(with νj = 0 on commuting/compatible blocks), and lifts directly to global weight ν via Mj =
ν
ν−ν
(1 − ν)Cj + νN′j where N′j := νj Nj + ν j Cj is a valid POVM tuple!
10


2

1−η
C 1 -smoothness and exact jump: Differentiating WII (η) = 1 − 2(1−η
cos ϕ) gives

WII′ (η) =

2η − cos ϕ − η 2 cos ϕ
,
2(1 − η cos ϕ)2

WII′′ (η) =

sin2 ϕ
.
(1 − η cos ϕ)3

√
√
sin ϕ
At ηc = 1/D where D := cos ϕ + ( 2 − 1) sin ϕ, we have 1 − ηc cos ϕ = ( 2−1)
. Direct
D
√
√
2
2
substitution (using cos ϕ + sin ϕ = 1 and ( 2 − 1)( 2 + 1) = 1) gives WI (ηc ) √
= WII (ηc ),
√
2 ϕ·D 3
(( 2+1)D)3
sin
′′
′
′′
′
WI (ηc ) = WII (ηc ) = ( 2 + 1)(cos ϕ + sin ϕ), and WII (ηc ) − WI (ηc ) = (√2−1)3 sin3 ϕ =
=
sin ϕ
√
(( 2+1) cos ϕ+sin ϕ)3
> 0.
sin ϕ

5

Planar Regular m-Gons, Equatorial Circle S 1 , Bloch Sphere
S 2 , and Dimensional Separations

Consider m ≥ 2 unbiased qubit observables arranged as a planar regular m-gon in the XZ-plane:

πx
πx 
⃗ax := cos
, 0, sin
,
m
m

M±|x (η) :=

I2 ± η ⃗ax · ⃗σ
2

(x = 0, . . . , m − 1).

Theorem 5.1 (All-m Planar m-Gons, Continuous Sphere Limits, and Dimensional Separations).

π
∈
For every integer m ≥ 2 (both even and odd) and every visibility η ∈ [0, 1], set µm := m sin 2m
√ π 
2, 2 . Then:
(m)

(a) Exact Planar m-Gon Quantifiers: The m-gon assemblage Mpoly (η) is jointly measurable iff η ≤ 1/µm , realized by an explicit 2m-effect rank-1 parent POVM, and satisfies for
all η ∈ [0, 1]:
(ηµm − 1)+
,
2

Rr = (ηµm − 1)+ ,

RJM =

∞
DJM
=

(ηµm − 1)+
,
2µm

Winc =

Rg =

(ηµm − 1)+
,
µm + 1

(ηµm − 1)+
.
µm − 1

(22)

In particular, for the planar trine (m = 3, µ3 = 23 ) at η = 1, Rr = 21 , RJM = 41 , Rg = 15 ,
∞ = 1 , and W
DJM
inc = 1.
6
(b) Exact Continuous S 1 and S 2 Limits: As m → ∞, µm ↑ π2 , yielding for the entire
equatorial circle S 1 of coplanar qubit projective observables (η = 1)
Rr (S 1 ) =

π
− 1,
2

RJM (S 1 ) =

π−2
,
4

Rg (S 1 ) =

π−2
,
π+2

∞
DJM
(S 1 ) =

π−2
,
2π

(23)

while for the full 3-dimensional Bloch sphere S 2 of all qubit projective observables (µS 2 = 2),
∞ (S 2 ) = 1 .
Rr (S 2 ) = 1, RJM (S 2 ) = 12 , Rg (S 2 ) = 13 , and DJM
4
√
(c) Sharp Dimensional Separations: Three orthogonal Pauli observables (X, Y, Z; 3 > π2 )
√
strictly beat infinitely many coplanar observables on S 1 in all four√measures (Rg = 2− 3 ≈
π−2
0.2679 > π+2
≈ 0.2220). Four two-qubit Clifford observables ( 4 = 2) match the entire
√
infinite qubit Bloch sphere S 2 identically, and√five two-qubit Clifford observables ( 5 > 2)
strictly beat S 2 in all four measures (Rg = 3−2 5 ≈ 0.3820 > 13 ).
Proof. Part (a). For every j ∈ {0, . . . , 2m − 1}, define the unit half-plane axis and 2m rank-1
positive operators


π(2j + m − 1)
π(2j + m − 1)
1
ûj := cos
, 0, sin
,
Gj :=
(I2 + ûj · ⃗σ ) ≥ 0,
2m
2m
2m
11


which satisfy

P2m−1

j=0
π(2j+m−1−2x)
.
2m

Gj = I2 . For each setting x ∈ {0, . . . , m − 1}, the angle between ûj and

⃗ax is
Crucially, for every integer m ≥ 2 (even or odd), 2j + m − 1 − 2x ≡ m
(mod 2m) would force 2(j − x) ≡ 1 (mod 2m), which is impossible by parity! Thus ûj ·⃗ax ̸= 0 for
all (j, x), and assigning outcome εj,x := sgn(ûj · ⃗ax ) ∈ {±1} gives exactly m consecutive angles
of spacing π/m centered on ⃗ax with sign +1 and the antipodal m angles with sign −1. Summing
the geometric series yields
2m−1
X

εj,x ûj = 2

m−1
X
r=0

j=0


2
π(2r − m + 1)
⃗ax =
cos
⃗ax ,
2m
sin(π/(2m))


(m)

P2m−1

1
εj,x Gj = m sin(π/(2m))
⃗ax · ⃗σ = µ1m ⃗ax · ⃗σ , proving Mpoly (1/µm ) ∈ JM. Conversely, by the
Pm−1
1
same half-plane maximization, maxε∈{±1}m
ax = sin(π/(2m))
= µmm . Testing antipodal
x=0 εx⃗
˜x = 1 ⃗ax for D∞ , ⃗nx = +⃗ax for Winc ) gives
noise ⃗nx = −⃗ax (and ⃗nx = − 1 ⃗ax ∈ JM for RJM , ⃗a

so

j=0

µm

µm

JM

the upper bounds in (22), while the uniform dual witness Z±|x ∝P
I2 ± ⃗ax · ⃗σ (resp. I2 ∓ ⃗ax · ⃗σ for
Winc ) closes every primal–dual bound identically because maxε ∥ x εx⃗ax ∥ = m/µm .
π
Parts (b)–(c). Since sinu u ↑ 1 as u ↓ 0, µm = m sin( 2m
) ↑ π2 , yielding
R (23) (matching the1
1
1
2
continuous covariant POVM on S [1]). On S , the hemisphere average 4π S 2 sgn(û·ẑ)û dΩ = 2
gives µS 2 = 2 (realized by the continuous covariant spin-coherent POVM G(û) dΩ = dΩ
(I +û·⃗σ )).
√ 4π 2 √
11
π
π
2
2
Using Archimedes’ bound 2 < 7 and 11 = 121 < 147 = 3 · 7 , we obtain 2 < 3 < 2 = 4 <
√
5, and strict monotonicity of µ 7→ (µ − 1)/(µ + 1), (µ − 1)/2, and (µ − 1)/(2µ) establishes
Part (c).

6

Arbitrary-Basis Overlap Bound, All-d Two-MUB Separation,
and Exact Tensor-Product Submultiplicativity

Finally, we consider d-outcome rank-1 projective measurements given by orthonormal bases U =
d−1
d
{|ua ⟩⟨ua |}d−1
a=0 and V = {|vb ⟩⟨vb |}b=0 on C , including the Weyl–Heisenberg MUB pair Md :=
P
jb
2πi/d .
({|a⟩⟨a|}, {|fb ⟩⟨fb |}) with |fb ⟩ := d−1/2 d−1
j=0 ωd |j⟩ and ωd := e
Theorem 6.1 (Arbitrary-Basis Overlap Bound, Two-MUB Separation, and Tensor Submultiplicativity). For every local dimension d ≥ 2:
(a) Universal Arbitrary-Basis Overlap Lower Bound: Every pair of rank-1 orthonormalbasis measurements (U, V) on Cd with maximum overlap c := maxa,b |⟨ua |vb ⟩|2 ∈ [1/d, 1]
satisfies
2
√ .
1 + Rg (U, V) ≥
(24)
1+ c
(b) Exact Two-MUB Random-vs.-Generalized Separation: √For any Weyl–Heisenberg
√
d
MUB pair Md (c = 1/d), bound (24) is tight (1 + Rg (Md ) = √2d+1
, Rg (Md ) = √d−1
, and
d+1
√

d
Rr (Md ) = √d+2
, recovering the symmetric two-MUB thresholds of [4]), yielding the exact
d-dependent separation

2
√
Rr (Md ) − Rg (Md ) = √
> 0,
(25)
( d + 1)( d + 2)
√
which peaks at d = 2 (Rr − Rg = 3 2 − 4 ≈ 0.2426) and decays as 2/d + O(d−3/2 ) as
d → ∞.
(c) Exact Multi-Copy Tensor-Product Strict Submultiplicativity: For every pair of
dimensions d1 , d2 ≥ 2, the parallel tensor-product pair Md1 ⊗ Md2 obeys the exact strict
12


submultiplicativity identity


1 + Rg (Md1 ) 1 + Rg (Md2 ) − 1 + Rg (Md1 ⊗ Md2 )
√
√
√
2 d1 d2 ( d1 − 1)( d2 − 1)
√
√
= √
> 0.
( d1 + 1)( d2 + 1)( d1 d2 + 1)

(26)

n/2

2d
bounded by the universal
Moreover, on n parallel copies, 1 + Rg (M⊗n
d ) = dn/2 +1 ↑ 2 (strictly
n
2-measurement ceiling 1 + Rg ≤ 2), whereas 1 + Rg (Md ) → ∞ exponentially.

Proof. Part (a). In the dual (7), set Za|1 := α|ua ⟩⟨ua | ≥ 0 and Zb|2 := α|vb ⟩⟨vb | ≥ 0 with
α := d(1+1√c) . For every (a, b), the rank-≤ 2 operator |ua ⟩⟨ua | + |vb ⟩⟨vb | has nonzero eigenvalues
√
√
1 ± |⟨ua |vb ⟩| ≤ 1 + c, so Za|1 + Zb|2 ≤ α(1 + c)Id = Idd =: Y (Tr(Y ) = 1). Its dual objective is
Pd−1
Pd−1
2√
b=0 α = 2dα = 1+ c , proving (24).
a=0 α +
Part (b). For Md (c = 1/d), let X|j⟩ = |j + 1 mod d⟩ and Z|j⟩ = ωdj |j⟩. Define the
⟩
and the d2 -effect Weyl–Heisenberg covariant parent POVM
unit fiducial state |ϕ⟩ := √ |0⟩+|f0√
2(1+1/ d)
P
Ga,b := d1 (X a Z b )|ϕ⟩⟨ϕ|(X a Z b )† ≥ 0. Since a,b Ga,b = Id , summing over b projects |ϕ⟩⟨ϕ| onto
√

√

d
d
1 √
= 1−1/
the computational diagonal with |⟨0|ϕ⟩|2 = 1+1/
and |⟨k|ϕ⟩|2 = 2d(1+1/
2
2(d−1) for every
d)
√
P
(giving
k ̸= 0 (uniform across all k ̸= 0). Hence b Ga,b = ηr |a⟩⟨a| + (1 − ηr ) Idd with ηr := 2(√d+2
d+1)
√
P
d
), and identically a Ga,b = ηr |fb ⟩⟨fb | + (1 − ηr ) Idd . Conversely, if {Ha,b }
Rr (Md ) ≤ η1r − 1 = √d+2
√
is any parent POVM
for
ηM
+
(1
−
η)U,
testing
against
|a⟩⟨a|
+
|f
⟩⟨f
|
≤
(1
+
1/
d)I√
d
b
b
d yields
√
√
P
2dη + 2(1 − η) = a,b Tr((|a⟩⟨a| + |fb ⟩⟨fb |)Ha,b ) ≤ d(1 + 1/ d), i.e., 2(d − 1)η ≤ ( d − 1)( d + 2),
√
√
√
√
√

2 d 1+1/ d
d
2 d P
√
√
√
G
≥
forcing η ≤ 2(√d+2
and
hence
R
(M
)
=
.
Because
·
|a⟩⟨a| =
r
d
b a,b
2
d+1)
d+2
d+1
d+1
√

√

√

d
d
|a⟩⟨a|, we obtain 1 + Rg (Md ) ≤ √2d+1
, matching (24). Subtracting Rg = √d−1
from Rr = √d+2
d+1
yields (25).
Part (c). The tensor product of two MUB pairs in dimensions d1 , d2 is a pair of orthonormal
bases on Cd1 d2 with uniform overlap c = d11d2 and covariant product Weyl–Heisenberg symmetry
√

2
by Part (b). Expanding the difference
(Xda11 Zdb11 ) ⊗ (Xda22 Zdb22 ), so 1 + Rg (Md1 ⊗ Md2 ) = √2d dd1 d+1
1 2
of products yields (26) identically. Finally, for any m-tuple M, randomly choosing setting x ∈
{1, . . . , m} with probability 1/m, measuring Mx , and outputting a fixed dummy outcome for
1
y ̸= x yields a parent POVM with marginals ≥ m
Ma|x , proving 1 + Rg (M) ≤ m universally
(m = 2 here).

7

Independent Verification Artifacts and Scope Boundary

All quantitative pillars of Theorems 2.1–6.1 are backed by two independent verification artifacts
in https://github.com/lluiseriksson/quantum-incompatibility-geometry:
1. Standalone Zero-Mathlib Lean 4.36.0 Formalization
(lean/QuantumIncompatibility.lean, lean/AuditAxioms.lean
): Contains 25 formally proved
√
non-vacuous integer, constructive Z[ 2] (structure ZSqrt2), homogenized-Pythagorean
(c2 + s2 = H 2 ), and combinatorial theorems compiled with -DwarningAsError=true, zero
sorry, zero external imports, and audited via #print axioms to depend exclusively on
Lean 4 core axioms:
 Theorem 2.1 & Corollary 2.1 (6 theorems): list_cauchy_schwarz_sq,
soft_threshold_kappa_strict_ordering, clifford_resource_chain_strict,
clifford_k_compat_gap_identity, clifford_k_compat_gap_strict_pos, and
clifford_v1_limiting_dual_identity.

13


(b) Jordan-Lemma Measures (η = 1)

θmax = 90◦ (ηc = 1, pure Phase I)
θmax = 60◦ (ηc ≈ 0.932)
θmax = 30◦ (ηc ≈ 0.932)
θmax = 20◦ (ηc ≈ 0.946)

√
Random Rr = 1 + sin θmax − 1
√
∞ =R / 2
Operator dist. 2DJM
r
Compatible-noise RJM = Rr /2
Antipodal upper bound Rr /(Rr + 2)
√
Generalized Rg = ( 2 − 1)Rr

Incompatibility Measure

Winc (η; P, Q)

(a) Second-Order C 1 Weight Winc

1
3
4
1
2
1
4

0.70

0.80

0.90

1.00

η

0.4
0.3
0.2
0.1

0

π
6

π
4

π
3

π
2

θmax

Figure 1: Exact incompatibility phase transitions and universal ratio laws. (a) Second-order
(C 1 -smooth) phase transition of the incompatibility weight√Winc (η; P, Q) (Theorem 4.1): solid
dots mark the exact critical visibility ηc (θmax ) = (cos ϕ + ( 2 − 1) sin ϕ)−1 (symmetric around
θmax = 45◦ , so 30◦ and 60◦ share ηc ≈ 0.932!) where the linear Phase I ramp transitions smoothly
into the commuting-collapse rational branch Phase II rising to Winc (1) = 1. (b) Exact Jordanlemma incompatibility measures at η = 1 across all dimensions d ≥ 2 (Theorem 3.1), illustrating
∞ < R and the strict separation between antipodal
the universal strict ordering Rg < RJM < 2DJM
r
√
noise Rr /(Rr + 2) and exact orthogonal tilted noise Rg = ( 2 − 1)Rr for every θmax ∈ (0, π/2).
 Theorem 3.1 & Corollary 3.1 (5 theorems): jordan_tilted_vs_antipodal_gap_identity,
jordan_tilted_primal_margin, jordan_four_ratio_strict_chain,
jordan_antipodal_suboptimality_strict, and sion_orthogonality_contradiction.
 Theorem 4.1 (5 theorems): winc_phase2_quadratic_cancellation,
winc_phase2_weierstrass_perfect_square, winc_phase_boundary_c0_continuity,
winc_phase_boundary_c1_tangency, and winc_second_derivative_jump_pos.
 Theorem 5.1 (4 theorems): planar_mgon_parent_parity_no_zero_dot,
planar_mgon_resource_strict_ordering, three_pauli_beats_equatorial_circle, and
five_clifford_beats_bloch_sphere.
 Theorem 6.1 (5 theorems): mub_rr_minus_rg_exact_identity,
mub_tensor_submultiplicativity_exact_identity,
mub_tensor_submultiplicativity_strict_pos, mub_multicopy_ceiling_strict, and
mub_overlap_dual_bound_monotonicity.

2. Zero-Float Symbolic and Matrix Suite (scripts/verify_quantum_incompatibility.py,
tests/test_quantum_incompatibility.py): Six pytest modules using exact rational, algebraic,
and symbolic SymPy arithmetic exclusively, enforced by a static AST audit
(ZERO_FLOAT_AST_CLEAN):
 Exact 2 × 2 (m = 3) and 4 × 4 (m = 5, 32-effect parent POVM) Clifford primal–dual
∞ , and all three W
matrix closures for Rg , DJM
inc regimes (including v1 = 1 > v2 > 0 at
2a−1
(1, 1/2, 1/3) with the limiting dual family b(a) = 2(a−1)
and v1 = v2 = 1), decoupled
∗
phases (r = 2, 4), and strictly 4-compatible (m = 5, k = 4) assemblages;
 Explicit 2 × 2, 3 × 3, and 4 × 4 Jordan-block primal parent POVMs and orthogonal
dual witnesses across θ ∈ {π/6, π/3, π/2}, folded principal angle γ = π/3 > π/4,
η ∈ {1, 9/10} (verifying zero tilted-vs.-antipodal gap at θmax = π/2, η = 9/10), and
4 × 4 commuting-collapse subdominant blocks;

14


 Exact symbolic C 0 , C 1 , second-derivative jump, and Weierstrass perfect-square
checks for Winc , plus explicit 2 × 2 Phase I (η = 4/5), Phase II (η = 49/50,
Winc = 109/120), and 4 × 4 multi-block lifting primal–dual matrix closures;
 Explicit 2m-effect rank-1 parent POVMs and dual matrix witnesses for all planar
regular m-gons m ∈ {2, 3, 4, 5, 6} (even and odd, verifying trine Rg = 1/5 and
Winc (9/10) = 7/10) and symbolic S 1 , S 2 dimensional separations;
 Explicit Weyl–Heisenberg covariant parent POVMs (4, 9, 16 effects) and all d2 dual
matrix pairs for two MUBs in d = 2, 3, 4, plus explicit 4 × 4 tensor-product M2 ⊗ M2
matrix verification and symbolic submultiplicativity identities.

Scope Boundary and Open Problems
Our exact formulas cover anticommuting Clifford families, arbitrary binary projective pairs (via
Jordan’s lemma), asymmetric unbiased qubit pairs, planar regular m-gons, continuous S 1 /S 2
limits, and two-MUB tensor products. Four natural open directions remain:
1. Biased binary qubit pairs: While Corollary 3.1 solves Rg (⃗a, ⃗b) for arbitrary unbiased
pairs, determining the exact closed-form phase diagram of Rg for biased orthogonal pairs [11]
remains open.
2. Complete m = d + 1 MUBs in prime-power dimensions d ≥ 4: Determining exact
closed formulas for Rg and Winc of m ≥ 3 MUBs in general dimension d (beyond the
two-MUB regime of Theorem 6.1) remains a central open problem [4].
3. Three or more non-orthogonal projections: Jordan’s lemma applies specifically to
pairs (P, Q); extending Theorem 3.1 and Theorem 4.1 to triples of non-commuting projections with general principal-angle spectra remains open.
4. General compatibility hypergraphs: Extending Corollary 2.1 beyond uniform k-subsets
to general hypergraphs on weighted Clifford and MUB families is an inviting open direction.

Acknowledgments and AI-Assistance Disclosure
The author thanks the open-source Lean 4 and SymPy communities for verification tooling. Computational exploration, Lean 4 formalization drafting, zero-float symbolic verification scripting,
and manuscript typesetting were assisted by Google Antigravity, with all mathematical statements, proofs, and verification artifacts audited and approved by the author.

References
[1] A. Bluhm and I. Nechita, Joint measurability of quantum effects and the matrix diamond, J.
Math. Phys. 59, 112202 (2018).
[2] P. Busch, Unsharp reality and joint measurements for spin observables, Phys. Rev. D 33,
2253–2261 (1986).
[3] C. Carmeli, T. Heinosaari, and A. Toigo, Quantum incompatibility witnesses, Phys. Rev.
Lett. 122, 130402 (2019).
[4] S. Designolle, M. Farkas, and J. Kaniewski, Incompatibility robustness of quantum measurements: a unified framework, New J. Phys. 21, 113053 (2019).
[5] O. Gühne, E. Haapasalo, T. Kraft, J.-P. Pellonpää, and R. Uola, Colloquium: Incompatible
measurements in quantum information science, Rev. Mod. Phys. 95, 011003 (2023).
15


[6] T. Heinosaari, D. Reitzner, and P. Stano, Notes on joint measurability of quantum observables, Found. Phys. 38, 1133–1147 (2008).
[7] R. Kunjwal, C. Heunen, and T. Fritz, Quantum realization of arbitrary joint measurability
structures, Phys. Rev. A 89, 052126 (2014).
[8] M. F. Pusey, Verifying the quantum steering ellipsoid, J. Opt. Soc. Am. B 32, A56–A63
(2015).
[9] P. Skrzypczyk, I. Šupić, and D. Cavalcanti, All sets of incompatible measurements give an
advantage in quantum state discrimination, Phys. Rev. Lett. 122, 130403 (2019).
[10] R. Uola, C. Budroni, O. Gühne, and J.-P. Pellonpää, One-to-one mapping between steering
and joint measurability problems, Phys. Rev. Lett. 115, 230402 (2015).
[11] S. Yu, N.-l. Liu, L. Li, and C. H. Oh, Joint measurement of two unsharp observables of a
qubit, Phys. Rev. A 81, 062116 (2010).

16
