# Uniform Dimension-Free Root-of-Unity Komlos Bounds and Sharp All-Block-Dimension Euclidean Discrepancy via Brunn-Minkowski Fiber Lifts and Ball-Beta Hellinger Monotonicity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-60WTENCYA59E2A0T/](https://airr.science/papers/ARR-2026-60WTENCYA59E2A0T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-60WTENCYA59E2A0T/ARR-2026-60WTENCYA59E2A0T-v1.pdf](https://airr.science/papers/ARR-2026-60WTENCYA59E2A0T/ARR-2026-60WTENCYA59E2A0T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-60WTENCYA59E2A0T` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Functional Analysis, Convex Geometry
- **Keywords:** Komlos conjecture, complex discrepancy, root-of-unity discrepancy, Brunn-Minkowski inequality, epigraph lift, Hellinger affinity, vector balancing, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202660wtencya59e2a0t.v1](https://n2t.net/ark:/77985/a1arr202660wtencya59e2a0t.v1)

## How to Cite

> Lluis Eriksson (2026). Uniform Dimension-Free Root-of-Unity Komlos Bounds and Sharp All-Block-Dimension Euclidean Discrepancy via Brunn-Minkowski Fiber Lifts and Ball-Beta Hellinger Monotonicity. AIRR.SCIENCE, ARR-2026-60WTENCYA59E2A0T (v1). https://airr.science/papers/ARR-2026-60WTENCYA59E2A0T/

```bibtex
@article{arr_2026_60wtencya59e2a0t,
  author  = {Lluis Eriksson},
  title   = {{Uniform Dimension-Free Root-of-Unity Komlos Bounds and Sharp All-Block-Dimension Euclidean Discrepancy via Brunn-Minkowski Fiber Lifts and Ball-Beta Hellinger Monotonicity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-60WTENCYA59E2A0T (v1)},
  url     = {https://airr.science/papers/ARR-2026-60WTENCYA59E2A0T/},
}
```

## Abstract

We resolve the Komlos conjecture for q-th root-of-unity discrepancy Udisc_q(C) across all integers q >= 2 -- including odd q >= 3, where -1 is not in mu_q and real-sign methods do not apply -- and establish sharp all-block-dimension Euclidean l_infty^m(l_2^k) Komlos bounds. First, we introduce a Brunn-Minkowski k-dimensional fiber epigraph lift equipped with auxiliary radial weight k h^{k-1} dh, which propagates pointwise translation-loss contraction across arbitrary non-symmetric finite color sets S subset Omega subset R^k whenever the average shift overlap exceeds ((k+1)/k) alpha(Omega,S)^{1/k}. Applying this lift to balanced triples {1, exp(+-2 pi i a/q)} subset mu_q (a = floor((q+2)/3)) inside zero-barycenter inverted triangles at scale R = 9/2, and certifying the convex-avoidance ratio alpha(Omega_q, S) via an exhaustive, zero-float exact-Q 3D/4D branch-and-bound over all triples of separating half-planes (4,690 nodes for q=3 certifying alpha <= 355/1000; 3,962 nodes uniformly across all odd q >= 3 certifying alpha <= 41/100 < 4/9), we obtain the first dimension-free bounds for odd roots of unity: Udisc_{3r}(C) <= 254/5 = 50.8 (<= 51.87 via 1-line Jensen) and uniform sup_{q>=2} Udisc_q(C) <= 146, resolving Open Problem 2 of Guillen and Kobzar (arXiv:2609.15071). Second, for all-block-dimension Euclidean vector balancing l_infty^m(l_2^k), equipping each block with the k-ball Dirichlet ground-state density and a three-line Plancherel-Bernoulli Hellinger estimate yields the self-contained analytic bound K_{l_infty^m(l_2^k)} <= 6 j_{k/2-1,1}/sqrt(k) ~ 3 sqrt(k), sharpened by the z-shifted epigraph lift to 2.855 sqrt(k) (2.40x sharper than coordinate splitting 6.839 sqrt(k)), certifying K_{l_infty^m(l_2^4)} <= 11.05. Third, for polynomial ball-Beta densities q_k^{(2)}(w) proportional to (1-|w|^2)^2 on B_1^k (I_dir = 2(k+4)), we derive exact closed-form Hellinger affinities for k=2,3 and prove H_2(delta) >= exp(-3 delta^2/2) and H_3(delta) >= exp(-7 delta^2/4) on [0,1] via an Archimedes-tight degree-6 Bernstein certificate and a one-line degree-8 factorization, certifying complex Komlos cdisc(C) <= K_{l_infty^m(l_2^2)} <= 239/25 = 9.56 (<= 9.52 at 50-dps, beating both Guillen-Kobzar 92 sqrt(2) and real coordinate splitting sqrt(2) C_24 = 9.6716) and K_{l_infty^m(l_2^3)} <= 207/20 = 10.35. Dual-verified by an AST-audited zero-float certifier (SHA-256 310e24c99fae1151), 50-digit arithmetic, 8/8 pytest, and 12 standalone Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool).

## Full Text

AIRR.SCIENCE · ARR-2026-60WTENCYA59E2A0T v1 [Combinatorics] 13 Dec 2026

Uniform Dimension-Free Root-of-Unity Komlós
Bounds
and Sharp All-Block-Dimension Euclidean
Discrepancy via
Brunn–Minkowski Fiber Lifts and Ball-Beta Hellinger
Monotonicity
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026

Abstract
We resolve the Komlós conjecture for q-th root-of-unity discrepancy Udiscq (C) across
all integers q ≥ 2—including odd q ≥ 3, where −1 ∈
/ µq and real-sign methods do not
k
apply—and establish sharp all-block-dimension Euclidean ℓm
∞ (ℓ2 ) Komlós bounds. First, we
introduce a Brunn–Minkowski k-dimensional fiber epigraph lift equipped with auxiliary radial
weight khk−1 dh, which propagates pointwise translation-loss contraction across arbitrary
non-symmetric finite color sets S ⊂ Ω ⊂ Rk whenever the average shift overlap exceeds
k+1
1/k
. Applying this lift to balanced triples {1, e±2πia/q } ⊂ µq (a = ⌊(q + 2)/3⌋)
k α(Ω, S)
inside zero-barycenter inverted triangles at scale R = 9/2, and certifying the convex-avoidance
ratio α(Ωq , S) via an exhaustive, zero-float exact-Q 3D/4D branch-and-bound over all triples
of separating half-planes (4,690 nodes for q = 3 certifying α ≤ 355/1000; 3,962 nodes
uniformly across all odd q ≥ 3 certifying α ≤ 41/100 < 4/9), we obtain the first dimensionfree bounds for odd roots of unity:
Udisc3r (C) ≤

254
= 50.8
5

(≤ 51.87 via 1-line Jensen),

sup sup

sup

Udiscq (C) ≤ 146,

q≥2 m,n≥1 C∈C(m,n)

resolving Open Problem 2 of Guillen and Kobzar (arXiv:2609.15071). Second, for all-blockk
dimension Euclidean vector balancing √
ℓm
single-block vectors and
∞ (ℓ2 ), where orthonormal
√
real coordinate splitting already imply k ≤ Kℓm
6.839
k,
equipping
each block with
≤
k
∞ (ℓ2 )
the k-ball Dirichlet ground-state density and a three-line Plancherel–Bernoulli√Hellinger
√
estimate yields the completely self-contained analytic bound Kℓm
/ k ∼ 3 k,
k ≤ 6j k
∞ (ℓ2 )
2 −1,1
sharpened by the z-shifted epigraph lift to
j k −1,1
√
2
√
Kℓm
∼ 2.873 k
k ≤ 5.746
∞ (ℓ2 )
k

√
(2.855 k with z-shift),

improving the asymptotic prefactor by 2.40× over real coordinate splitting and certifying
m
4 ≤ 11.05 (quaternionic H
Kℓm
, vs. 13.678). Third, for the polynomial ball-Beta densities
∞ (ℓ2 )
(2)

qk (w) ∝ (1 − |w|2 )2 1|w|<1 (Idir = 2(k + 4)), we derive exact closed-form Hellinger affinities
2
2
for k = 2, 3 and prove H2 (δ) ≥ e−3δ /2 and H3 (δ) ≥ e−7δ /4 on [0, 1] via an Archimedes-tight
degree-6 Bernstein certificate and a one-line degree-8 factorization. Together with weighted
Cauchy–Schwarz Hellinger overlap and a universal six-line Tilted–Jensen inequality, this
2 ≤ 239/25 = 9.56 (≤ 9.52 at 50-dps)—the first direct complex bound to beat
certifies Kℓm
∞ (ℓ2 )
√
√
real coordinate splitting ( 2 C24 ≈ 9.6716) as well as Guillen–Kobzar’s 92 2 ≈ 130.11—and

1


3 ≤ 207/20 = 10.35 (vs. 11.845). All rational certificates are verified by an AST-audited
Kℓm
∞ (ℓ2 )
zero-float Python script, independent 50-digit arithmetic, an 8-test adversarial suite, and
12 standalone Init-only Lean 4.36.0 theorems with zero sorryAx, zero Classical.choice,
and zero Lean.ofReduceBool.

1

Introduction

√
The classic Komlós conjecture, recently proved by Guo, Fang, and Lu [6] with C ≤ 3 2π ≈ 7.52,
states that for every real matrix A ∈ A(m, n) ⊂ Rm×n with columns of Euclidean norm at most
1, there exist signs ε ∈ {−1, 1}n such that ∥Aε∥∞ ≤ C. Building on the convex epigraph lifting
framework of Banaszczyk [2] and Guo–Fang–Lu [6] and the cosine-transform Fourier comparison
of Akbas and Sra [1] (C ≤ 6.9013), Eriksson [4] introduced the z-shifted fiber-weighted epigraph
lift to sharpen the real Komlós constant to C24 ≤ 6.83885.
In parallel, Guillen and Kobzar [5] initiated the study of the complex Komlós problem and
its root-of-unity discretizations. Let C(m, n) denote the set of complex matrices C ∈ Cm×n
with columns of ℓ2 norm at most 1, let T = {z ∈ C : |z| = 1}, and for any integer q ≥ 2 let
µq := {1, e2πi/q , . . . , e2πi(q−1)/q } be the group of q-th roots of unity. Define the complex and q-th
root-of-unity discrepancies
cdisc(C) := minn ∥Cz∥∞ ,
z∈T

Udiscq (C) := min n ∥Cz∥∞ .
z∈(µq )

√
Using a Burkholder Bellman-function method, Guillen and Kobzar [5] proved cdisc(C) ≤ 92 2 ≈
130.1076 and posed as Open Problem 2 [5, Section 1.3] the Komlós problem for Udiscq (C).
For even q = 2r, {−1, +1} ⊆ µ2r , so splitting C ∈ Cm×n into its 2m real and√imaginary rows
immediately yields the coordinate-splitting baseline cdisc(C) ≤ Udisc2r (C) ≤ 2 C24 ≈ 9.6716.
By contrast, for every odd q ≥ 3 (starting with the cube roots of unity µ3 = {1, ω, ω 2 }), we
have −1 ∈
/ µq : real-sign Komlós theorems do not apply at all (not even to real matrices, since
Re(µ3 ) = {1, −1/2} is asymmetric), and no finite dimension-free bound on Udiscq (C) for odd
q ≥ 3 was previously known.
More generally, for any block dimension k ≥ 1, let Bk (m, n) denote the set of m-block
P
2 1/2 ≤ 1, and define the all-block-dimension
tuples v1 , . . . , vn ∈ (Rk )m with ∥vj ∥2 = ( m
i=1 ∥vj,i ∥2 )
Euclidean Komlós constant
Kℓm
k := sup
∞ (ℓ )
2

sup

min

max

m,n≥1 v1 ,...,vn ∈Bk (m,n) ε∈{−1,1}n 1≤i≤m

n
X

εj vj,i .

j=1

2

Here k = 1 is C24 , k = 2 governs complex Komlós matrices under real signs (so cdisc(C) ≤
Udisc2r (C) ≤ Kℓm
2 ), k = 3 is 3D Euclidean balancing, and k = 4 is quaternionic balancing
∞ (ℓ2 )
√
√
m
over H . Coordinate splitting gives Kℓm
k C24 ≈ 6.839 k (9.6716 for k = 2, 11.845 for
(ℓk2 ) ≤
∞
√
k = 3, √
13.678 for k = 4), paying a k penalty because the ℓ∞ box [−L, L]k inscribes a ball of
radius k L.

1.1

Main Results

Our two core methodological contributions—the Brunn–Minkowski k-dimensional fiber lift with
exact-Q 4D branch-and-bound avoidance certification, and ball-geometry Hellinger monotonicity
on B1k —yield the certified bounds summarized in Table 1.
Theorem 1.1 (Brunn–Minkowski
k-Dimensional Fiber Epigraph Lift). Let Ω ⊂ Rk be a bounded
R
open convex set with barycenter Ω s ds = 0 and volume VΩ = volk (Ω) > 0. Let S ⊂ Ω be a finite
target set, and let
n vol (J)

α(Ω, S) := sup

k

VΩ

: J ⊂ Ω open, convex, J ∩ S = ∅
2

o


Problem / Quantity

Prior Best / Baseline

Exact-Q Cert

50-dps / Comparison

Cube roots Udisc3r (C) (r ≥ 1)
No finite bound
All roots supq≥2 Udiscq (C) (incl. odd) No finite bound
√
All-k Kℓm
6.839 k (split)
k (k ≥ 1)
∞ (ℓ )

≤ 254/5 = 50.8
≤ 51.87 (1-line Jensen)
≤ 146 (BnB 3,962 nodes) Uniform in q, m, n
√
√
≤ 6 j k −1,1 / k (analytic) ≤ 2.855 k (2.40× sharper)

Quaternionic Hm , Kℓm
4
∞ (ℓ )

≤ 221/20 = 11.05

≤ 10.95 (Plancherel J12 )

≤ 207/20 = 10.35

≤ 10.285 (Beta p = 2)

Complex cdisc(C) ≤ Kℓm
2
∞ (ℓ )

130.11 [5] / 9.6716 (split) ≤ 239/25 = 9.56

≤ 9.52 (beats splitting)

Even roots Udisc2r (C) (r ≥ 1)

9.6716 (split via C24 )

2

2

2C24 ≈ 13.678
√
3C24 ≈ 11.845

2

3D Euclidean Kℓm
3
∞ (ℓ )
2

2

≤ 239/25 = 9.56

≤ 9.52

Table 1: Summary of certified√discrepancy bounds compared with prior literature and the real
coordinate-splitting baseline k C24 (C24 ≤ 6.83885 [4]).
be its maximum convex avoidance ratio. Let KR⊂ Rd be a bounded open convex set supporting
an even log-concave probability density p with K p| log p| < ∞. Assume u1 , . . . , un : Rk → Rd
are linear maps such that for every j ∈ {1, . . . , n},
Op,Ω (uj ) :=

1
VΩ2

Z Z
Ω Ω

1 − dTV (p, p(· − uj (s1 − s2 ))) ds1 ds2 ≥


Then there exist s1 , . . . , sn ∈ S such that

k+1
α(Ω, S)1/k .
k

(1)

j=1 uj (sj ) ∈ K.

Pn

Theorem 1.2 (First Dimension-Free Odd and Uniform All-q Root-of-Unity Komlós Bounds).
For every integer q ≥ 2, every m, n ≥ 1, and every complex Komlós matrix C ∈ C(m, n):
1. (Even q) If 2 | q, then Udiscq (C) ≤ 239/25 = 9.56 (≤ 9.52 at 50-dps).
2. (Multiples of 3, including cube roots µ3 ) On the centered inverted equilateral triangle
−T9/2 = conv(− 92 µ3 ), an exact-Q 3D branch-and-bound (4,690 nodes) certifies α(−T9/2 , µ3 ) ≤
355/1000 (within 0.0039 of the corner triangle 256/729 ≈ 0.35117), giving threshold
θ3 ≤ 894/1000 < 1 and, for every 3 | q,
Udiscq (C) ≤ Udisc3 (C) ≤

254
= 50.8
5

(≤ 51.87 via 1-line Jensen–Plancherel).

3. (Uniform bound for all integers q ≥ 2, including all odd q ≥ 3) For every odd q ≥ 3, setting
901
a = ⌊(q+2)/3⌋ places 2πa/q ∈ [2π/3, 6π/7] and cq := − cos(2πa/q) ∈ [ 12 , cos( π7 )] ⊂ [ 12 , 1000
].
On the zero-barycenter inverted triangle Ωq at scale R = 9/2, an exact-Q 4D branch-andbound (3,962 nodes) certifies α(Ωq , {1, e±2πia/q }) ≤ 41/100 < 4/9 uniformly across all
c ∈ [1/2, 901/1000] (within 0.0043 of the AM–GM trapezoid 1 − 4b21 ≈ 0.40578), yielding
sup sup

sup

q≥2 m,n≥1 C∈C(m,n)

Udiscq (C) ≤ 146.

Theorem 1.3 (Sharp All-k Plancherel–Bernoulli Euclidean Komlós Bound). For every block
dimension k ≥ 1, let jν,1 be the first positive zero of the Bessel function Jν with ν = k2 − 1. While
√
orthonormal single-block vectors and real coordinate splitting already imply k ≤ Kℓm
k ≤
∞ (ℓ2 )
√
6.839 k, ball-Dirichlet ground states yield the completely self-contained analytic bound
j k −1,1
√
2
√
Kℓm
≤
6
∼ 3 k,
k
∞ (ℓ2 )
k
√
sharpened via exact Hellinger integration to γPH j k −1,1 / k with γPH = 5.745992 . . . < 5.746
2
√
(z)
(and γPH < 5.710 with the z-shifted lift at a = 1/50, giving (2.855 + o(1)) k, a 2.40× asymptotic
3


prefactor improvement over coordinate splitting). Zero-float rational certification (with 50-digit
values in parentheses) yields
979
= 9.79 (9.715),
100
221
= 11.05 (10.95).
Kℓm
4 ≤
∞ (ℓ2 )
20
Kℓm
2 ≤
∞ (ℓ )

Kℓm
3 ≤
∞ (ℓ )

2

2

209
= 10.45 (10.365),
20

Theorem 1.4 (Exact Ball-Beta p = 2 Complex and 3D Euclidean Komlós Bounds). Using the
(2)
log-concave polynomial ball-Beta densities qk (w) ∝ (1 − |w|2 )2 1|w|<1 on B1k with the z-shifted
epigraph lift (a = 1/50) and weighted Cauchy–Schwarz Hellinger overlap:
1. For every complex Komlós matrix C ∈ C(m, n) and every even q = 2r ≥ 2,
cdisc(C) ≤ Udisc2r (C) ≤

min

ε∈{−1,1}n

∥Cε∥∞

≤ Kℓm
2 ≤
∞ (ℓ )
2

239
= 9.56
25

(≤ 9.52 at 50-dps),

√
improving
on
both
Guillen–Kobzar’s
92
2 ≈ 130.11 and the real coordinate-splitting baseline
√
2 C24 ≈ 9.6716.
2. For every 3D Euclidean Komlós system v1 , . . . , vn ∈ B3 (m, n),
Kℓm
3 ≤
∞ (ℓ )
2

207
= 10.35
20

(≤ 10.285 at 50-dps; vs. 11.845 splitting).

3. The universal six-line Tilted–Jensen overlap bound (Lemma 2.1) with uniform lift (a = 0)
independently certifies Kℓm
2 ≤ 971/100 = 9.71 (≤ 9.65 at 50-dps).
∞ (ℓ )
2

⊤
Remark 1.5. For real matrices A ∈ A(m, n), note that the rank-1
p covariance Σ = εε
(where ∥Aε∥∞ √
≤ C24 ) immediately gives Gdisc(A) ≤ E|g| ∥Aε∥∞ = 2/π C24 ≈ 5.46, already
improving on 2 Vdisc2 (A) and Guillen–Kobzar’s Gdisc(A) ≤ 92; accordingly we focus on
genuinely complex,
higher-block-k, and odd root-of-unity discrepancies where real-sign reductions
√
fail or lose a k factor.

2

Analytic Hellinger and Overlap Lemmas

R√
For two probability densitiesR p, p̃ on Rd , let H(p, p̃) :=
p p̃ be their Hellinger affinity and
dTV (p, p̃) = 12 ∥p − p̃∥1 = 1 − min(p, p̃) their total-variation distance.

2.1

Weighted Cauchy–Schwarz Hellinger and Universal Six-Line Tilted–
Jensen Bounds

Lemma 2.1 (Weighted Hellinger Overlap and Universal Six-Line Tilted–Jensen). Let p = m
i=1 qi
Nm
Qm
d
k
i
and p̃ = i=1 q̃i be product probability densities on R = i=1 R , with coordinate affinities
Q
Hi := H(qi , q̃i ) > 0 and global affinity H := m
i=1 Hi . For any w1 , w2 > 0:
N

1. (Exact Weighted Cauchy–Schwarz Hellinger Overlap)
Z

min(w1 p, w2 p̃) ≥ ΦWH (w1 , w2 , H) :=

q

1
w1 + w2 − (w1 + w2 )2 − 4w1 w2 H 2 . (2)
2

Moreover, ΦWH (w1 , w2 , H) is monotonically non-decreasing in each of w1 > 0, w2 > 0,
and H ∈ [0, 1].
4


2. (Universal Six-Line Tilted–Jensen Overlap) Assume each pair (qi , q̃i ) is symmetric under an
P
involution swapping qi and q̃i , and Hi ≥ e−xi with m
i=1 xi ≤ S. Writing κ := log(w1 /w2 ),
Z

min(w1 p, w2 p̃) ≥

√

w1 w2 e

−S

1q 2
exp −
κ + 8(eS − 1) .
2


(3)

Proof. Part 1. Since min(a, b) = 12 (a + b − |a − b|), Cauchy–Schwarz gives
Z

|w1 p − w2 p̃|

2

=
≤

Z √

p

Z √

p

| w1 p −

( w1 p −

2
p
√
w2 p̃| · ( w1 p + w2 p̃)
2

w2 p̃)

Z √

( w1 p +

p

w2 p̃)2


= (w1 + w2 )2 − 4w1 w2 H 2 ,
yielding (2). Monotonicity in H ∈ [0, 1] is immediate; for w1 , writing D := (w1 + w2 )2 − 4w1 w2 H 2 ,
we have ∂w1 ΦWH = 12 (1 − (w1 + w2 (1 − 2H 2 ))/D) ≥ 0 because D2 − (w1 + w2 (1 − 2H 2 ))2 =
4w22 H 2 (1 − H 2 ) ≥ 0 (and symmetrically for w2 ).
√
N
Pm
Part 2. Set dQi := Hi−1 qi q̃i dwi ,√Q := m
i /q̃i ), and L :=
i=1 Qi , Li := log(q
i=1 Li . Then
√
√
√
R
√
1+ t − t/2
− 12 (L+κ)2
d2 − t/2
min(w1 p, w2 p̃) = w1 w2 H EQ [e
> 0 on (0, ∞),
]. Since dt2 e
= 16t3/2 e
p

√

t 7→ e− t/2 is convex on [0, ∞). By symmetry of (qi , q̃i ), the independent variables Li have mean
P
2
zero under Qi , so EQ [(L + κ)2 ] = κ2 + m
i=1 EQi [Li ], and Jensen gives


EQ e

− 12

√

(L+κ)2


v
u





m
X
1u
≥ exp− tκ2 +
EQi [L2i ] .
2
i=1

√
√
√
√
For any a, b > 0 with u = log(a/b), a+b−2 ab = 4 ab sinh2 (u/4) ≥ 14 ab u2 , so ab(log(a/b))2 ≤
√
√
4( a − b)2 . Integrating yields Hi EQi [L2i ] ≤ 8(1 − Hi ), hence EQi [L2i ] ≤ 8(Hi−1 − 1) ≤ 8(exi − 1).
P
xi
S
By convexity of x 7→ ex − 1 on [0, ∞) (with value 0 at 0), m
i=1 (e − 1) ≤ e − 1, proving (3).

2.2

Three-Line Plancherel–Bernoulli Bound for All Block Dimensions k ≥ 1

Lemma 2.2 (Plancherel–Bernoulli Hellinger Bound on B1k ). For every k ≥ 1, let fk ∈ H01 (B1k )
be the L2 -normalized positive first Dirichlet eigenfunction of −∆ on B1k ⊂ Rk , with eigenvalue
λ1 (B1k ) = j 2k −1,1 , and set ρk (w) := fk (w)2 1|w|<1 . Then ρk is an even, radially symmetric,
2

k and any
log-concave probability density supported on B1k , and for pC := (ρk,C )⊗m rescaled to BC
h = (h1 , . . . , hm ) ∈ (Rk )m ,

H(pC , pC (· − h)) ≥


1−

j 2k −1,1
2

2kC

∥h∥22
2


+

(4)

.

Proof. By the Brascamp–Lieb theorem [3], fk is log-concave and positive on B1k , hence ρk = fk2
is even, radial, and log-concave. Its Dirichlet energy is ∥∇fk ∥22 = j 2k −1,1 , so by radial symmetry
2

2

∥h ∥
∥∂hi fk ∥22 = ki 2 j 2k −1,1 . By Plancherel’s theorem and cos t ≥ 1 − t2 /2,
2

1
H(ρk , ρk (· − hi )) =
(2π)k

Z
Rk

j 2k −1,1


2
b
|fk (ξ)| cos(ξ · hi ) dξ ≥ 1 − 2
∥hi ∥22 .
2k

k and applying Bernoulli’s inequality
Rescaling to BC

5

i=1 (1−xi )+ ≥ (1−

Qm

+

i=1 xi )+ yields (4).

Pm


2.3

Exact Closed-Form Ball-Beta p = 2 Hellinger Monotonicity (k = 2 and
k = 3)
(2)

For any k ≥ 1, the polynomial ball-Beta density qk (w) := Zk−1 (1 − |w|2 )2 1|w|<1 on B1k is even,
radial, and log-concave, with Z2 = π/3, Z3 = 32π/105, and directional Fisher information
(2)
16 R
2
Idir (qk ) = kZ
k |w| dw = 2(k + 4) (12 for k = 2, 14 for k = 3).
k B
1

(2)

(2)

Lemma 2.3 (Exact Closed-Form H2 (δ) and H3 (δ) Monotonicity). Let Hk (δ) := H(qk , qk (· −
δe1 )) for δ ∈ [0, 2].
1. For k = 2, writing δ = 2 sin ϕ with ϕ ∈ [0, π/2],
H2 (2 sin ϕ) = (1 − 2ϕ/π)(1 − 6 sin2 ϕ) +

sin ϕ cos ϕ
(6 cos4 ϕ + 44 sin2 ϕ − 14 sin4 ϕ). (5)
3π

3 2

Moreover, H2 (δ) ≥ e− 2 δ for every δ ∈ [0, 1].
2. For k = 3,
H3 (δ) =

(2 − δ)4 (3δ 3 + 24δ 2 + 64δ + 32)
,
512

(6)

7 2

and H3 (δ) ≥ e− 4 δ for every δ ∈ [0, 1].
1 − |y|2 −δ/2, |y| <

1 − δ 2 /4, where

q

(2)

(2)

Proof. Shift x1 = u+δ/2 on the lens |u| <
qk (w)qk (w − δe1 ) =
Zk−1 ((1 − |y|2 − u2 − δ 2 /4)2 − δ 2 u2 ).
Part 1 (k = 2). Integrating in u, substituting y = cos θ (θ ∈ [ϕ, π/2], sin ϕ = δ/2), and
multiplying by 4/Z2 = 12/π evaluates in closed form to (5) (check: H2 (0) = 1, H2 (2) = 0,
2
H2 (1) ≈ 0.2873). Differentiating e6 sin ϕ H2 (2 sin ϕ) with respect to ϕ gives
p

p


d 6 sin2 ϕ
sin2 ϕ
2
e
H2 (2 sin ϕ) = e6 sin ϕ
64+48 sin2 ϕ−144 sin4 ϕ+32 sin6 ϕ−36(π−2ϕ) sin(2ϕ) .
dϕ
π
√
For δ ∈ [0, 1] we have ϕ ∈ [0, π/6] and s := sin ϕ ∈ [0, 1/2]. Using ϕ ≥ s, sin(2ϕ) = 2s 1 − s2 ≤
2s(1 − s2 /2), and π < 355/113, the factor in parentheses is at least

P (s) := 64 + 48s2 − 144s4 + 32s6 − 72(355/113 − 2s)s(1 − s2 /2).
Expanding 113P (s) in the Bernstein basis on each of the 8 dyadic subintervals [k/16, (k + 1)/16]
(k = 0, . . . , 7) covering [0, 1/2], all 56 Bernstein coefficients are strictly positive (min ≥ 0.039823,
2
verified in verify_zero_float.py and constructively in Lean 4.36.0). Hence e6 sin ϕ H2 (2 sin ϕ)
2
is non-decreasing on [0, π/6], giving H2 (δ) ≥ e−3δ /2 on [0, 1]. (With Archimedes’ bound 22/7 in
place of 355/113, P22/7 (1/2) = 0 identically.)
Part 2 (k = 3). Integrating in t = |y|2 ∈ [0, A] with A = 1 − (u + δ/2)2 and B = 1 − (u − δ/2)2
1 2
1 3
gives 12 A2 B − 16 A3 ; integrating 2· 105
32 ( 2 A B − 6 A ) over u ∈ [0, 1 −δ/2] yields (6). Differentiating
gives
7
7 δ 2 (2 − δ)3 (60 − 22δ − 18δ 2 − 3δ 3 )
H3′ (δ) + δH3 (δ) =
.
2
1024
2

d
For all δ ∈ [0, 1], 60 − 22δ − 18δ 2 − 3δ 3 ≥ 17 > 0, hence dδ
(e7δ /4 H3 (δ)) ≥ 0 and H3 (δ) ≥
2
e−7δ /4 .

6


3

Proofs of Theorems 1.3 and 1.4: z-Shifted Epigraph Lifts

Proposition 3.1 (z-Shifted Epigraph Signing Criterion). Let K ⊂ Rd be bounded,
open, and
R
convex, let p be an even log-concave probability density supported on K with K p| log p| < ∞,
R 3 −as2
and fix a ≥ 0. Set Za := −3
e
ds. If for every vector vj ∈ Rd (j = 1, . . . , n),
1
2Za

Z 3 Z 3 Z

2

−3 −3 Rd

2

min e−as1 p(x + s1 vj ), e−as2 p(x + s2 vj ) dx ds1 ds2 ≥ 2,

then there exist signs ε1 , . . . , εn ∈ {−1, 1} such that

(7)


Pn

j=1 εj vj ∈ K.

2

3
Proof. Set µa := Za−1 −3
as2 e−as ds ≥ 0. Encode p as the upward open convex epigraph
C0 := {(x, z) ∈ Rd × R : x ∈ K, z > − log p(x)} with dν0 = e−z dx dz, so ν0 (C0 ) = 1 and
πx (bC0 ) = 0. We prove by induction on r ≥ 0 that for any open convex upward-z epigraph
C ⊂ Rd × R × Rm with finite mass and first moment under dν = e−z dx dz dη and any vectors
u1 , . . . , ur (with zero z- and η-components) satisfying

R

1
h∗ (C, uj ) :=
2Za ν(C)

Z 3 Z 3
−3 −3

ν (C − s1 uj + as21 ez ) ∩ (C − s2 uj + as22 ez ) ds1 ds2 ≥ 2,


there exist signs ε1 , . . . , εr ∈ {−1, 1} such that
bC +

r
X

εj uj + r(µa − a)ez ∈ C.

(8)

j=1

For r = 0, bC ∈ C since C is open and convex. For r ≥ 1, set u := ur and define the z-shifted
fiber
Jy(a) := {s ∈ (−3, 3) : y + su − as2 ez ∈ C},
ℓa (y) := |Jy(a) |,
and the lifted domain T := {(y, h) : 0 < h < ℓa (y)} with measure dν̃ = dν dh. Since a ≥ 0,
s 7→ −as2 is concave; combined with the upward-epigraph property of C, convexity implies
(a)
(a)
(a)
(1 − θ)Jy1 + θJy2 ⊆ J(1−θ)y1 +θy2 . Hence ℓa is concave on its support, and T is an open convex
upward-z epigraph. By translation invariance of dν along u and scaling ν(C − su + as2 ez ) =
2
e−as ν(C),
Z
ν̃(T ) =

ℓa (y) dν(y) = Za ν(C),

and, keeping the exact +as2 ez shift in the barycenter integral while evenness cancels −su,
Z
T

y dν̃ =

Z 3
−3

2

e−as ν(C) bC − su + as2 ez ds = Za ν(C) bC + µa ez .


Hence bT = (bC + µa ez , h∗ ) with h∗ = 2Za1ν(C)

R

R3


ℓa (y)2 dν(y) = h∗ (C, u) ≥ 2. For each j < r,

3
let w = uj and w̄ = (w, 0). Since min( −3 f1 (s) ds, −3
f2 (s) ds) ≥
fi ≥ 0, Fubini’s theorem gives

R

R3

−3 min(f1 (s), f2 (s)) ds for

ν̃ (T − s1 w̄ + as21 ez ) ∩ (T − s2 w̄ + as22 ez ) ≥ Za ν (C − s1 w + as21 ez ) ∩ (C − s2 w + as22 ez ) ,


so h∗ (T, w̄) ≥ h∗ (C, w) ≥ 2. Applying the induction hypothesis (8) to T and ū1 , . . . , ūr−1 yields
ε1 , . . . , εr−1 ∈ {±1} with
(y, h∗ ) := bT +

r−1
X

εj ūj + (r − 1)(µa − a)ez ∈ T,

j=1

7


(a)

where y = bC + r−1
j=1 εj uj + (µa + (r − 1)(µa − a))ez . Thus |Jy | = ℓa (y) > h∗ ≥ 2. Every
subinterval of (−3, 3) of length strictly greater than 2 contains −1 or +1, so there exists εr ∈ {±1}
with
r
P

y + εr u − aez = bC +

X

εj uj + r(µa − a)ez ∈ C,

j=1

closing the induction. Applying (8) to C0 gives ( nj=1 εj vj , πz (bC0 ) + n(µa − a)) ∈ C0 ; since
P
πx (C0 ) = K, projecting onto x yields nj=1 εj vj ∈ K.
P

k )m and p . For |s − s | ≤ 6
Proof of Theorems 1.3 and 1.4. Apply Proposition 3.1 to K = (BC
1
2
C
and C ≥ 6, every block shift satisfies δi = |s1 − s2 |∥vj,i ∥2 /C ≤ 6/C ≤ 1.

• Theorem 1.3: Taking pC = (ρk,C )⊗m from Lemma 2.2 gives H ≥ (1 − S)+ with S =
j 2k

2 −1,1

2kC 2

1−

t2 (t = |s1 − s2 |). For the self-contained closed-form bound at a = 0, 1 − dTV ≥
j k −1,1
√
1 − (1 − S)2+ ≥ 1 − 2S = 1 − √2 k C t, and integrating against the uniform difference

q

t
density 13 − 18
on [0, 6] gives

Z 6
0

j k −1,1 
2j k −1,1
j k −1,1
1
t 
2
−
1 − √2
t dt = 1 − √2
≥
⇐⇒ C ≥ 6 2√ ,
3 18
3
kC
kC
k

requiring zero computational assistance. √
Retaining the exact H ≥ (1 − S)+ inside (2)
reduces (7) to a scale-invariant integral in C k/j k −1,1 with root γPH = 5.745991 . . . (a = 0)
2

(z)

and γPH < 5.710 (a = 1/50). To certify the z-shifted double integral rigorously in exact
rational arithmetic on [−3, 3]2 , subdivide [−3, 3] into 2N intervals of width h = 3/N . On
each cell Qij = [xi , xi + h] × [xj , xj + h], monotonicity of ΦWH in (w1 , w2 , H) (Lemma 2.1)
2
2
yields a rigorous cell lower bound using wℓ ≥ e−a max(xℓ ,(xℓ +h) ) and splitting Qij along
the diagonal s1 − s2 = (i − j)h (into two triangles of area h2 /2 with |s1 − s2 | ≤ |i − j|h
and (|i − j| + 1)h for i =
̸ j, and into {|s1 − s2 | ≤ h/2} of area 34 h2 plus complement
2
d2 −as2
of area 14 h2 for i = j). Since ds
= 2a(2as2 − 1)e−as ≤ 0 on [−3, 3] whenever
2e
18a ≤ 1 (satisfied at a = 1/50), Za is rigorously upper-bounded by the midpoint sum
P
2
h e−a(xi +h/2) . Evaluating these exact rational sums with alternating-series brackets for
π, j0,1 , j1,1 certifies 9.79 (k = 2), 10.45 (k = 3), and 11.05 (k = 4).
(2)

k (2)
• Theorem 1.4: Taking pC = (qk,C )⊗m for k ∈ {2, 3}, Lemma 2.3 gives H ≥ exp(− I8C
2 (s1 −
2
s2 ) ) with I2 (2) = 12 and I3 (2) = 14. Inserting into (2) at a = 1/50 certifies C ≤ 239/25 =
9.56 (h∗ ≥ 2.000303) for k = 2 and C ≤ 207/20 = 10.35 (h∗ ≥ 2.000049) for k = 3;
inserting into (3) at a = 0 certifies C ≤ 971/100 = 9.71 (h∗ ≥ 2.000929).

4

Brunn–Minkowski k-Dimensional Fiber Lifts and Odd Rootof-Unity Discrepancy

4.1

Proof of Theorem 1.1 (Brunn–Minkowski Fiber Epigraph Lift)

Proof of Theorem 1.1. Encode p as C0 = {(x, z) : x ∈ K, z > − log p(x)} with dν0 = e−z dx dz.
We prove by induction on r ≥ 0 a statement that accommodates arbitrary auxiliary product
weights: let λ be any nonnegative σ-finite Borel measure on Rm , set dν(x, z, η) := e−z dx dz dλ(η)
on Rd × R × Rm , let C ⊂ Rd × R × Rm be an open convex set of finite positive ν-mass and finite

8


first moment, and let u1 , . . . , ur : Rk → Rd × {0} × {0} be linear maps (whose images have zero
z- and η-components, so dν is invariant under all translations by uj (s)) satisfying
OC,Ω (uj ) :=

1
2
VΩ ν(C)

Z Z
Ω Ω

ν (C − uj (s1 )) ∩ (C − uj (s2 )) ds1 ds2 ≥


k+1
α(Ω, S)1/k .
k

We claim there exist s1 , . . . , sr ∈ S such that bC + rj=1 uj (sj ) ∈ C.
The base case r = 0 is bC ∈ C. For r ≥ 1, set u := ur , define for each y = (x, z, η) the open
convex fiber
Jy := {s ∈ Ω : y + u(s) ∈ C},
f (y) := volk (Jy ) ∈ [0, VΩ ],
P

and define the lifted open set T := {(y, h) : 0 < h < f (y)1/k } ⊂ Rd × R × Rm+1 equipped with
the product measure
dν̃(y, h) := dν(y) · khk−1 1h>0 dh = e−z dx dz dλ̃(η, h),
where dλ̃(η, h) := dλ(η) · khk−1 1h>0 dh is again a nonnegative σ-finite Borel measure on Rm+1 .
1. Open convexity. By convexity of C and Ω and linearity of u, (1−θ)Jy1 +θJy2 ⊆ J(1−θ)y1 +θy2
for θ ∈ (0, 1). By the Brunn–Minkowski inequality in Rk , y 7→ f (y)1/k is concave on its positive
set (and lower semicontinuous by Fatou’s lemma), so T is open and convex.
2. Mass, exact y-barycenter, and height bound. Since
theorem and translation invariance of dν along u(Ω) give
Z

ν̃(T ) =
and, because

R

Z

f (y) dν(y) =

Ω

R f (y)1/k
0

khk−1 dh = f (y), Fubini’s

ν(C − u(s)) ds = VΩ ν(C),

Ω s ds = 0,

Z
T

y dν̃ =

Z

y f (y) dν(y) =

Z

ν(C) bC − u(s) ds = VΩ ν(C) bC .


Ω

Hence bT = (bC , h∗ ) where
1
h∗ =
VΩ ν(C)

Z Z f (y)1/k
0

k
f (y)1+1/k dν(y)
kh dh dν(y) =
.
k+1
VΩ ν(C)
k


R

Because 0 ≤ f (y) ≤ VΩ and k ≥ 1, (f (y)/VΩ )1/k ≥ f (y)/VΩ pointwise, so f (y)1+1/k ≥
1/k−1
VΩ
f (y)2 . Integrating and applying Fubini yields
2
k
k
1/k f (y) dν(y)
1/k
1/k
h∗ ≥
VΩ
=
VΩ OC,Ω (u) ≥ VΩ α(Ω, S)1/k .
2
k+1
k+1
VΩ ν(C)

R

3. Pointwise contraction of translation losses. For any vector w ∈ Rd × {0} × {0},
ν̃ T △(T + (w, 0)) =


≤

Z

|f (y) − f (y − w)| dν(y)

Z Z
Ω

|1C (y + u(s)) − 1C (y − w + u(s))| dν(y) ds = VΩ ν C△(C + w) .


1/k for all j < r, where
Dividing by ν̃(T ) = VΩ ν(C) shows OT,Ω (ūj ) ≥ OC,Ω (uj ) ≥ k+1
k α(Ω, S)
ūj (s) = (uj (s), 0) still has zero z- and (η, h)-components.
4. Induction step. By induction applied to (T, dν̃), there exist s1 , . . . , sr−1 ∈ S such that
P
1/k > h ≥ V 1/k α(Ω, S)1/k , i.e., vol (J )/V >
(y, h∗ ) := bT + r−1
∗
Ω
k y
j=1 ūj (sj ) ∈ T . Thus f (y)
Ω
α(Ω, S), so the open convex set Jy ⊂ Ω must contain some sr ∈ S. Taking C = C0 (with m = 0)
completes the proof.

9


4.2

Certified Exact-Q 3D/4D Branch-and-Bound Avoidance Lemma on Inverted Triangles

For any odd integer q ≥ 3, let a := ⌊(q + 2)/3⌋. Constructive integer arithmetic (Lean 4.36.0
theorem odd_q_balanced_triple) proves q ≤ 3a and 7a ≤ 3q, so θq := 2πa/q ∈ [2π/3, 6π/7]
and
h1
π i h 1 901 i
cq := − cos θq ∈ , cos
⊂ ,
.
2
7
2 1000
The balanced triple p1 = 1, p2 = eiθq , p3 = e−iθq ∈ µq satisfies w1 p1 + w2 p2 + w3 p3 = 0 with
positive weights
w1 =

cq
,
1 + cq

w2 = w3 =

1
,
2(1 + cq )

w1 + w2 + w3 = 1.

At scale R = 9/2, define the centered inverted triangle Ωq := conv(A, B, C) with A := −3Rw1 p1 ,
B := −3Rw2 p2 , C := −3Rw3 p3 . Then A + B + C = 0, so Ωq has barycenter 0. In barycentric
coordinates (λA , λB , λC ) on Ωq , adding 13 (A + B + C) = 0 gives
p1 = (a1 , b1 , b1 ),

p2 = (b2 , a2 , b2 ),

p3 = (b2 , b2 , a2 ),

4(1+c)
1
1
where d1 (c) := 2(1+c)
81 c , d2 (c) :=
81 , ai := 3 − 2di , and bi := 3 + di (so at c = 1/2,
d1 = d2 = 2/27, ai = 5/27, and bi = 11/27). Across the entire interval c ∈ [1/2, 901/1000], we
have d1 (c) ≤ 2/27 < 1/6 and d2 (c) ≤ 4(1901)
81000 < 0.094 < 1/6, so a1 , a2 , b1 , b2 > 0 strictly and
P (c) = {p1 , p2 , p3 } ⊂ int(Ωq ). Moreover, since |pi | = 1 and w1 + w2 ≤ c+1/2
1+c < 1, every vertex of
27
901
Ωq has modulus 3Rwi ≤ 2 · 1901 < 6.4, so diam(Ωq ) ≤ 3R(w1 + w2 ) < 13.5.

Lemma 4.1 (Certified Exact-Q Avoidance Bound on Ωq ). At R = 9/2, for P (c) := {p1 (c), p2 (c), p3 (c)} ⊂
int(Ωq ):
1. At c = 1/2 (µ3 inside −T9/2 ), α(Ω3 , µ3 ) ≤ 355/1000 (tight against the symmetric corner
triangle {λA > 11/27} of area ratio 256/729 ≈ 0.35117).
2. Uniformly for all c ∈ [1/2, 901/1000], α(Ωq , P (c)) ≤ 41/100 < 4/9 (tight against the
AM–GM corner-cut complement at c = cos(π/7) of area ratio 1 − 4b21 ≈ 0.40578).
Proof. Let J ⊂ Ωq be any open convex set disjoint from P (c) = {p1 , p2 , p3 }. By the Hahn–Banach
separation theorem applied to J and each point pi ∈
/ J, there exist three closed half-planes
H1 , H2 , H3 with pi ∈ ∂Hi such that J ⊆ Ωq ∩ H1 ∩ H2 ∩ H3 .
Apply the unique affine isomorphism mapping Ωq onto the standard rational simplex ∆ref :=
{(x, y) ∈ R2 : x ≥ 0, y ≥ 0, x + y ≤ 1} (A 7→ (1, 0), B 7→ (0, 1), C 7→ (0, 0)), which
preserves all area ratios (Area(S)/Area(∆ref ) = 2 Area(S)) and maps p1 7→ (a1 , b1 ), p2 7→
(b2 , a2 ), p3 7→ (b2 , b2 ). Parametrize all nonzero outward normals n(t) ∈ R2 \ {0} of half-planes
Hi (t; c) = {z : n(t) · (z − pi (c)) ≤ 0} rationally along the four edges of ∂[−1, 1]2 for t ∈ [0, 8]:


(1, t − 1),




(3 − t, 1),

t ∈ [0, 2],
t ∈ [2, 4],
n(t) =

(−1, 5 − t), t ∈ [4, 6],




(t − 7, −1), t ∈ [6, 8].
Thus α(Ωq , P (c)) ≤ sup(t1 ,t2 ,t3 )∈[0,8]3 2 Area(∆ref ∩ H1 (t1 ; c) ∩ H2 (t2 ; c) ∩ H3 (t3 ; c)).
Q
Exact set-theoretic box enclosure. Fix any 4D box [c− , c+ ] × 3i=1 [αi , βi ] where each [αi , βi ]
lies inside a single edge [2r, 2r + 2] of ∂[−1, 1]2 . Then every ti ∈ [αi , βi ] satisfies n(ti ) = (1 −
λ)n(αi ) + λn(βi ) for some λ ∈ [0, 1], and every c ∈ [c− , c+ ] satisfies pi (c) ∈ conv{pi (c− ), pi (c+ )}
10


(since d1 (c) and d2 (c) are monotone in c, pi (c) moves along a straight segment). Define the
outward-shifted rational half-planes
Ai := {z : n(αi ) · z ≤ Mi (αi )},

Bi := {z : n(βi ) · z ≤ Mi (βi )},

where Mi (t) := max{n(t)·pi (c− ), n(t)·pi (c+ )}. If z ∈
/ Ai ∪Bi , then n(αi )·(z−pi (c)) > 0 and n(βi )·
(z − pi (c)) > 0, whence their convex combination n(ti ) · (z − pi (c)) > 0 (formalized constructively
in Lean 4.36.0 theorem halfplane_convex_combination_exclusion). By contrapositive, for
every c ∈ [c− , c+ ] and every ti ∈ [αi , βi ],
Hi (ti ; c) ⊆ Ui := Ai ∪ Si ,

Si := Bi \ Ai .

Note that Ai and Si = Bi ∩ Aci are disjoint convex sets. Therefore:
1. For each i ∈ {1, 2, 3}, 2 Area(∆ref ∩ Ui ) = 2 Area(∆ref ∩ Ai ) + 2 Area(∆ref ∩ Si ) is an exact
upper bound (1-factor pruning).
2. For each pair i < j, decomposing Ui ∩ Uj into the 4 disjoint convex polygons (Ai ∩ Aj ),
(Si ∩ Aj ), (Ai ∩ Sj ), (Si ∩ Sj ) gives an exact upper bound (2-factor pruning).
3. Decomposing U1 ∩ U2 ∩ U3 into the 8 disjoint convex polygons
gives an exact upper bound (3-factor pruning).

i=1 Xi with Xi ∈ {Ai , Si }

T3

Every polygon clipping and shoelace area evaluation is performed in exact rational arithmetic
(fractions.Fraction, zero floats) inside scripts/verify_zero_float.py. Starting from the
43 = 64 edge triples (and 3 initial c-subintervals for Part 2) and adaptively bisecting the
coordinate with largest active sliver area (or bisecting c when Area(∆ref ∩ A1 ∩ A2 ∩ A3 ) exceeds
the target), the branch-and-bound terminates with empty stack in 4,690 nodes for Part 1
(≤ 355/1000) and 3,962 nodes for Part 2 (≤ 41/100), unconditionally certifying both bounds
across all overlapping, boundary, and degenerate configurations.
Proof of Theorem 1.2. Part 1 follows from Theorem 1.4 since {−1, +1} ⊆ µ2r . For Parts 2 and 3,
2 )m with the 2D Beta p = 2 product density p = (q (2) )⊗m
identify Cm ∼
= (R2 )m , equip K = (BC
C
2,C
(Idir = 12), and apply Theorem 1.1 with k = 2, Ω = Ωq , S = P (cq ) ⊂ µq , and uj (s) = s C·j .
For any zero-barycenter triangle Ω = conv(V0 , V1 , V2 ) (V0 +V1 +V2 = 0), independent uniform
1
points Z1 , Z2 ∈ Ω satisfy E[|Z1 |2 ] = 12
(|V0 |2 + |V1 |2 + |V2 |2 ) and hence
EΩ×Ω [|Z1 − Z2 |2 ] = 2 E[|Z1 |2 ] =

243 2c2q + 1
3R2 2
(w1 + 2w22 ) =
.
2
16 (1 + cq )2

By Lemma 2.3, since diam(Ωq ) < 13.5, for every C ≥ 14 and every shift z = z1 − z2 ∈ Ωq − Ωq
each block shift has norm |z| · |Cij |/C ≤ diam(Ωq )/C < 1, so H(pC , pC (· − uj (z))) ≥ e−S with
√
√
√
√
12
d2
2
S = 8C
1 − e−2S ≥ 1− 2S. Because dS
2S) = (2S)−3/2 / 2 >
2 |z| , hence 1−dTV ≥ 1−
2 (1−
√
0, the function S 7→ 1 − 2S is convex on [0, ∞), so Jensen’s inequality gives the one-line overlap
lower bound
p
q
12 E[|Z1 − Z2 |2 ]
OpC ,Ωq (uj ) ≥ 1 − 2 E[S] = 1 −
.
2C
√
q
12 E[|Z1 −Z2 |2 ]
Setting this at least θq := 32 α(Ωq , S) yields C ≤
. At q = 3 (c3 = 1/2,
2(1−θq )
E[|Z1 − Z2 |2 ] = 81/8), Lemma 4.1(1) gives θ3 ≤ 32 355/1000 < 894/1000, yielding Udisc3 (C) ≤
51.87; subdividing −T1 into 282 = 784√congruent triangles and evaluating exact vertexto-vertex maximum distances with 1 − 1 − e−2S certifies Udisc3 (C) ≤ 254/5 = 50.8 in
verify_zero_float.py (numerically, if one conjectures α(−T9/2 , µ3 ) = 256/729 exactly, the
2c2 +1
continuum Hellinger integral evaluates to ≈ 44.06). For general odd q ≥ 3, since (1+c)
2 is strictly
increasing for c ≥ 1/2, substituting c ≤ 901/1000 and α(Ωq , S) ≤ 41/100 from Lemma 4.1(2)
gives θq < 9605/10000 and certifies Udiscq (C) ≤ 145.49 < 146 uniformly for every integer
q ≥ 2.
p

11


5

Formal Verification and Reproducibility

All algebraic cores, polynomial positivity certificates, rational quadrature enclosures, and branchand-bound avoidance trees are independently verified across four artifacts in the public MIT
repository lluiseriksson/complex-euclidean-root-unity-komlos:
1. AST-audited zero-float certifier (scripts/verify_zero_float.py, SHA-256
310e24c99fae1151): Self-audited via Python’s ast module to contain zero floating-point
literals, zero float() calls, and zero floating-point imports. Using outward-rounded exact
fractions.Fraction interval arithmetic, it certifies: (i) 2D/3D Beta p = 2 Hellinger
monotonicity (56 positive Bernstein coefficients on [0, 1/2], exact Archimedes 22/7 zero
at s = 1/2, and 3D polynomial identity); (ii) Machin π and alternating-series brackets for j0,1 , j1,1 , cos(π/7); (iii) monotone triangle-split cell enclosures for Kℓ∞ (ℓ2 ) ≤ 9.56,
2
Kℓ∞ (ℓ3 ) ≤ 10.35, Tilted–Jensen ≤ 9.71, and Plancherel–Bernoulli 9.79, 10.45, 11.05; and (iv)
2
the complete 3D/4D exact-Q branch-and-bound trees (4,690 and 3,962 nodes) certifying
Udisc3 (C) ≤ 50.8 and supq≥2 Udiscq (C) ≤ 146.
2. Standalone Init-only Lean 4.36.0 formalization (lean/ComplexKomlosCert.lean):
Compiles under lean -DwarningAsError=true with zero external imports and proves
12 constructive theorems covering the algebraic and arithmetic cores: weighted
Hellinger discriminant and monotonicity identities, Beta p = 2 Fisher constants,
3D cubic factor positivity, Archimedes exact zero, all 56 scaled Bernstein positivity checks, exact µ3 corner/trapezoid comparisons, the universal odd-q triple lemma
odd_q_balanced_triple, the exact convex-combination half-plane exclusion lemma
halfplane_convex_combination_exclusion underpinning Lemma 4.1, and the BnB
threshold inequalities. Every theorem passes #print axioms with zero sorryAx, zero
Classical.choice, zero Lean.ofReduceBool, and zero Lean.trustCompiler. (The continuous analytic lifts, Brascamp–Lieb log-concavity, and rational BnB/quadrature tree
executions are proved analytically in Sections 2–4 and executed in verify_zero_float.py.)
3. Independent 50-digit cross-verification (scripts/verify_mpmath_iv.py): Confirms
all six z-shifted Euclidean Komlós bounds of Theorems 1.3–1.4 (Beta p = 2: 9.52 for k = 2,
10.285 for k = 3; Tilted–Jensen: 9.65; Plancherel–Bernoulli: 9.715 for k = 2, 10.365 for
k = 3, 10.95 for k = 4) and γPH = 5.745991325 to 50 decimal digits.
4. Adversarial pytest suite (tests/test_complex_komlos.py, 8/8 passing): Crosschecks closed-form H2 (δ) and H3 (δ) against 2D/3D numerical quadrature, validates weighted Hellinger and Tilted–Jensen on random product distributions, checks
odd_q_balanced_triple across all odd q ≤ 501, runs concrete complex DFT unitary
benchmarks, and
√ includes a negative control confirming breakdown of the corner bound at
R = 3.5 < 2 + 6.

6

Open Problems

Open Problem 6.1 (Smoothed Bessel-K1 Finite-Window 2D Fourier Positivity). For the
(2)
2D ball-Beta density
q2 , replacing e−|L|/2 by the exponentially decaying smoothed minorant
√
p
1
2
2
σ
d
mσ (L) := e− 2 L +σ ≤ e−|L|/2 whose Fourier transform m
K1 (σ ξ 2 + 1/4)
σ (ξ) = √ 2

π ξ +1/4
−σ|ξ|
decays like e
allows truncating the Fourier representation at a finite cutoff Ξ0 ∈ [6, 8].
(2,2)
Numerically, if Aδ (ξ) ≥ exp(− 23 (1+4ξ 2 )δ 2 ) can be certified on the compact box [0, 0.72]×[0, 8],

this minorant sharpens Complex Komlós from 9.52 down to ≤ 8.30 (and ≤ 8.69 on [0, 0.70]×[0, 6]).
Can one prove this finite-window 2D Fourier positivity bound rigorously?
12


Open Problem 6.2 (Disk-Lift Bounds for Odd q ≥ 5 and Sharp Constant for Udisc3 ). While
our unified inverted-triangle theorem certifies supq≥2 Udiscq (C) ≤ 146, numerical experiments
2 (using all q roots of
indicate that for every odd q ≥ 5, lifting directly over the centered disk BR
unity rather than a balanced triple) achieves maximum avoidance ratio equal to the circular
cap at distance cos(π/q), which would drop Udisc5 (C) below 15 and Udiscq (C) toward 10.5 as
q → ∞. Can one certify a disk-avoidance theorem for µq (q ≥ 5) and determine whether a radial
z-shift ϕ(s) = −a|s|2 on −T9/2 lowers Udisc3 (C) below 35?
√
Open Problem 6.3 (Exact Asymptotic Prefactor of Kℓm
k≤
k ) ). Theorem 1.3 establishes
(ℓ
∞ 2
√
√
Kℓm
k, pinning down the exact order Θ( k) up to a multiplicative factor of
k ≤ (2.855 + o(1))
∞ (ℓ2 )
√
2.855. Determining the sharp limiting constant limk→∞ Kℓm
k ∈ [1, 2.855]—and whether
k /
∞ (ℓ2 )
√
k−1
relaxing real signs {±1} to unit-sphere colorings S
reduces the growth below k—remains
open.

References
[1] E. Akbas and S. Sra, Tighter bounds on Komlós discrepancy: existence and algorithmic
results, arXiv:2609.27172 (2026).
[2] W. Banaszczyk, Balancing vectors and Gaussian measures of n-dimensional convex bodies,
Random Structures & Algorithms 12 (1998), no. 4, 351–360.
[3] H. J. Brascamp and E. H. Lieb, On extensions of the Brunn–Minkowski and Prékopa–Leindler
theorems, including inequalities for log concave functions, and with an application to the
diffusion equation, J. Funct. Anal. 22 (1976), no. 4, 366–389.
[4] L. Eriksson, Sharper All-Dimension Komlós Discrepancy Bounds via Log-Concave zShifted Fiber-Weighted Epigraph Lifts and Two-Sided Cosine-Transform Fourier Enclosures,
AIRR.SCIENCE, ARR-2026-5Q8FWAWMWD8TN986 (2026).
[5] N. Guillen and V. Kobzar, The Komlós conjecture for complex discrepancy, arXiv:2609.15071
(2026).
[6] Z. Guo, X. Fang, and P. Lu, Vector balancing and the Komlós conjecture, Preprint (2026).

13
