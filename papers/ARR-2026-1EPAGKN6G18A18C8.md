# Optimal Cutoff-Weight Quantum Infrared Sum Rules, Exact (2d+1)-Site XXZ Star lambda-Convexity, and Machine-Checked Spin-1/2 Reflection-Positivity Thresholds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1EPAGKN6G18A18C8/](https://airr.science/papers/ARR-2026-1EPAGKN6G18A18C8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1EPAGKN6G18A18C8/ARR-2026-1EPAGKN6G18A18C8-v1.pdf](https://airr.science/papers/ARR-2026-1EPAGKN6G18A18C8/ARR-2026-1EPAGKN6G18A18C8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1EPAGKN6G18A18C8` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** General Research
- **Keywords:** quantum Heisenberg antiferromagnet, quantum XY model, XXZ model, reflection positivity, infrared bounds, Falk-Bruch inequality, Dyson-Lieb-Simon, Kennedy-Lieb-Shastry, long-range order, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.66/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261epagkn6g18a18c8.v1](https://n2t.net/ark:/77985/a1arr20261epagkn6g18a18c8.v1)

## How to Cite

> Lluis Eriksson (2026). Optimal Cutoff-Weight Quantum Infrared Sum Rules, Exact (2d+1)-Site XXZ Star lambda-Convexity, and Machine-Checked Spin-1/2 Reflection-Positivity Thresholds. AIRR.SCIENCE, ARR-2026-1EPAGKN6G18A18C8 (v1). https://airr.science/papers/ARR-2026-1EPAGKN6G18A18C8/

```bibtex
@article{arr_2026_1epagkn6g18a18c8,
  author  = {Lluis Eriksson},
  title   = {{Optimal Cutoff-Weight Quantum Infrared Sum Rules, Exact (2d+1)-Site XXZ Star lambda-Convexity, and Machine-Checked Spin-1/2 Reflection-Positivity Thresholds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1EPAGKN6G18A18C8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1EPAGKN6G18A18C8/},
}
```

## Abstract

We introduce a unified one-parameter cutoff-weight quantum infrared sum rule and an exact (2d+1)-site spin-1/2 XXZ star spectral-convexity framework that strictly sharpens classical reflection-positivity bounds of Dyson, Lieb, and Simon (DLS, 1978), Kennedy, Lieb, and Shastry (KLS, 1988), and Kubo and Kishi (1988) across hypercubic lattices Z^d (d in {2,3,4,5}). Interpolating the constant DLS weight W = 1 and the half-zone KLS weight W_0(u) = max(0, -/+ u) via W_alpha(u) = max(0, alpha -/+ u) (alpha >= 0) yields a concave variational lower bound on the spontaneous condensate m_Q^2(beta) with exact derivative M'(alpha) = 1/4 - int_{-/+ gamma > -alpha} g_FB(k), resolving the dimensional crossover between KLS and DLS. Diagonalizing the (2d+1)-site spin-1/2 XXZ star Hamiltonian in closed form for all d >= 1 and lambda >= 0 reveals an exact ground-state level crossing at the isotropic Heisenberg point lambda = 1; lambda-convexity yields the square-root-free universal transverse-model correlation bound 0 <= -<S_0^z S_{e_1}^z>_{T=0}^{XY} <= (d+1)/(4d) - e_{XY}^{LB} <= 1/(4d), with finite-T extension via monotonic pressure secants phi(beta, Delta)/beta. Using an AST-audited, stdlib-only, zero-float exact-Q verifier (Ostrowski-Weyl integer congruence on the 2x2x2 cube, (Z/2Z)^3 cube-symmetrized Lowdin Bogoliubov-Peierls states, inverse-Cholesky strict diagonal dominance on weighted 3x3 clusters, complete-monotonicity trapezoid certification of Watson and half-Watson integrals I_d, J_d, and degree-24 polynomial envelopes) paired with 13 standalone pure-Init Lean 4.36.0 theorems (10 core algebraic/spectral/analytic lemmas + 3 summary parity checks, 0 sorry, 0 warnings), we machine-certify all 14 spin-1/2 benchmarks: full infinite half-line finite-T ordering [beta_cert, infinity) for 3D/4D/5D Heisenberg AF (T_c >= 1/4, 20/29, 25/22; +59.6%, +46.0%, +5.6% pure cutoff gains over same-energy KLS/DLS) and 3D/4D/5D Quantum XY / hard-core BEC (T_c >= 100/171 ~ 0.5848, 100/101, 10/7; +13.5%, +4.8%, +2.5% pure cutoff gains; 20.9x over raw 3D DLS), lift the 2D T=0 Quantum XY condensate to m_xy^2 >= 0.018310 (+20.9% pure cutoff gain; +59.2% over KLS 1988 PRL 0.0115), and certify 2D T=0 easy-plane XXZ order continuously across 0 <= Delta <= 3/20 = 0.15 (improving Kubo-Kishi 1988 Delta < 0.13 with a zero-float continuous-interval certificate while acknowledging Nishimori et al. 1989 Delta < 0.20). Code: https://github.com/lluiseriksson/quantum-cutoff-ir-bounds (v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-1EPAGKN6G18A18C8 v1 [Mathematics] 10 Dec 2026

Optimal Cutoff-Weight Quantum Infrared Sum Rules,
Exact (2d + 1)-Site XXZ Star λ-Convexity, and
Machine-Checked Spin-1/2 Reflection-Positivity
Thresholds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

·

AIRR Record ARR-2026-1EPAGKN6G18A18C8

Abstract
We introduce a unified one-parameter cutoff-weight quantum infrared sum rule and an exact
(2d + 1)-site spin-1/2 XXZ star spectral-convexity framework that strictly sharpens classical
reflection-positivity bounds of Dyson, Lieb, and Simon (DLS, 1978), Kennedy, Lieb, and Shastry
(KLS, 1988), and Kubo and Kishi (1988) across hypercubic lattices Zd (d ∈ {2, 3, 4, 5}). First,
interpolating the constant DLS weight W ≡ 1 and the half-zone KLS weight W0 (u) = max(0, ∓u)
via the cutoff family Wα (u) = max(0, α ∓ u) (α ≥ 0) yields a concave variational
lower bound on
R
dk
the spontaneous condensate m2Q (β) with exact derivative M ′ (α) = 14 − {∓γ>−α} gFB (k) (2π)
d,
resolving the dimensional crossover between KLS and DLS. Second, we diagonalize the (2d + 1)site spin-1/2 XXZ star Hamiltonian in closed form for all d ≥ 1 and λ ≥ 0, exhibiting an exact
ground-state level crossing at the isotropic Heisenberg point λ = 1; convexity in λ yields the
d+1
LB
universal square-root-free transverse-model correlation bound 0 ≤ −⟨S0z Sez1 ⟩XY
T =0 ≤ 4d − eXY ≤
1
(improving
the
trivial
Cauchy–Schwarz
bound
1/4
by
a
factor
of
d),
with
finite-T
extension
4d
via monotonic pressure secants ϕ(β, ∆)/β. Third, we build an AST-audited, stdlib-only, zerofloat exact-Q verifier (combining Ostrowski–Weyl integer congruence on the 2 × 2 × 2 cube,
cube-symmetrized Löwdin Bogoliubov–Peierls trial states, inverse-Cholesky strict diagonal
dominance on weighted 3 × 3 clusters, complete-monotonicity trapezoid certification of Watson
and half-Watson integrals Id , Jd , and degree-24 polynomial envelopes) paired with a standalone
pure-Init Lean 4.36.0 formalization of 10 core algebraic/analytic lemmas and 3 summary parity
checks (0 sorry, 0 warnings). Across 14 spin-1/2 benchmarks, we machine-certify full infinite
half-line finite-T ordering [βcert , ∞) for 3D/4D/5D Heisenberg antiferromagnets (Tc ≥ 1/4,
20/29, 25/22; pure cutoff gains +59.6%, +46.0%, +5.6% over same-energy KLS/DLS) and
3D/4D/5D Quantum XY / hard-core Bose–Einstein condensates (Tc ≥ 100/171 ≈ 0.5848,
100/101, 10/7; pure cutoff gains +13.5%, +4.8%, +2.5% over same-energy baselines, and 20.9×
over raw 3D DLS), lift the 2D T = 0 Quantum XY condensate to m2xy ≥ 0.018310 (+20.9%
pure cutoff gain; +59.2% over KLS 1988 PRL’s 0.0115), and certify 2D T = 0 easy-plane XXZ
order continuously across 0 ≤ ∆ ≤ 3/20 = 0.15 (improving Kubo–Kishi 1988’s ∆ < 0.13 with a
zero-float continuous-interval certificate, while noting Nishimori et al. 1989’s numerical-cluster
threshold ∆ < 0.20).

Keywords: quantum Heisenberg antiferromagnet, quantum XY model, XXZ model, reflection
positivity, infrared bounds, Falk–Bruch inequality, long-range order, computer-assisted proof,
Lean 4.

1

Introduction and Main Results

Establishing spontaneous continuous symmetry breaking (long-range order, LRO) in quantum
lattice spin systems via reflection positivity is a cornerstone of rigorous statistical mechanics.
1


Dyson, Lieb, and Simon [3] combined Gaussian domination across bond-bisecting planes with the
Falk–Bruch susceptibility-fluctuation inequality [4] to prove finite-temperature Néel order in spin-S
quantum Heisenberg antiferromagnets for d ≥ 3, S ≥ 1, as well as for S = 1/2 in d ≥ 4 and for the
spin-1/2 quantum XY model in d ≥ 3. Kennedy, Lieb, and Shastry [8, 9] introduced the half-zone
momentum weight W0 (γ(k)) = max(0, ∓γ(k)) to suppress short-wavelength quantum fluctuations,
proving Néel order in the 3D spin-1/2 Heisenberg antiferromagnet at T = 0 and sufficiently low
T > 0 [8] and off-diagonal long-range order (Bose–Einstein condensation of hard-core lattice bosons)
in the 2D spin-1/2 quantum XY model at T = 0 with m2xy ≥ 0.0115 [9]. Kubo and Kishi [10]
applied the KLS weight to the 2D spin-1/2 XXZ antiferromagnet to establish ground-state LRO for
0 ≤ ∆ < 0.13 and ∆ > 1.78, which Nishimori, Kubo, Ozeki, Tomita, and Kishi [11, 12] subsequently
extended to 0 ≤ ∆ < 0.20 and ∆ > 1.72 using refined ground-state energy bounds.
Meanwhile, Quantum Monte Carlo (QMC) simulations place the 3D spin-1/2 Heisenberg Néel
temperature at Tc /J = 0.946 ± 0.001 [14] and the 3D hard-core boson / spin-1/2 XY superfluid
transition at Tc /J ≈ 1.008 (equivalently Tc /t ≈ 2.016 with J = 2t) [2]. Closing the gap between
rigorous reflection-positivity lower bounds and QMC transitions, while eliminating floating-point
uncertainty, runs into two structural bottlenecks in the classical DLS/KLS machinery:
1. Suboptimal momentum weighting: DLS uses the constant weight W ≡ 1 across the full
Brillouin zone [−π, π]d (retaining the worst short-wavelength quantum fluctuations), while
KLS truncates sharply at γ(k) = 0 via W0 (u) = max(0, ∓u) (discarding modes near γ(k) = 0
whose sum-rule contribution still exceeds their Falk–Bruch cost). As dimension d varies, KLS
beats DLS in low d whereas DLS beats KLS in higher d; neither endpoint is optimal.
2. Crude auxiliary correlation bounds in XY and XXZ models: In the transverse double
commutator Ckxx of the quantum XY and easy-plane XXZ models, the longitudinal correlation
ezz := −⟨S0z Sez1 ⟩ ≥ 0 enters with positive weight 2dγ(k)ezz on {γ(k) > 0}. Bounding
ezz trivially by the spin-1/2 Cauchy–Schwarz limit 1/4 collapses raw 3D finite-T DLS to
Tc ≈ 0.0280 and weakens T = 0 condensate bounds.

1.1

Hamiltonians, Order Parameters, and Notation

On the d-dimensional periodic hypercubic lattice ΛL = (Z/LZ)d with even L (|ΛL | = Ld ) and
undirected nearest-neighbor bond set EL (|EL | = dLd ), consider the spin-1/2 XXZ Hamiltonian
with anisotropy ∆ ≥ 0 and unit transverse coupling (J = 1):
HΛL (∆) =

X 


−(Sxx Syx + Sxy Syy ) + ∆ Sxz Syz ,

(1)

⟨x,y⟩∈EL

where Sx = (Sxx , Sxy , Sxz ) are spin-1/2 operators (S2x = 34 ). On bipartite ΛL , a π-rotation around S z on
P
P
the odd sublattice B = {x : dj=1 xj odd} maps (1) unitarily onto + ⟨x,y⟩ (Sxx Syx + Sxy Syy + ∆Sxz Syz ).
Thus ∆ = 1 is unitarily equivalent to the isotropic spin-1/2 Heisenberg antiferromagnet HAF =
P
P
x x
y y
⟨x,y⟩ Sx · Sy , and ∆ = 0 is the spin-1/2 quantum XY model HXY = −
⟨x,y⟩ (Sx Sy + Sx Sy )
†
+
(equivalent via bx = Sx to hard-core lattice bosons with hopping t = 1/2, J = 2t = 1).
Denote the finite-volume Gibbs state at inverse temperature β = 1/T > 0 by ⟨·⟩β,L =
Tr(· e−βHΛL )/ZΛL (β), the thermodynamic pressure by ϕ(β, ∆) = limL→∞ L−d log ZΛL (β, ∆) (existence and convexity in (β, ∆) follow from standard subadditivity and Hölder’s inequality [13]), and
the positive finite-volume bond energy by
eb,L (β, ∆) := − −(S0x Sex1 + S0y Sey1 ) + ∆S0z Sez1 β,L = exy,L + ∆ezz,L ,
where

exy,L (β, ∆) := ⟨S0x Sex1 + S0y Sey1 ⟩β,L ,

ezz,L (β, ∆) := −⟨S0z Sez1 ⟩β,L .

(2)

All finite-volume inequalities below hold on every even torus ΛL and pass to thermodynamic
limit points eb (β, ∆) = limLn →∞ eb,Ln (β, ∆) along convergent subsequences (and similarly for the
2


T → 0 limit β → ∞, since every thermodynamic cluster point of eb,L (β, ∆) lies between the exact
finite-volume convex secants, which converge uniformly to the thermodynamic pressure secants [13]).
P
Let γ(k) := d1 dj=1 cos kj for k ∈ Λ∗L ⊂ [−π, π]d . By SU(2) symmetry in HAF , e(β) := −⟨S0 · Se1 ⟩ =
3ezz (β, 1) = 32 exy (β, 1). The thermodynamic squared spontaneous magnetization (single-component
condensate density m2a ∈ [0, 1/4], matching [8, 9]) in channel a ∈ {x, z} at ordering wavevector Q is
1 X iQ·(x−y) a a
e
⟨Sx Sy ⟩β,L ,
L→∞ L2d
x,y∈Λ

m2a (β) := lim inf

(3)

L

with Q = (π, . . . , π) for Néel order (m2N := m2z ) in HAF and Q = 0 for transverse XY/BEC order
(m2xy := m2x = m2y ) in (1).

1.2

Statement of Main Results

Theorem 1.1 (Optimal Cutoff-Weight Quantum Infrared Sum Rule and √
Concavity). Let
p d ≥ 2,

1
1
∆ ≥ 0, and β ∈ (0, ∞]. Define the Falk–Bruch
function
g
(B,
C;
β)
:=
βBC
coth
FB
2
2 βC/B
√
(with T → 0 limit gFB (B, C; ∞) = 12 B0 C where B0 = limβ→∞ βB).
(a) Isotropic Heisenberg antiferromagnet (∆ = 1, HAF = Sx · Sy ): For every α ≥ 0 and every
nonnegative measurable weight W : [−1, 1] → [0, ∞) satisfying W (u) ≥ max(0, α − u),
P

W (−1) m2N (β)

3
4 α + e(β)

≥

3

−1

where βBkAF = 2d(1 + γ(k))


−

Z
[−π,π]d

AF
W (γ(k)) gFB
(γ(k); β)

dk
,
(2π)d

(4)

and CkAF = 4d
3 (1 − γ(k)) e(β).

(b) Quantum XY and easy-plane XXZ (∆ ≥ 0, Hamiltonian (1)): The longitudinal correlation
satisfies ezz (β, ∆) = −⟨S0z Sez1 ⟩ ≥ 0 for all β > 0 and ∆ ≥ 0. For every α ≥ 0 and every
nonnegative weight W (u) ≥ max(0, α + u) on [−1, 1],
α exy (β, ∆)
+
−
4
2

W (1) m2xy (β) ≥

−1

where βBkxx = 2d(1 − γ(k))


Z
[−π,π]d

xx
W (γ(k)) gFB
(γ(k); β)

dk
,
(2π)d

(5)

and Ckxx = d (1 + ∆γ(k))exy + 2(∆ + γ(k))ezz .


Wα (u) = max(0, α∓
(c) Concavity and exact optimality criteria: Taking the extremal cutoff weight
R
dk
u) (so Wα (∓1) = 1 + α), the unnormalized margin M (α) := R(α) − Wα (γ(k))gFB (k) (2π)
d
is C 1 on [0, ∞), strictly concave on [0, 1], and affine on [1, ∞), with
M ′ (α) =

1
−
4

Z
{∓γ(k)>−α}

gFB (γ(k); β)

dk
,
(2π)d

m′ (α) =

(1 + α)M ′ (α) − M (α)
, (6)
(1 + α)2

where m(α) := M (α)/(1 + α) is the normalized condensate lower bound. Consequently:
• At
any KLS critical threshold (M (0) = 0), α = 0 is strictly suboptimal if and only if
R
dk
1
′
{∓γ>0} gFB (k) (2π)d < 4 (equivalently M (0) > 0). Away from threshold (M (0) > 0),
m(α) strictly improves KLS near α = 0 whenever M ′ (0) > M (0).
• Whenever M ′ (0) > 0 > M ′ (1), M (α) admits a unique global maximizer α∗ ∈ (0, 1)
strictly dominating both KLS (α = 0) and DLS (α → ∞).
• By Chebyshev’s association inequality on D0 = {∓γ > 0}, a sufficient condition
for
p
1
′
M (0) > 0 whenever M (0) ≥ 0 is R(0) ≤ 4 cd , where cd := E[|γ(k)|] ∼ 1/(πd)
(c2 ≈ 0.4053, c3 ≈ 0.3341, c4 ≈ 0.2863, c5 ≈ 0.2557).
Theorem 1.2 (Exact (2d + 1)-Site Spin-1/2 XXZ Star Spectrum and Universal λ-Convexity

P
(d)
y y
x x
z z
Bound). Let Hstar (λ) = 2d
j=1 −(S0 Sj + S0 Sj ) + λS0 Sj denote the (2d + 1)-site spin-1/2 XXZ
star Hamiltonian on a central site 0 coupled to 2d shell neighbors.
3


(a) Exact closed-form ground-state energy and level crossing: For every integer d ≥ 1 and every

(d)
λ ≥ 0, the exact ground-state energy per bond eXXZ
star (d, λ) := −E0 Hstar (λ) /(2d) is
p

2

 λ + λ + 4d(d + 1) ,


8d
eXXZ
p
star (d, λ) = 
2
2


 λ + λ (2d − 1) + 8d ,

8d

0 ≤ λ ≤ 1,

(7)

λ ≥ 1,

exhibiting an exact ground-state level crossing between total-S z sectors M = ± 21 (0 ≤ λ ≤ 1)
and M = ±(d − 12 ) (λ ≥ 1) at the isotropic Heisenberg point λ = 1, where both branches meet
d+1
at eXXZ
star (d, 1) = 4d .
(b) Universal closed-form λ-convexity bound at T = 0: For every d ≥ 2 and any rigorous
1
variational lower bound eLB
XY ≥ 4 on the quantum XY ground-state bond energy, convexity at
the kink λ = 1 yields the square-root-free universal bound
0 ≤ ezz (T = 0, ∆ = 0) = −⟨S0z Sez1 ⟩XY
T =0 ≤

d+1
1
− eLB
,
XY ≤
4d
4d

(8)

d+1
and whenever eLB
XY ≤ 2(2d+1) (satisfied by all d ∈ {2, 3, 4, 5} variational bounds in Table 2),

LB
λ = 1 is the unique global minimizer over all λ > 0 of eXXZ
star (d, λ) − eXY /λ. More generally,

LB
for any 0 ≤ ∆ < 1, ezz (T = 0, ∆) ≤ d+1
4d − eb (∆) /(1 − ∆).

(c) Finite-temperature λ-convexity and interval monotonicity: For all β > 0 and λ > 0,
0 ≤ ezz (β, 0) ≤

ϕ(β, λ) − ϕ(β, 0)
.
dβλ

(9)

Since β 7→ ϕ(β, ∆)/β is monotonically nonincreasing for every ∆ ≥ 0, on any compact
inverse-temperature subinterval [βa , βb ] ⊂ (0, ∞) one has the uniform bound
1 ϕUB (βa , λ) ϕLB (βb , 0)
ezz (β , 0) ≤
−
dλ
βa
βb
′

!

∀ β ′ ∈ [βa , βb ].

(10)

Theorem 1.3 (Machine-Checked Full Half-Line Finite-T Thresholds). For every benchmark in
Table 1, the AST-audited zero-float exact-Q verifier sr c/ ve ri fy _z er o_ fl oa t. py (with
complete intermediate bounds tabulated in Appendix Table 3) certifies strictly positive spontaneous
long-range order m2Q (β ′ ) > 0 for all inverse temperatures β ′ ∈ [βcert , ∞) (all temperatures 0 ≤ T ≤
−1
Tcert = βcert
), establishing:
1
20
25
= 0.250000,
TcAF (d = 4) ≥
≥ 0.689655, TcAF (d = 5) ≥
≥ 1.136363,
4
29
22
100
100
10
TcXY (d = 3) ≥
≥ 0.584795, TcXY (d = 4) ≥
≥ 0.990099, TcXY (d = 5) ≥
≥ 1.428571.
171
101
7
TcAF (d = 3) ≥

Every certified threshold strictly exceeds both same-energy and classical-energy DLS (α → ∞) and
KLS (α = 0) baselines computed reproducibly in sr c/ co mp ut e_ ba se li ne s. py (Table 1).
Theorem 1.4 (Machine-Checked T = 0 Condensates and Continuous 2D XXZ LRO Window). At
T = 0, the zero-float exact-Q verifier certifies all 8 ground-state benchmarks in Table 2 (intermediate
bounds in Appendix Table 3). In particular:
(a) For the 2D spin-1/2 quantum XY model (∆ = 0), the transverse condensate satisfies m2xy ≥
0.018310, yielding a +20.9% pure cutoff-weight gain over same-energy KLS (0.015141) and a
+59.2% total improvement over KLS (1988 PRL [9], 0.0115).
4


Table 1: Group A (Finite-T Critical Temperature Lower Bounds, Full Half-Line
−1
[βcert , ∞) Certified).
Exact-Q certified thresholds Tcert = βcert
(truncated downward,
floor) from results/zero_float_report.json compared against reproducible baselines from
src/compute_baselines.py (results/baselines.json): same-energy DLS (α → ∞) and KLS
(α = 0) use identical cluster and Theorem 1.2 ezz inputs to isolate the pure cutoff-weight gain;
classical-energy XY baselines (ezz ≤ 1/4) are shown in parentheses. “Sub.” is the number of
certified subintervals covering [βcert , ∞).
Model

d

Same-E DLS (raw)

Same-E KLS (raw)

βcert

Tcert (Ours)

α

Pure Cutoff Gain

Sub.

min m2Q

S = 12 Heis AF
S = 12 Heis AF
S = 12 Heis AF
S = 12 Quantum XY
S = 12 Quantum XY
S = 12 Quantum XY

3
4
5

fails (0)
0.29118
1.07572

0.15663
0.47241
0.82360

4
29/20
22/25

1/4 = 0.250000
20/29 ≥ 0.689655
25/22 ≥ 1.136363

1/4
1/2
1/2

+59.6%
+46.0%
+5.6%

1
1
1

0.000319
0.001017
0.000765

3
4
5

0.43821 (0.02803)
0.94453 (0.91290)
1.39312 (1.37730)

0.51519 (0.48171)
0.82437 (0.80741)
1.18701 (1.17295)

171/100
101/100
7/10

100/171 ≥ 0.584795
100/101 ≥ 0.990099
10/7 ≥ 1.428571

1/2
3/4
3/4

+13.5% (20.9× raw)
+4.8% (+8.5% raw)
+2.5% (+3.7% raw)

6
4
3

0.000753
0.000790
0.000461

Table 2: Group B (Zero-Temperature T = 0 Spontaneous Condensates and Continuous
2D XXZ LRO Window). Exact-Q certified bounds from results/zero_float_report.json
(lower bounds eLB , m2Q truncated downward; upper bounds eUB rounded upward). Same-energy
KLS (α = 0) baselines from results/baselines.json isolate the pure cutoff-weight gain; classical/published references (KLS 1988 PRL [9], Kubo–Kishi 1988 PRL [10], Nishimori et al. 1989 [12])
are reported alongside.
Model (T = 0)

d

Same-E KLS (α = 0)

Classical / Published Ref.

α

S = 12 Quantum XY (∆ = 0)
3
S = 12 XXZ (∆ ∈ [0, 20
])

2
2

0.015141
—

0.011500 [9]
∆ < 0.13 [10]; ∆ < 0.20 [12]

3/10
3/10

0.264634 0.294955
3 continuous subint.

S = 12 Heis AF
S = 12 Quantum XY
S = 12 Heis AF
S = 12 Quantum XY
S = 12 Heis AF
S = 12 Quantum XY

3
3
4
4
5
5

0.009227
0.067708
0.026868
0.082638
0.037989
0.090893

0.000871 (eLB = 14 )
0.050272 (raw ezz = 14 )
0.025380 (eLB = 14 )
0.071854 (raw ezz = 14 )
0.037076 (eLB = 14 )
0.082343 (raw ezz = 14 )

3/10
1/5
3/10
1/5
1/5
1/5

0.275069
0.256483
0.254464
0.251116
0.252740
0.250683

eLB

eUB

0.333334
0.288676
0.312500
0.279509
0.300000
0.273862

Ours (Exact-Q)

Pure Cutoff Gain

2 ≥ 0.018310
mxy
2 ≥ 0.000645)
∆ ≤ 0.15 (mxy

+20.9% (+59.2% vs. [9])
+15.4% vs. [10]

2 ≥ 0.014389
mN
2 ≥ 0.071335
mxy
2 ≥ 0.032624
mN
2 ≥ 0.085995
mxy
2 ≥ 0.043343
mN
2 ≥ 0.093973
mxy

+55.9%
+5.4% (+41.9% raw)
+21.4%
+4.1% (+19.7% raw)
+14.1%
+3.4% (+14.1% raw)

(b) For the 2D spin-1/2 easy-plane XXZ model (1), transverse LRO holds uniformly across the
3
entire continuous anisotropy interval 0 ≤ ∆ ≤ 20
= 0.15 with m2xy (∆) ≥ 0.000645 > 0,
improving Kubo and Kishi’s (1988 PRL [10]) ∆ < 0.13 window by +15.4% with a fully
zero-float continuous-interval certificate (while remaining narrower than Nishimori et al.’s
1989 numerical-cluster bound ∆ < 0.20 [11, 12]).
(c) In d ∈ {3, 4, 5}, the certified T = 0 condensates strictly exceed same-energy KLS (α = 0) by
+55.9% (3D Heis AF), +5.4% (3D XY), +21.4% (4D Heis AF), +4.1% (4D XY), +14.1%
(5D Heis AF), and +3.4% (5D XY), with total gains over classical ezz ≤ 1/4 KLS reaching
+41.9% in 3D XY.

2

Proof of Theorem 1.1: Optimal Cutoff-Weight Quantum Infrared
Sum Rule

2.1

Reflection Positivity, Longitudinal Sign, and Gaussian Domination

Lemma 2.1 (Reflection Positivity and Non-Positivity of ⟨S0z Sez1 ⟩). For every even L, β > 0, and
∆ ≥ 0, the XXZ Hamiltonian (1) satisfies:
(i) ⟨S0z Sez1 ⟩β,L ≤ 0, i.e. ezz,L (β, ∆) = −⟨S0z Sez1 ⟩β,L ≥ 0.
x ) (with
(ii) For every nonzero k ∈ Λ∗L \ {0}, the Duhamel two-point function Bkxx := (Skx , S−k
β
R
P
Ska = L−d/2 x eik·x Sxa and (A, B)β = 01 ⟨esβH Ae−sβH B⟩ ds) satisfies

Bkxx ≤

1
.
2βd 1 − γ(k)
5

(11)


In the isotropic AF frame (∆ = 1, HAF =

P

Sx · Sy ), for every k ̸= (π, . . . , π),

z
BkAF := (Skz , S−k
)β ≤

1
.
2βd 1 + γ(k)

(12)

x

Proof. Let Ux := y∈B eiπSy be the unitary π-rotation around S x on the odd sublattice B. For
y ∈ B, Ux Syx Ux−1 = +Syx , Ux Syy Ux−1 = −Syy , and Ux Syz Ux−1 = −Syz , while spins on A are fixed. Since
every nearest-neighbor bond connects A to B,
Q

e (∆) := Ux H (∆)U −1 =
H
ΛL
ΛL
x

X 


−Sxx Syx + Sxy Syy − ∆ Sxz Syz .

(13)

⟨x,y⟩∈EL

For any hyperplane P bisecting a layer of bonds of ΛL into halves Λ+ ∪ Λ− with spatial reflection
R : Λ+ → Λ− , define the anti-linear reflection Θ(O) := R(O) by complex conjugation in the
standard S z basis (where S x = +S x , S y = −S y , S z = +S z ). Every bond (x, R(x)) crossing P
contributes
y
x
z
−Sxx SR(x)
+ Sxy SR(x)
− ∆ Sxz SR(x)
= −Sxx Θ(Sxx ) − Sxy Θ(Sxy ) − ∆ Sxz Θ(Sxz ).

Because ∆ ≥ 0, every cross-plane term has a non-positive coefficient multiplying Cα ⊗ Θ(Cα ). By
e (∆) is reflection positive across P : ⟨O Θ(O)⟩ ≥ 0 for all O
Theorem 2.1 of [3], the Gibbs state of H
ΛL
e
H
z
z
supported on Λ+ . Choosing P to bisect (0, e1 ) and taking O = S0z yields ⟨S0z Sez1 ⟩H
e = ⟨S0 Θ(S0 )⟩H
e ≥
z
z
z
z
z
z
z
0. Undoing Ux flips Se1 7→ −Se1 while fixing S0 , giving ⟨S0 Se1 ⟩HΛ (∆) = −⟨S0 Se1 ⟩H
e ≤ 0.
L

For (ii), write − ⟨x,y⟩ Sxx Syx = 12 ⟨x,y⟩ (Sxx − Syx )2 − d4 Ld and perturb the bond-difference
P
terms by an arbitrary real field {hx }x∈ΛL via 12 ⟨x,y⟩ (Sxx − Syx + hx − hy )2 while keeping all other
terms in (13) unchanged. Reflection positivity across all bond-bisecting planes yields the Gaussian
domination inequality ZΛL (h) ≤ ZΛL (0) [3, 5]; expanding to second order in h in Fourier space
yields (11), and applying the staggered sublattice π-rotation around S z at ∆ = 1 yields (12).
P

2.2

P

Exact Double Commutators and the Falk–Bruch Bound

Lemma 2.2 (Exact Double Commutators). For the periodic spin-1/2 XXZ Hamiltonian (1) with
x ]⟩
∆ ≥ 0 and any k ∈ Λ∗L , Ckxx := ⟨[[Skx , HΛL (∆)], S−k
β,L equals
Ckxx = d 1 + ∆ γ(k) exy,L (β, ∆) + 2d ∆ + γ(k) ezz,L (β, ∆).


(14)

In particular, at ∆ = 0 (Quantum XY), Ckxx = d exy,L + 2d γ(k) ezz,L ; at ∆ = 1 in the isotropic
HAF frame, CkAF = 4d
3 (1 − γ(k)) eL (β).
Proof. For a single bond h01 = −(S0x S1x + S0y S1y ) + ∆S0z S1z , [S0x , h01 ] = −iS0z S1y − i∆S0y S1z , whence
[[S0x , h01 ], S0x ] = S0y S1y − ∆S0z S1z ,

[[S0x , h01 ], S1x ] = −S0z S1z + ∆S0y S1y .

By translation, lattice-reflection, and U (1) spin-rotation invariance around S z , ⟨S0y Sey1 ⟩ = 12 exy,L
and −⟨S0z Sez1 ⟩ = ezz,L . Summing over all 2d directed nearest neighbors with Fourier phases 1 and
e±ikj yields (14).

2.3

Proof of the Cutoff-Weight Sum Rule and Concavity

a ⟩
Proof of Theorem 1.1. Let Gk := ⟨Ska S−k
β,L ≥ 0 (a = z in HAF , a = x in (1)). By Fourier
inversion on ΛL ,

1 X
1
Gk = ⟨(S0a )2 ⟩ = ,
d
L k∈Λ∗
4

1 X
γ(k) Gk = ⟨S0a Sea1 ⟩.
Ld k∈Λ∗

L

L

6


Taking the linear combination α∓γ(k) gives L1d k∈Λ∗ (α∓γ(k))Gk = RL (α; β), where RAF (α; β) =
L
1
1
1
1
+
and
R
(α;
β)
=
+
(β,
∆).
Since
Gk ≥ 0 and W (u) ≥ max(0, α ∓ u) on [−1, 1],
α
e(β)
α
e
xy
XY
4
3
4
2
P

RL (α; β) ≤

GQ
1 X
1 X
W
(γ(k))
G
=
W
(∓1)
+
W (γ(k)) Gk .
k
Ld k∈Λ∗
Ld
Ld k̸=Q

(15)

L

By the
p Falk–Bruch inequality [4, 3], for every k ̸= Q, Gk ≤ gFB (Bk , Ck ; β) = Bk · y coth y with
1
y = 2 βCk /Bk . Writing gFB explicitly shows ∂C gFB > 0 (since y 7→ y coth y is strictly increasing
on (0, ∞)) and ∂B gFB = 12 y coth y + 12 y 2 csch2 y > 0. Substituting (11)–(12) and (14) into (15) and
taking L → ∞ (with the Riemann sums converging to the integrable Brillouin-zone integral since
the singularity at k = Q is O(|k − Q|−2 ) for T > 0, d ≥ 3 and O(|k − Q|−1 ) for T = 0, d ≥ 2)
proves (4) and (5).
For part (c), take Wα (u) = max(0, αR∓ u). Since {γ(k) = ±α} has Lebesgue measure zero in
dk
[−π, π]d , differentiating M (α) = R(α) − {∓γ>−α} (α ∓ γ(k))gFB (γ(k)) (2π)
d yields (6). Because the
′
integration domain strictly expands with α ∈ [0, 1] and gFB > 0, M (α) is strictly decreasing on [0, 1]
and constant on [1, ∞) (where {∓γ > −α} = [−π, π]d ). Thus M is strictly concave on [0, 1] and
affine on [1, ∞), so if M ′ (0) > 0 > M ′ (1) there is a unique maximizer α∗ ∈ (0, 1) of M . The quotient
rule immediately gives m′ (α) = ((1 + α)M ′ (α) − M (α))/(1 + α)2 , so m′ (0) > 0 ⇐⇒ M ′ (0) > M (0)
(reducing to M ′ (0) > 0 at any KLS threshold M (0) = 0).
Finally, on the half-zone D0 := {∓γ(k) > 0} (normalized volume 12 ), both |γ(k)| and gFB (γ(k); β)
are strictly increasing functions of |γ(k)| (for Heisenberg AF, βBk ∝ (1 + γ)−1 and Ck ∝ 1 − γ
both increase as −γ ↑ 1; for XY and easy-plane XXZ with ∆ ≥ 0, βBk ∝ (1 − γ)−1 and
Ck = d[(1 + ∆γ)exy + 2(∆ + γ)ezz ] both increase as γ ↑ 1). Applying Chebyshev’s association
dk
inequality on (D0 , 2 (2π)
d ) gives
Z
D0

|γ(k)| gFB (k)

dk
>
(2π)d

 Z

2

|γ(k)|

D0

dk
(2π)d

Z
D0

gFB (k)

dk
= cd
(2π)d

Z
D0

1
where cd := E[|γ(k)|]. Since Var(γ) = 2d
, the central limit theorem gives cd =

q

gFB (k)

q

dk
,
(2π)d

2
−3/2 ) =
π σ + O(d

1
−3/2 ), with exact numerical values c = 4 ≈ 0.405284, c ≈ 0.334141, c ≈ 0.286300, and
2
3
4
πd +O(d
π2
R

c5 ≈ 0.255653 (computed in src/compute_baselines.py). Whenever M (0) ≥ 0 (so

D0 |γ|gFB ≤
R(0)
1
1
′
R(0)) and R(0) ≤ 4 cd , Chebyshev’s inequality yields M (0) > 4 − cd ≥ 0. Even when R(0) > 14 cd ,
R
direct evaluation of M ′ (0) = 14 − D0 gFB confirms M ′ (0) > 0 and m(α∗ ) > max(m(0), m(∞))

across all 14 benchmarks in Tables 1–2 (Figure 1).

3

Proof of Theorem 1.2: Exact (2d + 1)-Site XXZ Star Spectrum
and λ-Convexity

3.1

Exact Diagonalization of the (2d + 1)-Site Spin-1/2 XXZ Star

Proof of Theorem 1.2(a). Let J :=

j=1 Sj be the total spin of the 2d shell sites. Then

P2d

1
(d)
Hstar (λ) = −(S0x J x + S0y J y ) + λS0z J z = − (S0+ J − + S0− J + ) + λS0z J z ,
2
which commutes with J2 (J ∈ {0, 1, . . . , d}) and Mtot = S0z + J z . Fixing (J, Mtot ):
• If |Mtot | = J + 12 , the 1 × 1 polarized state has eigenvalue + 12 λJ ≥ 0, never minimal for λ ≥ 0.
• If |Mtot | ≤ J − 12 , write Mtot = m+ 12 with m ∈ {−J, . . . , J −1}. In {| ↑0 ; J, m⟩, | ↓0 ; J, m+1⟩},
HJ,m (λ) =

1
2 λm

− 12

− 12

J(J + 1) − m(m + 1)

p

7

p

J(J + 1) − m(m + 1)
− 12 λ(m + 1)

!

,


(a) Exact-ℚ Polynomial Envelope (3D Heis AF, T = 14 )
Singular-subtracted integrand

1.0
0.8
0.6
0.4
0.2
0.0

−1.00 −0.75 −0.50 −0.25 0.00 0.25 0.50 0.75
Lattice structure factor u = γ(k) ∈ [−1, 1]

(b) Concave Dominance of Optimal Cutoff α * > 0

0.010

Lower bound on condensate mQ2 (β)

Exact remainder f u
Certified ℚ-envelope Q u ≥ f u
Nonnegative slack Q24 − fAF ≥ 0
Cutoff kink u = α = 14

1
AF( ; β = 4, α = 4 )
24( )
AF( )

0.005

OPT α *

0.000

−0.005
−0.010
KLS (α = 0): fails

−0.015
−0.020

3D Heis AF (T = 1/4 = 0.250)
3D Quantum XY (T = 100/171 ≈ 0.585)
DLS limit (α → ∞): 3D Heis (fails)
DLS limit (α → ∞): 3D XY (fails)

−0.025

1.00

0.0

0.5

1.0

1.5

2.0

Cutoff parameter α (0 = KLS, ∞ = DLS)

2.5

Figure 1: Cutoff-weight mechanism and exact-Q polynomial envelope. (a) Singularsubtracted finite-T Falk–Bruch remainder fAF (u; β = 4, α = 14 ) (solid blue) and certified degree-24
rational upper envelope Q24 (u) ≥ fAF (u) (dashed red) on [−1, 1]. (b) Condensate lower bound
m2Q (α) versus cutoff parameter α at T = 1/4 (3D Heis AF) and T = 100/171 (3D Quantum XY):
both classical endpoints α = 0 (KLS) and α → ∞ (DLS) fail (m2Q < 0), while interior α∗ > 0
certifies strictly positive LRO.
with lower eigenvalue EJ,m (λ) = − λ4 − 14 λ2 (2m + 1)2 + 4(J(J + 1) − m(m + 1)). Setting
x := 2m + 1 ∈ {−(2J − 1), . . . , 2J − 1} and substituting 4m(m + 1) = x2 − 1 gives the exact
algebraic identity (Lean Theorem 1):
p

λ2 x2 + 4 J(J + 1) − m(m + 1) = (2J + 1)2 + (λ2 − 1) x2 .


(16)

For every λ ≥ 0, (16) increases strictly in J, so the minimum occurs at J = d. The sign of
λ2 − 1 selects the optimal sector x (Lean Theorems 2–4): for 0 ≤ λ ≤ 1, |x| = 1 gives radicand
λ2 + 4d(d + 1); for λ ≥ 1, |x| = 2d − 1 gives λ2 (2d − 1)2 + 8d. At λ = 1, both branches meet at
P
(d)
d+1
eXXZ
star (d, 1) = 4d (Anderson’s star bound [1]). Since HΛL (λ) =
x∈A Hstar,x (λ) covers every bond
once, eb (T = 0, λ) ≤ eXXZ
star (d, λ) for all d ≥ 1, λ ≥ 0.

3.2

Proof of the Universal λ-Convexity Bounds

Proof of Theorem 1.2(b)–(c). On every finite torus ΛL , the ground-state energy
D

E0,L (λ) = min ψ HΛL (0) + λ
∥ψ∥=1

X

Sxz Syz ψ

E

⟨x,y⟩

is concave in λ, so eb,L (T = 0, λ) = −E0,L (λ)/(dLd ) is convex in λ with subgradient ezz,L (T =
0, λ) = −⟨S0z Sez1 ⟩λ ≥ 0 (Lemma 2.1(i)). For every 0 ≤ ∆ < λ, finite-volume convexity gives
ezz,L (T = 0, ∆) ≤

LB
eXXZ
eb,L (T = 0, λ) − eb,L (T = 0, ∆)
star (d, λ) − eb,L (∆)
≤
,
λ−∆
λ−∆

1
which passes verbatim to every T = 0 thermodynamic limit point. At ∆ = 0 with e0 := eLB
XY ≥ 4 ,
d+1
evaluating at λ = 1 proves (8) unconditionally. Whenever e0 ≤ 2(2d+1)
, q(λ) := (eXXZ
star (d, λ) − e0 )/λ
4d(d+1)
1
satisfies q ′ (λ) = 8dλ
2 8de0 − √ 2

< 0 on (0, 1), while on [1, ∞) convexity of eXXZ
star and the
λ +4d(d+1)
2
2d −d+1
1
right derivative ∂λ+ eXXZ
star (d, 1) = 4d(2d+1) > 4d ≥ q(1) (Lean Theorem 5) imply q(λ) > q(1) for all


λ > 1 (Figure 2).

8


LB)
(b) Unique Global Minimum at λ = 1 (−czz ≤ d4+d1 − eXY

= 2 (estar(1) = 3/8)
= 3 (estar(1) = 4/12)
d = 4 (estar(1) = 5/16)
d = 5 (estar(1) = 6/20)
Exact level crossing λ = 1
2D λ-convexity secant (slope 0.1104)

d

d

0.55
0.50
0.45
0.40
0.35
0.30
0.25

= 2: min = 0.1104 at λ = 1
= 3: min = 0.0769 at λ = 1
d = 4: min = 0.0614 at λ = 1
d = 5: min = 0.0493 at λ = 1
Trivial Cauchy-Schwarz bound 1/4 = 0.25

d

0.60

Upper bound on −czz = −⟨S0zSez1⟩XY
T=0

XXZ(d, λ)
Exact star bond energy bound estar

(a) Exact (2d + 1)-Site XXZ Star Spectrum & Kink at λ = 1

0.0

0.5

1.0

1.5

XXZ anisotropy parameter λ

2.0

0.25

d

0.20
0.15
0.10
0.05
0.5

1.0

1.5

Auxiliary anisotropy parameter λ > 0

2.0

Figure 2: Exact (2d + 1)-site spin-1/2 XXZ star spectrum and λ-convexity. (a) Exact bond
energy eXXZ
crossing at λ = 1 and the 2D λ-convexity
star (d, λ) for d = 2, 3, 4, 5, showing the exact level

LB /λ versus λ > 0, showing the unique global
secant. (b) Auxiliary secant bound eXXZ
(d,
λ)
−
e
star
XY
minimum at λ = 1.
At finite β > 0, convexity of λ 7→ ϕL (β, λ) with ∂λ ϕL (β, λ) = dβezz,L (β, λ) gives (9). Since
ϕL (β, ∆) = sL (β, ∆) + β∂β ϕL (β, ∆) where sL (β, ∆) ≥ 0 is the von Neumann entropy per site,
∂β (ϕL (β, ∆)/β) = −sL (β, ∆)/β 2 ≤ 0. Passing to L → ∞, β 7→ ϕ(β, ∆)/β is monotonically
nonincreasing, yielding (10) for all β ′ ∈ [βa , βb ].

4

Cluster Free-Energy Sandwiches and Exact-Q Certification Architecture

Every spectral, thermodynamic, and Brillouin-zone integral bound is exported as an explicit rational
certificate in certificates/quantum_cutoff_certs.json (599.2 KB) and independently verified
by src/verify_zero_float.py, which enforces a self-AST zero-float audit (float_literals = 0,
float_refs = 0, stdlib-only imports) and exports directed decimal bounds (floor for lower bounds,
ceiling for upper bounds) to results/zero_float_report.json.

4.1

Thermal Free-Energy Sandwiches and Exact Cluster Certificates

By convexity of β 7→ ϕ(β, ∆), for any 0 ≤ β0 < β and any rigorous bounds ϕLB (β), ϕUB (β0 ),
eb (β, ∆) =

ϕLB (β, ∆) − ϕUB (β0 , ∆)
1
∂β ϕ(β, ∆) ≥
,
d
d(β − β0 )

(17)

and eb (β ′ , ∆) ≥ eb (β, ∆) for all β ′ ≥ β. We certify ϕUB and ϕLB as follows:
1. Closed-form star and 2d-matching dimer upper bounds (all d ≥ 2): From HΛL (λ) ≥
−dLd eXXZ (d, λ) we get ϕ(β, λ) ≤ log 2 + dβeXXZ
star (d, λ). Alternatively, decomposing HΛL (λ) =
P2d star
H
into
2d
disjoint
dimer
matchings
and
applying the Lie–Trotter formula together with
j=1 j
−β

P2d

H

2d
−2dβHj )1/(2d) ,
j=1 j ) ≤
the Schatten–Hölder trace inequality [13, 15] gives Tr(e
j=1 (Tr e
hence ϕ(β, λ) ≤ 12 log Tr2 (e−2dβhbond (λ) ), whose four eigenvalues { λ4 , λ4 , − λ4 ± 21 } are exact
rationals.

Q

2. 3D two-tiling 2 × 2 × 2 cube upper bound via Ostrowski–Weyl integer congruence:
On ΛL (4 | L), partitioning EL into two disjoint tilings of 2 × 2 × 2 cubes (8 sites, 12
bonds each) gives HΛL = Heven + Hodd . Applying the Golden–Thompson inequality [6, 16]
9


Tr(e−β(Heven +Hodd ) ) ≤ Tr(e−βHeven e−βHodd ) followed by Hilbert–Schmidt Cauchy–Schwarz
gives

1
(18)
ϕ(β, λ) ≤ log Trcube e−2βHcube (λ) .
8
The cube Hamiltonian Hcube (λ) splits into 9 S z -blocks (five unique by spin-flip symmetry, of
dimensions 1, 8, 28, 56, 70, verified explicitly in verify_zero_float.py). For each block Hb ,
we store an integer-scaled approximate orthogonal eigenbasis Qb ∈ Zm×m /S (S = 105 ) and
diagonal Db . In pure integer arithmetic, the verifier checks the Gershgorin shift c ≥ 0 with
Hb + cI ⪰ 0, computes η = ∥QTb Qb − I∥1 < 1 and τ = ∥QTb Hb Qb − Db ∥1 , and certifies every
eigenvalue via Ostrowski–Weyl congruence:
λi (Hb ) ≥

db,i − τ − 2cη
1+η

(i = 1, . . . , m).

(19)

Indeed, Hb + cI ⪰ 0 and ∥Qb x∥22 ≤ (1 + η)∥x∥22 give λi (QTb (Hb + cI)Qb ) ≤ (1 + η)λi (Hb + cI)
by Courant–Fischer, while Weyl’s theorem on QTb (Hb + cI)Qb = (Db + cI) + (QTb Hb Qb −
Db ) + c(QTb Qb − I) gives λi (QTb (Hb + cI)Qb ) ≥ db,i + c − τ − cη, proving (19).
3. 3D 2 × 2 × 2 cube Bogoliubov–Peierls lower bound via cube symmetrization and
pure-integer Löwdin orthogonalization: On a single disjoint tiling of ΛL by 2×2×2 cubes
P
(8 sites, 12 internal bonds, and 12 external inter-cube bonds per cube), let ρ = ri=1 pi |ui ⟩⟨ui |
be any cube density matrix with site-averaged ordering magnetization m := 18 Tr(ρMcube )
P
P
(Mcube = 7u=0 ϵu Suz with ϵu = (−1)ux +uy +uz for Heisenberg AF, and Mcube = 7u=0 Suz in
the rotated x ↔ z basis for XY). Define the (Z/2Z)3 -symmetrized density matrix
ρ̄ :=

1
8

X

Ug ρ Ug† ,

g∈(Z/2Z)3

where Ug acts by cube reflections along the three coordinate axes (composed with global
Q
spin flip u (2Sux ) on odd-parity reflections for Heisenberg AF, and pure spatial reflections
P
for rotated XY). Then: (i) S(ρ̄) ≥ S(ρ) = − ri=1 pi log pi by concavity of von Neumann
entropy; (ii) Tr(ρ̄Hcube ) = Tr(ρHcube ) by cube invariance; (iii) transverse magnetizations
vanish (Tr(ρ̄Sux,y ) = 0 for Heisenberg AF since each ρ-block has fixed S z , and Tr(ρ̄Sux,y ) = 0 for
rotated XY since each ρ-block has fixed S z -parity while Sux,y flips parity); and (iv) transitivity
of (Z/2Z)3 on the 8 vertices forces uniform vertex magnetization ϵu Tr(ρ̄Suz ) ≡ m (AF) or
Tr(ρ̄Suz ) ≡ m (rotated XY). Evaluating the Gibbs variational principle on the product state
N
12 2
3 2
c ρ̄c (with 12 external bonds per 8-site cube contributing − 8 m = − 2 m per site to
3
⟨H⟩/L ) yields
!
r
X
1
3
ϕ(β) ≥
(20)
−
pi log pi − β Tr(ρHcube ) + βm2 ,
8
2
i=1
1
and at T = 0 (r = 1, S(ρ) = 0), eb (T = 0) ≥ 24
(− Tr(ρHcube ) + 12m2 ) (note that 32 βm2
1
stands outside the 8 prefactor!). To avoid rational Gram–Schmidt bit-growth, we store
r = 48 (r = 1 at T = 0) integer-scaled columns Q = Vint /S (S = 105 ) inside distinct
orthogonal symmetry blocks, verify η = ∥QT Q − Ir ∥1 < 14 in pure integer arithmetic, and
invoke Löwdin symmetric orthogonalization U = Q(QT Q)−1/2 : the columns ui are exactly
√
orthonormal with ∥ui − qi ∥2 ≤ ϵu := 1 + η((1 − η)−1/2 − 1), yielding exact-Q enclosures
√
|⟨ui |A|ui ⟩ − ⟨qi |A|qi ⟩| ≤ ϵu (1 + 1 + η)∥A∥1 for A ∈ {Hcube , Mcube }.

4. 4D and 5D closed-form 2-site dimer Bogoliubov–Peierls lower bound: Tiling Zd with
disjoint 2-site dimers (1 internal and 2d
gives exact
q − 1 external bonds) and applying a field h q

1
closed-form eigenvalues { 41 , 41 , − 41 ± h2 + 14 } (Heisenberg AF) and {0, 12 , − 41 ± h2 + 16
}
(Quantum XY), with exact dimer reflection symmetry enforcing equal vertex magnetizations.

10


5. 2D weighted 3 × 3 cluster PSD upper bound and 3 × 3 variational lower bound:
Covering Z2 by all translates of a 3×3 block (9 sites) with weight win = 1 on the 4 inner bonds
touching the center and wout = 12 on the 8 perimeter bonds covers horizontal and vertical
(1/2)

bonds symmetrically with total weight 8, proving eb (2D, ∆) ≤ −E0 (H3×3 (∆))/8. Across all 5
unique S z -blocks (dimensions 1, 9, 36, 84, 126), an integer-scaled inverse Cholesky factor Ub ∈
Zm×m /104 certifies Ub (Hb − λcert I)UbT strictly diagonally dominant in pure integer arithmetic
(hence Hb ≻ λcert I by Gershgorin), sharpening eUB
XY (2D) from the 5-site star 0.306186 to
0.294955. For eLB
(2D,
∆),
a
single
integer
trial
vector
|ψ⟩ ∈ Z256 on a disjoint 3 × 3 tiling (12
b
internal, 6 external bonds) explicitly computes per-site magnetizations mu = ⟨ψ|Suz |ψ⟩/∥ψ∥2
LB
and exact rational Rayleigh quotients eLB
b (0) = 0.264634 up to eb (0.15) = 0.268973.

4.2

Single-Polynomial Exact-Q Quadrature, Bessel Envelopes, and Continuous
2D XXZ

Isolating the leading infrared singularity at u = ∓1 reduces every d-dimensional Brillouin-zone
P
n
integral to a single degree-24 rational polynomial Q(u) = 24
n=0 qn u ∈ Q[u] certified on [−1, 1]:
• Finite T (d ∈ {3, 4, 5}): On [−1, α], the (1 + u) pole in Heisenberg AF cancels identically
(Lean Theorem 6):
AF
(α − u)gFB
(u) −

1
1
1+α
= −
+ βd(α − u)(1 − u)eUB ψ(y(u)),
2βd(1 + u)
2βd 9

(21)

y−1)
6
where y(u)2 = 23 β 2 d2 (1 − u2 )eUB and ψ(y) := 3(y coth
= ∞
n=1 y 2 +n2 π 2 ∈ (0, 1] is strictly
y2
decreasing on [0, ∞) with ψ(0) = 1 (and symmetrically for Quantum XY using C(u) =
xx
deUB + 2d max(0, u)eUB
zz , which upper-bounds Ck = dexy + 2duezz via ezz ≥ 0 on u < 0 and
ezz ≤ eUB
zz on u ≥ 0). Integrating Q(u) ≥ f (u) yields

P

Z
[−π,π]d

Wα (γ(k)) gFB (γ(k); β)

24
X
dk
1+α
qn µd,n ,
≤
I
+
d
(2π)d
2βd
n=0

(22)

where µd,n ∈ Q are exact rational random-walk moments and Id is the d-dimensional Watson
integral [17, 7].
√
• Zero temperature T = 0 (d ∈ {2, 3, 4, 5}): Subtracting c0 / 1 ± u removes the inversesquare-root singularity identically (Lean Theorem 7), certifying
Z
[−π,π]d

where Jd :=

R

[−π,π]d

Wα (γ(k)) gFB (γ(k); ∞)

dk
(1 − γ(k))−1/2 (2π)
d =

24
X
dk
≤
c
J
+
qn µd,n ,
0
d
(2π)d
n=0

(23)

q R
d ∞ −1/2 −t
(e I0 (t))d dt.
π 0 t

Lemma 4.1 (Self-Contained Exact-Q Certification of Id and Jd ). For every d ≥ 2 and t > 0:
(i) Both gd (t) = (e−t I0 (t))d and hd (t) = t−1/2 (e−t I0 (t))d are completely monotone on (0, ∞),
hence strictly convex (gd′′ > 0, h′′d > 0).
(ii) For all t ≥ 16,

1
1
9
1
e I0 (t) ≤ √
1+
+
+ 3 ,
2
8t 128t
t
2πt
1
1
1
−t
2
and for all t ≥ 100, (e I0 (t)) ≤ 2πt (1 + 4t + 4t2 ).
−t


(24)

(iii) Consequently, composite trapezoid sums on [ϵ, T ] plus closed-form tail integrals of
q (24) on
√
√
√
[T, ∞) (and Joyce’s exact elliptic identity I3 = 3(18+12 2−10 3−7 6)/AGM(1, 1 − k32 )2
√ √
√
with k3 = (2 − 3)( 3 − 2) [7]) certify the directed upward bounds
I3 ≤ 1.5163860592,

I4 ≤ 1.2396410751,

I5 ≤ 1.1565229845,

J2 ≤ 1.2862211420,

J3 ≤ 1.1158833488,

J4 ≤ 1.0705131993,

11

J5 ≤ 1.0508009187.


Proof. For (i), e−t I0 (t) = π1 0π e−t(1−cos θ) dθ and t−1/2 = π −1/2 0∞ s−1/2 e−ts ds are Laplace transforms of positive measures on [0, ∞), hence completely monotone; products of completely monotone
functions remain completely monotone and therefore strictly convex. R
For (ii), substituting u = t(1 − cos θ) = 2t sin2 (θ/2) into e−t I0 (t) = π1 0π e−t(1−cos θ) dθ gives the
exact Poisson integral
R

R

e−t I0 (t) = √

1
1
·√
π
2πt

Z 2t
0


e−u u−1/2 1 −

u
2t

−1/2

du.

Split the integral at u = t (so v := u/(2t) ∈ [0, 12 ] on [0, t]):
• On [0, t] (0 ≤ v ≤ 12 ), Lean Theorem 10 (hankel_sqrt_inv_envelope) formally proves the
exact polynomial upper bound (1 − v)−1/2 ≤ 1 + 12 v + 38 v 2 + 58 v 3 . Extending the upper limit
R
yields
to ∞ and using π −1/2 0∞ e−u uk−1/2 du = (2k−1)!!
2k
1
√
π

1
75
9
+
.
+
2
8t 128t
512t3
0
√
R
• On q
[t, 2t], e−u u−1/2 ≤ e−t t−1/2 , while t2t (1 − u/(2t))−1/2 du = 2 2 t, giving a tail bounded
Z t


e−u u−1/2 1 −

u
2t

−1/2

du ≤ 1 +

by

8 1/2 −t
e . For all t ≥ 16, t7/2 e−t is decreasing and at t = 16 equals 214 e−16 < 0.002, so
πqt
75
8 7/2 −t
e < 0.15 < 1, proving (24).
512 +
π t

Squaring (24) for t ≥ 100 is formally checked in Lean Theorem 9 (bessel_asymptotic_tail_env
elope), completing (ii) and (iii).
Proposition 4.2 (Continuous 2D Easy-Plane XXZ Subinterval Envelope). Let 0 ≤ ∆a < ∆b < 1,
LB
UB
and let eLB
b (∆a ), eb (∆b ) and eb (∆b ) be certified exact-Q ground-state bond-energy bounds for (1)
3
2
UB
LB
on Z . Set ezz (∆b ) := 8 − eb (∆b ) /(1 − ∆b ). Then for every ∆ ∈ [∆a , ∆b ] and every u = γ(k) ∈
[−1, 1]:
UB
UB
(i) eLB
b (∆a ) ≤ eb (∆) ≤ eb (∆b ), 0 ≤ ezz (∆) ≤ ezz (∆b ), and exy (∆) = eb (∆) − ∆ezz (∆) ≥
LB
UB
eb (∆a ) − ∆b ezz (∆b ).

(ii) Eliminating exy = eb − ∆ezz in (14) yields the exact identity


Ckxx (∆)
= (1 + ∆u) eb (∆) + ∆ + (2 − ∆2 )u ezz (∆),
2

which is bounded uniformly for all ∆ ∈ [∆a , ∆b ] and ezz ∈ [0, eUB
zz (∆b )] by the piecewise-affine
function


 

2
UB
Cd (u) := 1 + ∆+ (u) u eUB
b (∆b ) + max 0, ∆b + 2 − ∆− (u) u ezz (∆b ),


(25)

where (∆+ (u), ∆− (u)) = (∆b , ∆a ) for u ≥ 0 and (∆a , ∆b ) for u < 0 (modes with ∆ + (2 −
∆2 )u < 0 use ezz ≥ 0 from Lemma 2.1(i)).
Proof. Since eb (∆) is convex with subgradient ezz (∆) ≥ 0, both eb (∆) and ezz (∆) are nondecreasing
on [0, 1), giving (i) via Theorem 1.2(b) at ∆b . For (ii), 1 + ∆u ≥ 0 on [−1, 1] is bounded above by
2
2
1 + ∆+ (u)u times eUB
b (∆b ), while ∆ + (2 − ∆ )u is bounded above by ∆b + (2 − ∆a )u for u ≥ 0
and by ∆b + (2 − ∆2b )u for u < 0; taking max(0, ·) handles the sign change at u = −∆b /(2 − ∆2b )
cleanly via ezz ≥ 0.
Polynomial dominance Q(u) ≥ f (u) on [−1, 1] is certified by adaptive bisection using pureinteger (2−96 ) interval-tracked centered Taylor evaluation of Q(u). For Heisenberg AF (d = 3, 4, 5),
′
′
AF
′
eUB = d+1
4d is β-independent, e(β ) is nondecreasing, and β 7→ gFB (γ(k); β ) is strictly decreasing,
so verifying βcert certifies the entire half-line [βcert , ∞) in one step. For Quantum XY (d = 3, 4, 5),
we partition [βcert , βcap ] into 2–5 contiguous rational subintervals using (10), and verify the infinite
6 4
tail [βcap , ∞) under the unconditional all-β ′ bound ezz (β ′ ) ≤ 41 (βcap = 12
5 , 5 , 5 for d = 3, 4, 5).
12


1.0

Tc

1.136

0.8
0.690

0.6
0.4
0.250

0.2
0.0

Tc /J

1.2

3D QMC ( ≈ 0.946)
Same-energy DLS (α → ∞)
Same-energy KLS (α = 0)
Ours (Exact-ℚ half-line)

fails

d=3

d=4

Certified critical temperature lower bound

Certified critical temperature lower bound

Tc /J

(a) Spin-1/2 Quantum Heisenberg Antiferromagnet

d=5

1.6
1.4
1.2

(b) Spin-1/2 Quantum XY Model (Hard-Core BEC)
3D QMC ( ≈ 1.008)
Same-energy DLS (+Thm 1.2)
Same-energy KLS (+Thm 1.2)
Ours (Exact-ℚ half-line)
Tc

1.429

0.990

1.0
0.8
0.6

0.585

0.4
0.2
0.0

d=3

d=4

d=5

Figure 3: Group A: Full half-line finite-T critical temperature lower bounds (d = 3, 4, 5).
Comparison of same-energy DLS (α → ∞), same-energy KLS (α = 0), and our exact-Q full half-line
certified bounds Tcert for (a) spin-1/2 Heisenberg AF and (b) spin-1/2 Quantum XY, alongside 3D
QMC references (Tc ≈ 0.946 [14] and Tc ≈ 1.008 [2]).

5

Numerical Results, Lean 4 Formalization, and Discussion

5.1

Summary of Certified Benchmarks

Running src/verify_zero_float.py (Ubuntu 24.04, Python 3.12.3 stdlib) certifies all 14/14
benchmarks in pure exact-Q (153.0 s end-to-end; complete intermediate audit in Appendix Table 3).
Figures 3 and 4 compare the certified bounds against the reproducible baselines from src/comput
e_baselines.py:
1. Unified resolution of the DLS/KLS dimensional crossover: Under identical energy
inputs, KLS (α = 0) beats DLS (α → ∞) in d = 3, 4 AF and d = 3 XY, while DLS beats
KLS in d = 5 AF and d = 4, 5 XY. Interior cutoffs α∗ ∈ [ 14 , 34 ] strictly beat max(DLS, KLS)
in every single dimension (by +59.6% in 3D AF, +46.0% in 4D AF, +13.5% in 3D XY).
2. Synergy of λ-convexity and cutoff weights in Quantum XY: In 3D finite-T XY,
Theorem 1.2 lifts DLS by 15.6× (from 0.02803 to 0.43821) and KLS from 0.48171 to 0.51519,
after which α = 1/2 lifts the certified full-half-line threshold to Tc ≥ 100/171 ≥ 0.584795
(20.9× raw DLS, closing 56.8% of the gap from raw DLS to QMC Tc ≈ 1.008 [2]). At T = 0 in
2D XY, the weighted 3 × 3 cluster + λ-convexity lifts KLS (α = 0) from 0.0115 [9] to 0.015141
(+31.7%), and α = 3/10 contributes a further +20.9% pure cutoff gain to m2xy ≥ 0.018310
(+59.2% total).
3. Continuous 2D easy-plane XXZ LRO certification: Proposition 4.2 certifies m2xy (∆) ≥
0.000645 > 0 uniformly across the continuous interval ∆ ∈ [0, 3/20 = 0.15] via three contiguous
subintervals ([0, 0.05], [0.05, 0.10], [0.10, 0.15]), improving Kubo–Kishi’s [10] ∆ < 0.13 window
by +15.4% with zero floating-point arithmetic, while remaining below Nishimori et al.’s [11, 12]
∆ < 0.20 threshold obtained with larger numerical energy bounds.

5.2

Scope of the Standalone Pure-Init Lean 4.36.0 Formalization

To keep the formalization boundary completely transparent: the 14 numerical bounds in Theorems 1.3–1.4 are machine-checked end-to-end by the AST-audited zero-float Python verifier
src/verify_zero_float.py, whereas the companion Lean 4.36.0 module lean/QuantumCu
toffIRBounds.lean (pure Init, zero imports, zero sorry, zero native_decide, compiling
13


Exact-ℚ uniform interval bound on [Δa, Δb]
Ours at Δ = 0: mxy2 ≥ 0.0183 (+59.2%)
KLS (1988 PRL) at Δ = 0: 0.0115
Kubo--Kishi (1988 PRL): Δ < 0.13
Ours exact-ℚ window: Δ ≤ 0.15
Nishimori et al. (1989): Δ < 0.20

0.020
0.015

0.0123

0.010

0.0066
0.005

0.0006
0.000

(b) Pure Cutoff-Weight Gain at T = 0 (d = 2, 3, 4, 5)
Certified T = 0 condensate lower bound mQ2

Certified lower bound on mxy2 (Δ) at T = 0

(a) 2D S = 1/2 Easy-Plane XXZ Continuous LRO Window

0.000 0.025 0.050 0.075 0.100 0.125 0.150 0.175 0.200
Easy-plane XXZ anisotropy Δ

0.10

Same-energy KLS (α = 0)
Ours (Exact-ℚ, α * > 0)

+3%

+4%
0.08

+5%

0.06

+14%

0.04
0.02
0.00

+21%
+21%

+56%

s
Y
2D X 3D Hei

s
Y
3D X 4D Hei

s
Y
4D X 5D Hei

Y
5D X

Figure 4: Group B: Zero-temperature condensates and continuous 2D easy-plane XXZ
LRO window. (a) Uniform exact-Q certified step lower bounds on m2xy (∆) across ∆ ∈ [0, 0.15],
compared with KLS (1988 PRL [9]), Kubo–Kishi (1988 PRL [10]), and Nishimori et al. (1989 [12]).
(b) Pure cutoff-weight gain (α∗ > 0 vs. same-energy KLS α = 0) at T = 0 across d = 2, 3, 4, 5.
cleanly under lean -DwarningAsError=true with core axioms only) formally proves 10 core
algebraic/spectral/analytic lemmas and performs 3 cleared-integer summary/parity checks:
• Theorems 1–5: Exact (2d + 1)-site XXZ star radicand factorization (16), easy-plane and
easy-axis sector monotonicity, exact level crossing at λ = 1, and unique global minimization
of the λ-convexity secant at λ = 1 for all d ≥ 2.
• Theorems 6–10: Exact pole and square-root singularity cancellations, cutoff-weight dominance, the squared Bessel asymptotic tail inequality (x ≥ 100), and the elementary Hankel
envelope (1 − v)−1/2 ≤ 1 + 21 v + 38 v 2 + 58 v 3 for all v ∈ [0, 12 ] used in Lemma 4.1.
• Theorems 11–13 (zero axioms): Cleared-integer summary/parity checks confirming that
the 14 exported thresholds and margins from results/zero_float_report.json are strictly
positive and exceed the reproducible baselines in results/baselines.json.

5.3

Limitations and Open Directions

Two clear limitations remain. First, our elementary single-cutoff infrared sum rule with 3 × 3
cluster bounds does not reach the 2D T = 0 isotropic Heisenberg point ∆ = 1 (nor does it surpass
Nishimori et al.’s ∆ < 0.20 bound [12]); pushing the 2D XXZ zero-float window beyond ∆ = 0.20
within the present framework would require replacing the 3 × 3 cluster by a 4 × 4 symmetry-reduced
PSD/variational certificate. Second, in 3D finite-T models, our bounds TcAF ≥ 0.2500 (QMC 0.946)
and TcXY ≥ 0.5848 (QMC 1.008) remain separated from the true critical points due to the one-mode
Falk–Bruch decoupling and 8-site cluster free-energy sandwiches.

Reproducibility and Artifact Availability
All code, certificates, reports, baselines, Lean 4.36.0 proofs, and tests are released under the MIT
license at https://github.com/lluiseriksson/quantum-cutoff-ir-bounds (tag v1.0.0):
• src/discover_certificates.py: regenerates certificates/quantum_cutoff_certs.js
on (599.2 KB).
• src/verify_zero_float.py: AST-audited stdlib-only exact-Q verifier producing results/
zero_float_report.json (14/14 PASS).
14


• src/compute_baselines.py: reproduces all same-energy and classical baselines in results/
baselines.json.
• lean/QuantumCutoffIRBounds.lean: standalone pure-Init Lean 4.36.0 module (13
theorems, 0 sorry, 0 warnings).
• tests/test_verify.py: automated pytest suite (7/7 PASS) verifying AST audit, all 14/14
benchmarks, baselines, Lean compilation, and exact JSON ↔ Lean ↔ LaTeX parity.

A

Exact-Q Intermediate Audit Table

Table 3 reports the exact directed-rounded intermediate quantities verified by src/verify_zer
o_float.py (results/zero_float_report.json) for all 14 benchmarks, enabling direct audit
from the manuscript alone: in every row, RHS − IUB = (1 + α) m2Q > 0 (within directed 6-digit
P
floor/ceiling rounding), where IUB = Sing. Term + 24
n=0 qn µd,n . For Group A XY rows, the first
subinterval [βcert , β1 ] (tightest margin) is tabulated; all remaining subintervals and the infinite tail
[βcap , ∞) have strictly larger certified margins (m2tail = 0.001895, 0.006144, 0.005893 for d = 3, 4, 5).
Table 3: Complete Exact-Q Intermediate Audit Table (All 14 Benchmarks, Directed Rounding). Lower bounds (ϕLB , eLB , RHS, m2Q ) are rounded downward; upper bounds
P
(ϕUB , eUB , eUB
qn µd,n , IUB ) are rounded upward.
zz , Sing.,
Benchmark

β/∆

ϕLB

ϕUB (β0 )

eLB

eUB

eUB
zz

Sing. Term

P

qn µd,n

IUB

RHS

m2Q

3D Heis fin-T
4D Heis fin-T
5D Heis fin-T
3D XY fin-T
4D XY fin-T
5D XY fin-T

β = 4 (β0 = 35 )
1
β = 29
20 (β0 = 10 )
1
β = 22
25 (β0 = 20 )
3
β = 171
100 (β0 = 5 )
1
β = 101
(β
=
0
100
10 )
1
7
β = 10
(β0 = 20
)

3.300451
1.478979
1.124443
1.324009
1.034134
0.911616

0.918566
0.726780
0.705797
0.829960
0.713016
0.700940

0.233518
0.139296
0.100878
0.148363
0.088219
0.064823

0.333334
0.312500
0.300000
0.288676
0.279509
0.273862

—
—
—
0.148572
0.229196
0.239952

0.078979
0.160299
0.197135
0.221694
0.268487
0.289131

+0.060962
+0.009607
−0.039656
−0.023642
−0.038259
−0.070026

0.139941
0.169906
0.157479
0.198052
0.230227
0.219105

0.140339
0.171432
0.158626
0.199181
0.231609
0.219911

0.000319
0.001017
0.000765
0.000753
0.000790
0.000461

2D XY T = 0
2D XXZ sub 1
2D XXZ sub 2
2D XXZ sub 3
3D Heis T = 0
3D XY T = 0
4D Heis T = 0
4D XY T = 0
5D Heis T = 0
5D XY T = 0

∆=0
1
∆ ∈ [0, 20
]
1 1
∆ ∈ [ 20
, 10 ]
1 3
∆ ∈ [ 10 , 20 ]
T =0
T =0
T =0
T =0
T =0
T =0

—
—
—
—
—
—
—
—
—
—

—
—
—
—
—
—
—
—
—
—

0.264634
0.264634
0.266021
0.267466
0.275069
0.256483
0.254464
0.251116
0.252740
0.250683

0.294955
0.298150
0.301448
0.304853
0.333334
0.288676
0.312500
0.279509
0.300000
0.273862

0.110366
0.114715
0.119482
0.124737
—
0.076850
—
0.061384
—
0.049317

0.424529
0.437716
0.451078
0.464557
0.483550
0.314884
0.449159
0.288066
0.398751
0.272093

−0.241014
−0.249273
−0.257625
−0.266017
−0.335565
−0.222244
−0.331748
−0.215701
−0.316515
−0.209518

0.183514
0.188443
0.193453
0.198539
0.147984
0.092640
0.117410
0.072364
0.082235
0.062574

0.207317
0.204449
0.202036
0.199378
0.166689
0.178241
0.159821
0.175558
0.134246
0.175341

0.018310
0.012313
0.006603
0.000645
0.014389
0.071335
0.032624
0.085995
0.043343
0.093973

References
[1] P. W. Anderson, “Limits on the energy of the antiferromagnetic ground state,” Physical Review
83(6), 1260 (1951). https://doi.org/10.1103/PhysRev.83.1260
[2] J. Carrasquilla and M. Rigol, “Superfluid to normal phase transition in strongly correlated
bosons in two and three dimensions,” Physical Review A 86(4), 043629 (2012). https:
//doi.org/10.1103/PhysRevA.86.043629
[3] F. J. Dyson, E. H. Lieb, and B. Simon, “Phase transitions in quantum spin systems with
isotropic and nonisotropic interactions,” Journal of Statistical Physics 18(4), 335–383 (1978).
https://doi.org/10.1007/BF01106729
[4] H. Falk and L. W. Bruch, “Susceptibility and fluctuation,” Physical Review 180(2), 442–444
(1969). https://doi.org/10.1103/PhysRev.180.442
[5] J. Fröhlich, R. Israel, E. H. Lieb, and B. Simon, “Phase transitions and reflection positivity.
I. General theory and long range lattice models,” Communications in Mathematical Physics
62(1), 1–34 (1978). https://doi.org/10.1007/BF01940327
15


[6] S. Golden, “Lower bounds for the Helmholtz function,” Physical Review 137(4B), B1127–B1128
(1965). https://doi.org/10.1103/PhysRev.137.B1127
[7] G. S. Joyce, “Lattice Green function for the simple cubic lattice,” Journal of Physics A:
General Physics 5(8), L65–L68 (1972). https://doi.org/10.1088/0305-4470/5/8/001
[8] T. Kennedy, E. H. Lieb, and B. S. Shastry, “Existence of Néel order in some spin-1/2
Heisenberg antiferromagnets,” Journal of Statistical Physics 53(5–6), 1019–1030 (1988). https:
//doi.org/10.1007/BF01023854
[9] T. Kennedy, E. H. Lieb, and B. S. Shastry, “The XY model has long-range order for all
spins and all dimensions greater than one,” Physical Review Letters 61(22), 2582–2584 (1988).
https://doi.org/10.1103/PhysRevLett.61.2582
[10] K. Kubo and T. Kishi, “Existence of long-range order in the XXZ model,” Physical Review
Letters 61(22), 2585–2587 (1988). https://doi.org/10.1103/PhysRevLett.61.2585
[11] H. Nishimori and Y. Ozeki, “Ground-state long-range order in the two-dimensional XXZ
model,” Journal of the Physical Society of Japan 58(3), 1027–1030 (1989). https://doi.org/
10.1143/JPSJ.58.1027
[12] H. Nishimori, K. Kubo, Y. Ozeki, Y. Tomita, and T. Kishi, “Long-range order in the XXZ
model,” Journal of Statistical Physics 55(1–2), 259–277 (1989). https://doi.org/10.1007/
BF01042599
[13] D. Ruelle, Statistical Mechanics: Rigorous Results, W. A. Benjamin, New York (1969).
[14] A. W. Sandvik, “Critical temperature and the transition from quantum to classical order
parameter fluctuations in the three-dimensional Heisenberg antiferromagnet,” Physical Review
Letters 80(23), 5196–5199 (1998). https://doi.org/10.1103/PhysRevLett.80.5196
[15] B. Simon, Trace Ideals and Their Applications, 2nd ed., Mathematical Surveys and Monographs,
Vol. 120, American Mathematical Society, Providence, RI (2005).
[16] C. J. Thompson, “Inequality with applications in statistical mechanics,” Journal of Mathematical Physics 6(11), 1812–1813 (1965). https://doi.org/10.1063/1.1704727
[17] G. N. Watson, “Three triple integrals,” Quarterly Journal of Mathematics 10(1), 266–276
(1939). https://doi.org/10.1093/qmath/os-10.1.266

16
