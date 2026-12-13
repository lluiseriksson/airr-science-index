# Integral Smith Normal Forms of Signed Graphs: Block-Cut Congruence Splitting, Closed-Form Frustrated Cactus Flowers, Complete Bicyclic Bridges, and Double-Cover 2-Primary Interleaving

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-413NDN10VG8TTBA4/](https://airr.science/papers/ARR-2026-413NDN10VG8TTBA4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-413NDN10VG8TTBA4/ARR-2026-413NDN10VG8TTBA4-v2.pdf](https://airr.science/papers/ARR-2026-413NDN10VG8TTBA4/ARR-2026-413NDN10VG8TTBA4-v2.pdf)
- **AIRR Identifier:** `ARR-2026-413NDN10VG8TTBA4` (`v2`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** signed graph, signed Laplacian, Smith normal form, block-cut decomposition, cactus flower, bicyclic bridge, signed double cover, 2-lift, critical group, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.75/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026413ndn10vg8ttba4.v2](https://n2t.net/ark:/77985/a1arr2026413ndn10vg8ttba4.v2)

## How to Cite

> Lluis Eriksson (2026). Integral Smith Normal Forms of Signed Graphs: Block-Cut Congruence Splitting, Closed-Form Frustrated Cactus Flowers, Complete Bicyclic Bridges, and Double-Cover 2-Primary Interleaving. AIRR.SCIENCE, ARR-2026-413NDN10VG8TTBA4 (v2). https://airr.science/papers/ARR-2026-413NDN10VG8TTBA4/

```bibtex
@article{arr_2026_413ndn10vg8ttba4,
  author  = {Lluis Eriksson},
  title   = {{Integral Smith Normal Forms of Signed Graphs: Block-Cut Congruence Splitting, Closed-Form Frustrated Cactus Flowers, Complete Bicyclic Bridges, and Double-Cover 2-Primary Interleaving}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-413NDN10VG8TTBA4 (v2)},
  url     = {https://airr.science/papers/ARR-2026-413NDN10VG8TTBA4/},
}
```

## Abstract

We develop a unified integral Smith normal form (SNF) theory over Z for finite simple signed graphs (G, sigma) via their signed vertex-edge incidence matrices B^sigma(G), signed Laplacians L(G, sigma) = B^sigma(G) B^sigma(G)^T, and canonical signed double covers G_tilde^sigma. First, we establish the exact incidence SNF SNF(B^sigma(G)) = (1^{n-c_b-c_u}, 2^{c_u}, 0^{min(n,m)-(n-c_b)}), switching-congruence invariance L(G, sigma^U) = D_U L(G, sigma) D_U, Cauchy-Binet divisibility 4^{c_u} | prod_{s_i>0} s_i(L(G, sigma)), and signature-invariant F2-corank rigidity |{i: 2 | s_i(L(G, sigma))}| = n - rank_{F2}(L(G)) (Theorem 2.1). Second, via the symmetric Hadamard block involution H = [[I_n, I_n], [I_n, -I_n]] (H^2 = 2I_{2n}), we prove H L(G_tilde^sigma) H = 2(L(G) (+) L(G, sigma)) and H(L(G) (+) L(G, sigma))H = 2 L(G_tilde^sigma), yielding exact odd-prime isomorphism coker_odd(L(G_tilde^sigma)) ~= coker_odd(L(G)) (+) coker_odd(L(G, sigma)), a sharp factor-of-2 invariant-factor sandwich |v_2(s_i(L(G_tilde^sigma))) - v_2(s_i(L(G) (+) L(G, sigma)))| <= 1 (attained at both +1 and -1), and the spanning-tree law 2 tau(G_tilde^sigma) = tau(G) det L(G, sigma) for connected unbalanced graphs (Theorem 2.2). Third, we prove exact balanced-block congruence splitting: whenever (G, sigma) = (H, sigma|_H) U_v (B, sigma|_B) meets at a single cut vertex v and B is balanced, an explicit matrix P in SL_n(Z) yields P L(G, sigma) P^T = L(H, sigma|_H) (+) L_v(B), unifying arbitrary signed forest attachment, root-vertex invariance Q^T L_v(B) Q = L_c(B), the complete 3-case unicyclic dichotomy, and an additive block-cut F2-corank law giving dim ker_{F2}(L(G, sigma)) = 1 + #{even cycles of G} for every connected signed cactus (Theorem 3.1). Fourth, we resolve the arbitrary-b_- frustrated cactus flower problem completely: explicit U, V in GL_n(Z) collapse L(W * F, sigma) to I_{n-b-1} (+) diag({l_i^+}) (+) M_arrow({l_j^-}), and a complete minor classification yields the closed-form SNF of M_arrow(l_1,...,l_k) for all k >= 1 via determinantal divisors d_r = 2^{max(0, min(2, r - c))} G_{r-2} (2 <= r <= k) and d_{k+1} = 4 S_k(l) (Theorem 4.1). Fifth, we generalize flower collapse to bridge-supported signed cactus trees M_tree(T; {(u_j, l_j^-)}) (where no cycle block separates two frustrated cycles) with Zaslavsky TU-forest determinant expansion and complete the 3-regime bicyclic bridge classification covering (+,+), (+,-), and (-,-) regimes with arbitrary non-hub forests and a corrected, fully rigorous (d+2)x(d+2) cofactor and F2-corank proof (Theorem 5.1). Verified by 1,253 pure-integer AST-audited assertions (11,368 AST nodes, 0 floats, 0 true divisions, 6/6 pytest) and 20 modular Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorryAx, 0 Mathlib).

## Full Text

Integral Smith Normal Forms of Signed Graphs:
Block-Cut Congruence Splitting, Closed-Form
Frustrated Cactus Flowers,
Complete Bicyclic Bridges, and Double-Cover
2-Primary Interleaving
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
7 December 2026
Abstract
We develop a unified integral Smith normal form (SNF) theory over Z for finite
simple signed graphs (G, σ) (σ : E(G) →{+1, −1}) via their signed vertex–edge in-
cidence matrices Bσ(G), signed Laplacians L(G, σ)
=
Bσ(G)Bσ(G)T , and canonical
signed double covers eGσ.
First, we establish the exact incidence SNF SNF(Bσ(G)) =
(1n−cb−cu, 2cu, 0min(n,m)−(n−cb)), switching-congruence invariance L(G, σU) = DUL(G, σ)DU,
Cauchy–Binet divisibility 4cu | Q
si>0 si(L(G, σ)), and signature-invariant F2-corank rigid-
ity |{i : 2 | si(L(G, σ))}| = n −rankF2(L(G)) (Theorem 2.1).
Second, via the sym-
metric Hadamard block involution H =
 In
In
In −In

(H2 = 2I2n), we prove HL( eGσ)H =
2(L(G) ⊕L(G, σ)) and H(L(G) ⊕L(G, σ))H = 2L( eGσ), yielding exact odd-prime isomor-
phism cokerodd(L( eGσ)) ∼= cokerodd(L(G)) ⊕cokerodd(L(G, σ)), a sharp factor-of-2 invariant-
factor sandwich |v2(si(L( eGσ))) −v2(si(L(G) ⊕L(G, σ)))| ≤1 (attained at both +1 and
−1), and the spanning-tree law 2 τ( eGσ) = τ(G) det L(G, σ) for connected unbalanced
graphs (Theorem 2.2). Third, we prove exact balanced-block congruence splitting: whenever
(G, σ) = (H, σ|H) ∪v (B, σ|B) shares a single cut vertex v and B is balanced, an explicit
matrix P ∈SLn(Z) yields PL(G, σ)P T = L(H, σ|H) ⊕Lv(B), unifying arbitrary signed forest
attachment, the complete 3-case unicyclic dichotomy, and an additive block-cut F2-corank
law giving dim kerF2(L(G, σ)) = 1 + #{even cycles of G} for every connected signed cactus
(Theorem 3.1). Fourth, we resolve the arbitrary-b−frustrated cactus flower problem completely:
explicit U, V ∈GLn(Z) collapse L(W ∗F, σ) to In−b−1 ⊕diag({ℓ+
i }) ⊕Marrow({ℓ−
j }), and a
complete minor classification yields the closed-form SNF of Marrow(ℓ1, . . . , ℓk) for all k ≥1
via determinantal divisors dr = 2max(0,min(2,r−c))Gr−2 (2 ≤r ≤k) and dk+1 = 4Sk(ℓ)
(Theorem 4.1). Fifth, we generalize flower collapse to bridge-supported signed cactus trees
Mtree(T; {(uj, ℓ−
j )}) (where no cycle block separates two frustrated cycles) with Zaslavsky TU-
forest determinant expansion and complete the 3-regime bicyclic bridge classification—covering
the balanced–balanced (+, +), balanced–frustrated (+, −), and frustrated–frustrated (−, −)
regimes with arbitrary non-hub forests and a corrected, fully rigorous cofactor and F2-corank
proof (Theorem 5.1). All theorems are backed by an AST-audited pure-integer Python verifier
(1,253 assertions, 11,368 AST nodes, 0 floats, 0 true divisions, 6/6 adversarial pytest) and 20
modular Lean 4.36.0 theorems (-DwarningAsError=true, zero sorryAx, zero Mathlib).
1
Introduction
Signed graphs (G, σ), consisting of a finite simple graph G = (V, E) equipped with an edge
signature σ : E →{+1, −1}, were systematically developed by Zaslavsky [10]. Their signed
Laplacian L(G, σ) = D(G) −Aσ(G) = Bσ(G)Bσ(G)T [6, 2] continuously interpolates between the
1
AIRR.SCIENCE  ·  ARR-2026-413NDN10VG8TTBA4 v2  [math.CO]  7 Dec 2026


--- PAGE ---

classical combinatorial Laplacian L(G) (σ ≡+1), whose integral cokernel is the Jacobian or critical
group of G [1, 7], and the signless Laplacian Q(G) (σ ≡−1) [4]. While the unoriented incidence
SNF of Q(G) is completely controlled by graph bipartiteness [5], general signed graphs decouple
cycle length parity from cycle frustration: a signed graph may contain frustrated even cycles (even
length, sign product −1) and balanced odd cycles (odd length, sign product +1). At the same time,
every signed graph (G, σ) determines a canonical 2-lift (signed double cover) eGσ [3], whose critical
group relates to those of G and (G, σ) through covering-graph exact sequences [9].
Major Improvements Over Version 1.
This second version substantially extends and corrects
v1 of ARR-2026-413NDN10VG8TTBA4:
1. Resolution of the arbitrary-b−frustrated cactus flower SNF problem: v1 reduced mixed-sign
flowers to the arrow matrix Marrow(ℓ−
1 , . . . , ℓ−
b−) and computed its determinant, leaving the
invariant factors open for b−≥3. Theorem 4.1(2) establishes an exact closed-form formula
for every determinantal divisor dr(Marrow) and every invariant factor sr(Marrow) for all k ≥1
and arbitrary lengths ℓ1, . . . , ℓk ≥1.
2. Balanced-block congruence splitting and additive block-cut F2-corank: Theorem 3.1 replaces
v1’s ad-hoc pendant peeling with an exact SLn(Z) congruence splitting PL(H ∪v B, σ)P T =
L(H, σ|H)⊕eLv(B) for arbitrary balanced cut-vertex blocks B, immediately yielding arbitrary-
vertex forest invariance (resolving v1’s abstract-versus-body mismatch) and the universal
additive F2-corank identity dim kerF2(L(G, σ)) = 1 + P
i dim kerF2(Lvi(Bi)).
3. Complete 3-regime bicyclic bridges and bridge-supported signed cactus trees: Theorem 5.1
generalizes flower collapse to bridge-supported signed cactus trees Mtree, establishes the
missing balanced–balanced (+, +) bridge law (1n−3, gcd(a, b), lcm(a, b), 0), and replaces v1’s
flawed F2-kernel argument and cofactor-dimension typo in the (−, −) proof with a clean,
completely rigorous proof.
4. Double-cover odd-prime splitting and sharp 2-primary sandwich: Theorem 2.2 gives a short,
self-contained matrix proof via HL( eGσ)H = 2(L(G) ⊕L(G, σ)) of odd-prime cokernel
splitting, the sharp invariant-factor bound |v2(si(L( eGσ))) −v2(si(L(G) ⊕L(G, σ)))| ≤1, and
the spanning-tree identity 2 τ( eGσ) = τ(G) det L(G, σ).
5. Formalization and verification upgrade: All v1 definitions (including χU and leaf labels) are
fixed; the pure-integer verifier expands to 1,253 assertions (6/6 adversarial pytest, 0 floats,
0 true divisions), and the standalone Lean 4.36.0 suite expands from 16 scalar lemmas to 20
modular matrix, congruence, determinant, and 2-adic theorems across 4 modules.
Honest Verification Scope.
The analytical proofs of Theorems 2.1–5.1 hold for all finite
simple signed graphs (G, σ) (n ≥1, m ≥0), all unicyclic lengths k ≥3, all mixed-sign flowers
(b ≥1, ℓi ≥3), all bridge-supported signed cactus trees, and all bicyclic bridges (a, b ≥3,
d ≥0). The self-auditing Python script scripts/verify signed graph snf v2.py (11,368 AST
nodes, float literals=0, float calls=0, true divs=0, banned imports=0) verifies 1,253 exact
integer assertions across finite test families and random non-canonical switchings, complemented
by 6/6 adversarial tests in tests/test signed graph snf v2.py. The Mathlib-free Lean 4.36.0
package SignedGraphSNF verifies 20 core algebraic, 2 × 2/3 × 3/4 × 4 matrix congruence and
determinant, and 2-adic divisibility theorems under -DwarningAsError=true with zero sorryAx
and zero Lean.ofReduceBool; it does not formalize general n × n Smith normal forms or finite
graph theory libraries over Z.
2


--- PAGE ---

2
Signed Incidence SNF, F2-Corank Rigidity, and Double-Cover
Interleaving
Let G = (V, E) be a finite simple graph with |V | = n ≥1, |E| = m ≥0, and signature
σ : E →{+1, −1}. Fix an arbitrary reference orientation e = (u →v) for each edge e ∈E,
and define the signed incidence matrix Bσ(G) ∈{−1, 0, +1}n×m by placing +1 in row u and
−σ(e) in row v of column e. Then L(G, σ) := Bσ(G)Bσ(G)T has entries L(G, σ)xx = degG(x) and
L(G, σ)xy = −σ(xy) for xy ∈E (0 otherwise), independent of the reference orientation. For any
vertex subset U ⊆V , define the switching sign function χU : V →{+1, −1} by χU(v) = −1 if
v ∈U and χU(v) = +1 if v /∈U, and let DU := diag(χU(v))v∈V ∈GLn(Z). The switched signature
σU(uv) := χU(u)σ(uv)χU(v) satisfies
L(G, σU) = DU L(G, σ) DU,
(1)
so switching preserves the integral congruence class and hence the Smith normal form SNF(L(G, σ))
over Z. A connected component H of (G, σ) is balanced if every cycle in H has positive sign product
(equivalently, σU|H ≡+1 for some U ⊆V (H)) and unbalanced otherwise [10]. Throughout, we write
SNF(M) = (s1(M), . . . , sr(M)) for the non-negative invariant factors ordered with s1 | s2 | · · · | sk
followed by r −k zeros, and dj(M) = Qj
i=1 si(M) for the j-th determinantal divisor (the gcd of all
j × j minors of M, with d0(M) = 1) [8].
Theorem 2.1 (Signed Incidence SNF, 4cu Divisibility, and F2-Corank Rigidity). Let (G, σ) be any
finite simple signed graph on n ≥1 vertices and m ≥0 edges with cb balanced connected components
and cu unbalanced connected components. Then:
1. Signed incidence SNF: rank(Bσ(G)) = n −cb ≤m, and over Z,
SNF
Bσ(G)

=

1n−cb−cu, 2cu, 0min(n,m)−(n−cb)
.
(2)
2. Signed Laplacian rank and 4cu divisibility: rank(L(G, σ)) = n −cb, and
4cu


Y
si(L(G,σ))>0
si
L(G, σ)

.
3. Signature-invariant F2-corank rigidity: For every signature σ : E(G) →{+1, −1}, the count
of even invariant factors of L(G, σ) (counting zero factors) depends solely on G:


{i ∈{1, . . . , n} : 2 | si(L(G, σ))}


 = n −rankF2
L(G)

.
(3)
Proof. (1) Write Bσ(G) = Lc
j=1 Bσ(Hj) over the c = cb + cu connected components Hj of order
Nj and size Mj. On each component Hj, choose a spanning tree Tj and a switching subset
Uj ⊆V (Hj) such that σUj(e) = +1 for every e ∈E(Tj). Let Dj = diag(χUj) ∈GLNj(Z) and let
Λj = diag(χUj(tail(e)))e∈E(Hj) ∈GLMj(Z), where tail(e) is the tail of the reference orientation of e.
For each edge e = (u →v), column e of DjBσ(Hj)Λj equals χUj(u)(χUj(u)eu −σ(e)χUj(v)ev) =
eu −σUj(e)ev, which is the signed incidence column of (Hj, σUj).
 If Hj is balanced, every chord edge e /∈Tj also has σUj(e) = +1 [10], so DjBσ(Hj)Λj =
∂1(Hj) is the classical oriented incidence matrix of Hj. Its Nj −1 tree columns contain an
(Nj −1)×(Nj −1) minor equal to ±1 and satisfy 1T
Nj∂1(Hj) = 0T [5], so its nonzero invariant
factors are (1Nj−1) and its rank is Nj −1.
 If Hj is unbalanced, there exists a chord edge e0 = (u →v) /∈Tj with σUj(e0) = −1 [10].
The columns of Tj form ∂1(Tj) (which spans ker(1T
Nj) ∩ZNj and has an (Nj −1) × (Nj −1)
minor ±1), while column e0 is eu + ev with 1T
Nj(eu + ev) = 2. Adding all rows to row 1
3


--- PAGE ---

shows | det(BσUj (Tj + e0))| = 2.
Meanwhile, every column e of DjBσ(Hj)Λj satisfies
1T
Nj(eu −σUj(e)ev) ∈{0, 2} ⊆2Z, so every Nj × Nj minor is even. Hence dNj−1 = 1 and
dNj = 2, giving nonzero invariant factors (1Nj−1, 2) and rank Nj.
Because every nonzero invariant factor across all c components lies in {1, 2} and 1 | 2, the SNF
of the direct sum simply concatenates the nonzero invariant factors, yielding n −cb −cu ones, cu
twos, rank n −cb, and min(n, m) −(n −cb) zeros, establishing (2).
(2) Orthogonal block decomposition L(G, σ) = Lc
j=1 Bσ(Hj)Bσ(Hj)T gives rank(L(G, σ)) =
rank(Bσ(G)) = n −cb and factors Q
si>0 si(L(G, σ)) multiplicatively over the c components. On
each unbalanced component Hj, L(Hj, σ) is nonsingular and Cauchy–Binet gives det L(Hj, σ) =
P
|S|=Nj(det Bσ(Hj)S)2. By part (1), 2 | det Bσ(Hj)S for every Nj-subset S ⊆E(Hj), so 4 |
det L(Hj, σ). Multiplying over the cu unbalanced components gives 4cu | Q
si>0 si(L(G, σ)).
(3) Since −1 ≡+1 (mod 2), L(G, σ) ≡L(G) (mod 2) entrywise for all σ. If UL(G, σ)V =
diag(s1, . . . , sn) with U, V ∈GLn(Z), reducing modulo 2 preserves rank over F2 because U, V ∈
GLn(F2). Thus rankF2(L(G)) = |{i : si ≡1 (mod 2)}|, proving (3).
We now connect (G, σ) to its canonical signed double cover (2-lift) eGσ [3, 9], whose vertex set
is V × {+, −} and where each edge e = uv ∈E(G) lifts to the two edges (u, +)(v, +), (u, −)(v, −)
when σ(e) = +1, and to the crossed edges (u, +)(v, −), (u, −)(v, +) when σ(e) = −1.
Theorem 2.2 (Signed Double-Cover Odd-Prime Splitting, Sharp Factor-of-2 Sandwich, and
Spanning-Tree Law). Let (G, σ) be any finite simple signed graph on n ≥1 vertices with canonical
signed double cover eGσ, and let H :=
In
In
In
−In

∈Z2n×2n. Then:
1. Dual Hadamard block identities: Writing B := L(G) ⊕L(G, σ),
H L( eGσ) H = 2 B
and
H B H = 2 L( eGσ).
(4)
2. Exact odd-prime isomorphism and sharp 2-primary sandwich: For every index i ∈{1, . . . , 2n},
si
L( eGσ)
 


 2 si
L(G) ⊕L(G, σ)

and
si
L(G) ⊕L(G, σ)
 


 2 si
L( eGσ)

.
(5)
Consequently, for every odd prime p ≥3, L( eGσ) ∼Z(p) L(G) ⊕L(G, σ) and
cokerodd
L( eGσ)
 ∼= cokerodd
L(G)

⊕cokerodd
L(G, σ)

,
where cokerodd(M) denotes either coker(M) ⊗Z Z[1
2] or the odd-primary torsion subgroup of
coker(M) (both isomorphisms hold because zero-factor multiplicities also coincide). At p = 2,
si(L( eGσ)) = 0 ⇐⇒si(B) = 0 and for every nonzero factor,


v2
si(L( eGσ))

−v2
si(L(G) ⊕L(G, σ))


 ≤1,
(6)
with both +1 and −1 attained (already on C−
4 ).
3. Exact spanning-tree law: If G is connected and (G, σ) is unbalanced, then eGσ is connected
and its spanning-tree count τ( eGσ) satisfies
2 τ( eGσ) = τ(G) det L(G, σ).
(7)
In particular, 2 | τ( eGσ) for every connected unbalanced signed graph.
4


--- PAGE ---

Proof. (1) Decompose the adjacency matrix of G as A(G) = A+ +A−, where A+ (resp. A−) records
the edges with σ(e) = +1 (resp. σ(e) = −1). Ordering the vertices of eGσ as (V × {+}, V × {−}),
we have
L( eGσ) =
D −A+
−A−
−A−
D −A+

,
while L(G) = D −A+ −A−and L(G, σ) = D −A+ + A−. Direct block multiplication using
H = HT gives
H
D −A+
−A−
−A−
D −A+

H =
2(D −A+ −A−)
0
0
2(D −A+ + A−)

= 2
L(G) ⊕L(G, σ)

.
Since H2 = 2I2n, multiplying on both sides by H gives 2HBH = H2L( eGσ)H2 = 4L( eGσ), and
dividing by 2 yields HBH = 2L( eGσ).
(2) Recall the elementary minimax characterization of p-local invariant factors over the PID
Z(p) [8]: if N = XMY where M, X, Y ∈Zk×k and det Y̸ = 0, then si(M) | si(N) for all 1 ≤i ≤k.
Indeed, for any prime p, let M = U diag(pa1, . . . , pak)V over Z(p) (0 ≤a1 ≤· · · ≤ak ≤∞,
interpreting p∞= 0).
For any fixed 1 ≤i ≤k, the lattice W = V −1(0i−1 × Zk−i+1
(p)
) has
rank k −i + 1 and satisfies M(W) ⊆paiZk
(p).
Because det Y̸ = 0, the saturated preimage
W ′ = {z ∈Zk
(p) : Y z ∈W} is a pure Z(p)-submodule of rank k −i + 1 (so Zk
(p)/W ′ is free of
rank i −1), and N(W ′) = XMY (W ′) ⊆XM(W) ⊆paiZk
(p). Reducing modulo pai shows that
N mod pai annihilates a direct summand of rank k −i + 1, whence at most i −1 invariant factors
of N fail to be divisible by pai; therefore pai | si(N). Since p is arbitrary, si(M) | si(N).
Applying this to both identities in (4) (noting det H = (−2)n̸ = 0) immediately yields (5). For
any odd prime p ≥3, vp(2) = 0, so (5) forces vp(si(L( eGσ))) = vp(si(B)) for every i. At p = 2, (5)
implies si(L( eGσ)) = 0 ⇐⇒si(B) = 0 and |v2(si(L( eGσ)))−v2(si(B))| ≤1. Sharpness is witnessed
by C−
4 : its double cover is C8 with SNF(L(C8)) = (16, 8, 0), whereas SNF(L(C4) ⊕L(C−
4 )) =
SNF((12, 4, 0) ⊕(12, 2, 2)) = (14, 2, 2, 4, 0), realizing v2( eGσ) −v2(B) = −1 at i = 5, 6 and +1 at
i = 7.
(3) If G is connected and unbalanced, any negative cycle lifts to a path connecting (v, +) to
(v, −), so eGσ is connected. Thus L( eGσ) has a unique zero eigenvalue (with eigenvector 12n), and
by (4), L( eGσ) is orthogonally similar over Q (via
1
√
2H) to L(G)⊕L(G, σ). Comparing the product
of the 2n −1 nonzero eigenvalues on both sides via Kirchhoff’s Matrix–Tree Theorem gives
2n τ( eGσ) =
n τ(G)

· det L(G, σ),
and dividing by n yields (7). Since 4 | det L(G, σ) by Theorem 2.1(2), 2 | τ( eGσ).
Remark 2.3. Theorem 2.2(2) complements Reiner and Tseng [9], who describe the kernel of the
covering map between critical groups of 2-lifts via exact sequences of voltage groups; the dual
Hadamard equations (4) directly yield the sharpest possible elementwise 2-adic interleaving (6)
between all 2n invariant factors of L( eGσ) and L(G) ⊕L(G, σ).
3
Balanced-Block Congruence Splitting, Additive Block-Cut F2-
Corank, and Unicyclic Classification
Given a connected graph B and a vertex v ∈V (B), let Lv(B) denote the reduced unsigned
Laplacian obtained from L(B) by deleting row v and column v. When a signed graph (G, σ)
decomposes as (H, σ|H) ∪v (B, σ|B) meeting at a single cut vertex v (so V (H) ∩V (B) = {v} and
E(H) ∩E(B) = ∅), balanced blocks split off cleanly by an explicit SLn(Z) congruence.
5


--- PAGE ---

1
2
3
4
5
6
7
Nonzero invariant-factor index i
0
1
2
3
4
2-adic valuation v2(si)
odd part = 3 identical
(a) Double-Cover 2-Adic Sandwich (K −
4 )
±1 sandwich band
v2(si(L ⊕Lσ))
v2(si(L(̃G
σ)))
0
1
2
3
4
5
6
Bridge path length d (edges)
20
40
60
80
100
120
140
Nonzero torsion product ∏
si > 0
si
(b) Complete 3-Regime Bridge Scaling (a = 4, b = 6)
(−, −): det L = 4(a + b + 4d)
(+, + ): ∏
si > 0
si = ab (flat)
(+, −): det L = 4a (flat)
K3, 3
Petersen
K5
Q3
C +
4 ⊔C −
3 ⊔C −
5 ⊔K2
0
2
4
6
8
10
12
14
16
Vertex count / even-factor count
1
5
1
4
5
(c) Signature-Invariant 2-Corank Rigidity
Order n
n −rank2(L(G))
Figure 1: (a) Exact double-cover 2-adic sandwich on K4 (all signs −1, Theorem 2.2): v2(si(L( eGσ)))
stays within ±1 of v2(si(L(G) ⊕L(G, σ))), attaining both −1 (i = 3, 4, 5) and +1 (i = 6, 7) while
sharing identical odd part 3. (b) Complete 3-regime bicyclic bridge scaling at (a, b) = (4, 6) across
bridge length d ∈{0, . . . , 6} (Theorem 5.1(2)). (c) Signature-invariant F2-corank rigidity verified
across random signatures on 5 benchmark families (Theorem 2.1(3)).
Theorem 3.1 (Balanced-Block Splitting, F2-Corank, and Unicyclic Law).
1. Exact balanced-
block congruence splitting: Suppose (G, σ) = (H, σ|H)∪v (B, σ|B) meets at a single cut vertex
v, with (B, σ|B) connected and balanced (|V (B)| = r + 1, r ≥1). Let χB : V (B) →{+1, −1}
be the unique switching on B with χB(v) = +1 making σχB|B ≡+1. Let S ∈GLr(Z) be Ir if
Q
w∈V (B)\{v} χB(w) = +1 and diag(1, . . . , 1, −1) otherwise, and set Ssign := In−r ⊕S. Then
P = SsignEDB ∈SLn(Z) (det P = +1), where DB scales each w ∈V (B) \ {v} by χB(w) and
E adds P
w∈V (B)\{v} roww to rowv, satisfies
P L(H ∪v B, σ) P T = L(H, σ|H) ⊕eLv(B),
(8)
where eLv(B) = SLv(B)S is integrally congruent to Lv(B) (equal to Lv(B) when Q χB = +1).
2. Arbitrary signed forest invariance: For any signed graph (G, σ) and any signed rooted forest
F with t ≥0 added vertices attached to arbitrary vertices of G, writing G∗F for the resulting
graph gives
L(G ∗F, σ) ∼=Z L(G, σ) ⊕It.
(9)
In particular, for a single pendant leaf v of degree 1 joined to u ∈V (G) by an edge e = uv,
the elementary matrix Pe ∈SLn+1(Z) adding σ(e)rowv to rowu satisfies PeL(G + uv, σ)P T
e =
L(G, σ) ⊕I1.
3. Universal additive block-cut F2-corank law: Let G be any connected graph whose block-cut
decomposition has 2-connected blocks and bridges B1, . . . , Bq (each with an arbitrary chosen
root vertex vi ∈V (Bi)). Then L(G) ∼=Z (0) ⊕Lq
i=1 Lvi(Bi), and for every signature σ on G,
dim kerF2
L(G, σ)

= 1 +
q
X
i=1
dim kerF2
Lvi(Bi)

.
(10)
In particular, for every connected signed cactus (G, σ) (with arbitrary bridges, cycles, and
attached forests),
dim kerF2
L(G, σ)

= 1 +


{even cycles of G}


.
(11)
4. Complete 3-case unicyclic classification: Every connected signed unicyclic graph (G, σ) on
n ≥3 vertices with unique cycle Ck of sign product ε = Q
e∈Ck σ(e) ∈{+1, −1} satisfies
SNF
L(G, σ)

=





(1n−2, k, 0)
if ε = +1 (balanced, any k ≥3),
(1n−1, 4)
if ε = −1 and k is odd,
(1n−2, 2, 2)
if ε = −1 and k is even.
(12)
6


--- PAGE ---

Proof. (1) Extend χB by +1 on V (H) and let DB = diag(χB) ∈GLn(Z). Because χB(v) = +1,
conjugating L(H ∪v B, σ) by DB leaves all entries on H unchanged while switching every edge of
B to +1. Ordering vertices as (V (H) \ {v}, v, V (B) \ {v}), we obtain the block form
DBL(H ∪v B, σ)DB =


Lv(H, σ|H)
h
0
hT
degH(v) + degB(v)
bT
0
b
Lv(B)

,
where b ∈Zr is the column of L(B) linking V (B) \ {v} to v. Because L(B)1r+1 = 0, we have
Lv(B)1r = −b and 1T
r Lv(B)1r = −1T
r b = degB(v). Now let E ∈SLn(Z) be the block matrix
adding 1T
r times the V (B) \ {v} rows to row v:
E =


I
0
0
0
1
1T
r
0
0
Ir

.
Congruence by E leaves the (V (H) \ {v}, V (B) \ {v}) block zero, transforms the (v, V (B) \ {v})
block to bT + 1T
r Lv(B) = bT −bT = 0T , and transforms the (v, v) entry to
degH(v)+degB(v)+21T
r b+1T
r Lv(B)1r = degH(v)+degB(v)−2 degB(v)+degB(v) = degH(v).
Thus (EDB)L(H ∪v B, σ)(EDB)T = L(H, σ|H)⊕Lv(B). Since det(EDB) = Q
w∈V (B)\{v} χB(w) ∈
{+1, −1}, left-multiplying by Ssign ∈GLn(Z) (identity if det = +1, else negating one row in
V (B) \ {v}) ensures det P = +1 and yields (8).
(2) A pendant edge e = uv with leaf v of degree 1 is a balanced block B = K2 glued at u with
Lu(K2) = (1) = I1. Applying part (1) leaf-by-leaf peels any rooted forest F attached to arbitrary
vertices of G, proving (9). For a single edge e = uv, the explicit matrix Pe adding σ(e)rowv to
rowu already has det Pe = +1 and satisfies PeL(G + uv, σ)P T
e = L(G, σ) ⊕I1 since 1 −σ(e)2 = 0.
(3) For the unsigned Laplacian L(G) (σ ≡+1), every block in the block-cut tree of G is balanced.
Inductively peeling leaf blocks B1, . . . , Bq at their attaching cut vertices c1, . . . , cq via part (1) until
a single vertex remains (contributing L(K1) = (0)) gives L(G) ∼=Z (0)⊕Lq
i=1 Lci(Bi). Moreover, for
any connected graph B and any two distinct vertices c, v ∈V (B), Lc(B) and Lv(B) are integrally
congruent: letting Q ∈GL|V (B)|−1(Z) (| det Q| = 1) be the basis-change matrix from V (B) \ {c} to
V (B) \ {v} that sends ev 7→−P
x∈V (B)\{v} ex and fixes ex for all x ∈V (B) \ {c, v}, the identity
L(B)1 = 0 yields QT Lv(B)Q = Lc(B). Hence L(G) ∼=Z (0) ⊕Lq
i=1 Lvi(Bi) for arbitrary choices
of root vertices vi ∈V (Bi). Reducing modulo 2 and invoking Theorem 2.1(3) (L(G, σ) ≡L(G)
(mod 2)) immediately yields (10). In a connected cactus G, every block is either a bridge K2 (with
Lv(K2) = (1), dim kerF2 = 0) or a cycle Cℓ(whose reduced Laplacian Lv(Cℓ) = 2Iℓ−1 −A(Pathℓ−1),
where Pathm denotes the m-vertex path, has SNF (1ℓ−2, ℓ), hence dim kerF2(Lv(Cℓ)) = 1 if ℓis
even and 0 if ℓis odd). Summing over all blocks proves (11).
(4) By part (2), peeling the n −k non-cycle forest vertices yields L(G, σ) ∼=Z L(Ck, σ) ⊕In−k. If
ε = +1, switching to all +1 gives L(Ck) ∼=Z (0)⊕Lv(Ck) ∼Z Ik−2⊕(k, 0). If ε = −1, Bσ(Ck) ∈Zk×k
is square with | det Bσ(Ck)| = 2 by Theorem 2.1(1), so det L(Ck, σ) = (det Bσ(Ck))2 = 4. By (11),
dim kerF2(L(Ck, σ)) equals 1 when k is odd and 2 when k is even. Because the only integral
invariant-factor sequences with product 4 are (1k−1, 4) (one even factor) and (1k−2, 2, 2) (two even
factors), (12) follows.
4
Closed-Form Integral SNF of Mixed-Sign Cactus Flowers and
Arrow Cores Marrow
Let W = W(Cε1
ℓ1 , . . . , Cεb
ℓb ) be a signed cactus flower consisting of b ≥1 cycles of arbitrary lengths
ℓi ≥3 and cycle sign products εi ∈{+1, −1} sharing a single hub vertex 0, and write W ∗F
for attaching a signed rooted forest F with t ≥0 vertices to arbitrary vertices of W. Partition
7


--- PAGE ---

the petals into balanced B+ = {i : εi = +1} (b+ = |B+|) and frustrated B−= {j : εj = −1}
(b−= |B−|). For any positive integers ℓ1, . . . , ℓk (k ≥1), define the (k + 1) × (k + 1) frustrated
arrow core
Marrow(ℓ1, . . . , ℓk) :=







0
2
2
· · ·
2
2
−ℓ1
0
· · ·
0
2
0
−ℓ2
· · ·
0
...
...
...
...
...
2
0
0
· · ·
−ℓk







∈Z(k+1)×(k+1),
(13)
with the convention Marrow(∅) = (0) ∈Z1×1.
Theorem 4.1 (Mixed-Sign Flower Collapse and Complete Closed-Form SNF of Marrow).
1.
Literal unimodular collapse: For every mixed-sign arbitrary-parity flower W ∗F (b = b+ +b−,
total order n = |V (W)| + t), explicit unimodular matrices U, V ∈GLn(Z) (| det U| =
| det V | = 1) satisfy
U L(W ∗F, σ) V = In−b−1 ⊕diag({ℓ+
i }i∈B+) ⊕Marrow({ℓ−
j }j∈B−).
(14)
2. Closed-form determinantal divisors and SNF of Marrow(ℓ1, . . . , ℓk) for all k ≥1:
Let
ℓ1, . . . , ℓk ≥1 be arbitrary positive integers. Let (g1, . . . , gk) := SNF(diag(ℓ1, . . . , ℓk)) (g1 |
g2 | · · · | gk), set Gr := Qr
i=1 gi (G0 = 1), let c := |{j ∈{1, . . . , k} : ℓj is odd}|, and define
Sk(ℓ) :=
k
X
j=1
Y
i̸=j
ℓi.
Then the determinantal divisors dr = dr(Marrow(ℓ1, . . . , ℓk)) are given identically by
dr =











1
r = 0,
gcd(g1, 2)
r = 1,
2max(0, min(2, r−c)) Gr−2
2 ≤r ≤k,
4 Sk(ℓ)
r = k + 1.
(15)
Consequently, SNF(Marrow(ℓ1, . . . , ℓk)) = (d1/d0, . . . , dk+1/dk) takes the explicit closed form:
for k = 1, (1, 4) if c = 1 and (2, 2) if c = 0; and for every k ≥2,
SNF
Marrow(ℓ1, . . . , ℓk)

=



















(2, 2, g1, . . . , gk−2, Sk/Gk−2)
c = 0,
(1, 2, 2S2)
c = 1, k = 2,
(1, 2, 2g1, g2, . . . , gk−2, Sk/Gk−2)
c = 1, k ≥3,
(1, 1, g1, . . . , gc−2, 2gc−1, 2gc, gc+1, . . . , gk−2, Sk/Gk−2)
2 ≤c ≤k −2,
(1, 1, g1, . . . , gk−3, 2gk−2, 2Sk/Gk−2)
c = k −1 ≥2,
(1, 1, g1, . . . , gk−2, 4Sk/Gk−2)
c = k ≥2.
(16)
In (16), any range with upper index strictly smaller than lower index (e.g., g1, . . . , gc−2 when
c = 2, or gc+1, . . . , gk−2 when c = k −2) is empty and omitted. In particular, the full SNF of
L(W ∗F, σ) is obtained in O(b2) arithmetic operations by merging diag({ℓ+
i }) with (16) via
pairwise gcd / lcm bubbling and prepending 1n−b−1.
Proof. (1) Peel the t forest vertices via Theorem 3.1(2) to isolate It and leave L(W, σ). Each balanced
petal C+
ℓi (i ∈B+) is a balanced block meeting the rest of W only at hub 0, so Theorem 3.1(1)
decouples L0(Cℓi) ∼Z Iℓi−2 ⊕(ℓi) in one congruence step for every i ∈B+. (If B−= ∅, hub 0
remains isolated as 01 = Marrow(∅).)
For the remaining frustrated petals j ∈B−, switch signs on each petal j (holding hub 0 fixed)
so that edges (0, vj,1), (vj,1, vj,2), . . . , (vj,mj−1, vj,mj) (mj = ℓj −1 ≥2) carry sign +1 and only the
closing edge (vj,mj, 0) carries sign −1. Then the non-hub petal subblock is 2Imj −A(Pathmj),
8


--- PAGE ---

coupled to hub 0 by −e1 + emj, and each petal contributes +2 to (0, 0). Perform mj −1 interleaved
unimodular elimination steps r = 1, . . . , mj −1: directly before step r, row vj,r holds (−r, r + 1) in
columns (0, vj,1), 0 in columns vj,2..r, and −1 in column vj,r+1, while for r < mj −1, row vj,r+1
holds (r −1, −r) in columns (0, vj,1) and +2 in column vj,r+1 (starting at (0, −1) for r = 1).
Adding (−r)colvj,r+1 to col0 and (r + 1)colvj,r+1 to colvj,1 turns row vj,r into −eT
vj,r+1 and updates
row vj,r+1 in (0, vj,1) to ((r −1) −2r, −r + 2(r + 1)) = (−(r + 1), r + 2). Next, adding multiples of
row vj,r clears column vj,r+1 from hub 0 and remaining rows, and negating row vj,r turns −eT
vj,r+1
into +eT
vj,r+1, isolating Imj−1 = Iℓj−2 regardless of parity. After step r = mj −1, entry (vj,mj, vj,1)
equals +ℓj, the petal’s contribution to (0, 0) shifts from +2 to 2 −(ℓj −2) = 4 −ℓj, and the
hub-border entries are (0, vj,1) = +(ℓj −2) and (vj,mj, 0) = −(ℓj −2). Negating row vj,mj sets
(vj,mj, vj,1) = −ℓj and (vj,mj, 0) = +(ℓj −2); adding rowvj,mj to row0 and colvj,1 to col0 turns both
borders to −2 while shifting the hub contribution by 2(ℓj −2) −ℓj to (4 −ℓj) + 2(ℓj −2) −ℓj = 0.
Finally, simultaneously negating row vj,mj and column vj,1 flips both off-diagonal borders to +2
while preserving (vj,mj, vj,1) = −ℓj. Reordering indices displays (14) literally.
(2) Write M = Marrow(ℓ1, . . . , ℓk) with rows and columns indexed by {0, 1, . . . , k}. Recall that
Gs = Qs
i=1 gi = gcd|S|=s
Q
i∈S ℓi for 0 ≤s ≤k (the s-th determinantal divisor of diag(ℓ1, . . . , ℓk)).
We classify every r × r minor det MR,C (|R| = |C| = r):
 Case r = 1: The entries of M are 0, 2, −ℓ1, . . . , −ℓk, so d1 = gcd(2, ℓ1, . . . , ℓk) = gcd(g1, 2).
 Case 2 ≤r ≤k: Partition the r × r minors into four classes according to membership of
index 0:
(i) 0 /∈R and 0 /∈C: MR,C is a submatrix of −diag(ℓ1, . . . , ℓk), which is nonzero iff R = C,
with determinant ± Q
i∈R ℓi. The gcd over all such minors is Gr.
(ii) 0 ∈R and 0 /∈C (or symmetrically 0 /∈R and 0 ∈C): write R = {0} ∪R′ with
|R′| = r −1. Expanding along row 0 (all 2’s), a nonzero determinant occurs iff R′ ⊂C
(so C = R′ ∪{j0} for some j0 /∈R′), giving determinant ±2 Q
i∈R′ ℓi. Since r ≤k, every
(r −1)-subset R′ ⊆{1, . . . , k} admits at least one j0 /∈R′, so the gcd over this class is
exactly 2Gr−1.
(iii) 0 ∈R, 0 ∈C, and R̸ = C: write R = {0} ∪R′, C = {0} ∪C′ (|R′| = |C′| = r −1).
If |R′ ∩C′| ≤r −3, then at least two rows of R′ \ C′ have nonzero entries only in
column 0, making them linearly dependent (det = 0). If |R′ ∩C′| = r −2, write
T = R′ ∩C′, R′ = T ∪{i0}, C′ = T ∪{j0} (i0̸ = j0). Row i0 has its sole nonzero entry
2 in column 0, and column j0 has its sole nonzero entry 2 in row 0; expanding along
row i0 and column j0 yields det MR,C = ±4 Q
t∈T ℓt. Because r ≤k, every (r −2)-subset
T ⊆{1, . . . , k} admits distinct i0, j0 /∈T, so the gcd over all such off-principal minors is
exactly 4Gr−2.
(iv) 0 ∈R, 0 ∈C, and R = C = {0}∪U (|U| = r−1): expanding det Marrow(ℓU) along row 0
gives ±4 P
j∈U
Q
t∈U\{j} ℓt, which is a Z-linear combination of {4 Q
t∈T ℓt : |T| = r −2}
and is therefore already divisible by 4Gr−2.
Combining (i)–(iv) gives the exact identity for all 2 ≤r ≤k:
dr = gcd
Gr, 2Gr−1, 4Gr−2

= Gr−2 · gcd
gr−1gr, 2gr−1, 4

.
Because g1 | g2 | · · · | gk and gi is odd if and only if i ≤c (as c is the count of odd diagonal
entries ℓj, so v2(gi) = 0 for i ≤c and v2(gi) ≥1 for i > c), the factor gcd(gr−1gr, 2gr−1, 4)
equals: 1 if r ≤c (both gr−1, gr odd), 2 if r = c + 1 (gr−1 odd, gr even), and 4 if r ≥c + 2
(both gr−1, gr even). This equals 2max(0,min(2,r−c)) identically across all 2 ≤r ≤k.
 Case r = k + 1: The unique (k + 1) × (k + 1) minor is det M = (−1)k · 4Sk(ℓ) (expanding
along row 0 and each sub-column 0), so dk+1 = 4Sk(ℓ).
9


--- PAGE ---

This establishes (15), and taking consecutive ratios sr = dr/dr−1 immediately produces every
branch of (16).
Remark 4.2. Notice how cleanly Theorem 4.1(2) reconciles with the additive F2-corank law (11)
on an all-frustrated flower W(C−
ℓ1, . . . , C−
ℓk) (k −c even petals): from (16), s1, . . . , sc are odd when
c ≥1 (since g1, . . . , gc−2 are odd), while every factor from index c + 1 to k + 1 is even (and for
c = 0, all k + 1 factors are even), giving exactly (k + 1) −c = 1 + (k −c) even invariant factors in
every regime.
5
Bridge-Supported Signed Cactus Trees Mtree and Complete 3-
Regime Bicyclic Bridges
We now generalize the single-hub flower of Section 4 to a bridge-supported signed cactus: a connected
signed cactus (G, σ) with b−≥1 frustrated cycles in which no cycle block separates two frustrated
cycles in the block-cut tree (equivalently, every cycle block of G is a leaf block of the minimal block-
cut subtree spanning the frustrated cycles, or lies outside that subtree). In any bridge-supported
signed cactus, every balanced cycle C+
ℓi (i ∈B+) and every rooted forest F meets the remaining
frustrated-cycle core at a single cut vertex, so peeling all forests F, all balanced cycles C+
ℓi , and
any pendant bridge trees carrying no frustrated cycles via Theorem 3.1(1)–(2) leaves a unique
minimal bridge-support tree T (of order mT = |V (T)| ≥1) together with b−≥1 frustrated cycles
C−
ℓ1, . . . , C−
ℓb−anchored at vertices u1, . . . , ub−∈V (T) (allowing multiple frustrated cycles at the
same vertex of T). Define the (mT + b−) × (mT + b−) signed cactus tree core
Mtree
T; (u1, ℓ−
1 ), . . . , (ub−, ℓ−
b−)
 :=
L(T)
2E
2ET
−diag(ℓ−
1 , . . . , ℓ−
b−)

,
(17)
where E ∈{0, 1}mT ×b−has column j equal to the standard basis vector euj. When T = K1
(mT = 1, L(T) = (0)), Mtree specializes to Marrow(ℓ−
1 , . . . , ℓ−
b−).
Throughout this section, Pd denotes the bridge path of d ≥0 edges (d+1 vertices, with u0 = ud
when d = 0). For a, b ≥3 and d ≥0, write Cε1
a –Pd–Cε2
b ∗F for two cycles with anchor hubs u0 ∈Ca
and ud ∈Cb joined by Pd, plus a signed rooted forest F (t ≥0 vertices) attached to arbitrary
vertices.
Theorem 5.1 (Bridge-Supported Cactus Trees and 3-Regime Bicyclic Bridges).
1. Bridge-
supported cactus tree reduction and TU-forest determinant: For every bridge-supported
signed cactus (G, σ) of order n with b−≥1 frustrated cycles, b+ ≥0 balanced cycles, and
minimal bridge-support tree T of order mT ,
L(G, σ) ∼Z In−mT −b+−b−⊕diag({ℓ+
i }i∈B+) ⊕Mtree
T; {(uj, ℓ−
j )}

,
(18)
and the determinant of the core obeys the Zaslavsky TU-forest expansion over edge cuts
C ⊆E(T):


 det Mtree


 =
X
C⊆E(T)
4| comp(T\C)|
Y
K∈comp(T\C)

X
j: uj∈K
Y
i̸=j: ui∈K
ℓ−
i

,
(19)
with the standard conventions that an empty sum (a component K containing no frustrated
anchor) evaluates to 0 and an empty product (a component K containing a single frustrated
anchor) evaluates to 1.
2. Complete 3-regime bicyclic bridge classification (Cε1
a –Pd–Cε2
b ∗F, a, b ≥3, d ≥0):
(i) Balanced–balanced (+, +): Independent of bridge length d ≥0,
SNF
L(C+
a –Pd–C+
b ∗F)

=
1n−3, gcd(a, b), lcm(a, b), 0

.
(20)
10


--- PAGE ---

(ii) Balanced–frustrated (+, −): Independent of bridge length d ≥0, L ∼Z In−3 ⊕(a) ⊕
Marrow(b) with det L = 4a and
SNF
L(C+
a –Pd–C−
b ∗F)

=











(1n−1, 4a)
b odd, gcd(a, 4) = 1,
(1n−2, gcd(a, 4), lcm(a, 4))
b odd, gcd(a, 4) > 1,
(1n−2, 2, 2a)
b even, 2 ∤a,
(1n−3, 2, 2, a)
b even, 2 | a.
(21)
(iii) Frustrated–frustrated (−, −): Setting s := a + b + 4d, we have det L = 4s and
SNF
L(C−
a –Pd–C−
b ∗F)

=





(1n−1, 4s)
a, b both odd,
(1n−2, 2, 2s)
a + b odd,
(1n−3, 2, 2, s)
a, b both even.
(22)
Proof. (1) Apply Theorem 3.1(1)–(2) to peel all forest vertices F, all balanced cycles C+
ℓi (each
contributing Iℓi−2 ⊕(ℓi)), and any pendant tree edges outside the minimal tree T spanning
{u1, . . . , ub−}. Switch vertex signs along the tree T so every edge of T carries sign +1, and on
each frustrated cycle C−
ℓj apply the exact unimodular petal elimination of Theorem 4.1(1) relative
to its anchor uj ∈V (T). Because the petal elimination operates exclusively on the non-anchor
vertices of C−
ℓj and adds 0 to the diagonal (uj, uj) while leaving off-diagonal +2 couplings to a
single residual variable wj with diagonal −ℓ−
j , the operations on distinct frustrated cycles do not
interfere with one another or with L(T). Counting eliminated unit pivots yields (18).
For (19), let G0 be the peeled subgraph consisting of T and the b−frustrated cycles
(n0 = |V (G0)| = mT + P
j(ℓ−
j −1), |E(G0)| = n0 + b−−1).
By (18), | det Mtree| =
det L(G0, σ) = P
|S|=n0(det Bσ(G0)S)2 (Cauchy–Binet). A spanning n0-edge subgraph S ⊆E(G0)
has det Bσ(G0)S̸ = 0 if and only if every connected component of S is unbalanced and unicyclic
(a TU-forest in Zaslavsky’s terminology [10]), in which case | det Bσ(G0)S|2 = 4| comp(S)| by
Theorem 2.1(1). Such a subgraph S is uniquely specified by choosing the set C = E(T) \ S of
deleted tree edges, and then within each connected component K of T \ C retaining exactly one
frustrated cycle C−
ℓj (uj ∈K) intact while deleting one edge from each remaining frustrated cycle
C−
ℓi (ui ∈K, i̸ = j, giving Q
i̸=j ℓ−
i choices). If any component K has no frustrated cycle anchor,
no TU-forest exists for that cut C. Summing over all C ⊆E(T) proves (19).
(2) Peel F by Theorem 3.1(2) to leave n0 = a + b + d −1 core vertices.
(i) Case (+, +): Both cycles and all d bridge edges are balanced blocks. Applying Theorem 3.1(1)
sequentially to C+
a , the d bridge edges K2 of Pd, and C+
b gives
L(C+
a –Pd–C+
b ∗F) ∼=Z It ⊕Lu0(Ca) ⊕Id ⊕Lud(Cb) ⊕(0) ∼Z In−3 ⊕(a) ⊕(b) ⊕(0).
Since (a) ⊕(b) ∼Z (gcd(a, b), lcm(a, b)), this yields (20).
(ii) Case (+, −): By Theorem 3.1(1), peeling the balanced block C+
a gives Lu0(Ca) ∼Z Ia−2 ⊕(a),
turning Pd into a pendant path of d edges attached to C−
b , which then peels as Id by
Theorem 3.1(2), leaving L(C−
b ) ∼Z Ib−2 ⊕Marrow(b). Thus L ∼Z In−3 ⊕(a) ⊕Marrow(b),
independent of d ≥0.
Since SNF(Marrow(b)) = (1, 4) for odd b and (2, 2) for even b
(Theorem 4.1(2)), merging with (a) produces all four cases of (21).
(iii) Case (−, −): By part (1), L ∼Z In−d−3 ⊕Mtree(Pd; (u0, a), (ud, b)), where the (d + 3)× (d + 3)
core indexed by [wa, u0, u1, . . . , ud, wb] takes the explicit form
Mtree =


−a
2eT
0
0
2e0
L(Pd)
2ed
0
2eT
d
−b

.
11


--- PAGE ---

By (19), the empty cut C = ∅contributes 4(a + b) and each of the d single-edge cuts
of Pd yields two components with one frustrated cycle each, contributing 42 = 16 per
edge (cuts of ≥2 edges leave an anchorless path component, contributing 0).
Hence
| det Mtree| = 4(a + b) + 16d = 4s.
Next, consider the (d + 2) × (d + 2) submatrix N obtained by deleting row wa and column wb
from Mtree:
N =
2e0
L(Pd)
0
2eT
d

.
Add rows u1, . . . , ud to row u0 in N. Because 1T
d+1L(Pd) = 0T , row u0 becomes (2, 0, . . . , 0),
and expanding along row u0 and then along the last row (0, . . . , 0, 2) exposes the d × d
submatrix Nmid of L(Pd) indexed by rows (u1, . . . , ud) and columns (u0, . . . , ud−1) (empty
0 × 0 matrix of determinant 1 when d = 0). Because L(Pd)ui,ui−1 = −1 and L(Pd)ui,uj = 0
for all j < i −1, Nmid is upper triangular with −1 along its entire main diagonal, so
det Nmid = (−1)d and | det N| = 2 · 2 · |(−1)d| = 4. Therefore dn−1(L) = dd+2(Mtree) | 4 for
every a, b ≥3 and d ≥0.
Finally, by Theorem 3.1(3) (Eq. (11)), the number of even invariant factors of L is rigorously
1 + 12|a + 12|b, i.e., 1 if a, b are odd, 2 if a + b is odd, and 3 if a, b are even. Since Qn
i=1 si = 4s
and dn−1 = Qn−1
i=1 si | 4:
 If a, b are both odd: 1 even factor forces s1 = · · · = sn−1 = 1 (since dn−1 | 4 has only
2-power divisors), giving (1n−1, 4s).
 If a + b is odd: 2 even factors force 2 | sn−1, while s = a + b + 4d is odd so v2(4s) = 2;
since sn−1 | sn and sn−1sn | 4s, sn−1 must be 2 (as 4 | sn−1
=⇒16 | sn−1sn | 4s,
impossible), forcing dn−2 = 1 and (1n−2, 2, 2s).
 If a, b are both even: 3 even factors force 2 | sn−2 | sn−1, so 4 | sn−2sn−1 | dn−1 | 4;
hence sn−2 = sn−1 = 2 and s1 = · · · = sn−3 = 1, forcing sn = 4s/4 = s (which is even
since a, b are even), giving (1n−3, 2, 2, s).
This completes the proof of (22).
Remark 5.2 (Multi-Cycle Examples and Necessity of the Bridge-Supported Hypothesis). For three
frustrated cycles C−
ℓ1, C−
ℓ2, C−
ℓ3 on a bridge path u0–Pd1–u1–Pd2–u2, Eq. (19) yields
| det Mtree| = 4(ℓ1ℓ2 + ℓ1ℓ3 + ℓ2ℓ3) + 16d1(ℓ2 + ℓ3) + 16d2(ℓ1 + ℓ2) + 64d1d2.
For three frustrated cycles at the three leaves of a star K1,3, cuts of 0, 1, 2 edges survive (only the
3-edge cut isolates the anchorless center), yielding
| det Mtree(K1,3)| = 4(ℓ1ℓ2 + ℓ1ℓ3 + ℓ2ℓ3) + 32(ℓ1 + ℓ2 + ℓ3) + 192.
By contrast, the bridge-supported hypothesis in Theorem 5.1(1) is strictly necessary: when an
internal cycle block separates two frustrated cycles at distinct cut vertices, it cannot be peeled
as a leaf block. For example (verified in Suite 5), G1 = C−
3 ∪0 C+
5 ∪2 C−
5 (n = 11, with C−
3
and C−
5 attached at vertices 0, 2 of the balanced separator C+
5 ) has SNF(L(G1, σ)) = (110, 256)
(5 ∤256, refuting (18)), and G2 = C−
3 ∪0 C−
4 ∪2 C−
5 (n = 10, frustrated separator C−
4 ) has
SNF(L(G2, σ)) = (18, 2, 126) (det = 252, outside Mtree). Both graphs still satisfy the universal
additive F2-corank law (11) (1 and 2 even factors, respectively).
6
Exact Computational Certificates and Lean 4.36.0 Formalization
All computational verification is executed by the pure-integer verifier scripts/verify signed
graph snf v2.py, which audits its own AST before executing five theorem suites (1,253 ex-
act integer assertions; 11,368 AST nodes; float literals=0, float calls=0, true divs=0,
12


--- PAGE ---

Table 1: Selected exact integral SNFs from data/verification report.json illustrating Theo-
rems 2.1–5.1.
Signed Graph / Core Instance
Result
Exact Verified SNF
L(K3,3, σ) (n = 6, corankF2 = 1, trial 0)
Thm. 2.1
(14, 3, 48)
L(Petersen, σ) (n = 10, corankF2 = 5, trial 0)
Thm. 2.1
(15, 23, 6, 96)
L(C+
4 ⊔C−
3 ⊔C−
5 ⊔K2) (cb = 2, cu = 2)
Thm. 2.1
(19, 43, 02)
L(g
C−
4 ) vs. L(C4) ⊕L(C−
4 ) (2-adic ±1 sharp)
Thm. 2.2
(16, 8, 0) vs. (14, 22, 4, 0)
L(g
K−
4 ) vs. L(K4) ⊕L(K−
4 ) (all −1, odd part 3)
Thm. 2.2
(14, 2, 8, 24, 0) vs. (12, 22, 42, 12, 0)
W(C−
4 , C−
6 , C−
8 ) (n = 16, c = 0)
Thm. 4.1
(112, 23, 52)
W(C−
3 , C−
3 , C−
3 , C−
3 ) (n = 9, k = 4, c = 4)
Thm. 4.1
(16, 32, 48)
W(C−
4 , C−
4 , C−
4 , C−
4 ) (n = 13, k = 4, c = 0)
Thm. 4.1
(18, 22, 42, 16)
W(C+
6 , C−
4 , C−
6 , C−
8 ) ∗F3 (n = 24, mixed)
Thm. 4.1
(119, 24, 156)
C+
6 –P2–C+
8 ∗F2 (n = 17, (+, +) bridge)
Thm. 5.1
(114, 2, 24, 0)
C+
4 –P1–C−
3 ∗F2 (n = 9, (+, −) bridge)
Thm. 5.1
(17, 42)
C−
4 –P2–C−
6 ∗F2 (n = 13, (−, −) bridge)
Thm. 5.1
(110, 22, 18)
Mtree(P5; (0, 4), (2, 6), (5, 8)) (det = 1728)
Thm. 5.1
(15, 23, 216)
Table 2:
Summary of the 20 standalone Lean 4.36.0 theorems in lean/SignedGraphSNF/
(-DwarningAsError=true, zero Mathlib, zero sorryAx).
Lean Module
Count
Formalized Content
DoubleCoverHadamard.lean
5
H2 = 2I2 (zero axioms); exact forward/reverse block
Hadamard identities (4); sharp 2-adic sandwich |a−b| ≤1;
odd-part equality ua = ub.
BlockCutSplitting.lean
5
Exact pendant congruence; exact 3 × 3 balanced-block
congruence PL(H ∪v B, σ)P T = L(H) ⊕Lv(B) for arbi-
trary switchings s2
1 = s2
2 = 1; switching symmetry; mod-2
invariance; frustrated unicyclic SNF uniqueness.
ArrowCoreSNF.lean
5
Exact 3 × 3 and 4 × 4 determinants of Marrow; petal-
elimination inductive invariant and hub cancellation; mono-
tonicity of er = max(0, min(2, r −c)); k = 2 closed-form
divisibility chain.
BicyclicTreeCore.lean
5
Exact 4×4 determinant 4(a+b+4) and explicit cofactor −4
at d = 1; 3-way (−, −) parity divisibility; (+, +) gcd – lcm
product/divisibility; 3-cycle path TU-forest determinant
divisibility by 4 and positivity.
banned imports=0) and writes data/verification report.json. An adversarial pytest suite
(tests/test signed graph snf v2.py, 6/6 passing) further stress-tests high prime-power multi-
plicities up to k = 7 in Marrow, multi-block non-cactus balanced-block peeling chains, large bridge
lengths (d = 7) across all three sign regimes, and disconnected double covers. Table 1 compiles
representative exact SNFs from data/verification report.json.
In addition, the Mathlib-free Lean 4.36.0 package lean/SignedGraphSNF/ formalizes 20 modu-
lar theorems across four files under -DwarningAsError=true, audited via lean/AuditAxioms.lean
(recorded in data/lean axioms audit.txt): zero sorryAx, zero Lean.ofReduceBool, zero warn-
ings; 1 theorem uses zero axioms, 17 use strictly constructive core axioms ([propext] or [propext,
Quot.sound]), and 2 use [propext, Classical.choice, Quot.sound]. Table 2 summarizes the
module inventory.
7
Open Directions
Two natural structural problems remain open beyond the results proved here:
13


--- PAGE ---

1. Closed-form SNF of multi-cycle cactus trees Mtree(T; {(uj, ℓ−
j )}) and internal-cycle separa-
tors: Theorem 4.1(2) gives the complete closed-form SNF when |V (T)| = 1 (flowers), and
Theorem 5.1(2) gives the complete closed-form SNF when b−= 2 (arbitrary paths T = Pd).
For b−≥3 on non-trivial trees T, Theorem 5.1(1) yields the exact reduced core Mtree and
exact TU-forest determinant (19), while the intermediate determinantal divisors dr(Mtree)
depend intricately on tree distances (e.g., (1, 1, 2, 2, 4, 32) vs. (15, 23, 216) in Table 1), and
cacti with internal cycle separators between frustrated cycles require a two-terminal cycle
reduction beyond Mtree.
2. Exact characterization of the 2-adic shift δi = v2(si(L( eGσ))) −v2(si(L(G) ⊕L(G, σ))) ∈
{−1, 0, +1}: Theorem 2.2(2) establishes the sharp universal bound |δi| ≤1, and characterizing
the exact pattern of signs δi in terms of the F2 cycle space and signature cohomology of
(G, σ) would refine Reiner–Tseng’s 2-primary critical-group extension theory [9].
References
[1] Roland Bacher, Pierre de la Harpe, and Tatiana Nagnibeda. The lattice of integral flows and
the lattice of integral cuts on a finite graph. Bulletin de la Soci´et´e Math´ematique de France,
125(2):167–198, 1997.
[2] Francesco Belardo, Sebastian M. Cioab˘a, Jack H. Koolen, and Jianfeng Wang. Open problems
in the spectral theory of signed graphs.
The Art of Discrete and Applied Mathematics,
1(2):#P2.10, 2019.
[3] Yonatan Bilu and Nathan Linial. Lifts, discrepancy and nearly optimal spectral gap. Combi-
natorica, 26(5):495–519, 2006.
[4] Dragoˇs Cvetkovi´c, Peter Rowlinson, and Slobodan K. Simi´c. Signless Laplacians of finite
graphs. Linear Algebra and its Applications, 423(1):155–171, 2007.
[5] Jerrold W. Grossman, Devadatta M. Kulkarni, and Irwin E. Schochetman. On the minors of an
incidence matrix and its Smith normal form. Linear Algebra and its Applications, 218:213–224,
1995.
[6] Yaoping Hou, Jiongsheng Li, and Yongliang Pan. On the Laplacian eigenvalues of signed
graphs. Linear and Multilinear Algebra, 51(1):21–30, 2003.
[7] Dino Lorenzini. Smith normal form and Laplacians. Journal of Combinatorial Theory, Series
B, 98(6):1271–1300, 2008.
[8] Morris Newman. Integral Matrices, volume 45 of Pure and Applied Mathematics. Academic
Press, New York, 1972.
[9] Victor Reiner and Dennis Tseng. Critical groups of covering, voltage and signed graphs.
Discrete Mathematics, 318:10–40, 2014.
[10] Thomas Zaslavsky. Signed graphs. Discrete Applied Mathematics, 4(1):47–74, 1982.
14
