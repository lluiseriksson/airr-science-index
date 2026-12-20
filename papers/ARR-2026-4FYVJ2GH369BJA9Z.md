# Proof of Glasby-Praeger Conjecture 3 on Uncyclic Matrices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FYVJ2GH369BJA9Z/](https://airr.science/papers/ARR-2026-4FYVJ2GH369BJA9Z/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FYVJ2GH369BJA9Z/ARR-2026-4FYVJ2GH369BJA9Z-v1.pdf](https://airr.science/papers/ARR-2026-4FYVJ2GH369BJA9Z/ARR-2026-4FYVJ2GH369BJA9Z-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FYVJ2GH369BJA9Z` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem159
- **AIRR-RATING-1.4 Screening:** 7.75/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264fyvj2gh369bja9z.v1](https://n2t.net/ark:/77985/a1arr20264fyvj2gh369bja9z.v1)

## How to Cite

> Lluis Eriksson (2026). Proof of Glasby-Praeger Conjecture 3 on Uncyclic Matrices. AIRR.SCIENCE, ARR-2026-4FYVJ2GH369BJA9Z (v1). https://airr.science/papers/ARR-2026-4FYVJ2GH369BJA9Z/

```bibtex
@article{arr_2026_4fyvj2gh369bja9z,
  author  = {Lluis Eriksson},
  title   = {{Proof of Glasby-Praeger Conjecture 3 on Uncyclic Matrices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FYVJ2GH369BJA9Z (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FYVJ2GH369BJA9Z/},
}
```

## Abstract

A matrix X (n,q) over a finite field F_q is called uncyclic if, for every monic irreducible divisor g of its characteristic polynomial, the g-primary component of F_q^n as an F_q[X]-module is non-cyclic. In their study of the f-cyclic Meat-axe irreducibility test, S.~P.~Glasby and C.~E.~Praeger (J.~Algebra 322 (2009), 766-790, Conjecture~3) conjectured that the proportion (n,q)/q^n^2 of uncyclic matrices satisfies \[ (n,q)q^n^2 1q (1q + 12q^2)^n \] for all prime powers q 2 and all dimensions n 1, verifying it computationally for 1 n 37. We resolve Conjecture~3 unconditionally with strict inequality for every finite field F_q and every n 1, and indeed for the natural necklace-polynomial continuation (n,q) at every integer q 2 and every integer n 1. Our proof begins by expressing the rescaled local generating-function factor in Kung-Stong's cycle index via the closed form b_m(Q):= _j=1^m (1 - Q^-j)^-1 - (1 - Q^-1)^-1 (defined for all real Q > 1 and m 1, and coinciding with Q^m a_m(Q) whenever Q is a prime power). For every real Q 2, the sequence (b_m(Q))_m 2 is strictly increasing with limit b_ (Q) < b(Q):= Q / ((Q-1)(Q^2-Q-1)). This yields a coefficient-wise majorant for U_q(x) = _q(qx) that reduces Conjecture~3 for all integers q 28 and all n 6 to a term-by-term binomial domination for multiplicity j 4 together with a negative-discriminant quadratic polynomial in m = n - 6 for j \1,2,3\. Small dimensions 1 n 5 are settled symbolically for all q 2, intermediate bases 9 q 27 are closed for n n_tail(q) (11 n_tail(q) 79) by exact rational or polynomial quadratic tails, small bases 2 q 8 are closed for n n_0(q) (44 n_0(q) 189) via exact rational Markov generating-function bounds, and all 1,204 finite pairs (q,n) with 2 q 27 and 1 n < n_tail(q) are certified in two-sided directed-rounding pure-integer arithmetic. We further establish two complementary structural results

## Full Text

AIRR.SCIENCE · ARR-2026-4FYVJ2GH369BJA9Z v1 [Mathematics] 19 Dec 2026

Resolution of the Glasby-Praeger Conjecture on the Density of
Uncyclic Matrices in M(n, q), Exact Constant Sharpness, and
Sub-Exponential Asymptotics
Lluis Eriksson
December 2026
Abstract
A matrix X ∈ M(n, q) over a finite field Fq is called uncyclic if, for every monic irreducible
divisor g of its characteristic polynomial, the g-primary component of Fnq as an Fq [X]-module
is non-cyclic. In their study of the f -cyclic Meat-axe irreducibility test, S. P. Glasby and
C. E. Praeger (J. Algebra 322 (2009), 766-790, Conjecture 3) conjectured that the proportion
2
unc(n, q)/q n of uncyclic matrices satisfies

n
1 1
1
unc(n, q)
≤
+
q q
2q 2
q n2
for all prime powers q ≥ 2 and all dimensions n ≥ 1, verifying it computationally for 1 ≤ n ≤ 37.
We resolve Conjecture 3 unconditionally with strict inequality for every finite field Fq and every
n ≥ 1, and indeed for the natural necklace-polynomial continuation δ(n, q) at every integer
q ≥ 2 and every integer n ≥ 1.
Our proof begins by expressing the rescaled
Qmlocal generating-function factor in Kung-Stong’s
cycle index via the closed form bm (Q) := j=1 (1 − Q−j )−1 − (1 − Q−1 )−1 (defined for all
real Q > 1 and m ≥ 1, and coinciding with Qm am (Q) whenever Q is a prime power). For
every real Q ≥ 2, the sequence (bm (Q))m≥2 is strictly increasing with limit b∞ (Q) < b(Q) :=
Q/((Q − 1)(Q2 − Q − 1)). This yields a coefficient-wise majorant for Uq (x) = Uncq (qx)
that reduces Conjecture 3 for all integers q ≥ 28 and all n ≥ 6 to a term-by-term binomial
domination for multiplicity j ≥ 4 together with a negative-discriminant quadratic polynomial
in m = n − 6 for j ∈ {1, 2, 3}. Small dimensions 1 ≤ n ≤ 5 are settled symbolically for all
q ≥ 2, intermediate bases 9 ≤ q ≤ 27 are closed for n ≥ ntail (q) (11 ≤ ntail (q) ≤ 79) by
exact rational or polynomial quadratic tails, small bases 2 ≤ q ≤ 8 are closed for n ≥ n0 (q)
(44 ≤ n0 (q) ≤ 189) via exact rational Markov generating-function bounds, and all 1,204 finite
pairs (q, n) with 2 ≤ q ≤ 27 and 1 ≤ n < ntail (q) are certified in two-sided directed-rounding
pure-integer arithmetic.
We further establish two complementary structural results. First, we determine the exact
large-q expansion of q n+1 δ(n, q) for every fixed n ≥ 2, proving that the constant 1/2 in
Conjecture 3 is sharp, that supq≥2, n≥1 R(n, q) = 1, and that for every even n ≥ 4 the leading
q −2 defect is cn = (n2 − 15n + 80)/24 − 13 13|n , whose unique global minimum c6 = 3/4 governs
the large-q fixed-dimension behavior and matches the certified transition of the finite-window
maximizer from n = 8 (2 ≤ q ≤ 9) to n = 6 (10 ≤ q ≤ 27). Second, we prove that for every
fixed integer q ≥ 2, the exact exponential decay rate is limn→∞ δ(n, q)1/n = 1/q, with explicit
two-sided sub-exponential bounds log(q n δ(n, q)) = Θq (n1/3 / logq n) for all n ≥ q 48 . Seventeen
universally quantified integer-variable polynomial, inductive, and extremal certificates are
machine-checked in Pure-Init Lean 4.36.0 using only axioms ⊆ {propext, Quot.sound}, while
the generating-function identities, finite-window interval checks, and asymptotic proofs are
given in the paper and accompanied by exact zero-float and high-precision Python scripts.

1

Introduction

Let Fq be the finite field of order q (a prime power q ≥ 2), and let M(n, q) denote the full algebra of
n × n matrices over Fq . In computational group theory, Norton’s irreducibility test inside Parker’s
1


Meat-axe algorithm [13] and its randomized refinement by Holt and Rees [9] detect irreducibility
of matrix algebras by finding elements with a cyclic primary component. Neumann and Praeger
[11, 12] analyzed the proportion of cyclic matrices in M(n, q), proving that the proportion of
non-cyclic matrices lies between q −2 (q + 1)−1 and (q 2 − 1)−1 (q − 1)−1 for all n ≥ 2. Cycle-index
generating functions for matrices over finite fields were developed by Kung [10] and Stong [14],
and limiting proportions of cyclic and separable matrices were determined by Wall [15], Fulman
[5], and Fulman-Neumann-Praeger [6].
To accelerate irreducibility testing, Glasby [7] introduced f -cyclic matrices: a matrix X ∈
M(n, q) is f -cyclic if there exists at least one monic irreducible divisor g ∈ Fq [t] of its characteristic polynomial cX (t) such that the g-primary component of Fnq as an Fq [X]-module is cyclic
(equivalently, g has equal multiplicity in cX (t) and in the minimal polynomial mX (t)). A matrix
X ∈ M(n, q) is called uncyclic if it is not f -cyclic, meaning that every primary component of Fnq
is non-cyclic (equivalently, every monic irreducible factor g of cX (t) occurs with strictly higher
multiplicity in cX (t) than in mX (t)). Let unc(n, q) denote the number of uncyclic matrices in
M(n, q).
2
In [8], Glasby and Praeger proved that unc(n, q)/q n decays exponentially in n (Theorem 1 of
[8]), establishing in Theorem 2 of [8] the explicit bounds
q

−n−1


n

n − 1 −1
unc(n, q)
−2
−3
−1 −1
q
+
q
+
2q
<
2q
1+
q − q −3 ≤
2
q n2


(n ≥ 3, q ≥ 4)

(Theorem 2 of [8] states a strict lower bound for n ≥ 3, whereas at n = 3 the exact count
unc(3, q) = q 5 + q 4 − q 2 gives equality unc(3, q)/q 9 = q −4 (1 + q −1 − q −3 ), with strict inequality
2
2
holding for n ≥ 4), together with unc(n, 2)/2n < 0.915 · (0.983)n and unc(n, 3)/3n < 0.52 · (0.53)n .
Observing that exact values for small n lay far closer to the lower bound than to the inductive
upper bound, Glasby and Praeger formulated Conjecture 3 of [8]:
unc(n, q)
1
≤
q
q n2


1
1
+
q 2q 2

n

for all prime powers q ≥ 2 and all n ≥ 1.

(1)

Using the infinite-product generating function Uncq (u) (Proposition 5 and Equations (7)-(9) of
[8]), they computed the exact polynomials unc(n, q) for 2 ≤ n ≤ 37 in Magma (listing 2 ≤ n ≤ 7 in
Table 3 of [8], while unc(1, q) = 0 is immediate from the definition) and verified (1) for 1 ≤ n ≤ 37
(Proposition 8 of [8]), while remarking in Section 1 of [8] that they were unable to extract upper
or lower bounds directly from the generating function. Subsequent work studied ordinary cyclic
matrices in maximal reducible matrix algebras [1] and primary cyclic matrices in irreducible
matrix subalgebras [2, 3], leaving Conjecture 3 open for all n ≥ 38. (Internal equation, lemma,
and table numbers cited for [8] follow the author preprint arXiv:1405.5631.)

1.1

Formal extension to all integers q ≥ 2 and main theorems

For any integer q ≥ 2 and integer r ≥ 1, the necklace polynomial
N (r, q) :=

1X
r d
µ
q
r d|r
d
 

(2)

is a positive integer (counting aperiodic q-ary necklaces of length r, and equaling the number of
monic irreducible polynomials of degree r over Fq whenever q is a prime power). For any real
Q > 1 and integer n ≥ 0, define
gl(n, Q) :=

n
Y

−j

(1 − Q

),

ω(Q) :=

j=1

∞
Y

(1 − Q−j ),

j=1

with gl(0, Q) = 1, and define the local power series for all real Q > 1 by
A(Q, Qy) := 1 +

∞
X

bm (Q) y m ,

bm (Q) :=

m=2

2

1
1
−
gl(m, Q) 1 − Q−1

(m ≥ 1).

(3)


For every integer q ≥ 2, define the global formal power series
Uq (x) :=

∞
X

un (q) xn :=

n=0

∞
Y

A(q r , q r xr )N (r,q) ,

(4)

(n ≥ 0, q ≥ 2).

(5)

r=1

and define the formally continued normalized density
δ(n, q) := q −n gl(n, q) un (q)

Our first theorem connects (3)-(5) to the finite-field count unc(n, q) for every prime power q ≥ 2
and establishes the elementary rational majorant that unlocks Conjecture 3.
Theorem 1.1 (Closed-form local factor and coefficient-wise majorant). Let q ≥ 2 be a prime
P
power and let am (Q) := λ⊢m, λ̸=(m) c(λ, Q)−1 be the local coefficient of [8, Equation (8)] for
prime powers Q ≥ 2. Then for every integer m ≥ 1 and prime power Q ≥ 2,
1
1
1
=
Q am (Q) = bm (Q) = Qm
−
−1
−j
1−Q
1 − Q−1
j=1 (1 − Q )
m

1
Qm
−1 ,
−j
j=2 (1 − Q )
!

(6)

2

and hence Uq (x) = Uncq (qx) and δ(n, q) = unc(n, q)/q n for all n ≥ 0. Moreover, for every
real Q ≥ 2, we have b1 (Q) = 0, the sequence (bm (Q))m≥2 is strictly increasing with finite limit
b∞ (Q) := ω(Q)−1 − (1 − Q−1 )−1 , and
bm (Q) < b∞ (Q) < b(Q) :=

Q
(Q − 1)(Q2 − Q − 1)

(∀m ≥ 2).

(7)

Consequently, for every integer q ≥ 2, the power series Uq (x) has exact radius of convergence 1
(so Uncq (u) has radius of convergence q) and satisfies the coefficient-wise majorant
Uq (x) ⪯
where Γ3 (q) :=

x3
1 + b2 (q)x + b(q)
1−x
2

!q

x4
exp N (2, q)b(q )
1 − x2
2

!

!

x6
,
exp Γ3 (q)
1−x

(8)

P∞

r
r=3 N (r, q)b(q ) < ∞ and ⪯ denotes coefficient-by-coefficient inequality in R[[x]].

Here c(λ, Q) denotes the size of the centralizer in GL(|λ|, Q) of a nilpotent matrix of Jordan
partition λ. We note that an equivalent count of uncyclic unipotent matrices in M(m, Q), namely
Q
2
−j
Qm −m (1 − m
j=2 (1 − Q )), already appears in Lemma 11 of [8]; dividing by | GL(m, Q)| and
m
rescaling by Q recovers (6). The key advance here is exploiting (6) directly inside the infinite
product (4) via (7)-(8) to obtain global upper bounds for all n and q.
Our main theorem resolves Glasby-Praeger Conjecture 3 in full generality.
Theorem 1.2 (Complete resolution of Glasby-Praeger Conjecture 3). For every integer q ≥ 2
and every integer n ≥ 1,


1 1
1 n
δ(n, q) <
+
.
(9)
q q 2q 2
In particular, for every finite field Fq and every matrix dimension n ≥ 1,
unc(n, q)
1
<
2
n
q
q


1
1
+
q 2q 2

n

,

resolving Conjecture 3 of Glasby and Praeger [8] unconditionally with strict inequality.
The next theorem explains why the constant 1/2 in (1) is best possible and determines the
exact fixed-dimension defect at order q −2 .

3


Theorem 1.3 (Exact large-q expansion and sharpness of the constant 1/2). For every fixed
integer n ≥ 2, as q → ∞ through integers,

q n+1 δ(n, q) =



1 + O(q −1 ),




n − 1 −1


1+

2

q

n = 2,
+ O(q −2 ),

n ≥ 3 odd,






n −1
n(n − 1)


1 + q +
− c q −2 + O(q −3 ),

2

n

8

(10)

n ≥ 4 even,

where for every even integer n ≥ 4,
cn =

n2 − 15n + 80 1
− 13|n .
24
3

(11)

In particular:
(a) Over all even n ≥ 4, the defect cn is strictly positive and attains its unique global minimum
c6 = 3/4 at n = 6 (with c4 = 3/2, c8 = 1, c10 = 5/4, c12 = 3/2, and cn ≥ 11/4 for all even
n ≥ 14).
(b) For every constant α < 1/2 and every even integer n ≥ 4 (or every odd integer n ≥ 3
satisfying (n − 1)/(2n) > α), there exists a threshold q0 (α, n) depending on α and n such
that δ(n, q) > q −1 (q −1 + αq −2 )n for all integers q ≥ q0 (α, n).
(c) The normalized ratio R(n, q) := δ(n, q)/ q −1 (q −1 + 12 q −2 )n satisfies supq≥2, n≥1 R(n, q) = 1
(unattained), with R(6, q) = 1 − 34 q −2 + O(q −3 ) as q → ∞.


Finally, we determine the exact exponential decay rate and the precise sub-exponential growth
order of q n δ(n, q) for fixed q as n → ∞, explaining why the exponential bound in Conjecture 3
1
becomes exponentially loose at large dimension (with multiplicative excess exp n log(1 + 2q
)−

1/3
Θq (n / logq n) − log q ).
Theorem 1.4 (Exact decay rate and sub-exponential asymptotics). For every fixed integer q ≥ 2:
(a) The exact exponential decay rate is
1
lim δ(n, q)1/n = .
q

n→∞

(b) There exist explicit constants 0 < C1 (q) < C2 (q) depending only on q such that for all
integers n ≥ q 48 ,
n1/3
exp C1 (q)
logq n

!

!

n1/3
≤ q δ(n, q) ≤ exp C2 (q)
.
logq n
n

(12)

In particular, log(q n δ(n, q)) = Θq (n1/3 / logq n) as n → ∞.

1.2

Verification architecture and exact scope

Every computational check is organized across five complementary layers in the accompanying
MIT-licensed repository (these layers share underlying definitions and generated JSON certificates
where appropriate, while Layer 3’s brute-force matrix enumeration is completely independent of
generating functions):

4


• Layer 1: Exact zero-float verifier (verify/verify_zero_float.py, syntactic AST audit
(0, 0, 0)): checks exact symbolic polynomials unc(n, q) for 2 ≤ n ≤ 7 against [8, Table 3]
(and unc(1, q) = 0), verifies the exact factorizations of P1 , . . . , P5 and shifted positivity for
1 ≤ n ≤ 7 and all q ≥ 2; checks all shifted-polynomial certificates (q ≥ 6, 14, 2, 7, 28), exact
rational and polynomial quadratic thresholds for 9 ≤ q ≤ 27 (including the four-decimal
bounds at q = 9), exact rational Markov tail bounds for 2 ≤ q ≤ 8, pure-integer two-sided
directed-rounding certification of all 1,204 finite pairs (q, n) (2 ≤ q ≤ 27, certifying both
R(n, q) < 1 and the unique window maximizer n∗ via strict interval separation), exact
Laurent-series values of cn for all even 4 ≤ n ≤ 32, and the base threshold check for
n∗ (q) = q 48 .
• Layer 2: High-precision numerical cross-check (verify/hp_check.py, 50-digit working precision in mpmath): cross-checks b∞ (Q) < b(Q) at 10 values of Q, evaluates peak ratios
R(n, q) on explicit finite search windows 1 ≤ n ≤ Nq for 14 values of q ∈ [2, 100], checks
|q 2 (1 − R(6, q)) − 3/4| < 0.03 at q = 100, and checks finite-sample Markov upper bounds
(with a rigorous geometric tail bound for r ≥ 50) at n ∈ {50, 100, 150, 220} (q = 2) and
n ∈ {50, 100, 150, 160} (q = 3).
• Layer 3: Unit tests and adversarial controls (tests/test_all.py, pytest -W error,
7 tests): includes direct brute-force enumeration of all matrices in M(2, 2) (16 matrices),
M(3, 2) (512 matrices), M(2, 3) (81 matrices), and M(2, 5) (625 matrices), plus negative
controls confirming sharpness failure at α = 499/1000 < 1/2 and discriminant sign change
between q = 27 and q = 28.
• Layer 4: Pure-Init Lean 4.36.0 formalization (Certificates.lean): contains 38
declarations, of which 17 designated universally quantified theorems over Z and N are axiomaudited under -DwarningAsError=true with zero sorry, zero admit, zero native_decide,
and axioms contained in {propext, Quot.sound} (zero Classical.choice). These formally
verify the cleared-denominator integer polynomial certificates for P1 , . . . , P5 (∀q ≥ 2), the
four cleared-denominator majorant polynomials, the integer inductive j ≥ 4 domination
(∀q ≥ 14, ∀j ≥ 4), the constructed integer quadratic positivity (∀q ≥ 28, ∀m ∈ Z), the scaled
defect minimum 24c2k ≥ 18 (∀k ≥ 2), and integer AM-GM. The Fine-Herstein identity,
identification of the supplied polynomials with matrix counts, formal series majorization,
real-variable extensions, infinite series Γ3 , coefficient decomposition yielding J1 , J2 , J3 , finite
computational windows (2 ≤ q ≤ 27), and Laurent and asymptotic proofs are established in
the manuscript (and checked by Python where applicable) rather than inside Lean.
• Layer 5: TeX parity and figure generation (verify/check_tex_parity.py and
verify/make_figures.py): parses Tables 1-3 and the displayed polynomials P1 , . . . , P5 in
paper/main.tex against the JSON certificates and Lean audit file, and renders Figures 1-2.

2

Exact Local Factor and Coefficient-Wise Majorant (Proof of
Theorem 1.1)

Proof of Theorem 1.1. Let Q ≥ 2 be a prime power and let m ≥ 1. Two nilpotent matrices
in M(m, Q) are conjugate under GL(m, Q) if and only if they have the same Jordan partition
λ ⊢ m, and the stabilizer of a representative of partition λ has order c(λ, Q) [8, Section 2]. By the
orbit-stabilizer theorem and the Fine-Herstein theorem [4], which states that M(m, Q) contains
2
exactly Qm −m nilpotent matrices,
X | GL(m, Q)|
λ⊢m

c(λ, Q)

5

2

= Qm −m .


2

Dividing both sides by | GL(m, Q)| = Qm

−j
m2 gl(m, Q) yields
j=1 (1 − Q ) = Q

Qm

Q−m
1
= Qm
.
−j
c(λ, Q)
j=1 (1 − Q )
λ⊢m

(13)

X

The unique single-part partition λ = (m) corresponds to a single nilpotent Jordan block Jm of
size m. Its centralizer in M(m, Q) is the polynomial algebra FQ [Jm ] of order Qm , whose invertible
elements are the polynomials in Jm with nonzero constant term; hence c((m), Q) = Qm−1 (Q−1) =
Qm (1 − Q−1 ). Subtracting c((m), Q)−1 from (13) and multiplying by Qm gives (6):
1
1
= bm (Q).
−
−j
1 − Q−1
j=1 (1 − Q )

Qm am (Q) = Qm

r rm )N (r,q) . Substituting
By Proposition 5 and Equation (9) of [8], Uncq (u) = ∞
r=1 (1+ m≥2 am (q )u
r
rm
r
rm
u = qx yields am (q )(qx)
= bm (q )x , whence Uncq (qx) = Uq (x) and therefore δ(n, q) =
2
−n
n
q gl(n, q)[x ]Uq (x) = unc(n, q)/q n .
Now let Q ≥ 2 be any real number. For m = 1, (3) gives b1 (Q) = 0. For m ≥ 2, the product
Qm
−j
j=2 (1 − Q ) is strictly decreasing in m and lies in (0, 1), so bm (Q) is strictly increasing in m
Q
with finite limit b∞ (Q) = ω(Q)−1 − (1 − Q−1 )−1 . At M = 2, 2j=2 (1 − Q−j ) = 1 − Q−2 . At
M = 3, (1 − Q−2 )(1 − Q−3 ) = 1 − Q−2 − Q−3 + Q−5 . By induction on M ≥ 3, since multiplying
a positive quantity by (1 − Q−(M +1) ) subtracts less than Q−(M +1) ,

Q

M
Y

(1 − Q−j ) ≥ 1 −

j=2

M
X

Q−j + Q−5 > 1 −

j=2

∞
X

P

Q−j + Q−5 = 1 −

j=2

1
+ Q−5 .
Q(Q − 1)

Passing to the limit M → ∞ gives
∞
Y

(1 − Q−j ) ≥ 1 −

j=2

1
1
Q2 − Q − 1
+ Q−5 > 1 −
=
> 0,
Q(Q − 1)
Q(Q − 1)
Q(Q − 1)

since Q2 −Q−1 ≥ 4−2−1 = 1 for all Q ≥ 2. Inverting and multiplying by (1−Q−1 )−1 = Q/(Q−1)
gives


Q
Q(Q − 1)
Q
bm (Q) < b∞ (Q) <
−
1
=
= b(Q),
Q − 1 Q2 − Q − 1
(Q − 1)(Q2 − Q − 1)
proving (7).
For the radius of convergence of Uq (x) at any integer q ≥ 2: for 0 ≤ x < 1, we have
0 ≤ bm (q r ) ≤ b(q r ) ≤ 8q −2r (since Q3 /((Q − 1)(Q2 − Q − 1)) is decreasing for Q ≥ 2 and equals
8 at Q = 2), and N (r, q) ≤ q r /r (from (2), as rN (r, q) counts aperiodic q-ary words of length r,
which is at most q r ). Hence
A(q r , q r xr ) − 1 =

∞
X

x2r
,
1 − xr

bm (q r )xrm ≤ b(q r )

m=2

P∞

8 P∞
r r r
r
−1 2
r=1 N (r, q) A(q , q x ) − 1 ≤ 1−x
r=1 r (x /q) < ∞, proving that the infinite product

so
(4) converges absolutely on the open unit disk |x| < 1. Conversely, at r = 1, A(q, qx) =
P
m has b (q) ≥ b (q) > 0, so U (x) ≥ A(q, qx) → +∞ as x → 1− . Thus the
1+ ∞
m
2
q
m=2 bm (q)x
radius of convergence of Uq (x) is exactly 1.
Finally, for (8), every formal power series F (x) ∈ R≥0 [[x]] with F (0) = 0 satisfies 1 + F (x) ⪯
P
exp(F (x)) coefficient-wise. For r = 1, A(q, qx) = 1 + b2 (q)x2 + m≥3 bm (q)xm ⪯ 1 + b2 (q)x2 +
x3
x4
2 2 2
b(q) 1−x
. For r = 2, F2 (x) := b(q 2 ) 1−x
2 has F2 (0) = 0 and nonnegative coefficients, so A(q , q x ) ⪯


2r

x
1 + F2 (x) ⪯ exp(F2 (x)). For every r ≥ 3, we have 1−x
r =
6

P

m≥2 x

x6
mr ⪯ P
k
k≥6 x = 1−x , so

x
A(q r , q r xr )N (r,q) ⪯ exp(N (r, q)b(q r ) 1−x
). Multiplying these nonnegative-coefficient majorants
P
−1 −r < ∞.
over all r ≥ 1 yields (8), where Γ3 (q) ≤ 8 ∞
r=3 r q

6


3

Complete Resolution of Glasby-Praeger Conjecture 3 (Proof
of Theorem 1.2)

Observe from (5) that the desired strict inequality (9) is equivalent to
1
q gl(n, q) un (q) < 1 +
2q


n

=

n+1
X
j=1

!

n
(2q)−(j−1) .
j−1

(14)

We establish (14) across all integers q ≥ 2 and n ≥ 1 in four steps:
1. Small dimensions 1 ≤ n ≤ 5 for all integers q ≥ 2 (Lemma 3.1);
2. Universal polynomial binomial domination for all integers q ≥ 28 and all n ≥ 6 (Lemmas 3.2,
3.3, 3.4, and 3.5);
3. Intermediate bases 9 ≤ q ≤ 27 for all n ≥ 6 via quadratic tails and pure-integer finite
windows (Proposition 3.6);
4. Small bases 2 ≤ q ≤ 8 for all n ≥ 6 via exact rational Markov tail bounds and pure-integer
finite windows (Proposition 3.7).

3.1

Small dimensions 1 ≤ n ≤ 5 for all q ≥ 2

Lemma 3.1 (Exact small dimensions 1 ≤ n ≤ 5). For every integer q ≥ 2 and every n ∈
{1, 2, 3, 4, 5}, the strict inequality (9) holds.
Proof. Expanding Uq (x) modulo x6 from (4) (where only r ∈ {1, 2} contribute) via (6) and
2
multiplying by q n −n gl(n, q) = | GL(n, q)|/q n gives q 1 δ(1, q) = 0 together with the polynomials
for 2 ≤ n ≤ 5 matching [8, Table 3]:
q 1 δ(1, q) = 0,
q 4 δ(2, q) = q,
q 9 δ(3, q) = q 5 + q 4 − q 2 ,
q 16 δ(4, q) = q 11 + 2q 10 − 2q 7 − q 5 + q 4 ,
q 25 δ(5, q) = q 19 + 2q 18 + 2q 17 + q 16 − q 15 − 2q 14 − 3q 13 − q 12 + q 10 + q 9 + q 8 − q 7 .
2

Writing Fn (q) := q n δ(n, q) and cross-multiplying yields the exact identity
(2q + 1)n
Pn (q)
− δ(n, q) = n n2 +2n+1 ,
n
2n+1
2 q
2 q

2

Pn (q) := (2q + 1)n q n − 2n q 2n+1 Fn (q).

Direct expansion gives the exact factorizations
P1 (q) = q(2q + 1),
P2 (q) = q 4 (4q + 1),
P3 (q) = q 9 (4q 2 + 6q + 9),
P4 (q) = q 13 (24q 5 + 8q 4 + 33q 3 + 16q − 16),
P5 (q) = q 18 (16q 11 + 16q 10 + 8q 9 + 42q 8 + 65q 7 + 96q 6 + 32q 5 − 32q 3 − 32q 2 − 32q + 32).
Substituting q = 2 + u with u ≥ 0, every reduced factor Pn (2 + u)/q en (en = 1, 4, 9, 13, 18) has
all strictly positive coefficients in u, with constant terms at q = 2 equal to 5, 9, 37, 1,176, and
79,072, respectively. Hence Pn (q) > 0 for all q ≥ 2 and 1 ≤ n ≤ 5. The integer-variable positivity
Pn (q) > 0 (∀q ∈ Z, q ≥ 2) for these five supplied polynomials is formally certified in Lean 4.36.0
(conj3_n1 through conj3_n5).
7


3.2

Polynomial majorant bounds and j ≥ 4 domination

Let t := 1/q. Define the four explicit polynomials in t:
b
b2 (t) := t2 (1 + t + 2t2 + 3t3 ),

(15)

b
B(t)
:= t2 (1 + 2t + 4t2 + 8t3 ),
b 2 (t) := 1 t2 (1 − t + 2t2 ),
G
2
2
b 3 (t) := t3 .
G
5

(16)
(17)
(18)

Lemma 3.2 (Four elementary majorant inequalities). With t = 1/q, the following strict inequalities
hold:
(i) b2 (q) < bb2 (t) for all real q ≥ 6;
b
(ii) b(q) < B(t)
for all real q ≥ 14;
2

b 2 (t) for all real q ≥ 2 (and in particular N (2, q)b(q 2 ) < G
b 2 (t) for all integers
(iii) q 2−q b(q 2 ) < G
q ≥ 2);

(iv) Γ3 (q) =

P∞

r
b
r=3 N (r, q)b(q ) < G3 (t) for all integers q ≥ 7.

Proof. (i) Since b2 (q) = t2 /((1 − t)(1 − t2 )), the inequality b2 (q) < bb2 (t) is equivalent to (1 − t)(1 −
t2 )(1 + t + 2t2 + 3t3 ) − 1 > 0. Expanding gives t3 (1 − 4t − t2 + 3t3 ) = q −6 (q 3 − 4q 2 − q + 3), and
substituting q = 6 + u (u ≥ 0) yields u3 + 14u2 + 59u + 69 > 0.
b
(ii) Since b(q) = t2 /((1 − t)(1 − t − t2 )), the inequality b(q) < B(t)
is equivalent to (1 − t)(1 −
2
3
3
2
3
−6
3
2
t − t )(1 + 2t + 4t + 8t ) − 1 = t (1 − 14t + 4t + 8t ) = q (q − 14q 2 + 4q + 8) > 0. For q = 14 + u
(u ≥ 0), this numerator equals u3 + 28u2 + 200u + 64 > 0.
(iii) Using (q 2 − q)/2, we have
q2 − q 2
q(q − 1)
q2
t2
b(q ) =
· 2
=
.
4
2
2
2
(q − 1)(q − q − 1)
2(1 + t)(1 − t2 − t4 )
2

b 2 (t) is equivalent to (1 + t)(1 − t2 − t4 )(1 − t + 2t2 ) − 1 = t3 (2 − 2t − 2t2 −
Thus q 2−q b(q 2 ) < G
t3 − 2t4 ) = q −7 (2q 4 − 2q 3 − 2q 2 − q − 2) > 0. At q = 2 + u (u ≥ 0), this numerator equals
2u4 + 14u3 + 34u2 + 31u + 4 > 0.
(iv) For every r ≥ 3, N (r, q) ≤ q r /r ≤ q r /3 and Q = q r ≥ q 3 , so

b(q r ) =

q −2r
q −2r
≤
.
(1 − q −r )(1 − q −r − q −2r )
(1 − q −3 )(1 − q −3 − q −6 )

Summing N (r, q)b(q r ) over r ≥ 3 gives
Γ3 (q) ≤

∞
X
1
q −3
−r
.
q
=
3(1 − q −3 )(1 − q −3 − q −6 ) r=3
3(1 − q −3 )(1 − q −3 − q −6 )(1 − q −1 )

This is strictly less than 25 q −3 if and only if 6(q 3 − 1)(q 6 − q 3 − 1)(q − 1) − 5q 10 > 0, which upon
substituting q = 7 + u (u ≥ 0) has all strictly positive coefficients (constant term 31,882,915 at u =
0). The integer-variable positivity of all four cleared-denominator polynomials is formally certified
in Lean 4.36.0 (bound_b2_poly, bound_binf_poly, bound_G2_poly, bound_G3_const).
Now let q ≥ 2 be an integer and let b∗2 , B ∗ , G∗2 , G∗3 > 0 be any real upper bounds satisfying
b2 (q) ≤ b∗2 ≤ B ∗ , b(q) ≤ B ∗ , N (2, q)b(q 2 ) ≤ G∗2 , and Γ3 (q) ≤ G∗3 . By Theorem 1.1,
∗

Uq (x) ⪯ M (x) :=

1 + b∗2 x2 + B ∗

x3
1−x
8

!q

exp

G∗2

x4
1 − x2

!

!

exp

G∗3

x6
.
1−x

(19)


Expanding the binomial and exponential series in (19) and grouping terms by total multiplicity
j = k + ℓ + m ≥ 1 yields, for every n ≥ 1,
un (q) ≤ [xn ] M∗ (x) =

∞
X

Mj∗ (n),

j=1

where


x3
q (G∗2 )ℓ (G∗3 )m n  ∗ 2
[x ]
b2 x + B ∗
ℓ! m!
1−x
k
!

Mj∗ (n) :=

X
k+ℓ+m=j
0≤k≤q, ℓ,m≥0

!k

x4
1 − x2

!ℓ

x6
1−x

!m 
 . (20)

Set S ∗ := q 2 B ∗ + q(G∗2 + G∗3 ) and recall gl(n, q) ≤ gl(3, q) = (1 − q −1 )(1 − q −2 )(1 − q −3 ) for all
n ≥ 3.
Lemma 3.3 (Term-by-term domination for all j ≥ 4). Suppose n ≥ 6 and an integer q ≥ 2 satisfy
gl(3, q)(S ∗ )4 < 3 and 2S ∗ < 5. Then for every integer j ≥ 4,
!

n
(2q)−(j−1) ,
j−1

q gl(n, q) Mj∗ (n) ≤ q gl(3, q) Mj∗ (n) ≤

(21)

with strict inequality whenever Mj∗ (n) > 0. In particular:
b
b 2 (t), G
b 3 (t)), where S ∗ =
G
(a) For the polynomial parameters (b∗2 , B ∗ , G∗2 , G∗3 ) = (bb2 (t), B(t),
3
2
4
S(1/q) := 1 + 52 t + 39
10 t + 9t , the scalar inequalities 2S(1/q) < 5 and gl(3, q)S(1/q) < 3
hold for all real q ≥ 14, and hence (21) holds for all integers q ≥ 14 and n ≥ 6.

(b) For the exact rational parameters (b2 (q), b(q), N (2, q)b(q 2 ), 25 q −3 ), both hypotheses hold for
all integers 9 ≤ q ≤ 13, with 2S ∗ /5 < 0.5357 < 1 and gl(3, q)(S ∗ )4 /3 < 0.9395 < 1.
1
1
Proof. Since b∗2 ≤ B ∗ , 1−x
2 ⪯ 1−x , and 2k + 4ℓ + 6m ≥ 2(k + ℓ + m) = 2j, every triple (k, ℓ, m)
with k + ℓ + m = j satisfies



b∗2 x2 + B ∗

[x ]

n 

x3

!k

1−x

x4

!ℓ

1 − x2

Now [xn ] x2j /(1 − x)j equals 0 if n < 2j, and
the multinomial theorem,


!

Mj∗ (n) ≤

n
j−1

x6

!m 

x2j
 ≤ (B ) [x ]
(1 − x)j
∗ k

1−x

n

n−j−1
n 
if n ≥ 2j. Using
≤ j−1
j−1

(qB ∗ )k (G∗2 )ℓ (G∗3 )m
=
k! ℓ! m!
k+ℓ+m=j
X

n
(qB ∗ + G∗2 + G∗3 )j
=
j−1
j!
!

!

.

q
k
k ≤ q /k! and

n
(S ∗ )j
.
j − 1 j! q j
!

Multiplying by q gl(3, q) gives
q gl(3, q) Mj∗ (n) ≤

2j−1 (S ∗ )j
gl(3, q)
j!

!

!

n
(2q)−(j−1) .
j−1

At j = 4, the parenthesized factor is gl(3, q)(S ∗ )4 /3 < 1. Advancing from j to j + 1 multiplies it
by 2S ∗ /(j + 1) ≤ 2S ∗ /5 < 1 for every j ≥ 4. Hence by induction, gl(3, q)2j−1 (S ∗ )j /j! < 1 for all
j ≥ 4, establishing (21).
2
3
For (a), summing (16), (17), and (18) gives S(t) = 1 + 52 t + 39
10 t + 9t . Clearing denominators,
3
2
5 − 2S(1/q) > 0 becomes 30q − 50q − 78q − 180 > 0, and 3 − gl(3, q)S(1/q)4 > 0 becomes
a degree-18 integer polynomial in q; both have all strictly positive coefficients when shifted to
q = 14 + u (u ≥ 0). The cleared-denominator integer inequalities and the inductive factorial
bound over all integers q ≥ 14 and j ≥ 4 are machine-checked in Lean 4.36.0 (j4_ratio_shrink,
j4_base_lt_one, j_ge_4_domination).
For (b), exact rational evaluation in verify/verify_zero_float.py verifies both 2S ∗ /5 <
5357/10000 (at q = 9, 2S ∗ /5 = 1,995,717,121/3,726,072,900 ≈ 0.535609) and gl(3, q)(S ∗ )4 /3 <
9395/10000 (at q = 9, approximately 0.939476) for every q ∈ {9, 10, 11, 12, 13}.
9


Explicit quadratic upper bound for j ∈ {1, 2, 3} and universal closure for
q ≥ 28

3.3

Lemma 3.4 (Quadratic bound for j ∈ {1, 2, 3}). For any integer q ≥ 2, any n = 6 + m with
m ≥ 0, and any parameters 0 < b∗2 ≤ B ∗ and G∗2 , G∗3 > 0, the sum M1∗ (n) + M2∗ (n) + M3∗ (n)
satisfies
M1∗ (n) + M2∗ (n) + M3∗ (n) ≤ J1∗ + J2∗ (n) + J3∗ (n),
(22)
where
J1∗ := qB ∗ + G∗2 + G∗3 ,
!

J2∗ (n) :=
+

q
2

2b∗2 B ∗ + (n − 5)(B ∗ )2 + qB ∗ G∗2


G∗ G∗ (G∗3 )2
qB G∗3 + 2 3 +
∗

2

2

+

!

(n − 6),

q
(n − 4)(n − 5)
q
(n − 6)2
(B ∗ )3
+
(B ∗ )2 G∗2
3
2
4
2
!

J3∗ (n) :=

n − 4 (G∗2 )2
+
(n − 6)
2
4

!

(qB ∗ + G∗2 + G∗3 )3 − (qB ∗ )3 − 3(qB ∗ )2 G∗2 (n − 6)2
·
.
6
2

Proof. We bound each triple (k, ℓ, m) in (20) with k + ℓ + m ∈ {1, 2, 3} for all n ≥ 6:
• j = 1: [xn ](b∗2 x2 + B ∗ x3 /(1 − x)) = B ∗ (exact for n ≥ 3), [xn ](x4 /(1 − x2 )) = 12|n ≤ 1, and
[xn ](x6 /(1 − x)) = 1 (for n ≥ 6), giving M1∗ (n) ≤ J1∗ .
• j = 2: For (2, 0, 0), expanding (b∗2 x2 + B ∗ x3 /(1 − x))2 = (b∗2 )2 x4 + 2b∗2 B ∗ x5 /(1 − x) +
(B ∗ )2 x6 /(1 − x)2 gives exact coefficient 2b∗2 B ∗ + (n − 5)(B ∗ )2 for every n ≥ 6. For (1, 1, 0),
using b∗2 ≤ B ∗ , the series coefficient is bounded by B ∗ [xn−6 ]((1 − x)(1 − x2 ))−1 = B ∗ (⌊(n −
6)/2⌋+1) = B ∗ ⌊(n−4)/2⌋ ≤ B ∗ (n−4)/2. For (0, 2, 0), [xn ](x8 /(1−x2 )2 ) is 0 for n ∈ {6, 7} or
odd n, and equals (n−6)/2 for even n ≥ 8, hence ≤ (n−6)/2 for all n ≥ 6. For (1, 0, 1), using
b∗2 ≤ B ∗ , the series coefficient is at most B ∗ [xn ](x8 /(1 − x)2 ) = B ∗ max(0, n − 7) ≤ B ∗ (n − 6).
For (0, 1, 1), [xn ](x10 /((1 − x)(1 − x2 ))) is 0 for n ≤ 9 and ⌊(n − 8)/2⌋ ≤ (n − 6)/2 for n ≥ 10.
For (0, 0, 2), [xn ](x12 /(1 − x)2 ) = max(0, n − 11) ≤ n − 6. Summing these six bounds gives
M2∗ (n) ≤ J2∗ (n).
• j = 3: For (3, 0, 0), using b∗2 ≤ B ∗ gives series coefficient at most (B ∗ )3 [xn ](x6 /(1 − x)3 ) =
(B ∗ )3 n−4
= (B ∗ )3 (n − 4)(n − 5)/2. For (2, 1, 0), the series coefficient is bounded by
2
∗
2
n
8
(B ) [x ](x /((1 − x)2 (1 − x2 ))). This is 0 for n ∈ {6, 7}, while for n ≥ 8 with r := n − 8 ≥ 0
it equals
⌊r/2⌋

X

(r − 2s + 1) =

r
+1
2

 

s=0


r+1−

r
2

 


≤

r+2
2

2

=

(n − 6)2
,
4

by AM-GM applied to the two positive integers summing to r + 2 = n − 6 (integer AM-GM is
certified in Lean 4.36.0 as am_gm_int). Every remaining triple (k, ℓ, m) with k+ℓ+m = 3 and
(k, ℓ, m) ∈
/ {(3, 0, 0), (2, 1, 0)} has either m ≥ 1 or ℓ ≥ 2, hence 2k+4ℓ+6m = 6+2ℓ+4m ≥ 10.
∗
Using b2 ≤ B ∗ and (1 − x2 )−1 ⪯ (1 − x)−1 , its series coefficient is bounded above by
x10
(B ) [x ]
(1 − x)3
∗ k

n

!

(

=

2
0,
6 ≤ n ≤ 9,
∗ k (n − 6)
≤
(B
)

2
(B ∗ )k n−8
2 , n ≥ 10,

Bounding kq ≤ q k /k! and summing the prefactors
triples gives the third term of J3∗ (n).


10

(∀n ≥ 6).

(qB ∗ )k (G∗2 )ℓ (G∗3 )m
over all eight remaining
k! ℓ! m!


Lemma 3.5 (Universal quadratic positivity for all q ≥ 28 and all n ≥ 6). With the polynomial
parameters (15)-(18) at t = 1/q, define for m = n − 6 ≥ 0 the quadratic polynomial

6 + m (6 + m)(5 + m)
∗
∗
∗
+
−
q
gl(3,
q)
J
+
J
(6
+
m)
+
J
(6
+
m)
1
2
3
2q
8q 2
2
=: c2 (t)m + c1 (t)m + c0 (t).

Qq (m) := 1 +

(23)

Then for every real q ≥ 28 and every real m ∈ R, we have Qq (m) > 0. Consequently, Theorem 1.2
holds for all integers q ≥ 28 and all integers n ≥ 6.
Proof. Expanding (23) shows that c2 (t), c1 (t), c0 (t) ∈ Q[t] each have degree 19, divisibility by t2 ,
and common denominator dividing L = 12,000; specifically,
1
11
67 2 647 3
− t−
t −
t + ··· ,
24 48
120
480


1 237
101 2 369 3
c1 (t) = t2 − −
t−
t +
t + ··· ,
8
80
16
200


41
104
26
c0 (t) = t2
−
t + t2 + 20t3 + · · · .
60
15
15

c2 (t) = t2


Clearing denominators via Ci (q) := 12,000 q 19 ci (1/q) ∈ Z[q] (i ∈ {0, 1, 2}) yields integer polynomials of degree 17, and the negative-discriminant polynomial ∆(q) := 4C2 (q)C0 (q) − C1 (q)2 ∈ Z[q]
has degree 34. Shifting to q = 28 + u (u ≥ 0), every single coefficient of C2 (28 + u) (degree 17)
and of ∆(28 + u) (degree 34) is strictly positive. Hence C2 (q) > 0 and 4C2 (q)C0 (q) − C1 (q)2 > 0
for every real q ≥ 28, and completing the square
4C2 (q) C2 (q)m2 + C1 (q)m + C0 (q) = 2C2 (q)m + C1 (q)


2

+ ∆(q) > 0

gives Qq (m) > 0 for all real q ≥ 28 and all m ∈ R. The cleared-denominator integer construction of C2 , C1 , C0 , ∆ from the polynomial majorants (15)-(18) and the resulting integer-variable
positivity for all integers q ≥ 28 and m ∈ Z are formally verified in Lean 4.36.0 (quad_c2_pos,
quad_disc_pos, quad_all_n_ge_6_pos).
Combining Lemma 3.3(a), Lemma 3.4, and Qq (n − 6) > 0 gives, for every integer q ≥ 28 and
every n ≥ 6,
q gl(n, q) un (q) ≤ q gl(3, q)

3
X
j=1

<

3
X
j=1

Mj∗ (n) +

∞
X

q gl(3, q)Mj∗ (n)

j=4

n+1
X
n
n
1
(2q)−(j−1) +
(2q)−(j−1) = 1 +
j−1
j−1
2q
j=4

!

!


n

,

proving (14) for all integers q ≥ 28 and all integers n ≥ 6.

3.4

Intermediate bases 9 ≤ q ≤ 27 and small bases 2 ≤ q ≤ 8

Proposition 3.6 (Intermediate bases 9 ≤ q ≤ 27). For every integer q ∈ {9, 10, . . . , 27} and every
integer n ≥ 6, the strict inequality (14) holds.
Proof. For each q ∈ {14, . . . , 27}, Lemma 3.2 and Lemma 3.3(a) hold with the polynomial
parameters (15)-(18), and C2 (q) > 0. Although ∆(q) < 0 for 14 ≤ q ≤ 27, the parabola
Qq (m) = c2 (1/q)m2 +c1 (1/q)m+c0 (1/q) is strictly positive for all m ≥ m0 (q) whenever Qq (m0 ) > 0
and its derivative 2c2 (1/q)m0 + c1 (1/q) ≥ 0, since for all k ≥ 0,
Qq (m0 + k) = c2 (1/q)k 2 + 2c2 (1/q)m0 + c1 (1/q) k + Qq (m0 ) > 0.


11


Exact rational evaluation in verify/verify_zero_float.py verifies this sufficient condition at
ntail (q) = 6 + m0 (q) ∈ {23, 21, 19, 18, 17, 16, 15, 15, 14, 13, 13, 12, 12, 11} for q = 14, . . . , 27, closing
all n ≥ ntail (q) unconditionally.
For each q ∈ {9, 10, 11, 12, 13}, we apply Lemmas 3.2(iv), 3.3(b), and 3.4 directly with
the exact rational parameters (b2 (q), b(q), N (2, q)b(q 2 ), 25 q −3 ), obtaining a rational quadratic
rat
Qrat
q (m) with positive leading coefficient that satisfies Qq (m0 ) > 0 and derivative ≥ 0 at
ntail (q) = 6 + m0 (q) ∈ {79, 48, 36, 29, 25} for q = 9, 10, 11, 12, 13, closing all n ≥ ntail (q).
For the finite window 1 ≤ n ≤ N := ntail (q) − 1 at each q ∈ {9, . . . , 27}, verify/verify_
zero_float.py works in pure fixed-point integer arithmetic with scale D := 2B , where B =
(N + 4)⌈log2 (q + 1)⌉ + 64. To maintain certified upper-bound integers Unint ≥ D un (q) and
r
Gint
n ≥ D gl(n, q), the script rounds the local product gl(m, q ) down via floor division, rounds its
reciprocal 1/ gl(m, q r ) up via ceiling division, rounds the subtracted single-block term q r /(q r − 1)
down via floor division (so the difference bm (q r ) is rounded up), and rounds all polynomial
multiplications and gl(n, q) factors up via ceiling division. It then certifies the strict integer
n
2
n
int
inequality q Gint
n Un (2q) < D (2q + 1) , establishing (14). A symmetric lower-bound pass
int
(reversing every rounding direction) computes Un,low
≤ D un (q) and Gint
n,low ≤ D gl(n, q), certifying
∗
strict separation Rlow (n , q) > Rup (n, q) for all n ∈ {1, . . . , N }\{n∗ } and hence uniquely identifying
each finite-window maximizer n∗ in Table 1.
Proposition 3.7 (Small bases 2 ≤ q ≤ 8). For every integer q ∈ {2, 3, 4, 5, 6, 7, 8} and every
integer n ≥ 6, the strict inequality (14) holds.
Proof. Since u0 (q) = 1 and uk (q) ≥ 0 for all k ≥ 1, every rational point xq ∈ (0, 1) satisfies the
Markov-Chernoff generating-function bound
un (q) ≤

Uq (xq ) − 1
xnq

(∀n ≥ 1).

(24)

To obtain a rigorous exact rational upper bound Uqup (xq ) ≥ Uq (xq ) with zero transcendental
evaluations, fix R = 2 and cutoffs M1 = 16, M2 = 6. For r ∈ {1, 2}, Theorem 1.1 gives
A(q , q r xrq ) ≤ 1 +
r

MX
r −1

rMr
rm
r xq
,
bm (q )xq + b(q )
1 − xrq
m=2
r

which is an exact rational number. For the tail r ≥ 3, every Q = q r ≥ 23 = 8 satisfies
b(Q) = Q/((Q−1)(Q2 −Q−1)) ≤ 32 Q−2 (since 2Q3 ≤ 3(Q−1)(Q2 −Q−1) ⇐⇒ Q3 −6Q2 +3 ≥ 0,
true for all Q ≥ 6). Using N (r, q) ≤ q r /3 and 1 − xrq ≥ 1 − x3q ,
∞
Y

A(q , q r xrq )N (r,q) ≤ exp
r

r=3

∞ r
X
q

x2r
3
q
· 2r ·
3
2q
1
−
x3q
r=3

!

= exp(τq ),

(x2 /q)3

where τq := 2(1−x3q)(1−x2 /q) . Whenever xq ∈ (0, 1) is chosen small enough that τq < 1 (all seven
q

q

selected points in Table 1 satisfy 0 < τq < 0.30 < 1), the elementary inequality eτ ≤ (1 − τ )−1
(τ ∈ [0, 1)) yields the exact rational upper bound
Uq (xq ) ≤ Uqup (xq ) :=

1+

15
X

bm (q)xm
q + b(q)

m=2

× 1+

5
X

x16
q
1 − xq

2
bm (q )x2m
q + b(q )
2

m=2

!q

x12
q
1 − x2q

!N (2,q)

1
.
1 − τq

1
Choosing xq so that βq := xq (1+ 2q
) > 1 and τq < 1, (24) implies (14) for every n ≥ n0 (q) whenever
n (q)

βq 0

> q gl(3, q) Uqup (xq ) − 1 . Exact rational evaluation in verify/verify_zero_float.py


12


certifies the parameters and tail thresholds n0 (q) listed in Table 1 (44 ≤ n0 (q) ≤ 189). The
remaining finite windows 1 ≤ n ≤ n0 (q) − 1 for q ∈ {2, . . . , 8} are certified by the same pure-integer
two-sided directed-rounding verifier as in Proposition 3.6.
Proof of Theorem 1.2. Combine Lemma 3.1 (1 ≤ n ≤ 5, all q ≥ 2), Lemma 3.5 (q ≥ 28, all n ≥ 6),
Proposition 3.6 (9 ≤ q ≤ 27, all n ≥ 6), and Proposition 3.7 (2 ≤ q ≤ 8, all n ≥ 6).
Table 1: Complete coverage of all integers q ≥ 2 and n ≥ 1 in the proof of Theorem 1.2, with
exact rational Markov points xq , tail thresholds ntail (q) (all n ≥ ntail (q) closed analytically),
directed-rounding upper bounds on max1≤n<ntail (q) R(n, q), and two-sided-certified finite-window
maximizers n∗ . Across 2 ≤ q ≤ 27, 1,204 finite pairs 1 ≤ n < ntail (q) are checked (1,074 pairs with
n ≥ 6, plus 130 pairs with 1 ≤ n ≤ 5 also proved symbolically by Lemma 3.1).
maxn<ntail R(n, q)

n∗

44
64
87
111
137
162
189

0.950481
0.986544
0.987894
0.989042
0.990418
0.991727
0.992867

8
8
8
8
8
8
8

exact Q
exact Q
exact Q
exact Q
exact Q

79
48
36
29
25

0.993826
0.994627
0.995436
0.996075
0.996588

8
6
6
6
6

Polynomial quadratic + j ≥ 4
Polynomial quadratic + j ≥ 4
Polynomial quadratic + j ≥ 4
Polynomial quadratic + j ≥ 4

bb2 , B,
b3
b G
b2 , G
bb2 , B,
b G
b2 , G
b3
bb2 , B,
b G
b2 , G
b3
bb2 , B,
b G
b2 , G
b3

23
21, 19, 18, 17, 16
15, 15, 14, 13, 13
12, 12, 11

0.997006
0.997352-0.998272
0.998427-0.998877
0.998959-0.999098

6
6
6
6

Universal quadratic (∆ > 0) + j ≥ 4

Lemma 3.5

6

q

Tail method (n ≥ ntail (q))

2
3
4
5
6
7
8

Exact rational Markov
Exact rational Markov
Exact rational Markov
Exact rational Markov
Exact rational Markov
Exact rational Markov
Exact rational Markov

9
10
11
12
13

Exact rational quadratic + j ≥ 4
Exact rational quadratic + j ≥ 4
Exact rational quadratic + j ≥ 4
Exact rational quadratic + j ≥ 4
Exact rational quadratic + j ≥ 4

14
15-19
20-24
25-27
≥ 28

4

xq (⌈Uqup ⌉) / source

ntail (q)

23/25 (628)
47/50 (209)
24/25 (277)
29/30 (236)
97/100 (177)
39/40 (201)
49/50 (300)

Lemma 3.1 (n ≤ 5) n/a

Exact Large-q Expansion and Sharpness (Proof of Theorem 1.3)

Proof of Theorem 1.3. Set t = 1/q and fix an integer n ≥ 2. From (3), for every m ≥ 2 we have
1
bm (q) =
1−t

1
Qm
−1
j
j=2 (1 − t )

!


2
3
4
5


t + t + 2t + O(t ),

m = 2,
=
m = 3,


t2 + 2t3 + 4t4 + O(t5 ), m ≥ 4.
t2 + 2t3 + 3t4 + O(t5 ),

Similarly, for r ≥ 2 and m ≥ 2, bm (q r ) = t2r + O(t3r ), while N (r, q) = 1r t−r + O(t−⌊r/2⌋ ). In the
product expansion (4), a term using kr distinct degree-r irreducibles (for r ≥ 1, with multiplicities
P
P P
Q
mr,1 , . . . , mr,kr ≥ 2 satisfying r r i mr,i = n) contributes order r (t−r )kr (t2r )kr = t r rkr in
un (q). Since q n+1 δ(n, q) = t−1 gl(n, q)un (q), determining q n+1 δ(n, q) up to O(t3 ) requires tracking
P
only terms of un (q) up to t3 (hence r rkr ≤ 3).
P
Order t1 in un (q) ( rkr = 1): Only k1 = 1, kr = 0 (r ≥ 2) contributes, giving qbn (q) =
t + (1 + 1n≥3 )t2 + (2 + 1n≥3 + 1n≥4 )t3 + O(t4 ).
P
Order t2 in un (q) ( rkr = 2): There are two configurations:
• k1 = 2, kr≥2 = 0: contributes

q P
a+b=n ba (q)bb (q).
2
a,b≥2

For n = 2, 3 this sum is empty. For

n ≥ 4, there are n−3 ordered pairs (a, b) with a, b ≥ 2 and a+b = n. Using 2q = 12 (t−2 −t−1 ),


13


Figure 1: Normalized Glasby-Praeger ratio R(n, q) = δ(n, q)/[q −1 (q −1 + 12 q −2 )n ] evaluated at
50-digit working precision. Left: global landscape for 2 ≤ n ≤ 40 across q ∈ {2, 3, 5, 10, 28, 100},
showing strict adherence below R = 1 and rapid decay at larger n. Right: zoom on 4 ≤ n ≤ 14
illustrating the transition of the finite-window peak from n = 8 (q ≤ 9) to n = 6 (q ≥ 10 within
the displayed range), consistent with the minimal large-q fixed-dimension defect c6 = 3/4 of
Theorem 1.3.
n−3 3
2
3
−1
−2
the t2 term is n−3
2 t . For the t term, the −t /2 part gives − 2 t ; in the t /2 part,
5
the coefficient of t in ba (q)bb (q) is (1 + 1a≥3 ) + (1 + 1b≥3 ). At n = 4, the single pair (2, 2)
contributes 2; for n ≥ 6, the two pairs (2, n − 2) and (n − 2, 2) each contribute 3, while
the remaining n − 5 pairs each contribute 4, totaling 6 + 4(n − 5) = 4n − 14 (which also
equals 2 at n = 4). Hence for every even n ≥ 4, the net t3 contribution from k1 = 2 is
4n−14
3n−11
− n−3
2
2 =
2 .

• k2 = 1, kr̸=2 = 0: active if and only if n ≥ 4 is even, contributing N (2, q)bn/2 (q 2 ) =
1 −2
− t−1 )(t4 + O(t6 )) = 21 t2 − 12 t3 + O(t4 ).
2 (t
Summing orders t1 and t2 gives:
[t ] un (q) = 1

(n ≥ 2),

1




1,

[t ] un (q) = n+1
2 ,


 n+2 ,
2
2

n = 2,
n ≥ 3 odd,
n ≥ 4 even.

Note that gl(2, q) = 1 − t − t2 + t3 , gl(3, q) = 1 − t − t2 + t4 + t5 − t6 , and in general gl(n, q) =
1 − t − t2 + O(t4 ) for all n ≥ 3. Multiplying un (q) by t−1 gl(n, q) immediately yields the n = 2 and
n
odd n ≥ 3 cases of (10), and confirms [t0 ](q n+1 δ(n, q)) = 1 and [t1 ](q n+1 δ(n, q)) = n+2
2 −1= 2
for all even n ≥ 4.
P
P
Order t3 in un (q) for even n ≥ 4 ( rkr = 3): Adding the three rkr = 3 configurations:
• k1 = 3:
n = 4).

q P
a+b+c=n
3
a,b,c≥2

• k1 = 1, k2 = 1: qN (2, q)

(n−4)(n−5) 3
3
4
t6 + O(t7 ) = 16 n−4
t + O(t4 ) (also 0 at
2 t + O(t ) =
12


P

a+2b=n
a,b≥2


t6 +O(t7 ) . For even n ≥ 4, 2b ranges over {4, 6, . . . , n−2},


n−4 3
3
4
4
giving (n − 4)/2 pairs and contributing 12 · n−4
2 t + O(t ) = 4 t + O(t ) (also 0 at n = 4).

• k3 = 1: active for even n ≥ 4 if and only if 3 | n (so n ≥ 6), contributing N (3, q)bn/3 (q 3 ) =
1 3
5
3 t 13|n + O(t ).

14


Combining all six contributions to [t3 ] un (q) for every even n ≥ 4 gives
[t3 ] un (q) = 4 +

3n − 11 1 (n − 4)(n − 5) n − 4 1
− +
+
+ 13|n .
2
2
12
4
3

Since gl(n, q) = 1 − t − t2 + O(t4 ) for all n ≥ 4, we obtain
[t2 ] q n+1 δ(n, q) = [t3 ] un (q) − [t2 ] un (q) − [t1 ] un (q) = [t3 ] un (q) −


and therefore
cn :=

n+2
− 1,
2


n(n − 1)
n2 − 15n + 80 1
− [t2 ] q n+1 δ(n, q) =
− 13|n ,
8
24
3

proving (10) and (11).
For (a), writing n = 2k (k ≥ 2), 24cn = 4k 2 − 30k + 80 − 813|k . Direct evaluation for 2 ≤ k ≤ 7
gives 24cn = 36, 18, 24, 30, 36, 66 (unique minimum 18 at k = 3, i.e. n = 6), while for k ≥ 8 we
have 4k 2 − 30k + 72 = 4k(k − 8) + 2k + 72 ≥ 88 > 18 (this scaled integer inequality is formally
certified in Lean 4.36.0 as cn_global_min_at_6).
For (b), fix α < 1/2 and any even n ≥ 4. By (10), (1 + αt)n − q n+1 δ(n, q) = n(α − 12 )t + On (t2 ),
which is strictly negative for all integers q ≥ q0 (α, n) for a threshold q0 (α, n) depending on α and
n. Likewise, for any fixed odd n ≥ 3 with (n − 1)/(2n) > α, the t1 coefficient is nα − (n − 1)/2 < 0,
yielding failure for all q ≥ q0 (α, n).
For (c), Theorem 1.2 yields R(n, q) < 1 for all q ≥ 2, n ≥ 1, while for fixed n = 6, (10) gives
R(6, q) =

3
1 + 3q −1 + (15/4 − 3/4)q −2 + O(q −3 )
= 1 − q −2 + O(q −3 ) −→ 1
−1
−2
−3
1 + 3q + (15/4)q + O(q )
4

(q → ∞).

Table 2 illustrates the convergence q 2 (1 − R(6, q)) → c6 = 3/4 and records the finite-window
peak ratios computed by verify/hp_check.py over explicit search ranges 1 ≤ n ≤ Nq .
Table 2: Selected values of R(6, q), R(8, q), window maximizer arg max1≤n≤Nq R(n, q) over the
explicit search range Nq , and scaled defect q 2 (1 − R(6, q)) → c6 = 0.75 from verify/hp_check.py
(50-digit working precision).

5

q

Nq

R(6, q)

R(8, q)

arg maxn≤Nq R(n, q)

q 2 (1 − R(6, q))

2
3
5
9
10
14
28
50
100

120
120
115
75
50
30
25
25
20

0.899621000000
0.960655531151
0.983317737182
0.993578373017
0.994626374131
0.997005872466
0.999157378942
0.999720861703
0.999927677576

0.950480377559
0.986543150977
0.989041769261
0.993825448583
0.994624628079
0.996709232082
0.998972857323
0.999645475194
0.999905839274

8
8
8
8
6
6
6
6
6

0.401516
0.354100
0.417057
0.520152
0.537363
0.586849
0.660615
0.697846
0.723224

Exact Decay Rate and Sub-Exponential Asymptotics (Proof of
Theorem 1.4)

We first record a standard elementary lower bound for the necklace polynomial (2).

15


Lemma 5.1. For every integer q ≥ 2 and every integer r ≥ 2,
qr
qr
≤ N (r, q) ≤ .
2r
r
Proof. The upper bound is immediate from (2), as rN (r, q) counts aperiodic q-ary words of length
r, which is at most q r . For the lower bound, (2) gives
⌊r/2⌋

rN (r, q) ≥ q −
r

X

qk = qr −

k=1

q ⌊r/2⌋+1 − q
q ⌊r/2⌋+1
> qr −
.
q−1
q−1

If q ≥ 3 and r ≥ 2, then ⌊r/2⌋ + 1 ≤ r (with equality only at r = 2, where 2N (2, q) = q 2 − q ≥
2 2
1 2
⌊r/2⌋+1 /(q − 1) ≤ q r /2 since q r−1−⌊r/2⌋ ≥ 1 and q − 1 ≥ 2. If
3 q > 2 q ), and for r ≥ 3 we have q
q = 2, direct evaluation gives 2N (2, 2) = 2 = 22 /2 and 3N (3, 2) = 6 > 23 /2, while for r ≥ 4 we
have ⌊r/2⌋ + 1 ≤ r − 1, so 2⌊r/2⌋+1 /(2 − 1) ≤ 2r−1 = 21 2r .
Proof of Theorem 1.4. Fix an integer q ≥ 2, and let n ≥ q 48 (so L := logq n ≥ 48, and in particular
n ≥ 2, where un (q) > 0). Note that for all q ≥ 2,




∞
∞
X
9
1 3Y
3
1
2−j  =
ω(q) ≥ ω(2) = ·
(1 − 2−j ) > 1 −
> ,
2 4 j=3
8
32
4
j=3

so 14 < ω(q) < gl(n, q) < 1 and | log gl(n, q)| < log 4. Part (a) follows immediately from part (b)
upon taking n-th roots and letting n → ∞.
Upper bound. For any ε ∈ (0, 1), set x = e−ε ∈ (0, 1). By nonnegativity of uk (q),
log(q n δ(n, q)) < log un (q) ≤ log Uq (e−ε ) + nε.

(25)

From Theorem 1.1, b(q r ) ≤ 8q −2r for all r ≥ 1 and q ≥ 2, so
−ε

log Uq (e

)=

∞
X

r −rε

N (r, q) log A(q , q e
r

r=1

∞ r
X
q

8q −2r
)≤
log 1 +
r
1 − e−rε
r=1

!

.

Set ε := n−2/3 (logq n)−1 = q −2L/3 /L. Since L ≥ 48 and q ≥ 2, we have ε = q −2L/3 /L ≤ q −32 /48 <
16/(3q 6 ). Hence the unique integer R ≥ 1 defined by
q 2R Rε ≤ 16 < q 2(R+1) (R + 1)ε

(26)

satisfies R ≥ 3 (because q 6 · 3 · ε ≤ 16), and therefore Rε ≤ 16q −2R ≤ 16/64 = 1/4 < 1. Thus for
rε
t
every 1 ≤ r ≤ R, we have rε ≤ 1 and hence 1 − e−rε ≥ 1+rε
≥ rε
2 (using e ≥ 1 + t). By (26),
8q −2r
16
16
R + 1 2(R+1−r) R + 1 2(R+1−r)
≤
=
·q
<
q
.
·
−rε
2r
2(R+1)
1−e
rεq
r
r
(R + 1)εq
Write k = R − r ∈ {0, 1, . . . , R − 1}. Since (R − k)(k + 1) = R + k(R − 1 − k) ≥ R, we have
1
1
k+1
R+1
r = R−k ≤ R and r ≤ 2(k + 1). Therefore,
R
X
qr

8q −2r
log 1 +
r
1 − e−rε
r=1

!

∞


qR X
qR
≤
(k + 1)q −k log 1 + 2(k + 1)q 2k+2 =: K1 (q) ,
R k=0
R

where the series defining K1 (q) converges absolutely for every q ≥ 2.
For the tail r ≥ R +1, using log(1+z) ≤ z and (1−e−rε )−1 ≤ 1+((R +1)ε)−1 < 1+q 2(R+1) /16
from (26),
∞
X
qr

8q −2r
log 1 +
r
1 − e−rε
r=R+1

!

8
q 2(R+1)
≤
1+
R+1
16
≤

8
q2
+
q − 1 2(q − 1)
16

!

!

∞
X
r=R+1

q

−r

8q −R
q 2(R+1)
=
1+
(R + 1)(q − 1)
16

qR
qR
=: K2 (q) .
R
R

!


Moreover, R ≥ L/4: if R < L/4, then R+1 ≤ L/4+1 and 2(R+1) ≤ L/2+2, so q 2(R+1) (R+1)ε ≤
q 2−L/6 (L/4 + 1)/L ≤ 2−6 (13/48)
< 16, contradicting the right inequality of (26). By the left
√
inequality of (26), q R ≤ 4/ Rε, whence
4
n1/3
qR
4
=
32
≤ 3/2 1/2 ≤
.
R
logq n
R ε
(L/4)3/2 n−1/3 L−1/2
Substituting this and nε = n1/3 / logq n into (25) gives the upper bound in (12) with C2 (q) :=
32(K1 (q) + K2 (q)) + 1 for all n ≥ q 48 .
Lower bound. Since n ≥ q 48 ≥ 8q 9 , we may define
r :=


1
n
logq
3
8

 

≥ 3.

Then q 3r ≤ n/8 < q 3(r+1) , so q r > n1/3 /(2q) and r ≤ L/3. Set N := N (r, q). By Lemma 5.1,
qr
qr
2r ≤ N ≤ r ; since r ≥ 3 and q ≥ 2, we have N ≥ ⌈8/6⌉ = 2, so N − 1 ≥ 1.
Choose s ∈ {0, 2, 3, . . . , r + 1} such that r | (n − s) (namely s = r + 1 if n ≡ 1 (mod r), and s =
n mod r otherwise), and set M := (n−s)/r ∈ Z. Since n ≥ 8q 9 ≥ 4,096 and s ≤ r+1 ≤ 13 log2 n+1,
we have s ≤ n/2, so M ≥ n/(2r). Meanwhile N ≤ q r /r ≤ n/(8rq 2r ) ≤ n/(512r) ≤ M/256 and
M ≥ 256N ≥ 512, so M − N − 1 ≥ M/2 ≥ n/(4r).
Q
Since every factor in Uq (x) = d≥1 A(q d , q d xd )N (d,q) has nonnegative coefficients and constant
term 1, retaining only one degree-1 factor and all N degree-r factors gives


un (q) ≥ [xn ] A(q, qx) A(q r , q r xr )N ≥ [xs ]A(q, qx)

N
Y

X


bmi (q r ).

m1 +···+mN =M i=1
m1 ,...,mN ≥2

For every Q ≥ 2 and m ≥ 2, bm (Q) ≥ b2 (Q) = Q/((Q − 1)(Q2 − 1)) > Q−2 , while [x0 ]A(q, qx) =
−N −1
1 > q −2 . The number of compositions of M into N parts each at least 2 is MN
. Using the
−1

A
B
elementary bound B ≥ (A/B) for integers A ≥ B ≥ 1, together with
M −N −1
n/(4r)
n
M −N −1
>
≥ r
= r ≥ 2q 2r ,
N −1
N
q /r
4q
we obtain

M − N − 1 −2rN
2N −1
q
≥ q −2 (2q 2r )N −1 q −2rN = 2r+2 .
N −1
q
!

un (q) ≥ q

−2

Multiplying by gl(n, q) > ω(q) > 1/4 and taking logarithms gives
log(q n δ(n, q)) > N log 2 − (2r + 2) log q + 3 log 2 .


Since r ≤ L/3 and L ≥ 48, the subtracted error satisfies (2r + 2) log q + 3 log 2 ≤ ( 23 L + 5) log q <
r

1/3

L/3

q
n
3 q
L/3−1 ≥ 4L2 log q holds at q = 2, L =
> 4q·(L/3)
= 4q
L log q. Meanwhile N ≥ 2r
2
L . Because q

48 (215 = 32,768 > 4 · 482 = 9,216) and its ratio q L/3−1 /(4L2 log2 q) is strictly increasing in both
L ≥ 48 and q ≥ 2, we have
log 2 q L/3
log 2 q L/3−1
=
·
≥ L log q
4q L
4
L
1/3

2n
for every q ≥ 2 and every n ≥ q 48 . Subtracting this from 3 log
4q
L yields

log(q n δ(n, q)) >

log 2 n1/3
2q logq n

(∀n ≥ q 48 ).

This establishes the lower bound in (12) with C1 (q) := (log 2)/(2q) and completes the proof of
Theorem 1.4.
17


Figure 2: Log-excess log(q n δ(n, q)) evaluated at 50-digit working precision for q ∈ {2, 3, 5}.
1
Left: direct comparison against the linear-in-n Conjecture 3 ceiling n log(1 + 2q
) − log q for
2 ≤ n ≤ 160, illustrating strong sub-exponential separation. Right: pre-asymptotic ratio
log(q n δ(n, q))/(n1/3 / logq n) over 20 ≤ n ≤ 160 (well below both the lower-bound construction start n ≥ 8q 9 and the explicit Theorem 1.4 threshold n∗ (q) = q 48 ).

6

Conclusion

We have unconditionally resolved Conjecture 3 of Glasby and Praeger [8] in every dimension
n ≥ 1 and for every finite field Fq (and its formal continuation δ(n, q) for every integer q ≥ 2,
Theorem 1.2), established exact large-q sharpness of the constant 1/2 together with the closedform fixed-dimension q −2 defect cn = (n2 − 15n + 80)/24 − 13 13|n uniquely minimized at n = 6
(Theorem 1.3), and proved the exact decay rate limn→∞ δ(n, q)1/n = 1/q with explicit two-sided
sub-exponential bounds log(q n δ(n, q)) = Θq (n1/3 / logq n) for all n ≥ q 48 (Theorem 1.4). The
central mechanism is the closed-form local factor (6) derived from the Fine-Herstein nilpotent count,
which replaces partition-level estimates with elementary rational and polynomial majorants whose
cleared-denominator integer positivity is certified both symbolically and in Pure-Init Lean 4.36.0.

A

Reproducibility Manifest and Exact Verification Scope

The complete verification artifacts are archived in the public MIT-licensed repository
https://github.com/lluiseriksson/glasby-praeger-uncyclic-matrices
with LF line endings enforced via .gitattributes, pinned Python dependencies in continuous integration, and file integrity checked after regenerating JSON artifacts via sha256sum -c
SHA256SUMS.
1. Layer 1 (Exact zero-float certificate, verify/verify_zero_float.py): Passes syntactic self-AST audit (0, 0, 0) (zero floating-point literals, zero float() calls, zero floating-point
library imports). Verifies: (i) exact symbolic unc(n, q) for 2 ≤ n ≤ 7 against [8, Table 3]
(and unc(1, q) = 0), exact factorizations of P1 , . . . , P5 , and q = 2 + u positivity for 1 ≤ n ≤ 7
and all q ≥ 2; (ii) all four majorant inequalities in Lemma 3.2 and j ≥ 4 domination in
Lemma 3.3(a,b) (including 2S ∗ /5 < 0.5357 and gl(3, q)(S ∗ )4 /3 < 0.9395 for 9 ≤ q ≤ 13);
(iii) universal q ≥ 28 quadratic positivity (C2 (28 + u) of degree 17 and ∆(28 + u) of degree
34 all positive); (iv) exact tail thresholds ntail (q) for 9 ≤ q ≤ 27 and exact rational Markov
tail thresholds n0 (q) (with τq < 0.30) for 2 ≤ q ≤ 8; (v) pure-integer two-sided directedrounding certification of all 1,204 finite pairs (q, n) with 2 ≤ q ≤ 27 and 1 ≤ n < ntail (q),
18


proving both R(n, q) < 1 and strict maximizer separation Rlow (n∗ , q) > Rup (n, q) (n ̸= n∗ );
(vi) exact Laurent-series verification of cn in (11) for all even 4 ≤ n ≤ 32, and the Theorem 1.4 base threshold arithmetic 215 > 4 · 482 and 9/32 > 1/4. Command: python
verify/verify_zero_float.py (outputs ZERO_FLOAT_ALL_PASS).
2. Layer 2 (High-precision numerical cross-check, verify/hp_check.py): Evaluates
at 50-digit working precision in mpmath: b∞ (Q) < b(Q) at 10 values of Q ∈ [2, 100], peak
ratios R(n, q) on explicit finite search ranges 1 ≤ n ≤ Nq for 14 values of q ∈ [2, 100],
proximity |q 2 (1 − R(6, q)) − 3/4| < 0.03 at q = 100, and finite-sample Markov upper
bounds (with rigorous geometric tail bound for r ≥ 50) at n ∈ {50, 100, 150, 220} (q = 2)
and n ∈ {50, 100, 150, 160} (q = 3). Command: python verify/hp_check.py (outputs
HP_ALL_PASS).
3. Layer 3 (Unit tests and adversarial controls, tests/test_all.py): Executes 7 tests
under pytest -v -W error, including first-principles brute-force matrix enumeration of
M(2, 2) (16 matrices, unc = 2), M(3, 2) (512 matrices, unc = 44), M(2, 3) (81 matrices,
unc = 3), and M(2, 5) (625 matrices, unc = 5); AST, two-sided maximizer, and JSON parity
checks; adversarial sharpness failure at α = 499/1000, n = 4, q = 2000; discriminant sign
change at q = 27 versus q = 28; uniqueness of c6 = 3/4 for even 4 ≤ n ≤ 198; and Lemma 5.1
checks.
4. Layer 4 (Pure-Init Lean 4.36.0 formalization, lean/GlasbyPraeger/Certificates.
lean): Builds cleanly with lake build (-DwarningAsError=true, zero external dependencies, zero sorry, zero admit, and zero native_decide). Running lake env lean
AuditAxioms.lean confirms that all 17 designated theorems (out of 38 declarations including helper lemmas) depend exclusively on standard axioms contained in {propext,
Quot.sound} (zero Classical.choice). Table 3 states the exact integer-variable theorem
verified by each group.
5. Layer 5 (TeX parity and figure generation, verify/make_figures.py and verify/
check_tex_parity.py): Renders Figures 1-2 from 50-digit working-precision series evaluations (converted to float for plotting) and parses Tables 1-3 and the displayed polynomials
P1 , . . . , P5 in paper/main.tex against the JSON certificates and lean/AuditAxioms.lean
using exact rational comparison.

Table 3: Exact inventory of the 17 designated integer-variable theorems machine-checked in
Pure-Init Lean 4.36.0 (Certificates.lean), with axioms ⊆ {propext, Quot.sound}.
Lean theorem identifier

Exact integer-variable statement verified

Paper role

conj3_n1..conj3_n5
bound_b2_poly, bound_binf_poly
bound_G2_poly, bound_G3_const
j4_ratio_shrink, j4_base_lt_one
j_ge_4_domination
quad_c2_pos, quad_disc_pos
quad_all_n_ge_6_pos
cn_global_min_at_6
am_gm_int

Supplied cleared integer Pn (q) > 0, ∀q ∈ Z, q ≥ 2
Cleared cubics > 0 (∀q ∈ Z, q ≥ 6 and q ≥ 14)
Cleared deg-4 (q ≥ 2) and deg-10 (q ≥ 7) > 0
4 < 3 · 104 q 18
Cleared integer 2SP < 50q 3 and gl3,P SP
j
j−1
6
3
j
Inductive gl3,P 2
SP < j!q (10q ) (q ≥ 14, j ≥ 4)
Constructed integer C2 (q) > 0, ∆(q) > 0 (∀q ≥ 28)
Integer quadratic C2 m2 + C1 m + C0 > 0 (q ≥ 28, m ∈ Z)
Supplied scaled 24c2k ≥ 18 with eq. iff k = 3 (k ≥ 2)
Integer AM-GM 4ab ≤ (a + b)2 , ∀a, b ∈ Z

Lemma 3.1
Lemma 3.2(i,ii)
Lemma 3.2(iii,iv)
Lemma 3.3(a)
Lemma 3.3(a)
Lemma 3.5
Lemma 3.5
Theorem 1.3(a)
Lemma 3.4

References
[1] S. Brown, M. Giudici, S. P. Glasby, and C. E. Praeger, Proportion of cyclic matrices in
maximal reducible matrix algebras, J. Algebra 369 (2012), 360-368.
19


[2] B. P. Corr, T. Popiel, and C. E. Praeger, Nilpotent-independent sets and estimation in matrix
algebras, LMS J. Comput. Math. 18 (2015), no. 1, 404-418.
[3] B. P. Corr and C. E. Praeger, Primary cyclic matrices in irreducible matrix subalgebras,
J. Group Theory 21 (2018), no. 4, 667-694.
[4] N. J. Fine and I. N. Herstein, The probability that a matrix be nilpotent, Illinois J. Math. 2
(1958), no. 4A, 499-504.
[5] J. E. Fulman, Cycle indices for the finite classical groups, J. Group Theory 2 (1999), no. 3,
251-289.
[6] J. E. Fulman, P. M. Neumann, and C. E. Praeger, A Generating Function Approach to the
Enumeration of Matrices in Classical Groups over Finite Fields, Mem. Amer. Math. Soc.
176, no. 830, Amer. Math. Soc., Providence, RI, 2005.
[7] S. P. Glasby, The Meat-axe and f -cyclic matrices, J. Algebra 300 (2006), no. 1, 77-90.
[8] S. P. Glasby and C. E. Praeger, Towards an efficient Meat-axe algorithm using f -cyclic
matrices: The density of uncyclic matrices in M(n, q), J. Algebra 322 (2009), no. 3, 766-790.
[9] D. F. Holt and S. Rees, Testing modules for irreducibility, J. Austral. Math. Soc. Ser. A 57
(1994), no. 1, 1-16.
[10] J. P. S. Kung, The cycle structure of a linear transformation over a finite field, Linear Algebra
Appl. 36 (1981), 141-155.
[11] P. M. Neumann and C. E. Praeger, Cyclic matrices over finite fields, J. London Math. Soc.
(2) 52 (1995), no. 2, 263-284.
[12] P. M. Neumann and C. E. Praeger, Cyclic matrices and the MEATAXE, in Groups and
Computation, III (Columbus, OH, 1999), Ohio State Univ. Math. Res. Inst. Publ. 8, de
Gruyter, Berlin, 2001, pp. 291-300.
[13] R. A. Parker, The computer calculation of modular characters (the Meat-Axe), in Computational Group Theory, Academic Press, London, 1984, pp. 267-274.
[14] R. Stong, Some asymptotic results on finite vector spaces, Adv. in Appl. Math. 9 (1988),
no. 2, 167-199.
[15] G. E. Wall, Counting cyclic and separable matrices over a finite field, Bull. Austral. Math.
Soc. 60 (1999), no. 2, 253-284.

20
