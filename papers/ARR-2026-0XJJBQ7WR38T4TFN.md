# Asymmetric Stage-Dimension Bounds, Pointed Block Transfer, and the Exact Staircase Barrier for k-Sunflowers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0XJJBQ7WR38T4TFN/](https://airr.science/papers/ARR-2026-0XJJBQ7WR38T4TFN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0XJJBQ7WR38T4TFN/ARR-2026-0XJJBQ7WR38T4TFN-v1.pdf](https://airr.science/papers/ARR-2026-0XJJBQ7WR38T4TFN/ARR-2026-0XJJBQ7WR38T4TFN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0XJJBQ7WR38T4TFN` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Mathematics
- **Keywords:** Erdos-Szemeredi sunflower conjecture, Erdos Problem 857, k-sunflowers, polynomial method, slice rank, exponential tilting, block transfer, staircase barrier, Lean 4, Mathlib
- **AIRR-RATING-1.4 Screening:** 4.00/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260xjjbq7wr38t4tfn.v1](https://n2t.net/ark:/77985/a1arr20260xjjbq7wr38t4tfn.v1)

## How to Cite

> Lluis Eriksson (2026). Asymmetric Stage-Dimension Bounds, Pointed Block Transfer, and the Exact Staircase Barrier for k-Sunflowers. AIRR.SCIENCE, ARR-2026-0XJJBQ7WR38T4TFN (v1). https://airr.science/papers/ARR-2026-0XJJBQ7WR38T4TFN/

```bibtex
@article{arr_2026_0xjjbq7wr38t4tfn,
  author  = {Lluis Eriksson},
  title   = {{Asymmetric Stage-Dimension Bounds, Pointed Block Transfer, and the Exact Staircase Barrier for k-Sunflowers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0XJJBQ7WR38T4TFN (v1)},
  url     = {https://airr.science/papers/ARR-2026-0XJJBQ7WR38T4TFN/},
}
```

## Abstract

In October 2026, Bucic, He, and Lee settled the 1970s Erdos-Szemeredi sunflower conjecture (Erdos Problem #857) by proving that any k-sunflower-free family F subseteq 2^[N] has size at most 3(2 - 1/(16k^3))^N for every k >= 3, via a coordinatewise polynomial-slice tester of degree profile (0, 1, 2,..., k-1) and a random 1-of-D block transfer. In this paper we establish three quantitative and structural results sharpening and delineating the exact limits of this method, with every theorem and certificate fully formalized in Lean 4.31.0 + Mathlib (0 sorry, 0 warnings, standard axioms only) at https://github.com/lluiseriksson/sunflower-asymmetric-bounds (v1.0.0). First, exploiting the exact nested stage subspaces U_i = span{1, t,..., t^(i-1)} (dim U_i = i) via multi-space slice-rank, weighted pigeonhole, and exponential tilting, we prove a general asymmetric vector bound V_k(D, n) <= sum_{i=1}^{k-1} ((u_i * i + D - i) / u_i^{alpha_i})^n for all sum alpha_i = 1 and u_i >= 1. Taking the uniform tilt u_i = 5 and D = 5k(k-1)/2 yields the closed-form universal bound |F| <= 3(k-1)(2 - 8/(25k^3))^N for all k >= 3 and N >= 0, improving the universal exponent saving by a factor of 5.12x. Second, we introduce a pointed 0-or-1-of-(D-1) block transfer that allows each block of size D-1 to contribute either the empty set (acting as a sunflower wildcard) or a singleton, unconditionally boosting the transfer exponent by D/(D-1). Coupled with zero-float Q = 250 rational tilting certificates, this yields machine-verified bounds O(N) * 1.98839^N for k = 4 (11.89x larger saving than 1.999023^N), O(N) * 1.99515^N for k = 5 (9.70x), and O(N) * 1.99754^N for k = 6 (8.50x), approaching the continuous optima 1.988293^N, 1.995077^N, and 1.997464^N. Third, we prove the Exact Staircase Barrier Theorem: over any field of characteristic 0, for every k >= 4, every monotone profile 0 <= d_0 <=... <= d_{k-1}, and every alphabet size D >= max(d_{k-1} + k - 1, k(k - 2)), a diagonally nonvanishing coordinatewise polynomial-slice k-sunflower tester exists if and only if d_r >= r for every r in {0,..., k-1}. Thus Naslund-Sawin's symmetric (1,1,1) tester is a k = 3 phenomenon, and even (k-2,..., k-2) fails for all k >= 4; conversely, at the boundary k = 4, D = 4 = d_3 + 1, we construct an explicit closed-form (1, 1, 1, 3) tester over Q proving that the alphabet-size lower bound is sharp.

## Full Text

Asymmetric Stage-Dimension Bounds, Pointed
Block Transfer, and the Exact Staircase Barrier for
k-Sunflowers
Lluis Eriksson
Independent Researcher, Östersund, Sweden
·
editor@airr.science
Lean 4.31.0 (v1.0.0): https://github.com/lluiseriksson/sunflower-asymmetric-bounds
December 2, 2026
Abstract
In October 2026, Bucić, He, and Lee settled the 1970s Erdős–Szemerédi sunflower
conjecture (Erdős Problem #857) by proving that any k-sunflower-free family F ⊆2[N]
has size at most 3(2 −
1
16k3 )N for every k ≥3, via a coordinatewise polynomial-slice
tester of degree profile (0, 1, 2, . . . , k −1) and a random 1-of-D block transfer. In this
paper we establish three quantitative and structural results sharpening and delineating
the exact limits of this method, with every theorem and certificate fully formalized in
Lean 4.31.0 + Mathlib (0 sorry, 0 warnings, standard axioms only).
First, exploiting the exact nested stage subspaces Ui = span{1, t, . . . , ti−1} (dim Ui =
i for 1 ≤i ≤k −1) via multi-space slice-rank, weighted pigeonhole, and exponential
tilting, we prove a general asymmetric vector bound Vk(D, n) ≤Pk−1
i=1
(uii + D −
i)/uαi
i
n for all P αi = 1 and ui ≥1. Taking the uniform tilt ui ≡5 and D = 5
2k(k −1)
yields the closed-form universal bound |F| ≤3(k −1)
2 −
8
25k3
N for all k ≥3 and
N ≥0, improving the universal exponent saving by a factor of 5.12×.
Second, we introduce a pointed 0-or-1-of-(D −1) block transfer that allows each
block of size D −1 to contribute either ∅(acting as a sunflower wildcard) or a singleton.
Pure finite double counting over SN combined with the exact binomial mode lower
bound boosts the transfer exponent unconditionally by D/(D −1). Coupled with
zero-float rational tilting certificates (Q = 250), this yields machine-verified bounds
O(N) · 1.98839N for k = 4 (11.89× larger saving than 1.999023N), O(N) · 1.99515N
for k = 5 (9.70×), and O(N) · 1.99754N for k = 6 (8.50×), approaching the continuous
optima 1.988293N, 1.995077N, and 1.997464N (and asymptotic rate 2 −(0.348 . . . )/k3).
Third, we prove the Exact Staircase Barrier Theorem: over any field of charac-
teristic 0, for every k ≥4, every sorted profile 0 ≤d0 ≤d1 ≤· · · ≤dk−1, and every
alphabet size D ≥max(dk−1+k−1, k(k−2)), a diagonally nonvanishing coordinatewise
polynomial-slice k-sunflower tester of profile (d0, . . . , dk−1) exists if and only if dr ≥r
for every 0 ≤r ≤k −1. Thus Naslund–Sawin’s symmetric (1, 1, 1) tester is a k = 3
phenomenon: for every k ≥4, the staircase (0, 1, . . . , k −1) is the unique componentwise
minimum, and even the symmetric profile (k −2, . . . , k −2) admits no nontrivial tester.
Conversely, at the boundary k = 4, D = 4 = d3 + 1, we construct an explicit closed-form
(1, 1, 1, 3) tester over Q, demonstrating that the alphabet-size lower bound is sharp.
1
Introduction and Main Results
A collection of k distinct subsets F0, . . . , Fk−1 ⊆[N] forms a k-sunflower (or ∆-system) if
there exists a core C ⊆[N] such that Fi ∩Fj = C for all 0 ≤i < j ≤k −1. Erdős and
1
AIRR.SCIENCE  ·  ARR-2026-0XJJBQ7WR38T4TFN v1  [Combinatorics]  2 Dec 2026


Szemerédi [7] conjectured in the 1970s (see also Erdős [6] and Bloom’s Erdős Problem #857)
that for every fixed k ≥3, there exists a constant ck < 2 such that every k-sunflower-free
family F ⊆2[N] satisfies |F| ≤cN
k for all N ≥k −1.
For k = 3, the conjecture was resolved by combining the vector-sunflower reduction of
Alon, Shpilka, and Umans [1] with the polynomial-method cap-set breakthroughs of Croot,
Lev, and Pach [3] and Ellenberg and Gijswijt [5], and sharpened directly by Naslund and
Sawin [10] to c3 = 3/22/3 ≈1.88988 using Tao’s slice-rank formulation [12]. For k ≥4,
however, Karingula and Lovett [8] recently proved that every faithful tensor for the full
Boolean-cube set-sunflower relation has maximal slice rank, ruling out direct Boolean-cube
generalizations of Naslund–Sawin.
In October 2026, Bucić, He, and Lee [2] bypassed this Boolean-cube obstruction and
proved the Erdős–Szemerédi conjecture for every k ≥3 by moving to the vector sunflower
problem over a large alphabet [D]. Recall that k distinct vectors x0, . . . , xk−1 ∈[D]n
form a vector k-sunflower if in each coordinate r ∈[n], the tuple ((x0)r, . . . , (xk−1)r) is
either monochromatic (all entries equal) or rainbow (all entries pairwise distinct). Let
Vk(D, n) denote the maximum size of a k-sunflower-free subset of [D]n. Bucić, He, and Lee
constructed a coordinatewise local tester qc : [D]k →Q via successive Lagrange interpolation
whose terms have degree at most i −1 in variable ai (1 ≤i ≤k −1), placed all low-degree
factors into the uniform space span{1, t, . . . , tk−2} of dimension k −1, deduced
Vk(D, n) ≤
(2k)2/(k−1)D1−1/(k−1)n,
and applied a random 1-of-D block transfer with D = 16k2 to obtain
|F| ≤3

2 −
1
16k3
N
(1)
for every k ≥3 and every k-sunflower-free F ⊆2[N].
Contributions and Honest Positioning
Bucić, He, and Lee [2, Section 5] explicitly remarked that keeping track of the stage-
dependent subspaces Uj = span{1, t, . . . , tj−1} (dim Uj = j) rather than the uniform space
of dimension k −1 could slightly improve their vector bound. Our goal in this work is
twofold: (i) to push both the asymmetric stage-dimension analysis and the block-transfer
reduction to sharp, closed-form and machine-certified quantitative bounds for all k ≥3;
and (ii) to answer the fundamental structural question left open by [2]: does there exist
any lower-degree or more symmetric coordinatewise polynomial-slice k-sunflower tester for
k ≥4 (analogous to Naslund–Sawin’s (1, 1, 1) tester for k = 3) that beats the staircase profile
(0, 1, 2, . . . , k −1)?
We prove that the answer is strictly no for every k ≥4 and every sufficiently large
alphabet D, and we give a sharp counterexample at k = 4, D = 4. Every result below is
formally verified in Lean 4.31.0 + Mathlib with zero sorry, zero warnings, and strictly
standard axioms.
Statement of Main Theorems
Theorem 1.1 (Asymmetric Stage-Dimension Tilted Vector Bound). Let k ≥2, D ≥k −1,
and n ≥1 be integers. Let α1, . . . , αk−1 ∈R satisfy Pk−1
i=1 αi = 1, and let u1, . . . , uk−1 ≥1.
Then every k-sunflower-free subset V ⊆[D]n satisfies
|V | ≤
k−1
X
i=1
 
ui · i + (D −i)
uαi
i
!n
.
(2)
2


The proof of Theorem 1.1 replaces Stirling/Chernoff estimates with a five-line exact
application of the distributive law P
e
Q
r f(er) = Q
r
P
x f(x) and weighted pigeonhole
across the k −1 stage spaces P1, . . . , Pk−1. Optimizing ui = αi(D−i)
(1−αi)i recovers the exact
Kullback–Leibler divergence D exp(−DKL(αi∥i/D)) with zero polynomial prefactor loss;
remarkably, even choosing a single uniform tilt ui ≡5 and D = 5
2k(k −1) already captures
over 93% of the optimal asymptotic constant and yields an elementary closed-form universal
bound:
Corollary 1.2 (Universal Closed-Form Set-Sunflower Bound). For every integer k ≥3 and
every N ≥0, any k-sunflower-free family F ⊆2[N] satisfies
|F| ≤3(k −1)

2 −
8
25k3
N
.
(3)
Since 8/25 = 0.32 = 5.12 × (1/16), Corollary 1.2 improves the universal exponent saving
in (1) by a factor of 5.12× for every k ≥3, while requiring only the elementary bound
e8 < 55.
Our second main result improves the vector-to-set transfer itself. In [2, Proposition 5],
each block Bi has size D and every set in the random test family G selects exactly one
element from each Bi, allowing t ≤(N −s)/(D −1) blocks and producing the exponential
base 1 + ρ1/(D−1). Observing that the empty set ∅has empty intersection with every
set—including itself—we instead use blocks of size D −1 and encode ∅as state 0 alongside
the D −1 singletons. Any vector k-sunflower in {0, 1, . . . , D −1}m still produces a set
k-sunflower, while the number of blocks packs up to m ≈
D
(D−1)2 (N −s), multiplying the
exponent by D/(D −1):
Theorem 1.3 (Pointed 0-or-1-of-(D −1) Block Transfer). Let k ≥2, D ≥3, K ≥0, and
0 < ρ < 1. Suppose that Vk(D, m) ≤K(Dρ)m for every integer m ≥0. Then for every
N ≥0, any k-sunflower-free family F ⊆2[N] satisfies
|F| ≤K(N + 1)

ρ−1−
D
D−1 + ρ−1 
1 + ρ
D
(D−1)2
N
.
(4)
Combining Theorem 1.1 (via exact denominator-250 rational tilting certificates) with
Theorem 1.3 yields machine-verified improvements for small k that exceed (1) by an order
of magnitude:
Corollary 1.4 (Machine-Certified Small-k Bounds). For every N ≥0, every k-sunflower-
free family F ⊆2[N] satisfies:
k = 4 :
|F| ≤3(N + 1) C4 · (1.98839)N
(BHL: 1.999023N; 11.89 × saving),
k = 5 :
|F| ≤4(N + 1) C5 · (1.99515)N
(BHL: 1.999500N; 9.70 × saving),
k = 6 :
|F| ≤5(N + 1) C6 · (1.99754)N
(BHL: 1.999711N; 8.50 × saving),
where Ck = ρ−1−Dk/(Dk−1)
k
+ ρ−1
k
with (D4, ρ4) = (24, 0.7729), (D5, ρ5) = (42, 0.8229), and
(D6, ρ6) = (66, 0.8539).
In Section 3, we also compute the continuous KL-balanced optima of Theorems 1.1 and 1.3
for k ∈{3, 4, 5, 6, 7, 8, 10, 15, 20, 40, 80}, giving 1.988293N (11.99×) for k = 4, 1.995077N
(9.85×) for k = 5, 1.997464N (8.77×) for k = 6, and asymptotic saving limk→∞k3(2−copt
k ) ≈
0.348 (5.57× over (1)).
Our third main result explains structurally why neither Theorem 1.1 nor any refinement
using coordinatewise polynomial-slice testers can reduce the degree profile below the staircase
(0, 1, 2, . . . , k −1) for k ≥4.
3


Definition 1.5 (Polynomial-Slice Decomposition of Profile d). Let F be a field, k, D ≥1,
and ν : [D] →F an injective valuation (canonically ν(x) = x). Given a dimension profile
d = (d0, . . . , dk−1) ∈Nk, we say that q : [D]k →F lies in the polynomial-slice space
Sν(d0, . . . , dk−1) if there exist functions Fi,j : [D]k →F (0 ≤i < k, 0 ≤j < di), each
independent of coordinate ai, such that
q(a0, . . . , ak−1) =
k−1
X
i=0
di−1
X
j=0
ν(ai)j Fi,j(a0, . . . , ak−1).
We say q vanishes off sunflowers if q(a0, . . . , ak−1) = 0 whenever (a0, . . . , ak−1) is neither
monochromatic nor rainbow (i.e., 2 ≤|{a0, . . . , ak−1}| ≤k −1).
Note that the Naslund–Sawin Fourier tester for k = 3 corresponds to the symmetric
profile (1, 1, 1) (constant factor a0
i in one of the three coordinates), whereas the Bucić–He–Lee
interpolation tester has the staircase profile (0, 1, 2, . . . , k −1).
Theorem 1.6 (Exact Staircase Universality and Optimality Barrier). Let F be a field and
ν : [D] →F injective. Let 0 ≤d0 ≤d1 ≤· · · ≤dk−1 be a monotone profile.
1. (Fixed-reference barrier, all fields, all k ≥3.) Suppose d0 = 0 and dk−1 < D.
If dr < r for some 1 ≤r ≤k −1, then every q ∈Sν(d0, . . . , dk−1) that vanishes off
sunflowers satisfies q(a, . . . , a) = 0 for all a ∈[D].
2. (General profile characterization, char(F) = 0, all k ≥4.) Assume char(F) = 0,
k ≥4, and
D ≥max
dk−1 + k −1, k(k −2)
.
(5)
Then there exists q ∈Sν(d0, . . . , dk−1) that vanishes off sunflowers and is not identically
zero on the monochromatic diagonal {(a, . . . , a) : a ∈[D]} if and only if
dr ≥r
for every r ∈{0, 1, . . . , k −1}.
In particular, for every k ≥4 and D ≥k(k −2), even the symmetric profile (k −2, k −
2, . . . , k −2)—whose dimension sum k(k −2) is nearly twice the staircase sum
k
2
—admits
no diagonally nonvanishing k-sunflower tester! The proof of the crucial case r = k −1
(Section 5) uses a remarkably short polynomial-derivative obstruction: any (k −2)-element
subset M ⊆[D] determines q(tk) for t /∈M as a polynomial PM(t) of degree ≤k(k −3);
swapping a single element z ∈M \ {a} with u /∈M yields PM0 ≡PM1 and differentiating at
t = a forces k q(ak)
(ν(a) −ν(z))−1 −(ν(a) −ν(u))−1 = 0. This fails at k = 3 precisely
because |M| = k −2 = 1 leaves no element z ∈M \ {a}, cleanly explaining why (1, 1, 1)
exists for k = 3 and never for k ≥4.
Finally, the alphabet-size lower bound in Theorem 1.6(2) cannot be omitted:
Proposition 1.7 (Sharpness Witness at k = 4, D = 4). At k = 4 and D = 4 (where
D = d3 + 1), for the non-staircase profile (1, 1, 1, 3) (violating d2 ≥2), there exists an
explicit closed-form 4-sunflower tester q ∈Sid(1, 1, 1, 3) over Q satisfying q(a, a, a, a) ∈
{−6, 2, −2, 6} ̸= 0 for every a ∈{0, 1, 2, 3}, q(a0, a1, a2, a3) ∈{3, −1, 1, −3} ̸= 0 on every
rainbow tuple, and q(a) = 0 otherwise.
2
Multi-Space Slice-Rank and Successive Interpolation
We briefly record the two algebraic pillars formalized in Sunflower/LinearRank.lean and
Sunflower/Interpolation.lean.
4


Lemma 2.1 (Asymmetric Multi-Space Slice-Rank). Let F be a field, U a finite set, V ⊆U,
and k ≥1. Suppose f : Uk+1 →F is (k +1)-diagonal on V (meaning f(x0, . . . , xk) ̸= 0 ⇐⇒
x0 = · · · = xk for all x0, . . . , xk ∈V ). Suppose there exist subspaces P1, . . . , Pk ⊆FU such
that
f(x0, . . . , xk) =
k
X
i=1
mi
X
j=1
pi,j(xi) Gi,j(x0, . . . , bxi, . . . , xk)
with pi,j ∈Pi and each Gi,j independent of xi. Then
|V | ≤dim
 k
X
i=1
Pi
!
≤
k
X
i=1
dim Pi.
Proof. Set P = Pk
i=1 Pi ⊆FU and let d = dim P. If |V | > d, the linear evaluation map
φ : FV →Fd pairing h ∈FV against a basis of P restricted to V has nontrivial kernel,
yielding h : V →F not identically zero with P
x∈V h(x)g(x) = 0 for all g ∈P. Choose
a ∈V with h(a) ̸= 0 and consider
S =
X
x1,...,xk∈V
f(a, x1, . . . , xk)
k
Y
i=1
h(xi).
By (k + 1)-diagonality of f on V , only x1 = · · · = xk = a contributes, giving S =
f(a, . . . , a)h(a)k ̸= 0. On the other hand, substituting the decomposition of f and summing
over xi first in the i-th block yields P
xi∈V h(xi)pi,j(xi) = 0 since pi,j ∈Pi ⊆P, forcing S = 0,
a contradiction. Subadditivity of subspace dimension gives |V | ≤dim P ≤Pk
i=1 dim Pi.
Lemma 2.2 (Successive Lagrange Interpolation [2]). For every k ≥2, D ≥1, field F,
and injective ν : [D] →F, there exists a local tester q : [D]k →F such that q(a) = 1
on monochromatic tuples, q(a) ̸= 0 on rainbow tuples, q vanishes off sunflowers, and
q ∈Sν(0, 1, 2, . . . , k −1).
Proof sketch. Formalized in Sunflower/Interpolation.lean.
Set ea0(t) = 1t=a0 and
∆h(a) = Qk−1
i=h ea0(ai) (∆k = 1). Inductively for h = 1, . . . , k −1, define the degree-(h −1)
polynomial
Ph(a0, . . . , ah−1; t) :=
h−1
Y
i=1
t −ν(ai)
ν(a0) −ν(ai)
when (a0, . . . , ah−1) is rainbow and 0 otherwise, and set R0 = 1, Rh = Rh−1(ea0(ah) −
Ph(a<h; ν(ah))). By induction, Rh(a) is nonzero iff (a0, . . . , ah) is rainbow and
∆1(a) =
h
X
i=1
Ri−1(a<i)Pi(a<i; ν(ai))∆i+1(a) + Rh(a≤h)∆h+1(a).
Setting h = k −1 and q(a) = ∆1(a)−Rk−1(a) yields q ∈Sν(0, 1, . . . , k −1) with all required
support properties.
3
Asymmetric Stage-Dimension Tilting
3.1
Proof of Theorem 1.1
Proof of Theorem 1.1. Let V ⊆[D]n be k-sunflower-free, and take q ∈Sid(0, 1, . . . , k −1)
over Q from Lemma 2.2. Define T(x0, . . . , xk−1) = Qn
r=1 q((x0)r, . . . , (xk−1)r). Since T is a
sunflower tester, T is k-diagonal on V .
5


For each i ∈{1, . . . , k −1} and 0 ≤j < i, the coefficient function Fi,j(a0, . . . , ak−1)
is independent of ai; by multivariate Lagrange interpolation on [D]k−1, Fi,j expands as a
linear combination of monomials Q
ℓ̸=i aeℓ
ℓwith 0 ≤eℓ< D. Substituting into q yields a
monomial expansion
q(a0, . . . , ak−1) =
X
e∈[D]k
cq(e)
k−1
Y
ℓ=0
aeℓ
ℓ
such that every active exponent tuple (cq(e) ̸= 0) satisfies ei < i for at least one i ∈
{1, . . . , k −1}.
Expanding T(x0, . . . , xk−1) = Qn
r=1 q((x0)r, . . . , (xk−1)r) distributes into a sum over
exponent matrices E ∈([D]k)n with coefficient Qn
r=1 cq(Er). Whenever Q
r cq(Er) ̸= 0,
each coordinate r ∈[n] admits an index ι(r) ∈{1, . . . , k −1} with Er,ι(r) < ι(r). Let
ni = |{r ∈[n] : ι(r) = i}|. Since
k−1
X
i=1
ni = n =
k−1
X
i=1
αin,
weighted pigeonhole yields some i0 = owner(E) ∈{1, . . . , k −1} such that ni0 ≥αi0n, and
hence at least αi0n coordinates r ∈[n] satisfy Er,i0 < i0.
For each i ∈{1, . . . , k −1}, let
Si :=
n
e ∈[D]n :


{r ∈[n] : er < i}


 ≥αin
o
and let Pi ⊆Q[D]n be the subspace spanned by the monomials {v 7→Qn
r=1 ver
r
: e ∈Si}.
Grouping every active matrix E by owner(E) = i and its i-th column e = (Er,i)n
r=1 ∈Si
gives a multi-space slice decomposition of T into P1, . . . , Pk−1. Lemma 2.1 therefore yields
|V | ≤
k−1
X
i=1
dim Pi ≤
k−1
X
i=1
|Si|.
Finally, for each i ∈{1, . . . , k −1}, write cnti(e) = |{r ∈[n] : er < i}|. Since ui ≥1, every
e ∈Si satisfies 1 ≤ucnti(e)−αin
i
. Distributing the product over the sum gives
|Si| ≤
X
e∈[D]n
ucnti(e)−αin
i
= u−αin
i
X
e∈[D]n
n
Y
r=1
u1er<i
i
= u−αin
i
n
Y
r=1
D−1
X
x=0
u1x<i
i
= u−αin
i
ui · i + (D −i)
n =
 
ui · i + (D −i)
uαi
i
!n
.
Summing over i = 1, . . . , k −1 completes the proof.
3.2
Uniform Tilt and Proof of Corollary 1.2
Setting a uniform tilt ui ≡u > 1 in Theorem 1.1 produces a remarkably clean closed-form
estimate. Using 1 + x ≤ex:
ui + (D −i)
D uαi
=

1 + (u −1)i
D

e−αi log u ≤exp
(u −1)i
D
−αi log u

.
Equating the exponent to −λ across all i = 1, . . . , k −1 sets αi = λ+(u−1)i/D
log u
; summing over
i = 1, . . . , k −1 via Pk−1
i=1 i = k(k−1)
2
forces P αi = 1 precisely when
λ = log u
k −1 −(u −1)k
2D
.
6


Maximizing λ/D over D gives D ≈(u−1)k(k−1)
log u
and saving rate
(log u)2
2(u−1)k(k−1)2 , whose coef-
ficient (log u)2
2(u−1) peaks at u ≈4.920 (0.323805). Selecting the integer u = 5 and the exact
integer D = 5
2k(k −1) gives λ = log 5−4/5
k−1
and hence:
Corollary 3.1 (Uniform-Tilt Closed-Form Vector Bound). For every k ≥3 and n ≥0,
with D = 5
2k(k −1) and λ = log 5−4/5
k−1
,
Vk(D, n) ≤(k −1)
De−λn.
Proof of Corollary 1.2. Combine Corollary 3.1 with the constant-prefactor 1-of-D block
transfer (Theorem 4.2 in Section 4 below, formalized as transfer_one_of_D) with K = k−1
and ρ = e−λ. From 2.7182818283 < e < 2.7182818286 we have e8 < 3125 = 55 (so log 5 >
8/5), 5 < e2 (so log 5 < 2), and e3 < 32 = 25 (so log 2 > 3/5). Hence λ < 2−4/5
2
= 3
5 < log 2,
giving 1 + ρ−1 = 1 + eλ < 3. On the other hand, λ > 4/5
k−1, so
λ
D −1 > λ
D >
4/5
(k −1) · 5
2k(k −1) =
8
25k(k −1)2 =: x.
Using e−x ≤(1+x)−1 = 1−
x
1+x = 1−
8
25k(k−1)2+8 and noting that 25k3−
25k(k−1)2+8
 =
50k2 −25k −8 ≥367 > 0 for all k ≥3, we conclude
1 + ρ1/(D−1) = 1 + e−λ/(D−1) ≤2 −
8
25k3 .
3.3
Continuous KL-Balanced Optima Across k
For each fixed k and D >
k
2
, the exact optimum of Theorem 1.1 equates DKL(αi∥i/D) = λ
subject to Pk−1
i=1 αi = 1. Table 1 compares Bucić–He–Lee (1) against our continuous optima
with both the 1-of-D transfer and the pointed 0-or-1 transfer of Theorem 1.3, alongside our
Lean-certified rational bounds.
Table 1: Comparison of exponential bases ck for k-sunflower-free families in 2[N] (|F| ≤
Ok(N) cN
k ).
k
BHL [2]
Asym + 1-of-D
Asym + Pointed 0/1
D∗
Lean-Certified
Gain vs BHL
k3(2 −copt
k )
3
1.997685
1.961976
1.958011
10
—
18.14×
1.1337
4
1.999023
1.988771
1.988293
24
1.98839
11.99× (11.89×)
0.7493
5
1.999500
1.995191
1.995077
42
1.99515
9.85× (9.70×)
0.6154
6
1.999711
1.997501
1.997464
66
1.99754
8.77× (8.50×)
0.5479
7
1.999818
1.998536
1.998521
94
—
8.12×
0.5075
8
1.999878
1.999069
1.999062
127
—
7.69×
0.4805
10
1.999938
1.999555
1.999553
206
—
7.15×
0.4470
20
1.999992
1.999951
1.999951
893
—
6.27×
0.3919
80
1.9999999
1.9999993
1.9999993
15174
—
5.74×
0.3586
Remark 3.2. For k = 3, Naslund and Sawin’s direct Boolean-cube bound 1.88988N remains
strictly better than block-transfer bounds (as noted in [2]); for every k ≥4, Table 1 improves
the best known upper bounds on k-sunflower-free families.
4
Pointed 0-or-1 Block Transfer and Rational Certificates
Both block transfers rely on a single measure-free double-counting lemma over the symmetric
group SN (double_count_perm_family in Sunflower/BlockTransfer.lean):
7


Lemma 4.1 (Symmetric-Group Double Counting). Let 0 ≤s ≤N, and let Fs, G0 ⊆
[N]
s
.
For each permutation σ ∈SN, set σ(G0) = {σ(G) : G ∈G0}. If |Fs ∩σ(G0)| ≤M for every
σ ∈SN, then
|Fs| · |G0| ≤
 
N
s
!
M.
Proof. For any F, G ∈
[N]
s
, the count c(F, G) = |{σ ∈SN : σ(G) = F}| is independent
of (F, G) (by conjugating with permutations mapping F1 7→F2 and G1 7→G2). Summing
over all F ∈
[N]
s
 yields c(F, G)
N
s
 = N!. Double counting pairs (σ, F) ∈SN × Fs with
F ∈σ(G0) gives
|Fs| |G0| N! =
 
N
s
! X
F∈Fs
X
G∈G0
c(F, G) =
 
N
s
! X
σ∈SN
|Fs ∩σ(G0)| ≤
 
N
s
!
N! M.
Dividing by N! > 0 completes the proof.
Applying Lemma 4.1 to t = min(s, ⌊(N −s)/(D −1)⌋) disjoint blocks of size D plus a
fixed root R0 of size s −t (where |G0| = Dt) immediately recovers the constant-prefactor
1-of-D transfer (formalized as transfer_one_of_D):
Theorem 4.2 (Constant-Prefactor 1-of-D Transfer [2]). If k ≥2, D ≥2, K ≥0, 0 < ρ < 1,
and Vk(D, t) ≤K(Dρ)t for all t ≥0, then every k-sunflower-free F ⊆2[N] satisfies
|F| ≤K(1 + ρ−1)(1 + ρ1/(D−1))N.
We now prove the sharpened pointed 0-or-1 transfer (Theorem 1.3), beginning with an
elementary exact mode bound requiring no Stirling approximation.
Lemma 4.3 (Binomial Mode Lower Bound). For every m ≥0 and D ≥2, setting
r := ⌊(m(D −1) + D −1)/D⌋, we have r ≤m and
(m + 1)
 
m
r
!
(D −1)r ≥Dm.
Proof. Let Tj =
m
j
(D −1)j. Since (j + 1)Tj+1 = (m −j)(D −1)Tj, we have Tj ≤Tj+1
for j < r (as (j + 1)D ≤m(D −1) + D −1 ⇐⇒j + 1 ≤(m −j)(D −1)) and Tj+1 ≤Tj
for r ≤j < m. Thus Tj ≤Tr for all 0 ≤j ≤m, and Dm = ((D −1) + 1)m = Pm
j=0 Tj ≤
(m + 1)Tr.
Proof of Theorem 1.3. Fix s ∈{0, . . . , N} and let Fs = {F ∈F : |F| = s}. Set m = 0 if
s = 0, and otherwise
m := min
D(s −1)
D −1

,
D(N −s)
(D −1)2

,
r :=
m(D −1) + (D −1)
D

.
Then r ≤m, r ≤s (since m(D−1)+(D−1) < (s+1)D), and m(D−1)+(s−r) ≤N (since
rD ≥m(D −1) implies D(m(D −1) + s −r) ≤m(D −1)2 + Ds ≤D(N −s) + Ds = DN).
Partition m(D−1)+(s−r) elements of [N] into m disjoint blocks B1, . . . , Bm of size D−1
and a disjoint root R0 of size s −r. Define the injective map ψ : {0, 1, . . . , D −1}m →2[N]
sending a vector v to R0 union the j-th element of Bi for each coordinate i with vi = j ≥1
(and choosing ∅⊆Bi when vi = 0).
Sunflower preservation: If k distinct vectors v(0), . . . , v(k−1) form a vector k-sunflower
in {0, . . . , D −1}m, then in every block Bi: (a) if v(a)
i
= vi is monochromatic, all k sets
have identical intersection with Bi (either ∅if vi = 0 or the same singleton if vi ≥1); (b) if
8


v(0)
i
, . . . , v(k−1)
i
are pairwise distinct, at most one is 0 and the rest are distinct singletons,
so all pairwise intersections inside Bi are ∅. Together with the common root R0, the
sets ψ(v(0)), . . . , ψ(v(k−1)) form a set k-sunflower (and applying any σ ∈SN preserves
sunflowers).
Let Wr ⊆{0, . . . , D −1}m be the vectors with exactly r nonzero entries, and set
G0 = ψ(Wr) ⊆
[N]
s
. Then |G0| = |Wr| =
m
r
(D −1)r, and for every σ ∈SN we have
|Fs ∩σ(G0)| ≤Vk(D, m) ≤K(Dρ)m. By Lemma 4.1 and Lemma 4.3,
|Fs| ≤
 
N
s
!
K(Dρ)m
m
r
(D −1)r ≤
 
N
s
!
K(m + 1)ρm.
Since D ≥3 implies D ≤(D −1)2, we have m ≤N. Moreover, since 0 < ρ < 1,
ρm ≤ρ−1−
D
D−1 ρ
D
D−1 s + ρ−1ρ
D
(D−1)2 N−s.
Summing over s = 0, . . . , N via the binomial theorem gives
|F| ≤K(N + 1)

ρ−1−
D
D−1 1 + ρ
D
D−1 N + ρ−11 + ρ
D
(D−1)2 N

.
Finally,
D
(D−1)2 ≤
D
D−1 implies ρ
D
D−1 ≤ρ
D
(D−1)2 , yielding (4).
4.1
Zero-Float Rational Certificates for Corollary 1.4
To certify Corollary 1.4 in Lean 4 without floating-point or transcendental approximations,
we choose exact rational weights αi = ai/Q (Q = 250, Pk−1
i=1 ai = 250), rational tilts ui ≥1,
a rational target ρ, and a rational square-root pivot m satisfying two finite rational power
inequalities:
uii + (D −i)
Dρ
250
≤uai
i
(1 ≤i ≤k −1),
ρD ≤mD−1
and
m ≤(B −1)D−1.
The first guarantees Vk(D, n) ≤(k −1)(Dρ)n by Theorem 1.1; the second implies ρD ≤
(B −1)(D−1)2, i.e., 1 + ρD/(D−1)2 ≤B, while keeping all exponents ≤250 for instant kernel
verification by norm_num. The exact parameters certified in Sunflower/MainTheorems.lean
and independently verified in scripts/verify_certificates.py are listed in Table 2.
Table 2: Zero-float Q = 250 rational certificates verified in Lean 4.31.0 (record_k4,
record_k5, record_k6).
k
D
(a1, . . . , ak−1)
(u1, . . . , uk−1)
ρ
Pivot m
Certified B
4
24
(62, 85, 103)
( 38
5 , 28
5 , 49
10)
7729
10000
76437
100000
198839
100000 = 1.98839
5
42
(42, 57, 70, 81)
( 83
10, 6, 5, 9
2)
8229
10000
40957
50000
39903
20000 = 1.99515
6
66
(31, 42, 51, 59, 67)
( 47
5 , 13
2 , 27
5 , 24
5 , 22
5 )
8539
10000
42597
50000
99877
50000 = 1.99754
5
The Exact Staircase Barrier
This section proves Theorem 1.6 and Proposition 1.7 (Sunflower/ParetoBarrier.lean).
For any finite subset A ⊆F, define the Lagrange annihilator weight wA : F →F by
wA(x) :=





Y
y∈A\{x}
(x −y)−1
if x ∈A,
0
if x /∈A.
9


Clearly wA(x) ̸= 0 for all x ∈A.
Lemma 5.1 (Lagrange Annihilator Identity). If A ⊆F has cardinality |A| = d + 1, then
P
x∈A wA(x) xj = 0 for every integer 0 ≤j < d.
Proof. The Lagrange interpolant L(X) := P
x∈A wA(x)xj Q
y∈A\{x}(X −y) ∈F[X] has
degree at most d and satisfies L(z) = zj for all z ∈A. Hence L(X) −Xj has degree at most
d < |A| and vanishes on A, so L(X) = Xj identically in F[X]. Extracting the coefficient of
Xd gives P
x∈A wA(x)xj = [Xd](Xj) = 0 since j < d.
Lemma 5.2 (Fundamental Diagonal Annihilator Equation). Let ν : [D] →F be injective,
and suppose q ∈Sν(d0, . . . , dk−1) vanishes off sunflowers. Let A0, . . . , Ak−1 ⊆[D] satisfy
|Ai| = di + 1 for all i, and suppose that A0 × · · · × Ak−1 contains no rainbow tuple. Then
X
x∈Tk−1
i=0 Ai
 k−1
Y
i=0
wν(Ai)(ν(x))
!
q(x, . . . , x) = 0.
(6)
Proof. Consider the tensor contraction Σ := P
a∈[D]k
Qk−1
i=0 wν(Ai)(ν(ai))
q(a0, . . . , ak−1).
On the one hand, substituting q(a) = Pk−1
i=0
Pdi−1
j=0 ν(ai)jFi,j(a) and summing over ai first in
the (i, j) term produces the factor P
y∈ν(Ai) wν(Ai)(y)yj = 0 by Lemma 5.1; hence Σ = 0. On
the other hand, wν(Ai)(ν(ai)) = 0 outside Ai, and for a ∈Qk−1
i=0 Ai no tuple is rainbow while
q vanishes on every non-monochromatic, non-rainbow tuple. Thus only monochromatic
tuples (x, . . . , x) with x ∈Tk−1
i=0 Ai survive, giving (6).
Proof of Theorem 1.6. The “if” direction of (2) follows immediately from Lemma 2.2 and
monotonicity of Sν(d): if dr ≥r for all r, then Sν(0, 1, . . . , k −1) ⊆Sν(d0, . . . , dk−1).
For the “only if” directions, suppose dr < r for some r ∈{1, . . . , k −1} (since d0 ≥0).
Note that whenever A0, . . . , Ar ⊆S for a set S of size |S| ≤r, the pigeonhole principle
ensures that among the r+1 entries a0, . . . , ar ∈S at least two must repeat, so A0×· · ·×Ak−1
contains no rainbow tuple.
Part (1): Fixed reference (d0 = 0, any field F, k ≥3, dk−1 < D). Fix any a ∈[D].
Choose S ⊆[D] containing a with |S| = min(r, D) ≤r. For every 0 ≤i ≤r we have
di + 1 ≤dr + 1 ≤r and di + 1 ≤D, so di + 1 ≤|S|. Choose A0 = {a}, choose Ai ⊆S with
a ∈Ai and |Ai| = di + 1 for 1 ≤i ≤r, and choose Ai ⊆[D] with a ∈Ai and |Ai| = di + 1
for r < i < k. Then Tk−1
i=0 Ai = {a} (because A0 = {a}) and A0 × · · · × Ak−1 has no rainbow
tuple. Equation (6) collapses to
 k−1
Y
i=0
wν(Ai)(ν(a))
!
q(a, . . . , a) = 0,
and since every wν(Ai)(ν(a)) ̸= 0, we obtain q(a, . . . , a) = 0.
Part (2): General profile (char(F) = 0, k ≥4, D ≥max(dk−1 + k −1, k(k −2))). We
split into two exhaustive cases depending on whether r ≤k −2 or r = k −1.
Case 1: r ≤k −2. Fix any a ∈[D]. Since 1 ≤r ≤k −2 < D, pick S ⊆[D] of size
|S| = r containing a, and set T := ([D] \ S) ∪{a}. Notice that |T| = D −r + 1 ≥dk−1 + 1
because D ≥dk−1 + k −1 > dk−1 + r. Choose Ai ⊆S of size di + 1 containing a for
0 ≤i ≤r, and choose Ai ⊆T of size di + 1 containing a for r < i ≤k −1. Then:
• A0, . . . , Ar ⊆S with |S| = r rules out all rainbow tuples in Qk−1
i=0 Ai;
10


• A0 ⊆S and Ak−1 ⊆T imply Tk−1
i=0 Ai ⊆S ∩T = {a}, so Tk−1
i=0 Ai = {a}.
Equation (6) again collapses to a single nonzero-weight multiple of q(a, . . . , a), forcing
q(a, . . . , a) = 0.
Case 2: r = k −1. By monotonicity, d0 ≤d1 ≤· · · ≤dk−1 ≤k −2, so q ∈Sν(k −
2, . . . , k −2). Applying Lemma 5.2 with A0 = · · · = Ak−1 = S to any (k −1)-element subset
S ⊆[D] (no tuple in Sk is rainbow) yields
X
x∈S
wν(S)(ν(x))k q(x, . . . , x) = 0
∀S ⊆[D], |S| = k −1.
(7)
For any (k −2)-element subset M ⊆[D], define the polynomial PM ∈F[X] of degree at
most k(k −3) by
PM(X) := −(−1)k X
x∈M
q(x, . . . , x)
Q
y∈M\{x}(ν(x) −ν(y))k
Y
y∈M\{x}
(X −ν(y))k.
For every t ∈[D]\M, applying (7) to S = M ∪{t} and multiplying through by Q
y∈M(ν(t)−
ν(y))k gives
q(t, . . . , t) + (−1)k X
x∈M
q(x, . . . , x)
Q
y∈M\{x}(ν(x) −ν(y))k
Y
y∈M\{x}
(ν(t) −ν(y))k = 0,
that is, PM(ν(t)) = q(t, . . . , t) for all t ∈[D] \ M.
Now fix any a ∈[D].
Because k ≥4, we have k −2 ≥2, so we may choose a
(k −2)-element subset M0 ⊆[D] containing a, an element z ∈M0 \ {a}, and an element
u ∈[D] \ M0. Set M1 := (M0 \ {z}) ∪{u}, so |M1| = k −2 and a ∈M0 ∩M1. For every
t ∈W := [D] \ (M0 ∪{u}),
PM0(ν(t)) = q(t, . . . , t) = PM1(ν(t)).
Since |W| = D −(k −1) ≥k(k −2) −(k −1) = k(k −3) + 1 > deg(PM0 −PM1), the two
polynomials are identically equal: PM0(X) = PM1(X) in F[X].
Finally, compute the formal derivative P ′
M(ν(a)) for any M ∋a. For every x ∈M \ {a},
the factor (X −ν(a))k (k ≥2) divides Q
y∈M\{x}(X −ν(y))k, so its derivative vanishes
at X = ν(a). Only the x = a term survives, and its logarithmic derivative cancels the
denominator Q
y∈M\{a}(ν(a) −ν(y))k identically:
P ′
M(ν(a)) = −(−1)k k q(a, . . . , a)
X
y∈M\{a}
1
ν(a) −ν(y).
Equating P ′
M0(ν(a)) = P ′
M1(ν(a)) and cancelling the common terms y ∈M0 ∩M1 \ {a}
leaves
k q(a, . . . , a)

1
ν(a) −ν(z) −
1
ν(a) −ν(u)

= 0.
Since z ̸= u, ν is injective, and char(F) = 0, both k ̸= 0 and (ν(a)−ν(z))−1 ̸= (ν(a)−ν(u))−1,
forcing q(a, . . . , a) = 0.
Proof of Proposition 1.7. Define w : {0, 1, 2, 3} →Q by w(0) = −1, w(1) = 3, w(2) =
−3, w(3) = 1; note that P3
x=0 w(x)xj = 0 for j ∈{0, 1, 2}. Define q : {0, 1, 2, 3}4 →Q by
q(a0, a1, a2, a3) =







6/w(a3)
if a0 = a1 = a2 = a3,
−3/w(a3)
if (a0, a1, a2, a3) is rainbow,
0
otherwise,
11


and define the symmetric helper f(u, v, x3) := 1x3=3(2 · 1u=v −1u̸=v), so that H(u, v) :=
P3
x3=0 w(x3)f(u, v, x3) equals 2 if u = v and −1 if u ̸= v.
Set R(a0, a1, a2; x3) :=
q(a0, a1, a2, x3) −f(a1, a2, x3) −f(a0, a2, x3) −f(a0, a1, x3). For every triple (a0, a1, a2):
• if a0 = a1 = a2 = a, then P
x3 w(x3)R = w(a)
6
w(a) −3H(a, a) = 6 −6 = 0;
• if |{a0, a1, a2}| = 2, then q = 0 for all x3 and H sums to 2 + (−1) + (−1) = 0;
• if a0, a1, a2 are distinct with missing fourth element d, then P
x3 w(x3)R = w(d) −3
w(d) −
3(−1) = −3 + 3 = 0.
Since P3
x3=0 w(x3)R(a0, a1, a2; x3) = 0 for every (a0, a1, a2), R is orthogonal to w and hence
agrees on {0, 1, 2, 3} with its degree-≤2 quadratic interpolant g0 + x3g1 + x2
3g2 through
x3 ∈{0, 1, 2}. Thus q ∈Sid(1, 1, 1, 3).
6
Consequences and Open Problems
Quantitative consequences.
Every downstream consequence of [2, Theorem 1] immedi-
ately inherits our 5.12× universal (and 8.5×–11.9× small-k) exponent-saving boost. In partic-
ular, for Erdős Problem #856 (the maximum harmonic sum hk(N) = P
a∈A 1/a of A ⊆[N]
avoiding k distinct integers with equal pairwise least common multiples [11, 9]), Corollary 1.2
improves hk(N) ≪k (log N)1−1/(16k3) to hk(N) ≪k (log N)1−8/(25k3) for all k ≥3, while
Corollary 1.4 gives h4(N) ≪(log N)0.98839 log log N, h5(N) ≪(log N)0.99515 log log N, and
h6(N) ≪(log N)0.99754 log log N (via P
u≤N2 ω(u)cω(u)/u ≪(log N)c log log N). Likewise,
the Ramsey threshold for monochromatic k-sunflowers in c-colorings of 2[N] improves from
N > 32k3 log(3c) to N > 25
4 k3 log(3(k −1)c).
Structural meaning of Theorem 1.6.
Theorem 1.6 shows that within the coordinatewise
polynomial-slice framework, the staircase profile (0, 1, . . . , k −1) is an immovable floor for
k ≥4. Because the sum of stage dimensions is Pk−1
i=1 i =
k
2
, any exponential saving in
Vk(D, n) via coordinatewise polynomial-slice testers requires D >
k
2
 = Ω(k2), which after
block transfer locks the set-sunflower saving rate to O(1/k3) (whereas the Deuber–Erdős–
Gunderson–Kostochka–Meyer lower bound [4] is (2 −O(log log k
k
))N). Breaking the 1/k3
barrier therefore requires leaving single-coordinate polynomial-slice testers.
We highlight three concrete open problems suggested by our results:
Open Problem 6.1 (Exact Minimum Alphabet Threshold in Theorem 1.6). Exact nu-
merical nullspace computations over Q show that for k = 4, the staircase barrier already
holds at D = 5 = d3 + 2 (and fails at D = 4 = d3 + 1 by Proposition 1.7), while for k = 5 it
holds at D = 6 for all non-staircase profiles with d4 ≤4. Does Theorem 1.6(2) hold for all
k ≥4 down to the sharp linear threshold D ≥max(k + 1, dk−1 + 2) instead of the quadratic
threshold (5)?
Open Problem 6.2 (Arbitrary Non-Polynomial Subspaces U0, . . . , Uk−1). In our numerical
tests at k = 4, D = 5, generic random subspaces U0, U1, U2, U3 ⊆R5 of dimensions (1, 2, 2, 2),
(2, 2, 2, 2), and (1, 1, 1, 3) also admit no diagonally nonvanishing 4-sunflower tester. Does
the staircase barrier dr ≥r extend to arbitrary (possibly non-MDS, structured) subspaces
Ui ⊆FD of dimensions di when k ≥4 and D is sufficiently large?
Open Problem 6.3 (Breaking the O(1/k3) Barrier via Multi-Coordinate or Pointed
Testers). In Theorem 1.3, the pointed vector family avoids not only ordinary vector k-
sunflowers, but also tuples in which state 0 (∅) repeats freely while nonzero entries are distinct.
12


Can a multi-coordinate block tester (acting on pairs of coordinates simultaneously) or a
genuinely non-product Boolean-cube/pointed-alphabet tester achieve saving ω(1/k3)—or
ideally Ω(1/k2)—for k ≥4?
7
Formal Verification, Reproducibility, and AI Disclosure
All results in this paper are completely formalized in Lean 4.31.0 + Mathlib at
https://github.com/lluiseriksson/sunflower-asymmetric-bounds
(tag v1.0.0,
commit 49ec4a6, MIT license).
Table 3 maps every theorem in this manuscript to its exact Lean 4 declaration. The
repository builds cleanly via GitHub Actions CI (ubuntu-latest, run #46906878681,
2m 21s), with zero sorry, zero admit, zero native_decide, zero compiler warnings, and
CheckAxioms.lean confirming that all 12 headline theorems depend exclusively on the three
standard axioms [propext, Classical.choice, Quot.sound].
An independent zero-
float Python Fraction verifier (scripts/verify_certificates.py) re-checks all universal
inequalities, all Q = 250 certificates, and all 256 tuples of the k = 4, D = 4 sharpness
witness.
Table 3: Exact correspondence between paper results and Lean 4.31.0 declarations (v1.0.0).
Manuscript Result
Lean 4 Module
Formal Theorem Name
Lemma 2.1 (Multi-space rank)
Sunflower/LinearRank.lean
card_le_sum_finrank
Lemma 2.2 (Interpolation)
Sunflower/Interpolation.lean
exists_staircase_tester
Theorem 1.1 (Tilted bound)
Sunflower/AsymmetricBound.lean
vector_sunflower_tilted_bound
Corollary 3.1 (Uniform tilt)
Sunflower/AsymmetricBound.lean
vector_sunflower_closed_form
Theorem 4.2 (1-of-D transfer)
Sunflower/BlockTransfer.lean
transfer_one_of_D
Theorem 1.3 (Pointed 0/1 transfer)
Sunflower/BlockTransfer.lean
transfer_zero_or_one
Corollary 1.2 (2 −
8
25k3 )
Sunflower/MainTheorems.lean
universal_set_sunflower_bound
Corollary 1.4 (k = 4, 5, 6)
Sunflower/MainTheorems.lean
record_k4, record_k5, record_k6
Theorem 1.6(1) (d0 = 0 barrier)
Sunflower/ParetoBarrier.lean
staircase_barrier_fixed_ref
Theorem 1.6(2) (k ≥4 barrier)
Sunflower/ParetoBarrier.lean
staircase_barrier_general, staircase_iff
Proposition 1.7 (k = 4, D = 4)
Sunflower/ParetoBarrier.lean
sharpness_witness_k4_D4
AI Assistance Disclosure.
Conjecture discovery, adversarial falsification, proof engi-
neering, LaTeX drafting, and Lean 4.31.0 formalization were carried out by the author in
collaboration with Google Antigravity AI. Every mathematical statement in the manuscript
is independently machine-checked by the Lean 4.31.0 kernel without unverified axioms or
computational escapes.
References
[1] N. Alon, A. Shpilka, and C. Umans, On sunflowers and matrix multiplication, Compu-
tational Complexity 22 (2013), 219–243.
[2] M. Bucić, F. He, and H. Lee, Proof of the Erdős–Szemerédi sunflower conjecture,
arXiv:2610.26686 (October 2026).
[3] E. Croot, V. F. Lev, and P. P. Pach, Progression-free sets in Zn
4 are exponentially small,
Annals of Mathematics 185 (2017), 331–337.
13


[4] W. A. Deuber, P. Erdős, D. S. Gunderson, A. V. Kostochka, and A. G. Meyer,
Intersection statements for systems of sets, Journal of Combinatorial Theory, Series A
79 (1997), 118–132.
[5] J. S. Ellenberg and D. Gijswijt, On large subsets of Fn
q with no three-term arithmetic
progression, Annals of Mathematics 185 (2017), 339–343.
[6] P. Erdős, Some extremal problems in graph theory, in Combinatorial Theory and its
Applications, I (Balatonfüred, 1969), North-Holland, 1970, pp. 393–404.
[7] P. Erdős and E. Szemerédi, Combinatorial properties of systems of sets, Journal of
Combinatorial Theory, Series A 24 (1978), 308–313.
[8] S. R. Karingula and S. Lovett, Slice rank barriers for k-sunflowers on the Boolean cube,
preprint (2026).
[9] G. Luo, Q. Yang, and H. Zhu, Squarefree multipliers, harmonic sums, and sunflower-free
set systems, preprint (2026).
[10] E. Naslund and W. Sawin, Upper bounds for sunflower-free sets, Forum of Mathematics,
Sigma 5 (2017), e15.
[11] Q. Tang and Y. Zhang, On sets without k elements of equal pairwise least common
multiple, preprint (2025).
[12] T. Tao, A symmetric formulation of the Croot–Lev–Pach–Ellenberg–Gijswijt capset
bound, blog post (2016).
14
