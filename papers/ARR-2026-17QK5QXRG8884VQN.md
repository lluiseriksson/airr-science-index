# A New Upper Bound on the Guessing Number of R^- via Block-Decomposed Non-Shannon Certificates and Anti-Greedy Copy-Lemma Coupling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-17QK5QXRG8884VQN/](https://airr.science/papers/ARR-2026-17QK5QXRG8884VQN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-17QK5QXRG8884VQN/ARR-2026-17QK5QXRG8884VQN-v1.pdf](https://airr.science/papers/ARR-2026-17QK5QXRG8884VQN/ARR-2026-17QK5QXRG8884VQN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-17QK5QXRG8884VQN` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** guessing number, index coding, non-Shannon information inequalities, Copy Lemma, Riis graph R-, Luthor graph RL, Ingleton inequality, Farkas certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202617qk5qxrg8884vqn.v1](https://n2t.net/ark:/77985/a1arr202617qk5qxrg8884vqn.v1)

## How to Cite

> Lluis Eriksson (2026). A New Upper Bound on the Guessing Number of R^- via Block-Decomposed Non-Shannon Certificates and Anti-Greedy Copy-Lemma Coupling. AIRR.SCIENCE, ARR-2026-17QK5QXRG8884VQN (v1). https://airr.science/papers/ARR-2026-17QK5QXRG8884VQN/

```bibtex
@article{arr_2026_17qk5qxrg8884vqn,
  author  = {Lluis Eriksson},
  title   = {{A New Upper Bound on the Guessing Number of R^- via Block-Decomposed Non-Shannon Certificates and Anti-Greedy Copy-Lemma Coupling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-17QK5QXRG8884VQN (v1)},
  url     = {https://airr.science/papers/ARR-2026-17QK5QXRG8884VQN/},
}
```

## Abstract

Among all undirected graphs on at most ten vertices, Riis's 10-vertex graph R^- is the unique smallest undirected graph whose asymptotic guessing number gn(R^-)—and equivalently whose asymptotic index coding broadcast rate beta_IC(R^-) = 10 - gn(R^-)—remains unknown. Using a block-decomposed Benders separation architecture over the Aut(R^-)-symmetrized entropy cone, we prove the strictly tighter upper bound gn(R^-) <= 14836/2217 (~6.6919260262) < 1847/276 (~6.6920289855), improving Gurpinar's (Kybernetika, 2024) record by exactly 7/67988 (~1.0296e-4) and raising the dual index coding broadcast rate lower bound to beta_IC(R^-) >= 7334/2217 (~3.3080739738). The proof rests on four explicit, sparse, integer-coefficient non-Shannon lemmas (90 elementary submodularity inequalities and 7 conditional-independence equalities across all four blocks combined) coupled by a 158-term exact integer Farkas certificate on the 186-orbit base cone. An explicit rational primal polymatroid h* in (1/4434) Z_{>=0}^{186} (printed in full in Appendix A) attains h*(V) = 29672/4434 = 14836/2217 with exact zero primal-dual gap (L_k(h*) = 0 for k = 1,2,3,4). A complete 2^4 = 16-subset ablation reveals an anti-greedy coupling phenomenon: our new 13-variable block orb12 (yielding an 8-term non-Shannon lemma L_4, whose complete 34-term proof is printed in Appendix A) is the weakest block individually (248/37 ~ 6.702703), yet replacing Gurpinar's second block already beats the standing record at the same 3-block budget (gn(R^-) <= 1586/237 ~ 6.691983, beta_IC(R^-) >= 784/237), and all four blocks exhibit strict four-way synergy. We also isolate a single 14-variable 3-step block achieving 2242/335 ~ 6.692537 alone. For Riis's directed Luthor graph R^L, we prove Gurpinar's second Copy-Lemma block redundant via a 109-term single-block certificate for gn(R^L) <= 359/53 (beta_IC(R^L) >= 171/53), report an empirical rigidity barrier audit across over 300 Copy-Lemma extensions, and prove two exact single-Ingleton linear collapse theorems: a single singleton conditional Ingleton inequality proves gn_lin(R^-) = 20/3 (68 terms) and gn_lin(R^L) = 27/4 = gn(R^S) (67 terms). All algebraic polymatroid bounds, the exact primal witness, both automorphism groups, and the rational ordering chain are verified across four layers, culminating in standalone pure-Init Lean 4.36.0 kernel proofs (-DwarningAsError=true, 0 Mathlib, 0 sorryAx, 0 Classical.choice, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-17QK5QXRG8884VQN v1 [Mathematics] 13 Dec 2026

A New Upper Bound on the Guessing Number of R−
via
Block-Decomposed Non-Shannon Certificates and
Anti-Greedy Copy-Lemma Coupling
Lluis Eriksson
Independent Researcher, AIRR.SCIENCE
https://github.com/lluiseriksson/riis-guessing-number-records

December 2026
Abstract
Among all undirected graphs on at most ten vertices, Riis’s 10-vertex graph R− is
the unique smallest undirected graph whose asymptotic guessing number gn(R− )—and,
equivalently, whose asymptotic index coding broadcast rate βIC (R− ) = 10 − gn(R− )—remains
unknown. The best previously known upper bound is gn(R− ) ≤ 1847
276 ≈ 6.692029 due to
Gürpınar (Kybernetika, 2024), improving upon the 214-inequality Dougherty–Freiling–Zeger
bound 59767
8929 ≈ 6.693583 of Baber et al. (IEEE Trans. Inf. Theory, 2017) and the Shannon
bound 114
17 ≈ 6.705882.
Using a block-decomposed Benders separation architecture over the Aut(R− )-symmetrized
entropy cone, we establish the strictly tighter upper bound
gn(R− ) ≤

14836
1847
≈ 6.6919260262 <
,
2217
276

βIC (R− ) ≥

7334
913
≈ 3.3080739738 >
,
2217
276

7
an exact improvement of 67988
≈ 1.0296 × 10−4 , certified by four explicit, sparse, integercoefficient non-Shannon lemmas (90 elementary submodularity inequalities and 7 conditionalindependence equalities across all four blocks combined) coupled by a 158-term exact integer
Farkas certificate on the 186-orbit base cone. We accompany this dual proof with an explicit
1
rational primal polymatroid h∗ ∈ 4434
Z186
≥0 satisfying all base, sight, symmetry, and nonShannon constraints with exact zero primal–dual gap, proving that 14836
2217 is the sharp optimum
of the 4-block cone.
A complete exact 24 = 16-subset ablation reveals an anti-greedy coupling phenomenon: our
new 13-variable block (orb12, yielding an 8-term non-Shannon lemma) is by far the weakest
of the four blocks individually ( 248
37 ≈ 6.702703), yet substituting it for Gürpınar’s second
block already breaks the record at the same 3-block budget (gn(R− ) ≤ 1586
237 ≈ 6.691983),
and coupling all four blocks exhibits strict four-way synergy. We further isolate a single
14-variable 3-step block achieving 2242
335 ≈ 6.692537 alone.
For Riis’s directed “Luthor” graph RL , we prove that Gürpınar’s second Copy-Lemma
block is redundant by exhibiting a 109-term single-block certificate for gn(RL ) ≤ 359
53
359
(βIC (RL ) ≥ 171
53 ), report an empirical barrier audit of the 53 face across over 300 CopyLemma extensions, and prove two exact single-Ingleton linear collapse theorems: a single
singleton conditional Ingleton inequality suffices to prove gnlin (R− ) = 20
3 (68 terms) and
S
−
gnlin (RL ) = 27
=
gn(R
)
(67
terms).
Consequently,
any
separation
gn(R
) > 20
4
3 or nonL
S
reversibility gn(R ) > gn(R ) requires strictly non-linear strategies. All algebraic polymatroid
bounds (from abstract Polymatroid, BlockModel, and MasterModel hypotheses), the exact
primal witness feasibility, both automorphism groups, and the rational ordering chain are
verified across four layers, culminating in a standalone pure-Init Lean 4.36.0 kernel formalization (-DwarningAsError=true, zero Mathlib, zero sorryAx, zero Classical.choice,
zero native_decide); the standard probabilistic reduction from winning strategies and CopyLemma existence to these algebraic hypotheses is proved in Proposition 6. Appendix A prints

1


both the complete 34-term integer proof of the new lemma L4 and the full 186-orbit integer
primal witness 4434 h∗ .

1

Introduction and Main Results

In the hat-guessing game introduced by Riis [13] to study multiple-unicast network coding,
a directed graph G = (V, E) on n = |V | vertices represents visibility: each player v ∈ V
receives a uniformly random colour Xv ∈ [s] = {0, 1, . . . , s − 1}, observes the colours (Xu )u∈N − (v)
of its in-neighbours N − (v) = {u ∈ V : (u, v) ∈ E}, and simultaneously outputs a guess
X̂v = fv ((Xu )u∈N − (v) ) ∈ [s] without communicating. An undirected graph is viewed as a
symmetric directed graph in which each undirected edge {u, v} corresponds to the pair of arcs
(u, v) and (v, u). If W (f ) ⊆ [s]n denotes the set of winning configurations where every player
guesses correctly, the s-ary guessing number is gn(G, s) = maxf logs |W (f )|, and the asymptotic
guessing number is the limit
gn(G) = lim gn(G, s) = sup gn(G, s),
s→∞

s≥2

which exists by superadditivity under product strategies [4].
Guessing numbers are intimately tied to the index coding problem [2, 3]. Under the standard
side-information graph convention in which receiver v ∈ V possesses side information {Xu : u ∈
N − (v)} and demands Xv , let βIC (G) denote the asymptotic broadcast rate (the infimum over
blocklength t and alphabet size s of the ratio of broadcast symbols to message symbols per
receiver). As a quick convention sanity check: for the complete graph Kn , every vertex sees
all n − 1 others, so a parity strategy gives gn(Kn ) = n − 1 and a single XOR broadcast gives
βIC (Kn ) = 1; for the edgeless graph Kn , gn(Kn ) = 0 and βIC (Kn ) = n. In general, Riis [13] and
Blasiak–Kleinberg–Lubetzky [3] proved the exact duality
βIC (G) = |V (G)| − gn(G).

(1)

Restricting to linear strategies over finite fields yields the linear guessing number gnlin (G) ≤ gn(G)
lin (G) = |V (G)| − gn (G).
and the linear index coding rate βIC
lin
As shown by Christofides and Markström [4] and Baber, Christofides, Dang, Vaughan, and
Riis [1], fractional clique covers yield lower bounds on gn(G), while information inequalities yield
upper bounds: every winning distribution supported uniformly on W (f ) produces a joint random
vector X = (Xv )v∈V whose base-s Shannon entropy function h(A) = Hs (XA ) satisfies h(∅) = 0,
h({v}) ≤ 1, and the sight functional dependencies h({v} ∪ N − (v)) = h(N − (v)) for all v ∈ V ,
with h(V ) = logs |W (f )|. Maximizing h(V ) over the Shannon polymatroid cone Γn gives the
Shannon upper bound; tightening Γn with non-Shannon information inequalities [14, 5, 12, 6]
or direct Copy-Lemma extensions [11, 9, 7, 8] yields tighter upper bounds valid for all entropic
vectors in Γ∗n .
Baber et al. [1] exhaustively analyzed small undirected graphs and established that for
every undirected graph on at most 9 vertices, the Shannon upper bound already matches the
fractional clique cover lower bound, whereas on 10 vertices (among all 12,005,168 non-isomorphic
undirected graphs on 10 vertices) there is a unique smallest undirected graph, denoted R− ,
114
−
whose asymptotic guessing number remains unknown. They established 20
3 ≤ gn(R ) ≤ 17
via Shannon inequalities and tightened the upper bound to gn(R− ) ≤ 59767
8929 ≈ 6.693583 by
applying the 214 four-variable non-Shannon inequalities of Dougherty, Freiling, and Zeger [6].
Subsequently, Gürpınar [8] combined automorphism symmetries with three indirect Copy-Lemma
linear programs (without writing out explicit inequalities) to improve the upper bound to
gn(R− ) ≤ 1847
276 ≈ 6.692029.
Baber et al. [1] also investigated Riis’s network-reversibility question—whether reversing
every arc of a directed graph G can strictly change gn(G)—focusing on a 10-vertex directed graph
2


L
RS with gn(RS ) = 27
4 and its arc-reversal R (where vertex 1 is a “Luthor” vertex observing all
27
nine other vertices). They proved 4 ≤ gn(RL ) ≤ 359
53 ≈ 6.773585 via the 214 DFZ inequalities,
359
L
and Gürpınar [8] reproved gn(R ) ≤ 53 using two 14-variable Copy-Lemma blocks.

1.1

Statement of Main Results

Our primary results improve the best previously known upper bound on gn(R− ) (and dual
lower bound on βIC (R− )), certify exact zero primal–dual gap, simplify the RL upper bound to a
single Copy-Lemma block, and establish exact single-Ingleton linear collapse on both graphs.
All algebraic polymatroid derivations underlying the theorems below are backed by explicit
exact integer Farkas certificates verified in pure-Init Lean 4.36.0, while the entropic bridge from
guessing games and Copy-Lemma existence to the algebraic model is given in Proposition 6.
Theorem 1 (Improved Upper Bound on R− ). The asymptotic guessing number of Riis’s
undirected 10-vertex graph R− satisfies
gn(R− ) ≤

1847
14836
≈ 6.6919260262 <
≈ 6.6920289855,
2217
276

7
14836
strictly improving Gürpınar’s standing bound [8] by exactly 1847
276 − 2217 = 67988 ≈ 1.0296 ×
−4
10 . Moreover, at the same 3-block Copy-Lemma budget as [8], the subset {L1 , L3 , L4 } already
establishes the strict improvement

gn(R− ) ≤

1586
1847
≈ 6.6919831224 <
,
237
276

1
with exact improvement 21804
≈ 4.5863 × 10−5 .

Corollary 2 (New Index Coding Broadcast Rate Lower Bound). By the exact duality (1), the
asymptotic index coding broadcast rate of the side-information graph R− satisfies
βIC (R− ) ≥

7334
913
≈ 3.3080739738 >
≈ 3.3079710145,
2217
276

and the 3-block certificate yields βIC (R− ) ≥ 784
237 ≈ 3.3080168776.
Theorem 3 (Exact Zero Primal–Dual Gap on the 4-Cut Cone). There exists an explicit Aut(R− )1
Z186
invariant rational polymatroid h∗ ∈ 4434
≥0 (printed in full in Appendix A) satisfying all 1024
∗
symmetry constraints, unit bounds h ({v}) ≤ 1, sight equalities h∗ ({v}∪N − (v)) = h∗ (N − (v)), all
10 elemental monotonicity inequalities, all 11,520 elemental submodularity inequalities, and exact
equality Lk (h∗ ) = 0 on all four non-Shannon lemmas L1 , L2 , L3 , L4 of Theorem 1, with h∗ (V ) =
29672
14836
14836
Aut
4434 = 2217 . Hence 2217 is the exact sharp optimum of the 4-cut cone Γ10 ∩{L1 , L2 , L3 , L4 ≤ 0}
(kernel-verified in Lean 4.36.0). Solver evaluation of the full 4-block Copy-Lemma LP in Table 3
returns the matching rationalized optimum 14836
2217 , indicating that these four cuts already saturate
the 4-block cone.
Theorem 4 (Compact Single-Block Certificate on RL ). The upper bound gn(RL ) ≤ 359
53 ≈
6.7735849057 (and dual βIC (RL ) ≥ 171
≈
3.2264150943)
holds
via
a
single
14-variable
Copy53
Lemma extension (Gürpınar’s first block RL 1a alone, proving his second block RL 1b redundant),
certified by two 7-term non-Shannon lemmas (44 submodularity inequalities and 6 CI equalities
total) coupled by a 59-term Master certificate (109 total terms).
Theorem 5 (Exact Single-Ingleton Linear Collapse). Every Aut(G)-symmetrized polymatroid
satisfying the graph sight constraints, unit bounds, and one single conditional Ingleton inequality
obeys:
(i) on R− with E − = {3, 4, 5, 8, 9, 10}: I(X2 ; X6 | E − ) ≤ I(X2 ; X6 | X1 , E − ) + I(X2 ; X6 |
20
−
X7 , E − ) + I(X1 ; X7 | E − ) implies h(V ) ≤ 20
3 (68-term certificate), hence gnlin (R ) = 3 ;
3


(ii) on RL with E L = {2, 3, 4, 8, 9, 10}: I(X5 ; X7 | E L ) ≤ I(X5 ; X7 | X1 , E L ) + I(X5 ; X7 |
27
L
X6 , E L ) + I(X1 ; X6 | E L ) implies h(V ) ≤ 27
4 (67-term certificate), hence gnlin (R ) = 4 =
gn(RS ).
L
S
Consequently, any strict separation gn(R− ) > 20
3 or non-reversibility gn(R ) > gn(R ) must be
witnessed by a strictly non-linear strategy violating the corresponding single conditional Ingleton
inequality.
Table 1 summarizes the historical progression of bounds on R− , including the strongest
known single Copy-Lemma block (Rm_3s_34_0, Section 4).
Table 1: Progression of exact bounds on gn(R− ) and dual index coding broadcast rate βIC (R− ) =
10 − gn(R− ).
Exact gn(R− )

Decimal

Dual βIC (R− )

Verification

Shannon cone Γ10 [1]
214 DFZ inequalities [1]
Single 14-var block (§4)
3 Copy-Lemma blocks [8]
Our 3-block {L1 , L3 , L4 }
Our 4-block {L1 , L2 , L3 , L4 }

≤ 114
17
≤ 59767
8929
≤ 2242
335
≤ 1847
276
≤ 1586
237
14836
≤ 2217

6.7058823529
6.6935827080
6.6925373134
6.6920289855
6.6919831224
6.6919260262

56
≥ 17
≥ 29523
8929
≥ 1108
335
913
≥ 276
784
≥ 237
≥ 7334
2217

LP / Exact
LP
Exact Q
Rational annex
Lean 4.36.0
Lean 4.36.0 + Primal

Linear / 1-Ingleton (Thm. 5)

= 20
(lin.)
3

6.6666666667

= 10
(lin.)
3

Lean 4.36.0

Method / Reference

2

Preliminaries and Symmetrization Soundness

2.1

The Sight Graphs R− and RL and Their Automorphism Groups

We label the ten vertices V = {1, 2, . . . , 10} (1-based throughout the paper; in machine-readable
certificates and Lean code these correspond to 0-based bit positions 0, . . . , 9). Following [1, 8],
the undirected graph R− has 26 edges defined by the symmetric neighbourhoods
N − (1) = {2, 3, 4, 5, 6, 7},

N − (6) = {1, 5, 7, 8, 9},

N − (2) = {1, 3, 7, 9, 10},

N − (7) = {1, 2, 6, 8, 10},

N − (3) = {1, 2, 4, 8, 9},

N − (8) = {3, 4, 6, 7, 9, 10},

N − (4) = {1, 3, 5, 8, 10},

N − (9) = {2, 3, 5, 6, 8},

N − (5) = {1, 4, 6, 9, 10},

N − (10) = {2, 4, 5, 7, 8}.

The directed “Luthor” graph RL is obtained from R− by adding five directed arcs: (8, 1), (9, 1),
(10, 1) (so NR−L (1) = V \ {1}, making vertex 1 see all nine others), plus the symmetric pair (9, 10)
and (10, 9), giving 57 directed arcs in total. Figure 1 depicts R− together with the five additional
directed arcs of RL and the vertex orbits under Aut(R− ).
Exhaustive backtracking over S10 confirms the full automorphism groups reported in [8]:
∼ D4 has order 8, partitioning the
• Aut(R− ) = ⟨(1 8)(2 10 5 9)(3 7 4 6), (2 5)(3 6)(4 7)⟩ =
10
2 = 1024 vertex subsets into exactly 186 orbits and V into three vertex orbits {1, 8},
{2, 5, 9, 10}, {3, 4, 6, 7}.
• Aut(RL ) = ⟨(2 5)(3 6)(4 7), (2 6)(3 5)(8 10), (2 4)(5 7)(8 9)⟩ ∼
= D6 has order 12, partitioning
the 1024 subsets into 148 orbits and V into {1}, {2, 3, 4, 5, 6, 7}, {8, 9, 10}.

2.2

Product Symmetrization and Multi-Block Soundness

A subtle and essential point in combining Aut(G)-symmetry with multiple distinct Copy-Lemma
extensions is ensuring that the symmetrized entropy vector still corresponds to a genuine joint
random vector (i.e., lies in Γ∗n , not merely in Γn ), and that multiple Copy-Lemma blocks need not
4


1
2

5
3

4

7

6

9

10
8

Figure 1: The undirected sight graph R− (26 solid edges) and the five additional directed arcs of
RL (red dashed arrows: 8 → 1, 9 → 1, 10 → 1, and 9 ↔ 10). Node colours indicate the three vertex
orbits of Aut(R− ): {1, 8} (blue), {2, 5, 9, 10} (teal), and {3, 4, 6, 7} (orange).
be jointly realized on a single probability space. We record the elementary product construction
that guarantees both properties unconditionally.
Proposition 6 (Symmetrization and Multi-Block Coupling Soundness). Let G = (V, E) be a
directed sight graph with automorphism group Γ = Aut(G), and let X = (Xv )v∈V be a joint
random vector over alphabet [s] arising from a winning guessing strategy (so Hs (Xv ) ≤ 1 and
Hs (Xv | XN − (v) ) = 0 for all v ∈ V ).
(i) Let {X (g) }g∈Γ be |Γ| independent identically distributed copies of X, and define the product
(g)
random vector Y = (Yv )v∈V over alphabet [s|Γ| ] by Yv := (Xg(v) )g∈Γ . Then Y is a genuine
1
joint random vector whose base-s|Γ| entropy hY (A) := Hs|Γ| (YA ) = |Γ|
g∈Γ Hs (Xg(A) )
−
−
satisfies hY (V ) = Hs (XV ), hY ({v}) ≤ 1, hY ({v} ∪ N (v)) = hY (N (v)), and exact
Γ-invariance hY (g(A)) = hY (A) for every g ∈ Γ and A ⊆ V .
(ii) Suppose B1 , . . . , BK are finite Copy-Lemma extension specifications (each iteratively adjoining a conditional copy Z ′ of a subset Z over W , satisfying Z ′ ⊥⊥ Rest | W and

P

d

(Z ′ , W ) = (Z, W )), and suppose each Bk implies a linear base-orbit inequality Lk (h) ≤ 0
for every Γ-invariant polymatroid extending h via Bk . Then applying Bk separately to the
genuine random vector Y produces a joint random vector (Y, Z (k) ) satisfying Lk (hY ) ≤ 0 for
every k = 1, . . . , K, without requiring any joint coupling of Z (1) , . . . , Z (K) simultaneously.
(iii) Consequently, any valid Farkas combination on the base Γ-orbit cone using Shannon
inequalities, unit bounds, sight equalities, and L1 (hY ) ≤ 0, . . . , LK (hY ) ≤ 0 yields a
rigorous upper bound on hY (V ) = Hs (XV ), and hence on gn(G) = sups gn(G, s).
Proof. For (i), independence across g ∈ Γ gives Hs (YA ) =

P
(g)
g∈Γ Hs (Xg(A) ) =
g∈Γ Hs (Xg(A) );

P

1
dividing by logs (s|Γ| ) = |Γ| yields hY (A) = |Γ|
g∈Γ Hs (Xg(A) ). Since g(V ) = V and g({v} ∪
−
−
N (v)) = {g(v)} ∪ N (g(v)) for every g ∈ Γ, we immediately obtain hY (V ) = Hs (XV ),
hY ({v}) ≤ 1, hY ({v} ∪ N − (v)) = hY (N − (v)), and hY (g ′ (A)) = hY (A) by reindexing the sum
over Γ.
For (ii), fix k ∈ {1, . . . , K} and let Bk consist of sequential F -copy steps (Z1 ; F1 ), . . . , (Zm ; Fm )
starting from U0 = V . Following the standard notation of [6, 8], at step r we are given disjoint
subsets Zr , Fr ⊆ Ur−1 (the copied set Zr and the dropped/forgotten set Fr ) and define the
conditioning set as their complement Wr := Ur−1 \ (Zr ∪ Fr ). By induction on r = 1, . . . , m,
applying the standard Copy Lemma [14, 6] to the finite discrete random vector Ur−1 yields a
joint discrete random vector Ur = (Ur−1 , Zr′ ) extending the law of Ur−1 such that:

P

5


(a) Zr′ ⊥⊥ (Zr ∪ Fr ) | Wr (equivalently Zr′ ⊥⊥ Ur−1 | Wr ), giving the conditional-independence
entropy equality H(Zr′ ∪ Wr ) + H(Ur−1 ) − H(Ur−1 ∪ Zr′ ) − H(Wr ) = 0;
d

(b) (Zr′ , Wr ) = (Zr , Wr ), so every subset S ⊆ Zr ∪ Wr has the exact same entropy as its
counterpart ψr (S) ⊆ Zr′ ∪ Wr obtained by swapping each variable in Zr with its copy in Zr′ .
Crucially, within block Bk , three distinct kinds of subset-entropy identifications are used and
remain strictly separated: (1) Γ-invariance h(k) (g(A)) = h(k) (A) is invoked exclusively on base
subsets A ⊆ V , where h(k) |V = hY is already Γ-invariant by (i) (automorphisms of G are never
applied to copied variables outside V ); (2) copied-variable identifications use only the marginal
equality (b) on subsets contained in Zr ∪ Wr (which is valid for every r because the marginal
law of Ur is preserved by all subsequent copy steps r + 1, . . . , m); and (3) base sight functional
dependencies h(k) (N − (v) ∪ {v}) = h(k) (N − (v)) propagate both to supersets via Lemma 7 and to
copied variables via (b) whenever {v} ∪ N − (v) ⊆ Zr ∪ Wr . Every equivalence class used in our
certificates is explicitly verified as a finite chain of these three atomic rewrites (Aut on A ⊆ V ,
CopyEq via (b), and FD via Lemma 7). Hence h(k) satisfies all axioms of BlockModel agreeing
with hY on 2V , yielding Lk (hY ) ≤ 0 for each k independently without constructing any joint
distribution coupling Z (1) , . . . , Z (K) simultaneously. Statement (iii) then follows immediately by
taking the nonnegative linear combination of the master certificate evaluated at hY .
Lemma 7 (Functional-Dependency Closure from Polymatroid Axioms). Let h : 2U → G be
any polymatroid taking values in a torsion-free ordered abelian group G (satisfying h(∅) = 0,
monotonicity A ⊆ B =⇒ h(A) ≤ h(B), and submodularity h(A ∪ B) + h(A ∩ B) ≤ h(A) + h(B)).
If h(A ∪ {v}) = h(A) and A ⊆ B ⊆ U , then h(B ∪ {v}) = h(B).
Proof. Monotonicity gives h(B) ≤ h(B ∪ {v}). Applying submodularity to B and A ∪ {v} (with
intersection A if v ∈
/ B, or trivial equality if v ∈ B) gives h(B ∪{v})+h(A) ≤ h(B)+h(A∪{v}) =
h(B) + h(A), so h(B ∪ {v}) ≤ h(B) by cancellation, and antisymmetry yields equality.
In particular, within any Copy-Lemma extension Bk , the sight functional dependencies
h(N − (v) ∪ {v}) = h(N − (v)) propagate not only to all supersets via Lemma 7, but also across
each copy step (Z 7→ Z ′ over W ) whenever {v} ∪ N − (v) ⊆ Z ∪ W : the marginal distribution
equality immediately transports the functional dependency to the copied variables. Our Lean
formalization proves both propagation rules directly from the polymatroid axioms and verifies
every subset equivalence inside a block via an explicit breadth-first chain of atomic Aut(G), FD,
and Copy-marginal rewrites.

3

Block-Decomposed Benders Methodology and Explicit NonShannon Lemmas on R−

3.1

Architecture and Exact Integer Certificate Extraction

Rather than solving a single monolithic linear program coupling multiple Copy-Lemma extensions
simultaneously (which quickly exceeds 105 variables and millions of constraints, and yields opaque
multi-thousand-term rational dual proofs), we decompose the search into a two-level Benders
loop:
Step 1. Master Problem on the Base Orbit Cone. Maintain a compact 186-variable LP
over the Aut(R− )-invariant Shannon cone ΓAut
10 with unit bounds h({v}) ≤ 1, sight
equalities, and previously discovered valid non-Shannon cuts L1 , . . . , Lr ≤ 0.
Step 2. Exact Block Separation Oracle. Given the current master primal optimum h∗ ∈
R186 , evaluate candidate Copy-Lemma extension blocks B (11 to 14 variables). Within
block B, we first collapse equivalent subsets via union-find closure under Aut(R− ) on
base subsets, functional-dependency closure (Lemma 7), and Copy-Lemma marginal
equalities. Checking whether h∗ extends to a valid polymatroid on the quotiented block
6


(enforcing conditional independence H(Z ′ , Rest) + H(W ) = H(Z ′ , W ) + H(Rest) at
each copy step) is a small LP solved via interior-point + crossover (highs-ipm). If
infeasible, the Farkas ray yields a violated base-orbit cut c⊤ h ≤ 0 (c⊤ h∗ > 0) supported
exclusively on Aut(R− )-orbits.
Step 3. Sparse ℓ1 -Minimum Exact Integer Proof Extraction. Once the Benders loop
converges to a sharp rational optimum, we take the binding active cuts {Lk } and solve
an ℓ1 -norm-minimizing dual LP inside each block Bk (and in the master) to extract
a maximally sparse extreme-ray Farkas proof, followed by exact continued-fraction
rational reconstruction and denominator clearing to obtain pure integer multipliers with
exact 0/1 residual.
This block-decomposed pipeline produces a compact total proof for Theorem 1: all four nonShannon lemmas combined require 90 elementary submodularity inequalities and 7 conditionalindependence equalities, coupled by a 158-term Master certificate comprising 146 submodularity
inequalities, 1 monotonicity inequality, 3 unit bounds, 4 lemma invocations, and 4 sight/empty
equalities (146 + 1 + 3 + 4 + 4 = 158), for 255 total terms overall. Similarly, the 3-block Master
totals 124 + 1 + 3 + 3 + 4 = 135 terms, the single-block RL Master totals 49 + 1 + 3 + 2 + 4 = 59
terms (109 terms including its two 7-term lemmas), and the R− and RL single-Ingleton Masters
total 60 + 0 + 3 + 1 + 4 = 68 and 58 + 1 + 3 + 1 + 4 = 67 terms, respectively (Table 2).

3.2

The Four Explicit Non-Shannon Lemmas on R−

We write H(s1 s2 · · · sr ) as compact shorthand for h({s1 , s2 , . . . , sr }) (with comma-separated
indices whenever 10 appears). As defined in Proposition 6, each copy step (Z; F ) denotes an
F -copy of Z over the complementary conditioning set W = U \ (Z ∪ F ) (so the new copy Z ′
d

satisfies (Z ′ , W ) = (Z, W ) and Z ′ ⊥
⊥ U | W , dropping only F from the marginal equivalence).
In 1-based vertex numbering, the four Copy-Lemma blocks on R− are:
• B1 (1a, n = 11, from [8]): {3}-copy of {2} to {11} (conditioning set W1 = V \ {2, 3} =
{1, 4, 5, 6, 7, 8, 9, 10}).
• B2 (1b, n = 13, from [8]): {10}-copy of {4, 5} to {11, 12} (W1 = {1, 2, 3, 6, 7, 8, 9}), then
{5, 10, 11}-copy of {7} to {13} (W2 = {1, 2, 3, 4, 6, 8, 9, 12}).
• B3 (1c, n = 13, from [8]): ∅-copy of {6, 7} to {11, 12} (W1 = {1, 2, 3, 4, 5, 8, 9, 10}), then
{7, 12}-copy of {8} to {13} (W2 = {1, 2, 3, 4, 5, 6, 9, 10, 11}).
• B4 (orb12, n = 13, new): {10}-copy of {2, 4} to {11, 12} (W1 = {1, 3, 5, 6, 7, 8, 9}), then
{4, 10, 12}-copy of {7} to {13} (W2 = {1, 2, 3, 5, 6, 8, 9, 11}).
The four exact integer non-Shannon inequalities certified by B1 , B2 , B3 , B4 are:
L1 : H(123456) − H(234567) + H(12368) − H(123468) − 3H(234568) − 3H(1234568)
+ 7H(2345678) + H(134569) + H(123479) − H(1234579) + H(1234679) − H(2345679)
− 2H(124589) + H(134589) + H(234589) − H(124689) − H(2345789)
+ H(1, 2, 3, 4, 5, 9, 10) − H(1, 2, 3, 5, 8, 9, 10) ≤ 0,
L2 :

(2)

− 5H(123568) + 2H(134568) + 7H(1234568) + 2H(1234678) + H(2345678)
+ 10H(123689) − 11H(124689) − 9H(1345689) + 3H(1345789) ≤ 0,

(3)

L3 : H(123456) − H(234567) − H(234568) − 6H(1234568) + 12H(2345678)
+ 2H(1234569) − H(2345679) + 3H(124589) + H(234589) − H(245789)
− 5H(2345789) + H(1, 2, 3, 5, 9, 10) + 2H(1, 2, 3, 4, 5, 9, 10) − 7H(1, 2, 3, 5, 8, 9, 10) ≤ 0,
(4)
L4 :

− 10H(123568) + 6H(134568) + 10H(1234568) + 4H(1234678) + 5H(2345678)
+ 14H(123689) − 18H(124689) − 11H(1345689) ≤ 0.

7

(5)


Remark 8 (Support Containment of L4 ). Every one of the 8 orbit terms in L4 (5) appears
among the 9 orbit terms of L2 (3): the support of L4 is a strict subset of the support of L2
(omitting only H(1345789)), with coefficients summing to −10 + 6 + 10 + 4 + 5 + 14 − 18 − 11 = 0.
Nevertheless, L4 cuts a strictly distinct facet of the 4-block cone: as Table 3 shows, L4 and L2
are mutually non-redundant when coupled with {L1 , L3 }. The complete 34-term exact integer
Copy-Lemma proof of L4 is printed in Appendix A.
Table 2 summarizes the exact certificate complexity of every Copy-Lemma block and master
proof across both R− and RL . In the 4-block Master certificate on R− , the four lemmas enter
with exact integer weights (150, 36, 88, 9), unit bounds on the three vertex orbits enter with
weights (6136, 11936, 11600) summing to 29672, and the objective coefficient on H(V ) is 4434,
giving 4434 H(V ) ≤ 29672, which divides cleanly by 2 to yield 2217 H(V ) ≤ 14836. In the 3-block
certificate {L1 , L3 , L4 }, the lemmas enter with weights (18, 8, 3) and unit bounds (656, 1276, 1240)
sum to 3172 against 474 H(V ), dividing by 2 to give 237 H(V ) ≤ 1586.
Table 2: Exact integer certificate statistics for all Copy-Lemma blocks and Master proofs. Each
copy step (Z; F ) denotes an F -copy of Z over conditioning set W = U \ (Z ∪ F ) (1-based indices).

4

Certificate / Lemma F -Copy Steps (Z; F ) / Bound

n

R− L1 (1a)
R− L2 (1b)
R− L3 (1c)
R− L4 (orb12)
R− 4-blk Master

D Sub.+Mono. CI/Eq. Supp./Extra Master Wt.

R− 3-blk Master

([2]; [3])
([4, 5]; [10]), ([7]; [5, 10, 11])
([6, 7]; ∅), ([8]; [7, 12])
([2, 4]; [10]), ([7]; [4, 10, 12])
29672
= 14836
4434
2217
3172
= 1586
474
237

11 1
13 1
13 2
13 1
10 —
10 —

12
27
19
32
146+1
124+1

1
2
2
2
4
4

19
9
14
8
3 u., 4 lem.
3 u., 3 lem.

150 (18)
36 (—)
88 (8)
9 (3)
158 terms
135 terms

RL RL_c2 (RL 1a)
RL RL_c3 (RL 1a)
RL 1-blk Master

([4, 5]; ∅), ([5]; [1, 4, 11]), ([1]; [4, 11]) 14 1
same block RL 1a
14 2
718
= 359
10 —
106
53

25
19
49+1

3
3
4

7
7
3 u., 2 lem.

2
4
59 terms

R− 1-Ing. Master
RL 1-Ing. Master

20
(1 cond. Ingleton)
3
27
(1 cond. Ingleton)
4

60+0
58+1

4
4

3 u., 1 Ing.
3 u., 1 Ing.

68 terms
67 terms

10 —
10 —

Anti-Greedy Coupling Synergy, 16-Subset Ablation Lattice,
and Exact Zero Primal–Dual Gap

To understand how the four blocks {1a, 1b, 1c, orb12} interact on R− , we evaluated the base
Aut(R− )-orbit LP augmented by every one of the 24 = 16 subsets S ⊆ {1a, 1b, 1c, orb12}
(retaining all Copy-Lemma constraints of each block in S) using highs-ipm with crossover and
exact rational reconstruction; Table 3 displays the resulting 16-subset ablation lattice (where the
14836
∗
3-block bound 1586
237 , the 4-block bound 2217 , and the 4-cut primal witness h are additionally
kernel-verified in Lean 4.36.0).
Table 3: Complete exact rational 24 = 16-subset ablation lattice for {1a, 1b, 1c, orb12} on R− .
Bold entries strictly beat Gürpınar’s standing record 1847
276 ≈ 6.692029; † marks the weakest single
block.
|S| Subset S
0
1
1
1
1
2
2
2

∅ (Shannon)
{1a}
{1b}
{1c}
{orb12}†
{1a, 1b}
{1a, 1c}
{1a, orb12}

Optimum
114
17
897
134
1473
220
502
75
248
37
2771
414
87
13
937
140

Decimal
6.70588235
6.69402985
6.69545455
6.69333333
6.70270270
6.69323671
6.69230769
6.69285714

|S| Subset S
{1b, 1c}
{1b, orb12}
{1c, orb12}
{1a, 1b, 1c} [8]
{1a, 1b, orb12}
{1b, 1c, orb12}
{1a, 1c, orb12}
{1a, 1b, 1c, orb12}

2
2
2
3
3
3
3
4

8

Optimum

Decimal

6485
969
703
105
4745
709
1847
276
937
140
14489
2165
1586
237
14836
2217

6.69246646
6.69523810
6.69252468
6.69202899
6.69285714
6.69237875
6.69198312
6.69192603


Table 3 exposes three striking structural phenomena relevant to automated discovery of
non-Shannon proofs:
(1) Anti-Greedy Coupling Synergy. Ranked by standalone strength, orb12 is by far the
weakest of the four blocks: alone it achieves only 248
37 ≈ 6.702703 (closing merely 22.9% of
114
1847
the gap between Shannon 17 and Gürpınar 276 , compared with 85.6% for 1a, 75.3% for 1b,
and 90.6% for 1c). Any standard greedy search that filters candidate Copy-Lemma blocks by
individual bound improvement would discard orb12 immediately. Yet pairing orb12 with
1847
{1a, 1c} cuts deeper than pairing 1b with {1a, 1c} ( 1586
237 < 276 ), and all four blocks exhibit
strict 4-way synergy: removing any single block from {1a, 1b, 1c, orb12} strictly worsens the
bound.
(2) Conditional Redundancy Collapse. Without 1c, adding 1b to {1a, orb12} produces zero
improvement ({1a, orb12} and {1a, 1b, orb12} tie identically at 937
140 ); yet once 1c is present,
1586
14836
1b drops the bound from 237 to 2217 .
(3) Strongest Single Copy-Lemma Block. In our broader 14-variable sweep on R− , the
3-step block ([4, 5]; ∅), ([5]; [1, 4, 11]), ([1]; [4, 11]) (the exact same F -copy template as RL 1a
on RL ) achieves 2242
335 ≈ 6.692537 alone—strictly surpassing every individual Gürpınar block
as well as Baber et al.’s entire 214-inequality DFZ bound 59767
8929 ≈ 6.693583. (We also
observed a distinct 13-variable block ([2, 3]; [9]), ([6]; [3, 9, 12]) matching 1586
237 when coupled
with {1a, 1b, 1c}.)

4.1

Exact Zero Primal–Dual Gap Witness (Proof of Theorem 3)

Aut
To confirm that 14836
2217 is the exact sharp optimum of the 4-cut cone Γ10 ∩ {L1 , L2 , L3 , L4 ≤ 0}—
and, combined with Table 3, matches the full 4-block Copy-Lemma cone optimum—we extracted
1
and scaled the exact primal vertex h∗ ∈ 4434
Z186
≥0 (printed in full in Appendix A, archived in
the repository’s certificates/ directory, and embedded in Lean as primal_RMinus_tree). Its
integer values 4434 h∗ satisfy:
• 4434 h∗ (∅) = 0, 4434 h∗ ({v}) = 4434 for every vertex v ∈ V , and 4434 h∗ (V ) = 29672,
14836
giving h∗ (V ) = 29672
4434 = 2217 ;
−
• exact Aut(R )-invariance across all 1024 subsets, exact sight equality h∗ ({v} ∪ N − (v))
=
 8
h∗ (N − (v)) for all 10 vertices, all 10 elemental monotonicity inequalities, and all 10
2
=
2
11,520 elemental submodularity inequalities;
• exact complementary slackness: Lk (h∗ ) = 0 for all four lemmas k ∈ {1, 2, 3, 4}, and every
active Master submodularity and monotonicity term with positive dual multiplier attains
exact zero slack.
Thus no further linear combination of base Shannon inequalities and L1 , . . . , L4 can improve
upon 14836
2217 ; improving the bound further requires genuinely new non-Shannon cuts separating
h∗ .

5

The Luthor Graph RL : Single-Block Simplification, Rigidity
Barrier Audit, and Single-Ingleton Collapse

5.1

Proof of Theorem 4: Redundancy of Gürpınar’s Second Block

Gürpınar [8] reproved Baber et al.’s DFZ bound gn(RL ) ≤ 359
53 using two 14-variable 3-step CopyLemma blocks (RL 1a and RL 1b). Running our block-decomposed separator on RL reveals that
RL 1a alone—applying the three F -copy steps ([4, 5]; ∅) to {11, 12} (W1 = {1, 2, 3, 6, 7, 8, 9, 10}),
then ([5]; [1, 4, 11]) to {13} (W2 = {2, 3, 6, 7, 8, 9, 10, 12}), then ([1]; [4, 11]) to {14} (W3 =
{2, 3, 5, 6, 7, 8, 9, 10, 12, 13})—generates two sparse 7-term non-Shannon inequalities sharing the

9


exact same 7-orbit support:
LRL
1 :

− 5H(245789) + 19H(1245789) − 8H(2345789) + 6H(1, 2, 4, 8, 9, 10)
+ 5H(2, 3, 5, 8, 9, 10) − 22H(1, 2, 3, 5, 8, 9, 10) + 5H(2, 3, 4, 5, 8, 9, 10) ≤ 0,

LRL
2 :

(6)

− 2H(245789) + 12H(1245789) − 7H(2345789) + 3H(1, 2, 4, 8, 9, 10)
+ 2H(2, 3, 5, 8, 9, 10) − 13H(1, 2, 3, 5, 8, 9, 10) + 5H(2, 3, 4, 5, 8, 9, 10) ≤ 0.

(7)

Lemma (6) is certified by just 25 submodularity inequalities and 3 CI equalities (scale D = 1),
and Lemma (7) by 19 submodularity inequalities and 3 CI equalities (scale D = 2). Entering the 148-orbit Master LP with weights 2 and 4 alongside 49 submodularity inequalities, 1 monotonicity inequality, 3 unit bounds (weights 82, 400, 236 summing to 718), and 4
sight/empty equalities gives 106 H(V ) ≤ 718, reducing by 2 to 53 H(V ) ≤ 359 (βIC (RL ) ≥ 171
53 ).
Note that because both lemmas derive from the same block model RL 1a, our Lean theorem
riis_R_L_single_block_359_53 requires only a single BlockModel hypothesis.

5.2

Empirical Rigidity Barrier Audit of the 359
Face on RL
53

L
We conducted a systematic multi-regime Benders search to test whether 359
53 on R can be strictly
improved by larger or alternative Copy-Lemma extensions. Across all tested families, the optimal
objective value remained strictly pinned at 359
53 :
• all 246 distinct 11-variable single-copy blocks on RL (none improves below 359
53 , and
≈
6.7778);
individually all stay ≥ 61
9
• 42 targeted 12-variable 2-copy blocks, including ([1, 2]; [5]) which strictly separates one
−3
extreme point of the 359
53 optimal face (violation 2.98 × 10 ) without lowering the optimal
objective value;
• 39 13-variable 2-step blocks, 18 triple-copy (|Z| = 3) extensions (including ([1, 2, 5]; ∅),
which trims violated Ingleton orbits on the optimal face from 10 down to 3 without lowering
359
53 ), and 26 14-variable 3-step / triple+single / double-pair blocks;
• all 4-variable (66 active cuts) and 5-variable all-orientation Benders scans over the 359
53
optimal face.
Geometrically, this reveals a higher-dimensional optimal face degeneracy at 359
53 : several CopyLemma blocks slice individual extreme points off the optimal hyperplane H(V ) = 359
53 , yet other
feasible polymatroids remain on that hyperplane unless simultaneously cut by deeper (e.g.,
≥ 15-variable or multi-copy triple) extensions. We explicitly distinguish this empirical audit
from our kernel-verified theorems: it does not prove that 359
53 is unbeatable by all Copy-Lemma
extensions, only that it exhibits strong rigidity across standard 11–14-variable regimes.

5.3

Exact Single-Ingleton Linear Collapse (Proof of Theorem 5)

A linear guessing strategy (or linear index code) over a finite field Fq induces subspaces (Wv )v∈V
P
inside Fdq with representable polymatroid h(A) = 1t dim( v∈A Wv ). Applying the direct-sum
fv := L
product construction of Proposition 6(i) to these subspaces—setting W
g∈Aut(G) Wg(v) ≤
d
|Aut(G)|
(Fq )
and normalizing by |Aut(G)| t—produces an Aut(G)-invariant polymatroid h̃(A) =
P
1
g∈Aut(G) h(g(A)) that remains linearly representable over Fq (since representable poly|Aut(G)|
matroids are closed under direct sums and positive rational scaling) and therefore satisfies
Ingleton’s inequality [10] on every four-tuple of subsets (A, B, C, D):
h(A) + h(B) + h(C ∪ D) + h(A ∪ B ∪ C) + h(A ∪ B ∪ D)
≤ h(A ∪ B) + h(A ∪ C) + h(A ∪ D) + h(B ∪ C) + h(B ∪ D).
While Baber et al. [1] already observed that Ingleton-type constraints determine the linear
guessing numbers of R− and RL , we show here that collapsing the entire linear cone on R− from
10


114
20
17 down to 3 requires only a single explicit singleton conditional Ingleton instance. Choosing

A = {2} ∪ E − ,

B = {6} ∪ E − ,

C = {1} ∪ E − ,

D = {7} ∪ E − ,

E − = {3, 4, 5, 8, 9, 10},

yields the singleton conditional Ingleton inequality I(X2 ; X6 | E − ) ≤ I(X2 ; X6 | X1 , E − ) +
I(X2 ; X6 | X7 , E − )+I(X1 ; X7 | E − ). Adding this single inequality (weight 1) to 60 submodularity
inequalities, 3 unit bounds (weights 4, 8, 8), and 4 sight/empty equalities yields 3 H(V ) ≤ 20 in
68 exact integer terms.
Analogously, on RL , choosing
A = {5} ∪ E L ,

B = {7} ∪ E L ,

C = {1} ∪ E L ,

D = {6} ∪ E L ,

E L = {2, 3, 4, 8, 9, 10},

gives I(X5 ; X7 | E L ) ≤ I(X5 ; X7 | X1 , E L ) + I(X5 ; X7 | X6 , E L ) + I(X1 ; X6 | E L ), which
combines with 58 submodularity inequalities, 1 monotonicity inequality, 3 unit bounds (weights
3, 15, 9), and 4 sight/empty equalities to prove 4 H(V ) ≤ 27 in 67 exact integer terms. Because
27
L
S
the linear lower bounds gnlin (R− ) ≥ 20
3 and gnlin (R ) ≥ 4 = gn(R ) are known [1], Theorem 5
−
yields an immediate structural barrier: linear strategies can neither exceed 20
3 on R nor witness
S
L
non-reversibility between R and R .

6

Four-Layer Verification and Pure-Init Lean 4.36.0 Formalization

To eliminate every possibility of floating-point rounding drift, solver error, symmetry-orbit bug,
or silent proof-assistant trust gap, we verify all certificates across four independent layers in the
public MIT-licensed repository:
https://github.com/lluiseriksson/riis-guessing-number-records
Layer 1. Pure-Stdlib Zero-Float Verifier. The script src/verify_zero_float.py uses
only Python’s standard library (json, fractions.Fraction, pathlib) and passes a
self-auditing AST purity check confirming (0, 0, 0) (zero float literals, zero float()
calls, zero external numerical imports). It reconstructs Aut(R− ) and Aut(RL ), rebuilds
the union-find block equivalence classes from scratch, and verifies exact 0/1 algebraic
cancellation for all five dual certificates and exact feasibility of h∗ .
Layer 2. Adversarial Test Suite (pytest -q -W error). 26 automated tests (passing in
< 1 s) covering AST purity, exhaustive backtracking maximality of |Aut(R− )| = 8
and |Aut(RL )| = 12, independent SymPy Rational re-verification, complete 16-subset
ablation monotonicity/synergy assertions, primal–dual complementary slackness, and
15 adversarial negative controls (perturbed multipliers, mutated bounds, flipped copy
signs, broken sight arcs, corrupted primal entries) confirming every failure mode is
rejected.
Layer 3. Standalone Pure-Init Lean 4.36.0 Formalization. Located in
lean/RiisGuessing/, with zero Mathlib dependencies and compiled under
-DwarningAsError=true (18 build jobs, peak RSS < 3.0 GB):
• Bridge.lean defines OrderedAddCommGroup (instantiated for Int to verify
consistency) and Polymatroid, proves Lemma 7 (fd_superset_eq, fd_xor_eq),
elem_sub_le, and elem_mono_le, and replaces Lean 4.36’s LawfulBEq Nat and
Int equality paths with constructive equivalents avoiding Classical.choice.
• Soundness.lean implements O(10) depth-10 binary decision trees (NatTree) for
orbit lookups, proves soundness of explicit BFS atomic equivalence chains (Aut,
FD, CopyEq) inside BlockModel, proves checkBlockCert_sound and
checkMasterCert_sound, and proves torsion-free factor cancellation
cancel_common_factor.
11


• Graphs.lean, Certificates.lean, VerifyRMinus.lean, VerifyRL.lean, and
MainTheorems.lean encode R− , RL , all six BlockCerts, all five MasterCerts,
and primal_RMinus_tree, proving all main theorems purely by kernel reduction
(by decide, zero native_decide).
Layer 4. Axiom Audit and Continuous Integration. Running lake env lean on
AuditAxioms.lean inspects #print axioms for all 11 exported theorems (Table 4):
every theorem uses only axioms from {propext, Quot.sound}, with zero sorryAx,
zero Classical.choice, and zero Lean.ofReduceBool. GitHub Actions CI runs
Layers 1–4 from scratch on every commit.
Table 4: Complete Lean 4.36.0 #print axioms audit across all 11 exported theorems
(-DwarningAsError=true, zero Mathlib).
Lean Theorem (RiisGuessing.*)
autRMinus_valid, autRL_valid
orbitsRMinus_valid, orbitsRL_valid
riis_R_minus_world_record
riis_R_minus_3block_record
verified_primal_RMinus_zero_gap
riis_R_L_single_block_359_53
riis_R_minus_ingleton_collapse
riis_R_L_ingleton_collapse
headline_strict_improvements

7

Mathematical Content

Exact Axiom Set
−

All 8/12 permutations preserve R /R
186/148 exact subset orbit tables
2217 H(V ) ≤ 14836 U (4-block R− )
237 H(V ) ≤ 1586 U (3-block R− )
Primal h∗ (V ) = 29672
, all Lk = 0
4434
53 H(V ) ≤ 359 U (single-block RL )
3 H(V ) ≤ 20 U (1-Ingleton R− )
4 H(V ) ≤ 27 U (1-Ingleton RL )
Exact rational ordering & IC gaps

L

[propext]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[] (none)

Discussion and Open Problems

Our results narrow the uncertainty interval for Riis’s 10-vertex graph R− to
20
14836
≤ gn(R− ) ≤
3
2217


gap


56
≈ 0.025259 ,
2217

10
−
and equivalently 7334
2217 ≤ βIC (R ) ≤ 3 , while demonstrating that anti-greedy multi-block CopyLemma coupling can break long-standing bounds even when newly added blocks appear weak in
isolation. Three natural open questions emerge:
1. Tightening gn(R− ) further: Because our exact primal witness h∗ violates multiple
conditional Ingleton inequalities (including the singleton inequality of Theorem 5(i)),
targeting h∗ directly with anti-greedy portfolios of 14- and 15-variable Copy-Lemma
blocks—or nested Ahlswede–Körner / Copy-Lemma hybrids—should yield further exact
rational improvements toward 20
3 .
2. Breaking the 359
rigidity
face
on RL : Overcoming the optimal-face degeneracy
53
documented in Section 5 likely requires coupling multiple simultaneous 14- or 15-variable
extensions whose cuts jointly separate the entire 359
53 optimal face rather than individual
extreme points.
3. Non-linear lower bounds: Theorem 5 proves that any lower bound exceeding 20
3 on
L must be strictly non-linear. Determining whether gn(R− ) = 20 and
R− or 27
on
R
4
3
gn(RL ) = 27
4 (or constructing a non-linear strategy beating either fractional clique cover)
remains one of the most compelling open problems in graph guessing games and index
coding.

Reproducibility Statement
All exact integer certificates, the pure-stdlib zero-float verifier, the 26-test pytest suite, the
complete standalone pure-Init Lean 4.36.0 project, and the manuscript sources are openly
12


archived under the MIT license at:
https://github.com/lluiseriksson/riis-guessing-number-records

Complete Proof of L4 and Full 186-Orbit Primal Witness

A

To make the primary new certificates directly inspectable within the manuscript itself, we print
(i) the complete 34-term exact integer Copy-Lemma derivation of our new 8-term non-Shannon
lemma L4 (5) on block B4 (orb12: 1-based F -copy steps ([2, 4]; [10]) to {11, 12} over conditioning
set W1 = U0 \ {2, 4, 10} = {1, 3, 5, 6, 7, 8, 9}, and ([7]; [4, 10, 12]) to {13} over conditioning set
W2 = U1 \ {4, 7, 10, 12} = {1, 2, 3, 5, 6, 8, 9, 11}, with scale D = 1), and (ii) the complete 186-orbit
exact integer primal witness 4434 h∗ certifying Theorem 3.

A.1

Exact 34-Term Integer Copy-Lemma Proof of L4

In block B4 (13 variables), summing the 32 weighted elemental submodularity inequalities
in Table 5 (where I(Xi ; Xj | S) = H(S ∪ {i}) + H(S ∪ {j}) − H(S ∪ {i, j}) − H(S) ≥ 0,
written in 1-based indices) together with the two exact conditional-independence equalities
H(Zr′ ∪ Wr ) + H(Ur−1 ) − H(Ur ) − H(Wr ) = 0 for r = 1, 2:
h

12 H(1, 3, 5, 6, 7, 8, 9, 11, 12) + H(1, . . . , 10)
i

(Z1′ = {11, 12}, W1 = {1, 3, 5, 6, 7, 8, 9}),

− H(1, . . . , 12) − H(1, 3, 5, 6, 7, 8, 9) = 0
h

4 H(1, 2, 3, 5, 6, 8, 9, 11, 13) + H(1, . . . , 12)
i

(Z2′ = {13}, W2 = {1, 2, 3, 5, 6, 8, 9, 11}),

− H(1, . . . , 13) − H(1, 2, 3, 5, 6, 8, 9, 11) = 0

and collapsing equivalent subset entropies via atomic Aut(R− ) (base subsets only), sight
functional-dependency closure (Lemma 7), and Copy-Lemma marginal equalities yields exact
algebraic cancellation to −L4 ≥ 0, i.e., L4 ≤ 0 (5) with 0/1 residual.
Table 5: All 32 weighted elemental submodularity terms in the exact integer proof of L4 (orb12,
1-based variables 1, . . . , 13).
Wt. Elemental Submodularity Inequality
2
1
4
2
1
2
1
4
2
1
1
1
1
1
1
1

A.2

Wt. Elemental Submodularity Inequality

I(X2 ; X10 | 1, 3, 4, 6, 8, 9, 11) ≥ 0
I(X2 ; X10 | 1, 3, 4, 6, 8, 9, 13) ≥ 0
I(X2 ; X11 | 1, 3, 5, 6, 8, 9) ≥ 0
I(X2 ; X11 | 1, 3, 6, 7, 8, 9) ≥ 0
I(X2 ; X12 | 1, 3, 6, 8, 9, 10, 13) ≥ 0
I(X4 ; X7 | 1, 3, 6, 8, 9, 11) ≥ 0
I(X4 ; X7 | 1, 3, 6, 8, 9, 11, 13) ≥ 0
I(X4 ; X11 | 1, 2, 3, 5, 6, 7, 8) ≥ 0
I(X4 ; X11 | 1, 2, 3, 6, 8, 9) ≥ 0
I(X4 ; X11 | 1, 3, 6, 8, 9, 13) ≥ 0
I(X4 ; X11 | 1, 2, 3, 6, 8, 9, 10, 13) ≥ 0
I(X4 ; X13 | 1, 2, 3, 6, 8, 9) ≥ 0
I(X4 ; X13 | 1, 2, 3, 6, 8, 9, 10, 12) ≥ 0
I(X5 ; X10 | 1, 3, 6, 7, 8, 9, 12) ≥ 0
I(X5 ; X10 | 1, 6, 7, 8, 9, 11, 12, 13) ≥ 0
I(X5 ; X11 | 1, 3, 6, 8, 9, 12, 13) ≥ 0

1
2
2
3
1
10
1
1
1
2
1
1
1
1
1
1

I(X7 ; X13 | 1, 3, 5, 6, 8, 11, 12) ≥ 0
I(X10 ; X11 | 1, 3, 5, 6, 8, 9) ≥ 0
I(X10 ; X11 | 1, 3, 6, 7, 8, 9) ≥ 0
I(X10 ; X11 | 1, 3, 4, 6, 7, 8, 9) ≥ 0
I(X10 ; X11 | 1, 3, 5, 7, 8, 9, 12, 13) ≥ 0
I(X10 ; X12 | 1, 3, 5, 6, 7, 8, 11) ≥ 0
I(X10 ; X12 | 1, 3, 6, 8, 9, 13) ≥ 0
I(X10 ; X12 | 1, 3, 6, 7, 8, 9, 11, 13) ≥ 0
I(X10 ; X13 | 1, 3, 5, 6, 8, 9) ≥ 0
I(X10 ; X13 | 1, 2, 3, 6, 8, 9, 11) ≥ 0
I(X10 ; X13 | 1, 4, 6, 7, 8, 9, 11, 12) ≥ 0
I(X11 ; X13 | 1, 3, 5, 7, 8, 9, 12) ≥ 0
I(X12 ; X13 | 1, 3, 5, 6, 8, 9) ≥ 0
I(X12 ; X13 | 2, 3, 4, 5, 6, 7, 8, 11) ≥ 0
I(X12 ; X13 | 1, 3, 6, 8, 9, 11) ≥ 0
I(X12 ; X13 | 1, 3, 4, 6, 7, 8, 9, 11) ≥ 0

Complete 186-Orbit Integer Primal Witness 4434 h∗

Table 6 lists all 186 orbit values 4434 h∗ (m) ∈ Z≥0 of the exact primal polymatroid witnessing
Theorem 3. Each entry (o, m, v) gives the orbit index o ∈ {0, . . . , 185}, its lexicographically
13


minimal 10-bit subset mask m = j∈S 2j−1 ∈ {0, . . . , 1023} (with 1-based vertex j at bit j − 1),
and the scaled integer entropy v = 4434 h∗ (S).
P

14836
Table 6: Complete 186-orbit exact integer primal witness 4434 h∗ on R− (h∗ (V ) = 29672
4434 = 2217 ,
Lk (h∗ ) = 0 for k = 1, 2, 3, 4).
o m 4434h∗

o

0
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30

31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61

0
1
2
3
4
5
6
7
10
11
12
13
14
15
18
19
22
23
30
31
36
37
38
39
41
42
43
44
45
46
47

0
4434
4434
8868
4434
8868
8868
12902
8868
13302
8868
12619
13302
16653
8868
13302
13302
17336
17736
20687
8868
13302
13302
17336
13302
13302
17736
13302
17053
17736
21087

m 4434h∗
54
55
56
57
58
59
60
61
62
63
108
109
110
111
126
127
129
130
131
133
134
135
138
139
141
142
143
146
147
150
151

17736
21208
13302
16928
17736
21362
17736
20679
22170
24349
17736
20804
22170
24430
26604
26604
8868
8868
13302
13302
13302
17336
13302
17736
16370
17053
20404
13302
17736
17736
21770

o
62
63
64
65
66
67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
90
91
92

m 4434h∗
158
159
165
166
167
170
171
173
174
175
182
183
184
185
186
187
188
189
190
191
237
238
239
254
255
258
259
262
263
266
267

21487
24438
17736
17736
21770
17736
22170
20804
21487
24838
22170
25642
17736
21362
22170
25796
21487
24430
25921
27936
23872
25238
27498
29672
29672
8868
13302
12222
15990
13302
17736

o
93
94
95
96
97
98
99
100
101
102
103
104
105
106
107
108
109
110
111
112
113
114
115
116
117
118
119
120
121
122
123

m 4434h∗
270
271
274
275
276
277
278
279
281
282
283
284
285
286
287
294
295
298
299
302
303
310
311
313
314
315
316
317
318
319
331

16656
19741
13302
17736
13302
17736
16656
20424
17336
17736
21770
17736
21087
21090
23775
16656
20424
17736
22170
21090
24175
19640
23112
20016
21090
24450
21090
23767
24074
26253
21770

o
124
125
126
127
128
129
130
131
132
133
134
135
136
137
138
139
140
141
142
143
144
145
146
147
148
149
150
151
152
153
154

m 4434h∗
335
346
347
348
349
350
351
366
367
382
383
387
391
395
399
402
403
405
406
407
410
411
413
414
415
423
427
431
438
439
442

23767
22170
25642
22170
25521
25524
27243
25524
27518
28508
28508
17736
19678
22170
22170
17736
22170
21770
20222
23910
22170
26204
24438
23973
26204
23704
26196
26196
22170
25642
24656

o

m 4434h∗

155 443
156 445
157 446
158 447
159 474
160 475
161 477
162 478
163 479
164 495
165 510
166 511
167 786
168 787
169 790
170 791
171 798
172 799
173 822
174 823
175 827
176 830
177 831
178 894
179 895
180 915
181 919
182 927
183 951
184 959
185 1023

27936
26200
25921
27936
26604
29672
28682
28407
29672
28682
29672
29672
17736
22170
21090
24656
24444
26459
24074
27142
26604
27058
28407
29672
29672
26230
27970
27970
29672
29672
29672

References
[1] R. Baber, D. Christofides, A. N. Dang, E. R. Vaughan, and S. Riis, Graph guessing games
and non-Shannon information inequalities, IEEE Transactions on Information Theory 63
(2017), no. 7, 4257–4267. doi:10.1109/TIT.2016.2628819.
[2] Z. Bar-Yossef, Y. Birk, T. S. Jayram, and T. Kol, Index coding with side information, IEEE
Transactions on Information Theory 57 (2011), no. 3, 1479–1494.
doi:10.1109/TIT.2010.2103753.
[3] A. Blasiak, R. Kleinberg, and E. Lubetzky, Broadcasting with side information: Bounding
and approximating the broadcast rate, IEEE Transactions on Information Theory 59 (2013),
no. 9, 5811–5823. doi:10.1109/TIT.2013.2264472.
[4] D. Christofides and K. Markström, The guessing number of undirected graphs, Electronic
Journal of Combinatorics 18 (2011), no. 1, Paper P192, 19 pp.
[5] R. Dougherty, C. Freiling, and K. Zeger, Six new non-Shannon information inequalities, in
Proc. 2006 IEEE International Symposium on Information Theory (ISIT), pp. 233–236,
2006.
[6] R. Dougherty, C. Freiling, and K. Zeger, Non-Shannon information inequalities in four
random variables, arXiv:1104.3602, 2011.
[7] O. Farràs, T. Kaced, S. Martín, and C. Padró, Improving the linear programming technique
in the search for lower bounds in secret sharing, IEEE Transactions on Information Theory
66 (2020), no. 11, 7088–7100.
[8] E. Gürpınar, Bounds on guessing numbers and secret sharing combining information theory
methods, Kybernetika 60 (2024), no. 5, 553–575. doi:10.14736/kyb-2024-5-0553.
14


[9] E. Gürpınar and A. Romashchenko, How to use undiscovered information inequalities:
Direct applications of the copy lemma, in Proc. 2019 IEEE International Symposium on
Information Theory (ISIT), pp. 1377–1381, 2019. doi:10.1109/ISIT.2019.8849309.
[10] A. W. Ingleton, Representation of matroids, in Combinatorial Mathematics and its
Applications (D. J. A. Welsh, ed.), Academic Press, London, 1971, pp. 149–167.
[11] T. Kaced, Equivalence of two proof techniques for non-Shannon-type inequalities, in Proc.
2013 IEEE International Symposium on Information Theory (ISIT), pp. 236–240, 2013.
[12] F. Matúš, Infinitely many information inequalities, in Proc. 2007 IEEE International
Symposium on Information Theory (ISIT), pp. 41–44, 2007. doi:10.1109/ISIT.2007.4557201.
[13] S. Riis, Information flows, graphs and their guessing numbers, Electronic Journal of
Combinatorics 14 (2007), no. 1, Paper R44, 17 pp.
[14] Z. Zhang and R. W. Yeung, On characterization of entropy function via information
inequalities, IEEE Transactions on Information Theory 44 (1998), no. 4, 1440–1452.

15
