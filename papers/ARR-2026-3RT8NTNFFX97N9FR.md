# Cauchy-Schwarz Galois-Trace Obstructions, Chebyshev-Cosecant Cyclotomic Circulants, Arbitrary-Degree Gauss-Period Hierarchies, and Exact Ordered Number-Field LDL^T Realizations for Real Equiangular Lines

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3RT8NTNFFX97N9FR/](https://airr.science/papers/ARR-2026-3RT8NTNFFX97N9FR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3RT8NTNFFX97N9FR/ARR-2026-3RT8NTNFFX97N9FR-v1.pdf](https://airr.science/papers/ARR-2026-3RT8NTNFFX97N9FR/ARR-2026-3RT8NTNFFX97N9FR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3RT8NTNFFX97N9FR` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Computer and information sciences
- **Keywords:** equiangular lines, Galois trace, Cauchy-Schwarz inequality, Chebyshev polynomials, cyclotomic circulants, Gauss periods, Schur complement, Weyl equidistribution, number-field LDL^T, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.93/10 (7★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24967534](https://doi.org/10.5281/zenodo.24967534) · **ARK:** [ark:/77985/a1arr20263rt8ntnffx97n9fr.v1](https://n2t.net/ark:/77985/a1arr20263rt8ntnffx97n9fr.v1)

## How to Cite

> Lluis Eriksson (2026). Cauchy-Schwarz Galois-Trace Obstructions, Chebyshev-Cosecant Cyclotomic Circulants, Arbitrary-Degree Gauss-Period Hierarchies, and Exact Ordered Number-Field LDL^T Realizations for Real Equiangular Lines. AIRR.SCIENCE, ARR-2026-3RT8NTNFFX97N9FR (v1). https://airr.science/papers/ARR-2026-3RT8NTNFFX97N9FR/ https://doi.org/10.5281/zenodo.24967534

```bibtex
@article{arr_2026_3rt8ntnffx97n9fr,
  author  = {Lluis Eriksson},
  title   = {{Cauchy-Schwarz Galois-Trace Obstructions, Chebyshev-Cosecant Cyclotomic Circulants, Arbitrary-Degree Gauss-Period Hierarchies, and Exact Ordered Number-Field LDL^T Realizations for Real Equiangular Lines}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3RT8NTNFFX97N9FR (v1)},
  url     = {https://airr.science/papers/ARR-2026-3RT8NTNFFX97N9FR/},
  doi     = {10.5281/zenodo.24967534},
}
```

## Abstract

We establish a general, completely effective algebraic-spectral theory of real equiangular line systems whose common cosine alpha = 1/(mu - 1) in (0, 1) is controlled by a real algebraic integer mu in O_K of arbitrary degree m = [Q(mu):Q] >= 2, extending exact fixed-angle determinations far beyond the rational (m=1) and quadratic conference-matrix (m=2) regimes with zero Ramsey constants. First (Theorem 2.1), by combining Galois conjugation of the shifted Seidel matrix A = I_N + S with Cauchy-Schwarz on the N - m*ell non-conjugate eigenvalues, we prove the Master Cauchy-Schwarz Galois-Trace Inequality F_mu(N, d):= (N^2 - ell*T_2)(N - m*ell) - (N - ell*T_1)^2 >= 0, its exact Galois-variance expansion, exact equality characterization (T_1, T_2) = (m, mN) at m*ell = N, strict dominance over both bare multiplicity and bare Galois trace, and an unconditional Forbidden-Gap Monotonicity Principle yielding N_alpha(d) <= N_0 - 1 for every finite d. Second (Theorem 3.1), for every odd prime p >= 5, the balanced interval circulant D_p = {+-1,..., +-floor(p/4)} has exact spectrum {(-1)^((u-1)/2) csc(u*pi/(2p)): u in {1,3,...,p-2}} on 1^perp, minimal polynomial Q_p(y) of exact degree m = (p-1)/2 given by the unique monic reciprocal of P_p(x) in T_p(x) - (-1)^m = (x - (-1)^m) P_p(x)^2, and yields exact all-prime, all-t sharpness N_{1/(t*csc(pi/(2p)) - 1)}(pt - 2) = pt for every odd prime p >= 7 and t >= 1 (and p = 5, t >= 2, with exact icosahedron boundary N_{1/sqrt(5)}(3) = 6 > 5 at (5,1)). Third (Theorem 4.1), using contiguous half-coset unions of index-m Gauss periods in Q(zeta_p)^+, we construct infinite families for every even degree m = 2r >= 4 and every prime p = 1 mod 2m with exact spectral reflection symmetry mu_j + mu_{j+r} = 2, mu_max > 1 + sqrt(p), and exact equality N_{1/(t*mu_max - 1)}(pt - (p-1)/m) = pt for all t >= 1, together with the exact odd-degree discriminant criterion Delta(m,k) = -k^2 + (m^2+1)k + 2m + 1 > 0 resolved completely on the cubic triple p in {13, 19, 31} (including strict CS sharpness F = -25 < 0 at t = 8 for p = 31). Fourth (Theorem 5.1), an explicit u x u Schur-complement border upgrades single-dimension sharpness to linearly growing consecutive-dimension intervals N_alpha(d) = d + k of width Theta(pt) for all D_p (p >= 5, even t >= 2, where the Schur slope > 1.1153*p beats the Galois-trace slope by >4.96x uniformly) and all even-degree (and positive-discriminant odd-degree) Gauss-period families, pinpointing the Schur/Galois phase boundary at (4, 97) and (6, 37). Fifth (Theorem 6.1), we prove strict Cauchy-Schwarz separation on unbalanced prime circulants (50/90 primes 13 <= p < 500 with trivial-stabilizer proof) and on the D_p consecutive-window boundary for every odd prime p >= 7 (Weyl density delta_CS(p) for non-Pell primes, exact density 1 for Pell primes p > 5 solving p^2 - 6s^2 = 1 starting at p = 4801, and delta_CS(5) = 0), certifying N_{1/(2*csc(pi/14)-1)}(14) = 16 via F = -41 < 0, and verify 18 realizations across degrees m in {3, 4, 5, 6, 8} via an exact zero-float ordered number-field pivoted LDL^T engine over Q[y]/(f(y)) with full N x N reconstruction P G P^T = L D L^T. All core algebraic obstructions are formally verified in standalone Mathlib-free Lean 4.36.0 (29 theorems, -DwarningAsError=true, 24/29 choice-free, 0 sorryAx, 0 Lean.ofReduceBool), backed by a self-auditing pure-Z/Q verifier (840 exact assertions, 0 floats, 0 ast.Div) and 8/8 adversarial pytest tests.

## Full Text

Cauchy–Schwarz Galois-Trace Obstructions,
Chebyshev–Cosecant
Cyclotomic Circulants, Arbitrary-Degree Gauss-Period
Hierarchies,
and Exact Ordered Number-Field LDLT Realizations
for Real Equiangular Lines
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

8 December 2026

Abstract
We establish a general, completely effective algebraic-spectral theory of real equiangular line
systems whose common cosine α = 1/(µ − 1) ∈ (0, 1) is controlled by a real algebraic integer
µ ∈ OK of arbitrary degree m = [Q(µ) : Q] ≥ 2, extending exact fixed-angle determinations far
beyond the rational (m = 1) and quadratic conference-matrix (m = 2) regimes with zero Ramsey
constants. First (Theorem 2.1), by combining Galois conjugation of the shifted Seidel matrix
A = IN +S with Cauchy–Schwarz on the N −mℓ non-conjugate eigenvalues, we prove the Master
Cauchy–Schwarz Galois-Trace Inequality Fµ (N, d) := (N 2 − ℓT2 )(N − mℓ) − (N − ℓT1 )2 ≥ 0
(where ℓ = N − d ≥ 1, Tj = TrK/Q (µj )), its exact Galois-variance expansion, exact equality
characterization (T1 , T2 ) = (m, mN ) at mℓ = N , strict dominance over both bare multiplicity
and bare Galois trace, and an unconditional Forbidden-Gap Monotonicity Principle yielding
Nα (d) ≤ N0 −1 for every finite d. Second (Theorem 3.1), for every odd prime p ≥ 5, the balanced
(u−1)/2
interval circulant Dp = {±1, . . . , ±⌊p/4⌋} ⊂ F×
csc(uπ/(2p)) :
p has exact spectrum {(−1)
⊥
u ∈ {1, 3, . . . , p − 2}} on 1 , minimal polynomial Qp (y) of exact degree m = (p − 1)/2 given by
the monic reciprocal of Pp (x) in Tp (x) − (−1)m = (x − (−1)m )Pp (x)2 , and yields exact all-prime,
all-t sharpness N1/(t csc(π/(2p))−1) (pt − 2) = pt for every odd prime p ≥ 7 and t ≥ 1 (and p = 5,
t ≥ 2, with exact icosahedron boundary N1/√5 (3) = 6 > 5 at (5, 1)). Third (Theorem 4.1),
using contiguous half-coset unions of index-m Gauss periods in Q(ζp )+ , we construct infinite
families for every even degree m = 2r ≥ 4 and every prime p ≡ 1 (mod 2m) with exact spectral
√
symmetry µj + µj+r = 2, µmax > 1 + p, and exact equality N1/(tµmax −1) (pt − (p − 1)/m) = pt
for all t ≥ 1, together with the exact odd-degree discriminant criterion k 2 < (m2 + 1)k + 2m + 1
realized completely on the cubic triple p ∈ {13, 19, 31}. Fourth (Theorem 5.1), an explicit u × u
Schur-complement border upgrades single-dimension sharpness to linearly growing intervals
of consecutive dimensions Nα (d) = d + k of width Θ(pt) for all Dp (p ≥ 5, even t ≥ 2, where
the Schur slope > 1.1153 p beats the Galois-trace slope ≈ 0.2247 p by > 4.96× uniformly) and
all even-degree (and positive-discriminant odd-degree) Gauss-period families, pinpointing the
Schur/Galois phase boundary (e.g., m = 4, p = 97). Fifth (Theorem 6.1), we prove strict Cauchy–
Schwarz separation over both bare multiplicity and bare Galois trace—including positive-density
Weyl-equidistribution window extensions on Dp for every non-Pell prime p ≥ 7 and 100%-density
extensions on every Pell prime p > 5 (p2 − 6s2 = 1, starting at p = 4801, while δCS (5) = 0
at p = 5), alongside unbalanced prime circulants—and certify 18 realizations across algebraic
degrees m ∈ {3, 4, 5, 6, 8} via an exact zero-float ordered number-field pivoted LDLT engine
over Q[y]/(f (y)) with full entry-by-entry reconstruction P GP T = LDLT . All core algebraic
obstructions and inequalities are formally verified in standalone Mathlib-free Lean 4.36.0 (29
theorems, -DwarningAsError=true, zero sorryAx, zero Lean.ofReduceBool), backed by a self-

1


auditing zero-float verifier (840 exact assertions, 0 floats, 0 true divisions) and 8/8 adversarial
pytest tests.

1

Introduction

A set of N lines through the origin in Rd spanned by unit vectors v1 , . . . , vN ∈ S d−1 is equiangular
with common angle arccos α (α ∈ (0, 1)) if |⟨vi , vj ⟩| = α for all i =
̸ j. Let Nα (d) denote the
d
maximum cardinality of such a family in R . Writing µ := 1 + 1/α > 2, so that α = 1/(µ − 1), a
system of N equiangular lines in Rd at cosine α exists if and only if there is a symmetric Seidel matrix
S ∈ {−1, 0, +1}N ×N (Sii = 0, Sij = ±1 for i ̸= j) whose shifted matrix A := IN +S ∈ {−1, +1}N ×N
(Aii = +1) satisfies
G := µIN − A = (µ − 1)IN − S ⪰ 0,

rank(G) ≤ d.

(1)

Equivalently, λmax (A) ≤ µ and, whenever N > d, µ occurs as an eigenvalue of A with multiplicity
at least the excess ℓ := N − d ≥ 1 [13, 12, 8].
The asymptotic behavior of Nα (d) as d → ∞ was resolved in landmark work by Balla, Dräxler,
Keevash, and Sudakov [2], Jiang and Polyanskii [10], Bukh and Cox [3], and Jiang, Tidor, Yao,
Zhang, and Zhao [11] (see also [1]). Specifically, JTYZZ [11] proved that if k is the minimum
number of vertices of a graph whose adjacency matrix has spectral radius λ = (1 − α)/(2α), then
k
Nα (d) = ⌊ k−1
(d−1)⌋ for all sufficiently large d ≥ d0 (α) (or d+o(d) if k = ∞). However, the JTYZZ
threshold d0 (α) relies on Ramsey-type and spectral-radius-limit arguments and is non-effective for
small and moderate dimensions; furthermore, by Neumann’s theorem [12], rational cosines 1/q (q
odd, algebraic degree m = 1) dominate the large-d regime, whereas exact determinations of Nα (d)
at irrational cosines α = 1/(µ − 1) with [Q(µ) : Q] = m ≥ 2 have remained remarkably scarce.
Recent progress on explicit finite-dimensional families includes Djaljapayan, Liao, and Yu [5],
who established linear-width consecutive-dimension intervals for rational cosines 1/q (k ∈ {7, 23})
and a single-dimension quadratic (m = 2) conference-matrix family, subsequently completed and
extended to consecutive intervals of quadratic cosines in [6] and given a five-line Galois-trace proof
√
over Q( p) for all non-square Paley conference matrices in [7]. Beyond degree m = 2, no general
theory of exact finite-dimensional realizations and matching upper bounds at arbitrary algebraic
degree m ≥ 3 has been available.
Main Contributions. This paper develops a complete, effective, Ramsey-free algebraic-spectral
theory of real equiangular lines at arbitrary algebraic degree m = [Q(µ) : Q] ≥ 2, organized around
five main theorems:
1. Master Cauchy–Schwarz Galois-Trace Obstruction and Forbidden-Gap Monotonicity (Theorem 2.1): For every real algebraic integer µ of degree m ≥ 2, we prove mℓ ≤ N (with equality
forcing (T1 , T2 ) = (m, mN ), characterizing symmetric conference matrices when m = 2) and,
whenever 1 ≤ mℓ < N ,
Fµ (N, d) := (N 2 − ℓT2 )(N − mℓ) − (N − ℓT1 )2 ≥ 0.
We prove the exact Galois-variance expansion, show strict dominance over both bare multiplicity and bare Galois trace, and pair it with the hereditary Forbidden-Gap Monotonicity
Principle: any single forbidden N0 ≥ d + 1 unconditionally forces Nα (d) ≤ N0 − 1 for every
finite d.
2. All-Prime Chebyshev–Cosecant Balanced Circulants Dp (Theorem 3.1): For every odd prime
p ≥ 5, the balanced interval circulant Dp = {±1, . . . , ±⌊p/4⌋} has exact non-trivial spectrum
{(−1)(u−1)/2 csc(uπ/(2p)) : u = 1, 3, . . . , p − 2}, unique global maximum µ1 = csc(π/(2p)),
minimal polynomial Qp (y) of exact degree m = (p − 1)/2 determined by Tp (x) − (−1)m =
(x − (−1)m )Pp (x)2 , and yields exact sharpness N1/(t csc(π/(2p))−1) (pt − 2) = pt for all odd
primes p ≥ 7 and t ≥ 1 (and p = 5, t ≥ 2, with exact icosahedron failure at (5, 1)).
2


3. Universal Arbitrary-Degree Gauss-Period Hierarchies (Theorem 4.1): For every even degree
m = 2r ≥ 4 and every prime p ≡ 1 (mod 2m) (infinitely many by Dirichlet’s theorem [4]), the
half-coset union D = C0 ∪ · · · ∪ Cr−1 has exact degree m, exact spectral inversion symmetry
(4)
µj + µj+r = 2 (making Q(1 + z) an even polynomial, e.g., Q17 (1 + z) = z 4 − 34z 2 + 17),
√
µmax > 1 + p, and exact all-t ≥ 1 sharpness N1/(tµmax −1) (pt − (p − 1)/m) = pt. For odd
degrees m = 2r + 1 ≥ 3, we derive the exact discriminant threshold k 2 < (m2 + 1)k + 2m + 1
and resolve the complete cubic Gauss-period triple p ∈ {13, 19, 31}.
4. Linear-Width Consecutive-Dimension Intervals via Schur-Complement Borders (Theorem 5.1):
Using the exact eigenvector z = 1n ⊗wt (wt = (+1, −1, . . . , +1, −1)T , t even), we prove that the
bordered Gram matrix Gt,u has rank nt−k+u for all 0 ≤ u ≤ uSchur (t) := ⌈µ(tµ−2)/(n−µ)⌉−1.
For every odd prime p ≥ 5 and even t ≥ 2, we prove analytically (and formally in Lean 4)
that uCS (p, t) < 12 pt − 1 < uSchur (p, t) and that the forbidden region [0, uCS ] is gap-free,
giving
p exact equality Nα (d) = d + 2 across linearly growing consecutive intervals of width
∼ ( 3/2 − 1)pt ≈ 0.2247 pt. For even-degree (and positive-discriminant odd-degree) Gaussperiod families we establish the matching linear-width interval u ∈ [0, min(uCS , uSchur )] and
identify the exact Schur/Galois phase boundary (e.g., m = 4: p ∈ {17, 41, 73, 89} Galoislimited vs. p = 97 Schur-limited at 0.956×).
5. Strict Cauchy–Schwarz Separation, Pell-Boundary Extensions, and Zero-Float Q[y]/(f (y))
LDLT Certification (Theorem 6.1): We prove that Fµ < 0 strictly separates from both
bare multiplicity and bare Galois trace on explicit unbalanced prime circulants (verified
with trivial stabilizer and µ1 > 2 on 50/90 primes 13 ≤ p < 500) and on the consecutivewindow boundary of Dp itself: for every odd prime p ≥ 7, a strictly positive asymptotic
density
of even t ≥ 2 satisfy u
√CS (p, t) = uGal (p, t) + 1—with exact Weyl density δCS (p) =
√
( 3T2 − 3T1 )2 /(6T2 ) → (5 − 2 6)/4 ≈ 2.53% whenever 3(p2 − 1)/2 ∈
/ □, and exact density 1
2
2
(100% of even t ≥ 2) at every Pell prime p >
√5 solving p − 6s = 1 (starting at p = 4801),
whereas δCS (5) = 0. On D7 (δCS (7) = (3 − 2 2)/2 ≈ 8.58%), this certifies Nα(D7 ,2) (14) = 16
via FCS = −41 < 0 where bare trace fails (288 ≤ 289). Finally, we implement an exact
zero-float ordered number-field pivoted LDLT engine over Q[y]/(f (y)) using Sturm real-root
isolation and full entry-by-entry reconstruction P GP T = LDLT , certifying 18 realizations
across algebraic degrees m ∈ {3, 4, 5, 6, 8}.
Honest Verification Scope. All mathematical proofs of Theorems 2.1–6.1 are completely
self-contained in this paper. Our companion verification artifact provides two independent
machine checks: (i) a standalone Mathlib-free Lean 4.36.0 library CyclotomicEquiangular
(29 theorems across four modules, compiled with -DwarningAsError=true, zero sorryAx,
zero Lean.ofReduceBool, zero custom axioms: 24/29 theorems use zero Classical.choice,
and the remaining 5/29 use only standard Lean core axioms [propext, Classical.choice,
Quot.sound]) formalizing the discrete Lagrange/Cauchy–Schwarz identity over integer lists
(List Int; the real-valued Cauchy–Schwarz step of Theorem 2.1 is proved analytically above),
Galois-variance expansion, Forbidden-Gap Monotonicity, all-prime Dp obstructions and Schur
dominance (uCS < pt/2 < uSchur ), all even-degree and odd-degree Gauss-period trace/discriminant
theorems (including (3, 31) at t = 8), Schur rank-1 quadratic bounds, Pell exceptions, and concrete
strict CS separations; Lean does not formalize cyclotomic Galois theory, transcendental Dirichlet
kernels, or Sturm’s theorem; (ii) a self-auditing pure-stdlib Python verifier scripts/verify
cyclotomic equiangular.py (840 exact assertions, 0 floating-point literals, 0 float() calls, 0
ast.Div operators) performing exact Chebyshev square-root extraction, Krylov minimal-polynomial
computation, matrix annihilation checks (A − c0 I)Q(A) = 0 in Zp×p , exact Sturm root isolation,
70-prime even-degree Gauss sweeps (p < 500), 50/90-prime unbalanced CS separation checks with
trivial-stabilizer certification (13 ≤ p < 500), and 18 full-matrix (0 ≤ i, j < N ) P GP T = LDLT
reconstructions over Q[y]/(f (y)), backed by 8/8 adversarial pytest tests.

3


2

The Master Cauchy–Schwarz Galois-Trace Obstruction

Theorem 2.1 (Master Cauchy–Schwarz Galois-Trace Inequality & Forbidden-Gap Monotonicity).
Let µ > 2 be a real algebraic integer of degree m = [Q(µ) : Q] ≥ 2 with monic minimal polynomial
fµ ∈ Z[x], Galois conjugates µ = µ(1) , . . . , µ(m) , and rational integer power traces
T1 := TrK/Q (µ) =

m
X

µ

(j)

2

∈ Z,

T2 := TrK/Q (µ ) =

j=1

m
X

(µ(j) )2 ∈ Z,

j=1

where K = Q(µ). Set α := 1/(µ − 1) ∈ (0, 1). Suppose there exist N equiangular lines in Rd at
common cosine α with positive excess ℓ := N − d ≥ 1. Then:
1. Total reality and multiplicity bound: µ is totally real, every conjugate satisfies µ(j) ≤ µ,
and mℓ ≤ N . Moreover, equality mℓ = N holds only if (T1 , T2 ) = (m, mN ); when m = 2, this
characterizes symmetric conference matrices S 2 = (N − 1)IN of order N = 2ℓ.
2. Master Cauchy–Schwarz inequality and Galois-variance expansion: Whenever
1 ≤ mℓ < N ,
Fµ (N, d) := (N 2 − ℓT2 )(N − mℓ) − (N − ℓT1 )2
= N 2 (N − 1 − mℓ) − ℓ(T2 − 2T1 )N + ℓ2 mT2 − T12


≥ 0,

(2)

P
where the Galois variance Var(µ) := mT2 − T12 = 1≤i<j≤m (µ(i) − µ(j) )2 is strictly positive.
Equality Fµ (N, d) = 0 holds if and only if all r = N − mℓ non-conjugate eigenvalues of
A = IN + S are equal to the integer λ0 = (N − ℓT1 )/(N − mℓ).
3. Strict dominance: Whenever 1 ≤ mℓ < N , the condition Fµ (N, d) ≥ 0 implies the bare
Galois-trace bound ℓT2 ≤ N 2 , and strictly forbids every pair (N, d) with ℓT2 = N 2 and N =
̸ ℓT1
2
(as well as an open band with ℓT2 < N ).
4. Forbidden-Gap Monotonicity Principle: If there exists any integer N0 ≥ d + 1 whose
excess ℓ0 = N0 − d violates (1) or (2)—namely, mℓ0 > N0 , or mℓ0 = N0 with (T1 , T2 ) ̸=
(m, mN0 ), or mℓ0 < N0 with Fµ (N0 , d) < 0—then unconditionally
Nα (d) ≤ N0 − 1.
Proof. Let S be the Seidel
and
= IN + S ∈ {−1, +1}N ×N , so that A is real
PN matrix of the N lines
PA
N
2
symmetric, Tr(A) = i=1 Aii = N , and Tr(A ) = i,j=1 A2ij = N 2 . By (1), λmax (A) ≤ µ and µ is
an eigenvalue of A of multiplicity at least ℓ = N −d ≥ 1. Let PA (x) = det(xIN −A) ∈ Z[x]. Because
fµ ∈ Z[x] is irreducible over Q and (x − µ)ℓ | PA (x) in R[x], Gauss’s lemma implies fµ (x)ℓ | PA (x)
in Z[x].
Since A is real symmetric, all roots of PA (x) are real and bounded above by µ; hence every
conjugate µ(j) is real with µ(j) ≤ µ, and comparing degrees gives mℓ = deg(fµℓ ) ≤ deg(PA ) = N .
Write PA (x) = fµ (x)ℓ R(x) with R(x) ∈ Z[x] monic of degree r := N −mℓ ≥ 0, and let λ1 , . . . , λr ∈ R
be the roots of R counted with multiplicity. Comparing the traces of A and A2 yields
r
X

r
X

λi = N − ℓT1 ,

i=1

λ2i = N 2 − ℓT2 .

(3)

i=1

If r = 0 (mℓ = N ), both sums in (3) vanish, so N = ℓT1 and N 2 = ℓT2 ; dividing by ℓ ≥
1 gives T1 = N/ℓ = m and T2 = N 2 /ℓ = mN . When m = 2, the minimal polynomial is
x2 − 2x + (1 − (N − 1)) = (x − 1)2 − (N − 1), so S = A − IN has minimal polynomial x2 − (N − 1),
i.e., S 2 = (N − 1)IN , characterizing symmetric conference matrices of order N = 2ℓ.

4


P
P
If r = N − mℓ ≥ 1, the real Cauchy–Schwarz inequality ( ri=1 λi )2 ≤ r ri=1 λ2i together
with (3) yields (N − ℓT1 )2 ≤ (N − mℓ)(N 2 − ℓT2 ), which is (2). Expanding both products gives
the polynomial identity
(N 2 − ℓT2 )(N − mℓ) − (N − ℓT1 )2 = N 2 (N − 1 − mℓ) − ℓ(T2 − 2T1 )N + ℓ2 (mT2 − T12 ),
P
and by Lagrange’s identity mT2 − T12 = 1≤i<j≤m (µ(i) − µ(j) )2 > 0 since fµ is separable of degree
m ≥ 2. Equality in Cauchy–Schwarz holds if and only if λ1 = · · · = λr = λ0 , in which case
R(x) = (x − λ0 )r ∈ Z[x] forces λ0 = (N − ℓT1 )/r ∈ Z.
For (3), if r = N − mℓ > 0 and N 2 − ℓT2 < 0, then (N 2 − ℓT2 )r < 0 ≤ (N − ℓT1 )2 , so
Fµ (N, d) < 0; if N 2 = ℓT2 and N ̸= ℓT1 , then Fµ (N, d) = −(N − ℓT1 )2 < 0.
For (4), the property “there exist N equiangular lines in Rd at cosine α” is downward-hereditary:
deleting any N − N0 lines from an N -line configuration yields an N0 -line configuration in the same
Rd at the same cosine α. Therefore, if N0 is forbidden by (1) or (2), no N ≥ N0 can exist, hence
Nα (d) ≤ N0 − 1.
Remark 2.1 (Role of Galois-Variance Positivity). Notice that in the quadratic-in-ℓ expansion (2), the
2
bare trace
√ bound ignores the T1 shift (N − ℓT1 ) . Whenever2 N0 sits near the bare trace boundary
N0 ≈ ℓT2 while N0 ̸= ℓT1 , the negative term −(N0 − ℓT1 ) pushes Fµ (N0 , d) strictly below zero.
This is the exact mechanism behind the strict Cauchy–Schwarz separations and consecutive-window
extensions in Theorem 6.1.

3

All-Prime Chebyshev–Cosecant Balanced Circulants

For any odd prime p ≥ 5, set m := (p − 1)/2, r := ⌊p/4⌋, and define the balanced symmetric interval
subset
Dp := {±1, ±2, . . . , ±r} ⊂ (Z/pZ) \ {0}.
Let Ap ∈ {−1, +1}p×p be the symmetric circulant matrix with (Ap )uv = +1 if (u − v) mod p ∈
{0} ∪ Dp and (Ap )uv = −1 otherwise.
Theorem 3.1 (All-Prime Chebyshev–Cosecant Circulant Theorem). Let p ≥ 5 be any odd prime,
m = (p − 1)/2, and c0 := (−1)m ∈ {±1}.
1. Exact Dirichlet–cosecant spectrum: The trivial eigenvalue of Ap on R1p is c0 = 4r −
p + 2 = (−1)m . On 1⊥
p , Ap has m distinct eigenvalues, each of multiplicity exactly 2, given
explicitly by

 

uπ
u ∈ {1, 3, 5, . . . , p − 2} .
(4)
{µ1 , . . . , µm } = (−1)(u−1)/2 csc
2p
In particular, the moduli |µ(u) | = csc(uπ/(2p)) are strictly decreasing in u, and µp := µ1 =
csc(π/(2p)) > 2p/π > 3 is the unique global maximum eigenvalue of Ap (strictly exceeding
|c0 | = 1 and all |µ(u) | for u ≥ 3).
2. Chebyshev minimal polynomial and Galois invariants: Let Tp (x) be the p-th Chebyshev
polynomial of the first kind. Then Tp (x) − c0 = (x − c0 )Pp (x)2 for a unique Pp ∈ Z[x]
of degree m with leading coefficient 2m and Pp (0) ∈ {±1}. Its unique monic reciprocal
Qp (y) = Pp (0) y m Pp (1/y) ∈ Z[y] is irreducible over Q with splitting field Q(µp ) = Q(ζp )+ of
exact degree m = (p − 1)/2, and satisfies
T1 (µp ) =

p − c0
,
2

T2 (µp ) =

5

p2 − 1
,
2

NQ(µp )/Q (µp ) = 2m .


3. Exact all-prime, all-t sharpness: For every odd prime p ≥ 7 and every integer t ≥ 1—and
for p = 5 and every integer t ≥ 2—the blow-up Ap ⊗ Jt achieves the exact maximum
N

1
t csc(π/(2p))−1

(pt − 2) = pt.

(5)

At the unique excluded boundary (p, t) = (5, 1), the obstruction vanishes identically via
(p − 5)(p + 1) = 0 and mℓ = 6 = N0 , matching the icosahedron N1/√5 (3) = 6 > 5.
Proof. Since p is an odd prime, either p = 4r + 1 (m = 2r even, c0 = 4r − p + 2 = +1) or p = 4r + 3
(m = 2r + 1 odd, c0 = 4r − p + 2 = −1); in both cases c0 = (−1)m and 2r + 1 = (p + c0 )/2.
Proof of (1). The eigenvectors of the symmetric circulant Ap on 1⊥
p are the 2-dimensional real
spaces span{cos(2πjk/p), sin(2πjk/p)} for 1 ≤ j ≤ m, with eigenvalue
µj = 1 + 2

r
X
a=1

Using the root-of-unity sum 1 + 2
Dirichlet kernel identity
µj = 2 1 + 2

r
X
a=1


2πja
cos
p


−2

m
X


a=r+1

2πja
cos
p


.

Pm

a=1 cos(2πja/p) = 0 eliminates the second sum and yields the


2πja
cos
p

sin (2r+1)πj
p
= 2
πj 
sin p

!


c0 πj 
sin πj
2 + 2p
= 2
.

sin πj
p

(j−1)/2 cos θ and sin( πj ) = 2 sin( πj ) cos( πj ), so
If j is odd (1 ≤ j ≤ m), sin( πj
2 + θ) = (−1)
p
2p
2p
(j−1)/2

µj = (−1)


πj
csc
2p


.

j/2 sin θ, so
If j is even (2 ≤ j ≤ m), sin( πj
2 + θ) = (−1)
 
 
πj
uπ
j/2
(u−1)/2
µj = (−1) c0 sec
= (−1)
csc
,
2p
2p

u := p − j,

because u = p − j is odd in (m, p − 2] and (−1)(p−1−j)/2 = (−1)m (−1)j/2 = c0 (−1)j/2 . As j
runs over {1, . . . , m}, the odd indices j cover {1, 3, . . . } ∩ [1, m] and p − j (for even j) covers
(p−2)π
π
{1, 3, . . . } ∩ (m, p − 2], establishing (4). Since 0 < 2p
< 3π
< π2 and csc is strictly
2p < · · · <
2p
decreasing on (0, π/2) with csc(θ) > 1, all m moduli |µ(u) | are strictly decreasing and > 1 = |c0 |,
and µp = µ1 = + csc(π/(2p)) > 2p/π (since sin θ < θ for θ > 0) is the unique global maximum.
Proof of (2). For each odd u ∈ {1, 3, . . . , p − 2}, set xu := 1/µ(u) = (−1)(u−1)/2 sin(uπ/(2p)) =
cos(θu ) with θu := π2 − (−1)(u−1)/2 uπ
2p ∈ (0, π). Then
pθu =


p − (−1)(u−1)/2 u π
.
2

Checking modulo 4 in all four residue classes of (p, u) ∈ {1, 3}2 : when p ≡ 1 (mod 4) (c0 = +1),
p − (−1)(u−1)/2 u ≡ 0 (mod 4); when p ≡ 3 (mod 4) (c0 = −1), p − (−1)(u−1)/2 u ≡ 2 (mod 4).
Hence in every case Tp (xu ) = cos(pθu ) = c0 and sin(pθu ) = 0, so Tp′ (xu ) = p sin(pθu )/ sin(θu ) = 0.
Because the m points xu are distinct and lie in (−1, 1) while Tp (c0 ) = c0 has multiplicity 1,
comparing degrees (1 + 2m = p) and leading coefficients (2p−1 = 22m ) yields
Y
Tp (x) − c0 = (x − c0 )Pp (x)2 ,
Pp (x) = 2m (x − xu ).
u

Since (Tp (x)−c0 )/(x−c0 ) ∈ Z[x] is primitive (indeed Tp (x) ∈ Z[x] has constant term 0 and coefficient
of x equal to (−1)m p, so (Tp (x)−c0 )/(x−c0 ) has constant term 1) and Pp (x)2 ∈ Z[x] with Pp ∈ Q[x]
6


(by Galois invariance of {xu }), Gauss’s lemma forces Pp ∈ Z[x]. Evaluating at x = 0 givesQ
Pp (0)2 = 1,
hence Pp (0) ∈ {±1}. Therefore the unique monic reciprocal Qp (y) = Pp (0) y m Pp (1/y) = u (y−µ(u) )
m
lies in Z[y] with constant term Pp (0)2m = ±2m , proving
Pr | N(µp )| = 2 .
For irreducibility over Q, notice µ1 = 2 + 4 a=1 cos(2πa/p) ∈ Q(ζp )+ . Since p is prime,
Gal(Q(ζp )+ /Q) ∼
= (Z/pZ)× /{±1} has order m and acts via σj (cos(2πa/p)) = cos(2πja/p), hence
σj (µ1 ) = µj for 1 ≤ j ≤ m [14]. Since the m values µ1 , . . . , µm are pairwise distinct by (1), the
Galois orbit of µ1 has exact size m = [Q(ζp )+ : Q], proving Q(µp ) = Q(ζp )+ and irreducibility of
Qp over Q. Finally, Tr(Ap ) = p = c0 + 2T1 (µp ) and Tr(A2p ) = p2 = c20 + 2T2 (µp ) = 1 + 2T2 (µp )
immediately yield T1 = (p − c0 )/2 and T2 = (p2 − 1)/2.
(t)
Proof of (3). For any t ≥ 1, the blow-up Ap := Ap ⊗ Jt is symmetric with ±1 entries, diagonal
+1, and eigenvalues {tµ1 , . . . , tµm } (each of multiplicity 2), tc0 (multiplicity 1), and 0 (multiplicity
p(t − 1)). Because tµp > max(tc0 , 0) and tµp > 2, the matrix G0 = tµp Ipt − Ap ⊗ Jt is positive
semidefinite of exact rank pt − 2, proving the lower bound Nα (pt − 2) ≥ pt at α = 1/(tµp − 1).
For the matching upper bound, we apply Theorem 2.1(4) with N0 = pt + 1, d = pt − 2, excess
ℓ0 = 3, and scaled traces T1 (tµp ) = t(p − c0 )/2, T2 (tµp ) = t2 (p2 − 1)/2:
 Case t = 1, p ≥ 7: mℓ0 = 3(p − 1)/2 > p + 1 = N0 ⇐⇒ p > 5, so N0 = p + 1 is forbidden by
Theorem 2.1(1).
 Case t ≥ 2, p ≥ 5: Here 3m = 3(p − 1)/2 < pt + 1 = N0 , and

2 3T2 (tµp ) − N02 = 3t2 (p2 − 1) − 2(pt + 1)2 = (p2 − 3)t2 − 4pt − 2.

For t ≥ 2 and p ≥ 5, (p2 − 3)t ≥ 2(p2 − 3) > 4p + 2 (as 2p2 − 4p − 8 ≥ 22 > 0), so
(p2 −3)t2 > (4p+2)t > 4pt+2. Thus N02 < 3T2 (tµp ), hence Ftµp (N0 , d) < 0 by Theorem 2.1(3),
forbidding N0 = pt + 1.
2
At (p, t) = (5, 1), m = 2, N0 = 6 = mℓ0 , T1 = 2 = m, T2 = 12 = mN
0 , and (p − 3) − 4p − 2 =
√
(p − 5)(p + 1) = 0, matching the 6-line icosahedron in R3 at α = 1/ 5.

Remark 3.1 (Sharpness of Primality). When n is an odd composite integer, Tn (x) − c0 = (x −
c0 )Pn (x)2 still holds, but Qn (y) becomes reducible because | Gal(Q(ζn )+ /Q)| = φ(n)/2 < (n − 1)/2.
For example, at n = 9, Q9 (y) = y 4 − 4y 3 − 12y 2 + 8y + 16 = (y + 2)(y 3 − 6y 2 + 8) drops from
degree 4 to cubic (verified in our adversarial pytest suite).

4

Universal Arbitrary-Degree Gauss-Period Hierarchies

While Dp realizes excess k = 2 at degree m = (p − 1)/2, subfields of Q(ζp )+ yield arbitrary excess
k = (p − 1)/m in every even degree m = 2r ≥ 4 (for infinitely many primes p per degree!) and in
explicitly classified odd degrees m ≥ 3.
Let m ≥ 3 and let p ≡ 1 (mod 2m) be a prime. Fix a primitive root g ∈ F×
p , and let
:=
H := ⟨g m ⟩ ≤ F×
be
the
unique
subgroup
of
index
m
and
even
order
k
(p
−
1)/m.
Since
k is even,
p
(p−1)/2
m
k/2
c
−1 = g P = (g )
∈ H, so each coset Cc := g H (0 ≤ c ≤ m − 1) is symmetric (−Cc = Cc ).
Let ηc := a∈Cc ζpa ∈ R be the c-th Gauss period in the fixed subfield K = Q(ζp )H ⊂ Q(ζp )+ of
degree [K : Q] = m, and let D := C0 ∪ C1 ∪ · · · ∪ Cs−1 (s := ⌊m/2⌋) with symmetric circulant
AD ∈ {−1, +1}p×p ((AD )uv = +1 ⇐⇒ (u − v) mod p ∈ {0} ∪ D).
Theorem 4.1 (Universal Even-Degree and Odd-Degree Gauss-Period Hierarchies). With the
notation above:
1. Exact degree m for every m ≥ 3: The trivial eigenvalue of AD is c0 = 1 + (2s − m)k.
On 1⊥
p , AD has m pairwise distinct real eigenvalues µ0 (D), . . . , µm−1 (D), each of multiplicity
exactly k = (p − 1)/m, forming a single Gal(K/Q)-orbit with Q(µj (D)) = K and irreducible
minimal polynomial of exact degree m. Their traces are
T1 = 2(m − s),
7

T2 =

p2 − c20
.
k


2. Universal even-degree hierarchy (m = 2r ≥ 4, all p ≡ 1 (mod 2m), all t ≥ 1): When
m = 2r ≥ 4 is even (s = r), Dc = g r D is a multiplicative shift of D, yielding exact spectral
reflection symmetry µj (D)+µj+r (D) = 2 for all j (equivalently, Q(1+z) is an even polynomial
in z), c0 = +1, T1 = m, T2 = m(p + 1), and strict lower bound
√
µmax (D) > 1 + p > 2.
Consequently, for every even degree m = 2r ≥ 4, every prime p ≡ 1 (mod 2m) (infinitely
many by Dirichlet’s theorem), and every integer t ≥ 1,


p−1
N
pt −
= pt.
(6)
1
tµmax (D)−1
m
3. Odd-degree discriminant dichotomy (m = 2r + 1 ≥ 3): When m = 2r + 1 ≥ 3 is odd
(s = r), c0 = 1 − k, T1 = m + 1, and the trace-obstruction discriminant satisfies the exact
identity
∆(m, k) := (k + 1)T2 − p2 = −k 2 + (m2 + 1)k + 2m + 1.
(7)
In particular, ∆(m, k) > 0 holds for only finitely many primes per fixed odd degree m. For cubic
degree m = 3, the complete list of primes with even k ≥ 4 and ∆(3, k) > 0 is p ∈ {13, 19, 31}
(k ∈ {4, 6, 10}); for p = 13 (Q(y) = y 3 −4y 2 −12y +40) and p = 19 (Q(y) = y 3 −4y 2 −20y −8),
(6) holds for all t ≥ 1, while for p = 31 (Q(y) = y 3 − 4y 2 − 36y + 16) it holds at t = 1 and
for all t ≥ 8 (with strict Cauchy–Schwarz separation F8µ (249, 238) = −25 < 0 at t = 8 where
bare trace fails by +49).
Proof. Proof of (1). Since |D| = sk and |Dc | = (m − s)k, c0 = 1 + sk − (m − s)k = 1 + (2s − m)k.
For x ∈ Cj , the additive character χx (a) = ζpxa gives the eigenvalue
µj (D) = 1 +

s−1
X
c=0

ηj+c −

m−1
X

ηj+c = 2 + 2

c=s

s−1
X

ηj+c

c=0

Pm−1
P
x
∼
ηc = p−1
(indices mod m), using c=0
x=1 ζp = −1. The generator σ ∈ Gal(K/Q) = Z/mZ defined
g
by σ(ζp ) = ζp acts cyclically by σ(ηc ) = ηc+1 , hence σ(µj (D)) = µj+1 (D). Because {ζp , . . . , ζpp−1 } is
a Q-basis of Q(ζp ), the m disjoint sums η0 , . . . , ηm−1 are Q-linearly independent (forming a normal
Q-basis of K). Hence σ h (µ0 (D)) = µ0 (D) implies {h, h + 1, . . . , h + s − 1} ≡ {0, 1, . . . , s − 1}
(mod m); since 1 ≤ s ≤ m − 1, this contiguous interval has trivial stabilizer h ≡ 0 (mod m).
Therefore µ0 (D),
. . . , µm−1 (D) are pairwise distinct, each occurring with multiplicity |Cj | = k,
Qm−1
and Q(y) = j=0 (y − µj (D)) ∈ Z[y] is irreducible of exact degree m. Trace conservation
Tr(AD ) = p = c0 + kT1 and Tr(A2D ) = p2 = c20 + kT2 yields T1 = (p − c0 )/k = 2(m − s) and
T2 = (p2 − c20 )/k.
Proof of (2). When m = 2r ≥ 4 and s = r, c0 = 1, T1 = m, and T2 = (p2 − 1)/k = m(p + 1).
Furthermore,
2r−1
X
µj (D) + µj+r (D) = 4 + 2
ηj+c = 4 − 2 = 2,
c=0

so (µj (D) − 1) = −(µj+r (D) − 1) and Q(1 + z) contains only even powers of z. Summing squares
gives
m−1
X
(µj (D) − 1)2 = T2 − 2T1 + m = m(p + 1) − 2m + m = mp.
j=0

If (µj (D) − 1)2 ≤ p held for all j, then equality (µj (D) − 1)2 = p would hold for every j, forcing

√
µj (D) ∈ {1 ± p} (at most 2 distinct values), contradicting that AD has m ≥ 4 distinct eigenvalues
√
on 1⊥
p, and by the reflection symmetry µj+r (D) − 1 = −(µj (D) − 1)
p . Hence maxj |µj (D) − 1| >
√
we obtain µmax (D) > 1 + p > 2 > c0 = 1.
Thus G0 = tµmax (D)Ipt − AD ⊗ Jt is PSD of exact rank pt − k, giving Nα (pt − k) ≥ pt. For the
upper bound, set N0 = pt + 1 and ℓ0 = k + 1:
8


 At t = 1: mℓ0 = m(k + 1) = p − 1 + m ≥ p + 3 > p + 1 = N0 , forbidden by Theorem 2.1(1).
 For all t ≥ 1: ℓ0 T2 (tµmax ) = (k + 1)m(p + 1)t2 = (p + m − 1)(p + 1)t2 = (p2 + mp + m − 1)t2 ,
so
ℓ0 T2 (tµmax ) − N02 = (mp + m − 1)t2 − 2pt − 1 ≥ (4p + 3)t2 − 2pt − 1 > 0,

forbidding N0 = pt + 1 whenever mℓ0 < N0 (which holds for all t ≥ 2) by Theorem 2.1(3)–(4).

Proof of (3). Substituting p = mk + 1 and kT2 = p2 − (k − 1)2 into k (k + 1)T2 − p2 =
p2 − (k + 1)(k − 1)2 and expanding gives (7). For m = 3, ∆(3, k) = −k 2 + 10k + 7 > 0 for
even k ≥ 4 holds if and only if k ∈ {4, 6, 8, 10}, where p = 3k + 1 is prime precisely for p ∈
{13, 19, 31} (k = 8 gives 25 = 52 ). For all three primes, t = 1 is forbidden by multiplicity
3(k + 1) = p + 2 > p + 1; for p = 13 (T2 = 40), 5 · 40t2 − (13t + 1)2 = 31t2 − 26t − 1 > 0 for
all t ≥ 1; for p = 19 (T2 = 56), 7 · 56t2 − (19t + 1)2 = 31t2 − 38t − 1 > 0 for all t ≥ 2; for
p = 31 (T1 = 4, T2 = 88), 11 · 88t2 − (31t + 1)2 = 7t2 − 62t − 1 > 0 for all t ≥ 9, while at t = 8
(N0 = 249, ℓ0 = 11, T1 (8µ) = 32, T2 (8µ) = 5632), bare trace fails (2492 − 11 · 5632 = +49 > 0) yet
F8µ (249, 238) = 49 · (249 − 33) − (249 − 352)2 = 10584 − 10609 = −25 < 0 (formally verified in
Lean 4 as gauss odd cubic p31 t8 cs separation), establishing sharpness at t = 1 and all t ≥ 8.
Explicit computation verifies µmax > 2 > c0 in all three cases (µmax ≈ 4.754, 7.014, 8.168).
Remark 4.1 (Choice of Primitive Root g and Explicit Biquadratic Closed Form at (m, p) = (4, 17)).
While the sharpness identity (6) holds for every primitive root g ∈ F×
p , for m ≥ 8 the contiguous
union D = C0 ∪ · · · ∪ Cr−1 and the value of µmax (D) depend on the choice of g (for example,
at (m, p) = (8, 17), the least primitive root g = 3 yields µmax ≈ 8.058, whereas g = 5 yields
µmax ≈ 7.068); Table 1 records the least primitive root g used in each row. For m = 4, p = 17, k = 4
(4)
(g = 3), the minimal polynomial is Q17 (y) = y 4 − 4y 3 − 28y 2 + 64y − 16. Under the shift y = 1 + z,
the reflection symmetry of Theorem 4.1(2) manifests as the exact biquadratic identity
q
√
(4)
Q17 (1 + z) = z 4 − 34z 2 + 17,
µmax (17, 4) = 1 + 17 + 4 17 ≈ 6.78726,
formally verified in Lean 4 (canonical minpoly newton invariants).

5

Linear-Width Consecutive-Dimension Intervals via Schur Borders

To upgrade single-dimension sharpness Nα (nt − k) = nt to entire consecutive intervals of dimensions
Nα (d) = d + k, we attach an explicit u × u border to the even-order blow-up G0 = tµInt − A ⊗ Jt
(t ≥ 2 even).
Theorem 5.1 (Schur-Complement Border Intervals and All-Prime Linear-Width Exactness).
Let A ∈ {−1, +1}n×n be symmetric with diagonal +1, A1n = c0 1n , and maximum eigenvalue
µ = λmax (A) > max(c0 , 2) of multiplicity k ≥ 1 and algebraic degree m ≥ 2. Let t ≥ 2 be even
and u ≥ 0. Set wt := (+1, −1, . . . , +1, −1)T ∈ {±1}t , z := 1n ⊗ wt ∈ {±1}nt , and define the
(nt + u) × (nt + u) symmetric matrix


tµInt − A ⊗ Jt
z1Tu
Gt,u :=
.
(8)
1u z T
(tµ − 2)Iu + Ju
1. Exact Schur complement and lower bound: The vector z is an exact eigenvector of
G0 = tµInt − A ⊗ Jt with eigenvalue tµ > 0, and the generalized Schur complement of G0 in
Gt,u is


n
SSchur = (tµ − 2)Iu −
− 1 Ju .
µ

9


Whenever 0 ≤ u ≤ uSchur (t) :=

 µ(tµ−2) 
n−µ

− 1 (equivalently u < µ(tµ−2)
n−µ ; note that uSchur (t) =

µ5 (tµ5 −2)
∈
/ Z), Gt,u ⪰ 0 with
⌊ µ(tµ−2)
n−µ ⌋ whenever m ≥ 3, and also for D5 at m = 2 since
5−µ5
exact rank nt − k + u, yielding

N

1
tµ−1

(nt − k + u) ≥ nt + u

∀ u ∈ [0, uSchur (t)].

2. Contiguity and all-prime Dp consecutive-dimension intervals: For any seed A of
degree m ≥ 2 and excess k ≥ 1 with m(k + 1) < nt + 1 and Ftµ (nt + 1, nt − k) < 0, the
cubic polynomial g(N ) := Ftµ (N, N − (k + 1)) has a unique root N ∗ > m(k + 1), so the
Cauchy–Schwarz forbidden set {u ≥ 0 : Ftµ (nt + u + 1, nt − k + u) < 0} is a gap-free integer
interval [0, uCS (t)] with uCS (t) := ⌈N ∗ ⌉ − nt − 2. In particular, for every odd prime p ≥ 5
and every even integer t ≥ 2,
1
pt − 1 < uSchur (p, t),
2
p
p
where uGal (p, t) = ⌈t 3(p2 − 1)/2⌉ − pt − 2 ∼ ( 3/2 − 1)pt ≈ 0.2247 pt. Consequently,
unconditionally with zero Ramsey constants,


N
(d) = d + 2
∀ d ∈ pt − 2, pt − 2 + uCS (p, t) .
(9)
1
uGal (p, t) ≤ uCS (p, t) <

t csc(π/(2p))−1

3. Gauss-period consecutive intervals and Schur/Galois phase boundary: For every
even m = 2r ≥ 4, prime p ≡ 1 (mod 2m), and even t ≥ 2—and likewise for every odd-degree
Gauss-period family with ∆(m, k) > 0 at any even t satisfying Ftµmax (pt + 1, pt − k) < 0 (such
as (m, p) ∈ {(3, 13), (3, 19)} for all even t ≥ 2, and (3, 31) for all even t ≥ 8)—
N

1
tµmax (D)−1

(d) = d +

p−1
m


∀ d ∈ pt − k, pt − k + min uCS (t), uSchur (t) ,

p

µ2max
an interval of linear width Θ(t) governed by min p−µ
, (k + 1)T2 − p t. Unlike Dp (where
max
the Schur/Galois slope ratio exceeds 4.96× for all p ≥ 5), even-degree Gauss-period families
exhibit a sharp phase transition between Galois-limited regimes (e.g., m = 4, p ∈ {17, 41, 73, 89}
with ratios 2.29×, 1.33×, 1.39×, 1.27×) and Schur-limited regimes (first occurring at m =
4, p = 97 with ratio 0.956×, and m = 6, p = 37 with ratio 0.967×).
Proof. Proof of (1). Since t is even, Jt wt = 0t , hence (A ⊗ Jt )z = (A1n ) ⊗ (Jt wt ) = 0nt and
−1
G0 z = tµz. Therefore z ∈ im(G0 ) with Moore–Penrose pseudoinverse action G+
0 z = (tµ) z and
2
T
∥z∥2 = nt. Setting B = z1u , we have im(B) ⊆ im(G0 ) and


nt
n
T +
SSchur = (tµ − 2)Iu + Ju − B G0 B = (tµ − 2)Iu + Ju − Ju = (tµ − 2)Iu −
− 1 Ju .
tµ
µ
Note that Gt,u has diagonal tµ − 1 and off-diagonal entries in {±1}. The eigenvalues of SSchur are
tµ − 2 > 0 (multiplicity u − 1) and (tµ − 2) − u(n/µ − 1) (multiplicity 1, along 1u ). Thus SSchur ≻ 0 if
and only if u(n−µ) < µ(tµ−2); notice that equality u(n−µ) = µ(tµ−2) is a quadratic equation in µ
and is therefore impossible whenever m = [Q(µ) : Q] ≥ 3. By the generalized Schur-complement PSD
and rank-additivity theorem [9], Gt,u ⪰ 0 and rank(Gt,u ) = rank(G0 ) + rank(SSchur ) = nt − k + u.
Proof of (2). First, for any seed of degree m ≥ 2 and excess k ≥ 1 with ℓ0 := k + 1,
mℓ0 < nt + 1, and Ftµ (nt + 1, nt − k) < 0, consider the monic cubic g(N ) := Ftµ (N, N − ℓ0 ) =
(N 2 − ℓ0 T2 )(N − mℓ0 ) − (N − ℓ0 T1 )2 (writing Tj = Tj (tµ)). We have limN →−∞ g(N ) = −∞,
g(0) = ℓ20 Var(tµ) > 0, g(mℓ0 ) = −(mℓ0 − ℓ0 T1 )2 ≤ 0, g(nt + 1) < 0 (by hypothesis, with
nt + 1 > mℓ0 ), and limN →+∞ g(N ) = +∞. By the intermediate value theorem, g has at least one
real root in (−∞, 0), at least one real root in (0, mℓ0 ] (changing sign from + to − across (0, mℓ0 ]
into nt + 1), and at least one real root in (nt + 1, +∞). Since a cubic has at most three real roots, all
10


three roots are simple and the root N ∗ ∈ (nt + 1, +∞) is unique; hence g(N ) < 0 holds throughout
[nt + 1, N ∗ ), proving that {u ≥ 0 : g(nt + u + 1) < 0} is the gap-free integer interval [0, uCS (t)].
Next, for Dp we prove uCS (p, t) < 12 pt − 1 < uSchur (p, t) for all p ≥ 5 and even t ≥ 2 in two
elementary steps (both formally verified in Lean 4 as dp cs upper bound lt three halves pt and
dp schur dominates half pt): First, let N0 ≥ 32 pt. Since t ≥ 2 and p ≥ 5, we have N0 ≥ 15,
2(N0 − 3m) = 2N0 − 3(p − 1) > N0 , and 4N02 ≥ 9p2 t2 > 9(p2 − 1)t2 = 18T2 (tµp ), giving
3(N02 − 3T2 ) > N02 . Moreover, 0 < 3T1 (tµp ) = 32 (p − c0 )t ≤ 95 pt < 2N0 , so (N0 − 3T1 )2 < N02 .
Multiplying yields


6 N02 − 3T2 N0 − 3m > N03 ≥ 15N02 > 6N02 > 6(N0 − 3T1 )2 ,
whence Ftµp (N0 , d) > 0. Thus every u ≤ uCS (p, t) satisfies pt + u + 1 < 23 pt, i.e., uCS (p, t) < 12 pt − 1.
63
Second, since µp = csc(π/(2p)) > π2 p > 100
p and µp < p, monotonicity of µ(tµ − 2)/(p − µ) in
µ ∈ (0, p) yields
µp (tµp − 2)
0.63 p(0.63 pt − 2)
3969
126
1
>
=
pt −
> pt
p − µp
0.37 p
3700
37
2
for all p ≥ 5, t ≥ 2 (as (3969/3700 − 1/2) · 10 = 5.727 > 3.406 = 126/37). Hence uCS (p, t) <
1
2 pt − 1 < uSchur (p, t), so the lower bound from (1) matches the upper bound from Theorem 2.1(4)
4
on the entire interval (9). Asymptotically, the Schur slope µ2p /(p − µp ) > π(π−2)
p ≈ 1.1153 p exceeds
p
the Galois slope ( 3/2 − 1)p ≈ 0.2247 p by a factor > 4.96× for every p ≥ 5.
Proof of (3). Immediate by combining (1) with Theorem 2.1(4) on [0, min(uCS (t), uSchur (t))].

6

Strict Cauchy–Schwarz Separation, Pell-Boundary Extensions,
and Exact Q[y]/(f (y)) LDLT Certification

Theorem 6.1 (Strict Cauchy–Schwarz Separation, Weyl Density, and Exact Number-Field LDLT ).
1. Positive-density Weyl window extension on Dp and Pell-prime exceptions: For
any odd prime p ≥ 7, the asymptotic Cauchy–Schwarz boundary shift over bare Galois trace
at ℓ = 3 is

2
s
2
√
3T2 − 3T1
1
3T12 
δCS (p) :=
=
1−
> 0,
(10)
6T2
2
T2
√

√

whereas δCS (5) = 0; as p → ∞, δCS (p) → 5−24 6 ≈ 0.025255 (with δCS (7) = 3−22 2 ≈
0.085786). For every odd prime p ≥ 7, a strictly positive asymptotic density of all even t ≥ 2
satisfy uCS (p, t) = uGal (p, t) + 1, strictly extending (9) beyond bare Galois trace:
 if 3(p2 − 1)/2 ∈
/ □ (i.e., p is not a prime solution of the Pell equation p2 − 6s2 = 1),
Weyl’s equidistribution theorem yields exact asymptotic density δCS (p) ∈ (0, 1);
√
 if p > 5 is a Pell prime solving p2 −6s2 = 1 (starting
at
p
=
4801,
where
√
√
√3T2 = 58802 ∈ Z
2
while 3T1 = 7200), Theorem 2.1(3) gives Ftµp (t 3T2 , t 3T2 −3) = −t ( 3T2 −3T1 ) < 0
for every even t ≥ 2 (density 1; e.g., −(1320t)2 < 0 at p = 4801).

In particular, for cubic D7 , uCS (7, t) = uGal (7, t) + 1 holds at t ∈ {2, 4, 6} (FCS =
−41, −96, −63), certifying the exact value
N

1
2 csc(π/14)−1

(14) = 16

at (t, u) = (2, 2), where both bare multiplicity (9 < 17) and bare Galois trace (288 ≤ 289) fail
to exclude N0 = 17.
11


2. Strict separation on unbalanced prime circulants: For any odd prime p ≥ 13 and
1 ≤ r ≤ ⌊p/4⌋, the symmetric interval circulant D
Pp,r = {±1, . . . , ±r} has exact algebraic
degree m = (p − 1)/2 and µmax (Dp,r ) ≥ µ1 = 2 + 4 ra=1 cos(2πa/p) > 2 > c0 . Across all 90
primes 13 ≤ p < 500, exactly 50 primes admit a pair (r, t) (t ∈ [2, 11]) where 3m < pt + 1
and 3T2 (tµ) ≤ (pt + 1)2 , yet Ftµ (pt + 1, pt − 2) < 0 (starting with p = 13, r = 1, t = 2:
3m = 18 < 27, 3T2 = 720 ≤ 729, FCS = −1008 < 0).
3. Exact zero-float ordered number-field LDLT certification: Over any simple real
algebraic extension K = Q[y]/(f (y)) equipped with a Sturm-certified positive isolating interval
(lo, hi) ⊂ Q for the largest real root µ of irreducible f ∈ Z[y], exact polynomial arithmetic in
Q[y]/(f (y)) combined with pure-rational interval bisection for sgn(a(µ)) executes symmetric
pivoted LDLT factorization with zero floating-point operations. This engine certifies 18 explicit
Gram realizations across algebraic degrees m ∈ {3, 4, 5, 6, 8} (including the CS-extended cubic
D7 at (t, u) = (2, 2), cubic Gauss periods p ∈ {13, 19}, quartic p = 17, quintic D11 at
(t, u) = (2, 3), sextic p = 13, and octic p = 17) with independent entry-by-entry exact
verification P GP T = LDLT .
√
Proof. Proof of (1). Write N0 = t 3T2 +δ+o(1) as t → ∞ (where T1 = (p−c0 )/2, T2 = (p2 −1)/2 are
the t = 1 traces of Dp ). Substituting into Ftµp (N0 , N0 −3) = (N02 −3t2 T2 )(N0 −3m)−(N0 −3tT1 )2 = 0
gives
p
p
 p

2
3T2 − 3T1 t2 + O(t).
2t 3T2 δ + O(1) t 3T2 + O(1) =
√
Dividing by 6T2 t2 yields the unique positive root shift δ = δCS (p) in (10). Observe that 3T2 −3T1 =
2
2
2
0 would imply 3T2 = 9T12 , i.e., 3(p
√ − 1)/2 = 9(p − c0 ) /4, or p − 6c0 p + 5 = 0, which holds
only at (p, c0 ) = (5, +1) (where 3T2 = 6 = 3T1 and δCS (5) = 0). For every odd prime p ≥ 7,
p2 − 6c0 p + 5 > 0, hence δCS (p) > 0.
Now 3T2 = 3(p2 − 1)/2 is a perfect square w2 if and only if 3p2 − 2w2 = 3, forcing
3 | w; writing
√
√
2
2
w = 3s gives the Pell equation p − 6s = 1, whose solutions satisfy (pn + sn √6) = (5 + 2 6)n
(p1 = 5, p2 = 49, p3 = 485, p4 = 4801 prime). Whenever 3(p2 − 1)/2 ∈
/ □, θ√:= 2 3T2 is irrational;
by Weyl’s equidistribution theorem [15],
√ the fractional parts {kθ} = {t 3T2 } for even t = 2k
are equidistributed in [0, 1), so 1 − {t 3T2 } < δCS (p) − ε yields uCS (p, t) = uGal (p, t) + 1 on a
set of√even t of exact asymptotic density δCS (p) > 0. Conversely, when p > 5 is a Pell prime
(w = 3T2 ∈ Z, note p ≡ 1 (mod 4) so c0 = +1 and 3T1 = 3(p − 1)/2 ̸= w since p2 − 6p + 5 > 0),
at N0 = wt = pt + uGal (p, t) + 2 we have N02 = 3t2 T2 while N0 − 3tT1 = t(w − 3T1 ) ̸= 0, so
Theorem 2.1(3) gives Ftµp (N0 , N0 − 3) = −t2 (w − 3T1 )2 < 0 for every even t ≥ 2 (density 1; e.g.,
2 < 0 at p = 4801).
w = 5880, 3T1 = 7200, F = −(1320t)
√
√
√
√
At p = 7, T1 = 4, T2 = 24, 3T2 = 6 2 ∈
/ Q, and δCS (7) = (6 2 − 12)2 /144 = (3 − 2 2)/2 ≈
0.0858. At t = 2, uGal = 1, N0 = 17, d = 14: 3m = 9 < 17 and 3T2 (2µ7 ) = 288 ≤ 289 = 172 , yet
F2µ7 (17, 14) = (289 − 288)(17 − 9) − (17 − 24)2 = 8 − 49 = −41 < 0. Pairing this with the exact
Q[y]/(Q7 (y)) LDLT certificate of rank 14 for G2,2 yields Nα(D7 ,2) (14) = 16.
+
Proof of (2) and (3). For any 1 ≤ r ≤ ⌊p/4⌋, since {cos(2πa/p)}m
a=1
Pris a Q-basis of Q(ζp ) , an
+
automorphism σj ∈ Gal(Q(ζp ) /Q) (j ∈ {1, . . . , m}) fixes µ1 = 2 + 4 a=1 cos(2πa/p) if and only
if jDp,r = Dp,r in F×
p . If 2 ≤ j ≤ m, then j · 1 ∈ Dp,r forces j ≤ r; setting h := ⌊r/j⌋ + 1 ≤ r yields
r < hj ≤ r +j ≤ 2r < p/2 < p−r, so hj mod p ∈
/ Dp,r , a contradiction. Thus the Galois stabilizer is
trivial and µ1 has exact degree m = (p−1)/2. Moreover, 0 < 2πa/p < π/2 for all 1 ≤ a ≤ r, so every
cosine term is strictly positive and µmax ≥ µ1 > 2 > c0 (for c0 < 0). Every unbalanced separation
case (including explicit trivial-stabilizer checks) and every exact LDLT factorization is verified
algebraically with zero floating-point operations by scripts/verify cyclotomic equiangular.py.
Because Sturm’s theorem certifies that f is square-free with a unique root µ in (lo, hi) ⊂ Q>0
and no roots in [hi, ∞), and a(µ) ̸= 0 whenever a ̸≡ 0 (mod f ) (by irreducibility of f ), purerational interval bisection on [l, h] ⊆ [lo, hi] is guaranteed to terminate with the exact sign of
a(µ) in finitely many steps. Whenever the resulting exact factors L (unit lower-triangular) and
D = diag(d1 , . . . , dd , 0, . . . , 0) satisfy di (µ) > 0 for 1 ≤ i ≤ d and P GP T = LDLT identically across

12


Table 1: Exact minimal polynomials, Galois traces, and asymptotic window-slope ratios for
Chebyshev–cosecant (Dp ) and Gauss-period subfield families (using the least primitive root g ∈ F×
p)
across algebraic degrees m = 2, 3, 4, 5, 6, 8.
Family

m

p

k

c0

T1

T2

Schur
Gal

Exact Minimal Polynomial Q(y)

D5
D7
D11
D13

2
3
5
6

5
7
11
13

2
2
2
2

+1
−1
−1
+1

2
4
6
6

12
24
60
84

5.94×
5.43×
5.14×
5.09×

y 2 − 2y − 4
y 3 − 4y 2 − 4y + 8
y 5 − 6y 4 − 12y 3 + 32y 2 + 16y − 32
y 6 − 6y 5 − 24y 4 + 32y 3 + 80y 2 − 32y − 64

Gauss (3, 13), g=2
Gauss (3, 19), g=2
Gauss (3, 31), g=3
Gauss (4, 17), g=3
Gauss (6, 13), g=2
Gauss (8, 17), g=3

3
3
3
4
6
8

13 4 −3
19 6 −5
31 10 −9
17 4 +1
13 2 +1
17 2 +1

4
4
4
4
6
8

40
56
88
72
84
144

2.40×
5.14×
25.9×
2.29×
2.15×
1.92×

y 3 − 4y 2 − 12y + 40
y 3 − 4y 2 − 20y − 8
y 3 − 4y 2 − 36y + 16
y 4 − 4y 3 − 28y 2 + 64y − 16
y 6 − 6y 5 − 24y 4 + 136y 3 + 80y 2 − 448y − 64
y 8 − 8y 7 − 40y 6 + 352y 5 − 32y 4 − 2368y 3 + 3904y 2 − 2048y + 256

Table 2: All 18 zero-float ordered number-field pivoted LDLT realizations certified over Q[y]/(f (y))
with exact Sturm root isolation and full entry-by-entry reconstruction P GP T = LDLT , spanning
algebraic degrees m ∈ {3, 4, 5, 6, 8}.
Certificate ID

Family

m

p

t

u

N

rank(G) = d

D7 t1 u0
D7 t2 u0
D7 t2 u1
D7 t2 u2 CS ext
Gauss m3 p13 t1 u0
Gauss m3 p13 t2 u0
Gauss m3 p13 t2 u1
Gauss m3 p19 t1 u0
Gauss m4 p17 t1 u0
Gauss m4 p17 t2 u0
Gauss m4 p17 t2 u1
D11 t1 u0
D11 t2 u0
D11 t2 u3
D13 t1 u0
Gauss m6 p13 t1 u0
D17 t1 u0
Gauss m8 p17 t1 u0

D7
D7
D7
D7
Gauss
Gauss
Gauss
Gauss
Gauss
Gauss
Gauss
D11
D11
D11
D13
Gauss
D17
Gauss

3
3
3
3
3
3
3
3
4
4
4
5
5
5
6
6
8
8

7
7
7
7
13
13
13
19
17
17
17
11
11
11
13
13
17
17

1
2
2
2
1
2
2
1
1
2
2
1
2
2
1
1
1
1

0
0
1
2
0
0
1
0
0
0
1
0
0
3
0
0
0
0

7
14
15
16
13
26
27
19
17
34
35
11
22
25
13
13
17
17

5
12
13
14
9
22
23
13
13
30
31
9
20
23
11
11
15
15

Exact Sharpness Status
Nα (5) = 7 (Thm. 3.1)
Nα (12) = 14 (Thm. 3.1)
Nα (13) = 15 (Thm. 5.1)
Nα (14) = 16 (FCS = −41, Thm. 6.1)
Nα (9) = 13 (Thm. 4.1)
Nα (22) = 26 (Thm. 4.1)
Nα (23) = 27 (Thm. 5.1)
Nα (13) = 19 (Thm. 4.1)
Nα (13) = 17 (Thm. 4.1)
Nα (30) = 34 (Thm. 4.1)
Nα (31) = 35 (Thm. 5.1)
Nα (9) = 11 (Thm. 3.1)
Nα (20) = 22 (Thm. 3.1)
Nα (23) = 25 (Thm. 5.1)
Nα (11) = 13 (Thm. 3.1)
Nα (11) = 13 (Thm. 4.1)
Nα (15) = 17 (Thm. 3.1)
Nα (15) = 17 (Thm. 4.1)

all N 2 entries in (Q[y]/(f (y)))N ×N , evaluating at y = µ yields an unconditional real PSD Gram
realization G ⪰ 0 of exact rank d.

7

Exact Computational Tables, Figure, and Formal Verification
Audit

Table 1 summarizes the exact algebraic invariants, minimal polynomials, and Schur/Galois slope
ratios across the principal Chebyshev–cosecant (Dp ) and Gauss-period families, while Table 2
records all 18 zero-float ordered number-field LDLT certificates verified with full P GP T = LDLT
reconstruction. Figure 1 visualizes the > 4.96× all-prime Schur/Galois margin on Dp , the strict
Cauchy–Schwarz separation at the D7 consecutive-window boundary, and the Schur/Galois phase
boundary across Gauss-period degrees m ∈ {3, 4, 6, 8}.

8

Open Problems

Three natural open directions emerge directly from our framework:
13


(a) All-Prime Dp: Schur vs. Galois Slopes

10
0

10

20

>0

30

(c) Gauss-Period Schur/Galois Ratio (* = LDL T)

Gal + 1)

1500

40

Odd prime p (algebraic degree m = (p − 1)/2)

Slope ratio slopeSchur/slopeGal

margin
(∀ p ≥ t ∈ 2 ℤ )
> 4.96 ×
5,

7

+1584

30
20

7

Strict CS separation (F < 0)
extends u → u + 1
(Weyl density δ (7) ≈ 8.58%)
CS

Gal

7

40

(b) Cubic D Boundary Ftμ (N
Master CS functional Ftμ (N0, d)

Window slope u(p, t)/t

50

Schur lower asymp. π(π4− 2) p ≈ 1.115 p
Exact Schur slope μ12/(p − μ1)
Lean-certified CS cap 12 p
Galois-trace slope √ 32 (p2 − 1) − p

Gal
CS

1000
+675

500
+160

0

-41

-96

-63

2

4

6

8

10

12

Even blow-up order t (at u = uGal(7, t) + 1)

5

Phase boundary uSchur = uGal

5.14x *

Schur-limited
phase (<1.0x)

4
3
2

2.40x *

2.29x *

2.15x *
1.33x 1.39x 1.27x

1
0

0.96x

1.92x *
0.97x

m=3 m=3 m=4 m=4 m=4 m=4 m=4 m=6 m=6 m=8
p = 13 p = 19 p = 17 p = 41 p = 73 p = 89 p = 97 p = 13 p = 37 p = 17

Gauss-period subfield family (m, p)

Figure 1: Three-panel geometric and spectral summary
of Theorems 3.1–6.1. (a) Exact Schurq
border slope µ21 /(p − µ1 ) vs. Galois-trace slope 32 (p2 − 1) − p and Lean-certified cap 12 p across
odd primes 5 ≤ p ≤ 47 (margin > 4.96× uniformly). (b) Master Cauchy–Schwarz functional
Ftµ7 (N0 , d) on the bare-trace boundary u = uGal (7, t) + 1 of cubic D7 , showing strict negative
separation (F = −41, −96, −63) at t = 2, 4, 6. (c) Schur/Galois slope ratios across Gauss-period
subfield families (m ∈ {3, 4, 6, 8}), highlighting the phase transition below 1.0× at (4, 97) and (6, 37)
and exact LDLT -certified realizations (∗).

1. Tightness beyond the Schur-limited phase boundary: At (m, p) = (4, 97) and (6, 37),
the rank-1 Schur border (8) terminates slightly below the Galois-trace horizon (0.956× and
0.967×). Can higher-rank orthogonal borders (built from multiple 1t -orthogonal sign vectors
in {±1}t for 4 | t) close the remaining gap up to uCS (t)?
2. Higher-moment Galois obstructions: Theorem 2.1 uses the first two moments Tr(A) = N
and Tr(A2 ) = N 2 . Because Tr(A3 ) counts signed triangles in the switching class of S, does
incorporating Tr(A3 ) or Tr(A4 ) together with Galois traces T3 , T4 sharpen uCS in small
dimensions?
3. Arbitrary abelian extensions and non-prime moduli: By Kronecker–Weber, every real
abelian number field lies inside some Q(ζn )+ . Extending Theorem 4.1 from prime conductors
p to composite square-free conductors n = p1 p2 via tensor products of Gauss-period circulants
may realize arbitrary finite abelian Galois groups as equiangular line spectra.

References
[1] Igor Balla. Equiangular lines via matrix projection. arXiv:2110.15842, 2021.
[2] Igor Balla, Felix Dräxler, Peter Keevash, and Benny Sudakov. Equiangular lines and spherical
codes in Euclidean space. Inventiones Mathematicae, 211(1):179–212, 2018.
[3] Boris Bukh and Christopher Cox. Nearly orthogonal vectors and small antipodal spherical
codes. Israel Journal of Mathematics, 238(1):359–388, 2020.
[4] P. G. L. Dirichlet. Beweis des Satzes, dass jede unbegrenzte arithmetische Progression, deren
erstes Glied und Differenz ganze Zahlen ohne gemeinschaftlichen Factor sind, unendlich viele
Primzahlen enthält. Abhandlungen der Königlich Preussischen Akademie der Wissenschaften,
pages 45–81, 1837.
[5] Djaljapayan, Liao, and Yu. Repeated-block constructions and fixed-angle equiangular lines.
arXiv:2611.34855v1, 2026.

14


[6] Lluis Eriksson. Complete classification of positive-slope relative-bound equiangular line families,
exact fixed-angle thresholds, and consecutive-dimension extensions. AIRR.SCIENCE, ARR2026-58TN0DDHG58SC8QX, 2026.
[7] Lluis Eriksson. Integral Smith normal forms, exact rational LDLT realizations, generalized
Hamming weights, and universal Seidel–Kronecker and Paley hierarchies for real equiangular
lines. AIRR.SCIENCE, ARR-2026-2PKV0NF5DW8MTVFF (v2), 2026.
[8] Gary Greaves, Jacobus H. Koolen, Akihiro Munemasa, and Ferenc Szöllősi. Equiangular lines
in Euclidean spaces. Journal of Combinatorial Theory, Series A, 138:208–235, 2016.
[9] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press,
Cambridge, 2nd edition, 2013.
[10] Zilin Jiang and Alexandr Polyanskii. Forbidden subgraphs for graphs of bounded spectral
radius, with applications to equiangular lines. Israel Journal of Mathematics, 236(1):393–421,
2020.
[11] Zilin Jiang, Jonathan Tidor, Yuan Yao, Shengtong Zhang, and Yufei Zhao. Equiangular lines
with a fixed angle. Annals of Mathematics, 194(3):729–743, 2021.
[12] P. W. H. Lemmens and J. J. Seidel. Equiangular lines. Journal of Algebra, 24(3):494–512,
1973.
[13] J. H. van Lint and J. J. Seidel. Equilateral point sets in elliptic geometry. Indagationes
Mathematicae, 28:335–348, 1966.
[14] Lawrence C. Washington. Introduction to Cyclotomic Fields, volume 83 of Graduate Texts in
Mathematics. Springer-Verlag, New York, 2nd edition, 1997.
[15] Hermann Weyl. Über die Gleichverteilung von Zahlen mod. Eins. Mathematische Annalen,
77(3):313–352, 1916.

15
