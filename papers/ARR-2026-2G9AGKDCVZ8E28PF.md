# All-Kappa Spherical Spectral Gaps, W1-Dobrushin Contraction, and Langevin Spectral Gaps in U(1) and SU(2) Lattice Gauge Theories

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2G9AGKDCVZ8E28PF/](https://airr.science/papers/ARR-2026-2G9AGKDCVZ8E28PF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2G9AGKDCVZ8E28PF/ARR-2026-2G9AGKDCVZ8E28PF-v1.pdf](https://airr.science/papers/ARR-2026-2G9AGKDCVZ8E28PF/ARR-2026-2G9AGKDCVZ8E28PF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2G9AGKDCVZ8E28PF` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, m4paper28
- **AIRR-RATING-1.4 Screening:** 5.70/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262g9agkdcvz8e28pf.v1](https://n2t.net/ark:/77985/a1arr20262g9agkdcvz8e28pf.v1)

## How to Cite

> Lluis Eriksson (2026). All-Kappa Spherical Spectral Gaps, W1-Dobrushin Contraction, and Langevin Spectral Gaps in U(1) and SU(2) Lattice Gauge Theories. AIRR.SCIENCE, ARR-2026-2G9AGKDCVZ8E28PF (v1). https://airr.science/papers/ARR-2026-2G9AGKDCVZ8E28PF/

```bibtex
@article{arr_2026_2g9agkdcvz8e28pf,
  author  = {Lluis Eriksson},
  title   = {{All-Kappa Spherical Spectral Gaps, W1-Dobrushin Contraction, and Langevin Spectral Gaps in U(1) and SU(2) Lattice Gauge Theories}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2G9AGKDCVZ8E28PF (v1)},
  url     = {https://airr.science/papers/ARR-2026-2G9AGKDCVZ8E28PF/},
}
```

## Abstract

Uniform positive Bakry-\'Emery curvature for the Hilbert-Schmidt (HS) Langevin generator of d-dimensional lattice gauge theory fails above explicit single-configuration upper bounds: for compact (1) the flat abelian quotient fails positive curvature already at = 0; for (2) on temporal-gauge open-time cylinders _L, 2T (L 4 even), _2^temp on residual-gauge-invariant observables fails for _tH > _BE^temp(d) (1/8 in 2D; 1/(8d) for d 3, i.e.\ 0.03125 in 4D) at all sufficiently large T T_0(L, _tH), while on unfixed periodic tori _2 on globally G-invariant observables fails above an AM-GM-weakened test-configuration ceiling _quot^ (d, (2)) (0.33526 in 2D, 0.10014 in 3D, 0.05380 in 4D). We develop a cluster-expansion-free W_1-Dobrushin framework delivering explicit volume-uniform Langevin and heat-bath Poincar\'e spectral gaps, sub-Gaussian concentration (T_1), unique infinite-volume limits, and Osterwalder-Schrader (OS) mass gaps (noting that positive Bakry-\'Emery curvature implies the stronger log-Sobolev inequality). First (Theorem~1), Darboux-Barta supersolutions prove _1(S^n-1, _n,) n - 1 for all n 2 and R, yielding _ _n, (a, x) 1/n and W_1^geo(_n, h_0, _n, h_0 +) \| \|_2 / n(n - 1) (with applications to all O(n) spin models across | | < n(n - 1)/(2d)). Second (Theorem~2), specializing to S^3 (2) yields all-BC uniqueness, exponential decay, HS Langevin gap 32(1 -), and sub-Gaussian concentration for unfixed (2) Yang-Mills across | _tH| < 312(d - 1) (0.04811 in 4D). Third (Theorem~3), temporal gauge fixing on _L, 2T yields uniqueness for the temporal-gauge specification, a temporal-gauge Langevin gap 32(1 -), sub-Gaussian concentration across | _tH| < 34(3d - 5) (0.06185 in 4D), and an OS mass gap m_OS(_tH) (34 _tH - 3(d - 2)) > 0. Fourth (Theorem~4 and Corollary~ cor:u1-gauge), we prove like-for-like temporal separation for (2) in all d 2 (2.60 in 3D, 1.98 in

## Full Text

AIRR.SCIENCE · ARR-2026-2G9AGKDCVZ8E28PF v1 [Mathematics] 19 Dec 2026

All-κ Spherical Spectral Gaps, W1-Dobrushin
Contraction, and Langevin Spectral Gaps in U(1) and
SU(2) Lattice Gauge Theories
Lluis Eriksson
December 2026

Abstract
Uniform positive Bakry-Émery curvature for the Hilbert-Schmidt (HS) Langevin generator
of d-dimensional lattice gauge theory fails above explicit single-configuration upper bounds:
for compact U(1) the flat abelian quotient fails positive curvature already at β = 0; for SU(2)
on temporal-gauge open-time cylinders ΛL,2T (L ≥ 4 even), Γtemp
on residual-gauge-invariant
2
temp
observables fails for βtH > βBE
(d) (1/8 in 2D; 1/(8d) for d ≥ 3, i.e. 0.03125 in 4D) at
all sufficiently large T ≥ T0 (L, βtH ), while on unfixed periodic tori Γ2 on globally G-invariant
max
observables fails above an AM-GM-weakened test-configuration ceiling βquot
(d, SU(2)) (≤ 0.33526
in 2D, ≤ 0.10014 in 3D, ≤ 0.05380 in 4D). We develop a cluster-expansion-free W1 -Dobrushin
framework delivering explicit volume-uniform Langevin and heat-bath Poincaré spectral gaps,
sub-Gaussian concentration (T1 ), unique infinite-volume limits, and Osterwalder-Schrader
(OS) mass gaps (noting that positive Bakry-Émery curvature implies the stronger log-Sobolev
inequality). First (Theorem 1), Darboux-Barta supersolutions prove λ1 (S n−1 , γn,κ ) ≥ p
n−1 for all
n ≥ 2 and κ ∈ R, yielding Varγn,κ (⟨a, x⟩) ≤ 1/n and W1geo (γn,h0 , γn,h0 +∆ ) ≤ ∥∆∥2 / n(n − 1)
p
(with applications to all O(n) spin models across |β| < n(n − 1)/(2d)). Second (Theorem 2),
specializing to S 3 ∼
= SU(2) yields all-BC uniqueness, exponential decay, HS Langevin√gap
3
3
≥ 2 (1 − α), and sub-Gaussian concentration for unfixed SU(2) Yang-Mills across |βtH | < 12(d−1)
(≈ 0.04811 in 4D). Third (Theorem 3), temporal gauge fixing on ΛL,2T yields uniqueness for
the temporal-gauge specification, a temporal-gauge Langevin gap ≥ 32 (1 − α), sub-Gaussian
√
3
concentration across |βtH | < 4(3d−5)
(≈ 0.06185 in 4D), and an OS mass gap mOS (βtH ) ≥
√

3
ln( 4βtH
− 3(d − 2)) > 0. Fourth (Theorem 4 and Corollary 5.1), we prove like-for-like temporal
separation for SU(2) in all d ≥ 2 (2.60× in 3D, 1.98× in 4D as T → ∞), cross-setting SU(2)
max
separation against βquot
in all d ≥ 2 (like-for-like unfixed for all d ≥ 7), and explicit unfixed
and temporal-gauge
spectral
and OS mass √
gaps for compact U(1) (n = 2, S 1 ) in every d ≥ 2
√
2
2
(|β| < 6(d−1)
≥ 0.07856 unfixed and |β| < 6d−10
≥ 0.10101 temporal in 4D).

1

Introduction and Main Results

In Wilson’s lattice formulation of d-dimensional SU(2) Yang-Mills theory [7] (d ≥ 2), link variables
Ue ∈ SU(2) live on the directed edges E + of a finite lattice Λ ⊂ Zd , with probability measure
dµΛ,β (U ) :=

 Y
1
dUe ,
exp 2βtH SW (U )
ZΛ (β)
+
e∈E

SW (U ) :=

X

Re Tr(UP ),

(1)

P ∈P

where dUe is normalized Haar measure on SU(2), P is the set of unoriented elementary plaquettes,
and the ’t Hooft coupling βtH relates to the standard SU(2) Wilson coupling by βW = 4βtH (so
+
2βtH = 12 βW ). The local gauge group G = SU(2)V acts isometrically on SU(2)E by (g · U )(x→y) =
gx U(x→y) gy−1 , leaving SW and µΛ,β invariant.
Stochastic quantization and Bakry-Émery curvature [13, 22, 23, 24] provide a cluster-expansionfree route to strong-coupling logarithmic Sobolev inequalities (LSIs), exponential mixing, and
1


Dobrushin-Lanford-Ruelle (DLR) uniqueness. Throughout this paper, by the quotient Bakry-Émery
operator we mean the carré du champ itéré Γ2 (f, f ) = 12 L(|∇f |2HS ) − ⟨∇f, ∇(Lf )⟩HS of the HS+
metric Langevin generator L restricted to smooth gauge-invariant observables f ∈ C ∞ (SU(2)E )G
+
temp
on the regular stratum Mreg = SU(2)E
reg (equivalently on Mreg /G [2, 10]), and analogously Γ2
on residual-gauge-invariant observables C ∞ (SU(2)Esp )Gsp for temporal-gauge cylinders. Pointwise
Riemannian curvature criteria suffer a structural limitation: the potential Hessian Hess(−2βtH SW )
must be controlled uniformly at every configuration, including exponentially improbable frustrated
backgrounds where plaquette holonomies sit near −I. Using the exact same ’t Hooft normalization
N βtH SW (N = 2), Shen, Zhu, and Zhu [23] establish link-space Bakry-Émery curvature (and hence
1
LSI) for SU(N ) across |βtH | < 16(d−1)
(1/48 ≈ 0.02083 in 4D); direct link-space curvature fails
above |βtH | = 1/(8d) (1/32 = 0.03125 in 4D, Appendix A); on temporal-gauge open-time cylinders
temp
ΛL,2T (L ≥ 4 even), even Γtemp
on residual-gauge-invariant observables fails for βtH > βBE
(d)
2
(1/8 in 2D, 1/(8d) for all d ≥ 3) at all sufficiently large T ≥ T0 (L, βtH ) (Appendix A); and on
unfixed periodic tori, Γ2 on globally G-invariant observables acquires negative values above an AMmax (4, SU(2)) ≤ 0.05380 (evaluating the AM-GM
GM-weakened test-configuration upper bound βquot
ceiling formula (29) with the exact Green’s function GZd (0, 0) gives ≈ 0.0958 in 3D, ≈ 0.0534 in
1
4D, and 8d
(1 + d2 + O(d−2 )) as d → ∞; the exact failure threshold of the chosen test configuration,
which uses P := limL→∞ ∥ΠV TUe ∥2HS ≥ 2d12 , is at most this AM-GM value). Moreover, for compact
U(1) lattice gauge theory (S 1 , n = 2), the configuration space and its abelian gauge quotient are
isometrically flat (Ric ≡ 0), so positive Bakry-Émery curvature CD(ρ > 0) fails already at β = 0
and Γ2 < 0 for every β > 0 (Corollary 5.1).
In contrast, single-link conditional (heat-bath) measures γe (dUe | U\e ) concentrate probabilistically around the staple alignment rather than weighting antipodal configurations equally. Exploiting
this probabilistic concentration on S 3 ∼
= SU(2) via spherical spectral-gap analysis and Wasserstein-1
(W1 ) Dobrushin contraction [3, 4, 11, 20, 21] yields explicit, generator-level HS Langevin Poincaré
spectral gaps λ1 (−LLang ) ≥ 23 (1−α) and sub-Gaussian concentration strictly beyond both pointwise
HS-metric Bakry-Émery bounds across every dimension d ≥ 2. Three methodological points deserve
explicit statement up front: (i) in the like-for-like temporal-gauge cylinder setting ΛL,2T for the extemp
act same HS Langevin generator Ltemp
Lang , our threshold βDob (d) surpasses the residual spatial-gauge
temp
quotient Bakry-Émery bound βBE
(d) by 2.60× in 3D and 1.98× in 4D (and 3.46× in decoupled
unfix (d) surpasses β max (d, SU(2)) directly for all d ≥ 7 (in 4D,
2D), while in the unfixed setting βDob
quot
surpassing the unfixed periodic-torus bound 0.05380 relies on temporal gauge fixing; moreover, both
temp
max are specific to the standard HS metric and Langevin dynamics and do not exclude
βBE
and βquot
other metrics or gauge fixings); (ii) the separation compares our explicit HS Langevin Poincaré
gap ≥ 32 (1 − α), heat-bath gap ≥ 1 − α, and sub-Gaussian concentration / T1 transport-entropy
(Lemma 3.1, following [17, 18, 19, 20]) against the strictly stronger logarithmic Sobolev inequality
(LSI) yielded by positive Bakry-Émery curvature; whether HS-metric W1 -Dobrushin contraction can
be upgraded to a full volume-uniform LSI throughout the same coupling window via Zegarliński’s
gradient sweeping-out criterion [16] remains an open question (Remark 3.2); and (iii) in d = 2
temporal gauge decouples the model into independent 1D chains (where an all-coupling LSI
√ already
holds [28]), while as d → ∞ both unfixed and temporal thresholds scale identically as 3/(12d)
(the temporal gauge provides its main finite-dimension gain in d = 3, 4, 5, 6).
Summary of Main Theorems.
1. Theorem 1 (Global All-κ Spherical Spectral Gap Lower Bound, Coordinate Variance
Bounds, and Global W1 -Sensitivity on Every Sphere S n−1 , n ≥ 2). For every dimension
n ≥ 2 and every concentration parameter κ ∈ R, the spherical von Mises-Fisher measure
γn,κ (dx) ∝ eκx1 dσS n−1 (x) obeys the global Poincaré spectral gap lower bound λ1 (S n−1 , γn,κ ) ≥
n−1 = λ1 (S n−1 , Haar) (strictly > n−1 for κ =
̸ 0), proved purely analytically via explicit positive
κ
2κ
Darboux-Barta supersolutions f1 (θ) = sin θ e− n+1 cos θ (ℓ ≥ 1) and f0 (θ) = sin θ e− n+1 cos θ
(differentiated ℓ = 0 mode). Paired with an elementary 1-line termwise Bessel series proof of
2


Aν (κ)/κ ≤ 1/n (cf. [6]), this yields Varγn,κ (⟨a, x⟩) p
≤ 1/n for every a ∈ S n−1 and the global
geo
Wasserstein-1 bound W1 (γn,h0 , γn,h0 +∆ ) ≤ ∥∆∥2 / n(n − 1) with no upper cutoff on ∥h0 ∥2 .
As an immediate consequence (Corollary 2.1), every classical O(n) vector spin model on Zd
(n ≥ 2, d ≥ 1) satisfies all-BC
p Dobrushin uniqueness and a volume-uniform Glauber heat-bath
spectral gap for all |β| < n(n − 1)/(2d), strictly surpassing Bakry-Émery (n − 2)/(4d) for
every n ≥ 2 (and complementing
classical total-variation Dobrushin and Dobrushin-Shlosman
p
criteria with explicit n(n − 1) scaling).
2. Theorem 2 (Unfixed All-BC W1 -Dobrushin Uniqueness, Heat-Bath Gap, and Gaussian Concentration for d-Dimensional SU(2) Yang-Mills). Specializing Theorem 1 to
n = 4 (S 3 ∼
= SU(2) in HS metric, using exact quaternion closure of SU(2) staple sums Se = se We )
gives the uniform single-link Dobrushin bound Ce,e′ ≤ √23 |βtH | for every plaquette neighbor
e′ . Via Lemma 3.1, this establishes all-BC DLR uniqueness, exponential correlation decay,
sub-Gaussian concentration / T1 transport-entropy, W1 -contraction, and a volume-uniform √
heat12(d−1)
3
unfix
bath spectral gap spec(−LHB |1⊥ ) ⊆ [1 − √3 |βtH |, +∞) for all |βtH | < βDob (d) := 12(d−1)
√

(in 4D: 363 ≥ 0.04811, a coupling interval 2.31× wider than the Shen-Zhu-Zhu Bakry-Émery
LSI window [23] and +54% beyond the link-space Bakry-Émery barrier 1/(8d) = 0.03125,
comparing our Poincaré/T1 bounds against their stronger LSI).
3. Theorem 3 (Temporal-Gauge W1 -Dobrushin Contraction, Unique Space-Time
Translation-Invariant Limit, and Physical OS Mass Gap). On symmetric open-time
spatial torus cylinders ΛL,2T = (Z/LZ)d−1 × {−T + 1, . . . , T }, exact temporal gauge fixing
(U(x,x+e0 ) ≡ I, zero temporal Polyakov loops) preserves every local gauge-invariant expectation
and time-slab support identically while reducing the active neighbor degree of every spatial link
from 6(d−1) to 6d−10 (2 timelike neighbors at |∆t| = 1 and 6(d−2) spatial neighbors at ∆t = 0).
Weighted heat-bath W1 -contraction then yields: (i) a unique infinite-volume temporal-gauge
Gibbs measure µtemp
(hence automatic space-time translation invariance and convergence
∞
of all gauge-invariant correlations without subsequence extraction); (ii) a volume-uniform
√
temp
3
√
temporal-gauge heat-bath spectral gap ≥ 1 − 4(3d−5)
|β
|
across
|β
|
<
β
(d)
:=
tH
tH
Dob
4(3d−5)
3
temp
(≈ 0.06185 in 4D, βW ≈ 0.24743); and (iii) for ferromagnetic 0 < βtH < βDob
(d), via Lüscher
and Osterwalder-Seiler link- and site-reflection positivity [8, 9, 12] and the spectral theorem,
the constructive physical transfer-matrix mass gap
√


 h  3
− 3(d − 2) , +∞ ,
(2)
spec Hphys |Ω⊥ ⊆ ln
4βtH

giving mOS (1/32) ≥ 2.0613, mOS (0.040) ≥ 1.5738, mOS (0.055) ≥ 0.6275, and mOS (0.060) ≥
0.1962 in 4D (Table 1).
4. Theorem 4 (All-Dimension Methodological Separation Theorem: Temporal-Gauge
and Unfixed Settings). Combining Theorem 3 with a self-contained upstairs Bochner proof
temp
of both the like-for-like temporal-gauge residual-quotient ceiling βBE
(d) (1/8 in 2D, 1/(8d)
max
for d ≥ 3) and the unfixed periodic-torus quotient ceiling βquot (d, SU(2)) (Appendix A), we
prove strictly for every integer d ≥ 2:
√

3
temp
temp
temp
max
βBE (d) < βDob (d) =
,
βquot
d, SU(2) < βDob
(d),
(3)
4(3d − 5)
giving a 1.98× like-for-like separation in 4D temporal gauge (0.03125 vs. 0.06185), pure-Q
max for d = 2 to 7 (Table 2), analytic proofs for all d ≥ 7 (temporal) and
certified gaps against βquot
√
all d ≥ 8 (like-for-like unfixed, plus d = 7 in Q and Lean), and asymptotic factor 2/ 3 ≈ 1.1547
as d → ∞.

3


Literature Context and Explicit Scope Notice. Classical Osterwalder-Seiler cluster expansions [9, 12] also employ axial or temporal gauge fixing at strong coupling, establishing analyticity
of correlation functions and steeper mass-gap asymptotics (m ∼ 4 ln(1/β) versus ln(1/β) in (2))
for fixed N , with convergence radii governed by polymer-activity combinatorics rather than elementary closed-form coupling thresholds; our W1 -Dobrushin framework avoids cluster expansions
entirely and yields explicit dynamical Langevin/heat-bath spectral gaps, T1 concentration, and
concrete mass-gap lower bounds up to βW < 0.2474 in 4D. Recent 2025 to 2026 advances extend
rigorous area laws and dynamical methods in the ’t Hooft regime: Cao, Nissim, and Sheffield [25]
expand the large-N U(N ) area-law regime beyond Osterwalder-Seiler via master loop equations
and truncated merger controls, and [26] establish Wilson’s area law in the ’t Hooft regime for
U(N ), SU(N ), SO(2N ) by verifying the Durhuus-Fröhlich dynamical mass-gap criterion; Nissim [27]
overcomes the vanishing Ricci curvature along the U(1) factor of U(N ) by combining Langevin
dynamics on SU(N ) with a U(1) cluster expansion in random environment to prove a mass gap and
unique infinite-volume limit in the ’t Hooft regime (whereas our Corollary 5.1 handles pure U(1)
directly at finite N = 1 via S 1 W1 -Dobrushin contraction without cluster expansions, while our
SU(2) results target fixed N = 2 with explicit closed-form spectral gaps and βW < 0.2474 rather
than large-N area laws); and Piazza and Shen [28] prove an all-coupling 2D SU(N ) log-Sobolev
inequality via two-scale disintegration. On the functional-inequality side for spherical measures,
Demin [29] recently established the global sharp logarithmic Sobolev inequality for the von Mises
measure on S 1 via Fourier identities, interval-arithmetic ODE certification, and a large-κ DarbouxBarta analysis on S 1 ; Theorem 1 gives a unified, purely analytic all-κ Darboux-Barta proof of
λ1 (S n−1 , γn,κ ) ≥ n − 1 and global W1 -sensitivity across all spheres S n−1 (n ≥ 2) without interval
arithmetic (see also the weighted-sphere functional-inequality literature [22]). All results proved
here are rigorous finite-spacing (a > 0) lattice theorems uniform in lattice volume; they do not
construct a continuum four-dimensional Yang-Mills quantum field theory or address the continuum
mass-gap problem.

2

Global All-κ Spherical Spectral Gaps and W1 -Sensitivity

For n ≥ 2, let S n−1 = {x ∈ Rn : ∥x∥2 = 1} carry its standard round Riemannian metric (geodesic
distance dS n−1 , Ricci curvature (n − 2)I, normalized surface measure σS n−1 , and Laplace-Beltrami
operator ∆S n−1 ). For any vector h ∈ Rn , define the spherical von Mises-Fisher (vMF) probability
measure

1
dγn,h (x) :=
exp ⟨h, x⟩ dσS n−1 (x),
Zn (∥h∥2 )

Z

Zn (κ) :=

S n−1

eκx1 dσS n−1 (x).

(4)

When h = κe1 (κ ∈ R), we write γn,κ := γn,κe1 and let Ln,κ f := ∆S n−1 f + κ⟨∇S n−1 x1 , ∇S n−1 f ⟩
denote its reversible diffusion generator on L2 (S n−1 , γn,κ ), with Poincaré spectral gap
λ1 (S

n−1

, γn,κ ) := inf

n R n−1 |∇ n−1 f |2 dγ
S

n,κ

S

Varγn,κ (f )

o

: f ∈ C ∞ (S n−1 ) non-constant .

Although Bakry-Émery curvature RicS n−1 + Hess(−κx1 ) = (n − 2 + κx1 )I turns negative near the
antipode x1 = −1 whenever |κ| > n − 2 (and fails for all κ ̸= 0 when n = 2), the true spectral gap
never drops below the Haar value n − 1:
Theorem 1 (All-κ Spherical Spectral Gap and W1 -Sensitivity). Let n ≥ 2 be any integer.
(a) Global All-κ Spectral Gap Lower Bound. For every κ ∈ R,
λ1 (S n−1 , γn,κ ) ≥ n − 1 = λ1 (S n−1 , σS n−1 ),
with strict inequality λ1 (S n−1 , γn,κ ) > n − 1 whenever κ ̸= 0.
4

(5)


(b) Uniform All-κ Coordinate Variance Bound. For every h ∈ Rn and every unit vector
a ∈ S n−1 ,

1
Varγn,h ⟨a, x⟩ ≤ .
(6)
n
(c) Global Wasserstein-1 Sensitivity. For all h0 , ∆ ∈ Rn , with respect to geodesic distance
dS n−1 ,

∥∆∥2
W1geo γn,h0 , γn,h0 +∆ ≤ p
.
(7)
n(n − 1)
Proof. Part (a). Since S n−1 is compact and γn,κ has smooth strictly positive density, −Ln,κ has
compact resolvent and discrete spectrum 0 = λ0 < λ1 ≤ λ2 ≤ . . . with smooth eigenfunctions in
C ∞ (S n−1 ). In colatitude θ ∈ [0, π] (x1 = cos θ) and weight w(θ) := (sin θ)n−2 eκ cos θ , rotational
invariance about e1 decomposes L2 (S n−1 , γn,κ ) into orthogonal sectors.
Case n ≥ 3, non-radial harmonics (ℓ ≥ 1). Any smooth eigenfunction of the form ψ(θ, ω) =
φ(θ)Yℓ (ω), where −∆S n−2 Yℓ = µℓ Yℓ with µℓ := ℓ(ℓ + n − 3) ≥ n − 2, satisfies
−

′
µℓ
1
w(θ)φ′ (θ) +
φ(θ) = λφ(θ)
w(θ)
sin2 θ

on (0, π),

(8)

and smoothness of ψ at the poles θ = 0, π gives φ(θ) = O((sin θ)ℓ ) = O(sin θ) as θ → 0, π.
κ
Define the strictly positive trial function f1 (θ) := sin θ eα1 cos θ on (0, π) with α1 := − n+1
. Using
′
f1 /f1 = cot θ − α1 sin θ, direct differentiation yields
n−2
 f ′ ′  f ′ 2
−(wf1′ )′ /w + sin
f′
n−2
2 θ f1
= − 1 − 1 − (n − 2) cot θ − κ sin θ 1 +
f1
f1
f1
f1 sin2 θ

= 1 + (n − 2)(csc2 θ − cot2 θ) + (n + 1)α1 + κ cos θ − α1 (α1 + κ) sin2 θ

= (n − 1) +

nκ2
sin2 θ.
(n + 1)2

Since ψ(θ, ω) = φ(θ)Yℓ (ω) is smooth on S n−1 and S n−2 Yℓ dσS n−2 = 0 for ℓ ≥ 1, continuity at
the poles forces φ(0) = φ(π) = 0; smoothness of ψ along meridians ensures φ ∈ C ∞ ([0, π]) with
bounded φ′ , hence |φ(θ)| = O(sin θ) and h := φ/f1 ∈ C ∞ ((0, π)) ∩ L∞ ((0, π)). Writing φ = hf1 ,
multiplying (8) by φw, and integrating by parts twice on [ε, π − ε] produces the boundary term
[−wφ′ φ + h2 wf1 f1′ ]π−ε
= [−wf12 hh′ ]π−ε
; because w = O((sin θ)n−2 ), |φ| = O(sin θ), |φ′ | = O(1),
ε
ε
′
′
2
and |f1 | = O(1), both wφ φ and h wf1 f1′ = φ2 wf1′ /f1 are O((sin ε)n−1 ) → 0 as ε ↓ 0 (since n ≥ 3).
Letting ε ↓ 0 gives the exact Picone-Jacobi identity
R

Z π

λ

φ2 w dθ =

0

Z π

(φ′ )2 w dθ +

0

Z π

=
0

Z π
0

(h′ )2 f12 w dθ +

µℓ 2
φ w dθ
sin2 θ

Z πh

(n − 1) +

0

i
µℓ − (n − 2)
nκ2
2
+
sin
θ
φ2 w dθ,
(n + 1)2
sin2 θ

Rπ 2
which is ≥ (n−1)
φ w dθ (strictly > whenever κ ̸= 0, since φ ̸≡ 0 is continuous and sin2 θ w(θ) > 0
R π 02
2

on (0, π), so 0 sin θ φ w dθ > 0).
Case n ≥ 3, radial modes (ℓ = 0). Let ψ(θ) be a smooth non-constant radial eigenfunction of
−Ln,κ with eigenvalue λ > 0. By smoothness and evenness at the poles, g(θ) := ψ ′ (θ) is smooth,
non-identically zero, and satisfies g(θ) = O(sin θ) at θ = 0, π. Differentiating −ψ ′′ − ((n − 2) cot θ −
κ sin θ)ψ ′ = λψ with respect to θ gives
−


′  n − 2
1
w(θ)g ′ (θ) +
+
κ
cos
θ
g(θ) = λg(θ)
w(θ)
sin2 θ

on (0, π).

(9)

2κ
Define f0 (θ) := sin θ eα0 cos θ with α0 := − n+1
. Adding κ cos θ to the calculation above changes the
cos θ coefficient from (n + 1)α + κ to (n + 1)α0 + 2κ = 0, giving

−(wf0′ )′ /w +

n−2
+ κ cos θ f0
sin2 θ


f0

= (n − 1) − α0 (α0 + κ) sin2 θ = (n − 1) +
5

2(n − 1)κ2
sin2 θ.
(n + 1)2


Writing ψ(θ) = v(cos θ) with v ∈ C ∞ ([−1, 1]) gives g(θ) = − sin θ v ′ (cos θ) and h := g/f0 =
−v ′ (cos θ)e−α0 cos θ ∈ C ∞ ([0, π]); repeating the identical Picone-Jacobi integration by parts on
[ε, π − ε] and letting ε ↓ 0 (boundary terms O((sin ε)n−1 ) → 0) yields
Z π

λ

g 2 w dθ =

0

Z π
0

(h′ )2 f02 w dθ +

Z πh

(n − 1) +

0

i
π
2(n − 1)κ2
2
2
g 2 w dθ,
sin
θ
g
w
dθ
≥
(n
−
1)
(n + 1)2
0
Z

strictly > whenever κ ̸= 0.
Case n = 2 (circle S 1 ). On S 1 , w(θ) = eκ cos θ is even in θ ∈ [−π, π], so eigenfunctions split into
odd functions (ψ(0) = ψ(π) = 0) and even functions (ψ ′ (0) = ψ ′ (π) = 0). For any odd eigenfunction,
κ
ψ = hf1 (f1 (θ) = sin θ e− 3 cos θ ) satisfies the ℓ = 1 identity above with n − 2 = 0, giving excess
2
+ 2κ9 sin2 θ and λ ≥ 1 (boundary terms vanish because ψ(0) = ψ(π) = f1 (0) = f1 (π) = 0). For any
non-constant even eigenfunction, g = ψ ′ vanishes at 0, π and obeys (9) with n − 2 = 0, so g = hf0
2κ
2
(f0 (θ) = sin θ e− 3 cos θ ) again gives excess + 2κ9 sin2 θ and λ ≥ 1. This proves (5) for all n ≥ 2 and
all κ ∈ R.
Part (b). By rotational symmetry we may take h = κe1 with κ > 0 (the case κ = 0 gives
VarσSn−1 (⟨a, x⟩) = 1/n directly). By oddness of xj (j ≥ 2) under xj 7→ −xj , Eκ [xj ] = 0,
Covκ (x1 , xj ) = 0, and Covκ (xj , xk ) = 0 for j ̸= k, so it suffices to bound Varκ (xj ) ≤ 1/n
for j ≥ 2 and Varκ (x1 ) ≤ 1/n. Let ν := n2 − 1 ≥ 0 and recall the modified Bessel function
2m+ν

(κ/2)
n−1
Iν (κ) = ∞
m=0 m! Γ(m+ν+1) and Aν (κ) := Iν+1 (κ)/Iν (κ). Standard integration by parts on S
gives Eκ [x1 ] = Aν (κ) and, for every j ≥ 2,

P

Varκ (xj ) = Eκ [x2j ] =

1
Aν (κ)
Eκ [sin2 θ] =
.
n−1
κ

ν+1
Comparing nIν+1 (κ) = 2(ν + 1)Iν+1 (κ) with κIν (κ) term by term, the m-th ratio is m+ν+1
≤ 1 for

every m ≥ 0 (cf. [6]), proving Varκ (xj ) = Aνκ(κ) ≤ n1 for all j ≥ 2 and Eκ [sin2 θ] ≤ n−1
n . Applying
Part (a)’s Poincaré inequality (5) to f (x) = x1 = cos θ (which has |∇S n−1 x1 |2 = sin2 θ) then gives
in one line
Eκ [sin2 θ]
(n − 1)/n
1
Varκ (x1 ) ≤
≤
= ,
n−1
λ1 (S
, γn,κ )
n−1
n
proving (6).
Part (c). Set h(t) := h0 + t∆ for t ∈ [0, 1], and let f ∈ C ∞ (S n−1 ) satisfy |∇S n−1 f | ≤ 1.
Differentiating Eγn,h(t) [f ] and applying Cauchy-Schwarz with Parts (a) and (b) yields

d
Eγn,h(t) [f ] = Covγn,h(t) f (x), ⟨∆, x⟩
dt
s

≤

q

Varγn,h(t) (f )

q

Varγn,h(t) (⟨∆, x⟩) ≤

1
n−1

s

∥∆∥22
∥∆∥2
=p
.
n
n(n − 1)

p

Integrating over t ∈ [0, 1] gives |Eγn,h0 +∆ [f ] − Eγn,h0 [f ]| ≤ ∥∆∥2 / n(n − 1). Since RicS n−1 =
(n − 2)I ⪰ 0, the heat semigroup eε∆Sn−1 preserves 1-Lipschitzness, so smooth 1-Lipschitz functions
are uniformly dense in all 1-Lipschitz functions on S n−1 . Taking the supremum over all 1-Lipschitz
functions and applying Kantorovich-Rubinstein duality proves (7).
Before turning to lattice Yang-Mills theory, we record an immediate consequence for classical
O(n) vector spin models on Zd (proved by the same Glauber heat-bath semigroup argument given
in Section 3).
Corollary 2.1 (W1 -Dobrushin Thresholds for Classical O(n) Spin Models). Let n ≥ 2, d ≥ 1, and
P
consider the classical O(n) vector spin model on Λ ⊂ Zd with Hamiltonian H(s) = −β {x,y} ⟨sx , sy ⟩
√
n(n−1)
O(n)
(sx ∈ S n−1 ). For every |β| < βDob (d) :=
, the single-site conditional kernels satisfy the
2d
6


W1geo -Dobrushin bound Cx,y ≤ √ |β|

n(n−1)

uniformly in all boundary conditions, yielding all-BC DLR

uniqueness, a volume-uniform Glauber heat-bath spectral gap ≥ 1 − √2d|β| , a volume-uniform
n(n−1)

Langevin Poincaré spectral gap ≥ (n−1) 1− √2d|β|


, sub-Gaussian concentration, and exponential

n(n−1)
O(n)
In particular, βDob (d) > n−2
4d (the direct link-space Bakry-Émery threshold)

correlation decay.
strictly for every n ≥ 2 and d ≥ 1 (e.g., ≥ 0.40824 vs. 0.08333 for 3D O(3) Heisenberg, and
≥ 0.35355 vs. 0 for 2D O(2) XY). While sharper high-temperature uniqueness bounds are known for
ferromagnetic O(2) and O(3) by specialized methods, Corollary 2.1 holds sign-agnostically across all
boundary conditions and delivers explicit volume-uniform Glauber spectral gaps and sub-Gaussian
concentration.

Proof. Changing a single neighbor sy shifts the local
pfield hx = β z∼x sz by ∥∆∥2 = |β| ∥sy −s̃y ∥2 ≤
|β| dS n−1 (sy ,ps̃y ). Theorem 1(c) gives Cx,y ≤ |β|/ n(n − 1) on the at most 2d neighbors of x, so
α ≤ 2d|β|/ n(n −
√ 1) < 1, and Lemma 3.1 (replacing 3/2 by n − 1 from Theorem 1(a) and
diamHS (SU(2)) = 2π by diam(S n−1 ) = π) applies verbatim to yield all-BC uniqueness, heat-bath
spectral gap, exponential decay, and sub-Gaussian concentration. For the Bakry-Émery comparison,
on (S n−1 )Λ each factor has RicS n−1 = (n−2)I, and for each bond {x, y} the Hessian of −β⟨sx , sy ⟩ on
Tsx S n−1 ⊕Tsy S n−1 has minimum eigenvalue −2|β| (attained along (v, v) at antipodal spins sy = −sx
for β > 0, or along (v, −v) at aligned spins sy = sx for β < 0); summing over the 2d incident bonds
gives Ric + Hess H ⪰ (n−2−4d|β|)I, which is attained simultaneously
across every bond on any even
P
P

d
x
µ=1 µ

torus (Z/(2L)Z)d by the bipartite checkerboard sx = (−1)

e with constant tangent v ⊥ e1

Pd 1

x

(β > 0) or constant sx ≡ e1 with alternating tangent vx = (−1) µ=1 µ v (β < 0), and is therefore
uniformly positive precisely for |β| < (n − 2)/(4d). Finally, 4n(n − 1) − (n − 2)2 = 3n2 − 4 > 0 for
every n ≥ 2.

3

Unfixed All-Boundary-Condition W1 -Dobrushin Contraction for
SU(2) Lattice Yang-Mills

∼ SU(2)) and prove a self-contained continuous-time
We now specialize Theorem 1 to n = 4 (S 3 =
Glauber heat-bath contraction theorem. Equip SU(2) with the bi-invariant Hilbert-Schmidt (HS)
Riemannian metric ⟨X, Y ⟩HS = Re Tr(X † Y ) (geodesic distance dHS ). Every U ∈ SU(2) has the
unique quaternion representation U (x) = x0 I + i(x1 σ1 + x2 σ2 + x3 σ3 ) with x = (x0 , x1 , x2 , x3 ) ∈ S 3
(Pauli matrices σ1 , σ2 , σ3 ), satisfying
√
 √
3
λ1 (SU(2), Haar) = .
∥U (x) − U (y)∥HS = 2 ∥x − y∥2 ,
dHS U (x), U (y) = 2 dS 3 (x, y),
2
(10)
Notably, the real span of SU(2) inside C2×2 is closed under addition: any finite sum of SU(2)
P
elements (in particular, the staple sum Se := P ∋e WP \{e} of the 2(d − 1) plaquettes containing a
link e) has the form Se = a0 I + i⃗a · ⃗σ with a ∈ R4 , ∥a∥2 = √12 ∥Se ∥HS , and det Se = ∥a∥22 ≥ 0 (hence
Se = se We with se = ∥a∥2 and We ∈ SU(2)). Thus for every configuration U\e on E + \ {e}, the
single-link conditional (heat-bath) distribution of (1) satisfies
γe dUe | U\e ∝ exp 2βtH Re Tr(Ue Se† ) dUe = exp ⟨he , x⟩ dσS 3 (x),


he := 4βtH a ∈ R4 .

(11)

On any finite edge set E with Gibbs measure µ on SU(2)E and single-link conditional kernels
γe (· | U\e ), define for any F : SU(2)E → R its local dHS -Lipschitz oscillation
n |F (U ) − F (U
e )|

δe (F ) := sup

ee )
dHS (Ue , U

o

e ∈ SU(2)E differ only at e, Ue ̸= U
ee ,
: U, U
R

the single-site heat-bath update (Πe F )(U ) := SU(2) F (U\e , u) γe (du | U\e ), and the reversible
P
continuous-time Glauber heat-bath generator LHB F := e∈E (Πe F − F ) on L2 (µ).
7


For completeness and explicit HS-metric constants, Lemma 3.1 gives a self-contained re-derivation
of the Dobrushin contraction, spectral-gap, and transport-entropy machinery of [4, 17, 18, 19, 20].
Lemma 3.1 (Re-Derivation of Glauber Contraction, Spectral Gaps, and T1 Concentration; after [4,
17, 18, 19, 20]). Let µ be a Gibbs measure on SU(2)E (E finite) with smooth strictly positive
density whose single-link conditional kernels γe (· | U\e ) satisfy both λ1 (SU(2), γe ) ≥ 3/2 and the
W1HS -Dobrushin bound
e ) ≤
W1HS γe (· | U\e ), γe (· | U
\e


X

e ′ ),
Ce,e′ dHS (Ue′ , U
e

(12)

e′ ∈E

where C = (Ce,e′ ) is a symmetric matrix with Ce,e = 0, Ce,e′ ≥ 0, and α := maxe∈E
Then:

P

e′ Ce,e′ < 1.

(a) Entrywise Semigroup Contraction. For every Lipschitz F and every t ≥ 0,
δ etLHB F


≤ e−t(I−C) δ(F )

entrywise on E.

(13)

(b) Covariance Bound. For all Lipschitz F1 , F2 ,
Covµ (F1 , F2 ) ≤


2 X
δe (F1 ) (I − C)−1 e1 ,e2 δe2 (F2 ).
3 e ,e ∈E 1
1

(14)

2

(c) Volume-Uniform Heat-Bath and HS Langevin Spectral Gaps and W1 -Mixing. The
self-adjoint Glauber heat-bath generator −LHB and the HS-metric Langevin diffusion generator
P
−LLang (with Dirichlet form ELang (F, F ) := Eµ [ e∈E |∇Ue F |2HS ]) on L2 (µ) obey
spec −LHB |1⊥


⊆ 1 − α, +∞ ,

spec −LLang |1⊥


⊆

h3

2


(1 − α), +∞ ,

1

(15)
1

and for all probability measures ν1 , ν2 on SU(2)E , W1ℓ (ν1 etLHB , ν2 etLHB ) ≤ e−(1−α)t W1ℓ (ν1 , ν2 )
P
1
ee )).
(where W1ℓ uses the sum metric e∈E dHS (Ue , U
(d) Boundary Comparison (W1 -Dobrushin Uniqueness), Sub-Gaussian Concentration,
e are two Gibbs measures on SU(2)E whose single-link
and T1 Transport-Entropy. If µ, µ
conditional kernels satisfy (12) with the same symmetric matrix C and boundary discrepancy
W1HS (γe (· | U\e ), γee (· | U\e )) ≤ be uniformly in U\e , then every Lipschitz F obeys
X

Eµ [F ] − Eµe[F ] ≤

be (I − C)−1 δ(F ) e .


(16)

e∈E

Furthermore, for every Lipschitz F and every λ ∈ R, r ≥ 0, and ν ≪ µ,
ln Eµ eλ(F −Eµ [F ]) ≤


π 2 λ2
∥δ(F )∥2ℓ2 ,
4(1 − α)2


√

1

and hence by Bobkov-Götze duality [18], W1ℓ (ν, µ) ≤
variance proxy

π2
∥δ(F )∥2ℓ2
2(1−α)2


Pµ |F − Eµ [F ]| ≥ r ≤ 2 exp −
π |E|
1−α

q

(1 − α)2 r2 
,
π 2 ∥δ(F )∥2ℓ2
(17)

Entµ (ν). (Here the sub-Gaussian

is volume-independent, giving O(|E|−1/2 ) concentration for

extensive averages and the standard
p
the normalized metric dℓ1 / |E|.)

p

π
|E| scaling in dℓ1 , equivalently an O(1) constant 1−α
in

e differ only
Proof. Part (a). For any Lipschitz f and any e ∈ E, δe (Πe f ) = 0. For e′ ̸= e, let U, U
′
HS
e
at e , and let (u, ũ) be an optimal W1 -coupling of γe (· | U\e ) and γe (· | U\e ) (which exists by
compactness of SU(2)). Then


e ) ≤ E f (U , u) − f (U
e , u) + f (U
e , u) − f (U
e , ũ)
(Πe f )(U ) − (Πe f )(U
\e
\e
\e
\e


e ′ ) + δe (f ) W HS γe (· | U ), γe (· | U
e )
≤ δe′ (f ) dHS (Ue′ , U
e
\e
\e
1


e ′ ).
≤ δe′ (f ) + Ce,e′ δe (f ) dHS (Ue′ , U
e

8


1
Write M := |E| and PHB := M
the bound over e ∈ E
e∈E Πe , so LHB = M (PHB − I). Averaging

1
1
(using Ce,e′ = Ce′ ,e and Ce′ ,e′ = 0) gives δ(PHB f ) ≤ (1 − M
)I + M
C δ(f ). Because the matrix

P

k

1
1
k F ) ≤ (1− 1 )I + 1 C δ(F )
(1− M
)I + M
C has all nonnegative entries, iterating k times yields δ(PHB
M
M
k

(M t)
k
for every k ≥ 0. Applying the uniformly convergent Poisson series etLHB F = e−M t ∞
k=0 k! PHB F
gives
∞
k
X


(M t)k 
1
1
I+M
C δ(F ) = e−t(I−C) δ(F ).
1− M
δ etLHB F ≤ e−M t
k!
k=0
√
Part (b). By Part (a) and diamHS (SU(2)) = 2π, for every Lipschitz F1 ,

P

e) ≤
(etLHB F1 )(U ) − (etLHB F1 )(U

sup

√

t→∞

2π |E| e−(1−α)t ∥δ(F1 )∥ℓ∞ −−−→ 0.

e∈SU(2)E
U,U

Since Eµ [etLHB F1 ] = Eµ [F1 ], etLHB F1 → Eµ [F1 ] uniformly (hence in L2 (µ)) as t → ∞. Because
each Πe is an orthogonal projection in L2 (µ), the Dirichlet form is EHB (f, g) := −⟨f, LHB g⟩L2 (µ) =
P
e∈E Eµ [Covγe (f, g)]. For any Lipschitz g, Rademacher’s theorem on SU(2) gives ∥∇Ue g∥L∞ ≤ δe (g),
so λ1 (SU(2), γe ) ≥ 3/2 yields Varγe (g) ≤ 23 δRe (g)2 , and Cauchy-Schwarz gives
| Covγe (F2 , ft )| ≤
R∞
∞ d
2
tLHB F ) dt
tLHB F ⟩
E
(F
)δ
(f
).
Integrating
Cov
(F
,
F
)
=
−
dt
=
δ
⟨F
,
e
2
µ 1
2
2
1
1 L (µ)
HB (F2 , e
0
0 dt
3 e 2 e t
R ∞ −t(I−C)
using (13) and 0 e
dt = (I − C)−1 (convergent since ρ(C) ≤ α < 1) proves (14).
Part (c). For any 1-Lipschitz function F with respect to the ℓ1 sum metric (∥δ(F )∥ℓ∞ ≤ 1), (13)
implies ∥δ(etLHB F )∥ℓ∞ ≤ ∥e−t(I−C) ∥∞ ≤ e−(1−α)t , whence Kantorovich-Rubinstein duality yields
1
1
W1ℓ (ν1 etLHB , ν2 etLHB ) ≤ e−(1−α)t W1ℓ (ν1 , ν2 ). For the spectral gap (15), take any Lipschitz F with
Eµ [F ] = 0; by reversibility, (14), and (13),
2

etLHB F L2 (µ) = Covµ F, e2tLHB F ≤


2
e−2(1−α)t ∥δ(F )∥ℓ1 ∥δ(F )∥ℓ∞ .
3(1 − α)

If νF is the spectral measure of the nonnegative self-adjoint operator −LHB at F , then for
every λ0 < 1 − α, Chebyshev’s inequality gives νF ([0, λ0 ]) ≤ e2λ0 t ∥etLHB F ∥2L2 (µ) → 0 as t → ∞.
Since mean-zero Lipschitz functions are dense in 1⊥ ⊂ L2 (µ), the first inclusion of (15) follows.
For the HS Langevin generator, conditioning on U\e and applying the single-link spectral gap
λ1 (SU(2), γe ) ≥ 3/2 to each coordinate gives
ELang (F, F ) =

X

h

Eµ Eγe |∇Ue F |2HS


i

≥

e∈E


3
3X 
3
Eµ Varγe (F ) = EHB (F, F ) ≥ (1 − α) Varµ (F )
2 e∈E
2
2

for every F ∈ C ∞ (SU(2)E ), proving the second inclusion of (15).
e. By
Pet = etLeHB be the heat-bath semigroups of µ and µ
Part (d). Let Pt = etLHB and
Rt
e
e
e
e
Duhamel’s formula, Pt F − Pt F = 0 Pt−s (LHB − LHB )Ps F ds. Since Pt−s is a contraction in L∞ and
e e )Ps F ∥∞ ≤ be δe (Ps F ) by Kantorovich-Rubinstein duality, Part (a) yields ∥Pt F − Pet F ∥∞ ≤
∥(Πe − Π
R t −s(I−C)
P
δ(F ))e ds. Sending t → ∞ (via the uniform convergence in Part (b)) proves (16).
e∈E be 0 (e
For (17), order E = {e1 , . . . , eM } and form the Doob martingale Mk := Eµ [F | Fk ] =:
gk (Ue1 , . . . , Uek ) (Fk = σ(Ue1 , . . . , Uek ), M0 = Eµ [F ], MM = F ). Fix u1..k−1 and uk , ũk ∈ SU(2),
set fu (v) := F (u1..k−1 , uk , v) and fũ (v) := F (u1..k−1 , ũk , v) on SU(2)Ek , and split gk (u1..k−1 , uk ) −
gk (u1..k−1 , ũk ) = Eµ(u) [fu − fũ ] + (Eµ(u) [fũ ] − Eµ(ũ) [fũ ]). The first term is at most δek (F ) dHS (uk , ũk ),
k

k

k

(u)

(ũ)

and applying (16) to the second term for the conditional measures µk , µk on Ek := {ek+1 , . . . , eM }
(with submatrix C (k) ≤ C and boundary discrepancy be = Ce,ek dHS (uk , ũk )) gives
gk (u1..k−1 , uk ) − gk (u1..k−1 , ũk )


≤ δek (F ) +

X

 

Cek ,e (I − C (k) )−1 δEk (F ) e dHS (uk , ũk )

e∈Ek

≤ (I + C(I − C)−1 )δ(F ) e dHS (uk , ũk ) = (I − C)−1 δ(F ) e dHS (uk , ũk ).


k

k

9


Thus conditional
on Fk−1 , the centered increment Mk − Mk−1 lies in an interval of length at most
√
Rk := 2π ((I − C)−1 δ(F ))ek . Hoeffding’s lemma yields E[eλ(Mk −Mk−1 ) | Fk−1 ] ≤ exp( 18 λ2 Rk2 ) =
2 2
exp( π 4λ ((I − C)−1 δ(F ))2ek ). Iterating the tower property and applying Schur’s test (∥C∥ℓ2 →ℓ2 ≤ α
by C = C T , so ∥(I − C)−1 ∥ℓ2 →ℓ2 ≤ (1 − α)−1 ) gives the first inequality of (17), and Markov’s
inequality optimized in λ gives the Gaussian tail bound. Finally, every 1-Lipschitz F for dℓ1
1
satisfies ∥δ(F )∥ℓ∞ ≤ 1, hence ∥δ(F )∥2ℓ2 ≤ |E|, so Bobkov-Götze duality [18] gives W1ℓ (ν, µ) ≤
√ q
π |E|
Entµ (ν).
1−α
Remark 3.2 (Single-Site
LSI and Open Question on Volume-Uniform LSI). Because Haar measure
√
on SU(2) ∼
= S 3 ( 2) satisfies the sharp logarithmic Sobolev inequality with constant ρHaar = 3/2
and each single-link conditional potential Ve (Ue ) = −2βtH Re Tr(Ue Se† ) has oscillation at most
16(d − 1)|βtH | (both unfixed and in temporal gauge), Holley-Stroock perturbation [15] yields
a uniform single-site LSI constant ρ0 ≥ 32 e−16(d−1)|βtH | > 0. By contrast with positive BakryÉmery curvature (which yields a volume-uniform LSI), Lemma 3.1 directly supplies fully explicit,
closed-form constants for the HS Langevin Poincaré gap ≥ 32 (1 − α), heat-bath gap ≥ 1 − α,
and sub-Gaussian concentration / T1 transport-entropy (17). Whether HS-metric W1 -Dobrushin
contraction implies Zegarliński’s gradient sweeping-out hypothesis [16] for link-indexed SU(2) gauge
specifications, and thus upgrades the uniform single-site LSI to a full volume-uniform LSI throughout
the coupling windows of Theorems 2 and 3, remains an open question.
Theorem 2 (Unfixed SU(2) Lattice Yang-Mills Contraction and Spectral Gaps). Let d ≥ 2 and let
+
d
Λ ⊂ Zd be any finite lattice with arbitrary boundary condition ω ∈ SU(2)E (Z \Λ) . For every edge
e ∈ E + (Λ) and every plaquette neighbor e′ ∈ ∂pl (e), the single-link conditional kernel (11) satisfies
λ1 (SU(2), γe ) ≥ 3/2 and

e ) ≤ √2 |βtH | dHS (U ′ , U
e ′)
W1HS γe (· | U\e ), γe (· | U
e
e
\e
3

(18)

e differ only at e′ . Consequently, for every coupling
whenever U\e and U
\e
√
√


3
3
unfix
|βtH | < βDob (d) :=
in 4D :
≥ 0.04811, βW ≥ 0.19245 ,
12(d − 1)
36

(19)

the d-dimensional SU(2) Wilson lattice Yang-Mills specification has a unique infinite-volume DLR
Gibbs measure µ∞ (independent of all boundary conditions), exponential correlation decay, subGaussian concentration with volume-independent variance proxy (17), and volume-uniform Glauber
heat-bath and HS Langevin spectral gaps


spec −LHB |1⊥ ⊆ [1 − α, +∞),


spec −LLang |1⊥ ⊆

h3

2


(1 − α), +∞

ℓ1

√
|βtH | < 1, together with W1 -contraction rate 1 − α > 0.
with α := 12(d−1)
3

Proof. By (10) and (11), Theorem 1(a) with n = 4 gives λ1 (SU(2), γe ) = 12 λ1 (S 3 , γ4,he ) ≥ 32 . If U\e
e differ only at a single plaquette neighbor e′ ∈ ∂pl (e), then only one staple W = AU ′ B
and U
e
\e
changes, so by bi-invariance of the HS norm and the chordal-geodesic inequality ∥U − V ∥HS ≤
dHS (U, V ),
e ′ ∥HS ≤ dHS (U ′ , U
e ′ ).
∥Se − See ∥HS = ∥Ue′ − U
e
e
e
√
In the S 3 parameterization (11), ∥he − h̃e ∥2 = 4|βtH | · √12 ∥Se − See ∥HS = 2 2|βtH |∥Se − See ∥HS .
√
Applying Theorem 1(c) (n = 4) and multiplying by 2 via (10) yields
 √
e ) = 2 W geo (γ4,h , γ
W1HS γe (· | U\e ), γe (· | U
\e
e
1
4,h̃e )
√
√ 2 2|βtH |
e ′ ) = √2 |βtH | dHS (U ′ , U
e ′ ),
≤ 2 √
dHS (Ue′ , U
e
e
e
12
3
10


proving (18). Because every edge in Zd shares plaquettes with at most 6(d − 1) other edges,
√
the symmetric Dobrushin matrix C has row sum α ≤ 6(d − 1) · √23 |βtH | = 12(d−1)
|βtH | < 1
3
whenever (19) holds. Lemma 3.1 gives the volume-uniform heat-bath and HS Langevin spectral
1
gaps, W1ℓ -contraction, sub-Gaussian concentration (17), and covariance bound (14). For exponential
′
(η)
correlation decay, pick any η ∈ (0, ln(1/α)) and set Ce,e′ := Ce,e′ eη distpl (e,e ) , whose row sum is at
most αeη < 1; pathwise triangle inequality gives ((I − C)−1 )e1 ,e2 eη distpl (e1 ,e2 ) ≤ ((I − C (η) )−1 )e1 ,e2 ,
2
−η distpl (supp F1 ,supp F2 ) ∥δ(F )∥ ∥δ(F )∥ ∞ . Moreover, for any
yielding | CovµΛ (F1 , F2 )| ≤ 3(1−αe
η) e
1 ℓ1
2 ℓ
local Lipschitz observable F supported in Λ0 ⊂ Λ at plaquette-graph distance R := distpl (Λ0 , ∂in Λ)
e outside Λ, boundary discrepancy
from the
√ inner boundary ∂in Λ and any two boundary conditions ω, ω
be ≤ α 2π 1e∈∂in Λ in (16) and ∥CΛm δ(F )∥ℓ1 ≤ αm ∥δ(F )∥ℓ1 (m ≥ R, by C = C T ) give |Eµ(ω) [F ] −
√

E (eω) [F ]| ≤
µΛ

Λ

2π αR+1
∥δ(F )∥ℓ1 → 0 as R → ∞ (matching the metric Vasershtein uniqueness theorem
1−α

of Dobrushin [4]). Since every infinite-volume DLR Gibbs measure µ obeys Eµ [F ] =

R

Λ

this directly proves uniqueness of µ∞ across all boundary conditions.

4

Eµ(ω) [F ] dµ(ω),

Temporal-Gauge W1 -Dobrushin Contraction and OS Mass Gap

We now show that exact temporal gauge fixing on reflection-positive open-time spatial torus
cylinders pushes the contraction threshold strictly past the quotient Bakry-Émery ceiling in every
dimension d ≥ 2 and yields an explicit physical Osterwalder-Schrader transfer-matrix mass gap.
For integers L ≥ 3 and T ≥ 2, consider the symmetric open-time cylinder ΛL,2T := (Z/LZ)d−1 ×
{−T + 1, . . . , T } (periodic in the d − 1 spatial directions µ = 1, . . . , d − 1, open in Euclidean time
x0 ∈ {−T + 1, . . . , T }, symmetric about the link-bisecting hyperplane Π1/2 := {x0 = 1/2}). Denote
by Esp (ΛL,2T ) the set of all spatial links e = ((x0 , ⃗x), µ) (µ ≥ 1) and by Etm (ΛL,2T ) the timelike
links joining x0 to x0 + 1 (−T + 1 ≤ x0 ≤ T − 1). Because the timelike edges form a forest (an
open interval at every spatial site ⃗x, with zero temporal Polyakov loops), the recursive gauge
transformation g(x0 ,⃗x) ∈ SU(2) defined by g(0,⃗x) = I, upward recursion g(x0 +1,⃗x) = g(x0 ,⃗x) U((x0 ,⃗x),0)
−1
(x0 ≥ 0), and downward recursion g(x0 ,⃗x) = g(x0 +1,⃗x) U((x
x),0) (x0 ≤ −1) maps every timelike link
0 ,⃗
Q
to I. By Haar invariance of e∈Etm dUe , for every G-invariant observable F on ΛL,2T ,
EµΛL,2T ,β [F ] = Eµtemp

ΛL,2T ,β


Ftemp (Usp ) := F (Usp , Utm ≡ I),

Ftemp ,

(20)

Esp (ΛL,2T ) with density proportional to
where µtemp
ΛL,2T ,β is the spin measure on SU(2)

"

exp 2βtH

TX
−1

X


†
Re Tr U(x0 ,⃗x),µ U(x
x),µ +
0 +1,⃗

x0 =−T +1 ⃗
x,µ≥1

T
X

#!
X

Re Tr(UPsp )

.

(21)

x0 =−T +1 Psp at x0

Notably, for any local G-invariant observable F supported inside a time slab {a ≤ x0 ≤ b} (including
arbitrary products of both spatial and timelike plaquettes in that slab), Ftemp (Usp ) depends only
on spatial links inside the exact same time slab {a ≤ x0 ≤ b}.
Theorem 3 (Temporal-Gauge Contraction, Unique Limit, and OS Mass Gap). Let d ≥ 2 and
define
√
√
√


3
3
3
temp
βDob (d) :=
=
in 4D :
≥ 0.06185, βW ≥ 0.24743 .
(22)
4(3d − 5)
2(6d − 10)
28
(a) Unique Space-Time Translation-Invariant Limit and Volume-Uniform Heat-Bath
temp
Spectral Gap. For every |βtH | < βDob
(d), the temporal-gauge specification (21) on Esp (Zd )
has a unique infinite-volume DLR Gibbs measure µtemp
∞ , which is invariant under all spatial
and temporal lattice translations. As L, T → ∞, EµΛL,2T ,β [F ] → Eµtemp
[Ftemp ] for every
∞
local G-invariant observable F (without subsequence extraction). Moreover, on every cylinder
11


ΛL,2T , the temporal-gauge measure µtemp
ΛL,2T ,β obeys sub-Gaussian concentration (17) with volume2

4(3d−5)
π
2
√
|βtH | < 1), and its Glauber heat-bath
independent variance proxy 2(1−α)
2 ∥δ(F )∥ℓ2 (α :=
3

temp
generator Ltemp
HB and HS-metric Langevin generator LLang obey

spec −Ltemp
HB |1⊥


spec −Ltemp
Lang |1⊥


⊆ 1 − α, +∞ ,


⊆

h3

2


(1 − α), +∞ .

(23)

temp
(b) Anisotropic Exponential Time-Correlation Decay. For every 0 < |βtH | < βDob
(d), set
√


3
∗
ηDob (d, βtH ) := ln
− 3(d − 2) > 0.
(24)
4|βtH |
∗ (d, β )), setting α := √2 |β |(6(d − 2) + 2eη ) < 1, all local G-invariant
For every η ∈ (0, ηDob
η
tH
3 tH
Lipschitz observables F1 , F2 satisfy on every cylinder ΛL,2T (and in the unique limit µtemp
∞ ):

CovµΛL,2T ,β (F1 , F2 ) ≤

2
e−η disttime (supp F1 ,supp F2 ) ∥δ(F1,temp )∥ℓ1 ∥δ(F2,temp )∥ℓ∞ .
3(1 − αη )
(25)

(c) Constructive Physical Osterwalder-Schrader Transfer-Matrix Mass Gap. For every
temp
G (F ) := E temp [F
ferromagnetic coupling 0 < βtH < βDob
(d), the limiting state ω∞
temp ] on the
µ∞

algebra AG+ of smooth local G-invariant observables supported in {x0 ≥ 1} is both link-reflection
positive (across Π1/2 ) and site-reflection positive (across {x0 = 0}), inducing the physical OS
Hilbert space (Hphys , ⟨·, ·⟩OS , Ω) and positive self-adjoint contraction transfer matrix 0 ⪯ T ⪯ I
with operator-norm mass gap
√
−1
 3

 ∗

< 1,
spec Hphys |Ω⊥ ∩(ker T )⊥ ⊆ ηDob
(d, βtH ), +∞ ,
− 3(d − 2)
T |Ω⊥ op ≤
4βtH
(26)
where Hphys := − ln T is self-adjoint on (ker T )⊥ (with the standard convention Hphys = +∞
temp
on ker T ). (For antiferromagnetic coupling −βDob
(d) < βtH < 0, site-reflection positivity alone
∗
directly defines the two-step transfer operator T2 on {x0 ≥ 1} with ∥T2 |Ω⊥ ∥op ≤ e−2ηDob (d,βtH ) .)

Proof. Parts (a) and (b). In the temporal-gauge measure (21), each spatial link e = ((x0 , ⃗x), µ)
interacts with at most 2 timelike-plaquette neighbors e± = ((x0 ± 1, ⃗x), µ) (at |∆t| = 1, each
ee ∥HS ≤ dHS (Ue , U
ee )) and 6(d − 2) spatialcontributing a single unitary staple Ue± with ∥Ue± − U
±
±
±
plaquette neighbors in the same time slice x0 (at ∆t = 0). Because every staple sum Se in (21) is
still a sum of SU(2) matrices, the proof of (18) applies verbatim, giving a symmetric Dobrushin
matrix C with Ce,e′ ≤ √23 |βtH | on the at most 2 + 6(d − 2) = 6d − 10 = 2(3d − 5) active neighbors
temp
√
of e. Hence α = maxe e′ Ce,e′ ≤ 4(3d−5)
|βtH | < 1 whenever |βtH | < βDob
(d).
3
By the boundary-comparison bound (16) of Lemma 3.1(d) (and Dobrushin’s metric uniqueness
theorem [4]), the translation-invariant temporal-gauge specification on Esp√(Zd ) possesses a unique
αR+1
infinite-volume DLR Gibbs measure µtemp
(since |Eµ(ω) [F ] − E (eω) [F ]| ≤ 2π1−α
∥δ(F )∥ℓ1 → 0 as
∞

P

Λ

µΛ

R → ∞). Uniqueness forces µtemp
to inherit every symmetry of the specification, in particular
∞
invariance under all spatial and temporal lattice translations θm . Moreover, every weak limit
point of the open-time cylinder measures µtemp
ΛL,2T ,β as L, T → ∞ is a DLR Gibbs measure for this
d

Esp (Z ) implies full weak convergence
specification and therefore equals µtemp
∞ ; compactness of SU(2)
temp
µtemp
[Ftemp ]. Lemma 3.1(c) and (d) yield (23) and
ΛL,2T ,β ⇒ µ∞ , and (20) gives EµΛL,2T ,β [F ] → Eµtemp
∞
√
volume-uniform sub-Gaussian concentration / T1 transport-entropy (17) (with α = 4(3d−5)
|βtH |).
3
(η)

′

∗ (d, β )). Each row of the weighted matrix C
η|t(e)−t(e )|
For (25), fix η ∈ (0, ηDob
tH
e,e′ := Ce,e′ e
sums to at most √23 |βtH |(6(d − 2) · e0 + 2eη ) = αη < 1. By the triangle inequality along every

12


m-step path, ((I − C)−1 )e1 ,e2 eη|t(e1 )−t(e2 )| ≤ ((I − C (η) )−1 )e1 ,e2 , whose row sum is bounded by
P∞
m
−1
m=0 αη = (1 − αη ) . Substituting into (14) and using (20) yields (25).
Part (c). On the link-symmetric open-time cylinders ΛL,2T = (Z/LZ)d−1 × {−T + 1, . . . , T }
(symmetric across Π1/2 = {x0 = 1/2}), Lüscher [8] and Osterwalder-Seiler [9, 12] guarantee linkreflection positivity across Π1/2 for every ferromagnetic coupling βtH > 0. Simultaneously, on
the site-symmetric open-time cylinders ΛL,2T +1 := (Z/LZ)d−1 × {−T, . . . , T } (symmetric across
the site hyperplane {x0 = 0}), every elementary plaquette lies entirely in {x0 ≥ 0} or entirely in
{x0 ≤ 0}, so the Wilson action splits as SW = S+ R+ S− with zero cross-terms and conditioning
on the spatial links in {x0 = 0} gives E[Θ0 F · F ] = |E[F | Ux0 =0 ]|2 dµx0 =0 ≥ 0 for every βtH ∈ R.
temp
temp
By Part (a)’s uniqueness of µtemp
∞ , both µΛL,2T ,β and µΛL,2T +1 ,β converge weakly to the exact same
G inherits both reflection invariance (ω G (ΘF ) = ω G (Θ F ) = ω G (F ))
µtemp
as L, T → ∞, so ω∞
0
∞
∞
∞
∞
G (F ) and ⟨[F ], Ω⟩
and link-/site-reflection positivity on AG+ ; in particular, ⟨Ω, [F ]⟩OS = ω∞
OS =
G
G
G
ω∞ (F ). Quotienting by the null space N := {F ∈ A+ : ω∞ (ΘF · F ) = 0} and completing
G is θ -invariant (Part (a)), the bilinear
yields (Hphys , ⟨·, ·⟩OS , Ω). Because Θ ◦ θ1 = θ−1 ◦ Θ and ω∞
1
G (Θ(θ F ) · G) = ω G (θ (ΘF ) · G) = ω G (ΘF · θ G). Setting
form is symmetric under θ1 : ω∞
1
1
∞ −1
∞
G (Θ(θ F ) · θ F ) ≥ 0, symmetry and Cauchy-Schwarz for the positive semidefinite OS
am := ω∞
m
m
G (ΘF · θ
2
form yield a22j = |ω∞
2j+1 F )| ≤ a0 a2j+1 for every j ≥ 0; in particular a0 = 0 =⇒ a1 = 0 (so
−k

−k

−k

1−k

θ1 (N ) ⊆ N ), and iterating k times gives a1 ≤ a1−2
a22k ≤ a1−2
∥F ∥2∞ → a0 as k → ∞. Hence
0
0
G (ΘF · θ G)
θ1 induces a well-defined self-adjoint contraction T on Hphys with ⟨[F ], T m [G]⟩OS = ω∞
m
(m ≥ 0) [8, 9, 12, 14]. Positivity T ⪰ 0 follows in one line from site-reflection positivity across the
hyperplane {x0 = 1} (denoted Θ1 , mapping x0 7→ 2 − x0 , so Θ1 (θ1 F ) = ΘF ):
G
G
[F ], T [F ] OS = ω∞
ΘF · θ1 F = ω∞
Θ1 (θ1 F ) · θ1 F


≥ 0,

temp
yielding 0 ⪯ T ⪯ I (with Hphys := − ln T self-adjoint on (ker T )⊥ ). (For −βDob
(d) < βtH < 0,
G (Θ F · G)
site-reflection positivity across {x0 = 0} defines the OS inner product ⟨[F ], [G]⟩0 := ω∞
0
G
on A+ , and the two-step shift θ2 induces a self-adjoint positive contraction 0 ⪯ T2 ⪯ I since
G (Θ F · θ F ) = ω G (Θ (θ F ) · θ F ) ≥ 0 by site-RP across
Θ1 ◦ θ2 = Θ0 gives ⟨[F ], T2 [F ]⟩0 = ω∞
0
2
1 2
2
∞
∗
{x0 = 1}, obeying ∥T2 |Ω⊥ ∥op ≤ e−2ηDob by the identical Chebyshev argument on T22k .)
∗ (d, β )), and set ψ := [F ] − ω G (F )Ω ∈ Ω⊥ . Since (ΘF )
Fix F ∈ AG+ and η ∈ (0, ηDob
temp is
tH
∞
supported in {x0 ≤ 0} and (θ2k F )temp is supported in {x0 ≥ 2k + 1} with identical Lipschitz norms
for their real and imaginary parts (as Θ acts by x0 7→ 1 − x0 and Utm = I 7→ I † = I, an isometry
of the spatial-link product metric), splitting F = Re F + iℑF and passing (25) to the limit gives a
k-independent constant Cη (F ) < ∞ such that

ψ, T 2k ψ OS = Covµtemp
(ΘF )temp , (θ2k F )temp ≤ Cη (F ) e−η(2k+1)
∞


∀k ≥ 0.

Let νψ be the spectral measure of T at ψ. For any λ0 > e−η , Chebyshev’s inequality gives
2k
−η
∗
νψ ([λ0 , 1]) ≤ λ−2k
0 ⟨ψ, T ψ⟩OS → 0 as k → ∞, so supp νψ ⊆ [0, e ]. Letting η ↑ ηDob (d, βtH ) and
G
G
⊥
extending by density of {[F ] − ω∞ (F )Ω : F ∈ A+ } in Ω proves (26).

5

All-Dimension Methodological Separation: Temporal-Gauge
and Unfixed Settings
√

temp
3
We now prove that the temporal-gauge W1 -Dobrushin threshold βDob
(d) = 4(3d−5)
of Theorem 3

lies strictly above both the like-for-like temporal-gauge residual-quotient Bakry-Émery ceiling
temp
βBE
(d) on open-time cylinders ΛL,2T and the unfixed periodic-torus full-quotient Bakry-Émery
max (d, SU(2)) in every dimension d ≥ 2. Let L
ceiling βquot
Lang = ∆SU(2)E + + 2βtH ⟨∇SW , ∇·⟩HS (and
Esp (ΛL,2T ) ) denote the standard HS-metric Langevin generators with carré du champ
Ltemp
Lang on SU(2)
Γ2 (f, f ) := 21 L(|∇f |2HS ) − ⟨∇f, ∇(Lf )⟩HS .

13


∗
Table 1: Directed-rounded 4D SU(2) physical Osterwalder-Schrader mass gaps mOS (βtH ) ≥ ηDob
temp temp
and temporal-gauge Glauber heat-bath and HS Langevin spectral gaps λHB , λLang (Theorem 3,
strict floor). Couplings βtH = 0.040, 0.048, 0.055, 0.060 lie strictly past the like-for-like temporalgauge quotient Bakry-Émery bound 1/32 = 0.03125; βtH = 0.055 and 0.060 also exceed the unfixed
max (4, SU(2)) ≤ 0.05380.
periodic-torus quotient bound βquot
temp
mOS
λtemp
≥ mOS ≥
HB ≥ λLang ≥ e

βtH

βW = 4βtH

Regime

1/100 = 0.01000
1/50 = 0.02000
1/32 = 0.03125
1/25 = 0.04000
6/125 = 0.04800
11/200 = 0.05500
3/50 = 0.06000

0.04000
0.08000
0.12500
0.16000
0.19200
0.22000
0.24000

Below SZZ 1/48
Below SZZ 1/48
Temporal BE ceiling 1/32
Beyond temporal BE 1/32
Inside unfixed Dob
Beyond unfixed quot BE
Beyond unfixed quot BE

0.8383
0.6766
0.4948
0.3533
0.2240
0.1108
0.0300

1.2575 37.3012 3.6190
1.0150 15.6506 2.7505
0.7422 7.8564 2.0613
0.5300 4.8253 1.5738
0.3360 3.0210 1.1056
0.1663 1.8729 0.6275
0.0450 1.2168 0.1962

Theorem 4 (All-Dimension Separation Beyond Bakry-Émery Ceilings). For every integer d ≥ 2,
temp
temp
1
max (d, SU(2)) be given
define βBE
(d) := 18 for d = 2 and βBE
(d) := 8d
for d ≥ 3, and let βquot
by (29). Then:
(a) Failure of Uniform Positive Quotient Bakry-Émery Curvature (Both TemporalGauge and Unfixed Settings).
(i) Like-for-like temporal-gauge cylinders: On the open-time cylinders ΛL,2T (L ≥ 4 even)
temp
of Theorem 3, for every βtH > βBE
(d) there exists T0 (L, βtH ) < ∞ such that for all
T ≥ T0 , there is a smooth observable f ∈ C ∞ (SU(2)Esp (ΛL,2T ) )Gsp invariant under the full
d−1
residual time-independent spatial gauge group Gsp = SU(2)(Z/LZ)
with Γtemp
(f, f ) < 0
2
Esp
on a nonempty open subset of SU(2)reg /Gsp .
max (d, SU(2)), there exists L < ∞ such that on
(ii) Unfixed periodic tori: For every βtH > βquot
0
every periodic torus Λ6L (d = 2) or Λ2L (d ≥ 3) with L ≥ L0 , there is a smooth globally
+
G-invariant observable f ∈ C ∞ (SU(2)E )G satisfying Γ2 (f, f )(U ) < 0 on a nonempty open
+
subset of the smooth regular stratum SU(2)E
reg /G.
(b) Strict All-Dimension Separation. For every integer d ≥ 2,
√

3
temp
temp
temp
max
d, SU(2) < βDob
(d),
βBE (d) < βDob (d) =
,
βquot
4(3d − 5)

(27)

temp
temp
with like-for-like temporal-gauge ratio βDob
(d)/β√BE
(d) (comparing against
the T → ∞ ceiling
√
√
3 3
8 3
of Part (a)(i)) equal to 2 3 ≈ 3.464× (2D), 2 ≈ 2.598× (3D), 7 ≈ 1.979× (4D), and
√
2 3d
max
√2
3d−5 > 3 for all d ≥ 3; certified rational gaps against βquot across d = 2 to 7 (Table 2); and

asymptotic separation ratio

temp
βDob
(d)
2
≥ √ ≈ 1.1547.
max
d→∞ βquot (d, SU(2))
3

lim inf

(28)
√

3
max (d, SU(2)) < β unfix (d) =
Moreover, in the like-for-like unfixed setting, βquot
Dob
12(d−1) holds strictly
for every integer d ≥ 7.

Proof. Part (a) with the explicit ceiling

G(2D) (0, 0) − 1 ≤ 0.33526,
64
2π/3
max
βquot d, SU(2) :=

1
1


8d

1 + 2gflat (d) − 2d2 ,
(d)

d = 2,

(29)

d ≥ 3,

∞
1
where gflat (d) := 4GZd (0, 0) − d1 and GZd (0, 0) = 2d
n=0 p2n , is proved completely self-containedly
+
E
upstairs on SU(2)
in Appendix A (Part (a)(ii) in Sections A.2 and A.3, and Part (a)(i) for

P

14


temporal-gauge
open-time cylinders in Section A.4). The first inequality in (27) is immediate:
√
√
3
1
>
for
d
=
2,
and 2 3 d > 3d − 5 for all d ≥ 3.
4
8
(d)

πd d/2
We next record the elementary 4-line proof of the return-probability bound p2n ≤ 2( 16n
)
(d)

d

d q
d
(n ≥ 1, d ≥ 3). Write p2n = [−π,π]d ( d1 dµ=1 cos qµ )2n (2π)
d . Splitting [−π, π] into the two regions
P
P
{ µ cos qµ ≥ 0} and { µ cos qµ < 0} (mapped bijectively into each other by q 7→ q + (π, . . . , π)
with identical even power) and using x2n ≤ e−2n(1−x) for x ∈ [0, 1] gives
(d)
p2n ≤ 2

R

P

d
 2n X

Z

exp −

[−π,π]d

(1 − cos qµ )

d µ=1

 dd q

(2π)

Z π

=2
d

4n

2

e− d sin (q/2)

−π

dq d
.
2π
4n

2

∞
dq
By Jordan’s inequality | sin(q/2)| ≥ |q|/π on [−π, π], the 1D integral is bounded by −∞
=
e− π2 d q 2π

R

q

(d)
πd
πd d/2
. Integrating the decreasing function x−d/2 from M − 1 to ∞ then
16n , proving p2n ≤ 2( 16n )
P∞
(d)
4
d/2 (M − 1)1−d/2 for every M ≥ 2.
gives n=M p2n ≤ d−2
( πd
16 )

For Part (b) in dimensions d ∈ {2, 3, 4, 5, 6, 7}, Layer 1 evaluates (29) in pure Q using the
(d)
4-term 100−n Vieta series (d = 2) and exact return probabilities p2n (M = 300 in 3D, M = 80
in 4D, M = 30, 22, 18 in 5D, 6D, 7D) plus the tail bound above with π < 22/7, yielding the
directed-rounded upper bounds in Table 2: 0.33526 < 0.43301 (d = 2), 0.10014 < 0.10825
(d = 3), 0.05380 < 0.06185 (d = 4), 0.03778 < 0.04330 (d = 5), 0.02917 < 0.03330 (d = 6), and
0.02376 < 0.02405 < 0.02706 (d = 7). The resulting rounded-decimal squared inequalities for d = 2
to 7 (including both unfixed and temporal separation at d = 7) are also checked in Lean 4.36.0
(while the return-probability and Green’s-function bounds are certified in Layer 1).
P
P∞
(d)
(d)
(d)
1
For all integers d ≥ 7 simultaneously, split 2d GZd (0, 0) = 1 + 2d
+ p4 + d−1
n=d p2n .
n=3 p2n +
(d)

(d)

(d)

3

2

+80d
15
Using p4 = 6d−3
< 4d32 and monotonicity p2n ≤ p6 = 120d −180d
< 8d
3 for 3 ≤ n ≤ d − 1
8d3
64d6

gives

Pd−1 (d)

15
n=3 p2n < 8d2 . Setting M = d in the integral tail bound yields
∞
X
(d)

p2n ≤

n=d

4(d − 1)  π
d d/2
.
·
d − 2 16 d − 1

24
22
7
1
πd
11
5
For every d ≥ 7, 4(d−1)
d−2 ≤ 5 < 5 and 16(d−1) < 7·16 · 6 = 48 < 4 , so the tail is < 2d . By induction
2
245
on u = d − 7 ≥ 0 (certified in Lean 4.36.0), 49 · 2d ≥ 128d2 for all d ≥ 7, whence 25d ≤ 128d
2 < d2 .
Combining all five pieces gives

2d GZd (0, 0) < 1 +

1
3
15
2
1
37
+
+
+
=1+
+
,
2d 4d2 8d2 d2
2d 8d2

gflat (d) <

2
3
37 
1
1+ + 2 + 3
8d
d 2d
2d

∀d ≥ 7.

and therefore
max
βquot
d, SU(2) <


1
1
37
+
+
,
d d2 4d3
(30)

√
173
1
2
Using 3 > 173
100 , the temporal separation (27) follows for all d ≥ 7 from 400(3d−5) > 8d (1 + d +
3
37
+ 2d
3 ), which clears denominators to
2d2
46d4 −100d3 +550d2 −4800d+9250 = 46u4 +1188u3 +11974u2 +51312u+78746 > 0

(u = d−7 ≥ 0).

√

3
173
unfix (d) =
Similarly, for the unfixed all-BC threshold βDob
12(d−1) across all d ≥ 8, 1200(d−1) >
1
37
2
3
8d (1 + d + 2d2 + 2d3 ) clears denominators to

23d4 − 150d3 + 75d2 − 2550d + 2775 = 23v 4 + 586v 3 + 5307v 2 + 16954v + 4583 > 0

(v = d − 8 ≥ 0).

Both universal polynomial inequalities are strictly positive term by term (certified in Lean 4.36.0),
max (d, SU(2)) <
which together with the certified d = 7 inequality 0.02376 < 0.02405 proves βquot
√

3
unfix (d) for every d ≥ 7. Dividing
βDob
4(3d−5) by (30) and sending d → ∞ yields (28).

15


Corollary 5.1 (Compact U(1) Lattice Gauge Theory: Positive Unfixed and Temporal-Gauge Gaps
vs. Zero Quotient Bakry-Émery Curvature). Let d ≥ 2 and consider compact U(1) ∼
= S 1 Wilson
P
Q
U(1)
lattice gauge theory with measure dµΛ,β (U ) ∝ exp(β P ∈P Re(UP )) e∈E + dσS 1 (Ue ) (Ue ∈ S 1 ⊂
C).
+

(a) Zero Direct and Quotient Bakry-Émery Thresholds. Because (S 1 )E is flat (Ric ≡ 0)
and the abelian gauge group G = U(1)V acts by isometric translations on the flat torus, for
+
every β > 0 there exist smooth G-invariant observables f ∈ C ∞ ((S 1 )E )G (and residualgauge-invariant observables on ΛL,2T ) with Γ2 (f, f )(U ) < 0 on a nonempty open set; hence
temp
max (d, U(1)) = 0 for every d ≥ 2.
βBE
(d, U(1)) = βquot
(b) Unfixed and Temporal-Gauge W1 -Dobrushin Gaps and OS Mass Gap. Specializing
√
1 , γ ) ≥ 1 and C ′ ≤ |β|/ 2.
Theorem 1 to n = 2 (S 1 = U(1)) gives single-link gap
λ
(S
1
e
e,e
√
2
unfix (d, U(1)) :=
Consequently: (i) for all |β| < βDob
6(d−1) (≥ 0.07856 in 4D), the unfixed
specification has a unique all-BC DLR limit, exponential correlation decay, sub-Gaussian
√
concentration, and volume-uniform heat-bath and Langevin spectral gaps ≥ 1 − 6(d−1)
|β|; and
2
√

temp
2
(ii) for all |β| < βDob
(d, U(1)) := 6d−10
(≥ 0.10101 in 4D), the temporal-gauge specification on
ΛL,2T has a unique translation-invariant√ limit, temporal-gauge heat-bath and Langevin
spectral
√
U(1)
2
2
6d−10
gaps ≥ 1 − √2 |β|, and for 0 < β < 6d−10 a physical OS mass gap mOS (β) ≥ ln( 2β − 3(d −
U(1)

U(1)

U(1)

2)) > 0 (e.g. mOS (0.05) ≥ 2.0970, mOS (0.08) ≥ 1.0433, and mOS (0.10) ≥ 0.0686 in 4D).
In particular, positive spectral and OS mass gaps hold in every dimension d ≥ 2 despite the
trivial vanishing of flat-torus Bakry-Émery curvature.
Proof. For Part (a), because u(1) = iR is abelian, the commutator term in the upstairs BCH
identity (32) vanishes identically (TU ≡ 0) and Ric(S 1 )E+ ≡ 0. On any even torus Λ2L (d ≥ 2)
P

∗
at the π-flux configuration U(x,x+e
= (−1)
µ)

ν<µ

xν

(all plaquettes UP∗ = −1) with staggered

P

P
c
x
α α (
µ cµ = 0, ∥c∥2 = 1), the slice function f satisfies
(2L)
Γ2 (f, f )(U ∗ ) = Hess(−βSW )(U ∗ )[w, w] = −4dβ < 0 for every β > 0 (and identically on ΛL,2T
temp
with U(x
= (−1)x0 U⃗x∗,µ ). For Part (b), U(1) = S 1 ⊂ C ∼
= R2 has exact real-linear staple
x),µP
0 ,⃗

horizontal tangent w(x,x+eµ ) = √ µ d (−1)

closure Se = P ∋e WP \{e} ∈ C, so γe (dx | U\e ) ∝ exp(⟨βse , x⟩) dσS 1 (x). Perturbing one neighbor
e ′ ), so Theorem 1(a,c) (n = 2) gives λ1 (S 1 , γe ) ≥ 1 and
e′ shifts he √
= βse by ∥∆∥2 ≤ |β| dS 1 (Ue′ , U
e
√
Ce,e′ ≤ |β|/ 2. Lemma 3.1 (replacing 3/2 by 1 and diamHS (SU(2)) = 2π by diam(S 1 ) = π) and
the proofs of Theorems 2 and 3 then apply verbatim.

Table 2: Complete all-dimension SU(2) phase-regime separation table (d = 2 to 7, directed-rounded
in pure Q): Shen-Zhu-Zhu [23] 1/(16(d − 1)) (floor), link-space Bakry-Émery no-go ceiling 1/(8d)
unfix (floor), regular-stratum quotient Bakry(ceiling, Appendix A), unfixed all-BC W1 -Dobrushin βDob
temp
max
Émery ceiling βquot (ceiling), temporal-gauge W1 -Dobrushin / OS mass-gap threshold βDob
(floor),
and strict separation gap/ratio.
d SZZ (≥) Link (≤) Unfixed Dob (≥) Quotient BE (≤) Temporal Dob (≥) Gap ∆β (≥) Ratio (≥)
2
3
4
5
6
7

6

0.06250
0.03125
0.02083
0.01562
0.01250
0.01041

0.06250
0.04167
0.03125
0.02500
0.02084
0.01786

0.14433
0.07216
0.04811
0.03608
0.02886
0.02405

0.33526
0.10014
0.05380
0.03778
0.02917
0.02376

0.43301
0.10825
0.06185
0.04330
0.03330
0.02706

0.09775
0.00811
0.00806
0.00552
0.00414
0.00330

1.2915×
1.0810×
1.1499×
1.1463×
1.1422×
1.1392×

Four-Layer Verification Architecture and Concordance

We separate analytic proofs on paper from machine-checked rational, algebraic, and live numerical
checks across four layers:
16


1. Layer 1 (Exact Zero-Float Rational Verifier, scripts/verify_zero_float.py): Pure
fractions.Fraction and int script checked by a self-audited static ast lint (AST_AUDIT=(0,
0, 0), also invoked externally by pytest, flagging float/complex literals, literal negative
exponents, literal int/int divisions, float()/complex()/pow() calls, and float-returning
imports) and explicit runtime isinstance(..., Fraction) checks raising RuntimeError (so
all invariants remain active under python -O, verified in Layer 3) with strict directed rounding
frac_ceil_dec and frac_floor_dec, replaying certs/exact_q_cert.json byte-identically
(--check). Computes O(n) spin thresholds for n = 2 to 6 and d = 2 to 4, all d = 2 to 7 SU(2)
and U(1) thresholds in Table 2 and Corollary 5.1, and all pure-Q atanh-series 4D OS mass-gap
lower bounds in Table 1.
2. Layer 2 (Pure-Init Lean 4.36.0 Bookkeeping, lean/M4Paper28.lean): Self-contained
Lean 4.36.0 library (leanprover/lean4:v4.36.0, 19 audited theorems: 7 polynomial-ring
normal-form lemmas and 12 integer-arithmetic / cleared-denominator checks; zero Mathlib, zero
sorry, zero Classical.choice, zero native_decide, and zero Lean.ofReduceBool), built
with lake build --wfail, audited via AuditAxioms.lean (strictly {propext, Quot.sound}
or empty axiom sets), and rechecked via leanchecker (--fresh M4Paper28). Note honestly
that the Theorem 1 Lean lemmas are trivial integer-coefficient shadows (carrying no analytic
content),
and the d = 2 to 7 Lean checks verify only the rounded decimal inequalities against
√
3 (while Layer 1 certifies the return-probability and Green’s-function bounds in exact Q). The
substantive Lean checks are the induction 49 · 2d ≥ 128d2 (d ≥ 7) and the universal degree-4
separation polynomials for all d ≥ 7 (temporal) and d ≥ 8 (unfixed). All analytic arguments
(Picone-Jacobi integration by parts, Kantorovich-Rubinstein duality, Poisson-series contraction,
Duhamel martingale concentration, reflection positivity, OS spectral extraction, and upstairs
Bochner analysis) are proved on paper in Sections 2 to 5 and Appendix A.
3. Layer 3 (Independent Numerical and Symbolic Sanity Suite, tests/test_all.py):
19-test pytest -v -W error suite performing independent numerical and symbolic sanity
checks (not certificates replacing the analytic proofs): (i) Layer 1 replay; (ii) Rayleigh-Ritz
Galerkin spectral upper-bound consistency checks for −Ln,κ on S n−1 across n ∈ {2, 3, 4, 5, 6}
and κ ∈ {0, 1, 3, 6, 10}; (iii) Bessel coordinate variances Varκ (x1 ) ≤ Varκ (x2 ) ≤ 1/n; (iv) live
random 4D SU(2) staple quaternion closure, 1D geodesic W1geo CDF integration for parallel S 3
fields, and multi-function 1-Lipschitz quadrature; (v) live temporal gauge invariance on 3D opentime cylinders and live weighted
√ temporal-gauge Dobrushin matrices (built from the analytically
proved entry bound 2|βtH |/ 3) with exact (I −C)−1 inversion and ∥(I −C)−1 ∥ℓ2 →ℓ2 ≤ (1−α)−1
checks across 2D (0.40), 3D (0.106), and 4D (324 edges at 0.055, 0.060); (vi) live upstairs
+
Bochner verification on SU(2)E including an independent numerical finite-difference Hessian
of an explicit G-invariant slice function matching the BCH identity (32) and HessHH f = 0 to
10−6 , plane-wave checks at L = 2 for both d = 2 and d = 3 (exercising ∥ΠV T ∥2 ≥ 1/(2d2 ) in
both dimensions), the d = 2 Landau-flux U ∗ (ϕ3 ) configuration on Λ6 , and live temporal-gauge
open-time cylinders Λ4,2T (L = 4 matching Theorem 4(a)(i), d = 2, 3 across T ∈ {2, 4} and
d = 4 across T ∈ {2, 3}) verifying ΠV TU = 0, 2∥TU ∥2HS = O(1/T ) in all three dimensions, and
1
1
finite-difference Hess Vtemp [w, w] = −8(1− 2T
) (d = 2) and −8(d− 2T
) (d ≥ 3); and (vii) SymPy
symbolic verification of both Darboux-Barta differential identities, both shifted polynomials
√
(d ≥ 7 and d ≥ 8), the 2D m = 3 3-band Bloch characteristic polynomial, and the 2/ 3 limit.
4. Layer 4 (Cryptographic Integrity): SHA-256 manifest (SHA256SUMS) covering all 13 tracked
repository files (including the compiled A4 PDF).

17


Table 3: Verification concordance mapping Theorems 1 to 4 and Corollary 5.1 to their analytic
proofs, Layer 1 exact-Q computations, Layer 2 Lean 4.36.0 bookkeeping checks (19 audited theorems:
7 polynomial-ring normal-form lemmas used by the O(n) check, plus 12 theorem-level bookkeeping
checks consisting of 1 check using the normal-form lemmas and 11 independent integer-arithmetic /
cleared-denominator checks), and Layer 3 numerical/symbolic sanity tests.
Result

Lean 4.36.0 Bookkeeping Checks (Pure-Init)

Theorem 1

Trivial integer shadows
Sec. 2 proves Picone-Jacobi spectral gap,
(darboux_barta_l1/l0_cancellation_all_n, variance bound, and W1 -sensitivity
bessel_ratio_termwise_domination) plus
analytically; Layer 1 computes O(n) tables;
on_spin_dobrushin_beats_
Layer 3 runs Galerkin consistency checks
bakry_emery_all_n
(n = 2 to 6), Bessel variances, and SymPy
differential identities.
su2_unfixed_dobrushin_beats_
Sec. 3 proves Glauber/Langevin gaps,
szz_and_link_d4 (rounded 4D ordering)
covariance bound, and sub-Gaussian
concentration; Layer 3 checks live 4D SU(2)
staple closure and S 3 parallel-field W1geo CDF
integration.
Sec. 4 proves temporal-gauge reduction, unique
su2_temporal_dobrushin_beats_
limit, link/site RP, Langevin gap, and OS
unfixed_all_d,
su2_d4_os_mass_gap_beyond_wall_rational mass gap; Layer 1 certifies Table 1; Layer 3
checks live cylinder invariance and (I − C)−1
decay/Schur norm across 2D, 3D, 4D.
binary_power_dominates_
Sec. 5 and Appendix A prove both
quadratic_all_d_ge_7,
temporal-gauge and unfixed Bakry-Émery
su2_all_d_ge_7_separation_polynomial,
bounds and all-d ≥ 2 separation; Layer 1
(d)
su2_all_d_ge_8_unfixed_
certifies Table 2 (p2n , GZd ); Layer 3 checks
separation_polynomial,
independent finite-difference BCH Hessians,
su2_all_d_2_to_7_separation_verified
2D Landau flux, and temporal cylinders.
(rounded decimals),
su2_asymptotic_separation_factor_bound

Theorem 2

Theorem 3

Theorem 4

18

Analytic Proofs and Layers 1 / 3 Checks


A

Self-Contained Upstairs Proof of the Regular-Stratum BakryÉmery Ceilings for SU(2)

We give a complete, self-contained upstairs proof of both the link-space Bakry-Émery barrier
1/(8d) and the regular-stratum quotient ceiling (29) used in Theorem 4(a), working entirely on the
+
smooth compact manifold M := SU(2)E (with no singular-stratum quotient operators invoked at
nongeneric points).

A.1 Upstairs Bochner Formula, BCH Hessian Identities, and Exact Pythagorean
Splitting
+

Equip M = SU(2)E with the bi-invariant HS metric ⟨X, Y ⟩HS = Re Tr(X † Y ) and right-trivialize
+
TU M ∼
= su(2)E via geodesics t 7→ exp(tX)U . In this metric, the orthonormal basis Ea := − √i2 σa
√
(a = 1, 2, 3) obeys [E1 , E2 ] = 2E3 (cyclic), so RicSU(2) (X, Y ) = − 14 Tr(adX adY ) = ⟨X, Y ⟩HS (i.e.,
RicM = I). For the Langevin generator LLang = ∆M + 2βtH ⟨∇SW , ∇·⟩HS , the standard upstairs
Bochner identity holds everywhere on M : for every f ∈ C ∞ (M ),
Γ2 (f, f )(U ) = ∥ Hess f (U )∥2HS + ∇f (U ), I + Hess(−2βtH SW )(U ) ∇f (U ) HS .


(31)

For ξ ∈ su(2)V , the gauge flow t 7→ exp(tξ) · U has velocity (DU ξ)(x→y) := ξx − Ad(U(x→y) )ξy ,
spanning the vertical space VU := im DU with orthogonal horizontal complement HU := ker DU∗ .
Define also the covariant midpoint operator (AU ξ)(x→y) := ξx + Ad(U(x→y) )ξy .
Now let f ∈ C ∞ (M )G be any smooth G-invariant function with w := ∇f (U ) ∈ HU . For any
+
ξ ∈ su(2)V and X ∈ su(2)E , invariance gives f (exp(tξ)·(exp(sX)U )) = f (exp(sX)U ) identically in
(t, s). Writing exp(tξx ) exp(sXe ) exp(−t Ad(Ue )ξy ) = exp(Ze (t, s)), the Baker-Campbell-Hausdorff
expansion yields ∂t Ze (0, 0) = (DU ξ)e , ∂s Ze (0, 0) = Xe , and

1
1
1
∂t ∂s Ze (0, 0) = [ξx , Xe ] + [Xe , − Ad(Ue )ξy ] = (AU ξ)e , Xe .
2
2
2

Since u 7→ exp(uZ)U is a geodesic of the bi-invariant metric, differentiating f (exp(Z(t, s))U ) in t and
s at (0, 0) gives 0 = Hess f (U )[DU ξ, X]+⟨w, ∂t ∂s Z(0, 0)⟩HS . By bi-invariance ⟨we , [(AU ξ)e , Xe ]⟩HS =
⟨[we , (AU ξ)e ], Xe ⟩HS , so


Hess f (U ) DU ξ, X = −


1 
w, AU ξ , X HS
2

+

∀ξ ∈ su(2)V , X ∈ su(2)E .

(32)

Define the linear operator TU : VU → TU M by TU (DU ξ) := − 12 [w, AU ξ] (well-defined whenever
w is fixed by the Lie algebra ker DU of the stabilizer GU , because DU ξ = 0 =⇒ Ad(Ue )ξy =
ξx =⇒ (AU ξ)e = 2ξx =⇒ [we , (AU ξ)e ] = 2[we , ξx ] = 0). Then (32) says precisely that
the horizontal-vertical and vertical-vertical blocks of Hess f (U ) are HessHV f (U ) = ΠH TU and
HessVV f (U ) = ΠV TU . Crucially, the vertical-vertical block enters ∥ Hess f (U )∥2HS with a plus sign,
and by Pythagoras (HU ⊥ VU , so ∥ΠH TU ∥2HS = ∥TU ∥2HS − ∥ΠV TU ∥2HS ):
∥ Hess f (U )∥2HS = ∥ HessHH f (U )∥2HS + 2∥ HessHV f (U )∥2HS + ∥ HessVV f (U )∥2HS
= ∥ HessHH f (U )∥2HS + 2∥TU ∥2HS − ∥ΠV TU ∥2HS .

(33)

(Sanity check on R2 / SO(2): there T is purely vertical, so ΠH T = 0, ∥T ∥2 = ∥ΠV T ∥2 = (f ′ )2 /r2 ,
and 2∥T ∥2 − ∥ΠV T ∥2 = +(f ′ )2 /r2 , recovering Γ2 = (f ′′ )2 + (f ′ )2 /r2 . The identity (33) is also
+
verified directly to 10−11 on live SU(2)E tori in Layer 3.)
Whenever w ∈ HU is fixed by the compact stabilizer GU (note that the abelian test connections
e
U (θL ) and U ∗ below are reducible connections lying in the singular stratum with stabilizer U(1)H
rather than {±I}, which is why all computations are performed upstairs on smooth M ), the
compact-group slice theorem [1, 5] provides an ε > 0 such that the exponential normal disk
S := {exp(X)U : X ∈ HU , ∥X∥HS < ε} is a GU -invariant slice whose tubular neighborhood
19


G · S ⊂ M is G-equivariantly diffeomorphic to G ×GU S. Choose χ ∈ Cc∞ ([0, ε2 )) with χ ≡ 1
near 0, and define f0 (exp(X)U ) := χ(∥X∥2HS )⟨w, X⟩HS on S. Because GU acts isometrically
preserving HU and fixes w, f0 is GU -invariant and extends uniquely to a smooth G-invariant
function f (g · s) := f0 (s) on G · S (zero outside), satisfying ∇f (U ) = w and, for all X, Y ∈ HU ,
∂2
HessHH f (U )[X, Y ] = ∂s∂t
f0 (exp(sX + tY )U ) = 0. Substituting (33) into (31) gives
0,0

Γ2 (f, f )(U ) = 1 + Hess(−2βtH SW )(U )[w, w] + 2∥TU ∥2HS − ∥ΠV TU ∥2HS .

(34)

If Γ2 (f, f )(U ) < 0, then by smoothness of Γ2 (f, f ) on M and openness/density of the regular
+
stratum Mreg = SU(2)E
reg (where generic pairs of holonomies generate a dense subgroup of SU(2)),
Γ2 (f, f ) < 0 on a nonempty open G-invariant subset of Mreg , proving failure of uniform positive
Bakry-Émery curvature on Mreg /G.

A.2 Exact Plane-Wave Evaluation for All d ≥ 3 via Twisted-Polyakov Z2 Flux
π
Fix d ≥ 3 and an even torus Λ2L = (Z/(2L)Z)d (L ≥ 2). Set H := −E3 = √i2 σ3 , θL := 4L
, and
+

e (θL ) ∈ SU(2)E (Λ2L ) by
define the periodic connection U
P
√
x
e
e
U(x,x+e1 ) (θL ) := exp(θL 2H),
U(x,x+eµ ) (θL ) := (−1) ν<µ ν I

(µ = 2, . . . , d).

Direct multiplication
around every elementary (µ, ν)-plaquette (µ < ν) cancels the constant
√
eP (θL ) = −I everywhere. The Polyakov loop
factor exp(θL 2H) and yields √exact holonomy U
along axis 1 is √
P1 = exp(2LθL 2H) = diag(i, −i) ̸= ±I, whose centralizer in SU(2) is exactly
ee (θL ), the
U(1)H = {exp(t 2H) : t ∈ R}; since every element of U(1)H commutes with all links U
stabilizer GUe(θ ) consists strictly of constant U(1)H -valued gauge transformations and fixes H and
L
every staggered test vector
w(x,x+eµ ) := q

cµ

Pd

(−1)

xα

H,

(2L)d
P

P

2(cµ −cν )(−1)

√

(2L)d

d
X

cµ = 0,

∥c∥2 = 1.

µ=1
x

ee )H = H, (D ∗ w)x = 2(−1)
√
Since Ad(U
e
U
(2L)d
t

α=1

µ cµ )H = 0, so w ∈ HU
e.

P

(

ee , each (µ, ν)Along etwe U

x

H

plaquette has holonomy e
P
cν )2 = 4d∥c∥22 − 4( µ cµ )2 = 4d, we get

(−I), and since Re Tr(H 2 (−I)) = +1 and

µ<ν 4(cµ −

P


e (θL ) [w, w] = −8dβtH .
Hess(−2βtH SW ) U
e (θL ))[w, w] = −8dβtH hold verbatim for
(In particular, this construction and Hess(−2βtH SW )(U
1
every d ≥ 2, giving 1 + Hess(−2βtH SW )[w, w] = 1 − 8dβtH < 0 for every βtH > 8d
and establishing
the direct link-space Bakry-Émery barrier 1/(8d) across all d ≥ 2, including 1/16 in d = 2.)
On the H-direction, [w, ·] = 0, so TUe acts strictly on the two root directions E± := √12 (E1 ±iE2 ) ∈
√
ee (θL ))E± = e±iαL δµ,1 E± with αL := 2θL = π . Thus
su(2)C , where adH E± = ∓i 2E± and Ad(U
2L
on each root sector, DθL , AθL are constant-coefficient operators diagonalized by ordinary plane waves
π
, q2 , . . . , qd ) (which never hits 0 or
ψq (x) = (2L)−d/2 eiq·x (q ∈ Lπ Zd /(2πZ)d ). Writing q̃ := (q1 + 2L
π
∗
(π, . . . , π) because q1 ∈ L Z), the eigenvalues of ∆θL = DθL DθL and A∗θL AθL = 4dI −∆θL are λs (q̃) =
Pd
Pd
1
1
2
2
2
µ=1 4 sin (q̃µ /2) > 0 and λc (q̃) =
µ=1 4 cos (q̃µ /2) > 0. Since | − 2 adH E± | = 2 and the two
∗
2
conjugate root sectors contribute identically, direct evaluation of ∥TUe ∥2HS = 12 · 2 Tr(∆−1
θL AθL Mw AθL )
−1
d
(where (Mw2 )e,e = c2µ(e) /(2L)d ) and ∥ΠV TUe ∥2HS = Tr(∆−1
θL BθL (4dI − ∆θL ) BθL )/(2L) (where
e θ has eigenvalue −2
BθL = Dθ∗L CD
L

∥TUe ∥2HS =

1 X
(2L)d q

P

µ cµ cos q̃µ ) yields

Pd

2
2
µ=1 cµ · 4 cos (q̃µ /2)

λs (q̃)

d
1 X 2 µ=1 cµ cos q̃µ
(2L)d q
λs (q̃) λc (q̃)

P

∥ΠV TUe ∥2HS =

,

20

2

.


1
2
c 2
By AM-GM, λs (q̃)λc (q̃) ≤ ( λs +λ
2 ) = 4d , so for every L ≥ 2 (using (2L)d

P

q 4 cos q̃µ cos q̃ν = 2δµν ),

d
2
X X
2∥c∥22
1
1
=
2
c
cos
q̃
= 2.
µ
µ
2
4d2 (2L)d q
4d
2d
µ=1

∥ΠV TUe ∥2HS ≥

For ∥TUe ∥2HS (d ≥ 3), split [−π, π]d into [−π, π]d \ Bδ (0) (where the integrand is smooth, so the
shifted Riemann sum converges to the integral) and Bδ (0) (δ ∈ (0, 1)). Each shifted grid point
π
π
π d
q̃ = (q1 + 2L
] of volume ( Lπ )d =
, q2 , . . . , qd ) sits at the center of a unique cube Qq̃ := q̃ + [− 2L
, 2L

(2π)d
π
π
. Because q1 ∈ Lπ Z, ∥q̃∥∞ ≥ |q̃1 | ≥ 2L
, so every y ∈ Qq̃ satisfies ∥y∥∞ ≤ ∥q̃∥∞ + 2L
≤ 2∥q̃∥∞ ,
(2L)d
√
1
4d
4
whence ∥y∥2 ≤ 2 d∥q̃∥2 and ∥q̃∥2 ≤ ∥y∥2 throughout Qq̃ . Using λs (q̃) ≥ π2 ∥q̃∥22 , 4 cos2 (q̃µ /2) ≤ 4,
2
√
√2
√
π d
d
and ∥y∥2 ≤ ∥q̃∥2 + 2L ≤ (1 + 2 )δ ≤ (1 + d)δ for q̃ ∈ Bδ (0), y ∈ Qq̃ , and L ≥ π/δ, the shifted

Riemann sum over q̃ ∈ Bδ (0) is bounded uniformly in L ≥ π/δ by
X
1
4
1 dd y
d−2 δ↓0
≤ 4π 2 d
) −−→ 0
4
2 (2π)d = O(δ
d
2
√
(2L) q̃∈B (0) π2 ∥q̃∥2
∥y∥
B(1+ d)δ (0)
2
Z

(d ≥ 3).

δ

Letting L → ∞ and then δ ↓ 0, axis symmetry of [−π, π]d yields
lim

L→∞

∥TUe ∥2HS =
=

1 Pd
2
µ=1 4 cos (qµ /2)
d

Z
[−π,π]d

1
d

λs (q)

dd q
(2π)d

4d − λs (q) dd q
1
= 4GZd (0, 0) − = gflat (d).
d
λs (q) (2π)
d
[−π,π]d

Z

e (θL )) ≤ 1 + 2gflat (d) − 12 − 8dβtH , which is strictly
Plugging into (34) gives lim supL→∞ Γ2 (f, f )(U
2d
1
1
negative for every βtH > 8d (1 + 2gflat (d) − 2d2 ), proving (29) for all d ≥ 3.

A.3 Exact 3-Band Harper-Hofstadter Proof for d = 2
2 (L ≥ 1) with the period-3 Landau-flux
In d = 2, GZ2 (0, 0) = ∞, so we work on Λ6L = (Z/(6L)Z)
√
2π
∗
∗
2πi/3 , e−2πi/3 ) ̸= ±I),
connection U(x,x+e1 ) := I, U(x,x+e2 ) := exp( 3 x1 2H) (ϕ3 = 2π
3 , gϕ3 = diag(e
whose stabilizer is again constant U(1)H fixing w with c = ( √12 , − √12 ). Since Re Tr(H 2 gϕ3 ) =
1
1
∗
− cos( 2π
3 ) = 2 , we get Hess(−2βtH SW )(U )[w, w] = −16βtH · 2 = −8βtH .
On the root sectors E± , Ad(gϕ3 ) acts by magnetic flux Φ3 = ± 2π
3 (u(x,x+e1 ) = 1, u(x,x+e2 ) =
−2πix
/3
1
e
). In the 3-site magnetic unit cell x1 ∈ {0, 1, 2}, the Bloch adjacency matrix is





2 cos q2
1
e−3iq1


2 cos(q2 − 2π
1
H3 (q1 , q2 ) =  1
,
3 )
e3iq1
1
2 cos(q2 + 2π
)
3

∆Φ3 (q) = 4I3 − H3 (q),

3
with exact characteristic polynomial det(µI3 − H3 (q))
+ cos 3q2 ). Since
√ = µ − 6µ − 2(cos 3q1 √
| cos 3q1 + cos 3q2 | ≤ 2, every root satisfies |µ| ≤ 1 + 3 < 4, so ∆Φ3 ≻ (3 − 3)I is uniformly
gapped on Λ6L . Because c21 = c22 = 21 on both axes and A∗Φ3 AΦ3 = 8I − ∆Φ3 ,

∥TU ∗ ∥2HS =


1
1
1
∗
Tr ∆−1
Tr ∆−1
Φ3 AΦ3 AΦ3 =
Φ3 (8I − ∆Φ3 ) = 4GΦ3 (6L) − .
2
2
2(6L)
2(6L)
2

For ∥ΠV TU ∗ ∥2HS , let (SV ψ)x = (−1)x1 +x2 ψx and (SE η)e = (−1)x1 +x2 ηe (e = (x, x + eµ )) be
the parity involutions. They satisfy (SE AΦ3 ψ)e = (−1)x1 +x2 (ψx + ue ψx+eµ ) = (−1)x1 +x2 ψx −
ue (−1)x1 +x2 +1 ψx+eµ = (DΦ3 SV ψ)e , whence SV ∆Φ3 SV = A∗Φ3 AΦ3 = 8I − ∆Φ3 . Using ΠV =
∗
∗ e
∗ e
DΦ3 ∆−1
Φ3 DΦ3 and DΦ3 CSE AΦ3 = DΦ3 CDΦ3 SV = BΦ3 SV gives
∥ΠV TU ∗ ∥2HS =


1
−1
−1
Tr
∆
B
(8I
−
∆
)
B
.
Φ
Φ
Φ
3
3
3
Φ
3
(6L)2

21


Diagonalizing ∆Φ3 with eigenvalues λj ∈ (0, 8) and applying two-step AM-GM,

1
1
1
1
1
≥q
≥ ,
+
2 λj (8 − λk ) λk (8 − λj )
16
[λj (8 − λj )][λk (8 − λk )]
2 ) = 2(6L)2 )
together with (BΦ3 )x,x = 2(c1 + c2 ) = 0 and off-diagonal moduli |cµ | (giving Tr(BΦ
3
1
yields ∥ΠV TU ∗ ∥2HS ≥ 16
· 2 = 18 . Finally, as L → ∞, smoothness of (4I3 − H3 (q))−1 yields
(2D)

GΦ3 (6L) → G2π/3 (0, 0), where Vieta’s formulas on det((4 − λ)I3 − H3 (q)) = −λ3 + 12λ2 − 42λ +
(40 − 2(cos 3q1 + cos 3q2 )) give
∞
14
d2 q
7 X
p2n
=
≤ 0.350880.
2
n
2
40
−
2(cos
3q
+
cos
3q
)
(2π)
20
100
[0,2π]
1
2
n=0
(2)

Z

(2D)

G2π/3 (0, 0) =

(2D)

Substituting into (34) gives lim supL→∞ Γ2 (f, f )(U ∗ ) ≤ 1 + 2(4G2π/3 (0, 0) − 12 ) − 18 − 8βtH =
(2D)

(2D)

1
1
8(G2π/3 (0, 0) − 64
− βtH ) < 0 for every βtH > G2π/3 (0, 0) − 64
, completing the proof of (29).

A.4 Like-for-Like Temporal-Gauge Residual-Quotient Ceiling on Open-Time
Cylinders ΛL,2T
Finally, we prove Theorem 4(a)(i) on the exact same temporal-gauge open-time cylinders ΛL,2T =
(Z/LZ)d−1 × {−T + 1, . . . , T } (L ≥ 4 even, T ≥ 2) of Theorem 3, with residual time-independent
d−1
spatial gauge group Gsp = SU(2)(Z/LZ)
acting simultaneously across all 2T time slices. Let U⃗x∗,µ
√
π
be the (d − 1)-dimensional spatial connection on (Z/LZ)d−1 given by U⃗x∗,1 := exp( 2L
2H) and (for
P

x

d ≥ 3) U⃗x∗,µ := (−1) 1≤ν<µ ν I (µ = 2, . . . , d − 1). Every spatial plaquette has holonomy −I, and
the spatial Polyakov loop along axis 1 is diag(i, −i) ̸= ±I. Define the time-alternating cylinder
configuration
temp
x0 ∗
U(x
x,µ
x),µ := (−1) U⃗
0 ,⃗

x0 ∈ {−T + 1, . . . , T }, ⃗x ∈ (Z/LZ)d−1 , 1 ≤ µ ≤ d − 1 .


temp
temp
†
Then every timelike bond satisfies U(x
x),µ (U(x0 +1,⃗
x),µ ) = −I, every spatial plaquette has holonomy
0 ,⃗
(−1)4x0 (−I) = −I, and the residual stabilizer in Gsp is strictly constant U(1)H . Set w(x0 ,⃗x),µ :=
cµ
(−1)x0 +
2T Ld−1

Pd−1

x0

(−1)
√
H for d ≥ 3 ( d−1
H for d = 2.
µ=1 cµ = 0, ∥c∥2 = 1), or w(x0 ,x1 ),1 :=
2T L
x
∗
∗
∗
Because Ad((−1) 0 U ) = Ad(U ) is independent of x0 , Dsp w = 0 (both slice-by-slice and after
summing (−1)x0 over x0 ), and w is fixed by constant U(1)H .
Along etwe Uetemp , each of the (2T − 1)Ld−1 (d − 1) timelike bonds shifts by 2w(x0 ,⃗x),µ around −I,
1
contributing −2βtH · 4|we |2 (summing to −8(1 − 2T
)βtH ), while for d ≥ 3 the spatial plaquettes in
each slice contribute −8(d − 1)βtH identically, giving
√

α=1

xα

P

(

Hess Vtemp U

temp 

[w, w] =

1
−8(1 − 2T
)βtH , d = 2,
1
−8(d − 2T )βtH , d ≥ 3.

For the residual gauge-orbit curvature in (34), every vertical vector (Dsp ξ)(x0 ,⃗x),µ and midpoint
(1-slice)

(Asp ξ)(x0 ,⃗x),µ is independent of x0 , so ∆cyl
, and [w(x0 ,⃗x),µ , (Asp ξ)(x0 ,⃗x),µ ] carries
sp = 2T ∆sp
x
0
the alternating factor (−1) , which is orthogonal to every time-independent vertical vector
P
( Tx0 =−T +1 (−1)x0 = 0). Hence ΠV TU temp = 0 identically, while the two factors of 1/(2T ) (from |w|2
−1
and (∆cyl
sp ) ) against the 2T time slices yield
2∥TU temp ∥2HS =

2gsp (L) T →∞
−−−−→ 0
2T

22


(1-slice)

(1-slice)

(1-slice)

1
Tr((∆sp
for every fixed even L ≥ 4 (where gsp (L) := Ld−1
)−1 (Asp
)∗ Ce 2 Asp
) < ∞ is
∞
independent of T ). Plugging into (34) with the slice function f ∈ C (SU(2)Esp )Gsp gives

(

lim

T →∞


Γtemp
(f, f ) U temp =
2

1 − 8βtH ,
d = 2,
1 − 8dβtH , d ≥ 3,

temp
which is strictly negative for every βtH > βBE
(d). Smoothness of Γtemp
(f, f ) and density of
2
Esp
SU(2)reg prove Theorem 4(a)(i).

References
[1] G. D. Mostow, Equivariant embeddings in Euclidean space, Ann. of Math. (2) 65 (1957),
432-446.
[2] B. O’Neill, The fundamental equations of a submersion, Michigan Math. J. 13 (1966), 459-469.
[3] R. L. Dobrushin, The description of a random field by means of conditional probabilities and
conditions of its regularity, Theory Probab. Appl. 13 (1968), 197-224.
[4] R. L. Dobrushin, Prescribing a system of random variables by conditional distributions, Theory
Probab. Appl. 15 (1970), 458-486.
[5] G. E. Bredon, Introduction to Compact Transformation Groups, Pure and Applied Mathematics
46, Academic Press, New York (1972).
[6] D. E. Amos, Computation of modified Bessel functions and their ratios, Math. Comp. 28
(1974), 239-251.
[7] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445-2459.
[8] M. Lüscher, Construction of a selfadjoint, strictly positive transfer matrix for Euclidean lattice
gauge theories, Commun. Math. Phys. 54 (1977), 283-292.
[9] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440-471.
[10] O. Babelon and C. M. Viallet, The Riemannian geometry of the configuration space of gauge
theories, Commun. Math. Phys. 81 (1981), 515-525.
[11] H. Föllmer, A covariance estimate for Gibbs measures, J. Funct. Anal. 46 (1982), 387-395.
[12] E. Seiler, Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical
Mechanics, Lecture Notes in Phys. 159, Springer, Berlin (1982).
[13] D. Bakry and M. Émery, Diffusions hypercontractives, in Séminaire de Probabilités XIX,
Lecture Notes in Math. 1123, Springer, Berlin (1985), 177-206.
[14] J. Glimm and A. Jaffe, Quantum Physics: A Functional Integral Point of View, 2nd ed.,
Springer, New York (1987).
[15] R. Holley and D. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, J. Stat.
Phys. 46 (1987), 1159-1194.
[16] B. Zegarliński, Dobrushin uniqueness theorem and logarithmic Sobolev inequalities, J. Funct.
Anal. 105 (1992), 77-111.
¯
[17] K. Marton, Bounding d-distance
by informational divergence: a method to prove measure
concentration, Ann. Probab. 24 (1996), 857-866.
23


[18] S. G. Bobkov and F. Götze, Exponential integrability and transportation cost related to
logarithmic Sobolev inequalities, J. Funct. Anal. 163 (1999), 1-28.
[19] H. Djellout, A. Guillin, and L. Wu, Transportation cost-information inequalities and applications
to random dynamical systems and diffusions, Ann. Probab. 32 (2004), 2702-2732.
[20] L. Wu, Poincaré and transportation inequalities for Gibbs measures under the Dobrushin
uniqueness condition, Ann. Probab. 34 (2006), 1960-1989.
[21] H.-O. Georgii, Gibbs Measures and Phase Transitions, 2nd ed., de Gruyter Studies in Mathematics 9, Walter de Gruyter, Berlin (2011).
[22] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
Grundlehren der mathematischen Wissenschaften 348, Springer, Cham (2014).
[23] H. Shen, R. Zhu, and X. Zhu, A stochastic analysis approach to lattice Yang-Mills at strong
coupling, Commun. Math. Phys. 400 (2023), 805-851; arXiv:2204.12737.
[24] H. Shen, R. Zhu, and X. Zhu, Langevin dynamics of lattice Yang-Mills-Higgs and applications,
preprint (2024), arXiv:2401.13299.
[25] S. Cao, R. Nissim, and S. Sheffield, Expanded regimes of area law for lattice Yang-Mills theories,
preprint (2025), arXiv:2505.16585.
[26] S. Cao, R. Nissim, and S. Sheffield, Dynamical approach to area law for lattice Yang-Mills,
preprint (2025), arXiv:2509.04688.
[27] R. Nissim, U(N ) lattice Yang-Mills in the ’t Hooft regime, preprint (2025), arXiv:2510.22788.
[28] J. Piazza and H. Shen, Log-Sobolev inequality for 2D SU(N ) lattice gauge theory at all couplings,
preprint (2026), arXiv:2610.35286.
[29] D. Demin, Global sharp von Mises logarithmic Sobolev inequality on the unit circle, preprint
(2026), arXiv:2612.20505.

24
