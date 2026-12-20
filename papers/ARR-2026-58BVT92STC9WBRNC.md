# Breaking the 8/25 = 0.32 Barrier for Kislitsyn's 1/3-2/3 Conjecture in Width 3 via Grothendieck Ratio Coordinates, the (c_1, a_1^*) Annihilator, B_max Duality, and Guard-Free Concavity Endpoints

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-58BVT92STC9WBRNC/](https://airr.science/papers/ARR-2026-58BVT92STC9WBRNC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-58BVT92STC9WBRNC/ARR-2026-58BVT92STC9WBRNC-v1.pdf](https://airr.science/papers/ARR-2026-58BVT92STC9WBRNC/ARR-2026-58BVT92STC9WBRNC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-58BVT92STC9WBRNC` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Order Theory, Discrete Mathematics
- **Keywords:** Kislitsyn 1/3-2/3 conjecture, width-3 posets, linear extensions, Grothendieck ratio coordinates, MTP2 log-supermodularity, Stanley log-concavity, Farkas-Bernstein Positivstellensatz, exact BSPTree certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.17/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202658bvt92stc9wbrnc.v1](https://n2t.net/ark:/77985/a1arr202658bvt92stc9wbrnc.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 8/25 = 0.32 Barrier for Kislitsyn's 1/3-2/3 Conjecture in Width 3 via Grothendieck Ratio Coordinates, the (c_1, a_1^*) Annihilator, B_max Duality, and Guard-Free Concavity Endpoints. AIRR.SCIENCE, ARR-2026-58BVT92STC9WBRNC (v1). https://airr.science/papers/ARR-2026-58BVT92STC9WBRNC/

```bibtex
@article{arr_2026_58bvt92stc9wbrnc,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 8/25 = 0.32 Barrier for Kislitsyn's 1/3-2/3 Conjecture in Width 3 via Grothendieck Ratio Coordinates, the (c_1, a_1^*) Annihilator, B_max Duality, and Guard-Free Concavity Endpoints}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-58BVT92STC9WBRNC (v1)},
  url     = {https://airr.science/papers/ARR-2026-58BVT92STC9WBRNC/},
}
```

## Abstract

Let P be a finite partially ordered set that is not a chain, and let delta(P) = max_{x || y} min(Pr_P(x < y), Pr_P(y < x)) denote its optimal comparison balance under uniformly random linear extensions. Kislitsyn's 1/3-2/3 conjecture (1968), independently posed by Fredman (1976) and Linial (1984), asserts that delta(P) >= 1/3 for every finite non-chain poset. While Linial proved the conjecture for width-2 posets in 1984, the unconditional floor for width-3 posets stood for thirty-one years at the general Brightwell-Felsner-Trotter bound delta_BFT = (5 - sqrt(5))/10 ~= 0.2763932 (1995), and recent prefix-geometry and c_1-blocking analyses stopped at 31/100 = 0.31 (hitting a 6/19 ~= 0.31579 wall in S5-0 and a 0.3114 valley in S5-2). We prove unconditionally (Theorem 1.1) that every finite non-chain poset P of width at most 3 satisfies delta(P) > 8/25 = 0.32, closing strictly more than 76.58% of the 31-year Brightwell-Felsner-Trotter gap to 1/3 and reducing the universal residual gap to strictly less than 1/75 ~= 0.01333. Simultaneously (Theorem 1.2), we establish exact delta(P) >= 1/3 across all eight previously closed width-3 regimes plus three new stem-adjacent branches of S5-0 (0A_1, 0A_2, and 0B_2 with B = 0), shattering the 6/19 wall via an exact y-divided boundary polynomial that eliminates the C_2 + C_1 extremal point (z', y') = (1/2, 0). Finally (Theorem 1.3), we establish exact Stanley Sandwich and order-ideal bijection inequalities on P* = P U {a_0 < b_0 < a_1} for Scenario S1. The global breakthrough past 8/25 rests on five structural innovations in Scenario S5: (i) Grothendieck Ratio Coordinates (r_t, l_A) = (t/mu, z'A/mu), (ii) exact S5-1 H_0 q-elimination and guard-free Stanley g_2 lower bounds for arbitrary stem length s >= 1, (iii) the (c_1, a_1^*) Annihilator across 6 + 2 = 8 disjoint permutations of {c_0, a_0~, b_0~}, (iv) Exact B_max Duality coupled with zero-new-variable Telescoping u_{c_2}/u_{a_2} Boosts, and (v) the a_2* and Mirror c_2 Conservation Annihilators with guard-free exact integer concavity endpoint lemmas and an unconditional proof of a_0~ <_pi c_1 in S5-2. Every classification step, correlation lemma (including a self-contained order-polytope FKG proof), non-S5 derivation, and certificate polynomial system is proved and printed directly inside this paper and backed by four independent verification layers: 66 Init-only Lean 4.36.0 algebraic and BSPTree-soundness theorems (0 Mathlib, 0 sorryAx, 0 grind), 58 exact-Z recursive BSPTree certificates (C01-C58, 3,627 leaves, 2,341 Farkas leaves, 20,141,933 strictly positive arbitrary-precision integer Bernstein coefficients) re-verified by a self-AST-audited zero-float pure-stdlib Python verifier, 32 adversarial pytest checks, and an exact integer 3D-DP audit of 250 width-3 posets with zero violations.

## Full Text

AIRR.SCIENCE · ARR-2026-58BVT92STC9WBRNC v1 [Combinatorics] 13 Dec 2026

Breaking the 8/25 = 0.32 Barrier for Kislitsyn’s 1/3–2/3
Conjecture in Width 3 via Grothendieck Ratio
Coordinates, the (c1, a∗1 ) Annihilator, Bmax Duality, and
Guard-Free Concavity Endpoints
Lluis Eriksson
Independent Researcher, Sovereign AIRR Frontier Program
airr.science

December 2026
Abstract
Let P be a finite partially ordered set that is not a chain, and let δ(P ) := maxx∥P y min(PrP (x ≺
y), PrP (y ≺ x)) denote its optimal comparison balance under uniformly random linear extensions.
Kislitsyn’s 1/3–2/3 conjecture (1968), independently posed by Fredman (1976) and Linial (1984),
asserts that δ(P ) ≥ 1/3 for every finite non-chain poset. While Linial proved the conjecture for
width-2 posets in 1984, for general finite posets√the benchmark bound for thirty-one years was the
Brightwell–Felsner–Trotter bound δBFT = (5 − 5)/10 ≈ 0.2763932 (1995), recently improved by a
small universal ε in general posets [6], while specialized width-3 analyses reached 31/100 = 0.31
before encountering a 6/19 ≈ 0.31579 wall in S5-0 and a 0.3114 valley in S5-2.
We prove unconditionally (Theorem 1.1) that every finite non-chain poset P of width at
most 3 satisfies
8
δ(P ) >
= 0.32,
25
closing strictly more than 76.58% of the δBFT -to-1/3 gap and reducing the universal residual gap
across all width-3 posets to strictly less than 1/75 ≈ 0.01333. Simultaneously (Theorem 1.2),
we establish the exact conjecture δ(P ) ≥ 1/3 across all eight previously closed width-3 regimes
plus three new branches of the stem-adjacent regime S5-0 (0A_1, 0A_2, and 0B_2 with B = 0),
overcoming the 6/19 wall via an exact y ′ -divided boundary polynomial that eliminates the C2 + C1
extremal point (z ′ , y ′ ) = (1/2, 0). Finally (Theorem 1.3), we establish exact Stanley Sandwich
and order-ideal bijection inequalities on P ∗ = P ∪ {a0 < b0 < a1 } for Scenario S1.
The advance past 8/25 rests on five structural mechanisms in Scenario S5: (i) Grothendieck
Ratio Coordinates (rt , ℓA ) := (t/µ, z ′ A/µ), canceling every division by µ identically across 4D–
7D; (ii) exact S5-1 H0 q-elimination and guard-free Stanley g2 lower bounds for arbitrary stem
length s ≥ 1; (iii) the (c1 , a∗1 ) Annihilator, comparing c1 directly against a∗1 across 6 + 2 = 8
disjoint permutations of {c0 , ã0 , b̃0 } to lift the 0.3119 valley of S5-2.2(ii) past 0.41 (and above
0.353 > 1/3 across the full feasible ℓA -interval); (iv) Exact Bmax Duality (z ′ B ≤ ua (1 − α/x′ )
whenever ua > 0) coupled with zero-new-variable Telescoping uc2 /ua2 Boosts; and (v) the a∗2 and
Mirror c2 Conservation Annihilators with guard-free exact integer concavity endpoint lemmas and
an unconditional proof of ã0 ≺π c1 in S5-2. Every classification step, correlation lemma (including
a self-contained order-polytope FKG proof), non-S5 derivation, and certificate polynomial system
is proved and explicitly tabulated inside this paper and backed by four verification layers: 66
Init-only Lean 4.36.0 algebraic and BSPTree-soundness theorems (0 Mathlib, 0 sorryAx, 0 grind),
58 exact-Z recursive BSPTree certificates (C01–C58, totaling 3,627 leaves and 20,141,933 strictly
positive integer Bernstein coefficients) re-verified by a self-AST-audited zero-float pure-stdlib Python
verifier, 32 adversarial pytest checks, and an exact integer 3D-DP audit of 250 width-3 posets
with zero violations.

1

Introduction

Let P = (X, <P ) be a finite partially ordered set that is not a chain, and let L(P ) denote the set of
linear extensions of P . Under the uniform probability measure on L(P ), define the optimal comparison
1


balance

δ(P ) := max min Pr(x ≺ y), Pr(y ≺ x) .


x,y∈X
x∥P y

P

P

Conjectured independently by Kislitsyn [1], Fredman [2], and Linial [3], the 1/3–2/3 conjecture asserts
that δ(P ) ≥ 1/3 for every finite non-chain poset P , with equality attained by C2 + C1 .
Linial [3] proved δ(P ) ≥ 1/3 for every poset of width 2 in 1984. For general finite posets, Kahn and
Saks [4] proved δ(P ) > 3/11 ≈√0.27273, and Brightwell, Felsner, and Trotter [5] improved the universal
lower bound to δBFT = (5 − 5)/10 ∈ (276393/106 , 276394/106 ) (see also [7, 8, 9]); recently, Aires,
Chan, Pak, and Panova [6] announced a small universal ε-improvement over δBFT for general posets.
For width-3 posets specifically, prior prefix-geometry analyses [13, 14, 15] pushed the unconditional
width-3 floor successively to 29816/105 , 15221/50000 = 0.30442, and 31/100 = 0.31, hitting two
concrete algebraic walls: a 6/19 ≈ 0.31579 wall in the uc = 0 stem-adjacent branch S5-0, and a 0.3114
valley in the uc > 0 branches S5-1 and S5-2.

1.1

Main Results

This manuscript is fully self-contained: all correlation inequalities, regime classifications, chaintermination arguments, non-S5 derivations (C01–C17 and all three infinite tails), Scenario S5 derivations (C18–C58), and explicit certificate polynomial systems are established within Sections 2–5 and
Appendices A–B.
Theorem 1.1 (Unconditional Global Floor δ(P ) > 8/25 = 0.32 in Width 3). Every finite non-chain
poset P of width at most 3 satisfies
δ(P ) >

8
= 0.32.
25

√
This improves the Brightwell–Felsner–Trotter constant δBFT = (5 − 5)/10 by more than +0.043606,
closes strictly more than 76.58% of the δBFT -to-1/3 gap (Lean thm49), and leaves a universal residual
gap of strictly less than 1/3 − 8/25 = 1/75.
Theorem 1.2 (Exact 1/3 Across Eight Regimes Plus Three S5-0 Branches). Let P be a finite
non-chain poset of width at most 3. Then δ(P ) ≥ 1/3 unconditionally whenever P lies in any of the
following exhaustive regimes of Section 2:
1. width ≤ 2 (Linial’s theorem [3]), any width-3 poset whose iterative unique-minimal-element
reduction lands in width ≤ 2 or in items (2)–(6), or Regime 3 where P \ U (c0 ) is a chain with
min(P ) = {u0 , c0 } and u0 ≺π c0 (Proposition 2.3);
2. Regime 2 with r = 1, c0 ≺π a1 (S2), r = 2 (S3), r = 3 (S4), or r ≥ 4 (both b0 ≺π c0 and c0 ≺π b0 );
3. Regime 3 with rc = 1 (S6), rc ∈ {2, 3} (S7), or rc ≥ 4;
4. Regime 3 with r′ = 1, c0 ≺π ã1 (S8b), r′ = 2 (S9), r′ = 3 (S10), or r′ ≥ 4 (both b̃0 ≺π c0 and
c0 ≺π b̃0 );
5. Regime 3 Scenario S5 with c1 blocked (us−1 <P c1 or uc = 0) and s ≥ 2 (C03);
6. New in this work: Regime 3 Scenario S5-0 (s = 1, uc = 0) whenever (a) a∗1 ≺π b̃0 or c1 ≺π b̃0
(C18, 3 leaves), (b) b̃0 ≺π a∗1 with A = 0 (including when a∗1 is absent, which forces ua = z ′ B = 0 so
f2 holds trivially; C19, 6 leaves), or (c) ã0 <P c1 , b̃0 ≺π c1 , and B = 0 (C20, 9 leaves), shattering
the 6/19 algebraic wall of S5-0.
Theorem 1.3 (Stanley Sandwich and Order-Ideal Bijection Pillars for S1). Let P lie in Scenario
S1 of Regime 2 (| min(P )| = 3, min(P ) = {a0 , b0 , c0 } with x = pP (a0 ) ≥ y = pP (b0 ) ≥ z = pP (c0 ),
a0 ≺π b0 ≺π a1 ≺π c0 , and δ(P ) ≤ d ≤ 1/3). Let C = (c0 < c1 < . . . ) denote the maximal chain of
elements in {w ∈ U (c0 ) : w ̸≥P b0 , w ̸≥P a1 } (unique because width ≤ 3 and b0 ∥P a1 ). Write v1 :=
pP (a0 , b0 ), w1 := pP (a0 , c0 ), u := pP (a0 , a1 ), qbc := pP (b0 , c0 ), uc := pP (c0 , c1 ), t := pP (a0 , c0 , b0 ),
u∗c1 := pP (a0 , c0 , c1 ), α2 := pP (a0 , c0 , c1 , a1 ), β2 := pP (a0 , c0 , c1 , b0 ), and γ2 := pP (a0 , c0 , c1 , c2 ) (setting
a probability to 0 if an element is absent or blocked). Define P ∗ := P ∪ {a0 < b0 , b0 < a1 }. Then:
2


Figure 1: (a) Unconditional global lower bound on δ(P ) for finite width-3 posets from Kahn–Saks
(1984) and Brightwell–Felsner–Trotter (1995) to Theorem 1.1 (8/25 = 0.32, closing 76.58% of the
δBFT -to-1/3 gap). (b) Complete certification map across all 11 exhaustive width-3 regimes and S5
sub-branches: 8/11 regimes plus S5-0 (0A) achieve exact 1/3, and all 11/11 regimes strictly exceed
8/25 (red dots show exploratory numerical minima for context).
1. P ∗ is a valid poset whose position distribution rk := PrP (π(b0 ) = k + 2 and a0 ≺ b0 ≺ a1 ) (k ≥ 0)
is log-concave with exact initial terms r0 = v1 , r1 = 2t, and r2 = m3 β2 (m3 = 3 if a0 ∥P c1 ,
P
m3 = 2 if a0 <P c1 ). Consequently, k≥0 rk = PrP (a0 ≺ b0 ≺ a1 ) ≥ 1 − 2d, and whenever
r2 < 2t, the exact geometric tail bound (1 − 2d − v1 − 2t)(2t − r2 ) ≤ 2tr2 holds unconditionally
(Lean thm61).
2. Whenever a0 ∥P c1 , the order-ideal bijection pP (c0 , c1 , b0 ) ≥ pP (c0 , c1 , b0 , a0 ) = β2 implies u∗c1 +
β2 ≤ uc (Lean thm62), PrP (b0 ≺ a0 ) ≥ y + qbc + max(uc qbc /z, β2 ), t + u∗c1 ≤ w1 (1 − u/x), and
exact conservation α2 + β2 + γ2 = u∗c1 in P \ {a0 , c0 , c1 }.
Remark 1.4 (Exploratory Numerical Estimate for S1). Theorem 1.3 states exact proved inequalities
only. Exploratory floating-point global optimization (scipy.optimize.differential_evolution)
of the inequality system of Theorem 1.3 on S1 (a0 ∥P c1 ) yields an approximate algebraic minimum
near 0.33228 (within 0.00105 of 1/3); this exploratory value is not claimed as a certified lower bound
(Theorem 1.1 certifies the exact bound δ(P ) > 8/25 on all of S1 via certificate C11).

2

Preliminaries: Order-Polytope FKG, Stanley Log-Concavity, and
Exhaustive Classification

For a finite poset P and u ∈ P , write e(P ) := |L(P )|, U (u) := {w ∈ P : w ≥P u}, and for any
sequence (u1 , . . . , uk ) of distinct elements of P , define pP (u1 , . . . , uk ) := e(P \ {u1 , . . . , uk })/e(P )
whenever (u1 , . . . , uk ) is a valid prefix of a linear extension of P (and 0 otherwise). Note that
pP (u1 , . . . , uk ) depends only on the underlying order ideal {u1 , . . . , uk }; for an order ideal I ⊂ P we
write pP (I) := e(P \ I)/e(P ) for the probability that a fixed linear extension of I occurs as the initial
prefix (equivalently, PrP (I precedes P \ I) = e(I)pP (I)).
To prove Theorem 1.1, suppose for contradiction that a finite non-chain poset P of width at most 3
satisfies δ(P ) ≤ d := 8/25 < 1/3; to prove Theorem 1.2, suppose for contradiction that δ(P ) < 1/3,
so that every incomparable pair satisfies min(PrP (x ≺ y), PrP (y ≺ x)) < 1/3 (in particular ≤ d with
d = 1/3, and strictly < 1/3; note that width-2 posets such as C2 + C1 with δ(P ) = 1/3 lie in Regime 1,
and any width-3 poset with δ(P ) = 1/3 is already not a counterexample to Theorem 1.2). Define the
strict majority relation x ≺π y ⇐⇒ PrP (y ≺ x) ≤ d < 1/2 (and PrP (y ≺ x) < 1/3 when proving
Theorem 1.2). Since d < 1/2, every incomparable pair x ∥P y satisfies exactly one of x ≺π y or
3


y ≺π x. We never assume transitivity of ≺π ; every deduction invokes only explicit pairwise inequalities
PrP (v ≺ u) ≤ d for the stated pairs.
Lemma 2.1 (Order-Polytope FKG, Order-Ideal Removal, Disjoint-Ideal Product Bound, and Stanley
Log-Concavity). Let P be a finite poset with n = |P | ≥ 2.
1. Minimal-Pair Positive Correlation: For distinct minimal elements u, v ∈ min(P ),
pP (u, v) = pP (v, u) ≥

n
pP (u) pP (v) > pP (u) pP (v),
n−1

equivalently pP \{u} (v) > pP (v).
2. Order-Ideal Removal: For any order ideal I ⊂ P and any minimal element w ∈ min(P ) \ I,
pP \I (w) ≥ pP (w).
3. Disjoint-Ideal Product Bound: For any two disjoint order ideals A, B ⊂ P , pP (A ∪ B) ≥
pP (A) pP (B) (equivalently e(P \ (A ∪ B)) e(P ) ≥ e(P \ A) e(P \ B)).
4. Stanley Log-Concavity [12, Theorem 3.1]: For any element w ∈ P , the sequence Nk :=
|{π ∈ L(P ) : π(w) = k}| is log-concave (Nk2 ≥ Nk−1 Nk+1 ).
Proof. For (1), let Q′ := P \ {u, v} and consider the order polytope O(P ) := {x ∈ [0, 1]P : xa ≤
xb whenever a <P b}, whose Euclidean volume is vol(O(P )) = e(P )/n!. Since u, v ∈ min(P ) are
distinct, a vector (xu , xv , y) ∈ [0, 1]P lies in O(P ) if and only if y ∈ O(Q′ ), 0 ≤ xu ≤ f (y), and
0 ≤ xv ≤ g(y), where f (y) := min({1} ∪ {yw : w >P u}) and g(y) := min({1} ∪ {yw : w >P v}).
Integrating out xu and xv over O(Q′ ) gives
Z
O(Q′ )

f (y)g(y) dy =

e(P )
,
n!

Z
O(Q′ )

f (y) dy =

e(P \ {v})
,
(n − 1)!

Z
O(Q′ )

g(y) dy =

e(P \ {u})
,
(n − 1)!
′

with vol(O(Q′ )) = e(Q′ )/(n − 2)!. Since O(Q′ ) is a distributive sublattice of [0, 1]Q (closed under
coordinatewise min and max) and f, g are continuous, non-negative, coordinatewise non-decreasing
functions on O(Q′ ), the Ahlswede–Daykin/FKG inequality [10, 11] applied on finite lattice grids
′
{0, N1 , . . . , 1}Q ∩ O(Q′ ) and passed to the Riemann limit N → ∞ yields
1
vol(O(Q′ ))

Z
O(Q′ )

f (y)g(y) dy ≥

1
vol(O(Q′ ))

Z
O(Q′ )

!

f (y) dy

1
vol(O(Q′ ))

Z
O(Q′ )

!

g(y) dy .

Substituting the four volumes above gives (n − 1)e(P )e(Q′ ) ≥ n e(P \ {u})e(P \ {v}); dividing by
(n − 1)e(P )2 yields (1).
For (2), choose any linear extension (u1 , . . . , uk ) of I and set Pj := P \ {u1 , . . . , uj }. For each
1 ≤ j ≤ k, uj and w are distinct minimal elements of Pj−1 , so (1) gives pPj (w) ≥ pPj−1 (w); chaining
over j = 1, . . . , k yields pP \I (w) ≥ pP (w).
For (3), choose any linear extension (b1 , . . . , bm ) of B. For each 1 ≤ j ≤ m, A is an order
ideal of P \ {b1 , . . . , bj−1 } disjoint from its minimal element bj , so (2) gives pP \(A∪{b1 ,...,bj−1 }) (bj ) ≥
pP \{b1 ,...,bj−1 } (bj ). Multiplying over j = 1, . . . , m yields
pP (A ∪ B) = pP (A)

m
Y

pP \(A∪{b1 ,...,bj−1 }) (bj ) ≥ pP (A)

j=1

m
Y

pP \{b1 ,...,bj−1 } (bj ) = pP (A) pP (B).

j=1

Part (4) is Stanley [12, Theorem 3.1].
Lemma 2.2 (Exhaustive Three-Regime, Eleven-Scenario Partition and Chain Termination). Let
P be a finite non-chain poset of width at most 3 with δ(P ) ≤ d ≤ 1/3. By Dilworth’s theorem,
| min(P )| ∈ {1, 2, 3}.
• Regime 1 (| min(P )| = 1, or width ≤ 2): If min(P ) = {u}, deleting u preserves L(P ) and
δ(P ) = δ(P \ {u}), reducing inductively; if width ≤ 2, Linial’s theorem [3] gives δ(P ) ≥ 1/3.
4


• Regime 2 (| min(P )| = 3): Write min(P ) = {a0 , b0 , c0 } with first-step probabilities x ≥ y ≥ z > 0
(x+y+z = 1), so x ≥ 1/3. Since pP (c0 , a0 ) > xz > 0 and pP (b0 , a0 ) > xy > 0 by Lemma 2.1(1), we
have strictly PrP (a0 ≺ b0 ) ≥ x+pP (c0 , a0 ) > 1/3 ≥ d and PrP (a0 ≺ c0 ) ≥ x+pP (b0 , a0 ) > 1/3 ≥ d,
forcing a0 ≺π b0 and a0 ≺π c0 . Define the initial chain a0 < a1 < . . . inductively by letting ai be
the unique minimal element of P \ {a0 , . . . , ai−1 } outside {b0 , c0 } (unique because b0 , c0 remain
minimal and width ≤ 3). Let r ≥ 1 be the smallest index at which either b0 ≺π ar , or c0 ≺π ar
(if c0 beats ar first, swap the labels of b0 and c0 —which also handles any non-transitive cycle
b0 ≺π c0 ≺π ar ≺π b0 , safe because none of C01–C17 or Tails 1–2 assume y ≥ z), or no ar exists.
Chain-termination proof: Suppose a0 , . . . , ar−1 all satisfy ai ≺π b0 and ai ≺π c0 , yet min(P \
{a0 , . . . , ar−1 }) ⊆ {b0 , c0 }. If r = 1, then x = v1 + w1 , while y ≥ v1 + qbc and z ≥ w1 + qbc give
x ≤ y+z−2qbc = 1−x−2qbc , so y+z ≥ 1/2+qbc and y ≥ (y+z)/2 > 1/4. Since y ≤ d ≤ 1/3 and
qbc ≥ yz > y(1/2 − y) ≥ 1/18 (Lean thm66), we get PrP (b0 ≺ a0 ) + PrP (c0 ≺ a0 ) ≥ y + z + 2qbc ≥
1/2 + 3qbc > 2/3 ≥ 2d, contradiction. If r ≥ 2, every π ∈ L(P ) with ar−1 ≺π b0 , c0 starts with
(a0 , . . . , ar−1 ), so pP (a0 , . . . , ar−1 ) = pP (a0 , . . . , ar−1 , b0 ) + pP (a0 , . . . , ar−1 , c0 ) ≥ 1 − PrP (b0 ≺
ar−1 ) − PrP (c0 ≺ ar−1 ). Inserting b0 (resp. c0 ) into the r disjoint slots before a0 , . . . , ar−1 , plus
the strictly positive disjoint prefix (b0 , c0 , . . . ), yields S := PrP (b0 ≺ ar−1 ) + PrP (c0 ≺ ar−1 ) >
r(1 − S), hence S > r/(r + 1) ≥ 2/3 ≥ 2d (Lean thm66), contradiction.

Thus ar exists and is beaten under ≺π by b0 (or c0 ). Splitting by r yields Scenarios S1 (r = 1, a1 ≺π
c0 ), S2 (r = 1, c0 ≺π a1 ), S3 (r = 2), S4 (r = 3), and r ≥ 4 (each split exhaustively over b0 ≺π c0
and c0 ≺π b0 ).
• Regime 3 (| min(P )| = 2): Write min(P ) = {u0 , c0 } with u0 ≺π c0 . Let Sstem = {u0 < · · · < us−1 }
(s ≥ 1) be the maximal initial chain of P \ U (c0 ) before branching into min(Q) = {ã0 , b̃0 , c0 } on
Q := P \ Sstem (if P \ U (c0 ) is a chain, Proposition 2.3 gives δ(P ) ≥ 1/3).
Proof that q := PrP (c0 ≺ us−1 ) ≤ d for all s ≥ 1: Suppose for contradiction that PrP (c0 ≺
us−1 ) > d (or ≥ 1/3 when proving Theorem 1.2 under δ(P ) < 1/3), and let k ∈ {0, . . . , s − 1}
be minimal with PrP (c0 ≺ uk ) > d (resp. ≥ 1/3). Since u0 ≺π c0 , we have k ≥ 1 and
PrP (c0 ≺ uk−1 ) ≤ d (resp. < 1/3). Because Sstem is an initial chain of P \ U (c0 ), in every
π ∈ L(P ) with uk−1 ≺π c0 ≺π uk no element of U (c0 ) or P \ (U (c0 ) ∪ {u0 , . . . , uk−1 }) can precede
c0 , so the prefix up to c0 is identically (u0 , . . . , uk−1 , c0 ). Swapping the adjacent pair (uk−1 , c0 )
injects {uk−1 ≺ c0 ≺ uk } into {c0 ≺ uk−1 }, giving PrP (c0 ≺ uk ) ≤ 2 PrP (c0 ≺ uk−1 ) ≤ 2d ≤ 1−d
(since d ≤ 1/3, and strictly < 2/3 when δ(P ) < 1/3). Thus min(PrP (c0 ≺ uk ), PrP (uk ≺ c0 )) > d
(resp. ≥ 1/3), contradiction. Hence q ≤ d unconditionally for every s ≥ 1.

Partition L(P ) by the random order ideal I0 ⊆ U (c0 ) preceding us−1 (so PrP (I0 = ∅) = 1 − q and
PrP (I0 = {c0 }) = s(1 − q)z ′ ). Label ã0 , b̃0 solely by their majority relation ã0 ≺π b̃0 (we never
assume x′ ≥ y ′ anywhere in Regime 3). Comparing c0 against ã0 and b̃0 yields three exhaustive
cases:
1. Case 1 (c0 ≺π ã0 , hence c0 ≺π ã0 ≺π b̃0 ): Scenario S5.
2. Case 2 (ã0 ≺π b̃0 ≺π c0 and ã0 ≺π c0 ): First, ã1 ∈ min(Q \ {ã0 }) \ {b̃0 , c0 } must exist: if not,
′ gives y ′ +z ′ ≥ 1/2+q ′ ; meanwhile q ≥ (1−q)z ′ =⇒ q ≥ z ′ ,
then x′ = v1 +w1 ≤ 1−x′ −2qbc
bc
1+z ′
1
2z ′
′
′
′
′
so 3 ≥ PrP (c0 ≺ ã0 ) ≥ z + q(1 − z ) ≥ 1+z ′ =⇒ z ≤ 1/5, while y ≤ PrP (b̃0 ≺ ã0 ) ≤ 1/3 by
′ > y ′ z ′ > 1/20, giving
Lemma 2.1(2). Thus y ′ > 1/2−1/5 = 3/10, z ′ > 1/2−1/3 = 1/6, and qbc
8
1
1
1
1
11
8
′
′
15 = 3 + 5 ≥ y + z > 2 + 20 = 20 > 15 , contradiction. Follow Ã = (ã0 < ã1 < . . . ) to the
′
′
first index r ≥ 1 with b̃0 ≺π ãr′ (termination for r′ ≥ 2 holds via S > q + (1 − q) r′r+1 ≥ 23 ≥ 2d,
Lean thm66). This yields S8a (r′ = 1, ã1 ≺π c0 ), S8b (r′ = 1, c0 ≺π ã1 ), S9 (r′ = 2), S10
(r′ = 3), and Tail 1 (r′ ≥ 4, b̃0 ≺π c0 ).
3. Case 3 (ã0 ≺π c0 ≺π b̃0 and ã0 ≺π b̃0 ): By the exact same z ′ ≤ 1/5 argument above, ã1
must exist. Follow Ã = (ã0 < ã1 < . . . ) to the smallest index m ≥ 1 at which either c0 ≺π ãm
or b̃0 ≺π ãm (so ã0 , . . . , ãm−1 beat both c0 and b̃0 ; termination for m ≥ 2 holds identically by
m
S > q + (1 − q) m+1
≥ 32 ).
– If c0 ≺π ãm (set rc := m): rc = 1 with ã1 ≺π b̃0 gives S6 (C08); rc = 1 with b̃0 ≺π ã1 gives
S8b-c (C17); rc ∈ {2, 3} gives S7 (C06–C07); rc ≥ 4 gives Tail 3 (S7, rc ≥ 4).
5


– If b̃0 ≺π ãm and ãm ≺π c0 (set r′ := m): r′ = 1 gives S8a (C12, which never uses b̃0 ≺π c0 );
r′ = 2 gives S9-c (C15); r′ = 3 gives S10-c (C16); r′ ≥ 4 gives Tail 2 (r′ ≥ 4, c0 ≺π b̃0 ).
Proposition 2.3 (Chain-Stem Exact 1/3 via Adjacent-Swap Injection). Let P be a finite poset with
min(P ) = {u0 , c0 } and u0 ≺π c0 (i.e. PrP (c0 ≺ u0 ) ≤ 1/3). If P \ U (c0 ) = {u0 < · · · < um−1 } is a
chain, then δ(P ) ≥ 1/3 unconditionally (Lean thm44).
Proof. Since c0 ∈ min(P ) and ui ∈
/ U (c0 ), every element strictly preceding c0 in any π ∈ L(P ) lies in
{u0 < · · · < um−1 }, and c0 ∥P ui for all i. For any π ∈ L(P ) with um−1 ≺π c0 , the prefix of π up to c0 is
identically (u0 , . . . , um−1 , c0 ); swapping the adjacent incomparable pair (um−1 , c0 ) injects {um−1 ≺ c0 }
into {c0 ≺ um−1 }, giving PrP (c0 ≺ um−1 ) ≥ 1/2 > 1/3. Let k ∈ {0, . . . , m − 1} be minimal with
PrP (c0 ≺ uk ) > 1/3. Since PrP (c0 ≺ u0 ) ≤ 1/3, we have k ≥ 1 and PrP (c0 ≺ uk−1 ) ≤ 1/3. For
any π ∈ L(P ) with uk−1 ≺π c0 ≺π uk , no element of U (c0 ) or {uk , . . . , um−1 } can precede c0 , so the
prefix up to c0 is identically (u0 , . . . , uk−1 , c0 ). Swapping (uk−1 , c0 ) injects {uk−1 ≺ c0 ≺ uk } into
{c0 ≺ uk−1 }, giving PrP (uk−1 ≺ c0 ≺ uk ) ≤ PrP (c0 ≺ uk−1 ) ≤ 1/3 and hence PrP (c0 ≺ uk ) ≤ 2/3.
Thus min(PrP (c0 ≺ uk ), PrP (uk ≺ c0 )) ≥ 1/3.

3

Self-Contained Resolution of All Non-S5 Regimes (C01–C17 and
Infinite Tails)

We derive all inequalities for every regime outside S5 (s = 1) directly from Lemma 2.1, establishing
Theorem 1.2(2)–(5) and the non-S5 cases of Theorem 1.1.

3.1

Chain-Prefix Conservation and Closed-Form Tails (r, r′ , rc ≥ 4) at Exact 1/3

In Regime 2 (set q = 0, Q = P ) or Regime 3 (on Q = P \ Sstem with q = PrP (c0 ≺ us−1 ) ≤ d and
Z := (1 − q)z ′ ≤ q), let Ar = {a0 < · · · < ar−1 } be the initial chain prefix before ar (writing ak , b0 for
ãk , b̃0 in Regime 3). Define v0 := y ′ = pQ (b0 ), vk := pQ (a0 , . . . , ak−1 , b0 ) (1 ≤ k ≤ r), w0 := z ′ = pQ (c0 ),
P
P
wk := pQ (a0 , . . . , ak−1 , c0 ) (1 ≤ k ≤ r), ur := pQ (a0 , . . . , ar ), Vfull := rk=0 vk , and Wfull := rk=0 wk .
By exact prefix conservation along Ar and prefix monotonicity (pQ (I ∪ {ak }) ≤ pQ (I)),
ur = 1 − Vfull − Wfull ,

v0 ≥ v1 ≥ · · · ≥ vr ,

w0 ≥ w1 ≥ · · · ≥ wr .

(1)

Three immediate consequences of Lemma 2.1(3) and (1) govern all r, r′ , rc ≥ 2 regimes:
1. Full-sum bounds from b0 vs. c0 : Every prefix (c0 ), (a0 , c0 ), . . . , (a0 , . . . , ar−1 , c0 ) (including
wr !) places c0 ≺ b0 ; hence whenever b0 ≺π c0 ,
q + (1 − q)Wfull ≤ Pr(c0 ≺ b0 ) ≤ d
P

=⇒

(1 − q)Wfull ≤ d − q.

(2)

Symmetrically, every prefix (b0 ), (a0 , b0 ), . . . , (a0 , . . . , ar−1 , b0 ) (including vr !) places b0 ≺ c0 ; hence
whenever c0 ≺π b0 ,
(1 − q)Vfull ≤ Pr(b0 ≺ c0 ) ≤ d.
(3)
P

2. All-I0 disjoint-ideal lower bound on PrP (b0 ≺ ar−1 ) and PrP (ar ≺ b0 ): For every I0 ⊆ U (c0 )
and every 0 ≤ k ≤ r−1, I0 is disjoint from the order ideal Bk := {a0 , . . . , ak−1 , b0 }, so Lemma 2.1(3)
gives pQ\I0 (Bk ) ≥ pQ (Bk ) = vk . Averaging over all I0 ⊆ U (c0 ) (with zero (1 − q) loss!) and adding
the extra disjoint prefixes (c0 , b0 ) and (c0 , a0 , b0 ), (a0 , c0 , b0 ) on I0 = ∅ yields
d ≥ Pr(b0 ≺ ar−1 ) ≥
P

r−1
X

vk + Zy ′ + 2Zv1 .

(4)

k=0

Similarly, since I0 ⊆ U (c0 ) is disjoint from Ar+1 := {a0 , . . . , ar }, Lemma 2.1(3) gives pQ\I0 (Ar+1 ) ≥
ur for every I0 , while on I0 = ∅ inserting c0 into the r + 1 slots before a0 , . . . , ar adds (r + 1)Zur ;
hence
d ≥ Pr(ar ≺ b0 ) ≥ ur 1 + (r + 1)Z ,


P

with (r + 1)Z = (1 − q)(r + 1)z ′ ≥ (1 − q)Wfull (5)
6


by (1) (w0 = z ′ ≥ wk ). Symmetrically, on I0 = ∅ inserting b0 into the rc + 1 slots before a0 , . . . , arc
yields
d ≥ Pr(arc ≺ c0 ) ≥ (1 − q) 1 + (rc + 1)y ′ urc ,


P

with (1 − q)(rc + 1)y ′ ≥ (1 − q)Vfull .

(6)

r−1
v , hence Vfull ≤ r+1
3. Prefix-monotonicity bounds on vr and wr : By (1), vr ≤ 1r r−1
k=0 vk ≤
r
Pr−1 k=0 k
r+1
d
by
(4).
Likewise,
whenever
a
≺
c
,
q
+
(1
−
q)
w
≤
Pr
(c
≺
a
)
≤
d
implies
r−1
π 0
r−1
P 0
k=0 k
r
r+1
5
(1 − q)Wfull ≤ r+1
(d
−
q)
(with
≤
for
r
≥
4,
Lean
thm12).
r
r
4

P

P

The three infinite tails (r, r′ , rc ≥ 4) now close unconditionally at exact d = 1/3 (δ(P ) < 1/3):
• Tail 1 (r, r′ ≥ 4, b0 ≺π c0 ): Set W := (1 − q)Wfull ∈ [0, d − q] (by (2)). By (1) and (3) above,
r+1
W
W
ur ≥ 1 − r+1
r d − 1−q , while (5) gives (1 + W )ur ≤ d. Hence (1 + W )(1 − r d − 1−q ) ≤ d, whose
LHS is a concave quadratic in W attaining its minimum on [0, d − q] at W = 0 or W = d − q. At
2r−1
1
W = 0 and d = 1/3, 1 − r+1
3r = 3r > 3 for all r ≥ 2. At W = d − q and q = 0, the inequality
2
simplifies to r ≤ (2r + 1)(d + d ); at d = 1/3 (d + d2 = 4/9), this becomes 9r ≤ 8r + 4, which
fails strictly for all r ≥ 5 (Lean thm13) and fails strictly at r = 4 because pP (b0 , c0 ) > yz > 0
P
(Lemma 2.1(1)) makes (4) strict ( 3k=0 vk < d), hence Vfull < 54 d. For q ∈ (0, 1/3] and r ≥ 4,
q(23−15q)
5
1
( 43 − q)(1 − 12
− 1/3−q
1−q ) − 3 = 36(1−q) > 0, contradiction!
d
• Tail 2 (r, r′ ≥ 4, c0 ≺π b0 ): By (3), Vfull ≤ 1−q
, while W := (1 − q)Wfull ∈ [0, 54 (d − q)] by (3)
d
W
(since ar−1 ≺π c0 in Lemma 2.2 Case 3). Substituting ur ≥ 1 − 1−q
− 1−q
into (1 + W )ur ≤ d
1/3
(from (5)) yields a concave quadratic in W ∈ [0, 54 (d − q)]: at W = 0, 1 − 1−q
> 13 for all q ≤ 1/3;
at W = 54 ( 13 − q), clearing denominators for q = n/D ∈ [0, 1/3] yields D2 + 18Dn − 15n2 > 0
(Lean thm47), contradiction!

• Tail 3 (S7, rc ≥ 4): Set B := (1 − q)Vfull ∈ [0, 1/3] (by (3), including vrc !). By (3), Wfull ≤ 54 1/3−q
1−q ,
1/3
5 1/3−q
B
B
so urc ≥ 1− 54 1/3−q
1−q − 1−q , while (6) gives (1−q+B)urc ≤ 1/3. Thus F (B) := 4 1−q + 1−q + 1−q+B ≥
2/3
1+q
1. Since F ′′ (B) = (1−q+B)
3 > 0, F is strictly convex on [0, 1/3], yet 1 − F (0) = 4(1−q) > 0 and
q(5−3q)
1 − F (1/3) = 4(1−q)(4−3q)
≥ 0 (Lean thm09–thm12, strict for q > 0, and strict at q = 0 because

under the counterexample hypothesis δ(P ) < 1/3 of Theorem 1.2, B ≤ PrP (b̃0 ≺ c0 ) < 1/3 strictly,
and B ≤ 8/25 < 1/3 under Theorem 1.1), contradiction!

3.2

Explicit Derivations of Certificates C01–C17

Every certificate C01–C17 encodes only direct consequences of Lemma 2.1 and (1)–(6) (every polynomial
label is tabulated verbatim in Appendix B):
1. C01–C02 (S3, S4, r ∈ {2, 3}, b0 ≺π c0 ) and C13–C14 (S3-c, S4-c, c0 ≺π b0 ): In C01–C02,
P
P
Vfull = y + rk=1 vk : using v1 ≥ v2 ≥ v3 and v1 ≤ y(1 − z), we have rk=1 vk ≤ ry(1 − z) (VA ),
while (4) at r = 2 gives v1 ≤ d−y(1+z)
=⇒ v1 + v2 ≤ 2 d−y(1+z)
(VB ) and at r = 3 gives
1+2z
1+2z
(1 + 2z)v1 + v2 ≤ d − y(1 + z) =⇒ v1 + v2 + v3 ≤ v1 + 2v2 ≤ 3(d−y(1+z))
(Lean thm14), while
2+2z
Wfull ≤ min(d, z(r + 1 − ry)) by (2) and wk ≤ z(1 − y). Substituting into (5) yields C01–C02 (plus
xy ≤ v1 ≤ v1,B in C01). Symmetrically, in C13–C14 (c0 ≺π b0 ), Vfull ≤ min(d, y(r + 1 − rz)) by (3)
P
and Wfull = z + rk=1 wk is bounded via wk ≤ z(1 − y) and PrP (c0 ≺ ar−1 ) ≤ d.
2. C04–C05 (S9, S10, b̃0 ≺π c0 ) and C15–C16 (S9-c, S10-c, c0 ≺π b̃0 ): In C04–C05 on (q, y ′ , z ′ ) ∈
[0, 1/3]2 × [0, 1/2], (4) holds without any (1 − q) loss (via Lemma 2.1(3) on every I0 ⊆ U (c0 )!),
yielding the exact denominators 1 + 2Z (C04) and 2 + 2Z (C05, Lean thm14), paired with
(1 − q)Wfull ≤ d − q from (2) and Wfull ≤ z ′ (r′ + 1 − r′ y ′ ). In C15–C16, (3) gives (1 − q)Vfull ≤ d
′
alongside Vfull ≤ y ′ (r′ + 1 − r′ z ′ ), while ar′ −1 ≺π c0 gives (1 − q)Wfull ≤ r r+1
′ (d − q) alongside
′
′
′
′
Wfull ≤ z (r + 1 − r y ), all substituted into (5).

7


3. C06–C07 (S7, rc ∈ {2, 3}): On (q, y ′ , z ′ ) ∈ [0, 1/3]2 ×[0, 1/2] with q+Z(1+y ′ ) ≤ d and y ′ (1+Z) ≤ d,
(3) gives (1 − q)Vfull ≤ d alongside Vfull ≤ y ′ (rc + 1 − rc z ′ ), while PrP (c0 ≺ ãrc −1 ) ≤ d bounds
Prc
rc (d−q−Z(1+y ′ ))
′
′
k=1 wk via rc z (1 − y ) and (1−q)(rc −1+2y ′ ) (Lean thm14), substituted into (6).
4. C08 (S6, rc = 1): On (q, y ′ , z ′ , sv ) ∈ [0, 1/3]2 × [0, 1/2] × [0, 1] with v1 = y ′ (x′ + sv y ′ ) and
u ≥ ulo := x′ − v1 − z ′ (1 − y ′ ), non-double-counted disjoint prefixes of {b̃0 ≺ ã1 } give y ′ + (1 −
q)(v1 + y ′ z ′ + 3v1 z ′ ) ≤ d (Lean thm48), while d ≥ PrP (ã1 ≺ c0 ) ≥ (1 − q)u(1 + 2v1 /x′ ) (since
c0 ≺π ã1 ; ã1 exists by Lemma 2.2 Case 3).
5. C09 (S8b, b̃0 ≺π c0 ) and C17 (S8b-c, c0 ≺π b̃0 ): On (q, y ′ , z ′ , sv ) with u ≥ max(ulo,A , ulo,B )
′
(using w1 ≤ min(z ′ (1 − y ′ ), d−q−Z
1−q )), combine d ≥ PrP (ã1 ≺ c0 ) ≥ (1 − q)u(1 + 2v1 /x ) and
d ≥ PrP (ã1 ≺ b̃0 ) ≥ u(1 + 2Z) (plus in C17, d ≥ PrP (b̃0 ≺ c0 ) ≥ (1 − q)(y ′ + v1 + uv1 /x′ )).
6. C10 (S2, r = 1, c0 ≺π a1 ): On (y, z, sv , sw ) ∈ [0, 1/3]2 ×[0, 1]2 with v1 = y(x+sv y), w1 = z(x+sw z),
1)
u = x − v1 − w1 ≥ 0, linear elimination of qbc = pP (b0 , c0 ) ∈ [yz, d−y(1+z−w
] (Lean thm19)
1−y
yields β = y − v1 − qbc ≥ βlo and uc = z − w1 − qbc ≥ uc,lo , feeding the 3-interleaving bounds
d ≥ PrP (a1 ≺ c0 ) ≥ u(1 + 2v1 /x + 3β) and d ≥ PrP (a1 ≺ b0 ) ≥ u(1 + 2w1 /x + 3uc ) via
Lemma 2.1(3).
7. C03 (S5, s ≥ 2, c1 blocked): Here “c1 blocked” means no element of U (c0 ) \ {c0 } can precede
sz ′
us−1 (either us−1 <P c1 or uc = 0), so I0 ⊆ {c0 } and q = 1+sz
′ ≤ 1/3 (proved in Lemma 2.2),
1
forcing z ′ ≤ 2s
≤ 41 (Lean thm21). Combining H0 : y ′ + 2g1 − 43 z ′ y ′ ≤ 1/3 with g1 ≥ max(y ′ z ′ , z ′ −
′
′
′ y ′ )−1
2(z ′ )2 , 2x (1+2y2x−x
) and g1 ≤ y ′ (z ′ + y ′ ) closes C03 in 1 leaf at exact 1/3.
′
8. C11 (S1) and C12 (S8a) at d = 8/25: On (y, z, sv , sw ) (and q in S8a), combine d ≥ PrP (b0 ≺
a0 ) ≥ max(y + yz, y + v1 w1 /x), d ≥ PrP (a1 ≺ b0 ) ≥ u(1 + 2w1 /x), and d ≥ PrP (c0 ≺ a1 ) ≥
max(z + w1 + yz + 2v1 w1 /x, z + w1 + 3v1 w1 /x) (scaled by (1 − q) plus q in S8a; neither uses
b0 ≺π c0 ).
Proof of Theorem 1.3. In S1, a0 <P a1 while b0 ∈ min(P ) is incomparable with both (a0 ≺π b0 ≺π a1 ),
so P ∗ = P ∪ {a0 < b0 , b0 < a1 } is acyclic. In every π ∈ L(P ∗ ), a0 precedes b0 and b0 precedes a1 .
Since a1 is the unique minimal element of P \ {a0 } outside {b0 , c0 } (width ≤ 3), no element of
chain A lies between a0 and a1 ; hence every element preceding b0 in π other than a0 must belong
to the chain C = (c0 < c1 < . . . ). Thus π(b0 ) = k + 2 corresponds uniquely to the prefix set
{a0 , c0 , . . . , ck−1 } preceding b0 , giving r0 = pP (a0 , b0 ) = v1 , r1 = pP (a0 , c0 , b0 ) + pP (c0 , a0 , b0 ) = 2t,
and r2 = m3 β2 , where m3 = 3 if a0 ∥P c1 (the 3 shuffles of {a0 } and {c0 < c1 }) and m3 = 2
if a0 <P c1 (only (a0 , c0 , c1 ) and (c0 , a0 , c1 )). By Lemma 2.1(4), (rk )k≥0 is log-concave, so when
P
r2
r2 < r1 = 2t, ∞
k=0 rk ≤ r0 + r1 + 1−r2 /r1 , while the disjoint partition {b0 ≺ a0 } ⊔ {a0 ≺ b0 ≺
P
a1 } ⊔ {a1 ≺ b0 } = L(P ) gives k≥0 rk ≥ 1 − 2d, establishing (1) (Lean thm61). For (2), when
a0 ∥P c1 , uc = pP (c0 , c1 ) = pP (c0 , c1 , a0 ) + pP (c0 , c1 , b0 ) + pP (c0 , c1 , c2 ) with pP (c0 , c1 , a0 ) = u∗c1
and pP (c0 , c1 , b0 ) ≥ pP (c0 , c1 , b0 , a0 ) = β2 (every extension starting (c0 , c1 , b0 , a0 ) starts (c0 , c1 , b0 )),
yielding u∗c1 + β2 ≤ uc (Lean thm62). Disjointness of {b0 first}, {(c0 , b0 )}, and {(c0 , c1 , b0 )} (with
pP (c0 , c1 , b0 ) ≥ max(uc qbc /z, β2 ) by Lemma 2.1(2)) yields PrP (b0 ≺ a0 ) ≥ y + qbc + max(uc qbc /z, β2 );
exact conservation in P \ {a0 , c0 } and Lemma 2.1(2) give t + u∗c1 = w1 − pP (a0 , c0 , a1 ) ≤ w1 (1 − u/x);
and min(P \ {a0 , c0 , c1 }) ⊆ {a1 , b0 , c2 } gives α2 + β2 + γ2 = u∗c1 .

4

The Five Structural Breakthroughs in Scenario S5

In Scenario S5, Q = P \ Sstem has min(Q) = {ã0 , b̃0 , c0 } with c0 ≺π ã0 ≺π b̃0 . Let ã1 (resp. b̃1 , c1 )
denote the unique minimal element of Q \ {ã0 } (resp. Q \ {b̃0 }, Q \ {c0 }) outside the remaining two
minimal elements of Q (each unique because width ≤ 3; set its prefix probability to 0 if absent). Set
x′ := pQ (ã0 ), y ′ := pQ (b̃0 ), z ′ := pQ (c0 ) (x′ + y ′ + z ′ = 1), second-step probabilities α := pQ (ã0 , b̃0 ),
g1 := pQ (c0 , b̃0 ), µ := pQ (c0 , ã0 ), β := pQ (b̃0 , b̃1 ), ua := pQ (ã0 , ã1 ), uc := pQ (c0 , c1 ) (satisfying exact
row sums x′ = α+µ+ua , y ′ = α+g1 +β, z ′ = g1 +µ+uc ), and third-step probabilities t := pQ (c0 , ã0 , b̃0 ),
g2 := pQ (c0 , b̃0 , b̃1 ).
Exact Root Box Bounds and Dg Derivation:
8


d
• z ′ ≤ 1−d
(= 8/17 at d = 8/25, = 1/2 at d = 1/3): The disjoint event I0 = {c0 } has probability
q
d
′
s(1 − q)z ≥ (1 − q)z ′ inside {c0 ≺ us−1 } of probability q ≤ d, so (1 − q)z ′ ≤ q =⇒ z ′ ≤ 1−q
≤ 1−d
.

• y ′ ≤ d (= 8/25 at d = 8/25, = 1/3 at d = 1/3): For every realized I0 ⊆ U (c0 ), Lemma 2.1(2) gives
pQ\I0 (b̃0 ) ≥ pQ (b̃0 ) = y ′ , so averaging over I0 yields y ′ ≤ PrP (b̃0 ≺ ã0 ) ≤ d.
• Simplex parametrization: Since α ≥ x′ y ′ and g1 ≥ y ′ z ′ (Lemma 2.1(1)) with α + g1 ≤ y ′ , there exist
unique sα , sg ∈ [0, 1] with α = y ′ (x′ + sα y ′ ), g1 = y ′ (z ′ + sg (1 − sα )y ′ ), β = (1 − sα )(1 − sg )(y ′ )2 ,
and α/y ′ = x′ + sα y ′ (Lean thm23).
• Stanley constant Dg : On Q∗ := Q ∪ {c0 < ã0 }, let mk := PrQ (π(c0 ) = k + 1 and c0 ≺ ã0 ), which is
P
log-concave by Lemma 2.1(4) with m0 = z ′ , m1 = g1 , m2 = g2 . Since k≥0 mk = PrQ (c0 ≺ ã0 ) =
1 − PrQ (ã0 ≺ c0 ):
1
– When s = 1, I0 ⊆ {c0 } (q = z ′ /(1 + z ′ )), PrP (ã0 ≺ c0 ) = 1+z
′ PrQ (ã0 ≺ c0 ) ≤ d, so PrQ (c0 ≺
′
ã0 ) ≥ 1 − d(1 + z ) =: Dg .
– In S5-1 (arbitrary s ≥ 1), PrP (ã0 ≺ c0 ) = (1 − q) PrQ (ã0 ≺ c0 ) ≤ d with 1 − q ≥ 1 − d, so
d
PrQ (c0 ≺ ã0 ) ≥ 1 − 1−d
= 1−2d
1−d =: Dg .
′ 2

By log-concavity of (mk ), if g1 < z ′ , then k≥0 mk ≤ z ′ + 1−gg11/z ′ = z(z′ −g) 1 , yielding Dg (z ′ − g1 ) ≤
(z ′ )2 (which also holds trivially if g1 ≥ z ′ since Dg > 0); likewise, whenever g2 < g1 < z ′ ,
′g
2
Dg ≤ z ′ + g1 + 1−gg22/g1 ≤ z ′ + g1 + zz′ −g
, which rearranges to z ′ g2 ≥ (Dg − z ′ − g1 )(z ′ − g1 ) =: G2 ,
1
holding unconditionally even when g2 ≥ g1 or G2 < 0 (Lean thm52).
P

Define Q′ := Q \ {c0 } and R := Q \ {c0 , ã0 } (mass µ in Q). Because b̃0 ∈ min(R) and width ≤ 3,
min(R) \ {b̃0 } has at most two elements; we denote them (when present) by c1 (the element of
U (c0 ) \ {c0 }, which may already be minimal in Q′ if uc > 0, or newly exposed in R if uc = 0 and
ã0 <P c1 ) and a∗1 (the newly exposed minimal element above ã0 in R, equal to ã1 whenever ua > 0).
Set z ′ A := pQ (c0 , ã0 , c1 ) and z ′ B := pQ (c0 , ã0 , a∗1 ), so exact conservation in R reads t + z ′ A + z ′ B = µ.
Lemma 4.1 (Grothendieck Ratio Coordinates and Exact µ-Cancellation). Define rt := t/µ ∈ [0, 1],
ℓA := z ′ A/µ ∈ [0, 1], and ℓB := 1 − rt − ℓA = z ′ B/µ ∈ [0, 1] (Lean thm51). Every ratio t/µ, z ′ A/µ,
z ′ B/µ, and (z ′ A)(z ′ B)/µ = ℓA ℓB µ is an exact polynomial with zero division by µ, and all two-sided
bounds on t, z ′ A, and z ′ B are linear in (rt , ℓA ):
g1 ≤ rt z ′ ,

(x′ + sα y ′ )g1 ≤ rt µ,

α ≤ rt x′ ,

x′ rt µ ≤ x′ (x′ + sα y ′ )(α + g1 ) − αua ,
uc ≤ ℓA z ′ ,

z ′ ℓA µ ≤ uc (z ′ − g1 )

z ′ rt µ ≤ g1 (g1 + µ),

(when uc > 0),

z ′ rt µ + G2 ≤ g1 (g1 + µ),

ua ≤ ℓB x′

(when ua > 0).

Proof. Exactness of t + z ′ A + z ′ B = µ gives rt + ℓA + ℓB = 1 and (z ′ A)(z ′ B)/µ = ℓA ℓB µ. The three
lower bounds on t follow from Lemma 2.1(1) on Q′ , Q \ {b̃0 }, and Q \ {ã0 }; the three upper bounds
follow from exact conservation in Q\{ã0 , b̃0 } and Q\{c0 , b̃0 } plus z ′ g2 ≥ G2 (Lean thm52). The bounds
on ℓA , ℓB are pQ (c0 , ã0 , c1 ) ∈ [µuc /z ′ , uc (1 − g1 /z ′ )] and pQ (c0 , ã0 , a∗1 ) ≥ µua /x′ via Lemma 2.1(2).
Lemma 4.2 (Exact S5-1 H0 q-Elimination for Arbitrary Stem Length s ≥ 1). In Branch S5-1
(uc > 0, c1 free of Sstem , arbitrary s ≥ 1), we have q ≥ (1 − q)(z ′ + uc ) and q ≤ d, and the exact
identity (Lean thm53)


y ′ + (1 − q) 2g1 − z ′ y ′ +


3uc g1
3uc g1
′
′
′
′
′
−
u
y
=
(1
−
q)y
+
qy
+
(1
−
q)
2g
+
−
(z
+
u
)y
c
1
c
z′
z′


3u
g
c 1
= (1 − q) y ′ + 2g1 +
+ q − (1 − q)(z ′ + uc ) y ′
′
z

holds identically, eliminating q cleanly into (1 − d) z ′ (y ′ + 2g1 ) + 3uc g1 ≤ dz ′ .


Proof. Since c1 is not above us−1 (free to precede us−1 ), the disjoint events I0 = {c0 } (mass s(1−q)z ′ ≥
(1 − q)z ′ ) and I0 = {c0 , c1 } (mass Mc1 ≥ (1 − q)uc , attained already by placing (c0 , c1 ) immediately
9


before us−1 , which is valid even if uk <P c1 for some k < s − 1) both lie inside {c0 ≺ us−1 }, giving
q ≥ (1−q)(z ′ +uc ). Inside PrP (b̃0 ≺ ã0 ) ≤ d: (i) I0 = ∅ contributes ≥ (1−q)(y ′ +g1 +uc g1 /z ′ ) (from b̃0 ,
(c0 , b̃0 ), and (c0 , c1 , b̃0 )); (ii) splitting the mass s(1 − q)z ′ of I0 = {c0 } as (1 − q)z ′ + (s − 1)(1 − q)z ′ , the
first block contributes ≥ (1−q)(g1 +uc g1 /z ′ ) (from b̃0 and (c1 , b̃0 ) in Q′ ), while the excess (s−1)(1−q)z ′
block contributes ≥ (s − 1)(1 − q)z ′ · pQ′ (b̃0 ) ≥ (s − 1)(1 − q)z ′ y ′ by Lemma 2.1(2); (iii) splitting
Mc1 = (1−q)uc +(Mc1 −(1−q)uc ), the first block contributes ≥ (1−q)uc ·pQ\{c0 ,c1 } (b̃0 ) ≥ (1−q)uc g1 /z ′
(removing {c1 } from Q′ via Lemma 2.1(2)), while the excess Mc1 − (1 − q)uc together with all remaining
realizations of I0 have total mass q − (1 − q)(z ′ + uc ) − (s − 1)(1 − q)z ′ and each satisfies pQ\I0 (b̃0 ) ≥ y ′
by Lemma 2.1(2). Summing yields (1 − q)(y ′ + 2g1 + 3uc g1 /z ′ ) + (q − (1 − q)(z ′ + uc ))y ′ ≤ d; dropping
the non-negative second term and using 1 − q ≥ 1 − d gives (1 − d)(y ′ + 2g1 + 3uc g1 /z ′ ) ≤ d.
Exact f1 and f2 Bounds in Scenario S5: When b̃0 ≺π c1 , counting the pairwise-disjoint
prefixes (c0 , c1 ) [uc ], (c0 , ã0 , c1 ) and (ã0 , c0 , c1 ) [2z ′ A], and the 2 orderings (c0 , ã0 , a∗1 , c1 ), (ã0 , c0 , a∗1 , c1 )
[≥ 2ℓB z ′ A] under I0 = ∅, plus (c1 ) [uc ], (ã0 , c1 ) [z ′ A], and (ã0 , a∗1 , c1 ) [≥ ℓB z ′ A] in Q′ under I0 = {c0 }
′ A+3ℓ z ′ A
B
yields d ≥ PrP (c1 ≺ b̃0 ) ≥ 2uc +3z1+z
(label f1; in S5-1, I0 = {c0 , c1 } adds +uc , giving
′
′
′
(1−d)(3uc +3z A+3ℓB z A) ≤ d). Symmetrically, when b̃0 ≺π a∗1 , counting (ã0 , ã1 ) [ua ], (c0 , ã0 , a∗1 ) and
(ã0 , c0 , a∗1 ) [2z ′ B], and the 3 shuffles of {c0 < c1 } with {ã0 } before a∗1 [≥ 3ℓA z ′ B when uc > 0, or 2ℓA z ′ B
when ã0 <P c1 in S5-0] under I0 = ∅, plus (ã0 , a∗1 ) [z ′ B] and the 2 permutations of {ã0 , c1 } before a∗1
′
′
cr ℓA z B
[≥ 2ℓA z ′ B, or 1ℓA z ′ B when ã0 <P c1 ] in Q′ under I0 = {c0 } yields d ≥ PrP (a∗1 ≺ b̃0 ) ≥ ua +3z B+c
1+z ′
(label f2, with ccr = 5 if uc > 0 and ccr = 3 if uc = 0).
1
Lemma 4.3 (The (c1 , a∗1 ) Annihilator). In Scenario S5 with s = 1, I0 ⊆ {c0 } (so 1 − q = 1+z
′ and
z′
′
′
∗
PrP (I0 = {c0 }) = 1+z ′ ), whenever z A > 0 and z B > 0 (hence c1 ∥P a1 ), the direct comparison
between c1 and a∗1 satisfies:

Pr(c1 ≺ a∗1 )
P

≥ g

c1 ≺a∗1

:=

2 uc
2uc + 3 g1zu′ c + 3 G
+ (3 + 8rt )ℓA µ
(z ′ )2

1 + z′

2α
ua 1 + x′ + 3β + (3 + 8rt )ℓB µ
∗
Pr(a1 ≺ c1 ) ≥ ga∗1 ≺c1 :=
.
P
1 + z′

,

(7)
(8)

1
1
In Branch S5-1 (arbitrary s ≥ 1, c1 free), replacing 1+z
′ by 1 − d and 2uc by 3uc in (7) (and 1+z ′ by
1 − d in (8)) holds unconditionally.

Proof. All counted prefix events are pairwise disjoint by the subset of {c0 , ã0 , b̃0 , b̃1 } preceding the
winning element:
• For {c1 ≺ a∗1 }: under I0 = ∅ we count (c0 , c1 ) [uc ], (c0 , ã0 , c1 ) and (ã0 , c0 , c1 ) [2z ′ A], (c0 , b̃0 , c1 )
and (b̃0 , c0 , c1 ) [≥ 2g1 uc /z ′ ], (c0 , b̃0 , b̃1 , c1 ) and (b̃0 , c0 , b̃1 , c1 ) [≥ 2g2 uc /z ′ by Lemma 2.1(2)], and all
3! = 6 permutations of {c0 , ã0 , b̃0 } followed by c1 [each of mass pQ (c0 , ã0 , b̃0 , c1 ) ≥ t · pR (c1 ) = rt ℓA µ
by Lemma 2.1(2) on R]. Under I0 = {c0 }, in Q′ we count (c1 ) [uc ], (ã0 , c1 ) [z ′ A], (b̃0 , c1 ) [≥ g1 uc /z ′ ],
(b̃0 , b̃1 , c1 ) [≥ g2 uc /z ′ ], and both 2! = 2 permutations of {ã0 , b̃0 } followed by c1 [≥ 2rt ℓA µ]. Summing
gives (7) via 3g2 uc /z ′ ≥ 3G2 uc /(z ′ )2 (Lean thm52). In S5-1 (for any s ≥ 1), keeping the three
disjoint strata I0 = ∅ (weight 1 − q), I0 = {c0 } (weight s(1 − q)z ′ ≥ (1 − q)z ′ ), and I0 = {c0 , c1 }
(weight at least (1 − q)uc , via placing (c0 , c1 ) immediately before us−1 whenever c1 ̸>P us−1 , where
1
c1 ≺ us−1 ≺ a∗1 holds with probability 1!), and using 1 − q ≥ 1 − d, replaces 1+z
′ by 1 − d and 2uc
by 3uc .
• For
{a∗1 ≺ c1 }: under I0 = ∅ we count (ã0 , ã1 ) [ua ], (ã0 , b̃0 , ã1 ) and (b̃0 , ã0 , ã1 ) [≥ 2ua α/x′ ], the
3
1 = 3 shuffles of the disjoint chains {ã0 < ã1 } and {b̃0 < b̃1 } ending in ã1 [each having mass
pQ ({ã0 , ã1 } ∪ {b̃0 , b̃1 }) ≥ ua β by Lemma 2.1(3)!], (c0 , ã0 , a∗1 ) and (ã0 , c0 , a∗1 ) [2z ′ B], and all 6
permutations of {c0 , ã0 , b̃0 } followed by a∗1 [≥ 6rt ℓB µ]. Under I0 = {c0 } we count (ã0 , a∗1 ) [z ′ B]
and both permutations of {ã0 , b̃0 } followed by a∗1 [≥ 2rt ℓB µ]. Summing gives (8) (and in S5-1,
1
keeping I0 = ∅ and I0 = {c0 } with s ≥ 1 and 1 − q ≥ 1 − d replaces 1+z
′ by 1 − d; Lean thm57).

10


Figure 2: (a) At the worst Cycle #8 S5-2.2(ii-a) extremal point (d = 0.3119 at ℓA ≈ 0.258), the
(c1 , a∗1 ) Annihilator (Lemma 4.3) destroys the middle valley completely, lifting the floor across the entire
feasible ℓA -interval past 0.353 > 1/3 (and past 0.41 at the former valley). (b) Guard-free concavity
endpoint soundness (Lemma 4.6, Lean thm58) at the S5-2.2(i) extremal point (d = 0.3178), where
both feasible endpoints exceed 0.530 ≫ 1/3.
Lemma 4.4 (Exact Bmax Duality, Telescoping uc2 /ua2 Boosts, and Fourth-Permutation ua t/x′ Term).
In Scenario S5:
1. Exact Bmax Duality (Lean thm54): Whenever ua = pQ (ã0 , ã1 ) > 0, we have c0 ̸<P ã1 (hence
a∗1 = ã1 and c1 ̸<P a∗1 ), so z ′ B = pQ (c0 , ã0 , ã1 ) = pQ (ã0 , ã1 , c0 ) = ua − qa1 b − ua2 , where
qa1 b := pQ (ã0 , ã1 , b̃0 ) ≥ ua α/x′ and ua2 := pQ (ã0 , ã1 , ã2 ) ≥ 0. Thus x′ ℓB µ = x′ z ′ B ≤ ua (x′ − α).
2. Telescoping uc2 and ua2 Boosts (Lean thm55, thm56): Whenever uc > 0, exact conservation
uc = z ′ A + qc1 b + uc2 with qc1 b ≥ uc g1 /z ′ and pQ (c0 , c1 , c2 , b̃0 ) ≥ uc2 g1 /z ′ yields

2g1
uc (2z ′ − g1 ) − z ′ ℓA µ
′
2
(z )

2 qc1 b + pQ (c0 , c1 , c2 , b̃0 ) ≥


inside both PrP (b̃0 ≺ ã0 ) and PrP (b̃0 ≺ a∗1 ). Dually, whenever ua > 0,
qa1 b + pQ (ã0 , ã1 , ã2 , b̃0 ) ≥


α
ua (2x′ − α) − x′ ℓB µ
′
2
(x )

inside PrP (b̃0 ≺ c1 ).
3. Fourth-Permutation ua t/x′ Bound: Whenever ua > 0, the prefix (ã0 , ã1 , c0 , b̃0 ) is the fourth
distinct ordering of {c0 , ã0 , ã1 } before b̃0 (alongside (c0 , ã0 , ã1 ), (ã0 , c0 , ã1 ) under I0 = ∅ and (ã0 , ã1 )
in Q′ under I0 = {c0 }, each ≥ rt ℓB µ). Applying Lemma 2.1(3) on Q1 := Q \ {ã0 } to the disjoint
ideals A = {ã1 } and B = {c0 , b̃0 } yields
pQ (ã0 , ã1 , c0 , b̃0 ) = x′ pQ1 (A ∪ B) ≥ x′ pQ1 (ã1 ) pQ1 (c0 , b̃0 ) = x′ ·

ua t
ua t
· ′ =
,
′
x x
x′

a rt µ
contributing an extra + x′u(1+z
′ ) inside both PrP (b̃0 ≺ c1 ) and PrP (b̃0 ≺ c2 ).

Lemma 4.5 (Unconditional ã0 ≺π c1 Ordering in S5-2). In Branch S5-2 (s = 1, u0 <P c1 ,
q = z ′ /(1 + z ′ ), d ≤ 1/3), we have unconditionally
Pr(ã0 ≺ c1 ) >
P

1
≥ d,
3

forcing ã0 ≺π c1 (hence PrP (c1 ≺ ã0 ) ≤ d) across all of S5-2 (Lean thm65).
11


Proof. Counting disjoint prefixes in {ã0 ≺ c1 }—namely (ã0 ) [x′ ], (b̃0 , ã0 ) [α], (c0 , ã0 ) [µ], (c0 , b̃0 , ã0 )
and (b̃0 , c0 , ã0 ) [2t] under I0 = ∅, plus (ã0 ) [µ] and (b̃0 , ã0 ) [t] in Q′ under I0 = {c0 }—and applying
Lemma 2.1 (α ≥ x′ y ′ , µ ≥ x′ z ′ , t ≥ g1 µ/z ′ ≥ x′ y ′ z ′ ) gives
(1 − z ′ − y ′ ) 1 + 2z ′ + y ′ (1 + 3z ′ )
x′ + α + 2µ + 3t
Pr(ã0 ≺ c1 ) ≥
≥
.
P
1 + z′
1 + z′


′

′

1+z
′
′
From H0 , y ′ (1 + 2z ′ ) ≤ d(1 + z ′ ) ≤ 1+z
3 , so y ∈ [0, ymax ] with ymax := 3(1+2z ′ ) and z ∈ [0, 1/2]. The
numerator is a concave quadratic in y ′ , so its minimum on [0, ymax ] lies at an endpoint: at y ′ = 0,
3(1 − z ′ )(1 + 2z ′ ) − (1 + z ′ ) = 2 + 2z ′ − 6(z ′ )2 = 2u2 + 10uz ′ + 6(z ′ )2 > 0 (where u := 1 − 2z ′ ≥ 0);
at y ′ = ymax , multiplying by 3(1 + 2z ′ )2 yields 5u4 + 65u3 z ′ + 284u2 (z ′ )2 + 438u(z ′ )3 + 90(z ′ )4 > 0
(Lean thm65). Thus PrP (ã0 ≺ c1 ) > 1/3 ≥ d unconditionally.

Lemma 4.6 (a∗2 and Mirror c2 Conservation Annihilators with Guard-Free Concavity Endpoints). In
Scenario S5-2 (s = 1, uc > 0, q = z ′ /(1 + z ′ )):
1. a∗2 Annihilator (a∗1 ≺π b̃0 with z ′ A > 0, z ′ B > 0, hence c1 ∥P a∗1 ): In R \ {a∗1 } (mass z ′ B),
since c1 ∥P a∗1 , min(R \ {a∗1 }) ⊆ {b̃0 , c1 , a∗2 }. Let a2a := pQ (c0 , ã0 , a∗1 , a∗2 ), b2a := pQ (c0 , ã0 , a∗1 , b̃0 ),
and c2a := pQ (c0 , ã0 , a∗1 , c1 ), so a2a + b2a + c2a = z ′ B with b2a ∈ [rt ℓB µ, rt (1 − ℓA )µ] (by b2a =
pQ (c0 , ã0 , b̃0 , a∗1 ) ≤ t(1 − ℓA )) and c2a ∈ [ℓA ℓB µ, ℓA (1 − rt )µ]. Splitting exhaustively on a∗2 vs. b̃0 :
t ℓB µ
(where lb(b̃0 ≺ a∗1 ) uses +5ℓA rt µ for
• If a∗2 ≺π b̃0 , then d ≥ PrP (b̃0 ≺ a∗2 ) ≥ lb(b̃0 ≺ a∗1 ) + 3r1+z
′
{c0 , ã0 , c1 } before b̃0 ).

• If b̃0 ≺π a∗2 (or a∗2 does not exist, so a2a = 0), counting 3 prefixes of {c0 , ã0 , a∗1 } plus 5 +
1
′
3 = 8 prefixes of {c0 , ã0 , c1 , a∗1 } followed by a∗2 gives 1+z
′ (3 + 8c2a /(z B))a2a ≤ d. By exact
quadratic concavity (Lean thm58), at least one of the two guard-free endpoint inequalities holds
unconditionally:
(3 + 8ℓA )µ ℓB − rt (1 − ℓA ) − ℓA ℓB


≤ d(1 + z ′ ),

3ℓB + 8ℓA (1 − rt ) µ ℓB − rt (1 − ℓA ) − ℓA (1 − rt ) ≤ ℓB d(1 + z ′ ).


2. Mirror c2 Annihilator (c1 ≺π b̃0 and ua > 0, hence z ′ A > 0, z ′ B > 0 and c1 ∥P a∗1 ):
Since ua > 0 =⇒ c1 ̸<P a∗1 and z ′ A, z ′ B > 0, exact conservation c2c + b2c + a2c = z ′ A in
R \ {c1 } gives b2c ∈ [rt ℓA µ, rt (1 − ℓB )µ] and a2c ∈ [ℓA ℓB µ, ℓB (1 − rt )µ], plus the guard-free boost
+5rt µ(ℓA −rt (1−ℓB )−ℓB (1−rt )) ≤ 5rt c2c inside PrP (b̃0 ≺ ã1 ) (Lean thm60). Splitting exhaustively
t ℓA µ
on c2 vs. b̃0 : either c2 ≺π b̃0 adds + 5r1+z
to PrP (b̃0 ≺ c1 ) (alongside Lemma 4.4(2)–(3)), or
′
b̃0 ≺π c2 (or no c2 ) satisfies at least one of the two guard-free mirror concavity endpoint bounds
(Lean thm59, with optional +2(uc − ℓA µ − g1 + rt µ) from uc2 ).

5

Exhaustive Resolution of Scenario S5 via Certificates C18–C58

Proof of Theorems 1.1 and 1.2. Every poset outside S5 (s = 1) is resolved by Section 3 (C01–C17,
plus C03 for S5 s ≥ 2 blocked). In S5 (s = 1, or arbitrary s ≥ 1 for S5-1), every poset falls into one of
three exhaustive branches (exact polynomial inputs for each certificate are tabulated in Appendix B):
1. Branch S5-0 (s = 1, uc = 0, q = z ′ /(1 + z ′ ), C18–C22): If a∗1 ≺π b̃0 (or c1 ≺π b̃0 when
ã0 <P c1 ), dividing the valid combination 2(−ua ) + (3(x′ + α + β yα′ ) − (1 + z ′ )) ≤ 0 by y ′ > 0
yields Qy-div = −1 + 5(x′ + sα y ′ ) − 2(z ′ + sg (1 − sα )y ′ ) + 3(1 − sα )(1 − sg )y ′ (x′ + sα y ′ ) ≤ 0 (which
evaluates strictly to +1/2 > 0 at the C2 + C1 boundary (z ′ , y ′ ) = (1/2, 0)). Certificate C18 (3
leaves, 4D) closes this subbranch at exact 1/3. Otherwise b̃0 ≺π a∗1 (and b̃0 ≺π c1 if ã0 <P c1 ). If
A = 0, C19 (6 leaves, 4D) closes it at exact 1/3. If B = 0, C20 (9 leaves, 4D) closes it at exact
1/3. If A > 0 and B > 0 (possible only when ã0 <P c1 and c1 ∥P a∗1 ), splitting on a∗1 ≺π c1 vs.
c1 ≺π a∗1 yields 6D Grothendieck certificates C21–C22 (17 + 17 leaves) at d = 8/25 (without Bmax ,
since ua = 0 is permitted).
12


2. Branch S5-1 (uc > 0, c1 free, all s ≥ 1, C23–C28): Using Lemma 4.2: if c1 ≺π b̃0 or a∗1 ≺π b̃0 ,
C23 (11 leaves, 5D) closes it at d = 8/25. Otherwise b̃0 ≺π c1 and b̃0 ≺π a∗1 : if B = 0 (forcing
ua = 0), C24 (10 leaves, 4D) closes it; if B > 0, ua = 0, 6D certificates C25–C26 close a∗1 ≺π c1 and
c1 ≺π a∗1 ; if B > 0, ua > 0, 7D certificates C27–C28 (using Bmax , Lemma 4.4) close both directions
in 27 + 26 leaves.
3. Branch S5-2 (s = 1, uc > 0, u0 <P c1 , q = z ′ /(1 + z ′ ), C29–C58): By Lemma 4.5, ã0 ≺π c1
′ +3G u /(z ′ )2
2 c
holds unconditionally throughout S5-2, so d ≥ PrP (c1 ≺ ã0 ) ≥ 2uc +3g1 uc /z
holds in
1+z ′
∗
every subbranch. Partition exhaustively on c1 , a1 vs. b̃0 and on ua = 0 vs. ua > 0:
• S5-2.2(ii) (b̃0 ≺π c1 , b̃0 ≺π a∗1 ): C29 (4D, B = 0), C30–C31 (6D, ua = 0), and C32–C33 (7D,
ua > 0 with Bmax ).
• S5-2.2(i) (b̃0 ≺π c1 , a∗1 ≺π b̃0 , forcing B > 0): C34–C39 (6D, ua = 0, split on Lemma 4.6(1)’s
3 guard-free a∗2 cases × 2 (c1 , a∗1 ) directions) and C40–C41 (7D, ua > 0 with Bmax , 3 + 8 leaves).
• S5-2.1 (c1 ≺π b̃0 ): for ua = 0, C42 (4D, B = 0), C43–C44 (6D, b̃0 ≺π a∗1 ), and C45–C50 (6D,
a∗1 ≺π b̃0 with a∗2 ); for ua > 0 (with Bmax , Telescoping Boosts, and Lemma 4.4(3)’s +ua t/x′ ),
C51–C56 (7D, b̃0 ≺π ã1 with Mirror c2 Annihilator Lemma 4.6(2)) and C57–C58 (7D, ã1 ≺π b̃0
with +5c2c rt boost).
Every one of the 58 exact recursive BSPTree certificates covers its full root box with exact rational
volume conservation (Lean thm35, thm36) and strictly positive integer Bernstein coefficients at every
leaf (Lean thm34, thm42), establishing δ(P ) > 8/25 unconditionally for all finite width-3 posets.

6

Four-Layer Independent Verification Architecture

All computational and algebraic artifacts are archived inside this self-contained deposit (including all
58 certificate files certificates/C01.json–C58.json) and verified on OVH Linux (x86_64):
1. Pure Init-Only Lean 4.36.0 Formalization: All 66/66 theorems (thm01–thm66) in lean/
(Width3GlobalEightTwentyFifths.lean) compile under -DwarningAsError=true with 0 Mathlib imports, 0 sorryAx, 0 grind, and full #print axioms audit (lean/AuditAxioms.lean) confirming standard axioms only. Scope: this Lean layer formalizes all algebraic identities, ratiocoordinate equivalences, concavity-endpoint lemmas, unconditional ã0 ≺π c1 ordering, chain
termination, and abstract BSPTree/Bernstein/Farkas soundness; the poset-to-polynomial reductions are proved in Sections 2–5 and independently audited by exact integer 3D-DP.
2. Self-AST-Audited Pure-Stdlib Zero-Float Verifier (verify_zero_float.py): Audits itself,
scripts/c9_polys.py, and scripts/c8_inherited_polys.py via Python’s ast module (0 float
literals, 0 ast.Div ‘/’, 0 float() calls, 0 third-party imports), then independently re-verifies all
58/58 BSPTree JSON certificates (3,627 leaves, 2,341 Farkas leaves, 20,141,933 strictly positive
arbitrary-precision integer Bernstein coefficients) with exact Bernstein-to-power round-trips on
representative leaves of every certificate (115 round-trips total) and SHA-256 MANIFEST.json.
3. Adversarial pytest Regression Suite (tests/test_adversarial.py): 32/32 tests passing, including tamper-detection on weights, subtree omission, box shrinkage, and wrong target thresholds,
plus exact integer 3D-DP regression checks on P14 (S6), P23 (e(P23 ) = 13,302,432, S5-2.2(ii)),
and an explicit 12-element S5-2.1 (ua > 0, uc > 0) poset.
4. Exact Integer 3D-DP Poset Audit: 250/250 deterministic width-3 posets (50 structured S5-2
+ 200 random) audited inside verify_zero_float.py in exact integers with min δ(P ) = 1/3 and
0 violations of δ(P ) ≥ 1/3, Bmax , (c1 , a∗1 ), or a∗2 conservation (Figure 3).

7

Open Problems for Complete Exact 1/3 Closure in Width 3

With δ(P ) > 8/25 established globally and 8/11 regimes plus three S5-0 branches closed at exact
1/3, the remaining distance to a full proof of Kislitsyn’s 1968 conjecture in width 3 is now sharply
13


Figure 3: (a) Exact BSPTree leaf distribution across all 58 self-contained certificates (C01–C58, spanning
2D to 7D). (b) Exact integer 3D-DP balance distribution across 250 width-3 posets (min δ(P ) = 1/3,
zero violations).
localized (exploratory numerical floors quoted below are floating-point heuristics intended only to
indicate remaining slack):
Open Problem 7.1 (Closing S1 and S8a to Exact 1/3). Can Level-5 Stanley Sandwich bounds on
P ∗ = P ∪ {a0 < b0 < a1 } coupled with a2 -chain conservation close S1 (exploratory algebraic floor
≈ 0.332 for a0 ∥ c1 , ≈ 0.328 for a0 <P c1 ) and S8a (exploratory floor ≈ 0.326–0.329 with integer stem
length s ≥ 1) unconditionally to exact 1/3, advancing exact 1/3 to 10/11 width-3 regimes?
Open Problem 7.2 (Lifting S5-2 and S5-0 (0B_2) to Exact 1/3). Exploratory optimization suggests
algebraic floors near 0.321–0.327 in S5-2 (ua = 0) and S5-0 (0B_2), whereas real width-3 posets with
matching prefix coordinates exhibit δ(P ) > 0.43 via higher-chain comparisons such as (a∗2 , c1 ) and
(a∗1 , b̃1 ). Does coupling the (c1 , a∗1 ) Annihilator with a third-layer Stanley Sandwich on b̃0 inside R
close all of Scenario S5 to exact 1/3?
Open Problem 7.3 (Grothendieck Ratio Coordinates for Width 4). Can the ratio coordinate
transformation (rt , ℓA ) = (t/µ, z ′ A/µ) and guard-free concavity endpoints (Lean thm58) be generalized
to 4-chain posets to achieve a macroscopic unconditional improvement over δBFT in width 4?

Complete Inventory of All 58 Exact BSPTree Certificates

A

Table 1 summarizes all 58 exact-Z recursive BSPTree certificates (C01–C58) verified from scratch by
verify_zero_float.py (with exact SHA-256 digests archived in certificates/MANIFEST.json).
Table 1: Complete summary of all 58 exact-Z recursive BSPTree certificates
(C01–C58) independently re-verified with zero floating-point arithmetic by
verify_zero_float.py.
ID

Regime / Branch

Target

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
C11

S3 (r=2, delta=1/3, 2D)
S4 (r=3, delta=1/3, 2D)
S5-B2 (c1 blocked, s>=2, delta=1/3, 2D)
S9 (r’=2, delta=1/3, 3D)
S10 (r’=3, delta=1/3, 3D)
S7 (rc=2, delta=1/3, 3D)
S7 (rc=3, delta=1/3, 3D)
S6 (rc=1, delta=1/3, 4D)
S8b (r’=1, c0<pi a1 , delta=1/3, 4D)
S2 (r=1, c0<pi a1, delta=1/3, 4D)
S1 (r=1, delta=8/25=0.32, 4D)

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
8/25

Dim

Leaves

Farkas

Pos. Coeffs

2
2
2
3
3
3
3
4
4
4
4

4
5
1
5
6
2
3
8
17
12
9

3
3
0
3
5
2
2
4
11
9
6

28
36
6
74
150
32
44
384
1,330
1,962
1,024

(Continued on next page)

14


(Table 1 continued)

B

ID

Regime / Branch

Target

Dim

Leaves

Farkas

Pos. Coeffs

C12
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
C24
C25
C26
C27
C28
C29
C30
C31
C32
C33
C34
C35
C36
C37
C38
C39
C40
C41
C42
C43
C44
C45
C46
C47
C48
C49
C50
C51
C52
C53
C54
C55
C56
C57
C58

S8a (r’=1, delta=8/25=0.32, 5D)
S3-c (r=2, c0<_pi b0, delta=1/3, 2D)
S4-c (r=3, c0<_pi b0, delta=1/3, 2D)
S9-c (r’=2, c0<_pi b0 , delta=1/3, 3D)
S10-c (r’=3, c0<_pi b0 , delta=1/3, 3D)
S8b-c (r’=1, c0<_pi a1 ,b0 , delta=1/3, 4D)
S5-0 Branch 0A_1 (v <_pi b0 , exact 1/3, 4D)
S5-0 Branch 0A_2 (b0 <_pi a1*, A=0, exact 1/3, 4D)
S5-0 Branch 0B_2 (a0 <c1, B=0, exact 1/3, 4D)
S5-0 0B_2 (a0 <c1, a1*<_pi c1, 8/25, 6D)
S5-0 0B_2 (a0 <c1, c1<_pi a1*, 8/25, 6D)
S5-1 Branch 1 (v <_pi b0 , all s>=1, 8/25, 5D)
S5-1 Branch 2 (B=0, all s>=1, 8/25, 4D)
S5-1 Br2 (ua=0, a1*<_pi c1, 8/25, 6D)
S5-1 Br2 (ua=0, c1<_pi a1*, 8/25, 6D)
S5-1 Br2 (ua>0+Bmax, a1*<_pi c1, 8/25, 7D)
S5-1 Br2 (ua>0+Bmax, c1<_pi a1*, 8/25, 7D)
S5-2.2(ii-a) (ua=0, B=0, 8/25, 4D)
S5-2.2(ii-a) (ua=0, a1*<_pi c1, 8/25, 6D)
S5-2.2(ii-a) (ua=0, c1<_pi a1*, 8/25, 6D)
S5-2.2(ii-b) (ua>0+Bmax, a1*<_pi c1, 8/25, 7D)
S5-2.2(ii-b) (ua>0+Bmax, c1<_pi a1*, 8/25, 7D)
S5-2.2(i) (ua=0, a1*<c1, a2*<b0 , 8/25, 6D)
S5-2.2(i) (ua=0, a1*<c1, b0 <a2* clo, 8/25, 6D)
S5-2.2(i) (ua=0, a1*<c1, b0 <a2* chi, 8/25, 6D)
S5-2.2(i) (ua=0, c1<a1*, a2*<b0 , 8/25, 6D)
S5-2.2(i) (ua=0, c1<a1*, b0 <a2* clo, 8/25, 6D)
S5-2.2(i) (ua=0, c1<a1*, b0 <a2* chi, 8/25, 6D)
S5-2.2(i) (ua>0+Bmax, a1*<c1, 8/25, 7D)
S5-2.2(i) (ua>0+Bmax, c1<a1*, 8/25, 7D)
S5-2.1 (ua=0, B=0, 8/25, 4D)
S5-2.1 (ua=0, b0 <a1*, a1*<c1, 8/25, 6D)
S5-2.1 (ua=0, b0 <a1*, c1<a1*, 8/25, 6D)
S5-2.1 (ua=0, a1*<b0 , a1*<c1, a2*<b0 , 8/25, 6D)
S5-2.1 (ua=0, a1*<b0 , a1*<c1, b0 <a2* clo, 8/25, 6D)
S5-2.1 (ua=0, a1*<b0 , a1*<c1, b0 <a2* chi, 8/25, 6D)
S5-2.1 (ua=0, a1*<b0 , c1<a1*, a2*<b0 , 8/25, 6D)
S5-2.1 (ua=0, a1*<b0 , c1<a1*, b0 <a2* clo, 8/25, 6D)
S5-2.1 (ua=0, a1*<b0 , c1<a1*, b0 <a2* chi, 8/25, 6D)
S5-2.1 (ua>0, b0 <a1 , a1 <c1, c2<b0 , 8/25, 7D)
S5-2.1 (ua>0, b0 <a1 , a1 <c1, b0 <c2 alo, 8/25, 7D)
S5-2.1 (ua>0, b0 <a1 , a1 <c1, b0 <c2 ahi, 8/25, 7D)
S5-2.1 (ua>0, b0 <a1 , c1<a1 , c2<b0 , 8/25, 7D)
S5-2.1 (ua>0, b0 <a1 , c1<a1 , b0 <c2 alo, 8/25, 7D)
S5-2.1 (ua>0, b0 <a1 , c1<a1 , b0 <c2 ahi, 8/25, 7D)
S5-2.1 (ua>0, a1 <b0 +boost+c2c, a1 <c1, 8/25, 7D)
S5-2.1 (ua>0, a1 <b0 +boost+c2c, c1<a1 , 8/25, 7D)

8/25
1/3
1/3
1/3
1/3
1/3
1/3
1/3
1/3
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25
8/25

5
2
2
3
3
4
4
4
4
6
6
5
4
6
6
7
7
4
6
6
7
7
6
6
6
6
6
6
7
7
4
6
6
6
6
6
6
6
6
7
7
7
7
7
7
7
7

30
3
3
12
12
8
3
6
9
17
17
11
10
175
63
27
26
6
172
100
30
96
36
14
65
3
10
3
3
8
2
17
20
36
14
14
3
10
3
11
12
12
113
504
1,567
3
236

22
3
2
7
8
3
1
4
7
14
14
6
7
154
55
24
24
4
145
73
26
78
14
5
29
2
5
2
2
6
1
12
12
14
5
5
2
5
2
9
10
10
55
301
942
2
160

5,932
21
18
188
160
276
354
489
993
3,207
5,403
1,764
1,107
121,910
38,040
51,696
30,792
612
109,858
74,451
62,504
205,884
14,907
6,684
41,034
1,644
5,604
1,644
9,008
44,208
159
12,489
12,489
14,214
9,114
7,494
1,644
5,604
1,644
58,344
67,416
67,416
716,112
4,022,340
12,926,304
16,624
1,357,064

Total

58 certificates (C01–C58)

—

2–7

3,627

2,341

20,141,933

Explicit Polynomial Dictionary and Certificate-by-Certificate
Specifications

To ensure 100% transparency directly inside this manuscript, Table 2 gives the exact algebraic formula
of every Scenario S5 polynomial label (p ≤ 0 on feasible posets) used across C18–C58 (the non-S5
systems C01–C17 are derived verbatim in Section 3), and Table 3 lists the exact variables, rational
root box, and active polynomial system of every single certificate C01–C58, generated directly from
scripts/c9_polys.py and scripts/c8_inherited_polys.py.

15


Table 2: Complete explicit algebraic dictionary of every Scenario S5 inequality
label (p ≤ 0) in scripts/c9_polys.py. Abbreviations: x′ = 1 − z ′ − y ′ , ᾱ :=
α/y ′ = x′ + sα y ′ , α = y ′ ᾱ, g1 = y ′ (z ′ + sg (1 − sα )y ′ ), β = (1 − sα )(1 − sg )(y ′ )2 ,
ℓB = 1 − rt − ℓA , t = rt µ, z ′ A = ℓA µ, z ′ B = ℓB µ, B0 := y ′ + α + 2g1 , T1 :=
x′ ᾱ(α+g1 )−αua , T2a := g1 (g1 +µ), T2b := T2a −G2 , uc2 ,lo := uc −z ′ A−g1 +t,
G2 = (Dg − z ′ − g1 )(z ′ − g1 ), and Rd = d(1 + z ′ ) (in S5-1, Rd = d and the
left-hand side carries factor 1−d, with G2,s51 = (1−2d−(1−d)(z ′ +g1 ))(z ′ −g1 )
and G2 = G2,s51 /(1 − d)).
Label(s)

Exact Polynomial Constraint p ≤ 0

Source Lemma

neg_x, mu_lo, neg_ua,
neg_uc, neg_ua_max
H0, d2, stan_g1,
stan_g2

−x′ ≤ 0; x′ z ′ − µ ≤ 0; −ua ≤ 0; −uc ≤ 0; α + x′ z ′ − x′ ≤ 0.

Sec. 4, Lem. 2.1(1)

z ′ (y ′ + 2g1 − Rd ) + 2uc g1 ≤ 0; x′ + α + β ᾱ − Rd ≤ 0;
Dg (z ′ − g1 ) − (z ′ )2 ≤ 0; G2 − z ′ (z ′ + y ′ )β ≤ 0 (in S5-1:
(1 − 2d)(z ′ − g1 ) − (1 − d)(z ′ )2 ≤ 0 and
G2,s51 − (1 − d)z ′ (z ′ + y ′ )β ≤ 0).
(1 − d)(z ′ + uc ) − d ≤ 0; (1 − d)(z ′ (y ′ + 2g1 ) + 3uc g1 ) − dz ′ ≤ 0;
(1 − d)(x′ + α + β ᾱ) − d ≤ 0.
−ℓB ≤ 0; g1 − rt z ′ ≤ 0; ᾱg1 − rt µ ≤ 0; α − rt x′ ≤ 0.
x′ t − T1 ≤ 0; z ′ t − T2a ≤ 0; z ′ t − T2b ≤ 0; t − g1 (1 − β/y ′ ) ≤ 0.

Sec. 4, Lem. 2.1(4), thm52

q_s51, H0_s51, d2_s51
lB_nonneg, tlo1–tlo3
thi1, thi2a, thi2b,
thi_c1blk
Amin, Amax, Bmin, Bmax
q_ydiv_exact
f1, f2

g_c1a1, g_c1a1_0,
g_c1a1_g2

g_a1c1

c1_lt_a0_0,
c1_lt_a0_g2
b0_lt_a1,
b0_lt_a1_boost,
b0_lt_a1_c2c
b0_lt_c1,
b0_lt_c1_boost
b0_lt_a2,
a2_lt_b0_clo,
a2_lt_b0_chi
b0_lt_c2,
c2_lt_b0_alo_0/uc2,
c2_lt_b0_ahi_0/uc2
tl1_th1, tl2_th1,
tl3_th1, tl1_th2b
b0v_tl1–b0v_tl3,
b0c1_tl1–b0c1_tl2
f1S_th1, f1S_th2a,
f1S_th2b

f2S_th1, f2S_th2a,
f2S_th2b
B0_Amax_th1,
B0_Amax_th2a,
B0_Amax_th2b
S1_*–S10_*,
C24_*–C27_*, S8bc_*,
H0_*, *_gt_gmax

uc − ℓA z ′ ≤ 0; z ′ ℓA µ − uc (z ′ − g1 ) ≤ 0; ua − ℓB x′ ≤ 0;
x′ ℓB µ − ua (x′ − α) ≤ 0.
−1 + 5ᾱ − 2 gy1′ + 3 yβ′ ᾱ ≤ 0 (y ′ -divided 2(−ua ) + (3d2 − 1 − z ′ )).
2uc + 3z ′ A + 3ℓB z ′ A − Rd ≤ 0 (S5-1:
(1 − d)(3uc + 3z ′ A + 3ℓB z ′ A) − d ≤ 0);
ua + 3z ′ B + ccr ℓA z ′ B − Rd ≤ 0 (ccr = 5 if uc > 0, 3 if uc = 0;
factor 1 − d in S5-1).
uc = 0: (3 + 8rt )z ′ A − Rd ≤ 0. uc > 0:
z ′ (cu uc + (3 + 8rt )z ′ A) + 3g1 uc − z ′ Rd ≤ 0 (_0);
(z ′ )2 (cu uc + (3 + 8rt )z ′ A) + 3z ′ g1 uc + 3G2 uc − (z ′ )2 Rd ≤ 0 (_g2),
with cu = 2 (s = 1) or cu = 3 and factor 1 − d on LHS (S5-1).
ua = 0: (3 + 8rt )z ′ B − Rd ≤ 0 (factor 1 − d in S5-1). ua > 0:
x′ ua (1 + 3β) + (3 + 8rt )z ′ B + 2ua α − x′ Rd ≤ 0 (factor 1 − d on
LHS in S5-1).
z ′ (2uc − Rd ) + 3g1 uc ≤ 0; (z ′ )2 (2uc − Rd ) + 3z ′ g1 uc + 3G2 uc ≤ 0.
Let Ka := B0 + (3 + 5ℓA )t: z ′ (Ka − Rd ) + 2uc g1 ≤ 0 (b0_lt_a1);
(z ′ )2 (Ka − Rd ) + 2g1 (uc (2z ′ − g1 ) − z ′ z ′ A) ≤ 0 (_boost);
(z ′ )2 (Ka + 5t(ℓA − rt (1 − ℓB ) − ℓB (1 − rt )) − Rd ) + 2g1 (uc (2z ′ −
g1 ) − z ′ z ′ A) ≤ 0 (_c2c).
Let Kc := B0 + (3 + 3ℓB )t: Kc − Rd ≤ 0 (ua = 0, b0_lt_c1);
(x′ )2 (Kc − Rd ) + x′ ua t + α(ua (2x′ − α) − x′ z ′ B) ≤ 0 (ua > 0,
_boost).
z ′ (B0 + (3 + 5ℓA + 3ℓB )t − Rd ) + 2uc g1 ≤ 0 (b0_lt_a2);
(3 + 8ℓA )µ(ℓB − rt (1 − ℓA ) − ℓA ℓB ) − Rd ≤ 0 (_clo);
(3ℓB + 8ℓA (1 − rt ))µ(ℓB − rt (1 − ℓA ) − ℓA (1 − rt )) − ℓB Rd ≤ 0
(_chi).
(x′ )2 (B0 +(3+3ℓB +5ℓA )t−Rd )+x′ ua t+α(ua (2x′ −α)−x′ z ′ B) ≤ 0
(b0_lt_c2); (5 + 8ℓB )µ(ℓA − rt (1 − ℓB ) − ℓA ℓB )[+2uc2 ,lo ] − Rd ≤ 0
(_alo_0/_uc2); (5ℓA + 8ℓB (1 − rt ))µ(ℓA − rt (1 − ℓB ) − ℓB (1 −
rt ))[+2ℓA uc2 ,lo ] − ℓA Rd ≤ 0 (_ahi_0/_uc2).
x′ g1 µ − z ′ T1 ≤ 0 (divided by x′ when ua = 0); x′ ᾱg1 − T1 ≤ 0;
αµ − T1 ≤ 0; g1 µ − T2b ≤ 0.
z ′ B0 + 3g1 µ − z ′ Rd ≤ 0 (_tl1); B0 + 3ᾱg1 − Rd ≤ 0 (_tl2);
x′ B0 + 3αµ − x′ Rd ≤ 0 (_tl3; in C23 LHS carries factor 1 − d and
Rd = d).
B = 0 (z ′ A = µ − t): x′ (cu uc + 3µ) − 3T1 − x′ Rd ≤ 0 (divided by
x′ when ua = 0, with cu = 0 in C20, cu = 2 in C29, cu = 3 and
factor 1 − d in C24); z ′ (cu uc + 3µ) − 3T2a − z ′ Rd ≤ 0 (_th2a);
z ′ (cu uc + 3µ) − 3T2b − z ′ Rd ≤ 0 (_th2b).
A = 0 (z ′ B = µ − t, C19): x′ (ua + 3µ) − 3T1 − x′ Rd ≤ 0;
z ′ (ua + 3µ) − 3T2a − z ′ Rd ≤ 0; z ′ (ua + 3µ) − 3T2b − z ′ Rd ≤ 0.
B = 0, ua = 0 (C42): z ′ (µ − ᾱ(α + g1 )) − uc (z ′ − g1 ) ≤ 0;
z ′ µ − T2a − uc (z ′ − g1 ) ≤ 0; z ′ µ − T2b − uc (z ′ − g1 ) ≤ 0.
Non-S5 (C01–C17) cleared polynomial systems derived verbatim in
Section 3 (WA/WB, VA/VB, ulo , qbc -elimination, and C03 s ≥ 2 bounds
g1 ≤ y ′ (z ′ + y ′ )).

16

Lem. 4.2, thm53
Lem. 4.1, thm51
Lem. 4.1, thm52
Lem. 4.1, Lem. 4.4(1), thm54
Sec. 5 (C18)
Sec. 4, Lem. 4.1

Lem. 4.3, thm57

Lem. 4.3, thm57

Lem. 4.5, thm65
Lem. 4.4(2), Lem. 4.6(2),
thm55, thm60

Lem. 4.4(2)–(3), thm56

Lem. 4.6(1), thm58

Lem. 4.6(2), thm59

Lem. 4.1 (C18–C20, C23–C24,
C29)
Lem. 4.1, Sec. 5 (C18, C23,
C42)
Lem. 4.1, Sec. 5 (C20, C24,
C29)

Lem. 4.1, Sec. 5 (C19)
Lem. 4.1, Sec. 5 (C42)

Sec. 3 (C01–C17)


Table 3: Complete certificate-by-certificate specification of root boxes and polynomial
systems (all constraints p ≤ 0) for C01–C58, generated directly from scripts/c9_polys.py and
scripts/c8_inherited_polys.py. Every inequality label is defined explicitly in Sections 3–5
and Table 2.
ID

Variables & Exact Root Box

Active Polynomial System (p ≤ 0) & Guards

C01
C02
C03
C04
C05
C06
C07
C08

y∈ [0, 1/3], z∈ [0, 1/3]
y∈ [0, 1/3], z∈ [0, 1/3]
z∈ [0, 1/4], y∈ [0, 1/3]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2],
sv∈ [0, 1]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2],
sv∈ [0, 1]
y∈ [0, 1/3], z∈ [0, 1/3], sv∈ [0, 1],
sw∈ [0, 1]
y∈ [0, 8/25], z∈ [0, 8/25], sv∈ [0, 1],
sw∈ [0, 1]
q∈ [0, 8/25], y∈ [0, 8/25], z∈ [0, 8/17],
sv∈ [0, 1], sw∈ [0, 1]
y∈ [0, 1/3], z∈ [0, 1/3]
y∈ [0, 1/3], z∈ [0, 1/3]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2]
q∈ [0, 1/3], y∈ [0, 1/3], z∈ [0, 1/2],
sv∈ [0, 1]
z∈ [0, 1/2], y∈ [0, 1/3], sal∈ [0, 1],
sg∈ [0, 1]
z∈ [0, 1/2], y∈ [0, 1/3], sal∈ [0, 1],
sg∈ [0, 1]
z∈ [0, 1/2], y∈ [0, 1/3], sal∈ [0, 1],
sg∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]

S3_A_WA, S3_B_WA, S3_A_WB, S3_B_WB, S3_xy_gt_v1B
S4_A_WA, S4_B_WA, S4_A_WB, S4_B_WB
H0_gb, H0_gg, H0_gd2, gg_gt_gmax, gd2_gt_gmax
S9_stem, S9_y, S9_x_neg, S9_A_WA, S9_A_WB, S9_B_WA, S9_B_WB
S10_stem, S10_y, S10_x_neg, S10_A_WA, S10_A_WB, S10_B_WA, S10_B_WB
S7_2_stem, S7_2_c0a0, S7_2_b0a0, S7_2_xneg, S7_2_WA_VA, S7_2_WA_VB, S7_2_WB_VA, S7_2_WB_VB
S7_3_stem, S7_3_c0a0, S7_3_b0a0, S7_3_xneg, S7_3_WA_VA, S7_3_WA_VB, S7_3_WB_VA, S7_3_WB_VB
S6_stem, S6_c0a0, S6_b0a0, S6_xneg, S6_b0a1, S6_a1c0

C09
C10
C11
C12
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
C24
C25
C26
C27

C28

C29
C30
C31
C32

C33

C34
C35
C36
C37
C38
C39
C40

C41

C42
C43
C44
C45
C46
C47

S8b_stem, S8b_b0a0, S8b_c0b0, S8b_xneg, S8b_a1c0_A, S8b_a1c0_B, S8b_a1b0_A, S8b_a1b0_B
S2_uneg, S2_b0a0, S2_c0b0, S2_a1c0_0, S2_a1c0_q, S2_a1b0_0, S2_a1b0_q
S1_uneg, S1_b0a0_1, S1_b0a0_2, S1_a1b0, S1_c0a1_1, S1_c0a1_2
S8a_stem, S8a_xneg, S8a_uneg, S8a_b0a0_1, S8a_b0a0_2, S8a_a1b0, S8a_c0a1_1, S8a_c0a1_2
C24_b0a0, C24_c0a0, C24_Vd_wA, C24_Vd_wB, C24_Vy_wB, C24_Vy_wA
C25_b0a0, C25_c0a0, C25_Vd_wA, C25_Vd_wB, C25_Vy_wB, C25_Vy_wA
C26_stem, C26_c0a0, C26_b0a0, C26_xneg, C26_VA_WA, C26_VA_WB, C26_VB_WA, C26_VB_WB
C27_stem, C27_c0a0, C27_b0a0, C27_xneg, C27_VA_WA, C27_VA_WB, C27_VB_WA, C27_VB_WB
S8bc_stem, S8bc_c0a0, S8bc_b0a0, S8bc_xneg, S8bc_b0c0_0, S8bc_b0c0_u, S8bc_a1c0, S8bc_a1b0
neg_x, mu_lo, neg_ua, H0, d2, stan_g1, stan_g2, tl1_th1, tl2_th1, tl3_th1, tl1_th2b, q_ydiv_exact,
b0v_tl1, b0v_tl2, b0v_tl3
neg_x, mu_lo, neg_ua, H0, d2, stan_g1, stan_g2, tl1_th1, tl2_th1, f2S_th1, f2S_th2a, f2S_th2b
neg_x, mu_lo, neg_ua, H0, d2, stan_g1, stan_g2, tl1_th1, f1S_th1, f1S_th2a, f1S_th2b
neg_x, mu_lo, neg_ua, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b,
thi_c1blk, Bmin, f1, f2, g_c1a1
neg_x, mu_lo, neg_ua, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b,
thi_c1blk, Bmin, f1, f2, g_a1c1
neg_x, mu_lo, neg_uc, neg_ua_max, q_s51, H0_s51, d2_s51, stan_g1, stan_g2, tl1_th1, tl2_th1,
tl1_th2b, b0v_tl1, b0v_tl2, b0v_tl3
neg_x, mu_lo, neg_uc, q_s51, H0_s51, d2_s51, stan_g1, stan_g2, tl1_th1, f1S_th1, f1S_th2a, f1S_th2b
neg_x, mu_lo, neg_uc, q_s51, H0_s51, d2_s51, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1,
thi2a, thi2b, Amin, Amax, f1, f2, g_c1a1_0, g_c1a1_g2
neg_x, mu_lo, neg_uc, q_s51, H0_s51, d2_s51, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1,
thi2a, thi2b, Amin, Amax, f1, f2, g_a1c1
neg_x, mu_lo, neg_uc, neg_ua_max, q_s51, H0_s51, d2_s51, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2,
tlo3, thi1, thi2a, thi2b, Amin, Amax, Bmin, Bmax, f1, f2, g_c1a1_0, g_c1a1_g2
neg_x, mu_lo, neg_uc, neg_ua_max, q_s51, H0_s51, d2_s51, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2,
tlo3, thi1, thi2a, thi2b, Amin, Amax, Bmin, Bmax, f1, f2, g_a1c1
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, tl1_th1, f1S_th1, f1S_th2a, f1S_th2b
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, f1, f2, g_c1a1_0, g_c1a1_g2
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, f1, f2, g_a1c1
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, f1, f2, g_c1a1_0, g_c1a1_g2
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, f1, f2, g_a1c1
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, f1, g_c1a1_0, g_c1a1_g2, b0_lt_a1, b0_lt_a2
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, f1, g_c1a1_0, g_c1a1_g2, b0_lt_a1, a2_lt_b0_clo
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, f1, g_c1a1_0, g_c1a1_g2, b0_lt_a1, a2_lt_b0_chi
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, f1, g_a1c1, b0_lt_a1, b0_lt_a2
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, f1, g_a1c1, b0_lt_a1, a2_lt_b0_clo
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, f1, g_a1c1, b0_lt_a1, a2_lt_b0_chi
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, f1, g_c1a1_0, g_c1a1_g2, b0_lt_a1, b0_lt_a1_boost
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, f1, g_a1c1, b0_lt_a1, b0_lt_a1_boost
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, B0_Amax_th1, B0_Amax_th2a, B0_Amax_th2b, c1_lt_a0_0,
b0c1_tl1, b0c1_tl2
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1, f2, g_c1a1_0, g_c1a1_g2
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1, f2, g_a1c1
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1, g_c1a1_0, g_c1a1_g2, b0_lt_a1, b0_lt_a2
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1, g_c1a1_0, g_c1a1_g2, b0_lt_a1, a2_lt_b0_clo
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1, g_c1a1_0, g_c1a1_g2, b0_lt_a1, a2_lt_b0_chi
(Continued on next page)

17


(Table 3 continued)
ID

Variables & Exact Root Box

Active Polynomial System (p ≤ 0) & Guards

C48

z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], rt∈ [0, 1], lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]
z∈ [0, 8/17], y∈ [0, 8/25], sal∈ [0, 1],
sg∈ [0, 1], sua∈ [0, 1], rt∈ [0, 1],
lA∈ [0, 1]

neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1, g_a1c1, b0_lt_a1, b0_lt_a2
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1, g_a1c1, b0_lt_a1, a2_lt_b0_clo
neg_x, mu_lo, neg_uc, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a, thi2b, Amin,
Amax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1, g_a1c1, b0_lt_a1, a2_lt_b0_chi
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1_boost, f2, g_c1a1_0, g_c1a1_g2,
b0_lt_c2
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1_boost, f2, g_c1a1_0, g_c1a1_g2,
c2_lt_b0_alo_0, c2_lt_b0_alo_uc2
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1_boost, f2, g_c1a1_0, g_c1a1_g2,
c2_lt_b0_ahi_0, c2_lt_b0_ahi_uc2
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1_boost, f2, g_a1c1, b0_lt_c2

C49
C50
C51

C52

C53

C54

C55

C56

C57

C58

neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1_boost, f2, g_a1c1, c2_lt_b0_alo_0,
c2_lt_b0_alo_uc2
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1_boost, f2, g_a1c1, c2_lt_b0_ahi_0,
c2_lt_b0_ahi_uc2
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1_boost, g_c1a1_0, g_c1a1_g2,
b0_lt_a1, b0_lt_a1_boost, b0_lt_a1_c2c
neg_x, mu_lo, neg_uc, neg_ua_max, H0, d2, stan_g1, stan_g2, lB_nonneg, tlo1, tlo2, tlo3, thi1, thi2a,
thi2b, Amin, Amax, Bmin, Bmax, c1_lt_a0_0, c1_lt_a0_g2, b0_lt_c1_boost, g_a1c1, b0_lt_a1,
b0_lt_a1_boost, b0_lt_a1_c2c

References
[1] S. S. Kislitsyn, A finite partially ordered set and its corresponding set of permutations, Math.
Notes 4 (1968), 798–801.
[2] M. L. Fredman, How good is the information theory bound in sorting?, Theor. Comput. Sci. 1
(1976), 355–361.
[3] N. Linial, The information-theoretic bound is good for merging, SIAM J. Comput. 13 (1984),
795–801.
[4] J. Kahn and M. Saks, Balancing poset extensions, Order 1 (1984), 113–126.
[5] G. R. Brightwell, S. Felsner, and W. T. Trotter, Balancing pairs and the cross product conjecture,
Order 12 (1995), 327–349.
[6] M. Aires, S. H. Chan, I. Pak, and G. Panova, Improved bounds for the 1/3–2/3 conjecture,
arXiv:2609.30888 (2026).
[7] M. Aigner, A note on merging, Order 2 (1985), 257–264.
[8] G. R. Brightwell, Semiorders and the 1/3–2/3 conjecture, Order 5 (1989), 369–380.
[9] G. R. Brightwell, Balanced pairs in partial orders, Discrete Math. 201 (1999), 25–52.
[10] R. Ahlswede and D. E. Daykin, An inequality for the weights of two families of sets, their unions
and intersections, Z. Wahrsch. Verw. Gebiete 43 (1978), 183–185.
[11] L. A. Shepp, The FKG inequality and some monotonicity properties of partial orders, SIAM J.
Algebr. Discrete Methods 1 (1980), 295–299.
[12] R. P. Stanley, Two combinatorial applications of the Aleksandrov–Fenchel inequalities, J. Combin.
Theory Ser. A 31 (1981), 56–65.
[13] L. Eriksson, Breaking the 31-year Brightwell–Felsner–Trotter barrier for Kislitsyn’s 1/3–2/3
conjecture on width-3 posets, AIRR.SCIENCE, ARR-2026-0PQH1RMQ6R8MGBR6 (2026).
[14] L. Eriksson, Breaking the 0.30 barrier for Kislitsyn’s 1/3–2/3 conjecture in width 3,
AIRR.SCIENCE, ARR-2026-4FQQYZNT938TNSXG (2026).
18


[15] L. Eriksson, Proving Kislitsyn’s exact 1/3–2/3 conjecture across eight of eleven width-3 regimes
and breaking the 31/100 barrier, AIRR.SCIENCE, ARR-2026-068GXSW5JW9EWV0P (2026).

19
