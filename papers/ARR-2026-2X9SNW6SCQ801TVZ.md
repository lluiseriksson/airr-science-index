# Automatic Hall Surplus, Exact Tropical Farkas Duality, and the Sharp (tau, rho) Realizability Phase Boundary for Woodall's Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2X9SNW6SCQ801TVZ/](https://airr.science/papers/ARR-2026-2X9SNW6SCQ801TVZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2X9SNW6SCQ801TVZ/ARR-2026-2X9SNW6SCQ801TVZ-v1.pdf](https://airr.science/papers/ARR-2026-2X9SNW6SCQ801TVZ/ARR-2026-2X9SNW6SCQ801TVZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2X9SNW6SCQ801TVZ` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Discrete Mathematics, Combinatorics, Graph Theory
- **Keywords:** Woodall's conjecture, dijoins and dicuts, crossing-supermodular matroid, Tropical Farkas duality, bipartite edge coloring, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.04/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262x9snw6scq801tvz.v1](https://n2t.net/ark:/77985/a1arr20262x9snw6scq801tvz.v1)

## How to Cite

> Lluis Eriksson (2026). Automatic Hall Surplus, Exact Tropical Farkas Duality, and the Sharp (tau, rho) Realizability Phase Boundary for Woodall's Conjecture. AIRR.SCIENCE, ARR-2026-2X9SNW6SCQ801TVZ (v1). https://airr.science/papers/ARR-2026-2X9SNW6SCQ801TVZ/

```bibtex
@article{arr_2026_2x9snw6scq801tvz,
  author  = {Lluis Eriksson},
  title   = {{Automatic Hall Surplus, Exact Tropical Farkas Duality, and the Sharp (tau, rho) Realizability Phase Boundary for Woodall's Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2X9SNW6SCQ801TVZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-2X9SNW6SCQ801TVZ/},
}
```

## Abstract

Woodall's conjecture (1976) asserts that in every directed graph D=(V,A), the maximum number of pairwise arc-disjoint dijoins equals the minimum size tau(D) of a directed cut. Abdi, Cornuejols, and Zlatin (2023) introduced the modular discrepancy parameter rho(tau,D), reduced the problem via Decompose-Lift-Reduce (DLR) to sink-regular (tau,tau+1)-bipartite digraphs, proved packing for rho <= 2 (all tau, even weighted), and proved unweighted [[3,3]]. We map the polyhedral and matroidal decoupling threshold between dicut covering and bipartite edge-coloring realizability across the (tau,rho) plane. First, we prove that for every unweighted sink-regular (tau,tau+1)-bipartite multidigraph with tau(D)=tau >= 2 and rho >= 1, the crossing-supermodular dicut matroid M_dicut on the degree-(tau+1) source set S (|S|=tau*rho) unconditionally admits a tau-base partition S = C_0 u... u C_{tau-1}, and every base C automatically satisfies Hall's f_C-factor condition with strict surplus >= +1 on every proper nonempty B subsetneq V^-. Second, gauge-fixing the Farkas dual of the joint tau-edge-coloring polytope P(G,f) yields a (tau-1)-dimensional Tropical Farkas functional Phi, for which we prove an exact all-tau chain identity tau*Phi_chain >= tau - (tau-1)(tau-2)*rho/2 with nonnegative edge and color slacks, and at tau=3 a complete binary-dual ({0,1}^{2V}) closure covering all 15 nonempty corner subsets with arbitrary sink blocks (5*Phi >= 7-2*rho on 4 blocks, 3*Phi >= 3-rho on 3-chains, Phi >= 0 on stars/pairs/singletons), proving Phi >= 0 for all binary duals whenever rho <= 5 (while general real potentials R^{2V} remain Open Problem 1). Third, we construct three explicit simple sink-regular separation witnesses at (3,6) (42v, 72e, Phi=-3), (4,4) (36v, 80e, Phi=-2), and (5,3) (49v, 130e, Phi=-1), each admitting a certified M_dicut-base partition with P(G,f)=empty while Woodall packability itself survives via balanced partitions. Finally, we exhibit a 26-vertex tau=1 precoloring-gadget half-integral gap and prove a Tait Parity Law resolving planar dual Woodall at tau(D)=3 for all odd-dicycle triangulations. All 34 algebraic core theorems are verified in standalone Lean 4.36.0 (0 sorry, 0 Classical.choice), paired with 16 AST-audited zero-float exact-Q certificates and 70 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-2X9SNW6SCQ801TVZ v1 [Discrete Mathematics] 13 Dec 2026

Automatic Hall Surplus, Exact Tropical Farkas Duality,
and the Sharp (τ, ρ) Realizability Phase Boundary for
Woodall’s Conjecture
Lluis Eriksson*
December 6, 2026

Abstract

26-vertex τ = 1 precoloring-gadget half-integral gap for
P (G, f ) and prove a Tait Parity Law resolving planar
dual Woodall at τ (D) = 3 for all odd-dicycle triangulations. All algebraic core identities (34 theorems) are
verified in standalone Lean 4.36.0 with zero sorry and
zero Classical.choice, paired with 16 AST-audited
zero-float exact-Q certificates and 70 adversarial pytest
checks.

Woodall’s conjecture (1976) asserts that in every directed graph D = (V, A), the maximum number of
pairwise arc-disjoint dijoins equals the minimum size
τ (D) of a directed cut. Abdi, Cornuéjols, and Zlatin
(SIAM J. Discrete Math., 2023) introduced the modular discrepancy parameter ρ(τ, D), reduced the problem via Decompose–Lift–Reduce (DLR) to sink-regular
(τ, τ + 1)-bipartite digraphs, proved packing for ρ ≤ 2
(all τ , even weighted) via strongly base orderable matroids, and proved unweighted [[3, 3]]. We map the
polyhedral and matroidal decoupling threshold between
dicut covering and bipartite edge-coloring realizability
across the (τ, ρ) plane. First, we prove that for every
unweighted sink-regular (τ, τ + 1)-bipartite multidigraph
with τ (D) = τ ≥ 2 and ρ ≥ 1, the crossing-supermodular
dicut matroid Mdicut on the degree-(τ + 1) source set
S (|S| = τ ρ) unconditionally admits a τ -base partition
S = C0 ⊔ · · · ⊔ Cτ −1 , and every base C automatically satisfies Hall’s fC -factor condition with strict surplus ≥ +1
on every proper nonempty B ⊊ V − (pinpointing the exact unweighted inequality |B \ Bpriv | ≤ |A1 (B)| violated
by weight-0 arcs in the Schrijver 1980 and Cornuéjols–
Guenin 2002 counterexamples). Second, gauge-fixing
the Farkas dual of the joint τ -edge-coloring polytope
P (G, f ) yields a (τ − 1)-dimensional Tropical Farkas functional Φ, for which we prove an exact all-τ chain identity
τ Φchain ≥ τ − 21 (τ − 1)(τ − 2)ρ with nonnegative edge
and color slacks, and at τ = 3 a complete binary-dual
({0, 1}2V ) closure covering all 15 nonempty corner subsets with arbitrary sink blocks (5Φ ≥ 7 − 2ρ on 4 blocks,
3Φ ≥ 3 − ρ on 3-chains, Φ ≥ 0 on stars/pairs/singletons),
proving Φ ≥ 0 for all binary duals whenever ρ ≤ 5
(while general real potentials R2V remain Open Problem 1). Third, we refute universal Mdicut -decoupling at
the exact threshold via three explicit simple sink-regular
separation witnesses at (τ, ρ) = (3, 6) (42 vertices, 72
edges, Φ = −3), (4, 4) (36 vertices, 80 edges, Φ = −2),
and (5, 3) (49 vertices, 130 edges, Φ = −1), each admitting a certified Mdicut -base partition (all surpluses
+1) with P (G, f ) = ∅, while Woodall packability itself
survives via balanced partitions. Finally, we exhibit a

1

Introduction and Main Results

Let D = (V, A) be a finite directed graph (possibly with
parallel arcs). A nonempty proper vertex set U ⊊ V with
δ − (U ) = ∅ defines a dicut δ + (U ); a dijoin is an arc subset
J ⊆ A intersecting every dicut (equivalently, reversing or
contracting J makes D strongly connected). While the
Lucchesi–Younger theorem [7] equates minimum dijoin
size to maximum disjoint dicuts, the dual packing question posed by Woodall [10, 11]—now marking its 50th
anniversary—remains wide open already at minimum
dicut size τ (D) = 3:
Conjecture 1.1 (Woodall, 1976). If every dicut of D has
size at least τ , then A can be partitioned into τ pairwise
disjoint dijoins.
Its {0, 1}-weighted generalization (Edmonds–Giles) was
disproved by Schrijver [8] (12 vertices, τ = 2, ν = 1) and
Cornuéjols–Guenin [2]. Recent breakthroughs include
approximate packings of size ⌊τ /6⌋ via nowhere-zero
flows [3] and the structural reduction of Abdi, Cornuéjols,
and Zlatin (ACZ) [1], who defined the modular discrepancy

1X
ρ(τ, D, w) :=
(w(δ + (v)) − w(δ − (v))) mod τ ,
τ
v∈V

reduced general instances via Decompose–Lift–Reduce
(DLR) to sink-regular (τ, τ + 1)-bipartite digraphs—
bipartite digraphs D = (V + , V − , E) oriented from
sources V + to sinks V − in which every sink has degree
τ , every source has degree τ or τ + 1, and S := Vτ++1
has size |S| = τ ρ—and established packing for ρ ≤ 2 (all
τ , even weighted, via strongly base orderable matroids
and the Davies–McDiarmid theorem [4]) as well as un* Independent Research Lab (editor@airr.science).
Pre- weighted [[3, 3]] ([1, Theorem 6.10]). All unweighted cases
pared with explicit Google Antigravity AI assistance under the
[[3, 4]], [[3, 5]], [[4, 3]], [[5, 3]] remain open.
AIRR Founder Protocol (AIRR-FOUNDER-1.0; operator conflict:
In any sink-regular (τ, τ + 1)-bipartite digraph D =
true). Code, Lean 4.36.0 proofs, and zero-float certificates released
under MIT; manuscript and figures under CC-BY-4.0.
(V + , V − , E), handshaking gives τ |V − | = τ |V + | + |S|, so
1


M

|V − | = |V + | + ρ. A pair (A, B) with A ⊆ V + , B ⊆ V − ,
N (B) ⊆ A defines a dicut of exact size

(τ, ρ) Realizability Map & Chain Floors for dicut-Base Partitions
ΦLP = −1: ρ = (τ − 1)(4ττ − 2)
ΦLP = 0: ρ = (τ − 1)(2ττ − 2)

|Jc ∩ δ + (A, B)| = d(A, B) + |A ∩ Cc |.

Minimum dicut size τ

|δ + (A, B)| = τ (|A| − |B|) + |A ∩ S| = τ d(A, B) + |A ∩ S|,
(1)
where d(A, B) := |A| − |B|. In any τ -dijoin packing
E = J0 ⊔ · · · ⊔ Jτ −1 , every sink w ∈ V − and every degreeτ source u ∈ V + \ S receives exactly one edge of each
color, while each u ∈ S receives one excess color c∗ (u) ∈
{0, . . . , τ − 1} with multiplicity 2 and all other colors
with multiplicity 1. Writing Cc := (c∗ )−1 (c) (|Cc | = ρ),
the color-c intersection with δ + (A, B) is identically
(2)

7

SBO pack
(LB -1)

SBO pack
(LB -3)

Chain LB
-5

Chain LB
-7

Chain LB
-9

Chain LB
-11

Chain LB
-14

Chain LB
-16

6

ACZ SBO
(packing)

SBO pack
(LB -2)

Chain LB
-4

Chain LB
-5

Chain LB
-7

Chain LB
-9

Chain LB
-10

Chain LB
-12

5

ACZ SBO
(packing)

SBO pack
(LB -1)

49v Simple
Φ = −1

Chain LB
-3

Chain LB
-5

Chain LB
-6

Chain LB
-7

Chain LB
-8

4

ACZ SBO
(packing)

ACZ SBO
(packing)

Open
(floor −1)

36v Simple
Φ = −2

Chain LB
-2

Chain LB
-3

Chain LB
-4

Chain LB
-5

3

ACZ SBO
(packing)

ACZ SBO
(packing)

ACZ
Thm 6.10

Binary

Binary

42v Simple
Φ = −3

Chain LB
-1

Chain LB
-1

1

2

4

5

6

7

8

3

Φ≥0

Φ≥0

Modular discrepancy parameter ρ = |S|/τ

Figure 1: The (τ, ρ) realizability map and chain lower
bounds for Mdicut -base partitions in unweighted sinkregular (τ, τ + 1)-bipartite digraphs. Dashed/solid curves
plot the continuous LP contours ΦLP = 0 and ΦLP = −1
from Theorem 3.1. For ρ ≤ 2, ACZ [1] guarantees existence of a Woodall packing via SBO matroids (ACZ SBO),
whereas universal realizability of arbitrary Mdicut -base
partitions remains open where the chain floor turns negative at τ ≥ 5, ρ = 2 (SBO pack (LB)). Highlighted red
cells mark our three explicit simple separation witnesses
at (3, 6), (4, 4), and (5, 3); lighter red cells show the
Theorem 3.1 lower bound (Chain LB) without claiming
witness realizations; (4, 3) remains open (chain floor −1).

This splits Woodall’s packing problem cleanly into two
coupled requirements: (i) a dicut-covering partition S =
C0 ⊔ · · · ⊔ Cτ −1 satisfying d(A, B) + |A ∩ Cc | ≥ 1 on
all non-trivial dicuts, and (ii) joint τ -edge-colorability of
G = (V + , V − , E) with prescribed source multiplicities
fc (u) := 1 + 1u∈Cc and unit sink multiplicities 1.

Main Contributions. We map the polyhedral and
matroidal decoupling boundary between requirements (i)
and (ii) across the (τ, ρ) plane (Figure 1):
1. Dicut-Matroid Partitioning & Automatic Hall
Surplus (Theorems 2.1–2.3). For all τ ≥ 2 and
ρ ≥ 1 (ρ = 0 being trivially S = ∅), requirement (i) 4. Sharp Explicit Simple Separation Witnesses
always holds via a crossing-supermodular matroid
(Theorem 4.1). We refute the conjecture that evMdicut on S, and every base C of Mdicut automatically
ery Mdicut -base partition is jointly τ -edge-colorable
satisfies Hall’s fC -factor condition with strict surplus
via three explicit simple sink-regular digraphs: 42
≥ +1 on every proper nonempty B ⊊ V − . This 6vertices at (τ = 3, ρ = 6) (Φ = −3), 36 vertices
line proof isolates the exact unweighted inequality
at (τ = 4, ρ = 4) (Φ = −2), and 49 vertices at
|B \ Bpriv | ≤ |A1 (B)| broken by weight-0 arcs in [8, 2].
(τ = 5, ρ = 3) (Φ = −1). Notably, (τ = 5, ρ = 3)
breaks universal Mdicut -base realizability right at
2. Universal All-τ Chain Tropical Farkas Identity
ρ = 3, immediately past ACZ’s ρ ≤ 2 SBO packing
(Theorem 3.1). Gauge-fixing the Farkas dual of
regime. On all three witnesses, Woodall packability
the joint τ -edge-coloring polytope P (G, f ) yields a
itself survives via balanced partitions.
(τ − 1)-dimensional Tropical Farkas functional Φ. For
all τ ≥ 3 and ρ ≥ 1, every τ -step chain dual with 5. Precoloring Integrality Gap & Planar Tait Parity Law (Theorems 5.1–5.2). We exhibit a 26nonempty source blocks satisfies the exact integer
vertex τ = 1 bipartite multigraph where P (G, f )
identity
contains an exact {0, 21 , 1} point yet zero integral 3τ
−1
colorings, contrasted with zero gaps across 3,309 tested
X
τ Φchain =
Md(Ik , (k − 1) mod τ )
Mdicut partitions at τ = 3, ρ ≤ 5. For planar dual
k=0
Woodall at τ (D) = 3, we prove a Tait Parity Law
(τ − 1)(τ − 2)
resolving all odd-dicycle planar triangulations.
ρ + Redge + Rcolor
−
2
with Redge , Rcolor ≥ 0, forcing the exact ceiling floor

−2) 
Φchain ≥ 1 − (τ −1)(τ
ρ .
2τ

2

3. Complete Binary-Dual Closure for τ = 3, ρ ≤
5 (Theorem 3.2). At τ = 3, every binary dual
(x, y, p, q) ∈ {0, 1}2V across all 15 nonempty sourceblock subsets (with arbitrary sink blocks B0 , . . . , B3 )
satisfies 5Φ ≥ 7 − 2ρ (4 blocks), 3Φ ≥ 3 − ρ (3chains), Φ ≥ 1 (stars/2-blocks), or Φ ≥ 0 (singletons),
certifying Φ ≥ 0 unconditionally for all binary duals
at ρ ∈ {1, . . . , 5} and arbitrary degree-3 source counts
n3 ≥ 0. (General real potentials R2V remain Open
Problem 1.)

Dicut Matroid and Automatic
Hall Surplus

Theorem 2.1 (Crossing-Supermodular Dicut Matroid).
Let D = (V + , V − , E) be a sink-regular (τ, τ + 1)-bipartite
multidigraph with τ (D) = τ ≥ 2 and ρ ≥ 1 (|S| = τ ρ;
when ρ = 0, S = ∅ is trivial). For ∅ =
̸ X ⊊ S, define

p(X) := max 1−d(A, B) : nontriv. (A, B), A∩S = X
(with p(X) = −∞ if no such dicut exists). Then p is
crossing-supermodular, its box-constrained base polyhedron B(p) = {z ∈ [0, 1]S : z(S) = ρ, z(X) ≥ p(X)}
2


contains the uniform point z ∗ = ( τ1 , . . . , τ1 ), hence B(p)
is the base polytope of a rank-ρ matroid Mdicut on S,
and S partitions into τ disjoint bases C0 ⊔ · · · ⊔ Cτ −1 of
Mdicut .

Since N (Bpriv ) ⊆ A≥2 , A≥2 ̸= ∅, and Bpriv ⊆ B ⊊ V − ,
the pair (A≥2 , Bpriv ) is a non-trivial dicut of D. Hence
|A≥2 | − |Bpriv | + |C ∩ A≥2 | ≥ 1: for ∅ =
̸ A≥2 ∩ S ⊊ S this
is the Mdicut base inequality; if A≥2 ∩ S = ∅, then (1)
gives τ (|A≥2 | − |Bpriv |) ≥ τ ; and if A≥2 ∩ S = S, then
Proof. If X1 , X2 ⊊ S cross (X1 ∩ X2 ̸= ∅ and X1 ∪ X2 ̸=
|C ∩ A≥2 | = ρ and (1) gives τ (|A≥2 | − |Bpriv | + ρ) ≥ τ .
S) with non-trivial witness dicuts (A1 , B1 ) and (A2 , B2 ),
Adding (3) cancels |A1 | identically (Lean Theorem 7):
then N (B1 ∩ B2 ) ⊆ A1 ∩ A2 and N (B1 ∪ B2 ) ⊆ A1 ∪ A2 ,
with both dicuts non-trivial because ∅ ̸= X1 ∩ X2 ⊆ |A|−|B|+|C ∩A | ≥ |A |−|B |+|C ∩A | ≥ 1.
≥2
≥2
priv
≥2
A1 ∩A2 and A1 ∪A2 ̸⊇ S. Exact modularity of d(A, B) =
|A| − |B| yields
Remark 2.4 (Why Schrijver’s Weighted Counterexam(1 − d(A1 ∪ A2 , B1 ∪ B2 )) + (1 − d(A1 ∩ A2 , B1 ∩ B2 )) ple Fails). In {0, 1}-weighted digraphs [8, 2], a source
u ∈ A1 (B) can send one weight-1 arc and arbitrarily
= (1 − d1 ) + (1 − d2 ),
many weight-0 arcs into B, violating (3) and destroyso p is crossing-supermodular. By (1), every non-trivial ing automatic Hall feasibility. Theorem 2.3 shows that in
dicut satisfies τ d(A, B)+|A∩S| ≥ τ , i.e., τ (1−d(A, B)) ≤ unweighted Woodall instances, individual single-color fea|A ∩ S| (Lean Theorem 6). Thus z ∗ (X) = |X|/τ ≥ sibility never fails—only multi-color coupling can obstruct
̸ X ⊊ realizability.
p(X) (and in particular p(X) ≤ |X|) for all ∅ =
∗
∗
S, and z (S) = ρ, so z ∈ B(p) ̸= ∅. By Fujishige’s
theorem on crossing-supermodular base polyhedra and
3 Tropical Farkas Duality and the
box-intersection preservation [6, 9], the integer-valued
crossing-supermodular polyhedron intersected with [0, 1]S
Universal Phase Boundary
is a matroid base polytope B(Mdicut ). Since τ1 1S ∈
B(Mdicut ), Edmonds’s Matroid Partitioning Theorem [5] Fix a sink-regular (τ, τ + 1)-bipartite multidigraph D and
an Mdicut -base partition S = C0 ⊔ · · · ⊔ Cτ −1 . The joint
partitions S into τ disjoint bases of Mdicut .
τ -edge-coloring LP relaxation is
Remark 2.2 (Mod-τ Uncrossing). For any two crossn
ing tight dicuts (|δ + | = τ ), modularity (1) forces both P (G, f ) := x ∈ [0, 1]E×[τ ] : P xe,c = 1,
c
union and intersection to be tight (Lean Theorems 1–3),
o
P
P
hence |A1 ∩ A2 ∩ S| ≡ 0 (mod τ ). At τ = 3, tight 3e∈δ(w) xe,c = 1,
e∈δ(u) xe,c = fc (u) .
element S-traces cannot intersect in 1 or 2 vertices (Lean
Theorem 4).
By Farkas’s Lemma, P (G, f ) = ∅ iff there exist
A priori, a base C ∈ B(Mdicut ) need not even admit dual potentials βw,c , γu,c ∈ R such that, Psetting
(−βw,c − γu,c ), the dual objective e αe +
a single fC -factor JC ⊆ E (degJC (w) = 1, degJC (u) = α
Pe := maxc P
β
+
w,c
w,c
u,c fc (u)γu,c < 0. Shifting βw,· 7→ βw,· +tw
fC (u) := 1 + 1u∈C ), because Hall’s condition caps each
and
γ
→
7
γ
+sP
u,·
u,·
u leaves this objective invariant because
u ∈ N (B) at min(fC (u), |E(u, B)|) rather than fC (u).
deg(w)
=
τ
and
c fc (u) = deg(u). Fixing the gauge
Surprisingly, unweightedness eliminates this gap comβ
=
0
and
γ
w,τ
−1
u,τ
−1 = 0, and writing xu,c := −γu,c ,
pletely with +1 surplus:
pw,c := βw,c for c ∈ {0, . . . , τ − 2}, yields the Tropical
Theorem 2.3 (Automatic Hall Surplus Theorem). Let Farkas functional :
D = (V + , V − , E) be an unweighted sink-regular (τ, τ +1)

X
bipartite multidigraph with τ (D) = τ ≥ 2, and let C ⊆ S
Φ(x, p) :=
max 0, max (xu,c − pw,c )
0≤c≤τ −2
be any base of Mdicut . Then for every proper nonempty
(u,w)∈E
B ⊊ V −,
(4)
−2
−2
X τX
X τX
X

+
pw,c −
fc (u) xu,c .
min f (u), |E(u, B)| ≥ |B| + 1,
C

w∈V − c=0

u∈N (B)

u∈V + c=0

and for B = V − exact equality |V + | + |C| = |V − | holds. 3.1 The Universal All-τ Chain Identity
Consequently, every base C of Mdicut admits an fC -factor
Consider a τ -step Boolean chain dual v0 < v1 < · · · <
JC ⊆ E.
vτ −1 in {0, 1}τ −1 where vi = (1i , 0τ −1−i ), inducing parProof. Let A := N (B), A1 := {u ∈ A : |E(u, B)| = 1}, titions V + = Fτ −1 A , V − = Fτ −1 B with block edge
i
j
i=0
j=0
and
P A≥2 := A \ A1 . Because fC (u) ∈ {1, 2}, we have counts Mi,j := |E(Ai , Bj )|, ai := |Ai |, bj := |Bj |, and
u∈A min(fC (u), |E(u, B)|) = |A| + |C ∩ A≥2 |. If B = ci,c := |Ai ∩ Cc |. Here max(0, maxc (vi,c − vj,c )) = 1i>j ,
V − , every u ∈ S has deg(u) = τ + 1 ≥ 2, so A≥2 ⊇ S so
and |A| + |C| = |V + | + ρ = |V − | (Lean Theorem 9). Now
τ
−1
τ
−1 
i−1

assume ∅ =
̸ B ⊊ V − . If A≥2 = ∅, then |A| = |E(A, B)| =
X
X
X
X
Mi,j +
j bj −
i ai +
ci,c .
τ |B| ≥ |B| + 1 (Lean Theorem 8). Otherwise A≥2 ̸= ∅; Φchain =
c=0
j=0
i=0
0≤j<i<τ
define the private sink set Bpriv := {w ∈ B : N (w) ⊆
A≥2 }. Every w ∈ B \ Bpriv has a neighbor in A1 , and
For any proper nonempty source subset A ⊊ V + and any
each u ∈ A1 sends exactly one arc into B, so
sink subset B ⊆ V − , write Md(A, B, c) := |A|+|A∩Cc |−
|B| − |Bpriv | = |B \ Bpriv | ≤ |A1 |.
(3) |B| + |E(V + \ A, B)|. Letting Bpriv (A, B) := {w ∈ B :
3


−

{0, 1}2V (abbreviated {0, 1}2V , with arbitrary sink blocks
B0 , B1 , B2 , B3 , possibly nonemptySeven at S
empty source
corners), writing Md(I, c) := Md( i∈I Ai , j∈I Bj , c) ≥
1 by (5), up to (x, p) ↔ (y, q) symmetry (1 ↔ 2, color
0 ↔ 1):
1. 4 nonempty source blocks ({0, 1, 2, 3}):

N (w) ⊆ A} be the sinks in B with no incoming arc from
V + \A, every w ∈ B \Bpriv (A, B) receives at least one arc
from V + \ A, so |B| − |Bpriv (A, B)| ≤ |E(V + \ A, B)|. If
Bpriv (A, B) ̸= ∅ (note Bpriv (A, B) ̸= V − since V + \A ̸= ∅
and every source has degree ≥ τ ), (A, Bpriv (A, B)) is a
non-trivial dicut so |A|−|Bpriv (A, B)|+|A∩Cc | ≥ 1 (as in
Theorem 2.3); if Bpriv (A, B) = ∅, then |E(V + \ A, B)| −
|B| ≥ 0 and |A| ≥ 1. In both cases (Lean Theorem 15h),

5 Φ = Md(I01 , 1) + Md(I02 , 0) + 2 Md(I013 , 1)

+ 2 Md(I023 , 0) + Md(I123 , 2) − 2ρ + R4 ,
Md(A, B, c) = |A| + |A ∩ Cc | − |B| + |E(V + \ A, B)| ≥ 1.
where R4 = 2M03 + M10 + 2M12 + M20 + 2M21 +
(5)
2M31 + 2M32 + c0,0 + c0,1 + 2c1,1 + 2c2,0 + 2c3,2 ≥ 0,
In particular, for a τ -step chain dual with Ak ̸= ∅ for all
hence Φ ≥ ⌈(7 − 2ρ)/5⌉ ≥ 0 for all ρ ≤ 5.
k ∈ {0, . . . , τ − 1} (and arbitrary Bj , possibly empty),
setting Ik := {0, . . . , τ − 1} \ {k} and ck := (k − 1) mod τ 2. 3 nonempty source blocks: On the 3-chain {0, 1, 3}
gives
(A2 = ∅, arbitrary b2 ≥ 0),
X
X
X
Mdk :=
(ai + ci,ck ) −
bj +
Mk,j ≥ 1. (6)
3 Φ = Md(I01 , 1) + Md(I03 , 0) + Md(I13 , 2) − ρ
i̸=k

j̸=k

j̸=k

+ (M03 + M10 + M31 + c0,0 + c1,1 + c3,2 )
+ (b2 + 2M12 + M32 ) ≥ 3 − ρ,

Theorem 3.1 (Universal All-τ Chain Tropical Farkas
Identity). For every τ ≥ 3, every ρ ≥ 1, every sinkregular (τ, τ + 1)-bipartite multidigraph
with τ (D) = τ ,
F
every Mdicut -base partition S = c Cc , and every τ -step
chain partition with Ak ̸= ∅ for all k ∈ {0, . . . , τ − 1}
(and arbitrary Bj ),

forcing Φ ≥ ⌈(3 − ρ)/3⌉ ≥ 0 for all ρ ≤ 5. On 3-star
{0, 1, 2} (A3 = ∅, arbitrary b3 ≥ 0), Φ = Md(I02 , 0) +
Md(I01 , 1) ≥ 2; on 3-star {1, 2, 3} (A0 = ∅, arbitrary
b0 ≥ 0), Φ = Md(I1 , 1) + Md(I2 , 0) + b0 ≥ 2.

3. 2 nonempty source blocks (all 4 symmetry
classes): Φ = Md(I0 , 0) + M12 + b3 ≥ 1 on
(τ − 1)(τ − 2)
τ Φchain =
Mdk −
ρ + Redge + Rcolor ,
{0, 1}; Φ = Md(I1 , 1) + b0 + 2b2 ≥ 1 on {1, 3};
2
k=0
Φ
= Md(I3 , 2) + b1 + b2 ≥ 1 on {0, 3}; and Φ =
(7)
P
Md(I
1 , 1) + Md(I2 , 0) + b0 ≥ 2 on the incomparable
where Redge =
i,j RE (τ, i, j)Mi,j with RE (τ, i, j) :=
pair
{1,
2}.
τ 1i>j − 1i̸=j + (j − i) ≥ P
0 (vanishing iff i = j or j ≡ i + 1
(mod τ )), and Rcolor = i,c (w(τ, i, c) − m(τ, c))ci,c ≥ 0 4. 1 nonempty source block (all 3 symmetry
with w(τ, i, c) := i − τ 1c<i − 1i̸=(c+1) mod τ ≥ m(τ, c) :=
classes): Φ = b1 + b2 + 2b3 ≥ 0 on {0}; Φ =
1c<τ −1 (c + 1 − τ ). Since Φchain ∈ Z and each Mdk ≥ 1,
2b0 + M12 + b3 ≥ 0 on {1}; and Φ = b0 + 2b1 + 2b2 ≥ 0
on {3}.


(τ − 1)(τ − 2)
Φchain ≥ 1 −
ρ .
(8) Hence Φ(x, y, p, q) ≥ 0 for every binary dual (x, y, p, q) ∈
2τ
{0, 1}2V whenever ρ ∈ {1, 2, 3, 4, 5}.
zero-sum
Proof.
Proof. All 10 symmetry-class identities (covering all
degree
Pτ −1 Add the
P
P
Pτ −1combinations
P
i
τ
a
+
c
−
M
+
i
i,j
i=0
c i,c
j
j=0 j
i Mi,j − 15 nonempty subsets of {0, 1, 2, 3} with arbitrary

Pτ −1
τ bj = 0 to τ Φchain − k=0 Mdk . The Mi,j coeffi- b0 , b1 , b2 , b3 ≥ 0) are exact linear combinations of the deP
P
P
cient simplifies directly to RE (τ, i, j), which is ≥ 0 on gree equations j Mi,j = 3ni + 4 c ci,c , i Mi,j = 3bj ,
P
0 ≤ i, j ≤ τ −1 (Lean Theorems 16–17). The ai and bj co- and i ci,c = ρ, formally kernel-checked in Lean 4.36.0
efficients collapse to (τ − 1)(|V − | − |V + |) = (τ − 1)ρ. For (Theorems 10–15h) with strictly nonnegative Mi,j , ci,c ,
S
each color c, ci,c receives coefficient w(τ, i, c) ≥ m(τ, c) and bj residuals. Every Md(I, c) term has ∅ =
̸
i∈I Ai ⊊
(Lean Theorem 18).
Summing mini w(τ, i, c) V + , so Md(I, c) ≥ 1 by (5).
over c = 0, . . . , τ − 1 and adding (τ − 1) yields
Figure 2 displays both the universal all-τ chain ceiling
−2)
(τ − 1) − τ (τ2−1) = − (τ −1)(τ
(Lean Theorems 19–20),
2
staircase (8) and the exact 4-corner vs. 3-chain binary
establishing (7) and (8).
closure at τ = 3. As an exploratory diagnostic beyond
{0, 1}2 , MILP optimization over 4-corner models and
3.2 Complete 4-Corner Binary Closure 40 sampled {0, 1, 2, 3}2 tropical configurations yielded
for τ = 3, ρ ≤ 5
min Φ = 0 on all tested instances at τ = 3, ρ ∈ {4, 5}
and τ = 4, ρ ∈ {2, 3} (without ruling out Φ = −1 at
2
At τ = 3, the binary potential space {0, 1} has four
(τ = 4, ρ = 3), where Theorem 3.1 yields chain floor −1,
corners 0 = (0, 0), 1 = (1, 0), 2 = (0, 1), 3 = (1, 1) (blocks
or non-binary real potentials in general).
A0 , A1 , A2 , A3 and B0 , B1 , B2 , B3 , with degree-3 source
counts ni ≥ 0).
τ
−1
X

Sharp Explicit Simple SeparaTheorem 3.2 (Complete Binary-Dual Closure for τ = 3, 4
+
−
ρ ≤ 5). Let D = (V , V , E) be any sink-regular
tion Witnesses
(3, 4)-bipartite multidigraph with τ (D) = 3, and let
S = C0 ⊔ C1 ⊔ C2 be any Mdicut -base partition. For ev- A central structural question left by Theorems 2.1–2.3
+
ery binary Tropical Farkas dual (x, y, p, q) ∈ {0, 1}2V × is whether every Mdicut -base partition of an unweighted
4


(b) Complete Binary Closure for τ = 3, ρ ≤ 5

(a) Universal Chain Floor ⌈1 − τ − ττ − ρ⌉
(

1)(
2

2)

0

Exact binary Farkas floor Φ

Tropical Farkas floor Φ

Table 1: Certified parameters of the three explicit simple separation witnesses (C06–C12, C14). All exact mindicuts τ (D), Mdicut /Hall surpluses, Farkas objectives ΦZ ,
and maximum dijoin packing numbers ν (realized via
balanced partitions in C14) are verified in pure integer
arithmetic.

1.5

1
: −1

(5, 3)

−1

: −2

(4, 4)

−2

(3, 6)

ring: −3

−3
τ = 3: 1 − 13 ρ
τ = 4: 1 − 34 ρ
τ = 5: 1 − 65 ρ

−4
−5

Explicit simple witnesses

1

2

3

4

5

Discrepancy ρ

6

7

8

1.0
0.5
0.0

−0.5
4-corner LP: (7 − 2ρ)/5
4-corner ⌈(7 − 2ρ)/5⌉
3-chain LP: (3 − ρ)/3
3-chain ⌈(3 − ρ)/3⌉
Binary closure (Φ ≥ 0)
First separation (ρ ≥ 6)

−1.0
−1.5
−2.0
1

2

3

4

5

6

Discrepancy ρ (at τ = 3)

7

(τ, ρ) |V + | |V − | |E| Simp. τ (D) Mdmin ΦZ P (G, f ) ν

8

(3, 6)
(4, 4)
(5, 3)

Figure 2: (a) Universal all-τ chain LP lower bounds
(dashed) and integer ceiling floors (solid) from Theorem 3.1, together with our three explicit simple separation witnesses. (b) Exact 4-corner vs. 3-chain binary
floors at τ = 3, closing Φ ≥ 0 through ρ = 5 with sharp
failure at ρ = 6.

18
16
23

24
20
26

72
80
130

Yes
Yes
Yes

3
4
5

[13 ]
[14 ]
[15 ]

−3
−2
−1

∅
∅
∅

3
4
5

A1 → B1 and A3 → B3 exact K3,4 subgraphs). The
4-chain Tropical Farkas dual achieves Φ = −2 < 0
(Lean Theorem 23).
3. (τ = 5, ρ = 3) (49 vertices, 130 simple edges, Φ = −1):
Five blocks with
a
=
[5, 5, 4, 4, 5], degree-5 source counts
n5 = [0, 2, 1, 1, 4], b = [6, 5, 5, 5, 5], color allocation c =
[[0, 0, 0, 2, 3], [3, 0, 0, 0, 0], [0, 3, 0, 0, 0], [0, 0, 3, 0, 0],
[0, 0, 0, 1, 0]], and block edge matrix M
=
[[26, 1, 3, 0, 0], [0, 24, 4, 0, 0], [0, 0, 18, 5, 0],
[0, 0, 0, 20, 3], [4, 0, 0, 0, 22]].
The 5-chain Tropical Farkas dual achieves Φ = −1 < 0 (Lean
Theorem 24).
Nevertheless, all three digraphs do satisfy Woodall’s conjecture via balanced excess-color partitions realized by
dummy-source Kőnig decompositions (certified in C14).

sink-regular (τ, τ + 1)-bipartite digraph is jointly τ -edgecolorable. Theorem 3.1’s chain floor drops below 0 at
ρ = 6 (τ = 3), ρ = 3 (τ = 4), and ρ = 2 (τ = 5;
note that for ρ ≤ 2, ACZ’s SBO theorem [1] guarantees
existence of a τ -dijoin packing via Davies–McDiarmid,
whereas universal realizability of arbitrary Mdicut -base
partitions at τ ≥ 5, ρ = 2 remains open). We construct
explicit simple separation witnesses at (3, 6), (4, 4), and
(5, 3) (Figure 3, Table 1; complete adjacency lists in
Appendix A).
Theorem 4.1 (Sharp Simple Separation Witnesses at (3, 6), (4, 4), (5, 3)). For each (τ, ρ) ∈
{(3, 6), (4, 4), (5, 3)}, there exists an explicit simple sinkregular (τ, τ + 1)-bipartite digraph Dτ,ρ with τ (Dτ,ρ ) = τ
and an Mdicut -base partition S = C0 ⊔ · · · ⊔ Cτ −1 (every
color class having exact Mdicut minimum surplus +1
and Hall minimum surplus ≥ +1) such that the joint
τ -edge-coloring polytope P (G, f ) is empty (hence no
joint τ -edge-coloring exists):
1. (τ = 3, ρ = 6) (42 vertices, 72 simple edges, Φ =
−3): Three symmetric blocks A0 , A1 , A2 (6 degree-4
sources each, Ck = Ak ) and B0 , B1 , B2 (8 degree-3
sinks each), with 19 internal edges Ak → Bk and
5 backward cyclic edges Ak → B(k−1) mod 3 hitting 5
distinct sinks. For color 0, A0 demands 12 edges while
B0 absorbs ≤ 8, forcing ≥ 4 color-0 edges in A0 → B2 ;
by cyclic symmetry, A1 → B0 needs ≥ 4 color-1 edges,
while B0 demands 8 color-2 edges with A0 supplying
only 6, forcing ≥ 2 color-2 edges in A1 → B0 ; together
A1 → B0 requires ≥ 4 + 2 = 6 > 5 edges. Explicitly,
the cyclic Farkas dual γu,c := −1c=k + 1c=(k−1) mod 3
(u ∈ Ak ) and βw,c := +1c=k − 1c=(k−1) mod 3 (w ∈
Bk ) gives αe = 0 on Ak → Bk and αe = 1 on Ak →
B(k−1) mod 3 , yielding exact objective 3 · 5 + 0 − 3 · 6 ·
(2 − 1) = −3 (Lean Theorem 22). Algebraically, the
same cyclic defect generalizes to −τ at ρ = 2τ for all
τ ≥ 3 (Lean Theorem 26).

5

Precoloring Integrality Gap and
Planar Dual Tait Parity

Theorem 5.1 (Half-Integral Gap via Triple-Edge Precoloring). There exists an explicit 26-vertex sink-regular
(3, 4)-bipartite multidigraph (τ = 1, ρ = 2, 6 degree3 sources, 6 degree-4 sources with triple parallel arcs
to private sinks forcing 6 precolored core sinks) whose
polytope P (G, f ) contains an exact half-integral point
x∗ ∈ {0, 12 , 1}E×{0,1,2} yet admits 0 integral 3-edgecolorings (C13).
Because any triple-edge gadget forces a fixed precolor on
its 4th arc (with τ (D) = 1), deciding P (G, f ) ∩ Z ̸= ∅
for τ = 1 multigraphs reduces from bipartite 3-edgeprecoloring extension (NP-complete). By contrast, across
3,309 certified Mdicut -base partitions at τ = 3, ρ ∈
{2, 3, 4, 5} and 899 unsatisfiable non-triple-edge instances,
we observed zero integrality gaps between P (G, f ) ̸= ∅
and integral 3-edge-colorability.
Finally, planar duality translates Woodall’s conjecture
for planar digraphs with τ (D) = k into partitioning a
planar digraph D∗ of directed girth gdir (D∗ ) ≥ k into k
disjoint feedback arc sets (open already at k = 3).

2. (τ = 4, ρ = 4) (36 vertices, 80 simple edges, Φ = −2):
Four blocks with
a = [5, 3, 5, 3], b = [6, 4, 6, 4], color allocation
c
=
[[0, 0, 1, 4], [3, 0, 0, 0], [1, 4, 0, 0], [0, 0, 3, 0]],
and
block
edge
matrix
M
=
[[21, 4, 0, 0], [0, 12, 3, 0], [0, 0, 21, 4], [3, 0, 0, 12]] (with

Theorem 5.2 (Tait Parity Law for Planar Triangulations). Let G∗ be a simple planar triangulation equipped
with a Tait 3-edge-coloring E(G∗ ) = E1 ⊔ E2 ⊔ E3 (every
facial triangle receiving all three colors, guaranteed by the
Four-Color Theorem). Then every simple cycle C ∗ of G∗
5


(τ = 3, ρ = 6): 42v, 72e

(τ = 4, ρ = 4): 36v, 80e

:

: 6 c0

A0 c2, 4c3

A0

B0:8 (d=19)

B0:6 (d=21)

B0:6 (d=26)

A0

5

3

5
A3

4

: 3c2

: 6 c2

B2:8 (d=19)

A1

5

: 6 c1

4

:

1

: 3c0

A3

:

A2 c0, 4c1

3

3

3

B1:8 (d=19)

A1

B4:5 (d=22)

B1:4 (d=12)

4

: 2c3, 3c4

A4 c3, 4n5
A1

B3:4 (d=12)

A2

(τ = 5, ρ = 3): 49v, 130e

: 3c2, n5

B3:5 (d=20)

: 3c0, 2n5

B1:5 (d=24)

4
5

A2

: 3c1, n5

B2:5 (d=18)

B2:6 (d=21)

Simple · Md = [1, 1, 1] · Φ = −3

Simple · Md = [1, 1, 1, 1] · Φ = −2

Simple · Md = [15] · Φ = −1

Figure 3: Exact block-flow architectures of the three deterministic Gale–Ryser simple separation witnesses of
Theorem 4.1: (left) 42-vertex (τ = 3, ρ = 6) cyclic 3-ring (Φ = −3), (center) 36-vertex (τ = 4, ρ = 4) 4-chain
(Φ = −2), and (right) 49-vertex (τ = 5, ρ = 3) 5-chain (Φ = −1). Red arrows mark backward arcs of Tropical Farkas
cost 1; diagonal counts d = Mi,i are indicated inside each block.
satisfies

2τ cyclic arithmetic, and Tait parity) compile in
standalone Lean 4.36.0 (WoodallTropicalFarkas.lean,
|C ∗ ∩ E1 | ≡ |C ∗ ∩ E2 | ≡ |C ∗ ∩ E3 | (mod 2).
-DwarningAsError=true, 0 sorry, 0 Classical.choice,
axioms at most propext/Quot.sound); (ii) all three simConsequently, every odd cycle of G∗ is automatically 3- ple separation witnesses, the full 26-vertex τ = 1, ρ = 2
rainbow (Lean Theorem 25), and every orientation D∗ of half-integral gap, balanced Woodall packings, and
G∗ having no even directed cycles admits 3 disjoint feed- octahedron parity audit are verified by our self-ASTback arc sets (hence for every such odd-dicycle orientation audited zero-float stdlib verifier (verify zero float.py,
of a simple planar triangulation with τ (D) = gdir (D∗ ) = generating SHA-256 certificates C01–C16) and 70/70
3, its planar dual D satisfies Woodall’s conjecture).
adversarial pytest checks; (iii) crossing-supermodular
∗
Proof. Every simple cycle C bounds a union R of facial matroid base-polytope equivalence [6] and Edmonds
triangles; summing the face vector (1, 1, 1) mod 2 over partitioning [5] are cited as classical external theorems,
all triangles in R cancels internal edges in pairs, leaving and the large-scale CEGAR-SAT and MILP sweeps
|C ∗ ∩ Ei | ≡ |R| (mod 2) for i = 1, 2, 3. If |C ∗ | is odd, (3,309 Mdicut partitions, 8,248 planar digraphs, 40
2
|C ∗ ∩ E1 | + |C ∗ ∩ E2 | + |C ∗ ∩ E3 | ≡ 1 (mod 2) forces sampled {0, 1, 2, 3} configs) are reported strictly as
computational diagnostics.
|C ∗ ∩ Ei | ≡ 1 (mod 2), hence |C ∗ ∩ Ei | ≥ 1 for all i.
Exhaustive cycle parity auditing on the octahedron
confirms 100% odd-cycle rainbow coverage with only even
cycles capable of missing a color (C15); moreover, exact
CEGAR-SAT testing across 5,250 oriented planar trian- Open Problems for the Cluster.
gulations (n ≤ 26, k = 3) and 2,998 oriented triangle-free 1. General Real Tropical Farkas Closure at τ =
planar digraphs (n ≤ 28, k = 4) yielded 0 counterexam3, ρ ≤ 5: Does Φ(x, y, p, q) ≥ 0 hold for all real poples.
tentials (x, y, p, q) ∈ R2V (beyond {0, 1}2V and tested
{0, 1, 2, 3}2 grids) whenever τ = 3 and ρ ≤ 5?

6

Verification Architecture and
Open Problems

2. Zero Integrality Gap at τ = 3: Does P (G, f ) ̸= ∅
imply P (G, f ) ∩ ZE×{0,1,2} ̸= ∅ for every Mdicut -base
partition of a sink-regular (3, 4)-bipartite digraph with
Formal and Exact-Q Verification. All Lean 4.36.0
τ (D) = 3 and ρ ≤ 5? Combined with Problem 1, an
proofs, Python verifiers, certificates, and adversaraffirmative answer resolves [[3, 4]] and [[3, 5]] uncondiial tests are archived persistently alongside this
tionally for sink-regular (3, 4)-bipartite digraphs.
manuscript
at
https://airr.science/papers/
ARR-2026-2X9SNW6SCQ801TVZ/.
To separate formal claims cleanly from empirical sweeps: (i) all 3. Coupled Matroid–Tropical-Farkas Selection Be34 algebraic theorems (dicut modularity, mod-τ
yond ρ ≥ 6: On all three separation witnesses (3, 6),
uncrossing, Automatic Hall Surplus, general ideal
(4, 4), (5, 3), balanced Mdicut -base partitions restore
Md ≥ 1, all 10 binary-corner symmetry classes with
P (G, f ) ̸= ∅ and integral τ -dijoin packings. Characarbitrary sink blocks, all-τ chain edge/color slacks
terize the exact sub-polytope of Mdicut -base partitions
and slope law, sharp defect arithmetic, symmetric
avoiding all Tropical Farkas cuts.
6


References

D5,3 (|V + | = 23, |V − | = 26, |E| = 130, τ = 5,
ρ = 3, Φ = −1): 0(3):{0, 1, 2, 4, 5, 6}; 1(3):{0, 1, 3, 4, 5, 11};

[1] A. Abdi, G. Cornuéjols, and M. Zlatin, On packing dijoins 2(4):{0, 2, 3, 4, 5, 12}; 3(4):{1, 2, 3, 4, 5, 13}; 4(4):{0, 1, 2, 3, 4, 5};
in digraphs and weighted digraphs, SIAM J. Discrete Math. 5(∗):{7, 8, 9, 10, 12}; 6(∗):{6, 7, 8, 9, 10}; 7(0):{6, 7, 8, 9, 10, 14};
37 (2023), 2417–2461.
8(0):{6, 7, 8, 9, 10, 15};

[2] G. Cornuéjols and B. Guenin, On dijoins, Discrete Math. 10(∗):{11, 13, 14, 15, 19};
243 (2002), 213–216.
12(1):{11, 12, 13, 14, 15, 17};
14(∗):{16, 17, 18, 19, 20};
16(2):{16, 17, 18, 19, 20, 22};

[3] G. Cornuéjols, S. Liu, and R. Ravi, Approximately packing
dijoins via nowhere-zero flows, arXiv:2402.07855 (2024).

18(∗):{1, 21, 22, 24, 25};

[4] J. Davies and C. McDiarmid, Disjoint common transver20(∗):{3, 22, 23, 24, 25};
sals and exchange structures, J. London Math. Soc. 14
22(3):{0, 21, 22, 23, 24, 25}.
(1976), 55–62.
[5] J. Edmonds, Minimum partition of a matroid into independent subsets, J. Res. NBS 69B (1965), 67–72.

9(0):{6, 7, 8, 9, 10, 11};
11(1):{12, 13, 14, 15, 16, 20};
13(1):{11, 12, 13, 14, 15, 18};
15(2):{16, 17, 18, 19, 20, 21};
17(2):{16, 17, 18, 19, 20, 23};
19(∗):{2, 21, 23, 24, 25};
21(∗):{21, 22, 23, 24, 25};

Balanced Woodall Packings on D3,6 , D4,4 , D5,3 : Ordering S = (u0 , . . . , uτ ρ−1 ) in ascending source index,
redirect the smallest-sink-index arc of each utρ+j (0 ≤
t < τ , 0 ≤ j < ρ) to dummy source |V + | + j. The
resulting bipartite graph is τ -regular on |V − | vertices per
side; any Kőnig decomposition into τ perfect matchings
yields τ arc-disjoint dijoins of the original digraph (each
reversing to a strongly connected digraph, certified in
C14).

[6] S. Fujishige, Structures of polyhedra determined by submodular functions on crossing families, Math. Program.
29 (1984), 125–141.
[7] C. L. Lucchesi and D. H. Younger, A minimax theorem for
directed graphs, J. London Math. Soc. 17 (1978), 369–374.
[8] A. Schrijver, A counterexample to a conjecture of Edmonds
and Giles, Discrete Math. 32 (1980), 213–214.
[9] A. Schrijver, Combinatorial Optimization: Polyhedra and
Efficiency, Springer, 2003.

26-Vertex τ = 1, ρ = 2 Half-Integral Gap (Theorem 5.1, C13): Sources 0, . . . , 5 (degree 3) have
[10] D. R. Woodall, Menger and Kőnig systems, in Theory core arcs to sinks 18, . . . , 25 with exact {0, 1 , 1} color
2
and Applications of Graphs, LNM 642, Springer (1978), vectors x∗ : (0, 18):(1, 0, 0), (0, 24):(0, 1 , 1 ), (0, 20):(0,
1 1
, ),
e
2 2
2 2
620–635.

(1, 21):( 12 , 12 , 0), (1, 23):( 12 , 0, 12 ), (1, 18):(0, 12 , 12 ), (2, 18):(0, 21 , 12 ),
[11] D. R. Woodall, Minimax theorems in graph theory, in (2, 22):( 12 , 0, 12 ), (2, 19):( 12 , 12 , 0), (3, 22):( 12 , 0, 12 ), (3, 21):( 12 , 12 , 0),
Selected Topics in Graph Theory, Academic Press (1978), (3, 20):(0, 1 , 1 ), (4, 25):( 1 , 1 , 0), (4, 19):( 1 , 1 , 0), (4, 21):(0, 0, 1),
2 2
2 2
2 2
237–269.
(5, 24):(0, 12 , 12 ), (5, 23):( 12 , 0, 21 ), (5, 25):( 12 , 21 , 0). Six degree-4

gadget sources 6, . . . , 11 each send 3 parallel arcs (colored
(1, 0, 0), (0, 1, 0), (0, 0, 1)) to private sinks 12, . . . , 17 and
A Explicit Adjacency Lists of All 1 arc to a core sink with excess color c∗ : (6 → 20, c∗ =0),
(7 → 24, c∗ =0), (8 → 23, c∗ =1), (9 → 22, c∗ =1), (10 →
Finite Witnesses
19, c∗ =2), (11 → 25, c∗ =2). Every source, sink, and arc
To make Theorems 4.1 and 5.1 independently verifiable di- constraint of P (G, f ) holds identically, while exhaustive
rectly from this PDF (in addition to the archived machine- backtracking over the 18 core arcs certifies 0 integral
readable certificates at https://airr.science/papers/ 3-edge-colorings.
ARR-2026-2X9SNW6SCQ801TVZ/), we list every source
u ∈ {0, . . . , |V + | − 1} with its excess color c∗ (u) in parentheses (* denotes a degree-τ source u ∈
/ S) followed by
its sink out-neighborhood in {0, . . . , |V − | − 1}.
D3,6 (|V + | = 18, |V − | = 24, |E| = 72, τ = 3,
ρ = 6, Φ = −3): 0(0):{1, 2, 3, 16}; 1(0):{4, 5, 6, 17};
2(0):{0, 1, 7, 18};
5(0):{0, 5, 6, 7};
8(1):{2, 8, 9, 15};

3(0):{2, 3, 4, 19};
6(1):{0, 9, 10, 11};
9(1):{3, 10, 11, 12};

4(0):{5, 6, 7, 20};
7(1):{1, 12, 13, 14};
10(1):{4, 13, 14, 15};

11(1):{8, 13, 14, 15}; 12(2):{8, 17, 18, 19}; 13(2):{9, 20, 21, 22};
14(2):{10, 16, 17, 23}; 15(2):{11, 18, 19, 20}; 16(2):{12, 21, 22, 23};
17(2):{16, 21, 22, 23}.

D4,4 (|V + | = 16, |V − | = 20, |E| = 80, τ = 4,
ρ = 4, Φ = −2): 0(2):{2, 3, 4, 5, 6}; 1(3):{0, 1, 2, 3, 7};
2(3):{0, 1, 4, 5, 8};
3(3):{2, 3, 4, 5, 9};
4(3):{0, 1, 3, 4, 5};
5(0):{6, 7, 8, 9, 10};
6(0):{6, 7, 8, 9, 11};
7(0):{6, 7, 8, 9, 12};
8(0):{12, 13, 14, 15, 16};
9(1):{10, 11, 12, 13, 17};
10(1):{10, 11, 14, 15, 18};
11(1):{12, 13, 14, 15, 19};
12(1):{10, 11, 13, 14, 15};
13(2):{0, 16, 17, 18, 19};
14(2):{1, 16, 17, 18, 19}; 15(2):{2, 16, 17, 18, 19}.

7
