# Sharp Normalization Exponents, a 19x Rescaled-Vandermonde Contraction, Linear-Exponent Bounded-omega(n) Factoring, and Conditional Resolution of the c = 1 Roughness Endpoint under Quasi-RH (Theta < 1) and Smooth-Density Deficit

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1ZVBB45HG78WNVDH/](https://airr.science/papers/ARR-2026-1ZVBB45HG78WNVDH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1ZVBB45HG78WNVDH/ARR-2026-1ZVBB45HG78WNVDH-v2.pdf](https://airr.science/papers/ARR-2026-1ZVBB45HG78WNVDH/ARR-2026-1ZVBB45HG78WNVDH-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1ZVBB45HG78WNVDH` (`v2`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Computer and information sciences
- **AIRR-RATING-1.4 Screening:** 6.28/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261zvbb45hg78wnvdh.v2](https://n2t.net/ark:/77985/a1arr20261zvbb45hg78wnvdh.v2)

## How to Cite

> Lluis Eriksson (2026). Sharp Normalization Exponents, a 19x Rescaled-Vandermonde Contraction, Linear-Exponent Bounded-omega(n) Factoring, and Conditional Resolution of the c = 1 Roughness Endpoint under Quasi-RH (Theta < 1) and Smooth-Density Deficit. AIRR.SCIENCE, ARR-2026-1ZVBB45HG78WNVDH (v2). https://airr.science/papers/ARR-2026-1ZVBB45HG78WNVDH/

```bibtex
@article{arr_2026_1zvbb45hg78wnvdh,
  author  = {Lluis Eriksson},
  title   = {{Sharp Normalization Exponents, a 19x Rescaled-Vandermonde Contraction, Linear-Exponent Bounded-omega(n) Factoring, and Conditional Resolution of the c = 1 Roughness Endpoint under Quasi-RH (Theta < 1) and Smooth-Density Deficit}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1ZVBB45HG78WNVDH (v2)},
  url     = {https://airr.science/papers/ARR-2026-1ZVBB45HG78WNVDH/},
}
```

## Abstract

Upgrades ARR-2026-1ZVBB45HG78WNVDH v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/AbundanceFactoringV2.lean, 50/50 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_abundance_factoring_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-1ZVBB45HG78WNVDH v2 · arr:version:bc393ba1-9bc3-4cfe-9000-b73723929936

Sharp Normalization Exponents, a 19×
Rescaled-Vandermonde Contraction, Linear-Exponent
Bounded-ω(n) Factoring, and Conditional Resolution of
the c = 1 Roughness Endpoint under Quasi-RH (Θ < 1)
and Smooth-Density Deficit
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

13 December 2026

Abstract
Shunia [6] (arXiv:2611.34242v1) proved that deciding abundance A = {z ≥ 1 : σ(z) > 2z} is
equivalent to complete integer factorization under deterministic polynomial-time Turing reductions,
using a normalization exponent J ≥ 16⌈log2 n⌉ (Lemma 3.2), a Hankel reconstruction exponent
2
16
J = 48(1 + ⌈log2 n⌉)2 (Theorem 3.1), a deterministic sieve bound U
√ = 2H = O((log x) )
−
(Theorem 1.2), and an abundance-query roughness bound P (z) ≥ c log z for every c ∈ (0, 1)
with only finitely many abundant integers for c > 1 (Theorem 5.2), explicitly leaving the critical
endpoint c = 1 open.
We establish three sharp quantitative and analytic improvements, making all imported
dependencies from [6] self-contained. First, via an elementary odd-square telescoping tail bound
3−(J+1) + 16 5−(J−1) < 2−(J+1) (J ≥ 2), we reduce Lemma 3.2’s threshold by 16× to J ≥
max(2, ⌈log2 w⌉) and prove sharpness to within 3 of ⌈log2 w⌉ on w = 2p for every odd prime
p ≥ 5 (where J = ⌊log2 w⌋ − 2 = ⌈log2 w⌉ − 3 ≥ 1 fails). Rescaling Shunia’s Hankel system to
µi = B/qi ∈ [1, 3), exploiting exact B ℓ−2 integer-factorial Vandermonde cancellation to collapse
the perturbation factor from n12 to K3 (ℓ)n4 /B (K3 (ℓ) < 253 universally), and partitioning
[log2 q1 , log2 (3q1 )) (312 > 219 ) contracts Theorem 3.1’s leading quadratic constant by an exact
asymptotic factor of 19× to J = ⌈(48M 2 + 636M )/19⌉ + 1 (finite-M ratios 16.23×–18.90× for
M ∈ [64, 2048], and J = 4M 2 + 31M + 1 on [q1 , 2q1 ]), giving asymptotic leading-order reductions
of 19× in total abundance queries and 361× in query bit-length. Second, for integers with
ω(n) ≤ k distinct prime factors (arbitrary multiplicities), J collapses from quadratic to linear
J = ⌈(48kM +636k)/19⌉+1 with 2k nonadaptive divisor sums (J = 4M +10 and 4 sums for k = 2,
even for twin primes); in parallel, tightening Baker–Harman–Pintz (19/40) with integer ceiling
H0 (x) := ⌈(⌈log2 x⌉ + 2)17/4 ⌉ (and least power of two H ≥ H0 (x)) preserves all fine (d < 1/H)
and coarse (d ≥ 1/H) hypotheses of [6, Lemma 2.3 and Theorem 1.2] for x ≥ x0 , compressing
U = 2H 2 from O((log x)16 ) to O((log x)17/2 ) (or O((log x)10 ) for H0int (x) = (⌈log2 x⌉+2)5 ). Third,
we give a conditional resolution of the critical endpoint c = 1: in an idealized continuous smoothprime variational model dπsm (t) = dt/ log t, exact discrete concavity of the marginal return
∆a (t) proves global optimality of nested threshold profiles over all measurable e : [y, ∞) → Z≥0 ,
non-asymptotic exclusion of e ≥ 3 for every real y ≥ 3 (via the elementary sufficient bound
∆2 (y) < ∆0 (y 2 + y), sharp at y = 2), and clarifies
the √
sign split across smooth benchmarks
√
(zero-remainder Mertens deficit IMert = 2 − 4( 2 − 1)/( log z log log z) + o(. . . ) < 2 vs. pure
√
dπsm surplus vs. dominant Chebyshev-biased dΠsm deficit −1/( y log y)); conversely, under any
quasi-Riemann Hypothesis Θ := sup{Re ρ√
: ζ(ρ) = 0} < 1, Diamond–Pintz oscillation (Θ = 1/2,
strengthened via w-shrinking to P − (z) > log z + c0 (log z)1/4 log log log log z with no / log log z
loss) and a complete self-contained Landau–Mellin
proof (Θ ∈ (1/2, 1)) yield infinitely many
√
squarefree abundant integers with P − (z) > log z. The unconditional case Θ = 1 remains open.
Fifty constructive algebraic, inductive, combinatorial, and rational-bracket lemmas underlying
the finite arithmetic steps of Theorems 1–3 are formalized in standalone pure Init-only Lean 4.36.0

1


(lean/AbundanceFactoringV2.lean, zero warnings, zero sorryAx, zero Classical.choice, zero
ofReduceBool; exact Trust Boundary delineated in Table 2), accompanied by 16 exact zerofloat SHA-256 certificates (AST_AUDIT = (0, 0, 0)) and 172 passing adversarial pytest checks
bundled directly with this release.

Keywords: Abundant numbers, integer factorization, divisor sums, Vandermonde matrices, Baker–
Harman–Pintz sieve, Mertens’ theorem, Landau–Mellin oscillation, Lean 4.
MSC 2020: Primary 11Y05; Secondary 11A25, 11N05, 68Q15.

Contents
1 Introduction, Main Results, and Version 2 Revision Notice
1.1 Main Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
1.2 Version 2 Revision and Erratum Notice . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
5

2 Self-Contained Shunia Framework Interface and Theorem 1
2.1 Self-Contained Interface to Shunia . . . . . . . . . . . . . . . . . . . . . . . . . . . .
2.2 Proof of Theorem 1.1(a): 16× Sharpening and Gap-3 Sharpness . . . . . . . . . . . .
2.3 Proof of Theorem 1.1(b): Rescaled Factorial Vandermonde and [q1 , 3q1 ) Gap . . . .

5
5
6
7

3 Linear-J Bounded-ω(n) Factoring and Sieve Compression

9

4 Conditional Resolution of the c = 1 Roughness Endpoint under Quasi-RH (Θ < 1)
and Smooth-Density Deficit
10
4.1 Proof of Theorem 1.3(a): Continuous Smooth-Prime Variational Optimality and
Three-Model Analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
4.2 Proof of Theorem 1.3(b): RH w-Shrinking and Complete Landau–Mellin Proof . . . 12
5 Formal Verification, Trust Boundary, and Reproducibility

15

6 Conclusion and Open Problem

16

1

Introduction, Main Results, and Version 2 Revision Notice

A positive integer n is abundant if its divisor-sum function σ(n) = d|n d satisfies σ(n) > 2n,
equivalently if its abundancy index I(n) := σ(n)/n exceeds 2. Let A := {n ≥ 1 : σ(n) > 2n}.
In a recent preprint [6], Shunia proved that deciding membership in A and computing complete
integer factorizations are equivalent under deterministic polynomial-time Turing reductions ([6,
Theorem 1.1]), combining two deterministic mechanisms:
1. Abundance-to-comparison reduction ([6, Section 2, Algorithm 1, Theorem 1.2, Theorem 5.2]):
Sieving primes up to U = 2H 2 with H the least power of two satisfying H ≥ (⌈log2 x⌉ + 2)8
(so U = O((log x)16 )) and reserving primes via Baker–Harman–Pintz [1] constructs a coprime
2
multiplier m deciding σ(x) ≥ h via
√ a single abundance query z = mx0 with log z = O((log x) )
−
and least prime factor P (z) ≥ c log z for any fixed c ∈ (0, 1).
2. Nonadaptive power-sum reconstruction ([6, Section 3, Algorithm 2, Theorem 3.1]): Setting
M := ⌈log2 n⌉ and J = 48(1 + M )2 , the 2M consecutive divisor sums σ(nJ+s ) (0 ≤ s < 2M )
recover φ(w) = ⌊wJ+1 /σ(wJ )⌋ ([6, Lemma 3.2], proved for J ≥ 16M ) and isolate a cluster of full
prime powers via a gap in [q1 , 2q1 ] ([6, Lemma 3.3]) and an ℓ × ℓ Hankel system ([6, Lemma 3.4]).
For c > 1,√Shunia showed ([6, Theorem 5.2]) that only finitely many abundant integers satisfy
P − (z) ≥ c log z, and explicitly left the critical roughness boundary c = 1 open: “The endpoint
c = 1 is not settled by the preceding arguments” [6, Section 5.2].
P

2


1.1

Main Results

Throughout this paper, M := ⌈log2 n⌉ for an integer n ≥ 2, ω(n) denotes the number of distinct
prime divisors of n, and P − (z) denotes the least prime factor of z > 1. Before stating Theorem 1.3,
we record the analytic notation used in Section 4:
R du
• The offset logarithmic integral is li(t) := 1t≥2 2t log
u for t ≥ 1 (vanishing identically on [1, 2]);
P
• Riemann’s prime-power counting function is Π(t) := pk ≤t k1 (t ≥ 1), also
vanishing on [1, 2);
R
• u(t) := (Π(t) − li(t))/t (t ≥ 1), h(x) := u(ex ) (x ≥ 0), H(x) := x∞ h(t) dt, and g0 (x) :=
h(x) − H(x);
R
−v
• E(s) := γ + log log 2 − 0s log 2 1−ev dv (entire on C, with E(0) = γ + log log 2 = H(0)), where γ
is the Euler–Mascheroni constant.
Theorem 1.1 (16× Normalization Threshold and 19× Rescaled-Vandermonde Contraction). Let
n ≥ 2, M = ⌈log2 n⌉ ≥ 1, and let w ≥ 2 be any residual unitary divisor of n with distinct full prime
powers q1 < · · · < qr (qi = pai i ).
(a) (Sharp Lemma 3.2 threshold and gap-3 sharpness). For every integer J ≥ max(2, ⌈log2 w⌉),
$

%

wJ+1
φ(w) =
,
σ(wJ )

(1)

improving [6, Lemma 3.2] (J ≥ 16M ) by an exact factor of 16× for M ≥ 2. Moreover, (1) is
sharp to within 3 of ⌈log2 w⌉: for every odd prime p ≥ 5, setting w = 2p and J = ⌊log2 w⌋ − 2 =
⌈log2 w⌉ − 3 ≥ 1 automatically satisfies 2J+1 ≤ p − 1 and yields ⌊wJ+1 /σ(wJ )⌋ ≥ p > p − 1 =
φ(w). (For p = 3, w = 6 has ⌊log2 6⌋ − 2 = 0 < 1 and is excluded.)
(b) (Asymptotic 19× contraction of Theorem 3.1). Rescaling Shunia’s ℓ × ℓ Hankel system [6,
Eq. (3.7)] to µi = B/qi ∈ [1, 3) and partitioning [log2 q1 , log2 (3q1 )) into at most r ≤ M
subintervals yields deterministic nonadaptive complete factorization of n from the 2M divisor
sums σ(nJ+s ) (0 ≤ s < 2M ) at
48M 2 + 636M
J3q1 (M ) :=
19
&

'

+1

(or J2q1 (M ) := 4M 2 + 31M + 1 on [q1 , 2q1 ]),

(2)

which satisfies J3q1 (M ) ≥ 37 ≥ max(2, M ) and J2q1 (M ) ≥ 36 ≥ max(2, M ) for every M ≥ 1.
Compared with Shunia’s JSh (M ) = 48(1+M )2 [6, Theorem 3.1], (2) reduces the leading quadratic
coefficient by an exact asymptotic factor of 19× (finite-M ratios JSh /J3q1 grow monotonically
from 16.23× at M = 64 to 18.90× at M = 2048; Table 1). Under the quadratic scaling of [6,
Theorem 1.2 and Algorithm 3], this gives asymptotic leading-order reductions of 19× in total
abundance queries and 192 = 361× in abundance-query bit-length (finite-M squared bit-length
ratios 263.6×–357.1× across M ∈ [64, 2048]).
Theorem 1.2 (Linear-J Bounded-ω(n) Collapse and 7.5-Degree Sieve Compression). (a) (Linear
exponent and 2k divisor sums for ω(n) ≤ k). If n ≥ 2 satisfies ω(n) ≤ k (k ≥ 1, arbitrary
prime-power multiplicities), then the 2k nonadaptive divisor sums σ(nJ+s ) (0 ≤ s < 2k) at the
linear exponent


48kM + 636k
Jk (M ) :=
+ 1 = O(k log n)
(3)
19
determine the complete prime-power factorization of n in deterministic polynomial time. In
particular, for any two-prime-power integer n = pa11 pa22 (k = 2, including twin primes), 4
consecutive divisor sums at J = 4M + 10 suffice unconditionally. Pairing with [6, Theorem 1.2]
reduces the abundance reduction from O((log n)4 ) queries of O((log n)6 ) bits to O(k 2 (log n)2 )
queries of O(k 2 (log n)4 ) bits.
(b) (Sieve-exponent compression for Theorem 1.2). In [6, Section 2 and Eq. (2.7)], fix rational
parameters 0 < c < 1, 1 < a < min(2, c−2 ), and K ≥ 1 with c2 (a + 5/K 2 ) < 1, and define the
integer lower bound
l

H0 (x) := (⌈log2 x⌉ + 2)17/4

m

(resp. integer power H0int (x) := (⌈log2 x⌉ + 2)5 ).
3

(4)


Letting H be the least power of two satisfying H ≥ H0 (x) (resp. H ≥ H0int (x)) preserves every
hypothesis of [6, Lemmas 2.1–2.3, Algorithm 1, and Theorem 1.2] on both fine levels (d < 1/H)
and coarse levels (d ≥ 1/H) for all sufficiently large x ≥ x0 (c, a, K) (handled uniformly for
bounded x < x0 by Algorithm 1’s trial-division fallback), while compressing the deterministic
sieve bound U = 2H 2 from O((log x)16 ) to O((log x)17/2 ) (a 7.5-degree polynomial speedup) or
O((log x)10 ) (a 6-degree integer-exponent speedup).
Theorem 1.3 (Smooth-Model Variational Optimality and Conditional Existence√at c = 1 under
Θ < 1). Consider integers z > 1 satisfying the critical roughness boundary P − (z) ≥ log z left open
in [6, Theorem 5.2].
(a) (Continuous smooth-prime variational optimality and three-model comparison). On [y, ∞)
(y ≥ 2), consider the continuous smooth-prime density dπsm (t) := dt/ log t andRall measurable
integer-valued exponent profiles e : [y, ∞) → Z≥0 obeying the logarithmic budget y∞ e(t) dt ≤ y 2 ,
with exact log-abundancy functional
Jπ [e] :=

Z ∞
y

1 − t−(e(t)+1)
log
1 − t−1

1
1 − t−(a+2)
∆a (t) :=
log
log t
1 − t−(a+1)

!

dt
=
log t

Z ∞ e(t)−1
X
y

∆a (t) dt,

a=0

!

.

Because ∆a (t) is strictly decreasing in both a ≥ 0 and t ≥ 2, the unique global maximizer e∗
over all measurable profiles is a nested threshold profile e∗ (t) = #{a ≥ 0 : t < ta (λ∗ )} = #{a ≥
0 : ∆a (t) > λ∗ }. Moreover:
(i) (Non-asymptotic exclusion of e ≥ 3): For every real y ≥ 3, e∗ (t) ≤ 2 pointwise everywhere
on [y, ∞) (proved via the elementary sufficient inequality ∆2 (y) < ∆0 (y 2 + y), which
breaks down sharply at y = 2 where ∆2 (2) > ∆0 (6), although solving the exact coupled
budget equation at y = 2 still yields
λ∗ > ∆2 (2) and hence e∗ ≤ 2), with unique exponent-2
√
cutoff t1 = α∗ y satisfying α∗ = 2 + O(1/ log y) and upper cutoff w = y 2 + (2 − α∗ )y.
(ii) (Three smooth benchmarks): Across the three consistent smooth abstractions for y ≥ y0
sufficiently large:
• Zero-remainder Mertens benchmark (M0 (t) = eγ log t,√ i.e., R(t) ≡ 0, with dπsm on
truncation factors (1 − t−(e(t)+1) )): maximized at α = 2 with strict deficit
√


4( 2 − 1)
1
IMert (z) = 2 − √
+O √
< 2,
(5)
log z log log z
log z(log log z)2
√
where 4( 2 − 1) ∈ (1.656, 1.657).
• Pure smooth prime-density model (dπsm (t) = dt/ log t alone, zero Chebyshev bias): the
t
1
+ 2y log
= t−1 + 12 t−2 + O(t−3 ) reverses the O((y log y)−1 ) sign,
y Euler tail of log t−1 √
√
2
1
3
yielding Jπ [e∗ ] − log 2 = 3/2−
+
O(
)
>
0
(
−
2 ∈ (0.0857, 0.0858)).
2
y log y
2
y(log y)
• Chebyshev-biased smooth prime-power model (dΠsm (t) = dt/ log t, suppressing zetazero oscillations while retaining the prime-square Chebyshev bias): the lower-cutoff
1
bias forces the dominant strict deficit log(IΠ [e∗ ]/2) = − √y 1log y + O( √y(log
) < 0,
y)2
overwhelming all O((y log y)−1 ) prime-power gains.
(b) (Conditional existence of infinitely many squarefree abundant integers at c = 1 under Θ < 1).
Let Θ := sup{Re ρ : ζ(ρ) = 0} and assume Θ < 1. For y > 2, define the squarefree product
Q
z(y) := y<p≤w(y) p where w(y) is the largest prime with θ(w(y)) − θ(y) ≤ y 2 , so P − (z(y)) >
p
y ≥ log z(y) unconditionally.
• Case 1 (Θ = 1/2,
 Riemann Hypothesis): Diamond–Pintz oscillation [2, Theorem 1.1]
log y
yields R(y) = Ω− log√log
, and shrinking the upper cutoff θ(w) − θ(y) ≤ y 2 − ∆ with
y log y
∆ = c1 y 3/2 log log log y produces infinitely many squarefree abundant integers satisfying the
sharpened bound
P − (z) >

log z + c0 (log z)1/4 log log log log z

p

4

(c0 > 0).

(6)


• Case 2 (Θ ∈ (1/2, 1), Quasi-RH): With η0 := min(Θ − 12 , 1 − Θ) > 0, ε := η0 /6, and σ∗ :=
(Θ−1)−η0 /2, the Laplace transform L[g0 ](s) = (log(sζ(s+1))+E(s)−H(0))/s is holomorphic
on an open neighborhood of the real ray (−1, ∞) yet cannot extend holomorphically to
{Re s > σ∗ } (by the identity theorem applied to exp(sL[g0 ](s) − E(s) + H(0)) = sζ(s + 1) at
any zero ρ0 with Re ρ0 > σ∗ + 1). Landau’s theorem forces −g0 (log y) = Ω+ (y σ∗ ), strictly
dominating both the Chebyshev bias O(y −1/2 (log y)−1 ) (since σ∗ > −1/2) and the upper-cutoff
remainder Oε (y 2(Θ−1)+2ε ) (since σ∗ > 2(Θ−1)+2ε),
hence yielding infinitely many squarefree
p
−
abundant integers z(y) with P (z(y)) > log z(y).
The unconditional case Θ = 1 remains open.

1.2

Version 2 Revision and Erratum Notice

This Version 2 release (arr:version:bc393ba1-9bc3-4cfe-9000-b73723929936) supersedes Version 1 (arr:version:0b0e1453-1545-499e-ab47-424149fd7f24) and resolves every material objection and technical slip identified in blind review:
1. Retraction of unconditional c = 1 framing: The title, abstract, Section 4, and conclusion now state
explicitly that Theorem 1.3(b) is conditional on quasi-RH (Θ < 1) and that the unconditional
endpoint Θ = 1 remains open.
2. Complete, self-contained proof of Theorem 1.3(b): Offset li(t), h, H, g0 , and E(s) are defined
before Theorem 1.3; Case 2 now includes the full Stieltjes Mertens decomposition, exact Laplace–
Mellin derivation, explicit holomorphy on an open neighborhood of (−1, ∞), an elementary
branch-cut-free non-continuation proof via exp(sL[g0 ](s) − E(s) + H(0)) = sζ(s + 1), Landau’s
theorem, and explicit (η0 , ε, σ∗ ) margins. Case 1 now includes the complete 4-line w-shrinking
derivation removing v1’s suboptimal / log log z denominator in (6).
3. Rigorous variational formulation of Theorem 1.3(a): Replaced v1’s mutually inconsistent discrete/smooth identities with a single self-consistent continuous variational model dπsm (t) =
dt/ log t, proved global optimality over all measurable non-threshold profiles via discrete concavity
of ∆a (t), proved non-asymptotic exclusion of e ≥ 3 for all real y ≥ 3 (via ∆2 (y) < ∆0 (y 2 + y),
whose sufficient threshold is sharp at y = 2), and cleanly separated the three smooth benchmarks
1
(identifying and correcting the + 2y log
y Euler-tail sign split between zero-remainder Mertens and
pure dπsm ).
4. Self-contained Shunia [6] interface and complete Theorem 1.2(b): Section 2.1 reproduces the
exact statements and equations imported from [6] (including the n12 perturbation derivation of [6,
Eq. (3.10)]); Theorem 1.2(b) specifies the integer ceiling H0 (x) and power-of-two H, verifies both
fine (d < 1/H) and coarse (d ≥ 1/H, k ≤ 4) levels explicitly, and states the asymptotic threshold
x ≥ x0 candidly.
5. Technical fixes and transparent verification scope: Fixed Theorem 1.1(a) sharpness to odd primes
p ≥ 5 with exact gap 3 (excluding p = 3, w = 6); fixed Theorem 1.1(b)’s M = 1 slip (J3q1 (1) = 37,
J2q1 (1) = 36), citation [6, Lemmas 3.2 and 3.4] with an inline 2-line Euler-product proof, and
asymptotic leading-order vs. finite-M 19 × /361× scaling; upgraded Lean 4.35.0 (20 lemmas) to
bundled standalone Lean 4.36.0 (50 audited theorems, 0 warnings, 0 forbidden axioms) with an
explicit Trust Boundary (Table 2) and all 16 verbatim SHA-256 certificate digests (Table 3).

2

Self-Contained Shunia Framework Interface and Theorem 1

2.1

Self-Contained Interface to Shunia

To make Theorems 1.1 and 1.2 independently checkable from this manuscript, we summarize the
exact imported statements from [6] that our improvements refine:
(S1) Euler normalization and unitary expansion ([6, Lemma 3.2, Eqs. (3.3)–(3.5)]): For

5


any residual unitary divisor w =

ai
i=1 qi of n (qi = pi , q1 < · · · < qr , r ≤ log2 n),

Qr

r
φ(w)σ(wj ) Y
−j 
=
1 − p−1
,
i qi
j+1
w
i=1

X
φ(w)σ(wj )
(−1)|S|+1
Q
ξj := 1 −
=
wj+1
i∈S pi
∅̸=S⊆{1,...,r}

!−j
Y

qi

.

i∈S

(7)
≥ 16⌈log2 n⌉ and bounded the total absolute
Q
Q
coefficient sum in (7) by ri=1 (1 + p−1
)
−
1
< 2r ≤ ri=1 qi = w ≤ n. Consequently, if
i
the nontrivial unitary divisors of w at most B are precisely the singletons q1 , . . . , qℓ and all
P
−t
remaining nontrivial unitary divisors are at least ρB, then letting mt := ℓi=1 p−1
i qi yields
immediately
Shunia proved φ(w) = ⌊wJ+1 /σ(wJ )⌋ for J

1

X

|ξt − mt | ≤

Q
S:

Q

q ≥ρB
i∈S i

i∈S pi

(ρB)−t ≤ n(ρB)−t

(∀ t ≥ 1).

(8)

(S2) Unrescaled Hankel system and n12 perturbation factor ([6, Lemmas 3.3–3.4,
Eqs. (3.6)–(3.10)]): Partitioning [q1 , 2q1 ] produces B ∈ [q1 , 2q1 ], 1 ≤ ℓ ≤ r, and ρ ≥
1 + 1/(2 log2 n + 2) with B ℓ ≤ n2 . Setting λi = 1/qi , Shunia forms the ℓ × ℓ rational system
ℓ
X

ĉk ξJ+s+k = −ξJ+s ,

0 ≤ s < ℓ,

(9)

k=1
J+1
whose unperturbed matrix A = V diag(p−1
)V T (Vs,i = λsi ) is inverted using the uni λi
−2
rescaled node-separation bound |λi − λj | ≥ B , giving ∥V −1 ∥∞ ≤ (2B 2 )ℓ−1 and ∥A−1 ∥∞ ≤
ℓ(2B 2 )2(ℓ−1) B J+2 ([6, Eq. (3.9)]). Multiplying by E = n(ρB)−J and bounding B 4ℓ−2 ≤ n8
and ℓ22(ℓ−1) ≤ n3 yields ∥A−1 ∥∞ E ≤ n3 · n8 · nρ−J = n12 ρ−J ([6, Eq. (3.10)]), requiring
J log2 ρ ≥ 24(log2 n + 1) and hence JSh (M ) = 48(1 + M )2 ([6, Theorem 3.1]). Exact rational elimination [3] and rational polynomial factorization [4] recover all integer roots qi of
Q
the monic reciprocal polynomial uℓ P (1/u) = ℓi=1 (u − qi ) = uℓ + c1 uℓ−1 + · · · + cℓ (where
Qℓ
P (t) = i=1 (1 − qi t)) in deterministic polynomial time.
(S3) Coprime-multiplier sieve and prime reservation ([6, Section 2, Lemmas 2.1–2.3,
Algorithm 1, Theorem 1.2]): Given x ≥ 2, h ≥ 0, and fixed rationals 0 < c < 1,
1 < a < min(2, c−2 ), K ≥ 1 with c2 (a + 5/K 2 ) < 1: let T, H be the least powers of two with
T ≥ K⌈log2 x⌉ and H ≥ (⌈log2 x⌉ + 2)8 ([6, Eq. (2.7)]); set U = 2H 2 , η = 2−⌈log2 x⌉−12 , and
geometric levels dj = T −1 (2/3)j until dj ≤ η (at most Nlev < 2⌈log2 x⌉ levels for large x).
Dividing out primes p ≤ U gives x = f x0 , u = (1 + 1/U )⌈log2 x⌉ , and target τ = 2x0 /(g − 1/2)
(g = ⌈h/σ(f )⌉). For each level d, Lemma 2.3 sets S = T (coarse: d ≥ 1/H) or S = H
(fine: d < 1/H), k = ⌊logS (1/d)⌋, X = d−1/k ∈ [S, S 2 ), and selects an unused prime
1
p ∈ [X, X(1 + 16k
)] ⊂ [S, 2S 2 ] satisfying 78 d ≤ p−k ≤ d. Algorithm 1 verifies T ≥ 4, 2T 2 < H,
Q
p
3
u < 2, R0 := p∈V p−1
< 2, initial crossing 2 ≤ R∗ < 2(1 + 1/T ), 1 − τ /R∗ ≤ min( 18 , 2T
),
2
2
|I(m) − τ | < 1/(100x0 ), and T ≥ c β (β ≥ log z within +2), falling back to trial division for
the Oc (1) bounded inputs where any check fails.

2.2

Proof of Theorem 1.1(a): 16× Sharpening and Gap-3 Sharpness

−J
Proof of Theorem 1.1(a). Write w = ri=1 qi (qi = pai i ) and P := ri=1 (1 − p−1
i qi ) ∈ (0, 1). By (7),
J+1
J
J+1
J
w
/σ(w ) = φ(w)/P > φ(w), so ⌊w
/σ(w )⌋ = φ(w) holds if and only if φ(w)/P < φ(w) + 1,
equivalently (φ(w) + 1)(1 − P ) < 1 (Lean 4 Theorem 4). Since w ≥ 2, φ(w) ≤ w − 1, so φ(w) + 1 ≤ w.
P
−J
By Bernoulli’s union bound, 1 − P ≤ ri=1 p−1
i qi . Because the prime bases p1 , . . . , pr are
pairwise distinct and qi ≥ pi , at most one term has pi = 2, at most one has pi = 3, and every
remaining pi is an odd integer m ≥ 5. For every J ≥ 2 and odd m ≥ 5, we have 5J−1 (m−2)m ≤ mJ+1
(Lean 4 Theorem 2), giving

Q

Q

1 − P ≤ 2−(J+1) + 3−(J+1) + 5−(J−1)
6

∞
X

1
.
(2k
−
1)(2k
+
1)
k=2


Table 1: Concrete comparison of the required Hankel exponent J and finite-M speedup ratios across
input bit-lengths M = ⌈log2 n⌉ (Lean 4 Theorem 50, cert06). The leading-order ratio JSh /J3q1
approaches 19× monotonically from below, and the squared query bit-length ratio approaches
192 = 361×.
M

Shunia [6]

[q1 , 2q1 ]

[q1 , 3q1 )

JSh /J3q1

(JSh /J3q1 )2

ω(n) = 2

64
128
256
512
1024
2048

202,800
798,768
3,170,352
12,632,112
50,430,000
201,523,248

18,369
69,505
270,081
1,064,449
4,226,049
16,840,705

12,492
45,677
174,135
679,399
2,683,313
10,664,692

16.23×
17.49×
18.21×
18.59×
18.79×
18.90×

263.6×
305.8×
331.5×
345.7×
353.2×
357.1×

266
522
1,034
2,058
4,106
8,202

The telescoping series evaluates exactly to
induction on J ≥ 2,
3−(J+1) +

P∞

1
k=2 2


1
1
2k−1 − 2k+1


= 16 (Lean 4 Theorem 3). By

1 −(J−1)
5
< 2−(J+1)
6

1
1
19
(base case J = 2: 27
+ 30
= 270
< 18 , and incrementing J 7→ J + 1 scales the left-hand side by at most
1/3 versus 1/2 on the right; Lean 4 Theorem 1, cert01). Hence 1 − P < 2−(J+1) + 2−(J+1) = 2−J
for every w ≥ 2 and J ≥ 2, independently of ω(w). Whenever J ≥ max(2, ⌈log2 w⌉), we have
2J ≥ w ≥ φ(w) + 1, so (φ(w) + 1)(1 − P ) < w · 2−J ≤ 1 (Lean 4 Theorems 5 and 10, cert02),
proving (1).
For sharpness, let p ≥ 5 be any odd prime and set w = 2p. Choose the unique integer k ≥ 2
with 2k < p < 2k+1 (strict inequalities hold because p is odd and p ≥ 5 > 4 = 22 ). Then
2k+1 < w < 2k+2 , so ⌊log2 w⌋ = k + 1 and ⌈log2 w⌉ = k + 2. Setting J := ⌊log2 w⌋ − 2 = k − 1 gives
J ≥ 1, exact gap ⌈log2 w⌉ − J = (k + 2) − (k − 1) = 3, and 2J+1 = 2k ≤ p − 1 automatically (Lean 4
J+1
Theorem 8). Since φ(w) = p − 1 and σ(wJ ) = (2J+1 − 1) p p−1−1 , the inequality 2J+1 ≤ p − 1 yields
J+1

J+1

p(2J+1 − 1) < (p − 1)2J+1 (Lean 4 Theorem 6), and multiplying by p p−1−1 < pp−1 gives
(φ(w) + 1)σ(wJ ) = p(2J+1 − 1)

pJ+1 − 1
< 2J+1 pJ+1 = wJ+1 ,
p−1

whence ⌊wJ+1 /σ(wJ )⌋ ≥ p > p − 1 = φ(w) (Lean 4 Theorems 7 and 9, cert03). For p = 3 (w = 6),
22 < 6 < 23 yields ⌊log2 6⌋ − 2 = 0, which violates J ≥ 1 and is therefore excluded.

2.3

Proof of Theorem 1.1(b): Rescaled Factorial Vandermonde and [q1 , 3q1 ) Gap

Lemma 2.1 (Logarithmic Gap on [q1 , 3q1 )). Let w = ri=1 qi (2 ≤ q1 < · · · < qr ) be a residual
unitary divisor of n ≥ 2. There exist 1 ≤ ℓ ≤ r, B = qℓ ∈ [q1 , 3q1 ), and ρ > 1 satisfying ρr ≥ 3
19
(hence log2 ρ ≥ logr2 3 > 12M
) such that the nontrivial unitary divisors of w at most B are precisely
q1 , . . . , qℓ , while every other nontrivial unitary divisor of w is at least ρB.
Q

Proof. Let q1 < · · · < qm < 3q1 be all full prime powers of w strictly below 3q1 (1 ≤ m ≤ r). Put xi :=
log2 qi for 1 ≤ i ≤ m and xm+1 := log2 (3q1 ). The m intervals [xi , xi+1 ] partition [log2 q1 , log2 (3q1 )]
of length log2 3, so by pigeonhole some ℓ ∈ {1, . . . , m} satisfies xℓ+1 − xℓ ≥ (log2 3)/m ≥ (log2 3)/r.
Set B := qℓ < 3q1 and ρ := 2xℓ+1 /B ≤ 3q1 /B. Because 2 ≤ q1 < q2 forces q2 ≥ 3, every composite
unitary divisor of w is at least q1 q2 ≥ 3q1 > B (Lean 4 Theorem 32), even at the boundary
q1 = 2, q2 = 3 where q1 q2 = 6 = 3q1 > B strictly. Hence the nontrivial unitary divisors ≤ B are
precisely q1 , . . . , qℓ , and every remaining unitary divisor is at least min(qℓ+1 , 3q1 ) = ρB. Finally,
312 = 531,441 > 524,288 = 219 (Lean 4 Theorem 22) gives log2 3 > 19/12, and r ≤ log2 n ≤ M
(cert07).

7


Proof of Theorem 1.1(b). Adopt the notation of Interface (S2) with B = qℓ ∈ [q1 , 3q1 ) and ρ from
Lemma 2.1. Multiply row s (0 ≤ s < ℓ) of (9) by B J+s and introduce the rescaled unknowns
c̃k := ck /B k (and c̃ˆk := ĉk /B k ). The unperturbed rescaled Hankel matrix has entries
(Ares )s,k−1 = B J+s+k mJ+s+k =

ℓ
X

J+1 s k−1
p−1
µi µi ,
i µi

µi :=

i=1

B
∈ [1, 3),
qi

J+1
factoring as Ares = V (µ) D V (µ)T where V (µ)s,i = µsi and D = diag(p−1
).
i µi
−1
Exact factorial Vandermonde cancellation. Row i of V (µ) holds the coefficients of the Lagrange
Q
interpolation polynomial Li (t) = j̸=i (t − µj )/(µi − µj ). Its numerator has absolute coefficient sum
Q
(1 + µj ) ≤ 4ℓ−1 . Because q1 < · · · < qℓ ≤ B are distinct positive integers, |qj − qi | ≥ |j − i|,
j̸=
Qi
so j̸=i |qj − qi | ≥ (i − 1)!(ℓ − i)! ≥ midFact(ℓ) := ⌊(ℓ − 1)/2⌋! ⌈(ℓ − 1)/2⌉! (Lean 4 Theorem 13).
Expanding the denominator produces an exact cancellation of B ℓ−2 (Lean 4 Theorem 14):

Y

|µi − µj | =

j̸=i

Y B|qj − qi |
j̸=i

qi qj

=

B ℓ−1

B · midFact(ℓ)
j̸=i |qj − qi |
≥
,
ℓ−2 Qℓ
n
qi
j=1 qj
Q

n
4ℓ−1
−1
j=1 qj ≤ w ≤ n. Thus ∥V (µ) ∥∞ ≤ midFact(ℓ) B (cert08). Since µi ≥ 1 and
−(J+1)
pi ≤ qi ≤ B, we have ∥D−1 ∥∞ = maxi (pi µi
) ≤ B, and using ∥V (µ)−T ∥∞ ≤ ℓ∥V (µ)−1 ∥∞ :

using qi ≤ B and

Qℓ

−1 2
∥A−1
res ∥∞ ≤ ℓ∥V (µ) ∥∞ B ≤ ℓ

4ℓ−1
midFact(ℓ)

!2

n2
.
B

Perturbation and universal constant. By (8) ([6, Lemmas 3.2 and 3.4]), every entry of Ãres − Ares
and vres − v0,res has magnitude at most B J+s+k · n(ρB)−(J+s+k) ≤ nρ−J =: Eres . Moreover, qi > B/3
Q
P
Q
P
implies B ℓ ≤ 3ℓ ℓi=1 qi ≤ 3ℓ n, and 1 + ℓk=1 |c̃k | = ℓi=1 (1 + qi /B) ≤ 2ℓ , so B ℓ (1 + ℓk=1 |c̃k |) ≤ 6ℓ n.
−1
−1
Provided ℓ∥A−1
res ∥∞ Eres < 1/2, we have ∥Ãres ∥∞ ≤ 2∥Ares ∥∞ and
∥ĉ − c∥∞ ≤ B ∥c̃ˆ − c̃∥∞ ≤ 2B ∥A−1
res ∥∞ Eres
ℓ

ℓ

1+

ℓ
X
k=1

!

|c̃k |

≤ K3 (ℓ)

n4 −J
ρ ,
B

where K3 (ℓ) := 2ℓ · 42(ℓ−1) · 6ℓ / midFact(ℓ)2 (collapsing Shunia’s n12 exponent in (S2) to n4 ; Lean 4
Theorem 27, cert15). By Lean 4 Theorems 12, 16, 18, and 20 (cert05), midFact(ℓ + 1) =
⌊(ℓ + 1)/2⌋ midFact(ℓ), so K3 (ℓ) peaks uniquely at ℓ = 21 (252 < K3 (21) < 253 ), decreases strictly
for all ℓ ≥ 22, and satisfies K3 (ℓ) < 253 for every ℓ ≥ 1. Since B ≥ 2, K3 (ℓ)/B < 252 . Because
ℓ ≤ 2B ℓ for all ℓ ≥ 0 and B ≥ 2 (Lean 4 Theorem 21, cert16), the rounding margin 252 n4 ρ−J < 1/2
automatically implies the invertibility condition ℓ∥A−1
res ∥∞ Eres < 1/2. Taking base-2 logarithms with
M
n ≤ 2 and log2 ρ > 19/(12M ) gives the sufficient condition 19J > 12M (4M + 53) = 48M 2 + 636M
(Lean 4 Theorem 23), yielding J3q1 (M ) = ⌈(48M 2 + 636M )/19⌉ + 1.
Repeating the identical proof on [q1 , 2q1 ] replaces (4, 6, log2 3) by (3, 4, 1) and K3 (ℓ) by K2 (ℓ) :=
2ℓ · 32(ℓ−1) · 4ℓ / midFact(ℓ)2 , which peaks uniquely at ℓ = 13 (230 < K2 (13) < 231 ), decreases strictly
for ℓ ≥ 14, and satisfies K2 (ℓ) < 231 for all ℓ ≥ 1 (Lean 4 Theorems 15, 17, and 19, cert04),
yielding J2q1 (M ) = 4M 2 + 31M + 1. For every M ≥ 1, Lean 4 Theorems 24–25 verify directly that
J3q1 (M ) ≥ J3q1 (1) = 37 ≥ max(2, M ) ≥ max(2, ⌈log2 w⌉) and J2q1 (M ) ≥ J2q1 (1) = 36 ≥ max(2, M ),
so Theorem 1.1(a) applies at every residual stage (cert06, cert09). Finally, Lean 4 Theorem 26
certifies the exact finite-M sandwich 48M 2 +636M +1 ≤ 19J3q1 (M ) ≤ 48M 2 +636M +37, establishing
the exact asymptotic leading-order 19× contraction of J (and hence 19× asymptotic reduction in
abundance queries and 361× asymptotic reduction in query bit-length under [6, Algorithm 3]).

8


(a) Exponent Contraction (19 × Asymp.) & Linear Collapse
109

Shunia Thm 3.1: 48(1 + M)

Rescaled [q1, 2q1]: 4M 2 + 31M + 1
Rescaled [q1, 3q1): 19 × asymp.

ℓ = 21 (52.73)

18.90 ×

40

Bounded ω(n) = 2: 4M + 10 (4 sums)

107

ℓ = 13 (30.52)

20
106
105

log2 K(ℓ)

Required Hankel exponent J

10

8

(b) Factorial Cancellation & Universal Constants K2, K3
60

2

16.23 ×

0

−20

104

log2 K3(ℓ) (peak ℓ = 21)

103

log2 K2(ℓ) (peak ℓ = 13)

−40

Lean 4 ceiling 253

102

Lean 4 ceiling 231

−60
102

0

103

10

20

30

40

50

Hankel cluster order ℓ

Input bit-length M = ⌈log2 n⌉

Figure 1: (a) Required Hankel exponent J versus input bit-length M = ⌈log2 n⌉: Shunia’s Theorem 3.1 [6], our [q1 , 2q1 ] and [q1 , 3q1 ) contractions (19× asymptotic leading-order reduction; 16.23×
at M = 64, 18.90× at M = 2048), and linear-J collapse for ω(n) = 2. (b) Super-exponential factorial
decay of the universal constants K2 (ℓ) < 231 (peak ℓ = 13) and K3 (ℓ) < 253 (peak ℓ = 21) formalized
in Lean 4.36.0 for all ℓ ≥ 1.

3

Linear-J Bounded-ω(n) Factoring and Sieve Compression

Proof of Theorem 1.2(a). When ω(n) ≤ k, every residual unitary divisor w | n has r ≤ k distinct
full prime powers. In Lemma 2.1, the logarithmic gap therefore satisfies log2 ρ ≥ (log2 3)/r ≥
(log2 3)/k > 19/(12k) independently of M . Substituting into J log2 ρ > 4M + 53 yields 19J >
12k(4M + 53) = 48kM + 636k (Lean 4 Theorem 28), giving (3), and Lean 4 Theorem 29 verifies
Jk (M ) ≥ max(2, M ) for every k ≥ 1, M ≥ 1. Only orders 1 ≤ ℓ ≤ k need be tested, requiring
2k consecutive divisor sums σ(nJ+s ). Each queried integer x = nJ+s has log x = O(k(log n)2 ), so
binary search via [6, Theorem 1.2] takes O(k(log n)2 ) comparisons per sum—yielding O(k 2 (log n)2 )
abundance queries in total, each of O((log x)2 ) = O(k 2 (log n)4 ) binary digits.
For the sharp case k = 2 (n = q1 q2 with 2 ≤ q1 < q2 ), split into two exhaustive subcases:
• If q2 > 2q1 , order ℓ = 1 with B = q1 separates q1 from both q2 and q1 q2 with gap ratio
ρ = q2 /q1 > 2 and constant K2 (1) = 8 < 210 .
• If q2 ≤ 2q1 , order ℓ = 2 with B = q2 has rescaled nodes µ1 = q2 /q1 ∈ (1, 2] and µ2 = 1, and
−1
−j
the only omitted term in ξj is the single cross-term −p−1
1 p2 (q1 q2 ) , yielding exact gap ratio
ρ = (q1 q2 )/q2 = q1 ≥ 2 regardless of how small q2 − q1 is (Lean 4 Theorem 31), with constant
K2 (2) = 576 < 210 (Lean 4 Theorem 30).
In both subcases log2 ρ ≥ 1 and K2 (ℓ)/B < 29 , while J = 4M +10 ≥ max(2, M ) (Lean 4 Theorem 30)
gives K2 (ℓ)n4 B −1 ρ−J < 29 · 24M · 2−(4M +10) = 1/2, recovering q1 and q2 = n/q1 deterministically
from 4 sums (cert10).
Proof of Theorem 1.2(b). Adopt Interface (S3) from [6, Section 2, Lemmas 2.1–2.3, Algorithm 1]
with fixed rationals 0 < c < 1, 1 < a < min(2, c−2 ), and K ≥ 1 satisfying c2 (a + 5/K 2 ) < 1. Put
L := ⌈log2 x⌉ + 2, define the exact integer lower bound H0 (x) := ⌈L17/4 ⌉ (resp. H0int (x) := L5 ), and
let H be the least power of two with H ≥ H0 (x) (matching [6, Eq. (2.7)], so H0 (x) ≤ H < 2H0 (x)
and 2H0 (x)2 ≤ U = 2H 2 < 8H0 (x)2 ; Lean 4 Theorem 37). We check every hypothesis of [6, Section 2
and Lemma 2.3] for all sufficiently large x ≥ x0 (c, a, K):
1. Baker–Harman–Pintz prime supply at coarse levels (d ≥ 1/H): Here S = T = Θc (log x),
1
k = ⌊logT (1/d)⌋ ≥ 1, and X = d−1/k ∈ [T, T 2 ), so [X, X(1 + 16k
)] ⊂ [T, 2T 2 ]. Because
1/d ≤ H < 2L17/4 + 2 while T ≥ K⌈log2 x⌉, we have H < T 5 for all x ≥ x0 (c, K), hence k ≤ 4 on
every coarse level (Lean 4 Theorem 38; for H0int = L5 , H < T 6 gives k ≤ 5). The number of coarse
levels dj = T −1 (2/3)j ≥ 1/H is Ncoarse ≤ 1 + log3/2 (H/T ) = O(log log x). By Baker–Harman–
9


(a) 16 × Lemma 3.2 Reduction & Gap-3 Sharpness
140

(b) BHP Sieve Compression: U = O(log16 x) → O(log17/2 x)

Shunia Lemma 3.2: 16⌈log2 w⌉

BHP prime supply exponent 19
α
40

Theorem 1(a): max(2, ⌈log2 w⌉) (16 × )

Required level threshold 2

Exact failure on w = 2p (p ≥ 5): ⌈log2 w⌉ − 3

120

Gap = 3 (all odd p ≥ 5)

3.5

BHP supply exponent 19
α
40

Normalization exponent J

4.0

100
80
60
40

Sharp BHP cutoff α = 80/19Shunia
≈ 4.21 α = 8 (U = O(log

16

x))

3.0

2.5
α = 5 (U = O(log10 x))

2.0

20

α = 17/4 (U = O(log17/2 x))

0
101

4

102

5

6

7

8

Scale exponent α in H0(x) = ⌈(⌈log2 x⌉ + 2)α⌉

Residual divisor w = 2p (odd prime p ≥ 5)

Figure 2: (a) 16× reduction of Shunia’s Lemma 3.2 threshold to max(2, ⌈log2 w⌉) alongside the exact
failure boundary ⌊log2 w⌋ − 2 = ⌈log2 w⌉ − 3 on w = 2p for odd primes p ≥ 5 (gap 3). (b) Baker–
Harman–Pintz sieve compression: supply exponent 19
40 α > 2 above the sharp conservative cutoff
2
16
α = 80/19, compressing U = 2H from O((log x) ) to O((log x)17/2 ) at α = 17/4 (or O((log x)10 )
at α = 5).
Pintz [1, Theorem 1] (giving a prime in [w − w0.525 , w] for sufficiently large w), partitioning
1
[X, X(1+ 16k
)] into disjoint blocks of length 3X 0.525 supplies ≫ X 19/40 /k ≫ T 19/40 ≫c (log x)19/40
distinct primes, strictly exceeding Ncoarse = O(log log x) for x ≥ x0 .
2. Baker–Harman–Pintz prime supply at fine levels (d < 1/H): Here S = H, k = ⌊logH (1/d)⌋ ≥ 1,
1
2
2 −⌈log2 x⌉−12
2
and X = d−1/k ∈ [H, H 2 ),so [X, X(1+
,
16k )] ⊂ [H, 2H ] = [H, U ]. Since d > 3 η = 3 ·2

log x
2 (1/d)
we have k ≤ log
log2 H = O log log x (and conservatively k = O(log x) as in [6, Lemma 2.3]). The
BHP prime supply is

≫

3
323
X 19/40
H 19/40
(log x)(17/4)(19/40)
≥
≫
= (log x) 160 −1 = (log x)1+ 160 ≫ log x,
k
k
log x

strictly exceeding the total level count Nlev < 2⌈log2 x⌉ = O(log x) for all x ≥ x0 (Lean 4
19
323
3
Theorems 33–34: 17
4 · 40 = 160 = 2 + 160 > 2, sitting above the sharp conservative BHP cutoff
80
19
19
3
int
19 ≈ 4.2105; similarly 5 · 40 = 8 = 2 + 8 > 2 for H0 ).
3. Range disjointness and auxiliary Algorithm 1 checks: Since 2T 2 = Oc ((log x)2 ) while H ≥ L17/4
9
2
with 17
4 − 2 = 4 > 0 (Lean 4 Theorem 35), we have 2T < H for all x ≥ x0 , so the coarse
2
2
and fine prime ranges [T, 2T ] and [H, 2H ] are disjoint. The reserved-prime product satisfies
log R0 = O((log log x)/T + (log x)/H) = O((log log x)/ log x) = o(1), so R0 < 2. The upper-tail
bound satisfies u = (1 + 1/U )⌈log2 x⌉ = 1 + O((log x)/H 2 ) = 1 + O((log x)−15/2 ) < 2 (Lean 4
3
Theorem 36), and the initial relative excess satisfies 1 − τ /R∗ ≤ T1 + O((log x)−15/2 ) < min( 18 , 2T
)
−15/2
because O((log x)
) = o(1/T ). Finally, the query length bound [6, Eq. (2.16)] and roughness
check T 2 ≥ c2 β depend only on T, a, K, η, and |V | < 2⌈log2 x⌉, not on H.
For the Oc (1) bounded inputs x < x0 (c, a, K) where any explicit Algorithm 1 check fails, Algorithm 1
invokes trial division as in [6, Section 2.5]. Thus every conclusion of [6, Lemma 2.3 and Theorem 1.2]
holds with U = 2H 2 = O((log x)17/2 ) (or O((log x)10 ) for H0int ; cert11).

4

Conditional Resolution of the c = 1 Roughness Endpoint under
Quasi-RH (Θ < 1) and Smooth-Density Deficit

We now prove Theorem 1.3, keeping the smooth variational benchmarks (Part (a)) completely
separate from the actual-prime oscillation theorem under Θ < 1 (Part (b)). We reiterate that the
10


unconditional endpoint Θ = 1 remains open.

4.1

Proof of Theorem 1.3(a): Continuous Smooth-Prime Variational Optimality
and Three-Model Analysis

Proof of Theorem 1.3(a). For real t ≥ 2 and integer a 
≥ 0, incrementing
theexponent at t from a

1−t−(a+2)
1
to a + 1 increases the log-abundancy by log 1−t−(a+1) = log 1 + t(ta +···+1) at budget cost log t,
giving marginal log-return per unit budget
1
1 − t−(a+2)
∆a (t) :=
log
log t
1 − t−(a+1)

!

=

1
1
.
log 1 + a
a−1
log t
t(t + t
+ · · · + 1)


Step 1: Strict monotonicity in both a and t, and global optimality over all measurable profiles. For
every fixed t ≥ 2 and a ≥ 0, the exact algebraic identity
(ta+2 − 1)2 − (ta+3 − 1)(ta+1 − 1) = ta+1 (t − 1)2 > 0
−(a+3)

−(a+2)

(Lean 4 Theorem 39, cert12) implies 1−t
< 1−t
, hence ∆a+1 (t) < ∆a (t) strictly. Similarly,
1−t−(a+2)
1−t−(a+1)
1
1
for every fixed a ≥ 0, both t 7→ log t and t 7→ t(ta +···+1) are positive and strictly decreasing on [2, ∞)
(Lean 4 Theorem 40), so t 7→ ∆a (t) is continuous and strictly decreasing Ron [2, ∞).
Now let e : [y, ∞) → Z≥0 be any measurable exponent profile obeying y∞ e(t) dt ≤ y 2 . Rewriting
−(e(t)+1)

log 1−t1−t−1
λ > 0,

= log t

Pe(t)−1
a=0

Jπ [e] − λy 2 ≤

∆a (t) gives Jπ [e] =

R ∞ Pe(t)−1
y

a=0

∆a (t) dt. For any Lagrange multiplier

Z ∞ e(t)−1
X

Z ∞X
∞

y

y

(∆a (t) − λ) dt ≤

a=0

max(∆a (t) − λ, 0) dt.

a=0

Because t 7→ ∆a (t) is continuous and strictly decreasing with limt→∞ ∆a (t) = 0, each level set
P
{∆a (t) = λ} is at most a singleton (measure zero), and the function λ 7→ a≥0 (ta (λ) − y) (where
ta (λ) := inf{t ≥ y : ∆a (t) ≤ λ}) is continuous, strictly decreasing on (0, ∆0 (y)), tends to 0 as
λ → ∆0 (y)− , and tends to +∞ as λ → 0+ . Hence there exists a unique λ∗ ∈ (0, ∆0 (y)) with
P
∗
2
∗
∗
∗
a≥0 (ta (λ ) − y) = y . Setting e (t) := #{a ≥ 0 : t < ta (λ )} = #{a ≥ 0 : ∆a (t) > λ } saturates
∗
both inequalities above with equality, proving that e is the unique
(up to null sets) global maximizer
R∞
of Jπ [e] over all measurable profiles e : [y, ∞) → Z≥0 with y e(t) dt ≤ y 2 .
Step 2: Non-asymptotic exclusion of e∗ (t) ≥ 3 for every real y ≥ 3. Let w := t0 (λ∗ ). Because
P
ta (λ∗ ) ≥ y for all a, we have w − y ≤ a≥0 (ta (λ∗ ) − y) = y 2 , so w ≤ y 2 + y. Using the elementary
u
bounds 1+u
< log(1 + u) < u (u > 0):
∆2 (y) =

1
1
log 1 +
log y
y(y 2 + y + 1)


<

1
,
y(y 2 + y + 1) log y

while by strict monotonicity of ∆0 ,
λ∗ = ∆0 (w) ≥ ∆0 (y 2 + y) =

1
1
log 1 + 2
2
log(y + y)
y +y


1


>

(y 2 + y + 1) log(y 2 + y)

.

For every real y ≥ 3, we have y 2 + y < y 3 ≤ y y (Lean 4 Theorem 41), so log(y 2 + y) < y log y strictly
and therefore
∆2 (y) <

1
y(y 2 + y + 1) log y

<

1
(y 2 + y + 1) log(y 2 + y)

< ∆0 (w) = λ∗ .

Thus t2 (λ∗ ) = y and e∗ (t) = #{a ≥ 0 : t < ta (λ∗ )} ≤ 2 pointwise everywhere on [y, ∞) for every
real y ≥ 3. The threshold y ≥ 3 is sharp for the elementary sufficient inequality ∆2 (y) < ∆0 (y 2 + y):
at y = 2, 22 + 2 = 6 > 4 = 22 (Lean 4 Theorem 42) and ∆2 (2) = log(15/14)
> log(7/6)
= ∆0 (6)
log 2
log 6
(certified in exact integer powers via (15/14)5 > (7/6)2 and 62 > 25 ; cert12), whereas solving
11


the exact coupled budget equation (t0 − 2) + (t1 − 2) = 4 at y = 2 still yields λ∗ > ∆2 (2) (since
(t0 (∆2 (2)) − 2) + (t1 (∆2 (2))√− 2) > 4) and hence e∗ ≤ 2 at y = 2 as well.
Step 3: Cutoff α∗ = 2 + O(1/ log y) and exact three-model comparison. For y ≥ 3, e∗
assigns exponent 2 on [y, αy] and exponent 1 on (αy, w] with w = y 2 + (2 −√α)y. Equating
∆1 (αy) = α2 y21log y (1 + O( log1 y )) with ∆0 (w) = 2y2 1log y (1 + O( log1 y )) gives α∗ = 2 + O(1/ log y).
Now evaluate the three consistent smooth abstractions for any fixed α ≥ 1 as y → ∞, using
R w dt
R
log(y 2 +(2−α)y)
1
1
−2 log−1 y) and ∞ dt
= log 2 + 2y2−α
y t log t = log
T t2 log t = T log T + O( T (log T )2 ):
log y
log y + O(y
log w
0 (w)
• Zero-remainder Mertens benchmark (M0 (t) = eγ log t, R ≡ 0): Here log M
M0 (y) = log log y ,

and the prime-power truncation factor contributes
1
1
− αy log
y + O( y(log y)2 ). Summing gives
IMert
α
1
log
= 1− −
2
2
α


Rw

R αy
−2 dt
−3 dt
αy log(1 − t ) log t + y log(1 − t ) log t =

1
1
+O
.
y log y
y(log y)2


By constructive AM–GM (Lean 4 Theorem 43: ( α2 + α1 )2 ≥ 2), 1 − α2 − α1 attains its unique
√
√
√
maximum 1− 2 < 0 at α = 2. Multiplying by 2 and substituting y = log z (log y = 12 log log z)
√
yields (5), with 4( 2 − 1) ∈ (1.656, 1.657) (Lean 4 Theorem 44, cert13), which is strictly < 2 for
all sufficiently large y ≥ y0 .
• Pure smooth prime-density model (dπsm (t) = dt/ log t alone): Because log(1 + t−1 + t−2 ) =
t−1 + 12 t−2 + O(t−3 ) on [y, αy] and log(1 + t−1 ) = t−1 − 21 t−2 + O(t−3 ) on (αy, w], integrating
1
directly against dt/ log t adds + 2y log
y relative to M0 (w)/M0 (y), yielding
1
1
1
1
α 1
1−
−
+O
Jπ [e] − log 2 = 1 − +
2
2
α
2α y log y
y(log y)2


3 α
1
1
1
=
− −
+O
.
2
2
α y log y
y(log y)2
√
√
√
2
1
3
At α = 2 this yields the positive surplus 3/2−
y log y + O( y(log y)2 ) > 0 ( 2 − 2 ∈ (0.0857, 0.0858),
Lean 4 Theorem 45, cert13).
• Chebyshev-biased smooth prime-power model (dΠsm (t) = dt/ log t): When Π(t) = li(t) (zero
zeta-zero oscillations, so πsm (t) = li(t) − 12 li(t1/2 ) − . . . ), the Stieltjes identity (13) proved in
1
Section 4.2 gives u ≡ 0 and RΠ (y) = + √y 1log y + O( √y(log
), forcing log(IΠ [e∗ ]/2) = − √y 1log y +
y)2


1
O( √y(log
) < 0 for all y ≥ y0 , dominating the O((y log y)−1 ) prime-power gain (cert13).
y)2

4.2

Proof of Theorem 1.3(b): RH w-Shrinking and Complete Landau–Mellin
Proof

Proof of Theorem 1.3(b). For y > 2 and any 0 ≤ ∆ < y 2 /2, let w = w∆ (y) be the largest prime
Q
satisfying θ(w) − θ(y) ≤ y 2 − ∆, and define the squarefree integer z = z∆ (y) := y<p≤w p. Since
2
2
2
2 2
2
y < p is strict, log z = θ(w) − θ(y)
p ≤ y − ∆, so∆the exact identity (2y − ∆) − 4y (y − ∆) = ∆ ≥ 0
(Lean 4 Theorem 46) implies y 2 − ∆ ≤ y − 2y and hence
P − (z) > y ≥
Writing M (x) :=

−1 −1
p≤x (1 − p )

Q

p

log z +

∆
.
2y

(10)

and log M (x) = log log x + γ + R(x), we have I(z) =

M (w) Q
M (y)

P
1
−2
−2
y<p≤w (1 − p ). Since
y<p≤w log(1 − p ) = O( y log y ),

I(z)
1
log
= −R(y) + R(w) + log log w − log log y − log 2 + O
.
2
y log y


(11)

√
Case 1: Θ = 1/2 (Riemann Hypothesis). Under RH, θ(t) = t + O( t(log t)2 ) and R(w) =
√
√
O((log w)/ w). By Diamond–Pintz [2, Theorem 1.1], M (y) − eγ log y = Ω± ((log log log y)/ y),
12


√ log log yk
i.e., there exists a constant c1 > 0 and a sequence yk → ∞ along which −R(yk ) ≥ c1 log
yk log yk

(already overcoming the built-in + √y 1log y Chebyshev bias inside R(y)). Along y = yk , choose
∆ := c1 y 3/2 log log log y. Then:
1. By maximality of w, 0 ≤ (y 2 − ∆) − (θ(w) − θ(y)) < log pnext = O(log w) (by √
Bertrand’s
postulate, pnext < 2w), so θ(w) = y 2 − ∆ + θ(y) + O(log w) and RH (θ(t) = t + O( t(log t)2 ))
2
give w = y 2 (1 − y∆2 + O( (logyy) ));
2. Taking log and log log gives
∆
∆2
log y
log log w − log log y − log 2 = − 2
+O 4
+
2y log y
y log y
y

!

=−

c1 log log log y
log y
,
+O
√
2
y log y
y


where the log y denominators match identically with no extra 1/ log y loss;
3. Substituting into (11) with R(w) = O((log y)/y) yields
log

I(z)
c1 log log log y
log y
≥
+O
√
2
2
y log y
y


>0

for all sufficiently large k, so z is squarefree and abundant;
√
√
∆
4. By (10), 2y
= c21 y log log log y, and since log z = y 2 (1 − o(1)) gives y = (1 + o(1))(log z)1/4
and log log log y = (1 + o(1)) log log log log z, setting c0 := c1 /4 > 0 yields (6) for all sufficiently
large k.
Case
2: Θ ∈ (1/2, 1) (Quasi-Riemann Hypothesis). Here we take ∆ = 0, so P − (z(y)) > y ≥
p
log z(y) unconditionally. We give the complete argument in five explicit steps.
Step 1 (Explicit domination margins). Since 1/2 < Θ < 1, put
1
η0 := min Θ − , 1 − Θ > 0,
2


ε :=

η0
> 0,
6

σ∗ := (Θ − 1) −

η0
.
2

Then all three strict inequalities hold simultaneously (verified constructively for every rational
Θ ∈ (1/2, 1) in Lean 4 Theorems 47–48, cert14):
1
σ∗ > − ,
2

σ∗ > 2(Θ − 1) + 2ε,

σ∗ < Θ − 1.

(12)

Indeed, σ∗ + 12 = (Θ − 12 ) − η20 ≥ η20 > 0, σ∗ − (2(Θ − 1) + 2ε) = (1 − Θ) − 5η60 ≥ η60 > 0, and
(Θ − 1) − σ∗ = η20 > 0.
Step 2 (Exact Stieltjes decomposition of R(y) and upper-cutoff remainder). By the standard
explicit formula under Θ < 1 [5, Theorem 13.2 and Corollary 13.14], θ(t) = t + Oε (tRΘ+ε ) and
Π(t) − li(t) = Oε (tΘ+ε ), so |u(t)| = Oε (tΘ−1+ε ) with Θ − 1 + ε < 0. Hence H(x) = x∞ h(t) dt
converges absolutely for all x ≥ 0 with H ′ (x) = −h(x) a.e. and H(x) = Oε (e(Θ−1+ε)x ). Expanding
P
log M (y) via Π(t) = pk ≤t 1/k:
log M (y) =

∞
XX
1
p≤y k=1

kp

=
k

X
dΠ(t)
1
+
.
t
kpk
2−
k

Z y

p≤y<p
k≥2

In the cross-boundary sum, the k = 2 terms give

1
1
√ 1
y<p≤y 2p2 = y log y + O( √y(log y)2 ) by partial
summation with the prime number theorem, while k ≥ 3 contributes O(y −2/3 / log y). Substituting
√

P

Π(t) = li(t) + tu(t) (using the offset convention li(2) = Π(2− ) = 0, which eliminates any [1, 2]
boundary error) and integrating by parts:
Z y

dΠ(t)
=
−
t
2

Z y
2

dt
+
t log t

Z y

d(tu(t))
= log log y − log log 2 + u(y) +
−
t
2

13

Z ∞
2

u(t)
dt −
t

Z ∞
y

u(t)
dt.
t


Taking y → ∞ against Mertens’ theorem log M (y) − log log y → γ identifies the constant exactly:
H(0) =

Z ∞
0

h(x) dx =

Z ∞
1

u(t)
dt =
t

Z ∞
2

u(t)
dt = γ + log log 2 = E(0),
t

using u(t) ≡ 0 on [1, 2) (which would fail if principal-value li(t) = p.v. 0t du/ log u were used, since
R
p.v. li(2) ≈ 1.04516 ̸= 0). Therefore, with g0 (log y) = h(log y) − H(log y) = u(y) − y∞ u(t)
t dt, we
obtain the exact Stieltjes decomposition
R

1
1
+O √
R(y) = g0 (log y) + √
y log y
y(log y)2

!

(13)

.

At the upper cutoff w, maximality gives 0 ≤ y 2 − (θ(w) − θ(y)) < log pnext = O(log w) (by
Bertrand’s postulate), so θ(w) = y 2 + θ(y) + O(log w) with θ(t) = t + Oε (tΘ+ε ) and 2Θ > 1 yields
w = y 2 (1+Oε (y 2(Θ−1)+2ε )), whence log log w −log log y −log 2 = Oε (y 2(Θ−1)+2ε / log y). Furthermore,
inserting |u(t)| = Oε (tΘ−1+ε ) into (13) at w ≍ y 2 gives R(w) = Oε (wΘ−1+ε ) = Oε (y 2(Θ−1)+2ε ) (since
Θ − 1 > −1/2). Substituting into (11) gives
I(z(y))
1
log
= −g0 (log y) + Oε √
+ y 2(Θ−1)+2ε .
2
y log y
!

(14)

Step 3 (Exact Laplace–Mellin transform ofR h, H, g0 for Re s > 0). For Re s > 0, substituting t = ex
and using u(t) = 0 on [1, 2) gives L[h](s) = 2∞ t−s−2 (Π(t) − li(t)) dt. Integrating by parts on [2, ∞)
(boundary terms vanish at t = 2 since Π(2− ) = li(2) = 0 and at ∞ since Π(t), li(t) = O(t/ log t)):
∞
1
1
L[h](s) =
t−s−1 dΠ(t) −
−
s+1 2
s+1
log ζ(s + 1) − E1 (s log 2)
=
,
s+1

Z

where

R ∞ −s−1
2− t

E1 (s log 2) :=

dΠ(t) =

R∞

log 2 e

P

1
p,k≥1 kpk(s+1)

Z ∞

t−s−1

2

dt
log t

= log ζ(s + 1) and the exponential integral satisfies

R
−su du = −γ − log(s log 2) + s log 2 1−e−v dv for Re s > 0. Subtracting yields
0
u
v

log(sζ(s + 1)) + E(s)
L[h](s) =
,
s+1

E(s) := γ + log log 2 −

Z s log 2
0

1 − e−v
dv.
v

R
Note that E(s) is entire on C. Integrating L[H](s) = 0∞ e−sx H(x) dx by parts using H ′ (x) = −h(x)

and H(x) → 0 gives L[H](s) = (H(0) − L[h](s))/s, so

(s + 1)L[h](s) − H(0)
s
log(sζ(s + 1)) + E(s) − H(0)
=
s

G(s) := L[g0 ](s) = L[h](s) − L[H](s) =

(15)
(Re s > 0).

Step 4 (Holomorphy on a neighborhood of (−1, ∞) and non-continuation to {Re s > σ∗ }). The
function sζ(s + 1) is entire on C and strictly positive on the entire real ray (−1, ∞): for s > 0,
ζ(s + 1) > 0; at s = 0, lims→0 sζ(s + 1) = 1 > 0; and for −1 < s < 0, the alternating Dirichlet eta
P
n−1 n−(s+1) > 0 has 1 − 2−s < 0, forcing ζ(s + 1) < 0 and thus
series (1 − 2−s )ζ(s + 1) = ∞
n=1 (−1)
sζ(s + 1) > 0. Hence there exists a simply connected open neighborhood U ⊂ C of (−1, ∞) on
which Re(sζ(s + 1)) > 0, so the principal logarithm log(sζ(s + 1)) is holomorphic on U . At s = 0,
log(sζ(s + 1)) = γs + O(s2 ) and E(s) − H(0) = −(log 2)s + O(s2 ) both vanish, making s = 0 a
removable singularity of G(s) (with G(0) = γ − log 2). Thus G(s) extends holomorphically to the
open neighborhood U of (−1, ∞).
On the other hand, we claim G(s) cannot extend holomorphically to the open half-plane
Ω := {s ∈ C : Re s > σ∗ }. Indeed, suppose for contradiction that G were holomorphic on Ω. Since
σ∗ + 1 < Θ = sup{Re ρ : ζ(ρ) = 0}, there exists a nontrivial zero ρ0 = β0 + iγ0 of ζ with β0 > σ∗ + 1,
14


(a) Theorem 3(a): Exact Smooth-Model Comparison at c = 1

(b) Theorem 3(b): Oscillation Dominance under Θ < 1

0.2

10−2

Magnitude in log(I(z)/2)

Scaled coefficient (ylog y)log(I/2)

+0.0858 (surplus)

0.0

−0.2
−0.4142 (deficit)

−0.4

Pure dπsm = dt/log t: 32 − α2 − 1α
Zero-rem. Mertens (R ≡ 0): 1 − α2 − 1α

10−4

10−6

10−8
Landau--Mellin Ω + (y σ * ) (Θ = 34 , σ * = − 38 )

10−10

*

√

Unique optimum α = 2

1.0

1.2

1.4

10−14

1.6

1.8

2.0

2.2

log y
RH Diamond--Pintz log log
log y
√

10−12

Abundance threshold log(I/2) = 0

−0.6

5
)
Upper-cutoff error y 2(Θ − 1) + 2ε (− 12

2.4

Chebyshev bias

y

1
y log y

y
RH upper-cutoff log
y
2 −1
Smooth Mertens deficit √ylog
y

4

Exponent-2 cutoff ratio α = t1/y

√

6

8

10

12

log10 y (with y = √ log z )

Figure 3: (a) Exact comparison of √
smooth models at c = 1 (Theorem 1.3(a)): zero-remainder
α
1
Mertens benchmark (1 − 2 − α ≤ 1 − 2 < 0, deficit) vs. pure smooth prime density dπsm = dt/ log t
√
√
( 32 − α2 − α1 ≤ 32 − 2 > 0, surplus), both uniquely maximized at α∗ = 2. (b) Scale separation at c = 1
under Θ < 1 (Theorem 1.3(b)): Landau–Mellin Ω+ (y σ∗ ) (illustrated for Θ = 3/4, σ∗ = −3/8) and
RH Diamond–Pintz oscillations strictly dominate both the Chebyshev bias √y 1log y and upper-cutoff
remainders.
so s0 := ρ0 − 1 ∈ Ω. Define F (s) := exp(sG(s) − E(s) + H(0)) on Ω. Because G is holomorphic
on Ω and E is entire, F is holomorphic and nowhere vanishing on Ω. Yet on the open subset
{Re s > 0} ⊂ Ω (as σ∗ < Θ − 1 < 0), equation (15) gives F (s) = sζ(s + 1). Since both F (s) and
sζ(s + 1) are holomorphic on the connected open set Ω, the identity theorem forces F (s) = sζ(s + 1)
for all s ∈ Ω. Evaluating at s0 = ρ0 − 1 ∈ Ω gives 0 ̸= F (s0 ) = (ρ0 − 1)ζ(ρ0 ) = 0, a contradiction.
Step 5 (Landau’s theorem and domination over both error terms). Suppose for contradiction that
−g0 (x) ≤ Ceσ∗ x for all x ≥ x0 (for some C > 0, x0 ≥ 0), so f (x) := g0 (x) + Ceσ∗ x ≥ 0 on [x0 , ∞).
For Re s > 0,
Φ(s) :=

Z ∞
x0

e−sx f (x) dx = G(s) −

Z x0
0

e−sx g0 (x) dx + C

e(σ∗ −s)x0
.
s − σ∗

Because 0x0 e−sx g0 (x) dx is entire and G(s) is holomorphic on the open neighborhood U of (−1, ∞) ⊃
(σ∗ , ∞), the function Φ(s) is holomorphic at every real point s > σ∗ . By Landau’s theorem for Laplace
transforms of nonnegative locally integrable functions [5, Lemma 15.1], the abscissa of convergence
R
(σ∗ −s)x
of Φ(s) is at most σ∗ , so Φ(s)—and therefore G(s) = Φ(s) + 0x0 e−sx g0 (x) dx − C e s−σ∗ 0 —extends
holomorphically to the entire half-plane Ω = {Re s > σ∗ }, contradicting Step 4.
Hence −g0 (log y) = Ω+ (y σ∗ ): there exists an unbounded sequence yk → ∞ along which
−1/2
2(Θ−1)+2ε
−g0 (log yk ) ≥ ykσ∗ . By (12), both O(yk (log yk )−1 ) and Oε (yk
) are o(ykσ∗ ). Equation (14)
1 σ∗
therefore gives log(I(z(yk ))/2) ≥ 2 yk > 0 for all sufficiently
p large k, producing infinitely many
−
squarefree abundant integers z(yk ) with P (z(yk )) > yk ≥ log z(yk ).
R

5

Formal Verification, Trust Boundary, and Reproducibility

All verification artifacts are bundled directly in this release (lean/, src/, tests/, data/, scripts/):
• Standalone Lean 4.36.0 (lean/AbundanceFactoringV2.lean): Pure Init-only (0 external
imports), compiled cleanly with lean -DwarningAsError=true (0 warnings, exit code 0), auditing
50 public theorems via #print axioms into data/lean_axioms_audit.txt with 0 sorryAx,
0 Classical.choice, and 0 Lean.ofReduceBool (only constructive [propext, Quot.sound]
or zero axioms).
15


Table 2: Explicit Formal-Verification Trust Boundary for ARR-2026-1ZVBB45HG78WNVDH v2.
Lean 4.36.0 formalizes the finite algebraic, inductive, combinatorial, and rational-bracket lemmas;
matrix perturbation analysis and analytic number theory are proved analytically in Sections 2–4.
Result

Mechanically Verified in
Lean 4.36.0 (50 Audited Theorems)
& Exact-Q/Z Python

Proved Analytically in PDF / Imported
from Literature (Not in Lean 4)

Theorem 1.1(a)
(Lemma 3.2)

Odd-square tail bound (∀J ≥ 2),
telescoping sum, floor recovery, universal
gap-3 failure for odd p ≥ 5, p = 3
exclusion (Thms 1–10; cert01–03).
Universal midFact(ℓ) minimality, B ℓ−2
cancellation, K2 < 231 (peak 13),
K3 < 253 (peak 21), 312 > 219 , M ≥ 1
safety, Table 1 sandwich, ℓ ≤ 2B ℓ
(Thms 11–27, 50; cert04–09, 15–16).
Linear-J sufficiency, M ≥ 1 safety, k = 2
constants (8, 576 < 210 ), twin-prime gap
ρ = q1 ≥ 2, composite ≥ 3q1
(Thms 28–32, 49; cert09–10).
323
· 19
= 160
> 2,
Rational margins 17
4
40
17
9
−
2
=
,
15/2
>
1,
pow-2
ceiling
4
4
sandwich, coarse k ≤ 4 criterion
(Thms 33–38; cert11).
Discrete concavity
(pa+3 − 1)(pa+1 − 1) < (pa+2 − 1)2 ,
denominator monotonicity,
y 2 + y < y 3 ≤ y y (∀y ≥ 3),
√ y=2
breakdown, AM–GM at 2,
Mertens/pure-π brackets (Thms 39–45;
cert12–13).
Exact RH w-shrinking
(2y 2 − ∆)2 ≥ 4y 2 (y 2 − ∆) and universal
(η0 , ε, σ∗ ) margins for all rational
Θ ∈ (1/2, 1) (Thms 46–48; cert14).

Euler product identity (7) and Bernoulli union
bound on finite prime products.

Theorem 1.1(b)
(19× Hankel)

Theorem 1.2(a)
(ω(n) ≤ k)

Theorem 1.2(b)
(BHP sieve)

Theorem 1.3(a)
(Smooth c = 1)

Theorem 1.3(b)
(Θ < 1)

Matrix ∞-norm perturbation theorem
(∥Ã−1 ∥∞ ≤ 2∥A−1 ∥∞ ), rational elimination [3],
polynomial factoring [4], and Shunia [6] reduction
complexity.
Exact 2k-sum nonadaptive Algorithm 2 loop and
binary-search complexity coupling with [6,
Theorem 1.2].
Baker–Harman–Pintz prime-gap theorem [1],
asymptotic x ≥ x0 thresholds, and Algorithm 1
correctness [6].
Measure-theoretic bathtub optimality on [y, ∞) and
asymptotic integral expansions as y → ∞.

Diamond–Pintz oscillation [2], explicit formula [5],
Stieltjes Mertens decomposition, Laplace–Mellin
identity, identity theorem, and Landau’s
theorem [5].

• Zero-Float Exact-Q/Z Verifier (src/verify_abundance_factoring_v2.py): Pure Python
standard library only (fractions.Fraction and arbitrary-precision integers), with self-enforced
AST_AUDIT = (0, 0, 0) (zero float literals, zero float calls/names, zero float-module imports).
Generates 16 deterministic SHA-256 certificates (printed verbatim in Table 3) with manifest hash
c866f03999cea779c977b3c66656e297f1d42be13c1be6e2890c2944fedc1770.
• Adversarial Test Suite (tests/test_abundance_factoring_v2.py): 172 passing tests
under pytest -W error, covering the AST audit, Lemma 3.2 sweeps and w = 2p gap-3 sharpness,
K2 /K3 peaks, M = 1 safety, exact rational Vandermonde/Hankel inversion, end-to-end zero-float
factorization (including twin primes up to 10007 · 10009), BHP fine/coarse checks, marginal-return
concavity, non-asymptotic y ≥ 3 exclusion, RH w-shrinking, and Landau–Mellin margins.

6

Conclusion and Open Problem

We have established sharp quantitative improvements across every component of Shunia’s deterministic abundance-oracle factorization framework [6] (16× Lemma 3.2 threshold with exact gap-3
sharpness on w = 2p, p ≥ 5; 19× asymptotic leading-order rescaled-Vandermonde contraction and
361× asymptotic query bit-length shrinkage; linear-J bounded-ω(n) collapse; and 7.5-degree BHP
sieve compression) and delivered a complete, self-contained conditional resolution of the c = 1
roughness endpoint under any quasi-Riemann Hypothesis Θ < 1, together with an exact continuous
variational analysis of smooth-density benchmarks.
Open Problem 6.1 (Unconditional c = 1 Roughness Endpoint (Θ = 1)). Determine
16


Table 3: Verbatim SHA-256 digests of all 16 exact zero-float certificates and their deterministic
manifest generated by src/verify_abundance_factoring_v2.py (AST_AUDIT = (0, 0, 0)).
Certificate file (data/certificates/)

Exact SHA-256 digest

cert01_lemma32_odd_tail_bound.json
cert02_lemma32_sharp_threshold_sweep.json
cert03_lemma32_sharpness_witnesses.json
cert04_k2_universal_constant.json
cert05_k3_universal_constant.json
cert06_19x_exponent_contraction.json
cert07_log_gap_3q1_adversarial.json
cert08_rescaled_vandermonde_exact_check.json
cert09_end_to_end_exact_reconstruction.json
cert10_bounded_omega2_linear_J.json
cert11_sieve_exponent_compression.json
cert12_c1_marginal_return_concavity.json
cert13_c1_smooth_models_and_exact_primes.json
cert14_landau_mellin_explicit_margins.json
cert15_shunia_eq31_n12_exact.json
cert16_rounding_implies_invertibility.json

ba4f24d64c4ff22793fdd5f028e42072951a5ff36e99128561e29b481951e99b
b3be36167bcdd223164dd984ac3f5d648a4c3141210612115d8ec00e35cfd85b
8051368c8c5a3342023df508630ea4f2fd1b3d66cf1b01391e23fab3d8cb23bf
ecdb06a7918efc6caef068ce5b7cc38df66b28202d2e773173185a54d2ef7c24
ba8236b454adcc31473899bf3897091e5e03964117095612e3b3748ba598b973
3840ad339989c1352379d0cc4973deb2e9c508157a90a1888105f7543f0730e1
69dbf3519b42881ad1f385f9a27dfb6d535d861eeddae25071cd27b677fba406
f39899347dc0fdfbfbe6083e0b31753116945f07e4e61d88ed135d93e9573855
d73477f43412af5989cc64aa00b2a47426634258d7d6ab347114496a5647dcd3
07e7c90ea88e3f6da1fcf13cfd89241ce86b6dce1f9da95a78e1e80f3afba5a5
f2ff855a4de8c32be9dc882a3a74460af8f3e7c38d2944f8ca149a3b539a9ed9
72b854e9c7633f0ab265688a34cc6b3a0a435d7ad371508bdab7634f594b49a2
2f509aef3fd44a54880fc1c7883ffa1c37f4b1e2b68e66dc071a4f838ad8f38c
255acae6efbc4ff4305f68567fccc7573b5f618d4e8248cc6e168536785770a2
8c1951ed2085d4e777b1da1f2d8f58d34be87f13396041ad1b1b927c4ae5b56a
41c0152bbd5caf6be6ba194c48666a7e34e65e920c1195eae669ab97f32eff20

MANIFEST.json (deterministic manifest)

c866f03999cea779c977b3c66656e297f1d42be13c1be6e2890c2944fedc1770

unconditionally—without assuming√Θ < 1—whether there exist infinitely many abundant integers z > 1 satisfying P − (z) ≥ log z. In particular, when Θ = 1, the upper-cutoff error
R(w) + (log log w − log log y − log 2) in (11) is no longer automatically subdominant to lower-cutoff
oscillations of −R(y) via 2(Θ − 1) < Θ − 1, so settling the unconditional case requires controlling
cancellations between R(y) and R(w) simultaneously.
AI Assistance Disclosure. The author discloses that Google Antigravity assisted with Version 2
mathematical revision, standalone pure Init-only Lean 4.36.0 proof engineering, zero-float Python
certificate generation, adversarial testing, and LATEX typesetting. All mathematical proofs, formal
artifacts, and numerical certificates were mechanically checked and reviewed by the author, who
retains sole responsibility.

References
[1] R. C. Baker, G. Harman, and J. Pintz. The difference between consecutive primes, II. Proceedings
of the London Mathematical Society (3), 83(3):532–562, 2001.
[2] Harold G. Diamond and János Pintz. Oscillation of Mertens’ product formula. Journal de
Théorie des Nombres de Bordeaux, 21(3):523–533, 2009.
[3] Jack Edmonds. Systems of distinct representatives and linear algebra. Journal of Research of
the National Bureau of Standards, Section B, 71B(4):241–245, 1967.
[4] A. K. Lenstra, H. W. Lenstra, Jr., and L. Lovász. Factoring polynomials with rational coefficients.
Mathematische Annalen, 261(4):515–534, 1982.
[5] Hugh L. Montgomery and Robert C. Vaughan. Multiplicative Number Theory I: Classical
Theory, volume 97 of Cambridge Studies in Advanced Mathematics. Cambridge University Press,
Cambridge, 2007.
[6] Joseph M. Shunia. Deterministic integer factorization from abundance decisions, November 2026.
arXiv:2611.34242v1.

17
