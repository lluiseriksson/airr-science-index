# Unique completion near the matching bound for five-sets

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3VSHR83WYR88D8BH/](https://airr.science/papers/ARR-2026-3VSHR83WYR88D8BH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3VSHR83WYR88D8BH/ARR-2026-3VSHR83WYR88D8BH-v1.pdf](https://airr.science/papers/ARR-2026-3VSHR83WYR88D8BH/ARR-2026-3VSHR83WYR88D8BH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3VSHR83WYR88D8BH` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Javi Lopez
- **Subjects:** Combinatorics, Formalized mathematics
- **Keywords:** Erdos matching conjecture, Erdos Problem 1020, unique completion, stability, five-uniform hypergraphs, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.30/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263vshr83wyr88d8bh.v1](https://n2t.net/ark:/77985/a1arr20263vshr83wyr88d8bh.v1)

## How to Cite

> Javi Lopez (2026). Unique completion near the matching bound for five-sets. AIRR.SCIENCE, ARR-2026-3VSHR83WYR88D8BH (v1). https://airr.science/papers/ARR-2026-3VSHR83WYR88D8BH/

```bibtex
@article{arr_2026_3vshr83wyr88d8bh,
  author  = {Javi Lopez},
  title   = {{Unique completion near the matching bound for five-sets}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3VSHR83WYR88D8BH (v1)},
  url     = {https://airr.science/papers/ARR-2026-3VSHR83WYR88D8BH/},
}
```

## Abstract

Let F be a family of five-element subsets of an n-element set with no seven pairwise disjoint members. If its size is within eleven of the maximum, then F is obtained from a unique maximum family by deleting members. We give an exact count of the labelled families at each such deficit. The proof uses integer rounding in a trace inequality and a construction of disjoint sets that survives deletions. Both statements are formalized in Lean 4.

## Full Text

EXTREMAL COMBINATORICS /

16 December 2026

Unique completion near the matching
bound for five-sets
Javi Lopez
Abstract. Let ℱ be a family of five-element subsets of an 𝑛-element set with no seven pairwise
disjoint members. If its size is within eleven of the maximum, then ℱ is obtained from a unique
maximum family by deleting members. We give an exact count of the labelled families at each
such deficit. The proof uses integer rounding in a trace inequality and a construction of disjoint
sets that survives deletions. Both statements are formalized in Lean 4.

1

The result

Call a family ℱ ⊆ ([𝑛]
5 ) admissible if its matching number is at most six. Let 𝑓 (𝑛) be the greatest
size of such a family. For sets 𝑇, 𝐶 ⊆ [𝑛] put
𝑇
𝒦(𝑇) = ( ),
5

𝒮(𝐶) = {𝐴 ∈ ([𝑛]
5 ) ∶ 𝐴 ∩ 𝐶 ≠ ∅}.

We use the following maximum and equality cases from [2, Theorem 1, 𝑘 = 7]. Write 𝑏 =
min(𝑛, 34).
Ground set

𝑓 (𝑛)

All maximum families

𝑛 ≤ 37

(5𝑏)

𝒦(𝑇) with |𝑇| = 𝑏

𝑛 ≥ 38

(𝑛5) − (𝑛−6
5 )

𝒮(𝐶) with |𝐶| = 6

Theorem 1. For every 𝑛 ≥ 0, each admissible ℱ with |ℱ | ≥ 𝑓 (𝑛) − 11 is contained in exactly one
admissible family of size 𝑓 (𝑛).
Corollary 2. For 0 ≤ 𝑡 ≤ min(11, 𝑓 (𝑛)), the number of admissible families of size 𝑓 (𝑛) − 𝑡 on the
labelled set [𝑛] is
𝑛
𝑓 (𝑛) ⎧
) 𝑛 ≤ 37,
{(
(
) ⎨ 𝑛min(𝑛,34)
𝑡
{
𝑛 ≥ 38.
⎩( 6 )
For example, at 𝑛 = 38 any admissible family of 300 555 members determines six points. Adding
the eleven missing five-sets that meet these points is the only way to reach 300 566.
The Lean proofs, certificate, source files and verification instructions are at
github.com/Javilop/erdos-1020-unique-completion.

1


EXTREMAL SET THEORY

2

Unique completion for five-sets

Traces on 34 points

We use the standard shift from 𝑗 to 𝑖, with 𝑖 < 𝑗. Replace 𝑗 by 𝑖 in a member containing 𝑗 but not
𝑖 exactly when the resulting set is absent. A shift preserves the size of the family and cannot
increase its matching number. Indeed, a disjoint subfamily containing a changed set contains
just one such set. Restore its original 𝑗. If a second member uses 𝑗, the partner of that member
using 𝑖 must have been present before the shift. Use this partner to restore disjointness. Each
effective shift decreases the sum of the labels in all members. Repeated shifts thus produce a
family fixed by every shift, which we call shifted.
Suppose first that ℱ is shifted and 𝑛 > 34. Put 𝐵 = [34], 𝑢 = 𝑛 − 34 and
𝐷𝑗 = {𝑋 ∈ (𝐵𝑗) ∶ some 𝐴 ∈ ℱ satisfies 𝐴 ∩ 𝐵 ⊆ 𝑋},

𝑑𝑗 = |𝐷𝑗 |.

𝐵
Write ℎ = 𝑑4 , 𝒴 = (𝐵5) \ 𝐷5 , 𝑦 = |𝒴| and 𝐿 = (34
5 ) = 278 256. Shiftedness gives 𝐷5 = ℱ ∩ ( 5 ) by
bringing exterior points into 𝐵.

Inputs from the matching bound.
[2, Sections 2–5, 7–8]. Set
34
28
𝑠𝑗 = ( ) − ( ),
𝑗
𝑗

For clarity we record precisely the inequalities used from

(𝑠1 , 𝑠2 , 𝑠3 , 𝑠4 ) = (6, 183, 2708, 25 901),

28
𝑄 = ( ) = 98 280.
5

The two-layer certificate at (5, 7) gives 𝑄ℎ ≤ 𝑠4 𝑦. The shadow estimates for the trace layers give
0 ≤ ℎ ≤ 𝑠4 ,

𝑑0 = 0,

𝑑𝑗 ≤

ℎ
𝑠
𝑠4 𝑗

(1 ≤ 𝑗 ≤ 3).

(1)

If ℎ = 𝑠4 , then 𝑦 ≥ 𝑄. Every four-set in the lower shadow of 𝒴 is absent from 𝐷4 , so the shadow
has size at most (28
4 ). By [2, Lemma 6], 𝒴 contains every five-set on some 28-set 𝑅 ⊂ 𝐵. No trace
can lie in 𝑅, since extending it inside 𝑅 to a five-set would give a member of 𝐷5 in 𝒴. Therefore
ℎ = 𝑠4
Counting by traces.

⟹

ℱ ⊆ 𝒮(𝐵 \ 𝑅).

(2)

Allowing every possible exterior completion of each trace gives
𝑢
𝑢
𝑢
|ℱ | ≤ 𝐿 − 𝑦 + ℎ𝑢 + 𝑑3 ( ) + 𝑑2 ( ) + 𝑑1 ( ).
2
3
4

(3)

For the family meeting six fixed points of 𝐵 the right side is exact. Its size 𝑆(𝑛) = (𝑛5) − (𝑛−6
5 ) is
thus
𝑢
𝑢
𝑢
(4)
𝑆(𝑛) = 𝐿 − 𝑄 + 𝑠4 𝑢 + 𝑠3 ( ) + 𝑠2 ( ) + 𝑠1 ( ).
4
3
2
Equations (1)–(4) and 𝑄ℎ ≤ 𝑠4 𝑦 are the only trace estimates used below.

Javi Lopez / 16 December 2026

2


EXTREMAL SET THEORY

3

Unique completion for five-sets

Rounding and disjoint transversals

Assume that |ℱ | ≥ 𝑓 (𝑛) − 11 and that ℱ is shifted.
The side 𝑛 ≥ 38. Here 𝑢 ≥ 4 and 𝑓 (𝑛) = 𝑆(𝑛). Suppose 𝑎 = 𝑠4 − ℎ > 0. Each of the three
bounds for 𝑑𝑗 in (1) is then strictly below the integer 𝑠𝑗 . Hence 𝑠𝑗 − 𝑑𝑗 ≥ 1 for 𝑗 = 1, 2, 3. The
certificate gives
𝑄
𝑄 − 𝑦 ≤ 𝑎 < 4𝑎 ≤ 𝑢𝑎.
𝑠4
Thus 𝑢𝑎 + 𝑦 − 𝑄 is a positive integer. Subtracting (3) from (4) shows that
𝑢
𝑢
𝑢
𝑆(𝑛) − |ℱ | ≥ 1 + ( ) + ( ) + ( ) ≥ 1 + 6 + 4 + 1 = 12.
2
3
4
This contradicts the assumed deficit. Consequently ℎ = 𝑠4 , and (2) gives containment in a
maximum family. The integer step explains the uniform allowance of eleven deletions in the
theorem.
The side 35 ≤ 𝑛 ≤ 37.
gives

Here 𝑓 (𝑛) = 𝐿. Combining the same inequalities without rounding
|ℱ | ≤ 𝐿 +

ℎ
(𝑆(𝑛) − 𝐿).
𝑠4

Since 𝑆(𝑛) ≤ 𝑆(37) = 265 986, we obtain 12 270ℎ ≤ 11 ⋅ 25 901, so ℎ ≤ 23. Equation (1) now
gives 𝑑3 ≤ 2 and 𝑑2 = 𝑑1 = 0. With 𝑢 ≤ 3, (3) implies
𝑦 ≤ 11 + 3 ⋅ 23 + 3 ⋅ 2 = 86.
We use the following elementary observation to rule out even a single member leaving the
ground set 𝐵.
Lemma 3. Arrange 5𝑞 distinct points in five rows of length 𝑞, where 𝑞 ≥ 1. If fewer than 𝑞4 transversals
have been removed, there are still 𝑞 pairwise disjoint transversals. Each transversal uses one point in each
row.
Proof. Index each row by ℤ/𝑞ℤ. For 𝑎 = (𝑎1 , 𝑎2 , 𝑎3 , 𝑎4 ) ∈ (ℤ/𝑞ℤ)4 , take together the 𝑞 transversals whose column indices are
(𝑡, 𝑡 + 𝑎1 , 𝑡 + 𝑎2 , 𝑡 + 𝑎3 , 𝑡 + 𝑎4 ),

𝑡 ∈ ℤ/𝑞ℤ.

They partition the points. Every transversal belongs to exactly one such partition, since its first
column index determines 𝑡 and the remaining indices determine 𝑎. Fewer than 𝑞4 deletions
cannot damage all 𝑞4 partitions.

Javi Lopez / 16 December 2026

3


EXTREMAL SET THEORY

4

Unique completion for five-sets

Reversing a shift after deletions

If 𝐸 ∈ ℱ leaves 𝐵, then |𝐵 \ 𝐸| ≥ 30. On thirty of these points take five rows of length six. At
most 86 < 64 transversals are missing from ℱ . Lemma 3 gives six disjoint members avoiding 𝐸,
which is impossible. Hence ℱ ⊆ 𝒦(𝐵) for 35 ≤ 𝑛 ≤ 37. The case 𝑛 ≤ 34 is immediate since the
full layer is admissible. This proves existence for every shifted family.
0

1

row 0

2

3

4

row 1

One of the 54 partitions for 𝑞 = 5
𝑎 = (2, 1, 4, 3)

row 2

𝑡=0

row 3

Three further transversals in grey

𝑡=1

row 4

Lemma 4. Suppose 𝑛 ≥ 35 and one shift 𝑗 → 𝑖 takes an admissible family ℱ to 𝒩 ⊆ ℳ, where ℳ is a
maximum family and |ℳ \ 𝒩| ≤ 11. If 𝜎 swaps 𝑖 and 𝑗, then ℱ ⊆ ℳ or 𝜎(ℱ ) ⊆ ℳ.
Proof. For a four-set 𝐴 avoiding 𝑖, 𝑗, write 𝑖𝐴 = 𝐴∪{𝑖} and define 𝑗𝐴 similarly. Consider four-sets
satisfying
𝑖𝐴 ∈ ℳ,
𝑗𝐴 ∉ ℳ.
Call such a four-set present if 𝑖𝐴 ∈ 𝒩. For each present 𝐴, exactly one of 𝑖𝐴, 𝑗𝐴 belonged to ℱ .
Call this choice its orientation.
If ℱ ⊈ ℳ, some member outside ℳ must have changed during the shift. It is 𝑗𝐴 for a present
𝐴 oriented towards 𝑗. If 𝜎(ℱ ) ⊈ ℳ, some member of ℱ has its swapped partner outside ℳ. A
member 𝑗𝐴 of ℱ always has 𝑖𝐴 ∈ 𝒩, so the offending member must be 𝑖𝐵 with 𝑗𝐵 ∉ ℳ. Thus 𝐵
is present and oriented towards 𝑖.
We show that disjoint present four-sets must have the same orientation. For two such sets
𝐴, 𝐵, exclude 𝐴∪𝐵∪{𝑖, 𝑗} and look for five disjoint members of 𝒩 on the remaining points. These
also belong to ℱ , since the shift fixes membership away from 𝑖, 𝑗. The construction depends on
the type of ℳ.
• If ℳ = 𝒦(𝑇), then |𝑇| = 34, 𝑖 ∈ 𝑇, 𝑗 ∉ 𝑇 and 𝐴, 𝐵 ⊆ 𝑇 \ {𝑖}. At least 34 − 1 − 8 = 25 points
of 𝑇 remain. Divide 25 of them into five rows of length five.
• If ℳ = 𝒮(𝐶), then 𝑖 ∈ 𝐶, 𝑗 ∉ 𝐶 and 𝐴, 𝐵 avoid 𝐶. The remaining points include the five
points of 𝐶 \ {𝑖} and at least 𝑛 − 10 − 5 ≥ 23 other points. Use these five centres as the first
row and any twenty of the other points for the next four rows.
In either case every transversal is in ℳ. Since at most eleven are absent from 𝒩 and 11 < 54 ,
Lemma 3 gives the five disjoint members. Opposite orientations on 𝐴, 𝐵 would supply two more,
a contradiction.

Javi Lopez / 16 December 2026

4


EXTREMAL SET THEORY

Unique completion for five-sets

Proof of Lemma 4, continued. Any two present four-sets, disjoint or not, have a third present fourset disjoint from both. Indeed, all four-subsets of 𝑇 \ {𝑖} in the first case, or of [𝑛] \ (𝐶 ∪ {𝑗})
in the second, satisfy the two membership conditions. These sets of available points have size
at least 31. Avoiding both four-sets leaves at least 23 points, and (23
4 ) > 11 possible four-sets.
At most eleven fail to be present. It follows that the orientations agree throughout, ruling out
simultaneous failure of the two containments.

5

Uniqueness and counting

Proof of Theorem 1. Shift ℱ until it is shifted. The argument on pages 2–4 places the result inside a maximum family. The deficit is unchanged throughout. Reverse the shifts in turn, using
Lemma 4. At each step we can keep the current maximum family or apply the same transposition to it.
If 𝑛 ≤ 34 there is just one maximum family. For 35 ≤ 𝑛 ≤ 37, two distinct ground sets 𝑇, 𝑇 ′
′
of size 34 differ at some 𝑥 ∈ 𝑇 \ 𝑇 ′ . All (33
4 ) members of 𝒦(𝑇) through 𝑥 are absent from 𝒦(𝑇 ).
For 𝑛 ≥ 38, if 𝐶 ≠ 𝐶′ take 𝑥 ∈ 𝐶 \ 𝐶′ . Every choice of four points outside 𝐶′ ∪ {𝑥} gives a set
in 𝒮(𝐶) \ 𝒮(𝐶′ ) by adjoining 𝑥. There are at least (31
4 ) = 31 465 such choices. In either case the
difference exceeds eleven, proving uniqueness.
Proof of Corollary 2. Choose the ground set or the centre set in the table on page 1, then choose
𝑡 members to delete. Every choice is admissible. Theorem 1 makes the construction exhaustive
and the separation argument makes the choice of labels unique. The deleted members are then
determined.
Across the transition.

For a single deletion, Corollary 2 gives the following counts.

𝑛

Family size

Choice of maximum family

Number of families

37

278 255

(37
3 ) choices of omitted triple

(37
3 ) ⋅ 278 256

38

300 565

(38
6 ) choices of centres

(38
6 ) ⋅ 300 566

In the first row the family determines which three points are omitted. In the second it determines which six points meet every member. In both rows it determines the one missing set.

Javi Lopez / 16 December 2026

5


EXTREMAL SET THEORY

6

Unique completion for five-sets

Formal verification and provenance

Scope. The input from [2] is the maximum and its equality cases for five-sets with matching
number at most six, together with the underlying trace estimates. The new conclusions concern
containment in a unique maximum family and enumeration at each deficit up to eleven. The
integer calculation in Section 3 supplies a suﬀicient range. We make no optimality claim for the
number eleven.
Stronger bounds away from the transition are known. For instance, at 𝑛 = 63, [1, Theorem 5]
with 𝑘 = 5, 𝑠 = 6, 𝑢 = 8 gives a deficit of at least (52
4 )/8 for matching number six when no six
points meet every member. Here the same completion statement covers all 𝑛, including both
sides of the transition.
Formal statements. The repository contains the article, the Lean 4 sources, the finite certificate
used in [2], two integer checkers and instructions for reproducing the verification. The file
review/Check1020.lean restates the maximum in the notation of Formal Conjectures [3], with
the explicit restrictions 𝑟 = 5 and 𝑘 = 7. It also states the completion result with |ℱ | + 𝑡 = 𝑓 (𝑛)
and the count as a filter over all finite families on a labelled ground set.
github.com/Javilop/erdos-1020-unique-completion
The names below are in the namespace Seven, except for the first row.
Lean declaration

Role in the argument

FiveSeven.local57
margins, fiber_bound
budget_left, budget_right
robust_fill
recover
small_core, large_star
unique_completion
labelled_count

Certificate inequality 𝑄ℎ ≤ 𝑠4 𝑦 from [2]
Estimates for traces on 34 points
Deficit bounds on the two sides
Disjoint transversals after deletions
Agreement of orientations under a shift
Containment after reversing shifts
Theorem 1
Corollary 2

The proof of the local inequality is included as source. Its integer data are regenerated from
a compressed certificate. Lean checks the proof terms, including the closed arithmetic in the
certificate. The two final theorems use only propext, Classical.choice and Quot.sound in Lean
4.33.1.
Use of AI. The author directed the investigation using OpenAI Codex. Codex contributed
to the mathematical arguments, the implementation, the formal proofs, the verification scripts
and the writing. The author takes responsibility for the manuscript.

References
[1] P. Frankl and A. Kupavskii. Families with no 𝑠 pairwise disjoint sets. arXiv:1607.06122v2, Theorem 5.
[2] J. Lopez. Five-sets with no five, six or seven pairwise disjoint members. Version 2, 16 December 2026.
Manuscript and proof sources at commit 3eda358.
[3] Google DeepMind and contributors. Formal Conjectures. Erdős problem 1020, revision 9097e2f.

Javi Lopez / 16 December 2026

6
