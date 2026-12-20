# The Cut-Locus Branch-Point Obstruction: Exact Negative-Type Snowflaking Classification on Compact Rank-1 Symmetric Spaces and Quantum State Spaces

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-40RFV64DEM9F6BHG/](https://airr.science/papers/ARR-2026-40RFV64DEM9F6BHG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-40RFV64DEM9F6BHG/ARR-2026-40RFV64DEM9F6BHG-v1.pdf](https://airr.science/papers/ARR-2026-40RFV64DEM9F6BHG/ARR-2026-40RFV64DEM9F6BHG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-40RFV64DEM9F6BHG` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional Analysis, Differential Geometry, Quantum Physics
- **Keywords:** Negative type, Hilbert-space snowflaking, Compact rank-1 symmetric spaces, Bures-Wasserstein distance, Fubini-Study metric, Quantum state spaces, Jacobi polynomials, Geodesic RBF kernels, Fractional Brownian fields, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202640rfv64dem9f6bhg.v1](https://n2t.net/ark:/77985/a1arr202640rfv64dem9f6bhg.v1)

## How to Cite

> Lluis Eriksson (2026). The Cut-Locus Branch-Point Obstruction: Exact Negative-Type Snowflaking Classification on Compact Rank-1 Symmetric Spaces and Quantum State Spaces. AIRR.SCIENCE, ARR-2026-40RFV64DEM9F6BHG (v1). https://airr.science/papers/ARR-2026-40RFV64DEM9F6BHG/

```bibtex
@article{arr_2026_40rfv64dem9f6bhg,
  author  = {Lluis Eriksson},
  title   = {{The Cut-Locus Branch-Point Obstruction: Exact Negative-Type Snowflaking Classification on Compact Rank-1 Symmetric Spaces and Quantum State Spaces}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-40RFV64DEM9F6BHG (v1)},
  url     = {https://airr.science/papers/ARR-2026-40RFV64DEM9F6BHG/},
}
```

## Abstract

We determine the exact critical negative-type (Hilbert-space snowflaking) exponent p_*(M, d) = sup{p > 0: (M, d^p) is of negative type} across every compact rank-1 symmetric space M = KP^n (K in {R, C, H, O}, kappa = dim_R K in {1, 2, 4, 8}) equipped with either the Bures-Wasserstein (chordal) metric d_BW = sqrt(2 - 2 sqrt(t)) or the Fubini-Study (geodesic) metric d_FS = arccos(sqrt(t)), and across all finite-dimensional mixed quantum state spaces (D_d, d_BW). Defining the codimension-excess invariant Delta(KP^n) = alpha - beta = kappa(n - 1)/2 from the canonical Jacobi parameters (alpha, beta) = (kappa n / 2 - 1, kappa / 2 - 1), we prove the universal classification p_*(KP^n, d_BW) = p_*(KP^n, d_FS) = max(0, 1 - kappa(n - 1)/2), with attainment at p = p_* whenever Delta < 1. Our four main contributions are: (1) combining the classical Bures-angle hemisphere identification of D_2 with S^3_+ and the chordal metric d_BW = 2 sin(theta/4), a four-line Cauchy branch-cut identity proves that (S^inf, 2 sin(theta/4)) is of negative type on the Hilbert sphere with explicit positive S^3 Gegenbauer spectrum c_k^{(S^3)} > 0 for all k >= 1, establishing p_*(D_2, d_BW) = p_*(CP^1, d_BW) = 1 (attained); (2) an elementary M-fold Jacobi-Rodrigues integration-by-parts theorem proves that the cut-locus branch point t^{1/2} at t = 0 forces alternating zonal harmonics (-1)^{k+1} k^{-(beta+3)} to dominate the diagonal singularity k^{-(alpha+p+2)} whenever p > 1 - Delta, yielding p_*(D_d, d_BW) = p_*(CP^{d-1}, d_BW) = 0 for all d >= 3 and p_*(KP^n) = 0 whenever Delta >= 1 (so no exponential RBF kernel exp(-lambda d^p) is valid at all scales and no fractional Brownian field with Hurst index H > 0 exists); (3) splitting the even Legendre integral on [-1,1] = [-1,0] U [0,1] and combining exact rational step-ratio monotonicity with a closed-form spherical-Laplacian bound ||Lh||_{L^2[0,1]} < 3/20 proves purely analytically that p_*(RP^2, d_BW) = p_*(RP^2, d_FS) = 1/2 (attained for all k >= 1 with margins +47.0% and +10.9%); and (4) within the collapsed regime Delta >= 1, the logarithmic kernel -log(1 - sqrt(t)) exhibits a sharp threshold at Delta = 1: strictly positive for all k >= 1 on CP^2 (exact telescoping closed form) and RP^3 (factored Leibniz series), while failing at explicit finite rational modes on every supercritical space Delta > 1 (c_8 = -313/5969040 on CP^3, c_4 = -139/262080 on CP^4, c_2^{(d)} < 0 for all d >= 6 starting at -83/180180, c_14 = -4781/22691220288 on HP^2, c_6 = -1512623/13752719323200 on OP^2, c_12 = -87881/16986931200 on RP^4). All exact rational identities, finite-mode obstructions, all-d >= 6 inductions, and all-k >= 1 polynomial monotonicities are independently certified by an AST-audited zero-float Python suite (AST=(0,0,0), 7/7 pytest -W error) and formalized in standalone Init-only Lean 4.36.0 (23 theorems, 0 Mathlib, 0 sorryAx, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-40RFV64DEM9F6BHG v1 [Mathematics] 13 Dec 2026

The Cut-Locus Branch-Point Obstruction: Exact
Negative-Type Snowflaking Classification on Compact
Rank-1 Symmetric Spaces and Quantum State Spaces
Lluís Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026

Abstract
When does a Riemannian symmetric space or quantum state space admit an isometric
Hilbert-space snowflake embedding (M, dp/2 ) ,→ H, or equivalently a scale-invariant radial
exponential kernel exp(−λ d(x, y)p ) that is positive definite for every λ > 0? We answer this
question completely across every compact rank-1 symmetric space M = KPn (K ∈ {R, C, H, O},
κ = dim
(chordal) metric
pR K ∈√{1, 2, 4, 8}) equipped with either the Bures–Wasserstein
√
dBW = 2 − 2 t or the Fubini–Study (geodesic) metric dFS = arccos( t), and across all finitedimensional mixed quantum state spaces (Dd , dBW ). Defining the codimension-excess invariant
κ
∆(KPn ) := α − β = κ(n−1)
from the canonical Jacobi parameters (α, β) = ( κn
2
2 − 1, 2 − 1), we
prove the universal classification


κ(n − 1)
n
n
p∗ (KP , dBW ) = p∗ (KP , dFS ) = max 0, 1 −
,
2
with attainment at p = p∗ whenever ∆ < 1, where p∗ (M, d) is the critical negative-type
exponent. Our four main contributions are:
1. Full mixed qubit Bloch ball (d = 2) and Hilbert-sphere positivity: Combining
3
the classical Bures-angle hemisphere identification of D2 with S+
(Hübner 1992; Uhlmann
1992) and the chordal metric dBW = 2 sin(θ/4), a four-line Cauchy branch-cut identity
proves that (S ∞ , 2 sin(θ/4)) is of negative type on the Hilbert sphere, with explicit
(S 3 )
positive S 3 Gegenbauer coefficients ck
> 0 (∀k ≥ 1), establishing p∗ (D2 , dBW ) =
p∗ (CP1 , dBW ) = 1 (attained). Thus the Laplacian Bures kernel exp(−λdBW ) is valid at
all scales on D2 , whereas every super-Laplacian kernel (p > 1) fails.
2. Total isometric snowflaking collapse for d ≥ 3 and all ∆ ≥ 1: An elementary
M -fold Jacobi–Rodrigues integration-by-parts theorem proves that the cut-locus branch
point t1/2 at t = 0 forces alternating zonal harmonics (−1)k+1 k −(β+3) to dominate
the diagonal singularity k −(α+p+2) whenever p > 1 − ∆. Consequently, p∗ (Dd , dBW ) =
p∗ (CPd−1 , dBW ) = 0 for all d ≥ 3 and p∗ (KPn ) = 0 whenever ∆ ≥ 1: no exponential
kernel exp(−λdp ) (p > 0) is positive definite at all scales λ > 0, extending the Gaussian
(p = 2) no-go theorems of Faraut–Harzallah (1974) and Feragen–Lauze–Hauberg (2015)
down to every p > 0.
3. Purely analytic critical attainment on RP2 (∆ = 12 ): Splitting the even Legendre integral on [−1, 1] = [−1, 0] ∪ [0, 1] and combining exact step-ratio monotonicity
3
with a closed-form spherical-Laplacian bound ∥Lh∥L2 [0,1] < 20
proves p∗ (RP2 , dBW ) =
1
2
p∗ (RP , dFS ) = 2 (attained for all k ≥ 1 with analytic margins +47.0% and +10.9%).
4. Exact logarithmic threshold
at ∆ = 1: Within the collapsed regime ∆ ≥ 1, the
√
logarithmic kernel − log(1 − t) separates the critical borderlines CP2 and RP3 —where
it remains conditionally positive definite via an exact telescoping closed form on CP2
and a factored Leibniz series on RP3 , forcing the first negative mode k0 (p) → ∞ as

1


p → 0+ —from every supercritical space (∆ > 1), where it fails at an explicit finite
(d)
313
139
rational mode k0 : c8 = − 5,969,040
(CP3 ), c4 = − 262,080
(CP4 ), c2 < 0 for all d ≥ 6
4,781
1,512,623
83
starting at − 180,180
, c14 = − 22,691,220,288
(HP2 ), c6 = − 13,752,719,323,200
(OP2 ), and
87,881
c12 = − 16,986,931,200 (RP4 ).
All exact rational identities, finite-mode obstructions, all-d ≥ 6 inductions, and all-k ≥ 1 polynomial monotonicities are independently certified by a zero-float Python suite and formalized
in standalone Init-only Lean 4.36.0 (23 theorems, 0 Mathlib, 0 sorryAx, 0 native_decide).

1

Introduction and Main Results

A fundamental question in metric geometry, harmonic analysis, and quantum information theory—
originating with Schoenberg [15, 16, 17]—asks when a metric space (M, d) admits an isometric
embedding of its p-snowflake (M, dp/2 ) into a real Hilbert space H. By Schoenberg’s theorem [16],
(M, dp/2 ) embeds isometrically into H if and only if (M, dp ) is of negative type, meaning that for
P
every finite collection x1 , . . . , xN ∈ M and real weights w1 , . . . , wN with N
i=1 wi = 0,
N
X

wi wj d(xi , xj )p ≤ 0.

(1)

i,j=1

Because the set of exponents p > 0 satisfying (1) is downward closed by Schoenberg subordination [16], every metric space (M, d) carries a sharp geometric invariant: its critical negative-type
snowflaking exponent
p∗ (M, d) := sup p > 0 : (M, dp ) is of negative type


∈ [0, 2],

with the convention sup ∅ = 0.
In quantum information geometry [4, 5], the set Dd of d × d density matrices (ρ ⪰ 0, tr ρ = 1)
1
carries several distinguished metrics, foremost
p among them the trace distance d1 (ρ, σ) = 2 ∥ρ−σ∥1 ,
the quantum Jensen–Shannon divergence JSD(ρ, σ) [21, 18], and the Bures–Wasserstein distance
r

dBW (ρ, σ) :=

q

2 − 2 F (ρ, σ),

F (ρ, σ) := tr

q√

ρσ

√ 2
ρ .

(2)

On pure states ρ = |ψ⟩⟨ψ|, σ = |ϕ⟩⟨ϕ| in the complex projective space CPd−1 ⊂ Dd , the fidelity
reduces to the transition probability t(ψ, ϕ) = |⟨ψ|ϕ⟩|2 = cos2 dFS (ψ, ϕ), whereqdFS (ψ, ϕ) =
√
√
arccos( t) ∈ [0, π2 ] is the Fubini–Study geodesic distance and dBW (ψ, ϕ) =
2−2 t =
2 sin(dFS /2). More generally, on any compact rank-1 symmetric space (compact two-point
homogeneous space) M = KPn in Cartan’s classification [11, 9]—namely RPn (κ = 1), CPn
(κ = 2), HPn (κ = 4), and the Cayley projective plane OP2 (κ = 8, n = 2)—with diameter
π/2 and canonical transition variable t(x, y) = cos2 dFS (x, y) ∈ [0, 1], q
both the geodesic metric
√
√
dFS = arccos( t) and the chordal/Bures–Wasserstein metric dBW = 2 − 2 t are canonically
defined.
Classical harmonic analysis on compact two-point homogeneous spaces—developed by Schoenberg [17], Gangolli [9], Bingham [6], and Faraut–Harzallah [7], and revisited in modern studies of
strictly positive-definite kernels on spheres and compact rank-1 symmetric spaces (CROSS) by
Gneiting [10] and Barbosa–Menegatto [3]—established two fundamental boundary facts for the
geodesic metric dFS :
• On spheres S m = KP1 , Lévy’s Brownian motion exists and dpFS is of negative type if and only
if 0 < p ≤ 1, so p∗ (S m , dFS ) = 1 (attained) [17, 9, 10].
• On projective spaces KPn of dimension n ≥ 2, Lévy’s Brownian motion does not exist:
geodesic distance dFS (p = 1) and its square d2FS (p = 2) fail to be of negative type [9, 7],
implying p∗ (KPn , dFS ) < 1 for n ≥ 2.
2


However, the exact value of p∗ (KPn , dFS ) inside [0, 1) for n ≥ 2, the corresponding critical
exponent p∗ (KPn , dBW ) for the chordal/Bures–Wasserstein metric dBW , and the negative-type
embeddability of the full mixed quantum state space (Dd , dBW ) remained open. In stochastic
geometry, Istas [13] introduced fractional Brownian fields indexed by a metric manifold (M, d),
where a centered Gaussian field {BxH : x ∈ M } with E[(BxH − ByH )2 ] = d(x, y)2H exists if and
only if (M, d2H ) is of negative type, making H∗ (M, d) := 12 p∗ (M, d) the critical Hurst exponent.
In Riemannian kernel learning, Feragen–Lauze–Hauberg [8] and Jayasumana et al. [14] showed
that the Gaussian geodesic kernel exp(−λd2g ) fails positive definiteness on any non-flat manifold,
leaving open whether fractional powers 0 < p < 1 restore scale-invariant positive definiteness.
Similarly, in metric embedding theory, Assouad’s theorem [2] guarantees that every doubling
space (KPn , dp ) embeds bi-Lipschitzly into Euclidean space for every p ∈ (0, 1), leaving open
whether isometric Hilbert-space snowflaking survives at small p > 0. In quantum information
geometry, where dBW is the canonical
√ quantum Wasserstein-2 metric on Dd [5, 4] alongside the
quantum Jensen–Shannon metric JSD [21, 18], determining p∗ (Dd , dBW ) for d = 2 and d ≥ 3
directly settles when Bures–Wasserstein radial kernels are valid at all scales.

1.1

Main Theorems

For a compact rank-1 symmetric space M = KPn (K ∈ {R, C, H, O}, κ = dimR K ∈ {1, 2, 4, 8},
with n ≥ 1 and n ≤ 2 for K = O), the canonical Jacobi parameters of its spherical harmonic
expansion are [9, 7]
κn
κ
α =
− 1,
β =
− 1.
(3)
2
2
We introduce the codimension-excess invariant
∆(KPn ) := α − β =

κ(n − 1)
∈ 12 Z≥0 .
2

(4)

Geometrically, κ(n − 1) = dimR (KPn−1 ) is the real dimension of the cut locus {y ∈ KPn : t(x, y) =
0} ∼
= KPn−1 of a point x ∈ KPn , whereas 2∆ = dimR (KPn ) − κ measures the excess dimension of
the cut locus over a single point (∆ = 0 on spheres KP1 = S κ ).
Theorem 1.1 (Exact Negative-Type Classification on All Compact Rank-1 Symmetric Spaces).
For every compact rank-1 symmetric space KPn (K ∈ {R, C, H, O}, n ≥ 1, with n ≤ 2 for K = O),
the critical negative-type snowflaking exponents of both the Bures–Wasserstein metric dBW and
the Fubini–Study geodesic metric dFS coincide and are given by
κ(n − 1)
p∗ (KPn , dBW ) = p∗ (KPn , dFS ) = max 0, 1 −
2


=



1,



1

,

2



0,

KP1 ∼
= Sκ
RP2

(∆ = 0),

(∆ = 21 ),

(∆ ≥ 1).
(5)
1
Moreover, in every subcritical case (∆ < 1), the supremum p = p∗ is attained: both (KP , dBW )
1/2
1/2
and (KP1 , dFS ) are of negative type (p = 1), and both (RP2 , dBW ) and (RP2 , dFS ) are of negative
type (p = 12 ).
all other KPn

Theorem 1.2 (Mixed Quantum State Spaces (Dd , dBW ) and Hilbert-Sphere Positivity).
(a) Mixed-qubit hemisphere lift (classical Bures–Uhlmann geometry [12, 20, 4]):
3
Identifying every qubit density matrix ρ(r) = 12 (I + r · σ) (r ∈ B ⊂ R3 ) with the upper
hemisphere point u(r) := (r,

q

3 ⊂ R4 yields an exact isometry
1 − ∥r∥22 ) ∈ S+

3
(D2 , dBW ) ,→ S+
, 2 sin(θ/4) ,


3

cos θ = u(r1 ) · u(r2 ).


(b) Hilbert-sphere negative type of 2 sin(θ/4): On the infinite-dimensional Hilbert sphere
3 ), the metric
S ∞ (and hence
on every sphere S m , 1 ≤ m ≤ ∞, every KP1 , and D2 ,→ S+
q
√
2 sin(θ/4) = 2 − 2 + 2 cos θ is of negative type. Its Taylor coefficients in x = cos θ satisfy
the exact Cauchy branch-cut identity
ak =

q√
√ Z
∞
2t + 2 − 2
2
dt > 0
tk+1
1

1 − (−1)k /
π

(∀ k ≥ 1),

(6)

and its S 3 Gegenbauer expansion in Uk (cos θ) = sin((k + 1)θ)/ sin θ has the closed-form
strictly positive spectrum
√ 
512 (k + 1) 1 − (−1)k / 2
(S 3 )
 > 0
(∀ k ≥ 1).
(7)
ck
=
π (16k 2 − 1) 16(k + 2)2 − 1
(c) Exact critical snowflaking exponents on mixed quantum state spaces (Dd , dBW ):
p∗ (D2 , dBW ) = p∗ (CP1 , dBW ) = 1
p∗ (Dd , dBW ) = p∗ (CPd−1 , dBW ) = 0

(attained),
(∀ d ≥ 3).

p/2

In particular, for every d ≥ 3 and every p > 0, (Dd , dBW ) does not embed isometrically into
any Hilbert space.
The mechanism driving Theorem 1.1 is a completely general harmonic-analytic obstruction
caused by the non-analytic branch point at the cut locus t = 0.
Theorem 1.3 (Universal Cut-Locus Branch-Point Obstruction). Let M = KPn with Jacobi
parameters (α, β) and ∆ = α − β. Let F ∈ C([0, 1]) ∩ C ∞ ((0, 1)) be a radial function with
parameters b0 > 0, δ ∈ (0, ∞) \ Z≥1 , a0 > 0, and γ ∈ (0, 1). Fix an integer M > max(α + 2δ, β +
2γ) + 3, and assume that F admits endpoint expansions
F (t) =

M
X

bj (1 − t)δ+j + poly<M (1 − t) + O (1 − t)M +1/2


(t → 1− ),

(8)

(t → 0+ ),

(9)

j=0

F (t) = F (0) −

M
X

ar tγ+r + poly<M (t) + O tM +1/2


r=0

such that the remainder after subtracting the displayed singular terms belongs to C M ([0, 1]). Then
R
(α,β)
(α,β)
the zonal Jacobi–Fourier integrals Ik
(−F ) := 01 (−F (t))(1 − t)α tβ Pk
(2t − 1) dt satisfy
(α,β)

Ik

(−F ) =


b0 Γ(α + δ + 1) −(α+2δ+2)
k
1 + O(k −1 )
−Γ(−δ)

a0 Γ(γ + 1)Γ(β + γ + 1) sin(πγ) −(β+2γ+2)
+ (−1)k+1
k
1 + O(k −1 ) .
π
(α,β)

(10)

Consequently, whenever 2δ + α > 2γ + β (equivalently, δ > γ − ∆/2), we have I2m (−F ) < 0
for all sufficiently large m, so F is not of negative type on KPn . (If δ ∈ Z≥1 , the first sum
(α,β)
is a polynomial so its integral vanishes identically for k > δ + M , and I2m (−F ) < 0 holds
unconditionally for all sufficiently large m.)
√
√
For both dpBW = (2 − 2 t)p/2 and dpFS = arccos( t)p (0 < p < 2), the diagonal singularity
has δ = p/2 while the cut-locus singularity has γ = 1/2 with strictly positive a0 (a0 = 2p/2−1 p for
dpBW and a0 = p(π/2)p−1 for dpFS ). Thus 2δ + α > 2γ + β becomes p > 1 − ∆.
Finally, although p∗ (KPn ) = 0 throughout the collapsed regime ∆ ≥ 1, a distinct harmonic√
analytic question remains: does the limiting logarithmic potential LBW (t) := − log(1 − t) =
4


√
−2 log(dBW / 2) (governing Riesz/inverse-power kernels dBW (x, y)−s and logarithmic energies)
stay conditionally positive definite, and how does the first failing harmonic degree k0 (p) behave as
p → 0+ ? Theorem 1.4 establishes a sharp threshold at ∆ = 1, separating the critical borderlines
(∆ = 1, where LBW is conditionally positive definite and k0 (p) → ∞) from the supercritical regime
(∆ > 1, where LBW fails at a finite rational mode k0 (0+ ) < ∞).
√
(α,β)
(α,β)
Theorem 1.4 (Exact Logarithmic Phase Transition at ∆ = 1). Let ck
:= Ik
(− log(1 − t)).
√
(a) Critical borderlines (∆ = 1: CP2 and RP3 ): The logarithmic kernel − log(1 − t) is
(α,β)
conditionally positive definite: ck
> 0 for every k ≥ 1. On qutrit space CP2 (α = 1, β = 0),
every mode admits the elementary closed form

(1,0)
ck


1



 (k + 1)(2k + 1)(2k + 3) ,

k even,

3(k + 1)
,
k(k + 2)(2k + 1)(2k + 3)

k odd.

1
=
+

2k(k + 1)(k + 2)




(11)

On RP3 (α = 21 , β = − 21 ), for every k ≥ 1,
(1/2,−1/2)
ck


X
1 3
4(2k − 1)!! k−1
(j + 1)2
1
=
B 2, k + 2 + k
> 0.
(−1)j
2k
2 k(k + 1)! j=0
(2j + 1)(2j + 3)

(b) Supercritical finite-mode
collapse (∆ > 1): On every compact rank-1 symmetric space
√
with ∆ > 1, − log(1 − t) fails conditional positive definiteness at an explicit finite rational
mode k0 :
(2,0)

• CP3 (d = 4): c8

313
< 0;
= − 5,969,040
(d−2,0)

• CPd−1 for all d ≥ 6: c2
83
;
− 180,180

d−2

4,781
= − 22,691,220,288
< 0;

(7,3)

1,512,623
= − 13,752,719,323,200
< 0;

• OP2 : c6

139
= − 262,080
< 0;
(4,0)

2
(d−2)!
1
= 2(d−1)d(d+1)
− (d−4)
< 0, starting at c2
2(2d+1)!!

(3,1)

• HP2 : c14

(3,0)

CP4 (d = 5): c4

(5,1)

HP3 : c4

=

121
= − 2,821,728
< 0;

(1,−1/2)

RP4 : c12

87,881
= − 16,986,931,200
< 0.

By Schoenberg subordination (Lemma 2.2) and isometric inclusions RP4 ,→ RPn (n ≥ 4),
CP3 ,→ CPd−1 ,→ Dd (d ≥ 4), and HP2 ,→ HPn (n ≥ 2), these single exact rational numbers
furnish a purely algebraic, zero-asymptotic proof that p∗ (KPn , dBW ) = 0 for every supercritical
space ∆ > 1.
Corollary 1.5 (Complete Classification of Geodesic and Bures–Wasserstein RBF Kernels). Let
(M, d) be either (KPn , dBW ), (KPn , dFS ), or (Dd , dBW ). By Schoenberg’s theorem [16], the radial
exponential kernel Kλ,p (x, y) := exp(−λ d(x, y)p ) is positive definite on M for every scale λ > 0
if and only if 0 < p ≤ p∗ (M, d) = max(0, 1 − ∆). In particular:
(i) On the full mixed qubit ball D2 , the Laplacian Bures kernel exp(−λdBW (ρ, σ)) (p = 1) is
positive definite for all λ > 0, whereas every p > 1 (including the Gaussian kernel p = 2)
fails for some λ > 0.
(ii) On Dd for every d ≥ 3 and on every compact rank-1 symmetric space with ∆ ≥ 1, no
exponential kernel exp(−λd(x, y)p ) (p > 0) is positive definite for all λ > 0, sharpening the
p = 2 curvature no-go theorems of [7, 8, 14] down to every positive exponent p > 0.
Corollary 1.6 (Isometric vs. Bi-Lipschitz Snowflaking Dichotomy). Although every compact
rank-1 symmetric space (KPn , dp ) embeds bi-Lipschitzly into finite-dimensional Euclidean space
for every p ∈ (0, 1) by Assouad’s theorem [2], isometric Hilbert-space snowflaking (M, dp/2 ) ,→ H
collapses abruptly from p∗ = 1 (KP1 ) and p∗ = 21 (RP2 ) to p∗ = 0 on every KPn with ∆ ≥ 1.
5


Table 1: Complete negative-type snowflaking and logarithmic classification across Cartan’s
compact rank-1 symmetric√spaces KPn and mixed quantum state spaces Dd . Exact first negative
modes k0 of ck (− log(1 − t)) are verified in exact Q arithmetic and in Lean 4.36.0.
Space M
1

κ
κ

KP = S , D2 1, 2, 4, 8
RP2
1

√
t)

(α, β)

∆

p∗ Att. − log(1 −

( κ2 − 1, κ2 − 1)
(0, − 12 )

0

1

1
2

1
2

Yes CPD (∀k ≥ 1)
Yes CPD (∀k ≥ 1)

0
0

—
—

CPD (∀k ≥ 1)
CPD (∀k ≥ 1)

Critical borderline
Critical borderline

0
2
0
2
0
3
0
d−2 0
4
0
4
0

—
—
—
—
—
—
—

Fails
Fails
Fails
Fails
Fails
Fails
Fails

87,881
k0 = 12: − 16,986,931,200
313
k0 = 8: − 5,969,040
4,781
k0 = 14: − 22,691,220,288
139
k0 = 4: − 262,080
83
k0 = 2: − 180,180 (d = 6)
121
k0 = 4: − 2,821,728
1,512,623
k0 = 6: − 13,752,719,323,200

RP3
CP2 ⊂ D3

1
2

( 12 , − 12 )
(1, 0)

1
1

RP4 (n ≥ 4)
CP3 ⊂ D4
HP2 (n ≥ 2)
CP4 ⊂ D5
CPd−1 (d ≥ 6)
HP3
OP2

1
2
4
2
2
4
8

(1, − 12 )
(2, 0)
(3, 1)
(3, 0)
(d − 2, 0)
(5, 1)
(7, 3)

3
2

Exact k0 / obstruction
—
—

Corollary 1.7 (Critical Hurst Exponents for Manifold-Indexed Fractional Brownian Fields).
In Istas’s framework [13], a fractional Brownian field {BxH : x ∈ KPn } with E[(BxH − ByH )2 ] =
d(x, y)2H (d ∈ {dBW , dFS }) exists if and only if 0 < H ≤ H∗ (KPn ) := max(0, 12 − κ(n−1)
):
4
specifically H∗ (KP1 ) = 12 (attained), H∗ (RP2 ) = 14 (attained), and no fractional Brownian field
with any Hurst exponent H > 0 exists on RPn (n ≥ 3), CPn (n ≥ 2), HPn (n ≥ 2), or OP2 .
Remark 1.8 (Why Trace Distance and Pure-State
Quantum JSD Escape Collapse). On pure
√
d−1
states CP , the trace distance d1 (ψ, ϕ) = 1 − t satisfies d21 = 1 − t (hence p∗ (CPd−1 , d1 ) = 2
for every d ≥ 2), while the pure-state quantum Jensen–Shannon divergence equals
√ !
1+ t
1
1
1
JSD(|ψ⟩⟨ψ|, |ϕ⟩⟨ϕ|) = h2
= log 2 − t − t2 − t3 − · · · ,
2
2
12
30
where h2 (q) = −q log q − (1 − q) log(1 − q) is symmetric around q = 12 [21, 18]. Both dp1 and
JSDp/2 are therefore real-analytic functions of t at t = 0 (all half-integer powers tr+1/2 vanish
identically, so a0 = 0). By Theorem 1.3, the cut-locus branch-point obstruction vanishes for both
dp1 and pure-state JSDp/2 , clarifying why the mechanism that forces p∗ = 0 for dBW and dFS at
d ≥ 3 does not obstruct d1 or pure-state JSD (this shows absence of the cut-locus obstruction,
without itself proving negative type for JSD on Dd when d ≥ 3).
Remark 1.9 (Discretization Resolution Needed for Finite-Point Witnesses). On CP5 (d = 6),
(4,0)
83
the first negative logarithmic mode c2
= − 180,180
≈ −4.6 × 10−4 has small modulus relative
to the diameter scale. By the partition-discretization bound proved in Proposition 2.1 below,
witnessing a negative quadratic form via a finite mesh of diameter δ requires modulus of continuity
ωK (δ) < |λk0 | ∥f ∥2L2 /∥f ∥2L1 , which explains why coarse random point samples (e.g., N ≤ 60)
typically remain positive semidefinite even though (Dd , dpBW ) fails negative type for every p > 0.

2

Harmonic Analysis on Compact Rank-1 Symmetric Spaces

Let M = G/K = KPn be a compact rank-1 symmetric space with normalized G-invariant
probability measure σ and canonical distance variable t(x, y) = cos2 dFS (x, y) ∈ [0, 1]. Fixing an
origin o ∈ M , the pushforward of σ under y 7→ t(o, y) is the Beta probability measure [11, 9]
dµα,β (t) =

1
(1 − t)α tβ dt
B(α + 1, β + 1)
6

on [0, 1],

(12)


(a) Universal Phase Diagram Across All ℙ n and Dd
S

= ℙ 1 ; D2

0.8
0.6

ℝℙ 2 (p ¤ = 12 )

0.4
ℝℙ 4

ℂℙ 4

(k0 =12)

0.2

ℂℙ 2 ; ℝℙ 3

(k0 =4)

ℂℙ 3 ; ℍℙ 2

(CPD log)

(k0 =8; 14)

ℂℙ 5 ; ℍℙ 3 ; ℙ 2
(k0 =2; 4; 6)

0.0
0

1

2

3

First negative zonal mode k0 (p) (log scale)

Critical exponent p ¤ (M; dBW ) = p ¤ (M; dFS )

1.0

∙

(b) Critical Divergence vs. Supercritical Finite-Mode Lock-In

Subcritical (¢ < 1): p ¤ = 1 ¡ ¢ > 0 (attained)
Critical (¢ = 1): p ¤ = 0, ¡log dBW CPD
Supercritical (¢ > 1): p ¤ = 0, finite-mode collapse

4

Codimension-excess invariant ¢ = ® ¡ ¯ = ∙(n2¡ 1)

ℂℙ 2 (¢ = 1, k0 (p) ! 1 as p ! 0 + )
ℝℙ 2 (¢ = 12 , k0 (p) ! 1 as p ! 12 + )
ℂℙ 3 (¢ = 2, finite limit k0 (0 + ) = 8)
ℂℙ 4 (¢ = 3, finite limit k0 (0 + ) = 4)
ℂℙ 5 (¢ = 4, finite limit k0 (0 + ) = 2)

102

101

0.0

0.2

0.4

0.6

p
Snowflaking exponent p in dBW

0.8

1.0

Figure 1: (a) Exact universal phase diagram p∗ (KPn , dBW ) = p∗ (KPn , dFS ) = max(0, 1 − ∆) as a
function of the codimension-excess invariant ∆ = κ(n−1)
across all compact rank-1 symmetric
2
spaces and mixed quantum state spaces Dd . (b) First negative even zonal mode k0 (p) of Ik (−dpBW )
versus exponent p: on the critical borderline CP2 (∆ = 1), k0 (p) → ∞ as p → 0+ , whereas
on supercritical spaces CP3 , CP4 , CP5 (∆ > 1), k0 (p) locks onto the finite rational asymptotes
k0 (0+ ) = 8, 4, 2.
κ
with (α, β) = ( κn
2 − 1, 2 − 1) as in (3). The zonal spherical functions of (G, K) are the normalized
Jacobi polynomials [19]
(α,β)

Pk

φk (t) =

(2t − 1)

(α,β)

Pk

(1)

(α,β)
Pk
(1) =

,

which satisfy the orthogonality relations
identity on [0, 1]:
(α,β)

(1 − t)α tβ Pk

k+α
k

!

> 0,

k ∈ Z≥0 ,

R1

2
0 φj (t)φk (t) dµα,β (t) = δjk ∥φk ∥L2 and the Rodrigues

i
(−1)k dk h
α+k β+k
(1
−
t)
t
.
k! dtk

(2t − 1) =

(13)

For any f ∈ L1 ([0, 1], (1 − t)α tβ dt), we write
(α,β)
Ik
(f )

:=

Z 1
0

(α,β)

f (t) (1 − t)α tβ Pk

(2t − 1) dt.

(14)

Proposition 2.1 (Bochner–Schoenberg–Gangolli Criterion [9, 7]). A continuous radial kernel
K(x, y) = ψ(t(x, y)) on M = KPn is conditionally positive definite (i.e., −K is of negative type)
if and only if
(α,β)
Ik
(ψ) ≥ 0
for every integer k ≥ 1.
2
b
Proof. Expanding ψ = ∞
k=0 ψk φk in L (µα,β ), Gangolli [9, Thm. 3.14] and Faraut–Harzallah [7,
Théorème 4.1] prove that K is conditionally positive definite on M if and only if ψbk ≥ 0 for all
(α,β)
(α,β)
k ≥ 1. Since ψbk equals Ik
(ψ) divided by the positive constant B(α + 1, β + 1) Pk
(1) ∥φk ∥2L2 ,

P

(α,β)

we have ψbk ≥ 0 ⇐⇒ Ik
(ψ) ≥ 0.
(α,β)
For completeness, we make the finite-point necessity step explicit. Suppose Ik0 (ψ) < 0
for
some k0 ≥ 1, and set f (x) := φk0 (t(x, o)) ∈ C(M ). By orthogonality to φ0 ≡ 1, we have
R
M f dσ = 0. Moreover, by the Funk–Hecke / spherical addition formula on the two-point
homogeneous space M = G/K, the integral operator with kernel K acts on the k0 -th spherical

(α,β)
(α,β)
eigenspace as multiplication by λk0 := ψbk0 ∥φk0 ∥2L2 = Ik0 (ψ)/ B(α + 1, β + 1)Pk0 (1) < 0, so
Q(f dσ) :=

ZZ
M ×M

K(x, y) f (x) f (y) dσ(x) dσ(y) = λk0 ∥f ∥2L2 (σ) < 0.
7


Given any ε > 0, by compactness of M and uniform continuity of K on M ×M , choose a finite Borel
F
partition M = N
that |K(x, y) − K(xi , xj )| ≤Rε whenever
i=1 Ei and representatives xi ∈ Ei such
R
P
(x, y) ∈ Ei × Ej . Defining exact real weights wi := Ei f (x) dσ(x) yields N
i=1 wi = M f dσ = 0
identically and
N
X

wi wj K(xi , xj ) − Q(f dσ) ≤

i,j=1

N ZZ
X
Ei ×Ej

i,j=1

K(xi , xj ) − K(x, y) |f (x)| |f (y)| dσ(x) dσ(y)

≤ ε ∥f ∥2L1 (σ) .
Choosing ε < |Q(f dσ)|/∥f ∥2L1 (σ) gives

i,j=1 wi wj K(xi , xj ) < 0, i.e., a finite violation of (1).

PN

(α,β)

Lemma 2.2 (Logarithmic Subordination Limit). If p∗ (KPn , dBW ) > 0, then Ik
(− log(1 −
√
√
(α,β)
n
t)) ≥ 0 for every integer k ≥ 1. Similarly, if p∗ (KP , dFS ) > 0, then Ik
(− log arccos( t)) ≥ 0
for every k ≥ 1.
0
Proof. Suppose (KPn , dpBW
) is of negative type for some p0 > 0. By Schoenberg subordination [16],
(α,β)
p
n
(KP , dBW ) is of negative type for all p ∈ (0, min(1, p0 )). Since Ik
(1) = 0 for all k ≥ 1,
Proposition 2.1 implies

(α,β)

Ik


1 − dBW (t)p
p


=

1 (α,β)
I
(−dpBW ) ≥ 0
p k

√
For every u ∈ (0, 2] and p ∈ (0, 1), the elementary inequality

(∀ k ≥ 1).

√
≤ | log u| + 2 provides an
√
integrable dominating function in L1 ([0, 1], (1 − t)α tβ dt) (because log(1 − t) is logarithmically
√
(t)p
integrable at t = 1). Since limp→0+ 1−dBW
= − log dBW (t) = − 12 log 2 − 12 log(1 − t) pointwise
p
√
(α,β)
(α,β)
on [0, 1), the Dominated Convergence Theorem and Ik
(1) = 0 yield Ik
(− log(1 − t)) =
√
(α,β)
2 limp→0+ Ik
((1 − dpBW )/p) ≥ 0. The identical argument applies to dFS (t) = arccos( t) ∈
(0, π2 ].
1−up
p

We next record the exact Rodrigues–Gamma integrals for pure algebraic endpoint singularities.
Lemma 2.3 (Exact Rodrigues–Beta Endpoint Integrals). Let α, β > −1 and k ∈ Z≥1 .
(a) For every δ > 0 with δ ∈
/ Z≥1 ,
(α,β)

Ik

Γ(k − δ)
B(β + k + 1, α + δ + 1)
−Γ(−δ) k!

Γ(α + δ + 1) −(α+2δ+2)
=
k
1 + O(k −1 )
−Γ(−δ)

−(1 − t)δ =


(k → ∞).

(15)

(b) For every γ > 0 with γ ∈
/ Z≥1 ,
(α,β)

Ik

Γ(γ + 1)
B(β + γ + 1, α + k + 1)
Γ(γ + 1 − k) k!

Γ(γ + 1)Γ(β + γ + 1) sin(πγ) −(β+2γ+2)
= (−1)k+1
k
1 + O(k −1 )
π

tγ =


(k → ∞).
(16)

Proof. Substitute (13) into (14) and integrate by parts k times. For (a), the m-th derivative of
Γ(δ+1)
−(1 − t)δ is (−1)m+1 Γ(δ+1−m)
(1 − t)δ−m ; for m ≤ k − 1, the boundary term (1 − t)α+δ+k−m tβ+k

8


vanishes at both t = 0 (since β + k > 0) and t = 1 (since α + δ + k − m > α + δ + 1 > 0). After k
integrations by parts, the (−1)k factors cancel and we obtain
Z
(−1)k+1 Γ(δ + 1) 1
(α,β)
δ
(1 − t)α+δ tβ+k dt.
Ik
−(1 − t) =
k! Γ(δ + 1 − k) 0

Euler’s reflection identity Γ(δ + 1)/Γ(δ + 1 − k) = (−1)k Γ(k − δ)/Γ(−δ) yields the exact formula
in (15), where Γ(−δ) is finite and nonzero for every δ ∈ (0, ∞) \ Z≥1 (and satisfies −Γ(−δ) > 0
Γ(β+k+1)
on (0, 1)). Stirling’s ratio Γ(k + a)/Γ(k + b) = k a−b (1 + O(k −1 )) gives Γ(k−δ)
k!
Γ(α+β+δ+k+2) =
k −(α+2δ+2) (1 + O(k −1 )).
Γ(γ+1)
For (b), the m-th derivative of tγ is Γ(γ+1−m)
tγ−m , and again all boundary terms vanish at
t = 0, 1 since β + γ + k − m > 0 and α + k > 0. Integrating by parts k times produces a factor
(−1)k that cancels (−1)k in (13), yielding the exact formula in (16). Applying Euler’s reflection
1
identity Γ(γ+1−k)
= sin(π(γ+1−k))
Γ(k − γ) = (−1)k+1 sin(πγ)
Γ(k − γ) and Stirling’s formula gives
π
π
the asymptotic expression in (16).

3

Full Mixed Qubit Bloch Ball D2 ,→ S+3 and Hilbert-Sphere
Positivity

We now prove Theorem 1.2(a)–(b), showing that the Bures–Wasserstein metric on the entire mixed
3
qubit Bloch ball D2 is of negative type by lifting D2 isometrically onto the upper hemisphere S+
∞
and proving negative type of 2 sin(θ/4) on the infinite-dimensional Hilbert sphere S .
Proof of Theorem 1.2(a). Every qubit density matrix ρ ∈ D2 is uniquely written in Bloch coordi3
nates r ∈ B = {r ∈ R3 : ∥r∥2 ≤ 1} as ρ(r) = 12 (I + r · σ), where σ = (σx , σy , σz ) are the Pauli
matrices. For any two 2 × 2 positive semidefinite matrices of trace 1, the well-known closed-form
qubit fidelity identity [4] states
F (ρ1 , ρ2 ) = tr(ρ1 ρ2 ) + 2 det ρ1 det ρ2 .
p

Since tr(ρ(r1 )ρ(r2 )) = 1+r21 ·r2 and det ρ(ri ) =
3 ⊂ R4 gives ∥u(r )∥ = 1 and
(ri , si ) ∈ S+
i 2

1−∥ri ∥22
, setting si :=
4

q

1 − ∥ri ∥22 ≥ 0 and u(ri ) :=

s1 s2
1 + u(r1 ) · u(r2 )
θ
1 + r1 · r2
F ρ(r1 ), ρ(r2 ) =
+2·
·
=
= cos2
,
2
2 2
2
2
 


where
θ := arccos(u(r1 ) · u(r2 )) ∈ [0, π] is the geodesic angle on S 3 . Since θ/2 ∈ [0, π/2],
√
F = cos(θ/2) ≥ 0, and therefore
dBW ρ(r1 ), ρ(r2 ) =


q

2 − 2 cos(θ/2) = 2 sin

θ
.
4

 

Proof of Theorem 1.2(b): Cauchy branch-cut proof on S ∞ . By Schoenberg’s Hilbert-sphere characterization [17, Theorem 2], a continuous function f (cos θ) is conditionally positive definite on
P
k
S m for all m ≥ 1 (equivalently, on S ∞ ) if and only if f (x) = a0 + ∞
k=1 ak x on [−1, 1] with
ak ≥ 0 for every k ≥ 1. Consider
q

f (z) := − 2 −

√

2 + 2z,

which coincides with −2 sin(θ/4) for z = cos θ ∈ [−1, 1]. Taking
principal square roots, f is

holomorphic on the doubly slit plane Ω := C \ (−∞, −1] ∪ [1, ∞) and satisfies |f (z)| = O(|z|1/4 )
as |z| → ∞, with continuous boundary values at z = ±1.
9


f (z)
1
For any integer k ≥ 1, apply Cauchy’s integral formula ak = 2πi
|z|=r z k+1 dz (0 < r < 1) and
deform the contour outward to a large circle |z| = R → ∞ wrapping tightly around the two branch
cuts [1, ∞) and (−∞, −1]. Since |f (z)/z k+1 | = O(R1/4−k−1 ), the contribution of the outer circle
is O(R1/4−k ) → 0 for every k ≥ 1, and the small circles around z = ±1 vanish by boundedness of
f . Because f (z̄) = f (z) on Ω, the jump across each cut is f (x + i0) − f (x − i0) = 2i Im f (x + i0).
Taking into account the orientation along the top and bottom of each cut, we obtain

H

ak =

1
π

Z ∞
1

Im f (t + i0)
(−1)k
dt
−
tk+1
π

Z ∞
1

Im f (−t + i0)
dt.
tk+1

(17)

We now evaluate both imaginary boundary values explicitly for t > 1:
p
√
√
cut
(z
=
t
+
i0,
t
>
1):
Here
2 + 2(t + i0) = 2t + 2 + i0 with 2t + 2 > 2, so
• Positive
p
√
2 − 2 + 2(t + i0)
−( 2t + 2 − 2) − i0 lies just below the negative real axis. Its principal
q=
√
square root is −i
2t + 2 − 2, and hence
Im f (t + i0) = +

q√

2t + 2 − 2 > 0.

• Negative cut (z = −t + i0, t > 1): Here 2 + 2(−t +√i0) = −(2t − 2) + i0plies just above the
negative
√ real axis, so its principal square root is +i 2t − 2, giving 2 − 2 + 2(−t + i0) =
2 − i 2t − 2 in the fourth quadrant.
p root as u − iv
√ (u, v > 0),
√ Writing its principal square
we have u2 − v 2 = 2 and 2uv = 2t − 2, whence u2 + v 2 = 4 + (2t − 2) = 2t + 2 and
therefore
s√
2t + 2 − 2
1
Im f (−t + i0) = v =
= √ Im f (t + i0).
2
2
Substituting this exact pointwise ratio Im f (−t + i0) = √12 Im f (t + i0) into (17) yields (6):
q√
√ Z
2t + 2 − 2
1 − (−1)k / 2 ∞
dt > 0
ak =
π
tk+1
1

(∀ k ≥ 1).

(Note
q√ that the integrand is strictly positive on (1, ∞) and integrable for all k ≥ 1 since
2t + 2 − 2 ∼ (2t)1/4 .) By Schoenberg’s theorem, (S ∞ , 2 sin(θ/4))—and hence every sphere
3 , 2 sin(θ/4))—is of negative type.
S m , every KP1 , and (D2 , dBW ) ,→ (S+
Proposition 3.1 (Explicit S 3 Gegenbauer Spectrum). On S 3 , the orthonormal zonal spherical
harmonics are the Chebyshev polynomials of the second kind Uk (cos θ) = sin((k + 1)θ)/ sin θ with
respect to the S 3 invariant measure π2 sin2 θ dθ. The Gegenbauer coefficients of −2 sin(θ/4) are
given explicitly by (7).
Proof. Using sin((k + 1)θ) sin θ = 12 cos(kθ) − cos((k + 2)θ) , we compute for every integer m ≥ 1:


Z π
0


i
θ
1 πh
sin
cos(mθ) dθ =
sin (m + 14 )θ + sin ( 14 − m)θ dθ
4
2 0
!
√ 
m/ 2
√

−4
1
−
(−1)
1
1
1
= 1 − (−1)m / 2
+ 1
=
,
2
16m2 − 1
m + 14
4 −m
 

Z

√
where we used cos((m ± 14 )π) = (−1)m / 2. Since (−1)k+2 = (−1)k , subtracting m = k + 2 from
m = k and multiplying by π2 · (−2) · 21 = − π2 gives
√ 
√ 

8 1 − (−1)k / 2
512 (k + 1) 1 − (−1)k / 2
1
1
(S 3 )
 > 0.
ck
=
−
=
π
16k 2 − 1 16(k + 2)2 − 1
π (16k 2 − 1) 16(k + 2)2 − 1

10


4

Universal Cut-Locus Branch-Point Obstruction

We now give a completely elementary real-variable proof of Theorem 1.3 using M -fold Rodrigues
integration by parts (avoiding complex Darboux contours or cutoff functions), and deduce the
upper bound in Theorem 1.1 and the collapse p∗ (Dd , dBW ) = 0 for all d ≥ 3.
Proof of Theorem 1.3. With M > max(α + 2δ, β + 2γ) + 3 as hypothesized, set
S1 (t) :=

M
X

bj (1 − t)

δ+j

S0 (t) := −

,

M
X

ar tγ+r ,

R(t) := F (t) − S1 (t) − S0 (t).

r=0

j=0

Observe the crucial cross-endpoint smoothness property:
• Each term (1 − t)δ+j in S1 is real-analytic in a neighborhood of t = 0, so subtracting S1 alters
only the polynomial Taylor jet of F at t = 0 and introduces no tγ+r branch point at t = 0.
• Each term tγ+r in S0 is real-analytic in a neighborhood of t = 1, so subtracting S0 alters only
the polynomial Taylor jet of F at t = 1 and introduces no (1 − t)δ+j singularity at t = 1.
By hypotheses (8)–(9), all non-integer singular terms up to order M cancel at both endpoints, so
R ∈ C M ([0, 1]).
(α,β)
For every k > M , the linearity of Ik
gives
(α,β)

Ik

(α,β)

(−F ) = Ik

(α,β)

(−S1 ) + Ik

(α,β)

(−S0 ) − Ik

(R).

By Lemma 2.3(a) applied to each term of −S1 (noting that if δ ∈ Z≥1 , S1 is a polynomial of
(α,β)
degree ≤ δ + M , so Ik
(−S1 ) = 0 identically for k > δ + M ), we obtain for δ ∈
/ Z≥1 :
(α,β)

Ik

(−S1 ) =


b0 Γ(α + δ + 1) −(α+2δ+2)
1 + O(k −1 ) ,
k
−Γ(−δ)

since each higher term j ≥ 1 decays as O(k −(α+2δ+2j+2) ). Similarly, by Lemma 2.3(b) applied to
P
γ+r ,
−S0 = M
r=0 ar t
(α,β)

Ik


a0 Γ(γ + 1)Γ(β + γ + 1) sin(πγ) −(β+2γ+2)
k
1 + O(k −1 ) .
π

(−S0 ) = (−1)k+1
(α,β)

It remains to bound Ik
(4.10.1)]
(α,β)

(1 − t)α tβ Pk

(R) for k > M . Using the M -step Jacobi Rodrigues identity [19,
i
(−1)M (k − M )! dM h
α+M β+M (α+M,β+M )
(1
−
t)
t
P
(2t
−
1)
,
k−M
k!
dtM

(2t − 1) =

we integrate by parts M times. Every intermediate boundary term vanishes at t = 0 and t = 1
because α + M − m > 0 and β + M − m > 0 for all 0 ≤ m ≤ M − 1. Hence
(α,β)

Ik

(R) =

(k − M )!
k!

Z 1
0

(α+M,β+M )

R(M ) (t) (1 − t)α+M tβ+M Pk−M

(2t − 1) dt.

Applying Cauchy–Schwarz in L2 ([0, 1], (1 − t)α+M tβ+M dt) and using the exact Jacobi squared
norm on [0, 1] (obtained from [19, (4.3.3)] via x = 2t − 1, where the factor 2A+B+1 cancels
identically),
Z 1
0

2

(A,B)
(1 − t)A tB Pm
(2t − 1)

dt =

Γ(m + A + 1)Γ(m + B + 1)
= O(m−1 ),
(2m + A + B + 1) m! Γ(m + A + B + 1)

11


we conclude that
(α,β)

Ik

(R) ≤

q

(k − M )!
∥R(M ) ∥∞ B(α + M + 1, β + M + 1) · O(k −1/2 ) = O k −M −1/2 .
k!

Because M > max(α + 2δ, β + 2γ) + 3, we have M + 12 > max(α + 2δ + 2, β + 2γ + 2), so the
remainder O(k −M −1/2 ) is strictly smaller than both leading terms in (10) for every δ ∈ (0, ∞)\Z≥1
and γ ∈ (0, 1).
sin(πγ)
Finally, since a0 > 0 and γ ∈ (0, 1), the coefficient a0 Γ(γ+1)Γ(β+γ+1)
is strictly positive.
π
When 2δ+α > 2γ+β (or when δ ∈ Z≥1 ), the alternating term dominates for large k; taking k = 2m
(α,β)
even makes (−1)2m+1 = −1, so I2m (−F ) < 0 for all sufficiently large m. By Proposition 2.1, F
is not of negative type on KPn .
Corollary 4.1 (Sharp Upper Bound in Theorem 1.1 and Collapse on Dd , d ≥ 3). For every
compact rank-1 symmetric space KPn ,
p∗ (KPn , dBW ) ≤ max(0, 1 − ∆),

p∗ (KPn , dFS ) ≤ max(0, 1 − ∆).

In particular, p∗ (D2 , dBW ) ≤ p∗ (CP1 , dBW ) ≤ 1, and p∗ (Dd , dBW ) = p∗ (CPd−1 , dBW ) = 0 for all
d ≥ 3.
Proof. By Schoenberg subordination, if p∗ > max(0, 1−∆) then there exists p ∈ (max(0, 1−∆), 2)
with p ̸= 2 such that dp is of negative type on KPn .
√
√
• For F (t) = dBW (t)p = (2 − 2 t)p/2 : near t = 1, writing 2 − 2 t = (1 − t) 1+2√t shows
F (t) = (1 − t)p/2 g1 (t) with g1 (t) = ( 1+2√t )p/2 real-analytic on (0, 2) and g1 (1) = 1, giving (8)
p/2
p/2 is real-analytic
with δ = p/2 ∈ (0, 1) and b0 = 1. Near t = 0, the map
√ u 7→ 2 (1 − u)
on (−1, 1), so its convergent Taylor series in u = t splits into even powers u2m = tm
(real-analytic in t on [0, 1)) and odd powers u2r+1 = tr+1/2 , yielding (9) with γ = 12 , a0 =
P
P
s
M +3/2 ψ (t) where
2p/2−1 p > 0, and remainder r>M cr tr+1/2 = tM +3/2 ∞
0
s=0 cM +1+s t = t
P∞
s
M
+3/2
ψ0 (t) = s=0 cM +1+s t is real-analytic in t on [0, 1), hence t
ψ0 (t) ∈ C M +1 ([0, 1)).
√
√
√
√
√
√ 1−t) is
• For F (t) = dFS (t)p = arccos( t)p : near t = 1, arccos( t) = 1 − t arcsin(
1−t
1−t
times a real-analytic function of 1 − t on (−1, 1) with value 1 at t = 1, giving (8) with
δ = p/2 ∈ (0, 1) and b0 = 1. Near t = 0, the map u 7→ ( π2 − arcsin u)p is real-analytic
on (−1, 1) (since π2 − arcsin u > 0 on (−1, 1)). Splitting its convergent power series in
√
u = t into even powers tm (real-analytic in t) and odd powers tr+1/2 gives (9) with γ = 12 ,
d π
a0 = − du
( 2 − arcsin u)p

u=0

= p( π2 )p−1 > 0, and remainder tM +3/2 ψ̃0 (t) ∈ C M +1 ([0, 1)) with

ψ̃0 real-analytic in t on [0, 1).
Because subtracting the finite singular sums S1 (real-analytic near t = 0) and S0 (real-analytic near
t = 1) preserves the C M regularity at the opposite endpoint, R = F − S1 − S0 ∈ C M ([0, 1]) holds
rigorously in both cases. In both cases 2δ+α > 2γ+β ⇐⇒ p > 1−(α−β) = 1−∆, so Theorem 1.3
gives a contradiction. Since CPd−1 ,→ Dd isometrically for every d ≥ 2, we obtain p∗ (D2 , dBW ) ≤
p∗ (CP1 , dBW ) ≤ 1 (matching Theorem 1.2(b)) and p∗ (Dd , dBW ) ≤ p∗ (CPd−1 , dBW ) = 0 for all
d ≥ 3 (where ∆ = d − 2 ≥ 1).

5

Exact Critical Attainment on RP2 at p = 12

On RP2 = S 2 /{±1}, we have κ = 1, n = 2, α = 0, β = − 12 , and ∆ = 12 . Corollary 4.1 yields
p∗ (RP2 , dBW ), p∗ (RP2 , dFS ) ≤ 12 . To complete Theorem 1.1, we prove that both metrics achieve
negative type at the critical exponent p = 12 , with an explicit positive margin valid for every k ≥ 1
without case splitting.
12


Even Legendre Reduction and Exact T1 + T0 Splitting

5.1

Substituting t = u2 (u ∈ [0, 1], dt = 2u du) and using the quadratic Jacobi–Legendre identity [19,
(0,−1/2)
(4.1.5)] Pk
(2u2 − 1) = P2k (u) (normalized so both equal 1 at u = 1), every zonal integral
2
on RP reduces to an even Legendre integral on [0, 1]:
(0,−1/2)
Ik
(−F )

= 2

Z 1
0

−F (u2 ) P2k (u) du.


(18)

For dBW (u2 )1/2 = (2 − 2u)1/4 = 21/4 (1 − u)1/4 , let δ := 14 . Because P2k is an even polynomial,
splitting [−1, 1] = [−1, 0] ∪ [0, 1] and substituting v = −u on [−1, 0] yields
1
1
(0,−1/2)
1/2 
(1 − u)1/4 P2k (u) du = T1 (k) + T0 (k),
I
−d
=
−
BW
2 · 21/4 k
0

Z

where
T1 (k) := −

Z 1
−1

(1 − u)1/4 P2k (u) du,

T0 (k) :=

Z 1
0

(19)

(1 + v)1/4 P2k (v) dv.

Lemma 5.1 (Exact Closed Form for T1 (k) and Two-Step IBP Bound for T0 (k)). For every
5
integer k ≥ 1, setting δ = 14 , mk := 2k(2k + 1) ≥ 6, D1 (k) := mk − δ(δ + 1) = mk − 16
, and
3
D2 (k) := mk − (δ − 1)δ = mk + 16 , we have:
T1 (k) =

25/4 sin(π/4)  5 2 Γ(2k − 41 )
Γ 4
> 0,
π
Γ(2k + 94 )

1
3
T0 (k) ≤
1+
4D1 (k)
8D2 (k)


(20)

∥(1 + v)−7/4 ∥L2 [0,1]
9
√
.
P2k (0) +
64D1 (k)D2 (k)
4k + 1

(21)

2k

1
d
Proof. By Legendre’s Rodrigues formula P2k (u) = 22k (2k)!
(u2 − 1)2k , integrating by parts 2k
du2k
times on [−1, 1] and substituting 1 − u = 2(1 − s) gives

−

Z 1
−1

(1 − u)δ P2k (u) du = −

2δ+1 Γ(δ + 1)2
2δ+1 sin(πδ) Γ(δ + 1)2 Γ(2k − δ)
=
,
Γ(δ + 1 − 2k)Γ(δ + 2k + 2)
π
Γ(2k + δ + 2)

which at δ = 14 is (20).
R
For T0 (k), let Rk (η) := 01 (1 + v)η P2k (v) dv for any η ∈ R. Using the Legendre differential
′ (v))′ = −m P (v) together with P ′ (0) = 0 and (1 − v 2 )|
equation ((1 − v 2 )P2k
v=1 = 0, two
k 2k
2k
integrations by parts yield
mk Rk (η) = −

Z 1
0

′

′
(1 + v)η (1 − v 2 )P2k
(v) dv = η

= −ηP2k (0) − η

Z 1
0

Z 1
0

′
(1 + v)η (1 − v)P2k
(v) dv

η(1 + v)η−1 (1 − v) − (1 + v)η P2k (v) dv


= −ηP2k (0) + η(η + 1)Rk (η) − 2η 2 Rk (η − 1),
where we wrote (1 − v) = 2 − (1 + v) in the last line. Thus
mk − η(η + 1) Rk (η) = −ηP2k (0) − 2η 2 Rk (η − 1).


Applying this identity first at η = δ = 14 and then at η = δ − 1 = − 34 gives the exact representation
3
9
7
− 1 P2k (0)
1
4 P2k (0) − 8 Rk (− 4 )
T0 (k) = 4
−
D1 (k)
8D1 (k)
D2 (k)


1
3
9
=−
1+
P2k (0) +
Rk − 74 .
4D1 (k)
8D2 (k)
64D1 (k)D2 (k)

!

Taking absolute values and applying the triangle inequality together
with Cauchy–Schwarz
√
7
−7/4
−7/4
|Rk (− 4 )| ≤ ∥(1 + v)
∥L2 [0,1] ∥P2k ∥L2 [0,1] = ∥(1 + v)
∥L2 [0,1] / 4k + 1 establishes (21).
13


5.2

1/2

1/2

All-k ≥ 1 Step-Ratio Monotonicity and Proof for dBW and dFS

Define the two positive dimensionless ratios
T1 (k)
,
|P2k (0)|/mk

ρ(k) :=

√
τ (k) := T1 (k) 4k + 1 mk

(k ≥ 1),

Γ(k+1/2)
√
where |P2k (0)| = (2k−1)!!
.
(2k)!! =
π k!

Lemma 5.2 (Strict Monotonicity of ρ(k) and τ (k) for All k ≥ 1). Both ρ(k) and τ (k) are strictly
decreasing on Z≥1 toward their exact limits
21/4 Γ( 54 )2
551
√
>
,
π
1000

ρ(∞) =

25/4 Γ( 54 )2
621
>
.
π
1000

τ (∞) =

621 √ 1
551 |P2k (0)|
and T1 (k) > 1000
for every k ≥ 1.
Consequently, T1 (k) > 1000
mk
4k+1 m
k

Proof. From (20), the step ratios rT1 (k) := T1T(k+1)
, rP0 (k) :=
1 (k)
√
√ 4k+1 mk are purely rational functions of k:
4k+5 mk+1

rT1 (k) =
rCS (k) =
2

(8k − 1)(8k + 3)
,
(8k + 9)(8k + 13)

rP0 (k) =

(4k + 1) 2k(2k + 1)

|P2k+2 (0)|/mk+1
|P2k (0)|/mk , and rCS (k) :=

2k(2k + 1)2
,
(2k + 2)2 (2k + 3)

2

(4k + 5) (2k + 2)(2k + 3)

2 .

Direct polynomial subtraction yields, for every k ≥ 1,
46k 2 + 69k + 18
< 0,
2(k + 1)2 (2k + 3)(8k + 9)(8k + 13)
19456k 6 + 87552k 5 + 145904k 4 + 109392k 3 + 34560k 2 + 2646k − 405
rT1 (k)2 − rCS (k)2 = −
< 0,
(k + 1)2 (2k + 3)2 (4k + 5)(8k + 9)2 (8k + 13)2
rT1 (k) − rP0 (k) = −

where the second numerator equals 399,105 > 0 at k = 1 and has strictly positive coefficients
when expanded in m = k − 1 ≥ 0 (proved in Lean 4.36.0 in module RP2Monotonicity). Hence
3/4
2
ρ(k) > ρ(∞) and τ (k) > τ (∞) for all k ≥ 1. Stirling’s formula gives T1 (k) ∼ 2 Γ(5/4)
(2k)−5/2 ,
π
q
√
|P2k (0)|/mk ∼ π2 (2k)−5/2 , and ( 4k + 1 mk )−1 ∼ √12 (2k)−5/2 , yielding the stated limits ρ(∞) =
551
621
0.55121969 . . . > 1000
and τ (∞) = 0.62198482 . . . > 1000
.

Theorem 5.3 (Exact Critical Attainment on RP2 ). For every integer k ≥ 1,
53,654,417
· 25/4 T1 (k) > 0,
114,171,057
37,456,868
(0,−1/2)
1/2 
Ik
−dFS >
· 25/4 T1 (k) > 0.
342,513,171
(0,−1/2)

Ik

1/2 

−dBW

>

Hence p∗ (RP2 , dBW ) = p∗ (RP2 , dFS ) = 12 , attained in both cases.
3
99
5
≥ 91
Proof. For every k ≥ 1, mk ≥ 6 implies D1 (k) = mk − 16
96 mk and D2 (k) = mk + 16 ≥ 16 .

Substituting these into (21) together with the exact value ∥(1 + v)−7/4 ∥L2 [0,1] =
58
0.573837 . . . < 100
gives
T0 (k) ≤

40 |P2k (0)|
348
1
√
+
,
143 mk
25,025 4k + 1 mk
14

q

2
−5/2 ) =
5 (1 − 2


3/8
40
9 96 16 58
348
where 14 · 96
91 1 + 99/16 = 143 and 64 · 91 · 99 · 100 = 25,025 . Dividing T1 (k) + T0 (k) ≥ T1 (k) − |T0 (k)|
by T1 (k) and applying Lemma 5.2 yields


T1 (k) + T0 (k)
40/143
348/25,025
53,654,417
> 1−
−
=
> 0.4699
T1 (k)
551/1000
621/1000
114,171,057

(∀ k ≥ 1),

1/2

proving the dBW inequality.
1/2
(0,−1/2)
1/2
For dFS , set h(u) := arccos(u)1/2 − (2 − 2u)1/4 on [0, 1], so that Ik
(−dFS ) equals
R
√
(0,−1/2)
1/2
Ik
(−dBW )−2 01 h(u)P2k (u) du. In the angle variable u = cos φ (φ ∈ [0, π2 ]), h(cos φ) = φ−
p
1 5/2
2 sin(φ/2) = 48
φ + O(φ9/2 ) as φ → 0+ . Thus (1 − u2 )h′ (u) = − sin φ hφ (φ) = O(φ5/2 ) → 0
d
−
as u → 1 , and the spherical Laplacian (Lh)(u) := du
((1 − u2 )h′ (u)) = hφφ (φ) + cot φ hφ (φ) =
√
25
5/2 ) is continuous on [0, 1]. Integrating by parts twice via ((1 − u2 )P ′ )′ = −m P
k 2k
2k
192 φ + O(φ
′
and P2k (0) = 0 gives
h′ (0)P2k (0) + 01 (Lh)(u)P2k (u) du
−
h(u)P2k (u) du =
mk
0
√
′
|h (0)| |P2k (0)| + ∥Lh∥L2 [0,1] / 4k + 1
≥−
.
mk
Z 1

R

1/4

Here |h′ (0)| = √12π − 2 4

86
= 0.1016405 . . ., so |h′ (0)|/21/4 = 0.0854691 . . . < 1000
. We now

bound ∥Lh∥L2 [0,1] purely analytically. Setting x = φ/2 ∈ (0, π4 ], s := sinx x = 1 − x2 us , and
c := cos x = 1 − x2 uc , algebraic simplification eliminates all 0/0 singularities near φ = 0:
1+s+s2

−uc (1 + c) + us 1+s3/2
(Lh)(φ)
=
+
√
φ
16s3/2

√

us

s
φ cos φ uc − 1+√s
√
+
·
.
8
sin φ
8 s
√

2

62
9
On x ∈ (0, π4 ] we have the elementary inequalities x2 ≤ π16 < 100
, s ∈ [ 2 π 2 , 1] ⊂ [ 10
, 1] (hence
√
94
85
1
7
, 1],
s ≥ 100 since 942 · 10 < 9 · 1002 , and s3/2 ≥ 100 since 852 · 1000 < 93 · 1002 ), c ∈ [ √2 , 1] ⊂ [ 10
φ cos φ
′
0 ≤ sin φ ≤ 1 (since (sin φ − φ cos φ) = φ sin φ ≥ 0), and the alternating-series bounds
2

2

x
16 1
474 1
us ∈ [ 16 − 120
, 61 ] ⊂ [ 100
, 6 ] and uc ∈ [ 12 − x24 , 12 ] ⊂ [ 1000
, 2 ]. Substituting these directly into the
three terms gives:
2

2.71 1
3
474
80
1+s+s
16
21 28
· 17
• −uc (1 + c) ∈ [−1, − 1000
10 ] ⊂ [−1, − 100 ] and us 1+s3/2 ∈ [ 100 · 2 , 6 · 1.85 ] ⊂ [ 100 , 100 ], so
79
13
, − 400
];
the first term lies in [− 1360
94 1
• the second term lies in [ 800
, 8 ];
42/100
42
21
s
• 0 ≤ uc − 1+u√
≤ 12 − 16/100
= 100
, so the third term lies in [0, 8·94/100
] = [0, 376
].
2
s

Summing these three bounds yields the uniform pointwise analytic enclosure
101 √
13
1
21 √
2789 √
3 √
0<
φ ≤ (Lh)(φ) ≤ −
+ +
φ=
φ<
φ
1700
400 8 376
18800
20


R π/2

π/2

for all φ ∈ [0, π2 ]. Since 0 φ sin φ dφ = [−φ cos φ + sin φ]0 = 1, we obtain immediately
3
4
12
1/4 < 150 <
∥Lh∥L2 [0,1] < 20
. Using 21/4 > 1189
1000 (since 1189 < 2 · 10 ), this gives ∥Lh∥L2 [0,1] /2
1189
127
.
Combining
this
with
Lemma
5.2
yields,
for
every
k
≥
1,
1000
(0,−1/2)

Ik

1/2

(−dFS )
53,654,417
86/1000
127/1000
37,456,868
>
−
−
=
> 0.1093.
5/4
114,171,057 551/1000 621/1000
342,513,171
2 T1 (k)

(Independent 45-digit interval integration over 1,000 subintervals sharpens ∥Lh∥L2 [0,1] ≤ 0.10420
19,288,085
and raises the lower margin to 114,171,057
> 0.1689, though the purely analytic bound above
already suffices without computer assistance.)
15


(a) Exact Positive S 3 Spectrum for Mixed Qubits D2 ↪ S +3
Rescaled coefficient k 5=2 Ik(0; ¡ 1=2) (¡d 1=2 )

10−2

3

Exact coefficient ck(S ) (¡2sin(µ=4))

10−1

10−3
10−4
10−5
100

(b) Certified All-k ¸ 1 Positivity on ℝℙ 2 at p = 12

p
Odd k: factor 1 + 1= 2 ¼ 1:707
p
Even k: factor 1 ¡ 1= 2 ¼ 0:293 > 0
Asymptotic scaling / k ¡3

1=2
even modes (exact)
ℝℙ 2 dBW

0.12

Certified lower bound (+47:0% margin)
ℝℙ 2 dFS1=2 even modes (exact)
Analytic lower bound (+10:9% margin)

0.10
0.08
0.06
0.04
0.02
0.00
5

101

S 3 Gegenbauer harmonic degree k

10

15

20

Even zonal harmonic degree k on ℝℙ 2

25

(S 3 )

Figure 2: (a) Closed-form strictly positive S 3 Gegenbauer spectrum ck (−2 sin(θ/4)) certifying
√
3 , separated into odd-k (1 + 1/ 2) and
negative type on the full mixed qubit Bloch ball D2 ,→ S+
√
(0,−1/2)
even-k (1 − 1/ 2 > 0) branches. (b) Exact rescaled even zonal coefficients k 5/2 Ik
(−d1/2 )
2
on RP together with the purely analytic all-k ≥ 1 lower bounds of Theorem 5.3 (+47.0% margin
1/2
1/2
for dBW and +10.9% analytic margin for dFS ; interval arithmetic sharpens the latter to +16.9%).

6

Exact Logarithmic Phase Transition at ∆ = 1

We now prove Theorem 1.4. Write the exact even–odd decomposition in
√
√
1
− log(1 − t) = − log(1 − t) + artanh( t).
2

√

t:
(22)

Lemma 6.1 (Universal Even–Odd Logarithmic Decomposition). For every α, β > −1 and k ≥ 1,
√
(α,β)
(α,β)
ck
:= Ik
(− log(1 − t)) = Ikeven + Ikodd , where
(α,β)

Ikeven (α, β) = Ik

(α,β)

Ikodd (α, β) = Ik


− 21 log(1 − t)

=

1
B(α + 1, β + k + 1) > 0,
2k

Z
√ 
1 1
(α+1,β+1)
artanh( t) =
(1 − t)α tβ+1/2 Pk−1
(2t − 1) dt.
2k 0

(23)
(24)

k

(k−1)!
d
1
Proof. For (23), note that dt
k (− 2 log(1 − t)) = 2(1−t)k ; integrating (13) by parts k times gives

Ikeven (α, β)

1
=
k!

Z 1
0

(k − 1)!
1
(1 − t)α+k tβ+k dt =
B(α + 1, β + k + 1).
k
2(1 − t)
2k

For (24), we apply the one-step Rodrigues identity

d
(α+1,β+1)
(α,β)
(1 − t)α+1 tβ+1 Pk−1
(2t − 1) = −k(1 − t)α tβ Pk
(2t − 1)
dt
√
d
1
and integrate by parts once against dt
artanh( t) = 2√t(1−t)
, whose boundary term vanishes at
t = 0, 1 since α + 1 > 0 and β + 1 > 0.

6.1

Critical Borderlines (∆ = 1): Exact Positivity on CP2 and RP3
(a+1,B)

To evaluate (24) in closed form, we expand Pm
Jacobi connection formula [1, (7.1.3)]
(a+1,B)
Pm
(x)

=

m
X

(a,B)

cm,j (a, B) Pj

(x),

cm,j (a, B) =

j=0

(a,B)

(x) in the basis {Pj

(x)}m
j=0 via the classical

(B + j + 1)m−j
(a+B+2j +1),
(a + B + j + 1)m−j+1
(25)

16


where (z)r = Γ(z + r)/Γ(z) is the Pochhammer symbol, together with the single-Beta Rodrigues
integral (Lemma 2.3(b) with γ = − 21 on weight (1 − t)a tb+1 ):
Z 1

Jj (a, b) :=

0

(a,b+1)

(1 − t)a tb+1/2 Pj

(2t − 1) dt = (−1)j


Γ(j + 12 ) 
√
B b + 32 , a + j + 1 .
π j!

(26)

Proof of Theorem 1.4(a). Set m = k − 1 and B = b + 1. On both critical borderlines (∆ =
a − b = 1), we have a = b + 1 = B, causing the m-dependence of cm,j (a, a) to factor out of the
sum completely:
(j+2)(2j+3)
• Qutrits CP2 (a = 1, b = 0, B = 1): Here cm,j (1, 1) = (m+2)(m+3)
and Jj (1, 0) =
4(j+1)
(−1)j (2j+1)(2j+3)(2j+5)
. Multiplying and canceling (2j + 3) gives
k−1
X
2
(j + 1)(j + 2)
(−1)j
.
k(k + 1)(k + 2) j=0
(2j + 1)(2j + 5)

Ikodd (1, 0) =

By the exact partial-fraction identity 4(j + 1)(j + 2) = (2j + 1)(2j + 5) + 3, we have
1
3
(j + 1)(j + 2)
= +
(2j + 1)(2j + 5)
4 16


1
1
−
.
2j + 1 2j + 5


Since (−1)j+2 = (−1)j , the alternating difference telescopes completely with step 2:
k−1
X

(−1)

j=0

Adding

j


1
1
−
2j + 1 2j + 5


2
= − (−1)k
3


1
1
−
2k + 1 2k + 3


=

2
2(−1)k
−
.
3 (2k + 1)(2k + 3)

1−(−1)k
j1
gives
j=0 (−1) 4 =
8

Pk−1

k−1
X


k(k + 2)



 2(2k + 1)(2k + 3) ,

k even,

3(k + 1)2
,
2(2k + 1)(2k + 3)

k odd.

(j + 1)(j + 2)
(−1)
=

(2j + 1)(2j + 5)

j=0

j



2
1
Multiplying by k(k+1)(k+2)
and adding Ikeven (1, 0) = 2k(k+1)(k+2)
yields (11), which is manifestly
strictly positive for every k ≥ 1.

• Real projective 3-space RP3 (a = 12 , b = − 12 , B = 12 ): Here we have cm,j ( 12 , 12 ) =
Γ(m+3/2)Γ(j+2)
1
1
j √Γ(j+1/2) . Multiplying and simplifying Γ(j+2) =
j!
Γ(m+3)Γ(j+3/2) (2j+2) and Jj ( 2 , − 2 ) = (−1)
π j!(j+3/2)
1
j + 1 and Γ(j+1/2)
Γ(j+3/2) = j+1/2 gives

Ikodd


1
1
2, −2


=

X
4 (2k − 1)!! k−1
(−1)j vj ,
2k k (k + 1)! j=0

vj :=

(j + 1)2
.
(2j + 1)(2j + 3)

Because (j +1)2 (2j +5)−(j +2)2 (2j +1) ≡ 1 > 0 for every j ≥ 0, we have vj > vj+1 > 0 strictly
P
j
for all j ≥ 0. Grouping consecutive pairs (v0 − v1 ) + (v2 − v3 ) + · · · shows k−1
j=0 (−1) vj > 0
(1/2,−1/2)

for every k ≥ 1, so ck

= Ikeven + Ikodd > 0 for all k ≥ 1.

Corollary 6.2 (Critical Divergence vs. Supercritical Lock-In of the First Negative Mode). For
any compact rank-1 symmetric space KPn with ∆ ≥ 1 and p > 0, let k0 (p) := min{k ≥ 1 :
(α,β)
Ik
(−dpBW ) < 0} (finite by Corollary 4.1).
(a) On the critical borderlines CP2 and RP3 (∆ = 1), limp→0+ k0 (p) = +∞.
17


(a) Even-Mode Spectrum of ¡log(1 ¡

p

t) on ℂℙ d ¡ 1

(b) Exact All-d ¸ 6 Collapse at Mode k = 2

ℂℙ limit + 34
2

t))

0.75

25

Mode k = 2 coefficient (£10¡3 )

Rescaled coefficient k 3 ck(d) (¡log(1 ¡

p

0.50
0.25

20

0.00

15

−0.25

83 < 0
c2(6) = ¡ 180;180
(Q(4) = 512
429 > 1)

10

313
c8(4) = ¡ 5;969;040

−0.50

5

ℂℙ 2 (d = 3, critical: all ck > 0)
ℂℙ 3 (d = 4, first neg at k0 = 8)
ℂℙ 4 (d = 5, first neg at k0 = 4)
ℂℙ 5 (d = 6, first neg at k0 = 2)

−0.75
−1.00

Diagonal part c2even (d) > 0
Cut-locus part c2odd (d) (zero at d = 4)
Total c2(d) < 0 for all d ¸ 6

30

2

4

6

0
8

10

12

Even zonal harmonic degree k

14

−5

16

3

4

5

6

7

8

9

10

Hilbert-space dimension d (ℂℙ d ¡ 1 ½ Dd )

11

12

√
(d)
Figure 3: (a) Even-mode spectrum k 3 ck (− log(1 − t)) on CPd−1 : critical CP2 (d = 3) remains
strictly positive for all k ≥ 1 (converging to + 34 ), whereas supercritical CP3 , CP4 , CP5 cross zero
(d)

at the exact rational modes k0 = 8, 4, 2. (b) Exact mode-2 decomposition c2 = ceven
(d) + codd
2
2 (d)
(d)
odd
across d = 3, . . . , 12, showing the exact zero of c2 at d = 4 and the permanent sign flip c2 < 0
for all d ≥ 6.
(b) On every supercritical space (∆ > 1), lim supp→0+ k0 (p) ≤ k0 , where k0 < ∞ is the exact finite
√
negative mode of − log(1 − t) from Theorem 1.4(b) (e.g., k0 = 8, 4, 2 on CP3 , CP4 , CPd−1
for d ≥ 6).
(α,β)

Proof. By the Dominated Convergence argument of Lemma 2.2, limp→0+ p2 Ik

(α,β)

(−dpBW ) = ck

(α,β)

for every fixed k ≥ 1. For (a), Theorem 1.4(a) gives ck
> 0 for all k ≥ 1; hence for any K ≥ 1
(α,β)
p
there exists pK > 0 such that Ik
(−dBW ) > 0 for all 1 ≤ k ≤ K whenever 0 < p < pK , proving
(α,β)
(α,β)
k0 (p) > K. For (b), since ck0 < 0, we have Ik0 (−dpBW ) < 0 for all sufficiently small p > 0, so
k0 (p) ≤ k0 .

6.2

Supercritical Finite-Mode Collapse (∆ > 1) and All-d ≥ 6 Proof
(d−2,0)

Proof of Theorem 1.4(b). First, evaluate c2
on CPd−1 (a = d−2 ≥ 0, b = 0) from Lemma 6.1.
(a+1,1)
1
By (23), ceven
(a) = 14 B(a + 1, 3) = 2(a+1)(a+2)(a+3)
. By (24), since P1
(2t − 1) = (a + 2)t −
2
2(1 − t),
1
codd
2 (a) =
4

Z 1
0

(1 − t)a t1/2 (a + 2)t − 2(1 − t) dt =


2−a
(a − 2) 2a a!
B a + 1, 32 = −
.
=
4(2a + 5)
2 (2a + 5)!!


i
1h
(a + 2)B a + 1, 52 − 2B a + 2, 32
4

Remarkably, codd
2 (a) vanishes identically at a = 2 (d = 4) and turns negative for a ≥ 3 (d ≥ 5).
For a ≥ 4 (d ≥ 6), the ratio of magnitudes is
Q(a) :=

(a − 2) 2a (a + 3)!
−codd
2 (a)
=
.
ceven
(a)
(2a + 5)!!
2
(4,0)

512
At the base case a = 4 (d = 6), Q(4) = 2·16·5040
135,135 = 429 > 1 (giving c2
every a ≥ 4,
Q(a + 1)
a − 1 2(a + 4)
=
·
> 1 · 1 = 1,
Q(a)
a − 2 2a + 7

18

83
= − 180,180
< 0). For


(d−2,0)

so by induction Q(a) > 1 and hence c2
< 0 for every d ≥ 6.
For every remaining supercritical space in Table 1, a ∈ Z≥0 and 2b + 1 ∈ Z≥0 , so substituting
(a,b)
t = u2 transforms the integrand (1 − u2 )a · 2u2b+1 Pk (2u2 − 1) into an exact rational polynomial
P
m
m qm u ∈ Q[u]. Term-by-term evaluation via the elementary rational identity
Z 1
0

− log(1 − u) um du =


∞
X

1
Hm+1
=
,
r(m
+
r
+
1)
m
+1
r=1

Hn :=

n
X
1
j=1

j

,

yields the exact rational obstructions listed in Theorem 1.4(b) and Table 1 (verified from first
principles in both verify_zero_float.py and the Lean 4.36.0 kernel). By Lemma 2.2, each
single negative rational value immediately proves p∗ (M, dBW ) = 0; isometric embeddings extend
this to all RPn (n ≥ 4), CPd−1 ⊂ Dd (d ≥ 4), and HPn (n ≥ 2).
Remark 6.3 (Numerical Observation for − log dFS ). High-precision
50-digit quadrature suggests
√
that the Fubini–Study logarithmic kernel − log arccos( t) exhibits the same transition at ∆ = 1:
all tested modes 1 ≤ k ≤ 12 are strictly positive on CP2 (d = 3), whereas on CP3 (d = 4) the sixth
(2,0)
mode is numerically negative, I6 (− log dFS ) ≈ −7.5484 × 10−5 < 0 (consistent with its larger
cut-locus slope π2 ≈ 0.6366 versus 12 for − log dBW ). We record this as a numerical observation;
our theorem proofs do not depend on it.

7

Formal Verification and Reproducible Artifacts

To guarantee zero arithmetic or sign errors across all algebraic identities, exact rational obstructions, and interval constants, we built a three-tier machine-verification artifact suite (public MIT
repository lluiseriksson/kp-snowflaking-collapse):
1. Zero-float exact-Q/Z verifier (verify_zero_float.py): Self-audited via Python’s ast
module for 0 float literals, 0 float() calls, and 0 numeric imports (AST=(0,0,0)). Evaluates
all 256 rational Bloch–S 3 fidelity pairs, 200 S 3 Gegenbauer partial-fraction modes, 24 CP2
closed-form modes, 20 RP3 Leibniz modes, all 7 supercritical exact rational obstructions
(d)
(plus positivity of every mode 1 ≤ k < k0 ), the c2 formula for d = 2, . . . , 15, and the exact
RP2 rational margins (Appendix A).
2. High-precision interval verifier (verify_intervals.py): Uses 45-digit mpmath.iv interval arithmetic across 1,000 cancellation-free subintervals of [0, π2 ] to independently crosscheck ρ(∞), τ (∞), |h′ (0)|, ∥Lh∥L2 [0,1] , cross-checks (7) and (6) to < 10−51 , and confirms
(2,0)

I6

(− log dFS ) < −7.5 × 10−5 on CP3 .

3. Standalone Init-only Lean 4.36.0 formalization: Contains 23 public audited theorems in lean/KPSnowflaking/ across five modules (RatExact, BlochQubit, CriticalCP2,
Supercritical, and RP2Monotonicity) with zero Mathlib dependencies, zero sorryAx,
and zero native_decide. Running AuditAxioms.lean confirms that all 15 universally
quantified algebraic, inductive, polynomial-monotonicity, and analytic-margin theorems
depend at most on [propext, Quot.sound] (zero Classical.choice), while the 8 exact rational kernel evaluations (cp3_mode8_exact, hp2_mode14_exact, op2_mode6_exact,
rp4_mode12_exact, and companions) depend only on the standard Lean core axioms
[propext, Classical.choice, Quot.sound] (Table 3).
Scope boundary: Analytic foundations (Bochner–Schoenberg–Gangolli, Cauchy contour deformation, Rodrigues M -fold integration by parts, Dominated Convergence) are proved classically
in Sections 2–6, while every exact algebraic identity, all-d ≥ 6 induction, all-k ≥ 1 step-ratio
monotonicity, and exact rational finite-mode obstruction is machine-checked inside Lean 4.36.0
and the zero-float Python suite.
19


8

Open Problems

√
Open Problem 8.1 (Negative Type of JSD on Mixed States Dd , d ≥ 3). Remark
1.8 shows
√
1+ t
that pure-state JSD escapes the cut-locus branch-point obstruction because h2 ( 2 ) is analytic
√
at t = 0. Does JSD [21, 18] remain of negative type (or satisfy the 4-point negative-type
inequality) on mixed states Dd for d ≥ 3?
Open Problem 8.2 (Higher-Rank Symmetric Spaces and Grassmannians). Extend the cut-locus
branch-point obstruction (Theorem 1.3) to compact symmetric spaces of rank r ≥ 2—such as
complex Grassmannians Gr(r, d) and unitary groups U (d)—where zonal spherical functions are
multivariable Heckman–Opdam Jacobi polynomials indexed by partitions λ.
Open Problem 8.3 (Minimal Finite-Point Witnesses of Collapse). For each supercritical space
(d ≥ 3 and p > 0), what is the smallest cardinality N∗ (d, p) of a finite subset {x1 , . . . , xN } ⊂ CPd−1
witnessing violation of (1) for dpBW ? As noted in Remark 1.9, explicit weighted spherical t-designs
should provide sharp upper bounds on N∗ (d, p).

A

Self-Contained Audit Tables for RP2 Rational Bounds and
Lean 4.36.0 Inventory

To make every rational step of Theorem 5.3 and every machine-checked statement auditable
directly from this manuscript, Table 2 records the exact step-by-step rational chain for RP2 , and
Table 3 lists all 23 public theorems verified in standalone Init-only Lean 4.36.0.
Table 2: Step-by-step exact rational audit chain for Theorem 5.3 (RP2 attainment at p = 12 for
all k ≥ 1). Every inequality is verified purely in exact integer arithmetic without floating-point
rounding.
Quantity

Exact rational bound / identity

Elementary verification

∥(1 + v)−7/4 ∥L2 [0,1]

p2

0.573837 . . . < 0.58
0.551219 . . ., 0.621984 . . .
Exact Q arithmetic

ρ(∞), τ (∞)
T0 (k) coefficients (k ≥ 1)
1/2

dBW margin (∀k ≥ 1)
9
s = sinx x ≥ 10
powers
√
(Lh)(φ)/ φ upper bound
21/4 and ∥Lh∥L2 /21/4
|h′ (0)|/21/4
1/2

dFS analytic margin (∀k ≥ 1)

58
(1 − 2−5/2 ) < 100
5
621
551
ρ(∞) > 1000 , τ (∞) > 1000
3/8
1 96
40
9 96 16 58
348
(1 + 99/16 ) = 143 , 64 91 99 100 = 25,025
4 91
40/143
348/25,025
53,654,417
45
1 − 551/1000 − 621/1000 = 114,171,057 > 100
√
94
85
3/2
s ≥ 100 , s
≥ 100
13
21
2789
3
− 400
+ 18 + 376
= 18800
< 20
3/20
127
21/4 > 1189
,
<
1000
1189/1000
1000
√
1/ 2π−21/4 /4
86
=
0.085469
.
.
. < 1000
21/4
53,654,417
37,456,868
86
10
− 551
− 127
= 342,513,171 > 100
114,171,057
621

53,654,417 · 100 > 45 · 114,171,057
942 · 10 < 9 · 1002 , 852 · 1000 < 93 · 1002
2789 · 20 = 55,780 < 56,400
11894 < 2 · 1012 , 3 · 106 < 127 · 20 · 1189
Direct evaluation
37,456,868 · 100 > 10 · 342,513,171

Table 3: Summary of the 23 public theorems formally verified in standalone Init-only Lean 4.36.0
(0 Mathlib, 0 sorryAx, 0 Lean.ofReduceBool).
Module

Count Theorems verified and axiom footprint

BlochQubit

5

CriticalCP2

6

Supercritical

8

RP2Monotonicity

4

Bloch–S 3 fidelity isometry, inner-product bounds, S 3 partial fraction &
denominator > 0 (propext, Quot.sound; sign > 0 axiom-free).
CP2 partial fraction, even↔odd telescoping steps, positivity, RP3 Leibniz
step (propext, Quot.sound); exact k = 1, . . . , 6 harmonic checks.
All-d ≥ 6 induction (propext, Quot.sound); exact rational
CP3 , CP4 , CP5 , HP2 , HP3 , OP2 , RP4 kernel checks (propext,
Classical.choice, Quot.sound).
1/2
All-k ≥ 1 ρ, τ polynomial monotonicity (propext, Quot.sound); dBW &
1/2
purely analytic dFS rational margins (axiom-free).

20


References
[1] R. Askey, Orthogonal Polynomials and Special Functions, CBMS-NSF Regional Conference Series in
Applied Mathematics, Vol. 21, SIAM, Philadelphia, 1975.
[2] P. Assouad, Plongements lipschitziens dans Rn , Bulletin de la Société Mathématique de France 111
(1983), 429–448.
[3] V. S. Barbosa and V. A. Menegatto, Strictly positive definite kernels on compact two-point homogeneous spaces, Mathematical Inequalities & Applications 19 (2016), no. 2, 743–756.
[4] I. Bengtsson and K. Życzkowski, Geometry of Quantum States: An Introduction to Quantum Entanglement, 2nd ed., Cambridge University Press, 2017.
[5] R. Bhatia, T. Jain, and Y. Lim, On the Bures–Wasserstein distance between positive definite matrices,
Expositiones Mathematicae 37 (2019), no. 2, 165–191.
[6] N. H. Bingham, Positive definite functions on spheres, Proceedings of the Cambridge Philosophical
Society 73 (1973), 145–156.
[7] J. Faraut and K. Harzallah, Distances hilbertiennes invariantes sur un espace homogène, Annales de
l’Institut Fourier 24 (1974), no. 3, 171–217.
[8] A. Feragen, F. Lauze, and S. Hauberg, Geodesic exponential kernels: When curvature and linearity
conflict, in Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR),
2015, pp. 3032–3042.
[9] R. Gangolli, Positive definite kernels on homogeneous spaces and certain stochastic processes related
to Lévy’s Brownian motion of several parameters, Annales de l’Institut Henri Poincaré (B) 3 (1967),
no. 2, 121–226.
[10] T. Gneiting, Strictly and non-strictly positive definite functions on spheres, Bernoulli 19 (2013),
no. 4, 1327–1349.
[11] S. Helgason, Differential Geometry, Lie Groups, and Symmetric Spaces, Academic Press, New York,
1978.
[12] M. Hübner, Explicit computation of the Bures distance for density matrices, Physics Letters A 163
(1992), no. 4, 239–242.
[13] J. Istas, Manifold indexed fractional fields, ESAIM: Probability and Statistics 16 (2012), 222–232.
[14] S. Jayasumana, R. Hartley, M. Salzmann, H. Li, and M. Harandi, Kernel methods on Riemannian manifolds with Gaussian RBF kernels, IEEE Transactions on Pattern Analysis and Machine
Intelligence 37 (2015), no. 12, 2464–2477.
[15] I. J. Schoenberg, On certain metric spaces arising from Euclidean spaces by a change of metric and
their imbedding in Hilbert space, Annals of Mathematics 38 (1937), no. 4, 787–793.
[16] I. J. Schoenberg, Metric spaces and positive definite functions, Transactions of the American Mathematical Society 44 (1938), no. 3, 522–536.
[17] I. J. Schoenberg, Positive definite functions on spheres, Duke Mathematical Journal 9 (1942), no. 1,
96–108.
[18] S. Sra, Metrics induced by Jensen–Shannon and related divergences on positive definite matrices,
Linear Algebra and its Applications 616 (2021), 125–138.
[19] G. Szegő, Orthogonal Polynomials, 4th ed., American Mathematical Society Colloquium Publications,
Vol. 23, AMS, Providence, RI, 1975.
[20] A. Uhlmann, The metric of Bures and the geometric phase, in Groups and Related Topics, Math.
Phys. Stud., Vol. 13, Kluwer, Dordrecht, 1992, pp. 267–274.
[21] D. Virosztek, The metric property of the quantum Jensen–Shannon divergence, Advances in Mathematics 380 (2021), 107595.

21
