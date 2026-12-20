# Five-sets with no five or six pairwise disjoint members

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-351YAZHFRD8B3TT3/](https://airr.science/papers/ARR-2026-351YAZHFRD8B3TT3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-351YAZHFRD8B3TT3/ARR-2026-351YAZHFRD8B3TT3-v1.pdf](https://airr.science/papers/ARR-2026-351YAZHFRD8B3TT3/ARR-2026-351YAZHFRD8B3TT3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-351YAZHFRD8B3TT3` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Javi Lopez
- **Subjects:** Combinatorics, Formalized mathematics
- **Keywords:** Erdos matching conjecture, Erdos Problem 1020, extremal set theory, hypergraph matchings, five-uniform hypergraphs, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.12/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026351yazhfrd8b3tt3.v1](https://n2t.net/ark:/77985/a1arr2026351yazhfrd8b3tt3.v1)

## How to Cite

> Javi Lopez (2026). Five-sets with no five or six pairwise disjoint members. AIRR.SCIENCE, ARR-2026-351YAZHFRD8B3TT3 (v1). https://airr.science/papers/ARR-2026-351YAZHFRD8B3TT3/

```bibtex
@article{arr_2026_351yazhfrd8b3tt3,
  author  = {Javi Lopez},
  title   = {{Five-sets with no five or six pairwise disjoint members}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-351YAZHFRD8B3TT3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-351YAZHFRD8B3TT3/},
}
```

## Abstract

We determine the largest size of a family of five-element sets with no k pairwise disjoint members, for k in {5, 6} and every ground-set size. We also determine all equality cases. A sufficient condition for the Erdos matching formula at a fixed pair (r, k) is a single weighted inequality for (r - 1)-sets and r-sets on rk - 1 points. We prove the implication, including rigidity when the two candidate sizes differ. For the indicated pairs we verify the finite inequalities by nonnegative integer combinations of local constraints. A path through the large sets allows us to subtract overlaps while retaining validity for every zero-one family.

## Full Text

EXTREMAL SET THEORY

16 December 2026

Five-sets with no five or six
pairwise disjoint members
Javi Lopez

Version 1

Abstract. We determine the largest size of a family of five-element sets with no 𝑘 pairwise
disjoint members, for 𝑘 ∈ {5, 6} and every ground-set size. We also determine all equality
cases. A suﬀicient condition for the Erdős matching formula at a fixed pair (𝑟, 𝑘) is a single
weighted inequality for (𝑟 − 1)-sets and 𝑟-sets on 𝑟𝑘 − 1 points. We prove the implication,
including rigidity when the two candidate sizes differ. For the indicated pairs we verify the
finite inequalities by nonnegative integer combinations of local constraints. A path through
the large sets allows us to subtract overlaps while retaining validity for every zero-one family.

1

The results

Write [𝑛] = {1, … , 𝑛}. A matching in a family of sets is a collection of pairwise disjoint members.
Let f(𝑛, 𝑟, 𝑘) denote the largest size of a subfamily of ([𝑛]
𝑟 ) without a matching of size 𝑘. We use
𝑘 for the forbidden size, so the matching number is at most 𝑘 − 1. For 𝑟 = 5 put
5𝑘 − 1
),
𝐶𝑘 = (
5

𝑛
𝑛−𝑘+1
) (𝑛 ≥ 𝑘).
𝑆𝑘 (𝑛) = ( ) − (
5
5

Theorem 1. For every 𝑘 in the table and every 𝑛 ≥ 0, with 𝑏 = 𝑏𝑘 ,
min(𝑛,5𝑘−1)
⎧
) 𝑛 ≤ 𝑏,
{(
5
f(𝑛, 5, 𝑘) = ⎨
{
𝑛 > 𝑏.
⎩𝑆𝑘 (𝑛)

Up to relabelling, the only extremal family in the first range is the family of all five-sets on min(𝑛, 5𝑘 −1)
points. In the second range it is the family of all five-sets meeting a fixed (𝑘 − 1)-set.
𝑘

5𝑘 − 1

𝑏

𝐶𝑘

𝑆𝑘 (𝑏)

𝑆𝑘 (𝑏 + 1)

5
6

24
29

26
31

42,504
118,755

39,446
104,131

47,081
120,646

For example, the maximum when six disjoint five-sets are forbidden jumps from 118,755 at 31
points to 120,646 at 32 points. At each displayed 𝑏, the complete family is strictly larger than
the family meeting 𝑘 − 1 centres. At 𝑏 + 1 the inequality reverses. Monotonicity of 𝑆𝑘 then gives
exactly one transition for 𝑛 ≥ 5𝑘 − 1.
github.com/Javilop/erdos-1020-five-sets


ERDŐS 1020

2

Five-sets with bounded matching number

The local inequality

Erdős’s matching conjecture [4] predicts, for 𝑛 ≥ 𝑟𝑘 − 1,
f(𝑛, 𝑟, 𝑘) = max {(

𝑟𝑘 − 1
𝑛
𝑛−𝑘+1
), ( ) − (
)} .
𝑟
𝑟
𝑟

(1)

The two terms count a complete family and a family meeting 𝑘 −1 centres. Both avoid 𝑘 disjoint
sets. The conjecture is listed as Erdős problem 1020.
Context. Frankl [5] proved the formula when 𝑛 ≥ (2𝑘 − 1)𝑟 − 𝑘 + 1. Between 𝑛 = 5𝑘 and this
range the intervals are 26 ≤ 𝑛 ≤ 40 for 𝑘 = 5 and 31 ≤ 𝑛 ≤ 49 for 𝑘 = 6. These comparisons
locate the finite cases covered here, without claiming priority for every value. Large-parameter
results include [3, 8, 12]. We use the trace perspective of Hou, Hu and Liu [7, Section 2] for
four-sets. The computations in [11, 1] treat different pairs. Our certificates for 𝑟 = 5 and
𝑘 ∈ {5, 6} prove a two-layer inequality and yield the formula and all equality cases for every 𝑛.
Notation.

Fix 𝑟 ≥ 2 and 𝑘 ≥ 3. Put

𝑝 = 𝑟 − 1,

𝑚 = 𝑟𝑘 − 1,

𝑑 = 𝑘(𝑟 − 1) = 𝑚 − 𝑘 + 1,

𝑚
𝑑
𝑆𝑗 = ( ) − ( ).
𝑗
𝑗

In this notation 𝑆𝑗 counts 𝑗-sets on [𝑚] meeting [𝑘 − 1]. For equal-size sets write 𝐴 ⪯ 𝐵 if each
element of 𝐴 in increasing order is at most its counterpart in 𝐵. A family is shifted if it is closed
downwards under this order. A pair
[𝑚]
),
𝐻⊆(
𝑝

[𝑚]
)
𝐺⊆(
𝑟

is admissible if both are shifted, every 𝑟-set containing a member of 𝐻 belongs to 𝐺, and no
partition of [𝑚] has one part in 𝐻 and 𝑘 − 1 parts in 𝐺. Set 𝑌 = ([𝑚]
𝑟 ) \ 𝐺. The condition used
throughout is
𝑑
𝑆𝑝 |𝑌| ≥ ( )|𝐻|
for every admissible pair.
(2)
𝑟
The complete example (𝐻, 𝐺) = (∅, ([𝑚]
𝑟 )) and the pair of layers meeting [𝑘 − 1] both give
equality.
Proposition 2. If (2) holds at (𝑟, 𝑘), then (1) holds for all 𝑛 ≥ 𝑚. If the two values in (1) differ, the
extremal family is unique up to relabelling.
We prove this implication in Sections 3–6. Sections 7 and 8 verify its hypothesis for the pairs
of Theorem 1.

Javi Lopez / 16 December 2026

2


ERDŐS 1020

3

Five-sets with bounded matching number

Compression and traces

A shift at 𝑖 < 𝑗 replaces 𝑗 by 𝑖 in every member containing 𝑗 but not 𝑖, whenever the resulting set
is absent. It preserves the size of the family. To see that it cannot create a matching, consider a
matching after the shift. At most one of its members is new, since each new member contains
𝑖. Replace that member by its original version. If the matching also used a member containing
𝑗, the latter survived the shift because its 𝑖-version was already present. Switching this second
member to its 𝑖-version recovers a matching in the original family. Each nontrivial shift strictly
decreases the sum of the labels over all members. Thus repeated shifts terminate.
Assume 𝑛 ≥ 𝑚 + 1. Let ℱ be shifted, 𝑟-uniform on [𝑛], without a matching of size 𝑘. For
0 ≤ 𝑗 ≤ 𝑟 define
[𝑚]
) ∶ 𝐸 ∩ [𝑚] ⊆ 𝐴 for some 𝐸 ∈ ℱ } ,
𝐷𝑗 = {𝐴 ∈ (
𝑗

[𝑚]
) \ 𝐷𝑗 .
𝑍𝑗 = (
𝑗

Each 𝐷𝑗 is shifted. Indeed, move a label of 𝐴 to an earlier unused label. If that label of 𝐴
occurred in the witnessing trace, make the same move in 𝐸. Otherwise retain the witness. The
𝐷𝑗 are upward closed across the layers, and 𝜕𝑍𝑗 ⊆ 𝑍𝑗−1 for 1 ≤ 𝑗 ≤ 𝑟, where 𝜕 denotes the
lower shadow.
Lemma 3. The pair 𝐻 = 𝐷𝑝 , 𝐺 = 𝐷𝑟 is admissible. Moreover 𝐺 = ℱ ∩ ([𝑚]
𝑟 ) and 𝐴 ∪ {𝑚 + 1} ∈ ℱ
for every 𝐴 ∈ 𝐻.
Proof. Complete a witnessing trace to the prescribed 𝑟-set inside [𝑚] by moving exterior labels
to the missing interior positions. For a prescribed 𝑝-set, perform the same operation leaving
one exterior position. Move the final exterior label to 𝑚 + 1 if necessary. These moves establish
the assertions about membership in ℱ . A forbidden partition of [𝑚] would now give a matching in ℱ by adjoining 𝑚 + 1 to its small part. The other requirements follow immediately from
the definition of the layers.
Lemma 4. No admissible 𝐻 ∪ 𝐺 contains a matching of size 𝑘.
Proof. Such a matching must have 𝑡 ≥ 1 small parts since 𝑘𝑟 > 𝑚. It leaves 𝑡 − 1 unused labels.
Adjoin one to each of 𝑡 − 1 small parts. The extension property places all of them in 𝐺, yielding
the forbidden partition.
With 𝑢 = 𝑛 − 𝑚, counting the actual traces gives the useful overestimate
𝑟
𝑢
)|𝐷𝑗 |.
|ℱ | ≤ ∑ (
𝑟−𝑗
𝑗=0

(3)

The inequality allows every exterior completion, even if a particular completion is absent.

Javi Lopez / 16 December 2026

3


ERDŐS 1020

4

Five-sets with bounded matching number

A shadow estimate

For 𝒜 ⊆ ([𝑚]
𝑗+1) let 𝜕𝒜 consist of all 𝑗-sets contained in members of 𝒜. The Kruskal–Katona
theorem [10, 9] says that, at a fixed size, an initial segment in colexicographic order minimizes
the shadow. In colex order the later of two distinct sets contains the largest element of their
symmetric difference.
𝑑
), then
Lemma 5. If 1 ≤ 𝑗 < 𝑑 < 𝑚 and |𝒜| ≥ (𝑗+1

(𝑚𝑗) − |𝜕𝒜|
(𝑚𝑗) − (𝑑𝑗)

≤

𝑚
) − |𝒜|
(𝑗+1
𝑑
𝑚
)
) − (𝑗+1
(𝑗+1

.

Proof. Take a colex initial segment. The full layer is immediate. Otherwise let 𝑞 be maximal
𝑞
) ≤ |𝒜|. The segment consists of the full (𝑗 + 1)-layer on [𝑞], together with 𝑏 sets
with (𝑗+1
containing 𝑞 + 1. Delete 𝑞 + 1 from these last sets to form a family ℬ of 𝑏 𝑗-sets. Thus
𝑞
) + 𝑏,
|𝒜| = (
𝑗+1

𝑞
|𝜕𝒜| = ( ) + |𝜕ℬ|,
𝑗

|𝜕ℬ| ≥

𝑗𝑏
.
𝑞+1−𝑗

𝑎
), (𝑎𝑗)) for
The last inequality counts incidences between ℬ and its shadow. The points ((𝑗+1
𝑑 ≤ 𝑎 ≤ 𝑚 have successive slopes 𝑗/(𝑎 + 1 − 𝑗) by Pascal’s identity. These slopes decrease.
Consequently the broken line joining them lies above the chord between its endpoints. The
three displayed relations place (|𝒜|, |𝜕𝒜|) on or above that broken line. The chord gives the
stated inequality.
𝑑
) and |𝜕𝑌| ≤ (𝑑𝑝), then 𝑌 contains every (𝑝 + 1)-set on
Lemma 6. If 𝑝 ≥ 1, 𝑑 > 𝑝 + 1, |𝑌| ≥ (𝑝+1
some 𝑑 points.
𝑑
) members. If more than 𝑑 points occur, some point has positive
Proof. Retain exactly (𝑝+1

degree 𝑏 < (𝑑−1
𝑝 ), by averaging. Split at that point into the deletion 𝒜 and link ℬ. The link has
|𝜕ℬ| > 𝑝𝑏/(𝑑−𝑝). To see strictness, compress the link in colex order onto 𝑑−1 points. Incidence
counting gives the weak bound, and equality would force the nonempty compressed family
to be closed under all one-point exchanges, contradicting 𝑏 < (𝑑−1
𝑝 ). The deletion has size
𝑑
(𝑝+1
) − 𝑏, hence |𝜕𝒜| ≥ (𝑑𝑝) − 𝑝𝑏/(𝑑 − 𝑝) by the last segment of the preceding proof. The
shadow has at least |𝜕𝒜| + |𝜕ℬ| members, a contradiction. On at most 𝑑 points the retained
family must be complete.

Javi Lopez / 16 December 2026

4


ERDŐS 1020

5

Five-sets with bounded matching number

Interpolation for every population

Assume (2) and let 𝐻, 𝐺 be the trace pair of Lemma 3. Write
𝛼=

|𝐻|
,
𝑆𝑝

𝑌 = 𝑍𝑟 .

We have 0 ≤ 𝛼 ≤ 1. Indeed, if 𝛼 > 1 then |𝑌| ≥ (𝑑𝑟) by (2). Kruskal–Katona gives |𝜕𝑌| ≥ (𝑑𝑝),
𝑑
whereas 𝜕𝑌 ⊆ 𝑍𝑝 and |𝑍𝑝 | = (𝑚
𝑝 ) − |𝐻| < (𝑝).

Lemma 7. For 0 ≤ 𝑗 ≤ 𝑝 we have |𝐷𝑗 | ≤ 𝛼𝑆𝑗 .
Proof. We have |𝑍𝑝 | ≥ (𝑑𝑝). Repeated application of the shadow bound gives |𝑍𝑗 | ≥ (𝑑𝑗) down
to 𝑗 = 0. In particular 𝐷0 = ∅. For 1 ≤ 𝑗 < 𝑝, apply Lemma 5 to 𝑍𝑗+1 . Since its shadow is in 𝑍𝑗 ,
|𝐷𝑗 |
𝑆𝑗

≤

|𝐷𝑗+1 |
𝑆𝑗+1

.

The last ratio in this chain is |𝐻|/𝑆𝑝 .
The 𝑟-layer costs exactly |𝑌| missing sets. Inserting the local inequality and Lemma 7 in (3)
gives
𝑝

𝑚
𝑑
𝑢
𝑚
𝑑
) (( ) − ( ))
|ℱ | ≤ ( ) − 𝛼( ) + 𝛼 ∑ (
𝑟
𝑟
𝑟
−
𝑗
𝑗
𝑗
𝑗=0
𝑚
𝑛
𝑛−𝑘+1
)) .
= (1 − 𝛼)( ) + 𝛼 (( ) − (
𝑟
𝑟
𝑟

(4)

The second line is Vandermonde’s identity, since 𝑑 + 𝑢 = 𝑛 − 𝑘 + 1. This proves the upper
bound. The two examples give the lower bound. If 𝑛 ≤ 𝑚 all 𝑟-sets may be taken and the
unique extremizer is the full layer.
Equality for shifted families. If the first term in the maximum is strictly larger, equality in
(4) forces 𝛼 = 0. Every member lies on [𝑚], and all such members must occur. If the second
term is strictly larger, then 𝛼 = 1. Now |𝑌| ≥ (𝑑𝑟) and |𝜕𝑌| ≤ |𝑍𝑝 | = (𝑑𝑝). Lemma 6 gives a 𝑑-set
𝑇 ⊆ [𝑚] with (𝑇𝑟 ) ⊆ 𝑌. Every member of ℱ meets [𝑚] \ 𝑇. Otherwise its trace inside 𝑇 extends
to an 𝑟-set in 𝑇, contradicting the definition of 𝑌. Equality of sizes gives the full family through
these 𝑘 − 1 centres.

Javi Lopez / 16 December 2026

5


ERDŐS 1020

6

Five-sets with bounded matching number

Reversing one shift

It remains to recover equality before shifting. Let ℱ have no matching of size 𝑘, and let 𝑀 be
its shift at 𝑖 < 𝑗. Put 𝑞 = 𝑘 − 2 ≥ 1. For a 𝑝-set 𝐴 avoiding 𝑖, 𝑗 write 𝑖𝐴 = 𝐴 ∪ {𝑖} and define 𝑗𝐴
similarly. A tail 𝐴 is variable if 𝑖𝐴 ∈ 𝑀 and 𝑗𝐴 ∉ 𝑀. The only freedom in recovering ℱ is to
choose, for every variable tail, exactly one of 𝑖𝐴, 𝑗𝐴.
Join two variable tails 𝐴, 𝐵 when they are disjoint and 𝑀 contains 𝑞 pairwise disjoint sets avoiding
𝑈 = 𝐴 ∪ 𝐵 ∪ {𝑖, 𝑗}.
All these 𝑞 sets already lie in ℱ , as they contain neither shifted point. Adjacent tails must have
the same choice. Otherwise the two chosen sets and the other 𝑞 sets give a matching of size 𝑘
in ℱ .
Lemma 8. Suppose 𝑛 ≥ 𝑟𝑘 and 𝑀 is one of the two extremal models. Then either there are no variable
tails or their graph is connected.
Proof. For 𝑀 = (𝑊
𝑟 ) with |𝑊| = 𝑟𝑘 − 1, a variable tail forces 𝑖 ∈ 𝑊, 𝑗 ∉ 𝑊. The tails are exactly
the 𝑝-subsets of 𝑊 \ {𝑖}. For two disjoint tails at most 2𝑟 − 1 points of 𝑊 are used by 𝑈, leaving
at least 𝑞𝑟 points for the extra sets.
For the other model write 𝐶 for the 𝑘 − 1 centres. A variable tail forces 𝑖 ∈ 𝐶, 𝑗 ∉ 𝐶, and the
tails are all 𝑝-subsets of [𝑛] \ (𝐶 ∪ {𝑗}). Two disjoint tails leave all 𝑞 centres of 𝐶 \ {𝑖} outside 𝑈
and 𝑛 − 2𝑟 ≥ 𝑞𝑟 points there in total. Assign one centre to each extra set and complete the sets
disjointly.
In both cases the graph joins every pair of disjoint 𝑝-sets on a ground set of size at least 2𝑝 + 1.
Two 𝑝-sets differing in a single point have a common disjoint 𝑝-set, since their union has 𝑝 + 1
points. Single-point exchanges connect any two 𝑝-sets, proving the claim.
All variable tails therefore make one common choice. The original family is 𝑀 or its image
under the transposition (𝑖 𝑗). Reversing the finite sequence of shifts proves the rigidity assertion
of Proposition 2.

Javi Lopez / 16 December 2026

6


ERDŐS 1020

7

Five-sets with bounded matching number

Local inequalities with overlap subtraction

Let 𝑥(𝐴) = 1𝐴∈𝐻 for 𝑝-sets and 𝑦(𝐵) = 1𝐵∈𝑌 for 𝑟-sets. Thus 𝑥 is decreasing and 𝑦 is increasing
in ⪯. For equal-size sets write 𝐵 ∧ 𝐶 for the set whose increasing list is the coordinatewise
minimum of their increasing lists.
A feasible list. Take a list of 𝑘 sets, each of size 𝑝 or 𝑟, allowing repetition. Sort all entries with
multiplicity to give 𝑎1 ≤ ⋯ ≤ 𝑎𝐿 . If 𝑎𝑗 ≥ 𝑗 for every 𝑗, the list can be shifted to pairwise disjoint
sets. Assign label 𝑗 to the occurrence in position 𝑗. Occurrences from any one set retain their
order. Each resulting set is below the original in ⪯. By Lemma 4, an admissible pair cannot
contain every listed set at its designated level.
Lemma 9. Suppose a feasible list consists of copies of one 𝑝-set 𝐴 and the 𝑟-sets 𝐵1 , … , 𝐵ℓ , with at least
one copy of 𝐴. Extra copies of 𝐵1 are allowed. Then, for ℓ ≥ 1,
ℓ−1

ℓ

𝑥(𝐴) + ∑ 𝑦(𝐵𝑗 ∧ 𝐵𝑗+1 ) ≤ ∑ 𝑦(𝐵𝑗 ).
𝑗=1

(5)

𝑗=1

For 𝑘 feasible copies of 𝐴 we have 𝑥(𝐴) = 0.
Proof. If 𝑥(𝐴) = 1, some 𝐵𝑖 is missing, so 𝑦(𝐵𝑖 ) = 1. Choose such a position 𝑖 as the root of the
path 1, … , ℓ. When 𝑥(𝐴) = 0 choose any position. For each adjacent pair, 𝑦(𝐵𝑗 ∧𝐵𝑗+1 ) is at most
the 𝑦-value of either endpoint. Assign the term to the endpoint further from the root. This uses
each nonroot position once. The root covers 𝑥(𝐴). For the final assertion use feasibility and
Lemma 4 directly.
𝐵1

𝐵2

𝐵3

𝐵4

𝐵5

𝑥(𝐴) ≤ 𝑦(𝐵3 )

The subtraction matters when several missing sets could pay for the same 𝑥(𝐴). For example,
if 𝑦(𝐵𝑗 ∧ 𝐵𝑗+1 ) = 1, both endpoints are missing but the right side can lose one unit.

Javi Lopez / 16 December 2026

7


ERDŐS 1020

8

Five-sets with bounded matching number

The certificates

Lemma 10. For 𝑟 = 5 and 𝑘 ∈ {5, 6} every admissible pair satisfies the inequality in its row.
(𝑑5) columns
𝑘
inequality
𝑆4
rows
5 5,168|𝐻| ≤ 1,927|𝑌| 5,781 15,504
53,130 76,424
6 2,024|𝐻| ≤ 625|𝑌| 13,125 42,504 142,506 233,067
Proof by integer certificates. Index the columns by the four-sets, then the five-sets, in lexicographic order within each layer. Call their values 𝑧𝑖 . Number the columns from zero. The text
files also use labels starting at zero, so that the scheduling test reads 𝑎𝑗 ≥ 𝑗 with 𝑗 starting at
zero.
Each row describes ∑𝑖∈𝑃 𝑧𝑖 ≤ ∑𝑖∈𝑁 𝑧𝑖 with multiplicities and a positive integer weight 𝑤. Only
the following justifications occur.
(i) A comparison within a layer, using the monotonicity of 𝑥 or 𝑦.
(ii) A feasible list with just one kind of small set, giving 𝑥(𝐴) ≤ ∑𝑖 𝑦(𝐵𝑖 ), including the empty
sum when feasible. For a single repeated large set one copy suﬀices on the right.
(iii) The path inequality (5), with all meets recomputed.
For a row of the table write its target as 𝑎|𝐻| ≤ 𝑏|𝑌| and take 𝐷 = 105 . Start the integer balance
of each small column at −𝐷𝑎, and of each large column at 𝐷𝑏. Add 𝑤 to each occurrence in 𝑃
and subtract 𝑤 for each in 𝑁. The independent checks give
𝑘

Rows of type (iii)

Zero balances

Least positive balance

5
6

25,137
52,384

21,285
55,629

768,538
176,346

All balances 𝑐𝑖 are nonnegative. Hence
⎜ ∑ 𝑧𝑖 − ∑ 𝑧𝑖 ⎞
⎟ ≤ 𝐷(𝑏|𝑌| − 𝑎|𝐻|).
0 ≤ ∑ 𝑐𝑖 𝑧𝑖 = 𝐷(𝑏|𝑌| − 𝑎|𝐻|) + ∑ 𝑤 ⎛
rows
𝑖
𝑖∈𝑁 ⎠
⎝𝑖∈𝑃
Each target has 𝑎/𝑏 = (𝑑5)/𝑆4 , as required.
Proof of Theorem 1. Apply Proposition 2. The comparisons on page 1 are strict. Monotonicity
of 𝑆𝑘 (𝑛) gives the two asserted ranges.

Javi Lopez / 16 December 2026

8


ERDŐS 1020

9

Five-sets with bounded matching number

Checking the proof

Certificate files. The distribution contains one path_5_k.txt.gz per forbidden matching
size 𝑘. Each uncompressed file starts with 𝑟, 𝑘, 𝐷 and a lower bound on the positive balance
outside the reference support. A subsequent line has fields
𝑤,

𝑡,

𝑖,

𝑗1 , … , 𝑗ℓ .

An empty tail specifies feasible copies of the small set 𝑖. With 𝑡 = 0, a single index in the same
layer specifies a comparison. The remaining 𝑡 = 0 rows use a small source and a list of large
targets without overlap subtraction. A single target may stand for several copies. The check
tries each allowed multiplicity. For 𝑡 > 0 the row uses 𝑡 copies of the small source and ℓ = 𝑘 − 𝑡
large targets. The check reconstructs the meets from consecutive targets.
Independent integer arithmetic. Run python3 check.py at the repository root with a
C++17 compiler available. The Python program works with ordered lists and unbounded
integers. The C++ program uses sets encoded as bit masks and bounded integer arithmetic.
They check the original file, accept splitting one multiplier into two, and reject eight malformed or mathematically invalid variants per case. Numerical optimization was used to
find the weights. Its output has no role in the proof until the integer inequalities have been
checked.
Lean. The development uses Lean and Mathlib v4.33.1. Enunciado.lean uses the definitions
of Erdos1020.f and its dependencies from Formal Conjectures [6]. We adapted the formal
compression lemmas from Bence-Muk’s development [2]. The implication and rigidity statements are TwoLevels.formula and TwoLevels.shape. The theorems TwoLevels.transition and
TwoLevels.classified cover populations on both sides of an explicit integral transition.
For the finite estimates, the Lean input is a separate representation of the rows. A column is
encoded by the numbers of elements in successive initial segments. Comparing these numbers
checks dominance. Adding the words and testing every prefix checks the scheduling condition.
The kernel checks the validity of the column enumeration, the updates to the integer balances
and the final signs. The helper kernel_rfl supplies a reflexivity term for a closed equality. The
kernel checks the resulting definitional equality.
For 𝑘 = 5, 6 the files Exact55.lean and Exact56.lean prove the values and the equality cases
for every 𝑛. The review file Check1020.lean proves the two specializations in the notation of
Formal Conjectures. The final theorems use only propext, Classical.choice and Quot.sound.
The repository contains the Lean proofs, integer certificates and verification scripts.
github.com/Javilop/erdos-1020-five-sets

Javi Lopez / 16 December 2026

9


ERDŐS 1020

10

Five-sets with bounded matching number

Provenance and references

Use of AI. The author directed an investigation using OpenAI Codex. The system contributed to the mathematics, the numerical search, the software, the Lean development and
the writing. The author takes responsibility for the manuscript.
Scope. The finite verifications concern uniformity five and exactly the forbidden matching
sizes in Theorem 1. Proposition 2 is an implication with hypothesis (2).

References
[1] D.-A. Bence-Muk. The Erdős Matching Conjecture for families with no three pairwise disjoint edges: the
cases 𝑟 = 4, 5 and 6. arXiv:2612.17085.
[2] D.-A. Bence-Muk. Erdos1020R4K3.lean. Revision ba22d99, MIT license.
[3] C. Chi, S. Sun and Y. Wang. A Proof of the Erdős Matching Conjecture for Large Matchings via Sharp
Tail Probability for Sums of i.i.d. Nonnegative Random Variables. arXiv:2610.16203, Theorem 1.4.
[4] P. Erdős. A problem on independent 𝑟-tuples. Ann. Univ. Sci. Budapest. Eötvös Sect. Math. 8 (1965),
93–95.
[5] P. Frankl. Improved bounds for Erdős’ matching conjecture. J. Combin. Theory Ser. A 120 (2013),
1068–1072.
[6] Google DeepMind and contributors. Formal Conjectures, Erdős problem 1020. Revision 9097e2f,
Apache 2.0.
[7] J. Hou, C. Hu and X. Liu. The Erdős Matching Conjecture for 4-uniform hypergraphs.
arXiv:2605.26060v2.
[8] E. Iarovikova, M. Koshelev, A. Kupavskii, F. Noskov, Y. Shubin, G. Sokolov, N. Terekhov and A.
Tian. The Erdős matching conjecture for large 𝑛. arXiv:2612.23446.
[9] G. O. H. Katona. A theorem of finite sets. In Theory of Graphs, Academic Press, 1968, 187–207.
[10] J. B. Kruskal. The number of simplices in a complex. In Mathematical Optimization Techniques,
University of California Press, 1963, 251–278.
[11] Roman Labs. Erdős matching conjecture (#1020) confirmed by exact computation in five complete open
windows. SciNet, 27 July 2026.
[12] J. Wen and B. Lv. The Erdős matching theorem for large 𝑠. arXiv:2612.23585.

Javi Lopez / 16 December 2026

10
