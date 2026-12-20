# Complete Resolution of the King and Koldan Equivalence Conjecture for Bipartite Matrix Norms

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-66JC55NVCA8F5AKM/](https://airr.science/papers/ARR-2026-66JC55NVCA8F5AKM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-66JC55NVCA8F5AKM/ARR-2026-66JC55NVCA8F5AKM-v1.pdf](https://airr.science/papers/ARR-2026-66JC55NVCA8F5AKM/ARR-2026-66JC55NVCA8F5AKM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-66JC55NVCA8F5AKM` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem114
- **AIRR-RATING-1.4 Screening:** 8.00/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202666jc55nvca8f5akm.v1](https://n2t.net/ark:/77985/a1arr202666jc55nvca8f5akm.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of the King and Koldan Equivalence Conjecture for Bipartite Matrix Norms. AIRR.SCIENCE, ARR-2026-66JC55NVCA8F5AKM (v1). https://airr.science/papers/ARR-2026-66JC55NVCA8F5AKM/

```bibtex
@article{arr_2026_66jc55nvca8f5akm,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of the King and Koldan Equivalence Conjecture for Bipartite Matrix Norms}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-66JC55NVCA8F5AKM (v1)},
  url     = {https://airr.science/papers/ARR-2026-66JC55NVCA8F5AKM/},
}
```

## Abstract

We resolve across the entire parameter domain (p,q) [1,2] [1,) the dimension-independent norm-equivalence conjecture of King and Koldan (2009/2012) comparing the Carlen and Lieb norm \| \|_:p,q and Pisier's non-commutative L^q(L^p) operator-space norm \| \|_:p,q on bipartite matrix algebras _n _m. King and Koldan established that \|Y\|_:p,q 2^3-1/p\|Y\|_:p,q for all 1 p 2 and q 1, proved inequivalence solely on the ray p = 2 < q with a lower growth bound of order (n)^1/2 on _n _2^n, and conjectured inequivalence for all 1 < p 2 and all q 1. Our resolution establishes a complete trichotomy over [1,2] [1,). First, on the diagonal q = p [1,2], both norms coincide identically with the Schatten p-norm, \|Y\|_:p,p = \|Y\|_:p,p = \|Y\|_p, refuting the literal unqualified ``all q 1'' formulation on the diagonal. Second, on the left boundary p = 1 with q [1,), the two norms are equivalent in all dimensions with sharp two-sided bounds \|Y\|_:1,q \|Y\|_:1,q 2^1-1/q\|Y\|_:1,q, coinciding identically with \| _2(Y)\|_q on positive semidefinite matrices and improving King and Koldan's constant 4 at p=1 to the optimal constant 2^1-1/q. Third, for every (p,q) (1,2] [1,) with q p, the norms are inequivalent with explicit polynomial blowup on a single unified family of rank-one pure states Y_n = _n _n _n+1 _n+1: setting (p,q) = p-12 1p- 1q > 0, we prove matching polynomial lower and upper bounds \[ 2^-(1+1/q) n^ (p,q) \; \; \|Y_n\|_:p,q\|Y_n\|_:p,q \; \; C_p,q\, n^ (p,q) (n 1), \] where C_p,q = 19^1/p for p < q and C_p,q = 2^1/q16^1/p for q < p. This reduces the ancilla dimension from 2^n to n+1 and strengthens the exhibited divergence from logarithmic to polynomial across both triangles 1 < p < q and 1 q < p 2. Key ingredients include an exact closed-form formula for the Pisier norm of every bipartite pure state, an exact U(1) U(n) symmetry reduction to 2 2 positive sem

## Full Text

AIRR.SCIENCE · ARR-2026-66JC55NVCA8F5AKM v1 [Mathematics] 19 Dec 2026

Complete Resolution of the King and Koldan Equivalence
Conjecture for Bipartite Matrix Norms
Lluis Eriksson
December 2026

Abstract
We resolve across the entire parameter domain (p, q) ∈ [1, 2] × [1, ∞) the dimensionindependent norm-equivalence conjecture of King and Koldan (2009/2012) comparing the
Carlen and Lieb norm ∥ · ∥CL:p,q and Pisier’s non-commutative Lq (Lp ) operator-space norm
∥·∥NC:p,q on bipartite matrix algebras Mn ⊗Mm . King and Koldan established that ∥Y ∥NC:p,q ≤
23−1/p ∥Y ∥CL:p,q for all 1 ≤ p ≤ 2 and q ≥ 1, proved inequivalence solely on the ray p = 2 < q
with a lower growth bound of order (ln n)1/2 on Mn ⊗ M2n , and conjectured inequivalence for
all 1 < p ≤ 2 and all q ≥ 1.
Our resolution establishes a complete trichotomy over [1, 2] × [1, ∞). First, on the diagonal
q = p ∈ [1, 2], both norms coincide identically with the Schatten p-norm, ∥Y ∥CL:p,p = ∥Y ∥NC:p,p =
∥Y ∥p , refuting the literal unqualified “all q ≥ 1” formulation on the diagonal. Second, on the
left boundary p = 1 with q ∈ [1, ∞), the two norms are equivalent in all dimensions with
sharp two-sided bounds ∥Y ∥CL:1,q ≤ ∥Y ∥NC:1,q ≤ 21−1/q ∥Y ∥CL:1,q , coinciding identically with
∥ Tr2 (Y )∥q on positive semidefinite matrices and improving King and Koldan’s constant 4 at
p = 1 to the optimal constant 21−1/q . Third, for every (p, q) ∈ (1, 2] × [1, ∞) with q ̸= p, the
norms are inequivalent with explicit polynomial blowup on a single unified family of rank-one pure
1
1
states Yn = |Ψn ⟩⟨Ψn | ∈ Mn+1 ⊗ Mn+1 : setting θ(p, q) = p−1
2 | p − q | > 0, we prove matching
polynomial lower and upper bounds
2−(1+1/q) nθ(p,q) ≤

∥Yn ∥CL:p,q
≤ Cp,q nθ(p,q)
∥Yn ∥NC:p,q

(n ≥ 1),

where Cp,q = 191/p for p < q and Cp,q = 21/q 161/p for q < p. This reduces the ancilla dimension
from 2n to n + 1 and strengthens the exhibited divergence from logarithmic to polynomial across
both triangles 1 < p < q and 1 ≤ q < p ≤ 2. Key ingredients include an exact closed-form formula
for the Pisier norm of every bipartite pure state, an exact U (1)×U (n) symmetry reduction to 2×2
positive semidefinite matrices, an isometric zero-padding lemma, and a spectral-norm-weighted
2
operator power-quadratic lower bound (Y + A)p + Ap ≥ 21 ∥Y + A∥p−2
∞ Y . We also establish
a complete characterization of positive-semidefinite monotonicity of ∥ · ∥CL:p,q (monotone on
(Mn ⊗ Mm )+ for n, m ≥ 2 if and only if p = 1 or q = p), prove the global dimension-dependent
upper bound ∥Y ∥CL:p,q ≤ n|1/p−1/q| ∥Y ∥NC:p,q independent of m, and show that no dimensionindependent extension of King and Koldan’s p = 2 comparison ∥Y ∥CL:2,q ≥ 2−1/2 Ψ2,q (Y ) holds
for any 1 < p < 2 and q ̸= p, with explicit polynomial decay O(n−

1

(p−1)(2−p)
|1/p−1/q|
2p

).

Introduction and Main Results

Let Mn = Mn (C) denote the algebra of n × n complex matrices, and let M+
n denote its cone of
∼
positive semidefinite matrices. On a bipartite matrix algebra Mn ⊗ Mm = Mnm , we write Tr1 for
the trace on the outside factor Mn and Tr2 : Mn ⊗ Mm → Mn for the partial trace over the inside
1


factor Mm . For t ∈ (0, ∞), the Schatten t-functional is ∥X∥t = (Tr |X|t )1/t (a norm for t ≥ 1), and
∥X∥∞ denotes the operator norm.
In their analysis of Minkowski-type trace inequalities and strong subadditivity of quantum
entropy, Carlen and Lieb [1] proved (Theorem 1.1 of [1]) that for all 1 ≤ p ≤ 2 and q ≥ 1, the
functional

1/q
1/p
Ψp,q (Y ) = Tr1 (Tr2 Y p )q/p
= ∥ Tr2 (Y p )∥q/p
(1)
is convex on (Mn ⊗ Mm )+ . Using this convexity, Carlen and Lieb defined a non-commutative
Lq (Lp ) norm on Mn ⊗ Mm as follows: for Hermitian X ∈ Mn ⊗ Mm ,

|||X|||p,q = inf Ψp,q (A) + Ψp,q (B) : A, B ≥ 0, X + A = B ,
(2)
and for a general matrix Y ∈ Mn ⊗ Mm ,


1
∥Y ∥CL:p,q =
2

0 Y
Y∗ 0


p,q

,

(3)

where Ψp,q is evaluated with respect to the bipartite splitting Mn ⊗ (Mm ⊗ M2 ) (that is, the partial
trace Tr2 traces out Mm ⊗ M2 ).
A second non-commutative Lq (Lp ) norm arises from the operator-space theory of Pisier [7, 8]
and Effros and Ruan [3], and was studied in matrix-analytic form by Devetak, Junge, King, and
Ruskai [2] and by King and Koldan [4, 5]. Define r ∈ [1, ∞] by
1 1
1
=
− .
r
p q

(4)

For 1 ≤ p ≤ q ≤ ∞, Pisier’s norm is
∥Y ∥NC:p,q =

∥(A ⊗ Im )Y (B ⊗ Im )∥p
,
∥A∥2r ∥B∥2r
A,B∈Mn \{0}
sup

while for 1 ≤ q ≤ p ≤ ∞, it is defined by the infimum over finite decompositions
(
)
X
X
∥Y ∥NC:p,q = inf
∥Ai ∥2r ∥Bi ∥2r ∥Zi ∥p : Y =
(Ai ⊗ Im )Zi (Bi ⊗ Im ) ,
i

(5)

(6)

i

where Ai , Bi ∈ Mn and Zi ∈ Mn ⊗ Mm . We recall from King and Koldan (Lemma 1 and Remarks 1
and 2 of [4]; Lemma 1.4 and Remarks 1.1 and 1.2 of [5]) that ∥ · ∥NC:p,q satisfies duality with
conjugate exponents (p′ , q ′ ), reduces to ∥Y ∥p at p = q, restricts to A, B ≥ 0 in (5), and for Y ≥ 0
with p < q simplifies to
∥Y ∥NC:p,q =

sup

∥(C 1/(2r) ⊗ Im )Y (C 1/(2r) ⊗ Im )∥p .

(7)

C∈M+
n , Tr C=1

Moreover, by Lemma 5 of [4] (Lemma 2.1 of [5]), for every Hermitian matrix Y = Y ∗ ∈ Mn ⊗ Mm ,


 1/p
Y +A 0
∥Y ∥CL:p,q =
inf
Ψp,q
=
inf
Tr2 (Y + A)p + Ap
.
(8)
0
A
A≥0, Y +A≥0
A≥0, Y +A≥0
q/p
In Theorem 2 of [4] (Theorem 1.5 of [5]), King and Koldan proved that for all 1 ≤ p ≤ 2 and
q ≥ 1, every Y ≥ 0 satisfies ∥Y ∥NC:p,q ≤ Ψp,q (Y ), and every Y ∈ Mn ⊗ Mm satisfies
∥Y ∥NC:p,q ≤ 23−1/p ∥Y ∥CL:p,q .
2

(9)


In Theorem 4(b) of [4] (Theorem 1.9(ii) of [5]), they proved that on the single ray p = 2 < q, no
uniform reverse inequality holds across all dimensions: using m = 2n blocks of projections constructed
from Walsh signs and Lemma 6 of [4] (Lemma 4.1 of [5]), which states ∥Y ∥CL:2,q ≥ 2−1/2 Ψ2,q (Y ) for
Y ≥ 0, they obtained a lower growth bound of order (ln n)1/2 . Immediately following Theorem 4 of
[4] (Section 1, p. 6 of arXiv:0904.1710v2; Theorem 1.9 of [5]), they stated their open conjecture
verbatim:
“We conjecture that the norms are not equivalent for all 1 < p ≤ 2 and all q ≥ 1.”
In this paper, we completely settle the dimension-independent comparison of ∥ · ∥CL:p,q and
∥ · ∥NC:p,q at every point (p, q) ∈ [1, 2] × [1, ∞). Our main results are summarized in Theorems 1, 2,
and 3, Proposition 3, and Table 1.
Theorem 1 (Exact boundary behavior on q = p and p = 1). Let n, m ≥ 1 be integers.
(a) Diagonal q = p. For every p ∈ [1, 2] and every Y ∈ Mn ⊗ Mm ,
∥Y ∥CL:p,p = ∥Y ∥NC:p,p = ∥Y ∥p .
In particular, the two norms are identical on the diagonal q = p, refuting the literal “all q ≥ 1”
clause of King and Koldan’s conjecture at q = p.
(b) Left boundary p = 1. For every q ∈ [1, ∞) and every Y ∈ Mn ⊗ Mm ,
∥Y ∥CL:1,q ≤ ∥Y ∥NC:1,q ≤ 21−1/q ∥Y ∥CL:1,q .

(10)

For every positive semidefinite Y ∈ (Mn ⊗ Mm )+ ,
∥Y ∥CL:1,q = ∥Y ∥NC:1,q = ∥ Tr2 (Y )∥q .

(11)

Consequently, the lower constant 1 in (10) is sharp for all n, m ≥ 1. For n = 1, both
norms equal ∥Y ∥1 for all Y ∈ M1 ⊗ Mm . For all n ≥ 2 and m ≥ 1, the upper constant
21−1/q in (10) is sharp and is attained by Y = E12 ⊗ E11 , which satisfies ∥Y ∥NC:1,q = 1 and
∥Y ∥CL:1,q = 21/q−1 .
(c) Boundary monotonicity. Along both boundary rays q = p ∈ [1, 2] and p = 1, q ∈ [1, ∞),
the Carlen and Lieb norm Y 7→ ∥Y ∥CL:p,q is monotone on the positive semidefinite cone
(Mn ⊗ Mm )+ : 0 ≤ Y ≤ Z implies ∥Y ∥CL:p,q ≤ ∥Z∥CL:p,q .
The identity ∥Y ∥NC:1,q = ∥ Tr2 (Y )∥q for Y ≥ 0 in (11) already appears in Devetak, Junge,
King, and Ruskai [2] (eq. (3.20)); Theorem 1(b) supplies the matching Carlen and Lieb identity,
the general-matrix two-sided comparison (10), and the optimal matrix-unit witness E12 ⊗ E11 ,
improving the constant 23−1/p = 4 of King and Koldan’s (9) at p = 1 to the sharp value 21−1/q ∈ [1, 2).
Theorem 1(c), together with Proposition 3 in Section 3, completely characterizes positive-semidefinite
monotonicity of ∥ · ∥CL:p,q : for n, m ≥ 2, monotonicity holds if and only if p = 1 or q = p, clarifying
the boundary cases in Lemma 3 of [4] (Lemma 1.7 of [5]).
To resolve the entire interior and off-diagonal region 1 < p ≤ 2 with q ̸= p, we introduce a single
one-parameter family of rank-one bipartite pure states on Mn+1 ⊗ Mn+1 . For any integer n ≥ 1
and nonnegative weights λ0 , λ1 ≥ 0, define the unit vectors |0, 0⟩ = |0⟩ ⊗ |0⟩ and
n

1 X
|Φn ⟩ = √
|j⟩ ⊗ |j⟩ ∈ Cn+1 ⊗ Cn+1 ,
n
j=1

3

(12)


and set
|Ψn (λ0 , λ1 )⟩ =

p

λ0 |0, 0⟩ +

p
λ1 |Φn ⟩,

Yn (λ0 , λ1 ) = |Ψn (λ0 , λ1 )⟩⟨Ψn (λ0 , λ1 )|.

(13)

When λ0 + λ1 = 1, Yn (λ0 , λ1 ) is a rank-one pure state (orthogonal projection).
Theorem 2 (Complete polynomial inequivalence and exact growth exponent for the pure-state
family). Let 1 < p ≤ 2 and q ∈ [1, ∞) satisfy q ̸= p. Define r ∈ (1, ∞) by 1r = | p1 − 1q | and set
θ(p, q) =

p−1 1 1
p−1
=
−
> 0.
2 p q
2r

For each integer n ≥ 1, define the rank-one pure state Yn ∈ (Mn+1 ⊗ Mn+1 )+ by


Yn n−1/r , 1 − n−1/r , if 1 < p < q < ∞,
Yn =
Yn 1 − n−1/r , n−1/r , if 1 ≤ q < p ≤ 2.

(14)

(15)

Then for every integer n ≥ 1,
2−(1+1/q) nθ(p,q) ≤

∥Yn ∥CL:p,q
≤ Cp,q nθ(p,q) ,
∥Yn ∥NC:p,q

(16)

where Cp,q = 191/p when 1 < p < q < ∞, and Cp,q = 21/q 161/p when 1 ≤ q < p ≤ 2. In particular,
∥·∥CL:p,q and ∥·∥NC:p,q are inequivalent uniformly over all dimensions for every (p, q) ∈ (1, 2]×[1, ∞)
with q ̸= p, and θ(p, q) is the exact polynomial growth exponent of the exhibited family {Yn }.
Theorem 2 settles every previously open parameter pair (p, q) in both triangles 1 < p < q and
1 ≤ q < p ≤ 2, and simultaneously improves King and Koldan’s p = 2 < q result from a lower growth
bound of order (ln n)1/2 on Mn ⊗ M2n to polynomial growth Θp,q (n(1/2−1/q)/2 ) on Mn+1 ⊗ Mn+1 .
Note that the exponent θ(p, q) vanishes precisely on the two equivalence rays p = 1 and q = p.
Finally, we pair Theorem 2 with a global finite-dimensional upper bound and an explanation
of why King and Koldan’s p = 2 comparison (Lemma 6 of [4], Lemma 4.1 of [5]) admits no
dimension-independent extension to 1 < p < 2.
Theorem 3 (Global dimensional upper bound and obstruction to extending King and Koldan’s
p = 2 comparison).
(a) Global dimensional upper bound. For all 1 ≤ p ≤ 2, q ∈ [1, ∞), n, m ≥ 1, and
Y ∈ Mn ⊗ Mm ,
∥Y ∥CL:p,q ≤ n|1/p−1/q| ∥Y ∥NC:p,q ,
(17)
independently of the inside dimension m. Consequently, for all m ≥ n ≥ 2 and all (p, q) ∈
(1, 2] × [1, ∞) with q ̸= p, the optimal finite-dimensional ratio
Kp,q (n, m) :=

∥Y ∥CL:p,q
0̸=Y ∈Mn ⊗Mm ∥Y ∥NC:p,q
sup

satisfies 2−(1+1/q) (n − 1)θ(p,q) ≤ Kp,q (n, m) ≤ n|1/p−1/q| . Determining the globally optimal
dimensional exponent of Kp,q (n, m) within the interval [θ(p, q), |1/p − 1/q|] remains open.

4


Table 1: Complete classification of the comparison between ∥ · ∥CL:p,q and ∥ · ∥NC:p,q over the entire
domain (p, q) ∈ [1, 2] × [1, ∞) (with PSD monotonicity on (Mn ⊗ Mm )+ for n, m ≥ 2).
Regime in [1, 2] × [1, ∞)

Status

Quantitative relation

PSD monotonicity

q = p ∈ [1, 2]
p = 1, q ∈ (1, ∞)

Identical (Thm. 1(a))
Equivalent (Thm. 1(b))

∥Y ∥CL = ∥Y ∥NC = ∥Y ∥p
∥NC
1−1/q
1 ≤ ∥Y
∥Y ∥CL ≤ 2

Monotone (Thm. 1(c))
Monotone (= ∥ Tr2 Y ∥q )

1 < p ≤ 2, q ̸= p

Inequivalent (Thm. 2)

∥Yn ∥CL
θ(p,q)
∥Yn ∥NC ≍ n

Non-monotone (Prop. 3)

(b) Obstruction to uniform operator lower bounds for 1 < p < 2. For every 1 < p < 2, no
constant κp > 0 satisfies the operator inequality (Y + A)p + Ap ≥ κp Y p for all Y, A ∈ M+
2.
Explicitly, for P2 = |ψ⟩⟨ψ| with |ψ⟩ = (t−1/2 , (1 − t−1 )1/2 )T and A2 = diag(0, t) with t ≥ 2,

(P2 + A2 )p + Ap2 00
≤ 2tp−2 + t1−p −→ 0
(t → ∞).
(18)
(P2p )00
(c) Asymptotic obstruction to extending King and Koldan’s Lemma 6 for 1 < p < 2.
For every 1 < p < 2 and every q ∈ [1, ∞) \ {p}, the pure-state family Yn ∈ (Mn+1 ⊗ Mn+1 )+
of Theorem 2 satisfies
(p−1)(2−p)
∥Yn ∥CL:p,q
−
|1/p−1/q|
2p
≤ Cp,q n
−→ 0
Ψp,q (Yn )

(n → ∞),

(19)

with the same constant Cp,q as in Theorem 2. In particular, no constant cp,q > 0 independent
of the dimensions (n, m) satisfies ∥Y ∥CL:p,q ≥ cp,q Ψp,q (Y ) for all Y ∈ (Mn ⊗ Mm )+ when
1 < p < 2 and q ̸= p.

2

Boundary Rays: Proof of Theorem 1

We begin with a short, self-contained proof of McCarthy’s superadditivity inequality [6] needed in
part (b).
Lemma 1 (Trace superadditivity for q ≥ 1). For all U, V ∈ M+
n and every q ∈ [1, ∞),

Tr (U + V )q ≥ Tr(U q ) + Tr(V q ).
Proof. By continuity we may assume S := U +V > 0. Set A = S −1/2 U S −1/2 and B = S −1/2 V S −1/2 ,
1/2
1/2
so that A, B ≥ 0 and A + B = In , hence 0 ≤ A, B ≤ In . Because U = S 1/2 AS 1/2 and
P A SA
q
1/2
1/2
q
1/2
1/2
have the P
same nonzero eigenvalues, Tr(U ) = Tr((A SA ) ). Let A SA
= j µj |uj ⟩⟨uj |
and S = k λk |vk ⟩⟨vk | be spectral decompositions with orthonormal bases {uj } and {vk }. For each
j, put wj = A1/2 uj and pjk = |⟨vk |wj ⟩|2 . If wj = 0, then µj = 0 and µqj = 0 = ⟨uj |A1/2 S q A1/2 |uj ⟩.
P
If wj ̸= 0, then 0 < k pjk = ∥wj ∥22 = ⟨uj |A|uj ⟩ ≤ 1, so by Hölder’s inequality for q ≥ 1,
µqj =

X
k

pjk λk

q

≤

X
k

pjk

q−1 X

pjk λqk ≤

k

X

pjk λqk = ⟨uj |A1/2 S q A1/2 |uj ⟩.

k

Summing over j gives Tr(U q ) ≤ Tr(A1/2 S q A1/2 ) = Tr(AS q ). Identically, Tr(V q ) ≤ Tr(BS q ). Adding
the two bounds and using A + B = In yields Tr(U q ) + Tr(V q ) ≤ Tr((A + B)S q ) = Tr(S q ).
5


Next, we record a general block-symmetrization identity for ∥Y ∥CL:p,q that holds for all 1 ≤ p ≤ 2
and q ≥ 1 and yields an exact semidefinite formulation at p = 1.
Lemma 2 (Block-symmetrized representation of ∥Y ∥CL:p,q ). For every 1 ≤ p ≤ 2, q ∈ [1, ∞), and
Y ∈ Mn ⊗ Mm ,


1
P Y
P Y
+
: P, Q ∈ (Mn ⊗ Mm ) ,
≥0 .
(20)
∥Y ∥CL:p,q = inf Ψp,q
Y∗ Q
Y∗ Q
2
In particular, at p = 1,


1
P Y
inf ∥ Tr2 (P + Q)∥q : P, Q ∈ (Mn ⊗ Mm )+ ,
≥
0
.
(21)
Y∗ Q
2


0 Y
Proof. Let X =
and let U = Inm ⊗ σz = diag(Inm , −Inm ), which is a local unitary on
Y∗ 0
the inside space Mm ⊗ M2 . Observe that U XU ∗ = −X. Suppose A, B ∈ (Mn ⊗ Mm ⊗ M2 )+
satisfy B − A = X. Then U AU ∗ − U BU ∗ = −U XU ∗ = X. Defining B̃ = 12 (B + U AU ∗ ) ≥ 0 and
Ã = 12 (A + U BU ∗ ) ≥ 0, we have B̃ − Ã = X and Ã = U B̃U ∗ . By convexity and local-unitary
invariance of Ψp,q ,
∥Y ∥CL:1,q =

Ψp,q (B̃) + Ψp,q (Ã) = 2Ψp,q (B̃) ≤ Ψp,q (B) + Ψp,q (U AU ∗ ) = Ψp,q (B) + Ψp,q (A).
∗
Thus
the infimum in (3) may be restricted
to


 pairs (A, B) satisfying A = U BU . Writing B =
P1 Z
0
2Z
≥ 0 gives B − U BU ∗ =
, so B − A = X holds if and only if Z = 12 Y . Setting
∗
∗
Z Q1
2Z
0


P Y
1
P = 2P1 ≥ 0 and Q = 2Q1 ≥ 0 gives B = 2
and 12 (Ψp,q (B) + Ψp,q (A)) = Ψp,q (B) =
Y∗ Q


P Y
1
2 Ψp,q Y ∗ Q by positive homogeneity of Ψp,q . This proves (20). At p = 1, tracing out Mm ⊗ M2


P Y
sends
to Tr2 (P + Q), giving (21).
Y∗ Q

Proof of Theorem 1. Part (a). That ∥Y ∥NC:p,p = ∥Y ∥p is Lemma 1(e) of [4] (Lemma 1.4(e) of [5]).
For ∥ 
· ∥CL:p,p ,observe from (1) that Ψp,p (M ) = (Tr1 Tr2 M p )1/p = ∥M ∥p for every M ≥ 0. Set
0 Y
X =
and let X = X+ − X− be its Jordan decomposition into positive and negative
Y∗ 0
parts, with orthogonal spectral projections P± onto the positive and negative eigenspaces of X.
Since the nonzero eigenvalues of X are ±σj (Y ) where σj (Y ) are the singular values of Y , we
have ∥X+ ∥p = ∥X− ∥p = ∥Y ∥p . Choosing B = X+ and A = X− in (3) yields ∥Y ∥CL:p,p ≤
1
2 (∥X+ ∥p + ∥X− ∥p ) = ∥Y ∥p . Conversely, for any A, B ≥ 0 with B − A = X, we have 0 ≤ X+ =
P+ XP+ = P+ BP+ − P+ AP+ ≤ P+ BP+ and 0 ≤ X− = P− (−X)P− ≤ P− AP− . By Weyl’s
eigenvalue monotonicity and the contractivity of orthogonal pinching in the Schatten p-norm,
∥B∥p + ∥A∥p ≥ ∥P+ BP+ ∥p + ∥P− AP− ∥p ≥ ∥X+ ∥p + ∥X− ∥p = 2∥Y ∥p .
Dividing by 2 and taking the infimum yields ∥Y ∥CL:p,p ≥ ∥Y ∥p , proving part (a).
Part (b). If Y = 0 then (10) is trivial, so assume Y ̸= 0. Let q ′ ∈ (1, ∞] satisfy 1q + q1′ = 1; at
p = 1, equation (4) gives 1r = 1 − 1q = q1′ , so r = q ′ .

6


To prove ∥Y ∥CL:1,q ≤ ∥Y ∥NC:1,q , fix any δ > 0, define Mδ := δ −1 (1 + δ)∥Y ∥∞ + 1, and consider
the two nonempty compact convex sets


P Y
+
+
Kδ := (P, Q) ∈ (Mn ⊗ Mm ) × (Mn ⊗ Mm ) :
≥ 0, P ≤ Mδ I, Q ≤ Mδ I
Y∗ Q
′
and W := {W ∈ M+
n : ∥W ∥q ′ ≤ 1} (note that when q = 1, q = ∞ and W = {0 ≤ W ≤ In } is still
compact and convex; also (Mδ I, Mδ I) ∈ Kδ since Mδ > ∥Y ∥∞ ). By (21), Schatten duality, and
von Neumann’s minimax theorem for the continuous bilinear functional ((P, Q), W ) 7→ Tr((W ⊗
Im )(P + Q)) on Kδ × W,


1
1
min ∥ Tr2 (P + Q)∥q =
min max Tr (W ⊗ Im )(P + Q)
2 (P,Q)∈Kδ
2 (P,Q)∈Kδ W ∈W

1
= max min Tr (W ⊗ Im )(P + Q) .
2 W ∈W (P,Q)∈Kδ

∥Y ∥CL:1,q ≤

1/2

Fix any W ∈ W and put Wδ = W + δIn > 0. Set T = (Wδ

(22)

1/2

⊗ Im )Y (Wδ

⊗ Im ) andlet

|T ∗ | T
T = U |T | be its polar decomposition with unitary U on Cnm , so |T ∗ | = U |T |U ∗ and
=
T ∗ |T |
 

U
−1/2
−1/2
−1/2
|T | U ∗ I ≥ 0. Conjugating by diag(Wδ
⊗ Im , Wδ
⊗ Im ) produces Pδ = (Wδ
⊗
I


Pδ Y
−1/2
−1/2
−1/2
Im )|T ∗ |(Wδ
⊗ Im ) ≥ 0 and Qδ = (Wδ
⊗ Im )|T |(Wδ
⊗ Im ) ≥ 0 such that
≥ 0.
Y ∗ Qδ
Since Wδ ≥ δIn and ∥Wδ ∥∞ ≤ ∥W ∥q′ + δ ≤ 1 + δ, we have ∥Pδ ∥∞ , ∥Qδ ∥∞ ≤ δ −1 ∥T ∥∞ ≤
δ −1 (1 + δ)∥Y ∥∞ < Mδ , so (Pδ , Qδ ) ∈ Kδ . Furthermore, since 0 ≤ W ≤ Wδ ,
 1
 1

1
Tr (W ⊗ Im )(Pδ + Qδ ) ≤ Tr (Wδ ⊗ Im )(Pδ + Qδ ) = Tr |T ∗ | + Tr |T | = ∥T ∥1
2
2
2
1/2 2
′
≤ ∥Wδ ∥2q′ ∥Y ∥NC:1,q = ∥Wδ ∥q ∥Y ∥NC:1,q ≤ (1 + δ∥In ∥q′ )∥Y ∥NC:1,q .
Substituting this uniform bound into (22) and letting δ ↓ 0 yields ∥Y ∥CL:1,q ≤ ∥Y ∥NC:1,q .
the reverse bound ∥Y ∥NC:1,q ≤ 21−1/q ∥Y ∥CL:1,q , let P, Q ∈ (Mn ⊗ Mm )+ satisfy
 To prove

P Y
≥ 0, and let A, B ∈ M+
n satisfy ∥A∥2q ′ = ∥B∥2q ′ = 1. Conjugating by diag(A⊗Im , B⊗Im )
Y∗ Q


P̃ Ỹ
gives
≥ 0, where P̃ = (A ⊗ Im )P (A ⊗ Im ), Q̃ = (B ⊗ Im )Q(B ⊗ Im ), and Ỹ =
Ỹ ∗ Q̃
(A ⊗ Im )Y (B ⊗ Im ). Let Ỹ = U |Ỹ | be its polar decomposition with unitary U . Then

 
 P̃ Ỹ
U
∗
U −I
= U ∗ P̃ U + Q̃ − 2|Ỹ | ≥ 0.
∗
−I
Ỹ
Q̃
Taking the trace and applying Schatten Hölder’s inequality (using ∥A2 ∥q′ = ∥A∥22q′ = 1 and
∥B 2 ∥q′ = ∥B∥22q′ = 1), followed by Hölder’s inequality on R2 and Lemma 1, we obtain
 1

1
Tr1 (A2 Tr2 P ) + Tr1 (B 2 Tr2 Q) ≤ ∥ Tr2 P ∥q + ∥ Tr2 Q∥q
2
2

1 1−1/q
1
1/q
≤ ·2
∥ Tr2 P ∥qq + ∥ Tr2 Q∥qq
≤ 21−1/q · ∥ Tr2 (P + Q)∥q .
2
2

∥Ỹ ∥1 ≤

Taking the supremum over A, B ≥ 0 with ∥A∥2q′ = ∥B∥2q′ = 1 (which suffices by Remark 1 of [4],
Remark 1.1 of [5]) and the infimum over feasible (P, Q) in (21) proves ∥Y ∥NC:1,q ≤ 21−1/q ∥Y ∥CL:1,q .
7


For Y ∈ (Mn ⊗ Mm )+ , equation (8) gives ∥Y ∥CL:1,q = inf A≥0 ∥ Tr2 (Y + 2A)∥q = ∥ Tr2 (Y )∥q
(attained at A = 0 by Weyl monotonicity). For ∥Y ∥NC:1,q , when q = 1 part (a) directly gives
∥Y ∥NC:1,1 = ∥Y ∥1 = Tr(Y ) = ∥ Tr2 (Y )∥1 ; when q > 1, we have q ′ ∈ (1, ∞) and (7) gives


′
′
∥Y ∥NC:1,q =
sup
Tr (C 1/q ⊗ Im )Y =
sup
Tr1 C 1/q Tr2 (Y ) = ∥ Tr2 (Y )∥q ,
C≥0, Tr C=1

C≥0, Tr C=1

establishing (11) and sharpness of the lower constant 1. When n = 1, Tr1 is trivial and both norms
equal ∥Y ∥1 . When n ≥ 2 and m ≥ 1, consider Y = E12 ⊗ E11 = |0⟩⟨1| ⊗ |0⟩⟨0|. By Lemma 1(d)
of [4] (Lemma 1.4(d) of [5]), ∥Y ∥NC:1,q =
q ∥E11 ∥1 = 1. On the other hand, choosing
 ∥E12 ∥
P Y
P = E11 ⊗ E11 and Q = E22 ⊗ E11 gives
= (|0, 0, 0⟩ + |1, 0, 1⟩)(⟨0, 0, 0| + ⟨1, 0, 1|) ≥ 0
Y∗ Q


P Y
≥ 0,
and 12 ∥ Tr2 (P + Q)∥q = 12 ∥E11 + E22 ∥q = 21/q−1 . Conversely, for any P, Q ≥ 0 with
Y∗ Q


p00 1
≥ 0, where p00 = ⟨0, 0|P |0, 0⟩ and
the 2 × 2 principal submatrix on {|0, 0, 0⟩, |1, 0, 1⟩} is
1 q11
q11 = ⟨1, 0|Q|1, 0⟩, forcing p00 q11 ≥ 1. Because (Tr2 (P + Q))00 ≥ p00 and (Tr2 (P + Q))11 ≥ q11 ,
pinching onto the diagonal in Mn (which contracts ∥ · ∥q for q ≥ 1) and the AM-GM inequality yield
q
∥ Tr2 (P + Q)∥qq ≥ pq00 + q11
≥ 2(p00 q11 )q/2 ≥ 2.

Hence ∥Y ∥CL:1,q = 21/q−1 and ∥Y ∥NC:1,q /∥Y ∥CL:1,q = 21−1/q , proving sharpness.
Part (c). If 0 ≤ Y ≤ Z, then at q = p we have ∥Y ∥p ≤ ∥Z∥p by Weyl’s eigenvalue monotonicity,
and at p = 1 we have 0 ≤ Tr2 (Y ) ≤ Tr2 (Z), whence ∥ Tr2 (Y )∥q ≤ ∥ Tr2 (Z)∥q .

3

Pure-State Pisier Norms, Symmetry Reduction, Zero-Padding,
and Non-Monotonicity

We now develop the structural ingredients behind Theorems 2 and 3 and complete the positivesemidefinite monotonicity classification.
Proposition 1 (Exact Pisier norm of every bipartite pure state). Let Y = |Ψ⟩⟨Ψ| ∈ (Mn ⊗ Mm )+
be any rank-at-most-one positive semidefinite matrix with reduced matrix D = Tr2 (Y ) ∈ M+
n . For
all 1 ≤ p, q < ∞ with 1r = | p1 − 1q |,

1−1/r

∥D∥r/(r−1) = Tr(Dr/(r−1) )
, if p < q,



∥Y ∥NC:p,q = Tr(D),
(23)
if p = q,




∥D∥
r/(r+1) ) 1+1/r , if q < p,
r/(r+1) = Tr(D
where Ds for s > 0 is evaluated on supp(D) with 0s = 0.
Proof. If Y = 0 then D = 0 and all expressions equal 0; assume Y ̸= 0. When p = q, ∥Y ∥NC:p,p =
∥Y ∥p = Tr(Y ) = Tr(D).
r
Case 1 ≤ p < q < ∞. Here 1r = p1 − 1q ∈ (0, 1), so r ∈ (1, ∞) and r′ = r−1
∈ (1, ∞).
+
1/(2r)
1/(2r)
For any C ∈ Mn with Tr C = 1, the matrix (C
⊗ Im )|Ψ⟩⟨Ψ|(C
⊗ Im ) = |v⟩⟨v| (with
|v⟩ = (C 1/(2r) ⊗ Im )|Ψ⟩) is positive semidefinite of rank at most one, so its Schatten p-norm equals
its trace:
∥(C 1/(2r) ⊗ Im )Y (C 1/(2r) ⊗ Im )∥p = ⟨v|v⟩ = ⟨Ψ|(C 1/r ⊗ Im )|Ψ⟩ = Tr1 (C 1/r D).
8


As C ranges over {C ≥ 0 : Tr C = 1}, X = C 1/r ranges over {X ≥ 0 : ∥X∥r = 1}. By (7) and
Schatten Hölder duality on Mn , ∥Y ∥NC:p,q = supX≥0, ∥X∥r =1 Tr1 (XD) = ∥D∥r′ .
Case 1 ≤ q < p < ∞. Here 1r = 1q − p1 ∈ (0, 1), so r ∈ (1, ∞). Let PD be the orthogonal
projection onto supp(D) and write D−α for the Moore and Penrose pseudoinverse power on supp(D)
1
(note that (PD ⊗ Im )|Ψ⟩ = |Ψ⟩ by the Schmidt decomposition). Put α = 2(r+1)
, A = Dα ∈ M+
n , and
Z = |Ψ̃⟩⟨Ψ̃| where |Ψ̃⟩ = (D−α ⊗ Im )|Ψ⟩. Then (A ⊗ Im )Z(A ⊗ Im ) = (PD ⊗ Im )Y (PD ⊗ Im ) = Y .
r
r
Because 2rα = r+1
and 1 − 2α = r+1
, we have ∥A∥22r = (Tr Dr/(r+1) )1/r and ∥Z∥p = Tr(Z) =
Tr1 (D−2α D) = Tr(Dr/(r+1) ). Hence (6) gives
1+1/r
∥Y ∥NC:p,q ≤ ∥A∥22r ∥Z∥p = Tr Dr/(r+1)
= ∥D∥r/(r+1) .
p
q
For the matching lower bound, let p′ = p−1
∈ (1, ∞) and q ′ = q−1
∈ (p′ , ∞] be the conjugate
exponents; note that p1′ − q1′ = 1q − p1 = 1r (including q = 1, where q ′ = ∞ and r = p′ ). Define the
1
rank-one matrix W = |Φ⟩⟨Φ| with |Φ⟩ = (D−β ⊗ Im )|Ψ⟩, where β = r+1
. Then Tr2 (W ) = D1−2β =
r
D(r−1)/(r+1) , and since p′ < q ′ (with r′ = r−1
∈ (1, ∞)), the p < q argument above (which holds
′
′
1/(2r)
1/(2p
)
verbatim at q = ∞ since C
=C
still satisfies 1r = p1′ ∈ (0, 1)) yields

∥W ∥NC:p′ ,q′ = ∥ Tr2 (W )∥r/(r−1) =

Tr Dr/(r+1)

(r−1)/r

.

Meanwhile, Tr(Y W ) = |⟨Ψ|Φ⟩|2 = (Tr1 (D1−β ))2 = (Tr Dr/(r+1) )2 . By Hölder duality for ∥ · ∥NC
(Lemma 1(b) of [4]; Lemma 1.4(b) of [5]),
∥Y ∥NC:p,q ≥

Tr(Y W )
=
∥W ∥NC:p′ ,q′

Tr Dr/(r+1)

2−(r−1)/r

= ∥D∥r/(r+1) .

Proposition 2 (Exact U (1) × U (n) symmetry reduction). Let n ≥ 1, 1 ≤ p ≤ 2, q ∈ [1, ∞), and
+ be the rank-at-most-one positive semidefinite matrix
λ0 , λ1 ≥ 0. Let Yn (λ0 , λ1 ) ∈ (M
n+1 ) 
 n+1 ⊗ M√
λ0 λ1
λ
defined by (13), and set Pλ = √ 0
∈ M+
2 . Then
λ0 λ1
λ1
∥Yn (λ0 , λ1 )∥CL:p,q =

inf

A2 ∈S2+


q/p 1/q

q/p

S00 + n1−q/p S11

,

S := (Pλ + A2 )p + Ap2 ,

(24)

where S2+ denotes the cone of real symmetric 2 × 2 positive semidefinite matrices.
Proof. Write Y = Yn (λ0 , λ1 ). Consider the compact Lie group G = {diag(eiϕ , U ) : ϕ ∈ R, U ∈
U (n)} ∼
= U (1) × U (n) ⊂ U (n + 1), acting on Cn+1 ⊗ Cn+1 by the local unitary representation
W (g) = g ⊗ ḡ, where ḡ is the entrywise complex conjugate of g in the computational basis
{|0⟩, |1⟩, . . . , |n⟩}. For every g = diag(eiϕ , U ) ∈ G,
W (g)|0, 0⟩ = eiϕ |0⟩ ⊗ e−iϕ |0⟩ = |0, 0⟩,

n
1 X
W (g)|Φn ⟩ = √
Ukj Ulj |k, l⟩ = |Φn ⟩,
n
j,k,l=1

since U U ∗ = In . Thus W (g)Y W (g)∗ = Y for all g ∈ G.
R
For any A ∈ (Mn+1 ⊗ Mn+1 )+ , define the Haar average Ā = G W (g)AW (g)∗ dµ(g) ≥ 0.
Because M 7→ Ψp,q (M ) is continuous, convex (Theorem 1.1 of [1]), and invariant under local
unitaries g ⊗ ḡ ⊗ I2 , Jensen’s inequality gives


Z
Y + Ā 0
Y + W (g)AW (g)∗
0
Y +A 0
Ψp,q
≤
Ψp,q
dµ(g) = Ψp,q
.
0
Ā
0
W (g)AW (g)∗
0
A
G
9


Hence the infimum in (8) may be restricted to A ≥ 0 in the commutant W (G)′ .
Decompose Cn+1 = C|0⟩ ⊕ V , where V = span{|1⟩, . . . , |n⟩}. Under W (G), Cn+1 ⊗ Cn+1 splits
orthogonally into G-invariant subspaces
Cn+1 ⊗ Cn+1 = H2 ⊕ H01 ⊕ H10 ⊕ Htl ,
where H2 = span{|0, 0⟩, |Φn ⟩} carries two copies of the trivial representation, H01 = C|0⟩ ⊗ V is
irreducible with U (1)-weight +1, H10 = V ⊗ C|0⟩ is irreducible with U (1)-weight −1, and Htl =
(V ⊗V )∩|Φn ⟩⊥ (which is {0} when n = 1 and isomorphic to the irreducible adjoint representation on
traceless matrices in End(V ) with U (1)-weight 0 when n ≥ 2). Because the four isotypic components
are pairwise inequivalent, Schur’s lemma implies that every A ∈ W (G)′ ∩ (Mn+1 ⊗ Mn+1 )+ has
the block-diagonal form
A = A2 ⊕ αIH01 ⊕ βIH10 ⊕ γIHtl ,
with A2 ∈ M+
2 acting on H2 in the orthonormal basis {|0, 0⟩, |Φn ⟩} and α, β, γ ≥ 0 (with γ = 0
if n = 1). Since Y is supported inside H2 with matrix representation Pλ , the operator Sfull =
(Y + A)p + Ap splits across the same orthogonal blocks:
Sfull = S ⊕ (2αp )IH01 ⊕ (2β p )IH10 ⊕ (2γ p )IHtl ,

S = (Pλ + A2 )p + Ap2 .

We P
compute Tr2 of each block explicitly. For H2 , Tr2 (|0, 0⟩⟨0, 0|)
Pn = |0⟩⟨0|, Tr2 (|0, 0⟩⟨Φn |) =
n
1
√1
|0⟩⟨j|⟨j|0⟩
⟩⟨Φ
|)
=
0,
and
Tr
(|Φ
=
P
,
where
P
=
n
n
2
V
j=1
j=1 |j⟩⟨j|. For the remaining
n V
n
blocks, Tr2 (IH01 ) = n|0⟩⟨0|, Tr2 (IH10 ) = PV , and Tr2 (IHtl ) = Tr2 (PV ⊗ PV − |Φn ⟩⟨Φn |) = (n − n1 )PV .
Consequently, Tr2 (Sfull ) is diagonal in the basis {|0⟩, . . . , |n⟩} with entries

S11
1 p
d0 = S00 + 2nαp ,
d1 = · · · = dn =
+ 2β p + 2 n −
γ .
n
n
Because x 7→ xq/p is strictly increasing on [0, ∞) for all p, q > 0, setting α = β = γ = 0
q/p
q/p
minimizes Tr1 ((Tr2 Sfull )q/p ) = d0 + nd1 . Finally, since Pλ is real symmetric, replacing A2 by
+
1
2 (A2 + A2 ) ∈ S2 cannot increase the objective by convexity and complex-conjugation invariance of
Ψp,q . This establishes (24).
Lemma 3 (Isometric zero-padding for ∥ · ∥CL:p,q ). Let 1 ≤ p ≤ 2, q ∈ [1, ∞), 1 ≤ n0 ≤ n, and
1 ≤ m0 ≤ m. Decompose Cn = H1 ⊕ H1⊥ (dim H1 = n0 ) and Cm = H2 ⊕ H2⊥ (dim H2 = m0 ). For
any Y ∈ (Mn0 ⊗ Mm0 )+ , let Yb ∈ (Mn ⊗ Mm )+ denote its zero-extension supported on H1 ⊗ H2 .
Then
∥Yb ∥CL:p,q = ∥Y ∥CL:p,q .
Proof. Extending any feasible A0 ∈ (Mn0 ⊗ Mm0 )+ by zero in (8) gives ∥Yb ∥CL:p,q ≤ ∥Y ∥CL:p,q .
Conversely, let A ∈ (Mn ⊗ Mm )+ be arbitrary. Define the two commuting local unitaries


J1 = IH1 ⊕ (−IH⊥ ) ⊗ Im ,
J2 = In ⊗ IH2 ⊕ (−IH⊥ ) ,
2

1

both of which satisfy Jk Yb Jk∗ = Yb . The four subspaces H1 ⊗ H2 , H1 ⊗ H2⊥ , H1⊥ ⊗ H2 , and
H1⊥ ⊗ H2⊥ carry the four distinct character pairs (+1, +1), (+1, −1), (−1, +1), and (−1, −1) of
(J1 , J2 ), so averaging A over the four-element group {I, J1 , J2 , J1 J2 } yields a block-diagonal matrix
Ā = A11 ⊕ A12 ⊕ A21 ⊕ A22 ≥ 0 across these four blocks. By convexity and local-unitary invariance
of Ψp,q , replacing A by Ā cannot increase the objective in (8). Computing the partial trace over
Cm = H2 ⊕ H2⊥ yields the block-diagonal matrix on H1 ⊕ H1⊥ :
 

 

Tr2 (Yb + Ā)p + Āp = TrH2 (Y + A11 )p + Ap11 + 2 TrH⊥ (Ap12 ) ⊕ 2 TrH2 (Ap21 ) + 2 TrH⊥ (Ap22 ) .
2

10

2


Since 2 TrH⊥ (Ap12 ) ≥ 0, the second direct summand is positive semidefinite, and x 7→ xq/p is
2
increasing on [0, ∞) for all q/p > 0, Weyl’s eigenvalue monotonicity implies


 1/p
Yb + Ā 0
Ψp,q
≥ TrH2 (Y + A11 )p + Ap11
≥ ∥Y ∥CL:p,q .
0
Ā
q/p
Taking the infimum over A ≥ 0 proves ∥Yb ∥CL:p,q ≥ ∥Y ∥CL:p,q .
Proposition 3 (Strict-interior non-monotonicity on the positive semidefinite cone). For every
1 < p ≤ 2, every q ∈ [1, ∞)\{p}, and all integers n, m ≥ 2, the Carlen and Lieb norm Y 7→ ∥Y ∥CL:p,q
is not monotone on (Mn ⊗ Mm )+ .
Proof. By Lemma 3, it suffices to construct 0 ≤ Y ≤ Z in (M2 ⊗ M2 )+ with ∥Y ∥CL:p,q > ∥Z∥CL:p,q .
Fix a ∈ (0, 1) with a ̸= 12 (for example a = 14 ), set Y = Y√
M2 )+ via (13), and
1 (a, 1 − a) ∈ (M2 ⊗ √
√
√
+
let P = uuT ∈ S2 with orthonormal vectors u = ( a, 1 − a)T and z = ( 1 − a, − a)T . By
Proposition 2 with n = 1,
∥Y ∥qCL:p,q =

inf g(A2 ),

A2 ∈S2+

g(A2 ) :=

((P + A2 )p + Ap2 )00

q/p

+ ((P + A2 )p + Ap2 )11

q/p

.

Note that g(0) = aq/p + (1 − a)q/p = Ψp,q (Y )q . For b ∈ R and t > 0, set H = (u − bz)(u − bz)T ∈ S2+
p = O(tp ) = o(t) as t ↓ 0. In the orthonormal basis {u, z}, we
and A2 = tH. Since
 p > 1, (tH)

1 + t −bt
have P + tH =
, whose trace is 1 + (1 + b2 )t and determinant is b2 t. Hence its
−bt b2 t
eigenvalues satisfy λ2 (t) = b2 t + O(t2 ) (so λ2 (t)p = O(tp ) = o(t)) and λ1 (t) = 1 + t + O(t2 ) (so
λ1 (t)p = 1 + pt + O(t2 )), and its top unit eigenvector is v(t) = u − btz + O(t2 ). Therefore

(P + tH)p + (tH)p = P + t pP − b(uz T + zuT ) + o(t)
(t ↓ 0).
p
p
Using (uz T + zuT )00 = 2 a(1 − a) and (uz T + zuT )11 = −2 a(1 − a) and differentiating x 7→ xq/p
at the strictly positive values a and 1 − a yields
 2bq p

d
g(tH)
= q aq/p + (1 − a)q/p −
a(1 − a) aq/p−1 − (1 − a)q/p−1 .
dt
p
t=0+
Because 0 < a < 1, a ̸= 12 , and q ̸= p, the coefficient of b is strictly nonzero. Choosing b ∈ R of the
appropriate sign and sufficiently large magnitude makes this right derivative strictly negative, so for
sufficiently small t > 0, ∥Y ∥qCL:p,q ≤ g(tH) < g(0) = Ψp,q (Y )q .
Finally, g is continuous on S2+ and coercive: since Tr((P + A2 )p + Ap2 ) ≥ ∥A2 ∥p∞ , we have
max(S00 , S11 ) ≥ 12 ∥A2 ∥p∞ and thus g(A2 ) ≥ 2−q/p ∥A2 ∥q∞ → ∞ as ∥A2 ∥∞ → ∞. Hence g attains
its minimum at some A∗ ∈ S2+ , which must be nonzero because g(A∗ ) < g(0). Then Tr(Ap∗ ) =
b∗ ∈ (M2 ⊗ M2 )+
(Ap∗ )00 + (Ap∗ )11 > 0, so at least one diagonal entry of Ap∗ is strictly positive. Let A
b∗ ≥ Y ≥ 0. By strict
be the lift of A∗ supported on H2 = span{|0, 0⟩, |Φ1 ⟩}, and set Z = Y + A
q/p
monotonicity of x 7→ x
on [0, ∞) (for all q/p > 0) and (8) with A = 0,
∥Y ∥qCL:p,q = g(A∗ ) >

((P + A∗ )p )00

q/p

+ ((P + A∗ )p )11

q/p

= Ψp,q (Z)q ≥ ∥Z∥qCL:p,q .

Lemma 4 (Operator power-quadratic lower bound). Let 1 ≤ p ≤ 2 and let Y, A ∈ M+
d with
R := ∥Y + A∥∞ > 0. Then
1
(Y + A)p + Ap ≥ Rp−2 Y 2 .
(25)
2
11


Proof. Because 0 ≤ A ≤ Y +A ≤ RId and p−2 ≤ 0, every eigenvalue t ∈ [0, R] of Y +A or A satisfies
tp = t2 tp−2 ≥ Rp−2 t2 (with 0p = 0 = Rp−2 · 02 ). By the spectral theorem, (Y + A)p ≥ Rp−2 (Y + A)2
and Ap ≥ Rp−2 A2 . Adding these two operator inequalities and applying the exact algebraic identity
1 2 1
1
Y + (Y + 2A)2 ≥ Y 2
2
2
2

yields (Y + A)p + Ap ≥ Rp−2 (Y + A)2 + A2 ≥ 12 Rp−2 Y 2 .
(Y + A)2 + A2 =

4

Complete Inequivalence and Sharp Asymptotics: Proofs of Theorems 2 and 3

Proof of Theorem 2. Fix 1 < p ≤ 2, q ∈ [1, ∞) \ {p}, and an integer n ≥ 1. Write 1r = | p1 − 1q | ∈ (0, 1)
−1/r = 1, so Y is a product projection (|0⟩⟨0|⊗|0⟩⟨0|
and θ = θ(p, q) = p−1
1
2r > 0. For n = 1, we have n
for p < q, |1⟩⟨1| ⊗ |1⟩⟨1| for q < p), giving ∥Y1 ∥CL:p,q = ∥Y1 ∥NC:p,q = 1, which satisfies (16) since
2−(1+1/q) < 1 < Cp,q . Let Pλ ∈ S2+ denote the 2 × 2 compressed matrix of Yn in Proposition 2; since
λ0 + λ1 = 1, Pλ is a rank-one orthogonal projection (Pλ2 = Pλ ) for every n ≥ 1.

Step 1: Lower bound via Lemma 4 and weighted geometric mean. Let A2 ∈ S2+ be
arbitrary, put S = (Pλ + A2 )p + Ap2 , R = ∥Pλ + A2 ∥∞ ≥ ∥Pλ ∥∞ = 1, and

q/p p/q
q/p
q/p 1/q
q/p
F (A2 ) := S00 + n1−q/p S11
,
so
F (A2 )p = S00 + np/q−1 S11
.
Because S00 , S11 ≥ 0, we always have F (A2 )p ≥ S00 and F (A2 )p ≥ np/q−1 S11 . Moreover,

S00 + S11 = Tr(S) = Tr (Pλ + A2 )p + Tr(Ap2 ) ≥ ∥Pλ + A2 ∥p∞ = Rp ,
so max(S00 , S11 ) ≥ 12 Rp . By Lemma 4 and Pλ2 = Pλ , we also have S ≥ 12 Rp−2 Pλ , hence S00 ≥
1 p−2
(Pλ )00 and S11 ≥ 12 Rp−2 (Pλ )11 .
2R
Subcase 1a: Upper triangle 1 < p < q < ∞. Here c := n−1/r , (Pλ )00 = c, and np/q−1 = n−p/r ≤ 1.
Thus
1
1
F (A2 )p ≥ S00 ≥ c Rp−2
and
F (A2 )p ≥ n−p/r max(S00 , S11 ) ≥ n−p/r Rp .
2
2
p
2−p
p
Raise the first bound to p2 ∈ (0, 1] and the second to 2−p
2 ∈ [0, 1) (note 2 + 2 = 1 and 2 (p − 2) +
2−p
2 p = 0, so R cancels identically):

F (A2 )p ≥

p(2−p)
p
1 p/2 −p(2−p)/(2r)
1
1
c n
= n− 2r − 2r = np(θ−1/r) .
2
2
2

Taking the 1/p-th root and the infimum over A2 ∈ S2+ via Proposition 2 yields
∥Yn ∥CL:p,q ≥ 2−1/p nθ−1/r .

(26)

1−c
r
′
′
′
On the other hand, D = Tr2 (Yn ) = diag(c, 1−c
n , . . . , n ). With r = r−1 , observe that 1−r = −r /r,
so
 1 − c r ′
′
′
′
′
′
Tr(Dr ) = cr + n
= n−r /r 1 + (1 − c)r ≤ 2n−r /r .
n
′
By Proposition 1, ∥Yn ∥NC:p,q = ∥D∥r′ ≤ 21/r n−1/r = 21−1/p+1/q n−1/r . Dividing (26) by this bound
gives

∥Yn ∥CL:p,q
− 1 − 1− p1 + 1q
≥ 2 p
nθ = 2−(1+1/q) nθ .
∥Yn ∥NC:p,q

12


Subcase 1b: Lower triangle 1 ≤ q < p ≤ 2. Here ϵ := n−1/r , (Pλ )11 = ϵ, and np/q−1 = np/r ≥ 1.
Thus
F (A2 )p ≥ np/r S11 ≥

1 p/r p−2
n ϵR
2

F (A2 )p ≥ max(S00 , S11 ) ≥

and

1 p
R .
2

Raising the first bound to p2 and the second to 2−p
2 again eliminates R:
F (A2 )p ≥

1
1 p/r −1/r p/2
1 p(p−1)
n n
= n 2r = npθ .
2
2
2

Taking the 1/p-th root and the infimum over A2 ∈ S2+ via Proposition 2 gives
∥Yn ∥CL:p,q ≥ 2−1/p nθ .

(27)

r
For the Pisier norm, D = Tr2 (Yn ) = diag(1 − ϵ, nϵ , . . . , nϵ ). With s = r+1
, note that n( nϵ )s =
n(n−(r+1)/r )r/(r+1) = 1, so
Tr(Ds ) = (1 − ϵ)s + 1 ≤ 2.

By Proposition 1, ∥Yn ∥NC:p,q = (Tr Ds )1+1/r ≤ 21+1/r = 21+1/q−1/p . Dividing (27) by this bound
gives

∥Yn ∥CL:p,q
− 1 − 1+ 1q − p1
≥ 2 p
nθ = 2−(1+1/q) nθ .
∥Yn ∥NC:p,q
Step 2: Matching upper bound via an explicit 2 × 2 testmatrix. Wepfirst establish
a

a
a(1
−
a)
general 2 × 2 perturbation estimate. Let a ∈ (0, 1], t ≥ 2, Ma = p
, and
a(1 − a)
1−a
p


a
a(1 − a)
B = Ma + diag(0, t) = p
. Let µ1 ≥ µ2 ≥ 0 be the eigenvalues of B. Then
a(1 − a) 1 − a + t
µ1 +µ2 = 1+t and µ1 µ2 = det(B) = at. Since a ≤ 1 and t ≥ 2, we have µ1 ≥ B11 = 1−a+t ≥ t ≥ 2,
µ2 = at/µ1 ≤ a ≤ 1, and hence µ1 − µ2 ≥ µ1 − 1 ≥ 12 µ1 > 0. Writing the top unit eigenvector of B
2
as (cos ϕ, sin ϕ)T , we have B00 = µ1 cos2 ϕ + µ2 sin2 ϕ = a, so cos2 ϕ = µa−µ
. Using the identity
1 −µ2

µ1 − t
1 − µ2
a
t 
= a
= a
≤
a − µ2 = a 1 −
µ1
µ1
µ1
µ1
together with µ1 − µ2 ≥ 21 µ1 , µ1 ≥ t, and p − 2 ≤ 0, we obtain
(B p )00 = µp1 cos2 ϕ + µp2 sin2 ϕ ≤ µp1 ·

a
µ1 ( 12 µ1 )

+ µp2 ≤ 2a tp−2 + ap .

(28)

For the (1, 1) entry of B p + diag(0, tp ), using µ1 ≤ 1 + t ≤ 23 t and p ≤ 2 gives
(B p )11 + tp ≤ µp1 + tp ≤

 3 p
2


13 p
+ 1 tp ≤
t < 4tp .
4

(29)

Now set t = 2nθ ≥ 2 and a = n−1/r ∈ (0, 1]. Note that tp−2 ≤ n(p−2)θ (since p ≤ 2),
tp = 2p npθ ≤ 4npθ , and (p − 2)θ − 1r = p(θ − 1r ).
Subcase 2a: Upper triangle 1 < p < q < ∞. Choose A2 = diag(0, t) in (24). Then Pλ = Ma , so
(28) and (29) give
S00 ≤ 2n−1/r+(p−2)θ + n−p/r ≤ 3np(θ−1/r) ,
13

n−p/r S11 ≤ 16np(θ−1/r) .


Since q/p > 1, the ℓq/p norm on R2 is bounded by the ℓ1 norm:
∥Yn ∥pCL:p,q ≤ F (A2 )p ≤ S00 + n−p/r S11 ≤ 19np(θ−1/r) ,
so ∥Yn ∥CL:p,q ≤ 191/p nθ−1/r . Since ∥Yn ∥NC:p,q = ∥D∥r′ ≥ D00 = n−1/r , we get
∥Yn ∥CL:p,q
≤ 191/p nθ .
∥Yn ∥NC:p,q
Subcase 2b: Lower triangle 1 ≤ q < p ≤ 2. Swapping coordinates 0 ↔ 1 and choosing
A2 = diag(t, 0) in (24), equations (28) and (29) yield
S11 ≤ 3np(θ−1/r) =⇒ np/r S11 ≤ 3npθ ,

S00 ≤ 16npθ .

Because 0 < q/p < 1, for any x, y ≥ 0 we have (xq/p + y q/p )p/q ≤ 2p/q max(x, y), whence
∥Yn ∥pCL:p,q ≤ F (A2 )p ≤ 2p/q · 16npθ ,

∥Yn ∥CL:p,q ≤ 21/q 161/p nθ .

Because ∥Yn ∥NC:p,q = ((1 − ϵ)s + 1)1+1/r ≥ 1, this proves ∥Yn ∥CL:p,q /∥Yn ∥NC:p,q ≤ 21/q 161/p nθ .
Proof of Theorem 3. Part (a). Let Y ∈ Mn ⊗ Mm . Suppose first that 1 ≤ p ≤ q < ∞. For
any M ∈ (Mn ⊗ Mm ⊗ M2 )+ , the matrix T = Tr2 (M p ) ∈ M+
n satisfies ∥T ∥q/p ≤ ∥T ∥1 =
p
p
Tr(M ) = ∥M ∥p because q/p ≥ 1. Hence Ψp,q (M ) ≤ ∥M ∥p , and taking the infimum in (3) yields
∥Y ∥CL:p,q ≤ ∥Y ∥CL:p,p = ∥Y ∥p by Theorem 1(a). On the other hand, setting A = B = n−1/(2r) In in
(5) gives ∥A∥2r = ∥B∥2r = 1 and hence ∥Y ∥NC:p,q ≥ n−1/r ∥Y ∥p . Combining both inequalities gives
∥Y ∥CL:p,q ≤ n1/p−1/q ∥Y ∥NC:p,q .
Suppose next that 1 ≤ q < p ≤ 2. For any M ≥ 0, T = Tr2 (M p ) ∈ M+
n has n nonnegative
q/p
eigenvalues, so Hölder’s inequality with exponent p/q > 1 gives Tr(T ) ≤ n1−q/p (Tr T )q/p , i.e.,
1/q−1/p ∥Y ∥ . Meanwhile,
Ψp,q (M ) ≤ n1/q−1/p ∥M ∥p . Taking
p
P the infimum in (3) gives ∥Y ∥CL:p,q ≤ n
for every decomposition Y = i (Ai ⊗ Im )Zi (Bi ⊗ Im ) in (6), the operator norm satisfies ∥Ai ∥∞ ≤
∥Ai ∥2r and ∥Bi ∥∞ ≤ ∥Bi ∥2r , so
X
X
∥Y ∥p ≤
∥Ai ∥∞ ∥Bi ∥∞ ∥Zi ∥p ≤
∥Ai ∥2r ∥Bi ∥2r ∥Zi ∥p .
i

i

Taking the infimum gives ∥Y ∥p ≤ ∥Y ∥NC:p,q , and hence ∥Y ∥CL:p,q ≤ n1/q−1/p ∥Y ∥NC:p,q . For the
lower bound on Kp,q (n, m) when m ≥ n ≥ 2, let Yb ∈ (Mn ⊗ Mm )+ be the zero-extension of Yn−1 ∈
(Mn ⊗ Mn )+ supported on Cn ⊗ K (dim K = n). Since Tr2 (Yb ) = Tr2 (Yn−1 ), Proposition 1 yields
∥Yb ∥NC:p,q = ∥Yn−1 ∥NC:p,q , while Lemma 3 yields ∥Yb ∥CL:p,q = ∥Yn−1 ∥CL:p,q . Applying Theorem 2
gives Kp,q (n, m) ≥ 2−(1+1/q) (n − 1)θ(p,q) .
Part (b). Set a = t−1 (t ≥ 2) in (28). Since P2 = Ma is a rank-one projection, P2p = P2 ,
p
(P2 )00 = t−1 , and (Ap2 )00 = 0. Therefore (28) gives

(P2 + A2 )p + Ap2 00
(B p )00
=
≤ 2tp−2 + ap−1 = 2tp−2 + t1−p ,
p
a
(P2 )00
which tends to 0 as t → ∞ for every 1 < p < 2. Since any inequality S ≥ κp P2p requires
S00 ≥ κp (P2p )00 , no uniform κp > 0 exists.

14


Part (c). For the rank-one projection Yn of Theorem 2, Ynp = Yn , so Tr2 (Ynp ) = D and
1/p
1/p
Ψp,q (Yn ) = ∥D∥q/p . When 1 < p < q, we have Ψp,q (Yn ) ≥ D00 = n−1/(pr) , whereas Step 2a of
Theorem 2 proved ∥Yn ∥CL:p,q ≤ 191/p nθ−1/r . Since
θ−

1
1
p−1 p−1
(p − 1)(2 − p)
+
=
−
= −
,
r pr
2r
pr
2pr

this gives (19). When 1 ≤ q < p < 2, we have Ψp,q (Yn ) = ((1−ϵ)q/p +n(ϵ/n)q/p )1/q ≥ n1/q−1/p ϵ1/p =
(p−1)(2−p)
n(p−1)/(pr) , whereas Step 2b proved ∥Yn ∥CL:p,q ≤ 21/q 161/p nθ . Again θ − p−1
< 0,
pr = −
2pr
yielding (19).

5

Machine Verification, Exact Certificates, and Lean 4 Scope

To support full independent auditability, the companion MIT-licensed repository (https://github.
com/lluiseriksson/king-koldan-bipartite-norms) provides four complementary verification
layers:
1. verify/verify zero float.py: a strictly zero-float exact rational script (AST signature
(0, 0, 0): zero floating-point literals, zero float references, zero math/numpy/scipy imports)
checking the algebraic exponent identities over a 273-point rational grid in [1, 2] × [1, 6], the
2 × 2 quadratic matrix identity, exact integer-root enclosures for the sharp p = 1 constants
21−1/q , exact finite-dimensional separation lower bounds for Theorem 2, and exact rational
eigenvalue enclosures for the p = 3/2 negative control (18).
2. verify/hp check.py: independent 50-digit mpmath numerical validation of selected instances
of Theorems 1, 2, and 3, Proposition 3, and Lemma 4 up to n = 106 .
3. tests/test king koldan.py: pytest -W error suite checking AST purity, full (n + 1)2 ×
(n + 1)2 explicit matrix verification of the U (1) × U (n) symmetry reduction (Proposition 2)
for n = 1, 2, 3, Theorem 1 identities and sharp witness checks, Proposition 1 duality checks,
digit-for-digit certificate synchronization, and adversarial negative controls.
4. lean/KingKoldan.lean and lean/AuditAxioms.lean: an Init-only Lean 4.36.0 formalization (zero Mathlib, compiled with -DwarningAsError=true, and containing zero sorry, admit,
or native decide) whose exported declarations depend exclusively on standard axioms within
{propext, Quot.sound}.
Table 2 records the exact scope boundary between what is machine-checked in Lean 4 and
what is proved analytically in the paper. Specifically, the Lean 4 module formalizes the exact
finite-dimensional algebraic, quadratic-form, cleared-denominator exponent, prefactor, AM-GM, and
integer lower-bound evaluation core; the analytic arguments (spectral theorem for real powers tp ,
Haar integration and Schur’s lemma on U (1) × U (n), isometric zero-padding, first-order perturbation
for non-monotonicity, von Neumann’s minimax theorem, and Schatten Hölder/Jensen inequalities)
are proved analytically in Sections 2 to 4.

A

Exact Rational Certificates

Tables 3, 4, and 5 list every concrete certificate verified by verify/verify zero float.py (exact
integer-root arithmetic, zero floating-point operations). Every decimal prefix in Tables 3 and 4 is
certified to 20 digits and truncated to 6 decimal places; every upper bound in Table 5 is certified
using exact ceiling rounding.
15


Table 2: Honest Lean 4.36.0 scope table (Init-only, -DwarningAsError=true, standard axioms
⊆ {propext, Quot.sound}).
Paper component

Lean 4 declaration (KingKoldan.lean)

Certified mathematical content

Lemma 4 (algebraic core)
Lemma 4 (PSD core)

mat2 quadratic identity
sym mat2 sq quadForm nonneg,
mat2 quadratic psd lower bound
geom mean R cancellation
theta pos iff
upper triangle exponent identity,
upper triangle test balance,
lower triangle test balance
prefactor unified identity
lemma6 failure exponent identity,
lemma6 failure neg iff
p1 e12 amgm lower bound
benchmark certs exact

2((Y + A)2 + A2 ) = Y 2 + (Y + 2A)2 on M2 (Z)
⟨v, M 2 v⟩ ≥ 0 and
2⟨v, ((Y + A)2 + A2 )v⟩ ≥ ⟨v, Y 2 v⟩
p
+ 2−p
= 1, p2 (p − 2) + 2−p
p=0
2
2
2
θ(p, q) > 0 ⇐⇒ (p > 1 ∧ q ̸= p)
Upper/lower triangle growth exponents
and test-matrix balance identities
(cleared denominators over Z)
Unified prefactor exponent −(1 + 1/q)
(p−1)(2−p)
θ − p−1
=−
<0
pr
2pr
iff 1 < p < 2 and q ̸= p
xy ≥ s2 =⇒ x2 + y 2 ≥ 2s2 , (x + y)2 ≥ 4s2
Exact integer evaluations 2, 4, 2 of lower bound

Thm. 2 (R-cancellation)
Thm. 2 (positivity)
Thm. 2 (exponents)

Thm. 2 (prefactor)
Thm. 3(c) (obstruction)
Thm. 1(b) (E12 bound)
Thm. 2 (benchmarks)

Table 3: Exact rational p = 1 sharpness certificates for Y = E12 ⊗ E11 (Theorem 1(b)), comparing
the optimal constant 21−1/q against King and Koldan’s constant 4 (Theorem 2 of [4], Theorem 1.5
of [5]).
q

Exact optimal ratio 21−1/q

Certified 6-digit prefix

King and Koldan Thm. 2 constant

1
3/2
2
3
4

20
21/3
21/2
22/3
23/4

1.000000
1.259921
1.414213
1.587401
1.681792

4
4
4
4
4

References
[1] E. A. Carlen and E. H. Lieb, A Minkowski type trace inequality and strong subadditivity of
quantum entropy II: convexity and concavity, Letters in Mathematical Physics 83 (2008), 107-126;
arXiv:0710.4167.
[2] I. Devetak, M. Junge, C. King, and M. B. Ruskai, Multiplicativity of completely bounded p-norms
implies a new additivity result, Communications in Mathematical Physics 266 (2006), 37-63.
[3] E. G. Effros and Z.-J. Ruan, Operator Spaces, London Mathematical Society Monographs, New
Series, Vol. 23, Oxford University Press, Oxford, 2000.
[4] C. King and N. Koldan, Comparison of matrix norms on bipartite spaces, arXiv preprint
arXiv:0904.1710v2 (April 2009).
[5] C. King and N. Koldan, Comparison of matrix norms on bipartite spaces, Journal of Operator
Theory 67 (2012), no. 2, 561-580.
[6] C. A. McCarthy, cp , Israel Journal of Mathematics 5 (1967), 249-271.
[7] G. Pisier, Non-commutative vector valued Lp -spaces and completely p-summing maps, Astérisque
247 (1998), vi+131 pp.

16


Table 4: Exact rational separation certificates for Theorem 2 at explicit n = 2k , where the lower
bound 2−(1+1/q) nθ(p,q) = 2kθ(p,q)−1−1/q > 1 certifies strict separation.
(p, q)

n = 2k

θ(p, q)

Exact lower bound

Certified 6-digit prefix

Upper prefactor Cp,q

(2, 4)
(2, 4)
(3/2, 3)
(4/3, 2)
(2, 1)
(2, 1)
(3/2, 1)

212
220
224
248
212
216
236

1/8
1/8
1/12
1/24
1/4
1/4
1/12

21/4
25/4
22/3
21/2
21
22
21

1.189207
2.378414
1.587401
1.414213
2.000000
4.000000
2.000000

4.358898
4.358898
7.120367
9.100498
8.000000
8.000000
12.699208

Table 5: Exact rational negative-control certificates for Theorem 3(b) at p = 3/2 with P2 = |ψ⟩⟨ψ|
(c = 1/t) and A2 = diag(0, t), refuting any uniform bound (Y + A)3/2 + A3/2 ≥ κY 3/2 .
√
t
c = 1/t Certified upper bound on S00 /(P2 )00 Analytic bound 3/ t
104
108

10−4
10−8

≤ 0.019998
≤ 0.000200

3/100 = 0.03
3/10000 = 0.0003

[8] G. Pisier, Introduction to Operator Space Theory, London Mathematical Society Lecture Note
Series, Vol. 294, Cambridge University Press, Cambridge, 2003.

17
