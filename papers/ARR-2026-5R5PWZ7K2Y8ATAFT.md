# Exact Extremal Polynomial and Approximation Geometry: Chebyshev-Lobatto Markov Deficits, All-Order L^2 Nikolskii-Markov Laws, Tridiagonal-Inverse L^2 Markov Gram Matrices, Non-Asymptotic Schmidt-Markov Spectral Sandwiches, and Ultraspherical Turan Geometry

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5R5PWZ7K2Y8ATAFT/](https://airr.science/papers/ARR-2026-5R5PWZ7K2Y8ATAFT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5R5PWZ7K2Y8ATAFT/ARR-2026-5R5PWZ7K2Y8ATAFT-v1.pdf](https://airr.science/papers/ARR-2026-5R5PWZ7K2Y8ATAFT/ARR-2026-5R5PWZ7K2Y8ATAFT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5R5PWZ7K2Y8ATAFT` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Approximation Theory, Classical Analysis
- **Keywords:** Markov brothers inequality, Duffin-Schaeffer inequality, Chebyshev-Lobatto nodes, Nikolskii-Markov inequality, Schmidt L2 Markov constant, Green matrix tridiagonal inverse, Legendre polynomials, Chebyshev polynomials, Gegenbauer polynomials, Turan determinant, approximation theory, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.03/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265r5pwz7k2y8ataft.v1](https://n2t.net/ark:/77985/a1arr20265r5pwz7k2y8ataft.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Extremal Polynomial and Approximation Geometry: Chebyshev-Lobatto Markov Deficits, All-Order L^2 Nikolskii-Markov Laws, Tridiagonal-Inverse L^2 Markov Gram Matrices, Non-Asymptotic Schmidt-Markov Spectral Sandwiches, and Ultraspherical Turan Geometry. AIRR.SCIENCE, ARR-2026-5R5PWZ7K2Y8ATAFT (v1). https://airr.science/papers/ARR-2026-5R5PWZ7K2Y8ATAFT/

```bibtex
@article{arr_2026_5r5pwz7k2y8ataft,
  author  = {Lluis Eriksson},
  title   = {{Exact Extremal Polynomial and Approximation Geometry: Chebyshev-Lobatto Markov Deficits, All-Order L^2 Nikolskii-Markov Laws, Tridiagonal-Inverse L^2 Markov Gram Matrices, Non-Asymptotic Schmidt-Markov Spectral Sandwiches, and Ultraspherical Turan Geometry}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5R5PWZ7K2Y8ATAFT (v1)},
  url     = {https://airr.science/papers/ARR-2026-5R5PWZ7K2Y8ATAFT/},
}
```

## Abstract

We establish five exact, non-asymptotic theorems in classical approximation theory and extremal polynomial geometry unifying Chebyshev-Lobatto Markov-Duffin-Schaeffer deficits, all-order L^2([-1,1]) Nikolskii-Markov constants, tridiagonal-inverse L^2 Markov Gram matrices, non-asymptotic spectral sandwiches for the Schmidt and Chebyshev L^2 Markov constants, and ultraspherical Turan determinant geometry. First (Theorem 2.1), for every degree-n real polynomial P in P_n (n >= 1) sampled at the n+1 Chebyshev-Lobatto extrema x_j = cos(j*pi/n) with M = max_j |P(x_j)|, we use Rolle's theorem on the Lagrange basis to obtain (-1)^j * l_j^{(k)}(x) > 0 for all 0 <= k <= n and x >= 1 (x > 1 when k = 0), yielding the exact nonnegative deficit identity M*T_n^{(k)}(x) -/+ P^{(k)}(x) = sum_{j=0}^n |l_j^{(k)}(x)|*(M -/+ (-1)^j P(x_j)) >= 0, certifying Chebyshev exterior growth, the boundary/exterior regime (|x| >= 1) of V. A. Markov's derivative bound and Duffin-Schaeffer's discrete-extrema refinement, exact equality rigidity (P = +/- M*T_n), and the k = 1 quantitative stability floor n^2*M -/+ P'(1) >= (1/2)*sum_{j=0}^n (M -/+ (-1)^j P(x_j)) alongside sum_{j=1}^{n-1} (1 - cos(j*pi/n))^{-1} = (n^2 - 1)/3. Second (Theorem 3.1), we give a one-line telescoping proof of the exact all-order L^2([-1,1]) Nikolskii-Markov law N_{n,r} = sup ||P^{(r)}||_{L^infty}^2 / ||P||_{L^2}^2 = [(n+r+1)! / (2^r * r! * (n-r)!)]^2 / (2*(2r+1)) (0 <= r <= n) via (n+r+1)^2 - (n-r)^2 = (2r+1)(2n+1), together with its nonnegative interior reproducing-kernel deficit on [-1, 1]. Third (Theorem 4.1), we prove that both the Legendre L^2([-1,1]) Markov Gram matrix H^{(n)} and the Chebyshev L^2_w Markov Gram matrix G^{(n)} decompose into parity Green matrices with explicit closed-form tridiagonal inverses, exact traces Tr(H^{(n)}) = n(n+1)^2(n+2)/4 and Tr(G^{(n)}) = n^2(n+1)^2/2, exact determinants det(H^{(n)}) = (2n+1)*((2n-1)!!)^2 and det(G^{(n)}) = 2^{2n-1}*(n!)^2, and exact telescoping inverse trace Tr((H^{(n)})^{-1}) = 2/3 - 2n/(4n^2 - 1) (n >= 2; 1/3 at n = 1). Fourth (Theorem 5.1), we derive parity-invariant closed-form Rayleigh lower bounds and Frobenius upper bounds bracketing Schmidt's L^2([-1,1]) Markov constant M_2^2(n)/n^4 -> 1/pi^2 inside [1/10, sqrt(6)/24] (within 1.31%, relative half-width 1.02%, exact at n in {1, 2}) and the Chebyshev L^2_w constant M_w^2(n)/n^4 inside [2/9, sqrt(5)/10] (+/- 0.31%), proving strict parity-block dominance for all n >= 2 and the unconditional weight-amplification law liminf M_w^2(n)/M_2^2(n) >= 8*sqrt(6)/9 > 2. Fifth (Theorem 6.1), we establish the universal n-independent ultraspherical Turan boundary slope lim_{x -> +/-1} Delta_n^{(lambda)}(x)/(1 - x^2) = 1/(2*lambda + 1) and exact weighted integral (lambda > 0), the closed-form normalized-U_n law Delta_n^{(1)}(x) = (1 - tilde_U_n(x)^2)/(n*(n+2)) in [0, 1/(n*(n+2))], and the n-independent shifted-index Chebyshev identities T_n^2 - T_{n-m}T_{n+m} = (1 - x^2)*U_{m-1}^2 and U_n^2 - U_{n-m}U_{n+m} = U_{m-1}^2. All 26 algebraic, explicit 3x3 Green-matrix inverse, Chebyshev Pell-addition, and 16 direct structural list/N-inductive certificates (18 including the two Chebyshev Pell-addition inductions) are machine-checked in standalone zero-Mathlib Lean 4.36.0 (0 sorry, core axioms only) paired with an AST-audited zero-float SymPy verification suite.

## Full Text

AIRR.SCIENCE · ARR-2026-5R5PWZ7K2Y8ATAFT v1 [Approximation Theory] 7 Dec 2026

Exact Extremal Polynomial and Approximation Geometry:
Chebyshev–Lobatto Markov Deficits, All-Order L2 Nikolskii–Markov Laws,
Tridiagonal-Inverse L2 Markov Gram Matrices, Non-Asymptotic Schmidt–Markov
Spectral Sandwiches, and Ultraspherical Turán Geometry
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
We establish five exact, non-asymptotic theorems in classical approximation theory and
extremal polynomial geometry unifying Chebyshev–Lobatto Markov–Duffin–Schaeffer deficits,
all-order L2 ([−1, 1]) Nikolskii–Markov constants, tridiagonal-inverse L2 Markov Gram matrices,
non-asymptotic spectral sandwiches for the Schmidt and Chebyshev L2 Markov constants,
and ultraspherical Turán determinant geometry. First (Theorem 2.1), for every degree-n real
polynomial P ∈ Pn (n ≥ 1) sampled at the n + 1 Chebyshev–Lobatto extrema xj = cos(jπ/n)
(k)
with M := maxj |P (xj )|, we use Rolle’s theorem on the Lagrange basis to obtain (−1)j ℓj (x) > 0
for all 0 ≤ k ≤ n and x ≥ 1 (x > 1 when k = 0), yielding the exact nonnegative deficit
Pn
(k)
(k)
j
identity M Tn (x) ∓ P (k) (x) =
j=0 |ℓj (x)|(M ∓ (−1) P (xj )) ≥ 0, certifying Chebyshev
exterior growth, the boundary/exterior regime (|x| ≥ 1) of V. A. Markov’s derivative bound and
Duffin–Schaeffer’s discrete-extrema refinement, exact equality rigidity (P = ±M Tn ), and the
Pn
Pn−1
k = 1 quantitative stability floor n2 M ∓ P ′ (1) ≥ 12 j=0 (M ∓ (−1)j P (xj )) alongside j=1 (1 −
2

−1
cos jπ
= n 3−1 . Second (Theorem 3.1), we give a one-line telescoping proof of the exact
n )
all-order L2 ([−1, 1]) Nikolskii–Markov law Nn,r := supP ∈Pn \{0} ∥P (r) ∥2L∞ ([−1,1]) /∥P ∥2L2 ([−1,1]) =
 (n+r+1)! 2
1
(0 ≤ r ≤ n) via (n + r + 1)2 − (n − r)2 = (2r + 1)(2n + 1), together with
2(2r+1) 2r r!(n−r)!
its nonnegative interior reproducing-kernel deficit on [−1, 1]. Third (Theorem 4.1), we prove
that both the Legendre L2 ([−1, 1]) Markov Gram matrix H (n) and the Chebyshev L2w Markov
Gram matrix G(n) decompose into parity Green matrices with explicit closed-form tridiagonal
2
2
2
inverses, exact traces Tr(H (n) ) = n(n+1)4 (n+2) and Tr(G(n) ) = n (n+1)
, exact determinants
2
det(H (n) ) = (2n + 1)((2n − 1)!!)2 and det(G(n) ) = 22n−1 (n!)2 , and exact telescoping inverse
1
trace Tr((H (n) )−1 ) = 23 − 4n2n
2 −1 (n ≥ 2; 3 at n = 1). Fourth (Theorem 5.1), we derive parityinvariant closed-form Rayleigh lower bounds and Frobenius√ upper bounds bracketing Schmidt’s
1
, 246 ] (within 1.31%, relative half-width
L2 ([−1, 1]) Markov constant M22 (n)/n4 → 1/π 2 inside [ 10
√
1.02%, exact at n ∈ {1, 2}) and the Chebyshev L2w constant Mw2 (n)/n4 inside [ 29 , 105 ] (±0.31%),
proving strict parity-block dominance
for all n ≥ 2 and the unconditional weight-amplification
√
law lim inf n→∞ Mw2 (n)/M22 (n) ≥ 8 9 6 > 2. Fifth (Theorem 6.1), we establish the universal
(λ)
1
n-independent ultraspherical Turán boundary slope limx→±1 ∆n (x)/(1 − x2 ) = 2λ+1
and exact
(1)

2

Ũn (x)
1
weighted integral (λ > 0), the closed-form normalized-Un law ∆n (x) = 1−
n(n+2) ∈ [0, n(n+2) ],
2
and the n-independent shifted-index Chebyshev identities Tn2 − Tn−m Tn+m = (1 − x2 )Um−1
and
2
2
Un − Un−m Un+m = Um−1 . All 26 algebraic, explicit 3 × 3 Green-matrix inverse, Chebyshev Pelladdition, and 16 direct structural list/N-inductive certificates (18 including the two Chebyshev
Pell-addition inductions) are machine-checked in standalone zero-Mathlib Lean 4.36.0 (0 sorry,
core axioms only) paired with an AST-audited zero-float SymPy verification suite.

1


1

Introduction and Preliminaries

Extremal inequalities for algebraic polynomials and orthogonal polynomial systems anchor classical
approximation theory and numerical analysis [19, 12, 2, 21]. Five classical landmarks shape the field:
A. A. Markov’s first-derivative inequality [10], V. A. Markov’s higher-derivative extension [11], and
Bernstein’s interior inequality [1], refined to discrete Chebyshev–Lobatto extrema by Duffin and
Schaeffer [6]; Lp -to-L∞ and L2 Markov–Nikolskii bounds initiated by Hille, Szegő, and Tamarkin [7],
Schmidt [14, 15], and Nikolskii [13]; weighted L2 Markov operator asymptotics analyzed via Volterra
operators and Bessel zeros by Dörfler [4, 5] and Böttcher and Dörfler [3]; and Turán’s determinantal
positivity for Legendre and ultraspherical polynomials established by Turán [22], Szegő [18], Szász [16,
17], and Karlin and Szegő [8].
Within this classical setting, we isolate five exact, closed-form, non-asymptotic questions:
1. Does the Chebyshev–Lobatto Lagrange basis admit a single nonnegative deficit identity
certifying Chebyshev exterior growth, the boundary/exterior regime (|x| ≥ 1) of V. A. Markov’s
k-th derivative bound and Duffin–Schaeffer’s discrete refinement, exact rigidity, and a sharp
quantitative k = 1 stability floor?
2. Does the all-order L2 ([−1, 1])-to-L∞ r-th-derivative Nikolskii–Markov constant collapse to a
single telescoping closed form across all 0 ≤ r ≤ n?
3. What exact structural factorizations, tridiagonal inverses, traces, determinants, and inverse
traces govern the Legendre L2 ([−1, 1]) and Chebyshev L2w Markov Gram matrices H (n) and
G(n) ?
4. Can elementary parity-invariant Rayleigh and Frobenius formulas bracket both Schmidt’s
L2 ([−1, 1]) Markov constant (M22 (n)/n4 → 1/π 2 ) and the Chebyshev L2w Markov constant
(Mw2 (n)/n4 ) within ∼ 1% for every n ≥ 1 without Bessel asymptotics?
5. What n-independent boundary slopes, sharp extremality laws, and shifted-index algebraic
factorizations govern ultraspherical and Chebyshev Turán determinants?
Notation. Let Pn denote the (n+1)-dimensional real vector space of algebraic polynomials of degree
at most n. Write Tk (cos θ) = cos(kθ) and Uk (cos θ) = sin((k+1)θ)
for the Chebyshev polynomials
sin θ
R1
2
of the first and second kinds, Pk for the Legendre polynomials (Pk (1) = 1, −1
Pk2 dx = 2k+1
),
P̂k :=

q

2k+1
2 Pk

(λ)

for their L2 ([−1, 1])-orthonormalized counterparts, and Ck

(λ > 0) for the

(λ)
(λ)
(λ)
ultraspherical (Gegenbauer) polynomials normalized as C̃k (x) := Ck (x)/Ck (1) [19]. Denote
R
1
f (x)2 dx and the Chebyshev weighted inner product ⟨f, g⟩w :=
the unweighted norm ∥f ∥2L2 := −1
R
2 1
2
2
√ dx
π −1 f (x)g(x) 1−x2 (so ∥T0 ∥w = 2 and ∥Tk ∥w = 1 for k ≥ 1). For m ≥ 1, write (2m − 1)!! :=
Q
m
j=1 (2j − 1) with (−1)!! := 1.

Scope Boundary and Verification Architecture. All theorems address finite-degree real
algebraic polynomials on [−1, 1] (or x ≥ 1 for exterior growth); transcendental entire functions
and infinite-dimensional Sobolev spaces are outside our scope. Verification follows three independent layers: Layer 1 (lean/ExtremalPolynomialGeometry.lean, 26/26 theorems audited 1:1 in
lean/AuditAxioms.lean) is a standalone zero-Mathlib Lean 4.36.0 library checking all exact Int/Natscaled algebraic, explicit all-9-entry 3 × 3 Green-matrix tridiagonal-inverse, Chebyshev Pell-andaddition shifted Turán, and 16 direct structural list/N-inductive certificates (18 including the two
Chebyshev Pell-addition inductions) with -DwarningAsError=true, zero sorry, and core axioms only;
Layer 2 (scripts/verify_extremal_polynomial_geometry.py, 6/6 pytest tests) satisfies a strict static
AST zero-float audit (ZERO_FLOAT_AST_CLEAN) and independently verifies exact Lagrange derivatives,
L2 reproducing-kernel integrals, direct Legendre/Chebyshev Markov Gram matrices and tridiagonal
inverses, Schmidt–Markov sandwiches, and Gegenbauer/Chebyshev Turán identities; Layer 3 provides
complete self-contained analytic proofs below (Table 1).
2


2

Chebyshev–Lobatto Markov–Duffin–Schaeffer Deficits and Quantitative Stability

Let n ≥ 1 and let xj := cos(jπ/n) (j = 0, 1, . . . , n) be the n + 1 Chebyshev–Lobatto extrema
of Tn , satisfying 1 = x0 > x1 > · · · > xn = −1 and Tn (xj ) = (−1)j . Let ℓj ∈ Pn be the
Lagrange fundamental polynomials (ℓj (xm ) = δjm ), so every P ∈ Pn admits the exact representation
P
(k)
P (x) = nj=0 P (xj ) ℓj (x). The Rolle-sign positivity of ℓj on [1, ∞) is a classical proof technique [2],
and the full interior (−1, 1) bound of Duffin–Schaeffer [6] and V. A. Markov [11] requires deeper
interlacing arguments beyond endpoint differentiation; our contribution in Theorem 2.1 packages
the boundary/exterior regime (|x| ≥ 1; x > 1 for k = 0) into a single explicit nonnegative deficit
identity, exact rigidity, and a sharp k = 1 quantitative boundary stability floor.
Theorem 2.1 (Chebyshev–Lobatto Markov–Duffin–Schaeffer Deficit and Boundary Stability). Let
n ≥ 1, P ∈ Pn , and M := max0≤j≤n |P (xj )| ≤ ∥P ∥L∞ ([−1,1]) .
(a) Universal Rolle-sign deficit identity and rigidity. For every k ∈ {0, 1, . . . , n} and every x ≥ 1
(k)
(x > 1 when k = 0), the Chebyshev–Lobatto Lagrange derivatives satisfy (−1)j ℓj (x) > 0 for
every j = 0, 1, . . . , n, yielding the exact nonnegative deficit identity
M Tn(k) (x) ∓ P (k) (x) =

n
X
(k)

ℓj (x) M ∓ (−1)j P (xj ) ≥ 0.

(1)


j=0
2

2

2

2

2

)···(n −(k−1) )
In particular, |P (k) (x)| ≤ M Tn (x) (at x = 1, Tn (1) = n (n −1(2k−1)!!
for k ≥ 1), with
(k)

(k)

(k)

equality |P (k) (x)| = M Tn (x) (x > 1 if k = 0; x ≥ 1 if 1 ≤ k ≤ n) if and only if P = ±M Tn .
(b) Exact k = 1 differentiation weights, trigonometric identity, and quantitative stability. At x = 1
and k = 1, the exact Chebyshev–Lobatto boundary differentiation weights wj := ℓ′j (1) are
w0 =

2n2 + 1
,
6

wj =

2(−1)j
1 − cos(jπ/n)

(1 ≤ j ≤ n − 1),

wn =

(−1)n
,
2

(2)

2

1
n −1
yielding the exact trigonometric sum n−1
and exact minimum weight
j=1 1−cos(jπ/n) =
3
1
min0≤j≤n |wj | = 2 (attained uniquely at j = n for n ≥ 2, and at j ∈ {0, 1} for n = 1).
Consequently, every P ∈ Pn obeys the quantitative boundary Markov stability floor

P

n2 M ∓ P ′ (1) ≥

n

1X
M ∓ (−1)j P (xj ) .
2 j=0

(3)

m
Proof. Part (a). For each j ∈ {0, . . . , n}, ℓj (x) = m̸=j xx−x
has degree n and n distinct real
j −xm
zeros {xm : m ̸= j} ⊂ [−1, 1]. Since exactly j nodes satisfy xm > xj (giving j negative denominator
factors xj − xm < 0) and n − j nodes satisfy xm < xj , the leading coefficient of ℓj has sign (−1)j .

Q

• For k = 0 and any x > 1, every numerator factor x − xm > 0, so (−1)j ℓj (x) > 0.
• For k ≥ 1, because all n zeros of ℓj are distinct and lie in [−1, 1] (with at most one zero at the
(k)
endpoint x0 = 1), Rolle’s theorem applied k times places all n − k zeros of ℓj strictly inside
(k)

(−1, 1). Because ℓj

has leading coefficient of sign (−1)j and no zeros in [1, ∞), it follows that

(k)
(−1)j ℓj (x) > 0 for every x ≥ 1 and every j = 0, . . . , n.

Differentiating Tn (x) =

j
j=0 (−1) ℓj (x) k times yields

Pn

Tn(k) (x) =

n
X

(k)

(−1)j ℓj (x) =

j=0

n
X
(k)

|ℓj (x)|.

j=0

3


(k)
j
j=0 |ℓj (x)| ±(−1) P (xj ) gives (1) (cheb_lobatto_markov_deficit_list).
(k)
By strict positivity |ℓj (x)| > 0, equality holds iff M ∓ (−1)j P (xj ) = 0 for every j = 0, . . . , n

Subtracting ±P (k) (x) =

Pn

(cheb_lobatto_equality_rigidity_list), i.e., P agrees with ±M Tn at all n + 1 distinct nodes xj ,
forcing P = ±M Tn . The Chebyshev ODE (1 − x2 )Tn′′ − xTn′ + n2 Tn = 0 gives the recurrence
2
2 −(k−1)2 )
(k+1)
(k)
(k)
(2k + 1)Tn
(1) = (n2 − k 2 )Tn (1), yielding Tn (1) = n ···(n
(whose positivity and
(2k−1)!!
factorial closed form

j=0 (n

Qk−1

2 − j 2 ) · (n − k)! = n(n + k − 1)! are formalized by N-induction in

markov_higher_deriv_cheb_recurrence).

Part (b). Write ω(x) := (x2 − 1)Tn′ (x) (whose simple zeros are precisely x0 , . . . , xn ). Using the
Chebyshev ODE, ω ′ (x) = 2xTn′ (x) + (x2 − 1)Tn′′ (x) = xTn′ (x) + n2 Tn (x). Evaluating at the nodes
yields ω ′ (x0 ) = 2n2 , ω ′ (xn ) = (−1)n 2n2 , and ω ′ (xj ) = (−1)j n2 (1 ≤ j ≤ n − 1, since Tn′ (xj ) = 0).
Hence ℓj (x) = (x−xω(x)
, so for j ≥ 1,
′
j )ω (xj )
wj = ℓ′j (1) =

ω ′ (1)
2n2
=
,
(1 − xj )ω ′ (xj )
(1 − xj )ω ′ (xj )

j

′′

n

2

2(−1)
(−1)
ω (1)
2n
giving wj = 1−cos(jπ/n)
for 1 ≤ j ≤ n − 1 and wn = 2·(−1)
n 2n2 =
2 . For j = 0, w0 = 2ω ′ (1) ;
differentiating ω ′ (x) = xTn′ (x) + n2 Tn (x) at x = 1 gives ω ′′ (1) = (n2 + 1)Tn′ (1) + Tn′′ (1) = n2 (n2 +
2 2
2
2 +1)
2
1) + n (n3 −1) = 2n (2n
, whence w0 = 2n 6+1 , proving (2) (standard in Chebyshev spectral
3
Pn
collocation [20, 21]). Substituting (2) into j=0 |wj | = Tn′ (1) = n2 yields
n−1
X

1
2n2 + 1 1
2(n2 − 1)
2
= n2 −
− =
1 − cos(jπ/n)
6
2
3
j=1

=⇒

n−1
X

1
n2 − 1
=
.
1 − cos(jπ/n)
3
j=1
2

Because 1 − cos(jπ/n) ∈ (0, 2) implies |wj | > 1 > 21 for 1 ≤ j ≤ n − 1 and w0 = 2n 6+1 ≥ 21 (strictly
> 21 for n ≥ 2, cheb_lobatto_boundary_weight_sum), we have |wj | ≥ 12 for all j; substituting into (1)
(cheb_lobatto_quantitative_stability_list) yields (3).

3

Exact All-Order L2 ([−1, 1]) Nikolskii–Markov Law and Kernel
Deficit

For P ∈ Pn , classical Nikolskii inequalities [13, 2] bound ∥P ∥L∞ ([−1,1]) by ∥P ∥L2 ([−1,1]) via the
P
Christoffel–Darboux reproducing kernel Kn (x, x) = nk=0 P̂k (x)2 , and the sharp all-order L2 ([−1, 1])to-L∞ constant Nn,r was evaluated classically by Labelle [9] (see also [12]). Theorem 3.1 provides a
one-line algebraic telescoping derivation across all 0 ≤ r ≤ n paired with the exact pointwise interior
reproducing-kernel deficit on [−1, 1].
Theorem 3.1 (All-Order L2 ([−1, 1]) Nikolskii–Markov Law and Endpoint Deficit). Let n ≥ 0 and
2
P
(r)
Pk (x) .
0 ≤ r ≤ n. Define the r-th-derivative reproducing kernel Kn,r (x, x) := nk=r 2k+1
2
(a) Exact closed-form all-order constant. The sharp L2 ([−1, 1])-to-L∞ r-th-derivative Nikolskii–
Markov constant equals
Nn,r := sup

P ∈Pn
P ̸=0

∥P (r) ∥2L∞ ([−1,1])
R1

−1 P (x)

2 dx

2

|P (r) (1)|2
1
(n + r + 1)! 2
= sup R 1
=
,
2(2r + 1) 2r r! (n − r)!
P ∈Pn −1 P (x)2 dx


(4)

P ̸=0

2

2

2

2

specializing to Nn,0 = (n+1)
, Nn,1 = n (n+1)24 (n+2) , and Nn,2 = ((n−1)n(n+1)(n+2)(n+3))
. The
2
640
supremum at x = 1 is attained uniquely (up to nonzero scalar multiple) by the reproducing
P
(r)
n+1 (1,0)
(x)).
derivative kernel Qn,r (x) := nk=r 2k+1
2 Pk (1) Pk (x) (with Qn,0 (x) = 2 Pn
(b) Exact interior reproducing-kernel deficit. For every x ∈ [−1, 1],
Nn,r − Kn,r (x, x) =

n
X
2k + 1 h
k=r

2
4

(r)

2

Pk (1)

(r)

2 i

− Pk (x)

≥ 0,

(5)


with strict inequality for every x ∈ (−1, 1) whenever n ≥ r + 1.
Proof. Part (a). Expand any P ∈ Pn in the L2 ([−1, 1])-orthonormal Legendre basis as P (x) =
Pn
(r)
2
2
(r) (x) = Pn
k=0 ck P̂k (x) with ∥P ∥L2 =
k=0 ck . For any fixed x ∈ [−1, 1], P
k=r ck P̂k (x), so
Cauchy–Schwarz gives
Pn

|P (r) (x)|2 ≤

n
X
k=r

!

c2k

n
X

!
(r)
P̂k (x)2

≤ ∥P ∥2L2 Kn,r (x, x),

k=r
(r)

with equality at x = 1 iff ck = 0 for k < r and ck ∝ P̂k (1) for r ≤ k ≤ n, i.e., P ∝ Qn,r .
(r)
(r+1/2)
By the classical Gegenbauer differentiation formula [19], Pk (x) = (2r)!
(x). Since every
2r r! Ck−r
(λ)

ultraspherical polynomial Cm (x) with λ > 0 has nonnegative trigonometric cosine expansion [19],
(λ)
(λ)
(r)
|Cm (x)| ≤ Cm (1) for all x ∈ [−1, 1] (strictly < on (−1, 1) whenever m ≥ 1). Therefore |Pk (x)| ≤
(r)
Pk (1) on [−1, 1] (strictly < on (−1, 1) for k ≥ r + 1), yielding (5) (nikolskii_markov_kernel_
deficit_list) and proving maxx∈[−1,1] Kn,r (x, x) = Kn,r (1, 1).
(r)

To evaluate Kn,r (1, 1) in closed form, recall Pk (1) = 2r(k+r)!
r!(k−r)! (k ≥ r) and define
1
(n + r + 1)! 2
F (n, r) :=
2(2r + 1) 2r r! (n − r)!


(n ≥ r),

F (r − 1, r) := 0.

2
2
Setting Ak,r := (k+r)!
(k−r)! for k ≥ r, the exact algebraic factorization (k+r+1) −(k−r) = (2r+1)(2k+1)
(nikolskii_markov_telescoping_step) immediately yields


A2k,r (k + r + 1)2 − (k − r)2
2k + 1 Ak,r 2 2k + 1 (r) 2
F (k, r) − F (k − 1, r) =
=
Pk (1) .
=
2(2r + 1)(2r r!)2
2
2r r!
2


Summing from k = r to n telescopes identically to Kn,r (1, 1) = F (n, r) − F (r − 1, r) = F (n, r),
proving (4) (with r = 0, 1, 2 directly verified by N-induction in nikolskii_markov_r0_induction,
nikolskii_markov_r1_induction, and nikolskii_markov_r2_induction). At r = 0, the Christoffel–
(1,0)
Darboux formula [19] gives Qn,0 (x) = n+1
(x).
2 Pn

4

Exact Green Structure and Tridiagonal Inverses of L2 Markov
Gram Matrices

Determining the exact L2 Markov constant supP ∈Pn \{0} ∥P ′ ∥/∥P ∥ reduces to the largest eigenvalue
of the derivative Gram matrix on the zero-mean subspace Pn0 := {P ∈ Pn : ⟨P, 1⟩ = 0} [15, 4, 3].
Providing the finite-dimensional matrix counterpart of the Green/Volterra inverse operators in [15, 3],
we show that for both the unweighted Legendre L2 ([−1, 1]) norm and the Chebyshev L2w norm,
the Markov Gram matrix decomposes into parity-split Green matrices whose inverses are explicitly
tridiagonal and whose traces, determinants, and inverse traces admit exact closed forms.
Theorem 4.1 (Green Structure, Tridiagonal Inverses, Traces, and Determinants of H (n) and G(n) ).
Let n ≥ 1.
(n)

(a) Legendre L2 ([−1, 1]) Markov Gram matrix. Define H (n) ∈ Rn×n by Hkj :=

R1

′
′
−1 P̂k (x)P̂j (x) dx

(n)

(1 ≤ k, j ≤ n). Then H (n) splits orthogonally by parity (Hkj = 0 for k ̸≡ j (mod 2)) with
exact Green entries
(n)
Hkj =

min(k, j) min(k, j) + 1
(2k + 1)(2j + 1)
2

q

5


(k ≡ j

(mod 2)).

(6)


Its inverse (H (n) )−1 is symmetric and explicitly tridiagonal on each parity block, with nonzero
entries


 (n) −1 
1
1
1k+2≤n
(H ) kk =
,
+
2k + 1 2k − 1
2k + 3
 (n) −1 
1
p
(H ) k,k+2 = −
(k + 2 ≤ n),
(7)
(2k + 3) (2k + 1)(2k + 5)
and its exact trace, determinant, and inverse trace are

2
n(n + 1)2 (n + 2)
,
det(H (n) ) = (2n + 1) (2n − 1)!! ,
4

1
 ,
n = 1,
3

Tr(H (n) ) =
Tr (H (n) )−1 =


2 −
3

2n
,
4n2 −1

(8)

n ≥ 2.
(n)

(b) Chebyshev L2w Markov Gram matrix. Define G(n) ∈ Rn×n by Gkj := ⟨Tk′ , Tj′ ⟩w (1 ≤ k, j ≤ n,
on the w-orthonormal basis {Tk }nk=1 of Pn0 ). Then G(n) splits orthogonally by parity with exact
Green entries
(n)
Gkj = 2kj min(k, j)
(k ≡ j (mod 2)).
(9)
Its inverse (G(n) )−1 is symmetric and explicitly tridiagonal on each parity block, with super1
(k + 2 ≤ n) and diagonal entries
diagonal entries [(G(n) )−1 ]k,k+2 = − 4k(k+2)
(n) −1 

(G


)

kk

=


 1 + 1 1n≥3 ,

k = 1,

 1 (1 + 1

k ≥ 2,

2

4

4k2

k+2≤n ),

(10)

and its exact trace and determinant are
Tr(G(n) ) =

n2 (n + 1)2
,
2

det(G(n) ) = 22n−1 (n!)2 .

Proof. Part (a). By the Legendre derivative expansion Pk′ =

(11)

′
0≤r≤k−1 (2r + 1)Pr [19], Pk and
r≡k−1 (mod 2)

P

Pj′ have opposite parity (hence zero inner product) whenever k ̸≡ j (mod 2). When k ≡ j (mod 2)
R1
2
with m := min(k, j), orthogonality −1
Pr2 dx = 2r+1
yields
Z 1
−1

Pk′ (x)Pj′ (x) dx =

X
0≤r≤m−1
r≡m−1 (mod 2)

(2r + 1)2 ·

2
=2
2r + 1

X

(2r + 1) = m(m + 1),

0≤r≤m−1
r≡m−1 (mod 2)

q

2j+1
and multiplying by 2k+1
yields (6). On each parity block (indices k1 < k2 < · · · < ks with
2 · 2
√
step 2), Hblk = DM D where D = diag( 2kr + 1) and Mab = amin(a,b) is a single-pair Green matrix

with ar := kr (k2r +1) . Defining a0 := 0, its increments satisfy δr := ar − ar−1 = 2kr − 1 for every
r = 1, . . . , s (noting at r = 1: k1 = 1 =⇒ a1 = 1 = 2(1) − 1 and k1 = 2 =⇒ a1 = 3 = 2(2) − 1).
Pmin(a,b)
Every Green matrix Mab = r=1
δ factors as M = L diag(δ1 , . . . , δs )LT (with L lower-triangular
Qrs
−1
ones), immediately giving det M = r=1 δr and the tridiagonal inverse (M −1 )rr = δr−1 + δr+1
1r<s ,
−1
−1
(M )r,r+1 = −δr+1 (formalized explicitly in all 9 entries in green_matrix_tridiagonal_inverse_
3x3). Conjugating by D −1 gives (7), multiplying determinants across both parity blocks gives
Q
det(H (n) ) = nk=1 (2k + 1)(2k − 1) = (2n + 1)((2n − 1)!!)2 (legendre_markov_det_factor_induction),
2
P
and summing diagonals gives Tr(H (n) ) = nk=1 (2k+1)k(k+1)
= n(n+1)4 (n+2) (legendre_markov_trace_
2
Pn
1
n
induction). For Tr((H (n) )−1 ), partial fractions yield
k=1 (2k−1)(2k+1) = 2n+1 and (for n ≥ 2)
1
1 1
1
2
2n
k=1 (2k+1)(2k+3) = 2 ( 3 − 2n−1 ), adding to 3 − 4n2 −1 (legendre_markov_inv_trace_induction).
P(k−1)/2
Pk/2
cos(2rθ)) (k odd) and Tk′ (cos θ) = 2k r=1 cos((2r−
Part (b). Using Tk′ (cos θ) = k(1+2 r=1
1)θ) (k even), orthogonality with ∥T0 ∥2w = 2 and ∥Tr ∥2w = 1 (r ≥ 1) gives ⟨Tk′ , Tj′ ⟩w = 0 for k ̸≡ j

Pn−2

(mod 2), while for k ≡ j (mod 2) with m := min(k, j):
6


• m odd: Gkj = kj 2 · 12 + 4 · m−1
= 2kjm;
2


• m even: Gkj = 4kj · m
2 = 2kjm,
proving (9). Thus each parity block factors as Gblk = DG MG DG with DG = diag(kr ) and
(MG )ab = 2 min(ka , kb ), whose increments are δ̃1 = 2 (odd) or 4 (even) and δ̃r = 4 (r ≥
2). Applying
the same Green-matrix factorization MG = L diag(δ̃)LT yields (10), det(G(n) ) =
 s
s
−1
2 · 4 odd
4 even (n!)2 = 22n−1 (n!)2 (chebyshev_markov_det_factor_induction), and Tr(G(n) ) =
k=1 2k

Pn

5

2

2

3 = n (n+1)
2

(chebyshev_markov_trace_induction).

Non-Asymptotic Two-Sided Spectral Sandwiches for the Schmidt
and Chebyshev L2 Markov Constants

In his landmark 1944 memoir [15], Schmidt proved that the unweighted L2 ([−1, 1]) Markov constant
4
M22 (n) := supP ∈Pn \{0} ∥P ′ ∥2L2 /∥P ∥2L2 = λmax (H (n) ) obeys the asymptotic law M22 (n) ∼ πn2 (later
refined via Volterra operators and Bessel zeros in [5, 3]). By pairing the parity-block Green structure of
Theorem 4.1 with the L2 Nikolskii–Markov extremal vector from Theorem 3.1, we obtain elementary,
parity-invariant, non-asymptotic two-sided sandwiches bracketing both M22 (n) and the Chebyshev
L2w Markov constant Mw2 (n) := supP ∈Pn \{0} ∥P ′ ∥2w /∥P ∥2w = λmax (G(n) ) within roughly 1% for every
n ≥ 1.
Theorem 5.1 (Non-Asymptotic Schmidt–Markov and Chebyshev L2w Spectral Sandwiches). Let
(n)
(n)
n ≥ 1, and denote by Hpar and Gpar the parity blocks of H (n) and G(n) indexed by {k ∈ {1, . . . , n} :
k ≡ n (mod 2)}.
(a) Strict parity-block dominance and exact Legendre–Schmidt sandwich. For every n ≥ 2,
(n)
(n−1)
(n)
(n−1)
(n)
λmax (Hpar ) > λmax (Hpar ) and λmax (Gpar ) > λmax (Gpar ), so M22 (n) = λmax (Hpar ) and
(n)
Mw2 (n) = λmax (Gpar ) for all n ≥ 1. Moreover, for every n ≥ 1 (identical across both parities),
n(n + 1)(n + 2)(n + 3)
,
8
n(n + 1)(n + 2)(n + 3)(n4 + 6n3 + 19n2 + 30n − 20)
(n) 2 
Tr (Hpar
) =
,
96
(n)
Tr Hpar
=

(12)


(13)

and M22 (n) satisfies the unconditional closed-form two-sided sandwich
RLeg (n) :=

2n6 + 18n5 + 65n4 + 120n3 + 53n2 − 138n + 60
≤ M22 (n) ≤
20(n2 + 3n − 1)

with exact equality at n ∈ {1, 2} (3 and 15) and asymptotic window
√
6
1
≤
24 (within 1.31%, relative half-width 1.02%).
π2

q

(n)

Tr (Hpar )2 ,
2


(14)

M2 (n)
1
=
10 ≤ limn→∞ n4

(b) Exact Chebyshev L2w sandwich and singular-weight doubling law. For every n ≥ 1, the
Chebyshev L2w Markov constant Mw2 (n) obeys the exact two-sided sandwich
RCheb (n) :=

2(n2 + 2n + 4)(7n4 + 28n3 + 4n2 − 48n + 24)
≤ Mw2 (n) ≤
21(3n2 + 6n − 4)

q

(n)

Tr (Gpar )2 ,


(15)

where the exact parity-block Frobenius square is

2
=
Tr (G(n)
par )



2
2
4
3
2

 n (n + 2) (9n + 36n + 68n + 64n − 112) ,



180
2 (9n6 + 54n5 + 131n4 + 164n3 − 43n2 − 270n + 135)

(n
+
1)



,
180
7

n even,
n odd,


2

with exact equality at n ∈ {1, 2} (2 and 16) and asymptotic window 29 ≤ lim inf n→∞ Mwn4(n) ≤
√

2

lim supn→∞ Mwn4(n) ≤ 105 (within ±0.31%). Consequently, the singular Chebyshev weight
(1 − x2 )−1/2 more than doubles the L2 Markov constant asymptotically:
√
2/9
Mw2 (n)
8 6
≥ √
lim inf 2
=
≈ 2.1773 > 2.
(16)
n→∞ M (n)
9
6/24
2
(n)

(n−1)

(0)

(n)

Proof. Part (a). Since H (n) = Hpar ⊕ Hpar (with Hpar empty), strict dominance λmax (Hpar ) >
(n−1)
(n)
λmax (Hpar ) for n ≥ 2 follows by comparing the trailing s × s principal submatrix S of Hpar against
(n−1)
(n−1)
Hpar (where s = ⌊n/2⌋ is the size of Hpar ): each index ka of S equals kaprev + 1 > kaprev , and
p
(n−1)
(k, j) 7→ (2k + 1)(2j + 1) min(k,j)(min(k,j)+1)
is strictly increasing in both arguments. Since Hpar
2
has strictly positive entries, its Perron–Frobenius top eigenvector u has strictly positive coordinates
ua > 0; hence by Cauchy interlacing and entrywise dominance (entrywise_monotone_rayleigh_list),
T

(n)

>
λmax (Hpar ) ≥ λmax (S) ≥ uuTSu
u

(n)
(n−1)
λmax (Gpar ) > λmax (Gpar ) for G(n) .

(n−1)

uT Hpar
uT u

u

(n−1)

= λmax (Hpar

). The identical argument proves

Evaluating the parity sums over k ≡ n (mod 2) via step-2 induction yields (12) (legendre_par_
(n)

). Because Hpar ≻ 0 is real symmetric
trace_induction) and (13) (legendre_par_frob_sq_induction
q
P 2 1/2
(n)
(n) 2

positive definite, λmax (Hpar ) ≤ ( i λi )
= Tr((Hpar ) ) gives the upper bound in (14). For
the lower
bound,
test
the
Rayleigh
quotient
on the parity-projected L2 Nikolskii–Markov vector
√
P
vk := 2k + 1 k(k + 1) (k ≡ n (mod 2)). Writing SH (n) := v T v = k≤n, k≡n (2k + 1)k 2 (k + 1)2 and
(n)

QH (n) := v T Hpar v, splitting off the leading index k = n + 2 yields the exact step-2 recurrences
SH (n + 2) = SH (n) + (2n + 5)(n + 2)2 (n + 3)2 and QH (n + 2) = QH (n) + 12 (2n + 5)2 (n + 2)3 (n + 3)3 +
(2n + 5)(n + 2)(n + 3)SH (n); induction from n ∈ {1, 2} (legendre_par_frob_sq_induction) yields
vT v =
(n)
v T Hpar
v=

n(n + 1)(n + 2)(n + 3)(n2 + 3n − 1)
,
6

n(n + 1)(n + 2)(n + 3)(2n6 + 18n5 + 65n4 + 120n3 + 53n2 − 138n + 60)
,
120
(n)

whose common quartic factor cancels identically to RLeg (n) ≤ λmax (Hpar ) (with RLeg (n)2 ≤
(n)
polynomial margin in legendre_rayleigh_
Tr((Hpar )2 ) certified globally by the positive degree-10
√
6
1
1
4
below_frob). Dividing by n yields 10 < π2 < 24 (schmidt_asymptotic_window_cert).
(n)

Part (b). For Gpar on the test vector vk := k 2 (k ≡ n (mod 2)), writing W4 (n) := v T v =
(n) 2
4
T (n)
k≤n, k≡n k , QG (n) := v Gpar v, and FG (n) := Tr((Gpar ) ) yields the step-2 recurrences W4 (n+2) =
4
7
W4 (n) + (n + 2) , QG (n + 2) = QG (n) + 2(n + 2) + 4(n + 2)3 W4 (n), and FG (n + 2) = FG (n) +
4(n + 2)6 + 8(n + 2)2 W4 (n). Step-2 induction from n ∈ {1, 2} (legendre_par_trace_induction) gives
2 +6n−4)
2
4 +28n3 +4n2 −48n+24)
W4 (n) = n(n+1)(n+2)(3n
, QG (n) = n(n+1)(n+2)(n +2n+4)(7n
identically for
30
315
both parities, and the stated even/odd formulas for FG√(n), canceling cleanly to RCheb (n) ≤ Mw2 (n) ≤
p
FG (n). Taking leading n4 coefficients gives 29 < 105 , and combining with the Legendre upper
P

√

bound 246 yields (16) (schmidt_asymptotic_window_cert).

6

Ultraspherical Turán Boundary Universality and Shifted-Index
Chebyshev Laws

Turán’s inequality [22, 18, 16, 8] asserts that for every λ > 0 and n ≥ 1, the normalized ultraspherical
(λ)
(λ)
(λ)
(λ)
Turán determinant ∆n (x) := C̃n (x)2 − C̃n−1 (x)C̃n+1 (x) is strictly positive on (−1, 1) and vanishes
at x = ±1. We isolate three exact, elementary structural laws governing its boundary slope, weighted
integral, sharp global range at λ = 1, and shifted-index Chebyshev factorizations.
8


(a) L2 Markov Spectral Sandwiches

(b) Ultraspherical Turán Slopes (n = 4)

Ratio ∆4 (x)/(1 − x2 )

1

Cheb lower (→ 29 )

√
Leg upper (→ 246 )
1
Leg lower (→ 10
)
Schmidt 1/π 2

0.5

2

4
6
8
10
Polynomial degree n

(λ)

Normalized M 2 (n)/n4

√

Cheb upper (→ 105 )

1

Chebyshev T4 (λ → 0+ , 1)
Legendre P4 (λ = 12 , → 12 )
Normalized U4 (λ = 1, → 13 )

0.5

0
−1

12

0

−0.5

0.5

1

Coordinate x ∈ [−1, 1]

Figure 1: Exact extremal polynomial geometry from Theorems 5.1 and 6.1. (a) Non-asymptotic
Rayleigh lower and Frobenius upper sandwiches
for the normalized Legendre (M22 (n)/n4 , blue,
√
1
bracketing Schmidt’s 1/π 2 limit inside [ 10
, 246 ]) and Chebyshev L2w (Mw2 (n)/n4 , red, bracketing inside
√

[ 29 , 105 ]) Markov constants across n = 2 . . . 12, illustrating the > 2× singular-weight amplification
(λ)

gap. (b) Normalized Turán ratios ∆4 (x)/(1 − x2 ) at degree n = 4, converging cleanly to the
1
n-independent boundary limit 2λ+1
at x = ±1.
Theorem 6.1 (Ultraspherical Turán Universality, Normalized-Un Extremality, and Shifted Chebyshev Laws). Let n ≥ 1.
(λ)

(a) Universal n-independent boundary slope and exact weighted integral. For every λ > 0, ∆n (x)
vanishes at x = ±1 with exact n-independent boundary slope
(λ)

∆n (x)
1
lim
=
,
x→±1 1 − x2
2λ + 1

(17)

specializing to 12 for Legendre (λ = 12 ), 13 for normalized Un (λ = 1), and 1 in the Chebyshev
Tn limit λ → 0+ . Its exact weighted integral over [−1, 1] is
√
Z 1
π Γ(λ + 12 ) n! Γ(2λ)
(λ)
2 λ−1/2
∆n (x) (1 − x )
dx =
,
(18)
(n + λ) Γ(n + 2λ) Γ(λ)
−1
2
π
collapsing to 2n+1
at λ = 21 and 2(n+1)
2 at λ = 1.

(b) Exact closed-form normalized-Un (λ = 1) law and sharp range. Writing Ũn (x) := Un (x)/(n+1),
every n ≥ 1 and x ∈ [−1, 1] satisfy
1 − Ũn (x)
∆(1)
n (x) =
n(n + 2)

2

1
0,
,
n(n + 2)


∈


(19)

1
strictly positive on (−1, 1) and attaining its exact global maximum n(n+2)
if and only if
jπ
x = cos n+1
(1 ≤ j ≤ n) is a root of Un .

(c) Exact n-independent shifted-index Chebyshev Turán laws. For every integer 1 ≤ m ≤ n and
every x ∈ R,
Tn (x)2 − Tn−m (x) Tn+m (x) = (1 − x2 ) Um−1 (x)2 ,
Un (x)2 − Un−m (x) Un+m (x) = Um−1 (x)2 ,
completely independent of n and generalizing the classical m = 1 identities 1 − x2 and 1.
9

(20)


Proof. Part (a). By the Gegenbauer differential equation (1 − x2 )y ′′ − (2λ + 1)xy ′ + n(n + 2λ)y = 0
(λ)
(λ)′
(λ)
evaluated at x = 1 with C̃n (1) = 1 [19], we have C̃n (1) = n(n+2λ)
2λ+1 . Expanding ∆n (1 − ϵ) to first
order gives
 (λ)′

2
(λ)′
(λ)′
2
∆(λ)
ϵ + O(ϵ2 ),
n (1 − ϵ) = C̃n−1 (1) + C̃n+1 (1) − 2C̃n (1) ϵ + O(ϵ ) =
2λ + 1
using the universal algebraic identity (n − 1)(n − 1 + 2λ) + (n + 1)(n + 1 + 2λ) − 2n(n + 2λ) = 2
(gegenbauer_turan_boundary_slope_identity). Dividing by 1 − (1 − ϵ)2 = 2ϵ − ϵ2 gives (17) at x = 1,
(λ)
(λ)
(λ)
(λ)
and parity C̃k (−x) = (−1)k C̃k (x) implies ∆n (−x) = ∆n (x), giving (17) at x = −1 as well.
R1
R1
(λ)
(λ)
(λ)
For (18), orthogonality −1
Cn−1 Cn+1 (1 − x2 )λ−1/2 dx = 0 leaves only −1
C̃n (x)2 (1 − x2 )λ−1/2 dx;
1−2λ

(λ)

Γ(n+2λ)
2
dividing the standard squared L2 -norm π2n!(n+λ)Γ(λ)
[19] by Cn (1)2 = ( Γ(n+2λ)
2
n!Γ(2λ) ) and applying
2λ−1

Legendre’s duplication formula Γ(2λ) = 2 √π Γ(λ)Γ(λ + 12 ) yields (18). (For Legendre λ = 12 ,
(1/2)

the three-term recurrence also gives the binary quadratic-form identity (n + 1)∆n (x) = (n +
2 , which is positive semidefinite in (P , P
1)Pn2 − (2n + 1)xPn Pn−1 + nPn−1
n
n−1 ) on the discriminant
√
2 n(n+1)
2
2
regime (2n + 1) x ≤ 4n(n + 1), i.e. |x| ≤ 2n+1 < 1, and indefinite near x = ±1; formalized in
legendre_turan_quadratic_positivity.)
Part (b). Substituting the classical identity Un−1 (x)Un+1 (x) = Un (x)2 − 1 (chebyshev_t_u_
(1)
Un2
Un−1 Un+1
recurrence_turan_induction) into ∆n (x) = (n+1)
2 −
n(n+2) gives
∆(1)
n (x) =

n(n + 2)Un2 − (n + 1)2 (Un2 − 1)
(n + 1)2 − Un (x)2
1 − Ũn (x)2
=
=
n(n + 1)2 (n + 2)
n(n + 1)2 (n + 2)
n(n + 2)

| ≤ n + 1 with equality iff
(chebyshev_u_norm_turan_exact_identity). Since |Un (cos θ)| = | sin((n+1)θ)
sin θ
2
x = ±1, we have Ũn (x) ∈ [0, 1] on [−1, 1] (strictly < 1 on (−1, 1)), yielding (19) and attaining
1
n(n+2) iff Un (x) = 0.
sh := U . From the Chebyshev recurrence y
Part (c). Define U0sh := 0 and Uk+1
k
k+2 = 2xyk+1 − yk ,
2
2
2
sh
induction establishes the Pell equation Tk (x) + (1 − x )(Uk (x)) = 1 and the addition formulas
sh = T U sh + U sh T identically as polynomial identities over Z[x].
Ta+b = Ta Tb − (1 − x2 )Uash Ubsh , Ua+b
a b
a b
Substituting (a, b) = (n − m, m) and (n, m) into Ta+b , and (a, b) = (n − m + 1, m) and (n + 1, m)
sh , immediately collapses T 2 − T
2
sh 2
2
2
sh 2
into Ua+b
n−m Tn+m = (1 − x )(Um ) = (1 − x )Um−1 and (Un+1 ) −
n
sh
sh
2
sh
2
Un−m+1 Un+m+1 = (Um ) = Um−1 (chebyshev_shifted_turan_all_m_induction), proving (20) for
all 1 ≤ m ≤ n and all x ∈ R.

7

Formal Verification Traceability and Disclosure

The standalone Lean 4.36.0 module lean/ExtremalPolynomialGeometry.lean contains 26 theorems
that compile cleanly with -DwarningAsError=true, zero sorry, zero external dependencies (zero
Mathlib), and depend solely on the three Lean core axioms (propext, Classical.choice, Quot.sound),
audited one-to-one in lean/AuditAxioms.lean. Specifically, the Lean library formalizes all exact
Int/Nat-scaled algebraic identities, explicit all-9-entry 3×3 Green-matrix tridiagonal-inverse identities,
full all-(n, m) Chebyshev Pell-and-addition shifted Turán proofs, and 16 direct structural list/N
inductions (18 including the two Chebyshev Pell-addition inductions), covering all step-2 parity-block
Rayleigh and Frobenius recurrences of Theorem 5.1, while Lagrange derivative evaluations, L2
orthogonal-polynomial integrals, direct Markov Gram matrices H (n) /G(n) and eigenvalues, and
Gegenbauer weighted integrals are independently verified by scripts/verify_extremal_polynomial_
geometry.py under a strict static AST zero-float audit (ZERO_FLOAT_AST_CLEAN).
AI Assistance Disclosure. This work was produced with the assistance of Google Antigravity,
which aided in symbolic algebra exploration, adversarial testing, Lean 4 formal proof engineering,
zero-float SymPy verification scripting, and LaTeX manuscript preparation. Every mathematical
proof, formal Lean 4 certificate, and symbolic check has been independently verified against machinechecked compilers and test suites.
10


Table 1: Complete 1:1 traceability between manuscript theorems, the 26 Lean 4.36.0 formal theorems,
and the 6 zero-float SymPy pytest checks.
Theorem

Lean 4.36.0 Formal Theorems (26 total)

Zero-Float SymPy Checks (6 pytest)

Thm. 2.1

cheb_lobatto_markov_deficit_list, cheb_
lobatto_quantitative_stability_list,
cheb_lobatto_equality_rigidity_list,
cheb_lobatto_boundary_weight_sum,
markov_higher_deriv_cheb_recurrence
nikolskii_markov_telescoping_step,
nikolskii_markov_r0_induction,
nikolskii_markov_r1_induction,
nikolskii_markov_r2_induction,
nikolskii_markov_kernel_deficit_list
legendre_markov_trace_induction,
chebyshev_markov_trace_induction,
green_matrix_tridiagonal_inverse_3x3,
legendre_markov_inv_trace_induction,
legendre_markov_det_factor_induction,
chebyshev_markov_det_factor_induction
legendre_par_trace_induction,
legendre_par_frob_sq_induction,
legendre_rayleigh_below_frob,
schmidt_asymptotic_window_cert,
entrywise_monotone_rayleigh_list
gegenbauer_turan_boundary_slope_
identity,
chebyshev_u_norm_turan_exact_identity,
chebyshev_t_u_recurrence_turan_
induction, chebyshev_shifted_turan_
all_m_induction,
legendre_turan_quadratic_positivity

verify_theorem_2_1: explicit Lagrange

Thm. 3.1

Thm. 4.1

Thm. 5.1

Thm. 6.1

signs, both ∓ deficits, and k = 1 floor at
x = 1, 32 (n = 2, 3, 4); k = 1 weights,
P
2
(1 − cos jπ
)−1 = n 3−1 , and |wj | ≥ 21
n
(n = 1 . . . 6).
verify_theorem_3_1: all-order closed form
Nn,r (0 ≤ r ≤ 4, r ≤ n ≤ r + 4), direct L2
integration of Qn,r , r = 0 Jacobi identity, and
strict interior deficit at x ∈ {0, 12 }.

verify_theorem_4_1: direct integral
verification of H (4) , G(4) , exact tridiagonal
inverses HH −1 = GG−1 = In , traces,
determinants, and Tr((H (n) )−1 ) across
n = 1 . . . 6.
verify_theorem_5_1: symbolic step-2
recurrences, parity-block traces, Frobenius
norms, RLeg , RCheb (n = 1 . . . 8), quadratic
roots (n = 3, 4), parity dominance
(n = 2 . . . 8), and asymptotic windows.
verify_theorem_6_1: symbolic boundary
1
slope 2λ+1
(n = 1 . . . 5), direct weighted
integrals (λ ∈ { 12 , 1, 32 }), normalized-Un max
at roots (n = 1 . . . 5), and shifted Chebyshev
laws (1 ≤ m ≤ n ≤ 6).

References
[1] S. N. Bernstein, Sur l’ordre de la meilleure approximation des fonctions continues par des polynômes de
degré donné, Mémoires de l’Académie Royale de Belgique, Classe des Sciences, 2e série, Vol. 4, Fasc. 1,
pp. 1–104 (1912).
[2] P. Borwein and T. Erdélyi, Polynomials and Polynomial Inequalities, Graduate Texts in Mathematics,
Vol. 161, Springer-Verlag, New York (1995).
[3] A. Böttcher and P. Dörfler, Weighted Markov-type inequalities, norms of Volterra operators, and zeros of
Bessel functions, Math. Nachr. 283(1), 40–57 (2010).
[4] P. Dörfler, New inequalities of Markov type, SIAM J. Math. Anal. 18(2), 490–494 (1987).
[5] P. Dörfler, Asymptotics of the best constant in a certain Markov-type inequality, J. Approx. Theory
114(1), 84–97 (2002).
[6] R. J. Duffin and A. C. Schaeffer, A refinement of an inequality of the brothers Markoff, Trans. Amer.
Math. Soc. 50(3), 517–528 (1941).
[7] E. Hille, G. Szegő, and J. D. Tamarkin, On some generalizations of a theorem of A. Markoff, Duke Math.
J. 3(4), 729–739 (1937).
[8] S. Karlin and G. Szegő, On certain determinants whose elements are orthogonal polynomials, J. Analyse
Math. 8, 1–157 (1960/1961).
[9] G. Labelle, Concerning polynomials on the unit interval, Proc. Amer. Math. Soc. 20(2), 321–326 (1969).
[10] A. A. Markov, On a question by D. I. Mendeleev (in Russian), Zap. Imp. Akad. Nauk St. Petersburg 62,
1–24 (1890; read 1889).
[11] W. Markoff (V. A. Markov), Über Polynome, die in einem gegebenen Intervalle möglichst wenig von Null
abweichen, Math. Ann. 77(2), 213–258 (1916; Russian orig. St. Petersburg, 1892).

11


[12] G. V. Milovanović, D. S. Mitrinović, and Th. M. Rassias, Topics in Polynomials: Extremal Problems,
Inequalities, Zeros, World Scientific, Singapore (1994).
[13] S. M. Nikol’skii, Inequalities for entire functions of finite degree and their application in the theory of
differentiable functions of several variables (in Russian), Trudy Mat. Inst. Steklova 38, 244–278 (1951).
[14] E. Schmidt, Über die Ungleichung, welche die Integrale über eine Potenz einer Funktion und über eine
andere Potenz ihrer Ableitung verbindet, Math. Ann. 117, 301–326 (1940/1941).
[15] E. Schmidt, Über die nebst ihren Ableitungen orthogonalen Polynomensysteme und das zugehörige
Extremum, Math. Ann. 119, 165–204 (1944).
[16] O. Szász, Inequalities concerning ultraspherical polynomials and Bessel functions, Proc. Amer. Math.
Soc. 1(2), 256–267 (1950).
[17] O. Szász, Identities and inequalities concerning orthogonal polynomials and Bessel functions, J. Analyse
Math. 1, 116–134 (1951).
[18] G. Szegő, On an inequality of P. Turán concerning Legendre polynomials, Bull. Amer. Math. Soc. 54(4),
401–405 (1948).
[19] G. Szegő, Orthogonal Polynomials, 4th ed., AMS Colloquium Publications, Vol. 23, American Mathematical Society, Providence (1975).
[20] L. N. Trefethen, Spectral Methods in MATLAB, Software, Environments, and Tools, Vol. 10, SIAM,
Philadelphia (2000).
[21] L. N. Trefethen, Approximation Theory and Approximation Practice, SIAM, Philadelphia (2013).
[22] P. Turán, On the zeros of the polynomials of Legendre, Časopis Pěst. Mat. Fys. 75(3), 113–122 (1950).

12
