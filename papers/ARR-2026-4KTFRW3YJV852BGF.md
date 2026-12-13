# Exact Delta = 6 -> 7 Meloux-Haxell Phase Transitions, Sharp 3-Partite Independent-Transversal Ceilings, Minimal Szabo-Tardos Obstructions, and Strengthened Reed Bounds for Triangle-Free Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/](https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/ARR-2026-4KTFRW3YJV852BGF-v1.pdf](https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/ARR-2026-4KTFRW3YJV852BGF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4KTFRW3YJV852BGF` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Graph Theory
- **Keywords:** Reed's conjecture, triangle-free graphs, Haxell independent transversal, Meloux Lemma 3, Goedgebeur G24, Szabo-Tardos obstructions, fractional chromatic number, Lean 4
- **AIRR-RATING-1.4 Screening:** 3.20/10 (3★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264ktfrw3yjv852bgf.v1](https://n2t.net/ark:/77985/a1arr20264ktfrw3yjv852bgf.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Delta = 6 -> 7 Meloux-Haxell Phase Transitions, Sharp 3-Partite Independent-Transversal Ceilings, Minimal Szabo-Tardos Obstructions, and Strengthened Reed Bounds for Triangle-Free Graphs. AIRR.SCIENCE, ARR-2026-4KTFRW3YJV852BGF (v1). https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/

```bibtex
@article{arr_2026_4ktfrw3yjv852bgf,
  author  = {Lluis Eriksson},
  title   = {{Exact Delta = 6 -> 7 Meloux-Haxell Phase Transitions, Sharp 3-Partite Independent-Transversal Ceilings, Minimal Szabo-Tardos Obstructions, and Strengthened Reed Bounds for Triangle-Free Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4KTFRW3YJV852BGF (v1)},
  url     = {https://airr.science/papers/ARR-2026-4KTFRW3YJV852BGF/},
}
```

## Abstract

Reed's omega, Delta, chi conjecture specializes on triangle-free graphs (omega(G) = 2) to chi(G) <= ceil((Delta(G)+3)/2), giving chi <= 5 at both Delta = 6 and Delta = 7. Building on Meloux's Lean-formalized Delta = 6 theorem (PALOMAR-2026-12-09-000009), Goedgebeur's G_24/G_40 hierarchy (arXiv:1707.07581), and Lovasz-theta sandwich bounds (ARR-2026-4JBKA025H7830A0G), we establish: (1) p*(3,d) = d + 1 for 1 <= d <= 7 via complement degree-product identities, Glucose4 SAT, and unbalanced C_5-blowups hitting delta = p; (2) minimal edge-critical Szabo-Tardos witnesses 3K_{2,2} (12v, 12/12 critical), 2K_{3,3}+K_{2,2} (16v, 22/22 critical for punctured C_5 at Delta = 7), and 5K_{3,3} (30v, 45/45 critical, m <= 6, m = 4 UNSAT); (3) generalized contact ceiling M <= Delta - 4 and connected 7-regular 5-chromatic G_48 (MaxOrder = 46, global min E(A)+E(B) = 34 via all-24-hole RC2 sweeps, U = {5,29} with deg_U = 1) refuting the universal order-edge Meloux Lemma 3 invariant at Delta = 7; and (4) unconditional elimination of (6,32) graphs (n(6) >= 33, Delta(G) = 7 on (6,33), leaving (5,25,<=7) under N[v]-deletion), plus eigenvalue-free integer Moore-matrix Cauchy-Schwarz alpha(HoSi) <= 15 and exact alpha(G_40) = 12. Verified by 29 Init-only Lean 4.36.0 declarations, 16 AST-pure zero-float SHA-256 certificates, and 68 pytest SAT/MaxSAT checks.

## Full Text

Exact ∆ = 6 → 7 Meloux–Haxell Phase Transitions, Sharp
3-Partite Independent-Transversal Ceilings, and
Strengthened Reed Bounds for Triangle-Free Graphs
Lluis Eriksson
Independent Formal Mathematics Lab, MSI Node (OVH Limburgo Compute Cluster)
Repository: https://github.com/lluiseriksson/reed-triangle-free-haxell-barriers

December 9, 2026

Abstract
Reed’s ω, ∆, χ conjecture specializes on triangle-free graphs (ω(G) = 2) to χ(G) ≤ ⌈(∆(G)+3)/2⌉,
giving χ ≤ 5 at both ∆ = 6 and ∆ = 7. Recent formal work (PALOMAR-2026-12-09-000009) verified
Meloux’s elementary proof for ∆ = 6 via superoptimal bipartite pairs (A, B), punctured odd-cycle
forests, and Haxell’s degree-two independent transversal threshold |Pi | ≥ 2∆H = 4. Here we
establish four sharp structural and quantitative results governing the ∆ = 6 → 7 phase boundary,
three-part independent transversals, and Goedgebeur’s minimal triangle-free hierarchy. First, we
prove algebraic complement degree-product identities and certify exact SAT boundaries showing that
every 3-partite graph of maximum degree d ≤ 7 with parts of size p ≥ d + 1 admits an independent
transversal (p∗ (3, d) = d + 1), tightly saturated by unbalanced C5 -blowups with δ = p. Second, via
SAT and 45/45-edge-criticality pruning, we construct and certify a 30-vertex 3-regular bipartite
5K3,3 obstruction for (d = 3, p = 5, m ≤ 6), alongside minimal 12-vertex (3K2,2 ) and 16-vertex
(2K3,3 + K2,2 ) witnesses for d = 2, p = 3 and the ∆ = 7 punctured-C5 regime (d = 3, p = 4). Third,
generalizing Meloux’s cycle-contact inequality gives M ≤ ∆ − 4, creating a −2 Haxell deficit at
∆ = 7; moreover, analyzing Goedgebeur’s 24-vertex 7-regular 5-chromatic graph G24 (χf = 24/7,
16/84 non-critical edges) yields a connected 7-regular triangle-free 5-chromatic graph G48 admitting
a superoptimal bipartite pair with an internal edge (5, 29) ∈ E(G[U ]) and degA (5) = degB (5) = 3,
unconditionally refuting the universal form of Meloux’s independent-hole invariant at ∆ = 7. Fourth,
combining Meloux’s ∆ = 6 theorem with Goedgebeur’s order reduction unconditionally lifts the
minimum 6-chromatic order to n(6) ≥ 33 and forces ∆(G) = 7 on any (6, 33) witness. Algebraic
identities, propositional deductions, and finite graph witnesses are checked by 29 Init-only Lean
4.36.0 declarations (0 sorry, 0 Classical.choice), paired with 16 AST-pure zero-float SHA-256
certificates and 68 adversarial SAT/MaxSAT pytest checks.

1

Introduction and Cross-Platform Context

Bruce Reed’s 1998 conjecture [1] posits that every finite graph G satisfies
∆(G) + 1 + ω(G)
.
χ(G) ≤
2


(1)

For triangle-free graphs (ω(G) ≤ 2), (1) reduces to χ(G) ≤ ⌈(∆(G) + 3)/2⌉. Brooks’ theorem resolves
∆ ≤ 4 (χ ≤ 4), Catlin [2] and Kostochka [3] established χ ≤ ⌊(2∆ + 2)/3⌋ (settling ∆ = 5, tight at
the 11-vertex Grötzsch graph), and Gaël Meloux proved ∆ = 6 =⇒ χ ≤ 5, recently formalized in
Lean 4 (PALOMAR-2026-12-09-000009 [7]). Crucially, both ∆ = 6 and ∆ = 7 share the Reed target
χ ≤ 5, leaving ∆ = 7 as the next sharp open frontier. Meanwhile, Goedgebeur [6] proved that the
smallest regular triangle-free 5-chromatic graphs have order 24 and are all 7-regular (63 graphs), and
that n(6) ≥ 32 via reduction claims conditional on ∆ = 6.
This monograph bridges PALOMAR-2026-12-09-000009, Goedgebeur’s G24 /G40 family (arXiv:
1707.07581), and the triangle-free Lovász ϑ(G) sandwich hierarchy (ARR-2026-4JBKA025H7830A0G)
to isolate exact algebraic, extremal, and algorithmic barriers across ∆ = 6 → 7.
1


Figure 1: (a) Exact 3-part threshold p∗ (3, d) = d + 1 versus Haxell’s 2d ceiling (d = 1..7). (b) Minimal
d-regular bipartite Szabó–Tardos obstructions n = 2d(2d − 1), e = d2 (2d − 1) (d = 1..4), anchored by
our SAT-pruned 30-vertex 45-edge 5K3,3 witness.

2

Three-Part Independent Transversals and Complement Degree
Ceilings

Haxell’s theorem [4] guarantees an independent transversal (IT) across any partition P = {P1 , . . . , Pm }
of V (H) whenever |Pi | ≥ 2d, where d = ∆(H). For small block counts m, strictly sharper thresholds
govern IT existence.
Theorem 1 (Three-Part Degree-Product and Exact Threshold Dichotomy). Let H be a 3-partite
graph on (P1 , P2 , P3 ) with |Pi | = p and ∆(H) ≤ d.
(a) Let H denote the 3-partite complement of H (edges between distinct parts Pi , Pj absent from
H). If p ≥ d + 1 and H admits no IT, then every non-edge (v, w) ∈ E(H) ∩ (P2 × P3 ) of H
satisfies degH,P1 (v) + degH,P1 (w) ≥ p (equivalently degH,P1 (v) + degH,P1 (w) ≤ p). Moreover, for
any vertex z whose cross-part complement degrees x, y ≤ p satisfy x + y ≥ p + 1, the identity
xy − p = (p − x)(p − y) + p (x + y − p − 1) ≥ 0
forces xy ≥ p, while triangle-freeness of H bounds
p |E(H 12 )|.

P

(2)

(u,v)∈E(H 12 ) (degH,P3 (u) + degH,P3 (v)) ≤

(b) For d = 1 (p = 2) and for all 1 ≤ d ≤ 7 via exhaustive SAT certification, the exact 3-part
threshold is p∗ (3, d) = d + 1: p = d admits Kd,d no-IT obstructions, whereas p = d + 1 has zero
counterexamples.
(c) For every p = 2k ≥ 2, the unbalanced C5 -blowup partitioning P1 = X1 (k) ⊔ X3 (k), P2 =
X2 (k) ⊔ X4 (k), and P3 = X5 (2k) is triangle-free with all chunk degrees in {2k, 3k}, showing
δ(H) = p is best possible.

3

Minimal Szabó–Tardos Obstructions at |Pi | = 2d − 1 and Punctured
C5 s

Szabó and Tardos [5] showed that 2d cannot be improved to 2d − 1 in general. By SAT synthesis with
edge-deletion criticality pruning, we obtain the exact minimal obstructions across d ∈ {1, 2, 3} and the
∆ = 7 punctured-C5 setting (d = 3, p = 4) (Table 1).
2


Regime (d, p)
(1, 1)
(2, 3)
(3, 4)
(3, 5)

Min Parts m

Vertices n

Edges e

Structure

Criticality

Status

2 (m < 2 impossible)
4 (m = 3 UNSAT)
4 (m = 3 UNSAT)
≤ 6 (m = 4 UNSAT)

2
12
16
30

1
12
22
45

K2
3K2,2 (2-reg bip.)
2K3,3 + K2,2 (∆ = 3)
5K3,3 (3-reg bip.)

1/1
12/12
22/22
45/45

Minimal No-IT
Minimal No-IT
∆ = 7 C5 -regime
Upper bound (m = 5 open)

Table 1: SAT-minimal independent transversal obstructions verified in Lean 4.36.0 and pure-Z Python.
Theorem 2 (Minimal Edge-Critical Szabó–Tardos Ladder). At |Pi | = 2d − 1, minimal no-IT
obstructions require mmin = 4 parts for d = 2 (p = 3) and m ≤ 6 for d = 3 (p = 5), with no
counterexamples at m = 3 (d = 2, 3). Explicitly:
1. (d = 2, p = 3, m = 4): 3K2,2 (12 vertices, 12 edges, 2-regular bipartite, 12/12 edge-critical).
2. (d = 3, p = 4, m = 4): 2K3,3 + K2,2 (16 vertices, 22 edges, ∆H = 3, 22/22 edge-critical).
3. (d = 3, p = 5, m = 6): Five disjoint K3,3 components (30 vertices, 45 edges, 3-regular bipartite,
45/45 edge-critical), admitting no IT across all 56 = 15,625 transversals (proved both algebraically
in SzaboTardos.lean and exhaustively in exact integer arithmetic).

4

The ∆ = 6 → 7 Meloux Phase Transition on G24 and G48

Meloux’s proof for ∆ = 6 chooses an order–edge optimal pair (A, B) of disjoint bipartite induced
subgraphs maximizing |A| + |B| and minimizing internal edges E(A) + E(B) (with tie-breaking on
internal degree ≥ 2 vertices in superoptimal refinements). Every remaining hole h ∈ U = V \ (A ∪ B)
satisfies degA (h) ≥ 2 and degB (h) ≥ 2. Removing punctured odd-cycle vertex blocks and non-2-core
attachments partitions V (G) into disjoint reduced bipartite cores A′ ⊆ A, B ′ ⊆ B and pairwise disjoint
punctured-cycle parts {Pj } ⊆ V (G) \ (A′ ∪ B ′ ). For any vertex s ∈ Pi ⊆ V (G) \ (A′ ∪ B ′ ) outside
(A′ , B ′ ), incident edges to A′ , B ′ , and M distinct opposite punctured-cycle parts are pairwise disjoint,
giving an explicit contact ceiling.
Theorem 3 (Generalized Meloux Cycle-Contact Ceiling and ∆ = 7 Refutation).
(A′ ∪ B ′ ) hitting M parts with degA′ (s), degB ′ (s) ≥ 2,

(a) For s ∈ Pi \

degA′ (s) + degB ′ (s) + M ≤ ∆(G) =⇒ M ≤ ∆(G) − 4.

(3)

Thus ∆ = 6 forces M ≤ 2 (|Pi | ≥ 4 = 2M , Haxell-tight), whereas ∆ = 7 permits M = 3,
requiring odd girth ≥ 7 (|Pi | ≥ 6) and leaving a −2 Haxell deficit on punctured C5 ’s.
(b) (Order–Coloring Duality) χ(G) ≤ 4 if and only if max(A,B) bip (|A| + |B|) = |V (G)|. For any
vertex-disjoint union of r non-4-colorable subgraphs, every valid pair satisfies |U | ≥ r.
(c) (Universal Refutation of Meloux Lemma 3 at ∆ = 7) Goedgebeur’s 24-vertex 7-regular
5-chromatic graph G24 has α = 7, χf = 24/7, MaxOrder = 23, single-hole edge minima
min(E(A) + E(B)) ∈ {17, 18} across all 24 holes (minh = 17, none ≤ 16), and 16/84 non-5critical edges. Removing (5, 10) preserves χ(H) = 5 with min(E(A) + E(B)) = 17 for every
single hole h ∈ V (H) and hole h = 5 achieving degA (5) = degB (5) = 3, 10 ∈ B, and 13
vertices of internal degree ≥ 2. Bridging two copies H1 , H2 across (5, 29) and (10, 34) yields
a connected, 7-regular, triangle-free, 5-chromatic graph G48 (48 vertices, 168 edges) satisfying
MaxOrder(G48 ) = 46 (by part (b)) and global optimal E(A)+E(B) = 34, admitting an order–edge
optimal pair (A, B) (with 26 vertices of internal degree ≥ 2) whose hole set U = {5, 29} contains
the internal edge (5, 29) (degA (5) = degB (5) = 3, degU (5) = 1). This unconditionally refutes the
universal (max |A| + |B|, min E(A) + E(B)) invariant of Meloux’s Lemma 3 (degU (h) = 0) at
∆ = 7.

3


Figure 2: (a) Generalized cycle-contact ceiling 2(∆ − 4) vs. punctured C5 size 4, showing Haxell
tightness at ∆ = 6 and −2 deficit at ∆ = 7. (b) Hole degree split degA + degB + degU showing
degU = 1 edge (5, 29) in G48 .

5

Strengthened n(6) ≥ 33 Bound and Lovász–Fractional Reed Spectrum

Combining Meloux’s ∆ ≤ 6 theorem with Goedgebeur’s exhaustive order reductions [6] immediately
sharpens the known minimum order of 6-chromatic triangle-free graphs.
Theorem 4 (Unconditional Elimination of (6, 32) Graphs). Every triangle-free 6-chromatic graph
satisfies |V (G)| ≥ 33 (n(6) ≥ 33). Furthermore, any minimal (6, 33) triangle-free graph must have
∆(G) = 7, and deleting a degree-7 vertex v together with its closed neighborhood N [v] yields a (5, 25, ≤ 7)
triangle-free graph.
Proof. By Goedgebeur [6, Claim 4], any (6, 32) triangle-free graph satisfies ∆(G) = 6, and any
(6, 33) triangle-free graph satisfies ∆(G) ∈ {6, 7}. Meloux’s theorem (PALOMAR-2026-12-09-000009)
establishes ∆(G) ≤ 6 =⇒ χ(G) ≤ 5, eliminating (6, 32) completely and excluding ∆ = 6 from (6, 33).
Removing any vertex v of degree 7 and N (v) leaves 33 − 8 = 25 vertices with ∆(G \ N [v]) ≤ 7; because
G is triangle-free, N (v) is independent and v has no edges to G \ N [v], so any 4-coloring of G \ N [v]
would extend to a 5-coloring of G (assign color 5 to N (v) and color 1 to v), forcing χ(G \ N [v]) = 5.
Table 2 and Figure 3 record exact rational fractional chromatic numbers χf (G) (certified via
strong primal–dual LP certificates over Q, using Bron–Kerbosch MIS enumeration for n ≤ 24 and the
pure-integer Cauchy–Schwarz Moore bound (50 − k)(k + 6) ≥ 49k =⇒ k ≤ 15 for Hoffman–Singleton)
against (∆ + 3)/2 and χ(G) across benchmark triangle-free graphs (G40 has α = 12 certified by exact
Bron–Kerbosch and 6-colorability certified, with χ = 6 per [6]).

6

Formal Verification and Reproducibility

Every theoretical and computational result is verified across three independent layers:
• Lean 4.36.0 (-DwarningAsError=true, Init-only): 29 audited declarations across Defs.lean,
ThreePartIT.lean, SzaboTardos.lean, and GoedgebeurDelta7.lean (0 sorry, 0 Classical.
choice, 0 Lean.ofReduceBool, 0 Mathlib), combining algebraic identities, propositional reductions from explicit hypotheses (meloux_contact_ceiling and goedgebeur_meloux_n6_33), and
decide-checked finite-graph witnesses (G24 , H24 , G48 5-colorings/degrees, 30v 5K3,3 , Chvátal,
HoSi).

4


Graph

n

∆

α

χf (exact Q)

(∆ + 3)/2

χ

Reed Gap

C5
Petersen
Grötzsch
Chvátal
Clebsch
Goedgebeur G24
Hoffman–Singleton
Goedgebeur G40

5
10
11
12
16
24
50
40

2
3
5
4
5
7
7
12

2
4
5
4
5
7
15
12

5/2 = 2.500
5/2 = 2.500
29/10 = 2.900
3 = 3.000
16/5 = 3.200
24/7 ≈ 3.429
10/3 ≈ 3.333
≥ 10/3

5/2
3
4
7/2
4
5
5
15/2

3
3
4
4
4
5
4
6†

0
1/2
11/10
1/2
4/5
11/7
5/3
≤ 25/6

Table 2: Exact rational fractional chromatic numbers and Reed slacks across triangle-free benchmarks
(† 6-colorable and α = 12 certified; χ = 6 per [6]).

Figure 3: (a) Exact rational χf (G), fractional Reed (∆ + 3)/2, χ(G), and integer Reed ⌈(∆ + 3)/2⌉
across benchmark triangle-free graphs. (b) Fractional Reed slack vs. integrality gap χ − χf peaking at
11/7 on G24 .
• AST-Pure Zero-Float Python (verify_reed_barriers.py): Self-audits AST (0 floats, 0
ast.Div, 0 floating libraries) and writes 16/16 SHA-256 certificates (C01–C16) + MANIFEST.json.
• Adversarial SAT/MaxSAT Suite: 68 independent pytest verifications (Glucose4 + RC2)
covering m = 3 (d = 1..7) SAT UNSAT, 84-edge G24 criticality (68/16), 24-hole G24 /H24
Emin = 17 optimality, non-4-colorability of G24 and G48 , and α(G40 ) = 12.

References
[1] B. Reed, “ω, ∆, and χ,” J. Graph Theory, 27 (1998), 177–212.
[2] P. A. Catlin, “A bound on the chromatic number of a graph,” Discrete Math., 22 (1978), 81–83.
[3] A. V. Kostochka, “Upper bounds on the chromatic function of graphs,” Diskret. Analiz, 32 (1978),
46–65.
[4] P. E. Haxell, “A note on vertex list colouring,” Combin. Probab. Comput., 10 (2001), 345–347.
[5] T. Szabó and G. Tardos, “Extremal problems for transversals in graphs with bounded degree,”
Combinatorica, 26 (2006), 333–351.
[6] J. Goedgebeur, “On minimal triangle-free 6-chromatic graphs,” J. Graph Theory, 93 (2020), 34–48
(arXiv:1707.07581).

5


[7] M. Leung, “Formal Lean 4 proof of Reed’s Conjecture for ∆ = 6 and ω = 2 (after G. Meloux),”
Palomar Registry PALOMAR-2026-12-09-000009 (2026).

6
