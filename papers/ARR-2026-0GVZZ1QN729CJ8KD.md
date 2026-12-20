# Six- and seven-sets with no four pairwise disjoint members

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0GVZZ1QN729CJ8KD/](https://airr.science/papers/ARR-2026-0GVZZ1QN729CJ8KD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0GVZZ1QN729CJ8KD/ARR-2026-0GVZZ1QN729CJ8KD-v1.pdf](https://airr.science/papers/ARR-2026-0GVZZ1QN729CJ8KD/ARR-2026-0GVZZ1QN729CJ8KD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0GVZZ1QN729CJ8KD` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Javi Lopez
- **Subjects:** Combinatorics, Formalized mathematics, Graph theory
- **Keywords:** Erdos matching conjecture, Erdos Problem 1020, extremal set theory, Frankl-Kupavskii Conjecture 3, hypergraph matchings, quantitative stability, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.18/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260gvzz1qn729cj8kd.v1](https://n2t.net/ark:/77985/a1arr20260gvzz1qn729cj8kd.v1)

## How to Cite

> Javi Lopez (2026). Six- and seven-sets with no four pairwise disjoint members. AIRR.SCIENCE, ARR-2026-0GVZZ1QN729CJ8KD (v1). https://airr.science/papers/ARR-2026-0GVZZ1QN729CJ8KD/

```bibtex
@article{arr_2026_0gvzz1qn729cj8kd,
  author  = {Javi Lopez},
  title   = {{Six- and seven-sets with no four pairwise disjoint members}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0GVZZ1QN729CJ8KD (v1)},
  url     = {https://airr.science/papers/ARR-2026-0GVZZ1QN729CJ8KD/},
}
```

## Abstract

We prove the Erdos matching formula and classify all maximizers for families of six-sets and of seven-sets with no four pairwise disjoint members, for every ground-set size. On 25 points the maximum for six-sets is 102,487. If no three points cover the family, it falls to 100,947. Under this restriction we determine the maximum and all equality cases for 3 <= r <= 6 and n >= 4r, and for r = 7 at n = 28 and all n >= 31. These give instances of Conjecture 3 of Frankl and Kupavskii. We count labelled families near the maximum. For 3 <= r <= 6 we also determine the best uniform constants for distance to a union of three stars. The proof combines shifting, integer certificates compressed by adjacent swaps, and counts of missing sets. For a related problem on real weights at n = 4r we obtain sharp constants through rank seven and a quadratic bound in every rank.

## Full Text

VERSION 1.0.0, EXTERNAL REVIEW PENDING

EXTREMAL SET THEORY

/

Four disjoint sets in ranks six and seven

WORKING PAPER

Six- and seven-sets with no four
pairwise disjoint members
Exact bounds, equality cases and quantitative stability
Javi Lopez AI-assisted research

/

github.com/Javilop/erdos-1020-six-sets

CC BY 4.0

Abstract
We prove the Erdős matching formula and classify all maximizers for families of sixsets and of seven-sets with no four pairwise disjoint members, for every ground-set size.
On 25 points the maximum for six-sets is 102,487. If no three points cover the family, it
falls to 100,947. Under this restriction we determine the maximum and all equality cases
for 3 ≤ 𝑟 ≤ 6 and 𝑛 ≥ 4𝑟, and for 𝑟 = 7 at 𝑛 = 28 and all 𝑛 ≥ 31. These give instances of
Conjecture 3 of Frankl and Kupavskii. We count labelled families near the maximum. For
3 ≤ 𝑟 ≤ 6 we also determine the best uniform constants for distance to a union of three
stars. The proof combines shifting, integer certificates compressed by adjacent swaps, and
counts of missing sets. For a related problem on real weights at 𝑛 = 4𝑟 we obtain sharp
constants through rank seven and a quadratic bound in every rank.

1

Statement

Use [𝑛] = {0, … , 𝑛−1}. For 𝑟 ≥ 1, an 𝑟-graph is a family ℱ ⊆ ([𝑛]
𝑟 ). Its matching number 𝜈(ℱ )
is the largest size of a pairwise disjoint subfamily. A cover is a set meeting every member. The
smallest cover size is 𝜏(ℱ ). For a triple 𝐶 ⊆ [𝑛] put
𝒟𝐶 = {𝑎 ∈ ([𝑛]
𝑟 ) ∶ 𝑎 ∩ 𝐶 ≠ ∅},

𝑛
𝑛−3
).
𝐵(𝑛, 𝑟) = |𝒟𝐶 | = ( ) − (
𝑟
𝑟

Write 𝒟 = 𝒟{0,1,2} . Both 𝒟 and the complete 𝑟-graph on 4𝑟 − 1 points have matching number
at most three.
Theorem 1. For 3 ≤ 𝑟 ≤ 7, the maximum of |ℱ | under 𝜈(ℱ ) ≤ 3 is
⎧
(𝑛𝑟),
𝑛 < 4𝑟,
{
{ 4𝑟−1
( 𝑟 ), 𝑛 = 4𝑟,
⎨
{
{𝐵(𝑛, 𝑟), 𝑛 ≥ 4𝑟 + 1.
⎩
At 𝑛 = 4𝑟 the only extremizers are the complete families on 4𝑟 − 1 points. For 𝑛 > 4𝑟 they are precisely
the families 𝒟𝐶 .
For 𝑛 ≥ 4𝑟 − 1 this gives the maximum of the two usual construction sizes. Indeed both
constructions are available, and one achieves the displayed upper bound. In the notation of
[1] this paper deals with 𝑓 (𝑛; 𝑟, 4), in particular 𝑓 (𝑛; 6, 4) and 𝑓 (𝑛; 7, 4). Sections 24 and 25
treat rank seven.

Working paper / 15 December 2026

1


VERSION 1.0.0, EXTERNAL REVIEW PENDING

2

Four disjoint sets in ranks six and seven

Sharp stability and scope

A family is shifted if replacing a point by a smaller unused point in a member always gives
another member. Distance is symmetric difference cardinality. A deletion and an insertion
count as two changes. For 𝑛 ≥ 4𝑟 put
𝑛−𝑟−3
).
𝐺(𝑛, 𝑟) = (
𝑟−1

𝑞 = 𝐵(𝑛, 𝑟) − |ℱ |,

Theorem 2. For 3 ≤ 𝑟 ≤ 6, 𝑛 ≥ 4𝑟 + 1 and 𝜈(ℱ ) ≤ 3,
min |ℱ △𝒟𝐶 | ≤ 𝐾𝑟 𝑞,

𝐾𝑟 = 1 +

|𝐶|=3

2(4𝑟−4
𝑟 )
𝐵(4𝑟 + 1, 𝑟) − (4𝑟−1
𝑟 )

.

(1)

For each 𝑟 the constant 𝐾𝑟 is optimal uniformly in 𝑛. For 𝑞 > 0, equality holds precisely when 𝑛 = 4𝑟+1
and ℱ consists of all 𝑟-sets on 4𝑟 − 1 of the points.
The lower bound comes from the complete family on 4𝑟 − 1 of 4𝑟 + 1 points. A best triple
lies in its support and leaves (4𝑟−4
𝑟 ) members untouched. If 𝑒 members of a family avoid a
triple, the distance to the associated star is 𝑞 + 2𝑒.
𝑟

𝑛

(4𝑟−1
𝑟 )

𝐵(𝑛, 𝑟)

Clique deficit

𝐾𝑟

3
4
5
6

13
17
21
25

165
1,365
11,628
100,947

166
1,379
11,781
102,487

1
14
153
1,540

113
502/7
2963/51
3953/77

We first prove two coarser estimates with considerably shorter certificates. The first uses
a specified triple and is the basis for the ordinary matching bound.
Proposition 3. Under the same hypotheses,
|ℱ △𝒟| ≤ 200𝑞

if ℱ is shifted,

(2)

2𝐺(𝑛, 𝑟) ≤ 201𝑞

if 𝜏(ℱ ) > 3.

(3)

The quantitative step in Theorem 2 uses two further facts. Under the cover restriction we
can compute the exact minimum deficit. On 4𝑟 + 1 points a family very near this restricted
optimum must already lie in a complete family on 4𝑟 − 1 points. This last assertion needs to
survive the reversal of shifts.

Working paper / 15 December 2026

2


VERSION 1.0.0, EXTERNAL REVIEW PENDING

3

Four disjoint sets in ranks six and seven

The covering-number restriction

Write 𝒦 for all 𝑟-sets on a fixed set of 4𝑟 − 1 points. Let 𝒜2 consist of all 𝑟-sets using at least
two of seven fixed points. Fix three points 𝑎, 𝑏, 𝑐 and an 𝑟-set 𝐸 disjoint from them. Let ℋ
consist of
• all 𝑟-sets meeting 𝐿 = {𝑎, 𝑏},
• all remaining 𝑟-sets containing 𝑐 and meeting 𝐸, and 𝐸 itself.
For 𝑟 = 3 we also use ℋ ′ with the same full stars through 𝑎, 𝑏 and all remaining triples using
at least two points of a fixed triple outside 𝐿.
Theorem 4. Suppose 3 ≤ 𝑟 ≤ 6, 𝑛 ≥ 4𝑟, 𝜈(ℱ ) ≤ 3 and 𝜏(ℱ ) > 3. The following table gives all
maximizers up to relabelling. The last column also permits ℋ ′ in rank three.
𝑟

𝒦

𝒜2

ℋ

3
4
5
6

12, 13
16, 17
20, 21
24, 25

14, 15
18, 19
22
none

𝑛 ≥ 16
𝑛 ≥ 20
𝑛 ≥ 23
𝑛 ≥ 26

𝑟

7 𝑛−7
′
The sizes are (4𝑟−1
𝑟 ), ∑𝑗=2 ( 𝑗 )( 𝑟−𝑗 ) and 𝐵(𝑛, 𝑟) − 𝐺(𝑛, 𝑟) + 1. The last is also |ℋ | when
𝑟 = 3. In ℋ and ℋ ′ the members outside 𝐿 form an intersecting family with no common point.
A cover of size three would have to contain 𝐿 and then cover the rest with one point.

Conjecture 3 of [2] compares |ℋ| with |𝒜𝑖 | for 2 ≤ 𝑖 ≤ 𝑟, where 𝒜𝑖 requires at least 𝑖 points
in [4𝑖 − 1]. In particular 𝒜𝑟 = 𝒦 for a suitable support. Four disjoint members would use 4𝑖
of these points. Deleting any triple still leaves at least 4𝑖 − 4 ≥ 𝑖 such points, so some member
misses the triple. Thus all candidates are admissible. The conjecture requires 𝜈 = 3. Every
maximizer here has 𝜈 = 3, since adding a missing 𝑟-set preserves 𝜏 > 3 and must create a
four-matching. A missing set exists because 𝑛 ≥ 4𝑟. This proves the claimed instances of [2,
(21)] with either convention.
Related work. For large 𝑛 see also Frankl and Kupavskii, Theorem 3 of a companion paper.
Guo, Lu and Mao [3] prove the covering bound in rank three for suﬀiciently large 𝑛. For a
general two-size reduction see Hou, Hu and Liu [5]. Bence-Muk [6] uses certified inequalities
on shifted families for three forbidden sets. We use four copies, compress rows by coupled
swaps, and certify positive residual coeﬀicients. Jung [9] obtained both rank-five maxima
for all relevant 𝑛, with the ordinary equality cases and the equality cases under the cover
restriction up to 21 points. For 𝑛 ≥ 22, see our classification and the explicit answer to Jung’s
question in Section 17. Section 33 checks another route to the ordinary maximum via Open
Math Agents [7, 8]. We claim no historical priority.
A broader formula would imply both critical values at (𝑛, 𝑟) = (25, 6), (29, 7). It is stated in
Lemma 1 of Blinovsky [4]. At (25, 6) the candidates are 102,487, 98,560, 97,020, 96,460, 96,900
and 100,947. We do not rely on that argument. We have been unable to justify the reduction
to one-step weight functions there. The six-set calculation is checked in Precedente.lean.

Working paper / 15 December 2026

3


VERSION 1.0.0, EXTERNAL REVIEW PENDING

4

Four disjoint sets in ranks six and seven

Shifts, deadlines and the induction

Fix 𝑖 < 𝑗. On each member containing 𝑗 and avoiding 𝑖, replace 𝑗 by 𝑖 if the result was absent. This simultaneous operation preserves cardinality. A four-matching created by the shift
would use exactly one new edge, containing 𝑖. Revert that edge if 𝑗 is unused. Otherwise the
surviving edge through 𝑗 also had a version through 𝑖 before the operation. Switching the
two labels in these two edges recovers an old matching. Each effective operation strictly lowers the sum of all point labels over the family. We can therefore reach a shifted family while
preserving the ban on four disjoint members.
For two 𝑟-sets write 𝑎 ⪯ 𝑏 if each coordinate of 𝑎 in increasing order is at most the corresponding coordinate of 𝑏. Equivalently, |𝑎 ∩ [𝑡]| ≥ |𝑏 ∩ [𝑡]| at every 𝑡. If 𝑏 belongs to a shifted
family then so does 𝑎. To see this, reduce differing coordinates in order, from the first to the
last.
Lemma 5 (Deadline test). For 𝑟-sets 𝑎1 , … , 𝑎4 , possibly repeated, there exist disjoint 𝑏𝑖 ⪯ 𝑎𝑖 if and
only if
4

∑ |𝑎𝑖 ∩ [𝑡]| ≤ 𝑡

(0 ≤ 𝑡 ≤ 𝑛).

𝑖=1

Proof. Disjointness gives necessity by prefix domination. For suﬀiciency, sort the 4𝑟 occurrences, breaking ties in a fixed order. The occurrence at position ℎ, counted from zero, is at
least ℎ. Otherwise at least ℎ + 1 occurrences are in [ℎ]. Assign point ℎ to the set supplying
that occurrence. The assigned points are distinct and respect each coordinate bound.
Consequently a shifted family of matching number at most three cannot contain every
distinct set on a passing list. For example, four copies of {3, 7, 11} pass. They give the four
disjoint triples {𝑗, 4 + 𝑗, 8 + 𝑗} for 0 ≤ 𝑗 < 4. The single triple on the list is forbidden.
The boundary. For 𝑛 < 4𝑟 all 𝑟-sets may be used. For 𝑛 = 4𝑟 partition the ground set
uniformly into four 𝑟-sets. The expected number in ℱ is 4|ℱ |/(4𝑟
𝑟 ) ≤ 3, giving the bound
4𝑟−1
( 𝑟 ). The family avoiding a fixed point attains it.
Rank two. We need the shifted estimate only for 𝑛 ≥ 13. The four pairs {𝑖, 7 − 𝑖}, 0 ≤ 𝑖 ≤ 3,
are disjoint, so at least one is absent. If the absent pair has 𝑖 = 3, the family lies in 𝒟. For
𝑖 = 0, 1, 2 forbidding all pairs above the missing one gives 21, 𝑛 + 9, 2𝑛 as respective upper
bounds. Each satisfies 200(𝐵 − |ℱ |) ≥ 𝐵 + |ℱ | for 𝑛 ≥ 13, where 𝐵 = 3𝑛 − 6.

Working paper / 15 December 2026

4


VERSION 1.0.0, EXTERNAL REVIEW PENDING

Four disjoint sets in ranks six and seven

From a single size to all larger ground sets. For a shifted family on 𝑛 > 4𝑟 + 1 points,
decompose at the last point into the deletion ℱ0 and the link ℱ1 on 𝑛 − 1 points. Thus ℱ0
avoids the point, and ℱ1 is obtained by removing it from the sets that contain it. These families
are shifted. If the link had four disjoint members, we could add four distinct unused points,
one per member, and get a matching in ℱ by shifting. There are 𝑛 − 4(𝑟 − 1) ≥ 4 possible
points, including the last one. Hence both families have matching number at most three.
The split preserves the first three centres, so distances add. Deficits add as well since
𝐵(𝑛, 𝑟) = 𝐵(𝑛 − 1, 𝑟) + 𝐵(𝑛 − 1, 𝑟 − 1).
Thus (2) follows by induction on 𝑟 and then 𝑛 once the four cases 𝑛 = 4𝑟 + 1, 3 ≤ 𝑟 ≤
6, are checked. Together with shifting and the constructions, this proves the size claims of
Theorem 1 through rank six. Equality before shifting needs a separate argument in Section 8.

5

Nonnegative sums of local inequalities

Fix 𝑛 = 4𝑟 + 1. For each 𝑟-set 𝑎 write 𝑥𝑎 = 1{𝑎∈ℱ } . Use the coordinates
⎧
{1 − 𝑥 𝑎
𝑧𝑎 = ⎨
{
⎩𝑥𝑎

⎧
{1
𝑠𝑎 = ⎨
{
⎩−1

𝑎 ∈ 𝒟,
𝑎 ∉ 𝒟.

𝑎 ∈ 𝒟,
𝑎 ∉ 𝒟.

They satisfy ∑𝑎 𝑠𝑎 𝑧𝑎 = 𝑞 and ∑𝑎 𝑧𝑎 = |ℱ △𝒟|. Call sets inside 𝒟 interior and other sets
exterior.
(i) If four copies of 𝑎 pass Lemma 5, then 𝑎 is exterior and 𝑧𝑎 = 0. Indeed a hit on [3] would
violate the length-three test.
(ii) If 𝑎 ⪯ 𝑏 and both are interior then 𝑧𝑎 ≤ 𝑧𝑏 . If both are exterior then 𝑧𝑏 ≤ 𝑧𝑎 .
(iii) Take an exterior 𝑢 and 𝑡 interior entries 𝑣1 , … , 𝑣𝑡 , where 1 ≤ 𝑡 ≤ 3. If positive multiplicities summing to four give a passing list, then
𝑡

𝑧𝑢 − ∑ 𝑧𝑣𝑗 ≤ 0.
𝑗=1

If 𝑢 is present, at least one interior entry is missing. Multiplicity contributes to the deadline test only. If some entries happen to coincide, counting their nonnegative deficits
more than once still gives a valid inequality.
Each row of the next certificate is an average of one of these inequalities. It therefore also
holds for fractional coordinates subject to the same local tests and 0 ≤ 𝑧𝑎 ≤ 1.

Working paper / 15 December 2026

5


VERSION 1.0.0, EXTERNAL REVIEW PENDING

6

Four disjoint sets in ranks six and seven

Coupled swaps

Split [𝑛] into three singleton blocks, 2𝑟 − 3 consecutive pairs and four final singleton blocks.
A profile lists the number of selected points in each block. Enumerate profiles of sum 𝑟 that
respect all capacities, in increasing lexicographic order from index zero. If a profile 𝑝 takes
exactly one point in 𝑗(𝑝) pairs, it represents 𝑤𝑝 = 2𝑗(𝑝) sets. Write 𝑍𝑝 for the average of their
𝑧-coordinates. The sign 𝑠𝑝 is determined by the first three blocks.
To lift a row on profiles to actual sets, take one fair bit per pair, independently between
pairs. An entry taking one point in a pair uses the bit to choose its position. Each entry may
complement this bit according to a fixed rule for that pair. Each marginal is uniform on the
represented sets. Multiple copies of a single entry must choose the same set. Two distinct
entries of the row may use different rules even if their profiles are identical.
Lemma 6. For an order row it suﬀices to check domination at all block endpoints, using common bits
for both entries. For a deadline row, let 𝐻 before a block denote the number of points already passed
minus total prior occupancy with multiplicity. On a singleton of occupancy 𝑏 require 𝑏 ≤ 𝐻 + 1. On
a pair let 𝑓 count copies taking both points, and let 𝑏 count copies taking one. A coupling of the form
above passes every bit assignment if in each pair one can choose a subcollection of the partial entries,
of total multiplicity 𝑎, with
𝑓 + max(𝑎, 𝑏 − 𝑎) ≤ 𝐻 + 1,

2𝑓 + 𝑏 ≤ 𝐻 + 2.

Proof. For order, within a pair the selected subsets of sizes zero, one and two are nested under the common-bit choice. The intermediate difference of prefix counts lies between the
endpoint differences. For deadlines, complement precisely the bits of the selected partial entries. The occupancy at the first point is then 𝑓 + 𝑎 or 𝑓 + 𝑏 − 𝑎, and at the end it totals 2𝑓 + 𝑏.
The new slack is independent of the bit, so the choices are independent between blocks.
For instance, take three entries with multiplicities (2, 1, 1), all selecting one point of the
same pair. With 𝐻 = 1, the first point can support two copies. Complement both singlemultiplicity entries against the doubled one. Either orientation gives exactly two at the first
point. Synchronizing all three would allow four copies and fail the test.
For a zero profile use the same test with one entry of multiplicity four. Its value is fixed
to zero. A row is always justified by the concrete instances in its own coupling. There is no
assumption that membership in ℱ is constant across a profile.

Working paper / 15 December 2026

6


VERSION 1.0.0, EXTERNAL REVIEW PENDING

7

Four disjoint sets in ranks six and seven

The four finite certificates

Set 𝐷 = 108 . Start with 𝑐𝑝 = 𝐷𝑠𝑝 𝑤𝑝 . For each row
𝑡

𝑍𝑢 − ∑ 𝑍𝑣𝑗 ≤ 0
𝑗=1

of integer weight ℎ > 0, add ℎ to 𝑐𝑢 and subtract ℎ from each 𝑐𝑣𝑗 . Include every occurrence.
The scalar product with 𝑍 can only decrease. If 𝑐𝑝 ≥ 𝑑𝑤𝑝 for all profiles not fixed to zero, then
𝐷𝑞 ≥ ∑ 𝑐𝑝 𝑍𝑝 ≥ 𝑑 ∑ 𝑤𝑝 𝑍𝑝 = 𝑑 |ℱ △𝒟|.
𝑝

𝑝

For fractional coordinates the last expression means the corresponding ℓ1 distance. The four
certificates in Table 1 have 𝑑 = 500,000. This proves (2) on each critical ground set and, by
Section 4, throughout the claimed range.
𝑟

𝑛

𝑟-sets

Profiles

Fixed profiles

Rows

Instances

3
4
5
6

13
17
21
25

286
2,380
20,349
177,100

147
780
4,256
23,653

25
103
459
2,156

397
2,395
12,995
58,347

3,176
76,640
1,663,360
29,873,664

Table 1: Certificates with factor 200, files ending in m.txt.gz. An instance is one row with a
fixed global choice of swap bits. Counts include multiplicity.

Example of the arithmetic for rank six. The 2,156 fixed profiles in Table 1 represent 17,710
sets. The certificate uses 16,183 order rows, 4,738 two-entry rows, 34,241 three-entry rows
and 3,185 four-entry rows. The minimum of 𝑐𝑝 − 𝑑𝑤𝑝 over the free profiles is exactly zero.
The initial weights on the two sides have opposite signs. The final test is coordinatewise,
including at the free exterior profiles.
Independent calculation on actual sets. A second implementation starts at ±22𝑟−3 𝐷 on
each actual set. It enumerates the bit choices, expands each row and checks its validity by
counting prefix occupancies on individual sets. A profile occurs uniformly over its 𝑤𝑝 members. Thus the required final coeﬀicient per free set in this calculation is 22𝑟−3 𝑑. This check
does not need the profile coeﬀicient updates of the first program. Both checkers use integer
arithmetic throughout verification. Floating point optimization was used only to find candidate rows and weights.

Working paper / 15 December 2026

7


VERSION 1.0.0, EXTERNAL REVIEW PENDING

8

Four disjoint sets in ranks six and seven

Removing the order assumption

Shifting can reduce the covering number. We give the reduction needed to handle this point,
adapting the argument for the nonshifted case in Section 2.3 of Frankl and Kupavskii [2].
Lemma 7. If 𝑛 ≥ 𝑟 + 3, 𝜈(ℱ ) ≤ 3 and 𝜏(ℱ ) > 3, there is a shifted family 𝒥 of size at least |ℱ |, with
matching number at most three and at least one member disjoint from {0, 1, 2}.
Proof. Shift as long as possible while keeping the covering number above three. If the result is
shifted, it has the required property. Otherwise there is a shift from 𝑗 to 𝑖 that would produce
a cover of size at most three. Adjoining 𝑗 to that cover gives a four-point cover of the current
family. It must be irredundant. Relabel this cover as 𝑊 = [4].
Shift outside 𝑊 only. For each 𝑤 ∈ 𝑊 there remains a member meeting 𝑊 just in 𝑤, as
the intersection with 𝑊 is unchanged in this process. In particular every {𝑤} ∪ {4, … , 𝑟 + 2}
is present. We may add all 𝑟-sets of [𝑟 + 3] meeting 𝑊 at least twice. A matching of four
members would use exactly one point of 𝑊 in each member and thus could not use an added
member. All 𝑟-sets of [𝑟 + 3] are now present. This complete subfamily survives any further
left shifts. Once shifting terminates, the member {3, … , 𝑟 + 2} gives the conclusion.
Lemma 8. If 𝜈(ℱ ) ≤ 3 and 𝐸 ∈ ℱ avoids a triple 𝐶 on 𝑛 ≥ 4𝑟 points, at least 𝐺(𝑛, 𝑟) members of
𝒟𝐶 are missing from ℱ .
Proof. Label 𝐶 = {𝑐1 , 𝑐2 , 𝑐3 }. Draw three ordered disjoint (𝑟 − 1)-sets 𝐴𝑖 uniformly from the
complement of 𝐸 ∪ 𝐶. The complement has size 𝑛 − 𝑟 − 3 ≥ 3(𝑟 − 1). At least one 𝐴𝑖 ∪ {𝑐𝑖 } must
be missing since otherwise they and 𝐸 form a matching of size four. Each 𝐴𝑖 has a uniform
marginal among 𝐺(𝑛, 𝑟) possibilities. The three lists of possible missing members are disjoint,
so the expected number missing is at most |𝒟𝐶 \ ℱ |/𝐺(𝑛, 𝑟).
For the shifted 𝒥 in Lemma 7, write 𝑚 = |𝒟 \ 𝒥|, 𝑒 = |𝒥 \ 𝒟| and 𝑞′ = 𝑚 − 𝑒. By Lemma 8
and (2),
2𝐺(𝑛, 𝑟) ≤ 2𝑚 = (𝑚 + 𝑒) + 𝑞′ ≤ 201𝑞′ ≤ 201𝑞.
This proves (3) and completes Proposition 3. In particular a maximizer has a three-point
cover, and equality of cardinalities forces the whole of 𝒟𝐶 . This proves the classification for
𝑛 > 4𝑟 through rank six. The partition argument in Section 10 handles 𝑛 = 4𝑟.

Working paper / 15 December 2026

8


VERSION 1.0.0, EXTERNAL REVIEW PENDING

9

Four disjoint sets in ranks six and seven

Certificates with prescribed membership

For the next calculations take a shifted family with 𝜈 ≤ 3 and an exterior member, as in
Lemma 7. Such a family contains the first exterior 𝐸0 = {3, … , 𝑟 + 2} and hence all 𝑟-sets of
[𝑟+3]. If it contains a second exterior it also contains 𝐸1 = {3, … , 𝑟+1, 𝑟+3}, by coordinatewise
comparison. We allow any 𝑛 ≥ 4𝑟 in the rules of Sections 5–7. Partitions still begin with three
singleton blocks. Write 𝑎(𝑝) and 𝑏(𝑝) for the earliest and latest sets of profile 𝑝.
Additional zero coordinates. A branch specifies two lists 𝑃, 𝑁 of exterior sets known to be
present and absent respectively. Each listed set is alone in its profile. For an interior profile 𝑝,
set 𝑍𝑝 = 0 if 𝑏(𝑝) ⪯ 𝑢 for some 𝑢 ∈ 𝑃. For an exterior profile set 𝑍𝑝 = 0 if 𝑣 ⪯ 𝑎(𝑝) for some
𝑣 ∈ 𝑁. An exterior coordinate also vanishes if its entry together with an entry of 𝑃 passes
the deadline test with positive multiplicities summing to four, uniformly in the coupling. In
each case every set in the profile has the asserted status.
Rows using a present member. In addition to the earlier rows, one may complete a deadline
test by appending an entry 𝑢 ∈ 𝑃. Since 𝑢 is present, the list of the other entries cannot all be
present. The same row inequality follows with no coeﬀicient for the appended entry.
A strict integer test. Use 𝐷 = 109 and 𝑑 = 1. Fix an entry 𝐼 of 𝑃 and decrease its initial
coeﬀicient by 𝑈. Its coordinate is one. If every free coeﬀicient after the row operations is at
least the profile weight, then
𝐷𝑞 − 𝑈 ≥ ∑ 𝑐𝑝 𝑍𝑝 ≥ 0.
𝑝

For a certified deficit 𝛿 we use 𝑈/𝐷 = 𝛿 − 1 + 1/100. Integrality gives 𝑞 ≥ 𝛿. Both verifiers
reconstruct the actual prescribed sets from the input, check them against the branch specification and verify the integer inequalities.
How the branches are specified. The next pages give the required hypotheses and the cutoffs. The supplement lists the extra membership queries explicitly in segundo.py. The script
ramas.py exhausts all Boolean choices for those queries, even inconsistent ones. It checks
that each assignment satisfying the required hypotheses is covered. For the eight strengthened certificates it checks that the same branches are used with the additional exclusion in
Section 15.

Working paper / 15 December 2026

9


VERSION 1.0.0, EXTERNAL REVIEW PENDING

10

Four disjoint sets in ranks six and seven

The complete and two-out-of-seven regimes

At 𝑛 = 4𝑟 the average in Section 4 shows that each partition has exactly one part outside ℱ at
equality, without any condition on 𝜏. Thus the missing 𝑟-sets are intersecting, as any disjoint
pair extends to a partition. Their size is (4𝑟−1
𝑟−1 ). The equality case of Erdős–Ko–Rado [10]
applies. Here is a direct proof. A path of single exchanges from a member to a missing set
gives 𝑅 + 𝑖 ∈ ℱ and 𝑅 + 𝑗 ∉ ℱ , writing + for adjoining one point. If an (𝑟 − 1)-set 𝑆 avoids
𝑅, 𝑖, 𝑗, compare partitions starting with 𝑅 + 𝑖, 𝑆 + 𝑗 and 𝑅 + 𝑗, 𝑆 + 𝑖, keeping the other two parts
fixed. Then 𝑆 + 𝑖 ∈ ℱ and 𝑆 + 𝑗 ∉ ℱ . Any two (𝑟 − 1)-sets avoiding 𝑖, 𝑗 have a common
disjoint such set, so this conclusion holds for all of them. Every 𝑟-set avoiding 𝑗 is disjoint
from a missing 𝑆 + 𝑗 and belongs to ℱ . This gives 𝒦.
The next size. At 𝑛 = 4𝑟 + 1 put 𝑍 = {3𝑟 − 1, … , 4𝑟 − 2}. If 𝑍 is present, shifting gives every
𝑟-set of [4𝑟 − 1]. Any set going outside would leave 3𝑟 points in that support available for
three more members. The family must be precisely 𝒦. When 𝑍 is absent the first four lines
below give strictly smaller bounds.
Two points among seven. Let 𝑊 = {5, 6} ∪ {𝑛 − 𝑟 + 2, … , 𝑛 − 1}. If 𝑊 is present, shifting
gives every member of 𝒜2 with the seven points [7]. Any other member would leave six
points of [7] free. Pair them and complete to three disjoint members avoiding the added set,
which is possible since 𝑛 ≥ 4𝑟. If there is exactly one exterior, Lemma 8 gives 𝑞 ≥ 𝐺 − 1 and
direct substitution gives strict inequality in the five cases below. Otherwise 𝐸1 is present. We
exclude equality when 𝑊 is absent by the last five lines.
𝑟

𝑛

Required

Files, by prefix

3
4
5
6

13
17
21
25

+𝐸0 , −𝑍
+𝐸0 , −𝑍
+𝐸0 , −𝑍
+𝐸0 , −𝑍

c3
c4
c5
inA,outB,inC,outC

3
3
4
4
5

14
15
18
19
22

+𝐸1 , −𝑊
+𝐸1 , −𝑊
+𝐸1 , −𝑊
+𝐸1 , −𝑊
+𝐸1 , −𝑊

a3
b3
a4
b4
a5

Minimum 𝑞

Upper bound

2
15
154
1,541

164
1,364
11,627
100,946

18
33
121
216
931

181
202
1,574
1,840
13,775

For example, the four branches for 𝑛 = 25 query 𝐴 = {3, 4, 13, 14, 19, 20}, then 𝐵′ =
{5, 6, 9, 10, 17, 18} if 𝐴 is absent, then 𝐶′ = {7, 8, 13, 14, 17, 18} if 𝐵′ is present. A branch
may omit a redundant hypothesis. Here and below a plus sign means present and a minus
sign means absent.

Working paper / 15 December 2026

10


VERSION 1.0.0, EXTERNAL REVIEW PENDING

11

Four disjoint sets in ranks six and seven

The Hilton–Milner regime

Write 𝑛𝑟 = 16, 20, 23, 26 in ranks 3, 4, 5, 6, respectively. We first prove the assertions for shifted
families at 𝑛𝑟 . If the only exterior is 𝐸0 , the deficit is at least 𝐺 − 1 by Lemma 8. We record
what equality means, for every 𝑟 ≥ 3 and 𝑛 ≥ 4𝑟 + 1.
Lemma 9. If 𝜈(ℱ ) ≤ 3, the only exterior is 𝐸 and 𝑞 = 𝐺 − 1, the family is ℋ.
Proof. In Lemma 8 the expected number of missing members is at most one, so exactly one is
missing on every draw. All 𝐺 holes are in the three lists used there. For a fixed centre compare
two (𝑟 − 1)-sets that differ by one point. Their union has size 𝑟 and the remaining 𝑛 − 2𝑟 − 3
points outside this union, the centres and 𝐸 suﬀice to choose the same two disjoint sets of
size 𝑟 − 1 for the other positions, since 𝑛 ≥ 4𝑟 + 1. The two indicators of absence must agree.
Single-point changes connect all choices in the list. One entire list is absent and the other two
are present.
If there are at least two exterior members, 𝐸1 is present. The next bounds are strict compared with |ℋ|.
𝑟

𝑛

Required

Files

3
3
4
5
6

16
16
20
23
26

+𝐸1 , −𝐽
+𝑌
+𝐸1
+𝐸1
+𝐸1

sinW
conY
d4
d5
ia,ib,ob

Minimum 𝑞

Upper bound

45
45
286
1,365
6,188

229
229
2,179
16,780
123,095

For 𝑟 = 3 we used 𝐽 = {3, 4, 15} and 𝑌 = {3, 5, 6}. For 𝑟 = 6 query {5, 6, 10, 11, 16, 17} and, if
absent, {3, 4, 8, 14, 15, 24}.
The exceptional triples. If 𝐽 is present and 𝑌 absent, the exterior members are exactly the
eleven triples {3, 4, 𝑗} with 5 ≤ 𝑗 < 16. Choose three disjoint pairs from {5, … , 15} and adjoin
one distinct centre to each. There is a spare 𝑗 for the fourth triple. Hence at least one of the
three is absent. Uniform sampling gives at least (11
2 ) = 55 holes, so 𝑞 ≥ 55 − 11 = 44. The
comparison in Lemma 9 shows that equality removes precisely one entire list of pairs. What
remains is ℋ ′ .

Working paper / 15 December 2026

11


VERSION 1.0.0, EXTERNAL REVIEW PENDING

12

Four disjoint sets in ranks six and seven

Propagating the exact deficit

We prove for all 𝑛 ≥ 𝑛𝑟 that a shifted family with an exterior has deficit at least 𝐺(𝑛, 𝑟) − 1.
In ranks at least four the bound increases by one if there are at least two exterior members.
These assertions hold at 𝑛𝑟 by Section 11. We induct on rank and then ground-set size.
In rank two the auxiliary statement needed is 𝑞 ≥ 𝑛 − 6 for 𝑛 ≥ 16 in the presence of an
exterior. The bound |ℱ | ≤ 2𝑛 from Section 4 gives it. Alternatively, l2 gives 𝑞 ≥ 10 at 16 and
the same induction below applies. A shifted family of singletons without a four-matching
has no exterior.
Fix 𝑛 > 𝑛𝑟 and split at the last point. The deletion still contains 𝐸0 and also retains 𝐸1 if
present. It remains to show that the deficit of the link is at least
𝑛−𝑟−4
).
𝐺(𝑛, 𝑟) − 𝐺(𝑛 − 1, 𝑟) = (
𝑟−2
If the link has an exterior, use the result for the lower rank at 𝑛 − 1 ≥ 𝑛𝑟−1 . For 𝑟 ≥ 4 this gives
𝑛−𝑟−3
𝑛−𝑟−4
(
)−1≥(
).
𝑟−2
𝑟−2
For 𝑟 = 3 the auxiliary rank-two statement gives 𝑛 − 7 as required.
If the link has no exterior, its deficit counts the missing interior sets using the last point.
By the proof of Lemma 8 applied to 𝐸0 , at least 𝐺(𝑛, 𝑟) interior sets meeting the centres in one
point and avoiding 𝐸0 are missing. Within each of the three lists the missing (𝑟 − 1)-subsets
are closed under upward moves. The last point occurs in at least their average number over
the 𝑛 − 𝑟 − 3 available points. Indeed replacing an earlier point by the last one injects the
missing sets using just the earlier of these points into those using just the last. The link thus
contributes at least
𝑛−𝑟−3
𝑛−𝑟−4
𝑟−1
(
)=(
).
𝑛−𝑟−3
𝑟−1
𝑟−2
This completes the induction. In rank three, equality with two or more exteriors forces equality of the deletion with two or more exteriors. By induction the deletion is ℋ ′ . Any member
through the last point outside this same model would, by replacing that point with an unused
earlier point outside the five special points, give a forbidden member of the deletion. Thus
the family is contained in the model and equal by size.
The rank-six Lean proof uses u2 through u5 to avoid dependence on smaller restricted
17
). The same
maxima. At 𝑛 = 26 in ranks 2 through 5 with 𝐸0 present these give 𝑞 ≥ (𝑟−1
)
induction with fixed offset 9 gives 𝑞 ≥ (𝑛−9
in
those
ranks.
This
supplies
the
link
bound for
𝑟−1
rank six.

Working paper / 15 December 2026

12


VERSION 1.0.0, EXTERNAL REVIEW PENDING

13

Four disjoint sets in ranks six and seven

Reversing shifts

In proving the upper bounds we applied Lemma 7. The final shifted family still has covering
number greater than three, as it contains every 𝑟-set of [𝑟 + 3]. If the starting family was
optimal the enlargement step in that lemma cannot have added any set. It remains to undo
shifts and relabellings.
The inverse graph. Suppose shifting 𝑦 to 𝑥 gives a family ℳ. A variable is an (𝑟 − 1)-set 𝑅
avoiding both labels such that 𝑅 + 𝑥 ∈ ℳ and 𝑅 + 𝑦 ∉ ℳ, where + denotes adjoining a point.
Only these variables can have changed orientation. Join disjoint variables 𝑅, 𝑆 when there
exist two disjoint members of ℳ avoiding 𝑅 ∪ 𝑆 ∪ {𝑥, 𝑦}. Those members were unchanged.
Opposite orientations on 𝑅, 𝑆 therefore give a forbidden four-matching. If this graph is connected, the preimage is ℳ or its transposition by 𝑥, 𝑦. With no variables the preimage is fixed.
Complete families with deletions. For use also in Theorem 2, assume ℳ is supported on
4𝑟 − 1 points with at most ℓ members missing from the complete family, where
ℓ < min {(

2𝑟
2𝑟
), 1 ( )} .
𝑟−1 2 𝑟

(4)

Only 𝑥 in the support and 𝑦 outside could introduce a new point into the support on reversal.
In this case the variables are all but at most ℓ of the (𝑟 − 1)-sets on the other 4𝑟 − 2 points.
Two variables leave at least 2𝑟 points there, so they have a common disjoint variable by (4).
Any disjoint pair leaves 2𝑟 points which admit 12 (2𝑟
𝑟 ) partitions into two 𝑟-sets. At most ℓ partitions are blocked. Thus every disjoint pair is an edge, and the graph is connected. Reversal
preserves containment in some support of size 4𝑟 − 1.
The family 𝒜2 . Here 𝑥 must be a special point and 𝑦 an ordinary point if there is any variable.
Each variable uses exactly one of the other six special points. Two disjoint variables leave four
such points for the two witnesses, which can be completed since 𝑛 ≥ 4𝑟. Any two variables
have a common disjoint variable. Choose a fresh special point and 𝑟 − 2 fresh ordinary points
avoiding 𝑦. This proves connectivity.

Working paper / 15 December 2026

13


VERSION 1.0.0, EXTERNAL REVIEW PENDING

14

Four disjoint sets in ranks six and seven

Reversing the remaining models

A single argument covers ℋ and ℋ ′ . Keep 𝐿, 𝑐, 𝐸 as in the definition of ℋ, allowing also |𝐸| = 2
when 𝑟 = 3. An 𝑟-set 𝐴 belongs to the model exactly when
𝐴∩𝐿≠∅

or

(𝑐 ∈ 𝐴 and 𝐴 ∩ 𝐸 ≠ ∅)

or

𝐸 ⊆ 𝐴.

For |𝐸| = 2 the last two alternatives say that 𝐴 uses two of the three points in 𝐸 ∪ {𝑐}, giving
ℋ ′ . Call the points outside 𝐿 ∪ {𝑐} ∪ 𝐸 ordinary.
If 𝑅 is a variable, 𝑅 + 𝑦 fails all three tests. In particular 𝑦 ∉ 𝐿, 𝑅 avoids 𝐿, and some point
of 𝐸 is outside 𝑅 + 𝑦. Also 𝑥 belongs to 𝐿 ∪ {𝑐} ∪ 𝐸 since adding an ordinary point cannot
change a failed test to a success. Throughout this regime 𝑛 ≥ 4𝑟 + 2, so there are at least 3𝑟 − 1
ordinary points. Even after excluding 𝑦 and two variables, at least 𝑟 ordinary points remain.
A full centre moves. If 𝑥 ∈ 𝐿, any two variables admit a common disjoint variable 𝑆 made
of ordinary points avoiding 𝑦. For each of the two variables 𝑅 we need two disjoint witnesses
outside 𝑅 ∪ 𝑆 ∪ {𝑥, 𝑦}. Reserve the other point of 𝐿 for the first witness. If 𝑐 ∈ 𝑅 + 𝑦, the failure
of the second test leaves all of 𝐸 available for the other. Otherwise use 𝑐 together with a spare
point of 𝐸. The prescribed parts can be completed disjointly since at least 𝑛 − 2𝑟 ≥ 2𝑟 points
are available.
All other moves. When 𝑥 ∉ 𝐿, any disjoint pair of variables is adjacent. Use one full centre
for each witness and complete as above. For each variable 𝑅 choose a small set 𝑋𝑅 of special
points avoiding 𝑅, 𝑥, 𝑦, with |𝑋𝑅 | ≤ 𝑟 − 1, such that 𝑋𝑅 + 𝑥 passes a test and 𝑋𝑅 + 𝑦 fails all
three. Adding ordinary points to 𝑋𝑅 up to size 𝑟 − 1 gives a variable.
• If 𝑥 = 𝑐, take a spare 𝑒 ∈ 𝐸 outside 𝑅 + 𝑦 and put 𝑋𝑅 = {𝑒}. Indeed 𝑅 meets 𝐸 because
𝑅 + 𝑐 is in the model. That point of 𝐸 is absent from {𝑒, 𝑦}.
• If 𝑥 ∈ 𝐸, then either 𝐸 \ {𝑥} ⊆ 𝑅 or 𝑐 ∈ 𝑅 and 𝑅 avoids 𝐸. The failure for 𝑅 + 𝑦 implies that
𝑦 is ordinary. Take 𝑋𝑅 = {𝑐} in the first case and 𝑋𝑅 = 𝐸 \ {𝑥} in the second.
For any two variables the selected sets are equal or disjoint. In the first case complete the
shared set to a common disjoint neighbour. In the second, complete the first set avoiding
the first variable. This neighbour misses the second selected set. Complete that second set
avoiding both this neighbour and the second variable. Thus every pair is joined by a path of
length at most three. This proves Theorem 4.

Working paper / 15 December 2026

14


VERSION 1.0.0, EXTERNAL REVIEW PENDING

15

Four disjoint sets in ranks six and seven

Families very near the complete example

At 𝑛 = 4𝑟 + 1 put 𝛿𝑟 = 𝐵(𝑛, 𝑟) − (4𝑟−1
𝑟 ). The following thresholds suﬀice for the sharp distance
bound.
𝑟

𝛿𝑟

𝑑𝑟

𝑑𝑟 − 𝛿 𝑟 − 1

2𝑟
(𝑟−1
)

1 2𝑟
( )
2 𝑟

3
4
5
6

1
14
153
1,540

2
17
172
1,688

0
2
18
147

15
56
210
792

10
35
126
462

We claim that 𝜈(ℱ ) ≤ 3, 𝜏(ℱ ) > 3 and 𝑞 < 𝑑𝑟 imply containment in a complete family on
4𝑟 − 1 points. In rank three this is immediate from the classification. In the other ranks first
apply Lemma 7. In a shifted family let
𝑍∗ = {𝑟 + 1 + 3𝑗 ∶ 0 ≤ 𝑗 < 𝑟}.
If 𝑍∗ is present, any member extending outside [4𝑟 − 1] passes the deadline test with three
copies of 𝑍∗ . Indeed such a member uses at most 𝑟 − 1 places through prefix 4𝑟 − 1, and the
𝑗th point of 𝑍∗ counted from one is at 𝑟 − 2 + 3𝑗. Hence the family is supported inside [4𝑟 − 1].
If 𝑍∗ is absent, 𝑍 is absent too. The files with suﬀix Plus in the first four lines of Section 10,
for ranks four through six, give 𝑞 ≥ 𝑑𝑟 . They use one extra zero rule. An exterior profile vanishes if 𝑍∗ ⪯ 𝑎(𝑝). This also explains why 𝑍∗ need not form a singleton profile. In reversing
the reduction we may remove added sets. At all steps the family still has size at least that of
the initial family, so at most 𝑑𝑟 − 𝛿𝑟 − 1 sets are missing from the current complete family.
By (4) reversal preserves the asserted containment.
Corollary 10. For 𝑛 = 4𝑟 +1, let 0 ≤ 𝑗 ≤ 𝑑𝑟 −𝛿𝑟 −1. The number of labelled families with 𝜈(ℱ ) ≤ 3,
𝜏(ℱ ) > 3 and |ℱ | = (4𝑟−1
𝑟 ) − 𝑗 is
)
4𝑟 + 1 (4𝑟−1
(
)( 𝑟 ).
4𝑟 − 1
𝑗
Proof. Containment was proved above. Any 𝑗 deletions are allowed since every triple misses
4𝑟−2
at least (4𝑟−4
𝑟 ) > 𝑗 members before deletion. Each point of the support lies in ( 𝑟−1 ) > 𝑗
members, so the support is unique.
In rank six the range is 0 ≤ 𝑗 ≤ 147. There are 300 labelled maximizers and 30,284,100
families one member below the maximum.

Working paper / 15 December 2026

15


VERSION 1.0.0, EXTERNAL REVIEW PENDING

16

Four disjoint sets in ranks six and seven

Sharp distance and its equality cases

Write 𝐵 = 𝐵(𝑛, 𝑟). If 𝜏(ℱ ) ≤ 3, extend a cover to a triple 𝐶. Then ℱ ⊆ 𝒟𝐶 and the distance
is 𝑞. For 𝑞 > 0 this is strictly less than 𝐾𝑟 𝑞. If 𝑞 = 0, Theorem 1 gives equality. Now suppose
𝜏(ℱ ) > 3.
Above the first size. For 𝑛 ≥ 4𝑟 + 2 we claim 𝐵 ≤ 22𝑞. In the five cases of 𝒜2 in Section 10
the minimum deficits are 17, 32, 120, 215, 930 in row order. Substitution suﬀices. For 𝑛 ≥ 𝑛𝑟
Theorem 4 gives 𝑞 ≥ 𝐺(𝑛, 𝑟) − 1. We use
𝑛−𝑟−3
).
𝐵(𝑛, 𝑟) + 22 ≤ 22(
𝑟−1
For a short verification, fix 𝑚 = 𝑟 + 3 and put
𝑛−𝑚
) − 𝐵(𝑛, 𝑗),
𝐷𝑗 (𝑛) = 22(
𝑗−1

1 ≤ 𝑗 ≤ 𝑟.

We have 𝐷1 = 19 and 𝐷𝑗 (𝑛 + 1) = 𝐷𝑗 (𝑛) + 𝐷𝑗−1 (𝑛) for 𝑗 > 1. At 𝑛 = 𝑛𝑟 the initial rows for
increasing 𝑟 are
19 178 716
19 232 1256 3827
19 267 1679 6000 11885
19 302 2163 8865 20229 6853
so the assertion follows by induction. Now any triple gives distance at most |ℱ | + 𝐵 ≤ 44𝑞 <
𝐾𝑟 𝑞.
The critical size. Let 𝑛 = 4𝑟 + 1 and let 𝑑𝑟 be as in Section 15. A uniformly random triple
𝑛
misses each member with probability 𝑎 = (𝑛−𝑟
3 )/( 3 ). Hence some triple gives distance at
most 𝑞 + 2𝑎(𝐵 − 𝑞). If 𝑞 ≥ 𝑑𝑟 , divide by 𝑞 and substitute 𝑑𝑟 for 𝑞 to get the upper bounds
9983
,
143

98828
,
1445

2487
,
43

99615431
.
1941200

Each is strictly below 𝐾𝑟 . All these comparisons use integer arithmetic.
If 𝑞 < 𝑑𝑟 , take a triple inside the support from Section 15. Then
4𝑟 − 4
) ≤ 𝐾𝑟 𝑞
|ℱ △𝒟𝐶 | ≤ 𝑞 + 2(
𝑟
since 𝑞 ≥ 𝛿𝑟 . The last inequality is strict unless 𝑞 = 𝛿𝑟 , when the support is complete. Conversely, for that complete family every triple misses at least (4𝑟−4
𝑟 ) members and every internal triple attains this bound. This proves Theorem 2, including its equality statement.

Working paper / 15 December 2026

16


VERSION 1.0.0, EXTERNAL REVIEW PENDING

17

Four disjoint sets in ranks six and seven

How many maximizers are there?

We count families on the labelled set [𝑛]. The answer changes abruptly when the maximizing
construction changes. For example, in the restricted problem on six-sets the number goes
from 300 to 787,386,600 when one adds a twenty-sixth point.
Corollary 11. For 3 ≤ 𝑟 ≤ 6 the ordinary problem has 1, 𝑛 and (𝑛3) maximizers in the three successive
ranges of Theorem 1. For 𝑛 ≥ 4𝑟 the numbers of restricted maximizers in the corresponding columns
of Theorem 4 are
𝑛
(
),
4𝑟 − 1

𝑛
( ),
7

𝑛
𝑛−3
𝑛−2
( ) ((𝑛 − 2)(
) + 1{𝑟=3} (
)) .
2
𝑟
3

Proof. A complete family determines its support. In the ordinary problem the entire layer
gives a single choice below 4𝑟, even when empty. At 4𝑟 the classification in the partition
argument gives all choices of the omitted point. In 𝒟𝐶 we recover 𝐶 as the set of points
whose full stars are present. For every other point one can complete it to an 𝑟-set avoiding 𝐶.
For a family of either Hilton–Milner type the membership rule in Section 14 involves only
𝐿, 𝑐, 𝐸. Call 𝐴, |𝐴| ≤ 𝑟, forcing if every 𝑟-set containing 𝐴 belongs to the family. To test this it
suﬀices to add points outside 𝐿 ∪ {𝑐} ∪ 𝐸. There are at least 𝑟 such points. More precisely, we
may complete 𝐴 without adding any further named point, and the rule is increasing. Thus 𝐴
is forcing exactly if
𝐴 ∩ 𝐿 ≠ ∅,

or

𝑐 ∈ 𝐴 and 𝐴 ∩ 𝐸 ≠ ∅,

or

𝐸 ⊆ 𝐴.

The forcing singletons recover 𝐿. Among points outside 𝐿, the forcing pairs form a star with
centre 𝑐 and 𝑟 leaves 𝐸 in the ordinary Hilton–Milner type. In the other type, available only at
rank three, they form a triangle on {𝑐} ∪ 𝐸. The triangle determines the family, and any of its
vertices could have been named 𝑐. This explains the unordered choice of three points, with
no factor of three.
In the two-out-of-seven family the forcing pairs are exactly the pairs from the distinguished seven-set. Any other pair can be completed using points outside this set. This recovers the seven-set and gives the remaining count.
The question for five-sets. Jung asks for the equality cases at 22 points and above in the final
paragraph of Section 7 of [9]. At 22 there are 170,544 maximizers, all of the two-out-of-seven
type. At 23 there are 82,372,752, all of Hilton–Milner type. The latter description persists for
every 𝑛 ≥ 23. The Lean statement Four.five_question uses the extremal number directly
and makes no assumption of shiftedness.

Working paper / 15 December 2026

17


VERSION 1.0.0, EXTERNAL REVIEW PENDING

18

Four disjoint sets in ranks six and seven

Counting every family near the maximum

We now drop the restriction on covers and count all families of a given size. Let 𝑁(𝑛, 𝑟, 𝑚) be
the number of labelled 𝑟-graphs on [𝑛] of size 𝑚 with matching number at most three. Write
𝑅(𝑛, 𝑟) for the maximum under the additional condition 𝜏 > 3 and 𝑃(𝑛, 𝑟) for the number
attaining that maximum. Set (𝑏𝑎) = 0 for 𝑏 > 𝑎.
Theorem 12. For 3 ≤ 𝑟 ≤ 6 and 𝑛 ≥ 4𝑟, or 𝑟 = 7 and 𝑛 ≥ 31, for every 𝑚 ≥ 𝑅(𝑛, 𝑟) we have
𝑛 𝐵(𝑛, 𝑟)
) + 1{𝑚=𝑅(𝑛,𝑟)} 𝑃(𝑛, 𝑟).
𝑁(𝑛, 𝑟, 𝑚) = ( )(
3
𝑚
For 3 ≤ 𝑟 ≤ 6 and 𝑛 = 4𝑟 + 1, put 𝑀 = (4𝑟−1
𝑟 ). The following identity holds down to 𝑚 =
𝐵(𝑛, 𝑟) − 𝑑𝑟 + 1, where 𝑑𝑟 is from Section 15.
𝑛 𝐵(𝑛, 𝑟)
𝑛
𝑀
)+(
)( ).
𝑁(𝑛, 𝑟, 𝑚) = ( )(
3
𝑚
4𝑟 − 1 𝑚
Proof. For distinct triples 𝐶, 𝐶′ choose 𝑥 ∈ 𝐶 \ 𝐶′ . Every 𝑟-set containing 𝑥 and avoiding 𝐶′
belongs to 𝒟𝐶 \ 𝒟𝐶′ . There are (𝑛−4
𝑟−1 ) such sets. It follows that if
𝑛−4
)
𝑚 > 𝐵(𝑛, 𝑟) − (
𝑟−1
a family of size 𝑚 with a three-point cover has a unique such triple. Counting the choices of
the triple and then of 𝑚 members gives exactly the first term.
The example ℋ gives 𝑅(𝑛, 𝑟) ≥ 𝐵(𝑛, 𝑟) − 𝐺(𝑛, 𝑟) + 1, so the strict inequality holds at and
above 𝑅. The remaining families contribute only at 𝑚 = 𝑅, where we have counted them in
Corollary 11 and, for rank seven, in Section 29. At 4𝑟 + 1 points the displayed strict inequality
still holds at 𝐵(𝑛, 𝑟) − 𝑑𝑟 + 1 by direct substitution for 3 ≤ 𝑟 ≤ 6. For 𝑚 ≤ 𝑀, Corollary 10
supplies the second term. For 𝑚 > 𝑀 it vanishes.
Example. For six-sets on 25 points we obtain, over the whole interval 100,800 ≤ 𝑚 ≤
102,487,
102,487
100,947
) + 300(
).
𝑁(25, 6, 𝑚) = 2300(
𝑚
𝑚
The second term first appears at 100,947 when 𝑚 decreases. The formula resolves individual
sizes exactly. For asymptotic enumeration over all sizes at large 𝑛, see [12].

Working paper / 15 December 2026

18


VERSION 1.0.0, EXTERNAL REVIEW PENDING

19

Four disjoint sets in ranks six and seven

Real weights on the ordered ground set

Give each 𝑟-set 𝑎 a number 𝑥𝑎 ∈ [0, 1]. Require, for each list passing Lemma 5,
∑

(1 − 𝑥𝑎 ) ≥ 1.

𝑎∈{𝑎1 ,𝑎2 ,𝑎3 ,𝑎4 }

The sum counts each distinct set once. The constraints include lists with repetitions. Indicators of shifted families with 𝜈 ≤ 3 satisfy them. Every feasible indicator has 𝜈 ≤ 3, since a
disjoint list passes. An arbitrary relabelling can destroy feasibility.
Theorem 13. For 3 ≤ 𝑟 ≤ 6 and every 𝑛, the maximum of ∑𝑎 𝑥𝑎 is the value in Theorem 1. The
maximizer is unique. Its support is the whole layer for 𝑛 < 4𝑟, the sets avoiding 𝑛 − 1 for 𝑛 = 4𝑟, and
𝒟 for 𝑛 > 4𝑟. All its nonzero entries are one. In the last range
∑ |𝑥𝑎 − 1𝒟 (𝑎)| ≤ 200(𝐵(𝑛, 𝑟) − ∑𝑎 𝑥𝑎 ).
𝑎

Proof. For 𝑛 < 4𝑟 no list passes. The argument for 𝑛 = 4𝑟 works for every positive rank. Each
partition into four 𝑟-sets has weight at most three. Averaging proves the bound, attained by
avoiding the last point 𝑝 = 𝑛 − 1 by the test at 𝑡 = 𝑛 − 1. At equality every partition has weight
three.
Put 𝑊 = [3𝑟 − 1]. For any 𝑟-set 𝑍 disjoint from 𝑊 containing 𝑝, four copies pass. Indeed
for 𝑡 ≤ 𝑛 − 2 the prefix count of 𝑍 is at most max(0, 𝑡 − 3𝑟 + 1), and for 𝑡 = 𝑛 − 1 it is 𝑟 − 1. Thus
𝑥𝑍 = 0. Every 𝑟-set avoiding 𝑝 with at most one element outside 𝑊 has weight one. Choose
such a disjoint 𝑍 and complete both to a partition.
Take any 𝐴 avoiding 𝑝. Replace 𝑖 ∈ 𝐴\𝑊 by 𝑗 ∈ 𝑊 \𝐴. Choose 𝑟−1 points 𝑇 in 𝑊 \(𝐴∪{𝑗}).
Both 𝑇 ∪ {𝑗} and 𝑇 ∪ {𝑖} have weight one. Complete 𝐴, 𝑇 ∪ {𝑗} to a partition, then exchange
𝑖, 𝑗. The partition sums show that the weight of 𝐴 is unchanged. Iteration gives weight one.
A partition now forces weight zero on each set through 𝑝.
For 𝑛 > 4𝑟 replace 𝑥𝑎 by 𝑦𝑎 = max𝑏⪰𝑎 𝑥𝑏 . Replacing each list entry by a chosen maximizer
preserves the prefix tests. The deficit sum for 𝑦 on the original list dominates that for 𝑥 on
the image list, since a repeated image has nonnegative deficit. Thus 𝑦 is feasible. It is also
monotone. Write 𝑒 = ∑𝑎∉𝒟 𝑦𝑎 . The desired inequality is equivalent to 199 ∑𝑎 𝑦𝑎 + 2𝑒 ≤ 199𝐵,
which passes down to 𝑥 coordinatewise.
The certificates of Section 7 give this inequality at 𝑛 = 4𝑟 + 1. Deletion and link preserve
feasibility as in Section 4. In the link add the last point to each entry of a passing list. Only
the full prefix needs checking, and 4𝑟 ≤ 𝑛. For the auxiliary rank two at 𝑛 = 13 only the six
exterior pairs in {3, 4, 5, 6} can have positive weight, by the fourfold test. For each such pair 𝐸
the other eight points outside 𝐸 ∪ [3] can be assigned cyclically to the three centres in eight
ways, using three consecutive points each time. Each list of four disjoint pairs so obtained
contributes at least 𝑦𝐸 in missing interior weight. The 24 interior pairs are distinct. Hence
8𝑒 ≤ 6 ∑𝑎∈𝒟 (1 − 𝑦𝑎 ), which suﬀices. Rank one follows from the fourfold test. Finally 1𝒟
passes by the test at 𝑡 = 3, and equality in the size bound forces zero distance.

Working paper / 15 December 2026

19


VERSION 1.0.0, EXTERNAL REVIEW PENDING

20

Four disjoint sets in ranks six and seven

Sharp bounds at the partition size

At 𝑛 = 4𝑟 we can discard all the list constraints except partitions and lists of four identical
entries. The resulting program is particularly simple. Call an 𝑟-set 𝑍 forced if 4|𝑍 ∩ [𝑡]| ≤ 𝑡 for
every 𝑡. Write 𝑝 = 𝑛 − 1. Each forced set contains 𝑝, by the test at 𝑡 = 𝑛 − 1. We require only
0 ≤ 𝑥𝐴 ≤ 1,

𝑥𝑍 = 0 for forced 𝑍,

∑ 𝑥𝐴 ≤ 3 for each partition 𝑃 into four 𝑟-sets.
𝐴∈𝑃

Write 𝑤𝐴 = 1{𝑝∉𝐴} and 𝑞 = (𝑛−1
𝑟 ) − ∑𝐴 𝑥𝐴 . As before 𝑞 ≥ 0.
Theorem 14. For every 𝑟 ≥ 1 the inequality
∑ |𝑥𝐴 − 𝑤𝐴 | ≤ 𝐾𝑞
𝐴

holds with 𝐾 = 8(3𝑟 + 1)(17𝑟 + 1) − 1. Any such 𝐾 satisfies 𝐾 ≥ 2𝑟 − 1. For 1 ≤ 𝑟 ≤ 7 the sharp
constants, in order, are
1,

3,

187
,
37

7,

9,

11,

13.

Consequently Theorem 13 admits the factor 200 for every 𝑛 and 3 ≤ 𝑟 ≤ 6, measuring
distance to the indicated optimizer and loss from its value. Below 4𝑟 the distance is the loss.
At 4𝑟 the upper bounds just stated apply. Sharpness here concerns the displayed partition
program. Additional constraints from lists with two or three distinct sets may exclude a witness.
Counting forced sets. Let 𝑏(𝑚, 𝑘) count the 𝑘-sets of [𝑚] passing the fourfold test. Then
𝑏(𝑚, 0) = 1, 𝑏(𝑚, 𝑘) = 0 for 𝑚 < 4𝑘, and otherwise splitting on the last point gives 𝑏(𝑚, 𝑘) =
𝑏(𝑚 − 1, 𝑘) + 𝑏(𝑚 − 1, 𝑘 − 1) for 𝑘 > 0. Hence for 𝑚 ≥ 4𝑘,
𝑚
𝑚
𝑚 − 4𝑘 + 1 𝑚
( ).
)=
𝑏(𝑚, 𝑘) = ( ) − 3(
𝑘
𝑘−1
𝑚−𝑘+1 𝑘
Indeed the difference has the same recursion and vanishes at 𝑚 = 4𝑘 − 1 for 𝑘 > 0. Use zero
for binomial coeﬀicients with negative lower index. In any 𝑚-point subset of [𝑛] there are at
least 𝑏(𝑚, 𝑘) passing sets, by transporting them in increasing order.
A general lower bound. Write 𝑌 = ∑𝑝∉𝐴 (1 − 𝑥𝐴 ) and 𝑒 = ∑𝑝∈𝑍 𝑥𝑍 . The distance is 𝑌 + 𝑒
and the deficit is 𝑞 = 𝑌 − 𝑒. Start with all 𝑟-sets omitting 𝑝 − 1 and delete every forced set. The
indicator passes the partition constraints since one part contains 𝑝 − 1. We have 𝑌 = (𝑛−2
𝑟−1 ),
and the number deleted is 𝑏(𝑛 − 2, 𝑟 − 1) = 𝑌/𝑟, by removing 𝑝 from each deleted set. Thus
𝑞 = 𝑌/𝑟 > 0 and the ratio is 2𝑟 − 1. In rank one the only set through 𝑝 is forced, so the ratio is
at most one.

Working paper / 15 December 2026

20


VERSION 1.0.0, EXTERNAL REVIEW PENDING

21

Four disjoint sets in ranks six and seven

Certificates for the sharp factors

The partition constraints have substantial symmetry. Keep 𝑝 separate and divide [𝑛 − 1] into
consecutive blocks of widths 𝑢 = (3, 4, … , 4). A profile lists the numbers of selected points
in these 𝑟 blocks. A set avoiding 𝑝 has profile 𝑎 of sum 𝑟. A set through 𝑝 has profile 𝑑 of
sum 𝑟 − 1. Its forced status depends only on 𝑑. Indeed it suﬀices to check prefixes of lengths
3, 7, … , 4𝑟 − 1 and the full set, since a failure at 𝑡 persists to the end of the range having the
same ⌊𝑡/4⌋.
Each profile 𝑎 has multiplicity 𝑚𝑎 = ∏𝑗 (𝑢𝑎𝑗𝑗 ). Write 𝑦𝑎 for the mean loss 1 − 𝑥𝐴 in the first
class and 𝑧𝑑 for the mean weight in the second. For 𝑎 + 𝑏 + 𝑐 + 𝑑 = 𝑢 componentwise,
𝑧𝑑 ≤ 𝑦 𝑎 + 𝑦 𝑏 + 𝑦 𝑐 .
To see this, split every block into four pieces of these sizes, permute each block uniformly and
independently, and place 𝑝 in the fourth part. Each part is uniform in its own class. Taking
expectations gives the inequality even if some profiles coincide.
For target 𝑄𝑒 ≤ 𝑃𝑌 the certificate assigns nonnegative integer multipliers to rows, scaled
by a common 𝐷. Summing the multipliers at each right-hand profile, with repetitions, must
give at most 𝐷𝑃𝑚𝑎 . Each nonforced left-hand profile must receive at least 𝐷𝑄𝑚𝑑 . These
conditions imply the target because all variables are nonnegative and forced profiles have
weight zero. This yields 𝐾 = (𝑄 + 𝑃)/(𝑄 − 𝑃).
𝑟

Profiles without 𝑝

With 𝑝

Rows

𝑃

𝑄

𝐾

2
3
4
5
6
7

3
10
34
117
411
1,464

2
6
20
69
241
854

1
9
37
151
558
1,994

1
75
3
4
5
6

2
112
4
5
6
7

3
187/37
7
9
11
13

The six files stability2.txt through stability7.txt list the multipliers and four profiles.
The header records 𝑟, 𝑃, 𝑄, 𝐷 and the row count. The check is reproduced by partition.py.
The Lean proof derives the averaging rule and checks the integer inequalities independently.
Why rank three differs. On 12 points assign scores 0, 1, 2 to the three consecutive blocks
and score 2 to 𝑝. Let 𝑠(𝐴) be the sum of the three scores. Give forced triples weight zero and
other triples weight min(6, 8 − 𝑠(𝐴))/6. Each partition has weight at most (32 − 14)/6 = 3.
The profile sums give 6𝑌 = 224 and 6𝑒 = 150, hence (𝑌 + 𝑒)/(𝑌 − 𝑒) = 187/37. This verifies
attainment. For the other ranks the preceding example suﬀices.

Working paper / 15 December 2026

21


VERSION 1.0.0, EXTERNAL REVIEW PENDING

22

Four disjoint sets in ranks six and seven

Stability for arbitrary rank

We finish the proof of Theorem 14 with an estimate that uses no certificate. All averages in this
section are finite. Relabel a fixed template by a uniform permutation 𝜎 of [𝑛]. Put 𝑁 = (𝑛𝑟)
and
4𝑞
𝑆(𝑃) = 3 − ∑ 𝑥𝐴 .
𝛿= ,
𝑁
𝐴∈𝑃
For every template partition 𝑃, 𝑆(𝜎𝑃) ≥ 0 and 𝔼𝑆(𝜎𝑃) = 𝛿. This follows by uniformity of
each part and (𝑛−1
𝑟 ) = 3𝑁/4.
Comparing two exchanges. Fix distinct 𝑖, 𝑗 and an (𝑟 − 1)-set 𝑅 avoiding both. Write 𝑅𝑖 =
𝑅 ∪ {𝑖} and
𝐷𝑅 (𝜎) = 𝑥𝜎(𝑅𝑖) − 𝑥𝜎(𝑅𝑗) ,
𝐻𝑅 (𝜎) = 1{𝑝∉{𝜎𝑖,𝜎𝑗}} |𝐷𝑅 (𝜎)|.
If 𝑇 is another such set disjoint from 𝑅, complete 𝑅𝑖, 𝑇𝑗 to a partition and exchange 𝑖, 𝑗. The
difference of the two slacks after relabelling is 𝐷𝑅 − 𝐷𝑇 up to sign. Thus 𝔼|𝐷𝑅 − 𝐷𝑇 | ≤ 2𝛿.
For arbitrary 𝑅, 𝑇, a third (𝑟 − 1)-set can be chosen disjoint from their union and avoiding 𝑖, 𝑗.
Comparing through it gives
𝔼|𝐷𝑅 − 𝐷𝑇 | ≤ 4𝛿.
Using the forced sets. For each 𝑟-set 𝑍 let 𝐼𝑍 (𝜎) indicate that 𝜎𝑍 is forced. Whenever 𝐴 is
disjoint from 𝑍, complete them to a partition. If 𝐼𝑍 = 1, the slack is exactly the sum of the
three losses off 𝜎𝑍. In particular
𝔼[𝐼𝑍 (1 − 𝑥𝜎𝐴 )] ≤ 𝛿.
Now take 𝑍 avoiding both 𝑖 and 𝑗. Choose 𝑇 disjoint from 𝑍 ∪ {𝑖, 𝑗}. Both 𝑇𝑖 and 𝑇𝑗 are disjoint
from 𝑍. Their losses bound |𝐷𝑇 |, so
𝔼[𝐼𝑍 𝐻𝑅 ] ≤ 𝔼|𝐷𝑅 − 𝐷𝑇 | + 𝔼[𝐼𝑍 |𝐷𝑇 |] ≤ 6𝛿.
When 𝐻𝑅 > 0, there are at least 𝑏(𝑛 − 3, 𝑟 − 1) choices of 𝑍 with 𝐼𝑍 = 1. Indeed the available
points include 𝑝 after relabelling. Select a passing (𝑟 − 1)-set from the other 𝑛 − 3 points and
adjoin 𝑝. Summing over the (𝑛−2
𝑟 ) choices of 𝑍 gives
𝔼𝐻𝑅 ≤ 6𝛿

(𝑛−2
𝑟 )
≤ 36𝑟𝛿.
𝑏(𝑛 − 3, 𝑟 − 1)

Here the ratio is (4𝑟 − 2)(3𝑟 − 1)/(2𝑟) by the ballot formula.

Working paper / 15 December 2026

22


VERSION 1.0.0, EXTERNAL REVIEW PENDING

23

Four disjoint sets in ranks six and seven

Conditioning on a forced part

The last estimate grows with 𝑟. We need an estimate independent of 𝑟 when the exchange
removes an element of 𝑍.
Take any template 𝑍 with 𝑖 ∈ 𝑍 and 𝑗 ∉ 𝑍. There are 𝑀 = (𝑛−2
𝑟−1 ) such templates. For
′
each other 𝑍 in this class choose a permutation 𝜌 fixing 𝑖, 𝑗 and carrying 𝑍 to 𝑍′ . Since 𝜎𝜌 is
uniform,
𝔼[𝐼𝑍 𝐻𝑅 ] = 𝔼[𝐼𝑍′ 𝐻𝜌𝑅 ] ≤ 4𝛿 + 𝔼[𝐼𝑍′ 𝐻𝑅 ].
The estimate uses the comparison of exchanges and the fact that their indicators in 𝐻 agree.
Average over 𝑍′ and enlarge the sum of the nonnegative terms to all 𝑟-sets. Exactly 𝑏(𝑛, 𝑟)
templates are forced under each permutation. Consequently
𝔼[𝐼𝑍 𝐻𝑅 ] ≤ 4𝛿 +

𝑏(𝑛, 𝑟)
𝔼𝐻𝑅 ≤ 68𝛿.
𝑀

Indeed 36𝑟 𝑏(𝑛, 𝑟) ≤ 64𝑀, using 𝑏(𝑛, 𝑟) = 𝑁/(3𝑟 + 1) and 𝑀/𝑁 = 3𝑟/(4(4𝑟 − 1)).
Removing the intersection.
We claim

Put 𝐿𝐴 (𝜎) = 1{𝑝∉𝜎𝐴} (1 − 𝑥𝜎𝐴 ). Fix 𝐴, 𝑍 and write 𝑑 = |𝐴 ∩ 𝑍|.
𝔼[𝐼𝑍 𝐿𝐴 ] ≤ (68𝑑 + 1)𝛿.

For 𝑑 = 0 this follows from completing the two sets to a partition. Otherwise choose 𝑖 ∈ 𝐴∩𝑍,
𝑗 ∉ 𝐴 ∪ 𝑍, and set 𝑅 = 𝐴 \ {𝑖}. On 𝐼𝑍 = 1 the image of 𝑍 contains 𝑝. If 𝑝 ∈ 𝜎𝐴 the left-hand
loss vanishes. Otherwise 𝜎𝑗 ≠ 𝑝 and 𝜎𝑖 ≠ 𝑝, so 𝐿𝐴 ≤ 𝐿𝑅𝑗 + 𝐻𝑅 . Thus replacing 𝐴 by 𝑅𝑗 costs
at most 68𝛿 in the stated average. The intersection decreases by one.
Summation. For fixed 𝐴, the average of 𝑑 over all 𝑍 is 𝑟2 /𝑛 = 𝑟/4. Sum the claim over 𝑍 and
use 𝔼𝐿𝐴 = 𝑌/𝑁 to obtain
𝑏(𝑛, 𝑟) 𝑌
≤ (17𝑟 + 1)𝛿,
𝑁 𝑁

𝑌 ≤ 4(3𝑟 + 1)(17𝑟 + 1)𝑞.

Finally 𝑌 + 𝑒 = 2𝑌 − 𝑞. This proves the asserted quadratic bound and completes Theorem 14.
In particular the optimizer is unique at 𝑛 = 4𝑟 in every positive rank under just the partition
and fourfold tests. The proof never assumes monotonicity of 𝑥.
□
Question. Is 2𝑟 − 1 the sharp constant for the partition program in every rank 𝑟 ≥ 4? In rank
three even the natural example omitting the penultimate point falls short of the optimum.

Working paper / 15 December 2026

23


VERSION 1.0.0, EXTERNAL REVIEW PENDING

24

Four disjoint sets in ranks six and seven

Seven-sets and the 29-point calculation

We prove the rank-seven part of Theorem 1. At 28 points the partition argument and its
equality statement in Section 10 apply. At 29 points the larger example is 𝒟, of size
29
26
( ) − ( ) = 1,560,780 − 657,800 = 902,980.
7
7
Ábel Czupor also announced the value 902,980 for 29 points in a note describing a different
computation. The page we consulted did not provide the certificate or verification code. Our
proof is independent of that computation.
For the upper bound we prove a slightly stronger statement. A shifted family that contains
even one set avoiding the first three points falls strictly below this value. This strict inequality
will also determine every family attaining the maximum.
Lemma 15. Every shifted family of seven-sets on 29 points with 𝜈 ≤ 3 and an exterior member has
at most 902,979 members.
Proof. Use the block system of Section 6, now with eleven pairs. It gives 133,167 profiles. Split
on the exterior set
𝑃 = {5, 6, 13, 14, 19, 20, 25}.
It consists of three whole pairs and a singleton. Its profile, number 24,661, has weight one.
Apply the zero and row rules of Section 9 with just 𝑃 prescribed and with 𝐷 = 108 . Both
certificates leave 𝑐𝑝 ≥ 𝑤𝑝 for each free profile.
Branch

Individual zeros

Rows

Bit assignments over rows

𝑃∈ℱ
𝑃∉ℱ

354,541
191,972

168,704
220,039

345,505,792
450,639,872

For 𝑃 ∈ ℱ , deduct 205,101,000,000 from the initial coeﬀicient at 𝑃. The resulting inequality
gives 𝑞 ≥ 2051.01, hence 𝑞 ≥ 2052. In particular |ℱ | ≤ 900,928.
For 𝑃 ∉ ℱ , make no deduction. The coeﬀicient test gives 𝐷𝑞 ≥ ∑𝑝 𝑤𝑝 𝑍𝑝 . The first exterior
member 𝐸0 = {3, … , 9} belongs to ℱ by shifting. Its individual contribution to the right-hand
side is one, even if some other sets of its profile are absent. Thus 𝑞 > 0 and integrality gives
the claim.
By Lemma 7 every family with 𝜏 > 3 satisfies this strict bound. A family with a threepoint cover is contained in the corresponding 𝒟𝐶 . This proves the maximum and equality
cases at 29 without making a shiftedness assumption on the initial family.

Working paper / 15 December 2026

24


VERSION 1.0.0, EXTERNAL REVIEW PENDING

25

Four disjoint sets in ranks six and seven

Passing to every ground-set size in rank seven

Suppose 𝑛 ≥ 29 and ℱ is a shifted family of seven-sets on 𝑛 + 1 points with 𝜈(ℱ ) ≤ 3. Its
deletion and link at the last point have matching number at most three. With the notation of
Section 5,
𝑞(ℱ ) = 𝑞(ℱ0 ) + 𝑞(ℱ1 ),
𝑒(ℱ ) = 𝑒(ℱ0 ) + 𝑒(ℱ1 ),
where 𝑒 counts the members avoiding the first three points. Here and below, each deficit uses
the corresponding rank and ground-set size.
The link has rank six and hence nonnegative deficit by the rank-six case of Theorem 1.
Any exterior member of ℱ forces 𝐸0 in the deletion. Lemma 15 therefore propagates 𝑞 ≥ 1
for every shifted family with an exterior, by induction. Lemma 7 gives the same inequality
for every family with 𝜏 > 3. This completes the proof of Theorem 1. The counting argument
for the ordinary cases of Corollary 11 now gives 1, 28 and (𝑛3) maximizers in rank seven for
𝑛 < 28, 𝑛 = 28 and 𝑛 ≥ 29, respectively.
Theorem 16. For 𝑛 ≥ 31, among seven-uniform families with 𝜈 ≤ 3 and 𝜏 > 3 the maximum is
𝑛
𝑛−3
𝑛 − 10
)−(
) + 1.
𝑅(𝑛, 7) = ( ) − (
7
7
6
Only the families ℋ attain it, up to relabelling.
The complete examples on 27 points also settle 𝑛 = 28 by the ordinary classification. The
two cases not decided here are the restricted maxima for 𝑛 = 29, 30. At 29 points 𝒦 has size
888,030. At 30 points ℋ gives the lower bound 1,109,011.
Strategy. In a shifted family write ℎ for the number of missing interior sets, so 𝑞 = ℎ − 𝑒.
If 𝑒 = 1, Lemma 8 gives 𝑞 ≥ 𝐺(𝑛, 7) − 1. Equality forces the standard model by Lemma 9.
For 𝑒 ≥ 2 we will show 𝑞 ≥ 𝐺(𝑛, 7), including at the first ground-set size in the theorem.
To obtain enough deficit in the first three steps after 29, we charge holes in the link against
several exterior members of the deletion. At 31 we use an additional rank-six estimate.
Blocking. Fix the three centres 𝑐1 , 𝑐2 , 𝑐3 . A set 𝐸 outside them blocks a family if the family
contains no three pairwise disjoint members all avoiding 𝐸. Each exterior member of ℱ blocks
ℱ . Every exterior member of ℱ0 also blocks the link. Indeed three disjoint members of the
link avoiding 𝐸 could be completed by three distinct unused points, allowing the last point
itself, and shifting the other two additions. Together with 𝐸 this would give a forbidden
matching.

Working paper / 15 December 2026

25


VERSION 1.0.0, EXTERNAL REVIEW PENDING

26

Four disjoint sets in ranks six and seven

Several blocking sets

Benson [13] obtained the same minimum for two centres and prescribed exterior members
of a common size. The following three-centre version also allows a blocking set to have a
different size from a member of the family.
Let 𝐾 be a set disjoint from the three centres. Suppose an 𝑠-uniform family ℬ on 𝑛 points,
𝑠 ≥ 2, is blocked by 𝐾 \ {𝑥} for each of 𝑎 ≥ 1 distinct points 𝑥 of 𝐾. Write
𝑡 = 𝑛 − 3 − |𝐾|,

𝑘 = 𝑠 − 2,

𝑡
),
𝐴=(
𝑘+1

𝑡
𝐵′ = ( ).
𝑘

Assume 𝑡 ≥ 3(𝑘 + 1). Write 𝑋 for the number of missing sets of the form {𝑐𝑖 } ∪ 𝑍, where 𝑍 is a
(𝑘 + 1)-set outside the centres and 𝐾. For each of the 𝑎 points 𝑥 write 𝑈𝑥 for the corresponding
number with 𝑍 replaced by a 𝑘-set and 𝑥 adjoined. These lists are disjoint.
Lemma 17. The number of holes of ℬ is at least
min{2𝐴, 𝐴 + 𝑎𝐵′ }.
Proof. Draw three disjoint (𝑘 + 1)-sets 𝑍𝑖 from the 𝑡 free points by a common random permutation. In each, distinguish a 𝑘-subset 𝑌𝑖 using the same permutation. Call {𝑐𝑖 } ∪ 𝑍𝑖 the bare
choice at centre 𝑖. At least one bare choice is missing. If exactly one is missing, say at 𝑖, the
choice {𝑐𝑖 , 𝑥}∪𝑌𝑖 must be missing too, for each specified 𝑥. Otherwise three disjoint members
avoid 𝐾 \ {𝑥}. By uniformity of each marginal,
𝑋/𝐴 ≥ 1,

𝑋/𝐴 + 𝑈𝑥 /𝐵′ ≥ 2.

If 𝑋 ≥ 2𝐴 we are done. Otherwise sum the second inequalities and minimize the resulting
aﬀine lower bound on 𝑋 + ∑𝑥 𝑈𝑥 over 𝐴 ≤ 𝑋 ≤ 2𝐴. The minimum occurs at one of the
endpoints.
Since 𝐴 ≥ 2𝐵′ , two witnesses give the lower bound 𝐴 + 2𝐵′ . In particular, if ℱ is shifted
of rank 𝑟 ≥ 2 with 𝜈(ℱ ) ≤ 3 and at least two exteriors, it contains 𝐸0 , 𝐸1 from Section 9. Their
union has 𝑟 + 1 points. Taking 𝐾 = 𝐸0 ∪ 𝐸1 gives, for 𝑛 ≥ 4𝑟 + 1,
𝑛−𝑟−3
𝑛−𝑟−4
)+(
).
ℎ ≥ 𝐷𝑟 (𝑛) ∶= (
𝑟−1
𝑟−2
Indeed 𝑡 = 𝑛 − 𝑟 − 4 and Pascal’s identity gives the formula. Thus 𝑞 ≥ 𝐷𝑟 (𝑛) − 𝑒. The same
witnesses in a deletion will be used to charge holes in its link.

Working paper / 15 December 2026

26


VERSION 1.0.0, EXTERNAL REVIEW PENDING

27

Four disjoint sets in ranks six and seven

An induction for two or more exteriors

Write M(𝑛, 𝑟, 𝑑) for the assertion that every shifted 𝑟-graph with 𝜈 ≤ 3 and 𝑒 ≥ 2 satisfies
𝑞 ≥ 𝐷𝑟 (𝑛) − 𝑑. An upper bound on 𝑑 often propagates unchanged.
Lemma 18. Let 𝑟 ≥ 4, 𝑛 ≥ 4𝑟. Suppose M(𝑛, 𝑟, 𝑑) holds and every shifted family of rank 𝑟 − 1 on 𝑛
points with 𝜈 ≤ 3 and an exterior has deficit at least 𝐺(𝑛, 𝑟 − 1) − 1. Then M(𝑛 + 1, 𝑟, 𝑑) holds.
Proof. The deletion retains 𝐸0 , 𝐸1 . Put 𝑡 = 𝑛 − 𝑟 − 4. The required increment is
𝑡
𝑡
) + 2(
).
𝐷𝑟 (𝑛 + 1) − 𝐷𝑟 (𝑛) = (
𝑟−2
𝑟−3
If the link has no exterior, Lemma 17 for the link with 𝐾 = 𝐸0 ∪ 𝐸1 gives this increment, since
𝑡+2
) − 1, which exceeds or equals the required
𝑡 ≥ 3(𝑟 − 2). Otherwise the hypothesis gives (𝑟−2
increment by Pascal’s identity.
Improving the estimate for rank six. In ranks five and six the bounds already proved at 23
and 26 points imply M(23, 5, 365) and M(26, 6, 1821), respectively. Lemma 18 propagates the
former. For 𝑟 = 6, consider the passage from 𝑛 to 𝑛 + 1 for 𝑛 = 26, 27, 28.
If 𝑒 ≤ 𝑛 + 1, use 𝑞 ≥ 𝐷6 (𝑛 + 1) − 𝑒 directly. Otherwise a link with two or more exteriors
contributes at least 𝐷5 (𝑛) − 365. If the link has at most one exterior, the deletion has more
than 𝑛. Some exterior in it must omit one of 3, … , 7, since there are at most 𝑛 choices of a sixth
point. By shifting, the deletion contains each of {3, … , 9} \ {𝑥} for 𝑥 = 7, 8, 9. Lemma 17 with
these three witnesses gives a link deficit of at least min(2𝐴, 𝐴 + 3𝐵′ ) − 1, with 𝑡 = 𝑛 − 10 and
𝑘 = 3.
𝑛

𝐷6 (𝑛 + 1) − 𝐷6 (𝑛)

Link, 𝑒1 ≥ 2

Link, 𝑒1 ≤ 1

Old 𝑑

New 𝑑

26
27
28

2,940
3,740
4,692

3,375
4,327
5,449

3,499
4,419
5,507

1,821
1,386
799

1,386
799
42

Each new 𝑑 covers the sparse case as well. Hence M(𝑛, 6, 42) holds for every 𝑛 ≥ 29, using
Lemma 18 again.

Working paper / 15 December 2026

27


VERSION 1.0.0, EXTERNAL REVIEW PENDING

28

Four disjoint sets in ranks six and seven

Four marks and six witnesses

We need more information about a six-uniform link with very few exterior members. Let 𝐾
be a nine-set avoiding the centres, 𝑆 ⊂ 𝐾 with |𝑆| = 4, and 𝑡 = 𝑛 − 12. The points of 𝑆 will be
called marks.
Lemma 19. Suppose 𝑡 ≥ 15 and the six-uniform family ℬ on 𝑛 points is blocked by each of the six
sets 𝐾 \ 𝑅 for 𝑅 ∈ (𝑆2). Put 𝐴 = (5𝑡 ), 𝐵′ = (4𝑡 ), 𝐶′ = (3𝑡 ). Then the number of holes is at least
𝐿(𝑡) = min{3𝐴, 2𝐴 + 3𝐵′ , 𝐴 + 4𝐵′ + 6𝐶′ }.
Proof. Choose disjoint five-sets 𝑍1 , 𝑍2 , 𝑍3 from the 𝑡 free points, and within each 𝑍𝑖 choose
𝑍𝑖,𝑗 of size 5 − 𝑗 for 𝑗 = 0, 1, 2. Make these choices by applying one uniform permutation of
the free points to a fixed template. At centre 𝑖 and for 𝑃 ⊂ 𝑆 of size at most two, the choice is
{𝑐𝑖 } ∪ 𝑃 ∪ 𝑍𝑖,|𝑃| .
Whenever the three choices use disjoint sets of marks with at most two marks in total, one
choice is missing. Indeed the marks used lie in some 𝑅 ∈ (𝑆2), so otherwise three disjoint
members would avoid 𝐾 \ 𝑅.
For a fixed template placement let 𝑢𝑗 be the number of missing choices using 𝑗 marks,
summed over the three centres and the (4𝑗) choices of marks. We have 𝑢0 ≥ 1.
• If 𝑢0 = 1, the unique missing bare choice cannot be replaced by any marked choice. Thus
𝑢1 ≥ 4 and 𝑢2 ≥ 6.
• If 𝑢0 = 2, consider one centre with a missing bare choice. Either all four singleton marks
there are missing, or a singleton 𝑥 works. In the latter case each of the other three singleton
marks must fail at the second missing centre, since the third centre can be used bare. Thus
𝑢1 ≥ 3.
• If 𝑢0 = 3, the bare choices already contribute 3𝐴 to the sum below.
Consequently 𝐴𝑢0 + 𝐵′ 𝑢1 + 𝐶′ 𝑢2 ≥ 𝐿(𝑡). Take expectations. For each centre and fixed 𝑃, the
free part is uniform on the appropriate layer. Multiplying by the layer size counts all holes of
that type. Distinct types are disjoint, since both the centre and the intersection with 𝐾 can be
read from the set. This proves the bound.
Corollary 20. For every 𝑡 ≥ 15, the minimum number of holes under the six blocking conditions of
Lemma 19 is exactly
𝐿(𝑡) = min{3𝐴, 𝐴 + 4𝐵′ + 6𝐶′ }.
It is attained by a subfamily of the three stars.
Proof. If 𝑡 ≤ 19 then 𝐴 ≤ 3𝐵′ , so the middle term in the lemma is at least 3𝐴. For 𝑡 ≥ 20 we
have 𝐴 ≥ 3𝐵′ and 𝐵′ ≥ 3𝐶′ , so the middle term is at least 𝐴 + 4𝐵′ + 6𝐶′ .
Start with 𝒟. First try removing all the bare choices at all three centres. This costs 3𝐴.
Three disjoint remaining members each use exactly one centre. If all avoid 𝐾 \ 𝑅, each must
use a different mark in 𝑅, impossible since |𝑅| = 2.
Alternatively, at just one centre remove the choices with zero, one or two marks and all
other points free. The cost is 𝐴 + 4𝐵′ + 6𝐶′ . Every disjoint triple avoiding 𝐾 \ 𝑅 would need
one of the removed choices at this centre.

Working paper / 15 December 2026

28


VERSION 1.0.0, EXTERNAL REVIEW PENDING

29

Four disjoint sets in ranks six and seven

The restricted maximum from 32 points

We prove Theorem 16 for 𝑛 ≥ 32. Consider a shifted family of seven-sets on 𝑛 + 1 points with
𝑒 ≥ 2 and 𝜈 ≤ 3, for 𝑛 = 29, 30, 31. Let 𝑒𝑖 be the exterior counts in the deletion and link. If
𝑒 ≤ 7𝑛 + 1, Section 26 gives 𝑞 ≥ 𝐷7 (𝑛 + 1) − 7𝑛 − 1.
Otherwise, if 𝑒1 ≥ 2, the link contributes at least 𝐷6 (𝑛) − 42. If 𝑒1 ≤ 1, we have 𝑒0 > 7𝑛.
Some exterior in the deletion then uses at most five points of {3, … , 9}. Indeed a member
using six or more can be specified by one of seven choices of a six-subset and one additional
point. Put
𝐾 = {3, … , 11},
𝑆 = {8, 9, 10, 11}.
The chosen exterior dominates {3, 4, 5, 6, 7, 10, 11} coordinatewise, hence dominates every 𝐾 \
𝑅 for 𝑅 ∈ (𝑆2). Shifting puts these six witnesses in the deletion. Lemma 19 gives a link deficit
of at least 𝐿(𝑛 − 12) − 1.
𝑛

Sparse bound

𝐷6 (𝑛) − 42

𝐿(𝑛 − 12) − 1

Added

Total at 𝑛 + 1

29
30
31

50,184
69,557
94,744

19,338
25,152
32,277

18,563
25,703
32,945

18,563
25,152
32,277

18,564
43,716
75,993

The last column starts with 𝑞 ≥ 1 at 29 by Lemma 15 and adds the smaller of the two link
bounds. The deletion still has 𝑒0 ≥ 2, so induction applies. The sparse bound already exceeds
the required total in each row.
Since 𝐷7 (32) = 94,962, we have M(32, 7, 18 969). By Lemma 18 this persists for all 𝑛 ≥ 32.
21
Now (𝑛−11
5 ) ≥ ( 5 ) = 20,349, so two or more exteriors force 𝑞 ≥ 𝐺(𝑛, 7). With exactly one
exterior, equality at 𝑞 = 𝐺(𝑛, 7) − 1 forces the shifted Hilton–Milner example by Lemma 9.
Lemma 7 and reversal as in Section 14 give the result for arbitrary families. The count is
(𝑛2)(𝑛 − 2)(𝑛−3
7 ) as in Section 17.
Two counting intervals. For 𝑛 = 30, 31 the last column for the step ending at 𝑛 gives 𝑞 ≥
18,564 and 𝑞 ≥ 43,716, respectively, for two or more exteriors. With just one exterior, 𝐺(𝑛, 7)−1
is larger in both cases. Lemma 7 gives these bounds for all families with 𝜏 > 3. Above the
resulting upper bounds every family therefore has a unique covering triple, by the separation
argument of Section 18. Hence
1,147,770
) (𝑚 ≥ 1,129,207),
𝑁(30, 7, 𝑚) = 4060(
𝑚
1,445,535
) (𝑚 ≥ 1,401,820).
𝑁(31, 7, 𝑚) = 4495(
𝑚
Section 32 extends both intervals and reaches the exact restricted maximum for 𝑛 = 31.
At 32 points the ordinary and restricted maxima are 1,805,076 and 1,730,464, respectively.
Exactly 23,224,406,400 labelled families attain the restricted one.

Working paper / 15 December 2026

29


VERSION 1.0.0, EXTERNAL REVIEW PENDING

30

Four disjoint sets in ranks six and seven

An auxiliary bound on six-sets

To reach 31 points, we use information that the unconditional rank-six bound does not capture.
In the rest of the proof of Theorem 16, put
𝑈 = {3, 4, 5, 6, 11, 12},

𝑉 = 𝑈 ∪ {13}.

Lemma 21. A shifted family ℬ of six-sets on 29 points with 𝜈(ℬ) ≤ 3 and 𝑈 ∈ ℬ has at most
220,650 members. Equivalently, its deficit is at least 24,140.
Proof. Use the block system of Section 6, with three singletons followed by thirteen pairs.
There are 33,137 profiles representing (29
6 ) = 475,020 individual sets. Separate the two cases
according to membership of
𝑌 = {3, 4, 9, 10, 15, 16}.
Both 𝑈 and 𝑌 consist of three whole pairs. In the order of the certificate files, their profile
indices are 12,705 and 12,103, respectively. For the first case, prescribe only 𝑌 as present.
In the second, prescribe 𝑈 as present and 𝑌 as absent. Here are the two certificates, using
𝐷 = 109 and the tests of Section 9.
Branch

Individual zeros

Rows

Bit assignments over rows

𝑌∈ℬ
𝑌∉ℬ

124,337
199,296

48,923
36,454

400,777,216
298,631,168

In each case deduct 24,139,010,000,000 from the initial coeﬀicient at the prescribed present
profile. The coeﬀicient test leaves 𝑐𝑝 ≥ 𝑤𝑝 for every free profile, so 𝐷𝑞 ≥ 24,139,010,000,000.
26
Thus 𝑞 ≥ 24,140 by integrality. The reference family has size (29
6 ) − ( 6 ) = 244,790.

When is the hypothesis forced? For a shifted family of rank 𝑠 ∈ {6, 7} on 𝑛 ≥ 𝑠 + 7 points,
suppose
8 𝑛−8
).
𝑒 > ( )(
5 𝑠−5
Some exterior then contains at most four points from {3, … , 10}. Otherwise mark five points
in this interval and choose the other 𝑠 − 5 outside the marked points and the three centres.
This counts every exterior at least once. Such an exterior dominates 𝑈 in rank six, or 𝑉 in rank
seven, in coordinatewise order. Hence the corresponding set is present. For smaller exterior
counts we use the next lemma.

Working paper / 15 December 2026

30


VERSION 1.0.0, EXTERNAL REVIEW PENDING

31

Four disjoint sets in ranks six and seven

Seven marks and thirty-five witnesses

Let 𝐾 be an eleven-set avoiding the three centres and let 𝑆 ⊂ 𝐾 have size seven. A six-uniform
family ℬ on 𝑛 = 29 or 30 points has 𝑡 = 𝑛 − 14 free points outside the centres and 𝐾.
Lemma 22. If ℬ is blocked by 𝐾 \ 𝑅 for every 𝑅 ∈ (𝑆4), it has at least 26,313 holes for 𝑡 = 15 and at
least 33,628 for 𝑡 = 16.
Proof. As in Lemma 19, choose three disjoint five-sets of free points and subsets 𝑍𝑖,𝑗 of sizes
5−𝑗, now for 0 ≤ 𝑗 ≤ 4. Use a common uniform permutation of the free points. Independently,
assign the marks by a uniform bijection to the positions 0, … , 6. Give the three centres the
respective lists of positions
(0, 3, 4, 6),

(1, 4, 5, 6),

(2, 5, 3, 6).

Write 𝑃𝑖,𝑗 for the marks in the first 𝑗 places of list 𝑖. Two prefixes in different lists of combined
length at most four are disjoint. Indeed, the first occurrences of a shared position have onebased indices with sum at least five.
Let 𝑎𝑖 be the least 𝑗 for which {𝑐𝑖 } ∪ 𝑃𝑖,𝑗 ∪ 𝑍𝑖,𝑗 is a member, or five if there is none. We have
∑𝑖 𝑎𝑖 ≥ 5. Otherwise the three first present choices are disjoint and their marks lie in some
four-set 𝑅 ⊂ 𝑆. This contradicts the blocking condition for 𝐾 \ 𝑅.
For 0 ≤ 𝑎 ≤ 5 put
𝑎−1
7
𝑡
).
𝐻𝑡 (𝑎) = ∑ ( )(
𝑗 5−𝑗
𝑗=0
𝑡
) sets. Those classes are disjoint for
For each 𝑖, 𝑗, the choice is uniform among exactly (7𝑗)(5−𝑗
different 𝑖 or 𝑗. Since every choice with 𝑗 < 𝑎𝑖 is missing, the expected sum ∑𝑖 𝐻𝑡 (𝑎𝑖 ) is at most
the number of holes. The partial sums are

𝑡

0

1

2

3

4

5

15
16

0
0

3,003
4,368

12,558
17,108

22,113
28,868

25,788
33,068

26,313
33,628

To minimize this nondecreasing sum it suﬀices to check triples of total five. In decreasing order they are (5, 0, 0), (4, 1, 0), (3, 2, 0), (3, 1, 1) and (2, 2, 1). In both rows the minimum occurs
at (5, 0, 0).
For a seven-uniform deletion containing 𝑉, take 𝐾 = {3, … , 13} and 𝑆 = {7, … , 13}. Every
𝐾 \ 𝑅 in the lemma is dominated by 𝑉. Thus each belongs to the deletion and blocks the link.

Working paper / 15 December 2026

31


VERSION 1.0.0, EXTERNAL REVIEW PENDING

32

Four disjoint sets in ranks six and seven

Closing the restricted case on 31 points

Let ℱ be shifted on 31 points with rank seven, 𝜈(ℱ ) ≤ 3 and 𝑒 ≥ 2. We prove
21
𝑞(ℱ ) ≥ 𝐺(31, 7) = ( ) = 54,264.
6
If 𝑒 ≤ 15,504, the two-witness bound of Section 26 gives ℎ ≥ 𝐷7 (31) = 69,768, as required.
Otherwise 𝑒 > 56(23
2 ) = 14,168, so 𝑉 ∈ ℱ by Section 30. Split at point 30 into the deletion 𝒜
and the link ℬ. All sections below are shifted and have matching number at most three, by
the same link argument as in Section 25.
The deletion contributes at least 24,140. Split 𝒜 at point 29. Its deletion has nonnegative
deficit by Theorem 1. If its six-uniform link has more than 56 ⋅ 21 = 1176 exteriors, it contains
𝑈 and Lemma 21 applies. Otherwise 𝑉 is still present in the deletion and Lemma 22 gives
the link deficit at least 26,313 − 1176 > 24,140.
The link contributes at least 30,124. If ℬ has at most 56 ⋅ 22 = 1232 exteriors, Lemma 22
applies with 𝑡 = 16 and gives 𝑞(ℬ) ≥ 33,628 − 1232 = 32,396. Otherwise ℬ contains 𝑈. Split
it at point 29. Its deletion contains 𝑈 and has deficit at least 24,140 by Lemma 21. Its link has
rank five. With an exterior the rank-five bound gives deficit at least (21
4 ) − 1 = 5984. Without
one, use 𝐾 = {3, … , 9}. The three sets 𝐾 \ {𝑥} for 𝑥 = 7, 8, 9 are dominated by 𝑈 and block this
link. Lemma 17 then gives at least
19
19
19
min {2( ), ( ) + 3( )} = 6783
4
4
3
holes and the same deficit. This proves 𝑞(ℬ) ≥ 24,140 + 5984.
Conclusion. The deficits add to at least 24,140+30,124 = 54,264. The one-exterior argument
and the reversal in Section 29 now finish Theorem 16 at 31. Here the maximum without a
three-point cover is 1,391,272. Its labelled multiplicity is
31
28
( ) ⋅ 29( ) = 15,966,779,400.
2
7
Consequently Theorem 12 applies from this size on 31 points, including the first size itself.
A longer interval on 30 points. The deletion argument also improves the first interval of
Section 29. For a shifted family on 30 points with 𝑒 ≥ 2, if 𝑒 ≤ 56(22
2 ) = 12,936 then 𝑞 ≥
50,388 − 12,936. Otherwise 𝑉 is present and the six-uniform link costs at least 24,140 as above.
The deletion still contains 𝑉, so its deficit is at least one by Lemma 15. Thus 𝑞 ≥ 24,141 in
either case. One exterior costs at least 38,759. By transfer the restricted maximum is at most
1,123,629, so
1,147,770
)
(𝑚 ≥ 1,123,630).
𝑁(30, 7, 𝑚) = 4060(
𝑚

Working paper / 15 December 2026

32


VERSION 1.0.0, EXTERNAL REVIEW PENDING

33

Four disjoint sets in ranks six and seven

Prior results for rank five

Jung’s Theorems 1 and 2 [9] already give both rank-five values. We use our own certificates.
This section documents a separate implication for the ordinary case. On 11 December 2026
two GitHub contributions by jaredsaintaubin provided a rank-four input and lifting argument [7], and a numerical inequality on twenty points [8]. We record below how the latter
inequality, Kruskal–Katona and the small-rank bounds imply the critical rank-five maximum.
Our Lean proof of that maximum uses the direct certificate of Section 7.
Take a shifted family of five-sets on 21 points with 𝜈 ≤ 3. Let 𝑥 < 𝑦 be the last two
points and let 𝑀 be the number of missing five-sets in the remaining 19 points. Let 𝑏, 𝑐, 𝑑
count members meeting {𝑥, 𝑦} in {𝑥}, {𝑦}, {𝑥, 𝑦} respectively. Shifting gives 𝑏 ≥ 𝑐. Applying
the certificate from [8] to the deletion of 𝑦 gives
546𝑏 ≤ 257𝑀.
16
19
Indeed the uncancelled coeﬀicients are (16
5 ) and ( 4 ) − ( 4 ). The independent arithmetic
replay in the supplement checks all 11,442 rows.

Delete 𝑥, 𝑦 from the 𝑑 members using both. The resulting triples contain no matching of
four, since eight distinct points could be added back by shifting. Thus 𝑑 ≤ 𝐵(19, 3) = 409.
Every four-set containing such a triple can accompany 𝑥. Complement within the 19-point
core and apply Kruskal–Katona [11]. If
𝑎
𝑎
𝑎
𝑑 = ( 16 ) + ( 15 ) + ⋯ + ( 𝑗 ),
16
15
𝑗

𝑎16 > 𝑎15 > ⋯ > 𝑎𝑗 ≥ 𝑗,

16

𝑎𝑡
), with 𝐿(0) = 0. This gives
then 𝑏 ≥ 𝐿(𝑑) = ∑𝑡=𝑗 (𝑡−1

|ℱ | ≤ 11628 − ⌈546𝑏/257⌉ + 2𝑏 + 𝑑 ≤ 11628 − ⌈546𝐿(𝑑)/257⌉ + 2𝐿(𝑑) + 𝑑.
The second inequality holds because the first expression is nonincreasing in 𝑏. The maximum
over 0 ≤ 𝑑 ≤ 409 is 11,781, attained at 𝑑 = 409 and 𝐿(𝑑) = 2056. This is a 410-step integer
check using greedy binomial expansion. The link induction gives the larger values of 𝑛.
Scope of the attribution check. A result for rank six with three forbidden members, and one
for rank four with arbitrary matching number, answer different specializations. We checked
the Open Math Agents tree at 295d2d7708fb and the relevant proposed changes. A missing
entry in a tracker is insuﬀicient evidence of novelty.

Working paper / 15 December 2026

33


VERSION 1.0.0, EXTERNAL REVIEW PENDING

34

Four disjoint sets in ranks six and seven

Reproducing the computation

Each compressed file is ASCII text in gzip format. The header records the rank, the forbidden
matching size, the number of points, 𝐷, 𝑑, and a string of block sizes. The remaining lines
contain a positive integer ℎ, a type and the profile indices, left side first. A checker enumerates
every profile from the header and reconstructs its sign, weight and forced-zero status.
Type

Entries

Multiplicities for the deadline test

0
1, 2, 3
4, 5
6

𝑢, 𝑣
𝑢, 𝑣
𝑢, 𝑣, 𝑤
𝑢, 𝑣, 𝑤, 𝑎

Order, same sign
(1, 3), (2, 2), (3, 1), respectively
(2, 1, 1), (1, 2, 1), respectively
(1, 1, 1, 1)

The two calculation paths are the block test in criterio.py and the expanded test in
elementos.cpp. From cuatro, use Python 3.11 or later and a C++17 compiler with 128-bit
integer support. The root script check.py handles the macOS SDK include path automatically.
set -e
c++ -O3 -std=c++17 elementos.cpp -o elementos
for r in 3 4 5 6; do
f="k4r${r}m.txt.gz"
python3 criterio.py "$r" "$f"
gzip -dc "$f" | ./elementos "$r"
python3 controles.py "$r" ./elementos "$f"
done

The last command checks rejection of six deliberately corrupted copies. The filenames
for the smaller certificates used in the initial formalization are k4r3b.txt.gz, k4r4b.txt.gz,
k4r5b.txt.gz and k4r6.txt.gz. These have 216, 1,394, 8,759 and 49,321 rows respectively,
with 𝑑 = 2,000. They give the same maximum and a weaker factor of 50,000 in (2).
Search and verification. A linear program separating violated rows generated candidates.
Rounded weights on the longer rows were fixed, and an integer flow on the two-entry rows
repaired the remaining coeﬀicient deficits. The choice of search solver, its stopping rule, the
accuracy of its numerical optimum and the completeness of its separation oracle play no role
in the proof. Only the displayed row rules and the final integer coeﬀicient comparisons are
needed.

Working paper / 15 December 2026

34


VERSION 1.0.0, EXTERNAL REVIEW PENDING

35

Four disjoint sets in ranks six and seven

Reproducing the conditional calculations

The files k4r𝑟s-branch.txt.gz have an extended header. After the same first six fields come
𝑈, the distinguished profile 𝐼, the length of 𝑃, its indices, the length of 𝑁 and its indices.
Entries of the two lists are indexed from zero. For row types 7 + 4𝑗 + 𝑡, append entry 𝑗 of 𝑃
before testing deadlines. For 𝑡 = 0, 1, 2, 3 use multiplicities
(1, 1, 2),

(2, 1, 1),

(1, 2, 1),

(1, 1, 1, 1)

respectively. The appended entry does not participate in the coeﬀicient update. Other types
use the preceding table. All profile numbers and every required rank, ground-set size, threshold and literal branch membership are checked in both implementations.
set -e
python3 ramas.py
python3 segundo.py
c++ -O3 -std=c++17 segundo.cpp -o segundo
for f in k4r?s-*.txt.gz; do
key=${f#*-}
gzip -dc "$f" | ./segundo "${key%.txt.gz}"
done
python3 alterar.py ./segundo
Part

Files

Rows

Expanded instances

Rank six and auxiliary checks at 26
Smaller ranks and the pair check at 16
Near-complete family thresholds

11
24
8

538,756
106,268
330,847

287,158,784
19,636,335
155,072,960

Total

43

975,871

461,868,079

For each of the 43 files we tested seven deliberate corruptions. Both implementations rejected
all 301 altered files. These controls are checks on the software. The proof obligations are the
row tests, coverage of the branches, and final coeﬀicient bounds.
Lean uses 35 of these tables, with 673,377 input rows. In eight branches the stronger
thresholds together with the support argument of Section 15 imply the earlier bounds. Both
arithmetic checkers replay the eight weaker tables as well. No optimizer is required.

Working paper / 15 December 2026

35


VERSION 1.0.0, EXTERNAL REVIEW PENDING

36

Four disjoint sets in ranks six and seven

Reproducing the calculation for seven-sets

The directory seven contains the two certificates for Lemma 15. In order, the block sizes are
three ones, eleven twos and four ones. Thus all 211 = 2048 simultaneous swaps are used. The
first pair is {3, 4} and the last is {23, 24}. The first singleton after the pairs is 25. The two files
have the same ordering of profiles.
set -eu
d=$(mktemp -d)
a=certificados/presente2052.txt.gz
b=certificados/ausente_final.txt.gz
python3 -B verify29.py yes "$a"
python3 -B verify29.py no "$b"
c++ -O3 -std=c++17 check29.cpp -o "$d/check"
gzip -dc "$a" | "$d/check" yes
gzip -dc "$b" | "$d/check" no

The Python checker tests inequalities by profile. The C++ checker enumerates the
1,560,780 individual sets and checks the coupled instances. In the table of Section 24, the zero
column counts individual coordinates that the C++ test can discard. A profile containing
both fixed and free coordinates can still need a positive residual coeﬀicient. The two files
contain 388,743 weighted rows and expand to 796,145,664 instances in all.
Conversion to formal proofs. The Lean proofs keep a ledger of upper bounds on family
size. They use the order relation to move coeﬀicients to the prescribed coordinate before
accounting for its value. This adds 1,533 rows in the present branch and 4,720 in the absent
branch. With these rows the totals are 170,237 and 224,759. The final numerators before
division by 108 are
90,092,898,999,999 and 90,298,000,000,000.
The first rounds down to 900,928. In the second, the module MargenTestigo removes one
unit of the numerator for an individual exterior member. This works even if the remaining
orientations of its profile are absent. It gives the strict inequality needed for the equality
statement.
Full replication. From seven, the command python3 -B reproduce.py checks 24 damaged inputs in both programs and regenerates 611 Lean sources. The pivot is a device for
producing short enough certificates. The only property required of the two branches together
is that they cover every shifted family with an exterior. There is no assumption that the pivot
is typical of exterior members.

Working paper / 15 December 2026

36


VERSION 1.0.0, EXTERNAL REVIEW PENDING

37

Four disjoint sets in ranks six and seven

Formal verification and provenance

Results through rank six. In formal, the module Completo is the root of a project with
706 Lean modules. The proofs cover Theorem 1 through rank six, Theorems 2, 4, 13 and 14,
Proposition 3 and Corollaries 10 and 11. The theorem six_pair gives both values on 25
points. The theorem six_classification spells out the restricted equality cases in rank six.
The namespace StatementCheck restates both maxima in terms of indexed choices of four
groups.
Statement. Enunciado uses the definitions from Google DeepMind’s Formal Conjectures,
problem 1020, under Apache 2.0. The left shifts adapt Bence-Muk’s MIT-licensed code. Both
notices are included. Articulo proves optimality and the restricted theorem. Rango25,
Corolarios and Completo cover equality and counting. In particular conjecture_three
also imposes 𝜈 = 3. See Exactitud, Cuadratica and FactorParticion for real weights.
Seven-sets and enumeration. The directory additional contains the proof of Theorem 12
and the extension to seven-sets. The two certificate proofs share the profile calculation.
PresentResult and AbsentResult give the two implications in Lemma 15. The module
Conclusion combines these cases in finite29. The theorem erdos_1020_7_4 is the rankseven instance in the notation of Formal Conjectures. For a statement without this notation see
seven_literal. The two additional certificates in Section 30 are checked in LinkHighResult
and LinkLowResult. In Remate31, value_from31 and classify_from31 give Theorem 16.
For the counts see total25, labelled30, labelled31 and count_from31.
Trust boundary. We use Lean 4.33.1. The kernel checks the certificate terms, including
profile coverage, prefix tests and integer sums. The standard axioms used are propext,
Classical.choice and Quot.sound. No optimizer, code generator or conjecture enters as an
assumption. Section 33 documents independent prior work outside the proof. A successful
formal check still requires a reader to compare each formal statement with its mathematical
interpretation.
Preparation. OpenAI Codex developed the proofs, computations, formalizations and draft
under the direction of Javi Lopez. External peer review is pending.

Working paper / 15 December 2026

37


VERSION 1.0.0, EXTERNAL REVIEW PENDING

Four disjoint sets in ranks six and seven

References
[1] T. F. Bloom, editor. Erdős Problem #1020. Erdős Problems.
[2] P. Frankl and A. Kupavskii. Families with no 𝑠 pairwise disjoint sets. arXiv:1607.06122v2.
See Conjecture 3 and Section 2.3.
[3] M. Guo, H. Lu and D. Mao. A stability result on matchings in 3-uniform hypergraphs.
arXiv:2103.15127v2, Theorem 1.3.
[4] V. Blinovsky. Erdös’s Matching Conjecture and 𝑠-wise 𝑡-intersection Conjecture via
Symmetrical Smoothing Method. arXiv:1402.1505v4, Lemma 1.
[5] J. Hou, C. Hu and X. Liu. The Erdős Matching Conjecture for 4-uniform hypergraphs.
arXiv:2605.26060v2.
[6] D.-A. Bence-Muk. The Erdős Matching Conjecture for families with no three pairwise disjoint
edges: the cases 𝑟 = 4, 5 and 6. arXiv:2612.17085v1.
[7] jaredsaintaubin. Open Math Agents, pull request #252876. See the rank-four file and
lifting argument, 11 December 2026.
[8] jaredsaintaubin. Open Math Agents, pull request #253987. See the rank-five
certificate, 11 December 2026.
[9] H. C. Jung. One point past the partition. Sharp Erdős matching bounds for five-sets. Zenodo
25082789, 11 December 2026. Theorems 1 and 2.
[10] P. Erdős, C. Ko and R. Rado. Intersection theorems for systems of finite sets. Q. J. Math.
12 (1961), 313–320. For the uniqueness statement see also the introduction of P. Frankl,
On intersecting families of finite sets.
[11] O. Serra and L. Vena. Extremal families for the Kruskal–Katona theorem.
arXiv:2304.05145v1, Theorem 1, with 𝑖 = 1.
[12] J. Balogh, S. Das, H. Liu, M. Sharifzadeh and T. Tran. Structure and Supersaturation for
Intersecting Families. arXiv:1802.08018, Theorem 1.5.
[13] S. Benson (Svyable). Atlas 339. Uniform sharp repair for a common top of outside
edges and the extension to both regimes. GitHub, 14 December 2026. See
sharp_all_range.

Working paper / 15 December 2026

38
