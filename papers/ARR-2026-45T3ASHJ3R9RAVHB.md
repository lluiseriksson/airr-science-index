# Rank-1 Kummer Perturbation Theory, Exact All-K 3-Adic Valuation Law, Universal 2-Adic Frobenius-Kummer Sharpening, and Multi-Opponent Tangent-Number Prime Suppression for Continuous IAC Condorcet Probabilities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-45T3ASHJ3R9RAVHB/](https://airr.science/papers/ARR-2026-45T3ASHJ3R9RAVHB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-45T3ASHJ3R9RAVHB/ARR-2026-45T3ASHJ3R9RAVHB-v2.pdf](https://airr.science/papers/ARR-2026-45T3ASHJ3R9RAVHB/ARR-2026-45T3ASHJ3R9RAVHB-v2.pdf)
- **AIRR Identifier:** `ARR-2026-45T3ASHJ3R9RAVHB` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Combinatorics
- **Keywords:** Condorcet paradox, Impartial Anonymous Culture, p-adic valuation, Kummer carry theorem, Laurent-Xu partial fractions, multivariate splines, Chinese Remainder Theorem, Cauchy residue integration, tangent numbers, Lean 4 formalization, zero-float verification
- **AIRR-RATING-1.4 Screening:** 5.97/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202645t3ashj3r9ravhb.v2](https://n2t.net/ark:/77985/a1arr202645t3ashj3r9ravhb.v2)

## How to Cite

> Lluis Eriksson (2026). Rank-1 Kummer Perturbation Theory, Exact All-K 3-Adic Valuation Law, Universal 2-Adic Frobenius-Kummer Sharpening, and Multi-Opponent Tangent-Number Prime Suppression for Continuous IAC Condorcet Probabilities. AIRR.SCIENCE, ARR-2026-45T3ASHJ3R9RAVHB (v2). https://airr.science/papers/ARR-2026-45T3ASHJ3R9RAVHB/

```bibtex
@article{arr_2026_45t3ashj3r9ravhb,
  author  = {Lluis Eriksson},
  title   = {{Rank-1 Kummer Perturbation Theory, Exact All-K 3-Adic Valuation Law, Universal 2-Adic Frobenius-Kummer Sharpening, and Multi-Opponent Tangent-Number Prime Suppression for Continuous IAC Condorcet Probabilities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-45T3ASHJ3R9RAVHB (v2)},
  url     = {https://airr.science/papers/ARR-2026-45T3ASHJ3R9RAVHB/},
}
```

## Abstract

Let I_{K,m} denote the exact rational probability that a fixed candidate defeats m specified opponents pairwise in a K-candidate continuous Impartial Anonymous Culture (IAC) election (K >= m + 1). For m = 4 (K >= 5, M:= K!/120), the simplex-triangulation bound denom(I_{K,4}) | 12^{K!-1} requires 43 sixty-one-bit primes for Chinese Remainder Theorem (CRT) reconstruction at K = 6, while the per-basis p-adic Laurent-Xu bound 2^{180M-4} 3^{48M-4} of version 1 left unexplained residual exponent gaps of (7,6) at K = 5 and (11,11) at K = 6 and relied on external benchmark data for 3-adic isolation. In this substantially expanded version 2, we completely resolve the 3-adic denominator problem from first principles by discovering a Rank-1 Kummer Perturbation mechanism inside individual basis generating functions. Because every |det A_Y| = 3 basis Y of the constraint matrix M_4 has rank-1 adjugate adj(A_Y) mod 3 = u_Y w_Y^T with full-support left factor u_Y in (F_3^x)^5 and zero non-basis F_3-orthogonal columns, its entire coalesced multivariate generating function collapses into O[[L_Y(u), 3u_1,..., 3u_5]]. Combining this rank-1 collapse with Legendre's factorial identity and Kummer's carry theorem, we prove unconditionally (without reference to any external computation): (1) Exact all-K 3-adic valuation law and leading residue for every K in {5, 6, 7} U {K >= 9}: v_3(denom(I_{K,4})) = (2/5)K! - 4 - v_3(multinomial(48M-5; 6M-1, 6M-1, 6M-1, 6M-1, 24M-1)) and 3^{v_3(denom(I_{K,4}))} I_{K,4} == 2 mu_3(M) != 0 (mod 3), closing the entire 3-adic gap to zero at K = 5 (v_3 = 38, residue 1 mod 3) and K = 6 (v_3 = 273, residue 2 mod 3, blindly matching the external 420-digit numerator of I_{6,4}), predicting unconditionally v_3(denom(I_{7,4})) = 2,003 (residue 2 mod 3), and proving exactness for all K >= 9 via exponential Legendre dominance, while identifying the unique Legendre boundary exception at K = 8 (48M - 9 = 16,119 = 3^4 * 199, unconditional upper bound v_3 <= 16,101); (2) Universal 2-adic Frobenius-Kummer sharpening across all 384 bases in the leading |det|=2, |w_opp|=3 stratum (Subcase A: 128 bases, Subcase B: 256 bases), forcing an unconditional +2-bit gain denom(I_{K,4}) | Q_{v2}(K) = 2^{180M-6} 3^{48M-4-kappa_3(M)}, cutting K = 6 CRT primes from 43 (simplex) and 26 (v1) to 25 (compression > 10^{322}); (3) Complete self-contained coalesced Laurent-Xu proof (with wall extension to x_4), independent zero-float 4D Cauchy residue verification in Q(i) across three Dirichlet profiles (beta_unit, beta_asym, and beta_tier achieving exact v_3 = 5 = 6 - 1), multi-opponent classification of M_2, M_3, and M_5 (explicit strictly interior |det|=5 basis), and universal odd-m tangent-number prime suppression via F_odd(t) = tanh(t) F_even(t) annihilating v_5(denom(I_{K,5})) = 0 for all K >= 6. Verified by 18 standalone zero-Mathlib Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorryAx, 0 Lean.ofReduceBool), 5,214 AST-audited zero-float Python assertions (17,363 AST nodes), and 6 adversarial pytest suites.

## Full Text

Rank-1 Kummer Perturbation Theory, Exact All-K
3-Adic Valuation Law, Universal 2-Adic
Frobenius–Kummer Sharpening, and Multi-Opponent
Tangent-Number Prime Suppression for Continuous
IAC Condorcet Probabilities
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 6, 2026
Abstract
Let IK,m denote the exact rational probability that a fixed candidate defeats m specified
opponents pairwise in a K-candidate continuous Impartial Anonymous Culture (IAC) election
(K ≥m + 1).
For m = 4 (K ≥5, M := K!/120), the simplex-triangulation bound
denom(IK,4) | 12K!−1 requires 43 sixty-one-bit primes for Chinese Remainder Theorem (CRT)
reconstruction at K = 6, while the per-basis p-adic Laurent–Xu bound 2180M−4348M−4 of
version 1 left unexplained residual exponent gaps of (7, 6) at K = 5 and (11, 11) at K = 6
and relied on external benchmark data for 3-adic isolation.
In this substantially expanded version 2, we completely resolve the 3-adic denominator
problem from first principles by discovering a Rank-1 Kummer Perturbation mechanism
inside individual basis generating functions. Because every | det AY | = 3 basis Y of the
constraint matrix M4 has rank-1 adjugate adj(AY ) mod 3 = ˜uY wT
Y with full-support left
factor ˜uY ∈(F×
3 )5 and zero non-basis F3-orthogonal columns, its entire coalesced multivariate
generating function collapses into O[[LY (u), 3u1, . . . , 3u5]]. Combining this rank-1 collapse
with Legendre’s factorial identity and Kummer’s carry theorem, we prove unconditionally
(without reference to any external computation):
1. Exact all-K 3-adic valuation law and leading residue (K ≥5, K̸ = 8): For
every integer K ∈{5, 6, 7} ∪{K ≥9},
v3
denom(IK,4)

= 2
5K! −4 −v3

48M −5
6M −1, 6M −1, 6M −1, 6M −1, 24M −1

,
and 3v3(denom(IK,4)) IK,4 ≡2 µ3(M)̸ ≡0 (mod 3), where µ3(M) is the 3-free part of
the multinomial coefficient modulo 3. This closes the entire 3-adic gap to zero at
K = 5 (v3 = 38, residue 1 mod 3) and K = 6 (v3 = 273, residue 2 mod 3, blindly
matching the external 420-digit numerator of I6,4), yields the exact unconditional
prediction v3(denom(I7,4)) = 2,003 (residue 2 mod 3), and proves exactness for all
K ≥9 via exponential Legendre dominance (3v3(K!) −4 > 2 digits3(K!)). At the unique
Legendre boundary exception K = 8 (48M −9 = 16,119 = 34 · 199), we still obtain the
unconditional upper bound v3(denom(I8,4)) ≤16,101.
2. Universal 2-adic Frobenius–Kummer sharpening: Across all 384 bases in the
leading | det | = 2, |wopp| = 3 stratum (partitioned into Subcase A, 128 bases, and
Subcase B, 256 bases), even-multiplicity Frobenius lifting together with 2-adic Kummer
carries forces an unconditional +2-bit gain for every K ≥5, yielding denom(IK,4) |
Qv2(K) := 2180M−6 · 348M−4−κ3(M). At K = 6, Qv2(6) = 210743273 < (261 −1)25
compresses 12719 by 23643446 > 10322 and cuts 61-bit CRT primes from 43 (simplex)
and 26 (v1) to 25.
1
AIRR.SCIENCE  ·  ARR-2026-45T3ASHJ3R9RAVHB v2  [Mathematics]  6 Dec 2026


3. Independent 4D Cauchy residue verification and multi-opponent prime
suppression: We give a complete self-contained proof of the coalesced Laurent–Xu
identity (including polynomial wall extension to x4), independently validate three
Dirichlet profiles (βunit, βasym, and a new profile βtier achieving exact v3 = 5 = 6 −1)
via a zero-float 4-dimensional Cauchy residue integrator in Q(i) that uses no Laurent–
Xu bases or shifts, classify M2 and M3, exhibit an explicit strictly interior | det | = 5
basis of M5, and prove via Fodd(t) = tanh(t)Feven(t) that tangent-number sign-moment
reduction annihilates v5(denom(IK,5)) = 0 for all K ≥6.
Eighteen standalone zero-Mathlib Lean 4.36.0 theorems (including matrix-level det5 = 0
proofs, universal Legendre and 2-adic Kummer theorems, and the infinite K ≥9 proof)
and a 17,363-node AST-audited zero-float Python suite with 5,214 exact assertions and 6/6
adversarial pytest suites verify all discrete, algebraic, and computational pillars.
1
Introduction and Main Results
Under the continuous Impartial Anonymous Culture (IAC) model of social choice theory [6, 5,
10, 8, 9], a K-candidate electorate is represented by a vector u = (uπ)π∈SK drawn uniformly
from the standard (K! −1)-dimensional simplex ∆K!−1 = {u ∈RK!
≥0 : P
π∈SK uπ = 1}. For
1 ≤m ≤K −1, let IK,m be the exact rational probability that a fixed candidate c0 defeats
m specified opponents c1, . . . , cm in pairwise majority comparisons; then WK := IK,K−1 is the
probability that c0 is the Condorcet winner, and LK := 1 −KWK is the probability of the
Condorcet paradox.
For K = 6, sign-moment symmetry reduces L6 directly to I6,2 and I6,4 via L6 = 15(I6,2 −
I6,4) −2. Modular computation of I6,4 via truncated-power basis sums [3] relied on a simplex-
triangulation denominator bound denom(IK,4) | Qsimp(K) := 12K!−1 = 2240M−23120M−1 (where
M := K!/120), which spans 776 decimal digits at K = 6 and requires 43 sixty-one-bit primes for
Chinese Remainder Theorem (CRT) rational reconstruction.
In version 1 of this work, we developed a per-basis p-adic Laurent–Xu framework over the ring
of integers O of Qur
p , proving the Hadamard bound | det AY | ≤3 and a complete F2/F3-cokernel
classification that lowered the universal envelope to Qv1(K) = 2180M−4348M−4 (26 primes at
K = 6). However, version 1 left open two fundamental mathematical problems: (i) why the true
reduced denominators at K = 5 (2169338) and K = 6 (210653273) lay strictly below Qv1(K) by
gaps of (7, 6) and (11, 11) respectively—which version 1 conjectured to arise from inter-basis
cancellation—and (ii) whether 3-adic dominance of the two S4-invariant simplices Y± could be
established unconditionally without citing an externally computed value of v3(denom(I6,4)).
Key discovery of version 2.
Contrary to the inter-basis cancellation conjecture of version 1,
the entire 3-adic gap—6 trits at K = 5 and 11 trits at K = 6—occurs inside each individual
basis Y+ and Y−. Rewriting the coalesced Laurent–Xu sum for a basis Y as a single multivari-
ate monomial extraction (Proposition 2.6) reveals that whenever | det AY | = p, the adjugate
adj(AY ) mod p = ˜uY wT
Y has rank 1. For every | det AY | = 3 basis of M4, all 15 non-basis
columns are non-orthogonal to wY modulo 3, collapsing the entire 16-factor product modulo 3
into a univariate function of the single linear form LY (u) = P5
i=1 ˜uY,iui, perturbed only by 3O[u].
Applying Kummer’s carry theorem [7] and Legendre’s factorial identity yields an exact p-adic
valuation gain κ3(M)—and whenever the unperturbed (b = 0) minimizer is strictly unique, the
shift parameter Λ(c) cancels identically modulo 3, giving an unconditional exact formula for
v3(denom(IK,4)) and its leading residue modulo 3 for every K ≥5, K̸ = 8!
Theorem 1.1 (Rank-1 Kummer Perturbation Bound and Exact All-K 3-Adic Law). For every
integer K ≥5, set M := K!/120 ∈Z≥1, A(M) := 48M −5, and define the pure 3-adic Kummer
2


exponent
κpure
3
(M) := v3

48M −5
6M −1, 6M −1, 6M −1, 6M −1, 24M −1

= 4 s3(6M −1) + s3(24M −1) −s3(48M −5)
2
,
(1)
and the Rank-1 Kummer perturbation exponent
κ3(M) :=
min
0≤b1,...,b4≤6M−1
0≤b5≤24M−1
" 5
X
i=1
bi + v3
 
48M −5 −P5
i=1 bi
6M −1 −b1, . . . , 24M −1 −b5
!#
.
(2)
1. (Universal sharpened envelope.) For every K ≥5, no prime p ≥5 divides denom(IK,4),
and
denom(IK,4)


 Qv2(K) := 2180M−6 · 348M−4−κ3(M).
(3)
At K = 6 (M = 6, κ3(6) = 11), Qv2(6) = 210743273 < (261 −1)25 compresses 12719 by
23643446 > 10322 and reduces the number of 61-bit CRT primes from 43 (simplex) and 26
(v1) to 25. At K = 5 (M = 1, κ3(1) = 6), Qv2(5) = 2174338 < (261 −1)4 compresses 12119
by 264381 > 8.1 × 1057 and cuts 61-bit CRT primes from 7 (simplex) and 5 (v1) to 4.
2. (Unconditional exact all-K 3-adic valuation law for K̸ = 8.) For every K ∈{5, 6, 7} ∪
{K ∈Z : K ≥9}, the unique minimizer in (2) is b = 0 (so κ3(M) = κpure
3
(M)), and
unconditionally
v3
denom(IK,4)

= 48M −4 −κpure
3
(M)
= 2
5K! −4 −v3
 
2
5K! −5
1
20K! −1,
1
20K! −1,
1
20K! −1,
1
20K! −1, 1
5K! −1
!
,
(4)
with exact leading 3-adic residue
3v3(denom(IK,4)) IK,4 ≡2 µ3(M)̸ ≡0
(mod 3),
µ3(M) :=
48M−5
6M−1, 6M−1, 6M−1, 6M−1, 24M−1

3κpure
3
(M)
mod 3.
(5)
In particular, unconditionally:
v3(denom(I5,4)) = 38 (res. 1 mod 3),
v3(denom(I6,4)) = 273 (res. 2 mod 3),
v3(denom(I7,4)) = 2,003 (res. 2 mod 3),
v3(denom(I9,4)) = 145,117,
v3(denom(I10,4)) = 1,451,485,
and (4) holds with zero gap for every K ≥9.
3. (Unique Legendre boundary exception K = 8.) At K = 8 (M = 336, A = 16,123), the
identity 48M −9 = 16,119 = 34 ·199 creates a boundary tie at |b| = 5 (s3(16118)+16118 =
s3(16123) + 16123), while still satisfying κ3(336) = κpure
3
(336) = 23 and the unconditional
upper bound v3(denom(I8,4)) ≤16,101.
Theorem 1.2 (Hadamard Bound, Fp-Cokernel Classification, and Subcase A/B Partition). Let
M4 ∈{0, 1}5×20 be the constraint matrix of P4 (Definition 2.1), and let AY be any nonsingular
5 × 5 submatrix of M4 with s slack columns.
1. (Hadamard bound.) Always | det AY | ≤3; | det AY | = 3 =⇒s = 0; and | det AY | =
2 =⇒s ≤1.
3


2. (F2-cokernel classification and Subcase A/B structure.) If | det AY | = 2, the cokernel line
w ∈F5
2 \ {0} spanning ker(AT
Y mod 2) has opponent weight |wopp| ∈{3, 4}, partitioning
all 448 | det | = 2 bases into three per-basis strata: |wopp| = 3 (8 lines, 384 bases, 280
feasible, 40 strictly interior, E2 = 180M −4); w = (0, 1, 1, 1, 1) (32 bases, all feasible,
E2 = 72M −4); and w = (1, 1, 1, 1, 1) (32 bases, all feasible, E2 = 48M −4). Furthermore,
the 384 leading-stratum bases partition cleanly into:
 Subcase A (128 bases, 88 feasible): the unique F2-orthogonal slack B0 lies in Y ; all 4
non-basis orthogonal columns are subsets (even multiplicity), and all 4 subset columns
of Y lie in supp(uY );
 Subcase B (256 bases, 192 feasible): B0 /∈Y , all 5 columns of Y are subsets with
| supp(uY )| = 4, and A−1
Y aB0 mod 2 has support on exactly one on-support and one
off-support coordinate.
3. (F3-cokernel bijection and zero-orthogonal rank-1 property.) The map Y 7→ker(AT
Y mod 3)
is a bijection between all 16 bases with | det AY | = 3 and 16 distinct lines in P(F5
3) with
w1, w2, w3, w4 ∈{±1}. Every one of these 16 bases is strictly interior (A−1
Y x4 > 0), has
zero non-basis F3-orthogonal columns, and has full-support left factor ˜uY ∈(F×
3 )5, forming
three (S4 × Z2)-orbits: Y± (2 bases, E3 = 48M −4), 3-vs-1 (8 bases, E3 = 42M −4), and
2-vs-2 (6 bases, E3 = 28M −4).
Theorem 1.3 (Multi-Opponent Prime Envelope and Universal Odd-m Tangent-Number Sup-
pression). Let Mm ∈{0, 1}(m+1)×(2m+m) be the m-opponent IAC constraint matrix (K ≥m + 1,
Mm := K!/(m + 1)!).
1. (m = 2 and m = 3.) M2 is totally unimodular (16 nonsingular, 11 feasible, 3 strictly
interior bases; E2 = 6M2 −1, denom(IK,2) | 2K!−1). M3 has 208 unimodular bases and
exactly 2 bases T± with | det | = 2 (150 feasible, 6 strictly interior; E2 = 36M3 −4),
excluding all odd primes from denom(IK,3).
2. (m = 5 explicit | det | = 5 basis.) By Ehlich’s determinant bound [4], every 6 × 6 submatrix
of M5 satisfies | det AY | ≤5, and this bound is attained by the explicit strictly interior
basis
Y (5) =

∅, {1, 2}, {1, 3}, {2, 3, 4}, {2, 3, 5}, {1, 4, 5}
	
,
det AY (5) = 5,
with A−1
Y (5)x5 = ( 1
10, 1
10, 1
10, 1
5, 1
5, 3
10)T > 0.
3. (Universal odd-m tangent-number prime suppression.) For every r ≥0 and every K ≥
2r + 2,
22r+1 IK,2r+1 =
r
X
j=0
(−1)r−j
2r + 1
2j

22j Tr−j+1 IK,2j,
(6)
where Tn are the positive integer tangent numbers (T1 = 1, T2 = 2, T3 = 16, T4 = 272, T5 =
7936, . . . ; tanh(t) = P
n≥1(−1)n−1Tnt2n−1/(2n −1)!). Consequently, for every odd prime
p,
vp
denom(IK,2r+1)

≤max
0≤j≤r vp
denom(IK,2j)

(IK,0 := 1).
In particular, despite the existence of strictly interior | det | = 5 bases in M5, we have
v5(denom(IK,5)) = 0 identically for every K ≥6.
4


2
Dirichlet Aggregation and Complete Proof of the Coalesced
Partial-Fraction Formula
Fix K ≥5, M := K!/120, and N := K! −1 = 120M −1. For each subset A ⊆{1, 2, 3, 4}, let
UA ⊂SK be the set of strict rankings in which c0 beats cj iff j ∈A. Restricting π ∈UA to
{c0, c1, c2, c3, c4} places the 4 −|A| opponents in Ac above c0 and the |A| opponents in A below
c0, giving Dirichlet multiplicities
βA(M) := |UA| = M·|A|! (4−|A|)!,
βAc(M) = βA(M),
X
A⊆{1,2,3,4}
βA(M) = 120M = K!.
Definition 2.1 (Constraint matrix M4, multiset A, and wall point x4). Index the 16 subsets
A ⊆{1, 2, 3, 4} by bitmask 0, . . . , 15 (m = P
j∈A 2j−1) and four slack indices by 16, 17, 18, 19.
Define M4 = [a0 · · · a19] ∈{0, 1}5×20 by
aA :=
1, 11∈A, 12∈A, 13∈A, 14∈A
T
(A ⊆{1, 2, 3, 4}),
a15+j := ej+1
(j ∈{1, 2, 3, 4}).
Assign multiplicity βB = βA(M) to subset column aA and βB = 1 to slack column ej+1, and let
A be the multiset of P19
B=0 βB = 120M + 4 = N + 5 columns. Set x4 := (1, 1
2, 1
2, 1
2, 1
2)T ∈Q5.
Recall the multivariate truncated power T(x | A) [2, 1, 11], defined by
R
R5 f(x) T(x | A) dx =
R
RN+5
≥0
f(Aw) dw for all f ∈Cc(R5). Because ⟨(1, 1, 1, 1, 1)T , aB⟩≥1 for every B, cone(M4) is
strictly pointed and every fiber P(x) = {(y, z) ∈R20
≥0 : M4(y, z)T = x} is compact.
Proposition 2.2 (Truncated-power identity and continuity at x4). For any reversal-symmetric
positive integer multiplicity vector β = (β0, . . . , β15, 1, 1, 1, 1) (βAc = βA) with N = P19
B=0 βB −5,
define I(β) := P
∀j ∈{1, 2, 3, 4}, P
A∋j YA > 1
2

for (YA) ∼Dirichlet(βA) (so I(β(M)) = IK,4
for K ≥5). Then I(β) = N! T(x4 | A), x 7→T(x | A) is continuous on a neighborhood of x4,
and L[T(· | A)](ξ) = Q19
B=0⟨ξ, aB⟩−βB for Re⟨ξ, aB⟩> 0.
Proof. By Dirichlet aggregation of Unif(∆K!−1) and reversal symmetry A 7→Ac, IK,4 is the
integral of N! Q
A yβA−1
A
/(βA −1)! over P(x4). Solving M4(y, z)T = x via the identity basis
Y0 = {∅, e2, e3, e4, e5} (AY0 = I5, Jacobian 1) yields
T(x | A) =
Z
R15
≥0
1{y∅(x,y′)≥0, zj(x,y′)≥0 ∀j}
y∅(x, y′)β∅−1
(β∅−1)!
Y
A̸=∅
yβA−1
A
(βA −1)! dy′,
(7)
where y∅(x, y′) = x0 −P
A̸=∅yA and zj(x, y′) = xj −P
A∋j yA.
For ∥x −x4∥∞<
1
4, the
indicator restricts y′ to [0, 5
4]15, on which the integrand is uniformly bounded (since every
βA ≥1) and continuous in x at x4 outside the Lebesgue-null union of five affine hyperplanes
{y∅(x4, y′) = 0} ∪S4
j=1{zj(x4, y′) = 0}. Lebesgue Dominated Convergence gives continuity of
T(· | A) at x4 (and x4 ∈int(cone(M4)), witnessed by y∅= 5
8, yA =
1
40 for A̸ = ∅, zj =
3
10).
Taking f(x) = e−⟨ξ,x⟩gives the Laplace transform directly.
We now give a complete, self-contained proof of the coalesced partial-fraction formula
and its generating-function form, closing every step that was compressed in version 1. Let
B := {Y ⊂{0, . . . , 19} : |Y | = 5, det AY̸ = 0}.
Lemma 2.3 (Coalesced partial-fraction decomposition with arbitrary multiplicities). Let L be a
field of characteristic 0, and let c ∈L20 satisfy δY,B(c) := cB −P
i∈Y ci(A−1
Y aB)i̸ = 0 for every
Y ∈B and B /∈Y . Put ℓB(ξ) := ⟨ξ, aB⟩−tcB ∈L[t, ξ1, . . . , ξ5]. For any integer vector γ ∈Z20
≥0,
the rational function Q19
B=0 ℓB(ξ)−γB ∈L(t, ξ1, . . . , ξ5) admits a decomposition
19
Y
B=0
ℓB(ξ)−γB =
X
Y ∈B
X
1≤mi≤γi
(i∈Y )
αY,m(c; t)
Q
i∈Y ℓi(ξ)mi + Rγ(ξ; t),
(8)
5


where each αY,m(c; t) ∈L(t) and Rγ(ξ; t) is a finite L(t)-linear combination of monomials
Q
j∈S ℓj(ξ)−νj (1 ≤νj ≤γj) with rank{aj : j ∈S} ≤4.
Proof. We induct on the total multiplicity W(γ) := P19
B=0 γB. Let T := {B : γB ≥1}. If
rank{aj : j ∈T} ≤4, the monomial already belongs to Rγ (base case includes W ≤4). If
rank{aj : j ∈T} = 5 and |T| = 5, then T ∈B and the monomial is already a single basis term
with mi = γi. Otherwise |T| ≥6 and rank{aj : j ∈T} = 5, so we may choose a basis Y ⊂T and
any element B ∈T \ Y . From the unique linear dependence aB = P
i∈Y (A−1
Y aB)iai, subtracting
the shifted forms gives
ℓB(ξ) −
X
i∈Y
(A−1
Y aB)iℓi(ξ) = −t δY,B(c)̸ = 0.
Multiplying Q
j∈T ℓj(ξ)−γj by 1 =
1
−tδY,B(c)
ℓB(ξ) −P
i∈Y (A−1
Y aB)iℓi(ξ)

expresses it as an
L(t)-linear combination of at most 6 monomials Q
j∈T ℓj(ξ)−γ′
j, each obtained by decrementing
a single exponent γk (k ∈Y ∪{B} ⊆T) by 1, so 0 ≤γ′
j ≤γj for all j and W(γ′) = W(γ) −1.
Applying the induction hypothesis to each resulting monomial preserves the upper bounds
mi ≤γ′
i ≤γi and 1 ≤νj ≤γ′
j ≤γj, completing the proof.
Lemma 2.4 (Uniqueness of coalesced Laurent coefficients). Under the hypotheses of Lemma 2.3
applied to γ = β (so W(β) = N + 5), for every Y ∈B and 1 ≤mi ≤βi (i ∈Y ), the coefficient
αY,m(c; t) is uniquely given by αY,m(c; t) = t−rmCY,βY −m(c), where rm := N −P
i∈Y (mi −1)
and CY,k(c) ∈L is defined by the formal power series
Y
B /∈Y
1
−δY,B(c)
βB
 
1 −
P
i∈Y (A−1
Y aB)iui
δY,B(c)
!−βB
=
X
k∈ZY
≥0
CY,k(c)
Y
i∈Y
uki
i .
(9)
Proof. Fix Y ∈B and introduce invertible affine coordinates ui := ℓi(ξ) = ⟨ξ, ai⟩−tci (i ∈Y ),
so ξ = tθY (c) + (A−1
Y )T u where θY (c) := (A−1
Y )T cY . For every B /∈Y ,
ℓB(ξ) = −t δY,B(c) +
X
i∈Y
(A−1
Y aB)iui
has nonzero constant term −t δY,B(c) ∈L(t)×, hence is a unit in the formal power series ring
L(t)[[ui : i ∈Y ]]. Multiply (8) by Q
i∈Y uβi
i
inside L(t)[[ui : i ∈Y ]]:
 On the left-hand side we obtain Q
B /∈Y ℓB(ξ)−βB, which lies in L(t)[[ui : i ∈Y ]] and whose
coefficient of Q
i∈Y uki
i
(via scaling ui 7→ui/t in (9)) is t−P
B /∈Y βB−P
i∈Y kiCY,k(c).
 On the right-hand side, the summand for Y becomes P
1≤mi≤βi αY,m(c; t) Q
i∈Y uβi−mi
i
,
every basis Y ′̸ = Y omits at least one i0 ∈Y (and its factors ℓB(ξ) with B /∈Y are units
in L(t)[[u]]), and every term in Rβ has rank{aj : j ∈S} ≤4 and therefore also omits at
least one i0 ∈Y . Consequently, every term with Y ′̸ = Y and every term in Rβ lies in the
ideal P
i0∈Y u
βi0
i0 L(t)[[u]], and hence has zero coefficient on every monomial Q
i∈Y uβi−mi
i
with 1 ≤mi ≤βi.
Comparing coefficients of Q
i∈Y uβi−mi
i
(noting P
B /∈Y βB+P
i∈Y (βi−mi) = (N +5)−P
i∈Y mi =
rm) yields αY,m(c; t) = t−rmCY,βY −m(c).
Theorem 2.5 (Coalesced partial-fraction formula and polynomial wall extension). Let L be any
field of characteristic 0, let c ∈L20 satisfy δY,B(c)̸ = 0 for all Y ∈B, B /∈Y , let c ⊂cone(M4)
6


be any open chamber (connected component of cone(M4) \ S
rank S≤4 span(S)) such that x4 ∈c,
and let Bact(c) := {Y ∈B : c ⊂cone(AY )}. Then as an identity in L,
I(β) =
X
Y ∈Bact(c)
TermY (β; c),
(10)
where for each Y = {i1, . . . , i5} ∈B,
TermY (β; c) :=
1
| det AY |
X
1≤mi≤βi
(i∈Y )

N
rm, mi1 −1, . . . , mi5 −1

× ⟨θY (c), x4⟩rm
 Y
i∈Y
(A−1
Y x4)mi−1
i
!
CY,βY −m(c).
(11)
Proof. Because both sides of (10) are rational functions of c over Q regular on Q
Y,B δY,B(c)̸ = 0,
it suffices to prove (10) for generic c ∈C20. Fix t ∈C with |t| small, and consider ξ ∈C5 in the
nonempty shifted half-space Re⟨ξ, aB⟩> Re(tcB) (∀B). On the left-hand side of (8), the inverse
Laplace transform of Fc(ξ; t) = Q19
B=0(⟨ξ, aB⟩−tcB)−βB is the continuous function
L−1[Fc(·; t)](x) =
Z
P(x)
et P19
B=0 cByB
Y
A⊆{1,2,3,4}
yβA−1
A
(βA −1)! dµx(y, z),
which is entire in t (compact fiber P(x)) and evaluates at t = 0 to T(x | A). On the right-hand
side of (8), each term Q
j∈S ℓj(ξ)−νj in Rβ(ξ; t) has inverse Laplace transform equal to the
pushforward of the measure Q
j∈S(etcjwjwνj−1
j
/(νj −1)!) dwj on R|S|
≥0 by w 7→P
j∈S wjaj; its
support lies inside span{aj : j ∈S}, which is contained in a wall hyperplane disjoint from the
open chamber c. Hence L−1[Rβ(·; t)] ≡0 on c. For each Y ∈B, changing variables x = AY v
(Jacobian | det AY |) gives
L−1
"Y
i∈Y
ℓi(ξ)−mi
#
(x) =
1A−1
Y x>0
| det AY | et⟨θY (c),x⟩Y
i∈Y
(A−1
Y x)mi−1
i
(mi −1)! .
For every x ∈c, the indicator 1A−1
Y x>0 is constant and equals 1Y ∈Bact(c).
Extracting [t0]
(multiplying t−rm by trm⟨θY (c), x⟩rm/rm!) and multiplying by N! yields, for all x ∈c,
N! T(x | A) = Pc(x) :=
X
Y ∈Bact(c)
1
| det AY |
X
1≤mi≤βi

N
rm, mi1 −1, . . . , mi5 −1

× ⟨θY (c), x⟩rm
 Y
i∈Y
(A−1
Y x)mi−1
i
!
CY,βY −m(c).
Crucially, x 7→Pc(x) is a polynomial of degree N on R5 (with fixed index set Bact(c) independent
of x), and is therefore globally continuous on R5—in particular continuous up to the wall point
x4 ∈c. Since x 7→N! T(x | A) is also continuous at x4 by Proposition 2.2, letting x →x4 inside
c gives I(β) = N! T(x4 | A) = Pc(x4), which is (10).
The key structural bridge to version 2’s Rank-1 Kummer Perturbation Theory is the following
exact generating-function reformulation of (11).
7


Proposition 2.6 (Multivariate generating-function form of TermY ). For every basis Y ∈B and
every generic shift c ∈L20, TermY (β; c) equals the single monomial extraction in L[[ui : i ∈Y ]]:
TermY (β; c) =
1
| det AY |
"Y
i∈Y
uβi−1
i
# 
⟨θY (c), x4⟩+
X
i∈Y
(A−1
Y x4)iui
!N
×
Y
B /∈Y
−δY,B(c)
−βB
 
1 −
P
i∈Y (A−1
Y aB)iui
δY,B(c)
!−βB
.
(12)
Proof. Expand the polynomial factor by the multinomial theorem:
 
⟨θY (c), x4⟩+
X
i∈Y
(A−1
Y x4)iui
!N
=
X
di≥0
P di≤N

N
N −P di, di1, . . . , di5

× ⟨θY (c), x4⟩N−P di Y
i∈Y
(A−1
Y x4)di
i udi
i .
Multiplying by P
k∈ZY
≥0 CY,k(c) Q
i∈Y uki
i
and extracting the coefficient of Q
i∈Y uβi−1
i
restricts
the sum to di + ki = βi −1, i.e., mi := di + 1 ∈{1, . . . , βi} and ki = βi −mi (noting
P
i∈Y di ≤P
i∈Y (βi −1) ≤N), which reproduces (11) term for term.
3
Hadamard Bound and Complete Fp-Cokernel Classification
Applying Proposition 2.6 over the unramified closure L = Qur
p (valuation ring O, normalized
valuation vp(p) = 1, infinite residue field Fp), define for each Y ∈B and prime p:
nx(Y ) := max
0, −min
i∈Y vp((A−1
Y x4)i)

,
eY,B := max
0, −min
i∈Y vp((A−1
Y aB)i)

(B /∈Y ),
gsub,p(Y ) := P
B /∈Y, B<16 eY,BβB(1), gslk,p(Y ) := P
B /∈Y, B≥16 eY,B, and the baseline per-basis
bound
Ep(Y ; M) :=
120 nx(Y ) −gsub,p(Y )

M +
vp(| det AY |) −nx(Y ) −gslk,p(Y )

.
(13)
Because Fp is infinite and there are finitely many nonzero linear forms peY,BδY,B(c) mod pO,
there exists a p-adically generic shift c ∈O20 satisfying peY,BδY,B(c) ∈O× for all (Y, B). Pulling
out p−vp(| det AY |), p−Nnx(Y ) from the N-th power, and p
P
B /∈Y eY,BβB from Q(−δY,B)−βB in (12)
immediately gives the normalized integral generating function
TermY (β; c) = p−Ep(Y ;M)
udet(Y )
·
"Y
i∈Y
uβi−1
i
#
GY,p(u; c),
(14)
where udet(Y ) = | det AY |/pvp(| det AY |) ∈Z×
p and
GY,p(u; c) :=
 
pnx⟨θY (c), x4⟩+
X
i∈Y
pnx(A−1
Y x4)i

ui
!N
×
Y
B /∈Y
−peY,BδY,B(c)
−βB
 
1 −
P
i∈Y peY,B(A−1
Y aB)iui
peY,BδY,B(c)
!−βB
(15)
lies in O[[ui : i ∈Y ]]. In particular, vp(TermY ) ≥−Ep(Y ; M), and any positive valuation
lower bound vp([uβY −1]GY,p(u; c)) ≥∆p(Y ; M) directly sharpens the pole bound to Ep(Y ; M) −
∆p(Y ; M)!
8


Proof of Theorem 1.2. Part (1) (Hadamard bound): Laplace expansion along the s slack columns
of AY leaves a (d + 1) × (d + 1) {0, 1}-matrix BY (d = 4 −s) with top row all 1s. Replacing each
lower row rj by 2rj −r0 yields a {±1}-matrix eBY with | det eBY | = 2d| det AY |, so Hadamard’s
inequality gives (2d| det AY |)2 ≤(d + 1)d+1. Checking d = 4, 3, 2, 1 (55 < 642, 44 < 242, 33 < 82,
22 < 42; Lean thm01 hadamard det bounds m2 to m5) forces | det AY | ≤3, with s = 0 if | det | = 3 and
s ≤1 if | det | = 2. Consequently, for every prime p ≥5, | det AY | ∈Z×
p , so Ep(Y ; M) = 0 and
p ∤denom(IK,4).
Part (2) (F2-cokernel classification and Subcases A/B): When | det AY | = p ∈{2, 3},
vp(det AY ) = 1 implies adj(AY ) mod p has rank 1: adj(AY ) ≡˜uY wT
Y (mod p) for unique
projective lines ˜uY , wY ∈P(F5
p) with wY ∈ker(AT
Y mod p). Thus eY,B = 1⟨wY ,aB⟩̸≡0 (mod p),
gsub,p(Y ) = P
⟨wY ,aA⟩̸≡0 |A|!(4 −|A|)!, and gslk,p(Y ) = |{j ≥1 : wY,j̸ ≡0 (mod p)}|.
For p = 2, |wopp| = 0 forces a0 = 0 on all 5 columns (impossible, only 4 slacks). For
|wopp| ∈{1, 2}, up to S4 symmetry w ∈{(0, 1, 0, 0, 0), (1, 1, 0, 0, 0), (0, 1, 1, 0, 0), (1, 1, 1, 0, 0)};
each F2-congruence on valid {0, 1}-columns of M4 forces an exact integer row dependence over
Z (a1 = 0, a1 = a0, a1 = a2, or a1 + a2 = a0), hence det AY = 0 (certified directly at the 5 × 5
matrix level in Lean as thm06 f2 low weight cokernel det zero). Thus |wopp| ∈{3, 4} (10 lines):
 |wopp| = 3 (8 lines): gslk,2 = 3, ⟨w, 2x4⟩≡3 ≡1 (mod 2) =⇒nx = 2, and complement
involution A 7→Ac flips the parity of ⟨w, aA⟩, forcing gsub,2 = 120/2 = 60 and E2 =
180M −4. Each line has 9 orthogonal columns (8 subsets + 1 unique orthogonal slack
B0 = 15 + j0 where wj0 = 0).
– In Subcase A (B0 ∈Y ): Y consists of B0 plus 4 orthogonal subsets, leaving 4 non-
basis orthogonal subsets (all of even multiplicity). Because row 0 equals 1 on all 4
subset columns and 0 on B0, the unique nonzero mod-2 kernel vector uY ∈F5
2 \ {0} of
AY mod 2 must have even weight on the 4 subset columns (weight 2 or 4). Weight 2 on
two distinct subset columns A1, A2 would mean aA1 + aA2 ≡0 or aA1 + aA2 + aB0 ≡0
(mod 2); the former is impossible for distinct subsets, while the latter forces A1, A2
to differ only at j0, whence aA1 −aA2 = ±ej0+1 = ±aB0 over Z and det AY = 0, a
contradiction. Therefore all 4 subset columns lie in supp(uY ) (128 bases, 88 feasible).
– In Subcase B (B0 /∈Y ): all 5 columns of Y are orthogonal subsets. Because the
4-dimensional hyperplane {w · v ≡0 (mod 2)} in F5
2 contains the 5 columns of Y
(with 1-dimensional kernel uY ∈F5
2), uY cannot have weight 5 (since row 0 is all 1s
on subsets, P5
i=1 uY,i ≡0 (mod 2) forces | supp(uY )| even; weight 2 would force two
identical columns mod 2, impossible on distinct subsets with a shared row 0, leaving
| supp(uY )| = 4!). Moreover, aB0 = ej0+1 is orthogonal to w so v = A−1
Y aB0 ∈Z5; its
first row gives P5
i=1 vi = 0 (even), while v̸ ≡0 (mod 2) and v cannot lie in span(uY )
(which would mean AY has ej0+1 ≡0 (mod 2), false); exhaustive audit confirms
across all 256 Subcase B bases (192 feasible) that v mod 2 has exact support size 1
on supp(uY ) and 1 on the unique off-support coordinate!
 |wopp| = 4 (2 lines): gslk,2 = 4, ⟨w, 2x4⟩≡0 (mod 2), and x4 /∈Z5
2 forces nx = 1. Direct
summation gives gsub,2 = 48 (E2 = 72M −4) for w = (0, 1, 1, 1, 1) and gsub,2 = 72 (E2 =
48M −4) for w = (1, 1, 1, 1, 1). Unimodular and | det | = 3 bases satisfy E2 ≤120M −1.
Part (3) (F3-cokernel bijection): For | det AY | = 3, s = 0 by Part (1). If some wj = 0
(j ∈{1, 2, 3, 4}), then up to S4 permutation (sending j 7→4) and sign, w falls into one of
the 15 distinct S3 × {±1} orbits of projective lines in P3(F3) with w4 = 0 (accounting for
all (34 −1)/2 = 40 lines), every single one of which forces an exact integer row dependence
over Z and hence det AY = 0 (all 15 orbits certified directly at the 5 × 5 matrix level in Lean
as thm07 f3 zero opponent cokernel det zero). Thus w1, w2, w3, w4 ∈{±1} (gslk,3 = 4). Checking
all three (S4 × Z2)-orbits of sign patterns (1, 1, 1, 1), (1, 1, 1, −1), (1, 1, −1, −1) yields exactly
2 + 8 + 6 = 16 lines in P(F5
3) whose orthogonal subsets have cardinality precisely 5 (while the
9


Table 1: Exact classification of all 8,528 nonsingular, 5,429 feasible, and 61 strictly interior bases
of M4 (M = K!/120), showing the baseline per-basis bound Ep(Y ; M) and the v2 Kummer-
sharpened bound.
p Stratum / Fp-cokernel
Lines
All
Feas. Strict Baseline Ep
v2 Kummer
K=6
2 | det |=2, |wopp|=3 (A:128, B:256)
8
384
280
40
180M −4
180M −6 1074
2 | det | ∈{1, 3} (gsub=gslk=0)
— 8,080 5,085
21
120M −1
120M −1
719
2 | det |=2, w=(0, 1, 1, 1, 1)
1
32
32
0
72M −4
72M −4
428
2 | det |=2, w=(1, 1, 1, 1, 1)
1
32
32
0
48M −4
48M −4
284
3 | det |=3, Y±: (0, 14) & (1, 24)
2
2
2
2
48M −4 48M−4−κ3(M)
273
3 | det |=3, 3-vs-1 signs
8
8
8
8
42M −4
42M−4−κ(3,1)
3
237
3 | det |=3, 2-vs-2 signs
6
6
6
6
28M −4
28M−4−κ(2,2)
3
155
3 | det | ∈{1, 2}
— 8,512 5,413
45
0
0
0
other choices of w0 yield subsets satisfying a Z-linear relation with det = 0). Because each valid
line has only 5 orthogonal columns in all of M4, every | det | = 3 basis Y has zero non-basis
F3-orthogonal columns! Every one of the 16 bases has A−1
Y x4 > 0 (entries 1
3 once and 1
6 four
times) and full-support ˜uY ∈(F×
3 )5 (certified for Y± in Lean thm08 and across all 16 bases in
Python).
Remark 3.1 (Chamber invariance of the baseline per-basis bound). Because all 40 strictly interior
| det | = 2 bases and all 16 | det | = 3 bases satisfy A−1
Y x4 > 0, they belong to Bact(c) for every
chamber c with x4 ∈c. Across all 25·5! = 3,840 signed coordinate-order perturbations, |Bact| takes
10 distinct values in [816, 1262] (specifically, lexicographic lex gives 816, both reverse rev and slack-
first sf give 1,256, and the global maximum 1,262 is attained by 384 orders), yet every chamber
has identical baseline maximum maxY ∈Bact(c) Ep(Y ; M) = (180M −4, 48M −4). This structural
observation proves that no alternative choice of chamber can improve the baseline bound without
extracting finer p-adic structure inside the generating function GY,p(u; c)—precisely what we
now accomplish.
4
Rank-1 Kummer Perturbation Theory and Proof of Theo-
rem 1.1
4.1
Rank-1 collapse and the 3-adic Kummer perturbation bound
Let Y be any of the 16 bases of M4 with | det AY | = 3. By Theorem 1.2(3), every non-basis
column B /∈Y has eY,B = 1, and there exist integer vectors ˜uY ∈{±1}5 and wY ∈{−1, 0, 1}5
such that
3A−1
Y aB ≡(wY · aB) ˜uY
(mod 3)
(∀B ∈{0, . . . , 19}).
Define the single linear form LY (u) := P5
i=1 ˜uY,iui ∈Z[u1, . . . , u5] and the shift scalar ΛY (c) :=
P
i∈Y ci˜uY,i ∈O× (a 3-adic unit for any 3-adically generic c ∈O20).
Lemma 4.1 (Rank-1 generating-function collapse and shift cancellation). For every | det AY | = 3
basis Y and 3-adically generic c ∈O20:
1. Every factor of GY,3(u; c) in (15) lies in the O-subalgebra O[[LY (u), 3u1, . . . , 3u5]] ⊂
O[[u1, . . . , u5]].
2. Consequently, writing ki := βi −1 (i ∈Y ),
v3
 " 5
Y
i=1
uki
i
#
GY,3(u; c)
!
≥κ3(k) :=
min
0≤bi≤ki
" 5
X
i=1
bi + v3
 
P5
i=1(ki −bi)
k1 −b1, . . . , k5 −b5
!#
.
(16)
10


3. Specifically
for
Y+
and
Y−
(ordered
as
({1}, {2}, {3}, {4}, {1, 2, 3, 4})
and
({2, 3, 4}, {1, 3, 4}, {1, 2, 4}, {1, 2, 3}, ∅) so βY
=
(6M, 6M, 6M, 6M, 24M) and ˜u
=
(1, 1, 1, 1, −1)), decomposing GY±,3(u; c) = GY±,0(L(u)) + P
b̸=0
P
A cA,bL(u)A Q5
i=1(3ui)bi
(cA,b ∈O) yields the shift-independent reduction
[z48M−5] GY±,0(z) ≡−1
(mod 3O),
(17)
so
the
b
=
0
contribution
to
[u6M−1
1
· · · u24M−1
5
] GY±,3(u; c)
equals
+
48M−5
6M−1,6M−1,6M−1,6M−1,24M−1

(mod 3κpure
3
(M)+1O) for both Y+ and Y−.
Proof. For every B /∈Y , eY,B = 1 gives 3δY,B(c) = 3cB −P
i∈Y ci(3A−1
Y aB)i ≡−(wY · aB)ΛY (c)
(mod 3O). Dividing the linear form P
i∈Y (3A−1
Y aB)iui ≡(wY · aB)LY (u) (mod 3O) by 3δY,B(c)
cancels (wY · aB) identically modulo 3:
P
i∈Y (3A−1
Y aB)iui
3δY,B(c)
= −LY (u)
ΛY (c) + 3MB(u),
MB(u) ∈O[u1, . . . , u5].
(18)
Similarly, 2 ∈Z×
3 with 2−1 ≡−1 (mod 3), so 3A−1
Y x4 = 2−1(3A−1
Y (2x4)) ≡−(wY · 2x4)˜uY
(mod 3O) and 3⟨θY (c), x4⟩≡−(wY · 2x4)ΛY (c) (mod 3O). Substituting into (15) shows every
factor is a formal power series in LY (u) and 3u1, . . . , 3u5 over O, proving (1). Expanding any
element of O[[LY (u), 3u1, . . . , 3u5]] as P
A,b cA,bLY (u)A Q(3ui)bi and extracting Q uki
i
forces
A = P(ki −bi) and yields a sum of terms cA,b3
P biA
k1−b1,...,k5−b5
 Q ˜uki−bi
Y,i
; since ˜uY,i ∈{±1},
taking v3 and applying the ultrametric inequality proves (2).
For (3), take w+ = (1, −1, −1, −1, −1) for Y+ and w−= (0, 1, 1, 1, 1) for Y−(certified in Lean
thm08 yplus yminus exact adjugate and rank1). Both satisfy w±·(2x4) ≡+1 (mod 3) (2−4 = −2 ≡1
and 4 ≡1), so setting all 3MB(u) = 3Mx(u) = 0 in (15) and reducing modulo 3O gives
GY±,0(z) ≡
 Y
B /∈Y±
(w±·aB)Λ±(c)
−βB−Λ±(c)−z
120M−11+Λ±(c)−1z
−(72M+4)
(mod 3O).
Because P
B /∈Y± βB = 72M +4, the factors Λ±(c)−(72M+4) and Λ±(c)+(72M+4) cancel identically:
GY±,0(z) ≡
 Y
B /∈Y±
(w± · aB)−βB

(−1)120M−1(Λ±(c) + z)48M−5
(mod 3O).
Now evaluate the sign product Q
B /∈Y±(w± · aB)−βB mod 3:
 For Y+: B = ∅(β = 24M) has w+ · a = 1; the 6 pairs (|A| = 2, total β = 24M) have
w+ · a = −1; the 4 triples (|A| = 3, total β = 24M) have w+ · a = −2 ≡1; the 4 slacks
(total β = 4) have w+ · a = −1. Product = (−1)−24M(−1)−4 = +1 for all M ≥1.
 For Y−: the 4 singletons (w−· a = 1), 6 pairs (w−· a = 2 ≡−1, total β = 24M), {1, 2, 3, 4}
(w−· a = 4 ≡1), and 4 slacks (w−· a = 1) again give product (−1)−24M = +1 for all
M ≥1 (Lean thm09).
Since 120M −1 is odd, [z48M−5] GY±,0(z) ≡−1 (mod 3O). Finally, in L(u)48M−5 = (u1 +
u2 + u3 + u4 −u5)48M−5, the monomial u6M−1
1
· · · u24M−1
5
carries sign (−1)24M−1 = −1, and
(−1)(−1) = +1, proving (3).
4.2
Legendre strict-uniqueness criterion and infinite proof for all K ≥9
Lemma 4.2 (Legendre strict-uniqueness criterion). Let k1, . . . , k5 ∈Z≥0 with A = P5
i=1 ki. If
s3(X) + X < s3(A) + A
(∀X ∈{0, 1, . . . , A −1}),
(19)
11


then for every nonzero b ∈Z5
≥0 with bi ≤ki, writing B = P5
i=1 bi ≥1,
B + v3

A −B
k1 −b1, . . . , k5 −b5

> v3

A
k1, . . . , k5

.
In particular, b = 0 is the strictly unique minimizer of κ3(k) (and if ≤holds in (19), then
κ3(k) = κpure
3
(k)).
Proof. By
Legendre’s
identity
2 v3(n!) + s3(n)
=
n
(proved
universally
in
Lean
thm10 legendre v3 and v2 identities),
2

B + v3((A −B)!) −v3(A!)

=
s3(A) + A

−
s3(A −B) + (A −B)

> 0,
so B +v3((A−B)!) > v3(A!). Since v3((ki−bi)!) ≤v3(ki!) for each i, subtracting P
i v3((ki−bi)!)
on the left and P
i v3(ki!) on the right preserves the strict inequality (certified universally in
Lean thm12 legendre strict uniqueness criterion).
Proposition 4.3 (All-K validity of (19) for K̸ = 8 and Y± dominance). Let M = K!/120 and
A = 48M −5.
1. Condition (19) holds for K = 5, 6, 7 and for every integer K ≥9.
2. At K = 8 (M = 336, A = 16,123), max0≤X<A[(s3(X) + X) −(s3(A) + A)] = 0 (attained
uniquely at X = 16,118, B = 5, because A −4 = 16,119 = 34 · 199 while v3(8!) = 2). Hence
κ3(336) = κpure
3
(336) = 23.
3. For every M ≥1 (all K ≥5), 48M −4−κ3(M) > maxY /∈{Y+,Y−}(E3(Y ; M)−κ3(βY −1)).
Proof. For K ∈{5, 6, 7} (A ∈{43, 283, 2011}) and K = 8 (A = 16,123), the check is finite and
kernel-certified in Lean (thm14 k5 k6 k7 exact v3 and k8 boundary).
Now let K ≥9, and set v := v3(K!) = v3(48M) ≥4 (since 48M = 2
5K! and gcd(2, 3) =
gcd(5, 3) = 1). Write 48M = 3vq (q ≥1), so A = 3v(q −1) + (3v −5). For any 0 ≤X < A, split
into two cases:
 Case 1 (X ≥3v(q −1)): Write X = 3v(q −1) + x with 0 ≤x < 3v −5. The higher base-3
digits 3v(q−1) cancel from both sides of (19), reducing it to s3(x)+x < s3(3v −5)+(3v −5).
By direct base-3 arithmetic (3v −5 = 2 · · · 2113, 3v −6 = 2 · · · 2103, 3v −7 = 2 · · · 2023), we
have s3(3v −5) = 2v −2, s3(3v −6) = 2v −3, s3(3v −7) = 2v −2, and s3(x) ≤2v for all
x < 3v. Checking x = 3v −6, x = 3v −7, and x ≤3v −8 gives s3(x) + x ≤3v + 2v −8 <
3v + 2v −7 = s3(3v −5) + (3v −5) for all v ≥2.
 Case 2 (X < 3v(q −1)): Then A−X ≥3v −4, while s3(X) ≤2 digits3(X) ≤2 digits3(K!).
For K ∈{9, . . . , 14}, direct check gives 2 digits3(K!) + 4 < 3v3(K!) (e.g., at K = 9:
2 · 12 + 4 = 28 < 81 = 34). For all K ≥15, elementary induction gives K! < 3K2 (so
digits3(K!) ≤K2), v3(K!) ≥⌊K/3⌋+ 1, and 2K2 + 4 < 3⌊K/3⌋+1, whence s3(X)−s3(A) ≤
2 digits3(K!) < 3v −4 ≤A −X.
Both cases are formally proved for all K ≥9 in Lean (thm13 all K ge 9 infinite uniqueness).
For (3), at M = 1 we have 48(1) −4 −6 = 38 > 34 = 42(1) −4 −κ3(23, 3, 3, 3, 5) > 20. For
M ≥2, κ3(M) ≤κpure
3
(M) < 6M (checked directly for M ∈{2, 3, 4, 5}, and for M ≥6 since
24M < 3M =⇒s3(6M −1), s3(24M −1) ≤2M =⇒2κpure
3
(M) ≤10M < 12M; Lean thm13),
so 48M −4 −κ3(M) > 42M −4 ≥E3(Y ; M) for every Y /∈{Y+, Y−}.
12


4.3
Universal 2-adic Frobenius–Kummer sharpening and completion of Theo-
rem 1.1
Proof of Theorem 1.1. 3-adic part: By Lemma 4.1(2) and Proposition 4.3(3), every basis Y /∈
{Y+, Y−} has v3(TermY ) ≥−(42M −4) > −(48M −4−κ3(M)) for M ≥2 (and ≥−34 > −38 at
M = 1), while Y+ and Y−satisfy v3(TermY±) ≥−(48M −4 −κ3(M)). Whenever condition (19)
holds (K ∈{5, 6, 7} or K ≥9), Lemma 4.2 shows that every b̸ = 0 term in GY±,3(u; c) has
3-adic valuation strictly greater than κpure
3
(M). By Lemma 4.1(3) (noting udet(Y±) = 1),
348M−4−κpure
3
(M) TermY± ≡+µ3(M)
(mod 3O).
Summing Y+ + Y−gives 2µ3(M)̸ ≡0 (mod 3), and by the ultrametric inequality all other
bases in Bact(c) have strictly higher 3-adic valuation. Since IK,4 ∈Q, this proves (4) and (5)
unconditionally! At K = 8, Proposition 4.3(2) gives κ3(336) = 23 and v3(denom(I8,4)) ≤16,101.
2-adic Frobenius–Kummer sharpening (including quadratic cross terms): Let Y be any of
the 384 bases in the leading 2-adic stratum (| det AY | = 2, |wopp| = 3, E2(Y ; M) = 180M −4).
Let LY (u) = P
i∈supp(uY ) ui. As in Lemma 4.1(1), the numerator (4θY (c) + P(4A−1
Y x4)iui)N
and every eY,B = 1 factor (1 −αB(u))−βB lie in O[[LY (u), 2u1, . . . , 2u5]]. Meanwhile, every
eY,B = 0 subset column B /∈Y has even multiplicity βB = 2q ∈{4M, 6M, 24M}. Writing
αB(u) = P5
i=1 αB,iui ∈O[u], the Frobenius square expands identically as
(1 −αB(u))2 = 1 +
5
X
i=1
α2
B,iu2
i −2αB(u) + 2
X
1≤i<j≤5
αB,iαB,j uiuj,
whose non-constant part lies in the ideal generated over O by {u2
i }, {2ui}, and the quadratic
cross-term generators {2uiuj}1≤i<j≤5 (each carrying 2-adic valuation 1 while incrementing two
distinct coordinates i, j by 1). Raising to the power −q places every even-multiplicity factor
(1 −αB(u))−2q unconditionally inside the subalgebra
R2 := O

u2
1, . . . , u2
5, 2u1, . . . , 2u5, {2uiuj}1≤i<j≤5

,
without requiring any special mod-2 structure on αB(u). (Notice that the cross terms 2uiuj
are genuinely needed: for αB(u) = u1 + u2 and q = 3, [u1u2](1 −u1 −u2)−6 = 42 ≡2 (mod 4),
which lies in R2 but not in O[[u2
i , 2ui]].)
We now apply the universal 2-adic Kummer carry lower bound: for any integers a1, a2, a3, a4 ≥
0 with r := P4
i=1(ai mod 2) odd entries, writing ai = 2ci + (ai mod 2) and using s2(x + y) ≤
s2(x) + s2(y) gives
v2
a1 + a2 + a3 + a4
a1, a2, a3, a4

=
4
X
i=1
s2(ai) −s2
 4
X
i=1
ai
!
≥r −s2(r),
(20)
which equals ≥1 whenever r ≥2 and equals 3 when r = 4 (proved universally in Lean thm11).
By Theorem 1.2(2):
 Subcase A (B0 ∈Y ): Setting uB0 = 0 (since kB0 = 1 −1 = 0) leaves GY,2(u; c)|uB0=0 ∈
O[[LY (u), u2
1, . . . , u2
4, 2u1, . . . , 2u4, {2uiuj}1≤i<j≤4]] and 4 odd target exponents ki = βi −
1 ∈{4M −1, 6M −1, 24M −1} (i = 1, 2, 3, 4). Every monomial contributing to Q4
i=1 uki
i
decomposes as ki = ai+2di+bi+ei, where ei := P
j̸=i e{i,j} counts the cross-term generators
2uiuj incident to coordinate i, B := P4
i=1 bi, and E := P
1≤i<j≤4 eij (so P4
i=1 ei = 2E). Its
2-adic valuation is at least (r−s2(r))+B +E, while parity requires 1−(ai mod 2) ≤bi +ei
and hence 4 −r ≤B + 2E. Thus: if B + E ≥2, the bound is ≥2; if B + E = 0, then
r = 4 and r −s2(r) = 3 ≥2; and if B + E = 1, then B + 2E ≤2, forcing r ≥2 and
(r −s2(r)) + (B + E) ≥1 + 1 = 2.
13


Table 2: Unconditional all-K 3-adic valuation law (Theorem 1.1) for K = 5 . . . 12. For every
K̸ = 8, strict b = 0 uniqueness holds and v3(denom(IK,4)) is exact; for K = 8, 16,101 is an
unconditional upper bound.
K
M = K!/120
48M −4 κ3(K)
Strict b=0 v3(denom(IK,4)) Lead mod3
Status
5
1
44
6
Yes
38
1
Exact (matches I5,4)
6
6
284
11
Yes
273
2 Exact (blind match I6,4)
7
42
2,012
9
Yes
2,003
2
Exact (new prediction)
8
336
16,124
23 Tie (B=5)
≤16,101
—
Upper bound (34·199)
9
3,024
145,148
31
Yes
145,117̸
≡0
Exact (infinite law)
10
30,240
1,451,516
31
Yes
1,451,485̸
≡0
Exact (infinite law)
11
332,640
15,966,716
35
Yes
15,966,681̸
≡0
Exact (infinite law)
12
3,991,680 191,600,636
33
Yes
191,600,603̸
≡0
Exact (infinite law)
Table 3: Progression of universal IK,4 denominator bounds at K = 5 and K = 6: Simplex 12K!−1
[3], version 1 per-basis 2180M−4348M−4, and version 2 Kummer-sharpened 2180M−6348M−4−κ3(M)
(using 61-bit CRT primes ≤261 −1).
Metric
K = 5 (M = 1)
K = 6 (M = 6)
Simplex
v1
v2 Kummer
Simplex
v1 v2 Kummer
Exponent pair (e2, e3)
(238, 119) (176, 44)
(174, 38) (1438, 719) (1076, 284)
(1074, 273)
Margin (∆2, ∆3) to true
(69, 81)
(7, 6)
(5, 0)
(373, 446)
(11, 11)
(9, 0)
61-bit CRT primes required
7
5
4
43
26
25
Divisor grid (e2 + 1)(e3 + 1)
28,680
7,965
6,825
1,036,080
306,945
294,550
Compression vs. simplex
1×
> 1054× > 8.1×1057×
1×
> 10316×
> 10322×
 Subcase B (B0 /∈Y ): Here all 5 target exponents k1, . . . , k5 are odd, and the single
odd-multiplicity e = 0 factor is (1 −αB0(u))−1 where αB0(u) ≡γ(u1 ± u5) (mod 2O)
(indexing supp(uY ) = {1, 2, 3, 4} and off-support = {5}). Thus GY,2(u; c) ∈O[[LY (u), u1 ±
u5, u2
1, . . . , u2
5, 2u1, . . . , 2u5, {2uiuj}1≤i<j≤5]]. Every contributing monomial decomposes
with a1 + c1 + b1 + e1, a2 + b2 + e2, a3 + b3 + e3, a4 + b4 + e4, c5 + b5 + e5 all odd (where
ei = P
j̸=i e{i,j}, B = P5
i=1 bi, Ein = P
1≤i<j≤4 eij, E5 = P4
i=1 ei5, E = Ein + E5),
contributing 2-adic valuation at least
(r −s2(r)) + v2
c1 + c5
c1

+ B + E.
If B + E ≥2, we are done.
Otherwise B + E ≤1: (i) if c1 is even, then 4 −r ≤
B + 2Ein + E5 ≤2(B + E), so B + E = 0 =⇒r = 4 (v2 ≥3) and B + E = 1 =⇒r ≥2
(v2 ≥1 + 1 = 2); (ii) if c1 is odd and c5 is even, parity at coordinate 5 forces b5 + E5 ≥1,
so B + E = 1 forces b1 = · · · = b4 = Ein = 0 and e2 + e3 + e4 ≤E5 ≤1, leaving
a2 mod 2 + a3 mod 2 + a4 mod 2 ≥2, hence r ≥2 and v2 ≥1 + 1 = 2; (iii) if both c1
and c5 are odd, then v2
c1+c5
c1

≥1, which gives ≥2 immediately if B + E = 1, while if
B + E = 0 then a2, a3, a4 are all odd so r ≥3 and v2 ≥1 + 1 = 2. Every case—quantified
universally over all a1..a4, c1, c5, b1..b5 and all 10 cross-term counts eij ∈Z≥0—is formally
machine-checked in Lean (thm11 digitSum subadditive and kummer two adic).
Hence every basis in the 180M −4 stratum satisfies v2(TermY ) ≥−(180M −6), while all
other strata have E2 ≤120M −1 < 180M −6 for all M ≥1. This establishes (3). The
concrete K = 5, 6 prime-count inequalities 210743273 < (261 −1)25, 23643446 > 10322, 2174338 <
(261 −1)4, 12119 < (261 −1)7, and 264381 > 8 × 1057 are kernel-certified with zero axioms in Lean
(thm04 k5 k6 k7 crt prime cuts).
14


Figure 1: Main quantitative results of version 2. (a) K = 6 denominator exponent compression
from simplex 12719 (43 primes) through v1 (26 primes) to v2 (210743273, 25 primes), closing the
3-adic gap to zero (273 = 273). (b) Exact Rank-1 Kummer 3-adic gain κ3(K) for K = 5 . . . 15,
showing strict b = 0 uniqueness for all K̸ = 8 and the unique Legendre boundary tie at K = 8. (c)
K = 5 3-adic orbit separation (Y± isolated at 38 > 34 > 20) and zero-gap Kummer attainment
on the independent 4D Cauchy profiles βtier (5 = 6 −1) and βasym (2 = 2 −0). (d) Distribution
of active-basis cardinalities across all 3,840 signed perturbations and summary of multi-opponent
prime suppression.
5
Independent 4D Cauchy Residue Verification and Multi-
Opponent Suppression
5.1
100% independent 4D Cauchy residue integration in Q(i)
To test Theorem 2.5 and Lemma 4.1 without any circularity (no Laurent–Xu bases, no shifts, no
chambers, and no external preprints), we evaluate I(β) independently for S4 × Z2-symmetric
Dirichlet profiles via exact 4-dimensional Fourier–Cauchy residues. Let XA ∼Gamma(βA, 1)
be independent (A ⊆{1, 2, 3, 4}) with βAc = βA. Pairing each subset A (4 /∈A, indexed by
m ∈{0, . . . , 7}) with Ac produces 8 independent bilateral Gamma variables Dm = XAc −XA
with characteristic function ϕm(t) = (1 + t2)−βm. The pairwise margins Sj = P7
m=0 εm,jDm
(εm,j ∈{±1}) have joint characteristic function
Φ(w1, w2, w3, w4) =
7
Y
m=0

1 +
 4
X
j=1
εm,jwj
2


−βm
∈L1(R4).
15


By S4×Z2 symmetry, I(β) = 1
16(1+6s2(β)+s4(β)), where s2 is computed by exact 1-dimensional
Laplace convolution and s4 equals the iterated principal-value integral
s4(β) = E


4
Y
j=1
sgn(Sj)

=
1
(πi)4 PV
Z
R4
Φ(w1, w2, w3, w4)
w1w2w3w4
dw1dw2dw3dw4.
(21)
Because every factor splits linearly over Q(i) as (Lm(w) + i)−βm(Lm(w) −i)−βm, applying
the 1-dimensional Cauchy operator Tw[F] = 2 P
Im(p)>0 Resw=p(F/w) + P
Im(p)=0 Resw=p(F/w)
successively in w4, w3, w2, w1 preserves linear factors with rational coefficients and purely imag-
inary shifts, evaluating s4(β) ∈Q in exact zero-float Q(i) arithmetic. Although individual
residue summands produced after integrating out w4 or w3 can contain apparent real poles
(such as w3 = −w2 of higher order), the full integrated function remains holomorphic in a strip
| Im(wj)| < δ (δ > 0) around R4 because all true singularities of Φ satisfy | Im(P εm,jwj)| = 1.
Evaluating the principal-value integral as the symmetric contour average 1
2 limε↓0+
R
R−iε +
R
R+iε

shifts every apparent real pole into the upper half-plane on one contour and out of it on the
other, assigning it exact weight 1 while every genuine upper-half-plane pole receives weight 2; all
singular Laurent parts of apparent real poles cancel identically in the sum, and exact Q-agreement
with coalesced Laurent–Xu across independent shifts and chambers confirms zero numerical or
symbolic drift.
Proposition 5.1 (Independent 4D Cauchy validation on three profiles). Evaluating (21) in
exact Q(i) arithmetic and cross-checking against coalesced Laurent–Xu (10) across two shifts
(c(1)̸ = c(2)) and two chambers (lex, 816 bases; rev, 1,256 bases) yields exact identity on all three
profiles:
1. βunit = (120) (N = 15): s2 = 0, s4 = 0, I(βunit) = 1
16.
2. βasym = (2, 114, 2, 14) (N = 17): s2 = 1225
214 , s4 = 14611
216·32 , and
I(βasym) = 869,035
220 · 32 ,
v3 = 2 = E3(Y±) −κ3(0, 0, 0, 0, 1)
(gap 0).
3. βtier (weight 2 on |A| ∈{0, 1, 3, 4}, weight 1 on |A| = 2; N = 25): s2 = 53361
220 , s4 =
−30394673
223·35 , and
I(βtier) = 2,630,439,775
227 · 35
,
E3(Y±) = 6,
κ3(1, 1, 1, 1, 1) = v3(5!) = 1 =⇒v3 = 5
(gap 0).
Notice that βtier provides a completely independent, non-trivial confirmation of Lemma 4.1:
the baseline bound predicts E3 = 6, the Rank-1 Kummer shift subtracts κ3(1, 1, 1, 1, 1) = 1, and
the independent 4D Cauchy integral produces v3 = 5 with zero gap!
5.2
Proof of Theorem 1.3 (multi-opponent classification and tangent-number
suppression)
Proof of Theorem 1.3. Parts (1)–(2): For m = 2, Hadamard’s bound (2d| det |)2 ≤(d + 1)d+1
for d ≤2 gives | det | ≤1, so M2 is totally unimodular (16 nonsingular, 11 feasible, 3
strictly interior bases, E2 = 6M2 −1).
For m = 3, Hadamard’s bound for d ≤3 gives
| det | ≤2, and exhaustive integer enumeration of
11
4

= 330 submatrices gives 208 uni-
modular bases plus the two unique | det | = 2 simplices T+ = {{1}, {2}, {3}, {1, 2, 3}} and
T−= {∅, {1, 2}, {1, 3}, {2, 3}} (both strictly interior with A−1
T±x3 = (1
4, 1
4, 1
4, 1
4)T , E2 = 36M3 −4;
Lean thm18 m3 two det2 bases and m2 unimodular). For m = 5, transforming a 6 × 6 {0, 1}-matrix
16


with top row all 1s to a 6 × 6 {±1}-matrix multiplies | det | by 25 = 32; by Ehlich’s theo-
rem [4], the maximum {±1} determinant of order 6 is 160 = 32 · 5, proving | det AY | ≤5.
Direct 6 × 6 determinant and inverse verification (Lean thm17 m5 explicit det5 interior basis)
certifies that Y (5)
= {∅, {1, 2}, {1, 3}, {2, 3, 4}, {2, 3, 5}, {1, 4, 5}} has det AY (5)
= 5 and
AY (5) · (1, 1, 1, 2, 2, 3)T = 10 x5 > 0.
Part (3) (Universal odd-m tangent-number suppression): Fix K ≥2r+2 and let X1, . . . , XK−1
be the pairwise margins of c0. By reversal symmetry and SK−1 exchangeability, all odd sign
moments vanish and every even sign moment s2j = E[Q2j
i=1 sgn(Xi)] depends only on j (s0 = 1).
Expanding 1X1>0,...,Xm>0 = 2−m Qm
i=1(1 + sgn(Xi)) gives
2mIK,m =
X
0≤2j≤m
m
2j

s2j
(0 ≤m ≤K −1).
Form the formal exponential generating functions F(t) := PK−1
m=0 IK,m
(2t)m
m!
and S(t) :=
P
0≤2j≤K−1 s2j t2j
(2j)! modulo tK. The binomial convolution identity reads F(t) ≡etS(t) (mod tK).
Splitting into even and odd parts gives Feven(t) ≡cosh(t) S(t) and Fodd(t) ≡sinh(t) S(t) ≡
tanh(t) Feven(t) (mod tK). Substituting the Taylor series tanh(t) = P∞
n=1(−1)n−1Tn t2n−1
(2n−1)!
(where Tn ∈Z>0 are the tangent numbers, satisfying cosh(t) tanh(t) = sinh(t)) and extracting
[t2r+1/(2r + 1)!] yields (6) identically:
22r+1IK,2r+1 =
r
X
j=0
(−1)r−j
2r + 1
2j

22jTr−j+1 IK,2j.
Because every coefficient on the right-hand side is an integer while the left-hand side mul-
tiplies IK,2r+1 only by 22r+1, clearing denominators introduces no odd prime factors, so
vp(denom(IK,2r+1)) ≤max0≤j≤r vp(denom(IK,2j)) for every odd prime p (IK,0 = 1). For r = 2
(m = 5), 2IK,5 = 1 −5IK,2 + 5IK,4 (Lean thm16), and since 5 ∤denom(IK,2) and 5 ∤denom(IK,4)
by Theorem 1.1, we obtain v5(denom(IK,5)) = 0 for every K ≥6.
6
Formal Verification, Scope Transparency, and Reproducibility
All discrete, matrix-algebraic, and number-theoretic pillars of this paper are independently
verified by two zero-float artifacts bundled in the companion MIT repository (https://github.
com/lluiseriksson/condorcet-padic-laurent-xu-v2), while the analytic inverse-Laplace /
Dominated Convergence derivation of Theorem 2.5 and the formal power-series membership
over O ⊂Qur
p in Lemma 4.1 are proved analytically in Sections 2–4:
1. Standalone
zero-Mathlib
Lean
4.36.0
library
(lean/CondorcetPadic/Core.lean,
Cokernel.lean, Kummer.lean, MultiOpponent.lean, lean/AuditAxioms.lean): compiles cleanly un-
der lake build with -DwarningAsError=true, 0 Mathlib imports, 0 sorryAx, 0 Lean.ofReduceBool,
and 0 warnings. Exact axiom audit (data/lean axioms audit.txt): 4 strictly zero-axiom
theorems (thm01, thm04, thm14, thm15), 3 using only [propext] (thm08, thm17, thm18), 7 us-
ing [propext, Quot.sound] (thm02, thm03, thm05, thm09, thm10, thm12, thm16), and 4 using
[propext, Classical.choice, Quot.sound] (thm06, thm07, thm11, thm13).
The 18 public the-
orems certify:
 thm01–thm05 (Core.lean): Hadamard/Ehlich inequalities (m = 2..5), Dirichlet symmetry
and sum 120M, universal all-M ≥1 dominance of Qv2 over Qv1 and 12120M−1, exact
K = 5, 6 CRT prime cuts (K=6: 43 →26 →25, > 10322×; K=5: 7 →5 →4,
8×1057 < 264381 < 1058), and CRT uniqueness.
17


 thm06–thm09 (Cokernel.lean): matrix-level proofs that det5 A = 0 over Z for all low-
weight F2 cokernels and all 15 S3 × {±1} zero-opponent F3 cokernel orbits (40 lines);
exact 5 × 5 determinant, adjugate, strict interiority, and mod-3 rank-1 collapse of Y±
across all 20 columns of M4; cokernel weight sums and universal mod-3 prefactor sign
+1 for all M.
 thm10–thm15 (Kummer.lean): universal all-n Legendre identities (p = 2, 3); universal
2-adic digit-sum subadditivity, r −s2(r) Kummer carry bound, and Subcases A/B
universal lower bound ≥2 quantified over all 10 quadratic cross-term counts eij;
universal Legendre strict-uniqueness criterion; infinite K ≥9 Case 1 (v ≥2) and
Case 2 (v ≥4, 2 digits3(A) < 3v −4) dominance inequalities plus global Y± dominance
(M ≥2); exhaustive kernel verification of strict b = 0 uniqueness at K = 5, 6, 7
(v3 = 38, 273, 2003) and the K = 8 boundary tie (16119 = 81 · 199); and zero-gap
Kummer sharpness on βasym and βtier.
 thm16–thm18 (MultiOpponent.lean): universal tangent-number sign-moment reductions
(m = 1, 3, 5, 7, 9 and W6, L6); matrix-level det6 = 5 and strict interiority of Y (5) in
M5; and matrix-level det4 = ±2 and strict interiority of T± in M3 together with
exhaustive certification of total unimodularity (| det3 | ≤1) for all 63 triples of columns
in M2.
2. AST-audited zero-float Python suite and pytest harness (scripts/verify condorcet
padic v2.py, tests/test condorcet padic v2.py, pinned data/verification report.json): audited
with 17,363 AST nodes and (0, 0, 0) float literals, banned CAS imports, or floating-point
divisions. It runs 5,214 exact assertions across 5 suites—including direct 3-adic evaluation
of Y± at M = 1 across multiple shifts (confirming v3 = 6 and shift-independent residues
2, 2 7→1 mod 3), direct 2-adic evaluation across all 13 feasible | det | = 2, |wopp| = 3 basis
classes at M = 1 (all achieving v2 ≥4 > 2), independent 4D Cauchy residue integration
on βunit, βasym, βtier cross-checked against coalesced Laurent–Xu, and a secondary blind
cross-check confirming that the external 420-digit I6,4 value from [3] satisfies both v3 = 273
and 3273I6,4 ≡2 (mod 3) exactly as predicted by (5). All 6/6 adversarial pytest suites
pass.
Open problems.
Two crisp questions remain: (1) Closing the residual 2-adic gap (5 bits
at K = 5 and 9 bits at K = 6, compared with our direct M = 1 computation showing
v2(2176 TermY ) ≥4 across all 13 feasible classes) via a fine mod-4/mod-8 Frobenius–Kummer
analysis of the 40 strictly interior | det | = 2 bases. (2) Determining whether the unique Legendre
boundary exception K = 8 (48M −9 = 34 · 199) still attains v3(denom(I8,4)) = 16,101 or
experiences cancellation with the |b| = 5 tie terms.
References
[1] Michel Brion and Mich`ele Vergne. Residue formulae, vector partition functions and lattice
points in rational polytopes. Journal of the American Mathematical Society, 10(4):797–833,
1997.
[2] Wolfgang Dahmen and Charles A. Micchelli. Translates of multivariate splines. Linear
Algebra and its Applications, 52–53:217–234, 1983.
[3] Bogdan Dumitru and Bogdan Ichim. The Condorcet paradox in six-candidate elections
under Impartial Anonymous Culture. Preprint, arXiv:2612.00073 [math.CO], 2026.
[4] Hartmut Ehlich.
Determinantenabsch¨atzungen f¨ur bin¨are Matrizen.
Mathematische
Zeitschrift, 83:123–132, 1964.
18


[5] William V. Gehrlein. Condorcet’s paradox and the likelihood of its occurrence: different
perspectives on balanced preferences. Theory and Decision, 52(2):171–199, 2002.
[6] William V. Gehrlein and Peter C. Fishburn. Condorcet’s paradox and anonymous preference
profiles. Public Choice, 26(1):1–18, 1976.
[7] Ernst Eduard Kummer. ¨Uber die Erg¨anzungss¨atze zu den allgemeinen Reciprocit¨atsgesetzen.
Journal f¨ur die reine und angewandte Mathematik, 44:93–146, 1852.
[8] Dominique Lepelley, Ahmed Louichi, and Hatem Smaoui. On Ehrhart polynomials and
probability calculations in voting theory. Social Choice and Welfare, 30(3):363–383, 2008.
[9] Achill Sch¨urmann. Exploiting polyhedral symmetries in social choice. Social Choice and
Welfare, 40(4):1097–1110, 2013.
[10] Mark C. Wilson and Geoffrey Pritchard. Probability calculations under the IAC hypothesis.
Mathematical Social Sciences, 54(3):244–256, 2007.
[11] Zhiqiang Xu.
Multivariate splines and polytopes.
Journal of Approximation Theory,
163(3):377–387, 2011.
19
