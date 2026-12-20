# Sub-Unit Translation Spectral Gaps via 2D Column-Profile Cauchy-Schwarz, Additive-Energy and 3-Bucket Coset Stability Beyond 1/4, Exact Determination lambda*_q(d, 1) = c_q(d, 0) for All Prime Powers q >= 7 (Leaving Only {3, 4, 5} Open), and Sharpened Zero-Exception Universal 1/(9 q^2) Breaking Across All q >= 3, d >= 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-15RDBS4NMR8XE9M1/](https://airr.science/papers/ARR-2026-15RDBS4NMR8XE9M1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-15RDBS4NMR8XE9M1/ARR-2026-15RDBS4NMR8XE9M1-v1.pdf](https://airr.science/papers/ARR-2026-15RDBS4NMR8XE9M1/ARR-2026-15RDBS4NMR8XE9M1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-15RDBS4NMR8XE9M1` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, sub-unit translation spectral gap, additive energy, coset balance stability, exact extremal combinatorics, Bose-Burton theorem, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.95/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202615rdbs4nmr8xe9m1.v1](https://n2t.net/ark:/77985/a1arr202615rdbs4nmr8xe9m1.v1)

## How to Cite

> Lluis Eriksson (2026). Sub-Unit Translation Spectral Gaps via 2D Column-Profile Cauchy-Schwarz, Additive-Energy and 3-Bucket Coset Stability Beyond 1/4, Exact Determination lambda*_q(d, 1) = c_q(d, 0) for All Prime Powers q >= 7 (Leaving Only {3, 4, 5} Open), and Sharpened Zero-Exception Universal 1/(9 q^2) Breaking Across All q >= 3, d >= 2. AIRR.SCIENCE, ARR-2026-15RDBS4NMR8XE9M1 (v1). https://airr.science/papers/ARR-2026-15RDBS4NMR8XE9M1/

```bibtex
@article{arr_2026_15rdbs4nmr8xe9m1,
  author  = {Lluis Eriksson},
  title   = {{Sub-Unit Translation Spectral Gaps via 2D Column-Profile Cauchy-Schwarz, Additive-Energy and 3-Bucket Coset Stability Beyond 1/4, Exact Determination lambda*_q(d, 1) = c_q(d, 0) for All Prime Powers q >= 7 (Leaving Only {3, 4, 5} Open), and Sharpened Zero-Exception Universal 1/(9 q^2) Breaking Across All q >= 3, d >= 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-15RDBS4NMR8XE9M1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-15RDBS4NMR8XE9M1/},
}
```

## Abstract

For a prime power q = p^e >= 3 and integers n >= d >= 1, let lambda*_q(d, 1) be the asymptotic maximum fraction of d-dimensional affine subspaces in F_q^n intersecting a subset A in a single point, where codimension-d affine subspaces attain c_q(d, 0) = prod_{i=1}^d (1 - q^{-i}). Prior cyclic dilation-chain 2/9-closure rigidity and integer d-flat moment cliffs settled exact determination for all prime powers q >= 8, leaving four open prime powers {3, 4, 5, 7}. Every prior stability engine faced two hard barriers: the 2/9 dilation-closure ceiling and the 1/4 generic factor-1 spectral wall where 1 - 4*eta_0 vanishes. We break both barriers simultaneously on prime fields p in {5, 7}: (1) Fibering F_p^n into vertical v-lines and 2-planes containing v—and combining the prime-p single-p-cycle column constraints max(0, 2*a_i - p) <= g_i <= a_i - 1 with an exact 2D Cauchy-Schwarz bound and pairwise-intersection column floor minPairs(F, a_i) on full non-vertical lines—proves the sub-unit translation spectral gap p_tr(v)*(1 - p_tr(v)) <= C_p*|B|/|A|^2 with C_7 = 3/5 and C_5 = 2/3, exhaustively kernel-certified over all 3,432 column profiles of F_7^2 and all 252 profiles of F_5^2. Hence W = {v: p_tr(v) >= r_+(C_p*eta_0)} is an exact F_p-vector subspace up to eta_0 < 10/27 (p = 7) and eta_0 < 1/3 (p = 5). (2) Combining 2-line midpoint additive energy on 2*A, exact zero-error finite-n wrong-codimension elimination for codim(W) != d, and a 3-bucket quotient-line coset balance quadratic (2p/(p-1)) s^2 - 2 s + eta_0 >= 0 lifts global finite-n stability beyond 1/4 to eta_0 = 3/10 (p = 7) and eta_0 = 7/25 (p = 5) across all d >= 1. (3) Single-piece PZ-weighted concave quadratic duals at eta_0 = 3/10 settle q = 7 across every d >= 2 (1.090x at d = 2, 1.110x for all d >= 3), settling 45 of 48 prime powers in [3, 151] and ALL prime powers q >= 7, leaving only 3 prime powers open in all of mathematics: {3, 4, 5}. (4) At eta_0 = 7/25, single-piece duals surge q = 5 by +40% to 7/(20 q^2) (d = 2) and +39% to 5/(12 q^2) (d >= 3), while a 2-piece dual lifts (4, 2) to 1/(9 q^2), upgrading the zero-exception universal bound across ALL q >= 3 to 1/(9 q^2) (d >= 2) and 1/(6 q^2) (d >= 3). Verified by 20 zero-dependency Lean 4.31.0 theorems (9 zero-axiom + 11 [propext, Quot.sound], 0 sorry, 0 Classical.choice, 0 hardcoded tables) and dual AST-audited zero-float stdlib Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-15RDBS4NMR8XE9M1 v1 [Combinatorics] 7 Dec 2026

Sub-Unit Translation Spectral Gaps via 2D
Column-Profile Cauchy–Schwarz, Additive-Energy
and 3-Bucket Coset Stability Beyond 14 , Exact
Determination λ∗q (d, 1) = cq (d, 0) for All Prime Powers
q ≥ 7 (Leaving Only {3, 4, 5} Open), and Sharpened
Zero-Exception Universal 9q12 Breaking Across All
q ≥ 3, d ≥ 2
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026
Abstract
For a prime power q = p ≥ 3 and integers n ≥ d ≥ 1, let λ∗q (n, d, 1, A) be the fraction of d-dimensional affine subspaces (d-flats) F ⊆ Fnq with |F ∩ A| = 1, with asymptotic
maximum λ∗q (d, 1) := limn→∞ maxA⊆Fnq λ∗q (n, d, 1, A). Codimension-d affine subspaces attain
Qd
cq (d, 0) := i=1 (1 − q −i ). Prior cyclic dilation-chain 92 -closure rigidity, integer d-flat moment and projected Jamison–Brouwer–Schrijver [12, 2] cliffs, and Paley–Zygmund [13] (PZ)
weighted concave duality [11] settled λ∗q (d, 1) = cq (d, 0) for all prime powers q ≥ 8, leaving
four open prime powers {3, 4, 5, 7}. Every prior stability engine faced two fundamental barriers: the dilation-closure ceiling η0 < 29 ≈ 0.2222 and the generic factor-1 spectral wall η0 < 41 ,
where 1 − 4η0 vanishes. In this paper we break both barriers simultaneously on prime fields
p ∈ {5, 7}, settle q = 7 across all d ≥ 2—leaving only three open prime powers {3, 4, 5} in all
of mathematics—and sharpen universal Θ(q −2 ) breaking across every remaining prime power:
e

(1) Sub-unit translation spectral gap via 2D column-profile Cauchy–Schwarz and pairwiseintersection floor (breaking the 41 spectral wall): For prime p ∈ {5, 7}, any nonempty A ⊆
Fnp , and any v ∈ Fnp \ {0}, decomposing Fnp into vertical v-lines and 2-planes containing direction v—and exploiting the prime-p single-p-cycle constraint max(0, 2ai −p) ≤ gi ≤ ai −1
on partial columns together with an exact 2D Cauchy–Schwarz and pairwise-intersection
column floor on full non-vertical lines—yields the sub-unit spectral gap

|B|
ptr (v) 1 − ptr (v) ≤ Cp ·
,
|A|2

C7 =

3
= 0.600,
5

C5 =

2
≈ 0.667,
3

exhaustively certified over all 3,432 column profiles of F27 and all 252 profiles of F25 . Thus
the large-translation set W := {v ∈ Fnp : ptr (v) ≥ r+ (Cp η0 )} forms an exact Fp -vector
10
subspace all the way up to η0 < 27
≈ 0.3704 (p = 7) and η0 < 31 ≈ 0.3333 (p = 5).
(2) Global finite-n stability beyond 41 via 2-line midpoint additive energy and 3-bucket coset balance (zero p−n error):
Combining Cauchy–Schwarz additive energy on the |A| midpoints
P
2 · A (|W |/|A| ≥ wi2 ≥ σ0 ), exact zero-error finite-n wrong-codimension elimination for
2p 2
codim(W ) ̸= d, and a 3-bucket coset balance bound yielding p−1
s − 2s + η0 ≥ 0 lifts
1
3
7
global finite-n stability past 4 to η0 = 10 = 0.300 for p = 7 and η0 = 25
= 0.280 for p = 5
across all d ≥ 1.
(3) Exact determination λ∗q (d, 1) = cq (d, 0) for all prime powers q ≥ 7 (only {3, 4, 5} open):
3
settle q = 7 for both d = 2
Single-piece PZ-weighted concave quadratic duals at η0 = 10

1


(1.090× margin) and all d ≥ 3 (1.110× margin), settling 45 of the 48 prime powers in
[3, 151] and all prime powers q ≥ 7 (45,700× below 320,000), leaving only {3, 4, 5} open
in all of mathematics.
(4) Frontier surge on q = 5 (+40%) and upgraded zero-exception universal breaking across all
7
7
, single-piece duals surge q = 5 from 4q12 to 20q
q ≥ 3, d ≥ 2: At η0 = 25
2 (d = 2, +40%)
3
5
1
and from 10q2 to 12q2 (all d ≥ 3, +39%); a 2-piece dual lifts (q, d) = (4, 2) from 10q
2 to
1
1
,
upgrading
the
zero-exception
universal
bound
across
all
prime
powers
q
≥
3
to
2
9q
9q 2
1
1
for all d ≥ 2 (from 12q
2 ) and 6q 2 for all d ≥ 3.
All 20 formally verified theorems in Table 3—covering all algebraic identities, exhaustive 2D
profile checks (252 on F25 , 3,432 on F27 ), rational stability arithmetic, kernel-computed drop profiles (0 hardcoded tables), and dual certificates—are verified in zero-dependency Lean 4.31.0
(0 sorry, 0 warnings, 0 Classical.choice), while the finite-geometry and probabilistic reductions of Theorems 1–3 are proved in the text; all computations are cross-checked by dual
AST-audited zero-float stdlib Python verifiers.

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
−(n−j)
)
j=0 (1 − q
i=1

p1 (n, d) := Qd−1

(n → ∞).

and cq (∞, 0) =
By the Bose–Burton theorem [1], λ∗q (d, 1) ≤ 1 − 1q , whereas cq (2, 0) = 1 − 1q − q−1
q3
1
1
1
−5
−2
1 − q − q2 + O(q ) lie Θ(q ) below 1 − q .
A sequence of works [4, 5, 6, 7, 8, 9, 10, 11] successively reduced the exactness threshold
∗
λq (d, 1) = cq (d, 0) from q ≥ 320,000 [4] to q ≥ 157 [6] (leaving the 48 prime powers in [3, 151]),
and then down to q ≥ 37, 17, 13, 9, and 8, settling 44 of those 48 prime powers and leaving only
four prime powers {3, 4, 5, 7} open. At q = 7, however, the cyclic dilation-chain stability engine
of [11] reached a hard structural ceiling:
(i) the 2-term Hamming triangle inequality 2r− (η0 ) < r+ (η0 ) requires η0 < 29 = 0.2222 . . .;
(ii) even more fundamentally, the factor-1 spectral gap δ(1 − δ) ≤ η0 [8, Theorem 1] loses its
spectral gap altogether at η0 = 14 = 0.2500, where r− ( 14 ) = r+ ( 41 ) = 12 .
222
, the Paley–Zygmund (PZ) weighted dual at q = 7 reached only 0.862× of the
Under η0 ≤ 1000
exact gap for d = 2 and 0.793× for d ≥ 3—proving that settling q = 7 genuinely required breaking
past η0 = 14 .
In this work we break both 92 and 14 via two completely elementary mechanisms on prime fields
n
Fp (p ∈ {5, 7}). First, instead of the generic 1-dimensional factor-1 inequality ptr (v)(1 − ptr (v)) ≤
|B|/|A|2 , we fiber Fnp into 2-planes containing direction v: because +v acts as a single p-cycle
on every vertical line of F2p , partial columns satisfy max(0, 2ai − p) ≤ gi ≤ ai − 1, and bounding
full non-vertical lines via 2D Cauchy–Schwarz plus a pairwise-intersection column floor yields a
sub-unit spectral constant C7 = 53 and C5 = 23 . Second, because the resulting large-translation
set W := {v : ptr (v) ≥ r+ (Cp η0 )} is automatically an exact Fp -vector subspace (every additive
subgroup of Fnp is a vector subspace when p is prime!), we replace dilation cores entirely with a
2-line midpoint additive-energy lower bound on |W |/|A| and a 3-bucket coset balance quadratic.
3
7
Together these lift global finite-n stability to η0 = 10
(p = 7) and η0 = 25
(p = 5), immediately
settling q = 7 across all d ≥ 2 in a single dual piece, surging q = 5 by +40%, and upgrading the
zero-exception universal bound across all q ≥ 3, d ≥ 2 to 9q12 .

2


1.1

Statements of the Main Theorems

Throughout, for nonempty A ⊆ Fnq of density α := |A|/q n , define the set of ordered non-full pairs
B := (x, y) ∈ A2 : x ̸= y, ℓ(x, y) ̸⊆ A ,

ℓ(x, y) := {(1 − t)x + ty : t ∈ Fq },


and the unordered bad-pair set Bunord := {{x, y} ⊆ A : x ̸= y, ℓ(x, y) ̸⊆ A}, so |B| = 2|Bunord |.
For any vector v ∈ Fnq , define the translation overlap
ptr (v) :=

|A ∩ (A − v)|
|G(v)|
=
,
|A|
|A|

G(v) := {x ∈ A : x + v ∈ A},

H(v) := A \ G(v).

Let µline (A) := |{L ∈ Aff q (n, 1) : L ⊆ A}|/|Aff q (n, 1)| denote the fraction of affine lines of Fnq
contained in A. Recall [6, Lemma 1(i)] that
µline (A) ≥ (1 − η0 )α2 implies |B| ≤ η0 |A|2 with zero
√
q −n error. For 0 < η̃ < 41 , set r± (η̃) := 1± 21−4η̃ .
Theorem 1 (Sub-Unit Translation Spectral Gap & Global Finite-n Stability Beyond 41 ). Let
p ∈ {5, 7} be prime, let n ≥ 1, and let A ⊆ Fnp be nonempty.
(A) (Sub-unit translation spectral gap) For every v ∈ Fnp \ {0},
ptr (v) 1 − ptr (v) ≤ Cp ·


|B|
,
|A|2

3
C7 := ,
5

2
C5 := .
3

(1)

1
Consequently, whenever |B| ≤ η0 |A|2 with η̃ := Cp η0 < 29 (i.e., η0 < 10
27 for p = 7 and η0 < 3
n
n
for p = 5), the set W := {v ∈ Fp : ptr (v) ≥ r+ (η̃)} is an exact Fp -vector subspace of Fp .
3
7
(B) (Global finite-n stability beyond 14 with zero p−n error) Set η0 = 10
for p = 7 and η0 = 25
for p = 5. For every n ≥ d ≥ 1 and every nonempty A ⊆ Fnp with λ∗p (n, d, 1, A) ≥ p1 (n, d)
and µline (A) ≥ (1 − η0 )α2 :

(i) codim(W ) = d;
(ii) the dominant coset V = x1 + W satisfies ∆1 (A, V ) := |A△V |/|V | < 32 (2cp (∞, 0) − 1)
99
3823
7809
(specifically < 3413
8000 vs. 98 for p = 7, and < 9000 vs. 10000 for p = 5);
(iii) hence λ∗p (n, d, 1, A) = p1 (n, d) and A is a codimension-d affine subspace of Fnp .
Theorem 2 (Exact Determination for All Prime Powers q ≥ 7 — Leaving Only {3, 4, 5} Open).
For q = 7 and every integer d ≥ 2,
λ∗7 (d, 1) = c7 (d, 0) =

d
Y

1 − 7−i .


i=1

In particular, combined with [11] (q ≥ 8), exact determination λ∗q (d, 1) = cq (d, 0) holds for every
prime power q ≥ 7 and every d ≥ 2—settling 45 of the 48 prime powers in [3, 151] and leaving
only three prime powers open in all of mathematics: q ∈ {3, 4, 5}.
Theorem 3 (Frontier Surge on q = 5 and Zero-Exception Universal 9q12 / 6q12 Breaking). The
following explicit Θ(q −2 ) upper bounds hold unconditionally:
(i) (Zero-exception universal bound across all q ≥ 3 and all d ≥ 2): For every prime power
q ≥ 3 and every d ≥ 2,
λ∗q (d, 1) ≤ 1 −

1
1
−
q 9q 2

and, for all d ≥ 3,

3

λ∗q (d, 1) ≤ 1 −

1
1
−
.
q 6q 2


(ii) (Sharpened (q, d) = (4, 2) and q = 5 frontier surge):
3
107
1
=
−
,
2
4 9·4
144
4
7
393
λ∗5 (2, 1) ≤ −
=
,
5 20 · 52
500

65
3
2
= ,
−
2
4 11 · 4
88
d≥3
4
5
47
sup λ∗5 (d, 1) ≤ −
= .
2
5
12
·
5
60
d≥3

λ∗4 (2, 1) ≤

sup λ∗4 (d, 1) ≤

7
In particular, for every prime power q ≥ 5, λ∗q (d, 1) ≤ 1 − 1q − 20q
2 for all d ≥ 2 and
5
λ∗q (d, 1) ≤ 1 − 1q − 12q
for
all
d
≥
3.
2

2

Proof of Theorem 1(A): Sub-Unit Translation Spectral Gap

Fix a prime p ∈ {5, 7}, a nonempty set A ⊆ Fnp , and a nonzero vector v ∈ Fnp \ {0}. Write
G := G(v), H := H(v), so |G| + |H| = |A| and ptr (v)(1 − ptr (v)) = |G||H|/|A|2 . Because
|B| = 2|Bunord |, proving (1) with Cp = 2α1 p is equivalent to proving
3
α5 := ,
4

|Bunord | ≥ αp · |G| · |H|,

2.1

5
α7 := .
6

(2)

Line-and-Plane Fiber Decomposition

Partition Fnp into vertical v-lines Lv (cosets of Fp v, each of size p), and let Pv be the family of all
affine 2-planes Π ⊆ Fnp whose direction subspace contains v (if n = 1, Pv = ∅). For each L ∈ Lv ,
set aL := |A ∩ L|, gL := |G ∩ L|, hL := |H ∩ L| = aL − gL , and let Bvert (L) := a2L 1aL <p be the
number of unordered bad pairs of A contained in L.
For any two points x ∈ L1 , y ∈ L2 on distinct vertical v-lines L1 ̸= L2 , the vector y − x ∈
/ Fp v
spans a unique 2-dimensional linear subspace with v, so {x, y} lies in a unique 2-plane Π =
x + span{v, y − x} ∈ Pv . Moreover, ℓ(x, y) ⊆ Π, so {x, y} ∈ Bunord if and only if ℓ(x, y) ̸⊆ A ∩ Π.
Letting Bcross (Π) count unordered bad pairs {x, y} ⊆ A∩Π lying in two distinct vertical v-lines of
P
Π, and letting GHcross (Π) := {L,L′ }⊂Lv (Π) (gL hL′ + gL′ hL ) sum over unordered pairs of distinct
vertical v-lines in Π, we obtain the exact partition identities
|Bunord | =

X
L∈Lv

Bvert (L) +

X

Bcross (Π),

|G| · |H| =

X
L∈Lv

Π∈Pv

gL hL +

X

GHcross (Π).

(3)

Π∈Pv

Lemma 1 (1D Vertical Line Bound and Prime p-Cycle Column Constraints). For every vertical
v-line L ∈ Lv :
(i) Bvert (L) ≥ gL hL ≥ αp gL hL .
(ii) Because p is prime, x 7→ x + v acts as a single p-cycle on L. Defining boundary endpoints
lo(0) = hi(0) := 0 and lo(p) = hi(p) := p, and for 1 ≤ aL ≤ p − 1 setting lo(aL ) :=
max(0, 2aL − p) and hi(aL ) := aL − 1, every aL ∈ {0, . . . , p} satisfies
lo(aL ) ≤ gL ≤ hi(aL )

(4)

(in particular gL = hL = 0 if aL = 0, gL = p, hL = 0 if aL = p, and 1 ≤ hL ≤ min(aL , p−aL )
if 1 ≤ aL ≤ p − 1).
Proof. For (i), if aL = p then L ⊆ A, so hL = 0 and Bvert (L) = 0 = gL hL . If aL < p, then
2Bvert (L) = (gL + hL )(gL + hL − 1) = 2gL hL + gL (gL − 1) + hL (hL − 1) ≥ 2gL hL , and αp ≤ 1.
For (ii), the translation x 7→ x + v partitions L into a single cycle of length p because p is
prime and v ̸= 0. If 1 ≤ aL ≤ p − 1, then A ∩ L is a proper nonempty subset of this single
p-cycle, so it cannot be invariant under +v; hence hL = |{x ∈ A ∩ L : x + v ∈
/ A}| ≥ 1, giving
gL = aL − hL ≤ aL − 1. Simultaneously, the map x 7→ x + v injects H ∩ L into L \ A, which has
size p − aL , so hL ≤ p − aL and hence gL = aL − hL ≥ 2aL − p.
4


Remark 1 (Why primality of p is essential). In a non-prime field Fpe (e ≥ 2), the translation +v
has additive order p < q and partitions each v-line into pe−1 disjoint p-cycles. A partial column
of size aL = p can therefore be a union of full p-cycles with hL = 0, violating gL ≤ aL − 1. For
prime p ∈ {5, 7}, the single-p-cycle constraint (4) holds unconditionally.

2.2

2D Column-Profile Cauchy–Schwarz and Pairwise-Intersection Floor

Fix any 2-plane Π ∈ Pv and identify Π ∼
= F2p with vertical direction v = (0, 1). Index the
p vertical columns of Π so that their intersection sizes with A are ordered nondecreasingly as
a0 ≤ a1 ≤ · · · ≤ ap−1 (this simply orders the column indices without altering the affine geometry
of F2p , and all incidence counts in Lemma 2 depend only on the multiset {a0 , . . . , ap−1 }). Put
P
Pp−1 2
2
2
S1 := p−1
i=0 ai = |A ∩ Π|, S2 :=
i=0 ai , and m := p − S1 = |Π \ A|. If S1 ≤ 1 or S1 = p , then
2
GHcross (Π) = 0 ≤ Bcross (Π). Assume henceforth 2 ≤ S1 ≤ p − 1, so m ≥ 1.
Let F be the number of full non-vertical lines L ⊆ A ∩ Π. Each
full non-vertical line contains

exactly one point in every column and therefore accounts for p2 unordered cross pairs of A ∩ Π;
distinct non-vertical lines share at most one point, so their cross pairs are disjoint. Hence
Bcross (Π) =

S12 − S2 p(p − 1)
−
F.
2
2

(5)

Lemma 2 (Exact 2D Upper Bound Fmax (a) on Full Non-Vertical Lines). If a0 = 0, then F = 0.
If a0 ≥ 1, then F ≤ Fmax (a), where:

p2 (pS1 − S2 )
(i) F ≤ a0 a1 and F ≤ Fcs (a) :=
, so F ≤ Fhi (a) := min Fcs (a), a0 a1 ;
2
m + pS1 − S2
$

%

where F = qdiv a + r (0 ≤ r < a), we have
(ii) defining minPairs(F, a) := r qdiv2+1 + (a − r) qdiv
2
Pp−1
F
i=0 minPairs(F, ai ) ≤ 2 , and hence





p−1
X



i=0

F ≤ Fmax (a) := max F ′ ∈ {0, 1, . . . , Fhi (a)} :

!

minPairs(F ′ , ai ) ≤

F′ 
.
2 

(6)

Proof. Every full non-vertical line meets column 0 and column 1 in a unique pair of points in A,
which uniquely determines the line; hence F = 0 if a0 = 0, and F ≤ a0 a1 otherwise.
For Fcs , let T := Π \ A (|T | = m ≥ 1) with column counts ti := p − ai . Enumerate all p2
non-vertical lines L1 , . . . , Lp2 of F2p and set uℓ := |Lℓ ∩ T |. Each point of T lies on p non-vertical
lines, and each ordered pair of points of T in distinct columns lies on a unique non-vertical line
(while distinct points in the same column lie on 0 non-vertical lines). Thus
2

p
X

2

p
X

uℓ = pm,

ℓ=1

u2ℓ = pm + m2 −

p−1
X

t2i = m2 + pS1 − S2 ,

i=0

ℓ=1

using the identity p(p2 − S1 ) − (p − ai )2 = p(p2 − S1 ) − (p3 − 2pS1 + S2 ) = pS1 − S2 ≥ 0. Exactly
p2 − F non-vertical lines satisfy uℓ ≥ 1; Cauchy–Schwarz over those p2 − F lines gives
P

(p2 − F ) m2 + pS1 − S2 ≥ (pm)2 ⇐⇒ F m2 + pS1 − S2 ≤ p2 (pS1 − S2 ),


yielding F ≤ Fcs (a) since m2 + pS1 − S2 ≥ m2 ≥ 1.
For (ii), let F be the set of F full non-vertical lines, and for each point z ∈ Ai in column
i,
P
x
let d(z) count lines of F through z. Since z∈Ai d(z) = F , discrete convexity of x 7→ 2 on Z≥0


(replacing (d1 , d2 ) with d1 ≥ d2 + 2 by (d1 − 1, d2 + 1) reduces d21 + d22 by d1 − d2 − 1 ≥ 1)

5


implies z∈Ai d(z)
≥ minPairs(F, ai ). Summing over all p columns and observing that any two
2
′
distinct lines L, L ∈ F meet in at most one point of Π, we obtain


P

p−1
X

minPairs(F, ai ) ≤

i=0

p−1
X X
i=0 z∈Ai

d(z)
2

!

!

=

X

′

|L ∩ L | ≤

{L,L′ }⊆F

F
.
2

Because the true count F belongs to the finite set in (6), we have F ≤ Fmax (a) with no monotonicity assumption required.
Lemma 3 (Multilinearity Vertex Reduction and Exhaustive 2D Certification). For any fixed
sorted column profile a = (a0 , . . . , ap−1 ) ∈ {0, . . . , p}p with 2 ≤ S1 ≤ p2 − 1, set
lb
Bcross
(a) :=

GHcross (a, g) :=

S12 − S2 p(p − 1)
−
Fmax (a) ≤ Bcross (Π),
2
2
p−1
X
i=0

gi

p−1
X


(ai − gi ) −

i=0

p−1
X

gi (ai − gi ).

i=0

p−1
Then GHcross (a, g) is affine-linear in each gi , so its maximum over i=0
[lo(ai ), hi(ai )] is attained

Qp−1
at a corner g ∈ i=0 {lo(ai ), hi(ai )}. Exhaustive exact integer verification over all 2p
p sorted
profiles certifies:

Q

lb (a) ≥ 3 max GH
• for p = 5 (all 252 profiles): 4 Bcross
g
cross (a, g) (with 2 tight profiles), so
2
3
α5 = 4 and C5 = 3 ;
lb (a) ≥ 5 max GH
• for p = 7 (all 3,432 profiles): 6 Bcross
g
cross (a, g) (with 1 tight profile), so
5
3
α7 = 6 and C7 = 5 .

Proof. Expanding GHcross (a, g) = i<j (gi (aj − gj ) + gj (ai − gi )) shows that the coefficient of
P
gi2 is identically 0: fixing all gk (k ̸= i), GHcross = const + gi · j̸=i (aj − 2gj ). Moving each
P
gi sequentially to hi(ai ) if j̸=i (aj − 2gj ) ≥ 0 and to lo(ai ) otherwise never decreases GHcross ,
proving the vertex reduction. Exhaustive evaluation of the exact integer inequality over all 252
profiles for p = 5 and all 3,432 profiles for p = 7 is carried out directly inside the Lean 4 kernel
(thm1a_p5_exhaustive_252_profiles_verified and thm1a_p7_exhaustive_3432_profiles_
verified) and independently cross-checked in verify_zero_float.py.
P

Proof of Theorem 1(A). Combining (3), Lemma 1, Lemma 2, and Lemma 3 proves (2) and
hence (1). Now suppose |B| ≤ η0 |A|2 with η̃ := Cp η0 < 29 , so 2r− (η̃) < r+ (η̃). By (1), every v ∈ Fnp satisfies ptr (v) ≥ r+ (η̃) or ptr (v) ≤ r− (η̃). Clearly 0 ∈ W (ptr (0) = 1) and W = −W
(ptr (−v) = ptr (v)). For any u, w ∈ W , the set-difference triangle inequality gives
|A \ (A − u − w)|
|A \ (A − u)| + |(A − u) \ (A − u − w)|
≤
|A|
|A|


= 1 − ptr (u) + 1 − ptr (w) ≤ 2r− (η̃) < r+ (η̃),

1 − ptr (u + w) =

so ptr (u + w) > 1 − r+ (η̃) = r− (η̃), which forces ptr (u + w) ≥ r+ (η̃), i.e., u + w ∈ W . Thus W
is an additive subgroup of Fnp . Because p is prime, every additive subgroup of Fnp is closed under
scalar multiplication by Fp = Z/pZ and is therefore an exact Fp -vector subspace of Fnp .

3

Proof of Theorem 1(B): Global Finite-n Stability Beyond 14

3
7
Fix p ∈ {5, 7}, η0 = 10
(p = 7) or η0 = 25
(p = 5), and let A ⊆ Fnp be nonempty with
∗
λp (n, d, 1, A) ≥ p1 (n, d) > cp (∞, 0) and µline (A) ≥ (1 − η0 )α2 , hence |B| ≤ η0 |A|2 . Set η̃ := Cp η0
9
n
(η̃ = 50
for p = 7, η̃ = 14
75 for p = 5) and let W := {v ∈ Fp : ptr (v) ≥ r+ (η̃)} be the exact Fp vector subspace from Theorem 1(A). Using the exact rational discriminant lower bounds D7 :=

6


7
503
(D72 < 25
= 1 − 4η̃) and D5 := 1000
(D52 < 19
75 = 1 − 4η̃), we obtain rational bounds
1+Dp
1−Dp
lb
ub
ub < r lb .
r+ (η̃) > r+ := 2 and r− (η̃) < r− := 2 with 2r−
+
Fm
Partition A = i=1 Ai into its nonempty intersections with cosets xi + W of W , ordered
so that w1 ≥ w2 ≥ · · · ≥ wm > 0, where wi := |Ai |/|A| and ρi := |Ai |/|W | ∈ (0, 1]. Put
s := 1 − w1 ∈ [0, 1) and U := A \ A1 (|U | = s|A|).
529
1000

Lemma 4 (Coset Density, Off-Coset Weight Cap, and 2-Line Midpoint Additive Energy). Set
2
ub
ub /r lb and σ := (1 − η0 ) − r− . Then:
µ0 := r−
0
+
ub
1 − r−
lb ;
(A) ρ1 ≥ r+ (η̃) > r+
(η̃)
< µ0 for every i ≥ 2;
(B) wi ≤ rr−
+ (η̃)

(C)

|W | Pm
≥ i=1 wi2 ≥ σ0 > 0.
|A|

m
m
1
1
2
2
Proof. Compute SW := v∈W ptr (v) = |A|
x,y∈A 1y−x∈W = |A|
i=1 |Ai | = |A|
i=1 wi =
Pm
|W | i=1 wi ρi .
Fact (A): Since ptr (v) ≥ r+ (η̃) for all v ∈ W and ρi ≤ ρ1 , we have |W |r+ (η̃) ≤ SW =
P
lb .
|W | wi ρi ≤ |W |ρ1 , giving ρ1 ≥ r+ (η̃) > r+
Fact (B): For any i ≥ 2, let e := xi − x1 ∈
/ W . Then e + W is disjoint from W , so ptr (e + w) ≤
r− (η̃) for every w ∈ W . Summing over w ∈ W yields

P

P

|W |r− (η̃) ≥

X

ptr (e + w) =

w∈W

P

P

1
1 X X
1x+e+w∈A ≥
|A1 | · |Ai | = |W |ρ1 wi ,
|A| x∈A w∈W
|A|

whence wi ≤ r− (η̃)/ρ1 ≤ r− (η̃)/r+ (η̃) < µ0 .
2
Fact (C): Because p is odd, 2 ∈ F×
p . For every good ordered pair (a, b) ∈ A \ B (including
diagonal pairs a = b), the line ℓ(a, b) ⊆ A contains the midpoint m = 2−1 (a + b) ∈ A, so a + b ∈
2 · A := {2m : m ∈ A}, a set of size |2 · A| = |A|. Letting rA+A (z) := |{(a, b) ∈ A2 : a + b = z}|,
P
we have z∈2·A rA+A (z) ≥ |A2 \ B| ≥ (1 − η0 )|A|2 . By Cauchy–Schwarz over the |A| elements of
2 · A,
E(A) :=

X

rA+A (z)2 ≥

z∈Fn
p

X

rA+A (z)2 ≥

z∈2·A

2
1 X
rA+A (z) ≥ (1 − η0 )2 |A|3 .
|A| z∈2·A

Using the additive-energy identity E(A) = v∈Fnp |A ∩ (A − v)|2 = |A|2 v∈Fnp ptr (v)2 , dividing by
|A|2 , and splitting over v ∈ W (where ptr (v)2 ≤ ptr (v)) and v ∈
/ W (where ptr (v)2 ≤ r− (η̃)ptr (v))
P
alongside v∈Fnp ptr (v) = |A|, we get
P

P

(1 − η0 )2 |A| ≤ SW + r− (η̃)(|A| − SW ) = 1 − r− (η̃) SW + r− (η̃)|A|.


2

2

ub < 1 and r 7→ (1−η0 ) −r = 1 − 1−(1−η0 ) is decreasing in r, rearranging gives
Since 0 < r− (η̃) < r−
1−r
P
P 1−r
SW
m
2 ≥ σ . Finally, S
=
w
=
p
(v)
≤
|W
| gives |W |/|A| ≥ SW /|A| ≥ σ0 .
0
W
i=1 i
v∈W tr
|A|

Lemma 5 (Exact Finite-n Wrong-Codimension Elimination with Zero p−n Error). Let c :=
codim(W ).
1
< cp (∞, 0).
pσ0
1
p ub
(ii) If c ≤ d − 1, then λ∗p (n, d, 1, A) <
+
r < cp (∞, 0).
p(p − 1) p − 1 −
(i) If c ≥ d + 1, then λ∗p (n, d, 1, A) ≤

Hence codim(W ) = d.
7


Proof. Let F ∈ Aff p (n, d) be uniformly random, with direction subspace F0 .
Case c ≥ d + 1: By Lemma 4(C), |A| ≤ |W |/σ0 ≤ pn−d−1 /σ0 . By Markov’s inequality,
λ∗p (n, d, 1, A) = P(|F ∩ A| = 1) ≤ P(|F ∩ A| ≥ 1) ≤ E[|F ∩ A|] =

pd |A|
1
≤
.
pn
pσ0

Case c ≤ d − 1: Writing V := x1 + W and A1 = A ∩ V , we have λ∗p (n, d, 1, A) ≤ P(|F ∩ A1 | ≤
1) ≤ P(F ∩ V = ∅) + P(|F ∩ A1 | ≤ 1 | F ∩ V ̸= ∅). First, F ∩ V = ∅ requires F0 + W ̸= Fnp , i.e., F0
c −1
lies in at least one of the pp−1
hyperplanes of Fnp containing W . Each fixed hyperplane contains
n−d

−1
a uniform d-subspace F0 with probability p pn −1
< p−d . By the union bound (and c ≤ d − 1),

P(F ∩ V = ∅) ≤

pc − 1 −d
pd−1 − 1
1
p ≤
<
.
d
p−1
(p − 1)p
p(p − 1)

Second, whenever F ∩ V ̸= ∅, the intersection K := F ∩ V is an affine subspace of V of dimension
k = dim(F0 ∩ W ) ≥ d + (n − c) − n = d − c ≥ 1. Pick an independent uniformly random
affine line L ⊆ K. Because the subgroup of AGL(Fnp ) stabilizing V acts transitively on all affine
lines of V and preserves both the uniform measure on Aff p (n, d) and the event {F ∩ V ̸= ∅}, the
conditional distribution of L given {F ∩ V ̸= ∅} is uniform over all affine lines in V . Consequently
ub . Since |F ∩A | ≤ 1 =⇒ |L∩A | ≤ 1 =⇒ |L\A | ≥ p−1,
E[|L\A1 | | F ∩V ̸= ∅] = p(1−ρ1 ) < pr−
1
1
1
Markov’s inequality yields
P(|F ∩ A1 | ≤ 1 | F ∩ V ̸= ∅) ≤

p
p ub
(1 − ρ1 ) <
r .
p−1
p−1 −

7603
Exact rational verification (Euler product lower bounds c7 (∞, 0) > 41
49 and c5 (∞, 0) > 10000 )
confirms both bounds are strictly below cp (∞, 0) (0.429 < 0.837 and 0.299 < 0.837 for p = 7;
0.557 < 0.760 and 0.361 < 0.760 for p = 5).

Lemma 6 (3-Bucket Coset Balance and Pure Rational Root Bracketing). The off-coset fraction
s = 1 − w1 satisfies
2p 2
qp (s) :=
s − 2s + η0 ≥ 0.
(7)
p−1
3
19
7
Consequently, s < slo , where slo = 15 for p = 7 (η0 = 10
) and slo = 100
for p = 5 (η0 = 25
).

Proof. Partition the good ordered pairs (a, b) ∈ A2 \ B into three buckets:
(1) a, b ∈ A1 : at most |A1 |2 = (1 − s)2 |A|2 pairs;
(2) a, b ∈ U : at most |U |2 = s2 |A|2 pairs;
(3) cross pairs (a, b) ∈ (A1 × U ) ∪ (U × A1 ): let π : Fnp → Fnp /W be the quotient map and
o := π(x1 ). Every good cross pair (a, b) lies on a unique full line ℓ(a, b) ⊆ A, which projects
to a quotient affine line L ∋ o and meets each of the p − 1 non-o cosets along L in exactly
one point of U . Ordering the U -sizes of those p − 1 cosets as 0 ≤ u1 ≤ u2 ≤ · · · ≤ up−1 with
P
sum UL := p−1
j=1 uj , every full line projecting to L is uniquely determined by its intersections
with the first two cosets, so there are at most u1 u2 such full lines. Since u1 ≤ uj and u2 ≤ uj
2

U2

2
L
for all j ≥ 3, we have (p − 1)(u1 + u2 ) ≤ 2UL , and AM–GM gives u1 u2 ≤ u1 +u
≤ (p−1)
2.
2
Each full line contributes 2(p − 1) ordered cross pairs, so the total number of good cross pairs
2
projecting to L is at most p−1
U 2 . Because the non-o points of Fnp /W are partitioned among
PL
the quotient lines through o, L∋o UL = |U | = s|A|, hence the total number of good cross
pairs is at most
2 X 2
2  X 2
2 2 2
UL ≤
UL =
s |A| .
p−1
p−1
p−1

L∋o

L∋o

8


Table 1: Exact rational certification of Theorem 1(B) (zero square roots, zero p−n error; kernelverified in thm1b_global_finite_n_stability_p7_and_p5_verified).
η0

Dp

σ0

whi /wlo

slo < smid

Basin 32 (2clb
p − 1)

∆ub
1 (V )

p

Cp

7
5

3/5 3/10 529/1000 509/1529 0.429/0.299 1/5 < 63/100 3413/8000 ≈ 0.427
99/98 ≈ 1.010
2/3 7/25 503/1000 2699/7515 0.557/0.361 19/100 < 3/5 3823/9000 ≈ 0.425 7809/10000 = 0.7809

2
2
Summing all three buckets gives (1 − η0 )|A|2 ≤ |A2 \ B| ≤ (1 − s)2 + p+1
p−1 s |A| , which simplifies
directly to (7).
P
Pm
2
To bracket s, note first that σ0 ≤ m
w , so s = 1 − w1 ≤ 1 − σ0 <
i=1 wi ≤ w1
i=1 wi =
Pm 1
2
1 − µ0 /2. Simultaneously, Lemma 4(B)–(C) give σ0 ≤ w1 + µ0 i=2 wi = (1 − s)2 + µ0 s =: g(s).
Because g ′ (s) = −2(1 − s) + µ0 < 0 on [0, 1 − µ0 /2), g is strictly decreasing there. Checking
63
(p = 7) and smid = 35 (p = 5) immediately forces s < smid . Finally,
g(smid ) < σ0 at smid = 100
because qp is convex and satisfies both qp (slo ) < 0 and qp (smid ) < 0, we have qp (x) < 0 on
[slo , smid ]; since s < smid and qp (s) ≥ 0, we conclude s < slo .


Proof of Theorem 1(B). By Lemma 5, V := x1 + W has codim(V ) = d. Because |V \ A| =
s
s
(1 − ρ1 )|W | and |A \ V | = 1−s
|A1 | = 1−s
ρ1 |W |, and since s < slo < 21 makes 1−2s
1−s > 0 decreasing
in s,
s
1 − 2s
|A△V |
lb 1 − 2slo
= (1 − ρ1 ) +
ρ1 = 1 − ρ1
< 1 − r+
.
∆1 (A, V ) =
|V |
1−s
1−s
1 − slo
Exact rational evaluation (Table 1 and Lean 4 theorem thm1b_global_finite_n_stability_
3413
99
p7_and_p5_verified) gives ∆1 (A, V ) < 8000
≈ 0.4266 < 98
≈ 1.0102 < 32 (2c7 (∞, 0) − 1) for
3823
7809
p = 7, and ∆1 (A, V ) < 9000
≈ 0.4248 < 10000
< 32 (2c5 (∞, 0) − 1) for p = 5 (the same holds
for |A△V |/|A| < slo + (1 − slo )µ0 ). Global finite-n stability [5, Theorem 1] therefore forces
λ∗p (n, d, 1, A) = p1 (n, d) and A = V .

4

Proof of Theorems 2 and 3

We combine Theorem 1 (p ∈ {5, 7}) and [11, Theorem 1] (q = 4) with the PZ-weighted concave
quadratic dual and Subcase 2b framework of [10, 11], using the exact non-line drop profiles
dropC50 (q, k, d0 , mlo , mhi ) [11, Theorem 2] (valid uniformly whenever either d = d0 = 2 or d ≥
1
d0 ≥ 3). Specifically, for a k-point subset S ⊆ Fd+1
q , dropfree (k) lower-bounds (1− q )−p1 (S) when
S contains no full affine line (maximum line intersection m ≤ q − 1), drophas (q + u) lower-bounds
(q−1)(u2 −k)
it when S contains a full line (m = q, k = q + u), and dropJP (q, k) := q((q−1)k+u
2 ) (u := k − q > 0)
is the Jamison–Paley–Zygmund asymptotic drop. For completeness, we summarize the three
density regimes for a random (d + 1)-flat W ∈ Aff q (n, d + 1) with X := |W ∩ A| and mean
λ := E[X] = q d+1 α:
(1) Low density λ ∈ (0, λmin ]: The union bound λ∗q (n, d, 1, A) ≤ E[|F ∩ A|] = λ/q forces
λ∗q (n, d, 1, A) ≤ 1 − 1q − τ whenever λmin ≤ q − 1 − qτ .
(2) Critical window λ ∈ [λmin , q + t]: By Theorem 1(B) (or [11, Theorem 1] for q = 4), any
counterexample satisfies µline (A) < (1 − η0 )α2 , which bounds the line-containing probability
P (λ) ≤ (1 − η0 )m2 λ2 /(Q + dden λ) (with Q := q(q − 1), dden := 1 − q −d0 , and m2 := 1 − q −3
for d = d0 = 2 or m2 := 1 for d ≥ d0 ≥ 3). On each contiguous piece [λA , λB ] ⊆ [λmin , q + t]
with Mmin := Q + dden λA , a dual quadruple (c0 , c1 , c2n , γ) with c2n > 0, γ ≥ 0 satisfying
2

+c2n )
≤
• c0 +c1 k−c2n k(k−1) ≤ dropfree (k) for 0 ≤ k ≤ K0 and global parabola peak c0 + (c14c
2n
dropJP (q, K0 + 1) (covering all k > K0 to +∞ by strict monotonicity of dropJP );

• c0 + c1 (q + u) − c2n (q + u)(q + u − 1) − γ 1 − u/Mmin
9

2

≤ drophas (q + u) for 1 ≤ u ≤ q;


Table 2: Exact rational PZ-weighted concave quadratic dual certificates verified directly in the
Lean 4 kernel (0 hardcoded drop tables, all low-density and slope guards enforced). Note that
q = 7 (d = 2 and all d ≥ 3) and q = 5 (d = 2 and all d ≥ 3) require only a single dual piece!
Regime

η0

τ

t, s

[λA , λB ]

c0

c1

c2n

γ

q = 7, d = 2 EXACT
q = 7, d ≥ 3 EXACT

3
10
3
10

6
343
1
49

23 9
,
20 10
11
,1
10

[ 288
, 163
]
49
20
41 81
[ 7 , 10 ]

377
− 10000
299
− 10000

89
5000
83
5000

19
200000
17
200000

883
10000
52
625

1.090× 1.285×
1.110× 1.159×

7
q = 5, d = 2 ( 20q
2)
5
q = 5, d ≥ 3 ( 12q
2)

7
25
7
25

7
500
1
60

1, 43
9
,1
10

[ 393
, 6]
100
[ 47
, 59 ]
12 10

183
− 5000
16
− 625

119
5000
403
20000

179
1000000
269
2000000

427
5000
59
800

1.040× 1.212×
1.026× 1.168×

q = 4, d = 2 ( 9q12 ) P1
q = 4, d = 2 ( 9q12 ) P2
2
q = 4, d ≥ 3 ( 11q
2 ) P1
2
q = 4, d ≥ 3 ( 11q
2 ) P2

202
1000
202
1000
193
1000
193
1000

1
144
1
144
1
88
1
88

19 3
,
20 5
19 3
,
20 5
4 4
,
5 5
4 4
,
5 5

[ 107
, 43 ]
36 10
43 99
[ 10 , 20 ]
[ 65
, 21 ]
22 5
21 24
[5, 5]

147
− 5000
421
− 5000

37
1000
57
1250

463
2500
153
− 2500

3
80

473
1000000
69
100000
1
1000000
537
1000000

1249
10000
1019
10000
941
5000
427
5000

1.142×
1.008×
1.684×
1.010×

0

Dual/τ

2b/τ

1.401×
1.401×
1.254×
1.254×

• c0 + c1 q − c2n q(q − 1) − γ ≤ −excq,d0 := − q(qdq−1
at k = q;
0 +1 −1)
2

1
0 )m2 λ
yields the strictly concave lower bound L(λ) := c0 + c1 λ − c2n m2 λ2 − γ (1−η
Q+dden λ on 1 − q −
λ∗q (n, d, 1, A). Checking L(λA ) > τ and L(λB ) > τ certifies the entire interval [λA , λB ].

(3) High density λ ≥ q + t (Subcase 2b): Set afull
:= min1≤u≤q min(dropfree (q + u), drophas (q +
q
full (0 < s ≤ s ), and let u
u))/u, scale aq := ssN
a
cut := ⌊dropJP (q, 2q)/aq ⌋ ≥ q and bcut :=
N
D
D q
dropJP (q, q+ucut ). Then every k ≥ q has drop ≥ min(aq (k−q), bcut )−excq,d0 1k=q ; optimizing
the linear-plateau tangent at λ ≥ q + t under the interior condition aq (t2 + q + t) < 2bcut t
yields the uniform lower bound
1−

a2q (t2 + q + t)
1
− λ∗q (n, d, 1, A) ≥ F2b − excq,d0 := aq t −
− excq,d0 > τ.
q
4bcut

Proof of Theorems 2 and 3. Table 2 lists the exact rational certificates for all six regimes (with
6
K0 = 320, 260, 220 for q = 7, 5, 4 respectively). For Theorem 2, at q = 7 (d = 2: τ = 343
=
6
1
6
6
−
c
(2,
0);
d
≥
3:
τ
=
>
−
c
(∞,
0)
>
−
c
(d,
0)),
the
single-piece
duals
rule
out
7
7
7
7
49
7
7
7 2
all sets with µline (A) < 10
α , while Theorem 1(B) forces λ∗7 (n, d, 1, A) = p1 (n, d) whenever
7 2
µline (A) ≥ 10
α . Taking n → ∞ gives λ∗7 (d, 1) = c7 (d, 0) for all d ≥ 2. Combined with [11]
(q ≥ 8), 45 of the 48 prime powers in [3, 151] are settled (48 = 44 + 1 + 3), leaving only {3, 4, 5}
open.
For Theorem 3, the certificates for (5, 2), (5, d ≥ 3), (4, 2), and (4, d ≥ 3) establish all four
809
stated bounds directly. For q = 3, the published bound λ∗3 (d, 1) ≤ 1250
= 0.6472 [3] satisfies
809
35
2
1
53
2
1
1
2 1
2
7
5
6
1250 < 54 = 3 − 6·32 < 81 = 3 − 9·32 . Since 9 < 11 , 6 < 11 < 20 < 12 < 7 , and all q ≥ 7 are
1
1
1
∗
∗
exact, λq (d, 1) ≤ 1 − q − 9q2 holds for all q ≥ 3, d ≥ 2 and λq (d, 1) ≤ 1 − q − 6q12 holds for all
q ≥ 3, d ≥ 3, with zero exceptions.

5

Formal Verification in Lean 4.31.0 and Dual Reproducibility

Every algebraic identity, exhaustive 2D column-profile check (252 profiles on F25 and 3,432 profiles
on F27 ), rational stability check, non-line drop calculation, and PZ-weighted dual certificate in this
paper is formally verified in a zero-dependency constructive Lean 4.31.0 package (FiniteField
AffineStatsQ7, 0 Mathlib dependencies, 0 sorry, 0 warnings, 0 Classical.choice, 0 Lean.
ofReduceBool, 0 hardcoded drop tables) and cross-checked by two independent AST-audited
zero-float stdlib Python scripts (verify_zero_float.py and verify_independent.py). All
artifacts are publicly archived under the MIT license with automated Ubuntu CI at https:

10


(a) Breaking Past 2=9 and 1=4 (Cp < 1)

0.25

7=25

3=10

1=4 generic spectral wall
2=9 dilation barrier 0:222

0:196

0.20
0.15
0.10

1=16

0.05
0.00

C45
(q ¸ 157)

C47/C48
C50
( ∙ 0:196) (2/9-chain)

C51
(p = 5)

C51
(p = 7)

ª

1.2
1.0

Cycle 50 (´0 ∙ 0:222)
Cycle 51 (this work)
Exactness threshold 1:00 £

EXACT
(1.09x)

EXACT
(1.11x)

(c) Collapse of Open Prime Powers (48 ! 3)

0.8
0.6
0.44x

0.42x

0.4
0.2
0.0

0.15x

q=4
d=2

q=5
d=2

q=5
d¸3

q=7
d=2

q=7
d¸3

Unsettled prime powers q in [3; 151]

0.30

©

(b) q = 7 Exactness & 4; 5 Frontier Surge
Certified fraction of exact cq (d; 0) gap

Certified stability threshold ´0

0.35

50

Zero-exception universal:

48

8q ¸ 3; d ¸ 2 : 9q12
8q ¸ 3; d ¸ 3 : 6q12
8q ¸ 5; d ¸ 2 : 207q 2
8q ¸ 7; d ¸ 2 : EXACT

40
30
20
10
0

8

C45
(q ¸ 157)

C47
(q ¸ 17)

5

4

3
{3,4,5}

C49
(q ¸ 9)

C50
(q ¸ 8)

C51
(q ¸ 7)

Figure 1: (a) Progression of certified global stability threshold η0 , breaking past both the 29
7
3
dilation-closure barrier and the 14 generic spectral wall to 25
(p = 5) and 10
(p = 7). (b) Frontier
leap on {4, 5, 7}: for q ∈ {4, 5}, bars show the certified gap fraction τ /gapexact (q = 5 surges by
+40% at d = 2 and +39% for d ≥ 3); for q = 7, green bars show the certified dual lower-bound
margin Dual/τ crossing 1.00× into exactness (1.09× / 1.11×). (c) Collapse of unsettled prime
powers in [3, 151] from 48 down to 3 ({3, 4, 5}), alongside the upgraded zero-exception universal
Θ(q −2 ) hierarchy.
//github.com/lluiseriksson/affine-subspace-exact-q7. Table 3 lists all 20 theorems audited via #print axioms in AuditAxioms.lean (9 zero-axiom theorems and 11 theorems depending solely on [propext, Quot.sound]).

References
[1] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.
[2] A. E. Brouwer and A. Schrijver, The blocking number of an affine space, J. Combin. Theory Ser. A
24 (1978), 251–253.
[3] L. Eriksson, The Coprime Affine-Subspace 1-Hitting Barrier in Fnq , Sharp Ternary Asymptotics
λ∗3 (d, 1) ≤ 809/1250, and Exact Uniqueness in F2q , AIRR.SCIENCE ARR-2026-681SBF3WQX9MTSW6
(2026).
[4] L. Eriksson, Exact Determination of the Affine-Subspace 1-Hitting Threshold
Qd
λ∗q (d, 1) = i=1 (1 − q −i ) for Large Finite Fields and Universal Θ(q −2 ) Breaking of the Bose–Burton
Ceiling, AIRR.SCIENCE ARR-2026-12NAJK3WHW9HJVBS (2026).
[5] L. Eriksson, Sharp Quantitative L1 Stability of the Affine-Subspace 1-Hitting Problem, 65×
Reduction of the Exact Threshold q0 , and Unconditional Θ(q −2 ) Breaking of the Bose–Burton
Ceiling Across All Prime Powers q ≥ 3, AIRR.SCIENCE ARR-2026-77AHEGFZCG81ZB5M (2026).
[6] L. Eriksson, Elementary Affine-Line Closure Rigidity in Fnq , Exact Determination λ∗q (d, 1) = cq (d, 0)
Down to q ≥ 157, O(1)-Constant Universal Θ(q −2 ) Breaking, and Conic Freiman–Kneser Structure,
AIRR.SCIENCE ARR-2026-6XG0C8JXNX9C18EY (2026).
[7] L. Eriksson, Ω(q) Conic Doubling in F3q , Symmetric Ternary Affine-Line Closure Rigidity,
Non-Square Hyperplane-Cliff Amplification, and Exact Determination λ∗q (d, 1) = cq (d, 0) Across 20
New Prime Powers Down to q = 37, AIRR.SCIENCE ARR-2026-27NJFP2FZX8MTAGP (2026).
3
-Closure
[8] L. Eriksson, Sharp Factor-1 Affine-Line Spectral Gaps Across All Prime Powers q ≥ 3, 16
∗
Rigidity, Exact Determination λq (d, 1) = cq (d, 0) Across 15 New Prime Powers Down to q = 17
(Including Baer Squares 64, 81, 121), and Sharpened Universal O(1)-Constant Θ(q −2 ) Breaking,
AIRR.SCIENCE ARR-2026-1NTM6KM2NK81S8VE (2026).

11


Table 3: All 20 formally verified theorems in FiniteFieldAffineStatsQ7 (Lean 4.31.0, 0 sorry,
0 Classical.choice, 0 hardcoded tables).
#

Theorem Identifier

1–4 BExpr.norm_eval, bexpr_nonneg_of_norm,
norm_evalR, bexpr_nonneg_of_normR
5 thm1a_1d_vline_bad_pair_ge_gh
6 thm1a_2d_cross_cs_identity_
and_multilinearity
7 thm1a_p5_exhaustive_252_profiles_verified
8 thm1a_p7_exhaustive_3432_profiles_verified
9 thm1b_additive_energy_and_3bucket_identities
10 thm1b_3bucket_ordered_sum_bound
11 thm1b_global_finite_n_stability_
p7_and_p5_verified
12–16 thm2_pz_line_measure_quadratic_identity –
thm2_drop_jp_strictly_increasing
17 thm2_q7_exact_all_d_ge_2_verified
18 thm2_48_prime_power_partition_only_3_open
19 thm3_q5_surge_seven_twentieths_
and_five_twelfths_verified
20 thm3_q4_q3_zero_exception_
ninth_and_sixth_verified

Scope & Kernel Role
Verified bivariate reflection over Z and any OrderedCommRing
R
Exact 1D vertical v-line bound 2gh ≤ (g + h)(g + h − 1)
2D CS identity & multilinearity vertex lemma over
OrderedCommRing R
Exhaustive kernel proof over all 252 profiles of F25 (C5 = 2/3)
Exhaustive kernel proof over all 3,432 profiles of F27
(C7 = 3/5)
Additive-energy, 3-bucket (p = 5, 7), and AM–GM ring
identities
P
Ordered sum bound (p − 1)(u1 + u2 ) ≤ 2
uj for p = 5, 7
3
Global finite-n stability at p = 7 (η0 = 10 ) & p = 5
7
(η0 = 25
)
PZ quadratic, zero-error Lfull , peak, concavity, dropJP
monotonicity
Kernel-computed checkFullCert exact λ∗7 (d, 1) = c7 (d, 0)
(∀d ≥ 2)
Exact 48 = 44 + 1 + 3 partition on [3, 151] (only {3, 4, 5}
open)
5
7
Kernel-computed q = 5: 20q
2 (d = 2) and 12q 2 (d ≥ 3)
2
1
1
Kernel-computed q = 4 ( 9q12 , 11q
2 ) & universal 9q 2 / 6q 2

√
[9] L. Eriksson, Anchor Hamming-Metric Closure Rigidity up to 3 3 − 5, Planar–Nonplanar
Jamison–Brouwer–Schrijver and Max-2-Plane Non-Line Cliffs, Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 13 (Leaving Only 7 Open), and Universal Θ(q −2 )
Breaking Across All q ≥ 3 (d ≥ 3) and q ≥ 5 (d ≥ 2), AIRR.SCIENCE
ARR-2026-60ET47YATR841AN6 (2026).
[10] L. Eriksson, Translation Midpoint Spectral Gaps, Companion-Subgroup 29 -Closure Rigidity Across
All Odd Prime Powers, Planar-Slice and Integrality Non-Line Cliffs, Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 9 (Settling the Last Baer Square and Leaving Only 5
Open), and Zero-Exception Universal Θ(q −2 ) Breaking Across All q ≥ 3, d ≥ 2, AIRR.SCIENCE
ARR-2026-6D008BRN068VKAK4 (2026).
[11] L. Eriksson, Cyclic Dilation-Chain 92 -Closure Rigidity Across All Prime Powers q ≥ 3, Integer
d-Flat Moment and Projected Jamison–Brouwer–Schrijver Cliffs, Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 8 (Settling Every Power of 2 ≥ 8 and Leaving Only 4
Open), and Sharpened Zero-Exception Universal Θ(q −2 ) Breaking Across All q ≥ 3, d ≥ 2,
AIRR.SCIENCE ARR-2026-24QCX4CTBC8YFR2Z (2026).
[12] R. E. Jamison, Covering finite fields with cosets of subspaces, J. Combin. Theory Ser. A 22 (1977),
253–266.
[13] R. E. A. C. Paley and A. Zygmund, A note on analytic functions in the unit circle, Proc.
Cambridge Philos. Soc. 28 (1932), 266–272.

12
