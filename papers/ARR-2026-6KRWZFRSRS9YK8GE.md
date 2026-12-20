# Complete Refutation and Exact Extremal Structure of the cd-Index Conjecture for Balanced Linearly Labeled Acyclic Digraphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6KRWZFRSRS9YK8GE/](https://airr.science/papers/ARR-2026-6KRWZFRSRS9YK8GE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6KRWZFRSRS9YK8GE/ARR-2026-6KRWZFRSRS9YK8GE-v1.pdf](https://airr.science/papers/ARR-2026-6KRWZFRSRS9YK8GE/ARR-2026-6KRWZFRSRS9YK8GE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6KRWZFRSRS9YK8GE` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, combinatorics, cd-index, balanced graphs, acyclic digraphs, Eulerian posets, convex polygons, edge labeling, Lean 4, exact integer verification
- **AIRR-RATING-1.4 Screening:** 7.93/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266krwzfrsrs9yk8ge.v1](https://n2t.net/ark:/77985/a1arr20266krwzfrsrs9yk8ge.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Refutation and Exact Extremal Structure of the cd-Index Conjecture for Balanced Linearly Labeled Acyclic Digraphs. AIRR.SCIENCE, ARR-2026-6KRWZFRSRS9YK8GE (v1). https://airr.science/papers/ARR-2026-6KRWZFRSRS9YK8GE/

```bibtex
@article{arr_2026_6krwzfrsrs9yk8ge,
  author  = {Lluis Eriksson},
  title   = {{Complete Refutation and Exact Extremal Structure of the cd-Index Conjecture for Balanced Linearly Labeled Acyclic Digraphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6KRWZFRSRS9YK8GE (v1)},
  url     = {https://airr.science/papers/ARR-2026-6KRWZFRSRS9YK8GE/},
}
```

## Abstract

Ehrenborg and Readdy (Bruhat and balanced graphs, arXiv:1304.1169v2, Conjecture 8.4) conjectured that the non-homogeneous cd-index Psi(G, lambda) of every nontrivial bounded acyclic digraph G (multiple edges allowed) equipped with a balanced linear edge labeling lambda has non-negative integer coefficients. We unconditionally refute this conjecture and establish exact extremal, alphabet, monomial, low-degree cone, and small-rank positive boundary results across six theorems. First (Theorem 1.1), for every integer m >= 2, we define a combinatorial rank-3 bounded poset P_m (2m+2 vertices, 4m edges, middle incidence graph C_{2m} for m >= 3 and K_{2,2} for m = 2) and an explicit bijection lambda_m: E(P_m) -> {1,...,4m} that is balanced and satisfies Psi(P_m, lambda_m) = (m-1) c^2 - (m-2) d. For every m >= 3, P_m is the Hasse diagram of the face lattice of the convex m-gon (finite, bounded, simple, transitively reduced, graded of rank 3, bipartite, Eulerian, thin, shellable, planar, and polytopal, with a unique rising and unique falling path in every proper rank-2 interval), and [d] Psi(P_m, lambda_m) = -(m-2) < 0. (For m = 2, P_2 is not a lattice and gives Psi(P_2, lambda_2) = c^2.) We also exhibit an explicit bijective balanced linear labeling of the rank-4 Boolean lattice B_4 = P_3 x B_1, the face lattice of the tetrahedron (16 vertices, 32 edges, 24 maximal paths), with Psi = 5 c^3 - 2 cd - 2 dc, simultaneously negative on both cd and dc, and with every rank-3 interval equal to 2 c^2 - d. Second (Theorem 1.2), for every finite nontrivial bounded acyclic digraph G with a balanced linear edge labeling (simple or multigraph, graded or non-graded, under either strict order with no equal consecutive labels or weak order <= vs >) having N_3 = 2k >= 2 paths of length 3 from 0hat to 1hat, an infinite-descent argument forces #(ab) = #(ba) >= 1; writing [Psi(G)]_2 = a c^2 + b d, we obtain a >= 0 and a + b >= 1 (equivalently b >= 2 - k), sharp for every k >= 1. Over all finite nontrivial bounded balanced linearly labeled acyclic digraphs, the exact set of realizable degree-2 pairs (a, b) is S_2 = {(0, 0)} union {(a, b) in Z^2: a >= 0, a + b >= 1}. Third (Theorem 1.3), the global minimum label-alphabet size required for [d] Psi(G) < 0 is exactly |Lambda| = 5 under strict linear order with no equal consecutive labels (for |Lambda| <= 4, every such digraph satisfies [d] Psi(G) >= 0), and exactly |Lambda| = 3 under weak linear order <= vs >, or under the dual weak convention < vs >= (for |Lambda| <= 2, every such digraph satisfies [d] Psi(G) >= 0). All thresholds are achieved on P_3. Fourth (Theorem 1.4), introducing normalized simple order-preserving left and right c-multiplication operators L_c^s and R_c^s and combining them with Ehrenborg and Readdy's d-concatenation operator (with disjoint order-preserving label ranges), we prove an exact all-degree sign dichotomy: a cd-monomial w in {c, d}* of degree n >= 0 satisfies [w] Psi(G) >= 0 for all finite nontrivial bounded balanced linearly labeled acyclic digraphs G if and only if w = c^n. For every w != c^n and every m >= 2, an explicit finite bounded graded digraph G_{w,m} with distinct labels satisfies Psi(G_{w,m}) = (m-1) what - (m-2) w, where what replaces the first d in w by c^2; whenever w = c^i d c^j contains a single d, G_{w,m} is simple, graded, bipartite, transitively reduced, and distinctly labeled. Fifth (Theorem 1.5), in degrees n in {0, 1, 2, 3}, the closed convex cone K_n generated by {[Psi(G)]_n} equals the entire ab-non-negative slice A_n = R_{>=0}<a,b>_n cap R<c,d>_n. Sixth (Theorem 1.6), we prove [d] Psi(G) >= 0 for every balanced 4-vertex rank-3 multigraph (via Chebyshev's sum inequality) and [d] Psi(K_{2,k}, lambda) in 2 Z_{>=0} for every balanced complete bipartite rank-3 poset K_{2,k} (and dually K_{k,2}) with even k >= 2; consequently, up to directed graph isomorphism, P_3 (8 vertices, 12 edges) is the unique graded simple rank-3 acyclic digraph on the minimum number of vertices admitting a balanced linear edge labeling with [d] Psi < 0. All six theorems are proved analytically in this manuscript, including self-contained proofs of the c-multiplication, d-concatenation, and parallel-union lemmas. Companion verification artifacts (external to the LaTeX document) include an exact zero-float integer Python script, a 10-test pytest -W error suite, a 50-digit mpmath numerical cross-check (solely for floating-point consistency of exact rational ratios, not a proof of exactness), and 35 Pure-Init Lean 4.36.0 declarations (axioms contained in {propext, Classical.choice, Quot.sound}) covering selected algebraic identities, the P_m labeling formulas, the rank-3 descent obstruction, the alphabet lemmas, the low-degree cone decompositions, the Chebyshev and K_{2,k} identities, and the finite P_3 and B_4 witnesses.

## Full Text

AIRR.SCIENCE · ARR-2026-6KRWZFRSRS9YK8GE v1 [Mathematics] 19 Dec 2026


                                                                        Complete Refutation and Exact Extremal Structure of
                                                                        the cd-Index Conjecture for Balanced Linearly Labeled
                                                                                                           Acyclic Digraphs

                                                                                                                   Lluis Eriksson

                                                                                                                   December 2026


                                                                                                                       Abstract
                                                                              Ehrenborg and Readdy (Bruhat and balanced graphs, arXiv:1304.1169v2, Conjecture 8.4) con-
                                                                          jectured that the non-homogeneous cd-index Ψ(G, λ) of every nontrivial bounded acyclic digraph
                                                                          G (multiple edges allowed) equipped with a balanced linear edge labeling λ has non-negative inte-
                                                                          ger coecients. We unconditionally refute this conjecture and establish exact extremal, alphabet,
                                                                          monomial, low-degree cone, and small-rank positive boundary results across six theorems.
                                                                              First (Theorem 1.1), for every integer m ≥ 2, we dene a combinatorial rank-3 bounded
                                                                          poset Pm (2m + 2 vertices, 4m edges, middle incidence graph C2m for m ≥ 3 and K2,2 for
                                                                                                                                ∼
                                                                          m = 2) and an explicit bijection λm : E(Pm ) −        → {1, . . . , 4m} that is balanced and satises
                                                                          Ψ(Pm , λm ) = (m − 1)c − (m − 2)d. For every m ≥ 3, Pm is the Hasse diagram of the face lattice
                                                                                                  2

                                                                          of the convex m-gon (nite, bounded, simple, transitively reduced, graded of rank 3, bipartite,
                                                                          Eulerian, thin, shellable, planar, and polytopal, with a unique rising and unique falling path in
                                                                          every proper rank-2 interval), and [d]Ψ(Pm , λm ) = −(m − 2) < 0. (For m = 2, P2 is not a lattice
                                                                          and gives Ψ(P2 , λ2 ) = c2 .) We also exhibit an explicit bijective balanced linear labeling of the
                                                                          rank-4 Boolean lattice B4 ∼  = P3 × B1 , the face lattice of the tetrahedron (16 vertices, 32 edges,
                                                                          24 maximal paths), with Ψ = 5c3 − 2cd − 2dc, simultaneously negative on both cd and dc, and
                                                                          with every rank-3 interval equal to 2c2 − d.
                                                                              Second (Theorem 1.2), for every nite nontrivial bounded acyclic digraph G with a balanced
                                                                          linear edge labeling (simple or multigraph, graded or non-graded, under either strict order with
                                                                          no equal consecutive labels or weak order ≤ vs. >) having N3 = 2k ≥ 2 paths of length 3 from
                                                                          0̂ to 1̂, an innite-descent argument forces #(ab) = #(ba) ≥ 1; writing [Ψ(G)]2 = ac2 + bd,
                                                                          we obtain a ≥ 0 and a + b ≥ 1 (equivalently b ≥ 2 − k), sharp for every k ≥ 1. Over all nite
                                                                          nontrivial bounded balanced linearly labeled acyclic digraphs, the exact set of realizable degree-2
                                                                          pairs (a, b) is S2 = {(0, 0)} ∪ {(a, b) ∈ Z2 : a ≥ 0, a + b ≥ 1}.
                                                                              Third (Theorem 1.3), the global minimum label-alphabet size required for [d]Ψ(G) < 0 is
                                                                          exactly |Λ| = 5 under strict linear order with no equal consecutive labels (for |Λ| ≤ 4, every such
                                                                          digraph satises [d]Ψ(G) ≥ 0), and exactly |Λ| = 3 under weak linear order ≤ vs. >, or under
                                                                          the dual weak convention < vs. ≥ (for |Λ| ≤ 2, every such digraph satises [d]Ψ(G) ≥ 0). All
                                                                          thresholds are achieved on P3 .
                                                                              Fourth (Theorem 1.4), introducing normalized simple order-preserving left and right c-
                                                                          multiplication operators Lsc and Rcs and combining them with Ehrenborg and Readdy's d-
                                                                          concatenation operator ⊙d (with disjoint order-preserving label ranges), we prove an exact all-
                                                                          degree sign dichotomy: a cd-monomial w ∈ {c, d}∗ of degree n ≥ 0 satises [w]Ψ(G) ≥ 0 for all
                                                                          nite nontrivial bounded balanced linearly labeled acyclic digraphs G if and only if w = cn . For
                                                                          every w ̸= cn and every m ≥ 2, an explicit nite bounded graded digraph Gw,m with distinct
                                                                          labels satises Ψ(Gw,m ) = (m − 1)wb − (m − 2)w, where wb replaces the rst d in w by c2 ; when-
                                                                          ever w = ci dcj contains a single d, Gw,m is simple, graded, bipartite, transitively reduced, and
                                                                          distinctly labeled.
                                                                              Fifth (Theorem 1.5), in degrees n ∈ {0, 1, 2, 3}, the closed convex cone Kn generated by
                                                                          {[Ψ(G)]n } equals the entire ab-non-negative slice An = R≥0 ⟨a, b⟩n ∩ R⟨c, d⟩n .
                                                                              Sixth (Theorem 1.6), we prove [d]Ψ(G) ≥ 0 for every balanced 4-vertex rank-3 multigraph
                                                                          (via Chebyshev's sum inequality) and [d]Ψ(K2,k , λ) ∈ 2Z≥0 for every balanced complete bipar-
                                                                          tite rank-3 poset K2,k (and dually Kk,2 ) with even k ≥ 2; consequently, up to directed graph


                                                                                                                           1


      isomorphism, P3 (8 vertices, 12 edges) is the unique graded simple rank-3 acyclic digraph on the
      minimum number of vertices admitting a balanced linear edge labeling with [d]Ψ < 0.
          All six theorems are proved analytically in this manuscript, including self-contained proofs of
      the c-multiplication, d-concatenation, and parallel-union lemmas. Companion verication arti-
      facts (external to this LaTeX document) are reported in Appendix A: an exact zero-oat integer
      Python script, a 10-test pytest -W error suite, a 50-digit mpmath numerical cross-check (solely
      for oating-point consistency of exact rational ratios, not a proof of exactness), and 35 Pure-
      Init Lean 4.36.0 declarations covering selected algebraic identities, the Pm labeling formulas,
      the rank-3 descent obstruction, the alphabet lemmas, the low-degree cone decompositions, the
      Chebyshev and K2,k identities, and the nite P3 and B4 witnesses.


1 Introduction and Main Results
The cd-index is a central invariant of chain enumeration in Eulerian posets, convex polytopes,
and regular CW-spheres [1, 6, 5]. In their study of Bruhat graphs of Coxeter groups, Billera and
Brenti [2] generalized the invariant to a non-homogeneous complete cd-index ψu,v (c, d) for Bruhat
intervals [u, v] and conjectured that all of its coecients are non-negative (Conjecture 6.1 of [2];
partial positivity for monomials dci dcj was obtained by Fan and He [4]).
     Ehrenborg and Readdy [3] (arXiv:1304.1169v2, titled Balanced and Bruhat graphs in the
manuscript and Bruhat and balanced graphs on arXiv) placed the complete cd-index into a broader
graph-theoretic setting. Let G = (V, E) be a directed, acyclic, locally nite graph with multiple
edges allowed. Acyclicity induces a partial order x ≤ y whenever there is a directed path from x to
y , and the interval [x, y] is the nite vertex-induced subgraph on {z ∈ V : x ≤ z ≤ y}. Throughout
this paper, all bounded digraphs are assumed nontrivial (|V | ≥ 2), with unique minimum vertex 0̂
and unique maximum vertex 1̂ satisfying 0̂ < 1̂, and every indexed interval [x, y] has x < y . A nite
bounded acyclic digraph is called graded of rank r if there is a rank function ρ : V → {0, . . . , r} with
ρ(0̂) = 0, ρ(1̂) = r, and ρ(head(e)) = ρ(tail(e)) + 1 for every directed edge e ∈ E (so shortcut edges
such as 0̂ → 1̂ are excluded when r ≥ 2).
     Given a set Λ with a binary relation ∼ and an edge labeling λ : E → Λ, each directed path
p = (e1 , . . . , eℓ ) of length ℓ ≥ 1 receives a descent word u(p) = u1 · · · uℓ−1 in the non-commuting
variables a, b of degree 1, dened by
                                             a if λ(ei ) ∼ λ(ei+1 ),
                                            (
                                       ui =
                                             b if λ(ei ) ̸∼ λ(ei+1 ).

A path p is rising if u(p) = aℓ−1 and falling if u(p) = bℓ−1 (every length-       P 1 path is vacuously
both rising and falling). For x < y , the ab-index of [x, y] is Ψ([x, y]) = p u(p), summed over
all directed paths p from x to y , and we write Ψ(G, λ) := Ψ([0̂, 1̂]). Setting c = a + b (degree 1)
and d = ab + ba (degree 2), Theorem 4.7 and Denition 4.8 of [3] establish that a labeled acyclic
digraph G is balanced, meaning that for every interval [x, y] (x < y ) and every integer k ≥ 0 the
number of rising paths of length k from x to y equals the number of falling paths of length k from
x to y , if and only if Ψ([x, y]) ∈ Z⟨c, d⟩ for every x < y .
    In Section 8 of [3], an edge labeling is called linear if (Λ, ∼) is a linear order. When labels may
repeat, one must distinguish carefully between the comparison conventions:
    Strict linear order (no equal consecutive labels): λ(ei ) ̸= λ(ei+1 ) whenever head(ei ) =
     tail(ei+1 ), and ui = a i λ(ei ) < λ(ei+1 ) (so ui = b i λ(ei ) > λ(ei+1 )). Whenever all edge
      labels are pairwise distinct, this coincides identically with weak linear order.
    Weak linear order (≤ vs. >): arbitrary repeated labels are allowed, and ui = a i λ(ei ) ≤
     λ(ei+1 ) (so ui = b i λ(ei ) > λ(ei+1 )).

    Dual weak linear order (< vs. ≥): arbitrary repeated labels are allowed, and ui = a i
     λ(ei ) < λ(ei+1 ) (so ui = b i λ(ei ) ≥ λ(ei+1 )). Reversing the order on Λ alone while keeping
     ≤ as the rising relation leaves equal labels classied as a; to interchange a ↔ b identically

                                                      2


       (and hence swap rising and falling paths), one must both reverse the order on Λ and switch
       from (≤ vs. >) to (< vs. ≥). On a nite alphabet {0, . . . , q − 1}, setting λ′ (e) = q − 1 − λ(e)
       gives λ′ (e) < λ′ (f ) ⇐⇒ λ(e) > λ(f ), complementing every descent word and leaving both c
       and d invariant.
Theorem 8.1 of [3] constructs, for every nonzero cd-polynomial u with non-negative coecients, a
bounded balanced linearly labeled acyclic digraph G with Ψ(G) = u, using two closure operations:
Lemma 8.2 (d-concatenation, Ψ(H) = Ψ(G1 )dΨ(G2 )) and Lemma 8.3 (parallel union, Ψ(H) =
Ψ(G1 ) + Ψ(G2 )). They then state:
Conjecture 8.4 of [3]. The cd-index of a bounded labeled acyclic digraph G with a balanced linear
edge labeling is non-negative.
   We completely resolve this conjecture in the negative and characterize the exact behavior of the
coecients, alphabets, monomials, low-degree cones, and small-rank positive boundaries.
Theorem 1.1 (Innite polygon family and counterexamples). For every integer m ≥ 2, let Pm be
the directed acyclic graph with vertices {0̂, 1̂} ∪ {a0 , . . . , am−1 } ∪ {b0 , . . . , bm−1 } (2m + 2 vertices)
and directed edges (0̂, ai ), (bi , 1̂), (ai , bi ), and (ai , b(i+1) mod m ) for 0 ≤ i < m (4m edges). Dene
λm : E(Pm ) → {1, . . . , 4m} by
                    (
                        4(m − i) − 3   (0 ≤ i ≤ m − 2),
  λm (0̂, ai ) =                                                     λm (bj , 1̂) = 4(m − j) − 1    (0 ≤ j ≤ m − 1),
                        2              (i = m − 1),
                    (                                                               (
                        4(m − i) − 2   (0 ≤ i ≤ m − 2),                              4(m − i) − 4    (0 ≤ i ≤ m − 2),
  λm (ai , bi ) =                                         λm (ai , b(i+1) mod m ) =
                        4m             (i = m − 1),                                  1               (i = m − 1).

Then:
   1. For every m ≥ 2, Pm is nite, bounded, simple, transitively reduced, graded of rank 3, bipartite,
      and planar (as an undirected graph); λm is a bijection onto {1, . . . , 4m} (so strict and weak
      linear orders coincide on every path). For m = 2, P2 has middle incidence graph K2,2 and is
      not a lattice (a0 ∨ a1 does not exist). For every m ≥ 3, Pm is the Hasse diagram of the face
      lattice of the convex m-gon (in particular, Eulerian, thin, shellable, and polytopal).
   2. For every m ≥ 2, λm is balanced, and every proper rank-2 interval has exactly one rising and
      one falling path (with cd-index c).
   3. For every m ≥ 2, the cd-index of (Pm , λm ) is

                                            Ψ(Pm , λm ) = (m − 1)c2 − (m − 2)d.

In particular, for every m ≥ 3, [d]Ψ(Pm , λm ) = −(m − 2) < 0, unconditionally refuting Conjec-
ture 8.4 of [3] and sending [d]Ψ to −∞ as m → ∞.
Remark 1.1     (Rank-4 tetrahedron witness). The failure is not conned to rank 3. Since P3 ∼= B3 ,
the product B4 ∼ = P3 × B1 is the Hasse diagram of the face lattice of the tetrahedron (3-simplex:
4 vertices, 6 edges, 4 facets; 16 poset elements, 32 Hasse edges, 24 maximal paths, simple, graded
of rank 4, bipartite, Eulerian, and 3-polytopal). It admits the bijective balanced linear labeling
              ∼
              → {0, . . . , 31} given explicitly in Table 1, whose cd-index is
λtet : E(B4 ) −

                                            Ψ(B4 , λtet ) = 5c3 − 2cd − 2dc,

which is simultaneously negative on both cd and dc. Moreover, every one of the 8 rank-3 intervals
of (B4 , λtet ) has cd-index 2c2 − d.


                                                             3


Remark 1.2       (Relation to the Billera and Brenti conjecture). Theorem 1.1 refutes Conjecture 8.4
of [3], which drops the Bruhat-graph requirement and asks for non-negativity across all balanced
linear edge labelings. Our labelings on Pm (m ≥ 3) have m − 1 ≥ 2 rising paths of length 3 in
[0̂, 1̂] and therefore are not R-labelings on the top interval (nor reection-order labelings of Bruhat
graphs). Thus these examples do not apply to the Billera and Brenti conjecture (Conjecture 8.5 of
[3], Conjecture 6.1 of [2]) for Bruhat intervals of Coxeter groups; we make no claim here regarding
the external status of Conjecture 8.5.
Theorem 1.2 (Universal sharp lower bound and exact degree-2 realizability). Let G be any nite
bounded acyclic digraph with a balanced linear edge labeling (simple or multigraph, graded or non-
graded, under either strict linear order with no equal consecutive labels or weak linear order ≤ vs.
>). Write [Ψ(G)]2 = ac2 + bd for the homogeneous degree-2 component and let N3 be the number of
directed paths of length 3 from 0̂ to 1̂. Then:
  1. N3 = 2k is even, with k = #(aa) + #(ab) and a = #(aa) = #(bb) ≥ 0, b = #(ab) − #(aa).
  2. If k ≥ 1, then #(ab) = #(ba) ≥ 1. Consequently, a + b ≥ 1, or equivalently
                                                             N3
                                            b≥2−k =2−           .
                                                             2
     This lower bound is sharp for every integer k ≥ 1 (attained by d for k = 1 and by (Pk , λk ) for
     k ≥ 2).

  3. Over all nite bounded balanced linearly labeled acyclic digraphs (multiple edges allowed), the
     exact set of integer pairs (a, b) ∈ Z2 realized as [Ψ(G)]2 = ac2 + bd is

                              S2 = {(0, 0)} ∪ {(a, b) ∈ Z2 : a ≥ 0, a + b ≥ 1}.

Theorem 1.3    (Exact global minimum alphabet size for degree-2 negativity). Let G be any nite
bounded acyclic digraph with a balanced linear edge labeling λ : E(G) → Λ.
  1. Strict linear order (no equal consecutive labels): if |Λ| ≤ 4, then [d]Ψ(G, λ) ≥ 0. This bound
     is sharp: at |Λ| = 5, P3 admits a balanced strict linear labeling with values in {0, 1, 2, 3, 4} and
     Ψ(P3 ) = 2c2 − d.

  2. Weak linear order (≤ vs. >, or dually < vs. ≥): if |Λ| ≤ 2, then [d]Ψ(G, λ) ≥ 0. This bound
     is sharp: at |Λ| = 3, P3 admits a balanced weak linear labeling with values in {0, 1, 2} and
     Ψ(P3 ) = 2c2 − d.

Theorem 1.4      (Exact all-degree monomial sign dichotomy). Let w ∈ {c, d}∗ be a cd-monomial of
degree n ≥ 0. The coecient [w]Ψ(G, λ) is non-negative for every nite bounded balanced linearly
labeled acyclic digraph G (multiple edges allowed) if and only if w = cn . More precisely:
  1. For every n ≥ 0 and every such G, [cn ]Ψ(G, λ) = [an ]Ψ(G, λ) = [bn ]Ψ(G, λ) ≥ 0.
  2. For every w ̸= cn (so n ≥ 2 and w contains at least one d) and every integer m ≥ 2, there
     exists a nite bounded graded acyclic digraph Gw,m with a bijective balanced linear edge labeling
     such that
                                    Ψ(Gw,m ) = (m − 1)w
                                                      b − (m − 2)w,
     where wb is obtained from w by replacing the rst occurrence of d with c2 . In particular,
     [w]Ψ(Gw,m ) = −(m − 2) → −∞ as m → ∞.

  3. Whenever w = ci dcj contains exactly one d (i, j ≥ 0), the digraph Gw,m is simple, graded of
     rank i + j + 3, bipartite, transitively reduced, and bijectively labeled.


                                                   4


Theorem 1.5 (Exact cone characterization in degrees 0, 1, 2, 3). For each integer n ≥ 0, let
Kn ⊆ R⟨c, d⟩n denote the closure of the convex cone spanned by {[Ψ(G, λ)]n } over all nite bounded
balanced linearly labeled acyclic digraphs G, and let

                                         An := R≥0 ⟨a, b⟩n ∩ R⟨c, d⟩n .

Then Kn = An for every n ∈ {0, 1, 2, 3}. Explicitly:

                  A2 = cone{c2 − d, d},            A3 = cone{c3 − dc, c3 − cd, cd, dc}.

Theorem 1.6      (Sharp positive boundaries and minimum-vertex graph classication). For balanced
linear edge labelings (strict with no equal consecutive labels, or weak ≤ vs. >):
   1. Every nite 4-vertex rank-3 balanced multigraph (0̂ → a → b → 1̂ with arbitrary parallel
      multiplicities d1 , d2 , d3 ≥ 1) satises [d]Ψ(G, λ) ≥ 0. In fact, #(aa) ≤ d1 d2 d3 /4.
   2. Every complete bipartite rank-3 poset K2,k (2 atoms, k coatoms, k ≥ 2 even) and, by duality,
      every Kk,2 satises [d]Ψ(K2,k , λ) ∈ 2Z≥0 . (No balanced labeling exists for odd k.)
   3. Consequently, up to directed graph isomorphism, P3 (8 vertices, 12 edges) is the unique graded
      simple rank-3 acyclic digraph on the minimum number of vertices admitting a balanced linear
      edge labeling with [d]Ψ < 0.

2 The Polygon Family and Rank-4 Tetrahedron Witness
Proof of Theorem 1.1. Fix m ≥ 2. By denition, Pm is nite (2m + 2 vertices, 4m edges), bounded,
simple, transitively reduced, graded of rank 3 (with ρ(0̂) = 0, ρ(ai ) = 1, ρ(bj ) = 2, ρ(1̂) = 3),
bipartite, and planar as an undirected graph (the middle incidence graph is the even cycle C2m ).
For m = 2, the middle graph is K2,2 ∼    = C4 , and both b0 and b1 are minimal upper bounds of {a0 , a1 },
so P2 is not a lattice. For every m ≥ 3, Pm is the Hasse diagram of the face lattice of a convex
m-gon: 0̂ is the empty face, a0 , . . . , am−1 are vertices, b0 , . . . , bm−1 are edges joining consecutive
vertices in cyclic order, and 1̂ is the 2-cell; hence it is Eulerian, thin, shellable, and polytopal.
    Bijectivity onto {1, . . . , 4m}. Inspecting the explicit formulas modulo 4:
     λm (bj , 1̂) = 4(m − j) − 1 ≡ 3 (mod 4) ranges bijectively over {3, 7, . . . , 4m − 1} (m values).

     For 0 ≤ i ≤ m − 2, λm (0̂, ai ) = 4(m − i) − 3 ≡ 1 (mod 4) covers {5, 9, . . . , 4m − 3} (m − 1
      values; {5} when m = 2), while λm (0̂, am−1 ) = 2.
     For 0 ≤ i ≤ m − 2, λm (ai , bi ) = 4(m − i) − 2 ≡ 2 (mod 4) covers {6, 10, . . . , 4m − 2} (m − 1
      values; {6} when m = 2), while λm (am−1 , bm−1 ) = 4m.
     For 0 ≤ i ≤ m − 2, λm (ai , bi+1 ) = 4(m − i) − 4 ≡ 0 (mod 4) covers {4, 8, . . . , 4m − 4} (m − 1
      values; {4} when m = 2), while λm (am−1 , b0 ) = 1.
The four sets partition {1, . . . , 4m} pairwise disjointly: the congruence class 1 (mod 4) is {1} ∪
{5, 9, . . . , 4m − 3}, class 2 (mod 4) is {2} ∪ {6, 10, . . . , 4m − 2}, class 3 (mod 4) is {3, 7, . . . , 4m − 1},
and class 0 (mod 4) is {4, 8, . . . , 4m − 4} ∪ {4m}. Since all 4m edge labels are distinct, strict and
weak linear orders agree on every pair of consecutive edges.
    Descent words of all 2m maximal paths. For each 0 ≤ i ≤ m − 2:
                               4(m−i)−3       4(m−i)−2       4(m−i)−1
                             0̂ −−−−−−→ ai −−−−−−→ bi −−−−−−→ 1̂ :            word aa,
                             4(m−i)−3       4(m−i)−4         4(m−i)−5
                          0̂ −−−−−−→ ai −−−−−−→ bi+1 −−−−−−→ 1̂ :             word bb.


                                                         5


For i = m − 1 (noting λm (bm−1 , 1̂) = 3 and λm (b0 , 1̂) = 4m − 1):
                                      2
                                    − am−1 −−→ bm−1 →
                                 0̂ →
                                                     4m
                                                    − 1̂ :
                                                               3
                                                                           word ab,
                                  0̂ →
                                      2              1    4m−1
                                            − b0 −−−−→ 1̂ :
                                     − am−1 →                              word ba.
(When m = 2, the range 0 ≤ i ≤ m − 2 is {0} and 4(2 − 0) − 5 = 3 = λ2 (b1 , 1̂), so all inequalities
hold for m = 2 as well.)
      Balance of every interval. Length-1 intervals are vacuously balanced. For each atom interval
[ai , 1̂] (0 ≤ i ≤ m − 2), the two paths end in a (via bi ) and b (via bi+1 ); for [am−1 , 1̂], the two paths
end in b (via bm−1 ) and a (via b0 ). For each coatom interval [0̂, bj ]:
    j = 0: path through a0 starts with a, path through am−1 starts with b;

    1 ≤ j ≤ m − 2: path through aj starts with a, path through aj−1 starts with b;

    j = m − 1: path through am−1 starts with a, path through am−2 starts with b.
Hence every proper rank-2 interval has ab-index a + b = c (one rising path and one falling path).
On the full interval [0̂, 1̂], all 2m paths have length 3, with exactly m − 1 paths of type aa, m − 1
of type bb, 1 of type ab, and 1 of type ba. Therefore λm is balanced and
               Ψ(Pm , λm ) = (m − 1)(aa + bb) + (ab + ba) = (m − 1)c2 − (m − 2)d,

since c2 = aa + ab + ba + bb and d = ab + ba. For m ≥ 3, the coecient of d is −(m − 2) < 0.
    Figure 1 displays the balanced labeling λ3 on the minimum-vertex graded simple rank-3 coun-
terexample P3 (with labels {1, . . . , 12} and Ψ(P3 , λ3 ) = 2c2 − d). Note that when multiple edges
are allowed, smaller graded counterexamples exist on 6 vertices.

                                                          1̂

                                             11            7           3


                                   b0                     b1                    b2

                                 10                                              12
                                             8             6       4
                                                                       1
                                  a0                      a1                    a2

                                                 9         5           2


                                                          0̂

Figure 1: The bijectively balanced labeled face lattice (P3 , λ3 ) of the triangle (8 vertices, 12 edges,
labels {1, . . . , 12}). The six maximal paths give 9<10<11 (aa), 5<6<7 (aa), 9>8>7 (bb), 5>4>3
(bb), 2<12>3 (ab), and 2>1<11 (ba), so Ψ(P3 , λ3 ) = 2c2 − d.


3 Universal Degree-2 Bound, Realizability, and Minimum Alpha-
  bets
Proof of Theorem 1.2. Let G be a nite bounded acyclic digraph with a balanced linear edge labeling
λ : E(G) → Λ. Since [Ψ(G)]2 ∈ Z⟨c, d⟩2 by Theorem 4.7 of [3], writing [Ψ(G)]2 = ac2 + bd =
a(aa + bb) + (a + b)(ab + ba) gives

     a = #(aa) = #(bb) ≥ 0,               a + b = #(ab) = #(ba) ≥ 0,                  N3 = 2(a + (a + b)) = 2k

                                                          6


                                                                    ∼
Table 1: Explicit bijective balanced linear labeling λtet : E(B4 ) −→  {0, . . . , 31} on the face lattice
B4 = P3 × B1 of the tetrahedron (3-simplex: 0 bottom, {1, 2, 3, 8} rank-1 atoms, {4, 5, 6, 9, 10, 11}
   ∼
rank-2 faces, {7, 12, 13, 14} rank-3 coatoms, 15 top). All 65 nontrivial intervals (32 of rank 1, 24 of
rank 2 each with Ψ = c, 8 of rank 3 each with Ψ = 2c2 −d, and 1 of rank 4 with Ψ = 5c3 −2cd−2dc)
can be veried directly from this table.
                     Edge     Label      Edge      Label        Edge      Label   Edge      Label
                     (0, 1)    0         (8, 9)      28         (2, 6)     17      (0, 8)    30
                     (0, 2)    18       (8, 10)       1        (10, 14)    20      (1, 9)    31
                     (0, 3)    13       (8, 11)      23         (3, 6)     14     (2, 10)    19
                     (1, 4)    10       (9, 12)      27        (11, 14)    22     (3, 11)    24
                     (1, 5)     3       (9, 13)       2         (3, 4)     12     (4, 12)    11
                     (2, 5)     6      (10, 13)      29        (11, 12)    25     (5, 13)     5
                     (4, 7)    9       (12, 15)      26         (5, 7)      7     (6, 14)    15
                     (6, 7)    16      (14, 15)      21        (13, 15)     4     (7, 15)     8


with k = #(aa) + #(ab) ∈ Z≥0 . This establishes part (1).
    For part (2), assume k ≥ 1 and suppose for contradiction that #(ab) = #(ba) = 0. Thus every
length-3 path from 0̂ to 1̂ is either rising (aa) or falling (bb). Since k ≥ 1, there exists at least one
rising length-3 path p0 = (e1 , e2 , e3 ) from 0̂ to 1̂. We construct an innite sequence of rising length-3
paths pt = (e1(t) , e(t)
                     2 , e3 ) from 0̂ to 1̂ whose middle-edge labels strictly decrease in the nite image
                          (t)

λ(E(G)) ⊆ Λ:
   1. Given a rising length-3 path (e1 , e2 , e3 ) with head(e1 ) = u, the tail (e2 , e3 ) is a rising path of
      length 2 in [u, 1̂]. By balance of [u, 1̂], there exists a falling path (e′2 , e′3 ) of length 2 in [u, 1̂]
      (so λ(e′2 ) > λ(e′3 ) under both strict and weak conventions).
   2. Consider the length-3 path (e1 , e′2 , e′3 ) from 0̂ to 1̂. Its second letter is b. Because #(ab) =
      0, its rst letter must also be b, so λ(e1 ) > λ(e′2 ) (under strict order, λ(e1 ) ̸= λ(e′2 ) and
      ¬(λ(e1 ) < λ(e′2 )); under weak order, ¬(λ(e1 ) ≤ λ(e′2 ))).

   3. Let v = head(e′2 ). Then (e1 , e′2 ) is a falling path of length 2 in [0̂, v]. By balance of [0̂, v],
      there exists a rising path (e′′1 , e′′2 ) of length 2 in [0̂, v] (so λ(e′′1 ) < λ(e′′2 ) in strict mode, and
      λ(e′′1 ) ≤ λ(e′′2 ) in weak mode).

   4. Consider the length-3 path (e′′1 , e′′2 , e′3 ) from 0̂ to 1̂. Its rst letter is a. Because #(ab) = 0, its
      second letter must also be a, so λ(e′′2 ) < λ(e′3 ) (strict) or λ(e′′2 ) ≤ λ(e′3 ) (weak).
Combining these inequalities yields
                                    λ(e′′2 ) ≤ λ(e′3 ) < λ(e′2 ) < λ(e1 ) ≤ λ(e2 ),

so λ(e′′2 ) < λ(e2 ) strictly in both conventions! Repeating this step produces an innite strictly
descending chain of labels in the nite set λ(E(G)), a contradiction. Therefore #(ab) = a + b ≥ 1,
and since k = 2a + b, we obtain b = 2(a + b) − k ≥ 2 − k = 2 − N3 /2. Sharpness for k = 1 is attained
by d (via Lemma 8.2 of [3] applied to two single edges B1 , giving N3 = 2, a = 0, b = 1), and
sharpness for every k ≥ 2 is attained by (Pk , λk ) from Theorem 1.1 (N3 = 2k, a = k − 1, b = 2 − k).
   For part (3), parts (1) and (2) show every realizable degree-2 pair (a, b) lies in S2 . Conversely:
    (0, 0) is realized by the single edge B1 (Ψ(B1 ) = 1).

    If a = 0 and b ≥ 1, the parallel union (Lemma 8.3 of [3]) of b copies of the digraph Gd with
     Ψ(Gd ) = d realizes bd.

    If a ≥ 1 and s := a+b ≥ 1, take the parallel union of (Pa+1 , λa+1 ) (which has Ψ = ac2 −(a−1)d)
     with s − 1 ≥ 0 copies of Gd . The resulting balanced linearly labeled digraph has cd-index
     ac2 + (−(a − 1) + (s − 1))d = ac2 + bd.

                                                           7


Proof of Theorem 1.3. For part (1), assume strict linear order (no equal consecutive labels) and
|Λ| ≤ 4. Embed Λ order-preservingly into {0, 1, 2, 3}. Every rising length-3 path (e1 , e2 , e3 ) from
0̂ to 1̂ satises 0 ≤ λ(e1 ) < λ(e2 ) < λ(e3 ) ≤ 3, which forces λ(e1 ) ∈ {0, 1}. For each intermediate
vertex u ∈ V (G) \ {0̂, 1̂}, dene
                                      du := #{e1 : 0̂ → u with λ(e1 ) ≤ 1},

and let ru (resp. fu ) be the number of rising (resp. falling) length-2 paths from u to 1̂. Balance of
[u, 1̂] gives ru = fu . Every aa-path decomposes uniquely into an edge e1 : 0̂ → u with λ(e1 ) ≤ 1 and
a rising length-2 path (e2 , e3 ) from u to 1̂, so
                                                        X                 X
                                           #(aa) ≤              du ru =       du fu .
                                                         u                u

Conversely, take any edge e1 : 0̂ → u with λ(e1 ) ≤ 1 and any falling length-2 path (e2 , e3 ) from u
to 1̂. Because λ(e2 ) > λ(e3 ) ≥ 0, we have λ(e2 ) ≥ 1. Since λ(e1 ) ≤ 1 ≤ λ(e2 ) and consecutive
edges have distinct labels (λ(e1 ) ̸= λ(e2 )), it follows thatPλ(e1 ) < λ(e2 ). Thus (e1 , e2 , e3 ) is an ab-
path. Distinct pairs (e1 , (e2 , e3 )) yield distinct paths, so u du fu ≤ #(ab). Therefore [d]Ψ(G, λ) =
#(ab) − #(aa) ≥ 0.
    Sharpness at |Λ| = 5 is witnessed by P3 with labels in {0, 1, 2, 3, 4}:
                 (0̂, a0 ) : 0, (0̂, a1 ) : 4, (0̂, a2 ) : 2,        (b0 , 1̂) : 0, (b1 , 1̂) : 2, (b2 , 1̂) : 4,

                (a0 , b0 ) : 1, (a0 , b1 ) : 1, (a1 , b1 ) : 3, (a1 , b2 ) : 3, (a2 , b2 ) : 3, (a2 , b0 ) : 1.
No two consecutive edges share a label; every proper rank-2 interval has one rising and one falling
path; and the six length-3 paths give (0, 1, 0) (ab), (0, 1, 2) (aa), (4, 3, 2) (bb), (4, 3, 4) (ba), (2, 3, 4)
(aa), (2, 1, 0) (bb), so Ψ = 2c2 − d.
    For part (2), assume weak linear order (≤ vs. >) and |Λ| ≤ 2. Embed Λ into {0, 1}. A falling
length-3 path requires λ(e1 ) > λ(e2 ) > λ(e3 ), which is impossible in {0, 1}. Thus #(bb) = 0, so by
balance #(aa) = 0 and [d]Ψ(G, λ) = #(ab) ≥ 0. Under the dual weak convention (< vs. ≥) with
|Λ| ≤ 2, no strictly rising length-3 path exists, so #(aa) = 0 and [d]Ψ(G, λ) = #(ab) ≥ 0 by the
same argument.
    Sharpness at |Λ| = 3 for (≤ vs. >) is witnessed by P3 with labels in {0, 1, 2}:
                 (0̂, a0 ) : 2, (0̂, a1 ) : 2, (0̂, a2 ) : 0,        (b0 , 1̂) : 0, (b1 , 1̂) : 2, (b2 , 1̂) : 0,

                (a0 , b0 ) : 1, (a0 , b1 ) : 0, (a1 , b1 ) : 2, (a1 , b2 ) : 1, (a2 , b2 ) : 0, (a2 , b0 ) : 1.
Every proper rank-2 interval has one rising (≤) and one falling (>) path, and the six length-3
paths give (2, 1, 0) (bb), (2, 0, 2) (ba), (2, 2, 2) (aa), (2, 1, 0) (bb), (0, 0, 0) (aa), (0, 1, 0) (ab), so
Ψ = 2c2 − d. For the dual weak convention (< vs. ≥), the reected labeling λ′ (e) := 2 − λ(e)
complements every descent word (λ′ (e) < λ′ (f ) ⇐⇒ λ(e) > λ(f )), preserves balance on every
interval, and yields the identical cd-index 2c2 − d.

4 Simple c-Multiplication and Monomial Sign Dichotomy
We introduce two simple order-preserving operators that preserve balance, simplicity, grading, bi-
partiteness, transitive reduction, and distinctness of edge labels.
Lemma 4.1     (Simple left and right c-multiplication). Let G be a nite nontrivial bounded acyclic
digraph with a balanced linear edge labeling λ : E(G) → Λ having pairwise distinct labels. First apply
the order-preserving normalization
               λ(e) := 1 + #{f ∈ E(G) : λ(f ) < λ(e)} ∈ {1, . . . , K},                          K := |E(G)|,

which leaves every descent word and interval balance unchanged. Dene Lsc (G) as follows:

                                                                 8


    V (Lsc (G)) = {0̂′ , 0̂− , 0̂+ } ∪ (V (G) \ {0̂}), with bottom 0̂′ and top 1̂.
    Add edges (0̂′ , 0̂− ) with label 0 and (0̂′ , 0̂+ ) with label 2K + 2.
    For each edge e = (0̂, v) ∈ E(G), add (0̂− , v) with label 2λ(e) and (0̂+ , v) with label 2λ(e) + 1.
    For each edge e = (u, v) ∈ E(G) with u ̸= 0̂, keep (u, v) with label 2λ(e).
Then Lsc (G) is nite, nontrivial, bounded, acyclic, balanced, and has pairwise distinct labels in
{0, . . . , 2K + 2}, with
                                               Ψ(Lsc (G)) = c · Ψ(G).
Moreover, if G is simple (resp. graded, bipartite, transitively reduced), then so is Lsc (G). Because Lsc
normalizes its input labels prior to applying
                                     ∗       the formula, it can be iterated arbitrarily many times.
Dually, dening Rcs (G) := Lsc (G∗ ) (reversing all edges and the label order) yields Ψ(Rcs (G)) =
Ψ(G) · c with the same preservation properties.
Proof. Acyclicity and boundedness are immediate because 0̂′ has no incoming edges, 0̂− , 0̂+ have
only 0̂′ as predecessor, and every vertex of V (G) \ {0̂} is reachable from 0̂− and 0̂+ and reaches 1̂.
Labels are pairwise distinct because the values 2λ(e) are distinct even integers in {2, . . . , 2K}, the
values 2λ(e) + 1 are distinct odd integers in {3, . . . , 2K + 1}, and the two new edges take labels 0
and 2K + 2.
    Every directed path in Lsc (G) visits at most one of 0̂− , 0̂+ . For any two distinct edges e1 , e2 ∈
E(G), we have |λ(e1 ) − λ(e2 )| ≥ 1, so |2λ(e1 ) − 2λ(e2 )| ≥ 2; hence adding +1 to the rst edge of a
path leaving 0̂+ never alters the relative order between any two edges along that path. Therefore:
    Every interval [u, v] with u, v ∈ V (G) \ {0̂} is order-isomorphic (including relative label order)
     to [u, v] in G, hence balanced.
    Every interval [0̂σ , v] (σ ∈ {−, +}, v ∈ V (G) \ {0̂}) is order-isomorphic to [0̂, v] in G, hence
      balanced.
    The intervals [0̂′ , 0̂− ] and [0̂′ , 0̂+ ] each contain a single edge, hence are balanced.
    For every v ∈ V (G) \ {0̂}, every path from 0̂′ to v has the unique form ((0̂′ , 0̂− ), p̄− ) or
     ((0̂′ , 0̂+ ), p̄+ ), where p̄ ranges over all paths from 0̂ to v in G. Since 0 < 2λ(e1 ) and 2K + 2 >
     2λ(e1 ) + 1, the descent words are a · u(p̄) and b · u(p̄), respectively. Summing over all p̄ gives
                           ΨLsc (G) ([0̂′ , v]) = (a + b) ΨG ([0̂, v]) = c ΨG ([0̂, v]) ∈ Z⟨c, d⟩.

By Theorem 4.7 of [3], Lsc (G) is balanced, and taking v = 1̂ yields Ψ(Lsc (G)) = c Ψ(G). Simplicity is
preserved because (0̂− , v) and (0̂+ , v) have distinct tails; grading (with ρ(0̂′ ) = 0, ρ(0̂− ) = ρ(0̂+ ) = 1,
and old ranks shifted by +1), bipartiteness, and transitive reduction are preserved because each path
from 0̂ increases in length by exactly 1 without introducing shortcut edges. The dual statement for
Rcs (G) follows because reversing all edges and reversing the order on distinct labels reverses every
descent word and preserves balance, simplicity, grading, bipartiteness, transitive reduction, and
distinctness.
   For completeness, we recall and verify the two gluing operations of [3] (Lemmas 8.2 and 8.3),
keeping all labels pairwise distinct by normalizing each factor before combining:
    d-concatenation G1 ⊙d G2 (Lemma 8.2 of [3]): Normalize G1 to {1, . . . , K1 } and shift normal-
     ized G2 to {K1 + 1, . . . , K1 + K2 }. Take the disjoint union of G1 and G2 and add two parallel
     bridge edges h1 , h2 from 1̂1 to 0̂2 with labels 0 and K1 + K2 + 1. All internal intervals remain
     balanced, [1̂1 , 0̂2 ] has two length-1 edges (index 2), and for x ∈ G1 , y ∈ G2 every path splits as
     (p1 , hi , p2 ) contributing ΨG1 ([x, 1̂1 ]) · c (if y = 0̂2 , x < 1̂1 ), c · ΨG2 ([0̂2 , y]) (if x = 1̂1 , y > 0̂2 ),
     or ΨG1 ([x, 1̂1 ]) · (ba + ab) · ΨG2 ([0̂2 , y]) = ΨG1 ([x, 1̂1 ])dΨG2 ([0̂2 , y]) (if x < 1̂1 , y > 0̂2 ). All
     lie in Z⟨c, d⟩, so G1 ⊙d G2 is balanced with distinct labels and Ψ = Ψ(G1 )dΨ(G2 ) (including
     when G1 or G2 is B1 , Ψ(B1 ) = 1).

                                                            9


     Parallel union G1 ⊕ G2 (Lemma 8.3 of [3]): Normalize G1 to {1, . . . , K1 } and shift normalized
      G2 to {K1 + 1, . . . , K1 + K2 }, take their disjoint union, and identify 0̂1 = 0̂2 and 1̂1 = 1̂2 .
      Every proper interval lies inside one factor, and paths in [0̂, 1̂] partition into those of G1 and
      those of G2 , so G1 ⊕ G2 is balanced with distinct labels and Ψ(G1 ⊕ G2 ) = Ψ(G1 ) + Ψ(G2 ).
Proof of Theorem 1.4. For part (1), in the expansion of any cd-monomial w of degree n into ab-
words, each c = a + b contributes one a while each d = ab + ba contributes zero to an (every term
in d contains a b). By induction on w (formalized in Lean as expandCdCoeff_pureA_eq_one_iff),
the coecient of an in w is 1 if w = cn and 0 otherwise. Hence [cn ]Ψ(G, λ) = [an ]Ψ(G, λ) =
[bn ]Ψ(G, λ) ≥ 0.
    For parts (2) and (3), let w ∈ {c, d}∗ have degree n ≥ 2 and contain r ≥ 1 occurrences of d.
Factor w at its rst d:
     Case r = 1: w = ci dcj with i, j ≥ 0. Set Gw,m := (Lsc )i (Rcs )j (Pm , λm ) and w
                                                                                       b := ci+j+2 .
      By Theorem 1.1 and Lemma 4.1, Gw,m is nite, bounded, simple, graded of rank i + j + 3,
      bipartite, transitively reduced, balanced, distinctly labeled, and satises
                       Ψ(Gw,m ) = ci (m − 1)c2 − (m − 2)d cj = (m − 1)w
                                                         
                                                                      b − (m − 2)w.

     Case r ≥ 2: factor w = ci dcj dy with i, j ≥ 0 and y ∈ {c, d}∗ . By Theorem 8.1 of [3] (or
      recursively via B1 , Lsc , Rcs , and ⊙d ), there exists a nite bounded balanced linearly labeled
      graded digraph Gy with distinct labels and Ψ(Gy ) = y . Set
                       Gw,m := (Lsc )i (Rcs )j (Pm , λm ) ⊙d Gy ,       b := ci+j+2 dy.
                                                          
                                                                       w

      By Lemma 4.1 and Lemma 8.2 of [3] (after shifting the distinct labels of Gy above those of
      the left factor and adding minimal and maximal bridge labels µ1 , µ2 ), Gw,m is nite, bounded,
      graded, balanced, distinctly labeled, and satises
                   Ψ(Gw,m ) = (m − 1)ci+j+2 − (m − 2)ci dcj dy = (m − 1)w
                                                           
                                                                        b − (m − 2)w.


5 Exact Cone Characterization in Degrees 0, 1, 2, 3
Proof of Theorem 1.5. By Theorem 4.7 of [3], Ψ(G, λ) ∈ Z⟨c, d⟩, and every ab-coecient counts
paths and is therefore non-negative. Thus Kn ⊆ An for every n ≥ 0.
    Degrees 0 and 1. A0 = R≥0 · 1 (realized by B1 ) and A1 = R≥0 · c (realized by Lsc (B1 )).
    Degree 2. A polynomial αc2 + βd ∈ R⟨c, d⟩2 has ab-coecients [aa] = [bb] = α and [ab] =
[ba] = α + β , so A2 = cone{c2 − d, d}. The ray d lies in K2 (realized by B1 ⊙d B1 ), and
m−1 Ψ(Pm , λm ) = c − m−1 d → c − d as m → ∞, so c − d ∈ K2 . Hence K2 = A2 .
  1                 2   m−2       2                     2

    Degree 3. Write f = αc + βcd + γdc ∈ R⟨c, d⟩3 . Expanding c3 , cd = aab + aba + bab + bba,
                           3

and dc = aba + abb + baa + bab, the ab-coecients satisfy the four pairings
              x0 := [aaa] = [bbb] = α,                             x1 := [aab] = [bba] = α + β,
              x2 := [aba] = [bab] = α + β + γ,                     x3 := [abb] = [baa] = α + γ.

Thus f ∈ A3 if and only if x0 , x1 , x2 , x3 ≥ 0 and x0 + x2 = x1 + x3 . Set
                        R1 := c3 − dc,       R2 := c3 − cd,      R3 := cd,     R4 := dc,

whose (x0 , x1 , x2 , x3 ) vectors are (1, 1, 0, 0), (1, 0, 0, 1), (0, 1, 1, 0), and (0, 0, 1, 1), respectively. For
any x ≥ 0 with x0 + x2 = x1 + x3 :
     if x1 ≤ x0 , then x = x1 R1 + (x0 − x1 )R2 + 0 · R3 + x2 R4 ;

     if x1 > x0 , then x = x0 R1 + 0 · R2 + (x1 − x0 )R3 + x3 R4 (since x0 , x1 − x0 , x3 ≥ 0 and
      (x1 − x0 ) + x3 = x2 ).

                                                        10


All four coecients are non-negative in both cases (formalized in Lean as deg3_cone_complete).
Hence A3 = cone{R1 , R2 , R3 , R4 }. Finally, R3 , R4 ∈ K3 by Theorem 8.1 of [3], while Theorem 1.4
gives
        1     s                3  m−2                                1     s                3  m−2
       m−1 Ψ(Rc (Pm , λm )) = c − m−1 dc → R1 ,                     m−1 Ψ(Lc (Pm , λm )) = c − m−1 cd → R2 .

Hence R1 , R2 , R3 , R4 ∈ K3 , and therefore K3 = A3 .

6 Sharp Positive Boundaries
Proof of Theorem 1.6. Part (1): 4-vertex rank-3 multigraphs. Let G have vertices 0̂, a, b, 1̂ with par-
allel edge multiplicities d1 on (0̂, a), d2 on (a, b), and d3 on (b, 1̂), labeled by x1 , . . . , xd1 , y1 , . . . , yd2 ,
and z1 , . . . , zd3 , respectively. For each middle edge label ys (1 ≤ s ≤ d2 ), dene
                               Fs := #{i : xi ∼ ys },               Gs := #{j : ys ∼ zj },

where ∼ denotes < in strict mode (no equal consecutive labels) and ≤ in weak                P mode.PThen d1 −Fs =
#{i  : x i ∼
           ̸   y s } and  d3 − G s =    #{j   : y s ∼
                                                    ̸  z j }.  Balance   of [0̂, b] gives     s Fs =   s (d1 − Fs ), so
                     . Balance of         gives                       . Moreover,        is non-decreasing  in ys while
P                                               P
   F
  s s  =   d  d
             1 2  /2              [a, 1̂]             G
                                                    s s   =   d  d
                                                                2 3 /2               F s
Gs is non-increasing in ys , so for all s, t either (Fs ≤ Ft and Gt ≤ Gs ) or (Ft ≤ Fs and Gs ≤ Gt ).
By Chebyshev's sum inequality (formalized over N in Lean as chebyshev_int_sum),
                                       d2                d2          d2       d d d d
                                       X                X         X
                                                                                1 2   2 3   d2 N3
                    d2 · #(aa) = d2          Fs Gs ≤          Fs           Gs =     ·     =       ,
                                                                                2     2       4
                                       s=1              s=1          s=1

where N3 = d1 d2 d3 = 2(#(aa) + #(ab)). Dividing by d2 > 0 gives #(aa) ≤ N3 /4 = (#(aa) +
#(ab))/2, hence [d]Ψ(G, λ) = #(ab) − #(aa) ≥ 0.
      Part (2): Complete bipartite rank-3 posets K2,k . Let G have atoms a0 , a1 , coatoms b0 , . . . , bk−1 ,
and all 2k middle edges (ai , bj ). Write xi = λ(0̂, ai ), yij = λ(ai , bj ), and zj = λ(bj , 1̂). Balance of
[ai , 1̂] requires k to be even, with exactly k/2 rising and k/2 falling length-2 paths from each ai to
1̂. Balance of [0̂, bj ] requires that for each j , exactly one of x0 ∼ y0j and x1 ∼ y1j holds. Without
loss of generality assume x0 ≤ x1 (swapping a0 , a1 if needed). Partition {0, . . . , k − 1} into
                      T := {j : x0 ∼ y0j , x1 ̸∼ y1j },             U := {j : x0 ̸∼ y0j , x1 ∼ y1j }.

For each j , classify the pair of relations (y0j ∼ zj , y1j ∼ zj ) into the eight counts (a, b, c, d) on T
and (e, f, g, h) on U shown in Table 2, where R0 and R1 denote the numbers of rising length-2 sux
paths from a0 and a1 to 1̂, respectively. We claim f = 0. Indeed, if j ∈ U satises y0j ̸∼ zj and

Table 2: Case classication of the k coatoms of K2,k (with x0 ≤ x1 ). The symbol ∆ denotes the
contribution of coatom bj to (#ab + #ba) − (#aa + #bb) = 2[d]Ψ.
              Set     Count   y0j ∼ zj       y1j ∼ zj    Words (a0 , a1 )      ∆   Contributes to (R0 , R1 )
               T        a        yes           no             (aa, bb)        −2             (1, 0)
               T        b        no            yes            (ab, ba)        +2             (0, 1)
               T        c        yes           yes            (aa, ba)        0              (1, 1)
               T        d        no            no             (ab, bb)         0             (0, 0)
              U         e        yes           no             (ba, ab)        +2             (1, 0)
              U         f        no            yes            (bb, aa)        −2             (0, 1)
              U         g        yes           yes            (ba, aa)        0              (1, 1)
              U         h        no            no             (bb, ab)         0             (0, 0)

y1j ∼ zj , then under weak order x1 ≤ y1j ≤ zj < y0j < x0 , contradicting x0 ≤ x1 ; under strict order
x1 < y1j < zj < y0j < x0 , also contradicting x0 ≤ x1 . (Formalized in Lean as k2k_u_no_bb_aa.)

                                                              11


Atom balance gives R0 = R1 = k/2, so a + c + e + g = b + c + f + g , hence a + e = b + f = b, i.e.,
b − a = e. Summing ∆ over all coatoms yields

             2[d]Ψ(K2,k , λ) = 2(b − a + e − f ) = 4e =⇒ [d]Ψ(K2,k , λ) = 2e ∈ 2Z≥0 .

The claim for Kk,2 follows by duality G 7→ G∗ .
   Part (3): Uniqueness of the underlying graph P3 at minimum order. Let G be a graded simple
rank-3 balanced linearly labeled digraph with m atoms and k coatoms (|V (G)| = m + k + 2). Every
atom has even out-degree ≥ 2 and every coatom has even in-degree ≥ 2 (otherwise a rank-2 interval
has odd path count and cannot be balanced). Hence m ≥ 2 and k ≥ 2.
    m + k = 4: (m, k) = (2, 2) forces G ∼
                                         = K2,2 , which satises [d]Ψ ≥ 0 by part (2).

    m + k = 5: (m, k) ∈ {(2, 3), (3, 2)}. If m = 2, k = 3, every coatom must connect to both
     atoms, forcing each atom to have odd out-degree 3, impossible; dually (3, 2) is impossible.
    m + k = 6: (m, k) ∈ {(2, 4), (4, 2), (3, 3)}. For (2, 4), every coatom connects to both atoms,
     so G ∼
          = K2,4 and [d]Ψ ≥ 0 by part (2) (dually (4, 2)). For (3, 3), every atom and coatom has
     even degree in {2} (since degree ≤ 3), so the middle bipartite graph is 2-regular on 6 vertices,
     which is uniquely the 6-cycle C6 up to isomorphism (every component of a simple bipartite
     2-regular graph has at least 4 vertices). Hence G ∼ = P3 as a directed graph.


A Verication Architecture and Reproducibility Scope
All six theorems are proved analytically in Sections 2 to 6. This appendix records the scope of the
companion computational and formal verication artifacts (stored externally in the repository and
not independently executed inside the LaTeX document itself).

A.1 Exact Integer Verication Domain (scripts/verify_zero_float.py)
The script scripts/verify_zero_float.py uses integer and fractions.Fraction arithmetic with
zero oating-point literals, calls, or numeric/random imports (AST audit (0, 0, 0)). It deterministi-
cally writes certs/manifest.json covering the following nite domain:
  1. Polygon family Pm : exact check of acyclicity, boundedness, simplicity, distinctness of all 4m
     labels, balance on all vertex pairs and path lengths, and Ψ(Pm , λm ) = (m − 1)c2 − (m − 2)d
     for every integer m ∈ {2, 3, . . . , 20} (19 graphs; P2 is the non-lattice poset with middle graph
     K2,2 , and Pm for m ≥ 3 is the convex m-gon face lattice).

  2. Minimum-alphabet witnesses on P3 : strict order with |Λ| = 5 ({0, 1, 2, 3, 4}) and weak order
     (≤ vs. >) with |Λ| = 3 ({0, 1, 2}), both yielding Ψ = 2c2 − d.
  3. Rank-4 tetrahedron B4 ∼ = P3 × B1 : exact check of Table 1 (16 vertices, 32 edges, 32 distinct
     labels, all 256 ordered vertex pairs including the 65 nontrivial intervals), yielding Ψ = 5c3 −
     2cd − 2dc.

  4. Simple c-extensions: normalized (Lsc )i (Rcs )j (Pm ) for all i, j ≥ 0 with i+j ≤ 2 and m ∈ {2, 3, 4}
     (18 graphs), conrming simplicity, distinctness, balance, and exact Ψ.
  5. All-degree monomial families: normalized Gw,m for all 14 cd-monomials w ̸= cn of degree
     n ∈ {2, 3, 4, 5} (d, cd, dc, ccd, cdc, dcc, dd, cccd, ccdc, cdcc, dccc, cdd, dcd, ddc) at
     m ∈ {2, 3, 4} (42 graphs), conrming balance and Ψ = (m − 1)wb − (m − 2)w.

  6. Degree-2 realizability S2 : explicit balanced realizations for (0, 0) and every (a, b) with 0 ≤ a ≤ 4
     and 1 − a ≤ b ≤ 3 (26 graphs).


                                                   12


  7. Positive boundaries: deterministic balanced labelings of K2,k for k ∈ {2, 4, 6} at both e = 0
     and e = k/2 (6 graphs), conrming [d]Ψ = 2e, plus 3 balanced 4-vertex multigraphs conrming
     [d]Ψ ≥ 0.

  8. Exact basis matrices: cd-to-ab expansion matrices for all degrees 0 ≤ d ≤ 4.
    The script scripts/hp_check.py performs a 50-digit mpmath numerical cross-check of the ratio-
nal ratios −(m − 2)/(m − 1) along Pm (m = 2, . . . , 20), the bound b/k ≥ 2/k − 1, the Chebyshev
ratios #(aa)/N3 ≤ 1/4, and the tetrahedron ratios −2/5 (reported maximum discrepancy 0.0). This
script is solely a oating-point consistency check and does not serve as a proof of exactness. The
adversarial test suite tests/test_balanced_digraphs.py runs 10 tests under pytest -W error,
including negative controls rejecting cyclic graphs, unbalanced diamonds, and equal consecutive
labels in strict mode.

A.2 Lean 4.36.0 Pure-Init Formalization (lean/BalancedDigraph.lean)
The 35 audited declarations in lean/BalancedDigraph.lean are reported compiled under
Lean 4.36.0 with -DwarningAsError=true, zero Mathlib dependencies (Pure-Init), zero sorry,
zero native_decide, and zero trustCompiler, and rechecked by leanchecker fresh on both
BalancedDigraph and AuditAxioms. Axioms used across the 35 declarations are contained in
{propext, Classical.choice, Quot.sound} (with the union equal to that three-element set): specif-
ically, 3 declarations use no axioms, 3 use {propext}, 15 use {propext, Quot.sound}, and 14 use
{propext, Classical.choice, Quot.sound}.
    The exact scope of the Lean formalization is the verbatim list of 35 declarations audited in
lean/AuditAxioms.lean. The graph-theoretic operator constructions (Lsc , Rcs , ⊙d , and ⊕) are
proved analytically in Section 4 and tested on the nite domains in Appendix A.1, while their
underlying algebraic word identities, the Pm labeling formulas, the abstract rank-3 descent obstruc-
tion, the alphabet lemmas, the low-degree cone decompositions, the Chebyshev and K2,k identities,
and the nite P3 and B4 witnesses are formalized in Lean:
    No axioms (3): tetra_b4_distinct, tetra_b4_balanced, tetra_b4_ab_counts.

    {propext} (3): p3_strict_5_verified, p3_weak_3_verified, tetra_b4_cd_index_eq.

    {propext, Quot.sound} (15): expandCdCoeff_pureA_eq_one_iff, expandCdCoeff_allC_is_one,
     expandCdCoeff_hasD_is_zero, pm_cd_index_identity, pm_d_coeff_neg, expandCdCoeff_append,
     cd_replace_d_identity, pm_labels_distinct_families, no_pure_aa_bb_strict, no_pure_aa_bb_weak,
     weak_two_labels_no_falling, strict_four_labels_start_le_one, deg3_cone_complete, k2k_u_no_bb_aa,
     chebyshev_int_sum.

    {propext, Classical.choice, Quot.sound} (14): pmX_bounds, pmZ_bounds, pmYDiag_bounds, pmYOff_bounds,
     pm_path_aa, pm_path_bb, pm_path_ab, pm_path_ba, pm_atom_balanced, pm_coatom_balanced,
     pm_global_counts, strict_four_labels_ab_injection, deg2_realizability_decomp, k2k_d_coeff_exact.


References
[1] M. M. Bayer and A. Klapper, A new index for polytopes, Discrete Comput. Geom. 6 (1991), 33
    to 47.
[2] L. J. Billera and F. Brenti, Quasisymmetric functions and Kazhdan-Lusztig polynomials, Israel
    J. Math. 184 (2011), 317 to 348.
[3] R. Ehrenborg and M. Readdy, Bruhat and balanced graphs (manuscript title: Balanced and
    Bruhat graphs ), arXiv:1304.1169v2 [math.CO], submitted 3 April 2013, revised 24 September
    2019, 30 pp.
[4] N. J. Y. Fan and L. He, On the non-negativity of the complete cd-index, Discrete Math. 338
    (2015), 2037 to 2041.

                                                  13


[5] K. Karu, The cd-index of fans and posets, Compos. Math. 142 (2006), 701 to 718.
[6] R. P. Stanley, Flag f -vectors and the cd-index, Math. Z. 216 (1994), 483 to 499.


                                                 14
