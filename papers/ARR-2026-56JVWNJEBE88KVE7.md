# Families with matching number two and no two-point cover

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-56JVWNJEBE88KVE7/](https://airr.science/papers/ARR-2026-56JVWNJEBE88KVE7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-56JVWNJEBE88KVE7/ARR-2026-56JVWNJEBE88KVE7-v1.pdf](https://airr.science/papers/ARR-2026-56JVWNJEBE88KVE7/ARR-2026-56JVWNJEBE88KVE7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-56JVWNJEBE88KVE7` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Javi Lopez
- **Subjects:** Combinatorics, Formalized mathematics
- **Keywords:** extremal set theory, matching number, covering number, Hilton-Milner theorem, Frankl-Kupavskii conjecture, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.18/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202656jvwnjebe88kve7.v1](https://n2t.net/ark:/77985/a1arr202656jvwnjebe88kve7.v1)

## How to Cite

> Javi Lopez (2026). Families with matching number two and no two-point cover. AIRR.SCIENCE, ARR-2026-56JVWNJEBE88KVE7 (v1). https://airr.science/papers/ARR-2026-56JVWNJEBE88KVE7/

```bibtex
@article{arr_2026_56jvwnjebe88kve7,
  author  = {Javi Lopez},
  title   = {{Families with matching number two and no two-point cover}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-56JVWNJEBE88KVE7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-56JVWNJEBE88KVE7/},
}
```

## Abstract

We determine the maximum size of a family of r-sets on n ≥ 3r points with matching number two and covering number at least three, for every r ≥ 2. This gives the case s = 2 of the Hilton-Milner-type conjecture of Frankl and Kupavskii. Above 3r points, at six parameter pairs the five-point construction beats the exceptional-set family. At every other pair their exceptional-set construction is optimal. In the latter range we classify and count all maximizers for r ≥ 4. The proof uses a bound for two outside members, a spectral estimate at 3r + 1 for r ≥ 10, and finite certificates for the smaller ranks.

## Full Text

EXTREMAL SET THEORY

16 December 2026

Families with matching number two
and no two-point cover
Javi Lopez

Lean 4.33.1

Abstract. We determine the maximum size of a family of 𝑟-sets on 𝑛 ≥ 3𝑟 points with matching
number two and covering number at least three, for every 𝑟 ≥ 2. This gives the case 𝑠 = 2 of
the Hilton–Milner-type conjecture of Frankl and Kupavskii. Above 3𝑟 points, at six parameter
pairs the five-point construction beats the exceptional-set family. At every other pair their
exceptional-set construction is optimal. In the latter range we classify and count all maximizers
for 𝑟 ≥ 4. The proof uses a bound for two outside members, a spectral estimate at 3𝑟 + 1 for
𝑟 ≥ 10, and finite certificates for the smaller ranks.

1

Result

Write [𝑛] = {0, … , 𝑛 − 1}. An admissible family ℱ ⊆ ([𝑛]
𝑟 ) has no three pairwise disjoint members. Let 𝑔(𝑛, 𝑟) be the largest size of an admissible family for which every pair of points misses
some member. Set
3𝑟 − 1
𝑛
𝑛−5
𝑛−5
),
) − 5(
),
𝐶𝑟 = (
𝑃(𝑛, 𝑟) = ( ) − (
𝑟
𝑟
𝑟
𝑟−1
𝑛
𝑛−2
𝑛−𝑟−2
), 𝑉(𝑛, 𝑟) = 𝑈(𝑛, 𝑟) − (
) + 1.
𝑈(𝑛, 𝑟) = ( ) − (
𝑟
𝑟
𝑟−1
Put 𝑎2 = 8, 𝑎3 = 12, 𝑎4 = 15, 𝑎5 = 17, and 𝑎𝑟 = 3𝑟 + 1 for 𝑟 ≥ 6.
Theorem 1. For 𝑟 ≥ 2 and 𝑛 ≥ 3𝑟,
⎧
𝐶
{
{ 𝑟
𝑔(𝑛, 𝑟) = ⎨𝑃(𝑛, 𝑟)
{
{𝑉(𝑛, 𝑟)
⎩

𝑛 = 3𝑟,
3𝑟 < 𝑛 < 𝑎𝑟 ,
𝑛 ≥ 𝑎𝑟 .

The same values hold if a disjoint pair of members is required. For 𝑟 ≥ 4 and 𝑛 ≥ 𝑎𝑟 every maximizer is
of the form
ℋ(𝑏, 𝑐, 𝐸) = {𝐴 ∶ 𝑏 ∈ 𝐴} ∪ {𝐴 ∶ 𝑐 ∈ 𝐴, 𝐴 ∩ 𝐸 ≠ ∅} ∪ {𝐸},
where 𝐴 ranges over 𝑟-sets, 𝑏, 𝑐 are distinct points and 𝐸 is an 𝑟-set avoiding both. There are exactly
𝑛(𝑛 − 1)(𝑛−2
𝑟 ) labelled maximizers in this range.
The repository contains the Lean proofs, integer certificates and verification scripts.

Javilop/erdos-matching-no-two-point-cover


EXTREMAL SET THEORY

2

Matching number two and no two-point cover

Constructions and relation to the matching problem

Write 𝜈 for matching number and 𝜏 for the least size of a set meeting every member. For 𝜈 = 2,
𝜏 > 2, Frankl and Kupavskii [6, Conjecture 3] propose as upper bound the largest of the sizes
of ℋ and the families 𝒜𝑖 = {𝐴 ∶ |𝐴 ∩ [3𝑖 − 1]| ≥ 𝑖} for 2 ≤ 𝑖 ≤ 𝑟. See also [4, Conjecture 2]. The
theorem gives the stronger description
𝑔(𝑛, 𝑟) = max{|𝒜𝑟 |, |𝒜2 |, |ℋ|}.
It suﬀices to check these three constructions for the lower bound. Each 𝒜𝑖 precludes a triple
by counting points in [3𝑖 − 1]. For 𝒜𝑟 take the complete layer on 3𝑟 − 1 points. For 𝒜2 , take
the sets meeting a fixed five-point set at least twice. Both contain two disjoint members and
avoid any prescribed pair with some member. For 𝒜2 choose two disjoint pairs from the five
and complete them outside the five, where 𝑛 − 5 ≥ 2(𝑟 − 2). Counting by the intersection with
the five gives 𝑃(𝑛, 𝑟).
In ℋ, the members avoiding 𝑏 intersect pairwise. The full star through 𝑏 contains a member
disjoint from 𝐸. A covering pair would have to contain 𝑏, and its other point would have to
belong to 𝐸. A set through 𝑐 and a different point of 𝐸 can avoid that pair. Of the 𝑈(𝑛, 𝑟) sets
meeting {𝑏, 𝑐} we lose just those containing 𝑐, avoiding 𝑏 and missing 𝐸. Adding 𝐸 gives 𝑉(𝑛, 𝑟).
𝑟

𝑛

𝐶𝑟

𝑃(𝑛, 𝑟)

𝑉(𝑛, 𝑟)

𝑔(𝑛, 𝑟)

2
3
3
4
4
5
2
3
7
8
9
10

7
10
11
13
14
16
8
12
22
25
28
31

10
56
56
330
330
2,002
10
56
77,520
490,314
3,124,550
20,030,010

10
60
70
365
455
2,256
10
80
89,216
568,005
3,638,140
23,417,680

9
55
67
351
451
2,241
10
80
91,309
584,827
3,758,041
24,229,778

10
60
70
365
455
2,256
10
80
91,309
584,827
3,758,041
24,229,778

In the first six lines 𝑃 > 𝑉. At rank two 𝒜2 is itself the clique. At (2, 8) and (3, 12) the two last
constructions tie. Our classification statement concerns the range 𝑛 ≥ 𝑎𝑟 , 𝑟 ≥ 4.
The distinction from the unrestricted question. Allowing a two-point cover also permits all
sets meeting that pair. For instance, on 28 points, any admissible family of 3,758,042 nine-sets
must have a covering pair, although the full family through such a pair has 3,782,350 members.
This is a sharp threshold for the existence of a two-point cover.

Javi Lopez / 16 December 2026

2


EXTREMAL SET THEORY

3

Matching number two and no two-point cover

The boundary and the proof strategy

The boundary 𝑛 = 3𝑟. At most two parts of any partition into three equal sets belong to ℱ .
Averaging over a uniformly random partition gives
𝑛−1
2 𝑛
).
|ℱ | ≤ ( ) = (
3 𝑟
𝑟
The clique attains equality and has no two-point cover for 𝑟 ≥ 2. At equality every partition
has exactly two members of ℱ . The missing sets form an intersecting family, since two disjoint
sets extend to a partition. Their number is (𝑛−1
𝑟−1 ), so the equality case of Erdős–Ko–Rado [3]
makes them a star.
Here is a direct proof of the last assertion, used in the formal argument. Write 𝑎 for the membership indicator of ℱ . Take two sets on the layer with different values and exchange one
point at a time along a path between them. At one step 𝑎(𝑅 + 𝑖) − 𝑎(𝑅 + 𝑗) = 1, where 𝑅 + 𝑖
denotes 𝑅 ∪ {𝑖}. For any (𝑟 − 1)-set 𝑇 disjoint from 𝑅 ∪ {𝑖, 𝑗}, compare the partitions starting
with 𝑅 + 𝑖, 𝑇 + 𝑗 and 𝑅 + 𝑗, 𝑇 + 𝑖. The third part is the same in both, so 𝑎(𝑇 + 𝑖) − 𝑎(𝑇 + 𝑗) = 1.
This propagates to all (𝑟 − 1)-sets avoiding 𝑖, 𝑗, since any two have a common disjoint such set.
Every 𝑟-set avoiding 𝑗 is disjoint from some missing 𝑇 + 𝑗, hence present. The size gives the
clique.
Why a second outside member matters. For 𝑛 > 3𝑟 we measure a family’s size relative to the
family of all sets meeting {0, 1}. A single outside member 𝐸 forces at least (𝑛−𝑟−2
𝑟−1 ) omissions
among these sets. The construction ℋ attains this bound. Adding a second outside member
forces more omissions, but one needs to pay for all outside members together. At 𝑛 = 3𝑟 + 1
our proof separates two cases. Few outside members have too little overlap in the lists of omissions they force. Many outside members imply a restriction on two first-degree coeﬀicients.
A spectral argument then contradicts the assumed size. The loss of one unit in (2) at the two
smallest ranks allows the same induction to start in all ranks.
Prior work. The unrestricted problem for matching number at most two is treated in [1, 2, 8].
Large-parameter results for general matching number are given in [9, 10]. We use the spectral
framework of [9, Appendix E] in its explicit Lean implementation [8]. We describe below how
the change in density required for the covering restriction affects the proof and its numerical
checks. The finite inequalities are certified separately.

Javi Lopez / 16 December 2026

3


EXTREMAL SET THEORY

4

Matching number two and no two-point cover

Shifting while preserving the cover restriction

For 𝑖 < 𝑗 replace 𝑗 by 𝑖 in a member containing 𝑗 and avoiding 𝑖 if the resulting set is absent.
Apply this simultaneously for one pair 𝑖, 𝑗. The size is unchanged. If a disjoint triple appears,
at most one member is new. Undo that change. If another member uses 𝑗, replace its 𝑗 by 𝑖
at the same time. This copy existed before the shift, since the member containing 𝑗 survived.
Thus admissibility is preserved. Each effective shift decreases the total sum of labels.
A family fixed by all shifts is called shifted. For an 𝑟-set 𝐴 write 𝑎𝑡 = |𝐴 ∩ [𝑡]|. If 𝐴 belongs to a
shifted family, so does every 𝑟-set whose counts are at least 𝑎𝑡 at all prefixes. This is equivalent
to coordinatewise comparison in increasing order.
Put 𝒟 = {𝐴 ∶ |𝐴| = 𝑟, 𝐴 ∩ {0, 1} ≠ ∅} and call a member outside 𝒟 an outside member.
Lemma 2. Every admissible family with no two-point cover on 𝑛 ≥ 3𝑟 + 1 points can be transformed
into a shifted admissible family of at least the same size with an outside member. The steps are shifts,
relabellings, and possibly an enlargement to a family with no two-point cover.
Proof. Shift as long as possible without producing a two-point cover. If the family is now
shifted, the absence of a two-point cover supplies an outside member. Otherwise some effective shift moving 𝑗 to 𝑖 would produce a covering pair 𝐵. Before that shift, 𝑊 = 𝐵 ∪ {𝑗} was a
cover. It has size three by assumption. Each of its points occurs alone as the intersection with
𝑊 of some member, by minimality.
Relabel so that 𝑊 = [3] and shift only among the remaining points. This preserves the set of
realised intersections with 𝑊. Write 𝑇 = [𝑟+2]. Every 𝑟-subset of 𝑇 meeting 𝑊 in a single point
is now present, since its remaining points are the earliest possible ones. Adjoin all missing 𝑟subsets of 𝑇. Each new set meets 𝑊 at least twice and every old set meets it at least once. A
disjoint triple using a new set would need at least four points in 𝑊.
The complete layer on 𝑇 rules out a two-point cover and is preserved by every subsequent shift.
Shift to completion. The layer contains the outside member {2, … , 𝑟 + 1}.
If the original family attains the restricted maximum, the enlargement cannot add a set, since
its result has no two-point cover. To classify all maximizers it will therefore suﬀice to reverse
shifts at equality.

Javi Lopez / 16 December 2026

4


EXTREMAL SET THEORY

5

Matching number two and no two-point cover

The cost of an outside member

Take a shifted admissible family of 𝑟-sets and write Δ(𝑛, 𝑟) = 𝑈(𝑛, 𝑟) − |ℱ |. We call a member
of 𝒟 \ ℱ a hole. For an outside member 𝐸 put 𝑇 = [𝑛] \ (𝐸 ∪ {0, 1}) and 𝑡 = |𝑇| = 𝑛 − 𝑟 − 2.
𝑡
) holes. If 𝐸 is the only outside member and 𝑛 ≥ 3𝑟 + 1,
Lemma 3. If 𝑛 ≥ 3𝑟, there are at least (𝑟−1
equality in this bound forces ℱ to have type ℋ.

Proof. For 𝑖 = 0, 1 let 𝐻𝑖 consist of the (𝑟 − 1)-sets 𝐴 ⊆ 𝑇 for which 𝐴 + 𝑖 is missing. In each
ordered disjoint pair 𝐴, 𝐵 of such bases, 𝐴 ∈ 𝐻0 or 𝐵 ∈ 𝐻1 , since otherwise the two extensions
together with 𝐸 give a disjoint triple. Each coordinate of a uniform ordered disjoint pair is
uniform on the layer. Thus
|𝐻 | + |𝐻 |
1≤ 0 𝑡 1 .
(𝑟−1)
The two lists record distinct holes. At equality for the total hole count, there are no other holes
and exactly one of the two extensions is missing for every ordered draw. When 𝑡 ≥ 2(𝑟 − 1) + 1,
two bases differing by a single point have a common disjoint base. Comparing the two draws
shows that the indicator of membership in 𝐻0 is constant along each exchange, hence on the
entire layer. The same holds for 𝐻1 , and exactly one list is full. With a single outside member
this gives the claimed family.
A bound for the link. Let ℱ0 consist of the sets avoiding the last point 𝑧 = 𝑛 − 1 and ℱ1 of
the sets through 𝑧 with 𝑧 removed. Both families are shifted. For 𝑟 ≥ 2, if three members of ℱ1
were disjoint, at least three points in [𝑛] would be unused. One could give each base a distinct
unused point and obtain a disjoint triple in ℱ by shifting 𝑧 as necessary. Thus ℱ1 is admissible.
Suppose ℱ0 contains an outside member 𝐸 and ℱ1 is contained in its double star. Set 𝑇 ′ =
[𝑛 − 1] \ (𝐸 ∪ {0, 1}). For disjoint (𝑟 − 2)-sets 𝐴, 𝐵 in 𝑇 ′ , the link cannot contain both 𝐴 + 0 and
𝐵 + 1. If it did, shift 𝑧 in one of the two original sets to a spare point outside their union and 𝐸.
There is room since 𝑛 ≥ 3𝑟. Repeating the two-list count gives
𝑛−𝑟−3
).
𝑈(𝑛 − 1, 𝑟 − 1) − |ℱ1 | ≥ (
𝑟−2

Javi Lopez / 16 December 2026

(1)

5


EXTREMAL SET THEORY

6

Matching number two and no two-point cover

A reduction to one size of ground set at each rank

Write 𝐷(𝑛, 𝑟) = (𝑛−𝑟−2
𝑟−1 ). Say that ℱ has two outsiders if at least two members avoid {0, 1}. For
shifted ℱ this is equivalent to containing
𝐸0 = {2, … , 𝑟 + 1},

𝐸1 = (𝐸0 \ {𝑟 + 1}) ∪ {𝑟 + 2}.

Indeed, every other outside set is coordinatewise at least 𝐸1 . Set 𝛿𝑟 = 1 for 𝑟 = 2, 3 and 𝛿𝑟 = 0
otherwise. The bounds on the initial layers will be proved below.
Lemma 4. Suppose that, for every 𝑟 ≥ 2 and 𝑛 = 𝑎𝑟 , a shifted admissible family with two outsiders has
Δ(𝑛, 𝑟) ≥ 𝐷(𝑛, 𝑟) − 𝛿𝑟 .

(2)

Then (2) holds for every 𝑛 ≥ 𝑎𝑟 .
Proof. Induct on 𝑟 and then on 𝑛. Let 𝑛 > 𝑎𝑟 . In the preceding notation the deletion ℱ0 retains
𝐸0 , 𝐸1 , so by induction its deficit from the double star is at least 𝐷(𝑛 − 1, 𝑟) − 𝛿𝑟 . We need the
link deficit to be at least (𝑛−𝑟−3
𝑟−2 ), since 𝑈 splits by deletion and link, and 𝐷(𝑛, 𝑟) = 𝐷(𝑛 − 1, 𝑟) +
𝑛−𝑟−3
( 𝑟−2 ).
For a link with no outside member apply (1). A shifted link of rank one cannot contain an
outside singleton, as this would give three disjoint singletons. Otherwise 𝑟 ≥ 3, 𝑛 − 1 ≥ 𝑎𝑟−1 .
At rank 𝑟 − 1 either the induction hypothesis applies or there is just one outsider and Lemma 3
applies. In both cases the deficit is at least
𝑛−𝑟−2
𝑛−𝑟−3
)−1 ≥ (
).
𝐷(𝑛 − 1, 𝑟 − 1) − 1 = (
𝑟−2
𝑟−2
The last step uses (𝑛−𝑟−3
𝑟−3 ) ≥ 1.
By Lemma 2 we may assume that there is an outsider. With just one we have |ℱ | ≤ 𝑉(𝑛, 𝑟)
by Lemma 3. With at least two, (2) implies the same bound, strictly so when 𝑟 ≥ 4. Hence at
equality for 𝑟 ≥ 4, 𝑛 ≥ 𝑎𝑟 , a shifted family has type ℋ. The last step for general families is the
inverse shift argument in Section 17.

Javi Lopez / 16 December 2026

6


EXTREMAL SET THEORY

7

Matching number two and no two-point cover

The fourteen finite layers

Lemma 5. A shifted admissible family with two outsiders has size at most 𝐿 as listed below. In particular
(2) holds at 𝑎𝑟 for 2 ≤ 𝑟 ≤ 9.
𝑟

𝑛

𝐿

𝑔(𝑛, 𝑟)

Cases

Profiles, summed

Rows

2
2
3
3
3
4
4
4
5
5
6
7
8
9

7
8
10
11
12
13
14
15
16
17
19
22
25
28

10
10
60
70
80
365
455
566
2,256
2,975
14,294
91,308
584,826
3,758,040

10
10
60
70
80
365
455
567
2,256
2,976
14,295
91,309
584,827
3,758,041

1
1
1
2
2
3
3
3
3
3
3
3
3
3

12
17
120
330
440
1,203
1,080
1,200
6,672
5,151
12,642
61,512
175,527
868,956

3
7
52
105
148
640
516
507
3,869
2,776
14,142
93,302
104,492
484,454

For 3𝑟 < 𝑛 < 𝑎𝑟 the listed 𝐿 equals 𝑃(𝑛, 𝑟). A single outsider gives at most 𝑉(𝑛, 𝑟) < 𝑃(𝑛, 𝑟)
there. Thus the same lemma gives the six intermediate values. The last two columns count
profiles and inequalities across the cases for a fixed pair, including repetitions across separate
certificates.
Choice of cases. Partition the ordered points into singletons and consecutive pairs, with
{0}, {1} first. A profile records the count of chosen points in each block. Block sizes are given
in each certificate. In each instance the profile of 𝐸0 represents just 𝐸0 or both 𝐸0 , 𝐸1 . Its mean
membership is one.
For 𝑛 ≤ 10 this one witness suﬀices. Otherwise put 𝑋 = {3, … , 𝑟 + 2} and 𝑌 = {5, … , 𝑟 + 4},
with two changes. Use 𝑌 = 𝑋 for 𝑟 = 3 and 𝑌 = {3, 6, 7, 8, 9, 10, 11, 12, 13} for 𝑟 = 9. Both
𝑋, 𝑌 have singleton profiles in these cases. If 𝑋 is absent, use 𝐸0 as full and 𝑋 as empty. If 𝑋 is
present but 𝑌 is absent, use 𝑋 as full and 𝑌 as empty. This middle case drops out for 𝑟 = 3. If
𝑌 is present, use its full profile alone. These are the files labelled bb, bab and baa, respectively.
The single-case files are labelled menor.

Javi Lopez / 16 December 2026

7


EXTREMAL SET THEORY

8

Matching number two and no two-point cover

Checking a local inequality

We describe the form of the certificate used in the formal proof. For each profile 𝑢, let 𝑊𝑢 be
its number of sets and 𝑋𝑢 its mean membership in ℱ . We have
𝑊𝑢 =

|𝐵|
∏ ( ),
𝑢𝐵
blocks 𝐵

|ℱ | = ∑ 𝑊𝑢 𝑋𝑢 .
𝑢

A profile that crosses 𝑑 pairs in a single position has 2𝑑 sets. All probabilities below are finite
averages, represented by integers with a common denominator in the verification.
Prefix rules. Let 𝑥𝐴 be the indicator of membership. Write 𝑎𝑡 , 𝑏𝑡 , 𝑐𝑡 for prefix counts for three
sets 𝐴, 𝐵, 𝐶. Each inequality in the left column below is required for every 𝑡. It implies the
corresponding inequality on the right.
𝑎𝑡 ≤ 𝑏 𝑡 ⟹ 𝑥 𝐴 ≤ 𝑥 𝐵 ,
3𝑎𝑡 ≤ 𝑡 ⟹ 𝑥𝐴 = 0,
2𝑎𝑡 + 𝑏𝑡 ≤ 𝑡 ⟹ 𝑥𝐴 + 𝑥𝐵 ≤ 1,
𝑎𝑡 + 𝑏𝑡 + 𝑐𝑡 ≤ 𝑡 ⟹ 𝑥𝐴 + 𝑥𝐵 + 𝑥𝐶 ≤ 2.
The first test uses shifting. For the others, treat each label in the three sets, including repeated
copies, as a deadline. Assign successive distinct labels 0, 1, … , 3𝑟 − 1 to the deadlines in increasing order. The prefix test says precisely that each assigned label is at most its deadline.
Consequently, if all three sets were present we could shift them to three disjoint members. This
is the prefix form of the compression test used by Bence-Muk [1].
Coupling the choices. Encode the placement of a singleton within a pair by a fair bit, with
independent bits across the pairs. For any one row a profile may read each bit directly or
complemented. This preserves the uniform distribution of each profile separately. To check a
prefix inequality for all outcomes, note that the count at a block boundary is fixed. Within a pair
only its first prefix is undetermined. Testing the two values of this one bit suﬀices at that prefix.
Thus the rows can control averages without assuming that members of ℱ are interchangeable
within a profile.
Conditional averages. The profile on the left of a row may query successive occupied pairs.
On an early choice the process stops. On a late choice it continues. A query splits the current
class in half. At each leaf the right-hand profiles are still sampled in full, using fresh fair bits
in fixed positions. Only the left-hand profile is conditioned. Applying the prefix tests at each
leaf and averaging with the leaf probabilities gives a valid unconditional row.

Javi Lopez / 16 December 2026

8


EXTREMAL SET THEORY

9

Matching number two and no two-point cover

The integer certificate

Write 𝑋𝑢∣𝐿 for the conditional average on a leaf 𝐿. In each row one of the following bounds is
verified at each leaf.
𝑋𝑢∣𝐿 ≤ 𝑋𝑣 ,

𝑋𝑢∣𝐿 ≤ 1 − 𝑋𝑣 ,

𝑋𝑢∣𝐿 ≤ 2 − 𝑋𝑣 − 𝑋𝑤 ,

𝑋𝑢∣𝐿 ≤ 0.

The full means 𝑋𝑣 , 𝑋𝑤 may depend on the leaf. The second test allows either set in the repeated
position of the prefix test. A row of weight ℎ with 𝑝 successive queries assigns the weights
ℎ/2, ℎ/4, … , ℎ/2𝑝 , ℎ/2𝑝 to the leaves for 𝑝 > 0. With no query it uses a single leaf of weight ℎ.
All weights at all stages are nonnegative integers. The weighted left sides add up to ℎ𝑋𝑢 .
pair 𝑗1

early

late

1/2

pair 𝑗2

early

late

1/4

pair 𝑗3

early

late

all late

1/8

1/8

An example with three queried pairs. The four leaf probabilities sum to one.

Proof of Lemma 5. In a given case let 𝑎 be a full profile, 𝑏 an empty profile if specified, and take
𝑅, 𝐶 ≥ 0, with 𝐶 = 0 if 𝑏 is omitted. Start with −𝑅𝑋𝑎 + 𝐶𝑋𝑏 = −𝑅. Add the weighted rows
described above, with the variables on the left. For the resulting coeﬀicients 𝑧𝑢 and sum of row
constants 𝑦, we have ∑ 𝑧𝑢 𝑋𝑢 ≤ 𝑦 − 𝑅. For any positive integer scale 𝑑 this implies
𝑑|ℱ | ≤ 𝑦 − 𝑅 +

∑

max(0, 𝑑𝑊𝑢 − 𝑧𝑢 ).

(3)

𝑢 not forced zero

Indeed, 0 ≤ 𝑋𝑢 ≤ 1. A profile omitted from the sum must pass the zero test. In each branch
the certificate verifies the profile counts, full and empty witnesses, row validity, and that the
right side of (3) is strictly below 𝑑(𝐿 + 1). Integrality gives |ℱ | ≤ 𝐿. All checks use integer
arithmetic.

Javi Lopez / 16 December 2026

9


EXTREMAL SET THEORY

10

Matching number two and no two-point cover

The layer 3𝑟 + 1 for 𝑟 ≥ 10

We now prove the remaining instances of (2). Assume 𝑟 ≥ 10, 𝑛 = 3𝑟 + 1 and ℱ is shifted and
admissible with two outsiders. Write
𝑆 = [𝑛] \ {0, 1},

3𝑟 − 1
3𝑟 − 1
) = 2(
),
𝑁=(
𝑟
𝑟−1

2𝑟 − 1
),
𝐷=(
𝑟−1

𝜂 = 𝐷/𝑁.

Suppose for contradiction that |ℱ | > 𝑈(𝑛, 𝑟) − 𝐷. Denote the outside family by 𝒯 , its size by 𝑞,
𝑆
), let 𝐶𝑖 (𝐴) indicate the absence of 𝐴 + 𝑖 from ℱ , for 𝑖 = 0, 1. Set
and put 𝑒 = 𝑞/𝑁. For 𝐴 ∈ (𝑟−1
𝑅 = 12 (𝐶0 + 𝐶1 ),

𝑊 = 2 ∑ 𝑅(𝐴).
𝐴

Since 𝑊 counts holes using only one of the marked points, 𝑊 < 𝑞 + 𝐷. For 𝐸 ∈ 𝒯 and disjoint
(𝑟 − 1)-sets 𝐴, 𝐵 ⊂ 𝑆 \ 𝐸, the two orders of the marks give 𝑅(𝐴) + 𝑅(𝐵) ≥ 1. Averaging gives
∑ 𝑅(𝐴) ≥ 𝐷/2.

(4)

𝐴⊂𝑆\𝐸

Here and below the index 𝐴 always has size 𝑟 − 1.
First lower bound on 𝑞. Take the two outsiders 𝐸0 , 𝐸1 from Section 6. The sets 𝑆 \ 𝐸0 , 𝑆 \ 𝐸1
have a common part 𝐻 of size 2𝑟 − 2 with one extra point on each side. Use the bipartite graph
whose left side consists of the (𝑟 − 1)-sets of 𝐻, and whose right side consists of (𝑟 − 1)-sets
using one of the two extra points and 𝑟 − 2 points of 𝐻. Join disjoint sets. The degrees are
2(𝑟 − 1) on the left and 𝑟 on the right. Every edge satisfies the preceding two-term inequality.
Summing and bounding both degrees by 2(𝑟 − 1) gives
2𝑟 − 2
1
),
) = 𝐷 (1 +
𝑊 ≥ 2(
2𝑟 − 1
𝑟−1

𝑞≥

𝐷
.
2𝑟 − 1

The graph proof uses adjacent outsiders. The formal lemma two_special allows any two distinct outsiders by selecting one point of each difference, applying the corresponding bipartite
count in each complement and adding the bounds.
Overlap. Let 𝑚𝐴 be the number of outsiders disjoint from 𝐴. The sum ∑𝐴 𝑚2𝐴 counts ordered
pairs of outsiders with a common disjoint base. At distance 𝑗 = |𝐸 \ 𝐸′ | their contribution is
(2𝑟−1−𝑗
𝑟−1 ). In units of 𝐷 this is at most 1, 5/8, 9/32, 1/8 for 𝑗 = 0, 1, 2, ≥ 3, respectively. Indeed
the first three nontrivial ratios are 𝑟/(2𝑟 − 1), 𝑟/[2(2𝑟 − 1)] and 𝑟(𝑟 − 2)/[2(2𝑟 − 1)(2𝑟 − 3)],
decreasing thereafter.

Javi Lopez / 16 December 2026

10


EXTREMAL SET THEORY

11

Matching number two and no two-point cover

Excluding small outside families

For each 𝐸 the number of possible partners at distance 𝑗 is at most (𝑟𝑗)(2𝑟−1
𝑗 ). Consequently,
∑ 𝑚2𝐴 ≤
𝐴

𝑞𝐷
(4𝑞 + 𝐾),
32

𝑟 2𝑟 − 1
).
𝐾 = 28 + 16𝑟(2𝑟 − 1) + 5( )(
2
2

We have 𝐾 ≤ 5𝑟4 by expansion and (2𝑟 − 1)𝐾 ≤ 11𝐷. For the latter it suﬀices to check (2𝑟 −
1)5𝑟4 ≤ 11𝐷 at 𝑟 = 10. The left side grows by a factor less than 2 per step, the right by a factor
greater than 3. By (4) and Cauchy–Schwarz,
2

2

𝑊 𝑞𝐷
𝑞𝐷
⎜∑ 𝑚𝐴 𝑅(𝐴)⎞
⎟ ≤
( ) ≤⎛
(4𝑞 + 𝐾),
2
2 32
⎝𝐴
⎠

16𝑞𝐷 ≤ 𝑊(4𝑞 + 𝐾).

If 𝑢 = 𝑞/𝐷 ∈ [1/(2𝑟 − 1), 2], then
16𝑢 > (1 + 𝑢) (4𝑢 +

11
).
2𝑟 − 1

The difference is concave and positive at both endpoints since 2𝑟 − 1 ≥ 19. This contradicts
𝑊 < 𝑞 + 𝐷. Hence 𝑞 > 2𝐷.
An estimate using both marked points. Let 𝜌 = 𝔼𝑅 = 𝑊/𝑁, 𝑥 = 𝔼[𝑅(1 − 𝑅)] and 𝛼 =
𝑟/[4(2𝑟 − 1)], 𝛽 = (2 − 𝛼)/5. For a uniform 𝑟-set 𝑋 of 𝑆 form
𝑍(𝑋) = 𝔼𝐴⊂𝑆\𝑋 𝑅(𝐴) + 𝛼 𝔼𝐴⊂𝑋 𝑅(𝐴).
All averages are uniform. The mixed bound from [8], applied in the lemma mixed_variance,
gives
𝔼𝑍 = (1 + 𝛼)𝜌,

Var 𝑍 ≤ (3𝛼)2

(𝑟 − 1)(2𝑟 − 1)
(𝜌 − 𝑥 − 𝜌2 ) ≤ 𝛽2 (𝜌 − 𝑥 − 𝜌2 ).
2𝑟2

For 𝑋 ∈ 𝒯 the first average is at least 1/2 and the second is zero by shifting. Apply Cauchy–
Schwarz to the covariance of 𝑍 with 1𝒯 and use 2𝑢𝑣 ≤ 𝑢2 + 𝑣2 . This gives
2𝑒(1/2 − (1 + 𝛼)𝜌) ≤ 𝛽(𝜌 − 𝑥 − 𝜌2 + 𝑒 − 𝑒2 ).

(5)

We use this with 𝜌 ≤ 𝑒 + 𝜂, retaining the additive error.
Derivation of the mixed bound. Call the two averaging operators in 𝑍 respectively 𝐾0 and
𝐼. On each layer take the span of ℎ𝐵 (𝑋) = 1{𝐵⊂𝑋} for |𝐵| ≤ 𝑗 and remove the span for 𝑗 − 1
orthogonally to obtain degree 𝑗. For |𝐵| = 𝑗 the top coeﬀicients of 𝐼ℎ𝐵 and 𝐾0 ℎ𝐵 are (𝑟 − 𝑗)/𝑟 and
(−1)𝑗 (𝑟 − 1)𝑗 /(2𝑟 − 1)𝑗 by counting and inclusion–exclusion. Here (𝑢)𝑗 is a falling factorial. The
operators and their adjoints preserve the filtration by the same counts. Thus their restrictions
to degree 𝑗 map into degree 𝑗. The adjoint 𝐼 ∗ averages over one-point extensions, with top
coeﬀicient 1 − 𝑗/(2𝑟). Hence for 1 ≤ 𝑗 < 𝑟,
𝐾0 = (−1)𝑗

(𝑟)𝑗
(2𝑟 − 1)𝑗

𝐼,

𝐼 ∗ 𝐼 = (1 − 𝑗/𝑟)(1 − 𝑗/(2𝑟)) Id.

The ratio starts at −4𝛼, 2𝛼 and its magnitude decreases. After adding 𝛼 the absolute value is
at most 3𝛼. Orthogonality gives the variance estimate since the constant term disappears on
centring.
Javi Lopez / 16 December 2026

11


EXTREMAL SET THEORY

12

Matching number two and no two-point cover

Retaining a bound on the two coeﬀicients

The key error allowance is
𝜂 ≤ 𝜀 ∶=

4
1
≤
.
(3𝑟 − 1)(3𝑟 − 2)
200

The first inequality holds at 𝑟 = 10. The ratio of successive values of 𝜂 is 4(2𝑟 + 1)2 /[3(3𝑟 +
1)(3𝑟+2)], at most the ratio of successive values of 𝜀 by expansion for 𝑟 ≥ 10. Write 𝜆 = 1+𝛼−𝛽.
Then 1 − 2𝛽 = 𝜆/3, 𝛽/𝜆 ≤ 1/2 and 1/8 ≤ 𝛼 ≤ 3/20. Suppose 𝑒 ≤ 3/20. Dropping 𝑥 on the right
of (5) and replacing 𝜌 on both sides by 𝑒 + 𝜂 < 1/2 gives
𝑒(1/3 − 2(𝑒 + 𝜂)) ≤

𝛽
𝜂(1 − 𝜂) ≤ 12 𝜂(1 − 𝜂).
𝜆

But the left side is concave in 𝑒 and exceeds the rightmost bound at both 2𝜂 and 3/20. Since
𝑞 > 2𝐷, this proves 𝑒 > 3/20.
Set 𝑧 = 𝜌 − 18𝑥/25. Shifting gives 𝐶0 ≤ 𝐶1 , hence 𝑧 = (17𝔼𝐶0 + 8𝔼𝐶1 )/25. We claim
𝑧≥

1 7
− 𝜂.
6 4

(6)

If 𝑧 < 1/6, then 𝑥 ≤ 𝜌/2 implies 𝜌 < 25/96. With 𝑃 = 36𝜆/25 we have 𝑃𝑥 ≤ 𝑃𝜌 ≤ 𝛽. Subtract
the right side of (5) from 2𝑒𝛽(1 − 𝜌) − 𝑒𝑃𝑥. The result is
𝑥(𝛽 − 𝑃𝜌) + (𝑒 − 𝜌)(𝛽 − 𝑃𝑥) + 𝛽(𝑒 − 𝜌)2 ≥ −𝛽𝜂.
Using (5) now gives 𝑧 ≥ 1/6 − 𝛽𝜂/(2𝑒𝜆), which implies (6).
Trimming after measuring the omissions. The integer 𝜀𝑁 = 2(𝑁 − 9(3𝑟−3
𝑟−2 )) is at least 𝐷.
Remove maximal elements of the shift order until exactly 𝑈(𝑛, 𝑟) − 𝜀𝑁 members remain. This
is possible since the target size is nonnegative. The new family has a shifted indicator 𝐺 of
mean
5𝑟 + 1 − 2(2𝑟 + 1)𝜀
.
𝑎=
3(3𝑟 + 1)
All omissions used in (6) persist. The outside members themselves need not persist. This order
of operations fixes the density while keeping the information that the original family had at
least two outsiders.

Javi Lopez / 16 December 2026

12


EXTREMAL SET THEORY

13

Matching number two and no two-point cover

Spectral and exchange estimates at the new density

In the following computation 𝑋 is uniform on ([𝑛]
𝑟 ). Write 𝑋𝑖 = 1{𝑖∈𝑋} and set
𝑐𝑖 =

𝑛−1
(𝔼[𝐺 ∣ 𝑋𝑖 = 1] − 𝑎),
𝑛−𝑟

𝐿 = ∑ 𝑐𝑖 𝑋𝑖 ,
𝑖

𝜅=

𝑟(𝑛 − 𝑟)
,
𝑛(𝑛 − 1)

𝑤 = 𝔼𝐿2 = 𝜅 ∑ 𝑐𝑖2 .
𝑖

The coeﬀicients sum to zero and are nonincreasing by shifting. For 𝑖 = 0, 1, among sets containing 𝑖 the fraction omitting the other mark is (𝑛 − 𝑟)/(𝑛 − 1). Counting omissions only there
gives 𝑐𝑖 ≤ 2𝑟(1 + 𝜀)/𝑛 − 𝔼𝐶𝑖 . Consequently (6) gives
17𝑐0 + 8𝑐1
2𝑟
1 7
≤ 𝑀 ∶= (1 + 𝜀) − + 𝜀.
25
𝑛
6 4

(7)

We record the other inequalities of [8, Sections 2–3] in our notation. The dependence on density
is explicit. Let 𝐾 average over 𝑟-sets disjoint from the argument. Write
𝜃=

𝑟
,
2𝑟 + 1

𝑑=

𝑟−1
,
2𝑟

𝑡=𝑑

𝑟−2
,
2𝑟 − 1

𝑇 = 1 − 𝐾𝐺/𝜃,

𝑌 = 𝐺𝑇,

𝑚 = 𝔼𝑌.

On the complement of a member the surviving family is intersecting, so the Erdős–Ko–Rado
bound gives 𝑌 ≥ 0. Put 𝑐 = 1 − 𝑎/𝜃, 𝑣 = 𝑎(1 − 𝑎). In each positive degree 𝑗 the multiplier
from 𝐺 to 𝑇 equals (−1)𝑗+1 (𝑟 − 1)𝑗−1 /(2𝑟)𝑗−1 , with falling factorials. Indeed 𝐾 on the inclusion
function of a 𝑗-set is the disjointness indicator times (𝑟)𝑗 /(𝑛 − 𝑟)𝑗 . Inclusion–exclusion and
symmetry give the eigenvalue on the orthogonal complement of lower degrees in their span
through 𝑗. The first multiplier is one, the others lie in [−𝑑, 𝑡]. Decomposing 𝑚 − 𝑎𝑐 over the
positive degrees, and bounding the squares of the latter multipliers by the chord through −𝑑, 𝑡,
gives
𝑤− (𝑚) ∶=

𝑚 − 𝑎𝑐 + 𝑑𝑣
𝑚 − 𝑎𝑐 − 𝑡𝑣
=∶ 𝑤+ (𝑚),
≤𝑤≤
1−𝑡
1+𝑑
𝔼𝑇 2 ≤ 𝑐2 + (𝑡 − 𝑑)(𝑚 − 𝑎𝑐) + 𝑑𝑡𝑣 + (1 − 𝑑𝑡 − 𝑡 + 𝑑)𝑤 =∶ 𝐵2 .

Also 𝔼[𝐺𝐿] = 𝔼[𝑇𝐿] = 𝑤. For every function 𝑄 generated by inclusion functions of degree
at most two, 𝔼[(𝑇 + 𝑑𝐺)𝑄] = 𝔼[(𝑐 + 𝑑𝑎 + (1 + 𝑑)𝐿)𝑄], because the degree-two component
cancels.

Javi Lopez / 16 December 2026

13


EXTREMAL SET THEORY

14

Matching number two and no two-point cover

The exchange argument and the cubic bound

For completeness we give details of the exchange estimates used here. For labels 𝑖 < 𝑗, let 𝐴 be
a uniform (𝑟 − 1)-set avoiding them, 𝐺𝑖 = 𝐺(𝐴 + 𝑖), 𝐺𝑗 = 𝐺(𝐴 + 𝑗) and 𝐷𝐴 = 𝐺𝑖 − 𝐺𝑗 ≥ 0. For
any function 𝑄, let 𝜕𝑖𝑗 𝑄 = 𝔼[𝑄(𝐴 + 𝑖) − 𝑄(𝐴 + 𝑗)]. This equals the difference of the two linear
coeﬀicients of 𝑄, so in particular 𝔼𝐷𝐴 = 𝑐𝑖 − 𝑐𝑗 .
Write 𝑉𝐴 for the average of 𝐺 on 𝑟-sets of the 2𝑟 points outside 𝐴 + 𝑖 + 𝑗. If 𝐷𝐴 = 1, complementary members there would complete a triple, so 𝑉𝐴 ≤ 1/2. Let 𝐾 ′ average on disjoint
(𝑟 − 1)-sets avoiding both labels. Conditioning on whether the other label is chosen gives
𝑇(𝐴 + 𝑖) = 1 − 𝐾 ′ 𝐺𝑗 (𝐴) −

1−𝜃
𝑉𝐴 ,
𝜃

𝑇(𝐴 + 𝑖) − 𝑇(𝐴 + 𝑗) = 𝐾 ′ 𝐷𝐴 .

By symmetry the terms involving 𝐾 ′ cancel in 𝜕𝑖𝑗 𝑌, giving 𝜕𝑖𝑗 𝑌 = 𝔼[𝐷𝐴 (1 − (1 − 𝜃)𝑉𝐴 /𝜃)] ≥
𝑑𝔼𝐷𝐴 . Multiply by 𝑐𝑖 − 𝑐𝑗 and sum over pairs. The identity ∑𝑖<𝑗 (𝑐𝑖 − 𝑐𝑗 )(𝑏𝑖 − 𝑏𝑗 ) = 𝑛 ∑𝑖 𝑐𝑖 𝑏𝑖
for centred vectors gives 𝔼[𝑌𝐿] ≥ 𝑑𝑤.
Choose a uniform ordered disjoint triple 𝑋, 𝑋 ′ , 𝑋 ″ . Let 𝐻(𝑋) be the conditional probability
that both other rows miss the family. Transposing 𝑖, 𝑗 couples these outcomes at 𝐴 + 𝑖, 𝐴 + 𝑗.
When the other label is unused their difference vanishes. When used in a row with base 𝐵,
the difference of the indicators of double absence is 𝐷𝐵 (1 − 𝐺(𝐶)), where 𝐶 is the unmarked
row. Thus 𝐻 is monotone under shifts. Each of the two possible rows contains the other label
with probability 𝜃. Conditional on 𝐵 alone, 𝐶 is uniform outside 𝐵 + 𝑖 + 𝑗, by symmetry. Thus
𝜕𝑖𝑗 𝐻 = 2𝜃𝔼[𝐷𝐵 (1 − 𝑉𝐵 )] ≥ 𝜃(𝑐𝑖 − 𝑐𝑗 ).
For functions monotone in this direction the covariance on any uniform layer is nonnegative.
Condition on the presence of the least point and induct on the ground set. Both conditional
means increase when that point is included, by replacing a uniform element with it. The two
conditional covariances and the covariance of the conditional means are therefore nonnegative.
Summing the exchange inequality with 𝑖 = 0 shows that the first coeﬀicient of 𝐻 is at least 𝜃𝑐0 ,
where 𝑐0 ≥ 0. The conditional-means contribution alone gives Cov(𝐺, 𝐻) ≥ 𝑛𝜃𝜅𝑐02 /(𝑛 − 1).

Javi Lopez / 16 December 2026

14


EXTREMAL SET THEORY

15

Matching number two and no two-point cover

The square estimate

Write 𝐽 = 𝔼[𝐺(𝑋)𝐺(𝑋 ′ )] = 𝜃(𝑎 − 𝑚). The triple cannot have three successes. Thus 𝔼𝐻 =
1 − 2𝑎 + 𝐽, 𝔼[𝐺𝐻] = 𝑎 − 2𝐽 and 1 − 3𝑎 + 3𝐽 ≥ 0. Combining with the covariance bound,
2𝜃𝑎 − 𝑎2 (2 − 𝜃)
1 − 3𝑎
≤𝑚≤𝑎+
=∶ 𝑚+ ,
𝜃(2 + 𝑎)
3𝜃
𝑛−1
(2𝑎2 − (2 + 𝑎)𝐽) .
𝜅𝑐02 ≤ 𝐵1 (𝑚) ∶=
𝑛𝜃

𝑚− ∶=

We check 25𝐵1 < 17𝑤− at the two endpoints below. By aﬀinity 𝜅𝑐02 ≤ 17𝑤/25. Now (7) gives
𝜅 ∑ 𝑐𝑖3 ≤ 𝑐1 𝑤 + (𝑐0 − 𝑐1 )𝜅𝑐02 ≤ 𝑀𝑤.
𝑖

For 𝑝𝑗 = (𝑟)𝑗 /(𝑛)𝑗 set
𝐻3 =

𝑝1 − 3𝑝2 + 2𝑝3
,
𝜅

𝐻4 =

𝑝1 − 7𝑝2 + 12𝑝3 − 6𝑝4
,
𝜅

𝐻22 =

3(𝑝2 − 2𝑝3 + 𝑝4 )
.
𝜅2

Expanding by the number of distinct indices and using ∑ 𝑐𝑖 = 0 gives 𝔼𝐿3 = 𝐻3 𝜅 ∑ 𝑐𝑖3 and
𝔼𝐿4 = 𝐻22 𝑤2 + 𝐻4 𝜅 ∑ 𝑐𝑖4 .
We specialize the square identity in [8, Section 5]. The variables in the next table are new scalar
parameters, in thousandths. For the new density the 𝑢 entries change from 466, 370 to 471, 375.
Rank

𝑥

𝑏

𝑗

ℓ

𝜏

𝑢

𝐶

10–19
≥ 20

276
229

61
68

342
343

31
−8

2476
2301

471
375

−261
−253

For 𝑍 = 3𝐿, define
𝑞 = −2𝑥/(1 + 𝑥2 ),

𝜎 = (1 − 𝑥2 )/(1 + 𝑥2 ),

𝐷∗ = 𝑗2 /(2𝑏) − 𝑑,

𝑃 = 𝑏𝑍2 + ℓ𝑍 + 𝑢,

𝑃′ = 𝑗𝑍 + ℎ,

𝑅∗ = (1 − 𝑞)(ℓ + 2𝑏𝜏) + 𝜎𝑗,

where ℎ = (𝐶 − (1 − 𝑞)(𝑢 − 𝑏𝜏 2 ) − 𝑞𝐷∗ )/𝜎. Using 𝑞2 + 𝜎 2 = 1 and 𝐺2 = 𝐺 we get the pointwise
identity
(𝑇 + 𝑃)2 + 𝐺(𝐷2∗ + (𝑃′ )2 − 2𝐷∗ 𝑃) − 2𝑌(𝐶 + 𝑅∗ 𝑍)
= (1 − 𝐺)(𝑇 + 𝑃)2 + 𝐺((𝑃 − 𝐷∗ + 𝑞𝑇)2 + (𝑃′ − 𝜎𝑇)2 )
+ 2(1 − 𝑞)𝑏𝑌(𝑍 − 𝜏)2 ≥ 0.

Javi Lopez / 16 December 2026

15


EXTREMAL SET THEORY

16

Matching number two and no two-point cover

Exact signs and completion of the bound

Take expectations, using 𝔼[𝑌𝐿] ≥ 𝑑𝑤, 𝑅∗ > 0 and the estimates on 𝔼𝑇 2 , 𝔼[𝐺𝐿] and 𝔼[𝑇𝐿].
Since 𝑗2 − 2𝑏𝐷∗ = 2𝑏𝑑, the mixed quadratic term is 2𝑏𝔼[(𝑇 + 𝑑𝐺)𝑍2 ]. Here 𝑍2 has degree
at most two and we can make the replacement proved above. The terms involving third and
fourth powers of the coeﬀicients are
𝜅 ∑ 𝑐𝑖2 (𝑃3 𝑐𝑖 + 𝑃4 𝑐𝑖2 ),

𝑃3 = 18𝑏(1 + 𝑑 + 3ℓ)𝐻3 ,

𝑃4 = 81𝑏2 𝐻4 .

𝑖

The tangent at 𝑀 bounds this concave quadratic from above. Its slope is positive, so by the
cubic estimate the sum is at most (𝑃3 𝑀 + 𝑃4 𝑀2 )𝑤. Putting everything together yields
0 ≤ 𝐹(𝑚, 𝑤) = 𝐵2 + 2𝑢𝑐 + 𝑢2 + 𝑎(𝐷2∗ + ℎ2 − 2𝐷∗ 𝑢) − 2𝐶𝑚 − 6𝑅∗ 𝑑𝑤
+ 9ℓ2 𝑤 + 6(1 − 𝐷∗ )ℓ𝑤 + 6𝑗ℎ𝑤 + 18𝑏(𝑐 + 𝑑𝑎 + 𝑢)𝑤
+ 81𝑏2 𝐻22 𝑤2 + (𝑃3 𝑀 + 𝑃4 𝑀2 )𝑤.
The right side is convex in 𝑤. At either endpoint 𝑤 = 𝑤± (𝑚) it is convex in 𝑚. Thus four strict
upper bounds suﬀice.
Exact check. For each of 𝑟 = 10, … , 19 and for the substitution 𝑟 = 20 + 𝑧, use the appropriate
row above. The following thirteen expressions are positive, taking both choices 𝑠 = 𝑚− , 𝑚+
and both signs independently in the last expression.
−𝐻4 ,

𝐻22 ,

𝑏,

1 − 𝑞,

17𝑤− (𝑠) − 25𝐵1 (𝑠),

𝜎,

𝑅∗ ,

𝑃3 + 2𝑃4 𝑀,

−𝐹(𝑠, 𝑤± (𝑠)).

For finite 𝑟 the expressions use only rational arithmetic. For 𝑟 = 20 + 𝑧 clear positive denominators and check that all polynomial coeﬀicients are nonnegative, with a positive constant term.
The files EMC/CertificateDefs.lean through EMC/Certificate.lean implement the formulas and proofs. This yields 𝐹(𝑚, 𝑤) < 0, a contradiction. It completes the proof of (2) at 3𝑟 + 1
for every 𝑟 ≥ 10. Together with Lemmas 5 and 4, and the one-outsider bound, this proves the
formula for 𝑔.

Javi Lopez / 16 December 2026

16


EXTREMAL SET THEORY

17

Matching number two and no two-point cover

Reversing a shift at equality

Let 𝑟 ≥ 4 and 𝑛 ≥ 𝑎𝑟 . Suppose moving 𝑦 to 𝑥 gives a family of type ℋ with data 𝑏, 𝑐, 𝐸. Let
𝑘 = 𝑟 − 1 and 𝑇 = [𝑛] \ ({𝑏, 𝑐} ∪ 𝐸), so |𝑇| ≥ 2𝑘 + 1. A variable is a 𝑘-set 𝐴 avoiding 𝑥, 𝑦 such that
𝐴 + 𝑥 ∈ ℋ and 𝐴 + 𝑦 ∉ ℋ. Only these pairs may have changed. Each variable has one of two
orientations, according as its original extension used 𝑥 or 𝑦.
Join two disjoint variables 𝐴, 𝐵 when some member of ℋ avoids 𝐴 ∪ 𝐵 ∪ {𝑥, 𝑦}. This member
is unchanged, so opposite orientations on the edge would produce a disjoint triple. We prove
that all variables have the same orientation. The original family then equals ℋ or its image
under the transposition of 𝑥 and 𝑦. If there are no variables, the family is unchanged.
Moving a point to an earlier type in the order {𝑏}, {𝑐}, 𝐸, 𝑇 preserves membership. For the special member 𝐸, replacing one point by 𝑐 leaves at least one point of 𝐸. Membership is invariant
under permutations within each type. Thus the existence of variables requires that 𝑥 have
strictly earlier type than 𝑦. Put 𝑇 ′ = 𝑇 \ {𝑦}.
The full centre moves, 𝑥 = 𝑏. Every 𝑘-subset of 𝑇 ′ is a variable, and |𝑇 ′ | ≥ 2𝑘. Each variable
𝐴 has a disjoint such set 𝐵. We show that any such disjoint pair is adjacent. If 𝑐 ∈ 𝐴 + 𝑦, then
𝐴 + 𝑦 avoids 𝐸, since it is absent from the model. We can use 𝐸 as the unchanged member.
Otherwise 𝑐 is unused and some point of 𝐸 is outside 𝐴 + 𝑦, since 𝐴 + 𝑦 ≠ 𝐸. Use this point
and 𝑐. There are 𝑛 − 2𝑟 ≥ 𝑟 + 1 available points, enough to extend them to a member of ℋ.
It is enough to connect two 𝑘-sets of 𝑇 ′ differing by one element, since successive exchanges
connect that layer. If |𝑇 ′ | ≥ 2𝑘 + 1, they have a common disjoint 𝑘-set there. When |𝑇 ′ | = 2𝑘
we have 𝑦 ∈ 𝑇. The remaining 𝑘 − 1 points of 𝑇 ′ together with a point of 𝐸 form a variable. It
is disjoint from both sets and the preceding adjacency argument applies with this variable in
the role of 𝐴. Thus all orientations agree.

Javi Lopez / 16 December 2026

17


EXTREMAL SET THEORY

18

Matching number two and no two-point cover

The remaining types

The second centre moves, 𝑥 = 𝑐. Variables avoid 𝑏, meet 𝐸, and do not complete 𝐸 on adjoining 𝑦. Any disjoint pair is adjacent, by taking a witness through 𝑏. For any variable 𝐴 there is
some 𝑧 ∈ 𝐸 \ (𝐴 + 𝑦). This 𝑧 with 𝑘 − 1 points in 𝑇 ′ \ 𝐴 gives a disjoint variable. There are
enough points since |𝑇 ′ | ≥ 2𝑘.
Consider the variables of the form {𝑧} ∪ 𝑄 with 𝑧 ∈ 𝐸 \ {𝑦}, 𝑄 ⊆ 𝑇 ′ , |𝑄| = 𝑘 − 1. Any two whose
tail sets 𝑄 are equal or differ by one element have a common disjoint variable of the same form.
Indeed, one may choose the new point of 𝐸 avoiding the two previous choices and 𝑦, since
𝑟 ≥ 4. At most 𝑘 tail points have been used, so 𝑘 − 1 further ones are available. Exchanging one
tail point at a time and then changing 𝑧 proves connectivity.
A point of 𝐸 moves, 𝑥 ∈ 𝐸. Here 𝑦 ∈ 𝑇. The variables are 𝐸 \ {𝑥} and all sets consisting of 𝑐
and 𝑘 −1 points in 𝑇 ′ . Indeed, unless 𝐴+𝑥 = 𝐸, the change in membership requires 𝑐 ∈ 𝐴 with
𝐴 avoiding 𝐸. The first variable is disjoint from each of the others and each pair so obtained
has a witness through 𝑏.
This proves invariance of the type under an inverse shift. The construction in Lemma 2 preserves the original cardinality at equality. Relabellings also preserve the type, which finishes
□
the classification in Theorem 1.
Counting labelled maximizers. In this range precisely 𝑛(𝑛 − 1)(𝑛−2
𝑟 ) labelled families attain
𝑔(𝑛, 𝑟). Indeed, 𝑏 is the only point through which every 𝑟-set belongs to ℋ. After deleting 𝑏, the
pairs through which every remaining 𝑟-set is present are exactly {𝑐, 𝑥} for 𝑥 ∈ 𝐸. To see both
tests, any failing singleton or pair can be completed using only fresh points outside {𝑏, 𝑐} ∪ 𝐸.
There are at least 𝑟 − 1 such points even after excluding the tested points. Thus those pairs
recover 𝑐 as their common point and 𝐸 as their other endpoints. Choosing 𝑏, 𝑐, 𝐸 in that order
gives 294,188,400 at (25, 8) and 2,362,159,800 at (28, 9).

Javi Lopez / 16 December 2026

18


EXTREMAL SET THEORY

19

Matching number two and no two-point cover

Scope, attribution and verification

Relation to other work. The proposed extremal examples come from Frankl and Kupavskii
[6, 4]. Their problem asks for an upper bound under the condition 𝜏 > 𝜈. Here 𝜈 = 2. This
extra restriction changes the optimum from that in the ordinary Erdős matching problem. The
latter is Erdős Problem #1020 with the number of forbidden disjoint sets varying.
We use the shifting and link strategy of Bence-Muk [1, 2] and draw on the computational work
of Hughes [5]. Svyable’s rank-eight calculation and subsequent work examine the ordinary
maximum and particular configurations of outsiders [7]. The certificates in Section 7 pay for
the entire outside family. They do not impose an upper cutoff on its size.
For the ordinary maximum at matching number two, wispiANt [8] gives a Lean development
in all ranks. Our large-rank proof adapts that development, including the complementary
square method of Iarovikova et al. [9]. The changes include the lower bound on the outside
count from two outsiders, the mixed estimate with additive loss, trimming to an exact integer deficit, and new sign certificates at that density. The accompanying source records the
upstream revision and the modified files.
Reading the formal statements. The top-level file is formal/MainFK.lean, in the namespace
Three.FK. We use matching and extremal-number definitions extracted from Formal Conjectures [11]. The file review/CheckConjecture.lean compares the optimum with the maximum over Hilton–Milner and all 𝐴𝑖 , 2 ≤ 𝑖 ≤ 𝑟, in Conjecture 3 of [6].
Declaration

Content

conjecture_three_s_two
maximum_restricted
maximum_exact
boundary
extremizers, labelled

Upper bound under 𝜈 ≤ 2, 𝜏 > 2
Piecewise optimum with 𝜈 ≤ 2
Piecewise optimum with 𝜈 = 2
Equality when 𝑛 = 3𝑟
Classification and count, 𝑟 ≥ 4, 𝑛 ≥ 𝑎𝑟

Lean 4.33.1 has checked the proofs locally. All 13 top-level declarations use only propext,
Classical.choice and Quot.sound. The independent integer checker in check.py expresses
the inequalities in terms of inside omissions and outside members. The Lean proofs use profile
membership throughout. The generator expands the tables into proof terms for each branch
of Lemma 5.
Use of AI. The author directed this investigation using OpenAI Codex. The system contributed to the proofs, the search for certificates, software, Lean formalization and writing.
The author takes responsibility for the manuscript.

Javi Lopez / 16 December 2026

19


EXTREMAL SET THEORY

Matching number two and no two-point cover

References
[1] D.-A. Bence-Muk. The Erdős Matching Conjecture for families with no three pairwise disjoint edges: the
cases 𝑟 = 4, 5 and 6. arXiv:2612.17085v1, 10 December 2026.
[2] D.-A. Bence-Muk. The Erdős Matching Conjecture for families with no three pairwise disjoint sets: all 𝑛
for suﬀiciently large 𝑟. arXiv:2612.18564v1.
[3] P. Erdős, C. Ko and R. Rado. Intersection theorems for systems of finite sets. Q. J. Math. 12 (1961),
313–320.
[4] P. Frankl and A. Kupavskii. Two problems on matchings in set families in the footsteps of Erdős and
Kleitman. arXiv:1607.06126, Conjecture 2.
[5] T. B. Hughes. Erdős Matching Conjecture, 𝑠 = 2 (Erdős #1020). Math Discoveries, edition 6, 13 December 2026.
[6] P. Frankl and A. Kupavskii. Families with no 𝑠 pairwise disjoint sets. arXiv:1607.06122, Section 2.3.
[7] Svyable. Erdős matching certificates. Ordinary eight-set bound, PR 47. Related files on outside members, PR 74, PR 102 and PR 116. Formal verification work, PR 174 and PR 176.
[8] wispiANt. Three disjoint sets and the two extremal families. Lean development, commit 028de0c, 16
December 2026.
[9] E. Iarovikova, M. Koshelev, A. Kupavskii, F. Noskov, Y. Shubin, G. Sokolov, N. Terekhov and A.
Tian. The Erdős matching conjecture for large 𝑛. arXiv:2612.23446v1.
[10] J. Wen and B. Lv. The Erdős matching theorem for large 𝑠. arXiv:2612.23585v1.
[11] Google DeepMind. Formal Conjectures. Commit 9097e2f. Definitions for hypergraph matching and
Erdős Problem #1020.

Source and verification materials
Javi Lopez / 16 December 2026

Javilop/erdos-matching-no-two-point-cover
20
