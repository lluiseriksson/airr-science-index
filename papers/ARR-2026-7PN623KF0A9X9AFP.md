# Diameter partitions near Jung's bound and distance-Laplacian spectra of polytope graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7PN623KF0A9X9AFP/](https://airr.science/papers/ARR-2026-7PN623KF0A9X9AFP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7PN623KF0A9X9AFP/ARR-2026-7PN623KF0A9X9AFP-v1.pdf](https://airr.science/papers/ARR-2026-7PN623KF0A9X9AFP/ARR-2026-7PN623KF0A9X9AFP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7PN623KF0A9X9AFP` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Drew Garman
- **Subjects:** Discrete geometry, Spectral graph theory, Formal verification
- **Keywords:** Borsuk problem, Jung bound, distance Laplacian, Brouwer conjecture, Gosset polytopes, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.65/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267pn623kf0a9x9afp.v1](https://n2t.net/ark:/77985/a1arr20267pn623kf0a9x9afp.v1)

## How to Cite

> Drew Garman (2026). Diameter partitions near Jung's bound and distance-Laplacian spectra of polytope graphs. AIRR.SCIENCE, ARR-2026-7PN623KF0A9X9AFP (v1). https://airr.science/papers/ARR-2026-7PN623KF0A9X9AFP/

```bibtex
@article{arr_2026_7pn623kf0a9x9afp,
  author  = {Drew Garman},
  title   = {{Diameter partitions near Jung's bound and distance-Laplacian spectra of polytope graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7PN623KF0A9X9AFP (v1)},
  url     = {https://airr.science/papers/ARR-2026-7PN623KF0A9X9AFP/},
}
```

## Abstract

We recall a common contact-simplex covering proof from earlier work and tabulate its three dimension-specific rational certificates showing that every bounded diameter-one subset of Euclidean space whose squared circumradius R^2 satisfies the conditional lower bound R^2>= 123/320, 51/125, or 17/40 in dimensions four, five, or six, respectively, can be covered by five, six, or seven closed balls of diameter strictly less than one. Outside these thresholds, the locations of the minimum and maximum off-diagonal entries of a single Gram matrix simultaneously govern diameter partitions and contact-graph distance spectra for symmetric spherical vertex sets. For the finite vertex sets of the 5-demicube (R^2=5/16) and the Gosset polytope 2_21 (R^2=1/3), proper colorings of the minimum-Gram graph with four and six colors yield barycenter ball covers with normalized squared radii 1/5 and 5/24, both strictly below 1/4; splitting one or two parts gives six- and seven-ball covers with ratios 3/16 and 1/5. On the contact-graph side, while qualitative validity of the distance-Laplacian Brouwer inequality for five of our six polytope graphs already follows from Huang's sufficient order threshold (leaving the 24-cell below that bound), we give self-contained coordinate and combinatorial derivations of the exact distance-Laplacian spectra, all-rank Brouwer slacks, and complete minimizer sets across all six polytope graphs, spanning the E_6E_7E_8 Gosset sequence: the 24-cell (unique least slack 244 at rank r=8), the 5-demicube (unique least slack 75 at r=5), the Schläfli graph of 2_21 (E_6; tied least slack 282 at r in {7,8}), the Gosset polytope 3_21 (E_7; unique least slack 1624 at r=12), the Gosset root polytope 4_21 (E_8; unique least slack 42548 at r=28), and the 600-cell, whose exact Z[sqrt(5)] spectrum contains 366125 and attains its unique least slack 14343-125 at r=25. A recalled sixteen-vertex tree from provides a rank-eight contrast in the opposite direction. All computations are replayed by an exact Python/SymPy script and three Lean 4.33.1 arithmetic certificate modules.

## Full Text

Diameter partitions near Jung’s bound and
distance-Laplacian spectra of polytope graphs
Drew Garman
BeaconLight Research, Phoenix, AZ
dru@drewgarman.dev
December 2026∗
Abstract
We recall a common contact-simplex covering proof from earlier work and tabulate its
three dimension-specific rational certificates showing that every bounded diameter-one sub-
set of Euclidean space whose squared circumradius R2 satisfies the conditional lower bound
R2 ≥ 123/320, 51/125, or 17/40 in dimensions four, five, or six, respectively, can be covered by
five, six, or seven closed balls of diameter strictly less than one. Outside these thresholds, the
locations of the minimum and maximum off-diagonal entries of a single Gram matrix simulta-
neously govern diameter partitions and contact-graph distance spectra for symmetric spherical
vertex sets. For the finite vertex sets of the 5-demicube (R2 = 5/16) and the Gosset polytope
221 (R2 = 1/3), proper colorings of the minimum-Gram graph with four and six colors yield
barycenter ball covers with normalized squared radii 1/5 and 5/24, both strictly below 1/4;
splitting one or two parts gives six- and seven-ball covers with ratios 3/16 and 1/5. On the
contact-graph side, while qualitative validity of the distance-Laplacian Brouwer inequality for
five of our six polytope graphs already follows from Huang’s suﬀicient order threshold (leaving
the 24-cell below that bound), we give self-contained coordinate and combinatorial derivations
of the exact distance-Laplacian spectra, all-rank Brouwer slacks, and complete minimizer sets
across all six polytope graphs, spanning the E6 → E7 → E8 Gosset sequence: the 24-cell (unique
least slack 244 at rank r = 8), the 5-demicube (unique least slack 75 at r = 5), the Schläfli graph
of 221 (E6; tied least slack 282 at r ∈ {7, 8}), the Gosset polytope 321 (E7; unique least slack
1624 at r = 12), the Gosset root polytope 421 (E8; unique least slack 42548 at r = 28), and
the 600-cell, whose exact Z[
√
5] spectrum contains 366 ± 12
√
5 and attains its unique least slack
14343 − 12
√
5 at r = 25. A recalled sixteen-vertex tree from [7] provides a rank-eight contrast
in the opposite direction. All computations are replayed by an exact Python/SymPy script and
three Lean 4.33.1 arithmetic certificate modules.
1 Diameters, distances, and scope
A positive answer to Borsuk’s partition question for a bounded diameter-one set K ⊂ Rd requires
a partition into at most d + 1 subsets of diameter strictly less than one. For a finite set this is
equivalent to coloring the graph of pairs at diameter with at most d+1 colors. A cover by d+1 closed
balls of a common diameter strictly less than one yields such a partition even for an infinite set, by
assigning each point to the first ball containing it. In dimension four, unconditional upper bounds
on the Borsuk number have recently reached seven [2] and six [4]. Independently, Tolmachev [9]
established b4 ≤ 6, b5 ≤ 12, and b6 ≤ 31 (along with improved bounds in all higher dimensions).
Conditionally on a large squared circumradius R2, Theorem 1 below recalls the common contact-
1

simplex proof of [5, 6] and tabulates its three dimension-specific rational certificates for five-, six-,
and seven-ball covers near Jung’s bound in dimensions d ∈ {4, 5, 6}.
For a unit spherical vertex set X ⊂ Sd−1 with centroid zero, the same Gram matrix (x⊤y)x,y∈X
determines two natural graphs: the locations of the minimum and maximum off-diagonal Gram
entries (tmin and t∗, respectively) define the diameter graph and the nearest-neighbor contact
graph. This shared Gram structure motivates studying finite diameter partitions and contact-
graph distance spectra together. Throughout, we reserve R2 for squared circumradius and r for
spectral rank.
For a connected graph G on n vertices with shortest-path distance matrix D, vertex transmis-
sions ti = ∑ j Dij , and Wiener index W = 1 2 ∑ i ti, the distance Laplacian is L = diag(ti) − D.
Ordering its eigenvalues θ1 ≥ · · · ≥ θn = 0 and setting Ur = ∑r i=1 θi, Zhou, Wang and Chai [10]
proposed the distance-Laplacian Brouwer inequality
Ur ≤ Br := W +
(r + 2
3
)
, 1 ≤ r ≤ n. (1)
Write ∆r := Br − Ur for the slack at one-based rank r. Huang [8] proved that (1) holds whenever
n ≥ ⌈4(Dg + 1)3/9⌉ for a graph of diameter Dg, classified diameter-two graphs completely (finding
the two exceptions K1,3 at r = 2 and K1,4 at r = 3), and supplied small tree violations. Comparing
our six polytope contact graphs against Huang’s order threshold gives:
• For Dg = 2, ⌈4 · 33/9⌉ = 12, below both n = 16 (5-demicube) and n = 27 (Schläfli 221); both
graphs are therefore already known to satisfy (1) by [8].
• For Dg = 5, ⌈4 · 63/9⌉ = 96, below n = 120 (600-cell), so qualitative validity of (1) is again
implied by [8].
• For Dg = 3, ⌈4 · 43/9⌉ = 29, which lies above n = 24 (24-cell) and below both n = 56 (Gosset
321, margin +27) and n = 240 (Gosset 421, margin +211). Thus the 24-cell lies below Huang’s
suﬀicient order bound, while qualitative validity of (1) for 321 and 421 is implied by [8].
The demicube, Schläfli, and 321 distance spectra follow from Aalipour et al. [1, Proposition 3.1 and
§3.3] via L = T I − D; for these rows we give direct derivations and evaluate the exact minimizing
ranks and slacks.
Accordingly, we first recall the common contact-simplex proof of [5, 6] and tabulate its three
dimension-specific certificates (Theorem 1). The new contributions of this paper are: (i) explicit
finite-configuration covers for the 5-demicube and 221 vertex sets below their respective thresholds
r0(5), r0(6) together with antipodal 2-colorings for the four centrally symmetric vertex sets with
R2 = 1/4 (Corollary 2); (ii) exact distance-Laplacian spectra, multiplicities, exact slacks, and com-
plete minimizing-rank sets for all six polytope contact graphs, completing the E6 → E7 → E8 Gos-
set exceptional sequence (221, 321, 421) alongside the 24-cell, 5-demicube, and 600-cell (Theorem 3
and Proposition 4); and (iii) an exact Python verification script (verify_polytope_spectra.py)
and kernel-checked Lean 4.33.1 arithmetic certificate modules verifying all rank inequalities and
covering ratios. In Section 5 we recall the sixteen-vertex branching tree from [7] as a rank-eight
contrast; the shared rank eight with the 24-cell minimizer is a numerical comparison rather than a
theorem relating partitions to eigenvalues.
2 Contact-simplex covers near Jung’s bound
Write R2 for the squared radius of a smallest enclosing ball of a bounded diameter-one set K ⊂ Rd,
and Jd = d/(2d + 2) for Jung’s bound at diameter one.
2

Theorem 1 (Recalled from [5, 6]). Let K ⊂ Rd be a bounded set of diameter one. For each row
below, if r0 ≤ R2 ≤ Jd, then d + 1 closed balls of squared radius c cover K. In particular, the
squared diameters of the resulting parts are at most 4c < 1.
d balls r0 Jd Jd − r0 c 4c
4 5 123/320 2/5 1/64 2499/10000 2499/2500
5 6 51/125 5/12 13/1500 249/1000 249/250
6 7 17/40 3/7 1/280 499/2000 499/500
The uniform part count on each closed interval [r0, Jd] is sharp.
Proof. Passing to the compact closure K preserves both the diameter and the smallest enclosing
ball. Translate so that its circumcenter is the origin, and write ρ := R2. The origin belongs to the
convex hull of the contact set {p ∈ K : ‖p‖2 = ρ}. Otherwise strict separation gives a direction
toward all contacts in which a small shift strictly reduces the radius (by compactness the same
decrease holds near the contacts, while the remaining points have a uniform radial gap). Choose a
minimal convex representation ∑m i=1 λipi = 0 by contacts, with λi > 0 and ∑ i λi = 1. Minimality
implies that p1, . . . , pm are aﬀinely independent, so m ≤ d + 1. The variance identity gives
ρ =
∑
i<j
λiλj ‖pi − pj ‖2 ≤ 1 2
(
1 −
m∑
i=1
λ2 i
)
≤ m − 1 2m .
This proves ρ ≤ Jd. Because each threshold r0 satisfies r0 > J ′ d := (d − 1)/(2d), the bound
ρ ≤ (m − 1)/(2m) forces m = d + 1, so the d + 1 contacts are aﬀinely independent and span Rd.
Covariance and weights. Put si = √λi, let P have columns sipi, and set M = P P ⊤. The matrix
with entries Nij = λj (1 − ‖pi − pj ‖2) is nonnegative with row sums 1 − 2ρ, so its eigenvalues have
modulus at most 1 − 2ρ. Conjugation by diag(si) gives (1 − 2ρ)ss⊤ + 2P ⊤P . Since P s = 0, the
eigenvalues of 2M occur on s⊥. Using tr M = ρ, we obtain
L ≤ λmin(M ) ≤ λmax(M ) ≤ U, U = 1 2 − r0, L = r0 − (d − 1)U > 0.
Each weight λ = Nii satisfies λ ≤ 1 − 2ρ ≤ v := 2U . Because r0 > 1/4, we have 2U = 1 − 2r0 < 1/2,
hence 1 − 2λ > 0. Deleting the corresponding contact and renormalizing the remaining weights
gives centroid −λpi/(1 − λ) and variance ρ(1 − 2λ)/(1 − λ)2 ≤ J ′ d by the same pairwise estimate.
Since 1 − 2λ > 0, replacing ρ by r0 yields g(λ) ≥ 0 for g(t) := J ′ d(1 − t)2 − r0(1 − 2t), which increases
on t ≥ 0 (as g′(t) = 2r0 − 2J ′ d(1 − t) > 0). The constants below satisfy g(m0) < 0, so every weight
exceeds m0.
d m0 a A0 W0 ν
4 13507/100000 1/30 141/1000 1531/100 19/30
5 6141/50000 3/100 33/250 599/50 13/20
6 6141/50000 17/600 127/1000 141/25 2/3
A common translation. Write ui = M −1pi, Hi = ‖ui‖2, S = ∑ i λiHi = tr M −1, and w =∑
i λiHipi. The projection P ⊤M −1P = I − ss⊤ gives p⊤ i ui = 1/λi − 1. On [L, U ] the inequality
(t − L)(t − U ) ≤ 0 bounds 1/t by (L + U − t)/(LU ) and 1/t2 by (1/L + 1/U )/t − 1/(LU ). Taking
the trace in the first bound and the quadratic form at pi in the second yields
S ≤ S∗ = d(L + U ) − r0 LU , Hi ≤ H∗ = ( 1 L + 1 U )( 1 m0 − 1 ) − r0 LU .
3

Cauchy–Schwarz and λi ≤ 1 − 2ρ give Hi ≥ (1/λi − 1)2/ρ ≥ 4ρ/(1 − 2ρ)2 ≥ h∗ := 4r0/v2. For
any unit vector z, centering Hi at its mean S in z⊤w and applying weighted Cauchy–Schwarz with
z⊤M z ≤ U gives
‖w‖2 ≤ U
d+1∑
i=1
λi(Hi − S)2 ≤ U (H∗ − S)(S − h∗),
where the second inequality averages (H∗ − Hi)(Hi − h∗) ≥ 0. Exact rational substitution from the
two tables gives 2S∗ < H∗ + h∗ and U (H∗ − S∗)(S∗ − h∗) < W 2 0 . Since the quadratic upper bound
increases on (−∞, (H∗ + h∗)/2], it follows that ‖w‖ < W0.
Covering test. Set centers aui + bw with b = a2/(2(A0 − a)). For x ∈ K put q = ‖x‖2 and
A = (1 − ρ − q)/2. Since q ≤ ρ ≤ Jd < 1/2, we have 2A = 1 − ρ − q > 0. The diameter constraint
‖x − pi‖2 ≤ 1 gives x⊤pi ≥ −A, so µi = λi(1 + x⊤pi/A) are nonnegative and sum to one. Their
weighted means of ui and Hi are x/A and S + x⊤w/A, respectively. Expansion yields
d+1∑
i=1
µi‖x − aui − bw‖2 = q − 2aq A + a2S + b2‖w‖2 + 2b ( A0 A − 1 ) x⊤w.
Put H = c − a2S∗ − b2W 2 0 and E = 2bW0ν, where ν2 > Jd. Using |x⊤w| ≤ νW0 and multiplying
by 2A > 0, the mean squared distance is strictly less than c whenever
(H − q)(1 − ρ − q) + 4aq − σE(2A0 − 1 + ρ + q) > 0 (σ = ±1).
This polynomial is aﬀine in ρ. At each endpoint t ∈ {r0, Jd} it equals q2 + Bq + C, with
B = −H − 1 + t + 4a − σE, C = H(1 − t) − σE(2A0 − 1 + t).
Direct rational evaluation gives the scaled completed-square margin floors
⌊
106 min
t,σ
(C − B2/4)
⌋
=



112 d = 4,
295 d = 5,
164 d = 6.
Completing the square proves positivity at both endpoints for every real q, hence on all of [r0, Jd].
At least one ball therefore covers x. Finally, a regular unit-edge d-simplex has squared circumradius
Jd and any two of its d + 1 vertices lie at distance one, proving that the uniform part count on each
closed interval [r0, Jd] cannot be reduced below d + 1.
Optimal thresholds r0, optimal ball radii c, and sharpness at individual interior radii ρ ∈ [r0, Jd)
remain separate questions. The range 1/4 ≤ R2 < r0(d) lies outside Theorem 1 for d ∈ {4, 5, 6}; we
next record how six symmetric finite vertex sets behave, two lying below their respective thresholds
r0(5), r0(6) and four centrally symmetric examples having R2 = 1/4.
3 Finite vertex-set covers and antipodal partitions
Corollary 2. Let X ⊂ Sd−1 be a finite unit spherical vertex set with centroid 1 |X| ∑ x∈X x = 0,
minimum off-diagonal inner product tmin, and maximum off-diagonal inner product t∗. Then its
diameter-one rescaling has squared circumradius R2 = 1 2(1−tmin) . In particular:
4

1. For the 5-demicube vertex set in R5 (|X| = 16, even-sign vectors (±1, . . . , ±1)/ √ 5), one
has tmin = −3/5, t∗ = 1/5, and R2 = 5/16 < 51/125. Its diameter graph has 40 edges and
chromatic number χ = 4. A proper 4-coloring with class sizes (5, 4, 4, 3) yields a barycenter ball
cover with maximum normalized squared radius 1/5 < 1/4, and splitting the 5-part into 3 + 2
and one 4-part into 2 + 2 yields a 6-part barycenter ball cover with class sizes (4, 3, 3, 2, 2, 2)
and maximum normalized squared radius 3/16 < 1/4.
2. For the Gosset polytope 221 vertex set in R6 (|X| = 27, minimal weight orbit of E6), one
has tmin = −1/2, t∗ = 1/4, and R2 = 1/3 < 17/40. Its diameter graph has 135 edges
and chromatic number χ = 6. A proper 6-coloring with class sizes (6, 5, 5, 5, 3, 3) yields a
barycenter ball cover with maximum normalized squared radius 5/24 < 1/4, and splitting the
6-part into 3 + 3 yields a 7-part barycenter ball cover with class sizes (5, 5, 5, 3, 3, 3, 3) and
maximum normalized squared radius 1/5 < 1/4.
3. For the centrally symmetric vertex sets of the regular 24-cell (|X| = 24) and regular 600-cell
(|X| = 120) in R4, the Gosset polytope 321 (|X| = 56) in R7, and the Gosset root polytope 421
(|X| = 240) in R8, one has tmin = −1 and R2 = 1/4. Their diameter graphs are matchings
of 12, 60, 28, and 120 antipodal edges, respectively, so any proper 2-coloring gives a strict
diameter partition of each finite vertex set (χ = 2 < d + 1). For 321 and 421, the minimum
non-antipodal inner products are −1/3 and −1/2, so every antipodal 2-coloring has maximum
intra-part squared-distance ratio 2/3 < 1 and 3/4 < 1, respectively.
Proof. For any center c ∈ Rd, averaging ‖x − c‖2 = 1 − 2c⊤x + ‖c‖2 over X and using ∑ x∈X x = 0
gives 1 |X| ∑ x∈X ‖x − c‖2 = 1 + ‖c‖2 ≥ 1. Hence the smallest enclosing ball of X has radius 1. Since
diam(X)2 = 2(1 − tmin), rescaling to diameter one yields R2 = 1 2(1−tmin) , giving 5/16, 1/3, and 1/4 in the three cases.
For both the 5-demicube and 221, only two distinct off-diagonal inner products occur, namely
tmin and t∗. Thus every independent set C of size k in the diameter graph has all off-diagonal Gram
entries equal to t∗. Letting bC = 1 k ∑ x∈C x denote its barycenter, each x ∈ C satisfies
‖x − bC ‖2 = 1 − 2 k ( 1 + (k − 1)t∗) + 1 k2 ( k + k(k − 1)t∗) = (1 − t∗) k − 1 k .
Dividing by diam(X)2 = 2(1 − tmin) gives
‖x − bC ‖2
diam(X)2 = 1 − t∗ 2(1 − tmin) · k − 1 k = k − 1 4k
for both polytopes, since (1 − 1/5)/(2(1 + 3/5)) = 1/4 and (1 − 1/4)/(2(1 + 1/2)) = 1/4. Evaluating
(k − 1)/(4k) at maximum class sizes k = 5, 4 (for the 5-demicube) and k = 6, 5 (for 221) gives
1/5, 3/16 and 5/24, 1/5, all strictly below 1/4.
For the 5-demicube, a contact clique of size k has Gram matrix (4Ik + Jk)/5, which is positive
definite of rank k in R5, hence k ≤ 5. Thus χ ≥ ⌈16/5⌉ = 4. Encoding the negative coordinates of
each even-sign vector in {±1}5/ √ 5 by a five-bit mask (even popcount), the four color classes
{0, 3, 6, 10, 18}, {15, 23, 27, 29}, {12, 20, 24, 30}, {5, 9, 17}
have sizes (5, 4, 4, 3) and every pair within a class has Hamming distance 2 (inner product +1/5,
never −3/5), certifying χ = 4.
5

For 221, we realize its 27 vertices explicitly inside the 6-dimensional linear subspace
H6 :=
{
u ∈ R8 :
6∑
k=1
uk = 0, u7 + u8 = 0
}
∼= R6
by the 27 integer vectors of common squared norm 48 indexed by the standard double-six labels
{ai, bi, cij } (1 ≤ i < j ≤ 6):
• ˜ai (1 ≤ i ≤ 6) has −5 in coordinate i, +1 in {1, . . . , 6} \ {i}, and (−3, +3) in coordinates
(7, 8);
• ˜bi (1 ≤ i ≤ 6) has −5 in coordinate i, +1 in {1, . . . , 6} \ {i}, and (+3, −3) in coordinates
(7, 8);
• ˜cij (1 ≤ i < j ≤ 6) has +4 in coordinates i, j, −2 in {1, . . . , 6}\{i, j}, and (0, 0) in coordinates
(7, 8).
(Equivalently, ˜u = 1 2 (3w − v0) for the 27 contact neighbors w of v0 = (16, −3, −3) in 321 below.)
Each coordinate k ∈ {1, . . . , 6} sums over the 27 vertices to 2(−5 + 5) + 5(4) + 10(−2) = 0, and
coordinates 7, 8 sum to 6(−3 + 3) + 15(0) = 0, so the centroid is the origin. Direct coordinate
products give ‖˜u‖2 = 48 for every vertex and exact off-diagonal inner products
˜a⊤ i ˜aj = ˜b⊤ i ˜bj = 12 (i ⁄= j), ˜a⊤ i ˜bj =
{
12, i = j,
−24, i ⁄= j,
˜a⊤ i ˜cjk = ˜b⊤ i ˜cjk =
{
−24, i ∈ {j, k},
12, i /∈ {j, k}, ˜c⊤ ij ˜ckl =
{
12, |{i, j} ∩ {k, l}| = 1,
−24, {i, j} ∩ {k, l} = ∅.
Hence the only off-diagonal normalized inner products are t∗ = 12/48 = 1/4 (squared distance 72,
corresponding to skew pairs in the double-six incidence rule) and tmin = −24/48 = −1/2 (squared
distance 144, corresponding to meeting pairs), giving R2 = 1 2(1+1/2) = 1/3. Thus the diameter
graph has 135 edges and is the complement of the Schläfli contact graph srg(27, 16, 10, 8) (whose
strong-regularity parameters are proved directly from these inner products in Proposition 4 below),
whose complement has chromatic number χ = 6 (see [3]; the maximum clique of the Schläfli graph
has size 6, and no 5-coloring of its complement exists). Six classes of pairwise skew lines (all pairwise
inner products +12) with sizes (6, 5, 5, 5, 3, 3) are
{a1, a2, a3, c45, c46, c56}, {b1, c23, c24, c25, c26},
{b2, c13, c34, c35, c36}, {b3, c12, c14, c15, c16},
{a4, a5, a6}, {b4, b5, b6},
certifying the stated 6-coloring (and checked independently by verify_polytope_spectra.py).
For the 24-cell, 600-cell, 321, and 421, the diameter pairs are precisely the antipodal pairs
{x, −x}, so choosing one vertex from each pair for each of two classes gives a strict diameter
partition of the finite vertex set; for 321 and 421, the normalized non-antipodal inner products
lie in {1/3, −1/3} and {1/2, 0, −1/2}, bounding the maximum intra-part squared-distance ratio
by (1 − (−1/3))/(1 − (−1)) = 2/3 and (1 − (−1/2))/(1 − (−1)) = 3/4, respectively. Moreover,
both bounds are attained by every antipodal 2-coloring: in 321, three vertices indexed by pairwise
disjoint positive-coordinate pairs (e.g. {1, 2}, {3, 4}, and {5, 6}) have pairwise normalized inner
product −1/3; in 421, the three roots proportional to e1 − e2, e2 − e3, and e3 − e1 have pairwise
normalized inner product −1/2. By the pigeonhole principle, two vertices of each triple receive the
same color, so every antipodal 2-coloring attains 2/3 (for 321) and 3/4 (for 421).
6

The 5-demicube and 221 lie below their respective thresholds r0(5) and r0(6), while the four
centrally symmetric examples have R2 = 1/4; these examples settle individual finite vertex sets and
give no uniform extension of Theorem 1. In items 1 and 2, “minimum” refers to the part count;
the stated radii are for the displayed barycenter covers rather than optimal centers. Likewise, in
item 3, a two-coloring gives a strict diameter partition of the finite vertex set, whereas a two-ball
cover would require separate centers and radii.
4 Distance-Laplacian spectra of six polytope contact graphs
We now turn to the contact graphs defined by the maximum off-diagonal Gram entry t∗, using
graph shortest-path distance throughout. We first prove the 24-cell case directly by antipodal
decomposition, since it is the one example in our suite below Huang’s order threshold.
Theorem 3. The 24-cell contact graph has 24 vertices, degree 8, 96 edges, diameter Dg = 3,
common transmission T = 39, Wiener index W = 468, and distance-Laplacian characteristic
polynomial x(x − 36)2(x − 40)17(x − 46)4. Its least Brouwer slack ∆r = Br − Ur is 244, occurring
uniquely at rank r = 8.
Proof. Take the 24 roots X = {±ei ± ej : 1 ≤ i < j ≤ 4} of squared norm 2, joining x to y when
x⊤y = 1 (corresponding to t∗ = 1/2 after unit normalization). A neighbor shares one coordinate of
the same sign, giving degree 8. Every distinct nonneighbor other than −x has a common neighbor
with x: for disjoint supports choose one signed coordinate from each; for equal supports use the
matching coordinate and a fresh coordinate; for supports meeting in a coordinate of opposite signs
use the two unshared coordinates. Antipodes have no common neighbor, while every neighbor of x
lies at distance 2 from −x. Thus the uniform distance shells have sizes (1, 8, 14, 1), giving 96 edges,
T = 8 + 2 · 14 + 3 = 39, and W = 24 · 39/2 = 468.
Let A be the adjacency matrix, P the antipodal permutation matrix, J the all-ones matrix, and
V the 24 × 4 matrix whose rows are the roots. The shell structure yields D = 2J − 2I − A + P , so
L = 41I + A − P − 2J. On the 12-dimensional odd subspace (P f = −f ), one has J f = 0 and
V V ⊤ = 2I − 2P + A − AP, L = 40I + 1 2 V V ⊤ on odd functions,
since the five values of x⊤y match the coeﬀicients of I, P, A, AP and zero. The four columns of V
are odd and satisfy V ⊤V = 12I by sign symmetry and support counting, so the odd eigenvalues
are 46 (multiplicity 4) and 40 (multiplicity 8).
An even function (P f = f ) is determined by its values on the 12 antipodal pairs. Partition
these pairs into three groups of four according to the three decompositions of {1, 2, 3, 4} into two
complementary 2-element supports. Each vertex has exactly one neighbor in each pair outside
its group and none inside, so A acts on even functions as the adjacency matrix of K4,4,4. Its
eigenvalues are 8 on constants, −4 on the two-dimensional space of group differences, and 0 on the
nine-dimensional space of zero-sum functions within groups. Since J acts as 24 on constants and 0
on 1⊥ in the lifted space, L = 40I + A − 2J has even eigenvalues 0 (multiplicity 1), 36 (multiplicity
2), and 40 (multiplicity 9).
With B0 = W and U0 = 0, the first differences of the slack are ∆r − ∆r−1 =
(r+1
2
)
− θr
for 1 ≤ r ≤ 24. Because
(r+1
2
)
strictly increases and θr is nonincreasing, the increments strictly
increase. At r = 8 and r = 9 they are
(9
2
)
− 40 = −4 < 0 and
(10
2
)
− 40 = +5 > 0, so the unique
minimum is
∆8 = B8 − U8 = (468 + 120) − (4 · 46 + 4 · 40) = 588 − 344 = 244.
In particular, (1) holds strictly at every rank.
7

We now assemble the full six-polytope spectral comparison, adding the 5-demicube, the entire
E6 → E7 → E8 Gosset exceptional sequence (221, 321, 421), and the 600-cell contact graph.
Proposition 4. For the contact graphs of the 24-cell, 5-demicube, Schläfli polytope 221 (E6),
Gosset polytope 321 (E7), Gosset root polytope 421 (E8), and 600-cell, the shortest-path graph pa-
rameters, descending distance-Laplacian spectra (with multiplicities in parentheses), strict Brouwer
rank counts, and complete minimum-slack sets are as follows:
Contact graph (n, deg, |E|, Dg ) (T, W ) Descending L spectrum Least ∆r (minimizers)
24-cell (24, 8, 96, 3) (39, 468) 46(4), 40(17), 36(2), 0 244 at r = 8
5-demicube (16, 10, 80, 2) (20, 160) 24(5), 20(10), 0 75 at r = 5
Schläfli 221 (E6) (27, 16, 216, 2) (36, 486) 42(6), 36(20), 0 282 at r ∈ {7, 8}
Gosset 321 (E7) (56, 27, 756, 3) (84, 2352) 96(7), 84(48), 0 1624 at r = 12
Gosset 421 (E8) (240, 56, 6720, 3) (423, 50760) 454(8), 432(35), 424(112), 420(84), 0 42548 at r = 28
600-cell (120, 12, 720, 5) (335, 20100) (366 + 12
√
5)(4), 340(18),
(366 − 12
√
5)(4), 336(77), 330(16), 0 14343 − 12
√
5 at r = 25
In every case (1) holds strictly at all n ranks (24/24, 16/16, 27/27, 56/56, 240/240, and 120/120).
Proof. For any connected graph, setting B0 = W and U0 = 0 gives the first difference
∆r − ∆r−1 =
(r + 1
2
)
− θr, 1 ≤ r ≤ n.
Since
(r+1
2
)
strictly increases with r while θr is nonincreasing, the sequence ∆r − ∆r−1 is strictly
increasing. Consequently ∆r is discrete-convex: at an interior minimizing rank r ∈ {2, . . . , n − 1},
the entering increment is nonpositive (∆r − ∆r−1 ≤ 0) and the leaving increment is nonnegative
(∆r+1 − ∆r ≥ 0, with a tie at r − 1 and r if and only if ∆r − ∆r−1 = 0); at either endpoint r = 1
or r = n, impose only the comparison with its neighbor in {1, . . . , n}.
The 24-cell row is Theorem 3.
5-demicube and Schläfli 221. For the 5-demicube, identify each even-sign vertex in {±1}5 with the
even-cardinality subset S ⊆ {1, . . . , 5} of its negative coordinates. Two distinct vertices have inner
product +1 (contact-adjacent) if and only if |S∆T | = 2, and inner product −3 (non-adjacent) if and
only if |S∆T | = 4. By translation invariance in F5 2 (fixing S = ∅), every vertex has degree (5 2 ) = 10
(80 edges, distance shells (1, 10, 5), hence T = 20, W = 160): an adjacent vertex T = {1, 2} shares
common neighbors U with |U | = 2 and |U ∩ {1, 2}| = 1, giving λ = 2 · 3 = 6, while a non-adjacent
vertex T = {1, 2, 3, 4} shares common neighbors U ⊂ T with |U | = 2, giving µ =
(4
2
)
= 6. Thus the
5-demicube contact graph is srg(16, 10, 6, 6).
For Schläfli 221, the explicit inner-product table from the proof of Corollary 2 gives degree 16
at every vertex: each ˜ai (and identically ˜bi) has inner product +12 with the 5 other ˜aj , with ˜bi,
and with the
(5
2
)
= 10 vertices ˜cjk (i /∈ {j, k}), totaling 16; each ˜cij has inner product +12 with
the 4 vertices ˜ak (k /∈ {i, j}), the 4 vertices ˜bk (k /∈ {i, j}), and the 2 · 4 = 8 vertices ˜ckl meeting
{i, j} in one index, also totaling 16 (216 edges, distance shells (1, 16, 10), hence T = 36, W = 486).
Moreover, the 16-vertex contact neighborhood of ˜a6 maps bijectively onto the 5-demicube vertices
via ˜b6 ↦→ ∅, ˜cij ↦→ {i, j}, and ˜ai ↦→ {1, . . . , 5} \ {i} (1 ≤ i < j ≤ 5), preserving contact adjacency
( ⇐⇒ |S∆T | = 2), so the link of a vertex in 221 is isomorphic to the 5-demicube contact graph
srg(16, 10, 6, 6). Direct counting from the inner-product table across all four adjacent pair types
verifies λ = 10: (˜a1, ˜a2) shares 4 other ˜ak and
(4
2
)
= 6 vertices ˜ckl (k, l ≥ 3); (˜a1, ˜b1) shares the
8

(5
2
)
= 10 vertices ˜ckl avoiding 1; (˜a1, ˜c23) shares ˜a4, ˜a5, ˜a6, ˜b1, and the 2 · 3 = 6 vertices ˜ckl meeting
{2, 3} in one index and avoiding 1; and (˜c12, ˜c13) shares ˜a4, ˜a5, ˜a6, ˜b4, ˜b5, ˜b6, ˜c23, and ˜c14, ˜c15, ˜c16.
Across all three non-adjacent pair types, direct counting verifies µ = 8: (˜a1, ˜b2) shares ˜a2, ˜b1, and
the
(4
2
)
= 6 vertices ˜ckl avoiding {1, 2}; (˜a1, ˜c12) shares ˜a3, . . . , ˜a6 and ˜c23, . . . , ˜c26; and (˜c12, ˜c34)
shares ˜a5, ˜a6, ˜b5, ˜b6, and the 4 vertices ˜cik (i ∈ {1, 2}, k ∈ {3, 4}). Hence the Schläfli contact graph
of 221 is srg(27, 16, 10, 8).
Both contact graphs have diameter Dg = 2, so D = 2(J − I) − A and L = (T + 2)I + A − 2J.
From the strongly regular identity A2 + (µ − λ)A + (µ − k)I = µJ, the adjacency eigenvalues on 1⊥
satisfy x2 − 4 = 0 (for the 5-demicube) and x2 − 2x − 8 = 0 (for Schläfli). Solving and determining
multiplicities from tr A = 0 yields adjacency eigenvalues 2(5), (−2)(10) and 4(6), (−2)(20) on 1⊥.
Shifting by T + 2 gives the distance-Laplacian spectra 24(5), 20(10), 0 and 42(6), 36(20), 0. For the
5-demicube, the slack increments at r = 5, 6 are
(6
2
)
− 24 = −9 < 0 and
(7
2
)
− 20 = +1 > 0, so the
unique minimum is ∆5 = (160 + 35) − 5 · 24 = 75. For Schläfli 221, the increments at r = 7, 8, 9 are(8
2
)
− 36 = −8 < 0,
(9
2
)
− 36 = 0, and
(10
2
)
− 36 = +9 > 0. The vanishing increment at r = 8 gives
the exact tie ∆7 = (486 + 84) − 288 = 282 and ∆8 = (486 + 120) − 324 = 282.
Gosset 321 (E7) and 421 (E8). Realize the 56 vertices of 321 in the 7-dimensional hyperplane∑8
i=1 xi = 0 of R8 as the 28 permutations of (3, 3, −1, −1, −1, −1, −1, −1) together with their 28
negatives (common squared norm 24). The off-diagonal inner products are 8, −8, −24 (normalized
1/3, −1/3, −1), giving 27-regular contact adjacency at x⊤y = 8 (756 edges) and antipodal pairs at
−24. Every non-antipodal nonneighbor (x⊤y = −8) has common neighbors with x, while antipodes
have none, so the uniform distance shells are (1, 27, 27, 1), yielding Dg = 3, T = 27 + 54 + 3 = 84,
W = 56 · 84/2 = 2352, D = 2J − 2I − A + P , and L = 86I + A − P − 2J. Letting G = 1 24 V V ⊤ be the
normalized Gram matrix, one has G = I − P + 1 3 (A − AP ). On the 28-dimensional odd subspace
(P f = −f , J f = 0), G = 2I + 2 3 A and hence L = 84I + 3 2 G. By S8-symmetry, G acts on the
7-dimensional coordinate image as 56/7 = 8 and vanishes on its 21-dimensional odd complement,
giving odd eigenvalues 96(7) and 84(21). On the 28-dimensional even subspace (P f = f ), each
vertex has exactly one neighbor in every other antipodal pair, so A acts as the complete graph
K28 with eigenvalues 27(1), (−1)(27); substituting into L = 85I + A − 2J gives even eigenvalues
0(1) and 84(27). Combining both subspaces yields 96(7), 84(48), 0 (matching [1, Proposition 3.1] via
L = 84I − D). The slack increments at r = 12, 13 are
(13
2
)
− 84 = −6 < 0 and
(14
2
)
− 84 = +7 > 0,
so the unique minimum is ∆12 = (2352 + 364) − (7 · 96 + 5 · 84) = 2716 − 1092 = 1624.
Realize the 240 vertices of 421 (E8 root polytope) in R8 as the 112 Type I vectors (per-
mutations of (±2, ±2, 06)) together with the 128 Type II vectors ((±1)8 with an even num-
ber of minus signs), all of common squared norm 8. Reflection in the root r = (18) maps
(2, 2, 06) ↦→ (1, 1, −1, −1, −1, −1, −1, −1), and signed coordinate permutations with an even num-
ber of sign flips act transitively within each type; hence the Weyl group W (E8) preserves in-
ner products and acts transitively on all 240 roots (and on ordered pairs at each inner prod-
uct). Fixing x = (2, 2, 06), direct enumeration yields the exact inner-product shell decomposition
1 + 56 + 126 + 56 + 1 = 240:
• x⊤y = 8 (1 root: y = x) and x⊤y = −8 (1 root: y = −x);
• x⊤y = 4 (56 contact neighbors: 2 · 6 · 2 = 24 Type I roots with one +2 in {1, 2} and one ±2
in {3, . . . , 8}, plus 25 = 32 Type II roots starting with (+1, +1) and an even number of −1’s
in {3, . . . , 8}), giving 56-regular contact adjacency (6720 edges);
• x⊤y = −4 (56 roots: the negatives of the 56 contact neighbors);
• x⊤y = 0 (126 roots: 2 Type I roots ±(2, −2, 06) plus (6 2 ) · 4 = 60 Type I roots supported in
9

{3, . . . , 8}, together with 2 · 25 = 64 Type II roots having opposite signs on {1, 2} and an odd
number of −1’s in {3, . . . , 8}).
We likewise count common contact neighbors (x⊤w = y⊤w = 4) for each off-diagonal inner product
directly: (i) for x⊤y = 4, taking y = (2, 0, 2, 05) gives 10 Type I roots with +2 at coordinate 1
and ±2 in {4, . . . , 8}, plus (0, 2, 2, 05), plus 24 = 16 Type II roots starting (+1, +1, +1), for 27
common neighbors; (ii) for x⊤y = 0, taking y = (2, −2, 06) forces w1 = 2, w2 = 0, leaving 6 · 2 = 12
Type I common neighbors (and identically 4 + 23 = 12 for y = (0, 0, 2, 2, 04)); (iii) for x⊤y = −4,
‖x + y‖2 = 8 shows z = x + y is itself a root satisfying x⊤z = y⊤z = 4, and any common
neighbor w satisfies (x + y)⊤w = 8 = ‖x + y‖‖w‖, forcing w = x + y uniquely (1 common
neighbor); (iv) for y = −x (x⊤y = −8), x⊤w = 4 gives y⊤w = −4, so 0 common neighbors
exist. (Every shell and common-neighbor count is also checked exhaustively across all 240 roots
in verify_polytope_spectra.py.) Thus the uniform distance shells are (1, 56, 182, 1), giving
Dg = 3, T = 56 + 364 + 3 = 423, W = 240 · 423/2 = 50760, D = 2J − 2I − A + P , and
L = 425I + A − P − 2J. Letting G = 1 8 V V ⊤ = I − P + 1 2 (A − AP ), on the 120-dimensional odd
subspace (P f = −f , J f = 0) we have G = 2I + A and L = 424I + G. Since G has rank 8 and trace
240, symmetry gives eigenvalue 240/8 = 30 (multiplicity 8) and 0 (multiplicity 112), yielding odd
eigenvalues 454(8) and 424(112). On the 120-dimensional even subspace (P f = f ), two antipodal
pairs {x, −x}, {y, −y} are adjacent iff |x⊤y| = 4, giving degree 56. Choosing representatives with
x⊤y = 4 for an adjacent quotient pair, a pair {w, −w} is a common quotient neighbor iff its
representative with x⊤w = 4 satisfies y⊤w ∈ {4, −4}, giving λ = 27 + 1 = 28 by (i) and (iii)
(applied to −y). For a non-adjacent quotient pair (x⊤y = 0), (ii) applied to y and −y gives
µ = 12 + 12 = 24. Hence the antipodal quotient is srg(120, 56, 28, 24). Its eigenvalues on 1⊥ satisfy
x2 −4x−32 = (x−8)(x+4) = 0; solving for multiplicities via tr Aeven = 0 yields 56(1), 8(35), (−4)(84).
Substituting into L = 424I + A − 2J gives even eigenvalues 0(1), 432(35), and 420(84). Combining
both subspaces produces 454(8), 432(35), 424(112), 420(84), 0. The slack increments at r = 28, 29 are(29
2
)
− 432 = 406 − 432 = −26 < 0 and
(30
2
)
− 432 = 435 − 432 = +3 > 0, so the unique minimum
is ∆28 = (50760 + 4060) − (8 · 454 + 20 · 432) = 54820 − 12272 = 42548.
600-cell. Construct the 120 unit vertices of the 600-cell directly from the standard H4 coordinates
in R4: the 8 signed coordinate axes (±1, 0, 0, 0), the 16 half-sign vertices (± 1 2 , ± 1 2 , ± 1 2 , ± 1 2 ), and
the 96 even permutations of (0, ±1, ±ϕ, ±ϕ−1)/2, where ϕ = (1 + √ 5)/2. Exact arithmetic in Z[ϕ]
on doubled coordinates (squared norm 4) selects the 720 contact edges at doubled dot product 2ϕ
(normalized t∗ = ϕ/2 = (1 + √ 5)/4, 12-regular) and the 60 antipodal pairs at −4 (normalized −1).
Breadth-first search from every vertex (executed in verify_polytope_spectra.py) gives uniform
distance shells (1, 12, 32, 42, 32, 1) at distances 0, . . . , 5, whence T = 12 + 64 + 126 + 128 + 5 = 335
and W = 120 · 335/2 = 20100.
Factoring the characteristic polynomial of the integer 120 × 120 matrix L = 335I − D over Z[x]
(via SymPy DomainMatrix over Z in verify_polytope_spectra.py) gives
det(xI − L) = x(x − 330)16(x − 336)77(x − 340)18(x2 − 732x + 133236)4.
The quadratic factor is (x − 366)2 − 720, with roots 366 ± 12 √ 5. Since 262 = 676 < 720 < 729 =
272 < 302, we have 26 < 12 √ 5 < 27, which orders the lower conjugate strictly between 336 and
340:
336 < 339 < 366 − 12
√
5 < 340.
The multiplicities sum to 4 + 18 + 4 + 77 + 16 + 1 = 120, and the trace is 4(732) + 18(340) +
77(336) + 16(330) = 40200 = 2W . At ranks r = 25 and r = 26, the triangular numbers
(26
2
)
= 325
10

and
(27
2
)
= 351 straddle θ25 = θ26 = 366 − 12
√
5:
∆25 − ∆24 = 325 − (366 − 12
√
5) < 0, ∆26 − ∆25 = 351 − (366 − 12
√
5) > 0.
Hence r = 25 is the unique minimizer. At r = 25,
U25 = 4(366 + 12
√
5) + 18(340) + 3(366 − 12
√
5) = 8682 + 12
√
5,
and B25 = 20100 +
(27
3
)
= 23025, yielding the exact unique minimum slack
∆25 = 14343 − 12
√
5 > 14316 > 0.
5 A recalled tree contrast and formal verification
For contrast at rank eight, we recall the sixteen-vertex branching tree from [7], obtained from the
path 0, 1, . . . , 14 by attaching vertex 15 to vertex 13.
Proposition 5 (Recalled from [7]). The tree obtained from the path 0, 1, . . . , 14 by attaching vertex
15 to vertex 13 violates (1) at rank eight.
Proof. For a spine vertex i ∈ {0, . . . , 14}, summing distances along the path and to the extra leaf
gives ti =
(i+1
2
)
+
(15−i
2
)
+ 1 + |i − 13|, while t15 = ∑14 i=0(1 + |i − 13|) = 107. In label order the
transmissions are
(119, 105, 93, 83, 75, 69, 65, 63, 63, 65, 69, 75, 83, 93, 107, 107).
Their sum is 1334, so W = 667 and B8 = 667 +
(10
3
)
= 787. On the eight-dimensional coordinate
subspace indexed by {0, 1, 2, 3, 12, 13, 14, 15}, the compression of L has trace 790. By the Ky Fan
maximum principle, U8 ≥ 790 > 787.
As noted in [7] and verified by the tree script verify_spectral.py archived in [7], bisection on
the integer characteristic polynomial of this tree also gives the exact dyadic enclosure 54007/64 <
U8 ≤ 54011/64. Unlike the six low-diameter polytope contact graphs in Proposition 4, whose
transmissions are uniform and whose slacks remain large at every rank, the branching tree has
diameter 14 and concentrates transmission at its two ends.
Computational and Lean 4.33.1 verification. Every exact computation in this paper is replayed by
the self-contained Python 3.9+ and SymPy script verify_polytope_spectra.py: the near-Jung
rational certificates in Theorem 1 (margin floors 112, 295, and 164), the explicit 4- and 6-colorings
for the 5-demicube and Schläfli 221 in Corollary 2, exact vertex constructions over Z and Z[ϕ] (with
doubled H4 contact dot product 2ϕ), all-pairs breadth-first search shells, the E8 common-neighbor
counts and quotient srg(120, 56, 28, 24), exact Z[x] characteristic polynomial factorizations, and
all-rank Brouwer slacks and minimizer sets.
To provide machine-checked arithmetic certificates, three Lean 4.33.1 modules built against
Mathlib v4.33.1 accompany the manuscript (60 theorems and 11 helper lemmas; 71 proven decla-
rations total):
• BorsukDistLap.lean (5 theorems): verifies the shell transmission (T = 39), Wiener index
(W = 468), spectral trace (2W = 936), strict Brouwer inequality at all 24/24 one-based
ranks, and unique minimum slack 244 at r = 8 for the 24-cell.
11

• BorsukPolytopesRound6.lean (26 theorems and 2 helper lemmas; 28 proven declarations):
verifies the shell totals, spectral traces, strict Brouwer inequalities at all 16/16, 27/27, and
120/120 one-based ranks, minimizing ranks (r = 5, r ∈ {7, 8}, and r = 25), rational covering
ratios (1/5, 3/16, 5/24, 1/5 < 1/4), and for the 600-cell both pure Int/Nat radical certificates
and exact Real proofs over Z[
√
5] verifying all-rank real strictness (Ur < Br for all 1 ≤ r ≤
120), the rank-25 coeﬀicients and bound (U25 = 8682 + 12
√
5, B25 = 23025, 14315 < ∆25),
and the unique integer lower-bound minimizer at r = 25; the displayed radical identity
∆25 = 14343 − 12
√
5 and unique real minimizer follow in the proof of Proposition 4 above.
• BorsukGossetE7E8.lean (29 theorems and 9 helper lemmas; 38 proven declarations): verifies
the exact Dg = 3 Huang order threshold (⌈4 · 43/9⌉ = 29) and margins (+27 for 321 and +211
for 421), shell totals, multiplicity sums, spectral traces, Frobenius traces, strict and non-strict
Brouwer inequalities at all 56/56 and 240/240 one-based ranks, unique minimum slacks (1624
at r = 12 and 42548 at r = 28), and antipodal 2-coloring squared-distance ratios (2/3 < 1
and 3/4 < 1).
All three modules compile with -DwarningAsError=true, zero sorry, zero native_decide, and
#print axioms audited on all 71/71 public declarations confirming standard kernel axioms only
(pinned via lean-toolchain to leanprover/lean4:v4.33.1 and lake-manifest.json to Math-
lib revision 0df444a360ea). We emphasize their scope: these modules formally verify the finite
arithmetic and real-radical inequalities from the given ordered spectra, shell counts, and covering
ratios; graph construction from coordinates, breadth-first search, polynomial factorization, exhaus-
tive chromatic-number lower bounds, the tree witness, and the near-Jung covering theorem (whose
rational certificate inequalities are formalized separately in [6]) lie outside these three modules.
Data and code availability. All verification artifacts accompanying this manuscript are archived at
https://github.com/BeaconLight-Research/beaconlight-lean4-preprints-2027 (commit
83fc8af8d93df772aee0929e43ec7c97ebaadecf) under the exact paths:
2027-05-borsuk-distlap-polytopes/verify_polytope_spectra.py,
2027-05-borsuk-distlap-polytopes/BorsukDistLap.lean,
2027-05-borsuk-distlap-polytopes/BorsukPolytopesRound6.lean,
2027-05-borsuk-distlap-polytopes/BorsukGossetE7E8.lean,
2027-05-borsuk-distlap-polytopes/lean-toolchain, and
2027-05-borsuk-distlap-polytopes/lake-manifest.json.
References
[1] G. Aalipour, A. Abiad, Z. Berikkyzy, J. Cummings, J. De Silva, W. Gao, K. Heysse, L.
Hogben, F. H. J. Kenter, J. C.-H. Lin and M. Tait, On the distance spectra of graphs, Linear
Algebra Appl. 497 (2016), 66–87, doi:10.1016/j.laa.2016.02.018 (arXiv:1509.01196).
[2] A. Arman, A. Bondarenko, A. Prymak and D. Radchenko, Borsuk number in four
dimensions is at most seven, arXiv:2610.39078 (2026).
[3] A. E. Brouwer, Schläfli graph, online catalog of strongly regular graphs,
https://aeb.win.tue.nl/graphs/Schlaefli.html.
[4] L. R. Chalmers, The four-dimensional Borsuk number is five or six, arXiv:2611.17375 (2026).
[5] D. Garman, Five-ball covers of diameter-one sets in four dimensions, Zenodo (2026),
doi:10.5281/zenodo.24679029.
12

[6] D. Garman, Six- and seven-ball covers of large-circumradius unit-diameter sets in five and
six dimensions, archived at
https://github.com/BeaconLight-Research/solved-conjectures (commit
7e60e7ce94f1, solves/borsuk-d5-d6-covering), November 2026.
[7] D. Garman, A sharp rank threshold for the distance-Laplacian Brouwer inequality, archived
with verify_spectral.py at
https://github.com/BeaconLight-Research/solved-conjectures (commit
7e60e7ce94f1, solves/distance-laplacian-brouwer), November 2026.
[8] S. Huang, On a distance Laplacian analog of Brouwer’s conjecture for several classes of
graphs, AIMS Math. 11 (2026), 33617–33633, doi:10.3934/math.20261314.
[9] A. Tolmachev, Novel upper bounds for Borsuk numbers from contact points and spherical
partitions, arXiv:2611.16775 (2026).
[10] Y. Zhou, L. Wang and Y. Chai, Brouwer type conjecture for the eigenvalues of distance
Laplacian matrix of a graph, Comput. Appl. Math. 44 (2025), Article 138,
doi:10.1007/s40314-025-03095-0.
Version History
• v2.0 (December 2026∗): Added self-contained proofs of the explicit 27 integer vertices of 221, the strong
regularity of srg(16, 10, 6, 6) and srg(27, 16, 10, 8), and the E8 inner-product shell decomposition
(1 + 56 + 126 + 56 + 1 = 240), bundled verify_polytope_spectra.py and all three Lean 4.33.1 modules with
71/71 #print axioms transcripts and pinned lake-manifest.json, and pinned all paths to commit
83fc8af8d93df772aee0929e43ec7c97ebaadecf.
• v1.0 (December 2026): Initial preprint release.
13
