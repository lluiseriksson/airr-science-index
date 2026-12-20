# All-Diameter Doob Linearity and Degree-(n-2m) Pole-Rank Bounds for Distance-Regular Graphs, Bipartite 4-Regular 1-Factorization Parity, Complete e(G^c)=6 Hook-Immanant Determination, and the Unique n=9 Self-Conjugate Phi_5-Co-Immanantal Pair

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5JTSMHBYSY8F2AXW/](https://airr.science/papers/ARR-2026-5JTSMHBYSY8F2AXW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5JTSMHBYSY8F2AXW/ARR-2026-5JTSMHBYSY8F2AXW-v2.pdf](https://airr.science/papers/ARR-2026-5JTSMHBYSY8F2AXW/ARR-2026-5JTSMHBYSY8F2AXW-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5JTSMHBYSY8F2AXW` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Hook immanantal polynomials, Distance-regular graphs, Doob graphs, 1-factorizations, Bipartite 4-regular graphs, Laplacian spectral determination, Self-conjugate hook characters, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.43/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265jtsmhbysy8f2axw.v2](https://n2t.net/ark:/77985/a1arr20265jtsmhbysy8f2axw.v2)

## How to Cite

> Lluis Eriksson (2026). All-Diameter Doob Linearity and Degree-(n-2m) Pole-Rank Bounds for Distance-Regular Graphs, Bipartite 4-Regular 1-Factorization Parity, Complete e(G^c)=6 Hook-Immanant Determination, and the Unique n=9 Self-Conjugate Phi_5-Co-Immanantal Pair. AIRR.SCIENCE, ARR-2026-5JTSMHBYSY8F2AXW (v2). https://airr.science/papers/ARR-2026-5JTSMHBYSY8F2AXW/

```bibtex
@article{arr_2026_5jtsmhbysy8f2axw,
  author  = {Lluis Eriksson},
  title   = {{All-Diameter Doob Linearity and Degree-(n-2m) Pole-Rank Bounds for Distance-Regular Graphs, Bipartite 4-Regular 1-Factorization Parity, Complete e(G^c)=6 Hook-Immanant Determination, and the Unique n=9 Self-Conjugate Phi_5-Co-Immanantal Pair}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5JTSMHBYSY8F2AXW (v2)},
  url     = {https://airr.science/papers/ARR-2026-5JTSMHBYSY8F2AXW/},
}
```

## Abstract

Upgrades ARR-2026-5JTSMHBYSY8F2AXW v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OV92DoobLinearityE6AndN9Hooks.lean, 41/41 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ov92.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-5JTSMHBYSY8F2AXW v2 · arr:version:fb614e54-ab4b-442a-a90f-c467d34e9d4c

All-Diameter Doob Linearity and Degree-(n − 2m)
Pole-Rank Bounds for Distance-Regular Graphs,
Bipartite 4-Regular 1-Factorization Parity, Complete
e(Gc) = 6 Hook-Immanant Determination, and the
Unique n = 9 Self-Conjugate Φ5-Co-Immanantal Pair
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science · Record ARR-2026-5JTSMHBYSY8F2AXW (v2)
Version ID: arr:version:fb614e54-ab4b-442a-a90f-c467d34e9d4c

December 8, 2026

Abstract
We study four structural problems governing the hook-immanantal polynomials Φk (M, x) :=
Pn
r (n,k)
d(k,1n−k ) (xI − M ) =
(M ) xn−r (M ∈ {L, A, Q}, 1 ≤ k ≤ n) posed in the
r=0 (−1) cr
companion preprints ARR-2026-6KEQVHJ0DK9H3832 and ARR-2026-10P0H93CS38VEVKG. First,
(s)
(s)
giving a self-contained proof of derivative collapse (∂y ∆Tm = ∂β0 ∆Tm ≡ 0) on symmetric
association schemes, we prove that for every pair of connected diameter-D distance-regular
graphs with identical intersection array and identical (m − 1)-vertex distance-colored profiles
1
(m ≥ 4), the rank-1 Laplacian pole RL (x) = nx
Jn − L+ + O(x) makes Pm (β1 + u, . . . , βD + u)
m−1
affine-linear
in u and forces x
| Pm (β̃1 , . . . , β̃D ), while the Neumann expansion (xI − M )−1 =
P
−(t+1)
t
M implies degx ∆Φm+1 (M, x) ≤ n − 2m for all M ∈ {L, A, Q}. For Cartesian
t≥0 x
products (S1 □GB , S2 □GB ) of co-parameter primitive strongly regular graphs with ∆N (K4 ) = δ
and any distance-regular graph GB with distance-sphere sizes vr (GB ), we give a self-contained
proof of an exact all-diameter closed form for ∆T4 ; specializing to the infinite Doob family
′
D(m, n′ ) = Sh□m □K4□n (D = 2m + n′ , n = 4D ) shows that ∆T4 and ∆Φ5 (M, x) are strictly
linear in m (∆2 T4 ≡ 0), verified directly by distance-profile convolution and exact Krawtchouk
arithmetic for both m = 1 and m = 2 at D = 4 (n = 256, degree 248) and D = 5 (n = 1024,
degree 1016). Second, for every bipartite 4-regular graph H on m = 2k vertices we prove the
exact 1-factorization parity law D2 (H) = (−1)k · 8(3n4:0 (H) − n2:2 (H)), disproving universal
bipartite vanishing via K5,5 − 5K2 (D2 = −384) and completing the census across all six bipartite
4-regular graphs on m ∈ {8, 10, 12} plus two m = 14 bipartite bi-circulants BiCirc(7; {0, 1, 2, 3})
and BiCirc(7; {0, 1, 2, 4}). Third, we prove that for every n ≥ 1 and every 2 ≤ k ≤ n (including
the permanent k = n), every n-vertex graph G with e(Gc ) = 6 is uniquely determined among all
n-vertex graphs by Φk (L(G), x), in contrast to Φ1 = det(xI − L), which fails for all n ≥ 7; the
proof combines exact algebraic/Diophantine analysis with a standalone-exact integer Sylvesterresultant and Rational-Root-Theorem certification of all 213 same-M1 pairs (archived per pair in
data/e6_pair_certificates.json). Fourth, we establish a multiplicative direct-sum generating
function F (B1 ⊕ B2 ; t) = F (B1; t)F (B2 ; t), yielding the Pascal isolated-vertex suspension law
Pr−1
Φk (rK1 ∪ H, x) = xr i=0 r−1
i Ek−1−i (xI − M (H)), and execute an exhaustive Z[x]-audited
census of all 274,668 unlabeled 9-vertex graphs across all nine hooks Φ1 , . . . , Φ9 (L, x): there
are zero collisions for k ∈ {3, 4, 6, 7, 8}, 502 pairs for k = 2 (376 connected, 126 suspended,
all 502 Laplacian cospectral), 131 permanent buckets (k = 9), and a unique pair at the selfconjugate hook k = 5 (K1 ∪ H1 vs. K1 ∪ H2 , simultaneously Φ5 -co-immanantal on L and A).
Combined with the n ≤ 8 census of ARR-2026-6KEQVHJ0DK9H3832, this establishes nmin (5) = 9
and nmin (k) ≥ 10 for k ∈ {3, 4, 6, 7, 8}, while triple suspension yields an n = 11, k = 6 adjacency
pair (3K1 ∪ H1 , 3K1 ∪ H2 ). Key algebraic, combinatorial, Diophantine, and explicit 8 × 8 matrix
cores are certified by a zero-import constructive Lean 4.36.0 module (41 theorems, 0 sorry,

1


0 Classical.choice), paired with a pure-stdlib zero-float Python suite (AST=(0,0,0)) and
dynamic C++20 census and 128-bit Z[x] audit code.

1

Introduction and Preliminaries

For an n-vertex simple graph G = (V, E) with adjacency matrix A(G), degree matrix D(G),
combinatorial Laplacian L(G) = D(G) − A(G), and signless Laplacian Q(G) = D(G) + A(G), the
k-th hook immanantal polynomial (1 ≤ k ≤ n) of M ∈ {L, A, Q} is
Φk (M, x) := d(k,1n−k ) (xIn −M ) =

X

χ(k,1n−k ) (σ)

n
Y

(xIn −M )i,σ(i) =

(−1)r c(n,k)
(M ) xn−r , (1)
r

r=0

i=1

σ∈Sn

n
X

where χ(k,1n−k ) is the irreducible Sn -character of the hook partition (k, 1n−k ) of degree dim(k, 1n−k ) =
n−1
k−1 [6, 7]. Thus Φ1 (M, x) = det(xIn −M ) is the characteristic polynomial, Φn (M, x) = per(xIn −M )
(n,k)

is the permanental polynomial, and cr
top degree. Writing
X

Ej (B) :=

(M ) denotes the coefficient of (−1)r xn−r counted from the

per(B[S]) det(B[S c ])

(0 ≤ j ≤ n),

(2)

S⊆[n]
|S|=j

the Littlewood–Merris–Watkins hook relation Ej (B) = Φj (B) + Φj+1 (B) (1 ≤ j ≤ n − 1, with
E0 = Φ1 and En = Φn ) inverts by alternating telescoping to
Φk (M, x) =

k−1
X

(−1)k−1−j Ej (xIn − M ),

j=0

Ej (xIn − M ) = det(xIn − M )

(3)
X


per (xIn − M )[S] det RM (x)[S] ,

|S|=j

where RM (x) := (xIn − M )−1 is the resolvent (valid wherever det(xIn − M ) ̸= 0, via Jacobi’s
complementary minor theorem det(B[S c ]) = det(B) det(B −1 [S])).
In the companion preprints [3] (ARR-2026-6KEQVHJ0DK9H3832) and [4] (ARR-2026-10P0H93CS38
VEVKG), this subset-Jacobi formalism established: (i) Φ1 , . . . , Φ4 -blindness of co-parameter primitive
strongly regular graphs (SRGs) and the exact Φ5 -separation law ∆Φ5 (L, x) = −24 ∆N (K4 )(x −
µ)(x − θ1 )m1 −4 (x − θ2 )m2 −4 ; (ii) derivative collapse on symmetric association schemes together with
the 4-regular signed 2-factor Möbius weight D2 (H0 ); (iii) all-(n, k) determination of graphs with
e(Gc ) ≤ 5; and (iv) an exhaustive n ≤ 8 census showing zero Φk (L, x)-collisions for 3 ≤ k ≤ n − 1.
Those studies left four open questions:
1. (Open Problem 3 of [4]) Does xm−1 always cancel out of DL (x)m /x, and does the degree bound
degx ∆Φm+1 (M, x) ≤ n − 2m hold for all diameter-D distance-regular graphs (DRGs)? What
is the closed form for higher-diameter Doob graphs beyond D = 3?
2. (Open Problem 2 of [4]) Does D2 (H0 ) vanish for all bipartite 4-regular graphs H0 , or what
governs its sign and magnitude?
3. (Open Problem 3 of [3]) Does Φk (L(G), x) (2 ≤ k ≤ n) determine every graph with e(Gc ) = 6,
even though Φ1 = det fails for all n ≥ 7?
4. (Open Problem 1 of [3]) What is the smallest order nmin (k) of a non-isomorphic Φk (L, x)-coimmanantal pair for 3 ≤ k ≤ n − 1?
The present paper addresses all four questions in a self-contained framework:

2


• Section 2 (Lemmas 2.1 and 2.3, Theorems 2.2 and 2.4): We give a self-contained proof of
derivative collapse, establish the xm−1 pole-rank divisibility and degx ∆Φm+1 (M, x) ≤ n − 2m
bound for every diameter-D DRG and m ≥ 4, prove 4-vertex non-K4 subgraph invariance on
co-parameter SRGs, and derive the exact Cartesian-product ∆T4 law proving strict linearity
in m for all Doob graphs D(m, n′ ) (D = 2m + n′ ≥ 2), directly verified through D = 4, 5 for
both m = 1 and m = 2.
• Section 3 (Theorem 3.1): We prove the exact bipartite 4-regular 1-factorization parity
identity D2 (H) = (−1)k · 8(3n4:0 (H) − n2:2 (H)), disprove universal vanishing at m = 10
via K5,5 − 5K2 (D2 = −384), and classify all m ∈ {8, 10, 12} plus two m = 14 bipartite
bi-circulants.
• Section 4 (Theorem 4.1): We prove that every n-vertex graph with e(Gc ) = 6 is uniquely
determined among all n-vertex graphs by Φk (L(G), x) for all n ≥ 1 and all 2 ≤ k ≤ n, archiving
explicit per-pair certificates for all 213 same-M1 pairs.
• Section 5 (Proposition 5.1, Theorem 5.2, Corollary 5.4): We prove the multiplicative
direct-sum generating function and Pascal suspension law, execute an exhaustive Z[x]-audited
n = 9 census (274,668 graphs, all nine hooks Φ1 , . . . , Φ9 ), discover and directly certify from
8 × 8 matrices the unique n = 9 intermediate-hook pair at k = 5 (giving nmin (5) = 9 and
nmin (k) ≥ 10 for k ∈ {3, 4, 6, 7, 8}), and construct an n = 11, k = 6 adjacency pair via triple
suspension.

2

Self-Contained Derivative Collapse, Pole-Rank Degree Bounds,
and All-Diameter Doob Linearity

Recall [1] that a symmetric D-class association scheme X = (X, {R0 , . . . , RD }) on |X| = n vertices
P
has symmetric 0–1 adjacency matrices A0 = In , A1 , . . . , AD satisfying D
r=0 Ar = Jn and Ai Aj =
PD
k
k
k=0 pij Ak for nonnegative integers pij . For S ⊆ X, the relation-colored induced substructure X [S]
assigns color r(u, v) ∈ {1, . . . , D} to each pair {u, v} ⊆ S whenever (u, v) ∈ Rr . A connected
distance-regular graph (DRG) of diameter D with intersection array {b0 , . . . , bD−1 ; c1 , . . . , cD } is the
metric scheme with Rr = {(u, v) : dG (u, v) = r}, distance-sphere sizes vr = p0r,r , distinct Laplacian
eigenvalues 0 = θ0 < θ1 < · · · < θD with multiplicities m0 = 1, m1 , . . . , mD , and minimal polynomial
Q
DL (x) := D
j=0 (x − θj ).
For formal commuting indeterminates y, β0 , β1 , . . . , βD , a 0–1 symmetric union-of-relations
P
adjacency matrix A∗ := r∈R Ar (∅ =
̸ R ⊆ {1, . . . , D}, e.g. A∗ = A1 for a DRG or A∗ = A(1,0) +A(0,1)
for a Cartesian product), and s ∈ {+1, −1}, define
(s)
Tm
(X ; y, β0 , β1 , . . . , βD ) :=

X


per (yIn + sA∗ )[S] det


β0 In +

D
X


βr Ar [S] .

(4)

r=1

S⊆X
|S|=m

For M ∈ {L, A, Q} of the graph with adjacency matrix A∗ (regular of degree d∗ := r∈R vr ), we
have xIn − M = y(x)In + sA∗ with (y, s) = (x − d∗ , +1) for L, (x, −1) for A, and (x − d∗ , −1) for Q,
P
and RM (x) = (xIn − M )−1 = D
r=0 βr (x)Ar , where βr (x) ∈ Q(x) depend solely on the intersection
numbers pkij (since A∗ ∈ A). To keep Section 2 self-contained, we first prove the derivative-collapse
identity (cf. [4, Theorem 2.1]).
P

Lemma 2.1 (Self-Contained Derivative Collapse on Symmetric Association Schemes). Let X1 , X2
be two D-class symmetric association schemes on n vertices sharing all intersection numbers pkij ,
P
with 0–1 adjacency matrix A∗ = r∈R Ar (∅ ̸= R ⊆ {1, . . . , D}), and suppose X1 and X2 have
identical j-vertex relation-colored induced profiles for all 1 ≤ j ≤ m − 1 (2 ≤ m ≤ n − 1). Set
(s)
(s)
(s)
∆Tm := Tm (X1 ) − Tm (X2 ). Then:

3


(a) ∆Φk (M, x) ≡ 0 for all 1 ≤ k ≤ m and M ∈ {L, A, Q}, and
(s)
∆Φm+1 (M, x) = det(xIn − M ) ∆Tm
y(x), β0 (x), β1 (x), . . . , βD (x) .


(5)

(b) As a formal polynomial in Z[y, β0 , β1 , . . . , βD ],
∂
(s)
∆Tm
≡0
∂y

and

∂
(s)
∆Tm
≡ 0.
∂β0

(s)

Consequently ∆Tm = sm Pm (β1 , . . . , βD ), where Pm ∈ Z[β1 , . . . , βD ] is homogeneous of degree
m, independent of y, β0 , and s, and given by
Pm (β1 , . . . , βD ) =

X


∆ per(A∗ [S]) det R◦ [S] ,

R◦ :=

D
X

βr Ar .

(6)

r=1

|S|=m

Proof. (a) Since X1 and X2 share all pkij , they share det(xIn − M ) and all resolvent weights βr (x).
(s)

By (3), Ej (xIn − M ) = det(xIn − M ) Tj (y(x), β0 (x), . . . , βD (x)). For every 0 ≤ j ≤ m − 1, each
(s)

summand of Tj depends only on the colored isomorphism type of X [S], so matching j-vertex profiles
give ∆Ej ≡ 0 (0 ≤ j ≤ m − 1). Alternating telescoping (3) then yields ∆Φk ≡ 0 for 1 ≤ k ≤ m and
(s)
∆Φm+1 = ∆Em = det(xIn − M ) ∆Tm .
P
(b) Let P := yIn +sA∗ and R := β0 In + D
r=1 βr Ar over the rational function field Q(y, β0 , . . . , βD ),
|S ′ |
′
where every principal minor det(R[S ]) is nonzero (its leading term in β0 is β0 ).
(s)
Vanishing of ∂y ∆Tm : Differentiating per(P [S]) in the diagonal entry y gives ∂y per(P [S]) =
P
′
v∈S per(P [S \ {v}]). Re-indexing by S := S \ {v} of size m − 1 yields
(s)

X
X

∂Tm (X )
det R[S ′ ∪ {v}] .
per(P [S ′ ])
=
∂y
v ∈S
/ ′
|S ′ |=m−1
′

For fixed S ′ and v ∈
/ S ′ , let wv ∈ Q(β1 , . . . , βD )S be the column (wv )u := Ru,v =
(u ∈ S ′ ). By the Schur complement formula,


det R[S ′ ∪ {v}] = det(R[S ′ ]) β0 −


X

PD

r=1 βr (Ar )u,v


(R[S ′ ]−1 )u1 ,u2 (wv )u1 (wv )u2 .

u1 ,u2 ∈S ′

Summing over v ∈
/ S ′ pulls (R[S ′ ]−1 )u1 ,u2 outside, leaving only the sums
X

1 ,u2 )
(Ar1 )u1 ,v (Ar2 )u2 ,v = pr(u
− {w ∈ S ′ : (u1 , w) ∈ Rr1 , (u2 , w) ∈ Rr2 }
r1 ,r2

v ∈S
/ ′

(with p0r1 ,r2 = δr1 ,r2 vr1 when u1 = u2 ). Every right-hand side depends solely on X [S ′ ] and pkij , so
P
′
′
v ∈S
/ ′ det(R[S ∪ {v}]) is an invariant of X [S ]. Matching (m − 1)-vertex colored profiles therefore
(s)
force ∂y ∆Tm ≡ 0.
P
(s)
Vanishing of ∂β0 ∆Tm : Similarly, ∂β0 det(R[S]) = v∈S det(R[S \ {v}]), so
(s)

X
X

∂Tm (X )
=
det(R[S ′ ])
per P [S ′ ∪ {v}] .
∂β0
|S ′ |=m−1
v ∈S
/ ′

Expanding per(P [S ′ ∪ {v}]) over permutations π of S ′ ∪ {v} by the cycle containing v: (i) if
π(v) = v, the term is y per(P [S ′ ]) (degree 0 in (A∗ )·,v ); (ii) if (v, u) is a 2-cycle (u ∈ S ′ ), the term
is s2 (A∗ )2u,v per(P [S ′ \ {u}]) = (A∗ )u,v per(P [S ′ \ {u}]) (degree 1, using A∗ ∈ {0, 1}n×n ); (iii) if
π −1 (v) = u1 ̸= u2 = π(v) in S ′ , the term is s2 (A∗ )u1 ,v (A∗ )u2 ,v times the permanent of P [S ′ ] with row
u1 and column u2 removed (degree 2). Summing over v ∈
/ S ′ , these three cases evaluate respectively
P
r(u1 ,u2 )
to n − (m − 1), d∗ − degS ′ (u), and r1 ,r2 ∈R pr1 ,r2 − |NS ′ (u1 ) ∩ NS ′ (u2 )|, all completely determined
(s)

(s)

by X [S ′ ] and pkij . Hence ∂β0 ∆Tm ≡ 0. Because Tm is homogeneous of degree m in (y, s) and of
(s)

degree m in (β0 , β1 , . . . , βD ), independence from y and β0 forces ∆Tm = sm Pm (β1 , . . . , βD ), and
setting y = β0 = 0 gives (6).
4


Theorem 2.2 (Laplacian Pole-Rank Divisibility and Degree-(n − 2m) Bound). Let G1 , G2 be any
two connected diameter-D distance-regular graphs on n vertices with identical intersection array and
identical j-vertex distance-colored induced profiles for all 1 ≤ j ≤ m − 1 (m ≥ 4). Then:
(a) (xm−1 pole-rank divisibility on L) For every u ∈ C, the shifted polynomial Pm (β1 +
u, . . . , βD + u) has degree at most 1 in u. Consequently, setting β̃r (x) := DL (x)βr (x) ∈ Q[x],
the polynomial Pm (β̃1 (x), . . . , β̃D (x)) is divisible by xm−1 in Q[x]. In particular,
∆Φm+1 (L, x) =

D
Y

!

(x − θj )

max(mj −m,0)

·

j=1

sm Pm (β̃1 (x), . . . , β̃D (x))
Q
,
xm−1 j: mj <m (x − θj )m−mj

(7)

where xm−1 cancels algebraically from DL (x)m /x by the rank-1 pole at x = 0, and any factors
(x − θj )m−mj with mj < m (which can occur for general DRGs, e.g. cycles with mj = 2 and
m ≥ 4) likewise divide Pm (β̃1 , . . . , β̃D ) by polynomiality of ∆Φm+1 (L, x).
(b) (Degree bound and leading coefficient across L, A, Q) For every M ∈ {L, A, Q},
degx ∆Φm+1 (M, x) ≤ n − 2m,
(n,m+1)

so the top 2m coefficients c0
coefficient is
(n,m+1)

∆c2m

(n,m+1)

, . . . , c2m−1

(8)

coincide, and the first potentially differing

(M ) = (−1)m Pm (1, 0, . . . , 0) = (−1)m

X


∆ per(A1 [S]) det(A1 [S]) ,

(9)

|S|=m

independent of M ∈ {L, A, Q} (since s2m = 1).
Proof. (a) Because Gi is connected, 0 = θ0 is a simple eigenvalue of L(Gi ) with rank-1 orthogonal
1
projector E0 = n1 Jn . Hence the Laplacian resolvent has the Laurent expansion RL (x) = nx
Jn −
+
+
L + O(x) around x = 0, where L is the Moore–Penrose pseudoinverse of L. Adding uJm to
any m × m matrix B yields det(B + uJm ) = det(B) + u 1⊤
m adj(B)1m , which is affine-linear in u.
(s)
(s)
By Lemma 2.1(b), ∂β0 ∆Tm ≡ 0, so shifting all β0 , β1 , . . . , βD simultaneously by u leaves ∆Tm
invariant in its β0 -dependence while shifting R[S] 7→ R[S] + uJm . Thus
Pm (β1 + u, . . . , βD + u) =

X

∆ per(A1 [S]) det(R◦ [S] + uJm )


|S|=m
D′ (0)

has degree at most 1 in u. Since β̃r (x) = DL (x)βr (x) satisfies β̃r (0) = Ln =: u0 identically for
P
all r = 1, . . . , D (as E0 = n1 D
r=0 Ar ), we write β̃r (x) = u0 + x β̂r (x) with β̂r (x) ∈ Q[x]. Expanding
Pm (xβ̂1 + u0 , . . . , xβ̂D + u0 ) in powers of u0 yields terms of degree at most 1 in u0 , so every term
carries at least m − 1 factors of xβ̂r (x), proving xm−1 | Pm (β̃1 , . . . , β̃D ) in Q[x]. Substituting
Q
mj and D (x) = x QD (x − θ ) into (5) yields (7), and because
det(xIn − L) = x D
j
L
j=1 (x − θj )
j=1
∆Φm+1 (L, x) ∈ Z[x], any remaining denominator factor (x − θj )m−mj with mj < m must also divide
Pm (β̃1 , . . . , β̃D ).
P
−(t+1) M t holds for |x| > ∥M ∥.
(b) For M ∈ {L, A, Q}, the Neumann series (xIn − M )−1 = ∞
t=0 x
Since M = dM In − sA1 (with dL = dQ = v1 , dA = 0, s ∈ {+1, −1}) is supported on graph distance
≤ 1, the matrix M t vanishes on all pairs at distance r > t, while at t = r the entry (M r )uv for
d(u, v) = r equals (−s)r times the number of shortest paths of length r between u and v. Hence in
P
RM (x) = D
r=0 βr (x)Ar ,
βr (x) =

(−s)r c1 c2 · · · cr
+ O(x−(r+2) )
xr+1

(x → ∞, 1 ≤ r ≤ D),

(10)

so β1 (x) = (−s)x−2 + O(x−3 ) and βr (x) = O(x−3 ) for r ≥ 2.PSince Pm is homogeneous of degree
D

aD
m, every monomial β1a1 · · · βD
( ar = m) decays as O(x− r=1 (r+1)ar ) = O(x−2m ), with strict
O(x−(2m+1) ) decay whenever some ar > 0 for r ≥ 2. Thus as x → ∞,

P

(s)
∆Tm
= sm Pm (−s)x−2 , 0, . . . , 0 + O(x−(2m+1) ) = (−1)m Pm (1, 0, . . . , 0) x−2m + O(x−(2m+1) ).


5


(n,m+1)

Multiplying by det(xIn −M ) = xn +O(xn−1 ) gives degx ∆Φm+1 (M, x) ≤ n−2m and ∆c2m
(−1)m Pm (1, 0, . . . , 0), yielding (9).

(M ) =

To make our Cartesian-product and Doob-linearity theorem completely self-contained, we next
record the elementary fact that on a strongly regular graph, every 4-vertex non-K4 non-induced
(s)
subgraph count is determined by the parameters (n, k, λ, µ), leaving only K4 in ∆T4 .
Lemma 2.3 (4-Vertex Subgraph Invariance and Exact K4 Möbius Weight
on Co-Parameter SRGs).

Let S be a strongly regular graph SRG(n, k, λ, µ) with e = 12 nk, ē = n2 − e, and t3 := Nsub (K3 , S) =
1
6 nkλ.
̸ K4 (isolated vertices permitted) has non-induced subgraph
(a) Every unlabeled 4-vertex graph H0 ∼
=
count Nsub (H0 , S) uniquely determined by (n, k, λ, µ):
!

Nsub (K4 ) =

!

n−2
Nsub (K2 ∪ 2K1 ) = e
,
2

n
,
4
!

!

k
Nsub (P3 ∪ K1 ) = n
(n − 3),
2

Nsub (2K2 ) =

Nsub (K3 ∪ K1 ) = t3 (n − 3),

k
Nsub (K1,3 ) = n
,
3

!

e
k
−n
,
2
2
!

Nsub (P4 ) = e (k − 1)2 − λ ,


Nsub (paw) = 3t3 (k − 2),

!

λ
,
Nsub (K4 − e) = e
2

Nsub (C4 ) = 12


!

!

λ
µ 
e
+ ē
.
2
2

Consequently, for any co-parameter pair (S1 , S2 ) with ∆N (K4 ) = δ, ∆Nsub (H0 ) = 0 for all
H0 ∼
̸ K4 .
=
(b) For all b0 , b1 , b2 ∈ Z, the 64-term Boolean-lattice Möbius sum over spanning subgraphs F ⊆
E(K4 ) satisfies
X

(−1)6−|F | per(AF ) det b0 I4 + b1 AF + b2 (J4 − I4 − AF ) = −24 b1 (b1 − b2 )3 .


(11)

F ⊆E(K4 )
(s)

Hence for any co-parameter SRGs (S1 , S2 ) with ∆N (K4 ) = δ, ∆T4 (S1 − S2 ) = −24 δ b1 (b1 −
b2 )3 .
Proof. (a) Each of the ten formulas follows by direct counting from regularity k and constant
common-neighbor counts λ (adjacent pairs) and µ (non-adjacent pairs): a P4 is uniquely determined
by its central edge uv (e choices) plus distinct non-shared neighbors u′ ∈ N (u) \ {v}, v ′ ∈ N (v) \ {u}
((k − 1)2 − λ pairs); a paw (K3 plus pendant edge) has a unique triangle (t3 choices), a unique
degree-3 vertex (3 choices), and k − 2 external neighbors; a diamond K4 − e has a unique chord
between its degree-3 vertices (e choices) and λ2 pairs of common neighbors; and each C4 has two


pairs of opposite vertices, each pair having λ2 (if adjacent) or µ2 (if non-adjacent) pairs of common
neighbors.
P
(s)
(b) Expanding T4 (Si ; 0, b0 , b1 , b2 ) = H0 Nsub (H0 , Si ) ΣH0 (b0 , b1 , b2 ) by Boolean-lattice Möbius
∼ K4 in the difference S1 − S2 , leaving ∆T (s) =
inversion over E(Si [S]), part (a) cancels all H0 ̸=
4

δ ΣK4 (b0 , b1 , b2 ). Identity (11) is an exact polynomial identity over Z[b0 , b1 , b2 ], certified constructively
in Lean 4 by OV92.srg_k4_mobius_exact.
We now establish the exact quartic P4 for Cartesian products of co-parameter primitive SRGs with
any distance-regular graph GB (without assuming vertex-transitivity), yielding strict all-diameter
′
linearity in m for the infinite Doob family D(m, n′ ) = Sh□m □K4□n (D = 2m + n′ ≥ 2, n = 4D )
[2, 1].
6


Theorem 2.4 (Cartesian-Product ∆T4 Law and All-Diameter Doob Linearity). Let (S1 , S2 ) be any
pair of co-parameter primitive strongly regular graphs with ∆N (K4 ) := NS1 (K4 ) − NS2 (K4 ) = δ, and
let GB be any distance-regular graph of diameter DB on nB = |V (GB )| vertices with distance-sphere
sizes v0 = 1, v1 , . . . , vDB . In the product symmetric association scheme on Si □GB with resolvent
weights β(a,r) (a ∈ {0, 1, 2}, 0 ≤ r ≤ DB ):
(a) S1 □GB and S2 □GB share identical 3-vertex relation-colored induced profiles (so ∆Φ1 = · · · =
∆Φ4 ≡ 0 across L, A, Q), and at m = 4,
"

(s)
∆T4 (S1 □GB ) − (S2 □GB ) = −6 δ nB

+

4 β(1,0) β(1,0) − β(2,0)
DB
X

3

vr (GB ) β(1,r) − β(2,r)

4

(12)

#

.

r=1

(b) (All-Diameter Doob Linearity) For every diameter D ≥ 2 and every Doob graph D(m, n′ ) =
′
Sh□m □K4□n (2m + n′ = D, 0 ≤ m ≤ ⌊D/2⌋, order n = 4D ), the product scheme coarsens to
the distance-D Hamming scheme (β(a,r) = βa+r ), and
"

(s)
∆T4 D(m, n′ ) − H(D, 4) = m · 48 · 4D−2

+

D−2
X
r=1

4 β1 (β1 − β2 )3
!

#

(13)

D−2 r
3 (βr+1 − βr+2 )4 .
r

(s)

In particular, ∆T4 and ∆Φ5 (M, x) (M ∈ {L, A, Q}) are strictly linear in m: all quadratic
and higher-order interactions among Shrikhande factors vanish identically (∆2 T4 ≡ 0), and the
(4D ,5)

leading coefficient is ∆c8

(M ) = 192 m · 4D−2 with exact degree degx ∆Φ5 (M, x) = 4D − 8.

Proof. (a) Distance-regularity of GB alone ensures that GB carries a DB -class symmetric association
scheme with constant distance-sphere sizes vr (GB ), so the direct product of the schemes of Si and
GB is a symmetric association scheme on V (Si ) × V (GB ) whose intersection numbers depend only
on those of Si and GB [1]. Because co-parameter
SRGs S1 , S2 have identical 3-vertex induced counts
k
1
(Nsub (K3 ) = 6 nkλ, Nsub (P3 ) = n 2 , Nsub (K2 ∪ K1 ) = e(n − 2), Nsub (K3 ) = n3 ), S1 □GB and
S2 □GB share all 3-vertex relation-colored profiles. By Lemma 2.1 applied to the product-scheme
(s)
adjacency matrix A∗ = A(1,0) + A(0,1) , ∆Φ1 = · · · = ∆Φ4 ≡ 0, and ∆T4 is independent of y and
(s)

β(0,0) , so we evaluate ∆T4 = |S|=4 ∆(per(A∗ [S]) det(R[S])) with y = 0 and s4 = 1.
Write a 4-subset S = {(a1 , b1 ), . . . , (a4 , b4 )} ⊆ V (Si ) × V (GB ). Any S with a repeated Si coordinate ap = aq spans at most 3 vertices in Si , so its count in S1 □GB equals its count in S2 □GB
and cancels identically. We thus restrict to 4-subsets with all four a1 , a2 , a3 , a4 ∈ V (Si ) distinct. For
such S, two vertices (ap , bp ) and (aq , bq ) are adjacent in Si □GB iff bp = bq and ap ∼Si aq . Partition
{1, 2, 3, 4} by equality of the GB -coordinates bp :
P

• Partitions (3, 1), (2, 1, 1), (1, 1, 1, 1): At least one vertex (ap , bp ) sits in a singleton GB -fiber
and hence has degree 0 in A∗ [S], forcing per(A∗ [S]) = 0.
• Partition (4) (b1 = b2 = b3 = b4 = b, nB choices of b): Every pair has GB distance 0. By Lemma 2.3(b), each fiber b contributes −24 δ β(1,0) (β(1,0) − β(2,0) )3 , totaling
−24 δ nB β(1,0) (β(1,0) − β(2,0) )3 .
• Partition (2, 2) (b1 = b2 = u, b3 = b4 = v with dGB (u, v) = r ≥ 1): Because GB is distanceregular, there are exactly 12 nB vr (GB ) unordered pairs {u, v} at distance r in GB . Since
per(A∗ [S]) = 1 iff a1 ∼ a2 and a3 ∼ a4 (and 0 otherwise), each surviving S has two disjoint
edges e1 = a1 a2 and e2 = a3 a4 in Si , and four cross-pairs between {a1 , a2 } and {a3 , a4 } carrying
7


Table 1: Verification of Theorems 2.2 and 2.4 across the Doob family D(m, D − 2m) − H(D, 4) for
all valid m ∈ {1, 2} through D = 5 (n = 1024). Direct distance-profile convolutions at both D = 4
and D = 5 confirm ∆2 T4 ≡ 0 identically.
m

D

n = 4D

Laplacian spectrum θj j

x3 | P4 (β̃)

degx ∆Φ5

∆c8 (m = 1; m = 2)

2
3
4
5

16
64
256
1024

01 , 46 , 89
0 , 49 , 827 , 1227
1
0 , 412 , 854 , 12108 , 1681
1
0 , 415 , 890 , 12270 , 16405 , 20243

Yes
Yes
Yes
Yes

8
56
248
1016

192
768
3,072; 6,144
12,288; 24,576

1

!

!

β(0,0) β(1,0)
B C
resolvent entries cpq ∈ {β(1,r) , β(2,r) }. Writing R[S] =
with B =
,
⊤
β(1,0) β(0,0)
C
B
apply Boolean-lattice Möbius inversion over the four cross-pairs F ⊆ {0, 1}2 : for every proper
subset F ⊊ {0, 1}2 , the spanning 4-vertex graph HF with edge set {e1 , e2 } ∪ F has at most
5 edges (HF ∼
̸ K4 ), so ∆Nsub (HF ) = 0 by Lemma 2.3(a). Only F = {0, 1}2 (HF ∼
=
= K4 )
survives! Each K4 admits 3 unordered pairings into two disjoint edges {{a1 , a2 }, {a3 , a4 }} and
2 assignments of (u, v) to those two edges (cancelling 12 in 12 nB vr (GB )), giving 3 nB vr (GB ) δ
times the 16-term alternating determinant sum
X

4−|F |

(−1)

F ⊆{0,1}2

B CF
det
CF⊤ B

!

4

= −2 β(1,r) − β(2,r) ,

(14)

where (CF )ij = β(1,r) if (i, j) ∈ F and β(2,r) otherwise. Identity (14) holds over
Z[β(0,0) , β(1,0) , β(1,r) , β(2,r) ] (certified constructively in Lean 4 by OV92.cartesian_block22_m
obius_exact). Multiplying 3 nB vr (GB ) δ by −2(β(1,r) − β(2,r) )4 gives −6 δ nB vr (GB )(β(1,r) −
β(2,r) )4 , establishing (12).
(b) For S1 = Sh and S2 = H(2, 4) (both SRG(16, 6, 2, 2)), δ = 0 − 8 = −8, so −6δ = +48. Let
(j)
□(D−2j)
(j)
GB := Sh□(j−1) □K4
for 1 ≤ j ≤ m. Every GB is a Doob (or Hamming) DRG of diameter
 r
(j)
D − 2, order nB = 4D−2 , and identical Hamming sphere sizes vr (GB ) = D−2
r 3 independent of j.
(j)
Applying (a) to the single-factor swap D(j, D − 2j) − D(j − 1, D − 2j + 2) = (Sh − H(2, 4))□GB
yields the identical polynomial for every j = 1, . . . , m. Telescoping over j = 1, . . . , m yields (13).
(4D ,5)

Finally, by Theorem 2.2(b), ∆c8
degree 4D − 8.

(M ) = P4 (1, 0, . . . , 0) = 192 m · 4D−2 ̸= 0, confirming exact

Direct distance-matrix convolution in src/verify_ov92.py independently confirms Theorem 2.4
for both m = 1 and m = 2 at D = 4 (146 nonzero canonical 4-vertex profiles for D(1, 2) − H(4, 4) and
150 for D(2, 0)−D(1, 2), both collapsing to ∆Φ5 (L, x) = 3072 (x−4)8 (x−8)50 (x−12)104 (x−16)77 q9 (x)
with q9 (x) = x9 − 66x8 + 1868x7 − 29596x6 + 287256x5 − 1753640x4 + 6622944x3 − 14430192x2 +
15072108x − 3779136) and at D = 5 (393 nonzero profiles for D(1, 3) − H(5, 4) and 405 for the
increment D(2, 1) − D(1, 3), both collapsing identically to 12288 (x − 4)11 (x − 8)86 (x − 12)266 (x −
16)401 (x − 20)239 q13 (x), so that ∆Φ5 (D(m, 5 − 2m) − H(5, 4); L, x) = 12288 m (x − 4)11 (x − 8)86 (x −
12)266 (x − 16)401 (x − 20)239 q13 (x) for m ∈ {1, 2}, where
q13 (x) = x13 − 122x12 + 6686x11 − 217432x10 + 4668840x9 − 69676248x8 + 740517512x7
− 5644903264x6 + 30634542700x5 − 115560403904x4 + 288649629888x3
− 433414720512x2 + 311100198912x − 36415733760,
certified identically over Z[x] in Lean 4 for both m = 1 and m = 2 by OV92.doob_D4_laplaci
an_x3_cancellation and OV92.doob_D5_laplacian_x3_cancellation_m1_m2, and archived in
data/ov92_results.json).

8


3

Bipartite 4-Regular 1-Factorization Parity Law

In [4, Theorem 3.1(b)], the Boolean-lattice Möbius weight of any 4-regular graph H on m vertices
(s)
was shown to equal ΣH = sm β m D2 (H), where
X

D2 (H) :=

sgn(σ)

(15)

π,σ∈Sm
E(π)⊔E(σ)=E(H)

sums sgn(σ) over all ordered pairs (π, σ) of derangements whose undirected edge supports partition
E(H). Open Problem 2 of [4] observed D2 (K4,4 ) = 0 and asked whether D2 (H) = 0 for all bipartite
4-regular graphs H. We prove the exact closed-form law and disprove universal vanishing at the
next order m = 10.
Theorem 3.1 (Bipartite 4-Regular 1-Factorization Parity Law). Let H = (L ⊔ R, E) be any
bipartite 4-regular graph on m = 2k vertices (|L| = |R| = k). Identify each perfect matching
M of H with its bijection pM : L → R (after fixing bijections L ∼
= [k], R ∼
= [k]) and write
s(M ) := sgn(pM ) ∈ {−1, +1}. Then:
D2 (H) = (−1)k · 2

X

h

2

s(M1 ) + s(M2 ) + s(M3 ) + s(M4 )

i

−4

(16)

{M1 ,M2 ,M3 ,M4 }
k


= (−1) · 8 3 n4:0 (H) − n2:2 (H) ,
where the sum ranges over all unordered 1-factorizations {M1 , M2 , M3 , M4 } of H, and n4:0 (H) (resp.
n3:1 (H), n2:2 (H)) counts those 1-factorizations whose four matching signs have split (4, 0) (resp.
(3, 1), (2, 2)).
Proof. Because H is bipartite and 4-regular on 2k vertices, |E(H)| = 4k, and every permutation
π ∈ S2k supported on E(H) maps L → R and R → L bijectively, so π is a union of even-length
directed cycles. Any 2-cycle (u, v) would traverse the single undirected edge {u, v} twice, forcing
|E(π)| ≤ 2k − 1 and |E(π) ∪ E(σ)| ≤ 4k − 1 < 4k, impossible. Thus neither π nor σ has any 2-cycle
or fixed point.
Consequently, π decomposes uniquely into two edge-disjoint perfect matchings p1 : L → R and
p−1
2 : R → L, and σ decomposes uniquely into two edge-disjoint perfect matchings p3 : L → R and
2
p−1
4 : R → L, so (M1 , M2 , M3 , M4 ) is an ordered 1-factorization of H. The restriction of σ to L is
−1
p−1
4 ◦ p3 ∈ Sk ; if p4 ◦ p3 has c cycles on L, then σ has c even-length cycles on 2k vertices, so
k
sgn(σ) = (−1)2k−c = (−1)c = (−1)k · (−1)k−c = (−1)k sgn(p−1
4 ◦ p3 ) = (−1) s(M3 )s(M4 ).

Relabeling L or R multiplies all s(Mi ) by the same sign ε ∈ {±1}, leaving s(M3 )s(M4 ) invariant. Summing (−1)k s(M3 )s(M4 ) over all 4! = 24 orderings of a fixed unordered 1-factorization
{M1 , M2 , M3 , M4 }, each unordered pair {i, j} occurs as {M3 , M4 } in exactly 4 orderings (2 choices
for (M3 , M4 ) times 2 choices for (M1 , M2 )), yielding
X

X

(−1)k s(M3 )s(M4 ) = (−1)k · 4

24 orderings

1≤i<j≤4

4
h X

si sj = (−1)k · 2

si

2

i

−4 ,

i=1

using s2i = 1 (certified in Lean 4 by OV92.bip_1fac_24ordering_identity). Evaluating 2(S 2 − 4)
on |S| ∈ {4, 2, 0} gives +24 on (4:0), 0 on (3:1), and −8 on (2:2), yielding (16).
Definition 3.2 (Bipartite Bi-Circulant BiCirc(k; S)). For k ≥ 4 and a 4-element subset S ⊆ Zk , let
BiCirc(k; S) denote the 2k-vertex bipartite 4-regular graph with vertex bipartition L = Zk , R = Zk
and edge set {(i, i + d mod k) : i ∈ Zk , d ∈ S}.
Table 2 gives the complete classification for m ∈ {8, 10, 12}: every bipartite 4-regular graph
on 2k vertices is the complement in Kk,k of a (k − 4)-regular bipartite graph, so there is a unique
graph at m = 8 (K4,4 ), a unique graph at m = 10 (K5,5 − 5K2 ), and exactly four graphs at m = 12
corresponding to the four 2-factors of K6,6 (C12 , 2C6 , C8 ∪ C4 , 3C4 ). Thus:
9


Table 2: Complete census of all six bipartite 4-regular graphs on m ∈ {8, 10, 12} vertices plus two
m = 14 bipartite bi-circulants under Theorem 3.1 (#M : perfect matchings; #1-fac: unordered
1-factorizations).
m = 2k

#M

#1-fac

n4:0

n3:1

n2:2

D2 (H)

K4,4 (unique at m = 8)
K5,5 − 5K2 (unique at m = 10)
K6,6 − C12
K6,6 − 2C6
K6,6 − (C8 ∪ C4 )
K6,6 − 3C4

8
10
12
12
12
12

24
44
80
82
80
80

24
56
168
192
176
224

6
16
20
12
24
64

0
40
72
144
96
0

18
0
76
36
56
160

0
−384
−128
0
+128
+256

BiCirc(7; {0, 1, 2, 3})
BiCirc(7; {0, 1, 2, 4}) (Fano comp.)

14
14

144
144

456
512

64
64

280
448

112
0

−640
−1,536

Bipartite 4-regular graph H

• K5,5 − 5K2 has D2 = −384 ̸= 0 (with n2:2 = 0), disproving universal bipartite vanishing (Open
Problem 2 of [4]).
• For K4,4 , there are 576 labeled order-4 Latin squares; quotienting by the 4! = 24 permutations
of the four matching labels yields 576/4! = 24 unordered 1-factorizations, equivalently the
24 first-row-normalized order-4 Latin squares (ordering the four matchings by the partner
of vertex 0 ∈ L). By contrast, normalizing both first row and first column leaves 24/3! = 4
reduced order-4 Latin squares (1 from Z22 and 3 from Z4 ). Permuting the remaining three
rows produces 1 × 3! = 6 factorizations of type (4:0) from Z22 and 3 × 3! = 18 of type (2:2)
from Z4 , giving the exact 1:3 balance 3(6) − 18 = 0 (certified constructively in Lean 4 by
OV92.k44_exact_1fac_census_and_vanishing). At m = 12, K6,6 − 2C6 exhibits a second
exact 1:3 balance (12, 144, 36) =⇒ D2 = 0.

4

Complete All-(n, k) Determination of Graphs with e(Gc ) = 6

Every graph with e(Gc ) ≤ 5 is determined by its Laplacian characteristic polynomial Φ1 (L(G), x),
whereas at e(Gc ) = 6, Φ1 fails for every n ≥ 7 (via Laplacian-cospectral pairs at n ≥ 7 and triples at
n ≥ 8; see [8, 5, 3]). In [3, Theorem 4.2], we proved determination for e(Gc ) ≤ 5 across all 1 ≤ k ≤ n
and separated the known e(Gc ) = 6 Laplacian-cospectral pair and triple for 2 ≤ k ≤ n, leaving open
whether every pair with e(Gc ) = 6 separates for all 2 ≤ k ≤ n (Open Problem 3 of [3]).
Theorem 4.1 (Complete All-(n, k) Determination for e(Gc ) = 6). For every n ≥ 1 and every
2 ≤ k ≤ n (every higher hook immanant, including the permanental polynomial Φn ), every n-vertex
simple graph G with e(Gc ) = 6 is uniquely determined among all n-vertex simple graphs by its
Laplacian hook-immanantal polynomial Φk (L(G), x).
Proof. First, for every n-vertex graph G and every 1 ≤ k ≤ n, the trace coefficient satisfies

(n,k)
c1 (L(G))/ n−1
= tr(L(G)) = 2e(G). At degree n − 2, the identity permutation contributes
k−1
P
P 2
P
1 P
1
2
2
2
1≤i<j≤n di dj = 2 (( i di ) −
i di ) = 2 (4e(G) − M1 (G)) (where M1 (G) =
v dG (v) is the
2
first Zagreb index), while each transposition (i, j) contributes Lij Lji = Aij = Aij weighted by
2
ρ(2) (n, k) = 2k−n−1
n−1 , totaling ρ(2) (n, k) e(G). Since tr(L(G) ) = M1 (G) + 2e(G), we obtain the
equivalent identities
(n,k)

c2

(L(G))

n−1
k−1

=


1
4e(G)2 − M1 (G) + ρ(2) (n, k) e(G)
2

(17)


1
= 4e(G)2 − M1 (G) − 2e(G) + 1 + ρ(2) (n, k) e(G),
2

which specialize at k = 1 (ρ(2) = −1) to 12 (tr(L)2 − tr(L2 )) = 12 (4e2 − M1 − 2e) (certified in Lean 4 by OV92.c2_laplacian_trL2_identity and checked directly against Φk (L, x) in
10


src/verify_ov92.py). Therefore any graph G′ with Φk (L(G′ ), x) = Φk (L(G), x) must satisfy
e(G′ ) = e(G) (hence e(G′c ) = 6) and M1 (G′ ) = M1 (G) (equivalently M1 (G′c ) = M1 (Gc )).
Since e(Gc ) = 6 requires n2 ≥ 6, we have n ≥ 4. At n = 4 there is a unique graph (K4 ). For n = 5
(6 graphs with e(Gc ) = 6) and n = 6 (21 graphs with e(Gc ) = 6), direct exact integer evaluation of
Φk (L(G), x) at x ∈ {0, . . . , n} for every 2 ≤ k ≤ n confirms zero collisions (src/verify_ov92.py).
Assume now n ≥ 7. Deleting isolated vertices from H = Gc maps G bijectively onto one of the
68 unlabeled edge-minimal graphs H with 6 edges (spanning vmin (H) ≤ 12 non-isolated vertices).
Grouping the 68 graphs by M1 (H) yields 213 pairs (H1 , H2 ) sharing (c1 , c2 ) identically. For each

(n,k)
graph H, the normalized coefficients cr (H; n, k) := cr (L(Kn − H))/ n−1
k−1 (r ∈ {3, 4, 5}) are exact
rational functions in Q(n, k) obtained by summing Mλ (L(Kn − H)) ρλ (n, k) over non-trivial cycle
types λ of size ≤ r, where
ρλ (n, k) =

1
[tk−1 ] 1+t
(1 + t)n−|λ|

Q

c∈λ (t

c + (−1)c−1 )


n−1
k−1

.

In src/verify_ov92.py, the single-graph polynomial coefficients of c3 , c4 (degree ≤ 8 in n) and c5
(degree ≤ 10 in n) are computed by standalone-exact Newton interpolation over 10 and 12 consecutive
integers respectively (cross-checked directly against brute-force Φk evaluation on an individual graph
across all 1 ≤ k ≤ 6). Let Nr (n, k) ∈ Z[n, k] denote the cleared numerator of ∆cr (H1 , H2 ; n, k)
Q
e
over the common denominator r−1
d=1 (n − d), and let Nr (n, k) strip all factors of (k − 1) (valid since
er , N
er+1 ) ∈ Z[n]
k ≥ 2). Auditing all 213 same-M1 pairs via exact integer Sylvester resultants Resk (N
and exact Rational Root Theorem extraction of all integer roots n ≥ max(vmin (H1 ), vmin (H2 ), 5)
partitions the 213 pairs exhaustively into three classes (complete per-pair certificates archived in
data/e6_pair_certificates.json):
e3 ̸≡ 0, Resk (N
e3 , N
e4 ) ̸≡ 0, and no integer pair
1. 176 pairs resolved by (c3 , c4 ) alone: N
e3 and N
e4 . For the four
(n, k) with n ≥ max(vmin , 5) and 2 ≤ k ≤ n annihilates both N
Laplacian-cospectral pairs sharing (k−1) | gcd(N3 , N4 ) (indices (7, 22), (7, 29), (18, 25), (28, 43)),
∆c3 = −6(k − 1)(k − n)/((n − 2)(n − 1)), so after stripping (k − 1) the sole root is
k = n, where ∆c4 evaluates identically to the nonzero constants −18, −6, +6, +10 (Lean 4:
OV92.e6_permanent_constants).

2. 36 pairs resolved by (c3 , c4 , c5 ): This includes one finite-hit pair (1, 4) whose sole (c3 , c4 )e4 ̸≡ 0.
collision at (n, k) = (5, 3) has ∆c5 = 23 =
̸ 0, plus 35 pairs with ∆c3 ≡ 0 and N
2
Among the latter, Pair (22, 29) (K3 ∪ K1,3 vs. (K3 + e) ∪ P3 ) has N4 = 2(k − 1)(8k − 3kn −
31k + n2 + n + 36), whose k-discriminant is −23n2 + 154n − 191 < 0 for all n ≥ 6 (Lean 4:
OV92.pair_22_29_disc_neg), leaving zero real roots for k ≥ 2; and for all 34 remaining pairs,
e4 , N
e5 ) ̸≡ 0 has no integer (n, k) root with n ≥ max(vmin , 5) and 2 ≤ k ≤ n.
Resk (N
3. The unique (c1 , . . . , c4 )-identical pair (50, 53): H1 = P3 ∪ P5 and H2 = P4 ∪ P4 (vmin = 8)
satisfy ∆c1 = ∆c2 = ∆c3 = ∆c4 ≡ 0 identically for all (n, k), and
∆c5 (H1 , H2 ; n, k) =

−2(k − 1)(k − 2) Q5 (n, k)
,
(n − 4)(n − 3)(n − 2)(n − 1)

Q5 (n, k) := 5k 2 −2kn−27k+n2 −n+48.
(18)

For all n ≥ 8 and 3 ≤ k ≤ n, the exact sum-of-squares decomposition
4 Q5 (n, k) = (2n − 2k − 1)2 + 4(2k − 7)2 − 5 > 0
holds strictly: (i) if k ≥ 5, then 4(2k − 7)2 − 5 ≥ 36 − 5 = 31 > 0; (ii) if k = 4, then 4 Q5 (n, 4) =
(2n − 9)2 + 4 − 5 = (2n − 9)2 − 1 ≥ 72 − 1 = 48 > 0 (Lean 4: OV92.p3p5_c5_k4_positivity);
(iii) if k = 3, then 4 Q5 (n, 3) = (2n − 7)2 + 4 − 5 = (2n − 7)2 − 1 ≥ 92 − 1 = 80 > 0 (certified
across all n ≥ 8, 3 ≤ k ≤ n in Lean 4 by OV92.p3p5_c5_quad_pos_all), forcing ∆c5 ̸= 0.
Finally, for k = 2 and every n ≥ 8, write u := x − n so xIn − L(Kn − Hi ) = (uI8 + L(Hi )) ⊕
uIn−8 + Jn . Since L(Hi )18 = 0, the matrix determinant lemma gives


n
Φ1 (L(Kn − Hi ), x) = det(uIn + L(Hi )) 1 +
= x un−9 det uI8 + L(Hi ) .
u
11


Direct expansion of det(uI3 +L(P3 )) det(uI5 +L(P5 )) = u2 (u+1)(u+3)(u4 +8u3 +21u2 +20u+5)
and det(uI4 +L(P4 ))2 = u2 (u+2)2 (u2 +4u+2)2 yields det(uI8 +L(P3 ∪P5 ))−det(uI8 +L(P4 ∪
P
P4 )) = −u2 , proving (19) for all n ≥ 8. Similarly, in Φ2 = nv=1 (x − dv ) det((xI − L)[v c ]) − Φ1 ,
the n − 8 twin vertices v > 8 contribute −(n − 8)(u + 1)(x − 1)un−8 to ∆Φ2 , while for each
active vertex v ∈ [8] the matrix determinant lemma on Bv := uI7 + L(Hi )[v c ] gives


det (xI − L)[v c ] = un−8 det(Bv ) + 1⊤
7 adj(Bv )17 +


n−8
det(Bv ) ,
u

so ∆Φ2 /un−8 is a polynomial in (u, n) of degree at most 2 in n (since x − 1 = u + n − 1
multiplies n − 8 in the twin-vertex term). Evaluating this quadratic-in-n polynomial at the
four distinct values n ∈ {8, 9, 10, 11} (uniquely fixing and overdetermining every polynomial of
degree ≤ 2 in n; verified in src/verify_ov92.py) establishes the exact all-n ≥ 8 closed forms
∆Φ1 (P3 ∪ P5 )c , (P4 ∪ P4 )c ; L, x = −x(x − n)n−7 ,


(19)

h

∆Φ2 (P3 ∪ P5 )c , (P4 ∪ P4 )c ; L, x = −(x − n)n−8 (n − 5)x2 − (n2 − 5n + 2)x


i

+ (n − 4)(n + 3) .

(20)

Since n − 5 ≥ 3 > 0 and (n − 4)(n + 3) ≥ 44 > 0 for all n ≥ 8 (Lean 4:
OV92.p3p5_phi2_nonzero_all_n), ∆Φ2 never vanishes.
This exhausts all n ≥ 1 and all 2 ≤ k ≤ n.

5

Direct-Sum Suspension, Exhaustive n = 9 All-Hook Census, and
the Unique Self-Conjugate Φ5 -Co-Immanantal Pair

We first record a general generating-function identity for block-diagonal matrices governing how
co-immanantal pairs propagate under isolated-vertex suspension.
Proposition 5.1 (Multiplicative Direct-Sum and Pascal Suspension Law). For any n × n matrix B,
P
define F (B; t) := nj=0 Ej (B) tj . Then:
(a) For any block-diagonal matrix B1 ⊕ B2 , F (B1 ⊕ B2 ; t) = F (B1 ; t) F (B2 ; t), and in terms of
P
hook immanants, F (B; t) = (1 + t) nk=1 Φk (B) tk−1 .
(b) For any m-vertex graph H, M ∈ {L, A, Q}, and r ≥ 1 isolated vertices (n = m + r),
Φk (rK1 ∪ H; M, x) = x

r

r−1
X
i=0

!


r−1
Ek−1−i xIm − M (H)
i

(1 ≤ k ≤ m + r),

(21)

with the convention Ej = 0 for j < 0 or j > m. In particular, for r = 1:


Φk (K1 ∪ H; M, x) = x Ek−1 xIm − M (H) = x Φk−1 (H; M, x) + Φk (H; M, x) .

(22)

Proof. (a) Every subset S ⊆ V1 ⊔ V2 splits uniquely as S = S1 ⊔ S2 , with per((B1 ⊕
B2 )[S]) = per(B1 [S1 ]) per(B2 [S2 ]) and det((B1 ⊕ B2 )[S c ]) = det(B1 [S1c ]) det(B2 [S2c ]), giving
P
Ej (B1 ⊕ B2 ) =
a+b=j Ea (B1 )Eb (B2 ), i.e., F (B1 ⊕ B2 ; t) = F (B1 ; t)F (B2 ; t). The identity
Pn
F (B; t) = (1 + t) k=1 Φk (B)tk−1 is the generating-function form of Ej = Φj + Φj+1 . (b) Since
P
k−1 =
xIr − M (rK1 ) = xIr has F (xIr ; t) = xr (1 + t)r , part (a) gives m+r
k=1 Φk (rK1 ∪ H; M, x) t
F (xIr ⊕ (xIm − M (H)); t)/(1 + t) = xr (1 + t)r−1 F (xIm − M (H); t), whose coefficient of tk−1 is
(21).

12


To investigate Open Problem 1 of [3], we implemented standalone multi-threaded C++20
exhaustive generators and auditors (src/census_n9_hooks.cpp, src/audit_n9_exact.cpp) that
generate all 274,668 unlabeled 9-vertex graphs (matching OEIS A000088), evaluate all nine Laplacian
hook immanants Φ1 , . . . , Φ9 (L, x) via O(n3 ) Jacobi inversion (with an explicit direct-minor fallback
whenever det(xI − L) ≡ 0 (mod P ), encountering 0 singular fallbacks, and verifying the exact Merris
checksum Φ9 = E9 with 0 failures across all 274,668 graphs) at two independent prime moduli
(p1 = 109 + 7, x = 17; p2 = 109 + 9, x = 29), dynamically discover every colliding bucket across
all k = 1, . . . , 9 with zero hardcoded graph codes, and audit every colliding bucket for 2 ≤ k ≤ 9
100% exactly over Z[x] via 128-bit Bareiss/Ryser arithmetic at all 10 integer points x ∈ {0, . . . , 9}
(archiving the complete raw output in data/n9_census_audit.json).
Theorem 5.2 (Exhaustive n = 9 All-Hook Census and Unique Self-Conjugate Φ5 -Pair). Across all
274,668 unlabeled graphs on n = 9 vertices, the exact Z[x] collision counts of Φk (L(G), x) (1 ≤ k ≤ 9)
are given in Table 3. In particular:
(a) Every 9-vertex graph is uniquely determined by Φk (L(G), x) for each k ∈ {3, 4, 6, 7, 8}. Combined with the exhaustive n ≤ 8 census of [3, Theorem 5.1], this establishes nmin (k) ≥ 10 for
every k ∈ {3, 4, 6, 7, 8}.
(b) For k = 2, there are exactly 502 co-immanantal pairs (1,004 graphs, max bucket size 2), all 502
of which are also Φ1 -cospectral: 376 pairs consist of two connected graphs, and the remaining
126 pairs are precisely the 1-vertex suspensions (K1 ∪ Ga , K1 ∪ Gb ) of the 126 Φ2 -co-immanantal
(and Φ1 -cospectral) pairs at n = 8 from [3].
(c) At the self-conjugate hook k = 5 (n = 2k − 1 = 9), there is a unique non-isomorphic
co-immanantal pair (G1 , G2 ) = (K1 ∪ H1 , K1 ∪ H2 ) (dynamically discovered canonical codes
65,726,325,380 and 66,800,061,188). Combined with [3, Theorem 5.1] (n ≤ 8), this establishes
nmin (5) = 9. Here H1 and H2 are asymmetric (| Aut(H1 )| = | Aut(H2 )| = 1), non-isomorphic
8-vertex, 15-edge graphs with degree sequence (2, 3, 3, 4, 4, 4, 5, 5), sharing 12 edges
Eshared = {01, 16, 23, 26, 35, 37, 45, 46, 47, 56, 57, 67}
and differing by a single alternating 6-cycle rotation (0, 3, 1, 7, 2, 4):
E(H1 ) \ Eshared = {03, 17, 24},

E(H2 ) \ Eshared = {04, 13, 27}.

Moreover, (K1 ∪ H1 , K1 ∪ H2 ) is simultaneously Φ5 -co-immanantal on both L(G) and A(G),
Φ1 -cospectral on L(G), and Φ9 -co-permanental on Q(G):
Φ5 (L(Gi ), x) = 2x 35x8 − 1050x7 + 13650x6 − 100310x5 + 454955x4
− 1300990x3 + 2283510x2 − 2239734x + 934171 ,


Φ5 (A(Gi ), x) = 2x 35x8 − 70x5 − 300x4 − 80x2 − 56x + 26 .


Non-isomorphism (0 of 24 degree-preserving bijections), | Aut(H1 )| = | Aut(H2 )| = 1, and
direct 8 × 8 matrix evaluations E4 (−L(Hi )) = 1,868,342, E4 (−A(Hi )) = 52, and det(I8 −
L(Hi )) = −848 (via 70-term 4 × 4 generalized Laplace expansion) are certified directly from
the explicit adjacency lists in Lean 4 (OV 92 .h 1_ h2 _m at ri x_ de gr ee _a nd _n on is o , OV
92 .h 1_ h2 _d ir ec t_ E4 _l ap la ci an _e q , OV 92 .h 1_ h2 _d ir ec t_ E4 _a dj ac en cy _e q ,
OV 92 .h 1_ h2 _d ir ec t_ de t8 _l ap la ci an _e q ), while full 9-point Z[x] polynomial equality
across x ∈ {0, . . . , 8} is verified in sr c/ ve ri fy _o v9 2. py .
Remark 5.3 (Role of Self-Conjugate Parity Symmetry). For the self-conjugate hook k = 5
(n = 2k − 1 = 9), the hook character χ(5,14 ) vanishes on every odd permutation in S9 (in particular
P
ρ(2r) = 0 for all even-length cycles; cf. [3]), and on 8 vertices E4 (B) = |S|=4 per(B[S]) det(B[S c ]) is
invariant under swapping per ↔ det. This symmetry restricts ∆Φ5 (K1 ∪ Hi ; M, x) = x ∆E4 (M (Hi ))
13


Table 3: Complete exhaustive n = 9 all-hook census on L(G) (274,668 unlabeled graphs; archived
in data/n9_census_audit.json). All buckets for 2 ≤ k ≤ 9 are dynamically discovered and 100%
audited over Z[x] with 0 false positives.
k
1
2
3
4
5
6
7
8
9

Partition λ
9

(1 ) (det)
(2, 17 )
(3, 16 )
(4, 15 )
(5, 14 ) (self-conj.)
(6, 13 )
(7, 12 )
(8, 1)
(9) (per)

dim λ

Buckets

Graphs

Max bucket / structure

1
8
28
56
70
56
28
8
1

19,729
502
0
0
1
0
0
0
131

42,595
1,004
0
0
2
0
0
0
264

9
2 (376 conn. +126 K1 ∪ H; all Φ1 -cospec.)
Unique determination
Unique determination
Unique pair (K1 ∪ H1 , K1 ∪ H2 )
Unique determination
Unique determination
Unique determination
3 (112 both-connected; 17 with iso. v.; 98 Φ1 -cospec.)

Table 4: Exact Z[x] differences ∆Ej (xI8 − M (H1 , H2 )) (0 ≤ j ≤ 8) for the 8-vertex core (H1 , H2 ) of
the unique n = 9 Φ5 -co-immanantal pair.
j

∆Ej (L(H1 , H2 ))

∆Ej (A(H1 , H2 ))

∆Ej (Q(H1 , H2 ))

0
1
2
3
4
5
6
7
8

0
2x(x − 8)
2(3x2 − 22x + 16)
2(3x2 − 22x + 28)
0
−2(x − 4)(5x − 14)
−2(x − 4)(9x − 22)
−2(x − 2)(7x − 34)
−4(x − 6)(x − 2)

−2(x − 2)
−2x
−2(x − 1)
−2x
0
+2x
2(x − 3)
−6x
−6x

4(x − 4)2
2(x − 4)(7x − 24)
2(x − 4)(9x − 28)
2(x − 2)(5x − 24)
−8
−2(3x2 − 22x + 28)
−2(x − 2)(3x − 22)
−2(x − 10)(x − 2)
0

strictly to even-permutation terms, narrowing the space of distinguishing invariants relative to nonself-conjugate intermediate hooks k ∈ {3, 4, 6, 7, 8}. We emphasize that odd-permutation vanishing
alone does not force ∆E4 (M (H1 )) = ∆E4 (M (H2 )); rather, the exact equalities ∆E4 (L(H1 , H2 )) = 0
and ∆E4 (A(H1 , H2 )) = 0 are proved by full 9-point Z[x] matrix evaluation in src/verify_ov92.py
(with direct 8 × 8 matrix point evaluations at x ∈ {0, 1} and non-isomorphism certified in Lean 4).
Inspecting rows j = 3, 4, 5 of Table 4 on A(G) immediately yields an n = 11 self-conjugate
adjacency pair:
Corollary 5.4 (n = 11, k = 6 Adjacency Self-Conjugate Suspension Pair). Since ∆E3 (A(H1 , H2 )) =
−2x, ∆E4 (A(H1 , H2 )) = 0, and ∆E5 (A(H1 , H2 )) = +2x, applying Proposition 5.1(b) with r = 3
yields
∆Φ6 (3K1 ∪ H1 , 3K1 ∪ H2 ; A, x) = x3 ∆E3 (A) + 2 ∆E4 (A) + ∆E5 (A) = x3 (−2x + 0 + 2x) = 0.


Hence (3K1 ∪ H1 , 3K1 ∪ H2 ) is a non-isomorphic pair of 11-vertex graphs co-immanantal at the
self-conjugate hook Φ6 (A, x) (the triple-suspension algebra is certified for all x ∈ Z in Lean 4 by
OV 92 .s us pe nd 3_ ph i6 _p as ca l and OV 92 .u ni qu e_ n9 _a nd _n 11 _v an is hi ng , and full Z[x]
evaluation is verified over x ∈ {0, . . . , 11} in sr c/ ve ri fy _o v9 2. py ).

6

Formal Verification, Reproducibility, and Honest Scope

All computational and formal claims are backed by three independent, reproducible artifact layers
included in the deposit:
1. Zero-Import Constructive Lean 4.36.0 (lean/OV92DoobLinearityE6AndN9Hooks.lean):
Compiles with lean -DwarningAsError=true with zero imports, 0 sorry, 0 native_decide,
14


and 0 Classical.choice across all 41 audited theorems (data/lean_axioms_audit.txt),
covering: (A) the 5-variable polynomial reflection engine (11 soundness theorems); (B) the
16-term (2, 2) Cartesian-product block Möbius identity −2(c1 − c2 )4 , the 64-term K4 SRG
Möbius identity −24b1 (b1 − b2 )3 , the D = 4 and D = 5 Doob quartic expansions and affine-shift
linearity, exact D = 4 (q9 ) and D = 5 (q13 , both m = 1 and m = 2) Laplacian x3 -cancellations,
and leading-coefficient/multiplicity accounting (10 theorems); (C) the universal 24-ordering
1-factorization parity identity, constructive 24-factorization enumeration of K4,4 , and the
m ∈ {8, 10, 12, 14} census formula checks (3 theorems); (D) the exact Laplacian c2 / dim and
tr(L2 ) = M1 + 2e identity, the SOS decomposition, explicit k = 4 bound (2n − 9)2 + 4 − 5 =
(2n − 9)2 − 1 ≥ 48, strict positivity Q5 (n, k) > 0 (∀n ≥ 8, 3 ≤ k ≤ n), non-vanishing of
∆Φ2 ((P3 ∪ P5 )c , (P4 ∪ P4 )c ) (∀n ≥ 8), Pair (22, 29) negative discriminant, permanent constants
(−18, −6, +6, +10), and pair accounting (9 theorems); (E) the 1- and 3-vertex Pascal suspension
identities, direct 8 × 8 matrix proofs of non-isomorphism, | Aut(H1 )| = | Aut(H2 )| = 1,
E4 (−L(Hi )) = 1,868,342, E4 (−A(Hi )) = 52, and det(I8 − L(Hi )) = −848, symbolic n = 9 and
n = 11 suspension vanishing for all x ∈ Z, and census dimension accounting (8 theorems).
2. Pure-Stdlib Zero-Float Python Suite (src/verify_ov92.py, tests/test_ov92.py):
Passes AST self-audit AST=(0,0,0) (zero float literals, zero float() calls, zero / divisions),
runs side-effect-free under python3 -B -m pytest -p no:cacheprovider -W error, independently verifies Theorems 2.4–5.2 and Corollary 5.4 (including both D = 4 and D = 5 direct
m = 1, 2 convolutions, standalone-exact 10-point/12-point (c3 , c4 , c5 ) interpolation, per-pair
certificates for all 213 same-M1 pairs in data/e6_pair_certificates.json, and independent
unpacking of the C++20 canonical codes in data/n9_census_audit.json).
3. Standalone C++20 Exhaustive n = 9 Census and Dynamic Exact Z[x] Auditor
(src/census_n9_hooks.cpp, src/audit_n9_exact.cpp): Compiles warning-free under -Wall
-Wextra -Werror -O3 -std=c++20, generates all 274,668 unlabeled 9-vertex graphs, evaluates
all nine hooks with an explicit singularity fallback and Merris Φ9 = E9 checksum (0 failures),
dynamically discovers every colliding bucket without hardcoded codes, audits all 502 (k = 2),
1 (k = 5), and 131 (k = 9) buckets over Z[x] via 128-bit Bareiss/Ryser arithmetic (0 false
positives), and archives the full summary in data/n9_census_audit.json (indexed together
with all SHA-256 digests in data/verification_report.json).
Remark 6.1 (Honest Scope). The Lean 4 module formally certifies the algebraic, combinatorial, Diophantine, and explicit 8 × 8 matrix cores enumerated above; it does not formalize general associationscheme graph theory (proved analytically in Section 2), the 274,668-graph C++20 enumeration
(audited over Z[x] in src/audit_n9_exact.cpp and archived in data/n9_census_audit.json), the
213-pair Sylvester resultant loop (verified in exact integer arithmetic in src/verify_ov92.py and
archived per pair in data/e6_pair_certificates.json), or the m ∈ {10, 12, 14} 1-factorization
enumerations (computed from first principles in src/verify_ov92.py). Additionally, the lower
bounds nmin (5) = 9 and nmin (k) ≥ 10 (k ∈ {3, 4, 6, 7, 8}) combine our exhaustive n = 9 census with
the exhaustive n ≤ 8 census of [3].

7

Open Problems for the Distributed Frontier

Open Problem 7.1 (Exact Smallest Order nmin (3) and Connected n = 10 Pairs). Theorem 5.2
proves nmin (5) = 9 and nmin (k) ≥ 10 for k ∈ {3, 4, 6, 7, 8}, while K1 ∪ H1 vs. K1 ∪ H2 is disconnected.
Does there exist a connected Φk (L, x)-co-immanantal pair for any 3 ≤ k ≤ n−1 at n = 10 (12,005,168
graphs), and what is the exact value of nmin (3)?
Open Problem 7.2 (Higher-Hook Doob Interaction at Φ6 and Φ7 ). Theorem 2.4 proves that
∆T4 (D(m, n′ ) − H(D, 4)) is strictly linear in the number m of Shrikhande factors at Φ5 . Does a nontrivial quadratic interaction ∆2 T5 or ∆2 T6 emerge at Φ6 or Φ7 on Doob2 (256)−2 Doob1 (256)+H(4, 4),
or does linearity persist until cross-factor cycles couple?
15


Open Problem 7.3 (Complete e(Gc ) = 7 Threshold and Asymmetric Bipartite D2 Divisibility).
Does Theorem 4.1 extend to e(Gc ) = 7 for all 3 ≤ k ≤ n−1, or does the first higher-hook complementsparse co-immanantal pair appear at e(Gc ) = 7? Independently, every symmetric bipartite 4-regular
graph in Table 2 satisfies 128 | D2 (H); does there exist an asymmetric bipartite 4-regular graph on
m ≥ 14 vertices with D2 (H) ̸≡ 0 (mod 128) (testing the sharpness of 8 | D2 (H) in Theorem 3.1)?

References
[1] A. E. Brouwer, A. M. Cohen, and A. Neumaier. Distance-Regular Graphs, volume 18 of Ergebnisse
der Mathematik und ihrer Grenzgebiete (3). Springer-Verlag, Berlin, 1989.
[2] M. Doob. On characterizing certain graphs with four eigenvalues by their spectra. Linear Algebra
and its Applications, 3(4):461–482, 1970.
[3] L. Eriksson. Bose–Mesner hook-immanant blindness, the exact −24 ∆N (K4 )(x − µ) separation
law for strongly regular graphs, unconditional self-conjugate determination, and the sharp
n ≤ 8 co-immanantal hierarchy. AI Research Repository ARR-2026-6KEQVHJ0DK9H3832, https:
//airr.science/papers/ARR-2026-6KEQVHJ0DK9H3832/, 2026.
[4] L. Eriksson. Universal derivative collapse of higher hook immanants on symmetric association
schemes, the two-integer separation law for strongly regular graphs, critical 4-regular 2-factor obstructions, and exact Φ6 /Φ7 resolutions. AI Research Repository ARR-2026-10P0H93CS38VEVKG,
https://airr.science/papers/ARR-2026-10P0H93CS38VEVKG/, 2026.
[5] X. Li and W. Wang. On the Laplacian spectral determination of graphs with few missing edges.
Preprint, 2026.
[6] D. E. Littlewood. The Theory of Group Characters and Matrix Representations of Groups.
Oxford University Press, Oxford, 1940.
[7] R. Merris and W. Watkins. Inequalities and identities for generalized matrix functions. Linear
Algebra and its Applications, 64:223–242, 1985.
[8] E. R. van Dam and W. H. Haemers. Which graphs are determined by their spectrum? Linear
Algebra and its Applications, 373:241–272, 2003.

16
