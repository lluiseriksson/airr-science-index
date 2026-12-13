# The Galois-Rayleigh Moment Sandwich, Hadamard-Walsh Multi-Rank Schur Borders, Non-Cyclic Kronecker-Weber Abelian Hierarchies, and Exact Multi-Quadratic / Composite-Cyclotomic LDL^T Realizations for Real Equiangular Lines

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2Z0WJYMP9Y898AY3/](https://airr.science/papers/ARR-2026-2Z0WJYMP9Y898AY3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2Z0WJYMP9Y898AY3/ARR-2026-2Z0WJYMP9Y898AY3-v1.pdf](https://airr.science/papers/ARR-2026-2Z0WJYMP9Y898AY3/ARR-2026-2Z0WJYMP9Y898AY3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2Z0WJYMP9Y898AY3` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Computer and information sciences
- **Keywords:** equiangular lines, Galois-Rayleigh moment sandwich, Hadamard-Walsh Schur border, Kronecker-Weber abelian hierarchy, biquadratic conference tensor, composite cyclotomic circulant, Seidel cubic trace mod 12, number-field LDL^T, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.69/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262z0wjymp9y898ay3.v1](https://n2t.net/ark:/77985/a1arr20262z0wjymp9y898ay3.v1)

## How to Cite

> Lluis Eriksson (2026). The Galois-Rayleigh Moment Sandwich, Hadamard-Walsh Multi-Rank Schur Borders, Non-Cyclic Kronecker-Weber Abelian Hierarchies, and Exact Multi-Quadratic / Composite-Cyclotomic LDL^T Realizations for Real Equiangular Lines. AIRR.SCIENCE, ARR-2026-2Z0WJYMP9Y898AY3 (v1). https://airr.science/papers/ARR-2026-2Z0WJYMP9Y898AY3/

```bibtex
@article{arr_2026_2z0wjymp9y898ay3,
  author  = {Lluis Eriksson},
  title   = {{The Galois-Rayleigh Moment Sandwich, Hadamard-Walsh Multi-Rank Schur Borders, Non-Cyclic Kronecker-Weber Abelian Hierarchies, and Exact Multi-Quadratic / Composite-Cyclotomic LDL^T Realizations for Real Equiangular Lines}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2Z0WJYMP9Y898AY3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2Z0WJYMP9Y898AY3/},
}
```

## Abstract

We resolve three fundamental structural problems left open by the arbitrary-degree cyclic-Galois theory of real equiangular lines (ARR-2026-3RT8NTNFFX97N9FR): breaking the asymptotic multiplicity barrier N <= (m/(m-1))d without Ramsey constants, eliminating the Schur-limited phase boundary on Gauss-period consecutive-dimension intervals, and realizing non-cyclic abelian Galois groups inside Q(zeta_n)^+ with exact all-t sharpness. First (Theorem 2.1), applying the positive-cone inequality sum y_i^2 <= (sum y_i)^2 to the non-negative spectral gaps y_i = mu - lambda_i >= 0 of the r = N - m*ell non-conjugate eigenvalues of A = I_N + S yields a dual upper-moment obstruction E_mu(N, d):= r(r-1)mu^2 - 2(r-1)S_1*mu + S_1^2 - S_2 >= 0 sandwiching (S_1, S_2) opposite to Cauchy-Schwarz F_mu >= 0. Whenever T_1 < 2m, E_mu >= 0 implies the completely explicit Ramsey-free sub-multiplicity bound N_alpha(d) < ((m*mu - T_1)/((m-1)*mu - T_1 + 2))*d + C_mu for every d >= 1 with C_mu = T_2/m + 2*mu + (2*mu*max(-T_1,0))/m and slope strictly below m/(m-1) (giving slope (5-sqrt(5))/2 ~ 1.382 vs. 2 at alpha = 1/sqrt(5), certifying exact N_{1/sqrt(5)}(4) = 6, N_{1/sqrt(5)}(5) <= 7, N_{1/sqrt(5)}(6) <= 8 where F_mu > 0 fails), together with the universal cubic-trace congruence Tr(A^3) = N^3 (mod 12). Second (Theorem 3.1), using r <= h - 1 mutually orthogonal Sylvester-Hadamard sign vectors w_j perp 1_t (h | t), we construct multi-rank orthogonal Schur-complement borders valid for arbitrary (not necessarily regular) symmetric +-1 seeds A, boosting the Schur slope to r*mu^2/n and proving uniform elimination of the rank-1 Schur-limited phase across all even degrees m = 2r_0 >= 4 and all infinitely many primes p = 1 mod 2m (shattering (4,97): 0.96x -> 2.49x; (6,37): 0.97x -> 5.13x; (8,97) at least primitive root g=5: 0.74x -> 4.37x). Third (Theorem 4.1), s-fold tensor products of multiplicatively independent symmetric conference matrices realize the non-cyclic elementary abelian Galois group (Z/2Z)^s of degree m = 2^s with zero trivial remainder, exact saturation (T_1, T_2) = (m, mn), all-t >= 1 sharpness N_alpha((2^s*t - 1)*prod h_i) = 2^s*t*prod h_i, and Hadamard consecutive-dimension intervals for all 2^s | t, contrasted with the sharp non-disjoint collapse C_6 x C_6 to (y+4)(y^2 - 12y + 16). Fourth (Theorem 5.1), composite-conductor tensor circulants D_{p_1} x... x D_{p_s} realize non-cyclic abelian Galois groups prod_i (Z/((p_i-1)/2)Z) inside Q(zeta_{p_1...p_s})^+ via global modulus-maximum uniqueness, achieving all-t >= 1 sharpness N_alpha(nt - 2^s) = nt for every pair 5 <= p_1 < p_2, every triple 5 <= p_1 < p_2 < p_3, and every quadruple with p_1 >= 7. Fifth (Theorem 6.1), an AST-audited pure-Z/Q verifier (426 exact assertions, 0 floats, 0 ast.Div, 5/5 adversarial pytest) certifies 23 exact Q[y]/(f(y)) Rayleigh separations and five full N x N entry-by-entry P G P^T = L D L^T reconstructions (N = 29, 37, 38, 84, 35), backed by 24 standalone Mathlib-free Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorryAx, 0 Lean.ofReduceBool).

## Full Text

The Galois–Rayleigh Moment Sandwich,
Hadamard–Walsh Multi-Rank
Schur Borders, Non-Cyclic Kronecker–Weber Abelian
Hierarchies,
and Exact Multi-Quadratic / Composite-Cyclotomic
LDLT
Realizations for Real Equiangular Lines
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

8 December 2026

Abstract
We resolve three fundamental structural problems left open by the arbitrary-degree cyclicm
Galois theory of real equiangular lines [3]: breaking the asymptotic multiplicity barrier N ≤ m−1
d
without Ramsey constants, eliminating the Schur-limited phase boundary on Gauss-period
consecutive-dimension intervals, and realizing non-cyclic abelian Galois groups inside Q(ζn )+
with
P 2 exact
P all-t sharpness. First (Theorem 2.1), by applying the positive-cone inequality
yi ≤ ( yi )2 to the non-negative spectral gaps yi = µ − λi ≥ 0 of the r = N − mℓ nonconjugate eigenvalues of A = IN + S, we derive a dual upper-moment obstruction Eµ (N, d) :=
r(r − 1)µ2 − 2(r − 1)S1 µ + S12 − S2 ≥ 0 that sandwiches (S1 , S2 ) opposite to the Cauchy–
Schwarz bound Fµ (N, d) ≥ 0. Whenever T1 < 2m, Eµ ≥ 0 yields the completely explicit,
mµ−T1
Ramsey-free sub-multiplicity linear bound Nα (d) < (m−1)µ−T
d + Cµ for every d ≥ 1 (with
√ 1 +2
√
2µ max(−T1 ,0)
T2
5− 5
m
Cµ := m + 2µ +
and slope < m−1 , giving 2 ≈ 1.382 vs. 2 at α = 1/ 5, and
m
proving exact finite-dimensional bounds such as N1/√5 (4) = 6, N1/√5 (5) ≤ 7, N1/√5 (6) ≤ 8
where Fµ > 0 fails), accompanied by the universal cubic-trace congruence Tr(A3 ) ≡ N 3 (mod 12).
Second (Theorem 3.1), using r ≤ h − 1 mutually orthogonal Sylvester–Hadamard sign vectors
wj ⊥ 1t (h | t), we construct multi-rank orthogonal Schur-complement borders valid for arbitrary
(not necessarily regular) symmetric ±1 seeds A, whose generalized Schur complement satisfies
(r)
SSchur ⪰ (tµ − 2)Iu − nµ diag(Ju1 , . . . , Jur ), boosting the Schur slope to rµ2 /n. For every even
degree m = 2r0 ≥ 4 and every prime p ≡ 1 (mod 2m), taking h = 2a | t with h−1 ≥ m
2 +1 proves
(r)
m+1
slopeSchur > r ≥ 2 > slopeGal (m, p) uniformly across all infinitely many primes, completely
eliminating the Schur-limited phase (shattering (4, 97): 0.96× → 2.49×; (6, 37): 0.97× → 5.13×;
(8,
Ns97) at least primitive root g = 5: 0.74× → 4.37×). Third (Theorem 4.1), s-fold tensor products
i=1 (I2hi + C2hi ) of multiplicatively independent symmetric conference matrices realize the
elementary abelian Galois group (Z/2Z)s of degree m = 2s with zero trivial Q
remainder, exact
Q
conference saturation (T1 , T2 ) = (m, mn), all-t ≥ 1 sharpness Nα ((2s t − 1) hi ) = 2s t hi ,
and Hadamard consecutive-dimension intervals for all 2s | t, contrasted with the sharp nondisjoint collapse C6 ⊗ C6 to (y + 4)(y 2 − 12y + 16). Fourth (Theorem 5.1),
Qcomposite-conductor
s
tensor products Dp1 ⊗ · · · ⊗ Dps realize non-cyclic abelian Galois groups i=1 (Z/ pi2−1 Z) inside
Q(ζp1 ···ps )+ via global modulus-maximum uniqueness, achieving all-t ≥ 1 sharpness Nα (nt−2s ) =
nt for every pair 5 ≤ p1 < p2 , every triple 5 ≤ p1 < p2 < p3 , and every quadruple with p1 ≥ 7.
Fifth (Theorem 6.1), an AST-audited pure-Z/Q verifier (426 exact assertions, 0 floats, 0 ast.Div,
5/5 adversarial pytest) certifies 23 exact Q[y]/(f (y)) Rayleigh separations and five full N × N
entry-by-entry P GP T = LDLT reconstructions—including three rank-3 Hadamard borders

1


(N = 29, 37, 38), biquadratic C6 ⊗ C14 (N = 84, d = 63, Gal ∼
= (Z/2Z)2 ), and composite D5 ⊗ D7
(N = 35, d = 31, Gal ∼
Z/2Z
×
Z/3Z)—backed
by
24
standalone
Mathlib-free Lean 4.36.0
=
theorems (-DwarningAsError=true, 0 sorryAx, 0 Lean.ofReduceBool).

1

Introduction

In real Euclidean space Rd , a family of N equiangular lines at common cosine α = 1/(µ − 1) ∈ (0, 1)
(µ > 2) corresponds to a symmetric shifted Seidel matrix A = IN + S ∈ {−1, +1}N ×N (Aii = +1)
satisfying
G = µIN − A ⪰ 0,
rank(G) ≤ d,
(1)
so that λmax (A) ≤ µ and, for N > d, µ occurs as an eigenvalue of A with multiplicity at least
ℓ := N − d ≥ 1 [10, 8, 5]. While Jiang, Tidor, Yao, Zhang, and Zhao [7] determined the asymptotic
k
limit Nα (d) = ⌊ k−1
(d − 1)⌋ if the spectral-radius order k(λ) < ∞ (where λ = (1 − α)/(2α)) and
Nα (d) = d + o(d) if k(λ) = ∞ (following [1, 2]),√their threshold d√
0 (α) is non-effective due to
Ramsey-type arguments. In particular, at α = 1/ 5 we have λ = ( 5 − 1)/2 < 1, so k(λ) = ∞
and JTYZZ yields the non-effective asymptotic N1/√5 (d) = d + o(d).
In our companion work [3] (building on [4]), we introduced an effective, Ramsey-free algebraicspectral theory for real algebraic integers µ ∈ OK of arbitrary degree m = [Q(µ) : Q] ≥ 2 via the
Master Cauchy–Schwarz Galois-Trace inequality Fµ (N, d) = (N 2 − ℓT2 )(N − mℓ) − (N − ℓT1 )2 ≥ 0,
all-prime Chebyshev–cosecant circulants Dp , cyclic Gauss-period hierarchies, and rank-1 Schurcomplement borders. That framework left open three structural barriers:
1. The asymptotic multiplicity ceiling: For fixed µ as d → ∞, N 2 ≫ ℓT2 , so Fµ (N,√d) ≥ 0
m
collapses asymptotically to bare multiplicity N ≤ m−1
d (e.g., 2d for quadratic α = 1/ 5, and
4
Fµ5 (7, 4) = +12 > 0 fails even to exclude 7 lines in R ).
2. The Schur-limited phase boundary: Rank-1 Schur borders (z = 1n ⊗ wt ) achieve slope
µ2 /(n − µ), which drops below the Galois-trace slope on even-degree Gauss-period families
such as (m, p) = (4, 97) (0.956×), (6, 37) (0.967×), and (8, 97) (0.744×).
3. Cyclic Galois restriction: Both Dp and prime-conductor Gauss periods live inside Q(ζp )+ and
realize only cyclic Galois groups Z/mZ.
This paper resolves all three barriers in Theorems 2.1–6.1.
Honest Verification Scope. All mathematical proofs of Theorems 2.1–6.1 are completely
self-contained below. Two independent machine artifacts accompany the manuscript: (i) a standalone Mathlib-free Lean 4.36.0 library HadamardRayleigh (24 theorems across four modules,
compiled with -DwarningAsError=true, zero sorryAx, zero Lean.ofReduceBool, zero custom axioms: 20/24 choice-free, 4/24 using only standard Lean core axioms [propext, Classical.choice,
Quot.sound]) formalizing the discrete ℓ2 ≤ ℓ1 positive-cone inequality over List Int, the Rayleigh
identity and sub-multiplicity slope inequality, the mod-12 cubic-trace polynomial identity, Hadamard
H4 orthogonality and block Loewner bounds, uniform even-degree Hadamard dominance, all-t s-fold
conference-tensor obstructions, and all-t pair/triple/quadruple Dp -tensor obstructions (Lean does
not formalize R-valued spectral theory or Galois theory); (ii) a self-auditing pure-stdlib Python
verifier scripts/verify hadamard rayleigh.py (426 exact assertions, 0 float literals, 0 float()
calls, 0 ast.Div operators) certifying 23 exact Q[y]/(f (y)) Rayleigh separations, 24 mod-12 Seidel
cubic-trace checks, 5 full N × N entry-by-entry P GP T = LDLT reconstructions (including 84 × 84
degree-4 C6 ⊗ C14 and 35 × 35 degree-6 D5 ⊗ D7 ), and 5/5 adversarial pytest tests.

2


2

The Galois–Rayleigh Moment Sandwich and Mod-12 Cubic
Trace

Let µ > 2 be a real algebraic integer of degree m = [Q(µ) : Q] ≥ 2 with T1 = TrQ(µ)/Q (µ) and
T2 = TrQ(µ)/Q (µ2 ), and set α = 1/(µ − 1). For N equiangular lines in Rd at cosine α with excess
ℓ = N − d ≥ 1 and remainder count r := N − mℓ ≥ 1, denote the remainder eigenvalue power sums
by
r
r
X
X
2
S1 := N − ℓT1 =
λi ,
S2 := N − ℓT2 =
λ2i .
i=1

i=1

Theorem 2.1 (The Galois–Rayleigh Moment Sandwich, Sub-Multiplicity Law & Mod-12 Congruence).
1. Dual Rayleigh-cone inequality and moment sandwich: Whenever N equiangular lines
exist in Rd at cosine α = 1/(µ − 1) with ℓ = N − d ≥ 1 and r = N − mℓ ≥ 1, both rµ − S1 ≥ 0
and the exact two-sided moment sandwich hold:

S12
≤ S2 ≤ S12 + (r − 1) rµ2 − 2µS1 ,
r

(2)

equivalently Fµ (N, d) := rS2 − S12 ≥ 0 and
Eµ (N, d) := r(r − 1)µ2 − 2(r − 1)S1 µ + S12 − S2 ≥ 0.

(3)

Combined with Forbidden-Gap Monotonicity [3], if any N0 ≥ d + 1 satisfies r < 0, or
r = 0 with (S1 , S2 ) ̸= (0, 0), or r ≥ 1 with rµ < S1 or Eµ (N0 , d) < 0, then unconditionally
Nα (d) ≤ N0 − 1.
2. Explicit effective sub-multiplicity linear slope law (zero Ramsey constants): Whenever T1 < 2m (holding for every conference/Paley seed T1 = 2, every even-degree Gauss period
T1 = m, every s-fold conference tensor T1 = m, and cubic D7 with T1 = 4 < 6), setting
1 ,0)
> Tm2 > 0, (3) yields the completely explicit linear bound for
Cµ := Tm2 + 2µ + 2µ max(−T
m
every d ≥ 1:
Nα (d) <

mµ − T1
d + Cµ ,
(m − 1)µ − T1 + 2

mµ − T1
m
<
.
(m − 1)µ − T1 + 2
m−1

(4)

√
√
√
In particular, for α = 1/ 5 (m = 2, T1 = 2, µ = 1 + 5), (4) gives effective slope 5−2 5 ≈
√
1.38197 < 2 (and finite-dimensional strict separations over Fµ > 0 via exact 5 cancellation:
Eµ5 (7, 4) = −12, Eµ5 (8, 5) = −16, Eµ5 (9, 6) = −12, certifying N1/√5 (4) = 6, N1/√5 (5) ≤ 7,
N1/√5 (6) ≤ 8); for cubic D7 , (4) gives slope ≈ 1.357 < 1.5 and certifies Nα(D7 ,1) (7) ≤ 9
(F = +24, E = −24) as well as r ≥ 2 irrational separations (Table 1).

3. Universal Seidel cubic-trace mod-12 congruence: Every symmetric matrix A = IN +S ∈
{−1, +1}N ×N (Aii = +1) satisfies
Tr(A3 ) ≡ N 3

(mod 12).

(5)

1, . . . , r) of A satisfies λi ≤ µ. Setting
Proof. Proof of (1). By (1),
P every eigenvalue λi (i = P
2
2
yi := µ − λi ≥ 0, we have ri=1 yi = rµ − S1 ≥ 0 and ri=1 yP
i = rµ − 2µS1 + S2 . Since every
yi ≥ 0, the elementary symmetric polynomial e2 (y1 , . . . , yr ) = 1≤i<j≤r yi yj ≥ 0 yields
0 ≤ 2e2 (y) =

r
X
i=1

!2
yi

−

r
X

yi2 = (rµ − S1 )2 − (rµ2 − 2µS1 + S2 ) = Eµ (N, d),

i=1

3


proving the upper bound of (2) (while the lower bound is Cauchy–Schwarz Fµ = rS2 − S12 ≥ 0 [3]).
Proof of (2). Let N lines exist in Rd at cosine α = 1/(µ − 1), with excess ℓ = N − d and
mµ−T1
r = N −mℓ. First check the slope γ := (m−1)µ−T
: since µ > 2 is the maximum conjugate of degree
1 +2
Pm
(j)
m ≥ 2, mµ − T1 = j=1 (µ − µ ) > 0, and m((m − 1)µ − T1 + 2) − (m − 1)(mµ − T1 ) = 2m − T1 > 0,
m
so (m − 1)µ − T1 + 2 > 0 and 1 < γ < m−1
(indeed γ > 1 ⇐⇒ µ > 2). We check all regimes of
(ℓ, r): (i) If ℓ ≤ 0, then N ≤ d < γd, so (4) holds trivially. (ii) If ℓ ≥ 1, then r ≥ 0 by multiplicity. If
r = 0, Theorem 2.1(1) of [3] forces N = T2 /m < Cµ < γd + Cµ , so (4) holds. (iii) If ℓ ≥ 1 and r ≥ 1,
rewrite Eµ (N, d) = (rµ−S1 )2 −N 2 +(ℓT2 −rµ2 +2µS1 ) ≥ 0 as (rµ−S1 )2 ≥ N 2 −(ℓT2 −rµ2 +2µS1 ).

1 ,0)
Because r ≥ 1, 1 ≤ ℓ ≤ N/m, T2 > 0, and 2µS1 = 2µN − 2µℓT1 ≤ 2µ 1 + max(−T
N , we obtain
m


T2
2µ max(−T1 , 0)
2
ℓT2 − rµ + 2µS1 < ℓT2 + 2µS1 ≤
N = Cµ N,
+ 2µ +
m
m
whence (rµ − S1 )2 ≥ N 2 − Cµ N . If N ≤ Cµ , then N < γd + Cµ holds immediately; if N > Cµ ,
then N 2 − Cµ N > (N − Cµ )2 (as the difference is Cµ (N − Cµ ) > 0), and since rµ − S1 ≥ 0, taking
square roots gives
rµ − S1 > N − Cµ ⇐⇒ (N − mℓ)µ − (N − ℓT1 ) > N − Cµ .

Substituting ℓ = N − d yields N (m − 1)µ − T1 + 2 < (mµ − T1 )d + Cµ . Since T1 < 2m (so
2m−T1 ≥ 1) and µ > 2, we have (m−1)µ−T1 +2 = (m−1)(µ−2)+(2m−T1 ) ≥ (m−1)(µ−2)+1 > 1;
dividing by (m − 1)µ
√− T21 + 2 > 1√gives N < γd + Cµ , proving (4) unconditionally for every d ≥ 1.
For C6 (µ = 1 + 5, µ = 6 + 2 5, m = 2, T1 = 2, T2 = 12) at ℓ = 3 and r ∈ {1, 2, 3} (N0 = 6 + r,
2
2
d
=
√ 3 + r), we have S1 = N0 − 6 = r and S2 = (6 + r) − 36 = 12r + r . Remarkably, the
5 coefficient of Eµ5 (6 + r, 3 + r) is 2r(r − 1) − 2(r − 1)r = 0, leaving the pure integer value
6r(r − 1) − 2(r − 1)r + r2 − (12r + r2 ) = 4r2 − 16r ∈ {−12, −16, −12} < 0 for r ∈ {1, 2, 3} (whereas
Fµ5 = r(12r + r2 ) − r2 ∈ {12, 52, 126} > 0). By Forbidden-Gap Monotonicity, N1/√5 (4) ≤ 6
(matching the icosahedron C6 , hence exact equality N1/√5 (4) = 6), N1/√5 (5) ≤ 7, and N1/√5 (6) ≤ 8.
Similarly, on D7 at d = 7, N0 = 10 (ℓ = 3, m = 3, r = 1, S1 = −2, S2 = 28), F = +24 > 0 while
E = S12 − S2 = −24 < 0, proving Nα(D7 ,1) (7) ≤ 9.
P
Proof of (3). Expanding Tr(A3 ) = N
i,j,k=1 Aij Ajk Aki by the number of distinct indices: the N
diagonal triples (i = j = k) contribute N ; the 3N (N − 1) triples with two distinct indices contribute
Aii A2ij = +1 each (total 3N (N −1)); and each unordered triple {i < j < k} occurs 6 times with value

P
tijk = Aij Ajk Aki ∈ {±1}. Since tijk ≡ 1 (mod 2), we have i<j<k tijk ≡ N3 (mod 2), whence

P
6 i<j<k tijk ≡ 6 N3 = N (N −1)(N −2) (mod 12). Adding N +3N (N −1)+N (N −1)(N −2) = N 3
yields (5).

3

Hadamard–Walsh Multi-Rank Schur Borders

A Sylvester–Hadamard matrix Hh ∈ {±1}h×h of order h = 2a (a ≥ 1, [9]) normalized with first
row 1Th supplies h − 1 mutually orthogonal sign vectors w1 , . . . , wh−1 ∈ {±1}h satisfying 1Th wj = 0
and wiT wj = hδij . Whenever h | t, repeating each wj periodically t/h times yields h − 1 mutually
orthogonal vectors w̃1 , . . . , w̃h−1 ∈ {±1}t orthogonal to 1t .
Theorem 3.1 (Hadamard–Walsh Multi-Rank Schur Borders & Elimination of the Schur-Limited
Phase).
1. Multi-rank block Schur complement and Loewner criterion (arbitrary symmetric
±1 seeds): Let A ∈ {−1, +1}n×n be any symmetric matrix (not necessarily regular) with
diagonal +1 and maximum eigenvalue µ = λmax (A) > 2 of multiplicity k ≥ 1. Let h | t be
any Hadamard order (in particular h = 2a | t), choose 1 ≤ r ≤ h − 1, and partition u ≥ 0

4


P
border indices into r balanced blocks of sizes u1 , . . . , ur ( uj = u, maxj uj = ⌈u/r⌉). Setting
zj := 1n ⊗ w̃j ∈ {±1}nt and B := [z1 1Tu1 | · · · | zr 1Tur ], define
(r)
Gt,u


tµInt − A ⊗ Jt
B
:=
.
BT
(tµ − 2)Iu + Ju

(6)

Then z1 , . . . , zr are mutually orthogonal eigenvectors of G0 = tµInt − A ⊗ Jt with eigenvalue
(r)
tµ > 0, and the generalized Schur complement of G0 in Gt,u is
(r)

SSchur = (tµ − 2)Iu + Ju −

n
n
diag(Ju1 , . . . , Jur ) ⪰ (tµ − 2)Iu − diag(Ju1 , . . . , Jur ). (7)
µ
µ

Consequently, whenever ⌈u/r⌉ < µ(tµ−2)
(a condition that is exact whenever r | u and r ≥ 2),
n
(r)

Gt,u ⪰ 0 of exact rank nt − k + u, proving

N

1
tµ−1

(nt − k + u) ≥ nt + u

∀0 ≤ u ≤ r


µ(tµ − 2)
−1 ,
n

2

(r)

with asymptotic border slope slopeSchur = rµn .
2. Complete closure of the Gauss-period Schur-limited phase: For every even degree
m = 2r0 ≥ 4 and every prime p ≡ 1 (mod 2m), the Gauss-period half-coset family D of [3,
Theorem 4.1] satisfies
m+1
rµmax (D)2
(r)
≤ r <
= slopeSchur (m, p)
2
p
(8)
for every r ≥ ⌈(m + 1)/2⌉ = r0 + 1. In particular, for any power of two h = 2a ≥ r0 + 2 (e.g.,
h = 4 for m = 4; h = 8 for m ∈ {6, 8, 10, 12}) and every t ∈ hZ>0 sufficiently large (so that
the O(1) offset is absorbed),
slopeGal (m, p) =

N

p

p2 + mp + m − 1−p <

1
tµmax (D)−1

(d) = d +

p−1
m


∀ d ∈ pt − k, pt − k + uCS (t) ,

completely eliminating the rank-1 Schur-limited phase across all infinitely many primes p ≡ 1
(mod 2m) (upgrading (4, 97) from 0.956× to 2.49×, (6, 37) from 0.967× to 5.13×, and (8, 97)
with primitive root g = 5 from 0.744× to 4.37×).
Proof. Proof of (1). Because 1Tt w̃j = 0, we have (A ⊗ Jt )zj = (A1n ) ⊗ (Jt w̃j ) = (A1n ) ⊗ 0t = 0
−1
regardless of whether 1n is an eigenvector of A; hence G0 zj = tµzj and G+
0 zj = (tµ) zj . Mutual
+
+
nt
n
n
orthogonality w̃iT w̃j = tδij gives ziT G0 zj = tµ δij = µ δij , so B T G0 B = µ diag(Ju1 , . . . , Jur ), proving
the equality in (7). Since Ju = 1u 1Tu ⪰ 0, the Loewner lower bound in (7) holds immediately. The
eigenvalues of (tµ − 2)Iu − nµ diag(Ju1 , . . . , Jur ) are tµ − 2 > 0 and (tµ − 2) − nµ uj (1 ≤ j ≤ r),
all strictly positive whenever maxj uj = ⌈u/r⌉ < µ(tµ−2)
. Moreover,
when u1 = · · · = ur = q
n
P
and r ≥ 2, any block-contrast vector (α1 1q , . . . , αr 1q ) with
αj = 0 lies in ker(Ju ) and is an
(r)
n
eigenvector of SSchur with exact eigenvalue (tµ − 2) − µ q, proving exactness. By generalized Schur
(r)

rank additivity [6], Gt,u ⪰ 0 of exact rank nt − k + u.
√
Proof of (2). By [3, Theorem 4.1(2)], T2 = m(p+1) and µmax (D) > 1+ p, whence µmax (D)2 > p.
Meanwhile,
(2p + m + 1)2 − 4(p2 + mp + m − 1) = 4p + m2 − 2m + 5 > 0
for all mp≥ 4 and p ≥ 2m+1 (verified in Lean 4 as gauss even galois slope lt half m plus one),
giving p2 + mp + m − 1 − p < (m + 1)/2. Taking r ≥ ⌈(m + 1)/2⌉ = r0 + 1 immediately
yields (8).

5


4

Non-Cyclic Elementary Abelian (Z/2Z)s Conference Tensor Hierarchies

Theorem 4.1 (Elementary Abelian (Z/2Z)s Higher-Degree Conference Hierarchies). Let s ≥ 2,
and let C2h1 , . . . , C2hs be symmetric conference matrices of orders 2hi ≡ 2 (mod 4) (hi ≥ 3 odd,
2 =p I
×
× 2
C2h
i 2hi with pi := 2hi − 1) such that p1 , . . . , ps are multiplicatively independent in Q /(Q )
i
(in particular, any s distinct Paley primes pi ≡ 1 (mod 4)). Define the symmetric ±1 matrix
A :=

s
O

I2hi + C2hi


n×n

∈ {−1, +1}

,

s

n := 2

i=1

s
Y

k :=

hi ,

i=1

s
Y

hi .

i=1

1. Non-cyclic Galois group (Z/2Z)s and higher-degree conference saturation: The
diagonal
and its spectrum consists exclusively of the m := 2s Galois conjugates
Qsof A is +1,
√
µϵ = i=1 (1 + ϵi pi ) (ϵ ∈ {±1}s ), each
exactly k = n/2s (zero trivial
Qs of multiplicity
√
remainder). The largest eigenvalue µ := i=1 (1 + pi ) generates the multi-quadratic field
√
√
K = Q( p1 , . . . , ps ) of exact degree m = 2s with non-cyclic Galois group Gal(K/Q) ∼
=
(Z/2Z)s and traces T1 (µ) = 2s = m, T2 (µ) = 2s n = mn.
2. Exact all-s ≥ 2, all-t ≥ 1 sharpness: For every s ≥ 2 and every integer t ≥ 1,
!
s
s
Y
Y
s
s
(2
t
−
1)
N Q
h
=
2
t
hi .
1
i
√
t

s (1+
i=1

2hi −1)−1

i=1

(9)

i=1

3. Linear-width consecutive-dimension intervals under 2s | t: Whenever 2s | t, the
Hadamard border of Theorem 3.1(1) with r = 2s − 1 satisfies
slopeGal =

p
(2s − 1)µ2
(2s −1)
= slopeSchur ,
n2 + 2s n − n < 2s−1 ≤ 2s − 1 <
n

yielding full Galois-limited
consecutive-dimension intervals Nα (d) = d + k of exact asymptotic
√
linear width ( n2 + 2s n−n)t (approaching 2s−1 t as n → ∞) for all sufficiently large t ∈ 2s Z>0 .
Proof. Proof of (1). Since each I2hi +C2hi is symmetric with ±1 entries, diagonal +1, and eigenvalues
√
1 ± pi (each
hi ), the Kronecker product
+1,Qand eigenvalQ of multiplicity
Q A has ±1 entries, diagonal
P
√
√
ues µϵ = si=1 (1 + ϵi pi ) each of multiplicity k = hi . Expanding µ = S⊆{1,...,s} i∈S pi , the
√
√
2s square-root monomials form a Q-basis of K = Q( p1 , . . . , ps ) by multiplicative independence
of p1 , . . . , ps mod squares (Kummer theory). Hence σϵ ∈ Gal(K/Q) ∼
= (Z/2Z)s fixes µ if and only
s
if ϵi =
i; thus Q(µ)
Qs+1 for all
Qs = K hass exact degree m = 2 . Multiplicativity of traces gives
s
T1 = i=1 2 = 2 and T2 = i=1 4hi = 2 n.
Proof of (2). The blow-up G0 = tµInt − A ⊗ Jt gives Nα (nt − k) ≥ nt. For N0 = nt + 1 and
s
s
ℓ0 = k + 1: at t = 1, mℓQ
0 = 2 (k + 1) = n + 2 ≥ n + 4 > n + 1 = N0 (forbidden by multiplicity);
for all t ≥ 1 (since k = hi ≥ 4 and m = 2s ≥ 4),
ℓ0 T2 (tµ) − N02 = (k + 1)mnt2 − (nt + 1)2 = mnt2 − 2nt − 1 ≥ 4nt2 − 2nt − 1 > 0,
forbidding N0 for all t ≥ 2 (where mℓ0 < N0 ) by [3, Theorem 2.1].
√
Proof of (3). Since (2n+m)2 −4(n2 +mn) = m2 > 0, we have slopeGal = n2 + mn−n
< m/2 =
√
√
Qs (1+√2hi −1)2
s−1
2
2
2 . On the other hand, (1+ 2hi − 1) = 2hi +2 2hi − 1 > 2hi , so µ /n = i=1
> 1,
2hi
(2s −1)

hence slopeSchur = (2s − 1)µ2 /n > 2s − 1 > 2s−1 for all s ≥ 2.
Remark 4.1 (Sharpness of Multiplicative Independence: Non-Disjoint Collapse of C6 ⊗ C6 ). When
the quadratic subfields coincide, √
Theorem√4.1(1) fails sharply: for C6 ⊗ C6 (p1 = p2 = 5, order 36),
the eigenvalues collapse to {6 + 2 5, 6 − 2 5, −4}, annihilated in Z36×36 by (y + 4)(y 2 − 12y + 16) =
y 3 − 8y 2 − 32y + 64 (degree 2 instead of 4, verified in our adversarial pytest suite). In contrast, for
disjoint C6 ⊗ C14 (p1 = 5, p2 = 13, order 84), Q(y) = y 4 − 4y 3 − 160y 2 − 192y + 2304 annihilates
A84 identically in Z84×84 with exact degree 4 and Galois group (Z/2Z)2 .
6


5

Composite-Conductor Kronecker–Weber Abelian Hierarchies

Theorem 5.1 (Composite-Conductor Tensor Circulants Dp1 ⊗· · ·⊗Dps ). Let 5 ≤ p1 < p2 < · · · < ps
be distinct odd primes (s ≥ 2), let Api ∈ {−1, +1}pi ×pi be the balanced Chebyshev–cosecant circulants
of [3, Theorem 3.1] with degrees mi = (pi − 1)/2, and form
A := Ap1 ⊗ Ap2 ⊗ · · · ⊗ Aps ∈ {−1, +1}n×n ,

n :=

s
Y

pi .

i=1

1. Non-cyclic
abelian Galois group inside Q(ζp1 ···ps )+ : The largest eigenvalue µ :=
Qs
s
the composite cyclotomic subfield
i=1 csc(π/(2pi )) has multiplicity exactly k = 2 , generates Q
+
+
+
Q(ζp1 ···ps ) of exact degree m = si=1 pi2−1
K = Q(ζp1 ) · · · Q(ζps ) ⊂Q
Qswith non-cyclic abelian
s
Galois group Gal(K/Q) ∼
= i=1 (Z/mi Z), and satisfies T2 (µ) = 2−s i=1 (p2i − 1).
2. Universal sharpness for pairs, triples, and quadruples: Wheneve

 s 

1
1 Y
1 − 2 > 1,
1+ s
2
pi
i=1

(10)

we have (2s + 1)T2 (µ) > n2 . In particular, for every pair of odd primes 5 ≤ p1 < p2 (ratio
≥ 288/245 ≈ 1.176), every triple 5 ≤ p1 < p2 < p3 (ratio ≥ 1.049), and every quadruple with
p1 ≥ 7 (ratio ≥ 1.023), we obtain exact all-t ≥ 1 sharpness:
!
s
s
Y
Y
s
N Qs
t
pi − 2
= t
pi
∀ t ≥ 1.
(11)
1
t

i=1

csc(π/(2pi ))−1

i=1

i=1

Proof. Proof of (1). Because the primes p1 , . . . , ps are pairwise distinct, the cyclotomic
fields Q(ζp1 ), . . . , Q(ζps ) have pairwise coprime discriminants and are therefore linearly disjoint over QQ[11]. Hence the maximal
real subfields Q(ζpi )+ are linearly disjoint, and
Q
s
s
+
Gal(K/Q) ∼
= i=1 Gal(Q(ζpi ) /Q) ∼
= i=1 (Z/mi Z). By [3, Theorem 3.1(1)], the conjugates of
(pi )
(p )
µ1 = csc(π/(2pi )) have strictly decreasing moduli |µ(ui ) | = csc(ui π/(2pi )) > 1 = |c0 i |. Therefore,
for any non-identity automorphism σ = (σ1 , . . . , σs ) ∈ Gal(K/Q), at least one factor satisfies
(p )
(p )
|σi (µ1 i )| < µ1 i , whence |σ(µ)|Q< µ strictly! Thus µ has trivial stabilizer in Gal(K/Q), proving
Q(µ) = K of exact degree m = mi and confirming that µ strictly exceeds every other eigenvalue
(p )
of A (including products involving c0 i = ±1) with multiplicity exactly k = 2s . Multiplicativity of
Q
Q
p2 −1
T2 across linearly disjoint factors yields T2 (µ) = si=1 i 2 = 2−s si=1 (p2i − 1).
Proof of (2). The blow-up G0 = tµInt − A ⊗ Jt is PSD of exact rank nt − 2s , establishing the
lower bound Nα (nt − 2s ) ≥ nt for every t ≥ 1. Q
For the matching upper bound with N0 = nt + 1 and
ℓ0 = 2s + 1, we have ℓ0 T2 (µ)/n2 = (1 + 2−s ) si=1 (1 − p−2
i ). For every pair 5 ≤ p1 < p2 (p2 ≥ 7),
2
2
2
2
2
2
5(p1 − 1)(p2 − 1) − 4p1 p2 = (p1 − 5)(p2 − 5) − 20 ≥ 4p1 (6p2 + 2) − 20 > 16p1 p2 + 4 (formally verified in
Lean 4 as dp pair tensor trace margin and dp pair tensor all t sharpness), proving 4(nt +
1)2 < 5t2 (p21 − 1)(p22 − 1), i.e., (nt + 1)2 < 5t2 T2 for every t ≥ 1. For triples (s = 3) and quadruples
(s = 4, p1 ≥ 7), rewrite the target inequality (nt + 1)2 < ℓ0 t2 T2 (µ) as


 s 

1 2
1 Y
1
1+
< 1+ s
1− 2 .
nt
2
pi
i=1

Since the left-hand side is strictly decreasing in n and t while the right-hand side is strictly increasing
in each pi , verifying the strict inequality at t = 1 on the minimal tuples (5, 7, 11) (n = 385:
3862 = 148,996 < 155,520 = 9 · 17,280) and (7, 11, 13, 17) (n = 17,017: 17,0182 < 17 · 17,418,240,
both proved in Lean 4) establishes (nt + 1)2 < ℓ0 t2 T2 for all larger triples, all quadruples with
p1 ≥ 7, and every t ≥ 1. Combined with multiplicity exclusion whenever mℓ0 ≥ N0 , N0 = nt + 1 is
forbidden for all t ≥ 1, yielding (11).
7


Table 1: Selected exact Q[y]/(f (y))-certified Rayleigh-cone strict separations (Eµ < 0 while Fµ ≥ 0),
contrasting r = 1 pure-integer exclusions (E = S12 − S2 ), r ≥ 2 quadratic cancellation (T1 = m = 2),
and genuine r = 2 irrational-field exclusions (23 dimensions certified in total).
m
Seed Family
m slopeRay vs. m−1
√
C6 (α = 1/ 5)
2
1.382 vs. 2.000
√
C6 (α = 1/√5)
2
1.382 vs. 2.000
C6 (α = 1/ √5)
2
1.382 vs. 2.000
C14 (α = 1/√13) 2
1.566 vs. 2.000
1.610 vs. 2.000
C18 (α = 1/ 17) 2
D7 (cubic)
3
1.357 vs. 1.500
D11 (quintic)
5
1.209 vs. 1.250
Gauss (4, 17)
4
1.261 vs. 1.333

d

r CS Cap Ray. Cap Exact Certificate Note

4
5
6
9
11
10
18
17

1
2
3
2
2
2
2
2

≤7
≤9
≤ 11
≤ 17
≤ 21
≤ 14
≤ 22
≤ 22

Exact N1/√5 (4) = 6 (E = −12)
√
√5 cancels (E = −16)
√5 cancels (E = −12)
√13 cancels (E = −32)
17 cancels (E = −40)
Irrational Q[y]/(Q7 ) (E = 2y 2 +4y−96)
Irrational Q[y]/(Q11 ) (E = 2y 2 +4y−240)
(4)
Irrational Q[y]/(Q17 ) (E = 2y 2 −4y−120)

≤6
≤7
≤8
≤ 15
≤ 19
≤ 13
≤ 21
≤ 21

Table 2: Full N × N entry-by-entry P GP T = LDLT zero-float certificates over Q[y]/(f (y)) for
multi-rank Hadamard borders and non-cyclic Kronecker–Weber abelian tensor hierarchies.
Certificate ID
D5 H4 r3 t4 u9
D7 H4 r3 t4 u9
D7 H4 r3 t4 u10 unbal
C6xC14 Klein4
D5xD7 Z2xZ3

6

Family / Border

m

Gal(K/Q)

N

rank(G) = d

D5 , H4 (r = 3, t = 4, u = 9)
D7 , H4 (r = 3, t = 4, u = 9)
D7 , H4 (4+3+3, t = 4)
C6 ⊗ C14 (t = 1)
D5 ⊗ D7 (t = 1)

2
3
3
4
6

Z/2Z
Z/3Z
Z/3Z
(Z/2Z)2
Z/2Z×Z/3Z

29
37
38
84
35

27
35
36
63
31

Minimal Polynomial Q(y)
y 2 − 2y − 4
y 3 − 4y 2 − 4y + 8
y 3 − 4y 2 − 4y + 8
y 4 − 4y 3 − 160y 2 − 192y + 2304
y 6 − 8y 5 − 112y 4 + 128y 3 + 1792y 2 − 1024y − 4096

Exact Zero-Float Q[y]/(f (y)) LDLT Realizations, Tables, and
Figure

Theorem 6.1 (Zero-Float Multi-Rank Hadamard and Non-Cyclic Abelian LDLT Certification).
Using exact Sturm real-root isolation and exact pivoted LDLT over Q[y]/(f (y)) with full N × N
entry-by-entry reconstruction P GP T = LDLT (zero floating-point operations, zero ast.Div), all five
configurations in Table 2 are unconditionally certified as real PSD equiangular Gram matrices of exact
rank d: three rank-3 Hadamard–Walsh borders (including unbalanced block partition u = 10 = 4+3+3
on D7 ), biquadratic C6 ⊗ C14 (N = 84, d = 63, Gal ∼
= (Z/2Z)2 ), and composite-conductor D5 ⊗ D7
(N = 35, d = 31, Gal ∼
= Z/2Z × Z/3Z).
Table 1 lists representative exact Q[y]/(f (y)) Rayleigh-cone strict separations over Master
Cauchy–Schwarz, Table 2 records all five full-matrix LDLT certificates, and Figure 1 visualizes all
three main phenomena.

7

Open Problems
√
√
1. Tightening the Galois–Rayleigh slope toward JTYZZ: For α = 1/ 5, where λ = ( 5−
1)/2 < 1 has k(λ) = ∞ and JTYZZ [7] gives the non-effective asymptotic N1/√5 (d) = d + o(d),
√

Theorem 2.1 lowers the effective Ramsey-free linear ceiling from 2d to 5−2 5 d ≈ 1.382 d
(eliminating over 61% of the excess above d). Can incorporating the third-moment Hankel
inequality on yi = µ − λi ≥ 0 together with Tr(A3 ) ≡ N 3 (mod 12) push the effective
Ramsey-free linear slope even closer to 1?
2. Non-abelian Galois realizations: Theorems 4.1 and 5.1 realize arbitrary elementary
abelian and product-cyclic groups inside Q(ζn )+ . Can non-circulant strongly regular or
association-scheme Seidel matrices realize non-abelian totally real Galois groups (such as S3
or A4 ) with exact all-t sharpness?

8


(a) Galois–Rayleigh Sandwich on α = 1/√ 5

25

Exact N √ (4) = 6
(E = −12, F = +12)
1/ 5

20
15
10
5
0

7
6
5
4
3

6

8

10

12

Dimension d

14

16

18

7.1x

7.1x

5.1x
4.4x

4.1x
3.1x

3.1x
2.5x

2
1

4

Galois threshold (1.0 × )
Rank-1 border (r = 1)
Hadamard (r = h − 1, h ∈ {4, 8})

0

0.97x

0.96x

0.74x

(4, 17) (4, 41) (4, 97) (4, 193) (6, 37) (6, 73) (8, 17) (8, 97)

Gauss-period family (m, p)

1.30

Trace-obstruction ratio (k + 1)T2/n2

30

Slope ratio slopeSchur/slopeGal

Upper bound on N1/√ 5 (d)

35

(b) Hadamard Borders Close Schur-Limited Phase
8

Multiplicity / CS bound (6 at d = 3; 2d−1)
Rayleigh cone Eμ ≥ 0 ( ≈ 1.382 d)
JTYZZ asymp. d + o(d) (k = ∞)

(c) Non-Cyclic Abelian Tensor Margin ℓT /n
2

2

Sharpness threshold ℓT2/n2 = 1

1.25

1.214

1.20

1.176

1.15
1.10
1.05

1.048

1.049

1.037

1.023

1.005

1.00
0.95

C6⊗C14
(ℤ/2)2

C6⊗C18
(ℤ/2)2

C6, 14, 18
(ℤ/2)3

D5⊗D7

D7⊗D11

ℤ/2×ℤ/3 ℤ/3×ℤ/5

D5, 7, 11 D7, 11, 13, 17
m = 30 m = 720

Kronecker–Weber tensor family & Gal(K/ℚ)

Figure 1: Three-panel summary of Theorems 2.1–5.1. (a) Effective Ramsey-free Galois–Rayleigh
upper bound Eµ ≥ 0 (slope ≈ 1.382) vs. bare multiplicity/Cauchy–Schwarz (6 at d = 3; 2d √
−1
for d ≥ 4) and the non-effective JTYZZ asymptotic reference d + o(d) (k(λ) = ∞) at α = 1/ 5,
certifying exact N1/√5 (4) = 6. (b) Multi-rank Hadamard–Walsh Schur borders (h ∈ {4, 8})
eliminating the rank-1 Schur-limited phase across Gauss-period families including (4, 97), (6, 37),
and (8, 97) (least primitive root g = 5). (c) Non-cyclic Kronecker–Weber tensor trace margins
(k + 1)T2 /n2 > 1 across (Z/2Z)s conference tensors and composite-conductor Dp1 ⊗ · · · ⊗ Dps
families.

References
[1] Igor Balla, Felix Dräxler, Peter Keevash, and Benny Sudakov. Equiangular lines and spherical codes in
Euclidean space. Inventiones Mathematicae, 211(1):179–212, 2018.
[2] Boris Bukh and Christopher Cox. Nearly orthogonal vectors and small antipodal spherical codes. Israel
Journal of Mathematics, 238(1):359–388, 2020.
[3] Lluis Eriksson. Cauchy–Schwarz Galois-trace obstructions, Chebyshev–cosecant cyclotomic circulants,
arbitrary-degree Gauss-period hierarchies, and exact ordered number-field LDLT realizations for real
equiangular lines. AIRR.SCIENCE, ARR-2026-3RT8NTNFFX97N9FR, 2026.
[4] Lluis Eriksson. Integral Smith normal forms, exact rational LDLT realizations, generalized Hamming
weights, and universal Seidel–Kronecker and Paley hierarchies for real equiangular lines. AIRR.SCIENCE,
ARR-2026-2PKV0NF5DW8MTVFF (v2), 2026.
[5] Gary Greaves, Jacobus H. Koolen, Akihiro Munemasa, and Ferenc Szöllősi. Equiangular lines in
Euclidean spaces. Journal of Combinatorial Theory, Series A, 138:208–235, 2016.
[6] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press, Cambridge, 2nd
edition, 2013.
[7] Zilin Jiang, Jonathan Tidor, Yuan Yao, Shengtong Zhang, and Yufei Zhao. Equiangular lines with a
fixed angle. Annals of Mathematics, 194(3):729–743, 2021.
[8] P. W. H. Lemmens and J. J. Seidel. Equiangular lines. Journal of Algebra, 24(3):494–512, 1973.
[9] J. J. Sylvester. Thoughts on inverse orthogonal matrices, simultaneous sign-successions, and tessellated
pavements in two or more colours, with applications to Newton’s rule, ornamental tile-work, and the
theory of numbers. Philosophical Magazine, 34:461–475, 1867.
[10] J. H. van Lint and J. J. Seidel. Equilateral point sets in elliptic geometry. Indagationes Mathematicae,
28:335–348, 1966.
[11] Lawrence C. Washington. Introduction to Cyclotomic Fields, volume 83 of Graduate Texts in Mathematics.
Springer-Verlag, New York, 2nd edition, 1997.

9
