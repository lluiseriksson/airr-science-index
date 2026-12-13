# Volume-Uniform Exponential Mixing Collapse, Non-Abelian Bianchi Dimensional Jump, and Weak-Coupling Large-N Decay for Multi-Plaquette d-Dimensional SU(N) Wilson Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1EK8XY3VEJ9J78K0/](https://airr.science/papers/ARR-2026-1EK8XY3VEJ9J78K0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1EK8XY3VEJ9J78K0/ARR-2026-1EK8XY3VEJ9J78K0-v1.pdf](https://airr.science/papers/ARR-2026-1EK8XY3VEJ9J78K0/ARR-2026-1EK8XY3VEJ9J78K0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1EK8XY3VEJ9J78K0` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Functional analysis, Differential geometry
- **Keywords:** lattice Yang-Mills, SU(N) gauge theory, Bianchi identity, center vortices, logarithmic Sobolev inequality, spectral gap, reflection positivity, Gross-Witten-Wadia, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.75/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261ek8xy3vej9j78k0.v1](https://n2t.net/ark:/77985/a1arr20261ek8xy3vej9j78k0.v1)

## How to Cite

> Lluis Eriksson (2026). Volume-Uniform Exponential Mixing Collapse, Non-Abelian Bianchi Dimensional Jump, and Weak-Coupling Large-N Decay for Multi-Plaquette d-Dimensional SU(N) Wilson Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-1EK8XY3VEJ9J78K0 (v1). https://airr.science/papers/ARR-2026-1EK8XY3VEJ9J78K0/

```bibtex
@article{arr_2026_1ek8xy3vej9j78k0,
  author  = {Lluis Eriksson},
  title   = {{Volume-Uniform Exponential Mixing Collapse, Non-Abelian Bianchi Dimensional Jump, and Weak-Coupling Large-N Decay for Multi-Plaquette d-Dimensional SU(N) Wilson Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1EK8XY3VEJ9J78K0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1EK8XY3VEJ9J78K0/},
}
```

## Abstract

We establish quantitative upper bounds on the spectral gap lambda_1 and logarithmic Sobolev constant rho_LSI of Langevin dynamics for multi-plaquette d-dimensional SU(N) Wilson lattice Yang-Mills theory in both the fixed-N weak-coupling regime (beta_F -> infinity, uniformly in the lattice volume L) and the weak-coupling large-N 't Hooft regime (beta_F = lambda N, lambda > 1, N -> infinity). Four main results are proved: (i) Exact Multi-Plaquette Hessian & Rank Trichotomy: at every Z_N-holonomy configuration on any finite lattice, the covariant second variation of the Bhanot-Creutz action equals sum_p (beta_F cos(2 pi k_p / N) + 2 N beta_A) ||(d_U X)_p||_HS^2; in pure Wilson theory (beta_A = 0), non-trivial Z_N holonomies are strictly unstable for N in {2, 3}, marginal with cubic inflection for N = 4, and strict local minima modulo gauge for every N >= 5, yielding at least 2^{floor(L/3)^d} gauge-inequivalent local minima on T_L^d (L >= 3). (ii) Non-Abelian 3-Cube Bianchi Dimensional Jump: in d = 2, collective unwinding collapses the minimax barrier of a single-link center-vortex defect to 1 * m_HKS^(1) (exact on [0, L]^2 and for the twist-eater on T_L^2, and up to +2 pi^2 beta_F / (L^2 - 2) for the single-link defect on T_L^2), whereas for every d >= 3 and N >= 5 the non-Abelian 3-cube Bianchi identity B_1 B_2 B_3 B_4 B_5 B_6 = I_N forces a strict dimensional jump beta_F Delta_d(N) <= Delta S_HKS <= 2(d-1) beta_F m_1(N) with Delta_d(N) = m_1(N) + 2(d-2) Delta_cube(N), Delta_cube(infinity) = 5(3 - sqrt(5))/4 approx 0.954915, and a 4.8375x 4D/2D barrier ratio at SU(5) (80.63% of the 1-link upper bound). (iii) Volume-Uniform Exponential Mixing Collapse: combining a conjugation-invariant local center-shift cosh inequality with a pure site-reflection Osterwalder-Seiler / Seiler / Borgs gauge chessboard estimate that cancels the base center-shift energy identically, we prove 2 rho_LSI(T_L^d) <= lambda_1(T_L^d) <= C(d,N) beta_F^{K(d,N)} exp(-Delta_d(N) beta_F) uniformly in L for all d >= 2 and N >= 5 (with explicit constants and exponents). (iv) Weak-Coupling Exponential-in-N Mixing Collapse Above lambda_GWW = 1: on 2D open-boundary boxes Lambda_L^2 = [0, L]^2 (L >= 1) in the 't Hooft scaling beta_F = lambda N, we prove limsup_{N->infinity} (1/N) log rho_LSI <= limsup_{N->infinity} (1/N) log lambda_1 <= -S_GWW(lambda) < 0 for every lambda > 1, where S_GWW(lambda) = 2 sqrt(lambda^2 - lambda) - 2 ln(sqrt(lambda) + sqrt(lambda - 1)) is the exact Gross-Witten-Wadia instanton action. All analytic, Lie-theoretic, reflection-positivity, and large-deviation proofs are carried out mathematically in Sections 2-6; an accompanying MIT repository provides 55-digit mpmath.iv interval enclosures and exact Fraction Foster certificates (AST=(0,0,0)), 65-digit mp.quad/Toeplitz numerical cross-checks, 22/22 pytest -W error non-Abelian matrix/regression tests, and 16 pure-Init Lean 4.36.0 discrete helper lemmas audited to depend only on {propext, Quot.sound} (zero sorryAx, zero Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-1EK8XY3VEJ9J78K0 v1 [Mathematical physics] 13 Dec 2026

Volume-Uniform Exponential Mixing Collapse,
Non-Abelian Bianchi Dimensional Jump, and
Weak-Coupling Large-N Decay for Multi-Plaquette
d-Dimensional SU(N ) Wilson Lattice Yang–Mills Theory
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 12, 2026

Abstract
We establish four theorems governing the metastable landscape, multi-plaquette Arrhenius
barriers, volume-uniform mixing collapse, and weak-coupling large-N spectral-gap decay of
d-dimensional (d ≥ 2) SU(N ) Wilson and Bhanot–Creutz lattice Yang–Mills theory on finite
complexes and periodic tori TdL . Resolving the multi-plaquette open problem left by our
single-plaquette analysis [17] and providing β- and N -dependence upper bounds complementing
recent volume-uniform two-dimensional logarithmic Sobolev inequalities [16], we prove: (i)
Multi-plaquette center-vortex Hessian and rank trichotomy: every ZN -holonomy configuration
(Up = ζkP
I ) is a critical point of the d-dimensional Bhanot–Creutz action with covariant
p N
2
Hessian
p (βF cos(2πkp /N ) + 2N βA )∥(dU X)p ∥HS , establishing instability for N ∈ {2, 3},
marginal cubic degeneracy for N = 4 (βA = 0, strictly metastable if and only if βA > 0), and
d
local minimality for all |kp | < N/4 at every N ≥ 5, yielding at least 2⌊L/3⌋ gauge-inequivalent
local minima on TdL (L ≥ 3); (ii) Eigenangle shell Br∗ and d = 2 vs. d ≥ 3 Bianchi dimensional
−3
dichotomy: introducing the winding-sector eigenangle shell Br∗ (r∗ = N
N −2 π), we prove via a
self-contained KKT reduction (including a self-contained proof that m1 (N ) > 0 for all N ≥ 5)
(1)
that min∂Br∗ (W − W (ζ1 IN )) = mHKS (SU(N ); βF ) = βF m1 (N ) for all N ≥ 5, while in d = 2
(1)
the multi-plaquette escape barrier collapses to 1 · mHKS (exact on [0, L]2 and for the T2L ’t Hooft
2
(1)
βF
twist-eater via an explicit cyclic-shift commutator path, and bounded above by mHKS + 2π
L2 −2
(1)

for the single-link defect U (1-link) on T2L , strictly half the single-link flip barrier 2mHKS as
L → ∞); in sharp contrast, for every d ≥ 3 (including d = 3, 4) on TdL (L ≥ 3) or interior to ΛdL
(L ≥ 2), the 2(d − 2) pairwise-disjoint elementary 3-cubes around an exiting plaquette enforce a
non-Abelian Bianchi triangle-inequality obstruction yielding a volume-uniform linear-in-d jump
(1)

(1)

mHKS + 2(d − 2) βF ∆cube (N ) ≤ ∆SHKS (ΛdL ; U (1-link) ) ≤ 2(d − 1) mHKS ,
√

with ∆cube (N ) > 0 for all N ≥ 5, limN →∞ ∆cube (N ) = 5(3−4 5) ≈ 0.954915, and a 4.8375× jump
in 4D over 2D at SU(5) (80.6% of the single-link upper bound); (iii) Volume-uniform exponential
collapse of λ1 and ρLSI in all dimensions d ≥ 2: combining a local center-shift cosh measure
inequality with a pure site-reflection Osterwalder–Seiler chessboard estimate on 4d interior cells of
TdL (L ∈ 8Z), the center-shift energy excess cancels identically, proving for every d ≥ 2 and N ≥ 5
K(d,N )
an L-independent upper bound 2ρLSI (TdL ) ≤ λ1 (TdL ) ≤ C(d, N )βF
exp(−∆d (N )βF ) with
∆d (N ) = m1 (N )+2(d−2)∆cube (N ); and (iv) Exponential-in-N mixing collapse above the Gross–
Witten–Wadia threshold λ > 1: in the ’t Hooft scaling βF = λN for 2D open-boundary SU(N )
Wilson lattice Yang–Mills, we prove via Schur positivity (ZSU(N ) > ZU(N ) ), non-asymptotic
SU(N )–U(N ) tail transfer, one-eigenvalue peeling, and Jensen logarithmic-potential cancellation

1


that for every λ > 1 and every L ≥ 1,
1
log ρ2D
LSI (ΛL ; SU(N ); λN )
N
N →∞

lim sup

1
log λ2D
1 (ΛL ; SU(N ); λN ) ≤ −SGWW (λ) < 0,
N →∞ N
√
√
√
√
where SGWW (λ) = 2 λ2 − λ − 2 ln( λ + λ − 1) = sinh(2t) − 2t (t = arccosh λ). All analytic,
Lie-theoretic, reflection-positivity, and large-deviation proofs are carried out in Sections 2–6;
to guard against discrete arithmetic and combinatorial slips, we accompany the manuscript
with a 55-digit mpmath.iv interval verifier for Table 1, 65-digit numerical cross-checks for
Table 2, a matrix test suite, and 16 pure-Init Lean 4.36.0 lemmas checking the discrete integer,
combinatorial, angle-range, and rational-polynomial steps (Section 7).
≤ lim sup

Code and Formal Verification Artifacts. Companion MIT repository (tag v1.0.0):
https://github.com/lluiseriksson/sun-multiplaquette-ym-metastability.

1

Introduction and Main Results

Understanding the mixing time, spectral gap λ1 , and logarithmic Sobolev constant ρLSI of Langevin
and Glauber dynamics for SU(N ) lattice Yang–Mills theory is a central problem at the intersection
of mathematical physics, high-dimensional probability, and lattice QCD simulation [7, 8, 12, 13, 16].
At sufficiently strong coupling (small βF ), Bakry–Émery curvature and Dobrushin uniqueness
yield volume-uniform and rank-uniform logarithmic Sobolev inequalities and mass gaps [12, 15, 14].
Recently, Piazza and Shen [16] proved that the two-dimensional SU(N ) Wilson lattice Yang–Mills
measure satisfies a logarithmic Sobolev inequality at every fixed inverse coupling βF > 0 with a
constant uniform in the lattice volume, leaving open the quantitative decay of that constant in βF
and in the gauge rank N in the weak-coupling and ’t Hooft regimes.
In our preceding single-plaquette study [17], we determined the exact global Holley–Kusuoka–
(1)
Stroock (HKS) Arrhenius depth mHKS (SU(N ); βF , βA ) on SU(N ) for all N ≥ 4, proving in particular
that for the pure Wilson action (βA = 0) the center element ζ1 IN (ζ1 = e2πi/N ) is permanently
metastable for every N ≥ 5, with exact single-plaquette depth
(1)
mHKS (SU(N ); βF ) = βF m1 (N ),

2π
m1 (N ) := N cos
N


π
− (N − 2) cos
N −2


> 0,

(1)

2

−2 ) as N → ∞. Two fundamental multi-plaquette questions
satisfying m1 (N ) = 2 − 3π
2N + O(N
were left open by [17] (and foreshadowed classically by Bachas and Dashen [7]):

1. On a genuine multi-plaquette d-dimensional lattice (d = 2, 3, 4, . . . ), does collective multi-link
relaxation reduce the escape barrier of a localized center-vortex defect, or do higher-dimensional
Bianchi constraints enforce a strictly higher barrier that persists uniformly in the lattice
volume Ld ?
2. Does the single-plaquette permanent metastability for N ≥ 5 induce a volume-uniform
exponential collapse of λ1 and ρLSI in all dimensions d ≥ 2 at large βF , and exponential-in-N
spectral-gap decay in the ’t Hooft large-N weak-coupling regime βF = λN (λ > 1)?
The present paper answers both questions.

1.1

Setup, Actions, and Riemannian Normalization

Let Λ = (V, E, P) be a finite oriented 2-dimensional cubical cell complex; our primary examples are
the d-dimensional periodic hypercubic torus TdL = (Z/LZ)d (d ≥ 2) and the open-boundary box
ΛdL = [0, L]d ∩ Zd . A lattice gauge field is an assignment U = (Ue )e∈E ∈ SU(N )E with reversededge convention Ue−1 = Ue† . For each oriented plaquette p = (e1 , e2 , e3 , e4 ) ∈ P, its holonomy
2


is Up := Ue1 Ue2 Ue3 Ue4 ∈ SU(N ). The Bhanot–Creutz lattice Yang–Mills action with couplings
(βF , βA ) ∈ [0, ∞)2 \ {(0, 0)} is
SF,A (U ) :=

X

WF,A (Up ),

WF,A (V ) := −βF Re Tr(V ) − βA | Tr(V )|2 ,

(2)

p∈P

with pure Wilson action SW (U ) := SF,0 (U ) and Gibbs probability measure dµΛ,βF ,βA (U ) :=
Q
ZΛ−1 e−SF,A (U ) e∈E dUe , where dUe is normalized Haar measure on SU(N ).
We endow the Lie algebra su(N ) = {X ∈ CN ×N : X † = X, Tr X = 0} (realized as Hermitian
traceless generators with exponential map X 7→ eiX ∈ SU(N )) with the bi-invariant Hilbert–
Schmidt inner product ⟨X, Y ⟩HS := Tr(XY ), and equip SU(N )E with the product Riemannian
metric. For smooth (or locally Lipschitz) f : SU(N )E → R, the Langevin Dirichlet form is
Eµ (f, f ) :=

XZ
E
e∈E SU(N )

∥∇e f (U )∥2HS dµ(U ).

(3)

The spectral gap λ1 (µ) and logarithmic Sobolev constant ρLSI (µ) are defined by
λ1 (µ) :=

Eµ (f, f )
,
Varµ (f )>0 Varµ (f )
inf

ρLSI (µ) :=

where Entµ (g) :=
g log g dµ − ( g dµ) log( g dµ).
2ρLSI (µ) ≤ λ1 (µ) always holds.
R

R

R

inf

Entµ

(f 2 )>0

Eµ (f, f )
,
Entµ (f 2 )

(4)

By Rothaus’s linearization inequality,

Remark 1.1 (Normalization conversion). If one instead adopts the rescaled inner product ⟨X, Y ⟩c =
c Tr(XY ) on su(N ) (e.g. c = 1/2 in the physics convention or c = 1/N in ’t Hooft-normalized
conventions), then ∥∇e f ∥2c = c−1 ∥∇e f ∥2HS , so both λ1 and ρLSI rescale by the single factor c−1 . In
particular, every exponential decay rate in βF (Theorem 1.3) and every exponential decay rate in
N (Theorem 1.4) is completely invariant under polynomial rescalings c = N −γ .

1.2

Statements of the Main Theorems

Let ζk := e2πik/N (k ∈ Z) denote the center elements of SU(N ). For any link e0 ∈ E, let
P(e0 ) := {p ∈ P : e0 ∈ ∂p} be the star of plaquettes containing e0 (on TdL or interior to ΛdL ,
|P(e0 )| = 2(d − 1)), and define the single-link center-vortex defect U (1-link) ∈ SU(N )E by
Ue(1-link)
:= ζ1 IN ,
0

Ue(1-link) := IN

(e ̸= e0 ).

Theorem 1.1 (Multi-Plaquette Center-Vortex Hessian and Rank Trichotomy). Let Λ = (V, E, P) be
any finite 2-complex and let U ∈ SU(N )E be any ZN -holonomy configuration, meaning Up = ζkp IN
for every p ∈ P. Then:
1. U is an exact critical point of SF,A : ∇SF,A (U ) = 0.
2. For every tangent perturbation X = (Xe )e∈E ∈ su(N )E (with Ue (ϵ) = eiϵXe Ue ), the exact
second variation is
2πkp
Hess SF,A (U )[X, X] =
βF cos
N
p∈P


X


+ 2N βA ∥(dU X)p ∥2HS ,

(5)

where (dU X)p ∈ su(N ) is the covariant lattice exterior derivative of X around ∂p.
3. For pure Wilson (βA = 0, βF > 0), the single-link defect U (1-link) exhibits a sharp rank
trichotomy:
• N ∈ {2, 3}: strictly unstable (Hess SW has negative eigenvalue 2(d − 1)βF cos(2π/N ) < 0
along Xe0 );
3


• N = 4: marginally degenerate along e0 (cos(π/2) = 0, cubic inflection along diagonal
su(4) directions; strictly metastable if and only if βA > 0);
• N ≥ 5: every ZN -holonomy configuration with |kp | < N/4 for all p ∈ P is a local
minimum of SW with Hess SW (U ) ⪰ 0 and kernel ker(dU ). On simply-connected complexes (and on irreducible ’t Hooft-twisted bundles over T2L ), ker(dU ) consists purely of
infinitesimal gauge transformations, so U is an isolated local minimum modulo gauge.
On TdL , the constant zero modes of dU at U (1-link) have positive-semidefinite quartic
commutator variation vanishing precisely on the commuting flat-connection variety
{A ∈ su(N )d : [Aµ , Aν ] = 0}. Moreover, on TdL (L ≥ 3), flipping subsets of links on the
d
sublattice (3Z)d produces at least 2⌊L/3⌋ gauge-inequivalent local minima of SW .
For any U ∈ SU(N ) with eigenvalues eiθ1 , . . . , eiθN (θa ∈ (−π, π]), define the bi-invariant
eigenangle distance from the identity
α(U ) := max |θa (U )| ∈ [0, π].

(6)

1≤a≤N

On the open subset SU(N ) \ Σπ , where Σπ := {U ∈ SU(N ) : −1 ∈ spec(U )}, each eigenangle
θa (U ) ∈ (−π, π) is unique, so the eigenangle winding number
N
1 X
θa (U ) ∈ Z
2π a=1

Q(U ) :=

(7)

is a locally constant integer invariant satisfying Q(IN ) = 0 and Q(ζ±1 IN ) = ±1. For N ≥ 5, set
N −3
2π
r∗ (N ) :=
π∈
,π ,
N −2
3


δN := r∗ (N ) −

2π
(N − 1)(N − 4)
=
π > 0,
N
N (N − 2)

(8)

and define the closed winding-sector eigenangle shell
Br∗ := U ∈ SU(N ) \ Σπ : Q(U ) = +1, α(U ) ≤ r∗ (N ) .

(9)


For any configuration U (0) ∈ SU(N )E , denote its multi-plaquette Arrhenius escape barrier to the
vacuum I = (IN )e∈E by
∆SHKS (Λ; U (0) ) :=

inf

max SW (γ(t)) − SW (U (0) ) .


γ∈C([0,1],SU(N )E ), γ(0)=U (0) , γ(1)=I t∈[0,1]

Theorem 1.2 (Eigenangle Shell, Collective 2D Collapse, and Non-Abelian Bianchi Dimensional
Jump for d ≥ 3). Let N ≥ 5 and βF > 0 (pure Wilson action SW ).
1. (Exact Eigenangle Shell) On Br∗ , the unique global minimizer of W (U ) = −βF Re Tr(U )
is ζ1 IN ; on ∂Br∗ ,
min

U ∈∂Br∗

(1)

W (U ) − W (ζ1 IN ) = mHKS (SU(N ); βF ) = βF m1 (N ),


and every U ∈ ∂Br∗ satisfies the uniform bi-invariant separation α(ζ1−1 U ) ≥ δN > 0.
2. (Universal Lower Bound) For every finite 2-complex Λ and every ZN -holonomy configuration U (0) with at least one elementary vortex plaquette (kp = ±1) and all |kp | ≤ 1,
(1)
∆SHKS (Λ; U (0) ) ≥ mHKS (SU(N ); βF ).
3. (Exact d = 2 Collective Collapse)
(1)

• On the open box Λ2L = [0, L]2 , ∆SHKS (Λ2L ; U (1-link) ) = mHKS (SU(N ); βF ) identically.

4


• On the periodic torus T2L (L ≥ 1), the single-plaquette ’t Hooft twist-eater U twist (Up0 =
(1)
ζ1 IN , Up = IN for p ̸= p0 ) satisfies ∆SHKS (T2L ; U twist ) = mHKS (SU(N ); βF ) identically
for every L ≥ 1.
• For the single-link defect U (1-link) on T2L (L ≥ 2), collective Cartan flux spreading yields
(1)

mHKS (SU(N ); βF ) ≤ ∆SHKS (T2L ; U (1-link) )
(1)

≤ mHKS (SU(N ); βF ) +

2π 2 βF L→∞
(1)
−−−−→ 1 · mHKS (SU(N ); βF ),
L2 − 2
(1)

strictly half the naive single-link flip barrier 2 mHKS (SU(N ); βF ) in the L → ∞ limit.
4. (Strict Dimensional Jump for d ≥ 3) On TdL (L ≥ 3) or on ΛdL (L ≥ 2) with e0 interior,
for every dimension d ≥ 3 (in particular d = 3 and d = 4) and every N ≥ 5, the 2(d − 2)
elementary 3-cubes containing an exiting star plaquette enforce the volume-independent double
bound
βF ∆d (N ) ≤ ∆SHKS (Λd ; U (1-link) ) ≤ 2(d − 1) βF m1 (N ),
(10)
where
∆d (N ) := m1 (N ) + 2(d − 2) ∆cube (N ) > m1 (N ),

(11)

and ∆cube (N ) := ming∈[0,δN ] ΦN (g) > 0 is the strictly positive global minimum on [0, δN ] of


ΦN (g) := N cos

2π
2π
2π
g
δN − g
− cos
+ g − (N − 1) cos
−
+ 4 1 − cos
N
N
N
N −1
4


.
(12)

√
As N → ∞, ∆cube (N ) → 5(1 − cos(π/5)) = 5(3−4 5) ≈ 0.9549150281, so ∆3 (N ) → 3.909830,
∆4 (N ) → 5.819660, and ∆d (N ) = Θ(d) grows linearly with dimension. At N = 5, ∆3 (5) ≈

0.131592 (2.92× the 2D barrier, 73.0% of the 1-link upper bound 4m1 (5)) and ∆4 (5) ≈ 0.218099
(4.84× the 2D barrier, 80.6% of the 1-link upper bound 6m1 (5)); unimodality with unique
interior minimizer g∗ (N ) ∈ (0, δN ) is certified to 55 digits by interval arithmetic for the ten
ranks N ∈ {5, 6, 7, 8, 10, 12, 16, 20, 50, 100} in Table 1.
Standard Holley–Kusuoka–Stroock estimates [8] apply on a fixed finite-dimensional manifold
and yield prefactors that diverge uncontrollably with the lattice volume |Λ| = Ld . Our third
theorem removes all volume dependence completely.

Theorem 1.3 (Volume-Uniform Exponential Collapse of λ1 and ρLSI in All Dimensions d ≥ 2).
Let d ≥ 2 and N ≥ 5, let cN > 0 be the Haar-ball volume constant in (28), and consider the pure
Wilson SU(N ) lattice Yang–Mills measure µTd ,βF on the periodic torus TdL .
L

1. (Star-cell bound, all L ∈ 4Z) There exists a threshold β∗ (d, N ) > 0, independent of L,
such that for all L ∈ 4Z and all βF ≥ β∗ (d, N ),
K (d,N )

2 ρLSI (TdL ; SU(N ); βF ) ≤ λ1 (TdL ; SU(N ); βF ) ≤ C∗ (d, N ) βF ∗

exp −m1 (N ) βF , (13)


with K∗ (d, N ) = 2 + d 2d−2 (N 2 − 1) and C∗ (d, N ) = 16(6d − 5)e2+8(2)2
d

d−1

d−1

c−d2
N

.

2. (Bianchi-boosted bound for d ≥ 3, all L ∈ 8Z) There exists a threshold β0 (d, N ) > 0,
independent of L, such that for all L ∈ 8Z and all βF ≥ β0 (d, N ),
K(d,N )

2 ρLSI (TdL ; SU(N ); βF ) ≤ λ1 (TdL ; SU(N ); βF ) ≤ C(d, N ) βF

exp −∆d (N ) βF ,


(14)

with K(d, N ) = 2 + d 22d−1 (N 2 − 1), C(d, N ) = 16(6d − 5)e2+2(d−2)+8(2)4 c−d4
, and ∆d (N ) =
N
m1 (N ) + 2(d − 2)∆cube (N ) > m1 (N ) for all d ≥ 3.
d

5

d

d


Finally, we pass to the ’t Hooft large-N limit βF = λN (λ = 2/(g 2 N ) > 0 fixed, N → ∞)
in two-dimensional
SU(N ) Wilson lattice Yang–Mills theory. Recall that in our normalization
P
N

eλN Re Tr U = eλN a=1 cos θa , the Gross–Witten–Wadia third-order phase transition [1, 2] occurs
1
at λGWW = 1: for λ ≤ 1 the equilibrium eigenvalue density ρ(θ) = 2π
(1 + λ cos θ) covers the full
circle [−π, π], whereas for λ > 1 a spectral gap opens around θ = ±π with support [−θc (λ), θc (λ)],
sin(θc /2) = λ−1/2 < 1, and normalized density
r

λ
ρGWW (ϕ) = cos(ϕ/2)
π

1
− sin2 (ϕ/2) 1|ϕ|≤θc (λ) .
λ

(15)

Theorem 1.4 (Weak-Coupling Exponential-in-N Mixing Collapse Above λGWW = 1). For every
’t Hooft coupling λ > 1, define the Gross–Witten–Wadia one-eigenvalue instanton action
p
√
√
√

t := arccosh λ > 0. (16)
SGWW (λ) := 2 λ2 − λ − 2 ln λ + λ − 1 = sinh(2t) − 2t > 0,
Then for the two-dimensional open-boundary SU(N ) Wilson lattice Yang–Mills measure µΛ2 ,λN on
L
any L × L box Λ2L (L ≥ 1, including the single plaquette L = 1), and for every λ > 1,
1
1
log ρLSI (Λ2L ; SU(N ); λN ) ≤ lim sup log λ1 (Λ2L ; SU(N ); λN ) ≤ −SGWW (λ) < 0.
N →∞ N
N →∞ N
(17)
Consequently, any volume-uniform logarithmic Sobolev constant for 2D SU(N ) Wilson lattice Yang–
Mills valid under free boundary conditions (cf. [16]) must decay at least exponentially fast in N
for every λ > 1, with near-critical exponent SGWW (1 + δ) = 43 δ 3/2 + O(δ 5/2 ) as δ ↓ 0 and large-λ
asymptotics SGWW (λ) = 2λ − ln(4λ) − 1 + O(λ−1 ) matching the leading slope 2λ of (1).
lim sup

Remark 1.2 (Strong-coupling regime and classical Morse contrast with U(N )). At sufficiently strong
coupling (λ < λstrong ≤ 1), Bakry–Émery and Dobrushin criteria [12, 15] yield N -uniform and
volume-uniform λ1 , ρLSI = Ω(1); whether e−o(N ) mixing persists throughout the entire strongcoupling interval [λstrong , 1] remains open (Section 7). At the level of the classical energy landscape,
the bottleneck in Theorem 1.4 depends directly on the determinant constraint det U = 1: on U(N ),
the critical points of − Re Tr(U ) have eigenvalues in {±1} and any −1 eigenvalue carries negative
second variation, so IN is the unique local minimum and the topological winding sectors Q(U ) ∈ Z
do not exist (since eiϕ IN connects IN to ζ1 IN without any eigenvalue crossing −1). Proving a
matching N -uniform or sub-exponential lower bound on λ1 for U(N ) at λ > 1 is left as an open
question.

2

Multi-Plaquette Center-Vortex Hessian (Proof of Theorem 1.1)

Let Λ = (V, E, P) be a finite oriented 2-complex and let U ∈ SU(N )E satisfy Up = ζkp IN for every
p ∈ P. Consider a smooth one-parameter perturbation Ue (ϵ) = eiϵXe Ue with Xe ∈ su(N ).
For any oriented plaquette p = (e1 , e2 , e3 , e4 ) starting at base vertex v0 , parallel-transporting
each link perturbation back to v0 yields
Up (ϵ) = eiϵXe1 eiϵXe2 eiϵXe3 eiϵXe4 Up ,
e

e

e

e

e e := +Ad(Pj−1 )(Xe ) ∈ su(N ) when ej is trawhere, writing Pj−1 := Ue1 · · · Uej−1 , we set X
j
j
e e := −Ad(Pj−1 Ue )(X −1 ) ∈ su(N ) when ej is traversed in reverse (since
versed positively and X
j
j
e
j

†

(eiϵX U )† = U † e−iϵX = e−iϵAd(U )(X) U † ). Define the covariant exterior derivative (dU X)p :=
ee + X
ee + X
ee + X
e e ∈ su(N ). By the Baker–Campbell–Hausdorff expansion,
X
1
2
3
4


Up (ϵ) = IN + iϵ(dU X)p +


(iϵ)2
(iϵ)2
(dU X)2p +
Cp (X) + O(ϵ3 ) ζkp IN ,
2
2

6


ee , X
e e ] is anti-Hermitian and traceless (Tr(Cp (X)) = 0). Since ζk IN
where Cp (X) := 1≤j<ℓ≤4 [X
p
j
ℓ
is scalar, taking the trace kills both Tr((dU X)p ) = 0 and Tr(Cp (X)) = 0:
P


Tr(Up (ϵ)) = ζkp N −


ϵ2
∥(dU X)p ∥2HS + O(ϵ3 ) .
2

(18)

Taking real parts gives


−βF Re Tr(Up (ϵ)) = −βF N cos

2πkp
N


+

ϵ2
2πkp
∥(dU X)p ∥2HS + O(ϵ3 ),
βF cos
2
N


and taking squared moduli gives
−βA | Tr(Up (ϵ))|2 = −βA N 2 +

ϵ2
(2N βA )∥(dU X)p ∥2HS + O(ϵ3 ).
2

SF,A (U (ϵ)) = 0 and the exact Hessian formula (5).
ϵ=0
(1-link)
For the rank trichotomy at U (1-link) with βA = 0, note first that Ue
∈ Z(SU(N )) for all

d
Summing over p ∈ P yields dϵ

e, so dU = d is the ordinary untwisted discrete exterior derivative on su(N )-valued 1-cochains.
Choosing Xe0 ̸= 0 and Xe = 0 (e ̸= e0 ) gives (dX)p = ±Xe0 on the 2(d − 1) plaquettes of P(e0 )
and 0 elsewhere, hence
Hess SW (U (1-link) )[X, X] = 2(d − 1) βF cos(2π/N ) ∥Xe0 ∥2HS .
This is strictly negative for N ∈ {2, 3}, zero for N = 4 (where the third-order Taylor coefficient
P4
βF
d3
π
3
along Xe0 = diag(1, 1, 1, −3) is 2(d − 1) · 61 dϵ
3 (−βF
a=1 cos( 2 + ϵxa )) ϵ=0 = −2(d − 1) 6 Tr(Xe0 ) =
+8(d − 1)βF ̸= 0, proving a cubic inflection for βA = 0; conversely, whenever βA > 0, (5) gives
coefficient βF cos(π/2) + 8βA = 8βA > 0 on every frustrated plaquette and βF + 8βA > 0 on
unfrustrated plaquettes, so WF,A has a strict local minimum at ζ±1 I4 and I4 , making U (1-link) a local
minimum), and strictly positive for N ≥ 5 (Lean lemma center_vortex_hessian_threshold).
When N ≥ 5 and |kp | < N/4 for all p, every coefficient cos(2πkp /N ) is strictly positive,
so Hess SW (U ) ⪰ βF cos(2πkmax /N ) d∗U dU ⪰ 0 with kernel ker(dU ). Moreover, for every single
plaquette p ∈ P, ζkp IN is a strict local minimizer of the single-plaquette potential W (V ) =
−βF Re Tr(V ) on SU(N ) (by the positive scalar Hessian βF cos(2πkp /N )I on su(N )). Consequently,
in a neighborhood of U in SU(N )E where every Up′ stays within the single-plaquette strict minimum
neighborhood of ζkp IN , we have W (Up′ ) ≥ W (ζkp IN ) term-by-term for every p ∈ P, with equality
if and only if Up′ = ζkp IN for all p ∈ P. Thus U is a genuine local minimum of SW on any finite
2-complex Λ (including TdL ), and the local minimum locus through U consists precisely of the flat
deformations preserving every plaquette holonomy Up′ = ζkp IN . On simply-connected complexes,
H 1 (Λ; su(N )) = 0 so this locus is purely the gauge orbit of U ; on T2L at the ’t Hooft twist-eater U twist
(built from Weyl clock-and-shift matrices P, Q with P QP −1 Q−1 = ζ1 IN ), dim H 0 (T2 ; su(N )Ad ) = 0
implies dim H 1 = 0 by Poincaré duality and χ(T2 ) = 0; and on TdL at U (1-link) , constant perturbations
(1-link)
Uµ (ϵ) = eiϵAµ Uµ
produce plaquette holonomies ζkp exp(−ϵ2 [Aµ , Aν ]+O(ϵ3 )), giving the quartic
commutator energy
SW (U (ϵ)) − SW (U (1-link) ) =

X
ϵ4
2πkp
βF
cos
∥i[Aµ(p) , Aν(p) ]∥2HS + O(ϵ5 ) ≥ 0,
2
N
p∈P


which vanishes precisely on the commuting flat-connection variety {A ∈ su(N )d : [Aµ , Aν ] = 0}.
Finally, on TdL (L ≥ 3), consider the sublattice S := {(3m1 , . . . , 3md ) : 0 ≤ mµ < ⌊L/3⌋} of
cardinality ⌊L/3⌋d and the set of links ES := {(x, x + ê1 ) : x ∈ S}. Their stars P(e) (e ∈ ES )
are pairwise plaquette-disjoint, so assigning Ue ∈ {IN , ζ1 IN } independently on e ∈ ES (and
d
IN elsewhere) produces 2⌊L/3⌋ configurations with |kp | ≤ 1 < N/4 everywhere and distinct
gauge-invariant plaquette-trace profiles Tr(Up ) ∈ {N, N ζ±1 }, proving the exponential multiplicity
bound.
7


3

The Eigenangle Shell Br∗ and the Exact KKT Shell Theorem

We now prove Part 1 of Theorem 1.2 and the exact partner-plaquette lower bound needed for the
−3
π
3-cube Bianchi obstruction. Because r∗ (N ) = N
N −2 π > 2 for all N ≥ 5, the cosine function is not
concave on [−r∗ , r∗ ], so a careful Karush–Kuhn–Tucker (KKT) reduction is required.
−3
Proposition 3.1 (Exact KKT Shell Theorem). Fix N ≥ 5, r∗ := N
N −2 π, and define the compact
polytope
(
)

Pr∗ :=

N
X

θ = (θ1 , . . . , θN ) ∈ [−r∗ , r∗ ]N :

θa = 2π .

a=1

Let F (θ) :=

a=1 cos θa . Then:

PN

1. The unique global maximizer of F on Pr∗ is θa = 2π/N (a = 1, . . . , N ), with value g(0) =
N cos(2π/N ).
2. The global maximizers of F on ∂Pr∗ = {θ ∈ Pr∗ : maxa |θa | = r∗ } are precisely the N
permutations of (r∗ , ϕ∗ , . . . , ϕ∗ ) with ϕ∗ := Nπ−2 , giving the exact boundary maximum


g(1) = cos r∗ + (N − 1) cos ϕ∗ = (N − 2) cos

π
N −2


= N cos

2π
N


− m1 (N ).

Proof. Let θ∗ ∈ Pr∗ be a global maximizer of F on either Pr∗ or ∂Pr∗ . Suppose θ∗ has p coordinates
equal to +r∗ , q coordinates equal to −r∗ , and m = N − p − q interior coordinates in (−r∗ , r∗ ).
Step 1 (Eliminating m ∈ {0, 1} and min(p, q) ≥ 1). If p ≥ 1 and q ≥ 1, replacing one pair
(+r∗ , −r∗ ) by (0, 0) preserves the sum 2π and increases F by 2(1 − cos r∗ ) > 2 (and on ∂Pr∗ ,
if p + q ≥ 3 the new point remains on ∂Pr∗ ). In the remaining case p = q = 1 on ∂Pr∗ : at
N = 5, m = 3 strict interior coordinates in (−2π/3, 2π/3) have sum strictly less than 3 · 2π
3 = 2π,
so p = q = 1 is infeasible (Lean theorem kkt_N5_N6_N7_exact_rational_domination); for all
N ≥ 6, F ≤ 2 cos r∗ + (N − 2) < (N − 2) cos ϕ∗ = g(1), which is proved directly in Step 3
below (using only 1 − cos ϕ∗ < 2/N for N ≥ 6). Thus min(p, q) = 0. Next, m = 0 requires
(N −3)
(p − q)r∗ = 2π with min(p, q) = 0, impossible since N r∗ = N N
−2 π > 2π for all N ≥ 5. For
m = 1, p = 0, q = N − 1 gives θ1 = 2π + (N − 1)r∗ > r∗ , while q = 0, p = N − 1 gives
θ1 = 2π − (N − 1)r∗ ≤ −r∗ for all N ≥ 5 (strictly < −r∗ for N ≥ 6 and equal to −r∗ at N = 5,
Lean theorem kkt_m1_infeasibility_all_N_ge_5), contradicting θ1 ∈ (−r∗ , r∗ ). Hence m ≥ 2.
Step 2 (Reducing all interior coordinates to a common ϕ ∈ [−π/2, π/2]). For any two interior
coordinates θi , θj ∈ (−r∗ , r∗ ), first- and second-order optimality of t 7→ cos(θi + t) + cos(θj − t) at
t = 0 yield
sin θi = sin θj
and
cos θi + cos θj ≥ 0.
If θi ̸= θj , then sin θi = sin θj forces θj = ±π − θi , in which case cos(θi + t) + cos(θj − t) ≡ 0
identically for all t. Sliding (θi + t, θj − t) keeps F constant until one coordinate reaches ±r∗ ,
strictly increasing p + q without changing F . Repeating this finitely many times yields a point
θ̃ with F (θ̃) = F (θ∗ ) whose interior coordinates are all equal to a single value ϕ ∈ (−r∗ , r∗ ); if
sliding ever produces min(p, q) ≥ 1 or m ∈ {0, 1}, Step 1 immediately rules out optimality (showing
F (θ̃) < g(1) < g(0) or infeasibility). Otherwise m ≥ 2 and 2 cos ϕ ≥ 0 forces ϕ ∈ [−π/2, π/2].
Step 3 (Eliminating q ≥ 1 and p ≥ 2). If q ≥ 1 (so p = 0), then mϕ = 2π+qr∗ ≥ 2π+r∗ , so ϕ > 0.
Replacing one coordinate −r∗ by 0 and replacing each of the m coordinates ϕ by ϕ′ := ϕ − r∗ /m
preserves the sum 2π and satisfies mϕ′ = 2π + (q − 1)r∗ ≥ 2π > 0, hence 0 < ϕ′ < ϕ ≤ π/2. Every
modified term strictly increases (cos 0 > cos(−r∗ ) and cos ϕ′ > cos ϕ), contradicting optimality
∗
(on ∂Pr∗ when q = 1, we simply compare g(−1) = cos r∗ + (N − 1) cos( 2π+r
N −1 ) < cos r∗ + (N −
2π−r∗
2π+r∗
∗
1) cos( 2π−r
N −1 ) = g(1) since 0 < N −1 < N −1 ≤ π). Thus q = 0.


∗
Consequently F (θ̃) = g(p) := p cos r∗ + (N − p) cos 2π−pr
N −p

p = 0, g(0) = N cos(2π/N ).


for some p ∈ {0, 1, . . . , N − 2}. At

−1
At p = 1, since 2π − r∗ = N
N −2 π and cos r∗ = − cos ϕ∗ , we obtain

8


g(1) = (N − 2) cos( Nπ−2 ). For every p ≥ 2, using cos ϕp ≤ 1 and cos r∗ = − cos ϕ∗ < 0,
g(p) ≤ (N − p) − p cos ϕ∗ ≤ (N − 2) − 2 cos ϕ∗ .
This is strictly less than g(1) = (N − 2) cos ϕ∗ if and only if 1 − cos ϕ∗ < 2/N . For all N ≥ 8, using
1 − cos x ≤ x2 /2 and π < 355/113, we have


1 − cos

π
N −2


≤

π2
2
<
2
2(N − 2)
N

(Lean theorem kkt_p_ge_2_universal_quadratic). For
√ N = 6 and N = 7, exact rational
inequalities (2/3)2 < 1/2 = cos2 (π/4) and (5/7)2 < (6+2 5)/16 = cos2 (π/5) give 1−cos ϕ∗ < 2/N .
For N = 5, p ∈ {2, 3} is checked directly: g(3) = −3/2 + 2 = 1/2 < 3/2 = g(1), while
c := cos(2π/9) ∈ (1/2, 1) is the unique root in [1/2, 1] of the triple-angle cubic P (c) := 8c3 −6c+1 = 0
(since P ′ (c) = 24c2 − 6 > 0 on (1/2, 1] with P (1/2) = −1 < 0 < P (77/100) = 32264/106 ), whence
c < 77/100 and g(2) = −1 + 3c < 131/100 < 3/2 = g(1) (Lean lemma kkt_N5_N6_N7_exact_
rational_domination).
Finally, we verify g(0) − g(1) = m1 (N ) > 0 self-containedly for every N ≥ 5: writing


π
2π 2
2π 2
2π 
+ (N − 2) 1 − cos
≥ 2−N · 2 =2−
,
m1 (N ) = 2 − N 1 − cos
N
N −2
N
N


the bound π <√355/113 gives√m1 (N ) > 0 for all N ≥ 10; for N = 5, 6, 8 we have the exact algebraic
√
√
√
− 32 = 5 5−11
> 0 (125 > 121), 3 − 2 2 > 0 (9 > 8), and 4 2 − 3 3 > 0
inequalities 5 5−1
4
4
(32 > 27) (Lean lemma m1_positivity_algebra), while N = 7 (m1 (7) ∈ [0.319343, 0.319344]) and
N = 9 (m1 (9) ∈ [0.587617, 0.587618]) are certified strictly positive by 55-digit mpmath.iv interval
arithmetic. Because every p ≥ 2 is strictly below g(1) < g(0), no non-trivial sliding in Step 2 can
occur at an optimal point, establishing uniqueness up to permutation on both Pr∗ and ∂Pr∗ .
Lemma 3.2 (Exact Partner-Plaquette Deficit on Br∗ ). Let N ≥ 5, let U ∈ Br∗ , and set g :=
α(ζ1−1 U ) ∈ [0, π]. Define


d±
0 (g) := N cos

2π
N


2π
2π
g
− cos
± g − (N − 1) cos
∓
.
N
N
N −1


Then:
2π
N cos
N


(

− Re Tr(U ) ≥

d+
0 (g),
m1 (N ),


if g ∈ [0, δN ],
if g ∈ [δN , π].


(19)

Proof. Let θ1 , . . . , θN ∈ [−r∗ , r∗ ] be the eigenangles of U ∈ Br∗ ( θa = 2π), with θ1 attaining
2π
g = dS 1 (θ1 , 2π/N ). First note that for any θ1 ∈ [−r∗ , 2π
N −π] (the wrapping region where N −θ1 > π),
we have
2π
2π
2π
dS 1 (θ1 , 2π/N ) = 2π −
+ θ1 ≥ 2π −
− r∗ = δN +
> δN .
N
N
N −2
P

Thus no angle wrapping can occur when g ≤ δN , so θ1 = 2π
N ± g ∈ [−r∗ , r∗ ]. Now maximize
PN
N −1 :
e
F (θ2 , . . . , θN ) :=
a=2 cos θa over the compact slice Q(θ1 ) := {(θ2 , . . . , θN ) ∈ [−r∗ , r∗ ]
PN
∗
∗
∗
a=2 θa = 2π − θ1 }, and let (θ2 , . . . , θN ) be a global maximizer. If at least one coordinate θa (a ≥ 2)
∗ ) ∈ ∂P , so Proposition 3.1(2) immediately gives
lies on the boundary {±r∗ }, then (θ1 , θ2∗ , . . . , θN
r∗
2π
N cos
N


+
− Re Tr(U ) ≥ m1 (N ) = d+
0 (δN ) ≥ d0 (g),

g
+ ′
2π
2π
where monotonicity of d+
0 on [0, δN ] follows from (d0 ) (g) = sin( N + g) − sin( N − N −1 ) =
(N −1)(N −4)
N −2
N
2π
N −2
π
2 cos( 2π
N + 2(N −1) g) sin( 2(N −1) g) > 0 on (0, δN ) (since δN =
N (N −2) π gives N + 2(N −1) δN = 2
∗ lie strictly in (−r , r );
identically for all N ≥ 5). Otherwise all N − 1 ≥ 4 coordinates θ2∗ , . . . , θN
∗ ∗
by the exact same pairwise KKT optimality argument as Step 2 of Proposition 3.1, any unequal

9


interior pair (θi∗ , θj∗ ) satisfies cos(θi∗ + t) + cos(θj∗ − t) ≡ 0 and can be slid without changing Fe until
one coordinate hits ±r∗ (reducing to the ∂Pr∗ case just bounded). The only remaining candidate is
∗ = 2π−θ1 , whose deficit is d± (g). It remains to compare
the all-equal interior point θ2∗ = · · · = θN
0
N −1
+
d−
(g)
against
d
(g)
and
m
(N
):
1
0
0
1. For g ∈ (0, δN ], elementary trigonometric subtraction gives
+
d−
0 (g) − d0 (g) = 2 sin


i
2π h
g
− sin g > 0
(N − 1) sin
N
N −1

by strict concavity of sin on [0, π].
2. For g ≥ δN , necessarily θ1 ∈ [−r∗ , 4π
N − r∗ ] (since θ1 ≤ r∗ ). The p = 0 trace ψ(θ1 ) =
2π−θ1 
cos θ1 + (N − 1) cos N −1 has derivative
2π − N θ1
2π + (N − 2)θ1
sin
.
ψ (θ1 ) = 2 cos
2(N − 1)
2(N − 1)


′


For all N ≥ 5 and θ1 ∈ [−r∗ , 4π
N − r∗ ], Lean theorem shell_negative_shift_derivative_
−2)θ1
2π−N θ1
sign certifies that 2(N −1) ∈ (0, π) and 2π+(N
∈ (− π2 , π2 ), so ψ ′ (θ1 ) > 0. Hence ψ(θ1 ) ≤
2(N −1)
−
+
ψ( 4π
N − r∗ ), giving N cos(2π/N ) − ψ(θ1 ) ≥ d0 (δN ) > d0 (δN ) = m1 (N ).

4

Non-Abelian 3-Cube Bianchi Obstruction and d = 2 vs. d ≥ 3
Dichotomy (Proof of Theorem 1.2)

4.1

Elementary Non-Abelian Bi-Invariant Eigenangle Triangle Inequality

Lemma 4.1 (Bi-Invariant Eigenangle Triangle Inequality on U(N )). For all U, V ∈ U(N ), α(U ) =
α(U −1 ) = α(gU g −1 ) (g ∈ U(N )) and
α(U V ) ≤ α(U ) + α(V ).

(20)

Moreover, α is 1-Lipschitz with respect to the bi-invariant Hilbert–Schmidt Riemannian metric on
SU(N ).
Proof. Conjugacy and inversion invariance are immediate from spec(U ). Write U = eiA and
V = eiB with Hermitian A, B having eigenvalues in [−π, π], so ∥A∥op = α(U ) and ∥B∥op = α(V ).
Set γ(t) := eitA eitB ∈ U(N ) (t ∈ [0, 1]). Then γ ′ (t)γ(t)−1 = iA + eitA (iB)e−itA , so ∥γ ′ (t)∥op ≤
∥A∥op + ∥B∥op = α(U ) + α(V ). Choose a unit eigenvector v ∈ CN of U V with eigenvalue eiθ ,
θ ∈ [−π, π], |θ| = α(U V ), and set w(t) := γ(t)v ∈ S 2N −1 . Because ∥w(t)∥2 ≡ 1, we have
Re⟨w(t), w′ (t)⟩ = 0. Setting c(t) := Re⟨v, w(t)⟩ ∈ [−1, 1], Cauchy–Schwarz yields
|c′ (t)| = | Re⟨v − c(t)w(t), w′ (t)⟩| ≤ ∥v − c(t)w(t)∥2 ∥w′ (t)∥2 =

q

1 − c(t)2 ∥w′ (t)∥2 .

For every δ ∈ (0, 1), the smooth function hδ (t) := arccos((1 − δ)c(t)) satisfies
(1 − δ)|c′ (t)|
|h′δ (t)| = p
2

1 − (1 − δ) c(t)

1 − c(t)2
∥w′ (t)∥2 ≤ ∥w′ (t)∥2 ≤ α(U ) + α(V ).
1 − (1 − δ)2 c(t)2
p

≤p
2

Integrating from 0 to 1 and sending δ ↓ 0 gives |θ| = arccos(cos θ) − arccos(1) ≤ α(U ) + α(V ).
Finally, along any unit-speed curve U (t) = eitX U with ∥X∥HS = 1, |α(U (t)) − α(U )| ≤ α(eitX ) ≤
|t|∥X∥op ≤ |t|∥X∥HS = |t|, proving the 1-Lipschitz bound.

10


4.2

Universal Lower Bound and Exact d = 2 Collective Collapse

Proof of Theorem 1.2(2). Let F := {p ∈ P : kp = ±1} ̸= ∅ and let γ : [0, 1] → SU(N )E be any
continuous path from U (0) to I. Define the first exit time
t1 := inf t ∈ [0, 1] : ∃ p ∈ F with Up (t)kp ∈
/ int(Br∗ ) ∈ (0, 1).


(0)

By continuity, some p∗ ∈ F lies on ∂Br∗ (after taking kp∗ -th power), paying W (Up∗ (t1 ))−W (Up∗ ) ≥
(1)

mHKS by Proposition 3.1(2). Every other p ∈ F \ {p∗ } lies in Br∗ , paying ≥ 0 by Proposition 3.1(1),
and every unfrustrated p ∈
/ F starts at the global minimum IN , also paying ≥ 0. Summing over all
(1)
p ∈ P yields SW (γ(t1 )) − SW (U (0) ) ≥ mHKS .
Proof of Theorem 1.2(3) (d = 2 collapse). On Λ2L = [0, L]2 , fixing an axial gauge tree renders the
2
L plaquette holonomies independent variables in SU(N ), so relaxing the two frustrated plaquettes
(1)
of U (1-link) sequentially gives ∆SHKS (Λ2L ; U (1-link) ) = mHKS identically.
On the periodic torus T2L (L ≥ 1), for the single-plaquette ’t Hooft twist-eater U twist , fix the
constant cyclic-shift matrix S0 := e−iπ(N −1)/N Scyc ∈ SU(N ) (where (Scyc )k+1 mod N,k = 1) and
define the continuous diagonal path C(ϕ) := diag(eic0 (ϕ) , . . . , eicN −1 (ϕ) ) ∈ SU(N ) with ck (ϕ) :=
(k − N 2−1 )ϕ (ϕ ∈ [0, 2π/N ]). Direct matrix multiplication yields
[C(ϕ), S0 ] = C(ϕ)S0 C(ϕ)−1 S0−1 = diag e−i(N −1)ϕ , eiϕ , . . . , eiϕ = HN (ϕ)


for every ϕ ∈ [0, 2π/N ]. Assigning C(ϕ) to a single column of x1 -links, S0 to a single row of x2 -links,
and IN to all remaining links of T2L produces a continuous path from U twist (ϕ = 2π/N ) to a flat
vacuum with Polyakov loop S0 (ϕ = 0, connected to I through flat connections U2 (s) = eisXS0
with Up ≡ IN identically) along which Up0 (ϕ) = HN (ϕ) traces the exact single-plaquette minimax
curve of [17] (whose unique interior maximum on [0, 2π/N ] occurs at ϕ∗ = Nπ−2 with height m1 (N ))
(1)

while Up (ϕ) ≡ IN for every p ̸= p0 . Hence ∆SHKS (T2L ; U twist ) = mHKS identically for all L ≥ 1.
For the single-link defect U (1-link) on T2L (L ≥ 2), the two frustrated plaquettes p1 , p2 satisfy
Up1 (0) = ζ1 IN , Up2 (0) = ζ1−1 IN . Restricting to the 1-parameter Cartan subgroup HN (θ) =
P
diag(eiθ , . . . , eiθ , e−i(N −1)θ ), any real 2-cochain (θp )p∈P with p θp = 0 is exact (θ = dϕ) on T2L .
Holding θp2 = −2π/N fixed while moving θp1 (s) from 2π/N to 0 and spreading the compensating
2π/N −θp1 (s)
∈ [0, N (L2π2 −2) ] across the remaining L2 − 2 plaquettes, each
flux uniformly as θp (s) =
L2 −2
background plaquette pays
N − (N − 1) cos θp − cos((N − 1)θp ) ≤

(N − 1) + (N − 1)2 2
N (N − 1) 2
θp =
θp .
2
2

Summing over all L2 − 2 background plaquettes gives a total background action cost bounded by
(L2 − 2)

N (N − 1)
2


2π
N (L2 − 2)

2

=

2π 2 (N − 1)
2π 2
<
.
N (L2 − 2)
L2 − 2
2

βF
Once p1 reaches 0, the action has dropped by βF N (1−cos(2π/N ))− 2π
, and unwinding p2 together
L2 −2
2

(1)

βF
with the uniform background has peak ≤ mHKS + 2π
for every L ≥ 2 (since the background
L2 −2
2

βF
cost never exceeds 2π
on either stage). Geometrically, this collapse is possible in d = 2 because
L2 −2
d

−d+1
exact 2-forms on T2L have codimension 1 (Foster’s projection diagonal Πim d (p0 , p0 ) = (d−1)L
(d2)Ld
equals 1 − L−2 → 1 at d = 2, whereas its large-L limit d2 drops strictly below 1 for all d ≥ 3; Lean
lemma foster_two_form_trace_identity).

4.3

Non-Abelian 3-Cube Bianchi Obstruction for d ≥ 3 (Proof of Theorem 1.2(4))

Let d ≥ 3 and let γ : [0, 1] → SU(N )E be any continuous path from U (1-link) to I. At the first
T
σ ∗
σ
exit time t1 from p∈P(e0 ) {Up p ∈ int(Br∗ )}, some plaquette p∗ ∈ P(e0 ) satisfies Up∗p (t1 ) ∈ ∂Br∗ .
11


Without loss of generality, e0 = (0, ê1 ) and p∗ is the (1, 2)-plaquette at 0 with σp∗ = +1, so
Up∗ (t1 ) ∈ ∂Br∗ pays ≥ βF m1 (N ) and satisfies α(ζ1−1 Up∗ (t1 )) ≥ δN .
For each transverse direction µ ∈ {3, . . . , d} and each sign ϵ ∈ {+, −}, let cµ,ϵ be the elementary
3-cube built on p∗ in direction ϵêµ . Because L ≥ 3 on TdL (so +1 ̸≡ −1 (mod L), keeping the
opposite (1, 2)-faces qµ,+,3 and qµ,−,3 distinct; on ΛdL with e0 interior, L ≥ 2 suffices), these 2(d − 2)
elementary 3-cubes intersect pairwise only in p∗ , so their 5 × 2(d − 2) remaining faces are pairwise
disjoint (Lean theorem bianchi_cube_and_face_counts): each cube cµ,ϵ contains p∗ , one partner
star plaquette pµ,ϵ ∈ P(e0 ) sharing e0 , and four unfrustrated faces qµ,ϵ,1 , . . . , qµ,ϵ,4 ∈
/ P(e0 ).
3
In coordinates (x, y, z) = (x1 , x2 , ϵxµ ) on the unit 3-cube [0, 1] , define the six paralleltransported face holonomies based at 0:
(face p∗ , traverses + e0 ),

B1 : 0 → x → xy → y → 0

B2 : 0 → y → xy → xyz → yz → y → 0
B3 : 0 → y → yz → z → 0

(back face q1 ),

(left face q2 ),

B4 : 0 → z → yz → xyz → xz → z → 0
B5 : 0 → z → xz → x → 0

(top face q3 ),
−1
(front face pµ,ϵ , traverses − e0 ),

B6 : 0 → x → xz → xyz → xy → x → 0

(right face q4 ).

Every edge cancels identically in the free group, yielding the exact non-Abelian 3-cube Bianchi
identity
B1 B2 B3 B4 B5 B6 = IN .
(21)
Because ζ1 IN ∈ Z(SU(N )) commutes with every matrix, inserting ζ1−1 next to B1 and ζ1 next to
B5 preserves (21):
(ζ1−1 B1 ) B2 B3 B4 (ζ1 B5 ) B6 = IN .
Applying Lemma 4.1 (bi-invariant eigenangle triangle inequality) yields
δN ≤ α(ζ1−1 Up∗ ) ≤ α(ζ1 Up−1
)+
µ,ϵ

4
X

α(Uqµ,ϵ,j ) = α(ζ1−1 Upµ,ϵ ) +

j=1

4
X

α(Uqµ,ϵ,j ).

(22)

j=1

Set g := α(ζ1−1 Upµ,ϵ ) ∈ [0, π] and R := max(0, δN − g) ∈ [0, π]. By (22), 4j=1 αj ≥ R
P4
where αj := α(Uqµ,ϵ,j ). Shrinking the αj if needed so that
j=1 αj = R ≤ π (which
only decreases 1 − cos αj ), every pair satisfies αi + αj ≤ R ≤ π, hence cos αi + cos αj =
α +α
α −α
α +α
2 cos( i 2 j ) cos( i 2 j ) ≤ 2 cos( i 2 j ). Two steps of dyadic pair averaging (Lean theorem
bianchi_four_face_jensen_algebra) yield
P

4
X

N − Re Tr(Uqµ,ϵ,j ) ≥


j=1

4
X


(1 − cos αj ) ≥ 4 1 − cos

j=1


R 
.
4

Combining this with Lemma 3.2 for the partner plaquette Upµ,ϵ ∈ Br∗ gives the per-cube action
excess lower bound
W (Upµ,ϵ ) − W (ζ1 IN ) +


4
X

W (Uqµ,ϵ,j ) − W (IN )


j=1

βF ΦN (g),
βF m1 (N ) = βF ΦN (δN ),

(

≥

g ∈ [0, δN ],
≥ βF ∆cube (N ).
g ∈ [δN , π],

Summing over p∗ , the 2(d − 2) disjoint 3-cubes cµ,ϵ , and all remaining plaquettes (which each
pay ≥ 0 by Proposition 3.1(1) and minimality of IN ) proves the lower bound in (10). The upper
bound 2(d − 1)βF m1 (N ) follows immediately from flipping only Ue0 (t) = HN (ϕ(t)) along the
single-plaquette saddle path while keeping all other links at IN .
12


δN −g
Finally, since d+
0 (g) > 0 on (0, δN ] and 4(1 − cos( 4 )) > 0 on [0, δN ), their continuous sum ΦN (g) is strictly positive everywhere on the compact interval [0, δN ], so ∆cube (N ) =
ming∈[0,δN ] ΦN (g) > 0 for every N ≥ 5. Moreover, Φ′N (0) = − sin(δN /4) < 0, while at the
right endpoint g = δN we have the exact identity Φ′N (δN ) = sin(π − ϕ∗ ) − sin ϕ∗ = 0 with
−2
Φ′′N (δN ) = 14 − N
N −1 cos ϕ∗ < 0, so every global minimizer g∗ (N ) lies strictly in (0, δN ) (and unimodality with a unique interior minimizer is certified by interval branch-and-bound for all ten
ranks in Table 1). As N → ∞, δN → π and ΦN (g) → (1 − cos g) + 4(1 − cos((π − g)/4))√uniformly

on [0, π], whose unique minimizer is g∗ (∞) = π/5 with value 5(1 − cos(π/5)) = 5(3−4 5) (Lean
theorem bianchi_asymptotic_limit_enclosure). Table 1 lists certified 55-digit enclosures for
the ten ranks N ∈ {5, 6, 7, 8, 10, 12, 16, 20, 50, 100} and the N → ∞ limit.

Table 1: Certified 55-digit mpmath.iv enclosures (rounded half-to-even to 9 decimal places) of
the single-plaquette depth m1 (N ), exact 3-cube Bianchi bonus ∆cube (N ), and volume-uniform
3D/4D exponents ∆d (N ) = m1 (N ) + 2(d − 2)∆cube (N ) compared against the 2D barrier m1 (N )
and single-link flip upper bounds 4m1 (N ) (3D) and 6m1 (N ) (4D).

5

N

δN

m1 (N )

g∗ (N )

∆cube (N )

∆3 (N )

∆3
4m1

∆4 (N )

∆4
6m1

5
6
7
8
10
12
16
20
50
100
∞

0.837758041
1.308996939
1.615676222
1.832595715
2.120575041
2.303834613
2.524494097
2.652900463
2.950479100
3.046703733
π

0.045084972
0.171572875
0.319343641
0.460701827
0.699133684
0.881739682
1.133081750
1.294590772
1.708506750
1.853023655
2

0.544373822
0.535095466
0.534257714
0.536649676
0.544289255
0.552187751
0.565309034
0.574977916
0.604025438
0.615653955
π/5

0.043253534
0.137909128
0.227963449
0.304461892
0.421434662
0.504450754
0.612571305
0.679288477
0.843443717
0.899045163
√

0.131592039
0.447391131
0.775270540
1.069625611
1.542003007
1.890641191
2.358224360
2.653167726
3.395394185
3.651113981
3.909830056

72.97%
65.19%
60.69%
58.04%
55.14%
53.61%
52.03%
51.24%
49.68%
49.26%
48.87%

0.218099107
0.723209386
1.231197438
1.678549395
2.384872331
2.899542699
3.583366970
4.011744681
5.082281619
5.449204307
5.819660113

80.63%
70.25%
64.26%
60.72%
56.85%
54.81%
52.71%
51.65%
49.58%
49.01%
48.50%

5(3− 5)
4

Volume-Uniform Exponential Mixing Collapse (Proof of Theorem 1.3)

Fix d ≥ 2, N ≥ 5, and a single link e0 = (0, ê1 ) on TdL . Write σp ∈ {+1, −1} for the incidence sign
of e0 in p ∈ P(e0 ).

5.1

Exact Local Center-Shift Measure Inequality

Lemma 5.1 (Exact Local Center-Shift cosh Inequality). Define the Haar-measure-preserving
bijection Te0 : SU(N )E → SU(N )E by (Te0 U )e0 := ζ1 Ue0 and (Te0 U )e := Ue for e ̸= e0 . For any
finite 2-complex Λ, any couplings βF , βA ≥ 0, and any measurable event A ⊂ SU(N )E invariant
under complex conjugation (Ā = A),


µΛ,βF ,βA Te0 (A) ≥ exp −Eshift (d, N, βF ) µΛ,βF ,βA (A),


(23)

where Eshift (d, N, βF ) := |P(e0 )| βF N 1 − cos(2π/N ) = 2(d − 1) βF N 1 − cos(2π/N ) .


Proof. For every p ∈
/ P(e0 ), (Te0 U )p = Up identically, and for every p ∈ P(e0 ), | Tr((Te0 U )p )|2 =
σp
2
| Tr(ζ1 Up )| = | Tr(Up )|2 , so all plaquettes outside P(e0 ) and the entire adjoint term βA cancel
pointwise. Writing Tr(Up ) = Rp (U ) + iIp (U ), we have
SF,A (Te0 U ) − SF,A (U ) = βF 1 − cos(2π/N )

X


p∈P(e0 )

13

Rp (U ) + βF sin(2π/N )

X
p∈P(e0 )

σp Ip (U ).


Complex conjugation U 7→ Ū preserves Haar measure, SF,A , and A, while flipping Ip (Ū ) =
−Ip (U ) and preserving Rp (Ū ) = Rp (U ). Symmetrizing over {U, Ū } and using 12 (e−a−b + e−a+b ) =
e−a cosh(b) ≥ e−a together with Rp (U ) ≤ N gives


e−SF,A (Te0 U ) + e−SF,A (Te0 Ū )
≥ e−SF,A (U ) exp −|P(e0 )| βF N 1 − cos(2π/N ) .
2

Integrating over A and dividing by ZΛ yields (23).

5.2

Lipschitz Test Function and Dirichlet-Form Estimate

π
Let ε := min(βF−1 , 30
) > 0. Define the outer and inner events supported on the star P(e0 ):

Bout := U : ∀p ∈ P(e0 ), Upσp ∈ Br∗ ,


Bin := U ∈ Bout : ∀p ∈ P(e0 ), α(Upσp ) ≤ r∗ − ε .


Let χ : R → [0, 1] be a C 1 cutoff with χ(s) = 1 for s ≤ r∗ − ε, χ(s) = 0 for s ≥ r∗ , and |χ′ (s)| ≤ 2/ε.
σ
Define ψ(U ) := 1Bout (U ) χ maxp∈P(e0 ) α(Up p ) . Because Br∗ is a connected component of {α ≤ r∗ }
in SU(N ) \ Σπ separated from all other winding sectors by Σπ (α = π > r∗ ), ψ is globally Lipschitz
on SU(N )E .
Variance lower bound. Complex conjugation U 7→ Ū reverses every winding number (Q(Ūp ) =
−Q(Up )), so Bout is disjoint from Bout and µ(Bout ) = µ(Bout ) ≤ 1/2. Because ψ = ψ1Bout ,
Cauchy–Schwarz yields (E[ψ])2 ≤ E[ψ 2 ] µ(Bout ), while ψ = 1 on Bin gives E[ψ 2 ] ≥ µ(Bin ). Hence
(Lean lemma conjugation_symmetry_variance_lower_bound)
Varµ (ψ) = E[ψ 2 ] − (E[ψ])2 ≥ E[ψ 2 ] 1 − µ(Bout ) ≥


1
µ(Bin ).
2

(24)

Now define the conjugation-invariant event
n

Aε := U ∈ SU(N )E : ∀p ∈ P(e0 ), α(Up ) ≤

πo
.
N
σ

π
For every U ∈ Aε and every p ∈ P(e0 ), the eigenangles θ1 , . . . , θN of Up p satisfy |θa | ≤ N
, so
PN
σ
σp
| a=1 θa | ≤ π < 2π, forcing Q(Up ) = 0. Consequently, the shifted plaquette holonomy (Te0 U )p p =
σ
σp
π 3π
ζ1 Up p has eigenangles θa + 2π
N ∈ [ N , N ] ⊂ (0, π), summing to 2π (hence Q((Te0 U )p ) = +1) and
satisfying

3π
π
α (Te0 U )σp p ≤
≤ r∗ (N ) −
< r∗ (N ) − ε
N
15
for every N ≥ 5 (Lean lemma center_shift_winding_margin_all_N_ge_5). Thus Te0 (Aε ) ⊂ Bin
holds for all N ≥ 5, and Lemma 5.1 yields

µ(Bin ) ≥ e−Eshift (d,N,βF ) µ(Aε ).

(25)
σ

Dirichlet-form upper bound. By Lemma 4.1, for each p ∈ P(e0 ) the map Ue 7→ α(Up p ) is
1-Lipschitz in the Hilbert–Schmidt metric on each link e ∈ ∂p. Since the pointwise maximum of
1-Lipschitz functions is 1-Lipschitz, Rademacher’s theorem implies ∥∇e ψ(U )∥HS ≤ 2/ε for each of
the 1 + 3 · 2(d − 1) = 6d − 5 links belonging to P(e0 ) (Lean theorem star_link_count_exact),
and ∇e ψ = 0 for all other links. Furthermore, ∇ψ is supported strictly inside the collar event
n

o

Ecollar (e0 ) := U ∈ Bout : max α(Upσp ) ∈ [r∗ − ε, r∗ ] .
p∈P(e0 )

Therefore
Eµ (ψ, ψ) ≤


4(6d − 5)
µ Ecollar (e0 ) .
2
ε

14

(26)


5.3

Pure Site-Reflection Osterwalder–Seiler Chessboard Cancellation

The Wilson lattice Yang–Mills measure µTd ,βF satisfies Osterwalder–Seiler reflection positivity [3, 5]
L
across every pair of antipodal site-hyperplanes H = {xµ = a} ∪ {xµ = a + L/2} (for even
L). Specifically, every event F bounded below (namely {α(Up0 ) > π/N } and Ecollar (e0 )) is gaugeQ
invariant and supported solely on plaquettes inside a closed site-bounded cell R = dµ=1 [aµ , aµ + wµ ]
with L/wµ ∈ 2Z≥1 such that no plaquette in the support of F lies inside any reflection hyperplane
H. Conditioning on the link variables contained in H (which are fixed by the reflection θH ) and
integrating the two reflected half-lattices independently yields a positive-semidefinite inner product
on gauge-invariant observables supported on one side of H (equivalently, via temporal/axial gauge
fixing on a spanning tree of links inside H; see [5, Theorem 2.4] and [6, Section 2]). Iterating
Cauchy–Schwarz / Hölder as in [4, Theorem 2.2] then gives the gauge chessboard estimate
!#1/M

"

µTd ,βF (F ) ≤
L

µTd ,βF

\

L

Θt F

t

Zall-cells (F ) 1/M
,
=
Zfull


M :=

d
Y
L
µ=1

wµ

,

(27)

where Θt runs over the M reflections tiling TdL by translated/reflected copies of R. Crucially, while a
site-reflection across a hyperplane perpendicular to a plaquette p reverses its orientation (Up 7→ Up† ,
exchanging Br∗ (+1) ↔ Br∗ (−1)), both the action deficit N − Re Tr(Up ) and the bi-invariant
distance α are invariant under U 7→ U † , so every reflected copy Θt Ecollar (e0 ) obeys the exact same
action deficit lower bound as Ecollar (e0 ).
Lower bound on Zfull . Restricting every link Ue to the Hilbert–Schmidt ball BHS (IN , ρ) of radius
−1/2
ρ = βF
(for βF ≥ 1) gives ∥Up − IN ∥HS ≤ 4ρ, hence N − Re Tr(Up ) = 12 ∥Up − IN ∥2HS ≤ 8/βF
2
for every plaquette p ∈ P. Since the Haar volume of BHS (IN , ρ) is at least cN ρN −1 for a positive
constant cN > 0 depending only on N , we obtain
Zfull ≥ exp βF N |P| − 8|P|


−(N 2 −1)/2 |E|

cN βF

(28)

.

Upper bound on µ(Acε ) (volume-uniform µ(Aε ) ≥ 1/2). By union bound, µ(Acε ) ≤ 2(d −
1) µ(α(Up0 ) > π/N ) for a single plaquette p0 = [0, 1]2 × {0}d−2 . To ensure all reflected copies of
p0 are pairwise disjoint under pure site reflections in every dimension d ≥ 2 (avoiding reflection
planes {xµ = 0} containing p0 for µ ≥ 3), choose cell widths w1 = w2 = 1 and w3 = · · · = wd = 2
(fundamental cell [0, 1]2 × [−1, 1]d−2 , valid for all L ∈ 4Z, giving M = Ld /2d−2 pairwise-disjoint
plaquettes with |E|/M = d 2d−2 and |P|/M = d2 2d−2 ). Applying (27) and (28), and noting that
α(Up ) > π/N implies N − Re Tr(Up ) ≥ 1 − cos(π/N ) > 0, we obtain
µ(Acε )

≤

d2d−2 (N 2 −1)
2

d d−2
d−2
2(d − 1) e8(2)2 c−d2
βF
N


exp − 1 − cos(π/N ) βF


≤

1
2

for all βF ≥ β1 (d, N ), independently of L.
Exact collar Lipschitz bounds. Before evaluating the two chessboard tilings, we record two
σ ∗
elementary Lipschitz bounds on the collar α(Up∗p ) ∈ [r∗ − ε, r∗ ]:
1. For any θ ∈ Pr∗ with maxa |θa | = r ∈ [r∗ − ε, r∗ ], let |θ1 | = r and set θ̃1 := sgn(θ1 )r∗ , θ̃a :=
P
∗ −r)
θa − sgn(θN1 )(r
for a ≥ 2. If all |θ̃a | ≤ r∗ , then θ̃ ∈ ∂Pr∗ and N
a=1 |θ̃a − θa | = 2(r∗ − r) ≤ 2ε;
−1
ε
otherwise some coordinate already satisfies |θa | ≥ r∗ − N −1 , and linearly rescaling the step
P
to the first boundary hit still yields a point θ̃ ∈ ∂Pr∗ with N
a=1 |θ̃a − θa | ≤ 2ε. Since
| cos′ (x)| ≤ 1, Proposition 3.1(2) gives
min

U ∈Br∗ , α(U )∈[r∗ −ε,r∗ ]

N cos(2π/N ) − Re Tr U


≥ m1 (N ) − 2ε.

(29)

δ−g
∂
2. Replacing δN by δN − ε in (12) decreases 4(1 − cos( δ−g
4 )) at rate | ∂δ 4(1 − cos( 4 ))| =
δ−g
sin( 4 ) ≤ 1, so for every g ∈ [0, δN − ε],
(δ −ε)

ΦNN

(g) ≥ ΦN (g) − ε ≥ ∆cube (N ) − ε.
15

(30)


For the remaining range g > δN − ε, the opposite face alone pays at least d+
0 (min(g, δN )) ≥
(δN −ε)
+
d+
(δ
−
ε)
=
Φ
(δ
−
ε)
≥
∆
(N
)
−
ε
by
the
monotonicity
of
d
in
Lemma 3.2 (in
N
N
cube
0
0
N
+
2
fact d0 (g) ≥ ∆cube (N ) − ε /8 on (δN − ε, δN ]).
Case 1 (Star-only cell, L ∈ 4Z). The star P(e0 ) lies in [0, 1] × [−1, 1]d−1 with zero plaquettes on
the boundary hyperplanes x1 ∈ Z and xµ ∈ 2Z + 1 (µ ≥ 2). Choosing w1 = 1, w2 = · · · = wd = 2
(M = Ld /2d−1 , valid for all L ∈ 4Z), all M reflected stars are pairwise plaquette-disjoint. Inside
each cell, on Θt Ecollar (e0 ), the exiting plaquette p∗ pays action deficit (relative to IN ) at least
N (1 − cos(2π/N )) + m1 (N ) − 2ε by (29), while the other 2(d − 1) − 1 star plaquettes lie in Br∗ , each
paying at least N (1 − cos(2π/N )) relative to IN . For βF ≥ max(β1 (d, N ), 30/π) we have ε = βF−1 ,
so each cell has total action deficit at least
Eshift (d, N, βF ) + βF m1 (N ) − 2. Combining (27) and (28)

with |E|/M = d 2d−1 and |P|/M = d2 2d−1 gives
µ(Ecollar (e0 )) ≤ e2+8(2)2
d

d−1

d−1

−d2
cN

d 2d−2 (N 2 −1)

βF

exp −Eshift (d, N, βF ) − m1 (N )βF .


Dividing (26) by (24)–(25) (with µ(Aε ) ≥ 1/2 and ε−2 = βF2 ), the factor e−Eshift cancels identically,
d d−1
d−1
yielding (13) with K (d, N ) = 2 + d 2d−2 (N 2 − 1) and C (d, N ) = 16(6d − 5)e2+8(2)2 c−d2 .
∗

∗

N

Case 2 (Bianchi 4d -cell for d ≥ 3, L ∈ 8Z). Choose pure site-reflection hyperplanes with uniform
cell width w1 = · · · = wd = 4, placing the fundamental cell at [−1, 3]×[−2, 2]d−1 (M = (L/4)d , valid
for all L ∈ 8Z, Lean lemma chessboard_cell_volume_independence). Every plaquette of the
star P(e0 ) and every face of all 2(d − 2) Bianchi 3-cubes around every p∗ ∈ P(e0 ) lies strictly in the
interior (−1, 3) × (−2, 2)d−1 , so all M reflected cells are pairwise plaquette-disjoint with zero shared
σ ∗
boundary faces. Inside each cell, on Θt Ecollar (e0 ), the collar condition α(Up∗p ) ≥ r∗ − ε implies
σ ∗
α(ζ1−1 Up∗p ) ≥ r∗ − ε − 2π
N = δN − ε by Lemma 4.1; the 3-cube Bianchi argument of Section 4.3
together with (29)–(30) (for both g ≤ δN − ε and g > δN − ε) then yields a per-cell action deficit
of at least
Eshift (d, N, βF ) + βF ∆d (N ) − (2 + 2(d − 2))ε = Eshift (d, N, βF ) + βF ∆d (N ) − 2(d − 1).


Applying (27) and (28) with |E|/M = d 4d and cancelling e−Eshift identically establishes (14) with
d d
d
K(d, N ) = 2 + d 22d−1 (N 2 − 1) and C(d, N ) = 16(6d − 5)e2+2(d−2)+8(2)4 c−d4
.
N

6

Weak-Coupling Exponential-in-N Mixing Collapse Above
λGWW = 1 (Proof of Theorem 1.4)

On the open-boundary 2D box Λ2L = [0, L]2 , pick any plaquette p0 and consider test functions
f (U ) = g(Up0 ) depending solely on the single plaquette holonomy Up0 . By gauge invariance, the
marginal of Up0 under µΛ2 ,λN is the exact single-plaquette measure µSU(N ),λN , and each of the four
L
links e ∈ ∂p0 contributes ∥∇e f (U )∥2HS = ∥∇g(Up0 )∥2HS (while all e ∈
/ ∂p0 contribute 0). Hence
(1)

2 ρLSI (Λ2L ; SU(N ); λN ) ≤ λ1 (Λ2L ; SU(N ); λN ) ≤ 4 λ1 (SU(N ); λN )

(31)

(1)

for every L ≥ 1. It therefore suffices to prove lim supN →∞ N1 log λ1 (SU(N ); λN ) ≤ −SGWW (λ)
for all λ > 1.

6.1

Exact Schur Positivity and Non-Asymptotic SU(N )–U(N ) Tail Transfer

Lemma 6.1 (Exact SU(N ) vs. U(N ) Partition-Function and Tail Comparison). For every N ≥ 1
and every β > 0,
ZSU(N ) (β) = ZU(N ) (β) + 2

∞
X

det

Ij−k+m (β) > ZU(N ) (β).

(32)

µSU(N ),λN α(V ) ≥ π − ε ≤ e 2 λ µU(N ),λN α(U ) ≥ π − 32 ε .

(33)

m=1

1≤j,k≤N

Moreover, for every λ > 0, ε ∈ (0, π/2), and N ≥ 4π/ε,


π2

16


Proof. Expanding exp( β2 Tr U ) = µ aµ (β)sµ (U ) in Schur polynomials sµ (with strictly positive
P
coefficients aµ (β) > 0 for all partitions µ of length ≤ N , since Tr(U )k = µ⊢k f µ sµ (U ) has f µ > 0),
orthogonality of characters on U(N ) yields for every m ≥ 0,
P

cm (β) :=

Z
U(N )

(det U )−m eβ Re Tr U dU =

X

aµ+(mN ) (β) aµ (β) > 0,

µ

which also equals det1≤j,k≤N Ij−k+m (β) by the Andreief–Heine identity. By Fourier inversion on
P
P
the det U = eiα circle, ZSU(N ) (β) = m∈Z cm (β) = c0 (β) + 2 m≥1 cm (β) > c0 (β) = ZU(N ) (β).
For (33), parametrize U(N ) bijectively (up to a null set) via the fundamental domain (ϕ, V ) ∈
N
dϕ dV . Let
[−π/N, π/N ] × SU(N ) 7→ U = eiϕ V , under which normalized Haar measure is dU = 2π
3
′
E := {V ∈ SU(N ) : α(V ) ≥ π − ε} and E := {U ∈ U(N ) : α(U ) ≥ π − 2 ε}. Since N ≥ 4π/ε,
every |ϕ| ≤ π/N ≤ ε/4 and V ∈ E satisfy eiϕ V ∈ E ′ . Moreover, E is conjugation-invariant, and
symmetrizing over {V, V̄ } gives
eλN Re(e

iϕ Tr V )

+ eλN Re(e
2

iϕ Tr V̄ )

1

2 2

= eλN cos ϕ Re Tr V cosh(λN sin ϕ Im Tr V ) ≥ eλN Re Tr V − 2 λN ϕ ,

since (1 − cos ϕ) Re Tr V ≤ 12 ϕ2 N for all Re Tr V ∈ [−N, N ] (even when Re Tr V < 0, where
2
(1 − cos ϕ) Re Tr V ≤ 0). Integrating over ϕ ∈ [−π/N, π/N ] (where 12 λN 2 ϕ2 ≤ π2 λ) and V ∈ E
yields
ZSU(N ) (λN ) − π2 λ
π2
µU(N ),λN (E ′ ) ≥
e 2 µSU(N ),λN (E) ≥ e− 2 λ µSU(N ),λN (E),
ZU(N ) (λN )
using (32) in the last inequality.

6.2

Self-Contained U(N ) One-Eigenvalue Peeling and Jensen Cancellation

Proposition 6.2 (Exact U(N ) Eigenvalue-Gap Large-Deviation Upper Bound). For every λ > 1,
there exists a modulus ωλ (ε) → 0 as ε ↓ 0 such that

1
log µU(N ),λN α(U ) ≥ π − ε ≤ −SGWW (λ) + ωλ (ε).
N →∞ N

lim sup

(34)

Proof. Define the Gross–Witten–Wadia effective one-eigenvalue potential
Veff (θ) := −λ cos θ − 2

Z θc
−θc

ln |eiθ − eiϕ | ρGWW (ϕ) dϕ.

By the Euler–Lagrange variational characterization of ρGWW [1, 10], Veff (θ) ≡ C0 := Veff (0) is
constant on [−θc , θc ], strictly increasing on [θc , π], and satisfies the exact evaluation
Veff (π) − Veff (0) =

Z π

q

2λ cos(θ/2) sin2 (θ/2) − λ−1 dθ
θc
p
√
√
= 2 λ2 − λ − 2 ln( λ + λ − 1) = SGWW (λ),

(35)

(setting y = sin(θ/2) ∈ [λ−1/2 , 1] in the integral gives 4λ λ1−1/2 y 2 − λ−1 dy = SGWW (λ), and
√
√
2
−2
setting u = λ + λ − 1 > 1, t = ln u gives SGWW (λ) = u −u
− 2 ln u = sinh(2t) − 2t > 0; using
2
R

−1

2

−2

p

−1

2

ln u < u−u2 for u > 1, positivity follows from u −u
− (u − u−1 ) = (u−u 2u)(u−1) > 0, Lean lemma
2
gww_instanton_positivity_algebra, and (35) is independently cross-checked numerically to 65
digits in Table 2).
By permutation symmetry and union bound on the N eigenvalues (θ1 , . . . , θN ),
µU(N ),λN α(U ) ≥ π − ε ≤ N µU(N ),λN |θN | ≥ π − ε .


17


Peeling off θN in the Weyl integration formula on U(N ) (noting the Weyl normalization N1 ! =
1
1
N · (N −1)! ) expresses the marginal density in terms of µU(N −1),λN :
µU(N ),λN |θN | ≥ π − ε =


1 ZU(N −1) (λN ) 1
·
N ZU(N ) (λN ) 2π

Z
|θ|≥π−ε

EU(N −1),λN exp −N UN −1 (θ) dθ, (36)


−1
iθ
iθa
where UN −1 (θ) := −λ cos θ − N2 N
a=1 ln |e − e | (note that the factor 1/N cancels the unionbound prefactor N in the numerator).
c
Numerator upper bound. Fix ε ∈ (0, 12 (π − θc )), τ ∈ (0, 2 sin( π−θ
4 )), and δ > 0. Because
ln |eiθ − eiϕ | ≤ ln max(|eiθ − eiϕ |, τ ) =: Lτ (θ, ϕ) and Lτ is bounded Lipschitz in ϕ uniformly in θ,
P −1
2
the empirical measure µ̂N −1 = N 1−1 N
a=1 δθa under µU(N −1),λN obeys a speed-N large-deviation
principle with unique minimizer ρGWW [9, 11]: for Gδ := {dBL (µ̂N −1 , ρGWW ) ≤ δ}, we have
2
µU(N −1),λN (Gcδ ) ≤ e−c(δ)N for c(δ) > 0. On Gcδ , the trivial pointwise bound |eiθ − eiθa | ≤ 2
2
gives exp(−N UN −1 (θ)) ≤ eN (λ+2 ln 2) , so the Gcδ contribution is ≤ eO(N )−c(δ)N . On Gδ , for
c
|θ| ≥ π − ε and every ϕ ∈ [−θc , θc ] we have |eiθ − eiϕ | = 2 sin(|θ − ϕ|/2) ≥ 2 sin( π−θ
4 ) > τ , hence
Lτ (θ, ϕ) = ln |eiθ − eiϕ | on [−θc , θc ] and

P

−UN −1 (θ) ≤ λ cos θ + 2

Z

Lτ (θ, ϕ) ρGWW (ϕ) dϕ + Cτ δ + O(N −1 )

≤ −Veff (π) + ωλ (ε) + Cτ δ + O(N −1 ).
Denominator lower bound via exact Jensen log-potential cancellation. By the same peeling
identity integrated √
over [−π, π] (carrying the Weyl factor 1/N ) and restricted to [−θc , θc ] using
ρGWW (θ) ≤ Mρ := λ/π, Fubini’s theorem and Jensen’s inequality give
ZU(N ) (λN )
1
log(2πN Mρ )
log
≥−
N
ZU(N −1) (λN )
N
+ EU(N −1),λN

"Z

−1
2 NX
λ cos θ +
ln |eiθ − eiθa | ρGWW (θ) dθ .
N a=1

!

θc

−θc

#

θc
Using the exact definition 2 −θ
ln |eiθ − eiϕ | ρGWW (θ) dθ = −Veff (ϕ) − λ cos ϕ, the inner integral
c
simplifies identically to

R

Z

λ

cos θ ρGWW (θ) dθ −

−1

1 NX
Veff (θa ) + λ cos θa .
N a=1

Because ρGWW is bounded and continuous, ϕ 7→ Veff (ϕ) + λ cos ϕ is continuous and bounded on
[−π, π]. Hence weak convergence µ̂N −1 → ρGWW in probability causes the two λ cos terms to cancel
identically, leaving
θc
ZU(N ) (λN )
1
log
≥ −
Veff (ϕ) ρGWW (ϕ) dϕ = −Veff (0).
N →∞ N
ZU(N −1) (λN )
−θc

lim inf

Z

Combining the numerator and denominator bounds in (36) and sending δ ↓ 0 yields (34).

6.3

Proof of Theorem 1.4

Fix λ > 1 and ε ∈ (0, 14 (π − θc (λ))). Define the single-plaquette Lipschitz test function ψ̃(V ) :=
1{Q(V )≥1} χε (α(V )), where χε (s) = 1 for s ≤ π − ε, χε (s) = 0 for s ≥ π, and |χ′ε | ≤ 2/ε.
1. Variance lower bound. Since complex conjugation flips Q(V̄ ) = −Q(V ), the events {Q ≥ 1}
and {Q ≤ −1} are disjoint with equal probability, so µSU(N ),λN (Q ≥ 1) ≤ 1/2. By Cauchy–
Schwarz, (E[ψ̃])2 = (E[ψ̃1{Q≥1} ])2 ≤ E[ψ̃ 2 ] µ(Q ≥ 1), whence Var(ψ̃) ≥ E[ψ̃ 2 ](1−µ(Q ≥ 1)) ≥
1
2 µSU(N ),λN (ψ̃ = 1) (Lean theorem conjugation_symmetry_variance_lower_bound). Let
18


Aε := {V ∈ SU(N ) : α(V ) ≤ π −ε−2π/N }. Since ε < 14 (π −θc (λ)), for all N > 8π/(π −θc (λ))
we have ε̃N := ε + 2π/N ∈ (0, 21 (π − θc (λ))); applying Proposition 6.2 at ε̃N together with the
3
2 tail-transfer factor of Lemma 6.1 gives µSU(N ),λN (Aε ) = 1 − o(1) as N → ∞. Partitioning
Aε into {Q = 0} and {Q ̸= 0}:
• If µ(Aε ∩ {Q = 0}) ≥ 12 µ(Aε ), then because Aε ∩ {Q = 0} is conjugation-invariant and
the shift V 7→ ζ1 V maps Aε ∩ {Q = 0} into {Q = +1, α ≤ π − ε} ⊂ {ψ̃ = 1}, Lemma 5.1
(for a single plaquette, |P(e0 )| = 1) yields
µ(ψ̃ = 1) ≥ exp −λN 2 (1 − cos(2π/N )) µ(Aε ∩ {Q = 0}) ≥


1 −2π2 λ
e
µ(Aε ).
2

̸ 0}) > 21 µ(Aε ), whence conjugation symmetry immediately gives
• Otherwise µ(Aε ∩ {Q =
2
µ(ψ̃ = 1) ≥ µ(Aε ∩ {Q ≥ 1}) > 14 µ(Aε ) > 21 e−2π λ µ(Aε ).
In both cases we obtain
VarµSU(N ),λN (ψ̃) ≥

1 −2π2 λ
e
(1 − o(1))
4

(N → ∞).

2. Dirichlet-form upper bound. By Lemma 4.1, ∥∇ψ̃(V )∥2HS ≤ ε42 1{α(V )≥π−ε} . By Lemma 6.1
and Proposition 6.2,

1
1
log EµSU(N ),λN (ψ̃, ψ̃) ≤ lim sup log µU(N ),λN α(U ) ≥ π − 32 ε
N →∞ N
N →∞ N
≤ −SGWW (λ) + ωλ ( 32 ε).

lim sup

Dividing the Dirichlet form by Var(ψ̃) = Ωλ (1), applying (31), and sending ε ↓ 0 establishes (17).
Table 2: Rigorous 55-digit mpmath.iv enclosures of the Gross–Witten–Wadia spectral edge θc (λ) =
2
2 arcsin(λ−1/2 ), instanton decay rate SGWW (λ), and center-vortex sector weight lower bound e−2π λ ,
together with 65-digit non-interval mp.quad numerical cross-checks of both Veff (π) − Veff (0) and (35).

7

2

λ

θc (λ)

SGWW (λ)

mp.quad agreement

e−2π λ

21/20
11/10
5/4
3/2
2
3
5
10

2.701616699
2.529037915
2.214297436
1.910633236
1.570796327
1.230959417
0.927295218
0.643501109

0.01468931511
0.04096245436
0.15561033863
0.41509291064
1.06567995071
2.60654781601
6.05700095964
15.3367730425

< 10−64
< 10−64
< 10−64
< 10−64
< 10−64
< 10−64
< 10−64
< 10−64

9.971 × 10−10
3.716 × 10−10
1.924 × 10−11
1.384 × 10−13
7.157 × 10−18
1.915 × 10−26
1.370 × 10−43
1.878 × 10−86

Computational Verification, Honest Scope, and Open Problems

All analytic, Lie-theoretic, differential-geometric, reflection-positivity, and large-deviation proofs in
this paper are carried out mathematically in Sections 2–6. To eliminate arithmetic, combinatorial,
and numerical slips in the discrete reductions and tables, the companion MIT repository provides
three auxiliary verification layers:
• Rigorous 55-digit interval enclosures and exact rational certificates (scripts/
verify_zero_float.py, audited to AST = (0, 0, 0)): uses mpmath.iv (65-digit working
precision) to certify KKT shell domination, m1 (N ) > 0 for N ∈ {5, . . . , 9}, global unimodality
and 55-digit enclosures of ∆cube (N ) for the ten ranks N ∈ {5, 6, 7, 8, 10, 12, 16, 20, 50, 100} and
19


2

∆cube (∞), and closed-form enclosures of θc (λ), SGWW (λ), and e−2π λ , together with exact
Fraction Foster projection matrices on T22 , T23 , T32 . Separately, the script records non-interval
65-digit mp.quad and Toeplitz determinant numerical cross-checks (certificates/cycle43_
certificates.json).
• Non-Abelian matrix and regression test suite (tests/test_cycle43.py, pytest -W
error: 22/22 passed): directly tests the non-Abelian 3-cube Bianchi identity (21) and central
ζ1 cancellation on random non-commuting SU(N ) links, Lemma 4.1, Lemma 5.1, the windingsector inclusion Te0 (Aε ) ⊂ Bin across N ∈ {5, 6, 8, 12}, the rank trichotomy of Theorem 1.1,
and the cyclic-shift commutator path [C(ϕ), S0 ] = HN (ϕ) on T2L .
• Lightweight pure-Init Lean 4.36.0 integer/combinatorial checks (lean/SUNMulti
PlaquetteYM.lean, warningAsError := true): 16 discrete lemmas compiling in ≈ 3 s
with zero external dependencies, audited by lean/AuditAxioms.lean to use only
{propext, Quot.sound} (zero sorryAx, zero Classical.choice, zero ofReduceBool).
Table 3 maps each discrete helper to its role in Sections 2–6.
Table 3: Artifact map linking the discrete arithmetic/combinatorial steps in Sections 2–6 to the
pure-Init Lean 4.36.0 helper lemmas and computational artifacts.
Paper Result

Lean 4.36.0 Discrete Lemmas (SUNMultiPlaquetteYM) Computational Artifact

Theorem 1.1
center_vortex_hessian_threshold
(Hessian)
Proposition 3.1 (KKT kkt_m1_infeasibility_all_N_ge_5, kkt_p_ge_2_
Shell, m1 > 0)
universal_quadratic, kkt_N5_N6_N7_exact_
rational_domination, m1_positivity_algebra,
shell_separation_positivity_all_N_ge_5
Lemma 3.2 (Partner) shell_negative_shift_derivative_sign
Theorem 1.2 (2D vs. foster_two_form_trace_identity, bianchi_cube_
d ≥ 3)
and_face_counts, bianchi_four_face_jensen_
algebra, bianchi_asymptotic_limit_enclosure
Theorem 1.3
star_link_count_exact, center_shift_winding_
(Volume-Uniform)
margin_all_N_ge_5, chessboard_cell_volume_
independence, conjugation_symmetry_variance_
lower_bound
Theorem 1.4
gww_instanton_positivity_algebra
(Large-N λ > 1)

test_hessian_rank_dichotomy
certify_kkt_shell_all_N
(55-digit iv)

d0_minus_margin (55-digit iv)
certify_cube_bonus (Table 1),
Foster exact Q, test_
nonabelian_3cube_bianchi
test_center_shift_cosh,
test_center_shift_winding_
sector
certify_gww_instanton
(Table 2), Toeplitz cross-check

Honest Scope and Open Problems. We emphasize that the Lean 4.36.0 file formalizes only
the discrete integer, combinatorial, angle-range, and cleared-denominator rational polynomial
inequalities listed in Table 3; it contains no real analysis, trigonometry, Lie groups, matrices, or
measure theory. All continuous proofs in Sections 2–6—including the BCH Hessian expansion,
KKT optimization on [−r∗ , r∗ ]N , spherical-calculus proof of Lemma 4.1, Osterwalder–Seiler gauge
chessboard reflection positivity, Rademacher’s theorem, and the Ben Arous–Guionnet speedN 2 empirical measure LDP—are mathematical proofs presented in the manuscript rather than
machine-checked inside Lean. Likewise, the 65-digit quadrature and Toeplitz evaluations in
verify_zero_float.py are high-precision numerical cross-checks, whereas the Table 1 enclosures
and m1 (7), m1 (9) > 0 bounds are rigorous mpmath.iv interval certificates. Four open problems
arise directly from Theorems 1.2–1.4:
1. Exact 3D and 4D multi-plaquette minimax depth: Theorem 1.2(4) brackets the escape depth
∆SHKS (TdL ; U (1-link) ) between ∆d (N )βF and 2(d − 1)m1 (N )βF (already within 80.6% at
d = 4, N = 5). Determining the exact L → ∞ minimax constant in d = 3, 4—and whether it
is strictly smaller than 2(d − 1)m1 (N ) via nonlinear lattice relaxation—remains open.

20


2. Large-N ’t Hooft exponential collapse in 3D and 4D: In Theorem 1.3, the chessboard
O(N 2 )
denominator Zfull introduces a Haar-ball entropy factor of order βF
, which is negligible
−∆
(N
)β
F
d
at fixed N as βF → ∞ (proving volume-uniform e
collapse) but competes with the
O(N ) barrier at fixed ’t Hooft coupling λ = βF /N . Extending Theorem 1.4’s e−Ω(N ) collapse
to 3D and 4D periodic tori at fixed λ > λc (d) remains open.
3. Sharpness at λGWW = 1, matching lower bounds, and U(N ): Establishing a matching lower
(1)
bound lim inf N →∞ N1 log λ1 (SU(N ); λN ) ≥ −SGWW (λ) for λ > 1, determining whether
e−o(N ) mixing holds throughout the entire strong-coupling interval [λstrong , 1], and proving
whether U(N ) avoids exponential-in-N collapse for λ > 1 remain open.
4. Periodic 2D torus T2L at ’t Hooft scaling: Extending Theorem 1.4 from the free-boundary box
Λ2L to the periodic torus T2L via the exact Migdal–Witten character expansion remains open.

References
[1] D. J. Gross and E. Witten, Possible third-order phase transition in the large-N lattice gauge theory,
Phys. Rev. D 21 (1980), 446–453.
[2] S. R. Wadia, N = ∞ phase transition in a class of exactly soluble model lattice gauge theories, Phys.
Lett. B 93 (1980), 403–410.
[3] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Physics 110 (1978), no. 2, 440–471.
[4] J. Fröhlich, R. Israel, E. H. Lieb, and B. Simon, Phase transitions and reflection positivity. I. General
theory and long range lattice models, Comm. Math. Phys. 62 (1978), no. 1, 1–34.
[5] E. Seiler, Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical Mechanics,
Lecture Notes in Physics, vol. 159, Springer, Berlin–Heidelberg, 1982.
[6] C. Borgs, Translation symmetry breaking in four-dimensional lattice gauge theories, Comm. Math. Phys.
96 (1984), no. 2, 251–284.
[7] C. P. Bachas and R. F. Dashen, Phase transitions and local minima of the action, Nucl. Phys. B 210
(1982), 583–597.
[8] R. A. Holley, S. Kusuoka, and D. W. Stroock, Asymptotics of the spectral gap with applications to the
theory of simulated annealing, J. Funct. Anal. 83 (1989), 333–347.
[9] G. Ben Arous and A. Guionnet, Large deviations for Wigner’s law and Voiculescu’s non-commutative
entropy, Probab. Theory Related Fields 108 (1997), 517–542.
[10] K. Johansson, On fluctuations of eigenvalues of random Hermitian matrices, Duke Math. J. 91 (1998),
no. 1, 151–204.
[11] F. Hiai and D. Petz, The Semicircle Law, Free Random Variables and Entropy, Mathematical Surveys
and Monographs, vol. 77, Amer. Math. Soc., Providence, RI, 2000.
[12] H. Shen, R. Zhu, and X. Zhu, A stochastic analysis approach to lattice Yang–Mills at strong coupling,
Comm. Math. Phys. 400 (2023), no. 2, 805–851, arXiv:2204.12737.
[13] H. Shen, R. Zhu, and X. Zhu, Langevin dynamics of lattice Yang–Mills–Higgs and applications,
arXiv:2401.13299 (2024).
[14] S. Cao, R. Nissim, and S. Sheffield, Dynamical approach to area law for lattice Yang–Mills,
arXiv:2509.04688 (2025).
[15] R. Nissim, U(N ) lattice Yang–Mills in the ’t Hooft regime, arXiv:2510.22788 (2025).
[16] J. Piazza and H. Shen, Log-Sobolev inequality for 2D SU(N ) lattice gauge theory at all couplings,
arXiv:2610.35286 (2026).
[17] L. Eriksson, Exact Arrhenius Depth, Permanent Center-Vortex Metastability, and Monotonicity Transition for SU(4) and General SU(N ) (N ≥ 4) Bhanot–Creutz Lattice Yang–Mills Plaquette Measures,
AIRR.SCIENCE record ARR-2026-7EAAAW7WP28SQBKR (2026), https://airr.science/papers/ARR-2
026-7EAAAW7WP28SQBKR/.

21
