# Exact Bondage Numbers, Non-Criticality, and Binary-Field Exclusivity for Projective Spaces PG(d,q), Affine Planes A_q, Biplanes, and Triplanes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/](https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/ARR-2026-50NMBM8HFX98FR60-v2.pdf](https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/ARR-2026-50NMBM8HFX98FR60-v2.pdf)
- **AIRR Identifier:** `ARR-2026-50NMBM8HFX98FR60` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Bondage number, Teschner conjecture, Vertex-critical domination, Projective spaces PG(d,q), Affine planes, Symmetric biplanes and triplanes, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.50/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202650nmbm8hfx98fr60.v2](https://n2t.net/ark:/77985/a1arr202650nmbm8hfx98fr60.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Bondage Numbers, Non-Criticality, and Binary-Field Exclusivity for Projective Spaces PG(d,q), Affine Planes A_q, Biplanes, and Triplanes. AIRR.SCIENCE, ARR-2026-50NMBM8HFX98FR60 (v2). https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/

```bibtex
@article{arr_2026_50nmbm8hfx98fr60,
  author  = {Lluis Eriksson},
  title   = {{Exact Bondage Numbers, Non-Criticality, and Binary-Field Exclusivity for Projective Spaces PG(d,q), Affine Planes A_q, Biplanes, and Triplanes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-50NMBM8HFX98FR60 (v2)},
  url     = {https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/},
}
```

## Abstract

Upgrades ARR-2026-50NMBM8HFX98FR60 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OV89UniversalDesignBondageDichotomies.lean, 57/57 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ov89.py, pytest -W error).

## Full Text

Exact Bondage Numbers, Non-Criticality, and
                                                                   Binary-Field Exclusivity for Projective Spaces PG(d, q),
                                                                         Affine Planes Aq , Biplanes, and Triplanes
AIRR.SCIENCE · ARR-2026-50NMBM8HFX98FR60 v2 [math.CO] 2026-12-08


                                                                                                               Lluis Eriksson
                                                                                                Independent Researcher, Östersund, Sweden
                                                                                                         editor@airr.science

                                                                                                            December 8, 2026


                                                                                                                  Abstract
                                                                         Teschner’s bondage conjecture asserts that every nonempty finite graph G satisfies b(G) ≤
                                                                      2 ∆(G), where b(G) is the minimum number of edges whose deletion strictly increases the
                                                                      3

                                                                     domination number γ(G) and ∆(G) is the maximum degree. Any graph failing γ-vertex-
                                                                     criticality (γ(G − x) = γ(G) − 1 for all x) at even one vertex x satisfies the isolating-vertex
                                                                     barrier b(G) ≤ deg(x) ≤ ∆(G) < 23 ∆(G).
                                                                         We establish exact domination numbers, complete γ-vertex-criticality dichotomies, and exact
                                                                     bondage numbers across four infinite parameter series of finite incidence geometries, together
                                                                     with a self-contained disproof of Teschner’s conjecture via the 14-vertex Fano non-incidence
                                                                     graph:
                                                                      1. All-(d, q) projective incidence graphs (Theorems 3.1 and 7.1): For every projective
                                                                         plane Πq (q ≥ 2, Desarguesian or non-Desarguesian), γ(I(Πq )) = γ(I(Πq ) − x) = 2q and
                                                                         b(I(Πq )) = q + 1 = ∆. For every d ≥ 3 and prime power q ≥ 2, γ(I(PG(d, q))) = 2(q + 1),
                                                                         I(PG(d, q)) is γ-vertex-critical if and only if (d, q) = (3, 2), and for every (d, q) ̸= (3, 2) we
                                                                                                                      d
                                                                                                                        −1
                                                                         prove the exact formula b(I(PG(d, q))) = qq−1     = ∆.
                                                                      2. All-(d, q) projective non-incidence graphs and self-contained Teschner counterex-
                                                                         ample (Theorems 4.2, 7.2(a), and 7.3): For every d ≥ 2 and prime power q ≥ 2,
                                                                         γ(I(PG(d, q))) = 2d, and I(PG(d, q)) is 2d-vertex-critical if and only if q = 2. For every
                                                                         q ≥ 3 and d ≥ 2, an exact Fq -rank-drop theorem yields γ(I(PG(d, q)) − x) = 2d and
                                                                         b(I(PG(d, q))) ≤ q d = ∆. At d = 2, for every projective plane Πq (q ≥ 3, Desarguesian or
                                                                         non-Desarguesian), #Dom4 (I(Πq )) = q 2 (q + 1)(q 2 + q + 1) and a single-and-double-edge
                                                                         kill-counting barrier proves the exact bondage number b(I(Πq )) = q 2 = ∆. Conversely, at
                                                                         q = 2 we give a self-contained proof that the 14-vertex Fano non-incidence graph I(PG(2, 2))
                                                                         (∆ = 4, γ = 4, #Dom4 = 98) is edge-transitive under GL(3, 2) and has exact bondage
                                                                         number b(I(PG(2, 2))) = 7 = 74 ∆ > 6 = 32 ∆. Within the class {I(Πq ), I(Πq ) : q ≥ 2} of
                                                                         all projective-plane incidence and non-incidence graphs, I(PG(2, 2)) is therefore the unique
                                                                         graph that is γ-vertex-critical or violates Teschner’s bound.
                                                                      3. All-order affine planes and strictly sub-∆ exact bondage (Theorems 5.1, 7.1(c),
                                                                         and 7.2(c)): For every finite affine plane Aq of order q ≥ 2 (Desarguesian or non-
                                                                         Desarguesian), γ(I(Aq )) = 2q − 1 with exact sub-∆ bondage b(I(Aq )) = q < q + 1 = ∆,
                                                                         while γ(I(Aq )) equals 3 (q = 2) or 4 (q ≥ 3) with exact sub-∆ bondage b(I(Aq )) = q 2 − q <
                                                                         q 2 − 1 = ∆. At q = 3, I(A3 ) exhibits strict half-vertex-criticality (γ − 1 = 3 under every
                                                                         point deletion, γ = 4 under every line deletion).
                                                                      4. Symmetric biplanes and triplanes (Theorems 6.2 and 7.2(b)): Every symmetric
                                                                         biplane (v, k, 2) with k ≥ 5 satisfies γ(I(D)) = γ(I(D) − x) = 4, #Dom4 (I(D)) = v2 ,
                                                                                                                                                                 

                                                                         and exact bondage b(I(D)) = v − k = ∆. Every symmetric triplane (v, k, 3) with k ≥ 7
                                                                                                                                                     |ℓ∗ |
                                                                         satisfies γ(I(D) − x) ≥ 5 and #Dom5 (I(D)) = 2 v2 − |ℓ|≥3 |ℓ|                 2 , forcing
                                                                                                                               P       P                
                                                                                                                                      2 −    |ℓ∗ |≥3
                                                                         b(I(D)) ≤ ∆ whenever D possesses at least one 2-point primal or dual line (a hypothesis
                                                                         that fails for PG(3, 2), where every line has 3 points).


                                                                                                                       1


      The abstract bipartite isolating-vertex barrier, universal degree-pair lemmas, all universal
      algebraic and kill-counting barrier theorems, a choice-free integer polynomial positivity engine,
      and concrete all-vertex non-criticality and exact bondage certificates are kernel-checked in
      zero-import Lean 4.36.0 (57/57 theorems audited, zero sorry, zero Classical.choice), and
      independently cross-checked across 19 finite geometries and 9 exact bondage certificates by a
      pure-integer AST (0,0,0) Python suite.


1    Introduction
For a nonempty finite simple graph G = (V, E), a subset D ⊆ V is a dominating set if every vertex
in V \ D has a neighbor in D. The domination number γ(G) is the minimum cardinality of a
dominating set (see [13] for background). The bondage number b(G), introduced by Bauer, Harary,
Nieminen, and Suffel [1] and studied systematically by Fink, Jacobson, Kinch, and Roberts [9], is
the minimum number of edges whose removal from G strictly increases γ(G). Hartnell and Rall [12]
proved the universal upper bound b(G) ≤ 2∆(G) − 1, while Teschner [18, 19, 20] proved that b(G)
can exceed ∆(G) and conjectured that
                                                    3
                                              b(G) ≤ ∆(G)                                                 (1)
                                                    2
holds for every nonempty finite graph G (see Xu [21] for a survey). Inequality (1) is known to
hold for all graphs with γ(G) ≤ 3 [20], all planar graphs with ∆ ≥ 4 (via b(G) ≤ ∆(G) + 2 [10]),
and—by a one-line structural obstruction—every graph that fails γ-vertex-criticality (in the sense of
Brigham, Chinn, and Dutton [5]; cf. Sumner and Blitch [17]) at even a single vertex (Lemma 2.2).
    Finite incidence geometries provide a natural testing ground for both domination-criticality and
Teschner’s conjecture. Domination in incidence graphs of combinatorial designs was initiated by
Goldberg, Rajendraprasad, and Mathew [11] and studied in depth for projective planes by Héger and
Nagy [14], connecting dominating sets of I(S) closely to blocking sets [4, 6, 7, 3, 15] and symmetric
design parameters [2]. Small binary geometries exhibit unusually dense families of minimum
dominating sets. Recently, Yavari [22] disproved (1) via an 18-vertex cubic bipartite counterexample
(∆ = 3, γ = 6, b = 5 = 53 ∆ > 92 ). In Theorem 7.3, we give a completely self-contained proof
(without SAT solvers) that the 14-vertex Fano non-incidence graph G7 = I(PG(2, 2))—the bipartite
complement of the Heawood graph, classically known as the co-Heawood graph (∆ = 4, γ = 4,
#Dom4 = 98)—is 4-vertex-critical, GL(3, 2)-edge-transitive, and has exact bondage number
b(I(PG(2, 2))) = 7 = 74 ∆ > 6 = 32 ∆, yielding a strictly smaller counterexample to (1) with a strictly
larger bondage-to-maximum-degree ratio (7/4 > 5/3).
    A natural structural question arises: across the classical infinite parameter series of finite
geometries—projective spaces PG(d, q), non-Desarguesian projective planes Πq , affine planes Aq ,
symmetric biplanes (v, k, 2), and symmetric triplanes (v, k, 3)—which incidence and non-incidence
graphs are γ-vertex-critical, and what are their exact bondage numbers? (We emphasize that while
projective and affine planes exist for every prime power q, whether infinitely many symmetric
biplanes or symmetric triplanes exist is a longstanding open problem in design theory [2]; our
biplane and triplane theorems apply to all designs realizing the infinite parameter series v = 1 + k2
and v = 1 + k(k − 1)/3.)
    In this paper, we answer both questions analytically. Beyond classifying γ(G) and γ-vertex-
criticality across all four parameter series (Sections 3–6), we determine the exact bondage numbers
b(G) across six infinite parameter series (Section 7):

• Via clean pigeonhole/blocking-set constructions (cf. Bose–Burton [4]), b(I(Πq )) = q + 1 = ∆
                                                          d −1
  for all projective planes Πq (q ≥ 2), b(I(PG(d, q))) = qq−1  = ∆ for all d ≥ 3 and (d, q) ̸= (3, 2),
  and the strictly sub-∆ formula b(I(Aq )) = q < q + 1 = ∆ for all affine planes Aq (q ≥ 2).
• Via a new single-and-double-edge kill-counting barrier combined with universal bipartite degree-
  pair inequalities, b(I(Πq )) = q 2 = ∆ for all projective planes Πq (q ≥ 3), b(I(D)) = v − k = ∆


                                                     2


     for all symmetric biplanes (v, k, 2) (k ≥ 5), and the strictly sub-∆ formula b(I(Aq )) = q 2 − q <
     q 2 − 1 = ∆ for all affine planes Aq (q ≥ 2).

Table 1 summarizes the complete classification established in Theorems 3.1–7.3.

Table 1: Domination number γ(G), γ-vertex-criticality (VC), and exact bondage number b(G) (or
sharp upper bound) established in Theorems 3.1–7.3. Boldface rows are the only γ-vertex-critical
regimes.
    Geometric Series             Parameters                  Graph           γ(G)         VC?         Exact b(G) or Bound
    Projective planes Πq         q ≥ 2 (Des. or non-Des.) I(Πq )      2q                  No       b = q + 1 = ∆ (Thm. 7.1)
    Projective planes Πq         q = 2 (PG(2, 2))         I(PG(2, 2)) 4                   Yes     b=7= 7    4
                                                                                                              ∆ > 6 (Thm. 7.3)
    Projective planes Πq         q ≥ 3 (Des. or non-Des.) I(Πq )      4                   No         b = q 2 = ∆ (Thm. 7.2)
    Projective spaces PG(d, q) (d, q) = (3, 2)               I(PG(3, 2)) 6                Yes         b ≥ 7 = ∆ (Thm. 7.1)
                                                                                                         d
                                                                                                           −1
    Projective spaces PG(d, q) d ≥ 3, (d, q) ̸= (3, 2)       I(PG(d, q)) 2(q + 1) No                b = qq−1  = ∆ (Thm. 7.1)
    Projective spaces PG(d, q) q = 2, d ≥ 2                  I(PG(d, 2)) 2d       Yes                b = 7 (d=2); d ≥ 3 open
    Projective spaces PG(d, q) q ≥ 3, d ≥ 2                  I(PG(d, q)) 2d       No              b ≤ q d = ∆ < 23 ∆ (Thm. 4.2)
    Affine planes Aq             q ≥ 2 (Des. or non-Des.) I(Aq )             2q − 1       No     b = q < q + 1 = ∆ (Thm. 7.1)
    Affine planes Aq             q=2/q≥3                  I(Aq )             3/4          No† b = q 2 − q < q 2 − 1 = ∆ (Thm. 7.2)
                                                   
    Biplanes (v, k, 2)           k ≥ 5 (v = 1 + k2 )         I(D)            4            No        b = v − k = ∆ (Thm. 7.2)
    Triplanes (v, k, 3)          k ≥ 7, ∃ 2-point line       I(D)            5            No     b ≤ v − k = ∆ < 23 ∆ (Thm. 6.2)
† At q = 3, I(A ) is strictly half-vertex-critical: γ(I(A ) − a) = 3 for every point a, whereas γ(I(A ) − b) = 4 for every line b.
               3                                         3                                           3


2      Preliminaries, Blocking Sets, and Bipartite Structural Lemmas
We collect the geometric definitions, the isolating-vertex barrier, and the bipartite degree-pair
inequalities used throughout the paper.

Definition 2.1 (Incidence Structures, Symmetric Designs, Blocking Sets, and Lines). An incidence
structure S = (A, B, I) consists of a finite point set A, a finite block (or line) set B, and an
incidence relation I ⊆ A × B. Its incidence graph I(S) is the bipartite graph on A ⊔ B with
edge set I, and its non-incidence graph (bipartite complement) I(S) is the bipartite graph on
A ⊔ B with edge set (A × B) \ I. For a ∈ A and b ∈ B, write NS (a) = {b ∈ B : (a, b) ∈ I} and
NS (b) = {a ∈ A : (a, b) ∈ I}.
      A blocking set of S on the point side is a subset S ⊆ A meeting every block (S ∩ NS (b) ̸= ∅
for all b ∈ B); a t-blocking set is a blocking set of cardinality t (see [6, 7, 3, 15]). Dually, a dual
t-blocking set is a subset T ⊆ B of cardinality t covering every point of A. In particular, for any
point-side blocking set S ⊆ A and dual blocking set T ⊆ B, the union S ⊔ T dominates I(S).
      A symmetric (v, k, λ)-design D = (A, B, I) has |A| = |B| = v, |ND (a)| = |ND (b)| = k for all
a, b, |ND (a1 ) ∩ ND (a2 )| = λ for all distinct a1 , a2 ∈ A, and |ND (b1 ) ∩ ND (b2 )| = λ for all distinct
b1 , b2 ∈ B (forcing λ(v − 1) = k(k − 1); see [2]). For distinct points a1 , a2 ∈ A, the line spanned by
{a1 , a2 } is
                                   a1 a2 :=                  ND (b) ⊆ A,
                                                   \

                                                       b∈ND (a1 )∩ND (a2 )
                                                                                      ∗
and dually for distinct blocks b1 , b2 ∈ B the dual line b1 b2 is the intersection of ND (a) over
a ∈ ND (b1 ) ∩ ND (b2 ). A projective plane Πq of order q ≥ 2 is a symmetric (q 2 + q + 1, q + 1, 1)-design
(not necessarily Desarguesian). A biplane is a symmetric (v, k, 2)-design (v = 1 + k2 ), and a triplane
                                                                                        

is a symmetric (v, k, 3)-design (v = 1 + k(k − 1)/3). An affine plane Aq of order q ≥ 2 has |A| = q 2
points and |B| = q 2 + q lines, with every point on q + 1 lines, every line containing q points, every
two distinct points determining a unique line, and the lines partitioned into q + 1 parallel classes of
q pairwise disjoint lines each.

     A graph G is γ-vertex-critical (γ-VC) [5] if γ(G − x) = γ(G) − 1 for every x ∈ V (G).

                                                                    3


Lemma 2.2 (Isolating-Vertex Barrier; Lean 4: O V 8 9 . i s o l a t i n g _ v e r t e x _ b a r r i e r _ A,
OV89.isolating_vertex_barrier_B). Let G = (V, E) be a finite simple graph with ∆(G) ≥ 1. If
there exists a vertex x ∈ V (G) such that γ(G − x) ≥ γ(G), then
                                                            3
                                      b(G) ≤ deg(x) ≤ ∆(G) < ∆(G).
                                                            2
Proof. Let F be the set of all deg(x) edges incident to x. In G − F , the vertex x is isolated and
therefore belongs to every dominating set D of G − F , while D \ {x} must dominate G − x. Thus
γ(G − F ) = 1 + γ(G − x) ≥ 1 + γ(G) > γ(G), giving b(G) ≤ |F | = deg(x) ≤ ∆(G) < 23 ∆(G).

    Note that the axioms of every symmetric (v, k, λ)-design are invariant under exchanging points
A and blocks B, so every proof for a deleted point x ∈ A applies identically to x ∈ B by point–block
duality. Moreover, in a bipartite graph G on A ⊔ B, if |A| ≥ k + 1 and |B| ≥ k + 1, then any
dominating set D = DA ⊔ DB of G (or of G − x when |A \ {x}| ≥ k + 1) of size at most k satisfies
|DA | ≥ 1 and |DB | ≥ 1, since vertices in DA dominate no vertices of A \ DA and vertices in DB
dominate no vertices of B \ DB .
    For our exact bondage lower bounds in Section 7, we also establish the following universal
inequalities on adjacent edge pairs in any simple bipartite graph F .

Lemma 2.3 (Bipartite Degree-Pair Inequalities; Lean 4: OV89.sumPair2_le_sum_mul_pred,
OV89.sumPair2_le_maxdeg, OV89.bipartite_star_split_pair2). Let F ⊆ A × B be any simple
bipartite graph with |F | = r ≥ 1 edges, vertex degrees sx = degF (x) (x ∈ A) and tm = degF (m)
(m ∈ B), and maximum part degrees a = maxx∈A sx and b = maxm∈B tm . Set
                               !                         !
                              sx                       tm       (2)               (2)
                PA :=                  PB :=                   PA := 2PA ,      PB := 2PB .
                        X                       X
                                 ,                        ,
                        x∈A
                              2                 m∈B
                                                        2

Then:

(a) 1 ≤ a ≤ r, 1 ≤ b ≤ r, and a + b ≤ r + 1.
        (2)       (2)
(b) PA + PB ≤ r(r − 1).
        (2)                     (2)
(c) PA ≤ r(a − 1) and PB ≤ r(b − 1).
        (2)                                            (2)
(d) PA ≤ a(a − 1) + (r − a)(r − a − 1) and PB ≤ b(b − 1) + (r − b)(r − b − 1).
        (2)                               (2)
(e) PB ≤ (r − a + 1)(r − a) and PA ≤ (r − b + 1)(r − b).
                                                 (2)     (2)
(f) In particular, if a ≥ b, then P (2) := PA + PB satisfies

              P (2) ≤ min r(r − 1), 2r(a − 1), a(a − 1) + 2(r − a)2 , r(a − 1) + (r − a + 1)(r − a) .
                                                                                                   


Proof. (a) Let x∗ ∈ A and m∗ ∈ B achieve sx∗ = a and tm∗ = b. Because F is simple, x∗ and m∗
share at most one edge, so a + b − 1 ≤ |F | = r.
    (b) In a simple bipartite graph, no two distinct edges share both endpoints, so every pair of
                                                                       (2)   (2)
distinct edges shares at most one endpoint. Thus PA + PB ≤ 2r , i.e. PA + PB ≤ r(r − 1).
                                                                
                                          (2)
    (c) Since sx ≤ a for all x ∈ A, PA = x sx (sx − 1) ≤ (a − 1) x sx = r(a − 1), and similarly
                                                 P                      P
      (2)
for PB .
    (d) Removing x∗ leaves degrees summing to r − a; by superadditivity            i xi (xi − 1) ≤
                                                                                 P

( i xi )( i xi − 1) (Lean 4: OV89.sumPair2_le_sum_mul_pred), x̸=x∗ sx (sx − 1) ≤ (r − a)(r − a − 1).
 P        P                                                 P

The B-side is identical.
    (e) For each m ∈ B, decompose tm = um + vm , where um ∈ {0, 1} is the indicator of (x∗ , m) ∈ F
and vm counts edges of F incident to m from A \ {x∗ }, so m∈B vm = r − a. For every u ∈ {0, 1}
                                                          P


                                                        4


and v ≥ 0, (u + v)(u + v − 1) ≤ v(v − 1) + 2v. Summing over m ∈ B and applying superadditivity
to (vm ) gives
       (2)
                   vm (vm − 1) + 2         vm ≤ (r − a)(r − a − 1) + 2(r − a) = (r − a + 1)(r − a)
              X                      X
     PB ≤
             m∈B                     m∈B

                                                                                (2)
(Lean 4: OV89.bipartite_star_split_pair2). Exchanging A and B gives PA ≤ (r − b + 1)(r − b).
                        (2)            (2)
   (f) Adding (d) for PA and (e) for PB yields P (2) ≤ a(a−1)+(r−a)(r−a−1)+(r−a+1)(r−a) =
a(a − 1) + 2(r − a)2 ; the remaining bounds follow directly from (b), (c), and (e) since b ≤ a.


3    All-(d, q) Projective Incidence Classification
We determine the exact domination number and γ-vertex-criticality of I(PG(d, q)) across all
dimensions d ≥ 2 and all prime powers q ≥ 2 (and across all non-Desarguesian projective planes
Πq at d = 2). The baseline domination number γ(I(Πq )) = 2q for finite projective planes was
established by Goldberg, Rajendraprasad, and Mathew [11], and the structure of small dominating
sets in I(Πq ) was analyzed via blocking-set stability by Héger and Nagy [14] (cf. classical blocking-set
bounds [4, 6, 7, 15]). Note that a dominating set of I(Πq ) does not require its point part to block
all lines (uncovered lines may be placed in DB ); indeed, γ(I(Πq )) = 2q is strictly smaller than
2(q + 1) (two lines), whereas for d ≥ 3, γ(I(PG(d, q))) = 2(q + 1) coincides with the Bose–Burton
line-plus-pencil construction. Theorem 3.1 establishes universal vertex-deletion non-criticality for
all I(Πq ) and determines the complete γ-vertex-criticality dichotomy across all higher-dimensional
projective spaces I(PG(d, q)).
Theorem 3.1 (All-(d, q) Projective Incidence Classification). Let d ≥ 2 be an integer and q ≥ 2 a
prime power.
(a) All projective planes (d = 2, Desarguesian or non-Desarguesian): For every projective
    plane Πq of order q ≥ 2 and every vertex x ∈ V (I(Πq )),
                                       γ I(Πq ) = γ I(Πq ) − x = 2q.
                                                                

    Hence I(Πq ) is never γ-vertex-critical and satisfies b(I(Πq )) ≤ q + 1 = ∆.
(b) Higher-dimensional projective spaces (d ≥ 3): For every d ≥ 3 and prime power q ≥ 2,
                                           γ I(PG(d, q)) = 2(q + 1).
                                                         

    Moreover, I(PG(d, q)) is γ-vertex-critical if and only if (d, q) = (3, 2). For every (d, q) ̸= (3, 2)
                                                                                               d −1
    and every vertex x, γ(I(PG(d, q)) − x) = 2(q + 1), and hence b(I(PG(d, q))) ≤ ∆ = qq−1          .

Proof. (a) Projective planes Πq (q ≥ 2). Let v = q 2 + q + 1. For the upper bound, pick any
flag (p, ℓ) of Πq (p ∈ ℓ). Set DA = ℓ \ {p} (|DA | = q) and DB = NΠq (p) \ {ℓ} (|DB | = q). Every
line m ∈ / NΠq (p) intersects ℓ in a unique point distinct from p, hence is dominated by DA , and ℓ
itself is dominated by DA since q ≥ 1. Dually, every point y ∈ / ℓ determines a unique line yp ∈ DB ,
and p is dominated by DB . Thus D(p, ℓ) := DA ∪ DB dominates I(Πq ) with |D(p, ℓ)| = 2q. Given
any x ∈ A, choosing a line ℓ not containing x (possible since v > q + 1) ensures x ∈/ DA , so D(p, ℓ)
dominates I(Πq ) − x as well (and dually for x ∈ B). Hence γ(I(Πq )) ≤ 2q and γ(I(Πq ) − x) ≤ 2q.
    For the lower bound, let x ∈ A (by duality) and let D = DA ⊔ DB dominate I(Πq ) − x with
a = |DA | and b = |DB |. If a = 0, then b = v > 2q; if b = 0, then a = v − 1 > 2q. Thus a ≥ 1 and
b ≥ 1.
• If a ≤ q, fix p1 ∈ DA (|N (p1 )| = q + 1). Each of the a − 1 remaining points pi ∈ DA shares
  the unique line p1 pi with p1 , contributing at most q new lines. Thus DA covers at most
  (q + 1) + (a − 1)q = aq + 1 lines of B, leaving at least (q 2 + q + 1) − (aq + 1) = q(q + 1 − a)
  lines uncovered, which must lie in DB . Hence b ≥ q(q + 1 − a), so a + b ≥ 2q (Lean 4:
  OV89.pg2q_case_a_le_q).


                                                     5


• If b ≤ q − 1, dually DB covers at most bq + 1 points of A, leaving at least q(q + 1 − b) − 1
  points of A \ {x} uncovered, forcing a + 1 ≥ q(q + 1 − b) and hence a + b ≥ 2q (Lean 4:
  OV89.pg2q_case_b_le_qm1).
• If a ≥ q + 1 and b ≥ q, trivially a + b ≥ 2q + 1 > 2q.

Combining all three cases (Lean 4: OV89.pg2q_incidence_lower_bound) yields γ(I(Πq ) − x) ≥ 2q.
Choosing any x outside a minimum dominating set of I(Πq ) also yields γ(I(Πq )) ≥ 2q (since v > 2q).
Lemma 2.2 gives b(I(Πq )) ≤ q + 1 = ∆.
                                                                                          d+1           d
(b) Higher-dimensional projective spaces PG(d, q) (d ≥ 3, q ≥ 2). Let v = q q−1−1 , k = qq−1
                                                                                          −1
                                                                                             ,
          d−1
and λ = q q−1−1 , noting v − k = q d and k − λ = q d−1 .
    For the upper bound, given any x ∈ A, choose a projective line ℓ ⊂ A \ {x} (|ℓ| = q + 1; possible
since d ≥ 2) and a dual pencil L⊥ ⊂ B of q + 1 hyperplanes containing a (d − 2)-flat. Every
hyperplane meets ℓ in at least one point (so ℓ is a (q + 1)-blocking set), and every point lies in at
least one hyperplane of L⊥ (a dual (q + 1)-blocking set). Hence D = ℓ ∪ L⊥ has size 2(q + 1) and
dominates both I(PG(d, q)) and I(PG(d, q)) − x (dually for x ∈ B).
    For the lower bound, let D = DA ⊔ DB dominate I(PG(d, q)) (resp. I(PG(d, q)) − x with x ∈ A)
with a = |DA | and b = |DB |. If a = 0 or b = 0, then a + b ≥ v − 1 ≥ q 3 + q 2 + q > 2(q + 1). Thus
a ≥ 1 and b ≥ 1. Fixing p1 ∈ DA , each remaining point pi ∈ DA shares λ hyperplanes with p1 and
therefore covers at most k − λ = q d−1 new hyperplanes. Hence

                                            N (p) ≤ k + (a − 1)q d−1 ,
                                       [

                                     p∈DA


leaving at least v − k − (a − 1)q d−1 = (q + 1 − a)q d−1 hyperplanes of B uncovered, which must
belong to DB . Dually, DB leaves at least (q + 1 − b)q d−1 points of A uncovered (and at least
(q + 1 − b)q d−1 − 1 points of A \ {x}).

• Without vertex deletion, for a ≤ q we get a+b ≥ a+(q+1−a)q d−1 ≥ q+q d−1 , and symmetrically
  for b ≤ q. Since q d−1 ≥ q +2 holds for all d ≥ 3 and q ≥ 2 (Lean 4: OV89.pow_ge_add2_all_d3_q2,
  OV89.pgdq_incidence_lower_bound_no_del), we obtain a + b ≥ 2(q + 1) for all d ≥ 3, q ≥ 2,
  proving γ(I(PG(d, q))) = 2(q + 1).
• With a deleted vertex x ∈ A, for b ≤ q we get a+1 ≥ (q +1−b)q d−1 and hence a+b ≥ q +q d−1 −1.
  By OV89.pgdq_unique_vc_exception (proved inductively via OV89.pow_ge_add3_of_q_ge3 and
  OV89.pow_ge_add3_of_q2_d_ge4), q d−1 ≥ q + 3 holds for all d ≥ 3, q ≥ 2 except (d, q) = (3, 2).
  Hence for every (d, q) ̸= (3, 2), a + b ≥ 2(q + 1) (Lean 4: OV89.pgdq_incidence_non_vc_lower_b
  ound), proving γ(I(PG(d, q)) − x) = 2(q + 1) and b(I(PG(d, q))) ≤ ∆ by Lemma 2.2.
• Conversely, at (d, q) = (3, 2), given any x ∈ A, choose two planes b1 , b2 ∈ B not containing x;
  they cover 7 + 7 − 3 = 11 points of A, leaving 4 points {x, a1 , a2 , a3 }. Because the third plane b3
  through the line b1 ∩ b2 contains all 4 points {x, a1 , a2 , a3 } and every other plane b ∈
                                                                                            / {b1 , b2 , b3 }
  meets those 4 points in 2 points, the 5-set {a1 , a2 , a3 } ∪ {b1 , b2 } dominates I(PG(3, 2)) − x,
  confirming 6-vertex-criticality at (d, q) = (3, 2).

Remark 3.2 (Design-Level Generality of Theorem 3.1(b)). The lower-bound proof of Theorem 3.1(b)
                                                               d+1    d −1 q d−1 −1
used only the symmetric design parameters (v, k, λ) = ( q q−1−1 , qq−1    , q−1 ) and never used
Desarguesian structure: for every symmetric design D with PG(d, q) parameters (d ≥ 3, (d, q) ̸=
(3, 2)) and every vertex x, γ(I(D) − x) ≥ 2(q + 1). Consequently, whenever D additionally admits
a (q + 1)-blocking set on the point side and a dual (q + 1)-blocking set on the block side—yielding
the upper bound γ(I(D)) ≤ 2(q + 1)—we conclude γ(I(D)) = 2(q + 1) ≤ γ(I(D) − x), so I(D) fails
γ-vertex-criticality at every vertex and satisfies b(I(D)) ≤ ∆.


                                                     6


4    All-(d, q) Projective Non-Incidence Classification and Binary-
     Field Exclusivity
We now analyze the complementary series I(PG(d, q)) (∆ = q d ) across all d ≥ 2 and all prime
powers q ≥ 2, using an exact Fq -rank-drop mechanism. Write

                                          q m − 1 m−1
                              θq (m) :=          =           (m ≥ 0),
                                                   X
                                                       qj
                                           q−1     j=0

the number of projective points in an m-dimensional Fq -vector space (with θq (0) = 0).

Lemma 4.1 (Exact Fq -Rank-Drop Inequality). Let d ≥ 2 and let q ≥ 2 be a prime power. Let
D = DA ⊔ DB be a dominating set of I(PG(d, q)) (resp. of I(PG(d, q)) − x for some x ∈ A),
with a = |DA |, b = |DB |, rA = dimFq span(DA ) ≤ min(a, d + 1), and rB = dimFq span(DB ) ≤
min(b, d + 1). Set m := d + 1 − rA ≥ 0 and k := d + 1 − rB ≥ 0. Then:

(a) b + m ≥ rB + θq (m).
(b) Without vertex deletion, a + k ≥ rA + θq (k); with x ∈ A deleted, a + 1 + k ≥ rA + θq (k).

Proof. Let U := span(DA )⊥ ⊆ (Fd+1
                                 q ) , an Fq -subspace of vector dimension m = d + 1 − rA . Every
                                     ∗

projective hyperplane in P(U ) (there are θq (m) of them) is incident in PG(d, q) to every point of
DA , hence non-adjacent in I(PG(d, q)) to every point of DA . Because D dominates all of B, we
must have P(U ) ⊆ DB . Consequently,

            rB = dimFq span(DB ) ≤ dimFq U + span(DB \ P(U )) ≤ m + b − θq (m) ,
                                                                                     


which rearranges to b + m ≥ rB + θq (m), proving (a).
   For (b), let W := span(DB )⊥ ⊆ Fd+1 q , of vector dimension k = d + 1 − rB . Every projective
point in P(W ) is non-adjacent in I(PG(d, q)) to every hyperplane in DB . Without vertex deletion,
P(W ) ⊆ DA , so rA ≤ k +(a−θq (k)), i.e. a+k ≥ rA +θq (k). With x ∈ A deleted, S := P(W )\{x} ⊆
DA has size |S| ≥ θq (k) − 1 (note for k = 0 we already have θq (0) = 0 and a ≥ rA ), so

               rA = dimFq span(DA ) ≤ dimFq (W ) + |DA \ S| ≤ k + a − (θq (k) − 1),

giving a + 1 + k ≥ rA + θq (k).

Theorem 4.2 (All-(d, q) Projective Non-Incidence Classification and Binary-Field Exclusivity).
Let d ≥ 2 be an integer and q ≥ 2 a prime power.

(a) Universal domination number: For every d ≥ 2 and every prime power q ≥ 2,

                                           γ I(PG(d, q)) = 2d.
                                                        


(b) Binary-field exclusivity (q = 2 vs. q ≥ 3): The non-incidence graph I(PG(d, q)) is
    2d-vertex-critical if and only if q = 2. Specifically:

    • For q = 2 and every d ≥ 2, γ(I(PG(d, 2)) − x) = 2d − 1 for all x.
    • For every prime power q ≥ 3, every d ≥ 2, and every vertex x, γ(I(PG(d, q)) − x) = 2d,
      and hence b(I(PG(d, q))) ≤ q d = ∆ < 23 ∆.

(c) Non-Desarguesian projective planes (d = 2, q ≥ 3): For every projective plane Πq of
    order q ≥ 3 (Desarguesian or non-Desarguesian) and every vertex x,

              γ I(Πq ) = γ I(Πq ) − x = 4,        #Dom4 I(Πq ) = q 2 (q + 1)(q 2 + q + 1).
                                                               


                                                  7


Proof. (a) Upper bound and universal lower bound. Given any x ∈ A, choose a hyperplane
h1 ∈ B not containing x, and choose a basis DA = {a1 , . . . , ad } ⊆ h1 of the d-dimensional subspace
h1 (all ai ̸= x). Then DA misses only h1 in I(PG(d, q)). In the dual space (Fd+1   q ) , the subspace
                                                                                       ∗

 1 has dimension d and contains h1 ; extend {h1 } to a basis DB = {h1 , h2 , . . . , hd } of a1 . Then
a⊥                                                                                            ⊥

DB misses only a1 ∈ DA in I(PG(d, q)). Thus D = DA ∪ DB has size 2d, avoids x, and dominates
both I(PG(d, q)) and I(PG(d, q)) − x.
    For the lower bound on I(PG(d, q)) (all q ≥ 2), apply Lemma 4.1(a)–(b) without deletion and
add the two inequalities; substituting rA + rB = 2d + 2 − m − k gives
                            a + b ≥ 2d + 2 + θq (m) − 2m + θq (k) − 2k .                                  (2)
                                                                               

For all q ≥ 2 and all m ≥ 0, we have θq (m) + 1 ≥ 2m (Lean 4: OV89.geomSum_ge_2m_sub1_all_q).
Substituting θq (m) − 2m ≥ −1 and θq (k) − 2k ≥ −1 into (2) yields a + b ≥ 2d (Lean 4: OV89.ibar_
pgdq_rank_drop_all_q), proving γ(I(PG(d, q))) = 2d.
(b) Binary-field exclusivity. First suppose q ≥ 3 and D = DA ⊔ DB dominates I(PG(d, q)) − x
(x ∈ A by duality). We have θq (m) + 1 ≥ 2m for all m ≥ 0, and for q ≥ 3 and every k ≥ 2,
θq (k) ≥ 2k (Lean 4: OV89.geomSum_ge_2m_of_q_ge3_m_ge2).
• If k = d + 1 − rB ≥ 2, adding Lemma 4.1(a) and (b) gives a + b ≥ 2d + 1 + (θq (m) − 2m) +
  (θq (k) − 2k) ≥ 2d.
• If k ≤ 1, then rB ≥ d. Since a ≥ rA = d + 1 − m and Lemma 4.1(a) gives b ≥ rB + θq (m) − m,
  we obtain a + b ≥ 2d + 1 + (θq (m) − 2m) ≥ 2d.
Both cases are kernel-checked in Lean 4 (OV89.ibar_pgdq_rank_drop_non_vc_q_ge3). Together with
the upper bound from (a), γ(I(PG(d, q)) − x) = 2d for all q ≥ 3, d ≥ 2, and Lemma 2.2 yields
b(I(PG(d, q))) ≤ q d = ∆.
    Now suppose q = 2 and x ∈ A (by duality). Choose a 3-point projective line L = {x, a1 , a2 }
through x (a2 = x ⊕ a1 in Fd+1   2  \ {0}). Extend {a1 , a2 } to a d-element linearly independent set
DA = {a1 , . . . , ad } spanning a hyperplane h1 (which automatically contains x = a1 ⊕ a2 ). Then
DA misses only h1 in I(PG(d, 2)). In the dual space, L⊥ has dimension d − 1 and contains h1 ;
extend {h1 } to a basis DB = {h1 , . . . , hd−1 } of L⊥ . Then DB misses precisely L = {x, a1 , a2 },
and {a1 , a2 } ⊆ DA . Hence DA ∪ DB has size 2d − 1 and dominates I(PG(d, 2)) − x, proving
2d-vertex-criticality for all d ≥ 2.
(c) Non-Desarguesian projective planes Πq (q ≥ 3). Let v = q 2 + q + 1 and x ∈ A (by
duality). No 3-set D = DA ⊔ DB dominates I(Πq ) − x: types (3, 0) and (0, 3) leave v − 4 ≥ 9
vertices uncovered; type (2, 1) with DB = {b} leaves |NΠq (b) \ {x}| ≥ q ≥ 3 > 2 = |DA | points
uncovered; type (1, 2) with DA = {a} leaves |NΠq (a)| = q + 1 ≥ 4 > 2 = |DB | lines uncovered.
Hence γ(I(Πq ) − x) ≥ 4 and γ(I(Πq )) ≥ 4.
    For |D| = 4 in I(Πq ), splits (4, 0), (0, 4), (3, 1), (1, 3) fail because v − 4 ≥ 9 > 0 and q + 1 ≥ 4 > 3.
Thus every 4-dominating set has type (2, 2). For any unordered pair DA = {a1 , a2 } ⊆ A ( v2
                                                                                                            

choices), DA misses in I(Πq ) only the unique line ℓ1 = a1 a2 , forcing ℓ1 ∈ DB . A second line ℓ2 ̸= ℓ1
completes DB = {ℓ1 , ℓ2 } to dominate all of A iff the unique intersection point p = ℓ1 ∩ ℓ2 belongs
to {a1 , a2 }. There are q lines ℓ2 ̸= ℓ1 through a1 and q through a2 (disjoint since ℓ1 is the unique
common line), giving 2q valid choices of ℓ2 per pair {a1 , a2 }. Hence
                                        q2 + q + 1
                                                          !
                      #Dom4 I(Πq ) = 2q                       = q 2 (q + 1)(q 2 + q + 1).
                                      
                                            2
Choosing a1 , a2 ∈ A\{x} yields a 4-dominating set of I(Πq )−x, so γ(I(Πq )) = γ(I(Πq )−x) = 4.


5     All-Order Affine Plane Classification
We next classify both the incidence and non-incidence graphs of every finite affine plane Aq of every
order q ≥ 2 (Desarguesian or non-Desarguesian), extending design incidence domination (cf. [11])
to complete point- and line-deletion non-criticality dichotomies and exact Type-(2, 2) enumeration.

                                                      8


Theorem 5.1 (All-Order Affine Plane Domination and Criticality Classification). Let Aq =
(A, B, I) be any finite affine plane of order q ≥ 2 (|A| = q 2 , |B| = q 2 + q).

(a) Incidence graph I(Aq ) (point degree q + 1 = ∆, line degree q): For every point a0 ∈ A
    and every line b0 ∈ B,

                          γ I(Aq ) = γ I(Aq ) − a0 = γ I(Aq ) − b0 = 2q − 1.
                                                                     


    Hence I(Aq ) fails γ-vertex-criticality at every vertex and satisfies b(I(Aq )) ≤ q < q + 1 = ∆.
(b) Non-incidence graph I(Aq ) (point degree q 2 − 1 = ∆, line degree q 2 − q): For every
    line b0 ∈ B,
                                                      3 if q = 2,
                                                    (
                        γ I(Aq ) = γ I(Aq ) − b0 =
                                               
                                                      4 if q ≥ 3,
    so b(I(Aq )) ≤ q 2 − q < q 2 − 1 = ∆. On the point side, γ(I(Aq ) − a0 ) equals 3 for q = 2, 3
    for q = 3 (strict half-vertex-criticality), and 4 for every q ≥ 4. Moreover, for every q ≥ 3, the
                                                              2
    number of Type-(2, 2) 4-dominating sets of I(Aq ) is q2 (3q − 1), which equals #Dom4 (I(Aq ))
    for q ≥ 4 (while at q = 3 there are 12 additional Type-(3, 1) sets, giving #Dom4 (I(A3 )) = 300).

Proof. (a) Given any point a0 ∈ A (resp. line b0 ∈ B), choose a line ℓ0 ∈ B not containing a0 (resp.
not parallel to b0 , possible since there are q + 1 ≥ 3 parallel classes). Set DA = ℓ0 (|DA | = q) and
let DB be the q − 1 lines strictly parallel to ℓ0 . Every line not parallel to ℓ0 meets ℓ0 in one point
(hence is dominated by DA ), ℓ0 is dominated by DA , and every line parallel to ℓ0 lies in DB . Every
point not on ℓ0 lies on a unique line of DB , and every point on ℓ0 lies in DA . Thus D = DA ⊔ DB
has size 2q − 1, avoids a0 (resp. b0 ), and dominates I(Aq ) and I(Aq ) − a0 (resp. I(Aq ) − b0 ).
    For the lower bound under point deletion a0 ∈ A, let D = DA ⊔ DB dominate I(Aq ) − a0
with a = |DA |, b = |DB |. If a = 0, b = q 2 + q > 2q − 1; if b = 0, a = q 2 − 1 ≥ 2q − 1. Thus
a, b ≥ 1. If a ≤ q − 1, fixing p1 ∈ DA (q + 1 lines), each remaining point of DA shares a unique
line with p1 and covers at most q new lines, forcing b + aq + 1 ≥ q 2 + q; if b ≤ q − 2, DB covers
at most bq points, forcing a + 1 + bq ≥ q 2 ; if a ≥ q and b ≥ q − 1, then a + b ≥ 2q − 1. By
OV89.ag2q_incidence_lower_bound (Lean 4), a + b ≥ 2q − 1.
    For line deletion b0 ∈ B, let D = DA ⊔ DB dominate I(Aq ) − b0 . Again a, b ≥ 1. If a ≤ q − 1,
DA covers at most aq + 1 lines of B, leaving at least (q 2 + q − 1) − (aq + 1) lines of B \ {b0 }
uncovered, so b + aq + 2 ≥ q 2 + q; if b ≤ q − 1, DB covers at most bq points of A, forcing a + bq ≥ q 2 ;
if a ≥ q and b ≥ q, trivially a + b ≥ 2q > 2q − 1. By OV89.ag2q_incidence_line_del_lower_bound
(Lean 4), a + b ≥ 2q − 1. Because |A| = q 2 > 2q − 2, γ(I(Aq )) = 2q − 1 as well, and Lemma 2.2 at
any line b0 gives b(I(Aq )) ≤ deg(b0 ) = q < q + 1 = ∆.
(b) In I(Aq ), every point has degree q 2 − 1 = ∆ and every line has degree q 2 − q < ∆ (Lean 4:
OV89.ag2q_comp_line_deg_lt_delta).
    For q = 2 (|A| = 4, |B| = 6), no 2-set dominates I(A2 ) − b0 or I(A2 ) − a0 : types (2, 0) and (0, 2)
leave at least 2 vertices uncovered; for type (1, 1) with DA = {a} and DB = {b}, if b0 is deleted
then b misses both of its incident points in A (at most one of which is a), while if a0 is deleted
then a misses all 3 lines incident to a (at least 2 of which differ from b). Conversely, for any line
ℓ ∈ B avoiding b0 (resp. not containing a0 ), D = ℓ ⊔ {ℓ} has size 3 and dominates I(A2 ) − b0 (resp.
I(A2 ) − a0 ). Thus γ(I(A2 )) = γ(I(A2 ) − x) = 3 for all x, and b(I(A2 )) ≤ deg(b0 ) = 2 < 3 = ∆.
    For q ≥ 3 and any line b0 ∈ B, no 3-set D = DA ⊔ DB dominates I(Aq ) − b0 : types (3, 0), (0, 3)
leave at least q 2 − 3 ≥ 6 vertices uncovered; type (2, 1) with DB = {b} leaves q ≥ 3 > 2 = |DA |
points uncovered; type (1, 2) with DA = {a} leaves at least (q + 1) − 1 = q ≥ 3 > 2 = |DB | lines of
B \ {b0 } uncovered. Hence γ(I(Aq ) − b0 ) ≥ 4 and γ(I(Aq )) ≥ 4. On the point side (a0 ∈ A): for
q ≥ 4, type (2, 1) leaves at least q − 1 ≥ 3 > 2 points of A \ {a0 } uncovered and type (1, 2) leaves
q + 1 ≥ 5 > 2 lines uncovered, so γ(I(Aq ) − a0 ) ≥ 4; whereas at q = 3, for any line ℓ through a0 ,
setting DA = ℓ \ {a0 } (2 points) and DB = {ℓ} gives a 3-dominating set of I(A3 ) − a0 (there are
q + 1 = 4 such sets per a0 ), proving strict half-vertex-criticality at q = 3.

                                                    9


     Finally, for q ≥ 3 and Type-(2, 2) 4-dominating sets D = {a1 , a2 } ⊔ {ℓ1 , ℓ2 } of I(Aq ): the pair
              2
{a1 , a2 } ( q2 choices) misses only the unique line ℓ1 = a1 a2 , forcing ℓ1 ∈ DB . A second line ℓ2 ̸= ℓ1
completes DB to dominate A iff ℓ1 ∩ ℓ2 ⊆ {a1 , a2 }, which holds precisely when ℓ2 ∥ ℓ1 (q − 1
choices), ℓ2 ∋ a1 with ℓ2 ̸= ℓ1 (q choices), or ℓ2 ∋ a2 with ℓ2 ̸= ℓ1 (q choices)—a disjoint union of
                                     2
3q − 1 choices. Thus #T2,2 = q2 (3q − 1). Choosing ℓ1 , ℓ2 =     ̸ b0 in a common parallel class yields
a 4-dominating set of I(Aq ) − b0 (and choosing a1 , a2 ̸= a0 yields one for I(Aq ) − a0 ). For q ≥ 4,
splits (3, 1) and (1, 3) fail since q ≥ 4 > 3 and q + 1 ≥ 5 > 3, so Dom4 (I(Aq )) = T2,2 ; at q = 3, split
(3, 1) yields precisely the q 2 + q = 12 sets (ℓ, {ℓ}) (total 288 + 12 = 300). Lemma 2.2 at b0 ∈ B
gives b(I(Aq )) ≤ q 2 − q < ∆.


6    Symmetric Biplanes, Triplanes, and the Line-Size Barrier
We first recall the classical Dembowski–Wagner symmetric design line-size bound [8] with a four-line
self-contained proof.
Lemma 6.1 (Symmetric Design Line-Size Bound; Dembowski–Wagner [8]). Let D = (A, B, I) be
any symmetric (v, k, λ)-design with k > λ ≥ 1. For any two distinct points a1 , a2 ∈ A, the line
L = a1 a2 = b∈ND (a1 )∩ND (a2 ) ND (b) satisfies:
           T

                  / ND (a1 ) ∩ ND (a2 ) intersects L in at most 1 point, and
(a) Every block b ∈
                                                            k−1
                                              |L| ≤ 1 +         ,
                                                             λ
                                               / ND (a1 ) ∩ ND (a2 ) meets L in exactly 1 point.
    with equality if and only if every block b ∈
(b) The distinct lines LA = {a1 a2 : {a1 , a2 } ∈ A2 } form a linear space on A (every unordered pair
                                                     

    of distinct points belongs to a unique line in LA ).
Proof. Let SB = ND (a1 ) ∩ ND (a2 ) (|SB | = λ). Counting pairs ({x, y}, b) with {x, y} ⊆ L (x ̸= y)
and x, y ∈ b gives λ |L|
                       2 in total; since the λ blocks of SB already contain all of L and contribute
  |L|
λ 2 , every block b ∈ B \ SB contains at most 1 point of L.
    Counting incidences (x, b) with x ∈ L and b ∈ B \ SB , each x ∈ L lies in k − λ blocks of B \ SB ,
which are pairwise disjoint as x varies over L, so |L|(k − λ) ≤ |B \ SB | = v − λ. Multiplying by λ
and using λ(v − 1) = k(k − 1) gives λ|L|(k − λ) ≤ λ(v − λ) = (k − λ)(k + λ − 1), and canceling
k − λ > 0 yields λ|L| ≤ k + λ − 1 (Lean 4 algebraic step: OV89.symmetric_design_line_bound).
    For (b), if x, y ∈ L = a1 a2 are distinct, then SB ⊆ ND (x) ∩ ND (y); since both sets have size λ,
they coincide, so xy = a1 a2 = L.

Theorem 6.2 (Biplane, Triplane, and General (v, k, λ) Non-Incidence Theorems). Let D = (A, B, I)
be a symmetric (v, k, λ)-design.
(a) All symmetric biplanes (λ = 2, k ≥ 5): Every symmetric biplane (v, k, 2) (v = 1 + k2 )
                                                                                                       

    with k ≥ 5 satisfies, for every vertex x ∈ V (I(D)),
                                                                                     !
                                                                                    v
                         γ I(D) = γ I(D) − x = 4,                #Dom4 I(D) =
                                                                              
                                                                                      .
                                                                                    2

(b) Symmetric triplanes (λ = 3, k ≥ 7): Every symmetric triplane (v, k, 3) (v = 1 + k(k − 1)/3)
    with k ≥ 7 satisfies γ(I(D) − x) ≥ 5 for every vertex x, and
                                                 !                  !               !
                                         v   X |ℓ|         |ℓ∗ |
                          #Dom5 I(D) = 2                                                              (3)
                                                      X
                                           −       −             ,
                                         2    ≥3
                                                 2   ∗  ≥3
                                                            2
                                                          ℓ∈LA          ℓ ∈LB

    where L≥3            ≥3
            A (resp. LB ) is the set of primal (resp. dual) lines of size at least 3. Whenever D
    possesses at least one 2-point primal or dual line, γ(I(D)) = 5, I(D) fails 5-vertex-criticality at
    every vertex, and b(I(D)) ≤ v − k = ∆ < 32 ∆.

                                                     10


(c) General symmetric (v, k, λ) design barrier (λ ≥ 2): For any two distinct points a1 , a2 ∈ A
    with SB = ND (a1 ) ∩ ND (a2 ), the (λ + 2)-element set D = {a1 , a2 } ∪ SB dominates I(D) if and
    only if |a1 a2 | = 2.
Proof. (c) In I(D), {a1 , a2 } misses precisely the λ blocks in SB = ND (a1 ) ∩ ND (a2 ), so {a1 , a2 } ∪ SB
dominates B. A point a ∈ A \ {a1 , a2 } fails to be dominated by SB in I(D) iff a is incident in D to
every block of SB , i.e. iff a ∈ a1 a2 \ {a1 , a2 }. Thus {a1 , a2 } ∪ SB dominates I(D) iff |a1 a2 | = 2.
(a) Biplanes (λ = 2, k ≥ 5). Here v = 1 + k2 ≥ 11 (Lean 4: OV89.biplane_non_vc_arith). Let
                                                     

x ∈ A (by duality). No 3-set D = DA ⊔ DB dominates I(D) − x: types (3, 0), (0, 3) leave at least
v − 4 ≥ 7 vertices uncovered; type (2, 1) with DB = {b} leaves at least k − 1 ≥ 4 > 2 = |DA |
points uncovered; type (1, 2) with DA = {a} leaves k ≥ 5 > 2 = |DB | blocks uncovered. Thus
γ(I(D) − x) ≥ 4 and γ(I(D)) ≥ 4.
    For |D| = 4 in I(D), splits (4, 0), (0, 4), (3, 1), (1, 3) fail since v − 4 ≥ 7 > 0 and k ≥ 5 > 3, so
every 4-dominating set has type (2, 2). For any pair DA = {a1 , a2 } ⊆ A, DB is uniquely forced to
be SB = ND (a1 ) ∩ ND (a2 ) (|SB | = 2). Because D is a biplane, those two distinct blocks intersect
in exactly λ = 2 points,  namely {a1 , a2 }, so |a1 a2 | = 2 for every pair.    By (c), DA 7→ DA ∪ SB is
a bijection from A2 onto Dom4 (I(D)), proving #Dom4 (I(D)) = v2 . Choosing a1 , a2 ∈ A \ {x}
                                                                            

yields a 4-dominating set of I(D) − x, so γ(I(D)) = γ(I(D) − x) = 4. (Note that the unique k = 4
biplane (7, 4, 2) = PG(2, 2) satisfies I(7, 4, 2) = I(PG(2, 2)) and I(7, 4, 2) = I(PG(2, 2)).)
(b) Triplanes (λ = 3, k ≥ 7). Here v = 1 + k(k − 1)/3 ≥ 15 and k − 1 ≥ 6 (Lean 4:
OV89.triplane_non_vc_arith). Let x ∈ A (by duality). No 4-set D = DA ⊔ DB dominates I(D) − x:
splits (4, 0), (0, 4) miss at least v − 5 ≥ 10 vertices; split (3, 1) misses at least k − 1 ≥ 6 > 3 points;
split (1, 3) misses k ≥ 7 > 3 blocks; and in split (2, 2) with DA = {a1 , a2 }, the two points a1 , a2 lie
in λ = 3 common blocks, at least one of which is outside DB (|DB | = 2) and therefore undominated
in I(D) − x. Thus γ(I(D) − x) ≥ 5 and γ(I(D)) ≥ 5.
    For |D| = 5 in I(D), splits (5, 0), (0, 5), (4, 1), (1, 4) fail since v − 5 ≥ 10 > 0 and k ≥ 7 > 4,
leaving only disjoint types (2, 3) and (3, 2). In type (2, 3), each pair DA = {a1 , a2 } uniquely
forces DB =SB (|SB | =        3) and dominates     I(D) iff |a1 a2 | = 2 by (c). By Lemma 6.1(b),        LA
                                                                                                |ℓ∗ |
partitions A2 , giving v2 − ℓ∈L≥3 |ℓ|         sets of type (2, 3), and  dually  v
                                                                                                       of type
                             P             
                                                                                   −
                                                                                     P
                                                                                         ∗   ≥3
                                     A
                                          2                                     2       ℓ ∈LB
                                                                                                  2
(3, 2). Summing yields (3). Whenever a 2-point primal or dual line exists, #Dom5 (I(D)) > 0, so
γ(I(D)) = 5 ≤ γ(I(D) − x) for every x, and Lemma 2.2 gives b(I(D)) ≤ v − k = ∆. (By contrast,
in the classical (15, 7, 3) triplane PG(3, 2), all 35 primal and 35 dual lines have size 3, so (3) gives
#Dom5 = 210 − 105 − 105 = 0 and γ(I(PG(3, 2))) = 6.)


7     Exact Bondage Numbers Across Six Infinite Parameter Series
      and the Fano Counterexample
Lemma 2.2 alone yields only upper bounds b(G) ≤ deg(x). We now prove matching exact lower
bounds across six infinite parameter series—including strictly sub-∆ exact bondage numbers for all
affine planes—and establish the self-contained Teschner counterexample b(I(PG(2, 2))) = 7.

7.1    Exact Bondage of Projective and Affine Incidence Graphs
Theorem 7.1 (Exact Bondage of Projective and Affine Incidence Graphs). (a) For every projec-
   tive plane Πq of order q ≥ 2 (Desarguesian or non-Desarguesian),
                                         b I(Πq ) = q + 1 = ∆ I(Πq ) .
                                                                       


                                                                                                     q d −1
(b) For every integer d ≥ 3 and prime power q ≥ 2, b(I(PG(d, q))) ≥ θq (d) =                          q−1     =
    ∆(I(PG(d, q))). In particular, for every (d, q) ̸= (3, 2),
                                                     qd − 1
                                 b I(PG(d, q)) =            = ∆ I(PG(d, q)) .
                                                                          
                                                     q−1

                                                     11


(c) For every finite affine plane Aq of order q ≥ 2 (Desarguesian or non-Desarguesian),

                                    b I(Aq ) = q < q + 1 = ∆ I(Aq ) .
                                                                      


Proof. In all three parts, the upper bounds follow from Theorems 3.1 and 5.1 together with
Lemma 2.2. For the lower bounds, let F be an arbitrary edge set and let SA = {a ∈ A : ∃b, (a, b) ∈
F } and SB = {b ∈ B : ∃a, (a, b) ∈ F } be its endpoint sets, so |SA | ≤ |F | and |SB | ≤ |F |.
(a) Projective planes I(Πq ) (|F | ≤ q). If SB = ∅, no points are covered by SB ; if |SB | ≥ 1,
fixing b1 ∈ SB (q + 1 points), each of the |SB | − 1 remaining lines of SB meets b1 in one point and
contributes at most q new points, so | b∈SB NΠq (b)| ≤ (q + 1) + (q − 1)q = q 2 + 1 < q 2 + q + 1 = |A|.
                                       S

Pick a point p ∈ A \ b∈SB NΠq (b). Then NΠq (p) ∩ SB = ∅, and in particular p ∈   / SA (otherwise any
                      S

incident edge (p, b) ∈ F would place p ∈ NΠq (b) with b ∈ SB ). Each a ∈ SA determines a unique
line pa ∈ NΠq (p). Since |SA | ≤ q < q + 1 = |NΠq (p)|, by the pigeonhole principle there exists a line
ℓ ∈ NΠq (p) disjoint from SA . Then the flag-type 2q-dominating set D(p, ℓ) = (ℓ\{p})⊔(NΠq (p)\{ℓ})
is incident to zero edges of F , so D(p, ℓ) still dominates I(Πq ) − F . Hence b(I(Πq )) ≥ q + 1.
(b) Higher-dimensional projective spaces I(PG(d, q)) (|F | ≤ θq (d) − 1). Since |SA | ≤
θq (d) − 1 < θq (d + 1) = |A|, pick a point p ∈ A \ SA . The number of projective lines through p is
(θq (d + 1) − 1)/q = θq (d), and each a ∈ SA lies on a unique line through p. Because |SA | < θq (d),
by the pigeonhole principle (cf. Bose–Burton [4]) there exists a projective line ℓ through p disjoint
from SA . Dually, |SB | ≤ θq (d) − 1 < |B|; picking a hyperplane H0 ∈ B \ SB , the (d − 2)-flats inside
H0 ∼ = PG(d − 1, q) index θq (d) dual pencils of hyperplanes containing H0 , and each b ∈ SB meets
H0 in a unique (d − 2)-flat. Thus there exists a dual pencil L⊥ containing H0 and disjoint from SB .
The 2(q + 1)-dominating set D = ℓ ⊔ L⊥ is incident to zero edges of F and therefore still dominates
I(PG(d, q)) − F . Hence b(I(PG(d, q))) ≥ θq (d) = ∆.
(c) Affine planes I(Aq ) (|F | ≤ q−1). Because Aq has q+1 parallel classes and |SB | ≤ q−1 < q+1,
there exists a parallel class P disjoint from SB . The q lines of P partition A; since |SA | ≤ q − 1 < q,
there exists a line ℓ0 ∈ P disjoint from SA . Then the (2q − 1)-dominating set D = ℓ0 ⊔ (P \ {ℓ0 })
is incident to zero edges of F and therefore still dominates I(Aq ) − F . Hence b(I(Aq )) ≥ q.

7.2    Exact Bondage of Complement Graphs via Kill-Counting Barriers
For the non-incidence complements I(Πq ), I(D) (biplanes), and I(Aq ), minimum dominating sets
have size 4 (or 3 for A2 ), so an edge set F of size ∆ − 1 (or q 2 − q − 1) typically intersects every
minimum dominating set. We instead count the maximum number of minimum dominating sets
that F can destroy via single-edge and double-edge cutoffs, and prove that this count is strictly
smaller than the total number of minimum dominating sets.

Theorem 7.2 (Exact Bondage of Projective, Biplane, and Affine Complement Graphs). (a)
   Projective plane complements: For every projective plane Πq of order q ≥ 3 (Desarguesian
   or non-Desarguesian),
                                b I(Πq ) = q 2 = ∆ I(Πq ) .
                                                         


(b) Symmetric biplane complements: For every symmetric biplane D = (v, k, 2) (v = 1 + k2 )
                                                                                                      

    with k ≥ 5,
                             b I(D) = v − k = ∆ I(D) .
                                                     


(c) Affine plane complements: For every finite affine plane Aq of order q ≥ 2 (Desarguesian
    or non-Desarguesian),

                                 b I(Aq ) = q 2 − q < q 2 − 1 = ∆ I(Aq ) .
                                                                          


Proof. In every case the upper bound follows from Theorems 4.2(c), 5.1(b), 6.2(a), and Lemma 2.2.
For a Type-(2, 2) dominating set D = {a1 , a2 } ⊔ {ℓ1 , ℓ2 } of a non-incidence graph G = I(S) and an

                                                   12


edge set F ⊆ E(G), D fails to dominate G − F if and only if some vertex x ∈ A \ DA loses all its
edges to DB (either 1 edge if x lies on one line of DB , or 2 edges if x lies on neither), or some block
m ∈ B \ DB loses all its edges to DA (either 1 edge if m contains one point of DA , or 2 edges if m
contains neither). Thus the total number K(F ) of sets in a subfamily F ⊆ Dom4 (G) destroyed by
F is bounded by the sum of four counts:

                            K(F ) ≤ K1B (F ) + K1A (F ) + K2A (F ) + K2B (F ),

where K1B (F ) counts single-edge cutoffs of a block m ∈ B \ DB via (x, m) ∈ F with x ∈ DA , K1A (F )
counts single-edge cutoffs of a point x ∈ A \ DA via (x, m) ∈ F with m ∈ DB , K2A (F ) counts
double-edge cutoffs at x ∈ A via a pair (x, ℓ1 ), (x, ℓ2 ) ∈ F , and K2B (F ) counts double-edge cutoffs
at m ∈ B via a pair (a1 , m), (a2 , m) ∈ F . We apply Lemma 2.3 to bound K(F ) < |F| in each
family.
(a) Projective plane complements I(Πq ) (q ≥ 3). Let F = Dom4 (I(Πq )), of cardinality
Tot = q 2 (q + 1)(q 2 + q + 1) (Theorem 4.2(c)), and let |F | = r = q 2 − 1. By point–block duality,
assume without loss of generality that a := maxx∈A sx ≥ maxm∈B tm .
• Single-edge counts: Fix an edge (x, m) ∈ F (x ∈    / m). For K1A (F ), m ∈ DB and x lies on
  the other line ℓ′ ∈ DB . If m = ℓ1 = a1 a2 , then ℓ′ = ℓ2 meets m at one of its q + 1 points p
  (determining ℓ2 = xp) and the second point of DA has q choices on m \ {p}: q(q + 1) sets. If
  m = ℓ2 , then ℓ′ = ℓ1 meets m at p (q + 1 choices, determining ℓ1 = xp) and the second point
  of DA has q − 1 choices on ℓ1 \ {p, x}: (q + 1)(q − 1) sets. Hence each edge contributes at
  most C := q(q + 1) + (q + 1)(q − 1) = 2q 2 + q − 1 to K1A (F ), and dually at most C to K1B (F ).
  Moreover, every set counted in K1B (F ) via an edge at a fixed point x∗ has x∗ ∈ DA ; the total
  number of 4-dominating sets containing x∗ ∈ DA is M := 2q(v − 1) = 2q 3 + 2q 2 . Separating the
  max-degree vertex x∗ (degF (x∗ ) = a) gives

                          K1B (F ) ≤ min(aC, M ) + (r − a)C,           K1A (F ) ≤ rC.

• Double-edge counts: A pair of edges (x, ℓ1 ), (x, ℓ2 ) ∈ F fixes DB = {ℓ1 , ℓ2 } and its unique
  intersection p = ℓ1 ∩ ℓ2 , leaving 2q choices for the second point of DA on (ℓ1 ∪ ℓ2 ) \ {p}. Dually,
  a pair (a1 , m), (a2 , m) ∈ F fixes DA = {a1 , a2 } and ℓ1 = a1 a2 , leaving 2q choices for ℓ2 . Thus
                                                                 (2)      (2)
  K2A (F ) + K2B (F ) ≤ 2q(PA + PB ) = q P (2) , where P (2) = PA + PB satisfies Lemma 2.3(f).
Therefore K(F ) ≤ min(aC, M ) + (r − a)C + rC + q P (2) . For q ∈ {3, 4, 5} direct finite evaluation
and for all q ≥ 6 a four-regime split in a (a ≤ q + 1, q + 1 < a ≤ 49 r, 49 r < a ≤ q 2 − q via convexity
of a positive-leading-coefficient quadratic, and a > q 2 − q) prove

                min(aC, M ) + (r − a)C + rC + q P (2) < q 2 (q + 1)(q 2 + q + 1) = Tot

for all q ≥ 3 and all 1 ≤ a ≤ q 2 −1, kernel-checked in Lean 4 (OV89.pi_comp_bondage_barrier_all_q).
Thus at least one 4-dominating set survives, proving b(I(Πq )) = q 2 .
                biplane complements I(D) (k ≥ 5, v = 1+ k2 ). Here F = Dom4 (I(D)) has size
                                                                       
(b) Symmetric
Tot = v2 (Theorem 6.2(a)), with D(a1 , a2 ) = {a1 , a2 } ∪ (ND (a1 ) ∩ ND (a2 )). Let |F | = r = v − k − 1,
        

and by duality assume a := maxx sx ≥ b := maxm tm (with a + b ≤ r + 1).
• Single-edge counts: An edge (x, m) ∈ F (x ∈/ m) destroys D(x, a′ ) in K1B (F ) iff a′ ∈ ND (m) (k
  choices). At the max-degree point x with incident blocks m1 , . . . , ma , any two distinct blocks
                                      ∗

  intersect in λ = 2 points, so m1 covers k points and each subsequent mi (i ≥ 2) contributes
  at most k − 2 new points inside A \ {x∗ }. Hence the a edges at x∗ together kill at most
  min(v − 1, k + (a − 1)(k − 2)) = min(v − 1, a(k − 2) + 2) sets, giving

                        K1B (F ) ≤ sA := min v − 1, a(k − 2) + 2 + (r − a)k,
                                                                   

                        K1A (F ) ≤ sB := min v − 1, b(k − 2) + 2 + (r − b)k ≤ rk.
                                                                   


                                                    13


• Double-edge counts: Each pair (x, b1 ), (x, b2 ) ∈ F fixes DB = {b1 , b2 } and hence uniquely
  determines DA = ND (b1 ) ∩ ND (b2 ) (at most 1 set), and dually each pair (a1 , m), (a2 , m) ∈ F
  determines at most 1 set. Thus K2A (F ) + K2B (F ) ≤ PA + PB = P (2) /2, with P (2) bounded by
  Lemma 2.3(f).
Doubling gives 2K(F ) ≤ 2(sA + sB ) + P (2) < v(v − 1) = 2Tot for all 5 ≤ k ≤ 15 (Lean 4:
OV89.biplane_kill_small_k_5_to_15) and for all k ≥ 16 via a four-regime polynomial/convex-
quadratic barrier using sB ≤ rk (Lean 4: OV89.biplane_comp_bondage_barrier_k_ge16). Hence at
least one 4-dominating set survives, proving b(I(D)) = v − k.
(c) Affine plane complements I(Aq ) (q ≥ 2). For q = 2, |A| = 4, |B| = 6, and I(A2 ) has 6
minimum 3-dominating sets D(ℓ) = ℓ ⊔ {ℓ} (ℓ ∈ B). For any single edge e = (a, b) ∈ E(I(A2 ))
(a ∈
   / b), pick a line ℓ ∈ B meeting b in one point and not containing a (there are 2 such lines);
then a ∈/ ℓ, b ̸= ℓ, and b retains its non-incident point in ℓ, so D(ℓ) still dominates I(A2 ) − e (also
kernel-checked in Lean 4: OV89.ag22_comp_exact_bondage_2). Thus b(I(A2 )) = 2 = q 2 − q.
    Now let q ≥ 3, let F = T2,2 ⊆ Dom4 (I(Aq )) be the subfamily of Type-(2, 2) 4-dominating sets,
                  2
of size Tot = q2 (3q − 1) (2Tot = Tot2 := q 2 (q 2 − 1)(3q − 1)), and let |F | = r = q 2 − q − 1 with
max degrees a = maxx sx , b = maxm tm (1 ≤ a, b ≤ r, a + b ≤ r + 1).
• Single-edge counts: Fix (x, m) ∈ F (x ∈   / m). For K1B (F ), x ∈ DA and m contains the other
  point a ∈ DA (q choices on m, fixing ℓ1 = xa′ ); among the 3q − 1 valid secondary lines ℓ2 , only
         ′

  ℓ2 = m is forbidden (since m ∈  / DB ), giving CA := q(3q − 2) = 3q 2 − 2q sets per edge, capped
  at MA := (q − 1)(3q − 1) per fixed point x (all sets in T2,2 with x ∈ DA ). For K1A (F ), m ∈ DB
              2

  and x lies on the other line ℓ′ ∈ DB :
    – If m = ℓ1 , then either ℓ2 ∥ m (1 line through x, 2q pairs on m) or ℓ2 meets m at a1 (q choices
                                                            

      for a1 , ℓ2 = xa1 , q − 1 choices for a2 ∈ m \ {a1 }): 23 q(q − 1) sets.
    – If m = ℓ2 , then either ℓ1 ∥ m (1 line through x, q−1        pairs in ℓ1 \ {x}) or ℓ1 meets m at a1
                                                                 
                                                             2
      (q choices for a1 , ℓ1 = xa1 , q − 2 choices for a2 ∈ ℓ1 \ {a1 , x}): 12 (3q − 1)(q − 2) sets.
   Summing gives CB := 3q 2 − 5q + 1 sets per edge, capped at MB := q(q − 1)(3q − 1) per fixed
   line m (all sets in T2,2 with m ∈ DB ). Hence

    K1B (F ) ≤ sA := min(aCA , MA ) + (r − a)CA ,          K1A (F ) ≤ sB := min(bCB , MB ) + (r − b)CB .

• Double-edge counts: On the B-side, a pair (a1 , m), (a2 , m) ∈ F fixes DA = {a1 , a2 }, killing
  at most 3q − 1 sets, so K2B (F ) ≤ (3q − 1)PB . On the A-side, a pair (x, m1 ), (x, m2 ) ∈ F
  fixes DB = {m1 , m2 }: if m1 and m2 intersect at p, then p ∈ DA and the other point lies on
  (m1 ∪ m2 )\ {p}, giving 2(q − 1) sets; if m1 ∥ m2 , then DA is any pair on m1 or any pair on m2 ,
  giving 2 2q = q(q − 1) = 2(q − 1) + (q − 2)(q − 1) sets. Letting ParA = ParA2 /2 be the number
  of parallel edge pairs sharing a point x ∈ A, we obtain

                               K2A (F ) ≤ 2(q − 1)PA + (q − 2)(q − 1)ParA .

   To bound ParA2 , fix a line m∗ with degF (m∗ ) = b in parallel class c∗ . For each x ∈ A, let dx,c
   be the number of edges of F at x to lines in parallel class c; since the q lines of class c partition
   A, exactly one line of class c contains x (hence is non-adjacent to x in I(Aq )), so dx,c ≤ q − 1
   unconditionally. For c ̸= c∗ , dx,c ≤ q − 1 gives dx,c (dx,c − 1) ≤ (q − 2)dx,c ≤ q dx,c . In class c∗ ,
   write dx,c∗ = ux + vx , where ux ∈ {0, 1} is the indicator of (x, m∗ ) ∈ F and vx counts edges of F
   at x to lines in c∗ \ {m∗ }: if ux = 1, then x ∈
                                                  / m∗ , so the unique line of c∗ through x differs from
   m , forcing vx ≤ q − 2 and (ux + vx )(ux + vx − 1) = (vx + 1)vx ≤ (q − 1)vx ≤ q vx ; if ux = 0,
     ∗

   then vx ≤ q − 1 gives (ux + vx )(ux + vx − 1) = vx (vx − 1) ≤ (q − 2)vx ≤ q vx . Summing over all
   x ∈ A and all c counts every edge of F not incident to m∗ once, giving
                                          X q+1
                                ParA2 =             dx,c (dx,c − 1) ≤ q(r − b),
                                            X

                                          x∈A c=1


                                                     14


                                                             (2)
    together with the immediate inequality ParA2 ≤ PA (every parallel edge pair at x is an edge
    pair at x).
                                                       (2)               (2)
Doubling gives 2K(F ) ≤ 2(sA + sB ) + 2(q − 1)PA + (3q − 1)PB + (q − 2)(q − 1)ParA2 < Tot2
                                               (2)
for q ∈ {3, 4, 5} using ParA2 ≤ min(q(r − b), PA ) (Lean 4: OV89.ag_comp_kill_small_q_3_to_5)
and for all q ≥ 6 via a seven-regime analytic barrier using Lemma 2.3(a)–(e) (Lean 4: OV89.ag_
comp_bondage_barrier_q_ge6). Thus at least one Type-(2, 2) 4-dominating set survives, proving
b(I(Aq )) = q 2 − q.

7.3     Self-Contained Disproof of Teschner’s Conjecture via I(PG(2, 2))
Theorem 7.3 (Self-Contained Fano Counterexample and Projective-Plane Dichotomy). Let
G7 = I(PG(2, 2)) be the 14-vertex, 4-regular non-incidence graph of the Fano plane (the bi-
partite complement of the Heawood graph, classically known as the co-Heawood graph; |E(G7 )| = 28,
∆ = 4). Then:

(a) γ(G7 ) = 4, G7 is 4-vertex-critical, and #Dom4 (G7 ) = 98 (comprising 84 Type-(2, 2) sets, 7
    Type-(3, 1) sets, and 7 Type-(1, 3) sets).
(b) GL(3, 2) acts transitively on the 28 edges of G7 , and G7 has exact bondage number
                                                7            3
                                    b(G7 ) = 7 = ∆(G7 ) > 6 = ∆(G7 ),
                                                4            2
      providing a 14-vertex counterexample to Teschner’s conjecture (1) (strictly smaller in order
      and higher in b/∆ ratio than Yavari’s 18-vertex cubic bipartite counterexample with b = 5 =
      3 ∆ [22]).
      5


(c) Across the class {I(Πq ), I(Πq ) : q ≥ 2} of incidence and non-incidence graphs of all finite
    projective planes (Desarguesian or non-Desarguesian), G7 = I(PG(2, 2)) is the unique graph
    that is γ-vertex-critical or violates Teschner’s bound (1).

Proof. (a) By Theorem 4.2(a)–(b), γ(G7 ) = 4 and G7 is 4-vertex-critical. In PG(2, 2) (q = 2),
every line has q + 1 = 3 points, so split (3, 1) yields 7 sets (ℓ, {ℓ}) and split (1, 3) yields 7 dual sets
({p}, N (p)), while Type-(2, 2) yields 2q 72 = 84 sets, totaling 84 + 7 + 7 = 98 (kernel-checked in
Lean 4: OV89.concrete_exact_dom_counts and OV89.pg22_comp_4vc_all_verts_and_b_le_7).
    (b) In the vector model F32 \ {0}, an edge of G7 is a pair (p, h) ∈ (F32 \ {0})2 with p · h = 1.
Given any two such pairs (p, h) and (p′ , h′ ), extending p to a basis of F32 with the remaining two
basis vectors in h⊥ (and similarly for (p′ , h′ )) gives a matrix M ∈ GL(3, 2) sending p 7→ p′ and
(M −1 )T h = h′ , proving edge transitivity (explicitly verified over all 168 elements of GL(3, 2) in
src/verify_ov89.py). By edge transitivity, any bondage set of size at most 6 may be assumed
to contain a fixed edge e0 . An exact branch-and-bound hitting-set search over all 98 minimum
dominating sets of G7 (src/verify_ov89.py, zero floats, AST (0,0,0)) certifies that no edge
set of size ≤ 6 containing e0 destroys all 98 sets, proving b(G7 ) ≥ 7. Conversely, for the cyclic
difference-set presentation {i, i + 1, i + 3} (mod 7) of PG(2, 2), the explicit 7-edge set

                    F7 = {(0, 2), (1, 3), (2, 0), (3, 0), (3, 2), (4, 2), (5, 2)} ⊂ E(G7 )

destroys all 98 minimum dominating sets of G7 , kernel-checked in Lean 4 (OV89.pg22_comp_4vc_all
_verts_and_b_le_7), proving b(G7 ) = 7 > 6 = 23 ∆(G7 ).
    (c) Immediate from Theorems 3.1(a), 4.2(c), 7.1(a), 7.2(a), and parts (a)–(b).


8      Formal Verification in Lean 4 and Exact Integer Cross-Checks
All theorems in Sections 2–7 are proved analytically without SAT solvers. The accompanying
artifact bundle provides two independent machine-verified layers:

                                                     15


1. Zero-import Lean 4.36.0 formalization (lean/OV89UniversalDesignBondageDichotomies
   .lean): Compiles cleanly under lean -DwarningAsError=true with zero external imports,
   zero sorry, zero native_decide, and zero Classical.choice. All 57/57 public theorems are
   audited via #print axioms (data/lean_axioms_audit.txt), depending at most on propext and
   Quot.sound:

    • Abstract bipartite graph theory (Part 0, 7 theorems): formalizes BipGraph, IsDomSet, Is
      DomMinusA/B, isolateA/B, proves the abstract Isolating-Vertex Barrier (isolating_vert
      ex_barrier_A, isolating_vertex_barrier_B), and proves the universal bipartite degree-
      pair lemmas (sumPair2_le_sum_mul_pred, sumPair2_le_maxdeg, sumPair2_add_indicator,
      bipartite_star_split_pair2).
    • Universal domination and non-VC theorems (Parts 1–4, 20 theorems): kernel-checks the all-q
      projective-plane, all-(d, q) projective incidence and unique (3, 2) exception, exact division-free
      θq (m) rank-drop, all-q affine point- and line-deletion, symmetric design line-bound algebraic
      step, biplane, and triplane inequalities.
    • Choice-free Int polynomial positivity engine and all-q/all-k exact bondage barriers (Part 5,
      16 theorems): formalizes list-polynomial arithmetic, shift composition compShift, positivity
      reflection (evalP_nonneg_of_shift, evalP_pos_of_shift), integer quadratic convexity (conv
      ex_quad_lt_int), and the three infinite-parameter kill-counting barriers: pi_comp_bondage_
      barrier_all_q (all q ≥ 3), biplane_kill_small_k_5_to_15 + biplane_comp_bondage_barrier
      _k_ge16 (all k ≥ 5), and ag_comp_kill_small_q_3_to_5 + ag_comp_bondage_barrier_q_ge6
      (all q ≥ 3).
    • Sound concrete checker, design/affine axioms, all-vertex non-VC, and exact bondage (Part 6,
      14 theorems): fixes the miss-count-0 edge case in hasNo3DomBip (with regression test
      hasNo3DomBip_miss0_regression and soundness proof hasNo3DomExhaustive_sound_splits),
      certifies symmetric design and affine-plane parallel-postulate axioms (concrete_designs
      _and_affine_axioms_valid), verifies every vertex (∀a, ∀b) for non-VC on I(PG(2, 2)),
      I(PG(2, 3)), I(AG(2, 3)) (all 12 lines), I(Paley(11, 5, 2)), and I(Kummer(16, 6, 2)), verifies
      7 graph-computed exact #Dom counts (concrete_exact_dom_counts), and kernel-checks
      exact bondage for I(AG(2, 2)) (b = 2), I(AG(2, 2)) (b = 2), I(PG(2, 2)) (b = 3), I(AG(2, 3))
      (b = 3), and 4-VC + 7-edge witness for I(PG(2, 2)).

2. Pure-stdlib zero-float Python suite (src/verify_ov89.py, tests/test_ov89.py): Self-
   audited AST (0,0,0) (zero float literals, zero float() calls, zero true-division /), with 10/10
   side-effect-free pytest -W error checks (never overwriting data/ov89_results.json), verifying
   19 concrete geometries, 9 exact bondage certificates (including exhaustive b(I(PG(2, 2))) = 7
   via GL(3, 2) edge transitivity), and positive kill-barrier margins across finite parameter grids
   (Table 2).

Remark 8.1 (Honest Formalization Boundary). The Lean 4 kernel file formally proves the abstract
bipartite isolating-vertex barrier, the bipartite degree-pair lemmas, all universal algebraic and
kill-counting barrier inequalities (taking the geometric covering, rank-drop, and single/double-edge
kill counts as hypotheses), and 14 concrete graph-level design, all-vertex non-VC, #Dom, and
exact bondage theorems. The reductions from abstract projective/affine/design incidence axioms
to those hypotheses (vector-space spans, incidence double-counting, and kill-count enumerations)
are proved analytically in Sections 3–7. For the b(I(PG(2, 2))) ≥ 7 lower bound, Lean 4 verifies
4-VC, #Dom4 = 98, and the 7-edge upper-bound witness, while the exhaustive no-≤ 6-edge
lower bound and GL(3, 2) edge-transitivity check reside in the pure-integer Python suite; similarly,
OV89.ag23_inc_exact_bondage_3 kernel-checks the 3-edge witness for I(AG(2, 3)) against its 12
parallel-class 5-dominating sets (whose exhaustiveness is verified in Python, while b ≤ 3 already
follows from isolating any line via Lemma 2.2 and Theorem 5.1(a)).


                                                  16


Table 2: Exact integer verification across 19 finite geometries in src/verify_ov89.py
(data/ov89_results.json, AST (0,0,0)). Exact bondage values marked with ⋆ are independently
certified by exhaustive branch-and-bound in Python (and in Lean 4 for I(AG(2, 2)), I(AG(2, 2)),
I(PG(2, 2)), I(AG(2, 3)), plus 7-edge witness for I(PG(2, 2))); for I(AG(2, 3)) (6† ), Python verifies
the explicit 6-edge isolating witness against all 300 minimum dominating sets while the lower bound
b ≥ 6 is kernel-checked in Lean 4 (OV89.ag_comp_kill_small_q_3_to_5).
    Series      Geometry                   (|A|, |B|) γ(I) b(I)     γ(I)     I VC? Exact b(I)         #Domγ (I)
                                                             ⋆                             ⋆
    Projective PG(2, 2)                     (7, 7)     4   3          4        Yes        7               98
    planes     PG(2, 3)                    (13, 13)    6   4⋆         4        No          9              468
               PG(2, 4)                    (21, 21)    8   5          4        No         16             1,680
               PG(2, 5)                    (31, 31)   10   6          4        No         25             4,650
    Higher     PG(3, 2)                    (15, 15)   6    ≥7         6        Yes       open         0 (#Dom5 )
    projective PG(4, 2)                    (31, 31)   6    15         8        Yes       open             —
               PG(3, 3)                    (40, 40)   8    13         6        No        ≤ 27             —
    Affine      AG(2, 2)                     (4, 6)   3    2⋆         3        No         2⋆               6
    planes      AG(2, 3)                    (9, 12)   5    3⋆         4        Half       6†              300
                AG(2, 4)                   (16, 20)   7    4          4        No         12             1,320
                AG(2, 5)                   (25, 30)   9    5          4        No         20             4,200
    Biplanes    Paley(11, 5, 2)            (11, 11)   5    5⋆         4        No         6⋆              55
                Kummer(16, 6, 2)           (16, 16)   6    —          4        No         10              120
                QR4 (37, 9, 2)             (37, 37)   —    —          4        No         28              666
    Triplanes   Hall I–V (15, 7, 3) [16]   (15, 15)   6    —      6, 5, 5, 5, 5 I only ≤ 8 (II–V) 0, 96, 144, 168, 168


9    Open Problems
Our classification sharpens four open problems at the boundary of vertex-criticality and exact
bondage in finite geometries:

Open Problem 9.1 (Asymptotic Bondage of Binary Projective Complements I(PG(d, 2))). By
Theorem 4.2(b), I(PG(d, 2)) (∆ = 2d ) is the only infinite series of projective-space incidence or
non-incidence graphs that remains γ-vertex-critical for all d ≥ 2, attaining b(I(PG(2, 2))) =
7 = 74 ∆ (Theorem 7.3). Does b(I(PG(d, 2))) > 32 · 2d hold for every d ≥ 2, and what is
lim inf d→∞ b(I(PG(d, 2)))/2d ?

Open Problem 9.2 (Exact Bondage of Higher-Dimensional Non-Binary Complements I(PG(d, q))).
Theorem 7.2(a) proves b(I(Πq )) = q 2 = ∆ at d = 2 for all q ≥ 3. Does the exact equality
b(I(PG(d, q))) = q d = ∆ extend to all d ≥ 3 and all q ≥ 3?

Open Problem 9.3 (Triplanes Without 2-Point Lines). By Theorem 6.2(b), every symmetric
triplane (v, k, 3) (k ≥ 7) with at least one 2-point primal or dual line satisfies b(I(D)) ≤ ∆. Besides
PG(3, 2) ((15, 7, 3)), does there exist any symmetric triplane (v, k, 3) (k > 7) in which every primal
and dual line has size at least 3 (so that #Dom5 (I(D)) = 0 and γ(I(D)) ≥ 6)?

Open Problem 9.4 (Biplane Incidence Graphs and Polar Spaces). We have shown that b(I(D)) =
v −k = ∆ for every biplane (v, k, 2) with k ≥ 5, and verified b(I(Paley(11, 5, 2))) = 5 = k. Does I(D)
fail γ-vertex-criticality with b(I(D)) = k for every biplane with k ≥ 5, and do any finite generalized
quadrangles GQ(s, t) or symplectic/orthogonal polar spaces yield γ-vertex-critical graphs violating
Teschner’s bound?


References
 [1] Douglas Bauer, Frank Harary, Juhani Nieminen, and Charles L. Suffel. Domination alteration
     sets in graphs. Discrete Mathematics, 47:153–161, 1983.


                                                           17


 [2] Thomas Beth, Dieter Jungnickel, and Hanfried Lenz. Design Theory, volume 1. Cambridge
     University Press, Cambridge, 2nd edition, 1999.
 [3] Aart Blokhuis. On the size of a blocking set in PG(2, p). Combinatorica, 14(1):111–114, 1994.
 [4] Raj Chandra Bose and Richard C. Burton. A characterization of flat spaces in a finite geometry
     and the uniqueness of the Hamming and the MacDonald codes. Journal of Combinatorial
     Theory, 1(1):96–104, 1966.
 [5] Robert C. Brigham, Phyllis Z. Chinn, and Ronald D. Dutton. Vertex domination-critical
     graphs. Networks, 18(3):173–179, 1988.
 [6] Aiden A. Bruen. Baer subplanes and blocking sets. Bulletin of the American Mathematical
     Society, 76(2):342–344, 1970.
 [7] Aiden A. Bruen. Blocking sets in finite projective planes. SIAM Journal on Applied Mathematics,
     21(3):380–392, 1971.
 [8] Peter Dembowski and Ascher Wagner. Some characterizations of finite projective spaces.
     Archiv der Mathematik, 11:465–469, 1960.
 [9] John Frederick Fink, Michael S. Jacobson, Lael F. Kinch, and John Roberts. The bondage
     number of a graph. Discrete Mathematics, 86(1–3):47–57, 1990.
[10] Miranca Fischermann, Dieter Rautenbach, and Lutz Volkmann. Remarks on the bondage
     number of planar graphs. Discrete Mathematics, 260(1–3):57–67, 2003.
[11] Felix Goldberg, Deepak Rajendraprasad, and Rogers Mathew. Domination in designs, 2014.
[12] Bert L. Hartnell and Douglas F. Rall. Bounds on the bondage number of a graph. Discrete
     Mathematics, 128(1–3):173–177, 1994.
[13] Teresa W. Haynes, Stephen T. Hedetniemi, and Peter J. Slater. Fundamentals of Domination
     in Graphs. Marcel Dekker, New York, 1998.
[14] Tamás Héger and Zoltán Lóránt Nagy. Dominating sets in projective planes. Journal of
     Combinatorial Designs, 25(7):293–309, 2017.
[15] James W. P. Hirschfeld. Projective Geometries over Finite Fields. Oxford University Press,
     Oxford, 2nd edition, 1998.
[16] Jr. Marshall Hall. Hadamard matrices of order 16. Research Summary 36-10, Vol. 1, Jet
     Propulsion Laboratory, California Institute of Technology, 1961.
[17] David P. Sumner and Pattie Blitch. Domination critical graphs. Journal of Combinatorial
     Theory, Series B, 34(1):65–76, 1983.
[18] Ulrich Teschner. A counterexample to a conjecture on the bondage number of a graph. Discrete
     Mathematics, 122(1–3):393–395, 1993.
[19] Ulrich Teschner. The bondage number of a graph G can be much greater than ∆(G). Ars
     Combinatoria, 43:81–87, 1996.
[20] Ulrich Teschner. New upper bounds for the bondage number of a graph. Discrete Mathematics,
     171(1–3):249–259, 1997.
[21] Jun-Ming Xu. On bondage numbers of graphs: a survey with some comments. International
     Journal of Combinatorics, 2013:595210, 2013.
[22] Yousof Yavari. A counterexample to Teschner’s bondage-number conjecture, 2026.


                                                18
