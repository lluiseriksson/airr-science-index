# Exact Non-Perturbative Bounds for Lattice Yang-Mills Gluon Energy-Momentum Tensor Correlators: All-Coupling O_h Shear-Bulk Reflection-Positivity Duality, Exact SU(2) Cylinder Transport Plateaus, and 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3H770BK65K8ZPTKR/](https://airr.science/papers/ARR-2026-3H770BK65K8ZPTKR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3H770BK65K8ZPTKR/ARR-2026-3H770BK65K8ZPTKR-v1.pdf](https://airr.science/papers/ARR-2026-3H770BK65K8ZPTKR/ARR-2026-3H770BK65K8ZPTKR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3H770BK65K8ZPTKR` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills energy-momentum tensor, shear and bulk viscosity correlators, O_h cubic reflection-positivity duality, Meyer-Kubo transport plateau, Turan Bessel log-concavity, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.08/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731196](https://doi.org/10.5281/zenodo.24731196) · **ARK:** [ark:/77985/a1arr20263h770bk65k8zptkr.v1](https://n2t.net/ark:/77985/a1arr20263h770bk65k8zptkr.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice Yang-Mills Gluon Energy-Momentum Tensor Correlators: All-Coupling O_h Shear-Bulk Reflection-Positivity Duality, Exact SU(2) Cylinder Transport Plateaus, and 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-3H770BK65K8ZPTKR (v1). https://airr.science/papers/ARR-2026-3H770BK65K8ZPTKR/ https://doi.org/10.5281/zenodo.24731196

```bibtex
@article{arr_2026_3h770bk65k8zptkr,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice Yang-Mills Gluon Energy-Momentum Tensor Correlators: All-Coupling O_h Shear-Bulk Reflection-Positivity Duality, Exact SU(2) Cylinder Transport Plateaus, and 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3H770BK65K8ZPTKR (v1)},
  url     = {https://airr.science/papers/ARR-2026-3H770BK65K8ZPTKR/},
  doi     = {10.5281/zenodo.24731196},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for time-separated gluon energy-momentum tensor (EMT) correlators in SU(N) lattice Yang-Mills theory and QCD (N >= 2). First, on any even 4D torus at arbitrary coupling beta >= 0 in pure-gauge Wilson Yang-Mills theory, cubic O_h decomposition into bulk (A_1^+, 0^{++}) and shear (E^+, 2^{++}) channels with Osterwalder-Seiler link-reflection positivity proves C_bulk^sp(t) = 3(a(t)+2b(t)) >= 0, C_shear^sp(t) = 2(a(t)-b(t)) >= 0, zero cross-correlation, -a(t)/2 <= b(t) <= a(t), exact duality C_bulk^sp(t) + 3 C_shear^sp(t) = 9 a(t), monotonicity, log-convexity, and a three-sector transport-subtracted Meyer-Kubo midpoint ceiling separating the Perron-Frobenius vacuum gap M_alpha^vac > 0 from O(e^{-E_1 N_tau}) excited-to-excited thermal transitions. Second, on the periodic SU(2) temporal gauge cylinder, exact Peter-Weyl / Clebsch-Gordan character expansion solves both C_{1/2} and C_1, exposing a strictly positive finite-temperature zero-frequency transport plateau C_1^plat > 0; a self-contained Chu-Vandermonde proof of strict Bessel log-concavity I_n^2 > I_{n-1} I_{n+1} proves the vacuum-gap Kubo midpoint inequality and exact Casimir mass-ratio flow M_1/M_{1/2}: 2 -> 8/3. Third, in 4D Yang-Mills and dynamical staggered QCD (kappa_QCD > 0), Bakry-Emery LSI yields explicit all-t correlator ceilings and quadratic estimator concentration for O_shear(t) and O_bulk^ctr(t). All 22 benchmark rows are certified at true 140-digit precision and formally verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE YANG–MILLS
GLUON ENERGY–MOMENTUM TENSOR CORRELATORS: ALL-COUPLING
Oh SHEAR–BULK REFLECTION-POSITIVITY DUALITY, EXACT SU(2)
CYLINDER TRANSPORT PLATEAUS, AND 4D BAKRY–ÉMERY
CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for time-
separated gluon energy–momentum tensor (EMT) correlators in SU(N) lattice Yang–Mills theory
and QCD (N ≥2).
First, on any even 4D torus T3
Ns × TNτ at arbitrary coupling β ≥0 in
pure-gauge Wilson Yang–Mills theory, decomposing the three spatial plaquette slices (e1, e2, e3)
into the cubic Oh irreducible bulk (A+
1 , 0++) channel bEB(t) and shear (E+, 2++) channel bSsp
12(t)
together with Osterwalder–Seiler link-reflection positivity proves Csp
bulk(t) = 3(a(t) + 2b(t)) ≥
0, Csp
shear(t) = 2(a(t) −b(t)) ≥0, zero cross-correlation, the universal plane-correlation win-
dow −1
2a(t) ≤b(t) ≤a(t), exact duality Csp
bulk(t) + 3 Csp
shear(t) = 9 a(t), monotonicity and log-
convexity, and a three-sector transport-subtracted Meyer–Kubo midpoint ceiling Csp
α (Nτ/2) −
w(α)
0
≤sech(M vac
α Nτ/2)w(α)
vac + w(α)
th
separating the strictly positive Perron–Frobenius vacuum gap
M vac
α
> 0 from excited-to-excited thermal transitions w(α)
th
= O(e−E1Nτ ). Second, on the periodic
SU(2) temporal gauge cylinder (Nτ ≥2 even, β > 0), exact Peter–Weyl / Clebsch–Gordan character
expansion yields closed all-coupling series for the fundamental C1/2(t; β, Nτ) and center-invariant
adjoint C1(t; β, Nτ) correlators, revealing a strictly positive finite-temperature zero-frequency trans-
port plateau Cplat
1
(β, Nτ) =
1
27(1 −c1(β)Nτ /Zcyl(β, Nτ)) > 0; a self-contained Chu–Vandermonde
proof of strict Bessel log-concavity In(β)2 > In−1(β)In+1(β) prevents excited-to-excited gap col-
lapse, establishing the exact vacuum-gap transport-subtracted Kubo midpoint inequality at ev-
ery β > 0 and Casimir mass-ratio flow from limβ→0+ M1/M1/2 = 2 to limβ→∞M1/M1/2 = 8/3
(with M1(β) > 2M1/2(β) for all β > 0). Third, in 4D Yang–Mills and dynamical staggered QCD
(κQCD > 0, even Ns, Nτ ≥4), Bakry–Émery logarithmic Sobolev inequalities yield explicit all-t
correlator ceilings |Csp
shear(t)| ≤
24
NN3
s κQCD and |Csp
bulk(t)| ≤
48
NN3
s κQCD , together with explicit vari-
ances and Herbst concentration for the time-separated quadratic estimators bOshear(t) and bOctr
bulk(t)
(scaling as O(1/(N 2N 3
s )), O(1/(N 2V )), and Θ(N 2V ) at fixed γ < 1/48 with Nf(m + 1)/(2Nm2)
bounded away from 1
2 −24γ). All 22 discrete benchmark rows are certified at true 140-digit interval
precision (zero black-box special functions, zero quadrature) and verified in standalone zero-axiom
Lean 4.36.0.
1. Introduction
Time-separated Euclidean correlators of the gluon energy–momentum tensor (EMT) encode the
bulk (0++) and shear (2++) glueball spectra as well as the Kubo transport coeﬀicients—shear and
bulk viscosities—of hot Yang–Mills plasma [9, 7, 3, 4, 5]. A central obstacle in lattice viscosity
studies is separating the zero-frequency thermal transport contribution from the vacuum-gapped
and excited-to-excited spectral contributions at the temporal midpoint t = Nτ/2, while simultane-
ously controlling the signal-to-noise variance of time-separated quadratic correlator estimators on
finite 4D tori.
In this paper we establish three rigorous, cluster-expansion-free non-perturbative theorems for
time-separated gluon EMT correlators:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling Oh shear–bulk reflection-positivity duality and Meyer–Kubo ceil-
ings (Theorem 2.1): On any even 4D torus in pure-gauge SU(N) Wilson Yang–Mills the-
ory (β ≥0), cubic Oh symmetry and Osterwalder–Seiler link-reflection positivity [7] lock the
spatial bulk and shear correlators into the exact duality Csp
bulk(t) + 3 Csp
shear(t) = 9 a(t), con-
strain orthogonal-plane correlations to −1
2a(t) ≤b(t) ≤a(t), prove monotonicity and log-
convexity, and establish a three-sector transport-subtracted Meyer–Kubo midpoint ceiling
explicitly separating the zero-frequency plateau w(α)
0
≥0, the Perron–Frobenius vacuum-
gapped sector (Mvac
α
> 0), and the finite-temperature excited-to-excited thermal continuum
w(α)
th .
(2) Exact all-coupling SU(2) temporal gauge-cylinder transport plateaus and Casimir
ratios (Theorem 3.2): Exact Peter–Weyl / Clebsch–Gordan character expansion [6]
solves both the fundamental C1/2(t; β, Nτ) and center-invariant adjoint C1(t; β, Nτ) cor-
relators at every β > 0 and even Nτ ≥2, exposing a strictly positive finite-temperature
transport plateau Cplat
1
(β, Nτ) > 0. In sharp contrast to the 4D excited-to-excited contin-
uum, Clebsch–Gordan selection rules and a self-contained Chu–Vandermonde proof of strict
Turán log-concavity In(β)2 > In−1(β)In+1(β) [8] force every excited transition to exceed
the vacuum gap, establishing the exact vacuum-gap transport-subtracted Kubo midpoint
ceiling and the strong-to-weak Casimir flow M1(β)/M1/2(β) : 2 →8/3.
(3) 4D Bakry–Émery all-t correlator ceilings and quadratic estimator concentration
(Theorem 4.1): Inside the 4D Bakry–Émery logarithmic Sobolev window κQCD > 0 [1, 2]
(even Ns, Nτ ≥4, covering pure Yang–Mills Nf = 0 and dynamical staggered QCD Nf ≥1),
exact link-plaquette gradient bounds give explicit all-t correlator ceilings and quadratic
estimator concentration for bOshear(t) and bOctr
bulk(t) (scaling as O(1/(N2N3
s )), O(1/(N2V )),
and Θ(N2V ) when κQCD = Θ(N)).
All 22 discrete benchmark rows (Tables 1–3) are certified at true 140-digit interval precision
(mp.mp.dps = mp.iv.dps = 140, no black-box Bessel functions, no quadrature), cross-checked by
four independent pytest tests, and formally verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling Oh Shear–Bulk Reflection-Positivity Duality
Let Λ = T3
Ns × TNτ (Ns, Nτ ≥2 even, V = N3
s Nτ, |E| = 4V ) with pure-gauge SU(N) Wilson
plaquette action SW (U) := β
N
P
□Re Tr(I −U□) (N ≥2, β ≥0) and Gibbs measure dµYM(U) :=
Z−1e−SW (U) dµH(U).
For each oriented spatial plaquette (⃗x, t; i, j) (1 ≤i < j ≤3) on time
slice x4 = t ∈ZNτ , define the normalized plaquette field-strength observable Eij(⃗x, t; U) := 1 −
1
N Re Tr Uij(⃗x, t) ∈[0, 2], and form the three spatial-plane slice averages
e1(t; U) :=
1
N3s
X⃗
x
E23(⃗x, t; U),
e2(t; U) :=
1
N3s
X⃗
x
E31(⃗x, t; U),
e3(t; U) :=
1
N3s
X⃗
x
E12(⃗x, t; U),
each supported strictly on the spatial links of the single time slice x4 = t. The cubic Oh irreducible
spatial magnetic bulk (A+
1 , 0++) and diagonal shear (E+, 2++) slice operators and their connected
time-separated correlators are
bEB(t; U) := e1(t; U) + e2(t; U) + e3(t; U) ∈[0, 6],
Csp
bulk(t) := CovµYM
bEB(t), bEB(0)

,
bSsp
12(t; U) := e2(t; U) −e1(t; U) ∈[−2, 2],
Csp
shear(t) :=

bSsp
12(t) bSsp
12(0)

µYM,
(1)
where ⟨bSsp
12(t)⟩µYM = 0 identically under the Oh cubic reflection x1 ↔x2 (equivalently the 90◦
rotation (x1, x2, x3) 7→(x2, −x1, x3)). Denote the parallel-plane and orthogonal-plane connected
slice covariances by
a(t) := CovµYM
e1(t), e1(0)

,
b(t) := CovµYM
e1(t), e2(0)

.


EXACT BOUNDS FOR LATTICE YANG–MILLS GLUON EMT CORRELATORS
3
Theorem 2.1 (All-Coupling Oh Shear–Bulk Duality, Log-Convexity, and Meyer–Kubo Ceilings).
For every N ≥2, every even Ns, Nτ ≥2, every β ≥0, and every t ∈ZNτ :
(1) Exact Oh plane-correlation duality and zero cross-correlation:
Csp
bulk(t) = 3
a(t) + 2b(t)

≥0,
Csp
shear(t) = 2
a(t) −b(t)

≥0,
CovµYM
bEB(t), bSsp
12(0)

= 0,
(2)
which forces the universal all-coupling plane-correlation window and bulk–shear duality iden-
tity:
−1
2a(t) ≤b(t) ≤a(t),
Csp
bulk(t) + 3 Csp
shear(t) = 9 a(t).
(3)
In particular, at β = 0, b(0) = 0 and Csp
shear(0)/Csp
bulk(0) = 2/3 identically.
(2) Reflection-positivity monotonicity, log-convexity, and three-sector Meyer–Kubo
ceiling: Let T ⪰0 be the compact positive self-adjoint Wilson transfer matrix normalized
by its spectral radius so that its leading Perron–Frobenius eigenvalue is simple with 1 = λ0 >
λ1 ≥λ2 ≥· · · ≥0 and energies En := −ln λn ∈[0, +∞] (E0 = 0 < E1 ≤E2 ≤. . . ). For
each channel α ∈{bulk, shear}, there exist a non-negative zero-frequency transport plateau
w(α)
0
≥0 and non-negative weights {w(α)
mn} over unordered non-degenerate eigenstate pairs
{m, n} (λm̸ = λn, ∆Emn := |Em −En| ∈(0, +∞]) such that
Csp
α (t) = w(α)
0
+
X
{m,n}: λm̸=λn
w(α)
mn
cosh
∆Emn(Nτ/2 −t)

cosh
∆EmnNτ/2

(4)
(with cosh
cosh := δt,0 when ∆Emn = +∞). Consequently, Csp
α (Nτ −t) = Csp
α (t), Csp
α (0) ≥
Csp
α (1) ≥· · · ≥Csp
α (Nτ/2) ≥w(α)
0
≥0, and log-convexity Csp
α (t)2 ≤Csp
α (t −1)Csp
α (t + 1)
holds for all 1 ≤t ≤Nτ −1. Partitioning (4) into vacuum-to-excited transitions ({0, n},
n ≥1, total weight w(α)
vac ≥0) and excited-to-excited thermal transitions ({m, n}, m, n ≥1,
λm̸ = λn, total weight w(α)
th
≥0, so w(α)
0
+ w(α)
vac + w(α)
th
= Csp
α (0)), the vacuum mass gap
Mvac
α
:= inf{En : n ≥1, w(α)
0n > 0} ≥E1 ∈(0, +∞] is strictly positive and yields the exact
midpoint ceiling
0 ≤Csp
α
 Nτ
2

−w(α)
0
≤sech
Mvac
α Nτ
2

w(α)
vac + w(α)
th ,
(5)
where w(α)
th
≤∥Fα∥2
∞(Z −1)/Z (with Z := Tr(T Nτ )) vanishes as O(e−E1Nτ ) as Nτ →
∞.
Moreover, setting Mgap
α
:= inf{∆Emn > 0 : w(α)
mn > 0} ∈[0, +∞] gives the global
bound Csp
α (Nτ/2) −w(α)
0
≤sech(Mgap
α
Nτ/2)(Csp
α (0) −w(α)
0 ) (which is non-trivial whenever
Mgap
α
> 0, e.g. at β = 0 where Mgap
α
= +∞).
Proof. By Oh cubic symmetry permuting the three spatial axes {1, 2, 3}, the 3 × 3 connected
covariance matrix Mjk(t) := Cov(ej(t), ek(0)) has diagonal entries a(t) and off-diagonal entries
b(t), so M(t) = (a(t) −b(t))I3 + b(t)11⊤. Its orthogonal eigenvectors (1, 1, 1)⊤(representing bEB)
and (−1, 1, 0)⊤(representing bSsp
12) yield Csp
bulk(t) = 3(a(t) + 2b(t)), Csp
shear(t) = 2(a(t) −b(t)), and
Cov(bEB(t), bSsp
12(0)) = 0, immediately giving Csp
bulk(t) + 3 Csp
shear(t) = 9 a(t).
For part (2), because e1(t), e2(t), e3(t) depend strictly on spatial links of the single time slice
x4 = t, Osterwalder–Seiler link-reflection positivity (Θ1/2) [7] applies directly to pure-gauge Wilson
Yang–Mills theory on the even-Nτ torus, yielding a compact self-adjoint positive semi-definite
transfer matrix T ⪰0 on Hslice. Since Csp
α (t) is invariant under rescaling T , we normalize T by
its spectral radius; because the Wilson link kernel is strictly positive on the connected compact
group SU(N)3N3
s , Perron–Frobenius guarantees that the leading eigenvalue λ0 = 1 is simple, with


4
LLUÍS ERIKSSON
1 = λ0 > λ1 ≥λ2 ≥· · · ≥0 (hence E0 = 0 and E1 := −ln λ1 ∈(0, +∞] strictly positive). For
Fα ∈{bEB(0) −⟨bEB(0)⟩, bSsp
12(0)} and Z := Tr(T Nτ ),
Csp
α (t) = Tr(FαT tFαT Nτ−t)
Tr(T Nτ )
= 1
Z
X
m,n


⟨m|Fα|n⟩


2λNτ−t
m
λt
n.
Grouping degenerate pairs λm = λn into w(α)
0
:= Z−1 P
λm=λn |⟨m|Fα|n⟩|2λNτ
m ≥0 and unordered
non-degenerate pairs {m, n} (λm̸ = λn) with w(α)
mn := Z−1|⟨m|Fα|n⟩|2(λNτ
m +λNτ
n ) ≥0 and ∆Emn :=
|Em −En| ∈(0, +∞] yields (4) (since for λm, λn > 0, λNτ −t
m
λt
n+λNτ −t
n
λt
m
λNτ
m +λNτ
n
= cosh(∆Emn(Nτ/2−t))
cosh(∆EmnNτ/2)
, while
if one eigenvalue vanishes the ratio equals δt,0). In particular Csp
α (t) ≥w(α)
0
≥0, which proves
the non-negativity inequalities in (2) and hence −1
2a(t) ≤b(t) ≤a(t) in (3).
Symmetry and
monotonicity on 0 ≤t ≤Nτ/2 follow term-by-term from cosh(∆Emn(Nτ/2 −t)). Log-convexity
for 1 ≤t ≤Nτ −1 follows by Cauchy–Schwarz on pmn := Z−1|⟨m|Fα|n⟩|2 ≥0:
Csp
α (t)2 =
 X
m,n
√pmn λ
Nτ −t+1
2
m
λ
t−1
2
n
· √pmn λ
Nτ −t−1
2
m
λ
t+1
2
n
!2
≤Csp
α (t −1) Csp
α (t + 1).
Finally, evaluating (4) at t = Nτ/2 and splitting the sum into {0, n} (n ≥1) and {m, n} (m, n ≥
1) uses sech(EnNτ/2) ≤sech(Mvac
α Nτ/2) (with Mvac
α
≥E1 > 0) on the vacuum sector and
sech(∆EmnNτ/2) ≤1 on the excited-to-excited sector, proving (5). Moreover,
w(α)
th ≤1
Z
X
m≥1
X
n≥1


⟨m|Fα|n⟩


2λNτ
m ≤1
Z
X
m≥1
∥Fα|m⟩∥2λNτ
m ≤∥Fα∥2
∞
Z −1
Z
,
and since Mgap
α
∈[0, +∞] bounds every active ∆Emn below, monotonicity of sech gives the global
bound. (Note that at β > 0 on T3
Ns, excited-to-excited spacings |Em −En| can accumulate at 0, so
Mgap
α
may vanish even though Mvac
α
≥E1 > 0 remains strictly positive; Theorem 3.2 contrasts this
with the 1D cylinder where selection rules and Turán log-concavity prevent gap collapse.) At β = 0,
spatial plaquettes are Haar-independent (b(0) = 0, T has rank 1), so Csp
shear(0)/Csp
bulk(0) = 2/3 and
Mgap
α
= +∞.
□
3. Exact All-Coupling SU(2) Temporal Gauge-Cylinder Transport Plateaus and
Casimir Ratios
To obtain an exact all-coupling benchmark exhibiting both a gapped correlator and a strictly
positive finite-temperature zero-frequency transport plateau w0 > 0, consider the periodic SU(2)
temporal gauge cylinder (plaquette ladder in temporal gauge) with variables W0, . . . , WNτ−1 ∈
SU(2) (WNτ ≡W0, Nτ ≥2 even), Wilson action Scyl(W) := −β
2
PNτ−1
t=0
Tr(WtW †
t+1) (β > 0),
and partition function Zcyl(β, Nτ) :=
R
SU(2)Nτ e−Scyl(W) QNτ−1
t=0
dWt. Let χn(W) := sin(nθ)
sin θ
(n ∈
Z≥1, W ∼diag(eiθ, e−iθ)) be the n-dimensional irreducible character of SU(2), so χ2(W) = Tr W
(fundamental, j = 1/2) and χ3(W) = (Tr W)2 −1 (center-invariant adjoint, j = 1, invariant under
W 7→−W). Define the normalized fundamental and adjoint two-point correlators and character
coeﬀicients by
C1/2(t; β, Nτ) :=

 1
2χ2(Wt) 1
2χ2(W0)

cyl,
C1(t; β, Nτ) :=

 1
3χ3(Wt) 1
3χ3(W0)

cyl,
(6)
together with the character coeﬀicients cn(β) :=
2
βIn(β), where In(β) = P∞
k=0
(β/2)n+2k
k!(n+k)!
is the
modified Bessel function of the first kind.


EXACT BOUNDS FOR LATTICE YANG–MILLS GLUON EMT CORRELATORS
5
Lemma 3.1 (Self-Contained Chu–Vandermonde Proof of Strict Bessel Log-Concavity). For every
integer n ≥1 and every β > 0,
In(β)2 −In−1(β)In+1(β) =
∞
X
m=0
(2n + 2m)!
m! (2n + m)! (n + m)! (n + 1 + m)!
β
2
2n+2m
> 0.
(7)
Consequently,
cn(β)
cn+1(β) =
In(β)
In+1(β) and
cn(β)
cn+2(β) =
In(β)
In+2(β) are both strictly increasing in n ≥1.
Proof. For any integers a, b ≥0, the Cauchy product of the power series for Ia(β) and Ib(β) has
coeﬀicient of (β/2)a+b+2m equal to
m
X
k=0
1
k!(a + k)!(m −k)!(b + m −k)! =
1
m!(a + b + m)!
m
X
k=0
m
k
a + b + m
a + k

=
1
m!(a + b + m)!
a + b + 2m
a + m

by Chu–Vandermonde’s identity, which simplifies to
(a+b+2m)!
m!(a+b+m)!(a+m)!(b+m)!. Subtracting (a, b) =
(n −1, n + 1) from (a, b) = (n, n) uses
1
(n + m)! (n + m)! −
1
(n −1 + m)! (n + 1 + m)!
= (n + 1 + m) −(n + m)
(n + m)! (n + 1 + m)! =
1
(n + m)! (n + 1 + m)! > 0,
proving (7).
Hence
In+1(β)
In(β)
<
In(β)
In−1(β), so
cn
cn+1 and
cn
cn+2 =
cn
cn+1
cn+1
cn+2 are strictly increasing in
n ≥1.
□
Theorem 3.2 (Exact All-Coupling SU(2) Cylinder Correlators, Transport Plateau, and Casimir
Ratios). For every β > 0, every even Nτ ≥2, and every t ∈{0, 1, . . . , Nτ −1}:
(1) Exact Peter–Weyl / Clebsch–Gordan closed series and contact identities: With
Zcyl(β, Nτ) = P∞
n=1 n2cn(β)Nτ ,
C1/2(t; β, Nτ) =
1
8Zcyl
∞
X
n=1
n(n + 1)

cNτ−t
n
ct
n+1 + cNτ−t
n+1 ct
n

,
(8)
C1(t; β, Nτ) = Cplat
1
(β, Nτ) +
1
27Zcyl
∞
X
n=1
n(n + 2)

cNτ−t
n
ct
n+2 + cNτ−t
n+2 ct
n

,
(9)
where C1/2(0; β, Nτ) ≡1
4, C1(0; β, Nτ) ≡1
9 identically for all β > 0, and the center-invariant
adjoint channel possesses the exact strictly positive finite-temperature zero-frequency trans-
port plateau
Cplat
1
(β, Nτ) := 1
27

1 −
c1(β)Nτ
Zcyl(β, Nτ)

> 0.
(10)
(2) Exact vacuum-gap transport-subtracted Meyer–Kubo midpoint inequalities: Set-
ting M1/2(β) := ln I1(β)
I2(β) > 0 and M1(β) := ln I1(β)
I3(β) > 0,
0 < C1/2
 Nτ
2 ; β, Nτ

≤1
4 sech
M1/2(β)Nτ
2

,
0 < C1
 Nτ
2 ; β, Nτ

−Cplat
1
(β, Nτ) ≤sech
M1(β)Nτ
2
1
9 −Cplat
1
(β, Nτ)

.
(11)


6
LLUÍS ERIKSSON
(3) Exact Nτ →∞saturation and strong-to-weak Casimir mass-ratio flow: For every
fixed t ≥0 and β > 0,
lim
Nτ→∞C1/2(t; β, Nτ) = 1
4 e−M1/2(β) t,
lim
Nτ→∞C1(t; β, Nτ) = 1
9 e−M1(β) t,
(12)
with M1(β) > 2M1/2(β) strictly for all β > 0, strong-coupling limit limβ→0+
M1(β)
M1/2(β) = 2,
and weak-coupling Casimir limit
lim
β→∞
M1(β)
M1/2(β) = 8
3 =
C2(j = 1)
C2(j = 1/2).
(13)
Proof. Expand the Wilson heat kernel in SU(2) characters [6],
K(U, V ) := e
β
2 Tr(UV †) =
∞
X
n=1
n cn(β) χn(UV †),
where
cn(β) = 1
n
Z
SU(2)
χn(U) e
β
2 χ2(U) dU = 2
πn
Z π
0
sin θ sin(nθ) eβ cos θ dθ
= In−1(β) −In+1(β)
n
= 2
β In(β).
By the convolution identity
R
SU(2) χn(UV †)χm(V W †) dV
=
δnm
n χn(UW †), the t-step kernel is
Kt(U, W) = P∞
n=1 n cn(β)tχn(UW †), so Zcyl(β, Nτ) =
R
KNτ (W0, W0) dW0 = P∞
n=1 n2cn(β)Nτ .
Now change variables Ws = f
WsW0 (f
W0 = I2), leaving Scyl independent of W0. Because SU(2)
representations are self-conjugate (χd(W0) = χd(W †
0)), Schur orthogonality on the d-dimensional
irreducible representation gives
R
SU(2) χd(f
WtW0)χd(W †
0) dW0 =
1
dχd(f
Wt).
Thus for d ∈{2, 3}
(where j = (d −1)/2),
Cj(t; β, Nτ) =
1
d3Zcyl
Z
SU(2)
Kt(I2, U) χd(U) KNτ−t(U, I2) dU
=
1
d3Zcyl
∞
X
n,m=1
nm ct
ncNτ−t
m
Z
SU(2)
χn(U)χd(U)χm(U) dU.
By Clebsch–Gordan decomposition, χ2χn = χn−1 + χn+1 (χ0 ≡0) gives (8), while χ3χ1 = χ3 and
χ3χn = χn−2 + χn + χn+2 (n ≥2) give (9) with Cplat
1
=
1
27Zcyl
P∞
n=2 n2cNτ
n
= 1
27(1 −cNτ
1 /Zcyl) > 0.
At t = 0, the combinatorial identities P∞
n=1 n(n + 1)(cNτ
n
+ cNτ
n+1) = 2Zcyl and P∞
n=2 n2cNτ
n
+
P∞
n=1 n(n + 2)(cNτ
n
+ cNτ
n+2) = 3Zcyl confirm C1/2(0) ≡1/4 and C1(0) ≡1/9.
For part (2), Lemma 3.1 implies that every n ≥1 satisfies ln(cn/cn+1) ≥ln(c1/c2) = M1/2(β)
and ln(cn/cn+2) ≥ln(c1/c3) = M1(β). Since 2(cncn+k)Nτ /2
cNτ
n +cNτ
n+k
= sech( Nτ
2 ln
cn
cn+k ) ≤sech( Nτ
2 ln
c1
c1+k )
(k ∈{1, 2}), summing (8)–(9) at t = Nτ/2 yields (11).
For part (3), c1(β) > c2(β) > c3(β) > · · · > 0 implies Zcyl = cNτ
1 (1 + O((c2/c1)Nτ )) and Cplat
1
=
O((c2/c1)Nτ ) →0, leaving only the n = 1 leading term in (8)–(9), which proves (12). Lemma 3.1
gives I2/I3 > I1/I2, whence M1(β) = ln(I1/I2) + ln(I2/I3) > 2M1/2(β) for all β > 0. Finally, as
β →0+, In(β) = (β/2)n
n!
(1+O(β2)) gives M1/2(β) = ln(4/β)+O(β2) and M1(β) = ln(24/β2)+O(β2)
(ratio →2), while as β →∞, In(β) =
eβ
√2πβ(1 −4n2−1
8β
+ O(β−2)) gives M1/2(β) =
3
2β + O(β−2)
and M1(β) = 4
β + O(β−2), establishing (13).
□


EXACT BOUNDS FOR LATTICE YANG–MILLS GLUON EMT CORRELATORS
7
4. 4D Bakry–Émery Correlator Ceilings and Two-Point Estimator Concentration
On the even 4D torus Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, V = N3
s Nτ, |E| = 4V ), define the
standard 4D staggered Dirac operator on CNV with bare mass m > 0 and hopping factor 1
2 by
D(U) := mI +Dhop(U),
Dhop(U)ψ

(x) := 1
2
4
X
µ=1
ηµ(x)

Uµ(x)ψ(x+ ˆµ)−Uµ(x−ˆµ)†ψ(x−ˆµ)

,
where ηµ(x) := (−1)
∑
ν<µ xν ∈{±1} are the Kogut–Susskind staggered phases and Dhop(U)† =
−Dhop(U) anti-commutes with the even-site parity operator (ϵψ)(x) := (−1)x1+x2+x3+x4ψ(x). Thus
the non-zero eigenvalues of Dhop(U) come in purely imaginary conjugate pairs ±iλ (λ > 0), ensuring
det D(U) = mdim ker Dhop Q
λ>0(m2 + λ2) > 0 strictly for every U ∈SU(N)|E|.
Set H(U) :=
D(U)†D(U) = m2I −Dhop(U)2 > 0 and G−(U) := Dhop(U)H(U)−1. Consider the smooth positive
dynamical SU(N) lattice QCD probability measure dµdyn(U) := Z−1e−SW (U)(det D(U))Nf dµH(U)
(γ := β/N2 ≥0, Nf ∈Z≥0, reducing to pure Yang–Mills µYM when Nf = 0), equipped with the
product bi-invariant Hilbert–Schmidt metric ∥X∥2
HS = P
e∈E Tr(T 2
e ) (left-invariant tangent vectors
Xe = iUeTe, Hermitian traceless Te ∈isu(N)), and Bakry–Émery curvature lower bound
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2
(κYM := N( 1
2 −24γ) for Nf = 0).
Here LSI(κ) denotes Entµdyn(f2) ≤2
κEµdyn∥∇f∥2
HS. For each time separation t ∈ZNτ , define the
translation-averaged quadratic two-point shear and centered-bulk correlator estimators by
bOshear(t; U) := 1
Nτ
Nτ−1
X
s=0
bSsp
12(s + t; U) bSsp
12(s; U),
bOctr
bulk(t; U) := 1
Nτ
Nτ−1
X
s=0
eEB(s + t; U) eEB(s; U),
(14)
where eEB(s; U) := bEB(s; U) −3 ∈[−3, 3] subtracts the β = 0 Haar mean 3 (minimizing the L∞
amplitude). By temporal translation invariance, Eµdyn[ bOshear(t)] = Csp
shear(t) is unbiased, whereas
Eµdyn[ bOctr
bulk(t)] = Csp
bulk(t) + (Eµdyn[bEB] −3)2 carries an explicit constant centering shift whenever
Eµdyn[bEB]̸ = 3.
Theorem 4.1 (4D Bakry–Émery All-t EMT Correlator Ceilings and Quadratic Estimator Con-
centration). Let Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even), N ≥2, Nf ∈Z≥0, m > 0 (if Nf ≥1), and
γ = β/N2 ≥0 satisfy κQCD > 0. Then µdyn satisfies LSI(κQCD), and for every t ∈ZNτ :
(1) Single-slice gradient ceilings and all-t correlator bounds: For every U ∈SU(N)|E|,


∇bSsp
12(t)


2
HS ≤
24
NN 3s
,


∇bEB(t)


2
HS ≤
48
NN 3s
,
(15)
whence for every t ∈ZNτ (with Csp
α (t) ≥0 when Nf = 0 by Theorem 2.1),
N3
s


Csp
shear(t)


 ≤
24
NκQCD
,
N 3
s


Csp
bulk(t)


 ≤
48
NκQCD
.
(16)
(2) Quadratic two-point estimator concentration: For every U ∈SU(N)|E| and every
u > 0,


∇bOshear(t)


2
HS ≤384
NV ,


∇bOctr
bulk(t)


2
HS ≤1728
NV ,
(17)
yielding explicit variances and Herbst concentration (scaling as O(1/(N2V )) and Θ(N2V )
whenever γ < 1/48 is fixed and Nf(m + 1)/(2Nm2) is bounded away from 1
2 −24γ, with


8
LLUÍS ERIKSSON
cshear := NκQCD
768
and cbulk := NκQCD
3456 ):
V Varµdyn
 bOshear(t)

≤
384
NκQCD
,
µdyn


 bOshear(t) −Csp
shear(t)


 ≥u

≤2 e−cshear V u2,
V Varµdyn
 bOctr
bulk(t)

≤
1728
NκQCD
,
µdyn


 bOctr
bulk(t) −E bOctr
bulk(t)


 ≥u

≤2 e−cbulk V u2.
(18)
Proof. On the even 4D torus (Ns, Nτ ≥4), RicSU(N)|E| = N
2 I and | Hess SW [X, X]| ≤24γN∥X∥2
HS.
For Nf ≥1, along a geodesic Ue(s) = UeeisTe we have D′(U) = D′
hop(U) and D′′(U) = D′′
hop(U)
(both anti-commuting with ϵ), so ϵ-chiral annihilation yields Tr(mH−1D′′) = 0. Since H = m2I −
D2
hop ⪰m2I, we have ∥H−1∥op ≤m−2, ∥G−∥op = supλ≥0
λ
m2+λ2 ≤
1
2m, ∥D′′∥1 ≤∥X∥2
HS, and
∥D′∥2
HS = 1
2∥X∥2
HS (from the 1
2 hopping prefactor), giving | Hess(−ln det D)[X, X]| ≤m+1
2m2 ∥X∥2
HS
and establishing LSI(κQCD) via Bakry–Émery [1].
For part (1), differentiating a single plaquette observable Ep(U) = 1 −1
N Re Tr(Up) along link
e ∈p with tangent Xe = iUeTe gives ∂e,aEp = 1
N Tr( 1
2i(eUp −eU †
p)Ta), where eUp ∈SU(N) is a cyclic
permutation of Up. Since ∥1
2i(eUp −eU †
p)∥2
HS ≤∥eUp∥2
HS = N, each plaquette contributes a gradient
vector on link e of norm at most
√
N
N
=
1
√
N . Because Ns ≥4, no spatial plaquette traverses the
same link twice; if link e belongs to ke plaquettes with unit weights ±1, the triangle inequality
gives ∥∇ef∥2
HS ≤k2
e/N.
On time slice t, bSsp
12(t) = e2(t) −e1(t) involves N3
s links in direction
1 (ke = 2, E31 only), N3
s links in direction 2 (ke = 2, E23 only), and N3
s links in direction 3
(ke = 4, both E31 and E23), while bEB(t) involves all 3N3
s spatial links with ke = 4. Dividing by
N6
s proves (15). By Cauchy–Schwarz, translation invariance, and the Poincaré inequality under
LSI(κQCD), |Csp
α (t)| ≤Csp
α (0) = Varµdyn(Fα(0)) ≤κ−1
QCDE∥∇Fα(0)∥2
HS, yielding (16).
For part (2), because bSsp
12(s) depends exclusively on spatial links of time slice s, the gradient of
bOshear(t) restricted to slice s equals ∇s bOshear(t) =
1
Nτ (bSsp
12(s + t) + bSsp
12(s −t))∇s bSsp
12(s) for every
t ∈ZNτ (including t = 0 and t = Nτ/2). Using |bSsp
12(s + t) + bSsp
12(s −t)| ≤4 and summing over
all Nτ pairwise-disjoint time slices gives ∥∇bOshear(t)∥2
HS ≤
1
N2τ · Nτ · 16 ·
24
NN3s =
384
NV . Similarly,
|eEB(s+t)+ eEB(s−t)| ≤6 gives ∥∇bOctr
bulk(t)∥2
HS ≤
1
N2τ ·Nτ ·36·
48
NN3s = 1728
NV , proving (17). Poincaré’s
inequality and Herbst’s sub-Gaussian concentration bound [2] complete (18).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_gluon_emt.py in true
140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box Bessel functions
and zero quadrature: every In(β) is enclosed from its exact power series with explicit geometric
tail bound, every character sum Zcyl, C1/2, C1 includes an explicit n > 45 truncation tail bound
via cn(β) ≤(β/2)n−1
n!
eβ2/4, and every logarithm uses argument-reduced interval Taylor series. All
intervals are outward-rounded at scale 1012 (archived in certs_gluon_emt.json) and formatted
by exact integer arithmetic.
The standalone zero-import Lean 4.36.0 file GluonEmtCerts.lean formally verifies all 22 scaled
rows, transport-plateau positivity and Kubo midpoint domination in Table 1, strict monotonicity of
M1(β)/M1/2(β) inside (2, 8/3) across Table 2, exact rational Bakry–Émery ceilings in Table 3, and
the Oh duality algebra across 7 theorems under lean with -DwarningAsError=true, 0 sorry, and
0 axioms. Four independent pytest checks verify: (i) the Oh cubic duality Csp
bulk + 3Csp
shear = 9a,
zero cross-correlation, and exact β = 0 ratio 2/3 on 4D SU(3); (ii) 28,000-sweep Metropolis
Monte Carlo on the SU(2) temporal cylinder (Nτ = 6, β = 2) matching both C1/2(t) and C1(t);
(iii) all four 4D gradient ceilings (15) and (17) on 4D SU(3) by central finite differences; and


EXACT BOUNDS FOR LATTICE YANG–MILLS GLUON EMT CORRELATORS
9
Table 1. Certified 140-digit exact SU(2) temporal gauge-cylinder correlators on
Nτ = 6 (Theorem 3.2, outward-rounded to 6 decimals; (β = 1, t = 2) is omit-
ted for compactness and plotted in Figure 1(a)), comparing fundamental C1/2(t),
center-invariant adjoint C1(t), zero-frequency transport plateau Cplat
1
(β, 6), and the
transport-subtracted Meyer–Kubo midpoint ceiling Cplat
1
+ sech(3M1)( 1
9 −Cplat
1
)
(at β = 1, C1(3) and the Kubo ceiling share the 6-decimal outward enclosure
[0.000041, 0.000042] while strictly ordered at scale 1012; at β = 2 the gap is 0.47%).
β
t
C1/2(t; β, 6)
C1(t; β, 6)
Cplat
1
(β, 6)
Kubo ceiling (t = 3)
1
1
[0.060225, 0.060226]
[0.004384, 0.004385]
[0.000028, 0.000029]
[0.000041, 0.000042]
1
3
[0.006924, 0.006925]
[0.000041, 0.000042]
[0.000028, 0.000029]
[0.000041, 0.000042]
2
1
[0.110708, 0.110709]
[0.015577, 0.015578]
[0.000954, 0.000955]
[0.001481, 0.001482]
2
2
[0.054766, 0.054767]
[0.002936, 0.002937]
[0.000954, 0.000955]
[0.001481, 0.001482]
2
3
[0.039864, 0.039865]
[0.001474, 0.001475]
[0.000954, 0.000955]
[0.001481, 0.001482]
4
1
[0.172005, 0.172006]
[0.042211, 0.042212]
[0.009383, 0.009384]
[0.017505, 0.017506]
4
2
[0.131806, 0.131807]
[0.021150, 0.021151]
[0.009383, 0.009384]
[0.017505, 0.017506]
4
3
[0.119414, 0.119415]
[0.016407, 0.016408]
[0.009383, 0.009384]
[0.017505, 0.017506]
Table 2. Certified 140-digit exact SU(2) temporal gauge-cylinder mass gaps
M1/2(β) = ln(I1/I2), M1(β) = ln(I1/I3), and Casimir mass ratio M1(β)/M1/2(β)
flowing strictly from 2 (β →0+) toward 8/3 ≈2.666667 (β →∞) (Theorem 3.2,
outward-rounded to 6 decimals).
β
M1/2(β)
M1(β)
M1(β)/M1/2(β)
1/2
[2.089751, 2.089752]
[4.579836, 4.579837]
[2.191570, 2.191571]
1
[1.426309, 1.426310]
[3.238438, 3.238439]
[2.270501, 2.270502]
2
[0.836723, 0.836724]
[2.011819, 2.011820]
[2.404401, 2.404402]
4
[0.418478, 0.418479]
[1.073082, 1.073083]
[2.564248, 2.564249]
8
[0.199366, 0.199367]
[0.526996, 0.526997]
[2.643354, 2.643355]
16
[0.096714, 0.096715]
[0.257416, 0.257417]
[2.661601, 2.661602]
(iv) independent 100-digit recomputation of all 22 JSON rows.
All verification scripts, certi-
fied JSON data, and Lean 4.36.0 source files are archived at https://airr.science/papers/
ARR-2026-3H770BK65K8ZPTKR/.
6. Scope, Limitations, and Outlook
We delineate the exact boundaries of our theorems:
(i) Spatial-slice EMT operators and transport extraction: Theorem 2.1 holds at arbitrary cou-
pling β ≥0 for the pure-spatial magnetic bulk and shear operators in pure-gauge Wilson
Yang–Mills theory (guaranteeing Osterwalder–Seiler link-reflection positivity), and explic-
itly separates the zero-frequency plateau w(α)
0 , the Perron–Frobenius vacuum-gapped sector
(Mvac
α
> 0), and the finite-temperature excited-to-excited thermal sector w(α)
th ; it does not
solve the analytic-continuation inverse problem for the Kubo viscosity η/s in 4D continuum
QCD.
(ii) Temporal gauge cylinder vs. 4D gluodynamics: Theorem 3.2 solves the periodic SU(2) tem-
poral gauge cylinder (no spatial plaquettes), where the center-invariant adjoint correlator
C1(t) serves as an exact analytically tractable benchmark for finite-temperature transport
plateaus and strong-to-weak Casimir scaling.


10
LLUÍS ERIKSSON
Table 3. Certified 140-digit 4D SU(N) pure Yang–Mills (Nf = 0) and dynamical
QCD (Nf = 2) Bakry–Émery all-t shear correlator ceilings N3
s |Csp
shear(t)| ≤
24
Nκ
and quadratic two-point estimator concentration ceilings (Theorem 4.1, outward-
rounded to 6 decimals; the unrounded bulk ceiling 48
Nκ is exactly twice the unrounded
shear ceiling
24
Nκ).
N
Nf
γ
m
κ (exact)
N 3
s |Csp
shear(t)| ≤
V Var( bOshear(t)) ≤
cshear ≥
2
0
1/100
—
13/25 = 0.520000
23.076924
369.230770
0.001354
3
0
1/100
—
39/50 = 0.780000
10.256411
164.102565
0.003046
3
0
1/60
—
3/10 = 0.300000
26.666667
426.666667
0.001171
3
2
1/100
3
151/450 ≥0.335555
23.841060
381.456954
0.001310
3
2
1/100
4
187/400 = 0.467500
17.112300
273.796792
0.001826
4
0
1/100
—
26/25 = 1.040000
5.769231
92.307693
0.005416
4
2
1/100
3
134/225 ≥0.595555
10.074627
161.194030
0.003101
6
2
1/100
3
251/225 ≥1.115555
3.585658
57.370518
0.008715
t
log10 C1(t)
0
1
2
3
−5
−4
−3
−2
−1
β = 4
β = 2
β = 1
Cplat
1
(β, 6)
(a) Adjoint C1(t) & transport plateaus (Nτ = 6)
β
M1(β)/M1/2(β)
1
4
1
2
1
2
4
8
16
2.0
2.2
2.4
2.6
2.8
Casimir limit 8/3
(b) Casimir mass-ratio flow 2 →8/3
Figure 1. Exact SU(2) temporal gauge-cylinder transport plateaus and Casimir
mass-ratio flow (Theorem 3.2). (a) Decay of log10 C1(t; β, 6) across t ∈{0, . . . , 3}
for β ∈{1, 2, 4} approaching the exact finite-temperature zero-frequency transport
plateaus Cplat
1
(β, 6) (dashed).
(b) Exact mass-gap ratio M1(β)/M1/2(β) across
β ∈[ 1
4, 16] (showing strict discrete increase across the certified Table 2 bench-
marks) flowing from the strong-coupling limit 2 (β →0+) to the exact weak-coupling
Casimir limit 8/3 (β →∞).
(iii) Strong-coupling LSI window: Theorem 4.1 requires κQCD > 0 (hence γ = β/N2 < 1/48,
plus heavy quarks when Nf ≥1), outside the weak-coupling 4D continuum scaling regime.
(iv) Scope of formal Lean 4 verification: The standalone Lean 4.36.0 file GluonEmtCerts.lean
formally verifies the 22 discrete scaled benchmark rows, Kubo ceilings, Casimir monotonic-
ity, rational Bakry–Émery ceilings, and Oh algebraic checks in Tables 1–3, while the analytic
proofs of Theorems 2.1–4.1 are established mathematically in Sections 2–4.
Within these rigorous boundaries, Theorems 2.1–4.1 establish all-coupling Oh shear–bulk duality
under reflection positivity, Meyer–Kubo midpoint ceilings, an exact SU(2) transport-plateau and
Casimir-flow benchmark, and explicit 4D Bakry–Émery correlator and estimator concentration
ceilings for lattice Yang–Mills theory and QCD.


EXACT BOUNDS FOR LATTICE YANG–MILLS GLUON EMT CORRELATORS
11
References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX, volume 1123
of Lecture Notes in Mathematics, pages 177–206. Springer, 1985.
[2] Michel Ledoux. The Concentration of Measure Phenomenon, volume 89 of Mathematical Surveys and Monographs.
American Mathematical Society, 2001.
[3] Harvey B. Meyer. A calculation of the shear viscosity in SU(3) gluodynamics. Physical Review D, 76(10):101701,
2007.
[4] Harvey B. Meyer. Calculation of the bulk viscosity in SU(3) gluodynamics. Physical
Review
Letters,
100(16):162001, 2008.
[5] Harvey B. Meyer. Transport properties of the quark-gluon plasma: A lattice QCD perspective. European Physical
Journal A, 47:86, 2011.
[6] A. A. Migdal. Recursion equations in gauge field theories. Soviet Physics JETP, 42(3):413–418, 1975.
[7] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics, 110(2):440–471, 1978.
[8] V. R. Thiruvenkatachar and T. S. Nanjundiah. Inequalities concerning Bessel functions and orthogonal polyno-
mials. Proceedings of the Indian Academy of Sciences – Section A, 33:373–384, 1951.
[9] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science/papers/ARR-2026-3H770BK65K8ZPTKR/
