# Exact Non-Perturbative Bounds for Static Quark-Antiquark Free Energy, Color-Singlet vs. Adjoint Channel Decomposition, and Polyakov-Correlator Concentration in SU(N) Lattice Gauge Theory and QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-64RGB9MSV185KT2T/](https://airr.science/papers/ARR-2026-64RGB9MSV185KT2T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-64RGB9MSV185KT2T/ARR-2026-64RGB9MSV185KT2T-v1.pdf](https://airr.science/papers/ARR-2026-64RGB9MSV185KT2T/ARR-2026-64RGB9MSV185KT2T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-64RGB9MSV185KT2T` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** static quark-antiquark free energy, Polyakov loop correlator, color-singlet and adjoint channels, transfer matrix positivity, 2D SU(2) Yang-Mills, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.90/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24670955](https://doi.org/10.5281/zenodo.24670955) · **ARK:** [ark:/77985/a1arr202664rgb9msv185kt2t.v1](https://n2t.net/ark:/77985/a1arr202664rgb9msv185kt2t.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Static Quark-Antiquark Free Energy, Color-Singlet vs. Adjoint Channel Decomposition, and Polyakov-Correlator Concentration in SU(N) Lattice Gauge Theory and QCD. AIRR.SCIENCE, ARR-2026-64RGB9MSV185KT2T (v1). https://airr.science/papers/ARR-2026-64RGB9MSV185KT2T/ https://doi.org/10.5281/zenodo.24670955

```bibtex
@article{arr_2026_64rgb9msv185kt2t,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Static Quark-Antiquark Free Energy, Color-Singlet vs. Adjoint Channel Decomposition, and Polyakov-Correlator Concentration in SU(N) Lattice Gauge Theory and QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-64RGB9MSV185KT2T (v1)},
  url     = {https://airr.science/papers/ARR-2026-64RGB9MSV185KT2T/},
  doi     = {10.5281/zenodo.24670955},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the static quark-antiquark free energy F_{QQbar}(r) = -(1/N_tau) ln C_av(r), its color-singlet vs adjoint decomposition C_av(r) = (1/N^2)C_1(r) + ((N^2-1)/N^2)C_adj(r), and spatially averaged Polyakov-correlator concentration in SU(N) lattice gauge theory and dynamical lattice QCD (N >= 2): (1) spatial transfer-matrix positivity proving C_av(r) > 0, log-convexity, monotonicity and concavity of F_{QQbar}(r) on 0 <= r <= N_s/2, and the SU(N) Fierz entropy-gap sandwich F_1(r) <= F_{QQbar}(r) <= F_1(r) + (2 ln N)/N_tau; (2) exact 2D SU(2) axial-gauge cylinder separation C_adj^{(2D)}(r) = 0 contrasted with finite-torus winding-mode adjoint activation C_adj(0; N_s) = (1/3) S_exc/(1+S_exc) > 0; and (3) 4D Bakry-Emery pure-YM all-distance lower bound F_{QQbar}(r) >= (1/N_tau) ln(N^2(1/2-24*gamma)/N_tau) and dynamical QCD Herbst concentration at rate c_P = N*kappa_QCD/(8 N_tau). All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR STATIC QUARK–ANTIQUARK
FREE ENERGY, COLOR-SINGLET VS. ADJOINT CHANNEL
DECOMPOSITION, AND POLYAKOV-CORRELATOR CONCENTRATION IN
SU(N) LATTICE GAUGE THEORY AND QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the
static quark–antiquark free energy FQ ¯
Q(r) = −1
Nτ ln Cav(r), its color-singlet versus color-adjoint
decomposition Cav(r) =
1
N2 C1(r) + N2−1
N2 Cadj(r), and spatially averaged Polyakov-loop correlator
concentration in SU(N) lattice gauge theory and dynamical lattice QCD (N ≥2) on periodic
Euclidean tori Λ = TNτ × Td−1
Ns . First (Theorem 2.1), for pure SU(N) Wilson gauge theory at
every β > 0 on Λ with Ns ≥4 even, spatial transfer-matrix reflection positivity proves strict
positivity Cav(r) > 0, log-convexity Cav(r)2 ≤Cav(r −1)Cav(r + 1), and hence monotonicity
and concavity of FQ ¯
Q(r) (a non-negative, non-increasing discrete thermal force fQ ¯
Q(r) ≥0) on
0 ≤r ≤Ns/2, together with the exact SU(N) Fierz color-channel decomposition and entropy-gap
sandwich F1(r) ≤FQ ¯
Q(r) ≤F1(r) + 2 ln N
Nτ
under channel positivity (C1(r) ≥Cav(r) > 0, Cadj(r) ≥
0). Second (Theorem 3.1), in 2D SU(2) Wilson Yang–Mills, exact axial-gauge integration on the
infinite spatial cylinder (Ns →∞) yields C(2D)
1
(r) = (I2(β)/I1(β))Nτ r, C(2D)
av
(r) =
1
4C(2D)
1
(r),
F (2D)
Q ¯
Q (r) = r ln(I1/I2) + 2 ln 2
Nτ , and exact adjoint vanishing C(2D)
adj (r) ≡0, whereas on the finite
periodic torus TNτ × TNs non-contractible winding modes strictly activate the adjoint channel:
Cadj(0; Ns) =
1
3
Sexc
1+Sexc > 0 and FQ ¯
Q(0; Ns) <
2 ln 2
Nτ
(Sexc := P∞
n=1(In+1(β)/I1(β))Nτ Ns). Third
(Theorem 4.1), in pure 4D SU(N) Yang–Mills (κYM = N( 1
2 −24γ) > 0, γ = β/N 2), exact ZN center
symmetry and Bakry–Émery hypercontractivity yield the all-distance static Q ¯Q free-energy lower
bound FQ ¯
Q(r) ≥
1
Nτ ln( N2(1/2−24γ)
Nτ
) whenever N 2( 1
2 −24γ) > Nτ; in full dynamical 4D SU(N)
QCD (κQCD > 0), the spatially averaged correlator bCav(r) obeys Vs Var( bCav(r)) ≤
4Nτ
NκQCD and
Herbst sub-Gaussian concentration at per-spatial-site rate cP =
NκQCD
8Nτ
(exponent −cP Vst2). Ana-
lytic proofs appear in Sections 2–4; 22 discrete benchmark rows are certified in 140-digit mpmath.iv
arithmetic (zero black-box special functions, zero quadrature) and checked in standalone zero-axiom
Lean 4.36.0.
1. Introduction
The thermal free energy FQ ¯Q(r, T) of a static quark–antiquark pair separated by distance r
at temperature T = 1/(aNτ)—extracted from the two-point correlator of fundamental Polyakov
loops [5, 2]—is a cornerstone observable of finite-temperature Yang–Mills theory and lattice QCD.
In the color tensor product N ⊗¯N = 1 ⊕Adj, the gauge-invariant color-averaged Polyakov corre-
lator Cav(r) mixes an attractive color-singlet channel C1(r) and a color-adjoint (triplet for N = 2,
octet for N = 3) channel Cadj(r) weighted by their color degeneracies 1/N2 and (N2 −1)/N2 [7, 2].
Disentangling these channels rigorously without relying on perturbation theory or cluster expan-
sions clarifies how concavity of FQ ¯Q(r), finite-volume winding modes, and large-N concentration
govern heavy-quark thermodynamics.
In this paper we establish three cluster-expansion-free non-perturbative theorems on periodic
Wilson lattices [9] (with Kogut–Susskind staggered quarks [3] in 4D dynamical QCD):
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) Spatial transfer-matrix positivity, concavity of FQ ¯Q(r), and singlet–adjoint sand-
wich (Theorem 2.1): At every β > 0 and N ≥2 in pure SU(N) Wilson gauge the-
ory (Ns ≥4 even), Osterwalder–Seiler spatial reflection positivity [8] proves Cav(r) > 0,
log-convexity Cav(r)2 ≤Cav(r −1)Cav(r + 1), monotonicity and concavity of FQ ¯Q(r) on
0 ≤r ≤Ns/2, and the exact SU(N) Fierz color-channel decomposition with entropy-gap
sandwich F1(r) ≤FQ ¯Q(r) ≤F1(r) + 2 ln N
Nτ .
(2) Exact 2D SU(2) channel separation and finite-volume adjoint activation (Theo-
rem 3.1): Exact axial-gauge and Migdal character integration [6] prove that C(2D)
adj (r) ≡0
identically on the infinite spatial cylinder (Ns →∞), where F (2D)
Q ¯Q (r) = r ln(I1/I2) + 2 ln 2
Nτ
saturates the upper entropy-gap bound, while finite periodic spatial extent Ns < ∞strictly
activates Cadj(0; Ns) = 1
3
Sexc
1+Sexc > 0 and pulls FQ ¯Q(0; Ns) strictly below 2 ln 2
Nτ .
(3) 4D Bakry–Émery all-distance free-energy lower bound and dynamical QCD
concentration (Theorem 4.1): Inside the Bakry–Émery window [1, 4], pure 4D SU(N)
Yang–Mills obeys the volume-uniform lower bound FQ ¯Q(r) ≥N−1
τ
ln(N2( 1
2 −24γ)/Nτ)
(growing logarithmically in N), while full dynamical 4D QCD (Nf staggered flavors) satisfies
Vs Var( bCav(r)) ≤4Nτ/(NκQCD) and Herbst sub-Gaussian concentration at per-spatial-site
rate cP = NκQCD/(8Nτ) (accelerating as O(N2) at large N).
2. Spatial Transfer-Matrix Positivity and Singlet–Adjoint Decomposition
Let Λ = TNτ × Td−1
Ns
(d ≥2, Nτ ≥2, Ns ≥4 even, spatial volume Vs = Nd−1
s
, spacetime volume
V = NτVs, |E| = dV ) carry link variables U ∈SU(N)|E| (N ≥2) with normalized Haar measure
dU and Wilson action
(1)
SW (U) := β
X
p∈P

1 −1
N Re Tr Up

,
β > 0,
γ := β
N2 ,
summed over unoriented plaquettes p. At each spatial site x ∈Td−1
Ns , define the SU(N) Polyakov-
loop holonomy and its normalized trace
(2)
P(x) :=
Nτ−1
Y
τ=0
U(x,τ),d ∈SU(N),
Φ(x) := 1
N Tr P(x) ∈C,
|Φ(x)| ≤1.
For any spatial separation r ∈Td−1
Ns , define the gauge-invariant color-averaged Polyakov-loop
correlator Cav(r) := ⟨Φ(0) Φ(r)⟩=
1
N2 ⟨Tr P(0) Tr P(r)†⟩; for on-axis separations r = (r, 0⊥)
(r ∈{0, 1, . . . , Ns} along ˆe1), we write Cav(r) := Cav(r, 0⊥) and define the static Q ¯Q free energy
(in lattice units a = 1, T = 1/Nτ):
(3)
Cav(r) :=

Φ(0) Φ(r)

=
1
N2

Tr P(0) Tr P(r)†
,
FQ ¯Q(r) := −1
Nτ
ln Cav(r).
Fixing any spatial parallel transporter W(0, r) ∈SU(N) on the τ = 0 time slice from 0 to r
(with W(0, 0) = IN, or equivalently working in Coulomb gauge where W ≡IN), let eP(r) :=
W(0, r)P(r)W(0, r)† ∈SU(N) and define the color-singlet and color-adjoint correlators (with
SU(N) generators Tr(T aT b) = 1
2δab):
C1(r) := 1
N

Tr
P(0) eP(r)†
,
F1(r) := −1
Nτ
ln C1(r),
Cadj(r) :=
2
N2 −1
N2−1
X
a=1

Tr
T aP(0) T a eP(r)†
.
(4)
Note that at r = 0, W(0, 0) = IN gives P(0) eP(0)† = IN, hence C1(0) = 1 and F1(0) = 0 identically.


STATIC Q ¯Q FREE ENERGY, SINGLET–ADJOINT CHANNELS, AND POLYAKOV CONCENTRATION
3
Theorem 2.1 (Spatial Transfer-Matrix Positivity, Concavity of FQ ¯Q, and Singlet–Adjoint Sand-
wich). For pure SU(N) Wilson gauge theory (N ≥2) at every β > 0 on Λ = TNτ × Td−1
Ns
with
d ≥2, Nτ ≥2, and Ns ≥4 even:
(1) Strict positivity, log-convexity, and concavity of FQ ¯Q(r): For every r ∈{0, 1, . . . , Ns},
Cav(r) = Cav(Ns −r) > 0, and for every 1 ≤r ≤Ns −1,
(5)
Cav(r)2 ≤Cav(r −1) Cav(r + 1).
Consequently, FQ ¯Q(r) is well-defined, real, monotonically non-decreasing, and concave on
0 ≤r ≤Ns/2; equivalently, the discrete thermal force fQ ¯Q(r) := FQ ¯Q(r + 1) −FQ ¯Q(r)
satisfies
(6)
fQ ¯Q(0) ≥fQ ¯Q(1) ≥· · · ≥fQ ¯Q(Ns/2 −1) ≥0.
(2) Exact color-channel decomposition and entropy-gap sandwich:
For every r ∈
{0, . . . , Ns} and every spatial connector W(0, r) (in particular at every β ≥0),
(7)
Cav(r) =
1
N2 C1(r) + N2 −1
N2
Cadj(r).
Whenever channel positivity holds at separation r—namely C1(r) ≥Cav(r) > 0 (singlet
dominance) and Cadj(r) ≥0 (non-negative adjoint weight)—the color-averaged free energy
is sandwiched tightly between F1(r) and F1(r) + 2 ln N
Nτ :
(8)
F1(r) ≤FQ ¯Q(r) ≤F1(r) + 2 ln N
Nτ
.
Proof. For part (1), treat the spatial coordinate x1 ∈ZNs as the transfer direction. By Osterwalder–
Seiler reflection positivity [8], the spatial transfer matrix Ts on Hs = L2(SU(N)E⊥) (where E⊥
denotes the links within a constant-x1 hyperplane) is compact, self-adjoint, and positive semidefinite
(Ts ≥0), with eigenvalues λ0 ≥λ1 ≥· · · ≥0 and a strictly positive Perron–Frobenius ground
state ψ0(U⊥) > 0 (λ0 > 0) because Ts has a strictly positive continuous integral kernel. Because
P(x1, 0⊥) contains only temporal links inside the single hyperplane x1, O(U⊥) := Φ(0, 0⊥) is a
bounded multiplication operator on Hs, giving the exact periodic spectral representation
(9)
Cav(r) = Tr(O†T r
s OT Ns−r
s
)
Tr(T Ns
s
)
= 1
Z
X
j,k
|Ojk|2 λr
j λNs−r
k
≥0,
where Ojk := ⟨ψj|O|ψk⟩and Z = Tr(T Ns
s
) > 0. Translation invariance and reality of Cav(r) give
Cav(Ns −r) = Cav(r) = Cav(r).
To prove strict positivity Cav(r) > 0 at every β > 0, expand each inter-slice plaquette weight
e
β
N Re Tr(UeWyV †
e W †
x) in its absolutely convergent power series in
β
2N > 0:
e
β
N Re Tr(AB†) =
∞
X
n,k=0
(β/(2N))n+k
n! k!
Tr
A⊗n ⊗¯A⊗k (B⊗n ⊗¯B⊗k)†
.
Substituting this product expansion into the quadratic form ⟨Oψ0, TsOψ0⟩(retaining the inter-slice
normalization factor e−β|E⊥| from (1)) and splitting each connecting link via Wz = W1,zW †
2,z (or
equivalently by gauge invariance of Oψ0 on E⊥) yields a sum of non-negative squares over link
multiplicities {(ne, ke)}e∈E⊥. Retaining the single term with (ne, ke) = (1, 0) on the Nτ temporal
links of P(0, 0⊥) and (0, 0) on all remaining links, integrating the connecting x1-links Wτ ∈SU(N)
along the loop via
R
(Wτ)ab(Wτ)cd dWτ = 1
N δacδbd contracts all indices around the temporal circle


4
LLUÍS ERIKSSON
into Tr P(0, 0⊥) = NO(U⊥), giving
⟨Oψ0, TsOψ0⟩≥e−β|E⊥|
 β
2N2
Nτ
N2
 Z
SU(N)E⊥
|O(U⊥)|2 ψ0(U⊥) e−1
2 S⊥(U⊥) dU⊥
!2
> 0,
since ψ0 > 0, e−1
2 S⊥> 0, and |O(I)|2 = 1. Because ⟨Oψ0, TsOψ0⟩= P
k |Ok0|2λk > 0, there exists
an index k with Ok0̸ = 0 and λk > 0, whence Cav(r) ≥Z−1|Ok0|2λr
kλNs−r
0
> 0 for every 0 ≤r ≤Ns.
Applying Cauchy–Schwarz to (9) for 1 ≤r ≤Ns −1 gives
Cav(r) = 1
Z
X
j,k

|Ojk|λ
r−1
2
j
λ
Ns−r+1
2
k

|Ojk|λ
r+1
2
j
λ
Ns−r−1
2
k

≤
p
Cav(r −1) Cav(r + 1),
proving (5). Hence FQ ¯Q(r) = −1
Nτ ln Cav(r) is concave on {0, . . . , Ns} and symmetric about r =
Ns/2. Concavity gives fQ ¯Q(r) ≥fQ ¯Q(r + 1), and symmetry FQ ¯Q(Ns/2 + 1) = FQ ¯Q(Ns/2 −1) with
concavity at Ns/2 gives FQ ¯Q(Ns/2 −1) ≤FQ ¯Q(Ns/2), i.e., fQ ¯Q(Ns/2 −1) ≥0, proving (6).
For part (2), the SU(N) Fierz completeness relation PN2−1
a=1
T a
ijT a
kl = 1
2(δilδjk −1
N δijδkl) gives,
for any two N × N matrices A and B,
N2−1
X
a=1
Tr(T aAT aB) = 1
2

Tr A Tr B −1
N Tr(AB)

.
Setting A = P(0), B = eP(r)†, using Tr eP(r)† = Tr P(r)†, and taking expectation values yields
(N2 −1)Cadj(r) = N2Cav(r) −C1(r), which rearranges to (7). Finally, C1(r) ≥Cav(r) > 0 implies
F1(r) ≤FQ ¯Q(r), while Cadj(r) ≥0 implies Cav(r) ≥N−2C1(r) and hence FQ ¯Q(r) ≤F1(r) + 2 ln N
Nτ ,
proving (8).
□
3. Exact 2D SU(2) Channel Separation and Finite-Volume Adjoint Activation
Consider d = 2 pure SU(2) Wilson Yang–Mills (N = 2, β > 0) with plaquette weight e
β
2 Tr Up =
P∞
n=0 dncn(β)χn(Up), where dn = n + 1, χn is the spin-n/2 irreducible character (χ1(U) = Tr U,
χ2(U) = (Tr U)2 −1), and cn(β) = 2
βIn+1(β) via modified Bessel functions Iν(β) [6]. Let ρn(β) :=
In+1(β)/I1(β) ∈(0, 1) for n ≥1 (ρ0 = 1). On the finite periodic 2D torus TNτ × TNs of area
V = NτNs (Nτ, Ns ≥2), define the excited-representation winding sum
(10)
Sexc(β; Nτ, Ns) :=
∞
X
n=1
In+1(β)
I1(β)
NτNs
> 0,
and let W(0, r) be the straight spatial Schwinger string at τ = 0 connecting 0 to r.
Theorem 3.1 (Exact 2D SU(2) Singlet–Adjoint Separation and Finite-Volume Activation). For
2D SU(2) Wilson Yang–Mills at every β > 0 and Nτ ≥2:
(1) Infinite spatial cylinder (Ns →∞): For every separation r ≥0,
C(2D)
1
(r) =
I2(β)
I1(β)
Nτr
,
C(2D)
av
(r) = 1
4
I2(β)
I1(β)
Nτr
,
C(2D)
adj (r) ≡0,
(11)
F (2D)
1
(r) = r ln I1(β)
I2(β),
F (2D)
Q ¯Q (r) = r ln I1(β)
I2(β) + 2 ln 2
Nτ
.
(12)
In particular, the adjoint channel vanishes identically at every r ≥0, and F (2D)
Q ¯Q (r) sat-
urates the upper entropy-gap bound of (8) with constant linear string tension σ2D(β) =
ln(I1(β)/I2(β)) > 0.


STATIC Q ¯Q FREE ENERGY, SINGLET–ADJOINT CHANNELS, AND POLYAKOV CONCENTRATION
5
(2) Finite periodic torus TNτ × TNs (Ns ≥2): Non-contractible spatial winding modes
strictly break the Haar uniformity of P(0) and activate the adjoint channel at r = 0:
Cav(0; Ns) = 1
4

1 +
Sexc
1 + Sexc

∈
1
4, 1
2

,
Cadj(0; Ns) = 1
3
Sexc
1 + Sexc
> 0,
(13)
FQ ¯Q(0; Ns) = −1
Nτ
ln Cav(0; Ns) < 2 ln 2
Nτ
,
(14)
with limNs→∞Cadj(0; Ns) = 0 exponentially at rate (I2(β)/I1(β))NτNs.
Proof. For part (1), on the spatial cylinder TNτ × [−L, L] with free spatial boundary conditions at
x = ±L (L > r), the spatial links form Nτ disjoint open trees and can be gauge-fixed completely
to Ux(x, τ) ≡I2. In this gauge W(0, r) = I2 and every plaquette is Wτ(x) := Uτ(x, τ)Uτ(x +
1, τ)†. Changing variables from {Uτ(x, τ)}x̸=0 to {Wτ(x)} (unit Haar Jacobian) makes all plaquettes
Wτ(x) mutually independent with single-plaquette density proportional to e
β
2 Tr W , and completely
independent of the column-0 links {Uτ(0, τ)}Nτ−1
τ=0 , which remain i.i.d. Haar-distributed. For each
τ ∈{0, . . . , Nτ −1}, Uτ(r, τ) = M†
τ Uτ(0, τ) where Mτ := Wτ(0) · · · Wτ(r −1). By conjugation
invariance of the single-plaquette weight, E[Wτ(x)] = 1
2⟨Tr U⟩1pI2 = I2(β)
I1(β)I2, so by independence
E[Mτ] = (I2(β)/I1(β))rI2. Conditioning on {Uτ(0, τ)} and taking expectations over the mutually
independent {Mτ}Nτ−1
τ=0
yields
E

P(r)† | {Uτ(0, τ)}

= Uτ(0, Nτ −1)†E[MNτ−1] · · · Uτ(0, 0)†E[M0] =
I2(β)
I1(β)
Nτr
P(0)†.
Multiplying on the left by P(0) and taking 1
2 Tr gives C(2D)
1
(r) = (I2/I1)Nτr. Similarly, conditioning
on {Uτ(0, τ)} yields E[Tr P(0) Tr P(r)† | {Uτ(0, τ)}] = (I2/I1)Nτr| Tr P(0)|2; since P(0) is Haar-
distributed on SU(2), E[| Tr P(0)|2] =
R
χ1(P)2 dP = 1, so C(2D)
av
(r) = 1
4(I2/I1)Nτr. Equation (7)
(N = 2) then yields C(2D)
adj (r) = 1
3(4C(2D)
av
(r) −C(2D)
1
(r)) ≡0, proving (11)–(12) (the same limit
obtains by letting Ns →∞on the periodic torus).
For part (2), cut the periodic torus TNτ × TNs along the non-contractible temporal cycle x = 0
into a cylinder of area V = NτNs with boundary holonomies PL = PR = P(0).
By Migdal’s
character convolution [6], the cylinder kernel is KV (PL, PR) = P∞
n=0 cn(β)V χn(PL)χn(P −1
R ) (since
each torus genus-1 weight carries (n+1)2−2g = 1). Using χn(P −1) = χn(P) on SU(2), the partition
function is Z =
R
KV (P, P) dP = P∞
n=0 cn(β)V , and the SU(2) Clebsch–Gordan decomposition
χ2
n = χ0 + χ2 + · · · + χ2n gives
R
χ2(P)χn(P)2 dP = 1n≥1. Hence
⟨χ2(P(0))⟩= 1
Z
∞
X
n=0
cn(β)V
Z
SU(2)
χ2(P)χn(P)2 dP =
P∞
n=1 ρn(β)V
1 + P∞
n=1 ρn(β)V =
Sexc
1 + Sexc
∈(0, 1),
because Sexc > 0 converges (as ρn(β) ≤(β/2)n/(n + 1)!). Since | Tr P(0)|2 = χ1(P(0))2 = 1 +
χ2(P(0)) and C1(0) = 1, we obtain Cav(0; Ns) = 1
4(1+⟨χ2(P(0))⟩) and Cadj(0; Ns) = 1
3(4Cav(0; Ns)−
1) = 1
3⟨χ2(P(0))⟩, proving (13)–(14).
□
4. 4D Bakry–Émery Free-Energy Lower Bound and Dynamical QCD Concentration
On the 4D periodic torus Λ = TNτ ×T3
Ns (Nτ ≥2, Ns ≥4 even, Vs = N3
s , V = NτVs, |E| = 4V ),
equip SU(N)|E| with the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe), for
which Ric = N
2 I. In pure 4D SU(N) Wilson Yang–Mills (dµYM ∝e−SW dU), define the pure-gauge
curvature margin
(15)
κYM := N
1
2 −24γ

,
γ := β
N2 .


6
LLUÍS ERIKSSON
In full dynamical 4D SU(N) lattice QCD (Nτ, Ns ≥4 even) with Nf degenerate staggered quark fla-
vors of bare mass m > 0—Dirac operator D0 = mI+K0, where (K0ψ)(x) := 1
2
P4
µ=1 ηµ(x)(Ux,µψ(x+
ˆµ)−U †
x−ˆµ,µψ(x−ˆµ)) satisfies K†
0 = −K0 and {ϵ, K0} = 0 with staggered signs ηµ(x) = (−1)
∑
ν<µ xν
and ϵ(x) = (−1)
∑
ν xν, and dynamical measure dµdyn ∝e−SW (det D0)Nf dU—define
(16)
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
For any spatial separation r ∈T3
Ns, define the spatially averaged Polyakov-correlator estimator
(17)
bCav(r) := 1
Vs
X
x∈T3
Ns
Re
Φ(x) Φ(x + r)

,
which satisfies Eµdyn[ bCav(r)] = Cav(r) by translation and charge-conjugation (U 7→U ∗) invariance.
Theorem 4.1 (4D Bakry–Émery Free-Energy Lower Bound and Polyakov-Correlator Concentra-
tion). Let Λ = TNτ × T3
Ns (Ns ≥4 even, N ≥2).
(1) Pure 4D Yang–Mills all-distance free-energy lower bound: Whenever Nτ ≥2 and
κYM = N( 1
2 −24γ) > 0, µYM satisfies LSI(κYM) and the pointwise Polyakov gradient
satisfies
(18)


∇Re Φ(0)


2
HS +


∇Im Φ(0)


2
HS ≤Nτ
N .
Consequently, for every spatial separation r ∈T3
Ns (uniformly in Vs = N3
s ),
(19)


Cav(r)


 ≤Cav(0) ≤
Nτ
NκYM
=
Nτ
N2( 1
2 −24γ).
In particular, whenever N2( 1
2 −24γ) > Nτ and β > 0, every on-axis separation 0 ≤r ≤Ns
obeys the strictly positive all-distance static Q ¯Q free-energy lower bound
(20)
FQ ¯Q(r) ≥FQ ¯Q(0) ≥1
Nτ
ln
 
N2( 1
2 −24γ)
Nτ
!
> 0.
(2) Dynamical 4D QCD Polyakov-correlator concentration: Let Nτ, Ns ≥4 be even and
κQCD > 0. Then µdyn satisfies LSI(κQCD), and for every r ∈T3
Ns and every U ∈SU(N)|E|,
(21)


∇bCav(r)


2
HS ≤4Nτ
NVs
.
Consequently, the variance and sub-Gaussian tails of bCav(r) obey (uniformly in Vs)
(22)
Vs Varµdyn
 bCav(r)

≤
4Nτ
NκQCD
,
µdyn


 bCav(r) −Cav(r)


 ≥t

≤2 exp
−cP Vst2
for all t > 0, with exact per-spatial-site Herbst concentration rate cP := NκQCD
8Nτ
.
Proof. In d = 4, each link belongs to 2(d −1) = 6 unoriented plaquettes, and Cauchy–Schwarz
across the four links of each plaquette gives | Hess SW [X, X]| ≤
24β
N ∥X∥2
HS = 24γN∥X∥2
HS, so
Ric + Hess SW ≥κYMI and Bakry–Émery yields LSI(κYM) [1]. For dynamical staggered quarks
(Nτ, Ns ≥4 even), disjointness of the 2|E| hopping blocks and chiral trace cancellation give
| Hess(−ln det D0)[X, X]| ≤m+1
2m2 ∥X∥2
HS, so Nf flavors yield Ric + Hess VQCD ≥κQCDI and hence
LSI(κQCD).
For part (1), only the Nτ temporal links eτ = ((0, τ), 4) enter Φ(0). Along Ueτ (s) = Ueτ esXeτ
(Xeτ ∈su(N)), ∂Xeτ Φ(0) =
1
N Tr(QτXeτ ) where Qτ ∈SU(N) is a cyclic permutation of P(0).


STATIC Q ¯Q FREE ENERGY, SINGLET–ADJOINT CHANNELS, AND POLYAKOV CONCENTRATION
7
Using X†
eτ = −Xeτ , the real and imaginary parts are Hilbert–Schmidt inner products against the
su(N)-projections A1,τ of −1
2(Qτ −Q†
τ) and A2,τ of + i
2(Qτ + Q†
τ). Because orthogonal projection
onto su(N) contracts Hilbert–Schmidt norm, the parallelogram law gives
∥A1,τ∥2
HS + ∥A2,τ∥2
HS ≤1
4∥Qτ −Q†
τ∥2
HS + 1
4∥Qτ + Q†
τ∥2
HS = ∥Qτ∥2
HS = N.
Dividing by N2 and summing over τ = 0, . . . , Nτ −1 proves (18). By exact ZN center symmetry of
pure Wilson Yang–Mills, ⟨Re Φ(0)⟩= ⟨Im Φ(0)⟩= 0. Applying the Poincaré inequality (Var(f) ≤
κ−1
YME[∥∇f∥2
HS]) to Re Φ(0) and Im Φ(0) and adding gives
Cav(0) = Var(Re Φ(0)) + Var(Im Φ(0)) ≤
1
κYM
E
h
∥∇Re Φ(0)∥2
HS + ∥∇Im Φ(0)∥2
HS
i
≤
Nτ
NκYM
.
Cauchy–Schwarz and translation invariance give |Cav(r)| ≤Cav(0), proving (19). For on-axis r at
β > 0, Theorem 2.1(1) gives Cav(r) > 0, so taking −1
Nτ ln(·) proves (20).
For part (2), spatial links do not enter bCav(r), while each of the VsNτ temporal links e = ((x, τ), 4)
enters via the two terms y = x and y = x −r in (17) (giving factor 2 when r = 0):
∂Xe bCav(r) = 1
Vs
Re
∂XeΦ(x)
Φ(x + r) + Φ(x −r)

.
Writing ∂XeΦ(x) = 1
N Tr(QeXe) (Qe ∈SU(N), ∥Qe∥HS =
√
N) and |Φ(x + r)+Φ(x −r)| ≤2 gives


∂Xe bCav(r)


 ≤
2
NVs


Tr(QeXe)


 ≤
2
NVs
∥Qe∥HS∥Xe∥HS =
2
√
N Vs
∥Xe∥HS,
hence ∥∇e bCav(r)∥2
HS ≤
4
NV 2
s . Summing over all VsNτ temporal links proves (21). Applying the
Poincaré inequality and Herbst’s sub-Gaussian concentration inequality [4] (µdyn(|f −Ef| ≥t) ≤
2 exp(−κQCD
2L2 t2) with L2 = 4Nτ
NVs ) yields (22).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_qqbar_free_energy.py
in true 140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special
functions and zero numerical quadrature: modified Bessel functions Iν(β) are enclosed via exact
power series plus rigorous geometric tail remainders, and Sexc in (10) is enclosed via 45 partial
terms plus the rigorous tail bound In+1(β)/I1(β) ≤(β/2)n/(n + 1)!. Every bound is rounded out-
ward at scale 1012 (archived in certs_qqbar_free_energy.json) and again outward to 6 decimals
in Tables 1–3. The standalone zero-import Lean 4.36.0 file QqbarFreeEnergyCerts.lean checks
all 22 scaled rows, finite-volume adjoint suppression, and 4D large-N monotonic scaling across 7
theorems under lean -DwarningAsError=true with 0 sorry and 0 axioms (analytic proofs remain
paper-level in Sections 2–4). Four independent pytest checks verify the exact SU(N) Fierz decom-
position (7) on random SU(2) and SU(3) matrices, cross-check 2D SU(2) values against 64-point
Gauss–Legendre Weyl quadrature, validate the 4D gradient bounds (18) and (21) by central finite
differences, and independently recompute all 22 JSON rows at 100-digit precision.
6. Scope and Limitations
(1) Lattice units and multiplicative Polyakov-loop renormalization: All free energies
FQ ¯Q(r) and F1(r) in Theorems 2.1–4.1 are bare lattice free energies at unit spacing a = 1;
in 4D continuum scaling, F ren
Q ¯Q(r, T) = FQ ¯Q(r, T) −2F∞(a) subtracts the r-independent
ultraviolet self-energy divergence of the two static quark lines [2], leaving the discrete force
fQ ¯Q(r) = FQ ¯Q(r + 1) −FQ ¯Q(r) and the singlet–adjoint entropy gap 2 ln N
Nτ
free of self-energy
counterterms.


8
LLUÍS ERIKSSON
Table 1. Certified 140-digit 2D SU(2) finite-torus (TNτ × TNs) color-averaged cor-
relator Cav(0; Ns), finite-volume adjoint activation Cadj(0; Ns) > 0, free energy
FQ ¯Q(0; Ns) < 2 ln 2
Nτ , and infinite-cylinder linear potential F (2D)
1
(1) = ln(I1/I2) (The-
orem 3.1, outward-rounded to 6 decimals).
Note
2 ln 2
2
≈0.693147 and
2 ln 2
4
≈
0.346574.
(β, Nτ, Ns)
Cav(0; Ns)
Cadj(0; Ns)
FQ ¯
Q(0; Ns)
F (2D)
1
(1)
(2, 2, 2)
[0.258574, 0.258575]
[0.011432, 0.011433]
[0.676286, 0.676287]
[0.836723, 0.836724]
(2, 2, 4)
[0.250309, 0.250310]
[0.000412, 0.000413]
[0.692528, 0.692529]
[0.836723, 0.836724]
(3, 2, 2)
[0.274276, 0.274277]
[0.032368, 0.032369]
[0.646809, 0.646810]
[0.565768, 0.565769]
(3, 2, 4)
[0.252679, 0.252680]
[0.003572, 0.003573]
[0.687816, 0.687817]
[0.565768, 0.565769]
(4, 2, 2)
[0.291950, 0.291951]
[0.055933, 0.055934]
[0.615586, 0.615587]
[0.418478, 0.418479]
(4, 2, 4)
[0.258535, 0.258536]
[0.011380, 0.011381]
[0.676361, 0.676362]
[0.418478, 0.418479]
(4, 4, 2)
[0.258535, 0.258536]
[0.011380, 0.011381]
[0.338180, 0.338181]
[0.418478, 0.418479]
(5, 2, 2)
[0.308023, 0.308024]
[0.077364, 0.077365]
[0.588790, 0.588791]
[0.329420, 0.329421]
Table 2. Certified 140-digit pure 4D SU(N) Yang–Mills Bakry–Émery correlator
ceiling Cav(r) ≤
Nτ
N2(1/2−24γ) and all-distance static Q ¯Q free-energy lower bound
FQ ¯Q(r) ≥
1
Nτ ln( N2(1/2−24γ)
Nτ
) (Theorem 4.1(1)).
N
γ
Nτ
κYM ≥
Cav(r) ≤
FQ ¯
Q(r) ≥
3
1/100
2
0.779999
0.854701
0.078501
4
1/100
2
1.040000
0.480770
0.366183
4
1/100
4
1.040000
0.961539
0.009805
6
1/100
4
1.559999
0.427351
0.212537
8
1/100
4
2.080000
0.240385
0.356378
8
1/60
4
0.799999
0.625001
0.117500
Table 3. Certified 140-digit dynamical 4D SU(N) lattice QCD (Nf = 2, Nτ = 4)
spatially averaged Polyakov-correlator variance ceiling Vs Var( bCav(r)) ≤
4Nτ
NκQCD and
Herbst rate cP = NκQCD
8Nτ
(Theorem 4.1(2)).
N
γ
m
κQCD ≥
Vs Var( bCav(r)) ≤
cP ≥
3
1/200
3
0.695555
7.667732
0.065208
3
1/100
3
0.335555
15.894040
0.031458
3
1/100
4
0.467499
11.408200
0.043828
3
1/80
4
0.287499
18.550725
0.026953
4
1/100
3
0.595555
6.716418
0.074444
4
1/100
4
0.727500
5.498282
0.090937
6
1/100
3
1.115555
2.390439
0.209166
8
1/100
3
1.635555
1.222827
0.408888
(2) Channel positivity hypotheses in d ≥3: In Theorem 2.1(2), the algebraic decomposi-
tion (7) holds unconditionally for every d, N, β, r, whereas C1(r) ≥Cav(r) and Cadj(r) ≥0
are stated as explicit channel-positivity hypotheses for r ≥1 in d ≥3 (proven uncondition-
ally in 2D SU(2) by Theorem 3.1).
(3) Strong-coupling Bakry–Émery window and continuum physics: Theorem 2.1 holds
at every β > 0, whereas Theorem 4.1 operates strictly inside the strong-coupling Bakry–
Émery window (γ < 1/48, heavy staggered quarks for Nf > 0). Establishing confinement,


STATIC Q ¯Q FREE ENERGY, SINGLET–ADJOINT CHANNELS, AND POLYAKOV CONCENTRATION
9
β
Cadj(0; Ns)
2
3
4
5
0
0.02
0.04
0.06
0.08
cylinder: Cadj ≡0
Ns = 2 (Nτ = 2)
Ns = 4 (Nτ = 2)
(a) 2D SU(2) Adjoint Activation
N
4D Certified Bounds
3
4
6
8
0
0.1
0.2
0.3
0.4
0.5
Pure YM FQ ¯
Q LB
Dyn. QCD cP
(b) 4D Large-N Bounds (γ =
1
100, Nτ = 4)
Figure 1. (a) Exact 2D SU(2) finite-torus adjoint activation Cadj(0; Ns) versus β
at Nτ = 2 (Table 1), vanishing identically on the infinite spatial cylinder (Ns →∞,
Theorem 3.1). (b) Large-N growth of the pure 4D Yang–Mills all-distance FQ ¯Q(r)
lower bound (Table 2) and the dynamical 4D QCD (Nf = 2, m = 3) Polyakov-
correlator Herbst rate cP (Table 3) at γ = 1/100, Nτ = 4 (Theorem 4.1).
deconfinement critical temperatures Tc, or a continuum 4D Yang–Mills mass gap at weak
coupling remains completely open; no continuum mass-gap claim is made here.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. O. Kaczmarek, F. Karsch, P. Petreczky, and F. Zantow, Heavy quark–antiquark free energy and the renormalized
Polyakov loop, Physics Letters B 543 (2002), no. 1–2, 41–47.
3. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
4. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
5. Larry D. McLerran and Benjamin Svetitsky, Quark liberation at high temperature: A Monte Carlo study of SU(2)
gauge theory, Physical Review D 24 (1981), no. 2, 450–460.
6. A. A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
7. Sudhir Nadkarni, Non-Abelian Debye screening. II. The singlet potential, Physical Review D 34 (1986), no. 12,
3904–3911.
8. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-64RGB9MSV185KT2T/
