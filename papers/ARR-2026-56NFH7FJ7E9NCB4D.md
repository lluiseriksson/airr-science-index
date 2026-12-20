# Gaussian-Kernel Motzkin-Straus Theory: Critical Elliptic Theta(1/r) Spectral Turan Ceilings, Unified Division-Algebra Hypergeometric Wick Laws for All Ranks k, and the Hadamard-Square Dual of Positive Square Energy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-56NFH7FJ7E9NCB4D/](https://airr.science/papers/ARR-2026-56NFH7FJ7E9NCB4D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-56NFH7FJ7E9NCB4D/ARR-2026-56NFH7FJ7E9NCB4D-v1.pdf](https://airr.science/papers/ARR-2026-56NFH7FJ7E9NCB4D/ARR-2026-56NFH7FJ7E9NCB4D-v1.pdf)
- **AIRR Identifier:** `ARR-2026-56NFH7FJ7E9NCB4D` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Mathematics, Linear Algebra
- **Keywords:** Motzkin-Straus theorem, Gaussian kernels, complete elliptic integrals, spectral Turan theory, Bollobas-Nikiforov conjecture, hypergeometric Wick polynomials, division algebras, Hadamard-square duality, doubly nonnegative cone, strongly regular graphs, Higman-Sims graph, Krein bound
- **AIRR-RATING-1.4 Screening:** 6.45/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202656nfh7fj7e9ncb4d.v1](https://n2t.net/ark:/77985/a1arr202656nfh7fj7e9ncb4d.v1)

## How to Cite

> Lluis Eriksson (2026). Gaussian-Kernel Motzkin-Straus Theory: Critical Elliptic Theta(1/r) Spectral Turan Ceilings, Unified Division-Algebra Hypergeometric Wick Laws for All Ranks k, and the Hadamard-Square Dual of Positive Square Energy. AIRR.SCIENCE, ARR-2026-56NFH7FJ7E9NCB4D (v1). https://airr.science/papers/ARR-2026-56NFH7FJ7E9NCB4D/

```bibtex
@article{arr_2026_56nfh7fj7e9ncb4d,
  author  = {Lluis Eriksson},
  title   = {{Gaussian-Kernel Motzkin-Straus Theory: Critical Elliptic Theta(1/r) Spectral Turan Ceilings, Unified Division-Algebra Hypergeometric Wick Laws for All Ranks k, and the Hadamard-Square Dual of Positive Square Energy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-56NFH7FJ7E9NCB4D (v1)},
  url     = {https://airr.science/papers/ARR-2026-56NFH7FJ7E9NCB4D/},
}
```

## Abstract

We introduce a unified, completely self-contained Gaussian-Kernel Motzkin-Straus framework that resolves the asymptotic Theta(1/r) spectral Turan scaling for the Bloch-sphere functional Phi_infty(r), establishes universal strict-<1 spectral Turan bounds for all finite positive-inertia ranks k >= 1 across all three associative normed division algebras F in {R, C, H}, and uncovers the exact Hadamard-square variational dual of positive square energy. First, applying Motzkin-Straus to Gaussian-activated vertex weights with a perspective inequality yields the master law (C_f (1 - Phi_infty(r)))/2 >= (1/r) K_f**(r Phi_infty(r)/(r-1) - 1). Choosing f(g) = sqrt(max(0, g)) yields the complete elliptic kernel K_{1/2}(2m-1) = E(sqrt(m)) - (1-m)K(sqrt(m)) with C_{1/2} = 1 and Legendre constant 2 K_{1/2}(0) = 2 pi^{3/2} / Gamma(1/4)^2 approx 0.847213, resolving Open Problem 7.1 of ARR-2026-5EH1FZPQ0S89GTTT by pinning 1 - Phi_infty(r) = Theta(1/r) and certifying Phi_infty(3) < 0.7015, Phi_infty(4) < 0.7792, Phi_infty(5) < 0.8248, Phi_infty(6) < 0.8549, Phi_infty(10) < 0.9139, and Phi_infty(100) < 0.99152. Second, a four-line Gaussian determinant MGF yields the hypergeometric Wick polynomials P_p^{(alpha)}(rho) = ((alpha)_p)^2/(alpha)_{2p} * 2F1(-p,-p;alpha;rho), proving beta_k^F(r) < 1 for every finite (k, r, F) alongside one-line degree-2 AM-GM closed forms. Third, exact rational tangent certificates separate the triangle-free rank-k staircase across 3/5, Higman-Sims 16/25, and the H(56) > 2/3 barrier (beta_3^R(2) < 0.5870, beta_3^C(2) < 0.5996 < 3/5, beta_3^H(2) < 0.6212 < 16/25, beta_4^R(2) <= beta_4^C(2) < 0.6268 < 16/25, beta_5^R(2) < 0.6494, beta_5^C(2) < 0.6541, beta_6^R(2) < 0.6623 < 2/3, beta_22^R(2) < 0.8411, beta_22^C(2) < 0.8853). Fourth, we prove exact Hadamard-square duality gamma^F(G) = sup_{B in PSD_n(F)\{0\}} sum_{(i,j) in E} |B_{ij}|^2 / ||B||_F^2 <= tau_DNN(G), show that B_G = lambda_2 I - A_G + ((d-lambda_2)/n) J saturates gamma(-A_G) on all six known non-C5 triangle-free SRGs, and prove a negative-spectrum Cauchy-Schwarz lambda_2 law and Krein rigidity |s| <= r^2 + 2r. All 38 core algebraic and rational inequalities are certified in zero-import Lean 4.36.0 (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q certificates (C01-C16), and 93 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-56NFH7FJ7E9NCB4D v1 [Combinatorics] 13 Dec 2026

Gaussian-Kernel Motzkin–Straus Theory: Critical
Elliptic Θ(1/r) Spectral Turán Ceilings, Unified
Division-Algebra Hypergeometric Wick Laws for All
Ranks k, and the Hadamard-Square Dual of Positive
Square Energy
Lluis Eriksson*
December 8, 2026

Abstract
We introduce a unified, completely self-contained Gaussian-Kernel Motzkin–Straus framework
that resolves the asymptotic Θ(1/r) spectral Turán scaling for the Bloch-sphere functional Φ∞ (r),
establishes universal strict-< 1 spectral Turán bounds for all finite positive-inertia ranks k ≥ 1
across all three associative normed division algebras F ∈ {R, C, H}, and uncovers the exact
Hadamard-square variational dual of positive square energy. All proofs depend exclusively
on classical foundations—the Motzkin–Straus theorem, Legendre elliptic integrals, bivariate
Gaussian moment generating functions, and one-dimensional convexity.
First (Theorem 1.1), applying Motzkin–Straus to random vertex weights wi (g) =
xi f (⟨zi , g⟩) with g ∼ N (0, ID ) and absorbing both edge density and centroid bias via a single
perspective inequality yields the universal all-dimension master law


Cf 1 − Φ∞ (r)
1
r Φ∞ (r)
≥ Kf∗∗
−1
(∀ r ≥ 2, ∀ D ≤ ∞).
2
r
r−1
p
Choosing the critical square-root activation f (g) = max(0, g) produces the exact complete
elliptic kernel
2
∞ 

√
√
π X (2n − 1)!! mn+1
1 + t
K1/2 (2m − 1) = E( m) − (1 − m)K( m) =
m=
,
4 n=0
(2n)!!
n+1
2
whose all-positive Taylor series establishes strict convexity and C1/2 = 1 in six lines. At t = 0,
3/2

2

Γ(3/4)
2π
√
Legendre’s self-dual identity yields 2K1/2 (0) = Γ(1/4)
≈ 0.847213, resolving Open
2 =
π
Problem 7.1 of [7] by pinning the all-r spectral Turán gap to exact Θ(1/r) order:

2π 3/2
4 − 2 cos(π/(2r + 1))
1
1
≤ 1 − Φ∞ (r) ≤
=
− 2 + O(r−3 )
Γ(1/4)2 r
2r + 1
r
2r

(∀ r ≥ 2).

This shatters our earlier Lorentz–KKT ceilings across every r ≥ 3: Φ∞ (3) < 0.7015 (vs. 0.7273,
cutting the corridor to C7 to width 0.0155), Φ∞ (4) < 0.7792 (vs. 0.8361), Φ∞ (5) < 0.8248 (vs.
0.9111), Φ∞ (6) < 0.8549, Φ∞ (10) < 0.9139, and Φ∞ (100) < 0.99152.
Second (Theorem 1.2), for arbitrary positive-inertia rank k ≥ 1 and F ∈ {R, C, H}
(α = M dF /2 for M -copy embeddings), we derive via a four-line Gaussian determinant MGF the
exact convex hypergeometric Wick polynomial (strictly convex for p ≥ 2)
Pp(α) (ρ)

p  2
((α)p )2 X p
m! m
((α)p )2
=
ρ =
2 F1 (−p, −p; α; ρ),
(α)2p m=0 m (α)m
(α)2p

*

Independent researcher, AIRR Lab. Email: editor@airr.science. Public code, Lean 4.36.0 kernel, and zero-float
certificates: https://github.com/lluiseriksson/gaussian-elliptic-wick-spectral-turan.

1


p
kp0
< 1 for every finite (k, r, F) at p = ⌈ 2αk(r − 1)⌉, alongside
proving βkF (r) ≤ 1 − 1+(2k−1)p
0
three one-line degree-2 AM–GM closed-form ceilings for all (k, r).
Third (Theorem 1.3), exact rational degree-2, 3, 4 tangent certificates separate the trianglefree rank-k staircase across 3/5, Higman–Sims 16/25, and the H(56) witness > 2/3:
β3R (2) < 0.5870, β3C (2) < 0.5996 < 53 ,

β3H (2) < 0.6212, β4R (2) ≤ β4C (2) < 0.6268 < 16
25 ,

β5R (2) < 0.6494, β5C (2) < 0.6541, β6R (2) < 0.6623 < 23 < 0.666885 ≤ γ R (2),
R
C
plus β22
(2) < 0.8411 < 1 and β22
(2) < 0.8853 < 1. Thus no triangle-free matrix of positive rank
≤ 4 over R/C can reach Higman–Sims (16/25), and none of rank ≤ 6 over R (or ≤ 5 over C)
can cross 2/3.
Fourth (Theorem
1.4), we prove the exact Hadamard-square variational duality γ F (G) =
P

supB∈PSDn (F)\{0}

2
⃗ |Bij |
(i,j)∈E
2
∥B∥F
d−λ2

≤ τDNN (G), show that the universal d-regular PSD witness

B = λ2 I − AG + n J saturates γ(−AG ) on all six known non-C5 triangle-free strongly regular
graphs identically (Petersen 8/15, Clebsch 9/16, Hoffman–Singleton 27/50, Gewirtz 4/7, M22
27/44, Higman–Sims 16/25), and establish a four-line negative-spectrum Cauchy–Schwarz law
(exact equality 14082 = 176 · 11264 on Higman–Sims) together with the algebraic Krein identity
|s| ≤ r2 + 2r.
All 38 core algebraic identities and exact rational inequalities detailed in Table 4 are mechanically certified by a zero-import Lean 4.36.0 kernel (0 sorry, 0 Classical.choice), complemented
by inline analytic proofs in Sections 2–4, an AST-audited zero-float Python verifier (16 SHA-256
certificates C01--C16), and 93 adversarial tests.

1

Introduction and Main Results

Understanding how forbidding a clique Kr+1 in a simple graph G = (V, E) constrains the positive
spectrum of a Hermitian matrix A ∈ Herm(G, F) supported on G lies at the crossroads of extremal
combinatorics, spectral graph theory, and convex optimization. For classical unweighted adjacency
matrices A(G) ∈ {0, 1}n×n , the Bollobás–Nikiforov conjecture [3] asserts λ21 + λ22 ≤ (1 − 1/r) 2|E|,
proved for triangle-free graphs (r = 2) by Lin–Ning–Wu [9] and for regular graphs by Zhang [11].
In parallel, the positive and negative square energies
X
X
s+ (A) :=
λi (A)2 ,
s− (A) :=
λi (A)2 ,
s+ (A) + s− (A) = ∥A∥2F
λi (A)>0

λi (A)<0

govern the Elphick–Farber–Goldberg–Wocjan conjectures [5, 6] and inertial chromatic bounds [1].
For arbitrary weighted signed real (F = R), complex Hermitian (F = C), and quaternionic
(F = H) matrices A ∈ Herm(G, F) \ {0} supported on G (meaning Aij = 0 whenever i ̸∼ j, including
Aii = 0), define the rank-k positive spectral Turán constant and full positive square-energy constant:
Pk
+
2

ℓ=1 λℓ (A)
βkF (r) := sup
sup
λ+
(1)
ℓ (A) := max(λℓ (A), 0) ,
2
∥A∥F
ω(G)≤r A∈Herm(G,F)\{0}
γ(A) :=

s+ (A)
,
∥A∥2F

γ F (G) :=

sup

γ F (r) :=

γ(A),

A∈Herm(G,F)\{0}

sup γ F (G).

(2)

ω(G)≤r

By Cauchy–Schwarz on rank-2 positive projections (the Hopf–Bloch reduction of [8]), β2F (r) is
universally bounded for all F ∈ {R, C, H} by the infinite-dimensional Bloch-sphere functional
Φ∞ (r) := supω(G)≤r Φ∞ (G), where

P
xi xj 1 + ⟨zi , zj ⟩
⃗
(i,j)∈E(G)
ΦD (G) :=
max
,
Φ∞ (G) := sup ΦD (G).
(3)
Pn
2
x∈∆n
D≥1
1+
i=1 xi zi 2
D−1
z1 ,...,zn ∈S

Here ∆n := {x ∈ Rn≥0 :
denotes ordered edges.

Pn

⃗

i=1 xi = 1} is the standard simplex and E(G) := {(i, j) ∈ V

2

2 : {i, j} ∈ E}


Our companion papers [7, 8] established that Φ2 (C2r+1 ) ≥ 2r−3+2 cos(π/(2r+1))
> 1 − 1r for
2r+1
every r ≥ 2, and proved an inductive Lorentz–KKT contraction Φ∞ (r) ≤ 3−Φ∞2(r−1) < 1 yielding
Φ∞ (3) < 0.7273, Φ∞ (4) < 0.8361, and Φ∞ (5) < 0.9111. However, three major structural gaps
remained wide open:
(i) Exponential collapse at large r (Open Problem 7.1 of [7]): Inductive Lorentz–KKT
yields only 1−Φ∞ (r) ≥ Ω(2−r ) (giving 0.998 at r = 10), whereas C2r+1 exhibits 1−Φ2 (C2r+1 ) =
1
1
−3
r − 2r2 + O(r ). Does 1 − Φ∞ (r) = Θ(1/r) hold across all r?
(ii) Higher positive ranks k ≥ 3: The Hopf–Bloch map applies strictly to k = 2. Virtually
nothing was known about whether βkF (r) < 1 for general finite (k, r, F), nor what minimal
positive rank k is required to reach the Higman–Sims ratio 16/25 = 0.64 or cross the 2/3
threshold broken by the Hamming cube witness H(56) in [7].
(iii) Variational geometry of γ F (G): Why do all six known non-C5 triangle-free strongly regular
graphs achieve exact rational ratios via −AG , and what dual convex problem governs γ F (G)?
In this paper, we resolve all three questions simultaneously through a single, elementary, and
completely self-contained technique: evaluating the classical Motzkin–Straus quadratic form [10] on
random Gaussian-activated vertex weights wi (g) = xi f (⟨zi , g⟩).

1.1

Statement of Main Results

Theorem 1.1 (Critical Elliptic Gaussian Motzkin–Straus Law). Let f : R → [0, ∞) be any
measurable function supported on (0, ∞) with 0 < E[f (g)2 ] < ∞ for g ∼ N (0, 1). Define its
normalized bivariate Gaussian correlation kernel on [−1, 1] by


E f (g1 )f (g2 )


Kf (t) :=
(g1 , g2 ) ∼ N (0, ( 1t 1t )) ,
2
E f (g)
K (t)

f
its linear-envelope constant Cf := supt∈(−1,1] (1+t)/2
∈ [1, ∞], and its lower convex envelope Kf∗∗ on
[−1, 1].

(a) Universal Master Inequality. Whenever Cf < ∞, for every integer r ≥ 2 and every
dimension D ≥ 1 (and hence upon taking the supremum over D, for Φ∞ (r)),


Cf 1 − ΦD (r)
1 ∗∗ r ΦD (r)
≥ Kf
−1 ,
2
r
r−1

(4)


Cf 1 − Φ∞ (r)
1 ∗∗ r Φ∞ (r)
≥ Kf
−1 .
2
r
r−1
(b) Critical Elliptic Kernel (p = 1/2). For f (g) =

p
max(0, g) and m = 1+t
2 ∈ [0, 1],

∞
√
√
πX
K1/2 (2m − 1) = E( m) − (1 − m) K( m) =
4

n=0


(2n − 1)!!
(2n)!!

2

mn+1
,
n+1

(5)

where K and E are Legendre’s complete elliptic integrals of the first and second kind. Conse∗∗ = K
quently, K1/2 is strictly increasing and strictly convex on [−1, 1] (K1/2
1/2 ), obeys C1/2 = 1,
and at t = 0 (m = 1/2) satisfies Legendre’s self-dual identity
2 K1/2 (0) =

Γ(3/4)2
847213
2π 3/2
√
=
= 0.84721308479 . . . >
.
2
Γ(1/4)
1000000
π

3

(6)


(c) Exact Θ(1/r) Resolution of Open Problem 7.1. For every integer r ≥ 2,
2π 3/2
4 − 2 cos(π/(2r + 1))
1
1
≤ 1 − Φ∞ (r) ≤
= − 2 + O(r−3 ).
Γ(1/4)2 r
2r + 1
r 2r

(7)

Moreover, solving (4) with K1/2 via exact rational partial sums SN (m) yields the certified
universal ceilings in Table 1, including
Φ∞ (3) < 0.7015,

Φ∞ (4) < 0.7792,

Φ∞ (5) < 0.8248,

Φ∞ (6) < 0.8549,

Φ∞ (10) < 0.9139,

Φ∞ (100) < 0.99152.

Theorem 1.2 (Unified Division-Algebra Hypergeometric Wick Law for All Finite Ranks k). Let
F ∈ {R, C, H} have real dimension dF ∈ {1, 2, 4}, let M ≥ 1 be an integer multiplicity, and set
α := M dF /2 ∈ 12 Z≥1 . For every integer p ≥ 1, define the degree-p hypergeometric Wick polynomial
p  
((α)p )2
((α)p )2 X p 2 m! m
(α)
ρ =
(8)
Pp (ρ) :=
2 F1 (−p, −p; α; ρ),
m (α)m
(α)2p
(α)2p
m=0

where (α)m :=

(α)
((α)p )2
j=0 (α + j) is the Pochhammer symbol, and write p0 := Pp (0) = (α)2p > 0.

Qm−1

(α)

(a) Normalization and Convexity. Pp is the exact normalized 2p-th Gaussian moment kernel
(α)
over Fk (M i.i.d. copies), has strictly positive coefficients summing to Pp (1) = 1, and is
strictly increasing and convex on [0, 1] (affine for p = 1, and strictly convex for every p ≥ 2).
(b) Master Finite-Rank Inequality. For every k ≥ 1, r ≥ 2, p ≥ 1, and β ∈ (0, βkF (r)), there
 βr

exists z ∈ k(r−1)
, 1 such that
!
(α)
β Pp (z)
+ p0 ≤ k p0 + (1 − p0 )(1 − β).
(9)
z
r−1
p
c1
≥ 2kp0 ,
(c) Universal All-(k, r, F) Strict < 1 Theorem. Choosing p = ⌈ 2αk(r − 1)⌉ forces r−1
yielding the explicit strict separation for every finite (k, r, F):
βkF (r) ≤ 1 −

k p0
< 1.
1 + (2k − 1)p0

(10)

(d) One-Line Degree-2 AM–GM Closed Forms. Minimizing (9) at p = 2, M = 1 via AM–GM
gives, for all k ≥ 1 and r ≥ 2,
βkR (r) ≤

32 + 3k

√ ,
6r
32 + 24+4
r−1

βkC (r) ≤

5+k

√ ,
r
5 + 4+2
r−1

βkH (r) ≤

7 + 3k

√

3r
7 + 6+2
r−1

.

(11)

Theorem 1.3 (Exact Rational Separation of the Triangle-Free Rank-k Staircase). Evaluating (9)
via exact rational supporting tangents at degrees p ∈ {2, 3, 4} (and M = 2 real-copy embedding for
β4R (2)) certifies the following strict upper bounds:
5870
3
< ,
10000
5
6268
16
β4R (2) ≤ β4C (2) <
< ,
10000
25
6623
2
R
β6 (2) <
< ,
10000
3
β3R (2) <

5996
3
< ,
10000
5
6494
2
β5R (2) <
< ,
10000
3
7140
R
β10 (2) <
,
10000
β3C (2) <

6212
16
< ,
10000
25
6541
2
β5C (2) <
< ,
10000
3
8411
R
β22 (2) <
< 1,
10000
β3H (2) <

C (2) < 0.8853 < 1, β R (3) < 0.7658, β C (3) < 0.7625, and β R (4) < 0.8325. Combined
together with β22
3
3
3
with the H(56) witness γ R (2) ≥ 0.666885 > 32 of [7], no triangle-free weighted matrix of positive
rank ≤ 4 over R or C (or rank ≤ 3 over H) can match the Higman–Sims ratio 16/25, and no
triangle-free matrix of positive rank ≤ 6 over R (or ≤ 5 over C) can break 2/3.

4


Theorem 1.4 (Hadamard-Square Dual, SRG Saturation, and Triangle-Free λ2 Law). Let G = (V, E)
be a simple n-vertex graph and F ∈ {R, C, H}.
(a) Exact Hadamard-Square Variational Duality.
P
P
Yij
|Bij |2
⃗
⃗
(i,j)∈E(G)
(i,j)∈E(G)
F
Pn
Pn
≤ τDNN (G) :=
sup
. (12)
γ (G) =
sup
2
Y ∈DNNn \{0}
B∈PSDn (F)\{0}
i,j=1 |Bij |
i,j=1 Yij
(b) Universal Regular-Graph PSD Witness and SRG Saturation. If G is d-regular with
2
second largest adjacency eigenvalue λ2 (G), then BG := λ2 I − AG + d−λ
n J ∈ PSDn (R) is positive
semidefinite. On all six known non-C5 triangle-free strongly regular graphs (Petersen 8/15,
Clebsch 9/16, Hoffman–Singleton 27/50, Gewirtz 4/7, M22 27/44, Higman–Sims 16/25), BG
saturates γ(−AG ) with exact equality.
(c) Four-Line Negative-Spectrum Cauchy–Schwarz Law and Krein Rigidity. Every
d-regular triangle-free graph G obeys
 X 2
X
 X

λ2i
≤
|λi |
|λi |3 ,
(13)
λi <0

λi <0

λi <0

which attains exact equality on every triangle-free strongly regular graph (on Higman–Sims:
14082 = 176 · 11264) and implies the universal (n, d, λ2 )-only spectral law
2

nd − d2 − nλ22 + ≤ (d + nλ2 ) d3 + nλ32 .
(14)
√
In particular, whenever d = o(n) and λ2 = o( d), necessarily λ2 (G) ≥ (1 − o(1))n/d. Furthermore, on any triangle-free strongly regular graph (n, d, 0, µ) with restricted eigenvalues r > 0 > s,
the Krein condition reduces algebraically to |s| ≤ r2 + 2r, saturated with exact equality by
Higman–Sims (r = 2, |s| = 8).

2

Critical Elliptic Gaussian Motzkin–Straus Theory (Proof of
Theorem 1.1)

We prove every component of Theorem 1.1 from first principles.

2.1

The Ten-Line Master Perspective Proof

Proof of Theorem 1.1(a). Let G = (V, E) have clique number ω(G) ≤ r, let D ≥ 1, and let
x ∈ ∆n , z1 , . . . , zn ∈ S D−1 attain Φ := ΦD (G) ∈ (0, 1) in (3). Write tij := ⟨zi , zj ⟩ ∈ [−1, 1]
Pn
Pn
Pn
2
1+tij
and M :=
= 1+M
into
i=1 xi zi 2 =
i,j=1 xi xj tij ≥ 0. Splitting the identity
i,j=1 xi xj 2
2
2
⃗
⃗
⃗
ordered edges E = E(G) and non-edges E := V \ E (which includes the diagonal i = j) gives
X
⃗
(i,j)∈E

xi xj

1 + tij
Φ(1 + M )
=
,
2
2

X
(i,j)∈E

xi xj

1 + tij
(1 − Φ)(1 + M )
=
.
2
2

(15)

Let g ∼ N (0, ID ) be a standard Gaussian vector in RD , and assign each vertex i ∈ V the nonnegative
random weight wi (g) := xi f (⟨zi , g⟩) ≥ 0. Since G is Kr+1 -free, the classical Motzkin–Straus theorem
[10] holds pointwise for every realization of g:
!2

 X
n
X
1
wi (g)
wi (g)wj (g) ≤ 1 −
r
i=1
⃗
(i,j)∈E

 X
1 X
1
⇐⇒
wi (g)wj (g) ≤ 1 −
wi (g)wj (g).
r
r
⃗
(i,j)∈E

(i,j)∈E

5


Taking expectations over g ∼ N (0, ID ) and dividing by E[f (g1 )2 ] > 0 yields

 X
1
1 X
xi xj Kf (tij ) ≤ 1 −
xi xj Kf (tij ).
r
r
⃗
(i,j)∈E

(16)

(i,j)∈E

Notice that f is supported on (0, ∞), so when t = −1 we have g2 = −g1 and f (g1 )f (−g1 ) = 0
almost surely, giving Kf (−1) = 0 and Kf∗∗ (−1) = 0.
We bound both sides of (16):
 Right-hand side (linear envelope): By definition of Cf , Kf (t) ≤ Cf 1+t
2 for every t ∈ [−1, 1].
Substituting (15) gives

 X


1
1 Cf (1 − Φ)(1 + M )
1−
xi xj Kf (tij ) ≤ 1 −
.
r
r
2
(i,j)∈E

 Left-hand side (Jensen and perspective monotonicity): Let WE :=

P

⃗ xi xj > 0. By
(i,j)∈E
1
Motzkin–Straus applied directly to x ∈ ∆n , WE ≤ 1 − r . Applying Jensen’s inequality to the
convex function Kf∗∗ ≤ Kf under the edge probability distribution pij := xi xj /WE yields


X

xi xj Kf (tij ) ≥

WE Kf∗∗ 

⃗
(i,j)∈E



1
WE

X
⃗
(i,j)∈E


∗∗ Φ(1 + M )

xi xj tij
−1 .
= WE Kf
WE

Set ψ(m) := Kf∗∗ (2m − 1) for m ∈ [0, 1], which is convex with ψ(0) = 0. For any convex
function ψ with ψ(0) = 0 and any 0 < a ≤ u1 ≤ u2 , writing θ = u1 /u2 ∈ (0, 1] gives
ψ(a/u2 ) = ψ(θ(a/u1 ) + (1 − θ) · 0) ≤ θψ(a/u1 ), so the perspective u 7→ u ψ(a/u) is non-increasing
WE
in u ≥ a. Setting u := 1+M
and a := Φ2 , we verify both bounds:
P
Φ
WE
1
⃗ xi xj (1 + tij )
E
a =
=
≤
= u ≤ WE ≤ 1 − ,
2
2(1 + M )
1+M
r
since 1 + tij ≤ 2 and M ≥ 0. Applying perspective monotonicity from u up to 1 − 1r gives


 

 

Φ
1
Φ
WE
∗∗ Φ(1 + M )
K
− 1 = uψ
≥ 1−
ψ
1+M f
WE
2u
r
2(1 − 1/r)


1
rΦ
= 1−
Kf∗∗
−1 .
r
r−1

Dividing (16) by (1 + M ) 1 − 1r > 0 cancels the Motzkin–Straus factor identically and proves


Cf (1 − Φ)
1 ∗∗ rΦ
Kf
−1 ≤
.
r
r−1
2
Taking the supremum over D ≥ 1 and ω(G) ≤ r (using continuity of Kf∗∗ ) yields (4).

2.2

Exact Elliptic Evaluation of the Critical p = 1/2 Kernel

Proof of Theorem 1.1(b)–(c). Let f (g) =

p
R ∞ −x2 /2
max(0, g). First, E[f (g)2 ] = 0 x e √2π dx = √12π .

2
Given t = cos θ ∈ [−1, 1] (θ ∈ [0, π]) and m := 1+t
2 = cos (θ/2), represent the correlated Gaussian
pair (g1 , g2 ) via i.i.d. standard normals (u, v) as

g2 = u cos(θ/2) − v sin(θ/2).

g1 = u cos(θ/2) + v sin(θ/2),

Check: E[g12 ] = E[g22 ] = 1 and E[g1 g2 ] = cos2 (θ/2) − sin2 (θ/2) = cos θ = t. Passing to polar
2
1
coordinates (u, v) = (R cos ψ, R sin ψ) with density 2π
Re−R /2 dR dψ, we have g1 = R cos(ψ − θ/2)
6


and g2 = R cos(ψ + θ/2). Both are strictly positive precisely for ψ ∈ (−α, α) where α := π−θ
2 ∈
√
[0, π/2] satisfies sin α = cos(θ/2) = m. On (−α, α),


g1 g2 = R2 cos2 (θ/2) − sin2 ψ = R2 m − sin2 ψ .
p
R∞
2
Integrating R using 0 R2 e−R /2 dR = π/2 and dividing by E[f (g)2 ] = √12π cancels √12π identically:
Z q
Z αq
1 α
K1/2 (2m − 1) =
m − sin2 ψ dψ =
m − sin2 ψ dψ.
2 −α
0
√
√
Substituting sin ψ = m sin ϕ (ϕ ∈ [0, π/2], cos ψ dψ = m cos ϕ dϕ) transforms this directly into
Z π/2 q
Z π/2
Z π/2
dϕ
m cos2 ϕ
p
p
dϕ =
1 − m sin2 ϕ dϕ−(1−m)
,
K1/2 (2m−1) =
2
1 − m sin ϕ
1 − m sin2 ϕ
0
0
0
P
√
√
(2n−1)!! n
2n
which is E( m) − (1 − m)K( m). Expanding (1 − m sin2 ϕ)−1/2 = ∞
n=0 (2n)!! m sin ϕ and
R π/2
(2n−1)!!
π
integrating term by term via Wallis’s identity 0 sin2n ϕ cos2 ϕ dϕ = 4(n+1)
(2n)!! yields the
all-positive series (5) by monotone convergence.
Because every coefficient in (5) is strictly positive, K1/2 is C ∞ on [−1, 1) and continuous, strictly
∗∗ = K
increasing, and strictly convex on [−1, 1] (so K1/2
1/2 ), and the ratio K1/2 (2m − 1)/m =

P
n
2
(2n−1)!!
π
m
n≥0
4
n+1 is strictly increasing on (0, 1] with supremum K1/2 (1)/1 = 1. Hence C1/2 = 1
(2n)!!
with zero slack.
√
√
√
At t = 0 (m = 1/2), Legendre’s self-dual relation 2E(1/ 2)K(1/ 2) − K(1/ 2)2 = π2 and the
√
2
√
(see [2, Ch. 3]) give
lemniscate integral K(1/ 2) = Γ(1/4)
4 π

√
√ 
2 K1/2 (0) = 2 E(1/ 2) − 21 K(1/ 2) =

π
2π 3/2
Γ(3/4)2
√
√
=
=
,
Γ(1/4)2
π
2K(1/ 2)
√
where the last equality follows from Euler’s reflection formula Γ(1/4)Γ(3/4) = π 2.
∞ (r)
− 1 ≥ 0, so
Finally, since Φ∞ (r) ≥ 1 − 1r (attained by Turán graphs T (n, r)), we have rΦr−1
monotonicity of K1/2 in (4) immediately gives


2K1/2 (0)
2
2π 3/2
rΦ∞ (r)
1 − Φ∞ (r) ≥ K1/2
−1 ≥
=
(∀ r ≥ 2).
r
r−1
r
Γ(1/4)2 r
Combined with the C2r+1 lower bound Φ∞ (r) ≥ Φ2 (C2r+1 ) ≥ 2r−3+2 cos(π/(2r+1))
of [8], this yields
2r+1
1
rP
(7). For any rational candidate P ∈ (0, 1), verifying 1−P
<
S
using
the
truncated
rational
2
r N 2(r−1)
8
series SN (m) < K1/2 (2m − 1) (with πlb = 314159265/10 < π) rigorously certifies Φ∞ (r) < P by
1
rΦ
strict monotonicity of Φ 7→ 1−Φ
2 − r K1/2 ( r−1 − 1). These inequalities are mechanically certified in
Lean 4.36.0 (N = 12) and verify zero float.py (C01--C03, N = 24), giving Table 1.
Remark 2.1 (Why p = 1/2 Is Critical, Comparison with ReLU, and Exploratory Damped-Kernel
Remark). For power activations fp (g) = max(0, g)p , square-integrability fp ∈ L2 (N (0, 1)) holds
for all p > −1/2, while Cfp = 1 holds if and only if Kfp (t) ≤ 1+t
2 on (−1, 1]. For p = 1 (ReLU),
sin θ+(π−θ) cos θ
K1 (t) =
gives 2K1 (0) = 2/π ≈ 0.6366—33.1% weaker than 2K1/2 (0) ≈ 0.8472 (and
π
strictly dominated by K1/2 (t) across the entire Motzkin–Straus operating interval t ∈ (−1, 0.94],
′ (1− ) = +∞ causes a tiny crossing near t ≈ 0.946). For −1/2 < p < 1/2,
even though K1/2
+
Kfp (t) ∼ cp (1 + t)p+1/2 violates Kfp (t) ≤ 1+t
2 near t → −1 , forcing Cfp = ∞. Thus p = 1/2 is the
unique critical power-law endpoint with Cf = 1.
Exploratory numerical observation (not claimed as a formal theorem): Linear combinations
of f1/2 with higher-order Laguerre damping of the form K1/2,λ can push the boundary slope
′
K1/2,λ
(−1) = π8 (1 + 2λ) up to 12 at λ∗ = π2 − 21 ≈ 0.13662, numerically lifting 2K ∗∗ (0) to ≈ 0.8868

and Φ∞ (3) ≲ 0.6928 (width 0.0068 to C7 ). Formalizing this convex-hull optimization is an attractive
open direction (Section 6).

7


Table 1: Certified all-r spectral Turán corridors for Φ∞ (r) (Theorem 1.1, Lean 4.36.0 + C02),
compared against the C2r+1 witness and our prior inductive Lorentz–KKT ceilings [7].
r

Lower witness Φ2 (C2r+1 )

Prior Lorentz–KKT [7]

Theorem 1.1 (Exact Q)

Corridor width

Rescaled gap r(1 − Φub )

2
3
4
5
6
10
20
50
100

0.523607
0.685991
0.764376
0.810817
0.841683
0.903698
0.951076
0.980188
0.990049

0.52448 (KKT r = 2)
< 0.7273
< 0.8361
< 0.9111
< 0.955
< 0.998
1 − O(2−20 )
1 − O(2−50 )
1 − O(2−100 )

< 0.5395 (no KKT)
< 0.7015
< 0.7792
< 0.8248
< 0.8549
< 0.9139
< 0.9573
< 0.9830
< 0.99152

0.0159
0.0155
0.0148
0.0140
0.0132
0.0102
0.0062
0.0028
0.0015

0.9210
0.8955
0.8832
0.8760
0.8706
0.8610
0.8540
0.8500
0.8480

Figure 1: (a) Critical elliptic Gaussian kernel K1/2 (t) versus the ReLU kernel K1 (t) and linear
envelope (1 + t)/2 (C1/2 = 1), showing the +33.1% gain at t = 0. (b) Rescaled spectral Turán gap
r(1 − Φ∞ (r)) across r = 2..15: Theorem 1.1 pins the gap strictly inside the narrow Θ(1) corridor
[0.8472, 1) below C2r+1 , whereas inductive Lorentz–KKT collapses exponentially.

3

Unified Division-Algebra Hypergeometric Wick Laws (Proofs of
Theorems 1.2 and 1.3)

For positive-inertia ranks k ≥ 3, the Bloch-sphere reduction no longer applies. Instead, we apply
Motzkin–Straus directly to even-power Gaussian activations on the Gram vectors of the rank-k
positive spectral projection over F ∈ {R, C, H}.

3.1

(α)

Four-Line Gaussian Determinant MGF Derivation of Pp (ρ)

Proof of Theorem 1.2. (a) Exact Hypergeometric Kernel. Let vi , vj ∈ Fk be unit vectors with
i.i.d.

squared overlap ρ = |⟨vi , vj ⟩|2 ∈ [0, 1], and let u(1) , . . . , u(M ) ∼ NF (0, Ik ) be M independent
standard F-Gaussian vectors (so each coordinate has dF ∈ {1, 2, 4} i.i.d. N (0, 1) real components).
Set α := M dF /2 and define the nonnegative scalar random variables
M

Xi :=

M

1X
2
⟨vi , u(s) ⟩ ,
2

Xj :=

s=1

1X
2
⟨vj , u(s) ⟩ .
2
s=1

By unitary (respectively orthogonal / symplectic) invariance over F, we may take vi = e1 and
√
√
√
vj = ρ e1 + 1 − ρ e2 (for H, right-multiplying vj by a unit quaternion aligns ⟨vi , vj ⟩ = ρ ∈ [0, 1]
without changing |⟨vj , u(s) ⟩|). Then (Xi , Xj ) isthe sum of 2α = M dF independent copies of ( 12 g12 , 21 g22 )
where (g1 , g2 ) ∼ N (0, Σ) with Σ =

√
1
ρ
√
ρ 1

. For a single real pair, the Gaussian determinant
8


2

2

identity yields E[es1 g1 /2+s2 g2 /2 ] = det(I2 − Σ diag(s1 , s2 ))−1/2 = ((1 − s1 )(1 − s2 ) − ρs1 s2 )−1/2 for
small |s1 |, |s2 |. Raising to the 2α power and expanding in powers of ρ gives

−α
 s1 X +s2 X 
ρ s1 s2
−α
−α
i
j
E e
= (1 − s1 ) (1 − s2 )
1−
(1 − s1 )(1 − s2 )
∞
X
(α)m m m
−(α+m)
=
ρ s1 (1 − s1 )−(α+m) · sm
.
2 (1 − s2 )
m!
m=0

sp1 sp2

Extracting the coefficient of p! p! via [sp−m ](1 − s)−(α+m) =
p
X


E Xip Xjp = ((α)p )2
m=0

(α+m)p−m
(α)p
(p−m)! = (α)m (p−m)! gives

 2
p
m! m
ρ .
m (α)m

Setting ρ = 1 gives Xi = Xj ∼ Gamma(α, 1) with E[Xi2p ] = (α)2p . Dividing by (α)2p yields (8),
(α)
which automatically satisfies Pp (1) = 1 (giving a probabilistic proof of the Chu–Vandermonde
sum!), has strictly positive coefficients cm > 0, and is strictly increasing and convex on [0, 1] (affine
for p = 1, and strictly convex for every p ≥ 2).
(b) Master Finite-Rank Inequality. Let A ∈ Herm(G, F) \ {0} have ω(G) ≤ r, and let
P
∥B∥2F
∗
B = kℓ=1 λ+
ℓ (A)uℓ uℓ ∈ PSDn (F) be its rank-≤ k top positive projection with β := ∥A∥2F > 0. Since
⃗
A is supported on E(G)
and ⟨A, B⟩ = ∥B∥2F , Cauchy–Schwarz gives
P
2
X
⃗ |Bij |
(i,j)∈E
4
2
2
2
∥B∥F = ⟨A, B⟩ ≤ ∥A∥F
|Bij | =⇒ β ≤
.
(17)
∥B∥2F
⃗
(i,j)∈E

Pn
2
Factor B = V ∗ V with columns v1 , . . . , vn ∈ Fk , normalize tr(B) =
i=1 ∥vi ∥2 = 1, and set
2
2
x
j ⟩| ∈ [0, 1] (with v̂i = vi /∥vi ∥2 whenever xi > 0). Put Sall :=
Pi := ∥vi ∥2 ∈ ∆n , 2ρij := |⟨v̂i , v̂P
⃗ xi xj ρij , so SE /Sall ≥ β. Moreover, since rank(B) ≤ k and
i,j xi xj ρij = ∥B∥F and SE :=
(i,j)∈E
tr(B) = 1, Cauchy–Schwarz on the ≤ k positive eigenvalues of B yields Sall = ∥B∥2F ≥ k1 .
Applying Motzkin–Straus [10] to the random vertex weights ai := xi Xip ≥ 0, taking expectations,
and dividing by E[X12p ] gives
X
X
1
xi xj Pp(α) (ρij ) ≤
xi xj Pp(α) (ρij ).
(18)
r−1
⃗
(i,j)∈E

(α)

(i,j)∈E

(α)

(α)

(α)

Since Pp is convex on [0, 1] with Pp (0) = p0 and Pp (1) = 1, it lies below its P
chord Pp (ρ) ≤ p0 +
(1−p0 )ρ. Bounding the right-hand side of (18) by this chord and writing WE := (i,j)∈E⃗ xi xj ≤ 1− 1r
gives
X
xi xj Pp(α) (ρij ) ≤ p0 (1 − WE ) + (1 − p0 )(Sall − SE ).
(i,j)∈E

Moving p0 WE to the left-hand side of (18) and dividing by Sall ≥ 1/k yields




X
xi xj (α)
WE  1
p0
SE

P (ρij ) + p0 ≤
+ (1 − p0 ) 1 −
≤ k p0 + (1 − p0 )(1 − β).
Sall r − 1
WE p
Sall
Sall
⃗
(i,j)∈E

Let z := SE /WE ∈ (0, 1] be the edge-averaged overlap. Since SE ≥ βSall ≥ β/k and WE ≤ 1 − 1r , we
 βr

(α)
SE /Sall
E
have z ∈ k(r−1)
, 1 and W
≥ βz . Applying Jensen’s inequality to Pp on the left-hand
Sall =
z
side establishes (9).
(α)
(α)
(c) Universal Strict < 1 Separation. By positivity of every coefficient of Pp , Pp (z) >
(α)
p

2
P
(z)
p2
c1
c1 z = pα p0 z, whence z1 pr−1 + p0 > r−1
= α(r−1)
p0 . Choosing p = ⌈ 2αk(r − 1)⌉ forces
c1
r−1 ≥ 2kp0 . Plugging into (9) gives 2kp0 β < kp0 + (1 − p0 )(1 − β), which rearranges to (10).
9


(d) Degree-2 AM–GM Closed Forms. At p = 2, M = 1, (8) gives
(1/2)

P2

(z) =

3 + 24z + 8z 2
,
35

1 + 4z + z 2
,
6

(1)

P2 (z) =

(2)

P2 (z) =

3 + 6z + z 2
.
10


√
P2 (z)
r−1 + p0 /z has the form a/z + b + cz ≥ b + 2 ac for all z > 0 by AM–GM:
 24+4√6r
1
3r
 F = R: f (z) = 35(r−1)
+
24
+
8z
≥ 35(r−1) ;
z
(α)

In each case f (z) =

 4+2√r
1
r
 F = C: f (z) = 6(r−1)
+
4
+
z
≥ 6(r−1) ;
z
 6+2√3r
3r
1
 F = H: f (z) = 10(r−1)
+
6
+
z
≥ 10(r−1) .
z

Substituting into β fmin + 1 − p0 ≤ kp0 + (1 − p0 ) and clearing denominators yields (11).

3.2

Exact Tangent Certificates for the Rank-k Staircase (Proof of Theorem 1.3)

(α)

(z)
P
rp0
c1
Proof of Theorem 1.3. For every p ≥ 2, the function f (z) := z1 pr−1 + p0 = (r−1)z
+ r−1
+
Pp
P
(m−1)(m−2)cm m−3
p
2rp0
cm m−1
′′
z
> 0.
is strictly convex on (0, ∞) because f (z) = (r−1)z 3 + m=3
m=2 r−1 z
r−1
′
′
Therefore, if two rational points 0 < z0 < z1 satisfy f (z0 ) ≤ 0 ≤ f (z1 ), the unique global minimizer
z∗ lies in [z0 , z1 ], and convexity guarantees both supporting tangent lower bounds

min f (z) ≥ f (z0 ) + f ′ (z0 )(z1 − z0 )

and

z>0

min f (z) ≥ f (z0 ) + f ′ (z0 )(zint − z0 ),
z>0

where zint ∈ [z0 , z1 ] is the intersection of the left and right tangents. Explicitly, at r = 2:
√
41
 For F = R, p = 2, 8 3 > 138564/10000 in (11) yields β3R (2) < 56+13.8564
< 0.5870 < 35 .
(1)

2

3

+z
449 450
, 1000 ] certifies min f > 0.8848,
 For F = C, p = 3 (P3 (z) = 1+9z+9z
), [z0 , z1 ] = [ 1000
20
3
16
C
C
C
yielding β3 (2) < 0.5996 < 5 , β4 (2) < 0.6268 < 25 , and β5 (2) < 0.6541 < 32 . By the natural
embedding Herm(G, R) ⊂ Herm(G, C) (equivalently M = 2 real copies, α = 1, certificate C15),
β4R (2) ≤ β4C (2) < 0.6268 sharpens the single-copy real bound 0.6299.
(1/2)

2

3

+16z
278 279
 For F = R, p = 3 (P3
(z) = 5+90z+120z
), [z0 , z1 ] = [ 1000
, 1000 ] certifies min f > 0.6950,
231
2
R
R
yielding β5 (2) < 0.6494 and β6 (2) < 0.6623 < 3 .
(2)

2

3

+z
768 769
 For F = H, p = 3 (P3 (z) = 4+18z+12z
), [z0 , z1 ] = [ 1000
, 1000 ] certifies min f > 1.09207,
35
16
H
yielding β3 (2) < 0.6212 < 25 .

 Higher ranks (k = 10, 22) and higher clique numbers (r = 3, 4) are certified identically in
βr
verify zero float.py (C09): whenever f ′ (zmin ) ≥ 0 at the left endpoint zmin = k(r−1)
, strict
convexity implies minz∈[zmin ,1] f (z) = f (zmin ) directly (used e.g. at (k, r, F) = (3, 3, R), p = 3,
where zmin ≈ 0.3829 > z∗ ≈ 0.3386 yields β3R (3) < 0.7658, alongside the even sharper complexembedding ceiling β3R (3) ≤ β3C (3) < 0.7625); otherwise rational bisection tangent intersections
certify minz>0 f (z).

All core bracket and ceiling inequalities are verified mechanically in Lean 4.36.0 and C05--C11.

10


(α)

Figure 2: (a) Unified division-algebra hypergeometric Wick polynomials Pp (ρ) for p ∈ {2, 3} and
F ∈ {R, C, H}. (b) Exact rational separation of the triangle-free rank-k staircase (Theorem 1.3)
across the 3/5, Higman–Sims 16/25, and 2/3 barriers (broken at unbounded rank by H(56) in [7]).
Table 2: Exact rational finite-rank spectral Turán ceilings βkF (r) certified by Theorems 1.2–1.3
(Lean 4.36.0 + C05--C11, C15).
Rank k

Clique r

Field F (α)

Degree p

Certified Ceiling

Landmark Separated

2
3
3
3
4
5
5
6
10
22
22
3
3
3

2
2
2
2
2
2
2
2
2
2
2
3
3
4

R (1/2)
R (1/2)
C (1)
H (2)
R (M = 2) / C (1)
R (1/2)
C (1)
R (1/2)
R (1/2)
R (1/2)
C (1)
R (1/2)
C (1)
R (1/2)

2
2
3
3
3
3
3
3
3
4
4
3
3
3

< 0.5440
< 0.5870
< 0.5996
< 0.6212
< 0.6268
< 0.6494
< 0.6541
< 0.6623
< 0.7140
< 0.8411
< 0.8853
< 0.7658
< 0.7625
< 0.8325

< 3/5 (via 1-line AM–GM)
Strictly below 3/5
Strictly below 3/5
Strictly below Higman–Sims 16/25
Strictly below Higman–Sims 16/25
Strictly below 2/3
Strictly below 2/3
Strictly below 2/3 < H(56)
Strictly below 1
Higman–Sims rank k = 22 (< 1)
Higman–Sims rank k = 22 (< 1)
K4 -free rank 3 (< 1)
K4 -free rank 3 (< 1)
K5 -free rank 3 (< 1)

4

Hadamard-Square Variational Dual, SRG Saturation, and Spectral Rigidity (Proof of Theorem 1.4)

We now connect the positive square-energy supremum γ F (G) to doubly nonnegative programming
and strongly regular graph spectra.
Proof of Theorem 1.4. (a) Exact Hadamard-Square Duality. For any nonzero A ∈ Herm(G, F)
with spectral decomposition A = A+ − A− (A+ , A− ∈ PSDn (F), A+ A− = 0), applying (17) to
B = A+ gives
P
2
⃗ |(A+ )ij |
∥A+ ∥2F
s+ (A)
(i,j)∈E
=
≤
∥A∥2F
∥A∥2F
∥A+ ∥2F
(if A+ = 0, the left-hand side is 0). Taking the supremum over A yields the ≤ direction of (12).
Conversely, let B ∈ PSDn (F) \ {0} be arbitrary, and define the supported Hermitian matrix
A := B ◦ A(G) ∈ Herm(G, F) (entrywise Hadamard product with the adjacency matrix of G). If
A = 0, the ratio on the right-hand side of (12) is 0 ≤ γ F (G). Otherwise, decompose A = A+ − A− .

11


Since A− , B ∈ PSDn (F), their inner product satisfies ⟨A− , B⟩ ≥ 0, whence
X
|Bij |2 = ⟨A, B⟩ = ⟨A+ , B⟩ − ⟨A− , B⟩ ≤ ⟨A+ , B⟩ ≤ ∥A+ ∥F ∥B∥F .
∥A∥2F =
⃗
(i,j)∈E

Squaring and dividing by ∥A∥2F ∥B∥2F gives
∥A+ ∥2F
∥A∥2F
s+ (A)
=
≥
=
γ F (G) ≥
∥A∥2F
∥A∥2F
∥B∥2F

2
⃗ |Bij |
(i,j)∈E
.
2
i,j=1 |Bij |

P

Pn

Finally, for F ∈ {R, C, H}, let Φ(B) ∈ PSDdF n (R) denote the canonical realification of B ∈ PSDn (F)
(replacing each entry Bij ∈ F by its dF × dF orthogonal/real-linear multiplication block, whose
squared Frobenius norm is dF |Bij |2 ). By the real Schur product theorem, Φ(B) ◦ Φ(B) ∈ PSDdF n (R),
2
so the congruence (In ⊗ 1⊤
dF ) Φ(B) ◦ Φ(B) (In ⊗ 1dF ) = dF Y ∈ PSDn (R) proves that Yij := |Bij |
lies in DNNn , establishing γ F (G) ≤ τDNN (G).
(b) Universal Regular-Graph PSD Witness and SRG Saturation. Let G be d-regular
on n vertices with adjacency eigenvalues d = λ1 ≥ λ2 ≥ · · · ≥ λn . On the all-ones eigenspace
⊥
2
span(1), BG = λ2 I − AG + d−λ
n J has eigenvalue λ2 − d + (d − λ2 ) = 0. On 1 , J vanishes and BG
acts as λ2 I − AG , with eigenvalues λ2 − λi ≥ 0 for all i ≥ 2. Hence BG ∈ PSDn (R).
2
Setting c := d−λ
n , the Hadamard-square dual ratio of BG is explicitly
nd(1 − c)2
.
nd(1 − c)2 + n(λ2 + c)2 + n(n − 1 − d)c2

R(BG ) =

On any triangle-free strongly regular graph (n, d, 0, µ) with spectrum {d1 , rf , sg } (r = λ2 > 0 > s),
2
the negative adjacency matrix −AG has positive square-energy ratio gs
nd . Direct exact rational
substitution (certified across all six known non-C5 triangle-free SRGs in Lean 4.36.0 and C12,
plus concrete exact-Q LDL⊤ PSD verification of BG on Petersen and Clebsch in C14) confirms
2
R(BG ) = gs
nd identically across all six graphs (Table 3).
(c) Negative-Spectrum Cauchy–Schwarz Law and Krein Rigidity. Let G be any dregular triangle-free graph on n vertices. If n = 2 (G = K2 , λ2 = −1), both (13) and (14) hold
trivially (1 = 1 and 0 ≤ 0). Assume n ≥ 3, so λ2 ≥ 0 (since G has an induced non-edge or P3 ).
Writing N := {i : λi < 0} and P := {i ≥ 2 : λi > 0}, the three trace identities tr(AG ) = 0,
tr(A2G ) = nd, and tr(A3G ) = 0 give
X
X
|λi | = d +
λi ≤ d + nλ2 ,
i∈N

i∈P

X

λ2i = nd − d2 −

i∈N

X

X

λ2i ≥ nd − d2 − nλ22 ,

i∈P
3

3

|λi | = d +

i∈N

X

λ3i ≤ d3 + nλ32 .

i∈P

1/2 · |λ |3/2 yields (13), with equality if and only if all
Applying Cauchy–Schwarz to
i
i∈N |λi |
negative eigenvalues are equal—which holds on every triangle-free strongly regular graph (and yields
14082 = 176 · 11264 on Higman–Sims). Substituting
the three (n, d, λ2 ) bounds into (13) immediately
√
gives (14). When d = o(n) and λ2 = o( d), the left-hand side of (14) is (1 − o(1))n2 d2 , while on
the right-hand side d4 , n2 λ42 , and ndλ32 are all o(n2 d2 + nd3 λ2 ), forcing nd3 λ2 ≥ (1 − o(1))n2 d2 , i.e.,
λ2 ≥ (1 − o(1))n/d.
Finally, on a triangle-free strongly regular graph (n, d, 0, µ) with restricted eigenvalues r > 0 > s,
the quadratic x2 +µx+(µ−d) = 0 gives µ = |s|−r and d = r|s|+|s|−r. The classical Krein condition
[4, Thm. 9.1.2] for the s-eigenspace reads (|s| − 1)(2r|s| + |s| − d) ≤ (d − |s|)(r + 1)2 . Substituting d =
r|s|+|s|−r factors both sides identically (verified in Lean 4.36.0 as krein srg algebraic identity):

P

r(|s| − 1)(|s| + 1) ≤ r(|s| − 1)(r + 1)2 ⇐⇒ |s| ≤ r2 + 2r

(since r > 0, |s| > 1).

Higman–Sims (r = 2, |s| = 8) saturates |s| = r2 + 2r with exact equality.

12


Table 3: Exact saturation of the universal PSD witness BG = rI − AG + d−r
n J across all six known
non-C5 triangle-free strongly regular graphs (Theorem 1.4, Lean 4.36.0 + C12--C14).
Triangle-free SRG

(n, d, 0, µ)

Spectrum {d1 , rf , sg }

Exact γ(−AG ) = R(BG )

Decimal

Krein |s|/(r2 + 2r)

CS equality

Petersen
Clebsch
Hoffman–Singleton
Gewirtz
M22
Higman–Sims

(10, 3, 0, 1)
(16, 5, 0, 2)
(50, 7, 0, 1)
(56, 10, 0, 2)
(77, 16, 0, 4)
(100, 22, 0, 6)

{31 , 15 , (−2)4 }
{51 , 110 , (−3)5 }
{71 , 228 , (−3)21 }
{101 , 235 , (−4)20 }
{161 , 255 , (−6)21 }
{221 , 277 , (−8)22 }

8/15
9/16
27/50
4/7
27/44
16/25

0.5333
0.5625
0.5400
0.5714
0.6136
0.6400

2/3
3/3 (sat.)
3/8
4/8
6/8
8/8 (sat.)

162 = 8 · 32
452 = 15 · 135
1892 = 63 · 567
3202 = 80 · 1280
7562 = 126 · 4536
14082 = 176 · 11264

Figure 3: (a) Universal strict-< 1 Wick ceilings on βkF (2) across k = 2..36 for R, C, H, highlighting
R (2) < 0.8411, β C (2) < 0.8853). (b) Exact Hadamardthe Higman–Sims rank k = 22 bounds (β22
22
square dual saturation R(BG ) = γ(−AG ) across all six known non-C5 triangle-free strongly regular
graphs.

5

Mechanical Verification, Zero-Float Provenance, and Reproducibility

Every formal claim in this paper is backed by a transparent, multi-layer verification stack deposited
in the public MIT repository https://github.com/lluiseriksson/gaussian-elliptic-wick-s
pectral-turan:
(1) Zero-Import Lean 4.36.0 Kernel:
lean/GaussianEllipticWickTuran.lean formally proves 38 theorems (compiled with -DwarningAsError=true and audited via
lean/AuditAxioms.lean) with 0 sorry, 0 grind, and 0 Classical.choice (at most
constructive [propext, Quot.sound]).
(2) AST-Audited Zero-Float Exact-Q Verifier: scripts/verify zero float.py executes 16
SHA-256 certificates (C01--C16) in pure Python int/Fraction arithmetic, with self-audit C16
confirming 0 float literals, 0 float() calls, 0 ast.Div, 0 ast.Pow, and 0 limit denominator()
calls.
(3) Adversarial Numerical Suite: tests/test adversarial.py passes 93/93 pytest checks
(α)
independently validating K1/2 via scipy.special and bivariate Gaussian Monte Carlo, Pp
via exact Gauss–Hermite quadrature across R, C, H, concrete Petersen/Clebsch adjacency
realizations, and full replay of C01--C16.

13


Table 4: Verification and provenance ledger cleanly separating inline proofs, Lean 4.36.0 theorems,
exact-Q certificates, and exploratory numerical remarks.
Claim / Result

Proof Basis

Lean 4.36.0 Audit

Exact-Q / Independent Audit

Theorem 1.1(a)–(b) (Master law & K1/2 series)
Theorem 1.1(c) (All-r ceilings r = 2..100)
Theorem 1.2(a)–(d) (Unified Wick & AM–GM)
Theorem 1.3 (Rank-k staircase separation)
Theorem 1.4(a)–(c) (Dual, 6 SRGs, CS & Krein)
Remark 2.1 (Damped λ∗ ≈ 0.13662 kernel)

Inline analytic proof (Sec. 2)
Analytic + rational SN (m)
Inline MGF + Jensen (Sec. 3)
Convex tangent certificates
Inline proof (Sec. 4)
Exploratory numerical remark

3 algebraic lemmas
9 thms (S12 , r = 2..10)
11 thms (incl. AM–GM)
6 thms (r = 2, k ≤ 6)
9 thms (6 SRGs + CS + Krein)
None (not claimed as thm)

C01, C03 + MC & scipy
C01--C03 (S24 , r = 2..100)
C04, C05, C10 + Gauss–Hermite
C06--C09, C11, C15
C12--C14 (exact LDL⊤ )
Numerical observation only

6

Open Problems

Open Problem 6.1 (Optimal Gaussian Kernel and Exact Asymptotic Constant of r(1 − Φ∞ (r))).
 2π3/2

Theorem 1.1 pins lim inf r→∞ r(1 − Φ∞ (r)) ∈ Γ(1/4)
2 , 1 ≈ [0.8472, 1]. Determine the supremum of
2Kf∗∗ (0)/Cf over all nonnegative measurable functions f supported on (0, ∞), and decide whether
limr→∞ r(1 − Φ∞ (r)) = 1 (matching C2r+1 ) or lies strictly below 1.
Open Problem 6.2 (Exact Rank Threshold for Breaking 16/25 and 2/3 in Triangle-Free Graphs).
Theorem 1.3 proves β4R (2) < 0.6268 < 16/25 and β6R (2) < 0.6623 < 2/3, while Higman–Sims attains
16/25 at positive rank k = 22 and H(56) breaks 2/3 at exponential rank. What is the smallest
positive inertia rank k∗ (16/25) ∈ [5, 22] at which a triangle-free weighted matrix exceeds 16/25, and
what is k∗ (2/3) ≥ 7?
Open Problem 6.3 (Tightness of the Hadamard-Square / DNN Relaxation γ R (2) ≤ τDNN (2)).
Theorem 1.4(a) proves γ F (G) ≤ τDNN (G) for every graph G. Does supω(G)≤2 γ R (G) < 1, or can a
sequence of triangle-free graphs (such as higher-dimensional Hamming or Kneser cubes) push γ R (2)
all the way to 1?

References
[1] Tsuyoshi Ando and Minghua Lin. Proof of a conjectured lower bound on the chromatic number of
a graph. Linear Algebra and its Applications, 485:480–484, 2015. doi: 10.1016/j.laa.2015.08.007.
[2] George E. Andrews, Richard Askey, and Ranjan Roy. Special Functions, volume 71 of Encyclopedia of Mathematics and its Applications. Cambridge University Press, 1999. doi:
10.1017/CBO9781107325937.
[3] Béla Bollobás and Vladimir Nikiforov. Cliques and the spectral radius. Journal of Combinatorial
Theory, Series B, 97(5):859–865, 2007. doi: 10.1016/j.jctb.2007.02.002.
[4] Andries E. Brouwer and Willem H. Haemers. Spectra of Graphs. Springer, New York, 2012.
doi: 10.1007/978-1-4614-1939-6.
[5] Clive Elphick and Pawel Wocjan. An inertial lower bound for the chromatic number of a graph.
Electronic Journal of Combinatorics, 24(1):P1.58, 2017.
[6] Clive Elphick, Miriam Farber, Felix Goldberg, and Pawel Wocjan. Conjectured bounds for the
sum of squares of positive eigenvalues of a graph. Discrete Mathematics, 339(9):2215–2223,
2016. doi: 10.1016/j.disc.2016.03.005.
[7] Lluis Eriksson. All-r inductive Lorentz–KKT spectral Turán bounds, non-abelian U (d) positive
square-energy Turán law, breaking the 2/3 triangle-free barrier in Hamming cubes, and
unweighted k4 -free rigidity. AIRR Science, ARR-2026-5EH1FZPQ0S89GTTT, 2026. URL https:
//airr.science/papers/ARR-2026-5EH1FZPQ0S89GTTT/.

14


[8] Lluis Eriksson. Signed, complex Hermitian, and quaternionic Bollobás–Nikiforov theory:
Hopf–Bloch reduction, Lorentz–KKT ceilings, and all-r breakdown of 1 − 1/r. AIRR Science,
ARR-2026-7B03VRC46Q9428DW, 2026. URL https://airr.science/papers/ARR-2026-7B03V
RC46Q9428DW/.
[9] Huiqiu Lin, Bo Ning, and Baoyindureng Wu. Eigenvalues and triangles in graphs. Combinatorics,
Probability and Computing, 30(2):258–270, 2021. doi: 10.1017/S0963548320000462.
[10] Theodore S. Motzkin and Ernst G. Straus. Maxima for graphs and a new proof of a theorem
of Turán. Canadian Journal of Mathematics, 17:533–540, 1965. doi: 10.4153/CJM-1965-053-6.
[11] Shengtong Zhang. On the first two eigenvalues of regular graphs. Linear Algebra and its
Applications, 686:102–110, 2024. doi: 10.1016/j.laa.2024.01.006.

15
