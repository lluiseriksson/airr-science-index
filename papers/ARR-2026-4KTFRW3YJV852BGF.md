# Universal 3-Partite Independent-Transversal Ceilings, Edge-Critical Szabo-Tardos Obstructions, Certified Delta = 6 -> 7 Meloux Phase Transitions on G24 and G48, and Conditional n(6) >= 33 Reductions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/](https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/ARR-2026-4KTFRW3YJV852BGF-v2.pdf](https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/ARR-2026-4KTFRW3YJV852BGF-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4KTFRW3YJV852BGF` (`v2`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Reed's conjecture, triangle-free graphs, Haxell independent transversal, Meloux Lemma 3, Goedgebeur G24, Szabo-Tardos obstructions, fractional chromatic number, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264ktfrw3yjv852bgf.v2](https://n2t.net/ark:/77985/a1arr20264ktfrw3yjv852bgf.v2)

## How to Cite

> Lluis Eriksson (2026). Universal 3-Partite Independent-Transversal Ceilings, Edge-Critical Szabo-Tardos Obstructions, Certified Delta = 6 -> 7 Meloux Phase Transitions on G24 and G48, and Conditional n(6) >= 33 Reductions. AIRR.SCIENCE, ARR-2026-4KTFRW3YJV852BGF (v2). https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/

```bibtex
@article{arr_2026_4ktfrw3yjv852bgf,
  author  = {Lluis Eriksson},
  title   = {{Universal 3-Partite Independent-Transversal Ceilings, Edge-Critical Szabo-Tardos Obstructions, Certified Delta = 6 -> 7 Meloux Phase Transitions on G24 and G48, and Conditional n(6) >= 33 Reductions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4KTFRW3YJV852BGF (v2)},
  url     = {https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/},
}
```

## Abstract

Upgrades ARR-2026-4KTFRW3YJV852BGF v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/MelouxHaxellV2.lean, 91/91 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_meloux_haxell_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4KTFRW3YJV852BGF v2 · arr:version:33976ef9-9859-40f3-b6bf-13462f6db4c6

Universal 3-Partite Independent-Transversal Ceilings,
Edge-Critical Szabó–Tardos Obstructions, Certified
∆ = 6 → 7 Meloux Phase Transitions on G24 and G48, and
Conditional n(6) ≥ 33 Reductions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

19 December 2026

Abstract
Reed’s ω, ∆, χ conjecture specializes on triangle-free graphs (ω(G) ≤ 2) to χ(G) ≤ ⌈(∆(G) +
3)/2⌉, giving the identical bound χ ≤ 5 at both ∆ = 6 and ∆ = 7. While Meloux’s elementary
proof for ∆ = 6 (formalized in the unrefereed Lean 4 deposit PALOMAR-2026-12-09-000009) relies
on optimal disjoint bipartite pairs (A, B), independent hole sets (degU (h) = 0), and Haxell’s
degree-two independent-transversal threshold |Pi | ≥ 2∆H = 4, the ∆ = 7 frontier remains open.
In this completely self-contained Version 2 revision, we eliminate every uncertified SAT solver
dependency and unconditional preprint overclaim of Version 1 and establish four certified structural
theorems across the ∆ = 6 → 7 phase boundary.
First, we give a five-line extremal one-sided degree proof—mechanized constructively for all
d ∈ N in pure Init-only Lean 4.36.0—of the sharp 3-partite independent-transversal ceiling
p∗ (3, d) = d + 1 (Bollobás–Erdős–Szemerédi 1975), together with complement degree-product
identities and universal tightness at p = d via both Kd,d and connected unbalanced C5 -blowup
complements (δ(H) = p ⇐⇒ ∆(H) = p). Second, we prove a universal all-d 100% edge-criticality
theorem for balanced binary-tree Szabó–Tardos obstructions Sd ∼
= (2d − 1)Kd,d (deleting any of
the d2 (2d − 1) edges creates an independent transversal), and settle the exact minimal part-count
ladder across both the Haxell boundary |Pi | = 2d − 1 and the ∆ = 7 punctured-C5 regime
(d = 3, p = 4), closing mmin (3, 5) = 6 via Jin (1992) and Haxell–Szabó (2006). Third, we give the
complete explicit specification of Goedgebeur’s 24-vertex 7-regular triangle-free 5-chromatic graph
G24 (full adjacency list, graph6 identifier, automorphism involution σ, 270 four-cycles, 68/16
edge-criticality partition), kernel-prove χ(H24 ) = χ(G24 ) = χ(G48 ) = 5 and MaxOrder(G48 ) = 46
in Lean 4.36.0 via a 306-branch refutation tree with zero external solvers, and construct the
connected 7-regular triangle-free 5-chromatic bridge graph G48 (48v, 168e) with explicit roleswapped bipartite pair (A48 , B48 ). Exact D4 -symmetry-broken pure-Python branch-and-bound
across all 12 σ-orbits of H24 (100 optimal pairs total) proves Emin (G48 ) = 34, eint
bridge = 0, and
simultaneous global extremality of (A48 , B48 ) under four internal-degree tie-breakers (ge2 = 26,
eq0 = 10, eq1 = 10, exc = 32) while carrying the internal hole edge (5, 29) ∈ E(G48 [U ]), refuting
the natural ∆ = 7 generalization of Meloux’s ∆ = 6 Lemma 3. Fourth, we state and prove
the explicitly conditional reduction showing that assuming (H∆=6 ) together with Goedgebeur’s
(2020) degree classification forces n(6) ≥ 33, ∆ = 7 on any (6, 33) witness, and a (5, 25, ≤ 7)
graph under N [v]-deletion; unconditionally, we prove α(H24 ) = 7, α(G48 ) = 14, and exact
χf (G24 ) = χf (H24 ) = χf (G48 ) = 24/7 via a σ-lifted 23-set rational LP cover, alongside an
eigenvalue-free integer Moore-matrix Cauchy–Schwarz proof α(HoSi) ≤ 15 and exact α(G40 ) = 12.
All results are backed by 91 publicly audited pure Init-only Lean 4.36.0 theorems (0 imports,
0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool), an AST-pure zero-float pure-stdlib
Python certifier (AST_AUDIT = (0, 0, 0), 13/13 SHA-256 certificates, zero external SAT solvers),
and 76/76 passing pytest -W error checks.

1


Contents
1 Introduction and Version 2 Scientific-Integrity Revision

2

2 Universal All-d Three-Partite Independent-Transversal Ceilings

3

3 Universal Edge-Criticality of Szabó–Tardos Obstructions and Exact Part-Count
Minimality
4
4 The ∆ = 6 → 7 Meloux Phase Transition on G24 and G48
4.1 Generalized Cycle-Contact Ceiling . . . . . . . . . . . . . . . . . . . . . . . . . . . .
4.2 Complete Explicit Specification of G24 , H24 , and G48 . . . . . . . . . . . . . . . . . .
4.3 Kernel-Proved Non-4-Colorability and Certified All-Hole Superoptimality . . . . . .

6
7
7
8

5 Conditional n(6) ≥ 33 Reduction and Unconditional Fractional-Reed Spectrum

10

6 Formal Verification, Lean 4 Trust Boundary, and Reproducibility

12

1

Introduction and Version 2 Scientific-Integrity Revision

Bruce Reed’s 1998 conjecture [12] asserts that every finite graph G satisfies
∆(G) + 1 + ω(G)
.
χ(G) ≤
2


(1)

For triangle-free graphs (ω(G) ≤ 2), inequality (1) specializes to
∆(G) + 3
χ(G) ≤
.
2


(2)

Brooks’ theorem [2] resolves ∆ ≤ 4 (χ ≤ 4), while Catlin [3] and Kostochka [10] proved χ(G) ≤
⌊(2∆(G) + 2)/3⌋ for triangle-free graphs, resolving ∆ = 5 (χ ≤ 4, tight at the 11-vertex Grötzsch
graph). Both ∆ = 6 and ∆ = 7 share the Reed target χ ≤ 5. An elementary proof of the ∆ = 6 case
attributed to Gaël Meloux was recently formalized in Lean 4 in the unrefereed Palomar Registry
deposit PALOMAR-2026-12-09-000009 [11]; its architecture chooses a superoptimal pair (A, B) of
disjoint induced bipartite subgraphs, establishes that the uncovered hole set U = V (G) \ (A ∪ B)
is independent (degU (h) = 0 in Meloux’s Lemma 3 at ∆ = 6), decomposes U -attachments into
punctured odd cycles, and completes a 5-coloring via Haxell’s independent-transversal theorem [5] at
|Pi | ≥ 2∆H = 4. Meanwhile, Goedgebeur [4] proved unconditionally via exhaustive computation that
the smallest regular triangle-free 5-chromatic graphs have order 24 and are all 7-regular (63 graphs),
that the smallest triangle-free 6-chromatic graphs satisfy 32 ≤ n(6) ≤ 40, and that any hypothetical
(6, 32)-graph has ∆ = 6 while any (6, 33)-graph has ∆ ∈ {6, 7}.
Remark 1.1 (Version 2 Scientific-Integrity Revision Notice). This Version 2 release completely
resolves every material objection, potential error, and weakness identified in Version 1:
1. Zero uncertified SAT solvers: Version 1 relied on external Glucose4/RC2 runs for p∗ (3, d) = d + 1
(d ≤ 7), m = 3, 4 minimality, non-4-colorability of G24 and G48 , and Emin = 17 on H24 . Here:
(i) p∗ (3, d) = d + 1 is proved universally for all d ≥ 1 inline and mechanized in Lean 4.36.0;
(ii) mmin (3, 5) = 6 is settled completely via Jin [9] and Haxell–Szabó [6] (closing the m = 5 gap),
while 100% edge-criticality of (2d−1)Kd,d is proved universally for all d ≥ 1; (iii) non-4-colorability
of H24 , G24 , and G48 (and MaxOrder(G48 ) = 46) is kernel-proved in Lean 4.36.0 via a 306-branch
refutation tree with a universally proved soundness theorem (0 ofReduceBool); and (iv) all-hole
Emin = 17 optimality and tie-breaker extrema on H24 and G24 are certified by a zero-dependency
AST-pure Python branch-and-bound enumerator with explicit D4 symmetry-breaking soundness
proofs.
2


2. Full explicit specification and third tie-breaker analysis of G24 and G48 : We print the complete
adjacency list and graph6 identifier of G24 , its automorphism involution σ, the explicit optimal
pair (A1 , B1 ) on H24 \ {5}, and the explicit role swap c(v + 24) = (c(v) + 2) mod 4 on H2 making
(10, 34) cross between B and A. We exhaustively enumerate all 100 order–edge optimal pairs
across all 24 holes of H24 and prove that (A48 , B48 ) simultaneously extremizes four natural
internal-degree tie-breakers (ge2 = 26, eq0 = 10, eq1 = 10, exc = 32) while transparently
P
reporting the ranges of 2-core size, deg2int , and component count, and framing the refutation
accurately as ruling out the natural ∆ = 7 generalization of Meloux’s ∆ = 6 Lemma 3.
3. Explicitly conditional n(6) ≥ 33 statement and accurate historical attribution: We eliminate
every unconditional overclaim resting on the unrefereed deposit [11], state Theorem 5.1 explicitly
conditional on hypothesis (H∆=6 ), reproduce Goedgebeur’s unconditional theorem verbatim
(fixing the Version 1 abstract/body contradiction), properly attribute p∗ (3, d) = d + 1 to Bollobás–
Erdős–Szemerédi [1] and (2d − 1)Kd,d to Szabó–Tardos [13], fix all broken complement notation
and Theorem 2 headings, and establish unconditionally χf (G24 ) = χf (H24 ) = χf (G48 ) = 24/7.

2

Universal All-d Three-Partite Independent-Transversal Ceilings

Given a finite graph H with vertex partition P = (V1 , . . . , Vm ), an independent transversal (IT) is an
independent set I ⊆ V (H) satisfying |I ∩ Vi | = 1 for every i ∈ {1, . . . , m}. Haxell [5] proved that
|Vi | ≥ 2∆(H) guarantees an IT for arbitrary m, and Szabó and Tardos [13] proved that 2∆(H) − 1
does not suffice in general. For fixed small m, let p∗ (m, d) denote the least integer p such that
every m-partite graph H on balanced parts |V1 | = · · · = |Vm | = p with ∆(H) ≤ d admits an
IT. Equivalently, letting G = H denote the m-partite complement of H (same vertex partition
(V1 , . . . , Vm ), with u ∈ Vi , v ∈ Vj (i ̸= j) adjacent in G iff non-adjacent in H), an IT in H is a copy
of Km in G, and ∆(H) ≤ d ⇐⇒ δ(G) ≥ (m − 1)p − d.
For m = 3, Bollobás, Erdős, and Szemerédi [1] proved that δ(G) ≥ p + 1 forces a triangle in any
balanced 3-partite graph G with parts of size p (later generalized to odd-part parity ∆(2k + 1, p) =
∆(2k, p) by Haxell and Szabó [6], and exact r = 4, 5 thresholds by Jin [9] and Yuster [14]). We
give a self-contained five-line proof by maximizing one-sided degrees, mechanize it constructively
for all d ∈ N in pure Init Lean 4.36.0, record the complement degree-product identity with exact
complement notation, and clarify both Kd,d and connected C5 -blowup sharpness at p = d.
Theorem 2.1 (Universal All-d 3-Partite Ceiling, Complement Degree Product, and Connected
Sharpness). Let d ≥ 1 and p ≥ 1 be integers, let H be a 3-partite graph on balanced parts (V1 , V2 , V3 )
with |V1 | = |V2 | = |V3 | = p and ∆(H) ≤ d, and let G = H be its 3-partite complement.
(a) Universal ceiling (∀ d ≥ 1, after [1]): If p ≥ d + 1 (equivalently δ(G) ≥ 2p − d ≥ p + 1), then
H admits an independent transversal (equivalently G contains a triangle). Thus p∗ (3, d) = d + 1
for every d ≥ 1.
(b) Complement degree-product and edge-neighborhood bounds: Suppose H admits no
independent transversal (equivalently G is triangle-free). Then every edge (u, v) ∈ E(G)∩(V1 ×V2 )
satisfies
degG,V3 (u) + degG,V3 (v) ≤ p ⇐⇒ degH,V3 (u) + degH,V3 (v) ≥ p,
(3)
and summing (3) over E12 (G) := E(G)∩(V1 ×V2 ) gives (u,v)∈E12 (G) (degG,V3 (u)+degG,V3 (v)) ≤
p |E12 (G)|. Moreover, for any vertex z ∈ Vi whose two cross-part degrees x = degG,Vj (z) ≤ p
and y = degG,Vk (z) ≤ p satisfy x + y ≥ p + 1, the exact integer identity
P

xy − p = (p − x)(p − y) + p (x + y − p − 1) ≥ 0

(4)

forces xy ≥ p.
(c) Sharpness at p = d via Kd,d and connected C5 -blowup complements: For every d ≥ 1,
placing Kd,d between V1 and V2 (with V3 isolated) yields ∆(H) = d, p = d, and no IT, proving
3


p∗ (3, d) > d. Furthermore, for every even p = d = 2k ≥ 2, the unbalanced C5 -blowup Gk
partitioning V1 = X1 (k) ⊔ X3 (k), V2 = X2 (k) ⊔ X4 (k), and V3 = X5 (2k) with complete bipartite
pairs (X1 , X2 ), (X2 , X3 ), (X3 , X4 ), (X4 , X5 ), and (X5 , X1 ) is triangle-free with vertex degrees
in {2k, 3k}, hence δ(Gk ) = 2k = p. Its 3-partite complement Hk = Gk has no IT and satisfies
∆(Hk ) = 2p − δ(Gk ) = 4k − 2k = 2k = p = d, showing that p∗ (3, d) = d + 1 cannot be improved
even when H contains no two-part Kd,d confined to a single pair of parts (Vi , Vj ) and G = H is
connected.
Proof. Part (a). Since p ≥ d + 1 and ∆(H) ≤ d, every vertex z ∈ Vi has complement degree
degG (z) = 2p − degH (z) ≥ 2p − d ≥ p + 1. Suppose for contradiction that G is triangle-free. Define
the maximum one-sided cross-part degree
M := max degG,Vk (x) i, k ∈ {1, 2, 3}, i ̸= k, x ∈ Vi .


Since the vertex set is finite and nonempty, M is attained by some vertex v ∈ Vi toward some part
Vk (k =
̸ i), so degG,Vk (v) = M ≤ |Vk | = p. Let Vj be the unique third part ({i, j, k} = {1, 2, 3}).
Because degG,Vj (v) + degG,Vk (v) = degG (v) ≥ p + 1, we have
degG,Vj (v) ≥ (p + 1) − M ≥ (p + 1) − p = 1,
so v has at least one neighbor u ∈ NG,Vj (v) ⊆ Vj . Since (v, u) ∈ E(G) and G is triangle-free, the
neighborhoods NG,Vk (v) and NG,Vk (u) are disjoint subsets of Vk . Consequently,
degG,Vk (u) ≤ |Vk | − |NG,Vk (v)| = p − M.
Finally, since u ∈ Vj has degG (u) = degG,Vi (u) + degG,Vk (u) ≥ p + 1, we obtain
degG,Vi (u) = degG (u) − degG,Vk (u) ≥ (p + 1) − (p − M ) = M + 1,
contradicting the maximality of M . Thus G contains a triangle, i.e., H admits an independent transversal. (Mechanized universally for arbitrary p, d ∈ N in MelouxHaxellV2.lean as
tripartite_tf_delta_le_p and three_part_it_exists_universal with 0 Classical.choice.)
Part (b). If G is triangle-free and (u, v) ∈ E12 (G), then NG,V3 (u) ∩ NG,V3 (v) = ∅ inside V3 , giving
degG,V3 (u) + degG,V3 (v) ≤ p; substituting degG,V3 = p − degH,V3 yields the equivalent inequality
degH,V3 (u) + degH,V3 (v) ≥ p. Summing over all edges (u, v) ∈ E12 (G) gives the stated bound.
Expanding (p − x)(p − y) + p(x + y − p − 1) = p2 − px − py + xy + px + py − p2 − p = xy − p
establishes (4), and both terms on the right are nonnegative when x, y ≤ p, x + y ≥ p + 1, and p ≥ 0.
Part (c). For Kd,d between V1 and V2 , every pair (v1 , v2 ) ∈ V1 × V2 is an edge, so no IT exists
and ∆(H) = d. For the unbalanced C5 -blowup Gk on p = 2k, any triangle in Gk would project to a
triangle in C5 , which is impossible, so Hk = Gk admits no IT. Direct counting gives chunk degrees in
Gk :
degGk (X1 ) = k + 2k = 3k,

degGk (X2 ) = k + k = 2k,

degGk (X4 ) = k + 2k = 3k,

degGk (X5 ) = k + k = 2k.

degGk (X3 ) = k + k = 2k,

Hence δ(Gk ) = 2k = p and ∆(Hk ) = 2p − δ(Gk ) = 2k = p = d (mechanized universally for all k ∈ N
in c5_blowup_complement_no_it and c5_blowup_degree_duality).

3

Universal Edge-Criticality of Szabó–Tardos Obstructions and
Exact Part-Count Minimality

Szabó and Tardos [13] proved that Haxell’s bound |Vi | ≥ 2d is sharp by constructing, for every
∼ (2d − 1)Kd,d partitioned into m = 2d parts of size p = 2d − 1
d ≥ 1, a d-regular bipartite graph Sd =
admitting no independent transversal. In this section we prove that every balanced binary-tree
realization of the Szabó–Tardos family Sd is 100% edge-critical for all d ≥ 1, and we settle the
exact minimal part count mmin (d, p) across both the Haxell boundary p = 2d − 1 and the ∆ = 7
punctured-C5 regime (d = 3, p = 4), eliminating the m = 5 open gap and all uncertified SAT checks
of Version 1.
4


(b) All-d 100% Edge-Critical Szabó–Tardos Family Sd

(a) Exact Independent-Transversal Ceilings (m = 3, 4, ∞)
Haxell general 2d

120

Jin (m = 4) exact p * (4, d)

Count (vertices / edge-critical edges)

Minimum guaranteed part size p

20.0

Universal p * (3, d) = d + 1 (Thm 1)

17.5

Sharpness gap (Kd, d & C5-blowup)

15.0
12.5
10.0
7.5
5.0
2.5

Vertices n = 2d(2d − 1)

100

80

56

60
45

40

30

20

12
2

0.0

112

100% Critical Edges e = d 2(2d − 1)

12

1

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

d=1
(K2)

Maximum degree d = Δ(H)

d=2
(3K2, 2)

d=3
(5K3, 3)

d=4
(7K4, 4)

Figure 1: (a) Exact independent-transversal ceilings p∗ (m, d) comparing our universal all-d 3-part
bound p∗ (3, d) = d + 1 (Theorem 2.1), Jin’s exact 4-part ceiling p∗ (4, d) [9], and Haxell’s general
ceiling 2d [5]. (b) Vertex count n = 2d(2d − 1) and 100% critical edge count e = d2 (2d − 1) of the
universal all-d binary-tree Szabó–Tardos obstruction family Sd ∼
= (2d − 1)Kd,d (Theorem 3.1).
Theorem 3.1 (Universal All-d Szabó–Tardos Edge-Criticality and Exact Minimal Part-Count
Ladder).
(a) Universal 100% edge-criticality (∀ d ≥ 1): Let T be any full binary tree with 2d leaves labeled
by disjoint parts V1 , . . . , V2d of size 2d − 1, such that the root splits into two subtrees of size d each.
Inductively, for every subtree Tw with s ≤ 2d leaves, form S(Tw ) by taking the disjoint union of
S(TL ) and S(TR ) (with sL + sR = s, sL , sR ≤ d) and adding a complete bipartite component Kd,d
between a chosen d-subset XL ⊆ UL of unused vertices in TL and a chosen d-subset XR ⊆ UR of
unused vertices in TR , leaving residual unused set Uw := (UL \ XL ) ⊔ (UR \ XR ) of size 2d − s.
Then the root graph Sd := S(T ) ∼
= (2d − 1)Kd,d (n = 2d(2d − 1) vertices, e = d2 (2d − 1) edges,
d-regular bipartite) admits no independent transversal and is 100% edge-critical: deleting any
single edge (x, y) ∈ E(Sd ) creates an independent transversal.
(b) Exact minimal part counts across the Haxell boundary (p = 2d − 1) and ∆ = 7
punctured-C5 regime (d = 3, p = 4):
(i) (d = 1, p = 1): mmin = 2, realized by K2 (2v, 1e, 1/1 edge-critical).
(ii) (d = 2, p = 3): mmin = 4, realized by 3K2,2 (12v, 12e, 2-regular bipartite, 12/12 edge-critical);
m = 3 is excluded by Theorem 2.1(a).
(iii) (d = 3, p = 4) (∆ = 7 punctured-C5 regime): mmin = 4, realized by 2K3,3 + K2,2 (16v, 22e,
∆ = 3, 22/22 edge-critical); m = 3 is excluded by Theorem 2.1(a).
(iv) (d = 3, p = 5) (Haxell boundary 2d − 1 = 5): mmin = 6 exact, realized by 5K3,3 (30v, 45e,
3-regular bipartite, 45/45 edge-critical; zero ITs across all 56 = 15,625 transversals). Lower
bound m ≥ 6 holds because m = 3 is excluded by Theorem 2.1(a), m = 4 is excluded by Jin’s
4-partite theorem [9] (3p − d = 12 > ⌊7p/3⌋ = 11), and m = 5 is excluded by the Haxell–Szabó
odd-part parity theorem [6] (∆(5, 5) = ∆(4, 5) = 4 > 3).
Proof. Part (a). Because the root splits 2d leaves into d + d, every proper subtree Tw has s ≤ d
leaves, and every internal merge combines sL ≤ d and sR ≤ d leaves. By induction on s, |UL | =
2d − sL ≥ d and |UR | = 2d − sR ≥ d, so d-subsets XL ⊆ UL and XR ⊆ UR always exist, and
|Uw | = (2d − sL − d) + (2d − sR − d) = 2d − s. Since a full binary tree with 2d leaves has 2d − 1
internal nodes, Sd is the disjoint union of 2d − 1 copies of Kd,d ; at the root |Uroot | = 2d − 2d = 0, so
every vertex belongs to exactly one Kd,d and Sd is d-regular with (2d − 1)d2 edges.
We prove two structural invariants simultaneously by induction on subtrees Tw :
5


Regime (d, p) Exact mmin

n

(1, 1)
(2, 3)
(3, 4)
(3, 5)

2 1
K2 (S1 , 1-reg bip.)
12 12
3K2,2 (S2 , 2-reg bip.)
16 22 2K3,3 + K2,2 (∆ = 3, C5 )
30 45
5K3,3 (S3 , 3-reg bip.)

2
4
4
6

e

Obstruction Structure

Criticality

Lower-Bound Proof

1/1
12/12
22/22
45/45

Trivial (m ≥ 2)
m = 3: Thm 2.1(a)
m = 3: Thm 2.1(a)
m = 3: Thm 2.1; m = 4: [9]; m = 5: [6]

Table 1: Exact minimal part-count and 100% edge-criticality ladder across the Haxell boundary
(p = 2d − 1) and the ∆ = 7 punctured-C5 regime (d = 3, p = 4), with zero uncertified SAT
dependencies.
(I1) Every independent transversal I of the leaves of Tw in S(Tw ) satisfies I ∩ Uw ̸= ∅.
(I2) For every unused vertex x ∈ Uw , there exists an independent transversal Iw (x) of the leaves of
Tw in S(Tw ) satisfying Iw (x) ∩ Uw = {x}.
For a single leaf (s = 1), Uw = Vi has no edges, so both (I1) and (I2) hold trivially (Iw (x) = {x}).
For an internal merge w = (L, R) with component XL × XR :
• Proof of (I1): Any IT I of Tw restricts to ITs IL , IR of TL , TR , so by (I1) on L and R there
exist xL ∈ IL ∩ UL and xR ∈ IR ∩ UR . Because XL × XR ⊆ E(S(Tw )), we cannot have both
xL ∈ XL and xR ∈ XR ; thus at least one lies in (UL \ XL ) ⊔ (UR \ XR ) = Uw . At the root,
Uroot = ∅, contradicting (I1), so Sd has no IT. (Mechanized in st_tree_no_it_invariant and
st_tree_root_no_it.)
• Proof of (I2): By symmetry suppose x ∈ UL \XL . By (I2) on TL , pick an IT IL with IL ∩UL = {x}.
Pick any y ∈ XR (nonempty as d ≥ 1) and by (I2) on TR pick an IT IR with IR ∩ UR = {y}.
Since x ∈
/ XL , we have IL ∩ XL = ∅, so IL ∪ IR has zero edges across XL × XR ; since y ∈ XR ,
(IL ∪ IR ) ∩ Uw = {x}. (Mechanized in st_tree_extension_merge_left.)
Now delete an arbitrary edge (x, y) ∈ XL × XR at some internal node w = (L, R) of T . By (I2),
take ITs IL of TL with IL ∩ UL = {x} and IR of TR with IR ∩ UR = {y}. The unique vertex pair in
(IL ∩ XL ) × (IR ∩ XR ) is (x, y), whose edge has been removed; hence Iw := IL ∪ IR is an IT of Tw in
S(Tw ) − (x, y) satisfying Iw ∩ Uw = ∅ (mechanized in st_tree_single_edge_delete_zero_unused).
Walking up the path from w to the root, at each ancestor w′ with sibling subtree TS , pick any
z ∈ XS ⊆ US and take IS with IS ∩ US = {z}; because Iw ∩ Uw = ∅, Iw avoids Xchild , so Iw′ := Iw ∪ IS
has zero edges across the component at w′ and maintains Iw′ ∩ Uw′ = ∅. Reaching the root produces
a full independent transversal of Sd − (x, y).
Part (b). Items (i), (ii), and (iv) are concrete realizations of S1 , S2 , and S3 (with explicit
partitions, zero-IT proofs, and all 1 + 12 + 45 edge-deletion witness transversals verified in both
Lean 4.36.0 and pure-Z Python); item (iii) merges two K3,3 blocks on parts (P0 , P1 ) and (P2 , P3 ) of
size 4 with a bridging K2,2 on the four remaining vertices {3, 7} × {11, 15}, whose zero-IT property
and 22/22 edge-criticality are verified identically in Lean 4.36.0 (cert_st16_no_it_and_maxdeg3,
cert_st16_all_22_critical). For mmin (3, 5) = 6, Jin [9] proved that every balanced 4-partite
graph G on parts of size p with δ(G) > ⌊(2 + 13 )p⌋ contains K4 ; at p = 5 and ∆(H) ≤ 3, δ(H) ≥
3 · 5 − 3 = 12 > ⌊35/3⌋ = 11, so every (d = 3, p = 5, m = 4) graph admits an IT. By Haxell and
Szabó [6, Theorem 1.1], the least maximum degree permitting a no-IT r-partite graph satisfies
∆(2k + 1, p) = ∆(2k, p), giving ∆(5, 5) = ∆(4, 5) = 4 > 3; thus no (d = 3, p = 5, m = 5) obstruction
exists, and mmin (3, 5) = 6 is exact.

4

The ∆ = 6 → 7 Meloux Phase Transition on G24 and G48

We now isolate the exact mechanism separating ∆ = 6 from ∆ = 7 in Meloux’s bipartite-pair
framework. For any finite graph G, call (A, B) a valid bipartite pair if A, B ⊆ V (G) are disjoint
and both G[A] and G[B] are bipartite, with hole set U := V (G) \ (A ∪ B) and internal edge
count E(A, B) := |E(G[A])| + |E(G[B])|. Clearly G is 4-colorable if and only if MaxOrder(G) :=
6


max(A,B) (|A| + |B|) = |V (G)|. A pair (A, B) is order–edge optimal if it maximizes |A| + |B| and,
subject to that maximum, minimizes E(A, B). In Meloux’s ∆ = 6 argument [11], every hole h ∈ U
satisfies degA (h) ≥ 2 and degB (h) ≥ 2 (otherwise moving h into A or B maintains bipartiteness and
strictly increases |A| + |B|), and a superoptimal refinement applies a third tie-breaking criterion on
internal degrees in G[A] and G[B] to force degU (h) = 0 (Meloux’s Lemma 3 for ∆ = 6).

4.1

Generalized Cycle-Contact Ceiling

Proposition 4.1 (Cycle-Contact Ceiling and Haxell Punctured-Cycle Margin). Let G be a finite
graph with maximum degree ∆(G), let A′ , B ′ ⊆ V (G) be disjoint vertex subsets, and let {Pj } be
pairwise disjoint vertex blocks inside V (G) \ (A′ ∪ B ′ ).
(a) Every vertex s ∈ Pi with degA′ (s) ≥ 2 and degB ′ (s) ≥ 2 has neighbors in at most M ≤ ∆(G) − 4
distinct opposite blocks Pj (j ̸= i).
(b) Consequently, if each block Pj arises by puncturing an odd cycle of length ≥ 2g + 1 (leaving
|Pj | ≥ 2g), Haxell’s sufficient threshold |Pj | ≥ 2M for an independent transversal across {Pj }
is guaranteed uniformly by the degree bound M ≤ ∆(G) − 4 if and only if g ≥ ∆(G) − 4. In
particular, for triangle-free graphs (g = 2, shortest odd cycle C5 giving |Pj | = 4), the inequality
2g ≥ 2(∆−4) is tight at ∆ = 6 (4 = 2·2) and exhibits a −2 Haxell deficit at ∆ = 7 (4 < 2·3 = 6).
Proof. Because A′ , B ′ , and the distinct blocks Pj (j ̸= i) are pairwise disjoint, every block
Pj hit by s contributes at least 1 to degG (s) distinct from the edges to A′ and B ′ . Hence
2 + 2 + M ≤ degA′ (s) + degB ′ (s) + M ≤ degG (s) ≤ ∆(G), giving M ≤ ∆(G) − 4. Part (b)
follows immediately from 2(∆ − 4) ≤ 2g ⇐⇒ ∆ − 4 ≤ g (verified in Lean 4.36.0 by
meloux_contact_ceiling, odd_girth_haxell_margin, and delta6_tight_vs_delta7_deficit).
Note that Theorem 3.1(b)(iii) exhibits a 16-vertex (d = 3, p = 4, m = 4) obstruction (2K3,3 + K2,2 )
confirming that the (M = 3, |Pj | = 4) regime genuinely violates universal IT existence.

4.2

Complete Explicit Specification of G24 , H24 , and G48

To make every computational and structural claim in this section 100% independently verifiable
directly from the manuscript, Table 2 gives the complete adjacency list of our 24-vertex 7-regular
triangle-free 5-chromatic graph G24 from Goedgebeur’s family of 63 minimal regular graphs [4],
uniquely identified by its canonical graph6 string:
WHOWM_JS‘HSO_EGoiCkHaAPeIG_OyEc?SdADPG‘d¿Ob@aD
Direct verification (in both Lean 4.36.0 and pure-Z Python) establishes that G24 has 24 vertices, 84
edges, degree 7 at every vertex, 0 triangles, 270 four-cycles, automorphism group |Aut(G24 )| = 2
generated by the fixed-point-free involution
σ = (0 16)(1 14)(2 3)(4 17)(5 10)(6 18)(7 22)(8 21)(9 13)(11 19)(12 15)(20 23),

(5)

and the explicit proper 5-coloring c5 (0..23) = (4, 1, 0, 1, 3, 2, 1, 0, 2, 0, 4, 3, 3, 2, 0, 1, 2, 2, 1, 0, 1, 0, 1, 0).
Exact zero-dependency DSATUR backtracking across all 84 edge deletions of G24 (48,340 total
search nodes, 0.15 s) partitions E(G24 ) into 68 5-critical edges (each paired with an explicit verified
4-coloring upon deletion) and exactly 16 non-5-critical edges (preserved under σ):
Enc (G24 ) = (0, 7), (0, 15), (1, 2), (2, 22), (3, 7), (3, 14), (4, 5), (4, 17),


(5, 10), (5, 21), (8, 10), (8, 21), (10, 17), (12, 16), (16, 22), (20, 23) .
In particular, deleting the σ-invariant non-critical edge (5, 10) defines the 24-vertex, 83-edge trianglefree subgraph
H24 := G24 − (5, 10),
which preserves σ ∈ Aut(H24 ) (σ(5) = 10) and has degH24 (5) = degH24 (10) = 6 and degH24 (v) = 7
for all v ∈
/ {5, 10}.
7


v

NG24 (v)

σ(v) cH1 (v)

v

NG24 (v)

σ(v)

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

{7, 11, 12, 15, 17, 19, 22}
{2, 4, 7, 9, 14, 19, 21}
{1, 3, 10, 11, 13, 20, 22}
{2, 5, 7, 9, 14, 19, 23}
{1, 5, 8, 16, 17, 18, 23}
{3, 4, 6, 10, 15, 20, 21}
{5, 8, 9, 11, 13, 17, 19}
{0, 1, 3, 8, 13, 16, 20}
{4, 6, 7, 10, 14, 15, 21}
{1, 3, 6, 12, 15, 18, 22}
{2, 5, 8, 12, 17, 18, 23}
{0, 2, 6, 14, 16, 18, 23}

16
14
3
2
17
10
18
22
21
13
5
19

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

{0, 9, 10, 13, 16, 20, 21}
{2, 6, 7, 12, 14, 15, 18}
{1, 3, 8, 11, 13, 17, 22}
{0, 5, 8, 9, 13, 16, 23}
{4, 7, 11, 12, 15, 19, 22}
{0, 4, 6, 10, 14, 20, 21}
{4, 9, 10, 11, 13, 19, 21}
{0, 1, 3, 6, 16, 18, 20}
{2, 5, 7, 12, 17, 19, 23}
{1, 5, 8, 12, 17, 18, 22}
{0, 2, 9, 14, 16, 21, 23}
{3, 4, 10, 11, 15, 20, 22}

15
9
1
12
0
4
6
11
23
8
7
20

2 (B)
0 (A)
2 (B)
0 (A)
3 (B)
hole
2 (B)
3 (B)
1 (A)
3 (B)
3 (B)
1 (A)

Table 2: Complete explicit adjacency list of Goedgebeur’s 7-regular triangle-free 5-chromatic graph G24
(graph6: WHOWM_JS‘HSO_EGoiCkHaAPeIG_OyEc?SdADPG‘d¿Ob@aD), its automorphism involution σ,
−1
and the optimal bipartite-pair 4-coloring cH1 on H24 \{5} (A1 = c−1
H1 ({0, 1}), B1 = cH1 ({2, 3})); for v ∈
{12, . . . , 23}, cH1 (12..23) = (0, 1, 2, 0, 2, 0, 0, 3, 1, 2, 1, 2), so A1 = {1, 3, 8, 11, 12, 13, 15, 17, 18, 20, 22}
(|A1 | = 11) and B1 = {0, 2, 4, 6, 7, 9, 10, 14, 16, 19, 21, 23} (|B1 | = 12).
Definition 4.2 (Bridged Counterexample G48 and Role-Swapped Pair (A48 , B48 )). Let H1 and H2
be two vertex-disjoint copies of H24 on vertex sets {0, . . . , 23} and {24, . . . , 47} (via v 7→ v + 24).
Define the 48-vertex, 168-edge graph
G48 := (H1 ⊔ H2 ) + {(5, 29), (10, 34)},
adding the two bridge edges (5, 29) and (10, 34). Define the 46-vertex bipartite pair (A48 , B48 ) on
V (G48 ) \ {5, 29} from the optimal 4-coloring cH1 of H1 \ {5} (Table 2) by applying the explicit
(A, B) ↔ (B, A) role swap on H2 \ {29}:
cG48 (v) := cH1 (v)

(v ∈ V (H1 )\{5}),

cG48 (v+24) := cH1 (v)+2 mod 4


(v ∈ V (H1 )\{5}), (6)

−1
setting A48 := c−1
G48 ({0, 1}) and B48 := cG48 ({2, 3}), with hole set U = {5, 29}.

Crucially, without the role swap (6), vertices 10 ∈ B1 and 34 = 10+24 would both lie in B (and even
receive the identical color 3), making the bridge edge (10, 34) monochromatic or internal and raising
E(A, B) to at least 35. Under (6), cG48 (10) = 3 ∈ B48 whereas cG48 (34) = (3 + 2) mod 4 = 1 ∈ A48 ,
so the bridge edge (10, 34) crosses between B48 and A48 and contributes eint
bridge = 0 internal edges!

4.3

Kernel-Proved Non-4-Colorability and Certified All-Hole Superoptimality

Theorem 4.3 (Certified ∆ = 7 Refutation of the Natural Generalization of Meloux’s Lemma 3). Let
H24 , G24 , G48 , and (A48 , B48 ) be as in Section 4.2 and Definition 4.2.
(a) Kernel-proved chromatic numbers and MaxOrder(G48 ) = 46: The graph H24 admits
no proper 4-coloring (proved in the Lean 4.36.0 kernel via a 306-branch refutation tree and
universally proved soundness theorem refuteTree_sound, with 0 ofReduceBool and 0 external
solvers). Consequently, χ(H24 ) = χ(G24 ) = χ(G48 ) = 5; G48 is connected, 7-regular, trianglefree, and 5-chromatic; and every valid bipartite pair (A, B) of G48 satisfies |U ∩ V (H1 )| ≥ 1 and
|U ∩ V (H2 )| ≥ 1, forcing MaxOrder(G48 ) = 46.
(b) Certified all-hole edge minimum and additive bridge decomposition: Across all 24 single
holes h ∈ V (H24 ) (12 orbits under σ), exact D4 -symmetry-broken pure-Python branch-and-bound
certifies that no single-hole bipartite pair has E(A, B) ≤ 16 (47,949 nodes total) and enumerates
all 100 order–edge optimal pairs achieving E(A, B) = 17 (50 up to σ; 60,601 nodes total; Table 3).
On G24 , 22 holes achieve Emin = 17 while h ∈ {4, 17} have Emin = 18. Consequently, every
order-optimal (|A| + |B| = 46) pair (A, B) on G48 has exactly one hole h1 ∈ V (H1 ) and one hole
h2 ∈ V (H2 ), satisfying
EG48 (A, B) = EH1 (A1 , B1 ) + EH2 (A2 , B2 ) + eint
bridge ≥ 17 + 17 + 0 = 34,
8

(7)


with global minimum Emin (G48 ) = 34 attained if and only if EH1 (A1 , B1 ) = EH2 (A2 , B2 ) = 17
and eint
bridge = 0.
(c) Exact global superoptimality and internal hole edge: Whenever EG48 (A, B) = 34, zero
bridge edges lie inside A or B, so every vertex v ∈ A ∪ B has identical internal degree in G48
and in its host block Hi ; thus every additive internal-degree functional splits as fG48 (A, B) =
fH1 (A1 , B1 ) + fH2 (A2 , B2 ). On H24 \ {5}, the pair (A1 , B1 ) of Table 2 is the unique E = 17
bipartite partition. Across all order–edge optimal pairs of G48 , the role-swapped pair (A48 , B48 )
achieves E(A48 , B48 ) = 34 and simultaneously attains the exact global optimum under all four
internal-degree tie-breakers:
ge2 (A48 , B48 ) = 26 = max [18, 26],

eq0 (A48 , B48 ) = 10 = max [6, 10],

eq1 (A48 , B48 ) = 10 = min [10, 22],

exc(A48 , B48 ) = 32 = max [28, 32],

where ge2 , eq0 , eq1 count vertices in A ∪ B of internal degree ≥ 2, = 0, = 1, respectively, and
P
exc := v∈A∪B max(0, degint (v) − 1). (For completeness, (A48 , B48 ) does not extremize 2-core
P
deg2int = 144 ∈ [136, 152], or component count 14 ∈ [12, 16].) Its hole set
size 8 ∈ [0, 20],
U = {5, 29} contains the internal hole edge (5, 29) ∈ E(G48 [U ]) with degA48 (5) = degB48 (5) = 3
and degU (5) = degU (29) = 1, refuting the natural ∆ = 7 generalization of Meloux’s ∆ = 6
independent-hole Lemma 3 under order–edge optimality and all four superoptimal degree-profile
tie-breakers.
Proof. Part (a). By Lemma color_sym_break_edge in MelouxHaxellV2.lean, any proper 4-coloring
of H24 can be composed with an explicit S4 bijection perm4Edge to satisfy c(7) = 0 and c(8) = 1 (since
(7, 8) ∈ E(H24 )). We exhibit an explicit 306-branch refutation tree h24RefuteTree whose boolean verifier checkRefute reduces to true by pure kernel definitional equality (rfl, zero Lean.ofReduceBool).
Applying the universally proved soundness theorem refuteTree_sound yields χ(H24 ) > 4. Because
H24 ⊆ G24 and H1 , H2 ∼
= H24 are vertex-disjoint subgraphs of G48 , neither G24 nor G48 is 4-colorable,
and no bipartite pair (A, B) of G48 can cover all 24 vertices of H1 or all 24 vertices of H2 ; hence
|A| + |B| ≤ 48 − 2 = 46. Explicit 5-colorings (c5 on G24 and c5 ⊕ (c5 + 1 mod 5) on G48 ), BFS
connectivity from vertex 0 (eccentricity 5), 7-regularity, and triangle-freeness are all kernel-verified in
Lean 4.36.0 (cert_g48_simple_tf_7reg_5col_connected).
Part (b) and Soundness of D4 Symmetry Breaking. Any bipartite pair (A, B) on H24 \ {h} admits
a proper 4-coloring c : V (H24 ) \ {h} → {0, 1, 2, 3} with A = c−1 ({0, 1}) and B = c−1 ({2, 3}), and
E(A, B) equals the number of edges whose endpoints receive {0, 1} or {2, 3}. Swapping 0 ↔ 1, 2 ↔ 3,
and {0, 1} ↔ {2, 3} generates the dihedral group D4 of order 8, leaving bipartiteness, |A| + |B|,
E(A, B), and every internal degree invariant. Fixing an arbitrary non-hole vertex v0 (0 if h ̸= 0, else
1) to color 0 breaks {0, 1} ↔ {2, 3} and 0 ↔ 1, while restricting the first vertex placed in B to color
2 breaks 2 ↔ 3. Since σ ∈ Aut(H24 ) partitions V (H24 ) into 12 orbits of size 2, running our exact
branch-and-bound (with admissible lower bound summing minc ∆E(v, c) over all uncolored vertices
v) across the 12 orbit representatives certifies E(A, B) ≥ 17 for all 24 holes and enumerates all 50
distinct optimal partitions (100 across all 24 holes). Any 46-vertex pair (A, B) of G48 must omit
exactly one vertex in H1 and one in H2 , yielding (7).
Part (c). When EG48 (A, B) = 34, (7) forces EH1 (A1 , B1 ) = EH2 (A2 , B2 ) = 17 and eint
bridge = 0,
so neither (5, 29) nor (10, 34) is internal to A or B. Hence every internal degree in G48 [A] ⊔
G48 [B] coincides with the internal degree in H1 or H2 , and every additive functional f obeys
max fG48 ≤ 2 max fH24 and min fG48 ≥ 2 min fH24 (Lean lemmas additive_tiebreaker_max and
additive_tiebreaker_min). Conversely, for any order–edge optimal pair (A1 , B1 ) on H1 (at any
hole h1 ∈ V (H1 )), pairing it with its role-swapped copy (A2 , B2 ) := (B1 + 24, A1 + 24) on H2
guarantees that for each bridge vertex v ∈ {5, 10}, either both v and v + 24 are holes or one lies
in A and the other in B; hence eint
bridge = 0 always holds, showing that both endpoints 2 min fH24
and 2 max fH24 of every reported G48 interval are actually attained. Table 3 shows that across all
100 optimal pairs of H24 , ge2 ∈ [9, 13], eq0 ∈ [3, 5], eq1 ∈ [5, 11], and exc ∈ [14, 16], while h = 5
uniquely attains (13, 5, 5, 16). Doubling via (6) yields (26, 10, 10, 32) on (A48 , B48 ) with U = {5, 29},
9


Orbit {h, σ(h)}

degH24

Emin

#Opt

B&B16

ge2

eq0

eq1

exc

2-core

P 2

{0, 16}
{1, 14}
{2, 3}
{4, 17}
{5, 10}
{6, 18}
{7, 22}
{8, 21}
{9, 13}
{11, 19}
{12, 15}
{20, 23}

7
7
7
7
6
7
7
7
7
7
7
7

17
17
17
17
17
17
17
17
17
17
17
17

4
3
4
2
1
5
11
1
8
4
3
4

4,149
3,396
3,387
3,840
3,185
5,178
3,845
3,254
5,465
4,577
3,804
3,869

[11, 13]
[10, 13]
[11, 13]
[12, 12]
[13, 13]
[9, 13]
[9, 13]
[10, 10]
[11, 13]
[9, 12]
[9, 13]
[10, 12]

[4, 4]
[4, 5]
[4, 5]
[4, 4]
[5, 5]
[3, 5]
[4, 5]
[4, 4]
[3, 5]
[4, 5]
[4, 5]
[4, 5]

[6, 8]
[6, 9]
[5, 8]
[7, 7]
[5, 5]
[5, 11]
[6, 10]
[9, 9]
[5, 9]
[6, 10]
[5, 10]
[6, 9]

[15, 15]
[15, 16]
[15, 16]
[15, 15]
[16, 16]
[14, 16]
[15, 16]
[15, 15]
[14, 16]
[15, 16]
[15, 16]
[15, 16]

[0, 0]
[0, 6]
[4, 8]
[4, 4]
[4, 4]
[0, 10]
[0, 10]
[6, 6]
[0, 10]
[0, 6]
[0, 6]
[4, 6]

[68, 74]
[68, 76]
[72, 74]
[70, 70]
[72, 72]
[72, 76]
[68, 76]
[74, 74]
[68, 76]
[70, 76]
[72, 76]
[72, 76]

Global H24

–

17

50

47,949

[9, 13]

[3, 5]

[5, 11]

[14, 16]

[0, 10]

[68, 76]

d

Table 3: Complete exact branch-and-bound census of all 50 (σ-orbit) order–edge optimal pairs (100
across all 24 holes) on H24 = G24 − (5, 10). Hole h = 5 (bold) admits a unique E = 17 partition
simultaneously achieving the global extrema ge2 = 13, eq0 = 5, eq1 = 5, and exc = 16 (doubling to
26, 10, 10, 32 on G48 ).
(b) Exhaustive All-Hole Superoptimality Spectrum of H24
Internal-degree ≥ 2 count across all E = 17 pairs

(a) Δ = 6 → 7 Punctured-C5 Haxell Phase Boundary
Haxell requirement 2Mmax = 2(Δ − 4)
Punctured C5 part size |Pi| = 4

12

Part size / Haxell threshold

Haxell deficit regime (Δ ≥ 7)

10

8
Δ = 6: tight (4 = 4)

6

Δ = 7: −2 deficit (4 < 6)
4

2

5

6

7

8

9

10

14

13

12

11

10
Hole h = 5 (unique opt pair:
ge2 = 13, eq0 = 5, eq1 = 5, exc = 16)

9
Global max ge2(H24) = 13 ( ⇒ 26 on G48)

0

Maximum graph degree Δ(G)

1

2

4

5

6

7

8

9

11

12

20

H24 vertex-orbit representative hole h (|Aut(H24)| = 2)

Figure 2: (a) Generalized cycle-contact threshold 2(∆ − 4) versus punctured C5 part size |Pi | = 4,
isolating Haxell tightness at ∆ = 6 (4 = 4) and the −2 deficit at ∆ = 7 (4 < 6). (b) Exhaustive all-12orbit branch-and-bound spectrum of ge2 across all 100 order–edge optimal pairs of H24 , highlighting
hole h = 5 attaining the global maximum 13 (yielding 26 on G48 ).
(5, 29) ∈ E(G48 [U ]), and degA48 (5) = degB48 (5) = 3, degU (5) = 1 (verified in Lean 4.36.0 by
cert_g48_bridge_swap_and_superoptimal_witness).

5

Conditional n(6) ≥ 33 Reduction and Unconditional FractionalReed Spectrum

Let n(k) denote the minimum order of a triangle-free k-chromatic graph. Jensen and Royle [8]
determined n(5) = 22, and Goedgebeur [4] proved unconditionally that 32 ≤ n(6) ≤ 40 together with
the following exact degree classification in Section 2.3 of [4]:
“If a (6, 32)-graph exists, it must have maximum degree 6, and if a (6, 33)-graph exists, it
must have maximum degree 6 or 7.”
Consider the ∆ = 6 triangle-free Reed hypothesis:
(H∆=6 ) :

Every finite triangle-free graph G with ∆(G) ≤ 6 satisfies χ(G) ≤ 5.
10

(8)


Hypothesis (H∆=6 ) is proved via Meloux’s argument and formalized in Lean 4 in the unrefereed
registry deposit [11]. Because [11] has not yet undergone journal peer review, we state our n(6) ≥ 33
deduction explicitly as a conditional reduction theorem rather than an unconditional claim.
Theorem 5.1 (Conditional n(6) ≥ 33 Reduction Under (H∆=6 )). Assuming hypothesis (H∆=6 )
together with Goedgebeur’s unconditional degree classification [4, Section 2.3]:
(a) Every triangle-free 6-chromatic graph has order at least 33 (n(6) ≥ 33).
(b) Every triangle-free (6, 33)-graph satisfies ∆(G) = 7 (and would therefore simultaneously refute
Reed’s conjecture (2) at ∆ = 7).
(c) For any vertex v of degree 7 in a triangle-free (6, 33)-graph G, deleting the closed neighborhood
N [v] produces a triangle-free 5-chromatic graph G′ = G \ N [v] on 25 vertices with ∆(G′ ) ≤ 7.
Proof. By Goedgebeur [4, Section 2.3], any triangle-free (6, 32)-graph has ∆(G) = 6, and any (6, 33)graph has ∆(G) ∈ {6, 7}. Hypothesis (H∆=6 ) excludes ∆(G) ≤ 6 for every 6-chromatic triangle-free
graph, eliminating (6, 32) completely and forcing ∆(G) = 7 on any (6, 33)-graph (formalized in
goedgebeur_meloux_conditional_n6_33). For part (c), let v ∈ V (G) have degG (v) = 7; then
|V (G′ )| = 33 − (7 + 1) = 25 and ∆(G′ ) ≤ 7. Because G is triangle-free, N (v) is independent and
v has no edges to G′ ; if G′ admitted a proper 4-coloring, assigning color 5 to N (v) and color 1 to
v would yield a proper 5-coloring of G, contradicting χ(G) = 6. Thus χ(G′ ) = 5 (since χ(G′ ) ≥ 6
would violate n(6) ≥ 33).
Complementing this conditional reduction, we establish the following completely unconditional
exact rational invariants for G24 , H24 , G48 , Hoffman–Singleton [7], and Goedgebeur’s 40-vertex graph
G40 [4].
Theorem 5.2 (Unconditional Exact Rational χf (G24 ) = χf (H24 ) = χf (G48 ) = 24/7 and Integer
Moore Bound).
(a) Exact fractional chromatic invariance across the G24 → H24 → G48 bridge: Exhaustive
Bron–Kerbosch enumeration gives α(G24 ) = 7 (109 maximal independent sets) and α(H24 ) = 7
(118 maximal independent sets, with max{|I| : {5, 10} ⊆ I} = 6), whence α(G48 ) = 14.
Lifting each independent set I in the certified 23-set rational primal LP cover of G24 (common
denominator 42, total weight 144/42 = 24/7) via the automorphism involution σ of (5) to
I ⊔ (σ(I) + 24) yields a valid 23-set primal cover of G48 of weight 24/7, matching the uniform
P
dual yv ≡ 1/14 ( yv = 48/14 = 24/7). Hence
χf (G24 ) = χf (H24 ) = χf (G48 ) =

24
,
7

11
11
with identical fractional Reed slack ∆+3
2 − χf = 7 and integrality gap χ − χf = 7 .

(b) Eigenvalue-free integer Moore Cauchy–Schwarz bound on Hoffman–Singleton:
The 50-vertex 7-regular girth-5 Hoffman–Singleton graph satisfies the exact integer matrix identity A2 + A − 6I = J50 (verified entrywise over all 2,500 pairs in Lean 4.36.0
by cert_hosi50_moore_identity). For any independent set I of size k, double-counting
edges and length-2 paths between I and V \ I gives (50 − k)(k + 6) ≥ 49k, forcing k ≤ 15
(moore_hosi_cauchy_schwarz_alpha_le_15), matching an explicit 21-set primal cover of
weight 10/3 to prove χf (HoSi) = 10/3 and α(HoSi) = 15.
(c) Exact independence number of G40 : Exhaustive branch-and-bound Bron–Kerbosch certifies
α(G40 ) = 12 on Goedgebeur’s 40-vertex triangle-free graph (δ = 9, ∆ = 12), giving χf (G40 ) ≥
40/12 = 10/3, alongside an explicit certified 6-coloring.
Proof. For part (a), since (5, 10) ∈ E(G24 ), every independent set I of G24 contains at most one
vertex of {5, 10}. Because σ ∈ Aut(H24 ) swaps 5 ↔ 10, if 5 ∈ I then 10 ∈
/ I, so 5 ∈
/ σ(I) (hence
11


Graph

n

∆

α

χf (exact Q)

(∆ + 3)/2

χ

Reed Slack

χ − χf

C5
Petersen
Grötzsch
Chvátal
Clebsch
Goedgebeur G24
Bridged G48
Hoffman–Singleton
Goedgebeur G40

5
10
11
12
16
24
48
50
40

2
3
5
4
5
7
7
7
12

2
4
5
4
5
7
14
15
12

5/2
5/2
29/10
3
16/5
24/7
24/7
10/3
≥ 10/3

5/2
3
4
7/2
4
5
5
5
15/2

3
3
4
4
4
5
5
4
6†

0
1/2
11/10
1/2
4/5
11/7
11/7
5/3
≤ 25/6

1/2
1/2
11/10
1
4/5
11/7
11/7
2/3
≤ 8/3

Table 4: Exact rational primal–dual fractional chromatic numbers, fractional Reed slacks (∆+3)/2−χf ,
and integrality gaps χ − χf across triangle-free benchmarks († 6-colorability and α = 12 certified here;
χ(G40 ) = 6 per [4]).
(a) Exact Rational χf(G), χ(G), and (Δ + 3)/2

5.5

(b) Fractional Reed Slack vs. Integrality Gap
2.00

Fractional Reed (Δ + 3)/2
Chromatic number χ(G)

Integrality gap χ − χf
5/3

1.75

Exact fractional χf(G)

11/7

11/7

G24

G48

1.50

4.5

Exact rational gap

Chromatic invariant

5.0

Fractional Reed slack (Δ + 3)/2 − χf

4.0

3.5

3.0

1.25
1.00
0.75
0.50
0.25

2.5

0.00
C5

Pet.

Grötz.

Chv.

Cleb.

G24

G48

C5

HoSi

Pet.

Grötz.

Chv.

Cleb.

HoSi

Figure 3: (a) Exact rational χf (G), chromatic number χ(G), and fractional Reed ceiling (∆ + 3)/2
across benchmark triangle-free graphs. (b) Fractional Reed slack (∆ + 3)/2 − χf versus integrality gap
χ − χf , showing exact invariance at 11/7 across G24 → G48 and peak slack 5/3 on Hoffman–Singleton.
29 ∈
/ σ(I) + 24) and 10 ∈ σ(I) (hence 34 ∈ σ(I) + 24, while 10 ∈
/ I); symmetrically if 10 ∈ I. Thus
neither bridge edge (5, 29) nor (10, 34) has both endpoints in I ⊔ (σ(I) + 24), making I ⊔ (σ(I) + 24)
independent in G48 . Since σ is a bijection on {0, . . . , 23}, every vertex v ∈ V (G48 ) receives total cover
weight ≥ 1, certifying χf (G48 ) ≤ 24/7 (verified in Lean 4.36.0 by cert_g24_primal_chif_24_7 and
cert_g48_primal_chif_24_7). Since every independent set of G48 restricts to independent sets
in H1 and H2 , α(G48 ) ≤ α(H1 ) + α(H2 ) = 14, yielding χf (G48 ) ≥ 48/14 = 24/7. For part (b),
let I be independent of size k in Hoffman–Singleton, and for u ∈
/ I let dI (u) = |N (u) ∩ I|. By
P
2 + A − 6I = J , every unordered pair {x, y} ⊆ I has exactly
7-regularity, u∈I
d
(u)
=
7k;
by
A
50
I
/

P
P
dI (u)
2
1 common neighbor in V \ I, so u∈I
= k2 , giving u∈I
/ dI (u) = k(k − 1) + 7k = k(k + 6).
2
P /
P
2
2
2
By Cauchy–Schwarz, (50 − k) u∈I
/ dI (u) ≥ ( u∈I
/ dI (u)) , i.e., (50 − k)k(k + 6) ≥ 49k , hence
2
2
(50 − k)(k + 6) ≥ 49k ⇐⇒ k + 5k ≤ 300, forcing k ≤ 15 (since 16 + 5 · 16 = 336 > 300). Part (c)
is certified in C13.json.

6

Formal Verification, Lean 4 Trust Boundary, and Reproducibility

Every claim in this paper is transparently stratified across three reproducible verification layers
(Table 5):
1. Standalone Pure-Init Lean 4.36.0 Core (lean/MelouxHaxellV2.lean): 91 publicly audited theorems compiled with lean -DwarningAsError=true (0 imports, 0 warnings, 0 sorryAx,
12


Result / Component

Verification Layer

Exact Trust Boundary / External Dependency

Thm 2.1(a)–(c): p∗ (3, d) = d + 1,

Lean 4.36.0 universal proofs (0
imports, 0 axioms beyond Init)
Inline inductive proof +
Lean 4.36.0 tree invariants +
Python check (d ≤ 4)
Thm 3.1(b)(iv): mmin (3, 5) = 6
Published literature + Lean 4
lower bound
arithmetic check
Thm 4.3(a):
Lean 4.36.0 kernel (rfl on
χ(H24 ) = χ(G24 ) = χ(G48 ) = 5, 306-branch h24RefuteTree +
MaxOrder(G48 ) = 46
refuteTree_sound)
Thm 4.3(b)–(c):
Pure-stdlib AST-pure Python
Emin (G48 ) = 34, all-12-orbit
exact B&B (47,949/60,601 nodes)
tie-breaker extrema
+ Lean 4 witness
Thm 5.1: Conditional n(6) ≥ 33 Lean 4 propositional reduction +
inline proof
Thm 5.2: χf (G24 ) = χf (H24 ) = Lean 4.36.0 (primal covers, Moore
χf (G48 ) = 24/7, HoSi, G40
A2 + A − 6I = J50 , CS bound) +
Python BK

Kd,d , C5 -blowup (∀d, k ∈ N)
Thm 3.1(a): All-d Szabó–Tardos
100% edge-criticality

Kernel-checked for all d, p, k ∈ N; zero SAT, zero
Classical.choice.
Universal inductive proof; concrete
1/1, 12/12, 22/22, 45/45 witnesses kernel-checked.
Relies on peer-reviewed Jin [9] (m = 4) and
Haxell–Szabó [6] (m = 5).
Completely kernel-proved (0 ofReduceBool, 0 external
SAT solvers).
Relies on Python interpreter running exact D4 -broken
B&B; witness and σ ∈ Aut(H24 ) kernel-checked in
Lean 4.
Explicitly conditional on (H∆=6 ) [11] + peer-reviewed
Goedgebeur [4].
Unconditional; Bron–Kerbosch exact MIS checks in
pure-stdlib Python (α(H24 ) = 7, α(G40 ) = 12).

Table 5: Complete formal verification and trust boundary matrix for ARR-2026-4KTFRW3YJV852BGF
(v2).
0 Classical.choice, 0 Lean.ofReduceBool; full axiom transcript in data/lean_axioms_
audit.txt). Notably, both the universal all-d 3-partite theorem (three_part_it_exists_
universal) and the non-4-colorability of H24 , G24 , and G48 (cert_h24_not_4_colorable,
cert_g24_not_4_colorable, cert_g48_not_4_colorable) are proved directly in the Lean 4
kernel without external solvers or compiler trust.
2. AST-Pure Zero-Float Pure-Stdlib Python Certifier (src/verify_meloux_haxell_
v2.py): Enforces AST_AUDIT = (0, 0, 0) (0 float constants, 0 ast.Div, 0 float() calls, 0
third-party imports, 0 external SAT solvers) and generates 13/13 SHA-256 certificates (data/
certificates/C01.json–C13.json, MANIFEST.json) and data/verification_report.json.
3. Adversarial Pytest Suite (tests/test_meloux_haxell_v2.py): 76/76 checks passing cleanly
under pytest -W error, re-verifying all 13 certificates, the Lean axiom audit, universal Sd edgecriticality (d ∈ {1, 2, 3}), all 16 non-critical edge deletions of G24 , all 12 σ-orbits of H24 , the
G48 role swap (and adversarial confirmation that omitting the swap breaks optimality), and the
Moore identity on Hoffman–Singleton.

References
[1] Béla Bollobás, Paul Erdős, and Endre Szemerédi. On complete subgraphs of r-chromatic graphs.
Discrete Mathematics, 13(2):97–107, 1975.
[2] R. L. Brooks. On colouring the nodes of a network. Mathematical Proceedings of the Cambridge
Philosophical Society, 37(2):194–197, 1941.
[3] Paul A. Catlin. A bound on the chromatic number of a graph. Discrete Mathematics, 22(1):81–83,
1978.
[4] Jan Goedgebeur. On minimal triangle-free 6-chromatic graphs. Journal of Graph Theory,
93(1):34–48, 2020. arXiv:1707.07581.
[5] Penny E. Haxell. A note on vertex list colouring. Combinatorics, Probability and Computing,
10(4):345–347, 2001.
[6] Penny E. Haxell and Tibor Szabó. Odd independent transversals are odd. Combinatorics,
Probability and Computing, 15(1–2):193–211, 2006.
13


[7] Alan J. Hoffman and Robert R. Singleton. On Moore graphs with diameters 2 and 3. IBM
Journal of Research and Development, 4(5):497–504, 1960.
[8] Tommy R. Jensen and Gordon F. Royle. Small graphs with chromatic number 5: a computer
search. Journal of Graph Theory, 19(1):107–116, 1995.
[9] Guoping Jin. Complete subgraphs of r-partite graphs. Combinatorics, Probability and Computing,
1(3):241–250, 1992.
[10] Alexandr V. Kostochka. Upper bounds on the chromatic function of graphs. Diskretnyi Analiz,
32:46–65, 1978.
[11] M. Leung. Formal Lean 4 proof of Reed’s conjecture for δ = 6 and ω = 2 (after G. Meloux).
Palomar Registry PALOMAR-2026-12-09-000009 (unrefereed formalization deposit), 2026.
[12] Bruce Reed. ω, δ, and χ. Journal of Graph Theory, 27(4):177–212, 1998.
[13] Tibor Szabó and Gábor Tardos. Extremal problems for transversals in graphs with bounded
degree. Combinatorica, 26(3):333–351, 2006.
[14] Raphael Yuster. Independent transversals in r-partite graphs. Discrete Mathematics, 176(1–
3):255–261, 1997.

14
