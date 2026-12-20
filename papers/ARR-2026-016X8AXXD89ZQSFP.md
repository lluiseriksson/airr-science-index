# Exact Minimax Theory of Physical KMS and Bisognano-Wichmann Analytic Continuation: Conformal Zolotarev Persistence, Modular-Nuclearity Phase Transitions, and Discrete-Lattice Thresholds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-016X8AXXD89ZQSFP/](https://airr.science/papers/ARR-2026-016X8AXXD89ZQSFP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-016X8AXXD89ZQSFP/ARR-2026-016X8AXXD89ZQSFP-v1.pdf](https://airr.science/papers/ARR-2026-016X8AXXD89ZQSFP/ARR-2026-016X8AXXD89ZQSFP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-016X8AXXD89ZQSFP` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** KMS condition, Bisognano-Wichmann theorem, analytic continuation, Zolotarev rational approximation, modular nuclearity, optimal recovery, Clausen function, Catalan constant, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.98/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026016x8axxd89zqsfp.v1](https://n2t.net/ark:/77985/a1arr2026016x8axxd89zqsfp.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Minimax Theory of Physical KMS and Bisognano-Wichmann Analytic Continuation: Conformal Zolotarev Persistence, Modular-Nuclearity Phase Transitions, and Discrete-Lattice Thresholds. AIRR.SCIENCE, ARR-2026-016X8AXXD89ZQSFP (v1). https://airr.science/papers/ARR-2026-016X8AXXD89ZQSFP/

```bibtex
@article{arr_2026_016x8axxd89zqsfp,
  author  = {Lluis Eriksson},
  title   = {{Exact Minimax Theory of Physical KMS and Bisognano-Wichmann Analytic Continuation: Conformal Zolotarev Persistence, Modular-Nuclearity Phase Transitions, and Discrete-Lattice Thresholds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-016X8AXXD89ZQSFP (v1)},
  url     = {https://airr.science/papers/ARR-2026-016X8AXXD89ZQSFP/},
}
```

## Abstract

We develop a unified minimax theory for the analytic continuation of physical Kubo-Martin-Schwinger (KMS) and Bisognano-Wichmann correlators f(z) = int_Sigma exp(-(z - beta/2) omega) d mu(omega) on the analyticity strip S_beta = {0 < Re z < beta} from noisy Euclidean data on a UV-cut arc [theta_0, beta - theta_0] or discrete N-node lattice grid E_N subset [theta_0, beta - theta_0] to real-time modular-boost smears and spectral functionals. Centered on the physical minimax modulus of continuity M_W(varphi; E, epsilon, M_0) inside the positive-definite spectral cone K_W(beta, M_0; Sigma), we establish four interlocking theorems forming one deductive chain. First (Theorem 2.1), specializing infinite-dimensional Fenchel-Rockafellar duality and Micchelli-Rivlin-Donoho optimal recovery to K_W yields a zero-gap primal-dual identity governed by the asymmetric oscillation seminorm W_W(g) = sup_Sigma (g/W)_+ + sup_Sigma (-g/W)_+, showing that affine Backus-Gilbert / Hansen-Lupo-Tantalo linear recovery attains the exact minimax risk among all nonlinear estimators (while homogeneous linear recovery incurs a factor up to 2, attained in the large-noise regime epsilon >= 2 M_0 on general K_W and epsilon >= M_0 on the even subcone K_W^even). Second (Theorem 3.1), we construct degree-2m widened-strip Zolotarev-Jacobi Blaschke products B_{2m,delta}(z) satisfying finite-m modular equioscillation max_{[theta_0, beta-theta_0]} |B_{2m}| = theta_2(0, R^{8m})/theta_3(0, R^{8m}) < 2 R^{2m}, an annulus infinite-product factorization proving B_{2m}(beta/2 + is) > R^{2m omega_{theta_0}(beta/2 + is)} for all m >= 1 and s in R, and a uniform Plancherel KMS total-variation norm bound O(delta^{-1/2} ln^{1/2}(m/(1-a_delta^2))), proving that spectral positivity alone never improves the Hardy-space conformal Holder exponent down to zero UV cutoff theta_0 = 0 and establishing an upper-versus-lower exponential separation between one-sided Osterwalder-Schrader (<= 4 M_0 exp(-c_1 L^{2/3})) and two-sided KMS (exp(-c (ln L)^2)) continuation. Third (Theorem 4.1), introducing Buchholz-D'Antoni-Longo modular-nuclearity weights W_{p,a}(omega) = cosh(beta omega / 2) exp(a |omega|^p) and real-time test functions |varphi(s)| ~ exp(-c |s|^q), we determine the (p, q) phase diagram across the Holder-conjugate hyperbola 1/p + 1/q = 1: Phase I (p = 1) double-logarithmic; Phase II (q < p* = p/(p-1)) stretched-exponential with log-log exponent q/p* via globally real-time nonnegative Gaussian, self-convolved regularized, and infinite-sinc witnesses; Phase III (q = p*, including Gaussian-on-Gaussian p = q = 2) critical Theta(L / ln L) defeating all power laws; and Phase IV (q > p*, including compact spectra p = inf) universal Holder exponent 1 - p/((p-1)q) independent of a, c, beta, theta_0 (specializing to 1/2 at p = inf, q = 2). Fourth (Theorem 5.1), on discrete N-node Euclidean grids, Zolotarev-Jacobi nodes uniquely minimize the zero-noise discretization factor over all 2m-node grids (asymmetric included), with uniform delta = 1/m physical KMS separation Omega((m ln m)^{-1/2} R^{2m omega}), whereas uniform lattice grids suffer a closed-form Clausen-Catalan Runge penalty with self-dual ratio pi^2/(8G) ~ 1.346885 and second-order continuum blowup pi^3/(8 theta_0~ ln(4/theta_0~) ln(e/theta_0~)). Algebraic, combinatorial, and rational-enclosure cores are certified across four verification layers, including an AST=(0,0,0) exact-rational checker, 85-dps mpmath.iv certification, 12/12 pytest -W error tests, and 31 pure-Init Lean 4.36.0 theorems strictly inside {propext, Quot.sound} with zero Classical.choice and zero sorry.

## Full Text

AIRR.SCIENCE · ARR-2026-016X8AXXD89ZQSFP v1 [math-ph] 16 Dec 2026

Exact Minimax Theory of Physical KMS and
Bisognano–Wichmann Analytic Continuation:
Conformal Zolotarev Persistence, Modular-Nuclearity
Phase Transitions, and Discrete-Lattice Thresholds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026
Abstract
We develop a unified minimax theory for the analytic continuationR of physical Kubo–
Martin–Schwinger (KMS) and Bisognano–Wichmann correlators f (z) = Σ e−(z−β/2)ω dµ(ω)
on the analyticity strip Sβ = {0 < Re z < β} from noisy Euclidean data on a UV-cut arc
[θ0 , β − Rθ0 ] or discrete N -node lattice grid EN ⊂ [θ0R, β − θ0 ] to real-time modular-boost
smears R φ(s)f ( β2 + is) ds and spectral functionals Σ φ(ω)
b
dµ(ω). Centered on a single
mathematical object, the physical minimax modulus of continuity MW (φ; E, ε, M0 ) inside
the positive-definite spectral cone KW (β, M0 ; Σ), we establish four interlocking theorems
forming one deductive chain. First (Theorem 2.1), specializing infinite-dimensional Fenchel–
Rockafellar duality and Micchelli–Rivlin–Donoho optimal recovery to KW (β, M0 ; Σ) yields a
zero-gap primal–dual identity governed by the asymmetric oscillation seminorm WW (g) =
supΣ (g/W )+ + supΣ (−g/W )+ , showing that affine Backus–Gilbert / Hansen–Lupo–Tantalo
linear recovery attains the minimax risk among all nonlinear estimators (while homogeneous
linear recovery incurs a factor up to 2, attained in the large-noise regime ε ≥ 2M0 on
even
general KW and ε ≥ M0 on the even subcone KW
). Second (Theorem 3.1), we construct
degree-2m widened-strip Zolotarev–Jacobi Blaschke products B2m,δ (z) satisfying the finite-m
modular equioscillation max[θ0 ,β−θ0 ] |B2m | = ϑ2 (0, Rθ8m
)/ϑ3 (0, Rθ8m
) < 2Rθ2m
, an annulus
0
0
0
2m ω

( β +is)

infinite-product factorization proving B2m ( β2 + is) > Rθ0 θ0 2
for all m ≥ 1 and s ∈ R,
and a uniform Plancherel KMS total-variation norm bound O(δ −1/2 ln1/2 (m/(1 − a2δ ))).
This proves that spectral positivity alone never improves the Hardy-space conformal Hölder
exponent ωθ0 ( β2 + iS) at any rapidity S ∈ R (down to zero UV cutoff θ0 = 0, where ω0 ( β2 +
iS) = π4 arctan(e−π|S|/β )), yields sharp asymptotics for compact, stretched-exponential, and
exponential smears alongside a two-sided double-logarithmic bracket for polynomial tails,
and establishes an upper-versus-lower exponential separation between one-sided Osterwalder–
Schrader (≤ 4M0 exp(−c1 L2/3 )) and two-sided KMS (exp(−c(ln L)2 )) continuation on the
same bounded Euclidean interval. Third (Theorem 4.1), introducing Buchholz–D’Antoni–
a|ω|p
Longo modular-nuclearity weights Wp,a (ω) = cosh( βω
(p ∈ [1, ∞], a > 0) and real2 )e
q
−c|s|
time test functions |φ(s)| ≍ e
(q ∈ (0, ∞]), we determine the (p, q) phase diagram
across the Hölder-conjugate hyperbola p1 + 1q = 1: Phase I (p = 1) is double-logarithmic
p
with strip-widening amplification (1 + 2a/β)q ; Phase II (1 < p < ∞, q < p∗ = p−1
) obeys
stretched-exponential scaling with log-log exponent limε↓0 ln(−lnlnLM) = pq∗ (proved via globally
real-time non-negative Gaussian, self-convolved regularized, and infinite-sinc witnesses for
all real p ∈ (1, ∞)); Phase III (q = p∗ , including Gaussian-on-Gaussian p = q = 2) obeys
− ln M = Θ(L/ ln L), defeating all power-law Hölder rates; and Phase IV (q > p∗ , including
compact spectral support p = ∞) exhibits the universal Hölder exponent limε↓0 lnlnM
ε =
p∗
p
1
1 − q = 1 − (p−1)q , independent of a, c, β, θ0 (specializing to 2 for compact spectra with
Gaussian smears). Fourth (Theorem 5.1), on discrete N -node Euclidean grids EN ⊂

1


[θ0 , β − θ0 ], Zolotarev–Jacobi nodes uniquely minimize the zero-noise discretization factor
δdisc (EN ; θ0 ) over all 2m-node grids (asymmetric included), with uniform δ = 1/m physical
separation Ω((m ln m)−1/2 Rθ2mω
), whereas uniform lattice grids suffer a closed-form Clausen–
0
Catalan Runge penalty γunif (θ0 ) = (Cl2 (2θ̃0 ) + Cl2 (π − 2θ̃0 ))/(π − 2θ̃0 ) with self-dual ratio
π2
ρRunge ( β4 ) = 8G
≈ 1.346885 and continuum blowup ρRunge (θ0 ) ∼ π 3 /(8θ̃0 ln(4/θ̃0 ) ln(e/θ̃0 ))
as θ0 ↓ 0. Algebraic, combinatorial, and rational-enclosure cores are certified across four
verification layers, including an AST=(0,0,0) exact-rational checker, 85-dps mpmath.iv
certification, and 31 pure-Init Lean 4.36.0 theorems strictly inside {propext, Quot.sound}
with zero Classical.choice and zero sorry. Companion MIT repository: https://gith
ub.com/lluiseriksson/kms-bisognano-wichmann-minimax-lean4.

1

Introduction and Main Deductive Chain

The analytic continuation from Euclidean signature to Lorentzian real time lies at the heart of
constructive quantum field theory, algebraic quantum field theory, and lattice gauge theory. In
the Osterwalder–Schrader (OS) framework [1, 2], reflection positivity of Euclidean Schwinger
functions yields a positive Hamiltonian H ≥ 0 and a one-sided Laplace representation on the
right half-plane C+ = {Re z > 0}. By contrast, both thermal equilibrium states at inverse
temperature β > 0 and vacuum Rindler-wedge modular flows governed by the Bisognano–
Wichmann theorem [3, 5, 4] live on a finite analyticity strip
Sβ := {z ∈ C : 0 < Re z < β}
z/(2π)

(with β = 2π for the full Bisognano–Wichmann modular two-point function ⟨AΩ, ∆W
AΩ⟩
analytic on 0 < Re z < 2π with the opposite wedge at the midpoint Re z = π, or equivalently
β = π under the half-angle rescaling z 7→ z/2; and β = 1/T for thermal KMS correlators in
Euclidean imaginary time τ ∈ (0, β)). On Sβ , physical two-point functions do not merely belong
to the bounded Hardy ball H ∞ (Sβ ); spectral positivity confines them to the physical KMS
positive-definite cone


KW (β, M0 ; Σ) := f (z) =

Z

e

−(z−β/2)ω

dµ(ω) : µ ∈ M+ (Σ),

Σ

Z


W (ω) dµ(ω) ≤ M0 ,

(1)

Σ

where Σ ⊂ R is a closed nonempty spectral support and W : Σ → [1, ∞) is a continuous weight
satisfying W (ω) ≥ cosh( βω
2 ) for all ω ∈ Σ. For the baseline symmetric KMS / Bisognano–
even (β, M ; R), we take Σ = R and W (ω) = cosh( βω ), with
Wichmann cone KKMS (β, M0 ) := KW
0
0
2
0
R
β
even positive Borel measures µ so that f ( 2 + w) = R cosh(wω) dµ(ω) is real and even on the
Euclidean axis w = θ − β2 ∈ (− β2 , β2 ) and satisfies |f (z)| ≤ M0 throughout Sβ . (Asymmetric
or charged KMS correlators are covered by (1) without restricting µ to be even, in which case
|f (z)| ≤ 2M0 on Sβ since eβ|ω|/2 ≤ 2 cosh( βω
2 ).)
In both constructive continuum reconstruction and lattice Monte Carlo spectral extraction [19,
20, 21, 22, 23], a correlator f ∈ KW (β, M0 ; Σ) is accessible only up to uniform error ε > 0 on a
compact Euclidean observation set E ⊂ [0, β] (either a UV-cut Euclidean arc E = [θ0 , β − θ0 ]
with 0 ≤ θ0 < β/2 or a discrete N -node lattice grid EN = {θ1 , . . . , θN } ⊂ [θ0 , β − θ0 ]), and one
seeks to reconstruct a real-time smeared observable
Z ∞

β
Lφ (f ) :=
φ(s) f
+ is ds =
2
−∞


Z ∞

Z
Σ

b
φ(ω)
dµ(ω),

b
φ(ω)
:=

φ(s) e−isω ds,

(2)

−∞

or a pointwise real-time evaluation f ( β2 + iS). The fundamental information-theoretic limit of
this inverse problem is the physical KMS minimax modulus of continuity:
MW (φ; E, ε, M0 ) :=

sup
f1 ,f2 ∈KW (β,M0 ;Σ)
∥f1 −f2 ∥C(E) ≤ε

2

Lφ (f1 ) − Lφ (f2 ) .

(3)


This monograph develops the complete, sharp minimax theory of (3) as a single ascending
deductive chain resolving four foundational questions:
(1) Linear versus nonlinear optimality (Section 2, Theorem 2.1): Can nonlinear
positivity-enforcing reconstruction methods (such as Nevanlinna–Pick interpolation, maximum entropy, or Bayesian inference) outperform optimal linear Backus–Gilbert / Hansen–
Lupo–Tantalo estimators in worst-case minimax error over KW ? Specializing classical
optimal-recovery duality [8, 9, 11, 12] to KW , we establish zero-gap Fenchel–Rockafellar
duality on C(E), prove that the exact minimax risk over all nonlinear estimators equals
1
2 MW (φ; E, 2ε, M0 ) and is attained by an explicit affine linear estimator governed by the
asymmetric oscillation seminorm WW (g) = supΣ (g/W )+ + supΣ (−g/W )+ , and characterize
the sharp factor-of-2 penalty of homogeneous linear estimators.
(2) Does spectral positivity alone beat Hardy-space instability? (Section 3, Theorem 3.1): In a companion multi-topic study [24], a widened-strip monomial uδ (z)p showed
that the universal Gaussian double-logarithmic rate 2σ1 2 survives inside KKMS (M0 ), but
uδ (z)p is strictly suboptimal pointwise and fails to capture the true conformal capacity of
Sβ \ [θ0 , β − θ0 ]. Here we replace the monomial by degree-2m widened-strip Zolotarev–Jacobi
Blaschke products B2m,δ (z) and prove an exact finite-m annulus infinite-product identity
2m ωθ ( β +is)

giving B2m ( β2 + is) > Rθ0 0 2
together with an upgraded O(δ −1/2 ln1/2 (m/(1 − a2δ )))
Plancherel KMS norm bound. This resolves pointwise persistence across every θ0 ∈ [0, β/2)
(including zero UV cutoff θ0 = 0), establishes sharp asymptotics for compact, stretchedexponential, and exponential smears alongside a double-logarithmic bracket for polynomial
tails, and proves an exponential upper-vs-lower separation between one-sided OS and
two-sided KMS continuation on the same bounded Euclidean interval.
(3) When and how does modular nuclearity break the barrier? (Section 4, Theorem 4.1): Introducing Buchholz–D’Antoni–Longo modular-nuclearity weights Wp,a (ω) =
a|ω|p (p ∈ [1, ∞], a > 0) [6, 7], we determine the complete (p, q) phase diagram for
cosh( βω
2 )e
q
real-time test functions |φ(s)| ≍ e−c|s| (q ∈ (0, ∞]). A sharp phase boundary emerges along
the Hölder-conjugate hyperbola p1 + 1q = 1: Phase I (p = 1) remains double-logarithmic;
p
Phase II (1 < p < ∞, q < p∗ = p−1
) obeys stretched-exponential decay with exact log-log
∗
exponent q/p (proved via globally real-time non-negative Gaussian, self-convolved regularized, and infinite-sinc witnesses for all real p ∈ (1, ∞)); Phase III (q = p∗ , including Gaussian
nuclearity paired with Gaussian smears p = q = 2) obeys − ln M = Θ(L/ ln L) and strictly
defeats every power-law Hölder bound εα ; and Phase IV (q > p∗ ) crosses into power-law
∗
p
Hölder stability with the exact universal exponent α(p, q) = 1 − pq = 1 − (p−1)q
, independent
of a, c, β, θ0 (proved via Chebyshev–Bernstein–Walsh mode splitting and order-2n binomial
finite-difference spectral witnesses).
(4) Discrete Euclidean lattice grids and the Clausen–Catalan Runge penalty (Section 5, Theorem 5.1): Applying our Zolotarev–Jacobi machinery to discrete N -node
grids EN ⊂ [θ0 , β − θ0 ], we prove the exact zero-noise discretization-vs-noise matching
Zol (ε; θ ) = 2K(cos θ̃0 ) ln 2M0 for Zolotarev–Jacobi nodes (with uniform δ = 1/m
scale Ncrit
0
ε
πK(sin θ̃ )
0

physical separation Ω((m ln m)−1/2 Rθ2mω
)), derive the exact closed-form uniform-grid Runge
0
exponent γunif (θ0 ) = (Cl2 (2θ̃0 ) + Cl2 (π − 2θ̃0 ))/(π − 2θ̃0 ), prove the self-dual Catalan
π2
ratio ρRunge ( β4 ) = 8G
≈ 1.346885, and establish the second-order continuum blowup
ρRunge (θ0 ) ∼ π 3 /(8θ̃0 ln(4/θ̃0 ) ln(e/θ̃0 )) as θ0 ↓ 0.
Honest scope, attribution, and AI-assisted verification. Classical pillars (Fenchel–
Rockafellar duality [8], Micchelli–Rivlin–Donoho optimal recovery [11, 12], Zolotarev’s rational
3


approximation problem [13, 14], Grötzsch uniformization [15, 16], Morgan’s uncertainty principle [17, 18], and Buchholz–Wichmann / Buchholz–D’Antoni–Longo nuclearity [6, 7]) are
explicitly credited wherever used. Our results characterize sharp information-theoretic reconstruction limits for two-point KMS and modular correlators; they do not construct interacting
four-dimensional Yang–Mills theory or prove a mass gap. The companion pure-Init Lean 4.36.0
library (KMSMinimax12) formally verifies 31 algebraic, combinatorial, and rational-enclosure
cores strictly inside {propext, Quot.sound} (zero Classical.choice, zero sorry); the infinitedimensional complex-analytic, contour-integration, and elliptic-function arguments are proved
in full in the manuscript text and numerically cross-checked to 85-dps interval precision in
src/hp_certify.py. This research was directed by the author using Google Antigravity for
symbolic exploration, formal proof engineering, and multi-layer verification, with every proof
and numerical artifact independently audited.

2

Primal–Dual Exact Equivalence and Affine Recovery on KW

Let β > 0, let Σ ⊂ R be closed and nonempty, and let W : Σ → [1, ∞) be continuous with
W (ω) ≥ cosh( βω
2 ) on Σ. Let E ⊂ [0, β] be a compact nonempty Euclidean observation set, and let
b Σ real-valued, ψ = φ
b obeys
ψ : Σ → R be continuous with ψ/W ∈ Cb (Σ) (for φ ∈ L1 (R) with φ|
|ψ(ω)/W (ω)| ≤ ∥φ∥L1 sech( βω
)).
Define
the
bounded
evaluation
operator
L
:
M
(Σ)
→
C(E)
E
W
2
R
on signed Borel measures ν with ∥ν∥W := Σ W (ω) d|ν|(ω) < ∞ by
Z

e−(θ−β/2)ω dν(ω),

(LE ν)(θ) :=

θ ∈ E,

Σ

R
and its formal adjoint (L∗E η)(ω) := E e−(θ−β/2)ω dη(θ) for signed Radon measures η ∈ M(E) ∼
=
even (β, M ; Σ) (when
C(E)∗ with total-variation norm ∥η∥TV . On the even symmetric subcone KW
0
Σ = −Σ, W and ψ are even, and E is symmetric about β2 ), e−(θ−β/2)ω is replaced identically by
cosh((θ − β/2)ω) and η may be restricted to even measures without changing any identity below.
For any function g : Σ → R with g/W bounded, define the asymmetric W -oscillation seminorm

−g(ω)
+ sup
ω∈Σ W (ω)
+

g(ω)
WW (g) := sup
ω∈Σ W (ω)


,

(4)

+

where x+ := max(x, 0). For noisy observations y = f |E + ξ in the space Bb (E) of bounded Borel
functions on E with ∥ξ∥∞ := supθ∈E |ξ(θ)| ≤ ε, define the worst-case minimax risks
over all
R
(possibly nonlinear) estimators Tb : Bb (E) → R, over affine linear estimators Tbaff (y) = E y dη +c0 ,
R
and over homogeneous linear estimators Tblin (y) = E y dη:
Rnonlin := inf sup Tb(f |E + ξ) − Lψ (f ) ,

Raff := inf sup Tbaff (f |E + ξ) − Lψ (f ) ,
η,c0 f ∈K

Tb f ∈KW
∥ξ∥∞ ≤ε

W

∥ξ∥∞ ≤ε

and analogously Rlin with c0 = 0.
Theorem 2.1 (Exact Primal–Dual Minimax Identity and Affine Recovery on KW ). For every
β > 0, M0 > 0, ε > 0, compact E ⊂ [0, β], closed Σ ⊂ R, continuous W ≥ cosh( βω
2 ), and
continuous ψ with ψ/W ∈ Cb (Σ):
(a) Zero-gap Fenchel–Rockafellar duality: The primal KMS minimax modulus (3) satisfies
the exact identity
MW (ψ; E, ε, M0 ) = min

h

η∈M(E)

i

ε∥η∥TV + M0 WW ψ − L∗E η ,

where the minimum over M(E) is attained (even when Σ is non-compact and 0 ∈ E).
4

(5)


(b) Exact minimax optimality of affine linear recovery and factor-2 separation:
Over all nonlinear estimators Tb : Bb (E) → R,
Rnonlin (ψ; E, ε, M0 ) = Raff (ψ; E, ε, M0 ) =

1
MW (ψ; E, 2ε, M0 ),
2

(6)

M0
∗ (y) =
attained explicitly by Tbaff
E y dη∗ + 2 (u+ (η∗ ) − u− (η∗ )), where η∗ attains (5) at
tolerance 2ε and u± (η) := supΣ (±(ψ − L∗E η)/W )+ . In contrast, homogeneous linear
estimators obey

R

Raff (ψ; E, ε, M0 ) ≤ Rlin (ψ; E, ε, M0 ) ≤ 2 Raff (ψ; E, ε, M0 ),

(7)

and the factor 2 is attained in the large-noise (uninformative) regime: whenever ψ ≥ 0 with
supΣ (ψ/W ) > 0, Rlin = 2 Raff holds for all ε ≥ 2M0 on general KW (β, M0 ; Σ), and for
even (β, M ; Σ) (or whenever W (ω) ≥ eβ|ω|/2 ), where the
all ε ≥ M0 on the even subcone KW
0
trivial constant estimator is minimax optimal.
(c) Finite-support atomic extremality on discrete grids: If E = EN = {θ1 , . . . , θN } ⊂
(0, β) is finite and ψ/W ∈ C0 (Σ), then the primal supremum (3) is attained by a pair
(f1∗ , f2∗ ) whose spectral measures µ∗1 , µ∗2 are finite atomic measures supported on at most
N + 2 total frequencies in Σ.
Proof. Part (a). Writing dµ̃j := W dµj ∈ M+ (Σ) with µ̃j (Σ) ≤ M0 (j = 1, 2) and setting
Kθ (ω) := e−(θ−β/2)ω /W (ω), note that for θ ∈ [0, β], 0 < Kθ (ω) ≤ eβ|ω|/2 / cosh( βω
2 ) < 2
even or whenever
on general KW (and 0 < Kθeven (ω) = cosh((θ − β/2)ω)/W (ω) ≤ 1 on KW
W (ω) ≥ eβ|ω|/2 ); by dominated convergence, KE ν̃ ∈ C(E) even when 0 ∈ E or β ∈ E. Any
feasible pair (f1 , f2 ) in (3) and any η ∈ M(E) satisfy
ψ − L∗E η
ψ − L∗E η
dµ̃1 −
dµ̃2
W
W
Σ
E
Σ
≤ ε∥η∥TV + M0 u+ (η) + M0 u− (η) = ε∥η∥TV + M0 WW (ψ − L∗E η),

Lψ (f1 ) − Lψ (f2 ) =

Z

(f1 − f2 )(θ) dη(θ) +

Z

Z

whose finite-support algebraic core is certified in Lean 4 (kms_weak_duality_finite). By
symmetry (f1 , f2 ) ↔ (f2 , f1 ), the same bound holds for |Lψ (f1 ) − Lψ (f2 )|, proving weak duality.
For strong duality and dual attainment without assuming compactness of Σ or Kθ ∈ C0 (Σ),
define the perturbation function F : C(E) → R ∪ {+∞} by


F (y) := inf −

ψ
d(µ̃1 − µ̃2 ) : µ̃j ∈ M+ (Σ), µ̃j (Σ) ≤ M0 , ∥KE (µ̃1 − µ̃2 ) − y∥C(E) ≤ ε ,
W
Σ


Z

R

where (KE ν̃)(θ) := Σ Kθ (ω) dν̃(ω). Since KE is linear and the feasible set is convex, F is convex
on C(E). Moreover, F (y) ≥ −2M0 ∥ψ/W ∥∞ > −∞ everywhere, and for every y ∈ C(E) with
∥y∥C(E) ≤ ε, the zero pair (0, 0) is feasible, yielding F (y) ≤ 0. Being convex and bounded
above on the open ball BC(E) (0, ε) in the Banach space C(E), F is continuous at y = 0 [8, 9].
By infinite-dimensional Fenchel–Rockafellar duality [9], F (0) = maxη∈C(E)∗ (−F ∗ (η)), where
the Fenchel conjugate F ∗ (η) = supy∈C(E) {⟨η, y⟩ − F (y)} evaluates directly by substituting
y = KE (µ̃1 − µ̃2 ) + ζ with ∥ζ∥C(E) ≤ ε:
∗

F (η) =

sup
∥ζ∥C(E) ≤ε

⟨η, ζ⟩ +

ψ + L∗E η
dµ̃1 + sup
W
Σ
µ̃2 (Σ)≤M0

Z

sup
µ̃1 (Σ)≤M0

−ψ − L∗E η
dµ̃2
W
Σ

Z

= ε∥η∥TV + M0 WW (ψ + L∗E η).
Replacing η by −η yields −F (0) = MW (ψ; E, ε, M0 ) = minη∈M(E) [ε∥η∥TV + M0 WW (ψ − L∗E η)]
with exact dual attainment.
5


Part (b). For any f1 , f2 ∈ KW with ∥f1 − f2 ∥C(E) ≤ 2ε, the midpoint y := 12 (f1 + f2 )|E ∈
C(E) ⊂ Bb (E) satisfies ∥y − fj |E ∥∞ ≤ ε (j = 1, 2), so every estimator Tb : Bb (E) → R incurs
error at least 12 |Lψ (f1 ) − Lψ (f2 )| on at least one of f1 , f2 ; taking the supremum gives Rnonlin ≥
1
∗ (y) :=
M (ψ; E, 2ε, M0 ) [11, 12]. Conversely, let η∗ attain (5) at tolerance 2ε and set Tbaff
R2 W
M0
E y dη∗ + 2 (u+ (η∗ ) − u− (η∗ )). For any f ∈ KW (with normalized measure µ̃ ≥ 0, µ̃(Σ) ≤ M0 )
R ψ−L∗ η

and ξ ∈ Bb (E) with ∥ξ∥∞ ≤ ε, the residual x := Σ WE ∗ dµ̃ lies in [−M0 u− (η∗ ), M0 u+ (η∗ )],
so midpoint centering (affine_midpoint_error_exact) gives
∗
Lψ (f ) − Tbaff
(f |E + ξ) ≤ ε∥η∗ ∥TV +


M0
1
u+ (η∗ ) + u− (η∗ ) = MW (ψ; E, 2ε, M0 ),
2
2
R

proving (6). For any homogeneous linear estimator Tblin (y) = E y dη, the worst-case risk
over f ∈ KW and ∥ξ∥∞ ≤ ε is ε∥η∥TV + M0 max(u+ (η), u− (η)), which yields (7) via 12 (u+ +
u− ) ≤ max(u+ , u− ) ≤ u+ + u− . Now set κK := 2 on general KW (where Kθ (ω) < 2,
even or whenhence |(L∗E η)(ω)/W (ω)| ≤ 2∥η∥TV and ∥f ∥C(E) ≤ 2M0 ) and κK := 1 on KW
ever W (ω) ≥ eβ|ω|/2 (where Kθ ≤ 1, |(L∗E η)/W | ≤ ∥η∥TV , and ∥f ∥C(E) ≤ M0 ). When ψ ≥ 0,
S := supΣ (ψ/W ) > 0, and ε ≥ κK M0 , every η ∈ M(E) obeys


ε∥η∥TV + M0 u+ (η) ≥ κK M0 ∥η∥TV + M0 S − κK ∥η∥TV + ≥ M0 S,
with equality at η = 0, so Rlin = M0 S. Meanwhile Tbaff ≡ 12 M0 S achieves Raff = 12 M0 S (matched
by taking f2 = 0 and f1 = M0 δωk /W (ωk ) with ψ(ωk )/W (ωk ) → S, which satisfy ∥f1 − f2 ∥C(E) ≤
κK M0 ≤ ε < 2ε), proving exact sharpness Rlin = 2 Raff (affine_vs_homogeneous_factor_two).
(Note that the factor κK = 2 on general asymmetric KW is indispensable: for β = 2, M0 = ε = 1,
E = {0.01}, Σ = {10}, W = ψ = cosh(10), we have K0.01 (10) = e9.9 / cosh(10) ≈ 1.8097, so
Tblin (y) = y(0.01)/K0.01 (10) achieves Rlin ≤ 0.5526 < 1 = 2Raff ; verified as a negative control in
tests/test_m4_paper12.py.)
Part (c). When E = EN ⊂ (0, β) is finite, each Kθi (ω) ≤ 2e− min(θi ,β−θi )|ω| lies in C0 (Σ), as
does ψ/W . Identifying (µ̃1 , µ̃2 ) with a single positive measure on the disjoint union Σ ⊔ Σ inside
C0 (Σ ⊔ Σ)∗ , the feasible set C is cut out of the weak*-compact set {µ̃1 (Σ) ≤ M0 , µ̃2 (Σ) ≤ M0 }
(where any vague mass escape is harmless because the two mass constraints are inequalities) by
the N linear moment inequalities |⟨Kθi , µ̃1 − µ̃2 ⟩| ≤ ε (i = 1, . . . , N ). Thus C is defined by N + 2
scalar linear constraints, and by Winkler’s extreme-point theorem [10] the weak*-continuous
linear objective ⟨ψ/W, µ̃1 − µ̃2 ⟩ attains its maximum at an extreme pair (µ̃∗1 , µ̃∗2 ) carrying at
most N + 2 total point masses.

3

Widened-Strip Zolotarev–Jacobi Blaschke Products and Exact
Conformal Persistence

Theorem 2.1 converts KMS continuation into an exact dual approximation problem, yet computing sharp rates directly from the dual requires balancing ℓ1 and supremum norms simultaneously.
We now resolve the baseline KMS cone KKMS (β, M0 ) completely by constructing an explicit
family of physical KMS correlators, widened-strip Zolotarev–Jacobi Blaschke products, that
saturate the complex-analytic Hardy-space upper bound at every real-time rapidity S ∈ R, even
down to zero UV cutoff θ0 = 0.
For β > 0 and θ0 ∈ [0, β/2), set the normalized cutoff angle θ̃0 := πθβ0 ∈ [0, π2 ), the
complementary elliptic moduli
k := cos θ̃0 ∈ (0, 1],

′

k := sin θ̃0 ∈ [0, 1),

6

π θ̃0
−
a := tan
4
2

!

=

1 − k′
∈ (0, 1],
k


and the conformal annulus radius of the slit strip Ωθ0 := Sβ \ [θ0 , β − θ0 ] [15, 16]:


Rθ0 := exp −

πK(k ′ )
2K(k)


∈ (0, 1)

(θ0 > 0),

R π/2

R0 := 1,

(8)

where K(k) := 0 (1 − k 2 sin2 ϕ)−1/2 dϕ and F (φ, k) := 0φ (1 − k 2 sin2 ϕ)−1/2 dϕ denote the
complete and incomplete elliptic integrals of the first kind. Along the real-time line z = β2 + is,
the harmonic measure of [θ0 , β − θ0 ] in Ωθ0 is [24]
R


ωθ0


πs


F arcsin sech β , sin θ̃0
β
+ is =
,
2
K(sin θ̃0 )


ω0


β
4
+ is = arctan e−π|s|/β .
2
π


(9)

iπz/β

Under the strip-to-disk biholomorphism u(z) := eeiπz/β −i
, Sβ maps onto D, the Euclidean arc
+i
[θ0 , β − θ0 ] maps onto the purely imaginary slit [−ia, ia], and z = β2 + is maps onto the real
πs
diameter u = − tanh( 2β
) ∈ (−1, 1). For each integer m ≥ 1 and θ0 ∈ (0, β/2), define the
degree-2m Zolotarev–Jacobi Blaschke product on Sβ :
B2m (z; θ0 ) :=

m
Y


byj u(z) ,

j=1

u2 + y 2
by (u) :=
,
1 + y 2 u2

2j − 1
yj := a sn
K(a2 ), a2 ,
2m


(10)

where sn(·, k1 ) is the Jacobi elliptic sine of modulus k1 = a2 (parameter m1 = a4 ). To
lift B2m into KKMS (β, M0 ) − KKMS (β, M0 ), for any strip-widening parameter δ > 0 we set
πK(sin θ̃

θ̃

)

β
0,δ
0,δ
π
π
0 +δ)
κ := β+2δ
∈ (0, 1), θ̃0,δ := π(θ
β+2δ ∈ (0, 2 ), aδ := tan( 4 − 2 ) ∈ (0, 1), Rθ0 ,δ := exp(− 2K(cos θ̃ ) ),
0,δ

uδ (z) := u(κ(z + δ)), and
B2m,δ (z; θ0 ) :=

m
Y

2j − 1
yj,δ := aδ sn
K(a2δ ), a2δ .
2m


byj,δ uδ (z) ,

j=1


(11)

πδ
Note that B2m,δ remains well-defined at zero UV cutoff θ0 = 0, because θ̃0,δ = β+2δ
> 0 enforces
aδ < 1 for every δ > 0.

Theorem 3.1 (Exact Zolotarev–Jacobi Annulus Factorization and Conformal Persistence on
KKMS ). Let β > 0 and M0 > 0.
(a) Exact modular equioscillation and annulus infinite-product factorization: For
every θ0 ∈ (0, β/2) and m ≥ 1, let Φθ0 : Ωθ0 → A(Rθ0 ) = {Rθ0 < |ζ| < 1} be the unique
conformal map sending ∂Sβ to |ζ| = 1, [θ0 , β − θ0 ] to |ζ| = Rθ0 , and β2 + is (s ≥ 0) to
ωθ ( β +is)

ζ = Rθ0 0 2

∈ (Rθ0 , 1). Writing Q := Rθ8m
:
0

(i) (Exact finite-m equioscillation): On the Euclidean arc [θ0 , β − θ0 ], B2m is real-valued,
attains 2m + 1 alternating extrema of equal magnitude, and obeys


max

θ∈[θ0 ,β−θ0 ]

B2m (θ; θ0 ) = B2m

ϑ2 (0, Rθ8m
)
β
0
; θ0 = B2m (θ0 ; θ0 ) =
< 2Rθ2m
.
8m
0
2
ϑ3 (0, Rθ0 )


(12)

(ii) (Exact annulus product and strict pointwise real-time floor): Throughout Ωθ0 with
ζ = Φθ0 (z),
B2m (z; θ0 ) = ζ

2m


∞
Y
1 + Rθ4m
Q2j ζ −4m 1 + Rθ12m
Q2j ζ 4m
0
0
.

4m
12m
j=0

1 + Rθ0 Q2j ζ 4m 1 + Rθ0 Q2j ζ −4m

(13)

In particular, along the real-time axis z = β2 + is, B2m ( β2 + is; θ0 ) is even, strictly
increasing in |s|, and satisfies the strict non-asymptotic lower bound
2m ωθ ( β +is)
Rθ0 0 2
< B2m


β
+ is; θ0 < 1
2


7

∀m ≥ 1, ∀s ∈ R.

(14)


(b) Uniform sub-polynomial Plancherel KMS norm bound: For every θ0 ∈ [0, β/2),
m ≥ 1, and δ > 0, there exists
an even signed Borel measure ν2m,δ = δ0 + ρ2m,δ (ω) dω on
R ∞ −(z−β/2)ω
e
dν2m,δ (ω) on Sβ with finite KMS total-variation
R such that B2m,δ (z; θ0 ) = −∞
norm
v
u

2u
2m
∥ν2m,δ ∥KMS ≤ 1 + tδ −1 (β + 2δ) 4 ln
π
1 − a2δ

!

!

=: CZol (m, δ, θ0 ).

+2

(15)

0
Consequently, the positive Jordan decomposition f (1) − f (2) = CMZol
B2m,δ places f (1) , f (2)
inside KKMS (β, M0 ).

(c) Exact pointwise persistence down to zero UV cutoff θ0 = 0: For every θ0 ∈ [0, β/2)
(including θ0 = 0) and every real-time rapidity S ∈ R,
ln MKMS
β
δS (θ0 ; ε, M0 )
lim
= ωθ0
+ iS .
ε↓0
ln ε
2


(16)

(d) Smearing classification and polynomial-tail bracket on KKMS (β, M0 ): Let θ0 ∈
[0,
β/2), L := ln(2M0 /ε), and let φ ∈ L1 (R) be an even non-negative test function with
R
R φ(s) ds = 1:
(i) Compact support supp(φ) ⊂ [−S, S] (with

RS

S−η φ > 0 for every η > 0):

ln MKMS
(θ0 ; ε, M0 )
β
φ
lim
= ωθ0
+ iS .
ε↓0
ln ε
2


q

q

(ii) Stretched-exponential / Gelfand–Shilov tail c1 e−c|s| ≤ φ(s) ≤ c2 e−c|s| (q > 0, c > 0):
− ln MKMS
(θ0 ; ε, M0 )
β
φ
lim
=c
q
ε↓0
(ln L)
π

 q

,

(17)

independent of θ0 ∈ [0, β/2) (including θ0 = 0). In particular, q = 2 (Gaussian φσ , c =
1
) yields − ln MKMS
∼ 2σ1 2 ( βπ )2 (ln L)2 , and q = 1 (exponential / Lorentzian–Breit–
σ
2σ 2
Wigner spectral kernels) yields the exact logarithmic power law MKMS
= L−cβ/π+o(1) .
φ
(iii) Polynomial tail c1 (1 + |s|)−r ≤ φ(s) ≤ c2 (1 + |s|)−r (r > 1): for all θ0 ∈ (0, β/2) and
sufficiently small ε > 0, we have the two-sided double-logarithmic bracket
c− (ln L)−(r−1/2) ≤ MKMS
(θ0 ; ε, M0 ) ≤ c+ (ln L)−(r−1) .
φ
(e) Exponential two-sided KMS versus one-sided Osterwalder–Schrader separation:
Comparing against the one-sided reflection-positive cone


KOS (M0 ) := f (z) =

Z ∞

−zE

e


dµ(E) : µ ∈ M+ ([0, ∞)), µ([0, ∞)) ≤ M0

0

observed on the same bounded Euclidean interval E = [θ0 , β − θ0 ] (0 < θ0 < β/2), the
Gaussian-smeared error along z = β2 + is obeys the upper bound


2/3
MOS
σ [θ0 , β − θ0 ]; ε, M0 ≤ 4M0 exp −c1 (θ0 , β, σ) L


(18)

for all sufficiently small ε > 0, giving an exponential upper-versus-lower separation against
the two-sided KMS barrier exp(− 2σ1 2 ( βπ )2 (ln L)2 ) (whether the L2/3 exponent in (18) is
sharp on KOS is left open).
8


Proof. Part (a). Since k 2 + k ′2 = 1 and a = (1 − k ′ )/k, the descending Landen identity
(landen_modulus_identity) gives a2 = (1 − k ′ )/(1 + k ′ ), so Gauss–Landen’s transformation
′
′ 2
′
′
′ 2
2
′
yields K(a2 ) = 1+k
2 K(k) and K (a ) = (1 + k )K(k ), whence K (a )/K(a ) = 2K(k )/K(k)
and Rθ40 = exp(−πK ′ (a2 )/K(a2 )).

Inspect B2m (z; θ0 ) =

u2 +yj2
j=1 1+y 2 u2

Qm

as a meromorphic

j

function of ζ = Φθ0 (z) on A(Rθ0 ). Each factor by (u) is unimodular on |u| = 1 (Lean 4:
blaschke_unimodular_identity), strictly positive and strictly increasing in u2 on (−1, 1)
(blaschke_factor_strict_lt_one and blaschke_strict_monotone_in_u2), and real-valued
on the slit u = it ∈ [−ia, ia]. Under the elliptic uniformization u = −ia sn(W, a2 ), the slit
[−ia, ia] maps to W ∈ [−K(a2 ), K(a2 )], the half-axis u ∈ (−1, 0) (z = β2 + is, s > 0) maps to the
√
πs
imaginary segment W = −iv (v ∈ (0, 12 K ′ (a2 )) with −a sc(v, 1 − a4 ) = u = − tanh( 2β
)), and
1−2v/K ′ (a2 )

ωθ ( β +is)

πi
∈
the annulus coordinate satisfies ζ = Rθ0 exp( 2K(a
= Rθ0 0 2
2 ) W ) with ζ = Rθ0
(Rθ0 , 1) along s > 0 (verified to 85 dps in src/hp_certify.py). The 2m zeros u = ±iyj at
2
4m = −R4m
W = ± 2j−1
θ0
2m K(a ) lift to 4m simple zeros on |ζ| = Rθ0 at the exact roots of ζ
(each interior slit zero appearing on both banks of the slit). Since B2m is real on the real
interval ζ ∈ (Rθ0 , 1), Schwarz reflection across the real axis gives B2m (ζ̄) = B2m (ζ). Combining this with reflection across |ζ| = 1 (|B2m | = 1 =⇒ B2m (1/ζ̄) = 1/B2m (ζ)) and
across |ζ| = Rθ0 (B2m ∈ R =⇒ B2m (Rθ20 /ζ̄) = B2m (ζ)) extends B2m meromorphically
to C∗ with B2m (1/ζ) = 1/B2m (ζ), B2m (Rθ20 /ζ) = B2m (ζ), B2m (Rθ20 ζ) = 1/B2m (ζ), and
B2m (Rθ40 ζ) = B2m (ζ). Its divisor in the fundamental annulus Rθ20 < |ζ| ≤ Rθ−2
consists precisely
0
−4m
4m
4m
4m
of simple zeros at ζ = −Rθ0 and simple poles at ζ = −Rθ0 . Denoting the right-hand side
of (13) by P2m (ζ), direct substitution confirms P2m (1/ζ) = 1/P2m (ζ), P2m (Rθ20 /ζ) = P2m (ζ), and
identical simple zeros and poles in Rθ20 < |ζ| ≤ Rθ−2
. By Liouville’s theorem on the elliptic curve
0
C∗ /⟨Rθ40 ⟩, B2m /P2m is constant; evaluating at ζ = 1 (u = −1, where B2m (−1) = P2m (1) = 1)
proves (13).
π
π π
On |ζ| = Rθ0 (ζ = Rθ0 eiϕ , with ϕ = 2K(a
2 ) W ∈ [− 2 , 2 ] covering the full Euclidean

arc [θ0 , β − θ0 ] once), setting ψ := 4mϕ ∈ [−2mπ, 2mπ] gives ζ 4m = Rθ4m
eiψ and Q = Rθ8m
.
0
0
ψ
2m
2imϕ
−iψ
1/4
Extracting the j = 0 factor Rθ0 e
(1+e ) = 2Q cos( 2 ) in (13) and shifting k = j+1 in the
remaining terms yields the exact Jacobi-theta identity (verified to 75 dps in src/hp_certify.py)


iϕ

B2m Rθ0 e ; θ0


2k
4k
2Q1/4 cos( ψ2 ) ∞
k=1 (1 + 2Q cos ψ + Q )
Q∞
=
2k−1 cos ψ + Q4k−2 )
k=1 (1 + 2Q


ϑ2 (ψ/2, Q) q
K(kQ )
=
= kQ cd
ψ, kQ ,
ϑ3 (ψ/2, Q)
π

Q

where kQ := (ϑ2 (0, Q)/ϑ3 (0, Q))2 ∈ (0, 1) is the elliptic modulus of nome Q. Since dn2 (w, kQ ) =
2 ) sn2 (w, k ) ≥ cn2 (w, k ) for all w ∈ R, we have | cd(w, k )| ≤ 1 evcn2 (w, kQ ) + (1 − kQ
Q
Q
Q
erywhere, with equality if and only if sn(w, kQ ) = 0, i.e. ψ = 2πr (r = −m, . . . , m), where
cd(2rK(kQ ), kQ ) = (−1)r . Thus B2m attains 2m + 1 alternating extrema of exact magnitude
p
Q∞
1+Q2k 2
2m
kQ = ϑ2 (0, Q)/ϑ3 (0, Q) = 2Rθ2m
k=1 ( 1+Q2k−1 ) < 2Rθ0 on [θ0 , β − θ0 ] (hitting z = θ0 at
0
r = −m, z = β2 at r = 0, and z = β − θ0 at r = m), proving (12). Along z = β2 + is,
ωθ ( β +is)

ζ = Rθ0 0 2
∈ (Rθ0 , 1), so x := ζ 4m ∈ (Rθ4m
, 1). For every j ≥ 0, setting Aj := Rθ4m
Q2j and
0
0
12m
2j
Bj := Rθ0 Q = QAj < Aj , the identity
(1 + Aj /x)(1 + Bj x) − (1 + Aj x)(1 + Bj /x) = (Aj − Bj )(x−1 − x) > 0
(annulus_product_factor_gt_one) shows that every factor in (13) strictly exceeds 1, proving (14).
Part (b). Set g2m,δ (s) := B2m,δ ( β2 + is; θ0 ) − 1. Because uδ ( β2 + is) = − tanh( πκs
2β ) is
holomorphic on | Im s| < β2 + δ, g2m,δ is even, real on R, holomorphic on | Im s| < β2 + δ, and
9


decays exponentially as | Re s| → ∞
uniformly on | Im s| ≤ yshift := β2 + 2δ . Shifting the FourierR
∞
1
isω g
yshift ω ρ
inversion contour ρ2m,δ (ω) = 2π
2m,δ (s) ds to s = t + iyshift gives e
2m,δ (ω) =
−∞ e
1 R∞
itω
e
g
(t
+
iy
)
dt.
Applying
Plancherel’s
theorem
yields
shift
2m,δ
2π −∞
Z ∞

2yshift ω

e
0

1
|ρ2m,δ (ω)| dω ≤
2π
2

Z ∞

2

g2m,δ (t + iyshift ) dt.

−∞

2(β+2δ)
β+δ
dx) and y := πκy2βshift = π4 β+2δ
∈ (0, π4 ), and set u(x) :=
Substitute x = πκt
2β (dt =
π

− tanh(x + iy). Since u(−x) = −u(x) and B2m,δ is even with real coefficients, |1 − B2m,δ (u(x))|
2
2
is even in x. For x ≥ 0, we have |u(x)|2 = cosh(2x)−cos(2y)
cosh(2x)+cos(2y) < 1 and |1 − u(x) | = | sech (x + iy)| =
2
−2x (since cos(2y) > 0). Moreover, |1 + y 2 u(x)2 | ≥ 1 − a2 |u(x)|2 > 1 − a2 ,
j,δ
δ
δ
cosh(2x)+cos(2y) < 4e
so by the complement identity 1 − byj,δ (u) =

2 )
(1−u2 )(1−yj,δ
(blaschke_complement_identity)
2
2
1+yj,δ u

and telescoping (telescoping_product_bound):


4m
1 − a2δ

2

|1 − B2m,δ (u(x))| ≤ min4,



!2

e−4x  .

2m
Splitting at x0 := 12 ln 1−a
> 0 yields
2


δ

Z ∞
−∞

Hence

|1 − B2m,δ (u(x))| dx ≤ 2
2
2m,δ (ω)| dω

0

cosh( βω
2 )≤e

4 dx +

βω
2

−4(x−x0 )

4e
x0

0

R ∞ 2y ω
e shift |ρ

Z ∞

Z ∞

Z x0

2

β+2δ
2m
(4 ln( 1−a
2 ) + 2).
π2
δ

≤

2m
dx = 4 ln
1 − a2δ


!

+ 2.

Finally, since ρ2m,δ is even and

for ω ≥ 0, Cauchy–Schwarz gives

∞

βω
−yshift ω  yshift ω
cosh
cosh( βω
e
|ρ2m,δ (ω)| dω
|ρ2m,δ (ω)| dω = 2
2 )e
2
−∞
0


Z

Z ∞

≤2

e−δω dω

1/2 Z ∞

0

e2yshift ω |ρ2m,δ (ω)|2 dω

1/2

,

0

which evaluates to (15) (cross-checked by quadrature in src/hp_certify.py).
ln MKMS

Part (c). The upper bound lim inf ε↓0 lnδεS ≥ ωθ0 ( β2 + iS) follows from the two-constants
theorem on Ωθ0 . For the matching lower bound, let L := ln(2M0 /ε) → ∞, choose δ := (ln L)−1
(valid uniformly for both θ0 > 0 and θ0 = 0), and pick the smallest integer m ≥ 1 such that
2M0
2m
CZol (m,δ,θ0 ) Rθ0 ,δ ≤ ε.

2 sin θ̃

Since 1 − a2δ = 1+sin θ̃0,δ ≥ c1 δ = c1 (ln L)−1 and ln(1/Rθ0 ,δ ) ≥ c2 / ln ln L
0,δ

2

π
(approaching ln(1/Rθ0 ) > 0 for θp
0 > 0, and 4 ln ln L (1 + o(1)) for θ0 = 0), we obtain m =
O(L ln ln L) and by (15) CZol = O( ln L · ln(L ln L ln ln L)) = O(ln L), so ln CZol = O(ln ln L) =
phys
0
o(L). By (12) and Part (b), H2m,δ
:= CMZol
B2m,δ = f (1) − f (2) satisfies f (1) , f (2) ∈ KKMS (β, M0 )
phys
and sup[θ0 ,β−θ0 ] |H2m,δ
| ≤ ε. By (14) on Sβ+2δ ,
phys
H2m,δ


β
+ iS
2


>

M0 2m ωθ0 ,δ ( β2 +iS)
R
.
CZol θ0 ,δ

Since 2m ln(1/Rθ0 ,δ ) = L + O(ln ln L) and ωθ0 ,δ ( β2 + iS) → ωθ0 ( β2 + iS) continuously as δ =
4
−π|S|/β )), dividing − ln(·)
(ln L)−1 ↓ 0 (including at θ0 = 0, where π2 arcsin sech( πS
β ) = π arctan(e
by L establishes (16).
2
Part (d). Because ωθ0 ( β2 + is) = K(sin
e−π|s|/β (1 + O(e−2π|s|/β )) as |s| → ∞ (for every
θ̃ )
0

θ0 ∈ [0, β/2)),

splitting the H ∞ (S

β ) upper bound

10

R

β
R φ(s)|h( 2 + is)| ds at |s|

= S∗ gives:


(i) For compact support supp(φ) ⊂ [−S, S], monotonicity of ωθ0 yields the upper bound
phys
ε ωθ0 ( β2 +iS)
2M0 ( 2M
)
, while restricting the positive witness H2m,δ
to [S − η, S] and letting η ↓ 0
0
q
q
β
−c|s|
−c|s|
matches ωθ0 ( 2 + iS). (ii) For c1 e
≤ φ(s) ≤ c2 e
(q > 0), choosing S∗ := βπ (ln L − (q +
R
q
1) ln ln L) makes L ωθ0 ( β2 + iS∗ ) ≍ (ln L)q+1 ≫ (ln L)q , while |s|>S∗ φ(s) ds = O(S∗1−q e−cS∗ ) has
ln(S∗1−q ) = O(ln ln L) = o((ln L)q ), so the tail dominates at exp(−c( βπ )q (ln L)q (1 + o(1))). For
phys
the matching lower bound inside KKMS (β, M0 ), take H2m,δ
with δ := (ln L)−1 uniformly for
all θ0 ∈ [0, β/2) (including θ0 = 0) and m as in Part (c), so 2m ln(1/Rθ0 ,δ ) ≤ L + O(1) and
1
ln CZol = O(ln ln L) = o((ln L)q ) for every q > 0. Moreover, for any s > 0 with sech( πκs
β ) ≤ 2 , (9)
−πκs/β . Setting
and K(sin θ̃0,δ ) ≥ π2 give the uniform estimate ωθ0 ,δ ( β2 + is) ≤ √23 sech( πκs
β ) < 3e
β
S0 := πκ
ln(3L) = βπ (1 + β ln2 L ) ln(3L) = βπ ln L + O(1) therefore enforces ωθ0 ,δ ( β2 + is) < L1

for all s ≥ S0 , hence B2m,δ ( β2 + is) > e−2 by (14). Restricting the integral to [S0 , S0 + 1]
q
0
yields MKMS
≥ ec21CMZol
e−c(S0 +1) , whose − ln(·)/(ln L)q limit equals c( βπ )q for every q > 0 and
φ
every θ0 ∈ [0, β/2). (iii) For polynomial tails c1 (1 + |s|)−r ≤ φ(s) ≤ c2 (1 + |s|)−r (r > 1)
and θ0 ∈ (0, β/2), splitting the upper bound at S∗ = βπ (ln L − 2 ln ln L) yields O((ln L)−(r−1) ).
For the lower bound, fix δ = β4 (independent of ε): then the Plancherel bound (15) gives
√
√
CZol (m, β4 , θ0 ) = O( ln m) = O( ln L), while B2m,δ ( β2 + is) > e−2 for all s ≥ S0 = 3β
2π ln(3L),
c1 M0 R ∞
−r
−(r−1/2)
KMS
).
so integrating over [S0 , ∞) yields Mφ
≥ e2 CZol S0 (1 + s) ds = Ω((ln L)
Part (e). Every f ∈ KOS (M0 ) extends holomorphically to C+ = {Re z > 0} with |f (z)| ≤ M0 .
Under the Cayley map w = z−1
z+1 : C+ → D, the compact interval [θ0 , β−θ0 ] maps to a compact real
subinterval bounded away from ∂D, so by Hopf’s boundary-point lemma the harmonic measure
c′0 τ
4c0 τ
ωOS of [θ0 , β − θ0 ] in C+ \ [θ0 , β − θ0 ] obeys ωOS (τ + is) ≥ c0 (θ0 , β)(1 − |w|2 ) = (τ +1)
2 +s2 ≥ τ 2 +s2
for all τ ≥ β2 and s ∈ R. Since φσ is entire and h = f (1) − f (2) is bounded and holomorphic on
C+ , Cauchy’s theorem shifts the real-time contour from z = β2 + is to z = τ + is (τ > β2 ):
(τ −β/2)2

Z ∞

β
2M0 e 2σ2
√
φσ (s) h
+ is ds ≤
2
2πσ
−∞


Z ∞

2

e
−∞

− s2
2σ

c′ τ
exp −L 2 0 2 ds.
τ +s


2


c′ L

τ
0
Splitting at |s| = 2τ bounds the core |s| ≤ 2τ by 2M0 exp( 2σ
2 − 5τ ) and the tail |s| >
c′ σ 2

2

3τ
1/3 (valid once τ > β ) yields (18) with c =
0
2τ by 2M0 exp(− 2σ
1
2 ). Choosing τ := ( 5 L)
2
′

1 c0 σ
( 5
2σ 2

2

)2/3 .

Table 1: Certified Zolotarev–Jacobi conformal moduli Rθ0 , decay exponents γZol (θ0 ) =
ln(1/Rθ0 ), and pointwise real-time Hölder exponents ωθ0 ( π2 + is) (β = π, 85-dps certified
in src/hp_certify.py).

4

θ0

Rθ0

γZol (θ0 ) = ln(1/Rθ0 )

ωθ0 ( π2 + i)

ωθ0 ( π2 + 2i)

0◦ (continuum)
15◦
30◦
45◦ (self-dual)
60◦

1
0.4037741136
0.2929090878
0.2078795764
0.1340611316

0
0.9068996821
1.2278929987
1.5707963268 (π/2)
2.0094593770

0.4488340287
0.4433995131
0.4264760684
0.3961121301
0.3486625087

0.1712736312
0.1684773511
0.1600724259
0.1459819775
0.1258949559

The Complete (p, q) Modular-Nuclearity Phase Diagram

Theorem 3.1 proves that KMS spectral positivity alone never breaks the double-logarithmic
barrier on Sβ . We now determine how additional spectral decay in the Buchholz–Wichmann
/ Buchholz–D’Antoni–Longo modular-nuclearity hierarchy [6, 7] breaks this barrier across the
11


entire (p, q) plane. For nuclearity order p ∈ (1, ∞) with scale a > 0, or p = 1 with scale a ≥ 0,
define the modular-nuclearity KMS cone
even
Knuc (p, a; β, M0 ) := KW
(β, M0 ; R),
p,a

βω a|ω|p
Wp,a (ω) := cosh
e
2


(19)

(so Knuc (1, 0; β, M0 ) = KKMS (β, M0 )), and for p = ∞ (finite-bandwidth lattice Hamiltonians or
energy-projected sectors supp(µ) ⊂ [−Ω, Ω] with Ω > 0), define
even
Knuc (∞, Ω; β, M0 ) := KW
(β, M0 ; [−Ω, Ω]).
0
p
For p ∈ (1, ∞), let p∗ := p−1
∈ (1, ∞) denote the Hölder conjugate ( p1 + p1∗ = 1, with p∗ = 1 at
p = ∞) and let
1
∗
a∗ := ∗
= (p − 1)p−p a−1/(p−1)
(20)
1/(p−1)
p (pa)
∗

be the Legendre–Fenchel dual constant (supω≥0 (xω − aω p ) = a∗ xp for all x ≥ 0,R with a∗ = Ω
at p = ∞). Let φ ∈ L1 (R) be an even non-negative real-time test function with R φ(s) ds = 1
q
q
satisfying c1 e−c|s| ≤ φ(s)
≤ c2 e−c|s| (q ∈ (0, ∞), c > 0, 0 < c1 ≤ c2 ), or compact support
RS
supp(φ) ⊂ [−S, S] with S−η φ > 0 for every η > 0 (q = ∞), observed on E = [θ0 , β − θ0 ]
with half-width b := β2 − θ0 > 0. Write Mp,q (ε) for the physical minimax modulus (3) and
L := ln(2M0 /ε).
Theorem 4.1 (Complete (p, q) Modular-Nuclearity Phase Diagram and Critical Hyperbola
1
1
p + q = 1). For every β > 0, θ0 ∈ [0, β/2), a > 0 (with a ≥ 0 permitted at p = 1, and Ω > 0 at
p = ∞), c > 0, and M0 > 0, the physical KMS minimax error Mp,q (ε) divides into four sharp
phases separated by p = 1 and the Hölder-conjugate hyperbola p1 + 1q = 1:
(a) Phase I (Finite-strip / exponential nuclearity, p = 1, a ≥ 0, q ∈ (0, ∞]): For
q ∈ (0, ∞), the double-logarithmic barrier persists with the exact strip-widening amplification
q
factor (1 + 2a
β ) :


β + 2a q
− ln M1,q (ε)
=c
,
(21)
lim
ε↓0
(ln L)q
π
while for q = ∞ (supp(φ) ⊂ [−S, S]), the exact Hölder exponent is ωθ0 +a ( β+2a
+ iS) on
2
Sβ+2a .
(b) Phase II (Subcritical super-exponential nuclearity, p ∈ (1, ∞), p1 + 1q > 1, i.e.
+
q < p∗ ): There exist constants 0 < c−
II ≤ CII < ∞ (depending on p, q, a, c, with explicit
−
+
formulas for cII across all p ∈ (1, ∞) and for CII
at p ≥ 2) such that for all sufficiently
small ε > 0,

 ∗
L q/p
−
+ q/p∗
cII
≤ − ln Mp,q (ε) ≤ CII
L
,
(22)
ln L
establishing the exact double-logarithmic stretched exponent


ln − ln Mp,q (ε)
q
1
lim
= ∗ =q 1−
ε↓0
ln ln(2M0 /ε)
p
p


∈ (0, 1).

(23)

+
Moreover, the upper ceiling constant satisfies: (i) CII
≤ c (4a)q/2 (1+o(1)) at p = 2 (Gaussian
∗ −q/p∗
+
π
p
wavepacket); (ii) CII ≤ c (a∗ λp )
(1 + o(1)) with λp := min( 12 , sin 2p
) for all real p > 2;
+
and (iii) CII < ∞ via an explicit infinite-sinc witness for every real p ∈ (1, 2).

(c) Phase III (Critical Hölder hyperbola, p ∈ (1, ∞), p1 + 1q = 1, i.e. q = p∗ ): Along the
critical curve (including Gaussian nuclearity paired with Gaussian boost smears, p = q = 2),

12


+
there exist explicit constants 0 < c−
III ≤ cIII < ∞ (depending on p, a, c) such that for all
sufficiently small ε > 0,

c−
III

L
L
≤ − ln Mp,p∗ (ε) ≤ c+
.
III
ln L
ln L

(24)
√

π 2a
At p = q = 2 (c = 2σ1 2 ), the explicit upper constant satisfies c+
III ≤
σ (1 + o(1)). In
α
particular, Phase III strictly defeats every power-law Hölder rate ε (α > 0).

(d) Phase IV (Supercritical Hölder regime, p ∈ (1, ∞], p1 + 1q < 1, i.e. q > p∗ ): Power-law
Hölder stability holds with the exact universal exponent
ln Mp,q (ε)
p∗
p
=1−
=1−
∈ (0, 1],
ε↓0
ln ε
q
(p − 1)q

lim

(25)

q

Real-time test-function decay exponent q (|φ(s)| ≍ e−c|s| )

completely independent of a (or Ω), c, β, and θ0 . In particular, for finite-bandwidth compact
spectra (p = ∞, p∗ = 1) paired with Gaussian smears (q = 2), the exact minimax Hölder
exponent is α(∞, 2) = 12 ; and for compactly supported real-time smears (q = ∞, any
p ∈ (1, ∞]), near-Lipschitz stability α(p, ∞) = 1 holds.

Phase III critical hyperbola p1 + 1q = 1 (− ln M = Θ(L/ ln L))
Phase I strip boundary p = 1 (double-log (ln L)q )

Phase IV: Supercritical
Hölder
p
M = ε1− (p−1)q +o(1)

4

1

(4, 2): α = 3
(2, 2): Gaussian-on-Gaussian

2
∗
(2, 1): q/p
= 12 II: Subcritical Stretched-Exp
Phase

ln(− ln M)/ ln L → q/p∗

1

1.5

2

2.5

3

3.5

4

4.5

5

5.5

6
a|ω|p

Modular-nuclearity order p (weight Wp,a (ω) = cosh( βω
2 )e

)

Figure 1: The complete (p, q) modular-nuclearity phase diagram (Theorem 4.1), showing the
Phase I finite-strip boundary p = 1, the Phase II subcritical stretched-exponential region
1
1
1
1
p + q > 1, the Phase III critical Hölder hyperbola p + q = 1 (passing through Gaussian-onGaussian (2, 2) with − ln M = Θ(L/ ln L)), and the Phase IV supercritical universal Hölder
p
region p1 + 1q < 1 with exact exponent α(p, q) = 1 − (p−1)q
.
a|ω| ≍ cosh( (β+2a)ω ) up to constant factors in
Proof. Part (a) (Phase I, p = 1). Since cosh( βω
2 )e
2
[1, 2], the cone Knuc (1, a; β, M0 ) is equivalent (up to rescaling M0 by 2) to KKMS (β + 2a, M0 )
observed on the shifted subarc [θ0 + a, (β + 2a) − (θ0 + a)] ⊂ Sβ+2a . Applying Theorem 3.1(c)–(d)
with strip width β + 2a yields (21) and the widened-strip Hölder exponent ωθ0 +a ( β+2a
2 + iS).

13


Entire growth and explicit Chebyshev coefficient bounds R(p ∈ (1, ∞]). For any h = f (1) −
f (2) with f (j) ∈ Knuc (p, a; β, M0 ) (signed measure ν with Wp,a d|ν| ≤ 2M0 ), h( β2 + w) =
R −wω
p
dν(ω) extends to an entire function of w = x + iy ∈ C. Since Wp,a (ω) ≥ ea|ω| , Young’s
Re
∗
inequality xω − aω p ≤ a∗ |x|p (p ∈ (1, ∞), and |x||ω| ≤ Ω|x| for p = ∞) gives
β
h
+ x + iy
2


≤ 2M0 exp a∗ |x|p

∗


∀x, y ∈ R.

(26)

β
Expand h( β2 + w) = ∞
n=0 cn Tn (w/b) on [−b, b] (b = 2 − θ0 > 0). From ∥h∥C([θ0 ,β−θ0 ]) ≤ ε we
get |cn | ≤ 2ε for all n ≥ 0. On the Bernstein ellipse Eρ = {w = 2b (ρeiϕ + ρ−1 e−iϕ )} with ρ ≥ 2,
∗
p∗
maxEρ | Re w| = 2b (ρ + ρ−1 ) ≤ 58 bρ, so setting A1 := a∗ ( 54 )p gives |h( β2 + w)| ≤ 2M0 exp(A1 ( bρ
2) )
p∗
on Eρ . By Cauchy’s estimate, |cn | ≤ 4M0 ρ−n exp(A1 ( bρ
2 ) ) for every ρ ≥ 2. Optimizing at
bρ
n
1/p∗ (valid for all n ≥ n := ⌈p∗ A bp∗ ⌉, where ρ ≥ 2) yields the completely explicit
0
1
2 = ( p ∗ A1 )
high-mode bound
 n 
 ∗
b
A1 ep∗ n/p
|cn | ≤ 4M0
∀n ≥ n0 .
(27)
2
n

P

R

Unified truncated-Chebyshev upper bound for Phases II and III (p ∈ (1, ∞), q ≤ p∗ ). Split
β
β
R φ(s)|h( 2 + is)| ds at |s| = S∗ ≥ max(1, b). On |s| > S∗ , |h( 2 + is)| ≤ 2M0 gives tail integral ≤
max(0,1−q) −cS∗q

4M0 c2 S∞∗ e−cs ds ≤ 2M0 C2 S∗
so (27) yields
q

R

e

|cn | |Tn (is/b)| ≤ 4M0
∗

√

2

2

. On |s| ≤ S∗ , |Tn (is/b)| ≤ ( |s|+ bb +s )n ≤ ( 3Sb ∗ )n ,

3S∗
2


1/p∗ !n

A1 ep∗
n

∀n ≥ n0 .

∗

∗

Choosing N := max n0 , ⌈K0 S∗p ⌉ with K0 := ep +1 A1 p∗ ( 32 )p ensures every term n ≥ N is
P
−N . Meanwhile PN −1 2ε( 3S∗ )n ≤ 4ε( 3S∗ )N =
at most 4M0 e−n , so ∞
n=N |cn ||Tn (is/b)| ≤ 8M0 e
n=0
b
b


1/p∗

∗

L
8M0 exp(−L + N ln 3Sb ∗ ). Setting S∗ := 4Kp0 ln
makes N ln 3Sb ∗ ≤ 12 L for all large L, so
L
∗
the low-mode error is ≤ 8M0 e−L/2 , the high-mode error is ≤ 8M0 exp(− 4plnLL ), and the tail error
∗

max(0,1−q)

∗

∗

max(0,1−q)

p
is ≤ 2M0 C2 S∗
exp(−c( 4K
)q/p ( lnLL )q/p ) (whose polynomial prefactor S∗
con0
∗
∗
q/p
tributes only O(ln L) = o((L/ ln L)
) in the exponent). Because q ≤ p , the tail term dominates
c p∗ q/p∗
∗
(or matches at q = p ), proving the left-hand inequalities of both (22) (with c−
)
II := 2 ( 4K0 )
p∗ cp∗
−
1
and (24) (with cIII := 2 min( 4 , 4K0 ) absorbing all constant and polynomial prefactors for large
L).
Part (b) lower-bound witnesses (Phase II, p ∈ (1, ∞), q < p∗ ).

(i) Case p = 2 (Gaussian wavepacket): Fix any A > a and S > 0, and set ρS (ω) :=
2
√ 1 cos(Sω) e−Aω . Its W2,a -norm is finite and independent of S:
π/A

1
∥ρS ∥W2,a ≤ p
π/A

βω −(A−a)ω2
cosh
e
dω =
2
R


Z


s

A
β2
exp
A−a
16(A − a)

!

=: CA < ∞.

Its Euclidean transform on w ∈ [−b, b] is exact:


hS

"

β
(w + iS)2
+ w = Re exp
2
4A


!#

w2 − S 2
= exp
4A

!


cos

wS
2A


,
2

2

M0
M0
b −S
(1) − f (2) (f (j) ∈ K
0
so M
nuc (2, a; β, M0 )) satisfies sup[−b,b] | CA hS | ≤ CA exp( 4A ),
C A hS = f
√
S2
giving L = 4A
+ OA (1), i.e. S = 2 AL + OA (1). On the real-time axis, hS ( β2 + is) =
R
2
β
1 −(s−S)2 /(4A)
0
+ e−(s+S) /(4A) ) > 0; restricting R φ(s) M
2 (e
CA hS ( 2 + is) ds to |s − S| ≤ 1 yields
q
1 M0 −1/(4A) −c(S+1)
M2,q (ε) ≥ c2C
e
e
. Taking − ln(·)/Lq/2 as S → ∞ and then A ↓ a yields
A

lim supε↓0

− ln M2,q
≤ c (4a)q/2 .
Lq/2

14


(ii) Case p > 2 (self-convolved holomorphic-regularized wavepacket): Fix A > a, set A0 := 2p−1 A,
λp S 1/(p−1)
π
λp := min( 12 , sin 2p
), and for large S > 0 set R := ( pA
)
≥ 1 and g0,R (ω) :=
0
(2)

exp(−A0 (ω 2 + R2 )p/2 ). Define the self-convolved spectral density gR := g0,R ∗ g0,R and
(2)
(2)
ρS,R (ω) := cos(Sω) gR (ω). Because g0,R is real, even, and Schwartz, its Fourier transform
R −itω
gb0,R (t) := R e
g0,R (ω) dω is real-valued, and by the convolution theorem the real-time
continuation is globally non-negative:
(2)
hS,R


β
+ is :=
2


Z

(2)

e−isω ρS,R (ω) dω =

R


1
gb0,R (s − S)2 + gb0,R (s + S)2 ≥ 0
2

∀s ∈ R.

By convexity of | · |p (|ω|p ≤ 2p−1 (|ξ|p + |ω − ξ|p )), superadditivity (u2 + R2 )p/2 ≥ |u|p + Rp
β
(|ξ|+|ω−ξ|)
2
(since p/2 > 1), and cosh( βω
, substituting A0 = 2p−1 A and applying Fubini
2 )≤e
gives
Z
p

(2)

2
∥ρS,R ∥Wp,a ≤ Cp,A
e−2A0 R ,

β

p−1 (A−a)|ξ|p

e 2 |ξ|−2

Cp,A :=

dξ < ∞.

R

To lower-bound gb0,R (t) near t = 0, convexity of v 7→ v p/2 gives (ω 2 + R2 )p/2 − Rp ≥ p2 Rp−2 ω 2
globally on R and (ω 2 +R2 )p/2 −Rp ≤ (2p/2 −1)Rp−2 ω 2 on |ω| ≤ R. Integrating over |ω| ≤ R
R 1 −A (2p/2 −1)v2
p
(via v = Rp/2−1 ω) yields gb0,R (0) ≥ c0 R1−p/2 e−A0 R with c0 := −1
e 0
dv > 0,
R
p
p
2
′
2−p
−A
R
2−p
−A
R
0
0
while |gb0,R (t)| ≤ R |ω|g0,R (ω) dω ≤ pA0 R e
=: C2 R e
for all t ∈ R. By
c0 1−p/2 −A0 Rp
c0
the Mean Value Theorem, gb0,R (t) ≥ 2 R
e
for every |t| ≤ δR := 2C
Rp/2−1
2
c2

(2)

p

(where δR → ∞ since p > 2), so hS,R ( β2 + is) ≥ 80 R2−p e−2A0 R on |s − S| ≤ 1, cancelling
p
2 e−2A0 Rp ). Meanwhile, by the convolution
e−2A0 R identically upon normalizing by M0 /(Cp,A
(2)

theorem for bilateral Laplace transforms, hS,R ( β2 + w) = Re[IS,R (w)2 ] with IS,R (w) :=
R −(w+iS)ω
g0,R (ω) dω. Since (ω 2 + R2 )p/2 is holomorphic on | Im ω| < R with | arg((ω 2 +
Re
2λp R|t|
λp
p
R2 )p/2 )| ≤ 2 arcsin(λp ) ≤ π4 along ω = t − iλp R (by AM–GM: t2 +(1−λ
=
2 )R2 ≤ √
2
1−λp
p
1
1
p
2
2
p/2
2
2
2
p/2
√
√
tan arcsin λp ), we have Re((ω + R ) ) ≥ 2 ((1 − λp )R + t )
≥ 2 |t| . Shifting
′′
−λ
RS
p
IS,R (w) to ω = t − iλp R gives |IS,R (w)| ≤ C e
uniformly for w ∈ [−b, b] (since
(2)
(2)
iwλ
R
′′
2
−2λ
RS
0
p
p
|e
| = 1), so sup[−b,b] |hS,R | ≤ (C ) e
. Normalizing f (1) − f (2) := C 2 eM
−2A0 Rp hS,R
p,A

∗

(f (j) ∈ Knuc (p, a; β, M0 )), the identity 2A0,∗ = 2(p − 1)p−p (2p−1 A)−1/(p−1) = A∗ yields
εS :=

sup
w∈[−b,b]


∗

f (1) − f (2) ≤ M0 C ′′′ exp(−2λp RS + 2A0 Rp ) = M0 C ′′′ exp −A∗ λpp S p
∗

∗


.

∗

Hence S = (L/(A∗ λpp ))1/p (1 + o(1)), and integrating the globally non-negative real-time
∗
∗
− ln M
witness over |s − S| ≤ 1 yields lim supε↓0 Lq/p∗p,q ≤ c (a∗ λpp )−q/p as A ↓ a.
(iii) Case p ∈ (1, 2) (elementary infinite-sinc product): Set an := λn−1/p (n ≥ 1) with λ > 0.
P
Q∞ sin(an ω)
2
Since p < 2, ∞
defines an even
n=1 an < ∞, so the infinite product ρ(ω) :=
n=1
an ω
1 R
isω
entire function whose inverse Fourier transform ρ̌(s) := 2π R e ρ(ω) dω is the strictly
P
positive probability density of the independent sum X = ∞
n=1 Un (Un ∼ Unif[−an , an ]),
p
with ρ̌(0) > 0. For large |ω|, setting N (ω) := ⌊(λ|ω|/π) ⌋ gives an |ω| ≥ π for 1 ≤ n ≤
N (ω), whence |ρ(ω)| ≤ π −N (ω) ≤ π exp(−(ln π)( πλ )p |ω|p ) (certified in src/hp_certify.py).
Choosing λ so that (ln π)(λ/π)p > a guarantees ∥ cos(S·)ρ∥Wp,a ≤ Cλ,a < ∞ uniformly in
R 1 izξ
sinh(an t)
n (u−it))
S. Next, from sinz z = 12 −1
e dξ we have | sin(a
for all u ∈ R, t > 0,
an t
an (u−it) | ≤
sinh(an t)
≤ exp(Cp (λt)p ). For |u| ≥ 4et (with t ≥ λ−1 ), there are at least
an t
λ|u| p
1 λ|u| p
p
p
p
⌊( λ|u|
2e ) − (λt) ⌋ ≥ 2 ( 2e ) − 1 integers n with (λt) ≤ n ≤ ( 2e ) , each satisfying an t ≤ 1
cosh(1)
n (u−it))
and an |u| ≥ 2e, hence | sin(a
< 12 , yielding rapid tail decay |ρ(u − it)| ≤
2e
an (u−it) | ≤

giving

Q∞

n=1

15


β
ln 2
2 exp(Cp (λt)p − cp (λ|u|)p ) (with cp = 2(2e)
p > 0). Shifting the contour of hS ( 2 + w) =

Re R e−(w+iS)ω ρ(ω) dω to ω = u − it and bounding |u| ≤ 4et by 8et exp(Cp (λt)p + 4ebt)
and |u| ≥ 4et by C ′ exp(Cp (λt)p ) gives sup[−b,b] |hS | ≤ C1 (1 + t) exp(−tS + Cp (λt)p + 4ebt);
∗
optimizing over t > 0 yields sup[−b,b] |hS | ≤ C2 exp(−c3 S p ), whereas hS ( β2 + is) = π(ρ̌(s −
S) + ρ̌(s + S)) > 0 is bounded below by π2 ρ̌(0) > 0 on an O(1) neighborhood of s = S.
∗
+ q/p∗
Normalizing by M0 /Cλ,a gives S ≍ L1/p and − ln Mp,q (ε) ≤ CII
L
.
R

Combining the upper and lower bounds in (22) and taking logarithms immediately yields (23).
Order-2n binomial finite-difference witness for Phases III and IV (p ∈ (1, ∞], q ≥ p∗ ). For
n ≥ 1 and spacing h > 0, define the even atomic signed spectral measure
n
X

νn,h :=

!

k

(−1)

k=−n

2n
δkh .
n+k

(28)

By the alternating binomial identity (alternating_binomial_witness_identity), its bilateral
Laplace transform is exact:


hn,h

n
X
β
2n
wh
+w =
(−1)k
e−wkh = (−1)n 2 sinh
2
2
n+k
k=−n

!


2n

,

2n
so supw∈[−b,b] |hn,h ( β2 + w)| = (2 sinh( bh
2 )) , while along the real-time axis w = is,


hn,h

hs
β
+ is = 2 sin
2
2


P2n

By binomial_witness_l1_norm (
n

4 ≤ ∥νn,h ∥Wp,a =

n
X
k=−n

k=0


2n

≥0

∀s ∈ R.

(29)

2n
n
k = 4 ), its Wp,a -norm satisfies

!

2n
βkh a|kh|p
βnh a(nh)p
cosh
e
≤ 4n cosh
e
n+k
2
2


p

(with ea(nh) omitted when p = ∞ and nh ≤ Ω).
∗
Part (c) lower bound (Phase III, q = p∗ ). Choose h := (λ/a)1/p n−1/p for any fixed λ > 0,
so nh = (λ/a)1/p n1/p and a(nh)p = λn. Then ∥νn,h ∥Wp,a ≤ 4n e(λ+o(1))n , while sup[−b,b] |hn,h | =
M0
2n = 4n exp(− 2 n ln n + O(n)), so the normalized physical witness
(2 sinh( bh
hn,h =
2 ))
p∗
∥νn,h ∥W
p,a

f (1) − f (2) (f (j) ∈ Knuc (p, a; β, M0 )) has Euclidean error εn := M0 sup[−b,b] |hn,h |/∥νn,h ∥Wp,a
obeying

2
p ∗ Ln
2M0
Ln := ln
= ∗ n ln n + O(n) =⇒ n =
1 + o(1) .
εn
p
2 ln Ln
1
On the real-time axis, restrict the positive integral (29) to the peak neighborhood |s − πh | ≤ h√
n
1
hs 2n
1
1
1
√
where sin( hs
≥ 4n e−1/2 . Since h√
= π√
· π , we have
2 ) ≥ cos( 2 n ) ≥ 1 − 8n , so (2 sin( 2 ))
n
n h
√
∗
∗
1 p∗
( πh + h√
) = ( πh )p (1 + O(n−1/2 )) = π p (a/λ)1/(p−1) n + O( n). Dividing by ∥νn,h ∥Wp,a ≤
n

4n e(λ+o(1))n cancels 4n and yields
2n
M0 R φ(s)(2 sin( hs
c1 M0 e−1/2
a
∗
2 )) ds
√
≥
exp −c π p
∥νn,h ∥Wp,a
h n
λ

!

 1/(p−1)

R

n − (λ + o(1))n .

∗

Substituting n = p2 lnLLnn (1 + o(1)) gives
− ln Mp,p∗ (εn )
p∗
∗
≤
inf λ + c π p
lim sup
λ>0
Ln / ln Ln
2
n→∞
16

 1/(p−1) !
a

λ

.


√

2

π 2a
π a
At p = q = 2 (p∗ = 2, c = 2σ1 2 ), inf λ>0 (λ + 2σ
2λ ) =
σ , proving (24) (and transferring from εn
to arbitrary ε ↓ 0 via Ln+1 /Ln → 1 and monotonicity of Mp,p∗ (ε)).
Part (d) (Phase IV, p ∈ (1, ∞], q > p∗ ). Upper bound: Using |Tn (is/b)| ≤ ( 4b )n (|s|n + bn ) and
R −c|s|q n
R
n n/q C4 n
|s| ds = 2q c−(n+1)/q Γ( n+1
e , multiplying (27) by R φ(s)|Tn (is/b)| ds
Re
q ) ≤ C3 ( ecq )
cancels b−n from |s|n /bn against (b/2)n and absorbs the bn term into C5n (with C5 depending on
a, b, c, p, q), leaving for n ≥ n0 :

|cn |

Z

φ(s)|Tn (is/b)| ds ≤ M0 C5n n

−

1
− 1q
p∗


n

.

R

Because p1∗ − 1q = 1 − p1 − 1q > 0 (phase_iv_iff_inv_sum_lt_one), the high-mode series ∞
n=N
1
1
converges super-exponentially and is bounded by exp(−( p∗ − q )N ln N + O(N )) for large N .
P −1 R
1
Meanwhile the low-mode sum N
n=0 2ε R φ(s)|Tn (is/b)| ds is bounded by exp(−L + q N ln N +
P

∗

L
O(N )). Choosing N := ⌊ pln L
⌋ makes N ln N = p∗ L(1 − lnlnlnLL + O( ln1L )), so both low and high
∗
∗
ln Mp,q
ln L
modes are bounded by exp(−(1 − pq )L + O( L ln
≥ 1 − pq .
ln L )), proving lim inf ε↓0 ln ε
Matching lower bound: Take the normalized binomial finite-difference witness ∥νn,hM∥0W hn,h
∗

p,a

from (28) with nh = (n/a)1/p (for p < ∞, or nh = Ω for p = ∞), so h = a−1/p n−1/p (or Ω/n),
∥νn,h ∥Wp,a ≤ 4n eC6 n , and εn := M0 sup[−b,b] |hn,h |/∥νn,h ∥Wp,a satisfies Ln = p2∗ n ln n + O(n). Set
1/q . Because q > p∗ =⇒ 1 < 1 , we have h(s + 1) = O(n1/q−1/p∗ ) → 0, so s + 1 ≤ π
s0 := ( 2n
0
0
cq )
q
p∗
h
hs
hs
for all large n. By Jordan’s inequality sin( 2 ) ≥ π on [0, π/h] and non-negativity of (29),
restricting the integral to [s0 , s0 + 1] gives
−c(s +1)q


0
2n
c1 M0 e
M0 R φ(s)(2 sin( hs
2 )) ds
≥
∥νn,h ∥Wp,a
4n eC6 n

R

2hs0
π

2n

∗

1
1
= exp −2n ∗ −
ln n + O(n) .
p
q


∗

−1/q) ln n+O(n)
Dividing by Ln = p2∗ n ln n + O(n) yields 2n(1/p
→ 1 − pq . Monotonicity in ε with
(2/p∗ )n ln n+O(n)
n n/q
Ln+1 /Ln → 1 completes the proof of (25). For q = ∞ (supp(φ) ⊂ [−S, S]), replacing ( ecq
)
∗

2p L
n
by ( 3S
b ) and choosing N := ⌊ ln L ⌋ bounds the high modes by exp(−2L + o(L)) and the low
modes by exp(−L + O(L/ ln L)), yielding Mp,∞ (ε) ≤ 2M0 ε1−o(1) , while the constant shift h ≡ ε
(a single atom εδ0 ) gives Mp,∞ (ε) ≥ ε, proving α(p, ∞) = 1.

Remark 4.2 (Even-integer Morgan-constant refinement in Phase II). For even integers p = 2k ≥ 4,
2k−1 Aω 2k
replacing g0,R in Part (b)(ii) by g0 (ω) = e−2
and taking the self-convolution g0 ∗ g0
preserves both global real-time non-negativity and the zero-loss identity 2A0,∗ = A∗ ; deforming
R −(w+iS)ω −A ω2k
e 0
dω onto the steepest-descent contour through the symmetric Morgan saddle
Re
π
∗
−i
S
1/(2k−1)
points ω± = ( 2kA0 )
e 2(2k−1) and −ω± [17] (where −wω adds only O(bS 1/(2k−1) ) = o(S p )
∗
uniformly for w ∈ [−b, b]) indicates that the Phase II ceiling factor λpp can be tightened to
π
sin 2(p−1)
.

Table 2: Summary of the (p, q) modular-nuclearity phase diagram (Theorem 4.1) and Layer 2
certified finite-n witness checks (src/hp_certify.py, 350-dps binomial evaluation).
Phase

Region in (p, q)

Minimax Error Law Mp,q (ε)
β+2a q
(ln L)q
π


I
II
III

p = 1, a ≥ 0, q ∈ (0, ∞)
1 < p < ∞, p1 + 1q > 1
1 < p < ∞, p1 + 1q = 1

− ln M ∼ c
ln(− ln M)/ ln L → q(1 − p1 )
− ln M = Θ(L/ ln L)

IV

1 < p ≤ ∞, p1 + 1q < 1

M=ε

p

1− (p−1)q +o(1)

17

Canonical Physical Realization
Pure KMS / BW strip widening
p = 2, q = 1: − ln M ≤ c(4a)1/2 L1/2
p = q = 2: Gaussian nuc. + Gaussian smear
p = ∞, q = 2: exact α = 12 (compact spec.)


5

Discrete-Lattice Grids: Zolotarev Optimality vs. Clausen–
Catalan Penalty

In lattice gauge theory and numerical many-body physics, Euclidean correlators are measured
not on a continuous arc [θ0 , β − θ0 ] but on a finite N -node grid EN = {θ1 , . . . , θN } ⊂ [θ0 , β − θ0 ]
0
(typically uniform Euclidean time slices θj = θ0 + (j − 21 ) β−2θ
N ). Our Zolotarev–Jacobi machinery
from Section 3 yields an exact theory of discrete-grid sampling inside KKMS (β, M0 ), revealing
a sharp, closed-formR Runge efficiency penalty for uniform grids governed by the Clausen
P
sin(nx)
function Cl2 (x) := − 0x ln |2 sin(t/2)| dt = ∞
and Catalan’s constant G := Cl2 ( π2 ) =
n=1
n2
(−1)k
k=0 (2k+1)2 ≈ 0.9159655942.

P∞

For any N -node grid EN = {θ1 , . . . , θN } ⊂ [θ0 , β − θ0 ] (0 < θ0 < β/2), let BEN (z) :=
u(z)−u(θj )
be the associated disk Blaschke product vanishing on EN , and define its zeroj=1

QN

1−u(θj )u(z)

noise discretization factor
δdisc (EN ; θ0 ) :=

max

θ∈[θ0 ,β−θ0 ]

BEN (θ) .

(30)

Zol := {θ ± }m ⊂ (θ , β − θ ) as the
Define the Zolotarev–Jacobi N -node grid (N = 2m even) E2m
0
0
j j=1
πθ
preimages under u(θ) = i tan( 2β
− π4 ) of the symmetric Zolotarev nodes ±iyj in (10), and the
unif := {θ + (j − 1 ) β−2θ0 }N .
uniform N -node midpoint grid EN
0
j=1
2
N

Theorem 5.1 (Discrete-Lattice Optimality and the Clausen–Catalan Uniform-Grid Runge
Penalty). Let β > 0, θ0 ∈ (0, β/2), θ̃0 := πθβ0 ∈ (0, π2 ), and M0 > 0.
(a) Exact Zolotarev–Jacobi optimality and critical node count: Among all 2m-node
Zol uniquely minimizes δ
grids E2m ⊂ [θ0 , β − θ0 ], the Zolotarev–Jacobi grid E2m
disc (E2m ; θ0 ),
achieving
)
ϑ2 (0, Rθ8m
0
< 2Rθ2m
,
8m
0
ϑ3 (0, Rθ0 )

Zol ; θ )
πK(sin θ̃0 )
− ln δdisc (E2m
0
= γZol (θ0 ) :=
.
m→∞
2m
2K(cos θ̃0 )
(31)
Even at zero statistical noise (ε = 0), lifting BE Zol to Sβ+2δ with δ = 1/m produces genuine
Zol
δdisc (E2m
; θ0 ) =

lim

2m

Zol yet separated
physical KMS pairs f (1) , f (2) ∈ KKMS (β, M0 ) agreeing identically on E2m
2m ωθ ( β +iS)

pointwise at z = β2 + iS by Ωθ0 ,β ((m ln(m + 2))−1/2 Rθ0 0 2
) uniformly for all S ∈ R.
N
Equating the leading zero-noise discretization scale 2M0 Rθ0 to a continuum noise level ε
defines the heuristic sampling scale
ln(2M0 /ε)
2K(cos θ̃0 )
Zol
Ncrit
(ε; θ0 ) :=
=
ln
γZol (θ0 )
πK(sin θ̃0 )


2M0
.
ε


(32)

(b) Exact closed-form Clausen–Catalan uniform-grid Runge exponent: For the uniunif , the asymptotic discretization decay rate is governed by the
form Euclidean grid EN
endpoint logarithmic potential and equals in closed form
unif ; θ )
− ln δdisc (EN
Cl2 (2θ̃0 ) + Cl2 (π − 2θ̃0 )
0
=
< γZol (θ0 ).
N →∞
N
π − 2θ̃0

γunif (θ0 ) := lim

(33)

(c) Exact self-dual Catalan ratio and continuum blowup: Define the Runge efficiency
penalty ρRunge (θ0 ) := γZol (θ0 )/γunif (θ0 ) > 1 (the asymptotic factor by which uniform grids
require more Euclidean slices than Zolotarev–Jacobi nodes to reach the same continuum
error floor). Then:
18


(i) At the self-dual cutoff θ0 = β4 (θ̃0 = π4 ), γZol ( β4 ) = π2 and γunif ( β4 ) = 4G
π , yielding the
exact Catalan ratio
β
4

π2
4
≈ 1.3468852520 > .
8G
3

 

ρRunge

=

(34)

(ii) In the continuum limit θ0 ↓ 0, γunif (θ0 ) collapses linearly in θ̃0 (up to a logarithm)
whereas γZol (θ0 ) decays only logarithmically, producing the exact second-order divergence

π3
1 + O(θ̃0 ) −→ +∞
8 θ̃0 ln(4/θ̃0 ) ln(e/θ̃0 )

ρRunge (θ0 ) =

(θ0 ↓ 0).

(35)

(d) Discrete-to-continuum noisy sandwich: For any N -node grid EN ⊂ [θ0 , β − θ0 ] and
any ε > 0, define the Blaschke–Lagrange boundary Lebesgue constant
Λ∂ (EN ) :=

N
X

1

j=1

BEN \{θj } (θj )

.

Then every h = f (1) − f (2) (f (j) ∈ KKMS (β, M0 )) with maxEN |h| ≤ ε satisfies
|h(θ)| ≤ 2ε Λ∂ (EN ) + 2M0 δdisc (EN ; θ0 ).

sup

(36)

θ∈[θ0 ,β−θ0 ]

Consequently, for any test function φ ∈ L1 (R),


MKMS φ; [θ0 , β − θ0 ], ε, M0 ≤ MKMS φ; EN , ε, M0


≤ MKMS φ; [θ0 , β − θ0 ], 2εΛ∂ (EN ) + 2M0 δdisc (EN ), M0 .
(Here Λ∂ (EN ) grows with N while δdisc (EN ) decays exponentially, encoding the bias-versusnoise-amplification tradeoff of discrete sampling.)
Proof. Part (a). Let E2m = {θ1 , . . . , θ2m } ⊂ [θ0 , β − θ0 ] be any 2m-node grid (not assumed
Q
u−itj
symmetric), with image u(θj ) = itj ∈ [−ia, ia] (tj ∈ [−a, a]). Then BE2m (u) = 2m
j=1 1+itj u , so
along the imaginary diameter u = it (t ∈ [−1, 1]),
BE2m (it) = (−1)m

2m
Y
t − tj

1 − tj t
j=1

BE2m (±i) = (−1)m = B2m (±i).

∈ R,

By Theorem 3.1(a)(i), B2m (it) = BE Zol (it) attains 2m + 1 alternating extrema at −a = τ0 <
2m
τ1 < · · · < τ2m = a with B2m (iτr ) = (−1)m+r δ0 and δ0 := ϑ2 (0, Rθ8m
)/ϑ3 (0, Rθ8m
) ∈ (0, 1),
0
0
proving (31). To prove optimality over all (possibly asymmetric) 2m-node grids, suppose
δ1 := max[−a,a] |BE2m (it)| < δ0 , pick µ ∈ (1, δ0 /δ1 ), and set H(u) := B2m (u) − µBE2m (u). On
|u| = 1, |µBE2m (u)| = µ > 1 = |B2m (u)|, so by Rouché’s theorem H has exactly 2m zeros in
D. Yet along u = it, (−1)m+r H(iτr ) > 0 for r = 0, . . . , 2m yields at least 2m zeros in (−a, a),
while (−1)m H(±ia) > 0 > 1 − µ = (−1)m H(±i) yields two further zeros in (−1, −a) and (a, 1),
giving at least 2m + 2 zeros in D, a contradiction. To prove strict uniqueness, suppose δ1 = δ0
and BE2m ̸≡ B2m . Factor out all common Blaschke zeros: B2m = Bc B̃1 and BE2m = Bc B̃2 ,
where B̃1 , B̃2 are coprime Blaschke products of degree d ∈ {1, . . . , 2m} and deg Bc = 2m − d.
Write D(u) := B2m (u) − BE2m (u) = Bc (u)D̃(u) with D̃ := B̃1 − B̃2 = N (u)/(Q1 (u)Q2 (u)),
where B̃j = Pj /Qj (Qj (u) = ud Pj (1/ū) nonvanishing on D) and N := P1 Q2 − P2 Q1 ̸≡ 0
satisfies the anti-reciprocal identity u2d N (1/ū) = −N (u). Along u = it, f (t) := D(it) obeys
(−1)m+r f (τr ) ≥ 0 for r = 0, . . . , 2m, and at every interior τr (1 ≤ r ≤ 2m − 1) where f (τr ) = 0
both B2m (it) and BE2m (it) attain an interior extremum ±δ0 , so f ′ (τr ) = 0 (multiplicity at least
2). Allocating one unit of multiplicity from each interior zero τr to each of its two adjacent
19


intervals [τr−1 , τr ], [τr , τr+1 ], one unit from any endpoint zero τ0 , τ2m to its adjacent interval,
and one unit from an interior sign-change zero in (τr−1 , τr ) whenever f (τr−1 )f (τr ) < 0, every
one of the 2m intervals [τr−1 , τr ] accounts for at least one zero without overlap, so D has at
least 2m zeros in [−ia, ia] ⊂ D counted with multiplicity. Since deg Bc = 2m − d and Q1 Q2 is
nonvanishing on D, N has at least d zeros in D counted with multiplicity. Let k ≥ 0 be the
multiplicity of u = 0 as a zero of N . By u2d N (1/ū) = −N (u), we have deg N ≤ 2d − k, and the
remaining at least d − k zeros of N in D \ {0} reflect via u 7→ 1/ū to at least d − k zeros of N
in C \ D. Finally, since B2m (±i) = (−1)m = BE2m (±i) and Bc (±i) ̸= 0, N (±i) = 0 adds two
distinct zeros on ∂D, giving at least k + 2(d − k) + 2 = 2d − k + 2 > deg N zeros for N ̸≡ 0, a
Zol is the unique global minimizer.
contradiction. Thus E2m = E2m
β
Zol itself, set δ := 1/m, so κ =
For the zero-noise physical KMS witness on E2m
β+2/m =
2 −1
π
(1 + βm
) ∈ (0, 1), and note that κ(z + δ) − β2 = κ(z − β2 ). Writing tj := 2β
(θj+ − β2 ) ∈
±
Zol
(0, π4 − θ̃20 ) and x := πS
2β , the maps u and uδ send θj ∈ E2m to ±iyj = ±i tan(tj ) and ±iỹj =

±i tan(κtj ) ∈ (−iaδ , iaδ ), while sending z = β2 + iS to − tanh(x) and − tanh(κx). Hence
Qm
Zol
e
B
2m,1/m (z) :=
j=1 bỹj (u1/m (z)) vanishes identically on E2m and obeys the Plancherel KMS
norm bound (15) (which depends
only on m and aδ < a, not on the spacing of zeros), giving
p
β
β
e
CZol (m, 1/m, θ0 ) = Oθ0 ,β ( m ln(m + 2)). To compare B
2m,1/m ( 2 + iS) with B2m ( 2 + iS; θ0 )
uniformly across all m factors and all S ∈ R: since ỹj < yj and tanh2 (κx) ≤ tanh2 (x), the
1+y 2 tanh2 (x)

denominator ratio satisfies 1+ỹ2j tanh2 (κx) ≥ 1. For the numerator, v 7→ tanh(v)/v is decreasing
j

v
π
on (0, ∞) so tanh(κx)
tanh(x) ≥ κ, while v 7→ sin v is strictly increasing on (0, π) and 2tj ∈ (0, 2 − θ̃0 ),

yielding for every t ∈ (0, π4 − θ̃20 ]:


ln

tan t
tan(κt)

Z t


=

2v dv
1
≤ Kθ0 ln
,
κ
κt sin(2v) v
 

π
− θ̃0
Kθ0 := 2
> 1.
cos θ̃0

tan(κt )

Kθ0
Thus tan(tjj) ≥ κKθ0 and tanh(κx)
, so bỹj (u1/m ( β2 + iS)) ≥ κ2Kθ0 byj (u( β2 + iS)) for
tanh(x) ≥ κ > κ
2 m
every j = 1, . . . , m and every S ∈ R. Multiplying over j = 1, . . . , m and using (1 + βm
) < e2/β
gives the uniform non-asymptotic bound (certified in src/hp_certify.py)


e
B
2m,1/m

β
+ iS
2


≥ 1+

2
βm

−2mKθ

0


B2m

β
2m ωθ ( β +iS)
+ iS; θ0 > e−4Kθ0 /β Rθ0 0 2
.
2


p

Dividing by CZol (m, 1/m, θ0 ) = Oθ0 ,β ( m ln(m + 2)) produces physical KMS pairs separated by
2m ωθ ( β +iS)

Ωθ0 ,β ((m ln(m + 2))−1/2 Rθ0 0 2
) uniformly in S ∈ R. Equating 2M0 RθN0 = ε yields (32).
πϕ
Part (b). Write I := [θ̃0 , π − θ̃0 ] of length LI := π − 2θ̃0 , θ̃ := πθ
β ∈ I, and ϕ̃ := β . Since
u(θ) = i tan( 2θ̃ − π4 ) is purely imaginary, setting α := ϕ̃2 − π4 and γ := 2θ̃ − π4 gives γ − α = θ̃−2 ϕ̃
and cos(γ + α) = sin( θ̃+2 ϕ̃ ), whence the exact trigonometric Möbius identity
sin θ̃−2 ϕ̃
u(θ) − u(ϕ)
tan γ − tan α
=
=
.
1 − tan α tan γ
1 − u(ϕ)u(θ)
sin θ̃+2 ϕ̃
Let h := LI /N , Ij := [θ̃0 + (j − 1)h, θ̃0 + jh], and ϕj := θ̃0 + (j − 21 )h (j = 1, . . . , N ), and define
the continuum logarithmic potential
1
Uunif (θ̃) :=
LI

Z "
I

θ̃ + ϕ
ln sin
2

!

θ̃ − ϕ
− ln sin
2

!#

dϕ.

d
Using dt
Cl2 (t) = − ln(2 sin 2t ) and Cl2 (2π − x) = − Cl2 (x), evaluating the integral explicitly
yields

(π − 2θ̃0 ) Uunif (θ̃) = Cl2 (θ̃ − θ̃0 ) + Cl2 (π − θ̃0 − θ̃) + Cl2 (θ̃ + θ̃0 ) + Cl2 (π − θ̃ + θ̃0 ).
20


Differentiating with respect to θ̃ on (θ̃0 , π2 ) gives

′
(π − 2θ̃0 ) Uunif
(θ̃) = ln

sin π−θ̃20 −θ̃
sin θ̃−2θ̃0





 + ln

θ̃0
sin π−θ̃+
2

sin θ̃+2θ̃0


.

For every θ̃ ∈ (θ̃0 , π2 ), both ratios strictly exceed 1: indeed 0 < θ̃−2θ̃0 < π−θ̃20 −θ̃ < π2 makes the
θ̃0
′
first ratio > 1, and 0 < θ̃+2θ̃0 < π−θ̃+
(θ̃) > 0
< π − θ̃+2θ̃0 makes the second ratio > 1. Thus Uunif
2
π
π
′
on (θ̃0 , 2 ), and by symmetry Uunif (θ̃) < 0 on ( 2 , π − θ̃0 ). Consequently Uunif attains its unique
global minimum on I at the endpoints θ̃ ∈ {θ̃0 , π − θ̃0 }, where Cl2 (0) = Cl2 (π) = 0 leaves
Uunif (θ̃0 ) = (Cl2 (2θ̃0 ) + Cl2 (π − 2θ̃0 ))/(π − 2θ̃0 ).
ln N
unif ; θ ) → U
We now prove the uniform limit − N1 ln δdisc (EN
0
unif (θ̃0 ) at rate O( N ). Set
θ̃+ϕj
θ̃−ϕj
1 PN
1
unif (θ)| =
j=1 ln | sin( 2 )|, so that − N ln |BEN
2 ) and BN (θ̃) := N
AN (θ̃) − BN (θ̃). Because θ̃+ϕ
∈ [θ̃0 , π − θ̃0 ] is bounded away from 0 and π, the smooth
2
1 R
midpoint rule yields AN (θ̃) = LI I ln sin( θ̃+ϕ
2 ) dϕ + O(1/N ) uniformly on I. For the upper

AN (θ̃) := N1

PN

j=1 ln sin(

bound on minI (AN − BN ), evaluate at θ̃ = θ̃0 : since t 7→ ln sin(t/2) is concave on (0, π), Jensen’s
inequality on each Ij gives h1

R

Ij ln sin(

ϕj −θ̃0
ϕ−θ̃0
2 ) dϕ ≤ ln sin( 2 ). Summing over j = 1, . . . , N yields

BN (θ̃0 ) ≥ L1I I ln sin( ϕ−2θ̃0 ) dϕ, hence minI (AN −BN ) ≤ AN (θ̃0 )−BN (θ̃0 ) ≤ Uunif (θ̃0 )+O(1/N ).
For the matching uniform lower bound, take any θ̃ ∈ I and let j∗ ∈ {1, . . . , N } satisfy θ̃ ∈ Ij∗ .
Because ln | sin(·)| ≤ 0 everywhere and t 7→ ln sin(t/2) is strictly increasing on (0, π), dropping
the non-positive terms j ∈ {1, j∗ , N } and comparing ϕj ≤ ϕ on Ij+1 for j∗ + 1 ≤ j ≤ N − 1 (and
ϕ ≤ ϕj on Ij−1 for 2 ≤ j ≤ j∗ − 1) yields
R

1
BN (θ̃) ≤
LI

θ̃ − ϕ
ln sin
2
I\(Ij∗ −1 ∪Ij∗ ∪Ij∗ +1 )

Z

!

1
dϕ ≤
LI

θ̃ − ϕ
ln sin
2
I

Z

!


dϕ + O

ln N
N


,

uniformly in θ̃ ∈ I (using |ϕ−θ̃|≤2h | ln | sin θ̃−ϕ
2 || dϕ = O(h ln(1/h))). Therefore AN (θ̃)−BN (θ̃) ≥
ln N
ln N
Uunif (θ̃) − O( N ) ≥ Uunif (θ̃0 ) − O( N ) uniformly on I. Combining both inequalities proves the
existence and exact value of the limit (33). Strict inequality γunif (θ0 ) < γZol (θ0 ) follows from the
maximin characterization of the Green equilibrium measure of the condenser ([θ0 , β−θ0 ], ∂Sβ ): for
any probability measure µ on [θ0 , β −θ0 ] with Green potential U µ , min[θ0 ,β−θ0 ] U µ ≤ γZol (θ0 ) with
equality if and only if µ is the unique equilibrium measure (whose potential is constant and equal
to γZol (θ0 ) on [θ0 , β − θ0 ]); because Uunif is strictly non-constant, γunif (θ0 ) = min Uunif < γZol (θ0 ).
Part (c). At θ̃0 = π4 , K(sin π4 ) = K(cos π4 ) gives γZol ( β4 ) = π2 , while Cl2 ( π2 ) = G gives
2G
4
γunif ( β4 ) = π/2
= 4G
π , yielding (34) (with the rational lower bound > 3 and enclosure in
(1.346, 1.348) certified in Layer 1 and Lean 4 via catalan_runge_ratio_gt_four_thirds,
catalan_runge_ratio_gt_1346_thousandths, and catalan_runge_ratio_lt_1348_thousa
ndths). As θ̃0 ↓ 0, we have K(sin θ̃0 ) = π2 (1 + O(θ̃02 )) and K(cos θ̃0 ) = ln(4/θ̃0 ) + O(θ̃02 ln(1/θ̃0 )),
π2
so γZol (θ0 ) = 4 ln(4/
(1 + O(θ̃02 )). Meanwhile, expanding Cl2 (2θ̃0 ) = 2θ̃0 (1 − ln(2θ̃0 )) + O(θ̃03 )
θ̃ )
R

0

and Cl2 (π − 2θ̃0 ) = 2θ̃0 ln 2 + O(θ̃03 ) (since Cl′2 (π) = − ln 2) gives
Cl2 (2θ̃0 ) + Cl2 (π − 2θ̃0 ) = 2θ̃0 1 − ln θ̃0 + O(θ̃03 ) = 2θ̃0 ln


e
θ̃0


+ O(θ̃03 ),

so γunif (θ0 ) = 2πθ̃0 ln( θ̃e )(1 + O(θ̃0 )). Dividing γZol by γunif establishes (35).
0
Part (d). Let Lj (z) := BEN \{θj } (z)/BEN \{θj } (θj ) be the Blaschke–Lagrange interpolants
P
on Sβ , and define P (z) := N
j=1 h(θj )Lj (z) and R(z) := h(z) − P (z). Since |BEN \{θj } (z)| ≤ 1
throughout Sβ (with equality on ∂Sβ ), |P (z)| ≤ ε Λ∂ (EN ) everywhere on Sβ . Moreover, R is
holomorphic on Sβ , vanishes at every node of EN , and satisfies |R(z)| ≤ 2M0 + εΛ∂ (EN ) on ∂Sβ
21


while |BEN (z)| = 1 on ∂Sβ . By the maximum modulus principle applied to R/BEN ∈ H ∞ (Sβ ),
we obtain |R(θ)| ≤ (2M0 + εΛ∂ (EN )) δdisc (EN ; θ0 ) on [θ0 , β − θ0 ]. Using δdisc ≤ 1 and the triangle
inequality (discrete_continuum_sandwich) gives


|h(θ)| ≤ |P (θ)| + |R(θ)| ≤ εΛ∂ (EN ) 1 + δdisc (EN ; θ0 ) + 2M0 δdisc (EN ; θ0 )
≤ 2εΛ∂ (EN ) + 2M0 δdisc (EN ; θ0 ),

Discretization exponent γ(θ0 ) and Runge ratio ρRunge (θ0 )

proving (36) and the induced minimax sandwich.

8

Runge penalty ratio ρRunge (θ0 ) = γZol /γunif

ρ → ∞ as θ̃0 ↓ 0

θ̃0 )
Zolotarev–Jacobi exponent γZol (θ0 ) = πK(sin
2K(cos θ̃0 )
Uniform-grid Clausen exponent γunif (θ0 )

6
4

π2
≈ 1.347
8G

2
0

0

10

20

30

40

50

60

Normalized UV cutoff angle θ̃0 = πθ0 /β (degrees)

Figure 2: Zolotarev–Jacobi optimal discretization exponent γZol (θ0 ), uniform-grid Clausen–
Catalan exponent γunif (θ0 ), and Runge efficiency penalty ρRunge (θ0 ) = γZol /γunif across UV
cutoff angles θ̃0 ∈ [1◦ , 60◦ ] (Theorem 5.1, 85-dps certified in src/hp_certify.py).

Table 3: Certified Zolotarev–Jacobi exponent γZol (θ0 ), uniform-grid Clausen–Catalan exponent γunif (θ0 ), and Runge efficiency penalty ρRunge (θ0 ) (β = π, 85-dps certified in
src/hp_certify.py).
θ̃0
◦

60
45◦ (self-dual)
30◦
15◦
5◦
1◦
−6
10 rad

γZol (θ0 )

γunif (θ0 )

ρRunge (θ0 )

2nd-order asym. ratio

2.0094593770
1.5707963268 ( π2 )
1.2278929987
0.9068996821
0.6451652795
0.4540257509
0.1622959656

1.6153297360
1.1662436161 ( 4G
)
π
0.8076648680
0.4664974464
0.2022318817
0.0567212710
9.43105218 × 10−6

1.2439933050
π2
1.3468852520 ( 8G
)
1.5203001240
1.9440614070
3.1902253690
8.0045059480
17208.68073

–
–
–
–
–
–
0.9999993634

22


6

Four-Layer Verification Architecture and Statement Concordance

Every algebraic, combinatorial, rational-enclosure, and numerical claim in this monograph is
certified across four independent verification layers archived at https://github.com/lluiser
iksson/kms-bisognano-wichmann-minimax-lean4:
Layer 1: Zero-float exact-rational verifier (src/verify_zero_float.py, AST=(0,0,0), run
under python3 -I -O -W error). Verifies finite-support weak duality, the exact
zero-gap primal–dual certificate, affine-vs-homogeneous factor-2 separation, exact
Zolotarev Blaschke identities and unit-circle unimodularity on Pythagorean points, the
annulus positivity factor (A − B)(x−1 − x), telescoping product bounds, exact binomial
finite-difference polynomial and moment cancellation through n = 8, rational (p, q)
π2
1348
phase-boundary arithmetic, and Machin/Catalan enclosures proving 8G
∈ ( 1346
1000 , 1000 ).
Layer 2: Interval certification and tests (src/hp_certify.py at 85-dps mpmath.iv and
350-dps binomial evaluation, plus tests/test_m4_paper12.py, 12/12 pytest -W
error positive and negative-control tests). Certifies Tables 1–3, the 80-digit annulus
infinite-product identity (13), the 75-digit slit Jacobi-theta identity B2m (Reiϕ ) =
ϑ2 (ψ/2, Q)/ϑ3 (ψ/2, Q), the shifted-contour Plancherel L2 quadrature bound (15),
Phase II–IV witness convergence (including self-convolution constant cancellation and
asymmetric factor-2 negative controls), the δ = 1/m uniform perturbation bound, and
the 10−6 rad second-order Clausen–Catalan continuum ratio (0.9999993634).
Layer 3: Pure-Init Lean 4.36.0 formalization (lean/KMSMinimax12/, executed via lean
/run_lean_checks.sh and live in GitHub Actions CI). Formally proves 31 theorem endpoints across five modules (Basic, Theorem1Duality, Theorem2Zolotarev,
Theorem3PhaseDiagram, Theorem4LatticeRunge) under lake build –wfail, zero
sorry, zero native_decide, and zero Classical.choice; every audited endpoint lies
strictly inside {propext, Quot.sound}.
Layer 4: Typesetting hygiene (paper/main.tex → paper/main.pdf). Three-pass pdflatex
build with zero LaTeX warnings, zero overfull or underfull boxes, and zero em-dashes.
Remark 6.1 (Concordance Boundary). The Lean 4.36.0 kernel certifies the exact discrete,
algebraic, combinatorial, and rational-enclosure cores referenced in parentheses throughout Theorems 2.1–5.1. The infinite-dimensional Fenchel–Rockafellar separation, elliptic uniformization,
Schwarz reflection, Cauchy contour shifts, and Bernstein–Walsh / Jordan integral estimates are
proved analytically in the text and cross-verified numerically by Layer 2; full details appear in
STATEMENT_CONCORDANCE.md.

References
[1] K. Osterwalder and R. Schrader, Axioms for Euclidean Green’s functions, Commun. Math. Phys. 31 (1973),
83–112.
[2] K. Osterwalder and R. Schrader, Axioms for Euclidean Green’s functions. II, Commun. Math. Phys. 42
(1975), 281–305.
[3] J. J. Bisognano and E. H. Wichmann, On the duality condition for a Hermitian scalar field, J. Math. Phys.
16 (1975), 985–1007.
[4] A. Klein and L. J. Landau, Periodic Gaussian Osterwalder–Schrader positive processes and the two-sided
Markov property on the circle, Pacific J. Math. 94 (1981), 341–367.

23


[5] J. Fröhlich, K. Osterwalder, and E. Seiler, On virtual representations of symmetric spaces and their analytic
continuation, Ann. of Math. 118 (1983), 461–489.
[6] D. Buchholz and E. H. Wichmann, Causal independence and the energy-level density of states in local
quantum field theory, Commun. Math. Phys. 106 (1986), 321–344.
[7] D. Buchholz, C. D’Antoni, and R. Longo, Nuclear maps and modular structures. I. General properties, J.
Funct. Anal. 88 (1990), 233–250.
[8] R. T. Rockafellar, Convex Analysis, Princeton University Press, Princeton, NJ, 1970.
[9] I. Ekeland and R. Témam, Convex Analysis and Variational Problems, Classics in Applied Mathematics,
Vol. 28, SIAM, Philadelphia, PA, 1999.
[10] G. Winkler, Extreme points of moment sets, Math. Oper. Res. 13 (1988), 581–587.
[11] C. A. Micchelli and T. J. Rivlin, A survey of optimal recovery, in Optimal Estimation in Approximation
Theory, Plenum Press, New York, 1977, pp. 1–54.
[12] D. L. Donoho, Statistical estimation and optimal recovery, Ann. Statist. 22 (1994), 238–270.
[13] E. I. Zolotarev, Application of elliptic functions to questions of functions deviating least and most from zero,
Zap. Imp. Akad. Nauk St. Petersburg 30 (1877), 1–59.
[14] N. I. Akhiezer, Elements of the Theory of Elliptic Functions, Translations of Mathematical Monographs,
Vol. 79, American Mathematical Society, Providence, RI, 1990.
[15] H. Grötzsch, Über einige Extremalprobleme der konformen Abbildung. I, Ber. Verh. Sächs. Akad. Wiss.
Leipzig 80 (1928), 367–376.
[16] L. V. Ahlfors, Conformal Invariants: Topics in Geometric Function Theory, McGraw–Hill, New York, 1973.
[17] G. W. Morgan, A note on Fourier transforms, J. London Math. Soc. 9 (1934), 187–192.
[18] I. M. Gelfand and G. E. Shilov, Generalized Functions, Vol. 2: Spaces of Fundamental and Generalized
Functions, Academic Press, New York, 1968.
[19] C. L. Epstein and J. Schotland, The bad truth about Laplace’s transform, SIAM Rev. 50 (2008), 504–520.
[20] M. Hansen, A. Lupo, and N. Tantalo, Extraction of spectral densities from lattice correlators, Phys. Rev. D
99 (2019), 094508.
[21] L. N. Trefethen, Quantifying the ill-conditioning of analytic continuation, BIT Numer. Math. 60 (2020),
901–915.
[22] J. Fei, C.-N. Yeh, and E. Gull, Nevanlinna analytical continuation, Phys. Rev. Lett. 126 (2021), 056402.
[23] Z. Huang, E. Gull, and L. Lin, Robust analytic continuation of Green’s functions via projection, pole
estimation, and semidefinite relaxation, Phys. Rev. B 107 (2023), 075151.
[24] L. Eriksson, Sharp Non-Asymptotic Barriers in Lattice Gauge Entanglement, Spectral Reconstruction,
Modular Continuation, and Renormalization-Group Sampling, companion MIT release (2026), https:
//github.com/lluiseriksson/gauge-entanglement-spectral-modular-rg-lean4.

24
