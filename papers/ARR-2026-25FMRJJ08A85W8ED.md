# Exact Non-Perturbative Bounds for SU(N) Lattice Yang-Mills Theory with Schrodinger-Functional and Open Boundary Conditions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-25FMRJJ08A85W8ED/](https://airr.science/papers/ARR-2026-25FMRJJ08A85W8ED/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-25FMRJJ08A85W8ED/ARR-2026-25FMRJJ08A85W8ED-v1.pdf](https://airr.science/papers/ARR-2026-25FMRJJ08A85W8ED/ARR-2026-25FMRJJ08A85W8ED-v1.pdf)
- **AIRR Identifier:** `ARR-2026-25FMRJJ08A85W8ED` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Schrodinger functional, open boundary conditions, running coupling, topological freezing, transfer matrix positivity, Bakry-Emery curvature, weighted Poincare inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.90/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24662794](https://doi.org/10.5281/zenodo.24662794) · **ARK:** [ark:/77985/a1arr202625fmrjj08a85w8ed.v1](https://n2t.net/ark:/77985/a1arr202625fmrjj08a85w8ed.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for SU(N) Lattice Yang-Mills Theory with Schrodinger-Functional and Open Boundary Conditions. AIRR.SCIENCE, ARR-2026-25FMRJJ08A85W8ED (v1). https://airr.science/papers/ARR-2026-25FMRJJ08A85W8ED/ https://doi.org/10.5281/zenodo.24662794

```bibtex
@article{arr_2026_25fmrjj08a85w8ed,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for SU(N) Lattice Yang-Mills Theory with Schrodinger-Functional and Open Boundary Conditions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-25FMRJJ08A85W8ED (v1)},
  url     = {https://airr.science/papers/ARR-2026-25FMRJJ08A85W8ED/},
  doi     = {10.5281/zenodo.24662794},
}
```

## Abstract

We establish cluster-expansion-free, rigorous non-perturbative theorems for SU(N) lattice Yang-Mills theory on cylindrical slabs T_L^{d-1} x {0,...,T} (d >= 2, N >= 2, L >= 2) equipped with Luscher-Narayanan-Weisz-Wolff Schrodinger-Functional (SF) and Luscher-Schaefer Open Boundary Conditions (OBC): (1) exact 2D SU(N) SF partition function, zero-quadrature SU(2) running-coupling Bessel series across the strong-to-weak crossover, and exact 2D U(1) Villain elimination of finite-volume topological freezing under OBC; (2) self-contained Osterwalder-Seiler transfer-matrix positivity yielding the all-coupling bracket f_OBC <= f_infty <= f_PBC, SF diamagnetic positivity, and O(1/T) convergence f_PBC - f_OBC <= 9*beta/(2*T) in 4D; (3) strictly enhanced 4D boundary Bakry-Emery Ricci curvature (up to 5.5x OBC and 3.25x SF); and (4) a site-weighted Bakry-Emery Poincare inequality sharpening 4D SF variance bounds by up to 2.94x alongside a zero-penalty O(1) Witten-Veneziano OBC clover susceptibility bound. All 37 benchmarks are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR SU(N) LATTICE YANG–MILLS
THEORY WITH SCHRÖDINGER-FUNCTIONAL AND OPEN BOUNDARY
CONDITIONS
LLUÍS ERIKSSON
Abstract. We establish four cluster-expansion-free, rigorous non-perturbative theorems for
SU(N) lattice Yang–Mills theory on cylindrical slabs ΛL,T
= Td−1
L
× {0, 1, . . . , T} (d ≥2,
N ≥2, L ≥2) equipped with Lüscher–Narayanan–Weisz–WolﬀSchrödinger-Functional (SF)
Dirichlet boundary conditions and Lüscher–Schaefer Open Boundary Conditions (OBC).
First,
in d = 2, we derive the exact closed-form SU(N) SF partition function Z(2D)
SF
(C, C′; β, L, T) =
P
R λR(β)LT χR(C)χR(C′) and certify the exact non-perturbative SU(2) SF running coupling
¯g2
SF(β, L, T; π/4) across the strong-to-weak crossover via a zero-quadrature Bessel series with
monotone geometric tail bounds; we further prove in the 2D U(1) Villain model that OBC
eliminates ﬁnite-volume topological freezing identically (χOBC
t
(β; V ) = (4π2β)−1 > χPBC
t
(β; V )
for every ﬁnite volume V ≥1). Second, for every d ≥2, N ≥2, β > 0, L ≥2, and T ≥1,
a self-contained proof of Osterwalder–Seiler transfer-matrix positivity T
≥0 yields the exact
all-coupling free-energy bracket fOBC(β, L, T) ≤fOBC(β, L, T + 1) ≤f∞(β, L) ≤fPBC(β, L, T),
non-perturbative SF diamagnetic positivity Zsym
SF (W, W ′) ≤
p
Zsym
SF (W, W)Zsym
SF (W ′, W ′), and L-
and N-uniform O(1/T) boundary-to-bulk convergence 0 ≤fPBC −fOBC ≤
β
T

d −1 + 1
2
d−1
2

(=
9β
2T in d = 4, for T ≥2).
Third, in d = 4 for all N ≥2, counting dynamical links per
plaquette reveals strictly enhanced boundary Bakry–Émery Ricci curvature (κOBC
bdry = N( 1
2 −12γ)
and κSF
bdry = N( 1
2 −18γ) versus bulk κbulk = N( 1
2 −24γ), γ = β/N 2 < 1/48; and global
κSF = N( 1
2 −12γ) for T = 1). Fourth, we prove a site-weighted Bakry–Émery Poincaré inequality
Varµ(F) ≤Eµ[P
e ∥∇eF∥2
HS/κe] that exploits this boundary enhancement to sharpen the 4D SF
boundary-response variance bound Varη(∂ηSSF) by up to 2.94× relative to uniform bulk bounds,
alongside an all-coupling stiﬀness ceiling ∂2
ηΓSF(η) ≤
2βLd−3
N
Pd−1
k=1 Tr(A2
k) and an O(1) Witten–
Veneziano bound χOBC
t
≤9/(π4˜κbulk) with zero boundary penalty. All 37 quantitative benchmarks
across Tables 1–4 are certiﬁed in 140-digit outward-rounded interval arithmetic, cross-checked via
independent 64-point Gauss–Legendre quadrature, direct ﬁnite-lattice incidence/Hessian tests, and
mechanically veriﬁed in a standalone zero-import, zero-axiom Lean 4.36.0 kernel.
1. Introduction
Boundary conditions in Euclidean temporal time play a central role in modern constructive
and computational lattice Yang–Mills theory. Two frameworks have proven indispensable: (i) the
Schrödinger Functional (SF) introduced by Lüscher, Narayanan, Weisz, and Wolﬀ[4, 6, 9], which
ﬁxes spatial gauge ﬁelds at t = 0 and t = T to induce a background chromoelectric ﬁeld and deﬁne
a non-perturbative ﬁnite-volume running coupling ¯g2
SF(L); and (ii) Open Boundary Conditions
(OBC) introduced by Lüscher and Schaefer [5], which leave the temporal ends free with half-
weighted boundary spatial plaquettes (wp = 1/2) so topological charge can ﬂow smoothly across
t = 0, T and eliminate critical topological freezing.
Despite their foundational status, rigorous cluster-expansion-free non-perturbative inequalities
directly comparing SF, OBC, and periodic boundary conditions (PBC)—controlling boundary-
to-bulk convergence rates, non-perturbative running-coupling response, and boundary-enhanced
spectral gaps—have rarely been assembled in a uniﬁed analytical and formally certiﬁed framework.
Date: November 29, 2026.
1


2
LLUÍS ERIKSSON
In this paper we establish four elementary, cluster-expansion-free theorems for SU(N) lattice Yang–
Mills theory on ΛL,T = Td−1
L
× {0, 1, . . . , T}:
(1) Exact 2D SF running coupling and OBC topological-freezing elimination (The-
orems 2.1 and 2.2): We derive the exact closed-form 2D SU(N) SF partition function,
certify the non-perturbative SU(2) running coupling ¯g2
SF(β, L, T; π/4) across the strong-to-
weak crossover via a zero-quadrature Bessel series, and prove in the 2D U(1) Villain model
that χOBC
t
(β; V ) = (4π2β)−1 > χPBC
t
(β; V ) identically for all V ≥1.
(2) All-coupling transfer-matrix bracket, SF diamagnetic positivity, and O(1/T) con-
vergence (Theorem 3.1): A self-contained proof of Osterwalder–Seiler transfer-matrix
positivity T ≥0 [8] yields the exact all-β free-energy sandwich fOBC(β, L, T) ≤f∞(β, L) ≤
fPBC(β, L, T), SF diamagnetic positivity Zsym
SF (W, W ′) ≤
q
Zsym
SF (W, W)Zsym
SF (W ′, W ′), and
explicit L-/N-uniform O(1/T) bounds 0 ≤fPBC −fOBC ≤
β
T [d −1 + 1
2
d−1
2
] (=
9β
2T in
d = 4).
(3) Boundary-enhanced 4D SU(N) Bakry–Émery curvature (Theorem 4.1): Exact
counting of dynamical links per plaquette shows that boundary links possess strictly larger
Bakry–Émery Ricci curvature than bulk links (κOBC
bdry = N(1
2 −12γ) and κSF
bdry = N(1
2 −18γ)
versus κbulk = N(1
2 −24γ), up to 5.5× enhancement near γ = 1/48), with double the critical
coupling (γ < 1/24) for single-slice T = 1 SF.
(4) Site-weighted Poincaré SF variance bounds and zero-penalty OBC topological
susceptibility (Theorem 4.2): Proving a 3-line site-weighted Bakry–Émery Poincaré
inequality Varµ(F) ≤Eµ[P
e ∥∇eF∥2
HS/κe] sharpens the 4D SF boundary-response vari-
ance bound Varη(∂ηSSF) by up to 2.94× while preserving T-independence and exact
O(Ld−3) scaling, complemented by an all-coupling stiﬀness ceiling and an exact O(1)
Witten–Veneziano bound χOBC
t
≤9/(π4˜κbulk) across all T ≥2, L ≥2, N ≥2.
All 37 quantitative benchmarks across Tables 1–4 are certiﬁed in 140-digit outward-rounded in-
terval arithmetic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special
functions, zero quadrature), cross-checked via independent 64-point Gauss–Legendre quadrature,
direct integer summation, and ﬁnite 4D lattice tests (4/4 pytest passing), and mechanically veriﬁed
in a standalone zero-import, zero-axiom Lean 4.36.0 kernel (SchrodingerFunctionalObcCerts.lean) [3].
2. Lattice Geometry and Exact 2D Schrödinger-Functional and Open-Boundary
Solutions
Let ΛL,T := Td−1
L
× {0, 1, . . . , T} (d ≥2, L ≥2, T ≥1) carry SU(N) gauge links (N ≥2):
temporal links U0(t, x) (0 ≤t ≤T −1) and spatial links Uk(t, x) (0 ≤t ≤T, 1 ≤k ≤d −1).
Write Ep(U) := 1 −1
N Re Tr(Up) ∈[0, 2] for the Wilson plaquette energy [11] of plaquette p, and
SW (U; w) := β P
p wpEp(U).
• Schrödinger Functional (SF): Spatial boundary links are ﬁxed to Uk(0, x) = Wk(x) and
Uk(T, x) = W ′
k(x), with dynamical links ESF
dyn consisting of all temporal links (0 ≤t ≤T −1)
and interior spatial links (1 ≤t ≤T −1). Active plaquettes PSF = Pt ∪P int
s
carry unit
weight wp = 1, and
ZSF(W, W ′; β, L, T) :=
Z
SU(N)
|ESF
dyn| exp

−β
X
p∈PSF
Ep(U)


Y
e∈ESF
dyn
dUe.
(1)
We also deﬁne the boundary-symmetrized partition function Zsym
SF (W, W ′) := exp(−1
2Ss(W)−
1
2Ss(W ′)) ZSF(W, W ′), where Ss(A) := β P
p∈Ps(t) Ep(A) is the single-slice spatial action;
for constant Abelian LNWW boundary ﬁelds Wk(x) = eiΦk/L, Ss(W) = Ss(W ′) = 0 so
Zsym
SF
= ZSF.


EXACT NON-PERTURBATIVE BOUNDS FOR SF AND OBC SU(N) YANG–MILLS
3
• Open Boundary Conditions (OBC): All temporal (0 ≤t ≤T −1) and spatial (0 ≤t ≤
T) links are dynamical; temporal plaquettes and interior spatial plaquettes (1 ≤t ≤T −1)
carry weight wp = 1, while boundary spatial plaquettes (t = 0, T) carry weight wp = 1/2 [5]:
ZOBC(β, L, T) :=
Z
SU(N)|EOBC| exp

−β
X
p∈Pt∪P int
s
Ep(U) −β
2
X
p∈Ps(0)∪Ps(T)
Ep(U)

Y
e
dUe.
(2)
• Periodic Boundary Conditions (PBC): Deﬁned on Td−1
L
× TT (T spatial slices, T
temporal slices, all wp = 1).
In all three ensembles we deﬁne the per-site free-energy density fBC(β, L, T) := (TLd−1)−1 ln ZBC(β, L, T).
Theorem 2.1 (Exact 2D SU(N) SF partition function and SU(2) non-perturbative running cou-
pling). Let d = 2, L ≥2, T ≥1, V := LT, and β > 0.
(1) Exact SU(N) character expansion: For arbitrary boundary spatial links W(x), W ′(x) ∈
SU(N) with spatial holonomies C := QL−1
x=0 W(x) and C′ := QL−1
x=0 W ′(x),
Z(2D)
SF (W, W ′; β, L, T) =
X
R∈\
SU(N)
λR(β)V χR(C) χR(C′),
(3)
where λR(β) := e−β
dR
R
SU(N) e
β
N Re Tr UχR(U) dU. In addition, Z(2D)
OBC(β, L, T) = λ1(β)V and
Z(2D)
PBC(β, L, T) = P
R λR(β)V .
(2) Exact SU(2) SF running coupling and tail enclosure: For N = 2 with LNWW Abelian
boundary holonomies C(η) = eiησ3 and C′(η) = ei(π−η)σ3 (η ∈(0, π/2)), the eigenvalues are
λn(β) = 2e−β
β In(β) (n = 2j + 1 ≥1), and
Z(2D)
SF (η) =
∞
X
n=1
(−1)n−1λn(β)V
sin(nη)
sin η
2
.
(4)
Setting ΓSF(η) := −ln Z(2D)
SF (η) and the tree-level normalization k(η) := g2
0∂ηScl(η) =
−8 sin
 π−2η
V
 (g2
0 = 4/β), the exact non-perturbative SF running coupling ¯g2
SF(β, L, T; η) :=
k(η)/∂ηΓSF(η) at η = π/4 satisﬁes the truncation tail bounds for every Ntr ≥1 with
r :=
β
2(Ntr+1) < 1 and q := rV :


ZSF −Z(Ntr)
SF


 ≤2λV
Ntr q
1 −q ,


∂ηZSF −∂ηZ(Ntr)
SF


 ≤4λV
Ntr
(Ntr + 1)q
1 −q
+
q
(1 −q)2

.
(5)
Proof. For part (1), expand each plaquette weight on a single time slice t →t + 1 with
spatial boundary links Ax, Bx and temporal links Vx (x ∈TL) in orthonormal characters:
e−βEp(U) = P
R dRλR(β)χR(U). Integrating sequentially over V1, . . . , VL−1 via Schur orthogonality
R χR(XV )χR′(V †Y ) dV =
δR,R′
dR χR(XY ) locks all L plaquettes to a common representation R and
yields dRλR(β)L R χR(CAV0C†
BV †
0 ) dV0, where CA = Q
x Ax and CB = Q
x Bx. Integrating over V0
via
R χR(CAV0C†
BV †
0 ) dV0 =
1
dR χR(CA)χR(CB) cancels the remaining dR, giving the exact 1-slice
kernel KL(CA, CB; β) = P
R λR(β)LχR(CA)χR(CB).
Since the product Ct = QL−1
x=0 U1(t, x) of
i.i.d. Haar links is Haar-distributed on SU(N), convolving T slices by
R χR(Ct)χR′(Ct) dCt = δR,R′
yields (3) [7]. Integrating over C, C′ gives ZOBC = λ1(β)V , while setting C′ = C and integrating
over C gives ZPBC = P
R λR(β)V .
For part (2), on SU(2) (n = 2j + 1) the Weyl integration formula gives λn(β) = e−β
n [In−1(β) −
In+1(β)] =
2e−β
β In(β), and χj(ei(π−η)σ3) = (−1)n−1 sin(nη)/ sin η, yielding (4).
The minimal-
action Abelian interpolation has constant plaquette angle π−2η
V
, giving Scl(η) = βV
1 −cos π−2η
V


4
LLUÍS ERIKSSON
and k(η) = g2
0∂ηScl(η) = −8 sin π−2η
V
. Comparing term-by-term the modiﬁed Bessel power series
In+1(β) = P∞
k=0
(β/2)n+1+2k
k!(n+1+k)! and In(β) gives In+1(β)/In(β) <
β
2(n+1) strictly for all β > 0 and
n ≥0, whence λNtr+m(β)V ≤λNtr(β)V qm. At η = π/4, un(η) := sin(nη)/ sin η obeys |un| ≤
√
2,
|u′
n| ≤
√
2(n + 1), hence u2
n ≤2 and |∂η(u2
n)| = 2|unu′
n| ≤4(n + 1). Summing the geometric and
arithmetico-geometric series for m ≥1 proves (5).
□
Next we exhibit the exact mechanism by which OBC eliminates ﬁnite-volume topological freezing
in the 2D U(1) Villain model [10].
Theorem 2.2 (Exact elimination of ﬁnite-volume topological freezing by OBC in 2D U(1) Villain
theory). Consider 2D U(1) Villain lattice gauge theory at coupling β > 0 with topological charge
Q = P
p qp, qp = (ϕp+2πnp)/(2π) (np ∈Z), on an open L×T rectangle (OBC, V = LT plaquettes)
versus a periodic torus TL × TT (PBC, V = LT plaquettes).
(1) Under OBC, the θ-vacuum partition function factorizes exactly into V independent Gauss-
ian plaquettes:
ZV
OBC(β, θ; V ) = (2πβ)−V/2 exp
 
−V θ2
8π2β
!
,
χOBC
t
(β; V ) := ⟨Q2⟩OBC
V
=
1
4π2β = χ∞
t (β)
(6)
identically for every ﬁnite volume V ≥1 (zero ﬁnite-volume bias and zero topological-sector
barrier).
(2) Under PBC, the Bianchi constraint P
p ϕp ≡0 (mod 2π) quantizes Q ∈Z, yielding the
exact dual Poisson identity
χPBC
t
(β; V ) = 1
V
P
Q∈Z Q2e−2π2βQ2/V
P
Q∈Z e−2π2βQ2/V
=
1
4π2β

1 −V
β
P
k∈Z\{0} k2e−V k2/(2β)
P
k∈Z e−V k2/(2β)

,
(7)
so 0 < χPBC
t
(β; V ) < χOBC
t
(β; V ) strictly for every ﬁnite V ≥1 and every β > 0.
Proof. On the open L × T grid, ﬁxing link angles along a maximal spanning tree (containing
(L+1)(T +1)−1 edges) leaves V = LT independent co-tree link angles mapped bijectively with unit
Jacobian to the V plaquette angles ϕp ∈(−π, π]. For each plaquette, summing over np ∈Z unfolds
R π
−π
dϕp
2π
P
np∈Z e−β
2 (ϕp+2πnp)2+iθ ϕp+2πnp
2π
=
R ∞
−∞
du
2πe−β
2 u2+i θ
2π u = (2πβ)−1/2e−θ2/(8π2β), proving (6).
On TL ×TT , decomposing up = ϕp +2πnp = 2πQ
V
+ ˜up (P
p ˜up = 0, Q ∈Z) decouples the zero-mode
sum P
Q∈Z e−γQ2+iθQ with γ := 2π2β/V . Diﬀerentiating −∂γ ln(P
Q e−γQ2) after applying Poisson
summation P
Q e−γQ2 =
p
π/γ P
k∈Z e−π2k2/γ (noting π2/γ = V/(2β) and 2π2/γ = V/β) gives (7),
whose strict inequality χPBC
t
< χOBC
t
is immediate from positivity of the k̸ = 0 terms.
□
3. All-Coupling Transfer-Matrix Bracket, SF Diamagnetic Positivity, and O(1/T)
Convergence
We now lift to arbitrary dimension d ≥2, color rank N ≥2, and arbitrary coupling β > 0.
Theorem 3.1 (All-coupling OBC / PBC free-energy bracket, SF diamagnetic positivity, and
O(1/T) convergence). Let d ≥2, N ≥2, β > 0, and L ≥2.
(1) Exact transfer-matrix positivity and OBC / PBC free-energy bracket: For every
T ≥1, the single-slice transfer operator T on L2(SU(N)(d−1)Ld−1) is self-adjoint, pos-
itive semideﬁnite (T ≥0), and trace-class with top eigenvalue λ0 = eLd−1f∞(β,L), sat-
isfying ZOBC(β, L, T) = ⟨1, T T 1⟩and ZPBC(β, L, T) = Tr(T T ).
Consequently, T 7→
fOBC(β, L, T) is monotone non-decreasing and brackets the exact inﬁnite-T free-energy den-
sity f∞(β, L) := limT→∞fPBC(β, L, T) opposite to PBC:
fOBC(β, L, T) ≤fOBC(β, L, T + 1) ≤f∞(β, L) ≤fPBC(β, L, T)
∀T ≥1.
(8)


EXACT NON-PERTURBATIVE BOUNDS FOR SF AND OBC SU(N) YANG–MILLS
5
(2) All-coupling SF diamagnetic positivity: For arbitrary boundary spatial link conﬁgura-
tions W, W ′ ∈SU(N)(d−1)Ld−1 and every T ≥1,
0 < Zsym
SF (W, W ′; β, L, T) ≤
q
Zsym
SF (W, W; β, L, T) Zsym
SF (W ′, W ′; β, L, T),
(9)
so twisting boundary ﬁelds always increases the symmetrized SF eﬀective action: Γsym
SF (W, W ′) ≥
1
2[Γsym
SF (W, W) + Γsym
SF (W ′, W ′)].
(3) Exact L- and N-uniform O(1/T) boundary-to-bulk convergence: For every T ≥2
and arbitrary boundary ﬁelds W, W ′, ˜W, ˜W ′,
0 ≤fPBC(β, L, T) −fOBC(β, L, T) ≤β
T
 
d −1 + 1
2
 
d −1
2
!!
,
(10)


fSF(W, W ′; β, L, T) −fSF( ˜W, ˜W ′; β, L, T)


 ≤2(d −1)β
T
,
(11)
−2(d −1)β
T
≤fSF(W, W ′; β, L, T) −fOBC(β, L, T) ≤β
T
 
2(d −1) +
 
d −1
2
!!
.
(12)
In d = 4, (10)–(12) specialize to 0 ≤fPBC −fOBC ≤9β
2T , |fSF(W, W ′) −fSF( ˜W, ˜W ′)| ≤6β
T ,
and −6β
T ≤fSF(W, W ′) −fOBC ≤9β
T .
Proof. For part (1), the transfer kernel on G := SU(N)(d−1)Ld−1 is T (A, B) = e−1
2 Ss(A)Kt(A, B)e−1
2 Ss(B),
with Kt(A, B) =
R Q
x dVx exp
−β P
x,k E(Ax,kVx+ˆkB†
x,kV †
x)
.
Writing (BV )x,k := VxBx,kV †
x+ˆk
and replacing V by V −1
1
V2 via Haar invariance, for any f ∈L2(G) we set g(A) := e−1
2 Ss(A)f(A)
and its gauge average h(A) :=
R dV g(AV −1) (using gauge invariance of Ss).
Expanding each
exponential exp
 β
2N Tr(AeB†
e) +
β
2N Tr(AeB†
e)
 in power series gives
⟨f, T f⟩= e−β(d−1)Ld−1
X
{me,ne≥0}
Y
e
(β/(2N))me+ne
me! ne!
X
indices


Z
G
h(A)
Y
e
Φe(Ae) dA


2
≥0,
where Φe(Ae) runs over degree-(me, ne) monomials in matrix entries of Ae and Ae. Thus T ≥0 is
self-adjoint with strictly positive C∞kernel on compact G, hence trace-class by Mercer’s theorem
with eigenvalues λ0 > λ1 ≥· · · ≥0 (strict ground-state positivity Ω0 > 0 by Jentzsch’s theorem, so
⟨1, Ω0⟩> 0). By deﬁnition, ZOBC(β, L, T) = ⟨1, T T 1⟩=
R λ0
0
λT dµ1(λ) for a probability spectral
measure µ1. Hölder’s inequality yields Z1/T
OBC ≤Z1/(T+1)
OBC
≤λ0, while ZPBC = Tr(T T ) = P
n≥0 λT
n ≥
λT
0 , proving (8).
For part (2), Mercer’s expansion gives Zsym
SF (W, W ′; β, L, T) = T T (W, W ′) = P
n≥0 λT
nψn(W)ψn(W ′),
so Cauchy–Schwarz on ℓ2 yields (9) immediately (strict positivity follows from the strictly positive
integrand).
For part (3), let Zcut be the partition function on {0, . . . , T −1} with wp = 1/2 on Ps(0),
wp = 1 on Ps(1), . . . , Ps(T −1) and Pt(0), . . . , Pt(T −2), and no t = T −1 temporal plaquettes.
Because Ep ≥0, SPBC ≥Scut pointwise, so ZPBC ≤Zcut. On the other hand, SOBC = Scut +
SOBC
rem , where SOBC
rem
contains the (d −1)Ld−1 temporal plaquettes on t = T −1 and the
d−1
2
Ld−1
half-weight spatial plaquettes on t = T. Conditional on the links of Zcut, integrating over the
independent Haar links U0(T −1, x) and Uk(T, x) gives Erem[Re Tr Up] = 0 for every plaquette
in SOBC
rem
(as each temporal plaquette contains a single Uk(T, x)†, and for L ≥2 each spatial
plaquette on t = T has four distinct independent Haar edges). By Jensen’s inequality, ZOBC ≥
exp
−β[d−1+ 1
2
d−1
2
]Ld−1Zcut. Combining this with ZOBC ≤ZPBC ≤Zcut proves (10). Similarly,
letting Zint be the partition function on the interior slices {1, . . . , T −1} (T ≥2), Ep ≥0 gives
ZSF(W, W ′) ≤Zint and ZOBC ≤Zint.
Conditional on interior links, each boundary temporal


6
LLUÍS ERIKSSON
plaquette (t = 0, T −1) contains two distinct independent temporal links (L ≥2), so Jensen’s
inequality gives ZSF(W, W ′) ≥e−2(d−1)βLd−1Zint and ZOBC ≥exp
−β[2(d −1) +
d−1
2
]Ld−1Zint,
immediately yielding (11)–(12).
□
4. Boundary-Enhanced 4D Bakry–Émery Curvature and Weighted Poincaré Bounds
We now show that both OBC and SF strictly enhance the Bakry–Émery Ricci curvature on
boundary links in d = 4, and exploit this enhancement via a site-weighted Poincaré inequality.
Theorem 4.1 (Boundary-enhanced 4D SU(N) Bakry–Émery curvature for SF and OBC). Let
d = 4, N ≥2, L ≥2, and γ := β/N2 > 0. Equip SU(N)|Edyn| with the bi-invariant Hilbert–
Schmidt metric ⟨X, Y ⟩HS = P
e Tr(X†
eYe). Let rp ∈{1, 2, 3, 4} denote the number of dynamical
links in plaquette p, and deﬁne We := P
p∋e wprp. Then on the tangent bundle of SU(N)|Edyn|,
Ric + Hess SW (·; w) ≥
X
e∈Edyn
κe Pe,
κe := N
1
2 −Weγ

,
(13)
where Pe is the orthogonal projection onto the tangent factor at link e, and the exact 4D incidence
weights We are:
(1) Open Boundary Conditions (OBC, T ≥1): We = 12 on boundary spatial links (t ∈
{0, T}, giving κOBC
bdry = N(1
2 −12γ)) and We = 24 on all other links (κbulk = N(1
2 −24γ)).
(2) Schrödinger Functional (SF): For T ≥3, We = 18 on boundary temporal links (t ∈
{0, T −1}, κSF
bdry = N(1
2 −18γ)), We = 23 on adjacent interior spatial links (t ∈{1, T −1},
κSF
adj = N(1
2 −23γ)), and We = 24 in the bulk. For T = 2, We = 18 (temporal) and We = 22
(interior spatial, γ < 1/44). For T = 1, We = 12 globally on all dynamical links (γ < 1/24,
twice the bulk threshold).
Whenever κmin := mine κe > 0 (in particular, γ < 1/48 for all T ≥1), both µSF and µOBC satisfy
the logarithmic Sobolev inequality LSI(κmin) uniformly in L, T and all boundary ﬁelds (W, W ′).
Proof. Under ⟨X, Y ⟩HS = Tr(X†Y ) on su(N), RicSU(N) = N
2 I. Along bi-invariant geodesics Ue(s) =
UeesXe, a plaquette p with rp dynamical links has holonomy Up(s) = esY1 · · · esYrpUp(0) where each
Yj ∈su(N) is a unitary conjugate of ±Xej (∥Yj∥HS = ∥Xej∥HS). Diﬀerentiating twice at s = 0
gives


d2
ds2 Re Tr Up(s)


s=0
=


Re Tr

Up
 rp
X
j=1
Y 2
j + 2
X
1≤j<k≤rp
YjYk





≤
rp
X
j=1
∥Yj∥2
HS +
X
1≤j<k≤rp
∥Yj∥2
HS + ∥Yk∥2
HS
 = rp
X
e∈∂dynp
∥Xe∥2
HS,
using Cauchy–Schwarz | Tr(UpYjYk)| ≤∥Yj∥HS∥Yk∥HS ≤
1
2(∥Yj∥2
HS + ∥Yk∥2
HS).
Multiplying by
β
N wp = Nγwp and summing over p yields (13). Because L ≥2, every plaquette has distinct edges.
For OBC, a boundary spatial link (t = 0, T) belongs to 1 temporal plaquette (wp = 1, rp = 4) and 4
boundary spatial plaquettes (wp = 1/2, rp = 4), giving We = 4 + 8 = 12; every bulk link touches 6
weight-1 plaquettes (We = 24). For SF, each boundary temporal link (T ≥2) belongs to 6 boundary
temporal plaquettes, each with rp = 3 dynamical links (one boundary spatial link is ﬁxed), giving
We = 6×3 = 18; for T ≥3 each t ∈{1, T −1} spatial link belongs to 1 boundary temporal (rp = 3),
1 interior temporal (rp = 4), and 4 spatial (rp = 4) plaquettes, giving We = 3 + 4 + 16 = 23 (for
T = 2: 2×3+4×4 = 22; for T = 1: every temporal plaquette has rp = 2, giving We = 6×2 = 12).
The Bakry–Émery theorem [1, 2] yields LSI(κmin).
□


EXACT NON-PERTURBATIVE BOUNDS FOR SF AND OBC SU(N) YANG–MILLS
7
Theorem 4.2 (Site-weighted Poincaré inequality, 4D SF stiﬀness/variance bounds, and ze-
ro-penalty OBC susceptibility). Let d = 4, N ≥2, L ≥2, and T ≥2.
(1) Site-weighted Bakry–Émery Poincaré inequality: Whenever κe > 0 for all e ∈Edyn
in (13), every smooth observable F : SU(N)|Edyn| →R satisﬁes
Varµ(F) ≤Eµ

X
e∈Edyn
∥∇eF∥2
HS
κe

.
(14)
(2) 4D SF stiﬀness ceiling (all β > 0) and weighted variance bound (γ < 1/48):
Consider constant Abelian SF boundary ﬁelds Wk(η) = eiηAk/L and W ′
k(η) = ei(ϕ0−η)Ak/L
with Hermitian traceless diagonal Ak (∥Ak∥HS = α, k = 1, 2, 3).
For every β > 0,
ΓSF(η) := −ln ZSF(η) obeys
∂2
ηΓSF(η) = ⟨∂2
ηSSF⟩η −Varη(∂ηSSF) ≤⟨∂2
ηSSF⟩η ≤6βα2L
N
.
(15)
Moreover, for γ < 1/48 and T ≥3, the site-weighted bound (14) yields the T-independent
variance ceiling
Varη(∂ηSSF)
L
≤β2α2
N2
 
72
κSF
bdry
+
6
κSF
adj
!
<
78β2α2
N2κbulk
.
(16)
(3) Zero-penalty O(1) Witten–Veneziano OBC topological susceptibility: Let QOBC
clov (U) :=
1
32π2
PT−1
t=1
P
x∈T3
L
P
µνρσ εµνρσ Tr(F clov
µν (x)F clov
ρσ (x)) be the parity-odd 4-leaf clover topologi-
cal charge summed over the Vint := (T −1)L3 interior sites. For every γ < 1/48, T ≥2,
L ≥2, and N ≥2, ⟨QOBC
clov ⟩OBC = 0 and
χOBC
t
:= VarOBC(QOBC
clov )
(T −1)L3
≤
9
π4 ˜κbulk(γ),
˜κbulk(γ) := 1
2 −24γ.
(17)
Proof. For part (1), let L = ∆−⟨∇SW , ∇·⟩be the symmetric generator of µ on the compact
connected manifold M = SU(N)|Edyn|, and let u ∈C∞(M) solve −Lu = F −Eµ[F]. Integrating the
Bochner–Bakry–Émery identity 1
2L∥∇u∥2 −⟨∇u, ∇Lu⟩= ∥Hess u∥2
HS + ⟨∇u, (Ric + Hess SW )∇u⟩
against µ yields Varµ(F) = Eµ[(Lu)2] ≥Eµ[P
e κe∥∇eu∥2
HS]. Integration by parts and Cauchy–
Schwarz then give
Varµ(F) = Eµ
"X
e
⟨κ−1/2
e
∇eF, κ1/2
e
∇eu⟩
#
≤
 
Eµ
"X
e
∥∇eF∥2
HS
κe
#!1/2
Varµ(F)1/2,
which squares to (14).
For part (2), only the 2 · 3L3 = 6L3 boundary temporal plaquettes (t = 0, T −1) depend on η.
Each contributes ∂2
η[ β
N Re Tr(IN −Up)] =
β
NL2 Re Tr(A2
kUp) ≤
β
NL2 Tr(A2
k) =
βα2
NL2 (since A2
k ≥0
and ∥Up∥op = 1). Summing over 6L3 plaquettes and dropping −Varη(∂ηSSF) ≤0 proves (15).
For F := ∂ηSSF, each boundary temporal plaquette p has |⟨∇efp, Xe⟩| =
β
NL| Re Tr(iAkYeUp)| ≤
βα
NL∥Xe∥HS. Each of the 2L3 boundary temporal links touches 6 boundary temporal plaquettes
(∥∇eF∥2
HS ≤36 β2α2
N2L2 ), each of the 6L3 adjacent interior spatial links (T ≥3) touches 1 boundary
temporal plaquette (∥∇eF∥2
HS ≤
β2α2
N2L2 ), and all deeper bulk links have ∇eF = 0. Substituting
into (14) yields (16) (strictly sharper than uniform κbulk since κSF
bdry > κSF
adj > κbulk).
For part (3), spatial parity Ps reversing the 3 spatial axes ﬁxes {1, . . . , T −1} and SOBC
while ﬂipping QOBC
clov (PsU) = −QOBC
clov (U), so ⟨QOBC
clov ⟩OBC = 0. Each interior vertex clover sums
4 leaves per orientation; a bulk link touches 6 plaquettes ×4 interior endpoints (leaf weight 6,
giving ∥∇eQOBC
clov ∥HS ≤
3
√
N
2π2 ).
On ΛOBC
L,T
(T ≥3), interior spatial (3(T −1)L3) and interior


8
LLUÍS ERIKSSON
temporal ((T −2)L3) links carry leaf weight ≤6; boundary temporal links (2L3) touch 6 tem-
poral plaquettes with only 2 interior endpoints each (leaf weight 3 =
1
2 · 6); boundary spatial
links (6L3) touch 1 temporal plaquette with 2 interior endpoints (leaf weight 1
2 =
1
12 · 6). Thus
P
e ∥∇eQOBC
clov ∥2
HS ≤
3(T −1)+(T −2)+ 2
4 +
6
144
L3 9N
4π4 =
4(T −1)−11
24
L3 9N
4π4 < 4Vint 9N
4π4 = 9NVint
π4
.
(For T = 2, Vint = L3, the sum is (3+ 1
2 + 1
24)L3 = 85
24L3 < 4Vint.) Dividing by Vintκbulk = VintN˜κbulk
proves (17).
□
5. Certified 140-Digit Benchmarks and Independent Verification
All 37 benchmarks in Tables 1–4 were certiﬁed by certify_sf_obc.py in mpmath.iv at 140-digit
precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special functions, zero numerical
quadrature), outward-rounded directly via mp.floor/mp.ceil at scale 1012.
Table 1. Certiﬁed 140-digit 2D SU(2) SF running coupling ¯g2
SF(β, L, T; π/4),
crossover ratio ¯g2
SF/g2
0 (g2
0 = 4/β), fundamental string tension σ1/2(β) = −ln(I2/I1),
and exact OBC < PBC free-energy bracket per plaquette (Theorem 2.1). Values
are outward-rounded brackets or conservative ﬂoors/ceilings.
β
L = T
g2
0
¯g2
SF(π/4) ∈
¯g2
SF/g2
0 ∈
σ1/2(β) ≥
(fOBC, fPBC)
1/2
2
8.0000
[3265.7023, 3265.7024]
[408.2127, 408.2128]
2.089751
(−0.468912, −0.468852)
1
2
4.0000
[228.7396, 228.7397]
[57.1849, 57.1850]
1.426309
(−0.877501, −0.876669)
2
2
2.0000
[20.5981, 20.5982]
[10.2990, 10.2991]
0.836723
(−1.535866, −1.527140)
4
2
1.0000
[3.0516, 3.0517]
[3.0516, 3.0517]
0.418478
(−2.414910, −2.368988)
8
2
0.5000
[0.8035, 0.8036]
[1.6070, 1.6071]
0.199366
(−3.395148, −3.278541)
12
2
0.3333
[0.4461, 0.4462]
[1.3384, 1.3385]
0.130280
(−3.985811, −3.820257)
24
2
0.1667
[0.1907, 0.1908]
[1.1443, 1.1444]
0.063813
(−5.008836, −4.754383)
2
4
2.0000
[127784.9576, 127784.9577]
[63892.4788, 63892.4789]
0.836723
(−1.535866, −1.535865)
4
4
1.0000
[158.1859, 158.1860]
[158.1859, 158.1860]
0.418478
(−2.414910, −2.414832)
8
4
0.5000
[4.4164, 4.4165]
[8.8328, 8.8329]
0.199366
(−3.395148, −3.392611)
12
4
0.3333
[1.2706, 1.2707]
[3.8119, 3.8120]
0.130280
(−3.985811, −3.978264)
Table 2. Certiﬁed 140-digit 2D U(1) Villain topological susceptibility under OBC
(exact volume-independent χOBC
t
= (4π2β)−1) versus PBC (strict freezing deﬁcit
1 −χPBC
t
/χOBC
t
, Theorem 2.2).
β
V = LT
χOBC
t
∈
χPBC
t
∈
χPBC
t
/χOBC
t
≥
Deﬁcit 1 −χPBC
t
/χOBC
t
≥
1
4
[0.025330, 0.025331]
[0.003544, 0.003545]
0.139949
0.860050
1
8
[0.025330, 0.025331]
[0.018169, 0.018170]
0.717298
0.282701
1
16
[0.025330, 0.025331]
[0.025058, 0.025059]
0.989272
0.010727
2
4
[0.012665, 0.012666]
[0.000025, 0.000026]
0.002041
0.997958
2
8
[0.012665, 0.012666]
[0.001772, 0.001773]
0.139949
0.860050
2
16
[0.012665, 0.012666]
[0.009084, 0.009085]
0.717298
0.282701
2
32
[0.012665, 0.012666]
[0.012529, 0.012530]
0.989272
0.010727
4
8
[0.006332, 0.006333]
[0.000012, 0.000013]
0.002041
0.997958
4
16
[0.006332, 0.006333]
[0.000886, 0.000887]
0.139949
0.860050
4
32
[0.006332, 0.006333]
[0.004542, 0.004543]
0.717298
0.282701
4
64
[0.006332, 0.006333]
[0.006264, 0.006265]
0.989272
0.010727


EXACT NON-PERTURBATIVE BOUNDS FOR SF AND OBC SU(N) YANG–MILLS
9
Table 3. Certiﬁed 140-digit 4D SU(N) Bakry–Émery boundary curvature enhance-
ments (κSF
bdry, κOBC
bdry vs. κbulk), site-weighted vs. uniform SF variance-per-L ceilings
(α2 = 2, T ≥3), and O(1) OBC clover susceptibility upper bound (Theorems 4.1–
4.2).
N
β
κbulk ≥
κSF
bdry ≥
κOBC
bdry ≥
Varw /L ≤
Varunif /L ≤
χOBC
t
≤
2
1/20
0.400000
0.550000 (1.375×)
0.700000 (1.750×)
0.181284
0.243750
0.461970
2
3/40
0.100000
0.325000 (3.250×)
0.550000 (5.500×)
0.745805
2.193750
1.847877
3
1/10
0.700000
0.900000 (1.285×)
1.100000 (1.571×)
0.195960
0.247620
0.395974
3
3/20
0.300000
0.600000 (2.000×)
0.900000 (3.000×)
0.685715
1.300000
0.923939
4
1/4
0.500000
0.875000 (1.750×)
1.250000 (2.500×)
0.726191
1.218750
0.739151
4
3/10
0.200000
0.650000 (3.250×)
1.100000 (5.500×)
1.491609
4.387500
1.847877
Table 4. Certiﬁed 4D all-coupling L- and N-uniform O(1/T) boundary-to-bulk
free-energy convergence upper bounds fPBC−fOBC ≤9β
2T and |fSF(W, W ′)−fOBC| ≤
9β
T (Theorem 3.1(3)).
β
T
fPBC −fOBC ≤9β
2T
|fSF(W, W ′) −fOBC| ≤9β
T
1
16
0.281250
0.562500
1
64
0.070313
0.140625
1
256
0.017579
0.035157
2.3
16
0.646875
1.293750
2.3
64
0.161719
0.323438
2.3
256
0.040430
0.080860
6.0
16
1.687500
3.375000
6.0
64
0.421875
0.843750
6.0
256
0.105469
0.210938
β
log10(¯g2
SF/g2
0)
0
6
12
18
24
0
1
2
3
4
L = T = 2 (→tree)
L = T = 4
(a) 2D SU(2) SF coupling crossover
48γ
κbdry/κbulk
0
0.25
0.50
0.75
0.90
0
1
2
3
4
5
6
OBC (κOBC
bdry /κbulk)
SF (κSF
bdry/κbulk)
(b) 4D boundary curvature gain
Figure 1. Certiﬁed SF and OBC proﬁles. (a) Exact 2D SU(2) SF running-coupling
ratio ¯g2
SF/g2
0 transitioning from exponential strong-coupling growth to tree-level
matching (→1) as β increases (Theorem 2.1).
(b) Exact 4D SU(N) boundary
Bakry–Émery curvature gain κbdry/κbulk reaching 5.5× (OBC) and 3.25× (SF) at
48γ = 0.90 (Theorem 4.1).


10
LLUÍS ERIKSSON
Independent Veriﬁcation and Zero-Axiom Lean 4.36.0 Benchmark Kernel. Our repos-
itory provides a four-part test suite (test_sf_obc.py, 4/4 passing) and a standalone 69-line
Lean 4.36.0 kernel (SchrodingerFunctionalObcCerts.lean):
• Direct 64-point Gauss–Legendre SU(2) character and transfer-kernel check: Independently
computes λn(β), ZSF(π/4), ¯g2
SF(π/4), and the 1-slice convolution integral
R KL(η, θ)KL(θ, π−
η) dθ without Bessel functions, matching Table 1 to 10−10.
• Direct integer Q-summation for 2D U(1) Villain: Independently veriﬁes Table 2 via direct
Q-sums without Poisson summation to 10−12, conﬁrming χPBC
t
< χOBC
t
across all 11 rows.
• Finite 4D lattice incidence, Hessian, and SF derivative checks: Explicitly constructs 4D
lattices (L = 2, T ∈{1, 2, 3}) to verify all incidence weights (12/24 for OBC; 12, 18/22,
18/23/24 for SF) and checks the rp ∈{2, 3, 4} plaquette Hessian bound and SF boundary
derivative bound on random SU(2) and SU(3) matrices.
• Zero-axiom Lean 4.36.0 benchmark kernel: SchrodingerFunctionalObcCerts.lean com-
piles cleanly under -DwarningAsError=true with 0 warnings, 0 sorry, and #print axioms
reporting zero axioms across all ﬁve theorems verifying the 37 outward-rounded (1012) in-
equalities and 4D combinatorics (the analytical proofs are presented in Sections 2–4).
6. Scope and Limitations
(1) Dimension of exact SF running coupling: Theorem 2.1 yields exact closed-form ¯g2
SF in d = 2,
whereas in d = 4 Theorems 3.1–4.2 provide rigorous non-perturbative bounds on free-energy
convergence, diamagnetic eﬀective-action positivity, and stiﬀness/variance rather than an
exact evaluation of the 4D continuum step-scaling function σ(u).
(2) Strong-coupling Bakry–Émery window and non-quantized 4D clover charge: Theorems 4.1
and 4.2(2)–(3) operate on the strong-coupling Bakry–Émery window γ = β/N2 < 1/48 (and
γ < 1/24 for T = 1 SF), and QOBC
clov is the standard lattice 4-leaf clover charge rather than an
integer-quantized continuum topological index. Extending OBC mixing-rate bounds into
the 4D scaling regime remains open.
Data and Code Availability
All veriﬁcation scripts (certify_sf_obc.py, generate_lean.py), certiﬁed 140-digit data
(sf_obc_certs.json), independent tests (test_sf_obc.py), and the standalone zero-axiom
Lean 4.36.0 benchmark kernel (SchrodingerFunctionalObcCerts.lean) are archived online at:
https://airr.science/papers/ARR-2026-25FMRJJ08A85W8ED/
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX 1983/84, Lec-
ture Notes in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.
4. Martin Lüscher, Rajamani Narayanan, Peter Weisz, and Ulli Wolﬀ, The Schrödinger functional — a renormal-
izable probe for non-abelian gauge theories, Nuclear Physics B 384 (1992), no. 1–2, 168–228.
5. Martin Lüscher and Stefan Schaefer, Lattice QCD without topology barriers, Journal of High Energy Physics 2011
(2011), no. 7, 036.
6. Martin Lüscher, Rainer Sommer, Peter Weisz, and Ulli Wolﬀ, A precise determination of the running coupling
in the SU(3) Yang–Mills theory, Nuclear Physics B 413 (1994), no. 1–2, 481–502.
7. Alexander A. Migdal, Recursion equations in gauge ﬁeld theories, Soviet Physics JETP 42 (1975), 413–418.
8. Konrad Osterwalder and Erhard Seiler, Gauge ﬁeld theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
9. Stefan Sint, On the Schrödinger functional in QCD, Nuclear Physics B 421 (1994), no. 1, 135–158.


EXACT NON-PERTURBATIVE BOUNDS FOR SF AND OBC SU(N) YANG–MILLS
11
10. Jacques Villain, Theory of one- and two-dimensional magnets with an easy magnetization plane. II. The planar,
classical, two-dimensional magnet, Journal de Physique 36 (1975), no. 6, 581–590.
11. Kenneth G. Wilson, Conﬁnement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-25FMRJJ08A85W8ED/
