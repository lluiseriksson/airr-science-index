# Exact All-Coupling SO(N) and Sp(n) Lattice Yang-Mills Theory: Center-Symmetry Confinement-vs.-Breaking Dichotomy, Exact Andreief Free-Energy Enclosures, and Bakry-Emery Negative-Dimension Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4H9P2DKGFK8ZZ9SM/](https://airr.science/papers/ARR-2026-4H9P2DKGFK8ZZ9SM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4H9P2DKGFK8ZZ9SM/ARR-2026-4H9P2DKGFK8ZZ9SM-v1.pdf](https://airr.science/papers/ARR-2026-4H9P2DKGFK8ZZ9SM/ARR-2026-4H9P2DKGFK8ZZ9SM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4H9P2DKGFK8ZZ9SM` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, orthogonal gauge group, symplectic gauge group, center symmetry, string breaking, Andreief determinant, Bakry-Emery Ricci curvature, negative-dimension duality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.17/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24659518](https://doi.org/10.5281/zenodo.24659518) · **ARK:** [ark:/77985/a1arr20264h9p2dkgfk8zz9sm.v1](https://n2t.net/ark:/77985/a1arr20264h9p2dkgfk8zz9sm.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling SO(N) and Sp(n) Lattice Yang-Mills Theory: Center-Symmetry Confinement-vs.-Breaking Dichotomy, Exact Andreief Free-Energy Enclosures, and Bakry-Emery Negative-Dimension Duality. AIRR.SCIENCE, ARR-2026-4H9P2DKGFK8ZZ9SM (v1). https://airr.science/papers/ARR-2026-4H9P2DKGFK8ZZ9SM/ https://doi.org/10.5281/zenodo.24659518

```bibtex
@article{arr_2026_4h9p2dkgfk8zz9sm,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling SO(N) and Sp(n) Lattice Yang-Mills Theory: Center-Symmetry Confinement-vs.-Breaking Dichotomy, Exact Andreief Free-Energy Enclosures, and Bakry-Emery Negative-Dimension Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4H9P2DKGFK8ZZ9SM (v1)},
  url     = {https://airr.science/papers/ARR-2026-4H9P2DKGFK8ZZ9SM/},
  doi     = {10.5281/zenodo.24659518},
}
```

## Abstract

We investigate d-dimensional (d >= 2) Wilson lattice Yang-Mills theory with orthogonal (SO(N), N >= 3) and compact symplectic (Sp(n) = USp(2n), N = 2n >= 2) gauge groups on periodic hypercubic tori T_L^d. Without invoking polymer or cluster expansions, we establish three self-contained non-perturbative theorems contrasting center-symmetric versus centerless classical gauge groups and quantifying large-N SO(N) <-> Sp(-N) duality: (1) self-contained duplicate-variable Ginibre Z2 domination plus Weighted-Kraft FIFO link queues proving uniform fundamental confinement for all Sp(n) (n >= 1) and even SO(2m) (m >= 2), contrasted with universal all-coupling pure-gauge vector string breaking in centerless SO(3); (2) exact finite Weyl-Andreief Toeplitz-Hankel Bessel determinants and all-coupling dD free-energy enclosures matching exact classical energy and one-loop entropy; and (3) exact bi-invariant Hilbert-Schmidt Ricci curvatures Ric_{SO(N)} = (N-2)/4 g_HS and Ric_{Sp(n)} = (N+2)/4 g_HS yielding volume-uniform LSI and O(1/N^2) factorization with exact SO(N) <-> Sp(-N) duality, verified by 24 true 140-digit certificates and a zero-axiom Lean 4.36.0 kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-4H9P2DKGFK8ZZ9SM v1 [Mathematical Physics] 29 Nov 2026
EXACT ALL-COUPLING SO(N) AND Sp(n) LATTICE YANG–MILLS THEORY:
CENTER-SYMMETRY CONFINEMENT-VS.-BREAKING DICHOTOMY,
EXACT ANDRÉIEF FREE-ENERGY ENCLOSURES, AND BAKRY–ÉMERY
NEGATIVE-DIMENSION DUALITY
LLUÍS ERIKSSON
Abstract. We investigate d-dimensional (d ≥2) Wilson lattice Yang–Mills theory with orthogonal
(SO(N), N ≥3) and compact symplectic (Sp(n) = USp(2n), N = 2n ≥2) gauge groups on
periodic hypercubic tori Td
L. Without invoking polymer or cluster expansions, we establish three
self-contained non-perturbative theorems contrasting center-symmetric versus centerless classical
gauge groups and quantifying large-N SO(N) ↔Sp(−N) duality:
(1) Center-symmetry confinement-vs.-breaking dichotomy: Four-line Ginibre Z2 domination plus
Weighted-Kraft queue closure proves constructive fundamental confinement σG
fund(d, β) ≥
−ln(tanh |β|/ρ4
d) > 0 uniformly across all Sp(n) (n ≥1) and even SO(2m) (m ≥2) when-
ever tanh |β| < ρ4
d (ρ3 = 0.55, ρ4 = 0.39). By contrast, for centerless pure-gauge SO(3), an
End(R3)-valued single-plaquette axial-vector two-gluelump trial state and spectral Jensen’s
inequality prove universal vector string breaking 0 ≤V SO(3)
vec,Ls(d, β; R) ≤8 ln(1/u1(SO(3), β))+
4(8d −19)β < ∞(σSO(3)
vec
= 0) at all β > 0, Ls ≥4, and 2 ≤R ≤Ls −2.
(2) Exact finite Andréief free-energy enclosures: Closed-form finite m×m and n×n Weyl–Andréief
Toeplitz–Hankel Bessel determinants (with zero infinite-series truncation) evaluate c0(G, α)
exactly for SO(2m + 1), SO(2m), and Sp(n), yielding exact 2D free energies and all-coupling
dD axial-gauge Hölder/Gibbs–Bogoliubov enclosures matching both classical energy
(d
2
)
β and
exact one-loop entropy −(d −1) dim G
2
ln β.
(3) Exact Bakry–Émery negative-dimension duality SO(N) ↔Sp(−N): Bi-invariant Hilbert–
Schmidt Ricci curvatures RicSO(N) =
N−2
4
gHS and RicSp(n) =
N+2
4
gHS (N = 2n) yield
the unified curvature floor κG =
N+sG
4
−8(d−1)β
N
(sSO = −2, sSp = +2), volume-uniform
log-Sobolev inequalities, and O(1/N 2) plaquette factorization VarG(Pp) ≤
4
κGN converging
symmetrically from opposite sides to the universal large-N limit 1
4 −8(d−1)γ (half of SU(N)).
Twenty-four 140-digit zero-quadrature mpmath.iv certificates and a standalone zero-import, zero-
axiom Lean 4.36.0 kernel (ClassicalSoSpCerts.lean) verify all 24 numerical bounds.
1. Introduction and Honest Scope
Alongside the special unitary family SU(N), the orthogonal groups SO(N) (N ≥3, dim SO(N) =
N(N−1)
2
) and compact symplectic groups Sp(n) := USp(2n) = {U ∈U(2n) : U T JnU = Jn}
(N = 2n ≥2, dim Sp(n) = n(2n + 1) = N(N+1)
2
, Jn =
0
In
−In 0

) form the remaining classical
simple compact Lie groups of non-Abelian lattice gauge theory [13, 4, 5, 9, 7, 8, 3]. On a periodic
hypercubic torus Td
L (d ≥2, V = Ld, |E| = dV , |P| =
d
2

V ), assign link variables Ue ∈G in
the fundamental N-dimensional matrix representation (N = 2n for Sp(n)). Note that Tr(Up) ∈R
automatically for both SO(N) (real matrices) and Sp(n) (eigenvalues come in conjugate pairs e±iθj),
giving the Wilson action and partition function
SG
W (β; U) := β
N
X
p∈P
Tr(Up),
ZG(Td
L; β) :=
Z
G|E| eSG
W (β;U) dU,
(1)
where dU is normalized product Haar measure on G|E|.
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-4H9P2DKGFK8ZZ9SM/


2
LLUÍS ERIKSSON
Remark 1.1 (Honest Scope and Non-Claims). All results hold at fixed lattice spacing (a = 1)
for d-dimensional Wilson lattice Yang–Mills theory with G ∈{SO(N), Sp(n)}. Theorem 2.1(2)
(pure-gauge SO(3) vector string breaking) and Theorem 3.1 (free-energy enclosures) hold at all
couplings β > 0 (β ≥0 for Theorem 3.1), whereas Theorem 2.1(1) holds in the strong-coupling slab
tanh |β| < ρ4
d and Theorem 4.1 holds in the strong ’t Hooft-coupling regime γ = β/N2 <
1
32(d−1)
(certifying a volume-uniform log-Sobolev inequality and O(1/N2) factorization, not a 4D continuum
limit or continuum mass gap). This paper does not claim any resolution of the Clay Millennium
Yang–Mills Existence and Mass Gap Problem.
2. Center-Symmetry Confinement-vs.-Breaking Dichotomy
For d ≥3 and ρ ∈(0, 1), let Fd(ρ) := ρ
2[(1 + ρ)2d−3 −(1 −ρ)2d−3] be the odd-subset Weighted-
Kraft branching polynomial (F3(0.55) = 0.99900625 ≤1, F4(0.39) = 0.995362843761 ≤1) and
FC,d(ρ) := 1
2[(1 + ρ)2(d−1) −(1 −ρ)2(d−1)]. Define the fundamental lower string tension
σG
fund(d, β) := lim inf
R,T→∞lim inf
L→∞−1
RT ln


 1
N Tr UCR,T

G


 ,
and, for pure-gauge SO(3) via the Osterwalder–Seiler transfer matrix T vec(0,R)
d
≥0 in the static
vector (0, Re1) charge sector Hvec(0,R)
d
on Td−1
Ls
(with vacuum eigenvalue Λ0 > 0), define the static
vector ground-state potential and asymptotic vector string tension
V SO(3)
vec,Ls (d, β; R) := −ln ∥T vec(0,R)
d
∥
Λ0
,
σSO(3)
vec
(d, β) := lim sup
R→∞
lim sup
Ls→∞
V SO(3)
vec,Ls (d, β; R)
R
.
Let c0(SO(3), β) := eβ/3[I0( 2β
3 ) −I1( 2β
3 )] and u1(SO(3), β) := ∂β ln c0(SO(3), β) ∈(0, 1) for β > 0
(verified in Section 3).
Theorem 2.1 (Center-Symmetry Confinement-vs.-Breaking Dichotomy). Fix d ≥3 and β ∈R.
(1) (Universal Z2 confinement for Sp(n) and even SO(2m)) Let G ∈{Sp(n) : n ≥1}∪{SO(2m) :
m ≥2} (so Z(G) = {±IN} ∼= Z2) and let ρd ∈(0, 1) obey Fd(ρd) ≤1. Whenever 0 <
tanh |β| < ρ4
d, every R × T rectangular fundamental Wilson loop on Td
L (1 ≤R, T ≤L −1)
with RT ≤L2/2 obeys uniformly in L and in the rank (n or m),


 1
N Tr UCR,T

G


 ≤FC,d(ρd)2(R+T)
tanh |β|
ρ4
d
RT
=⇒σG
fund(d, β) ≥−ln
tanh |β|
ρ4
d

> 0.
(2)
(2) (Universal all-coupling pure-gauge vector string breaking in centerless SO(3)) For every
β > 0, every spatial side Ls ≥4, and every integer separation 2 ≤R ≤Ls −2,
the static vector ground-state potential and two-gluelump temporal correlator Ggl(R, T) :=
⟨eΨ, (T vec(0,R)
d
/Λ0)T eΨ⟩/∥eΨ∥2
2 (T ≥1) obey
0 ≤V SO(3)
vec,Ls (d, β; R) ≤−lim
T→∞
1
T ln Ggl(R, T) ≤8 ln

1
u1(SO(3), β)

+ 4(8d −19)β < ∞,
σSO(3)
vec
(d, β) = 0.
(3)
Proof. (1) Because −IN ∈Z(G) for every Sp(n) (n ≥1) and every even SO(2m) (m ≥2), sub-
stituting Ue 7→σeUe (σe ∈{±1}) preserves Haar measure on G|E| and maps β
N Tr(Up) 7→σpJp(U)
with |Jp(U)| = | β
N Tr(Up)| ≤|β| and Tr UC 7→σC Tr UC (C := CR,T ).
For fixed U, we prove
|Eσ|U[σC]| ≤⟨σC⟩Z2(|β|) directly via duplicate variables σe = ueve, τe = ue (u, v ∈{±1}|E|, so


ALL-COUPLING SO(N) AND Sp(n) LATTICE YANG–MILLS BOUNDS
3
σp = upvp and τp = up):
Zσ|U ZZ2(|β|)
⟨σC⟩Z2(|β|) ∓Eσ|U[σC]

=
X
v∈{±1}|E|
(1 ∓vC)
X
u∈{±1}|E|
uC exp
 X
p∈P
|β| + Jp(U)vp

up
!
≥0,
because 1∓vC ≥0 for every v, while |β|+Jp(U)vp ≥|β|−|Jp(U)| ≥0 guarantees that every Taylor
term of exp(P
p(|β|+Jp(U)vp)up) has non-negative coeﬀicient, so the inner u-sum is ≥0 by Griﬀiths’
first inequality [6]. Averaging over U (using | 1
N Tr UC| ≤1) yields |⟨1
N Tr UC⟩G| ≤⟨σC⟩Z2(|β|).
Next, set t := tanh |β| ∈(0, ρ4
d) and expand ⟨σC⟩Z2(|β|) = (P
∂S=C t|S|)/(P
∂S0=∅t|S0|) over mod-
2 plaquette subsets S ⊆P. Every S with ∂S = C decomposes uniquely into the union S1 of its edge-
connected components meeting C (which still obeys ∂S1 = C) and a disjoint closed complement
S0 (∂S0 = ∅); dropping disjointness gives P
∂S=C t|S| ≤(P∗
∂S1=C t|S1|) P
∂S0=∅t|S0|, cancelling the
denominator ZZ2 identically (here P∗restricts to plaquette sets with no closed component edge-
disjoint from C). Every such S1 has minimal homological area |S1| ≥min(RT, L2 −RT) = RT
since RT ≤L2/2, so P∗
∂S1=C t|S1| ≤(t/ρ4
d)RT P∗
∂S1=C ρ4|S1|
d
. To bound P∗
∂S1=C ρ4|S1|
d
, split each
plaquette’s weight ρ4
d into four edge-credits of ρd (one per boundary link of p) and explore S1
deterministically via a FIFO queue initialized with the 2(R + T) links of C:
• When popping an interior link e /∈C that was already discovered by m ≥1 previously de-
cided plaquettes of S1, e carries credit ρm
d and must choose k plaquettes among its remaining
r ≤2(d−1)−m undecided incident plaquettes with k ≡m (mod 2) (paying ρk
d at e and cred-
iting ρd to each of the 3 other links of every chosen plaquette). If m ≥1 is odd (r ≤2d−3),
the local branching factor is at most ρd
P
k odd
2d−3
k

ρk
d = Fd(ρd) ≤1; if m ≥2 is even
(r ≤2d−4), it is at most ρ2
d
P
k even
2d−4
k

ρk
d = ρ2
d
2 [(1+ρd)2d−4+(1−ρd)2d−4] < Fd(ρd) ≤1,
since (1 + ρ)2d−3 −(1 −ρ)2d−3 = [(1 + ρ)2d−4 −(1 −ρ)2d−4] + ρ[(1 + ρ)2d−4 + (1 −ρ)2d−4] >
ρ[(1 + ρ)2d−4 + (1 −ρ)2d−4] for all ρ ∈(0, 1).
• When popping an initial boundary link e ∈C (m ≥0 prior plaquettes, requiring k ≡
m + 1 (mod 2) among r ≤2(d −1) −m undecided plaquettes), the factor is at most
P
k odd
2(d−1)
k

ρk
d = FC,d(ρd) for m even, and at most ρd
P
k even
2d−3
k

ρk
d = ρd
2 [(1+ρd)2d−3+
(1 −ρd)2d−3] < FC,d(ρd) for m ≥1 odd.
Because every step is deterministic and injective into the set of queue histories (exhausting S1
since every component meets C), induction on queue length yields P∗
∂S1=C ρ4|S1|
d
≤FC,d(ρd)2(R+T),
establishing (2). Taking lim infL→∞prior to R, T →∞gives the unconditional string-tension lower
bound.
(2) Fix temporal gauge Ox,d = I3 on Td−1
Ls ×Z. By Osterwalder–Seiler reflection positivity [11, 12],
the transfer matrix eTd = V1/2KV1/2 is positive semi-definite on L2(SO(3)Es) (since e
β
3 Tr(O(O′)T ) =
P∞
k=0
(β/3)k
k!
χvec(O(O′)T )k has strictly positive character coeﬀicients for all β > 0) with unique
strictly positive normalized ground state ΩLs > 0 (eTdΩLs = Λ0ΩLs).
For any Ψ ∈Hvec(0,R)
d
,
pointwise positivity of the scalar kernel V1/2KV1/2 yields the diamagnetic bound |⟨Ψ, eTdΨ⟩| ≤
⟨|Ψ|, eTd|Ψ|⟩≤Λ0∥Ψ∥2
2, whence ∥T vec(0,R)
d
∥≤Λ0 and V SO(3)
vec,Ls ≥0.
For the upper bound, since Ls ≥4 and 2 ≤R ≤Ls −2, the two elementary spatial plaquettes
p(0) := (0, e1, e2) and p(R) := (Re1, e1, e2) have completely disjoint link sets; let E0 := ∂p(0) ∪∂p(R)
(|E0| = 8). Each spatial link in Td−1
Ls
belongs to 2(d −2) spatial plaquettes, so each plaquette p(0)
or p(R) touches 1+4(2(d−2)−1) = 8d−19 spatial plaquettes; thus at most Nplaq(d) := 2(8d−19)
spatial plaquettes share a link with E0. Removing them defines V\E0 > 0 obeying e−Nplaq(d)β ≤
V\E0/V ≤e+Nplaq(d)β (in fact V\E0/V ≤e+Nplaq(d)β/3 since Tr(Op) ∈[−1, 3] on SO(3), so the


4
LLUÍS ERIKSSON
stated bound 4(8d −19)β below is valid and conservative). For O ∈SO(3), define the axial vector
va(O) := 1
2
P3
i,j=1 εaijOij (a ∈{1, 2, 3}), which transforms covariantly as v(gOgT ) = gv(O) for all
g ∈SO(3) and obeys |v(O)|2 = sin2 θ(O) with
R
SO(3) |v(O)|2 dO = 1
π
R π
0 (1 −cos θ) sin2 θ dθ = 1
2.
Letting bΩ(O\E0) := (
R
SO(3)8 ΩLs(O)2 dOE0)1/2 > 0, define the End(R3)-valued two-gluelump trial
state eΨ = (eΨab)3
a,b=1 ∈Hvec(0,R)
d
(transforming as g0 eΨgT
Re1 with Hilbert–Schmidt inner product
⟨Φ, Ψ⟩= P3
a,b=1⟨Φab, Ψab⟩L2):
eΨab(O) :=
V\E0
V
1/2
va(Op(0)) vb(Op(R)) bΩ(O\E0).
Integrating over OE0 gives ∥eΨ∥2
2 ≤1
4e+Nplaq(d)β. Because va(O1O2OT
3 OT
4 ) is multilinear of degree 1
in each of the 4 links of a plaquette, and by SO(3) Schur’s lemma each single-link heat-kernel
integral satisfies
R
SO(3)(O′
k)rse
β
3 Tr(Ok(O′
k)T ) dO′
k = u1(SO(3), β)c0(SO(3), β)(Ok)rs, integrating over
the 8 links O′
E0 and OE0 cancels V1/2 against (V\E0/V)1/2 and yields the exact overlap

eΨ, T vec(0,R)
d
eΨ

= 1
4 u1(SO(3), β)8 c0(SO(3), β)8 I\E0,
where I\E0 > 0 is the marginalized kernel expectation without the 8 temporal links on E0.
Conversely, bounding V1/2 ≤e
1
2 Nplaq(d)βV1/2
\E0 on both slices in Λ0 = ⟨ΩLs, eTdΩLs⟩and apply-
ing Cauchy–Schwarz over OE0 gives Λ0 ≤e+Nplaq(d)βc0(SO(3), β)8I\E0. Cancelling 1
4c8
0I\E0 > 0
yields the Rayleigh quotient bound ⟨eΨ, (T vec(0,R)
d
/Λ0)eΨ⟩/∥eΨ∥2
2 ≥e−2Nplaq(d)βu1(SO(3), β)8. Ap-
plying Jensen’s inequality to the spectral probability measure of the positive self-adjoint operator
T vec(0,R)
d
/Λ0 ≥0 for eΨ yields Ggl(R, T) ≥(e−4(8d−19)βu1(SO(3), β)8)T for every T ≥1, establish-
ing (3). (More generally, for every centerless odd orthogonal group SO(2m + 1) (m ≥1), the local
Pfaﬀian gluelump v(m)
a
(Op) :=
1
2mm!εai1j1···imjm(Op)i1j1 · · · (Op)imjm transforms covariantly in the
vector representation and screens static vector sources at all β > 0, while m = 1 (SO(3)) is linear
per link and yields the closed-form factor u8
1.)
□
3. Exact Finite Andréief Free-Energy Enclosures
Let fG,L(d, β) := V −1 ln ZG(Td
L; β) be the finite-volume per-site free energy and write fG(d, β) for
any subsequential thermodynamic limit as L →∞(all inequalities below hold for both lim infL→∞
and lim supL→∞). Define the single-link integral c0(G, α) :=
R
G e
α
N Tr(U) dU (with c0(G, 0) = 1) and
u1(G, α) := ∂α ln c0(G, α) ∈[0, 1).
Theorem 3.1 (Closed-Form Finite Andréief Integrals and All-Coupling Enclosures).
(1) For every α ≥0, the single-link integral c0(G, α) evaluates as a finite Toeplitz–Hankel Bessel
determinant (with zero infinite-series truncation):
c0
SO(2m + 1), α

= e
α
2m+1 det
h
I|j−k|(x) −Ij+k−1(x)
im
j,k=1,
x =
2α
2m + 1,
c0
SO(2m), α

= det
h
εj
I|j−k|(x) + Ij+k−2(x)
im
j,k=1,
x = α
m,
ε1 = 1
2, εj≥2 = 1,
c0
Sp(n), α

= det
h
I|j−k|(x) −Ij+k(x)
in
j,k=1,
x = α
n.
(4)
(2) For every G ∈{SO(N) : N ≥3} ∪{Sp(n) : n ≥1} and every β ≥0:
in d = 2,
fG(2, β) = ln c0(G, β) is exact; for d ≥3,
flo
G (d, β) ≤fG(d, β) ≤fhi
G (d, β),
(5)


ALL-COUPLING SO(N) AND Sp(n) LATTICE YANG–MILLS BOUNDS
5
where
fhi
G (d, β) := (d −1) ln c0

G, d
2β

,
flo
G (d, β) := sup
α≥0

(d −1)β u1(G, α)2 +
d −1
2

β u1(G, α)4 + (d −1)

ln c0(G, α) −αu1(G, α)

,
(6)
matching both the classical energy
d
2

β and the exact one-loop entropy −(d −1) dim G
2
ln β
as β →∞.
Proof. (1) By Weyl’s integration formula on [0, π]r (r = m or n) and the trigonometric Vandermonde
identities
det

sin
(j −1
2)θk

=
Y
k
sin(θk/2)
Y
j<k
(2 cos θj −2 cos θk),
det

cos
(j −1)θk

= 21−m Y
j<k
(2 cos θj −2 cos θk),
det

sin(jθk)

=
Y
k
sin θk
Y
j<k
(2 cos θj −2 cos θk),
Andréief’s identity converts each Weyl integral into an r × r determinant of single-angle inte-
grals 2
π
R π
0 sin(jθ) sin(kθ)ex cos θ dθ = I|j−k|(x) −Ij+k(x), 2
π
R π
0 sin((j −1
2)θ) sin((k −1
2)θ)ex cos θ dθ =
I|j−k|(x)−Ij+k−1(x), and 2
π
R π
0 cos((j−1)θ) cos((k−1)θ)ex cos θ dθ = I|j−k|(x)+Ij+k−2(x) (absorbing
ε1 = 1
2 into row 1 for SO(2m)), proving (4) (cf. [4]).
(2) In d = 2, fixing a maximal spanning tree on T2
L leaves V −1 independent plaquettes plus 2
Polyakov loops determining the V -th plaquette (| β
N Tr Up0| ≤β), yielding |fG,L(2, β)−ln c0(G, β)| =
O(1/L2). For d ≥3, decomposing SG
W (β) = 1
d
Pd
µ=1( d
2S(µ)), applying d-way Hölder’s inequality,
fixing axial gauge Ux,1 = IN on L−1 slices, and bounding the (d−1)Ld−1 L-th-slice boundary pla-
quettes by e
d(d−1)
2
βLd−1 yields fG,L(d, β) ≤fhi
G (d, β)+O(1/L). For flo
G , use the i.i.d. single-link trial
density dρα(U) = c0(G, α)−1e
α
N Tr(U) dU on the (d −1)V transverse links in axial gauge (leaving
the Ld−1 L-th-slice axial links at Haar measure, an O(1/L) shift). Because dρα is conjugation-
invariant and the fundamental representation of SO(N) (N ≥3) and Sp(n) (n ≥1) is irre-
ducible over C, Schur’s lemma gives Eρα[U] = u1(G, α)IN, whence Eρα[ 1
N Tr(U1U −1
2 )] = u2
1 and
Eρα[ 1
N Tr(U1U2U −1
3 U −1
4 )] = u4
1. Passing to lim inf / lim supL→∞establishes (5)–(6).
□
4. Bakry–Émery Negative-Dimension Duality SO(N) ↔Sp(−N)
Equip G|E| with the product bi-invariant Hilbert–Schmidt metric ⟨A, B⟩HS = Re Tr(A†B).
Theorem 4.1 (Exact Classical-Group Ricci Curvature, Volume-Uniform LSI, and Negative-Di-
mension Duality). Fix d ≥2, L ≥2, β ≥0, and G ∈{SO(N) : N ≥3} ∪{Sp(n) : N = 2n ≥2}.
Set the group-duality sign sG := −2 for G = SO(N) and sG := +2 for G = Sp(n).
(1) The bi-invariant Hilbert–Schmidt Ricci curvature of G is exact and exhibits SO(N) ↔
Sp(−N) duality:
RicSO(N) = N −2
4
gHS
(N ≥3),
RicSp(n) = 2n + 2
4
gHS = N + 2
4
gHS
(N = 2n ≥2).
(7)
(2) Every geodesic Ue(t) = etXeUe (X ∈g|E|) satisfies | Hess(−SG
W )(X, X)| ≤8(d−1)β
N
∥X∥2
HS.
Whenever
κG(d, N, β) := N + sG
4
−8(d −1)β
N
> 0,
(8)


6
LLUÍS ERIKSSON
Ric + Hess(−SG
W ) ≥κG gHS > 0 uniformly in L ≥2, certifying a volume-uniform log-Sobolev
inequality with constant ρLS = κG [1, 2], Poincaré spectral gap λ1 ≥κG, and non-asymptotic
O(1/N2) plaquette factorization (Pp(U) := 1
N Tr(Up)):
VarG(Pp) ≤
4
κG N =
4
 1
4 + sG
4N −8(d −1)γ

N2
(γ := β/N2).
(9)
In particular, for every fixed ’t Hooft coupling γ <
1
32(d−1) (exact half of SU(N)’s threshold
1
16(d−1)), κSp(N/2)/N > κSO(N)/N > 0 at every matched even N >
2
1−32(d−1)γ , and both
converge symmetrically as N →∞to the identical universal limit 1
4 −8(d −1)γ.
Proof. (1) By Milnor’s formula for compact bi-invariant Lie groups [10], RicG(X, X) = −1
4 Trg(ad2
X).
Since SO(N) (N ≥3, N̸ = 4; for SO(4) ∼= (SU(2) × SU(2))/Z2, both factors share the same Killing
constant) and Sp(n) are simple (or equiscalar semisimple), RicG is a scalar multiple of gHS deter-
mined by evaluating on one vector:
• G = SO(N): Take X = E12 −E21 ∈so(N) (∥X∥2
HS = 2).
On the orthonormal basis
{ 1
√
2(Eab −Eba)}a<b, ad2
X acts as −1 on the 2(N −2) basis vectors with one index in {1, 2}
and one in {3, . . . , N}, and as 0 elsewhere. Hence RicSO(N)(X, X) = 2(N−2)
4
= N−2
4 ∥X∥2
HS.
• G = Sp(n) (N = 2n): Take X = diag(i, 0, . . . , 0, −i, 0, . . . , 0) ∈sp(n) (∥X∥2
HS = 2). The
positive roots of Cn pairing non-trivially with X are 2e1 (2 real root dimensions, ad2
X = −4,
trace −8) and e1±ej (2 ≤j ≤n: 4(n−1) real root dimensions, ad2
X = −1, trace −4(n−1)).
Hence RicSp(n)(X, X) = 8+4(n−1)
4
= (n + 1) = 2n+2
4
∥X∥2
HS.
(2) For any plaquette p = (e1, e2, e3, e4) and geodesic Ue(t) = etXeUe, expanding d2
dt2 Tr(Up(t))|t=0
yields 4 diagonal terms Tr( e
X2
ejUp) (conjugated and signed by intermediate links, with | Tr( e
X2
ejUp)|
≤∥e
Xej∥2
HS = ∥Xej∥2
HS) and 6 cross pairs 2 Tr( e
Xej e
XekUp) (| · | ≤2∥Xej∥HS∥Xek∥HS ≤∥Xej∥2
HS +
∥Xek∥2
HS), summing to ≤4 P4
j=1 ∥Xej∥2
HS. Since every link lies in 2(d−1) plaquettes, | Hess(−SG
W )(X, X)|
≤8(d−1)β
N
∥X∥2
HS. Similarly, for Pp(U) = 1
N Tr(Up), the link-wise gradient ∇ejPp ∈g is the orthogo-
nal projection of −1
N U rot
p
onto g, obeying ∥∇ejPp∥2
HS ≤
1
N2 ∥Up∥2
HS = 1
N , so |∇Pp|2
HS ≤4
N . Applying
Bakry–Émery Poincaré gives VarG(Pp) ≤κ−1
G E|∇Pp|2
HS ≤
4
κGN .
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 certified benchmarks from certify_so_sp_bounds.py at
true 140-digit mpmath.iv precision (mp.mp.dps = mp.iv.dps = 140) with zero black-box special
functions and zero quadrature (Bessel Maclaurin series + geometric tails; exact finite Andréief
determinants; direct outward flooring/ceiling at scale 1012, displayed to 6 outward-rounded decimal
places; exact non-dyadic rationals such as 3/4 = 0.75 in Table 3 Row 3 conservatively round by
1 ulp at 10−12 to 0.749999 under interval enclosure).


ALL-COUPLING SO(N) AND Sp(n) LATTICE YANG–MILLS BOUNDS
7
Table 1. Eight 140-digit center-symmetry dichotomy certificates (Theorem 2.1):
constructive Z2 fundamental string-tension lower bounds σlo
fund > 0 holding uni-
formly for all Sp(n) (n ≥1) and even SO(2m) (m ≥2), contrasted at the
same couplings with exact single-link expectation u1(SO(3), β) and universal pure-
gauge SO(3) vector string-breaking ceilings V ub
vec = 8 ln(1/u1) + 4(8d −19)β < ∞
(σSO(3)
vec
= 0, valid for all Ls ≥4, 2 ≤R ≤Ls −2). Lower bounds round downward;
upper bounds upward.
d
β
ρd
σlo
fund (Sp(n), SO(2m))
u1(SO(3), β)lo
V ub
vec (SO(3))
3
0.02
0.55
1.520808
0.002229
49.247359
3
0.05
0.55
0.605217
0.005601
42.477271
3
0.08
0.55
0.136510
0.009007
39.277690
3
1/12
0.55
0.095869
0.009387
39.013399
4
0.005
0.39
1.531891
0.000556
60.217672
4
0.01
0.39
0.838769
0.001112
54.925836
4
1/60
0.39
0.328002
0.001856
51.177029
4
0.02
0.39
0.145722
0.002229
49.887359
Table 2. Eight 140-digit exact finite-Andréief 2D free energies and all-coupling 4D
per-site free-energy enclosures flo
G ≤fG(d, β) ≤fhi
G (Theorem 3.1) across SO(N)
and Sp(n). In d = 2 (Rows 1–4), fG(2, β) = ln c0(G, β) is exact (gap 10−6 from
outward display rounding); in d = 4 (Rows 5–8), lower bounds use the tabulated
axial-gauge Gibbs–Bogoliubov witnesses α. Lower bounds round downward; upper
bounds and gaps upward.
d
G
N
dim G
β
Witness α
f lo
G (LB)
f hi
G (UB)
Gap
2
SO(3)
3
3
6
6.0000
2.433376
2.433377
0.000001
2
SO(4)
4
6
8
8.0000
2.284645
2.284646
0.000001
2
Sp(2)
4
10
8
8.0000
1.945166
1.945167
0.000001
2
Sp(3)
6
21
12
12.0000
1.995760
1.995761
0.000001
4
SO(4)
4
6
8
40.0294
14.748513
24.100240
9.351726
4
SO(5)
5
10
12
58.5188
18.872568
34.235933
15.363365
4
Sp(2)
4
10
16
83.3104
42.871443
58.180929
15.309486
4
Sp(3)
6
21
32
165.1721
80.796838
112.908489
32.111650
Table 3. Eight 140-digit 4D Bakry–Émery curvature and O(1/N2) plaquette-
factorization
certificates
(Theorem
4.1)
across
matched-dimension
pairs
(SO(N), Sp(N/2)) at fixed ’t Hooft coupling γ = β/N2 = 1/192, exhibiting
exact negative-dimension duality κG/N = 1
8 + sG
4N (sSO = −2, sSp = +2). Curva-
tures round downward; variance ceilings upward.
G
N
sG
β
κlo
G (LSI LB)
κlo
G/N
Varub
G (Pp)
SO(6)
6
−2
3/16
0.250000
0.041666
2.666667
Sp(3)
6
+2
3/16
1.250000
0.208333
0.533334
SO(10)
10
−2
25/48
0.749999
0.074999
0.533334
Sp(5)
10
+2
25/48
1.749999
0.174999
0.228572
SO(20)
20
−2
25/12
1.999999
0.099999
0.100001
Sp(10)
20
+2
25/12
2.999999
0.149999
0.066667
SO(40)
40
−2
25/3
4.499999
0.112499
0.022223
Sp(20)
40
+2
25/3
5.499999
0.137499
0.018182


8
LLUÍS ERIKSSON
(a) Z2 Confinement (Sp(n), SO(2m))
0
0.5
1.0
1.5
0
0.02
0.04
0.06
0.08
3D (ρ3 = 0.55)
4D (ρ4 = 0.39)
Gauge coupling β
Tension LB σlo
fund
(b) 4D Duality κG/N →0.125
0.05
0.10
0.15
0.20
limit 1/8
6 10
20
30
40
Sp(N/2) (s = +2)
SO(N) (s = −2)
Matrix dimension N
Normalized κG/N
Figure 1. Certified 140-digit non-perturbative bounds for SO(N) and Sp(n) lattice
Yang–Mills theory (Tables 1 and 3). (a) Constructive Z2 fundamental string-tension
lower bounds σlo
fund > 0 valid uniformly across all Sp(n) and even SO(2m), contrast-
ing with universal vector string breaking σSO(3)
vec
= 0 (Theorem 2.1). (b) Symmetric
negative-dimension duality convergence κSp(N/2)/N = 1
8+ 1
2N vs. κSO(N)/N = 1
8−1
2N
to the universal large-N limit 0.125 in 4D at γ = 1/192 (Theorem 4.1).


ALL-COUPLING SO(N) AND Sp(n) LATTICE YANG–MILLS BOUNDS
9
Remark 5.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone zero-
import Lean 4.36.0 kernel ClassicalSoSpCerts.lean (src/lean/) compiles cleanly under lean
-DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound, or
Classical.choice), mechanically verifying the Weighted-Kraft thresholds, gluelump spatial-
plaquette counts, Lie-algebra dimensions, and all 24 1012-scaled outward integer inequalities
(while the continuous Haar-measure, Andréief, transfer-matrix, and Riemannian Ricci deriva-
tions are proved analytically in Sections 2–4): classical_kraft_and_combinatorics_verified,
table1_center_dichotomy_certified,
table2_andreief_free_energy_certified,
table3_
bakry_emery_duality_certified, and all_24_classical_so_sp_benchmarks_certified. Di-
rect Lie-algebra Ricci curvature checks (SO(3..6), Sp(1..4)), Haar Monte Carlo Andréief cross-
checks, 80-digit verification, and JSON/Lean/LATEX parity pass in tests/test_so_sp_bounds.py
(4/4 pytest).
6. Conclusion
We have established three self-contained, cluster-expansion-free non-perturbative theorems for
d-dimensional SO(N) and Sp(n) lattice Yang–Mills theory: a sharp center-symmetry dichotomy
contrasting constructive Z2 fundamental confinement for all Sp(n) and even SO(2m) with all-
coupling pure-gauge vector string breaking in centerless SO(3), exact finite Andréief Toeplitz–
Hankel Bessel determinants yielding exact 2D free energies and all-coupling dD enclosures matching
exact one-loop entropy, and exact Bakry–Émery Ricci curvature manifesting SO(N) ↔Sp(−N)
negative-dimension duality in volume-uniform LSI and O(1/N2) large-N factorization. Natural
next directions include coupling dynamical fundamental fermions to Sp(n) (composite-Higgs lattice
models) and extending local Pfaﬀian gluelump bounds quantitatively to exceptional centerless G2
and higher odd SO(2m + 1) gauge groups.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of markov diffusion operators, Springer,
2014.
3. Ed Bennett, Deog Ki Hong, Jong-Wan Lee, C.-J. David Lin, Biagio Lucini, Maurizio Piai, and Davide Vadacchino,
Sp(4) gauge theory on the lattice: towards SU(4)/Sp(4) composite Higgs (and beyond), Journal of High Energy
Physics 2018 (2018), no. 3, 185.
4. Richard C. Brower, Paolo Rossi, and Chung-I Tan, The external field problem for QCD, Nuclear Physics B 190
(1981), no. 4, 699–718.
5. Giovanni M. Cicuta, Topological expansion for SO(N) and Sp(2n) gauge theories, Lettere al Nuovo Cimento 35
(1982), no. 3, 87–92.
6. Jean Ginibre, General formulation of Griﬀiths’ inequalities, Communications in Mathematical Physics 16 (1970),
no. 4, 310–328.
7. Kieran Holland, Peter Minkowski, Michele Pepe, and Uwe-Jens Wiese, Exceptional confinement in G(2) gauge
theory, Nuclear Physics B 668 (2003), no. 1–2, 207–236.
8. Kieran Holland, Michele Pepe, and Uwe-Jens Wiese, The deconfinement phase transition of Sp(2) and Sp(3)
Yang–Mills theories in 2 + 1 and 3 + 1 dimensions, Nuclear Physics B 694 (2004), no. 1–2, 35–58.
9. Claud Lovelace, Universality at large N, Nuclear Physics B 201 (1982), no. 2, 333–340.
10. John Milnor, Curvatures of left invariant metrics on Lie groups, Advances in Mathematics 21 (1976), no. 3,
293–329.
11. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
12. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer, 1982.
13. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-4H9P2DKGFK8ZZ9SM/
