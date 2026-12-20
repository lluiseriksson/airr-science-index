# Breaking the Binary and rho=2 SBO Barriers for Woodall's Conjecture: A Non-Binary Twisted-Cover Witness at (3,5), an Infinite 2-Hub Family for All tau >= 6, rho >= 2, and Universal rho = 1 Realizability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6ZHQCDBY409NXRZ7/](https://airr.science/papers/ARR-2026-6ZHQCDBY409NXRZ7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6ZHQCDBY409NXRZ7/ARR-2026-6ZHQCDBY409NXRZ7-v1.pdf](https://airr.science/papers/ARR-2026-6ZHQCDBY409NXRZ7/ARR-2026-6ZHQCDBY409NXRZ7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6ZHQCDBY409NXRZ7` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Discrete Mathematics, Combinatorics, Graph Theory
- **Keywords:** Woodall conjecture, dijoins, dicuts, Tropical Farkas duality, dicut matroid, strongly base orderable matroids, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.48/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266zhqcdby409nxrz7.v1](https://n2t.net/ark:/77985/a1arr20266zhqcdby409nxrz7.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the Binary and rho=2 SBO Barriers for Woodall's Conjecture: A Non-Binary Twisted-Cover Witness at (3,5), an Infinite 2-Hub Family for All tau >= 6, rho >= 2, and Universal rho = 1 Realizability. AIRR.SCIENCE, ARR-2026-6ZHQCDBY409NXRZ7 (v1). https://airr.science/papers/ARR-2026-6ZHQCDBY409NXRZ7/

```bibtex
@article{arr_2026_6zhqcdby409nxrz7,
  author  = {Lluis Eriksson},
  title   = {{Breaking the Binary and rho=2 SBO Barriers for Woodall's Conjecture: A Non-Binary Twisted-Cover Witness at (3,5), an Infinite 2-Hub Family for All tau >= 6, rho >= 2, and Universal rho = 1 Realizability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6ZHQCDBY409NXRZ7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6ZHQCDBY409NXRZ7/},
}
```

## Abstract

In the Decompose-Lift-Reduce (DLR) framework of Abdi, Cornuejols, and Zlatin (SIAM J. Discrete Math., 2023) for Woodall's conjecture (1976), packing tau arc-disjoint dijoins in a sink-regular (tau, tau+1)-bipartite multidigraph D=(V+, V-, E) with tau(D)=tau and |S|=tau*rho splits into (i) partitioning S into tau disjoint bases of M_dicut, and (ii) jointly tau-edge-coloring G with source multiplicities f_c(u)=1+1_{u in C_c}. We resolve both foundational open questions from ARR-2026-2X9SNW6SCQ801TVZ and classify almost the entire infinite (tau>=3, rho>=1) quadrant: (1) Universal integral realizability at rho=1 for all tau>=2 (even though the chain lower bound diverges to -infinity for tau>=7); (2) An explicit infinite 2-Hub simple family H_{tau,2} (tau>=6, rho=2) breaking ACZ's rho=2 SBO regime for arbitrary M_dicut bases with Phi_chain = 2 - floor(tau/2) <= -1 (Woodall packability survives on H_{6,2}, H_{7,2}); (3) Refutation of Open Problem 1 at (tau=3, rho=5) via an exact 10-term identity 8*Phi >= 16 - 5*rho on the 6-point non-binary twisted poset P_6 subset {0,1,2}^2 and an explicit 41-vertex simple digraph D_{3,5}^{NB} (binary-immune Phi_bin>=0, yet Phi=-1, Woodall survives); (4) An Uncolored Cross-Linked (H1)+(H2) k-Series Monotonicity Lifting Lemma (rho -> rho+k, Delta Phi = 0 via irreducible M_dicut-atom cascade) constructively refuting all (tau>=6, rho>=2), (5, rho>=3), (4, rho>=4), (3, rho>=5), leaving exactly 6 finite open cells {(3,2),(3,3),(3,4),(4,2),(4,3),(5,2)}. Verified by 36 standalone constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-audited zero-float exact-Q certificates, and 74 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-6ZHQCDBY409NXRZ7 v1 [Discrete Mathematics] 13 Dec 2026

Breaking the Binary and ρ = 2 SBO Barriers for Woodall’s
Conjecture: A Non-Binary Twisted-Cover Witness at (3, 5),
an Infinite 2-Hub Family for All τ ≥ 6, ρ ≥ 2, and Universal
ρ = 1 Realizability
Lluis Eriksson*
December 6, 2026

Abstract

Linked k-Series Monotonicity Lifting Lemma (ρ → ρ + k,
inserting k copies of Kτ,τ +1 in series with ∆Φ = 0 at
any potential via an irreducible Mdicut -atom cascade)
constructively refutes universal Mdicut -base realizability
across the entire infinite region {(τ ≥ 6, ρ ≥ 2) ∪ (5, ρ ≥
3) ∪ (4, ρ ≥ 4) ∪ (3, ρ ≥ 5)}, leaving exactly six finite cells
{(3, 2), (3, 3), (3, 4), (4, 2), (4, 3), (5, 2)} open in the infinite quadrant. All 36 core algebraic theorems compile in
standalone Lean 4.36.0 (0 sorry, 0 Classical.choice),
backed by 16 AST-audited zero-float exact-Q certificates
and 74 adversarial pytest checks.

In the Decompose–Lift–Reduce (DLR) framework of
Abdi, Cornuéjols, and Zlatin (SIAM J. Discrete Math.,
2023) for Woodall’s conjecture (1976), packing τ arcdisjoint dijoins in a sink-regular (τ, τ + 1)-bipartite multidigraph D = (V + , V − , E) with τ (D) = τ and |S| = τ ρ
splits into (i) partitioning the degree-(τ + 1) sources S
into τ disjoint bases of the crossing-supermodular dicut matroid Mdicut , and (ii) jointly τ -edge-coloring G
with prescribed source multiplicities fc (u) = 1 + 1u∈Cc .
Our companion study (ARR-2026-2X9SNW6SCQ801TVZ)
proved complete binary-dual ({0, 1}2V ) Tropical Farkas
closure Φ ≥ 0 at τ = 3, ρ ≤ 5, constructed simple
separation witnesses at (3, 6), (4, 4), (5, 3), and posed 1
Introduction and Main Classifiwhether Φ ≥ 0 extends to general real potentials R2V
cation
at τ = 3, ρ ≤ 5 (Open Problem 1) and whether universal Mdicut -base realizability holds inside ACZ’s ρ ≤ 2
strongly base orderable (SBO) packing regime. We re- Woodall’s conjecture [5] asserts that every finite directed
solve both questions sharply and classify almost the en- graph D = (V, A) with minimum directed cut size τ (D) =
tire infinite (τ ≥ 3, ρ ≥ 1) quadrant. First, we prove τ admits τ pairwise arc-disjoint dijoins. Following Abdi,
that at ρ = 1, every Mdicut -base partition is univer- Cornuéjols, and Zlatin (ACZ) [1], the Decompose–Lift–
sally integrally τ -edge-colorable for all τ ≥ 2, even Reduce (DLR) framework reduces Woodall’s conjecture
though the chain Tropical Farkas lower bound diverges to to sink-regular (τ, τ + 1)-bipartite multidigraphs D =
−∞ for τ ≥ 7. Second, we break ACZ’s ρ = 2 SBO (V + , V − , E) oriented from sources V + to sinks V − , where
regime itself for arbitrary Mdicut bases by construct- every sink has in-degree τ , every source has out-degree
ing an explicit infinite parametric family of simple di- τ or τ + 1, and S := Vτ++1 has size |S| = τ ρ for the
graphs Hτ,2 (τ ≥ 6, |V | = 2τ (τ + 1) + 2, τ (Hτ,2 ) = τ , modular discrepancy integer ρ ≥ 0 (handshaking forces
Mdmin = [1τ ]) with unbounded linear chain defect |V − | = |V + | + ρ). Every non-trivial dicut (A, B) (A ⊆
Φchain (Hτ,2 ) = 2 − ⌊τ /2⌋ ≤ −1 (so P (G, f ) = ∅), proving V + , B ⊆ V − , A∪B ̸= ∅, A∪B ̸= V + ∪V − , N − (B) ⊆ A)
that Davies–McDiarmid coupled base selection is strictly has exact size
indispensable already at ρ = 2 (certified with Woodall
survival on H6,2 and H7,2 ). Third, we refute Open Prob|δ + (A, B)| = τ (|A| − |B|) + |A ∩ S| ≥ τ.
(1)
lem 1 by constructing an explicit 41-vertex simple digraph
NB
D3,5
at (τ = 3, ρ = 5) (τ (D) = 3, Mdmin = [1, 1, 1]) on
which every binary dual satisfies Φ ≥ 0, yet a 3-level non- A τ -dijoin packing induces a partition S = C0 ⊔· · ·⊔Cτ −1
binary twisted double-cover dual in {0, 1, 2}2 achieves into τ bases of the crossing-supermodular dicut matroid
Φ = −1 < 0 (tight to unit slack R6 = 1 in an exact 10- Mdicut (requiring |A| − |B| + |A ∩ Cc | ≥ 1 on every nonterm integer algebraic identity yielding the block-Mdicut trivial dicut) together with a joint τ -edge-coloring of G =
+
−
floor 8Φ ≥ 16 − 5ρ), while Woodall packability survives (V , V , E) with source multiplicities fc (u) := 1 + 1u∈Cc
via a balanced partition. Fourth, an Uncolored Cross- and unit sink multiplicities 1.
In
our
companion
paper
[3]
* Independent Research Lab (editor@airr.science).
Pre- (ARR-2026-2X9SNW6SCQ801TVZ), we proved that every
pared with explicit Google Antigravity AI assistance under the
base C of Mdicut automatically admits an individual
AIRR Founder Protocol (AIRR-FOUNDER-1.0; operator conflict:
true). Code, Lean 4.36.0 proofs, and zero-float certificates released fC -factor with +1 Hall surplus, derived the gauge-fixed
under MIT; manuscript and figures under CC-BY-4.0.
Tropical Farkas functional Φ(x, p) certifying emptiness
1


Infinite-Quadrant Classification of Universal Mdicut-Base Realizability (Only 6 Finite Cells Open)

of the joint τ -edge-coloring polytope P (G, f ):

(u,w)∈E

+

−2
X τX
w∈V − c=0

0≤c≤τ −2

pw,c −

−2
X τX

ρ = 1 universal realizability boundary (all τ ≥ 2)

Constructive refutation boundary (all cells right/above refuted)


max 0, max (xu,c − pw,c )
Minimum dicut size τ

Φ(x, p) :=

X

(2)
fc (u) xu,c ,

u∈V + c=0

8

Universal
(Thm 2.1)

H8, 2 146v
Φ = −2

Refuted
Refuted
Refuted
Refuted
Refuted
Refuted
(Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub)

7

Universal
(Thm 2.1)

H7, 2 114v
Φ = −1

Refuted
Refuted
Refuted
Refuted
Refuted
Refuted
(Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub)

6

Universal
(Thm 2.1)

H6, 2 86v
Φ = −1

Refuted
Refuted
Refuted
Refuted
Refuted
Refuted
(Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub)

5

Universal
(Thm 2.1)

49v Simple
Open
Refuted
Refuted
Refuted
Refuted
Refuted
Φ = −1
(SBO pack)
(Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub)

4

Universal
(Thm 2.1)

Open
(SBO pack)

Open
(4-ch fail)

36v Simple
Φ = −2

Refuted
Refuted
Refuted
Refuted
(Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub) (Lift / 2-Hub)

proved the universal all-τ chain bound Φchain ≥ ⌈1 −
Open
41v Non-Bin 42v / Lift
Universal
Open
Open
Refuted
Refuted
(τ −1)(τ −2)
3 (Thm
Φ −
Φ≤ −
2.1) (SBO pack) (ACZ 6.10) (Bin Φ ≥ )
(Lift / 2-Hub) (Lift / 2-Hub)
ρ⌉, established complete binary-dual closure
2τ
+
−
1
2
3
4
5
6
7
8
Φ(x, y, p, q) ≥ 0 for all (x, y, p, q) ∈ {0, 1}2V × {0, 1}2V
Modular discrepancy parameter ρ = |S|/τ
at τ = 3, ρ ≤ 5, and constructed simple separation witnesses at (3, 6), (4, 4), (5, 3). That work left two sharp
Figure 1: Complete infinite-quadrant classification of unifoundational questions open:
versal Mdicut -base realizability in unweighted sink-regular
1. Binary vs. Real Gap (Open Problem 1 of [3]): (τ, τ + 1)-bipartite digraphs. The ρ = 1 column is uniDoes Φ ≥ 0 hold for all real potentials (x, y, p, q) ∈ versally integrally realizable for all τ ≥ 2 (Theorem 2.1);
R2V at τ = 3, ρ ≤ 5, or can non-binary potentials every cell right of/above the solid red boundary is conNB
break Mdicut -base realizability strictly before ρ = 6? structively refuted via D3,5
, Hτ,2 , and Theorem 4.1; only
the 6 amber cells remain open.
2. The ρ ≤ 2 SBO Packing Regime: ACZ [1] proved
existence of a Woodall packing for all ρ ≤ 2 (and all
τ ) via strongly base orderable (SBO) matroids and 2
Universal Realizability at ρ = 1
Davies–McDiarmid [2]. Does every arbitrary Mdicut vs. SBO Separation at ρ = 2
base partition realize jointly at ρ ≤ 2, or is coupled
base selection strictly necessary already at ρ = 2?
Theorem 2.1 (Universal Integral Realizability at ρ = 1).
0

=

1

1

Let D = (V + , V − , E) be any unweighted sink-regular
(τ, τ + 1)-bipartite multidigraph with τ (D) = τ ≥ 2 and
ρ = 1 (|S| = τ ). Then Mdicut is the uniform rank1 matroid U1,τ on S, and every Mdicut -base partition
S = {u0 } ⊔ · · · ⊔ {uτ −1 } is integrally τ -edge-colorable
(hence P (G, f ) ̸= ∅ and Φ(x, p) ≥ 0 for all real (x, p) ∈
R(τ −1)V ).

Main Results. We resolve both questions completely
and classify the entire infinite quadrant {(τ, ρ) : τ ≥
3, ρ ≥ 1} down to exactly six finite cells (Figure 1):

 Universal ρ = 1 Realizability (Theorem 2.1): At
ρ = 1, every Mdicut -base partition is integrally τ -edgecolorable for all τ ≥ 2, even though the chain lower
Proof. For any non-trivial dicut (A, B) and any singleton
bound [3] diverges to −∞ for τ ≥ 7.
{uc } ⊆ S, equation (1) gives τ (|A| − |B|) + |A ∩ S| ≥
τ . Since |A ∩ S| ≤ τ , we must have |A| − |B| ≥ 0;
 Infinite 2-Hub Family Breaking ρ = 2 for All
if |A| − |B| = 0, then |A ∩ S| = τ forces S ⊆ A and
τ ≥ 6 (Theorem 2.3): For every τ ≥ 6, our exhence |A ∩ {uc }| = 1, giving |A| − |B| + |A ∩ {uc }| ≥ 1
plicit simple digraph Hτ,2 on 2τ (τ + 1) + 2 vertices
(Lean
Theorem 1). Thus every singleton {uc } is a base
satisfies τ (Hτ,2 ) = τ and Mdmin = [1τ ], yet achieves
of Mdicut ∼
= U1,τ . Now attach one dummy source u∗
Φchain (Hτ,2 ) = 2 − ⌊τ /2⌋ ≤ −1 (P (G, f ) = ∅), provand, for each u ∈ S, detach the tail of one incident arc
ing Davies–McDiarmid coupled selection is strictly
from u and reattach that tail to u∗ (preserving its sink
necessary already at ρ = 2.
head). By handshaking τ |V − | = τ |V + \ S| + (τ + 1)τ , we
+
−
the modified
 Refutation of Open Problem 1 at (τ = 3, ρ = 5) get |V | + 1 = |V | (Lean Theorem 2), so
−
bipartite
multidigraph
is
τ
-regular
on
|V
|
vertices per
(Theorems 3.1–3.2): We prove an exact 10-term
side.
By
Kőnig’s
line-coloring
theorem,
it
decomposes
into
integer algebraic identity on the 6-point twisted poset
2
τ
perfect
matchings
M
⊔
·
·
·
⊔
M
.
The
τ
arcs
incident
0
τ −1
P6 ⊂ {0, 1, 2} (giving the sharp block-Mdicut floor
∗
colors, assigning each u ∈ S a
8Φ ≥ 16 − 5ρ), and construct an explicit 41-vertex to u receive τ distinct
∗
NB
simple digraph D3,5
(τ (D) = 3, Mdmin = [1, 1, 1]) unique excess color c (u)—a bijection S → {0, . . . , τ −
that is immune to all binary duals (Φbin ≥ 0) yet 1}. Relabeling the τ colors produces an integral τ -edgeshattered by P6 with exact Φ = −1 (slack R6 = 1), coloring for any prescribed partition S = {u0 } ⊔ · · · ⊔
{uτ −1 }.
while Woodall packability survives.

Remark 2.2 (Vacuity of the Chain Floor at ρ = 1, τ ≥ 7).
At ρ = 1, Theorem 3.1 of [3] yields Φchain ≥ ⌈1 −
(τ −1)(τ −2)
⌉, which equals −1 at τ = 7, 8, drops to −2 at
2τ
τ = 9, and diverges as −Ω(τ ) as τ → ∞ (Lean Theorems 3–4). Theorem 2.1 proves that this negative chain
floor is never realized at ρ = 1.

 Monotonicity Lifting & Infinite-Quadrant Trichotomy (Theorem 4.1): An uncolored cross-linked
k-series Kτ,τ +1 switch lifts any simple witness from
(τ, ρ) to (τ, ρ + k) (k ≥ 1) with ∆Φ = 0 at any potential, constructively refuting every cell in {(τ ≥ 6, ρ ≥
2) ∪ (5, ρ ≥ 3) ∪ (4, ρ ≥ 4) ∪ (3, ρ ≥ 5)} and leaving
only {(3, 2), (3, 3), (3, 4), (4, 2), (4, 3), (5, 2)} open.

By sharp contrast, stepping from ρ = 1 to ρ = 2 breaks
2


 Full (B ∩ Bi = Bi ): A ∩ Ai = Ai , δiext = 0, so Li =
Fi = Fi + δiext .

universal Mdicut -base realizability for every τ ≥ 6, right
inside ACZ’s ρ ≤ 2 SBO packing regime:

 Large split (4 ≤ |B ∩ Bi | < |Bi |): every u ∈ Ai has
a neighbor in B ∩ Bi , forcing A ∩ Ai = Ai , so Li =
Fi + |Bi \ B| ≥ Fi + max(1, δiext ) (Lean Theorem 29).

Theorem 2.3 (Infinite 2-Hub Family Hτ,2 Breaking
ρ = 2 for All τ ≥ 6). For every integer τ ≥ 6, write
τ = 2m + r with m = ⌊τ /2⌋ ≥ 3 and r ∈ {0, 1}. There
exists an explicit simple sink-regular (τ, τ + 1)-bipartite
digraph Hτ,2 with |V + | = τ (τ + 1), |V − | = τ (τ + 1) + 2,
|E| = τ (τ (τ + 1) + 2), ρ = 2, τ (Hτ,2 ) = τ , and an explicit
Mdicut -base partition S = C0 ⊔ · · · ⊔ Cτ −1 (Mdmin = [1τ ])
whose τ -chain Tropical Farkas dual satisfies

 Size-3 split (|B ∩ Bi | = 3): |A ∩ Ai | ≥ τ − 1 and every
u ∈ Ai ∩Cc misses ≤ 2 sinks so |A∩Ai ∩Cc | = |Ai ∩Cc |;
thus Li ≥ τ −4+|Ai ∩Cc |, which exceeds both Fi +din
i
and Fi +1 in all three block types (relay Fi = 0, din
i = 1;
uncolored hub Fi = −1, din
i ≤ 2 + r; colored hub
Fi = 1, din
≤
2
+
r;
Lean
Theorem
30).
i

Φchain (Hτ,2 ) = 2 − ⌊τ /2⌋ ≤ −1,

 Size-1, 2 split (1 ≤ |B ∩ Bi | ≤ 2): |A ∩ Ai | ≥ τ − 1
already gives Li ≥ τ −3 ≥ 3+r ≥ max(Fi +din
i , Fi +1)
so P (G, f ) = ∅ (no fractional or integral τ -edge-coloring
for all τ ≥ 6 (Lean Theorem 31).
exists). Nevertheless, by ACZ [1], every Hτ,2 admits a
If U = {0, . . . , τ − 1}, non-triviality forces B ⊊ V −
Woodall τ -dijoin packing (certified explicitly on H6,2 and
(since B = V − =⇒ A = V + ), so at least one block
Pτ −1
P
H7,2 in C08, C10).
j0 is split and Md(A, B, c) = i=0 Li ≥ 1 + i Fi =
+
−
Fτ −1
Proof. Partition V + = i=0 Ai with |Ai | = τ + 1 for 1 + (|V | + ρ − |V |) = 1. If ∅ ̸= U ⊊ {0, . . . , τ − 1},
Fτ −1
external out-arcs leave distinct sources of Ai (i ∈ Ū ), so
all i, and V − = j=0 Bj with |B0 | = |Bm | = τ + 2
every external arc from Ū intoP
B ∩ Bj (j ∈ U ) forces a
and |Bj | = τ + 1 for j ∈
/ {0, m}. Place all |S| = 2τ
distinct
source
in
A∩A
,
giving
i
/ |A∩Ai | ≥ ein (U )−
P i∈U
degree-(τ + 1) sources in two hubs: Hub 0 (A0 ) holds 2 P
ext
ext
.
Summing
cancels
δ
j∈U j
j∈U δjP identically (Lean
sources of each color c ∈ {m, . . . , τ − 1} (2(τ − m) ≤ τ + 1
Theorem 32), yielding Md(A, B, c) ≥ i∈U Fi +ein (U ) =
sources), Hub m (Am ) holds 2 sources of each color c ∈
Mdblock (U, c).
{0, . . . , m − 1} (2m ≤ τ + 1 sources), and all other blocks
(2) Block-level Mdicut verification (4 cases). For any
Ai (i ∈
/ {0, m}) are pure degree-τ relays (Ai ∩ S = ∅).
proper nonempty U ⊊ {0, P
. . . , τ − 1} and any color
Define the inter-block edge counts by a directed τ -cycle
Mi,j (Lean Theoc ∈ {0, . . . , τ − 1}, let ein := i∈U,j∈U
/
plus two opposite hub chords:
rem 8):
/ U : a(U ) − b(U ) = 0, c(U ) = 0, and strong conMi,(i+1) mod τ = 1 (0 ≤ i < τ ), Mm,0 = 1, M0,m = 1 + r,  0, m ∈
nectivity of the τ -cycle forces ein ≥ 1 =⇒ Md(U, c) ≥
1.
with all remaining out-degrees absorbed diagonally inside
Mi,i (exact flow balance and simple capacity Mi,i ≤  0, m ∈ U : a(U )−b(U ) = −2, c(U ) = 2 (all of Cc lies in
|Ai ||Bi | hold for all τ ≥ 6; Lean Theorems 5–6). Place
{0, m}), and ein ≥ 1 =⇒ Md(U, c) ≥ −2 + 2 + 1 = 1.
external arcs on distinct endpoints so every sink in Bi
 0 ∈ U, m ∈
/ U : a(U ) − b(U ) = −1. If c ≥ m, then
has ≥ τ − 1 internal neighbors in Ai (and every source
c(U ) = 2 =⇒ Md ≥ 2. If c < m, then c(U ) = 0,
in Ai misses at most 3 sinks of Bi at Hubs 0, m and at
while m ∈ Ū reaches 0 ∈ U along two arc-disjoint
most 2 at relays). Each diagonal block (Ai , Bi ) is simply
routes—the chord m → 0 and the cycle path m →
realizable by Gale–Ryser for all τ ≥ 6: in the complement
m + 1 → · · · → τ − 1 → 0 (distinct since m < τ −
bipartite graph, every source has missing degree d¯+ (u) ≤
1)—forcing
ein ≥ 2 and Md(U, c) ≥ −1 + 0 + 2 = 1.
3 and every sink has missing
degree d¯− (w) ∈ {1, 2} (with
P
 m ∈ U, 0 ∈
/ U : Symmetrically, a(U ) − b(U ) = −1; for
¯−
total missing edges
w∈Bi d (w) ≤ τ + 5); thus the
c
<
m,
c(U
) = 2 =⇒ Md ≥ 2; for c ≥ m, 0 ∈ Ū
−∗
−∗
¯
¯
conjugate sequence d
satisfies d1 = |Bi | ≥ τ + 1
P2 ¯− ∗ P
reaches
m
∈
U via both the chord 0 → m and the
−
and k=1 dk = w∈Bi d¯ (w), strictly dominating the
cycle
path
0
→ 1 → · · · → m, forcing ein ≥ 2 and
Pt
partial sums k=1 d¯+
k ≤ 3t for every t ≥ 1 since τ + 1 ≥
Md(U, c) ≥ 1.
7 > 3.
Summing Md(U, c) ≥ 1 over all τ colors simultaneously
(1) Direct charging for arbitrary dicuts (no modification certifies |δ + (U )| ≥ τ , so τ (H ) = τ and S = F C is a
τ,2
c c
of (A, B)). Let (A, B) be any non-trivial dicut (N − (B) ⊆ valid M
dicut -base partition.
A) and c ∈ {0, . . . , τ − 1}. Set U := {i : B ∩ Bi ̸= ∅}. If
(3) Exact linear Tropical Farkas defect. Evaluating
U = ∅, then B = ∅ and A ̸= ∅ give Md(A, B, c) ≥ |A| ≥ 1. the τ -chain dual v = (1i , 0τ −1−i ) on H : the only
i
τ,2
Otherwise, for each i ∈ U let Li := |A ∩ Ai | + |A ∩ Ai ∩ backward arcs (i > j) are M
τ −1,0 = 1 and Mm,0 = 1
ext
Cc | − |B ∩ Bi |, Fi := |Ai | + |Ai ∩ Cc | − |Bi |, and let δi
(edge cost +2); the sink excess bj − aj is +1 at j = 0
count the external arcs from Ū into Bi \B. Since external (weight 0) and +1 at j = m (weight +m); the source color
P
arcs enter distinct sinks of Bi , δiext ≤ min(|Bi \ B|, din
i ), excess
c<i ci,c is 0 at i = 0 and 2m at i = m. Hence
in
in
where di = 1 at relays and di ≤ 2 + r at hubs (r = 0 Φ
chain (Hτ,2 ) = 2 + m − 2m = 2 − m = 2 − ⌊τ /2⌋ ≤ −1
when τ = 6). Every sink in Bi has ≥ τ − 1 internal (Lean Theorem 7).
neighbors in Ai , every source in Ai misses ≤ 3 sinks of
Bi , and every colored source in Ai ∩ Cc (degree τ + 1, Remark 2.4 (General 2-Hub Family Hτ,ρ ). Replacing
≤ 1 external arc) misses ≤ 2 sinks of Bi . We claim hub excesses (1, 1) by (x, ρ − x) and chords Mm,0 = x,
Li ≥ Fi + δiext for every i ∈ U , with strict Li ≥ Fi + 1 M0,m = x + ρ(τ − m) − τ x (keeping compact (τ + 1)whenever block i is split (1 ≤ |B ∩ Bi | < |Bi |):
relays outside {0, m}) yields the block-level chain defect

3


(a) Strict Binary vs. Non-Binary Gap at (3, 5)
Binary LP: (7 − 2ρ)/5
Binary floor ⌈(7 − 2ρ)/5⌉
Twisted-P6 LP: (16 − 5ρ)/8
Twisted-P6 ⌈(16 − 5ρ)/8⌉

Tropical Farkas floor Φ

2
1
0

−1
D3,NB5 (41v): Φ = −1
(Binary Φ ≥ 0!)

−2
1

3

2

3

4

5

Discrepancy ρ (at τ = 3)

6

(b) ρ = 2 SBO Separation vs. ρ = 1 Universality
1

Tropical Farkas objective Φ

Φchain (Hτ,ρ ) = 1 − (m − 1)x ≤ −1 whenever (m − 1)x ≥ 2
and ρ(τ − m − 1) ≥ (τ − 2)x (Lean Theorems 10–11).
For the two boundary instances needed in Corollary 4.2,
arbitrary-dicut τ (D) = τ , Mdmin = [1τ ], and (H1)+(H2)
relays A1 are explicitly certified on compact H5,3 (69v,
180e, x = 2) and H4,5 (65v, 140e, x = 2) in Appendix A
(C12).

0

H8, 2: −2

−2
−3
−4

ρ = 1 actual Φ ≥ 0 (Thm 2.1, all τ)
ρ = 1 chain LB (vacuous for τ ≥ 7)
Hτ, 2 (ρ = 2, τ ≥ 6): Φ = 2 − ⌊τ/2⌋

−5
−6

7

H6, 2, H7, 2: −1

−1

3

4

5

6

7

8

9 10 11 12 13 14

Minimum dicut size τ

Refuting Open Problem 1:
2: (a) Strict crossover at τ = 3: the binary floor
Strict Binary-vs.-Real Phase Figure
⌈(7 − 2ρ)/5⌉ remains ≥ 0 at ρ = 5, while the non-binary
Gap at (τ = 3, ρ = 5)
block-Mdicut P6 floor ⌈(16 − 5ρ)/8⌉ drops to −1 and is

NB
realized sharp by D3,5
. (b) Unbounded linear defect
At τ = 3, our companion paper [3] proved that every Φ(Hτ,2 ) = 2 − ⌊τ /2⌋ inside ACZ’s ρ = 2 SBO regime
binary dual (x, y, p, q) ∈ {0, 1}2V satisfies 5Φ ≥ 7 − 2ρ (τ ≥ 6) versus universal Φ ≥ 0 at ρ = 1.
(or 3Φ ≥ 3 − ρ), forcing Φ ≥ 0 for all ρ ≤ 5. We now
show that passing from {0, 1}2 to the 3-level non-binary
6-point twisted double-cover poset
Crucially,
the
9
off-diagonal
arc
blocks
2 (0, 1), (0, 2), (1, 3), (2, 4), (3, 0), (3, 4), (4, 1), (4, 5), (5, 0)
P6 := {(0, 0), (0, 1), (1, 0), (1, 1), (1, 2), (2, 2)} ⊂ {0, 1, 2}
carry exact zero slack in R6 , and realizing them yields a
steepens the Tropical Farkas slope from − 25 to − 58 , break- sharp simple separation witness at (τ = 3, ρ = 5):
ing Φ ≥ 0 strictly earlier at ρ = 5 (Figure 2a).
NB
).
Theorem 3.1 (Exact 10-Term Integer Identity on P6 ). Theorem 3.2 (Refutation of Open Problem 1 via D3,5
There
exists
an
explicit
41-vertex
simple
sink-regular
For every sink-regular (3, 4)-bipartite multidigraph D with
NB
(|V + | = 18, |V − | = 23,
excess-color partition S = C0 ⊔ C1 ⊔ C2 (|Cc | = ρ) and (3, 4)-bipartite digraph D3,5
NB
every P6 -valued Tropical FarkasPdual (x, y, p, q) ∈ P6V |E| = 69, τ (D3,5
) = 3, ρ = 5; full adjacency list in Apinducing block counts ai = ni + c ci,c , bj , and Mi,j ,
pendix A) with 6 blocks of parameters a = [3, 3, 3, 3, 3, 3],
n3 = [0, 1, 0, 2, 0, 0], b = [4, 4, 4, 3, 4, 4], excess-color ma8 Φ = 2Md02,1 + Md023,1 + 2Md01234,0 + Md0235,1
trix
+ 2Md01235,1 + 2Md45,2 + Md345,2 + 2Md01345,0


+ Md2345,2 + 2Md12345,2 − 5 ρ + R6 ,
c = [0, 0, 3], [0, 1, 1], [2, 0, 1], [1, 0, 0], [0, 3, 0], [2, 1, 0] ,
(3)
P
P
where
Md
:=
(a
+
c
)
−
b
U,c
i
i,c
i∈U
j∈U j +
P
M is the block-level M
functional and and block edge matrix
i∈U,j∈U
/

i,j

dicut

R6 ≥ 0 is the explicit nonnegative integer polynomial


9
0

0
M =
1

0
2

R6 = 3c00 + 2c01 + 5c10 + 5c21 + c30 + 2c31 + 2c32
+ 3c40 + 2c42 + 5c52 + 2M03 + 2M04 + 5M05
+ 2M10 + 4M12 + 2M14 + 4M15 + 3M20 + 5M21
+ 3M25 + 4M31 + 3M32 + 3M35 + 2M40 + 5M42

1
10
0
0
1
0

2
0
10
0
0
0

0
1
0
8
0
0

0
0
2
1
9
0


0
0

0
,
0

2
10

+ 2M43 + 5M51 + 3M52 + 3M54 ≥ 0.
Consequently, for every block-Mdicut configuration satis- admitting an Mdicut -base partition with exact surpluses
fying MdU,c ≥ 1 on the 10 pairs (U, c) in (3), one has Mdmin = [1, 1, 1] and Hallmin = [1, 1, 1], such that:
8 Φ ≥ 16 − 5ρ and hence Φ ≥ ⌈(16 − 5ρ)/8⌉ (which equals 1. Binary immunity: Every binary dual (x, y, p, q) ∈
NB
+2, +1, +1, 0, −1 for ρ = 1, 2, 3, 4, 5, respectively).
{0, 1}2V on D3,5
satisfies Φ(x, y, p, q) ≥ 0 (by [3,
Theorem
3.2]).
Proof. Identity (3) is an exact
P linear combinationPof the
12
block
degree
equations
j Mi,j = 3ni +
P
P4 c ci,c , 2. Non-binary collapse: The P6 -valued dual achieves
M
=
3b
,
and
the
3
color-sum
equations
i,j
j
i
i ci,c = ρ,
exact edge cost 1 · 1 + 1 · 1 + 2 · 2 = 6, sink term 42,
formally kernel-checked in Lean 4.36.0 (Theorem 12) and
and source term 49, giving Φ = 6 + 42 − 49 = −1 < 0
verified across 60 exact configurations in C03. Substi(tight
in (3) with all 10 Md terms equal to 1 and
tuting MdU,c ≥ 1 (total weight 16) and R6 ≥ 0 yields
R
=
c
6
3,0 = 1; Lean Theorems 14–15, 26), certifying
8 Φ ≥ 16 − 5ρ (Lean Theorem 13). (We note that in a
P
(G,
f
) = ∅.
general vertex-level digraph, external arcs from Ai ∩ Cc
with i ∈
/ U entering BU contribute +2 rather than +1
NB
to the vertex-level dicut Md(AU ∪ N − (BU ), BU , c), so 3. Woodall survival: D3,5 admits a Woodall 3-dijoin
packing of sizes [23, 23, 23] via a balanced dummyMdU,c ≥ 1 is strictly a block-level condition; it serves here
source
Kőnig decomposition (C06).
to pinpoint the exact zero-slack support of R6 realized
NB
tightly by D3,5 below.)
4


(a) D (41v, τ = 3, ρ = 5, Φ = −1)

(b) Infinite 2-Hub Family Hτ (τ ≥ 6, ρ = 2, Φ = 2 − ⌊τ/2⌋)

NB
3, 5

,2

1 (cost 1)

Hub 0

1 (cost 1)
B1 (0,1)
3v/4v · C1,C2
d=10

1
B0 (0,0)
3v/4v · C2:3
d=9

1

B3 (1,1)
3v/3v · C0:1
d=8

1

B4 (1,2)
3v/4v · C1:3
d=9

1 (cost 1)

2

2

a = τ+1, b = τ+2
cols {m. . τ−1}

1

Relay τ−1
S=∅

2
B5 (2,2)
3v/4v · C0:2,C1
d=10

1

B2 (1,0)
3v/4v · C0:2,C2
d=10

Relay 1
S=∅

1
(cost 1)

1+

r

Relay m+1
S=∅

Relay 2
S=∅

1

2 edges (COST 2!) — breaks binary barrier

1

(cost 0)

Hub m

a = τ+1, b = τ+2
cols {0. . m−1}

1

Figure 3: Exact block-flow architectures of our two primary Cycle 2 constructions: (a) the 41-vertex simple
NB
non-binary witness D3,5
on P6 ⊂ {0, 1, 2}2 , where two short backward jumps have cost 1 and the wrap-around
jump (2, 2) → (0, 0) has cost 2 (impossible for any binary potential); (b) the infinite 2-Hub simple family Hτ,2
(τ ≥ 6, ρ = 2), where opposite chords 0 ↔ m provide two arc-disjoint routes into every single-hub subset while
achieving Φchain = 2 − ⌊τ /2⌋.

4

τ −2
Monotonicity
Lifting
and contributes +(τ
+ 1) c=0 vc from its τ + 1 sinks and
Pτ −2
Infinite-Quadrant
Classifica- −(2 + (τ − 1)) c=0 vc from its τ sources (one per color),
so ∆Φ = 0 identically (Lean Theorems 16, 35).
tion
Irreducible Mdicut -atom property of G(t) : Let (A′ , B ′ )

P

−
′
′
be any non-trivial dicut of D′ (ND
′ (B ) ⊆ A ) and c ∈
′
′
′
{0, . . . , τ − 1}. Split (A , B ) into (A, B) = (A ∩ V + , B ′ ∩
V − ) and (A′t , Bt′ ) = (A′ ∩ A(t) , B ′ ∩ B (t) ) (1 ≤ t ≤ k),
and define Mdloc (t) := |A′t | + |A′t ∩ Cc′ | − |Bt′ |. Inside
G(t) ∼
= Kτ,τ +1 \ M (t) : (i) if Bt′ = ∅, Mdloc (t) = |A′t | +
′
|At ∩ Cc′ | ≥ 0 (zero iff A′t = ∅); (ii) if |Bt′ | = 1 and
(t)
wτ ∈
/ Bt′ , |A′t | ≥ τ − 1 gives Mdloc (t) ≥ τ − 2 ≥ 1 (since
(t)
τ ≥ 3); (iii) if 1 ≤ |Bt′ | ≤ τ with |Bt′ | ≥ 2 or wτ ∈ Bt′ ,
′
(t)
′
At = A gives Mdloc (t) = τ + 1 − |Bt | ≥ 1; (iv) if
|Bt′ | = τ + 1, A′t = A(t) gives Mdloc (t) = 0 and forces
all τ sources of layer t − 1 into A′t−1 (with A′0 := A).
Thus Mdloc (t) ≥ 0 universally, and Mdloc (t) = 0 ⇐⇒
(A′t , Bt′ ) ∈ {(∅, ∅), (A(t) , B (t) )} (Lean Theorems 18–20,
Pk
33). Consequently, if
t=1 Mdloc (t) = 0, then any t
with A′t ∪ Bt′ ̸= ∅ must be full, cascading downwards
t → t − 1 → · · · → 1 to force all u0 , . . . , uτ −1 ∈ A.
Dicut & Mdicut preservation: Form the valid dicut
(Acl , B) of D with Acl := A ∪ {ui : wi ∈ B} and K := {i :
wi ∈ B, ui ∈
/ A}, k0 := |K|. By (H1), |Acl ∩Cc | = |A∩Cc |
(zero color loss). By (H2), k0 ≤ 1: if i ̸= j both lay in
K, then wi , wj ∈ B and the cross-arc (ui , wj ) or (uj , wi )
(which is not in the matching L, hence survives in D′ )
would force ui ∈ A or uj ∈ A, a contradiction. Thus
Pk
MdD′ (A′ , B ′ , c) = MdD (Acl , B, c) − k0 + t=1 Mdloc (t):
 (Acl , B) P
non-trivial in D: MdD (Acl , B, c) ≥ 1. If
k0 = 0,
Mdloc (t) ≥ 0 gives MdD′ ≥ 1. If k0 = 1
(k)
(say K = {r}), then wr ∈ B forces ur ∈ A′k ̸= ∅
while
/ A prevents all ui ∈ A; by the atom cascade,
Pk ur ∈
Md
loc (t) ≥ 1 = k0 , giving MdD ′ ≥ 1 (Lean
t=1
Theorem 34).

Theorem 4.1 (Uncolored Cross-Linked k-Series Monotonicity Lifting Lemma (ρ → ρ + k)). Let D =
(V + , V − , E) be any simple sink-regular (τ, τ +1)-bipartite
digraph (τ ≥ 3) with τ (D) = τ , an Mdicut -base partition
S = C0 ⊔ · · · ⊔ Cτ −1 , and a Tropical Farkas dual (x, p) ∈
R(τ −1)V with Φ(x, p) < 0. Suppose some uniformpotential block (Av , Bv ) (at potential v ∈ Rτ −1 ) contains
a size-τ matching L = {(u0 , w0 ), . . . , (uτ −1 , wτ −1 )} satisfying:
(H1) Uncolored sources: u0 , . . . , uτ −1 ∈
/ S (every ui
has out-degree τ );
(H2) Pairwise cross-linked: for all 0 ≤ i ̸= j < τ , at
least one of (ui , wj ) or (uj , wi ) lies in E(D).
Then for every integer k ≥ 1, adjoining k
disjoint copies G(1) , . . . , G(k) of Kτ,τ +1 (A(t) =
(t)
(t)
{u0 , . . . , uτ −1 } with one source per color 0, . . . , τ − 1,
(t)
(t)
and B (t) = {w0 , . . . , wτ }) at potential v, deleting
Sk
(t)
(t)
−1
L ∪ t=1 {(ui , wi )}τi=0
, and inserting the series chain
(1)
(t)
(t+1) k−1
(k)
arcs {(ui , wi )} ∪ {(ui , wi
)}t=1 ∪ {(ui , wi )} (0 ≤
i < τ ) produces a simple sink-regular (τ, τ + 1)-bipartite
digraph D′ at (τ, ρ + k) with |V + (D′ )| = |V + | + kτ ,
|V − (D′ )| = |V − | + k(τ + 1), τ (D′ ) = τ , valid Mdicut -base
(t)
partition Cc′ := Cc ∪ {uc }kt=1 , and identical Tropical
′
Farkas objective ΦD′ (x , p′ ) = ΦD (x, p) < 0.
Proof. Simplicity, degrees, and zero ∆Φ: Replacing L
and the k internal matchings by the series chain preserves all vertex degrees and adds no parallel arcs since
all A(t) , B (t) are pairwise disjoint fresh sets (Lean Theorem 17). Placing all A(t) , B (t) at potential v gives
edge cost 0 on every new/switched arc; each copy G(t)

 (Acl , B) = (∅, ∅): A = B = ∅, k0 = 0. Non-triviality

5


and 0 Classical.choice; (ii) our self-AST-audited zeroTable 1: Certified Cycle 2 witnesses and (H1)+(H2) k- float stdlib verifier (verify zero float.py) generates
series lifts (C04–C14). All τ (D), Mdmin , Φ, and Woodall 16 SHA-256 certificates (C01–C16) verifying all ρ = 1
packings (ν = τ ) are verified in pure integer arithmetic. Kőnig decompositions (τ = 3..7), 60 instances of (3),
NB
Instance
(τ, ρ) |V + | |V − | |E| τ (D) Mdmin ΦZ Dual ν
D3,5
, H6,2 , H7,2 , H8,2 , compact H5,3 , H4,5 , (H1)+(H2)
NB
3
NB+
D3,5
(3, 5) 18
23 69
3
[1 ] −1
P6
3
k-series lifts on D3,5
and H6,2 , and balanced Woodall
NB+
D3,5
(3, 5) 19
24 72
3
[13 ] −1
P6
—
packings,
passed
by
74/74
adversarial pytest checks;
NB+
3
Lift(D3,5 , 1) (3, 6) 22
28 84
3
[1 ] −1
P6
—
NB+
(iii) unconstrained HiGHS LP adversarial scans (1,050
Lift(D3,5
, 2) (3, 7) 25
32 96
3
[13 ] −1
P6
—
H6,2
(6, 2) 42
44 264 6
[16 ] −1 6-chain 6
block-clustered trials on (3, 4), (4, 3), (5, 2), returning 0
Lift(H6,2 , 1) (6, 3) 48
51 306 6
[16 ] −1 6-chain —
hits while immediately detecting LP infeasibility margin
H7,2
(7, 2) 56
58 406 7
[17 ] −1 7-chain 7
NB
8
s∗ = 1/5 on D3,5
) are reported strictly as computational
H8,2
(8, 2) 72
74 592 8
[1 ] −2 8-chain —
H5,3
(5, 3) 33
36 180 5
[15 ] −1 5-chain —
diagnostics.
4
H4,5

(4, 5)

30

35

140

4

[1 ]

−1 4-chain —

of (A′ , B ′ ) gives some A′t ∪ Bt′ P
̸= ∅, while A = ∅ blocks
the cascade, forcing MdD′ =
Mdloc (t) ≥ 1.

Open Problems for the Cluster.
1. Deciding the Exact 6 Remaining Finite
Cells: Resolve universal Mdicut -base realizability
on {(3, 2), (3, 3), (3, 4), (4, 2), (4, 3), (5, 2)}. In particular, does (3, 3) admit an unconditional all-realpotential (R2V ) Choquet closure matching ACZ [1,
Theorem 6.10], and does any higher-level {0, . . . , L}2
dual break (3, 4) or (4, 3)?

 (Acl , B) = (V + , V − ): Every u ∈ V + retains ≥ τ −1 ≥
2 arcs into V − in D′ , so B = V − forces A = V +
(k0 = 0) and w0 ∈ B forces A′k ̸= ∅. Non-triviality
forbids all k P
copies from being full simultaneously, so
MdD′ = 0 + Mdloc (t) ≥ 1.
Summing MdD′ (A′ , B ′ , c) ≥ 1 over all τ colors simultaneously certifies τ (D′ ) = τ .

2. Sharp ρ = 2 Threshold at τ = 5: We proved ρ = 2
fails universally for all τ ≥ 6, while 5-chain MILPs at
(5, 2) are infeasible. Is (5, 2) universally realizable, or
does a non-chain/non-binary dual break (5, 2)?

Corollary 4.2 (Infinite-Quadrant Classification). Every
(τ, ρ) with τ ≥ 3, ρ ≥ 1 falls into exactly one of three
pairwise disjoint regions (Lean Theorems 23–24, Table 1):
1. Universally integrally realizable: ρ = 1, all τ ≥ 2
(Theorem 2.1).

3. Coupled Base Selection Beyond ρ = 2: Since
2. Constructively refuted (P (G, f ) = ∅ for simarbitrary Mdicut -base realizability fails even at ρ = 2
ple witnesses): all (τ ≥ 6, ρ ≥ 2) (k-series lifting
(τ ≥ 6) and ρ = 5 (τ = 3) while Woodall packabilHτ,2 at relay block A1 : deleting the single external-arc
ity survives via balanced partitions, characterize the
source and sink leaves a supergraph of Kτ,τ \ Mmiss
exact coupled matroid intersection / Tropical Farkas
on τ uncolored sources for a partial matching Mmiss ,
avoidance condition governing Woodall packings for
whose cyclic-shift matching ui 7→ w(i+1) mod τ avoids
ρ ≥ 3.
2-cycles with Mmiss since 2 ̸≡ 0 (mod τ ), certifying
(H1)+(H2) for every τ ≥ 6), all (τ = 5, ρ ≥ 3)
(lifting compact H5,3 at relay A1 ; explicit adjacency
list and (H1)+(H2) matching in Appendix A, C12), References
all (τ = 4, ρ ≥ 4) (D4,4 of [3] plus lifting compact H4,5 at relay A1 ; Appendix A, C12), and all
NB
(τ = 3, ρ ≥ 5) (D3,5
of Theorem 3.2 plus k-series [1] A. Abdi, G. Cornuéjols, and M. Zlatin, On packing dijoins
in digraphs and weighted digraphs, SIAM J. Discrete Math.
NB+
lifting its 43-vertex (H1)+(H2) variant D3,5
with
37 (2023), 2417–2461.
a3 = b3 = 4, n3 [3] = 3, M3,3 = 11 at Block 3; Appendix A, Lean Theorem 36, C13).
[2] J. Davies and C. McDiarmid, Disjoint common transver-

3. Exactly 6 remaining finite open
{(3, 2), (3, 3), (3, 4), (4, 2), (4, 3), (5, 2)}.

5

sals and exchange structures, J. London Math. Soc. 14
(1976), 55–62.

cells:

[3] L. Eriksson, Automatic Hall Surplus, Exact Tropical Farkas Duality, and the Sharp (τ, ρ) Realizability Phase Boundary for Woodall’s Conjecture,
AIRR ARR-2026-2X9SNW6SCQ801TVZ (2026), https://
airr.science/papers/ARR-2026-2X9SNW6SCQ801TVZ/.

Verification Architecture and
Open Problems

Formal and Exact-Q Verification. All Lean 4.36.0 [4] S. Fujishige, Structures of polyhedra determined by subproofs, Python verifiers, certificates, and adversarmodular functions on crossing families, Math. Program.
ial tests are archived persistently at https://airr.
29 (1984), 125–141.
science/papers/ARR-2026-6ZHQCDBY409NXRZ7/.
Specifically:
(i)
36
constructive
theorems [5] D. R. Woodall, Menger and Kőnig systems, in Theory
(WoodallNonbinarySBO.lean) compile cleanly in
and Applications of Graphs, LNM 642, Springer (1978),
Lean 4.36.0 (strict warning-as-error mode) with 0 sorry
620–635.
6


A

Explicit
Adjacency
Lists, Mdmin = [15 ], C12):
B0: 0(2):{1..5, 11}; 1(2):{6..10, 17}; 2(2):{3..8}; 3(3):{0..3, 9, 10};
5(3):{0..4, 10}; 6(4):{5..10}; 7(4):{0..5}; 8(4):{0, 6..10}.
(H1)+(H2) Matchings, and 4(3):{4..9};
B1:
9(∗):{13..16, 18};
10(∗):{12..16};
11(∗):{11..15};
12(∗):{11..14, 16}; 13(∗):{11..13, 15, 16}; 14(∗):{11, 12, 14..16}.
Packing Certificates
B2: 15(0):{0, 17..20, 23}; 16(0):{1, 17, 18, 21..23}; 17(0):{19..24};
18(1):{17, 19..23}; 19(1):{18..23}; 20(1):{17..22}.
B3:
21(∗):{26..30};
22(∗):{25..29};
23(∗):{24..28};
24(∗):{24..27, 29}; 25(∗):{24..26, 28, 29}; 26(∗):{24, 25, 27..29}.
B4:
27(∗):{2, 32..35};
28(∗):{31..35};
29(∗):{30..34};
30(∗):{30..33, 35}; 31(∗):{30..32, 34, 35}; 32(∗):{30, 31, 33..35}.

To ensure full self-contained verification from this
PDF alone (alongside machine-readable exact-Q certificates C01–C16 at https://airr.science/papers/
ARR-2026-6ZHQCDBY409NXRZ7/), we print the complete
NB
adjacency lists of all four finite base witnesses (D3,5
,
NB+
D3,5 , H5,3 , and H4,5 ), the explicit 3-dijoin packing of
NB
D3,5
, and the explicit (H1)+(H2) matchings used in
Corollary 4.2. In every list, each source u is shown with
its excess color c∗ (u) in parentheses (* denotes uncolored degree τ , i.e., u ∈
/ S) and its sink out-neighbors in
{0, . . . , |V − | − 1}. For each fixed finite digraph below,
τ (D) = τ and Mdmin = [1τ ] are finite deterministic properties verified by exact integer v0 -pivoted Dinic/Picard
min-cut closures over all 2(|V | − 1) forced vertex pairs
(C04–C05, C12–C13).

Certified (H1)+(H2) matching in B1:
L
=
{(9, 13), (10, 12), (11, 11), (12, 14), (13, 16)}
(all
5
sources uncolored; every pair {ui , uj } has (ui , wj ) ∈ E
or (uj , wi ) ∈ E, verifiable directly above).
A.4. Compact H4,5 (65v, 140e, τ = 4, ρ = 5,
Base for (4, ρ ≥ 5)). Parameters a = [10, 5, 10, 5],
b = [12, 5, 13, 5], Mi,(i+1) mod 4 = 1, M2,0 = 2,
M0,2 = 4, diagonals [45, 19, 47, 19] (Φchain = −1, τ = 4,
Mdmin = [14 ], C12):
B0: 0(2):{4..7, 12}; 1(2):{8..11, 17}; 2(2):{0..3, 18}; 3(2):{4..7, 19};
4(2):{8..11, 20}; 5(3):{3..7}; 6(3):{0, 8..11}; 7(3):{1..5}; 8(3):{6..10};
9(3):{0..3, 11}.
B1:
10(∗):{14..16, 21};
11(∗):{13..16};
12(∗):{12..15};
13(∗):{12..14, 16}; 14(∗):{12, 13, 15, 16}.
B2:
15(0):{0, 18..21};
16(0):{1, 22..25};
17(0):{26..30};
18(0):{22..26}; 19(0):{17, 18, 27..29}; 20(1):{19..23}; 21(1):{24..28};
22(1):{17..20, 29}; 23(1):{21..25}; 24(1):{17, 26..29}.
B3:
25(∗):{2, 32..34};
26(∗):{31..34};
27(∗):{30..33};
28(∗):{30..32, 34}; 29(∗):{30, 31, 33, 34}.

NB
A.1. D3,5
(41v, 69e, τ = 3, ρ = 5) and Explicit
3-Dijoin Packing. B0 ((0, 0), B0 = {0..3}): 0(2):{0, 1, 3, 4};

1(2):{0, 2, 3, 8}; 2(2):{1, 2, 3, 9}.
B1 ((0, 1), B1 = {4..7}): 3(∗):{4, 6, 7}; 4(1):{5, 6, 7, 12};
5(2):{4, 5, 6, 7}.
B2 ((1, 0), B2 = {8..11}): 6(0):{8, 10, 11, 15}; 7(0):{9, 10, 11, 16};
8(2):{8, 9, 10, 11}.
B3 ((1, 1), B3 = {12..14}): 9(∗):{13, 14, 17}; 10(∗):{12, 13, 14};
11(0):{0, 12, 13, 14}.
B4
((1, 2),
B4
=
{15..18}):
12(1):{5, 15, 16, 18};
13(1):{15, 17, 18, 19}; 14(1):{16, 17, 18, 20}.
B5
((2, 2),
B5
=
{19..22}):
15(0):{1, 19, 21, 22};
16(0):{2, 20, 21, 22}; 17(1):{19, 20, 21, 22}.

Certified (H1)+(H2) matching in B1:
L
=
{(10, 14), (11, 13), (12, 12), (13, 16)} (all 4 sources
uncolored; all 6 cross-pairs covered directly in B1).

A.5. Deterministic Gale–Ryser Wiring and Balanced Woodall Packings for Hτ,2 (τ ≥ 6). Place
external arcs first on distinct highest-remaining-capacity
endpoints in each block (so every sink receives ≤ 1 exExplicit Woodall 3-dijoin packing (C06, rank r = 1; re- ternal arc and every source sends ≤ 1), then realize each
NB
versing each Dk makes D3,5
strongly connected):
diagonal block Mi,i by the Gale–Ryser algorithm. For
D0 (23): (0, 4), (1, 0), (1, 2), (2, 3), (3, 6), (4, 12), (5, 5), (5, 7), (6, 10),
6
(6, 15), (7, 11), (8, 8), (8, 9), (9, 17), (10, 14), (11, 13), (12, 18), (13, 19), H6,2 (m = 3, r = 0), a = [7 ], b = [8, 7, 7, 8, 7, 7], Mi,i =
(14, 16), (15, 1), (16, 20), (16, 22), (17, 21).
[46, 41, 41, 46, 41, 41]; for H7,2 (m = 3, r = 1), a = [87 ],
D1 (23): (0, 0), (1, 3), (2, 1), (2, 2), (3, 7), (4, 5), (4, 6), (5, 4), (6, 8),
(7, 9), (7, 10), (8, 11), (9, 13), (10, 12), (11, 14), (12, 15), (12, 16), (13, 17), b = [9, 8, 8, 9, 8, 8, 8], Mi,i = [61, 55, 55, 60, 55, 55, 55]; for
(13, 18), (14, 20), (15, 22), (16, 21), (17, 19).
H8,2 (m = 4, r = 0), a = [98 ], b = [10, 9, 9, 9, 10, 9, 9, 9],
D2 (23): (0, 1), (0, 3), (1, 8), (2, 9), (3, 4), (4, 7), (5, 6), (6, 11), (7, 16),
(8, 10), (9, 14), (10, 13), (11, 0), (11, 12), (12, 5), (13, 15), (14, 17), Mi,i = [78, 71, 71, 71, 78, 71, 71, 71]. On H6,2 and H7,2 ,
(14, 18), (15, 19), (15, 21), (16, 2), (17, 20), (17, 22).
detaching the r-th sorted arc tail of utρ+j (0 ≤ t < τ, 0 ≤
j < ρ) to dummy source |V + | + j yields a τ -regular biNB+
A.2. D3,5
(43v, 72e, τ = 3, ρ = 5, (H1)+(H2) Base partite graph whose Kőnig matching decomposition is
for (3, ρ ≥ 6)). Adding 1 uncolored source and 1 sink certified strongly connected under arc reversal for all τ
to Block 3 (a = [3, 3, 3, 4, 3, 3], b = [46 ], M3,3 = 11, Lean matchings (C08, C10).
Theorem 36, C13) keeps Φ = −1, τ = 3, Mdmin = [1, 1, 1]:
B0: 0(2):{0, 1, 3, 4}; 1(2):{0, 2, 3, 8}; 2(2):{1, 2, 3, 9}.
B1: 3(∗):{4, 6, 7}; 4(1):{5, 6, 7, 12}; 5(2):{4, 5, 6, 7}.
B2: 6(0):{8, 10, 11, 16}; 7(0):{9, 10, 11, 17}; 8(2):{8, 9, 10, 11}.
B3:
9(∗):{14, 15, 18}; 10(∗):{13, 14, 15}; 11(∗):{12, 13, 14};
12(0):{0, 12, 13, 15}.
B4:
13(1):{5, 16, 17, 19};
14(1):{16, 18, 19, 20};
15(1):{17, 18, 19, 21}.
B5:
16(0):{1, 20, 22, 23};
17(0):{2, 21, 22, 23};
18(1):{20, 21, 22, 23}.

Certified (H1)+(H2) matching in B3:
L
=
{(9, 14), (10, 13), (11, 12)} (all three sources uncolored; cross-arcs (10, 14), (11, 14), (11, 13) ∈ E cover all 3
pairs).
A.3. Compact H5,3 (69v, 180e, τ = 5, ρ = 3,
Base for (5, ρ ≥ 3)). Parameters a = [9, 6, 6, 6, 6],
b = [11, 6, 7, 6, 6], Mi,(i+1) mod 5 = 1, M2,0 = 2, M0,2 = 1,
diagonals [52, 29, 33, 29, 29] (Φchain = −1, τ = 5,
7
