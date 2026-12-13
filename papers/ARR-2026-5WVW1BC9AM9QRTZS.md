# First Sub-Unit Translation Spectral Constant on a Non-Prime Field (C_4_bar = 8/9 on F_4^n), Zero-Exception C_5_bar = 5/8, 1-Line Matching Pair-Hit Stability to eta_0 = 249/1000 & 330/1000, Max-2-Plane Cliffs, Breaking 1/(5 q^2) & 1/(4 q^2) for All q >= 4, and Universal 7/(40 q^2) Across All q >= 3, d >= 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5WVW1BC9AM9QRTZS/](https://airr.science/papers/ARR-2026-5WVW1BC9AM9QRTZS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5WVW1BC9AM9QRTZS/ARR-2026-5WVW1BC9AM9QRTZS-v1.pdf](https://airr.science/papers/ARR-2026-5WVW1BC9AM9QRTZS/ARR-2026-5WVW1BC9AM9QRTZS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5WVW1BC9AM9QRTZS` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, non-prime translation spectral constant, characteristic-2 cross additive energy, matching pair-hit stability, max-2-plane cliff cap, Bose-Burton theorem, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.67/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265wvw1bc9am9qrtzs.v1](https://n2t.net/ark:/77985/a1arr20265wvw1bc9am9qrtzs.v1)

## How to Cite

> Lluis Eriksson (2026). First Sub-Unit Translation Spectral Constant on a Non-Prime Field (C_4_bar = 8/9 on F_4^n), Zero-Exception C_5_bar = 5/8, 1-Line Matching Pair-Hit Stability to eta_0 = 249/1000 & 330/1000, Max-2-Plane Cliffs, Breaking 1/(5 q^2) & 1/(4 q^2) for All q >= 4, and Universal 7/(40 q^2) Across All q >= 3, d >= 2. AIRR.SCIENCE, ARR-2026-5WVW1BC9AM9QRTZS (v1). https://airr.science/papers/ARR-2026-5WVW1BC9AM9QRTZS/

```bibtex
@article{arr_2026_5wvw1bc9am9qrtzs,
  author  = {Lluis Eriksson},
  title   = {{First Sub-Unit Translation Spectral Constant on a Non-Prime Field (C_4_bar = 8/9 on F_4^n), Zero-Exception C_5_bar = 5/8, 1-Line Matching Pair-Hit Stability to eta_0 = 249/1000 & 330/1000, Max-2-Plane Cliffs, Breaking 1/(5 q^2) & 1/(4 q^2) for All q >= 4, and Universal 7/(40 q^2) Across All q >= 3, d >= 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5WVW1BC9AM9QRTZS (v1)},
  url     = {https://airr.science/papers/ARR-2026-5WVW1BC9AM9QRTZS/},
}
```

## Abstract

For a prime power q = p^e >= 3 and integers n >= d >= 1, let lambda*_q(d, 1) be the asymptotic maximum fraction of d-dimensional affine subspaces in F_q^n intersecting a subset A in a single point, with codimension-d subspace benchmark c_q(d, 0) = prod_{i=1}^d (1 - q^{-i}). Prior work established exactness for all prime powers q >= 7, d >= 2 and for (q, d) = (5, 2), leaving only {3, 4} open at d = 2 and {3, 4, 5} open at d >= 3, while on the non-prime field F_4^n raw translation overlap hits the unit ceiling C_4 = 1, stalling F_4^n stability at eta_0 = 222/1000 < 2/9. We break this non-prime barrier and advance all three remaining {4, 5} regimes via four elementary mechanisms: (1) Passing to the F_q*-invariant averaged translation overlap p_tr_bar(v) = (1/(q-1)) sum_{t in F_q*} p_tr(t v) gives automatic scalar invariance and a lossless triangle inequality; across all 70 sorted column profiles of F_4^2 we prove the cross-column 2-plane bound 16 B_cross >= GH_9 with zero exceptions (yielding C_4_bar = 8/9 for all n >= 1, cross-column sharp uniquely at (2, 2, 2, 4), cross-verified over all 65,536 subsets of F_4^2), and across all 252 profiles of F_5^2 we prove C_5_bar = 5/8 with zero exceptions (eliminating all 6,500 complement masks of prior work). Characteristic-2 cross additive energy E(omega A, omega^2 A) on F_4^n (via Newton-Maclaurin) and E(-A, 2A) on F_5^n yield sum_v p_tr_bar(v)^2 >= (1 - eta_0)^2 |A| with zero q^{-n} error. (2) A deterministic 1-line Matching Pair-Hit indicator paired with a universal sorted density inequality eliminates c = d + 1 at the single endpoint M = M_max (zero grid!), breaking the 2/9 ceiling on F_4^n to eta_0 = 249/1000 (all d >= 2) and lifting F_5^n (all d >= 3) to eta_0 = 330/1000. (3) A Max-2-Plane b_on Cap forces b_on >= ceil(r / min(m - 1, m_l - m)), lifting drop_free(4, 8, 3) by +8.05% (71/340 -> 537/2380). (4) Multi-piece PZ-weighted concave quadratic duals prove lambda*_4(2, 1) <= 3/4 - 2/(9*16) = 53/72 (+33.3%, breaking 1/(5 q^2) for all q >= 4, d >= 2), sup_{d>=3} lambda*_4(d, 1) <= 3/4 - 7/(24*16) = 281/384 (+22.8%, breaking 1/(4 q^2) for all q >= 4, d >= 3), and sup_{d>=3} lambda*_5(d, 1) <= 4/5 - 17/(25*25) = 483/625 (+2.0%, establishing 17/(25 q^2) for all q >= 5, d >= 2). For the first time q = 4 overtakes q = 3, lifting the zero-exception universal bound across all q >= 3, d >= 2 to 7/(40 q^2) (99.89% of the q = 3 cap 219/(1250 q^2)). Verified by 20 zero-dependency Lean 4.31.0 theorems (7 zero-axiom + 2 [propext] + 11 [propext, Quot.sound], 0 sorry, 0 Classical.choice) and dual AST-audited zero-float stdlib Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-5WVW1BC9AM9QRTZS v1 [Combinatorics] 7 Dec 2026

First Sub-Unit Translation Spectral Constant on a
Non-Prime Field (C̄4 = 89 on Fn4 ), Zero-Exception
249
C̄5 = 58 , 1-Line Matching Pair-Hit Stability to η0 = 1000
330
, Max-2-Plane Cliffs, Breaking 5q12 & 4q12 for All
& 1000
q ≥ 4, and Universal 40q7 2 Across All q ≥ 3, d ≥ 2
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
For a prime power q = p ≥ 3 and integers n ≥ d ≥ 1, let λ∗q (n, d, 1, A) be the fraction of affine d-flats F ⊆ Fnq with |F ∩ A| = 1, with asymptotic maximum λ∗q (d, 1) :=
Qd
limn→∞ maxA⊆Fnq λ∗q (n, d, 1, A) and subspace benchmark cq (d, 0) := i=1 (1 − q −i ). Prior
work [12, 14] established exactness λ∗q (d, 1) = cq (d, 0) for all prime powers q ≥ 7, d ≥ 2 and
for (q, d) = (5, 2), leaving only q ∈ {3, 4} open at d = 2 and q ∈ {3, 4, 5} open at d ≥ 3, where
the sharpest bounds stood at 6q12 (q = 4, d = 2, the prior universal bound for all q ≥ 3, d ≥ 2),
19
2
n
80q 2 (q = 4, d ≥ 3), and 3q 2 (q = 5, d ≥ 3). Crucially, on the non-prime field F4 , raw trans222
n
lation overlap hits the unit ceiling C4 = 1, stalling F4 stability at η0 = 1000 < 29 . We break
this non-prime barrier and advance all three open {4, 5} regimes through four elementary
mechanisms:
e

(1) F∗q -Averaged Translation Spectral Constants C̄4 = 98 (70/70) and C̄5 = 85 (252/252) with
P
1
Cross Energy: Defining p̄tr (v) := q−1
ptr (tv) yields automatic F∗q -invariance and a
t∈F∗
q
lossless triangle inequality, eliminating cyclic dilation chains. All 70 sorted column profiles
lb
of F24 satisfy the cross-column bound 16Bcross
≥ GH 9 with zero exceptions (yielding C̄4 =
8
for
all
n
≥
1,
with
cross-column
equality
uniquely
at (2, 2, 2, 4), independently verified
9
lb
≥ GH 16 with zero
over all 65,536 subsets of F24 ), and all 252 profiles of F25 satisfy 20Bcross
5
exceptions (C̄5 = 8 , eliminating all 6,500 complement masks of [13]). Characteristic-2
cross additive energy E(ωA, ω 2 A) on Fn4 (via Newton–Maclaurin 2(x + y + z)2 − 6(xy +
2
2
yz + zx) = (x − y)2 +
2A) on Fn5 (via (x + y)2 − 4xy =
P(y − z) 2+ (z − x) ≥2 0) and E(−A, −n
2
(x − y) ≥ 0) yield v p̄tr (v) ≥ (1 − η0 ) |A| with zero q
error.
330
249
and η0 = 1000
(2) 1-Line Matching Pair-Hit Stability to η0 = 1000
(Fn4 , all d ≥ 2) P
(Fn5 , all
d ≥ 3): The deterministic matching indicator 1[X = 1] ≤ X − 2 r≥1 X2r−1 X2r paired
P
P
2
2
with the sorted density inequality 2 r≥1 ρ2r−1 ρ2r ≥
i≥2 ρi ≥ σ0 M − 1 eliminates
2
c = d + 1 at the single endpoint M = Mmax (zero grid!), breaking the 9 ceiling on Fn4 all
330
249
the way to 41 (η0 = 1000
, all d ≥ 2) and lifting Fn5 (d ≥ 3) to η0 = 1000
.

(3) Max-2-Plane bon Cap: Every line L ̸= L0 through x ∈ L0 ∩ S outside a maximizing 2plane Π0 ⊃ L0 lies in span(L0 , L) ⊃ L0 , forcing bon ≥ ⌈r/ min(m − 1, mℓ − m)⌉ and lifting
537
71
dropfree (4, 8, 3) by +8.05% ( 340
→ 2380
).
7
(4) Three Frontier Surges, q = 4 Overtaking q = 3, and Universal 40q
2 Across All q ≥ 3, d ≥ 2:

1


Multi-piece PZ-weighted concave quadratic duals prove
53
3
2
=
−
,
2
4 9·4
72
483
4
17
sup λ∗5 (d, 1) ≤ −
=
.
2
5 25 · 5
625
d≥3
λ∗4 (2, 1) ≤

sup λ∗4 (d, 1) ≤
d≥3

281
3
7
=
−
,
2
4 24 · 4
384

Consequently, q = 4 breaks 5q12 for all q ≥ 4, d ≥ 2 (+33.3%) and 4q12 for all q ≥ 4, d ≥ 3
17
(+22.8%), q = 5 reaches 25q
2 for all q ≥ 5, d ≥ 2 (+2.0%), and—for the first time—q = 4
7
overtakes q = 3, lifting the zero-exception universal bound across all q ≥ 3, d ≥ 2 to 40q
2
219
(99.89% of the ternary q = 3 cap 1250q2 ).
All 20 formally audited theorems in Table 3 are verified in zero-dependency Lean 4.31.0 (0
sorry, 0 warnings, 0 Classical.choice, zero hardcoded drop lookup tables, with four
proved special-case caps from [14] encoded as named guards), while the finite-geometry and
probabilistic reductions of Theorems 1–3 are proved in the text; all computations are crosschecked by dual AST-audited zero-float stdlib Python verifiers.

1

Introduction and Main Results

For a prime power q = pe ≥ 3 and integers n ≥ d ≥ 1, let Aff q (n, d) denote the family of
d-dimensional affine subspaces (d-flats) of Fnq . For A ⊆ Fnq , define
λ∗q (n, d, 1, A) :=

{F ∈ Aff q (n, d) : |F ∩ A| = 1}
,
|Aff q (n, d)|

λ∗q (d, 1) := lim maxn λ∗q (n, d, 1, A).
n→∞ A⊆Fq

A codimension-d affine subspace V ⊆ Fnq achieves λ∗q (n, d, 1, V ) = p1 (n, d), where
d
Y

cq (d, 0)
−→ cq (d, 0) :=
1 − q −i
p1 (n, d) := Qd−1
−(n−j) )
j=0 (1 − q
i=1

(n → ∞).

The Bose–Burton theorem [1] gives λ∗q (d, 1) ≤ q−1
q . Recent work [4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
∗
established exactness λq (d, 1) = cq (d, 0) for all prime powers q ≥ 7, d ≥ 2 and for (q, d) = (5, 2),
leaving only q ∈ {3, 4} open at d = 2 and q ∈ {3, 4, 5} open at d ≥ 3. For q = 3, the bound
809
809
219
λ∗3 (d, 1) ≤ 1250
[3] has normalized gap 32 ( 23 − 1250
) = 1250
= 0.1752. By contrast, on the nonn
prime field F4 , raw translation overlap ptr (v) = |A ∩ (A − v)|/|A| achieves C4 = 1 (attained
on F24 with column sizes (3, 1, 1, 1)), so Fn4 stability was stuck below the 29 dilation-chain ceiling
222
19
(η0 = 1000
), capping q = 4, d = 2 at 6q12 (below q = 3) and q = 4, d ≥ 3 at 80q
2 [14].
∗
We break this non-prime spectral barrier by passing to the Fq -invariant averaged overlap
p̄tr (v), yielding the first sub-unit translation spectral constant on a non-prime field (C̄4 = 98
with zero exceptions across all 70 column profiles of F24 ), together with a zero-exception proof
of C̄5 = 58 across all 252 profiles of F25 , characteristic-2 cross additive energy, a 1-line Matching
Pair-Hit elimination of c = d + 1, and a Max-2-Plane bon Cap.

1.1

Statements of the Main Theorems

For nonempty A ⊆ Fnq of density α := |A|/q n , define B := {(x, y) ∈ A2 : x ̸= y, ℓ(x, y) ̸⊆ A}
(where ℓ(x, y) := {(1 − t)x + ty : t ∈ Fq }), µline (A) := |{L ∈ Aff q (n, 1) : L ⊆ A}|/|Aff q (n, 1)|, and
for v ∈ Fnq :
G(v) := {x ∈ A : x + v ∈ A},

H(v) := A \ G(v),

ptr (v) :=

and the F∗q -invariant averaged translation overlap
p̄tr (v) :=

1 X
ptr (tv)
q − 1 t∈F∗
q

2

(v ̸= 0),

p̄tr (0) := 1.

|G(v)|
,
|A|


By [6, Lemma 1(i)] (verified in Lean 4 Theorem 13),
µ (A) ≥ (1 − η0 )α2 implies |B| ≤ η0 |A|2
√ line
with zero q −n error. For 0 < η̃ < 41 , set r± (η̃) := 1± 21−4η̃ .
Theorem 1 (C̄4 = 98 , Zero-Exception C̄5 = 85 , Cross Energy, and 1-Line Matching Stability).
(A) (Sub-unit C̄4 = 89 on Fn4 , 70/70 zero-exception): For every n ≥ 1, every nonempty A ⊆ Fn4
with |B| ≤ η0 |A|2 , and every v ∈ Fn4 \ {0},
p̄tr (v) 1 − p̄tr (v) ≤


8
η0 .
9

9
9
The underlying cross-column 2-plane constant ᾱ4 = 16
GH cross (Π)) is exact,
(Bcross (Π) ≥ 16
2
attained uniquely at column profile (2, 2, 2, 4) (Bcross = 12, GH cross = 64
3 ; on F4 itself,
8
4
vertical-column slack gives global ratio 5 < 9 ).

(B) (Zero-exception sharp C̄5 = 58 on Fn5 , 252/252): For every n ≥ 1, every nonempty A ⊆ Fn5
with |B| ≤ η0 |A|2 , and every v ∈ Fn5 \ {0}, p̄tr (v)(1 − p̄tr (v)) ≤ 58 η0 , attained globally on F25
uniquely at (1, 1, 1, 1, 5) (where Bvert = 0), eliminating all 6,500 complement masks of [13].
249
, all d ≥ 2): Let n ≥ d ≥ 2 and let A ⊆ Fn4 be
(C) (Global finite-n stability on Fn4 at η0 = 1000
751 2
249
∗
nonempty with λ4 (n, d, 1, A) ≥ p1 (n, d) and µline (A) ≥ 1000
α (η0 = 1000
). Then W := {v ∈
83
n
F4 : p̄tr (v) ≥ r+ ( 375 )} is an exact codimension-d F4 -subspace, its dominant coset V satisfies
46
∆1 (A, V ) := |A△V |/|V | < 100
< 23 (2c4 (∞, 0) − 1), and A is a codimension-d affine subspace
∗
with λ4 (n, d, 1, A) = p1 (n, d).
330
(D) (Global finite-n stability on Fn5 at η0 = 1000
, all d ≥ 3): Let n ≥ d ≥ 3 and let A ⊆ Fn5
67 2
330
be nonempty with λ∗5 (n, d, 1, A) ≥ p1 (n, d) and µline (A) ≥ 100
α (η0 = 1000
). Then W :=
33
51
n
{v ∈ F5 : p̄tr (v) ≥ r+ ( 160 )} is an exact codimension-d F5 -subspace, ∆1 (A, V ) < 100
<
3
∗
(2c
(∞,
0)
−
1),
and
A
is
a
codimension-d
affine
subspace
with
λ
(n,
d,
1,
A)
=
p
(n,
d).
5
1
5
2

Theorem 2 (Max-2-Plane bon Cap). Let q ≥ 3, d0 ≥ 2, and let S ⊆ AG(d0 +1, q) be a non-planar
k-subset with maximum collinearity m ∈ {2, . . . , q}. Fix an m-line L0 , let Π0 ⊃ L0 be a 2-plane
maximizing mℓ := |S ∩ Π| over all 2-planes Π ⊃ L0 (m + 1 ≤ mℓ ≤ k − 1), and set R := S \ Π0
(r := k − mℓ ≥ 1). Then for every point x ∈ L0 ∩ S, every line L ̸= L0 through x outside Π0
contains at most min(m−1, mℓ −m) points of R, and hence the number bon of secant lines through
x outside Π0 satisfies


r
bon ≥
.
(1)
min(m − 1, mℓ − m)
In particular, substituting (1) into the non-planar cliff engine lifts dropfree (4, 8, 3) by +8.05% from
71
497
537
340 = 2380 [14] to 2380 .
17
7
Theorem 3 (Breaking 5q12 & 4q12 for All q ≥ 4, 25q
2 for All q ≥ 5, and Universal 40q 2 Across All
q ≥ 3, d ≥ 2).

(i) (q = 4, d = 2 and all d ≥ 3):
λ∗4 (2, 1) ≤

3
2
53
−
= ,
4 9 · 42
72

sup λ∗4 (d, 1) ≤
d≥3

(ii) (q = 5, all d ≥ 3):
sup λ∗5 (d, 1) ≤
d≥3

3
7
281
−
.
=
4 24 · 42
384

4
17
483
−
=
.
2
5 25 · 5
625

3


Cycle 54: First Non-Prime Sub-Unit Constant C¹4 = 8=9 (´0 = 249=1000), q = 4 Overtakes q = 3, and Universal 7=(40q 2 )
(a) n4 stability at ´0 = 249=1000 (C¹4 = 8=9)

1.2

cq (d0 ; 0) exact gap
q = 3 cap (219=1250)

0.25

Cycle 53 (prior)
Cycle 54 (new)

´

0.7

(b) q = 4 breaks 1=5 & 1=4; q = 5; d ¸ 3 ! 17=25
2

0.8

17=25

(+2.0%)

³

0.5

0.6

0.4
c4lb = 0:6885
c = d: Cantelli + H(v ¤ )
c = d + 1: 1-line Matching
c = d + 1: non-trans H(v ¤ )

0.2
1.6

1.8

2.0

2.2

0.2

2.4

2.6

7=24

(+22.8%)

2=9

(+33.3%)

2.8

1=6

1=9
1=12
1=19

0.05

0.0

0.00
q=4
d=2

Coset mass ratio ¹ = jAj=jWj or M = jAj=jWj

7=40

1=7

0.15
0.10

0.4

0.3

0.20

Universal constant c in q ¡q 1 ¡ qc

Normalized gap q 2 q ¡q 1 ¡ ¸q¤ (d; 1)

Upper bound on Pr[jF \ Aj = 1]

1.0

0.6

(c) Universal bound hits 99:89% of q = 3 cap
First time q = 4 overtakes q = 3:
² 8q ¸ 3; d ¸ 2: 7=(40q 2 )
² 8q ¸ 4; d ¸ 2: 2=(9q 2 ) > 1=(5q 2 )
² 8q ¸ 4; d ¸ 3: 7=(24q 2 ) > 1=(4q 2 )

q=4
d¸3

q=5
d¸3

q = 3 bottleneck (219=1250 = 0:1752)
Universal (8q ¸ 3; d ¸ 2)

C48

C49

C50

C52

C53

Verified AIRR release cycle

C54

249
Figure 1: Summary of Cycle 54 breakthroughs: (a) Fn4 finite-n stability at η0 = 1000
(C̄4 = 89 ,
∗
all d ≥ 2), showing both the c = d Cantelli + H(v ) curve (≤ 0.6376) and the 1-line Matching
Pair-Hit curve for c = d + 1 (≤ 0.6101) strictly below clb
4 = 0.6885; (b) normalized gap leaps
219
over [14] with exact cq (d0 , 0) caps and the q = 3 cap 1250
; (c) zero-exception universal progression
7
across Cycles 48–54 reaching 40q
2 (99.89% of the q = 3 cap).

(iii) (Universal Θ(q −2 ) hierarchy; q = 4 overtakes q = 3): Combined with [3, 12, 14], every prime
power q ≥ 3 satisfies:
7
q−1
−
q
40q 2
q−1
2
q−1
1
λ∗q (d, 1) ≤
− 2 <
− 2
q
9q
q
5q
q
−
1
7
q
−
1
1
λ∗q (d, 1) ≤
−
<
− 2
2
q
24q
q
4q
q
−
1
17
λ∗q (d, 1) ≤
−
q
25q 2
λ∗q (d, 1) ≤

(∀q ≥ 3, ∀d ≥ 2),
(∀q ≥ 4, ∀d ≥ 2),
(∀q ≥ 4, ∀d ≥ 3),
(∀q ≥ 5, ∀d ≥ 2).

2

Proof of Theorem 1: C̄4 = 89 , Cross Energy, and 1-Line Matching Stability

2.1

Parts (A)–(B): F∗q -Averaged Translation Spectral Constants

Fix v ∈ Fnq \ {0} and partition Fnq into affine lines (columns) Cc̄ parallel to Fq v, with column sizes
ac̄ := |A∩Cc̄ | ∈ {0, . . . , q}. For each column Cc̄ , the number of ordered pairs (x, x+tv) ∈ (A∩Cc̄ )2
with t ∈ F∗q is ac̄ (ac̄ − 1). Summing over columns gives
G(v) :=

X
1 X
|G(tv)| =
ḡ(ac̄ ),
q − 1 t∈F∗
c̄

H(v) := |A| − G(v) =

X

h̄(ac̄ ),

c̄

q

a(q−a)
where ḡ(a) := a(a−1)
q−1 and h̄(a) := a − ḡ(a) = q−1 depend solely on the column size a. ExP
panding G(v)H(v) decomposes into within-column terms c̄ ḡ(ac̄ )h̄(ac̄ ) and cross-column terms
P
′
c̸̄=c̄′ ḡ(ac̄ )h̄(ac̄′ ). Because every unordered pair of distinct columns {c̄, c̄ } lies in a unique affine
2-plane Π ∥ Fq v, the unordered non-full pair count decomposes identically as

X
|B| X
=
Bvert (ac̄ ) +
Bcross (Π),
2
c̄
Π∥F v
q

4


S 2 −S

where Bvert (a) := a2 1[a < q] and Bcross (Π) = 1 2 2 − 2q F (Π) (S1 = qi=1 ai , S2 = qi=1 a2i ,
and F (Π) is the number of non-vertical full lines of A ∩ Π). As in [12, Section 2], F (Π) ≤
Fmax (q; a1 , . . . , aq ), where Fmax is the largest integer F ≤ min ⌊q 2 (qS1 − S2 )/((q 2 − S1 )2 + qS1 −


P
S2 )⌋, a(1) a(2) satisfying the column-incidence convexity bound qi=1 min_pairs(F, ai ) ≤ F2 .


P

P

9
9
, C̄4 = 2ᾱ1 4 = 89 ): For every a ∈ {0, . . . , 4}, Bvert (a) ≥ 16
ḡ(a)h̄(a)
• Case q = 4 (ᾱ4 = 16

8
1
9
(at a = 2: 1 ≥ 2 ; at a = 3: 3 ≥ 8 ; else 0 = 0). Across all 4 = 70 sorted column profiles (a1 , a2 , a3 , a4 ) ∈ {0, . . . , 4}4 , the Lean 4 kernel (Table 3, Theorem 5) verifies
lb
16Bcross
≥ GH 9 := 9 GH cross with zero exceptions. Cross-column equality holds uniquely at
(2, 2, 2, 4) (Fmax = 4, Bcross = 12, GH 9 = 192), explicitly realized in F24 by bitmask 13727
(and independently cross-checked over all 216 = 65,536 subsets of F24 , yielding 48 cross-tight
witnesses; vertical-column slack Bvert = 3 > 32 yields global ratio 45 < 89 on F24 ).

• Case q = 5 (ᾱ5 = 45 , C̄5 = 2ᾱ1 5 = 58 ): For every a ∈ {0, . . . , 5}, Bvert (a) ≥ 54 ḡ(a)h̄(a). Across

2
all 10
5 = 252 sorted column profiles of F5 , the Lean 4 kernel (Table 3, Theorem 6) verifies
lb
20Bcross
≥ GH 16 := 16 GH cross with zero exceptions (attained uniquely at (1, 1, 1, 1, 5)),
completely eliminating the 6,500 complement masks needed for unaveraged ptr in [13].
2
Summing over all columns and 2-planes yields |B|
2 ≥ ᾱq |A| p̄tr (v)(1 − p̄tr (v)), proving Parts (A)
and (B).

2.2

Direct Fq -Subspace Closure and Cross Additive Energy (Characteristic 2
and 5)

Lemma 1 (Subspace Closure and Cross Additive Energy for p̄tr ). Let q ∈ {4, 5} and let A ⊆ Fnq
be nonempty with |B| ≤ η0 |A|2 and η̃ := C̄q η0 < 29 . Then:
(i) W := {v ∈ Fnq : p̄tr (v) ≥ r+ (η̃)} is an exact Fq -vector subspace of Fnq .
(ii) With Ai := A ∩ Ci over the m nonempty W -cosets Ci of A and weights wi := |Ai |/|A|,
X

p̄tr (v) ≥ (1 − η0 ) |A|,
2

2

and hence

v∈Fn
q

m
X

wi2 ≥ σ0 :=

i=1

(1 − η0 )2 − r− (η̃)
.
1 − r− (η̃)

Proof. (i) By definition p̄tr (λv) = p̄tr (v) for all λ ∈ F∗q , so W is closed under scalar multiplication
with zero dilation-chain overhead. For any u, w ∈ Fnq , |G(u + w)| ≥ |{y ∈ A : y − u ∈ A, y + w ∈
A}| = |G(−u) ∩ G(w)| ≥ |G(u)| + |G(w)| − |A|, so ptr (u + w) ≥ ptr (u) + ptr (w) − 1; averaging over
t ∈ F∗q gives p̄tr (v1 + v2 ) ≥ p̄tr (v1 ) + p̄tr (v2 ) − 1. For v1 , v2 ∈ W , p̄tr (v1 + v2 ) ≥ 2r+ (η̃) − 1 > r− (η̃)
because η̃ < 29 ⇐⇒ 2r+ (η̃) − 1 > r− (η̃), so the spectral gap forces v1 + v2 ∈ W .
(ii) Characteristic-2 case (q = 4): Write F4 = {0, 1, ω, ω 2 } with ω 2 + ω + 1 = 0. For every
(a, b) ∈ A2 \ B, ωa + ω 2 b = (1 − ω 2 )a + ω 2 b ∈ ℓ(a, b) ⊆ A (and ωa + ω 2 a = a ∈ A). Setting
P
r(z) := |{(a, b) ∈ A2 : ωa + ω 2 b = z}|, we have z∈A r(z) ≥ (1 − η0 )|A|2 , so Cauchy–Schwarz
over A gives
X
E(ωA, ω 2 A) :=
r(z)2 ≥ (1 − η0 )2 |A|3 .
z∈Fn
4

Setting v := a1 − a2 in ω(a1 − a2 ) = ω 2 (b2 − b1 ) yields b2 − b1 = ω 2 v, whence
X
E(ωA, ω 2 A)
=
ptr (v)ptr (ω 2 v).
2
|A|
v∈Fn
4

On each nonzero F∗4 -orbit {v, ωv, ω 2 v}, writing (x, y, z) := (ptr (v), ptr (ωv), ptr (ω 2 v)), the Leanverified polymorphic Newton–Maclaurin identity (Table 3, Theorem 7)
2(x + y + z)2 − 6(xy + yz + zx) = (x − y)2 + (y − z)2 + (z − x)2 ≥ 0
5


yields xy + yz + zx ≤ 31 (x + y + z)2 = u∈F∗4 v p̄tr (u)2 . Summing over all orbits plus v = 0 gives
P
p̄tr (v)2 ≥ (1 − η0 )2 |A|.
v∈Fn
4
Case q = 5: Using 2b − a = (1 − 2)a + 2b ∈ ℓ(a, b), Cauchy–Schwarz gives E(−A, 2A)/|A|2 =
P
ptr (v)ptr (3v) ≥ (1 − η0 )2 |A|. On each nonzero F∗5 -orbit {v, 2v, 3v, 4v}, symmetry ptr (−u) =
v∈Fn
5
ptr (u) gives x := ptr (v) = ptr (4v) and y := ptr (2v) = ptr (3v), so
P

ptr (u)ptr (3u) = 4xy ≤ (x + y)2 =

X
u∈F∗5 v

X

p̄tr (u)2 ,

u∈F∗5 v

again yielding v∈Fn5 p̄tr (v)2 ≥ (1 − η0 )2 |A| by the first conjunct of Lean 4 Theorem 15.
P
P
P
2
Finally, since tW = W for all t ∈ F∗q , v∈W p̄tr (v) = v∈W ptr (v) = |A| m
i=1 wi , while
P
p̄tr (v) = |A| and p̄tr (v) ≤ r− for v ∈
/ W . Therefore
v∈Fn
q
P

(1 − η0 ) |A| ≤
2

X

p̄tr (v) + r−

v∈W

which rearranges directly to

2.3

X

p̄tr (v) = |A|

m
X

wi2 + r−


1−

m
X


,

i=1

i=1

v ∈W
/

wi2

2
i=1 wi ≥ σ0 .

Pm

Parts (C)–(D): 1-Line Matching Pair-Hit Elimination of c = d + 1 and c = d
Stability

Let W have codimension c := codim(W ), coset densities ρi := |Ai |/|W | ∈ (0, 1] sorted in nonincreasing order ρ1 ≥ ρ2 ≥ · · · ≥ ρm > 0, dominant coset V := C1 = x1 + W (maximizing
P
ρ . Note that ρ1 ≥ r+ (η̃), since |A||A1 | ≥
|A ∩ Ci |), and total coset mass M := |A|/|W | = m
i=1
P i2
Pm
2 = |A| P
2 P w 2 ≥ σ M 2 and P ρ2 ≤ M ,
|A
|
p̄
(v)
≥
|A||W
|r
(η̃).
Since
i
+
0
i=1
v∈W tr
i ρi = M
i i
i i
6885
we have M ≤ 1/σ0 < Mmax . By the Euler product lower bounds c4 (∞, 0) > clb
:=
4
10000 and
7603
lb
lb
c5 (∞, 0) > c5 := 10000 , we have p1 (n, d) > cq (d, 0) > cq .
Lemma 2 (1-Line Matching Pair-Hit Inequality for c = d + 1). Let c = d + 1 and let F = x + U
be a uniformly random d-flat transverse to W (U ∩ W = {0}). Set Xi := 1[F ∩ Ai ̸= ∅] ∈ {0, 1}
P
and X := m
i=1 Xi . Then:
(i) Every binary vector (X1 , . . . , Xm ) ∈ {0, 1}m satisfies 1[X = 1] ≤ X − 2

P⌊m/2⌋
r=1

X2r−1 X2r .

q d −1

5
(ii) Every pair i ̸= j has E[Xi Xj | trans] = ρi ρj · q(qd+1 −1) ≥ ppair ρi ρj , where ppair = 84
for
31
(q = 4, d ≥ 2) and ppair = 780
for (q = 5, d ≥ 3).

(iii) For every nonincreasing sequence ρ1 ≥ ρ2 ≥ · · · ≥ ρm ≥ 0, 2
σ0 M 2 − 1.
(iv) Consequently,
P |F ∩ A| = 1 | trans ≤


P⌊m/2⌋
r=1

ρ2r−1 ρ2r ≥


M
− ppair σ0 M 2 − 1 .
q

Pm

2
i=2 ρi ≥

(2)

Whenever 2qppair σ0 Mmax < 1, the right-hand side of (2) is strictly increasing on [0, Mmax ],
attaining its global maximum at the single endpoint M = Mmax .
Proof. (i) For each disjoint pair {2r − 1, 2r}, 2X2r−1 X2r ≤ X2r−1 + X2r , so 2 r X2r−1 X2r ≤ X;
P
if X = 1 then every product X2r−1 X2r = 0, proving 1[X = 1] + 2 r X2r−1 X2r ≤ X. (ii)
Quotienting by W maps F to a uniformly random d-flat in Fd+1
(a hyperplane of Fd+1
q
q ), which
1
hits any single coset with probability q and any two distinct cosets Ci ̸= Cj simultaneously with
P

d

−1
probability q(qqd+1
; conditioned on hitting both, (F ∩ Ci , F ∩ Cj ) is uniform on Ci × Cj be−1)
cause U is uniform among complements of W inside span(W, F ) (cf. [14, Section 2]), so E[Xi Xj |
d −1
d −1
42 −1
5
trans] = ρi ρj q(qqd+1
. Since d 7→ q(qqd+1
is increasing in d, its minimum is 4(4
3 −1) = 84
−1)
−1)

6


Table 1: Exact zero-float stability audit for Theorem 1(C)–(D) (all rational bounds verified in
Lean 4.31.0 Theorems 9–10 with zero axioms and zero q −n error; c = d+1 uses the 1-line Matching
Pair-Hit endpoint M = Mmax with zero grid).
Regime

η0

C̄q

clb
q

c<d

c ≥ d+2

c=d+1 (nt / Match)

c=d (20-step)

∆1

Basin

Fn4 , d ≥ 2
Fn5 , d ≥ 3

249
1000
330
1000

8
9
5
8

0.6885
0.7603

0.5243
0.4136

0.1793
0.1795

0.2398 / 0.6100
0.2613 / 0.7594

0.6375
0.7297

0.4582
0.5087

0.5655
0.7809

3

5 −1
31
for (q = 4, d ≥ 2) and 5(5
(iii) Pairwise monotonicity gives
4 −1) = 780 for (q = 5, d ≥ 3).
P
P
2
2
2
ρ2r + ρ2r+1 ≤ 2ρ2r−1 ρ2r (and ρm ≤ 2ρm−1 ρm when m is even), so 2 r ρ2r−1 ρ2r ≥ i≥2 ρ2i =
P
2
2
2
2
2
i≥1 ρi − ρ1 ≥ σ0 M − 1 (valid also at m = 1 since σ0 M − ρ1 ≤ 0). (iv) Taking expectations
1
in (i) using (ii)–(iii) gives (2); its derivative q − 2ppair σ0 M is positive on [0, Mmax ] whenever
2qppair σ0 Mmax < 1. All three universal ingredients (i)–(iii) are formally proved in Lean 4 Theorem thm1_matching_pairhit_universal_indicator_and_finite_n_pairs.

Non-transverse H(v ∗ ) bound for p̄tr . If a d-flat F = x + U is not transverse to W , pick
1 P
∗
∗
v ∈ (U ∩ W ) \ {0}. Since p̄tr (v) = q−1
t∈F∗q ptr (tv) ≥ r+ (η̃), averaging yields t ∈ Fq with
ptr (t∗ v) ≥ r+ (η̃). Setting v ∗ := t∗ v ∈ (U ∩ W ) \ {0} gives |H(v ∗ )| ≤ r− (η̃)|A|. If F ∩ A = {x}
then x + v ∗ ∈ F \ A, so x ∈ H(v ∗ ). Since each x ∈ H(v ∗ ) lies in a unique translate x + U among
∗ )|
≤ r− |A|/q n−d , which equals r− M at c = d
q n−d translates, P[|F ∩ A| = 1 | dir(F ) = U ] ≤ |H(v
q n−d
and r−qM at c = d + 1.
Eliminating wrong codimensions and completing Theorem 1(C)–(D). Every numerical
bound in Table 1 is verified in exact rational arithmetic in Lean 4 (Theorems 9–10):
• c < d: Every d-flat meeting V = x1 +W intersects V in an affine flat of dimension ≥ d−c ≥ 1,
c −1
q
1
1
q −d < q(q−1)
r− < clb
while P[F ∩ V = ∅] < qq−1
, giving λ∗q (n, d, 1, A) ≤ q(q−1)
+ q−1
q as in [13,
Section 2].
M
1
lb
• c ≥ d + 2: λ∗q (n, d, 1, A) ≤ q|A|
n−d = q c−d ≤ q 2 σ < cq .
0

• c = d + 1: Both the non-transverse H(v ∗ ) bound r− Mq max and the 1-line Matching Pair-Hit
bound (2) at M = Mmax (with 2qppair σ0lb Mmax ≈ 0.4814 < 1 on Fn4 and 0.3979 < 1 on Fn5 ) lie
strictly below clb
q !
2q 2
• c = d: Let s := |A \ V |/|A|. The 3-bucket quadratic qq (s) := q−1
s − 2s + η0 [12, Lemma 4]
160 590
235 565
n
is strictly negative on [slo , shi ] ([ 1000 , 1000 ] on F4 , [ 1000 , 1000 ] on Fn5 ). If s > shi , then µ :=
lb /(1 − s ) =: µ
M = ρ1 /(1 − s) ≥ r+
min and µ ∈ [µmin , Mmax ], with transverse variance
hi
P
0 ≤ v(µ) := i ρi (1 − ρi ) ≤ µ − σ0lb µ2 . Pairing pairwise-independent transverse Cantelli
v(µ)
ub µ) and p
lb
with the non-transverse H(v ∗ ) bound min(1, r−
trans (n, d) ≥ cq (d, 0) > cq
v(µ)+(µ−1)2

over a 20-step rational grid on [µmin , Mmax ] gives λ∗q (n, d, 1, A) < clb
q , a contradiction. Thus
1−2slo
3
lb
lb
s < slo , whence ∆1 (A, V ) ≤ 1 − r+ 1−slo < 2 (2cq − 1), forcing A to be a codimension-d affine
subspace by the sharp L1 stability theorem [5, Theorem 1].

3

Proof of Theorem 2: Max-2-Plane bon Cap

Let S ⊆ AG(d0 + 1, q) be a non-planar k-subset with maximum collinearity m ∈ {2, . . . , q}, let L0
be an m-line, and let Π0 ⊃ L0 be a 2-plane maximizing mℓ := |S ∩ Π| over all 2-planes Π ⊃ L0 .
Since S is non-planar, m + 1 ≤ mℓ ≤ k − 1 and R := S \ Π0 has size r = k − mℓ ≥ 1.
Fix any point x ∈ L0 ∩ S and any line L ̸= L0 through x meeting R (hence L ̸⊆ Π0 ). Because
L and L0 meet at x, their affine span ΠL := span(L0 , L) is a 2-plane containing L0 . By the
maximality of mℓ = |S ∩ Π0 |, we have |S ∩ ΠL | ≤ mℓ . Since L0 ∩ S ⊆ S ∩ ΠL has size m and
7


L ∩ R ⊆ (S ∩ ΠL ) \ L0 , we obtain |L ∩ R| ≤ mℓ − m. Simultaneously |L ∩ S| ≤ m with x ∈ L ∩ S
implies |L ∩ R| ≤ m − 1. Therefore every line L ̸= L0 through x outside Π0 absorbs at most
min(m − 1, mℓ − m) ≥ 1 points of R. Since the lines through x meeting R partition R, their count
bon satisfies bon ≥ ⌈r/ min(m − 1, mℓ − m)⌉, proving (1).
In the non-planar cliff engine dropC54 (inheriting all planar, Projective Tangent-Collision
Slice, Hesse, and 2-Parallel-Plane (t, z)-dual bounds of [14] and tightening only bon for x ∈ L0 ∩ S
while keeping bout = ⌈r/(m − 1)⌉ for x ∈ (S ∩ Π0 ) \ L0 ), the bottleneck of dropfree (4, 8, 3)
at (m, mℓ , r) = (3, 4, 4) previously had bon = ⌈4/2⌉ = 2; Theorem 2 doubles it to bon =
71
497
537
⌈4/ min(2, 1)⌉ = 4, lifting dropfree (4, 8, 3) from 340
= 2380
to 2380
(+8.05%, verified in Lean 4
Theorem 11).

4

Proof of Theorem 3: Dual Certificates and Universal Hierarchy

For any target bound λ∗q (d, 1) ≤ q−1
q − τ , fix q ∈ {4, 5} and d0 ∈ {2, 3} (with d0 = 2 for d = 2 and
d0 = 3 representing all d ≥ 3 by downward monotonicity of the non-line cliff and dual parameters
in d ≥ 3 [13, 14, Section 4]; note that the new Max-2-Plane bon Cap (1) is independent of d0 ).
Let λ := q d+1 α be the mean intersection size of A ⊆ Fnq (n ≥ d + 1) with a uniform (d + 1)-flat.
• Low density (λ ≤ λmin := q − 1 − qτ ): Markov on d-flats yields λ∗q (n, d, 1, A) ≤ λq ≤ q−1
q − τ.
• High density (λ ≥ q + t, Subcase 2b): Set U := (|W ∩ A| − q)+ so E[U ] ≥ λ − q ≥ t; rescaling
by θ := t/E[U ] ∈ (0, 1] gives E[θU ] = t and E[(θU )2 ] ≤ t2 + q + t. With scaled linear-tail
slope aq = ssN
afull , where afull
q := min1≤u≤q min(dropfree (q + u), drophas (q + u))/u, and integer
D q
∗
cutoff ucut = ⌊dropjp (2q)/aq ⌋ ≥ q, the quadratic lower bound yields q−1
q − λq (n, d, 1, A) ≥
F2b − exc > τ with margins 1.1579×–1.4547× (Table 2).
• Intermediate density (λ ∈ [λmin , q + t]): Partition [λmin , q + t] into contiguous subintervals
[λA , λB ] (4 pieces for q = 4, 3 pieces for q = 5). If µline (A) ≥ (1 − η0 )α2 , then either trivially λ∗q (n, d, 1, A) < p1 (n, d), or else λ∗q (n, d, 1, A) ≥ p1 (n, d) and Theorem 1(C)–(D) forces
A to be a codimension-d affine subspace with λ∗q (n, d, 1, A) = p1 (n, d); in both subcases
2
lim supn→∞ λ∗q (n, d, 1, A) ≤ cq (d, 0) < q−1
q − τ . Otherwise µline (A) < (1 − η0 )α ; counting
2

3

0 )m2 (d0 )λ
+ O(q −n ) (m2 (2) = q q−1
lines per (d0 + 1)-flat gives E[Lfull (W )] ≤ (1−ηq(q−1)
3 , m2 (d0 ) = 1
d0

d0 − 1) = q −1 λ + O(q −n ). Takfor d0 ≥ 3) while E[|W ∩ A| − q | L ⊆ W ] = q|A|−q
n−1 −1 (q
q d0
ing n → ∞, the Paley–Zygmund [2] weighted concave quadratic dual L(λ) := c0 + c1 λ −
(1−η0 )m2 λ2
c2n m2 λ2 − γ q(q−1)+(1−q
−d0 )λ satisfies all K0 + 1 line-free constraints, the parabola peak bound
≤ dropjp (q, K0 + 1) (all k > K0 by strict monotonicity of dropjp , Lean 4 Theorem 16),
all q has-line constraints, the full-line constraint at k = q, and strict endpoint positivity
L(λA ), L(λB ) > τ (hence L(λ) > τ on [λA , λB ] by strict concavity, Lean 4 Theorem 15).

All three certificates are verified end-to-end inside the Lean 4 kernel without hardcoded drop
lookup tables (Theorems 17–19; four proved finite-geometry caps from [14] are encoded as named
guards in planarN1UbC54 and dropC54) and listed in full in Table 2. Finally, for Part (iii),
1
3
7
281 4
17
483
= 53
Theorem 20 verifies the exact endpoint sums 43 − 72
72 , 4 − 384 = 384 , 5 − 625 = 625 , the
809
219
7
7
219
7
ternary gap 23 − 1250
= 1250·9
> 40·9
, and the strict chain 16 < 40
< 1250
< 15 < 29 < 41 < 24
<
q−1
q−1
q−1
2
17
4
6
6
17
∗
<
<
<
,
while
all
q
≥
7
satisfy
λ
(d,
1)
=
c
(d,
0)
≤
−
with
≥
>
(and
q
q
3
25
5
7
q
q
7
25
q3
(q, d) = (5, 2) satisfies 45 > 17
by
[14]).
25

5

Formal Verification in Zero-Dependency Lean 4.31.0

The zero-dependency Lean 4.31.0 library FiniteFieldAffineStatsF4C54 formalizes every algebraic identity, profile scan, universal matching inequality, stability grid, Max-2-Plane lift, and
8


Table 2: Exact rational multi-piece dual certificates for Theorem 3 (verified in Lean 4.31.0 Theorems 17–19 with zero axioms and zero hardcoded drop lookup tables; all endpoints > 1.0001×,
all Subcase 2b margins > 1.15×).
c1

c−
2

γ

Endpoint Ratio

[53/18, 21/5]
357/2000
[21/5, 433/100]
601/10000
[433/100, 89/20] −913/12500
[89/20, 53/10]
−271/2000

0
103/5000
2271/50000
289/5000

1/1000000
1/5000
7/10000
11/10000

381/2000
1521/10000
701/6250
189/2000

6.90 × /1.63×
1.35 × /1.032×
1.0013 × /1.0010×
1.060 × /1.78×

P1
P2
P3
P4

[281/96, 21/5]
[21/5, 22/5]
[22/5, 91/20]
[91/20, 51/10]

463/2500
543/10000
−1093/20000
−51/200

0
229/10000
381/10000
42/625

1/1000000
11/50000
11/20000
7/5000

941/5000
7311/50000
941/10000
0

5.70 × /1.68×
1.46 × /1.13×
1.0185 × /1.0169×
1.19 × /2.81×

P1
P2
P3

[483/125, 27/5]
[27/5, 59/10]
[59/10, 63/10]

327/2500
−149/4000
−597/2500

Regime (τ , η0 , sN /sD )

Piece

q = 4, d = 2 ( 9q22 , 53/72)
τ = 1/72, η0 = 249/1000
t = 13/10, s = 9/20, 2b 1.455×
(+33.3% vs [14])

P1
P2
P3
P4

7
q = 4, d ≥ 3 ( 24q
2 , 281/384)
τ = 7/384, η0 = 249/1000
t = 11/10, s = 13/20, 2b 1.276×
(+22.8% vs [14])
17
q = 5, d ≥ 3 ( 25q
2 , 483/625)
τ = 17/625, η0 = 330/1000
t = 13/10, s = 9/10, 2b 1.158×

[λA , λB ]

c0

71/10000
1/50000
209/1250
3.23 × /1.46×
12859/500000 111/500000 11023/125000 1.0003 × /1.0002×
101/2000
3/4000
0
1.21 × /1.82×

Table 3: Complete #print axioms audit of all 20 theorems in FiniteFieldAffineStatsF4C54
(Lean 4.31.0, 0 sorry, 0 warnings, 0 Classical.choice, 0 Lean.ofReduceBool).
#
1–4
5
6
7
8
9
10
11
12–16
17
18
19
20

Audited Lean 4.31.0 Theorem

Exact Axiom Footprint

BExpr.norm_eval, bexpr_nonneg_of_norm, norm_evalR, bexpr_nonneg_of_normR
thm1a_f4_cbar_8_9_all_70_profiles_zero_exception (70/70 + witness 13727)
thm1b_f5_cbar_5_8_all_252_profiles_zero_exception (252/252, tight (1,1,1,1,5))
thm1_char2_cross_energy_newton_maclaurin_ring (any OrderedCommRing R)
thm1_matching_pairhit_universal_indicator_and_finite_n_pairs (∀ lists, d)
thm1c_f4_eta_249_stability_1line_matching_and_20step_cantelli (Fn
4 , d ≥ 2)
thm1d_f5_d3_eta_330_stability_1line_matching_and_20step_cantelli (Fn
5 , d ≥ 3)
thm2_max2plane_b_on_cap_and_dropC54_lift_verified (537/2380 > 71/340)
PZ quadratic, finite-n line-to-pair, parabola peak, (x+y)2 −4xy & midpoint concavity, drop_jp
thm3_q4_d2_two_ninths_verified (q = 4, d = 2: 9q22 , 4 pieces)
7
thm3_q4_d3_seven_twentyfourths_verified (q = 4, d ≥ 3: 24q
2 , 4 pieces)
17
thm3_q5_d3_seventeen_twentyfifths_verified (q = 5, d ≥ 3: 25q
2 , 3 pieces)
7
thm3_q4_overtakes_q3_and_universal_seven_fortieths_verified ( 40q
2 chain)

[propext, Quot.sound]
[propext]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
None (zero axioms)
None (zero axioms)
None (zero axioms)
[propext, Quot.sound]
None (zero axioms)
None (zero axioms)
None (zero axioms)
None (zero axioms)

dual certificate (0 Mathlib, 0 sorry, 0 warnings, 0 Classical.choice, 0 Lean.ofReduceBool),
audited via #print axioms in AuditAxioms.lean (Table 3). The finite-geometry and probabilistic reductions of Theorems 1–3 are proved in Sections 2–4; inside planarN1UbC54 and dropC54,
61
four proved special-case caps from [14] (18, 16, 16
31 , 126 ) are encoded as named guards with zero
hardcoded drop lookup tables. Two independent AST-audited zero-float stdlib Python scripts
(verify_zero_float.py and verify_independent.py, including an exhaustive direct scan of all
65,536 subsets of F24 and finer 40-step c = d grids) cross-verify every computation. All artifacts
are archived under the MIT license at https://github.com/lluiseriksson/affine-subspacef4-spectral-c54.
Remark 1 (Remaining Frontier). With q = 4 overtaking q = 3 for the first time ( 29 = 0.2222 >
219
7
1250 = 0.1752 > 40 = 0.1750), the ternary case q = 3 is now the sole bottleneck preventing
the zero-exception universal bound from crossing 5q12 across all prime powers q ≥ 3, d ≥ 2.
Meanwhile, q = 4, d = 2 now closes 29.6% of the exact c4 (2, 0) normalized gap ( 34 ), q = 4, d ≥ 3
596
closes 31.5% of the c4 (3, 0) gap ( 237
256 ), and q = 5, d ≥ 3 closes 71.3% of the c5 (3, 0) gap ( 625 )
4
809
∗
and 85.0% of the c5 (2, 0) gap ( 5 ). Lifting the ternary bound λ3 (d, 1) ≤ 1250 and sharpening 3dimensional/codimension-3 non-line cliffs in AG(4, 5) and AG(3, 4) are the natural next targets.

References
[1] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.

9


[2] R. E. A. C. Paley and A. Zygmund, A note on analytic functions in the unit circle, Proc.
Cambridge Philos. Soc. 28 (1932), 266–272.
[3] L. Eriksson, The Coprime Affine-Subspace 1-Hitting Barrier in Fnq , Sharp Ternary
Asymptotics λ∗3 (d, 1) ≤ 809/1250, and Exact Uniqueness in F2q , AIRR.SCIENCE
ARR-2026-681SBF3WQX9MTSW6 (2026).
[4] L. Eriksson, Exact Determination of the Affine-Subspace 1-Hitting Threshold
Q
λ∗q (d, 1) = di=1 (1 − q −i ) for Large Finite Fields and Universal Θ(q −2 ) Breaking of the
Bose–Burton Ceiling, AIRR.SCIENCE ARR-2026-12NAJK3WHW9HJVBS (2026).
[5] L. Eriksson, Sharp Quantitative L1 Stability of the Affine-Subspace 1-Hitting Problem, 65×
Reduction of the Exact Threshold q0 , and Unconditional Θ(q −2 ) Breaking of the
Bose–Burton Ceiling Across All Prime Powers q ≥ 3, AIRR.SCIENCE
ARR-2026-77AHEGFZCG81ZB5M (2026).
[6] L. Eriksson, Elementary Affine-Line Closure Rigidity in Fnq , Exact Determination
λ∗q (d, 1) = cq (d, 0) Down to q ≥ 157, O(1)-Constant Universal Θ(q −2 ) Breaking, and Conic
Freiman–Kneser Structure, AIRR.SCIENCE ARR-2026-6XG0C8JXNX9C18EY (2026).
[7] L. Eriksson, Ω(q) Conic Doubling in F3q , Symmetric Ternary Affine-Line Closure Rigidity,
Non-Square Hyperplane-Cliff Amplification, and Exact Determination λ∗q (d, 1) = cq (d, 0)
Across 20 New Prime Powers Down to q = 37, AIRR.SCIENCE
ARR-2026-27NJFP2FZX8MTAGP (2026).
[8] L. Eriksson, Sharp Factor-1 Affine-Line Spectral Gaps Across All Prime Powers q ≥ 3,
3
∗
16 -Closure Rigidity, Exact Determination λq (d, 1) = cq (d, 0) Across 15 New Prime Powers
Down to q = 17, and Sharpened Universal O(1)-Constant Θ(q −2 ) Breaking,
AIRR.SCIENCE ARR-2026-1NTM6KM2NK81S8VE (2026).
√
[9] L. Eriksson, Anchor Hamming-Metric Closure Rigidity up to 3 3 − 5, Planar–Nonplanar
Jamison–Brouwer–Schrijver and Max-2-Plane Non-Line Cliffs, and Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 13, AIRR.SCIENCE
ARR-2026-60ET47YATR841AN6 (2026).
[10] L. Eriksson, Translation Midpoint Spectral Gaps, Companion-Subgroup 29 -Closure Rigidity
Across All Odd Prime Powers, and Exact Determination λ∗q (d, 1) = cq (d, 0) for All Prime
Powers q ≥ 9, AIRR.SCIENCE ARR-2026-6D008BRN068VKAK4 (2026).
[11] L. Eriksson, Cyclic Dilation-Chain 92 -Closure Rigidity Across All Prime Powers q ≥ 3,
Integer d-Flat Moment and Projected Jamison–Brouwer–Schrijver Cliffs, and Exact
Determination λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 8, AIRR.SCIENCE
ARR-2026-24QCX4CTBC8YFR2Z (2026).
[12] L. Eriksson, Sub-Unit Translation Spectral Gaps via 2D Column-Profile Cauchy–Schwarz,
Additive-Energy and 3-Bucket Coset Stability Beyond 14 , and Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 7, AIRR.SCIENCE
ARR-2026-15RDBS4NMR8XE9M1 (2026).
[13] L. Eriksson, Exact Sharp Translation Spectral Constant C5 = 5/8 on Fn5 , Zero-Square-Root
η0 = 3/10 Stability, Full 2/9-Ceiling Fn4 Stability, Fano & Greedy-Matching JBS Cliffs,
Breaking 1/(2q 2 ) for All q ≥ 5, and Universal 1/(7q 2 ) Across All q ≥ 3, d ≥ 2,
AIRR.SCIENCE ARR-2026-0WQC52FR208JB90S (2026).
[14] L. Eriksson, Exact Determination of λ∗5 (2, 1) = 96/125 via K-Coset Transverse Pair-Hit &
Cantelli–H(v) Stability at η0 = 328/1000, Hesse Non-Embeddability, Projective
10


Tangent-Collision Slices, 2-Parallel-Plane (t, z)-Duals, Breaking 2/(3q 2 ) for All q ≥ 5, and
Universal 1/(6q 2 ) Across All q ≥ 3, d ≥ 2, AIRR.SCIENCE ARR-2026-3B4WPVV1XE93A81S
(2026).

11
