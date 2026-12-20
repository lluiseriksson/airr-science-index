# An Improved Upper Bound of 13.0617 on the Stanley-Wilf Limit of 1324-Avoiding Permutations via Depth-Monotone External Barriers and Exact Rational Continuation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4M4VTQCF6S83VVCD/](https://airr.science/papers/ARR-2026-4M4VTQCF6S83VVCD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4M4VTQCF6S83VVCD/ARR-2026-4M4VTQCF6S83VVCD-v1.pdf](https://airr.science/papers/ARR-2026-4M4VTQCF6S83VVCD/ARR-2026-4M4VTQCF6S83VVCD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4M4VTQCF6S83VVCD` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** Permutation patterns, 1324-avoiding permutations, Stanley-Wilf limit, Shuffle automata, Catalytic equations, Bousquet-Melou-Jehanne method, Krawczyk interval certification, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264m4vtqcf6s83vvcd.v1](https://n2t.net/ark:/77985/a1arr20264m4vtqcf6s83vvcd.v1)

## How to Cite

> Lluis Eriksson (2026). An Improved Upper Bound of 13.0617 on the Stanley-Wilf Limit of 1324-Avoiding Permutations via Depth-Monotone External Barriers and Exact Rational Continuation. AIRR.SCIENCE, ARR-2026-4M4VTQCF6S83VVCD (v1). https://airr.science/papers/ARR-2026-4M4VTQCF6S83VVCD/

```bibtex
@article{arr_2026_4m4vtqcf6s83vvcd,
  author  = {Lluis Eriksson},
  title   = {{An Improved Upper Bound of 13.0617 on the Stanley-Wilf Limit of 1324-Avoiding Permutations via Depth-Monotone External Barriers and Exact Rational Continuation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4M4VTQCF6S83VVCD (v1)},
  url     = {https://airr.science/papers/ARR-2026-4M4VTQCF6S83VVCD/},
}
```

## Abstract

We establish the new unconditional upper bound gr(Av(1324)) <= 13,960,000/1,068,777 < 13.061659 on the Stanley-Wilf growth rate of 1324-avoiding permutations, improving upon Brignall's October 2026 record of 13.167248 (arXiv:2610.02535) by more than 0.1055, together with a companion bound gr(Av(1324)) <= 700,000/53,577 < 13.065308 whose combinatorial barrier theorems, transfer theorem, and full 7,106-state automaton Bellman certificate are kernel-verified in standalone Init-only Lean 4.36.0 (0 Mathlib, 0 sorryAx, 0 native_decide). Our improvement rests on four interlocking results: (1) the General (p,q)-External Barrier Theorem for all depths p,q >= 1 together with Internal-Run Depth Monotonicity in Av(213) and Av(132), refining the value-interleaving alphabet to six letters governed by a 9-state deficit automaton (6-state Myhill-Nerode minimal quotient); (2) a two-parameter domino weighting (x, s1) distinguishing singleton depth-1 internal runs at zero additional automaton states, whose arch-system decomposition undergoes an exact noncommutative concatenation collapse (S_{L0}-1)+M_2 = S_{F0}-1 into an explicit closed-form one-catalytic-variable polynomial equation P(z,v,T,D,U)=0 of degree (3,1,4,8,2) (linear in D); (3) a universal non-degenerate z=0 blow-up of the Bousquet-Melou-Jehanne system with exact Jacobian determinant det DG~(0; w~_0) = -x^8 != 0 for all x,s1 > 0, paired with exact rational linear-predictor Krawczyk interval continuation, the Identity Theorem, and Pringsheim's theorem to certify mu(3/4, 21/25) < 100,000/17,859 (66 boxes) and mu(149/200, 837/1000) < 40,000/7,173 (64 boxes) in pure rational arithmetic alongside zero-slack positive integer Bellman certificates for minimized k=3 (7,106 states, lambda=7/3) and k=4 (48,683 states, lambda=349/149) lookahead shuffle automata; and (4) an exact closed-form infinite-lookahead barrier theorem proving that the periodic domino pair ((b_1 bbar)^inf, (rbar r_1)^inf) (every barrier-valid shuffle of which reconstructs an explicit permutation in Av(1324) with a valid staircase-separated partition) has characteristic polynomial lambda^4(lambda^4 - 4W lambda^2 + 2W^2) (W = 1/(x s1)), universally enforcing s1 >= (2+sqrt(2))x/(1+x)^2 for every shuffle-automaton bound enforcing depth-external barriers over valid domino partitions (with numerical N=50 series floor approx 13.0532).

## Full Text

AIRR.SCIENCE · ARR-2026-4M4VTQCF6S83VVCD v1 [Mathematics] 13 Dec 2026

An Improved Upper Bound of 13.0617 on the
Stanley–Wilf Limit of 1324-Avoiding Permutations via
Depth-Monotone External Barriers and Exact Rational
Continuation
Lluís Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
We establish the new unconditional upper bound
gr(Av(1324)) ≤

13,960,000
< 13.061659
1,068,777

on the Stanley–Wilf growth rate of 1324-avoiding permutations, improving upon Brignall’s
October 2026 record of 13.167248 (arXiv:2610.02535) by more than 0.1055, together with
a companion bound gr(Av(1324)) ≤ 700,000/53,577 < 13.065308 whose combinatorial barrier
theorems, transfer theorem, and full 7,106-state automaton Bellman certificate are kernel-verified
in standalone Init-only Lean 4.36.0 (0 Mathlib, 0 sorryAx, 0 native_decide). Our improvement rests on four interlocking results: (1) the General (p, q)-External Barrier Theorem for all
depths p, q ≥ 1 together with Internal-Run Depth Monotonicity in Av(213) and Av(132), refining
the value-interleaving alphabet to six letters governed by a 9-state deficit automaton (with 6-state
Myhill–Nerode minimal quotient); (2) a two-parameter domino weighting (x, s1 ) distinguishing
singleton depth-1 internal runs at zero additional automaton states, whose arch-system decomposition undergoes an exact noncommutative concatenation collapse (SL0 − 1) + M2 = SF 0 − 1
into an explicit closed-form one-catalytic-variable polynomial equation P (z, v, T, D, U ) = 0
of degree (3, 1, 4, 8, 2) (linear in D); (3) a universal non-degenerate z = 0 blow-up of the
Bousquet-Mélou–Jehanne system with exact Jacobian determinant det DG̃(0; w̃0 ) = −x8 ̸= 0
for all x, s1 > 0, paired with exact rational linear-predictor Krawczyk interval continuation,
the Identity Theorem, and Pringsheim’s theorem to certify µ(3/4, 21/25) < 100,000/17,859 (66
boxes) and µ(149/200, 837/1000) < 40,000/7,173 (64 boxes) in pure rational arithmetic alongside
zero-slack positive integer Bellman certificates for minimized k = 3 (7,106 states, λ = 7/3)
and k = 4 (48,683 states, λ = 349/149) lookahead shuffle automata; and (4) an exact closedform infinite-lookahead barrier theorem proving that the periodic domino pair ((b1 b̄)∞ , (r̄r1 )∞ )
(every barrier-valid shuffle of which reconstructs an explicit permutation in Av(1324) with
a valid staircase-separated partition) has characteristic
polynomial λ4 (λ4 − 4W λ2 + 2W 2 )
√
(W = 1/(xs1 )), universally enforcing s1 ≥ (2 + 2)x/(1 + x)2 for every shuffle-automaton bound
enforcing depth-external barriers over valid domino partitions (with numerical N = 50 series
floor ≈ 13.0532).

1

Introduction

Among the seven symmetry classes of principal permutation classes Av(β) with |β| = 4, six were
enumerated exactly in the late 1990s, leaving Av(1324) as the sole class whose exact enumeration
and asymptotic growth rate
C30 := gr(Av(1324)) = lim |Avn (1324)|1/n
n→∞

1


(b) Zoomed 2026 lookahead frontier & (x; s1 ) barrier

16.0

13.30

q

Brignall (Oct 2026, 4-letter alphabet)
6-letter barrier + (y1 ; y2 ) (no s1 split)

CJS conj. e ¼ 2=3 ¼ 13:002

16.000

(x; s1 ) 1-lookahead floor ¼ 13:053

Upper bound on gr(Av(1324))

Rigorous upper bound on gr(Av(1324))

(a) Historical progression of upper bounds (2012–2026)

15.5
15.0
14.5
13.930

14.0

13.737
13.500

13.5

13.1672

13.0653

13.0617

)
=3

)
=4

13.0
S(
CJ

Certified (x; s1 ) barrier (this work)

13.25

Exact (x; s1 ) 1-lookahead floor (13:0532)
CJS conjecture (13:0020)
Brignall record: 13:1672

13.20

13.15

13.10
Lean-certified k = 3: 13:0653

13.05

Record k = 4: 13:0617
(¡0:1056 vs Brignall)

13.00
20

)
12
na
Bó

(20

)
14
na
Bó

(20

)
15
EP
BB

P(

20

)
20

ig
Br

ll (
na

Oc

t2

0

)
26

rk
wo
is
Th

(k

rk
wo
is
Th

(k

1

2

3

4

Lookahead buffer depth k

Figure 1: (a) Historical progression of unconditional upper bounds on √
gr(Av(1324)) from 2012
π 2/3
to December 2026, compared against the conditional CJS threshold e
≈ 13.0020 and our
(x, s1 ) infinite-lookahead numerical floor ≈ 13.0532. (b) Zoomed 2026 lookahead frontier showing
Brignall’s 4-letter automaton (k = 1, 2, 3) versus our 6-letter (p, q)-barrier framework without and
with the singleton depth-1 run weight s1 .
remain open [1, 12, 14]. Extensive series analysis by Conway, Guttmann, and Zinn-Justin [9]
estimates gr(Av(1324)) = 11.600 ± 0.003 with a conjectured stretched-exponential subleading
factor, while rigorous lower bounds have progressed to 10.271 via Bevan, Brignall, Elvey Price, and
Pantone [2] and 10.412263 via Norton [13].
On the upper-bound frontier, Claesson, Jelínek, and Steingrímsson [7] established gr(Av(1324)) ≤
16 via red–blue merge colouring and
√ conjectured an inversion-refinement inequality that would conπ 2/3
ditionally imply gr(Av(1324)) ≤ e
≈ 13.0020 (with partial progress in [11, 8]). Unconditional
upper bounds were successively sharpened by Bóna to 13.93 [3] and 13.73718 [4], by Bevan, Brignall,
Elvey Price, and Pantone [2] to 13.5 using the exact domino enumeration (gr(D) = 27/4) paired
with unconstrained binary value interleavings, and most recently in October 2026 by Brignall [6] to
gr(Av(1324)) ≤ 13.167248
by replacing arbitrary binary interleavings with a 4-letter weighted lookahead shuffle automaton
(k = 3, 2,244 states) coupled to a two-statistic domino generating function tracking internal points
and runs of internal points.
In his concluding remarks, Brignall [6, Section 6] observed that increasing the lookahead depth
on the 4-letter alphabet exhibits rapidly diminishing returns (dropping only 0.008 from k = 2 to
k = 3), and asked whether refining internal points by the number of witness external points could
yield stronger bounds, noting the local forbidden 3-letter factor b2 xr2 .
In this paper we show that depth refinement unlocks a global, arbitrary-depth combinatorial
obstruction, and that pairing it with a targeted singleton depth-1 run weighting achieves a stepchange reduction of more than 0.1055 below Brignall’s 2026 record—over ten times the k = 2 → 3
gain in the 4-letter framework—bringing the unconditional upper bound within 0.060 of the CJS
conjecture benchmark and within 0.0085 of the numerical infinite-lookahead floor of our (x, s1 )
weighting family (Figure 1).
Theorem 1.1 (Main Certified Upper Bounds). The Stanley–Wilf growth rate of Av(1324) satisfies:
(a) Record k = 4 bound (zero-float Z/Q certified):
gr(Av(1324)) ≤

349 40,000
13,960,000
·
=
< 13.061659
149 7,173
1,068,777
2


837
(exact Bousquet-Mélou–Jehanne algebraic limit 13.06129003 . . . at (x, s1 ) = ( 149
200 , 1000 )), certified via a 48,683-state positive integer Bellman certificate (λ = 349/149) and a 64-step exact
rational Krawczyk continuation covering [0, 7173/40000].

(b) Companion k = 3 bound (with Lean 4.36.0 kernel-verified combinatorial and
automaton chain):
gr(Av(1324)) ≤

7 100,000
700,000
·
=
< 13.065308
3 17,859
53,577

(exact algebraic limit 13.06508357 . . . at (x, s1 ) = (3/4, 21/25)), where Theorems 2.3, 2.5,
and 4.1, the complete 7,106-state automaton transition and Bellman verification (λ = 7/3),
and the rational product inequalities are kernel-verified in standalone Init-only Lean 4.36.0 (0
Mathlib, 0 sorryAx, 0 native_decide), while the domino polynomial identities and 66-step
Krawczyk continuation on [0, 17859/100000] are certified in pure-stdlib zero-float rational
arithmetic (Table 2).
Overview. Section 2 proves injectivity and depth preservation of the domino–word encoding,
establishes the General (p, q)-External Barrier Theorem and Internal-Run Depth Monotonicity,
and proves 6-state Myhill–Nerode minimality for the K = 2 barrier automaton. Section 3 gives a
complete, self-contained arch-system derivation of the two-parameter domino functional equations
for D(z; x, s1 ), proves the noncommutative concatenation collapse (SL0 − 1) + M2 = SF 0 − 1,
and establishes the exact rational Krawczyk continuation certificate for µ(x, s1 ) via the Analytic
Implicit Function Theorem, Identity Theorem, and Pringsheim’s theorem. Section 4 constructs the
minimized (x, s1 ) lookahead shuffle automaton, proves the scaled integer transfer theorem, and
reports the k q
= 3 and k = 4 certificates. Section 5 proves the closed-form infinite-lookahead barrier
√
ρ01 (x, s1 ) = (2 + 2)/(xs1 ) via an explicit 1324-avoiding permutation realization. Section 6
details the exact verification boundary across our zero-float suite (C00–C09), adversarial tests, and
standalone Lean 4.36.0 formalization.

2

General (p, q)-External Barriers and Depth Monotonicity

Let π ∈ Avn (1324) be identified with its plot {(i, π(i)) : 1 ≤ i ≤ n}, equipped with the greedy
descending (Av(213), Av(132)) staircase decomposition of [2, 6]. Colour all points in Av(213) cells
blue (forming the set U ) and all points in Av(132) cells red (forming the set L). Two standard
properties follow immediately from the descending staircase geometry [6, Section 2.1]:
(S1) U avoids 213 and L avoids 132;
(S2) Staircase separation: no red point lies both above and to the right of a blue point; equivalently,
for all b ∈ U and r ∈ L, y(b) < y(r) =⇒ x(r) < x(b).
A point e ∈ U is a blue external (b̄) if it is a right-to-left maximum of U (no point of U lies strictly
NE of e); let EB ⊆ U denote the set of blue externals. Symmetrically, f ∈ L is a red external (r̄) if
it is a left-to-right minimum of L (no point of L lies strictly SW of f ); let ER ⊆ L denote the set
of red externals.
Definition 2.1 (External Witness Depth and Depth-K Value Word). For every b ∈ U and r ∈ L,
define their external witness depths
mB (b) := {e ∈ EB : x(b) < x(e) and y(b) < y(e)} ,
mR (r) := {f ∈ ER : x(f ) < x(r) and y(f ) < y(r)} .
Thus mB (b) = 0 ⇐⇒ b ∈ EB and mR (r) = 0 ⇐⇒ r ∈ ER . For a cutoff K ≥ 1, the depth-K
(K)
value word wv (π) reads the points of π from bottom to top (y = 1, . . . , n), outputting b̄ if b ∈ EB ,
bmin(mB (b),K) if b ∈ U \ EB , r̄ if r ∈ ER , and rmin(mR (r),K) if r ∈ L \ ER .
3


Flattening the greedy staircase of π by shifting all blue cells above a single horizontal line and all
red cells below it—preserving the global x-order of all n points, the relative y-order within U , and
the relative y-order within L—produces a domino δ(π) ∈ Dn [2, 6] (a 1 × 2 gridded 1324-avoiding
permutation whose upper cell u(δ) avoids 213 and whose lower cell ℓ(δ) avoids 132).
Proposition 2.2 (Injectivity and Depth Preservation). For every K ≥ 1 and every n ≥ 1:
(K)

(a) The map π 7→ δ(π), wv

(π) from Avn (1324) is injective.


(b) For every b ∈ U and r ∈ L, the depths mB (b) and mR (r) computed in the full greedy staircase
of π equal identically the depths computed inside the upper cell u(δ(π)) and lower cell ℓ(δ(π))
(K)
(K)
(K)
of the domino δ(π). Hence wv (π) is a shuffle of wv (u(δ(π))) and wv (ℓ(δ(π))).
(K)

Proof. For (a), forgetting the depth decorations from wv (π) recovers the binary colour-interleaving
word χ(π) ∈ {B, R}n recording whether each value y ∈ {1, . . . , n} is blue or red. Since δ(π)
determines the global x-order of all n points together with the relative y-order within U and
within L, and χ(π) uniquely specifies the exact y-coordinate of every point in U and in L, the pair
(δ(π), χ(π)) uniquely reconstructs π [6, Proposition 2.2]. For (b), the staircase-flattening map is
strictly order-preserving on x-coordinates globally and strictly order-preserving on y-coordinates
restricted to U and restricted to L. Because EB and mB (b) depend exclusively on the pairwise
(x, y)-order within U (and ER and mR (r) depend exclusively on the pairwise (x, y)-order within
L), both sets of externals and all depths mB , mR are preserved identically under flattening.
Theorem 2.3 (General (p, q)-External Barrier Theorem). Let π ∈ Av(1324) with greedy staircase
partition (U, L), and let p, q ≥ 1. Suppose b ∈ U satisfies mB (b) ≥ p, r ∈ L satisfies mR (r) ≥ q,
and y(b) < y(r). Then in the horizontal strip (y(b), y(r)) there occur
{e ∈ EB : y(b) < y(e) < y(r)} ≥ p

or

{f ∈ ER : y(b) < y(f ) < y(r)} ≥ q.

Proof. Suppose to the contrary that strictly fewer than p blue externals and strictly fewer than
q red externals have y-coordinate in (y(b), y(r)). Since mB (b) ≥ p, there are at least p distinct
blue externals e ∈ EB with x(b) < x(e) and y(b) < y(e); since all y-coordinates in π are distinct
and fewer than p satisfy y(e) < y(r), by the pigeonhole principle at least one ei ∈ EB satisfies
x(b) < x(ei ) and y(r) < y(ei ). Symmetrically, since mR (r) ≥ q, at least one fj ∈ ER satisfies
x(fj ) < x(r) and y(fj ) < y(b). By staircase separation (S2), y(b) < y(r) implies x(r) < x(b).
Combining these inequalities gives
x(fj ) < x(r) < x(b) < x(ei )

and

y(fj ) < y(b) < y(r) < y(ei ),

so (fj , r, b, ei ) is an occurrence of 1324 in π (Figure 2(a)), a contradiction.
For K = 2, Theorem 2.3 on the 6-letter alphabet {b̄, b1 , b2 , r̄, r1 , r2 } forbids all four infinite
regular families of factors between blue and red internal letters:
(i) bp {b1 , b2 , r1 , r2 }∗ rq for all p, q ∈ {1, 2} (the 4-letter restriction of [6]);
(ii) b2 {b1 , b2 , r1 , r2 }∗ b̄{b1 , b2 , r1 , r2 }∗ r1 (at most one b̄, zero r̄);
(iii) b1 {b1 , b2 , r1 , r2 }∗ r̄{b1 , b2 , r1 , r2 }∗ r2 (zero b̄, at most one r̄);
(iv) b2 wr2 for every word w with |w|b̄ ≤ 1 and |w|r̄ ≤ 1 (including b2 b̄r̄r2 and b2 r̄b̄r2 ).
Proposition 2.4 (9-State Deficit Automaton and 6-State Minimal Quotient for K = 2). A word
w ∈ {b̄, b1 , b2 , r̄, r1 , r2 }∗ satisfies Theorem 2.3 for all p, q ∈ {1, 2} if and only if it is accepted by the
deterministic 9-state deficit automaton A9 with state space (c0 , c1 ) ∈ {0, 1, 2}2 , initial state (0, 0),
and transitions:

4


(a) Proof of Theorem 1(a): (p; q)-External Barrier

(b) 9-state (c0 ; c1 ) deficit automaton (K = 2; 6-state min.\ quotient)
b1

Value coordinate y (bottom to top)

Pigeonhole ) forbidden 1324 pattern (fj ; r; b; ei )!
ei 2 b¹ (4)
y(ei ) > y(r)

(0; 0)

(1; 0)

(2; 0)

r¹; r1 ; r2

r¹ only

r¹ only

b¹ decrements (c0 ; c1 )

r 2 rq (3)
Horizontal strip
y(b) < y < y(r):
¹
< p blue b,
< q red r¹

b2

r¹

b¹ in strip

(0; 1)

(1; 1)

(2; 1)

r¹; r1

r¹ only

r¹ only

r¹ in strip

r¹ : (c0 ; c1 )↦(0; c0 )

b 2 bp (2)

fj 2 r¹ (1)
y(fj ) < y(b)

Staircase boundary:
y(r) > y(b) ) x(r) < x(b)

(0; 2)

(1; 2)

(2; 2)

r¹; r1

r¹ only

r¹ only

¹ (c0 ¡1; c1 ¡1) + ; b1 : (max(c0 ; 1); c1 ); b2 : (2; c1 ); r¹: (0; c0 ); r1[c0 = 0]: (0; c1 ); r2[c0 = c1 = 0]: (0; 0).
Rules: b:

Position coordinate x (left to right)

Figure 2: (a) Four-line geometric proof of Theorem 2.3: if fewer than p blue externals and fewer
than q red externals fall in the strip y(b) < y < y(r), pigeonhole supplies ei ∈ EB above r and
fj ∈ ER below b, which together with staircase separation x(r) < x(b) form a forbidden 1324
pattern. (b) 9-state (c0 , c1 ) ∈ {0, 1, 2}2 deficit automaton for K = 2 (whose Myhill–Nerode minimal
quotient has 6 states), shading states by their admissible red letters.
• On b̄: (c0 , c1 ) 7→ (max(c0 − 1, 0), max(c1 − 1, 0)).
• On b1 : (c0 , c1 ) 7→ (max(c0 , 1), c1 );

on b2 : (c0 , c1 ) 7→ (2, c1 ).

• On r̄: (c0 , c1 ) 7→ (0, c0 ) (always admissible).
• On r1 : admissible iff c0 = 0, transitioning (0, c1 ) 7→ (0, c1 ).
• On r2 : admissible iff c0 = 0 and c1 = 0, transitioning (0, 0) 7→ (0, 0).
Moreover, the Myhill–Nerode minimal deterministic automaton for this regular language has exactly
6 states, obtained by collapsing (c0 , c1 ) whenever c1 ≤ c0 and c0 ≥ 1 into the equivalence classes
{(0, 0), (0, 1), (0, 2), (1, 0), (1, 2), (2, 0)}.
Proof. For any prefix u, define Dk (u) := max({0} ∪ {p − |v|b̄ : u = u′ bp v, |v|r̄ = k}) for k ∈ {0, 1}.
Reading a letter updates (D0 , D1 ) by the six rules above: b̄ decrements every active deficit by 1
(floored at 0); bp opens a 0-r̄-separated deficit of p in D0 without changing D1 ; r̄ shifts 0-r̄-separated
suffixes into the 1-r̄-separated bucket (D1 ← D0 , D0 ← 0) while retiring ≥ 2-r̄-separated suffixes
(which already have |v|r̄ ≥ 2 ≥ q); r1 violates Theorem 2.3 iff D0 > 0; and r2 violates Theorem 2.3
iff D0 > 0 or D1 > 0.
For Myhill–Nerode minimality, observe first that whenever c1 ≤ c0 and c0 ≥ 1, the value of c1
can never distinguish any continuation: r1 , r2 are immediately blocked since c0 ≥ 1, r̄ overwrites
c1 ← c0 , b1 , b2 preserve c1 ≤ c0 , and b̄ decrements both simultaneously so c1 reaches 0 no later
than c0 . Hence (1, 1) ∼ (1, 0) and (2, 2) ∼ (2, 1) ∼ (2, 0). Conversely, the remaining 6 states
{(0, 0), (0, 1), (0, 2), (1, 0), (1, 2), (2, 0)} are reached from (0, 0) by {ε, b1 r̄, b2 r̄, b1 , b2 r̄b1 , b2 } and have
six pairwise distinct acceptance bit-vectors on the four suffixes (r1 , r2 , b̄r1 , b̄r2 ): namely (1, 1, 1, 1),
(1, 0, 1, 1), (1, 0, 1, 0), (0, 0, 1, 1), (0, 0, 1, 0), and (0, 0, 0, 0).
Our second structural constraint restricts the individual blue and red tape languages themselves.
Theorem 2.5 (Internal-Run Depth Monotonicity). Let (U, L) be any (Av(213), Av(132)) pair.
(a) If b1 , b2 ∈ U satisfy y(b1 ) < y(b2 ) with no blue external e ∈ EB in (y(b1 ), y(b2 )) and mB (b1 ) ≥ 1,
(2)
then x(b1 ) < x(b2 ) and mB (b1 ) ≥ mB (b2 ). In particular, in wv (U ), the factor b1 b2 never
occurs.
5


(b) Symmetrically, if r1 , r2 ∈ L satisfy y(r1 ) < y(r2 ) with no red external f ∈ ER in (y(r1 ), y(r2 ))
(2)
and mR (r2 ) ≥ 1, then x(r1 ) < x(r2 ) and mR (r1 ) ≤ mR (r2 ). In particular, in wv (L), the
factor r2 r1 never occurs.
Proof. For (a), suppose x(b2 ) < x(b1 ). Since mB (b1 ) ≥ 1, there exists e0 ∈ EB with x(b1 ) < x(e0 )
and y(b1 ) < y(e0 ). Because no blue external lies in (y(b1 ), y(b2 )) and y-coordinates are distinct,
we must have y(b2 ) < y(e0 ). Thus x(b2 ) < x(b1 ) < x(e0 ) and y(b1 ) < y(b2 ) < y(e0 ), so (b2 , b1 , e0 )
is a 213 pattern in U , contradicting (S1). Hence x(b1 ) < x(b2 ). Every e ∈ EB strictly NE of b2
therefore satisfies x(b1 ) < x(b2 ) < x(e) and y(b1 ) < y(b2 ) < y(e), so it is also strictly NE of b1 ,
giving mB (b2 ) ≤ mB (b1 ). Part (b) is the exact reverse-complement dual using Av(132).
By Theorem 2.5, every maximal internal run of U has the form ba2 bc1 (a + c ≥ 1), and every
maximal internal run of L has the form r1a r2c (a + c ≥ 1). Moreover, the number of admissible
length-k lookahead buffers per tape drops from 3k to 21 at k = 3 (instead of 27) and 55 at k = 4
(instead of 81), cutting the Cartesian lookahead product by more than half.

3

Two-Parameter Domino Generating Function and Noncommutative Collapse

Definition 3.1 (Two-Parameter Weighting (x, s1 )). Fix positive weights x, s1 > 0. For a depth-2
word w ∈ {b̄, b1 , b2 }∗ (or {r̄, r1 , r2 }∗ ), define its weight ω(w; x, s1 ) by assigning:
• weight 1 to every external letter (b̄ or r̄);
• weight x to every internal letter (b1 , b2 , r1 , r2 );
• weight s1 to every singleton depth-1 internal run (a maximal internal run of length 1 consisting
of a single b1 or a single r1 );
• weight x to every other maximal internal run (any internal run of length ≥ 2, or any singleton
b2 or r2 ).
(2)

(2)

Set ω(δ; x, s1 ) := ω(wv (u(δ)); x, s1 )·ω(wv (ℓ(δ)); x, s1 ), and define the weighted domino generating
function
∞
D(z; x, s1 ) :=

X

dn (x, s1 )z n ,

dn (x, s1 ) :=

n=0

X

ω(δ; x, s1 ),

δ∈Dn

with exponential growth rate µ(x, s1 ) := lim supn→∞ dn (x, s1 )1/n .
Why set every run weight other than s1 equal to x? First, as proved in Section 5, the realizable
periodic pairs (b̄∞ , (r̄r2m )∞ ) and (b̄∞ , (r̄r1m )∞ ) (m ≥ 2) universally force every run weight other
than s1 to be ≥ x whenever λ = 1 + 1/x. Second, setting all those weights equal to x triggers an
exact algebraic collapse in the arch-system functional equation.

3.1

Arch-System Bijection and Depth Classification

We derive the exact functional equations for D(z; x, s1 ) directly from the arch-system bijection of
Bevan, Brignall, Elvey Price, and Pantone [2, Propositions 3.2–3.3] (recalled in [6, Section 3.1]):
• Every permutation in Avn (213) is in bijection with a noncrossing upper arch system on n points
ordered left-to-right by x-coordinate, where each blue arc connects a consecutive-value ascent
(k, k + 1) with x(k) < x(k + 1); no point is the left endpoint of more than one arc or the right
endpoint of more than one arc. A blue point is an RL-maximum (b̄) iff it is not a left endpoint
of any blue arc. Thus maximal blue internal runs in value order are precisely maximal directed
chains of consecutive blue arcs qm → · · · → q1 → q0 terminating at a b̄ = q0 .
6


• Symmetrically, every permutation in Avn (132) is in bijection with a noncrossing lower arch
system on n points ordered left-to-right by x-coordinate, where each red arc connects a
consecutive-value ascent (k, k + 1) with x(k) < x(k + 1). A red point is an LR-minimum (r̄) iff
it is not a right endpoint of any red arc. Thus maximal red internal runs in value order are
precisely maximal directed chains of consecutive red arcs p0 → p1 → · · · → pm originating at
an r̄ = p0 .
• A domino δ ∈ Dn is in bijection with an interleaving along the horizontal x-axis of an upper (blue)
arch system and a lower (red) arch system avoiding the single 4-point crossing configuration
where a red arc (x1 , x3 ) and a blue arc (x2 , x4 ) strictly interleave (x1 < x2 < x3 < x4 ) [2,
Proposition 3.3]. In particular, a red arc opened to the left of a blue arc q → q ′ may pass
completely underneath q → q ′ (ending to the right of q ′ ), and a red arc opened strictly inside
(x(q), x(q ′ )) may either close inside or exit to the right of q ′ , but no red arc opened to the left
of q may close strictly inside (x(q), x(q ′ )). Equivalently, in left-to-right construction, every blue
arc q → q ′ encloses a valid domino block σ whose points never close any red arc opened prior
to q.
The next two lemmas give the exact combinatorial dictionary translating external depths mR
and mB into this left-to-right arch-system construction.
Lemma 3.2 (Lower-Cell Clean/Dirty Arc Characterization). Scan a lower Av(132) arch system
left-to-right by x-coordinate, maintaining the stack of currently open red arcs (arcs whose left
endpoint has been visited and whose right endpoint lies further right).
(a) The red LR-minima (r̄) appear left-to-right in strictly decreasing value order. Consequently,
an internal red point r (the right endpoint of the innermost currently open red arc, belonging
to the chain originating at some r̄ = p0 ) satisfies mR (r) = 1 if and only if no new r̄ has been
visited strictly to the right of p0 prior to r; otherwise mR (r) ≥ 2.
(b) Therefore, at every point during a left-to-right scan, at most one open red arc—namely the
rightmost (innermost) open red arc, if no newer r̄ has been placed to its right—is clean
(meaning its next right endpoint will have mR = 1). All other open red arcs are dirty (every
subsequent right endpoint in their chain has mR ≥ 2).
(c) Mark each dirty open red arc by the catalytic variable v, and mark the unique clean open red
arc (if present) linearly by w1 if 0 internal points have been visited in its chain so far, and by
w2 if ≥ 1 internal points have been visited in its chain so far. Whenever any new r̄ is visited
(whether directly or inside a horizontally concatenated sub-domino), any previously open clean
arc is buried to its left and becomes dirty (w1 7→ v, w2 7→ v). A maximal red internal run is a
singleton r1 run if and only if a w1 -arc is closed without continuing.
Proof. (a) By definition of LR-minima, the sequence of r̄’s ordered left-to-right has strictly decreasing
y-values: y(f1 ) > y(f2 ) > · · · > y(ft ) for x(f1 ) < x(f2 ) < · · · < x(ft ). Let r lie in the red chain
originating at fs = p0 . Because red arcs connect consecutive-value ascents, the chain builds
consecutive values y(fs ), y(fs ) + 1, . . . , y(r) strictly to the right of fs ; in particular y(r) > y(fs )
so fs lies strictly SW of r. For every s′ < s, we have y(fs′ ) > y(fs ), and since all y-values in L
are distinct and {y(fs ) + 1, . . . , y(r)} are already occupied by points in fs ’s chain, we must have
y(fs′ ) > y(r), so fs′ does not lie SW of r. Conversely, every fs′′ with s′′ > s and x(fs′′ ) < x(r)
satisfies x(fs′′ ) < x(r) and y(fs′′ ) < y(fs ) < y(r), so fs′′ lies strictly SW of r. Therefore
mR (r) = 1 + {f ∈ ER : x(p0 ) < x(f ) < x(r)} ,
proving mR (r) = 1 ⇐⇒ no r̄ occurs between x(p0 ) and x(r).
(b) and (c) follow immediately from the formula for mR (r): only the most recently opened r̄’s
chain can have zero intervening r̄’s, and the moment any new r̄ appears to its right (including
inside a concatenated block), mR (r) ≥ 2 for every future point of that chain. Notice in particular
7


that if a chain starts at p0 (w1 ), visits an r1 that continues the chain (w1 → w2 , weight x), is then
buried by a new r̄ (w2 → v, weight 1), and finally closes at an r2 (v → 1, weight x2 ), the total
weight is x · x2 = x3 (matching a length-2 dirty run r1 r2 ); the singleton factor s1 is applied only
when w1 closes without continuing (weight xs1 ), which corresponds bijectively to a singleton r1
run.
Lemma 3.3 (Upper-Cell Run Decomposition). In any domino δ ∈ Dn , consider a maximal chain
of blue arcs qm → qm−1 → · · · → q1 → q0 = b̄ (m ≥ 1) in the upper arch system, where each arc
qj → qj−1 encloses a sub-domino σj strictly between x(qj ) and x(qj−1 ).
(a) Every blue point inside σj has y-coordinate strictly greater than y(qj−1 ) > y(qj ), hence lies
strictly NE of qj (and of qm , . . . , qj ).
(b) A point qj in the chain has mB (qj ) = 1 if and only if σj , σj−1 , . . . , σ1 all contain zero blue
points (i.e., each is a lower-only domino).
(c) Consequently, weighting singleton b1 runs by s1 and all other blue runs by x, the generating
series of maximal blue internal chains (excluding the terminal b̄) in the horizontal concatenation
algebra is

Rup = s1 xz pL + x SL0 − 1 − xz pL + x M2 ,
where SL0 := (1 − xz pL )−1 , SF 0 := (1 − xz pF )−1 , and M2 := SF 0 ⋆ xz(pF − pL ) ⋆ SL0 .
Proof. (a) Because qj → qj−1 connects consecutive values y(qj−1 ) = y(qj ) + 1 in U ∈ Av(213),
no blue point in σj can have y-coordinate between y(qj ) and y(qj−1 ). If a blue point b ∈ σj
satisfied y(b) < y(qj ), then (qj , b, qj−1 ) would form a 213 pattern in U , contradicting (S1). Hence
y(b) > y(qj−1 ) for every blue point b ∈ σj . (b) Because q0 = b̄ is an RL-maximum of U , no blue
point to the right of q0 has y > y(q0 ), and since the chain has consecutive values y(qm ) < · · · < y(q0 )
no blue RL-maximum to the right of q0 can lie in (y(qm ), y(q0 )). Thus the blue RL-maxima strictly
NE of qj are q0 together with the RL-maxima of the blue points inside σj ∪ · · · ∪ σ1 . Since every
non-empty finite point set has at least one RL-maximum, mB (qj ) = 1 iff σj , . . . , σ1 contain zero
blue points. (c) By (b) and Theorem 2.5, every maximal blue chain is either: (i) a singleton
b1 (m = 1, σ1 ∈ pL ), contributing s1 xz pL ; (ii) a pure-b1 chain of length m ≥ 2 (all σj ∈ pL ),
P
contributing x m≥2 (xz pL )m = x(SL0 − 1 − xz pL ); or (iii) a dirty chain ba2 bc1 (a ≥ 1, c ≥ 0), which
factors uniquely at its rightmost b2 -arc (whose enclosed sub-domino σc+1 contains at least one blue
point, hence lies in pF − pL ), preceded by a − 1 ≥ 0 arbitrary domino arcs (SF 0 ) and followed by
c ≥ 0 lower-only arcs (SL0 ), contributing x SF 0 ⋆ xz(pF − pL ) ⋆ SL0 = x M2 .

3.2

Concatenation Algebra and Exact Algebraic Collapse

Let F (z; v, w1 , w2 ) = A(z; v) + w1 B1 (z; v) + w2 B2 (z; v) be the generating function of dominoes
weighted by (x, s1 ) and open red-arc markers (v, w1 , w2 ) from Lemma 3.2, so A(z; 0) = D(z; x, s1 ).
Let U (z) count upper-only dominoes (empty lower cell), and L(z; v, w1 , w2 ) = 1 + LA (z; v) +
w1 LB1 (z; v) + w2 LB2 (z; v) count lower-only dominoes. Represent any domino class p as a 4-tuple
p = (u, hA , hB1 , hB2 ) separating upper-only objects (u, containing zero r̄) from objects containing
at least one lower point (hA , hB1 , hB2 ), with dirty projection tot(p) := u + hA + v(hB1 + hB2 ).
By Lemma 3.2(c), placing a block p2 to the right of p1 obeys the associative upper-triangular
concatenation product
p1 ⋆ p2 = u1 u2 , hA,1 u2 + tot(p1 )hA,2 ,
hB1 ,1 u2 + tot(p1 )hB1 ,2 , hB2 ,1 u2 + tot(p1 )hB2 ,2 ,


because u2 contains no r̄ (preserving p1 ’s open red-arc state), whereas hA,2 , hB1 ,2 , hB2 ,2 each contain
at least one r̄ (burying any open clean arc of p1 via w1 , w2 7→ v, leaving tot(p1 ) to the left and p2 ’s
own open red-arc state on the right). Let pF := (U, A − U, B1 , B2 ), pL := (1, LA , LB1 , LB2 ), and
T := tot(pF ) = A + v(B1 + B2 ).
8


Theorem 3.4 (Noncommutative Concatenation Collapse and Single Catalytic Equation). Set
∆ := s1 − x. In the concatenation algebra,
(SL0 − 1) + M2 = SF 0 − 1.

(1)

Consequently, D(z; x, s1 ) is governed by:
(i) the explicit quadratic for U (z):
QU (z, U ) := (1 − xzU ) U − 1 − zU − ∆xz 2 U − x2 z 2 U 2 = 0;

(2)


(ii) the explicit linear lower-only system (using 1 + LA (z; 0) = U (z) by reverse-complement
symmetry):
z(1 − xz)
xz
(1 + LA ),
LB2 =
LB ,
1 − xz − vz
1 − xz 1


x3 z 2 
x
LA = 1 + xs1 z +
LB1 + xz 1 +
LA − (U − 1) ;
1 − xz
v

LB1 =

(3)

(iii) and, upon eliminating B1 , B2 , A linearly in terms of T = A + v(B1 + B2 ) via Φ0 := xz (1 −
xzT )−1 (1 − xzU )−1 − 1 , Φ := Φ0 + ∆xz 2 , and κ := 1 − z − Φ,
B1 =

zT (1 + ∆xzLB1 )
,
κ

B2 =

xzB1 + ∆xz 2 T LB2
,
κ − xz

A = T − v(B1 + B2 ),

(4)

the explicit closed-form polynomial equation P (z, v, T, D, U ) = 0 of degree (3, 1, 4, 8, 2) in
(T, D, v, z, U ) (linear in D = A(z; 0)):


P (z, v, T, D, U ) = Nκ ∆LA MT vT (1 − 2z − xz − vz − ∆xz 2 ) − x2 zT
− v + xz(v + x)D − vx2 z 2 T 2


− ∆xvz 2 T MT Nκ NLtot + MT MU ∆LA + ∆xzNLB1


= 0,

(5)

where MT := 1 − xzT , MU := 1 − xzU , Nκ := MT MU (1 − z + xz − ∆xz 2 ) − xz, ∆LA :=
v − vz(1 + x + v + ∆xz) − x2 z, NLB1 := z v − xz(v + x)U , and NLtot := v − ∆LA − xz(v + x)U .
Proof. In the associative formal power series ring over the concatenation algebra, SL0 − 1 =
xz pL ⋆ SL0 and SF−10 = 1 − xz pF , so
h

i

(SL0 − 1) + M2 = SF 0 ⋆ (1 − xz pF ) ⋆ xz pL + xz(pF − pL ) ⋆ SL0
h

i

= SF 0 ⋆ xz pF ⋆ (1 − xz pL ) ⋆ SL0 = SF 0 ⋆ xz pF = SF 0 − 1.
We now decompose any nonempty domino δ at its rightmost point pmax (the final step of the
left-to-right arch scan; see [6, Section 3.2]):
• Case 1 (pmax is a red r̄): By Lemma 3.2(c), appending r̄ buries any open clean arc of the prefix
(T = A + v(B1 + B2 )) and either closes immediately (no outgoing red arc: contributes zT to
A) or opens a fresh clean arc with 0 internal points (contributes zT to B1 ).
• Case 2 (pmax is a red internal point r1 or r2 ): By noncrossing of lower arcs, pmax is the
right endpoint of the innermost currently open red arc. If a clean arc is open (B1 or B2 ),
pmax = r1 either closes the clean arc (contributing xs1 zB1 or x2 zB2 to A) or continues it
(contributing xz(B1 + B2 ) to B2 ). If no clean arc is open (A) and at least one dirty v-arc is
open (A − A(z; 0) = A − D), pmax = r2 either closes the innermost dirty arc (contributing
x2 z(A − D)/v to A) or continues it (contributing xz(A − D) to A).
9


• Case 3 (pmax is a bare blue b̄ with no incoming blue arc): Appending a bare b̄ leaves the open
red-arc state unchanged, contributing zA, zB1 , zB2 to A, B1 , B2 respectively.
• Case 4 (pmax is a blue b̄ terminating a nonempty blue internal chain): By Lemma 3.3(c) and (1),
the chain and its terminal b̄ appended to the prefix pF generate
z pF ⋆ Rup = z pF ⋆ x(SF 0 − 1) + ∆xz pL


= (SF 0 − 1 − xz pF ) + ∆xz 2 pF ⋆ pL .

For lower-only dominoes (Cases 1 and 2 only, with empty domino 1), collecting the LB1 , LB2 , LA
coefficients gives LB1 = z(1+LA +v(LB1 +LB2 )), LB2 = xz(LB1 +LB2 ), and LA = LB1 +xs1 zLB1 +
x2 zLB2 + xz(1 + x/v)(LA − LA (z; 0)); solving the first two linearly and using 1 + LA (z; 0) = U (z)
yields (3). For upper-only dominoes (Cases 3 and 4 only, setting pF = (U, 0, 0, 0) and pL =
(1, 0, 0, 0)), we obtain U = 1 + zU + (x2 z 2 U 2 )/(1 − xzU ) + ∆xz 2 U , which clears to (2).
For general dominoes, the upper-triangular inverse in the concatenation algebra has the exact
closed form
SF 0 =


1
xz(A − U )
xzB1
xzB2
,
,
,
,
1 − xzU (1 − xzT )(1 − xzU ) (1 − xzT )(1 − xzU ) (1 − xzT )(1 − xzU )

verified directly by checking (1 − xz pF ) ⋆ SF 0 = (1, 0, 0, 0). Projecting Cases 1–4 onto B1 , B2 , and
A = u + hA immediately gives B1 = zT + (z + Φ)B1 + ∆xz 2 T LB1 , B2 = (z + xz + Φ)B2 + xzB1 +
∆xz 2 T LB2 —solving to (4)—and


A = 1 + zT + (z + Φ)A + xs1 zB1 + x2 zB2 + xz 1 +
+


1
− 1 − xzU − U Φ0 + ∆xz 2 T LA .
1 − xzU

x
(A − D)
v
(6)

Substituting (3) and (4) into (6) yields (5) directly by elementary algebra: all four spurious factors
(1 − xz), MU , ∆LA , and Nκ−xz cancel identically prior to clearing denominators, as detailed line-byline in Appendix A (and independently cross-checked in pure rational arithmetic by certificate C03
for both parameter pairs). Because the clearing denominator vMT Nκ ∆LA is a nonzero element of
the integral domain Q[[z, v]] (with MT = 1 + O(z), Nκ = 1 + O(z), and ∆LA = v − x2 z + O(z 2 , vz)),
the identity P (z, v, T (z, v), D(z), U (z)) = 0 holds identically in Q[[z, v]].

3.3

Non-Degenerate Blow-Up and Exact Rational Krawczyk Certification

By the catalytic method of Bousquet-Mélou and Jehanne [5], differentiating the identity P (z, v,
T (z, v), D(z), U (z)) = 0 with respect to v shows that any formal power series branch v1 (z) solving
PT = 0 also satisfies Pv = 0. Crucially, for our equation (5), the catalytic branch v1 (z) is a regular
√
power series in z (with no z Puiseux ramification), and an elementary polynomial blow-up renders
the 4 × 4 Bousquet-Mélou–Jehanne system strictly non-singular down to z = 0 for all x, s1 > 0.
Proposition 3.5 (Universal Non-Degenerate z = 0 Blow-Up and Krawczyk Analyticity). Let
x, s1 > 0, set u2 := 1+xs1 and d2 := 4+2xs1 , and introduce the shifted coordinates w̃ = (ṽ, T̃ , D̃, Ũ )
via
v = x2 z + z 2 ṽ,

T = 1 + 2z + z 2 T̃ ,

D = 1 + 2z + d2 z 2 + z 3 D̃,

U = 1 + z + u2 z 2 + z 3 Ũ .

With QU from (2) and P from (5), define the reduced polynomial system
G̃(z; w̃) :=

Q

U
,
3
z

P PT Pv 
,
,
∈ Z[x, s1 ][z, ṽ, T̃ , D̃, Ũ ]4 .
z6 z4 z4

(a) For every x, s1 > 0, the complete solution set of G̃(0; w̃) = 0 in C4 consists of the degenerate
line ṽ = x2 (x + 1) (along which det Dw̃ G̃(0) = 0) together with the unique non-degenerate root
w̃0 (x, s1 ) =


x2 (x + 2), 2s1 x + x2 + 4, 2(5s1 x + x3 + x2 + 4), 2s1 x + x3 + x2 + 1 , (7)
10


at which the 4 × 4 Jacobian determinant is universally non-vanishing:
det Dw̃ G̃ 0; w̃0 (x, s1 ) = −x8 ̸= 0.

(8)


In particular,
at (3/4, 21/25) :
at (149/200, 837/1000) :

w̃0 =


99 2329 2603 5191
64 , 400 , 160 , 1600


w̃0 =


12,188,349 1,160,431 64,690,749 25,725,189
8,000,000 , 200,000 , 4,000,000 , 8,000,000

,


.

(b) Suppose (x, s1 ) ∈ Q2>0 and 0 = z0 < z1 < · · · < zM = zcert is a rational partition of [0, zcert ]
equipped with affine tubes w̃j (z) = cj + sj (z − zmid,j ) + [−rj , rj ] and rational preconditioning
matrices Yj ∈ Q4×4 such that on each interval Ij = [zj−1 , zj ] the linear-predictor Krawczyk
operator for the primitive integer scaling of G̃ satisfies ∥I4 − Yj Dw̃ G̃(Ij , Bj )∥∞ < 1 and
Kj (Ij , Bj ) ⊂ int([−rj , rj ]), with w̃0 ∈ int(B1 (0)) and a point-Krawczyk box inside Bj (zj ) ∩
Bj+1 (zj ) at every junction zj . Then D(z; x, s1 ) extends analytically across [0, zcert ], and hence
by Pringsheim’s theorem ρ(D) > zcert and µ(x, s1 ) < 1/zcert .
Proof. For (a), substituting the blow-up coordinates into (2) and (5) shows directly (Appendix A,
equations (14)–(17)) that G̃(0; w̃) equals
gU (0) = Ũ − (2s1 x + x3 + x2 + 1),

gPT (0) = x2 (x + 1) − ṽ x2 (x + 2) − ṽ ,


gP (0) = x2 (x + 1) − ṽ (2s1 x + x2 + 4 − T̃ )ṽ + x2 (x + 2)T̃ − x2 D̃ − 2s1 x4 + 6s1 x3 + x5 − 4x3 ,
gPv (0) = (2T̃ − 4s1 x − 2x2 − 8)ṽ − x2 (2x + 3)T̃ + x2 D̃ + 4s1 x4 − 4s1 x3 + x4 + 8x3 + 4x2 .
The equation gPT (0) = 0 immediately forces ṽ ∈ {x2 (x + 1), x2 (x + 2)}. On ṽ = x2 (x + 1), both
∇gP (0) and ∇gPT (0) are scalar multiples of eṽ , so det Dw̃ G̃(0) = 0. On ṽ = ṽ0 := x2 (x+2), the term
T̃ cancels from gP (0) = (−x2 ) 10s1 x3 +2x5 +2x4 +8x2 −x2 D̃ = 0, uniquely determining
D̃ = D̃0 :=

2(5s1 x + x3 + x2 + 4); substituting into gPv (0) = x2 T̃ + D̃ − 12s1 x − 2x3 − 3x2 − 12 = 0 uniquely
determines T̃ = T̃0 := 2s1 x+x2 +4; and gU (0) = 0 uniquely determines Ũ = Ũ0 := 2s1 x+x3 +x2 +1.
Moreover, at w̃0 the Jacobian Dw̃ G̃(0; w̃0 ) is block-triangular in the ordering (Ũ , ṽ, D̃, T̃ ) with
diagonal pivots (1, x2 , x4 , x2 ) and odd permutation parity, giving det Dw̃ G̃(0; w̃0 ) = −x8 ̸= 0.
For (b), the combinatorial series D(z; x, s1 ), U (z), and T (z, v) all have positive radii of convergence in C (their coefficients are bounded above by the unweighted domino counts dn (1, 1) =
O((27/4)n ) [2] times max(1, x, s1 )2n , so their radii of convergence are bounded below by a positive
constant). Directly from the dominoes of size n ≤ 2, we have u1 = 1, u2 = 1 + xs1 (permutations 21
and 12), d1 = 2 (b̄, r̄), d2 = 4 + 2xs1 (2 upper-only, 2 lower-only, 2 mixed), and [z 1 ]T (z, v) = 2 + v
(the size-1 domino r̄ contributes both to A and to B1 ). Consequently, substituting v = x2 z + z 2 ṽ
into the combinatorial series gives T (z, x2 z + z 2 ṽ) = 1 + 2z + O(z 2 ), D(z) = 1 + 2z + d2 z 2 + O(z 3 ),
and U (z) = 1 + z + u2 z 2 + O(z 3 ), so the holomorphic two-variable function
H(z, ṽ) := z −4 PT z, x2 z + z 2 ṽ, T (z, x2 z + z 2 ṽ), D(z), U (z)


satisfies H(0, ṽ) = gPT (0) = x2 (x + 1) − ṽ x2 (x + 2) − ṽ . At (z, ṽ) = (0, ṽ0 ) we have H(0, ṽ0 ) = 0
and ∂ṽ H(0, ṽ0 ) = x2 ̸= 0, so by the 1-variable Analytic Implicit Function Theorem there exists
a unique holomorphic function ṽ1 (z) on a disc |z| < ε1 with ṽ1 (0) = ṽ0 and H(z, ṽ1 (z)) ≡ 0.
Setting v1 (z) := x2 z + z 2 ṽ1 (z) and differentiating P (z, v, T (z, v), D(z), U (z)) ≡ 0 in v at v =
v1 (z) forces Pv = 0 identically on |z| < ε1 . Hence the combinatorial quadruple w̃comb (z) :=
(ṽ1 (z), T̃comb (z), D̃comb (z), Ũcomb (z)) is holomorphic on |z| < ε1 and satisfies G̃(z; w̃comb (z)) ≡ 0
with ṽ1 (0) = ṽ0 . By part (a), the unique solution of G̃(0; w̃) = 0 with ṽ = ṽ0 is w̃0 , so necessarily
w̃comb (0) = w̃0 (also cross-checked directly against all 2,467 dominoes up to n = 6 in C02).
Next, because det Dw̃ G̃(0; w̃0 ) = −x8 ̸= 0, the 4-variable Analytic Implicit Function Theorem
guarantees a unique holomorphic solution w̃IFT (z) of G̃ = 0 near z = 0 with w̃IFT (0) = w̃0 ;
therefore w̃comb (z) ≡ w̃IFT (z) on a neighbourhood of 0.


11


(b) Certified rational Krawczyk continuation to zcert
Weighted domino generating function D(z; x; s1 )

(a) Exact (x; s1 ) Pareto frontier vs 1-lookahead floor
1-lookahead floor (N = 50 est.)
k = 3 (7;106 states, N = 50 est.)

13.09

k = 4 (48;683 states, N = 50 est.)
Exact-ℚ cert. k = 3: 13:06531

Upper bound ¸ ¢ ¹(x; s1 )

Exact-ℚ cert. k = 4: 13:06166

13.08

13.07

13.06

13.05
0.70

0.72

0.74

0.76

0.78

0.80

Internal point / run weight x (¸ = 1 + 1=x)

D(z; 34 ; 21
25 ) (66 Krawczyk boxes)
837
D(z; 149
200 ; 1000 ) (64 Krawczyk boxes)

1.8

Adaptive step ¢zj
10 −2
10 −3

1.6

10 −4
10 −5
10 −6

1.4

0.00

0.05

0.10

0.15

0.025

0.050

0.075

0.100

1.2

1.0
0.000

0.125

0.150

0.175

Series variable z 2 [0; zcert ]

Figure 3: (a) Pareto frontier of λ · µ(x, s1 ) against x (λ = 1 + 1/x), showing our (x, s1 ) infinitelookahead floor (N = 50 series estimate), the k = 3 (7,106-state) and k = 4 (48,683-state)
automata, and our two exact-Q Krawczyk-certified records (stars). (b) Certified rational Krawczyk
continuation of D(z; x, s1 ) across [0, zcert ] for both parameter pairs, with inset showing adaptive
step refinement ∆zj near the dominant singularity.
Finally, on each interval Ij = [zj−1 , zj ], the Krawczyk bound ∥I4 − Yj Dw̃ G̃(Ij , Bj )∥∞ < 1
implies non-singularity of Dw̃ G̃(z; w̃) throughout Ij × Bj and, by Banach’s contraction principle,
a unique solution w̃j (z) ∈ Bj (z) for every z ∈ Ij (extending holomorphically to a complex
neighbourhood of Ij by the Analytic Implicit Function Theorem). At every junction zj , the
point-Krawczyk box lies inside Bj (zj ) ∩ Bj+1 (zj ), forcing w̃j (zj ) = w̃j+1 (zj ) by uniqueness inside
each box; likewise w̃0 ∈ int(B1 (0)) forces w̃1 (0) = w̃0 . Gluing these local holomorphic branches
produces a single holomorphic function w̃Kr (z) on a connected open neighbourhood Ω ⊂ C of
[0, zcert ] agreeing with w̃comb (z) near 0. By the Identity Theorem for holomorphic functions, w̃Kr is
the analytic continuation of w̃comb across [0, zcert ]. Since dn (x, s1 ) ≥ 0 for all n ≥ 0, Pringsheim’s
theorem [10, Theorem IV.6] rules out any complex singularity of D(z; x, s1 ) of modulus ≤ zcert ,
proving ρ(D) > zcert and µ(x, s1 ) = 1/ρ(D) < 1/zcert .
Certificates C04 and C05 verify Proposition 3.5(b) in pure rational arithmetic (exact 1-variable
polynomial expansion along each affine segment to eliminate interval wrapping), yielding:
100,000
= 5.59941766 . . . (66 steps, exact µ∗ = 5.59932153 . . .),
17,859


40,000
837
µ 149
(64 steps, exact µ∗ = 5.57631007 . . .).
200 , 1000 < 7,173 = 5.57646731 . . .


µ 34 , 21
25 <

Figure 3(b) illustrates the certified continuation curves and adaptive step sizes ∆zj approaching
the square-root branch singularities.

4

Minimized Lookahead Shuffle Automata and Integer Certificates

Fix lookahead depth k ≥ 2 and rational weights (x, s1 ) ∈ Q2>0 . A crucial efficiency advantage of
our two-parameter (x, s1 ) weighting is that distinguishing singleton depth-1 internal runs from all
other internal runs requires zero additional automaton states beyond tracking the current k-letter
(k)
(k)
lookahead buffers u[1..k] ∈ WB (avoiding b1 b2 ) and ℓ[1..k] ∈ WR (avoiding r2 r1 ), the 9-state deficit
register (c0 , c1 ) ∈ {0, 1, 2}2 , and two single-bit run-continuation flags bin , rin ∈ {0, 1} (collapsed to 0
whenever u1 = b̄ or ℓ1 = r̄, respectively).
Specifically, when the blue tape reads u1 (with lookahead next letter u2 , where EOF is padded
with externals b̄, r̄):
12


Table 1: Summary of exact-Z Bellman certificates, exact-Q Krawczyk continuation certificates, and
certified upper bounds on gr(Av(1324)), compared with Brignall [6].
|Q|

Model

(x, s1 )

Exact λ zcert (steps)

Brignall k = 3 [6]
2,244 (0.8632, 0.8632) 2.15854
7
Ours k = 3 (Lean 4) 7,106
( 43 , 21
)
25
3
149
837
349
Ours k = 4 (Record) 48,683
( 200
, 1000
)
149
∞-floor (N =50 est.)

∞

(0.715, 0.8300)

—

µub

Certified λµub Exact λµ∗

17859
(66)
100000
7173
(64)
40000

6.10007
5.599418
5.576467

13.167248
13.065308
13.061659

13.167248
13.065084
13.061290

—

5.4420

—

≈ 13.0532

2.39860

• if u1 = b̄, the transition weight is τ0 = 1 and b′in = 0;
• if u1 ∈ {b1 , b2 } and bin = 1 (continuing an internal run), the weight is τ1 = 1/x and b′in = 1;
• if u1 = b1 , bin = 0, and u2 = b̄ (a singleton depth-1 run), the weight is τ3 = 1/(xs1 ) and b′in = 1;
• otherwise (starting any other internal run: u1 = b2 , or u1 = b1 with u2 = b1 ), the weight is
τ2 = 1/x2 and b′in = 1.
The red transition weights follow the identical symmetric rule using (ℓ1 , ℓ2 , rin ), and a red step is
admissible iff ℓ1 = r̄, or (ℓ1 = r1 ∧ c0 = 0), or (ℓ1 = r2 ∧ c0 = c1 = 0) (Proposition 2.4). Notice
that by Theorem 2.5, a red run starting with r1 followed by r2 sees ℓ2 = r2 ̸= r̄, so it immediately
receives τ2 = 1/x2 on r1 and τ1 = 1/x on r2 , matching its domino weight x2 · x = x3 exactly without
any retroactive correction. Thus, for every domino δ ∈ Dn and every valid shuffle w of (u(δ), ℓ(δ)),
the product of transition weights along the accepting path equals ω(δ; x, s1 )−1 identically.
Let L ∈ Z>0 be the least common denominator of {τ0 , τ1 , τ2 , τ3 , λ}, and set integer weights
wj := Lτj ∈ Z>0 and λint := Lλ ∈ Z>0 .
Theorem 4.1 (Scaled Integer Transfer Theorem). Let Q be the finite set of reachable states of the
minimized depth-k lookahead shuffle automaton, and let K : Q → Z>0 satisfy, for every q ∈ Q,
wB (q) max K δB (q, t) + 1ok (q) wR (q) max K δR (q, t) ≤ λint K(q).


t∈{0,1,2}

t∈{0,1,2}

(2)

(9)

(2)

Then for every domino δ ∈ Dn , the number of admissible shuffles of (wv (u(δ)), wv (ℓ(δ))) is at most
Kmax λn ω(δ; x, s1 ), where Kmax = maxQ K. Summing over δ ∈ Dn and invoking Proposition 2.2
yields
|Avn (1324)| ≤ Kmax λn dn (x, s1 ),

and hence

gr(Av(1324)) ≤ λ · µ(x, s1 ).

Proof. By induction on the remaining combined tape length m = |u| + |ℓ|, the scaled worst-case
weighted shuffle sum Fm (q) satisfies F0 (q) = 1 ≤ K(q) (since K(q) ≥ 1) and
m+1
Fm+1 (q) ≤ wB (q) max Fm (δB (q, t)) + 1ok (q) wR (q) max Fm (δR (q, t)) ≤ λm
int · λint K(q) = λint K(q),
t

t

Dividing by Ln and multiplying by ω(δ; x, s1 ) gives at most K(qinit ) λn ω(δ; x, s1 ) ≤

using (9).
Kmax λn ω(δ; x, s1 ) admissible shuffles per domino. Summing over all δ ∈ Dn , applying Proposition 2.2, and taking n-th roots concludes the proof.
Using Perron–Frobenius power iteration followed by exact 128-bit monotone integer Bellman
polishing K(q) ← ⌈(LHS(q))/λint ⌉, we obtain zero-slack exact integer certificates achieving the
theoretical lower bound λ = 1 + 1/x identically for both k = 3 and k = 4 (Table 1).
Combining Table 1 with Theorem 4.1 and Proposition 3.5 yields Theorem 1.1:
• For k = 3 (|Q| = 7,106, L = 63, integer weights {63, 84, 112, 100}, λint = 147, K ∈
700,000
[10,001, 399,856], 1,293 tight states): gr(Av(1324)) ≤ 73 · 100,000
17,859 = 53,577 < 13.065308.
• For k = 4 (|Q| = 48,683, L = 18,582,237, λint = 43,524,837, K ∈ [100,003, 8,147,765], 440 tight
40,000
13,960,000
states): gr(Av(1324)) ≤ 349
149 · 7,173 = 1,068,777 < 13.061659.
13


5

Exact Infinite-Lookahead Tightness and the (01)∞ ×(01)∞ Barrier

Can deeper lookahead (k ≥ 5) or higher witness depth (K ≥ 3) push the (x, s1 ) weighting family
below the CJS threshold 13.0020? We prove that within the (x, s1 ) weighting family, the answer is
strictly no, by constructing an explicit realizable family of 1324-avoiding permutations that enforces
an exact closed-form lower bound on λ(x, s1 ).
Theorem 5.1 (Exact Infinite-Lookahead Barrier for the (x, s1 ) Family). For any x, s1 > 0, let
(∞)
(∞)
(∞)
svalid (u(δ), ℓ(δ)) denote the number of shuffles of (wv (u(δ)), wv (ℓ(δ))) obeying the General
(p, q)-External Barrier Theorem (Theorem 2.3) for all p, q ≥ 1, and let spart (u(δ), ℓ(δ)) denote
the smaller count of shuffles w whose reconstructed permutation πw belongs to Av|δ| (1324) with
staircase-separated (Av(213), Av(132)) partition (U, L). Every shuffle-growth upper bound λ satis(K)
fying spart (u(δ), ℓ(δ)) ≤ Cλ|δ| ω(δ; x, s1 ) (and a fortiori every bound for svalid at any depth cutoff
K ≥ 1 and lookahead k ≥ 1) over all δ ∈ D must satisfy


λ ≥ max1 +

1
,
x

s

√ 
2 + 2
.
x s1

(10)

In particular, attaining λ = 1 + 1/x universally requires
√
(2 + 2) x
s1 ≥
.
(1 + x)2

(11)

Proof. First, for each n ≥ 4, set a := ⌊n/(1 + x)⌋ ≥ 2 and b := n − 1 − a ≥ 1, and consider the
n-point domino δa,b with a + 1 red points in x-positions {1, . . . , a + 1} arranged in increasing order
1, 2, . . . , a + 1 (avoiding 132, value word r̄r1a , domino weight xa+1 ) and b blue points in x-positions
{a + 2, . . . , n} arranged in decreasing order b, b − 1, . . . , 1 (avoiding 213, value word b̄b , domino
weight 1). Because U is decreasing (so no two blue points ascend) and every red point lies to the left
of every blue point, every binary interleaving of their values defines a permutation πw ∈ Avn (1324)
≥ a+b
with staircase-separated partition (U, L). This yields a+b+1
valid shuffles against domino
b
a
a+1
weight x . Since a/n → α := 1/(1 + x) as n → ∞, Stirling’s formula gives
 a+b 1/n
a
xa+1

x

1

−→ α−α (1 − α)−(1−α) x−α = (1 + x) x− 1+x x− 1+x = 1 +

1
,
x

forcing λ ≥ 1 + 1/x. Similarly, replacing the single red run by t descending blocks of r̄r2r (or
r̄r1r , r ≥ 2) of individual weight xr y (r) interleaved with b blue externals b̄b at the optimal ratio
−1
t(r + 1)/n → 1 + (xr y (r) )1/(r+1)
forces λ ≥ 1 + (xr y (r) )−1/(r+1) ; hence attaining λ = 1 + 1/x
universally requires y (r) ≥ x for every run weight other than s1 .
Second, fix m ≥ 1 and construct the explicit 4m-point domino δm with red points L on
x ∈ {1, . . . , 2m} and blue points U on x ∈ {2m + 1, . . . , 4m} arranged in m descending 2-point
ascending blocks each:
• In L, for j = 1, . . . , m (ordered bottom-to-top in relative y-value), place r̄(j) at x = 2(m − j) + 1
(j)
(1)
(2)
(m)
and r1 at x = 2(m − j) + 2, with relative y-order r̄(1) < r1 < r̄(2) < r1 < · · · < r̄(m) < r1 .
The relative permutation on L is (2m − 1, 2m, 2m − 3, 2m − 2, . . . , 1, 2) ∈ Av(132); each r̄(j) is
(j)
(∞)
an LR-minimum, and each r1 has unique SW LR-minimum r̄(j) (mR = 1), so wv (ℓ(δm )) =
(r̄r1 )m .
(i)

• In U , for i = 1, . . . , m (bottom-to-top), place b1 at x = 2m + 2(m − i) + 1 and b̄(i) at
(1)
(m)
x = 2m + 2(m − i) + 2, with relative y-order b1 < b̄(1) < · · · < b1 < b̄(m) . The relative
permutation on U is (2m − 1, 2m, . . . , 1, 2) ∈ Av(213); each b̄(i) is an RL-maximum, and each
(i)
(∞)
b1 has unique NE RL-maximum b̄(i) (mB = 1), so wv (u(δm )) = (b1 b̄)m .
14


We claim that every shuffle w of (b1 b̄)m and (r̄r1 )m avoiding the regular family b1 {b1 , r1 }∗ r1 (i.e.,
containing at least one b̄ or r̄ between every b1 and any subsequent r1 ) defines a permutation
πw ∈ Av4m (1324) with staircase-separated (Av(213), Av(132)) partition (U, L). Indeed, staircase
separation holds automatically because every x in L is smaller than every x in U . Suppose
(p1 , p2 , p3 , p4 ) were a 1324 occurrence in πw (x1 < x2 < x3 < x4 and y1 < y3 < y2 < y4 ). Since L
avoids 132, U avoids 213, and x(L) < x(U ), the colour split of (p1 , p2 , p3 , p4 ) cannot be (R, R, R, R),
(B, B, B, B), (R, R, R, B) (else (p1 , p2 , p3 ) is 132 in L), or (R, B, B, B) (else (p2 , p3 , p4 ) is 213 in
U ). Hence it must be (R, R, B, B) with p1 , p2 ∈ L ascending (x1 < x2 , y1 < y2 ) and p3 , p4 ∈ U
ascending (x3 < x4 , y3 < y4 ). By the descending 2-block layout, the only ascending pairs in L are
(j)
(i)
same-block pairs (r̄(j) , r1 ), and the only ascending pairs in U are same-block pairs (b1 , b̄(i) ). Thus
(i)
(j)
(i)
(j)
y(r̄(j) ) < y(b1 ) < y(r1 ) < y(b̄(i) ). Because b1 , b̄(i) are adjacent in u and r̄(j) , r1 are adjacent in
(i)
(j)
ℓ, no b̄ and no r̄ can lie strictly between y(b1 ) and y(r1 ), contradicting that w avoids b1 {b1 , r1 }∗ r1 .
(We note that this proves πw ∈ Av4m (1324) is realized by the valid domino partition (U, L), which
is all that is needed to lower-bound the domino-shuffle upper-bound framework; we do not claim
that δm is necessarily the greedy staircase of πw .)
Finally, for δm every internal run is a singleton depth-1 run, so ω(δm ; x, s1 ) = (xs1 )2m . Counting
b1 {b1 , r1 }∗ r1 -free shuffles of ((b1 b̄)m , (r̄r1 )m ) with weight W := 1/(xs1 ) on b1 , r1 and 1 on b̄, r̄ is
governed by the exact 8-state transfer matrix M8 (W ) over (c0 , i, j) ∈ {0, 1}3 , whose characteristic
polynomial (verified identically in C08) is
det(λI8 − M8 (W )) = λ4 λ4 − 4W λ2 + 2W 2 .


q
q
√
√
Its Perron–Frobenius eigenvalue is ρ01 (x, s1 ) = (2 + 2)W = (2 + 2)/(xs1 ), proving (10).
q
√
Setting (2 + 2)/(xs1 ) ≤ 1 + 1/x immediately yields (11).

Theorem 5.1 quantifies how closely our finite automata
√ approach the intrinsic limit of the (x, s1 )
weighting family: at x = 3/4, (11) forces s1 ≥ 12(2 + 2)/49 = 0.836134 . . . versus our certified
k = 3 choice 21/25 = 0.840; at x = 149/200, (11) forces s1 ≥ 0.835326 . . √
. versus our certified
k = 4 choice 837/1000 = 0.837. Numerically minimizing (1 + 1/x)µ(x, (2 + 2)x/(1 + x)2 ) using
50-term series extrapolation yields an empirical (x, s1 ) family floor of ≈ 13.0532 near x ≈ 0.715
(Figure 3(a)). Because the obstruction δm uses only depth-1 letters, breaking below 13.053—and
ultimately approaching the CJS threshold 13.0020—will require either coupling the value-interleaving
automaton with horizontal (x-coordinate) constraints or introducing weights sensitive to multi-run
motifs beyond isolated internal runs.

6

Zero-Float Verification, Adversarial Testing, and Lean 4.36.0
Formalization

To ensure complete transparency regarding which links of the proof chain are formally kernel-verified
in Lean 4.36.0, which are certified by pure-stdlib zero-float Python arithmetic, and which rest on
human-verified proofs in Sections 2–3, Table 2 summarizes our three-layer verification architecture.
(1) Pure-stdlib zero-float Python verifier (src/verify_zero_float.py, C00–C09): Passes
an AST zero-float self-audit (C00: zero float literals, zero float() calls, zero floating-point
imports) and verifies all ten exact certificates C00–C09 in pure int/Fraction arithmetic
in ≈ 42 s. A 12-test adversarial pytest -v -W error suite (tests/test_adversarial.py)
additionally verifies red negative controls (a 1324-containing plot violating Theorem 2.3, a
213-containing blue cell violating Theorem 2.5, tampered polynomial coefficients, broken
Krawczyk junctions, and −1 perturbations on tight Bellman weights).
(2) Standalone Init-only Lean 4.36.0 formalization (BarrierTheory.lean, CertK3.lean,
AuditAxioms.lean in lean/): Compiles with -DwarningAsError=true using zero Mathlib,
15


Table 2: Exact verification boundary across Lean 4.36.0, zero-float stdlib Python (C00–C09), and
human-checked proofs.
Proof component

Verification layer

Artifact / reference

(2)
Injectivity & depth preservation (π 7→ (δ, wv ))

Human proof
Lean 4.36.0 + C01 (3,401 perms)
Lean 4.36.0 + C01 (3,401 perms)
Lean 4.36.0 (0 Classical.choice)
Lean 4.36.0 (by decide) + C06
Zero-float Z (C07)
Human proof + C02 (2,467 dom.)
Human proof + Zero-float (C03)
Zero-float Q (C04–C05) + Prop. 3.5
Lean 4.36.0 (0 axioms) + C08–C09

Prop. 2.2 (& [2, 6])
BarrierTheory.lean
BarrierTheory.lean
BarrierTheory.lean
CertK3.lean
verify_zero_float.py
Lem. 3.2–3.3, Thm. 3.4
Prop. 3.5, App. A
krawczyk_*.json
BarrierTheory.lean

General (p, q)-External Barrier (all p, q ≥ 1)
Internal-Run Depth Monotonicity (blue & red)
Scaled Integer Transfer Theorem (all n ≥ 0)
k = 3 automaton (7,106 states, λ = 7/3)
k = 4 automaton (48,683 states, λ = 349/149)
Arch-system derivation of (2)–(5)
Closed-form P & z = 0 blow-up (det = −x8 )
Krawczyk continuation on [0, zcert ] + Pringsheim
Barrier charpoly & final rational product bounds

zero sorryAx, and zero native_decide. BarrierTheory.lean formalizes Theorems 2.3, 2.5,
and 4.1 in full generality alongside exact rational barrier and product inequalities. CertK3.lean
encodes the exact k = 3 transition rules directly from the mathematical definitions (no
external transition table) and verifies via binary divide-and-conquer kernel reduction (by
decide, depth 10) that all 441 initial states are positive, exactly 7,106 reachable states have
K(q) ≥ 1, the reachable set is forward-closed, and every reachable state satisfies (9) with
λint = 147, concluding worstK3(n, q) ≤ 147n K(q) for all n ≥ 0. All 10 automaton, certificate,
and rational bound theorems depend solely on [propext, Quot.sound] or no axioms at all,
while the 3 combinatorial structural theorems depend solely on the standard Lean 4 core
axioms [propext, Classical.choice, Quot.sound].
Reproducibility and Code Availability. All source code, zero-float certificates, adversarial
tests, figure scripts, and standalone Lean 4.36.0 proofs are archived under the MIT licence at
https://github.com/lluiseriksson/av1324-barrier-bound.

A

Elementary Elimination to the Catalytic Polynomial P and
Universal z = 0 Blow-Up

This appendix provides the self-contained algebraic derivation of (5) from (3)–(6) and the explicit
z = 0 reduction of G̃ used in Proposition 3.5, enabling direct verification of the entire catalytic
system from the manuscript alone.

A.1

Direct Elimination of LA , LB1 , LB2 , B1 , B2 , A

Recall ∆ := s1 − x, MT := 1 − xzT , MU := 1 − xzU , Φ0 := xz (MT MU )−1 − 1 , Φ := Φ0 + ∆xz 2 ,
and κ := 1 − z − Φ = Nκ /(MT MU ), where


Nκ = MT MU 1 − z + xz − ∆xz 2 − xz.


Solving the linear lower-only system (3) directly yields the common denominator ∆LA := v − vz(1 +
x + v + ∆xz) − x2 z and the exact closed forms
LB1 =

NLB1
∆LA

,

LB2 =

xz NLB1
(1 − xz)∆LA

,

LA + v(LB1 + LB2 ) =

NLtot
,
∆LA

(12)

where NLB1 := z v − xz(v + x)U and NLtot := v − ∆LA − xz(v + x)U = z v(1 + x + v + ∆xz) + x2 −

x(v + x)U . Notably, the denominator factor (1 − xz) present in LA and LB2 separately cancels
identically in the dirty-projection sum LA + v(LB1 + LB2 ) = tot(pL ) − 1.


16


Now rewrite (6) by collecting all terms containing A on the left:
x2 z 
− xs1 zB1 − x2 zB2
v


 1

x
− 1 + zT + xz 1 +
− 1 − xzU + U Φ0 − ∆xz 2 T LA = 0.
D−
v
MU


A κ − xz −

(13)

Three elementary cancellations eliminate all four spurious factors (1 − xz), MU , ∆LA , and Nκ−xz
prior to clearing denominators:
(1) Exact cancellation of x2 zB2 and Nκ−xz : Substituting A = T − v(B1 + B2 ) into the first line
of (13), the two x2 zB2 terms cancel identically:


−vB2 κ − xz −


x2 z 
− x2 zB2 = −v(κ − xz)B2 = −v xzB1 + ∆xz 2 T LB2 ,
v

where the second equality uses (4) directly without dividing by κ − xz. Combining all B1
terms then gives


−v κ − xz −


x2 z 
− xs1 z − vxz B1 = −(vκ + ∆xz)B1
v

= −vzT (1 + ∆xzLB1 ) −

∆xz 2 T (1 + ∆xzLB1 )
,
κ

using κB1 = zT (1 + ∆xzLB1 ) from (4).
(2) Exact cancellation of MU = 1 − xzU : Separating κ = 1 − z − ∆xz 2 − Φ0 in T κ and pairing
−T Φ0 with the two U -terms in (13) yields
−T Φ0 −

 1

MU


−1−xzU +U Φ0 = 1+xzT +

xz(U − T ) − MT
1
x2 z 2 T 2
= 1+xzT −
= −
,
MT MU
MT
MT

since xz(U − T ) − (1 − xzT ) = −(1 − xzU ) = −MU .
Grouping the three ∆xz 2 T -terms from step (1) and (13) gives
(3) Exact cancellation of (1 − xz):

2
−∆xz T vLB1 + vLB2 + LA = −∆xz 2 T NLtot /∆LA by (12).
Substituting steps (1)–(3) into (13) and clearing the denominator vMT Nκ ∆LA directly yields (5):


P (z, v, T, D, U ) = Nκ ∆LA MT vT (1 − 2z − xz − vz − ∆xz 2 ) − x2 zT
− v + xz(v + x)D − vx2 z 2 T 2


− ∆xvz 2 T MT Nκ NLtot + MT MU ∆LA + ∆xzNLB1


.

In particular, the coefficient of D in P factors completely as
A1 (z, v, T, U ) = xz(v + x) MT ∆LA Nκ .
Clearing the denominators in the primitive integer scaling gives 163,840,000 · P ∈ Z[z, v, T, D, U ]
at (3/4, 21/25) (262 nonzero terms) and 3.2 × 1021 · P ∈ Z[z, v, T, D, U ] at (149/200, 837/1000),
matching the polynomials verified in certificates C03–C05 identically.

17


A.2

Explicit z = 0 Blow-Up Expansion

Under the blow-up substitution of Proposition 3.5, v = x2 z + z 2 ṽ, T = 1 + 2z + z 2 T̃ , D =
1 + 2z + (4 + 2xs1 )z 2 + z3 D̃, and U = 1 + z + (1 + xs1 )z 2 + z 3 Ũ , one reads off directly from (5) that
∆LA = z 2 ṽ − x2 (x + 1) + O(z 3 ), Nκ = 1 − (1 + x)z + O(z 2 ), MT = 1 − xz + O(z 2 ), and the four
blow-up components have exact vanishing orders (z 3 , z 6 , z 4 , z 4 ) with leading coefficients at z = 0:
gU (0) = Ũ − 2s1 x + x3 + x2 + 1 ,

(14)


gP (0) = x2 (x + 1) − ṽ (2s1 x + x2 + 4 − T̃ )ṽ + x2 (x + 2)T̃


− x2 D̃ − 2s1 x4 + 6s1 x3 + x5 − 4x3 ,
gPT (0) = x2 (x + 1) − ṽ x2 (x + 2) − ṽ ,


(15)
(16)

gPv (0) = (2T̃ − 4s1 x − 2x2 − 8)ṽ − x2 (2x + 3)T̃ + x2 D̃
+ 4s1 x4 − 4s1 x3 + x4 + 8x3 + 4x2 .

(17)

Evaluating the 4 × 4 Jacobian Dw̃ G̃(0; w̃0 ) at w̃0 (x, s1 ) from (7) in the column order (ṽ, T̃ , D̃, Ũ )
yields


0 0 0 1
0


0 x4 0


Dw̃ G̃ 0; w̃0 =  2
det Dw̃ G̃ 0; w̃0 = −x8 ,
,
x
0 0 0
0 x2 x2 0
completing the proof of (8) for every x, s1 > 0.

References
[1] R. Arratia, On the Stanley–Wilf conjecture for the number of permutations avoiding a given
pattern, Electron. J. Combin. 6 (1999), Note N1.
[2] D. Bevan, R. Brignall, A. Elvey Price, and J. Pantone, A structural characterisation of
Av(1324) and new bounds on its growth rate, European J. Combin. 88 (2020), 103115.
[3] M. Bóna, A new upper bound for 1324-avoiding permutations, Combin. Probab. Comput. 23
(2014), 717–724.
[4] M. Bóna, A new record for 1324-avoiding permutations, Sém. Lothar. Combin. 73 (2015),
Art. B73a.
[5] M. Bousquet-Mélou and A. Jehanne, Polynomial equations with one catalytic variable,
algebraic series and map enumeration, J. Combin. Theory Ser. B 96 (2006), 623–672.
[6] R. Brignall, Shuffle automata and the growth of 1324-avoiding permutations, preprint,
arXiv:2610.02535v1, October 2026.
[7] A. Claesson, V. Jelínek, and E. Steingrímsson, Upper bounds for the Stanley–Wilf limit of
1324 and other layered patterns, J. Combin. Theory Ser. A 119 (2012), 1680–1691.
[8] A. Claesson, S. Linusson, H. Ulfarsson, and E. Verkama, Inversion monotonicity in subclasses
of the 1324-avoiders, preprint, arXiv:2604.01143, 2026.
[9] A. R. Conway, A. J. Guttmann, and P. Zinn-Justin, 1324-avoiding permutations revisited,
Adv. in Appl. Math. 96 (2018), 312–333.
[10] P. Flajolet and R. Sedgewick, Analytic Combinatorics, Cambridge University Press, 2009.

18


[11] S. Linusson and E. Verkama, Enumerating 1324-avoiders with few inversions, Electron. J.
Combin. 32(3) (2025), Paper No. 3.44.
[12] A. Marcus and G. Tardos, Excluded permutation matrices and the Stanley–Wilf conjecture, J.
Combin. Theory Ser. A 107 (2004), 153–160.
[13] C. C. Norton, A new lower bound for the growth rate of Av(1324), preprint
arXiv:2608.20292v3 (2026).
[14] T. Tao et al., Optimization Problems: Problem 30a (Stanley–Wilf limit of 1324), GitHub
repository teorth/optimizationproblems (problems/30a.md), accessed December 2026.

19
