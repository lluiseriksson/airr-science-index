# Exact Non-Perturbative Bounds for Static-Quark and Heavy-Light SU(N) Lattice QCD: Heavy-Quark Spin Symmetry, Murnaghan-Nakayama Finite-Temperature B-Meson Correlators, and 4D Bakry-Emery Controls

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5DY916N9X09TJANK/](https://airr.science/papers/ARR-2026-5DY916N9X09TJANK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5DY916N9X09TJANK/ARR-2026-5DY916N9X09TJANK-v1.pdf](https://airr.science/papers/ARR-2026-5DY916N9X09TJANK/ARR-2026-5DY916N9X09TJANK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5DY916N9X09TJANK` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** heavy quark effective theory, Eichten-Hill static action, heavy-quark spin symmetry, B meson, Murnaghan-Nakayama rule, Combes-Thomas decay, Bakry-Emery curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.62/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24667073](https://doi.org/10.5281/zenodo.24667073) · **ARK:** [ark:/77985/a1arr20265dy916n9x09tjank.v1](https://n2t.net/ark:/77985/a1arr20265dy916n9x09tjank.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Static-Quark and Heavy-Light SU(N) Lattice QCD: Heavy-Quark Spin Symmetry, Murnaghan-Nakayama Finite-Temperature B-Meson Correlators, and 4D Bakry-Emery Controls. AIRR.SCIENCE, ARR-2026-5DY916N9X09TJANK (v1). https://airr.science/papers/ARR-2026-5DY916N9X09TJANK/ https://doi.org/10.5281/zenodo.24667073

```bibtex
@article{arr_2026_5dy916n9x09tjank,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Static-Quark and Heavy-Light SU(N) Lattice QCD: Heavy-Quark Spin Symmetry, Murnaghan-Nakayama Finite-Temperature B-Meson Correlators, and 4D Bakry-Emery Controls}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5DY916N9X09TJANK (v1)},
  url     = {https://airr.science/papers/ARR-2026-5DY916N9X09TJANK/},
  doi     = {10.5281/zenodo.24667073},
}
```

## Abstract

We establish three cluster-expansion-free, rigorous non-perturbative theorems for Eichten-Hill static-quark and heavy-light SU(N) lattice QCD (N >= 2) on even periodic tori: (1) exact pointwise all-coupling heavy-quark spin symmetry C_{B*,k}^W(t;U) = C_B^W(t;U), all-field 3D spatial clover chromomagnetic bound ||sum_k sigma_k x B_k^clov||_op <= 3 (controlling O(1/M_Q) hyperfine shifts by 3|c_B|/M_Q), and sharp all-coupling Combes-Thomas binding-energy floors E_B^st >= arsinh(m_q), E_{Lambda_b}^st >= (N-1) arsinh(m_q) and E_B^W >= ln(1+m_q), E_{Lambda_b}^W >= (N-1) ln(1+m_q); (2) exact 1D finite-temperature periodic-circle static-light Wilson B-meson correlator via the Murnaghan-Nakayama rule on SU(N), collapsing all windings l not in {0, N} to yield <C_B^{(1D, N_tau), W}(t; m_q)>_Haar = N(1+m_q)^{-(t+1)} + (-1)^{N-1}(1+m_q)^{-(t+1+N N_tau)}; and (3) 4D full dynamical staggered QCD Bakry-Emery curvature kappa_QCD > 0 establishing O(N^-2) variance and covariance ceilings on the normalized static-light B-meson correlator B_t and local Polyakov loop P_x. All 22 benchmark entries are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR STATIC-QUARK AND
HEAVY–LIGHT SU(N) LATTICE QCD: HEAVY-QUARK SPIN SYMMETRY,
MURNAGHAN–NAKAYAMA FINITE-TEMPERATURE B-MESON
CORRELATORS, AND 4D BAKRY–ÉMERY CONTROLS
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free, rigorous non-perturbative theorems for
Eichten–Hill static-quark and heavy–light SU(N) lattice QCD (N ≥2) on even periodic tori
Λ = TNτ × Td−1
L
. First, at every gauge coupling β > 0, we prove exact pointwise heavy-quark
spin symmetry CB∗,k(t; U) = CB(t; U) (k ∈{1, 2, 3}) on every gauge conﬁguration U ∈SU(N)|E|,
establish the all-ﬁeld 3D spatial clover chromomagnetic operator bound ∥⃗σ ·⃗Bclov∥op ≤3 control-
ling O(1/MQ) hyperﬁne perturbations by 3|cB|/MQ, and derive zero-boundary-artifact periodic
Combes–Thomas static-light B-meson and Λb-baryon binding-energy ﬂoors Est
B ≥arsinh(mq),
Est
Λb ≥(N −1) arsinh(mq) (staggered) and EW
B
≥ln(1 + mq), EW
Λb ≥(N −1) ln(1 + mq)
(Wilson).
Second, on a ﬁnite periodic 1D circle TNτ with SU(N) Polyakov holonomy W,
we prove that the static-light Wilson B-meson correlator admits the exact winding expansion
P∞
ℓ=0(1 + mq)−(t+1+ℓNτ ) Tr(W ℓ). Applying the Murnaghan–Nakayama rule to the SU(N) Haar
integral R
SU(N) Tr(W ℓ) dW = Nδℓ,0 + (−1)N−1δℓ,N yields the exact two-term closed-form ﬁnite-
temperature correlator ⟨C(1D,Nτ ),W
B
(t; mq)⟩Haar = N(1 + mq)−(t+1) + (−1)N−1(1 + mq)−(t+1+NNτ ),
demonstrating that all higher windings ℓ/∈{0, N} cancel identically while the unique thermal
wrap-around is a signed baryonic N-winding mode with sign (−1)N−1.
Third, for full dy-
namical 4D SU(N) staggered QCD on TNτ × T3
L (Nτ, L ≥4 even), Bakry–Émery curvature
κQCD = N( 1
2 −24γ) −Nf( 1
mq +
1
2m2q ) > 0 proves O(N −2) variance suppression for both the
normalized static-light B-meson correlator Bt and the local Polyakov loop Px, alongside O(N −2)
heavy-light–Polyakov covariance control | Cov(Bt, Px)|. All 22 benchmark entries across Tables 1–3
are certiﬁed in 140-digit outward-rounded interval arithmetic, independently tested (4/4 pytest),
and veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0 arithmetic kernel.
1. Introduction
Heavy Quark Eﬀective Theory (HQET) on the lattice—formulated in the static limit by Eichten
and Hill [5, 6]—replaces a heavy quark (b-quark) propagator by a temporal Wilson line, exposing
heavy-quark spin symmetry (HQSS) (MB∗= MB as MQ →∞) [7] and systematically organizing
1/MQ chromomagnetic hyperﬁne splittings [10]. Despite the central role of static-light B mesons
and Λb baryons in precision ﬂavor physics, rigorous cluster-expansion-free bounds on static-light
binding energies, exact ﬁnite-temperature SU(N) Haar winding cancellations, and dynamical 4D
Bakry–Émery ﬂuctuation controls [1, 2] have remained largely unformalized.
In this paper we establish three self-contained non-perturbative theorems for static-quark and
heavy–light SU(N) lattice QCD (N ≥2):
(1) Pointwise HQSS, 3D clover chromomagnetic bound, and all-coupling B/Λb
binding-energy ﬂoors (Theorem 2.1): At every coupling β > 0, we prove CB∗,k(t; U) =
CB(t; U) pointwise on every gauge conﬁguration U, establish ∥⃗σ ·⃗Bclov∥op ≤3 (bounding
the O(1/MQ) chromomagnetic insertion norm by 3|cB|/MQ), and prove sharp all-coupling
Combes–Thomas [3] binding-energy ﬂoors Est
B ≥arsinh(mq), Est
Λb ≥(N −1) arsinh(mq)
and EW
B ≥ln(1 + mq), EW
Λb ≥(N −1) ln(1 + mq).
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(2) Exact 1D Murnaghan–Nakayama ﬁnite-temperature SU(N) B-meson corre-
lator (Theorem 3.1):
On TNτ at β = 0, the exact Haar-averaged static-light Wil-
son correlator collapses via the Murnaghan–Nakayama rule [9] to two exact terms:
⟨C(1D,Nτ),W
B
(t; mq)⟩Haar = N(1 + mq)−(t+1) + (−1)N−1(1 + mq)−(t+1+NNτ), exposing exact
baryonic N-winding thermal shifts with fermionic sign (−1)N−1.
(3) 4D dynamical Bakry–Émery heavy-light ﬂuctuation and Polyakov covariance
controls (Theorem 4.1): Self-contained derivations of RicSU(N) =
N
2 I, | Hess SW | ≤
24γN∥X∥2
HS, and staggered fermion Hessians establish κQCD > 0, proving O(N−2) variance
ceilings for Bt and Px and O(N−2) static-light–Polyakov covariance control | Cov(Bt, Px)|.
All 22 benchmark entries across Tables 1–3 are certiﬁed in 140-digit outward-rounded inter-
val arithmetic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special
functions, zero quadrature), cross-checked via independent tests (4/4 pytest passing), and their
1012-scaled integer inequalities are mechanically veriﬁed in a standalone zero-import, zero-axiom
Lean 4.36.0 arithmetic kernel (StaticLightHqetCerts.lean) [4].
2. Pointwise HQSS, Chromomagnetic Bound, and All-Coupling Mass Floors
Let Λ = TNτ × Td−1
L
(d ≥1, Nτ, L ≥2 even, V = |Λ|, |E| = dV coordinate link variables
(x, µ), one per undirected lattice edge) carry SU(N) gauge links Ue with normalized product Haar
probability measure dU and Wilson gauge action SW (U) :=
β
N
P
p Re Tr(IN −Up) [11]. Deﬁne
the forward temporal Wilson line W0(t; x; U) := Qt−1
τ=0 U((τ,x),0) ∈SU(N) (ordered left-to-right
from τ = 0 to τ = t −1), so that under gauge transformations U(x,µ) 7→g(x)U(x,µ)g(x + ˆµ)†, its
adjoint W0(t; x; U)† = U†
((t−1,x),0) · · · U†
((0,x),0) transforms covariantly as g(t, x)W0(t; x; U)†g(0, x)†.
The Eichten–Hill static quark propagator [5] for t ∈{1, . . . , Nτ −1} is
GQ
(t, x), (0, 0); U
 := δx,0
P +
0 ⊗W0(t; 0; U)†,
P +
0 := 1
2
Ins + γ0
.
(1)
Couple GQ to light quarks of bare mass mq > 0, either staggered (ns = 1, Dst(U; mq) := mqI +
1
2
Pd−1
µ=0 ηµ(UµTµ −T †
µU†
µ) with ηµ(x) = (−1)
P
ν<µ xν [8]) or r = 1 Wilson (DW (U; mq) := (mq +
d)I −Pd−1
µ=0(P −
µ UµTµ+P +
µ T †
µU†
µ), P ±
µ = 1
2(Ins ±γµ), with ns = 2⌈d/2⌉Euclidean spinor components:
ns = 4 in d = 4 with Hermitian {γµ, γν} = 2δµνI4, γ5 = γ0γ1γ2γ3, and ns = 2 in d = 1 with
γ0 = σ1, γ(1D)
5
= σ3). Writing xt := (t, 0) and x0 := (0, 0), deﬁne the gauge-invariant static-light
pseudoscalar B and spatial vector B∗
k (k ∈{1, 2, 3} in d = 4) Wilson correlators
CW
B (t; U) := Tr
γ5 GQ(xt, x0; U) γ5 GW
q (x0, xt; U)
,
(2)
CW
B∗,k(t; U) := Tr
γk GQ(xt, x0; U) γk GW
q (x0, xt; U)
,
the staggered static-light B-meson correlator Cst
B(t; U) := Trcol
W0(t; 0; U)† Gst
q (xt, x0; U)†, and
the color-singlet heavy–light baryon (Λb = QqN−1) correlators formed by contracting one static
line W0(t; 0; U)† with N −1 light propagators (explicitly, in the staggered sector, Cst
Λb(t; U) :=
1
(N−1)!ϵa1···aN ϵb1···bN (W †
0)a1b1
QN
j=2(Gst
q (xt, x0))ajbj, and identically for a ﬁxed unit spinor projec-
tion (v† ⊗IN)GW
q (xt, x0)(v ⊗IN) in the Wilson sector). In d = 4, deﬁne the 3D spatial clover
chromomagnetic operator Omag(x; U) :=
cB
2MQ
P3
k=1 σk ⊗Bclov
k
(x; U) where Bclov
k
:= 1
2ϵkijF clov
ij
and
F clov
ij
:= 1
8i(Qij−Q†
ij) is the Hermitian four-plaquette clover average in the spatial (i, j) plane [6]. Ef-
fective static-light binding energies are deﬁned by EO := lim inft→∞lim infNτ→∞
−1
t ln |⟨CO(t)⟩|
.
Theorem 2.1 (Pointwise HQSS, 3D chromomagnetic bound, and all-coupling B/Λb mass ﬂoors).
Let d ≥1, N ≥2, Nτ, L ≥2 even, β > 0, mq > 0, and let ⟨·⟩denote expectation under any positive
gauge–fermion measure dµ(U) ∝e−SW (U)wf(U) dU (wf(U) > 0).


EXACT BOUNDS FOR STATIC-QUARK AND HEAVY–LIGHT SU(N) LATTICE QCD
3
(1) Exact pointwise heavy-quark spin symmetry (d = 4): For every gauge conﬁguration
U ∈SU(N)|E|, every t ∈{1, . . . , Nτ −1}, and every spatial polarization k ∈{1, 2, 3},
CW
B∗,k(t; U) = CW
B (t; U) = Tr
hP +
0 ⊗W0(t; 0; U)† GW
q (xt, x0; U)†i
,
(3)
implying exact all-coupling degeneracy EW
B∗= EW
B in the static limit MQ →∞.
(2) All-ﬁeld 3D spatial clover chromomagnetic operator bound (d = 4): Uniformly
over every U ∈SU(N)|E| and site x ∈Λ,


3
X
k=1
σk ⊗Bclov
k
(x; U)


op ≤3,


Omag(x; U)


op ≤3|cB|
2MQ
,
(4)
so the spin-triplet vs. spin-singlet O(1/MQ) chromomagnetic hyperﬁne Hamiltonian splitting
obeys |∆E(1)
hyp| ≤3|cB|/MQ at every coupling β > 0.
(3) Sharp all-coupling B-meson and Λb-baryon Combes–Thomas mass ﬂoors: Writ-
ing tp := distTNτ (t, 0), uniformly over every U ∈SU(N)|E| and every β > 0,
Est
B ≥arsinh(mq),
Est
Λb ≥(N −1) arsinh(mq),
(5)
EW
B ≥ln(1 + mq),
EW
Λb ≥(N −1) ln(1 + mq),
with the staggered Combes–Thomas lower bounds strictly exceeding the Wilson lower bounds
(Est,lb
B
:= arsinh(mq) > ln(1 + mq) =: EW,lb
B
and Est,lb
Λb
> EW,lb
Λb
) for all mq > 0.
Proof. For part (1), Wilson γ5-Hermiticity gives GW
q (x0, xt; U) = γ5GW
q (xt, x0; U)†γ5. Substituting
into (2) and using γ2
5 = I4 yields CW
B (t; U) = Tr[γ5GQγ2
5G†
qγ5] = Tr[GQG†
q]. For k ∈{1, 2, 3},
{γk, γ0} = 0 and {γ0, γ5} = 0 give γ5γkP +
0 γkγ5 = γ5P −
0 γ5 = P +
0 , so CW
B∗,k(t; U) = Tr[γ5γk(P +
0 ⊗
W †
0)γkγ5G†
q] = Tr[(P +
0 ⊗W †
0)G†
q] = CW
B (t; U), proving (3).
For part (2), each spatial clover sum Qij averages 4 unitary plaquettes, so ∥F clov
ij
∥op = 1
8∥Qij −
Q†
ij∥op ≤1. Since ∥σk∥op = 1, the triangle inequality over k = 1, 2, 3 proves ∥P3
k=1 σk⊗Bclov
k
∥op ≤3
and (4); consequently the diﬀerence between spin-triplet and spin-singlet ﬁrst-order expectation
values obeys |⟨B∗|Omag|B∗⟩−⟨B|Omag|B⟩| ≤2∥Omag∥op ≤3|cB|/MQ.
For part (3), writing x = (τ, x) and conjugating Dst and DW by the periodic triangle
weight (Ωαψ)(τ, x)
:=
eα distTNτ (τ,0)ψ(τ, x) (as in [3]) yields the zero-boundary-artifact all-
ﬁeld propagator bounds ∥Gst
q (xt, x0; U)∥op ≤e−αtp/(mq −sinh α) (∀α ∈(0, arsinh mq)) and
∥GW
q (xt, x0; U)∥op ≤e−αtp/(mq + 1 −eα) (∀α ∈(0, ln(1 + mq))). Since W0(t; 0; U)† is unitary,
|Cst
B(t; U)| ≤N∥Gst
q (xt, x0)∥op and |CW
B (t; U)| ≤nsN
2 ∥GW
q (xt, x0)∥op. For Λb, Laplace expansion
along row a1 expresses CΛb(t; U) = PN
a1=1 det M(a1), where the N × N matrix M(a1) has row a1
taken from W †
0 (unit ℓ2-norm) and the remaining N −1 rows from Gq(xt, x0) (each of ℓ2-norm
≤∥Gq(xt, x0)∥op); applying Hadamard’s determinant inequality to each of the N terms yields
|CΛb(t; U)| ≤N∥Gq(xt, x0)∥N−1
op
pointwise for every U. Averaging over dµ(U) > 0, taking Nτ →∞,
t →∞, and α ↑arsinh(mq) or ln(1 + mq) proves (5).
□
3. Exact 1D Murnaghan–Nakayama Finite-Temperature B-Meson Correlator
Consider the 1D ﬁnite-temperature periodic circle TNτ (Nτ ≥2 even) carrying SU(N) temporal
links U0(0), . . . , U0(Nτ −1) with Polyakov holonomy W := QNτ−1
τ=0
U0(τ) ∈SU(N), coupled to an
Eichten–Hill static quark (1) and a 1D r = 1 Wilson light quark (ns = 2, γ0 = σ1, DW (U; mq) =
(mq + 1)I −P −
0 U0T0 −P +
0 T †
0U†
0).
Theorem 3.1 (Exact ﬁnite-temperature 1D SU(N) static-light correlator via Murnaghan—
Nakayama). Let N ≥2, Nτ ≥2, mq > 0, and t ∈{1, . . . , Nτ −1}.


4
LLUÍS ERIKSSON
(1) Exact single-conﬁguration winding expansion: For every gauge conﬁguration U ∈
SU(N)Nτ with Polyakov loop W = QNτ−1
τ=0
U0(τ) (eigenvalues eiϕ1, . . . , eiϕN ),
C(1D,Nτ),W
B
(t; U, mq) =
N
X
j=1
(1 + mq)−(t+1)
1 −(1 + mq)−Nτ eiϕj =
∞
X
ℓ=0
Tr(W ℓ)
(1 + mq)t+1+ℓNτ .
(6)
(2) Exact two-term SU(N) Haar average: Integrating (6) over normalized Haar measure
on SU(N)Nτ (β = 0) cancels every winding ℓ/∈{0, N} identically, yielding the exact two-
term closed-form identity

C(1D,Nτ),W
B
(t; mq)

SU(N), Haar =
N
(1 + mq)t+1 +
(−1)N−1
(1 + mq)t+1+NNτ .
(7)
In particular, as Nτ →∞the correlator approaches N(1 + mq)−(t+1) =
N
1+mq e−t ln(1+mq),
saturating the Wilson binding-energy ﬂoor EW
B ≥ln(1 + mq) of Theorem 2.1 identically,
while the ﬁnite-temperature correction is an exact baryonic N-winding mode with alternating
fermionic sign (−1)N−1.
Proof. For part (1), by gauge invariance of C(1D,Nτ),W
B
(t; U, mq) we may gauge-ﬁx to uniform diag-
onal links U0(τ) = diag(eiϕ1/Nτ , . . . , eiϕN/Nτ ). In the P +
0 spinor sector (Trspin(P +
0 ) = 1), discrete
Fourier transform over kn = 2πn
Nτ gives, with a := 1 + mq > 1,
GW
q (t, 0; U)jj


P +
0 = 1
Nτ
Nτ−1
X
n=0
eiknt
a −e−i(kn+ϕj/Nτ) =
∞
X
ℓ=0
a−(t+1+ℓNτ)e−i(t+ℓNτ)ϕj/Nτ
= e−itϕj/Nτ
a−(t+1)
1 −a−Nτ e−iϕj .
Taking the adjoint ﬂips the phase to e+itϕj/Nτ /(1 −a−Nτ e+iϕj), and multiplying by W0(t; U)†
jj =
e−itϕj/Nτ cancels the t-dependent phase identically, proving (6).
For part (2), the Haar pushforward of W = QNτ−1
τ=0
U0(τ) is the normalized Haar measure dW on
SU(N). Because the series (6) converges uniformly (a−Nτ < 1), we integrate term-by-term. Each
power sum pℓ(W) := Tr(W ℓ) (ℓ≥1) expands in Schur polynomials sλ(W) via the Murnaghan–
Nakayama rule [9] over all hooks of size ℓ:
pℓ(W) =
min(ℓ−1, N−1)
X
r=0
(−1)r s(ℓ−r, 1r)(W).
On SU(N), an irreducible representation indexed by a partition λ with ≤N rows is trivial if and
only if λ is a rectangle of height N (since s(1N)(W) = det W = 1). A hook (ℓ−r, 1r) has height
r + 1 ≤N and at most one column of height > 1, so it is a height-N rectangle if and only if
ℓ= N and r = N −1, where it equals (−1)N−1s(1N)(W) = (−1)N−1. By Schur orthogonality,
R
SU(N) Tr(W ℓ) dW = Nδℓ,0 + (−1)N−1δℓ,N, proving (7).
□
4. 4D Dynamical Bakry–Émery Heavy-Light Fluctuation Controls
We now control the full dynamical 4D SU(N) staggered lattice QCD probability mea-
sure dµQCD(U) ∝e−SW (U)−Sf(U) dU on Λ = TNτ × T3
L (Nτ, L ≥4 even), where Sf(U) :=
−Nf ln det Dst(U; mq) (Nf ≥1, mq > 0). Deﬁne the normalized static-light B-meson correlator
Bt(U) :=
1
N Re Trcol
W0(t; 0; U)†Gst
q (xt, x0; U)† (t ∈{1, . . . , Nτ −1}) and the normalized local
Polyakov loop Px(U) := 1
N Re Tr W0(Nτ; x; U).


EXACT BOUNDS FOR STATIC-QUARK AND HEAVY–LIGHT SU(N) LATTICE QCD
5
Theorem 4.1 (4D dynamical Bakry–Émery heavy-light variance and Polyakov covariance con-
trols). Let Λ = TNτ × T3
L (Nτ, L ≥4 even), N ≥2, γ := β/N2 > 0, mq > 0, Nf ≥1, and
t ∈{1, . . . , Nτ −1} with tp := distTNτ (t, 0). Deﬁne
κYM(N, γ) := N
1
2 −24γ

,
κQCD(N, γ, mq, Nf) := κYM(N, γ) −Nf
 
1
mq
+
1
2m2q
!
,
(8)
and the periodic Combes–Thomas propagator envelope Genv(tp, mq) := min
m−1
q , e−α∗tp/(mq −
sinh α∗)
 at α∗:= 1
2 arsinh(mq), together with Λt(mq) :=
√
t Genv(tp, mq) + (
√
2 m2
q)−1. When-
ever κQCD > 0, uniformly in spatial volume L3:
(1) Under the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) on SU(N)|E|,
Ric + Hess(SW + Sf) ≥κQCD I, so µQCD satisﬁes LSI(κQCD) and Poincaré spectral gap
λ1 ≥κQCD.
(2) The static-light B-meson variance, local Polyakov-loop variance, and heavy-light–Polyakov
covariance obey
VarµQCD
Bt
 ≤Λt(mq)2
N κQCD
= O(N−2),
VarµQCD
Px
 ≤
Nτ
N κQCD
= O(N−2),
(9)


CovµQCD
Bt, Px


 ≤Λt(mq)√Nτ
N κQCD
= O(N−2).
Proof. For part (1), under ⟨X, Y ⟩HS = Tr(X†Y ) = −Tr(XY ) on each su(N) link factor, the
Killing form is B(X, Y ) = 2N Tr(XY ) = −2N⟨X, Y ⟩HS, giving RicSU(N)(X, X) = −1
4B(X, X) =
N
2 ∥X∥2
HS. Along bi-invariant geodesics Ue(s) = UeesXe (∥X∥HS = 1, X†
e = −Xe), each plaquette
gives | Hessp SW | ≤β
N (P4
j=1 ∥Xej∥HS)2 ≤4γN P
e∈∂p ∥Xe∥2
HS; summing over 6 plaquettes per link
in d = 4 yields | Hess SW | ≤24γN∥X∥2
HS. For each staggered ﬂavor, Nτ, L ≥4 makes all directed
edge blocks disjoint, giving ∥D′
st∥2
HS = 1
2∥X∥2
HS and ∥D′′
st∥1 ≤∥X∥2
HS, so | Hess Sf| ≤Nf( 1
mq +
1
2m2q )∥X∥2
HS and Ric + Hess(SW + Sf) ≥κQCD I > 0, establishing LSI(κQCD) [1, 2].
For part (2), diﬀerentiating Bt(U) = 1
N Re Trcol(W0(t)†Gst
q (xt, x0)†) along ∥X∥HS = 1 gives two
terms. First, diﬀerentiating the t temporal links in W0(t)† produces t products of unitary factors
times Gst
q (xt, x0)†; since ∥Gst
q (xt, x0)∥HS ≤
√
N∥Gst
q (xt, x0)∥op ≤
√
N Genv(tp, mq), Cauchy–Schwarz
across the t temporal links yields
1
N


Re Trcol
(W0(t)†)′Gst
q (xt, x0)†


 ≤
√
N Genv(tp, mq)
N
t−1
X
τ=0
∥X((τ,0),0)∥HS ≤
√
t Genv(tp, mq)
√
N
.
Second, writing Trcol(W0(t)†Gst
q (xt, x0)†) = Tr(EtD−1
st ) (complex conjugate) where Et places the
unitary N × N block W0(t) in the (x0, xt) entry (∥Et∥HS =
√
N), diﬀerentiating D−1
st yields
1
N


Re Tr
(D−1
st EtD−1
st )D′
st


 ≤∥D−1
st ∥2
op∥Et∥HS∥D′
st∥HS
N
≤
√
N
Nm2q
· 1
√
2 =
1
√
2N m2q
.
Thus ∥∇Bt∥HS ≤Λt(mq)/
√
N. Similarly, diﬀerentiating the Nτ links of Px =
1
N Re Tr W0(Nτ; x)
with ∥W (e)
0 ∥HS =
√
N gives |⟨∇Px, X⟩| ≤
√
N
N
PNτ−1
τ=0
∥X((τ,x),0)∥HS ≤
p
Nτ/N.
Applying the
Poincaré inequality and Cauchy–Schwarz | Cov(Bt, Px)| ≤
p
Var(Bt) Var(Px) proves (9).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 22 benchmark entries in Tables 1–3 were certiﬁed by certify_static_light_hqet.py in
mpmath.iv at 140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special


6
LLUÍS ERIKSSON
functions, zero quadrature), outward-rounded directly via mp.floor/mp.ceil at scale 1012 (Ta-
bles 1–3 display 6-digit outward-rounded projections of these 1012-scale Lean-certiﬁed arithmetic
bounds).
Table 1. Certiﬁed 140-digit all-coupling (∀β > 0) static-light B-meson and Λb-
baryon binding-energy ﬂoors (staggered vs. Wilson) and O(1/MQ) chromomagnetic
hyperﬁne ceiling |∆E(1)
hyp| ≤3/MQ at |cB| = 1 (Theorem 2.1).
N
mq
MQ
Est
B ≥
Est
Λb ≥
EW
B ≥
EW
Λb ≥
|∆E(1)
hyp| ≤
2
1/4
5
0.247466 0.247466 0.223143 0.223143
0.600000
3
1/4
5
0.247466 0.494932 0.223143 0.446287
0.600000
3
1/2
5
0.481211 0.962423 0.405465 0.810930
0.600000
3
1
5
0.881373 1.762747 0.693147 1.386294
0.600000
3
2
10
1.443635 2.887270 1.098612 2.197224
0.300000
4
1/2
5
0.481211 1.443635 0.405465 1.216395
0.600000
5
1/2
10
0.481211 1.924847 0.405465 1.621860
0.300000
6
1/2
10
0.481211 2.406059 0.405465 2.027325
0.300000
Table 2. Certiﬁed 140-digit exact 1D Murnaghan–Nakayama ﬁnite-temperature
SU(N) static-light Wilson B-meson correlator ⟨C(1D,Nτ),W
B
(t; mq)⟩Haar = C∞
B +
∆therm, showing exact baryonic N-winding sign alternation (−1)N−1 (Theorem 3.1).
N
Nτ
mq
t
C∞
B ∈
∆therm ∈
⟨CB⟩Haar ∈
2
2
1/2 1 [0.888888, 0.888889] [−0.087792, −0.087791] [0.801097, 0.801098]
2
4
1/2 2 [0.592592, 0.592593] [−0.011562, −0.011561] [0.581031, 0.581032]
3
2
1/2 1 [1.333333, 1.333334]
[0.039018, 0.039019]
[1.372351, 1.372352]
3
4
1/2 2 [0.888888, 0.888889]
[0.002283, 0.002284]
[0.891172, 0.891173]
3
2
1/4 1 [1.919999, 1.920000]
[0.167772, 0.167773]
[2.087772, 2.087773]
4
2
1/2 1 [1.777777, 1.777778] [−0.017342, −0.017341] [1.760436, 1.760437]
Table 3. Certiﬁed 140-digit 4D full dynamical Nf = 2 staggered QCD (Nτ = 4, t =
2) Bakry–Émery curvature κQCD, static-light B-meson variance Var(B2), Polyakov-
loop variance Var(Px), and covariance | Cov(B2, Px)| (Theorem 4.1).
N
γ
mq
κQCD ≥
Var(B2) ≤
Var(Px) ≤
| Cov(B2, Px)| ≤
2
1/100
5
0.079999
0.028500
25.000001
0.844093
3
1/200
4
0.577499
0.006670
2.308803
0.124091
3
1/100
4
0.217499
0.017709
6.130269
0.329483
3
1/80
5
0.159999
0.009500
8.333334
0.281365
4
1/100
3
0.262222
0.036493
3.813560
0.373050
4
1/100
4
0.477500
0.006050
2.094241
0.112559
6
1/100
3
0.782222
0.008156
0.852273
0.083371
8
1/100
3
1.302222
0.003675
0.383960
0.037560
Independent Veriﬁcation and Zero-Axiom Lean 4.36.0 Arithmetic Kernel. Our reposi-
tory provides a four-part test suite (test_static_light_hqet.py, 4/4 passing) and a standalone
44-line Lean 4.36.0 kernel (StaticLightHqetCerts.lean):


EXACT BOUNDS FOR STATIC-QUARK AND HEAVY–LIGHT SU(N) LATTICE QCD
7
N
Thermal shift ∆therm
2
3
4
5
−0.30
−0.15
0
+0.15
mq = 1/4
mq = 1/2
(a) Signed (−1)N−1 thermal N-winding
N
4D ﬂuctuation ceiling
4
5
6
7
8
0
0.10
0.20
0.30
0.40
| Cov(B2, Px)| = O(N−2)
5 Var(B2) = O(N−2)
(b) 4D large-N heavy-light decay
Figure 1. Certiﬁed static-light HQET proﬁles.
(a) Exact 1D Murnaghan–
Nakayama thermal baryonic N-winding shift ∆therm = (−1)N−1(1+mq)−(t+1+NNτ)
at Nτ = 2, t = 1, highlighting exact fermionic sign alternation (Theorem 3.1). (b)
4D full dynamical Nf = 2 large-N upper-bound ceilings at γ = 1/100, mq = 3, Nτ =
4, t = 2 (markers at integer N ∈{4, 5, 6, 7, 8}) for | Cov(B2, Px)| and 5 Var(B2) (The-
orem 4.1; note that the Bakry–Émery ceiling on Var(Px) improves on the trivial L∞
bound Var(Px) ≤1 for N ≥6 in Table 3).
• Direct 4D HQSS and 3D clover chromomagnetic check: Veriﬁes CW
B∗,k(t; U) = CW
B (t; U)
across k ∈{1, 2, 3} for arbitrary 4-spinor γ5-Hermitian SU(3) propagators to 10−11 and
∥P
k σk ⊗Bclov
k
∥op ≤3.
• Direct matrix inversion and Weyl quadrature check of Murnaghan–Nakayama identity:
Matches (6) against explicit 2NNτ × 2NNτ Wilson matrix inversion to 10−11 across
N ∈{2, 3, 4} and matches (7) against 4096-point SU(2) and 64×64 SU(3) Weyl quadrature
to 10−10.
• Direct 2D 4×4 SU(3) ﬁnite-diﬀerence gradient check: Veriﬁes ∥∇Bt∥HS ≤Λt(mq)/
√
N and
∥∇Px∥HS ≤
p
Nτ/N.
• Zero-axiom Lean 4.36.0 arithmetic benchmark kernel: StaticLightHqetCerts.lean com-
piles cleanly under -DwarningAsError=true with 0 warnings, 0 sorry, and #print axioms
reporting zero axioms across all ﬁve theorems certifying the 22 outward-rounded (1012) in-
teger benchmark entries and sign-alternation / monotonicity chains (the analytical proofs
of Theorems 2.1–4.1 are given in Sections 2–4).
6. Scope and Limitations
(1) Static self-energy divergence and continuum matching: In the continuum limit a →0, the
bare static-quark self-energy diverges as O(a−1), so the bare binding energies EB, EΛb must
be renormalized (or subtracted in diﬀerences such as EΛb −EB or EBs −EB); Theorem 2.1
provides exact lattice-unit ﬂoors at ﬁxed lattice spacing.
(2) Strong-coupling heavy-light curvature window: Theorem 4.1 operates in the strong-coupling
regime γ < 1/48 with mq ≳Θ(N−1/2) as N →∞at ﬁxed γ < 1/48, whereas physical light
quarks near the continuum limit lie outside κQCD > 0.
Data and Code Availability
All veriﬁcation scripts (certify_static_light_hqet.py, generate_lean.py), certiﬁed 140-
digit data (static_light_hqet_certs.json), independent tests (test_static_light_hqet.py),


8
LLUÍS ERIKSSON
and the standalone zero-axiom Lean 4.36.0 benchmark kernel (StaticLightHqetCerts.lean) are
archived online at:
https://airr.science/papers/ARR-2026-5DY916N9X09TJANK/
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Jean-Michel Combes and Lawrence Thomas, Asymptotic behaviour of eigenfunctions for multiparticle Schrödinger
operators, Commun. Math. Phys. 34 (1973), 251–270.
4. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.
5. Estia Eichten and Brian Hill, An eﬀective ﬁeld theory for the calculation of matrix elements involving heavy
quarks, Phys. Lett. B 234 (1990), 511–516.
6.
, Static eﬀective ﬁeld theory: 1/m corrections, Phys. Lett. B 243 (1990), 427–431.
7. Nathan Isgur and Mark B. Wise, Weak decays of heavy mesons in the static quark approximation, Phys. Lett. B
232 (1989), 113–117.
8. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), 395–408.
9. Ian G. Macdonald, Symmetric functions and Hall polynomials, 2nd ed., Oxford University Press, 1995.
10. Rainer Sommer, Introduction to non-perturbative heavy quark eﬀective theory, Modern Perspectives in Lattice
QCD (Les Houches Lect. Notes), vol. 93, Oxford University Press, 2011, pp. 517–590.
11. Kenneth G. Wilson, Conﬁnement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-5DY916N9X09TJANK/
