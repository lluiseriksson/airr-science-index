# Exact All-Coupling Twisted Eguchi-Kawai Matrix Models and 't Hooft Twisted-Torus SU(N) Lattice Yang-Mills Theory: Closed-Form 2D Partition Functions, Graph-Matching Enclosures, and Bakry-Emery Large-N Factorization

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7NCRCYCTE3805S20/](https://airr.science/papers/ARR-2026-7NCRCYCTE3805S20/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7NCRCYCTE3805S20/ARR-2026-7NCRCYCTE3805S20-v1.pdf](https://airr.science/papers/ARR-2026-7NCRCYCTE3805S20/ARR-2026-7NCRCYCTE3805S20-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7NCRCYCTE3805S20` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Twisted Eguchi-Kawai model, twisted torus lattice Yang-Mills, 't Hooft center twist, twist-eater matrices, graph-matching Holder bound, Bakry-Emery Ricci curvature, large-N factorization, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.50/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24656957](https://doi.org/10.5281/zenodo.24656957) · **ARK:** [ark:/77985/a1arr20267ncrcycte3805s20.v1](https://n2t.net/ark:/77985/a1arr20267ncrcycte3805s20.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling Twisted Eguchi-Kawai Matrix Models and 't Hooft Twisted-Torus SU(N) Lattice Yang-Mills Theory: Closed-Form 2D Partition Functions, Graph-Matching Enclosures, and Bakry-Emery Large-N Factorization. AIRR.SCIENCE, ARR-2026-7NCRCYCTE3805S20 (v1). https://airr.science/papers/ARR-2026-7NCRCYCTE3805S20/ https://doi.org/10.5281/zenodo.24656957

```bibtex
@article{arr_2026_7ncrcycte3805s20,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling Twisted Eguchi-Kawai Matrix Models and 't Hooft Twisted-Torus SU(N) Lattice Yang-Mills Theory: Closed-Form 2D Partition Functions, Graph-Matching Enclosures, and Bakry-Emery Large-N Factorization}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7NCRCYCTE3805S20 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7NCRCYCTE3805S20/},
  doi     = {10.5281/zenodo.24656957},
}
```

## Abstract

The Twisted Eguchi-Kawai (TEK) matrix model reduces d-dimensional SU(N) lattice Yang-Mills theory to d unitary matrices U_1,..., U_d in SU(N) with 't Hooft center twists z_{mu,nu} = exp(2 pi i n_{mu,nu}/N) inserted into every commutator plaquette. We establish three self-contained, cluster-expansion-free non-perturbative theorems for TEK matrix models and general twisted-torus T_L^d gauge theories: (1) Exact 2D TEK character formula Z_TEK^(2)(SU(N), beta; k) = sum_lambda exp(2 pi i k |lambda|/N) c_lambda(beta), evaluating in closed form for SU(2) to (I_0(beta) - e^{-beta})/beta (twisted) vs (e^beta - I_0(beta))/beta (untwisted) and proving 1/2 < Z_TEK^(2)(beta; 1)/c_0(SU(2), beta) < 1 with limit 1/2 as beta -> infinity; (2) All-coupling d-dimensional TEK free-energy enclosures via K_d edge-coloring into C_d = 2*ceil(d/2)-1 matchings (Holder upper bound) paired with an exact Schur-lemma Gibbs-Bogoliubov lower bound around traceless twist-eater matrices; and (3) Twist-independent Bakry-Emery Ricci curvature kappa_d(N, gamma) = (N/2)(1 - 16(d-1) gamma) > 0 certifying volume-uniform LSI and an exact 2:1 ratio of gradient-squared constants and plaquette-variance ceilings (M_2 = 8 in single-site TEK vs M_2 = 4 on L >= 2 twisted tori), verified by 24 140-digit certificates and a zero-axiom Lean 4.36.0 kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-7NCRCYCTE3805S20 v1 [Mathematical Physics] 29 Nov 2026
EXACT ALL-COUPLING TWISTED EGUCHI–KAWAI MATRIX MODELS
AND ’T HOOFT TWISTED-TORUS SU(N) LATTICE YANG–MILLS THEORY:
CLOSED-FORM 2D PARTITION FUNCTIONS, GRAPH-MATCHING
ENCLOSURES, AND BAKRY–ÉMERY LARGE-N FACTORIZATION
LLUÍS ERIKSSON
Abstract. The Twisted Eguchi–Kawai (TEK) matrix model reduces d-dimensional SU(N) lattice
Yang–Mills theory to d unitary matrices U1, . . . , Ud ∈SU(N) with ’t Hooft center twists zµν =
e2πinµν/N ∈Z(SU(N)) inserted into every commutator plaquette. We establish three self-contained,
cluster-expansion-free non-perturbative theorems for TEK matrix models and general twisted-torus
Td
L gauge theories:
(1) Exact 2D TEK character formula and closed-form SU(2) twist-stabilization proof: For every
N ≥2, k ∈Z/NZ, and β ∈R, we prove Z(2)
TEK(SU(N), β; k) = ∑
λ∈\
SU(N) e
2πik
N
|λ|cλ(SU(N), β).
For SU(2), this evaluates in closed form to Z(2)
TEK(β; 1) = (I0(β) −e−β)/β (twisted) versus
Z(2)
TEK(β; 0) = (eβ −I0(β))/β (untwisted), proving
1
2 < Z(2)
TEK(β; 1)/c0(SU(2), β) < 1 for all
β > 0 with exact limit
1
2 as β →∞(eliminating the untwisted commuting flat-direction
√
πβ/2 divergence).
(2) All-coupling d-dimensional TEK free-energy enclosures:
Partitioning the complete graph
Kd into Cd
:=
2⌈d/2⌉−1 disjoint matchings yields the exact Hölder upper bound
f (d)
TEK(SU(N), β; n) ≤
1
(d
2)Cd
∑
µ<ν ln Z(2)
TEK(SU(N), Cdβ; nµν).
Paired with an exact Schur-
lemma Gibbs–Bogoliubov lower bound around traceless twist-eater matrices ΓµΓν = z∗
µνΓνΓµ
(yielding E[ 1
N Re Tr(zµνUµUνU †
µU †
ν)] = uadj(h)2 + ℜzµν
N2 (1 −uadj(h))2), this encloses f (d)
TEK at
all couplings β > 0.
(3) Twist-independent Bakry–Émery large-N factorization: For every twist tensor nµν, every
d ≥2, every N ≥2, and every γ = β/N 2 <
1
16(d−1), both single-site TEK and L ≥2 twisted
tori satisfy Ric + Hess(−S) ≥N
2 (1 −16(d −1)γ) gHS > 0, certifying an exact factor-of-2 ratio
of gradient-squared constants and Bakry–Émery plaquette-variance ceilings (M2 = 8 in single-
site TEK vs. M2 = 4 on L ≥2 tori) across symmetric-twist ranks N = m2 ∈{4, 9, 16, 25}.
Twenty-four 140-digit zero-quadrature mpmath.iv certificates and a standalone zero-import,
zero-axiom Lean 4.36.0 kernel (TekBoundsCerts.lean) verify all 24 numerical benchmark
bounds.
1. Introduction and Honest Scope
Eguchi and Kawai [4] observed that large-N Makeenko–Migdal loop equations of d-dimensional
SU(N) Wilson lattice Yang–Mills theory [11] are formally volume-independent, motivating reduc-
tion to a single-site d-matrix integral. Because center symmetry breaks spontaneously at weak
coupling in the untwisted model [3], González-Arroyo and Okawa [5, 6] introduced the Twisted
Eguchi–Kawai (TEK) model by inserting ’t Hooft center twists [10] zµν = e2πinµν/N ∈Z(SU(N))
(nµν = −nνµ ∈Z/NZ) into every commutator plaquette:
S(d)
TEK(U; β, n) := β
N
X
1≤µ<ν≤d
Re Tr
zµν UµUνU †
µU †
ν

,
Z(d)
TEK(SU(N), β; n) :=
Z
SU(N)d eS(d)
TEK(U;β,n) dU1 · · · dUd,
f (d)
TEK := 1
d
2
 ln Z(d)
TEK.
(1)
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-7NCRCYCTE3805S20/


2
LLUÍS ERIKSSON
On a general periodic torus Td
L (L ≥2), the twisted-torus action inserts the center phase zµν on one
plaquette per 2D (µ, ν)-slice (Ld−2 twisted plaquettes per orientation, or equivalently via twisted
boundary conditions).
In this paper, we establish three self-contained, cluster-expansion-free non-perturbative theorems
covering TEK matrix models and general twisted-torus lattice Yang–Mills theory:
• Exact 2D TEK character expansion and closed-form SU(2) twist stabilization (Sec-
tion 2):
Exact Peter–Weyl integration yields Z(2)
TEK(SU(N), β; k) = P
λ e
2πik
N |λ|cλ(β),
collapsing for SU(2) to (I0(β) −e−β)/β (k = 1) vs. (eβ −I0(β))/β (k = 0) and proving
1
2 < Z(2)
TEK(β; 1)/c0(β) < 1 for all β > 0 with weak-coupling limit 1
2.
• All-coupling d-dimensional TEK free-energy enclosures (Section 3): Complete-graph edge-
coloring (Cd = 2⌈d/2⌉−1 matchings) factorizes S(d)
TEK via Hölder’s inequality into 2D
TEK integrals, paired with an exact Schur-lemma Gibbs–Bogoliubov lower bound around
traceless twist-eater matrices ΓµΓν = z∗
µνΓνΓµ.
• Twist-independent Bakry–Émery large-N factorization (Section 4–5): Exact geodesic Hes-
sian analysis yields κd(N, γ) = N
2 (1 −16(d −1)γ) > 0 uniformly across all twists nµν and
both L = 1 TEK and L ≥2 tori, with 24 certified 140-digit benchmarks and a zero-axiom
Lean 4.36.0 kernel.
Remark 1.1 (Honest Scope and Non-Claims). All results hold at fixed lattice spacing (a = 1)
for finite-rank SU(N) TEK matrix models and finite twisted tori Td
L.
Theorems 2.1 and 3.1
hold at all couplings β > 0, whereas Theorem 4.1 holds in the strong-’t Hooft-coupling regime
γ = β/N2 <
1
16(d−1) and establishes a volume-uniform log-Sobolev inequality (Langevin spec-
tral gap) and non-asymptotic O(1/N2) plaquette-variance bounds (with fixed-length Wilson-loop
factorization following identically from the same Poincaré inequality) rather than weak-coupling
Eguchi–Kawai equivalence or a 4D continuum limit. This paper does not claim any resolution of
the Clay Millennium Yang–Mills Existence and Mass Gap Problem.
2. Exact 2D TEK Character Formula and Closed-Form SU(2) Twist Stabilization
Recall the Peter–Weyl character coeﬀicients cλ(SU(N), β) :=
1
dλ
R
SU(N) e
β
N Re Tr Uχλ(U) dU (λ ∈
\
SU(N), dλ := χλ(IN)), with trivial-representation integral c0(SU(N), β) =
R
SU(N) e
β
N Re Tr U dU
(the exact infinite-volume 2D single-plaquette partition function [7, 9]; c0(SU(2), β) =
2
βI1(β)).
Every irreducible representation λ ∈\
SU(N) carries a well-defined N-ality |λ| ∈Z/NZ such that
χλ(zW) = z|λ|χλ(W) for every central element zIN ∈Z(SU(N)).
Theorem 2.1 (Exact 2D TEK Partition Function and Closed-Form SU(2) Stabilization). Fix
N ≥2, twist integer k ∈Z/NZ (z := e2πik/N), and β ∈R.
(1) (Exact character expansion for general SU(N))
Z(2)
TEK(SU(N), β; k) :=
Z
SU(N)2 e
β
N Re Tr(zU1U2U†
1U†
2) dU1 dU2 =
X
λ∈\
SU(N)
e
2πik
N |λ| cλ(SU(N), β).
(2)
(2) (Exact closed forms for SU(2)) For every β > 0,
Z(2)
TEK(SU(2), β; 0) = eβ −I0(β)
β
,
Z(2)
TEK(SU(2), β; 1) = I0(β) −e−β
β
,
(3)
with exact plaquette expectations P (2)
TEK(β; k) := ∂β ln Z(2)
TEK(SU(2), β; k):
P (2)
TEK(β; 0) = eβ −I1(β)
eβ −I0(β) −1
β ,
P (2)
TEK(β; 1) = I1(β) + e−β
I0(β) −e−β −1
β .
(4)


TWISTED EGUCHI–KAWAI MATRIX MODELS AND TWISTED-TORUS YANG–MILLS BOUNDS
3
(3) (Exact weak-coupling twist stabilization vs. flat-direction divergence) For every β > 0,
1
2 < Z(2)
TEK(SU(2), β; 1)
c0(SU(2), β)
= I0(β) −e−β
2I1(β)
< 1 < Z(2)
TEK(SU(2), β; 0)
c0(SU(2), β)
= eβ −I0(β)
2I1(β)
,
(5)
and as β →∞,
lim
β→∞
Z(2)
TEK(SU(2), β; 1)
c0(SU(2), β)
= 1
2,
Z(2)
TEK(SU(2), β; 0)
c0(SU(2), β)
∼
r
πβ
2
−→∞.
(6)
Proof. (1) Expanding e
β
N Re Tr(zW) = P
λ dλcλ(β) z|λ|χλ(W) for W = U1U2U †
1U †
2 (uniformly on com-
pact SU(N)) and writing χλ(W) = P
a,b,c,d Dλ
ab(U1)Dλ
bc(U2)Dλ
dc(U1) Dλ
ad(U2), Schur orthogonality
over U2 gives
R
SU(N) Dλ
bc(U2)Dλ
ad(U2) dU2 =
1
dλ δbaδcd. Summing over a, c yields
1
dλ |χλ(U1)|2, whose
integral over U1 is
1
dλ by character orthonormality. Cancelling dλ proves (2).
(2) For SU(2), irreps are indexed by j ∈1
2Z≥0 with n := 2j +1 ∈N, N-ality |λ| = n−1 (mod 2),
and cj(SU(2), β) = 2
βIn(β). Substituting into (2) and applying the exact Bessel generating identities
I0(β) + 2 P∞
n=1 In(β) = eβ and I0(β) + 2 P∞
n=1(−1)nIn(β) = e−β yields (3); differentiating ln Z(2)
TEK
with respect to β (using I′
0(β) = I1(β)) proves (4).
(3) First, the integral representation In(β) = 1
π
R π
0 cos(nθ) eβ cos θ dθ gives, for every β > 0,
I0(β) −I1(β) = 1
π
Z π
0
(1 −cos θ) eβ cos θ dθ > e−β · 1
π
Z π
0
(1 −cos θ) dθ = e−β > 0,
since eβ cos θ > e−β and 1 −cos θ > 0 on (0, π), proving the lower bound 1
2 < I0(β)−e−β
2I1(β)
. Moreover,
differentiating the Maclaurin series term-by-term gives
d
dβ(βnIn(β)) = βnIn−1(β), hence βnIn(β) =
R β
0 tnIn−1(t) dt for all n ≥1; by induction from the base case I0(t) > I1(t) > 0, if In−1(t) > In(t) > 0
on (0, β) then In+1(β) = β−(n+1) R β
0 tn+1In(t) dt < β−n R β
0 tnIn−1(t) dt = In(β). Thus In(β) is
strictly decreasing in n ≥0, so I0(β) −e−β = 2 P∞
n=1(−1)n−1In(β) < 2I1(β) and eβ −I0(β) =
2 P∞
n=1 In(β) > 2I1(β), completing (5).
Using In(β) ∼
eβ
√2πβ as β →∞yields (6) (reflecting
that the twist-eater orbit {g(Γ1, Γ2)g−1} has codimension 3 in SU(2)2, matching the exact −3
2 ln β
one-loop scaling of c0(SU(2), β), whereas the untwisted commuting manifold {[U1, U2] = 0} has
codimension 2).
□
3. All-Coupling d-Dimensional TEK Free-Energy Enclosures
Let Cd := 2⌈d/2⌉−1 denote the chromatic index of the complete graph Kd (C2 = 1, C3 = C4 = 3,
C5 = C6 = 5). For h ≥0, consider the conjugation-invariant single-matrix density dνh(V ) :=
c0(SU(N), Nh)−1eh Re Tr V dV on SU(N), with rate function ΛN(h) := Nh uN(h)−ln c0(SU(N), Nh)
(uN(h) :=
1
N ∂h ln c0(SU(N), Nh)) and adjoint expectation uadj(h) :=
1
N2−1Eνh[| Tr V |2 −1] ∈
[0, 1] (here uadj(h) ≤1 because | Tr V | ≤N, while uadj(h) =
cadj(SU(N),Nh)
c0(SU(N),Nh)
≥0 since dadj =
N2 −1 is already absorbed into the definition of cλ in Section 2, and expanding eh Re Tr V =
P∞
k=0
(h/2)k
k!
(Tr V + Tr V )k gives non-negative Littlewood–Richardson multiplicities for every ir-
rep λ; for SU(2), uadj(h) = c1(SU(2), 2h)/c0(SU(2), 2h) = I3(2h)/I1(2h)).
Theorem 3.1 (Graph-Matching Upper Bound and Schur-Lemma Twist-Eater Lower Bounds). Fix
d ≥2, N ≥2, β ≥0, and an antisymmetric twist tensor nµν ∈Z/NZ (zµν = e2πinµν/N).
(1) (Exact Kd graph-matching Hölder upper bound)
f(d)
TEK(SU(N), β; n) ≤f(d),hi
TEK (SU(N), β; n) :=
1
d
2

Cd
X
1≤µ<ν≤d
ln Z(2)
TEK
SU(N), Cd β; nµν

.
(7)


4
LLUÍS ERIKSSON
In particular, for d ∈{3, 4} (C3 = C4 = 3) and uniform SU(2) twist k ∈{0, 1},
f(d)
TEK(SU(2), β; k) ≤1
3 ln Z(2)
TEK(SU(2), 3β; k).
(2) (Exact Schur-lemma Gibbs–Bogoliubov lower bounds)
• Whenever a traceless twist-eater (Γ1, . . . , Γd) ∈SU(N)d obeying ΓµΓν = z∗
µνΓνΓµ and
Tr Γµ = 0 exists (e.g. Pauli matrices Γµ = iσµ in d = 2, 3 for SU(2) with zµν ≡−1, or
Dirac matrices Γ1 = σ1 ⊗I2, Γ2 = σ2 ⊗I2, Γ3 = σ3 ⊗σ1, Γ4 = σ3 ⊗σ2 in d = 4 for
SU(4) with zµν ≡−1), writing ℜz :=
d
2
−1 P
µ<ν ℜzµν,
f(d)
TEK(SU(N), β; n) ≥sup
h≥0

β

uadj(h)2 + ℜz
N2
1 −uadj(h)
2

−
2
d −1ΛN(h)

.
(8)
• For the untwisted model (zµν ≡+1, Γµ = IN) in every d ≥2 and N ≥2,
f(d)
TEK(SU(N), β; 0) ≥sup
h≥0

β 1 + 2(N2 −1)uadj(h) −(N2 −1)uadj(h)2
N2
−
2
d −1ΛN(h)

.
(9)
Proof. (1) Partition the
d
2

edges of Kd into Cd disjoint matchings M1, . . . , MCd (e.g. for
d = 4, M1 = {(1, 2), (3, 4)}, M2 = {(1, 3), (2, 4)}, M3 = {(1, 4), (2, 3)}).
Writing S(d)
TEK =
1
Cd
PCd
r=1(Cd
P
(µ,ν)∈Mr Sµν) and applying Cd-way Hölder’s inequality yields
Z(d)
TEK ≤
Cd
Y
r=1


Z
SU(N)d exp

Cd
X
(µ,ν)∈Mr
Sµν

dU


1/Cd
=
Y
1≤µ<ν≤d
Z(2)
TEK
SU(N), Cd β; nµν
1/Cd,
because edges within each matching Mr are vertex-disjoint and therefore factorize identically into
independent 2D TEK integrals. Taking
d
2
−1 ln(·) proves (7).
(2) Take the product trial measure dρh(U) = Qd
µ=1 dνh(Γ†
µUµ) (Uµ = ΓµVµ, Vµ
i.i.d.
∼νh), whose
relative entropy per plaquette is
d
(d
2)ΛN(h) =
2
d−1ΛN(h). Since νh is conjugation-invariant, the
linear map A 7→Eνh[V AV †] commutes with AdSU(N), so Schur’s lemma on MN(C) = CIN ⊕slN(C)
gives the exact identity
Eνh

V AV †
= Tr A
N IN + uadj(h)

A −Tr A
N IN

.
Integrating first over Vµ with A := ΓνVν inside
1
N Re Tr(zµνΓµVµΓνVνV †
µΓ†
µV †
ν Γ†
ν) and using
zµνΓµΓν = ΓνΓµ yields
uadj(h)
N
Re Tr
ΓµEVν[VνΓ†
µV †
ν ]

+ 1 −uadj(h)
N2
ℜ(zµν) EVν

| Tr(ΓνVν)|2
.
When Tr Γµ = 0 (traceless twist-eater), E[VνΓ†
µV †
ν ] = uadj(h)Γ†
µ gives uadj(h)2 in the first term. For
the second term, conjugation invariance of νh (Vν 7→gVνg†) justifies averaging Γν 7→g†Γνg over
Haar g ∈SU(N); decomposing Vν = Tr Vν
N IN + V ◦
ν with V ◦
ν ∈slN(C) (∥V ◦
ν ∥2
HS = N −| Tr Vν|2/N)
and applying Schur orthogonality on the irreducible (N2 −1)-dimensional adjoint space slN(C)
(using Tr Γν = 0, ∥Γν∥2
HS = N) yields
R
SU(N) | Tr(g†ΓνgVν)|2 dg = N(N−| Tr Vν|2/N)
N2−1
= 1 −| Tr Vν|2−1
N2−1
,
whose νh-expectation is 1 −uadj(h); Gibbs’ variational principle proves (8). When Γµ = IN and
zµν = 1, E[VνINV †
ν ] = IN gives uadj(h) in the first term and E[| Tr Vν|2] = 1 + (N2 −1)uadj(h) in
the second, proving (9). (For SU(2), χadj(V ) = 4 cos2 θ −1 gives uadj(h) = I3(2h)
I1(2h).)
□


TWISTED EGUCHI–KAWAI MATRIX MODELS AND TWISTED-TORUS YANG–MILLS BOUNDS
5
4. Twist-Independent Bakry–Émery Curvature and Large-N Factorization
Equip SU(N)d (or SU(N)|E(Td
L)| for L ≥2) with the product bi-invariant Hilbert–Schmidt metric
⟨A, B⟩HS = Tr(A†B), for which RicSU(N) = N
2 gHS [8].
Theorem 4.1 (Twist-Independent Bakry–Émery LSI and Single-Site vs. Torus Variance-Ceiling
Ratio). For every d ≥2, every N ≥2, every twist tensor nµν ∈Z/NZ, and every ’t Hooft inverse
coupling γ := β/N2 <
1
16(d−1), set κd(N, γ) := N
2 (1−16(d−1)γ) > 0. Then both the single-site TEK
model (1) and the L ≥2 twisted-torus Td
L gauge theory satisfy Ric + Hess(−S) ≥κd(N, γ) gHS and a
volume-uniform log-Sobolev inequality with constant ρLS = κd(N, γ) [1, 2]. In particular, the twisted
plaquette observable P TEK
µν
:= 1
N Re Tr(zµνUµUνU †
µU †
ν) in single-site TEK (M2 = 22 + 22 = 8) and
any elementary plaquette Pp on an L ≥2 twisted torus (M2 = 4) obey the non-asymptotic O(1/N2)
variance bounds
VarTEK(P TEK
µν
) ≤
16
1 −16(d −1)γ

N2 ,
VarTd
L(Pp) ≤
8
1 −16(d −1)γ

N2 .
(10)
Proof. Along a geodesic γµ(t) = etXµUµ with initial right-trivialized velocity X = (Xµ) ∈su(N)d
(γ′
µ(0) = XµUµ), every commutator plaquette Wµν(t) = etY1etY2etY3etY4 Wµν(0) carries two Ad-
conjugated copies of ±Xµ and two of ±Xν. Because |zµν| = 1 preserves unitarity of zµνWµν(0),
Cauchy–Schwarz yields


Re Tr
zµνW ′′
µν(0)


 ≤
2∥Xµ∥HS + 2∥Xν∥HS
2 ≤8
∥Xµ∥2
HS + ∥Xν∥2
HS

.
Summing over all
d
2

pairs µ < ν (each µ appears in d −1 pairs) gives | Hess(−S(d)
TEK)(X, X)| ≤
8(d−1)β
N
P
µ ∥Xµ∥2
HS = 8(d −1)γN∥X∥2
HS, matching the L ≥2 twisted-torus Hessian bound iden-
tically. For the gradient bound, P TEK
µν
traverses Uµ with unsigned multiplicity mµ = 2 and Uν
with mν = 2, so |∇P TEK
µν
|2
HS ≤(m2
µ + m2
ν)/N = 8/N, whereas on L ≥2 tori every plaquette has
4 distinct links (|∇Pp|2
HS ≤4/N). Applying the Poincaré inequality Var(F) ≤κd(N, γ)−1E|∇F|2
HS
proves (10).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 rigorously certified benchmarks computed by certify_tek_
bounds.py at 140-digit mpmath.iv precision with zero black-box special functions, zero numerical
quadrature (modified Bessel functions via Maclaurin series + geometric tails), and outward integer
rounding at scale 1012 for the Lean 4 certificates (displayed to 6 outward-rounded decimal places
in Tables 1–3).
Remark 5.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone
zero-import Lean 4.36.0 file TekBoundsCerts.lean (src/lean/) compiles cleanly under lean
-DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound, or
Classical.choice), verifying five theorems:
tek_combinatorics_verified, table1_2d_tek_
exact_certified (certifying 1
2 < Z(2)
TEK(β; 1)/c0(β) < 1 < Z(2)
TEK(β; 0)/c0(β) across all 8 rows),
table2_3d4d_tek_enclosures_certified, table3_bakry_emery_tek_certified (exact cross-
multiplied curvature and 2 : 1 variance bounds), and all_24_tek_benchmarks_certified.
Analytic proofs and 140-digit transcendental Bessel evaluations are verified independently in
src/python/certify_tek_bounds.py and tests/test_tek_bounds.py (4/4 pytest passing).


6
LLUÍS ERIKSSON
(a) 2D SU(2) Ratio Z(2)
TEK/c0(β)
0
10
20
30
40
0
2
4
6
8
Untwisted (k = 0)
Twisted (k = 1)
Exact limit 1/2
Inverse coupling β
Ratio Z(2)
TEK/c0(β)
(b) 4D TEK vs. Torus O(1/N 2) Ceiling
0
0.5
1.0
1.5
2.0
SU(4)
SU(9)
SU(16) SU(25)
TEK (M2 = 8)
Torus (M2 = 4)
Symmetric-twist group N = m2
Plaquette variance UB
Figure 1. Certified 140-digit non-perturbative bounds from Tables 1 and 3. (a) Ex-
act 2D SU(2) TEK ratio Z(2)
TEK(β; k)/c0(SU(2), β) (Theorem 2.1):
the twisted
model (k = 1) converges to 1
2 (decreasing across all evaluated β ∈[0.5, 40]) while
the untwisted model (k = 0) diverges as
p
πβ/2 due to commuting flat direc-
tions. (b) 4D Bakry–Émery plaquette-variance ceilings across symmetric-twist gauge
groups N = m2 ∈{4, 9, 16, 25}, illustrating the exact 2 : 1 ceiling ratio between
single-site TEK (M2 = 8) and L ≥2 twisted tori (M2 = 4, Theorem 4.1).
Table 1. Eight 140-digit exact closed-form 2D SU(2) TEK benchmarks (Theo-
rem 2.1), comparing twisted (k = 1, Z(2)
TEK/c0 →
1
2) and untwisted (k = 0,
Z(2)
TEK/c0 ∼
p
πβ/2) partition functions, free energies f(2)
TEK = ln Z(2)
TEK, and pla-
quettes P (2)
TEK. All values are outward-floored to 6 decimal places.
Twist k
β
f (2)
TEK (exact)
P (2)
TEK (exact)
Z(2)
TEK/c0(SU(2), β)
1 (twisted)
1/2
−0.090029
−0.108284
0.885930
1 (twisted)
2
0.069642
0.304930
0.674022
1 (twisted)
10
5.640386
0.848599
0.527092
1 (twisted)
40
33.550907
0.962419
0.506370
0 (untwisted)
1/2
0.157410
0.376515
1.134646
0 (untwisted)
2
0.937948
0.634837
1.606108
0 (untwisted)
10
7.560640
0.907533
3.596187
0 (untwisted)
40
36.245751
0.975849
7.495905
Table 2. Eight 140-digit all-coupling 3D and 4D SU(2) TEK per-plaquette free-
energy enclosures flo
TEK ≤f(d)
TEK(SU(2), β; k) ≤fhi
TEK < β (Theorem 3.1). Lower
bounds use the Schur-lemma Gibbs–Bogoliubov witness h (around Pauli twist-eaters
Γµ = iσµ for k = 1 or Γµ = I2 for k = 0) and are rounded downward; Kd matching
Hölder upper bounds 1
3 ln Z(2)
TEK(3β; k) and gaps are rounded upward.
d
Twist k
β
Witness h
f lo
TEK (LB)
f hi
TEK (UB)
Gap
3
1 (twisted)
2
0.00
−0.500000
0.805463
1.305463
3
1 (twisted)
5
10.13
0.018294
3.342540
3.324246
3
1 (twisted)
10
23.78
3.885652
7.994502
4.108850
3
1 (twisted)
25
63.94
17.463931
22.535503
5.071572
3
0 (untwisted)
2
0.00
0.500000
1.341977
0.841977
3
0 (untwisted)
10
5.01
6.863450
8.840948
1.977498
4
0 (untwisted)
2
1.80
0.656088
1.341977
0.685889
4
0 (untwisted)
10
6.51
7.684961
8.840948
1.155987


TWISTED EGUCHI–KAWAI MATRIX MODELS AND TWISTED-TORUS YANG–MILLS BOUNDS
7
Table 3. Eight 140-digit twist-independent Bakry–Émery large-N factorization cer-
tificates across canonical symmetric-twist gauge groups N = m2 ∈{4, 9, 16, 25} in
3D and 4D (Theorem 4.1), comparing single-site TEK (Varub
TEK, M2 = 8) and L ≥2
twisted tori (Varub
tor, M2 = 4).
Curvatures κlo
d are rounded downward; variance
ceilings upward (for the N = 25 rows, exact rational ceilings 16/125 = 0.128 and
8/125 = 0.064 round upward by 10−6 to 0.128001 and 0.064001 under strict outward
mpmath.iv enclosure of non-dyadic 1 −16(d −1)γ).
d
G
γ = β/N 2
β
κlo
d (LB)
Varub
TEK (M2 = 8)
Varub
tor (M2 = 4)
3
SU(4)
1/64
1/4
1.000000
2.000000
1.000000
3
SU(9)
1/64
81/64
2.250000
0.395062
0.197531
3
SU(16)
1/64
4
4.000000
0.125000
0.062500
3
SU(25)
1/40
125/8
2.500000
0.128001
0.064001
4
SU(4)
1/96
1/6
1.000000
2.000000
1.000000
4
SU(9)
1/96
27/32
2.250000
0.395062
0.197531
4
SU(16)
1/96
8/3
4.000000
0.125000
0.062500
4
SU(25)
1/60
125/12
2.500000
0.128001
0.064001


8
LLUÍS ERIKSSON
6. Conclusion
We have established three self-contained, cluster-expansion-free non-perturbative theorems for
Twisted Eguchi–Kawai matrix models and ’t Hooft twisted-torus SU(N) lattice Yang–Mills the-
ory: exact 2D character expansions yielding closed-form SU(2) stabilization Z(2)
TEK(β; 1)/c0(β) →1
2,
all-coupling Kd graph-matching and Schur-lemma twist-eater free-energy enclosures, and twist-
independent Bakry–Émery large-N factorization quantifying the exact 2 : 1 ratio of gradient-
squared constants and plaquette-variance ceilings between single-site TEK (M2 = 8) and L ≥2
twisted tori (M2 = 4). Natural next directions include evaluating exact 2D SU(N) TEK charac-
ter sums via Bars–Green determinants for N ≥3 and deriving non-perturbative weak-coupling
center-symmetry stability bounds in 4D symmetric-twist TEK models at N = m2.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX 1123 (1985),
177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, Cham, 2014.
3. Gyan Bhanot, Urs M. Heller, and Herbert Neuberger, The quenched Eguchi–Kawai model, Phys. Lett. B 113
(1982), no. 1, 47–50.
4. Tohru Eguchi and Hikaru Kawai, Reduction of dynamical degrees of freedom in the large-N gauge theory, Phys.
Rev. Lett. 48 (1982), no. 16, 1063–1066.
5. Antonio González-Arroyo and Masanori Okawa, Twisted-eguchi-kawai model: A reduced model for large-N lattice
gauge theory, Phys. Rev. D 27 (1983), no. 10, 2397–2411.
6.
, Large N reduction with the Twisted Eguchi–Kawai model, J. High Energy Phys. 2010 (2010), no. 7, 043.
7. A. A. Migdal, Recursion equations in gauge field theories, Sov. Phys. JETP 42 (1975), 413–418.
8. John Milnor, Curvatures of left invariant metrics on Lie groups, Adv. Math. 21 (1976), no. 3, 293–329.
9. B. Ye. Rusakov, Loop averages and partition functions in U(N) gauge theory on two-dimensional manifolds,
Modern Phys. Lett. A 5 (1990), no. 9, 693–703.
10. Gerard ’t Hooft, A property of electric and magnetic flux in non-abelian gauge theories, Nuclear Phys. B 153
(1979), 141–160.
11. Kenneth G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-7NCRCYCTE3805S20/
