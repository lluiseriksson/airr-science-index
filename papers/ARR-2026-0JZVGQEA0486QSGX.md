# Proof of the Minimal-Denominator Conjecture and Jacobi Duality for Dual Koornwinder Moments

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0JZVGQEA0486QSGX/](https://airr.science/papers/ARR-2026-0JZVGQEA0486QSGX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0JZVGQEA0486QSGX/ARR-2026-0JZVGQEA0486QSGX-v1.pdf](https://airr.science/papers/ARR-2026-0JZVGQEA0486QSGX/ARR-2026-0JZVGQEA0486QSGX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0JZVGQEA0486QSGX` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, m4paper41
- **AIRR-RATING-1.4 Screening:** 7.78/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260jzvgqea0486qsgx.v1](https://n2t.net/ark:/77985/a1arr20260jzvgqea0486qsgx.v1)

## How to Cite

> Lluis Eriksson (2026). Proof of the Minimal-Denominator Conjecture and Jacobi Duality for Dual Koornwinder Moments. AIRR.SCIENCE, ARR-2026-0JZVGQEA0486QSGX (v1). https://airr.science/papers/ARR-2026-0JZVGQEA0486QSGX/

```bibtex
@article{arr_2026_0jzvgqea0486qsgx,
  author  = {Lluis Eriksson},
  title   = {{Proof of the Minimal-Denominator Conjecture and Jacobi Duality for Dual Koornwinder Moments}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0JZVGQEA0486QSGX (v1)},
  url     = {https://airr.science/papers/ARR-2026-0JZVGQEA0486QSGX/},
}
```

## Abstract

We prove the minimal-denominator conjecture for the dual Koornwinder moments N_ ^Z(;,,,;q) posed by Cho, Kim, Kim, Lee, Liu, and Song (https://arxiv.org/abs/2606.14241v1arXiv:2606.14241v1, June 2026, Conjecture~4.17), which arise from the rescaled Askey-Wilson orthogonal polynomials governing the two-species asymmetric simple exclusion process (ASEP). Recalling the complementary-minor duality (-1)^| | N_ = M_(n^k),\, ' (from Lemmas~2.13 and~2.14 of~ CKKLLS2026) and the classical beta-number partition bijection (Macdonald~I.(1.7)) rewriting each exponent as r_i+c_j-1, our main theorem establishes unconditionally for all n 1 and all _n that the minimal denominator of N_ ^Z in and is _(i,j) (- q^e(i,j)) with e(i,j)= _i- '_j+2n-2-i+j. The new upper bound uses an exact _4 _3 Askey-Wilson involution-residue identity at abc_0d=q^-(m+c-1), disjoint pairwise row-cancellation in the alternant determinant, a ramification-one valuation transfer from (a,b,c_0,d) to (,,,), and Gauss's lemma with descent along \1, \; minimality follows at (,q)=(1,1) via the duality and the lecture hall tableau formula as in Proposition~6.4 of~ CKKLLS2026. The same product clears all denominators of the full n-variable monic polynomial P_ ^Z(x_1,,x_n). At q=1 and arbitrary, we also identify P_m^Z explicitly as a rescaled classical Meixner polynomial in four positive linear forms, derive the exponential generating function of (-1)^m-k _m,k^Z in (t_1,t_2)[[z]], prove unconditional positivity of (-1)^m-k _m,k^Z in _ 0[,,,, ] and the exact one-row closed form for (-1)^m(-)^m N_(m)^Z (n=1, with minimal denominator (-)^m at q=1), and recover the Eulerian polynomials A_m+1() from the moment generating function. Exact zero-float checks (with non-strippable require() guards), an independent pytest suite (including recomputed negative controls and direct e=0 pole multiplicity mod~p), an

## Full Text

AIRR.SCIENCE · ARR-2026-0JZVGQEA0486QSGX v1 [Mathematics] 20 Dec 2026

Proof of the Minimal-Denominator Conjecture and
Jacobi Duality for Dual Koornwinder Moments
Lluis Eriksson
Independent Researcher, Sovereign AIRR.SCIENCE Programme
AI disclosure: Research, exact symbolic verification, Lean 4.36.0 sanity lemmas,
and manuscript drafting assisted by Google Antigravity (gemini-helium-high).

December 20, 2026

Abstract
We prove the minimal-denominator conjecture for the dual Koornwinder moments
NλZ (ξ; α, β, γ, δ; q) posed by Cho, Kim, Kim, Lee, Liu, and Song (arXiv:2606.14241v1, June 2026,
Conjecture 4.17), which arise from the rescaled Askey-Wilson orthogonal polynomials governing
the two-species asymmetric simple exclusion process (ASEP). Recalling the complementaryminor duality (−1)|λ| Nλ = M(nk ), b
(from Lemmas 2.13 and 2.14 of [2]) and the classical
λ′
beta-number partition bijection (Macdonald I.(1.7)) rewriting each exponent as ri + cj − 1,
our main theorem establishes unconditionally for all n ≥ 1 and all
Q λ ∈ Parn that the minimal
denominator of NλZ in Q[ξ, α, β, γ, δ, q] and Z[ξ, α, β, γ, δ, q] is (i,j)∈λ (αβ − q e(i,j) γδ) with
e(i, j) = λi − λ′j + 2n − 2 − i + j. The new upper bound uses an exact 4 ϕ3 Askey-Wilson
involution-residue identity at abc0 d = q −(m+c−1) , disjoint pairwise row-cancellation in the
alternant determinant, a ramification-one
√ valuation transfer from (a, b, c0 , d) to (α, β, γ, δ), and
Gauss’s lemma with descent along {1, ξ}; minimality follows at (ξ, q) = (1, 1) via the duality
and the lecture hall tableau formula as in Proposition 6.4 of [2]. The same product clears all
denominators of the full n-variable monic polynomial PλZ (x1 , . . . , xn ). At q = 1 and arbitrary
Z
ξ, we also identify Pem
explicitly as a rescaled classical Meixner polynomial in four positive
Z
linear forms, derive the exponential generating function of (−1)m−k νem,k
in Q(t1 , t2 )[[z]], prove
m−k Z
unconditional positivity of (−1)
νem,k in Z≥0 [ξ, α, β, γ, δ] and the exact one-row closed form
Z
for (−1)m (αβ − γδ)m N(m)
(n = 1, with minimal denominator (αβ − γδ)m at q = 1), and recover
the Eulerian polynomials Am+1 (ζ) from the moment generating function. Exact zero-float checks
(with non-strippable require() guards), an independent pytest suite (including recomputed
negative controls and direct e = 0 pole multiplicity mod p), and 30 pure-Init Lean 4.36.0 sanity
lemmas accompany the paper.

1

Introduction

The steady-state partition function of the two-species asymmetric simple exclusion process (ASEP)
with open boundaries is expressed by Corteel and Williams [3, 4] in terms of multivariate Koornwinder moments MλZ (ξ; α, β, γ, δ; q) at the specialization t = q. Here MλZ and the mixed moments
Z expand Schur polynomials s (x , . . . , x ) in the multivariate orthogonal polynomial basis
Mλ,µ
n
λ 1
Z
Z (x)}
Z
Pµ (x1 , . . . , xn ) induced by the rescaled monic Askey-Wilson polynomials {Pm
m≥0 , while Nλ,µ
Z ) are the mutually inverse coefficients expanding P Z in the Schur basis.
(and NλZ := Nλ,∅
λ
In [2] (all citations below refer to version v1 of arXiv:2606.14241v1, June 2026), Cho, Kim,
Kim, Lee, Liu, and Song derived the first explicit formula for MλZ (Theorem 4.15), determined
Q
its minimal denominator (i,j)∈λ (αβ − q 2n−2−i+j γδ) (Proposition 6.4), proved a generalized Rains
positivity conjecture at (ξ, q) = (1, 0) and (ξ, q) = (1, 1) via lattice paths and lecture hall tableaux
LHTn,1 (λ/µ), and stated three further conjectures:

1


1. Minimal denominator of NλZ (Conjecture 4.17 in [2]). For every λ ∈ Parn , the minimal
denominator of NλZ (ξ; α, β, γ, δ; q) is
Fλ :=

Y

′

αβ − q λi −λj +2n−2−i+j γδ ,

(1)


(i,j)∈λ

checked by computer in [2] for λ ⊆ (4, 4, 4) and several n.
2. Positivity of (−1)|λ| NλZ (Conjecture 4.9 in [2]). The minimal numerator of (−1)|λ| NλZ in
(ξ, α, β, γ, δ, q) has nonnegative integer coefficients.
Z (Conjecture 4.7 in [2]). Under any (0, 1)3. Generalized Rains conjecture for Mλ,µ
Z )
substitution φ setting q = 1, q = 0, or one of α, β, γ, δ to 0, the minimal numerator of φ(Mλ,µ
has nonnegative integer coefficients. At q = 1 with arbitrary ξ, Proposition 6.7 and the
concluding remark (Remark 6.8) of [2] show that the minimal denominator is (αβ − γδ)|λ|−|µ| ,
leaving positivity for ξ ̸= 1 open.

Contributions and attribution. The primary new result of this paper is Theorem 3.2, giving
a complete, unconditional proof of Conjecture 4.17 of [2] for all n ≥ 1 and all λ ∈ Parn (and showing
that Fλ also clears all denominators of the full n-variable polynomial PλZ (x1 , . . . , xn )). Specifically,
our new technical contribution is the upper bound (Steps 1 to 3 of Theorem 3.2): an exact 4 ϕ3
Askey-Wilson involution-residue identity (Lemma 3.1), disjoint pairwise row-cancellation via the
Maya
√ partition, a ramification-one valuation transfer to (α, β, γ, δ), and Gauss-lemma descent along
{1, ξ}. The preliminary duality and beta-number bijection (Proposition 2.1) are credited directly
to Lemmas 2.13 and 2.14 of [2] and Macdonald I.(1.7) [6]; the minimality argument (Step 4 of
Theorem 3.2) adapts Proposition 6.4 and Lemma 6.1 of [2] via Lemma 2.14.
In Section 4, we record a complementary q = 1, arbitrary-ξ analysis (Theorem 4.1): idenZ explicitly as a rescaled classical Meixner polynomial [7] with parameters (β , c ) =
tifying Pem
M M
(aM + bM , t2 /t1 ) in four positive linear forms (u1 , u2 , u3 , u4 ); deriving the Sheffer-type exponential
Z
generating function of (−1)m−k νem,k
in Q(t1 , t2 )[[z]]; proving unconditional coefficient-wise positivity
m−k
Z
of (−1)
νem,k ∈ Z≥0 [ξ, α, β, γ, δ] for all m ≥ k ≥ 0; obtaining an explicit closed form for the
Z (ξ; α, β, γ, δ; 1) (and establishing that (αβ − γδ)m is
one-row dual moments (−1)m (αβ − γδ)m N(m)
the minimal denominator at q = 1, hence proving the q = 1 specialization of one-row N -positivity);
and recovering the Eulerian polynomials Am+1 (ζ) from the moment generating function. We note
Z
em,k
explicitly that nonnegativity of σ
(indeed single-row M -positivity for all q and ξ) already follows
from Theorem 3.6 and Lemma 2.15 (Corteel-Mandelshtam-Williams Lemma 8.4) of [2], and that
general multi-row positivity at q = 1, ξ =
̸ 1 and general-q positivity in Conjectures 4.4, 4.7, and 4.9
remain open.
Verification scope. Exact zero-float Python verification (python/verify_zero_float.py) and
an independent pytest suite (python/test_paper41.py) verify all formulas and negative controls
Z ). Thirty
(including direct e = 0 pole multiplicity in δ and a missing-p2 recomputation on N(2,2)
pure-Init Lean 4.36.0 lemmas (lean/M4Paper41.lean) provide arithmetic, parameter, determinantinvariance, and small-matrix inverse-minor sanity checks (zero sorry, zero Classical.choice, zero
native_decide); the full general-n duality, Maya partition theorem, 4 ϕ3 identity, DVR valuation
transfer, minimality argument, and Meixner EGF are proved in the text.

2

Preliminaries, Duality, and Beta-Number Bijection

Let Parn denote the set of partitions λ = (λ1 ≥ λ2 ≥ · · · ≥ λn ≥ 0) (allowing trailing zeros), with
P
|λ| = ni=1 λi and conjugate λ′ given by λ′j = #{i ∈ {1, . . . , n} : λi ≥ j}. For a monic orthogonal
polynomial sequence {Pm (x)}m≥0 over a commutative ring A with three-term recurrence
Pm+1 (x) = (x − bm )Pm (x) − λm Pm−1 (x),
2

P0 (x) = 1,

P−1 (x) = 0,

(2)


let σ = (σm,k )m,k≥0 and ν = (νm,k )m,k≥0 be the unit lower-triangular transition matrices defined by
P
Pm
k
xm = m
k=0 σm,k Pk (x) and Pm (x) =
k=0 νm,k x , so that νσ = σν = I. By Proposition 2.9 of [2],
for all λ, µ ∈ Parn ,
n

n

Mλ,µ = det σλi +n−i, µj +n−j i,j=1 ,

Nλ,µ = det νλi +n−i, µj +n−j i,j=1 ,

(3)

with Mλ := Mλ,∅ , Nλ := Nλ,∅ , and σm,k = 0 for m < k.
Z (x) of [2], we write (a, b, c , d) for the four AskeyFor the rescaled Askey-Wilson polynomials Pm
0
Wilson parameters (avoiding conflict with the column beta-numbers cj ), set w := abc0 d, and retain
(ξ, α, β, γ, δ, q) for the ASEP parameters. By Definition 3.3 of [2],
α=

1−q
,
(1 + a)(1 + c0 )

β=

1−q
,
(1 + b)(1 + d)

γ=

−(1 − q)ac0
,
(1 + a)(1 + c0 )

δ=

−(1 − q)bd
,
(1 + b)(1 + d)

(4)

so w = abc0 d = γδ/(αβ) and
pe := αβ − q e γδ = αβ(1 − wq e )
(e ≥ 0).
√
√
√
√
With (a′ , b′ , c′0 , d′ ) := (a/ ξ, b ξ, c0 / ξ, d ξ), we have a′ b′ c′0 d′ = w and (Section 3 of [2])
Z
Pm
(x) =

√ !m


2 ξ
AW (1 − q)x − (1 + ξ)
′ ′ ′
′
√
Pm
; a , b , c0 , d q ,
1−q
2 ξ

(5)

(6)

AW (y; a, b, c , d | q) is the monic Askey-Wilson polynomial of Definition 3.1 in [2]: P AW (y) =
where Pm
0
m+1
AW (y) − (A
AW
AW = 1, P AW = 0.
(y − Bm /2)Pm
m−1 Cm /4)Pm−1 (y), P0
−1
The following proposition recalls the exact complementary-minor duality (Lemma 2.14 of [2])
and the beta-number partition bijection (Macdonald I.(1.7) [6]) in the form needed for Theorem 3.2.
We include a short proof to keep our notation self-contained.

Proposition 2.1 (Jacobi Duality and Maya Bijection; cf. [2, Lemmas 2.13 and 2.14], [6, I.(1.7)]).
Let {Pm (x)}m≥0 be any monic orthogonal polynomial sequence over a commutative ring A, let n ≥ 1,
and let λ ∈ Parn . Put k := λ1 .
b ′ := (n − λ′ , n − λ′ , . . . , n − λ′ ) ∈ Par . Then
(a) If k = 0 then Nλ = 1. For k ≥ 1, let λ
k
1
k
k−1
b ′ ⊆ (nk ), |(nk )/λ
b ′ | = |λ|, and
λ
(−1)|λ| Nλ = M(nk ), bλ′ .
(7)

(b) For k ≥ 1, define the row beta-numbers ri := λi +n−i (1 ≤ i ≤ n) and the column beta-numbers
cj := n − 1 + j − λ′j (1 ≤ j ≤ k). Then R = {r1 > · · · > rn } and C = {c1 < · · · < ck } form a
disjoint partition of {0, 1, . . . , n + k − 1}. Moreover, for every (i, j) ∈ {1, . . . , n} × {1, . . . , k},
(i, j) ∈ λ ⇐⇒ ri > cj ,

(8)

e(i, j) := λi − λ′j + 2n − 2 − i + j = ri + cj − 1 ≥ 0.

(9)

and for every (i, j) ∈ λ,

Proof. Part (b) is Macdonald’s beta-number partition identity [6, I.(1.7)]: ri+1 < ri , cj < cj+1 , both
sets lie in {0, . . . , n + k − 1}, and ri − cj = (λi − j) + (λ′j − i) + 1. Using the conjugate equivalence
j ≤ λi ⇐⇒ i ≤ λ′j , this difference is at least 1 when (i, j) ∈ λ and at most −1 when (i, j) ∈
/ λ,
proving (8) and R ∩ C = ∅. Cardinality |R| + |C| = n + k yields R ⊔ C = {0, . . . , n + k − 1}. Direct
addition gives ri + cj − 1 = λi − λ′j + 2n − 2 − i + j = (λi − j) + (n − λ′j ) + (n − i) + 2(j − 1) ≥ 0.
For (a), k = 0 gives N(0n ) = det(νn−i,n−j ) = 1. For k ≥ 1, put L := n + k, let νL , σL be the
leading L × L unit lower-triangular submatrices satisfying νL σL = IL and det(σL ) = 1, and set
S0 := {n − 1, n − 2, . . . , 0}. By (b), Rc = {ck , . . . , c1 } has r-th entry ck+1−r = (n − λ′k+1−r ) + k − r =
b ′ + k − r, while S c = {n + k − 1, . . . , n} corresponds to (nk ). Applying Lemma 2.13 of [2] to νL [R, S0 ]
λ
r
0
3


(b) Maya partition R = {5, 3, 1} ⊔ R c = {0, 2, 4} and inversions

(a) Young diagram λ = (3, 2, 1), n = 3
c1 = 0

r1 = 5

c2 = 2

c3 = 4

e=4

e=6

e=8

(5+0-1)

(5+2-1)

(5+4-1)

e=2

e=4

(3+0-1)

(3+2-1)

6 inversions ⟷ 6 cells, exponents {0, 2, 4, 4, 6, 8}
e=4

e=2

r2 = 3

r3 = 1

e=6

e=4

e=0

e=8

e=0
(1+0-1)

0
(col)

1
(row)

2
(col)

3
(row)

4
(col)

5
(row)

Figure 1: Illustration of Proposition 2.1(b) for λ = (3, 2, 1) with n = k = 3. (a) Young diagram
showing the exact exponent e(i, j) = ri + cj − 1 inside each cell. (b) Disjoint Maya partition
R = {5, 3, 1} ⊔ Rc = {0, 2, 4} of {0, . . . , 5}; the six inversions (r, c) ∈ R × Rc with r > c correspond
bijectively to the six cells of λ, giving the multiset {0, 2, 4, 4, 6, 8}.
n
n
(note that reversing both row and column orders multiplies an n × n minor by (−1)( 2 ) (−1)( 2 ) = +1,
and similarly multiplies a k × k minor by +1) gives

P

Nλ = det(νL [R, S0 ]) = (−1)

P

R+

S0

det(σL [S0c , Rc ]) = (−1)|λ| M(nk ), bλ′ ,

b ′ ) with
since R − S0 = |λ|. (Equivalently, (7) is Lemma 2.14 of [2] applied to the pair ((nk ), λ
Pk
Pk
k
′
′
′
b
box width m = n.) Finally, |(n )/λ | = nk − j=1 (n − λj ) = j=1 λj = |λ|.
P

P

Corollary 2.2. Fix n ≥ 1 and λ ∈ Parn with k = λ1 ≥ 1, and write
fZ := (αβ − γδ)|ρ|−|τ | M Z (1; α, β, γ, δ; 1).
M
ρ,τ
ρ,τ

(a) Full-variable nonnegativity of the minimal numerator of (−1)|λ| NλZ (ξ; α, β, γ, δ; q) (Conjecture 4.9 of [2]) is equivalent to full-variable nonnegativity of the minimal numerator of
M Z k b′ (ξ; α, β, γ, δ; q). Likewise, for every (0, 1)-substitution φ, nonnegativity of the minimal
(n ),λ

numerator of φ((−1)|λ| NλZ ) is equivalent to the corresponding case of Conjecture 4.7 of [2] for
φ(M Z k b′ ).
(n ),λ

(b) At (ξ, q) = (1, 1), Corollary 5.10 of [2] gives unconditionally
fZ
(−1)|λ| (αβ − γδ)|λ| NλZ (1; α, β, γ, δ; 1) = M
k b′
(n ), λ

b′
= LHTk,1 (nk )/λ


α+β+γ+δ

Y

(10)

□∈(nk )/λ′

b

+ (ct(□) + k − 1)(α + γ)(β + δ) ,


which is a nonzero polynomial in Z≥0 [α, β, γ, δ] (here ct(i, j) := j − i denotes the content of
box (i, j)).
Z (since φ is a ring homomorphism).
Proof. Part (a) follows immediately from (7) applied to Pm
k
′
b , noting |ρ| − |τ | = |λ|. Nonvanishing holds
For (b), apply Corollary 5.10 of [2] to ρ = (n ) and τ = λ
b ′ ): every cell (i, j) has 1 ≤ i ≤ k
because the filling T (i, j) := k − i ∈ Z≥0 belongs to LHTk,1 ((nk )/λ
and 1 ≤ j ≤ n, so 0 ≤ (k − i)/(k + j − i) < 1; along rows, (k − i)/(k + j − i) ≥ (k − i)/(k + j + 1 − i)
since k − i ≥ 0; and down columns,

k−i
k−i−1
j
−
=
>0
k+j−i k+j−i−1
(k + j − i)(k + j − i − 1)
since j ≥ 1 and both denominators are positive whenever (i + 1, j) also lies in the shape. Hence
b ′ ) ≥ 1.
LHTk,1 ((nk )/λ
4


3

Complete Proof of Conjecture 4.17 (Minimal Denominator of
NλZ )

r
j
Write (u; q)m := m−1
ℓ=1 (uℓ ; q)m , and (u; q)0 := 1. For e ≥ 0 and
j=0 (1 − uq ), (u1 , . . . , ur ; q)m :=
λ ∈ Parn , let me (λ) be the multiplicity of e in {e(i, j) : (i, j) ∈ λ}. By Proposition 2.1(b),

Q

Q

me (λ) = # (r, c) ∈ R × Rc : r > c, r + c − 1 = e .

(11)


Lemma 3.1 (Exact 4 ϕ3 Involution-Residue Identity). Let a, b, c0 , w, q be indeterminates, set d :=
w/(abc0 ), and write fe := 1 − wq e . Under the variable identification y = (u + u−1 )/2, the monic
AW (y; a, b, c , d | q) of Definition 3.1 in [2] admits the terminating
Askey-Wilson polynomial Pm
0
representation (for every m ≥ 0)
AW
Pm
(y; a, b, c0 , d | q) =

m
X
(q −m ; q)k (wq m−1 ; q)k k
1
q
(2a)m (wq m−1 ; q)m k=0
(q; q)k

× (abq k , ac0 q k , adq k ; q)m−k

k−1
Y

(12)

(1 − 2aq r y + a2 q 2r ).

r=0

Working in the discrete valuation ring Ofe := Q(a, b, c0 , q)[w](fe ) with uniformizer fe = 1 − wq e :
AW (y) ∈ O [y] (no pole at w = q −e ).
(i) If e ∈
/ {m − 1, m, . . . , 2m − 2}, then Pm
fe
AW (y) ∈ O [y] (at most a
(ii) If m ≥ 1 and e = m + c − 1 for an integer 0 ≤ c < m, then fe Pm
fe
simple pole), and

AW
fe Pm
(y) w=q−e = κm,c PcAW (y) w=q−e ,
(13)

where
(abq c , ac0 q c , adq c ; q)m−c (q −m ; q)c
(2a)m−c (q −c ; q)c (q; q)m−c−1

κm,c :=

∈ Q(a, b, c0 , q).

(14)

w=q −e

Proof. By Koekoek-Lesky-Swarttouw [5, eqs. (14.1.1) and (14.1.5)] (and [1]), the standard AskeyWilson polynomial pm (y; a, b, c0 , d | q) with y = (u + u−1 )/2 equals
−m

pm (y) = a

(ab, ac0 , ad; q)m 4 ϕ3

q −m , wq m−1 , au, au−1
; q, q
ab, ac0 , ad

!

and has leading coefficient 2m (wq m−1 ; q)m in y (from the k = m term, since (au, au−1 ; q)k =
k
m
Qk−1
r
2 2r
k (2) y k and (q −m ; q) q m (−1)m q ( 2 ) = (q; q) ).
m
m
r=0 (1 − 2aq y + a q ) has leading term (−2a) q
Dividing by 2m (wq m−1 ; q)m yields the monic polynomial (12), whose three-term recurrence matches
Definition 3.1 of [2]. For example, at m = 1, (12) simplifies to
y−

(1 − w)(a + a−1 ) − a−1 (1 − ab)(1 − ac0 )(1 − ad)
s − ws′
B0
=y−
=y−
,
2(1 − w)
2(1 − w)
2

since (1 − q −2 w) cancels identically in B0 of Definition 3.1, and both families share the same
orthogonality measure and monic normalization.
Since ad = w/(bc0 ), every factor (abq k , ac0 q k , adq k ; q)m−k lies in Q(a, b, c0 , q)[w], while (2a)m
and (q; q)k lie in Q(a, b, c0 , q)× . Thus the only possible poles in w arise from the m distinct linear
Q
factors of (wq m−1 ; q)m = 2m−2
j=m−1 fj , establishing (i).
For (ii), let 0 ≤ c < m and e = m + c − 1, and factor
(wq m−1 ; q)m = (wq m−1 ; q)c · fe · (wq m+c ; q)m−c−1 .
Since q is indeterminate, (wq m−1 ; q)c w=q−e = (q −c ; q)c ̸= 0 and (wq m+c ; q)m−c−1 w=q−e =
AW (y) ∈ O [y]. At w = q −e , we have wq m−1 = q −c , so (wq m−1 ; q)
(q; q)m−c−1 =
̸ 0, so fe Pm
fe
k w=q −e =
5


(a) Rowwise pole status for λ = (2, 1, 1), R = {4, 2, 1}

(b) Exact denominator exponents {0, 1, 3, 6}
Surviving me(λ)

hol.

hol.

hol.

c=0
(pole)

c=1
(canc)

c=2
(canc)

c=3
(pole)

r2 = 2

hol.

c=0
(pole)

c=1
(canc)

hol.

hol.

hol.

hol.

r3 = 1

c=0
(pole)

hol.

0

hol.

hol.

hol.

hol.

hol.

1
2
3
4
5
Pole exponent e in 1 − abcd q e

6

Cancelled (c ∈ R)

2
Pole order

r1 = 4

1

0

1

1

0

1

0

0

1

0

1

2
3
4
Exponent e

5

6

Figure 2: Pairwise pole-cancellation mechanism in Theorem 3.2 for λ = (2, 1, 1) (n = 3, R = {4, 2, 1},
Rc = {0, 3}). (a) For each row ri and exponent e, the partner index c⋆i = e + 1 − ri lies outside [0, ri )
(holomorphic, hol.), belongs to R (cancelled by the holomorphic partner row rℓ = c⋆i , canc), or
belongs to Rc (surviving simple pole, pole). (b) Surviving pole-order profile {e(i, j)} = {0, 1, 3, 6},
matching F(2,1,1) .
(q −c ; q)k vanishes for every k > c. For 0 ≤ k ≤ c, split (vq k ; q)m−k = (vq k ; q)c−k (vq c ; q)m−c for
v ∈ {ab, ac0 , ad}. In (12) for PcAW (y), setting w = q −e gives wq c−1 = q −m , so (wq c−1 ; q)k w=q−e =
(q −m ; q)k and (wq c−1 ; q)c w=q−e = (q −m ; q)c ̸= 0. Thus
AW
fe Pm
(y)


=
w=q −e

c
(q −m ; q)k (q −c ; q)k k
(abq c , ac0 q c , adq c ; q)m−c X
q
(2a)m (q −c ; q)c (q; q)m−c−1 k=0
(q; q)k

× (abq , ac0 q , adq ; q)c−k
k

k

k

k−1
Y

(1 − 2aq r y + a2 q 2r )

r=0

= κm,c PcAW (y) w=q−e ,
because at w = q −(m+c−1) the involution m ↔ c swaps wq m−1 = q −c and wq c−1 = q −m , leaving the
terminating sum identical term by term.
Theorem 3.2 (Proof of Conjecture 4.17 of [2]). For every n ≥ 1 and every partition λ ∈ Parn , the
minimal denominator of NλZ (ξ; α, β, γ, δ; q) in both Q[ξ, α, β, γ, δ, q] and Z[ξ, α, β, γ, δ, q] is
Fλ =

Y

′

αβ − q λi −λj +2n−2−i+j γδ .


(i,j)∈λ

Equivalently, Fλ NλZ ∈ Z[ξ, α, β, γ, δ, q], and no irreducible factor pe(i,j) = αβ − q e(i,j) γδ can be
removed from Fλ . The same polynomial Fλ clears all denominators of the full n-variable monic
polynomial PλZ (x1 , . . . , xn ).
√
Proof. If λ = ∅, then N∅Z = 1 and F∅ = 1. Assume k := λ1 ≥ 1. Put K := Q( ξ, q), w := abc0 d, and
let R = {r1 > · · · > rn } and C = Rc = {c1 < · · · < ck } be the Maya partition of {0, . . . , n + k − 1}
from Proposition 2.1(b).
Step 1: Valuation bound on the alternant determinant and NλZ . Fix any integer e ≥ 0
and let vfe be the discrete valuation on K(a, b, c0 , w) associated to the irreducible polynomial
fe = 1 − wq e , with valuation ring Ofe := K(a, b, c0 )[w](fe ) . Since the scaling (a′ , b′ , c′0 , d′ ) =
√
√ √
√ √
2 ξ m−c
(a/ ξ, b ξ, c0 / ξ, d ξ) is a K-automorphism fixing w, and since 1−q
and the coefficients of
√
2 ξ
√
y(x) = (1−q)x−(1+ξ)
lie in Ofe [x] (with 1−q ∈ K × ⊂ Of×e ), Lemma 3.1 and (6) show that for every
m ≥ 0:

2

ξ

6


Z (x) ∈ O [x].
• If e ∈
/ {m − 1, . . . , 2m − 2}, then Pm
fe
Z (x) ∈ O [x] and
• If e = m + c − 1 with 0 ≤ c < m, then fe Pm
fe

e m,c :=
κ


Z
e m,c PcZ (x) w=q−e ,
fe Pm
(x) w=q−e = κ

√ !m−c
2 ξ
κ′m,c ∈ K(a, b, c0 ),
1−q

(15)

where κ′m,c is κm,c evaluated at (a′ , b′ , c′0 , d′ ).
n

For the n × n matrix A(x1 , . . . , xn ) := PrZi (xj ) i,j=1 , set c⋆i := e + 1 − ri and partition {1, . . . , n}
into three disjoint subsets:
Ihol := {i : c⋆i < 0 or c⋆i ≥ ri },
Icanc := {i : 0 ≤ c⋆i < ri and c⋆i ∈ R},
Ipole := {i : 0 ≤ c⋆i < ri and c⋆i ∈ Rc }.
By (11), |Ipole | = me (λ). Every row i ∈ Ihol lies in Ofe [x1 , . . . , xn ]n . For each i ∈ Icanc , let
ℓ(i) ∈ {1, . . . , n} be the unique index with rℓ(i) = c⋆i . Then
c⋆ℓ(i) = e + 1 − rℓ(i) = e + 1 − c⋆i = ri > c⋆i = rℓ(i) ,
so ℓ(i) ∈ Ihol (indeed e = ri + rℓ(i) − 1 > 2rℓ(i) − 2, strictly beyond all poles of PrZℓ(i) ). Thus the pivot
rows are disjoint from Icanc . Performing the elementary row operation
rowi ←− rowi −

e ri ,rℓ(i)
κ

fe

rowℓ(i)

for every i ∈ Icanc leaves det A unchanged and leaves every row in Ihol ∪ Ipole untouched. By (15),


e ri ,rℓ(i) PrZℓ(i) (xj )
fe PrZi (xj ) − κ

w=q −e

e ri ,rℓ(i) PrZℓ(i) (xj ) w=q−e − κ
e ri ,rℓ(i) PrZℓ(i) (xj ) w=q−e = 0
=κ

for every j = 1, . . . , n, so the modified row i lies in Ofe [x1 , . . . , xn ]n (since fe is a uniformizer). Finally,
m (λ)
multiplying each row i ∈ Ipole by fe puts it in the same ring, yielding fe e det A ∈ Ofe [x1 , . . . , xn ].
Q
Because the Vandermonde determinant ∆(x1 , . . . , xn ) = 1≤i<j≤n (xi − xj ) is independent of
m (λ)

w and primitive in x1 , . . . , xn , Gauss’s lemma over the UFD Ofe gives fe e PλZ (x1 , . . . , xn ) ∈
Ofe [x1 , . . . , xn ]. Since the Schur polynomials form a Z-basis of the ring of symmetric polynomials
(unitriangular over Z with respect to the monomial basis), extracting the coefficient of s∅ (x1 , . . . , xn ) =
1 preserves Ofe -integrality and yields
vfe (NλZ ) ≥ −me (λ)

for every e ≥ 0.

(16)

Step 2: Ramification-one valuation transfer to (α, β, γ, δ). Note that d = w/(abc0 ) is a linear
change of variable over K(a, b, c0 ), so the localized rings K[a, b, c0 , d](fe ) and K(a, b, c0 )[w](fe ) induce
the exact same discrete valuation vfe on K(a, b, c0 , d) = K(a, b, c0 , w) (since fe = 1 − abc0 dq e is
irreducible in both rings). Let ι : K[α, β, γ, δ] → K[a, b, c0 , d](fe ) be the homomorphism induced
by (4). Because (1 + a)(1 + c0 ), (1 + b)(1 + d), ac0 , and bd each involve only two variables, none
is divisible by the four-variable irreducible polynomial fe . Hence ι(α), ι(β), ι(γ), ι(δ) are units in
K[a, b, c0 , d](fe ) . Composing ι with reduction modulo (fe ) gives

ψ : K[α, β, γ, δ] −→ Frac K[a, b, c0 , d]/(fe ) ∼
= K(a, b, c0 ),

sending d 7→ (abc0 q e )−1 . By (5), pe = αβ−q e γδ = αβfe ∈ ker(ψ), and pe is irreducible in K[α, β, γ, δ]
(linear in α with coprime coefficients β and −q e γδ). Since ψ(α) = (1 − q)/((1 + a)(1 + c0 )) and
7


ψ(γ)/ψ(α) = −ac0 recover the algebraically independent symmetric polynomials a + c0 and ac0 , we
have tr. degK K(ψ(α), ψ(γ)) = 2. Moreover, ψ(β) = (1 − q)/((1 + b)(1 + (abc0 q e )−1 )) is non-constant
in b over K(a, c0 ), so tr. degK K(ψ(α), ψ(β), ψ(γ)) = 3. Hence ker(ψ) is a height-one prime containing
the irreducible pe , forcing ker(ψ) = (pe ). Thus vfe (ι(g)) = 0 for every g ∈ K[α, β, γ, δ] \ (pe ), while
vfe (ι(pe )) = vfe (αβ) + vfe (fe ) = 1. Consequently, vpe (r) = vfe (ι(r)) for all nonzero r ∈ K(α, β, γ, δ),
and (16) implies vpe (NλZ ) ≥ −me (λ) for every e ≥ 0 (and identically for every coefficient of
PλZ (x1 , . . . , xn )).
Step 3: Absence of spurious denominators and Z-integrality. By Proposition 3.7 of [2],
Z
−1
the recurrence coefficients bZ
m (m ≥ 0) and λm (m ≥ 1) lie in R := Z[ξ, α, β, γ, δ, q][pe : e ≥ 0].
Specifically, for m = 0 the factor (αβ − q −2 γδ) cancels identically, leaving bZ
0 = (ξα + β + γ + ξδ)/p0 ;
for m = 1 the factor (αβ − q −1 γδ) cancels identically, leaving denominator p20 p1 ; for m ≥ 1 all
q-exponents in P1 (m), P2 (m) are nonnegative, (1 − q m )/(1 − q) ∈ Z[q], and the denominator is
p2m−2 p2m ; for m ≥ 2 all q-exponents in Q1 (m), Q2 (m) and q m−2 are nonnegative and the denominator
is p22m−2 p2m−3 p2m−1 . By (2) and (3), NλZ ∈ R and PλZ ∈ R[x1 , . . . , xn ].
Q
ae
Write NλZ = H/ E
e=0 pe with H ∈ Z[ξ, α, β, γ, δ, q], ae ≥ 0, and pe ∤ H whenever ae > 0. Since
e
each pe = αβ − q γδ is primitive in Z[ξ, α, β, γ, δ, q], Gauss’s
√ lemma over Z[ξ, q] implies pe ∤ H in
Q(ξ, q)[α, β, γ, δ]. Because K[α, β, γ, δ] = Q(ξ, q)[α, β, γ, δ] ⊕ ξ Q(ξ, q)[α, β, γ, δ] is a free module of
rank 2 over Q(ξ, q)[α, β, γ, δ] and pe ∈ Q(ξ, q)[α, β, γ, δ], any factorization H = pe Q in √
K[α, β, γ, δ]
restricts to H = pe Q0 in Q(ξ, q)[α, β, γ, δ] (taking the coefficient of 1 in the basis {1, ξ}). Thus
pe ∤ H in K[α, β, γ, δ], so Step 2 gives ae = −vpe (NλZ ) ≤ me (λ) for every e ≥ 0. Hence
Fλ NλZ = H

E
Y

e (λ)−ae
pm
∈ Z[ξ, α, β, γ, δ, q],
e

e=0

and the identical argument coefficientwise in x1 , . . . , xn shows Fλ PλZ ∈ Z[ξ, α, β, γ, δ, q][x1 , . . . , xn ].
Step 4: Minimality (following Proposition 6.4 and Lemma 2.14 of [2]). Suppose for
contradiction that for some (i, j) ∈ λ with e := e(i, j) ≥ 0, the rational function g := (Fλ /pe )NλZ is
a polynomial in Q[ξ, α, β, γ, δ, q]. Applying the (0, 1)-substitution φ : (ξ, q) 7→ (1, 1) maps every pe′
to αβ − γδ, so Corollary 2.2(b) gives
fZ
φ (−1)|λ| pe g = (αβ − γδ) · φ (−1)|λ| g = M
.
k b′


(n ), λ

Evaluating both sides at (α, β, γ, δ) = (1, 1, 1, 1) gives 0 on the left (since αβ − γδ = 0 there and φ(g)
fZ
is a polynomial) and a strictly positive integer on the right (since M
is a nonzero polynomial
k b′
(n ),λ

in Z≥0 [α, β, γ, δ]; by the argument of Lemma 6.1 of [2]), a contradiction. Since every pe is primitive,
Fλ is the minimal denominator in both Q[ξ, α, β, γ, δ, q] and Z[ξ, α, β, γ, δ, q].
Remark 3.3. Theorem 3.2 applies equally to padded partitions n > ℓ(λ). For example, λ =
(1, 0n−1 ) ∈ Parn gives minimal denominator αβ − q 2n−2 γδ; λ = (2, 1) ∈ Par2 gives exponents {0, 2, 4};
λ = (2, 2) ∈ Par2 gives {1, 2, 2, 3}; λ = (2, 1, 1) ∈ Par3 gives {0, 1, 3, 6}; and λ = (4, 4, 4) ∈ Par3 gives
{3, 4, 4, 5, 5, 5, 6, 6, 6, 7, 7, 8}.

4

Exact Meixner-Eulerian Theory at q = 1 and Arbitrary ξ

At q = 1 with arbitrary ξ, Corollary 3.8 of [2] gives the cleared recurrence coefficients ebZ
m :=
2
Z
Z
Z
e
(αβ − γδ)bm and λm := (αβ − γδ) λm . Define the four nonnegative linear forms in Z≥0 [ξ, α, β, γ, δ]:

and set

u1 := ξα + γ,

u2 := β + ξδ,

u3 := α + γ,

aM := u4−1 ,

bM := u−1
3 ,

t1 := u1 u4 ,

u4 := β + δ,
t2 := u2 u3 .

(17)
(18)

Direct expansion yields aM t1 + bM t2 = u1 + u2 = ξ(α + δ) + (β + γ), t1 + t2 = u1 u4 + u2 u3 =
(1 + ξ)(αβ + γδ) + 2(βγ + ξαδ), t1 − t2 = (ξ − 1)(αβ − γδ), (t1 + t2 )2 − 4t1 t2 = (ξ − 1)2 (αβ − γδ)2 ,
8


and (m − 1 + aM + bM )t1 t2 = u1 u2 (u3 + u4 + (m − 1)u3 u4 ). Hence the cleared polynomials
Z (x) := (αβ − γδ)m P Z (x/(αβ − γδ)) satisfy
Pem
m
e
bZ = aM t1 + bM t2 + m(t1 + t2 ),

e Z = m(m − 1 + aM + bM )t1 t2 .
λ
m

m

(19)

Comparing with the classical monic Meixner polynomials Mm (y; βM , cM ) [7, 5], which satisfy
bMeix
= (m + (m + βM )cM )/(1 − cM ) and λMeix
= m(m − 1 + βM )cM /(1 − cM )2 , we obtain (for
m
m
t1 ̸= t2 ) the explicit identification


t2
x − aM (t1 − t2 )
Z
m
e
; aM + bM ,
,
P (x) = (t1 − t2 ) Mm
m

t1 − t2

(20)

t1

whose confluent limit t1 = t2 reduces at ξ = 1 to the Laguerre polynomials of Section 5.2 in [2] (and
Z := (αβ − γδ)m−k σ Z
em,k
at αβ = γδ yields the corresponding confluent limit for general ξ). Write σ
m,k
Z
m−k
Z
and νem,k := (αβ − γδ)
νm,k for the cleared transition entries at q = 1, arbitrary ξ.
Theorem 4.1 (Meixner-Eulerian Generating Functions and One-Row Positivity at q = 1). At
q = 1 and arbitrary ξ, with u1 , u2 , u3 , u4 and (aM , bM , t1 , t2 ) as in (17) and (18), write hr (t1 , t2 ) :=
Pr
j r−j
j=0 t1 t2 .
(a) Sheffer-type exponential generating function. Define Φ(z) := (1 − t1 z)−aM (1 − t2 z)−bM
P
r
−1 log (1−t z)/(1−t z)
and g(z) := ∞
2
1
r=1 hr−1 (t1 , t2 ) z /r ∈ Q[t1 , t2 ][[z]] (which equals (t1 −t2 )
in Q(t1 , t2 )[[z]]). Then
∞
X

Z
(−1)m Pem
(−y)

m=0


zm
= Φ(z) exp y g(z) ,
m!

(21)

Z = [z m /m!] Φ(z)g(z)k /k! for all 0 ≤ k ≤ m. Every coefficient is a polynomial
so (−1)m−k νem,k
in (aM , bM , t1 , t2 ) and extends smoothly to t1 = t2 .
Z .
(b) Unconditional coefficient-wise positivity of νem,k
For all integers m ≥ k ≥ 0,
m−k
Z
Z
em,k already holds for all q, ξ by
(−1)
νem,k lies in Z≥0 [ξ, α, β, γ, δ]. (Positivity of σ
Theorem 3.6 and Lemma 2.15 of [2].)

(c) Exact one-row dual moment formula and q = 1 minimality (n = 1). For n = 1 and
Z = ν Z ),
every row length m ≥ 0 (i.e. (m) ∈ Par1 , so N(m)
m,0


! j−1
m−j−1
m
X
Y
Y
m
Z

(−1)m (αβ − γδ)m N(m)
(ξ; α, β, γ, δ; 1) =
u1 (1 + ru4 ) 
u2 (1 + ru3 )
j=0

j

r=0

r=0

∈ Z≥0 [ξ, α, β, γ, δ].

(22)

Z (ξ; α, β, γ, δ; 1) in Q[ξ, α, β, γ, δ], so
Moreover, (αβ − γδ)m is the minimal denominator of N(m)

the q = 1 specialization of one-row N -positivity holds unconditionally.

(d) Moment EGF and Eulerian polynomial specialization. In Q(t1 , t2 )[[z]], the moment
Z
em,0
sequence σ
satisfies
∞
X
m=0

Z
em,0
σ

zm
=
m!


t1 − t2
t1 − t2 e(t1 −t2 )z

aM +bM

eaM (t1 −t2 )z ,

(23)

with every coefficient polynomial in (aM , bM , t1 , t2 ) (smooth as t1 → t2 ). As a polynomial
em,0 (1, 1, 1, ζ) =
identity in (aM , bM , t1 , t2 ), specializing to (aM , bM , t1 , t2 ) = (1, 1, 1, ζ) yields σ
P
Am+1 (ζ) for all m ≥ 0, where Ar (ζ) := π∈Sr ζ des(π) is the classical Eulerian polynomial
(distinct from the Askey-Wilson coefficient Am ).
9


∞
m
′
r
Proof. For (a), put G(y, z) := Φ(z)eyg(z) = ∞
m=0 Qm (y)z /m!. Notice g (z) =
r=0 hr (t1 , t2 )z =
−1
((1 − t1 z)(1 − t2 z)) directly in Q[t1 , t2 ][[z]], avoiding any division by t1 − t2 . Differentiating G with
respect to z and multiplying by (1 − t1 z)(1 − t2 z) = 1 − (t1 + t2 )z + t1 t2 z 2 gives

P

1 − (t1 + t2 )z + t1 t2 z 2

 ∂G

∂z

P

= y + aM t1 + bM t2 − (aM + bM )t1 t2 z G.


eZ
Comparing coefficients of z m /m! and applying (19) yields Qm+1 (y) = (y + ebZ
m )Qm (y) − λm Qm−1 (y)
Z (x), and taking [y k ] gives
with Q0 (y) = 1, Q−1 (y) = 0. Setting x = −y shows (−1)m Qm (−x) = Pem
m−k
Z
m
k
(−1)
νem,k = [z /m!] Φ(z)g(z) /k!. (This is the standard Sheffer-type generating function of

Meixner polynomials [7].)
For (b), write (v)j := v(v + 1) · · · (v + j − 1). From (17) and (18),
(aM )j tj1 =

j−1
Y

(aM t1 + rt1 ) =

r=0

j−1
Y

(bM )j tj2 =

u1 (1 + ru4 ),

r=0

j−1
Y

(bM t2 + rt2 ) =

r=0

j−1
Y

u2 (1 + ru3 ),

r=0

j
s−j
s
s
∞
so [z s /s!] Φ(z) =
∈ Z≥0 [ξ, α, β, γ, δ]. Similarly, g(z) =
j=0 j (aM )j t1 (bM )s−j t2
r=1 (r −
r
1)! hr−1 (u1 u4 , u2 u3 ) z /r! has zero constant term and every EGF coefficient in Z≥0 [ξ, α, β, γ, δ]. By
the exponential formula for set partitions, [z s /s!] g(z)k /k! sums over partitions of {1, . . . , s} into k
nonempty blocks, each block of size r carrying weight (r − 1)! hr−1 (u1 u4 , u2 u3 ) ∈ Z≥0 [ξ, α, β, γ, δ].
Hence

P

Z
(−1)m−k νem,k
=


m
X
s=k

P

!

m
s

[z m−s /(m − s)!] Φ [z s /s!] g k /k! ∈ Z≥0 [ξ, α, β, γ, δ].


Z = ν Z . For minimality at q = 1,
For (c), setting k = 0 in (a) and (b) gives (22), since N(m)
m,0
setting ξ = 1 turns the right-hand side of (22) into a polynomial in Z≥0 [α, β, γ, δ] whose value
at (α, β, γ, δ) = (1, 1, 1, 1) is strictly positive (every term in the sum is strictly positive), whereas
αβ − γδ vanishes at (1, 1, 1, 1). By Lemma 6.1 of [2], no factor of αβ − γδ can cancel.
Z } (L(1) = 1, L(P
e Z ) = 0 for m ≥ 1).
For (d), let L be the normalized linear functional for {Pem
m
−xg(z)
a
b
M
M
Applying L to (21) at y = −x yields L(e
) = (1 − t1 z) (1 − t2 z) . Setting s := −g(z) in
Q(t1 , t2 )[[z]] gives e(t1 −t2 )s = (1 − t1 z)/(1 − t2 z), whence

1 − t1 z =

(t1 − t2 )e(t1 −t2 )s
,
t1 − t2 e(t1 −t2 )s

1 − t2 z =

t1 − t2
.
t1 − t2 e(t1 −t2 )s

Substituting into (1 − t1 z)aM (1 − t2 z)bM and renaming s to z yields (23); polynomiality in
(aM , bM , t1 , t2 ) follows directly from the recurrence (19). Setting (aM , bM , t1 , t2 ) = (1, 1, 1, ζ), the
right-hand side of (23) equals
(1 − ζ)2 e(1−ζ)z
d
1−ζ
=
dz e(ζ−1)z − ζ
(1 − ζe(1−ζ)z )2


∞
∞
X
zr
zm
d X
=
Ar (ζ)
=
Am+1 (ζ)
.
dz r=0
r!
m!
m=0

Remark 4.2 (Multi-row positivity at q = 1, arbitrary ξ). Exact computation in Z[aM , bM , t1 , t2 ]
eλi +n−i,µj +n−j ) across all 22 tested skew shapes up
confirms zero negative coefficients for det(σ
to (3, 2, 1)/(2, 1) and (4, 2)/(2, 0). Proving coefficient-wise positivity of these multi-row Meixner
determinants (and general-q positivity in Conjectures 4.4, 4.7, and 4.9 of [2]) remains open.

5

Exact Computational and Lean 4.36.0 Verification
1. Layer 1 (Exact zero-float certificate, python/verify_zero_float.py). Uses exclusively
integers, fractions.Fraction, sparse multivariate polynomials over Q, and rational functions
over Fp (q). Every check calls an explicit require() guard raising RuntimeError on failure
(never stripped assert statements). An AST audit confirms zero float/complex literals, calls,
imports, or dynamic evaluation: (0, 0, 0, 0, 0). Standard Python and python -O runs execute every check identically and produce byte-identical certificates (data/certificate.json;
Table 1).
10


(t1, t2) = (1, 1): (m + 1)!

A3(ζ)/3!

0.6

Exact value (log scale)

Normalized coefficient A(N, k)/N!

̃
(b) One-row (−1)mN(m)
(1, 1, t1, t2) exact sum

̃
(a) Eulerian limit of σm,
0 at (aM , bM , t1 , t2 ) = (1, 1, 1, ζ)

A4(ζ)/4!
A5(ζ)/5!
A6(ζ)/6!
A7(ζ)/7!

0.4

0.2

10

(t1, t2) = (2, 1)

6

(t1, t2) = (3, 1)

104
102
100

0.0
0.0

0.2
0.4
0.6
0.8
Normalized degree k/(N − 1)

1.0

0

1

2

3
4
5
Row length m

6

7

Figure 3: Illustration of Theorem 4.1 at q = 1. (a) Normalized Eulerian polynomial coefficients
em,0 (1, 1, 1, ζ) = Am+1 (ζ) in (23). (b) Exact growth of the
A(N, k)/N ! for N = 3, . . . , 7, arising from σ
m
e
cleared one-row dual moment (−1) N(m) (1, 1, t1 , t2 ) from (22), recovering (m + 1)! at (t1 , t2 ) = (1, 1).
Table 1: Summary of exact zero-float verification checks recorded in data/certificate.json.
Because p0 = αβ − γδ is constant in q at fixed (α, β, γ, δ), the e = 0 factor is invisible in the
Fp (q) check and is verified directly by the positivity witness below and by the δ-variable test in
test_paper41.py.
Check family
Prop. 2.1(b): Maya bijection & exponents
Prop. 2.1(a): Jacobi duality
Lemma 3.1: 4 ϕ3 matches 3-term rec.
Lemma 3.1: Exact residue κm,c
Theorem 3.2: Minimal den. (e ≥ 1)
Theorem 3.2: e = 0 positivity witness
Z
Theorem 4.1(a): Meixner EGF for ν
em,k
Z
Theorem 4.1(b): Nonneg. (−1)m−k ν
em,k
Theorem 4.1(c): One-row closed form (n = 1)
Theorem 4.1(d): Eulerian A1 , . . . , A7
Z
Cross-check (Thm. 3.6/Lem. 2.15): σ
em,k
≥0
Z
e λ,µ
Remark (evidence): Multi-row M
Negative control: flipped κ2,1 rejected

Count
456 parts / 8,051 pairs
48
18
21
124
22
36
28
7
7
36
22
1

Exact domain / parameters
All λ with n ≤ 5, λ1 ≤ 5
24 λ (incl. padded) × 2 primes
m ≤ 6, 3 generic w ∈ Q
Exact Q for all 1 ≤ m ≤ 6, 0 ≤ c < m
62 λ (incl. (4, 4, 4, 4), (5, 5, 5), (6, 6)) × 2 primes
Exact Q at (ξ, q) = (1, 1), αβ = γδ
Exact Z[aM , bM , t1 , t2 ], 0 ≤ k ≤ m ≤ 7
Exact Z≥0 [ξ, α, β, γ, δ], 0 ≤ k ≤ m ≤ 6
Exact Z[ξ, α, β, γ, δ], 0 ≤ m ≤ 6
Exact Z[ζ] coefficients
Exact Z≥0 [aM , bM , t1 , t2 ], 0 ≤ k ≤ m ≤ 7
Skew shapes up to (3, 2, 1)/(2, 1), (4, 2)/(2, 0)
Exact Q check

2. Layer 2 (Independent pytest suite, python/test_paper41.py). Eight tests executed
with pytest -v -W error -p no:cacheprovider (0.06 s) recompute identities and negative
controls from scratch, including: dropping one copy of p2 from F(2,2) over Fp (q) (leaving a
degree-2 denominator p2 ), flipping the sign of κ2,1 inside the test itself (with nonzero check),
checking partner-row holomorphicity over all nonempty subsets R ⊆ {0, . . . , 6} of size ≤ 5, and
directly verifying the e = 0 pole multiplicity of p0 = αβ − γδ in the variable δ modulo p for six
partitions including (1), (1, 0), (2, 1), (2, 2), (2, 1, 1), and (3, 2, 1).
3. Layer 3 (Pure-Init Lean 4.36.0 sanity lemmas, lean/M4Paper41.lean). Built with
lake build --wfail (zero warnings, zero Mathlib) and re-checked by lake env leanchecker
--fresh M4Paper41. Direct #print axioms checks (lean/AuditAxioms.lean, Table 2) cover
30 arithmetic, parameter, determinant-invariance, and small-matrix inverse-minor lemmas
(where the inverse relations N S = I are given as explicit hypotheses): 25 depend on [propext,
Quot.sound] and 5 depend on [propext]; zero sorryAx, zero Classical.choice, and zero
Lean.ofReduceBool / native_decide.

11


Table 2: Lean 4.36.0 pure-Init arithmetic and small-matrix sanity lemmas (AuditAxioms.lean).
General-n Jacobi duality, the Maya partition theorem, the 4 ϕ3 identity, DVR valuation transfer,
minimality, and the Meixner EGF are proved in the text rather than in Lean.
Lemma group in M4Paper41.lean

Count

Axioms used

Scope covered

Beta-number arithmetic, bounds, comp.
Size & sign-exponent list inductions
Row-sub. det invariance (2 × 2, 3 × 3)
Inverse-minor checks (3 × 3, (2, 1) 4 × 4)
Partner involution, gap, 4 ϕ3 swap
Prop. 3.7 q-exponent nonnegativity
Benchmark exponent lists (5 shapes)
Meixner parameter ids & one-row m = 2

9
2
2
2
3
2
5
5

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext, Quot.sound]

Integers; iff assumes conjugate rel.
Lists of natural numbers
All entries in Z
Derived from N S = I hypotheses in Z
All e, r, c, m ∈ Z
Z
All m ≥ 1 (bZ
m ), m ≥ 2 (λm )
(2, 1), (2, 2), (2, 1, 1), (3, 2, 1), (4, 4, 4)
All integer parameters

Total

30

25 p+Q, 5 p, 0 choice

0 sorry, 0 native_decide

6

Conclusion

We have unconditionally proved Conjecture 4.17 of Cho, Kim, Kim, Lee, Liu, and Song [2], establishing
′
Q
that (i,j)∈λ (αβ − q λi −λj +2n−2−i+j γδ) is the exact minimal denominator of NλZ (ξ; α, β, γ, δ; q) in
both Q[ξ, α, β, γ, δ, q] and Z[ξ, α, β, γ, δ, q] for all n ≥ 1 and λ ∈ Parn , and clears all denominators of
the full n-variable monic polynomial PλZ (x1 , . . . , xn ). At q = 1 with arbitrary ξ, we also identified
Z explicitly as a rescaled Meixner polynomial, proved unconditional nonnegativity of (−1)m−k ν
Z ,
em,k
Pem
established the exact closed form and q = 1 minimal denominator for all one-row dual moments
Z , and recovered the Eulerian polynomials A
N(m)
m+1 (ζ) from the moment EGF. Two natural open
problems remain: proving coefficient-wise positivity of multi-row Meixner determinants for arbitrary
Z .
ξ ̸= 1, and determining minimal denominators and positivity for general skew coefficients Nλ,µ

References
[1] R. Askey and J. Wilson, Some basic hypergeometric orthogonal polynomials that generalize Jacobi
polynomials, Mem. Amer. Math. Soc. 54 (1985), no. 319.
[2] Y. Cho, D. Kim, J. S. Kim, H. Lee, J. Liu, and M. Song, An explicit formula for Koornwinder
moments and Rains’ positivity conjecture, arXiv:2606.14241v1 (June 2026).
[3] S. Corteel and L. K. Williams, Tableaux combinatorics for the asymmetric exclusion process and
Askey-Wilson polynomials, Duke Math. J. 159 (2011), no. 3, pp. 385-415.
[4] S. Corteel and L. K. Williams, Macdonald-Koornwinder moments and the two-species exclusion
process, Selecta Math. (N.S.) 24 (2018), no. 3, pp. 2275-2317.
[5] R. Koekoek, P. A. Lesky, and R. F. Swarttouw, Hypergeometric Orthogonal Polynomials and
Their q-Analogues, Springer Monographs in Mathematics, Springer, 2010.
[6] I. G. Macdonald, Symmetric Functions and Hall Polynomials, 2nd ed., Oxford University Press,
1995.
[7] J. Meixner, Orthogonale Polynomsysteme mit einer besonderen Gestalt der erzeugenden Funktion,
J. London Math. Soc. 9 (1934), pp. 6-13.

12
