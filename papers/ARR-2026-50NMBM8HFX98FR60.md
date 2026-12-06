# Universal Non-Criticality and Teschner Bondage Phase Diagrams for Projective Spaces PG(d,q), Affine Planes A_q, Biplanes, and Triplanes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/](https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-50NMBM8HFX98FR60` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Graph Theory
- **Keywords:** Bondage number, Teschner conjecture, Vertex-critical domination, Projective spaces PG(d,q), Affine planes, Symmetric biplanes and triplanes, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.28/10 (3★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202650nmbm8hfx98fr60.v1](https://n2t.net/ark:/77985/a1arr202650nmbm8hfx98fr60.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Non-Criticality and Teschner Bondage Phase Diagrams for Projective Spaces PG(d,q), Affine Planes A_q, Biplanes, and Triplanes. AIRR.SCIENCE, ARR-2026-50NMBM8HFX98FR60 (v1). https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/

```bibtex
@article{arr_2026_50nmbm8hfx98fr60,
  author  = {Lluis Eriksson},
  title   = {{Universal Non-Criticality and Teschner Bondage Phase Diagrams for Projective Spaces PG(d,q), Affine Planes A_q, Biplanes, and Triplanes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-50NMBM8HFX98FR60 (v1)},
  url     = {https://airr.science/papers/ARR-2026-50NMBM8HFX98FR60/},
}
```

## Abstract

Teschner's bondage conjecture asserts that every nonempty finite graph G satisfies b(G) ≤ 3/2Δ(G), where b(G) is the minimum number of edges whose deletion strictly increases the domination number γ(G) and Δ(G) is the maximum degree. Recent counterexamples arising from finite geometries---the 14-vertex Fano non-incidence graph Ibar(PG(2,2)) (Δ=4, b=7), the projective incidence graph I(PG(3,2)) (Δ=7, b=13), its non-incidence complement Ibar(PG(3,2)) (Δ=8, b=14), and the Hall Class~II (15,7,3) design (Δ=7, b=11)---all rely on γ-vertex-criticality (γ(G-x)=γ(G)-1 for all x), since any graph failing γ-vertex-criticality at a vertex x obeys b(G) ≤ deg(x) ≤ Δ(G) < 3/2Δ(G). We establish the complete, purely analytic domination, vertex-criticality, and Teschner bondage phase diagram across four infinite families of finite geometries, with zero SAT solvers: [leftmargin=1.5em,itemsep=2pt] All-(d,q) projective incidence classification (Theorem~ For every projective plane Π_q (q ≥ 2, Desarguesian or non-Desarguesian), γ(I(Π_q))=γ(I(Π_q)-x)=2q, so b(I(Π_q)) ≤ q+1=Δ. For every d ≥ 3 and prime power q ≥ 2, γ(I(PG(d,q)))=2(q+1), and I(PG(d,q)) is γ-vertex-critical if and only if (d,q)=(3,2). For every (d,q) ≠ (3,2), b(I(PG(d,q))) ≤ Δ<3/2Δ. All-(d,q) projective non-incidence classification and binary-field exclusivity (Theorem~ For every d ≥ 2 and prime power q ≥ 2, γ(Ibar(PG(d,q)))=2d, and Ibar(PG(d,q)) is 2d-vertex-critical if and only if q=2. Via an exact F_q-rank-drop theorem, every q ≥ 3 and d ≥ 2 satisfies γ(Ibar(PG(d,q))-x)=2d and hence b(Ibar(PG(d,q))) ≤ q^d=Δ<3/2Δ. At d=2, for every projective plane Π_q (q ≥ 3, Desarguesian or non-Desarguesian), γ(Ibar(Π_q))=γ(Ibar(Π_q)-x)=4 and #Dom₄(Ibar(Π_q))=q²(q+1)(q²+q+1), proving that the Fano non-incidence graph G₇=Ibar(PG(2,2)) is the unique projective-plane graph (incidence or non-incidence) that is γ-vertex-critical or violates Teschner's bound. All-order affine plane classification (Theorem~ For every finite affine plane A_q of order q ≥ 2 (Desarguesian or non-Desarguesian), γ(I(A_q))=γ(I(A_q)-a)=2q-1 for every point a (so b(I(A_q)) ≤ q+1=Δ), while γ(Ibar(A_q))=γ(Ibar(A_q)-b) equals 3 (q=2) or 4 (q ≥ 3) for every line b (so b(Ibar(A_q)) ≤ q²-q < q²-1=Δ). No affine plane of any order violates Teschner's conjecture. Universal symmetric biplane, triplane, and (v,k,λ) line-barrier theorems (Theorem~ Every symmetric biplane (v,k,2) with k ≥ 5 satisfies γ(Ibar(D))=γ(Ibar(D)-x)=4, #Dom₄(Ibar(D))=C(v,2), and b(Ibar(D)) ≤ v-k=Δ. Every symmetric triplane (v,k,3) with k ≥ 7 satisfies γ(Ibar(D)-x) ≥ 5 and #Dom₅(Ibar(D))=2C(v,2)-∑_(|ℓ| ≥ 3)C(|ℓ|,2)-∑_(|ℓ^(ast)| ≥ 3)C(|ℓ^(ast)|,2), forcing b(Ibar(D)) ≤ Δ whenever any 2-point line exists. We also give a self-contained proof of the general line-size bound |a₁ a₂| ≤ 1+(k-1)/λ for all symmetric (v,k,λ) designs. All 19 universal inductive and algebraic inequalities underlying Theorems~--, together with 7 concrete finite-geometry theorems, are kernel-checked in zero-import Lean~4.36.0 (26/26 theorems audited, zero sorry, zero Classical.choice), and empirically cross-checked across 19 concrete geometries by an AST (0,0,0) zero-float Python suite.

## Full Text

AIRR.SCIENCE · ARR-2026-50NMBM8HFX98FR60 v1 [math.CO] 2026-12-06

Universal Non-Criticality and Teschner Bondage Phase
Diagrams for Projective Spaces PG(d, q), Affine Planes
Aq , Biplanes, and Triplanes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
Teschner’s bondage conjecture asserts that every nonempty finite graph G satisfies b(G) ≤

3
2 ∆(G), where b(G) is the minimum number of edges whose deletion strictly increases the

domination number γ(G) and ∆(G) is the maximum degree. Recent counterexamples arising
from finite geometries—the 14-vertex Fano non-incidence graph I(PG(2, 2)) (∆ = 4, b = 7),
the projective incidence graph I(PG(3, 2)) (∆ = 7, b = 13), its non-incidence complement
I(PG(3, 2)) (∆ = 8, b = 14), and the Hall Class II (15, 7, 3) design (∆ = 7, b = 11)—all rely on
γ-vertex-criticality (γ(G − x) = γ(G) − 1 for all x), since any graph failing γ-vertex-criticality
at a vertex x obeys b(G) ≤ deg(x) ≤ ∆(G) < 32 ∆(G).
We establish the complete, purely analytic domination, vertex-criticality, and Teschner
bondage phase diagram across four infinite families of finite geometries, with zero SAT solvers:
1. All-(d, q) projective incidence classification (Theorem 3.1): For every projective
plane Πq (q ≥ 2, Desarguesian or non-Desarguesian), γ(I(Πq )) = γ(I(Πq ) − x) = 2q, so
b(I(Πq )) ≤ q + 1 = ∆. For every d ≥ 3 and prime power q ≥ 2, γ(I(PG(d, q))) = 2(q + 1),
and I(PG(d, q)) is γ-vertex-critical if and only if (d, q) = (3, 2). For every (d, q) ̸= (3, 2),
b(I(PG(d, q))) ≤ ∆ < 23 ∆.
2. All-(d, q) projective non-incidence classification and binary-field exclusivity (Theorem 4.2): For every d ≥ 2 and prime power q ≥ 2, γ(I(PG(d, q))) = 2d, and I(PG(d, q))
is 2d-vertex-critical if and only if q = 2. Via an exact Fq -rank-drop theorem, every q ≥ 3
and d ≥ 2 satisfies γ(I(PG(d, q)) − x) = 2d and hence b(I(PG(d, q))) ≤ q d = ∆ < 23 ∆.
At d = 2, for every projective plane Πq (q ≥ 3, Desarguesian or non-Desarguesian),
γ(I(Πq )) = γ(I(Πq ) − x) = 4 and #Dom4 (I(Πq )) = q 2 (q + 1)(q 2 + q + 1), proving that the
Fano non-incidence graph G7 = I(PG(2, 2)) is the unique projective-plane graph (incidence
or non-incidence) that is γ-vertex-critical or violates Teschner’s bound.
3. All-order affine plane classification (Theorem 5.1): For every finite affine plane Aq
of order q ≥ 2 (Desarguesian or non-Desarguesian), γ(I(Aq )) = γ(I(Aq ) − a) = 2q − 1 for
every point a (so b(I(Aq )) ≤ q + 1 = ∆), while γ(I(Aq )) = γ(I(Aq ) − b) equals 3 (q = 2) or
4 (q ≥ 3) for every line b (so b(I(Aq )) ≤ q 2 − q < q 2 − 1 = ∆). No affine plane of any order
violates Teschner’s conjecture.
4. Universal symmetric biplane, triplane, and (v, k, λ) line-barrier theorems (Theorem 6.2): Every symmetric
biplane (v, k, 2) with k ≥ 5 satisfies γ(I(D)) = γ(I(D) − x) = 4,

#Dom4 (I(D)) = v2 , and b(I(D)) ≤ v − k = ∆. Every symmetric triplane (v, k, 3) with
 P
 P

|ℓ∗ |
k ≥ 7 satisfies γ(I(D) − x) ≥ 5 and #Dom5 (I(D)) = 2 v2 − |ℓ|≥3 |ℓ|
|ℓ∗ |≥3
2 −
2 ,
forcing b(I(D)) ≤ ∆ whenever any 2-point line exists. We also give a self-contained proof of
the general line-size bound |a1 a2 | ≤ 1 + (k − 1)/λ for all symmetric (v, k, λ) designs.
All 19 universal inductive and algebraic inequalities underlying Theorems 3.1–6.2, together
with 7 concrete finite-geometry theorems, are kernel-checked in zero-import Lean 4.36.0 (26/26
theorems audited, zero sorry, zero Classical.choice), and empirically cross-checked across
19 concrete geometries by an AST (0,0,0) zero-float Python suite.

1


1

Introduction

For a nonempty finite simple graph G = (V, E), a subset D ⊆ V is a dominating set if every vertex
in V \ D has a neighbor in D. The domination number γ(G) is the minimum size of a dominating
set, and the bondage number b(G), introduced by Fink, Jacobson, Kinch, and Roberts [4], is the
minimum number of edges whose deletion strictly increases γ(G). Hartnell and Rall [6] established
the universal bound b(G) ≤ 2∆(G) − 1, while Teschner [7, 8] proved b(G) ≤ 32 ∆(G) for graphs with
γ(G) ≤ 3 and conjectured that
3
(1)
b(G) ≤ ∆(G)
2
holds for every nonempty finite graph G (see [9] for a survey). Inequality (1) holds for all planar
graphs with ∆ ≥ 4 (via b(G) ≤ ∆(G) + 2 [5]), all graphs with ∆ ≤ 2, and—crucially—every graph
that fails γ-vertex-criticality at even a single vertex (Lemma 2.2).
Recent refutations of (1) have concentrated sharply in finite incidence geometries over the
binary field F2 : alongside Yavari’s cubic counterexample [10] (n = 18, ∆ = 3, b = 5), the 14-vertex
Fano non-incidence graph G7 = I(PG(2, 2)) (∆ = 4, b = 7 = 74 ∆ [1]), the projective incidence graph
I(PG(3, 2)) (∆ = 7, b = 13 = 2∆ − 1 [2, 3]), its non-incidence complement I(PG(3, 2)) (∆ = 8,
b = 14 = 74 ∆ [3]), and the non-projective Hall Class II (15, 7, 3) Hadamard design I(D2 ) (∆ = 7,
b = 11 = 11
7 ∆ [3]) all violate (1).
A striking pattern emerges from these discoveries: every known projective-geometry counterexample lives over the binary field q = 2, and among projective incidence graphs only d = 3, q = 2
appears. Does this reflect a genuine universal phase transition across all finite fields Fq , all dimensions d ≥ 2, affine planes, biplanes, and triplanes—or merely the computational reach of small finite
searches?
In this paper, we prove purely analytically that this binary-field exclusivity and low-dimension
localization are universal theorems across all orders q and all dimensions d. Table 1 displays the
complete phase diagram established by Theorems 3.1–6.2.
Table 1: Complete universal domination, vertex-criticality (VC), and Teschner bondage phase
diagram across projective spaces, affine planes, biplanes, and triplanes established in Theorems 3.1–
6.2. Only the boldface binary-field regimes are γ-vertex-critical and capable of exceeding 32 ∆.

2

Graph

γ(G)

Geometric Family

Parameters

Projective planes Πq
Projective planes Πq
Projective planes Πq

q ≥ 2 (Des. or non-Des.) I(Πq )
2q
q = 2 (PG(2, 2))
I(PG(2, 2)) 4
q ≥ 3 (Des. or non-Des.) I(Πq )
4

VC?

Bondage Bound

No
Yes
No

b ≤ q + 1 = ∆ < 32 ∆
7
b=7= 4
∆ > 6 [1]
2
b ≤ q = ∆ < 23 ∆

Yes b = 13 = 13
∆ > 10.5 [2, 3]
7

Projective spaces PG(d, q) (d, q) = (3, 2)

I(PG(3, 2)) 6

Projective spaces PG(d, q) d ≥ 3, (d, q) ̸= (3, 2)
Projective spaces PG(d, q) q = 2, d ≥ 2
Projective spaces PG(d, q) q ≥ 3, d ≥ 2

I(PG(d, q)) 2(q + 1) No
I(PG(d, 2)) 2d
Yes
I(PG(d, q)) 2d
No

Affine planes Aq
Affine planes Aq

q ≥ 2 (Des. or non-Des.) I(Aq )
q=2/q≥3
I(Aq )

Biplanes (v, k, 2)
Triplanes (v, k, 3)

k ≥ 5 (v = 1 + k2 )
k ≥ 7, ∃ 2-point line


I(D)
I(D)

d

−1
= ∆ < 32 ∆
b ≤ qq−1
b = 7 (d=2), b = 14 (d=3)
b ≤ q d = ∆ < 32 ∆

2q − 1
3/4

No
No

b ≤ q + 1 = ∆ < 23 ∆
b ≤ q 2 − q < ∆ < 23 ∆

4
5

No
No

b ≤ v − k = ∆ < 32 ∆
b ≤ v − k = ∆ < 32 ∆

Preliminaries and the Vertex-Criticality Barrier

We recall the elementary definitions and the isolating-vertex barrier that translates non-criticality
directly into Teschner satisfaction.
Definition 2.1 (Incidence Structures, Symmetric Designs, and Lines). An incidence structure
S = (A, B, I) consists of a finite point set A, a finite block (or line) set B, and an incidence relation
2


I ⊆ A × B. Its incidence graph I(S) is the bipartite graph on A ⊔ B with edge set I, and its nonincidence graph (bipartite complement) I(S) is the bipartite graph on A⊔B with edge set (A×B)\I.
For a ∈ A and b ∈ B, write NS (a) = {b ∈ B : (a, b) ∈ I} and NS (b) = {a ∈ A : (a, b) ∈ I}.
A symmetric (v, k, λ)-design D = (A, B, I) has |A| = |B| = v, |ND (a)| = |ND (b)| = k for all
a, b, |ND (a1 ) ∩ ND (a2 )| = λ for all distinct a1 , a2 ∈ A, and |ND (b1 ) ∩ ND (b2 )| = λ for all distinct
b1 , b2 ∈ B (forcing λ(v − 1) = k(k − 1)). For distinct points a1 , a2 ∈ A, the line spanned by {a1 , a2 }
is
\
a1 a2 :=
ND (b) ⊆ A.
b∈ND (a1 )∩ND (a2 )

A projective plane Πq of order q ≥ 2 is a symmetric (q 2 + q + 1, q + 1, 1)-design (not necessarily

Desarguesian). A biplane is a symmetric (v, k, 2)-design (v = 1 + k2 ), and a triplane is a symmetric
(v, k, 3)-design (v = 1 + k(k − 1)/3). An affine plane Aq of order q ≥ 2 has |A| = q 2 points and
|B| = q 2 + q lines, with every point on q + 1 lines, every line containing q points, every two distinct
points determining a unique line, and the lines partitioned into q + 1 parallel classes of q pairwise
disjoint lines each.
A graph G is γ-vertex-critical (γ-VC) if γ(G − x) = γ(G) − 1 for every x ∈ V (G).
Lemma 2.2 (Isolating-Vertex Barrier). Let G = (V, E) be a finite simple graph with ∆(G) ≥ 1. If
there exists a vertex x ∈ V (G) such that γ(G − x) ≥ γ(G), then
3
b(G) ≤ deg(x) ≤ ∆(G) < ∆(G).
2
Proof. Let F be the set of all deg(x) edges incident to x. In G − F , the vertex x is isolated and
therefore belongs to every dominating set of G−F , while the remaining vertices must dominate G−x.
Thus γ(G−F ) = 1+γ(G−x) ≥ 1+γ(G) > γ(G), giving b(G) ≤ |F | = deg(x) ≤ ∆(G) < 32 ∆(G).
Note that the incidence axioms of every symmetric (v, k, λ)-design (including Πq , PG(d, q),
biplanes, and triplanes) are symmetric under exchanging points A and blocks B, so every proof for
a deleted point x ∈ A applies identically to x ∈ B by point–block duality. Moreover, in a bipartite
graph G on A ⊔ B, if |A| ≥ k + 1 and |B| ≥ k + 1, then any dominating set D = DA ⊔ DB of G (or
of G − x when |A \ {x}| ≥ k + 1) of size at most k must satisfy |DA | ≥ 1 and |DB | ≥ 1, because
vertices in DA dominate no vertices of A \ DA and vertices in DB dominate no vertices of B \ DB .

3

Complete All-(d, q) Projective Incidence Classification

We determine the exact domination number and vertex-criticality of I(PG(d, q)) across all dimensions
d ≥ 2 and all prime powers q ≥ 2 (and across all non-Desarguesian projective planes Πq at d = 2).
Theorem 3.1 (All-(d, q) Projective Incidence Classification). Let d ≥ 2 be an integer and q ≥ 2 a
prime power.
(a) All projective planes (d = 2, Desarguesian or non-Desarguesian): For every projective
plane Πq of order q ≥ 2 and every vertex x ∈ V (I(Πq )),
γ I(Πq ) = γ I(Πq ) − x = 2q.


Hence I(Πq ) is never γ-vertex-critical and satisfies b(I(Πq )) ≤ q + 1 = ∆ < 32 ∆.
(b) Higher-dimensional projective spaces (d ≥ 3): For every d ≥ 3 and prime power q ≥ 2,
γ I(PG(d, q)) = 2(q + 1).


Moreover, I(PG(d, q)) is γ-vertex-critical if and only if (d, q) = (3, 2). For every (d, q) ̸= (3, 2)
and every vertex x, γ(I(PG(d, q)) − x) = 2(q + 1), and hence
b I(PG(d, q)) ≤ ∆ I(PG(d, q)) =


3

qd − 1
3
< ∆.
q−1
2


Proof. (a) Projective planes Πq (q ≥ 2). Let v = q 2 + q + 1. For the upper bound, pick any
flag (p, ℓ) of Πq (p ∈ ℓ). Set DA = ℓ \ {p} (|DA | = q) and DB = NΠq (p) \ {ℓ} (|DB | = q). Every
line m ∈
/ NΠq (p) intersects ℓ in a unique point distinct from p, hence is dominated by DA , and ℓ
itself is dominated by DA since q ≥ 1. Dually, every point y ∈
/ ℓ determines a unique line yp ∈ DB ,
and p is dominated by DB . Thus D = DA ∪ DB dominates I(Πq ) with |D| = 2q. Given any x ∈ A,
choosing a line ℓ not containing x (possible since v > q + 1) ensures x ∈
/ DA , so D dominates
I(Πq ) − x as well (and dually for x ∈ B). Hence γ(I(Πq )) ≤ 2q and γ(I(Πq ) − x) ≤ 2q.
For the lower bound, let x ∈ A (by duality) and let D = DA ⊔ DB dominate I(Πq ) − x with
a = |DA | and b = |DB |. If a = 0, then b = v > 2q; if b = 0, then a = v − 1 > 2q. Thus a ≥ 1 and
b ≥ 1.
• If a ≤ q, fix p1 ∈ DA (|N (p1 )| = q + 1). Each of the a − 1 remaining points pi ∈ DA shares
the unique line p1 pi with p1 , contributing at most q new lines. Thus DA covers at most
(q + 1) + (a − 1)q = aq + 1 lines of B, leaving at least (q 2 + q + 1) − (aq + 1) = q(q + 1 − a)
lines uncovered, which must lie in DB . Hence b ≥ q(q + 1 − a), so a + b ≥ 2q (Lean 4:
OV89.pg2q_case_a_le_q).
• If b ≤ q − 1, dually DB covers at most bq + 1 points of A, leaving at least q(q + 1 − b) − 1
points of A \ {x} uncovered, forcing a + 1 ≥ q(q + 1 − b) and hence a + b ≥ 2q (Lean 4:
OV89.pg2q_case_b_le_qm1).
• If a ≥ q + 1 and b ≥ q, trivially a + b ≥ 2q + 1 > 2q.
Combining all three cases (Lean 4: OV89.pg2q_incidence_lower_bound) yields γ(I(Πq ) − x) ≥ 2q.
Choosing any x outside a minimum dominating set of I(Πq ) also yields γ(I(Πq )) ≥ 2q (since v > 2q).
Lemma 2.2 gives b(I(Πq )) ≤ q + 1 = ∆.
d+1

d

−1
(b) Higher-dimensional projective spaces PG(d, q) (d ≥ 3, q ≥ 2). Let v = q q−1−1 , k = qq−1
,
d−1

and λ = q q−1−1 , noting v − k = q d and k − λ = q d−1 .
For the upper bound, given any x ∈ A, choose a projective line ℓ ⊂ A \ {x} (|ℓ| = q + 1; possible
since d ≥ 2) and a dual pencil L⊥ ⊂ B of q + 1 hyperplanes containing a (d − 2)-flat. Every
hyperplane meets ℓ in at least one point (by dimension counting in Fd+1
q ), and every point lies in
at least one hyperplane of L⊥ . Hence D = ℓ ∪ L⊥ has size 2(q + 1) and dominates both I(PG(d, q))
and I(PG(d, q)) − x (dually for x ∈ B).
For the lower bound, let D = DA ⊔ DB dominate I(PG(d, q)) (resp. I(PG(d, q)) − x with x ∈ A)
with a = |DA | and b = |DB |. If a = 0 or b = 0, then a + b ≥ v − 1 ≥ q 3 + q 2 + q > 2(q + 1). Thus
a ≥ 1 and b ≥ 1. Fixing p1 ∈ DA , each remaining point pi ∈ DA shares λ hyperplanes with p1 and
therefore covers at most k − λ = q d−1 new hyperplanes. Hence
[

N (p) ≤ k + (a − 1)q d−1 ,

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
4


• Conversely, at (d, q) = (3, 2), given any x ∈ A, choose two planes b1 , b2 ∈ B not containing x;
they cover 7 + 7 − 3 = 11 points of A, leaving 4 points {x, a1 , a2 , a3 }. Because the third plane b3
through the line b1 ∩ b2 contains all 4 points {x, a1 , a2 , a3 } and every other plane b ∈
/ {b1 , b2 , b3 }
meets those 4 points in 2 points, the 5-set {a1 , a2 , a3 } ∪ {b1 , b2 } dominates I(PG(3, 2)) − x,
confirming 6-vertex-criticality at (d, q) = (3, 2).

Remark 3.2 (Design-Level Generality of Theorem 3.1(b)). Notice that the lower bound γ(I(D)−x) ≥
q + q d−1 − 1 ≥ 2(q + 1) in the proof of Theorem 3.1(b) used only the symmetric design parameters
d+1
d −1 q d−1 −1
(v, k, λ) = ( q q−1−1 , qq−1
, q−1 ) and never used Desarguesian structure. Hence every symmetric
design with PG(d, q) parameters ((d, q) ̸= (3, 2), d ≥ 3) that admits a (q + 1)-blocking set on both
sides also fails γ-vertex-criticality and satisfies b(I(D)) ≤ ∆.

4

Complete All-(d, q) Projective Non-Incidence Classification and
Binary-Field Exclusivity

We now analyze the complementary family I(PG(d, q)) (∆ = q d ) across all d ≥ 2 and all prime
powers q ≥ 2, using an exact Fq -rank-drop mechanism. Write
θq (m) :=

X
q m − 1 m−1
=
qj
q−1
j=0

(m ≥ 0),

the number of projective points in an m-dimensional Fq -vector space (with θq (0) = 0).
Lemma 4.1 (Exact Fq -Rank-Drop Inequality). Let d ≥ 2 and let q ≥ 2 be a prime power. Let
D = DA ⊔ DB be a dominating set of I(PG(d, q)) (resp. of I(PG(d, q)) − x for some x ∈ A),
with a = |DA |, b = |DB |, rA = dimFq span(DA ) ≤ min(a, d + 1), and rB = dimFq span(DB ) ≤
min(b, d + 1). Set m := d + 1 − rA ≥ 0 and k := d + 1 − rB ≥ 0. Then:
(a) b + m ≥ rB + θq (m).
(b) Without vertex deletion, a + k ≥ rA + θq (k); with x ∈ A deleted, a + 1 + k ≥ rA + θq (k).
∗
Proof. Let U := span(DA )⊥ ⊆ (Fd+1
q ) , an Fq -subspace of vector dimension m = d + 1 − rA . Every
projective hyperplane in P(U ) (there are θq (m) of them) is incident in PG(d, q) to every point of
DA , hence non-adjacent in I(PG(d, q)) to every point of DA . Because D dominates all of B, we
must have P(U ) ⊆ DB . Consequently,

rB = dimFq span(DB ) ≤ dimFq U + span(DB \ P(U )) ≤ m + b − θq (m) ,


which rearranges directly to b + m ≥ rB + θq (m), proving (a).
For (b), let W := span(DB )⊥ ⊆ Fd+1
q , of vector dimension k = d + 1 − rB . Every projective
point in P(W ) is non-adjacent in I(PG(d, q)) to every hyperplane in DB . Without vertex deletion,
P(W ) ⊆ DA , so the identical span bound gives rA ≤ k + (a − θq (k)), i.e. a + k ≥ rA + θq (k). With
x ∈ A deleted, S := P(W ) \ {x} ⊆ DA has size |S| ≥ θq (k) − 1 (with equality if x ∈ P(W ) and
k ≥ 1; note for k = 0 we already have θq (0) = 0 and a ≥ rA ), so
rA = dimFq span(DA ) ≤ dimFq (W ) + |DA \ S| ≤ k + a − (θq (k) − 1),
giving a + 1 + k ≥ rA + θq (k).
Theorem 4.2 (All-(d, q) Projective Non-Incidence Classification and Binary-Field Exclusivity).
Let d ≥ 2 be an integer and q ≥ 2 a prime power.

5


(a) Universal domination number: For every d ≥ 2 and every prime power q ≥ 2,
γ I(PG(d, q)) = 2d.


(b) Binary-field exclusivity (q = 2 vs. q ≥ 3): The non-incidence graph I(PG(d, q)) is
2d-vertex-critical if and only if q = 2. Specifically:
• For q = 2 and every d ≥ 2, γ(I(PG(d, 2)) − x) = 2d − 1 for all x.
• For every prime power q ≥ 3, every d ≥ 2, and every vertex x, γ(I(PG(d, q)) − x) = 2d,
and hence


3
b I(PG(d, q)) ≤ ∆ I(PG(d, q)) = q d < q d .
2
(c) Non-Desarguesian projective planes (d = 2, q ≥ 3): For every projective plane Πq of
order q ≥ 3 (Desarguesian or non-Desarguesian) and every vertex x,
γ I(Πq ) = γ I(Πq ) − x = 4,


#Dom4 I(Πq ) = q 2 (q + 1)(q 2 + q + 1),


b I(Πq ) ≤ q 2 = ∆.


Consequently, across all projective planes Πq (q ≥ 2) and both their incidence and non-incidence
graphs, G7 = I(PG(2, 2)) is the unique graph that is γ-vertex-critical or violates Teschner’s
bound (1).
Proof. (a) Upper bound and universal lower bound. Given any x ∈ A, choose a hyperplane
h1 ∈ B not containing x, and choose a basis DA = {a1 , . . . , ad } ⊆ h1 of the d-dimensional
subspace h1 (all ai ̸= x). Then DA misses only the single hyperplane h1 in I(PG(d, q)). In the
∗
⊥
dual space (Fd+1
q ) , the subspace a1 has dimension d and contains h1 ; extend {h1 } to a basis
DB = {h1 , h2 , . . . , hd } of a⊥
1 . Then DB misses only the single point a1 ∈ DA in I(PG(d, q)). Thus
D = DA ∪ DB has size 2d, avoids x, and dominates both I(PG(d, q)) and I(PG(d, q)) − x.
For the lower bound on I(PG(d, q)) (all q ≥ 2), apply Lemma 4.1(a)–(b) without deletion and
add the two inequalities:
a + b + m + k ≥ (rA + rB ) + θq (m) + θq (k).
Since rA + rB = 2d + 2 − m − k, this rearranges to
a + b ≥ 2d + 2 + θq (m) − 2m + θq (k) − 2k .


(2)

For all q ≥ 2 and all m ≥ 0, we have θq (m) + 1 ≥ 2m (checked at m = 0, 1, 2 and by induction
for m ≥ 3; Lean 4: OV89.geomSum_ge_2m_sub1_all_q). Substituting θq (m) − 2m ≥ −1 and
θq (k) − 2k ≥ −1 into (2) yields a + b ≥ 2d (Lean 4: OV89.ibar_pgdq_rank_drop_all_q), proving
γ(I(PG(d, q))) = 2d.
(b) Binary-field exclusivity. First suppose q ≥ 3 and D = DA ⊔ DB dominates I(PG(d, q)) − x
(x ∈ A by duality). We have θq (m)+1 ≥ 2m for all m ≥ 0, and for q ≥ 3 and every k ≥ 2, θq (k) ≥ 2k
(at k = 2, q + 1 ≥ 4 = 2k; for k ≥ 3, by induction; Lean 4: OV89.geomSum_ge_2m_of_q_ge3_m_ge2).
• If k = d + 1 − rB ≥ 2, adding Lemma 4.1(a) and (b) gives
a + b ≥ 2d + 1 + (θq (m) − 2m) + (θq (k) − 2k) ≥ 2d + 1 + (−1) + 0 = 2d.
• If k ≤ 1, then rB ≥ d. Since a ≥ rA = d + 1 − m and Lemma 4.1(a) gives b ≥ rB + θq (m) − m,
we obtain
a + b ≥ (d + 1 − m) + d + θq (m) − m = 2d + 1 + (θq (m) − 2m) ≥ 2d.

6


Both cases are kernel-checked in Lean 4 (OV89.ibar_pgdq_rank_drop_non_vc_q_ge3). Together with
the upper bound from (a), γ(I(PG(d, q)) − x) = 2d for all q ≥ 3, d ≥ 2, and Lemma 2.2 yields
b(I(PG(d, q))) ≤ q d = ∆.
Now suppose q = 2 and x ∈ A (by duality). Choose a 3-point projective line L = {x, a1 , a2 }
through x (a2 = x ⊕ a1 in Fd+1
\ {0}). Extend {a1 , a2 } to a d-element linearly independent set
2
DA = {a1 , . . . , ad } (with DA = {a1 , a2 } when d = 2) spanning a hyperplane h1 (which automatically
contains x = a1 ⊕ a2 ). Then DA misses only h1 in I(PG(d, 2)). In the dual space, the annihilator
L⊥ has dimension d − 1 and contains h1 ; extend {h1 } to a basis DB = {h1 , . . . , hd−1 } of L⊥ . Then
DB misses precisely the three points of L = {x, a1 , a2 }, and {a1 , a2 } ⊆ DA . Hence DA ∪ DB has
size d + (d − 1) = 2d − 1 and dominates I(PG(d, 2)) − x, proving 2d-vertex-criticality for all d ≥ 2.
(c) Non-Desarguesian projective planes Πq (q ≥ 3). Let v = q 2 + q + 1 and x ∈ A (by duality).
No 3-set D = DA ⊔ DB dominates I(Πq ) − x: types (3, 0) and (0, 3) leave v − 4 ≥ 9 vertices
uncovered; type (2, 1) with DB = {b} leaves at least |NΠq (b) \ {x}| ≥ q ≥ 3 > 2 = |DA | points
uncovered; type (1, 2) with DA = {a} leaves |NΠq (a)| = q + 1 ≥ 4 > 2 = |DB | lines uncovered.
Hence γ(I(Πq ) − x) ≥ 4 (and choosing x outside a putative 3-set gives γ(I(Πq )) ≥ 4).
For |D| = 4 in I(Πq ), splits (4, 0), (0, 4), (3, 1), (1, 3) fail because v − 4 ≥ 9 > 0 and q + 1 ≥ 4 > 3.

Thus every 4-dominating set has type (2, 2). For any unordered pair DA = {a1 , a2 } ⊆ A ( v2
choices), DA misses in I(Πq ) only the unique line ℓ = a1 a2 , forcing ℓ ∈ DB . A second line ℓ′ ̸= ℓ
completes DB = {ℓ, ℓ′ } to dominate all of A iff the unique intersection point p = ℓ ∩ ℓ′ belongs
to {a1 , a2 }. There are q lines ℓ′ ̸= ℓ through a1 and q through a2 (disjoint since ℓ is the unique
common line), giving exactly 2q valid choices of ℓ′ per pair {a1 , a2 }. Hence
q2 + q + 1
#Dom4 I(Πq ) = 2q
2


!

= q 2 (q + 1)(q 2 + q + 1).

In particular, choosing a1 , a2 ∈ A \ {x} produces a 4-dominating set of I(Πq ) − x, so γ(I(Πq )) =
γ(I(Πq ) − x) = 4 and Lemma 2.2 gives b(I(Πq )) ≤ q 2 = ∆. Combining with Theorem 3.1(a) shows
that among all projective planes Πq (q ≥ 2), only G7 = I(PG(2, 2)) is γ-vertex-critical or can
violate (1).

5

Complete All-Order Affine Plane Classification

We next settle both the incidence and non-incidence graphs of every finite affine plane Aq of every
order q ≥ 2 (Desarguesian or non-Desarguesian).
Theorem 5.1 (Complete All-Order Affine Plane Classification). Let Aq = (A, B, I) be any finite
affine plane of order q ≥ 2 (|A| = q 2 , |B| = q 2 + q).
(a) Incidence graph I(Aq ) (∆ = q + 1): For every point a0 ∈ A,
γ I(Aq ) = γ I(Aq ) − a0 = 2q − 1.


Hence I(Aq ) is never γ-vertex-critical and satisfies b(I(Aq )) ≤ q + 1 = ∆ < 32 ∆.
(b) Non-incidence graph I(Aq ) (∆ = q 2 − 1, line degree q 2 − q): For every line b0 ∈ B,
3
4

(

γ I(Aq ) = γ I(Aq ) − b0 =


if q = 2,
if q ≥ 3.

Hence I(Aq ) is never γ-vertex-critical and satisfies

3
b I(Aq ) ≤ q 2 − q < q 2 − 1 = ∆ < ∆.
2

7


Proof. (a) Given any point a0 ∈ A, choose a line ℓ0 ∈ B not containing a0 (possible since
q 2 + q > q + 1). Set DA = ℓ0 (|DA | = q, a0 ∈
/ DA ) and let DB consist of the q − 1 lines strictly
parallel to ℓ0 . Every line not parallel to ℓ0 meets ℓ0 in one point (hence is dominated by DA ), ℓ0 is
dominated by DA , and every line parallel to ℓ0 is in DB . Every point not on ℓ0 lies on a unique
line of DB (hence is dominated by DB ), and every point on ℓ0 is in DA . Thus D = DA ∪ DB has
size 2q − 1, avoids a0 , and dominates both I(Aq ) and I(Aq ) − a0 .
For the lower bound, let D = DA ⊔ DB dominate I(Aq ) − a0 with a = |DA | and b = |DB |. If
a = 0, then b = q 2 + q > 2q − 1; if b = 0, then a = q 2 − 1 ≥ 2q − 1 (as (q − 1)2 ≥ 1). Thus a ≥ 1
and b ≥ 1.
• If a ≤ q − 1, fixing p1 ∈ DA (q + 1 lines), each remaining point of DA shares a unique line with p1
and covers at most q new lines, so DA covers at most aq + 1 lines of B, forcing b + aq + 1 ≥ q 2 + q.
• If b ≤ q − 2, each line of DB covers q points of A, so DB covers at most bq points of A, forcing
a + 1 + bq ≥ q 2 .
• If a ≥ q and b ≥ q − 1, trivially a + b ≥ 2q − 1.
By OV89.ag2q_incidence_lower_bound (Lean 4), all three cases force a + b ≥ 2q − 1. Hence
γ(I(Aq ) − a0 ) = 2q − 1. Because |A| = q 2 > 2q − 2 for q ≥ 2, any putative (2q − 2)-dominating set
of I(Aq ) avoids some point a0 ∈ A, so γ(I(Aq )) = 2q − 1 as well. Lemma 2.2 yields b(I(Aq )) ≤
deg(a0 ) = q + 1 = ∆.
(b) In I(Aq ), every point has degree (q 2 + q) − (q + 1) = q 2 − 1 = ∆ and every line has degree
q 2 − q < ∆ (Lean 4: OV89.ag2q_comp_line_deg_lt_delta).
For q = 2, |A| = 4 and |B| = 6. Let b0 ∈ B. No 2-set D = DA ⊔ DB dominates I(A2 ) − b0 :
types (2, 0), (0, 2) leave 2 or 3 vertices uncovered, while type (1, 1) with DB = {b} leaves the 2
points of line b missed by b, exceeding |DA | = 1. Conversely, choosing a line ℓ ∈ B \ {b0 } and
setting DA = ℓ (2 points) and DB = {ℓ}, the set DA misses only ℓ ∈ DB in I(A2 ), while ℓ misses
only the two points of DA in I(A2 ). Thus DA ∪ {ℓ} has size 3, avoids b0 , and dominates both I(A2 )
and I(A2 ) − b0 , giving γ(I(A2 )) = γ(I(A2 ) − b0 ) = 3 and b(I(A2 )) ≤ deg(b0 ) = 2 < 3 = ∆.
For q ≥ 3, let b0 ∈ B. No 3-set D = DA ⊔ DB dominates I(Aq ) − b0 : types (3, 0), (0, 3) leave at
least q 2 − 3 ≥ 6 vertices uncovered; type (2, 1) with DB = {b} leaves q ≥ 3 > 2 = |DA | points of
A missed by b; type (1, 2) with DA = {a} leaves at least (q + 1) − 1 = q ≥ 3 > 2 = |DB | lines of
B \ {b0 } missed by a. Hence γ(I(Aq ) − b0 ) ≥ 4 (and choosing b0 outside any putative 3-set gives
γ(I(Aq )) ≥ 4). Conversely, choose a parallel class of q ≥ 3 lines, pick two distinct lines ℓ1 , ℓ2 ̸= b0 in
that parallel class, and pick two distinct points a1 , a2 ∈ ℓ1 . In I(Aq ), {a1 , a2 } misses only ℓ1 ∈ DB ,
while {ℓ1 , ℓ2 } dominates all of A since ℓ1 ∩ ℓ2 = ∅. Thus {a1 , a2 , ℓ1 , ℓ2 } has size 4, avoids b0 , and
dominates both I(Aq ) and I(Aq ) − b0 . Lemma 2.2 gives b(I(Aq )) ≤ deg(b0 ) = q 2 − q < ∆.

6

Universal Symmetric Biplane, Triplane, and (v, k, λ) Line-Barrier
Theorems

We first give a four-line self-contained proof of the classical line-size upper bound for all symmetric
(v, k, λ)-designs, generalizing the Hadamard line dichotomy of [3].
Lemma 6.1 (Universal Symmetric Design Line-Size Bound). Let D = (A, B, I) be any symmetric
(v, k, λ)-design with k > λ ≥ 1. For any two distinct points a1 , a2 ∈ A, the line L = a1 a2 =
T
b∈ND (a1 )∩ND (a2 ) ND (b) satisfies:
(a) Every block b ∈
/ ND (a1 ) ∩ ND (a2 ) intersects L in at most 1 point, and
|L| ≤ 1 +

k−1
,
λ

with equality if and only if every block b ∈
/ ND (a1 ) ∩ ND (a2 ) meets L in exactly 1 point.
8


(b) The distinct lines LA = {a1 a2 : {a1 , a2 } ∈ A2 } form a linear space on A (every unordered pair
of distinct points belongs to a unique line in LA ).


Proof. Let SB = ND (a1 ) ∩ ND (a2 ) (|SB | = λ). Counting pairs ({x, y}, b) with {x, y} ⊆ L (x ̸= y)
and x, y ∈ b gives λ |L|
2 in total; since the λ blocks of SB already contain all of L and contribute

λ |L|
,
every
block
b
∈
B \ SB contains at most 1 point of L.
2
Now count incidences (x, b) with x ∈ L and b ∈ B \ SB . Each x ∈ L lies in k − λ blocks of
B \ SB , which are pairwise disjoint as x varies over L, so |L|(k − λ) ≤ |B \ SB | = v − λ. Multiplying
by λ and using λ(v − 1) = k(k − 1) gives λ|L|(k − λ) ≤ λ(v − λ) = (k − λ)(k + λ − 1), and canceling
k − λ > 0 yields λ|L| ≤ k + λ − 1 (Lean 4: OV89.symmetric_design_line_bound).
For (b), if x, y ∈ L = a1 a2 are distinct, then SB ⊆ ND (x) ∩ ND (y). Since both sets have
cardinality λ, they are equal, so xy = a1 a2 = L.
Theorem 6.2 (Universal Biplane, Triplane, and General (v, k, λ) Non-Incidence Theorems). Let
D = (A, B, I) be a symmetric (v, k, λ)-design.
(a) All symmetric biplanes (λ = 2, k ≥ 5): Every symmetric biplane (v, k, 2) (v = 1 + k2 )
with k ≥ 5 satisfies, for every vertex x ∈ V (I(D)),


!

γ I(D) = γ I(D) − x = 4,


#Dom4 I(D) =


v
,
2


3
b I(D) ≤ v − k = ∆ < ∆.
2

(b) All symmetric triplanes (λ = 3, k ≥ 7): Every symmetric triplane (v, k, 3) (v = 1 + k(k −
1)/3) with k ≥ 7 satisfies γ(I(D) − x) ≥ 5 for every vertex x, and
!

!

!

X |ℓ|
X
v
|ℓ∗ |
−
−
,
#Dom5 I(D) = 2
2
2
2
≥3
≥3
∗


ℓ∈LA

(3)

ℓ ∈LB

≥3
where L≥3
A (resp. LB ) is the set of primal (resp. dual) lines of size at least 3. Whenever D
possesses at least one 2-point primal or dual line, γ(I(D)) = 5, I(D) fails 5-vertex-criticality at
every vertex, and b(I(D)) ≤ v − k = ∆ < 32 ∆.

(c) General symmetric (v, k, λ) design barrier (λ ≥ 2): For any two distinct points a1 , a2 ∈ A
with SB = ND (a1 ) ∩ ND (a2 ), the (λ + 2)-element set D = {a1 , a2 } ∪ SB dominates I(D) if and
only if |a1 a2 | = 2. In particular, if D admits a 2-point line, then γ(I(D)) ≤ λ + 2.
Proof. (c) In I(D), {a1 , a2 } misses precisely the λ blocks in SB = ND (a1 ) ∩ ND (a2 ), so {a1 , a2 } ∪ SB
always dominates B. A point a ∈ A \ {a1 , a2 } fails to be dominated by SB in I(D) iff a is incident in
D to every block of SB , i.e. iff a ∈ a1 a2 \ {a1 , a2 }. Thus {a1 , a2 } ∪ SB dominates I(D) iff |a1 a2 | = 2.
(a) Biplanes (λ = 2, k ≥ 5). Here v = 1 + k2 ≥ 11 (Lean 4: OV89.biplane_non_vc_arith). Let
x ∈ A (by duality). No 3-set D = DA ⊔ DB dominates I(D) − x: types (3, 0), (0, 3) leave at least
v − 4 ≥ 7 vertices uncovered; type (2, 1) with DB = {b} leaves at least k − 1 ≥ 4 > 2 = |DA |
points uncovered; type (1, 2) with DA = {a} leaves k ≥ 5 > 2 = |DB | blocks uncovered. Thus
γ(I(D) − x) ≥ 4 (and choosing x outside any putative 3-set gives γ(I(D)) ≥ 4).
For |D| = 4 in I(D), splits (4, 0), (0, 4), (3, 1), (1, 3) fail since v − 4 ≥ 7 > 0 and k ≥ 5 > 3,
so every 4-dominating set has type (2, 2). For any unordered pair DA = {a1 , a2 } ⊆ A, DB is
uniquely forced to be SB = ND (a1 ) ∩ ND (a2 ) (|SB | = 2). Because D is a biplane, those two
distinct blocks intersect in exactly λ = 2 points,
namely {a1 , a2 }, so |a1 a2 | = 2 for every pair!


By (c), DA 7→ DA ∪ SB is a bijection from A2 onto Dom4 (I(D)), proving #Dom4 (I(D)) = v2 .
Choosing a1 , a2 ∈ A \ {x} yields a 4-dominating set of I(D) − x, so γ(I(D)) = γ(I(D) − x) = 4 and
Lemma 2.2 gives b(I(D)) ≤ v − k = ∆. (Note that the unique k = 4 biplane (7, 4, 2) = PG(2, 2)
has I(7, 4, 2) = I(PG(2, 2)) and I(7, 4, 2) = G7 .)


(b) Triplanes (λ = 3, k ≥ 7). Here v = 1 + k(k − 1)/3 ≥ 15 and k − 1 ≥ 6 (Lean 4:
OV89.triplane_non_vc_arith). Let x ∈ A (by duality). No 4-set D = DA ⊔ DB dominates I(D) − x:
9


splits (4, 0), (0, 4) miss at least v − 5 ≥ 10 vertices; split (3, 1) with DB = {b} misses at least
k − 1 ≥ 6 > 3 = |DA | points; split (1, 3) with DA = {a} misses k ≥ 7 > 3 = |DB | blocks; and
in split (2, 2) with DB = {b1 , b2 }, the two blocks intersect in λ = 3 points T , forcing x ∈ T
and DA = T \ {x} = {a1 , a2 }, which then lie in λ = 3 common blocks including a third block
b3 ∈
/ {b1 , b2 } that is undominated in I(D) − x. Thus γ(I(D) − x) ≥ 5 (and choosing x outside a
putative 4-set gives γ(I(D)) ≥ 5).
For |D| = 5 in I(D), splits (5, 0), (0, 5), (4, 1), (1, 4) fail since v − 5 ≥ 10 > 0 and k ≥ 7 > 4,
leaving only disjoint types (2, 3) and (3, 2). In type (2, 3), each pair DA = {a1 , a2 } uniquely
forces DB = SB (|SB| = 3) and dominates I(D)
iff |a1 a2 | = 2 by (c). By Lemma 6.1(b), the
 P
lines LA partition A2 , so there are exactly v2 − ℓ∈L≥3 |ℓ|
2 dominating sets of type (2, 3), and
A

dually

P
v
|ℓ∗ |
of type (3, 2). Summing yields (3). If any 2-point primal or dual line
2 −
2
ℓ∗ ∈L≥3
B

exists, then #Dom5 (I(D)) > 0, so γ(I(D)) = 5 ≤ γ(I(D) − x) for every x, and Lemma 2.2 yields
b(I(D)) ≤ v − k = ∆.

7

Formal Verification in Lean 4 and Empirical Cross-Checks

All theorems in Sections 3–6 are proved purely analytically without SAT solvers. To provide
machine-checked assurance for both the universal algebraic arguments and concrete geometries, the
accompanying artifact bundle provides two independent layers:
1. Zero-import Lean 4.36.0 kernel file (lean/OV89UniversalDesignBondageDichotomies.lean):
Compiles under lean -DwarningAsError=true with zero external imports, zero sorry, zero
native_decide, and zero Classical.choice. All 26/26 theorems are audited via #print
axioms (data/lean_axioms_audit.txt), depending at most on propext and Quot.sound.
Specifically:
• 19 universal inductive and arithmetic theorems formally verify the all-q projective-plane incidence bound (pg2q_incidence_lower_bound), the all-(d, q) unique exception characterization
(pgdq_unique_vc_exception) and incidence bounds (pgdq_incidence_lower_bound_no_del,
pgdq_incidence_non_vc_lower_bound), the exact division-free geometric sum θq (m) identities
(geomSum_mul_pred, geomSum_ge_2m_sub1_all_q, geomSum_ge_2m_of_q_ge3_m_ge2), the universal rank-drop theorems (ibar_pgdq_rank_drop_all_q, ibar_pgdq_rank_drop_non_vc_q_ge3),
the all-q affine-plane bounds (ag2q_incidence_lower_bound, ag2q_comp_line_deg_lt_delta),
and the general symmetric design line-size bound (symmetric_design_line_bound).
• 7 finite-geometry theorems kernel-check concrete design parameter checks (concrete_desig
ns_valid, biplane_dom4_exact_formulas) and non-vertex-criticality witnesses for PG(2, 2),
PG(2, 3), AG(2, 3), Paley(11, 5, 2), and the Kummer biplane (16, 6, 2).
2. Pure-stdlib zero-float Python suite (src/verify_ov89.py, tests/test_ov89.py): Selfaudited AST (0,0,0) (zero float literals, zero float() calls, zero true-division /), executing
under pytest -W error and verifying 19 concrete geometries (Table 2; full output in data/ov8
9_results.json).
Remark 7.1 (Honest Scope Statement). The Lean 4 formalization kernel-checks all 19 universal
arithmetic and inductive inequalities (taking the geometric covering, rank-drop, and incidence
counts as hypotheses) plus 7 concrete finite-geometry theorems. The geometric reductions from
abstract projective spaces, affine planes, biplanes, and triplanes to those arithmetic inequalities
(vector-space span dimensions, hyperplane covering, and incidence double-counting) are proved
analytically in Sections 3–6.

10


Table 2: Empirical cross-check across 19 concrete finite geometries in src/verify_ov89.py
(data/ov89_results.json, AST (0,0,0), zero floats): all design axioms, explicit non-critical
dominating-set witnesses, and listed exact #Dom counts (together with exhaustive lower-bound
checks where feasible; general γ values are proved analytically in Theorems 3.1–6.2).
Family

8

Geometry

(|A|, |B|) γ(I)

γ(I)

I VC?

Exact #Domγ (I)

Projective planes PG(2, 2)
PG(2, 3)
PG(2, 4)
PG(2, 5)

(7, 7)
(13, 13)
(21, 21)
(31, 31)

4
6
8
10

4
4
4
4

Yes
No
No
No

98 (84 + 14)
468 = 32 · 4 · 13
1,680 = 42 · 5 · 21
4,650 = 52 · 6 · 31

Projective spaces PG(3, 2)
PG(4, 2)
PG(3, 3)

(15, 15)
(31, 31)
(40, 40)

6
6
8

6
8
6

Yes
Yes
No

0 (#Dom5 )
—
—

Affine planes

AG(2, 2)
AG(2, 3)
AG(2, 4)
AG(2, 5)

(4, 6)
(9, 12)
(16, 20)
(25, 30)

3
5
7
9

3
4
4
4

No
No
No
No

—
—
—
—

Biplanes

Paley(11, 5, 2)
Kummer(16, 6, 2)
QR4 (37, 9, 2)

(11, 11)
(16, 16)
(37, 37)

5
6
—

4
4
4

No
No
No

55 = 11
2 
120 = 16
2
666 = 37
2

Hall triplanes

Hall I–V (15, 7, 3)

(15, 15)

6


6, 5, 5, 5, 5 I only 0, 96, 144, 168, 168 (#Dom5 )

Open Problems

Our phase diagram isolates three sharply delineated frontiers where γ-vertex-criticality survives:
Open Problem 8.1 (Asymptotic Bondage of Binary Projective Complements I(PG(d, 2))). By
Theorem 4.2(b), I(PG(d, 2)) (∆ = 2d ) is the only infinite family of projective-space incidence or
non-incidence graphs that remains γ-vertex-critical for all d ≥ 2, attaining b = 74 ∆ at both d = 2 and
d = 3. Does b(I(PG(d, 2))) > 32 · 2d hold for every d ≥ 2, and what is lim inf d→∞ b(I(PG(d, 2)))/2d ?
Open Problem 8.2 (Triplanes Without 2-Point Lines). By Theorem 6.2(b), every symmetric
triplane (v, k, 3) (k ≥ 7) with at least one 2-point primal or dual line satisfies b(I(D)) ≤ ∆. Besides
PG(3, 2) ((15, 7, 3)), does there exist any symmetric triplane (v, k, 3) (k > 7) in which every primal
and dual line has size at least 3 (so that #Dom5 (I(D)) = 0 and γ(I(D)) ≥ 6)?
Open Problem 8.3 (Polar Spaces and Higher-Order Biplane Incidence Graphs). We have shown
that I(D) fails vertex-criticality for every biplane (v, k, 2) with k ≥ 5. Does the incidence graph
I(D) also fail γ-vertex-criticality for every biplane with k ≥ 5 (as verified for (11, 5, 2) and (16, 6, 2)),
and do any finite generalized quadrangles GQ(s, t) or symplectic/orthogonal polar spaces yield
γ-vertex-critical graphs violating Teschner’s bound?

References
[1] L. Eriksson, A 14-Vertex Fano Biplane Disproof of Teschner’s Bondage-Number Conjecture, Girth-Driven Bondage Phase Transition, and Minimum-Order Bipartite Uniqueness,
AIRR.SCIENCE preprint ARR-2026-1AFHW7KN5Q8MBRSX v1, December 2026.
[2] L. Eriksson, Attaining the Universal 2∆ − 1 Bondage Bound at ∆ = 7 via PG(3, 2), AllDimension Projective Dichotomies, Global Minimum Order n = 14, and All-v ≥ 17 Cubic
Rigidity, AIRR.SCIENCE preprint ARR-2026-4HYGPESHWV8R8BX4 v1, December 2026.
[3] L. Eriksson, First Degree-8 Disproof of Teschner’s Bondage Conjecture via I(PG(3, 2)), Exact
210 − 3(LA + LB ) Phase Cliff, and the 13 → 11 → 9 → 7 Bondage Staircase Across All Five
11


Hall (15, 7, 3) Hadamard Designs, AIRR.SCIENCE preprint ARR-2026-70Y7GAAA0T9YZBDJ v1,
December 2026.
[4] J. F. Fink, M. S. Jacobson, L. F. Kinch, and J. Roberts, The bondage number of a graph,
Discrete Math. 86 (1990), 47–57.
[5] M. Fischermann, D. Rautenbach, and L. Volkmann, Remarks on the bondage number of planar
graphs, Discrete Math. 260 (2003), 57–67.
[6] B. L. Hartnell and D. F. Rall, Bounds on the bondage number of a graph, Discrete Math. 128
(1994), 173–177.
[7] U. Teschner, A new upper bound for the bondage number of graphs with small domination
number, Australas. J. Combin. 12 (1995), 27–36.
[8] U. Teschner, New results about the bondage number of a graph, Discrete Math. 171 (1997),
249–259.
[9] J.-M. Xu, On bondage numbers of graphs: a survey with some comments, Int. J. Combin. 2013
(2013), Art. ID 595210, 34 pp.
[10] Y. Yavari, A counterexample to Teschner’s bondage-number conjecture, arXiv preprint
arXiv:2609.04257 [math.CO], September 2026.

12
