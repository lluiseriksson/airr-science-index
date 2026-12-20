# Linear-Order Counterexamples to Mader's Minimal k-Strong Digraph Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5MQ4S0AHNW9AHRX6/](https://airr.science/papers/ARR-2026-5MQ4S0AHNW9AHRX6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5MQ4S0AHNW9AHRX6/ARR-2026-5MQ4S0AHNW9AHRX6-v1.pdf](https://airr.science/papers/ARR-2026-5MQ4S0AHNW9AHRX6/ARR-2026-5MQ4S0AHNW9AHRX6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5MQ4S0AHNW9AHRX6` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif18c26v2
- **AIRR-RATING-1.4 Screening:** 7.65/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265mq4s0ahnw9ahrx6.v1](https://n2t.net/ark:/77985/a1arr20265mq4s0ahnw9ahrx6.v1)

## How to Cite

> Lluis Eriksson (2026). Linear-Order Counterexamples to Mader's Minimal k-Strong Digraph Conjecture. AIRR.SCIENCE, ARR-2026-5MQ4S0AHNW9AHRX6 (v1). https://airr.science/papers/ARR-2026-5MQ4S0AHNW9AHRX6/

```bibtex
@article{arr_2026_5mq4s0ahnw9ahrx6,
  author  = {Lluis Eriksson},
  title   = {{Linear-Order Counterexamples to Mader's Minimal k-Strong Digraph Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5MQ4S0AHNW9AHRX6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5MQ4S0AHNW9AHRX6/},
}
```

## Abstract

A finite k-strong digraph D is minimal k-strong if deleting any arc destroys k-strong connectivity. Mader proved that every minimal k-strong digraph contains at least k+1 vertices of outdegree k and at least k+1 vertices of indegree k, and conjectured that at least two vertices lie in B_k(D):= \v V(D): d_D^+(v) = d_D^-(v) = k\. On December 16, 2026, Xiaoling He (arXiv:2612.25890v1) resolved the conjecture for all k: proving |B_k(D)| 2 for k \3, 4\, and constructing for each k 5 a minimal k-strong digraph on 6k^2 vertices with B_k(D) =. We reduce the counterexample order from quadratic 6k^2 to linear 12k + 24 for every integer k = 4q 8 (Theorem~ thm:main), matching the trivial lower bound 2k + 2 up to a constant factor 6 and achieving an unbounded (k) order reduction over He's construction (asymptotically k/2: 3.20 at k=8, 49.01 at k=100, and 499.00 at k=1000). Our construction is a completely explicit, randomness-free 6-block minimal k-extendable bipartite graph G_4q[A, B] paired with a two-line perfect matching M. The entire proof of k-extendability, minimality, and B_k(D_4q) = is elementary, self-contained, and uses no probabilistic arguments or case-by-case computer searches. We verify all finite parametric identities, closed-form interval degrees, the injection, the two-line matching M, the universal pair-matching lemma, and the master slack assembly in pure- Init Lean~4.36.0 (39 theorems, 9 zero-axiom, 0 Classical.choice, 0 sorry, leanchecker --fresh exit~ 0). An independent zero-float exact-integer verifier (AST=(0,0,0,0)) certifies 19/19 instances k = 4q (q = 2,, 20), 22/22 general-k instances k \8, 11, 12\ [14, 32] of the same 12k+24 family, and a direct digraph audit of D_8 on 120 vertices (1020 arcs, |B_8(D_8)| = 0, 72 non-degree-critical arcs witnessed by explicit 7-cuts, and 476 Edmonds--Karp vertex-connectivity pairs).

## Full Text

AIRR.SCIENCE · ARR-2026-5MQ4S0AHNW9AHRX6 v1 [Mathematics] 19 Dec 2026

Linear-Order Counterexamples to Mader’s Minimal
k-Strong Digraph Conjecture:
From 6k 2 Down to 12k + 24
Lluis Eriksson
editor@airr.science
December 19, 2026
Abstract
A finite k-strong digraph D is minimal k-strong if deleting any arc destroys k-strong
connectivity. Mader proved that every minimal k-strong digraph contains at least k + 1
vertices of outdegree k and at least k + 1 vertices of indegree k, and conjectured that at
−
least two vertices lie in Bk (D) := {v ∈ V (D) : d+
D (v) = dD (v) = k}. On December 16, 2026,
Xiaoling He (arXiv:2612.25890v1) resolved the conjecture for all k: proving |Bk (D)| ≥ 2
for k ∈ {3, 4}, and constructing for each k ≥ 5 a minimal k-strong digraph on 6k 2 vertices
with Bk (D) = ∅.
We reduce the counterexample order from quadratic 6k 2 to linear 12k + 24 for every
integer k = 4q ≥ 8 (Theorem 1.1), matching the trivial lower bound 2k + 2 up to a constant factor 6 and achieving an unbounded Θ(k) order reduction over He’s construction
(asymptotically k/2: 3.20× at k = 8, 49.01× at k = 100, and 499.00× at k = 1000).
Our construction is a completely explicit, randomness-free 6-block minimal k-extendable
bipartite graph G4q [A, B] paired with a two-line perfect matching M . The entire proof of
k-extendability, minimality, and Bk (D4q ) = ∅ is elementary, self-contained, and uses no
probabilistic arguments or case-by-case computer searches. We verify all finite parametric identities, closed-form interval degrees, the injection ϕ, the two-line matching M , the
universal pair-matching lemma, and the master slack assembly in pure-Init Lean 4.36.0
(39 theorems, 9 zero-axiom, 0 Classical.choice, 0 sorry, leanchecker –fresh exit 0).
An independent zero-float exact-integer verifier (AST=(0,0,0,0)) certifies 19/19 instances
k = 4q (q = 2, . . . , 20), 22/22 general-k instances k ∈ {8, 11, 12}∪[14, 32] of the same 12k+24
family, and a direct digraph audit of D8 on 120 vertices (1020 arcs, |B8 (D8 )| = 0, 72 nondegree-critical arcs witnessed by explicit 7-cuts, and 476 Edmonds–Karp vertex-connectivity
pairs).

1

Introduction and Prior Art

Let D = (V, A) be a finite simple digraph (without loops or parallel arcs; antiparallel arcs are
allowed). A digraph D is k-strong if |V (D)| ≥ k + 1 and D − S is strongly connected for every
S ⊆ V (D) with |S| < k. It is minimal k-strong if D − a fails to be k-strong for every arc
a ∈ A(D). Let
−
Bk (D) := {v ∈ V (D) : d+
D (v) = dD (v) = k}.
Mader proved that every finite minimal k-strong digraph has at least k + 1 vertices of outdegree
k and at least k + 1 vertices of indegree k (cited as Lemma 1.1 in [1]), and conjectured that
|Bk (D)| ≥ 2 for every k ≥ 1. Following Berge (k = 1, 1970) and Mader (k = 2, 2002), Xiaoling
He settled the truth value of Mader’s conjecture for all k in [1]:
“We prove the conjecture for k = 3 and k = 4. For each k ≥ 5, we construct a minimal
k-strong digraph on 6k 2 vertices in which no vertex has both indegree and outdegree k.”
([1], Abstract, p. 1)

1


Figure 1: Exact counterexample order comparison between Xiaoling He [1] (6k 2 ), Theorem 1.1
(12k + 24), and the trivial lower bound (2k + 2), plotted from certs/manifest.json. (a)
Log-log order scaling showing the quadratic-to-linear gap. (b) Exact reduction factor
6k 2 /(12k + 24) approaching the linear asymptote k/2.
Specifically, He’s Theorem 1.3(ii) states:
“If k ≥ 5, then there exists a minimal k-strong digraph D on 6k 2 vertices such that Bk (D) =
∅.”
([1], p. 2)

He’s construction takes three copies of a gadget H on |W | = 2k 2 vertices per partite set (yielding
|V (D)| = 3|W | = 6k 2 ), joined across copies by cyclic matchings. By contrast, Mader’s degree
lower bound immediately implies the trivial linear lower bound: if Bk (D) = ∅, the k + 1 vertices
of outdegree k and the k + 1 vertices of indegree k are disjoint, so |V (D)| ≥ 2k + 2 ([1], p. 2).
A natural extremal question left open by [1] is whether counterexamples require quadratic
order Θ(k 2 ) or exist already at linear order Θ(k). We answer this definitively in the affirmative
by replacing the three copies of a 2k 2 -vertex gadget with a single explicit 6-block bipartite graph
on 12k + 24 vertices per side.
Theorem 1.1 (Main Theorem). For every integer q ≥ 2, let k = 4q ≥ 8. There exists an
explicit minimal k-extendable bipartite graph G4q [A, B] with |A| = |B| = 12k + 24 = 48q + 24
and an explicit perfect matching M of G4q such that the contracted digraph D4q := D(G4q , M )
is a minimal k-strong digraph on 12k + 24 vertices satisfying Bk (D4q ) = ∅.
Bipartite dictionary. We rely directly on the standard bipartite-to-digraph correspondence
recalled in [1] (Section 2, pp. 2–3, citing Robertson–Seymour–Thomas and Zhang–Lou). Given
a bipartite graph G[A, B] with |A| = |B| = n ≥ k + 1 and a perfect matching M defining a
bijection µ : A → B (xµ(x) ∈ M ), the digraph D(G, M ) has vertex set A and arc xx′ (x ̸= x′ )
−
whenever xµ(x′ ) ∈ E(G). Thus d+
D (x) = dG (x) − 1 and dD (x) = dG (µ(x)) − 1. We recall the
three key lemmas from [1]:
• He Lemma 2.2 ([1], p. 3): If G[A, B] is minimal k-extendable and M is a perfect
matching of G, then D(G, M ) is minimal k-strong.
• He Lemma 2.3 ([1], p. 3): For a bipartite graph G[A, B] with |A| = |B| ≥ k + 1, kextendability is equivalent to: (ii) |NG (S)| ≥ min{|A|, |S| + k} for every nonempty S ⊆ A;
and (iii) |X| + |Y | ≤ |A| − k for all nonempty X ⊆ A and Y ⊆ B with EG [X, Y ] = ∅.
• He Eq. (2.2) ([1], p. 3): |Bk (D(G, M ))| = |M ∩ Ek+1 (G)|, where Ek+1 (G) is the set of
edges joining two vertices of degree k + 1.
2


To prove Theorem 1.1, it therefore suffices to construct G4q [A, B] with |A| = |B| = 12k + 24
such that: (1) every vertex lies in either Vk+1 or Vk+2 (degrees exactly k + 1 or k + 2), (2)
there is a perfect matching M pairing Vk+2 exclusively with Vk+1 (so M ∩ Ek+1 = ∅), (3) G4q
is k-extendable via Lemma 2.3(iii), and (4) every edge e ∈ E(G4q ) admits a nonempty set U in
one partite set with |NG4q −e (U )| ≤ |U | + k − 1 < |A|.
Organization. Section 2 gives the complete explicit construction of G4q [A, B] and M , proves
exact vertex degrees, and derives the closed-form periodic degree matrix dVi (zr ). Section 3
proves Theorem 1.1 completely (criticality and k-extendability across Cases 0, 1, and 2). Section 4 reports exact verification for 22 general values k ∈ {8, 11, 12} ∪ [14, 32] of the same
12k + 24 architecture, the direct audit of D8 , and exact comparison tables against [1]. Section 5
documents our Lean 4.36.0 and zero-float exact-integer verification layers and scope boundaries.

2

Explicit Construction of G4q [A, B] and M

Fix an integer q ≥ 2 and set
k := 4q,

m := 6,

z := q,

s := 3q,

e1 := 2q − 2,

MZ := 6q,

b := k + 2 = 4q + 2.

We partition the two partite sets into degree-(k + 2) and degree-(k + 1) halves: A = A2 ⊔ A1
and B = B2 ⊔ B1 , each half of cardinality n1 := 6b = 6(4q + 2) = 24q + 12, so
n := |A| = |B| = 2n1 = 12(4q + 2) = 48q + 24 = 12k + 24.
Each half is indexed by m = 6 cyclic blocks i ∈ Z6 :
A2 =

G

(Ui ⊔ Zi ),

Ui = {pi,t : 0 ≤ t ≤ 3q + 1},

Vi′ ,

′
Vi′ = {qi,t
: 0 ≤ t ≤ 4q + 1},

Zi = {ziq+u : 0 ≤ u ≤ q − 1},

i∈Z6

A1 =

G
i∈Z6

′
with symmetric copies B2 = i (Ui′ ⊔ Zi′ ) (vertices p′i,t and ziq+u
) and B1 = i Vi (vertices qi,t ).
F
F ∗
F
∗
∗
Write U := i Ui , Ui := {pi,t : 2 ≤ t ≤ 3q + 1}, U := i Ui , Z := i Zi = {zr : r ∈ Z6q },
and symmetrically U ′ , (Ui′ )∗ , (U ′ )∗ , Z ′ . Note |Ui | = 3q + 2, |Ui∗ | = 3q, |Zi | = q, and |Ui | + |Zi | =
|Vi | = 4q + 2.

F

F

Definition 2.1 (Edges of G4q ). The edge set of G4q [A, B] is defined by the following four
families, with (E1), (E3), and (E4) symmetrized under swapping (A2 , A1 ) with (B2 , B1 ) (indices
modulo 6 for blocks and modulo 6q for Z, Z ′ ):
(E1) Within-block edges (Ui ↔ Vi ): For each i ∈ Z6 , the vertices pi,0 , pi,1 are adjacent to
all qi,t′ ∈ Vi (0 ≤ t′ ≤ 4q + 1). For each 2 ≤ t ≤ 3q + 1, the vertex pi,t is adjacent to all
qi,t′ ∈ Vi with t′ ̸= t.
(E2) Inter-block matching (E[A1 , B1 ]): For each i ∈ Z6 and each 2 ≤ t ≤ e1 + 1 = 2q − 1,
add the edge
′
qi,t
qi+off(t), t ,

where off(t) := 1 + ((t − 2) mod 5) ∈ {1, 2, 3, 4, 5}.

This is a matching of size 6e1 = 12q − 12.
(E3) Cyclic intervals (Z ↔ B1 ): Define the interval length function ℓ : {0, . . . , 4q + 1} →
{q − 1, q} by
(
q,
2q ≤ t ≤ 3q + 1,
ℓ(t) :=
q − 1, otherwise.
For each i ∈ Z6 and 0 ≤ t ≤ 4q + 1, join qi,t ∈ Vi to z(iq+t+j) mod 6q ∈ Z for all 0 ≤ j < ℓ(t).
3


Figure 2: Architecture of the explicit linear family G4q [A, B] (k = 4q ≥ 8, m = 6 blocks).
Every vertex in A2 ∪ B2 has degree k + 2, every vertex in A1 ∪ B1 has degree k + 1, and the
perfect matching M connects A2 ↔ B1 and A1 ↔ B2 , guaranteeing Bk (D4q ) = ∅.
(E4) Residue-shifted injection (U ∗ ↔ Z ′ ): For each i ∈ Z6 and 0 ≤ j < 3q, join pi,2+j ∈ Ui∗
′
to zϕ(i,j)
∈ Z ′ , where
ϕ(i, j) := ((i + 1 + (j mod 5)) mod 6) q + ⌊j/3⌋ mod 6q.


Note that the four edge sets in Definition 2.1 are pairwise disjoint and lie inside (U, V ),
(A1 , B1 ), (Z, B1 ), (U ∗ , Z ′ ) (plus the symmetric images (V ′ , U ′ ), (A1 , Z ′ ), (Z, (U ′ )∗ )), so G4q is
a simple bipartite graph.
Lemma 2.2 (Exact Cyclic Degree Matrix). For every q ≥ 2, every r = b0 q +u ∈ {0, . . . , 6q −1}
(b0 ∈ Z6 , 0 ≤ u ≤ q − 1), and every i ∈ Z6 , the number of neighbors of zr in Vi depends only
on δ := (i − b0 ) mod 6 and u, and equals

dVi (zr ) =



min(u + 1, q − 1),





0,






q − u,


q,






q − 1 + 1u=q−1 ,





q − 1,

δ = 0,
δ = 1,
δ = 2,
δ = 3,
δ = 4,
δ = 5.

In particular:
(a) 0 ≤ dVi (zr ) ≤ q for all i, r;
(b) the unique zero block of zr is i = (b0 + 1) mod 6 (equivalently, the gap of block Vi is
precisely Zi−1 , so the six gaps partition Z);
(c) dB1 (zr ) = i∈Z6 dVi (zr ) = 4q − 1 identically, so the degree deficit is D(u) := (4q + 2) −
dB1 (zr ) = 3 for every r ∈ Z6q .
P

Proof. By cyclic shift invariance of (E3), we may take b0 = 0, so r = u ∈ [0, q − 1] and
δ = i ∈ {0, . . . , 5}. A vertex qi,t (0 ≤ t ≤ 4q + 1) is adjacent to zu iff (u − iq − t) mod 6q < ℓ(t).

4


• i = 0: We need 0 ≤ u − t < ℓ(t) (since t ≤ 4q + 1 and u ≤ q − 1, wrap-around requires
t ≥ 5q + 1 > 4q + 1). For t ≤ u < q − 1 (if u < q − 1) we have ℓ(t) = q − 1 > u − t, giving
u + 1 values t ∈ [0, u]. If u = q − 1, ℓ(0) = q − 1 misses t = 0 (since u − 0 = q − 1 = ℓ(0)),
giving q − 1 values t ∈ [1, q − 1]. Together, dV0 (zu ) = min(u + 1, q − 1).
• i = 1: We need (u − q − t) mod 6q < ℓ(t). Since u − q − t ∈ [−5q − 1, −1], reducing
mod 6q yields 5q + u − t ∈ [q − 1, 6q − 1]. For this to be < ℓ(t) ≤ q, we would need
5q + u − t = q − 1, i.e., u = 0, t = 4q + 1, and ℓ(4q + 1) = q, contradicting ℓ(4q + 1) = q − 1.
Hence dV1 (zu ) = 0.
• i = 2: Here (u − 2q − t) mod 6q = 4q + u − t for t ∈ [0, 4q + 1]. If u ≥ 1, the condition
0 ≤ 4q + u − t < ℓ(t) holds precisely for t ∈ [3q + u + 2, 4q + 1] (since each such t ≥ 3q + 2
has ℓ(t) = q − 1 and offset in [u − 1, q − 2], while t = 3q + u + 1 has offset q − 1 = ℓ(t)),
yielding (4q + 1) − (3q + u + 2) + 1 = q − u hits. If u = 0, the hits are [3q + 2, 4q] (q − 1
values, offset in [0, q − 2]) together with t = 3q + 1 (offset q − 1 < q = ℓ(3q + 1)), yielding
q = q − u hits.
• i = 3: Here (u − 3q − t) mod 6q = 3q + u − t. For every t ∈ [2q + u + 2, 3q + u] (q − 1
values), the offset lies in [0, q − 2] < q − 1 ≤ ℓ(t). For t = 2q + u + 1, the offset is q − 1,
and since 2q + 1 ≤ 2q + u + 1 ≤ 3q < 3q + 1 we have ℓ(2q + u + 1) = q > q − 1. All other
t yield offset ≥ q (or negative mod 6q). Total: (q − 1) + 1 = q identically.
• i = 4: Here (u − 4q − t) mod 6q = 2q + u − t. For u ≤ q − 2, all candidate t have
t ≤ 2q + u ≤ 3q − 2: the interval [q + u + 2, 2q + u] has q − 1 hits (if t ≤ 2q − 1, ℓ(t) = q − 1;
if t ∈ [2q, 2q + u], offset is 2q + u − t ≤ u ≤ q − 2 < q − 1; and t = q + u + 1 ≤ 2q − 1 has
ℓ = q − 1, failing). Total: q − 1. For u = q − 1, t = q + u + 1 = 2q has ℓ(2q) = q > q − 1,
giving one extra hit: total q.
• i = 5: Here (u − 5q − t) mod 6q = q + u − t. Since t ≤ q + u ≤ 2q − 1, every vertex has
ℓ(t) = q − 1, so the hits are precisely t ∈ [u + 2, q + u], giving count q − 1 identically.
Summing the six entries yields:
• if u ≤ q − 2: (u + 1) + 0 + (q − u) + q + (q − 1) + (q − 1) = 4q − 1;
• if u = q − 1: (q − 1) + 0 + 1 + q + q + (q − 1) = 4q − 1.
Thus dB1 (zr ) = 4q − 1 and D(u) = (4q + 2) − (4q − 1) = 3 identically.
Lemma 2.3 (Injectivity, Exact Degrees, and Perfect Matching). For every q ≥ 2:
(a) For each i ∈ Z6 , the map j 7→ ϕ(i, j) is injective on {0, . . . , 3q − 1}.
(b) Every zr′ ∈ Z ′ (and symmetrically every zr ∈ Z) receives exactly 3 edges from (E4), coming
from 3 distinct blocks i.
(c) Every vertex in A1 ∪ B1 has degree k + 1 = 4q + 1, and every vertex in A2 ∪ B2 has degree
k + 2 = 4q + 2.
(d) The map M1 : A2 → B1 defined by
M1 (pi,t ) := qi, (t+1) mod (3q+2)

(0 ≤ t < 3q + 2),

M1 (zr ) := q⌊r′ /q⌋, 3q+2+(r′ mod q)

(0 ≤ r < 6q),

where r′ := (r − (3q + 2)) mod 6q, is a perfect matching between A2 and B1 . Taking M1
together with its symmetric copy M2 : A1 → B2 gives a perfect matching M = M1 ∪ M2
of G4q satisfying M ∩ Ek+1 (G4q ) = ∅.
5


Figure 3: Verification at k = 12 (q = 3, m = 6). (a) Exact periodic degree matrix dVi (zr ) from
Lemma 2.2, with the six disjoint zero-degree gaps dashed in red. (b) Proved vertex slack
bounds σ1 and σ1 + σ2 for WA ̸= ∅ across all tA ∈ {0, . . . , 5}, always meeting or exceeding the
target k = 4q = 12.
Proof. (a) Fix i ∈ Z6 and 0 ≤ j1 , j2 < 3q with ϕ(i, j1 ) = ϕ(i, j2 ). Since (i + 1 + (j mod
5)) mod 6 ∈ [0, 5] and ⌊j/3⌋ ∈ [0, q − 1], the unreduced values lie in [0, 6q − 1] and are equal.
Taking residues mod q forces ⌊j1 /3⌋ = ⌊j2 /3⌋, so |j1 − j2 | ≤ 2 < 5. Dividing by q forces
(i + 1 + (j1 mod 5)) ≡ (i + 1 + (j2 mod 5)) (mod 6), hence j1 mod 5 = j2 mod 5. Together these
force j1 = j2 .
(b) Write r = b0 q +a (0 ≤ b0 < 6, 0 ≤ a < q). For each c ∈ {0, 1, 2}, set jc := 3a+c < 3q and
ic := (b0 +6−((1+(jc mod 5)) mod 6)) mod 6. Then ⌊jc /3⌋ = a and (ic +1+(jc mod 5)) mod 6 =
b0 , so ϕ(ic , jc ) = r. The three values j0 , j1 , j2 are consecutive and hence distinct modulo 5, so
the three blocks i0 , i1 , i2 are pairwise distinct. Conversely, ϕ(i, j) = r forces ⌊j/3⌋ = a (hence
j = jc for a unique c ∈ {0, 1, 2}) and uniquely determines i = ic .
(c) For qi,t ∈ Vi , summing its neighbors from (E1), (E2), and (E3) gives:
• t ∈ {0, 1} ∪ [3q + 2, 4q + 1]: (3q + 2) + 0 + (q − 1) = 4q + 1 = k + 1;
• 2 ≤ t ≤ 2q − 1: (3q + 1) + 1 + (q − 1) = 4q + 1 = k + 1;
• 2q ≤ t ≤ 3q + 1: (3q + 1) + 0 + q = 4q + 1 = k + 1.
For pi,t ∈ Ui : if t ∈ {0, 1}, d(pi,t ) = |Vi | = 4q +2; if 2 ≤ t ≤ 3q +1, d(pi,t ) = (|Vi |−1)+1 = 4q +2.
For zr ∈ Z: Lemma 2.2(c) and part (b) give d(zr ) = (4q − 1) + 3 = 4q + 2. By symmetry, all
degrees on the opposite side match.
(d) For pi,t ∈ Ui , (t + 1) mod (3q + 2) ̸= t (since 3q + 2 ≥ 8), so pi,t M1 (pi,t ) ∈ E(G4q ) by
(E1), bijectively covering {qi,t : 0 ≤ t < 3q + 2}. For zr ∈ Z, setting i = ⌊r′ /q⌋ ∈ [0, 5] and
u = r′ mod q ∈ [0, q − 1], we have iq + (3q + 2 + u) = r′ + (3q + 2) ≡ r (mod 6q), so the
modular offset in (E3) is 0 < q − 1 ≤ ℓ(3q + 2 + u). As r 7→ r′ is a bijection on Z6q , M1 maps
Z bijectively onto {qi,t : 3q + 2 ≤ t < 4q + 2}. Thus M1 is a perfect matching from A2 to B1 ,
and M = M1 ∪ M2 pairs Vk+2 solely with Vk+1 .

3

Complete Proof of Theorem 1.1

We first record the explicit matching lemma that governs Z-to-B1 expansion in every pair of
surviving blocks.
6


Lemma 3.1 (Universal Pair-Matching Lemma). For every q ≥ 2, every j ∈ {1, 2, 3}, and every
subset W ⊆ Z, we have
NG4q (W ) ∩ (V0 ∪ Vj ) ≥ |W |.
By cyclic shift invariance, |NG4q (W ) ∩ (Vi1 ∪ Vi2 )| ≥ |W | for any two distinct blocks i1 , i2 ∈ Z6 .
Proof. Define an explicit injective map ψj : {0, . . . , 6q − 1} → {0, j} × {0, . . . , 4q + 1} such that
zr is adjacent to qi,t whenever ψj (r) = (i, t):
(

(0, r),
(1, r − 2q + 2),

(

(0, r),
r < 4q + 2,
(2, r − 2q), r ≥ 4q + 2,

(

(0, r),
r < 3q,
(3, r − 3q), r ≥ 3q.

ψ1 (r) :=
ψ2 (r) :=
ψ3 (r) :=

r < 4q + 2,
r ≥ 4q + 2,

In all three cases, ψj is manifestly injective (different first coordinates across branches, strictly
increasing linear shift in the second coordinate within each branch). Range check: for j = 1
and 4q + 2 ≤ r < 6q, we have 2q + 4 ≤ r − 2q + 2 < 4q + 2; for j = 2, 2q + 2 ≤ r − 2q < 4q; for
j = 3 and 3q ≤ r < 6q, 0 ≤ r − 3q < 3q < 4q + 2. Adjacency check via (E3):
• Whenever (i, t) = (0, r), the modular offset (r − r) mod 6q = 0 < q − 1 ≤ ℓ(t).
• For j = 1, r ≥ 4q + 2: (r − (q + r − 2q + 2)) mod 6q = q − 2 < q − 1 ≤ ℓ(t).
• For j = 2, r ≥ 4q + 2: (r − (2q + r − 2q)) mod 6q = 0 < q − 1 ≤ ℓ(t).
• For j = 3, r ≥ 3q: (r − (3q + r − 3q)) mod 6q = 0 < q − 1 ≤ ℓ(t).
Thus ψj restricts to a matching from W into N (W ) ∩ (V0 ∪ Vj ). Any two distinct blocks
{i1 , i2 } ⊂ Z6 have cyclic distance j ∈ {1, 2, 3}, so cyclic rotation proves the general claim.
Proof of Theorem 1.1. Fix q ≥ 2 and k = 4q ≥ 8. By Lemma 2.3(c)–(d), G4q has |A| = |B| =
12k + 24 with degrees in {k + 1, k + 2} and a perfect matching M with M ∩ Ek+1 (G4q ) = ∅. By
He’s Lemma 2.2 and Eq. (2.2), it suffices to verify edge criticality and k-extendability.
Edge criticality. Let e ∈ E(G4q ). If e has an endpoint x ∈ A1 ∪ B1 , then d(x) = k + 1, so
U = {x} gives |NG4q −e (U )| = k = |U | + k − 1 < |A|. Otherwise e ∈ E[A2 , B2 ]; by symmetry,
e = pi,2+j zr′ for some i ∈ Z6 , 0 ≤ j < 3q, and r = ϕ(i, j). Set U := {pi,0 , pi,1 , pi,2+j } ⊆ Ui .
Then |U | = 3, and by (E1) and (E4),
NG4q (U ) = Vi ∪ {zr′ },

|NG4q (U )| = (4q + 2) + 1 = 3 + k = |U | + k.

Hence |NG4q −e (U )| = |U | + k − 1 < |A|, so G4q − e is not k-extendable by He’s Lemma 2.3(ii).
Thus every edge of G4q is critical.
k-extendability. Let X ⊆ A and Y ⊆ B be nonempty with EG4q [X, Y ] = ∅. Write X =
X1 ⊔ X2 (Xℓ = X ∩ Aℓ ) and Y = Y1 ⊔ Y2 (Yℓ = Y ∩ Bℓ ), and define the two slacks
σ1 := n1 − |X2 | − |Y1 | = |B1 \ Y1 | − |X2 |,

σ2 := n1 − |X1 | − |Y2 | = |A1 \ X1 | − |Y2 |.

Since M1 matches A2 ↔ B1 and M2 matches A1 ↔ B2 with no edges between X and Y , we
have σ1 ≥ 0 and σ2 ≥ 0. Moreover, n − |X| − |Y | = σ1 + σ2 . By He’s Lemma 2.3(iii), it suffices
to show σ1 + σ2 ≥ k = 4q.

7


Case 0: X2 = ∅ and Y2 = ∅. Then X = X1 ⊆ A1 and Y = Y1 ⊆ B1 . Every edge of the
E[A1 , B1 ] matching (E2) has at least one endpoint outside X1 ∪ Y1 . Thus
σ1 + σ2 = n − |X1 | − |Y1 | ≥ 6e1 = 12q − 12 ≥ 4q

(q ≥ 2).

Case 1: Exactly one of X2 , Y2 is empty. By symmetry assume X2 ̸= ∅ and Y2 = ∅, so Y = Y1 ⊆
B1 is nonempty. Let Mmat := {qi,t ∈ B1 : 2 ≤ t ≤ 2q − 1} be the vertices of B1 incident to (E2).
• Subcase 1a (Y1 ⊆ Mmat ): Since (E2) is a matching, |A1 \ X1 | ≥ |NA1 (Y1 )| = |Y1 |. Picking
any y ∈ Y1 , we have |A2 \ X2 | ≥ |NA2 (y)| = dG (y) − 1 = k. Hence
σ1 + σ2 = |A1 \ X1 | + |A2 \ X2 | − |Y1 | ≥ |Y1 | + k − |Y1 | = k.
• Subcase 1b (Y1′ := Y1 \ Mmat ̸= ∅): Again |A1 \ X1 | ≥ |NA1 (Y1 ∩ Mmat )| = |Y1 ∩ Mmat |, so
σ1 + σ2 ≥ |A2 \ X2 | − |Y1′ | ≥ |NA2 (Y1′ )| − |Y1′ |.
Write yi := |Y1′ ∩ Vi | ≤ |Vi \ Mmat | = (4q + 2) − (2q − 2) = 2q + 4. Because the sets
U0 , . . . , U5 , Z ⊆ A2 are pairwise disjoint, for any chosen block i∗ with yi∗ ≥ 1 we have
|NA2 (Y1′ )| − |Y1′ | ≥ |NUi∗ (Y1′ ∩ Vi∗ )| + |NZ (Y1′ ∩ Vi∗ )| − yi∗ +


X

|NUi (Y1′ ∩ Vi )| − yi .


i̸=i∗

For every i ̸= i∗ : if yi = 0 the term is 0; if yi = 1 the term is ≥ (3q + 1) − 1 = 3q > 0; if
yi ≥ 2 then NUi (Y1′ ∩ Vi ) = Ui (as any two distinct vertices of Vi together cover all of Ui ),
so the term is (3q + 2) − yi ≥ (3q + 2) − (2q + 4) = q − 2 ≥ 0.
For the distinguished block i∗ , let T ⊆ {0, 1} ∪ [2q, 4q + 1] be the index set of Y1′ ∩ Vi∗
(so |T | = yi∗ ≥ 1). If |T | = 1, say T = {t}, then |NUi∗ | + |NZ | − 1 = dA2 (qi∗ ,t ) − 1 =
(k+1)−1 = k = 4q. If |T | ≥ 2, then |NUi∗ | = 3q +2. Split T = T1 ⊔T2 with T1 = T ∩{0, 1}
and T2 = T ∩[2q, 4q +1]. By cyclic symmetry take i∗ = 0: the intervals of T1 lie in [0, q −1]
while those of T2 lie in [2q, 5q − 1], which are disjoint since q − 1 < 2q and 5q − 1 < 6q
(q ≥ 2).
– If T2 = ∅, then T = T1 = {0, 1}, so |NZ (T1 )| = |[0, q−1]| = q and |NZ (T )|−|T | = q−2.
– If T2 ̸= ∅, let bmax = max T2 . Every t ∈ T2 contributes its distinct left endpoint t to
NZ (T2 ), and bmax additionally contributes its remaining ℓ(bmax ) − 1 ≥ q − 2 points
bmax + 1, . . . , bmax + ℓ(bmax ) − 1 (without wrap-around). Thus |NZ (T2 )| − |T2 | ≥ q − 2.
For T1 , if |T1 | = 0 then |NZ (T1 )| − |T1 | = 0; if |T1 | = 1 then ≥ q − 2 ≥ 0; if |T1 | = 2
then q − 2 ≥ 0.
In all cases |NZ (T )| − |T | ≥ q − 2, so the i∗ term is ≥ (3q + 2) + (q − 2) = 4q = k. Summing
yields σ1 + σ2 ≥ k.
Case 2: X2 ̸= ∅ and Y2 ̸= ∅. Define
IA := {i ∈ Z6 : X2 ∩ Ui ̸= ∅},

tA := |IA |,

OA := Z6 \ IA ,

WA := X2 ∩ Z,

IB := {j ∈ Z6 : Y2 ∩ Uj′ ̸= ∅},

tB := |IB |,

OB := Z6 \ IB ,

WB := Y2 ∩ Z ′ .

Write VOA :=
σ1 =

X

S

S
′
′
i∈OA Vi and VOB := j∈OB Vj . Expanding σ1 = |B1 \ Y1 | − |X2 | blockwise gives

|Vi \ Y1 | − |X2 ∩ Ui | + RA ,


RA := |VOA \ Y1 | − |WA | ≥ |N (WA ) ∩ VOA | − |WA |, (1)

i∈IA

and symmetrically for σ2 . Equivalently,
σ2 = |U ′ \ Y2 | − |X1 | + |Z ′ \ WB |.

σ1 = |U \ X2 | − |Y1 | + |Z \ WA |,


8


By (E4), every vertex of Z has degree 3 in (U ′ )∗ and every vertex of (U ′ )∗ has degree 1 in Z,
so the neighborhoods N(U ′ )∗ (zr ) (zr ∈ WA ) are pairwise disjoint subsets of U ′ \ Y2 ; hence
|U ′ \ Y2 | ≥ 3|WA |

and symmetrically

|U \ X2 | ≥ 3|WB |.

(2)

We first handle the boundary case tA = 6 (or symmetrically tB = 6), and then assume
tA , tB ≤ 5.
Subcase 2c: tA = 6 (or symmetrically tB = 6). Let a := |{i ∈ Z6 : |X2 ∩ Ui | = 1}|. Every
singleton block satisfies |Ui \ X2 | − |Y1 ∩ Vi | ≥ (3q + 1) − 1 = 3q, while every non-singleton block
satisfies Y1 ∩ Vi = ∅ and |Ui \ X2 | ≥ 0. Combining with (2) and |Y1 | ≤ a gives
σ1 ≥ max(3aq, 3|WB | − a) + |Z \ WA |.
For any integers c ≥ 0 and 0 ≤ w ≤ 6q, define f (c, w) := max(3cq, 3w − c) + (6q − w) ≥ 3q (for
c = 0, f (0, w) = 2w + 6q ≥ 6q; for c ≥ 1, f (c, w) ≥ 3cq ≥ 3q). Check the three possibilities for
tB :
• tB = 6: With b := |{j ∈ Z6 : |Y2 ∩ Uj′ | = 1}|, symmetry gives σ1 + σ2 ≥ f (a, |WB |) +
f (b, |WA |) ≥ 6q > 4q.
• 1 ≤ tB ≤ 5: Note RB ≥ 0 when tB ≤ 4 (by Lemma 3.1) and RB ≥ −(2q − 2) when tB = 5
(since the single surviving block Vj′0 satisfies |N (WB ) ∩ Vj′0 | ≥ |WB | − (6q − (4q + 2)) =
|WB | − (2q − 2)). Fix any j ∈ IB and write yj := |Y2 ∩ Uj′ |.
– If some j ∈ IB has yj = 1: block j contributes ≥ 4q and the other tB − 1 blocks
contribute ≥ (tB − 1)q, so σ2 ≥ 4q + (tB − 1)q + RB ≥ 4q (for tB ≤ 4: 4q + 0 = 4q;
for tB = 5: 8q − (2q − 2) = 6q + 2 > 4q).
– If every j ∈ IB has yj ≥ 2 (hence X1 ∩ Vj′ = ∅): pick any j ∈ IB . Then σ2 ≥
(4q + 2 − yj ) + (tB − 1)q + RB ≥ 4q + 2 − yj (for tB ≤ 4: RB ≥ 0; for tB = 5:
4q − (2q − 2) = 2q + 2 > 0). Meanwhile, by (E4) injectivity, the at least yj − 2 vertices
of Y2 ∩ (Uj′ )∗ have pairwise distinct neighbors in Z \ WA , so σ1 ≥ |Z \ WA | ≥ yj − 2.
Summing gives σ1 + σ2 ≥ (yj − 2) + (4q + 2 − yj ) = 4q.
• tB = 0: Then Y2 = WB ̸= ∅ and σ2 ≥ |NA1 (WB )| − |WB | ≥ 3q (by the tA = 0 averaging
argument in Subcase 2b below, which depends only on WB ⊆ Z ′ being nonempty). If
a ≥ 1, then σ1 ≥ 3q, so σ1 + σ2 ≥ 6q > 4q. If a = 0, then σ1 ≥ 3|WB |: for |WB | ≥ q we get
σ1 + σ2 ≥ 6q > 4q; for 1 ≤ |WB | ≤ q − 1, picking any zr′ ∈ WB gives σ2 ≥ dA1 (zr′ ) − |WB | =
(4q − 1) − |WB | by Lemma 2.2(c), hence σ1 + σ2 ≥ 4q − 1 + 2|WB | ≥ 4q + 1 > 4q.
Henceforth assume tA ≤ 5 and tB ≤ 5. Recall RA ≥ 0 when tA ≤ 4 (Lemma 3.1) and
RA ≥ −(2q − 2) when tA = 5 (single surviving block), and symmetrically for RB . Therefore,
if any i ∈ IA has |X2 ∩ Ui | = 1, then block i contributes ≥ 4q and the other tA − 1 blocks
contribute ≥ (tA − 1)q, giving σ1 ≥ 4q + (tA − 1)q + RA ≥ 4q (for tA ≤ 4: ≥ 4q; for tA = 5:
8q − (2q − 2) = 6q + 2 > 4q), and symmetrically for IB . Otherwise every i ∈ IA contributes at
least (4q + 2) − (3q + 2) = q, so
σ1 ≥ tA q + RA ,

σ2 ≥ tB q + RB .

(3)

Subcase 2a: WA = ∅ and WB = ∅ (with 1 ≤ tA , tB ≤ 5). Then RA = |VOA \ Y1 | ≥ 0,
RB = |VO′ B \ X1 | ≥ 0. If tA + tB ≥ 4, then σ1 + σ2 ≥ (tA + tB )q ≥ 4q. Otherwise tA + tB ∈ {2, 3}.
′ q
For each fixed t ∈ [2, e1 + 1], the matching edges qi,t
i+off(t),t of (E2) define a bijection Z6 → Z6 ;
since |OB | = 6 − tB and |OA | = 6 − tA , at least |OB | + |OA | − 6 = 6 − tA − tB such edges join
VO′ B to VOA . Each edge has an endpoint outside X1 ∪ Y1 . Summing over all e1 = 2q − 2 values
of t yields
σ1 + σ2 ≥ (tA + tB )q + (6 − tA − tB )(2q − 2).
9


For tA + tB = 2 this is 2q + 4(2q − 2) = 10q − 8 ≥ 4q; for tA + tB = 3 this is 3q + 3(2q − 2) =
9q − 6 ≥ 4q (both hold for all q ≥ 2).
Subcase 2b: WA ̸= ∅ (or symmetrically WB ̸= ∅, with tA , tB ≤ 5). We claim that for tA ∈
{0, . . . , 5}, WA ̸= ∅ implies



3q + 2, tA = 5,
σ1 ≥ 4q,
(4)
tA = 4,


3q,
tA ∈ {0, 1, 2, 3}.
(Note that the tA = 0 case proves |NB1 (WA )| − |WA | ≥ 3q unconditionally for any nonempty
WA ⊆ Z, and symmetrically |NA1 (WB )|−|WB | ≥ 3q.) Let us verify (4) for every tA ∈ {0, . . . , 5}:
• tA = 5: Then OA = {i0 } is a single block. By cyclic symmetry take i0 = 0. For
every r ∈ [0, 4q + 1], the vertex q0,r ∈ V0 is adjacent to zr (offset 0 < ℓ(r)). Hence
|N (WA ) ∩ V0 | ≥ |WA ∩ [0, 4q + 1]| ≥ |WA | − (6q − (4q + 2)) = |WA | − (2q − 2). Thus
σ1 ≥ 5q − (2q − 2) = 3q + 2.
• tA = 4: Then |OA | = 2, so Lemma 3.1 gives |N (WA ) ∩ VOA | ≥ |WA |, i.e. RA ≥ 0 and
σ1 ≥ 4q.
• tA = 3: Then |OA | = 3; choosing any pair P ⊆ OA , Lemma 3.1 gives |N (WA ) ∩ VOA | ≥
|N (WA ) ∩ VP | ≥ |WA |, so RA ≥ 0 and σ1 ≥ 3q.
• tA ∈ {0, 1, 2}: Pick any vertex zr ∈ WA . Let P ⊆ OA be a subset of size 2 minimizing
P
′
i∈P dVi (zr ), and set O := OA \ P (size 4 − tA ). Because VP and VO′ are disjoint,
Lemma 3.1 applied to P gives |VP \ Y1 | − |WA | ≥ 0, while |VO′ \ Y1 | ≥ |N ({zr }) ∩ VO′ | =
P
i∈O′ dVi (zr ). Hence
X
dVi (zr ).
RA ≥
i∈O′

Write the values {dVi (zr ) : i ∈ OA } in nondecreasing order and recall from Lemma 2.2
that all six block degrees lie in [0, q], sum to 4q − 1, and have a unique zero block:
– tA = 0 (|OA | = 6, |O′ | = 4): Deleting the unique 0 leaves five values d1 ≤ d2 ≤ d3 ≤
d4 ≤ d5 summing to 4q − 1. Then 4d1 ≤ d2 + d3 + d4 + d5 , so 5(d2 + d3 + d4 + d5 ) ≥
4(4q − 1) = 16q − 4. Since 5(3q − 1) = 15q − 5 < 16q − 4 for all q ≥ 2, integrality
forces d2 + d3 + d4 + d5 ≥ 3q. Thus RA ≥ 3q and σ1 ≥ 3q.
– tA = 1 (|OA | = 5, |O′ | = 3): If the zero block lies in OA , the remaining four values
d2 ≤ d3 ≤ d4 ≤ d5 sum to ≥ (4q − 1) − q = 3q − 1; since 3d2 ≤ d3 + d4 + d5 , we get
4(d3 + d4 + d5 ) ≥ 3(3q − 1) = 9q − 3 > 4(2q − 1) = 8q − 4, hence d3 + d4 + d5 ≥ 2q.
If the zero block is deleted, all five values d1 ≤ · · · ≤ d5 in OA sum to 4q − 1;
since 2d2 ≤ d3 + d4 + d5 and d1 ≤ d2 , we have 5(d3 + d4 + d5 ) ≥ 3(4q − 1) =
12q − 3 > 5(2q − 1) = 10q − 5, hence d3 + d4 + d5 ≥ 2q. In both cases RA ≥ 2q and
σ1 ≥ q + 2q = 3q.
– tA = 2 (|OA | = 4, |O′ | = 2): The four values d1 ≤ d2 ≤ d3 ≤ d4 sum to ≥
(4q − 1) − 2q = 2q − 1. Since d1 + d2 ≤ d3 + d4 , we have 2(d3 + d4 ) ≥ 2q − 1, forcing
d3 + d4 ≥ q. Hence RA ≥ q and σ1 ≥ 2q + q = 3q.
This establishes (4). Now observe that on the B-side (with tB ≤ 5 and Y2 ̸= ∅): if tB = 5, then
σ2 ≥ 5q − (2q − 2) = 3q + 2 > q (since RB ≥ −(2q − 2)); if 1 ≤ tB ≤ 4, then σ2 ≥ tB q + RB ≥ q
(since RB ≥ 0); if tB = 0, then WB ̸= ∅, so (4) gives σ2 ≥ 3q > q. In every case σ2 ≥ q.
Combining with (4) gives σ1 + σ2 ≥ 3q + q = 4q = k across all cases. (The symmetric case
WB ̸= ∅ is identical.)
Thus G4q is minimal k-extendable, and D4q = D(G4q , M ) is a minimal k-strong digraph on
12k + 24 vertices with Bk (D4q ) = ∅.
10


General-k Extension, Direct D8 Audit, and Bound Comparison

4

Table 1 reproduces the exact comparison table from certs/manifest.json comparing Theorem 1.1 (12k + 24) against Xiaoling He’s construction (6k 2 , [1]) and the trivial lower bound
(2k + 2).
k

He [1] (6k 2 )

Thm. 1.1 (12k + 24)

Lower bound (2k + 2)

Exact savings (%)

Floor ratio

Ratio (×100)

8
12
16
20
24
32
40
60
100
1000

384
864
1,536
2,400
3,456
6,144
9,600
21,600
60,000
6,000,000

120
168
216
264
312
408
504
744
1,224
12,024

18
26
34
42
50
66
82
122
202
2,002

68.75%
80.55%
85.93%
89.00%
90.97%
93.35%
94.75%
96.55%
97.96%
99.79%

3
5
7
9
11
15
19
29
49
499

320
514
711
909
1,107
1,505
1,904
2,903
4,901
49,900

Table 1: Exact integer comparison of counterexample orders |V (D)| copied verbatim from
certs/manifest.json (savings_pct_x100 and speedup_factor_x100 are exact
floor-divided scaled integers with zero floating-point arithmetic).

General-k construction. The exact same m = 6 architecture generalizes to arbitrary k by
setting
z := ⌈k/4⌉, r0 := 4z − k ∈ {0, 1, 2, 3}, s := k − z, e1 := 2s − k − 2,
with |V (Dk )| = 12k + 24, ℓ(t) = z for e1 + 2 ≤ t ≤ s + 1 and ℓ(t) = z − 1 otherwise, and
replacing the uniform D = [3, . . . , 3] shift in (E4) by a grouped residue sequence repeating
P
each a ∈ {0, . . . , z − 1} exactly D(a) = (k + 2) − dB1 (za ) times (so a D(a) = s). In Layer 1
(certs/manifest.json), our zero-float verifier checks all degree, injectivity, matching, pairmatching (j = 2, 3 zero-loss; j = 1 loss ≤ r0 ), and non-adjacent pair bounds for all 22 values
k ∈ {8, 11, 12} ∪ {14, 15, . . . , 32}.
Representative samples from certs/manifest.json are listed in Table 2.
Direct audit of the contracted digraph D8 . To provide an independent end-to-end
check on the actual contracted digraph D8 = D(G8 , M ) (not merely the bipartite graph G8 ),
scripts/verify_zero_float.py explicitly constructs all 120 vertices and 1020 directed arcs
of D8 , confirming:
• 60 vertices (A2 ) have exact (d+ , d− ) = (9, 8) and 60 vertices (A1 ) have exact (d+ , d− ) =
(8, 9), so |B8 (D8 )| = 0;
• every single one of the 72 non-degree-critical arcs (those joining a vertex of outdegree 9 to
a vertex of indegree 9) is certified critical by an explicit 7-vertex separating cut in D8 − a
(derived from the tight set U of size 3 in the proof of Theorem 1.1);
• exact Edmonds–Karp vertex-connectivity flow finds at least 8 internally vertex-disjoint
directed paths on all 476 tested ordered pairs from sources {0, 10, 60, 70} to all other 119
vertices.

11


k

z

r0

s

e1

n = 12k + 24 vs. He 6k 2

Deficit vector D

8
11
12
14
15
16
17
18
19
20
32

2
3
3
4
4
4
5
5
5
5
8

0
1
0
2
1
0
3
2
1
0
0

6
8
9
10
11
12
12
13
14
15
24

2
3
4
4
5
6
5
6
7
8
14

120 vs. 384 (floor 3×)
156 vs. 726 (floor 4×)
168 vs. 864 (floor 5×)
192 vs. 1,176 (floor 6×)
204 vs. 1,350 (floor 6×)
216 vs. 1,536 (floor 7×)
228 vs. 1,734 (floor 7×)
240 vs. 1,944 (floor 8×)
252 vs. 2,166 (floor 8×)
264 vs. 2,400 (floor 9×)
408 vs. 6,144 (floor 15×)

[3, 3]
[3, 2, 3]
[3, 3, 3]
[3, 2, 2, 3]
[3, 3, 2, 3]
[3, 3, 3, 3]
[3, 2, 2, 2, 3]
[3, 3, 2, 2, 3]
[3, 3, 3, 2, 3]
[3, 3, 3, 3, 3]
[3, 3, 3, 3, 3, 3, 3, 3]

Table 2: Representative general-k instances of the 12k + 24 family certified in
certs/manifest.json (count = 22, all_verified = true).
Open directions. Two natural questions remain open: (1) extending the unconditional proof
of the 12k + 24 bound (or a similarly small linear bound) to the remaining congruence classes
k ̸≡ 0 (mod 4) and the small exceptional values k ∈ {5, 6, 7} (where He’s 6k 2 gives 150, 216, 294);
and (2) determining the sharp optimal linear constant
min{|V (D)| : D minimal k-strong, Bk (D) = ∅}
∈ [2, 12].
k→∞
k

c∗ := lim inf

(Note: Theorem 1.1 proves the upper bound lim inf ≤ 12 via the subsequence k = 4q.)

5

Formal Verification and Reproducibility

The repository provides four independent verification layers:
1. Layer 1 (Zero-float exact-Z verifier): scripts/verify_zero_float.py passes a
strict AST audit (float_const=0, true_div=0, float_call=0, banned_imports=0), verifies all 19 instances k = 4q (q = 2, . . . , 20), all 22 general-k instances k ∈ {8, 11, 12} ∪
[14, 32], and the direct D8 digraph audit, and replays byte-identically under –check to
certs/manifest.json (8280 bytes).
2. Layer 2 (Read-only test suite): tests/test_all.py runs under pytest -v -W error
(5 passed) checking manifest integrity, AST purity, Lean audit certificate consistency,
exact numerical inequalities, and exact comparison table entries.
3. Layer 3 (Pure-Init Lean 4.36.0 formalization): lean/MaderF18C26.lean compiles
with autoImplicit = false, warningAsError = true, zero Mathlib dependency, zero
sorry, zero native_decide, zero Classical.choice, zero Lean.ofReduceBool, and
zero Lean.trustCompiler. Independent kernel verification via lake env leanchecker
–fresh MaderF18C26 exits with status 0, and AuditAxioms reports AUDIT_OK
THEOREMS=39 (9 zero-axiom theorems, remaining 30 using at most {propext,
Quot.sound}).
12


4. Layer 4 (Paper, figures, and manifest): Three 300-DPI figures are generated directly
from certs/manifest.json and exact integer formulas via scripts/make_figures.py.
All files are sealed by SHA256SUMS.
Honest scope note. The Lean 4.36.0 module MaderF18C26.lean formally verifies the exact
parametric and combinatorial core of Theorem 1.1 for all q ≥ 2 (and concrete comparisons
through k = 1000): order formulas and strict superiority over 6k 2 , interval-length bounds, the
closed-form degree formula dVi (zu ) summing to 4q−1 with D = 3 and gap 0, injectivity and exact
z-degree 3 of ϕ, validity and injectivity of the two-line matching M1 , validity and injectivity of
the pair-matching maps ψ1 , ψ2 , ψ3 , all arithmetic bounds closing Cases 0, 1, and 2 (including the
four averaging lemmas and master_slack_all_cases), tight criticality witness size (4q + 2) +
1 = 3+4q, and the linear-vs-quadratic factor bound. The end-to-end equivalence of dVi (zr ) with
Definition 2.1(E3), the full bipartite-to-digraph contraction (citing He’s Lemmas 2.2–2.3), the
22 general-k non-divisible-by-4 instances, and the direct D8 Edmonds–Karp audit are proved
in the paper text and/or certified by the zero-float Python verifier in Layer 1.
Lean theorem inventory (certs/lean_audit.json, 39 theorems). nTotal_eq_c26Bound,
c26Bound_lt_heBound, c26_order_lt_he_all_q, ivLen_ge, ivLen_le, dvFormula_sum_eq,
dvFormula_D_const_3, dvFormula_le_q, dvFormula_gap_zero∗ , phiTarget_lt, phiTarget_injective,
phiTarget_z_degree_3, matchZtoB1_valid, matchZtoB1_injective, matchUtoB1_valid, matchPair_valid,
matchPair_injective, case0_bound, case1_surplus, case1_single_vertex_t_full,
case1_single_vertex_t_skip, case2_w0_pair, case2_tA5_bound, case2_tA4_bound, avg_tA0, avg_tA1A,
avg_tA1B, avg_tA2, master_slack_all_cases, crit_witness_tight, linear_vs_quadratic_factor,
c26_vs_he_k8∗ , c26_vs_he_k12∗ , c26_vs_he_k16∗ , c26_vs_he_k20∗ , c26_vs_he_k100∗ , c26_vs_he_k1000∗ ,
c26_49x_at_k100∗ , c26_499x_at_k1000∗ . (∗ indicates zero axioms.)

AI assistance disclosure. This research manuscript, its explicit construction search, zerofloat Python verification scripts, Lean 4.36.0 formalization, and LaTeX typesetting were produced by Lluis Eriksson with assistance from Google Antigravity (gemini-helium-high). All
mathematical claims, finite certificates, and formal proofs were checked deterministically via
exact-integer execution and the Lean 4.36.0 kernel checker (leanchecker –fresh).

References
[1] X. He, On a conjecture of Mader concerning minimal k-strong digraphs,
arXiv:2612.25890v1 [math.CO], 16 Dec 2026.
[2] W. Mader, Connectivity and edge-connectivity in finite graphs, in Surveys in
Combinatorics, London Math. Soc. Lecture Note Ser. 38 (1979), 66–95.
[3] W. Mader, On vertices of outdegree n in minimally n-connected digraphs, J. Graph Theory
39 (2002), 129–144.
[4] N. Robertson, P. D. Seymour, and R. Thomas, Permanents, Pfaffian orientations, and
even directed circuits, Ann. of Math. (2) 150 (1999), 929–975.
[5] Z.-B. Zhang and D. Lou, Notes on bipartite graphs with a perfect matching and digraphs,
Adv. Appl. Discrete Math. 3 (2009), 155–164.

13
