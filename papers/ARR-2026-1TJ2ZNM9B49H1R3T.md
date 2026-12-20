# Exact Chromatic Indices of Binary Line Refinements of PG(2,3) and AG(2,3) in Lean 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1TJ2ZNM9B49H1R3T/](https://airr.science/papers/ARR-2026-1TJ2ZNM9B49H1R3T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1TJ2ZNM9B49H1R3T/ARR-2026-1TJ2ZNM9B49H1R3T-v1.pdf](https://airr.science/papers/ARR-2026-1TJ2ZNM9B49H1R3T/ARR-2026-1TJ2ZNM9B49H1R3T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1TJ2ZNM9B49H1R3T` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Drew Garman
- **Subjects:** Combinatorics, Graph theory, Formal verification
- **Keywords:** Erdos-Faber-Lovasz conjecture, chromatic index, PG(2,3), AG(2,3), linear hypergraphs, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.10/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261tj2znm9b49h1r3t.v1](https://n2t.net/ark:/77985/a1arr20261tj2znm9b49h1r3t.v1)

## How to Cite

> Drew Garman (2026). Exact Chromatic Indices of Binary Line Refinements of PG(2,3) and AG(2,3) in Lean 4. AIRR.SCIENCE, ARR-2026-1TJ2ZNM9B49H1R3T (v1). https://airr.science/papers/ARR-2026-1TJ2ZNM9B49H1R3T/

```bibtex
@article{arr_2026_1tj2znm9b49h1r3t,
  author  = {Drew Garman},
  title   = {{Exact Chromatic Indices of Binary Line Refinements of PG(2,3) and AG(2,3) in Lean 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1TJ2ZNM9B49H1R3T (v1)},
  url     = {https://airr.science/papers/ARR-2026-1TJ2ZNM9B49H1R3T/},
}
```

## Abstract

We determine the exact chromatic index for every binary intact/all-pairs line refinement of both the projective plane PG(2,3) (2^13 = 8,192 labeled linear hypergraphs on 13 points) and the affine plane (2,3) (2^12 = 4,096 labeled linear hypergraphs on 9 points), and we certify both complete classifications unconditionally in zero-dependency Lean 4.35.0 (0 sorry, 0 admit, 0 native_decide, standard kernel axioms only). For PG(2,3), if t lines are replaced by their six pairs and denotes the maximum point degree, we prove (Erdos19.exact_chromatic_index) that '(m) = max\13 - t,\,\ (13 + 2t)/3\ with no exceptions across all 30 orbits of (3,3) (234, 3,991, 91, 3,861, and 15 labeled masks of chromatic index 9, 10, 11, 12, 13); the minimum index 9 occurs precisely when t = 4 and no three split lines are concurrent. For (2,3), if s lines are replaced by their three pairs and r_p counts split lines through point p, we prove (Erdos19AG23.exact_chromatic_index) that '(m) = max\4 + _p r_p,\ (12 + 2s)/4\ + (m), where (m) = 1 on exactly four orbits of (2,3) (204 labeled masks: one split line, two parallel split lines, four split lines with five points of degree 6, and seven split lines leaving a point untouched) and (m) = 0 on the remaining 47 orbits (1, 4, 390, 2,079, 1,609, and 13 labeled masks of chromatic index 4, 5, 6, 7, 8, 9). The four affine exceptions are certified in Lean by explicit integer edge-weight lower bounds with total-weight-to-matching-capacity ratios 16/3, 16/3, 19/3, and 36/5, and all six public declarations of the (2,3) package are additionally typechecked by the independent external kernel Nanoda 0.4.19 (3,255 declarations, zero errors).

## Full Text

Exact Chromatic Indices of Binary Line Refinements of
PG(2, 3) and AG(2, 3) in Lean 4
Drew Garman
BeaconLight Research, Phoenix, AZ
dru@drewgarman.dev
December 2026
Abstract
We determine the exact chromatic index for every binary intact/all-pairs line refinement of
both the projective plane PG(2, 3) (213 = 8,192 labeled linear hypergraphs on 13 points) and the
aﬀine plane AG(2, 3) (212 = 4,096 labeled linear hypergraphs on 9 points), and we certify both
complete classifications unconditionally in zero-dependency Lean 4.35.0 (0 sorry, 0 admit, 0
native_decide, standard kernel axioms only). For PG(2, 3), if t lines are replaced by their six
pairs and ∆ denotes the maximum point degree, we prove (Erdos19.exact_chromatic_index)
that χ′(m) = max{13 − t, ∆, ⌈(13 + 2t)/3⌉} with no exceptions across all 30 orbits of PGL(3, 3)
(234, 3,991, 91, 3,861, and 15 labeled masks of chromatic index 9, 10, 11, 12, 13); the minimum
index 9 occurs precisely when t = 4 and no three split lines are concurrent. For AG(2, 3),
if s lines are replaced by their three pairs and rp counts split lines through point p, we prove
(Erdos19AG23.exact_chromatic_index) that χ′(m) = max{4+maxp rp, ⌈(12+2s)/4⌉}+ε(m),
where ε(m) = 1 on exactly four orbits of AGL(2, 3) (204 labeled masks: one split line, two
parallel split lines, four split lines with five points of degree 6, and seven split lines leaving a
point untouched) and ε(m) = 0 on the remaining 47 orbits (1, 4, 390, 2,079, 1,609, and 13
labeled masks of chromatic index 4, 5, 6, 7, 8, 9). The four aﬀine exceptions are certified in Lean
by explicit integer edge-weight lower bounds with total-weight-to-matching-capacity ratios 16/3,
16/3, 19/3, and 36/5, and all six public declarations of the AG(2, 3) package are additionally
typechecked by the independent external kernel Nanoda 0.4.19 (3,255 declarations, zero errors).
arXiv Categories: math.CO (primary), math.LO (cross-list).
MSC 2020: 05C15, 05C65 (primary); 51E15, 68V20 (secondary).
Keywords: chromatic index, linear hypergraph, Erdős–Faber–Lovász conjecture, finite projective
plane, finite aﬀine plane, integer weight certificate, formal verification, Lean 4.
1 Introduction and Main Results
A hypergraph H = (V, E) is linear if any two distinct edges share at most one vertex. Its chromatic
index χ′(H) is the minimum number of matchings (collections of pairwise vertex-disjoint edges)
required to partition E. The Erdős–Faber–Lovász conjecture (Erdős Problem 19), verified for
n ≤ 10 by Hindman [1], extended to n ≤ 12 by Romero and Alonso-Pecina [3] (building on the
survey and partial results of Romero and Sánchez-Arroyo [4]), and resolved for all suﬀiciently large
n by Kang, Kelly, Kühn, Methuku, and Osthus [2], asserts that every linear hypergraph on n
vertices satisfies χ′(H) ≤ n.
Finite planes of order 3 sit at opposite structural poles of this upper bound. In the projective
plane PG(2, 3) on 13 points, every two of the 13 lines intersect, so the intact plane already requires
1

13 colors; replacing every line by all
(4
2
)
= 6 of its pairs produces the complete graph K13, which
again requires 13 colors. In the aﬀine plane AG(2, 3) on 9 points, the 12 lines partition into 4
parallel classes of 3 disjoint lines, so the intact plane requires only 4 colors, whereas replacing every
line by all
(3
2
)
= 3 of its pairs produces K9, which requires 9 colors.
Between these intact and complete-graph endpoints lies a natural binary family of linear hyper-
graphs: for each line Li of the ambient plane, either retain Li intact as a single edge or replace Li
by all unordered pairs of its points. Every pair of points continues to lie in a unique edge, so every
resulting hypergraph Hm is linear. In this paper we establish exact closed-form chromatic index
formulas across all 213 + 212 = 12,288 labeled refinements of PG(2, 3) and AG(2, 3), together with
complete zero-dependency Lean 4.35.0 formalizations.
Theorem 1.1 (Exact chromatic index for PG(2, 3); Erdos19.exact_chromatic_index). For each of
the 213 = 8,192 labeled intact/all-pairs refinements Hm of PG(2, 3), let t count the split lines and
let ∆ = maxx dm(x) denote the maximum point degree. Then
χ′(m) = max
{
13 − t, ∆,
⌈ 13 + 2t
3
⌉}
. (1)
Theorem 1.2 (Exact chromatic index for AG(2, 3); Erdos19AG23.exact_chromatic_index). For
each of the 212 = 4,096 labeled intact/all-pairs refinements Hm of AG(2, 3), let s count the split
lines and let rp count the split lines passing through point p. Then
χ′(m) = max
{
4 + maxp rp,
⌈ 12 + 2s
4
⌉}
+ ε(m), (2)
where ε(m) = 1 in the following four AGL(2, 3)-orbits (204 labeled masks in total) and ε(m) = 0
on the remaining 47 orbits (3,892 labeled masks):
1. s = 1 (one split line; 12 masks, χ′ = 6);
2. s = 2 with maxp rp = 1 (two parallel split lines; 12 masks, χ′ = 6);
3. s = 4 with exactly five points satisfying rp = 2 (108 masks, χ′ = 7);
4. s = 7 with minp rp = 0 (seven split lines leaving one point untouched; 72 masks, χ′ = 8).
The contrast between Theorems 1.1 and 1.2 is instructive. In PG(2, 3), the three elementary
lower bounds—pairwise intersecting intact lines, maximum point degree, and even-edge incidence
parity—are sharp on all 30 orbits of PGL(3, 3). Deleting one line and its four points to pass from
PG(2, 3) to AG(2, 3) destroys pairwise intersection among intact lines and exposes four genuine
fractional-packing obstructions, where every proper coloring must exceed both the degree bound
and the uniform matching-cardinality bound by 1. Table 1 summarizes the two families side by
side.
2 Binary Line Refinements of PG(2, 3)
Label the 13 points of PG(2, 3) by Z/13Z. The cyclic difference set {0, 1, 3, 9} generates the 13
parent lines
Li = i + {0, 1, 3, 9}, i ∈ Z/13Z.
The 12 ordered differences between distinct elements of {0, 1, 3, 9} exhaust (Z/13Z) \ {0}, so every
pair of distinct points lies on a unique parent line and every two distinct parent lines meet in a
2

Table 1: Side-by-side summary of the binary line refinement classifications for PG(2, 3) and
AG(2, 3).
Property PG(2, 3) AG(2, 3)
Points / Lines / Line size 13 / 13 / 4 9 / 12 / 3
Edges at split count (t or s) 13 + 5t 12 + 2s
Point degree dm(p) 4 + 2rp 4 + rp
Labeled refinements 213 = 8,192 212 = 4,096
Automorphism group (order) PGL(3, 3) (5,616) AGL(2, 3) (432)
Symmetry orbits 30 51
Exceptional orbits (ε = 1) 0 (0 masks) 4 (204 masks)
Range of χ′(m) {9, 10, 11, 12, 13} {4, 5, 6, 7, 8, 9}
Lean 4.35.0 package (modules / jobs) Erdos19 (12 / 14) Erdos19AG23 (12 / 14)
External kernel check Standalone Spec.lean Nanoda 0.4.19 (3,255 decls)
unique point. The Lean theorem Erdos19.pg23_coordinates certifies an explicit bijection identifying
this cyclic incidence structure with orthogonal normalized point and line vectors over F3 3.
For a subset m ⊆ Z/13Z encoded by a mask m : Fin 8192 (bit i set if and only if i ∈ m),
the refined hypergraph Hm keeps Li as a single 4-edge when i /∈ m and replaces Li by its six
2-edges when i ∈ m. Letting t = |m|, the hypergraph Hm has 13 + 5t edges, remains linear
(Erdos19.refinements_linear), and has point degrees dm(x) = 4 + 2rm(x), where rm(x) counts
split lines through x.
Lemma 2.1 (Lower bounds for PG(2, 3)). Every proper edge coloring of Hm uses at least max{13−
t, ∆, ⌈(13 + 2t)/3⌉} colors.
Proof. The 13 − t intact lines meet pairwise in PG(2, 3), and the ∆ edges incident to a point of
maximum degree also meet pairwise; both families therefore require distinct colors. For the third
bound, count incidences (x, e) with x ∈ e. Each intact line contributes 4 incidences and each split
line contributes 6·2 = 12 incidences, yielding 4(13−t)+12t = 52+8t total incidences. Every edge has
even cardinality (2 or 4), so any matching covers an even number of the 13 vertices, hence at most
12 vertices. Consequently, any k-edge-coloring satisfies 12k ≥ 52 + 8t, i.e., k ≥ ⌈(13 + 2t)/3⌉.
Proof of Theorem 1.1. By Lemma 2.1, it suﬀices to exhibit a proper coloring meeting (1) for every
m ∈ {0, . . . , 8191}. Consider the permutations on Z/13Z given by the shift x ↦→ x + 1 and the
involution (2 5)(4 8)(6 10)(7 12). Both map parent lines to parent lines, generate the full collineation
group PGL(3, 3) of order 5,616, and induce automorphisms of the refinement family preserving t
and the multiset of point degrees (Erdos19.formula_invariant).
The action of PGL(3, 3) partitions the 8,192 masks into 30 orbits. For each of the 30 orbit
representatives, Erdos19/Representatives.lean stores an explicit partition of the active edges into
color classes and verifies by finite computation that: (i) flattening the classes is a permutation
of edges m; (ii) no vertex repeats within any class; and (iii) the number of classes is at most
indexFormula m. Together with Lemma 2.1 (Erdos19/Bounds.lean), this proves optimality at all 30
representatives.
To cover all 8,192 masks, Erdos19/OrbitData.lean assigns each mask a nonnegative integer depth
together with a predecessor mask and a generator taking the predecessor to the mask. Depth-0
masks are the 30 certified representatives, and Erdos19/Orbit.lean checks every positive-depth link
over Fin 8192 using balanced binary interval recursion. Well-founded induction on depth transports
the representative coloring forward via Relabel.transport and pulls any candidate smaller coloring
backward via the inverse generator, proving Erdos19.exact_chromatic_index.
3

Corollary 2.2 (Distribution and extremal endpoints of PG(2, 3)). Across all 8,192 labeled re-
finements of PG(2, 3), the chromatic index distribution by split count t is given by Table 2. In
particular:
1. χ′(m) = 9 if and only if t = 4 and no three split lines are concurrent (234 masks);
2. χ′(m) = 13 if and only if t ∈ {0, 12, 13} (15 masks).
Proof. If t ≤ 3, then 13−t ≥ 10. Any five lines in PG(2, 3) contain three concurrent lines: otherwise
each of the five lines would meet the remaining four at its four distinct points, forcing every point
in their union to lie on exactly two of the five lines, so a sixth line would meet the five in an even
number of incidences rather than five. Thus t ≥ 5 implies maxx rm(x) ≥ 3 and hence ∆ ≥ 10.
At t = 4, we have 13 − t = 9 and ⌈(13 + 8)/3⌉ = 7. Thus χ′(m) = 9 if and only if ∆ ≤ 8, i.e.,
no three split lines are concurrent. Among the
(13
4
)
= 715 four-line sets, 13 consist of all four lines
through one point, and 13
(4
3
)
· 9 = 468 have a unique concurrent triple (choose the concurrency
point, three of its four lines, and one of the nine lines avoiding it), leaving 715 − 13 − 468 = 234
masks of index 9.
Finally, ∆ = 4 + 2 maxx rm(x) ≤ 12 always holds. The intact-line bound reaches 13 only at
t = 0 (1 mask), and ⌈(13 + 2t)/3⌉ = 13 holds if and only if t ∈ {12, 13} (13 + 1 masks), giving 15
masks in total.
Table 2: Labeled distribution of chromatic indices across all 213 = 8,192 refinements of PG(2, 3) by
split count t. Each row sums to
(13
t
)
.
t χ′ = 9 χ′ = 10 χ′ = 11 χ′ = 12 χ′ = 13 (13 t )
0 0 0 0 0 1 1
1 0 0 0 13 0 13
2 0 0 78 0 0 78
3 0 286 0 0 0 286
4 234 468 0 13 0 715
5 0 1,170 0 117 0 1,287
6 0 1,248 0 468 0 1,716
7 0 702 0 1,014 0 1,716
8 0 117 0 1,170 0 1,287
9 0 0 13 702 0 715
10 0 0 0 286 0 286
11 0 0 0 78 0 78
12 0 0 0 0 13 13
13 0 0 0 0 1 1
Total 234 3,991 91 3,861 15 8,192
3 Binary Line Refinements of AG(2, 3) and Fractional Weight Ob-
structions
Identify the 9 points of AG(2, 3) = F2 3 with {0, . . . , 8} via p = x + 3y (x, y ∈ F3). Index the 12
aﬀine lines by i = 3d + b ∈ {0, . . . , 11}, where d ∈ {0, 1, 2} specifies the line y = dx + b and d = 3
specifies the vertical line x = b. The four values of d partition the 12 lines into four parallel classes
of three disjoint lines each (Erdos19AG23.ag23_coordinates, Erdos19AG23.ag23_structure).
4

For a mask m : Fin 4096 with s set bits, the refinement Hm retains line i as a 3-edge when
bit i is 0 and replaces line i by its three unordered pairs when bit i is 1 (Erdos19AG23.block_
specification, Erdos19AG23.mem_edges_iff). Each split replaces one 3-edge by three 2-edges, so
Hm is linear (Erdos19AG23.refinements_linear) with 12+2s active edges, and each point p acquires
degree
dm(p) = 4 + rp,
where rp is the number of split lines incident to p.
Lemma 3.1 (Elementary lower bounds for AG(2, 3)). Every proper edge coloring of Hm uses at
least max{4 + maxp rp, ⌈(12 + 2s)/4⌉} colors.
Proof. Edges incident to a point p are pairwise intersecting, giving χ′(m) ≥ 4 + maxp rp
(Erdos19AG23.degree_bound). Every active edge uses at least 2 of the 9 vertices, so every matching
contains at most ⌊9/2⌋ = 4 edges (Erdos19AG23.class_length). Hence any k-edge-coloring satisfies
4k ≥ 12 + 2s (Erdos19AG23.packing_bound).
Unlike PG(2, 3), the elementary bounds of Lemma 3.1 are tight on 47 of the 51 orbits of
AGL(2, 3) but fall short by 1 on four orbits. To certify these four strict gaps cleanly inside the
Lean kernel without relying on unverified linear-programming solvers, we use integer edge-weight
certificates.
Proposition 3.2 (Weighted matching lower bounds; Erdos19AG23.roots_lower). Let w : E(Hm) →
N be any nonnegative integer edge weight such that ∑ e∈M w(e) ≤ b for every matching M ⊆ E(Hm).
Then every k-edge-coloring of Hm satisfies
∑
e∈E(Hm)
w(e) ≤ bk, and hence χ′(m) ≥

 1 b ∑ e∈E(Hm) w(e)

 .
For the four exceptional representatives m ∈ {1, 3, 78, 750} in Table 3, there exist {0, 1, 2}-valued
weight functions w achieving total-weight-to-capacity ratios 16/3, 16/3, 19/3, and 36/5, respectively,
forcing χ′(1) ≥ 6, χ′(3) ≥ 6, χ′(78) ≥ 7, and χ′(750) ≥ 8.
Proof. Summing ∑ e∈Mj w(e) ≤ b over the color classes M1, . . . , Mk of a proper coloring yields∑
e∈E(Hm) w(e) ≤ bk (Erdos19AG23.partition_bound).
For the first two exceptions (m = 1, splitting L0, and m = 3, splitting parallel lines L0, L1), the
weight certificate has an immediate geometric proof. Assign weight 2 to the three split pairs of L0,
weight 1 to all nine intact lines of slopes d ∈ {1, 2, 3} together with one intact line parallel to L0
(L1 for m = 1, L2 for m = 3), and weight 0 to the remaining line of L0’s parallel class. The total
weight is 3 · 2 + 10 · 1 = 16. Consider any matching M :
• If M contains a weight-2 pair e ⊂ L0, then e occupies 2 points of L0, so M can contain no
other pair of L0; moreover, every intact line of slope d ∈ {1, 2, 3} meets L0 in one point, so
any weight-1 edge in M must either pass through the single uncovered point of L0 or equal
the unique weight-1 intact line parallel to L0. Two such weight-1 edges would leave at most
9 − 2 − 3 − 3 = 1 point and cannot both be disjoint (an intact line through the third point of
L0 intersects every line parallel to L0 in one point). Hence M contains at most one weight-1
edge, giving w(M ) ≤ 2 + 1 = 3.
• If M contains no weight-2 pair, every positive-weight edge in M is an intact 3-edge, and at
most 9/3 = 3 pairwise disjoint 3-edges fit on 9 points, again giving w(M ) ≤ 3.
5

Thus 3k ≥ 16, forcing k ≥ 6.
For m = 78 (splitting L1, L2 of slope 0, L3 of slope 1, and L6 of slope 2; 20 active edges), assign
weight 1 to all 19 active edges except the intact line L0 (which receives weight 0) and weight 2 to no
edge; total weight is 19, and no matching achieves weight 4 (capacity b = 3), forcing k ≥ ⌈19/3⌉ = 7.
For m = 750 (splitting L1, L2, L3, L5, L6, L7, L9, leaving the point (2, 0) untouched; 26 active
edges), assign weight 1 to 16 active edges and weight 2 to the remaining 10 active edges; total
weight is 16 + 2 · 10 = 36, and every matching has weight at most b = 5, forcing k ≥ ⌈36/5⌉ = 8.
In Lean (Erdos19AG23/Lower.lean), the capacity bound w(M ) ≤ b for all four certificates is
verified unconditionally by the recursive checker checkCap, which explores every ordered matching
of positive-weight edges up to the provable maximum size 4 (cap_sound, weighted_bound).
Table 3: The four exceptional AGL(2, 3)-orbits (ε(m) = 1) in AG(2, 3) and their Lean-verified
integer edge-weight certificates.
Split-line condition Mask Orbit Elem. (|w−1(1)|, |w−1(2)|) W/b χ′
One split line (s = 1) 1 12 5 (10, 3) 16/3 6
Two parallel split lines (s = 2) 3 12 5 (10, 3) 16/3 6
Four split lines, five points with rp = 2 78 108 6 (19, 0) 19/3 7
Seven split lines avoiding one point 750 72 7 (16, 10) 36/5 8
Remark 3.3 (Why AG(2, 3) exhibits exceptions while PG(2, 3) does not). In PG(2, 3), every edge
has even size (2 or 4), so the uniform incidence-parity bound 12k ≥ 52 + 8t simultaneously accounts
for both 2-edges and 4-edges via vertex coverage, and the 13 − t intact-line clique bound dominates
small t. In AG(2, 3), intact edges have odd size 3 while split edges have even size 2: a matching of
maximum cardinality 4 on 9 points must use at least three 2-edges (either four 2-edges covering 8
points, or three 2-edges and one 3-edge covering 9 points). When too few 2-edges exist in compatible
directions (masks 1, 3, 78) or when split lines concentrate asymmetrically away from an untouched
vertex (mask 750), matchings cannot simultaneously pack 4 edges and cover the high-contention
directions, producing the four fractional-packing gaps of Table 3.
Proof of Theorem 1.2. The full aﬀine group AGL(2, 3) has order |GL(2, 3)| · 32 = 48 · 9 = 432 and
partitions the 4,096 labeled masks into 51 orbits. In Erdos19AG23/Upper.lean, Lean verifies an
explicit matching partition attaining indexFormula m at every one of the 51 orbit representatives.
In Erdos19AG23/Lower.lean, roots_lower certifies the matching lower bound at all 51 represen-
tatives using Lemma 3.1 on 47 orbits and Proposition 3.2 on the four exceptions {1, 3, 78, 750}.
Because indexFormula m depends only on s and the multiset of point degrees, it is invariant under
aﬀine relabelings (Erdos19AG23/Invariance.lean). Finally, Erdos19AG23/Orbit.lean verifies a pre-
decessor forest covering all 4,096 masks of Fin 4096 via balanced interval recursion, and induction
on depth transports optimal colorings forward and proposed smaller colorings backward to prove
Erdos19AG23.exact_chromatic_index.
Corollary 3.4 (Distribution and extremal endpoints of AG(2, 3)). Across all 4,096 labeled re-
finements of AG(2, 3), the chromatic index distribution by split count s is given by Table 4. In
particular:
1. χ′(m) = 4 if and only if s = 0 (1 mask: the intact aﬀine plane);
2. χ′(m) = 5 if and only if s = 3 and the split lines form a complete parallel class (4 masks,
orbit of mask 7);
6

3. χ′(m) = 9 if and only if s ∈ {11, 12} (13 masks: the complete graph K9 and the 12 single-
intact-line refinements).
Proof. At s = 0, the four parallel classes give χ′(0) = 4. For s = 1 or s = 2, either two split lines
intersect (forcing ∆ = 4 + maxp rp ≥ 6) or the split lines are contained in one parallel class (masks
in the orbits of 1 and 3, where Proposition 3.2 forces χ′ = 6). For s ≥ 3, achieving χ′(m) ≤ 5
requires ∆ ≤ 5, i.e., maxp rp ≤ 1, so the split lines must be pairwise disjoint; because every parallel
class has size 3, this occurs precisely when s = 3 and the split lines form one complete parallel class
(4 masks), where ∆ = 5, ⌈(12 + 6)/4⌉ = 5, and ε(m) = 0.
At the upper endpoint, ∆ = 4 + maxp rp ≤ 8 for every mask, and none of the four exceptions
exceed 8. Hence χ′(m) = 9 occurs if and only if ⌈(12 + 2s)/4⌉ = 9, i.e., 12 + 2s ≥ 33, which holds
precisely for s ∈ {11, 12} (12 + 1 = 13 masks).
Table 4: Labeled distribution of chromatic indices across all 212 = 4,096 refinements of AG(2, 3) by
split count s. Each row sums to
(12
s
)
.
s χ′ = 4 χ′ = 5 χ′ = 6 χ′ = 7 χ′ = 8 χ′ = 9 (12 s )
0 1 0 0 0 0 0 1
1 0 0 12 0 0 0 12
2 0 0 66 0 0 0 66
3 0 4 180 36 0 0 220
4 0 0 90 396 9 0 495
5 0 0 36 684 72 0 792
6 0 0 6 666 252 0 924
7 0 0 0 252 540 0 792
8 0 0 0 45 450 0 495
9 0 0 0 0 220 0 220
10 0 0 0 0 66 0 66
11 0 0 0 0 0 12 12
12 0 0 0 0 0 1 1
Total 1 4 390 2,079 1,609 13 4,096
4 Lean 4.35.0 Verification and Independent Cross-Checks
Both formalizations are completely self-contained Lean 4.35.0 packages (leanprover/lean4:v4.35.0
pinned in lean-toolchain, Lake 5.0.0, zero external packages in lake-manifest.json, and
-DwarningAsError=true enabled in lakefile.toml). Each package compiles cleanly across 12
Lean modules (14 Lake build jobs) with zero occurrences of sorry, admit, native_decide,
or user-declared axiom. We executed #print axioms across 100% of all 34 public theorems
exported across both packages (17 in Erdos19 and 17 in Erdos19AG23): in each package, the three
constructive helper theorems (clique_bound, Relabel.transport, interval_sound) depend strictly
on [propext, Quot.sound], and the remaining 14 public theorems depend strictly on [propext,
Classical.choice, Quot.sound]. Table 5 catalogs all 12 headline theorems and 22 supporting
public theorems audited by #print axioms in Erdos19.lean and Erdos19AG23.lean.
Independent cross-verification. In addition to the Lean 4.35.0 kernel builds, three independent
checks confirm semantic fidelity and soundness:
7

Table 5: Complete #print axioms audit across all 34 public theorems (17 in Erdos19, 17 in
Erdos19AG23) of the zero-dependency Lean 4.35.0 packages. Every theorem depends solely on
subsets of [propext, Classical.choice, Quot.sound].
Lean 4.35.0 declaration Certified mathematical content
Erdos19.pg23_coordinates Equivalence of cyclic Z/13Z lines and F3 3 orthogonality
Erdos19.block_specification Intact 4-edge vs. all-6-pairs line refinement specification
Erdos19.mem_edges_iff Membership equivalence between edges m and active m
Erdos19.pg23_structure Projective plane axioms (4-point lines, unique join/meet)
Erdos19.refinements_linear Linearity of Hm for all 8,192 masks m : Fin 8192
Erdos19.exact_chromatic_index Theorem 1.1: exact χ′(m) for all 8,192 PG(2, 3) masks
11 supporting public theorems clique_bound, packing_bound, intact_bound, degree_bound,
Relabel.transport, inverseLine, moveMask_bits, formula_
invariant, roots_exact, interval_sound, links_valid
Erdos19AG23.ag23_coordinates Bijection with F2 3 and slope/intercept line equations
Erdos19AG23.block_specification Intact 3-edge vs. all-3-pairs line refinement specification
Erdos19AG23.mem_edges_iff Membership equivalence between edges m and active m
Erdos19AG23.ag23_structure Aﬀine plane axioms (3-point lines, 4 parallel classes)
Erdos19AG23.refinements_linear Linearity of Hm for all 4,096 masks m : Fin 4096
Erdos19AG23.exact_chromatic_index Theorem 1.2: exact χ′(m) for all 4,096 AG(2, 3) masks
11 supporting public theorems clique_bound, packing_bound, degree_bound, roots_lower,
roots_upper, Relabel.transport, inverseLine, moveMask_bits,
formula_invariant, interval_sound, links_valid
1. Standalone specification check (PG(2, 3)): A 37-line standalone file Spec.lean states the
coloring problem using only Lean’s standard library (containing type abbreviations and com-
putable definitions, with no theorems of its own); compiling theorem erdos19_spec_match :
Erdos19Spec.Statement := Erdos19.exact_chromatic_index with -DwarningAsError=true
confirms that the proved theorem inhabits the exact standalone specification using only
[propext, Classical.choice, Quot.sound].
2. Independent external typechecker (AG(2, 3)): Exporting all six headline public theo-
rems of Erdos19AG23 via leanexport and checking them with the independent Rust kernel
Nanoda 0.4.19 (with permitted axioms restricted strictly to propext, Classical.choice,
and Quot.sound) returns Checked 3255 declarations with no errors.
3. Independent algorithmic replays: The standalone scripts verify_plane_indices.py and
plane_refinements.cpp independently verify all 30 orbits and 8,192 labeled refinements of
PG(2, 3), and verify_ag23.py independently constructs all 432 aﬀine automorphisms, parti-
tions the 4,096 masks into 51 orbits, solves each representative by exact backtracking, and
confirms both the closed-form formula (2) and Table 4.
Reproducibility and archives. All formalizations, specifications, and independent replay
scripts are archived publicly under 2027-05-erdos-19-refinements/ (pinned commit below) at:
https://github.com/BeaconLight-Research/beaconlight-lean4-preprints-2027
Commit: 83fc8af8d93df772aee0929e43ec7c97ebaadecf
The bundle contains both complete zero-dependency Lean 4.35.0 packages (lean-pg23/ and
lean-ag23/, each pinning lean-toolchain, lakefile.toml, and lake-manifest.json), the stan-
dalone specification Spec.lean, and the independent replay scripts (verify_plane_indices.py,
plane_split_indices.txt, plane-templates.txt, plane_refinements.cpp, color13.hpp, and verify_
8

ag23.py). Upstream commits are also archived in [7, 8]. From either lean-pg23/ or lean-ag23/
with Lean 4.35.0 installed, running lake clean && lake build reproduces the full kernel build with
warnings treated as errors and prints #print axioms for all 17 public theorems of that package.
References
[1] N. Hindman, On a conjecture of Erdős, Faber, and Lovász about n-colorings, Canad. J. Math. 33 (1981),
no. 3, 563–570. doi:10.4153/CJM-1981-046-9.
[2] D. Y. Kang, T. Kelly, D. Kühn, A. Methuku, and D. Osthus, A proof of the Erdős–Faber–Lovász conjec-
ture, Ann. of Math. (2) 198 (2023), no. 2, 537–618. doi:10.4007/annals.2023.198.2.2.
[3] D. Romero and F. Alonso-Pecina, The Erdős–Faber–Lovász conjecture is true for n ≤ 12, Discrete Math.
Algorithms Appl. 6 (2014), no. 3, 1450039, doi:10.1142/S1793830914500396.
[4] D. Romero and A. Sánchez-Arroyo, Advances on the Erdős–Faber–Lovász conjecture, in Combinatorics,
Complexity, and Chance: A Tribute to Dominic Welsh, Oxford Lecture Ser. Math. Appl. 34, Oxford
Univ. Press, 2007, pp. 285–298. doi:10.1093/acprof:oso/9780198571278.003.0017.
[5] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, in Automated
Deduction – CADE 28, Lecture Notes in Comput. Sci. 12699, Springer, 2021, pp. 625–635.
[6] D. Garman, Edge-coloring linear hypergraphs on thirteen points: large lines and refinements of the
projective plane, BeaconLight Research preprint, 2026. Manuscript source.
[7] D. Garman, Zero-dependency Lean 4.35.0 formalization of exact chromatic indices for all 8,192 binary
refinements of PG(2, 3), idirectships/solved-conjectures, 2026. GitHub pull request #23.
[8] D. Garman, Zero-dependency Lean 4.35.0 formalization of exact chromatic indices for all 4,096 binary
refinements of AG(2, 3), idirectships/solved-conjectures, 2026. GitHub pull request #24.
Version History
• v1.0 (December 2026): Initial archival release with bundled zero-dependency Lean 4.35.0 packages
(lean-pg23, lean-ag23), complete 34/34 #print axioms transcripts, independent Python/C++ replay
scripts, and pinned commit 83fc8af8d93df772aee0929e43ec7c97ebaadecf.
9
