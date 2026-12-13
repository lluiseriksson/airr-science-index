# Exact Hadamard-Square Entropic Ricci Curvature of Schur Multiplier Quantum Markov Semigroups: Zero Entanglement Gap, Veronese-Bezout 2^r Rigidity, and Universal Kubo-Ando Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-509WYBT8PJ953AWW/](https://airr.science/papers/ARR-2026-509WYBT8PJ953AWW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-509WYBT8PJ953AWW/ARR-2026-509WYBT8PJ953AWW-v1.pdf](https://airr.science/papers/ARR-2026-509WYBT8PJ953AWW/ARR-2026-509WYBT8PJ953AWW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-509WYBT8PJ953AWW` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** entropic Ricci curvature, Bakry-Emery curvature, Schur multiplier quantum Markov semigroups, Kubo-Ando operator means, Hadamard square, Veronese embedding, Bezout theorem, complete modified logarithmic Sobolev inequality, root systems, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026509wybt8pj953aww.v1](https://n2t.net/ark:/77985/a1arr2026509wybt8pj953aww.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Hadamard-Square Entropic Ricci Curvature of Schur Multiplier Quantum Markov Semigroups: Zero Entanglement Gap, Veronese-Bezout 2^r Rigidity, and Universal Kubo-Ando Bounds. AIRR.SCIENCE, ARR-2026-509WYBT8PJ953AWW (v1). https://airr.science/papers/ARR-2026-509WYBT8PJ953AWW/

```bibtex
@article{arr_2026_509wybt8pj953aww,
  author  = {Lluis Eriksson},
  title   = {{Exact Hadamard-Square Entropic Ricci Curvature of Schur Multiplier Quantum Markov Semigroups: Zero Entanglement Gap, Veronese-Bezout 2^r Rigidity, and Universal Kubo-Ando Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-509WYBT8PJ953AWW (v1)},
  url     = {https://airr.science/papers/ARR-2026-509WYBT8PJ953AWW/},
}
```

## Abstract

By Schoenberg's theorem, every symmetric Schur-multiplier quantum Markov semigroup (QMS) on M_d(C) takes the form P_t(X) = e^{-tA} o X with generator L_A(X) = -A o X and squared Euclidean distance matrix A_{ij} = ||v_i - v_j||^2 for a finite point configuration V = {v_1,..., v_d} subset R^r. Because the Lindblad derivations delta_alpha = i[D_alpha,.] pairwise commute, every Schur-multiplier QMS automatically has non-negative complete entropic Ricci curvature kappa_{CM,Lambda}^cb(L_A) >= 0, yet determining when strict positivity holds and computing exact curvature constants has remained largely open beyond regular simplices (K_d) and orthogonal products (Q_r). We establish four main results connecting noncommutative optimal transport directly to finite Euclidean and algebraic geometry. First (Exact Hadamard-Square Gram Law and Zero Entanglement Gap, Theorem 2.1), for every V subset R^r we prove kappa_BE^sa(L_A) = kappa_BE^PPT(L_A) = kappa_BE^cb(L_A) = min_i sup{kappa >= 0: G^(i) o G^(i) >= kappa G^(i)}, where G^(i)_{jl} = <v_j - v_i, v_l - v_i> is the vertex-centered Gram matrix, together with a dual Veronese-linear variational law, a hereditary subset inequality, an orthogonal Cartesian-product law, and a self-contained boundary-linearization upper bound (Remark 2.2). Second (Algebraic-Geometric Positivity Dichotomy and Unconditional All-r Bezout Rigidity, Theorem 3.1), for any set V of d >= 2 distinct points in R^r with affdim(V) = r, strict positivity kappa_BE^cb(L_A) > 0 is Aff(r,R)-invariant and undergoes an exact generic phase transition at d_gen(r) = C(r+1, 2) + 1; by inductive projective hypersurface slicing, we prove |V cap X| <= 2^{dim X} deg(X) for every irreducible projective subvariety X subset P^r_C, yielding the unconditional bound |V| <= 2^r for every r >= 1 (saturated by affine hypercubes M(Q_r)) regardless of excess intersections, and forcing exact zero curvature kappa_{CM,Lambda}^cb = kappa_BE^cb = 0 (for every symmetric Kubo-Ando mean Lambda slowly varying at 0^+, including Lambda_log) on all regular n-gons (n >= 5) and all irreducible crystallographic root systems A_r (r >= 2), B_r, C_r, D_r (r >= 4), F_4, E_6, E_7, E_8, and G_2. Third (Exact Closed-Form Polytope and Triangle Laws, Theorem 4.1), we derive exact closed-form curvature formulas for arbitrary triangles (a,b,c) (with acute/obtuse transition at theta = pi/2), regular simplices K_d ((1/2 + 1/d)L^2), orthogonal-axis-scaled cross-polytopes O diag(lambda_1,...,lambda_r) beta_r (specializing to 4/r for regular beta_r and 16/33 for diag(2,1,1) beta_3), and arbitrary affine parallelepipeds M(Q_r) (giving exact 3/10 for the 60-deg unit rhombus). Fourth (Weighted Harmonic-Mean Resolvent Identity and Universal Kubo-Ando Curvature, Theorem 5.1), we prove an exact resolvent identity reducing the nonlinear Hessian of every weighted harmonic mean H_s to linear Gamma_1 forms and an Aff(r,R)-invariant edge-symmetric operator SOS establishing GE_Lambda^cb(kappa_BE^cb, infty), exact equality kappa_{CM,Lambda}^cb = kappa_BE^cb = kappa_BE^sa (for slowly varying Lambda, including Lambda_log), and sharp CMLSI >= 2 kappa_BE^cb for every affine parallelepiped M(Q_r), every orthogonal-axis-scaled cross-polytope O diag(lambda) beta_r, every regular simplex K_d (via a self-contained Weyl-clock and Ando-transformer proof), and all orthogonal Cartesian products thereof, plus an explicit strictly positive Aff(r,R)-transported lower bound for general sheared cross-polytopes M(beta_r). Verified by 17 standalone Init-only Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry) and an AST-audited zero-float Python suite (ZERO_FLOAT_AST_CLEAN, master_sha256: acb0c9a17aadc77601873e20ae79bc8724bef9ae829e02ae16a0d748c381f4a4). Public MIT repository: https://github.com/lluiseriksson/schur-multiplier-ricci-hadamard-bezout (v1.0.1).

## Full Text

Exact Hadamard-Square Entropic Ricci Curvature of
Schur Multiplier Quantum Markov Semigroups: Zero
Entanglement Gap, Veronese–Bézout 2r Rigidity, and
Universal Kubo–Ando Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 5, 2026
Abstract
By Schoenberg’s theorem, every symmetric Schur-multiplier quantum Markov semigroup
(QMS) on Md(C) takes the form Pt(X) = e−tA ◦X with generator LA(X) = −A ◦X and
squared Euclidean distance matrix Aij = ∥vi −vj∥2 for a finite point configuration V =
{v1, . . . , vd} ⊂Rr. Because the Lindblad derivations δα = i[Dα, ·] (Dα = diag(v1,α, . . . , vd,α))
pairwise commute, every Schur-multiplier QMS automatically has non-negative complete
entropic Ricci curvature κcb
CM,Λ(LA) ≥0, yet determining when strict positivity holds and
computing exact curvature constants has remained largely open beyond regular simplices (Kd)
and orthogonal products (Qr). We establish four main results connecting noncommutative
optimal transport directly to finite Euclidean and algebraic geometry.
First (Exact Hadamard-Square Gram Law and Zero Entanglement Gap, Theorem 2.1),
for every V ⊂Rr we prove the exact identity
κsa
BE(LA) = κPPT
BE (LA) = κcb
BE(LA) = min
1≤i≤d sup

κ ≥0 : G(i) ◦G(i) ≥κ G(i)	
,
where G(i)
jl = ⟨vj −vi, vl −vi⟩is the vertex-centered Gram matrix. In stark contrast to
non-commuting Lindbladians, entanglement never lowers Bakry–Émery curvature for Schur
multipliers. Dually, κcb
BE(LA) equals the minimax inverse Hilbert–Schmidt norm squared of
homogeneous quadratics interpolating every linear functional on V at each vertex, implying
both a hereditary affine-section bound κcb
BE(LV ∩H) ≥κcb
BE(LV ) and an exact orthogonal
Cartesian-product law.
Second (Algebraic-Geometric Positivity Dichotomy and Unconditional All-r Bézout Rigid-
ity, Theorem 3.1), for any set V of d ≥2 distinct points in Rr with affdim(V ) = r, strict
positivity κcb
BE(LA) > 0 is Aff(r, R)-invariant and undergoes an exact generic phase transi-
tion at dgen(r) =
r+1
2

+ 1. Above this threshold, generic configurations collapse to exact
zero curvature despite strictly positive spectral gap, whereas special complete-intersection
geometries survive up to an exponential Bézout ceiling: by inductive projective hypersurface
slicing, we prove |V ∩X| ≤2dim X deg(X) for every irreducible projective subvariety X ⊂Pr
C,
yielding the unconditional bound |V | ≤2r for every r ≥1 (saturated by affine hypercubes
M(Qr)) regardless of excess intersections. As immediate corollaries, no three points may
be collinear, no five coplanar, and no seven on a twisted cubic, forcing exact zero entropic
Ricci curvature κcb
CM,Λ(LA) = κcb
BE(LA) = 0 (for every symmetric Kubo–Ando mean Λ whose
representing function f(t) = Λ(1, t) is slowly varying at 0+, including Λlog) on all regular
n-gons (n ≥5) and all irreducible crystallographic root systems Ar (r ≥2), Br (r ≥2), Cr
(r ≥2), Dr (r ≥4), F4, E6, E7, E8, and G2.
Third (Exact Closed-Form Polytope and Triangle Laws, Theorem 4.1), we derive exact
closed-form curvature formulas for arbitrary triangles (a, b, c) (exhibiting an acute/obtuse
phase transition at θ = π/2), regular simplices Kd (( 1
2 + 1
d)L2), orthogonal-axis-scaled
1
AIRR.SCIENCE  ·  ARR-2026-509WYBT8PJ953AWW v1  [math.OA]  5 Dec 2026


cross-polytopes O diag(λ1, . . . , λr)βr (specializing to
4
r for regular βr = {±e1, . . . , ±er},
so κ/λ1 = 2
r →0, and 16
33 for diag(2, 1, 1)β3), and arbitrary affine parallelepipeds M(Qr)
(minσ∈{0,1}r λmax(Mσ(GB ◦GB)M T
σ )−1, giving exact
3
10 for the 60◦unit rhombus).
Fourth (Weighted Harmonic-Mean Resolvent Identity and Universal Kubo–Ando Curva-
ture, Theorem 5.1), we prove an exact resolvent identity reducing the nonlinear Hessian of
every weighted harmonic mean Hs to linear Γ1 forms, and introduce an Aff(r, R)-invariant
edge-symmetric operator sum-of-squares (SOS) proof establishing GEcb
Λ (κcb
BE(LV ), ∞), exact
equality κcb
CM,Λ(LV ) = κcb
BE(LV ) = κsa
BE(LV ) (for every symmetric Kubo–Ando mean Λ with
f(t) = Λ(1, t) slowly varying at 0+, including Λlog), and sharp CMLSI(LV ) ≥2κcb
BE(LV )
for every affine parallelepiped M(Qr) (r ≥1), every orthogonal-axis-scaled cross-polytope
O diag(λ1, . . . , λr)βr (r ≥2), every regular simplex Kd (d ≥2, via a self-contained Weyl-
clock and Ando-transformer proof), and all orthogonal Cartesian products thereof—even for
arbitrarily skewed non-product parallelepipeds where tensorization fails—together with an
explicit strictly positive Aff(r, R)-transported Kubo–Ando lower bound for general sheared
cross-polytopes M(βr) (r ≥3). All scalar algebraic cores, edge-symmetry identities, exact ra-
tional LDLT SOS certificates, resolvent checks, and root-system zero-curvature witnesses are
independently verified by 17 standalone Init-only Lean 4.36.0 theorems and an AST-audited
zero-float Python suite (ZERO_FLOAT_AST_CLEAN, master_sha256: acb0c9a1...81f4a4).
1
Introduction
Determining exact complete entropic Ricci curvature constants κcb
CM,Λ(L) for quantum Markov
semigroups (QMS)—which govern tensorization of the complete modified logarithmic Sobolev
inequality (CMLSI(L) ≥2κcb
CM(L)), complete Talagrand transport inequalities, and exponential
contraction in noncommutative Wasserstein-2 metrics [4, 5, 6, 7, 8]—remains notoriously difficult
outside highly symmetric examples. Recent progress has pinned down the exact complete
curvature of depolarizing semigroups (1
2 + 1
d2 ) [9] and arbitrary finite-dimensional Takesaki
conditional expectations (1
2 + Ccb(EN,σ)) [10], while exposing sharp negative curvature jumps
and ancilla amplification for convex combinations of non-commuting conditional expectations
[11].
The next canonical universal family of tracial QMS consists of symmetric Schur-multiplier
semigroups
Pt(X) = e−tA ◦X,
LA(X) = −A ◦X,
(A ◦X)ij = AijXij,
(1)
acting on Md(C), where A = (Aij) ∈Rd×d is real symmetric with Aii = 0. By Schoenberg’s
classical theorem [1], Pt is completely positive and unital for all t ≥0 if and only if A is
conditionally negative definite, which holds if and only if there exists an integer r ≥1 and a
finite Euclidean point configuration V = {v1, . . . , vd} ⊂Rr (unique up to rigid isometry) such
that
Aij = ∥vi −vj∥2
(1 ≤i, j ≤d).
(2)
Equivalently, LA admits the commuting-derivation Lindblad representation
LA(X) = −
r
X
α=1
[Dα, [Dα, X]] =
r
X
α=1
δ2
α(X),
Dα = diag(v1,α, . . . , vd,α),
δα(X) = i[Dα, X].
(3)
Because [Dα, Dβ] = 0, the derivations δα pairwise commute, which immediately implies non-
negative complete curvature κcb
CM,Λ(LA) ≥0 for every Kubo–Ando operator mean Λ [6, 8].
Beyond the maximally symmetric complete-graph simplex Kd (LA = Ediag −id, κcb
CM,Λ = 1
2 + 1
d)
and orthogonal hypercubes Qr (by tensorization, κcb
CM,Λ = 1), however, two fundamental questions
have remained open:
(1) Exact characterization and positivity criterion: Given an arbitrary finite Euclidean configu-
ration V ⊂Rr, when is κcb
BE(LA) > 0, what is its exact value, and can ancilla entanglement
ever drop curvature (κcb
BE < κsa
BE)?
2


(2) Nonlinear Carlen–Maas and Kubo–Ando equivalence: When does the linear Bakry–Émery
constant κcb
BE(LA) lift to the full nonlinear complete Kubo–Ando gradient estimate
GEcb
Λ (κ, ∞)—especially on non-product geometries where standard tensorization breaks
down?
This paper completely resolves question (1) for every finite-dimensional Schur-multiplier QMS
and resolves question (2) exactly across all affine parallelepipeds M(Qr), all orthogonal-axis-
scaled cross-polytopes O diag(λ1, . . . , λr)βr, all regular simplices Kd, and all orthogonal Cartesian
products thereof (while giving explicit strictly positive Kubo–Ando lower bounds for general
sheared cross-polytopes M(βr)). Along the way, we uncover an unexpected bridge between
quantum optimal transport and classical projective algebraic geometry: strict positivity of
Schur-multiplier Ricci curvature is controlled by Veronese quadratic interpolation at every vertex,
forcing an exact generic zero-curvature transition at dgen(r) =
r+1
2
 + 1 and an unconditional
all-dimension Bézout survival cap |V | ≤2r saturated by affine hypercubes M(Qr).
Organization.
Section 2 proves the Hadamard-square Gram reduction, zero entanglement gap,
dual variational formula, hereditary subset inequality, and orthogonal product law (Theorem 2.1),
plus a self-contained boundary-linearization upper bound (Remark 2.2). Section 3 develops
the algebraic-geometric positivity dichotomy, generic threshold, and unconditional all-r Bézout
rigidity |V | ≤2r together with root-system collapse (Theorem 3.1). Section 4 establishes exact
closed-form formulas for triangles, simplices, orthogonal-axis-scaled cross-polytopes, and affine
parallelepipeds (Theorem 4.1). Section 5 proves the weighted harmonic-mean resolvent identity,
the edge-symmetric operator SOS lifting Bakry–Émery curvature to all Kubo–Ando means and
CMLSI, and a self-contained proof for Kd (Theorem 5.1). Section 6 discusses open problems,
and Section 7 summarizes our two-layer Lean 4.36.0 and AST-audited zero-float verification
suite.
2
Exact Hadamard-Square Gram Reduction and Zero Entangle-
ment Gap
For any symmetric tracial QMS generator L on Md(C), the carré du champ and iterated carré
du champ bilinear forms on Md(C) are
Γ1(X, Y ) = 1
2
L(X∗Y ) −L(X∗)Y −X∗L(Y )
,
Γ2(X, Y ) = 1
2
L(Γ1(X, Y )) −Γ1(LX, Y ) −Γ1(X, LY )
.
For an ancilla dimension k ≥1, the lifted forms Γ(k)
r
on Md(C) ⊗Mk(C) are defined identically
using L ⊗idMk. The unassisted self-adjoint Bakry–Émery curvature κsa
BE(L) is the largest κ ∈R
such that Γ2(X, X) ≥κ Γ1(X, X) for all Hermitian X = X∗∈Md(C), the PPT curvature
κPPT
BE (L) imposes Tr(ρ Γ(k)
2 (Z, Z)) ≥κ Tr(ρ Γ(k)
1 (Z, Z)) over all PPT bipartite states ρ, and the
complete Bakry–Émery curvature κcb
BE(L) imposes Γ(k)
2 (Z, Z) ≥κ Γ(k)
1 (Z, Z) for all k ≥1 and
all (not necessarily Hermitian) Z ∈Md(C) ⊗Mk(C). Clearly κcb
BE(L) ≤κPPT
BE (L) ≤κsa
BE(L).
Given a finite point configuration V = {v1, . . . , vd} ⊂Rr with Aij = ∥vi −vj∥2, define for
each vertex i ∈{1, . . . , d} the vertex-centered Gram matrix G(i) ∈Rd×d by
G(i)
jl := ⟨vj −vi, vl −vi⟩= 1
2
Aij + Ail −Ajl
,
(4)
and denote by G(i) ◦G(i) its entrywise Hadamard square, (G(i) ◦G(i))jl = (G(i)
jl )2. Note that
G(i) ⪰0 and, by the Schur product theorem, G(i) ◦G(i) ⪰0.
3


Theorem 2.1 (Hadamard-Square Gram Reduction, Zero Entanglement Gap, and Dual Varia-
tional Law). Let V = {v1, . . . , vd} ⊂Rr (d ≥2) be any finite point configuration with not all
points coincident, and let LA(X) = −A ◦X with Aij = ∥vi −vj∥2. Then:
(i) Exact block-diagonalization and zero entanglement gap:
κsa
BE(LA) = κPPT
BE (LA) = κcb
BE(LA) = min
1≤i≤d κ(i)(V ) ≥0,
(5)
where
κ(i)(V ) := sup
κ ≥0 : G(i) ◦G(i) ≥κ G(i)	
= inf





Pd
j=1 wj(vj −vi)⊗2

2
HS


Pd
j=1 wj(vj −vi)


2
: w ∈Rd,
d
X
j=1
wj(vj −vi)̸ = 0


.
(6)
(ii) Dual Veronese–linear variational law: Setting Wi := span{vj −vi : 1 ≤j ≤d} ⊆Rr,
κ(i)(V ) = inf
e∈Wi
∥e∥=1
sup
n
∥S∥−2
HS : S ∈Sym2(Wi), ⟨vj −vi, S(vj −vi)⟩= ⟨e, vj −vi⟩∀j
o
,
(7)
with the convention sup ∅= 0.
(iii) Hereditary subset inequality: For every subset V ′ ⊆V with |V ′| ≥2 (in particular,
every affine section V ∩H with |V ∩H| ≥2),
κcb
BE(LV ′) ≥κcb
BE(LV ).
(8)
(iv) Orthogonal Cartesian-product law: For any two finite configurations V1 ⊂Rr1 and
V2 ⊂Rr2 (|V1|, |V2| ≥2), the orthogonal product V1 × V2 ⊂Rr1 ⊕Rr2 satisfies
κcb
BE(LV1×V2) = min
κcb
BE(LV1), κcb
BE(LV2)
.
(9)
Proof. (i) Let {Eij}1≤i,j≤d be the matrix-unit basis of Md(C), so LA(Eij) = −AijEij and
E∗
ijEkl = δikEjl. Direct substitution gives
Γ1(Eij, Ekl) = 1
2δik
−Ajl + Aij + Ail
Ejl = δik G(i)
jl Ejl,
(10)
Γ2(Eij, Ekl) = 1
2δik
−Ajl + Aij + Ail
G(i)
jl Ejl = δik (G(i)
jl )2 Ejl.
(11)
Now let Z = Pd
i,j=1 Eij ⊗Bij ∈Md(C) ⊗Mk(C) be arbitrary and let |ψ⟩= Pd
j=1 |j⟩⊗|ϕj⟩∈
Cd ⊗Ck. Using (10)–(11) and setting |ηij⟩:= Bij|ϕj⟩∈Ck, we obtain
⟨ψ|Γ(k)
1 (Z, Z)|ψ⟩=
d
X
i=1
d
X
j,l=1
G(i)
jl ⟨ηij|ηil⟩,
⟨ψ|Γ(k)
2 (Z, Z)|ψ⟩=
d
X
i=1
d
X
j,l=1
(G(i)
jl )2⟨ηij|ηil⟩.
If G(i) ◦G(i) ≥κ G(i) for every i ∈{1, . . . , d}, then for each i and each orthonormal basis vector
|em⟩of Ck, the vector w(i,m)
j
:= ⟨em|ηij⟩∈C satisfies P
j,l((G(i)
jl )2 −κG(i)
jl )w(i,m)
j
w(i,m)
l
≥0;
summing over i, m proves Γ(k)
2 (Z, Z) ≥κ Γ(k)
1 (Z, Z), hence κcb
BE(LA) ≥mini κ(i)(V ) ≥0.
For the matching unassisted Hermitian upper bound, fix any vertex i and any real vector
w ∈Rd with wi = 0 and wT G(i)w > 0. Define the rank-2 Hermitian matrix X := P
j̸=i wj(Eij +
Eji) ∈Md(C) and the unit-normalized vector |ψ⟩:= (d −1)−1/2 P
j̸=i |j⟩∈Cd. By (10)–(11),
4


every term Γr(Eji, Eli) is proportional to Eii, while every cross term Γr(Eij, Eli) (j̸ = i) vanishes
because i̸ = l. Since ⟨ψ|Eii|ψ⟩= 0 and ⟨ψ|Ejl|ψ⟩= (d−1)−1 for all j, l̸ = i, we obtain identically
⟨ψ|Γ1(X, X)|ψ⟩=
1
d −1wT G(i)w,
⟨ψ|Γ2(X, X)|ψ⟩=
1
d −1wT (G(i) ◦G(i))w.
Taking the infimum over all i and w gives κsa
BE(LA) ≤mini κ(i)(V ). Since κcb
BE ≤κPPT
BE
≤
κsa
BE, (5) follows. The second equality in (6) is immediate from wT G(i)w = ∥P
j wjuj∥2 and
wT (G(i) ◦G(i))w = P
j,l wjwl⟨uj, ul⟩2 = ∥P
j wju⊗2
j ∥2
HS, where uj := vj −vi.
(ii) Define linear maps Φ1 : Rd →Wi and Φ2 : Rd →Sym2(Wi) by Φ1(w) = P
j wjuj
and Φ2(w) = P
j wj(uj ⊗uj). Their adjoints are (Φ∗
1e)j = ⟨e, uj⟩and (Φ∗
2S)j = ⟨uj, Suj⟩. By
(6), κ(i)(V ) ≥κ > 0 holds if and only if ∥Φ1(w)∥2 ≤κ−1∥Φ2(w)∥2
HS for all w ∈Rd, which by
finite-dimensional Hilbert-space duality (Douglas’s lemma) is equivalent to Φ∗
1 = Φ∗
2T ∗for a
linear operator T ∗: Wi →Sym2(Wi) with ∥T ∗∥2
ℓ2→HS ≤κ−1. For each unit e ∈Wi, setting
S = T ∗e ∈Sym2(Wi) gives ⟨uj, Suj⟩= ⟨e, uj⟩for all j and ∥S∥2
HS ≤κ−1; optimizing over S for
each e (minimum-norm pseudoinverse) yields (7).
(iii) For every vi ∈V ′, the centered Gram matrix of V ′ at vi is the principal submatrix of
G(i)(V ) indexed by V ′. Restricting w in (6) to supp(w) ⊆V ′ cannot decrease the infimum, so
κ(i)(V ′) ≥κ(i)(V ) ≥κcb
BE(LV ); taking the minimum over vi ∈V ′ proves (8).
(iv) Since V1 × {v2} and {v1} × V2 are affine sections of V1 × V2, (8) yields κcb
BE(LV1×V2) ≤
min(κcb
BE(LV1), κcb
BE(LV2)). Conversely, for (v1, v2) ∈V1 × V2, every unit vector e = (e1, e2) ∈
W1 ⊕W2 (∥e1∥2 +∥e2∥2 = 1) is interpolated by the block-diagonal symmetric matrix S = S1 ⊕S2,
where Sa ∈Sym2(Wa) interpolates ea on Va with ∥Sa∥2
HS ≤∥ea∥2/κcb
BE(LVa). Then ∥S∥2
HS =
∥S1∥2
HS + ∥S2∥2
HS ≤max(κ−1
1 , κ−1
2 ), so (7) gives κcb
BE(LV1×V2) ≥min(κ1, κ2).
Remark 2.2 (Self-Contained Boundary-Linearization Upper Bound). Let Λ be any symmetric
Kubo–Ando operator mean whose representing function f(t) := Λ(1, t) is slowly varying at
0+, meaning limε→0+ f(εc)/f(ε) = 1 for every c > 0 (this holds in particular for the Carlen–
Maas logarithmic mean Λlog(1, t) = (1 −t)/ ln(1/t) and the arithmetic mean Λam(1, t) =
(1 + t)/2). Because f is non-negative and concave on (0, ∞) [3], 0 ≤tf′(t) ≤2(f(t) −f(t/2)),
so limt→0+ tf′(t)/f(t) = 0 automatically.
We verify directly that κcb
CM,Λ(LA) ≤κsa
BE(LA) = κcb
BE(LA): fix any full-rank σ = P
a λa|a⟩⟨a| ∈
D+(Cd) and any Hermitian X = X∗∈Md(C) with Γ1(X, X)̸ = 0, and append a single ancilla
qubit via
ρε :=
1
1 + εσ ⊗|0⟩⟨0| +
ε
1 + εσ ⊗|1⟩⟨1|,
Ψ := X ⊗σx.
Since δα(X) = i[Dα, X] is Hermitian and δα(Ψ) = δα(X) ⊗σx, evaluating MΛ(ρε) in the
eigenbasis of σ multiplies the (a, 0; b, 1) entry by
λa
1+εf(ελb/λa) = λaf(ε)(1 + o(1)) and the
(a, 1; b, 0) entry by λbf(ε)(1 + o(1)), giving
lim
ε→0+
AΛ(ρε, Ψ)
f(ε)
= 2
r
X
α=1
Tr
σ δα(X)2 = 2 Tr
σ Γ1(X, X)
.
Likewise, on the (0, 1) block of the Fréchet derivative (DMΛ)ρε[LAρε], the left-argument divided
difference satisfies Λ(λa,ελc)−Λ(λb,ελc)
(λa−λb)f(ε)
→1 (and ∂1Λ(λa,ελc)
f(ε)
= f(ελc/λa)−(ελc/λa)f′(ελc/λa)
f(ε)
→1),
while the right-argument divided difference multiplied by ε satisfies
ε
f(ε)
Λ(λa,ελb)−Λ(λa,ελc)
ε(λb−λc)
→0
(and
ε∂2Λ(λa,ελb)
f(ε)
→0).
Hence
1
f(ε)(DMΛ)ρε[LAρε](K ⊗|0⟩⟨1|) →((LAσ)K) ⊗|0⟩⟨1|, and
symmetrically (K(LAσ)) ⊗|1⟩⟨0| on the (1, 0) block. Using L∗
A = LA and summing both blocks
yields
lim
ε→0+
BΛ(ρε, Ψ)
AΛ(ρε, Ψ) =
P
α Tr(σ LA(δα(X)2)) −2 Re P
α Tr(σ δα(LAX)δα(X))
2 Tr(σ Γ1(X, X))
= Tr(σ Γ2(X, X))
Tr(σ Γ1(X, X)).
5


Taking the infimum over all σ > 0 and Hermitian X = X∗proves κcb
CM,Λ(LA) ≤κsa
BE(LA) =
κcb
BE(LA) unconditionally (cf. [9, 11]). In particular, whenever κcb
BE(LA) = 0, we immediately
obtain exact zero complete entropic Ricci curvature κcb
CM,Λ(LA) = 0 (since κcb
CM,Λ(LA) ≥0 for
every Schur multiplier [6]).
3
Algebraic-Geometric Positivity Dichotomy and Bézout Rigid-
ity
The dual variational formula (7) reveals that strict positivity κcb
BE(LA) > 0 is a purely affine-
invariant algebraic-geometric property of the point set V ⊂Rr: at every vertex vi, every linear
functional ⟨e, x−vi⟩(e ∈Wi) must coincide on V with a homogeneous quadratic ⟨x−vi, S(x−vi)⟩,
which means V lies in the common zero locus of r quadric hypersurfaces whose Jacobian at vi is
nonsingular.
Theorem 3.1 (Positivity Dichotomy, Generic Transition, and Unconditional All-r Bézout
Rigidity). Let V = {v1, . . . , vd} ⊂Rr be a set of d ≥2 distinct points (|V | = d, equivalently
ker LA is the diagonal subalgebra) with affine dimension r ≥1 (affdim(V ) = r, hence d ≥r + 1)
and generator LA(X) = −A ◦X, Aij = ∥vi −vj∥2.
(i) Veronese–linear kernel criterion and Aff(r, R)-invariance: κcb
BE(LA) > 0 holds if
and only if for every i ∈{1, . . . , d},
ker

w 7→
d
X
j=1
wj(vj −vi)⊗2
⊆ker

w 7→
d
X
j=1
wj(vj −vi)

.
(12)
In particular, the positivity property κcb
BE(LV ) > 0 is invariant under every invertible affine
transformation V 7→MV + t (M ∈GLr(R), t ∈Rr).
(ii) Exact generic phase transition at dgen(r) =
r+1
2
 + 1:
• If r + 1 ≤d ≤
r+1
2
 + 1, a nonempty Zariski-open dense subset of configurations
V ∈(Rr)d satisfies κcb
BE(LV ) > 0 (while for 2 ≤d ≤r, affdim(V ) ≤d −1 and the
criterion applies inside the affine hull of V ).
• If d >
r+1
2
 + 1, a nonempty Zariski-open dense subset of configurations V ∈(Rr)d
satisfies κcb
CM,Λ(LV ) = κcb
BE(LV ) = 0 (for every symmetric Kubo–Ando mean Λ slowly
varying at 0+) despite strictly positive spectral gap λ1(LV ) = mini̸=j ∥vi −vj∥2 > 0.
(iii) Unconditional projective Bézout rigidity for every r ≥1: Identify Rr with the affine
chart {x0 = 1} ⊂Pr
C. If κcb
BE(LV ) > 0, then for every irreducible projective subvariety
X ⊂Pr
C,
|V ∩X| ≤2dim X deg(X).
(13)
In particular:
• (All r ≥1, unconditional) Taking X = Pr
C (dim = r, deg = 1) gives |V | ≤2r
unconditionally for every r ≥1 (regardless of any excess-intersection components),
saturated by every affine hypercube M(Qr) (whose cardinality 2r strictly exceeds dgen(r)
for every r ≥3).
• (r = 1 and lines) κcb
BE(LV ) > 0 ⇐⇒d ≤2; in any dimension r, no three points of V
can be collinear (|V ∩L| ≤2).
• (r = 2 and planes) κcb
BE(LV ) > 0 ⇐⇒d ≤4 and no three points are collinear; in any
dimension r ≥2, no five points of V can be coplanar (|V ∩P| ≤4).
• (Twisted cubics) Every irreducible curve C ⊂Pr
C satisfies |V ∩C| ≤2 deg(C); in
particular, no seven points of V can lie on a twisted cubic (|V ∩Ccubic| ≤6).
Proof. (i) By (6), κ(i)(V ) = 0 if and only if there exists w ∈Rd with Φ2(w) = 0 and Φ1(w)̸ = 0,
which is the exact negation of (12). Under vj 7→Mvj + t (M ∈GLr(R)), Φ1(w) transforms to
MΦ1(w) and Φ2(w) transforms to (M ⊗M)Φ2(w), leaving both kernels invariant.
6


(ii) Let m := dim Sym2(Rr) =
r+1
2
. For any fixed i ∈{1, . . . , d}, linear independence of
the d −1 Veronese vectors {u⊗2
j }j̸=i in Sym2(Rr) (where uj := vj −vi) is the nonvanishing of at
least one (d −1) × (d −1) minor of the m × (d −1) matrix Φ(i)
2 , hence defines a Zariski-open
subset Ui ⊂(Rr)d. When r + 1 ≤d ≤m + 1, Ui is nonempty for every i: setting vi = 0
and choosing {vj}j̸=i to be any (d −1)-element subset of the explicit m-element spanning set
Sr := {ea : 1 ≤a ≤r}∪{ea+eb : 1 ≤a < b ≤r} (whose symmetric squares {e⊗2
a }∪{(ea+eb)⊗2}
form a basis of Sym2(Rr), since ea⊗eb+eb⊗ea = (ea+eb)⊗2−e⊗2
a −e⊗2
b ) achieves rank(Φ(i)
2 ) = d−1.
Since (Rr)d is irreducible, the finite intersection U := Td
i=1 Ui is a nonempty Zariski-open dense
subset on which ker Φ(i)
2
= Rei ⊆ker Φ(i)
1
at every vertex i, so κcb
BE(LV ) > 0.
Conversely, when d > m + 1, rank(Φ(1)
2 ) ≤m identically on (Rr)d, whereas the combined
(r + m) × (d −1) matrix (Φ(1)
1 , Φ(1)
2 ) attains rank at least m + 1 at the explicit configuration
v1 = 0, {v2, . . . , vm+1} = Sr, vm+2 = 2e1 (and arbitrary vm+3, . . . , vd): at this point Φ(1)
2
already
spans Sym2(Rr) of dimension m, while the weight vector wm+2 = 1, w2 = −4 (on e1) satisfies
Φ(1)
2 (w) = (2e1)⊗2 −4e⊗2
1
= 0 and Φ(1)
1 (w) = −2e1̸ = 0, forcing rank(Φ(1)
1 , Φ(1)
2 ) ≥m + 1. Thus
the nonvanishing of an (m + 1) × (m + 1) minor of (Φ(1)
1 , Φ(1)
2 ) defines a nonempty Zariski-open
dense subset of (Rr)d on which ker Φ(1)
2̸
⊆ker Φ(1)
1 , forcing κcb
BE = κcb
CM,Λ = 0 by Remark 2.2.
(iii) Since κcb
BE(LV ) > 0, at every vertex v ∈V Theorem 2.1(ii) supplies homogeneous
quadratics q(v)
1 , . . . , q(v)
r
on Rr such that the r affine quadrics f(v)
α (x) := q(v)
α (x −v) −(xα −vα)
(α = 1, . . . , r) vanish on all of V . Homogenize via x0 to degree-2 homogeneous polynomials
F (v)
α (x0, x) := q(v)
α (x −x0v) −x0(xα −x0vα)
(α = 1, . . . , r)
on Pr
C, and let Z(v) := {F (v)
1
= · · · = F (v)
r
= 0} ⊂Pr
C. At v = [1 : v], the affine Jacobian
Df(v)(v) = −Ir is invertible, so the Zariski tangent space TvZ(v) is {0}; hence v is an isolated
point of Z(v), and no irreducible projective subvariety X ⊂Pr
C of dimension k ≥1 containing v
can be contained in Z(v).
We now prove (13) by induction on k := dim X ≥0:
• Base case k = 0: An irreducible 0-dimensional subvariety X ⊂Pr
C is a single point
(deg X = 1), so |V ∩X| ≤1 = 20 deg(X).
• Inductive step (k ≥1): If V ∩X = ∅, (13) is trivial. Otherwise pick v ∈V ∩X. Because
X is irreducible of dimension k ≥1 and v is an isolated point of Z(v), X̸ ⊂Z(v), so there
exists α ∈{1, . . . , r} such that X̸ ⊂H := {F (v)
α
= 0}. By Krull’s principal ideal theorem
and Bézout’s theorem for intersecting an irreducible projective variety with a hypersurface
not containing it [2, Ch. I, Thm. 7.7], every irreducible component Y1, . . . , Ym of X ∩H
has dimension k −1, and
m
X
j=1
deg(Yj) ≤
m
X
j=1
i(X, H; Yj) deg(Yj) = (deg H)(deg X) = 2 deg(X).
Since V ⊂H, we have V ∩X ⊆Sm
j=1(V ∩Yj). Applying the induction hypothesis to each
Yj (and matching Lean Theorem bezout_all_r_inductive_step) yields
|V ∩X| ≤
m
X
j=1
|V ∩Yj| ≤
m
X
j=1
2k−1 deg(Yj) ≤2k−1 · 2 deg(X) = 2k deg(X).
Taking X = Pr
C yields |V | ≤2r unconditionally for every r ≥1 (strict separation dgen(r) < 2r for
all r ≥3 is formalized in Lean Theorem generic_threshold_lt_bezout_cap). Taking X to be
a line (k = 1, deg = 1), a plane (k = 2, deg = 1), or a twisted cubic (k = 1, deg = 3) immediately
gives |V ∩L| ≤2, |V ∩P| ≤4, and |V ∩Ccubic| ≤6.
For the reverse directions in r = 1 and r = 2: when r = 1, d = 2 trivially gives κ = ∥v1−v2∥2 >
0. When r = 2, d ≤4 and no three points collinear means that at every vertex vi the d −1 ≤3
7


1
2
3
4
5
6
Affine embedding dimension r
101
2 × 100
3 × 100
4 × 100
6 × 100
2 × 101
3 × 101
4 × 101
6 × 101
Number of points d = |V| (log scale)
C5 (d = 5)
Q3+ctr (d = 9)
D4 (d = 24)
F4 (d = 48)
Q4 (d = 16)
(a) Generic Threshold vs. All-r Bézout Cap 2r
Generic κ > 0 zone (d ≤(r + 1
2 ) + 1)
Algebraic-variety wedge (M(Qr) survives)
Unconditional κ = 0 zone (d > 2r, all r)
dgen(r) = (r + 1
2 ) + 1
Unconditional Bézout cap 2r (sat. by M(Qr))
Certified κ = 0 (C5, Q3+ctr, D4, F4)
0.00
0.25
0.50
0.75
1.00
1.25
1.50
1.75
2.00
Base length c of isosceles triangle (1, 1, c)
0.0
0.2
0.4
0.6
0.8
1.0
1.2
Exact curvature κcb
BE
Right angle c = √2
Equilateral (1, 5
6)
Right (√2, 1)
Obtuse (1.8, 19
50)
(b) Exact Triangle Law & θ = π/2 Phase Transition
Apex block κapex(1, 1, c)
Base block κbase(1, 1, c)
Global κcb
BE = κsa
BE
Figure 1: (a) Exact generic positivity threshold dgen(r) =
r+1
2
+1 versus the unconditional all-r
Bézout ceiling 2r, showing the algebraic-variety survival wedge populated by affine hypercubes
M(Qr) (r ≥3) and certified zero-curvature obstructions (C5, Q3+center, D4, F4). (b) Exact
curvature law for the isosceles triangle (1, 1, c), displaying the apex and base vertex branches,
the equilateral point (1, 5
6), the acute/obtuse phase transition at right angle c =
√
2, the obtuse
rational benchmark (1.8, 19
50), and collinear collapse as c →2−.
nonzero displacements uj ∈R2 \ {0} have pairwise distinct slopes; since the determinant of three
rank-1 tensors u⊗2
1 , u⊗2
2 , u⊗2
3
in Sym2(R2) ∼= R3 equals det(u1, u2) det(u2, u3) det(u3, u1)̸ = 0,
{u⊗2
j }j̸=i is linearly independent at every vertex, so κcb
BE(LV ) > 0.
Corollary 3.2 (Zero Curvature Collapse of Regular Polygons and Classical Root Systems).
Every regular n-gon Cn ⊂R2 (n ≥5) and every irreducible crystallographic root system Ar
(r ≥2), Br (r ≥2), Cr (r ≥2), Dr (r ≥4), F4, E6, E7, E8, and G2 satisfies
κcb
CM,Λ(LA) = κcb
BE(LA) = κsa
BE(LA) = 0
for every symmetric Kubo–Ando operator mean Λ whose representing function f(t) = Λ(1, t) is
slowly varying at 0+ (in particular Λlog), despite having strictly positive spectral gap λ1(LA) > 0.
Proof. Cn (n ≥5) has n ≥5 coplanar points, and every listed root system contains a rank-2 root
subsystem (A2, B2, or G2, having 6, 8, or 12 coplanar roots in a 2-plane). By Theorem 3.1(iii) (no
five coplanar points) and Remark 2.2, κcb
CM,Λ = κcb
BE = κsa
BE = 0. (Explicit 4-sparse pure-rational
Veronese kernel witnesses for A3, D4, and F4 are certified in cert_4.)
4
Exact Closed-Form Curvature Laws for Canonical Geometries
Using Theorem 2.1(i)–(ii), we now compute exact closed-form curvatures for all four canonical
families of positive-curvature Euclidean configurations.
Theorem 4.1 (Exact Closed-Form Laws for Triangles, Simplices, Cross-Polytopes, and Paral-
lelepipeds). Let LA(X) = −A ◦X with Aij = ∥vi −vj∥2.
(i) General triangle (a, b, c): At each vertex i ∈{1, 2, 3} with adjacent side lengths u, v,
opposite side w, and included angle θ (cos θ = u2+v2−w2
2uv
, sin θ > 0), κ(i) is the smaller root
of the quadratic
sin2 θ κ2 −
u2 + v2 −2uv cos3 θ
κ + u2v2(1 −cos4 θ) = 0.
(14)
In particular:
8


• For a right triangle (θ = π/2), κ(i) = min(u2, v2), and globally κcb
BE = min(u2, v2)
independently of the hypotenuse.
• For an isosceles apex (u = v = L, base c), (14) factors exactly into κ1 = L2(1+cos θ) =
2L2 −c2
2 and κ2 = L2 1+cos2 θ
1+cos θ , with a sharp phase transition at θ = π/2:
κapex(L, L, c) =







L2 1 + cos2 θ
1 + cos θ ,
θ ≤π/2 (acute/right),
L2(1 + cos θ) = 2L2 −c2
2 ,
θ ≥π/2 (right/obtuse).
(15)
(ii) Regular (d −1)-simplex Kd (d ≥2, edge length L):
κcb
BE(LKd) =
1
2 + 1
d

L2.
(16)
(iii) Orthogonal-axis-scaled cross-polytopes O diag(λ1, . . . , λr)βr (2r vertices, r ≥2,
O ∈O(r), λa > 0):
κcb
BE
LO diag(λ)βr
 = min
1≤a≤r min






1
4λ2a
+ λ2
a
4
X
j̸=a
1
λ4
j


−1
, 2λ2
a





.
(17)
In particular, for the regular cross-polytope βr = {±e1, . . . , ±er} (λa = 1, spectral gap
λ1 = 2), κcb
BE(Lβr) = 4
r and κcb
BE(Lβr)/λ1(Lβr) = 2
r →0; for diag(2, 1, 1)β3, κcb
BE = 16
33.
(iv) Affine parallelepiped M(Qr) (2r vertices, r ≥1, M ∈GLr(R), B = M−1, GB =
BBT = (MT M)−1):
κcb
BE(LM(Qr)) =
min
σ∈{0,1}r
1
λmax

Mσ
GB ◦GB
MTσ
,
Mσ := M diag
(−1)σ1, . . . , (−1)σr.
(18)
In particular, an orthogonal box Qr
α=1[0, Lα] has κcb
BE = minα L2
α (unit hypercube Qr: κ = 1
dimension-free), and a unit rhombus with acute angle θ ∈(0, π/2] satisfies
κcb
BE(θ) =
sin4 θ
(1 + cos θ)(1 + cos2 θ),
(19)
attaining exact κ = 1 at θ = π/2 (square Q2) and exact κ = 3
10 at θ = π/3 (60◦rhombus).
Proof. (i) At vertex i, the nonzero 2 × 2 principal block of G(i) is G =
 
u2
uv cos θ
uv cos θ
v2
!
and
G ◦G =
 
u4
u2v2 cos2 θ
u2v2 cos2 θ
v4
!
. Expanding det(G ◦G −κG) = 0 and factoring out u2v2 > 0
yields (u2 −κ)(v2 −κ) −cos2 θ(uv cos θ −κ)2 = 0, which rearranges identically to (14). Setting
cos θ = 0 gives (κ −u2)(κ −v2) = 0; at the acute vertex (u, 0) (with displacements (−u, 0) and
(−u, v)), S = diag(−e1/u, e2/v) interpolates every unit e = (e1, e2) with ∥S∥2
HS ≤max(u−2, v−2)
(and symmetrically at (0, v), or directly via the hereditary subset inequality (8) from the
u × v rectangle), so κcb
BE = min(u2, v2). For u = v = L (scaling L = 1), dividing (14) by
(1 −cos θ) > 0 produces (1 + cos θ)κ2 −2(1 + cos θ + cos2 θ)κ + (1 + cos θ)(1 + cos2 θ) =
((1+cos θ)κ−(1+cos2 θ))(κ−(1+cos θ)) = 0, and (1+cos θ)2 ≤1+cos2 θ ⇐⇒cos θ ≤0 (Lean
Theorems isosceles_apex_exact_factorization and isosceles_acute_obtuse_iff).
(ii) At any vertex of Kd, the nonzero (d −1) × (d −1) block is G =
L2
2 (Id−1 + Jd−1)
and G ◦G =
L4
4 (3Id−1 + Jd−1).
On 1⊥, the eigenvalue ratio is 3L4/4
L2/2
=
3
2L2; on 1, it is
(d+2)L4/4
dL2/2
= (1
2 + 1
d)L2 < 3
2L2 for all d ≥2.
9


(iii) By orthogonal invariance, take O = Ir and consider vertex v0 = λaea (symmetrically
−λaea). The 2r −1 nonzero displacement vectors are u−= −2λaea and u±j = ±λjej −λaea
(j̸ = a). Let e = (e1, . . . , er) ∈Rr be any unit vector and S ∈Sym2(Rr) satisfy ⟨u, Su⟩= ⟨e, u⟩
on all 2r −1 displacements:
• From u−= −2λaea: 4λ2
aSaa = −2λaea =⇒Saa = −ea
2λa .
• From u±j = ±λjej −λaea: λ2
jSjj ∓2λaλjSaj + λ2
aSaa = ±λjej −λaea. Adding and
subtracting the ± equations gives Saj = −ej
2λa and Sjj = −λaea
2λ2
j for all j̸ = a.
All diagonal entries Sjj and row/column-a entries Saj (j̸ = a) are uniquely forced, while the
r−1
2

off-diagonal entries Sjk (j̸ = k, j, k̸ = a) are unconstrained and must be set to 0 to minimize
∥S∥2
HS. Thus the unique minimum-norm interpolant at v0 = λaea is
S(λaea)(e) = −λaea
2
D−2
λ
−
1
2λa
X
j̸=a
ej(eaeT
j + ejeT
a ),
Dλ := diag(λ1, . . . , λr),
(20)
with Hilbert–Schmidt norm squared


S(λaea)(e)


2
HS =

1
4λ2a
+ λ2
a
4
X
j̸=a
1
λ4
j

e2
a +
1
2λ2a
X
j̸=a
e2
j.
Maximizing over ∥e∥= 1 and minimizing over a ∈{1, . . . , r} in (7) yields (17). When λ1 = · · · =
λr = 1, r
4 ≥1
2 for all r ≥2, giving κcb
BE(Lβr) = 4
r. For diag(2, 1, 1)β3, a = 1 gives ( 1
16 + 2)−1 = 16
33
while a = 2, 3 give min(64
33, 2) = 64
33 (Lean Theorem axis_scaled_beta3_exact_16_33).
(iv) Denote the columns of M by m1, . . . , mr and the rows of B = M−1 by bT
1 , . . . , bT
r , so
bT
a mc = δac. At vertex vσ = Pr
a=1 σama (σ ∈{0, 1}r), every displacement u = vσ′ −vσ =
Pr
a=1(σ′
a −σa)ma satisfies bT
a u = σ′
a −σa ∈{0, (−1)σa}. Therefore (bT
a u)2 = (−1)σa(bT
a u)
identically on all 2r vertices! Consequently, for every unit e ∈Rr, the symmetric matrix
S(σ)(e) :=
r
X
a=1
(−1)σa⟨e, ma⟩babT
a
(21)
satisfies ⟨u, S(σ)(e)u⟩= Pr
a=1⟨e, ma⟩(bT
a u) = ⟨e, u⟩on all 2r vertices.
Moreover, S(σ)(e) is
the unique interpolant in Sym2(Rr): any homogeneous quadratic vanishing on vσ′ −vσ for all
σ′ ∈{0, 1}r vanishes on every single-flip edge ±ma (killing all a = c coefficients in the B-basis)
and on every double-flip face diagonal ±ma ± mc (killing all a̸ = c cross terms). Computing its
Hilbert–Schmidt norm squared gives
∥S(σ)(e)∥2
HS =
r
X
a,c=1
(−1)σa+σc⟨e, ma⟩⟨e, mc⟩⟨ba, bc⟩2 = eT Mσ(GB ◦GB)MT
σ e.
Maximizing over ∥e∥= 1 and minimizing over σ ∈{0, 1}r in (7) yields (18). For a unit rhombus
with angle θ, GM =
 
1
c
c
1
!
(c = cos θ), GB =
1
sin2 θ
 
1
−c
−c
1
!
, and GB ◦GB =
1
sin4 θ
 
1
c2
c2
1
!
.
Since Mσ(GB ◦GB)MT
σ is isospectral to DσGMDσ(GB ◦GB) where Dσ = diag((−1)σ1, (−1)σ2),
the worst corner has DσGMDσ =
 
1
|c|
|c|
1
!
, whose maximal eigenvalue on (1, 1)T is (1 + |c|)(1 +
c2)/ sin4 θ, proving (19) (and
3
10 at θ = π/3).
5
Weighted Harmonic-Mean Resolvent Identity and Universal
Kubo–Ando Curvature
We now lift the exact linear Bakry–Émery constants of Theorem 4.1 to the full nonlinear
complete Kubo–Ando gradient estimate GEcb
Λ (κ, ∞) [4, 6, 8] and CMLSI. Recall that for any
10


operator-monotone symmetric Kubo–Ando mean Λ, the associated multiplication operator
on Md(C) ⊗Mk(C) is MΛ(ρ) := Λ(Lρ, Rρ), where Lρ(Y ) = ρY and Rρ(Y ) = Y ρ. By the
Kubo–Ando integral representation, every symmetric Kubo–Ando mean is a positive mixture of
weighted harmonic means
Hs(Lρ, Rρ) :=
(1 −s)L−1
ρ
+ sR−1
ρ
−1
(s ∈(0, 1)),
together with the endpoint arithmetic mean 1
2(Lρ + Rρ) (for which GEcb
am(κ, ∞) is already
identical to κ ≤κcb
BE). Differentiating t 7→e2κt Pr
α=1⟨δα(PtX), MHs(PT−tρ)δα(PtX)⟩at t = 0
shows that GEcb
Hs(κ, ∞) holds if and only if for every k ≥1, every full-rank ρ ∈D+(Cd ⊗Ck),
and every X ∈Md(C) ⊗Mk(C),
BHs(ρ, X) ≥κ AHs(ρ, X),
(22)
where δα := i[Dα ⊗Ik, ·], L := LA ⊗idMk, and
AHs(ρ, X) :=
r
X
α=1

δα(X), Hs(Lρ, Rρ)δα(X)

HS,
BHs(ρ, X) := −Re
r
X
α=1

δα(LX), Hs(Lρ, Rρ)δα(X)

HS + 1
2
r
X
α=1

δα(X), (DHs)ρ[Lρ](δα(X))

HS.
Theorem 5.1 (Weighted Harmonic-Mean Resolvent Identity and Universal Kubo–Ando Equiv-
alence). Let V = {v1, . . . , vd} ⊂Rr with Schur-multiplier generator LA(X) = −A ◦X =
−Pr
α=1[Dα, [Dα, X]].
(i) Exact weighted harmonic-mean resolvent identity: For every k ≥1, every s ∈(0, 1),
every ρ ∈D+(Cd ⊗Ck), and every X ∈Md(C) ⊗Mk(C), set
Yα := Hs(Lρ, Rρ)δα(X),
Zα := ρ−1Yα,
Wα := Yαρ−1,
so that (1 −s)Zα + sWα = δα(X) and ρZα = Wαρ = Yα. Then identically:
AHs(ρ, X) = (1 −s)
r
X
α=1
∥ρ1/2Zα∥2
HS + s
r
X
α=1
∥Wαρ1/2∥2
HS,
(23)
BHs(ρ, X) = (1 −s)
r
X
α,β=1
∥ρ1/2[Dβ ⊗Ik, Zα]∥2
HS + s
r
X
α,β=1
∥[Dβ ⊗Ik, Wα]ρ1/2∥2
HS.
(24)
(ii) Edge-symmetric operator SOS lifting criterion: Suppose that for some κ > 0
there exist linear maps T (i) : Rr×r →Rr (1 ≤i ≤d) with ∥T (i)∥2
HS→ℓ2 ≤κ−1 such that
the r × r edge matrices Lleft
ij
:= −T (i) · (vi −vj) and Lright
ij
:= +T (j) · (vi −vj) (where
(T · u)αγ := Pr
β=1 Tα;βγuβ) satisfy
Lleft
ij
= Lright
ij
=: Lij
and
Lij(vi −vj) = vi −vj
∀1 ≤i̸ = j ≤d.
(25)
Then LA satisfies GEcb
Λ (κ, ∞) for every symmetric Kubo–Ando operator mean Λ, and
hence CMLSI(LA) ≥2κ. Moreover, condition (25) is Aff(r, R)-invariant.
(iii) Exact complete Kubo–Ando curvature and CMLSI for canonical polytopes: For
every affine parallelepiped M(Qr) (r ≥1, M ∈GLr(R)), every orthogonal-axis-scaled
cross-polytope O diag(λ1, . . . , λr)βr (r ≥2, O ∈O(r), λa > 0), every regular simplex Kd
(d ≥2), and every orthogonal Cartesian product of such configurations, every symmetric
Kubo–Ando operator mean Λ satisfies GEcb
Λ (κcb
BE(LV ), ∞) and CMLSI(LV ) ≥2 κcb
BE(LV );
moreover, whenever f(t) = Λ(1, t) is slowly varying at 0+ (including Λlog),
κcb
CM,Λ(LV ) = κcb
BE(LV ) = κsa
BE(LV ).
(26)
11


In particular, κcb
CM,Λ(Lβr) = 4
r (CMLSI ≥8
r) for all r ≥2, κcb
CM,Λ(Ldiag(2,1,1)β3) = 16
33
(CMLSI ≥32
33), and for the 60◦unit rhombus κcb
CM,Λ =
3
10 (CMLSI ≥3
5). Furthermore,
for any general sheared affine cross-polytope M(βr) (r ≥3, M ∈GLr(R)), Aff(r, R)-
transport yields an explicit strictly positive universal bound GEcb
Λ (κSOS(M(βr)), ∞) with
κSOS(M(βr)) := min1≤a≤r ∥M ◦T (ea)
βr
◦(M−1 ⊗M−1)∥−2
HS→ℓ2 ≥4
rσmin(M)4/σmax(M)2 > 0.
Proof. (i) Since δα(X) = (1 −s)Zα + sWα and Yα = ρZα = Wαρ, we have
AHs(ρ, X) =
X
α
Tr
((1 −s)Zα + sWα)∗Yα
 = (1 −s)
X
α
Tr(Z∗
αρZα) + s
X
α
Tr(W ∗
αWαρ),
proving (23). Differentiating Hs(ρ)−1Hs(ρ) = id along Lρ yields
(DHs)ρ[Lρ] = Hs(ρ)

(1 −s)L−1
ρ LLρL−1
ρ
+ sR−1
ρ RLρR−1
ρ

Hs(ρ).
Applying this to δα(X) and using L∗= L gives
1
2
X
α

δα(X), (DHs)ρ[Lρ](δα(X))
 = 1
2
X
α
h
(1 −s) Tr
ρ L(ZαZ∗
α)
 + s Tr
ρ L(W ∗
αWα)
i
.
For the first term of BHs, since L commutes with δα for every Schur multiplier (δα(LX) =
L(δαX) = (1 −s)L(Zα) + sL(Wα)), substituting Yα = ρZα = Wαρ gives
−Re
X
α
⟨L(δαX), Yα⟩= −Re
X
α
h
(1 −s) Tr
ρ ZαL(Zα)∗ + s Tr
ρ L(Wα)∗Wα
i
.
Adding the two pieces produces (1 −s) P
α Tr(ρ Γ(k)
1 (Z∗
α, Z∗
α)) + s P
α Tr(ρ Γ(k)
1 (Wα, Wα)). Since
Γ(k)
1 (W, W) = Pr
β=1[Dβ ⊗Ik, W]∗[Dβ ⊗Ik, W] and Γ(k)
1 (Z∗, Z∗) = Pr
β=1[Dβ ⊗Ik, Z][Dβ ⊗Ik, Z]∗
for commuting Hermitian Dβ, this is identically (24).
(ii) Define the single linear operator R : (Md(C) ⊗Mk(C))r →(Md(C) ⊗Mk(C))r entrywise
across the d × d blocks (i, j) (with Lii := 0) by
(R(b)α)ij :=
r
X
γ=1
(Lij)αγ(bγ)ij
(1 ≤i, j ≤d).
By (25), R(δX)α = δα(X) identically, and R admits both the left-projection and right-projection
factorizations (Pi := |i⟩⟨i| ⊗Ik, eDβ := Dβ ⊗Ik):
R(b)α = −
d
X
i=1
Pi
r
X
β,γ=1
T (i)
α;βγ[ eDβ, bγ] = +
d
X
j=1
r
X
β,γ=1
T (j)
α;βγ[ eDβ, bγ]Pj.
Using the left-projection factorization for W and orthogonality PiPi′ = δii′Pi together with
(T (i))∗T (i) ≤κ−1Ir2 gives the exact operator inequality
r
X
α=1
R(W)∗
αR(W)α ≤1
κ
d
X
i=1
r
X
β,γ=1
Pi[ eDβ, Wγ]
∗Pi[ eDβ, Wγ]
 = 1
κ
r
X
β,γ=1
[ eDβ, Wγ]∗[ eDβ, Wγ].
Completing the square (matching Lean Theorem kubo_ando_sos_scalar_core) yields
r
X
α,β=1
[ eDβ, Wα]∗[ eDβ, Wα] −κ
r
X
α=1
W ∗
αWα ≥κ
r
X
α=1
R(W)∗
αR(W)α −W ∗
αWα

= κ
r
X
α=1
Wα −R(W)α
∗Wα −R(W)α

−κ
r
X
α=1

W ∗
α(Wα −R(W)α) + (Wα −R(W)α)∗Wα

.
12


Multiplying by ρ and taking trace (using ρW ∗
α = Y ∗
α ) gives
X
α,β
∥[ eDβ, Wα]ρ1/2∥2
HS −κ
X
α
∥Wαρ1/2∥2
HS ≥−2κ Re
X
α
Tr
Y ∗
α (Wα −R(W)α)
.
(27)
Symmetrically, applying the right-projection factorization to Z and using PjP ∗
j′ = PjPj′ = δjj′Pj
together with (T (j))∗T (j) ≤κ−1Ir2 gives the mirror-image operator inequality
r
X
α=1
R(Z)αR(Z)∗
α ≤1
κ
r
X
β,γ=1
[ eDβ, Zγ][ eDβ, Zγ]∗.
Completing the square on ZαZ∗
α, multiplying by ρ, and taking trace (using Z∗
αρ = Y ∗
α ) yields
X
α,β
∥ρ1/2[ eDβ, Zα]∥2
HS −κ
X
α
∥ρ1/2Zα∥2
HS ≥−2κ Re
X
α
Tr
Y ∗
α (Zα −R(Z)α)
.
(28)
Adding (1 −s) × (28) to s × (27) and using (23)–(24) produces
BHs(ρ, X) −κ AHs(ρ, X) ≥−2κ Re
r
X
α=1
Tr

Y ∗
α
δα(X) −R(δX)α

= 0,
because (1−s)Zα +sWα = δα(X) and R(δX)α = δα(X) identically! Thus GEcb
Hs(κ, ∞) holds for
every s ∈(0, 1), hence GEcb
Λ (κ, ∞) holds for every symmetric Kubo–Ando mean Λ by integral
representation, and CMLSI(LA) ≥2κ follows from [6, 8]. Under v 7→Mv + t (M ∈GLr(R)),
setting T (i)
M(V ) := M◦T (i)
V ◦(M−1⊗M−1) transforms both Lleft
ij
and Lright
ij
to MLijM−1, preserving
(25) identically (with operator norm ∥T (i)
M(V )∥HS→ℓ2 ≤∥M∥∥M−1∥2∥T (i)
V ∥HS→ℓ2).
(iii) Affine parallelepipeds M(Qr): From (21), define T (σ) via (T (σ))∗e = S(σ)(e), i.e. T (σ)
α;βγ =
Pr
a=1(−1)σama,αba,βba,γ. Then ∥T (σ)∥2
HS→ℓ2 = λmax(Mσ(GB ◦GB)MT
σ ) ≤κcb
BE(LM(Qr))−1. On
every edge (vσ, vσ′), since bT
a (vσ−vσ′) = σa−σ′
a, the Boolean identity −(1−2σa)(σa−σ′
a) = +(1−
2σ′
a)(σa−σ′
a) = (σa−σ′
a)2 ∈{0, 1} (Lean Theorem parallelepiped_universal_edge_symmetry)
gives
Lleft
σ,σ′ = Lright
σ,σ′ =
X
a:σa̸=σ′a
mabT
a ,
which reproduces vσ −vσ′ identically. Thus (ii) applies sharply with κ = κcb
BE(LM(Qr)).
Cross-polytopes O diag(λ)βr and sheared M(βr): For regular βr = {±e1, . . . , ±er}, define
T (±ea)
βr
from (20) (λa = 1, having ∥T (±ea)
βr
∥2
HS→ℓ2 = r
4 = κcb
BE(Lβr)−1). Direct evaluation of
−T (vi)
βr
· (vi −vj) and +T (vj)
βr
· (vi −vj) yields the identical symmetric matrices
Lσaea,−σaea = Ir,
Lσaea,σbeb = 1
2

Ir −σaσb(eaeT
b + ebeT
a )

(a̸ = b),
both reproducing vi−vj identically (Lean Theorem cross_polytope_edge_reproduction). Now
apply the Aff(r, R)-transport T (vi)
M(βr) := M ◦T (M−1vi)
βr
◦(M−1⊗M−1). By (ii), T (vi)
M(βr) satisfies (25)
for every M ∈GLr(R), proving the strictly positive universal bound GEcb
Λ (κSOS(M(βr)), ∞) with
κSOS(M(βr)) ≥4
rσmin(M)4/σmax(M)2 > 0. Crucially, whenever M = ODλ (O ∈O(r), Dλ =
diag(λ1, . . . , λr)), the adjoint (T (Oλaea)
ODλβr )∗e = OD−1
λ S(ea)
βr (DλOT e)D−1
λ OT coincides identically
with the unique minimum-norm interpolant (20) (because D−1
λ
preserves the zero off-diagonal
(j, k)-block for j, k̸ = a), so ∥T (Oλaea)
ODλβr ∥−2
HS→ℓ2 = κ(Oλaea)(ODλβr) and (ii) attains the exact
constant κcb
BE(LODλβr)! (In contrast, for non-orthogonal sheared M ∈GLr(R) with r ≥3,
M−T SβrM−1 mixes the
r−1
2
 free off-diagonal entries of S with the constrained entries, so
κSOS(M(βr)) can lie strictly below κcb
BE(LM(βr)).)
13


Regular simplices Kd (self-contained proof) and orthogonal products: By scaling, set L = 1,
so LKd = Ediag −id with Pj := |j⟩⟨j| ⊗Ik, Ediag(Z) := Pd
j=1 PjZPj, and derivation map
T : Mdk(C) →Mdk(C)d, (TX)α :=
i
√
2[Pα, X]. For any X ∈Mdk(C), write X = N + Y
with N = Ediag(X) and Y = X −N ∈ker Ediag, so TX = TY , PtX = N + e−tY , and
Ptρ = (1−e−t)ρfix +e−tρ where ρfix := Ediag(ρ). Using the Weyl-clock unitary average Ediag(Z) =
1
dZ + 1
d
Pd−1
m=1 UmZU∗
m (Um := Pd
j=1 e2πimj/dPj), Ediag(Y ) = 0 gives 1
dY = −1
d
Pd−1
m=1 UmY U∗
m.
By Cauchy–Schwarz on the (d −1)-term sum,
1
d2 Tr(ρY Y ∗) ≤d −1
d2
d−1
X
m=1
Tr(ρUmY Y ∗U∗
m) = d −1
d

Tr(ρfixY Y ∗) −1
d Tr(ρY Y ∗)

,
which rearranges to Tr(ρY Y ∗) ≤(d −1) Tr(ρfixY Y ∗) (and symmetrically Tr(ρY ∗Y ) ≤(d −
1) Tr(ρfixY ∗Y )). Expanding 1
2
Pd
α=1 Tr(ρ[Pα, Y ][Pα, Y ]∗) using P
α Pα = I and Ediag(Y ) = 0
gives
⟨TX, L⊕d
ρ TX⟩= 1
2 Tr(ρfixY Y ∗) + 1
2 Tr(ρY Y ∗) ≤d
2 Tr(ρfixY Y ∗) ≤d
2⟨X, LρfixX⟩HS
(since Tr(ρfixNY ∗) = Tr(ρNEdiag(Y ∗)) = 0), and identically T ∗R⊕d
ρ T ≤d
2Rρfix on all of Mdk(C).
Moreover, because ρfix commutes with every Pα, evaluating in the eigenbasis of ρfix yields
AΛ(ρfix, Y ) = 1
2
Pd
α=1⟨[Pα, Y ], Λ(Lρfix, Rρfix)[Pα, Y ]⟩= ⟨Y, Λ(Lρfix, Rρfix)Y ⟩HS (each off-diagonal
block (j, l) with j̸ = l appears in exactly two commutators α ∈{j, l}). By Ando’s transformer
inequality T ∗Λ(A, B)T ≤Λ(T ∗AT, T ∗BT) and monotonicity/homogeneity of Λ [3], AΛ(ρ, Y ) ≤
d
2AΛ(ρfix, Y ), i.e. AΛ(ρfix, Y ) ≥2
dAΛ(ρ, Y ). By joint concavity of Λ and weighted AM–GM,
AΛ(Ptρ, Y ) ≥

(1 −e−t) 2
d + e−t
AΛ(ρ, Y ) ≥e−(1−2/d)tAΛ(ρ, Y ),
so AΛ(ρ, PtX) = e−2tAΛ(ρ, Y ) ≤e−2( 1
2 + 1
d)tAΛ(Ptρ, X) for all t ≥0, proving GEcb
Λ (1
2 + 1
d, ∞)
completely self-containedly (cf. [10]). Finally, since GEcb
Λ tensorizes under commuting sums
LV1×V2 = LV1 ⊗id + id ⊗LV2 with constant min(κ1, κ2) [6], combining this with Theorem 2.1(iv)
and Remark 2.2 establishes (26).
6
Discussion and Open Problems
Our results reveal a striking structural contrast within noncommutative optimal transport. While
convex sums of non-commuting conditional expectations exhibit discontinuous negative curvature
jumps and 3
2-ancilla amplification [11], commuting-derivation Schur-multiplier semigroups exhibit
universal zero entanglement drop (κsa
BE = κcb
BE) and rigid algebraic-geometric constraints governed
by Veronese interpolation and an unconditional all-dimension Bézout cap |V | ≤2r. Even among
non-product geometries, the edge-symmetric operator SOS of Theorem 5.1(ii) lifts sharp Bakry–
Émery curvature to all Kubo–Ando means and CMLSI on every affine parallelepiped M(Qr)
and every orthogonal-axis-scaled cross-polytope O diag(λ)βr (while yielding strictly positive
lower bounds on all sheared cross-polytopes M(βr)).
Two crisp open problems remain:
Open Problem 1. Universal Kubo–Ando Equivalence for Arbitrary Schur Multi-
pliers: Does GEcb
Λ (κcb
BE(LA), ∞) (and hence κcb
CM,Λ(LA) = κcb
BE(LA) for Λ
slowly varying at 0+) hold for every finite Euclidean point configuration
V ⊂Rr—including non-edge-symmetric configurations such as obtuse or
scalene triangles, generic quadrilaterals, and sheared affine cross-polytopes
M(βr) (r ≥3)? Exhaustive numerical falsification across 20 random tri-
angles and quadrilaterals (> 2,400 near-boundary states and 120 BFGS
14


2
3
4
5
6
7
8
9
10
Dimension parameter r (or simplex order d)
0.0
0.2
0.4
0.6
0.8
1.0
1.2
1.4
Curvature-to-gap ratio κcb
CM, Λ/λ1
β3 octahedron (2
3)
β4 16-cell (1
2)
(a) Universal Kubo–Ando Curvature-to-Gap Scaling
Hypercubes Qr: κ/λ1 = 1 (Kubo–Ando exact)
Regular simplices Kd: κ/λ1 = 1
2 + 1
d (Kubo–Ando exact)
Cross-polytopes βr: κ/λ1 = 2
r (Kubo–Ando exact)
Root systems Ar (r ≥2), D4, F4 & Cn (n ≥5): κ/λ1 = 0
10
20
30
40
50
60
70
80
90
Unit rhombus acute angle θ (degrees)
0.0
0.2
0.4
0.6
0.8
1.0
Exact curvature κcb
CM, Λ = κcb
BE
Square Q2 (90 ∘, κ = 1)
60 ∘ rhombus (κ = 3
10, CMLSI ≥3
5)
Collinear collapse θ →0 ∘
(b) Exact Non-Product Skew Rhombus Kubo–Ando Law
Exact Kubo–Ando law κcb
CM, Λ(θ) =
sin4 θ
(1 + cos θ)(1 + cos2 θ)
Zero-float Kubo–Ando SOS certified
Figure 2: (a) Exact universal Kubo–Ando curvature-to-gap ratios κcb
CM,Λ/λ1 across canonical
families: dimension-free 1 for hypercubes Qr,
1
2 + 1
d for regular simplices Kd,
2
r →0 for
cross-polytopes βr, and exact 0 for classical root systems Ar (r ≥2), D4, and F4. (b) Exact
Kubo–Ando curvature κcb
CM,Λ(θ) = sin4 θ/((1 + cos θ)(1 + cos2 θ)) for the non-product skew unit
rhombus, interpolating smoothly from the square Q2 (κ = 1) through the 60◦rhombus (κ = 3
10,
CMLSI ≥3
5) to collinear collapse as θ →0+.
optimizations under H0.5 and H0.15, plus ancilla k = 2 checks) found zero
violations (min BHs/(κcb
BEAHs) = 1.000012), strongly suggesting an affir-
mative answer, likely via a refined non-symmetric coupling of Lleft
ij
and
Lright
ij
.
Open Problem 2. Rigidity of Extremal 2r-Point Configurations (r ≥3): Theorem 3.1(iii)
proves |V | ≤2r unconditionally for every r ≥1, saturated by affine hyper-
cubes M(Qr). For r = 2, every 4-point configuration in general position
satisfies κcb
BE > 0; for r ≥3, is every 2r-point configuration in Rr with
κcb
BE > 0 necessarily an affine hypercube M(Qr), or do non-parallelepiped
complete intersections of r quadrics in Rr survive at the Bézout maximum
|V | = 2r?
7
Layered Verification Architecture
To maintain a transparent epistemic boundary, our paper-level analytic and algebraic-geometric
proofs are backed by two independent machine-checked verification layers available in the public
MIT repository https://github.com/lluiseriksson/schur-multiplier-ricci-hadam
ard-bezout: Layer 1 (17 standalone Init-only Lean 4.36.0 theorems) mechanizes the scalar
algebraic, polynomial, and combinatorial cores, while Layer 2 (an AST-audited pure-Fraction
Python verifier) checks the exact rational matrix LDLT PSD, Kubo–Ando operator SOS,
resolvent, and root-system kernel certificates over Q.
• Layer 1 (lean/SchurMultiplierRicci.lean): 17 standalone zero-Mathlib (Init-only)
Lean 4.36.0 theorems compiling cleanly under lean -DwarningAsError=true with 0 sorry,
0 warnings, 0 native_decide, and no custom axioms.
• Layer 2 (verify/verify_zero_float.py): Pure Python standard library (fractions.
Fraction only; zero floating-point literals or numeric libraries, passing its own AST
self-audit ZERO_FLOAT_AST_CLEAN), executing 5 exact matrix/polynomial suites (cert_1–
cert_5) and generating the deterministic certificate verify/c11_exact_certificate.json
with
15


Result
Analytic Proof (Paper)
Layer 1 (Lean 4.36.0,
scalar cores)
Layer 2 (Zero-Float
Python, exact matrices)
Thm 2.1
(Hadamard–
Gram & zero
drop)
All d ≥2, V ⊂Rr,
Hilbert-space duality,
subsets & products
schur_polarization_
component, schur_gamma2_
hadamard_square
cert_1 & cert_5: full d4
basis audit, rank-2 unassisted
witnesses, K3 × Q1 prisms &
5-base pyramid
Thm 3.1 &
Cor 3.2 (All-r
Bézout & roots)
Aff(r, R), generic r+1
2

+ 1,
inductive
|V ∩X| ≤2dim X deg X
collinear_veronese_
obstruction, generic_
threshold_lt_bezout_cap,
bezout_all_r_inductive_
step
cert_4: rational kernel
witnesses (C5, twisted cubic
d = 7 vs 6, Q3+ctr,
A3, D4, F4, d = 7 vs 8)
Thm 4.1
(Triangles &
polytopes)
Exact (a, b, c) quadratic,
Kd, O diag(λ)βr, M(Qr),
rhombus
9 scalar theorems
(isosceles_*, triangle_*,
regular_simplex_*, cross_
polytope_*, axis_scaled_*,
rhombus_60_*)
cert_2 & cert_3: LDLT
PSD + nullspace witnesses
(K2–K8, β2–β6, diag(2, 1, 1)β3,
Q1–Q4, 60◦rhombus
3
10)
Thm 5.1
(Resolvent &
Kubo–Ando
SOS)
All s ∈(0, 1), ancilla Mk,
all M(Qr), O diag(λ)βr,
Kd, products
parallelepiped_universal_
edge_symmetry, cross_
polytope_edge_
reproduction, kubo_ando_
sos_scalar_core
cert_2 & cert_3: exact
resolvent (diff = 0 at
s = 1
2, 1
3), full LDLT
Kubo–Ando SOS on β2–β4,
diag(2, 1, 1)β3, 60◦rhombus,
M2(Q2), M3(Q3)
Table 1: Layered epistemic verification boundary separating paper-level analytic/algebraic-
geometric proofs, standalone Init-only Lean 4.36.0 scalar core theorems (17/17 passing
-DwarningAsError=true, 0 sorry, 0 native_decide), and AST-audited pure-Fraction Python
matrix certificates (ZERO_FLOAT_AST_CLEAN).
master_sha256 = acb0c9a17aadc77601873e20ae79bc8724bef9ae829e02ae16a0d748c381f4a4.
In particular, cert_2 certifies exact κcb
CM,Λ = 16
33 and the full 18 × 18 rational Kubo–
Ando operator SOS for diag(2, 1, 1)β3, while cert_3 verifies the exact 8 × 8 rational
Kubo–Ando operator SOS for the 60◦unit rhombus (κ =
3
10, via GM-congruence over
Q), tight rational curvature brackets 6679
4096 ≤κcb
CM,Λ(M2(Q2)) ≤3347
2048 for M2 =
 
2
1
0
2
!
and 4399
4096 ≤κcb
CM,Λ(M3(Q3)) ≤2207
2048 for M3 =



2
1
0
0
2
1
0
0
2


, and the exact resolvent identity
BHs −Bres = 0 at s ∈{ 1
2, 1
3} on a non-commuting rational density matrix ρ ∈M3(Q)
(verifying BHs/AHs ≥18 on the (5, 5, 8) integer triangle).
References
[1] I. J. Schoenberg, Metric spaces and positive definite functions, Trans. Amer. Math. Soc. 44
(1938), 522–536.
[2] R. Hartshorne, Algebraic Geometry, Graduate Texts in Mathematics 52, Springer-Verlag,
New York, 1977.
[3] F. Kubo and T. Ando, Means of positive linear operators, Math. Ann. 246 (1980), 205–224.
[4] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[5] N. Datta and C. Rouzé, Relating relative entropy, optimal transport and Fisher information:
a quantum HWI inequality, Ann. Henri Poincaré 21 (2020), 2115–2150.
16


[6] M. Wirth and H. Zhang, Complete gradient estimates of quantum Markov semigroups,
Comm. Math. Phys. 387 (2021), 761–791.
[7] L. Gao and C. Rouzé, Complete entropic inequalities for quantum Markov chains, Arch.
Ration. Mech. Anal. 245 (2022), 183–238.
[8] F. Münch, M. Wirth, and H. Zhang, Complete Ricci curvature bounds for quantum Markov
semigroups, arXiv:2402.07855 (2024).
[9] L. Eriksson, Exact complete and PPT entropic Ricci curvature of quantum depolarizing semi-
groups, universal conserved-weight boundary linearization, and non-tracial Gibbs curvature
laws, AIRR.SCIENCE ARR-2026-22F89RHN339RRRCD v1 (2026).
[10] L. Eriksson, Exact complete entropic Ricci curvature of all finite-dimensional conditional
expectations, entanglement-drop dichotomy, and bound-entanglement breaking of PPT
collapse, AIRR.SCIENCE ARR-2026-162R2GHEFM9ZG8S4 v1 (2026).
[11] L. Eriksson, Universal negative curvature jumps, Popa commuting-square protection, and
exact 3
2-ancilla amplification for sums of quantum conditional expectations, AIRR.SCIENCE
ARR-2026-19FNZZM8CH9RBRVW v1 (2026).
17
