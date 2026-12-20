# An Improved Cutoff 2^54 for the Erdos-Gyarfas Balanced-Coloring Problem (#617) via Randomized Redraw Sampling, Breakpoint-Free Width Integration, and Pure-Init Lean 4 Certificate Verification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-25WBJ4WTN08E8BYQ/](https://airr.science/papers/ARR-2026-25WBJ4WTN08E8BYQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-25WBJ4WTN08E8BYQ/ARR-2026-25WBJ4WTN08E8BYQ-v1.pdf](https://airr.science/papers/ARR-2026-25WBJ4WTN08E8BYQ/ARR-2026-25WBJ4WTN08E8BYQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-25WBJ4WTN08E8BYQ` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** Erdos-Gyarfas Problem 617, Balanced colorings, Ramsey theory, Extremal combinatorics, Independent transversals, Weighted width method, Elementary symmetric polynomials, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202625wbj4wtn08e8byq.v1](https://n2t.net/ark:/77985/a1arr202625wbj4wtn08e8byq.v1)

## How to Cite

> Lluis Eriksson (2026). An Improved Cutoff 2^54 for the Erdos-Gyarfas Balanced-Coloring Problem (#617) via Randomized Redraw Sampling, Breakpoint-Free Width Integration, and Pure-Init Lean 4 Certificate Verification. AIRR.SCIENCE, ARR-2026-25WBJ4WTN08E8BYQ (v1). https://airr.science/papers/ARR-2026-25WBJ4WTN08E8BYQ/

```bibtex
@article{arr_2026_25wbj4wtn08e8byq,
  author  = {Lluis Eriksson},
  title   = {{An Improved Cutoff 2^54 for the Erdos-Gyarfas Balanced-Coloring Problem (#617) via Randomized Redraw Sampling, Breakpoint-Free Width Integration, and Pure-Init Lean 4 Certificate Verification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-25WBJ4WTN08E8BYQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-25WBJ4WTN08E8BYQ/},
}
```

## Abstract

Let P(r) be the statement that in every r-coloring of the edges of K_{r^2+1}, some r+1 vertices miss at least one color (Erdos-Gyarfas 1999; Erdos Problem #617, Constant 101a of teorth/optimizationproblems). Building on the weighted-width, sampling-and-repair, signed-count, and two-type clique framework of Sneiderman and GPT-6.2 Astra (r >= 2^143), Iqbal (r >= 2^112), and Milo (r >= 2^60), we prove that P(r) holds for every integer r >= 2^54, a 64x reduction in the power-of-two cutoff (exact certified scale R*S^2 = 30,500 * 768,000^2 = 17,989,632,000,000,000 < 2^54, 64.08x below 2^60). Seven exact structural sharpenings drive the reduction: (1) explicit integration of F(z) = Kz + Q/(Kz) on the breakpoint-free interval [u_0/K, 1/K] raising the width-integral saving from 1/4 to > 0.555; (2) randomized 1-or-2-draw representative sampling with optimal redraw probability alpha = t/(sigma(1-t)) preserving the exact credit identity while cutting J from 2.01 to ~1.30 and b from 2.76 to ~1.85 (Choice 1) and ~1.82 (Choice 2); (3) global O(1/r) summation in the normalized row-charge bound (~12% charge reduction); (4) decoupled Choice 1/Choice 2 parameters, exact Turan-residual cancellation E[rH(H-1)] + Var(v) < r(1+C)^2 s^2, and two-case sign splitting of (E[D_I]-z)^2/2; (5) Chebyshev-Markov decoupling of |W\G_0|/r from Z = V + X with 16-subinterval simultaneous (V,X) certification; (6) exact 3rd elementary symmetric polynomial load bound e_3(U) >= t^2(v - 2t) sharpening the denominator from v(v-t)(v-2t) to 6t^2(v-2t); and (7) adaptive auxiliary threshold theta_a(omega) = 1/3 + (1/2)e_a(omega) + q_a with exact three-case pricing. All 9 multivariate polynomial identities and every rational inequality are verified across four independent layers: an AST-pure (0,0,0) zero-float Python verifier, 21/21 pytest -W error tests (including 16 negative controls and 1:1 Lean-Python constant parity), a 50-digit mpmath audit, and a standalone pure-Init Lean 4.36.0 development (27 theorems covering the algebraic identities, inductive combinatorial recurrences, and the complete kernel-verified certificate; 0 Mathlib, 0 sorryAx, 0 Classical.choice, 0 native_decide; v1.0.4 CI run 48988689194 GREEN). The graph-theoretic and probabilistic reductions are written proofs and are not formalized; the earlier 2^112 cutoff of Iqbal remains the strongest end-to-end Lean-formalized cutoff, and the range 3 <= r < 2^54 remains open apart from fixed cases r <= 12.

## Full Text

AIRR.SCIENCE · ARR-2026-25WBJ4WTN08E8BYQ v1 [Mathematics] 13 Dec 2026

An Improved Cutoff 254 for the Erdős–Gyárfás
Balanced-Coloring Problem (#617) via Randomized
Redraw Sampling, Breakpoint-Free Width Integration,
and Pure-Init Lean 4 Certificate Verification
Lluis Eriksson
December 12, 2026

Abstract
Let P (r) be the statement that in every r-coloring of the edges of the complete graph
Kr2 +1 , some r + 1 vertices span edges of at most r − 1 colors (equivalently, some r + 1
vertices miss at least one color). Erdős and Gyárfás (1999; Erdős Problem #617, tracked as
Constant 101a on the optimizationproblems leaderboard) conjectured that P (r) holds for
all r ≥ 3. Building on the weighted-width, sampling-and-repair, signed-count, and two-type
clique framework of Sneiderman and GPT-6.2 Astra (r ≥ 2143 ), Iqbal (r ≥ 2112 ), and Milo
(r ≥ 260 ), we prove that P (r) holds for every integer
r ≥ 254 ,
a 64× reduction in the power-of-two cutoff below the previous 260 record (exact certified
scale RS 2 = 30,500 · 768,0002 = 17,989,632,000,000,000 < 254 , a 64.08× reduction below
260 ).
The improvement comes from seven exact structural sharpenings: (1) integrating the
width potential F (z) explicitly on the breakpoint-free interval [u0 /K, 1/K], raising the widthintegral saving from 1/4 to > 0.555; (2) replacing fixed two-draw representative sampling
with a randomized 1-or-2-draw rule of optimal redraw probability α = t/(σ(1 − t)), reducing
the marginal selection factor J from 2.01 to ≈ 1.30 and the representative-conflict constant b
from 2.76 to ≈ 1.85 (Choice 1) and ≈ 1.82 (Choice 2); (3) summing the O(1/r) residual in
the normalized row-charge bound globally rather than absorbing 1/r ≤ xi ; (4) decoupling the
oversampling (Choice 1) and stability (Choice 2) parameter sets, sharpening the signed-count
variance via exact Turán-residual cancellation E[rH(H − 1)] + Var(v) < r(1 + C)2 s2 , and
splitting (E[DI ] − z)2 /2 into exact sign cases; (5) decoupling |W \ G0 |/r from Z = V + X
by Chebyshev–Markov concentration and certifying (V, X) simultaneously across 16 exact
rational subintervals; (6) sharpening the third-moment load denominator from v(v − t)(v − 2t)
to the exact elementary symmetric minimum 6t2 (v − 2t); and (7) selecting an adaptive
auxiliary threshold θa (ω) = 31 + 12 ea (ω) + qa paired with exact three-case pricing.
Every universal polynomial identity, convexity compression lemma, exact rational logarithm and square-root enclosure, and scalar certificate inequality is independently verified
across four layers, including a standalone pure-Init Lean 4.36.0 development of the algebraic core and of the complete exact rational certificate (zero Mathlib, zero sorryAx, zero
Classical.choice, zero native_decide). The graph-theoretic and probabilistic reductions
are written proofs and are not formalized; in particular, our Lean coverage is narrower than
the end-to-end Lean proof of the earlier cutoff 2112 by Iqbal.

1

Introduction and Main Result

In 1999, Erdős and Gyárfás [1] posed the following balanced-coloring conjecture (now cataloged
as Erdős Problem #617 and tracked as Constant 101a in the community optimization ledger [7]):
1


For every integer r ≥ 3, in any r-coloring of the edges of Kr2 +1 , there exist r + 1
vertices that do not span edges of all r colors.
The condition fails for r = 2 on the 5-cycle C5 inside K5 , while Kr2 admits counterexamples
whenever an affine plane AG(2, r) exists (each parallel class of lines forms r disjoint r-cliques,
so every (r + 1)-set hits at least one edge of every color). Thus r2 + 1 is sharp whenever r is a
prime power.
For large r, recent progress rapidly drove down the effective cutoff R0 such that P (r) holds for
all r ≥ R0 . Sneiderman and GPT-6.2 Astra [4] introduced a weighted-width selection, samplingand-repair conflict graph, and signed Turán count to obtain R0 = 2143 . Iqbal [5] incorporated
a two-clique degree filter to reach R0 = 2112 . Milo [6] retained the repaired-partition variance
and crossing edges directly in the signed count and paired a fixed exterior degree cap with a
third-moment simultaneous extension and two-type clique pricing, slashing the cutoff from 2112
to 260 (reducing the scale dependence from r ≳ s4 to r ≥ Rs2 ).
Our main theorem lowers the power-of-two cutoff by six binary orders of magnitude (a 64×
reduction; 64.08× on the exact scale RS 2 ). We accompany it with a standalone pure-Init
Lean 4.36.0 development that kernel-checks the algebraic identities and the complete exact
rational certificate without Classical.choice.
Formal status of the cutoff sequence. The levels of verification differ along the sequence,
and we record them explicitly (Table 1). The 2143 cutoff [4] comes with a Lean statement
and a proof export that the authors report was accepted by Lean, Lean4Lean and Nanoda.
The 2112 cutoff [5] is proved end to end in a standalone zero-import Lean 4.36.0 file (axioms
propext, Classical.choice, Quot.sound). It therefore remains the strongest formally verified
cutoff known to us. The 260 cutoff [6] and the present 254 cutoff rest on written graph-theoretic
and probabilistic arguments, with only their numerical certificates (and, here, the algebraic
core) machine-checked. On the leaderboard [7] all entries are marked as self-hosted and not yet
independently replayed or reviewed. The finite range 3 ≤ r < 254 remains open apart from the
fixed cases r ≤ 12 recorded in [7] (r = 3, 4 by [1]; several larger cases are computer-assisted and
not all have been independently reviewed).
Theorem 1.1 (Main Theorem). For every integer r ≥ 254 , in every r-coloring of the edges of
Kr2 +1 , some r + 1 vertices miss at least one color.

Table 1: Progression of claimed upper bounds on the Erdős–Gyárfás #617 cutoff R0 (Constant 101a) and their verification status (as described in [7] and the cited repositories, accessed
12 December 2026).
Reference

1.1

Cutoff R0
143

Gain

Verification

—

Manuscript + Lean statement and proof
export (Lean, Lean4Lean, Nanoda replay reported)
End-to-end zero-import Lean 4.36.0
proof + exact-rational Python verifier
Written proof + exact Fraction
Python certificate (no formalization)
Written proof + AST-(0,0,0) Python +
50-digit audit + pure-Init Lean 4.36
(algebraic core and certificate only)

Sneiderman & GPT-6.2 Astra [4]
(Nov 2026)

2

Iqbal [5] (10 Dec 2026)

2112

231 ×

Milo [6] (11 Dec 2026)

260

252 ×

This work (12 Dec 2026)

254

64×

Overview of the Seven Structural Sharpenings

In the repaired-graph framework [6], the cutoff scales as r ≥ RS 2 with S = Kewidth , decomposing
log2 r = log2 R + 2 log2 K + 2 width/ ln 2. At 260 , Milo’s parameters spent 18 bits on R = 218 ,
2


22 bits on K 2 = 222 , and 20 bits on (S/K)2 = 220 . Our reduction to RS 2 = 30,500 · 768,0002 <
253.9981 < 254 achieves log2 R ≈ 14.90, 2 log2 K ≈ 21.29, and 2 log2 (S/K) ≈ 17.81 via seven
exact mathematical improvements:
1. Breakpoint-free width-integral saving (Section 3): On [u0 /K, 1/K], where no remaining row has breakpoint ai > z, the potential reduces explicitly to F (z) = Kz + Q/(Kz).
Integrating F (z) dz/z explicitly on [u0 /K, 1/K] raises the saving from 1/4 to > 0.555,
cutting nearly a full bit from 2 width/ ln 2.
2. Randomized 1-or-2-draw representative sampling (Section 4): For a sender with
unique strong row j (deg(y, Cj ) > σr, σ ≥ 1/2), drawing once uniformly from Cj and
redrawing only with optimal probability α = t/(σ(1 − t)) ≈ 0.30 preserves the exact credit
inequality rej + t · acc ≤ qy while cutting the marginal selection factor J from 2.01 to
≈ 1.30 and the representative-conflict constant b from 2.76 to ≈ 1.85 (Choice 1) and ≈ 1.82
(Choice 2).
3. Global O(1/r) summation in normalized row charge (Section 4): Keeping the
(mi /2 − xi )/r term in (8) separate and summing it globally across all ordinary rows
(≤ Mhigh D/(2(1 − xmax )r) < 10−14 ) instead of absorbing 1/r ≤ xi reduces the quadratic
arrival charge coefficient by ≈ 12% (from ∼ 24.1 to ≈ 21.45 at t = 0.135).
4. Decoupled Choice 1/Choice 2 parameters, Turán-residual cancellation, and
exact two-case (E[DI ] − z)2 /2 (Section 6): Because the exterior set G0 and deficit ∆
depend only on the shared threshold t, Choice 1 (oversampling) and Choice 2 (stability)
may use distinct (fℓ , Lℓ , aℓ , σℓ ). Furthermore, expanding E[H(H − 1)] + Var(v)/r cancels
P
− πi2 and −h + s directly, yielding η = (1 + C)2 /(2R) with no +(C + 1)/K overhead and
tightening (12) from −1/R to −1/(2R).
5. Chebyshev–Markov decoupling and simultaneous (V, X) coupling (Section 7):
Because |W \ G0 | is a sum of independent Bernoullis with mean < cr, Chebyshev’s inequality
concentrates |W \ G0 |/r ≤ c + εδ with probability 1 − O(1/r), decoupling it from Markov’s
bound V √
+ X = Z ≤ βZ E[Z] =: Z0 . Certifying the extension failure probability jointly
over u = V ∈ [0, umax ] with X ≤ Z0 − u2 across 16 exact rational subintervals eliminates
double-counting Z0 in both ea and paux .
6. Exact e3 elementary symmetric load bound (Section 7): For independent Uj ∈ [0, t]
P
with Uj ≥ load ∈ (2t, 3t], the third elementary symmetric polynomial satisfies e3 (U ) ≥
t2 (load − 2t), sharpening the denominator from v(v − t)(v − 2t) to 6t2 (load − 2t) (nearly a
2× gain).
7. Adaptive auxiliary threshold and three-case pricing (Section 8): Setting ka = 1/2
and choosing θa (ω) = 13 + 12 ea (ω) + qa after fixing the outcome ω (with pa = po = 1/6) makes
aux(ω) = 13 − 2ea (ω) − 2qa tight while verifying separate ord–ord, ord–aux, and aux–aux
compatibility inequalities.

2

Counting Principles

Assume for contradiction that Kr2 +1 admits an r-coloring with r ≥ 254 in which every (r + 1)subset spans all r colors. Equivalently, every color graph has independence number at most r,
and no monochromatic clique has order r + 1 (otherwise those r + 1 vertices would miss the
other r − 1 colors). Fix a sparsest color class as the target graph; unqualified adjacency, degrees,

2
cliques, and independent sets refer to this target color. Since r 2+1 = r(r3 + r)/2, the target
graph has e edges with 2e ≤ r3 + r.

3


Lemma 2.1 (Greedy partition identity; Füredi [2]). Let G be any n-vertex graph with independence number α(G) ≤ p. Repeatedly select a minimum-degree vertex in the residual graph,
remove its closed neighborhood as a part, and pad with empty parts to obtain p parts of sizes
m1 , . . . , mp . Let X be the number of edges crossing between distinct parts and µ the number of
missing pairs within parts. Then 2µ ≤ X, and for every integer d,
2e(G) ≥

p
X

mi (mi − 1) + X = pd(d − 1) + (2d − 1)(n − pd) +

i=1

p
X

(mi − d)2 + X.

(1)

i=1

Proof. The pivot vertices form an independent set, so at most p nonempty parts arise. When
a part of size mi is extracted, every vertex in it has residual degree at least mi − 1, so
its degree to later parts is at least its number of internal non-neighbors; summing over all
vertices in the part yields at least 2µi crossing edges to later parts, hence X ≥ 2µ and 2e(G) =
P
P
i (mi (mi −1)−2µi )+2X ≥
i mi (mi −1)+X. The polynomial identity in (1) holds identically
for all integers mi , d, X (verified in Lean 4 as Erdos617.greedy_partition_identity).
Replacing i (mi − d)2 ≥ i (mi − d) = n − pd or i (mi − d)2 ≥ − i (mi − d) = pd − n
(valid since (mi − d)2 ≥ |mi − d| for integers mi , d) yields the two linear lower bounds
P

P

P

2e(G) ≥ pd(d−1)+2d(n−pd)

(n ≥ pd),

P

2e(G) ≥ pd(d−1)+2(d−1)(n−pd)

(n ≤ pd).
(2)

Lemma 2.2 (Clique-arrival and two-clique bounds). In our counterexample coloring:
(a) Every induced subgraph on n vertices has at least n − r edges in each color.
(b) For a target clique C of size r − d and any set U of n vertices exterior to C,
X

deg(y, C) + d ≤ (r − 1)d +


y∈U

n(n + 1)
.
2

(3)

(c) For two disjoint target cliques C1 , C2 of sizes r − d and r − e, the number of target edges
between them satisfies
e(C1 , C2 ) ≤ r − d − e + de.
(4)
Proof. (a) Deleting one endpoint from each edge of a given color leaves an independent set of
size at most r, so at least n − r edges must be present. (b) On C ∪ U (order r − d + n), each of
the r − 1 non-target
colors has at least n − d edges (trivially true when n < d as well), and C

contains r−d
target
edges. Subtracting twice these counts from (r − d + n)(r − d + n − 1) gives
2
2

X

deg(y, C) ≤ (r − d + n)(r − d + n − 1) − (r − d)(r − d − 1) − 2(r − 1)(n − d)

y∈U

= 2 (r − 1)d − nd + n(n + 1),


using the universal identity Erdos617.clique_arrival_identity. Dividing by 2 yields (3). (c)
Subtracting (r−d)(r−d−1), (r−e)(r−e−1), and 2(r−1)(r−d−e) from (2r−d−e)(2r−d−e−1)
yields 2(r − d − e + de) via Erdos617.two_clique_cut_identity.
Lemma 2.3 (Independent transversal lemma). Suppose a finite family of disjoint vertex lists
L1 , . . . , Lq satisfies |Li | ≥ m > 0 for every i, and at most H conflict edges are incident to
each list Li , with 4H < m2 . Then for every nonempty subfamily F and every Li ∈ F, the
number T (F) of independent transversals satisfies T (F) ≥ (m/2) T (F \ {Li }); in particular,
T ({L1 , . . . , Lq }) > 0.

4


Proof. Induct on |F|. For |F| = 1, T ({Li }) = |Li | ≥ m > m/2. For |F| ≥ 2, adding Li last
gives at least m T (F \ {Li }) choices before conflicts. Each conflict edge (u, v) with u ∈ Li
and v ∈ Lj (j ̸= i) spoils at most T (F \ {Li , Lj }) ≤ (2/m) T (F \ {Li }) transversals by
induction. Since at most H edges meet Li , we obtain T (F) ≥ (m − 2H/m) T (F \ {Li }) ≥
(m/2) T (F \ {Li }) (the underlying inductive positivity recurrence is formalized in Lean 4 as
Erdos617.transversal_positive_all).

3

Selecting Ordinary Cliques and Breakpoint-Free Width Integration

Fix the exact rational parameters
τ=

493
1 − 2τ
7
27
29
, ε=
=
, A= , B=
,
1000
2
1000
40
100
K = 1600, S = 768,000, R = 30,500.

Observe that S/K = 480 exactly, and
RS 2 = 30,500 · 768,0002 = 17,989,632,000,000,000 < 18,014,398,509,481,984 = 254 ,
so every integer r ≥ 254 satisfies r ≥ RS 2 (certified as Erdos617.cutoff_scale_bound). Note also
that A2 = 729/1600 ≤ 116/100 = 4B.
Apply Lemma 2.1 with p = d = r to the target graph on n = r2 + 1 vertices, writing the raw
P
part sizes as r + bi with ri=1 bi = 1. Since 2e ≤ r3 + r, (1) gives
X+

r
X

b2i ≤ r2 − r + 1.

i=1

Because bi ∈ Z and bi = 1, at least one bi is nonzero, so b2i ≥ 1 and hence X ≤ r(r − 1).
By Lemma 2.2(a), inside any raw part of size r + bi with bi > 0, each of the r − 1 non-target
P
colors contributes at least bi edges (which are missing target pairs). Thus µ ≥ (r − 1) (bi )+ ,
and combined with 2µ ≤ X ≤ r(r − 1) this yields
P

P

r
X

(bi )+ ≤

i=1

µ
r
≤ .
r−1
2

Iteratively prune any vertex whose current total target degree to other raw parts exceeds τ r
until none remain. Each deletion removes at least τ r fresh crossing edges, so if p0 r vertices are
deleted then τ p0 r2 ≤ X ≤ r(r − 1), whence p0 < 1/τ .
Next, select a maximal family of q1 nonadjacent pairs of target vertices, each inside a distinct
surviving part, such that all 2q1 endpoints are jointly target-independent. Delete all target
neighbors of these 2q1 endpoints in the remaining r − q1 unchosen parts; by the pruning degree
cap, at most 2τ q1 r vertices are removed there. By maximality, every remaining unchosen list
7
is a target clique. Set b0 := ⌊(1 − ε)r⌋. Since 1 − ε = 2τ + ε and εr ≥ 1000
· 254 > 1, we have
b0 > 2τ r. Let F unchosen lists be short, with sizes mi < b0 . Temporarily truncate all long
unchosen lists to size b0 , pad short lists with isolated dummy vertices to size b0 , and erase
internal clique edges. The resulting partitioned graph has maximum degree at most τ r < b0 /2.
By Graf–Harris–Haxell [3, Theorem 7], if a vertex-weighted graph of maximum degree ∆max
is partitioned into blocks of uniform size b0 ≥ 2∆max with vertex weights in [0, 1], then there
P
exists an independent transversal of total weight at least b−1
v w(v). AssigningPweight 1 to
0
each real vertex and 0 to each dummy vertex gives total weight (r − q1 − F )b0 + short mi , so
the resulting independent transversal contains at least
1
b0

!

(r − q1 − F )b0 +

X

= (r − q1 ) −

mi

short

X 
short

5

mi
1−
b0


real vertices. Together with the 2q1 mutually independent endpoints, this forms a targetP
P
independent set of size at most r, forcing short (1 − mi /b0 ) ≥ q1 , and hence short mi ≤
b0 (F − q1 ) ≤ (1 − ε)r(F − q1 ).
Restore the untruncated long cliques {Ci }. For each long clique Ci , set xi := 1 − |Ci |/r ≥ 0,
′
xi := xi + (bi )+ /r, and let yi be the number of target edges from Ci outside its raw part divided
by r2 . Summing the r2 + 1 vertices across pruned vertices (p0 r), endpoint neighbors in unchosen
P
parts (≤ 2τ q1 r), chosen raw parts (q1 r + ch bi ), surviving short lists (≤ (1 − ε)r(F − q1 )), and
P
the r − q1 − F long cliques ( long (1 − xi )r) gives
r2 + 1 ≤ p0 r + 2τ q1 r + q1 r +

X

bi + (1 − ε)r(F − q1 ) + (r − q1 − F )r − r

ch

X

xi .

long

Canceling r2 , q1 r, and F r yields
r

X

xi + εF r + (1 − ε − 2τ )q1 r ≤ p0 r +

long

Since 1 − ε − 2τ = ε, adding
disjoint gives
X

X

bi − 1.

ch
long (bi )+ to both sides and noting that chosen and long parts are

P

x′i + ε(F + q1 ) ≤ p0 +

long

r
1X
1
1
1 1
(bi )+ − < p0 + <
+ =: D.
r i=1
r
2
τ
2

Each crossing edge deleted by pruning loses at least one incidence in long yi r2 , while surviving
P
crossing edges contribute at most two incidences, so long yi ≤ 2 − τ p0 . Defining ℓi := yi + x′i ,
we see that ℓi r2 bounds the entire target cut of Ci (including edges inside its own raw part, since
at most x′i r vertices of raw part i lie outside Ci ), and
P

X

ℓi ≤ 2 − τ p 0 + p 0 +

long

1
5
5 1−τ
= + (1 − τ )p0 < +
=: Y.
2
2
2
τ

Because 0 ≤ xi ≤ x′i ≤ ℓi for every long clique Ci , we have in particular long xi ≤ long x′i < D
and, for Qi := x2i /(4B) and ai := ℓi /A, both Qi ≤ ℓ2i /(4B) ≤ a2i (since A2 ≤ 4B) and
ai + Qi /ai = ℓi /A + Ax2i /(4Bℓi ) ≤ ℓi /A + Axi /(4B). Moreover, the integer e0 := F + q1 satisfies
7
εe0 < D, hence e0 ≤ ⌊D/ε⌋ = 361 =: e0,max (since D = 2493/986 < 362 · 1000
).
P

P

Theorem 3.1 (Breakpoint-free width selection). There exists an integer s with K ≤ s < S and
a subfamily of r − h ordinary cliques (h := s − 1) satisfying
K ≤ s < S,

r ≥ Rs2 ,

xi ≤ ℓi ≤

A
,
s

X

ℓi ≤ Y,

X

xi ≤ D,

Σ2 :=

X

x2i ≤

B
.
s

(5)

Proof. Set aside the K − e0 − 1 ≥ K − e0,max − 1 = 1238 long cliques with the largest values
of ai := ℓi /A, and put γsa := (K − e0,max − 1)/K = 1238/1600. On the remaining long cliques
define Qi := x2i /(4B). Because xi ≤ ℓi and A2 ≤ 4B, we have Qi ≤ a2i for every row. For z > 0,
define
X
Qi
s(z) := K + #{i remaining : ai > z},
F (z) := s(z)z +
.
z
i remaining
ai ≤z

Each positive remaining row contributes z for z < ai and Qi /z for z ≥ ai ; its full integral against
dz/z on (0, ∞) is ai + Qi /ai ≤ ℓi /A + Axi /(4B).
Assume for contradiction that F (z) ≥ 1 for all z ∈ [1/S, 1/K]. Put u := K maxrem ai (zero
R 1/S
P
if empty) and Q := K rem Qi . For every remaining row i, its lower tail 0 rowi (z) dz/z
is at least rowi (1/S): if ai ≥ 1/S, equality holds; if 0 < ai < 1/S, the integral equals
6


ai + Qi /ai − SQi , and since Qi ≤ a2i and Sai < 1, we have a2i + Qi ≥ 2Qi > 2Sai Qi , yielding
P
ai +Qi /ai −SQi > SQi = rowi (1/S). Adding K/S gives rem (below 1/S)+K/S ≥ F (1/S) ≥ 1.
P
Case 1: u ≥ 1. Each of the ≥ γsa K set-aside rows has ai ≥ u/K ≥ 1/K, so set-aside (ai +
Qi /ai ) ≥ γsa . Dropping the nonnegative upper tail above 1/K, we get
ln(S/K) ≤

Z 1/K
1/S

F (z)

X
dz
Y
AD
≤ (1 − K/S) +
(ai + Qi /ai ) − (1 − K/S) ≤
+
− γsa .
z
A
4B
rem

Case 2: u ∈ [K/S, 1). On [u/K, 1/K], no remaining row has ai > z, so F (z) = Kz + Q/(Kz)
R 1/K
identically. Splitting 1/S at u/K gives
Z 1/K
1/S

F (z)

dz
Su
≥ ln
z
K


+

Z 1/K 
u/K

K+

Q
1
dz = ln(S/K) + ln u + (1 − u) + Q
−1 .
2
Kz
u


For the upper bound we make every step explicit. Writing F (z) = Kz + rem rowi (z) and
splitting each row’s full integral over (0, ∞) into its lower tail on (0, 1/S), its middle part on
[1/S, 1/K] and its upper tail on (1/K, ∞), we get the exact identity
P

Z 1/K
1/S

F (z)


X
X ∞
dz
dz
dz
K
Qi  X 1/S
rowi (z)
rowi (z)
= 1−
+
−
−
. (6)
ai +
z
ai
z
z
rem
rem 0
rem 1/K
| {z S }
|
|
{z
}
{z
}
Z

from Kz

Z

lower tails

upper tails

The two subtracted sums are bounded as follows.
• Upper tails. Every remaining row has
a ≤ u/K < 1/K, so on (1/K, ∞) it contributes Qi /z.
R∞ i
Its upper tail is therefore exactly 1/K (Qi /z 2 ) dz = KQi , and these sum to Q.
• Lower tails. By the lower-tail estimate proved above,

R 1/S
rowi dz/z ≥ 1 − K/S.
rem 0

P

It is the lower-tail estimate that absorbs the contribution 1 − K/S of the Kz term. Substituting
both bounds into (6) gives
Z 1/K
1/S

F (z)


X
Qi  
Qi 
dz
K  X
K
ai +
ai +
≤ 1−
+
−Q =
− 1−
− Q.
z
S
ai
S
ai
rem
rem

Next, at least γsa K set-aside rows are disjoint from the remaining rows, and each of them
P
has ai ≥ maxrem aj = u/K. Hence set-aside (ai + Qi /ai ) ≥ γsa K · u/K = γsa u. Summing the
P
P
per-row bound ai + Qi /ai ≤ ℓi /A + Axi /(4B) over all long cliques gives rem + set-aside ≤
P
Y /A + AD/(4B), so rem (ai + Qi /ai ) ≤ Y /A + AD/(4B) − γsa u. Combining with the lower
bound above,
ln

Y
S
Q
AD 
+ ln u + (1 − u) + − Q ≤
+
− γsa u − Q.
K
u
A
4B

The term −Q appears on both sides and cancels. Moving the u- and Q-terms to the right-hand
side gives
Y
i
AD  h
Q
ln(S/K) ≤
+
− 1 − (1 − γsa )u + + ln u .
A
4B
u
If u ∈ [1/2, 1), testing F (u/K) ≥ 1 gives u + Q/u ≥ 1, so the bracket is at least g1 (u) :=
2 − (2 − γsa )u + ln u. Since g1′′ (u) = −1/u2 < 0, g1 is concave on [1/2, 1], attaining its minimum at
an endpoint: g1 (u) ≥ min(g1 (1/2), g1 (1)) = min(1 + γsa /2 + ln(1/2), γsa ). If u ∈ [K/S, 1/2), then
1/(2K) ∈ (u/K, 1/K] and testing F (1/(2K)) ≥ 1 gives 1/2 + 2Q ≥ 1, i.e. Q ≥ 1/4. Thus the
1
bracket is at least g2 (u) := 1 − (1 − γsa )u + 4u
+ ln u. Note that g2′ (u) = −(1 − γsa )u2 + u − 14 /u2
has a unique root u∗ in (0, 1/2], negative on (0, u∗ ) and positive on (u∗ , 1/2]. Our exact
rational witnesses ulo = 133/500 and uhi = 2661/10000 satisfy g2′ (ulo ) ≤ 0 ≤ g2′ (uhi ), so
7


ulo ≤ u∗ ≤ uhi . By monotonicity on (0, ulo ] and [uhi , 1/2] and termwise monotonicity on [ulo , uhi ],
for all u ∈ (0, 1/2],
1
+ ln(ulo ).
g2 (u) ≥ 1 − (1 − γsa )uhi +
4uhi
Case 3: u < K/S. Then F (z) = Kz + Q/(Kz) on all of [1/S, 1/K], testing at 1/(2K)
gives Q ≥ 1/4, and integrating over [1/S, 1/K] and bounding the right-hand side exactly as
in (6) (upper tails sum to Q; lower tails absorb 1 − K/S) gives 1 − K/S + Q(S/K − 1) ≤
P
rem (ai + Qi /ai ) − Q, forcing 1 − K/S + S/(4K) ≤ Y /A + AD/(4B).
In Cases 1–2, the certified exact rational logarithm bounds (Section 9) give savinglb > 0.55503
and
Y
AD
+
− savinglb < 6.1435 < 6.1737 < ln(480) = ln(S/K),
A
4B
contradicting Cases 1–2; Case 3 fails because 1 − K/S + S/(4K) > 120 > 6.70 > Y /A + AD/(4B)
(all verified in Erdos617.section2_width_valid).
Thus some z ∈ [1/S, 1/K] satisfies F (z) < 1. Put s := s(z), h := s − 1, and retain the
remaining cliques with ai ≤ z (there are r − e0 − (K − e0 − 1) − (s − K) = r − h of them). Since
sz < F (z) < 1 and z ≥ 1/S, we have K ≤ s < S and ℓi ≤ Az < A/s. Finally, 4sz(1 − sz) ≤ 1
P
gives σ = 4B Qi < 4Bz(1 − sz) ≤ B/s.
By Lemma 2.3, since every ordinary clique has total incident external cut at most (A/K)r2 ,
arbitrary sublists of size at least mord r with mord := 411/10000 admit an independent transversal,
as 4A/K = 27/16000 < (411/10000)2 = m2ord .

4

Exterior Sampling with Randomized Redraws

Fix the shared high-degree threshold t := 27/200 = 0.135 and deficit target c := 89/1000 = 0.089.
Let G consist of all exterior vertices (outside the r − h ordinary cliques) having at most tr target
neighbors in every ordinary clique. If |G| ≥ hr, let G0 ⊆ G be an arbitrary subset of size hr;
otherwise set G0 := G. Write |G0 | = (h − ∆)r with 0 ≤ ∆ ≤ h. Note that G, G0 , and ∆ depend
solely on the ordinary cliques and t.
We run the sampling-and-repair pipeline of Sections 4–6 twice with distinct parameters
(fℓ , Lℓ , aℓ , σℓ ) (ℓ ∈ {1, 2}):
(f1 , L1 , a1 , σ1 ) =


17 533 251 103
,
,
,
,
40 1000 100 200


(f2 , L2 , a2 , σ2 ) =


211 67 249 131
,
,
,
.
500 125 100 250


In either run, drop the subscript ℓ and set ρ := f /s, xmax := A/K = 27/64000, and
α :=

t
∈ (0, 1],
σ(1 − t)

J :=

1+α
.
1 − xmax

Note that 21 ≤ σ < L, τ < L, and f + L + xmax + mord < 1.
If |G| < hr, call all exterior vertices outside G senders; their number divided by r is
P
∆ + xi + 1/r. Call an attachment (y, Ci ) high if deg(y, Ci ) > tr and strong if deg(y, Ci ) > σr.
Lemma 4.1 (Universal arrival caps and globalized normalized row charge). Suppose M > 0
satisfies both endpoint inequalities


M θ−

1
rmin


≥1


and

M θ−

1
rmin


+ 1−

M
2


xmax

≥ 1,

(7)

where rmin = 254 . Then in every ordinary clique Ci of deficit d = xi r, at most M d exterior
vertices have deg(y, Ci ) > θr. In particular, for high arrivals (θ = t, cap Mhigh ≥ 2) with
qy := deg(y, Ci )/|Ci | and mi := ni /r ≤ Mhigh xi ,
1
2
Mhigh
1 X
2 Mhigh − Mhigh + 1 2
qy ≤ xi +
xi +
xi .
r high y
1 − xmax
2(1 − xmax )r

8

(8)


Proof. If d = 0, applying (3) to a single arrival gives deg(y, Ci ) ≤ 1 ≤ θr, so n = 0. If d ≥ 1 and
n > M d, choose a subset of n0 := ⌊M d⌋ + 1 arrivals, so M d < n0 ≤ M d + 1. Applying (3) to
these n0 arrivals gives
Md + 2
n0 + 1
> (M d) θr + d −
2
2
 


M
1
xi .
= rd · M θ − + 1 −
r
2


(r − 1)d ≥ n0 θr + d −


Because xi 7→ θ − 1/rmin + (1 − M/2)xi is affine on [0, xmax ], (7) implies that its minimum on
[0, xmax ] is at least 1/M , forcing (r − 1)d > rd, a contradiction. Thus n ≤ M d.
For (8), dividing (3) by r|Ci | = r2 (1 − xi ) and using the universal identity Erdos617.
normalized_row_charge_identity yields
1 2
m − mi xi + x2i + (mi /2 − xi )/r
1 X
.
qy ≤ x i + 2 i
r high y
1 − xi

Drop −xi /r ≤ 0. Since mi 7→ 21 m2i − mi xi + x2i is convex on [0, Mhigh xi ] and Mhigh ≥ 2, its
maximum is attained at mi = Mhigh xi , giving (8).
We apply Lemma 4.1 with exact rational caps Mhigh = 37357/5000 (both runs) and Mstr,1 =
19419/10000, Mstr,2 = 3817/2000. Summing the final O(1/r) term of (8) globally across all
ordinary rows adds only
extrar :=

Mhigh D
< 10−14 ,
2(1 − xmax )rmin

eliminating the ≈ +2.7x2i overhead incurred by bounding 1/r ≤ xi .
Independently for each sender y, execute the following randomized trial:
• If y has no strong row, accept y without a representative.
• If y has at least two strong rows, reject y.
• If y has a unique strong row j, draw u1 ∈ Cj uniformly at random. If u1 is a target nonneighbor of y, select u := u1 . Otherwise, with probability α, draw u2 ∈ Cj independently
and uniformly: if u2 is a non-neighbor of y, select u := u2 , else reject. (With probability
1 − α after a neighbor u1 , reject immediately.) For a selected u, apply the two-clique filter:
reject if in any other ordinary row i ̸= j, deg(y, Ci ) + deg(u, Ci ) > Lr; otherwise accept y
with representative u.
Lemma 4.2 (Credit and acceptance lower bound). Before the two-clique filter, every sender
P
y satisfies P(y rejected) + t P(y accepted) ≤ high i qy,i , and every non-neighbor u ∈ Cj of a
unique-strong sender y is selected with probability at most J/r. Furthermore, letting Macc r be
the expected number of accepted senders (after the filter) and
λ :=

1
2
2 Mhigh − Mhigh + 1

1 − xmax

·

B
JY (A2 + 1/R)
 + extrar ,
+
K
K 2 min σ(L − σ), τ (L − τ )

we have
(1 − t)Macc ≥ ∆ − λ.

(9)

Proof. If y has no strong row, it is accepted with probability 1 and has at least one high row i with
P
qy,i > t. If y has at least two strong rows, it is rejected with probability 1 ≤ 2σ < strong j qy,j
since σ ≥ 1/2. If y has a unique strong row j, let q := qy,j = deg(y, Cj )/|Cj | > σ. Before
9


the filter, P(rej) = q(1 − α + αq) and P(acc) = (1 − q)(1 + αq). By the exact identity
Erdos617.redraw_credit_identity,
P(rej) + t P(acc) − q = (1 − q) t − α(1 − t)q


≤ (1 − q) t − α(1 − t)σ


= 0.

For any fixed non-neighbor u ∈ Cj , P(u selected) = (1 + αq)/|Cj | ≤ (1 + α)/((1 − xmax )r) = J/r.
For the two-clique filter at a foreign row i ̸= j, we have dy := deg(y, Ci )/r ≤ σ (uniqueness
of j) and du := deg(u, Ci )/r ≤ τ (pruning in Section 3). Whenever dy + du > L, we have
dy ∈ (L − τ, σ] and dy du ≥ dy (L − dy ) ≥ min(σ(L − σ), τ (L − τ )) by concavity of x(L − x).
By (4), since xi , xj ≤ A/s and 1/r ≤ 1/(Rs2 ), we have
X
u∈Cj


du ≤ r

1
+ xi xj
r


≤ r·

A2 + 1/R
A2 + 1/R
≤
r
·
.
s2
K2

Summing dy over all unique-strong senders y and all foreign rows i yields at most Y r (each sender
has a unique j, and each ordinary clique Ci has total external cut at most ℓi r2 ). Multiplying by
J/r, dividing by min(σ(L − σ), τ (L − τ )), and normalizing by r bounds the expected normalized
P
filter rejections by the middle term of λ. Summing (8) over all ordinary rows ( x2i ≤ B/K,
P
P
P
xi ≤ D) yields E[rej]/r +tMacc ≤ xi +λ. Subtracting from E[rej]/r +Macc = ∆+ xi +1/r
yields (9).
Form W by including G0 deterministically and independently thinning accepted senders with
a common probability pthin ∈ [0, 1]:
• Choice 1 (Oversample, parameters ℓ = 1): Assuming ∆ ≥ c, set z := tc − λ1 > 0.
By (9), Macc ≥ (∆ − λ1 )/(1 − t) = ∆ + (t∆ − λ1 )/(1 − t) > ∆ + z, so we can choose pthin
such that E|W | = (h + z)r.
• Choice 2 (Stability, parameters ℓ = 2): Using ∆ < c (proved by Choice 1), choose pthin
so that E|W | = (h − u)r is as close to hr as possible without exceeding it, where 0 ≤ u ≤ λ2
(if |G| ≥ hr, simply take W = G0 and u = 0). Then E|W \ G0 | ≤ ∆r < cr.
In both choices, |W \ G0 | is a sum of mutually independent {0, 1} indicators, so Var(|W |) =
Var(|W \ G0 |) ≤ E|W \ G0 |. In Choice 1, E|W \ G0 | = (∆ + z)r < (h + 1)r = sr; in Choice 2,
E|W \ G0 | < cr < sr. Thus Var(|W |) < sr in both choices.

5

The Repaired Conflict Graph

On the realized vertex set W , retain all original target edges and add new conflict edges between
distinct vertices y, y ′ ∈ W whenever:
(i) their representatives lie in the same ordinary row or are target-adjacent;
(ii) the representative of one is target-adjacent to the other vertex; or
(iii) their random arcs (defined below) intersect in some ordinary row i.
Define the load lyi of y ∈ W at ordinary row i as (deg(y, Ci ) + deg(uy , Ci ))/r if y has a
representative uy ∈
/ Ci , as deg(y, Ci )/r if y has no representative, and as 0 if y is represented
in Ci . By the two-clique filter and definition of G0 , 0 ≤ lyi ≤ L deterministically. For each
ordinary row i and each y ∈ W with lyi > ρ, assign a half-open arc of length lyi − ρ on a circle
of circumference L with independent uniform starting points.

10


Lemma 5.1 (Independence number and expected new-edge bound). The repaired graph on W
has independence number at most h = s − 1. Let P denote the expected number of newly added
edges divided by r2 . Define the deterministic quantities


1 
1 
E e(W, Ci ) ≤ ℓi ,
Fi := 2 E rep edges from j ̸= i to Ci ,
2
r
r
X
1
∥E∥2
Ni := #{unique-strong senders at i} ≤ Mstr xi , w := √ , T :=
Ni Ei .
r
2 ρ
i

Ei :=

Put bsame := (1−σ)(1+ασ)
, b := J + bsame , and
2σ
JMstr
e∗ := √
2 f

B 3/2
D
√
+
K
RK

!

2
J 2 Mstr
d∗ :=
2

,

B2
D2
+ 2
rmin K

!

.

Then

√
(w + e∗ )2
2Mstr f B
P ≤
+ bT + d∗ ,
T ≤
w.
(10)
L
K
Proof. Suppose W contained an independent set S0 of size s = h + 1 in the repaired graph.
By (i)–(ii), S0 together with its distinct-row representatives forms a target-independent set
covering at most s ordinary rows. In every unrepresented ordinary row i, the arcs of vertices
P
in S0 are pairwise disjoint on the circle of circumference L, so y∈S0 lyi ≤ sρ + L = f + L.
Thus at least (1 − xmax − f − L)r > mord r vertices of Ci are non-adjacent to S0 and all its
representatives. Lemma 2.3 completes the remaining rows to a target-independent set of size
r + 1, a contradiction.
p
√
For
the
second
inequality
in
(10),
Cauchy–Schwarz
gives
T
≤
M
Σ
∥E∥
≤
M
B/s ·
str
2
2
str
p
√
2 f /s w ≤ (2Mstr f B/K) w.
For the first inequality in (10), we bound each source of new edges:
• Intersecting arcs: By (4), Fi ≤ J j̸=i Nj (1/r + xi xj ) ≤ JMstr (D/r + Σ2 xi ). Since the
√
√
constant vector D/r over < r rows has ℓ2 -norm at most D/ r ≤ D/( R s) and ∥(Σ2 xi )∥2 =
p
√
√
3/2
Σ2 ≤ B 3/2 /s3/2 , dividing by 2 ρ = 2 f /s gives ∥F ∥2 /(2 ρ) ≤ e∗ . In a fixed row i, let
P
Iyi := 1{y∈W, lyi >ρ} and ayi := (lyi − ρ)+ 1{y∈W } , and write ni := r−1 y E[Iyi ]. For two
distinct vertices y ̸= y ′ with Iyi = Iy′ i = 1, their random arcs of lengths ayi , ay′ i on the circle
of circumference L intersect with conditional probability at most (ayi + ay′ i )/L. Summing
over unordered pairs {y, y ′ } gives the exact ordered-pair rewrite
P

X
{y,y ′ }

Iyi Iy′ i

ayi + ay′ i
1 X
=
Iyi ay′ i .
L
L y̸=y′

Because the sampling choices (inclusion in W and representative selection) of distinct vertices
y ̸= y ′ are mutually independent, E[Iyi ay′ i ] = E[Iyi ]E[ay′ i ]. Including the nonnegative diagonal
P
P
terms E[Iyi ]E[ayi ] ≥ 0 and noting that y E[ayi ] = y E[(lyi − ρ)Iyi ] ≤ r(Ei + Fi − ρni )
yields expected normalized arc conflicts in row i at most
!



X
X
1
(Ei + Fi )2
ni (Ei + Fi − ρni )


′
E[I
]
E[a
]
≤
≤
,
yi
yi
r2 L y
L
4ρL
y′

where the last step is Erdos617.arc_quadratic_completion. Summing over all ordinary rows
P
i and applying Minkowski’s triangle inequality ∥E + F ∥2 ≤ ∥E∥2 + ∥F ∥2 gives i (Ei +
Fi )2 /(4ρL) = ∥E + F ∥22 /(4ρL) ≤ (w + e∗ )2 /L.
• Representatives hitting other vertices of W : For each unique-strong sender y at row i and
each u ∈ Ci , u is chosen with probability at most J/r independently of the inclusion of all
other vertices y ′ ∈ W . Summing over edges from u to W \ {y} and over the Ni r senders
yields expected normalized cost at most JT .
11


• Same-row representatives: Let mi r be the expected number of accepted senders represented in
Ci . For each unique-strong sender y at i, its acceptance probability is at most (1−qy )(1+αqy ).
d
Since dq
[(1 − q)(1 + αq)] = α − 1 − 2αq < 0 for q ≥ 0 (as α ≤ 1), this is maximized at qy = σ,
giving mi ≤ (1 − σ)(1 + ασ)Ni . Meanwhile, every accepted sender represented in Ci has
deg(y, Ci ) > σr, so σmi ≤ Ei . Hence the expected normalized same-row conflict count is at
P
most i m2i /2 ≤ bsame T .
• Adjacent representatives across distinct rows: By (4) and independence, this contributes at
P
2 (D 2 /r + Σ2 ) ≤ d .
most J 2 i<j Ni Nj (1/r + xi xj ) ≤ 21 J 2 Mstr
∗
2
Summing these four bounds yields (10).

6

Signed Count, Turán-Residual Cancellation, and Two-Case
Stability

For each outcome of the repaired graph on W , apply Lemma 2.1 with p = h and d = r (valid by
Lemma 5.1) to obtain parts R1 , . . . , Rh , and define the nonnegative random variable


Z :=



h
X

1 
(|Rj | − r)2 + XW  ,
r2 j=1

where XW counts crossing edges in the repaired graph on W . Put v := hr − |W |, and for
P
any subset I of ordinary cliques set H := h + |I|, DI := i∈I xi , and l := v + rDI , so
S
|W ∪ i∈I Ci | = Hr − l.
S
Let U := W ∪ i∈I Ci , a disjoint union of N := Hr − l vertices, so twice the total number of
edges on U across all r colors equals N (N − 1) = (Hr − l)(Hr − l − 1). We bound twice the
edge count of each color on U from below:
• Non-target colors (r − 1 of them): Each non-target color has independence number at most
r on U . Applying (2) with p = r and d = H (so N − pd = −l) gives twice its edge count
at least rH(H − 1) − 2(H − 1)l when l ≥ 0 (N ≤ Hr) and at least rH(H − 1) − 2Hl when
l < 0 (N > Hr).
• Target edges inside W : By Lemma 2.1 with p = h, d = r, and |W | = hr − v, the repaired
graph has doubled edge count at least hr(r − 1) − (2r − 1)v + r2 Z. Subtracting twice the P0
newly added edges leaves at least hr(r − 1) − (2r − 1)v + r2 Z − 2P0 original target doubled
edges inside W .
• Target edges inside i∈I Ci : Each tested clique Ci (i ∈ I, of which there are H − h) has size
r(1 − xi ), contributing r(1 − xi )(r(1 − xi ) − 1) = r(r − 1) − (2r − 1)rxi + r2 x2i . Summing
over i ∈ I and dropping any target edges between distinct tested cliques yields at least
P
(H − h)r(r − 1) − (2r − 1)rDI + r2 i∈I x2i .
S

Since the remaining target edges on U include all e(W, Ci ) edges between W and Ci (i ∈ I),
subtracting the three lower bounds from (Hr − l)(Hr − l − 1) and rearranging via the exact
polynomial identities Erdos617.signed_count_nonneg and Erdos617.signed_count_neg yields
−2(H − 1)l
2(r − H)l

(

2

X

e(W, Ci ) + r Z ≤ 2P0 + rH(H − 1) + l − r
2

2

i∈I

2

X
i∈I

x2i +

l ≥ 0,
l < 0.

(11)

Since 1 ≤ H ≤ r, the piecewise final term is always ≤ 0, and is also always ≤ 2(r − H)l for both
signs of l.
Lemma 6.1 (Exact Turán-residual cancellation and Choice 1/Choice 2 bounds).
12


(a) In Choice 1, taking I = ∅ in (11) yields


P ≥

1
1−
RK


z−

z2
1
−
=: Prhs .
2
2R

(12)

i
(b) Independently of W , include each ordinary row i in I with probability πi := aE
4ρ + bNi < 1.
Put

aY
bMstr D
C :=
+
,
4f
K
Then

P

s

g := a

πi ≤ Cs, µD := E[DI ] =
aw2 + bT +

P

B
,
4f

η :=

(1 + C)2
,
2R

d0,base :=

bMstr B
.
K

πi xi ≤ gw + d0,base , and

2
E[Z]
1
≤ P + η + µD + E[v]/r .
2
2

(13)

Proof. (a) With I = ∅, H = h = s − 1 and l = v, with E[v] = −zr and Var(v) < sr. Keeping
2(r − h)v for either sign of v and dividing by 2r2 gives 0 ≤ P + (rh(h − 1) + Var(v))/(2r2 ) +
z 2 /2 − (1 − h/r)z. Since h(h − 1) + s = (s − 1)(s − 2) + s = s2 − 2s + 2 < s2 (for s ≥ 2) and
h/r < s/(Rs2 ) ≤ 1/(RK), we get (12).
P
bMstr A
(b) Check πi ≤ aA
< 1 (verified for both runs). Since πi ≤ Cs and Var(|I|) =
4f +
K
P
πi (1 − πi ) ≤ E|I|, we compute
E[H(H − 1)] +

Var(v)
< (h + E|I|)2 + Var(|I|) − (h + E|I|) + s
r
2
≤ (1 + C)s − 1 + 1 ≤ (1 + C)2 s2 ,

where the final inequality is Erdos617.turan_residual_cancellation. Dividing by 2r2 gives at
most (1 + C)2 s2 /(2r) ≤ (1 + C)2 /(2R) = η. Next, because W and I are independent,
"

#
2

E l −r

2

X

x2i


= Var(v) + r2 (µD + E[v]/r)2 + r2 Var(DI ) −

X

πi x2i


i

i∈I

≤ Var(v) + r2 (µD + E[v]/r)2 ,
since Var(DI ) = πi (1√
− πi )x2i ≤ πi x2i . Finally, πi Ei = aw2 + bT and Cauchy–Schwarz
P
a
gives
πi xi ≤ 4ρ
∥E∥2 Σ2 + bMstr Σ2 ≤ gw + d0,base . Dividing (11) by 2r2 (dropping the
nonpositive final term) yields (13).
P

P

P

Proposition 6.2 (Choice 1 contradiction and Choice 2 stability bound). We have ∆ < c =
89/1000. Consequently, Choice 2 produces a random repaired graph on W with E|W \ G0 | < cr
and E[Z] ≤ EZ < 0.001645.
Proof. Choice 1: Suppose ∆ ≥ c. Here E[v]/r = −z. Substitute (10) into (13) (bT cancels
identically) and split according to the sign of µD − z:
• Case A (µD ≤ z): Then (µD − z)2 /2 ≤ z 2 /2, yielding 0 ≤ −mA w2 + jA w + kA with
mA = a1 − 1/L1 , jA = 2e∗,1 /L1 , and kA = η1 + d∗,1 + e2∗,1 /L1 + z 2 /2.
• Case B (µD > z): Then 0 < µD − z ≤ g1 w + d0,B where d0,B := d0,base,1 − z, yielding
0 ≤ −mB w2 + jB w + kB with mB = a1 − 1/L1 − g12 /2, kB = η1 + d∗,1 + e2∗,1 /L1 + d20,B /2,
and jB = 2e∗,1 /L1 + g1 d0,B (bounded above using g1,lb d0,B since d0,B < 0).
At w0 := 159/2500, both quadratics are strictly negative and strictly decreasing (2mA w0 > jA
and 2mB w0 > jB ), forcing w < w0 in both cases. Substituting w < w0 into (10) yields
P < (w0 + e∗,1 )2 /L1 + b1 Tcoef,1 w0 + d∗,1 < 0.00791 < 0.00799 < Prhs (verified in Erdos617.
choice1_contradiction_valid), contradicting (12). Hence ∆ < c.
Choice 2: Here E[v]/r = u ∈ [0, λ2 ], so 0 ≤ µD + u ≤ g2 w + d0,2 with d0,2 := d0,base,2 + λ2 .
Substituting (10) into (13) yields E[Z]/2 ≤ −m2 w2 + j2 w + k0,2 ≤ k0,2 + j22 /(4m2 ), hence
E[Z] ≤ EZ := 2(k0,2 + j22 /(4m2 )) < 0.001645.
13


7

Chebyshev–Markov Decoupling, Exact e3 Bound, and Simultaneous Extension

Fix a deterministic tie-breaking rule for the greedy partition {Rj } of Choice 2, and set εδ := 10−4 ,
βZ := 1001/1000, and pa := po := 1/6.
Lemma 7.1 (Chebyshev–Markov decoupling). There exists a realization ω of Choice 2 simultaneously satisfying
|W \ G0 |
≤ c + εδ
r

V + X = Z ≤ Z0 := βZ EZ ,

and

where X := XW /r2 and V := Z − X = r−2

2
j=1 (|Rj | − r) .

Ph

Proof. Since |W \ G0 | is a sum of independent {0, 1} random variables with E|W \ G0 | < cr and
hence Var(|W \ G0 |) < cr, Chebyshev’s inequality gives P(|W \ G0 | > (c + εδ )r) ≤ c/(ε2δ r). By
Markov’s inequality on Z ≥ 0, P(Z > βZ EZ ) ≤ E[Z]/(βZ EZ ) ≤ 1/βZ . Since c/(ε2δ rmin )+1/βZ <
1 (verified in Erdos617.section6_chebyshev_and_intervals_valid), a realization ω avoiding both
bad events exists.
√
√
Fix such an outcome ω, and write u := V ≥ 0. Then u ≤ Z0 ≤ umax := 203/5000 and
0 ≤ X ≤ Z0 − u2 . Restrict each part Rj to G0 , and iteratively prune vertices whose current
total original target degree into the other restricted parts exceeds pa r = r/6. At most (X/pa )r
vertices are pruned in total, and the surviving parts—called auxiliary
rows—have at most Xr2
√
original target crossing edges among them. Since |Rj | ≥ r − V r for every j, every auxiliary
row has fractional deficit at most
ea (ω) := c + εδ + u +

X
Z0 − u2
≤ c + εδ + u +
.
pa
pa

Because 2umax < pa = 1/6, the exact identity
!

Z0 − u22
Z0 − u21
u2 +
− u1 +
pa
pa

!

u1 + u2
= (u2 −u1 ) 1 −
pa


≥ 0

(0 ≤ u1 ≤ u2 ≤ umax )

(proved in Lean 4 as Erdos617.vx_monotone_le) shows that u 7→ u+(Z0 −u2 )/pa is nondecreasing
on [0, umax ]; in particular ea (ω) ≤ c + εδ + umax =: ea,max < 0.1297. Every auxiliary vertex
belongs to G0 , hence has degree at most tr into each ordinary clique.
Trim every ordinary clique Ci by deleting vertices with total original target degree exceeding
po r = r/6 outside Ci . Since the external cut of Ci is at most ℓi r2 ≤ xmax r2 , each trimmed
ordinary clique retains at least (1 − eo )r vertices where eo := (1 + 1/po )xmax = 7xmax < 0.00296.
Lemma 7.2 (Exact e3 load bound). Let U1 , . . . , Uh be independent random variables taking
P
values in [0, t], with µ := hj=1 E[Uj ]. For any threshold v ∈ (2t, 3t],


P

h
X



Uj ≥ v  ≤

j=1

µ3
.
6t2 (v − 2t)

Proof. Let e3 (U ) := 1≤a<b<c≤h Ua Ub Uc . By independence and nonnegativity, E[e3 (U )] =
E[Ua ]E[Ub ]E[Uc ] ≤ µ3 /6. We claim that deterministically, whenever U1 , . . . , Uh ∈ [0, t]
a<b<cP
satisfy Uj ≥ v, we have e3 (U ) ≥ t2 (v − 2t). Decreasing coordinates only decreases e3 (U ), so
P
P
we may assume
Uj = v. On the compact polytope {U ∈ [0, t]h :
Uj = v}, e3 attains a
minimum. If two coordinates satisfy 0 < Ua ≤ Ub < t, put δ := min(Ua , t − Ub ) > 0 and replace
(Ua , Ub ) by (Ua − δ, Ub + δ). By the exact compression identity Erdos617.e3_two_swap_identity,
P

P

e3 (U ′ ) − e3 (U ) = −δ(Ub − Ua + δ)

X
c̸=a,b

14

Uc < 0,


because c̸=a,b Uc = v − Ua − Ub > 2t − 2t = 0. Hence at a minimizer at most one coordinate
lies in (0, t). Since 2t < v ≤ 3t, the minimizer has exactly two coordinates equal to t, one equal
to v − 2t, and the rest 0, where e3 = t2 (v − 2t) (for the 3-variable case see also Erdos617.e3_
three_var_lower_bound). Applying Markov’s inequality to e3 (U ) yields the lemma.
P

Now define the adaptive auxiliary threshold and available fraction for our fixed outcome ω:
qa :=

1
,
50000

θa (ω) :=

1 1
+ ea (ω)+qa ,
3 2

aux(ω) := 1−ea (ω)−2θa (ω) =

1
−2ea (ω)−2qa .
3

Set load := 57/200 = 0.285 ∈ (2t, 3t].
Proposition 7.3 (Simultaneous extension and clique recovery). Suppose pairwise targetindependent vertices are prescribed outside a specified collection of remaining auxiliary and
trimmed ordinary rows, leaving at least aux(ω)r compatible vertices in each requested auxiliary
row and at least (load + mord )r in each requested trimmed ordinary row. Then the prescribed
set extends to a target-independent transversal across all requested rows. In particular, every
auxiliary row is an original target clique.
Proof. Choose one vertex independently and uniformly from each requested auxiliary list. The
expected number of original target conflicts among these choices is at most X/aux(ω)2 . For each
requested trimmed ordinary row i, let Uj ∈ [0, t] be the normalized degree into Ci of the choice
P
from auxiliary row j, so µi := j E[Uj ] ≤ ℓi /aux(ω). Summing Lemma 7.2 over all requested
P 3
P
ordinary rows and using
µi ≤ (max µi )2 µi ≤ Y x2max /aux(ω)3 , the union bound for an
auxiliary conflict or any ordinary row receiving load ≥ load is at most
X
Cload
+
,
2
aux(ω)
aux(ω)3

Cload :=

Y x2max
.
6t2 (load − 2t)

k
umax ). If u ∈ [uk , uk+1 ], then
Partition [0, umax ] into 16 equal subintervals [uk , uk+1 ] (uk = 16
2
2
X ≤ Z0 − uk and, by the monotonicity of u 7→ u + (Z0 − u )/pa , we have ea (ω) ≤ ea,hi (uk+1 ) :=
c + εδ + uk+1 + (Z0 − u2k+1 )/pa , so aux(ω) ≥ auxhi (uk+1 ) := 13 − 2ea,hi (uk+1 ) − 2qa > 0. In all
16 subintervals,
max(0, Z0 − u2k )
Cload
+
< 0.9837 < 1
2
auxhi (uk+1 )
auxhi (uk+1 )3

(verified in Erdos617.section6_chebyshev_and_intervals_valid). Thus a valid auxiliary selection exists, leaving at least mord r compatible vertices in every requested ordinary row, which
Lemma 2.3 completes.
If an auxiliary row contained two target-nonadjacent vertices, prescribing them and requesting
all other rows leaves at least (1 − ea (ω) − 2pa )r ≥ (1 − ea (ω) − 2θa (ω))r = aux(ω)r compatible
vertices in every other auxiliary row (since 2pa = 1/3 < θa (ω)) and at least (1 − eo − 2t)r ≥
(load + mord )r in every trimmed ordinary row, yielding r + 1 target-independent vertices, a
contradiction. Hence every auxiliary row is an original target clique.

8

Finishing via Adaptive Three-Case Clique Pricing

We now possess r disjoint original target cliques: the h auxiliary rows (deficit cap ea := ea (ω) ≤
ea,max ) and the r − h trimmed ordinary rows (deficit cap eo = 7xmax ). Redefine exterior to mean
outside these r cliques. Set
θo :=

67
,
200

ko :=

101
,
200

1
ka := ,
2

q :=

1
,
100000

1
and recall θa = 13 + 12 ea + qa with qa = 50000
. Call an exterior attachment to row i large if its
degree into row i exceeds θi r (θi ∈ {θa , θo }).

15


Proposition 7.3 applies whenever we prescribe either (a) two target-independent exterior
vertices, or (b) one exterior vertex and up to two mutually compatible row representatives
independent of it, provided all prescribed exterior attachments to requested rows are non-large
and rows hosting prescribed representatives are omitted. Indeed:
• In each requested auxiliary row, the available fraction is at least 1 − ea − max(2θa , θa +
2pa , θa + 2po ) = 1 − ea − 2θa = aux(ω), since 2pa = 2po = 13 < θa .
• In each requested trimmed ordinary row, the available fraction is at least 1−eo −max(2θo , θo +
2t, θo + 2po ) = 1 − eo − 2θo ≥ load + mord , since 2t = 0.27 < θo and 2po = 31 < θo .
By Proposition 7.3, every exterior vertex has at least one large row; every exterior vertex
with a unique large row must be adjacent to all of that row; and any two vertices assigned
to the same unique large row must be adjacent. Enlarge each clique by its uniquely assigned
exterior vertices. Let P1 be the number of remaining exterior vertices and di ≥ 0 the enlarged
deficit of row i (nonnegative since no target clique exceeds r). Counting all r2 + 1 vertices
P
gives ri=1 di = P1 − 1, hence P1 ≥ 1. Every remaining exterior vertex has at least two large
attachments to the old (pre-enlargement) rows.
Assign to each large incidence (y, i) the net value deg(y, Ciold ) − (ki di + qr).
Lemma 8.1 (Row arrival bound and net exterior contribution). In every row i, the sum of
net values over all large arrivals from the P1 remaining exterior vertices is at most (r − 1)di .
Moreover, every remaining exterior vertex contributes strictly more than r in total net value.
Proof. Fix row i of type τi ∈ {a, o} with enlarged deficit d = di ≤ eτi r, and let n count
its large remaining arrivals. We claim n < n0 := ⌊2((1 + ki )d + qr)⌋. Note n0 > 0 since
2qr ≥ 2 · 10−5 · 254 > 1, and n0 ≥ 2(1 + ki )d. If n ≥ n0 , applying (3) to n0 arrivals and the
enlarged clique (which contains Ciold ) would give
(r − 1)d ≥ n0


n0 + 1
θi r + d −
2


1
≥ n0 r θi − ki eτi − q −
.
2r


1
For auxiliary rows, 2(1+ka )(θa −ka ea −q−1/(2r)) = 3( 13 +qa −q− 2r
) > 1 since qa > q+1/(2rmin );
for ordinary rows, 2(1+ko )(θo −ko eo −q−1/(2rmin )) > 1 (verified in Erdos617.section7_pricing_
valid). Since n0 ≥ 2(1 + ki )d and n0 > 0, this yields (r − 1)d > rd, impossible even at d = 0.
Hence n ≤ n0 − 1, so (n + 1)/2 − d ≤ ki d + qr, and (3) bounds the sum of net values in row i by
(r − 1)di .
Next, every large arrival pays strictly more than r/3 net: for auxiliary rows, θa − ka ea − q =
1
1
1
3 + (qa − q) > 3 ; for ordinary rows, θo − ko eo − q > 3 . Thus any remaining vertex with at least
three large rows contributes strictly more than r net.
Finally, suppose a remaining vertex y has exactly two large rows i, j of types (τi , τj ) and
net total at most r. Then its two old degrees satisfy deg(y, Ciold ) + deg(y, Cjold ) ≤ (1 + ki eτi +
kj eτj + 2q)r. Since deg(y, Cjold ) > θj r, the fraction of target non-neighbors of y in Ciold (size
≥ (1 − eτi )r) is at least
νi|j := θj − eτi − ki eτi − kj eτj − 2q,

and symmetrically νj|i := θi − eτj − ki eτi − kj eτj − 2q in Cjold . Using θa = 13 + 12 ea + qa and
ka = 12 , notice that in all three type pairs (ord–ord, ord–aux, aux–aux):
ord–ord: νo|o = θo − (1 + 2ko )eo − 2q,
ord–aux: νo|a = 31 + qa − (1 + ko )eo − 2q,
aux–aux:

νa|o = θo − 32 ea − ko eo − 2q,

νa|a = 13 + qa − 32 ea − 2q.

Every factor is nonincreasing in ea , while the two-clique cut threshold eτi eτj + 1/rmin from (4) is
nondecreasing in ea . At the worst case ea = ea,max , all three pairs satisfy νi|j > 0, νj|i > 0, and
16


νi|j νj|i > eτi eτj + 1/rmin (verified in Erdos617.section7_pricing_valid). Hence Ciold and Cjold
contain a pair of non-neighbors of y that are non-adjacent to each other. Prescribing y together
with this compatible pair and extending across all remaining rows by Proposition 7.3 yields r + 1
target-independent vertices, a contradiction.
Proof of Theorem 1.1. Summing the net values of all large incidences first over the P1 ≥ 1
remaining exterior vertices and then over the r rows via Lemma 8.1 gives
rP1 < (r − 1)

r
X

di = (r − 1)(P1 − 1),

i=1

contradicting Erdos617.pricing_contradiction (r ≥ 1, P1 ≥ 1 =⇒ ¬(rP1 < (r − 1)(P1 −
1))).

9

Exact Certificate Summary and Quadruple Verification

Table 2 summarizes the primary exact rational constants of our r ≥ 254 certificate (certificates/
cutoff_cert.json), verified identically across four independent layers:
Table 2: Exact rational parameters and verified safety margins of the r ≥ 254 cutoff certificate.
Block
Global scale
Sec. 3 width
Shared
Choice 1
Choice 2
Secs. 7–8

Exact rational parameters

Verified margin
54

R = 30500, K = 1600, S = 768000, rmin = 2
493
29
, A = 27
, B = 100
, e0,max = 361, ulo =
τ = 1000
40
133
2661
, uhi = 10000
500
27
89
411
t = 200
, c = 1000
, mord = 10000
, Mhigh = 37357
5000
17
533
103
159
f1 = 40
, L1 = 1000
, a1 = 251
,
σ
1 = 200 , w0 = 2500
100
211
67
249
131
203
f2 = 500 , L2 = 125 , a2 = 100 , σ2 = 250 , umax = 5000
1
67
101
57
pa = po = 6 , θo = 200 , ko = 200 , load = 200 , nint =
16

RS 2 /254 ≈ 0.99863
ln(480)lb − widthub > 0.0302
m2ord > 4A/K
Prhs − Pub > 8.6 × 10−5
EZ < 0.001645
maxk badk < 0.9837 < 1

1. AST-pure zero-float Python verifier (python/verify_zero_float.py): Verified via
ast.parse to contain (0, 0, 0) floating-point literals, float() calls, and floating-point library
imports. Uses exact fractions.Fraction and integer arithmetic to verify all 9 multivariate
polynomial identities by exact integer-grid interpolation, all rational logarithm lower bounds
via range reduction to [3/4, 3/2) and 8-term 2 arctanh series (using the upper geometric tail
for k < 0 so the bound is strictly conservative for both signs of k), all square-root enclosures,
all Sections 3–8 inequalities, and RS 2 ≤ 254 .
2. Test and negative-control suite (tests/test_verify.py): Passes 21/21 tests under
pytest -W error, including 16 negative-control mutations confirming every critical parameter/inequality is actively enforced, plus a mechanical 1:1 constant-parity check between
cutoff_cert.json and Certificate.lean.
3. 50-digit high-precision audit (python/hp_check.py): Independently checks all exact
√
rational ln and · enclosures against 50-digit mpmath values and audits the continuous
Section 3 width-saving minimum across 2000 grid points (mincont ≈ 0.555408 > 0.555032 =
savinglb ).
4. Standalone pure-Init Lean 4.36.0 formalization (lean/): Compiles with
-DwarningAsError=true and zero external dependencies (zero Mathlib). Erdos617/Rat.lean
implements constructive exact rationals and ratLnLb; Erdos617/PolyIdentities.lean
formally proves 15 universal symbolic theorems over Z and arbitrary List Int (Equations (1)–(8), redraw credit, arc quadratic completion, signed count (11) for both
17


signs, Turán-residual cancellation, e3 compression and 3-variable lower bound, (V, X)
monotonicity, and the Section 8 pricing contradiction); Erdos617/Combinatorics.lean
formally proves 4 inductive combinatorial theorems (the independent transversal recurrence transversal_step_ratio and all-k positivity theorem transversal_positive_all,
the global row-net sum bound row_net_sum_le, and the arbitrary-list double-counting
contradiction section7_double_count_contradiction); Erdos617/Certificate.lean certifies
all 8 modular numerical blocks inside the Lean kernel via decide (zero native_decide).
Erdos617/AuditAxioms.lean confirms that all 27 theorems depend at most on [propext,
Quot.sound] (with cutoff_scale_bound axiom-free), with zero sorryAx and zero
Classical.choice.
Remark 9.1 (Transparent scope of formalization and self-containedness). The Lean 4.36.0
development formally verifies the complete algebraic core (15 universal identities and inequalities),
4 inductive combinatorial theorems (including Lemma 2.3’s positivity recurrence and Section 8’s
double-counting contradiction), and the entire exact rational cutoff certificate (RS 2 ≤ 254
and every scalar/subinterval inequality of Sections 3–8). The finite-graph reductions, the
external weighted independent transversal theorem of Graf–Harris–Haxell [3, Theorem 7], and
the probabilistic expectation, Markov, and Chebyshev steps are proved self-containedly in
Sections 2–8 and have not been formalized in Lean 4. All mathematical dependencies external
to this manuscript are standard published or arXiv results ([1, 2, 3]).
Remark 9.2 (Heuristic limits of the r ≥ Rs2 framework; not used in the proof). The following
comments are heuristic. They are offered as a conjectural envelope, not as a sharpness or
optimality statement, and nothing in the proof of Theorem 1.1 depends on them.
(a) Quadratic scale. In the signed count (11), the Turán residual satisfies E[rH(H−1)]+Var(v) <
r(1 + C)2 s2 (Lemma 6.1). After normalization by r2 it contributes (1 + C)2 s2 /r, which
is O(1/R) precisely when r ≥ Rs2 . This is what forces a hypothesis of that form. Since
s ≥ K is produced by the width selection of Theorem 3.1 with s < S, the cutoff of this
architecture is governed by RS 2 .
(b) Arc-conflict step. In Lemma 5.1, the last inequality ni (Ei + Fi − ρni )/L ≤ (Ei + Fi )2 /(4ρL)
is the exact maximum over ni of the concave quadratic on the left. It is attained at
ni = (Ei + Fi )/(2ρ), so this completion step loses nothing by itself. We do not claim that
the preceding union bound over pairwise arc intersections is tight for actual colorings.
(c) Thin margins. Several certificate inequalities hold with very small slack, for instance the
arrival-cap condition (7) for high arrivals at a ratio of about 1.00002 and πi < 1 at about
0.998 (Section 6, Choice 1). This suggests that re-tuning the present parameter template
alone can yield only modest further gains.
We therefore expect, but do not prove, that cutoffs substantially below 254 will require a
structural idea beyond independent random circle arcs and quadratic signed counts.

References
[1] P. Erdős and A. Gyárfás, Split and balanced colorings of complete graphs, Discrete Mathematics 200 (1999), 79–86.
[2] Z. Füredi, A proof of the stability of extremal graphs, Simonovits’ stability from Szemerédi’s
regularity, Journal of Combinatorial Theory, Series B 115 (2015), 66–71.
[3] A. Graf, D. G. Harris, and P. Haxell, Algorithms for weighted independent transversals and
strong coloring, arXiv:1907.00033 (2019).
18


[4] R. Sneiderman and GPT-6.2 Astra, Effective cutoff 2143 for Erdős Problem #617, https://
github.com/Robby955/erdos-617-fixed-cases/releases/tag/cutoff-2026-11-27 (27
November 2026).
[5] R. Iqbal (@abdulrahimiqbal), Cutoff R ≤ 2112 for the Erdős–Gyárfás balanced-coloring
conjecture (Erdős Problem #617): standalone zero-import Lean 4.36.0 proof, proof note
and exact-rational verifier, 10 December 2026. Pinned bundle https://github.com/
abdulrahimiqbal/rsi-library/tree/4596e7895b657ef967ebcfa3a6d30c9ba6c48dbd/
examples/erdos617_cutoff112 (as recorded in [7]; the repository was not publicly
reachable on 12 December 2026).
[6] Milo (@milo417), Recovering cliques from a repaired graph in the balanced-coloring problem (cutoff 260 ), https://github.com/milo417/optimizationproblems-certificates/
tree/ab671374ef4ca9cd3ba1b656812127d706e62794/c101a (11 December 2026; bundle at
commit ab67137).
[7] T. Tao et al., Optimization Problems: Constant 101a (Erdős–Gyárfás #617 cutoff), https:
//github.com/teorth/optimizationproblems (accessed 12 December 2026).

19
