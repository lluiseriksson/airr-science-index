# Classification of Skew-Zero-Forcing Realizable Projective Geometries PG(n, q), Self-Contained Proof of the U_{2,q} Theorem, and Affine Geometry Realizability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6J2TM0H6MF9RJB8W/](https://airr.science/papers/ARR-2026-6J2TM0H6MF9RJB8W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6J2TM0H6MF9RJB8W/ARR-2026-6J2TM0H6MF9RJB8W-v2.pdf](https://airr.science/papers/ARR-2026-6J2TM0H6MF9RJB8W/ARR-2026-6J2TM0H6MF9RJB8W-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6J2TM0H6MF9RJB8W` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.57/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266j2tm0h6mf9rjb8w.v2](https://n2t.net/ark:/77985/a1arr20266j2tm0h6mf9rjb8w.v2)

## How to Cite

> Lluis Eriksson (2026). Classification of Skew-Zero-Forcing Realizable Projective Geometries PG(n, q), Self-Contained Proof of the U_{2,q} Theorem, and Affine Geometry Realizability. AIRR.SCIENCE, ARR-2026-6J2TM0H6MF9RJB8W (v2). https://airr.science/papers/ARR-2026-6J2TM0H6MF9RJB8W/

```bibtex
@article{arr_2026_6j2tm0h6mf9rjb8w,
  author  = {Lluis Eriksson},
  title   = {{Classification of Skew-Zero-Forcing Realizable Projective Geometries PG(n, q), Self-Contained Proof of the U_{2,q} Theorem, and Affine Geometry Realizability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6J2TM0H6MF9RJB8W (v2)},
  url     = {https://airr.science/papers/ARR-2026-6J2TM0H6MF9RJB8W/},
}
```

## Abstract

Upgrades ARR-2026-6J2TM0H6MF9RJB8W v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/SZFAffineProjective.lean, 30/30 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_szf_affine_projective.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-6J2TM0H6MF9RJB8W v2 [Combinatorics] · 2026-12-06

Classification of Skew-Zero-Forcing Realizable Projective
Geometries PG(n, q), Self-Contained Proof of the U2,q
Theorem, and Affine Geometry Realizability
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
Hall, Oxford, Pfeil, and Taylor (arXiv:2612.01917) classified the ground-set skew-zero-forcing
(SZF) realizable affine geometries AG(n, q) (n ≥ 1) as (n, q) ∈ {(1, 2), (1, 3), (1, 4), (1, 5), (2, 2)}, citing
an unpublished characterization of rank-2 uniform matroids U2,q due to Campbell, Na, and Pfeil, and
posed the classification of SZF-realizable projective geometries PG(n, q) as an open problem. In this
paper we deliver four contributions. First, we establish abstract SZF closure foundations and give a selfcontained treatment of affine geometry realizability: using a simple-matroid 3-neighborhood covering
lemma and a pair-closed 4-neighborhood lemma, we prove non-realizability of AG(n, 2) (n ≥ 3)
directly via the explicit global affine 2-plane count c3 (AG(n, 2)) = 2n−2 (2n − 1)(2n−1 − 1)/3 > 2n
(making explicit the translation factor 2n−2 that raises the n = 3 bound from the local fixedpoint count 7 ≤ 8 to 14 > 8), and eliminate AG(n, q) (n ≥ 2, prime power q ≥ 3) in a single
line-excess step L(AG(n, q)) = q n−1 (q n − 1)/(q − 1) > q n without hyperplane induction, alongside
explicit prose proofs for AG(2, 2) ∼
= U3,4 and PG(0, q) ∼
= U1,1 . Second, we provide a self-contained,
complete proof of the U2,q classification: for q ≥ 2, U2,q is SZF-realizable iff q ≤ 6, with humanreadable proofs for K2 , loopy cycles C3◦ –C5◦ , and an explicit 6-vertex loopy graph G2,6 (4 loops)
via its K4 -symmetry orbits, a sharp Steiner triple system STS(7) closure obstruction ruling out
U2,7 , and Schönheim’s lower bound S(q) > q for all q ≥ 8. Third, we completely resolve the
projective geometry classification: for n ≥ 1 and prime power q ≥ 2, PG(n, q) is SZF-realizable
if and only if (n, q) ∈ {(1, 2), (1, 3), (1, 4), (1, 5), (2, 2)} (together with the trivial rank-1 point
PG(0, q) ∼
= U1,1 ), proving constructively in prose that the F32 dot-product polarity graph GF7 (3
loops on weight-2 vectors) realizes the Fano plane PG(2, 2) = F7 and ruling out all PG(2, q) (q ≥ 3)
and PG(n, q) (n ≥ 3, q ≥ 2) via 3-neighborhood covering and Gaussian binomial line excess. Fourth,
we mechanize 27/27 public theorems in standalone zero-import Lean 4.36.0 (0 sorry, 0 warnings, 0
custom axioms)—including abstract SimpleGraphFin SZF closure axioms, the 3- and 4-neighborhood
covering lemmas, Schönheim’s covering lower bound, exact PG/AG incidence and Gaussian binomial
identities, the complete universal U2,q iff theorem, abstract incidence-geometry non-realizability,
and a formal faithfulness proof lifting exhaustive 2n -subset bitmask certificates for all 8 realizable
geometries—independently cross-checked by a pure-Z Python verifier (AST_AUDIT = (0,0,0)) and
a naive edge-list test suite (8/8 tests passing under pytest -W error).

1

Introduction and Ground-Set SZF-Matroid Preliminaries

Skew zero forcing (SZF) was introduced in [2] to bound the minimum rank of skew-symmetric matrices
associated with a graph. Let G = (V, EG ) be a finite undirected graph in which self-loops are permitted
(no parallel edges), and let NG (v) := {u ∈ V : {u, v} ∈ EG } denote the neighborhood of v ∈ V (so
v ∈ NG (v) iff G has a loop at v). Given an initial subset S ⊆ V of filled vertices, the skew color-change
rule allows any vertex v ∈ V (whether v ∈ S or v ∈
/ S) satisfying NG (v) \ S = {w} for a unique w ∈
/S
to force w into the filled set. A subset T ⊆ V is SZF-closed if no vertex v ∈ V satisfies |NG (v) \ T | = 1.
Proposition 1.1 (Abstract SZF closure axioms and order independence). Let G = (V, EG ) be a finite
undirected graph (loops allowed) on n = |V | vertices, and define sclG (S) to be the result of iterating the
1


parallel skew forcing operator
stepG (A) := A ∪ {w ∈ V \ A : ∃v ∈ V, NG (v) \ A = {w}}
n times from S ⊆ V . Then for all S, T ⊆ V :
(i) Extensivity: S ⊆ sclG (S).
(ii) Monotonicity: S ⊆ T =⇒ sclG (S) ⊆ sclG (T ).
(iii) Closedness and minimality: sclG (S) is SZF-closed, and if T ⊇ S is SZF-closed then sclG (S) ⊆ T .
Consequently, sclG (S) is the unique smallest SZF-closed superset of S, independent of whether
vertices force in parallel or along any sequential order until stabilization.
(iv) Idempotence: sclG (sclG (S)) = sclG (S).
Proof. Extensivity of stepG is immediate by definition. For monotonicity, if A ⊆ B and NG (v)\A = {w},
then either w ∈ B already or NG (v) \ B = {w} (since NG (v) \ B ⊆ NG (v) \ A = {w} and w ∈
/ B),
so w ∈ stepG (B); induction on iterations yields (ii). For (iii), if A ⊆ T with T SZF-closed and
NG (v) \ A = {w}, then w must already belong to T (otherwise NG (v) \ T = {w}, contradicting
closedness of T ); thus stepG (A) ⊆ T and by induction sclG (S) ⊆ T . Furthermore, each non-stationary
iteration strictly increases |A| ≤ n, so after at most n steps stepG (sclG (S)) = sclG (S), meaning sclG (S)
is SZF-closed. Any sequential forcing chain preserves containment in every SZF-closed superset of S and
terminates at an SZF-closed superset of S, hence coincides with sclG (S). Finally, (iv) follows immediately
from (i) and (iii) applied to T = sclG (S). (Fully mechanized universally on SimpleGraphFin n in Lean
Theorem sclFin_axioms.)
Definition 1.2 (Ground-set SZF-realizability). A matroid M = (E, cl) [3] is SZF-realizable (in the
standard ground-set sense of [1]) if there exists a finite undirected graph G = (V, EG ) (loops allowed)
with vertex set equal to the matroid ground set (V = E) such that sclG (S) = cl(S) for every subset
S ⊆ E.
By Proposition 1.1, sclG is always a closure operator (extensive, monotone, idempotent) on V ; hence
sclG defines a matroid on V if and only if it additionally satisfies the Mac Lane–Steinitz exchange
axiom (y ∈ sclG (S ∪ {x}) \ sclG (S) =⇒ x ∈ sclG (S ∪ {y})). Moreover, since in any closure system cl(S)
is the intersection of all closed sets (flats) containing S, two closure operators on E agree pointwise
on 2E if and only if they have the same family of flats. Notice that Definition 1.2 forbids auxiliary
non-ground-set vertices (V = E); auxiliary-vertex SZF representations (E ⊊ V ) form a distinct setting
outside the scope of this classification.
In [1], Hall, Oxford, Pfeil, and Taylor classified SZF-realizable affine geometries AG(n, q) (n ≥ 1,
prime power q ≥ 2) as precisely (n, q) ∈ {(1, 2), (1, 3), (1, 4), (1, 5), (2, 2)}, citing an unpublished result of
Campbell, Na, and Pfeil (U2,q is SZF-realizable iff q ≤ 6) for the line case AG(1, q) ∼
= U2,q , and leaving
the classification of SZF-realizable projective geometries PG(n, q) as an open problem. This paper
delivers four contributions:
1. SZF closure foundations and self-contained affine geometry realizability (Section 2):
We formalize the 3-neighborhood covering lemma (Lemma 2.1) and pair-closed 4-neighborhood
lemma (Lemma 2.2), give a self-contained global plane-counting proof ruling out AG(n, 2) for all
n ≥ 3 with the explicit translation factor 2n−2 (c3 (AG(n, 2)) = 2n−2 (2n − 1)(2n−1 − 1)/3 > 2n ,
giving 14 > 8 at n = 3), streamline AG(n, q) (n ≥ 2, q ≥ 3) to a single-step line-excess inequality
L(AG(n, q)) > q n without hyperplane induction, and give direct prose proofs for AG(2, 2) ∼
= U3,4
∼
and PG(0, q) = U1,1 .
2. Self-contained proof of the U2,q classification (Section 3): We prove U2,q (q ≥ 2) is
SZF-realizable iff q ≤ 6, including a K4 -symmetry prose proof for the 6-vertex graph G2,6 , a sharp
STS(7) closure obstruction at q = 7, and Schönheim’s lower bound S(q) > q for all q ≥ 8.
3. Complete classification of SZF-realizable projective geometries PG(n, q) (Section 4):
We prove PG(n, q) (n ≥ 1, prime power q ≥ 2) is SZF-realizable iff (n, q) ∈ {(1, 2), (1, 3), (1, 4),
2


(1, 5), (2, 2)} (plus PG(0, q) ∼
= U1,1 ), proving constructively in prose that the F32 dot-product
polarity graph GF7 realizes PG(2, 2) = F7 and ruling out all remaining projective spaces via
3-neighborhood covering and Gaussian binomial line excess.
4. Standalone Lean 4.36.0 and independent pure-Z Python verification (Section 5): We
mechanize 27/27 public theorems in zero-import Lean 4.36.0 (0 sorry, 0 warnings, 0 custom
axioms), including abstract graph SZF closure, Schönheim’s covering lower bound, exact PG/AG
incidence and Gaussian binomial identities, the complete universal U2,q iff theorem, abstract
incidence-geometry non-realizability, and a formal faithfulness theorem linking bitmask certificates
to abstract SZF closure, backed by an exact pure-Z Python verifier (AST_AUDIT = (0,0,0)) and
an independent naive edge-list test suite (8/8 tests passing under pytest -W error).

2

Neighborhood Covering Lemmas and Affine Geometry Realizability

Recall Schönheim’s covering lower bound [4]: if b blocks of size at most k ≥ 2 on an s-element ground
set cover every unordered pair of distinct elements, then every point lies in at least r := ⌈(s − 1)/(k − 1)⌉
blocks (since each block through x covers at most k − 1 other points), and double-counting point-block
incidences gives bk ≥ sr, hence b ≥ ⌈sr/k⌉. For k = 3, this yields the covering number lower bound
C(s, 3, 2) ≥ S(s) :=

s s−1
3
2

 


=


s⌊s/2⌋ + 2
,
3


(1)

with S(3) = 1, S(4) = 3, S(7) = 7, S(8) = 11, and universal bounds S(s) ≥ 1 for s ≥ 3 and
S(s) ≥ 3 for s ≥ 4 (both the general k ≥ 2 double-counting theorem and the k = 3 specialization are
mechanized directly in Lean Theorems schonheim_covering_lower_bound, schonheim32_covering_bound,
and schonheim_boundaries_and_lower_bounds).
Lemma 2.1 (Simple-matroid 3-neighborhood covering). Let M = (V, sclG ) be a simple SZF-realizable
matroid (sclG (∅) = ∅ and sclG ({x}) = {x} for all x ∈ V ). Then:
(a) Every nonempty vertex neighborhood satisfies |NG (v)| ≥ 3.
(b) For every rank-2 flat (line) L of M with |L| = s ≥ 3 and every unordered pair {a, b} ⊆ L, there
exists a vertex v ∈ V with |NG (v)| = 3 and {a, b} ⊊ NG (v) ⊆ L.
(c) Consequently, each line L of size s ≥ 3 contains at least C(s, 3, 2) ≥ S(s) distinct vertex neighborhoods NG (v) of size 3, and these sets of 3-neighborhoods are pairwise disjoint across distinct lines
of M . In particular,
|V | ≥

X

C(|L|, 3, 2) ≥

L line of M
|L|≥3

X

S(|L|).

(2)

L line of M
|L|≥3

Proof. For (a), if NG (v) = {x} then NG (v) \ ∅ = {x}, forcing x ∈ sclG (∅), contradicting looplessness.
If NG (v) = {x, y} with x =
̸ y then NG (v) \ {x} = {y}, forcing y ∈ sclG ({x}), contradicting that M
has no parallel elements. For (b), since L is a rank-2 flat containing {a, b} and |L| ≥ 3, we have
sclG ({a, b}) = L ⊋ {a, b}, so {a, b} is not SZF-closed; hence some v ∈ V satisfies NG (v) \ {a, b} = {c}
for some c ∈
/ {a, b}. Thus NG (v) ⊆ {a, b, c} is nonempty, so (a) forces |NG (v)| = 3 and NG (v) = {a, b, c};
moreover c ∈ stepG ({a, b}) ⊆ sclG ({a, b}) = L. For (c), the family FL := {NG (v) : v ∈ V, |NG (v)| =
3, NG (v) ⊆ L} covers every unordered pair of L by (b), so |FL | ≥ C(|L|, 3, 2) ≥ S(|L|). Any two distinct
lines L1 ̸= L2 of a simple matroid intersect in at most one point, so no 3-subset can lie in both L1 and
L2 ; thus the sets of vertices realizing FL are pairwise disjoint across lines, giving (2). (All three parts
and the global bound are mechanized directly on SimpleGraphFin n in Lean Theorems simple_szf_
deg_ge_three, simple_szf_pair_covered_by_3nbr, distinct_lines_disjoint_3nbrs, and simple_line_
geometry_vertex_lower_bound.)
Lemma 2.2 (Pair-closed 4-neighborhood obstruction). Let M = (V, sclG ) be a simple SZF-realizable
matroid in which every pair is closed (sclG ({a, b}) = {a, b} for all a, b ∈ V ). Then every nonempty vertex
neighborhood satisfies |NG (v)| ≥ 4, and for every 4-point rank-3 flat P = {a, b, c, d} (sclG ({a, b, c}) = P ),
there exists a vertex v ∈ V with NG (v) = P . In particular, |V | is at least the number of distinct 4-point
rank-3 flats of M .
3


Proof. By Lemma 2.1(a), no nonempty neighborhood has size 1 or 2. If NG (v) = {a, b, c} has size 3,
then v forces c from {a, b}, contradicting sclG ({a, b}) = {a, b}; thus |NG (v)| ≥ 4 for every nonempty
neighborhood. For any 4-point rank-3 flat P = {a, b, c, d}, sclG ({a, b, c}) = P ⊋ {a, b, c}, so some
v ∈ V forces a vertex w ∈ P \ {a, b, c} = {d} from {a, b, c}. Hence NG (v) ⊆ {a, b, c, d} is nonempty,
and |NG (v)| ≥ 4 forces NG (v) = P . Distinct 4-point flats therefore require distinct vertices v ∈ V .
(Mechanized on SimpleGraphFin n in Lean Theorems pair_closed_4nbr_lemma and pair_closed_plane_
geometry_vertex_lower_bound.)
Theorem 2.3 (Self-contained classification of AG(n, 2) and AG(n, q) for n ≥ 2). For every integer
n ≥ 2 and prime power q ≥ 2, the affine geometry AG(n, q) is SZF-realizable if and only if (n, q) = (2, 2).
Proof. Realizability of AG(2, 2) ∼
= U3,4 : Take G = K4◦ on V = {0, 1, 2, 3} with NG (v) = V for all v ∈ V
(4 loops). For any S ⊆ V with |S| ≤ 2, every vertex v has |NG (v) \ S| = 4 − |S| ≥ 2, so no vertex forces
and sclG (S) = S. For any 3-subset S = V \ {w}, every vertex satisfies NG (v) \ S = {w} and forces w,
yielding sclG (S) = V . Thus sclG = clU3,4 = clAG(2,2) .
Non-realizability of AG(n, 2) for all n ≥ 3: In AG(n, 2) = Fn2 , every line has size 2, so AG(n, 2) is
simple and every pair is closed. Any 3 distinct points {x, y, z} are affinely independent and determine
a unique 4-point affine 2-plane P = {x, y, z, x ⊕ y ⊕ z}, which contains 4 · 3 · 2 = 24 ordered distinct
triples; thus the global number of affine 2-planes in AG(n, 2) is
c3 (AG(n, 2)) =

2n (2n − 1)(2n − 2)
2n−2 (2n − 1)(2n−1 − 1)
=
.
24
3

For every n = m + 3 ≥ 3, one of n, n − 1 is even so 3 | (2n − 1)(2n−1 − 1), and
2m+1 (2m+3 − 1)(2m+2 − 1) ≥ 2m+1 · 7 · 3 = 21 · 2m+1 > 12 · 2m+1 = 3 · 2m+3 ,
giving c3 (AG(n, 2)) > 2n = |AG(n, 2)| strictly for all n ≥ 3 (e.g., c3 (AG(3, 2)) = 14 > 8). By Lemma 2.2,
AG(n, 2) is not SZF-realizable for any n ≥ 3. (Mechanized in Lean Theorems ag_n2_plane_excess_all
and ag_n2_nonrealizable_of_plane_geometry.)
Non-realizability of AG(n, q) for all n ≥ 2 and prime powers q ≥ 3: Every ordered pair of distinct
points of AG(n, q) = Fnq determines a unique line of size q ≥ 3 containing q(q − 1) ordered distinct pairs,
so AG(n, q) has
q n (q n − 1)
qn − 1
= q n−1
L(AG(n, q)) =
q(q − 1)
q−1
lines, each requiring at least S(q) ≥ 1 distinct 3-neighborhood by Lemma 2.1. Since (q − 1) | (q n − 1)
and q n − 1 ≥ q 2 − 1 > q(q − 1) for all n ≥ 2, q ≥ 2, we have L(AG(n, q)) > q n = |AG(n, q)|, violating (2)
in one step without hyperplane induction. (Mechanized in Lean Theorems ag_line_excess_all and ag_
nonrealizable_of_line_geometry.)
Remark 2.4 (Comparison with [1]). Hall, Oxford, Pfeil, and Taylor [1] classified SZF-realizable affine
geometries AG(n, q) (n ≥ 1) using an affine 2-plane lower bound for q = 2 and hyperplane induction
for q ≥ 3. In AG(n, 2), the expression (2n − 1)(2n−1 − 1)/3 counts the 4-point affine 2-planes through
a fixed point, which evaluates to 7 ≤ 8 = 23 at n = 3; incorporating the affine translation factor
2n−2 yields the global plane count c3 (AG(n, 2)) = 2n−2 (2n − 1)(2n−1 − 1)/3 (14 > 8 at n = 3, Lean
Theorem ag32_plane_count_comparison), which eliminates every n ≥ 3 directly. Similarly, Lemma 2.1
replaces hyperplane induction for q ≥ 3 with the single-step line-excess inequality L(AG(n, q)) > q n .

3

Self-Contained Proof of the U2,q Classification

The classification of SZF-realizable rank-2 uniform matroids U2,q was attributed in [1] to unpublished
work of Campbell, Na, and Pfeil. We present a self-contained, complete proof below, mechanized
end-to-end directly on SimpleGraphFin q in Lean Theorem u2q_szf_realizable_iff.
Theorem 3.1 (Self-contained U2,q classification). For every integer q ≥ 2, the rank-2 uniform matroid
U2,q is SZF-realizable if and only if q ≤ 6.
Proof. Sufficiency (q ≤ 6):
4


• For q = 2, two isolated loopless vertices (K2 , N (0) = N (1) = ∅) have no forcing steps, so
scl(S) = S for all S ⊆ {0, 1}, matching U2,2 .
• For q ∈ {3, 4, 5}, let Cq◦ be the q-cycle on Z/qZ with a loop at every vertex, so NCq◦ (i) =
{i − 1, i, i + 1} mod q. Every neighborhood has size 3, so |N (v) \ S| ≥ 2 whenever |S| ≤ 1, giving
scl(∅) = ∅ and scl({i}) = {i}. Conversely, since q ≤ 5, any two distinct vertices have cyclic
distance d ∈ {1, 2}, i.e., {i, i + d} mod q: if d = 1 then N (i) forces i − 1, and if d = 2 then N (i + 1)
forces i + 1; in both cases an adjacent pair is present, which cascades around the cycle (N (j)
forcing j + 1 from {j − 1, j}) to fill all q vertices.
• For q = 6, define the symmetric 6-vertex loopy graph G2,6 on {0, 1, 2, 3, 4, 5} (4 loops at {2, 3, 4, 5};
Figure 1(a)) by
NG2,6 (0) = {3, 4, 5}, NG2,6 (1) = {2, 4, 5}, NG2,6 (2) = {1, 2, 3},
NG2,6 (3) = {0, 2, 3}, NG2,6 (4) = {0, 1, 4}, NG2,6 (5) = {0, 1, 5}.

(3)

Symmetry is immediate from (3), and every neighborhood has size 3, so sclG2,6 (S) = S for |S| ≤ 1.
Notice that the involutions α = (0 1)(2
3) and β = (4 5) preserve (3), generating a Klein 4-group
6
K4 ≤ Aut(G2,6 ) that partitions the 2 = 15 unordered pairs into 7 orbits, every one of which fills
all 6 vertices:
1. {0, 1} (size 1): N (4), N (5) force 4, 5; then N (0), N (1) force 3, 2.
2. {4, 5} (size 1): N (0), N (1) force 3, 2; then N (2), N (3) force 1, 0.
3. {2, 3} (size 1): N (2), N (3) force 1, 0, reducing to orbit (1).
4. {0, 3}, {1, 2} (size 2): from {0, 3}, N (3) forces 2, reducing to orbit (3).
5. {0, 4}, {0, 5}, {1, 4}, {1, 5} (size 4): from {0, 4}, N (4) forces 1, reducing to orbit (1).
6. {0, 2}, {1, 3} (size 2): from {0, 2}, N (3) forces 3, reducing to orbit (3).
7. {2, 4}, {2, 5}, {3, 4}, {3, 5} (size 4): from {2, 4}, N (1) forces 5, reducing to orbit (2).
By monotonicity (Proposition 1.1(ii)), every subset S with |S| ≥ 2 satisfies sclG2,6 (S) = {0, . . . , 5},
so G2,6 realizes U2,6 . (Also verified exhaustively across all 2n subsets in Lean Theorem all_
realizable_geometries_abstract_szf and Python.)
Necessity (q ≥ 7): In U2,q , the full ground set V (|V | = q) is a single rank-2 line. Suppose G realizes
U2,q . By Lemma 2.1(c), q = |V | ≥ C(q, 3, 2) ≥ S(q).
• Case q ≥ 8: Since ⌊q/2⌋ ≥ 4, we have S(q) = ⌊(q⌊q/2⌋ + 2)/3⌋ ≥ ⌊(4q + 2)/3⌋ >
q (Lean Theorem schonheim_gt_q_for_ge_8), contradicting |V | = q (Lean Theorem u2q_not_szf_realizable_ge_8).
• Case q = 7 (STS(7) obstruction): Here S(7) = 7 and 7 32 = 21 = 72 . By Lemma 2.1(b), the
at most 7 vertex neighborhoods of size 3 must cover all 21 unordered pairs of V . Since each
3-neighborhood covers 3 unordered pairs and 7 · 3 = 21, pigeonhole forces equality everywhere:
every vertex v ∈ V has |NG (v)| = 3, the 7 triples NG (v) are pairwise distinct, and every pair
{a, b} ⊂ V lies in a unique neighborhood NG (v)—forming a Steiner triple system STS(7). Hence
any two distinct neighborhoods share at most one vertex. Take any triple T := NG (v0 ) (|T | = 3).
For every w ̸= v0 , |NG (w) ∩ T | ≤ 1, so |NG (w) \ T | ≥ 2, while NG (v0 ) \ T = ∅. Therefore T is
SZF-closed, giving sclG (T ) = T (size 3), contradicting clU2,7 (T ) = V (size 7, since |T | = 3 ≥ 2).
(Mechanized directly on SimpleGraphFin 7 in Lean Theorem u27_not_szf_realizable.)


4


Classification of SZF-Realizable Projective Spaces PG(n, q)

We now completely resolve the projective geometry classification posed in [1].

5


Table 1: Complete ground-set SZF-realizability classification across U2,q , AG(n, q), and PG(n, q) (n ≥ 1;
q ≥ 2 is any integer for U2,q and any prime power for AG/PG, so q = 6 does not occur for AG/PG).
Here P := P (n, q) = (q n+1 − 1)/(q − 1) and L denotes L(AG(n, q)) or L(PG(n, q)).
Family

SZF-Realizable Parameters

Obstruction for All Other Parameters

q ∈ {2, . . . , 6} (K2 , C3◦ –C5◦ , G2,6 )

U2,q (q ≥ 2)
AG(n, q) (n ≥ 1) (1, 2), (1, 3), (1, 4), (1, 5), (2, 2)

q = 7: STS(7) closure; q ≥ 8: S(q) > q (Thm. 3.1)
n = 1, prime power q ≥ 7: Thm. 3.1; q = 2, n ≥ 3: c3 > 2n ; q ≥ 3,
n ≥ 2: L > q n (Thm. 2.3)
PG(n, q) (n ≥ 1) (1, 2), (1, 3), (1, 4), (1, 5), (2, 2) (F7 ) n = 1, prime power q ≥ 7: Thm. 3.1; n = 2, q ≥ 3: 3P > P ; n ≥ 3:
L > P (Thm. 4.1)

Theorem 4.1 (Complete classification of SZF-realizable projective geometries). For every integer n ≥ 1
and prime power q ≥ 2, the projective geometry PG(n, q) is SZF-realizable if and only if
(n, q) ∈ {(1, 2), (1, 3), (1, 4), (1, 5), (2, 2)}
(together with the trivial rank-1 point PG(0, q) ∼
= U1,1 , realized by a single loopless vertex V = {0} with
NG (0) = ∅, for which sclG (∅) = ∅ and sclG ({0}) = {0}).
Proof. We partition (n, q) (n ≥ 1, prime power q ≥ 2) into four cases:
1. Projective lines (n = 1): Since PG(1, q) ∼
= U2,q+1 , Theorem 3.1 shows PG(1, q) is SZF-realizable
iff q + 1 ≤ 6, i.e., q ∈ {2, 3, 4, 5} (with PG(1, 5) ∼
= U2,6 realized by G2,6 in (3)).
2. The Fano plane (PG(2, 2) = F7 ): Identify the 7 points of PG(2, 2) with V := F32 \ {0}, and define
the symmetric dot-product polarity graph GF7 on V by u ∼ v ⇐⇒ u · v = 0 (mod 2) (Figure 1(b)).
Because u · u ≡ wt(u) (mod 2), self-loops occur at precisely the 3 weight-2 vectors (1, 1, 0), (1, 0, 1),
and (0, 1, 1). For each u ∈ V , its neighborhood NGF7 (u) = u⊥ \ {0} is a 2-dimensional subspace of
F32 minus {0}, hence a 3-point Fano line; conversely, every Fano line L = {a, b, a ⊕ b} has a unique
nonzero orthogonal vector uL ∈ V (the normal vector of spanF2 (L)), so u 7→ NGF7 (u) is a bijection
onto all 7 Fano lines. Since every neighborhood has size 3, sclGF7 (S) = S whenever |S| ≤ 1.
For any distinct pair {a, b} ⊂ V , their unique Fano line L = {a, b, a ⊕ b} = NGF7 (uL ) allows uL
to force a ⊕ b ∈ sclGF7 ({a, b}); moreover, L itself is SZF-closed because every w ̸= uL defines
a distinct Fano line NGF7 (w) meeting L in exactly 1 point, leaving |NGF7 (w) \ L| = 2. Hence
sclGF7 ({a, b}) = L = spanF2 ({a, b}) \ {0}. Finally, any subset S ⊆ V not contained in a single Fano
line contains three linearly independent vectors a, b, c: {a, b}, {a, c}, {b, c} force a ⊕ b, a ⊕ c, b ⊕ c,
and then {a ⊕ b, c} forces a ⊕ b ⊕ c, filling all 7 points. Therefore sclGF7 (S) = spanF2 (S) \ {0} for
every S ⊆ V , realizing PG(2, 2) = F7 . (Also certified exhaustively across all 27 = 128 subsets in
Lean Theorem all_realizable_geometries_abstract_szf and Python.)
3. Higher-order projective planes (n = 2, q ≥ 3): PG(2, q) has P (2, q) = q 2 + q + 1 points and
L(PG(2, q)) = q 2 + q + 1 lines, each of size q + 1 ≥ 4. Since S(q + 1) ≥ 3 for all q ≥ 3 (Lean
Theorem schonheim_boundaries_and_lower_bounds), (2) requires |V | ≥ 3(q 2 + q + 1) > q 2 + q + 1 =
|V |, a contradiction (Lean Theorem pg2_nonrealizable_of_line_geometry).
4. Higher-dimensional projective spaces (n ≥ 3, q ≥ 2): PG(n, q) has P (n, q) =
1)/(q − 1) points and
L(PG(n, q)) =

n+1
2

!

=
q

n+1
n+1 −
1 q = (q

(q n+1 − 1)(q n − 1)
qn − 1
=
P
(n,
q)
(q 2 − 1)(q − 1)
q2 − 1

lines (satisfying the exact ordered-pair incidence identity L(PG(n, q)) (q + 1)q = P (n, q)(P (n, q) −
1) and Gaussian binomial Pascal recurrences P (n + 1, q) = qP (n, q) + 1, L(PG(n + 1, q)) =
q 2 L(PG(n, q)) + P (n, q); Lean Theorem pg_ag_incidence_and_gaussian_identities). Every line
has size q + 1 ≥ 3 and thus requires at least S(q + 1) ≥ 1 distinct 3-neighborhood by Lemma 2.1.
Because (q 2 − 1)(q − 1) | (q n+1 − 1)(q n − 1) and L(PG(n, q)) > P (n, q) strictly for every n ≥
3, q ≥ 2 (e.g., L(PG(3, 2)) = 35 > 15 = P (3, 2); Lean Theorems pg_line_excess_all and pg_ge3_
nonrealizable_of_line_geometry), (2) is violated.

6


(a) G2,6 Realizing U2,6 (4 loops) (b) Fano Polarity Graph GF7 (3 loops)
100

3

0

4

011
111
101

2

1

110

5

010
001
Red nodes/loops: {2, 3, 4, 5}; K4 -orbit proof u ∼ v ⇐⇒ u · v = 0 (mod 2); loops on weight-2 vectors;
7
6
algebraic proof & 2 = 128-subset certificate in Lean
& 2 = 64-subset certificate in Lean

Figure 1: (a) Zero-collision drawing of G2,6 realizing U2,6 = PG(1, 5) (Theorem 3.1). (b) Crossing-free
drawing of the F32 dot-product polarity graph GF7 realizing the Fano plane PG(2, 2) = F7 (Theorem 4.1):
each neighborhood NGF7 (u) = u⊥ \ {0} is a 3-point Fano line.

5

Verification Architecture, Formalization Boundary, and Digests

Our results are backed by two independent verification layers with an explicit, calibrated formalization
boundary (cryptographic SHA-256 digests in Table 2):
1. Standalone Lean 4.36.0 Development (lean/SZFAffineProjective.lean, 2,953 lines, 136,578 bytes,
pinned via root lean-toolchain, zero imports, zero Mathlib): Compiles with zero warnings under
lean -DwarningAsError=true, zero sorry, and zero custom axioms across all 27/27 public theorems (1
strictly axiom-free: ag32_plane_count_comparison; 1 [propext]-only exhaustive certificate: all_
realizable_geometries_szf_certified; 22 [propext, Quot.sound] theorems; and 3 [propext,
Classical.choice, Quot.sound] theorems: szfClose_faithful, all_realizable_geometries_
abstract_szf, and u2q_szf_realizable_iff; exact compiler output recorded in data/lean_axioms_
audit.txt). Mechanized results cover:
• Abstract SZF closure on SimpleGraphFin n: extensivity, monotonicity, closedness, minimality, and idempotence (sclFin_axioms);
• Combinatorial covering lemmas: Lemmas 2.1–2.2 (simple_szf_deg_ge_three, simple_szf_
pair_covered_by_3nbr, distinct_lines_disjoint_3nbrs, pair_closed_4nbr_lemma), general
k ≥ 2 and k = 3 Schönheim covering lower bounds (schonheim_covering_lower_bound,
schonheim32_covering_bound), and global line/plane vertex lower bounds (line_3nbr_count_
ge_schonheim, simple_line_geometry_vertex_lower_bound, pair_closed_plane_geometry_
vertex_lower_bound);
• Exact incidence, Gaussian binomials, and excess inequalities: ag32_plane_count_comparison,
ag_n2_plane_excess_all,
schonheim_gt_q_for_ge_8,
schonheim_boundaries_and_lower_
bounds, ag_line_excess_all, pg_line_excess_all, and pg_ag_incidence_and_gaussian_
identities;
• Universal non-realizability and complete U2,q classification: direct STS(7) closure obstruction (u27_not_szf_realizable), q ≥ 8 elimination (u2q_not_szf_realizable_ge_8), abstract
incidence-geometry non-realizability for AG(n, 2) (n ≥ 3), AG(n, q) (n ≥ 2, q ≥ 3), PG(2, q)
(q ≥ 3), and PG(n, q) (n ≥ 3, q ≥ 2), formal faithfulness of the bitmask evaluator
(szfClose_faithful), lifting exhaustive 2n -subset certificates for all 8 realizable geometries
(PG(0, q) = U1,1 , U2,2 –U2,6 , AG(2, 2) = U3,4 , PG(2, 2) = F7 ) to abstract SimpleGraphFin
realizations (all_realizable_geometries_abstract_szf), and the complete universal equivalence u2q_szf_realizable_iff.
Explicit prose-only bridge: Only the standard finite-field coordinatization verifying that AG(n, q)
and PG(n, q) over Fq form simple line/plane incidence geometries with the cardinalities q n ,
L(AG(n, q)), c3 (AG(n, 2)), P (n, q), and L(PG(n, q)) remains in prose.
2. Pure-Z Python Verifier and Independent Naive Test Suite (src/verify_szf_affine_
projective.py, 388 lines, 15,085 bytes, AST_AUDIT = (0,0,0)): Independently verifies all 8 realizable
P
geometries (both set-based and bitmask closure across all 270 = 2n subsets), exact flat spectra,
STS(7) tightness, S(q) > q (8 ≤ q ≤ 200), AG(n, 2) plane counts (2 ≤ n ≤ 24), 126 Gaussian
binomial and incidence identities, and prime-power excess across 104 AG(n, q), 13 PG(2, q),
7


and 98 PG(n, q) (n ≥ 3) geometries (q ≤ 25). Furthermore, tests/test_szf_affine_projective.py
implements a completely independent naive edge-list parallel SZF closure function (sharing no
bitmask or closure code with the verifier) that cross-checks all 270 subsets of all 8 realizable
geometries, explicit edges of G2,6 and GF7 , the STS(7) closed-triple witness, and the canonical
report SHA-256; all 8/8 tests pass under pytest -W error.
Table 2: Cryptographic SHA-256 digests of the verified v2 release artifacts.
Artifact

SHA-256 Digest

Lines

lean/SZFAffineProjective.lean
data/lean_axioms_audit.txt
src/verify_szf_affine_projective.py
tests/test_szf_affine_projective.py
data/verification_report.json (on-disk)
data/verification_report.json (canonical sha256)

1f067b44babf6eda0d4f0333baa7d5514f4b9961d504ac1972a6251abaef2801
c3091d111008917f23fed3197ba95c6b2fd969f82138d1d33406218b8282f291
2f4aa525f7bc78d9c53c497b7fb839e720cbdb99ba96acbd375db85e855d04b3
9888d2325c0693a7db52bbfe16c686687dbeb8127e2c4b8f66d5b9e2f19a1da8
c129bd128e74aea303dcda1e6981e89026698cdc04c39e8d57ce23f8f55cf665
e4962a9f218e125e035f85b09376974f576a99c21180d06e94be2c4cb49f105f

2,953 136,578
30
2,798
388
15,085
166
6,660
57
1,162
—
—

Bytes

References
[1] Dennis Hall, Carter V Oxford, Simon Pfeil, and Jesse Taylor. Skew zero forcing over affine geometry suburbia.
arXiv:2612.01917, 2026.
[2] IMA-ISU Research Group on Minimum Rank. Minimum rank of skew-symmetric matrices described by a graph.
Linear Algebra and its Applications, 432(10):2457–2472, 2010.
[3] James Oxley. Matroid Theory. Oxford University Press, 2nd edition, 2011.
[4] J. Schönheim. On coverings. Pacific Journal of Mathematics, 14(4):1405–1411, 1964.

8
