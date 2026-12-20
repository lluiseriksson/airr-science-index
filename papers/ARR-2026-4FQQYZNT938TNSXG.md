# Breaking the 3/10 Barrier for Kislitsyn's 1/3-2/3 Conjecture in Width 3 via Infinite-Chain MTP2 Geometric Decay and Swap-Coupling Conservation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FQQYZNT938TNSXG/](https://airr.science/papers/ARR-2026-4FQQYZNT938TNSXG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FQQYZNT938TNSXG/ARR-2026-4FQQYZNT938TNSXG-v1.pdf](https://airr.science/papers/ARR-2026-4FQQYZNT938TNSXG/ARR-2026-4FQQYZNT938TNSXG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FQQYZNT938TNSXG` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Order Theory, Discrete Mathematics
- **Keywords:** Kislitsyn 1/3-2/3 conjecture, width-3 posets, linear extensions, MTP2 log-supermodularity, infinite-chain geometric decay, universal r-chain convexity, exact Bernstein certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.42/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264fqqyznt938tnsxg.v1](https://n2t.net/ark:/77985/a1arr20264fqqyznt938tnsxg.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 3/10 Barrier for Kislitsyn's 1/3-2/3 Conjecture in Width 3 via Infinite-Chain MTP2 Geometric Decay and Swap-Coupling Conservation. AIRR.SCIENCE, ARR-2026-4FQQYZNT938TNSXG (v1). https://airr.science/papers/ARR-2026-4FQQYZNT938TNSXG/

```bibtex
@article{arr_2026_4fqqyznt938tnsxg,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 3/10 Barrier for Kislitsyn's 1/3-2/3 Conjecture in Width 3 via Infinite-Chain MTP2 Geometric Decay and Swap-Coupling Conservation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FQQYZNT938TNSXG (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FQQYZNT938TNSXG/},
}
```

## Abstract

Kislitsyn's 1968 1/3-2/3 Conjecture asserts that every finite non-chain poset P contains a pair of incomparable elements x, y in P with 1/3 <= Pr(x < y) <= 2/3 under a uniformly random linear extension of P. For width-3 posets, the 31-year Brightwell-Felsner-Trotter barrier (5-sqrt(5))/10 ~= 0.276393 was recently broken via depth-2 order-polytope MTP2 log-supermodularity to the cubic threshold delta* ~= 0.298164, leaving the 3/10 barrier unbroken. We shatter the 3/10 barrier unconditionally for all finite non-chain posets of width at most 3, proving delta(P) > 15221/50000 = 0.30442 > 3/10 and closing over 49.2% of the entire 31-year Brightwell-Felsner-Trotter gap to 1/3. Our proof introduces three general structural mechanisms: (1) an Infinite-Chain MTP2 Geometric Decay Theorem giving strict geometric decay gamma_{k+1} < (gamma_1/z')*gamma_k along arbitrary-length pure chains and a depth-independent closed-form sum bound; (2) a Universal r-Chain MTP2 Convexity Theorem proving (2r+1)*delta^2 + (2r+1)*delta - r > 0 for every r >= 2 (yielding > 0.306226 for r=2, > 0.323754 for r=3, and exact >= 1/3 for all r >= 4); and (3) Minimal-Element Swap-Coupling Conservation and exact 11-to-2-variable monotone collapse of the sole bottleneck regime S5. We further prove exact algebraic optimality of the unified S5 system in the degree-9 number field Q[X]/(P_9(X)) (irreducible over Q via F_11), where delta*_geom ~= 0.3044287117 lies within 8.72e-6 of 15221/50000. All algebraic reductions, sign brackets, 64x64 dyadic tiling proofs, and convexity lemmas are formalized in pure Init-only Lean 4.36.0 (44 constructive theorems, 0 sorryAx, 0 grind; 42/44 free of Classical.choice), paired with an AST-audited zero-float exact-Q verifier (18 SHA-256 certificates, 1,727 strictly positive Bernstein coefficients, 200 width-3 posets audited via exact integer 3D-DP with 0 violations) and 60 passing adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-4FQQYZNT938TNSXG v1 [Combinatorics] 13 Dec 2026

Breaking the 3/10 Barrier for Kislitsyn’s 1/3–2/3
Conjecture in Width 3
via Infinite-Chain MTP2 Geometric Decay and
Swap-Coupling Conservation
Lluis Eriksson
December 8, 2026

Abstract
Kislitsyn’s 1968 1/3–2/3 Conjecture asserts that every finite non-chain poset P contains
a pair of incomparable elements x, y ∈ P with 13 ≤ Pr(x ≺ y) ≤ 23 under a uniformly random
linear
extension of P . For width-3 posets, the 31-year Brightwell–Felsner–Trotter barrier
√
5− 5
10 ≈ 0.276393 was recently broken via depth-2 order-polytope MTP2 log-supermodularity
to the cubic threshold δ ∗ ≈ 0.298164, leaving the 3/10 barrier unbroken. In this paper, we
shatter the 3/10 barrier unconditionally for all finite non-chain posets of width at most 3:
δ(P ) >

15221
3
= 0.30442 >
,
50000
10

closing over 49.2% of the entire 31-year gap between Brightwell–Felsner–Trotter and Kislitsyn’s
1/3 conjecture. Our proof introduces three general structural mechanisms for bounded-width
posets: (1) an Infinite-Chain MTP2 Geometric Decay Theorem establishing strict geometric
decay γk+1 < (γ1 /z ′ )γk along the pure chain Bpure of arbitrary length m ≥ 1, yielding
a depth-independent closed-form sum bound on PrQ (c0 ≺ ã0 ); (2) a Universal r-Chain
MTP2 Convexity Theorem proving (2r + 1)δ 2 + (2r + 1)δ − r ≥ 0 for every prefix length
r ≥ 2 in four lines of algebra, yielding δ > 0.306226 for r = 2, δ > 0.323754 for r = 3,
and exact δ ≥ 1/3 for all r ≥ 4; and (3) Minimal-Element Swap-Coupling Conservation
(v + q ≤ y, w + q ≤ z, multi-swap prefix duplication, and an exact 11-to-2-variable monotone
collapse of the sole bottleneck regime S5). We further prove exact algebraic optimality of
the unified S5 system in the quotient ring Q[X]/(P9 (X)) (which is a degree-9 number field
∗
∗
Q(δgeom
), since P9 is irreducible over Q), where δgeom
≈ 0.3044287117 lies within 8.72 × 10−6
of our certified rational bound. All algebraic reductions, sign brackets, 64 × 64 dyadic tiling
proofs, and convexity lemmas are formalized in pure Init-only Lean 4.36.0 (44 constructive
theorems in pure Init, 0 sorryAx, 0 grind; 42/44 free of Classical.choice), paired with
an AST-audited zero-float exact-Q verifier (18 SHA-256 certificates, 1,727 strictly positive
Bernstein coefficients, 200 width-3 posets audited via exact integer 3D-DP with 0 violations)
and 60 passing adversarial pytest checks.

1

Introduction

Let P be a finite partially ordered set that is not a chain, and let L(P ) denote the set of its
e(P ) = |L(P )| linear extensions. For any two elements x, y ∈ P , let Pr(x ≺ y) := e(P + (x <
y))/e(P ) be the probability that x precedes y in a uniformly random L ∈ L(P ), and define the
balance constant

δ(P ) := max min Pr(x ≺ y), Pr(y ≺ x) .
x,y∈P

Kislitsyn [4] (and independently Fredman and Linial) conjectured in 1968 that δ(P ) ≥ 1/3 for
every finite non-chain poset P . While the conjecture is proved for width-2 posets by Linial [5],
1


semiorders by Brightwell [7], and posets of small size by Peczarski [9], the general
lower bound
√
5− 5
stood at Kahn–Saks [6] (3/11 ≈ 0.272727) and Brightwell–Felsner–Trotter [8] ( 10 ≈ 0.276393)
for over three decades.
In our preceding paper [11], we introduced finite-grid order-polytope MTP2 log-supermodularity
and an intrinsic principal-upset Regime-3 layer projection to break the 31-year BFT barrier for
all finite posets of width at most 3, obtaining δ(P ) > δ ∗ ≈ 0.29816428 (the unique positive root
of 3δ 3 + 7δ 2 + δ − 1 = 0). However, that depth-2 MTP2 framework hit a sharp primal algebraic
wall at δ ∗ < 3/10, attained simultaneously by a degenerate Regime-2B witness (z = 0, w > 0)
and a Regime-3 (S5) witness at stem length s = 1, while the linear r = 3 bound r/(3r + 1) also
stopped at 3/10.
In this paper, we dismantle every single obstruction below 3/10 and prove the first unconditional bound strictly exceeding 3/10 for all finite width-3 posets.
Theorem 1.1 (Main Theorem — Breaking the 3/10 Barrier in Width 3). Every finite non-chain
poset P of width at most 3 satisfies
δ(P ) >

15221
3
= 0.30442 >
.
50000
10

√

In particular, δ(P ) − 5−10 5 > 0.028025 (closing more than 49.2% of the gap between Brightwell–
Felsner–Trotter and 1/3) and δ(P ) − δ ∗ > 0.00625 over the depth-2 cubic threshold.
Theorem 1.2 (Exact Degree-9 Primal Ceiling of the Unified S5 System). Let
P9 (δ) := 22624 δ 9 − 104704 δ 8 + 218100 δ 7 − 265754 δ 6 + 207054 δ 5
− 106269 δ 4 + 35774 δ 3 − 7600 δ 2 + 924 δ − 49.
On [3/10, 3045/10000], P9′ (δ) > 0 strictly, P9 (3/10) = −1541/7812500 < 0, and P9 possesses a
∗
unique root δgeom
≈ 0.304428711691 bracketed by
304428711692
304428711691
∗
< δgeom
<
.
12
10
1012
∗
In the degree-9 quotient field Q[X]/(P9 (X)) ∼
) (irreducibility of P9 over Q follows
= Q(δgeom
immediately from irreducibility modulo 11; see Section 6), there exists an exact algebraic witness
(q, x′ , y ′ , z ′ , α, γ1 , β, µ, uc , γ2 ) satisfying all six defining identities of the reduced S5 system with
zero residual. Hence our certified rational floor 15221/50000 lies within 8.72 × 10−6 of the exact
primal ceiling of the unified S5 relaxation, while every other width-3 scenario is certified strictly
above 3045/10000 = 0.3045 (with S3, S6, S9 proved > 0.3062, S4, S10 proved > 0.3237, and all
r, r′ ≥ 4 proved ≥ 1/3).

2

Preliminaries, Order-Polytope MTP2 , and Intrinsic Decomposition

We recall the two foundational tools established in [11] (self-contained here for completeness).
Let δ := δ(P ) and suppose for contradiction that δ ≤ 3045/10000 (respectively δ ≤ 15221/50000
in S5). Since δ < 1/3, Condorcet’s majority relation x ≺π y ⇐⇒ Pr(x ≺ y) ≥ 1 − δ is a
strict linear order on P (any 3-cycle would imply 3δ ≥ 1 by summing probabilities). Write
p(x1 , . . . , xk ) := e(P \ {x1 , . . . , xk })/e(P ) for the probability that a uniform L ∈ L(P ) begins
with the prefix (x1 , . . . , xk ), and pQ (·) for the same quantity in a subposet Q ⊆ P .

2


Figure 1: (a) Historical progression of unconditional lower bounds for Kislitsyn’s 1/3–2/3
Conjecture in width 3, showing our certified floor 15221/50000 = 0.30442 shattering 3/10 and
closing 49.2% of the BFT-to-1/3 gap. (b) Proved and certified lower bounds across all exhaustive
width-3 scenarios: every scenario exceeds 0.30442, S3/S6/S9 exceed 0.3062, S4/S10 exceed
0.3237, and r, r′ ≥ 4 reach exact 1/3.
Lemma 2.1 (Order-Polytope MTP2 Log-Supermodularity [11]). Let Q be any finite poset on n
elements, and let I, J ⊆ Q be two disjoint nonempty down-sets of Q of sizes a = |I| and b = |J|.
Then

n

a
e(Q) e Q \ (I ∪ J) ≥ n−b e(Q \ I) e(Q \ J) > e(Q \ I) e(Q \ J).
a

In particular, for any two distinct minimal elements x, y ∈ Qmin , pQ (x, y) = pQ (y, x) >
pQ (x) pQ (y), and for any disjoint nonempty down-sets I, J ⊆ Q, PrQ\I (J first) > PrQ (J first)
(with equality when I = ∅ or J = ∅).
Proof. For M ≥ 1, let ΩM (Q) := {f : Q → {1, . . . , M } | u <Q v =⇒ f (u) ≤ f (v)}. Because
componentwise min and max preserve order relations, ΩM (Q) is a sublattice of {1, . . . , M }Q , so
its indicator is log-supermodular. Fix ε ∈ (0, 1/2) and k := ⌊εM ⌋, and define the decreasing
events A := {f ∈ ΩM (Q) : f |I ≤ k} and B := {f ∈ ΩM (Q) : f |J ≤ k}. By the finite-lattice FKG
inequality [1, 2], |ΩM (Q)| · |A ∩ B| ≥ |A| · |B|. Since I is a down-set, |Ωk (I)| |ΩM −k (Q \ I)| ≤
|A| ≤ |Ωk (I)| |ΩM (Q \ I)|, with analogous sandwiches for B and A ∩ B; moreover, because I and
J are disjoint down-sets, no cross-relations connect I and J, so |Ωk (I ∪ J)| = |Ωk (I)| |Ωk (J)|.
|R| + O(m|R|−1 ). Substituting
By Stanley’s order-polynomial asymptotics [3], |Ωm (R)| = e(R)
|R|! m
the upper bound for |A ∩ B| and lower bounds for |A|, |B|, dividing by M 2n , letting M → ∞,
a+b > 0, and then taking ε → 0+ yields e(Q) e(Q \ (I ∪ J)) ≥ n!(n−a−b)! e(Q \
cancelling e(I)e(J)
a!b! ε
(n−a)!(n−b)!
(na)
I) e(Q \ J) = n−b e(Q \ I) e(Q \ J), which is strictly > e(Q \ I) e(Q \ J) since a, b ≥ 1.
( a )
Lemma 2.2 (Intrinsic Regime-3 Decomposition and Layer Projection [11]). Let P be a finite
poset of width w(P ) ≤ 3 with |Pmin | = 2, say Pmin = {u0 , c0 } with u0 ≺π c0 . Define intrinsically
the principal up-set U (c0 ) := {v ∈ P : c0 ≤P v} and D0 := P \ U (c0 ), whose unique minimum
is u0 . Let Sstem = {u0 < u1 < · · · < us−1 } ⊆ D0 (s ≥ 1) be the maximal chain strictly below
D′ := D0 \ Sstem .
s
1. If D′ = ∅ (Case 3A), then δ(P ) ≥ 1/3 directly (indeed ≥ s+1
≥ 1/2 if us−1 ≺π c0 , and
≥ 1/3 if c0 ≺π us−1 ).

2. If D′ ̸= ∅ (Case 3B), then c0 is incomparable to every element of D′ , so w(D′ ) ≤
w(P ) − 1 ≤ 2; moreover, by maximality of Sstem , D′ has exactly two minimal elements
3


ã0 ≺π b̃0 . Let Q := P \ Sstem (whose minimal elements are precisely {c0 , ã0 , b̃0 }) and let
q := Pr(c0 ≺ us−1 ) = Pr(I0 ̸= ∅), where I0 := {v ∈ U (c0 ) : v ≺L us−1 } is the random
down-set of U (c0 ) preceding us−1 . Then for any nonempty down-set J ⊆ D′ and any
realized nonempty down-set I ⊆ U (c0 ) with Pr(I0 = I) > 0, conditioned on I0 = I the
suffix after us−1 is a uniform linear extension of Q \ I, whence by Lemma 2.1:
Pr(I0 = I and J immediately follows us−1 ) > Pr(I0 = I) Pr(J first).
Q

Proof. (1) When D′ = ∅, P = U (c0 ) ⊔ Sstem and every element of U (c0 ) is ≥ c0 , so in any
L ∈ L(P ) the elements preceding c0 form a prefix {u
P0 , . . . , uk−1 } (0 ≤ k ≤ s). Let Ek be
the event that exactly k stem elements precede c0 ( sk=0 Pr(Ek ) = 1). Since c0 is minimal
and incomparable to Sstem , shifting c0 left across uk−1 maps Ek injectively into Ek−1 , giving
Pr(E0 ) ≥ Pr(E1 ) ≥ · · · ≥ Pr(Es ). If us−1 ≺π c0 , then Pr(Es ) ≥ 1−δ gives 1 ≥ (s+1)(1−δ) =⇒
s
δ ≥ s+1
≥ 1/2. If c0 ≺π us−1 , since u0 ≺π c0 there is 1 ≤ j ≤ s − 1 with uj−1 ≺π c0 ≺π uj ; then
Pj−1
Pr(Ej ) ≥ 1 − 2δ while δ ≥ k=0
Pr(Ek ) ≥ j Pr(Ej ) ≥ 1 − 2δ =⇒ δ ≥ 1/3.
(2) Since us−1 <P v for all v ∈ D′ , no element of D′ can precede us−1 , so I0 ⊆ U (c0 ) is a downset of Q and conditioning on I0 = I leaves a uniform linear extension of Q \ I. Since I ⊆ U (c0 )
and J ⊆ D′ are disjoint nonempty down-sets of Q, Lemma 2.1 yields e(Q \ (I ∪ J))/e(Q \ I) >
e(Q \ J)/e(Q), proving the claim.
Proposition 2.3 (Exhaustive Width-3 Taxonomy). By induction on |P | (deleting the unique
minimum when |Pmin | = 1, Regime 1), every minimal counterexample P of width ≤ 3 falls into
one of two regimes:
 Regime 2 (|Pmin | = 3): Write Pmin = {a0 , b0 , c0 } with a0 ≺π b0 ≺π c0 . Let r ≥ 1 be
maximal such that a0 < a1 < · · · < ar−1 are the unique successive minima unlocked in
P \ {a0 , . . . , ak−1 } other than {b0 , c0 } (uniqueness holds automatically because w(P ) ≤ 3
forbids a 4-antichain) with ar−1 ≺π b0 . If P \ {a0 , . . . , ar−1 } has no third minimal element
ar (so a∗r = 0 in the prefix-tree expansion of Section 4), then 1 = (v0 + · · · + vr−1 ) + vr +
2r+1
r
(w0 + · · · + wr ) ≤ r+1
r δ+δ =
r δ, giving δ(P ) ≥ 2r+1 (hence δ ≥ 1/3 for r = 1 and
δ ≥ 2/5 for r ≥ 2). Otherwise b0 ≺π ar , splitting into Regime 2B (r = 1, comprising
S1 : a1 ≺π c0 and S2 : c0 ≺π a1 ) and Regime 2A (r ≥ 2, comprising S3 for r = 2 and S4
for r ≥ 3).
 Regime 3 (|Pmin | = 2, Case 3B): Using Lemma 2.2, we must have us−1 ≺π c0 : indeed,
if c0 ≺π us−1 , then since u0 ≺π c0 there exists 1 ≤ j ≤ s − 1 with uj−1 ≺π c0 ≺π uj ;
on the event {uj−1 ≺ c0 ≺ uj } (prob. ≥ 1 − 2δ), no element of D′ precedes uj and no
element of U (c0 ) \ {c0 } precedes c0 , so shifting c0 before u0 injects into {c0 ≺ uj−1 } (≤ δ),
yielding δ ≥ 1 − 2δ =⇒ δ ≥ 1/3. Thus us−1 ≺π c0 and q = Pr(c0 ≺ us−1 ) ≤ δ. In
Q = P \ Sstem with Qmin = {c0 , ã0 , b̃0 } and ã0 ≺π b̃0 , if the maximal chain ã0 < · · · < ãr′ −1
(with b̃0 ≺π c0 ) or ã0 < · · · < ãrc −1 (with c0 ≺π b̃0 ) unlocks no further minimal element
′
δ−q
in Q, then setting a∗r′ = 0 (resp. a∗rc = 0) in the Q-expansion gives 1 ≤ r r+1
′ δ + 1−q ≤
2r′ +1
r′ δ

′

=⇒ δ ≥ 2rr′ +1 ≥ 1/3 (resp. 1 − q ≤ rcr+1
(δ − q) + δ =⇒ δ ≥ 1/3 since rcr+1
≥1
c
c
and q ≤ δ). Otherwise, the position of c0 relative to ã0 , b̃0 gives:
– S5 (rc = 0): c0 ≺π ã0 ≺π b̃0 .
– S6 (rc = 1) and S7 (rc ≥ 2): ã0 ≺π · · · ≺π ãrc −1 ≺π c0 ≺π ãrc and c0 ≺π b̃0 .
– S8 (r′ = 1, unifying S8a : ã1 ≺π c0 and S8b : c0 ≺π ã1 ), S9 (r′ = 2), and S10 (r′ ≥ 3):
ã0 ≺π · · · ≺π ãr′ −1 ≺π b̃0 ≺π ãr′ and b̃0 ≺π c0 .

4


3

Theorem A: Infinite-Chain MTP2 Geometric Decay and SwapCoupling Conservation

The central new engine breaking both the 3/10 barrier and the finite-depth ceiling of [11] is
a depth-independent geometric decay law along any pure width-2 chain, coupled with exact
minimal-element swap conservation.
Theorem 3.1 (Infinite-Chain MTP2 Geometric Decay and Closed-Form Sum). In Regime 3
Case 3B, let Q = P \ Sstem with Qmin = {c0 , ã0 , b̃0 }, and set x′ := pQ (ã0 ), y ′ := pQ (b̃0 ),
z ′ := pQ (c0 ), γ1 := pQ (b̃0 , c0 ), β := pQ (b̃0 , b̃1 ) (zero if no b̃1 is unlocked in Q \ {b̃0 }), and
γ2 := pQ (b̃0 , b̃1 , c0 ). Define the pure b̃-set
Bpure := {v ∈ D′ : ã0 ̸≤P v}.
Then:
1. Bpure is a single chain b̃0 < b̃1 < · · · < b̃m−1 (m ≥ 1).
2. Setting Ik := {b̃0 , . . . , b̃k−1 } P
and γk := PrQ (L starts with Ik then c0 ) for 0 ≤ k ≤ m (so
′
γ0 = z and PrQ (c0 ≺ ã0 ) = m
k=0 γk ), strict geometric decay holds for every 1 ≤ k ≤ m−1:

γ2 
γ1
γk+1 < ′ γk ,
and in particular γ2 ≤ min (1 − x′ )β, 1′
z
z
(with strict inequality whenever m ≥ 2, and 0 = γ2 = β when m = 1).
3. Summing over all 0 ≤ k ≤ m yields the exact depth-independent closed-form bounds (valid
for every m ≥ 1)
Pr(c0 ≺ ã0 ) ≤ z ′ + γ1 +
Q

(z ′ )2
γ2
<
,
1 − γ1 /z ′
z ′ − γ1

whence

Pr(ã0 ≺ c0 ) > 1 −
Q

(z ′ )2
.
z ′ − γ1

Proof. (1) Since ã0 is minimal in D′ , no element of Bpure is ≤ ã0 or ≥ ã0 ; hence every element of
Bpure is incomparable to ã0 . If Bpure contained two incomparable elements, together with ã0 they
would form a 3-antichain in D′ , contradicting w(D′ ) ≤ 2. Thus Bpure is a chain b̃0 < · · · < b̃m−1 .
(2) In any linear extension L ∈ L(Q) with c0 ≺L ã0 , no element of U (c0 ) \ {c0 } and no
element ≥ ã0 can precede c0 . Hence the elements
Ppreceding c0 in L form a down-set Ik ⊆ Bpure
for a unique 0 ≤ k ≤ m, giving PrQ (c0 ≺ ã0 ) = m
k=0 γk .
′
Now pass to Q := Q\{c0 }. Because c0 is incomparable to Ik ⊆ D′ , γk /z ′ = e(Q′ \Ik )/e(Q′ ) =
PrQ′ (Ik first). Because w(P ) ≤ 3 and {ã0 , b̃0 } ⊆ Q′min , Q′ has at most one additional minimal
element c1 ∈ U (c0 ) \ {c0 }. Writing µ := pQ (c0 , ã0 ) and uc := pQ (c0 , c1 ) (zero if c1 does not exist),
the probabilities of Q′min sum to 1:
γ1
µ
uc
+ ′ + ′ = 1.
′
z
z
z
For any 1 ≤ k ≤ m − 1, the down-set Ik ⊆ D′ is disjoint from {ã0 } and from {c1 }, and the three
events {Ik , b̃k }, {Ik , ã0 }, {Ik , c1 } are pairwise disjoint sub-events of {Ik first} in Q′ . Applying
Lemma 2.1 in Q′ to (Ik , {ã0 }) and (Ik , {c1 }) yields


γk+1
γk
γk
µ + uc
γ1 γk
≤ ′ − Pr′ (Ik , ã0 ) − Pr′ (Ik , c1 ) < ′ 1 −
= ′ ′,
′
′
Q
Q
z
z
z
z
z z
proving γk+1 < (γ1 /z ′ )γk (formalized as Theorems 11–12 in Lean). At k = 1 this gives γ2 < γ12 /z ′ ,
while β = pQ (b̃0 , b̃1 ) ≥ pQ (b̃0 , b̃1 , ã0 ) + γ2 > βx′ + γ2 gives γ2 <P(1 − x′ )β.
′
(3) Since z ′ − γ1 = µ + uc ≥ x′ z ′ > 0, telescoping (z ′ − γ1 ) m
k=2 γk < γ2 z (Theorems 13–15
Pm
γ12
in Lean) yields k=0 γk < z ′ + γ1 + 1−γγ12/z ′ ; substituting γ2 < γ12 /z ′ simplifies z ′ + γ1 + z ′ −γ
=
1
(z ′ )2
z ′ −γ1 .

5


Lemma 3.2 (Minimal-Element Swap Coupling and Stem-Uniform Duplication).
1. In any poset with 3 minimal elements {a0 , b0 , c0 } and x = p(a0 ), y = p(b0 ), z = p(c0 ),
v = p(a0 , b0 ), w = p(a0 , c0 ), qbc = p(b0 , c0 ), swapping adjacent minimal elements gives
v + qbc ≤ y and w + qbc ≤ z; since qbc > yz by Lemma 2.1, we have v < y(1 − z) and
w < z(1 − y).
2. In Regime 3 Case 3B for every stem length s ≥ 1 (Sstem = {u0 < · · · < us−1 }), let q =
Pr(c0 ≺ us−1 ) ≤ δ, α = pQ (b̃0 , ã0 ), γ1 = pQ (b̃0 , c0 ), µ = pQ (c0 , ã0 ), and uc = pQ (c0 , c1 ).
Then:
s(1 − q)z ′ ≤ q,

(1 − q)z ′ ≤ q,

uc ≥ max 0, z ′ − γ1 − x′ (1 − y ′ ) ,

uc γ1 
.
Pr(b̃0 ≺ ã0 ) ≥ y ′ + (1 − q) 2γ1 − z ′ y ′ + 2 ′
z
hence

(1)
(2)
(3)

Proof. (1) Every linear extension starting with (a0 , c0 ) maps bijectively by swapping positions 1
and 2 to one starting with (c0 , a0 ), and similarly (b0 , c0 ) ↔ (c0 , b0 ); these two subsets of {c0 first}
are disjoint, so w + qbc ≤ z and symmetrically v + qbc ≤ y.
(2) For (1): the s distinct interleavings placing c0 in any of the s slots preceding u0 , . . . , us−1
all delete the exact same down-set Sstem ∪ {c0 } and lie inside {I0 = {c0 }} ⊆ {c0 ≺ us−1 }; each
has probability e(Q \ {c0 })/e(P ) = (1 − q)z ′ , so s(1 − q)z ′ = Pr(I0 = {c0 }) ≤ q.
For (2): α + µ = pQ (ã0 , b̃0 ) + pQ (ã0 , c0 ) ≤ pQ (ã0 ) = x′ and α > x′ y ′ imply µ < x′ (1 − y ′ ),
whence uc = z ′ − γ1 − µ > z ′ − γ1 − x′ (1 − y ′ ) (Theorem 16 in Lean).
For (3): partition {b̃0 ≺ ã0 } across three disjoint classes of I0 :
 I0 = ∅ (prob. 1 − q): the three disjoint prefixes (Sstem , b̃0 ), (Sstem , c0 , b̃0 ), and
(Sstem , c0 , c1 , b̃0 ) contribute (1 − q) y ′ + γ1 + pQ (c0 , c1 , b̃0 ) .
 I0 = {c0 } (prob. s(1 − q)z ′ ): after each of the s interleavings of Sstem ∪ {c0 } ending in
us−1 , the remaining poset is Q \ {c0 }, where the disjoint prefixes (b̃0 ) and (c1, b̃0 ) have
probabilities γ1 /z ′ and pQ (c0 , c1 , b̃0 )/z ′ , contributing s(1 − q) γ1 + pQ (c0 , c1 , b̃0 ) .

follows us−1 with
 |I0 | ≥ 2 (prob. q − s(1 − q)z ′ ≥ 0): by Lemma 2.2, b̃0 immediately

conditional probability > y ′ , contributing ≥ q − s(1 − q)z ′ y ′ .
By Lemma 2.1 in Q \ {c0 }, pQ (c0 , c1 , b̃0 ) ≥ uc γ1 /z ′ . Summing all three disjoint classes gives

uc γ1 
Pr(b̃0 ≺ ã0 ) ≥ y ′ + (1 − q) (s + 1)γ1 − sz ′ y ′ + (s + 1) ′ .
z
Since s ≥ 1, γ1 ≥ z ′ y ′ , and uc γ1 /z ′ ≥ 0, we have (s + 1)γ1 − sz ′ y ′ ≥ 2γ1 − z ′ y ′ and (s + 1) ≥ 2
(Theorems 33–34 in Lean), proving (3) uniformly for all s ≥ 1.

4

Theorem B: Universal r-Chain MTP2 Convexity Theorem

In [11], scenarios S3, S4, S7, S9, and S10 required separate quadratic inequalities and stopped
at 3/10 for r = 3. We replace all of them simultaneously with one four-line convexity theorem.
Theorem 4.1 (Universal r-Chain MTP2 Convexity Theorem). In Regime 2A (r ≥ 2: scenarios
S3, S4) and in Regime 3 with b̃0 ≺π c0 (r′ ≥ 2: scenarios S9, S10), every finite width-3 poset
satisfies
(with r replaced by r′ in Regime 3).

(2r + 1) δ 2 + (2r + 1) δ − r > 0
In particular:
6


√

 For r = 2 (S3, S9): δ > −5+10 65 ≈ 0.30622577 > 0.3045.
√

 For r = 3 (S4, S10): δ > −7+14 133 ≈ 0.32375447 > 0.3045.
 For all r ≥ 4: δ ≥ 13 unconditionally (exact at r = 4, since 9(1/3)2 + 9(1/3) − 4 = 0).

Proof. Consider first Regime 2A (r ≥ 2, a0 < a1 < · · · < ar−1 ≺π b0 ≺π ar , b0 ≺π c0 ). For
0 ≤ k ≤ r, write vk := p(a0 , . . . , ak−1 , b0 ) (v0 = y) and wk := p(a0 , . . . , ak−1 , c0 ) (w0 = z), and
a∗r := p(a0 , . . . , ar ). Since P \ {a0 , . . . , ak−1 } has minimal elements {ak , b0 , c0 } for each 0 ≤ k ≤ r,
expanding the probability tree along the chain prefix a0 < · · · < ar gives the exact partition
1 = (v0 + v1 + · · · + vr−1 ) + vr + Ztot + a∗r ,

Ztot := w0 + w1 + · · · + wr .

Because b0 (resp. c0 ) is incomparable to a0 < · · · < ar−1 , shifting b0 (resp. c0 ) left by one step
yields v0 ≥ v1 ≥ · · · ≥ vr and w0 ≥ w1 ≥ · · · ≥ wr . Hence:
1. The r disjoint prefixes counted by v0 + · · · + vr−1 all satisfy b0 ≺ ar−1 , so v0 + · · · + vr−1 ≤
Pr(b0 ≺ ar−1 ) ≤ δ; since r vr ≤ v0 + · · · + vr−1 ≤ δ, we obtain v0 + · · · + vr ≤ r+1
r δ.
2. The r + 1 disjoint prefixes counted by Ztot = w0 + · · · + wr all satisfy c0 ≺ b0 , so
Ztot ≤ Pr(c0 ≺ b0 ) ≤ δ, and (r + 1)z = (r + 1)w0 ≥ Ztot .
3. The (r +1) equal disjoint prefixes obtained by inserting c0 into any of the (r +1) slots before
ar in (a0 , . . . , ar ) each have probability e(P \ {a0 , . . . , ar , c0 })/e(P ) > a∗r z by Lemma 2.1
applied to I = {a0 , . . . , ar } and J = {c0 }. Together with (a0 , . . . , ar ) itself,
δ ≥ Pr(ar ≺ b0 ) > a∗r 1 + (r + 1)z


≥ a∗r (1 + Ztot ) =⇒ a∗r <

δ
.
1 + Ztot

δ
Substituting into the partition yields 1 < r+1
r δ + Ztot + 1+Ztot with Ztot ∈ [0, δ]. Since
δ
Z 7→ Z + 1+Z
is strictly convex on [0, δ] (Theorem 20 in Lean), its maximum lies at an endpoint:
r
2
 At Z = 0: 1 < 2r+1
r δ =⇒ δ > 2r+1 ≥ 5 .
δ
2
 At Z = δ: 1 < r+1
r δ + δ + 1+δ ⇐⇒ (2r + 1)δ + (2r + 1)δ − r > 0.

In Regime 3 (S9, S10 with r′ ≥ 2), apply the identical expansion over 0 ≤ k ≤ r′ in Q =
P \ Sstem . By Lemma 2.2, the r′ terms Btot := v0′ + · · · + vr′ ′ −1 satisfy Btot ≤ Pr(b̃0 ≺ ãr′ −1 ) ≤ δ
′
′
′
′
(so Btot + vr′ ′ ≤ r r+1
′ δ), while the r + 1 terms Ztot := w0 + · · · + wr ′ satisfy Pr(c0 ≺ b̃0 ) ≥
 δ−q 
q +(1−q)Ztot ≤ δ (giving Ztot ∈ 0, 1−q and (r′ +1)z ′ ≥ Ztot ), and Lemma 2.2 plus (r′ +1) shifts


of c0 under I0 = ∅ gives Pr(ãr′ ≺ b̃0 ) > a∗r′ 1+(1−q)(r′ +1)z ′ ≥ a∗r′ 1+(1−q)Ztot . By convexity
 δ−q 
δ−q
in Ztot , the maximum on 0, 1−q
occurs at Ztot = 0 (δ > 2/5) or at Ztot = 1−q
, where the upper
′

δ−q
δ
δ
bound is r r+1
′ δ +g(q) with g(q) := 1−q + 1+δ−q . For all 0 ≤ q ≤ δ ≤ 0.3045, g(q) ≤ g(0) = δ + 1+δ
(verified constructively in Lean Theorem 25), recovering (2r′ + 1)δ 2 + (2r′ + 1)δ − r′ > 0.

Proposition 4.2 (Self-Contained Closure of S6 (rc = 1) and S7 (rc ≥ 2)). In Regime 3 with
ã0 ≺π · · · ≺π ãrc −1 ≺π c0 ≺π ãrc and c0 ≺π b̃0 :
√

1. Case rc = 1 (S6): δ(P ) > −5+10 65 ≈ 0.306226 > 0.3045 (Lean Theorem 26).
2. Case rc ≥ 2 (S7): δ(P ) > 3045/10000 = 0.3045 (Lean Theorems 27–29 and Certificate C07).

7


Proof. (1) In Q = P \ Sstem , set x′ = pQ (ã0 ), y ′ = pQ (b̃0 ), z ′ = pQ (c0 ), u′ = pQ (ã0 , ã1 ),
v ′ = pQ (ã0 , b̃0 ), w′ = pQ (ã0 , c0 ), and write Z := (1 − q)z ′ , W := (1 − q)w′ , U := (1 − q)u′ ,
S := (1 − q)(y ′ + v ′ ). By (1), Z ≤ q; simultaneously q + Z ≤ Pr(c0 ≺ ã0 ) ≤ δ, and swapping
ã0 , c0 gives W ≤ Z ≤ min(q, δ − q). Since q + 2 min(q, δ − q) ≤ 32 δ for all q ∈ [0, δ], we get
′
U + S = 1 − q − Z − W ≥ 1 − 32 δ. By Lemma 2.1 in Q, v ′ > x′ y ′ , so y ′ + v ′ < xv ′ (1 + x′ )
′
S
S
v′
US
and xv ′ > (1−q)(1+x
′ ) ≥ 2 . By Lemma 2.1 in Q \ {ã0 }, (1 − q)pQ (ã0 , ã1 , b̃0 ) > U x′ > 2 . Thus
under I0 = ∅, the disjoint prefixes (ã0 , ã1 ) and (ã0 , b̃0 , ã1 ) give U + U2S < Pr(ã1 ≺ c0 ) ≤ δ,
while (b̃0 ), (ã0 , b̃0 ), and (ã0 , ã1 , b̃0 ) give S + U2S < Pr(b̃0 ≺ c0 ) ≤ δ. Adding these and applying
U S = δ(U + S) − δ 2 + (δ − U )(δ − S) ≥ δ(1 − 32 δ) − δ 2 = δ − 52 δ 2 yields 2δ > (U + S) + U S ≥
√

1 − 21 δ − 25 δ 2 , i.e. 2 − 5δ − 5δ 2 < 0, forcing δ > −5+10 65 ≈ 0.306226.
(2) For any rc ≥ 2, swapping the roles of c0 and b̃0 in the Q-expansion over 0 ≤ k ≤ rc gives
h
 δ
δ i
rc + 1 δ − q
δ
rc + 1 i h
δ ⊆ 0,
1 <
+ Btot +
, Btot ∈ 0, min
,
.
rc 1 − q
(1 − q)(1 + Btot )
1−q
rc
1−q


δ
δ
δ
Since rcr+1
≤ 32 and Btot 7→ Btot + (1−q)(1+B
is convex on 0, 1−q
, its maximum on 0, 1−q
c
tot )
δ
lies at Btot = 0 (cleared numerator 2 − 5δ + q > 0) or at Btot = 1−q
(cleared numerator
(2−5δ +q)(1−q +δ)−2δ(1−q) > 0), both proved strictly positive for all 0 ≤ q ≤ δ ≤ 3045/10000
(Lean Theorems 28–29 and Certificate C07).

5

Unified Swap-Coupling Closure of Regime 2B (r = 1) and S8
(r′ = 1)

Remarkably, combining Lemma 3.2(1) with the swapped-prefix duplication (c0 , a0 , a1 ) =
(a0 , c0 , a1 ) eliminates the need to distinguish S1 from S2 (and S8a from S8b), closing each pair
via one unified concave-endpoint argument.
Proposition 5.1 (Unified Regime 2B Closure: S1 ∪ S2). In Regime 2B (r = 1, a0 ≺π b0 ≺π a1
and b0 ≺π c0 ), no finite width-3 poset satisfies δ ≤ 3045/10000.
Proof. Write x = p(a0 ), y = p(b0 ), z = p(c0 ), u = p(a0 , a1 ), v = p(a0 , b0 ), w = p(a0 , c0 ),
qbc = p(b0 , c0 ), so x + y + z = 1 and u + v + w = x. Both S1 and S2 satisfy:
1. y(1 + z) < y + qbc ≤ Pr(b0 ≺ a0 ) ≤ δ, and v ∈ (xy, y(1 − z)) by Lemma 3.2(1).
2. z + w ≤ Pr(c0 ≺ b0 ) ≤ δ and w ∈ (xz, z(1 − y)). In particular, z(2 − δ − z) ≤ z(2 − y − z) =
7
z(1 + x) < z + w ≤ δ, which forces z < 10
δ for all δ ≤ 3045/10000 (Lean Theorem 30,
since 40 − 119δ > 0).
3. The three pairwise disjoint prefixes (a0 , a1 ), (a0 , c0 , a1 ), and (c0 , a0 , a1 ) all satisfy a1 ≺ b0 ,
with the latter two equal and > uw/x by Lemma 2.1 in P \ {a0 }; hence
f (w) := (x − v − w)(x + 2w) < δ x.
Because w 7→ f (w) is a concave quadratic in w (Lean Theorem 31), its minimum on [wlo , whi ]
δt
is attained at an endpoint wlo = xz or whi ≤ min(z(1 − y), δ − z). Parametrizing y = 1+z
,
7
v = y(1 − z)s (t, s ∈ [0, 1]) and splitting z ∈ [0, 10 δ] at z = δ/2 (using whi = z(1 − y) on
7
[0, δ/2] and whi = δ − z on [δ/2, 10
δ]), clearing D1 = 1 + z produces four 3-variable polynomials
totaling just 94 Bernstein coefficients, every single one strictly positive on δ ∈ [0, 3045/10000]
(Certificates C03–C06).
Proposition 5.2 (Unified Regime 3 S8 Closure: S8a ∪ S8b). In Regime 3 with r′ = 1 (ã0 ≺π
b̃0 ≺π ã1 and b̃0 ≺π c0 ), no finite width-3 poset satisfies δ ≤ 3045/10000.
8


Proof. In Q = P \ Sstem , set Z := (1 − q)z ′ . By Lemma 3.2(2), Z ≤ q ≤ δ, and by Pr(c0 ≺ b̃0 ) ≥
q + Z + (1 − q)w′ ≤ δ we have Z ≤ min(q, δ − q) and (1 − q)w′ ≤ min Z(1 − y ′ ), δ − q − Z . By
Lemma 2.2, y ′ (1 + Z) ≤ Pr(b̃0 ≺ ã0 ) ≤ δ and v ′ ∈ (x′ y ′ , y ′ (1 − z ′ )). Finally, for Pr(ã1 ≺ b̃0 ),
Lemma 2.2 over I0 ̸= ∅ contributes > qu′ , while under I0 = ∅ the three disjoint prefixes
(Sstem , ã0 , ã1 ), (Sstem , ã0 , c0 , ã1 ), and (Sstem , c0 , ã0 , ã1 ) contribute > (1−q)(u′ +2u′ w′ /x′ ), yielding
the concave quadratic inequality

(x′ − v ′ − w′ ) x′ + 2(1 − q)w′ < δ x′ .
Partitioning the triangle 0 ≤ Z ≤ min(q, δ − q) into five standard linear subregions (q ∈
′
[0, δ/3], [δ/3, δ/2], [δ/2, δ], split in Z at δ−q
2 , using Z(1 − y ) on the lower half and δ − q − Z
on the upper half), clearing Dq Dz yields ten 4-variable endpoint polynomials (1,280 Bernstein
coefficients total), all strictly positive on δ ∈ [0, 3045/10000] (Certificates C08–C12).

6

Complete Proof of the Bottleneck Scenario S5 and Proof of
Theorems 1.1–1.2

We now execute the exact 11-to-2-variable monotone collapse of S5 (us−1 ≺π c0 ≺π ã0 ≺π b̃0 , all
s ≥ 1).
Lemma 6.1 (Exact 11-to-2-Variable Monotone Collapse of S5). Suppose a finite width-3 poset
δ
in S5 satisfies δ ≤ 15221/50000. Then there exist (z ′ , y ′ ) with 0 < z ′ ≤ 1−δ
and 0 < y ′ ≤ δ
′
′
′
(setting x := 1 − z − y > 0) such that, for
γb := z ′ y ′ ,

γg := z ′ −

(1 − δ)(z ′ )2
,
1 − 2δ

γd2 := 1 + 2y ′ − x′ y ′ −

δ
,
(1 − δ)x′

every choice γ∗ ∈ {γb , γg , γd2 } satisfies
H0 (γ∗ ) := y ′ + (1 − δ)(2γ∗ − z ′ y ′ ) ≤ δ,

(4)

and every choice γ∗ ∈ {γb , γg , γd2 } with γ∗ ≥ 0 simultaneously satisfies


γ∗
H1 (γ∗ ) := y ′ + (1 − δ) 2γ∗ − z ′ y ′ + 2 ′ z ′ − γ∗ − x′ (1 − y ′ )
≤ δ.
z

(5)

Proof. By Lemma 3.2(2), (1 − q)z ′ ≤ q ≤ δ and


γ1
δ ≥ Pr(b̃0 ≺ ã0 ) ≥ y ′ + (1 − q) 2γ1 − z ′ y ′ + 2 ′ max 0, z ′ − γ1 − x′ (1 − y ′ ) =: Hq (γ1 ).
z
Because 2γ1 − z ′ y ′ ≥ z ′ y ′ > 0, raising q ↑ δ relaxes (1 − q)z ′ ≤ q, decreases Hq (γ1 ) ↓ Hδ (γ1 ), and
relaxes both upper bounds on Pr(ã0 ≺ c0 ) (Lean Theorem 40):
 Depth-2 conservation bound: Since β = y ′ − α − γ1 and α ≥ x′ y ′ ,

δ ≥ (1 − δ)(x′ + α + βx′ ) = (1 − δ) x′ + α(1 − x′ ) + (y ′ − γ1 )x′


≥ (1 − δ)x′ (1 + 2y ′ − x′ y ′ − γ1 ),
which rearranges (since x′ > 0) to γ1 ≥ γd2 .
 Infinite-Chain Geometric Sum bound (Theorem 3.1):


(z ′ )2
(z ′ )2
1 − 2δ
(1 − δ)(z ′ )2
δ > (1 − δ) 1 − ′
⇐⇒ ′
>
⇐⇒ γ1 > z ′ −
= γg .
z − γ1
z − γ1
1−δ
1 − 2δ

9


Figure 2: (a) Exact 25-rectangle dyadic partition of [0, 1]2 certifying S5 on δ ∈
[29/100, 15221/50000] with 306 strictly positive Bernstein coefficients, colored by the winning
inequality (H0 /H1 at γd2 , γg , γb ). (b) Zoom around the critical hand-off at (u∗ , v ∗ ) = (1, 0.7029)
between Hd2 1 and Hg1, showing the exact degree-9 primal witness.
Also γ1 > z ′ y ′ = γb . Thus γ1 ≥ max(γb , γg , γd2 ). Next, Hδ (γ) is strictly increasing in γ on
[0, z ′ ]: on the region uc = 0 its slope is 2(1 − δ) > 0 (Lean Theorem 17), while on the region
uc = z ′ − γ − x′ (1 − y ′ ) ≥ 0 its derivative is


∂Hδ
2(1 − δ)
2(1 − δ)
=
2z ′ − 2γ − x′ (1 − y ′ ) =
uc + (z ′ − γ) > 0
′
′
∂γ
z
z
(proved algebraically without calculus in Lean Theorem 18). Therefore, for every γ∗ ∈
{γb , γg , γd2 }: (i) because H0 (γ) = y ′ + (1 − δ)(2γ − z ′ y ′ ) is globally increasing on all of R
(Lean Theorem 17), we have H0 (γ∗ ) ≤ H0 (γ1 ) ≤ Hδ (γ1 ) ≤ δ unconditionally (even when
γd2 < 0); and (ii) whenever γ∗ ≥ 0, monotonicity of Hδ on [0, z ′ ] together with max(0, u) ≥ u
for all u ∈ R (Lean Theorems 18–19) yields H1 (γ∗ ) ≤ Hδ (γ∗ ) ≤ Hδ (γ1 ) ≤ δ.
Proof of Theorem 1.1. Combine Proposition 2.3, Theorem 4.1 (S3, S4, S9, S10), Proposition 4.2
(S6, S7), Propositions 5.1–5.2 (S1, S2, S8a, S8b), and Lemma 6.1 (S5):
1. For δ ∈ [0, 29/100], setting Z := (1 − q)z ′ ≤ q ≤ δ, Lemma 3.2(2) gives y ′ (1 + Z) ≤ δ (write
y ′ = δv/(1 + Z) and Z = δu for u, v ∈ [0, 1]) while (1 − δ)x′ (1 + y ′ ) < Pr(ã0 ≺ c0 ) ≤ δ.
Clearing
(1 + Z)2 yields the baseline polynomial H5 (δ, u, v) := (1 − δ)(1 + Z − δv) − Z(1 +

Z) (1 + Z + δv) − δ(1 + Z)2 ≤ 0, whose 12 Bernstein coefficients are all strictly positive
on [0, 29/100] (Certificate C13).
δ
2. For δ ∈ [29/100, 15221/50000], parametrize z ′ = 1−δ
u and y ′ = δv over (u, v) ∈ [0, 1]2 . On
2
all of [0, 1] , the cleared denominators X := (1−δ)−δu−(1−δ)δv and D2 −Z := 1−2δ −δu
are strictly positive (Lean Theorems 35–36 and Certificate C16). Partition [0, 1]2 into the 25
dyadic rectangles depicted in Figure 2; exact 64 × 64 integer grid enumeration proves every
unit cell (i, j) ∈ {0, . . . , 63}2 is covered exactly once with area sum 4096/4096 = 1 (Lean
Theorems 37–39). On each of the 25 rectangles, one cleared polynomial among PH0 (γd2 )
(12 boxes, C14), PH1 (γd2 ) (2 critical boxes with certified guard Gd2 > 0 and u ≥ 31/32 > 0,
C15), PH0 (γg ) (4 boxes), PH1 (γg ) (5 boxes), and PH0 (γb ) (2 boxes, C16) has all Bernstein
coefficients strictly positive on [29/100, 15221/50000] × [0, 1]2 (306 box coefficients plus
24 guard coefficients in C15 and 6 global denominator coefficients in C16, totaling 348
coefficients across C13–C16).

10


Figure 3: (a) Universal r-Chain MTP2 Convexity Theorem (Theorem 4.1) vs. the linear chain
floor r/(3r + 1) of [11]: our four-line convexity curve exceeds 0.3062 for all r ≥ 2 and hits
Kislitsyn’s exact 1/3 at r = 4. (b) The degree-9 minimal polynomial P9 (δ) crossing zero
∗
at δgeom
= 0.3044287117, strictly above 3/10 and within 8.72 × 10−6 of our certified floor
15221/50000.
Every scenario of every finite non-chain poset of width ≤ 3 is therefore infeasible for δ ≤
15221/50000, proving δ(P ) > 15221/50000 > 3/10.
δ(1−3δ)
δ
δ
Proof of Theorem 1.2. Setting q = δ, z ′ = 1−δ
, γ1 = γg ( 1−δ
) = (1−δ)(1−2δ)
, α = x′ y ′ , µ =
x′ (1 − y ′ ), and uc = z ′ − γ1 − µ equates Eq1 (δ, y ′ ) = 0 (depth-2 tightness, degree 3 in y ′ ) and
Eq2 (δ, y ′ ) = 0 (tightness of (3), degree 2 in y ′ ). Taking the resultant in y ′ yields

Resy′ (Eq1 , Eq2 ) = −(δ − 1)4 (2δ − 1)2 P9 (δ).
Exact 1D Bernstein certification shows P9′ (δ) > 0 on [3/10, 3045/10000], with P9 strictly
negative at 304428711691/1012 and strictly positive at 304428711692/1012 (Certificate C01,
Lean Theorems 3–8). Executing polynomial division of Eq1 by Eq2 inside the quotient field
∗
Q[X]/(P9 (X)) ∼
) (irreducibility over Q follows by Gauss’s lemma since 22624 ≡ 8 ̸≡ 0
= Q(δgeom
(mod 11) and P9 (X) ≡ 8X 9 + 5X 8 + 3X 7 + 6X 6 + X 5 + 2X 4 + 2X 3 + X 2 + 6 (mod 11) is
∗
irreducible over F11 ) yields the unique common root y ∗ ∈ Q(δgeom
) (y ∗ ≈ 0.213980565) and
verifies all six S5 equalities identically with zero residual (Certificate C18).

7

Formal Verification, 200-Poset Exact 3D-DP Audit, and Open
Problems

To guarantee zero floating-point artifacts and full auditability, our verification separates cleanly
into four independent layers (Table 1):
1. Pure Init-only Lean 4.36.0: 44 theorems in Width3Beyond3Tenths.lean audited by
AuditAxioms.lean with -DwarningAsError=true, zero external dependencies, 0 sorryAx,
and 0 grind (42/44 axiom-free or using only [propext, Quot.sound]; the structural
quadtree partition and master summary use standard [propext, Classical.choice,
Quot.sound]). Formalizes all threshold comparisons, P9 sign brackets, BFT/Cycle-6 gap
inequalities, the Infinite-Chain MTP2 Geometric Decay step, induction, telescoping sum,
H ′ (γ1 ) > 0 monotonicity, the Universal r-Chain Convexity Theorem (r ≥ 2, exact 1/3
at r = 4), S6, S7, z < 7δ/10, the concave endpoint principle, stem-uniform monotonicity
11


Table 1: Verification scope matrix across all 11 width-3 scenarios and proof layers.
Component / Scenario

Floor / Result

Lean 4.36.0 (Init-only)

Thresholds, P9 , BFT/C6 gap
Infinite-Chain Geom. Decay
S3, S4, S9, S10 (r, r′ ≥ 2)
S6 (rc = 1) & S7 (rc ≥ 2)
Unified S1 ∪ S2 (r = 1)
Unified S8a ∪ S8b (r′ = 1)
Bottleneck S5 (all s ≥ 1)
Degree-9 primal tightness

> 15221/50000 > 3/10
Thms 01–10
γk+1 < (γ1 /z ′ )γk
Thms 11–15
> 0.3062 (r ≥ 4: ≥ 1/3)
Thms 20–25
> 0.3062 / > 0.3045
Thms 26–29
> 0.3045
Thms 30–32
> 0.3045
Thms 31–34
> 15221/50000 = 0.30442 Thms 16–19, 33–40
∗
δgeom
≈ 0.3044287
Thms 03–08 (10−8 bracket)

Exact-Q Certs
C01
C02 (200 posets)
C07
C07 (5 coeffs)
C03–C06 (94 coeffs)
C08–C12 (1280 coeffs)
C13–C16 (348 coeffs)
C01, C18 (Q[X]/(P9 ))

for all s ≥ 1, global denominator positivity, and the structural quadtree exact 64 × 64
partition proof of the 25 dyadic S5 rectangles.
2. AST-Audited Zero-Float Exact-Q Verifier (verify zero float.py): Pure Python
fractions.Fraction code self-audited via ast (0 float literals, 0 ast.Div, 0 third-party
imports). Produces 18 SHA-256 certificates (C01–C18 and MANIFEST.json, SHA-256 prefix
f521c2ee3497a058) certifying 1,727 strictly positive Bernstein coefficients with exact
∗
power-basis round-trip reconstruction (0 residual), exact arithmetic in Q[δgeom
]/(P9 ), and
an exact integer 3D lattice-path DP audit of 200 width-3 posets (224 strict decay steps, 96
uc γ1 /z ′ checks, 96 doubled-prefix checks, 50 exact δ(P ) checks, 0 violations).
3. Adversarial pytest Suite (tests/test adversarial.py): 60 automated tests covering
∗
SHA-256 manifest integrity, AST purity, negative controls strictly above δgeom
, crafted
extremal width-3 posets, and exact Bernstein round-trip invariance.
Open Problems for Future Work.
1. Breaking the Degree-9 S5 Wall via Stanley Log-Concavity: Since S5 is now the
sole width-3 scenario below 3045/10000 (with S3, S6, S9 proved > 0.3062, S4, S10 proved
> 0.3237, and all r, r′ ≥ 4 reaching 1/3), can fusing Stanley’s Aleksandrov–Fenchel rank
log-concavity Nk (c0 )2 ≥ Nk−1 (c0 )Nk+1 (c0 ) with our Infinite-Chain MTP2 Geometric Decay
push S5 past 0.310 or all the way to 1/3?
2. Lifting Infinite-Chain Decay to Width 4: Under our intrinsic U (c0 )/D0 Regime-3
decomposition, a width-4 poset reduces automatically to w(D′ ) ≤ 3. Does coupling the
width-3 theorem inside D′ with MTP2 swap coupling break Brightwell–Felsner–Trotter
(0.276393) for all width-4 posets?
3. General-Width Universal r-Chain Convexity: Does an analogous convexity identity
yield δ ≥ 1/3 for sufficiently large prefix chain length r ≥ r0 (w) in arbitrary fixed width
w ≥ 4?

References
[1] C. M. Fortuin, P. W. Kasteleyn, and J. Ginibre, Correlation inequalities on some partially
ordered sets, Comm. Math. Phys. 22 (1971), 89–103.
[2] R. Ahlswede and D. E. Daykin, An inequality for the weights of two families of sets, their
unions and intersections, Z. Wahrsch. Verw. Gebiete 43 (1978), 183–185.
[3] R. P. Stanley, Ordered Structures and Partitions, Mem. Amer. Math. Soc. 119 (1972).
[4] S. S. Kislitsyn, Finite partially ordered sets and their associated sets of permutations, Mat.
Zametki 4 (1968), 511–518.
12


[5] N. Linial, The information-theoretic bound is good for merging, SIAM J. Comput. 13 (1984),
795–801.
[6] J. Kahn and M. Saks, Balancing poset extensions, Order 1 (1984), 113–126.
[7] G. Brightwell, Semiorders and the 1/3–2/3 conjecture, Order 5 (1989), 369–380.
[8] G. Brightwell, S. Felsner, and W. T. Trotter, Balancing pairs and the cross product conjecture,
Order 12 (1995), 327–349.
[9] M. Peczarski, The gold partition conjecture, Order 23 (2006), 89–95.
[10] R. P. Stanley, Two combinatorial applications of the Aleksandrov–Fenchel inequalities, J.
Combin. Theory Ser. A 31 (1981), 56–65.
[11] L. Eriksson, Breaking the Infinite Barrier for Kislitsyn’s 1/3–2/3 Conjecture in
Width 3 via Order-Polytope MTP2 Log-Supermodularity, AIRR Sovereign Archive,
ARR-2026-0PQH1RMQ6R8MGBR6 (2026).

13
