# Universal Derivative Collapse of Higher Hook Immanants on Symmetric Association Schemes, the Two-Integer Separation Law for Strongly Regular Graphs, Critical 4-Regular 2-Factor Obstructions, and Exact Phi_6/Phi_7 Resolutions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-10P0H93CS38VEVKG/](https://airr.science/papers/ARR-2026-10P0H93CS38VEVKG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-10P0H93CS38VEVKG/ARR-2026-10P0H93CS38VEVKG-v2.pdf](https://airr.science/papers/ARR-2026-10P0H93CS38VEVKG/ARR-2026-10P0H93CS38VEVKG-v2.pdf)
- **AIRR Identifier:** `ARR-2026-10P0H93CS38VEVKG` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Hook immanantal polynomials, Symmetric association schemes, Bose-Mesner algebra, Strongly regular graphs, Chang graphs, Doob graphs, Steiner triple systems, 2-factor decompositions
- **AIRR-RATING-1.4 Screening:** 5.90/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202610p0h93cs38vevkg.v2](https://n2t.net/ark:/77985/a1arr202610p0h93cs38vevkg.v2)

## How to Cite

> Lluis Eriksson (2026). Universal Derivative Collapse of Higher Hook Immanants on Symmetric Association Schemes, the Two-Integer Separation Law for Strongly Regular Graphs, Critical 4-Regular 2-Factor Obstructions, and Exact Phi_6/Phi_7 Resolutions. AIRR.SCIENCE, ARR-2026-10P0H93CS38VEVKG (v2). https://airr.science/papers/ARR-2026-10P0H93CS38VEVKG/

```bibtex
@article{arr_2026_10p0h93cs38vevkg,
  author  = {Lluis Eriksson},
  title   = {{Universal Derivative Collapse of Higher Hook Immanants on Symmetric Association Schemes, the Two-Integer Separation Law for Strongly Regular Graphs, Critical 4-Regular 2-Factor Obstructions, and Exact Phi_6/Phi_7 Resolutions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-10P0H93CS38VEVKG (v2)},
  url     = {https://airr.science/papers/ARR-2026-10P0H93CS38VEVKG/},
}
```

## Abstract

Upgrades ARR-2026-10P0H93CS38VEVKG v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OV91HigherHookBoseMesnerCollapse.lean, 132/132 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ov91.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-10P0H93CS38VEVKG v2 [math.CO] 2026-12-08 · arr:version:ed5e72e1-2a66-42f2-a9c

Universal Derivative Collapse of Higher Hook
Immanants on Symmetric Association Schemes, the
Two-Integer Separation Law for Strongly Regular
Graphs, Critical 4-Regular 2-Factor Obstructions, and
Exact Φ6/Φ7 Resolutions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026
Abstract
For an n-vertex simple graph G and matrix M (G) ∈ {L(G), A(G), Q(G)}, the k-th hook
Pn
(n,k)
immanantal polynomial is Φk (M (G), x) := d(k,1n−k ) (xIn − M (G)) = j=0 cj
(M (G)) xn−j .
Earlier work (ARR-2026-6KEQVHJ0DK9H3832) proved that every pair of co-parameter strongly regular graphs (SRGs) is blind to Φ1 , . . . , Φ4 across L, A, Q and separated at Φ5 by −24 ∆N (K4 )(x−
µ)(x − θ1 )m1 −4 (x − θ2 )m2 −4 , leaving open higher hooks (Φ6 , Φ7 ), Chang2 versus Chang3 , higherdiameter association schemes, and the combinatorial law governing higher-order Möbius weights.
Here we establish the general structural law governing every hook order m ≥ 4:
1. Universal Derivative Collapse and Two-Integer SRG Separation Law (Theorem 2.1): For any two D-class symmetric association schemes sharing intersection numbers pkij whose (m − 1)-vertex relation-colored induced profiles coincide (m ≥ 2), the
(ε)

(ε)

m-subset Jacobi difference ∆Tm (y, α, β1 , . . . , βD ) (ε ∈ {+1, −1}) satisfies ∂y ∆Tm ≡ 0
(ε)
and ∂α ∆Tm ≡ 0 identically. For primitive SRGs (D = 2, m ≥ 4), rank-1 linear(ε)
ity in γJ forces ∆Tm = εm β m−1 (Cm β + Dm γ) with two pair-dependent integer invariants (Cm (G1 , G2 ), Dm (G1 , G2 )) ∈ Z2 , collapsing all three differences ∆Φm+1 (M, x) (M ∈
{L, A, Q}) to degree-≤ (n − 2m) factored polynomials (first possible differing top-degree(n,m+1)
indexed coefficient ∆c2m
= (−1)m Cm ) and forcing ∆Φm+1 ≡ 0 whenever min(m1 , m2 ) ≤
m − 2.
2. Universal Support Obstruction and Critical 4-Regular 2-Factor Law (Theo(ε)
rem 3.1): In the Boolean-lattice Möbius basis ΣH0 , every m-vertex graph H0 with ∆(H0 ) ≥ 5,
e(H0 ) > 2m (including every clique Km for m ≥ 6), or a degree-4 vertex lying on no cy(ε)
cle (such as K1,4 ) satisfies ΣH0 ≡ 0. At the critical 4-regular boundary e(H0 ) = 2m,
(ε)

ΣH0 = εm β m D2 (H0 ) counts signed ordered decompositions of E(H0 ) into two oriented
2-factors, yielding K5 7→ 48εβ 5 , K2,2,2 7→ −48β 6 , C7 7→ 64εβ 7 , K3 □K3 7→ 32εβ 9 , exact sign
cancellations D2 = 0 on C4 ∪ C3 , K4,4 , Q3 , and cubic8 (K3 = 1), and the bipartite m = 10
non-vanishing witness D2 (K5,5 − M ) = −384 ̸= 0.
3. Direct δ ≤ 2 Vanishing, Exact Realized Dimension dim V5SRG = 3, and Exact Φ6 /Φ7
Resolutions (Proposition 4.1 and Theorems 4.3–4.4): A direct labeled-embedding
δ≥3
argument proves ∆Nsub (H0 ) = 0 for every δ(H0 ) ≤ 2 and dim VmSRG ≤ dim Vmlin = |Gm
|.
Four explicit 2-transversal Seidel-switched 6 × 6 Latin square graphs in SRG(36, 15, 6, 6)
sharing N (K4 ) = 253 realize full rank dim V5SRG = 3 (det = 16 ̸= 0), including a pure
D5 = 0, C5 = −96 witness. At m = 5, C5 = 16 ∆Nsub (W4 ) + 48 ∆N (K5 ) and D5 =
24 ∆Nsub (K5 − e); two explicit 2-Pasch-switch STS(15) designs in SRG(35, 16, 6, 8) share
all 11 four-vertex profiles (N (K4 ) = 224, blind for Φ1 , . . . , Φ5 across L, A, Q) and separate
at Φ6 via 192(3x − 20)(x − 14)15 (x − 20)9 . At m = 6, only 7 of 156 classes have nonzero

1


Möbius weights, resolving Chang2 versus Chang3 (SRG(28, 12, 6, 4), blind for k ≤ 6) at Φ7
with (C6 , D6 ) = (1728, 1440) and ∆Φ7 (L, x) = 576(3x − 10)(x − 8)(x − 14)14 .
4. Diameter-3 Association Scheme Separation: Doob(64) vs. H(3, 4) (Theorem 5.1):
Doob(64) = Shrikhande□K4 and H(3, 4) = K4□3 share Φ1 , . . . , Φ4 across L, A, Q (12 iden(ε)
tities), while at Φ5 all 46 four-vertex
distance-profile differences collapse to ∆T4 =

192 4β1 (β1 − β2 )3 + 3(β2 − β3 )4 , yielding exact degree-56 separation polynomials across
L, A, Q.
A standalone zero-import Lean 4.36.0 formalization (132 audited theorems, zero sorry, zero
Classical.choice) certifies the permutation cycle-cover obstruction for arbitrary m, the
arbitrary-n Bose–Mesner SRG matrix algebra and L/A/Q resolvents, the m = 5 Booleanlattice Möbius laws (including direct 16-subset K1,4 vanishing and S5 -orbit partition certificates),
the critical 4-regular D2 values for m ≤ 7, and the Doob(64) L, A, Q Bose–Mesner resolvents and
pole3 -cancellation identities, paired with a pure-stdlib zero-float Python suite (AST (0,0,0)).

1

Introduction

Let G = (V, E) be an n-vertex simple graph with adjacency matrix A(G), Laplacian L(G) =
D(G) − A(G), and signless Laplacian Q(G) = D(G) + A(G). For each hook partition λk = (k, 1n−k )
(1 ≤ k ≤ n), the k-th hook immanantal polynomial is
Φk M (G), x := d(k,1n−k ) xIn − M (G) =


X


χ(k,1n−k ) (σ)

n
Y

(xIn − M (G))i,σ(i) ,

i=1

σ∈Sn

interpolating between the characteristic polynomial Φ1 = det and the permanental polynomial
Φn = perm [11, 13]. Immanantal polynomials have long been investigated as finer spectral invariants
for distinguishing cospectral graphs [16, 10, 4, 17, 9]. Throughout, we index the polynomial
coefficients from the top degree downward:
Φk M (G), x =


n
X
(n,k)

cj


M (G) xn−j


j=0

n−1 
,
k−1
!

(n,k)
c0
=

(1)

and for any two n-vertex graphs G1 , G2 we write ∆Φk (M, x) := Φk (M (G1 ), x) − Φk (M (G2 ), x) and
(n,k)
(n,k)
(n,k)
∆cj
:= cj (M (G1 )) − cj (M (G2 )). By the hook-subset generating identity [13],
(1 + u)

n−1
X

d(n−r,1r ) (M ) ur =

r=0

setting Fn−j (M ) :=

X

u|S| det(M [S]) perm(M [S c ]),

S⊆[n]

c
|S|=j perm(M [S]) det(M [S ]) gives

P

Φk (M, x) =

k−1
X

(−1)k−1−j Fn−j (xIn − M )

(1 ≤ k ≤ n).

(2)

j=0

Strongly regular graphs and symmetric association schemes [1, 6, 2, 3] provide the canonical
families of cospectral non-isomorphic graphs [15, 5, 14, 7, 12]. In our companion study [8] (ARR-2026-6
KEQVHJ0DK9H3832), combining (2) with Jacobi’s complementary minor formula and a 64-subgraph K4
(±)
finite-difference identity ΣK4 (y, α, β, γ) = −24β 3 (β + γ) revealed a Bose–Mesner obstruction: every
pair of primitive strongly regular graphs sharing SRG(n, d, λ, µ) has identical Φ1 , Φ2 , Φ3 , Φ4 across
L, A, Q, while at k = 5, ∆Φ5 (L, x) = −24 ∆N (K4 )(x − µ)(x − θ1 )m1 −4 (x − θ2 )m2 −4 . Furthermore,
the non-isomorphic Chang graphs Chang2 and Chang3 (SRG(28, 12, 6, 4)) share all 34 five-vertex
induced profiles and therefore coincide on all six hooks Φ1 , . . . , Φ6 across L, A, Q. That work left
open three foundational questions (Open Problem 2 of [8]):
1. Why did all dependence on both the diagonal parameter y and the diagonal resolvent coefficient
(±)
α vanish identically in ΣK4 , and does an analogous collapse persist for arbitrary hook order
m ≥ 4 and higher-diameter association schemes?
2


2. What governs Φ6 and Φ7 on strongly regular graphs, and does Φ7 separate Chang2 from Chang3 ?
3. What is the combinatorial law behind the K4 coefficient −24 as m grows?
In this paper, we resolve Questions 1 and 2 in full, and resolve Question 3 in closed form for all
m ≤ 6 and along the entire critical 4-regular boundary e(H0 ) = 2m for all m ≥ 5 (while general
non-critical Möbius weights for m ≥ 7 remain open). The central mechanism is an elementary twoderivative collapse (Section 2): differentiating Fn−m with respect to y reduces the complementary
minor via a Schur complement to a quadratic form in the adjacency row of the deleted vertex, while
differentiating with respect to α reduces the permanent to a degree-≤ 2 expression in the same row.
Because the intersection numbers pkij of any symmetric association scheme fix all degree-≤ 2 sums
over external vertices, both partial derivatives vanish identically at the first separating hook order
m. For strongly regular graphs (D = 2), rank-1 linearity in γJ collapses the entire m-subset Jacobi
difference to a universal two-parameter form governed by two pair-dependent integers (Cm , Dm ),
yielding exact degree-≤ (n − 2m) factored separation laws for every m ≥ 4 and an eigenvaluemultiplicity obstruction. In Sections 3–5, we couple this collapse with a Boolean-lattice Möbius
support obstruction (proving every graph with ∆ ≥ 5, e > 2m, or an acyclic degree-4 vertex vanishes
identically, while 4-regular graphs count signed complementary 2-factors and K5,5 − M refutes
universal bipartite vanishing), give a direct proof of ∆Nsub (H0 ) = 0 for δ(H0 ) ≤ 2 together with
an explicit rank-3 realization dim V5SRG = 3 in SRG(36, 15, 6, 6), derive exact Φ6 and Φ7 SRG laws
separating explicit STS(15) designs and Chang2 vs. Chang3 , and establish the exact diameter-3
Φ5 -separation law across L, A, Q for Doob(64) versus H(3, 4).

2

Universal Derivative Collapse on Association Schemes

Recall [1, 6, 2] that a symmetric D-class association scheme on a finite set X (|X| = n) is a partition
of X × X into symmetric relations R0 , R1 , . . . , RD (with R0 = {(u, u) : u ∈ X}) whose 0–1 adjacency
P
PD
k
matrices A0 = In , A1 , . . . , AD satisfy D
r=0 Ar = Jn and Ai Aj =
k=0 pij Ak for nonnegative integers
k
pij . A distance-regular graph (DRG) of diameter D is the metric scheme where Rr = {(u, v) :
distG (u, v) = r} and A1 = A(G); a primitive strongly regular graph SRG(n, d, λ, µ) (0 < µ < d) is
the case D = 2 with A1 = A(G), A2 = Jn − In − A(G), and A2 = (d − µ)In + (λ − µ)A + µJn .
For a j-subset S ⊆ X, the relation-colored induced substructure X [S] is the complete graph on
S whose pair {u, v} carries color r(u, v) ∈ {1, . . . , D} iff (u, v) ∈ Rr . Two D-class schemes X1 , X2
on n vertices have identical j-vertex relation-colored profiles if every isomorphism class of j-vertex
colored complete graphs occurs equally often in X1 and X2 .
Given formal commuting indeterminates y, α, β1 , . . . , βD and a matrix-sign parameter ε ∈
{+1, −1}, define for any scheme X with primary adjacency matrix A1 :
(ε)
Tm
(X ; y, α, β1 , . . . , βD ) :=

X


perm (yIn + εA1 )[S] det αIn +


D
X


βr Ar [S] .


(3)

r=1

S⊆X
|S|=m

For M (G) ∈ {L(G), A(G), Q(G)} in the Bose–Mesner algebra B(X ) = span{A0 , . . . , AD }, the
P
k
resolvent (xIn − M )−1 = α(x)In + D
r=1 βr (x)Ar depends solely on the intersection numbers pij
(formalized for arbitrary n-vertex SRGs across all three matrices L, A, Q in Lean 4: OV91.bose_me
sner_closure, OV91.srg_resolvent_L, OV91.srg_resolvent_A, OV91.srg_resolvent_Q). By Jacobi’s
complementary minor theorem,
(ε)
Fn−m (xIn − M ) = Φ1 (M, x) Tm
X ; y(x), α(x), β1 (x), . . . , βD (x) ,


(4)

where (y, ε) = (x − d, +1) for L, (x, −1) for A, and (x − d, −1) for Q.
Theorem 2.1 (Universal All-m Derivative Collapse and Two-Integer SRG Separation Law). Let
X1 , X2 be two D-class symmetric association schemes on n vertices sharing intersection numbers pkij ,
and let 2 ≤ m ≤ n − 1. Suppose X1 and X2 have identical j-vertex relation-colored induced profiles
(ε)
(ε)
(ε)
for every j ≤ m − 1. Set ∆Tm := Tm (X1 ) − Tm (X2 ) ∈ Z[y, α, β1 , . . . , βD ] for ε ∈ {+1, −1}.
3


(a) Universal blindness up to k = m: For all 1 ≤ k ≤ m and all M ∈ {L, A, Q}, Φk (M (G1 ), x) ≡
(ε)
Φk (M (G2 ), x), and ∆Φm+1 (M, x) = Φ1 (M, x) ∆Tm (y(x), α(x), β1 (x), . . . , βD (x)).
(b) Universal derivative collapse for arbitrary D and m: As a formal polynomial in
Z[y, α, β1 , . . . , βD ],
∂
∂
(ε)
(ε)
∆Tm
≡ 0
and
∆Tm
≡ 0.
(5)
∂y
∂α
(ε)

Hence ∆Tm (y, α, β1 , . . . , βD ) = εm Pm (β1 , . . . , βD ), where Pm ∈ Z[β1 , . . . , βD ] is homogeneous
of degree m and independent of y, α, and ε.
(c) Two-Integer Separation Law for Strongly Regular Graphs (D = 2): Suppose G1 , G2
are primitive strongly regular graphs (0 < µ < d) sharing SRG(n, d, λ, µ) (adjacency eigenvalues
d with mult. 1, and r, s with mults. m1 , m2 ; Laplacian eigenvalues 0, θ1 = d − r, θ2 = d − s) and
identical j-vertex induced profiles for all j ≤ m−1 (m ≥ 4). Rewriting αI +β1 A+β2 (J −I −A) =
α̃I + βA + γJ (α̃ = α − β2 , β = β1 − β2 , γ = β2 ), the difference collapses to a universal twoparameter form governed by two pair-dependent integer invariants
X 

Cm (G1 , G2 ) :=


(6)

− perm(AG2 [S] ) det(AG2 [S] + Jm ) − det(AG2 [S] ) ,

(7)

perm(AG1 [S] ) det(AG1 [S] ) − perm(AG2 [S] ) det(AG2 [S] ) ,

|S|=m

X 

Dm (G1 , G2 ) :=

perm(AG1 [S] ) det(AG1 [S] + Jm ) − det(AG1 [S] )


|S|=m


(ε)

such that ∆Tm (y, α̃, β, γ) = εm β m−1 (Cm β + Dm γ) identically, and for all three matrices
M ∈ {L, A, Q},
∆Φm+1 (L, x) = (−1)m Cm x − Dm µ (x − θ1 )m1 −m (x − θ2 )m2 −m ,

(8)


m1 −m

∆Φm+1 (A, x) = (−1)

Cm (x − d) + Dm µ (x − r)

(x − s)

∆Φm+1 (Q, x) = (−1)

Cm (x − 2d) + Dm µ (x − d − r)

m1 −m

m
m


(n,m+1)

In particular, degx ∆Φm+1 (M, x) ≤ n−2m, the coefficients c0

m2 −m

(9)

,

(x − d − s)
(n,m+1)

, . . . , c2m−1

m2 −m

.

(10)

in (1) coincide

(n,m+1)
across G1 and G2 , and the first possible differing coefficient is ∆c2m
= (−1)m Cm .

(d) Eigenvalue-Multiplicity Obstruction: Under the hypotheses of (c), if min(m1 , m2 ) ≤ m − 2,
then necessarily Cm = Dm = 0 and Φm+1 (M (G1 ), x) ≡ Φm+1 (M (G2 ), x) for all M ∈ {L, A, Q}.
If m1 = m − 1 (and m2 ≥ m), then (Cm , Dm ) must satisfy the rigid divisibility relation
Cm θ1 = Dm µ.
(ε)

Proof. (a) Follows immediately from (2) and (4): for each j ≤ m − 1, every summand in Tj (X )
depends solely on the isomorphism class of X [S] and the scheme parameters.
P
(b) Let R := αIn + D
r=1 βr Ar and P := yIn + εA1 . We prove both identities over the field of
rational functions Q(y, α, β1 , . . . , βD ), where every principal minor det(R[S ′ ]) is nonzero (its leading
′
term in α is α|S | ).
(ε)
Proof of ∂y ∆Tm ≡ 0: Differentiating perm(P [S]) with respect to the diagonal variable y gives
P
∂y perm(P [S]) = v∈S perm(P [S \ {v}]). Re-indexing by S ′ := S \ {v} of size m − 1 yields
(ε)

X
X

∂Tm (X )
=
perm(P [S ′ ])
det R[S ′ ∪ {v}] .
∂y
|S ′ |=m−1
v ∈S
/ ′
′

For a fixed (m − 1)-subset S ′ and external vertex v ∈
/ S ′ , let wv ∈ Q(β1 , . . . , βD )S be the column
PD
′
vector (wv )u := Ru,v = r=1 βr (Ar )u,v (u ∈ S ). By the Schur complement formula,


det R[S ′ ∪ {v}] = det(R[S ′ ]) α −


X
u1 ,u2 ∈S ′

4


R[S ′ ]−1 u1 ,u2 (wv )u1 (wv )u2 .


Summing over all v ∈
/ S ′ pulls (R[S ′ ]−1 )u1 ,u2 outside the sum, leaving only
X

1 ,u2 )
− {w ∈ S ′ : (u1 , w) ∈ Rr1 , (u2 , w) ∈ Rr2 }
(Ar1 )u1 ,v (Ar2 )u2 ,v = prr(u
1 ,r2

v ∈S
/ ′

for u1 , u2 ∈ S ′ and r1 , r2 ∈ {1, . . . , D} (for u1 = u2 , p0r1 ,r2 = δr1 ,r2 p0r1 ,r1 ; the SRG case D = 2
is formalized in Lean 4 as OV91.srg_ext_common_neighbors). Every right-hand side depends
only on the relation-colored isomorphism type of X [S ′ ] and the intersection numbers pkij . Hence
P
′
′
v ∈S
/ ′ det(R[S ∪ {v}]) is an invariant of X [S ]. Because X1 and X2 share identical (m − 1)-vertex
(ε)
relation-colored profiles, the sums over |S ′ | = m − 1 cancel identically, proving ∂y ∆Tm ≡ 0.
P
(ε)
Proof of ∂α ∆Tm ≡ 0: By Jacobi’s derivative formula, ∂α det(R[S]) = v∈S det(R[S \ {v}]).
Re-indexing by S ′ = S \ {v} gives
(ε)

X
X

∂Tm (X )
=
det(R[S ′ ])
perm P [S ′ ∪ {v}] .
∂α
|S ′ |=m−1
v ∈S
/ ′

Expand perm(P [S ′ ∪ {v}]) over permutations π of S ′ ∪ {v} according to the cycle of π containing v:
• If π(v) = v, the contribution is y perm(P [S ′ ]) (degree 0 in (A1 )·,v );
• If π contains a 2-cycle (v, u) (u ∈ S ′ ), the contribution is ε2 (A1 )2u,v perm(P [S ′ \ {u}]) =
(A1 )u,v perm(P [S ′ \ {u}]) (degree 1 in (A1 )·,v );
• If π has π −1 (v) = u1 and π(v) = u2 with distinct u1 , u2 ∈ S ′ , the contribution is
ε2 (A1 )u1 ,v (A1 )u2 ,v times the permanent of P [S ′ ] with row u1 and column u2 deleted (degree 2
in (A1 )·,v ).
Summing over v ∈
/ S ′ , every degree-0, degree-1, and degree-2 term in (A1 )·,v evaluates to n − (m − 1),
r(u ,u )
p01,1 − degS ′ (u), or p1,1 1 2 − |NS ′ (u1 ) ∩ NS ′ (u2 )|, all completely determined by X [S ′ ] and pkij . Hence
(ε)

(ε)

∂α ∆Tm ≡ 0. Since Tm is homogeneous of degree m in (y, ε) and of degree m in (α, β1 , . . . , βD ),
(ε)
independence from y and α forces ∆Tm = εm Pm (β1 , . . . , βD ) with Pm homogeneous of degree m.
(c) For D = 2, R = α̃I + βA + γJ where α̃ = α − β2 , β = β1 − β2 , γ = β2 . Clearly
(ε)
(ε)
∂α̃ ∆Tm = ∂α ∆Tm = 0. Moreover, for every graph H, γJm has rank 1, so det(α̃Im + βAH + γJm )
is affine-linear in γ (degree ≤ 1 in γ). Combined with homogeneity of degree m in (β, γ), this
(ε)
forces ∆Tm (y, α̃, β, γ) = εm β m−1 (Cm β + Dm γ) for unique pair-dependent integers Cm , Dm ∈ Z.
Evaluating at (y, α̃, β, γ) = (0, 0, 1, 0) and (0, 0, 1, 1) gives (6)–(7). For L(G), Φ1 (L, x) = x(x −
θ1 )m1 (x − θ2 )m2 , ε = +1, βL = −1/QL (x), γL = µ/(xQL (x)) with QL (x) = (x − θ1 )(x − θ2 ) (by
OV91.srg_resolvent_L); substituting into (4) and using the sign identity (−1)m (−x)m−1 (−Cm x +
Dm µ) = xm−1 (Cm x − Dm µ) (Lean 4: OV91.srg_two_int_collapse_sign_L) cancels x and yields (8).
Analogous substitution of (βA , γA ) = (1/QA , µ/((x−d)QA )) and (βQ , γQ ) = (1/QQ , µ/((x−2d)QQ ))
(ε = −1 in both; Lean 4: OV91.srg_resolvent_A, OV91.srg_resolvent_Q, OV91.srg_two_int_collaps
e_sign_AQ) yields (9)–(10). Since 1 + m1 + m2 = n, degx ∆Φm+1 (M, x) ≤ 1 + (m1 − m) + (m2 − m) =
(n,m+1)
(n,m+1)
(n,m+1)
n − 2m, so ∆c0
= · · · = ∆c2m−1 = 0 and ∆c2m
= (−1)m Cm .
(d) Because ∆Φm+1 (L, x) is a polynomial in x, the rational expression (8) cannot retain any
pole at θ1 or θ2 (which are distinct since 0 < µ < d implies primitive SRGs have distinct non-trivial
eigenvalues). If m1 ≤ m − 2, the denominator carries (x − θ1 )m−m1 of degree ≥ 2, while the linear
factor Cm x − Dm µ has degree ≤ 1; hence Cm x − Dm µ ≡ 0, forcing Cm = Dm = 0. If m1 = m − 1,
cancelling the simple pole (x − θ1 ) requires Cm θ1 − Dm µ = 0.
Remark 2.2. At m = 4, Theorem 2.1(c) immediately recovers the Φ5 -separation theorem of [8] with
C4 = D4 = −24 ∆N (K4 ) and degree n − 8, without verifying cancellation of y and α case-by-case.

5


3

Universal Support Obstruction and Critical 4-Regular 2-Factor
Law
(ε)

To evaluate Cm , Dm and ∆Tm combinatorially in terms of non-induced subgraph counts Nsub (H0 , G),
apply Möbius inversion on the Boolean lattice of spanning subgraphs of G[S]:
(ε)
Tm
(G; y, α, β, γ) =

(ε)

Nsub (H0 , G) ΣH0 (y, α, β, γ),

X
H0 ∈Gm

where Gm denotes all unlabeled graphs on m vertices (isolated vertices permitted) and
(ε)

ΣH0 (y, α, β, γ) :=

X

(−1)|E(H0 )|−|F | perm(yIm + εAF ) det(αIm + βAF + γJm ).

(11)

F ⊆E(H0 )

For any permutation π ∈ SV0 , define its undirected edge support E(π) := {{i, π(i)} : i ∈ V0 , π(i) ̸=
i}. For a permutation σ ∈ SV0 together with a selection function τ : V0 → {0, 1, 2} (indicating
whether row i of αIm + βAF + γJm selects αδi,σ(i) , β(AF )i,σ(i) , or γ), define the selected edge support
E ′ (σ, τ ) :=


{i, σ(i)} : i ∈ V0 , τ (i) = 1, σ(i) ̸= i

⊆ E(σ).

Crucially, because rows with τ (i) = 2 select the constant entry γ even on non-edges of H0 , a
surviving term need not satisfy E(σ) ⊆ E0 ; rather, only the selected subset E ′ (σ, τ ) is required to
lie in E0 .
Theorem 3.1 (Universal Support Obstruction and Critical 4-Regular 2-Factor Law). Let H0 =
(V0 , E0 ) be any simple graph on m vertices and ε ∈ {+1, −1}.
(ε)

(a) Support Obstruction: ΣH0 (y, α, β, γ) ≡ 0 identically in Z[y, α, β, γ] whenever any of the
following holds:
(i) ∆(H0 ) ≥ 5 (some vertex has degree ≥ 5);
(ε)

(ii) e(H0 ) > 2m (in particular, ΣKm ≡ 0 for every clique Km with m ≥ 6);
(iii) E0 cannot be expressed as a union E(π) ∪ E ′ (σ, τ ) for permutations π, σ ∈ SV0 and
τ : V0 → {0, 1, 2} satisfying E(π) ⊆ E0 and E ′ (σ, τ ) ⊆ E0 ;
(iv) H0 contains a vertex v of degree 4 that lies on no cycle of H0 (for instance, any tree with
∆(H0 ) = 4, such as the 4-star K1,4 ).
(b) Critical 4-Regular 2-Factor Law: Suppose H0 is 4-regular (e(H0 ) = 2m, ∆(H0 ) = 4). Then
(ε)
ΣH0 is a pure monomial completely independent of (y, α, γ):
(ε)

ΣH0 (y, α, β, γ) = εm β m D2 (H0 ),

D2 (H0 ) :=

X

sgn(σ),

(12)

π,σ∈F2 (H0 )
E(π)⊔E(σ)=E0

where F2 (H0 ) is the set of oriented 2-factors of H0 (permutations ρ ∈ SV0 with all cycles of
length ≥ 3 and {i, ρ(i)} ∈ E0 for every i).
Proof. Expand perm(yIm + εAF ) det(αIm + βAF + γJm ) as a sum of monomials indexed by (π, σ, τ ),
where π ∈ SV0 picks y on fixed points and ε(AF )i,π(i) on non-fixed points, while (σ, τ ) picks αδi,σ(i)
(τ (i) = 0), β(AF )i,σ(i) (τ (i) = 1), or γ (τ (i) = 2), weighted by sgn(σ). Such a monomial is nonzero
P
for a given F ⊆ E0 iff E(π) ∪ E ′ (σ, τ ) ⊆ F . It survives the alternating sum F ⊆E0 (−1)|E0 |−|F | iff
E(π) ∪ E ′ (σ, τ ) = E0 : if any e ∈ E0 is absent from E(π) ∪ E ′ (σ, τ ), pairing F ↔ F △{e} cancels
the monomial to zero.
(a) In any permutation π ∈ SV0 , every edge of E(π) incident to a vertex v must be either
{v, π(v)} or {v, π −1 (v)}, so degE(π) (v) ≤ 2 (specifically, 0 if π(v) = v, 1 if π(v) = π −1 (v) ̸= v, and
6


2 iff π(v), π −1 (v), v are pairwise distinct, i.e., v lies in a cycle of π of length ≥ 3) and |E(π)| ≤ m.
Likewise E ′ (σ, τ ) ⊆ E(σ) satisfies degE ′ (σ,τ ) (v) ≤ 2 and |E ′ (σ, τ )| ≤ m. Hence every vertex has
degree ≤ 2 + 2 = 4 in E(π) ∪ E ′ (σ, τ ) and |E(π) ∪ E ′ (σ, τ )| ≤ 2m, establishing (i)–(iii) (formalized
for arbitrary m in Lean 4: OV91.support_cover_at_most_four, OV91.no_deg5_cover). For (iv),
suppose v ∈ V0 has degree 4 in H0 and E0 = E(π) ∪ E ′ (σ, τ ) with E(π), E ′ (σ, τ ) ⊆ E0 . Since
degE ′ (σ,τ ) (v) ≤ 2, we must have degE(π) (v) ≥ 4 − 2 = 2. Thus π(v), π −1 (v), v are pairwise distinct,
so the cycle of π containing v has length ≥ 3 and its undirected edges lie entirely in E(π) ⊆ E0 ,
contradicting that v lies on no cycle of H0 (notice that σ itself is not forced to form a cycle in E0 ,
since a γ-entry can close a cycle of σ outside E0 ; the obstruction comes solely from π, formalized
in Lean 4 for arbitrary m as OV91.deg4_hub_forces_perm_3cycle and instantiated on K1,4 in
OV91.k14_no_perm_cover and the direct 16-subset identity OV91.sigma5Direct_K14_plus_universal).
(b) If H0 is 4-regular, then |E0 | = 2m forces |E(π)| = |E ′ (σ, τ )| = m and E(π) ∩ E ′ (σ, τ ) = ∅.
Achieving |E(π)| = m forces π to have neither fixed points nor 2-cycles (each fixed point contributes
0 edges and each 2-cycle contributes 1 edge for 2 vertices), so π ∈ F2 (H0 ) with weight εm . Likewise
|E ′ (σ, τ )| = m forces τ (i) = 1 for every i ∈ V0 (zero α or γ choices) and forces σ ∈ F2 (H0 ) with
weight sgn(σ)β m . Summing over all edge-disjoint pairs (π, σ) proves (12).
Table 1 lists the complete census of D2 (H0 ) across all 10 non-isomorphic 4-regular graphs on
m ∈ {5, 6, 7, 8} vertices, together with the m = 9 Rook graph K3 □K3 and the m = 10 bipartite
4-regular graph K5,5 − M ∼
= C10 (1, 3) (all computed in src/verify_ov91.py, with m ∈ {5, 6, 7}
kernel-checked in Lean 4). Crucially, Table 1 demonstrates that bipartiteness is neither necessary
nor sufficient for D2 (H0 ) = 0: three non-bipartite graphs (C4 ∪ C3 , Q3 , cubic8 (K3 = 1)) cancel to
D2 = 0, whereas the bipartite 4-regular graph K5,5 − M has D2 (K5,5 − M ) = −384 ̸= 0 (refuting
the naive hypothesis that all bipartite 4-regular graphs vanish).
Table 1: Census of the critical 4-regular 2-factor invariant D2 (H0 ) across all 10 non-isomorphic
4-regular graphs on m ∈ {5, 6, 7, 8} vertices, plus K3 □K3 (m = 9) and the bipartite non-vanishing
witness K5,5 − M (m = 10) (Theorem 3.1(b), verified in src/verify_ov91.py and Lean 4 for
m ≤ 7).

4

m

4-Regular Graph H0

5
6
7
7
8
8
8
8
8
8

K5
Octahedron K2,2,2 = 3K2
C7
C4 ∪ C3
K4,4 = 2K4
Q3 (cube complement)
V8 (Möbius ladder comp.)
cubic8 (K3 = 2)
cubic8 (K3 = 4)
cubic8 (K3 = 1)

9
10

K3 □K3 (Rook graph)
K5,5 − M ∼
= C10 (1, 3)

(ε)

|2-factors|

Unsigned pairs

D2 (H0 )

No
No
No
No
Yes
No
No
No
No
No

12
20
30
30
90
42
42
46
50
42

48
112
176
192
576
288
272
304
320
288

+48
−48
+64
0
0
0
−64
−32
−64
0

+48 ε β 5
−48 β 6
+64 ε β 7
0
0
0
−64 β 8
−32 β 8
−64 β 8
0

No
Yes

68
216

608
1344

+32
−384

+32 ε β 9
−384 β 10

Bipartite

ΣH (y, α, β, γ)
0

Direct δ ≤ 2 Vanishing, Realized Dimension dim V5SRG = 3, and
Exact Φ6 /Φ7 Resolutions

δ≥3 := {H ∈ G
For each m ≥ 4, let Gm
m : δ(H) ≥ 3} (cardinality 1, 3, 19 for m = 4, 5, 6). Let
G
×G
Msub ∈ Z m m be the incidence matrix (Msub )H0 ,H := Nsub (H0 , H), which relates induced and
non-induced m-vertex counts via Nsub (·, G) = Msub Nind (·, G). Ordered by non-decreasing edge
count, Msub is unit upper-triangular (hence invertible over Z). Define the linear constraint subspace

Vmlin :=

v ∈ QGm : (Msub v)H0 = 0 for all H0 ∈ Gm with δ(H0 ) ≤ 2 ,


7


and the realizable SRG difference subspace
VmSRG := spanQ Nind (·, G1 )−Nind (·, G2 ) : G1 , G2 co-parameter SRGs with equal (m−1)-profiles .


Proposition 4.1 (Direct δ ≤ 2 Non-Induced Vanishing and Exact Dimension Bounds). Let m ≥ 4.
(a) Direct non-induced vanishing: If G1 , G2 are any two SRG(n, d, λ, µ) graphs with identical
(m − 1)-vertex induced profiles, then ∆Nsub (H0 ) = Nsub (H0 , G1 ) − Nsub (H0 , G2 ) = 0 for every
H0 ∈ Gm with δ(H0 ) ≤ 2.
(b) Exact linear dimension and universal SRG upper bound: We have VmSRG ⊆ Vmlin and
δ≥3 |; in particular, dim V SRG ≤ |G δ≥3 | (1, 3, 19 for m = 4, 5, 6), and every
dimQ Vmlin = |Gm
Q m
m
difference vector ∆Nind (G1 , G2 ) is uniquely determined by its restriction (∆Nsub (H0 ))H ∈G δ≥3 .
0

m

(c) Exact realization for m = 4 and m = 5: We have dimQ V4SRG = 1 (witnessed by Shrikhande
vs. L(K4,4 ), ∆N (K4 ) = −8) and dimQ V5SRG = 3. Specifically, the four explicit SRG(36, 15, 6, 6)
graphs G1 , G2 , G3 , G4 obtained by Seidel switching 6 × 6 Latin square graphs L3 (6) on 12vertex unions of two disjoint transversals (Table 2) share all 11 four-vertex induced counts
(N (K4 ) = 253), while their difference vectors in (∆Nsub (W4 ), ∆Nsub (K5 − e), ∆N (K5 )) are
(10, 8, 2), (22, 8, 0), and (30, 20, 4), with exact determinant
10 8 2


det 22 8 0 = 16 ̸= 0.
30 20 4




Moreover, (G2 , G3 ) realizes pure D5 = 0 separation: (C5 , D5 ) = (−96, 0) and ∆Φ6 (L, x) =
96x(x − 12)10 (x − 18)15 (with ∆Φ6 (A, x) = 96(x − 15)(x − 3)10 (x + 3)15 and ∆Φ6 (Q, x) =
96(x − 30)(x − 18)10 (x − 12)15 ).
Proof. (a) Let H0 ∈ Gm have a vertex v of degree r ≤ 2, neighborhood U := NH0 (v) (|U | = r), and
H ′ := H0 − v. Let Emb(H0 , G) be the set of injective graph homomorphisms ϕ : V (H0 ) ,→ V (G)
(mapping edges of H0 to edges of G). Every ϕ ∈ Emb(H0 , G) maps H0 isomorphically onto a unique
subgraph of G isomorphic to H0 , with |Aut(H0 )| embeddings sharing the same image subgraph;
hence |Emb(H0 , G)| = |Aut(H0 )| Nsub (H0 , G). Restricting ϕ to ϕ′ := ϕ|V (H ′ ) produces an injective
map V (H ′ ) ,→ V (G) whose pullback induced graph F (ϕ′ ) on V (H ′ ) satisfies E(H ′ ) ⊆ E(F (ϕ′ )).
Conversely, given such a ϕ′ , a vertex w ∈ V (G) extends ϕ′ to ϕ ∈ Emb(H0 , G) via ϕ(v) = w iff
w∈
/ ϕ′ (V (H ′ )) and ϕ′ (U ) ⊆ NG (w). The number of valid extensions w is
′

cG (ϕ ) =




n − (m − 1),

d − degF (ϕ′ ) (u1 ),



 λ1

{u1 ,u2 }∈E(F (ϕ′ )) + µ 1{u1 ,u2 }∈E(F
/
(ϕ′ ))


− |NF (ϕ′ ) (u1 ) ∩ NF (ϕ′ ) (u2 )|,

U = ∅,
U = {u1 },
U = {u1 , u2 },

which depends only on the labeled (m − 1)-vertex induced graph F (ϕ′ ) and the SRG parameters
(n, d, λ, µ) (using OV91.srg_ext_common_neighbors for r = 2). Grouping by F = F (ϕ′ ) yields
Nsub (H0 , G) =

1
|Aut(H0 )|

c(F, U ; n, d, λ, µ) |Aut(F )| Nind (F, G).

X
F on V (H ′ )
E(H ′ )⊆E(F )

Since G1 , G2 share (n, d, λ, µ) and all (m − 1)-vertex induced counts Nind (F, G1 ) = Nind (F, G2 ),
subtracting gives ∆Nsub (H0 ) = 0.
δ≥3 | linear constraints
(b) Part (a) gives VmSRG ⊆ Vmlin . Because Msub is invertible, the |Gm | − |Gm
δ≥3 |, and the map v 7→
(Msub v)H0 = 0 (δ(H0 ) ≤ 2) are linearly independent, so dimQ Vmlin = |Gm
δ≥3
∼
((Msub v)H0 )H ∈G δ≥3 is an isomorphism Vmlin −
→ QGm .
0
m
(c) In src/verify_ov91.py, all four graphs G1 , . . . , G4 in Table 2 are explicitly constructed from
their 6 × 6 Latin squares and 12-vertex switching sets, verified to be SRG(36, 15, 6, 6) (eigenvalues
8


of A: 151 , 315 , (−3)20 ; of L: 01 , 1215 , 1820 ), verified to have identical counts on all 11 four-vertex
induced isomorphism classes (N (K4 ) = 253), and shown to achieve the listed (W4 , K5 − e, K5 )
invariants with det = 16 ̸= 0 (also verified in Lean 4: OV91.srg36_rank3_det_exact). The pure
D5= 0 separation of (G2 , G3 ) follows from Theorem 4.3(a) and is cross-checked directly over all
36
5 = 376,992 five-subsets across L, A, Q at 6 integer points.
Table 2: Explicit rank-3 realization of V5SRG within a single SRG(36, 15, 6, 6) parameter set and
single N (K4 ) = 253 profile (Proposition 4.1(c)). Each graph is obtained from a 6 × 6 Latin square L
(rows written as strings over {0, . . . , 5}; vertex 6r + c corresponds to cell (r, c)) by Seidel switching
the 12-vertex set S (union of two disjoint transversals).
Graph 6 × 6 Latin square L (rows 0–5)
G1
G2
G3
G4

Nsub (W4 ) Nsub (K5 −e) N (K5 )

Switching set S

012345/120534/234051/305412/451203/543120 {0, 2, 9, 10, 14, 17, 18, 23, 25, 28, 31, 33}
012345/104523/245130/350412/423051/531204 {0, 2, 8, 9, 13, 15, 18, 23, 28, 29, 31, 34}
012345/145203/204531/320154/453012/531420 {0, 1, 9, 11, 15, 16, 20, 23, 24, 25, 32, 34}
012345/145203/204531/320154/453012/531420 {0, 4, 6, 9, 15, 16, 20, 23, 25, 29, 31, 32}

2824
2834
2846
2854

592
600
600
612

12
14
12
16

Remark 4.2 (Complementation Involution at m = 5 and Exact Status at m ≥ 6). Graph compleT
mentation preserves equal
 (m −
 1)-profiles and acts on (∆Nsub (W4 ), ∆Nsub (K5 − e), ∆N (K5 ))
by the involution J5 =

1 0 0
2 −1 0
1 −1 1

(J52 = I3 , Lean 4: OV91.complement_J5_involution). For m = 6,

Proposition 4.1(b) gives dimQ V6SRG ≤ 19; determining the exact realized dimension dimQ VmSRG for
m ≥ 6 remains open.
Theorem 4.3 (Universal Φ6 SRG Separation Law and Explicit STS(15) Witness).
(a) Universal m = 5 law: Let G1 , G2 be any two primitive strongly regular graphs sharing SRG(n, d, λ, µ) and N (K4 ) (equivalently, identical 4-vertex induced profiles, hence coimmanantal for Φ1 , . . . , Φ5 across L, A, Q). Then the two pair-dependent invariants of Theorem 2.1(c) are
C5 = 16 ∆Nsub (W4 ) + 48 ∆N (K5 ),

D5 = 24 ∆Nsub (K5 − e),

(13)

and the exact Φ6 -separation polynomial for L(G) is
h

i

∆Φ6 (L, x) = −8 2x ∆Nsub (W4 ) + 3 ∆N (K5 ) − 3µ ∆Nsub (K5 − e) (x − θ1 )m1 −5 (x − θ2 )m2 −5 ,
(14)
with shifted-root analogues for A(G) and Q(G) given by (9)–(10).


(b) Explicit Φ5 -blind, Φ6 -separated SRG(35, 16, 6, 8) witness: Starting from the 35-block Steiner
triple system PG(3, 2) on {1, . . . , 15} (triples {a, b, a ⊕ b} using bitwise XOR) [12], apply the
two Pasch switches
S1 : (1, 6; {2, 3}, {4, 5} → {2, 4}, {3, 5}),

(4, 9; {3, 7}, {10, 14} → {3, 10}, {7, 14}),

S2 : (1, 7; {2, 3}, {4, 5} → {2, 5}, {3, 4}),

(13, 14; {5, 8}, {6, 11} → {5, 11}, {8, 6}),

where (x, y; {a, b}, {c, d} → {p1 , p2 }, {p3 , p4 }) replaces the four blocks {xab, xcd, yp1 p2 , yp3 p4 } by
{xp1 p2 , xp3 p4 , yab, ycd}. Their block-disjointness graphs G(S1 ), G(S2 ) belong to SRG(35, 16, 6, 8)
(Laplacian eigenvalues 01 , 1420 , 2014 ) and share all 11 four-vertex induced counts (N (K4 ) =
224), hence are simultaneously co-immanantal for Φ1 , . . . , Φ5 across L, A, Q (15 polynomial
identities). Yet (Nsub (W4 ), Nsub (K5 − e), N (K5 )) equals (2616, 356, 8) versus (2628, 376, 16),
giving (C5 , D5 ) = (−576, −480) and exact Φ6 -separation
∆Φ6 (L, x) = 192(3x − 20)(x − 14)15 (x − 20)9 ,
∆Φ6 (A, x) = 192(3x − 28)(x − 2)15 (x + 4)9 ,
∆Φ6 (Q, x) = 192(3x − 76)(x − 18)15 (x − 12)9 ,
(35,6)

with first differing top-degree-indexed coefficient ∆c10
9

= +576.


Proof. (a) Because N (K4 ) matches and dim V4lin = 1 (Proposition 4.1(b)), all 11 four-vertex
induced counts match. By Proposition 4.1(a), ∆Nsub (H0 ) = 0 for all 31 five-vertex graphs with
δ(H0 ) ≤ 2, leaving only the three classes in G5δ≥3 = {W4 , K5 − e, K5 }. Exact 5-vertex Boolean-lattice
Möbius inversion over Z[y, α, β, γ] (kernel-verified in Lean 4 with S5 -orbit partition certificates
for both ε = ±1: OV91.orbit_partition_K5_certified–OV91.sigma5_W4_minus_universal) gives
(ε)
(ε)
(ε)
ΣK5 = 48εβ 5 , ΣK5 −e = 24εβ 4 γ, and ΣW4 = 16εβ 5 . Substituting into Theorem 2.1(c) yields (13)–
(14).
(b) In src/verify_ov91.py, both S1 , S2 are independently verified to be valid STS(15) designs
whose block-disjointness graphs satisfy SRG(35, 16, 6, 8), match on all 11 four-vertex induced
isomorphism classes (N (K4 ) = 224), satisfy ∆Nsub (H0 ) = 0 on all 31 classes with δ(H0 ) ≤ 2, and
yield (C5 , D5 ) = (−576, −480) (with complements in SRG(35, 18, 9, 9) giving ∆ = (−12, −4, 0) =
J5 (−12, −20, −8)T ). Direct evaluation of the full 35
5 = 324,632-subset Jacobi sum across L, A, Q
at 6 distinct integer points independently confirms all three displayed polynomials.
To avoid any ambiguity in Chang-graph labelling across the literature [5, 14, 3], we define
Chang2 and Chang3 explicitly. Let T (8) = L(K8 ) be the triangular graph on the 28 two-element
subsets of {0, 1, . . . , 7} (adjacent iff they intersect in one element), and let sw(G, S) denote Seidel
switching of G with respect to S ⊆ V (G) (complementing all edges between S and V (G) \ S). Set
S2 := {0, 1}, {1, 2}, {2, 3}, {3, 4}, {4, 5}, {5, 6}, {6, 7}, {7, 0}

(an 8-cycle in K8 ),

S3 := {0, 1}, {1, 2}, {2, 0}, {3, 4}, {4, 5}, {5, 6}, {6, 7}, {7, 3}

(C3 ⊔ C5 in K8 ),


and define Chang2 := sw(T (8), S2 ) and Chang3 := sw(T (8), S3 ).
Theorem 4.4 (Universal Φ7 SRG Law and Exact Resolution of Chang2 vs. Chang3 ).
(a) Exact 7-term m = 6 Möbius reduction: For any two primitive SRGs with identical
5-vertex induced profiles, ∆Nsub (H0 ) = 0 for all 137 six-vertex classes with δ(H0 ) ≤ 2 (Proposition 4.1(a)). Among the 19 classes in G6δ≥3 , all 11 classes with ∆(H0 ) ≥ 5 (including K6 ) have
ˆ 0 )) = (0, 0) by Theorem 3.1(a). The remaining 8 classes (δ ≥ 3, ∆ ≤ 4) are precisely
(ĉ(H0 ), d(H
the complements of all spanning unions of paths (≥ P2 ) and cycles on 6 vertices (Table 3); one
further class (C3 ⊔ P3 ) cancels identically, leaving exactly 7 nonzero Möbius weights.
(b) Resolution of Chang2 vs. Chang3 (Open Problem 2 of [8]): The explicit Seidel-switched
graphs Chang2 , Chang3 ∈ SRG(28, 12, 6, 4) (Laplacian eigenvalues 01 , 87 , 1420 ) share all 11 fourvertex and all 34 five-vertex induced profiles (hence are co-immanantal for Φ1 , . . . , Φ6 across
L, A, Q: 18 polynomial identities). At m = 6, their 80 nonzero 6-vertex induced differences
yield (C6 , D6 ) = (1728, 1440), proving exact separation at Φ7 across all three matrices:
∆Φ7 (L, x) = 576(3x − 10)(x − 8)(x − 14)14 ,
∆Φ7 (A, x) = 576(3x − 26)(x − 4)(x + 2)14 ,
∆Φ7 (Q, x) = 576(3x − 62)(x − 16)(x − 10)14 ,
(28,7)

with degree 28 − 12 = 16, first differing top-degree-indexed coefficient ∆c12
multiplicity exponent m1 − 6 = 7 − 6 = 1.

= +1728, and

Proof. In src/verify_ov91.py, a fast Walsh–Möbius transform on all 215 = 32,768 spanning
ˆ 0 )) across all 156 six-vertex isomorphism classes, verifying
subgraphs of K6 computes (ĉ(H0 ), d(H
exact vanishing of all 11 classes with δ ≥ 3, ∆ ≥ 5 and reproducing all 8 rows of Table 3 (identifying
each class by its complement H0 and explicit non-edge list). For Chang2 and Chang3 , src/veri
fy_ov91.py independently verifies SRG(28, 12, 6, 4), checks exact equality across all 11 four-vertex
and all 34 five-vertex induced classes,
verifies ∆Nsub (H0 ) = 0 across all 137 six-vertex classes with
28
δ(H0 ) ≤ 2, enumerates all 6 = 376,740 six-subsets to compute (C6 , D6 ) = (1728, 1440) both
directly from (6)–(7) and from the 7-term Möbius table, and confirms all three polynomials by
direct 376,740-subset Jacobi evaluation at 6 integer points for each of L, A, Q.
10


Table 3: Complete classification of all 8 six-vertex graphs H0 with δ(H0 ) ≥ 3 and ∆(H0 ) ≤ 4
(complements of spanning unions of paths ≥ P2 and cycles on {0, . . . , 5}), with exact automorphism
\ E(H0 )), and nonorder, complement edge set E(H0 ) (uniquely specifying E(H0 ) = {0,...,5}
2
15
ˆ
induced Möbius weights (ĉ(H0 ), d(H0 )) (Theorem 4.4(a), verified via 2 Walsh–Möbius transform
in src/verify_ov91.py). All 11 classes with δ ≥ 3, ∆ ≥ 5 (including K6 ) vanish identically.

5

Graph H0 (via H0 )

E(H0 ) on {0, . . . , 5}

Deg. seq.

ˆ 0)
e |Aut| ĉ(H0 ) d(H

K3,3 = 2C3
K3 □K2 = C6
C3 ⊔ P3 (vanishing)
K2,2,2 − 2e = C4 ⊔ P2
P6 (path complement)
K2,2,2 − e = P4 ⊔ P2
2P3 (2-path-pair comp.)
K2,2,2 = 3P2 (Octahedron)

{01, 02, 12, 34, 35, 45}
{01, 02, 13, 24, 35, 45}
{02, 12, 34, 35, 45}
{01, 23, 24, 35, 45}
{02, 13, 24, 35, 45}
{01, 24, 35, 45}
{02, 12, 35, 45}
{01, 23, 45}

(36 )
(36 )
(34 , 42 )
(34 , 42 )
(34 , 42 )
(32 , 44 )
(32 , 44 )
(46 )

9
9
10
10
10
11
11
12

72
12
12
16
2
4
8
48

−72
+12
0
+24
−8
0
−16
−48

−72
+12
0
+48
−8
−24
0
0

Diameter-3 Association Scheme Collapse: Doob(64) vs. H(3, 4)

To illustrate Theorem 2.1(b) beyond diameter D = 2, consider the classical diameter-3 distanceregular pair on n = 64 vertices [7, 2]: the Doob graph Doob(64) := Shrikhande□K4 and the Hamming
graph H(3, 4) := K4 □K4 □K4 = L(K4,4 )□K4 . Both share intersection array {9, 6, 3; 1, 2, 3}, eigenvalues of A: 91 , 59 , 127 , (−3)27 (Laplacian eigenvalues 01 , 49 , 827 , 1227 ; signless Laplacian eigenvalues
181 , 149 , 1027 , 627 ), and Bose–Mesner first eigenmatrix
1 9 27 27
1 5
3 −9


P = 
.
1 1 −5 3 
1 −3 3 −1




Theorem 5.1 (D = 3 Association-Scheme Blindness and Exact Φ5 -Separation of Doob(64) vs.
H(3, 4)).
(a) Doob(64) and H(3, 4) share identical 3-vertex distance-colored induced profiles across all 64
3 =
41,664 triples, hence are simultaneously co-immanantal for Φ1 , Φ2 , Φ3 , Φ4 across L, A, Q (12
polynomial identities on 64-vertex graphs).


(b) At m = 4 (Φ5 ), all 46 nonzero 4-vertex distance-colored profile differences collapse by Theorem 2.1(b) to a 2-term homogeneous ternary quartic completely independent of y, α, and
ε ∈ {+1, −1}:
(ε)

∆T4

Doob(64), H(3, 4); y, α, β1 , β2 , β3


= 192 4β1 (β1 − β2 )3 + 3(β2 − β3 )4 .

(15)

(c) Substituting the Bose–Mesner resolvent (α, β1 , β2 , β3 ) cancels three powers of the trivialeigenspace pole (x3 for L, (x − 9)3 for A, (x − 18)3 for Q) and yields exact degree-56 separation
(64,5)
polynomials (with ∆c8
= +768 = −24 ∆N (K4 ), since N (K4 ) = 16 vs. 48):
∆Φ5 (L, x) = 768(x − 4)5 (x − 8)23 (x − 12)23 x5 − 26x4 + 258x3 − 1188x2 + 2388x − 1296 ,


∆Φ5 (A, x) = 768(x − 5)5 (x − 1)23 (x + 3)23 x5 − 19x4 + 132x3 − 432x2 + 687x − 513 ,


∆Φ5 (Q, x) = 768(x − 14)5 (x − 10)23 (x − 6)23
× x5 − 64x4 + 1626x3 − 20520x2 + 128748x − 321624 .


Proof. Inverting P (α, β1 , β2 , β3 )T = (1/(x − λ0 ), 1/(x − λ1 ), 1/(x − λ2 ), 1/(x − λ3 ))T for M ∈

11


{L, A, Q} with DM (x) :=

i=0 (x − λi ) gives the exact cleared resolvent numerators:

Q3

L : (α, β1 , β2 , β3 ) = DL1(x) x3 − 15x2 + 50x − 6, −(x2 − 8x + 6), 2(x − 3), −6 ,


A : (α, β1 , β2 , β3 ) = DA1(x) x3 − 12x2 + 23x + 42, x2 − 10x + 15, 2(x − 6), 6 ,


Q : (α, β1 , β2 , β3 ) = DQ1(x) x3 − 39x2 + 482x − 1866, x2 − 28x + 186, 2(x − 15), 6 .


64
Exhaustive enumeration over all 64
3 triples and 4 = 635,376 quadruples in src/verify_ov91.py
confirms identical 3-vertex distance-colored profiles (giving (a) by Theorem 2.1(a)) and computes
all 46 nonzero 4-vertex differences, verifying (15) across both ε = ±1 and independent variations of
(y, α). Substituting the cleared numerators into (15) produces exact factors x3 , (x−9)3 , and (x−18)3
canceling three powers of the trivial-eigenspace pole out of DM (x)4 /(x − λ0 ) for all three matrices
L, A, Q (all three Bose–Mesner resolvent systems P βM and all three degree-8 polynomial cancellations
are kernel-verified for all x ∈ Z in Lean 4: OV91.doob_bm_resolvent_L, OV91.doob_bm_resolvent_A,
OV91.doob_bm_resolvent_Q, OV91.doob_quartic_factorization, OV91.doob_laplacian_x3_cancell
ation, OV91.doob_adjacency_x3_cancellation, OV91.doob_signless_x3_cancellation, and all three
matrices L, A, Q are directly checked via exact Fraction resolvent inversion at 6 distinct integer
points each in src/verify_ov91.py).


6


Formal Verification in Lean 4 and Reproducible Artifacts

All algebraic, structural, and computational results are backed by two self-contained verification
layers:
1. Standalone zero-import Lean 4.36.0 kernel module (lean/OV91HigherHookBoseMesne
rCollapse.lean): Compiles under lean -DwarningAsError=true with zero external imports,
zero sorry, zero native_decide, and zero Classical.choice across all 132 audited theorems
(verbatim axiom transcript in data/lean_axioms_audit.txt). Its seven parts formally prove:
• Part A (10 theorems): constructive 4-variable integer polynomial reflection engine (OV91.pol
y4_eq_of_norm);
• Part B (11 theorems): arbitrary-m finite-graph permutation edge-support bounds, impossibility of covering any ∆ ≥ 5 vertex (OV91.no_deg5_cover), degree-4 hub forcing a
≥ 3-cycle in π (OV91.deg4_hub_forces_perm_3cycle), and structural uncoverability of K1,4
(OV91.k14_no_perm_cover);
• Part C (22 theorems): arbitrary-n Bose–Mesner 3-class SRG matrix algebra closure (OV91
.bose_mesner_closure), exact matrix resolvent identities (xI − M )RM (x) = DM (x)I for all
M ∈ {L, A, Q}, exact trace/walk-count invariance (tr I = n, tr A = 0, tr A2 = nd, tr A3 =
ndλ), and exact external common-neighbor subtraction (OV91.srg_ext_common_neighbors);
• Part D (73 theorems): homogeneous nested-list polynomial soundness, uncompressed 16subset Möbius vanishing of K1,4 (OV91.sigma5Direct_K14_plus_universal, OV91.sigma5Direc
t_K14_minus_universal), an explicit 1024-entry S5 -isomorphism witness (OV91.s5_isomorph
ism_witness_1024_certified) and exact orbit-partition certificates for K5 , K5 − e, W4 , K1,4 ,
and all eight universal m = 5 Boolean-lattice Möbius laws over Z[y, α, β, γ] for both ε = ±1;
• Part E (4 theorems): direct constructive enumeration of D2 (K5 ) = 48, D2 (K2,2,2 ) = −48,
D2 (C7 ) = 64, and D2 (C4 ∪ C3 ) = 0;
• Part F (7 theorems): Doob(64) Bose–Mesner resolvent systems for all three matrices (L, A, Q),
ternary quartic factorization, and exact degree-8 pole3 -cancellation for all three matrices
L(G), A(G), Q(G);
• Part G (5 theorems): all-m inductive SRG sign collapse identities (L and A/Q), the
SRG(36, 15, 6, 6) rank-3 witness determinant (det = 16), and the complementation involution J52 = I3 .
12


2. Pure-stdlib zero-float Python suite (src/verify_ov91.py, tests/test_ov91.py): Selfaudited AST (0,0,0) (zero float literals, zero float() calls, zero true-division), zero thirdparty imports, executing cleanly under python -B -m pytest -W error with zero side effects.
Independently verifies all m = 5 Möbius identities, the 4096-subset Octahedron and K1,5
identities, all 12 critical 4-regular D2 entries (m = 5, . . . , 10, including the bipartite non-vanishing
K5,5 − M ), all 11 four-vertex profile equalities and all 31 δ ≤ 2 non-induced cancellations
on (S1 , S2 ), the explicit rank-3 quadruple in SRG(36, 15, 6, 6) and its pure D5 = 0 Jacobi
check across L, A, Q,all 11 four-vertex and 34 five-vertex profile equalities
plus all 137 δ ≤ 2
64 64
cancellations and 28
Jacobi
checks
for
Chang
vs.
Chang
,
and
the
/
2
3
6
3
4 distance-profile
and full L, A, Q resolvent/Φ5 checks for Doob(64) vs. H(3, 4) (deterministic JSON output in
data/verification_report.json).
Remark 6.1 (Honest Scope Statement). The Lean 4 module formally verifies the general finite-graph
permutation support obstruction (Theorem 3.1(a)), the arbitrary-n Bose–Mesner SRG matrix
algebra and L, A, Q resolvents, the m = 5 Boolean-lattice Möbius identities (with S5 -orbit partition
certificates and direct 16-subset K1,4 computation), the m ≤ 7 critical 4-regular D2 counts, the
Doob(64) L, A, Q pole3 -cancellations, and the all-m SRG sign identities. The general-D formalderivative proof of Theorem 2.1(b), the general-m 4-regular 2-factor identity (Theorem 3.1(b)),
and the direct labeled-embedding proof of Proposition 4.1(a)–(b) are established analytically in
Sections 2–4, while all concrete graph constructions, exhaustive profile checks, and full-subset Jacobi
evaluations are verified in exact arbitrary-precision Z/Q arithmetic in src/verify_ov91.py.

7

Open Problems

Open Problem 7.1 (Arbitrary-Order Simultaneous Blindness on Strongly Regular Graphs). We
now have explicit co-parameter SRG pairs first separated at Φ5 (Shrikhande vs. L(K4,4 ), n = 16), Φ6
(STS(15) pair S1 vs. S2 , n = 35, and the SRG(36, 15, 6, 6) quadruple), and Φ7 (Chang2 vs. Chang3 ,
n = 28). Does there exist an infinite sequence of non-isomorphic co-parameter SRG pairs (Gr , Hr )
with unbounded simultaneous hook blindness kmin (Gr , Hr ) → ∞? In particular, can Theorem 2.1(d)
(multiplicity obstruction min(m1 , m2 ) ≤ m − 2) force Φ8 -blindness on 6-profile-equivalent SRGs,
and what is the exact realized dimension dimQ VmSRG for m ≥ 6?
Open Problem 7.2 (Exact Structural Criterion for D2 (H0 ) = 0 on 4-Regular Graphs). Table 1
shows that D2 (H0 ) = 0 on four 4-regular graphs with m ≤ 8 (one bipartite, K4,4 , and three
non-bipartite: C4 ∪ C3 , Q3 , cubic8 (K3 = 1)), whereas the bipartite 4-regular graph K5,5 − M on
m = 10 vertices has D2 (K5,5 − M ) = −384 ̸= 0. Thus bipartiteness is neither necessary nor sufficient
for D2 (H0 ) = 0. What structural or automorphism-group condition characterizes D2 (H0 ) = 0 across
all 4-regular graphs, and does a unified sign-reversing involution on complementary 2-factor pairs
explain all vanishing cases?
Open Problem 7.3 (Higher-Hook Separation on D ≥ 3 Distance-Regular Graphs and Non-Critical
(ε)
m ≥ 7 Weights). For Doob(64) vs. H(3, 4), ∆T4 collapsed to the two-term quartic 192(4β1 (β1 −
4 /(x − λ ) for all M ∈ {L, A, Q}. Does every
β2 )3 + 3(β2 − β3 )4 ) and canceled (x − λ0 )3 out of DM
0
diameter-D distance-regular pair with identical (m − 1)-vertex distance-colored profiles cancel
m /(x − λ ), forcing universal degree ≤ n − 2m for ∆Φ
(x − λ0 )m−1 out of DM
0
m+1 (M, x) beyond D = 2?
ˆ 0 )) for
And what combinatorial interpretation governs the non-critical Möbius weights (ĉ(H0 ), d(H
graphs with δ(H0 ) ≥ 3, ∆(H0 ) ≤ 4, and e(H0 ) < 2m when m ≥ 7?

References
[1] R. C. Bose and D. M. Mesner. On linear associative algebras corresponding to association
schemes of partially balanced designs. Annals of Mathematical Statistics, 30(1):21–38, 1959.

13


[2] A. E. Brouwer, A. M. Cohen, and A. Neumaier. Distance-Regular Graphs, volume 18 of
Ergebnisse der Mathematik und ihrer Grenzgebiete (3). Springer, Berlin, 1989.
[3] A. E. Brouwer and H. Van Maldeghem. Strongly Regular Graphs, volume 182 of Encyclopedia
of Mathematics and its Applications. Cambridge University Press, Cambridge, 2022.
[4] G. G. Cash. Immanants and immanantal polynomials of chemical graphs. Journal of Chemical
Information and Computer Sciences, 43(6):1942–1946, 2003.
[5] L.-C. Chang. The uniqueness and non-uniqueness of the triangular association schemes. Science
Record (N.S.), 3:604–613, 1959.
[6] P. Delsarte. An algebraic approach to the association schemes of coding theory. Philips Research
Reports Supplements, 10:1–97, 1973.
[7] M. Doob. On graph products and association schemes. Utilitas Mathematica, 1:291–302, 1972.
[8] L. Eriksson. Bose–mesner hook-immanant blindness, the exact −24 δn(k4 )(x − µ) separation
law for strongly regular graphs, unconditional self-conjugate determination, and the sharp
n ≤ 8 co-immanantal hierarchy. AIRR.SCIENCE preprint ARR-2026-6KEQVHJ0DK9H3832 v1,
December 2026.
[9] W. H. Haemers and E. Spence. Enumeration of cospectral graphs. European Journal of
Combinatorics, 25(2):199–211, 2004.
[10] W. Hartmann. On the complexity of immanants. Linear and Multilinear Algebra, 18(2):127–140,
1985.
[11] D. E. Littlewood and A. R. Richardson. Group characters and algebra. Philosophical Transactions of the Royal Society of London, Series A, 233:99–141, 1934.
[12] R. A. Mathon, K. T. Phelps, and A. Rosa. Small steiner triple systems and their properties.
Ars Combinatoria, 15:3–110, 1983.
[13] R. Merris and W. Watkins. Inequalities and identities for generalized matrix functions. Linear
Algebra and its Applications, 64:223–242, 1985.
[14] J. J. Seidel. Strongly regular graphs with (−1, 1, 0) adjacency matrix having eigenvalue 3.
Linear Algebra and its Applications, 1(2):281–298, 1968.
[15] S. S. Shrikhande. The uniqueness of the l2 association scheme. Annals of Mathematical
Statistics, 30(3):781–798, 1959.
[16] J. Turner. Generalized matrix functions and the graph isomorphism problem. SIAM Journal
on Applied Mathematics, 16(3):520–526, 1968.
[17] E. R. van Dam and W. H. Haemers. Which graphs are determined by their spectrum? Linear
Algebra and its Applications, 373:241–272, 2003.

14
