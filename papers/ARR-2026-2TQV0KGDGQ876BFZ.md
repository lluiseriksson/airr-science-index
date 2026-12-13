# Factorized Cartan-Inverse Infinite-Irrep Tails for SU(N) Heat Kernels, Exact S^3 Bessel-Ratio Glauber-Stein Conditioning with Watson-Product Monotonicity, and the Q_4 Krawtchouk Isomorphism of the Four-Dimensional D_4 Star Block

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2TQV0KGDGQ876BFZ/](https://airr.science/papers/ARR-2026-2TQV0KGDGQ876BFZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2TQV0KGDGQ876BFZ/ARR-2026-2TQV0KGDGQ876BFZ-v1.pdf](https://airr.science/papers/ARR-2026-2TQV0KGDGQ876BFZ/ARR-2026-2TQV0KGDGQ876BFZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2TQV0KGDGQ876BFZ` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, SU(N) heat kernel, inverse Cartan matrix, Watson Bessel product formula, Glauber-Stein conditioning, 4D D4 lattice, Krawtchouk polynomials, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.07/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262tqv0kgdgq876bfz.v1](https://n2t.net/ark:/77985/a1arr20262tqv0kgdgq876bfz.v1)

## How to Cite

> Lluis Eriksson (2026). Factorized Cartan-Inverse Infinite-Irrep Tails for SU(N) Heat Kernels, Exact S^3 Bessel-Ratio Glauber-Stein Conditioning with Watson-Product Monotonicity, and the Q_4 Krawtchouk Isomorphism of the Four-Dimensional D_4 Star Block. AIRR.SCIENCE, ARR-2026-2TQV0KGDGQ876BFZ (v1). https://airr.science/papers/ARR-2026-2TQV0KGDGQ876BFZ/

```bibtex
@article{arr_2026_2tqv0kgdgq876bfz,
  author  = {Lluis Eriksson},
  title   = {{Factorized Cartan-Inverse Infinite-Irrep Tails for SU(N) Heat Kernels, Exact S^3 Bessel-Ratio Glauber-Stein Conditioning with Watson-Product Monotonicity, and the Q_4 Krawtchouk Isomorphism of the Four-Dimensional D_4 Star Block}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2TQV0KGDGQ876BFZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-2TQV0KGDGQ876BFZ/},
}
```

## Abstract

We prove three self-contained structural theorems that eliminate key analytic and combinatorial bottlenecks in rigorous strong-to-intermediate coupling analysis of four-dimensional SU(N) lattice Yang-Mills theory on the D_4 lattice. First, for every N >= 2 we prove a three-line Factorized Cartan-Inverse Infinite-Irrep Tail Theorem: because every entry of the inverse Cartan matrix G = A_{N-1}^{-1} is strictly positive (G_{rs} = min(r,s)(N - max(r,s))/N > 0) and R(a) is the highest-weight summand of the tensor product of R(a_r omega_r), the infinite multi-dimensional SU(N) representation tail sum_{L(a) > L_cut} e^{-lambda C_2(a)} d_R(a)^p is bounded above with zero subtractions by the degree->L_cut coefficient of a product of N - 1 explicit one-dimensional positive generating series built from exact rectangular Weyl dimensions d(k omega_r), requiring only O(N L_cut^2) propagation operations (after O(N(K_0 - L_cut)) one-dimensional tail preprocessing) even at large N (SU(4) through SU(10)). Second, on S^3 ~= SU(2) we analyze the normalized modified Bessel ladder I_tilde_k(x):= 2^k k! I_k(sqrt(x))/x^{k/2} and heat-bath magnetization ratio r(x):= I_tilde_2(x)/(2 I_tilde_1(x)). Using Watson's Bessel product formula we prove term-by-term that 0 < 3 I_tilde_2(x)^2 - 2 I_tilde_1(x) I_tilde_3(x) <= I_tilde_1(x)^2 for all x >= 0, yielding the globally sharp bounds -1/48 <= r'(x) < 0, 0 <= g(x):= 1/2 - r(x) <= x/48, exact conditional variance Var(2 u_0. e | B) = 2 r(||B||^2) + 4 r'(||B||^2)(B. e)^2 <= 1, and the sharp radial gradient ceiling ||grad_B [g(||B||^2)(B. e)]||_2 <= ||B||^2/16 for all B in R^4. Third, we prove a Shared-Neighbor l_2 k-Link Conditioning Theorem via single-site Glauber semigroups on compact product manifolds (including a self-contained L^2(mu_S) Poincare spectral-gap proof), and exhibit an explicit bijection Phi: B_16 -> (Z/2Z)^4 identifying the 16-link Color-0 star block coupling matrices (S_same, S_diff) on 4D D_4 simultaneously as Cayley graphs on the Boolean hypercube Q_4 with Hamming-shell weights (1,0,0,0) and (3,2,1,1), diagonalized in the Walsh-Hadamard basis H_2^{otimes 4} with exact Krawtchouk spectra {4^1, 2^4, 0^6, (-2)^4, (-4)^1} and {29^1, 3^4, (-3)^7, (-5)^4}, compressing the Hamming-1 pair external l_1 sum 52 to 6*sqrt(13) + 6*sqrt(5) + 2*sqrt(2) ~= 37.8781 (27.16% reduction). All 24 benchmarks are certified with zero floating-point arithmetic, 4/4 pytest tests, and zero-axiom Lean 4.36.0.

## Full Text

FACTORIZED CARTAN-INVERSE INFINITE-IRREP TAILS FOR SU(N) HEAT
KERNELS, EXACT S3 BESSEL-RATIO GLAUBER–STEIN CONDITIONING
WITH WATSON-PRODUCT MONOTONICITY, AND THE Q4 KRAWTCHOUK
ISOMORPHISM OF THE FOUR-DIMENSIONAL D4 STAR BLOCK
LLUIS ERIKSSON
Abstract. We prove three self-contained structural theorems that eliminate key analytic and
combinatorial bottlenecks in rigorous strong-to-intermediate coupling analysis of four-dimensional
SU(N) lattice Yang–Mills theory on the D4 lattice. First, for every N ≥2 we prove a three-line
Factorized Cartan-Inverse Infinite-Irrep Tail Theorem: because every entry of the inverse Car-
tan matrix G = A−1
N−1 is strictly positive (Grs = min(r, s)(N −max(r, s))/N > 0) and R(a) is
the highest-weight summand of NN−1
r=1 R(arωr), the infinite multi-dimensional SU(N) representa-
tion tail P
L(a)>Lcut e−λC2(a)dR(a)p is bounded above with zero subtractions by the degree-> Lcut
coeﬀicient of a product of N −1 explicit one-dimensional positive generating series built from
exact rectangular Weyl dimensions d(kωr), requiring only O(NL2
cut) propagation operations (after
O(N(K0 −Lcut)) one-dimensional tail preprocessing) even at large N (SU(4) through SU(10)). Sec-
ond, on S3 ∼= SU(2) we analyze the normalized modified Bessel ladder eIk(x) := 2kk! Ik(√x)/xk/2
and heat-bath magnetization ratio r(x) := eI2(x)/(2eI1(x)) = 2I2(√x)/(√x I1(√x)). Using Wat-
son’s Bessel product formula we prove term-by-term that 0 < 3eI2(x)2 −2eI1(x)eI3(x) ≤eI1(x)2 for
all x ≥0, yielding the globally sharp bounds −1
48 ≤r′(x) < 0, 0 ≤g(x) := 1
2 −r(x) ≤
x
48, exact
conditional variance Varµ0(2u0 · e | B) = 2r(∥B∥2) + 4r′(∥B∥2)(B · e)2 ≤2r(∥B∥2) ≤1, and the
sharp radial gradient ceiling ∥∇B[g(∥B∥2)(B · e)]∥2 ≤∥B∥2
16
for all B ∈R4, which close the exact
one-link heat-bath Glauber–Stein decomposition.
Third, we prove a Shared-Neighbor ℓ2 k-Link
Conditioning Theorem via single-site Glauber semigroups on compact product manifolds, and we
exhibit an explicit one-line bijection Φ: B16
∼
−→(Z/2Z)4 identifying the 16-link Color-0 star block
coupling matrices (Ssame, Sdiﬀ) on four-dimensional D4 simultaneously as Cayley graphs on the
Boolean hypercube Q4 with Hamming-shell weights (1, 0, 0, 0) and (3, 2, 1, 1). Consequently Ssame
and Sdiﬀsimultaneously diagonalize in the Walsh–Hadamard basis H⊗4
2
with exact Krawtchouk
spectra {41, 24, 06, (−2)4, (−4)1} and {291, 34, (−3)7, (−5)4}, compressing the Hamming-1 pair ex-
ternal ℓ1 sum 52 to the exact ℓ2 sum 6
√
13 + 6
√
5 + 2
√
2 ≈37.8781 (27.16% reduction). All 24
benchmarks are certified with zero floating-point arithmetic, cross-checked by four independent
numerical tests, and formalized in zero-axiom Lean 4.36.0.
1. Introduction
Establishing rigorous correlation-decay and mass-gap estimates for four-dimensional SU(N) lat-
tice Yang–Mills theory [8] beyond the single-link Dobrushin threshold [2] requires three tightly
coupled ingredients: (1) sharp, subtraction-free infinite-irrep tail bounds for the SU(N) heat kernel
Kt(U) = P
R dRe−tC2(R)χR(U) that remain tractable as N increases toward the large-N Douglas–
Kazakov regime [3]; (2) exact analytic control of the single-link S3 ∼= SU(2) heat-bath conditional
expectation and variance, avoiding lossy operator inversions on the j = 1 channel; and (3) exact
block-level spectral geometry of multi-link neighborhoods on the four-dimensional D4 root lattice
[1] so that shared-neighbor couplings are combined in ℓ2 rather than crude ℓ1.
Sections 2–4 resolve all three problems with completely self-contained analytical proofs (Theo-
rems 2.1, 3.1, and 4.1). Section 5 summarizes our three-pillar computational and formal verification.
Date: December 2, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-2TQV0KGDGQ876BFZ v1  [Mathematics]  2 Dec 2026


2
LLUIS ERIKSSON
2. Factorized Cartan-Inverse Infinite-Irrep Tails for SU(N) Heat Kernels
For N ≥2, irreducible representations R(a) of SU(N) are indexed by Dynkin labels a =
(a1, . . . , aN−1) ∈ZN−1
≥0
corresponding to highest weight Λ = PN−1
r=1 arωr, with Dynkin level
L(a) := PN−1
r=1 ar [4]. In the standard normalization where the fundamental representation has
C2(ω1) = N2−1
N
and the adjoint has C2(ω1 + ωN−1) = 2N, the quadratic Casimir eigenvalue is
C2(a) =
N−1
X
r,s=1
Grs aras +
N−1
X
r=1
r(N −r) ar,
Grs := (A−1
N−1)rs = min(r, s)
N −max(r, s)

N
,
(1)
where AN−1 is the Cartan matrix of slN. For a single fundamental weight multiple kωr (1 ≤r ≤
N −1, k ∈Z≥0), the Weyl dimension formula for the r × k rectangular Young diagram gives the
exact integer
d(kωr) =
r
Y
i=1
N−r
Y
j=1
k + i + j −1
i + j −1
.
(2)
Theorem 2.1 (Factorized Cartan-Inverse Infinite-Irrep Tail Theorem). Let N ≥2, λ > 0, p ≥0,
and Lcut ∈Z≥0.
(a) Tensor dimension bound and Cartan-inverse Casimir separation.
For every
a = (a1, . . . , aN−1) ∈ZN−1
≥0 ,
dR(a) ≤
N−1
Y
r=1
d(arωr) ≤
N−1
Y
r=1
N
r
ar
,
C2(a) ≥Cdiag
2
(a) :=
N−1
X
r=1
r(N −r)

ar + a2
r
N

,
(3)
with equality C2(a) = Cdiag
2
(a) if and only if a has at most one nonzero coordinate.
(b) Zero-subtraction factorized infinite-tail bound. Let [x>Lcut]F(x) denote the sum of
coeﬀicients of xm for all m > Lcut in a formal power series F(x) = P
m≥0 fmxm with
fm ≥0. Then
X
a∈ZN−1
≥0
L(a)>Lcut
e−λC2(a) dR(a)p ≤TN(λ, p, Lcut) :=

x>Lcut N−1
Y
r=1
 
1 +
∞
X
k=1
xk d(kωr)p e−λr(N−r)(k+k2/N)
!
.
(4)
Moreover, for any integer K0 ≥Lcut + 1 such that
qr(λ, p, K0) :=
N
r
p
exp

−λr(N −r)

1 + 2K0 + 1
N

< 1
(1 ≤r ≤N −1),
(5)
each infinite 1D tail for k ≥K0 is bounded rigorously by the single closed-form geometric
term
N
r
pK0e−λr(N−r)(K0+K2
0/N)/
1 −qr(λ, p, K0)

, and propagating the truncated polyno-
mial plus tail scalar across r = 1, . . . , N −1 requires only O(NL2
cut) non-negative operations
with zero subtractions (following O(N(K0 −Lcut)) preprocessing of the one-dimensional tail
scalars).
Proof. Part (a). Because the highest weight of NN−1
r=1 R(arωr) is PN−1
r=1 arωr, complete reducibility
of finite-dimensional SU(N) representations exhibits R(a) as a direct summand of NN−1
r=1 R(arωr),
proving dR(a) ≤QN−1
r=1 d(arωr). Similarly R(kωr) is a direct summand of (ΛrCN)⊗k, whose dimen-
sion is
N
r
k. For the Casimir bound, every off-diagonal entry Grs = min(r, s)(N −max(r, s))/N
(r̸ = s) is strictly positive, so dropping the non-negative sum 2 P
1≤r<s≤N−1 Grsaras in (1) gives
C2(a) ≥PN−1
r=1 (Grra2
r + r(N −r)ar) = Cdiag
2
(a), with strict inequality whenever two distinct
coordinates ar, as > 0 are nonzero.


FACTORIZED SU(N) TAILS, S3 GLAUBER–STEIN, AND D4 B16 Q4 ISOMORPHISM
3
Table 1. Certified benchmarks for Theorem 2.1: exact rectangular Weyl dimen-
sions, Cartan-inverse Casimir separation excesses, and 140-digit zero-subtraction
factorized infinite-irrep L2 heat-kernel tails TN(λ = 1, p = 2, Lcut = 4) (T10 < 10−12,
specifically ≈2.78 × 10−16).
Certified Quantity
Exact / Symbol
Certified Lower
Certified Upper
SU(6) rectangular Weyl dim d(2ω2) (<
6
2
2 = 225)
105
105.000000000000
105.000000000000
SU(8) rectangular Weyl dim d(2ω4) (<
8
4
2 = 4900)
1764
1764.000000000000
1764.000000000000
SU(6) adjoint Casimir excess C2 −Cdiag
2
1/3
0.333333333333
0.333333333334
SU(8) mixed (ω2 + ω4) Casimir excess
2
2.000000000000
2.000000000000
SU(4) factorized tail T4(1, 2, 4) (L > 4)
T4(1, 2, 4)
0.000073266014
0.000073266015
SU(6) factorized tail T6(1, 2, 4) (L > 4)
T6(1, 2, 4)
0.000000222770
0.000000222771
SU(8) factorized tail T8(1, 2, 4) (L > 4)
T8(1, 2, 4)
0.000000000007
0.000000000008
SU(10) factorized tail T10(1, 2, 4) (L > 4)
T10(1, 2, 4)
0.000000000000
0.000000000001
Part (b). Substituting (3) into each term of the left-hand side of (4) gives
e−λC2(a)dR(a)p ≤
N−1
Y
r=1
d(arωr)pe−λr(N−r)(ar+a2
r/N).
Expanding the (N −1)-fold product on the right-hand side of (4), the coeﬀicient of xm is precisely
the sum of these factored upper bounds over all a ∈ZN−1
≥0
with PN−1
r=1 ar = m, establishing (4).
For k ≥K0, d(kωr)p ≤
N
r
pk, and the exponent increment from k to k + 1 satisfies ((k + 1) +
(k + 1)2/N) −(k + k2/N) = 1 + (2k + 1)/N ≥1 + (2K0 + 1)/N, so consecutive upper-bound
terms decay at least by qr(λ, p, K0) < 1. Setting Ftail := PK0−1
k=Lcut+1 d(kωr)pe−λr(N−r)(k+k2/N) +
N
r
pK0e−λr(N−r)(K0+K2
0/N)/(1 −qr(λ, p, K0)) (evaluated in O(N(K0 −Lcut)) preprocessing steps)
and representing each partial product as (P(x), τ) where P(x) = PLcut
i=0 cixi and τ ≥0 upper-
bounds [x>Lcut] updates by Pnew(x) = trunc≤Lcut(P(x)F≤Lcut(x)) and τnew = τ (F≤Lcut(1)+Ftail)+
P(1)Ftail +[x>Lcut](P(x)F≤Lcut(x)), using exclusively additions and multiplications of non-negative
intervals in O(L2
cut) steps per factor.
□
3. Exact S3 Bessel-Ratio Algebra, Watson-Product Monotonicity, and Heat-Bath
Glauber–Stein Conditioning
Identify SU(2) with the unit sphere S3 ⊂R4 equipped with normalized Haar measure dσS3(u).
For each integer k ≥0 and x ≥0, define the normalized modified Bessel series
eIk(x) := 2kk! Ik(√x)
xk/2
=
∞
X
n=0
k!
n!(n + k)!
x
4
n
,
eIk(0) = 1.
(6)
For a field vector B ∈R4, the single-link S3 heat-bath measure µ0(du0 | B) := Z(B)−1eB·u0 dσS3(u0)
has exact partition function Z(B) = 2
π
R π
0 sin2 θ e∥B∥cos θ dθ = 2I1(∥B∥)
∥B∥
= eI1(∥B∥2). Define the mag-
netization ratio and cubic saturation defect by
r(x) :=
eI2(x)
2eI1(x)
=
2I2(√x)
√x I1(√x),
g(x) := 1
2 −r(x)
(x ≥0).
(7)
Theorem 3.1 (Watson-Product Monotonicity and S3 Heat-Bath Glauber–Stein Law).


4
LLUIS ERIKSSON
(a) Derivative ladder and Watson-product global bounds. For every k ≥0 and x ≥0,
eI′
k(x) =
1
4(k+1) eIk+1(x), and
r′(x) =
eI3(x)
24 eI1(x)
−1
4r(x)2 = −3eI2(x)2 −2eI1(x)eI3(x)
48 eI1(x)2
.
(8)
Moreover, the numerator has the exact positive power series
3eI2(x)2 −2eI1(x)eI3(x) =
∞
X
n=0
12
2n+4
n

4n (n + 2)!(n + 3)! xn,
(9)
whose n-th coeﬀicient equals
24(2n+3)
(n+2)(n+3)2(n+4) ≤1 times the n-th coeﬀicient of eI1(x)2 for
every n ≥0 (equality at n = 0, ratio 1/2 at n = 1). Consequently, for all x ≥0:
−1
48 ≤r′(x) < 0,
0 < g′(x) ≤1
48,
0 ≤g(x) ≤x
48,
(10)
with exact Taylor expansion g(x) = x
48 −x2
768 +
x3
11520 + O(x4).
(b) Exact S3 conditional moments, radial gradient ceiling, and Glauber–Stein iden-
tity. For any B ∈R4, any unit vector e ∈S3, and the L2(Haar)-unit mode g0(u0) :=
2(u0 · e),
Eµ0[g0 | B] = r(∥B∥2)(B · e) = 1
2(B · e) −ψe(B),
ψe(B) := g(∥B∥2)(B · e),
(11)
Varµ0(g0 | B) = 2r(∥B∥2) + 4r′(∥B∥2)(B · e)2 ≤2r(∥B∥2) ≤1,
(12)
∥∇Bψe(B)∥2 ≤g(∥B∥2) + 2∥B∥2g′(∥B∥2) ≤∥B∥2
16
∀B ∈R4,
(13)
with equality in (12) at B = 0 and asymptotic sharpness in (13) as B →0 along e.
For any probability measure µB(du) ∝eB(u−0)·u0+H0(u−0) dσS3(u0) dν(u−0) on S3 × Y with
B(u−0) ∈L1(µB) and any bounded observable F(u0, u−0),
CovµB(F, g0) = EµB

Covµ0(F, g0 | u−0)

+ CovµB

F, 1
2
B(u−0) · e

−ψe(B(u−0))

.
(14)
Proof. Part (a).
Differentiating (6) term-by-term gives eI′
k(x) = P∞
n=1
k!
(n−1)!(n+k)!
1
4(x/4)n−1 =
1
4(k+1)
P∞
m=0
(k+1)!
m!(m+k+1)!(x/4)m =
1
4(k+1) eIk+1(x). Hence r′(x) = 1
2
 eI′
2
eI1 −
eI2 eI′
1
eI2
1

= 1
2
 eI3
12eI1 −
eI2
2
8eI2
1

=
eI3
24eI1 −1
4r(x)2 = −3eI2
2−2eI1 eI3
48eI2
1
, proving (8).
By Watson’s product formula for modified Bessel functions [7, §5.41],
Iµ(z)Iν(z) =
∞
X
n=0
µ+ν+2n
n

(µ + n)!(ν + n)!
z
2
µ+ν+2n
(µ, ν ∈Z≥0).
Converting to eIk(x) = 2kk! Ik(√x)/xk/2 (z = √x) yields exact series coeﬀicients:
[xn]eI2(x)2 =
4
2n+4
n

4n (n + 2)!(n + 2)!,
[xn]
eI1(x)eI3(x)

=
6
2n+4
n

4n (n + 1)!(n + 3)!,
[xn]eI1(x)2 =
2n+2
n

4n (n + 1)!(n + 1)!.
Therefore, for every integer n ≥0,
[xn]
3eI2
2 −2eI1eI3

=
12
2n+4
n

4n (n + 2)!(n + 3)!

(n + 3) −(n + 2)

=
12
2n+4
n

4n (n + 2)!(n + 3)! > 0,


FACTORIZED SU(N) TAILS, S3 GLAUBER–STEIN, AND D4 B16 Q4 ISOMORPHISM
5
Table 2. Certified Watson-product ratios, exact Taylor coeﬀicients of g(x) = 1
2 −
r(x), global ceilings, and 140-digit evaluations at x = 4 (∥B∥= 2) from Theorem 3.1.
Certified Quantity
Exact / Symbol
Certified Lower
Certified Upper
Watson ratio at n = 0: [x0](3eI2
2 −2eI1eI3)/[x0]eI2
1
1
1.000000000000
1.000000000000
Watson ratio at n = 1: [x1](3eI2
2 −2eI1eI3)/[x1]eI2
1
1/2
0.500000000000
0.500000000000
Global sharp derivative ceiling supx≥0 |r′(x)| = g′(0)
1/48
0.020833333333
0.020833333334
Exact Taylor coeﬀicient [x2] g(x)
−1/768
−0.001302083334
−0.001302083333
Exact Taylor coeﬀicient [x3] g(x)
1/11520
0.000086805555
0.000086805556
Global sharp gradient ceiling supB̸=0 ∥∇Bψe(B)∥2/∥B∥2
1/16
0.062500000000
0.062500000000
Exact Bessel defect g(4) = 1
2 −I2(2)
I1(2)
g(4)
0.066872573277
0.066872573278
Exact radial gradient bound g(4) + 8g′(4) (< 1/4)
g(4) + 8g′(4)
0.174581015725
0.174581015726
proving (9). Taking the ratio to [xn]eI1(x)2 gives
[xn](3eI2
2 −2eI1eI3)
[xn]eI2
1
=
12(2n + 4)(2n + 3)
(n + 2)2(n + 3)2(n + 4) =
24(2n + 3)
(n + 2)(n + 3)2(n + 4).
At n = 0 this ratio equals 72/72 = 1; at n = 1 it equals 120/240 = 1/2; for every n ≥1,
(n + 2)(n + 3)2(n + 4) ≥3(n + 3)2 · 5 > 24(2n + 3) strictly (equivalently, (n + 2)(n + 3)2(n +
4) −24(2n + 3) = n4 + 12n3 + 53n2 + 54n > 0 for all n ≥1).
Summing over n ≥0 gives
0 < 3eI2(x)2 −2eI1(x)eI3(x) ≤eI1(x)2 for all x ≥0. Dividing by 48 eI1(x)2 proves −1
48 ≤r′(x) < 0 and
0 < g′(x) ≤1
48; integrating from 0 to x with g(0) = 0 yields 0 ≤g(x) ≤x
48. Direct series division of
eI2(x) = 1+ x
12+ x2
384+
x3
23040+· · · by eI1(x) = 1+ x
8 + x2
192+ x3
9216+· · · gives g(x) = x
48−x2
768+
x3
11520+O(x4).
Part (b). Differentiating the cumulant generating function ln Z(B) = ln eI1(∥B∥2) gives Eµ0[u0 |
B] = ∇B ln eI1(∥B∥2) = 2eI′
1(∥B∥2)
eI1(∥B∥2) B =
eI2(∥B∥2)
4eI1(∥B∥2)B = 1
2r(∥B∥2)B, so Eµ0[2(u0 · e) | B] = r(∥B∥2)(B ·
e) = 1
2(B · e) −ψe(B). Differentiating a second time yields the exact covariance matrix Covµ0(u0 |
B) = ∇2
B ln eI1(∥B∥2) = 1
2r(∥B∥2)I4 + r′(∥B∥2)BB⊤. Multiplying on both sides by 2e gives (12),
where r′ ≤0 and r(x) ≤r(0) = 1
2 yield Varµ0(g0 | B) ≤2r(∥B∥2) ≤1. For ψe(B) = g(∥B∥2)(B ·e),
the chain rule gives ∇Bψe(B) = g(∥B∥2)e + 2g′(∥B∥2)(B · e)B, so by the triangle inequality and
(10), ∥∇Bψe(B)∥2 ≤g(∥B∥2) + 2∥B∥2g′(∥B∥2) ≤∥B∥2
48
+ 2∥B∥2
48
= ∥B∥2
16 . Finally, (14) is the law of
total covariance conditioned on u−0 combined with (11).
□
4. Shared-Neighbor ℓ2 Conditioning and the Q4 Krawtchouk Isomorphism of B16 on
4D D4
Consider a compact Riemannian product manifold M = M1 × · · · × Mm with smooth Gibbs
measure µ(du) = Z−1e−H(u) Qm
i=1 dui (H ∈C2(M)). Suppose every single-site conditional measure
µi(· | u−i) satisfies a Poincaré inequality with uniform gap λ1 > 0. Define the normalized cross-
Hessian entries [6] and internal Dobrushin contraction by
cij := λ−1
1
sup
u∈M
∥∇i∇jH(u)∥op
(i̸ = j, cii = 0),
αint := max
i
X
j̸=i
cij < 1.
For any subset S ⊂{1, . . . , m} of size k = |S|, define the internal contraction and conditional L2
cross-Hessian bounds
αS := max
i∈S
X
j∈S\{i}
cij ≤αint < 1,
Hji := λ−1
1
sup
u−S
sup
∥v∥=1


∇i⟨v, ∇jH⟩


L2(µS(·|u−S)) ≤cji.


6
LLUIS ERIKSSON
Next, on the four-dimensional root lattice D4 = {x ∈Z4 : P
µ xµ ∈2Z} with 24 minimal
roots {±eµ ± eν : µ < ν}, partition edge directions into three colors by coordinate-pair class:
Color 0 for {0, 1} and {2, 3}, Color 1 for {0, 2} and {1, 3}, and Color 2 for {0, 3} and {1, 2};
every equilateral triangle of D4 contains exactly one edge of each color.
Fix the Color-0 edge
e0 = (0, e(01)) with e(01) = (1, 1, 0, 0). Its 8 incident triangles have third vertices w ∈D4 satisfying
∥w∥2 = ∥w −e(01)∥2 = 2, namely w = (w0, 1 −w0, w2, w3) with w0 ∈{0, 1} and w2
2 + w2
3 = 1.
The 16-link Color-0 star block B16 consists of the 16 links e = (u, w) (u ∈{0, e(01)}).
When
integrating out all Color-0 links in block decimation, two distinct links e, e′ ∈B16 interact through
every Color-0 star S(e′
0) containing both e and e′: let (Ssame)ee′ count the Color-0 stars in which
e, e′ belong to the same triangular staple, and let (Sdiﬀ)ee′ count the Color-0 stars in which e, e′
belong to different staples of the same star.
Theorem 4.1 (Shared-Neighbor ℓ2 Conditioning and Q4 Krawtchouk Spectrum of B16).
(a) Shared-Neighbor ℓ2 k-Link Conditioning Theorem. Under the hypotheses above, let
F ∈C1(M) satisfy ∥∇iF∥∞≤1 for all 1 ≤i ≤m, and let g(uS) ∈C1(Q
i∈S Mi) depend
only on uS with VS(g) := supu−S VarµS(g | u−S) < ∞. Then


Covµ(F, g)


 ≤MS
p
VS(g),
MS :=
1
p
λ1(1 −αS)

√
k +
1
1 −αint
X
j /∈S
sX
i∈S
H2
ji

.
(15)
(b) Explicit Q4 = (Z/2Z)4 Cayley isomorphism and Krawtchouk spectra of B16. Ex-
actly 41 Color-0 stars of D4 intersect B16, distributed by (kin, nfull) (number of links in B16
and number of complete staples inside B16) as one (16, 8) central star, twelve (4, 2) stars,
twelve (4, 0) stars, and sixteen (1, 0) stars. Moreover, the explicit bijection Φ: B16
∼
−→{0, 1}4
defined on e = (u, w) ∈B16 by
Φ(e) :=

u0, w0, 1 −(w2 + w3)
2
, 1 −(w2 −w3)
2

∈{0, 1}4
(16)
maps Ssame and Sdiﬀidentically onto Hamming-shell Cayley matrices on the Boolean
hypercube Q4 = (Z/2Z)4:
denoting by A(d) the indicator matrix of Hamming distance
dH(Φ(e), Φ(e′)) = d (d ∈{1, 2, 3, 4}),
Ssame = A(1),
Sdiﬀ= 3A(1) + 2A(2) + A(3) + A(4).
(17)
In particular, Ssame and Sdiﬀcommute, diagonalize simultaneously in the Walsh–Hadamard
basis H⊗4
2 , have uniform row sums 4 and 29, squared Frobenius norm Tr(S2
diﬀ) = 1040, and
exact Krawtchouk spectra
σ(Ssame) =

41, 24, 06, (−2)4, (−4)1	
,
σ(Sdiﬀ) =

291, 34, (−3)7, (−5)4	
.
(18)
For any Hamming-distance-1 staple pair S = {e, e′} ⊂B16, evaluating the shared-neighbor
ℓ2 expression P
j∈B16\S
q
(Sdiﬀ)2
je + (Sdiﬀ)2
je′ in (15) on the unnormalized different-staple
coupling matrix Sdiﬀgives 6
√
13 + 6
√
5 + 2
√
2 ≈37.878143, strictly improving the naive ℓ1
sum 52 by the exact ratio (6
√
13 + 6
√
5 + 2
√
2)/52 ≈0.728426 (27.16% reduction).
Proof. Part (a). By the law of total covariance conditioned on u−S, Covµ(F, g) = Eµ[CovµS(F, g |
u−S)] + Covµ(F, ¯g(u−S)), where ¯g(u−S) := EµS[g(uS) | u−S]. First we verify the L2(µS) Poincaré
spectral gap λ1(1 −αS) for µS(· | u−S) directly via the internal Glauber semigroup P S
t = etLS with
generator LSh = P
j∈S(Eµj[h] −h) reversible for µS. For any h ∈C1(Q
i∈S Mi) and i̸ = j ∈S,
∇iEµj[h] = Eµj[∇ih] −Covµj(h, ∇iH); for any unit vector v ∈TuiMi, single-site Poincaré on µj
and symmetry of the mixed Hessian give


⟨v, Covµj(h, ∇iH)⟩


 ≤λ−1
1 ∥∇jh∥L2(µj)∥∇j⟨v, ∇iH⟩∥L2(µj) ≤cij∥∇jh∥L2(µj)


FACTORIZED SU(N) TAILS, S3 GLAUBER–STEIN, AND D4 B16 Q4 ISOMORPHISM
7
pointwise in u−j, so taking sup∥v∥=1 and integrating in L2(µS) yields
∥∇iEµj[h]∥L2(µS) ≤∥∇ih∥L2(µS) + cij∥∇jh∥L2(µS)
(while ∇iEµi[h] = 0). Setting wi(t) := ∥∇iP S
t f∥L2(µS) for f ∈C1(Q
i∈S Mi) and expanding
P S
t+δf = (1 −δ|S|)P S
t f + δ
X
j∈S
Eµj[P S
t f] + o(δ)
gives the upper-right Dini inequality D+wi(t) ≤−wi(t)+P
j∈S\{i} cijwj(t). Since CS = (cij)i,j∈S is
symmetric with ∥CS∥ℓ2→ℓ2 ≤αS < 1, 1
2D+∥w(t)∥2
2 ≤−⟨w(t), (I −CS)w(t)⟩≤−(1−αS)∥w(t)∥2
2, so
∥w(t)∥2
2 ≤e−2(1−αS)t∥w(0)∥2
2. Integrating −d
dt VarµS(P S
t f) = 2 P
i∈S EµS[Varµi(P S
t f)] ≤
2
λ1 ∥w(t)∥2
2
over t ∈[0, ∞) gives the exact Poincaré inequality VarµS(f) ≤
1
λ1(1−αS)
P
i∈S ∥∇if∥2
L2(µS) (cf. [6]).
For the first term, Cauchy–Schwarz and this Poincaré inequality on µS give


CovµS(F, g | u−S)


 ≤
q
VarµS(F)
q
VarµS(g)
≤
pP
i∈S ∥∇iF∥2∞
p
λ1(1 −αS)
p
VS(g) ≤
√
k
p
λ1(1 −αS)
p
VS(g).
For the second term, differentiating ¯g(u−S) with respect to uj (j /∈S) gives
∇j¯g(u−S) = −CovµS(g, ∇jH | u−S).
For any unit vector v ∈TujMj, Cauchy–Schwarz and the µS Poincaré inequality yield


⟨v, ∇j¯g(u−S)⟩


 ≤
p
VarµS(g)
p
λ1(1 −αS)
sX
i∈S
∥∇i⟨v, ∇jH⟩∥2
L2(µS)
≤
λ1
p
VS(g)
p
λ1(1 −αS)
sX
i∈S
H2
ji.
Now let Pt = etLG be the continuous-time single-site Glauber semigroup with generator LGh =
Pm
r=1(Eµr[h] −h) reversible for µ. Integrating −d
dt Covµ(PtF, ¯g) over [0, ∞) (using ergodicity from
αint < 1) gives Covµ(F, ¯g) =
R ∞
0
Pm
j=1 Eµ[Covµj(PtF, ¯g)] dt. Since ∇j¯g ≡0 for j ∈S, single-site
Poincaré on µj gives | Covµj(PtF, ¯g)| ≤λ−1
1 ∥∇jPtF∥∞∥∇j¯g∥∞. Under the cross-Hessian bound cjr,
differentiating Eµj[h] yields ∥∇rEµj[h]∥∞≤∥∇rh∥∞+ cjr∥∇jh∥∞(r̸ = j) and 0 (r = j), so the
gradient vector vr(t) := ∥∇rPtF∥∞satisfies d
dtv(t) ≤−(I −C)v(t) (in the upper-right Dini/integral
sense) with v(0) ≤1 and C1 ≤αint1, hence vj(t) ≤(e−t(I−C)1)j ≤e−t(1−αint).
Integrating
R ∞
0 e−t(1−αint) dt = (1 −αint)−1 gives | Covµ(F, ¯g)| ≤
1
λ1(1−αint)
P
j /∈S ∥∇j¯g∥∞, and substituting the
bound on ∥∇j¯g∥∞cancels λ1 and proves (15).
Part (b). Because (w2, w3) ∈{(±1, 0), (0, ±1)}, the linear map (w2, w3) 7→( 1−(w2+w3)
2
, 1−(w2−w3)
2
)
maps the four-cycle (1, 0) →(0, 1) →(−1, 0) →(0, −1) bijectively onto (0, 0) →(0, 1) →(1, 1) →
(1, 0) in {0, 1}2, so Φ is a bijection onto {0, 1}4. Every link e = (u, w) ∈B16 lies in 4 Color-0 stars
in which its staple partner also belongs to B16: (i) the central (16, 8) star e0, flipping u0 7→1 −u0
(Hamming bit 1); (ii) the parallel Color-0 edge (w, w′) with w′ = (1−w0, w0, w2, w3) (a (4, 2) star),
flipping w0 7→1 −w0 (bit 2); and (iii) the two (4, 2) Color-0 edges (w, w′′) differing from w in the
(x2, x3)-plane by (±1, ±1) (since w′′
2 −w2, w′′
3 −w3 ∈{±1} has Color 0), flipping exactly one of
bits 3 or 4. Hence (Ssame)ee′ = 1 ⇐⇒dH(Φ(e), Φ(e′)) = 1. Counting all remaining Color-0 edges
incident to any triangle containing a link of B16 yields 1 central (16, 8) star, 12 stars of type (4, 2),
12 stars of type (4, 0), and 16 stars of type (1, 0) (41 total), and direct verification on all 16 × 16
pairs confirms (17).


8
LLUIS ERIKSSON
(a) S3 Defect g(x) & Gradient Ceiling
x = ∥B∥2
value
0
0.1
0.2
0.3
0.4
0.5
0
2
4
6
8
ceiling x/16
g(x) + 2xg′(x)
ceiling x/48
g(x) = 1
2 −r(x)
(b) B16 ∼= Q4 Krawtchouk Spectra & ℓ2 Gain
k
λ
-5
0
10
20
29
k =0
(×1)
k =1
(×4)
k =2
(×6)
k =3
(×4)
k =4
(×1)
Sdiﬀ
Ssame
sum
0
20
40
52
52
ℓ1
37.88
ℓ2
−27.2%
Hamming-1 pair
Figure 1. Exact analytical bounds and B16 Krawtchouk structure. (a) S3 Bessel
defect g(x) = 1
2 −r(x) (solid teal) and radial gradient norm bound g(x) + 2xg′(x)
(solid blue) strictly below their global Watson-product ceilings x/48 (dashed red)
and x/16 (dotted orange) for all x = ∥B∥2 ≥0 (Theorem 3.1); dots mark certi-
fied evaluations at x = 4. (b) Simultaneous Walsh–Hadamard Krawtchouk eigen-
values of Sdiﬀand Ssame on B16 ∼= Q4 across Hamming weights k = 0, . . . , 4
(with multiplicities
4
k

), together with the 27.16% shared-neighbor ℓ2 compression
(6
√
13 + 6
√
5 + 2
√
2 ≈37.88 vs. 52, Theorem 4.1).
Table 3. Certified 4D D4 B16 Color-0 star-block invariants, Q4 Krawtchouk spec-
tral constants, and shared-neighbor ℓ2 compression from Theorem 4.1.
Certified Quantity
Exact / Symbol
Certified Lower
Certified Upper
B16 Color-0 intersecting star count (1 + 12 + 12 + 16)
41
41.000000000000
41.000000000000
B16 same-staple Q4 degree (row sum)
4
4.000000000000
4.000000000000
B16 diff-staple Cayley row sum (4 · 3 + 6 · 2 + 4 + 1)
29
29.000000000000
29.000000000000
B16 diff-staple Krawtchouk min eigenvalue (mult. 4)
−5
−5.000000000000
−5.000000000000
B16 diff-staple Frobenius norm squared Tr(S2
diﬀ)
1040
1040.000000000000
1040.000000000000
Hamming-1 pair naive ℓ1 external diff coupling
52
52.000000000000
52.000000000000
Hamming-1 pair shared-neighbor ℓ2 norm
6
√
13 + 6
√
5 + 2
√
2
37.878142642528
37.878142642529
Hamming-1 pair ℓ2/ℓ1 compression ratio
(6
√
13 + 6
√
5 + 2
√
2)/52
0.728425820048
0.728425820049
On (Z/2Z)4, every Hamming-shell matrix A(d) is diagonalized by the Walsh–Hadamard char-
acters χy(x) = (−1)x·y (y ∈{0, 1}4) with eigenvalue given by the binary Krawtchouk polynomial
Kd(|y|; 4) [5, Ch. 5]: for weight k = |y| ∈{0, 1, 2, 3, 4} (multiplicities
4
k

= 1, 4, 6, 4, 1),
k
K1(k; 4)
K2(k; 4)
K3(k; 4)
K4(k; 4)
3K1 + 2K2 + K3 + K4
0
4
6
4
1
29
1
2
0
−2
−1
3
2
0
−2
0
1
−3
3
−2
0
2
−1
−5
4
−4
6
−4
1
−3
yielding (18) and Tr(S2
diﬀ) = 292 + 4 · 32 + 7 · (−3)2 + 4 · (−5)2 = 1040. Finally, for any Hamming-1
pair S = {0, e1} ⊂{0, 1}4, partitioning the 14 external vertices j /∈S by their Hamming distances
(dH(j, 0), dH(j, e1)) gives 6 vertices at {1, 2} (weights {3, 2}), 6 at {2, 3} (weights {2, 1}), and 2 at
{3, 4} (weights {1, 1}). Thus the naive ℓ1 sum is 6(3 + 2) + 6(2 + 1) + 2(1 + 1) = 52, while the
shared-neighbor ℓ2 sum is 6
√
32 + 22 + 6
√
22 + 12 + 2
√
12 + 12 = 6
√
13 + 6
√
5 + 2
√
2.
□


FACTORIZED SU(N) TAILS, S3 GLAUBER–STEIN, AND D4 B16 Q4 ISOMORPHISM
9
5. Computational and Formal Verification
All theorems in Sections 2–4 are proved completely on paper.
Every entry of Tables 1–3 is
independently verified by three artifacts:
(1) Zero-float exact-rational and 140-digit interval certifier (code/certify_ym170.py):
ast-audited to contain 0 floating-point literals and 0 float() calls, certifying all 24 rows of
Tables 1–3 in fractions.Fraction and 140-digit outward-rounded mpmath.iv (including
explicit Cauchy convolution of (9) for n = 0, . . . , 25 and exact integer Walsh–Hadamard
diagonalization of (Ssame, Sdiﬀ); output SHA-256 prefix 433af263203d0d68).
(2) Independent numerical cross-checks (code/test_ym170.py, 4/4 passing): (i) direct
enumeration of all SU(4) irreps up to L = 12 confirming dR(a) ≤Q
r d(arωr), C2(a) ≥
Cdiag
2
(a), and strict dominance by the certified tail T4(1, 2, 4); (ii) high-resolution S3 numeri-
cal quadrature confirming (11)–(13) across ∥B∥∈[0.3, 6.0] to < 10−10; (iii) exact numerical
eigendecomposition of (Ssame, Sdiﬀ) plus live verification of (15) on a non-unit-coupling
Gaussian system on B16; and (iv) non-unit scaling checks for SU(5) (λ ∈{0.35, 0.75, 1.25})
and ∥B∥= 2λ.
(3) Zero-axiom Lean 4.36.0 formalization (lean/Core.lean): compiled with zero imports
under -DwarningAsError=true, certifying the cleared-denominator identities for all three
theorems:
thm21_factorized_cartan_core,
thm31_watson_bessel_core,
thm41_b16_q4_krawtchouk_core,
with #print axioms confirming zero axioms for every theorem.
References
1. John H. Conway and Neil J. A. Sloane, Sphere packings, lattices and groups, 3rd ed., Springer, New York, 1999.
2. Roland L. Dobrushin, Prescribing a system of random variables by conditional distributions, Theory of Probability
and Its Applications 15 (1970), no. 3, 458–486.
3. Michael R. Douglas and Vladimir A. Kazakov, Large n phase transition in continuum QCD2, Physics Letters B
319 (1993), no. 1–3, 219–230.
4. William Fulton and Joe Harris, Representation theory: A first course, Springer, New York, 1991.
5. Florence J. MacWilliams and Neil J. A. Sloane, The theory of error-correcting codes, North-Holland, Amsterdam,
1977.
6. Felix Otto and Maria G. Reznikoff, A new criterion for the logarithmic Sobolev inequality and two applications,
Journal of Functional Analysis 243 (2007), no. 1, 121–157.
7. George N. Watson, A treatise on the theory of Bessel functions, 2nd ed., Cambridge University Press, Cambridge,
1944.
8. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
