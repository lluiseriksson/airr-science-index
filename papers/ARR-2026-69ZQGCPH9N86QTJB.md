# A Lean formalization of Kurz’s two inverse power bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-69ZQGCPH9N86QTJB/](https://airr.science/papers/ARR-2026-69ZQGCPH9N86QTJB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-69ZQGCPH9N86QTJB/ARR-2026-69ZQGCPH9N86QTJB-v1.pdf](https://airr.science/papers/ARR-2026-69ZQGCPH9N86QTJB/ARR-2026-69ZQGCPH9N86QTJB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-69ZQGCPH9N86QTJB` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** David Díaz Merino
- **Subjects:** Game theory, Combinatorics, Formalized mathematics
- **Keywords:** inverse power indices, Shapley-Shubik index, Banzhaf index, simple voting games, Kurz conjecture, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.72/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202669zqgcph9n86qtjb.v1](https://n2t.net/ark:/77985/a1arr202669zqgcph9n86qtjb.v1)

## How to Cite

> David Díaz Merino (2026). A Lean formalization of Kurz’s two inverse power bounds. AIRR.SCIENCE, ARR-2026-69ZQGCPH9N86QTJB (v1). https://airr.science/papers/ARR-2026-69ZQGCPH9N86QTJB/

```bibtex
@article{arr_2026_69zqgcph9n86qtjb,
  author  = {David Díaz Merino},
  title   = {{A Lean formalization of Kurz’s two inverse power bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-69ZQGCPH9N86QTJB (v1)},
  url     = {https://airr.science/papers/ARR-2026-69ZQGCPH9N86QTJB/},
}
```

## Abstract

We formalize in Lean 4 the two lower bounds in Conjecture 1 of Sascha Kurz for the target power distribution (3/4, 1/4, 0, …). Zixuan He previously obtained the exact minima for both indices. Our Shapley–Shubik proof uses a three-line comparison for biased probabilities of monotone Boolean events and integration against quadratic test functions. Our Banzhaf proof uses a two-piece bound on the edge boundary of a discrete cube, followed by integer rounding. The joint theorem covers all finite simple games with at least two voters. We also formalize Shapley–Shubik attainment for every size from three onward. The appendix contains the complete Lean source.

## Full Text

Inverse power indices

David Díaz Merino

MATHEMATICAL FORMALIZATION / VOTING POWER

A Lean formalization of Kurz’s two
inverse power bounds
David Díaz Merino

17 December 2026

Abstract. We formalize in Lean 4 the two lower bounds in Conjecture 1 of Sascha Kurz for the
target power distribution ( 34 , 14 , 0, …). Zixuan He previously obtained the exact minima for both
indices. Our Shapley–Shubik proof uses a three-line comparison for biased probabilities of monotone
Boolean events and integration against quadratic test functions. Our Banzhaf proof uses a two-piece
bound on the edge boundary of a discrete cube, followed by integer rounding. The joint theorem
covers all finite simple games with at least two voters. We also formalize Shapley–Shubik attainment
for every size from three onward. The appendix contains the complete Lean source.

1. Scope and prior work
Kurz [1] proposed two bounds on the sum of absolute errors when a voting system is designed to give
three quarters of its power to one voter and one quarter to another. Alon and Edelman [2] and Kurz [3]
studied bounds when power concentrates on a few coordinates.
On 13 December 2026, He [4], Theorem 1, reported both exact minima. We found that paper in a
subsequent literature check after building the proofs here. We make no priority claim for the bounds.
Our contribution is a machine-checked derivation with an alternative proof of the moment estimate in
Section 3 and a direct arithmetic certificate for the finite Banzhaf ratios. He uses relative entropy in the
first argument and an optimization on dyadic grids in the second. Both approaches use the same two
distinguished coordinates. We do not address Conjecture 2.

2. Games and the common target
A simple game is an increasing Boolean function on 𝑛 ≥ 2 bits, zero on the empty ballot and one on the
full ballot. An edge that changes the outcome is a swing. Banzhaf shares divide swing counts by their
total. In Shapley–Shubik, a voter gets the fraction of all permutations in which their arrival changes the
outcome. Both share vectors sum to one.
Let 𝐴, 𝐵 be the first two shares under either index and 𝐶 = 1 − 𝐴 − 𝐵 the remaining mass. The common
error is
3
1
𝐸 = |𝐴 − | + |𝐵 − | + 𝐶.
4
4
It is at least twice each of 𝐶, 34 − 𝐴 and 14 − 𝐵, since total deficits equal total surpluses. In Lean the games
are represented by four truth tables obtained by fixing the first two bits. This representation imposes no
symmetry or weighting assumption.

Lean 4.37.0

17 December 2026

1 / 23


Inverse power indices

David Díaz Merino

3. Quadratic comparison for voting rules
Let 𝐹 (𝑝) denote the probability of approval under independent yes votes of common probability 𝑝. For
an increasing event, this curve has the following comparison property. The proof uses only induction on
the number of bits.

Lemma 1. Propagation of a quadratic lower bound
For 0 ≤ 𝑎, 𝑐 ≤ 1 and 0 ≤ 𝑏 ≤ 2, define
𝑄(𝑝) = 𝑎(1 − 𝑝)2 + 𝑏𝑝(1 − 𝑝) + 𝑐𝑝2 .
If 0 < 𝑝 ≤ 𝑟 < 1 and 𝐹 (𝑝) ≥ 𝑄(𝑝), then 𝐹 (𝑟) ≥ 𝑄(𝑟). A strict inequality at 𝑝 propagates strictly.
Consequently, 𝐹 (𝑟) ≤ 𝑄(𝑟) also implies 𝐹 (𝑝) ≤ 𝑄(𝑝).

Proof

1−𝑟
Put 𝑢 = 𝑝𝑟 and 𝑣 = 1−𝑝
. Thus 𝑢 ≥ 1 ≥ 𝑣 > 0. Consider the increasing piecewise affine function 𝐺 given
by the minimum of three lines

𝐿(𝑥) = 𝑢2 𝑥,

𝑀 (𝑥) = 𝑢𝑣𝑥 + 𝑟(1 − 𝑣), 𝐻(𝑥) = 1 − 𝑣2 (1 − 𝑥).

We first show 𝐹 (𝑟) ≥ 𝐺(𝐹 (𝑝)). This holds for constant functions. Splitting on one vote gives two smaller
increasing rules with approval probabilities 𝑥 ≤ 𝑦 at bias 𝑝. Put 𝑧 = (1 − 𝑝)𝑥 + 𝑝𝑦. By the inductive
bounds at bias 𝑟 it suffices to show
(1 − 𝑟)𝐺(𝑥) + 𝑟𝐺(𝑦) ≥ 𝐺(𝑧).
As the slopes decrease, the minimizing lines occur in order 𝐿, 𝑀 , 𝐻. If the same line works at both
endpoints, the inequality follows from 𝑟 ≥ 𝑝 and 𝑦 ≥ 𝑥. There are three remaining cases.
Lines L and M. The left side becomes 𝑣𝐿(𝑧) + (1 − 𝑣)𝑟2 . As a function of 𝑧, this line passes through the
intersection of 𝐿 and 𝑀 at 𝑧 = 𝑝2 and has slope 𝑢2 𝑣 between 𝑢𝑣 and 𝑢2 . It dominates the minimum of
those lines.
Lines M and H. The left side is a line of slope 𝑢𝑣2 in 𝑧 passing through the common point of 𝑀 and 𝐻
at 𝑧 = 1 − (1 − 𝑝)2 . Again its slope lies between theirs.
Lines L and H. Subtracting 𝑀 (𝑧) from the left side gives
𝑢𝑣(𝑢 − 𝑣)((1 − 𝑝)2 𝑥 + 𝑝2 (1 − 𝑦)) ≥ 0.
Finally, each line evaluated at 𝑄(𝑝) is at least 𝑄(𝑟). For the middle line the difference equals
(𝑢 − 𝑣)(𝑎𝑣(1 − 𝑝)2 + (1 − 𝑐)𝑢𝑝2 ).
For 𝐿, expand both quadratics and use 𝑢 ≥ 𝑣. For 𝐻, apply the same comparison to the complement,
whose coefficients are 1 − 𝑎, 2 − 𝑏, 1 − 𝑐. All slopes are positive, proving also the strict implication. □

Lean 4.37.0

17 December 2026

2 / 23


Inverse power indices

David Díaz Merino

4. A moment bound for Shapley–Shubik
For an approval probability 𝐹 , write
1

1

𝑙(𝐹 ) = ∫ (1 − 𝑝)𝐹 (𝑝) d𝑝, 𝑟(𝐹 ) = ∫ 𝑝𝐹 (𝑝) d𝑝.
0

0

Lemma 2. Three alternatives
With 𝑙 = 𝑙(𝐹 ) and 𝑟 = 𝑟(𝐹 ), at least one of the following holds.
1
𝑟−𝑙≥ ,
6

1
1
3𝑙 ≤ 𝑟, 3( − 𝑟) ≤ − 𝑙.
2
2

This is equivalent to the moment bound in equation (3) of He [4], since the mean of 𝐹 is 𝑙 + 𝑟 and its
signed moment is 𝑟 − 𝑙. We derive it directly from Lemma 1.

Proof

Suppose 𝐹 ( 12 ) ≤ 12 . For a linear weight with positive slope, choose a comparison quadratic agreeing with
𝐹 where the weight vanishes. Lemma 1 bounds 𝐹 above by the quadratic to the left of the root, and below
to the right. Multiplication by the weight gives a lower bound for the integral on both sides.
Case 1. If 𝐹 ( 12 ) ≥ 14 , compare with
1
𝑝2 + (4𝐹 ( ) − 1)𝑝(1 − 𝑝).
2
Its integral against 2𝑝 − 1 is 16 , since the term containing 𝑝(1 − 𝑝) integrates to zero by reflection. Thus
𝑟 − 𝑙 ≥ 16 .
Case 2. If 𝐹 ( 12 ) < 14 and 𝐹 ( 23 ) ≥ 49 , use 4𝐹 ( 12 )𝑝2 on [0, 23 ], then 𝑝2 on [ 23 , 1]. The second comparison
propagates from 23 , where the weight is already positive. Against 2𝑝 − 1 the first integral vanishes and
the second is 16 .
9
3
2
Case 3. In the remaining regime 𝐹 ( 23 ) < 49 , suppose 𝐹 ( 34 ) ≤ 16
. Compare with ( 16
9 )𝐹 ( 4 )𝑝 . Its integral
against 4𝑝 − 3 is zero, giving 𝑟 − 3𝑙 ≥ 0.
16𝐹 ( 3 )−9

4
Case 4. Otherwise let 𝑑 =
, so 0 < 𝑑 ≤ 1. Use 𝑝2 up to 23 and 𝑝2 + 𝑑(1 − 𝑝2 ) thereafter. For the
7
first interval the upper bound at 23 propagates backwards. On the second interval the quadratic agrees
with 𝐹 at 34 . The weighted lower bound is

1

1

𝑟 − 3𝑙 ≥ ∫ (4𝑝 − 3)𝑝2 d𝑝 + 𝑑 ∫ (4𝑝 − 3)(1 − 𝑝2 ) d𝑝 =
0

2
3

𝑑
.
81

If 𝐹 ( 12 ) > 12 , use 1 − 𝐹 (1 − 𝑝). This is the approval probability of the increasing dual rule. Its moments
are 12 − 𝑟 and 12 − 𝑙, so the second alternative for the dual gives the third for the original rule.
□
All cases use quadratics within the coefficient ranges of Lemma 1. In particular, 𝑟 − 𝑙 ≥ 0 always follows,
since 𝑙 ≥ 0 and 𝑟 ≤ 12 .

Lean 4.37.0

17 December 2026

3 / 23


Inverse power indices

David Díaz Merino

5. From biased votes to pivotal orders
Theorem 1. Shapley–Shubik

For every simple game with 𝑛 ≥ 2, the Shapley–Shubik error 𝐸 is at least 13 . For every 𝑛 ≥ 3 the bound
is attained.

Proof
A voter with a swing coalition of size 𝑎 and 𝑏 = 𝑛 − 1 − 𝑎 remaining voters is pivotal in 𝑎!𝑏! orders with
precisely that preceding coalition. The share is the integral of the change in approval probability when
the vote is switched from no to yes, because
1

∫ 𝑝𝑎 (1 − 𝑝)𝑏 d𝑝 =
0

𝑎!𝑏!
.
(𝑎 + 𝑏 + 1)!

This follows by induction on 𝑏 using 1 − 𝑝 to reduce the integral to a difference of two integrals. In the
formal proof, summing the marginal contributions yields the derivative of the full approval probability.
Integration gives the full ballot value minus the empty ballot value, namely one.
Let 𝑃00 , 𝑃10 , 𝑃01 , 𝑃11 be the approval probabilities over the other voters after fixing the first two votes as
indicated. Set
𝐹 (𝑝) = 1 − 𝑃10 (1 − 𝑝),
𝑤 = 𝑙(𝑃00 ) +

𝐺(𝑝) = 𝑃01 (𝑝),

1
− 𝑟(𝑃11 ) ≥ 0.
2

Conditioning on the other distinguished vote, then changing variables in the 𝑃10 terms, gives the exact
identities
𝐴 = 1 − 𝑟(𝐹 ) − 𝑟(𝐺) − 𝑤, 𝐵 = 𝑙(𝐹 ) + 𝑙(𝐺) − 𝑤.
The remaining share is the sum of the two differences 𝑟 − 𝑙 plus 2𝑤. If 𝐶 ≥ 16 , the claim follows from
𝐸 ≥ 2𝐶. Otherwise each difference is below 16 . If either curve satisfies the third alternative of Lemma 2,
5
7
its 𝑟 − 𝑙 is at least 2( 12 − 𝑟). Thus 𝑟 > 12
, giving 𝐴 < 12
and 𝐸 > 13 . In the remaining case both curves
1
satisfy 3𝑙 ≤ 𝑟, which gives 𝐶 ≥ 2𝐵 and 𝐵 < 12 . Again 𝐸 > 13 .
For attainment take quota 2 and weights 2, 1, 1, with every further weight zero. The first voter is pivotal
in four of the six relative orders. The other two active voters each decide once. Thus
2 3
1 1
1
1
𝐸 =| − |+| − |+ = .
3 4
6 4
6
3
Additional zero weights leave those relative orders uniform. The Lean theorem Kurz.Game.sharp verifies
attainment for all such sizes.
□
For two voters the lower bound is valid but loose. The possible vectors are the two dictatorships and the
equal split, so the minimum error is 12 .

Lean 4.37.0

17 December 2026

4 / 23


Inverse power indices

David Díaz Merino

6. A discrete boundary certificate
Theorem 2. Normalized Banzhaf

Put 𝑗 = ⌈ 𝑛2 ⌉. Start with (𝑘1 , ℓ1 ) = (1, 2) and (𝑘2 , ℓ2 ) = (2, 5). For subsequent odd indices replace (𝑘, ℓ) by
(8𝑘 − 1, 8ℓ − 2), and for subsequent even indices by (2𝑘, 2ℓ + 3). For every simple game the normalized
𝑘
Banzhaf error satisfies 𝐸 ≥ ℓ 𝑗 .
𝑗

The proof below establishes the lower bound. For optimal weighted constructions see He [4], Theorem
1. The formal proof does not require the exact minimizers.

6.1. The cube profile

Set 𝑚 = 𝑛 − 2 and 𝑁 = 2𝑚 . For a subset of 𝑥 vertices of the 𝑚-cube, the number of edges leaving it is
at least 𝑇𝑚 (𝑥), where 𝑇0 = 0 and for 𝑚 > 0
𝑇𝑚 (𝑥) = 𝑧 + 𝑇𝑚−1 (𝑧), 𝑧 = min(𝑥, 𝑁 − 𝑥).
This is the classical binary edge bound [5]. We give the induction used in Lean. For 𝑎 + 𝑏 ≤ 𝑁 ,
𝑇𝑚 (𝑎 + 𝑏) + 2 min(𝑎, 𝑏) ≤ 𝑇𝑚 (𝑎) + 𝑇𝑚 (𝑏).
Assume 𝑎 ≤ 𝑏. The zero-dimensional case is direct. When 𝑎 + 𝑏 ≤ 𝑁2 , expand and use the same pair one
dimension lower. When 𝑏 ≤ 𝑁2 < 𝑎 + 𝑏, apply induction to 𝑁2 − 𝑎, 𝑁2 − 𝑏 and use symmetry. For 𝑏 >
𝑁
𝑁
2 use 𝑎, 𝑏 − 2 . This proves the inequality. A slice decomposition with sizes 𝑎, 𝑏 has at least |𝑎 − 𝑏|
crossing edges. The inequality, or its reflected form if 𝑎 + 𝑏 > 𝑁 , gives the boundary claim by induction.
Substituting 𝑏, 𝑁 − 𝑎 for 𝑏 ≤ 𝑎 also gives 𝑇𝑚 (𝑎 − 𝑏) ≤ 𝑇𝑚 (𝑎) + 𝑇𝑚 (𝑏).

6.2. The two-piece estimate
For 0 ≤ 𝑦 ≤ 𝑁2 we claim

15𝑇𝑚 (𝑦) ≥ min(60𝑦 − 2𝑁 , 7𝑁 ).
First, two recurrence levels give 𝑇𝑚 (𝑥) ≥ min(2𝑥, 𝑁2 , 2(𝑁 − 𝑥)). The auxiliary inequality
15𝑇𝑚 (𝑥) ≥ min(45𝑥 − 𝑁 , 11𝑁 − 15𝑥)
follows from this for 𝑥 ≥ 𝑁4 . Below 𝑁4 , apply the auxiliary inequality two dimensions lower at 𝑁4 − 𝑥,
using 𝑇𝑚 (𝑥) = 2𝑥 + 𝑇𝑚−2 ( 𝑁4 − 𝑥).
For the main estimate 𝑦 ≤ 𝑁8 gives 𝑇𝑚 (𝑦) ≥ 3𝑦, and 𝑦 ≥ 𝑁4 follows from the two-level bound. On the
intervening interval use
𝑇𝑚 (𝑦) = 𝑦 +

𝑁
𝑁
+ 𝑇𝑚−3 (𝑦 − )
4
8

and apply the auxiliary inequality to the last term. Dimensions below three are checked directly.

Lean 4.37.0

17 December 2026

5 / 23


Inverse power indices

David Díaz Merino

7. Finite ratios and the four slices
7.1. Rounding the estimate
Write 𝑘 = 𝑘𝑗 and ℓ = ℓ𝑗 . For 𝑁 > 1, induction on the recurrence gives the following possibilities with 𝑝
a nonnegative integer and 𝑒 ∈ {1, 2}.
Case
I
II

𝑁
(30𝑝 + 2)𝑒
(30𝑝 + 8)𝑒

𝑘
28𝑝 + 2
56𝑝 + 15

ℓ
74𝑝 + 5
148𝑝 + 38

For 0 ≤ 𝑦 ≤ 𝑁2 take 𝑢 = 𝑇𝑚 (𝑦). The estimate in Section 6 implies at least one of
𝑘(2𝑁 + 𝑢) ≤ 2ℓ𝑢,

2𝑘(2𝑁 + 𝑢) + 4ℓ𝑦 ≤ ℓ(2𝑁 + 𝑢).

In case I the first inequality follows if 𝑢 ≥ (14𝑝 + 1)𝑒. Otherwise the integer bound from Section 6 gives
20𝑦 + 4𝑒 ≤ 3𝑁 and 4𝑦 ≤ 𝑢 + 4𝑝𝑒 by considering 𝑒 = 1, 2. Substitution gives the second inequality. In
case II use the threshold (14𝑝 + 4)𝑒. Below it the corresponding inequalities are 2𝑦 ≤ (9𝑝 + 2)𝑒 and 4𝑦 ≤
𝑢 + (4𝑝 + 1)𝑒. The arithmetic is formalized in Kurz.scalar.

7.2. From the cube to the error
Let 𝑎, 𝑏, 𝑐, 𝑑 be the numbers of winning ballots for the four slices in order 00, 10, 01, 11. Set 𝑠 = 𝑑 − 𝑎,
𝑡 = 𝑏 − 𝑐. The first two swing counts are 𝑠 + 𝑡, 𝑠 − 𝑡. Let 𝐻 count the remaining swings, so the total is
𝐷 = 2𝑠 + 𝐻. The four boundaries and the difference inequality give
𝐻 ≥ 𝑇𝑚 (𝑠) + 𝑇𝑚 (|𝑡|).
For 𝑁 = 1 the minimum is 12 . If 𝑡 < 0 then 𝐴 ≤ 12 , which suffices. For 𝑁 > 1 and 𝑠 ≤ 2𝐻, we have 2 𝐻
𝐷 ≥
2
𝑘
𝑠
≥
.
Otherwise
𝑇
(𝑠)
<
,
so
the
two-level
bound
forces
𝑇
(𝑠)
≥
2(𝑁
−
𝑠).
Take
𝑦
=
min(𝑡,
𝑁
−
𝑚
𝑚
5
ℓ
2
𝑡) and 𝑢 = 𝑇𝑚 (𝑦) = 𝑇𝑚 (𝑡). Now 𝐷 ≥ 2𝑁 + 𝑢.
𝑢
𝑘
In the first rounding alternative, 𝐸 ≥ 2 𝐻
𝐷 ≥ 2 2𝑁+𝑢 ≥ ℓ , since 𝑠 ≤ 𝑁 and 𝐻 ≥ 𝑢. In the second,

𝑘
1
2𝑦
1 2𝑦
≤ −
≤ − .
ℓ
2 2𝑁 + 𝑢
2
𝐷
𝑦
𝑦
𝑠+𝑡
1
If 𝑦 = 𝑁 − 𝑡, then 𝐵 = 𝑠−𝑡
𝐷 ≤ 𝐷 . If 𝑦 = 𝑡, then 𝐴 = 𝐷 ≤ 2 + 𝐷 . In either case the deficit bounds of
Section 2 yield the result.
□

Lean 4.37.0

17 December 2026

6 / 23


Inverse power indices

David Díaz Merino

8. Verification and reproducibility
The theorem Kurz.Game.kurz_conjecture_one joins both inequalities. The hypothesis Game.Simple
requires monotonicity on all four slices and the two endpoint values. The four additional monotonicity
relations for the named voters are fields of Game. Every simple game has this decomposition. Remaining
voter shares enter through their sum because their target shares are zero.
A clean build used Lean and Mathlib v4.37.0. Kernel replay checked all five project modules. The joint
theorem reports only propext, Classical.choice and Quot.sound. Separate enumeration over all 7,828,352
nonconstant monotone tables on six labelled voters gave minima of 13 and 15
38 . For a fixed ordered pair, 32
tables attained the former minimum and 8 the latter.

Recovering the proof from this PDF
The appendix prints UTF-8 source. In each prefix FNNN|II|, F indexes the files below from zero, NNN is
the one-based line number and II the indentation in spaces. Use pdftotext -layout and read matching
rows in order. Remove the prefix and any leading or trailing spaces, then restore II spaces. Keep blank
rows and end every line with LF. Concatenating files in this order gives the following SHA-256 digest.
0 lean-toolchain
3 Shapley/Cross.lean
6 Shapley.lean

1 lakefile.toml
4 Shapley/Moments.lean
7 Check.lean

2 Kurz.lean
5 Shapley/Pivots.lean

170ff8c7dfedf0e3610db4a6e517dd932364108bf1b76ec026872d321a0f5bfa

Use lake update for dependencies, then lake build and lake env lean Check.lean. Replay with lake env
leanchecker --verbose Kurz Shapley.Cross Shapley.Moments Shapley.Pivots Shapley. The appendix
contains project source only. Lean and Mathlib are external dependencies.

Research disclosure
David Díaz Merino directed the project. OpenAI Codex (GPT-6) developed the arguments, wrote the Lean
code, ran the checks, searched the literature and drafted the manuscript. No independent human review
is claimed. The verification concerns the encoded statements. Readers should audit the translation from
the published conjecture.

References
[1] S. Kurz. On the inverse power index problem. arXiv:1211.6353v1 (2012), pp. 3–5, Conjecture 1.
[2] N. Alon and P. H. Edelman. The inverse Banzhaf problem. Social Choice and Welfare 34 (2010), 371–377. doi:10.1007/

s00355-009-0402-8.
[3] S. Kurz. The inverse problem for power distributions in committees. arXiv:1402.0988, §4.2.
[4] Z. He. Exact two-coordinate obstructions in the inverse Banzhaf problem. Zenodo, 13 December 2026. doi:10.5281/
zenodo.25148038, Theorem 1 and equation (3).
[5] Harper–Lindsey–Bernstein–Hart edge-isoperimetric inequality. See Extremal Combinatorics, Theorem 8.

Lean 4.37.0

17 December 2026

7 / 23


Inverse power indices

David Díaz Merino

lean-toolchain / Kurz.lean

APPENDIX / LEAN SOURCE

0001|00|leanprover/lean4:v4.37.0
1001|00|name = "kurzVoting"
1002|00|version = "0.1.0"
1003|00|defaultTargets = ["Kurz", "Shapley"]
1004|00|
1005|00|[[lean_lib]]
1006|00|name = "Kurz"
1007|00|
1008|00|[[lean_lib]]
1009|00|name = "Shapley"
1010|00|
1011|00|[[require]]
1012|00|name = "mathlib"
1013|00|git = "https://github.com/leanprover-community/mathlib4.git"
1014|00|rev = "v4.37.0"
2001|00|module
2002|00|public import Mathlib.Tactic.Linarith
2003|00|public import Mathlib.Tactic.NormNum
2004|00|public import Mathlib.Tactic.Ring
2005|00|public import Mathlib.Basic.Real.Basic
2006|00|@[expose] public section
2007|00|
2008|00|namespace Kurz
2009|00|
2010|00|def T : ℕ → ℕ → ℕ
2011|02| | 0, _ => 0
2012|02| | m+1, x =>
2013|04|
let z := min x (2^(m+1) - x)
2014|04|
z + T m z
2015|00|
2016|00|lemma sym (m x : ℕ) (hx : x ≤ 2^m) : T m (2^m - x) = T m x := by
2017|02| cases m with
2018|02| | zero => rfl
2019|02| | succ m => simp only [T, Nat.sub_sub_self hx, min_comm]
2020|00|
2021|00|lemma low (m x : ℕ) (hx : x ≤ 2^m) : T (m+1) x = x + T m x := by
2022|02| rw [T]
2023|02| simp only [pow_succ, min_eq_left (show x ≤ 2^m*2-x by omega)]
2024|00|
2025|00|lemma high (m x : ℕ) (h : 2^m ≤ x) (h' : x ≤ 2^m*2) :
2026|04|
T (m+1) x = 2^m*2-x + T m (2^m*2-x) := by
2027|02| rw [T]
2028|02| simp only [pow_succ,min_eq_right (show 2^m*2-x ≤ x by omega)]
2029|00|
2030|00|lemma combine (m a b : ℕ) (hs : a+b ≤ 2^m) :
2031|04|
T m (a+b) + 2 * min a b ≤ T m a + T m b := by
2032|02| induction m generalizing a b with
2033|02| | zero => simp [T] at *; omega
2034|02| | succ m ih =>
2035|04|
rw [pow_succ] at hs
2036|04|
wlog hab : a ≤ b generalizing a b
2037|04|
· have h := this b a (by omega) (by omega)
2038|06|
rwa [add_comm b a, min_comm b a, add_comm (T _ b)] at h
2039|04|
rw [min_eq_left hab, low m a (by omega)]
2040|04|
by_cases h : a+b ≤ 2^m
2041|04|
· rw [low m _ h, low m b (by omega)]
2042|06|
have := ih a b h
2043|06|
omega
2044|04|
rw [high m _ (by omega) hs]
2045|04|
by_cases hb : b ≤ 2^m
2046|04|
· rw [low m _ hb]
2047|06|
have h' := ih (2^m-a) (2^m-b) (by omega)
2048|06|
rw [sym m a (by omega), sym m b hb, show 2^m-a+(2^m-b)=2^m*2-(a+b) by omega] at h'
2049|06|
omega
2050|04|
rw [high m b (by omega) (by omega)]
2051|04|
have h' := ih a (2^m-(2^m*2-b)) (by omega)
2052|04|
rw [sym m _ (by omega), show a+(2^m-(2^m*2-b))=2^m-(2^m*2-(a+b)) by omega,
2053|06|
sym m _ (by omega)] at h'
2054|04|
omega
2055|00|
2056|00|lemma splitBound (m a b : ℕ) (ha : a ≤ 2^m) (hb : b ≤ 2^m) :
2057|04|
T (m+1) (a+b) ≤ T m a + T m b + (a-b+(b-a)) := by
2058|02| by_cases h : a+b ≤ 2^m
2059|02| · rw [low m _ h]
2060|04|
have := combine m a b h
2061|04|
omega
2062|02| rw [high m _ (by omega) (by omega)]

Lean 4.37.0

17 December 2026

8 / 23


Inverse power indices

David Díaz Merino

Kurz.lean

APPENDIX / LEAN SOURCE
2063|02| have h' := combine m (2^m-a) (2^m-b) (by omega)
2064|02| rw [sym m a ha,sym m b hb,show 2^m-a+(2^m-b)=2^m*2-(a+b) by omega] at h'
2065|02| omega
2066|00|
2067|00|lemma twice (m x : ℕ) (hx : x ≤ 2^m) :
2068|04|
2*x ≤ T m x ∨ 2^m ≤ 2*T m x ∨ 2*(2^m-x) ≤ T m x := by
2069|02| match m with
2070|02| | 0 => simp [T] at *; omega
2071|02| | 1 => simp [T] at *; omega
2072|02| | m+2 =>
2073|04|
simp only [T]
2074|04|
simp only [pow_succ] at *
2075|04|
omega
2076|00|
2077|00|lemma inner (m x : ℕ) (hx : x ≤ 2^m) :
2078|04|
45*x ≤ 15*T m x + 2^m ∨ 11*2^m ≤ 15*T m x + 15*x := by
2079|02| match m with
2080|02| | 0 => simp [T] at *; omega
2081|02| | 1 => simp [T] at *; omega
2082|02| | m+2 =>
2083|04|
by_cases h : x ≤ 2^m
2084|04|
· have h' := inner m (2^m-x) (by omega)
2085|06|
rw [sym m _ h] at h'
2086|06|
rw [low (m+1) x (by rw [pow_succ]; omega),low m _ h,pow_succ,pow_succ]
2087|06|
omega
2088|04|
have := twice (m+2) x hx
2089|04|
simp only [pow_succ] at *
2090|04|
omega
2091|00|
2092|00|lemma envelope (m y : ℕ) (hy : 2*y ≤ 2^m) :
2093|04|
60*y ≤ 15*T m y + 2*2^m ∨ 7*2^m ≤ 15*T m y := by
2094|02| match m with
2095|02| | 0 => simp [T] at *; omega
2096|02| | 1 => simp [T] at *; omega
2097|02| | 2 => simp [T] at *; omega
2098|02| | m+3 =>
2099|04|
simp only [pow_succ] at hy ⊢
2100|04|
by_cases h : y ≤ 2^m
2101|04|
· rw [low (m+2) y (by simp only [pow_succ]; omega),
2102|08|
low (m+1) y (by rw [pow_succ]; omega),low m y h]
2103|06|
omega
2104|04|
by_cases h' : y ≤ 2^m*2
2105|04|
· rw [low (m+2) y (by simp only [pow_succ]; omega),
2106|08|
low (m+1) y (by rw [pow_succ]; omega), high m y (by omega) h']
2107|06|
have u := inner m (y-2^m) (by omega)
2108|06|
rw [show 2^m*2-y=2^m-(y-2^m) by omega,sym m _ (by omega)]
2109|06|
omega
2110|04|
have := twice (m+3) y (by simp only [pow_succ]; omega)
2111|04|
simp only [pow_succ] at this
2112|04|
omega
2113|00|
2114|00|-- Parameter j starts at zero for 3 or 4 voters (Kurz's index 2).
2115|00|def terms : ℕ → ℕ × ℕ × Bool
2116|02| | 0 => (2,5,true)
2117|02| | j+1 =>
2118|04|
let (k,l,even) := terms j
2119|04|
if even then (8*k-1,8*l-2,false) else (2*k,2*l+3,true)
2120|00|
2121|00|def first (p : ℕ) := (28*p+2,74*p+5,true)
2122|00|def second (p : ℕ) := (56*p+15,148*p+38,false)
2123|00|
2124|00|lemma shape (j : ℕ) : ∃ p : ℕ,
2125|04|
(2^(2*j+1) = 30*p+2 ∧ terms j = first p) ∨
2126|04|
(2^(2*j+1) = 30*p+8 ∧ terms j = second p) := by
2127|02| induction j with
2128|02| | zero => exact ⟨0,Or.inl ⟨rfl,rfl⟩⟩
2129|02| | succ j ih =>
2130|04|
rw [show 2*(j+1)+1 = (2*j+1)+2 by omega, pow_add,terms]
2131|04|
obtain ⟨p,h|h⟩ := ih
2132|04|
· refine ⟨4*p, Or.inr ⟨by omega, ?_⟩⟩
2133|06|
simp [h.2,first,second]
2134|06|
omega
2135|04|
· refine ⟨4*p+1, Or.inl ⟨by omega, ?_⟩⟩
2136|06|
simp [h.2,first,second]
2137|06|
omega
2138|00|
2139|00|def ratio : ℕ → ℕ × ℕ

Lean 4.37.0

17 December 2026

9 / 23


Inverse power indices

David Díaz Merino

Kurz.lean

APPENDIX / LEAN SOURCE
2140|02| | 0 => (1,2)
2141|02| | m+1 => ((terms (m/2)).1,(terms (m/2)).2.1)
2142|00|
2143|00|def OK (N k l : ℕ) : Prop :=
2144|02| (N = 1 ∧ k = 1 ∧ l = 2) ∨ ∃ p d : ℕ, (d = 1 ∨ d = 2) ∧
2145|02| ((N = (30*p+2)*d ∧ k = 28*p+2 ∧ l = 74*p+5) ∨
2146|03|
(N = (30*p+8)*d ∧ k = 56*p+15 ∧ l = 148*p+38))
2147|00|
2148|00|lemma ok (m : ℕ) : OK (2^m) (ratio m).1 (ratio m).2 := by
2149|02| cases m with
2150|02| | zero => exact Or.inl ⟨rfl,rfl,rfl⟩
2151|02| | succ m =>
2152|04|
have hh : ∃ d : ℕ, (d=1 ∨ d=2) ∧ 2^(m+1)=2^(2*(m/2)+1)*d := by
2153|06|
by_cases h : m=2*(m/2)
2154|06|
· exact ⟨1, Or.inl rfl, by rw [mul_one,← h]⟩
2155|06|
· exact ⟨2, Or.inr rfl, by rw [← pow_succ]; congr 1; omega⟩
2156|04|
obtain ⟨d,hd,he⟩ := hh
2157|04|
obtain ⟨p,h⟩ := shape (m/2)
2158|04|
refine Or.inr ⟨p,d,hd,?_⟩
2159|04|
rcases h with ⟨h1,h2⟩|⟨h1,h2⟩
2160|04|
· exact Or.inl (by simp [he,h1,ratio,h2,first])
2161|04|
· exact Or.inr (by simp [he,h1,ratio,h2,second])
2162|00|
2163|00|lemma okRange {N k l : ℕ} (h : OK N k l) :
2164|04|
0 < l ∧ 2*k ≤ l ∧ (N = 1 ∨ 5*k ≤ 2*l) := by
2165|02| rcases h with h | ⟨p,d,hd,h|h⟩ <;> omega
2166|00|
2167|00|lemma scalar {N k l y t : ℕ} (h : OK N k l) (hy : 2*y ≤ N)
2168|04|
(ht : 60*y ≤ 15*t + 2*N ∨ 7*N ≤ 15*t) :
2169|04|
k*(2*N+t) ≤ 2*l*t ∨ 2*k*(2*N+t) + 4*l*y ≤ l*(2*N+t) := by
2170|02| rcases h with ⟨rfl,rfl,rfl⟩ | ⟨p,d,hd,h|h⟩
2171|02| · right; have : y = 0 := by omega
2172|04|
simp [this]
2173|02| · obtain ⟨rfl,rfl,rfl⟩ := h
2174|04|
by_cases h : (14*p+1)*d ≤ t
2175|04|
· left; nlinarith [Nat.mul_le_mul_left (120*p+8) h]
2176|04|
right
2177|04|
have h1 : 20*y+4*d ≤ 3*((30*p+2)*d) := by rcases hd with rfl|rfl <;> omega
2178|04|
have h2 : 4*y ≤ t+4*p*d := by rcases hd with rfl|rfl <;> omega
2179|04|
nlinarith [Nat.mul_le_mul_left (18*p+1) h2,Nat.mul_le_mul_left (224*p+16) h1]
2180|02| · obtain ⟨rfl,rfl,rfl⟩ := h
2181|04|
by_cases h : (14*p+4)*d ≤ t
2182|04|
· left; nlinarith [Nat.mul_le_mul_left (240*p+61) h]
2183|04|
right
2184|04|
have h1 : 2*y ≤ (9*p+2)*d := by rcases hd with rfl|rfl <;> omega
2185|04|
have h2 : 4*y ≤ t+(4*p+1)*d := by rcases hd with rfl|rfl <;> omega
2186|04|
nlinarith [Nat.mul_le_mul_left (36*p+8) h2,Nat.mul_le_mul_left (224*p+60) h1]
2187|00|
2188|00|def Cert (k l A B H : ℕ) : Prop :=
2189|02| let D := A+B+H
2190|02| k*D ≤ 2*l*H ∨ 2*k*D + 4*l*B ≤ l*D ∨ 2*k*D + 4*l*A ≤ 3*l*D
2191|00|
2192|00|lemma reduce {m N k l s t H : ℕ} (hN : N = 2^m) (ho : OK N k l)
2193|04|
(hs : s ≤ N) (ht : t ≤ s) (hh : T m s + T m t ≤ H) :
2194|04|
Cert k l (s+t) (s-t) H := by
2195|02| have hr := okRange ho
2196|02| unfold Cert
2197|02| dsimp only
2198|02| rw [show s+t+(s-t)=2*s by omega]
2199|02| by_cases h : s ≤ 2*H
2200|02| · rcases hr.2.2 with he | h5
2201|04|
· by_cases hz : t=0
2202|06|
· right; right; nlinarith [Nat.mul_le_mul_right (2*s+H) hr.2.1]
2203|06|
right; left
2204|06|
rw [show s-t=0 by omega]
2205|06|
nlinarith [Nat.mul_le_mul_right (2*s+H) hr.2.1]
2206|04|
left
2207|04|
nlinarith [Nat.mul_le_mul_right H h5,Nat.mul_le_mul_left k h]
2208|02| let y := min t (N-t)
2209|02| have hy : 2*y ≤ N := by unfold y; omega
2210|02| have he : T m y = T m t := by
2211|04|
unfold y
2212|04|
rcases le_total t (N-t) with h1|h1
2213|04|
· rw [min_eq_left h1]
2214|04|
rw [min_eq_right h1,hN,sym m t (by omega)]
2215|02| have he' := envelope m y (by omega)
2216|02| rw [he,← hN] at he'

Lean 4.37.0

17 December 2026

10 / 23


Inverse power indices

David Díaz Merino

Kurz.lean

APPENDIX / LEAN SOURCE
2217|02| have hu := twice m s (by omega)
2218|02| have hd : 2*N + T m t ≤ 2*s+H := by omega
2219|02| rcases scalar ho hy he' with h1 | h1
2220|02| · left
2221|04|
nlinarith [Nat.mul_le_mul_left k (show s ≤ N from hs),
2222|08|
Nat.mul_le_mul_right (H - T m t) hr.2.1,
2223|08|
Nat.mul_sub k H (T m t), Nat.mul_sub l H (T m t),
2224|08|
Nat.mul_le_mul_left k (show T m t ≤ H by omega),
2225|08|
Nat.mul_le_mul_left l (show T m t ≤ H by omega)]
2226|02| have hx : 2*k*(2*s+H) + 4*l*y ≤ l*(2*s+H) := by
2227|04|
have hu' := Nat.mul_le_mul_right (2*s+H-(2*N+T m t)) hr.2.1
2228|04|
set u := 2*s+H-(2*N+T m t)
2229|04|
have hu'' : 2*s+H = 2*N+T m t + u := by unfold u; omega
2230|04|
rw [hu'']
2231|04|
nlinarith
2232|02| right
2233|02| by_cases hyt : t ≤ N-t
2234|02| · right
2235|04|
have : y = t := min_eq_left hyt
2236|04|
nlinarith
2237|02| left
2238|02| have hyb : s-t ≤ y := by unfold y; omega
2239|02| nlinarith [Nat.mul_le_mul_left (4*l) hyb]
2240|00|
2241|00|lemma diffT (m a b : ℕ) (hab : b ≤ a) (ha : a ≤ 2^m) :
2242|04|
T m (a-b) ≤ T m a + T m b := by
2243|02| have h := combine m b (2^m-a) (by omega)
2244|02| rw [sym m _ ha, show b+(2^m-a)=2^m-(a-b) by omega, sym m _ (by omega)] at h
2245|02| omega
2246|00|
2247|00|-- A rule is a truth table indexed by one Boolean vote per person.
2248|00|def Cube : ℕ → Type
2249|02| | 0 => Unit
2250|02| | m+1 => Bool × Cube m
2251|00|
2252|00|abbrev Rule (m : ℕ) := Cube m → Bool
2253|00|
2254|00|def part {m : ℕ} (f : Rule (m+1)) (b : Bool) : Rule m := fun x => f (b,x)
2255|00|
2256|00|def wins : {m : ℕ} → Rule m → ℕ
2257|02| | 0, f => if f () then 1 else 0
2258|02| | _m+1, f => wins (part f false) + wins (part f true)
2259|00|
2260|00|def changes : {m : ℕ} → Rule m → Rule m → ℕ
2261|02| | 0, f, g => if f () = g () then 0 else 1
2262|02| | _m+1, f, g => changes (part f false) (part g false) +
2263|06|
changes (part f true) (part g true)
2264|00|
2265|00|-- Each differing edge of the cube is counted once, at its own coordinate.
2266|00|def boundary : {m : ℕ} → Rule m → ℕ
2267|02| | 0, _ => 0
2268|02| | _m+1, f => boundary (part f false) + boundary (part f true) +
2269|06|
changes (part f false) (part f true)
2270|00|
2271|00|variable {m : ℕ}
2272|00|
2273|00|lemma wins_le (f : Rule m) : wins f ≤ 2^m := by
2274|02| induction m with
2275|02| | zero => rw [wins]; split <;> decide
2276|02| | succ m ih =>
2277|04|
rw [wins,pow_succ]
2278|04|
have := ih (part f true)
2279|04|
have := ih (part f false)
2280|04|
omega
2281|00|
2282|00|lemma changes_le (f g : Rule m) : wins g ≤ wins f + changes f g ∧
2283|04|
wins f ≤ wins g + changes f g := by
2284|02| induction m with
2285|02| | zero => simp only [wins,changes]; cases f () <;> cases g () <;> decide
2286|02| | succ m ih =>
2287|04|
rw [wins,wins,changes]
2288|04|
have := ih (part f true) (part g true)
2289|04|
have := ih (part f false) (part g false)
2290|04|
omega
2291|00|
2292|00|lemma monotone_count (f g : Rule m) (h : ∀ x, f x = true → g x = true) :
2293|04|
wins f + changes f g = wins g := by

Lean 4.37.0

17 December 2026

11 / 23


Inverse power indices

David Díaz Merino

Kurz.lean

APPENDIX / LEAN SOURCE
2294|02| induction m with
2295|02| | zero =>
2296|04|
specialize h ()
2297|04|
simp only [wins,changes]
2298|04|
cases hf : f () <;> cases hg : g () <;> simp_all
2299|02| | succ m ih =>
2300|04|
rw [wins,wins,changes]
2301|04|
have h1 := ih (part f true) (part g true) (fun x => h (true,x))
2302|04|
have h2 := ih (part f false) (part g false) (fun x => h (false,x))
2303|04|
omega
2304|00|
2305|00|theorem cube_bound (f : Rule m) : T m (wins f) ≤ boundary f := by
2306|02| induction m with
2307|02| | zero => simp [T,boundary]
2308|02| | succ m ih =>
2309|04|
rw [wins,boundary]
2310|04|
have h1 := ih (part f true)
2311|04|
have h2 := ih (part f false)
2312|04|
have h3 := changes_le (part f false) (part f true)
2313|04|
have h4 := splitBound m _ _ (wins_le (part f false)) (wins_le (part f true))
2314|04|
omega
2315|00|
2316|00|-- The four slices fix the first two votes to 00, 10, 01 and 11.
2317|00|-- Only monotonicity in these two coordinates is needed.
2318|00|structure Game (m : ℕ) where
2319|02| lo : Rule m
2320|02| x : Rule m
2321|02| y : Rule m
2322|02| hi : Rule m
2323|02| lx : ∀ i, lo i = true → x i = true
2324|02| ly : ∀ i, lo i = true → y i = true
2325|02| xh : ∀ i, x i = true → hi i = true
2326|02| yh : ∀ i, y i = true → hi i = true
2327|00|
2328|00|namespace Game
2329|00|variable (g : Game m)
2330|00|
2331|00|def A := changes g.lo g.x + changes g.y g.hi
2332|00|def B := changes g.lo g.y + changes g.x g.hi
2333|00|def H := boundary g.lo + boundary g.x + boundary g.y + boundary g.hi
2334|00|def total := g.A + g.B + g.H
2335|00|
2336|00|theorem certificate : Cert (ratio m).1 (ratio m).2 g.A g.B g.H := by
2337|02| have hx := monotone_count _ _ g.lx
2338|02| have hy := monotone_count _ _ g.ly
2339|02| have hxh := monotone_count _ _ g.xh
2340|02| have hyh := monotone_count _ _ g.yh
2341|02| have ho := ok m
2342|02| by_cases h : wins g.y ≤ wins g.x
2343|02| · let s := wins g.hi - wins g.lo
2344|04|
let t := wins g.x - wins g.y
2345|04|
have ha : g.A = s+t := by unfold A s t; omega
2346|04|
have hb : g.B = s-t := by unfold B s t; omega
2347|04|
rw [ha,hb]
2348|04|
have hn := wins_le g.hi
2349|04|
apply reduce rfl ho (by unfold s; omega) (by unfold s t; omega)
2350|04|
have h1 := diffT m _ (wins g.lo) (by omega) hn
2351|04|
have h2 := diffT m _ _ h (wins_le g.x)
2352|04|
unfold H s t
2353|04|
have := cube_bound g.lo
2354|04|
have := cube_bound g.hi
2355|04|
have := cube_bound g.x
2356|04|
have := cube_bound g.y
2357|04|
omega
2358|02| have hr := (okRange ho).2.1
2359|02| have hab : g.A ≤ g.B := by unfold A B; omega
2360|02| unfold Cert
2361|02| dsimp only
2362|02| right; right
2363|02| nlinarith [Nat.mul_le_mul_right (g.A+g.B+g.H) hr,
2364|04|
Nat.mul_le_mul_left (ratio m).2 hab]
2365|00|
2366|00|noncomputable def distance : ℝ :=
2367|04|
|(g.A:ℝ) / g.total - 3/4| + |(g.B:ℝ) / g.total - 1/4| + (g.H:ℝ) / g.total
2368|00|
2369|00|theorem kurz_banzhaf (hd : 0 < g.total) :
2370|04|
((ratio m).1:ℝ) / (ratio m).2 ≤ g.distance := by

Lean 4.37.0

17 December 2026

12 / 23


Inverse power indices

David Díaz Merino

Kurz.lean

APPENDIX / LEAN SOURCE
2371|02| let k : ℝ := (ratio m).1
2372|02| let l : ℝ := (ratio m).2
2373|02| let D : ℝ := g.total
2374|02| have hl : 0 < l := by unfold l; exact_mod_cast (okRange (ok m)).1
2375|02| have hD : 0 < D := by unfold D; exact_mod_cast hd
2376|02| have hsum : (g.A:ℝ)/D + g.B/D + g.H/D = 1 := by
2377|04|
rw [← add_div,← add_div,show (g.A:ℝ) + g.B + g.H = D by simp [D,total],
2378|06|
div_self hD.ne']
2379|02| have a1 := le_abs_self ((g.A:ℝ)/D-3/4)
2380|02| have a2 := neg_le_abs ((g.A:ℝ)/D-3/4)
2381|02| have b1 := le_abs_self ((g.B:ℝ)/D-1/4)
2382|02| have b2 := neg_le_abs ((g.B:ℝ)/D-1/4)
2383|02| change k/l ≤ |(g.A:ℝ)/D - 3/4| + |(g.B:ℝ)/D - 1/4| + g.H/D
2384|02| have cert := g.certificate
2385|02| unfold Cert at cert
2386|02| dsimp only at cert
2387|02| rcases cert with c|c|c
2388|02| · have hc : k*D ≤ 2*l*g.H := by unfold D total k l; exact_mod_cast c
2389|04|
have hv : k/l ≤ (2*g.H:ℝ)/D := (div_le_div_iff₀ hl hD).mpr (by linarith)
2390|04|
rw [mul_div_assoc] at hv
2391|04|
linarith
2392|02| · have hc : 2*k*D+4*l*g.B ≤ l*D := by unfold D total k l; exact_mod_cast c
2393|04|
have hv : k/l ≤ (D/2-2*g.B)/D := (div_le_div_iff₀ hl hD).mpr (by linarith)
2394|04|
rw [sub_div,mul_div_assoc,div_right_comm,div_self hD.ne'] at hv
2395|04|
linarith
2396|02| · have hc : 2*k*D+4*l*g.A ≤ 3*l*D := by unfold D total k l; exact_mod_cast c
2397|04|
have hv : k/l ≤ (3*(D/2)-2*g.A)/D := (div_le_div_iff₀ hl hD).mpr (by linarith)
2398|04|
rw [sub_div,mul_div_assoc,mul_div_assoc 2,div_right_comm D,div_self hD.ne'] at hv
2399|04|
linarith
2400|00|
2401|00|
2402|00|lemma changes_zero (f u : Rule m) (h : changes f u = 0) : f = u := by
2403|02| induction m with
2404|02| | zero =>
2405|04|
rw [changes] at h
2406|04|
funext x
2407|04|
change Unit at x
2408|04|
cases x
2409|04|
split at h <;> simp_all
2410|02| | succ m ih =>
2411|04|
rw [changes] at h
2412|04|
funext x
2413|04|
change Bool × Cube m at x
2414|04|
obtain ⟨b,i⟩ := x
2415|04|
cases b
2416|04|
· exact congrFun (ih (part f false) (part u false) (by omega)) i
2417|04|
· exact congrFun (ih (part f true) (part u true) (by omega)) i
2418|00|
2419|00|lemma constant_of_zero (f : Rule m) (h : boundary f = 0) (i j : Cube m) :
2420|04|
f i = f j := by
2421|02| induction m with
2422|02| | zero => change Unit at i j; cases i; cases j; rfl
2423|02| | succ m ih =>
2424|04|
rw [boundary] at h
2425|04|
have e := changes_zero (part f false) (part f true) (by omega)
2426|04|
change Bool × Cube m at i j
2427|04|
obtain ⟨b,i⟩ := i
2428|04|
obtain ⟨c,j⟩ := j
2429|04|
have hh := ih (part f false) (by omega) i j
2430|04|
change part f b i = part f c j
2431|04|
cases b <;> cases c <;> first | exact hh | simpa only [← e] using hh
2432|00|
2433|00|/-- It suffices that some 00 ballot loses and some 11 ballot wins. -/
2434|00|theorem kurz_simple (nontrivial : ∃ i j, g.lo i = false ∧ g.hi j = true) :
2435|04|
((ratio m).1:ℝ) / (ratio m).2 ≤ g.distance := by
2436|02| apply g.kurz_banzhaf
2437|02| obtain ⟨i,j,hi,hj⟩ := nontrivial
2438|02| by_contra h
2439|02| unfold total A B H at h
2440|02| have e1 := changes_zero g.lo g.x (by omega)
2441|02| have e2 := changes_zero g.x g.hi (by omega)
2442|02| have e3 := constant_of_zero g.lo (by omega) i j
2443|02| rw [hi,e1,e2,hj] at e3
2444|02| contradiction
2445|00|
2446|00|end Game
2447|00|end Kurz

Lean 4.37.0

17 December 2026

13 / 23


Inverse power indices

David Díaz Merino

Shapley/Cross.lean

APPENDIX / LEAN SOURCE

3001|00|module
3002|00|public import Kurz
3003|00|public import Mathlib.Tactic.LinearCombination
3004|00|public import Mathlib.Tactic.Positivity
3005|00|public import Mathlib.Tactic.FieldSimp
3006|00|
3007|00|@[expose] public section
3008|00|noncomputable section
3009|00|namespace Kurz.SS
3010|00|
3011|00|def liftB (p a b : ℝ) := (1-p)*a+p*b
3012|00|def U (p t : ℝ) := 1+(1-p)*t
3013|00|def V (p t : ℝ) := 1-p*t
3014|00|def nextP (p t : ℝ) := p * U p t
3015|00|def L (p t x : ℝ) := (U p t)^2*x
3016|00|def M (p t x : ℝ) := U p t*V p t*x+nextP p t*(1-V p t)
3017|00|def H (p t x : ℝ) := 1-(V p t)^2*(1-x)
3018|00|def Jump (p t x z : ℝ) := L p t x ≤ z ∨ M p t x ≤ z ∨ H p t x ≤ z
3019|00|
3020|00|variable {p t a b a' b' : ℝ}
3021|00|
3022|00|lemma step (hp : 0 < p) (hq : p < 1) (ht : 0 ≤ t) (hv : 0 < V p t)
3023|04|
(ha : 0 ≤ a) (hb : b ≤ 1) (hab : a ≤ b)
3024|04|
(h1 : Jump p t a a') (h2 : Jump p t b b') :
3025|04|
Jump p t (liftB p a b) (liftB (nextP p t) a' b') := by
3026|02| have hu : 0 < U p t := by unfold U; have := sub_pos.mpr hq; positivity
3027|02| have hr : 0 < nextP p t := mul_pos hp hu
3028|02| have hs : 0 < 1-nextP p t := by
3029|04|
rw [show 1-nextP p t = (1-p)*V p t by unfold nextP U V; ring]
3030|04|
exact mul_pos (sub_pos.mpr hq) hv
3031|02| have hq' := sub_pos.mpr hq
3032|02| have hh := sub_nonneg.mpr hab
3033|02| have aa : L p t a ≤ a' → L p t b ≤ b' →
3034|06|
L p t (liftB p a b) ≤ liftB (nextP p t) a' b' := by
3035|04|
intro x y
3036|04|
have e := mul_nonneg (show 0 ≤ (U p t)^2*p*(1-p)*t by positivity) hh
3037|04|
unfold liftB L nextP U at *
3038|04|
linarith only [mul_le_mul_of_nonneg_left x hs.le, mul_le_mul_of_nonneg_left y hr.le,e]
3039|02| have bb : M p t a ≤ a' → M p t b ≤ b' →
3040|06|
M p t (liftB p a b) ≤ liftB (nextP p t) a' b' := by
3041|04|
intro x y
3042|04|
have e := mul_nonneg (show 0 ≤ U p t*V p t*p*(1-p)*t by positivity) hh
3043|04|
unfold liftB M nextP U V at *
3044|04|
linarith only [mul_le_mul_of_nonneg_left x hs.le,mul_le_mul_of_nonneg_left y hr.le,e]
3045|02| have cc : H p t a ≤ a' → H p t b ≤ b' →
3046|06|
H p t (liftB p a b) ≤ liftB (nextP p t) a' b' := by
3047|04|
intro x y
3048|04|
have e := mul_nonneg (show 0 ≤ (V p t)^2*p*(1-p)*t by positivity) hh
3049|04|
unfold liftB H nextP U V at *
3050|04|
linarith only [mul_le_mul_of_nonneg_left x hs.le,mul_le_mul_of_nonneg_left y hr.le,e]
3051|02| -- Ordered branches. A lower branch at b also works at a, or conversely.
3052|02| have lm : L p t b - M p t b ≥ L p t a - M p t a := by
3053|04|
have e := mul_nonneg (mul_nonneg hu.le ht) hh
3054|04|
unfold L M nextP U V
3055|04|
unfold U at e
3056|04|
linarith only [e]
3057|02| have mh : M p t b - H p t b ≥ M p t a - H p t a := by
3058|04|
have e := mul_nonneg (mul_nonneg hv.le ht) hh
3059|04|
unfold M H nextP U V
3060|04|
unfold V at e
3061|04|
linarith only [e]
3062|02| by_cases x : L p t a ≤ a'
3063|02| · by_cases y : H p t b ≤ b'
3064|04|
· right; left
3065|06|
have e := mul_nonneg (show 0 ≤ (1-p)^2*V p t*U p t*t by positivity) ha
3066|06|
have e' := mul_nonneg (show 0 ≤ p^2*U p t*V p t*t by positivity) (sub_nonneg.mpr hb)
3067|06|
unfold liftB L M H nextP U V at *
3068|06|
linarith only [mul_le_mul_of_nonneg_left x hs.le,mul_le_mul_of_nonneg_left y hr.le,e,e']
3069|04|
rcases h2 with z | z | z
3070|04|
· exact Or.inl (aa x z)
3071|04|
· rcases le_total (liftB p a b) (p^2) with h|h
3072|06|
· left
3073|08|
have e := mul_nonneg (show 0 ≤ p*t*(U p t)^2 by positivity) (sub_nonneg.mpr h)
3074|08|
unfold liftB L M nextP U V at *
3075|08|
linarith only [mul_le_mul_of_nonneg_left x hs.le,mul_le_mul_of_nonneg_left z hr.le,e]
3076|06|
· right; left
3077|08|
have e := mul_nonneg (show 0 ≤ U p t*V p t*(1-p)*t by positivity) (sub_nonneg.mpr h)

Lean 4.37.0

17 December 2026

14 / 23


Inverse power indices

David Díaz Merino

Shapley/Cross.lean

APPENDIX / LEAN SOURCE

3078|08|
unfold liftB L M nextP U V at *
3079|08|
linarith only [mul_le_mul_of_nonneg_left x hs.le,mul_le_mul_of_nonneg_left z hr.le,e]
3080|04|
· contradiction
3081|02| by_cases z : M p t a ≤ a'
3082|02| · rcases h2 with y | y | y
3083|04|
· exact Or.inr (Or.inl (bb z (by linarith)))
3084|04|
· exact Or.inr (Or.inl (bb z y))
3085|04|
· rcases le_total (liftB p a b) (1-(1-p)^2) with h|h
3086|06|
· right; left
3087|08|
have e := mul_nonneg (show 0 ≤ U p t*V p t*p*t by positivity) (sub_nonneg.mpr h)
3088|08|
unfold liftB M H nextP U V at *
3089|08|
linarith only [mul_le_mul_of_nonneg_left z hs.le,mul_le_mul_of_nonneg_left y hr.le,e]
3090|06|
· right; right
3091|08|
have e := mul_nonneg (show 0 ≤ (1-p)*t*(V p t)^2 by positivity) (sub_nonneg.mpr h)
3092|08|
unfold liftB M H nextP U V at *
3093|08|
linarith only [mul_le_mul_of_nonneg_left z hs.le,mul_le_mul_of_nonneg_left y hr.le,e]
3094|02| right; right
3095|02| have hh1 : H p t a ≤ a' := h1.resolve_left x |>.resolve_left z
3096|02| apply cc hh1
3097|02| rcases h2 with y|y|y <;> linarith
3098|00|
3099|00|def Q (a b c p : ℝ) := a*(1-p)^2 + b*p*(1-p) + c*p^2
3100|00|
3101|00|-- The two outer Bernstein coefficients control the middle affine branch.
3102|00|lemma pass {x z c : ℝ} (hp : 0 < p) (hq : p < 1) (ht : 0 ≤ t) (hv : 0 < V p t)
3103|04|
(hj : Jump p t x z) (ha : 0 ≤ a) (_ha' : a ≤ 1) (hb : 0 ≤ b) (hb' : b ≤ 2)
3104|04|
(_hc : 0 ≤ c) (hc' : c ≤ 1) :
3105|04|
(Q a b c p ≤ x → Q a b c (nextP p t) ≤ z) ∧
3106|04|
(Q a b c p < x → Q a b c (nextP p t) < z) := by
3107|02| have hq' := sub_pos.mpr hq
3108|02| have hu : 0 < U p t := by unfold U; positivity
3109|02| rcases hj with h|h|h
3110|02| · have e : Q a b c (nextP p t) ≤ L p t (Q a b c p) := by
3111|06|
have e1 : 0 ≤ a*(1-p)^2*t*(U p t + V p t) := by positivity
3112|06|
have e2 : 0 ≤ b*p*(1-p)*U p t*t := by positivity
3113|06|
unfold L Q nextP U V at *
3114|06|
linarith only [e1,e2]
3115|04|
unfold L at h e
3116|04|
exact ⟨fun h1 => le_trans (le_trans e (mul_le_mul_of_nonneg_left h1 (sq_nonneg _))) h,
3117|06|
fun h1 => lt_of_le_of_lt e (lt_of_lt_of_le (mul_lt_mul_of_pos_left h1 (by positivity)) h)⟩
3118|02| · have e : Q a b c (nextP p t) ≤ M p t (Q a b c p) := by
3119|06|
have hc0 := sub_nonneg.mpr hc'
3120|06|
have e1 : 0 ≤ a*(1-p)^2*t*V p t := by positivity
3121|06|
have e2 : 0 ≤ (1-c)*p^2*U p t*t := by positivity
3122|06|
unfold M Q nextP U V at *
3123|06|
linarith only [e1,e2]
3124|04|
unfold M at h e
3125|04|
constructor <;> intro hx
3126|04|
· linarith only [h,e,mul_le_mul_of_nonneg_left hx (mul_pos hu hv).le]
3127|04|
· linarith only [h,e,mul_lt_mul_of_pos_left hx (mul_pos hu hv)]
3128|02| · have e : Q a b c (nextP p t) ≤ H p t (Q a b c p) := by
3129|06|
have hc0 := sub_nonneg.mpr hc'
3130|06|
have hb0 := sub_nonneg.mpr hb'
3131|06|
have e1 : 0 ≤ (1-c)*p^2*t*(U p t + V p t) := by positivity
3132|06|
have e2 : 0 ≤ (2-b)*p*(1-p)*V p t*t := by positivity
3133|06|
unfold H Q nextP U V at *
3134|06|
linarith only [e1,e2]
3135|04|
unfold H at h e
3136|04|
constructor <;> intro hx
3137|04|
· linarith only [h,e,mul_le_mul_of_nonneg_left hx (sq_nonneg (V p t))]
3138|04|
· linarith only [h,e,mul_lt_mul_of_pos_left hx (pow_pos hv 2)]
3139|00|
3140|00|def probability : {m : ℕ} → Rule m → ℝ → ℝ
3141|02| | 0, f, _ => if f () then 1 else 0
3142|02| | _m+1, f, p => liftB p (probability (part f false) p) (probability (part f true) p)
3143|00|
3144|00|def Increasing : {m : ℕ} → Rule m → Prop
3145|02| | 0, _ => True
3146|02| | _m+1, f => Increasing (part f false) ∧ Increasing (part f true) ∧
3147|06|
∀ i, part f false i = true → part f true i = true
3148|00|
3149|00|variable {m : ℕ}
3150|00|lemma bounds (f : Rule m) (hp : 0 ≤ p) (hq : p ≤ 1) :
3151|04|
0 ≤ probability f p ∧ probability f p ≤ 1 := by
3152|02| induction m with
3153|02| | zero => rw [probability]; split <;> norm_num
3154|02| | succ m ih =>

Lean 4.37.0

17 December 2026

15 / 23


Inverse power indices

APPENDIX / LEAN SOURCE

David Díaz Merino

Shapley/Cross.lean / Shapley/Moments.lean

3155|04|
rw [probability,liftB]
3156|04|
obtain ⟨a1,a2⟩ := ih (part f false)
3157|04|
obtain ⟨b1,b2⟩ := ih (part f true)
3158|04|
have h := sub_nonneg.mpr hq
3159|04|
exact ⟨add_nonneg (mul_nonneg h a1) (mul_nonneg hp b1),
3160|06|
by linarith [mul_le_mul_of_nonneg_left a2 h,mul_le_mul_of_nonneg_left b2 hp]⟩
3161|00|
3162|00|lemma prob_mono (f g : Rule m) (h : ∀ i, f i = true → g i = true)
3163|04|
(hp : 0 ≤ p) (hq : p ≤ 1) : probability f p ≤ probability g p := by
3164|02| induction m with
3165|02| | zero =>
3166|04|
rw [probability,probability]
3167|04|
specialize h ()
3168|04|
cases hf : f () <;> cases hg : g () <;> simp_all
3169|02| | succ m ih =>
3170|04|
rw [probability,probability,liftB,liftB]
3171|04|
exact add_le_add (mul_le_mul_of_nonneg_left (ih _ _ (fun i => h (false,i))) (sub_nonneg.mpr hq))
3172|06|
(mul_le_mul_of_nonneg_left (ih _ _ (fun i => h (true,i))) hp)
3173|00|
3174|00|lemma jump (f : Rule m) (hf : Increasing f) (hp : 0 < p) (hq : p < 1) (ht : 0 ≤ t)
3175|04|
(hv : 0 < V p t) : Jump p t (probability f p) (probability f (nextP p t)) := by
3176|02| induction m with
3177|02| | zero =>
3178|04|
simp only [probability]
3179|04|
split
3180|04|
· right; right; simp [H]
3181|04|
· left; simp [L]
3182|02| | succ m ih =>
3183|04|
rw [Increasing] at hf
3184|04|
rw [probability,probability]
3185|04|
exact step hp hq ht hv (bounds _ hp.le hq.le).1 (bounds _ hp.le hq.le).2
3186|06|
(prob_mono _ _ hf.2.2 hp.le hq.le) (ih _ hf.1) (ih _ hf.2.1)
3187|00|
3188|00|def Cross (f : ℝ → ℝ) := ∀ a b c : ℝ, 0 ≤ a → a ≤ 1 → 0 ≤ b → b ≤ 2 → 0 ≤ c → c ≤ 1 →
3189|02| ∀ x y, 0 < x → x ≤ y → y < 1 →
3190|04|
(Q a b c x ≤ f x → Q a b c y ≤ f y) ∧ (f y ≤ Q a b c y → f x ≤ Q a b c x)
3191|00|
3192|00|theorem crossing (f : Rule m) (hf : Increasing f) : Cross (probability f) := by
3193|02| intro a b c ha ha' hb hb' hc hc' x y hx hxy hy
3194|02| let t := (y-x)/(x*(1-x))
3195|02| have hx' : x < 1 := by linarith
3196|02| have h := sub_pos.mpr hx'
3197|02| have ht : 0 ≤ t := div_nonneg (by linarith) (by positivity)
3198|02| have he : nextP x t = y := by unfold nextP U t; field_simp; ring
3199|02| have hv : 0 < V x t := by
3200|04|
have hh : (1-x)*V x t = 1-y := by rw [← he]; unfold nextP V U; ring
3201|04|
exact pos_of_mul_pos_right (by rw [hh]; linarith : 0 < (1-x)*V x t) h.le
3202|02| have hh := pass hx hx' ht hv (jump f hf hx hx' ht hv) ha ha' hb hb' hc hc'
3203|02| rw [he] at hh
3204|02| exact ⟨hh.1,fun h1 => le_of_not_gt (fun h2 => (hh.2 h2).not_ge h1)⟩
3205|00|
3206|00|end Kurz.SS
4001|00|module
4002|00|public import Shapley.Cross
4003|00|public import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
4004|00|@[expose] public section
4005|00|noncomputable section
4006|00|namespace Kurz.SS
4007|00|open intervalIntegral
4008|00|
4009|00|structure Curve (f : ℝ → ℝ) : Prop where
4010|02| cont : Continuous f
4011|02| range : ∀ x, 0 ≤ x → x ≤ 1 → 0 ≤ f x ∧ f x ≤ 1
4012|02| cross : Cross f
4013|00|
4014|00|variable {f : ℝ → ℝ}
4015|00|def J (f : ℝ → ℝ) (A B lo hi : ℝ) := ∫ x in lo..hi, (A*x-B) * f x
4016|00|
4017|00|def poly (a b c A B x : ℝ) :=
4018|02| (A*(a-b+c))*x^4/4 + (A*(b-2*a)-B*(a-b+c))*x^3/3 +
4019|02| (A*a-B*(b-2*a))*x^2/2 + (-B*a)*x
4020|00|
4021|00|lemma Jq (a b c A B lo hi : ℝ) :
4022|04|
J (Q a b c) A B lo hi = poly a b c A B hi - poly a b c A B lo := by
4023|02| unfold J
4024|02| have he : (fun x => (A*x-B)*Q a b c x) = fun x =>
4025|06|
A*(a-b+c)*x^3 + (A*(b-2*a)-B*(a-b+c))*x^2 +

Lean 4.37.0

17 December 2026

16 / 23


Inverse power indices

David Díaz Merino

Shapley/Moments.lean

APPENDIX / LEAN SOURCE

4026|06|
(A*a-B*(b-2*a))*x + (-B*a) := by funext x; unfold Q; ring
4027|02| rw [he]
4028|02| repeat rw [intervalIntegral.integral_add (by exact Continuous.intervalIntegrable (by fun_prop) _ _)
4029|04|
(by exact Continuous.intervalIntegrable (by fun_prop) _ _)]
4030|02| rw [intervalIntegral.integral_const_mul,intervalIntegral.integral_const_mul,
4031|06|
intervalIntegral.integral_const_mul,integral_pow,integral_pow,integral_id,integral_const]
4032|02| norm_num [poly]
4033|02| ring
4034|00|
4035|00|lemma Jsplit (hf : Curve f) (A B d : ℝ) : J f A B 0 1 = J f A B 0 d + J f A B d 1 := by
4036|02| have h : Continuous fun x => (A*x-B)*f x := by have := hf.cont; fun_prop
4037|02| exact (integral_add_adjacent_intervals (h.intervalIntegrable _ _) (h.intervalIntegrable _ _)).symm
4038|00|
4039|00|lemma estimate (hf : Curve f) (a b c A B lo hi : ℝ)
4040|04|
(hl : lo ≤ hi) (hab : ∀ x, lo < x → x < hi → (A*x-B)*Q a b c x ≤ (A*x-B)*f x) :
4041|04|
poly a b c A B hi - poly a b c A B lo ≤ J f A B lo hi := by
4042|02| rw [← Jq]
4043|02| have h := hf.cont
4044|02| exact integral_mono_on_of_le_Ioo hl
4045|04|
(Continuous.intervalIntegrable (by unfold Q; fun_prop) _ _)
4046|04|
(Continuous.intervalIntegrable (by fun_prop) _ _) (fun x hx => hab x hx.1 hx.2)
4047|00|
4048|00|lemma root_estimate (hf : Curve f) (a b c A B lo hi r : ℝ)
4049|04|
(ha : 0 ≤ a) (ha' : a ≤ 1) (hb : 0 ≤ b) (hb' : b ≤ 2) (hc : 0 ≤ c) (hc' : c ≤ 1)
4050|04|
(hA : 0 ≤ A) (hl : 0 ≤ lo) (hhi : hi ≤ 1) (hle : lo ≤ hi)
4051|04|
(hr : 0 < r) (hr' : r < 1) (hB : A*r=B) (he : Q a b c r = f r) :
4052|04|
poly a b c A B hi - poly a b c A B lo ≤ J f A B lo hi := by
4053|02| apply estimate hf _ _ _ _ _ _ _ hle
4054|02| intro x h1 h2
4055|02| have h := hf.cross a b c ha ha' hb hb' hc hc'
4056|02| rcases le_total x r with hxr|hrx
4057|02| · exact mul_le_mul_of_nonpos_left ((h x r (by linarith) hxr hr').2 he.ge)
4058|06|
(by linarith [mul_le_mul_of_nonneg_left hxr hA])
4059|02| exact mul_le_mul_of_nonneg_left ((h r x hr hrx (by linarith)).1 he.le)
4060|04|
(by linarith [mul_le_mul_of_nonneg_left hrx hA])
4061|00|
4062|00|lemma half (hf : Curve f) (mid : f (1/2) ≤ 1/2) :
4063|04|
1/6 ≤ J f 2 1 0 1 ∨ 0 ≤ J f 4 3 0 1 := by
4064|02| have hh := hf.range (1/2) (by norm_num) (by norm_num)
4065|02| have ht := hf.range (3/4) (by norm_num) (by norm_num)
4066|02| by_cases h : 1/4 ≤ f (1/2)
4067|02| · left
4068|04|
have e := root_estimate hf 0 (4*f (1/2)-1) 1 2 1 0 1 (1/2) le_rfl (by norm_num)
4069|06|
(by linarith) (by linarith) (by norm_num) le_rfl (by norm_num) le_rfl le_rfl
4070|06|
(by norm_num) (by norm_num) (by norm_num) (by norm_num) (by unfold Q; ring)
4071|04|
unfold poly at e
4072|04|
linarith only [e]
4073|02| by_cases h' : 4/9 ≤ f (2/3)
4074|02| · left
4075|04|
have e := root_estimate hf 0 0 (4*f (1/2)) 2 1 0 (2/3) (1/2) le_rfl (by norm_num)
4076|06|
le_rfl (by norm_num) (by linarith) (by linarith) (by norm_num) le_rfl
4077|06|
(by norm_num) (by norm_num) (by norm_num) (by norm_num) (by norm_num) (by unfold Q; ring)
4078|04|
have hq := hf.cross 0 0 1 le_rfl (by norm_num) le_rfl (by norm_num) (by norm_num) le_rfl
4079|04|
have e' := estimate hf 0 0 1 2 1 (2/3) 1 (by norm_num) (by
4080|06|
intro x hx hx'
4081|06|
apply mul_le_mul_of_nonneg_left _ (by linarith)
4082|06|
exact (hq (2/3) x (by norm_num) hx.le hx').1 (by unfold Q; linarith))
4083|04|
rw [Jsplit hf _ _ (2/3)]
4084|04|
unfold poly at e e'
4085|04|
linarith only [e,e']
4086|02| right
4087|02| by_cases h'' : f (3/4) ≤ 9/16
4088|02| · have e := root_estimate hf 0 0 (16/9*f (3/4)) 4 3 0 1 (3/4) le_rfl (by norm_num)
4089|06|
le_rfl (by norm_num) (by linarith) (by linarith) (by norm_num) le_rfl le_rfl
4090|06|
(by norm_num) (by norm_num) (by norm_num) (by norm_num) (by unfold Q; ring)
4091|04|
unfold poly at e
4092|04|
linarith only [e]
4093|02| let d := (16*f (3/4)-9)/7
4094|02| have hd : 0 ≤ d := by unfold d; linarith
4095|02| have hd' : d ≤ 1 := by unfold d; linarith
4096|02| have e := root_estimate hf d (2*d) 1 4 3 (2/3) 1 (3/4) hd hd'
4097|04|
(by linarith) (by linarith) (by norm_num) le_rfl (by norm_num) (by norm_num) le_rfl
4098|04|
(by norm_num) (by norm_num) (by norm_num) (by norm_num) (by unfold Q d; ring)
4099|02| have hq := hf.cross 0 0 1 le_rfl (by norm_num) le_rfl (by norm_num) (by norm_num) le_rfl
4100|02| have e' := estimate hf 0 0 1 4 3 0 (2/3) (by norm_num) (by
4101|04|
intro x hx hx'
4102|04|
apply mul_le_mul_of_nonpos_left _ (by linarith)

Lean 4.37.0

17 December 2026

17 / 23


Inverse power indices

APPENDIX / LEAN SOURCE

David Díaz Merino

Shapley/Moments.lean / Shapley/Pivots.lean

4103|04|
exact (hq x (2/3) hx hx'.le (by norm_num)).2 (by unfold Q; linarith))
4104|02| rw [Jsplit hf _ _ (2/3)]
4105|02| unfold poly at e e'
4106|02| linarith only [hd,e,e']
4107|00|
4108|00|def dual (f : ℝ → ℝ) (x : ℝ) := 1-f (1-x)
4109|00|lemma dual_curve (hf : Curve f) : Curve (dual f) := by
4110|02| constructor
4111|02| · have := hf.cont
4112|04|
unfold dual
4113|04|
fun_prop
4114|02| · intro x hx hx'
4115|04|
have h := hf.range (1-x) (by linarith) (by linarith)
4116|04|
unfold dual
4117|04|
constructor <;> linarith
4118|02| intro a b c ha ha' hb hb' hc hc' x y hx hxy hy
4119|02| have h := hf.cross (1-c) (2-b) (1-a) (by linarith) (by linarith) (by linarith)
4120|04|
(by linarith) (by linarith) (by linarith) (1-y) (1-x) (by linarith) (by linarith) (by linarith)
4121|02| unfold dual Q at *
4122|02| constructor
4123|02| · intro h1; linarith only [h.2 (by linarith)]
4124|02| · intro h1; linarith only [h.1 (by linarith)]
4125|00|
4126|00|def left (f : ℝ → ℝ) := ∫ x in (0:ℝ)..1, (1-x)*f x
4127|00|def right (f : ℝ → ℝ) := ∫ x in (0:ℝ)..1, x*f x
4128|00|
4129|00|lemma identityJ (hf : Curve f) (a b : ℝ) :
4130|04|
J f a b 0 1 = (a-b)*right f - b*left f := by
4131|02| have he : (fun x => (a*x-b)*f x) = fun x => (a-b)*(x*f x)-b*((1-x)*f x) := by
4132|04|
funext; ring
4133|02| have := hf.cont
4134|02| unfold J right left
4135|02| rw [he,intervalIntegral.integral_sub
4136|04|
(Continuous.intervalIntegrable (by fun_prop) _ _)
4137|04|
(Continuous.intervalIntegrable (by fun_prop) _ _),
4138|04|
integral_const_mul,integral_const_mul]
4139|00|
4140|00|lemma dual_left (hf : Curve f) : left (dual f) = 1/2 - right f := by
4141|02| have := hf.cont
4142|02| have h := integral_comp_sub_left (a := 0) (b := 1) (fun x => x*f x) 1
4143|02| norm_num [right] at h
4144|02| have he : (fun x => (1-x)*dual f x) = fun x => (1-x) - (1-x)*f (1-x) := by
4145|04|
funext; unfold dual; ring
4146|02| unfold left right
4147|02| rw [he,intervalIntegral.integral_sub
4148|04|
(Continuous.intervalIntegrable (by fun_prop) _ _)
4149|04|
(Continuous.intervalIntegrable (by fun_prop) _ _),h,
4150|04|
intervalIntegral.integral_sub (Continuous.intervalIntegrable (by fun_prop) _ _)
4151|04|
(Continuous.intervalIntegrable (by fun_prop) _ _),integral_id,integral_const]
4152|02| norm_num
4153|00|
4154|00|lemma dual_right (hf : Curve f) : right (dual f) = 1/2 - left f := by
4155|02| have h := dual_left (dual_curve hf)
4156|02| rw [show dual (dual f) = f by funext x; simp [dual]] at h
4157|02| linarith
4158|00|
4159|00|lemma low_side (hf : Curve f) (mid : f (1/2) ≤ 1/2) :
4160|04|
1/6 ≤ right f-left f ∨ 3*left f ≤ right f := by
4161|02| have h := half hf mid
4162|02| rw [identityJ hf,identityJ hf] at h
4163|02| rcases h with h | h
4164|02| · left; linarith
4165|02| · right; linarith
4166|00|
4167|00|theorem trichotomy (hf : Curve f) : 1/6 ≤ right f-left f ∨ 3*left f ≤ right f ∨
4168|04|
3*(1/2-right f) ≤ 1/2-left f := by
4169|02| by_cases h : f (1/2) ≤ 1/2
4170|02| · exact (low_side hf h).imp_right Or.inl
4171|02| have h' := low_side (dual_curve hf) (by
4172|04|
unfold dual; rw [show (1:ℝ)-1/2=1/2 by norm_num]; linarith)
4173|02| rw [dual_left hf,dual_right hf] at h'
4174|02| rcases h' with h'|h'
4175|02| · left; linarith
4176|02| · right; right; exact h'
4177|00|
4178|00|end Kurz.SS
5001|00|module

Lean 4.37.0

17 December 2026

18 / 23


Inverse power indices

David Díaz Merino

Shapley/Pivots.lean

APPENDIX / LEAN SOURCE

5002|00|public import Shapley.Moments
5003|00|@[expose] public section
5004|00|noncomputable section
5005|00|namespace Kurz.SS
5006|00|open intervalIntegral
5007|00|open scoped Nat
5008|00|variable {m : ℕ}
5009|00|
5010|00|lemma beta (a b : ℕ) :
5011|04|
(∫ x in (0:ℝ)..1, x^a * (1-x)^b) = (a.factorial:ℝ)*b.factorial / (a+b+1).factorial := by
5012|02| induction b generalizing a with
5013|02| | zero =>
5014|04|
simp only [pow_zero,mul_one,Nat.factorial_zero,Nat.add_zero,integral_pow]
5015|04|
rw [Nat.factorial_succ]
5016|04|
push_cast
5017|04|
have h : (0:ℝ) < a.factorial := by exact_mod_cast Nat.factorial_pos a
5018|04|
simp only [one_pow,zero_pow (Nat.succ_ne_zero a),sub_zero]
5019|04|
field_simp
5020|02| | succ b ih =>
5021|04|
have he : (fun x : ℝ => x^a * (1-x)^(b+1)) =
5022|08|
fun x => x^a*(1-x)^b - x^(a+1)*(1-x)^b := by
5023|06|
funext x; simp only [pow_succ]; ring
5024|04|
rw [he,intervalIntegral.integral_sub
5025|06|
(Continuous.intervalIntegrable (by fun_prop) _ _)
5026|06|
(Continuous.intervalIntegrable (by fun_prop) _ _),ih,ih,
5027|06|
show a+1+b+1 = a+b+1+1 by omega,show a+(b+1)+1 = a+b+1+1 by omega,
5028|06|
Nat.factorial_succ (a+b+1),Nat.factorial_succ a,Nat.factorial_succ b]
5029|04|
have h : (0:ℝ) < (a+b+1).factorial := by exact_mod_cast Nat.factorial_pos _
5030|04|
push_cast
5031|04|
field_simp
5032|04|
ring
5033|00|
5034|00|def swings : {m : ℕ} → ℕ → ℕ → Rule m → Rule m → ℕ
5035|02| | 0, a,b,f,g => if f () = false ∧ g () = true then a.factorial*b.factorial else 0
5036|02| | _m+1, a,b,f,g =>
5037|04|
swings a (b+1) (part f false) (part g false) +
5038|04|
swings (a+1) b (part f true) (part g true)
5039|00|
5040|00|def rest : {m : ℕ} → ℕ → ℕ → Rule m → ℕ
5041|02| | 0, _,_,_ => 0
5042|02| | _m+1, a,b,f => swings a b (part f false) (part f true) +
5043|04|
rest a (b+1) (part f false) + rest (a+1) b (part f true)
5044|00|
5045|00|def slope : {m : ℕ} → Rule m → ℝ → ℝ
5046|02| | 0, _,_ => 0
5047|02| | _m+1, f,x => probability (part f true) x - probability (part f false) x +
5048|04|
(1-x)*slope (part f false) x + x*slope (part f true) x
5049|00|
5050|00|lemma prob_cont (f : Rule m) : Continuous (probability f) := by
5051|02| induction m with
5052|02| | zero => simp only [show probability f = fun _ => if f () then 1 else 0 by rfl]; fun_prop
5053|02| | succ m ih =>
5054|04|
have := ih (part f true)
5055|04|
have := ih (part f false)
5056|04|
change Continuous (fun x => liftB x (probability (part f false) x) (probability (part f true) x))
5057|04|
unfold liftB
5058|04|
fun_prop
5059|00|
5060|00|lemma slope_cont (f : Rule m) : Continuous (slope f) := by
5061|02| induction m with
5062|02| | zero => exact continuous_const
5063|02| | succ m ih =>
5064|04|
have := ih (part f true)
5065|04|
have := ih (part f false)
5066|04|
have := prob_cont (part f false)
5067|04|
have := prob_cont (part f true)
5068|04|
change Continuous (fun x => probability (part f true) x - probability (part f false) x +
5069|06|
(1-x)*slope (part f false) x + x*slope (part f true) x)
5070|04|
fun_prop
5071|00|
5072|00|lemma prob_deriv (f : Rule m) (x : ℝ) : HasDerivAt (probability f) (slope f x) x := by
5073|02| induction m with
5074|02| | zero => exact hasDerivAt_const _ _
5075|02| | succ m ih =>
5076|04|
have h := (((hasDerivAt_const x (1:ℝ)).sub (hasDerivAt_id' x)).mul (ih (part f false))).add
5077|06|
((hasDerivAt_id' x).mul (ih (part f true)))
5078|04|
rw [slope]

Lean 4.37.0

17 December 2026

19 / 23


Inverse power indices

David Díaz Merino

Shapley/Pivots.lean

APPENDIX / LEAN SOURCE

5079|04|
convert h using 1
5080|04|
<;> first | rfl | (simp only [Pi.sub_apply]; ring)
5081|00|
5082|00|def moment (a b : ℕ) (f : ℝ → ℝ) := ∫ x in (0:ℝ)..1, x^a*(1-x)^b*f x
5083|00|
5084|00|lemma moment_split (a b : ℕ) (f g : ℝ → ℝ) (hf : Continuous f) (hg : Continuous g) :
5085|04|
moment a b (fun x => liftB x (f x) (g x)) =
5086|04|
moment a (b+1) f + moment (a+1) b g := by
5087|02| unfold moment
5088|02| rw [← intervalIntegral.integral_add (Continuous.intervalIntegrable (by fun_prop) _ _)
5089|04|
(Continuous.intervalIntegrable (by fun_prop) _ _)]
5090|02| apply integral_congr
5091|02| intro x _
5092|02| dsimp [liftB]
5093|02| simp only [pow_succ]
5094|02| ring
5095|00|
5096|00|lemma swings_integral (a b : ℕ) (f g : Rule m) (h : ∀ i, f i = true → g i = true) :
5097|04|
moment a b (fun x => probability g x - probability f x) =
5098|04|
(swings a b f g:ℝ) / (a+b+m+1).factorial := by
5099|02| induction m generalizing a b with
5100|02| | zero =>
5101|04|
specialize h ()
5102|04|
unfold moment
5103|04|
simp only [probability,swings,Nat.add_zero]
5104|04|
cases hf : f () <;> cases hg : g () <;> simp_all [beta]
5105|02| | succ m ih =>
5106|04|
have he : (fun x => probability g x - probability f x) =
5107|08|
(fun x => liftB x (probability (part g false) x - probability (part f false) x)
5108|10|
(probability (part g true) x - probability (part f true) x)) := by
5109|06|
funext x; rw [probability,probability]; unfold liftB; ring
5110|04|
rw [he,moment_split a b (fun x => probability (part g false) x - probability (part f false) x)
5111|06|
(fun x => probability (part g true) x - probability (part f true) x)
5112|06|
((prob_cont _).sub (prob_cont _)) ((prob_cont _).sub (prob_cont _)),
5113|06|
ih _ _ (part f false) (part g false) (fun i => h (false,i)),
5114|06|
ih _ _ (part f true) (part g true) (fun i => h (true,i)),
5115|06|
show a+(b+1)+m+1=a+b+(m+1)+1 by omega,show a+1+b+m+1=a+b+(m+1)+1 by omega,
5116|06|
← add_div,swings,Nat.cast_add]
5117|00|
5118|00|lemma moment_add (a b : ℕ) (f g : ℝ → ℝ) (hf : Continuous f) (hg : Continuous g) :
5119|04|
moment a b (fun x => f x + g x) = moment a b f + moment a b g := by
5120|02| unfold moment
5121|02| simp only [mul_add]
5122|02| exact intervalIntegral.integral_add (Continuous.intervalIntegrable (by fun_prop) _ _)
5123|04|
(Continuous.intervalIntegrable (by fun_prop) _ _)
5124|00|
5125|00|lemma rest_integral (a b : ℕ) (f : Rule m) (h : Increasing f) :
5126|04|
moment a b (slope f) = (rest a b f:ℝ) / (a+b+m).factorial := by
5127|02| induction m generalizing a b with
5128|02| | zero =>
5129|04|
have : slope f = fun _ => 0 := rfl
5130|04|
simp [moment,this,rest]
5131|02| | succ m ih =>
5132|04|
rw [Increasing] at h
5133|04|
have he : slope f = fun x =>
5134|08|
(probability (part f true) x - probability (part f false) x) +
5135|08|
liftB x (slope (part f false) x) (slope (part f true) x) := by
5136|06|
funext x; rw [slope,liftB]; ring
5137|04|
have h1 := slope_cont (part f false)
5138|04|
have h2 := slope_cont (part f true)
5139|04|
rw [he,moment_add _ _ (fun x => probability (part f true) x - probability (part f false) x)
5140|06|
(fun x => liftB x (slope (part f false) x) (slope (part f true) x))
5141|06|
((prob_cont _).sub (prob_cont _)) (by unfold liftB; fun_prop),
5142|06|
swings_integral _ _ _ _ h.2.2,moment_split _ _ _ _ h1 h2,
5143|06|
ih _ _ _ h.1, ih _ _ _ h.2.1,rest,
5144|06|
show a+(b+1)+m=a+b+m+1 by omega,show a+1+b+m=a+b+m+1 by omega,
5145|06|
show a+b+(m+1)=a+b+m+1 by omega]
5146|04|
push_cast
5147|04|
ring
5148|00|
5149|00|lemma efficiency (f : Rule m) (h : Increasing f) :
5150|04|
(rest 0 0 f:ℝ) / m.factorial = probability f 1 - probability f 0 := by
5151|02| have hh := rest_integral 0 0 f h
5152|02| simp only [moment,pow_zero,one_mul,Nat.zero_add] at hh
5153|02| rw [← hh]
5154|02| exact integral_eq_sub_of_hasDerivAt (fun x _ => prob_deriv f x)
5155|04|
((slope_cont f).intervalIntegrable _ _)

Lean 4.37.0

17 December 2026

20 / 23


Inverse power indices

David Díaz Merino

Shapley/Pivots.lean / Shapley.lean

APPENDIX / LEAN SOURCE

5156|00|
5157|00|def join (f g : Rule m) : Rule (m+1) :=
5158|02| fun i => if (show Bool × Cube m from i).1 then g (show Bool × Cube m from i).2
5159|04|
else f (show Bool × Cube m from i).2
5160|00|
5161|00|
5162|00|lemma prob_curve (f : Rule m) (h : Increasing f) : Curve (probability f) :=
5163|02| ⟨prob_cont f, fun _ => bounds f, crossing f h⟩
5164|00|
5165|00|end Kurz.SS
6001|00|module
6002|00|public import Shapley.Pivots
6003|00|@[expose] public section
6004|00|noncomputable section
6005|00|namespace Kurz.SS
6006|00|open intervalIntegral
6007|00|variable {m : ℕ}
6008|00|
6009|00|def ballot : (m : ℕ) → Bool → Cube m
6010|02| | 0, _ => ()
6011|02| | n+1, b => (b,ballot n b)
6012|00|
6013|00|lemma endpoints (f : Rule m) :
6014|04|
probability f 0 = (if f (ballot m false) then 1 else 0) ∧
6015|04|
probability f 1 = (if f (ballot m true) then 1 else 0) := by
6016|02| induction m with
6017|02| | zero => exact ⟨rfl,rfl⟩
6018|02| | succ m ih =>
6019|04|
rw [probability,probability,liftB,liftB,(ih (part f false)).1,(ih (part f true)).2]
6020|04|
simp [part,ballot]
6021|04|
exact ⟨rfl,rfl⟩
6022|00|
6023|00|lemma pair (f g : Rule m) (h : ∀ i, f i = true → g i = true) :
6024|04|
(swings 0 1 f g:ℝ)/(m+2).factorial = left (probability g) - left (probability f) ∧
6025|04|
(swings 1 0 f g:ℝ)/(m+2).factorial = right (probability g) - right (probability f) := by
6026|02| have h0 := swings_integral 0 1 f g h
6027|02| have h1 := swings_integral 1 0 f g h
6028|02| have := prob_cont f
6029|02| have := prob_cont g
6030|02| simp only [moment,pow_zero,pow_one,one_mul,mul_one,Nat.zero_add,Nat.add_zero,
6031|04|
show 1+m+1=m+2 by omega,mul_sub] at h0 h1
6032|02| unfold left right
6033|02| rw [← h0,← h1]
6034|02| constructor <;> exact intervalIntegral.integral_sub
6035|04|
(Continuous.intervalIntegrable (by fun_prop) _ _) (Continuous.intervalIntegrable (by fun_prop) _ _)
6036|00|
6037|00|lemma nonneg {f : ℝ → ℝ} (hf : Curve f) : 0 ≤ left f ∧ right f ≤ 1/2 ∧ 0 ≤ right f := by
6038|02| have h (g : ℝ → ℝ) (hg : Curve g) : 0 ≤ left g := by
6039|04|
exact integral_nonneg (by norm_num) (fun x hx =>
6040|06|
mul_nonneg (sub_nonneg.mpr hx.2) (hg.range x hx.1 hx.2).1)
6041|02| have he := h (dual f) (dual_curve hf)
6042|02| rw [dual_left hf] at he
6043|02| exact ⟨h f hf,by linarith,integral_nonneg (by norm_num)
6044|04|
(fun x hx => mul_nonneg hx.1 (hf.range x hx.1 hx.2).1)⟩
6045|00|
6046|00|lemma scalar {f g : ℝ → ℝ} (hf : Curve f) (hg : Curve g)
6047|04|
{A B C u : ℝ} (hu : 0 ≤ u) (ha : A = 1 - right f - right g - u)
6048|04|
(hb : B = left f + left g - u) (hc : A+B+C = 1) :
6049|04|
1/3 ≤ |A-3/4| + |B-1/4| + C := by
6050|02| have h1 := neg_le_abs (A-3/4)
6051|02| have h2 := le_abs_self (A-3/4)
6052|02| have h3 := neg_le_abs (B-1/4)
6053|02| have h4 := le_abs_self (B-1/4)
6054|02| obtain ⟨a,b,c⟩ := nonneg hf
6055|02| obtain ⟨d,e,h⟩ := nonneg hg
6056|02| rcases trichotomy hf with hx|hx|hx <;>
6057|04|
rcases trichotomy hg with hy|hy|hy <;> linarith
6058|00|
6059|00|end Kurz.SS
6060|00|
6061|00|namespace Kurz.Game
6062|00|open SS
6063|00|variable {m : ℕ} (g : Game m)
6064|00|
6065|00|structure Simple : Prop where
6066|02| low : Increasing g.lo
6067|02| first : Increasing g.x

Lean 4.37.0

17 December 2026

21 / 23


Inverse power indices

David Díaz Merino

Shapley.lean

APPENDIX / LEAN SOURCE
6068|02| second : Increasing g.y
6069|02| high : Increasing g.hi
6070|02| loses : g.lo (ballot m false) = false
6071|02| wins : g.hi (ballot m true) = true
6072|00|
6073|00|def table : Rule (m+2) := join (join g.lo g.y) (join g.x g.hi)
6074|00|def pivotA := swings 0 1 g.lo g.x + swings 1 0 g.y g.hi
6075|00|def pivotB := swings 0 1 g.lo g.y + swings 1 0 g.x g.hi
6076|00|def pivotOthers := rest 0 2 g.lo + rest 1 1 g.y + rest 1 1 g.x + rest 2 0 g.hi
6077|00|
6078|00|def ssA := (g.pivotA:ℝ)/(m+2).factorial
6079|00|def ssB := (g.pivotB:ℝ)/(m+2).factorial
6080|00|def ssOthers := (g.pivotOthers:ℝ)/(m+2).factorial
6081|00|def ssDistance := |g.ssA - 3/4| + |g.ssB - 1/4| + g.ssOthers
6082|00|
6083|00|lemma efficient (h : g.Simple) : g.ssA + g.ssB + g.ssOthers = 1 := by
6084|02| have hi : Increasing g.table := by
6085|04|
refine ⟨⟨h.low,h.second,g.ly⟩,⟨h.first,h.high,g.xh⟩,?_⟩
6086|04|
intro i
6087|04|
change Bool × Cube m at i
6088|04|
obtain ⟨b,i⟩ := i
6089|04|
cases b
6090|04|
· exact g.lx i
6091|04|
· exact g.yh i
6092|02| have e := efficiency g.table hi
6093|02| rw [(endpoints _).1,(endpoints _).2,show g.table (ballot _ false) = false from h.loses,
6094|04|
show g.table (ballot _ true) = true from h.wins] at e
6095|02| have he : rest 0 0 g.table = g.pivotA + g.pivotB + g.pivotOthers := by
6096|04|
change g.pivotA + (swings 0 1 g.lo g.y + rest 0 2 g.lo + rest 1 1 g.y) +
6097|06|
(swings 1 0 g.x g.hi + rest 1 1 g.x + rest 2 0 g.hi) = _
6098|04|
unfold pivotB pivotOthers
6099|04|
omega
6100|02| rw [he] at e
6101|02| unfold ssA ssB ssOthers
6102|02| rw [← add_div,← add_div,← Nat.cast_add,← Nat.cast_add]
6103|02| simpa using e
6104|00|
6105|00|theorem kurz_shapley (h : g.Simple) : 1/3 ≤ g.ssDistance := by
6106|02| have h0 := prob_curve g.lo h.low
6107|02| have h1 := prob_curve g.x h.first
6108|02| have h2 := prob_curve g.y h.second
6109|02| have h3 := prob_curve g.hi h.high
6110|02| let u := left (probability g.lo) + (1/2 - right (probability g.hi))
6111|02| have hu : 0 ≤ u := add_nonneg (nonneg h0).1 (sub_nonneg.mpr (nonneg h3).2.1)
6112|02| apply SS.scalar (dual_curve h1) h2 hu _ _ (g.efficient h)
6113|02| · unfold ssA pivotA u
6114|04|
rw [Nat.cast_add,add_div,(pair _ _ g.lx).1,(pair _ _ g.yh).2,dual_right h1]
6115|04|
ring
6116|02| · unfold ssB pivotB u
6117|04|
rw [Nat.cast_add,add_div,(pair _ _ g.ly).1,(pair _ _ g.xh).2,dual_left h1]
6118|04|
ring
6119|00|
6120|00|theorem kurz_conjecture_one (h : g.Simple) :
6121|04|
1/3 ≤ g.ssDistance ∧ ((ratio m).1:ℝ) / (ratio m).2 ≤ g.distance :=
6122|02| ⟨g.kurz_shapley h,g.kurz_simple ⟨_,_,h.loses,h.wins⟩⟩
6123|00|
6124|00|-- Quota 2 and weights 2,1,1 followed by any number of zero weights.
6125|00|def exampleRule (n : ℕ) : Game (n+1) where
6126|02| lo := fun _ => false
6127|02| x := fun _ => true
6128|02| y := join (fun _ => false) (fun _ => true)
6129|02| hi := fun _ => true
6130|02| lx := by intros; rfl
6131|02| ly := by intro _ h; contradiction
6132|02| xh := by intros; rfl
6133|02| yh := by intros; rfl
6134|00|
6135|00|lemma incConst (n : ℕ) (b : Bool) : Increasing (m := n) (fun _ => b) := by
6136|02| induction n with
6137|02| | zero => trivial
6138|02| | succ n ih => exact ⟨ih,ih,fun _ h => h⟩
6139|00|
6140|00|lemma probConst (n : ℕ) (b : Bool) (x : ℝ) :
6141|04|
probability (m := n) (fun _ => b) x = (if b then 1 else 0) := by
6142|02| induction n with
6143|02| | zero => rfl
6144|02| | succ n ih =>

Lean 4.37.0

17 December 2026

22 / 23


Inverse power indices

David Díaz Merino

Shapley.lean / Check.lean

APPENDIX / LEAN SOURCE

6145|04|
rw [probability,liftB]
6146|04|
unfold part
6147|04|
rw [ih]
6148|04|
ring
6149|00|
6150|00|theorem sharp (n : ℕ) : (exampleRule n).Simple ∧ (exampleRule n).ssDistance = 1/3 := by
6151|02| let e := exampleRule n
6152|02| have hs : e.Simple := ⟨incConst _ false,incConst _ true,
6153|04|
⟨incConst n false,incConst n true,fun _ _ => rfl⟩,incConst _ true,rfl,rfl⟩
6154|02| refine ⟨hs,?_⟩
6155|02| have hy : probability e.y = fun x => x := by
6156|04|
funext x
6157|04|
rw [probability,liftB]
6158|04|
change (1-x)*probability (m:=n) (fun _ => false) x +
6159|06|
x*probability (m:=n) (fun _ => true) x = x
6160|04|
simp [probConst]
6161|02| have h0 : probability e.lo = fun _ => 0 := funext (probConst _ false)
6162|02| have h1 : probability e.x = fun _ => 1 := funext (probConst _ true)
6163|02| have h2 : probability e.hi = fun _ => 1 := funext (probConst _ true)
6164|02| have a : e.ssA = 2/3 := by
6165|04|
unfold ssA pivotA
6166|04|
rw [Nat.cast_add,add_div,(pair _ _ e.lx).1,(pair _ _ e.yh).2,h0,h1,h2,hy]
6167|04|
unfold left right
6168|04|
simp only [mul_zero,mul_one,← pow_two,intervalIntegral.integral_zero,
6169|06|
intervalIntegral.integral_sub (continuous_const.intervalIntegrable _ _)
6170|08|
(continuous_id'.intervalIntegrable _ _),
6171|08|
integral_id,integral_pow,intervalIntegral.integral_const]
6172|04|
norm_num
6173|02| have b : e.ssB = 1/6 := by
6174|04|
unfold ssB pivotB
6175|04|
rw [Nat.cast_add,add_div,(pair _ _ e.ly).1,(pair _ _ e.xh).2,h0,h1,h2,hy]
6176|04|
unfold left right
6177|04|
simp only [mul_zero,sub_mul,one_mul,← pow_two,intervalIntegral.integral_zero]
6178|04|
norm_num
6179|02| have c := e.efficient hs
6180|02| rw [a,b] at c
6181|02| change e.ssDistance = _
6182|02| rw [ssDistance,a,b,show e.ssOthers = 1/6 by linarith]
6183|02| norm_num
6184|00|
6185|00|end Kurz.Game
7001|00|import Kurz
7002|00|import Shapley
7003|00|#check Kurz.Game.kurz_conjecture_one
7004|00|#print axioms Kurz.Game.kurz_conjecture_one
7005|00|#print axioms Kurz.Game.kurz_shapley
7006|00|#print axioms Kurz.Game.efficient
7007|00|#print axioms Kurz.SS.crossing
7008|00|#print axioms Kurz.Game.kurz_simple
7009|00|#print axioms Kurz.Game.kurz_banzhaf
7010|00|#print axioms Kurz.cube_bound
7011|00|#check Kurz.Game.kurz_banzhaf
7012|00|#eval (List.range 17).map (fun m => (m+2,Kurz.ratio m))
7013|00|#print axioms Kurz.Game.sharp

Lean 4.37.0

17 December 2026

23 / 23
