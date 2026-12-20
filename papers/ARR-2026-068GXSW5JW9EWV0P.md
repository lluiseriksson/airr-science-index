# Proving Kislitsyn's Exact 1/3-2/3 Conjecture Across Eight of Eleven Width-3 Regimes and Breaking the 31/100 Barrier via the c_1-Blocking Dichotomy and Telescoping MTP2 Conservation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-068GXSW5JW9EWV0P/](https://airr.science/papers/ARR-2026-068GXSW5JW9EWV0P/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-068GXSW5JW9EWV0P/ARR-2026-068GXSW5JW9EWV0P-v1.pdf](https://airr.science/papers/ARR-2026-068GXSW5JW9EWV0P/ARR-2026-068GXSW5JW9EWV0P-v1.pdf)
- **AIRR Identifier:** `ARR-2026-068GXSW5JW9EWV0P` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Order Theory, Discrete Mathematics
- **Keywords:** Kislitsyn 1/3-2/3 conjecture, width-3 posets, linear extensions, MTP2 log-supermodularity, c1-blocking dichotomy, Farkas-Bernstein Positivstellensatz, exact BSPTree certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.42/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026068gxsw5jw9ewv0p.v1](https://n2t.net/ark:/77985/a1arr2026068gxsw5jw9ewv0p.v1)

## How to Cite

> Lluis Eriksson (2026). Proving Kislitsyn's Exact 1/3-2/3 Conjecture Across Eight of Eleven Width-3 Regimes and Breaking the 31/100 Barrier via the c_1-Blocking Dichotomy and Telescoping MTP2 Conservation. AIRR.SCIENCE, ARR-2026-068GXSW5JW9EWV0P (v1). https://airr.science/papers/ARR-2026-068GXSW5JW9EWV0P/

```bibtex
@article{arr_2026_068gxsw5jw9ewv0p,
  author  = {Lluis Eriksson},
  title   = {{Proving Kislitsyn's Exact 1/3-2/3 Conjecture Across Eight of Eleven Width-3 Regimes and Breaking the 31/100 Barrier via the c_1-Blocking Dichotomy and Telescoping MTP2 Conservation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-068GXSW5JW9EWV0P (v1)},
  url     = {https://airr.science/papers/ARR-2026-068GXSW5JW9EWV0P/},
}
```

## Abstract

Let P be a finite partially ordered set that is not a chain, and let delta(P) = max_{x || y} min(Pr(x < y), Pr(y < x)) be its optimal comparison balance over uniformly random linear extensions. Kislitsyn's 1/3-2/3 conjecture (1968), independently posed by Fredman (1976) and Linial (1984), asserts that delta(P) >= 1/3 for every finite non-chain poset. While Linial proved the conjecture for width-2 posets in 1984, the unconditional floor for width-3 posets stood for 31 years at the Brightwell-Felsner-Trotter bound (5-sqrt(5))/10 ~= 0.2763932 (1995), before recent prefix-geometry analyses advanced it to 0.29816 and 15221/50000 = 0.30442 (hitting an exact degree-9 algebraic wall at delta_geom* ~= 0.3044287). We establish three unconditional advances: (1) Theorem 1.1 proves exact delta(P) >= 1/3 across 8 of the 11 exhaustive width-3 structural regimes (all chain-length tails r >= 4, r' >= 4, r_c >= 4, the chain-stem case P \ U(c_0), S2, S3, S4, S6, S7, S8b, S9, S10, and blocked multi-stem S5 for s >= 2); (2) Theorem 1.2 proves delta(P) > 8/25 = 0.32 (within 1/75 of 1/3) on S1 and S8a, plus a one-line exact 1/3 proof on S1 whenever u_c = u_{c_1}^* = 0; (3) Theorem 1.3 proves delta(P) > 31/100 = 0.31 unconditionally for every finite non-chain poset of width <= 3, shattering the degree-9 wall by > +0.00557 and closing > 59.0% of the 31-year BFT gap to 1/3. All 48 algebraic and tree-soundness pillars are formalized in pure Init-only Lean 4.36.0 (0 sorryAx, 0 grind), all 28 recursive Farkas-Bernstein BSPTree certificates (687 leaves, 383 Farkas, 1,042,052 strictly positive integer Bernstein coefficients) are independently re-verified from scratch by a self-AST-audited pure-stdlib zero-float Python verifier, and audited against 69 adversarial pytest checks plus an exact 3D-DP audit of 200 width-3 posets and explicit 14- and 23-element regression posets with zero violations.

## Full Text

AIRR.SCIENCE · ARR-2026-068GXSW5JW9EWV0P v1 [Combinatorics] 13 Dec 2026

Proving Kislitsyn’s Exact 1/3–2/3 Conjecture Across
Eight of Eleven Width-3 Regimes and Breaking the
31/100 Barrier via the c1-Blocking Dichotomy and
Telescoping MTP2 Conservation
Lluis Eriksson
Independent Researcher, Sovereign AIRR Frontier Program
airr.science

December 2026

Abstract
Let P be a finite partially ordered set that is not a chain, and let δ(P ) = maxx∥y min(Pr(x ≺
y), Pr(y ≺ x)) be its optimal comparison balance over uniformly random linear extensions.
Kislitsyn’s 1/3–2/3 conjecture (1968), independently posed by Fredman (1976) and Linial (1984),
asserts that δ(P ) ≥ 1/3 for every finite non-chain poset. While Linial proved the conjecture for
posets of width 2 in 1984, the unconditional floor √
for width-3 posets stood for thirty-one years at
the general Brightwell–Felsner–Trotter bound (5− 5)/10 ≈ 0.2763932 (1995), before recent prefixgeometry and second-layer MTP2 analyses advanced it to 0.29816 and 15221/50000 = 0.30442
∗
(hitting an exact degree-9 algebraic wall at δgeom
≈ 0.3044287).
We establish three unconditional advances that isolate the remaining obstruction to Kislitsyn’s
conjecture in width 3 to a tiny fraction of parameter space. First (Theorem 1.1), we prove
the exact conjecture δ(P ) ≥ 1/3 across eight of the eleven exhaustive width-3 structural
regimes—including all chain-length tails r ≥ 4, r′ ≥ 4, and rc ≥ 4 via closed-form identities,
the chain-stem case P \ U (c0 ) via a three-line adjacent-swap injection, the stemmed regimes
rc ∈ {1, 2, 3} (S6, S7), the three-minimal-element regimes S2, S3, S4, the stemmed regimes S8b,
S9, S10, and the blocked multi-stem branch S5 (s ≥ 2). Second (Theorem 1.2), we prove
δ(P ) > 8/25 = 0.32 (within 1/75 of 1/3) across both remaining r = 1 / r′ = 1 regimes S1 and S8a,
together with a one-line exact 1/3 identity on S1 whenever uc = u∗c1 = 0. Third (Theorem 1.3),
we prove δ(P ) > 31/100 = 0.31 unconditionally for every finite non-chain poset of width at
∗
most 3—shattering the degree-9 algebraic wall δgeom
by more than +0.00557 and closing strictly
more than 59.0% of the 31-year Brightwell–Felsner–Trotter gap to 1/3.
Our proof introduces six self-contained mechanisms: (i) one-line rational identities closing both
S7 (rc ≥ 4) and the non-symmetric c0 ≺π b0 /b̃0 branch (r, r′ ≥ 4) at δ = 1/3 without assuming
tournament transitivity; (ii) a one-line linear combination unifying S4 and S10; (iii) a 3-interleaving
MTP2 lemma with linear qbc -elimination closing S2 at δ = 1/3; (iv) the c1 -Blocking Dichotomy
coupled with Stanley’s log-concavity theorem and order-ideal removal resolving the stem-adjacent
bottleneck S5; (v) a Cross-Layer MTP2 Bootstrap coupled with Q′ \ {ã0 } conservation, the exact
upper bound A ≤ Amax := uc (z ′ − g1 )/(z ′ )2 , and a Telescoping Concave–Monotone Grid (K = 0
at λ0 = 19/50 for S5-2.2(ii-a) and K = 1 on (19/50, 2/5) for S5-2.2(ii-b)); and (vi) a
Farkas–Bernstein Positivstellensatz over exact recursive binary space-partitioning trees (BSPTree),
certifying all 28 polynomial systems across 2D–5D (covering both b0 ≺π c0 and c0 ≺π b0 branches
in full, listed explicitly in Appendix A). All 48 algebraic and tree-soundness pillars are formalized in
pure Init-only Lean 4.36.0 (0 sorryAx, 0 grind), independently re-verified by a self-AST-audited
zero-float Python standard-library verifier, and audited against 69 adversarial pytest checks and
an exact integer 3D-DP audit of 200 width-3 posets plus explicit 14- and 23-element regression
posets with zero violations.

1


1

Introduction

Let P = (X, <P ) be a finite partially ordered set that is not a chain, and let L(P ) denote the set of
its linear extensions. Under the uniform distribution on L(P ), define the balance constant

δ(P ) := max min Pr(x ≺ y), Pr(y ≺ x) .
x,y∈X
x∥P y

P

P

A central open problem of order theory and sorting complexity, conjectured independently by
Kislitsyn (1968), Fredman (1976), and Linial (1984), asserts that every finite non-chain poset satisfies
δ(P ) ≥ 1/3, with equality attained by C2 + C1 .
For posets of width 2, Linial [8] proved δ(P ) ≥ 1/3 in 1984. For arbitrary finite posets, Kahn and
Saks [7] established
δ(P ) > 3/11 ≈ 0.27273, later sharpened by Brightwell, Felsner, and Trotter [4] to
√
δBFT = (5 − 5)/10 ∈ (276393/106 , 276394/106 ). Even restricted to posets of width 3, δBFT stood
for thirty-one years [1, 2, 3] until recent prefix-probability analyses [5, 6] lifted the width-3 floor to
∗
29816/105 and 15221/50000 = 0.30442, hitting an exact degree-9 algebraic wall δgeom
≈ 0.3044287117
in Scenario S5.

1.1

Main Results

Following the complete, self-contained three-regime, eleven-scenario classification of finite width-3
posets proved in Section 2, we establish three unconditional theorems.
Theorem 1.1 (Exact 1/3 Across Eight of Eleven Width-3 Regimes). Let P be any finite non-chain
poset of width at most 3. Suppose P falls into any of the following eight structural regimes (out of
the eleven exhaustive regimes of Lemma 2.5):
1. Regime 1 (unique minimal element, reducing inductively, or width ≤ 2), or Regime 3 where
P \ U (c0 ) is a chain (Proposition 2.4);
2. Regime 2 with r = 1 and c0 ≺π a1 (S2), r = 2 (S3), r = 3 (S4), or r ≥ 4;
3. Regime 3 with rc = 1 (S6), rc ∈ {2, 3} (S7), or rc ≥ 4;
4. Regime 3 with r′ = 1 and c0 ≺π ã1 (S8b), r′ = 2 (S9), r′ = 3 (S10), or r′ ≥ 4;
5. Regime 3 Scenario S5 Branch 2 with c1 blocked by the stem (us−1 <P c1 ) and stem length s ≥ 2.
Then δ(P ) ≥ 1/3 unconditionally.
Theorem 1.2 (Near-1/3 Closure of S1 and S8a, Plus an Exact 1/3 Subcase). Let P be a finite
width-3 poset in Scenario S1 (Regime 2, r = 1, a1 ≺π c0 ) or Scenario S8a (Regime 3, r′ = 1,
ã1 ≺π c0 ). Then:
8
1
1. δ(P ) > 25
= 0.32 unconditionally (within exactly 75
of Kislitsyn’s 1/3 target).

2. On S1, let uc := pP (c0 , c1 ) and u∗c1 := pP (a0 , c0 , c1 ). Whenever uc = u∗c1 = 0, δ(P ) ≥ 1/3 holds
via the one-line linear identity 2(y + qbc ) + (x − v1 + w1 − 2t) ≥ 1.
Theorem 1.3 (Unconditional Width-3 Breakthrough Beyond 31/100). For every finite non-chain
partially ordered set P of width at most 3,
δ(P ) >

31
= 0.31.
100

∗
In particular, 31/100 strictly surpasses the exact degree-9 algebraic wall δgeom
< 304428711692/1012
of [6] by more than√+0.00557 and closes strictly more than 59.0% of the 31-year Brightwell–Felsner–
Trotter gap 31 − 5−10 5 .

Figure 1 displays the certified lower bounds across all eleven width-3 regimes and the forty-two-year
historical progression.
2


Figure 1: (a) Strictly certified lower bounds on δ(P ) across all eleven exhaustive width-3 regimes:
eight regimes achieve exact 1/3 (green), S1 and S8a exceed 8/25 = 0.32 (blue; with the exact 1/3
subcase marked by ⋆), and S5 (s = 1) exceeds 31/100 = 0.31 (orange). (b) Historical progression of
unconditional width-3 bounds from 1984 to 2026, closing strictly more than 59.0% of the 31-year
BFT gap to 1/3.

2

Preliminaries, MTP2 Foundations, and Exhaustive Width-3 Classification

Every order-theoretic lemma, reduction, and polynomial system used in Theorems 1.1–1.3 is derived
self-containedly below and in Appendix A.

2.1

Prefix Probabilities, MTP2 Correlation, and Order-Ideal Removal

For a finite poset R and distinct elements (e1 , . . . , ek ) of R, let pR (e1 , . . . , ek ) denote the probability
that a uniformly random linear extension of R begins with (e1 , . . . , ek ), and let e(R) = |L(R)|.
Lemma 2.1 (MTP2 Minimal-Pair Inequality [9, 4]). Let R be any finite poset and let u, v ∈ min(R)
be distinct minimal elements. Then
pR (u, v) = pR (v, u) ≥ pR (u) pR (v),

equivalently

pR\{u} (v) ≥ pR (v).

Moreover, if R has width at most 3 and min(R) = {a0 , b0 , c0 } with x = pR (a0 ), y = pR (b0 ), z = pR (c0 )
(x + y + z = 1), v1 = pR (a0 , b0 ), w1 = pR (a0 , c0 ), qbc = pR (b0 , c0 ), and t = pR (a0 , b0 , c0 ), then:
1. xy ≤ v1 ≤ y(1 − z), xz ≤ w1 ≤ z(1 − y), and yz ≤ qbc ≤ min(y − v1 , z − w1 );


2. t ≥ max v1xw1 , v1yqbc , w1zqbc whenever the respective denominators are positive, together with
t ≤ min(v1 , w1 , qbc ).
Proof. The inequality e(R) e(R \ {u, v}) ≥ e(R \ {u}) e(R \ {v}) is the Ahlswede–Daykin / MTP2
minimal-pair inequality on the distributive lattice J(R) of order ideals [4, Lemma 2.1]. Dividing
by e(R)2 gives pR (u, v) = pR (u)pR\{u} (v) ≥ pR (u)pR (v). Thus v1 ≥ xy, w1 ≥ xz, qbc ≥ yz, and
v1 + qbc ≤ y =⇒ v1 ≤ y − yz = y(1 − z) (symmetrically w1 ≤ z(1 − y)). Applying the minimal-pair
inequality inside R \ {a0 } to {b0 , c0 } gives t/x = pR\{a0 } (b0 , c0 ) ≥ (v1 /x)(w1 /x), hence t ≥ v1 w1 /x,
and symmetrically in R \ {b0 } and R \ {c0 }.
Lemma 2.2 (Inductive Order-Ideal Removal Monotonicity). Let Q be any finite poset, let b ∈ min(Q),
and let I0 ⊆ Q \ {b} be any order ideal of Q not containing b. Then
pQ\I0 (b) ≥ pQ (b).
Consequently, for every minimal element a ∈ min(Q) \ ({b} ∪ I0 ), PrQ\I0 (b ≺ a) ≥ pQ\I0 (b) ≥ pQ (b).
3


Proof. Induct on |I0 |. For I0 = ∅ equality holds. If |I0 | ≥ 1, pick any minimal element m ∈
min(I0 ) ⊆ min(Q) \ {b}. By Lemma 2.1, pQ\{m} (b) ≥ pQ (b), and I0 \ {m} is an order ideal of
Q \ {m} not containing b (which remains minimal in Q \ {m}). The induction hypothesis gives
pQ\I0 (b) ≥ pQ\{m} (b) ≥ pQ (b).
Lemma 2.3 (Division-Free Simplex Parametrization). Let x, y, z ≥ 0 with x + y + z = 1, and let
α, g1 , β ≥ 0 satisfy α + g1 + β = y, α ≥ xy, and g1 ≥ zy. Then there exist (sα , sg ) ∈ [0, 1]2 such that

α = y(x + sα y),
g1 = y z + sg (1 − sα )y ,
β = (1 − sα )(1 − sg )y 2 .
In particular, α/y = x+sα y is polynomial with zero division by y (Lean thm23 simplex param exact).

2.2

Exhaustive Three-Regime, Eleven-Scenario Classification of Width-3 Posets

Assume for contradiction that a finite non-chain poset P of width at most 3 satisfies δ(P ) ≤ d for a
target d ∈ (0, 1/3]. Define the majority tournament u ≺π v ⇐⇒ PrP (u ≺ v) ≥ 1 − d (equivalently
PrP (v ≺ u) ≤ d, since d ≤ 1/3 < 1/2; note that ≺π is not assumed transitive). Strip any unique
minimum element m0 of P (which preserves δ(P )) until | min(P )| ∈ {2, 3}.
Proposition 2.4 (Three-Line Book Proof When P \ U (c0 ) Is a Chain). Suppose | min(P )| = 2, say
min(P ) = {u0 , c0 } with u0 ≺π c0 , and suppose P \ U (c0 ) is a chain u0 < u1 < · · · < us−1 (s ≥ 1).
Then δ(P ) ≥ 1/3 unconditionally (in fact for any width).
Proof. Because c0 is the unique minimum of U (c0 ), in every linear extension of P no element of U (c0 )
can precede c0 . Let k ∈ {1, . . . , s} be the smallest index such that c0 ≺π uk (if us−1 ≺π c0 , set k = s,
where PrP (us ≺ c0 ) := 0). Partition L(P ) into Epre := {c0 ≺ uk−1 }, Emid := {uk−1 ≺ c0 ≺ uk }
(or {us−1 ≺ c0 } when k = s), and Epost := {uk ≺ c0 } (empty when k = s). Since P \ U (c0 ) =
{u0 < · · · < us−1 } and no element of U (c0 ) precedes c0 , in every extension L ∈ Emid the element
c0 appears immediately adjacent to uk−1 . Because c0 ∈ min(P ) implies uk−1 ̸<P c0 , swapping the
adjacent pair (uk−1 , c0 ) defines an injection Emid ,→ Epre , so PrP (Emid ) ≤ PrP (Epre ) ≤ d. Since
PrP (Epost ) ≤ d as well, 1 = PrP (Epre ) + PrP (Emid ) + PrP (Epost ) ≤ 3d, hence d ≥ 1/3 (Lean
thm44 chain adjacent swap exact third).
Lemma 2.5 (Exhaustive Width-3 Partition). Every minimal-reduced finite non-chain poset P of
width at most 3 with δ(P ) ≤ d ≤ 1/3 falls into one of three exhaustive regimes:
 Regime 1 (Width ≤ 2): δ(P ) ≥ 1/3 unconditionally by Linial’s theorem [8].
 Regime 2 (| min(P )| = 3): Let min(P ) = {a0 , b0 , c0 } with Dilworth chains A = (a0 < a1 < . . . ),
B = (b0 < b1 < . . . ), C = (c0 < c1 < . . . ), choosing a0 as a maximizer of {pP (a0 ), pP (b0 ), pP (c0 )}
so x = pP (a0 ) ≥ 1/3 ≥ d. If b0 ≺π a0 , then 1/3 ≤ x ≤ PrP (a0 ≺ b0 ) ≤ d ≤ 1/3 forces
x = y = z = 1/3 and δ(P ) = 1/3 immediately (symmetrically for c0 ). Thus a0 ≺π b0 and
a0 ≺π c0 . Define the a-chain ranks

rb := {k ≥ 0 : ak ∈ A, a0 , . . . , ak ≺π b0 } ≥ 1,

rc := {k ≥ 0 : ak ∈ A, a0 , . . . , ak ≺π c0 } ≥ 1,

and by symmetry between B and C, relabel so that r := rb ≤ rc . Hence r ≥ 1 always (r = 0
is impossible!). When r = 1: if a1 does not exist, then u = pP (a0 , a1 ) = 0 and every a1 -prefix
bound u(· · · ) ≤ d holds trivially as 0 ≤ d, so we assign P to S2 (where rb = rc = 1 makes b0 , c0
interchangeable, allowing b0 ≺π c0 without loss of generality); otherwise we branch on a1 ≺π c0
(S1) vs. c0 ≺π a1 (S2, where again rc = 1 = rb , so b0 ≺π c0 by symmetry!). For r ≥ 2, because
rb < rc breaks symmetry between b0 and c0 , each of S3 (r = 2), S4 (r = 3), and r ≥ 4 splits
exhaustively into b0 ≺π c0 vs. c0 ≺π b0 (S3-c, S4-c).
 Regime 3 (| min(P )| = 2): Let min(P ) = {u0 , c0 } with u0 ≺π c0 . If P \ U (c0 ) is a chain,
Proposition 2.4 immediately gives δ(P ) ≥ 1/3. Otherwise, let Sstem = {u0 < u1 < · · · < us−1 }
(s ≥ 1) be the maximal initial chain of P \ U (c0 ) before its first split, so that Q := P \ Sstem

4


has min(Q) = {ã0 , b̃0 , c0 } (with Dilworth chains Ã = (ã0 < ã1 < . . . ), B̃ = (b̃0 < b̃1 < . . . ),
C = (c0 < c1 < . . . )). Let I0 ⊆ U (c0 ) be the (possibly empty) set of elements of U (c0 ) preceding
us−1 , and set q := PrP (I0 ̸= ∅) = PrP (c0 ≺ us−1 ) ≤ d. Relabel {ã0 , b̃0 } so that ã0 ≺π b̃0 . By how
c0 relates to Ã under ≺π , Regime 3 partitions exhaustively into:
1. Scenario S5: c0 ≺π ã0 (the stem-adjacent bottleneck, analyzed in Section 5);
2. Scenarios S6 (rc = 1) and S7 (rc ≥ 2): ã0 ≺π c0 with rc := |{k ≥ 0 : ã0 , . . . , ãk ≺π c0 }| <
r′ := |{k ≥ 0 : ã0 , . . . , ãk ≺π b̃0 }| (note r′ > rc ≥ 1 forces ã1 to exist in S6!);
3. Scenarios S8a, S8b (r′ = 1), S9 (r′ = 2), S10 (r′ = 3), and r′ ≥ 4: ã0 ≺π c0 with
1 ≤ r′ ≤ rc (note r′ ≥ 1 always because ã0 ≺π b̃0 ). Because b̃0 >P us−1 while c0 ∈ min(P ), b̃0
and c0 are not symmetric in Regime 3; hence each of S8b (including ã1 absent with u = 0),
S9, S10, and r′ ≥ 4 splits exhaustively into b̃0 ≺π c0 vs. c0 ≺π b̃0 (S8b-c, S9-c, S10-c).
Lemma 2.6 (Regime 3 Projection and Stem Inequality). In Regime 3 with Q = P \ Sstem , q =
PrP (c0 ≺ us−1 ), and x = pQ (ã0 ), y = pQ (b̃0 ), z = pQ (c0 ):
1. Conditioning on {I0 = ∅} = {us−1 ≺ c0 } (probability 1 − q) induces the exact uniform distribution
on L(Q).
2. Every linear extension of Q starting with c0 yields s distinct extensions of P with I0 = {c0 } by
inserting c0 before uj (0 ≤ j ≤ s − 1); hence PrP (I0 = {c0 }) = s(1 − q)z and q ≥ s(1 − q)z.
3. By Lemma 2.2, for every non-empty I0 ⊆ U (c0 ), PrQ\I0 (b̃0 ≺ ã0 ) ≥ y, yielding unconditionally:

Pr(b̃0 ≺ ã0 ) ≥ qy + (1 − q)(y + yz) = y 1 + (1 − q)z .
P

Refining I0 = {c0 } (mass ≥ (1 − q)z, probability ≥ pQ\{c0 } (b̃0 ) = qbc /z) from |I0 | ≥ 2 (mass
q − (1 − q)z ≥ 0, probability ≥ y) and I0 = ∅ (mass 1 − q, probability ≥ y + qbc ) yields (Lean
thm45 s8a order ideal algebra):

Pr(b̃0 ≺ ã0 ) ≥ (1 − q)qbc + q − (1 − q)z y + (1 − q)(y + qbc ) = y + (1 − q)(2qbc − zy).
P

Remark 2.7 (Terminating Chains). Whenever an upper chain element (ar , ãr , b1 , b̃1 , c1 , or a∗1 )
does not exist in P , its corresponding prefix probability vanishes identically. Every inequality below
upper-bounds absent terms by expressions valid at 0 and lower-bounds positive-coefficient terms only
when the branch forces existence.

3

Proof of Theorem 1.1: Exact 1/3 Across Eight of Eleven Regimes

3.1

Self-Contained Closed-Form Exact 1/3 Proofs for r ≥ 4, r′ ≥ 4, and rc ≥ 4

Proposition 3.1 (Universal r ≥ 4 and r′ ≥ 4 Exact-1/3 Closure). In Regime 2 with r ≥ 4 and in
Regime 3 with r′ ≥ 4, δ(P ) ≥ 1/3 unconditionally.
Proof. Set Q := P , q := 0 in Regime 2 (r ≥ 4, r ≤ rc ) and Q := P \ Sstem , q := PrP (c0 ≺ us−1 ) ≤ d
in Regime 3 (r′ ≥ 4, r′ ≤ rc ; write r for r′ and ak , b0 for ãk , b̃0 ). Note y = pQ (b0 ) > 0 and
z = pQ (c0 ) > 0 (otherwise | min(Q)| ≤ 2 and δ(P ) ≥ 1/3 by Regime 1/Proposition 2.4). For
0 ≤ k ≤ r, let vk := pQ (a0 , . . . , ak−1 , b0 ) (v0 = y), wk := pQ (a0 , . . . , ak−1 , c0 ) (w0 = z), and
a∗r := pQ (a0 , . . . , ar ) (0 if ar does not exist). Expanding L(Q) along the initial A-chain prefix gives
the exact partition
r
r
X
X
1 = V + W + a∗r ,
V :=
vj ,
W :=
wj .
j=0

j=0

Shifting b0 (resp. c0 ) left yields monotone decay v0 ≥ v1 ≥ · · · ≥ vr and w0 ≥ w1 ≥ · · · ≥ wr ; moreover,
since y, z > 0, Lemma 2.1 gives v0 = y ≥ v1 + qbc ≥ v1 + yz > v1 strictly, hence rvr < v0 + · · · + vr−1
5


whenever vr > 0. By Lemma 2.1 and Lemma 2.2, inserting c0 into any of the r + 1 slots before ar
d
keeps ar ≺ b0 , so d ≥ PrP (ar ≺ b0 ) ≥ a∗r (1+(1−q)(r +1)z) ≥ a∗r (1+(1−q)W ), giving a∗r ≤ 1+(1−q)W
.
We now split exhaustively on b0 vs. c0 under ≺π :
1. Branch A (b0 ≺π c0 ): Every prefix counted by v0 + · · · + vr−1 lies in {b0 ≺ ar−1 }, giving
r+1
v0 + · · · + vr−1 ≤ d and hence V ≤ r+1
r d (strictly unless vr = 0, in which case V ≤ d <
r d).

 d−q
Every prefix counted by W lies in {c0 ≺ b0 }, giving q + (1 − q)W ≤ d, so W ∈ 0, 1−q .
d
Substituting into 1 = V + W + a∗r gives the strictly sharp bound 1 < r+1
r d + W + 1+(1−q)W .
d−q
4
1
By strict convexity in W : at W = 0, 1 < 2r+1
r d =⇒ d > 9 > 3 ; at W = 1−q , setting

d
1−d
5
d
g(q) := d−q
1−q + 1+d−q satisfies g(0) − g(q) = q 1−q − (1+d)(1+d−q) ≥ 12 q ≥ 0 for 0 ≤ q ≤ d ≤ 1/3,
d
2
so 1 < r+1
r d + d + 1+d ⇐⇒ (2r + 1)d + (2r + 1)d − r > 0. At d = 1/3, clearing by 9 gives
4(2r + 1) > 9r, which is false for every r ≥ 4 (Lean thm13 rchain r ge 4 exact third).
d
. Because r ≤ rc ,
2. Branch B (c0 ≺π b0 ): Here PrP (b0 ≺ c0 ) ≤ d yields (1−q)V ≤ d =⇒ V ≤ 1−q
Pr−1
P
a0 , . . . , ar−1 ≺π c0 gives q + (1 − q) j=0 wj ≤ d, and monotone decay gives wr ≤ 1r r−1
j=0 wj , so
d−q
5 1/3−q
W ≤ r+1
r 1−q ≤ 4 1−q =: Wmax at d = 1/3. Thus

1 = V + W + a∗r ≤ Fc (W ) :=

1/3
1/3
+W +
,
1−q
1 + (1 − q)W

W ∈ [0, Wmax ].

1/3
Since Fc′′ (W ) > 0, max Fc = max(Fc (0), Fc (Wmax )). At W = 0, Fc (0) = 1−q
+ 13 ≤ 56 < 1. At
W = Wmax , clearing denominators gives the exact identity (Lean thm47 rge4 c0 before b0
exact third):

1 − Fc (Wmax ) =

1+q
4
1 + 18q − 15q 2
1
−
=
≥
>0
4(1 − q) 17 − 15q
4(1 − q)(17 − 15q)
68

∀q ∈ [0, 1/3],

contradiction! Hence δ(P ) ≥ 1/3 in both branches.
Proposition 3.2 (One-Line Exact 1/3 Closure of S7 for All rc ≥ 4). In Regime 3 Scenario S7 with
any rc ≥ 4, δ(P ) ≥ 1/3 unconditionally (with zero assumption of transitivity on ≺π ).
Proof. Suppose δ(P ) ≤ d := 1/3 in S7 with rc ≥ 4, so ã0 , . . . , ãrc −1 ≺π c0 ≺π ãrc and rc < r′ (hence
ã0 , . . . , ãrc −1 ≺π b̃0 ). Consider the relation between ãrc and b̃0 under ≺π :
 If b̃0 ≺π ãrc , then r′ = rc ≥ 4, which is already proved to satisfy δ(P ) ≥ 1/3 by Proposition 3.1!
Pc
 Otherwise ãrc ≺π b̃0 . Partition L(Q) at depth rc as 1 = W + V + arc , where W = rj=0
wj ,
Prc
Prc −1
d−q
V = j=0 vj , and arc = pQ (ã0 , . . . , ãrc ). From PrP (c0 ≺ ãrc −1 ) ≤ d we get j=0 wj ≤ 1−q , and
P c −1
d−q
by monotone decay w0 ≥ · · · ≥ wrc we have wrc ≤ r1c rj=0
wj , so W ≤ rcr+1
≤ 45 1/3−q
1−q for all
c 1−q

rc ≥ 4 (Lean thm12 rc ratio monotone). Because ãrc ≺π b̃0 , PrP (b̃0 ≺ ãrc ) ≤ d gives (1 − q)V ≤
d, while monotone decay gives V ≤ (rc + 1)y; setting B := min (1 − q)(rc + 1)y, 1/3 ∈ [0, 1/3]
B
gives both V ≤ 1−q
and B ≤ (1 − q)(rc + 1)y. Finally, because c0 ≺π ãrc (by definition of rc ,
requiring no transitivity of ≺π !), inserting b̃0 into any of the rc + 1 slots before ãrc inside Q keeps
1/3
ãrc ≺ c0 , so PrP (ãrc ≺ c0 ) ≥ (1 − q)arc (1 + (rc + 1)y) ≤ d =⇒ arc ≤ 1−q+B
. Thus
1 = W + V + arc ≤ F (B) :=

5 1/3 − q
B
1/3
·
+
+
,
4 1−q
1−q 1−q+B

B ∈ [0, 1/3].

2/3
Since F ′′ (B) = (1−q+B)
3 > 0, F is strictly convex on [0, 1/3], so its maximum on [0, 1/3] is
1+q
max(F (0), F (1/3)). At B = 0, 1 − F (0) = 4(1−q)
> 0 (Lean thm11 s7 rc4 B0 endpoint). At
B = 1/3, the exact rational identity (Lean thm09, thm10)

1 − F (1/3) =

4(1 − q)(4 − 3q) − (3 − 5q)(4 − 3q) − 4(1 − q)
q(5 − 3q)
=
≥ 0
4(1 − q)(4 − 3q)
4(1 − q)(4 − 3q)

holds for all q ∈ [0, 1/3], with strict inequality on (0, 1/3] (and at q = 0, z = 0 =⇒ W = 0 =⇒
1 − V − arc ≥ 1 − 1/3 − 1/4 > 0).
6


3.2

Linear S4/S10 Elimination, 3-Interleaving MTP2 on S2, and Certificates C01–
C10, C24–C28

Lemma 3.3 (Unconditional S4/S10 Linear Combination). For all Z ≥ 0, 0 ≤ v2 ≤ v1 , and
(1 + 2Z)v1 + v2 ≤ R, we have (2 + 2Z)(v1 + 2v2 ) ≤ 3R.
Proof. 3((1 + 2Z)v1 + v2 ) − (2 + 2Z)(v1 + 2v2 ) = (1 + 4Z)(v1 − v2 ) ≥ 0 (Lean thm14 s4 linear combo).
Lemma 3.4 (3-Interleaving MTP2 Boost and Linear qbc -Elimination in S2). In Scenario S2 (r = 1,
c0 ≺π a1 ) with u := x − v1 − w1 = pP (a0 , a1 ) ≥ 0, β := y − v1 − qbc = pP (b0 , b1 ) ≥ 0, and
uc := z − w1 − qbc = pP (c0 , c1 ) ≥ 0:


1
1. PrP (a1 ≺ c0 ) ≥ u 1 + 2vx1 + 3β and PrP (a1 ≺ b0 ) ≥ u 1 + 2w
x + 3uc .
2. PrP (b0 ≺ a0 ) ≥ y(1 + z − w1 ) + qbc (1 − y) ≤ d implies qbc (1 − y) ≤ d − y(1 + z − w1 ), eliminating
qbc linearly in 4D (y, z, sv , sw ) ∈ [0, 1/3]2 × [0, 1]2 (Lean thm19 s2 qbc linear elimination).
Proof. If u = 0 or β = 0, 3uβ = 0 holds trivially. Otherwise u > 0 and β > 0 force
b0 ̸<P a1

4
and a0 ̸<P b1 , so {a0 , a1 } and {b0 , b1 } are incomparable 2-chain order ideals. All 2 = 6 shuffles
have identical probability e(P \ {a0 , a1 , b0 , b1 })/e(P ) ≥ pP (a0 , a1 )pP (b0 , b1 ) = uβ (by Ahlswede–
Daykin positive correlation on order ideals of J(P )). The three shuffles (b0 , b1 , a0 , a1 ), (b0 , a0 , b1 , a1 ),
(a0 , b0 , b1 , a1 ) lie inside {a1 ≺ c0 } disjointly from (a0 , a1 ) (mass u) and (a0 , b0 , a1 ), (b0 , a0 , a1 ) (mass
≥ 2uv1 /x). The symmetric argument with {c0 , c1 } gives +3uuc in PrP (a1 ≺ b0 ). Part (2) rearranges
y + qbc + (z − w1 − qbc )y ≤ d.
Applying Zero-Guard Min-Sum Elimination (Lean thm16), Lemma 3.3, Lemma 3.4, unconditional
ulo -dominance (Lean thm18), and z ′ ≤ 1/4 in S5 Branch 2 (s ≥ 2, Lean thm21), exact BSPTree
certificates C01–C10 and C24–C28 (Appendix A, 112 leaves total across all 15 finite-regime certificates)
close every finite regime at δ0 = 1/3, completing Theorem 1.1. Two explicit non-double-counted
derivations deserve highlighting:
 Scenario S6 (C08, rc = 1 < r′ ): Since ã1 ≺π b̃0 , partitioning L(P ) into I0 = ∅ (prefixes (b̃0 ),
(ã0 , b̃0 ), (c0 , b̃0 ), (c0 , ã0 , b̃0 ), (ã0 , c0 , b̃0 ), all pairwise disjoint inside {b̃0 ≺ ã1 }), I0 = {c0 } (prefixes
(b̃0 ), (ã0 , b̃0 ) in Q\{c0 }, contributing ≥ (1−q)(qbc +t)), and |I0 | ≥ 2 (contributing ≥ (q −(1−q)z)y
by Lemma 2.2) gives the exact identity (Lean thm48 s6 true b0a1 algebra):

Pr(b̃0 ≺ ã1 ) ≥ y + (1 − q)(v1 + 2qbc − zy + 3t) ≥ y + (1 − q)(v1 + yz + 3v1 z) ≤ d,
P

using qbc ≥ yz and t ≥ v1 w1 /x ≥ v1 z (verified in tests/test adversarial.py on P = ({u0 } <
A10 + B2 ) + {c0 }, where the bound 0.31136 ≤ 7/22 ≈ 0.31818 holds strictly).
 Non-symmetric c0 ≺π b0 /b̃0 branches (C24–C28): Certificates C24 (S3-c, r = 2) and C25

(S4-c, r = 3) combine V ≤ min(d, y(r + 1 − rz)) with W ≤ z + r min z(1 − y), d−z(1+y)
Dw
(Lemma 3.3). Certificates C26 (S9-c, r′ = 2) and C27 (S10-c, r′ = 3) combine (1 − q)V ≤ d
′
d−q
′
with W ≤ r r+1
′ 1−q . Certificate C28 (S8b-c, r = 1, c0 ≺π ã1 , c0 ≺π b̃0 ) uses PrP (b̃0 ≺ c0 ) ≥

(1 − q)(y + v1 + pQ (ã0 , ã1 , b̃0 )) ≥ (1 − q)(y + v1 + ulo v1 /x) ≤ d (where (b̃0 ), (ã0 , b̃0 ), (ã0 , ã1 , b̃0 ) are
pairwise disjoint inside {b̃0 ≺ c0 }, and pQ\{ã0 } (ã1 , b̃0 ) ≥ (u/x)(v1 /x) by Lemma 2.1).

4

Proof of Theorem 1.2: Closing S1 and S8a Past 8/25 = 0.32

Proof of Theorem 1.2. Part (2) (One-Line Exact 1/3 Identity on S1). In Scenario S1, we
have r = 1 (so b0 ≺π a1 , hence PrP (a1 ≺ b0 ) ≤ d!) and a0 ≺π b0 (so PrP (b0 ≺ a0 ) ≤ d). Define
uc := pP (c0 , c1 ) and u∗c1 := pP (a0 , c0 , c1 ). Suppose uc = u∗c1 = 0. Then:
1. z = w1 + qbc + uc = w1 + qbc , while v1 + qbc ≤ y and t ≤ qbc .
2. From PrP (b0 ≺ a0 ) ≤ d, counting prefixes (b0 ) and (c0 , b0 ) gives A := y + qbc ≤ d.
7


3. In P \ {a0 , c0 } (total mass w1 ), the minimal elements are contained in {b0 , a1 , c1 }, so w1 = t +
pP (a0 , c0 , a1 )+u∗c1 = t+pP (a0 , c0 , a1 ) since u∗c1 = 0. Hence pP (a0 , c0 , a1 ) = pP (c0 , a0 , a1 ) = w1 −t.
All three disjoint prefixes (a0 , a1 ) (mass u = x − v1 − w1 ), (a0 , c0 , a1 ), and (c0 , a0 , a1 ) lie inside
{a1 ≺ b0 }! Therefore
C := u + 2(w1 − t) = x − v1 + w1 − 2t ≤ Pr(a1 ≺ b0 ) ≤ d.
P

Summing 2A + C yields the one-line exact identity (Lean thm15 s1 book exact third):
1
3d ≥ 2A + C = x + y + (w1 + qbc ) + (y − v1 − qbc ) + 2(qbc − t) ≥ x + y + z = 1 =⇒ d ≥ .
3
Part (1) (Unconditional δ(P ) > 8/25 = 0.32 on S1 and S8a). For general S1, Lemma 2.1
gives qbc ≥ max(yz, t) and t ≥ v1 w1 /x, which plugged into PrP (b0 ≺ a0 ) ≤ d, PrP (a1 ≺ b0 ) ≤ d,
and PrP (c0 ≺ a1 ) ≤ d yields the 4D system C11 (Appendix A), certified infeasible at d = 8/25 in
10 leaves. For S8a, combining Lemma 2.6(3) (PrP (b̃0 ≺ ã0 ) ≥ y + (1 − q)(2qbc − zy) ≤ d) with the
Regime 3 projection yields the 5D system C12 (Appendix A), certified infeasible at d = 8/25 in 30
leaves. Since 1/3 − 8/25 = 1/75 (Lean thm07), both regimes lie within 1/75 of 1/3.

5

Proof of Theorem 1.3: Breaking 31/100 via the c1 -Blocking Dichotomy and Telescoping MTP2 Conservation

By Theorems 1.1 and 1.2, every finite width-3 poset outside Scenario S5 already satisfies δ(P ) >
8/25 > 31/100. We now resolve all remaining branches of Scenario S5 strictly above d := 31/100.

5.1

Exact Coordinates on Q vs. Q′ = Q \ {c0 } and the c1 -Blocking Dichotomy

In Scenario S5, P has stem Sstem = {u0 < · · · < us−1 } (s ≥ 1), q := PrP (c0 ≺ us−1 ) ≤ d, and residual
poset Q := P \ Sstem with min(Q) = {ã0 , b̃0 , c0 } (c0 ≺π ã0 ≺π b̃0 ). We strictly distinguish the two
posets Q and Q′ := Q \ {c0 }:
 First- and second-step probabilities on Q: Define x′ := pQ (ã0 ), y ′ := pQ (b̃0 ), z ′ := pQ (c0 )
(so x′ + y ′ + z ′ = 1 identically on Q), and second-step probabilities on Q:

α := pQ (ã0 , b̃0 ),

g1 := pQ (c0 , b̃0 ),

µ := pQ (c0 , ã0 ),

β := pQ (b̃0 , b̃1 ),

ua := pQ (ã0 , ã1 ),

uc := pQ (c0 , c1 ).

Because Q has width 3, each minimal element exposes at most one new minimal element upon
deletion, giving the exact row-sum identities on Q:
x′ = α + µ + ua ,

y ′ = α + g1 + β,

z ′ = g1 + µ + uc ,

together with t := pQ (c0 , ã0 , b̃0 ) and g2 := pQ (c0 , b̃0 , b̃1 ).
 Induced probabilities on Q′ := Q \ {c0 }: Conditioning on c0 being first in Q (probability
z ′ = pQ (c0 )) induces the exact uniform distribution on L(Q′ ), where min(Q′ ) ⊆ {ã0 , b̃0 , c1 } has
exact first-element probabilities

pQ′ (ã0 ) =

µ
,
z′

pQ′ (b̃0 ) =

g1
,
z′

pQ′ (c1 ) =

uc
,
z′

summing identically to (µ + g1 + uc )/z ′ = 1!
Before splitting on c1 , we record the universal Stanley log-concavity and order-ideal removal
bounds governing all S5 certificates (C03, C13–C23).

8


Lemma 5.1 (Stanley Log-Concavity and Order-Ideal Removal Bounds in S5). In Scenario S5
(c0 ≺π ã0 ≺π b̃0 ), let Dg > 0 be any lower bound on PrQ (c0 ≺ ã0 ) = 1 − PrQ (ã0 ≺ c0 ) (specifically
Dg = 1 − d(1 + z ′ ) when s = 1, I0 ⊆ {c0 }; Dg = 1−2d
1−d in S5-1 since 1 − q ≥ 1 − d; and Dg = 1/2 in
S5-B2 (s ≥ 2, d = 1/3)). Then unconditionally:
1. Order-Ideal Removal Bounds on b̃0 , b̃1 : Removing the order ideal I = {b̃0 , b̃1 } ⊆ Q \ {ã0 }
preserves or increases p(ã0 ) by Lemma 2.2: pQ\I (ã0 ) ≥ x′ , hence pQ\I (c0 ) ≤ 1 − x′ = y ′ + z ′ .
Therefore:
g2 = β pQ\I (c0 ) ≤ (y ′ + z ′ )β,

(1 − q)(x′ + α + βx′ ) ≤ Pr(ã0 ≺ c0 ) ≤ d.
P

Eliminating β = y ′ − α − g1 ≤ y ′ (1 − x′ ) − g1 (since α ≥ x′ y ′ ) from x′ + α + βx′ ≤ d/(1 − q) yields
x′ g1 ≥ x′ (1 + 2y ′ − x′ y ′ ) −

d
1−q

(giving gd2,num in C03, C13–C15).

2. Stanley Log-Concavity Geometric Tail Bounds: Let Q∗ := Q ∪ {c0 < ã0 } (adding the
single relation c0 < ã0 between incomparable minimals of Q). In every π ∈ L(Q∗ ), the elements
preceding c0 must form an initial segment of the B̃-chain, so π(c0 ) = k + 1 iff π begins with
(b̃0 , . . . , b̃k−1 , c0 ), with exact count Nk = e(Q)pk (p0 = z ′ , p1 = g1 , p2 = g2 ). By Stanley’s
log-concavity theorem [9, Theorem 3.1], p2k ≥ pk−1 pk+1 for all k ≥ 1, so pk ≤ z ′ (g1 /z ′ )k (k ≥ 0)
and pk ≤ g2 (g1 /z ′ )k−2 (k ≥ 2). Summing over k ≥ 0 and k ≥ 2 yields
Dg ≤

∞
X
k=0

pk ≤

(z ′ )2
=⇒ Dg (z ′ − g1 ) ≤ (z ′ )2 ,
z ′ − g1


g1 
g2 ≥ (Dg − z ′ − g1 ) 1 − ′ =: g2,lo .
z

3. Exact H0 and S5-2.1/S5-2.2(i) Lower Bounds (I0 ⊆ {c0 }, s = 1, q = z ′ /(1 + z ′ )): From
′ ′
1 −z y
≤ d (giving H0 ). Moreover, for either v ∈ {c1 , a∗1 },
Lemma 2.6(3), PrP (b̃0 ≺ ã0 ) ≥ y ′ + 2g1+z
′
the pairwise disjoint prefixes (b̃0 ) [y ′ ], (ã0 , b̃0 ) [α ≥ x′ y ′ ], (c0 , b̃0 ) [g1 ], (c0 , ã0 , b̃0 ) and (ã0 , c0 , b̃0 )
[2t] under I0 = ∅, plus (b̃0 ) [g1 /z ′ ] and (ã0 , b̃0 ) [t/z ′ ] in Q′ under I0 = {c0 }, all lie inside
{b̃0 ≺ v}! Using t ≥ g1 µ/z ′ ≥ x′ g1 (Lemma 2.1) yields
Pr(b̃0 ≺ v) ≥
P

y ′ + α + 2g1 + 3t
y ′ (1 + x′ ) + (2 + 3x′ )g1
y ′ (1 + x′ ) + 2(1 + x′ )g1
≥
≥
,
′
′
1+z
1+z
1 + z′

giving the exact C14 (v = c1 ) and C15 (v = a∗1 ) bounds (with denominator Dg cleared verbatim
in Appendix A).
Every poset in Scenario S5 falls into exactly one of three disjoint branches depending on the
element c1 ∈ U (c0 ) \ {c0 } (if any):
1. Branch S5-0 (uc = 0, i.e., c1 does not exist or is blocked from appearing second after
c0 in Q): Since no element of U (c0 ) \ {c0 } can appear before us−1 when uc = 0, I0 ⊆ {c0 } always,
so q = s(1 − q)z ′ is exact and z ′ = g1 + µ ≤ g1 + x′ (1 − y ′ ) =⇒ g1 ≥ z ′ − x′ (1 − y ′ ). For s ≥ 2,
z ′ ≤ 1/4 gives exact 1/3 (C03); for s = 1, certificate C13 (5 leaves in 2D) proves δ(P ) > 31/100
(exact algebraic floor 6/19 > 31/100, Lean thm06).
2. Branch S5-1 (uc > 0 and c1 is free: us−1 ̸<P c1 , arbitrary s ≥ 1): Here (c0 , c1 ) can precede
us−1 , giving PrP (I0 = {c0 , c1 }) ≥ (1 − q)uc , so q ≥ (1 − q)(sz ′ + uc ) ≥ (1 − q)(z ′ + uc ), and
every term in PrP (b̃0 ≺ ã0 ) ≥ y ′ + (1 − q)((s + 1)g1 − sz ′ y ′ + (s + 2) uczg′ 1 − uc y ′ ) is monotonically
non-decreasing in s ≥ 1 (Lean thm20 s5 1 stem monotone all s). Moreover, substituting
uc = z ′ − g1 − µ into (1 − d)(z ′ + uc ) ≤ d yields (1 − d)µ ≥ (1 − d)(2z ′ − g1 ) − d, and combining
with the Cross-Layer MTP2 Bootstrap g1 µ ≤ z ′ t ≤ z ′ (x′ + sα y ′ )(α + g1 ) (Lean thm22) yields the
guard-free 4D bootstrap inequality

g1 (1 − d)(2z ′ − g1 ) − d ≤ (1 − d)z ′ (x′ + sα y ′ )(α + g1 ).
Certificate C16 (19 leaves in 4D) certifies S5-1 infeasible at d = 31/100 for all s ≥ 1.
9


3. Branch S5-2 (uc > 0 and c1 is blocked: us−1 <P c1 ): Since us−1 <P c1 , I0 ⊆ {c0 } always, so
q = s(1 − q)z ′ holds identically! For s ≥ 2, Theorem 1.1 (C03, 1 leaf) gives δ(P ) ≥ 1/3. Thus we
are reduced to s = 1, where
q=

z′
,
1 + z′

1−q =

1
,
1 + z′

(1 − q)z ′ = q =

z′
.
1 + z′

Exact Q′ \ {ã0 } Conservation and the Telescoping Concave–Monotone Grid
in S5-2 (s = 1)

5.2

In S5-2 with s = 1, let a∗1 denote the unique newly exposed minimal element in Q′ \{ã0 } = Q\{c0 , ã0 }
above ã0 (if it exists; otherwise B = 0 below). Comparing c1 and a∗1 against b̃0 under ≺π gives three
exhaustive subcases:
 S5-2.1 (c1 ≺π b̃0 ): Certified infeasible at d = 31/100 in 2D by C14 (3 leaves).
 S5-2.2(i) (b̃0 ≺π c1 and a∗1 ≺π b̃0 ): Certified infeasible at d = 31/100 in 2D by C15 (3 leaves).
 S5-2.2(ii) (b̃0 ≺π c1 and b̃0 ≺π a∗1 ): Here both PrP (c1 ≺ b̃0 ) ≤ d and PrP (a∗1 ≺ b̃0 ) ≤ d
hold simultaneously! We distinguish S5-2.2(ii-a) (ua = 0, 4D) and S5-2.2(ii-b) (a∗1 = ã1
unblocked by c0 , with ua = sua (x′ − α − x′ z ′ ), 5D).

Lemma 5.2 (Exact Q′ \ {ã0 } Conservation and MTP2 Cross-Terms). In S5-2.2(ii) (s = 1,
q = z ′ /(1 + z ′ )), define the exact Q′ -prefix probabilities
A := pQ′ (ã0 , c1 ),
M :=

µ
,
z′

B := pQ′ (ã0 , a∗1 ),
Amin :=

µuc
,
(z ′ )2

µ−t
,
z′
uc (z ′ − g1 )
Amax :=
.
(z ′ )2
S :=

Then:
1. Exact Conservation and Exact Two-Sided Bounds on A: Because min(Q′ ) = {ã0 , b̃0 , c1 }
(since uc > 0 in S5-2) and min(Q′ \ {ã0 }) ⊆ {b̃0 , c1 , a∗1 } with pQ′ (ã0 , b̃0 ) = t/z ′ , we have
A + B = S identically and S ≤ M . Applying Lemma 2.1 in Q′ to {ã0 , c1 } gives A ≥
pQ′ (ã0 )pQ′ (c1 ) = Amin . Moreover, swapping the first two minimal elements gives the exact
bijection A = pQ′ (ã0 , c1 ) = pQ′ (c1 , ã0 ) ≤ pQ′ (c1 ) − pQ′ (c1 , b̃0 ), and Lemma 2.1 applied to
{c1 , b̃0 } ⊆ min(Q′ ) gives pQ′ (c1 , b̃0 ) ≥ pQ′ (c1 )pQ′ (b̃0 ) = (uc /z ′ )(g1 /z ′ ), yielding A ≤ Amax
unconditionally! Hence A ∈ [Amin , min(S, Amax )].
2. Exact wq = q = z ′ /(1 + z ′ ) Bounds on PrP (c1 ≺ b̃0 ) and PrP (a∗1 ≺ b̃0 ): Applying Lemma 2.1
inside Q′ \ {ã0 } to {c1 , a∗1 } yields pQ′ (ã0 , c1 , a∗1 ) = pQ′ (ã0 , a∗1 , c1 ) ≥ AB/M . Summing all pairwise
disjoint prefix events under I0 = {c0 } (probability q = z ′ /(1+z ′ ), where Q′ governs the remainder)
and I0 = ∅ (probability 1 − q = 1/(1 + z ′ ), where Q governs the remainder):
 For {c1 ≺ b̃0 }: under I0 = {c0 } we count (c1 ) (mass uc /z ′ ), (ã0 , c1 ) (mass A), and (ã0 , a∗1 , c1 )
(mass ≥ AB/M ); under I0 = ∅ we count (c0 , c1 ) (mass uc ), (c0 , ã0 , c1 ) and (ã0 , c0 , c1 ) (mass
2z ′ A), and (c0 , ã0 , a∗1 , c1 ) and (ã0 , c0 , a∗1 , c1 ) (mass ≥ 2z ′ AB/M ). Weighting by q = (1 − q)z ′
and 1 − q gives:

f1 (A) :=

2uc + 3z ′ A + 3z ′ A(S−A)
M
≤ Pr(c1 ≺ b̃0 ) ≤ d.
P
1 + z′

 For {a∗1 ≺ b̃0 }: under I0 = {c0 } we count (ã0 , a∗1 ) (mass B) plus (ã0 , c1 , a∗1 ) and (c1 , ã0 , a∗1 )
(mass ≥ 2AB/M , equal because {ã0 , c1 } ⊆ min(Q′ )); under I0 = ∅ we count (ã0 , ã1 ) (mass
ua ), (c0 , ã0 , a∗1 ) and (ã0 , c0 , a∗1 ) (mass 2z ′ B), and (c0 , ã0 , c1 , a∗1 ), (ã0 , c0 , c1 , a∗1 ), (c0 , c1 , ã0 , a∗1 )
(mass ≥ 3z ′ AB/M ). Weighting by q = (1 − q)z ′ and 1 − q gives:

f2 (B) :=

ua + 3z ′ B + 5z ′ B(S−B)
M
≤ Pr(a∗1 ≺ b̃0 ) ≤ d.
P
1 + z′
10


3. Dual Exact Upper Bounds on t: Applying Lemma 2.1 inside Q \ {b̃0 } gives t ≤ thi,1 :=
(x′ + sα y ′ )(α + g1 ) − αua /x′ , and inside Q \ {c0 , b̃0 } (where t + pQ (c0 , b̃0 , c1 ) + g2 = g1 and
pQ (c0 , b̃0 , c1 ) ≥ g1 uc /z ′ ) gives t ≤ thi,2a := g1 (g1 + µ)/z ′ (using g2 ≥ 0) and t ≤ thi,2b := thi,2a −
g2,lo (using Stanley log-concavity Lemma 5.1(2): g2 ≥ g2,lo = (1 − z ′ − g1 − d(1 + z ′ ))(1 − g1 /z ′ )).
Consequently, z ′ S = µ − t ≥ max(µ − thi,1 , µ − thi,2a ).
Remark 5.3 (Exact 3D-DP Sanity Check on an Explicit 23-Element S5-2.2(ii) Poset). Consider
the 23-element width-3 poset P23 with chains u0 < ã0 < · · · < ã9 , b̃0 < · · · < b̃9 , c0 < c1 , and
cross-relations u0 < {b̃0 , c1 } and c0 < {ã1 , b̃1 }. Exact integer 3D-DP gives e(P23 ) = 13,302,432,
e(Q) = 9,422,556, e(Q′ ) = 3,879,876, q = 7/24 = z ′ /(1 + z ′ ) with (x′ , y ′ , z ′ ) = (5/17, 5/17, 7/17),
ua = 0, uc = 1/51, A = 1/42, B = 3/14, S = 5/21 = A + B, and
167
13
≈ 0.05799 ≤ Pr (c1 ≺ b̃0 ) =
≈ 0.06566,
P23
2880
198
31
13
= 0.203125 ≤ Pr (ã1 ≺ b̃0 ) =
≈ 0.20395,
f2 (B) =
P23
64
152
f1 (A) =

confirming Lemma 5.2 to within 8 × 10−4 , along with A ≤ Amax (regression-tested in tests/test
adversarial.py).
Lemma 5.4 (Telescoping Concave–Monotone Grid with Upper Bound Amax ). Because M ≥ S, f1 (A)
is globally strictly increasing on [0, S] (Lean thm24 f1 global monotone m3) and f2 (B) is strictly
concave on [0, S] (Lean thm25 f2 concave endpoint pos). Let 0 < λ0 < λ1 < · · · < λK < 1 be any
rational grid (K ≥ 0). Suppose for a given parameter point that:
(Top) Amax < λK S or f1 (λK S) > d;
(Bot-a) if Amin ≤ λ0 S, then f2 ((1 − λ0 )S) > d;
(Bot-b) if Amin ≤ λK S, then f2 (S − Amin ) > d;
(Step k) for each k ∈ {0, . . . , K − 1}, if Amin ≤ λk+1 S, λk S ≤ Amax , and f1 (λk S) ≤ d, then f2 ((1 −
λk+1 )S) > d.
Then no A ∈ [Amin , min(S, Amax )] can simultaneously satisfy f1 (A) ≤ d and f2 (S − A) ≤ d.
Proof. Induct on K (formalized in Lean 4.36.0 as thm43 telescoping grid soundness and thm46
telescoping amax soundness). If A > λK S, then Amax ≥ A > λK S, so (Top) forces f1 (λK S) > d
and monotonicity gives f1 (A) ≥ f1 (λK S) > d. Otherwise A ∈ [Amin , λK S]. If A ≤ λ0 S, strict
concavity of f2 between B1 = (1 − λ0 )S and B2 = S − Amin yields f2 (S − A) > d by (Bot-a) and
(Bot-b). Otherwise let k ∈ {0, . . . , K − 1} satisfy λk S < A ≤ λk+1 S. Then f1 (λk S) ≤ f1 (A) ≤ d,
λk S < A ≤ Amax , and Amin ≤ λk+1 S, so (Step k) gives f2 ((1 − λk+1 )S) > d. For the upper endpoint
Bhi := min((1 − λk )S, S − Amin ): if Bhi = S − Amin , (Bot-b) gives f2 (Bhi ) > d; if Bhi = (1 − λk )S
(so Amin ≤ λk S), then either k = 0 and (Bot-a) applies, or k ≥ 1 and f1 (λk−1 S) ≤ f1 (λk S) ≤ d with
λk−1 S < λk S ≤ Amax triggers (Step k − 1) to give f2 ((1 − λk )S) > d. Strict concavity of f2 between
(1 − λk+1 )S and Bhi yields f2 (S − A) > d, contradiction.
Because f1 (Amin ) ≤ f1 (A) ≤ d holds for every A ∈ [Amin , S], we include f1 (Amin ) ≤ d in the base
constraints of every pass, use the exact lower-empty guard uc > λj (z ′ − g1 ) =⇒ Amin > λj Shi ≥ λj S
(Lean thm30), and use the guard-free upper-empty condition λSlo > Amax =⇒ λS > Amax in (Top)
and (Step k). Remarkably, the Amax bound collapses the entire S5-2.2(ii) bottleneck to just seven
certificates:
 S5-2.2(ii-a) (4D, ua = 0): K = 0 single split λ0 = 19/50 = 0.38, certified by C17–C19;
 S5-2.2(ii-b) (5D, ua ≥ 0): K = 1 one-step grid (λ0 , λ1 ) = (19/50, 2/5), certified by C20–C23.

This completes the proof of Theorem 1.3.

11


Figure 2: (a) Verified 2D BSPTree cover C01 (S3, r = 2, δ0 = 1/3, 4 leaves). (b) Verified leaf counts
and Farkas-Positivstellensatz leaves across all 28 exact-BSPTree certificates (C01–C28).

6

Four-Layer Verification Architecture and Exact BSPTree Certificates

6.1

Layer 1: Pure Init-Only Lean 4.36.0 Formalization (Honest Trust Boundary)

The Lean module lean/Width3TowardsThird.lean and its axiom audit lean/AuditAxioms.lean compile
cleanly in Lean 4.36.0 under -DwarningAsError=true with zero external dependencies (pure Init
only, zero Mathlib, zero sorryAx, zero grind), proving 48 machine-checked theorems: milestone
ordering and > 59.0% BFT gap closure (thm01–thm08); exact S7 (rc ≥ 4), r ≥ 4, S4/S10, S1, S6,
and S2 identities (thm09–thm19); stem monotonicity, z ′ ≤ 1/4, Cross-Layer Bootstrap, simplex
parametrization, global f1 monotonicity (m = 3), concave endpoint positivity, empty-interval
guard, and δ-monotone lift (thm20–thm30); constructive multivariate Bernstein positivity, arbitrarydimension dyadic BSPTree exact covering, inductive volume conservation, and Farkas–Bernstein
Positivstellensatz soundness (thm31–thm42); and the Telescoping Concave–Monotone Grid Lemma
(thm43), chain adjacent-swap exact-1/3 theorem (thm44), S8a order-ideal removal identity (thm45),
Amax -strengthened telescoping grid soundness (thm46), the c0 ≺π b0 /b̃0 closed-form identity (thm47),
and the exact non-double-counted S6 identity (thm48). In transparency of scope, Lean formalizes all
algebraic, arithmetic, and BSPTree/Positivstellensatz soundness layers; the order-theoretic reductions
from posets to the polynomial systems are proved self-containedly in Sections 2–5 and empirically
audited in Layer 4.

6.2

Layers 2, 3, and 4: Pure-Stdlib Zero-Float BSPTree Verifier, 69 Adversarial
Tests, and 3D-DP Audit

All 28 recursive BSPTree certificates (C01.json–C28.json) are independently re-verified from scratch
by verify zero float.py importing only Python’s standard library and scripts/c8 polys.py. A
self-AST audit confirms 0 floating-point literals, 0 ast.Div (/) operators, 0 float() calls, and 0
third-party imports across both files. Every leaf’s Farkas combination is converted to exact integer
multivariate Bernstein coefficients on active degrees only, checking exact volume conservation, nonnegative guard Bernstein coefficients, strict positivity of all Farkas Bernstein coefficients, and exact
Bernstein-to-power round-trip inversion.
Layer 3 (tests/test adversarial.py) passes 69/69 pytest checks (AST traps, all 28 certificates,
9 tampering/mutation rejections, exact algebraic identities, the 14-element poset P = ({u0 } <
A10 + B2 ) + {c0 } verifying non-double-counted C08/C28, and the 23-element poset P23 verifying
both wq = z ′ /(1 + z ′ ) and A ≤ Amax ). Layer 4 runs an exact integer 3D dynamic program over 200
deterministic width-3 posets (40 structured c1 -free/c1 -blocked stems plus 160 diverse random width-3
12


Table 1: All 28 independently verified exact-Z recursive BSPTree certificates (C01–C28) re-verified
from scratch by verify zero float.py (0 floats, 0 /, 0 third-party imports, exact Bernstein→power
round-trip on every leaf).
ID

Regime / Pass

Thm δ0

Dim Leaves (Farkas) Depth Pos. Coeffs SHA-256 (12)

C01
C02
C03
C04
C05
C06
C07
C08
C09
C10
C24
C25
C26
C27
C28

S3 (r = 2, b0 ≺π c0 )
S4 (r = 3, b0 ≺π c0 )
S5-B2 (s ≥ 2)
S9 (r′ = 2, b̃0 ≺π c0 )
S10 (r′ = 3, b̃0 ≺π c0 )
S7 (rc = 2)
S7 (rc = 3)
S6 (rc = 1)
S8b (r′ = 1, b̃0 ≺π c0 )
S2 (r = 1)
S3-c (r = 2, c0 ≺π b0 )
S4-c (r = 3, c0 ≺π b0 )
S9-c (r′ = 2, c0 ≺π b̃0 )
S10-c (r′ = 3, c0 ≺π b̃0 )
S8b-c (r′ = 1, c0 ≺π b̃0 )

1.1
1.1
1.1
1.1
1.1
1.1
1.1
1.1
1.1
1.1
1.1
1.1
1.1
1.1
1.1

1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3

2D
2D
2D
3D
3D
3D
3D
4D
4D
4D
2D
2D
3D
3D
4D

4 (3)
6 (3)
1 (0)
6 (4)
7 (5)
4 (3)
4 (2)
8 (4)
17 (11)
13 (8)
4 (3)
4 (2)
13 (8)
13 (9)
8 (3)

2
4
0
3
5
2
2
3
10
10
2
2
6
6
3

28 af6d3c0a2ce0
42 44cdd9339bf7
6 b57c74794958
92 2de450b316a3
174 97fb0ce860c1
56 634fb6f821af
56 c8b7ecbee632
384 867ded8402cb
1,330 9c95dbd3be31
2,010 36436a9e862e
27 a0226326b4ed
24 693fbecc4827
206 158dcb5cacb0
178 d9f3a3c8eeed
276 618be54c13e6

C11
C12

S1 (r = 1)
S8a (r′ = 1)

1.2
1.2

8/25
8/25

4D
5D

10 (6)
30 (22)

6
8

1,144 39fd35001d1f
5,932 4a20f853d994

C13
C14
C15
C16
C17
C18
C19
C20
C21
C22
C23

S5-0 (uc = 0)
S5-2.1 (c1 ≺π b̃0 )
S5-2.2(i) (a∗1 ≺π b̃0 )
S5-1 (c1 free, all s ≥ 1)
S5-2.2(ii-a) Top (λ0 = 19
)
50
S5-2.2(ii-a) Bot-a (λ0 = 19
)
50
S5-2.2(ii-a) Bot-b (Bmax )
S5-2.2(ii-b) Top (λ1 = 25 )
S5-2.2(ii-b) Bot-a (λ0 = 19
)
50
S5-2.2(ii-b) Bot-b (Bmax )
, 2 ])
S5-2.2(ii-b) Step0 ([ 19
50 5

1.3
1.3
1.3
1.3
1.3
1.3
1.3
1.3
1.3
1.3
1.3

31/100
31/100
31/100
31/100
31/100
31/100
31/100
31/100
31/100
31/100
31/100

2D
2D
2D
4D
4D
4D
4D
5D
5D
5D
5D

5 (2)
3 (1)
3 (0)
19 (12)
40 (21)
72 (33)
13 (7)
53 (38)
136 (71)
52 (31)
139 (71)

4
2
2
11
14
14
6
17
17
12
22

36 7cd4f7192538
32 a773a507507d
24 aab4e8f59860
1,844 9bf88eb60e5e
20,033 b31613586826
31,377 6ae06cb6e080
2,744 1789c3e3659f
148,911 5b3c1a4dfbd0
385,869 d7b252e65578
111,776 604181578b9d
327,441 00cf96e112fc

2–5D

687 (383)

≤ 22

1,042,052 MANIFEST.json

Total 28 exact BSPTree certificates all

–

posets), verifying min δ(P ) = 1/3, 390 MTP2 minimal-pair checks, 100 Cross-Layer Bootstrap checks,
and 78 3-interleaving MTP2 checks with zero violations (Figure 3).

7

Open Problems: The Final Frontier to Full Width-3 Kislitsyn

Open Problem 7.1 (Closing the Final 1/75 Gap on S1 and S8a). Can a depth-3 conservation
identity on P \ {c0 } close S1 and S8a from 8/25 to exact 1/3 when uc + u∗c1 > 0?
Open Problem 7.2 (Closing S5 (s = 1) from 31/100 to 1/3). Because S5-0 (uc = 0) hits an exact
rational ceiling of 6/19 ≈ 0.31579 under 2-element prefix inequalities, reaching 1/3 on S5 (s = 1)
requires incorporating third-layer interactions in Q \ {b̃0 }.
Open Problem 7.3 (Width-4 Breakthrough via Farkas–Bernstein BSPTree). Does the
√ Farkas–
Bernstein Positivstellensatz over recursive BSPTree covers lift the 31-year BFT bound (5 − 5)/10 ≈
0.2763932 unconditionally for all finite width-4 posets?

A

Complete Explicit Polynomial Systems for All 28 Certificates
(C01–C28)

Every valid poset point in a given regime satisfies Pi ≤ 0 for every unguarded
P polynomial Pi below
(and for every guarded polynomial Pi whenever its guard Gi ≥ 0). Certifying i wi Pi > 0 (wi ∈ Z>0 )
13


Figure 3: (a) Exact closed-form partition defect curves Drc (q) ≥ 0 for S7 (rc ≥ 4) at δ = 1/3 above
q(5−3q)
the exact rational envelope 4(1−q)(4−3q)
(Proposition 3.2). (b) Exact integer 3D-DP distribution of
δ(P ) across 200 audited width-3 posets (min δ(P ) = 1/3, 0 violations).
on every dyadic leaf of the root domain D proves infeasibility at δ0 (and hence for all δ ≤ δ0 , Lean
thm28). All polynomial definitions match scripts/c8 polys.py verbatim.
Theorem 1.1 (δ0 = 1/3, Certificates C01–C10 and C24–C28).
 C01 (S3, r = 2, b0 ≺π c0 ): D = [0, 1/3]2 in (y, z), x = 1 − y − z, v1A = y(1 − z), v1B,num =
d − y(1 + z), WA = d, WB = z(3 − 2y), Dv = 1 + 2z, Da = 1 + 3z. Polys: (1 − y − 2v1A − W )Da − d
and ((1 − y − W )Dv − 2v1B,num )Da − dDv for W ∈ {WA , WB }, plus xyDv − v1B,num .
 C02 (S4, r = 3, b0 ≺π c0 ): D = [0, 1/3]2 in (y, z), vA = 3y(1 − z), vB,num = 3(d − y(1 + z)),
WA = d, WB = z(4 − 3y), Dv = 2 + 2z, Da = 1 + 4z. Polys: (1 − y − vA − W )Da − d and
((1 − y − W )Dv − vB,num )Da − dDv for W ∈ {WA , WB } (Lemma 3.3).
 C03 (S5-B2, s ≥ 2): D = [0, 1/4] × [0, 1/3] in (z, y), x = 1 − z − y, gb = zy, gg = z − 2z 2
(Lemma 5.1(2) at Dg = 1/2), gmax = y(z + y), gd2,num = 2x(1 + 2y − xy) − 1 (Lemma 5.1(1) at
d/(1 − q) ≤ 1/2), H0 (g) := 3y + 6g − 4zy − 1. Polys: H0 (gb ), H0 (gg ), 2x(3y − 4zy − 1) + 6gd2,num ,
gg − gmax , gd2,num − 2xgmax .
 C04 (S9, r′ = 2, b̃0 ≺π c0 ) & C05 (S10, r′ = 3, b̃0 ≺π c0 ): D = [0, 1/3]2 × [0, 1/2] in (q, y, z),
Z = (1 − q)z, WA = (d − q)/(1 − q), WB = z(r′ + 1 − r′ y). Polys: Z − q, y(1 + Z) − d, y + z − 1,
plus the 4 cleared min-sum combinations of (vA , vB ) and (WA , WB ) with Da = 1 + (r′ + 1)Z and
Dv = 1 + 2Z (S9) or 2 + 2Z (S10).
 C06 (S7, rc = 2) & C07 (S7, rc = 3): D = [0, 1/3]2 × [0, 1/2] in (q, y, z), Z = (1 − q)z,
VA = d/(1 − q), VB = y((rc + 1) − rc z), Da = 1 + (rc + 1)y, wA = rc z(1 − y), Dw = 1 + 2y (rc = 2)
or 2 + 2y (rc = 3), wB,omq = rc (d − q − Z(1 + y)). Polys: Z − q, q + Z(1 + y) − d, y(1 + Z) − d,
y + z − 1, plus the 4 cleared min-sum combinations of (wA , wB ) and (VA , VB ).
 C08 (S6, rc = 1): D = [0, 1/3]2 × [0, 1/2] × [0, 1] in (q, y, z, sv ), x = 1 − y − z, Z = (1 − q)z,
v1 = y(x + sv y), ulo := x − v1 − z(1 − y) ≤ u (Lean thm18). Polys: Z − q, q + Z(1 + y) − d,
y(1 + Z) − d, y + z − 1, y + (1 − q)(v1 + yz + 3v1 z) − d (Lean thm48), (1 − q)ulo (x + 2v1 ) − dx.
 C09 (S8b, r′ = 1, c0 ≺π ã1 , b̃0 ≺π c0 ): D = [0, 1/3]2 × [0, 1/2] × [0, 1] in (q, y, z, sv ), ulo,A =
x − v1 − z(1 − y), ulo,B,omq = (1 − q)(x − v1 ) − (d − q − Z). Polys: Z − q, y(1 + Z) − d,
q + Z(1 + x) − d, y + z − 1, (1 − q)ulo,A (x + 2v1 ) − dx, ulo,B,omq (x + 2v1 ) − dx, ulo,A (1 + 2Z) − d,
ulo,B,omq (1 + 2Z) − d(1 − q).
 C10 (S2, r = 1, c0 ≺π a1 , b0 ≺π c0 by symmetry): D = [0, 1/3]2 × [0, 1]2 in (y, z, sv , sw ),
x = 1 − y − z, v1 = y(x + sv y), w1 = z(x + sw z), u = x − v1 − w1 , qhi,num = d − y(1 + z − w1 ), βlo =

14


(y−v1 )(1−y)−qhi,num , uc,lo = (z−w1 )(1−y)−qhi,num . Polys: v1 +w1 −x, y(1+z−w1 )+yz(1−y)−d,
z + w1 + uz − d, u(x + 2v1 ) − dx, u((x + 2v1 )(1 − y) + 3xβlo ) − dx(1 − y), u(x + 2w1 ) − dx,
u((x + 2w1 )(1 − y) + 3xuc,lo ) − dx(1 − y).
 C24 (S3-c, r = 2, c0 ≺π b0 ) & C25 (S4-c, r = 3, c0 ≺π b0 ): D = [0, 1/3]2 in (y, z), Vy =
y((r + 1) − rz), wA = rz(1 − y), Dw = 1 + 2y (r = 2) or 2 + 2y (r = 3), wB,num = r(d − z(1 + y)),
Da = 1 + (r + 1)z. Polys: y(1 + z) − d, z(1 + y) − d, plus the 4 cleared combinations of V ∈ {d, Vy }
and W ∈ {z + wA , z + wB,num /Dw } in (1 − V − W )Da − d.
 C26 (S9-c, r′ = 2, c0 ≺π b̃0 ) & C27 (S10-c, r′ = 3, c0 ≺π b̃0 ): D = [0, 1/3]2 × [0, 1/2] in (q, y, z),
′
d−q
′
′
Z = (1 − q)z, VA = d/(1 − q), VB = y((r′ + 1) − r′ z), WA = r r+1
′ 1−q , WB = z((r + 1) − r y),
′
Da = 1 + (r + 1)Z. Polys: Z − q, q + Z(1 + y) − d, y(1 + Z) − d, y + z − 1, plus the 4 cleared
combinations of (VA , VB ) and (WA , WB ) in (1 − V − W )Da − d.
 C28 (S8b-c, r′ = 1, c0 ≺π ã1 , c0 ≺π b̃0 ): D = [0, 1/3]2 × [0, 1/2] × [0, 1] in (q, y, z, sv ), x = 1 − y − z,
Z = (1 − q)z, v1 = y(x + sv y), ulo = x − v1 − z(1 − y). Polys: Z − q, q + Z(1 + y) − d, y(1 + Z) − d,
y + z − 1, (1 − q)(y + v1 ) − d, (1 − q)((y + v1 )x + ulo v1 ) − dx, (1 − q)ulo (x + 2v1 ) − dx, ulo (1 + 2Z) − d.

Theorem 1.2 (δ0 = 8/25 = 0.32, Certificates C11–C12).
 C11 (S1): D = [0, 8/25]2 × [0, 1]2 in (y, z, sv , sw ). Polys: v1 + w1 − x, y + yz − d, yx + v1 w1 − dx,
u(x + 2w1 ) − dx, ((z + w1 + yz)x + 2v1 w1 ) − dx, ((z + w1 )x + 3v1 w1 ) − dx.
 C12 (S8a): D = [0, 8/25]2 × [0, 8/17] × [0, 1]2 in (q, y, z, sv , sw ), Z = (1 − q)z. Polys: Z − q,
y + z − 1, v1 + w1 − x, y(1 + Z) − d, yx + (1 − q)(2v1 w1 − zyx) − dx, u(x + 2(1 − q)w1 ) − dx,
qx + (1 − q)((z + w1 + yz)x + 2v1 w1 ) − dx, qx + (1 − q)((z + w1 )x + 3v1 w1 ) − dx.

Theorem 1.3 (δ0 = 31/100 = 0.31, Certificates C13–C23). Set zmax = 31/69, x = 1 − z − y,
Dg = 1 − d(1 + z), gb = zy, gmax = y(z + y), gg,num = zDg − z 2 , gd2,num = x(1 + 2y − xy) − d(1 + z).
 C13 (S5-0), C14 (S5-2.1), C15 (S5-2.2(i)): D = [0, 31/69] × [0, 31/100] in (z, y) (all derived in
Lemma 5.1). With H0,base = (y − d)(1 + z) − zy, guc0 = z − x(1 − y), Bc1,base = y(1 + x) − d(1 + z),
and cg = 2 + 3x, every lower bound g1 ≥ gnum /Dden (gb with Dden = 1; guc0 with 1; gg,num
with Dden = Dg > 0; gd2,num with Dden = x > 0) is cleared by Dden before substitution: e.g.
H0,base Dg + 2gg,num , H0,base x + 2gd2,num , gg,num − gmax Dg , gd2,num − gmax x, and analogously with
Bc1,base + 2(1 + x)g (C14) and Bc1,base + cg g (C15).
 C16 (S5-1, c1 free, all s ≥ 1): D = [0, 31/69] × [0, 31/100] × [0, 1]2 in (z, y, sα , sg ) with
Lemma 2.3 (α, g1 , β), uc,lo = z − g1 − (x − α), thi = (x + sα y)(α + g1 ). Polys: (1 − d)(z + uc,lo ) − d,
g1 ((1 − d)(2z − g1 ) − d) − (1 − d)zthi , (1 − d)(x + α + βx) − d, (1 − 2d)(z − g1 ) − (1 − d)z 2 ,
(1 − 2d − (1 − d)(z + g1 ))(z − g1 ) − (1 − d)z(z + y)β, y + (1 − d)(2g1 − zy) − d, z(y − d) + (1 −
d)(z(2g1 − zy) + (3g1 − zy)uc,lo ).
 C17–C19 (S5-2.2(ii-a), 4D, ua = 0, K = 0: λ0 = 19/50) & C20–C23 (S5-2.2(ii-b), 5D, ua =
sua (x − α − xz), K = 1: (λ0 , λ1 ) = (19/50, 2/5)): Domain D = [0, 31/69] × [0, 31/100] × [0, 1]2 or 3 .
With µ = x − α − ua , uc = z − g1 − µ, thi,1,x = x(x + sα y)(α + g1 ) − αua , zS1,x = xµ − thi,1,x
(setting x-clearing to 1 in ii-a), g2,lo,z = (1 − z − g1 − d(1 + z))(z − g1 ), thi,2a,z = g1 (g1 + µ),
thi,2b,z = thi,2a,z − g2,lo,z , and z 2 S2a = zµ − thi,2a,z :

– Base polynomials (all 15 unguarded): g1 + µ − z, α + xz − x (or xz − µ), x + α + βx − d(1 + z),
(1 − d(1 + z))(z − g1 ) − z 2 , g2,lo,z − z(z + y)β, z((y − d)(1 + z) + 2g1 − zy) + 2uc g1 , bootstraps
z(x + sα y)g1 − thi,2a,z , zαµ − xthi,2a,z , g1 µ − thi,2b,z , z(x + sα y)g1 − thi,2b,z , zαµ − xthi,2b,z ,
xg1 µ − zthi,1,x , and f1 (Amin ) ≤ d polynomials z(2uc − d(1 + z)) + 3µuc , z 2 (2uc − d(1 + z)) +
3uc (zµ + z 2 S2a − µuc ), and xz 2 (2uc − d(1 + z)) + 3uc (xzµ + z · zS1,x − xµuc ).
– Amax upper-empty and grid polynomials (λ ∈ {19/50, 2/5}): Guard-free Amax upper-empty
polynomials λz · zS1,x − xuc (z − g1 ) and λz 2 S2a − uc (z − g1 ); cleared f1 (λS) − d using zS1,x

15


(guarded by zS1,x ≥ 0) and z 2 S2a (guarded by z 2 S2a ≥ 0):

(2uc − d(1 + z))x2 + 3λx · zS1,x µ + 3λ(1 − λ)(zS1,x )2 ,

(2uc − d(1 + z))z 2 + 3λz · z 2 S2a µ + 3λ(1 − λ)(z 2 S2a )2 ;
cleared f2 ((1−λ)S)−d (same guards) replacing 2uc 7→ ua , 3λ 7→ 3(1−λ), 3λ(1−λ) 7→ 5λ(1−λ);
lower-empty polynomial uc − λ(z − g1 ) (unguarded); and guard-free Bot-b (B = S − Amin ):
ua xz 2 + (z · zS1,x − xµuc )(3z + 5uc ) − dxz 2 (1 + z) and ua z 2 + (z 2 S2a − µuc )(3z + 5uc ) − dz 2 (1 + z).

References
[1] M. Aigner, A note on merging, Order 2 (1985), 257–264.
[2] G. Brightwell, Semiorders and the 1/3–2/3 conjecture, Order 5 (1989), 369–380.
[3] G. Brightwell, Balanced pairs in partial orders, Discrete Math. 201 (1999), 25–52.
[4] G. Brightwell, S. Felsner, and W. T. Trotter, Balancing pairs and the cross product conjecture,
Order 12 (1995), 327–349.
[5] L. Eriksson, Breaking the 31-year Brightwell–Felsner–Trotter barrier for width-3 posets, AIRR
Preprint ARR-2026-0PQH1RMQ6R8MGBR6 (2026).
[6] L. Eriksson, Breaking 3/10 for width-3 posets via second-layer MTP2 geometry and exact Bernstein
certificates, AIRR Preprint ARR-2026-4FQQYZNT938TNSXG (2026).
[7] J. Kahn and M. Saks, Balancing poset extensions, Order 1 (1984), 113–126.
[8] N. Linial, The information-theoretic bound is good for merging, SIAM J. Comput. 13 (1984),
795–801.
[9] R. P. Stanley, Two combinatorial applications of the Aleksandrov–Fenchel inequalities, J. Combin.
Theory Ser. A 31 (1981), 56–65.

16
