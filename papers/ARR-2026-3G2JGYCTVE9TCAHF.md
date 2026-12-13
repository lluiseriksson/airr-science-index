# Chebyshev-Gegenbauer Harmonic Duality and Integral-Jensen Slice Lifting for Orthonormal-Basis-Avoiding Sets on S^{n-1} (n >= 4)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3G2JGYCTVE9TCAHF/](https://airr.science/papers/ARR-2026-3G2JGYCTVE9TCAHF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3G2JGYCTVE9TCAHF/ARR-2026-3G2JGYCTVE9TCAHF-v1.pdf](https://airr.science/papers/ARR-2026-3G2JGYCTVE9TCAHF/ARR-2026-3G2JGYCTVE9TCAHF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3G2JGYCTVE9TCAHF` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Harmonic Analysis
- **Keywords:** orthonormal basis avoidance, Witsenhausen problem, Chebyshev-Gegenbauer polynomials, spherical harmonics, Integral-Jensen slice lifting, exceptional root systems, exact rational certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263g2jgyctve9tcahf.v1](https://n2t.net/ark:/77985/a1arr20263g2jgyctve9tcahf.v1)

## How to Cite

> Lluis Eriksson (2026). Chebyshev-Gegenbauer Harmonic Duality and Integral-Jensen Slice Lifting for Orthonormal-Basis-Avoiding Sets on S^{n-1} (n >= 4). AIRR.SCIENCE, ARR-2026-3G2JGYCTVE9TCAHF (v1). https://airr.science/papers/ARR-2026-3G2JGYCTVE9TCAHF/

```bibtex
@article{arr_2026_3g2jgyctve9tcahf,
  author  = {Lluis Eriksson},
  title   = {{Chebyshev-Gegenbauer Harmonic Duality and Integral-Jensen Slice Lifting for Orthonormal-Basis-Avoiding Sets on S^{n-1} (n >= 4)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3G2JGYCTVE9TCAHF (v1)},
  url     = {https://airr.science/papers/ARR-2026-3G2JGYCTVE9TCAHF/},
}
```

## Abstract

Let m_perp(S^{n-1}) denote the supremum of normalized surface measures sigma_{n-1}(A) of measurable subsets A subseteq S^{n-1} containing no orthonormal basis of R^n. While the trivial averaging bound m_perp(S^{n-1}) <= (n-1)/n has been improved in dimension n=3 (S^2), the recursive Lovasz theta framework of Castro-Silva, de Oliveira Filho, Slot, and Vallentin (2022) reduces identically to (n-1)/n for orthonormal bases in every dimension n >= 2, and Zakharov's (2025) uniform bound m_perp(S^{n-1}) <= c_0 < 1 is ineffective. We establish explicit, formally verified upper bounds strictly improving (n-1)/n in every dimension n >= 4 via three synergistic results. First, on S^3 (n=4), Chebyshev-Gegenbauer Harmonic GFCN duality on the 28-ray G_16-symmetric integer probe X_28 = F_4 union {(2,1,0,0), (1,-2,0,0), (0,0,2,1), (0,0,1,-2)} (29 bases, 77,305,071 raw admissible masks) proves m_perp(S^3) <= 6999/10000 = 0.6999 < 7/10, closing 35.5% of the gap between the equatorial belt (1/3 + sqrt(3)/(2*pi) approx 0.608998) and 3/4, and strictly beating the F_4-24 ceiling 17/24 = 0.708333. Because normalized even S^3 Gegenbauer polynomials simplify to U_{2k}(t)/(2k+1) with an elementary O(1/k) Cauchy-Schwarz tail, the harmonic truncation drops to K_0 = 33, enabling all 33 finite harmonic modes H(2k) > 0 and the infinite tail to be kernel-verified directly inside Lean 4.36.0. Second, we prove a new Integral-Jensen Slice-Lifting Law m_perp(S^{n-1}) <= (n-2)(n-1) / (n*(2(n-2) - (n-1)*m_perp(S^{n-2}))), strictly dominating linear Cauchy-Schwarz lifting, attaining the exact optimum of the full (n-1)-constraint hierarchical orthonormal-slice LP, and solving in closed form via a Mobius linearization to yield m_perp(S^{n-1}) <= 1 - (334n + 1665)/(n(167n + 1832)) = 1 - 2/n + O(1/n^2) for every n >= 4 (giving m_perp(S^4) <= 2000/2667 approx 0.749906 < 3/4, m_perp(S^5) <= 4445/5668, m_perp(S^6) <= 17004/21007, m_perp(S^7) <= 21007/25344). Third, we establish direct finite-probe bounds from the exceptional root systems F_4-24 (17/24 on S^3), E_7-63 (alpha = 53 => 53/63 on S^6), and E_8-120 (98 <= alpha <= 103 => 103/120 on S^7 via a 3-line Hoffman-SRG(120,63,30,36) double-counting proof). All 35 algebraic, harmonic, Mobius-lifting, and root-system theorems are formalized in standalone Init-only Lean 4.36.0 (0 sorry, 0 native_decide) and audited by an AST-verified zero-float Python+C suite.

## Full Text

Chebyshev–Gegenbauer Harmonic Duality and
Integral–Jensen Slice Lifting for
Orthonormal-Basis-Avoiding Sets on S n−1 (n ≥ 4)
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 9, 2026

AIRR.SCIENCE Sovereign Record ARR-2026-3G2JGYCTVE9TCAHF (v1) · CC-BY-4.0 · 2026-12-09

Abstract
Let m⊥ (S n−1 ) denote the supremum of normalized surface measures σn−1 (A) of measurable
subsets A ⊂ S n−1 containing no orthonormal basis of Rn . While the averaging bound m⊥ (S n−1 ) ≤
(n − 1)/n has been improved on S 2 , the recursive Lovász theta method of Castro-Silva, de Oliveira
Filho, Slot, and Vallentin (2022) collapses identically to (n − 1)/n for orthonormal bases in every
dimension n ≥ 2, and Zakharov’s (2025) uniform bound m⊥ (S n−1 ) ≤ c0 < 1 is ineffective.
We establish explicit, formally verified upper bounds strictly improving (n − 1)/n across
all dimensions n ≥ 4, together with a general lifting theory and exact finite-probe extrema for
exceptional root systems. First, on S 3 (n = 4), we apply Chebyshev–Gegenbauer Harmonic
Generalized Fractional Chromatic Number (GFCN) duality to the 28-ray G16 -symmetric integer
probe X28 = F4 ∪{(2, 1, 0, 0), (1, −2, 0, 0), (0, 0, 2, 1), (0, 0, 1, −2)} (29 orthonormal bases, 77,305,071
admissible subsets), proving unconditionally
m⊥ (S 3 ) ≤

7
6999
= 0.6999 <
,
10000
10
√

which closes 35.5% of the gap between the open equatorial belt {|x1 | < 1/2} ( 13 + 2π3 ≈ 0.608998)
and 3/4, and improves upon both the 24-cell F4 -probe ceiling 17/24 ≈ 0.708333 and the S 2 -lifted
bound 0.711791. A controlled ablation proves that neither the 4-ray extension without harmonics
nor S 3 harmonics on F4 alone can breach 17/24. Because normalized even S 3 Gegenbauer
polynomials reduce to U2k (t)/(2k + 1) with an elementary O(1/k) Cauchy–Schwarz tail, the
harmonic cutoff drops to K0 = 33, allowing all 33 finite harmonic modes and the infinite tail to
be kernel-verified directly inside Lean 4.36.0.
Second, we establish a general k-Staircase Integral–Jensen Slice-Lifting Theorem: for every
n ≥ 3 and every integer k ∈ {1, . . . , n − 2},
m⊥ (S n−1 ) ≤

(n − 1 − k)(n − k)
.
n 2(n − 1 − k) − (n − 1) m⊥ (S n−2 )

At every level k ≥ 1, this nonlinear recurrence linearizes identically via the Möbius variable
(k)
vn = (n − k)/(n(1 − βn ) − k), lifting any single-dimension anchor strictly below 1 − k/n0 to
1−(k +1)/n+O(n−2 ) for all n ≥ n0 , and achieving the exact optimum of the full (n−1)-constraint
hierarchical orthonormal-slice linear program (revealing an exact structural barrier at each integer
rung 1 − (k + 1)/n). Anchoring the k = 1 law at m⊥ (S 3 ) ≤ 6999/10000 yields, for every n ≥ 4,
 
2
1
334 n + 1665
m⊥ (S n−1 ) ≤ 1 −
=1− +O 2 ,
n(167 n + 1832)
n
n
including m⊥ (S 4 ) ≤ 2000/2667 ≈ 0.749906 < 3/4, m⊥ (S 5 ) ≤ 4445/5668 ≈ 0.784227, m⊥ (S 6 ) ≤
17004/21007 ≈ 0.809444, and m⊥ (S 7 ) ≤ 21007/25344 ≈ 0.828875. Third, we determine exact and
spectral finite-probe basis-avoiding extrema for the exceptional root systems F4 -24 (α = 17), E7 -63
(α = 53), and E8 -120 (98 ≤ α ≤ 103, via a 3-line Hoffman–srg(120, 63, 30, 36) double-counting

1


argument through E7 -slices). All 35 algebraic, harmonic, Möbius-lifting, and root-system theorems
are formalized in standalone Init-only Lean 4.36.0 (zero sorry, zero native_decide) and audited
by an AST-verified zero-float Python+C suite.

Keywords: orthonormal-basis-avoiding sets, Witsenhausen problem, Gegenbauer harmonics, Chebyshev duality, Integral–Jensen slice lifting, exceptional root systems, Lean 4.

1

Introduction

Let S n−1 = {x ∈ Rn : ∥x∥2 = 1} carry its unique O(n)-invariant probability measure σn−1 . A subset
A ⊂ S n−1 is orthonormal-basis-avoiding if A contains no set of n pairwise orthogonal unit vectors
{e1 , . . . , en } ⊂ S n−1 . Define the extremal spherical density
m⊥ (S n−1 ) := sup σn−1 (A) : A ⊂ S n−1 measurable, orthonormal-basis-avoiding .


This problem is the full-frame generalization of Witsenhausen’s [6] orthogonal-pair problem (where
Frankl and Wilson [4] proved exponential decay for sets avoiding a single orthogonal pair), and
connects directly to Kochen–Specker contextuality obstructions in quantum foundations [5].
P
Averaging ni=1 1gei ∈A ≤ n − 1 over Haar-random g ∈ O(n) gives the baseline bound
m⊥ (S n−1 ) ≤

1
n−1
=1− .
n
n

(1)

For lower bounds, since ni=1 x2i,1 = 1 for every orthonormal basis {x1 , . . . , xn }, the open equatorial
√
belt Bn := {x ∈ S n−1 : |x1 | < 1/ n} avoids every orthonormal basis and satisfies
P

σn−1 (Bn ) =

R 1/√n

(1 − t2 )(n−3)/2 dt
1
−−−→ erf √
R1
(n−3)/2
2
n→∞
2
dt
0 (1 − t )


0


≈ 0.682689.

√

7
≈ 0.62609903 on S 4 .
In particular, σ3 (B4 ) = 31 + 2π3 ≈ 0.60899823 on S 3 and σ4 (B5 ) = 5√
5

Prior upper bounds and the n ≥ 4 landscape. For n = 2, m⊥ (S 1 ) = 1/2 is exact. For n = 3
(S 2 ), Williams and Constantin [5] constructed non-Kochen–Specker sets achieving m⊥ (S 2 ) ≥ 0.604919,
Czifra, Erdős, Frankl, and Pálvölgyi [2] proved m⊥ (S 2 ) ≤ 7/11 ≈ 0.636364 via Generalized Fractional
Chromatic Number (GFCN) duality on finite configurations, and in [3] we introduced SphericalHarmonic GFCN duality on a 25-ray integer probe to obtain m⊥ (S 2 ) ≤ 3943/6250 = 0.630880.
In dimensions n ≥ 4, two prior frameworks bear directly on m⊥ (S n−1 ):
• Degeneracy of recursive Lovász theta. Castro-Silva, de Oliveira Filho, Slot, and Vallentin [1] established a recursive Lovász theta bound for sets avoiding regular simplices of
n−2 ,n−1,t′ )−M (t)
(n)
n
inner product t, namely ϑ(S n−1 , n, t) ≤ ϑ(S 1−M
where Mn (t) = minj≥1 Pj (t). For
n (t)
orthonormal bases (t = 0), the minimum normalized Gegenbauer value is attained at degree
j = 2:
1
nt2 − 1
(n)
(n)
P2 (t) =
=⇒ Mn (0) = P2 (0) = −
.
n−1
n−1
Substituting Mn (0) = −1/(n − 1) yields the linear recursion ϑn = (n−1)ϑnn−1 +1 , which starting
from ϑ2 = 1/2 reproduces ϑn = (n − 1)/n in every dimension n ≥ 2. Even when seeded
with the S 2 bound m⊥ (S 2 ) ≤ 3943/6250, linear Cauchy–Schwarz lifting gives only m⊥ (S 3 ) ≤
18079/25000 = 0.723160 and preserves a constant codensity multiplier n(1 − βn ) = 1.10736.
• Ineffective asymptotic decay. Zakharov [7] proved the existence of an absolute constant
c0 < 1 such that m⊥ (S n−1 ) ≤ c0 for all n ≥ 3, settling the qualitative high-dimensional question,
but the proof uses ineffective Ramsey-theoretic density increment arguments and yields no
explicit numerical constant.
2


Main results. We advance the quantitative and structural theory of m⊥ (S n−1 ) for n ≥ 4 in three
directions:
Theorem 1.1 (Explicit S 3 Upper Bound via Chebyshev–Gegenbauer Harmonic GFCN). Every
measurable orthonormal-basis-avoiding set A ⊂ S 3 satisfies
7
6999
= 0.6999 < .
σ3 (A) ≤
10000
10
3
In particular,
m⊥ (S ) ≤ 6999/10000, closing 35.53% of the gap between the equatorial belt σ3 (B4 ) =
√
3
1
+
0.608998
and 3/4, and strictly improving both the F4 -24 bound 17/24 ≈ 0.708333 and the
≈
3
2π
Integral–Jensen lift of our S 2 bound (0.711791).
Theorem 1.2 (General k-Staircase Integral–Jensen Slice-Lifting Law and Möbius Closure). For
every integer n ≥ 3 and every integer k ∈ {1, . . . , n − 2} such that (n − 1)m⊥ (S n−2 ) < 2(n − 1 − k),
(n)

m⊥ (S n−1 ) ≤ Jk

m⊥ (S n−2 ) :=


(n − 1 − k)(n − k)
.
n 2(n − 1 − k) − (n − 1) m⊥ (S n−2 )

(2)

For any anchor m⊥ (S n0 −1 ) ≤ βn0 = 1−cn0 /n0 with cn0 ∈ (k, k +1), iterating (2) linearizes identically
(k)
(k)
(k)
in the Möbius variable vn := (n − k)/(cn − k) as vn = vn0 + (n − n0 ), yielding for every n ≥ n0
m⊥ (S

n−1

)≤β

(k)

n−k
1
k + (k)
(n) := 1 −
n
vn0 + (n − n0 )

!

=1−

k+1
1
+O 2 .
n
n


(3)

Moreover, β (k) (n) attains the exact optimum of the (n − 1)-constraint hierarchical orthonormal-slice
linear program (Proposition 3.1). In particular, anchoring the k = 1 law at Theorem 1.1 (n0 = 4,
(1)
β4 = 6999/10000, v4 = 2500/167) yields, for every integer n ≥ 4,
334 n + 1665
2
1999
m⊥ (S n−1 ) ≤ β ∗ (n) := 1 −
=1− +
,
(4)
n(167 n + 1832)
n n(167 n + 1832)
3
4445
17004
5
6
giving m⊥ (S 4 ) ≤ 2000
2667 ≈ 0.749906 < 4 , m⊥ (S ) ≤ 5668 ≈ 0.784227, m⊥ (S ) ≤ 21007 ≈ 0.809444, and
m⊥ (S 7 ) ≤ 21007
25344 ≈ 0.828875.

Note that applying (2) at k = 1 directly to the known S 2 bound 3943/6250 already gives
m⊥ (S 3 ) ≤ 0.711791 < 3/4 and asymptotic codensity 2/n; the direct S 3 anchor 6999/10000 of
Theorem 1.1 lowers the n = 4 constant by 0.011891 and strictly sharpens the Möbius denominator
(1)
(v4 = 14.970 vs. 20.088) in every dimension n ≥ 4.
Theorem 1.3 (Basis-Avoiding Extrema of Exceptional Root Systems F4 , E7 , and E8 ). Let α(X)
denote the maximum cardinality of an orthonormal-basis-avoiding subset of a finite ray configuration
X ⊂ S n−1 (so m⊥ (S n−1 ) ≤ α(X)/|X|). For the projective root configurations F4 -24, E7 -63, and
E8 -120:
1. F4 -24 on S 3 (24 rays, 24 bases, 5,808,671 admissible subsets): α(F4 -24) = 17 (τ = 7), giving
m⊥ (S 3 ) ≤ 17/24 ≈ 0.708333. Even full S 3 harmonic GFCN duality on F4 -24 alone remains
fixed at 17/24.
2. E7 -63 on S 6 (63 rays, 135 bases, 30-regular orthogonality graph): α(E7 -63) = 53 (τ = 10,
verified independently by HiGHS MILP and CaDiCaL SAT), giving the direct finite-probe bound
m⊥ (S 6 ) ≤ 53/63 ≈ 0.841270 < 6/7.
3. E8 -120 on S 7 (120 rays, 2,025 bases, strongly regular orthogonality graph srg(120, 63, 30, 36)):
combining α(E7 -63) = 53 on orthogonal neighborhoods with the Hoffman eigenvalue lower bound
proves α(E8 -120) ≤ 103 (m⊥ (S 7 ) ≤ 103/120 ≈ 0.858333 < 7/8), paired with an explicit 22-ray
hitting set proving α(E8 -120) ≥ 98.
For m⊥ (S 6 ) and m⊥ (S 7 ), the lifted bounds β ∗ (7) ≈ 0.809444 and β ∗ (8) ≈ 0.828875 from
Theorem 1.2 are sharper than the direct vertex-counting bounds 53/63 and 103/120; Theorem 1.3(2)–
(3) is nevertheless of independent combinatorial interest as an exact/spectral determination of α(X)
on exceptional root systems and demonstrates the Hoffman–SRG orthogonal-slice method.
3


Table 1: Explicit upper bounds on m⊥ (S n−1 ) for n ≥ 4: open equatorial belt σn−1 (Bn ), trivial
/ Castro-Silva bound (n − 1)/n, linear Cauchy–Schwarz lift 1 − 3001/(2500n), our closed-form
Integral–Jensen Möbius bound β ∗ (n) from (4), scaled codensity n(1 − β ∗ (n)) → 2, and fraction of
the belt-to-trivial gap closed.

2

n

Sphere

Belt σn−1 (Bn )

Trivial

CS Lift

Exact β ∗ (n)

β ∗ (n)

n(1 − β ∗ (n)) Gap Closed

4
5
6
7
8
9
10
12
20
50

S3
S4
S5
S6
S7
S8
S9
S 11
S 19
S 49

0.608998
0.626099
0.636783
0.644082
0.649383
0.653406
0.656564
0.661199
0.670123
0.677777

0.750000
0.800000
0.833333
0.857143
0.875000
0.888889
0.900000
0.916667
0.950000
0.980000

0.699900
0.759920
0.799933
0.828514
0.849950
0.866622
0.879960
0.899967
0.939980
0.975992

6999
10000
2000
2667
4445
5668
17004
21007
21007
25344
2816
3335
6003
7004
13453
15344
19019
20688
98147
101820

0.699900
0.749906
0.784227
0.809444
0.828875
0.844378
0.857082
0.876760
0.919325
0.963927

1.2004
1.2505
1.2946
1.3339
1.3690
1.4006
1.4292
1.4789
1.6135
1.8037

35.5%
28.8%
25.0%
22.4%
20.4%
18.9%
17.6%
15.6%
11.0%
5.3%

Chebyshev–Gegenbauer Harmonic GFCN Duality on S 3

We now develop the harmonic duality framework on S 3 (n = 4), where the zonal spherical harmonics
simplify to second-kind Chebyshev polynomials.

2.1

Even Chebyshev–Gegenbauer polynomials and the O(1/k) tail

On S n−1 , the zonal spherical harmonics of degree m are proportional to the Gegenbauer polynomials
(λ)
(n)
Cm (t) with λ = (n − 2)/2, normalized so that Φm (1) = 1. For n = 4 (S 3 ), we have λ = 1, and the
Gegenbauer polynomials coincide identically with the Chebyshev polynomials of the second kind:
(1)
Cm
(t) = Um (t),

sin (m + 1)θ
Um (cos θ) =
,
sin θ


Um (1) = m + 1.

Hence the normalized even zonal spherical harmonics on S 3 are
sin (2k + 1)θ
U2k (t)
(4)
=
Φ2k (t) =
2k + 1


(2k + 1) sin θ

(t = cos θ ∈ [−1, 1], k ≥ 0).

(5)

Lemma 2.1 (Exact integer recurrence in c = t2 ). Define polynomials Qk (c) by Q0 (c) = 1, Q1 (c) =
4c − 1, and
Qk+2 (c) = (4c − 2) Qk+1 (c) − Qk (c)
(k ≥ 0).
(6)
Then Qk (t2 ) = U2k (t) for every integer k ≥ 0 and every t ∈ R.
Proof. From the standard recurrence Um+2 (t) = 2t Um+1 (t) − Um (t) with U0 (t) = 1, U1 (t) = 2t, we
have U2 (t) = 4t2 − 1 = Q1 (t2 ). For k ≥ 0, substituting 2t U2k+1 (t) = U2k+2 (t) + U2k (t) into
U2k+4 (t) = 2t U2k+3 (t) − U2k+2 (t) = 2t 2t U2k+2 (t) − U2k+1 (t) − U2k+2 (t)


gives U2k+4 (t) = (4t2 − 2) U2k+2 (t) − U2k (t), matching (6) by induction.
√
Compared with S 2 (where Legendre decay is O(1/ k)), the S 3 zonal harmonics decay as O(1/k)
and admit a one-line elementary tail bound with no transcendental constants:
Lemma 2.2 (Elementary O(1/k) infinite-tail bound). For every c ∈ [0, 1) and every integer k ≥ 0,
√
|U2k ( c)|
1
(4) √
√
Φ2k ( c) =
≤
.
(7)
2k + 1
(2k + 1) 1 − c

4


Consequently, for any finite collection of squared cosines c ∈ C ⊂ [0, 1), real weights {Wc }c∈C , scalar
a > 0, and cutoff K0 ∈ N, if
!

S1 S2 :=

X

X |Wc |

|Wc |

!

1−c
c∈C

c∈C

≤ (2K0 + 3)2 a2 ,

(8)

P
(4) √
then H(2k) := a + c∈C Wc Φ2k ( c) ≥ 0 for every integer k ≥ K0 + 1.
√
√
Proof. Write c = cos θ with θ ∈ (0, π/2], so sin θ = 1 − c > 0. By (5) and | sin((2k + 1)θ)| ≤ 1, we
immediately
√obtain (7). For any k ≥ K0 + 1, applying the triangle inequality and Cauchy–Schwarz

to

p

|W |

|Wc | · √1−cc gives
X

(4) √
Wc Φ2k ( c)

c∈C

√
√
1 X |Wc |
S1 S2
S1 S2
√
≤
≤
≤ a,
≤
2k + 1 c∈C 1 − c
2k + 1
2K0 + 3

where the final inequality is (8). Hence H(2k) ≥ a − a = 0 for all k ≥ K0 + 1.

2.2

Master Harmonic GFCN Duality Theorem on S 3

Let A ⊂ S 3 be measurable and orthonormal-basis-avoiding with density d = σ3 (A). Replacing A
by A ∪ (−A) preserves the basis-avoiding property and can only increase σ3 (A), so we may assume
A = −A is antipodally symmetric. Expand f = 1A ∈ L2 (S 3 ) in the orthogonal O(4)-harmonic
L
P∞
3
decomposition L2 (S 3 ) = ∞
m=0 Hm (S ) as f =
k=0 f2k (odd components vanish by A = −A). Put
c2k := ∥f2k ∥2L2 (S 3 ) ≥ 0. By Parseval’s identity,
c0 =

2

Z
S3

f dσ3

= d2 ,

∞
X

c2k = ∥f ∥2L2 (S 3 ) = d =⇒

k=0

∞
X

c2k = d − c0 .

(9)

k=1

For any pair of unit vectors u, v ∈ S 3 with squared cosine c = (u · v)2 , the Funk–Hecke / addition
formula for spherical harmonics gives the O(4)-averaged pair correlation
√
Z
∞
∞
X
X
U2k ( c)
(4) √
pA (c) :=
.
(10)
1gu∈A 1gv∈A dg =
c2k Φ2k ( c) = c0 +
c2k
2k + 1
O(4)
k=0
k=1
Theorem 2.3 (Harmonic GFCN Master Duality on S 3 ). Let X = {r0 , . . . , rN −1 } ⊂ S 3 be a finite
set of unit rays with orthonormal 4-bases B(X), and let I(X) = {M ⊂ {0, . . . , N − 1} : ∀b ∈
−1
B(X), b ̸⊂ M } be the family of basis-avoiding masks. Assign real ray weights {αi }N
i=0 and pair
weights {βij }0≤i<j<N , and define
K :=

N
−1
X
i=0

αi ,

W :=

X

Wc :=

βij ,

0≤i<j<N

X

βij ,

0≤i<j<N
(ri ·rj )2 =c

and the exact discrete combinatorial maximum




B := max 

M ∈I(X)

X
i∈M

αi +

X
i<j
i,j∈M



βij 
.

P
(4) √
Suppose a > 0 satisfies K − a > 0, W + a > 0, and H(2k) := a + c Wc Φ2k ( c) ≥ 0 for every
integer k ≥ 1. Then every measurable orthonormal-basis-avoiding set A ⊂ S 3 with density d = σ3 (A)
satisfies
(W + a) d2 + (K − a) d ≤ B.
(11)

Consequently, if du > 0 satisfies (W + a) d2u + (K − a) du > B, then m⊥ (S 3 ) < du .
5


Proof. Assume A = −A without loss of generality. For every g ∈ O(4), the subset M (g) := {i : gri ∈
A} belongs to I(X) because g is orthogonal and A avoids all orthonormal 4-bases. Hence
X
i∈M (g)

αi +

X

βij ≤ B

(∀ g ∈ O(4)).

i<j
i,j∈M (g)

Integrating over Haar-random g ∈ O(4) and substituting (10) yields
Kd +

X

Wc pA (c) = Kd + W c0 +

c

Using H(2k) = a +
from (9), we obtain

∞
X
k=1

c2k

X

(4) √
Wc Φ2k ( c) ≤ B.

c

P∞
(4) √
c Wc Φ2k ( c) ≥ 0 and c2k ≥ 0 for all k ≥ 1, together with
k=1 c2k = d − c0

P

Kd + W c0 − a(d − c0 ) = Kd + W c0 +

∞
X

c2k (−a) ≤ Kd + W c0 +

k=1

∞
X
k=1

c2k

X

(4) √
Wc Φ2k ( c) ≤ B.

c

Since c0 = d2 and W + a > 0, this simplifies directly to (W + a)d2 + (K − a)d ≤ B. As t 7→
(W + a)t2 + (K − a)t is strictly increasing on [0, ∞), the strict inequality (W + a)d2u + (K − a)du > B
forces d < du , and taking the supremum over all admissible A gives m⊥ (S 3 ) ≤ du .

2.3

The 28-ray probe X28 , controlled ablation, and proof of Theorem 1.1

Start from the 24 projective rays of the F4 root system (equivalently the 24-cell vertices / real 2-qubit
stabilizer rays StabR (2)): the 4 coordinate axes 2ei , the 8 half-integer vectors (1, ±1, ±1, ±1), and
the 12 edge-midpoint rays (1, ±1, 0, 0) and coordinate permutations. Adjoin the 4 orthogonal-plane
rotated integer rays
r24 = (2, 1, 0, 0),

r25 = (1, −2, 0, 0),

r26 = (0, 0, 2, 1),

r27 = (0, 0, 1, −2),

producing X28 ⊂ S 3 (after normalizing each integer representative). The configuration X28 has 29
orthonormal 4-bases (24 inside F4 plus 5 new bases combining the orthogonal planes {x3 = x4 = 0}
and {x1 = x2 = 0}) and is preserved by the 16-element projective orthogonal symmetry group
G16 ⊂ P O(4) = O(4)/{±I} (order 32 as a matrix subgroup of O(4), acting on projective rays with
order 16) generated by (x, y, z, w) 7→ (−y, x, z, w), (x, y, −w, z), and (z, w, x, y). Under G16 , the 28
rays partition into 5 orbits, the 28
2 = 378 pairs partition into 41 orbits spanning exactly 10 rational
squared cosines
o
n
1 1 1 1 2 9 1 4 9
C(X28 ) = 0, 20
, 10 , 5 , 4 , 5 , 20 , 2 , 5 , 10 ,
all with denominator dividing 20, and the 77,305,071 admissible masks collapse to 4,844,434 canonical
G16 -orbits.
Controlled ablation and angular landscape. To isolate the source of the improvement below
17/24 and 7/10, we performed controlled ablations on F4 -24 and on the one-parameter family
X28 (a, b) = F4 ∪ {(a, b, 0, 0), (b, −a, 0, 0), (0, 0, a, b), (0, 0, b, −a)} (0 <
b < a) parameterized by the

reflection-folded angle θ(a, b) := min arctan(b/a), 45◦ − arctan(b/a) ∈ [0◦ , 22.5◦ ] (Table 2).
Notably, X28 (3, 1) is congruent to X28 (2, 1) under the 45◦ rotation in W (F4 ) and reproduces
∗
d = 0.69978884 identically to machine precision. On F4 -24 alone, the unique α = 17 extremal pair
profile (p0 , p1 , p2 ) = (48/108, 48/96, 40/72) = (4/9, 1/2, 5/9) is already harmonically realizable on S 3 ,
explaining why harmonics yield zero gain on F4 -24 alone. Conversely, adjoining the 4 rotated rays
without harmonic constraints leaves the k ≤ 2 GFCN optimum unchanged at 17/24. Only the joint
interaction of the new cosines {1/20, 1/10, 1/5, 2/5, 9/20, 4/5, 9/10} with Chebyshev–Gegenbauer
positivity improves upon both 17/24 and 7/10.
6


Table 2: Controlled ablation isolating the synergy between the 4-ray extension X28 and S 3 Chebyshev–
Gegenbauer harmonics, plus the angular sweep across X28 (a, b).
Configuration & Relaxation
F4 -24, pure vertex counting (α = 17)
F4 -24, full S 3 Harmonic GFCN (L = 120)
X28 (2, 1), pure vertex counting (α = 20)
X28 (2, 1), pure GFCN (k ≤ 2, no harmonics)
X28 (3, 2) (θ = 11.31◦ ), Harmonic GFCN
X28 (5, 2) (θ = 21.80◦ ), Harmonic GFCN
X28 (2, 1) (θ = 18.43◦ ), Harmonic GFCN

Rays / Bases

LP Optimum d∗

Certified Bound Gain vs 17/24

24/24
24/24
28/29
28/29
28/29
28/29
28/29

0.70833333 (17/24)
0.70833333 (17/24)
0.71428571 (5/7)
0.70833333 (17/24)
0.70271852
0.70042483
0.69978884

17/24
17/24
5/7
17/24
—
—
6999/10000

0
0
−0.00595
0
+0.00561
+0.00791
+0.00843

Proof of Theorem 1.1. We apply Theorem 2.3 to X28 with the explicit integer ray weights {αi } and
pair weights {βij } (scaled by 106 ) listed in full in Appendix A. Exact integer summation yields
K = 1,039,300,

W = −39,272,

a = 39,500,

W + a = 228 > 0,

K − a = 999,800 > 0.

1. Zero-symmetry-trust exhaustive combinatorial maximum. A standalone 64-bit integer C scan
(scripts/verify_raw_masks_s3.c) over all 228 = 268,435,456 raw subsets of X28 —making
zero use of G16 symmetry—confirms exactly 77,305,071 admissible masks, maximum cardinality
α(X28 ) = 20, and exact integer maximum B = 699,810 (attained, e.g., at bitmask 220,720,093).
2. Finite harmonic positivity (1 ≤ k ≤ 33). Write c = nc /20 with nc ranging over the 10 integers
0, 1, 2, 4, 5, 8, 9, 10, 16, 18. Then the rescaled polynomials Rk (nc ) := 5k Qk (nc /20) satisfy R0 = 1,
R1 = nc − 5, and Rk+2 = (nc − 10)Rk+1 − 25Rk . Exact integer evaluation (Lean 4.36.0 theorem
x28_all_33_harmonics_positive) confirms
(2k + 1)5k H(2k) = a(2k + 1)5k +

X

Wc Rk (20c) > 0

(∀ k ∈ {1, . . . , 33}),

c

with minimum min1≤k≤33 H(2k) ≈ +204.28 > 0 attained at k = 5 (degree 10).
3. Infinite harmonic tail (k ≥ 34). From the 10 grouped weights Wc in Table 7, exact rational
P
P
summation gives S1 = c |Wc | = 1,832,664 and S2 = c |Wc |/(1 − c) = 5,778,039,659/1,881 ≈
3,071,791.42, whence
S1 S2
23,221,941,389,521
=
≈ 0.757848 < 1.
(2 · 33 + 3)2 a2
30,641,944,781,250
By Lemma 2.2, H(2k) ≥ 0 for every integer k ≥ 34.
4. Quadratic conclusion. Evaluating (11) at du = 6999/10000 gives
(W + a) 69992 + (K − a) 6999 · 10000 − B · 100002 = 6,171,240,228 > 0
(slack +61.7124 at du = 6999/10000; exact quadratic root 0.69983830). By Theorem 2.3,
m⊥ (S 3 ) ≤ 6999/10000 < 7/10.

3

The General k-Staircase Integral–Jensen Slice-Lifting Law

We now prove Theorem 1.2 and establish its exact optimality for the full hierarchical orthonormal-slice
linear program at every integer codensity level k ≥ 1.

7


3.1

Proof of the k-staircase inequality and Möbius linearization

Proof of Theorem 1.2. Let n ≥ 3, fix an integer k ∈ {1, . . . , n − 2}, and set r := n − 1 − k ∈
{1, . . . , n−2}. Let A ⊂ S n−1 be measurable and orthonormal-basis-avoiding with density d = σn−1 (A).
Draw a Haar-random orthogonal matrix g ∈ O(n) with columns (ge1 , . . . , gen ), and consider the
integer-valued random variable
X(g) :=

n
X

1gei ∈A ∈ {0, 1, . . . , n − 1}.

i=1

For every integer m ∈ Z, the product (m − r)(m − r − 1) ≥ 0 is nonnegative (both factors are ≤ 0
for m ≤ r, and both are ≥ 0 for m ≥ r + 1). Expanding yields the pointwise inequality
X(g) X(g) − 1 ≥ 2r X(g) − r(r + 1)


(∀ g ∈ O(n)).

(12)

Let p⊥ (A) := O(n) 1ge1 ∈A 1ge2 ∈A dg denote the orthogonal-pair density of A. By O(n)-invariance,
R
R
R
P
i̸=j O(n) 1gei ∈A 1gej ∈A dg = n(n − 1) p⊥ (A).
O(n) X(g) dg = nd and O(n) X(g)(X(g) − 1) dg =
Integrating (12) over O(n) therefore gives
R

n(n − 1) p⊥ (A) ≥ 2rnd − r(r + 1).

(13)

On the other hand, the unique O(n)-invariant probability measure on the Stiefel manifold
V2 (Rn ) = {(v, w) ∈ S n−1 × S n−1 : v ⊥ w} disintegrates as dσn−1 (v) dσn−2,v (w), where σn−2,v is the
normalized surface measure on the equatorial subsphere Svn−2 := S n−1 ∩ v ⊥ ∼
= S n−2 . By Fubini–
n−2
n−1
Tonelli, A ∩ Sv
is σn−2,v -measurable for σn−1 -a.e. v ∈ S
. Whenever v ∈ A, the slice A ∩ Svn−2
⊥
cannot contain any orthonormal (n − 1)-basis of v (otherwise adjoining v yields an orthonormal
n-basis inside A), so σn−2,v (A ∩ Svn−2 ) ≤ m⊥ (S n−2 ) for σn−1 -a.e. v ∈ A. Hence
p⊥ (A) =

Z
S n−1

1v∈A σn−2,v (A ∩ Svn−2 ) dσn−1 (v) ≤ d · m⊥ (S n−2 ).

(14)

Combining (13) and (14) gives
n 2r − (n − 1) m⊥ (S n−2 ) d ≤ r(r + 1).


Under the hypothesis (n − 1)m⊥ (S n−2 ) < 2r (which holds automatically for k = 1 by (1) since
(n − 1)m⊥ (S n−2 ) ≤ n − 2 < 2(n − 2)), dividing through and taking the supremum over A yields (2).
n−1
Exact Möbius linearization for every k ≥ 1. Write βn−1 = 1 − cn−1
with cn−1 ∈ (k, k + 1),

(n)

and let βn = Jk (βn−1 ) with cn := n(1 − βn ). Since r = n − 1 − k, the denominator in (2) equals


2(n − 1 − k) − (n − 1) 1 −

cn−1
n−1


= n − 2k − 1 + cn−1 = (n − k − 1) + (cn−1 − k) > 0,

and direct algebra gives
cn = n −

n cn−1 − k(k + 1)
(n − 1 − k)(n − k)
=
.
(n − k − 1) + (cn−1 − k)
(n − k − 1) + (cn−1 − k)

(15)

Subtracting k from both sides yields
cn − k =

(n − k)(cn−1 − k)
.
(n − 1 − k) + (cn−1 − k)

n−1 −k)(k+1−cn−1 )
Hence cn ∈ (k, k + 1) is preserved inductively (with cn − cn−1 = (c(n−k−1)+(c
> 0, strictly
n−1 −k)
dominating linear Cauchy–Schwarz lifting cn = cn−1 at every step), and taking reciprocals with
(k)
vn := cn−k
linearizes (15) identically into
n −k

vn(k) =

n−k
n−1−k
(k)
=
+ 1 = vn−1 + 1.
cn − k
cn−1 − k
8


(k)

(k)

Consequently, vn = vn0 + (n − n0 ) for all n ≥ n0 , giving (3). Anchoring the k = 1 law at n0 = 4
(1)
2500
with β4 = 6999/10000 gives c4 = 3001/2500, c4 − 1 = 501/2500, and v4 = 3·2500
501 = 167 . Therefore,
for every n ≥ 4,
vn(1) =

2500
167 n + 1832
+ (n − 4) =
,
167
167

cn = 1 +

167(n − 1)
334 n + 1665
=
,
167 n + 1832
167 n + 1832
(n)

334 n+1665
and β ∗ (n) = 1 − cn /n = 1 − n(167
n+1832) , proving (4). Monotonicity of Jk
induction for all n ≥ n0 .

3.2

in β completes the

Exact optimality for the hierarchical orthonormal-slice LP

One might ask whether conditioning on t ≥ 2 orthogonal vectors e1 , . . . , et ∈ A simultaneously
(yielding P(et+1 ∈ A | e1 , . . . , et ∈ A) ≤ βn−t ) can surpass (3). The following proposition proves that
at every staircase level k ≥ 1, the single-step Integral–Jensen bound is already the exact optimum of
the full (n − 1)-constraint slice LP.
Proposition 3.1 (Exact optimality of k-staircase Integral–Jensen lifting). Fix k ≥ 1 and an anchor
βn0 = 1−cn0 /n0 with cn0 ∈ (k, k +1), and let βm = β (k) (m) (n0 ≤ m < n) be the Möbius sequence (3).

1
Suppose further that for 1 ≤ m < n0 , the known bounds βm satisfy βm ≥ 1 − m
k + (k) m−k
vn0 −(n0 −m)

whenever m > k (which holds for k = 1, n0 = 4, β4 = 6999/10000, β3 ≥ 3943/6250, β2 = 1/2,
β1 = 0). Consider the (n − 1)-constraint hierarchical orthonormal-slice linear program over probability
distributions (p0 , . . . , pn−1 ):
X
1 n−1
max
j pj
p0 ,...,pn−1 ≥0 n
j=0

s.t.

n−1
X

pj = 1,

j=0

n−1
X
j=0

j
t

!

j − t − (n − t)βn−t pj ≤ 0


(1 ≤ t ≤ n − 1). (16)

Then the exact maximum of (16) equals β (k) (n) identically, attained by the two-point distribution
supported on {n − 1 − k, n − k}.
Proof. Upper bound purely in terms of pj . Let p = (p0 , . . . , pn−1 ) be any feasible point of (16), and
P
put D := n−1
j=0 jpj and r := n − 1 − k. The t = 1 constraint of (16) states
n−1
X

j(j − 1) pj ≤ (n − 1)βn−1

j=0

n−1
X

j pj = (n − 1)βn−1 D.

j=0

On the other hand, summing the pointwise integer inequality j(j − 1) ≥ 2rj − r(r + 1) against pj ≥ 0
P
and using n−1
j=0 pj = 1 yields
n−1
X
j=0

j(j − 1) pj ≥ 2r

n−1
X

j pj − r(r + 1)

j=0

n−1
X

pj = 2rD − r(r + 1).

j=0

Combining the two displays gives 2r − (n − 1)βn−1 D ≤ r(r + 1), so the objective satisfies


D
r(r + 1)
(n)
 = Jk (βn−1 ) = β (k) (n).
≤
n
n 2r − (n − 1)βn−1
Primal feasibility of the two-point distribution. Put pn−k = θ, pn−1−k = 1 − θ, and pj = 0 for
(k)
all other j, where θ := (k + 1) − cn ∈ (0, 1), so 1 − θ = cn − k = (n − k)/vn and the objective


n−k−(1−θ)
is n1 (n − k)θ + (n − 1 − k)(1 − θ) =
= 1 − cnn = β (k) (n). For any t > n − k, jt = 0
n
on {n − 1 − k, n − k} so the constraint holds identically; for t = n − k, the constraint reduces to

9


n−k
n−k
1 ≤ t ≤ n − k − 1, using n−k
= n−k−t
n−k (0− kβk )θ ≤ 0, which holds since βk ≥ 0. For every
t+1
t+1
t ,

n−1−k
n−1−k
n−1−k−t n−1−k
n−k−t n−k
= t+1
, and
= n−k
yields
t+1
t
t
t
j 

t + 1 j t+1 pj
n − k − t (n − k)θ + (n − 1 − k − t)(1 − θ)
=
P j
n−t
n−t
(n − k)θ + (n − k − t)(1 − θ)
j t pj
P

(n − k − t)(1 − θ)
1
k+
.
=1−
n−t
(n − k) − t(1 − θ)


(k)

(k)


(k)

Since 1 − θ = (n − k)/vn and vn − t = vn−t by the Möbius law, the inner fraction simplifies
identically to n−k−t
= n−k−t
(k)
(k) . For 1 ≤ t ≤ n − n0 , this equals cn−t − k, so the left-hand side equals
vn −t

vn−t
(k)
/(n − t) = β (n − t) with exact equality. For n − n

1 − cn−t
0 < t ≤ n − k − 1 (so k < n − t < n0 ),
the hypothesis on βn−t ensures the left-hand side is ≤ βn−t . Specifically, for k = 1 and n0 = 4
(1)
3943
(v4 = 2500/167), at t = n − 3 we get 1 − 13 (1 + (1)2 ) = 4332
6999 ≈ 0.618946 < 6250 ≤ β3 , and at
v4 −1
1
1
)
<
=
β
.
Hence
this two-point distribution is feasible for all
2
(1)
2
v4 −2
1 ≤ t ≤ n − 1, proving the optimum equals β (k) (n).

t = n − 2 we get 1 − 21 (1 +

Remark 3.2 (Infinite phase staircase of slice-conditioning barriers). Proposition 3.1 characterizes
the exact power and limitation of single-frame hierarchical slice conditioning: each integer curve
1 − k/n (k = 1, 2, 3, . . . ) is an unstable threshold and 1 − (k + 1)/n is its attracting ceiling. Crossing
1 − 1/n at any single dimension (such as S 2 or S 3 ) cascades automatically to 1 − 2/n + O(n−2 ), but
breaching 1 − 2/n in high dimensions requires either a direct higher-dimensional geometric/harmonic
probe achieving cn0 > 2 (which would then cascade to 1 − 3/n + O(n−2 ) by Theorem 1.2 at k = 2)
or multi-frame correlation constraints.

Basis-Avoiding Extrema of Exceptional Root Systems F4 , E7 , and
E8

4

Independent of dimension lifting, the exceptional root systems F4 , E7 , and E8 provide dense, highly
symmetric finite projective orthonormal-basis configurations in dimensions n = 4, 7, 8. For any finite
P
configuration X ⊂ S n−1 of N rays, averaging r∈X 1gr∈A ≤ α(X) over Haar-random g ∈ O(n) gives
m⊥ (S n−1 ) ≤ α(X)/N .

4.1

F4 -24 on S 3 (α = 17) and E7 -63 on S 6 (α = 53)

• F4 -24 (S 3 ): The 24 projective rays of the F4 root system form 24 orthonormal 4-bases.
Exhaustive 64-bit C enumeration over all 224 subsets confirms 5,808,671 admissible masks and
exact α(F4 -24) = 17 (τ = 7), yielding m⊥ (S 3 ) ≤ 17/24 ≈ 0.708333. The 7-ray hitting-set
witness {1, 5, 8, 10, 13, 19, 20} is kernel-verified in Lean 4.36.0.
• E7 -63 (S 6 ): Inside R8 , take the 120 projective rays of the E8 root system (scaled to norm squared
8): the 56 rays of shape (±2, ±2, 06 ) and the 64 rays of shape (1, ±1, . . . , ±1) with an even
number of minus signs. Selecting the orthogonal complement of r0 = (2, −2, 0, 0, 0, 0, 0, 0) yields
the 63 projective rays of E7 inside the 7-dimensional hyperplane {x ∈ R8 : x0 = x1 } ∼
= R7 . Every
ray is orthogonal to exactly 30 others, and the 63 rays form exactly 135 orthonormal 7-bases (all
verified in Lean 4.36.0). Solving the exact set-cover MILP via HiGHS (optimality gap 0.0) and
independently proving UNSAT of τ ≤ 9 via CaDiCaL 195 (19.9 s) establish exact τ (E7 -63) = 10
and α(E7 -63) = 53, yielding the direct finite-probe bound m⊥ (S 6 ) ≤ 53/63 ≈ 0.841270 < 6/7.

10


4.2

A 3-line Hoffman–SRG proof of α(E8 -120) ≤ 103 on S 7

Direct SAT/MILP solvers stall on the 2,025 bases of E8 -120 because branch-and-bound lacks spectral
edge-density cuts. However, the orthogonality graph Γ(E8 ) on the 120 rays of E8 is the strongly
regular graph srg(120, 63, 30, 36) (every ray is orthogonal to 63 others; every orthogonal pair has
30 common orthogonal neighbors; every non-orthogonal pair has 36 common orthogonal neighbors;
verified exhaustively in scripts/verify_zero_float.py).
Proof of Theorem 1.3(3). The adjacency matrix AΓ of Γ(E8 ) = srg(120, 63, 30, 36) satisfies A2Γ +
6AΓ − 27I = 36J, so its eigenvalues are k = 63 (multiplicity 1, eigenvector 1), r = 3 (multiplicity 84),
and s = −9 (multiplicity 35). Let S ⊂ V (Γ(E8 )) be any orthonormal-basis-avoiding subset of size
m
m = |S| > 0, with indicator vector 1S and induced edge count e(Γ[S]). Decomposing 1S = 120
1+w
m(120−m)
m2
⊥
2
with w ⊥ 1 and ∥w∥2 = m − 120 =
, the Rayleigh quotient on 1 is bounded below by the
120
minimum eigenvalue s = −9:
2 e(Γ[S]) = 1⊤
S AΓ 1S = 63

m2
63 m2 − 9 m(120 − m)
m(3m − 45)
+ w⊤ AΓ w ≥
=
.
120
120
5

(17)

On the other hand, for every ray v ∈ S, its orthogonal neighborhood N (v) ⊂ V (Γ(E8 )) is isometric
to E7 -63, and S ∩ N (v) cannot contain any orthonormal 7-basis of v ⊥ (else adjoining v yields an
8-basis in S). By Theorem 1.3(2), |S ∩ N (v)| ≤ α(E7 -63) = 53 for every v ∈ S. Summing over v ∈ S
gives
X
2 e(Γ[S]) =
|S ∩ N (v)| ≤ 53 m.
(18)
v∈S

Combining (17) and (18) yields m(3m − 45) ≤ 265 m, whence 3m ≤ 310 and m ≤ ⌊310/3⌋ =
103. Hence α(E8 -120) ≤ 103 and m⊥ (S 7 ) ≤ 103/120 ≈ 0.858333 < 7/8. Finally, the explicit
22-ray hitting set {0, 1, 3, 5, 6, 9, 11, 12, 14, 16, 19, 20, 22, 25, 67, 75, 81, 82, 83, 87, 92, 115} (indexed in
certificates/s7_e8_120_cert.json) intersects all 2,025 bases, proving α(E8 -120) ≥ 98.

5

Formal Verification Architecture and Trust Boundaries

Every numerical claim in this work is backed by two independent verification layers in the public
MIT companion repository:
1. Standalone Init-only Lean 4.36.0 kernel formalization (lean/SnHarmonicGFCN/): Compiled with -DwarningAsError=true, zero external dependencies (no Mathlib), zero sorry, and
zero native_decide (AuditAxioms.lean confirms all 35 theorems depend solely on standard
Lean core axioms, with zero sorryAx, Lean.ofReduceBool, or Lean.trustCompiler). Crucially, in contrast to S 2 where K0 = 1160 modes required external verification [3], on S 3 our
5k -scaled pure-integer Chebyshev recurrence enables the Lean 4 kernel to verify all 33 finite
harmonic modes H(2k) > 0 (k = 1, . . . , 33) directly via decide, alongside:
• Algebra.lean: exact even-Chebyshev recurrence Qk (t2 ) = U2k (t), discrete Cauchy–
Schwarz over Z, S 3 infinite-tail monotonicity, master Harmonic-GFCN quadratic bound,
Cauchy–Schwarz recursive lifting, Integral–Jensen pointwise convexity, general k-staircase
Möbius linearization identity, k = 1 closed-form step β ∗ (n) 7→ β ∗ (n + 1), strict dominance
over Cauchy–Schwarz lifting, asymptotic codensity growth n(1 − β ∗ (n)) → 2, and the
Hoffman–SRG(120, 63, 30, 36) algebraic bound m ≤ 103.
• ProbeX28.lean: 28 rays projectively distinct, 29 valid orthonormal bases, exact verification
of all 378 pair cosines across the 41 orbits, exact weight totals (K, W, Wc ), all 33 finite
harmonic modes H(2k) > 0, exact Cauchy–Schwarz infinite tail at K0 = 33, quadratic
certificate m⊥ (S 3 ) < 6999/10000, and explicit closed-form checks for n = 4, 5, 6, 7, 8.

11


• RootSystems.lean: F4 -24 (24 bases + 7-ray witness), E7 -63 (63 rays in {x0 = x1 },
135 bases + 10-ray witness), and E8 -120 (120 rays of norm2 = 8, Type-1 and Type-2
W (D8 )-orbit orthogonal degree 63, exact SRG spectrum, and α ≤ 103).
2. AST-audited zero-float Python+C verifier (scripts/verify_zero_float.py, scripts/
verify_raw_masks_s3.c): Verified by pytest (tests/test_certificates.py, 4/4 passing)
to contain zero float literals, zero
float() calls, and zero floating-point library imports.

Independently enumerates all 28
=
20,475 quadruples for X28 , compiles and executes the
4
standalone 64-bit integer C scanner over all 228 raw subsets of X28 (77,305,071 admissible
masks, B = 699,810, zero symmetry assumptions) and all 224 raw subsets of F4 -24 (5,808,671
admissible masks, α = 17), verifies exact srg(120, 63, 30, 36) parameters on E8 -120, and checks
the exact Möbius sequence β ∗ (n) for n = 4, . . . , 30.
Explicit trust boundaries. The analytical framework (Haar integration on O(n), Parseval/Funk–
Hecke expansion (9)–(10), and Fubini disintegration on V2 (Rn )) is proved classically in Sections 2–3;
the Lean 4 kernel verifies every discrete algebraic, combinatorial, harmonic (k = 1, . . . , 33 and k ≥ 34),
Möbius lifting, and SRG spectral deduction. Two finite combinatorial extrema rest on exact integer
computation outside the Lean kernel: (i) the exhaustive 228 -mask maximum B = 699,810 on X28
(and 224 -mask α = 17 on F4 -24), audited by our standalone 110-line 64-bit integer C scanner with
zero symmetry trust; and (ii) α(E7 -63) = 53 (Theorem 1.3(2)), audited independently by both
HiGHS exact MILP and CaDiCaL 195 UNSAT (not required for Theorems 1.1–1.2).

6

Open Problems
1. Sharpening S 3 below 2/3 and closing the S 3 gap: Can a larger O(4)-symmetric probe
(e.g. extending X28 to 32–36 rays or incorporating 3-point O(3)-stabilizer constraints) push
m⊥ (S 3 ) below 2/3? Any sharpened anchor m⊥ (S 3 ) ≤ β4 immediately improves β ∗ (n) across
all n ≥ 4 via Theorem 1.2.
2. Climbing the staircase past 1−2/n: By Proposition 3.1, single-frame hierarchical slice lifting
from cn0 ∈ (1, 2) cannot cross the asymptotic codensity 2/n. Can direct S n−1 Harmonic GFCN
duality in some dimension n0 ≥ 5 (e.g. on D5 , E6 , E7 , E8 , or Λ24 ) achieve m⊥ (S n0 −1 ) < 1−2/n0
(which Theorem 1.2 at k = 2 would immediately cascade to 1 − 3/n + O(n−2 ) for all n ≥ n0 ),
or yield an effective constant c < 1 as in Zakharov [7]?
3. Exact value of α(E8 -120): Narrow the remaining gap 98 ≤ α(E8 -120) ≤ 103 via symmetrybroken PB-SAT or SDP-cut branch-and-bound.

References
[1] D. Castro-Silva, F. M. de Oliveira Filho, L. Slot, and F. Vallentin, A recursive Lovász theta number
for simplex-avoiding sets, Proc. Amer. Math. Soc. 150 (2022), 3307–3322, arXiv:2106.09360.
[2] D. Czifra, P. L. Erdős, P. Frankl, and D. Pálvölgyi, Orthonormal-basis-avoiding subsets of the
sphere, preprint (2026), arXiv:2611.23097.
[3] L. Eriksson, Spherical-Harmonic GFCN Duality for Orthonormal-Basis-Avoiding Sets on
S 2 , AIRR.SCIENCE Sovereign Record ARR-2026-5EM298P9SY8Q69BV (2026), https://airr.
science/papers/ARR-2026-5EM298P9SY8Q69BV/.
[4] P. Frankl and R. M. Wilson, Intersection theorems with geometric consequences, Combinatorica 1
(1981), 357–368.

12


[5] N. Williams and A. Constantin, On large non-Kochen–Specker sets on the two-sphere, preprint
(2025), arXiv:2403.05230.
[6] H. S. Witsenhausen, Spherical sets without orthogonal point pairs, Amer. Math. Monthly 81
(1974), 1101–1102.
[7] D. Zakharov, Measurable subsets of the sphere avoiding orthonormal bases, preprint (2025).

13


A

Complete Self-Contained Dual Certificate for X28 on S 3

To make Theorem 1.1 completely self-contained and verifiable solely from this manuscript, Tables 3–7
reproduce all 28 integer rays, all 29 orthonormal 4-bases, all 5 ray-orbit weights, all 41 pair-orbit
weights (per pair, scaled by 106 ), and the 10 grouped cosine weights Wc of certificates/s3_x28_
exact_cert.json (with K = 1,039,300, W = −39,272, a = 39,500, K0 = 33, and B = 699,810).
Table 3: The 28 integer ray representatives of X28 = F4 -24 ∪ {r24 , r25 , r26 , r27 }.
i

ri

i

ri

i

ri

i

ri

0
1
2
3
4
5
6

(2, 0, 0, 0)
(0, 2, 0, 0)
(0, 0, 2, 0)
(0, 0, 0, 2)
(1, −1, −1, −1)
(1, −1, −1, 1)
(1, −1, 1, −1)

7
8
9
10
11
12
13

(1, −1, 1, 1)
(1, 1, −1, −1)
(1, 1, −1, 1)
(1, 1, 1, −1)
(1, 1, 1, 1)
(1, −1, 0, 0)
(1, 1, 0, 0)

14
15
16
17
18
19
20

(1, 0, −1, 0)
(1, 0, 1, 0)
(1, 0, 0, −1)
(1, 0, 0, 1)
(0, 1, −1, 0)
(0, 1, 1, 0)
(0, 1, 0, −1)

21
22
23
24
25
26
27

(0, 1, 0, 1)
(0, 0, 1, −1)
(0, 0, 1, 1)
(2, 1, 0, 0)
(1, −2, 0, 0)
(0, 0, 2, 1)
(0, 0, 1, −2)

Table 4: All 29 orthonormal 4-bases of X28 (0-indexed ray quadruples).
ID

Basis

ID

Basis

ID

Basis

B1
B2
B3
B4
B5
B6
B7
B8
B9
B10

{0, 1, 2, 3}
{0, 1, 22, 23}
{0, 1, 26, 27}
{0, 2, 20, 21}
{0, 3, 18, 19}
{1, 2, 16, 17}
{1, 3, 14, 15}
{2, 3, 12, 13}
{2, 3, 24, 25}
{4, 7, 9, 10}

B11
B12
B13
B14
B15
B16
B17
B18
B19
B20

{4, 7, 13, 22}
{4, 9, 15, 20}
{4, 10, 17, 18}
{5, 6, 8, 11}
{5, 6, 13, 23}
{5, 8, 15, 21}
{5, 11, 16, 18}
{6, 8, 17, 19}
{6, 11, 14, 20}
{7, 9, 16, 19}

B21
B22
B23
B24
B25
B26
B27
B28
B29

{7, 10, 14, 21}
{8, 11, 12, 22}
{9, 10, 12, 23}
{12, 13, 22, 23}
{12, 13, 26, 27}
{14, 15, 20, 21}
{16, 17, 18, 19}
{22, 23, 24, 25}
{24, 25, 26, 27}

Table 5: The 5 G16 -ray orbits and per-ray integer weights (

r |Rr |αr = K = 1,039,300).

P

Orbit

Size

Ray indices

R0
R1
R2
R3
R4

4
8
4
8
4

{0, 1, 2, 3}
{4, 5, 6, 7, 8, 9, 10, 11}
{12, 13, 22, 23}
{14, 15, 16, 17, 18, 19, 20, 21}
{24, 25, 26, 27}

14

Per-ray αr

Orbit total

+143227
−58318
+78086
−55611
+266370

+572908
−466544
+312344
−444888
+1065480


Table 6: All 41 G16 -pair orbits of X28 , representative pair, exact squared cosine c, and per-pair
P
integer weight βp ( p |Pp |βp = W = −39,272).
Orbit

|Pp |

Rep.

c

Per-pair βp

Orbit

|Pp |

Rep.

c

P0
P1
P2
P3
P4
P5
P6
P7
P8
P9
P10
P11
P12
P13
P14
P15
P16
P17
P18
P19
P20

2
4
16
16
4
4
16
16
8
4
4
8
16
4
4
4
16
16
16
16
8

(0, 1)
(0, 2)
(0, 4)
(0, 8)
(0, 12)
(0, 13)
(0, 14)
(0, 18)
(0, 22)
(0, 24)
(0, 25)
(0, 26)
(4, 5)
(4, 7)
(4, 9)
(4, 10)
(4, 12)
(4, 13)
(4, 14)
(4, 15)
(4, 16)

0
0
1/4
1/4
1/2
1/2
1/2
0
0
4/5
1/5
0
1/4
0
0
0
1/2
0
1/2
0
1/2

+23858
−26230
+7186
+7186
+31590
−61514
+4197
+11929
+145
−24678
−117783
−28517
+685
+12291
+15688
+13270
+2411
+9241
−5067
+5160
−2649

P21
P22
P23
P24
P25
P26
P27
P28
P29
P30
P31
P32
P33
P34
P35
P36
P37
P38
P39
P40

8
8
8
16
16
2
16
16
4
4
4
8
4
16
4
4
16
16
2
4

(4, 17)
(4, 18)
(4, 19)
(4, 24)
(4, 25)
(12, 13)
(12, 14)
(12, 18)
(12, 22)
(12, 24)
(12, 25)
(12, 26)
(14, 15)
(14, 16)
(14, 20)
(14, 21)
(14, 24)
(14, 25)
(24, 25)
(24, 26)

0
0
1/2
1/20
9/20
0
1/4
1/4
0
1/10
9/10
0
0
1/4
0
0
2/5
1/10
0
0

Per-pair βp
+5160
+5160
−2649
+7186
+7186
+24761
+4197
+4197
−11005
−85919
+7186
−11879
+12892
+585
+12969
+15387
+7186
+7186
−6811
−77012

Table 7: Grouped exact cosine weights Wc across the 10 squared cosines of X28 (S1 =
P
1,832,664, S2 = c |Wc |/(1 − c) = 5,778,039,659/1,881).
c

20c

Wc

|Wc |

|Wc |/(1 − c)

0
1/20
1/10
1/5
1/4
2/5
9/20
1/2
4/5
9/10

0
1
2
4
5
8
9
10
16
18

+138448
+114976
−228700
−471132
+384576
+114976
+114976
−137424
−98712
+28744

138448
114976
228700
471132
384576
114976
114976
137424
98712
28744

138448
2299520/19
2287000/9
588915
512768
574880/3
2299520/11
274848
493560
287440

15

c |Wc | =

P
