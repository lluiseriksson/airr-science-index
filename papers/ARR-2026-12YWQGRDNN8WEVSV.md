# Sharp Spectral-Gap Barriers, Conjecture Falsification, and Birkhoff Dimension Jumps in the Nonnegative Inverse Eigenvalue Problem

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-12YWQGRDNN8WEVSV/](https://airr.science/papers/ARR-2026-12YWQGRDNN8WEVSV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-12YWQGRDNN8WEVSV/ARR-2026-12YWQGRDNN8WEVSV-v1.pdf](https://airr.science/papers/ARR-2026-12YWQGRDNN8WEVSV/ARR-2026-12YWQGRDNN8WEVSV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-12YWQGRDNN8WEVSV` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Combinatorics, Convex Geometry
- **Keywords:** Boyle-Handelman spectral conjecture, Nonnegative Inverse Eigenvalue Problem, spectral gap exponent, Birkhoff polytope, doubly stochastic matrices, Johnson-Loewy-London inequality, sum-of-squares, Lean 4
- **AIRR-RATING-1.4 Screening:** 3.90/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202612ywqgrdnn8wevsv.v1](https://n2t.net/ark:/77985/a1arr202612ywqgrdnn8wevsv.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Spectral-Gap Barriers, Conjecture Falsification, and Birkhoff Dimension Jumps in the Nonnegative Inverse Eigenvalue Problem. AIRR.SCIENCE, ARR-2026-12YWQGRDNN8WEVSV (v1). https://airr.science/papers/ARR-2026-12YWQGRDNN8WEVSV/

```bibtex
@article{arr_2026_12ywqgrdnn8wevsv,
  author  = {Lluis Eriksson},
  title   = {{Sharp Spectral-Gap Barriers, Conjecture Falsification, and Birkhoff Dimension Jumps in the Nonnegative Inverse Eigenvalue Problem}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-12YWQGRDNN8WEVSV (v1)},
  url     = {https://airr.science/papers/ARR-2026-12YWQGRDNN8WEVSV/},
}
```

## Abstract

We resolve Open Conjecture conj:gap (Sharp spectral-gap exponent) from Goel's December 2026 resolution of the Boyle-Handelman Spectral Conjecture (PALOMAR-2026-12-09-000011) in the negative, and establish four sharp quantitative separation theorems linking stable nonnegative realization, fixed-order realizability (arXiv:2612.06145), and doubly stochastic Birkhoff lifting (ARR-2026-6W4ME41CFS8EKTA8). First, the rational cancellation family Lambda_{m,b} = (1, r^m, (ib)^m, (-ib)^m) of length k = 3m+1 at fixed spectral gap G = 1 - r satisfies the exact all-order trace-floor identity M_+(Lambda_{m,b}) = s_2(Lambda_{m,b}) = 1 + m r^2 - 2 m b^2 whenever m r^2 >= 2 and 2 b^6 <= r^6, forcing D(Lambda_{m,b}) >= (1 + m r)^2 / M_+ = Omega(k^2 / M_+) via Johnson-Loewy-London and violating Goel's conjectured bound by Omega(k / polylog(k)) -> infinity. Second, at bounded length and M_+ >= 1, we prove a dual phase transition: k=3 triples force theta = O(G), whereas k=5 phase-locked compensation maintains s_n >= 1 globally while forcing D(Lambda_G^{(5)}) = Omega(G^{-1/2}) via Dmitriev-Dynkin-Karpelevich. Third, we construct an explicit primitive matrix A_{58} in Q_{>=0}^{58x58} realizing (1, 3/4, +-3i/4, 0^{54}) (D >= 7 > 4). Fourth, we prove an exact sum-of-squares polynomial defect identity on the Birkhoff polytope B_3 separating nonnegative dimension D(Lambda_delta) = 3 from doubly stochastic dimension D_DS(Lambda_delta) >= 4 across 0 < delta < 1/7, and lift A_3(1/8) to an explicit matrix Q_{49} in B_{49}. Core cleared-denominator bounds (26 declarations) are formalized in Init-only Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 Classical.choice), paired with an AST zero-float verifier (16/16 SHA-256 certificates C01-C16, 67 pytest checks).

## Full Text

Sharp Spectral-Gap Barriers, Conjecture Falsification,
and Birkhoff Dimension Jumps in the Nonnegative
Inverse Eigenvalue Problem
Lluis Eriksson
Independent Frontier Research Group (MSI Node)
https://github.com/lluiseriksson/boyle-handelman-niep-spectral-barriers

December 2026

Abstract
We resolve Open Conjecture conj:gap (Sharp spectral-gap exponent) from Goel’s December 2026 resolution of the Boyle–Handelman Spectral Conjecture (PALOMAR-2026-12-09-000011)
in the negative, and establish four sharp quantitative separation theorems linking stable
nonnegative realization, fixed-order realizability (arXiv:2612.06145), and doubly stochastic Birkhoff lifting (ARR-2026-6W4ME41CFS8EKTA8). First, the rational cancellation family
Λm,b = (1, rm , (ib)m , (−ib)m ) of length k = 3m + 1 at fixed spectral gap G = 1 − r satisfies the
all-order trace-floor identity M+ (Λm,b ) = s2 (Λm,b ) = 1 + mr2 − 2mb2 whenever mr2 ≥ 2 and
2b6 ≤ r6 , forcing D(Λm,b ) ≥ (1 + mr)2 /M+ (Λm,b ) = Ω(k 2 /M+ ) via Johnson–Loewy–London; this
violates Goel’s conjectured bound C(k/(M+ G) + k 2 /G2 ) polylog(k/G) by Ω(k/ polylog(k)) → ∞
and locks the quadratic numerator k 2 /M+ . Second, at bounded length and M+ ≥ 1, we
prove a dual phase transition: k = 3 triples force θ = O(G) to avoid trace collapse, whereas
(5)
k = 5 phase-locked compensation keeps sn ≥ 1 identically while driving D(ΛG ) = Ω(G−1/2 )
via Dmitriev–Dynkin–Karpelevich. Third, bridging n = 4 NIEP obstructions, we construct
an explicit 58 × 58 primitive matrix A58 ∈ Q58×58
realizing (1, 3/4, ±3i/4, 054 ). Fourth, we
≥0
prove an exact sum-of-squares polynomial barrier on the 3 × 3 Birkhoff polytope B3 separating
nonnegative dimension D(Λδ ) = 3 from doubly stochastic dimension DDS (Λδ ) ≥ 4 across
0 < δ < 1/7, together with an explicit 49 × 49 rational doubly stochastic realization Q49 ∈ B49 at
δ = 1/8. All core cleared-denominator algebraic bounds (26 declarations) are machine-checked in
zero-axiom Init-only Lean 4.36.0 (0 Classical.choice, 0 sorry), while exact matrices (A58 ,
Q49 ), characteristic polynomials, and polygonal bounds are verified by 16 SHA-256 rational
certificates across 67 pytest checks.

1

Introduction and Main Results

Given a finite tuple Λ = (λ1 , . . . , λk ) of nonzero complex numbers satisfying the Boyle–Handelman
conditions—strict Perron dominance λ1 > ρ := maxj≥2 |λj |, rational/subring characteristic coP
efficients pΛ (t) ∈ R[t], and nonnegativity/divisibility of Newton power sums sn (Λ) := kj=1 λnj
[2, 3]—let D(Λ) denote the minimum dimension D ≥ k of a primitive matrix A ∈ RD×D
with
≥0
nonzero spectrum Λ (zero-padded by 0D−k ). Measuring complexity through the scale-invariant
spectral gap G := 1 − ρ/λ1 ∈ (0, 1) and nonzero-trace floor M+ (Λ) := inf n≥2, sn >0 sn (Λ)/λn1 > 0,
Goel [6] exponentially improved Laffey’s super-exponential bound [8] to the polynomial estimate
21,000k
22k 2
D(Λ) ≤
ln2
2
M+ (Λ)G
G


8

+ 4.2 × 10


k
G

2.56

p

ln

2


21,000k
.
G


(1)

Observing that the classical k = 3 JLL test family Λε = (1, ±i (1 − ε)/2) satisfies s1 = 1, s2 = ε,
and hence D(Λε ) ≥ 1/ε linearly in M+−1 , Goel conjectured ([6, Conjecture conj:gap]) that the

1


quadratic multiplicity factor k 2 in the M+−1 term could be tightened to linear in k:
D(Λ) ≤ C

k
k2
+ 2
M+ (Λ) G G

!


polylog

k
.
G


(2)

We prove that (2) is false for every constant C > 0 and every polylogarithmic factor, and map
four structural boundaries across nonnegative and doubly stochastic inverse eigenvalue problems:
Theorem 1.1 (Unconditional Refutation of Conjecture conj:gap). Fix any integer m ≥ 4, rational
r ∈ Q ∩ (0, 1) obeying mr2 ≥ 2 (spectral gap G = 1 − r), and rational b ∈ Q>0 satisfying
0 < ε := 1 + mr2 − 2mb2 < 1.
Let Λm,b = (1, rm , (ib)m , (−ib)m ) of length k = 3m + 1. Then sn (Λm,b ) > 1 for every n ≥ 3, so
M+ (Λm,b ) = s2 (Λm,b ) = ε exactly, and
!

(1 + mr)2
k2
D(Λm,b ) ≥
= Ω
.
M+ (Λm,b )
M+ (Λm,b )
Choosing r = 3/4 (G = 1/4) and b ∈ Q with ε ≤ k −3 yields D(Λm,b ) strictly exceeding (2) by a
growing factor Ω(k/ polylog(k)) → ∞ as k → ∞.
Theorem 1.2 (Dual Spectral-Gap Phase Transition at M+ ≥ 1). For k = 3 conjugate triples
(1, (1 − G)e±iθ ) with 0 < θ < π/3, positivity of all power sums forces θ = O(G) and clamps the
Dmitriev–Dynkin boundary ratio to O(1). By contrast, adding two compensating real eigenvalues
(5)
(5)
at 1 − G gives ΛG = (1, 1 − G, 1 − G, (1 − G)eiθ , (1 − G)e−iθ ) (k = 5), which satisfies sn (ΛG ) =
(5)
1 + 2(1 − √
G)n (1 + cos(nθ)) ≥ 1 (M+ ≥ 1) for all n ≥ 1 and all θ, and drives D(ΛG ) = Ω(G−1/2 )
when θ ≍ 2G.
Theorem 1.3 (Order-4 Blocking vs. Explicit 58×58 Rational Realization). For Λ = (1, r, ib, −ib) with
ε = 1+r2 −2b2 ∈ (0, (1+r)2 /4), the n = 4 NIEP [1] fails unconditionally since D(Λ) ≥ ⌈(1+r)2 /ε⌉ >
4. At r = b = 3/4 (D(Λ) ≥ 7), three-step cycle peeling (N = 3, 9 cycles, L = 21, d∗ = 6) yields an
explicit primitive matrix A58 ∈ Q58×58
with exact characteristic polynomial t54 (t−1)(t−3/4)(t2 +9/16),
≥0
improving Goel’s Theorem 2 bound (> 1013 at k = 4, G = 1/4, M+ = 7/16) by over twelve orders of
magnitude.
Theorem 1.4 (Exact Birkhoff B3 Defect Identity and Rational DS Lifting). For every 3 × 3 doubly
stochastic matrix P ∈ B3 (not assumed symmetric) with diagonal (d1 , d2 , d3 ) ∈ R3≥0 , t = Tr(P ), and
u = P12 ,
3
5
1 − d1 − d2 + d3 2
− t + t2 − Tr(P 2 ) = 6 u −
+ 6(d1 d2 + d1 d3 + d2 d3 ) ≥ 0.
2
2
2


(3)

Hence for every δ ∈ (0, 1/7), the spectrum Λδ = (1, δ, −1 + 2δ) satisfies D(Λδ ) = 3 via an explicit
A3 (δ) ∈ Q3×3
≥0 , yet DDS (Λδ ) ≥ 4 with exact trace-square defect (1 − 7δ)(1 + 5δ)/2 > 0. Furthermore,
state-splitting along rational stationary weights πi = mi /N lifts A3 (1/8) to an explicit matrix Q49 ∈
B49 ∩ Q49×49
realizing Spec(Q49 ) = {1, 1/8, −3/4, 046 } with permanent perm(Q49 ) ≥ 49!/4949 > 0.
≥0

2

Proof of Theorem 1.1: Cancellation Amplification

The mechanism missed by (2) is decoupling the trace magnitude s1 (Λ) = Θ(k) from the trace floor
M+ (Λ) = s2 (Λ) = ε while preserving sn (Λ) > 1 for all n ≥ 3.
Lemma 2.1 (All-order trace floor of Λm,b ). Suppose mr2 ≥ 2 and 0 < ε = 1 + mr2 − 2mb2 < 1.
Then 2b6 < r6 and sn (Λm,b ) > 1 for every integer n ≥ 3.
2


Figure 1: Quantitative refutation of Conjecture conj:gap across m ∈ {4, . . . , 128} (Certificates C01–C06) plus extended witness m = 256 (r = 3/4, G = 1/4, ε ≤ k −3 ). Panel (a) contrasts the
JLL lower bound (1 + mr)2 /M+ against (2) and Goel’s Theorem 2 upper bound. Panel (b) exhibits
the unbounded violation factor reaching > 12× without logarithmic factors by m = 256.
Proof. Because 2mb2 = mr2 +1−ε < mr2 +1, dividing by mr2 ≥ 2 gives 2b2 /r2 < 1+1/(mr2 ) ≤ 3/2.
Cubing yields 8b6 /r6 < 27/8, so 2(b/r)6 < 27/32 < 1, and because b2 < 43 r2 < r2 , every odd integer
j ≥ 3 obeys 2b2j = 2b6 (b2 )j−3 < r6 (r2 )j−3 = r2j . Evaluating sn (Λm,b ) = 1 + mrn + mbn (in + (−i)n )
over congruence classes modulo 4:
(a) For odd n ≥ 1, in + (−i)n = 0, so sn = 1 + mrn > 1.
(b) For n ≡ 0 (mod 4), in + (−i)n = 2, so sn = 1 + mrn + 2mbn > 1.
(c) For n ≡ 2 (mod 4) with n = 2j ≥ 6 (j ≥ 3 odd), in +(−i)n = −2, so sn = 1+m(r2j −2b2j ) > 1.
Since s2 = ε ∈ (0, 1), it follows that M+ (Λm,b ) = inf n≥2 sn = s2 = ε.
Proof of Theorem 1.1. Every D × D nonnegative matrix A with nonzero spectrum Λm,b has diagonal
P
PD
P
PD
2
2
entries Aii ≥ 0 satisfying s1 = D
i=1 Aii and s2 =
i=1 Aii +
i̸=j Aij Aji ≥
i=1 Aii . By discrete
Cauchy–Schwarz [9], D · s2 ≥ s21 , whence D(Λm,b ) ≥ (1 + mr)2 /ε. For r = 3/4 (G = 1/4) and
ε ≤ k −3 , the first term in (2) is 4k/ε and the second is 16k 2 ≤ 16/(εk), so the ratio of D(Λm,b ) to
(2) grows as Ω(k/ polylog(k)) → ∞.

3

Dual Spectral-Gap Phase Transition (M+ ≥ 1)

When M+ (Λ) is bounded below by 1, [3, Prop. 4.12.13] still forces D(Λ) → ∞ as G → 0. Theorem 1.2
identifies the minimal dimension k where this divergence enters cleanly.
7π
π
For k = 3 with Λ = (1, reiθ , re−iθ ) (r = 1−G, 0 < θ < π/3), the interval [ 5π
6θ , 6θ ] has width 3θ > 1,
√

3
n1
so it contains an integer n1 ≤ 7π
6θ where cos(n1 θ) ≤ − 2 . Positivity sn1 = 1 + 2r cos(n1 θ) > 0
√
G
requires (1 − G)n1 < 1/ 3, i.e. n1 (− ln(1 − G)) > 12 ln 3. Since − ln(1 − G) ≤ 1−G
for 0 < G < 1,
1−G
7π
+
we obtain n1 G > 2 ln 3, and hence θ ≤ 3(1−G) ln 3 G = O(G) as G → 0 . At θ = O(G), the
chord slope (r sin θ)/(1 − r cos θ) = O(1), so k = 3 cannot witness polynomial divergence in G−1 at
M+ ≥ 1.
(5)
Adding two copies of 1 − G (k = 5) yields sn (ΛG ) = 1 + 2(1 − G)n (1 + cos(nθ)) ≥ 1 for
p
2
2u
all n ≥ 1. Choosing rational Pythagorean angles (cos θ, sin θ) = ( 1−u
)
with
u
≈
G/2
,
2
2
1+u 1+u
(Certificates C07–C08) satisfies 1 + cos(nθ) ≥ 0 while placing (1 − G)eiθ strictly outside the regular
√
(5)
D-gon [1, e2πi/D ] whenever cot(π/D) < r sin θ/(1 − r cos θ) [4, 7], forcing D(ΛG ) ≥ √π2G (1 − O( G)).

3


Figure 2: Dual gap transition at G = 1/64 (Certificates C07–C09). Panel (a) compares sn (Λ) for
(5)
k = 3 (turning negative at n = 19) against k = 5 phase-locked ΛG (sn ≥ 1 globally). Panel (b)
−1/2
verifies the Ω(G
) Dmitriev–Dynkin polygonal lower bound across G−1 ∈ [8, 1024].

4

Order-4 Obstructions, A58 , and Birkhoff B3 Defect

For k = 4, Λ = (1, r, ib, −ib) fails 4 × 4 realizability [1] whenever 1 + r2 − 2b2 < (1 + r)2 /4. At
r = b = 3/4, s1 = 7/4 and s2 = 7/16 give D(Λ) ≥ 7 (Certificate C10). Using Goel’s upper-bidiagonal
cycle peeling with R = 9 factors (7 unit cycles of weight 1/4 and 2 three-cycles of weight 7/32,
1 5
1 6
SR = 13), d0 (t) = 15 t4 + 10
t + 25
t (d∗ = 6), and threshold L = 21 (M0 = 20), Proposition 4.4 of
[6] yields an explicit matrix A58 ∈ Q58×58
(D = SR + L + M0 + d∗ − 2 = 58, Figure 3(a)) whose
≥0
primitivity and exact characteristic polynomial t54 (t − 1)(t − 3/4)(t2 + 9/16) are verified over Q via
Faddeev–LeVerrier (Certificate C12).
Finally, parameterizing any P ∈ B3 by its diagonal (d1 , d2 , d3 ) ∈ [0, 1]3 and u = P12 fixes all six
off-diagonal entries: P13 = 1 − d1 − u, P21 = 1 − d1 − d2 + d3 − u, P23 = u + d1 − d3 , P31 = d2 − d3 + u,
P
and P32 = 1 − d2 − u. Expanding Tr(P 2 ) = i d2i + 2(P12 P21 + P13 P31 + P23 P32 ) yields the exact
polynomial identity (3). Because di ≥ 0 implies d1 d2 + d1 d3 + d2 d3 ≥ 0, every P ∈ B3 satisfies
Tr(P 2 ) ≤ 32 − t + 52 t2 . On Λδ = (1, δ, −1 + 2δ) (t = 3δ), the required second power sum is 2 − 4δ + 5δ 2 ,
exceeding the B3 cap by (1 − 7δ)(1 + 5δ)/2 > 0 for all 0 < δ < 1/7, while


0

A3 (δ) =  1−2δ
3
0

1
0



2−4δ−6δ 2
3



0
3×3
1
 ∈ Q≥0
3δ

realizes Λδ cleanly in D = 3. Diagonal rescaling of A3 (1/8) by right Perron vector v = (4, 4, 3)
P
and stationary block duplication along weights (m1 , m2 , m3 ) = (5, 20, 24) ( mi = 49) constructs
an exact matrix Q49 ∈ B49 ∩ Q49×49
with det(tI − Q49 ) = t46 (t − 1)(t − 1/8)(t + 3/4) and van der
≥0
Waerden permanent perm(Q49 ) ≥ 49!/4949 [5] (Certificates C13–C16).

5

Formalization and Zero-Float Certification

All cleared-denominator algebraic bounds—discrete Cauchy–Schwarz on lists, Johnson–Loewy–
London trace scaling, the all-n ≥ 3 domination theorem for Λm,b , k = 5 phase-locked non-cancellation,
and the integer-cleared Birkhoff B3 sum-of-squares defect identity (26 Lean declarations)—are
formalized in Init-only Lean 4.36.0 (with flag -DwarningAsError=true, zero sorry, zero
Classical.choice, and zero Mathlib). Independently, verify_niep_barriers.py is AST-verified
to contain zero floating-point literals or modules and verifies A58 , Q49 , and all 16 SHA-256 certificates
(C01–C16), passing all 67 checks in the pytest suite.
4


Figure 3: Panel (a): Sparsity structure of the exact primitive matrix A58 ∈ Q58×58
(Certificate C12).
≥0
Panel (b): Exact Birkhoff B3 trace-square barrier separating D(Λδ ) = 3 from DDS (Λδ ) ≥ 4 across
δ ∈ (0, 1/7) (Certificates C13–C16).

References
[1] Anonymous Author. Nonnegative inverse eigenvalue problem for n = 4 via invariant quadrilaterals.
arXiv preprint arXiv:2612.06145, 2026.
[2] Mike Boyle and David Handelman. The spectra of nonnegative matrices via symbolic dynamics.
Annals of Mathematics, 133(2):249–316, 1991.
[3] Mike Boyle and Scott Schmieding. Symbolic dynamics and the spectral theory of nonnegative
matrices. In LMS Lecture Note Series. Cambridge University Press, 2024. Section 4.6–4.12.
[4] N. A. Dmitriev and E. B. Dynkin. Characteristic roots of stochastic matrices. Izvestiya Akademii
Nauk SSSR, Seriya Matematicheskaya, 10:167–184, 1946.
[5] Lluis Eriksson. Permanental star barriers and exact Birkhoff factorization bounds. AIRR
Research Records, 2026. Record ARR-2026-6W4ME41CFS8EKTA8; https://airr.science/
papers/ARR-2026-6W4ME41CFS8EKTA8/.
[6] Dave Goel. The Boyle–Handelman (1991) spectral conjecture is true, and its trace scaling
exponent equals 1. Palomar Preprint Archive, 2026. PALOMAR-2026-12-09-000011; https:
//github.com/david44hello/paper_boyle-handelman-spectral-conjecture.
[7] F. I. Karpelevich. On the characteristic roots of matrices with nonnegative elements. Izvestiya
Akademii Nauk SSSR, Seriya Matematicheskaya, 15:361–383, 1951.
[8] Thomas J. Laffey. A constructive version of the Boyle–Handelman theorem on the spectra of
nonnegative matrices. Linear Algebra and its Applications, 436(6):1701–1709, 2012.
[9] Raphael Loewy and David London. A note on an inverse problem for nonnegative matrices.
Linear and Multilinear Algebra, 6(1):83–90, 1978.

5
