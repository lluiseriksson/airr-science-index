# Exact Non-Perturbative Bounds for Static Hybrid (QQbar-g) Gluonic-Excitation Potentials, Exact SU(2) Two-Staple Tube Hybrid Gaps, and 4D Bakry-Emery Hybrid-Loop Concentration in SU(N) Lattice Gauge Theory and QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-63ABHMD3VA9YPSZ4/](https://airr.science/papers/ARR-2026-63ABHMD3VA9YPSZ4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-63ABHMD3VA9YPSZ4/ARR-2026-63ABHMD3VA9YPSZ4-v1.pdf](https://airr.science/papers/ARR-2026-63ABHMD3VA9YPSZ4/ARR-2026-63ABHMD3VA9YPSZ4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-63ABHMD3VA9YPSZ4` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** static hybrid potentials, gluonic excitations, Sigma_g+ and Pi_u channels, Osterwalder-Seiler reflection positivity, SU(2) closed-tube hybrid gap, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.82/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731220](https://doi.org/10.5281/zenodo.24731220) · **ARK:** [ark:/77985/a1arr202663abhmd3va9ypsz4.v1](https://n2t.net/ark:/77985/a1arr202663abhmd3va9ypsz4.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Static Hybrid (QQbar-g) Gluonic-Excitation Potentials, Exact SU(2) Two-Staple Tube Hybrid Gaps, and 4D Bakry-Emery Hybrid-Loop Concentration in SU(N) Lattice Gauge Theory and QCD. AIRR.SCIENCE, ARR-2026-63ABHMD3VA9YPSZ4 (v1). https://airr.science/papers/ARR-2026-63ABHMD3VA9YPSZ4/ https://doi.org/10.5281/zenodo.24731220

```bibtex
@article{arr_2026_63abhmd3va9ypsz4,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Static Hybrid (QQbar-g) Gluonic-Excitation Potentials, Exact SU(2) Two-Staple Tube Hybrid Gaps, and 4D Bakry-Emery Hybrid-Loop Concentration in SU(N) Lattice Gauge Theory and QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-63ABHMD3VA9YPSZ4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-63ABHMD3VA9YPSZ4/},
  doi     = {10.5281/zenodo.24731220},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for static quark-antiquark ground-state (Sigma_g^+) versus gluonic-excitation hybrid (Pi_u) Wilson-loop correlators built from transversely displaced spatial staples in SU(N) lattice gauge theory and dynamical lattice QCD (N >= 2): (1) all-coupling transverse reflection splitting, temporal transfer-matrix log-convexity and effective-potential monotonicity, and strict T=0 ground-state dominance C_{Sigma_g^+}(r,0) > 1/2 > C_{Pi_u}(r,0) > 0 via reflection positivity and character projection; (2) exact 2D spatial-slice overlap ratio tanh(r sigma_2D) and exact perfect-square Peter-Weyl Bessel series on the two-staple 4-plaquette SU(2) closed tube proving unconditionally C_{Sigma_g^+} > C_{Pi_u} > 0 and Delta E_hyb > 0 for every beta_tau, beta_s > 0; and (3) in dynamical 4D QCD (kappa_QCD > 0), exact directional link-multiplicity counting proving V Var(C_hat_{Sigma_g^+/Pi_u}(r,T)) <= (4r^2 + 4T^2 + 16)/(N kappa_QCD) and Theta(N^2) Herbst concentration. All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR STATIC HYBRID (Q ¯Qg)
GLUONIC-EXCITATION POTENTIALS, EXACT SU(2) TWO-STAPLE TUBE
HYBRID GAPS, AND 4D BAKRY–ÉMERY HYBRID-LOOP
CONCENTRATION IN SU(N) LATTICE GAUGE THEORY AND QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for static
quark–antiquark ground-state (Σ+
g ) versus gluonic-excitation hybrid (Πu) Wilson-loop correlators
built from transversely displaced spatial staple operators W±(0, r) =
1
2(W+j(0, r) ± W−j(0, r))
in SU(N) lattice gauge theory and dynamical lattice QCD (N ≥2) on periodic Euclidean tori
Λ = TNτ × Td−1
Ns . First (Theorem 2.1), in pure SU(N) Wilson gauge theory (d ≥3, Nτ, Ns ≥4
even) at every β > 0, transverse reflection symmetry splits CΣ+
g (r, T) =
1
2(C++ + C+−) and
CΠu(r, T) =
1
2(C++ −C+−), temporal transfer-matrix positivity proves non-negativity and log-
convexity in T of both channels (yielding monotonically non-increasing effective potentials V eﬀ
Σ+
g (r, T)
and V eﬀ
Πu(r, T), with Nτ →∞projection onto the orthogonal Rj = ±1 sectors), and transverse re-
flection positivity across xj = 0 at T = 0 proves strict ground-state dominance CΣ+
g (r, 0) = 1
2(1 +
Wrect(r × 2)) > 1
2 > 1
2(1 −Wrect(r × 2)) = CΠu(r, 0) > 0. Second (Theorem 3.1), on the 2D spatial
slice CΠu(r, 0)/CΣ+
g (r, 0) = tanh(rσ2D(β)) ∈(0, 1), while on the exact two-staple 4-plaquette SU(2)
closed tube (r = 1, T = 1, couplings βτ, βs > 0), exact Peter–Weyl integration yields perfect-square
character series CΣ+
g /Πu(βτ, βs) = (4Ztube)−1 P∞
n=0(n+1)(n+2)cn(βτ)cn+1(βτ)(cn(βs)±cn+1(βs))2
(cn(β) =
2
β In+1(β)), proving term by term strict positivity CΣ+
g
> CΠu > 0 and a strictly
positive hybrid gluonic-excitation gap ∆Ehyb(βτ, βs) = ln(CΣ+
g /CΠu) > 0 for every βτ, βs > 0.
Third (Theorem 4.1), in full dynamical 4D SU(N) lattice QCD inside the Bakry–Émery window
κQCD = N( 1
2 −24γ) −Nf m+1
2m2 > 0 (γ = β/N 2), exact directional link-multiplicity counting yields
∥∇bCΣ+
g /Πu(r, T)∥2
HS ≤4r2+4T 2+16
NV
, V Var( bCΣ+
g /Πu(r, T)) ≤4r2+4T 2+16
NκQCD
, and Herbst sub-Gaussian
concentration at per-site rate chyb =
NκQCD
8r2+8T 2+32 (scaling as Θ(N 2) at large N). Analytic proofs
appear in Sections 2–4; 22 discrete benchmark rows are certified in 140-digit mpmath.iv arith-
metic (zero black-box special functions, zero quadrature) and checked in standalone zero-axiom
Lean 4.36.0.
1. Introduction
Beyond the ground-state Σ+
g static quark–antiquark potential, lattice QCD predicts an entire
tower of hybrid (Q ¯Qg) gluonic-excitation potentials—led by the transverse parity-odd Πu channel—
which govern exotic heavy-quarkonium hybrids in Born–Oppenheimer effective field theory [4, 3, 2].
On the lattice, these channels are projected by combining symmetrically displaced spatial staples
W+j(0, r) and W−j(0, r) into parity-even (Σ+
g ) and parity-odd (Πu) transporters W± = 1
2(W+j ±
W−j). Because the Πu correlator arises as a cancellation CΠu = 1
2(C++ −C+−) between straight
and bent loops, establishing rigorous non-perturbative positivity, hybrid-gap opening, and volume-
uniform variance control without cluster expansions is of both structural and practical interest.
In this paper we prove three cluster-expansion-free non-perturbative theorems on periodic Wilson
lattices [9] (with Kogut–Susskind staggered quarks [5] in 4D dynamical QCD):
(1) All-coupling parity decomposition and reflection positivity (Theorem 2.1): At
every β > 0 in pure SU(N) Wilson gauge theory (d ≥3), Osterwalder–Seiler reflection
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
positivity [8] yields CΣ+
g (r, T) ≥0, CΠu(r, T) ≥0, log-convexity in T (monotone effective
potentials), and strict T = 0 ground-state dominance CΣ+
g (r, 0) > 1
2 > CΠu(r, 0) > 0.
(2) Exact 2D static overlap and exact two-staple SU(2) tube hybrid gap (The-
orem 3.1): Exact Peter–Weyl integration [7] produces perfect-square Bessel series for
CΣ+
g and CΠu on the 4-plaquette two-staple SU(2) closed tube, proving term by term
CΣ+
g > CΠu > 0 and ∆Ehyb(βτ, βs) > 0 for all βτ, βs > 0.
(3) Dynamical 4D QCD Bakry–Émery hybrid-loop concentration (Theorem 4.1):
Inside κQCD > 0, exact directional link-multiplicity counting and Bakry–Émery hypercon-
tractivity [1, 6] prove V Var( bCΣ+
g /Πu(r, T)) ≤4r2+4T 2+16
NκQCD
and Θ(N2) Herbst concentration.
2. All-Coupling Parity Decomposition and Reflection Positivity
Let Λ = TNτ ×Td−1
Ns (d ≥3, Nτ, Ns ≥4 even, V = NτNd−1
s
, |E| = dV ) carry links U ∈SU(N)|E|
(N ≥2) with Wilson action SW (U) = β P
p∈P (1 −1
N Re Tr Up) (β > 0, γ := β/N2). Fix an on-axis
quark separation r = rˆe1 (1 ≤r ≤Ns/2 −1), a transverse axis ˆe2, and a temporal separation
0 ≤T ≤Nτ −1. On time slice τ, define the ±ˆe2-displaced spatial staples connecting 0 to r:
(1)
W+2(0, r; τ) := U(0,τ),2
 r−1
Y
k=0
U(kˆe1+ˆe2,τ),1
!
U †
(r,τ),2,
W−2(0, r; τ) := U †
(−ˆe2,τ),2
 r−1
Y
k=0
U(kˆe1−ˆe2,τ),1
!
U(r−ˆe2,τ),2,
the parity-even (Σ+
g ) and parity-odd (Πu) staple combinations W±(τ) :=
1
2(W+2(τ) ± W−2(τ))
(writing W±2(τ) := W±2(0, r; τ)), and the temporal Wilson lines Lx(T) := QT−1
t=0 U(x,t),d (Lx(0) :=
IN).
Define the diagonal, bent off-diagonal, ground-state (Σ+
g ), and hybrid (Πu) Wilson-loop
correlators:
(2)
C++(r, T) := 1
N

Re Tr
W+2(0) Lr(T) W+2(T)† L0(T)†
,
C+−(r, T) := 1
N

Re Tr
W+2(0) Lr(T) W−2(T)† L0(T)†
,
CΣ+
g (r, T) := 1
N

Re Tr
W+(0) Lr(T) W+(T)† L0(T)†
,
CΠu(r, T) := 1
N

Re Tr
W−(0) Lr(T) W−(T)† L0(T)†
.
At T = 0, C++(r, 0) = 1, while C+−(r, 0) = Wrect(r × 2) :=
1
N ⟨Re Tr(W+2(0)W−2(0)†)⟩is the
planar r × 2 Wilson loop straddling the x2 = 0 hyperplane.
Theorem 2.1 (All-Coupling Parity Splitting, Reflection Positivity, and T = 0 Dominance). For
pure SU(N) Wilson gauge theory (N ≥2) at every β > 0 on Λ = TNτ × Td−1
Ns
(d ≥3, Nτ, Ns ≥4
even, 1 ≤r ≤Ns/2 −1):
(1) Exact transverse parity splitting: By reflection invariance R2 : x2 7→−x2,
(3)
CΣ+
g (r, T) = 1
2
C++(r, T) + C+−(r, T)

,
CΠu(r, T) = 1
2
C++(r, T) −C+−(r, T)

.
(2) Temporal reflection positivity and effective-potential monotonicity: For every
0 ≤T ≤Nτ −1 on any finite even Nτ ≥4 (and hence in the Nτ →∞zero-temperature
limit), both CΣ+
g (r, T) ≥0 and CΠu(r, T) ≥0, and for every 1 ≤T ≤Nτ −2 both channels
are log-convex in T:
(4)
Cα(r, T)2 ≤Cα(r, T −1) Cα(r, T + 1),
α ∈{Σ+
g , Πu}.


STATIC HYBRID Q ¯Qg POTENTIALS, SU(2) TUBE GAPS, AND 4D CONCENTRATION
3
Whenever Cα(r, t) > 0 for all 0 ≤t ≤Nτ −1 (which holds in particular from strict
positivity of the Wilson transfer matrix Tτ > 0 and part (3)), the discrete effective potential
V eﬀ
α (r, T) := ln
Cα(r, T)/Cα(r, T + 1)

is monotonically non-increasing in T on 0 ≤T ≤
Nτ −3 (and on all T ≥0 as Nτ →∞).
(3) Strict T = 0 ground-state dominance: At every β > 0, transverse reflection positivity
across x2 = 0 yields 0 < Wrect(r × 2) < 1 and hence
(5)
CΣ+
g (r, 0) = 1 + Wrect(r × 2)
2
> 1
2 > 1 −Wrect(r × 2)
2
= CΠu(r, 0) > 0.
Proof. For part (1), the reflection R2 : x2 7→−x2 preserves SW (U), dU, L0(T), and Lr(T), while
swapping W+2(τ) ↔W−2(τ). Hence C−−(r, T) = C++(r, T) and C−+(r, T) = C+−(r, T); expand-
ing W± = 1
2(W+2 ± W−2) in (2) yields (3).
For part (2), fix temporal gauge U(x,t),d = IN for 0 ≤t ≤Nτ −2 while leaving the final time-
slice links U(x,Nτ−1),d unfixed. Integrating over U(x,Nτ−1),d inserts the gauge-invariance projector
Pvac onto H(vac)
τ
⊂L2(SU(N)Es), and the Osterwalder–Seiler temporal transfer matrix Tτ ≥0 [8]
commutes with R2 and spatial gauge transformations.
For every 0 ≤T ≤Nτ −1, L0(T) =
Lr(T) = IN, and each matrix entry (Wα)ab maps H(vac)
τ
into the static-Q ¯Q sector H(Q ¯Q)
τ
(in
the Nτ →∞limit, acting on the R2-even vacuum ground state |Ω⟩, (W+)ab|Ω⟩lies purely in
the R2-even Σ+
g subspace and (W−)ab|Ω⟩purely in the R2-odd Πu subspace).
Summing over
orthonormal eigenstates {|ψj⟩} of T (Q ¯Q)
τ
(λj ≥0) and {|ϕk⟩} of T (vac)
τ
(µk ≥0) yields Cα(r, T) =
1
NZ
P
a,b
P
j,k |⟨ψj|(Wα)ab|ϕk⟩|2λT
j µNτ−T
k
≥0 for every 0 ≤T ≤Nτ −1. Applying Cauchy–Schwarz
on 1 ≤T ≤Nτ −2 proves (4), and taking logarithms shows V eﬀ
α (r, T) is non-increasing in T.
For part (3), decompose the gauge links across the reflection hyperplane Π0 := {x2 = 0} (to-
gether with {x2 = Ns/2}) into hyperplane links U0 and strict half-space links U+ (0 < x2 < Ns/2)
and U−= R2(U+), so SW (U) = S0(U0) + S+(U+, U0) + S+(R2(U−), U0). Since W+2(0) depends
only on U+ and W−2(0) = R2(W+2(0)), Osterwalder–Seiler reflection positivity gives Wrect(r×2) =
1
NZ
P
a,b
R
dU0 e−S0(U0)|Fab(U0)|2 ≥0, where F(U0) :=
R
dU+ e−S+(U+,U0)W+2(U+) is continuous in
U0. To prove strict positivity for every β > 0, note that the r middle-axis links ek := U(kˆe1,0),1 ∈U0
(0 ≤k ≤r−1) enter S+(U+, U0) exclusively through the r upper (1, 2)-plane plaquettes p+
k = ekV †
k
with upper staples Vk := U(kˆe1,0),2 U(kˆe1+ˆe2,0),1 U †
((k+1)ˆe1,0),2 (all other plaquettes containing ek lie in
Π0 or the lower half-space). Integrating Tr((e0 · · · er−1)†F(U0)) over e0, . . . , er−1 ∈SU(N)r (hold-
ing all remaining U0 links fixed) uses
R
SU(N) e−β(1−1
N Re Tr(ekV †
k ))e†
k dek = e−βZ1p(β)uN(β)V †
k (by
left/right invariance and charge conjugation) and the telescoping product V †
r−1 · · · V †
0 = W+2(U+)†
to yield
Z
SU(N)r Tr

(e0 · · · er−1)†F(U0)

de0 · · · der−1 = N
e−βZ1p(β) uN(β)
r
Z
dU+ e−Srest
+
(U+,U0) > 0,
where Z1p(β) :=
R
SU(N) e
β
N Re Tr g dg > 0 and uN(β) :=
1
N ⟨Re Tr g⟩1p > 0 for every β > 0 because
uN(0) = 0 and its derivative u′
N(β) =
1
N2 Var1p(Re Tr g) is strictly positive. Hence F(U0) does
not vanish identically, proving Wrect(r × 2) > 0; meanwhile Wrect(r × 2) < 1 strictly because Haar
measure gives positive weight to non-identity holonomies. Substituting 0 < Wrect(r×2) < 1 into (3)
at T = 0 proves (5).
□
3. Exact 2D Static Overlap and Two-Staple SU(2) Tube Hybrid Gap
Consider SU(2) Wilson gauge theory (N = 2) with single-plaquette character weights cn(β) :=
2
βIn+1(β) > 0 (e
β
2 Tr U = P∞
n=0(n + 1)cn(β)χn(U) [7]) and u(β) := I2(β)/I1(β) ∈(0, 1), σ2D(β) :=
−ln u(β) > 0. In addition to the 2D infinite-plane T = 0 spatial slice (where W (2D)
rect (r×2) = u(β)2r),


4
LLUÍS ERIKSSON
consider the exact elementary two-staple r = 1, T = 1 SU(2) closed tube formed by two timelike
plaquettes A = U+(0)U+(1)†, B = U−(0)U−(1)† at coupling βτ > 0 and two spacelike inter-staple
plaquettes H0 = U+(0)U−(0)†, H1 = U+(1)U−(1)† = A†H0B at coupling βs > 0, with partition
function
(6)
Ztube(βτ, βs) :=
Z
SU(2)3 e
βτ
2 (Tr A+Tr B)+ βs
2 (Tr H0+Tr(A†H0B)) dA dB dH0,
and diagonal/bent correlators C++ = 1
2⟨Tr A⟩, C+−= 1
2⟨Tr(H0B)⟩, yielding CΣ+
g = 1
2(C+++C+−),
CΠu = 1
2(C++−C+−), and the T = 1 hybrid gluonic-excitation gap ∆Ehyb(βτ, βs) := ln
CΣ+
g /CΠu

.
Theorem 3.1 (Exact 2D Overlap and Exact Two-Staple SU(2) Tube Hybrid Gap). For SU(2)
Wilson gauge theory at every β, βτ, βs > 0:
(1) Exact 2D static-slice hybrid overlap: For every r ≥1 on the 2D spatial slice,
(7)
CΣ+
g (r, 0) = 1 + u(β)2r
2
,
CΠu(r, 0) = 1 −u(β)2r
2
,
CΠu(r, 0)
CΣ+
g (r, 0) = tanh
r σ2D(β)

∈(0, 1).
(2) Exact perfect-square character series and strictly positive hybrid gap: On the
4-plaquette two-staple SU(2) closed tube (6),
Ztube(βτ, βs) =
∞
X
n=0
(n + 1)2 cn(βτ)2 cn(βs)2,
(8)
CΣ+
g (βτ, βs) =
1
4Ztube
∞
X
n=0
(n + 1)(n + 2) cn(βτ)cn+1(βτ)
cn(βs) + cn+1(βs)
2,
(9)
CΠu(βτ, βs) =
1
4Ztube
∞
X
n=0
(n + 1)(n + 2) cn(βτ)cn+1(βτ)
cn(βs) −cn+1(βs)
2.
(10)
Because cn(βs) > cn+1(βs) > 0 for every n ≥0, every term in (9)–(10) is strictly positive
and satisfies (cn + cn+1)2 > (cn −cn+1)2, proving unconditionally
(11)
CΣ+
g (βτ, βs) > CΠu(βτ, βs) > 0,
∆Ehyb(βτ, βs) = ln
 CΣ+
g (βτ, βs)
CΠu(βτ, βs)
!
> 0,
with limβs→0+ ∆Ehyb = 0 (spatial decoupling degeneracy) and limβs→∞∆Ehyb = +∞at
every fixed βτ > 0.
Proof. For part (1), the T = 0 transverse reflection splitting (3) holds identically on the 2D infinite
spatial plane, where W (2D)
rect (r × 2) = u(β)2r = e−2rσ2D(β) with u(β) = I2(β)/I1(β) ∈(0, 1) by the
Riccati barrier proved in part (2) below, directly yielding (7).
For part (2), expand each of the four plaquette Boltzmann weights in (6) as P
n dncnχn (dn =
n + 1, χn(U −1) = χn(U)). Using
R
χa(A)χd(A†X) dA = δad
dd χd(X) for A, then for B, and finally
R
χc(H0)χd(H0) dH0 = δcd collapses all four indices to n with weight d4
n/d2
n = (n+1)2, proving (8).
Differentiating ln Ztube in βτ gives C++ = 1
2∂βτ ln Ztube = Z−1
tube
P∞
n=0 d2
nc′
n(βτ)cn(βτ)cn(βs)2. From
d
dβ
R
e
β
2 Tr Uχn(U) dU = 1
2
R
e
β
2 Tr Uχ1χn dU and χ1χn = χn−1 + χn+1 (χ−1 ≡0), we obtain 2dnc′
n =
dn−1cn−1 + dn+1cn+1; re-indexing the sum yields
Ztube C++(βτ, βs) = 1
2
∞
X
n=0
(n + 1)(n + 2) cn(βτ)cn+1(βτ)

cn(βs)2 + cn+1(βs)2
.


STATIC HYBRID Q ¯Qg POTENTIALS, SU(2) TUBE GAPS, AND 4D CONCENTRATION
5
For C+−= 1
2⟨χ1(H0B)⟩, integrating A sets a = d (factor 1/dd), expanding χ1(H0B)χd(H0B) =
χd−1(H0B) + χd+1(H0B), and integrating B and H0 sets b = c = k ∈{d −1, d + 1} (factor 1/dk),
leaving weight dddk; pairing (d, k) = (n, n + 1) and (n + 1, n) gives
Ztube C+−(βτ, βs) =
∞
X
n=0
(n + 1)(n + 2) cn(βτ)cn+1(βτ) cn(βs)cn+1(βs).
Forming 1
2(C++ ± C+−) completes the squares (cn(βs) ± cn+1(βs))2, proving (9)–(10). To verify
cn(βs) > cn+1(βs) > 0, note that for every ν ≥0 and β > 0, Iν(β) > 0 and the ratio rν(β) :=
Iν+1(β)/Iν(β) satisfies rν(β) =
β
2(ν+1)+O(β3) < 1 near 0+ together with the Bessel Riccati equation
r′
ν(β) = 1 −2ν+1
β
rν(β) −rν(β)2 (from I′
ν = Iν+1 + ν
βIν and I′
ν+1 = Iν −ν+1
β Iν+1). At any putative
first β0 > 0 with rν(β0) = 1, we would have r′
ν(β0) = −2ν+1
β0
< 0, contradicting r′
ν(β0) ≥0; thus
0 < Iν+1(β) < Iν(β) for all ν ≥0, β > 0, giving cn(βs) −cn+1(βs) =
2
βs (In+1(βs) −In+2(βs)) > 0
and proving (11). As βs →0+, c0(βs) →1 and cn≥1(βs) →0, so CΣ+
g /CΠu →1; as βs →∞at fixed
βτ > 0, dividing numerator and denominator of (9)–(10) by c0(βs)2 (using 0 < cn(βs)/c0(βs) ≤1,
cn(βs)/c0(βs) →1, and dominated convergence against P
n(n + 1)(n + 2)cn(βτ)cn+1(βτ) < ∞)
yields CΠu →0 and CΣ+
g > 0, driving ∆Ehyb →+∞.
□
4. Dynamical 4D QCD Bakry–Émery Hybrid-Loop Concentration
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ),
equip SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric =
N
2 I).
For Nf ≥1 degenerate dy-
namical Kogut–Susskind staggered quark flavors of bare mass m > 0 (D0(U) = mI + K0(U),
(K0ψ)(x) = 1
2
P4
µ=1 ηµ(x)(Ux,µψ(x + ˆµ) −U †
x−ˆµ,µψ(x −ˆµ)), ηµ(x) := (−1)
P
ν<µ xν, dµdyn(U) ∝
e−SW (U)(det D0(U))Nf dU), recall κQCD := N( 1
2 −24γ)−Nf m+1
2m2 (γ := β/N2). For 1 ≤r ≤Ns/2−1
and 1 ≤T ≤Nτ/2−1, let W++(x; r, T) and W+−(x; r, T) denote the spacetime translates by x ∈Λ
of the normalized loop traces
1
N Re Tr(·) in (2), and define the spacetime-averaged ground-state
and hybrid estimators
(12)
bCΣ+
g (r, T) := 1
2V
X
x∈Λ
W++(x; r, T) + W+−(x; r, T)

,
bCΠu(r, T) := 1
2V
X
x∈Λ
W++(x; r, T) −W+−(x; r, T)

.
Theorem 4.1 (Dynamical 4D QCD Bakry–Émery Hybrid-Loop Concentration). Let Λ = TNτ ×
T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf ≥1, m > 0, and γ = β/N2 ≥0 satisfy κQCD > 0, and
set K(r, T) := 4r2 + 4T 2 + 16. Then µdyn satisfies LSI(κQCD), and for every 1 ≤r ≤Ns/2 −1,
1 ≤T ≤Nτ/2 −1, and α ∈{Σ+
g , Πu}:
(1) Directional link-multiplicity gradient ceiling: For every U ∈SU(N)|E|,
(13)


∇bCα(r, T)


2
HS ≤K(r, T)
NV
= 4r2 + 4T 2 + 16
NV
.
(2) Volume-uniform variance ceiling and Herbst concentration: Uniformly in V =
NτN3
s ,
(14)
V Varµdyn
 bCα(r, T)

≤K(r, T)
NκQCD
,
µdyn


 bCα(r, T) −Eµdyn[ bCα(r, T)]


 ≥t

≤2 exp
−chybV t2
for all t > 0, with exact per-site Herbst rate chyb := NκQCD
2K(r,T) =
NκQCD
8r2+8T 2+32 (scaling as Θ(N2)
at large N).


6
LLUÍS ERIKSSON
Table 1. Certified 140-digit exact two-staple 4-plaquette SU(2) closed-tube ground-
state CΣ+
g , hybrid CΠu, and strictly positive hybrid gluonic-excitation gap ∆Ehyb =
ln(CΣ+
g /CΠu) (Theorem 3.1(2), outward-rounded to 6 decimals).
(βτ, βs)
CΣ+
g (βτ, βs)
CΠu(βτ, βs)
∆Ehyb(βτ, βs)
(1, 1)
[0.183377, 0.183378]
[0.068984, 0.068985]
[0.977671, 0.977672]
(2, 1)
[0.325719, 0.325720]
[0.123184, 0.123185]
[0.972352, 0.972353]
(2, 2)
[0.413637, 0.413638]
[0.067775, 0.067776]
[1.808785, 1.808786]
(3, 3)
[0.580376, 0.580377]
[0.052795, 0.052796]
[2.397241, 2.397242]
(4, 2)
[0.586535, 0.586536]
[0.102336, 0.102337]
[1.745963, 1.745964]
(4, 4)
[0.680105, 0.680106]
[0.041641, 0.041642]
[2.793159, 2.793160]
(5, 5)
[0.742411, 0.742412]
[0.034180, 0.034181]
[3.078253, 3.078254]
(6, 6)
[0.784543, 0.784544]
[0.028952, 0.028953]
[3.299459, 3.299460]
Proof. In d = 4 (Nτ, Ns ≥4 even), Ric = N
2 I and | Hess SW [X, X]| ≤24γN∥X∥2
HS. For each stag-
gered flavor, disjointness of the 2|E| hopping blocks and chiral trace annihilation yield the fermion
Hessian bound | Hess(−ln det D0)[X, X]| ≤m+1
2m2 ∥X∥2
HS; hence Bakry–Émery proves LSI(κQCD) [1].
For part (1), consider c
W++ := V −1 P
x∈Λ W++(x; r, T). Each loop W++(x; r, T) traverses 2r
distinct links in direction 1, 2T distinct links in direction 4, and 4 distinct links in direction 2 (with
no self-overlap because 1 ≤r ≤Ns/2 −1 and 1 ≤T ≤Nτ/2 −1). Hence every link e in direction µ
appears in exactly kµ translates of W++, where k1 = 2r, k4 = 2T, k2 = 4, and k3 = 0. Since each
occurrence contributes at most
1
V
√
N ∥Xe∥HS to |∂Xec
W++|, we have ∥∇ec
W++∥2
HS ≤
k2
µ
NV 2 . Summing
over all V links in each direction µ ∈{1, 2, 3, 4} yields


∇c
W++


2
HS ≤
4
X
µ=1
V ·
k2
µ
NV 2 = (2r)2 + 42 + 0 + (2T)2
NV
= 4r2 + 4T 2 + 16
NV
.
The bent loop W+−(x; r, T) has the identical directional link counts (k1, k2, k3, k4) = (2r, 4, 0, 2T),
so ∥∇c
W+−∥2
HS ≤4r2+4T 2+16
NV
as well. Applying the triangle inequality ∥∇bCα∥HS ≤1
2∥∇c
W++∥HS +
1
2∥∇c
W+−∥HS and squaring proves (13). Applying the Poincaré and Herbst sub-Gaussian concen-
tration inequalities [6] with Lipschitz constant L2 = (4r2 + 4T 2 + 16)/(NV ) yields µdyn(|f −Ef| ≥
t) ≤2 exp(−κQCDt2/(2L2)), which proves (14).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by the Python script certify_hybrid_
potential.py in true 140-digit interval arithmetic (mp.mp.dps = 140, mp.iv.dps = 140) with
zero black-box special functions and zero quadrature: Iν(β) are enclosed via 100-term power series
plus geometric tails, and the exact character sums (8)–(10) are enclosed via 40 harmonics plus rigor-
ous Bessel tail remainders. Every bound is rounded outward at scale 1012 (archived in the JSON file
certs_hybrid_potential.json) and outward to 6 decimals in Tables 1–3. The standalone zero-
import Lean 4.36.0 file HybridPotentialCerts.lean checks all 22 scaled rows, strict monotonicity
of the isotropic tube hybrid gap ∆Ehyb, T = 0 dominance, and 4D large-N concentration across
6 theorems using lean with -DwarningAsError=true, 0 sorry, and 0 axioms (analytic proofs are
in Sections 2–4). Four independent pytest checks verify Table 1 against 2.5 × 105-sample direct
Haar Monte Carlo over SU(2)3, cross-check Table 2 via 64-point Gauss–Legendre Weyl quadrature,
validate (13) at (r, T) = (1, 1) by central finite differences on a 43 (x1, x2, τ)-slice (yielding the
identical directional sum K(1, 1) = 24 since k3 = 0), and independently recompute all 22 JSON
rows at 100-digit precision.


STATIC HYBRID Q ¯Qg POTENTIALS, SU(2) TUBE GAPS, AND 4D CONCENTRATION
7
Table 2. Certified 140-digit exact 2D SU(2) T
= 0 static-slice ground-state
CΣ+
g (r, 0), hybrid CΠu(r, 0), and overlap ratio tanh(rσ2D(β)) ∈(0, 1) (Theo-
rem 3.1(1)).
(β, r)
CΣ+
g (r, 0)
CΠu(r, 0)
CΠu(r, 0)/CΣ+
g (r, 0)
(2, 1)
[0.593799, 0.593800]
[0.406200, 0.406201]
[0.684069, 0.684070]
(2, 2)
[0.517596, 0.517597]
[0.482403, 0.482404]
[0.932005, 0.932006]
(3, 1)
[0.661268, 0.661269]
[0.338731, 0.338732]
[0.512244, 0.512245]
(3, 2)
[0.552015, 0.552016]
[0.447984, 0.447985]
[0.811544, 0.811545]
(4, 1)
[0.716513, 0.716514]
[0.283486, 0.283487]
[0.395647, 0.395648]
(4, 3)
[0.540598, 0.540599]
[0.459401, 0.459402]
[0.849800, 0.849801]
Table 3. Certified 140-digit dynamical 4D SU(N) lattice QCD (Nf = 2, r = 1, T =
1, K = 24) hybrid Wilson-loop estimator variance ceiling V Var( bCα(1, 1)) ≤
24
NκQCD
and Herbst rate chyb = NκQCD
48
(Theorem 4.1).
N
γ
m
κQCD ≥
V Var( bCα(1, 1)) ≤
chyb ≥
3
1/200
3
0.695555
11.501598
0.043472
3
1/100
3
0.335555
23.841060
0.020972
3
1/100
4
0.467499
17.112300
0.029218
3
1/80
4
0.287499
27.826087
0.017968
4
1/100
3
0.595555
10.074627
0.049629
4
1/100
4
0.727500
8.247423
0.060625
6
1/100
3
1.115555
3.585658
0.139444
8
1/100
3
1.635555
1.834240
0.272592
β
SU(2) Tube Gap
1
2
3
4
5
6
0
1
2
3
∆Ehyb(β, β)
10 CΠu(β, β)
(a) Exact SU(2) Tube Hybrid Gap
N
4D Hybrid Concentration
3
4
6
8
0
0.1
0.2
0.3
Herbst chyb (Θ(N2))
V Var( bCα)/100
(b) 4D QCD Hybrid (Nf = 2, m = 3)
Figure 1. (a) Exact two-staple 4-plaquette SU(2) closed-tube isotropic hybrid gap
∆Ehyb(β, β) > 0 and scaled hybrid correlator 10 CΠu(β, β) > 0 (Table 1, Theo-
rem 3.1(2)). (b) Dynamical 4D QCD (Nf = 2, γ = 1/100, m = 3, r = T = 1,
Table 3) Θ(N2) Herbst concentration rate chyb and O(1/N2) scaled variance ceiling
V Var( bCα)/100 (Theorem 4.1).
6. Scope and Limitations
(1) Finite-T two-staple tube vs. infinite-4D asymptotic hybrid gap: Theorem 3.1(2)
proves a strictly positive hybrid gluonic-excitation gap ∆Ehyb > 0 for the exact 4-plaquette
SU(2) closed tube at r = T = 1; proving a strictly positive asymptotic 4D hybrid excitation


8
LLUÍS ERIKSSON
gap limT→∞(V eﬀ
Πu(r, T)−V eﬀ
Σ+
g (r, T)) > 0 at arbitrary separation r and weak coupling remains
open non-perturbatively [3, 2].
(2) Strong-coupling Bakry–Émery window and continuum physics: Theorem 2.1 holds
at every β > 0, whereas Theorem 4.1 operates strictly inside the strong-coupling heavy-
quark Bakry–Émery window (γ < 1/48). Establishing continuum hybrid-meson spectra
or a continuum 4D Yang–Mills mass gap at weak coupling remains completely open; no
continuum mass-gap claim is made here.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. Gunnar S. Bali and Antonio Pineda, QCD phenomenology of static sources and gluonic excitations at short
distances, Physical Review D 69 (2004), no. 9, 094001.
3. K. J. Juge, J. Kuti, and C. Morningstar, Fine structure of the QCD string spectrum, Physical Review Letters 90
(2003), no. 16, 161601.
4. K. J. Juge, J. Kuti, and C. J. Morningstar, Ab initio study of hybrid ¯bgb mesons, Physical Review Letters 82
(1999), no. 22, 4400–4403.
5. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
6. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
7. A. A. Migdal, Recursion equations in gauge field theories, Soviet Physics JETP 42 (1975), no. 3, 413–418.
8. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-63ABHMD3VA9YPSZ4/
