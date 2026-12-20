# Computer-Free Proof and Lean 4 Formalization of the Erdos-Lovasz-Tihany Conjecture for (4, 5) with alpha(G) <= 3, All (s, t) with alpha(G) <= 2, and (K5, I4)-Free Chromatic Rigidity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2A2RYH4SE79NV8FX/](https://airr.science/papers/ARR-2026-2A2RYH4SE79NV8FX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2A2RYH4SE79NV8FX/ARR-2026-2A2RYH4SE79NV8FX-v1.pdf](https://airr.science/papers/ARR-2026-2A2RYH4SE79NV8FX/ARR-2026-2A2RYH4SE79NV8FX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2A2RYH4SE79NV8FX` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Mathematics
- **Keywords:** Erdos-Lovasz-Tihany conjecture, Erdos Problem 628, graph coloring, K5-free graphs, independence number, Gallai theorem, chromatic rigidity, cone rigidity, Ramsey numbers, circulant graphs, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.12/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262a2ryh4se79nv8fx.v1](https://n2t.net/ark:/77985/a1arr20262a2ryh4se79nv8fx.v1)

## How to Cite

> Lluis Eriksson (2026). Computer-Free Proof and Lean 4 Formalization of the Erdos-Lovasz-Tihany Conjecture for (4, 5) with alpha(G) <= 3, All (s, t) with alpha(G) <= 2, and (K5, I4)-Free Chromatic Rigidity. AIRR.SCIENCE, ARR-2026-2A2RYH4SE79NV8FX (v1). https://airr.science/papers/ARR-2026-2A2RYH4SE79NV8FX/

```bibtex
@article{arr_2026_2a2ryh4se79nv8fx,
  author  = {Lluis Eriksson},
  title   = {{Computer-Free Proof and Lean 4 Formalization of the Erdos-Lovasz-Tihany Conjecture for (4, 5) with alpha(G) <= 3, All (s, t) with alpha(G) <= 2, and (K5, I4)-Free Chromatic Rigidity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2A2RYH4SE79NV8FX (v1)},
  url     = {https://airr.science/papers/ARR-2026-2A2RYH4SE79NV8FX/},
}
```

## Abstract

We establish four new advances on the Erdos-Lovasz-Tihany Conjecture (1968; Erdos Problem #628), all proved by elementary, completely computer-free arguments and formally verified end-to-end in Lean 4.31.0 with Mathlib v4.31.0 without sorry, native_decide, or non-standard axioms (23 audited declarations across 21 modules totaling 18,349 lines, including 6 new modules of 3,499 lines). First, we give a short, matching-free proof and first Lean 4 formalization of the full alpha(G) <= 2 theorem of Balogh, Kostochka, Prince, and Stiebitz (2009) for all integers s, t >= 2, replacing matching theory with a non-neighborhood clique dichotomy at the critical order |V| = 2k - 1. Second, we build a computer-free chromatic rigidity hierarchy for (K5, I4)-free graphs up to order 19: chi(G) <= 5 for |V| <= 9 (sharp via C5 + C5), exact uniqueness G = C5 + C5 at |V| <= 10 with chi >= 6, chi(G) <= 6 for |V| <= 12 (sharp via R13 = complement of C13(1, 5)), 13-vertex rigidity (|V| = 13 and chi >= 7 force alpha(G) <= 2 and 8-regularity), a double-counting 10-vertex subgraph obstruction (20 <= 12), and chromatic ceilings chi(G) <= 7 for |V| <= 16 and chi(G) <= 8 for |V| <= 19. Third, we prove the Erdos-Lovasz-Tihany Conjecture unconditionally for (4, 5) (as well as self-contained proofs of (3, 3) and (3, 4)) for all finite graphs with alpha(G) <= 3, together with a universal large-order (4, t) theorem for all t >= 4 and |V| >= 3t + 2. Fourth, we prove a 14-vertex cone rigidity lemma for (K6, I4)-free 8-chromatic graphs (G = K1 + B13 with alpha(B13) <= 2), which resolves (4, 6) for alpha(G) <= 3 for all |V| <= 17 and |V| >= 20, leaving strictly the two residual orders |V| in {18, 19}, and reduces (5, 5) to either order 17 with a K5 or (K5, I4)-free orders |V| >= 20. Companion repository: https://github.com/lluiseriksson/erdos-lovasz-tihany-4-5-alpha-3-lean4 (tag v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-2A2RYH4SE79NV8FX v1 [Combinatorics] 8 Dec 2026

Computer-Free Proof and Lean 4 Formalization of the
Erdős–Lovász–Tihany Conjecture for (4, 5) with
α(G) ≤ 3, All (s, t) with α(G) ≤ 2, and (K5, I4)-Free
Chromatic Rigidity
Lluis Eriksson∗
December 8, 2026

Abstract
The Erdős–Lovász–Tihany Conjecture (1968; Erdős Problem #628) asserts that every
finite simple graph G with ω(G) < χ(G) = s + t − 1 (s, t ≥ 2) admits disjoint vertex subsets
S, T ⊆ V (G) (equivalently, a vertex partition) with χ(G[S]) ≥ s and χ(G[T ]) ≥ t. While
Balogh, Kostochka, Prince, and Stiebitz (2009) resolved all pairs (s, t) for α(G) ≤ 2, the
case α(G) = 3 has remained open for general pairs beyond the classical small parameters
(2, t), (3, 3), (3, 4), (3, 5) and our recent resolution of (4, 4).
In this paper we present a unified, completely computer-free “Book” proof and end-to-end
Lean 4.31.0 + Mathlib formalization establishing four main results:
1. All (s, t) for α(G) ≤ 2 (First Lean 4 formalization): A concise, matching-free
elementary proof of Balogh–Kostochka–Prince–Stiebitz (2009) for all s, t ≥ 2 and all
finite graphs with α(G) ≤ 2, bypassing matching theory altogether via Gallai’s theorem
and a non-neighborhood clique dichotomy at |V | = 2k − 1.
2. Chromatic Rigidity Hierarchy for (K5 , I4 )-Free Graphs: Exact computer-free
bounds χ(G) ≤ 5 for |V | ≤ 9 (sharp via C5 + C5 ), unique classification G ∼
= C5 + C5
for |V | = 10 with χ ≥ 6, χ(G) ≤ 6 for |V | ≤ 12 (sharp via the Ramsey complement
R13 := C13 (1, 5)), a 13-Vertex Rigidity Theorem proving that every (K5 , I4 )-free graph
on 13 vertices with χ ≥ 7 has α ≤ 2 and is 8-regular, a double-counting obstruction
(20 ≤ 12) proving every 10-vertex induced subgraph of a (K5 , I3 )-free 13-vertex graph is
5-colorable, and the resulting ceilings χ(G) ≤ 7 for |V | ≤ 16 and χ(G) ≤ 8 for |V | ≤ 19.
3. Unconditional Erdős–Lovász–Tihany (4, 5) for α(G) ≤ 3: Every finite simple graph
with α(G) ≤ 3, ω(G) ≤ 7, and χ(G) ≥ 8 is (4, 5)-splittable (along with self-contained
proofs of (3, 3) and (3, 4) for α(G) ≤ 3 and the universal (4, t) large-order theorem for
all t ≥ 4 with χ(G) ≥ t + 3 and |V (G)| ≥ 3t + 2).
4. Exact Reductions of (4, 6) and (5, 5) for α(G) ≤ 3: We resolve (4, 6) unconditionally
for all |V (G)| ≤ 17 (via a 14-vertex cone rigidity theorem K1 + B13 combined with our
α ≤ 2 theorem) and all |V (G)| ≥ 20, reducing (4, 6) to strictly two residual (K6 , I4 )-free
orders |V | ∈ {18, 19}, and reducing (5, 5) to either |V | = 17 with a K5 or (K5 , I4 )-free
orders |V | ≥ 20.
Every theorem stated in Sections 1–6 is kernel-verified in Lean 4.31.0 across 6 new modules
(3,499 new lines atop our verified 14,850-line foundation; 21 files, 18,349 lines total) with
zero sorry, zero native_decide, and axioms strictly restricted to [propext,Classical.
choice,Quot.sound].
∗

Independent Researcher, Östersund, Sweden. Email: editor@airr.science. Formal Lean 4.31.0 verification
archive: https://github.com/lluiseriksson/erdos-lovasz-tihany-4-5-alpha-3-lean4.

1


1

Introduction

At the 1966 Tihany Colloquium, Paul Erdős and László Lovász posed the following fundamental
conjecture on splitting the chromatic number of non-complete graphs [4] (cataloged as Erdős
Problem #628):
Definition 1.1 ((s, t)-Splittability). A finite simple graph G = (V, E) is (s, t)-splittable for
integers s, t ≥ 1 if there exist disjoint vertex subsets S, T ⊆ V such that χ(G[S]) ≥ s and
χ(G[T ]) ≥ t. (Equivalently, since adding vertices cannot decrease chromatic number, V admits
a partition V = S ′ ⊔ T ′ with χ(G[S ′ ]) ≥ s and χ(G[T ′ ]) ≥ t.)
Erdős–Lovász–Tihany Conjecture. For all integers s, t ≥ 2, every finite simple graph G
satisfying ω(G) < χ(G) = s + t − 1 is (s, t)-splittable.
For general graphs, the conjecture is known only for (2, t) (t ≥ 2) [4], (3, 3) [2], (3, 4) [10, 13],
and (3, 5) [13]. For structured classes, complete resolutions are known for graphs with α(G) ≤ 2
and quasi-line graphs [1], graphs with forbidden holes [11], and certain claw-free families [3]. In
our companion work [5], we established a sharp computer-free chromatic ceiling χ(G) ≤ 6 for
all (K4 , I4 )-free graphs (attained by the Paley graph QR(17)) and resolved the pair (4, 4) for
all finite simple graphs with α(G) ≤ 3, with a complete Lean 4.31.0 formalization of Gallai’s
critical-graph theorem [6, 12] and the Wagner-graph analysis at n = 17.
The present paper pushes this framework dramatically further in four directions, using purely
conceptual arguments that avoid all case-explosion or SAT/computational search.

1.1

Summary of Main Theorems

Theorem 1.2 (All (s, t) for α(G) ≤ 2). For all integers s, t ≥ 2, every finite simple graph G
with α(G) ≤ 2, ω(G) < s + t − 1, and χ(G) ≥ s + t − 1 is (s, t)-splittable (TihanyAlphaTwo.
tihany_ all_ of_ alpha_ le_ 2 ).
Unlike the original proof in [1], our proof in Section 3 requires no maximum-matching or
Gallai–Edmonds decomposition beyond Gallai’s join theorem for |V | ≤ 2k − 2: at the exact
boundary |V | = 2k − 1, the non-neighborhood M (v) of any vertex v is a clique (since α ≤ 2),
yielding an immediate dichotomy between |M (v)| ≥ s and |M (v)| ≤ s − 1.
Theorem 1.3 (Chromatic Rigidity Hierarchy for (K5 , I4 )-Free Graphs; TihanyK5Free). Let G
be a finite simple graph with ω(G) ≤ 4 (K5 -free) and α(G) ≤ 3 (I4 -free).
(a) Order ≤ 9 (Sharp): If |V (G)| ≤ 9, then χ(G) ≤ 5. Sharpness is attained at |V | = 10 by
C5 + C5 (χ = 6, ω = 4, α = 2).
(b) Classification at n = 10: If |V (G)| ≤ 10 and χ(G) ≥ 6, then |V (G)| = 10 and G ∼
=
C5 + C5 .

(c) Order ≤ 12 (Sharp): If |V (G)| ≤ 12, then χ(G) ≤ 6. Sharpness is attained at |V | = 13
by the circulant complement R13 := C13 (1, 5) = C13 (2, 3, 4, 6) (χ = 7, ω = 4, α = 2) [7, 8].
(d) 13-Vertex Rigidity: If |V (G)| = 13 and χ(G) ≥ 7, then α(G) ≤ 2 and G is 8-regular.
(e) 10-Vertex Subgraph Obstruction: Every 10-vertex induced subgraph of a (K5 , I3 )-free
13-vertex graph is 5-colorable.
(f) Order ≤ 16 and ≤ 19 Ceilings: If |V (G)| ≤ 16, then χ(G) ≤ 7. If |V (G)| ≤ 19, then
χ(G) ≤ 8.
Theorem 1.4 (Unconditional Erdős–Lovász–Tihany (4, 5) for α(G) ≤ 3). Every finite simple
graph G with α(G) ≤ 3, ω(G) ≤ 7, and χ(G) ≥ 8 is (4, 5)-splittable (TihanyFourFive. tihany_
4_ 5_ of_ alpha_ le_ 3 ). Moreover, for every integer t ≥ 4, every finite simple graph with α(G) ≤
3, χ(G) ≥ t + 3, and |V (G)| ≥ 3t + 2 is (4, t)-splittable (tihany_ 4_ t_ large_ of_ alpha_ le_ 3 ).
2


Theorem 1.5 (Exact Reductions of (4, 6) and (5, 5) for α(G) ≤ 3; TihanyFourFive). Let G be
a finite simple graph with α(G) ≤ 3, ω(G) ≤ 8, and χ(G) ≥ 9.
(a) Either G is (4, 6)-splittable, or G contains a 9-vertex-critical (K6 , I4 )-free induced subgraph
H with |V (H)| ∈ {18, 19} (tihany_ 4_ 6_ of_ alpha_ le_ 3_ except_ 18_ 19 ). In particular,
(4, 6) holds unconditionally for all |V (G)| ≤ 17 (while all |V (G)| ≥ 20 follow directly from
Theorem 1.4 applied to G with t = 6).
(b) Either G is (5, 5)-splittable, or G contains a 9-vertex-critical induced subgraph H that either
has order 17 with a K5 or is (K5 , I4 )-free of order |V (H)| ≥ 20 (tihany_ 5_ 5_ of_ alpha_
le_ 3_ reduction ).

2

Preliminaries and Reused Verified Foundation

Throughout, G = (V, E) is a finite simple graph, NG (v) = {u ∈ V : uv ∈ E} denotes the open
neighborhood of v, MG (v) = {u ∈ V \ {v} : uv ∈
/ E} denotes its non-neighborhood, and G1 + G2
denotes the complete join obtained by adding all edges between V (G1 ) and V (G2 ). A graph G
is k-vertex-critical if χ(G) = k and χ(G − v) ≤ k − 1 for every v ∈ V (G); every k-vertex-critical
graph satisfies δ(G) ≥ k − 1.
We build directly on the following previously formalized theorems from [5] (re-verified in the
same Lean 4.31.0 build):
• Gallai’s Theorem (1963) [6, 12] (GallaiCritical.gallai_join_of_critical_le):
Every k-vertex-critical graph G (k ≥ 2) on |V (G)| ≤ 2k − 2 vertices is a nontrivial complete
join G = A + B, where A is a-vertex-critical, B is b-vertex-critical, a, b ≥ 1, and a + b = k
(TihanySmall.isVertexCritical_join_parts).
• Join Lifting (TihanyJoinSplit.isSplittable_join, TihanyAlphaTwo.isSplittable_
join_add_left, isSplittable_join_add_right): If G = A+B (by symmetry, also B +A)
where A is (s1 , t1 )-splittable (s1 , t1 ≥ 1) and χ(B) ≥ s2 + t2 (s2 , t2 ≥ 0, s2 + t2 ≥ 1), then
G is (s1 + s2 , t1 + t2 )-splittable. (When s2 , t2 ≥ 1, B splits into B1 ⊔ B2 with χ(B1 ) ≥ s2 ,
χ(B2 ) ≥ t2 by minimal critical extraction; when s2 = 0 or t2 = 0, all of B joins one side.)
• Small Ramsey and Coloring Ceilings: R(3, 3) = 6, R(3, 4) = R(4, 3) = 9, R(4, 4) = 18;
every triangle-free graph on ≤ 4 vertices is 2-colorable, on 5 vertices is 2-colorable or
isomorphic to C5 (TihanyTen.triangle_free_5_two_col_or_c5), and on ≤ 8 vertices is
3-colorable (TihanyTen.triangle_free_le_8_three_colorable); every K4 -free graph on
≤ 9 vertices is 4-colorable and on ≤ 12 vertices is 5-colorable (TihanyNineAndFifteen); every
(K4 , I4 )-free graph is 6-colorable (TihanySixteen.k4_free_alpha_le_3_six_colorable).
• Base Splittings: (2, 2) for ω < 3 ≤ χ (tihany_2_2), (2, 3) for ω < 4 ≤ χ (tihany_2_3),
(3, t) for all t ≥ 3 with α ≤ 3 and |V | ≥ 3t + 1 (tihany_3_t_of_alpha_le_3), and (4, 4) for
α ≤ 3 with ω < 7 ≤ χ (TihanySixteen.tihany_4_4_of_alpha_le_3).

3

Concise Matching-Free Proof of All (s, t) for α(G) ≤ 2

Proof of Theorem 1.2. We proceed by strong induction on k = s + t − 1 ≥ 3. Passing to a
k-vertex-critical induced subgraph H ⊆ G, we still have α(H) ≤ 2, ω(H) < k, and χ(H) = k.
We distinguish three regimes for n = |V (H)|:
Case 1: n ≤ 2k − 2. By Gallai’s theorem, H = A + B is a nontrivial join with a-critical A
and b-critical B (a, b ≥ 1, a + b = k). Since ω(A) + ω(B) = ω(H) < k = a + b, without loss of
generality ω(A) < a. Because every 1-chromatic graph has a K1 and every 2-chromatic graph
has a K2 , we must have k ≥ 4 and 3 ≤ a < k. Set s1 = min(a − 1, s) and t1 = a + 1 − s1 .
One checks immediately that s1 ≥ 2 (as a ≥ 3 and s ≥ 2), t1 ≥ 2 (as s1 ≤ a − 1), s1 ≤ s,
3


t1 ≤ t (if a − 1 ≤ s then t1 = 2 ≤ t; if s < a − 1 then t1 = a + 1 − s ≤ k − s = t − 1 < t),
and s1 + t1 − 1 = a < k. By the induction hypothesis on A, A is (s1 , t1 )-splittable. Putting
s2 = s − s1 ≥ 0 and t2 = t − t1 ≥ 0, we have s2 + t2 = b ≥ 1, so join lifting with B yields an
(s, t)-splitting of H.
Case 2: n ≥ 2k = 2s + 2t − 2. Choose any subset S ⊆ V (H) of size |S| = 2s − 1, and set
T = V (H) \ S. Then |T | ≥ 2t − 1. Since α(H) ≤ 2, we have χ(H[S]) ≥ ⌈(2s − 1)/2⌉ = s and
χ(H[T ]) ≥ ⌈(2t − 1)/2⌉ = t.
Case 3: n = 2k − 1 = 2s + 2t − 3. Pick any vertex v ∈ V (H) and let M = MH (v) be its
non-neighborhood. Because α(H) ≤ 2, no two vertices of M can be non-adjacent (else together
with v they would form an I3 ); hence M is a clique in H.
• If |M | ≥ s, choose a subset S ⊆ M of size s. Then H[S] ∼
= Ks has χ(H[S]) = s, while
T = V (H) \ S has |T | = s + 2t − 3 ≥ 2t − 1 (since s ≥ 2), so χ(H[T ]) ≥ ⌈|T |/2⌉ ≥ t.
• If |M | ≤ s − 1, then since v ∈
/ M and |V (H) \ {v}| = 2s + 2t − 4 ≥ 2s − 1 (as t ≥ 2),
we may extend M inside V (H) \ {v} to a subset S of size |S| = 2s − 1. Then χ(H[S]) ≥
⌈(2s − 1)/2⌉ = s. Meanwhile T = V (H) \ S contains v, satisfies |T \ {v}| = 2t − 3, and v is
adjacent to every vertex of T \ {v} (as M ⊆ S). Therefore χ(H[T ]) = 1 + χ(H[T \ {v}]) ≥
1 + ⌈(2t − 3)/2⌉ = 1 + (t − 1) = t.
In all three cases H (and hence G) is (s, t)-splittable.

4

Self-Contained (3, 3) and (3, 4) for α(G) ≤ 3

To resolve all joins arising in (4, 5) and (4, 6) cleanly without external dependencies, we give
self-contained computer-free proofs of (3, 3) and (3, 4) for α(G) ≤ 3.
Proposition 4.1 ((3, 3) for α(G) ≤ 3). Every finite simple graph G with α(G) ≤ 3, ω(G) ≤ 4,
and χ(G) ≥ 5 is (3, 3)-splittable (TihanyThreeSmall. tihany_ 3_ 3_ of_ alpha_ le_ 3 ).
Proof. Pass to a 5-vertex-critical induced subgraph H ⊆ G, and let n = |V (H)|. If n ≤ 8 = 2·5−2,
Gallai’s theorem writes H = A + B with a + b = 5 (a ≤ b): for (1, 4), A contains K1 so B
is K4 -free and (2, 3)-splittable (tihany_2_3), lifting with A to (3, 3); for (2, 3), A contains
K2 so B is K3 -free and (2, 2)-splittable (tihany_2_2), lifting with (1, 1) from A to (3, 3). If
n ≥ 10 = 3 · 3 + 1, tihany_3_t_of_alpha_le_3 applies directly.
It remains to settle n = 9. Since χ(H) = 5 and every K4 -free graph on 9 vertices is 4-colorable,
H contains a 4-clique Q. Set R = V (H) \ Q (|R| = 5). If χ(H[R]) ≥ 3, then (Q, R) is already
a (3, 3)-splitting. Otherwise H[R] is 2-colorable; since α(H) ≤ 3 and |R| = 5, its color classes
partition R = I3 ⊔ I2 with |I3 | = 3 and |I2 | = 2. Write I3 = {a1 , a2 , a3 } and Ni = NH (ai ) ∩ Q
for i = 1, 2, 3.
Because H is 5-vertex-critical, degH (ai ) ≥ 4; since I3 is independent and |I2 | = 2, each ai
has |Ni | ≥ 2. Moreover, N1 ∪ N2 ∪ N3 = Q, for if some q ∈ Q had no neighbor in I3 then {q} ∪ I3
would be an I4 .
• If |Ni ∪ Nj | = 4 for some i =
̸ j, then Ni ∪ Nj = Q with |Ni |, |Nj | ≥ 2. Extending Q \ Nj ⊆ Ni
to a 2-subset P1 ⊆ Ni and setting P2 = Q \ P1 ⊆ Nj yields two disjoint 2-subsets P1 ⊆ Ni
and P2 ⊆ Nj , hence two vertex-disjoint triangles {ai } ∪ P1 and {aj } ∪ P2 —a (3, 3)-splitting.
• Otherwise |Ni ∪ Nj | ≤ 3 for all i =
̸ j. Since N1 ∪ N2 ∪ N3 = Q has size 4 and ω(H) ≤ 4
forces Ni ̸= Q for every i, each Ni must have size exactly 2 (if |N1 | = 3, the vertex in
Q \ N1 lies in N2 or N3 , making |N1 ∪ N2 | = 4 or |N1 ∪ N3 | = 4). Pick x1 ∈ Q \ (N2 ∪ N3 ),
x2 ∈ Q \ (N1 ∪ N3 ), x3 ∈ Q \ (N1 ∪ N2 ); then x1 ∈ N1 , x2 ∈ N2 , x3 ∈ N3 are pairwise
distinct, and the remaining vertex q0 ∈ Q \ {x1 , x2 , x3 } must lie in N1 (as |N1 | = 2 and
x2 , x3 ∈
/ N1 ). Because |N1 | = 2 and degH (a1 ) ≥ 4, a1 is adjacent to both vertices of I2 .
4


– If q0 is adjacent to some b ∈ I2 , then {b, a1 , q0 } and {x1 , x2 , x3 } are two vertex-disjoint
triangles—a (3, 3)-splitting.
– If q0 has no neighbor in I2 , then {a1 , x2 }, {a2 , x3 }, {a3 , x1 }, {q0 }∪I2 is a proper 4-coloring
of H, contradicting χ(H) = 5.
Proposition 4.2 ((3, 4) for α(G) ≤ 3). Every finite simple graph G with α(G) ≤ 3, ω(G) ≤ 5,
and χ(G) ≥ 6 is (3, 4)-splittable (TihanyThreeSmall. tihany_ 3_ 4_ of_ alpha_ le_ 3 ).
Proof. Pass to a 6-vertex-critical induced subgraph H ⊆ G of order n. If n ≤ 10 = 2 · 6 − 2,
Gallai writes H = A + B with a + b = 6 (a ≤ b): (1, 5) uses Proposition 4.1 on B plus A on the
right; (2, 4) uses tihany_2_3 on B plus (1, 1) from A; (3, 3) has one K3 -free side (else ω ≥ 6),
which splits as (2, 2) and lifts with (1, 2) from the other side to (3, 4). If n ≥ 13 = 3 · 4 + 1,
tihany_3_t_of_alpha_le_3 applies. If n ∈ {11, 12}, then since every K4 -free graph on ≤ 12
vertices is 5-colorable while χ(H) = 6, H contains a 4-clique Q. Setting S = V (H) \ Q gives
|S| ≥ 7 = 3 · 2 + 1, so χ(H[S]) ≥ 3 and χ(H[Q]) = 4.

5

Chromatic Rigidity Hierarchy for (K5 , I4 )-Free Graphs

We now establish Theorem 1.3 completely without computer search. First, the classical Ramsey
bound R(5, 3) ≤ 14 (TihanyK5Free.ramsey_5_3) follows in three lines: for any vertex v of a
14-vertex graph, either |N (v)| ≥ 9 = R(4, 3) (yielding K5 with v, or I3 ) or |M (v)| ≥ 5 = R(5, 2)
(yielding K5 , or I3 with v). Note also that every triangle-free graph with α ≤ 3 has order
≤ R(3, 4) − 1 = 8, hence is 3-colorable (triangle_free_alpha_le_3_three_colorable).
Proof of Theorem 1.3(a)–(c). Parts (a) and (b) (n ≤ 10). Suppose G is (K5 , I4 )-free on
|V (G)| ≤ 10 vertices with χ(G) ≥ 6. Pass to a 6-vertex-critical induced subgraph H ⊆ G.
Since |V (H)| ≤ 10 = 2 · 6 − 2, Gallai’s theorem decomposes H = A + B with a-critical A and
b-critical B (a + b = 6, without loss of generality a ≤ b):
• (a, b) = (1, 5): A contains K1 , so B is K4 -free on ≤ 9 vertices, hence 4-colorable—
contradiction.
• (a, b) = (2, 4): A contains K2 , so B is K3 -free with α ≤ 3, hence 3-colorable—contradiction.
• (a, b) = (3, 3): Both A and B have χ = 3, hence each contains an edge (K2 ). Since
ω(A) + ω(B) ≤ 4, both A and B must be triangle-free. Because every triangle-free graph
on ≤ 4 vertices is 2-colorable, |A| ≥ 5 and |B| ≥ 5. As |A| + |B| ≤ |V (G)| ≤ 10, we
obtain |V (G)| = 10, H = G, |A| = |B| = 5, and by triangle_free_5_two_col_or_c5,
both A ∼
= C5 and B ∼
= C5 , so G ∼
= C5 + C5 .
In particular, no (K5 , I4 )-free graph on ≤ 9 vertices can have χ ≥ 6, proving (a) and (b).
Part (c) (n ≤ 12). Suppose G is (K5 , I4 )-free on ≤ 12 vertices with χ(G) ≥ 7, and pass
to a 7-vertex-critical induced subgraph H ⊆ G. Since |V (H)| ≤ 12 = 2 · 7 − 2, Gallai writes
H = A + B with a + b = 7 (a ≤ b):
• (1, 6): B is K4 -free on ≤ 11 vertices, hence 5-colorable—contradiction.
• (2, 5): B is K3 -free with α ≤ 3, hence 3-colorable—contradiction.
• (3, 4): If A contains K3 , then B is K2 -free (1-colorable); if A is K3 -free, then A still contains
K2 , so B is K3 -free with α ≤ 3 (3-colorable)—contradiction in both cases.
Sharpness of (a) and (c) is verified in SharpnessK5.lean: C5 + C5 on 10 vertices is (K5 , I3 )-free
with χ = 6, while the circulant complement R13 := C13 (1, 5) = C13 (2, 3, 4, 6) (with non-edges
at cyclic distances ±1 and ±5 modulo 13) on 13 vertices is (K5 , I3 )-free with χ = 7, since
χ ≥ ⌈13/2⌉ = 7 and v 7→ ⌊v/2⌋ gives a valid 7-coloring.
5


Proof of Theorem 1.3(d) (13-Vertex Rigidity). Let H be (K5 , I4 )-free on 13 vertices with χ(H) ≥
7. Suppose for contradiction that H has an independent triple I = {u1 , u2 , u3 }. Then
W = V (H) \ I has 10 vertices and satisfies χ(H[W ]) ≥ 6 (else χ(H) ≤ 6). By Theorem 1.3(b),
H[W ] = A + B with A ∼
= C5 and B ∼
= C5 .
Because H is K5 -free and A + B is complete between A and B, no vertex u ∈ I can have
both an edge in NA (u) and an edge in NB (u) (otherwise u together with those two edges would
form a K5 ). Hence each u ∈ I is either type A (NA (u) is independent in A ∼
= C5 , so |NA (u)| ≤ 2)
or type B (NB (u) is independent in B ∼
= C5 , so |NB (u)| ≤ 2). By pigeonhole on {u1 , u2 , u3 },
two vertices share a type; without loss of generality u1 , u2 are type A.
Since |NA (u1 )| ≤ 2 and |NA (u2 )| ≤ 2 while |A| = 5, there exists a0 ∈ A \ (NA (u1 ) ∪ NA (u2 )).
We assign color 5 to the independent triple {u1 , u2 , a0 } and 5-color the remaining 10 vertices
(A \ {a0 }) ∪ B ∪ {u3 } with colors {0, 1, 2, 3, 4}:
• Subcase 1: u3 is type A. Since u1 , u2 ̸∼ a0 and H is I4 -free, we must have u3 ∼ a0 (else
{u1 , u2 , u3 , a0 } forms an I4 ). Because NA (u3 ) is an independent set in C5 containing a0 , it
excludes both neighbors of a0 in C5 , and the remaining two vertices of C5 form an edge;
hence u3 has at most one neighbor in the path A \ {a0 } ∼
= P4 . Properly 2-coloring A \ {a0 }
with {0, 1} leaves at least one color of {0, 1} free for u3 , while B ∼
= C5 is 3-colored with
{2, 3, 4}, giving a proper 6-coloring of H—contradiction.
• Subcase 2: u3 is type B. Since |NB (u3 )| ≤ 2 < 5, pick b0 ∈ B \ NB (u3 ). Color A \ {a0 } ∼
= P4
∼ P4 with
with {0, 1}, assign color 2 to the independent pair {u3 , b0 }, and 2-color B \ {b0 } =
{3, 4}, again giving a proper 6-coloring of H—contradiction.

Therefore α(H) ≤ 2. Finally, for every v ∈ V (H), NH (v) is (K4 , I3 )-free so |NH (v)| ≤
R(4, 3) − 1 = 8, while MH (v) is (K5 , I2 )-free so |MH (v)| ≤ 4. Since |NH (v)| + |MH (v)| = 12,
every vertex has degH (v) = 8.
Proof of Theorem 1.3(e) (Double Counting 20 ≤ 12). Let H be a (K5 , I3 )-free graph on 13 vertices. Since α(H) ≤ 2, we have χ(H) ≥ ⌈13/2⌉ = 7, so Part (d) applies and shows that
H is 8-regular (hence H is 4-regular). Suppose a 10-vertex induced subgraph H[W ] satisfies
∼ C5 + C5 , so its complement H[W ] ∼
χ(H[W ]) ≥ 6. By Theorem 1.3(b), H[W ] =
= C5 ⊔ C5 is
2-regular. Consequently, every vertex w ∈ W has 4 − 2 = 2 neighbors in R = V (H) \ W inside
H. Counting edges of H between W (|W | = 10) and R (|R| = 3) gives
20 = 10 · 2 = eH (W, R) ≤

X

degH (r) = 3 · 4 = 12,

r∈R

a contradiction. Thus every 10-vertex induced subgraph of H is 5-colorable.
Proof of Theorem 1.3(f) (n ≤ 16 and n ≤ 19). Let G be (K5 , I4 )-free of order n ≤ 16. If n ≤ 12,
Part (c) gives χ ≤ 6 ≤ 7; if n = 13, deleting one vertex gives χ ≤ 1 + 6 = 7. If n ∈ {14, 15},
R(5, 3) ≤ 14 yields an independent triple I, and |V \ I| ≤ 12 gives χ(G) ≤ 1 + 6 = 7.
Now suppose n = 16. By R(5, 3) ≤ 14, pick an independent triple I = {x1 , x2 , x3 } and
let H = G − I (|V (H)| = 13). If χ(H) ≤ 6 we are done; otherwise, by Part (d), α(H) ≤ 2
and H is 8-regular. For each i ∈ {1, 2, 3}, let Mi = V (H) \ NG (xi ). Because G is K5 -free and
α(H) ≤ 2, NG (xi ) ∩ V (H) is (K4 , I3 )-free, so |NG (xi ) ∩ V (H)| ≤ R(4, 3) − 1 = 8 and hence
|Mi | ≥ 13 − 8 = 5.
Since |M1 | + |M2 | + |M3 | ≥ 15 > 13 = |V (H)|, two of the sets intersect; without loss of
generality pick v ∈ M2 ∩ M3 . Because G is I4 -free, x1 must be adjacent to v, so v ∈
/ M1 .
Because |M1 | ≥ 5 and H is K5 -free, M1 cannot be a clique, so there exists a non-adjacent
pair {u, w} ⊆ M1 (automatically disjoint from {v}). Then J1 = {x1 , u, w} and J2 = {x2 , x3 , v}
are two vertex-disjoint independent triples in G covering I, and the remaining 10-vertex set
W = V (H) \ {u, w, v} lies inside H. By Part (e), χ(H[W ]) ≤ 5, so χ(G) ≤ 5 + 2 = 7.
Finally, if G is (K5 , I4 )-free of order n ∈ {17, 18, 19}, R(5, 3) ≤ 14 yields an independent
triple I with |V \ I| ≤ 16, so χ(G) ≤ 1 + 7 = 8.
6


6

Unconditional (4, 5) and Exact Reductions of (4, 6) and (5, 5)

Proof of Theorem 1.4. First, for any t ≥ 4 and any graph G with α(G) ≤ 3, χ(G) ≥ t + 3 ≥ 7,
and |V (G)| ≥ 3t + 2: since every (K4 , I4 )-free graph is 6-colorable [5], G must contain a 4-clique
C. Setting S = C and T = V (G) \ C yields χ(G[S]) = 4 and |T | ≥ 3t − 2 = 3(t − 1) + 1, hence
χ(G[T ]) ≥ ⌈|T |/3⌉ ≥ t.
Now let G satisfy α(G) ≤ 3, ω(G) ≤ 7, and χ(G) ≥ 8. Pass to an 8-vertex-critical induced
subgraph H ⊆ G of order n.
• n ≤ 14 = 2 · 8 − 2: By Gallai’s theorem, H = A + B with a + b = 8 (a ≤ b):
– (1, 7): A has K1 , so B is K7 -free and (4, 4)-splittable [5]; adding A on the right gives
(4, 5).
– (2, 6): A has K2 , so B is K6 -free and (3, 4)-splittable (Proposition 4.2); lifting with (1, 1)
from A gives (4, 5).
– (3, 5): If A has K3 , B is K5 -free and (3, 3)-splittable (Proposition 4.1), lifting with (1, 2)
from A to (4, 5); if A is K3 -free, A is (2, 2)-splittable, lifting with (2, 3) from B to (4, 5).
– (4, 4): Since ω(H) ≤ 7, one side is K4 -free and (2, 3)-splittable (tihany_2_3), lifting
with (2, 2) from the other side to (4, 5).
• n ≥ 17 = 3 · 5 + 2: Immediate from the (4, t) large-order theorem above (t = 5).
• n ∈ {15, 16}: By Theorem 1.3(f), every (K5 , I4 )-free graph on ≤ 16 vertices is 7-colorable.
Since χ(H) = 8, H must contain a 5-clique Q. Then S = V (H) \ Q has |S| ≥ 15 − 5 = 10 =
3 · 3 + 1, giving χ(H[S]) ≥ ⌈10/3⌉ = 4 and χ(H[Q]) = 5.
To prove Theorem 1.5(a) at the critical order n = 17, we establish a sharp 14-vertex cone
rigidity lemma (witnessed by K1 + R13 , where R13 = C13 (1, 5)).
Lemma 6.1 (14-Vertex Cone Rigidity). Every (K6 , I4 )-free graph W on 14 vertices with χ(W ) ≥
8 is a cone W = {v0 } + B, where B = W − v0 is (K5 , I3 )-free of order 13 (TihanyFourFive.
k6_ free_ 14_ not_ seven_ col_ is_ cone ).
Proof. Pass to an 8-vertex-critical induced subgraph H ⊆ W . Since |V (H)| ≤ 14 = 2 · 8 − 2,
Gallai decomposes H = A + B with a + b = 8 (a ≤ b):
• (2, 6): A has K2 (|A| ≥ 2), so B is K4 -free on ≤ 12 vertices, hence 5-colorable—contradiction.
• (3, 5): If A has K3 , B is K3 -free with α ≤ 3 (3-colorable); if A is K3 -free, then |A| ≥ 5 and
A has K2 , so B is K4 -free on ≤ 9 vertices (4-colorable)—contradiction.
• (4, 4): Since ω(A) + ω(B) ≤ 5, one side is K3 -free with α ≤ 3, hence 3-colorable—
contradiction.
Thus (a, b) = (1, 7): A has K1 , so B is (K5 , I4 )-free with χ(B) = 7. By Theorem 1.3(c), |B| ≥ 13.
Since |A| ≥ 1 and |A| + |B| ≤ 14, we obtain H = W , |A| = 1 (say A = {v0 }), |B| = 13, and by
Theorem 1.3(d), α(B) ≤ 2.
Proof of Theorem 1.5. Pass to a 9-vertex-critical induced subgraph H ⊆ G of order n.
Part (a) ((4, 6)). If n ≤ 16 = 2 · 9 − 2, Gallai gives H = A + B with a + b = 9 (a ≤ b): (1, 8)
uses Theorem 1.4 on B plus A; (2, 7) uses (4, 4) on B plus A (χ = 2) on the right; (3, 6) uses
Proposition 4.2 plus (1, 2) or tihany_2_2 plus (2, 4); (4, 5) uses Proposition 4.1 plus (1, 3) or
tihany_2_3 plus (2, 3). If n ≥ 20 = 3 · 6 + 2, the (4, t) large-order theorem (t = 6) applies. If
n ∈ {17, 18, 19} and H contains a 6-clique Q, then |V (H) \ Q| ≥ 11 = 3 · 3 + 2, so χ(H − Q) ≥ 4
and (V (H) \ Q, Q) is a (4, 6)-splitting.

7


It remains to rule out n = 17 when H is (K6 , I4 )-free. If α(H) ≤ 2, Theorem 1.2 resolves
H immediately. Otherwise pick an independent triple I in H, and set W = H − I (|W | = 14).
Since χ(H) = 9, χ(W ) ≥ 8; by Lemma 6.1, W = {v0 } + B with B a (K5 , I3 )-free 13-vertex
graph.
• If v0 is adjacent to all three vertices of I, then v0 is universal in H, so H = {v0 } + (H − v0 );
by Theorem 1.4 on H − v0 (ω ≤ 7, χ = 8), H is (4, 6)-splittable.
• Otherwise partition I = Iadj ⊔ Ina by adjacency to v0 . Since H is I4 -free, 1 ≤ |Ina | ≤ 2.
Crucially, for every x ∈ Iadj , the set NB (x) must be K4 -free (else {v0 , x} ∪ K4 forms a K6 )
and satisfies α ≤ 2, so |NB (x)| ≤ R(4, 3) − 1 = 8 and hence |MB (x)| = |B \ NB (x)| ≥ 5.
– If |Ina | = 2 and Iadj = {x3 }, pick any b ∈ MB (x3 ). Then {v0 } ∪ Ina , {x3 , b}, and a
6-coloring of the 12-vertex (K5 , I4 )-free graph B − b (Theorem 1.3(c)) give an 8-coloring
of H, contradiction.
– If Ina = {x1 } and Iadj = {x2 , x3 }: if there exists b ∈ MB (x2 ) ∩ MB (x3 ), then {v0 , x1 },
{x2 , x3 , b}, and a 6-coloring of B − b give an 8-coloring of H. If MB (x2 ) ∩ MB (x3 ) = ∅,
then since |MB (x2 )|, |MB (x3 )| ≥ 5 and B is K5 -free, each contains a non-adjacent pair
{u2 , w2 } ⊆ MB (x2 ) and {u3 , w3 } ⊆ MB (x3 ). Then {v0 , x1 }, {x2 , u2 , w2 }, {x3 , u3 , w3 },
and a 5-coloring of the 9-vertex (K5 , I4 )-free graph B \ {u2 , w2 , u3 , w3 } (Theorem 1.3(a))
give an 8-coloring of H, contradiction.
Hence the only unresolved critical graphs for (4, 6) with α ≤ 3 are (K6 , I4 )-free of order 18 or 19.
In particular, if |V (G)| ≤ 17 no such subgraph can occur; if |V (G)| ≥ 20, Theorem 1.4 (t = 6)
applies directly to G.
Part (b) ((5, 5)). For n ≤ 16 = 2 · 9 − 2, Gallai gives H = A + B with a + b = 9 (a ≤ b):
• (1, 8): A has K1 , so B is K8 -free and (4, 5)-splittable (Theorem 1.4); adding A on the left
gives (5, 5).
• (2, 7): A has K2 , so B is K7 -free and (4, 4)-splittable [5]; lifting with (1, 1) from A gives
(5, 5).
• (3, 6): If A has K3 , B is K6 -free and (3, 4)-splittable (Proposition 4.2), lifting with (2, 1)
from A to (5, 5); if A is K3 -free, A is (2, 2)-splittable, lifting with (3, 3) from B to (5, 5).
• (4, 5): If A has K4 , B is K5 -free and (3, 3)-splittable (Proposition 4.1), lifting with (2, 2)
from A to (5, 5); if A is K4 -free, A is (2, 3)-splittable (tihany_2_3), lifting with (3, 2) from
B to (5, 5).
For n ≥ 18, if H contains a 5-clique Q, then |V (H) \ Q| ≥ 13 = 3 · 4 + 1 gives χ(H − Q) ≥ 5
and a (5, 5)-splitting. If H is (K5 , I4 )-free, then Theorem 1.3(f) forces n ≥ 20.

7

Lean 4 Formalization and Axiom Audit

The complete proof is formalized in Lean 4.31.0 with Mathlib v4.31.0 across 6 new modules
(3,499 lines) building on the 15-module foundation (14,850 lines) of [5]. Table 1 summarizes the
new modules and audited theorem identifiers.
AI-Assisted Development Disclosure. The discovery of the matching-free α ≤ 2 proof, the
(K5 , I4 )-free rigidity hierarchy, the 14-vertex cone reduction, and the Lean 4.31.0 formalization
were carried out by Lluis Eriksson using Google Antigravity as an interactive mathematical and
formal-verification assistant. All 23 headline theorems and supporting lemmas are independently
checked by the Lean 4.31.0 kernel without trusted oracles or computational reflection (native_
decide).

8


Module

Lines

TihanyAlphaTwo.lean

350

TihanyThreeSmall.lean

627

TihanyK5Free.lean

1,249

TihanyFourFive.lean

980

SharpnessK5.lean

260

AxiomAudit45.lean

33

New Total (Full Stack)

3,499 (18,349)

Verified Headline Theorems (Standard
Axioms Only)
tihany_all_of_alpha_le_2 (all s, t ≥ 2, α ≤ 2),
one-sided join lifting
tihany_3_3_of_alpha_le_3,
tihany_3_4_of_alpha_le_3
ramsey_5_3,
k5_free_le_9_alpha_le_3_five_colorable, k5_
free_le_10_not_five_colorable_is_c5_join_c5,
k5_free_le_12_alpha_le_3_six_colorable,
k5_free_13_alpha_le_3_not_six_colorable_
alpha_le_2,
k5_free_i3_free_13_sub10_five_colorable,
k5_free_le_16_alpha_le_3_seven_colorable,
k5_free_le_19_alpha_le_3_eight_colorable
tihany_4_t_large_of_alpha_le_3,
tihany_4_5_of_alpha_le_3,
tihany_4_6_of_alpha_le_3_except_18_19,
tihany_5_5_of_alpha_le_3_reduction
Eight sharpness theorems for C5 + C5 and
R13 = C13 (1, 5): c5JoinC5_no_K5,
c5JoinC5_alpha_le_2,
c5JoinC5_not_5_colorable,
c5JoinC5_six_colorable, ramsey53Graph_no_K5,
ramsey53Graph_alpha_le_2,
ramsey53Graph_not_6_colorable,
ramsey53Graph_seven_colorable
#print axioms check on all 23 audited declarations
(1 + 2 + 8 + 4 + 8 = 23)
0 errors, 0 warnings, 0 sorry, 0 native_decide;
axioms strictly
[propext,Classical.choice,Quot.sound]

Table 1: Summary of the six new Lean 4.31.0 modules verifying Theorems 1.2–1.5 and sharpness.

8

Open Frontier Problems

Our results isolate three crisp open questions whose resolution would unlock further infinite and
symmetric families of the Erdős–Lovász–Tihany Conjecture for α(G) ≤ 3:
1. Completing (4, 6) for α(G) ≤ 3: Show that no 9-vertex-critical (K6 , I4 )-free graph exists
on n ∈ {18, 19} vertices (or prove directly that every such graph is (4, 6)-splittable). Note
that naive cone rigidity does not extend to n ∈ {15, 16}, since I2 + R13 (15 vertices) and
I3 + R13 (16 vertices), where R13 = C13 (1, 5), are (K6 , I4 )-free 8-chromatic graphs with no
universal vertex; new structural obstructions at n ∈ {15, 16, 18, 19} are therefore required.
2. Sharp Chromatic Ceiling for (K5 , I4 )-Free Graphs: By the computer-assisted Ramsey
evaluation R(5, 4) = 25 of McKay and Radziszowski [9] (while our computer-free bounds
R(5, 3) ≤ 14 and R(4, 4) = 18 already imply R(5, 4) ≤ 31), every (K5 , I4 )-free graph has
order at most 24. Determine whether every (K5 , I4 )-free graph on n ∈ {20, 21, 22, 23, 24}
vertices is 8-colorable (extending Theorem 1.3(f) past n = 19). An affirmative answer would
eliminate the (K5 , I4 )-free branch of Theorem 1.5(b) completely, leaving only the single
order n = 17 for (5, 5).
3. Universal (4, t) for α(G) ≤ 3: By induction on t ≥ 5 (assuming (4, 4), . . . , (4, t − 1) and
(3, 3), . . . , (3, t − 1) for α ≤ 3 to discharge all Gallai joins at n ≤ 2t + 4), Theorem 1.4 and our
9


(K4 , I4 )-free ceiling reduce (4, t) to (Kt , I4 )-free graphs in the window 2t + 5 ≤ n ≤ 3t + 1.
Can cone rigidity be iterated inductively to prove (4, t) for all t ≥ 4?

References
[1] József Balogh, Alexandr V. Kostochka, Noah Prince, and Michael Stiebitz. The Erdős–
Lovász Tihany conjecture for quasi-line graphs. Discrete Mathematics, 309(12):3985–3991,
2009.
[2] William G. Brown and Heinz Adolf Jung. On odd circuits in chromatic graphs. Acta
Mathematica Academiae Scientiarum Hungaricae, 20(1–2):129–134, 1969.
[3] Maria Chudnovsky, Alexandra Fradkin, and Matthieu Plumettaz. On the Erdős–Lovász
Tihany conjecture for claw-free graphs. arXiv preprint arXiv:1309.1020, 2013.
[4] Paul Erdős. Problem 2. In Paul Erdős and Gyula Katona, editors, Theory of Graphs
(Proceedings of the Colloquium Held at Tihany, Hungary, September 1966), page 361.
Academic Press, New York, 1968.
[5] Lluis Eriksson. Unconditional computer-free proof and end-to-end Lean 4 formalization of
the Erdős–Lovász–Tihany conjecture (4, 4) for α(G) ≤ 3 and sharp chromatic ceiling χ ≤ 6
for (K4 , I4 )-free graphs. AIRR.SCIENCE Record ARR-2026-46S8X3NY7391MBKW v1,
2026.
[6] Tibor Gallai. Kritische Graphen II. Magyar Tudományos Akadémia Matematikai Kutató
Intézetének Közleményei, 8:373–395, 1963.
[7] Robert E. Greenwood and Andrew M. Gleason. Combinatorial relations and chromatic
graphs. Canadian Journal of Mathematics, 7:1–7, 1955.
[8] Gerzson Kéry. On a theorem of Ramsey. Matematikai Lapok, 15:204–224, 1964.
[9] Brendan D. McKay and Stanisław P. Radziszowski. r(4, 5) = 25. Journal of Graph Theory,
19(3):309–322, 1995.
[10] Nikolai N. Mozhan. On doubly critical graphs with the chromatic number five. Metody
Diskretnogo Analiza, 46:50–59, 1987.
[11] Zi-Xia Song. The Erdős–Lovász Tihany conjecture for graphs with forbidden holes. Discrete
Mathematics, 342(9):2632–2635, 2019.
[12] Matěj Stehlík. Critical graphs with connected complements. Journal of Combinatorial
Theory, Series B, 89(2):189–194, 2003.
[13] Michael Stiebitz. On k-critical n-chromatic graphs. Colloquia Mathematica Societatis János
Bolyai, 52:509–514, 1987.

10
