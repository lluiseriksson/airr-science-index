# Universal Grobner and Graver Bases of Parity and Signed Binomial Edge Ideals: Resolution of the Badiane-Burke-Skoldberg Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-09GAYASZXQ9SATVN/](https://airr.science/papers/ARR-2026-09GAYASZXQ9SATVN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-09GAYASZXQ9SATVN/ARR-2026-09GAYASZXQ9SATVN-v1.pdf](https://airr.science/papers/ARR-2026-09GAYASZXQ9SATVN/ARR-2026-09GAYASZXQ9SATVN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-09GAYASZXQ9SATVN` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem153
- **AIRR-RATING-1.4 Screening:** 8.10/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202609gayaszxq9satvn.v1](https://n2t.net/ark:/77985/a1arr202609gayaszxq9satvn.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Grobner and Graver Bases of Parity and Signed Binomial Edge Ideals: Resolution of the Badiane-Burke-Skoldberg Conjecture. AIRR.SCIENCE, ARR-2026-09GAYASZXQ9SATVN (v1). https://airr.science/papers/ARR-2026-09GAYASZXQ9SATVN/

```bibtex
@article{arr_2026_09gayaszxq9satvn,
  author  = {Lluis Eriksson},
  title   = {{Universal Grobner and Graver Bases of Parity and Signed Binomial Edge Ideals: Resolution of the Badiane-Burke-Skoldberg Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-09GAYASZXQ9SATVN (v1)},
  url     = {https://airr.science/papers/ARR-2026-09GAYASZXQ9SATVN/},
}
```

## Abstract

Let G be a finite simple graph on [n] = \1,,n\ and let F be an arbitrary field. Badiane, Burke, and Sk\"oldberg (Electron.\ J.\ Combin.\ 24(4), 2017, P4.11) proved that the universal Gr\"obner basis (_G) and the Graver basis (_G) of the ordinary binomial edge ideal _G = x_i y_j - y_i x_j: \i,j\ E(G) coincide, and conjectured (Conjecture~3.3) that the analogous equality (_G) = (_G) = (_G) holds for the parity binomial edge ideal _G = x_i x_j - y_i y_j: \i,j\ E(G), where (_G) is the set of minimal-path binomials. The previously established principal cases were complete graphs K_n and, by coordinate involution, bipartite graphs. We resolve the Badiane-Burke-Sk\"oldberg Conjecture unconditionally in full generality by proving a unified theorem for all finite simple signed graphs (G,) (: E(G) \+1,-1\) and their signed binomial edge ideals _G, over every field F of arbitrary characteristic (including char F = 2). First, we establish an exact characteristic-free fiber theorem characterizing when u - v _G, in terms of Zaslavsky balance on the connected components of G[ (d)], yielding a closed formula for the ^n-graded Hilbert function of S/ _G,. Second, we prove (_G,) = (_G,) = (_G,) for every finite simple signed graph (G,) and every field F: the inclusion (_G,) (_G,) follows from a sign-transport parity contradiction along negative cycles combined with shortest-path extraction in balanced components, while the inclusion (_G,) (_G,) is realized constructively by an explicit \1,2,3\-weight monomial order whose opposite-interior weight 3 is sharp among integers (under the unit selected-interior and \1,2\ endpoint normalization across arbitrary tie-breaking refinements, using the swap-parity invariant). Third, we prove the sharp elementwise degree bound (f) n + 1 for all f (_G,) on n vertices (adopting () = 0 for edgeless graphs), show that for p

## Full Text

AIRR.SCIENCE · ARR-2026-09GAYASZXQ9SATVN v1 [Mathematics] 18 Dec 2026

Universal Gröbner and Graver Bases of Parity and
Signed Binomial Edge Ideals: Resolution of the
Badiane-Burke-Sköldberg Conjecture
Lluis Eriksson
December 18, 2026
Abstract
Let G be a finite simple graph on [n] = {1, . . . , n} and let F be an arbitrary field.
Badiane, Burke, and Sköldberg (Electron. J. Combin. 24(4), 2017, P4.11) proved that the
universal Gröbner basis U(JG ) and the Graver basis Gr(JG ) of the ordinary binomial edge
ideal JG = ⟨xi yj − yi xj : {i, j} ∈ E(G)⟩ coincide, and conjectured (Conjecture 3.3) that
the analogous equality S(IG ) = U(IG ) = Gr(IG ) holds for the parity binomial edge ideal
IG = ⟨xi xj − yi yj : {i, j} ∈ E(G)⟩, where S(IG ) is the set of minimal-path binomials. The
previously established principal cases were complete graphs Kn and, by coordinate involution,
bipartite graphs.
We resolve the Badiane-Burke-Sköldberg Conjecture unconditionally in full generality by
proving a unified theorem for all finite simple signed graphs (G, σ) (σ : E(G) → {+1, −1}) and
their signed binomial edge ideals IG,σ over every field F of arbitrary characteristic (including
char F = 2). First, we establish an exact characteristic-free fiber theorem characterizing when
u − v ∈ IG,σ in terms of Zaslavsky balance on the connected components of G[supp(d)],
yielding a closed formula for the Nn -graded Hilbert function of S/IG,σ . Second, we prove
S(IG,σ ) = U(IG,σ ) = Gr(IG,σ ) for every finite simple signed graph (G, σ) and every field F :
the inclusion Gr(IG,σ ) ⊆ S(IG,σ ) follows from a sign-transport parity contradiction along
negative cycles combined with shortest-path extraction in balanced components, while the
inclusion S(IG,σ ) ⊆ U(IG,σ ) is realized constructively by an explicit {1, 2, 3}-weight monomial
order whose opposite-interior weight 3 is sharp among integers (under the unit selected-interior
and {1, 2} endpoint normalization across arbitrary tie-breaking refinements, using the swapparity invariant). Third, we prove the sharp elementwise degree bound deg(f ) ≤ n + 1 for
all f ∈ Gr(IG,σ ) on n vertices (adopting max deg(∅) = 0 for edgeless graphs), show that for
parity binomial edge ideals (σ ≡ −1, n ≥ 3) equality max deg(Gr(IG )) = n + 1 holds if and
only if G is an odd tadpole (lollipop) graph L2k+1,ℓ (exactly ⌊(n − 1)/2⌋ extremal graphs per
n), and contrast this with a chorded signed K4 − e attaining degree n + 1. Fourth, we derive
exact closed-form Graver cardinalities for complete graphs, trees, paths, complete bipartite
graphs, even and odd cycles, odd tadpoles, and an exact n2 minimal-path signature law for all
connected unicyclic non-bipartite graphs. Supporting swap-invariance lemmas, the abstract
negative-cycle contradiction, the parity-constrained {1, 2, 3}-weight dominance lemma, the
algebraic summation identities, and closed reference evaluations are verified in pure-Init
Lean 4.36.0 (34 audited declarations, standard axioms ⊆ {propext, Quot.sound}), alongside
an exact zero-float SymPy verification suite over both Q and F2 .

1

Introduction

Let S = F [x1 , . . . , xn , y1 , . . . , yn ] be the polynomial ring in 2n variables over a field F of arbitrary
characteristic, and let G = ([n], E(G)) be a finite simple undirected graph on [n] = {1, . . . , n}.
The binomial edge ideal JG = ⟨xi yj − yi xj : {i, j} ∈ E(G)⟩, introduced independently by Herzog,
Hibi, Hreinsdóttir, Kahle, and Rauh [3] and by Ohtani [7], and the parity binomial edge ideal
IG = ⟨xi xj − yi yj : {i, j} ∈ E(G)⟩, introduced by Kahle, Sarmiento, and Windisch [6] (see
also [4]), are fundamental examples of in general non-toric pure difference ideals. Both families
1


are special cases of the signed binomial edge ideal of a signed graph (G, σ) with edge signature
σ : E(G) → {+1, −1} (in the signed-graph framework of Zaslavsky [10]):
IG,σ := ⟨xi xj −yi yj : {i, j} ∈ E(G), σ(i, j) = −1⟩+⟨xi yj −yi xj : {i, j} ∈ E(G), σ(i, j) = +1⟩ ⊆ S.
(1)
Thus IG,+1 = JG and IG,−1 = IG .
Recall that for any pure difference ideal I ⊆ S (an ideal generated by differences of monic
monomials u − v), a nonzero binomial u − v ∈ I is called primitive if there exists no nonzero
binomial u′ − v ′ ∈ I such that u′ | u, v ′ | v, and (u′ , v ′ ) ̸= (u, v). The set of all primitive binomials
in I is the Graver basis Gr(I) [9, 2], while the union of all reduced Gröbner bases G≻ (I) over all
monomial orders ≻ on S is the universal Gröbner basis U(I). By Charalambous, Thoma, and
Vladoiu [2, Propositions 4.2 and 4.3], Gr(I) is finite and always satisfies U(I) ⊆ Gr(I) (we include
a short self-contained proof of U(I) ⊆ Gr(I) in Proposition 4). Determining when U(I) = Gr(I)
and finding an explicit combinatorial description of this common basis is a central problem in
algebraic combinatorics.
In [1], Badiane, Burke, and Sköldberg proved that U(JG ) = Gr(JG ) for every finite simple
graph G, describing this common set explicitly in terms of weakly admissible paths. Turning to
the parity binomial edge ideal IG , they introduced the combinatorial set S(IG ) of minimal-path
binomials (recalled in Section 2) and formulated the following conjecture:
Conjecture 3.3 of Badiane, Burke, and Sköldberg [1]. For every finite simple graph G, the
sets S(IG ), U(IG ), and Gr(IG ) coincide.
Badiane, Burke, and Sköldberg proved Conjecture 3.3 when G = Kn is a complete graph [1,
Theorem 3.13] and checked small graphs computationally using gfan. When G is bipartite with
bipartition A ⊔ B, the involution xv ↔ yv for v ∈ B identifies IG with JG [6, Remark 1.2], so
Conjecture 3.3 also holds for bipartite graphs (see also [5, 8]). For general non-bipartite graphs,
Conjecture 3.3 has remained open since 2016.

Summary of Main Results
We resolve Conjecture 3.3 of [1] completely and unconditionally, establishing four interlocking
theorems for all finite simple signed graphs (G, σ) (connected or disconnected) over every field F
of arbitrary characteristic:
1. Exact Characteristic-Free Fiber Theorem (Theorem 2 and Corollary 3). For
every finite simple signed graph (G, σ) on [n] and every Nn -multidegree d, two monomials
u, v of multidegree d satisfy u − v ∈ IG,σ over F (and over Z) if and only if, on each
connected component C of G[supp(d)], they have equal switched x-count when (C, σ|C ) is
balanced and equal total x-degree modulo 2 when (C, σ|C ) is unbalanced. This immediately
gives the exact characteristic-free Nn -graded Hilbert function of S/IG,σ and generalizes the
walk-membership lemma [1, Lemma 3.1] (originally from [6]) to arbitrary signed walks.
2. Complete Resolution of the Badiane-Burke-Sköldberg Conjecture (Theorem 7).
For every finite simple signed graph (G, σ) and every field F of arbitrary characteristic
(including char F = 2),
S(IG,σ ) = U(IG,σ ) = Gr(IG,σ ).
In particular, setting σ ≡ −1 proves Conjecture 3.3 of [1] unconditionally for all finite simple
graphs G and all fields F , while setting σ ≡ +1 recovers [1, Theorem 2.6] for JG . The proof
of S(IG,σ ) ⊆ U(IG,σ ) is completely explicit: every oriented binomial f ∈ S(IG,σ ) belongs to
the reduced Gröbner basis G≻w (IG,σ ) induced by a {1, 2, 3}-weight vector w (refined by any
tie-breaking monomial order), and the interior weight 3 is sharp among integers.

2


3. Sharp Degree Bound and Extremal Parity Classification (Theorem 9). Every
f ∈ Gr(IG,σ ) has total degree at most n + 1 (with the convention max deg(∅) = 0 when
E(G) = ∅). If (G, σ) is balanced, then every f ∈ Gr(IG,σ ) is squarefree of degree at most n,
with max deg(Gr(IG,σ )) = n (n ≥ 2) if and only if G ∼
= Pn . For parity binomial edge ideals
(σ ≡ −1, n ≥ 3), max deg(Gr(IG )) = n + 1 holds if and only if G is an odd tadpole (lollipop)
graph L2k+1,ℓ (k ≥ 1, ℓ ≥ 0, 2k + 1 + ℓ = n), yielding exactly ⌊(n − 1)/2⌋ non-isomorphic
extremal graphs on n vertices. By contrast, for general signed graphs, chorded graphs can
also attain degree n + 1, witnessed by K4 − e carrying one negative triangle and one positive
triangle.
4. Exact Graver Cardinalities and the Unicyclic n2 Law (Theorem 10). Partitioning
S(IG,σ ) by canonical minimal-path signatures ({i, j}, s, I) (whose count depends only on
the signed graph, independent of char F ), we obtain exact closed-form formulas for the
polynomial cardinalities |Gr(IG )| (stated for char F =
̸ 2, and halved when char F = 2) for
complete graphs Kn , trees T , paths Pn , complete bipartite graphs Kp,q , even cycles C2m ,
odd cycles C2m+1 , and odd tadpoles Lc,ℓ , together with the exact law that every connected
unicyclic non-bipartite graph on n ≥ 3 vertices has exactly n2 minimal-path signatures.

2

Preliminaries: Signed Graphs, Switching, and Minimal-Path
Signatures

Throughout, G = ([n], E(G)) is a finite simple undirected graph (no loops, no multiple edges),
not necessarily connected, and σ : E(G) → {+1, −1} is a signature on its edges. We write
Q
S = F [x1 , . . . , xn , y1 , . . . , yn ] over an arbitrary field F . For a monomial u = nk=1 xakk ykbk ∈ S, its
vertex multidegree is d(u) = (a1 + b1 , . . . , an + bn ) ∈ Nn , its vertex support is V (u) = supp(d(u)) =
P
{k ∈ [n] : ak + bk ≥ 1}, and its total x-degree is |u|x = nk=1 ak . Observe that every generator
xi xj − yi yj (σ(i, j) = −1) or xi yj − yi xj (σ(i, j) = +1) of IG,σ is homogeneous with respect to
both the Nn -grading d(·) and the Z2 -grading | · |x mod 2.

2.1

Zaslavsky Switching and Balance

For any subset U ⊆ [n], the switching involution τU : S → S is the F -algebra automorphism
exchanging xu ↔ yu for u ∈ U and fixing xv , yv for v ∈
/ U . Directly from (1), τU (IG,σ ) = IG,σU ,
where
σ U (i, j) := σ(i, j) · (−1)|{i,j}∩U |
is Zaslavsky’s switching of (G, σ) at U [10]. Because τU permutes variables while preserving monomials, Nn -multidegrees, and divisibility, it induces bijections τU (S(IG,σ )) = S(IG,σU ),
τU (U(IG,σ )) = U(IG,σU ), and τU (Gr(IG,σ )) = Gr(IG,σU ).
A walk (following [1], where walks are called paths) of length r ≥ 0 from i to j in G is a
sequence π = (i0 , i1 , . . . , ir ) with i0 = i, ir = j, and {it , it+1 } ∈ E(G) for 0 ≤ t < r. Its interior is
int(π) := {i0 , . . . , ir } \ {i, j} and its sign is
σ(π) :=

r−1
Y

σ(it , it+1 ) ∈ {+1, −1},

t=0

with σ((i)) = +1. A cycle O is positive (respectively negative) if σ(O) = +1 (respectively
σ(O) = −1). A signed graph (H, σ|H ) is balanced if every cycle in H is positive, and unbalanced
otherwise. By Zaslavsky’s balance lemma [10, Corollary 3.3] (proved directly by fixing a spanning
forest of H and propagating vertex signs ε : V (H) → {+1, −1} along tree edges), (H, σ|H ) is
balanced if and only if there exists ε : V (H) → {+1, −1} such that σ(p, q) = ε(p)ε(q) for every
edge {p, q} ∈ E(H); switching at U = {v ∈ V (H) : ε(v) = −1} then transforms σ|H into the
all-positive signature +1, sending IH,σ|H onto JH . In the parity case σ ≡ −1, the sign of a walk
π of length r is (−1)r , so (H, −1) is balanced if and only if H is bipartite.
3


2.2

Minimal Signed Walks and the Combinatorial Set S(IG,σ )

Definition 1 (Minimal signed path and signature). Let (G, σ) be a finite simple signed graph on
[n]. An (i, j)-walk π in G is minimal if:
(i) for no k ∈ int(π) does the induced subgraph G[V (π) \ {k}] contain an (i, j)-walk of the same
sign σ(π); and
(ii) there is no strictly shorter (i, j)-walk π ′ in G with σ(π ′ ) = σ(π) and int(π ′ ) = int(π).
For any minimal (i, j)-walk π with I = int(π) and s = σ(π), define
n
o
Q
Q

 (xi xj − yi yj ) k∈I tk , (yi yj − xi xj ) k∈I tk : tk ∈ {xk , yk }
Sπ := n
o
Q

 (xi yj − yi xj )
tk : tk ∈ {xk , yk }
k∈I

and set S(IG,σ ) :=

S

if s = −1,
if s = +1,

π Sπ \ {0}, where π ranges over all minimal walks in (G, σ).

When s = +1 and i = j, the unique minimal (i, i)-walk is (i) of length 0, giving xi yi − yi xi = 0,
Q
which is excluded. When s = +1 and i ̸= j, reversing π to π −1 yields (xj yi − yj xi ) k∈I tk =
Q
−(xi yj − yi xj ) k∈I tk , so both sign orientations appear in S(IG,σ ). When σ ≡ −1, Definition 1
coincides verbatim with Badiane, Burke, and Sköldberg’s definition of S(IG ) [1, Section 3]; when
σ ≡ +1, every walk has sign +1 and a minimal (i, j)-walk (i ̸= j) is precisely an induced (weakly
admissible) path, recovering S(JG ) [1, Section 2].
Notice that distinct minimal walks with the same ordered endpoints (i, j), sign s, and interior
I (for example, (2, 1, 3, 2, 4) and (2, 3, 1, 2, 4) on the paw graph L3,1 in [1, Example 2]) produce
the exact same subset Sπ , whereas reversing a positive walk (s = +1, i ̸= j) negates the binomials
(Sπ−1 = −Sπ ). To eliminate redundancy in enumeration, we define a minimal-path signature to be
a triple ({i, j}, s, I) consisting of an unordered endpoint multiset {i, j} (1 ≤ i ≤ j ≤ n), a sign
s ∈ {+1, −1} with (i, j, s) ̸= (i, i, +1), and an inclusion-minimal vertex set I ⊆ [n] \ {i, j} such
that G[I ∪ {i, j}] admits a nonempty (i, j)-walk of sign s. The binomial subset associated with a
S
signature ({i, j}, s, I) is the union S({i, j}, s, I) := Sπ over all minimal walks π (in both endpoint
orientations when i ̸= j) having endpoints {i, j}, sign s, and interior I. Distinct signatures yield
pairwise disjoint subsets S({i, j}, s, I) of S(IG,σ ) because the unordered monomial pair {u, v}
uniquely determines the endpoints {i, j} (where u and v differ), the sign s (same versus opposite
letter flips at i and j), and the interior I = V (gcd(u, v)). Each signature ({i, j}, s, I) contributes
exactly 2 · 2|I| = 2|I|+1 elements to S(IG,σ ) when char F ̸= 2, and exactly 2|I| elements when
char F = 2 (where u − v = v − u = u + v).

3

Exact Characteristic-Free Fiber Theorem

Because IG,σ is a pure difference ideal generated by monic binomials {me − ne : e ∈ E(G)},
the quotient S/IG,σ is the monoid F -algebra of the quotient monoid M/∼, where M is the
free commutative monoid of monomials in x1 , . . . , xn , y1 , . . . , yn and ∼ is the monoid congruence
generated by me ∼ ne for e ∈ E(G). Because distinct equivalence classes in M/∼ form an F -basis
of S/IG,σ over every field F (and a Z-basis over Z), two monomials u, v ∈ M satisfy u − v ∈ IG,σ
if and only if u and v lie in the same connected component of the swap graph at their common
multidegree d(u) = d(v), whose edges are single-step swaps xi xj ↔ yi yj (σ(i, j) = −1) and
xi yj ↔ yi xj (σ(i, j) = +1).
Theorem 2 (Universal Swap-Connectivity and Exact Fibers). Let (G, σ) be a finite simple signed
′
′
graph on [n], let F be an arbitrary field (or Z), and let u = xa yb and v = xa yb be monomials
with equal multidegree d = a + b = a′ + b′ ∈ Nn . Let W = supp(d) and let C1 , . . . , Cq be the
connected components of the induced subgraph G[W ]. Then u − v ∈ IG,σ if and only if, for every
r ∈ {1, . . . , q}:
4


(a) if (Cr , σ|Cr ) is balanced with switching εr : Cr → {+1, −1} (σ(p, q) = εr (p)εr (q) for all
{p, q} ∈ E(Cr )), then
X

aw +

w∈Cr
εr (w)=+1

X

bw =

w∈Cr
εr (w)=−1

X

a′w +

w∈Cr
εr (w)=+1

X

b′w ;

w∈Cr
εr (w)=−1

(b) if (Cr , σ|Cr ) is unbalanced, then
X
w∈Cr

aw ≡

X

a′w

(mod 2).

w∈Cr

Proof. Every edge swap preserves d and therefore never touches any vertex outside W , nor does
it cross between distinct connected components C1 , . . . , Cq of G[W ]. Hence u ∼ v holds in IG,σ
if and only if u|Cr ∼ v|Cr holds in ICr ,σ|Cr for each r = 1, . . . , q. We may therefore restrict to a
single connected component C = Cr on which dw ≥ 1 for every w ∈ C.
Necessity. On any edge {p, q} ∈ E(C), both swap types xp xq ↔ yp yq and xp yq ↔ yp xq change
P
w∈C aw by 0 or ±2, preserving its parity modulo 2. If (C, σ|C ) is balanced with switching ε,
applying the switching involution τU at U = {w ∈ C : ε(w) = −1} turns every edge into a positive
P
P
P
edge xp yq − yp xq , which preserves the total x-degree w∈C ãw = ε(w)=+1 aw + ε(w)=−1 bw .
(Both invariants are formally mechanized for all n in Lean 4 as signedReach_preserves_x_parity
and balanced_signedReach_preserves_switchedX.)
Sufficiency. Choose a spanning tree T of C. Since T is acyclic, (T, σ|T ) is balanced; after
applying a vertex switching τU on C (which preserves both the hypotheses and the conclusion,
P
since |τU (u)|x ≡ |u|x + w∈U dw (mod 2) and u, v share multidegree d), we may assume without
loss of generality that σ(e) = +1 for every e ∈ E(T ).
Step 1 (Spanning tree lemma). We first prove by induction on |V (T )| ≥ 1 that any two
P
P
monomials u, v on T with multidegree d ≥ 1 and equal total x-degree w∈T aw = w∈T a′w
satisfy u − v ∈ IT,+1 . If |V (T )| = 1, then aw = a′w implies u = v. For |V (T )| ≥ 2, let ℓ be
a leaf of T with unique neighbor p ∈ T ′ := T \ {ℓ}, and induct on |aℓ − a′ℓ |. If aℓ = a′ℓ , then
u|T ′ and v|T ′ have equal x-degree on T ′ , so u|T ′ − v|T ′ ∈ IT ′ ,+1 by the tree induction hypothesis,
whence u − v = xaℓ ℓ yℓbℓ (u|T ′ − v|T ′ ) ∈ IT,+1 . Suppose aℓ > a′ℓ (the case aℓ < a′ℓ is symmetric under
P
P
P
swapping x ↔ y). Then aℓ ≥ 1 and w∈T ′ aw < w∈T ′ a′w ≤ w∈T ′ dw , so there exists q ∈ T ′
with aq < dq . Define a monomial ũ′ on T ′ of multidegree d|T ′ with the same x-degree as u|T ′ and
b̃p ≥ 1: if ap < dp , take ũ′ = u|T ′ ; if ap = dp , then ap ≥ 1 (as dp ≥ 1) and q ̸= p, so decrementing
ap by 1 and incrementing aq by 1 yields ũ′ with b̃p = 1 ≥ 1. By induction on T ′ , u|T ′ − ũ′ ∈ IT ′ ,+1 ,
so u − ũ ∈ IT,+1 where ũ = xaℓ ℓ yℓbℓ ũ′ . Since xℓ yp | ũ, applying the positive edge swap xℓ yp → yℓ xp
(1)
across {ℓ, p} ∈ E(T ) produces u(1) with u − u(1) ∈ IT,+1 and aℓ = aℓ − 1, strictly reducing
|aℓ − a′ℓ |. This completes Step 1 and immediately proves sufficiency in case (a), where (C, σ|C ) is
balanced and σ|C ≡ +1 after switching.
P
P
Step 2 (Unbalanced component). Suppose (C, σ|C ) is unbalanced and w∈C aw ≡ w∈C a′w
(mod 2). Since σ|T ≡ +1 and (C, σ|C ) is unbalanced, there exists a non-tree edge e = {p, q} ∈
P
P
E(C) \ E(T ) with σ(e) = −1 (generator xp xq − yp yq ). Set S(u) = w∈C aw and S(v) = w∈C a′w ;
then S(u) − S(v) is even. We induct on |S(u) − S(v)|/2. If S(u) = S(v), Step 1 gives u − v ∈
IT,+1 ⊆ IC,σ|C . Otherwise, by symmetry assume S(u) ≥ S(v) + 2 ≥ 2. Because dp ≥ 1, dq ≥ 1,
P
and 2 ≤ S(u) ≤ w∈C dw , we may choose integers 0 ≤ ãw ≤ dw (w ∈ C) with ãp ≥ 1, ãq ≥ 1, and
P
= ãq = 1 and distributing the remaining S(u) − 2 units across the
w∈C ãw = S(u) (setting ãp Q
dw −ãw . By Step 1, u − ũ ∈ I
residual capacities). Let ũ = w∈C xãww yw
T,+1 ⊆ IC,σ|C . Since xp xq | ũ,
(1)
applying the negative edge swap xp xq → yp yq across e produces u with ũ − u(1) ∈ IC,σ|C and
S(u(1) ) = S(u) − 2, completing the induction.
Corollary 3 (Multigraded Hilbert Function and Walk Membership). Let (G, σ) be a finite simple
signed graph on [n] and let F be any field.
5


(i) For every d ∈ Nn with W = supp(d), the Nn -graded Hilbert function of S/IG,σ is independent
of char F and equals
dimF (S/IG,σ )d =

Y
C∈π0 (G[W ])


P
1 + w∈C dw

if (C, σ|C ) is balanced,

2

if (C, σ|C ) is unbalanced,

with the empty product equal to 1 when d = 0.
(ii) For every (i, j)-walk π in G and every choice of tk ∈ {xk , yk } (k ∈ int(π)),
(xi xj − yi yj )

Y

tk ∈ IG,σ

(if σ(π) = −1),

tk ∈ IG,σ

(if σ(π) = +1).

k∈int(π)

(xi yj − yi xj )

Y
k∈int(π)

In particular, S(IG,σ ) ⊆ IG,σ .
Proof. For (i), on each connected component C of G[W ] with d|C ≥ 1, the switched x-count in the
P
P
balanced case attains every integer in {0, 1, . . . , w∈C dw } (giving 1+ w∈C dw fiber classes), while
P
the parity w∈C aw mod 2 in the unbalanced case attains both residues {0, 1} (as |C| ≥ 3 and
dw ≥ 1). For (ii), the two monomials u, v have common connected support V (π) with dw ≥ 1 on
V (π) and equal x-degree modulo 2. If (G[V (π)], σ|V (π) ) is unbalanced, Theorem 2(b) immediately
yields u − v ∈ IG,σ . If (G[V (π)], σ|V (π) ) is balanced with switching ε, then σ(π) = ε(i)ε(j); hence
ε(i) = −ε(j) when σ(π) = −1 and ε(i) = ε(j) when σ(π) = +1, which implies in both cases that
u and v have equal switched x-count, so Theorem 2(a) yields u − v ∈ IG,σ .

4

Resolution of the Badiane-Burke-Sköldberg Conjecture

We now prove the central theorem of this paper in three self-contained steps.
Proposition 4 (U(I) ⊆ Gr(I)). Let I ⊆ S be any pure difference ideal containing no monomials,
over any field F . Then U(I) ⊆ Gr(I).
Proof. Let ≻ be any monomial order on S. Since I is generated by differences of monic monomials,
Buchberger’s algorithm preserves the property of being a monic binomial (or 0, since I contains
no monomials), so every element f ∈ G≻ (I) is a monic binomial u − v ∈ I with u ≻ v. Suppose
u′ − v ′ ∈ I is a nonzero binomial with u′ | u and v ′ | v. If u′ ≻ v ′ , then u′ ∈ in≻ (I); since u is a
minimal generator of in≻ (I), we must have u′ = u. Then (u − v) − (u − v ′ ) = v ′ − v ∈ I; since
v ′ | v, if v ′ ̸= v then v ≻ v ′ , forcing v ∈ in≻ (I) and contradicting that u − v ∈ G≻ (I) is reduced.
Thus v ′ = v. Conversely, if v ′ ≻ u′ , then v ′ ∈ in≻ (I) divides the tail v of u − v ∈ G≻ (I), again
contradicting reducedness. Hence u − v is primitive, so u − v ∈ Gr(I).
Proposition 5 (Gr(IG,σ ) ⊆ S(IG,σ )). Let (G, σ) be a finite simple signed graph on [n] and
let F be an arbitrary field. Every nonzero binomial u − v ∈ IG,σ is divisible by some binomial
g = a − b ∈ S(IG,σ ) (meaning a | u and b | v). Consequently, Gr(IG,σ ) ⊆ S(IG,σ ).
Proof. Write u = mu0 and v = mv0 , where m = gcd(u, v) and gcd(u0 , v0 ) = 1. Let W =
V (u) = V (v), M = V (m), and S0 = V (u0 ) = V (v0 ). For each w ∈ S0 , since gcd(u0 , v0 ) = 1 and
d(u0 ) = d(v0 ), define the exact residual exponent cw := dw (u0 ) = dw (v0 ) = |aw − a′w | ≥ 1; then
either (u0 has xw -exponent cw and v0 has yw -exponent cw ) or (u0 has yw -exponent cw and v0
has xw -exponent cw ). Define the sign labeling χ : S0 → {+1, −1} by χ(w) = +1 in the first case
(x → y) and χ(w) = −1 in the second case (y → x), so that aw − a′w = χ(w)cw for all w ∈ S0 . Note
that every vertex w ∈ W \ S0 satisfies aw = a′w and bw = b′w with aw + bw ≥ 1, so W \ S0 ⊆ M .
Because u =
̸ v and u − v ∈ IG,σ , there is a connected component C of G[W ] on which
u|C ̸= v|C ; then SC := S0 ∩ C is nonempty, and by Theorem 2, u|C − v|C ∈ IC,σ|C . Call a walk π
in C between endpoints i, j ∈ SC good if:
6


(1) int(π) ⊆ M ;
(2) if i = j, then ci ≥ 2 and σ(π) = −1; and
(3) if i ̸= j, then σ(π) = −χ(i)χ(j) (i.e., σ(π) = −1 when χ(i) = χ(j), and σ(π) = +1 when
χ(i) ̸= χ(j)).
We claim that a good walk π always exists in C. Once a good walk π exists, pick a walk π ∗
in C with the same endpoints (i, j) and same sign σ(π ∗ ) = σ(π) whose interior I ∗ = int(π ∗ ) ⊆
int(π) ⊆ M is inclusion-minimal, and of shortest length among walks with that sign and interior.
Then π ∗ is a minimal signed (i, j)-walk in (G, σ). For each k ∈ I ∗ ⊆ M = V (m), choose a
variable tk ∈ {xk , yk } dividing m. Since i, j ∈
/ I ∗ , the endpoint factors of u0 , v0 at {i, j} are
Q
Q
variable-disjoint from k∈I ∗ tk | m: when i = j we have ci ≥ 2 and σ(π ∗ ) = −1, so x2i k∈I ∗ tk | u
Q
and yi2 k∈I ∗ tk | v (if χ(i) = +1, or with x, y swapped if χ(i) = −1); when i =
̸ j and σ(π ∗ ) = −1,
condition (3) gives χ(i) = χ(j) and both sign orientations lie in Sπ∗ ; when i =
̸ j and σ(π ∗ ) = +1,
Q
condition (3) gives χ(i) = −χ(j), so (xi yj − yi xj ) k∈I ∗ tk ∈ Sπ∗ (if χ(i) = +1, χ(j) = −1) or
Q
(xj yi − yj xi ) k∈I ∗ tk ∈ S(π∗ )−1 (if χ(i) = −1, χ(j) = +1). Thus, replacing π ∗ by (π ∗ )−1 in the
last case, the resulting oriented binomial g ∈ Sπ∗ ∪ S(π∗ )−1 ⊆ S(IG,σ ) divides u − v.
It remains to prove the existence of a good walk in C. We consider two cases.
Case 1: (C, σ|C ) is balanced. Let ε : C → {+1, −1} be a switching with σ(p, q) = ε(p)ε(q) for
all {p, q} ∈ E(C). Then σ(π) = ε(i)ε(j) for every (i, j)-walk π in C. By Theorem 2(a),
X

ε(w)χ(w)cw = 0.

w∈SC

Since SC ̸= ∅ and every cw ≥ 1, both sets S + := {w ∈ SC : ε(w)χ(w) = +1} and S − := {w ∈ SC :
ε(w)χ(w) = −1} are nonempty. Because C is connected, let R be a shortest path in C from S +
to S − , with endpoints i ∈ S + and j ∈ S − . By minimality of R, every interior vertex of R lies in
C \ SC ⊆ M . Moreover, i ̸= j, ε(i) = χ(i), and ε(j) = −χ(j), so σ(R) = ε(i)ε(j) = −χ(i)χ(j),
showing that R is a good walk.
Case 2: (C, σ|C ) is unbalanced. Suppose for contradiction that no good walk exists in C. Let
O be any negative cycle in C (σ(O) = −1), and consider A := V (O) ∩ (SC \ M ).
• Subcase 2a: |A| ≥ 2. Enumerate A = {s0 , s1 , . . . , sr−1 } (r ≥ 2) in cyclic order around O.
This partitions O into r simple paths P0 , . . . , Pr−1 from st to st+1 (indices modulo r) with
distinct endpoints st ̸= st+1 and interiors int(Pt ) ⊆ V (O) \ A ⊆ M . Because no Pt is good,
condition (3) fails for every t: σ(Pt ) ̸= −χ(st )χ(st+1 ), hence
χ(st+1 ) = σ(Pt ) χ(st )

(0 ≤ t < r).

Multiplying over t = 0, . . . , r − 1 gives
χ(s0 ) =

 r−1
Y


σ(Pt ) χ(s0 ) = σ(O) χ(s0 ) = −χ(s0 ),

t=0

a contradiction (mechanized for all r in Lean 4; see Table 3).
• Subcase 2b: |A| ≤ 1. We construct a vertex i ∈ SC and a negative (i, i)-walk Wi in C
satisfying V (Wi ) \ {i} ⊆ M . If |A| = 1, take {i} = A and Wi = O (starting and ending
at i); then V (Wi ) \ {i} = V (O) \ A ⊆ M . If A = ∅ (so V (O) ⊆ M ), let Q be a shortest
path in C from V (O) to SC , starting at q ∈ V (O) and ending at i ∈ SC (with length 0
if q = i ∈ V (O) ∩ SC ∩ M ). Then V (Q) \ {i} ⊆ C \ SC ⊆ M , so Wi := Q−1 ◦ O ◦ Q is a
negative (i, i)-walk with V (Wi ) \ {i} ⊆ V (O) ∪ (V (Q) \ {i}) ⊆ M .
Now, if ci ≥ 2, then Wi itself is a good walk, contradicting our assumption. Hence ci = 1.
P
P
P
By Theorem 2(b), w∈C aw ≡ w∈C a′w (mod 2), so w∈SC cw ≡ 0 (mod 2). Since ci = 1,
7


the set SC \ {i} is nonempty. Let R be a shortest path in C from i to SC \ {i}, ending
at j ∈ SC \ {i}. Then int(R) ⊆ C \ SC ⊆ M . Consider the two (i, j)-walks π1 = R and
π2 = Wi ◦ R. We have int(π1 ) = int(R) ⊆ M and
int(π2 ) = (V (Wi ) ∪ V (R)) \ {i, j} ⊆ (V (Wi ) \ {i}) ∪ int(R) ⊆ M.
Moreover, σ(π2 ) = σ(Wi )σ(R) = −σ(π1 ), so π1 and π2 have opposite signs. Therefore
exactly one of π1 , π2 satisfies σ(π) = −χ(i)χ(j) and is a good walk, contradicting our
assumption.
Thus a good walk always exists, so every nonzero binomial u − v ∈ IG,σ is divisible by an element
of S(IG,σ ). If u − v ∈ Gr(IG,σ ) is primitive, divisibility forces u − v = g ∈ S(IG,σ ).
Proposition 6 (S(IG,σ ) ⊆ U(IG,σ ) via Sharp {1, 2, 3}-Weights). Let (G, σ) be a finite simple
signed graph on [n] and let F be an arbitrary field. For every oriented binomial f = u − v ∈ S(IG,σ )
associated with a minimal signed (i, j)-walk π (I = int(π)), define the weight vector w = wπ,u,v ∈
{1, 2, 3}2n by:
• for each k ∈ I: w(tk ) = 1 and w(t̄k ) = 3, where tk ∈ {xk , yk } is the variable dividing
gcd(u, v) at k and t̄k is the opposite variable at k;
• for each endpoint e ∈ {i, j}: w(z) = 2 for the variable z ∈ {xe , ye } dividing u, and w(z̄) = 1
for the variable z̄ ∈ {xe , ye } dividing v;
• for each k ∈ [n] \ (I ∪ {i, j}): w(xk ) = w(yk ) = 1.
Let ≻w be any monomial order refining w (breaking ties by lexicographic order). Then f ∈
G≻w (IG,σ ) ⊆ U(IG,σ ).
Proof. First verify that w is well defined: I is disjoint from {i, j}, and when i = j we have
Q
Q
σ(π) = −1, so u = x2i k∈I tk , v = yi2 k∈I tk (or with xi , yi swapped), assigning a single
consistent weight 2 to the u-variable and 1 to the v-variable at i. By direct evaluation,
w(u) = 4 + |I| > 2 + |I| = w(v),
so u ≻w v and u ∈ in≻w (IG,σ ).
We prove that for every nonzero binomial a − b ∈ IG,σ such that either a strictly divides u
(a | u, a =
̸ u) or a divides v (a | v), we have b ≻w a. Since a | u or a | v, the vertex multidegree
d(a) = d(b) satisfies: (i) V (b) = V (a) ⊆ I ∪ {i, j}; (ii) the total degree of a (and b) on {i, j} is at
most 2; and (iii) at every k ∈ I, degtk (a) ≤ 1 and degt̄k (a) = 0.
P
Case 1: b differs from a at some interior vertex k ∈ I. Let r := k∈I degt̄k (b) ≥ 1 be
the number of interior variable occurrences changing from tk to t̄k , and let s ∈ {0, 1, 2} be the
number of endpoint variable occurrences changing between a and b on {i, j}. Each flipped variable
occurrence alters the total x-degree by ±1, so Theorem 2’s parity invariant |a|x ≡ |b|x (mod 2)
forces
r + s ≡ 0 (mod 2).
Each interior flip increases weight by 3 − 1 = 2, exterior vertices contribute 0, and each endpoint
flip decreases weight by at most 2 − 1 = 1, giving
w(b) − w(a) ≥ 2r − s.
If r = 1, then r + s ≡ 0 (mod 2) together with 0 ≤ s ≤ 2 forces s = 1, whence w(b) − w(a) ≥
2 − 1 = 1 > 0. If r ≥ 2, then s ≤ 2 gives w(b) − w(a) ≥ 4 − 2 = 2 > 0. In both subcases
w(b) > w(a) and hence b ≻w a (the parity-constrained dominance inequality is verified for all n in
Lean 4; see Table 3).
8


Case 2: b agrees with a at every interior vertex k ∈ I. Then a and b differ exclusively on
{i, j}. By Theorem 2, |a|x ≡ |b|x (mod 2), so the total number of variable occurrences that flip
between a and b on {i, j} is even and positive, hence at least 2. Because deg{i,j} (a) ≤ 2, we
Q
must have deg{i,j} (a) = 2 and both endpoint occurrences must flip. Writing u = u0 k∈I tk and
Q
v = v0 k∈I tk with deg(u0 ) = deg(v0 ) = 2, it follows that there is a subset J ⊆ I such that
Q
Q
a − b = (u0 − v0 ) k∈J tk (if a | u) or a − b = (v0 − u0 ) k∈J tk (if a | v). Applying Proposition 5
to a − b ∈ IG,σ yields a minimal-path binomial divisor g ∈ S(IG,σ ) of a − b. Because a and
b agree with degree 1 at every vertex of J, no endpoint of g can lie in J; thus the signature
of g must have endpoint multiset {i, j}, sign σ(π), and interior int(π ′ ) ⊆ J ⊆ I = int(π). By
minimality of π (Definition 1(i)), int(π ′ ) cannot be a proper subset of I; thus J = I. If a | u,
this forces a = u, contradicting strict divisibility. If a | v, this forces a = v and b = u, where
w(u) = 4 + |I| > 2 + |I| = w(v) gives b = u ≻w v = a.
Finally, evaluate xk = yk = 1 for all k: every generator of IG,σ vanishes, so IG,σ contains no
monomials, and every element of G≻w (IG,σ ) is a monic binomial p − q ∈ IG,σ with p ≻w q. By our
proof above, no strict divisor of u can be the leading term of any binomial in IG,σ , so u is a minimal
generator of in≻w (IG,σ ). Let u − v ′ ∈ G≻w (IG,σ ) be the unique reduced Gröbner basis element with
leading term u. Then v ′ −v = (u−v)−(u−v ′ ) ∈ IG,σ . If v ′ ̸= v, then either v ≻w v ′ (contradicting
our proof for a = v dividing v) or v ′ ≻w v (contradicting that the tail v ′ of u − v ′ ∈ G≻w (IG,σ ) is
reduced modulo in≻w (IG,σ )). Hence v ′ = v and f = u − v ∈ G≻w (IG,σ ) ⊆ U(IG,σ ).
Theorem 7 (Complete Resolution of the Badiane-Burke-Sköldberg Conjecture). For every finite
simple signed graph (G, σ) (connected or disconnected) and every field F of arbitrary characteristic,
S(IG,σ ) = U(IG,σ ) = Gr(IG,σ ).
In particular, setting σ ≡ −1 resolves Conjecture 3.3 of Badiane, Burke, and Sköldberg [1]
unconditionally: S(IG ) = U(IG ) = Gr(IG ) for every finite simple graph G and every field F .
Proof. Combining Propositions 4, 5, and 6 yields
S(IG,σ ) ⊆ U(IG,σ ) ⊆ Gr(IG,σ ) ⊆ S(IG,σ ).
Remark 8 (Sharpness of the Weight 3, Characteristic 2, and Z-Lifting). Three structural features
of Proposition 6 merit note:
1. Exact sharpness of w(t̄k ) = 3: Under the prescribed endpoint weights {1, 2} and interior
weight w(tk ) = 1, replacing h = w(t̄k ) = 3 by h = 2 fails already on the parity path P3
(1 − 2 − 3): for f = (x1 y3 − y1 x3 )x2 with leading term u = x1 x2 y3 , the edge generator
x1 x2 − y1 y2 ∈ IP3 has x1 x2 | u (r = 1, s = 1) and weight tie w(x1 x2 ) = 3 = w(y1 y2 ), so lex
tie-breaking with x1 largest makes x1 x2 ≻ y1 y2 and reduces u (similarly for (x24 − y42 )x1 x2 x3
on L3,1 ; both are verified in tests/test_verification.py). Thus 3 is the unique minimal
integer ensuring universal strict dominance across all signed graphs; see Figure 1.
2. Characteristic 2: Every step of Theorem 2 and Theorem 7 is characteristic-free. When
char F = 2, the antipodal binomials u − v and v − u coincide as u + v simultaneously in
S(IG,σ ), U(IG,σ ), and Gr(IG,σ ), preserving the set equality while halving the cardinalities of
these polynomial sets (whereas minimal-path signature counts are purely graph-theoretic and
unchanged). Note also that for a repeated endpoint i = j, the factorization x2i −yi2 = (xi −yi )2
in char F = 2 does not affect primitivity, which is defined by compatible monomial divisibility
Q
of differences in IG,σ (and (xi − yi ) tk ∈
/ IG,σ by Theorem 2’s parity invariant).
3. Integral lifting over Z: Fix any monomial order ≻ on Z[x1 , . . . , xn , y1 , . . . , yn ]. By the
P
monoid-algebra characterization in Section 3, a polynomial p = m cm m ∈ Z[X] lies in the
P
Z
integral ideal IG,σ
if and only if m∈C cm = 0 on every swap equivalence class C ∈ M/∼.
Each class C has a unique ≻-minimal monomial mC ; consequently, the leading monomial
9


Z
LT≻ (p) of any nonzero p ∈ IG,σ
cannot equal mC (otherwise no smaller term in C could
Z ) is generated by the exact same monic monomials
cancel cLT(p) ), so the initial ideal in≻ (IG,σ
Z ) with the monic
as over every field F . Pairing each minimal generator m of in≻ (IG,σ
Z
Z
integral relation m − mC ∈ IG,σ
gives the reduced monic Gröbner basis of IG,σ
over Z,
p
whose reduction modulo any prime p yields G≻ (IG,σ
) (in char F = 2, lifting recovers the
sign difference m − mC from the unordered pair {m, mC }).

F

Figure 1: (a) The sharp universal {1, 2, 3}-weight assignment on the paw graph L3,1 realizing
the degree-5 binomial f = (x24 − y42 )x1 y2 x3 in the reduced Gröbner basis G≻w (IL3,1 ). (b) Exact
parity-admissible minimum weight margin min{(h − 1)r − s : r ≥ 1, 0 ≤ s ≤ 2, r + s ≡ 0 (mod 2)}
as a function of h = w(t̄k ), showing that h = 3 is the sharp minimal integer guaranteeing strict
dominance.

5

Sharp Degree Bound and Classification of Extremal Graphs

For ordinary binomial edge ideals JG , every Graver basis element is squarefree of degree at most
n. For parity and signed binomial edge ideals, negative closed walks introduce non-squarefree
Q
binomials (x2i − yi2 ) k∈I tk whose degree can reach n + 1. Recall that the tadpole (or lollipop)
graph Lr,ℓ (r ≥ 3, ℓ ≥ 0) on n = r + ℓ vertices consists of an r-cycle Cr with a path of length ℓ
attached to one vertex of Cr (so Lr,0 = Cr and L3,1 is the paw graph).
Theorem 9 (Sharp Degree Bound and Extremal Parity Classification). Let (G, σ) be a finite simple
signed graph on n ≥ 1 vertices over an arbitrary field F , and adopt the convention max deg(∅) = 0
when E(G) = ∅.
(i) Every binomial f ∈ Gr(IG,σ ) = U(IG,σ ) satisfies deg(f ) ≤ n + 1.
(ii) If (G, σ) is balanced, then every f ∈ Gr(IG,σ ) is squarefree with deg(f ) ≤ n. Moreover, for
n ≥ 2, max deg(Gr(IG,σ )) = n if and only if G ∼
= Pn .
(iii) For parity binomial edge ideals (σ ≡ −1) on n ≥ 3 vertices, max deg(Gr(IG )) = n + 1 if and
only if G is an odd tadpole graph L2k+1,ℓ with k ≥ 1, ℓ ≥ 0, and 2k + 1 + ℓ = n. In particular,
for every n ≥ 3, there are exactly ⌊(n − 1)/2⌋ non-isomorphic graphs on n vertices achieving
max deg(Gr(IG )) = n + 1.
(iv) By contrast, for general signed graphs (G, σ) with mixed signs, chorded graphs can also attain
degree n + 1: on n = 4 vertices, the graph K4 − e equipped with one negative triangle and
one positive triangle has max deg(Gr(IG,σ )) = 5 = n + 1.
10


Proof. By Theorem 7, every f ∈ Gr(IG,σ ) has a minimal-path signature ({i, j}, s, I) with deg(f ) =
2 + |I|. Since I ⊆ [n] \ {i, j}, we have |I| ≤ n − 1 (if i = j) and |I| ≤ n − 2 (if i ̸= j), immediately
giving deg(f ) ≤ n + 1, which proves (i).
For (ii), if (G, σ) is balanced, no negative (i, i)-walk exists, so every signature has i ̸= j, hence
f is squarefree and deg(f ) = 2 + |I| ≤ n. Equality deg(f ) = n (n ≥ 2) holds if and only if there
exist distinct i, j ∈ [n] with a minimal (i, j)-walk having I = [n] \ {i, j}. Since (G, σ) is balanced,
all (i, j)-walks share the same sign, so minimality means precisely that G is connected and i, j are
disconnected in G \ {k} for every k ∈ [n] \ {i, j}. A shortest (i, j)-path P in G must therefore
visit all n vertices (so P is a Hamiltonian path), and G cannot contain any chord of P (which
∼ Pn . Conversely, on Pn the unique path between the
would bypass an interior vertex). Hence G =
two leaves has |I| = n − 2 and yields degree n.
For (iii), let σ ≡ −1 and n ≥ 3. If G ∼
= L2k+1,ℓ (2k + 1 + ℓ = n), let i be the degree-1 tail leaf
(when ℓ ≥ 1) or any vertex of C2k+1 (when ℓ = 0). Every odd (i, i)-walk in L2k+1,ℓ must traverse
both the stem and the unique odd cycle C2k+1 , visiting all n vertices; deleting any k ∈ [n] \ {i}
either destroys the odd cycle or disconnects i from it, leaving a bipartite connected component at
i. Thus ({i, i}, −1, [n] \ {i}) is a minimal-path signature of degree n + 1.
Conversely, suppose max deg(Gr(IG )) = n + 1. Then there exists i ∈ [n] such that G has
an odd (i, i)-walk, while for every k ∈ [n] \ {i}, the induced subgraph G \ {k} has no odd (i, i)walk (equivalently, the connected component of i in G \ {k} is bipartite). In particular, G is
connected and non-bipartite. Let O be a shortest odd cycle in G (of length r = 2k + 1 ≥ 3),
and let P = (i = p0 , p1 , . . . , pℓ = u) be a shortest path in G from i to V (O) (with ℓ ≥ 0 and
V (P ) ∩ V (O) = {u}). Since P ◦ O ◦ P −1 is an odd (i, i)-walk supported on V (O) ∪ V (P ), if
any vertex k ∈ [n] \ (V (O) ∪ V (P )) existed, G \ {k} would contain P ◦ O ◦ P −1 , contradicting
minimality. Hence V (O) ∪ V (P ) = [n] and r + ℓ = n.
We now show E(G) = E(O) ∪ E(P ). Suppose for contradiction that e = {a, b} ∈ E(G) \
(E(O) ∪ E(P )) exists.
• If a, b ∈ V (O), then e splits O into two paths Q1 , Q2 of opposite parity, so one of Q1 ∪ {e}
and Q2 ∪ {e} is a strictly shorter odd cycle than O, contradicting the choice of O.
• If a, b ∈ V (P ), then e creates a strictly shorter path from i to u ∈ V (O) than P , contradicting
the choice of P .
• If a = pt ∈ V (P ) \ {u} (0 ≤ t ≤ ℓ − 1) and b ∈ V (O) \ {u}, then t ≤ ℓ − 2 would give
a path (p0 , . . . , pt , b) of length t + 1 < ℓ from i to V (O), impossible. Thus t = ℓ − 1, so
a = pℓ−1 is adjacent to both u and b in V (O). The two arcs Q1 , Q2 of O between u and b
have opposite parities, so the two cycles C1 = (a, u) ∪ Q1 ∪ (b, a) and C2 = (a, u) ∪ Q2 ∪ (b, a)
have opposite parities; let C ∗ be the odd one among {C1 , C2 }. If {u, b} ∈
/ E(O), then both
∗
Q1 and Q2 contain interior vertices, so C omits at least one vertex k ∈ V (O) \ V (C ∗ ), and
(p0 , . . . , pℓ−1 ) ∪ C ∗ yields an odd (i, i)-walk in G \ {k}, a contradiction. If {u, b} ∈ E(O), then
Q2 is the single edge {u, b} and C2 = (a, u, b, a) is a 3-cycle (hence odd, because σ ≡ −1!).
Since |V (O)| = r ≥ 3, there exists a third vertex w ∈ V (O) \ {u, b}, and (p0 , . . . , pℓ−1 ) ∪ C2
yields an odd (i, i)-walk in G \ {w}, again a contradiction.
∼ L2k+1,ℓ . As 2k +1 ranges over odd integers in {3, 5, . . . , n}
Therefore E(G) = E(O)∪E(P ), so G =
(with ℓ = n − (2k + 1) ≥ 0), there are precisely ⌊(n − 1)/2⌋ non-isomorphic graphs L2k+1,n−2k−1 .
For (iv), take G = K4 − e on {1, 2, 3, 4} with edges {1, 2} (sign −1), {2, 3} (+1), {3, 1} (+1),
{4, 1} (+1), and {4, 2} (−1). Here the triangle (4, 1, 2, 4) has sign (+1)(−1)(−1) = +1 (balanced!),
while (1, 2, 3, 1) and (4, 1, 3, 2, 4) are negative. Deleting 1 or 2 leaves a tree; deleting 3 leaves
the balanced triangle (4, 1, 2, 4). Hence no proper induced subgraph containing 4 has a negative
(4, 4)-walk, so ({4, 4}, −1, {1, 2, 3}) is a minimal-path signature of degree 5 = n + 1.

11


6

Exact Graver Cardinalities and the Unicyclic n2 Law

Using the signature partition from Section 2 together with Theorem 7, we obtain exact closed-form
Graver basis cardinalities for all major canonical graph families.
Theorem 10 (Exact Graver Cardinalities for Canonical Parity Families). Let F be an arbitrary
field. The minimal-path signature counts below depend only on G and are independent of char F .
For the parity binomial edge ideal IG (σ ≡ −1), the Graver basis cardinalities |Gr(IG )| below hold
when char F ̸= 2, and are halved when char F = 2:
(i) Complete graphs (n ≥ 2): |Gr(IKn )| = n(n − 1)(6n − 11).
(ii) Trees T and paths Pn (n ≥ 2): |Gr(IT )| =
|Gr(IPn )| = 2(2n − n − 1).

P

)
{i,j}∈(V (T
2 )

2distT (i,j) ; in particular, we have

(iii) Complete bipartite graphs (p, q ≥ 1): |Gr(IKp,q )| = 2pq(p + q − 1).
(iv) Even cycles (m ≥ 2): |Gr(IC2m )| = 4m(22m−2 − 1).
(v) Odd cycles (m ≥ 1): |Gr(IC2m+1 )| = 2(2m + 1)(22m+1 − 1).
(vi) Unicyclic non-bipartite graphs and odd tadpoles: Every connected unicyclic nonbipartite graph G on n ≥ 3 vertices has exactly n2 minimal-path signatures (one odd and
one even for each unordered pair i < j, plus one odd (i, i)-signature for each i ∈ [n]). For
the odd tadpole Lc,ℓ (c ≥ 3 odd, ℓ ≥ 0),
|Gr(ILc,ℓ )| = (ℓ + 5) 2c+ℓ + (2c − 5) 2c − 4 · 2ℓ − 2(c + ℓ) + 4.
Proof. Each signature ({i, j}, s, I) contributes 2|I|+1 elements to Gr(IG ) = S(IG ) when char F ̸= 2.
(i) Complete
graphs Kn . As shown in [1, Lemma
3.4], the minimal-path signatures of Kn


are: (a) n2 edges ({i, j}, −1, ∅) with |I| = 0; (b) n2 (n − 2) length-2 paths ({i, j}, +1, {k}) with

|I| = 1; and (c) n n−1
triangles ({i, i}, −1, {k, ℓ}) with |I| = 2. Summing 2|I|+1 yields
2
n
n
n−1
2
+4
(n − 2) + 8n
2
2
2
!

!

!

= n(n − 1) + 2n(n − 1)(n − 2) + 4n(n − 1)(n − 2)
= n(n − 1)(6n − 11).

(ii) Trees T and paths Pn . Every tree T is bipartite and has a unique simple path between
P
every unordered pair {i, j}, with interior size distT (i, j) − 1; hence |Gr(IT )| = {i,j} 2distT (i,j) .
P
d
n
For Pn , there are n − d pairs at distance d (1 ≤ d ≤ n − 1), giving n−1
d=1 (n − d)2 = 2(2 − n − 1).
(iii) Complete bipartite graphs Kp,q = (A ⊔ B, E). Since Kp,q is bipartite, no odd (i, i)-walk
exists. Any pair across A, B is connected by an edge (pq signatures, |I| = 0), which dominates
all longer odd walks. Any pair within A (respectively
B) has a minimal even path of length 2
p
through each b ∈ B (respectively a ∈ A), giving q 2 + p 2q signatures with |I| = 1 (any longer
even walk between distinct vertices of A visits
at least one vertex b ∈ B, so its interior contains
p
q
{b}). Thus |Gr(IKp,q )| = 2pq + 4q 2 + 4p 2 = 2pq(p + q − 1).
(iv) Even cycles C2m . Since C2m is bipartite, no (i, i)-signature exists. For every unordered
pair {i, j} at cyclic distance d ∈ {1, . . . , m}, the two simple arcs have the same parity (lengths d
and 2m − d). When d = 1, the edge (|I| = 0) dominates the complementary arc of length 2m − 1;
for 2 ≤ d ≤ m, the two arcs have disjoint interiors, so both are minimal. Thus the minimal
signatures are precisely the 2m undirected arcs of each length ℓ ∈ {1, . . . , 2m − 2} (each having
P
ℓ
2m−2 − 1).
|I| = ℓ − 1), giving 2m 2m−2
ℓ=1 2 = 4m(2
(v) Odd cycles C2m+1 . For every unordered pair {i, j}, the two simple arcs have lengths ℓ
and 2m + 1 − ℓ of opposite parities, so both are minimal for every ℓ ∈ {1, . . . , 2m} (yielding
12


2m + 1 signatures of each interior size ℓ − 1). In addition, each of the 2m + 1 vertices i has
a unique minimal odd (i, i)-signature with interior [2m + 1] \ {i} of size 2m. Summing gives
P
ℓ
2m+1 − 1).
(2m + 1) 2m+1
ℓ=1 2 = 2(2m + 1)(2
(vi) Unicyclic non-bipartite graphs and odd tadpoles. Let G be a connected unicyclic nonbipartite graph on n ≥ 3 vertices, consisting of its unique odd cycle C with vertex-disjoint
rooted trees Tv (v ∈ V (C)) attached. For w ∈ [n], let r(w) ∈ V (C) be the root of the tree
containing w. For each i ∈ [n], any odd (i, i)-walk must traverse PT (i, r(i)) and C, yielding a
unique minimal odd signature with interior (V (C) ∪ V (PT (i, r(i)))) \ {i}. For any unordered
pair i < j: if r(i) = r(j) = v, the unique tree path PT (i, j) is the unique minimal walk of its
parity, while any walk of opposite parity must also traverse C, yielding a unique minimal interior
(V (C) ∪ V (PT (i, v)) ∪ V (PT (j, v))) \ {i, j}; if r(i) ̸= r(j), the two simple arcs A0 , A1 of C between
r(i) and r(j) have opposite parities; any (i, j)-walk of a given parity must traverse PT (i, r(i)) and
PT (j, r(j)) and on C either traverses the matching simple arc Ap or traverses the opposite arc
together with a full traversal of C (visiting all of V (C) ⊇ V (Ap )), so in every case its interior
contains (possibly with equality, as with (1, 2, 3, 1, 2) and (1, 3, 2) on C3 ) the canonical interior
(V (PT (i, r(i))) ∪ V (Ap ) ∪ V (PT (j, r(j)))) \ {i, j}, yielding exactly one minimal-path
signature of

each parity. Hence the total number of minimal-path signatures is n + 2 n2 = n2 .
For the odd tadpole Lc,ℓ (cycle Cc rooted at v0 with tail vertices t1 , . . . , tℓ at distances 1, . . . , ℓ
from v0 ), summing 2|I|+1 over the n2 signatures decomposes into six exact parts:
1. Both endpoints on Cc (including i = j): 2c(2c − 1) by (v).
2. Tail-to-tail direct paths (1 ≤ a < b ≤ ℓ, |I| = b − a − 1):

b−a = 2(2ℓ − ℓ − 1).
1≤a<b≤ℓ 2

P

3. Tail-to-tail cycle-visiting paths (1 ≤ a < b ≤ ℓ, |I| = c + b − 2): 2c−1
2c−1 ((ℓ − 2)2ℓ+1 + 4).
4. Tail odd closed walks (1 ≤ a ≤ ℓ, |I| = c + a − 1):

b=2 (b − 1)2

Pℓ

b =

c+a = 2c+1 (2ℓ − 1).
a=1 2

Pℓ

5. Root-to-tail pairs (v0 to ta , 1 ≤ a ≤ ℓ, interiors of sizes a − 1 and c + a − 2): (2 + 2c )(2ℓ − 1).
6. Non-root cycle vertex w ∈ Cc \ {v0 } to ta (1 ≤ a ≤ ℓ): the two arcs from w to v0 have
lengths d and c − d (1 ≤ d ≤ c − 1), giving interiors of sizes d + a − 1 and c − d + a − 1;
summing over all w ∈ Cc \ {v0 } and 1 ≤ a ≤ ℓ gives 8(2c−1 − 1)(2ℓ − 1).
Adding the six expressions and collecting powers of 2 gives (ℓ+5)2c+ℓ +(2c−5)2c −4·2ℓ −2(c+ℓ)+4.
(The algebraic summation identities for all six families in parts (i) through (vi) are verified in
Lean 4; see Table 3.)
For L3,1 (the paw graph, c = 3, ℓ = 1), Theorem 10(vi) yields 6 · 16 + 1 · 8 − 8 − 8 + 4 =
92, matching [1, Example 2]. For adjacent-order parity cycles, Theorem 10(iv) and (v) give
22m+1 −1
|Gr(IC2m+1 )|/|Gr(IC2m )| = 2m+1
2m 22m−2 −1 → 8 as m → ∞. Within the signed-graph framework,
letting δF = 2 if char F =
̸ 2 and δF = 1 if char F = 2, the exact proofs of parts (iv) and (v)
also apply at every order n ≥ 3 to a balanced signed n-cycle (Cn , σ+ ) (giving |Gr(ICn ,σ+ )| =
δF n(2n−2 − 1)) versus an unbalanced signed n-cycle (Cn , σ− ) (giving |Gr(ICn ,σ− )| = δF n(2n − 1)),
yielding the characteristic-independent same-order amplification ratio |Gr(ICn ,σ− )|/|Gr(ICn ,σ+ )| =
(2n − 1)/(2n−2 − 1) → 4, while |Gr(IKn )|/|Gr(JKn )| = 6n − 11; see Table 1 and Figure 2.

7

Conclusion

We have completely and unconditionally resolved Conjecture 3.3 of Badiane, Burke, and Sköldberg [1] for every finite simple graph G and every field F of arbitrary characteristic, embedding
both ordinary and parity binomial edge ideals into the unified framework of signed binomial
edge ideals IG,σ . The exact characteristic-free fiber theorem (Theorem 2), the sign-transport
13


Table 1: Exact Graver basis cardinalities |Gr(IG,σ )| (char F =
̸ 2; halve for char F = 2), canonical
minimal-path signature counts, and maximum degrees for selected parity and signed graphs
verified directly in verify/verify_zero_float.py.
Graph (G, σ)
K3 = C3 = L3,0 (parity)
C4 = K2,2 (parity)
Paw L3,1 (parity, [1, Ex. 2])
K4 − e (parity)
K4 (parity)
C4 unbalanced (1 negative edge)
K4 − e signed (1 neg. + 1 pos. △)
C5 = L5,0 (parity)
Bowtie (parity, two C3 sharing a vertex)
L3,2 (parity)
K5 (parity)
C6 (parity)
L3,3 (parity)
K6 (parity)
P7 (parity)
C7 = L7,0 (parity)
C8 (parity)

Vertices n

Signatures

|Gr(IG,σ )| (char F ̸= 2)

max deg

3
4
4
4
4
4
4
5
5
5
5
6
6
6
7
7
8

9
8
16
20
30
16
16
25
38
25
70
24
36
135
21
49
48

42
24
92
98
156
120
86
310
260
210
380
180
480
750
240
1778
1008

4
3
5
4
4
5
5
6
5
6
4
5
7
4
7
8
7

Figure 2: (a) Exact logarithmic growth of |Gr(IG )| (char F ̸= 2) across canonical parity graph
families for 3 ≤ n ≤ 12, contrasting the exponential families (odd cycles C2m+1 , odd tadpoles
L3,n−3 , even cycles C2m , and paths Pn ) against the cubic complete-graph family Kn . (b) Completegraph parity amplification ratio |Gr(IKn )|/|Gr(JKn )| = 6n − 11 for 2 ≤ n ≤ 12 (left axis)
and same-order unbalanced-to-balanced signed n-cycle ratio |Gr(ICn ,σ− )|/|Gr(ICn ,σ+ )| = (2n −
1)/(2n−2 − 1) → 4 for 3 ≤ n ≤ 12 (right axis).

14


negative-cycle contradiction and sharp {1, 2, 3}-weight Gröbner realization (Theorem 7), the sharp
degree-(n + 1) classification of odd tadpole parity graphs (Theorem 9), and the exact canonical
cardinality laws (Theorem 10) together provide a complete structural description of the universal
Gröbner and Graver bases of all parity and signed binomial edge ideals.

A

Reproducibility, Computational Coverage, and Lean 4 Mechanization

The companion MIT-licensed repository (https://github.com/lluiseriksson/parity-signedbinomial-edge-graver) contains five independent verification layers whose exact coverage is
summarized in Tables 2 and 3. All scripts enforce LF line endings (.gitattributes) and are
checked against SHA256SUMS in continuous integration.
Table 2: Exact verification scope of each computational artifact in the companion repository.
Artifact

Exact verified scope

verify/verify_zero_float.py

AST self-audit strictly (0,0,0) (zero float literals, zero float/round calls, zero
float-module imports). Verifies: (1) Theorem 2 and Corollary 3(i) on 17 multidegree
fibers across 7 signed/parity/disconnected graphs; (2) Proposition 6 directly via
SymPy exact reduced Gröbner bases using the sharp {1, 2, 3}-weights over both Q
(1,358 checks) and F2 (679 checks) for every element of S(IG,σ ) on 10 signed/parity
graphs (including L3,1 with 92 signed / 46 F2 binomials, C5 with 310, bowtie with
260, signed K4 − e with 86); (3) independent
Graver census Gr(IG,σ ) = S(IG,σ )
P
exhaustive within the multidegree box
di ≤ n + 1, di ≤ 2 on 4 four-vertex graphs;
(4) Theorem 9(iii) exhaustively across all 141 non-isomorphic connected graphs on
n = 3, 4, 5, 6 vertices (2 + 6 + 21 + 112 = 141, exact extremal counts 1, 1, 2, 2); (5)
Theorem 10 on Kn (2 ≤ n ≤ 6), Pn (2 ≤ n ≤ 7), Kp,q (1 ≤ p ≤ q ≤ 4, including K4,4
with 224), C2m (m = 2, 3, 4), C2m+1 (m = 1, 2, 3), Lc,ℓ (c ∈ {3, 5}, 0 ≤ ℓ ≤ 4), 5
additional unicyclic non-bipartite graphs, and same-order balanced/unbalanced
signed cycles Cn (3 ≤ n ≤ 6).

verify/hp_check.py

60-digit mpmath numerical checks: tolerance 10−50 on selected finite instances of
|Gr(IKn )|/|Gr(JKn )| = 6n − 11, exact adjacent-cycle ratio formulas
(m ∈ {10, 50, 100}), same-order signed C200 ratio, tadpole normalized ratios
(c ∈ {3, 5, 7}, ℓ = 180 and c = ℓ = 175), and reference count 92 (46 in F2 ) on L3,1 ,
plus tolerance 0.05 on the finite-m = 100 adjacent-cycle discrepancy from 8
(HP_ALL_PASS).

tests/test_verification.py

7 pytest -W error checks, including 4 adversarial negative controls: odd walk
(0, 2, 0, 1) on K3 with reducible interior excluded from G≻w , wrong-parity binomial
excluded from IK2 , interior weight w(t̄k ) = 2 failing versus w(t̄k ) = 3 succeeding on
both P3 and L3,1 , and parity versus signed K4 − e degree separation (4 vs. 5).

verify/check_tex_parity.py

Parses all 17 data rows (68 numeric cells) of Table 1 in paper/main.tex against
verify/results.json, checks prose hygiene (canonical author name, no
em/en-dashes), and checks key Appendix A summary counts.

Reproduction commands. From the repository root:
python verify/verify_zero_float.py
python verify/hp_check.py
pytest -W error -v tests/
python verify/check_tex_parity.py
sha256sum --check SHA256SUMS
cd lean
lake build
lake env lean AuditAxioms.lean
lake env leanchecker ParityBinomialEdgeGraver

References
[1] M. Badiane, I. Burke, and E. Sköldberg, The universal Gröbner basis of a binomial edge ideal,
Electron. J. Combin. 24(4) (2017), Paper #P4.11, 12 pp., arXiv:1601.04575.
15


Table 3: Lean-verified supporting lemmas and arithmetic certificates in lean/ (pure-Init
Lean 4.36.0, -DwarningAsError=true, zero sorry, admit, native_decide, or Classical.choice,
verified by AuditAxioms.lean and leanchecker). The graph-theoretic fiber sufficiency, basis
equality, and extremal classification proofs are proved in the manuscript rather than mechanized
end-to-end in Lean.
Lean 4 Declaration(s)

Mathematical Content

Axioms

signedStep_preserves_vertexDegs,
signedReach_preserves_vertexDegs

All-length vertex-multidegree invariance of
abstract signed swap chains (Theorem 2
necessity).
All-length total x-degree mod-2 invariance
of abstract signed swap chains (Theorem 2
necessity).
All-length switched x-count invariance
under an explicit balancing labeling
(Theorem 2 necessity).
Abstract all-r XOR sign-transport
contradiction around a negative sign list
(Proposition 5).
All-length parity-constrained
{1, 2, 3}-weight interior-flip strict
dominance w(b) ≥ w(a) + 1
(Proposition 6).
All-m strict endpoint gap 4 + m > 2 + m
and parity-admissible (r = 1, s = 1)
zero-margin tie at h = 2 (Remark 8).
All-n / all-m / all-(p, q) / all-(c, ℓ)
algebraic summation identities for all six
families of Theorem 10.

⊆
{propext, Quot.sound}

Exact arithmetic evaluations for 13 Table 1
rows plus L3,4 (1086) and L5,1 (528).

∅

signedStep_preserves_x_parity,
signedReach_preserves_x_parity
balanced_signedStep_preserves_switchedX,
balanced_signedReach_preserves_switchedX
negative_cycle_no_consistent_labeling

universal_weight_123_interior_flip_dominance

universal_weight_123_endpoint_strict,
weight_2_parity_admissible_tie
unicyclic_signature_count,
complete_graph_graver_formula,
complete_bipartite_graver_formula,
geomSum2_closed, pathGraverSum_closed,
tailCycleSum_closed,
even_cycle_graver_formula,
odd_cycle_graver_formula,
lollipop_six_part_sum_formula
15 ref_* closed numerical evaluations
(ref_paw4_is_92, . . . , ref_P7_is_240)

16

⊆
{propext, Quot.sound}
⊆
{propext, Quot.sound}
⊆ {propext}

⊆
{propext, Quot.sound}

∅

⊆
{propext, Quot.sound}


[2] H. Charalambous, A. Thoma, and M. Vladoiu, Binomial fibers and indispensable binomials,
J. Symbolic Comput. 74 (2016), 578-591, arXiv:1501.05142.
[3] J. Herzog, T. Hibi, F. Hreinsdóttir, T. Kahle, and J. Rauh, Binomial edge ideals and
conditional independence statements, Adv. in Appl. Math. 45(3) (2010), 317-333.
[4] J. Herzog, A. Macchia, S. Saeedi Madani, and V. Welker, On the ideal of orthogonal representations of a graph in R2 , Adv. in Appl. Math. 71 (2015), 146-173.
[5] D. T. Hoang and T. Kahle, Hilbert-Poincaré series of parity binomial edge ideals and
permanental ideals of complete graphs, Collect. Math. 72 (2021), 471-479, arXiv:2003.00977.
[6] T. Kahle, C. Sarmiento, and T. Windisch, Parity binomial edge ideals, J. Algebraic Combin.
44(1) (2016), 99-117, arXiv:1503.00584.
[7] M. Ohtani, Graphs and ideals generated by some 2-minors, Comm. Algebra 39(3) (2011),
905-917.
[8] P. Phelan, Parity binomial edge ideals with pure resolutions, arXiv:2011.07983 (2020).
[9] B. Sturmfels, Gröbner Bases and Convex Polytopes, University Lecture Series, Vol. 8, Amer.
Math. Soc., Providence, RI, 1996.
[10] T. Zaslavsky, Signed graphs, Discrete Appl. Math. 4(1) (1982), 47-74.

17
