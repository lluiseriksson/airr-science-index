# The Nazarov-Shcheglova Conjecture for Sharp One-Dimensional Sobolev Inequalities: Complete L^2 and Second-Order Theory, Quantitative Stability, and the L^1 Constant Identity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3BADM8NJY39VGA5B/](https://airr.science/papers/ARR-2026-3BADM8NJY39VGA5B/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3BADM8NJY39VGA5B/ARR-2026-3BADM8NJY39VGA5B-v1.pdf](https://airr.science/papers/ARR-2026-3BADM8NJY39VGA5B/ARR-2026-3BADM8NJY39VGA5B-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3BADM8NJY39VGA5B` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Analysis, Functional Analysis
- **Keywords:** Nazarov-Shcheglova conjecture, sharp Sobolev inequality, polyharmonic Green function, Boggio formula, quantitative stability, B-splines, Dubins theorem, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.25/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263badm8njy39vga5b.v1](https://n2t.net/ark:/77985/a1arr20263badm8njy39vga5b.v1)

## How to Cite

> Lluis Eriksson (2026). The Nazarov-Shcheglova Conjecture for Sharp One-Dimensional Sobolev Inequalities: Complete L^2 and Second-Order Theory, Quantitative Stability, and the L^1 Constant Identity. AIRR.SCIENCE, ARR-2026-3BADM8NJY39VGA5B (v1). https://airr.science/papers/ARR-2026-3BADM8NJY39VGA5B/

```bibtex
@article{arr_2026_3badm8njy39vga5b,
  author  = {Lluis Eriksson},
  title   = {{The Nazarov-Shcheglova Conjecture for Sharp One-Dimensional Sobolev Inequalities: Complete L^2 and Second-Order Theory, Quantitative Stability, and the L^1 Constant Identity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3BADM8NJY39VGA5B (v1)},
  url     = {https://airr.science/papers/ARR-2026-3BADM8NJY39VGA5B/},
}
```

## Abstract

For integers n > k >= 0 and 1 <= p, q <= infty, let lambda_3(n, k, p, q) denote the sharp constant in the one-dimensional Sobolev inequality ||u^(k)||_{L^q(0,1)} <= lambda_3(n,k,p,q) ||u^(n)||_{L^p(0,1)} on the Dirichlet Sobolev space W_p^n-zero(0,1). A. I. Nazarov and A. P. Shcheglova (Proc. Steklov Inst. Math. 331, 2025) conjectured that lambda_3(n,1,p,1) = 2 lambda_3(n,0,p,infty) for all n >= 2 and 1 <= p <= infty, with coincident midpoint-symmetric extremizers; M. Jleli and B. Samet (2026) previously settled the single higher-order case (n,p) = (3,2). We establish the Nazarov-Shcheglova conjecture across three infinite families with self-contained, elementary, computer-free analytic proofs: (1) For p = 2 and all n >= 2, lambda_3(n,1,2,1) = 2 lambda_3(n,0,2,infty) = 1 / (4^(n-1) (n-1)! sqrt(2n-1)), with unique (up to scaling) extremizer u_{*,n}(x) = G_n(2x-1, 0), strictly positive, symmetric about x = 1/2, and strictly unimodal, proved via a self-contained derivation of Boggio's 1D Green's function, exact odd-even parity orthogonality, a universal 4m^2 - (4m^2 - 1) = 1 origin cancellation yielding K_even^(n)(0,0)/W_n'(0) = 1/(2n-2), and an explicit two-piece Cauchy-Schwarz contraction theta_n < 1 (theta_n = 94/(15(2n-3)) <= 94/105 for n >= 5, theta_4 = 478813/518400, theta_3 = 3/4); (2) Explicit dual and primal quantitative stability inequalities for p = 2 and all n >= 3 with strict margin 1 - theta_n > 0; (3) For p = 1 and all n >= 2, the complete constant identity lambda_3(n,1,1,1) = 2 lambda_3(n,0,1,infty) via weak-* compactification to M([0,1]) cap P_{n-1}^perp, Helly/BV strong L^1-continuity, Bauer's maximum principle, Dubins's extreme-point theorem, Curry-Schoenberg B-spline unimodality, strict non-attainment of both suprema in W_1^n-zero(0,1), and exact symmetric evaluations lambda_3(2,1,1,1) = 1/4 and lambda_3(3,1,1,1) = (3 - 2 sqrt(2))/8; and (4) For n = 2 and all 1 <= p <= infty, lambda_3(2,1,p,1) = 2 lambda_3(2,0,p,infty) = 1/(4(p'+1)^(1/p')) with unique symmetric unimodal extremizers for 1 < p <= infty. Core algebraic, SOS, inductive Bernoulli, and rational contraction steps are additionally certified by 12/12 AST-pure exact-Q checks, 56/56 constructive Init-only Lean 4.36.0 theorems (zero sorry, zero Classical.choice), and 8/8 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-3BADM8NJY39VGA5B v1 [math.CA] 13 Dec 2026

The Nazarov–Shcheglova Conjecture
for Sharp One-Dimensional Sobolev Inequalities:
Complete L2 and Second-Order Theory, Quantitative
Stability,
and the L1 Constant Identity
Lluis Eriksson
Independent Researcher, Eriksson Laboratory
lluis@erikssonlab.org

December 8, 2026

Abstract
For integers n > k ≥ 0 and 1 ≤ p, q ≤ ∞, let λ3 (n, k, p, q) denote the sharp constant in the
one-dimensional Sobolev inequality
∥u(k) ∥Lq (0,1) ≤ λ3 (n, k, p, q) ∥u(n) ∥Lp (0,1) ,

u ∈ W̊pn (0, 1),

on the space W̊pn (0, 1) = {u ∈ Wpn (0, 1) : u(j) (0) = u(j) (1) = 0 for 0 ≤ j ≤ n−1}. A. I. Nazarov
and A. P. Shcheglova (Proc. Steklov Inst. Math. 331, 2025) conjectured that λ3 (n, 1, p, 1) =
2λ3 (n, 0, p, ∞) for all n ≥ 2 and 1 ≤ p ≤ ∞, with coincident midpoint-symmetric extremizers;
recently, Jleli and Samet (2026) settled the single higher-order case (n, p) = (3, 2).
We establish the Nazarov–Shcheglova conjecture across three infinite families with fully
self-contained, elementary, computer-free analytic proofs (leaving only the non-Hilbert interior
n ≥ 3, p ∈ (1, ∞] \ {2} open):
1. All n ≥ 2 for p = 2 (Theorem 1.1): We prove that for every n ≥ 2,
λ3 (n, 1, 2, 1) = 2 λ3 (n, 0, 2, ∞) =

1
√
,
4n−1 (n − 1)! 2n − 1

and that equality holds if and only if u is a scalar multiple of the explicit polyharmonic
Dirichlet Green’s function u∗,n (x) = Gn (2x − 1, 0), which is strictly positive on (0, 1),
symmetric about x = 1/2, strictly unimodal, and coincides with the unique extremizer of
λ3 (n, 0, 2, ∞). The proof combines a new elementary derivation of Boggio’s 1D Green’s
function integral, exact odd–even parity orthogonality, a universal algebraic cancellation
(n)
4m2 − (4m2 − 1) = 1 yielding the exact origin ratio Keven (0, 0)/Wn′ (0) = 1/(2n − 2), and
a two-piece Bernoulli/Cauchy–Schwarz contraction bound θn < 1 (θn = 94/(15(2n − 3)) ≤
94/105 for all n ≥ 5, θ4 = 478813/518400, θ3 = 3/4).
2. Quantitative stability for p = 2 and all n ≥ 3 (Theorem 1.2): The strict contraction
margin 1 − θn > 0 yields explicit dual and primal quantitative stability inequalities
controlling both sign-asymmetry and L2 -distance of u(n) from the extremal line.
3. Constant identity for all n ≥ 2 at p = 1 (Theorem 1.3): Via weak-∗ compactification
⊥
to M([0, 1]) ∩ Pn−1
, shrink-and-mollify density, Bauer’s maximum principle, Dubins’s
extreme-point theorem, Curry–Schoenberg B-spline identification, and a generalized Rolle
sign-change argument, we prove the constant identity λ3 (n, 1, 1, 1) = 2λ3 (n, 0, 1, ∞) for
every n ≥ 2, establish strict non-attainment of both suprema in W̊1n (0, 1), characterize
˚ n ([0, 1]) as unimodal B-splines, and obtain the exact symmetric
extreme maximizers in BV
√
values λ3 (2, 1, 1, 1) = 1/4 and λ3 (3, 1, 1, 1) = (3 − 2 2)/8.

1


4. Second order n = 2 for all 1 ≤ p ≤ ∞ (Theorem 1.4): A short connected-component
′
Poincaré scaling argument establishes λ3 (2, 1, p, 1) = 2λ3 (2, 0, p, ∞) = 1/ 4(p′ + 1)1/p
with unique symmetric unimodal extremizers for 1 < p ≤ ∞.
All core algebraic, sum-of-squares, inductive Bernoulli, parity, and rational contraction steps
are additionally backed by an independent three-layer verification suite: 12/12 AST-pure
exact-Q certificates, 56/56 constructive Init-only Lean 4.36.0 theorems (zero sorry, zero
Classical.choice), and 8/8 adversarial pytest checks.

MSC 2020: 26D10 (Primary); 34B27, 46E35, 41A15, 49K15 (Secondary).
Keywords: Sharp Sobolev inequalities, Nazarov–Shcheglova conjecture, polyharmonic Green’s
function, Boggio’s formula, quantitative stability, B-splines, Dubins’s theorem, Lean 4 formalization.

1

Introduction and Main Results

Determining sharp constants, symmetry properties, and extremizers for one-dimensional Sobolev
and Steklov-type inequalities has a rich classical lineage connecting calculus of variations, approximation theory, and higher-order boundary value problems [2, 10, 9, 8]. For integers n > k ≥ 0
and exponents 1 ≤ p, q ≤ ∞, consider the zero-boundary Sobolev space
W̊pn (0, 1) :=


u ∈ Wpn (0, 1) : u(j) (0) = u(j) (1) = 0 for all 0 ≤ j ≤ n − 1

and the optimal embedding constant (in the notation of [8, 7])
λ3 (n, k, p, q) :=

∥u(k) ∥Lq (0,1)
.
(n) ∥ p
L (0,1)
u∈W̊ n (0,1)\{0} ∥u
sup

(1.1)

p

Since any u ∈ W̊pn (0, 1) satisfies u(0) = u(1) = 0, the fundamental theorem of calculus gives for
every x0 ∈ (0, 1),
|u(x0 )| ≤

Z x0
0

′

|u (t)| dt,

|u(x0 )| ≤

Z 1
x0

|u′ (t)| dt,

and summing the two bounds immediately yields the universal total-variation inequality
2 ∥u∥L∞ (0,1) ≤ ∥u′ ∥L1 (0,1) ,

hence

λ3 (n, 1, p, 1) ≥ 2 λ3 (n, 0, p, ∞),

(1.2)

with equality in 2∥u∥L∞ = ∥u′ ∥L1 if and only if u is unimodal (i.e., monotone on [0, x0 ] and of
opposite monotonicity on [x0 , 1] for some x0 ∈ (0, 1), equivalently u′ changes sign at most once in
(0, 1)).
In their survey of one-dimensional Steklov-type and Sobolev inequalities [8], A. I. Nazarov and
A. P. Shcheglova conjectured that the trivial inequality (1.2) is in fact always sharp:
Nazarov–Shcheglova Conjecture. For every integer n ≥ 2 and every 1 ≤ p ≤ ∞,
λ3 (n, 1, p, 1) = 2 λ3 (n, 0, p, ∞),
and the corresponding extremal functions coincide and are symmetric about the midpoint
x = 1/2.
Unlike second-order problems where symmetric decreasing rearrangement applies, for higher orders
n ≥ 3 rearrangement destroys higher derivatives u(n) and oscillatory sign-changes of u′ cannot be
eliminated by elementary symmetrization. Very recently, M. Jleli and B. Samet [7] settled the
first higher-order case (n, p) = (3, 2) by reducing the problem to a moment-constrained operator
norm on (−1, 1) and analyzing its odd–even adjoint decomposition, obtaining λ3 (3, 1, 2, 1) = 321√5 .
2


However, their weak-L2 estimate was tailored specifically to the cubic kernel of n = 3, leaving all
orders n ≥ 4 for p = 2, as well as the endpoint p = 1, completely open.
The purpose of this paper is to completely resolve the Nazarov–Shcheglova conjecture across
three infinite families—every Sobolev order n ≥ 2 in the Hilbert regime p = 2, every Sobolev
order n ≥ 2 in the endpoint regime p = 1, and every exponent 1 ≤ p ≤ ∞ in the second-order
regime n = 2—and to establish explicit quantitative stability for all n ≥ 3 at p = 2. Every proof
in Sections 2–6 is completely self-contained and computer-free.

1.1

Main Theorems

For each integer m ≥ 1, let Gm : [−1, 1]2 → R denote the Dirichlet Green’s function of the
d2m
2m-th order polyharmonic operator (−1)m dx
2m on (−1, 1) with homogeneous boundary conditions
∂xj Gm (±1, y) = 0 for 0 ≤ j ≤ m − 1. In Section 2 we give an eight-line self-contained proof of
Boggio’s one-dimensional integral formula [2]:
Gm (x, y) =

1
m
4 ((m − 1)!)2

Z (1−x2 )(1−y2 )
p

0

wm−1
dw,
(x − y)2 + w

x, y ∈ [−1, 1].

(1.3)

Theorem 1.1 (Complete resolution for p = 2 and all n ≥ 2). For every integer n ≥ 2 and every
u ∈ W̊2n (0, 1),
1
√
∥u′ ∥L1 (0,1) ≤ n−1
∥u(n) ∥L2 (0,1) .
(1.4)
4
(n − 1)! 2n − 1
Consequently, for every n ≥ 2,
λ3 (n, 1, 2, 1) = 2 λ3 (n, 0, 2, ∞) =

1
4n−1 (n − 1)!

√

2n − 1

(1.5)

.

Moreover, equality holds in (1.4) if and only if u = c u∗,n for some c ∈ R, where
u∗,n (x) := Gn (2x − 1, 0) =

1
n
4 ((n − 1)!)2

Z 4x(1−x)

wn−1
dw
(2x − 1)2 + w

(1.6)

p

0

is strictly positive on (0, 1), symmetric about x = 1/2, strictly increasing on (0, 1/2), strictly
decreasing on (1/2, 1), and coincides with the unique (up to scaling) extremizer of λ3 (n, 0, 2, ∞).
The key discovery driving Theorem 1.1 is that after passing to the dual operator Rn :

(n)
L∞ (−1, 1) → L2 (−1, 1), the odd-sector kernel Kodd (x, y) = 2 Gn−1 (x, y) − Gn−1 (x, −y) is
(n)

strictly positive on (0, 1)2 by one line from (1.3), while the even-sector diagonal Keven (x, x)
exhibits an exact algebraic cancellation 4m2 − (4m2 − 1) = 1 (m = n − 1) at the origin. Combined
with the exact Leibniz derivative identity Wn (x) = −4 ∂x Gn (x, 0) for the odd-kernel weight
R
(n)
Wn (x) := 01 Kodd (x, y) dy, this gives the universal origin ratio
(n)

Keven (0, 0)
1
=
Wn′ (0)
2(n − 1)

(∀ n ≥ 2),
(n)

and a two-piece disjoint Cauchy–Schwarz contraction ⟨b, Keven b⟩ ≤ θn 01 |b(x)| Wn (x) dx with an
explicit uniform constant θn < 1 for every n ≥ 3.
Because the contraction margin 1 − θn > 0 is strictly positive (in fact 1 − θn = 1 − O(1/n) → 1
as n → ∞), our proof immediately delivers explicit quantitative stability in the spirit of modern
sharp stability theory [4, 6].
R

Theorem 1.2 (Quantitative stability for p = 2 and all n ≥ 3). Let n ≥ 3, set Λn := λ3 (n, 1, 2, 1) =
1 √
, and define the explicit rational contraction constants
4n−1 (n−1)! 2n−1
3
θ3 := ,
4

θ4 :=

478813
,
518400

θn :=

94
15(2n − 3)

which satisfy θn < 1 for all n ≥ 3. Let Rn and Wn be as in Section 2.
3

(n ≥ 5),

(1.7)


(a) Dual stability: For every measurable σ : (−1, 1) → [−1, 1], writing σodd (x) = 12 (σ(x)−σ(−x))
on (0, 1),
∥Rn sgn ∥2L2 (−1,1) − ∥Rn σ∥2L2 (−1,1) ≥ (1 − θn )

Z 1
0

1 − |σodd (x)| Wn (x) dx


ZZ

+ 2

(n)

{σodd (x)σodd (y)<0}

Kodd (x, y) |σodd (x)σodd (y)| dx dy. (1.8)

(b) Primal stability: For every nonzero u ∈ W̊2n (0, 1), let σu (s) := sgn u′ ( 1+s
2 ) (taking value +1
′
′
′
where u = 0), let S+ (u) := {x ∈ (0, 1/2) : u (x) u (1 − x) > 0} be the monotonicity-asymmetry
set, and set v̂σu (x) := 21/2 (Rn σu )(2x − 1)/∥Rn σu ∥L2 (−1,1) (so ∥v̂σu ∥L2 (0,1) = 1). Then


1 − θn
Λn ∥u(n) ∥L2 (0,1) − ∥u′ ∥L1 (0,1) ≥ 2n−1
2
Λn

Z
S+ (u)

!

Wn (1 − 2x) dx ∥u(n) ∥L2 (0,1)
2

∥u′ ∥L1 (0,1)
u(n)
. (1.9)
− v̂σu
+
2
∥u(n) ∥L2 (0,1)
L2 (0,1)
Turning to the endpoint p = 1, a completely different geometric mechanism—extreme points of
moment-constrained Radon measures and the variation-diminishing property of Curry–Schoenberg
B-splines—resolves the constant identity for all orders n ≥ 2.
Theorem 1.3 (Complete resolution of the constant identity for p = 1 and all n ≥ 2). For every
integer n ≥ 2,
λ3 (n, 1, 1, 1) = 2 λ3 (n, 0, 1, ∞).
(1.10)
Moreover, neither supremum is attained in W̊1n (0, 1), whereas in the weak-∗ closure
˚ n ([0, 1]) :=
BV

n

uµ (x) =

1
(n − 1)!

Z
[0,x]

(x − t)n−1 dµ(t) : µ ∈ M([0, 1]), µ ⊥ Pn−1

o

˚ n ([0, 1]) is unimodal and also
both suprema are attained, every maximizer of λ3 (n, 1, 1, 1) in BV
maximizes λ3 (n, 0, 1, ∞), and every extreme maximizer is a Curry–Schoenberg B-spline supported
on n + 1 knots 0 = t0 < t1 < · · · < tn = 1. In particular,
√
1
3−2 2
λ3 (2, 1, 1, 1) = ,
λ3 (3, 1, 1, 1) =
.
4
8
Finally, for completeness and to establish the base case n = 2 of Theorem 1.1 uniformly across
all exponents p, we provide a short self-contained proof for n = 2 and all 1 ≤ p ≤ ∞.
Theorem 1.4 (Second order n = 2 for all 1 ≤ p ≤ ∞). For every 1 ≤ p ≤ ∞ with Hölder
′
conjugate p′ = p/(p − 1) (setting (p′ + 1)1/p = 1 at p = 1 and 2 at p = ∞),
λ3 (2, 1, p, 1) = 2 λ3 (2, 0, p, ∞) =

1
4 (p′ + 1)1/p′

.

(1.11)

For 1 < p ≤ ∞, equality holds if and only if u is a scalar multiple of the unique symmetric unimodal
′
function u∗,2,p ∈ W̊p2 (0, 1) defined by u′′∗,2,p (x) = sgn( 14 − x) | 14 − x|p −1 on [0, 1/2] (interpreting
|t|0 = 1 at p = ∞) and u∗,2,p (1 − x) = u∗,2,p (x).
Remark 1.5 (Prior art and relation to the open interior). Theorem 1.1 extends the single
case (n, p) = (3, 2) of Jleli–Samet [7] to all n ≥ 2 while also yielding a shorter, closed-form
proof for n = 3. The second-order sharp constants in Theorem 1.4 belong to the classical 1D
Poincaré–Sobolev literature surveyed in [8]; we include a six-line connected-component proof so
that Theorem 1.1 is 100% self-contained for all n ≥ 2. As illustrated in Figure 3, the remaining
open part of the Nazarov–Shcheglova conjecture is the interior n ≥ 3, p ∈ (1, ∞] \ {2}; we discuss
the structural obstruction and formulate concrete open problems in Section 7.
4


2

Hilbert Duality, Boggio’s 1D Green’s Function, and Parity
Orthogonality

In this section we set up the dual operator formulation on (−1, 1) for arbitrary n ≥ 2, give a
completely self-contained proof of Boggio’s 1D Green’s function formula (1.3), and establish exact
odd–even parity orthogonality and strict positivity of the odd-sector kernel.

2.1

Rescaling to (−1, 1) and Dual Formulation

For u ∈ W̊pn (0, 1), define U (s) := u 1+s
for s ∈ [−1, 1]. Then U ∈ W̊pn (−1, 1) satisfies U ′ (s) =
2


1 ′ 1+s
′
′
and U (n) (s) = 2−n u(n) 1+s
2u
2
2 , so ∥U ∥L1 (−1,1) = ∥u ∥L1 (0,1) , ∥U ∥L∞ (−1,1) = ∥u∥L∞ (0,1) ,
and ∥U (n) ∥Lp (−1,1) = 2−(n−1/p) ∥u(n) ∥Lp (0,1) . Consequently,


λ3 (n, 1, p, 1) = 2−(n−1/p)

∥U ′ ∥L1 (−1,1)
,
(n) ∥ p
L (−1,1)
U ∈W̊ n (−1,1)\{0} ∥U
sup

p

λ3 (n, 0, p, ∞) = 2

−(n−1/p)

(2.1)

∥U ∥L∞ (−1,1)
sup
.
(n) ∥ p
L (−1,1)
U ∈W̊ n (−1,1)\{0} ∥U
p

By Taylor’s theorem with integral remainder, a function g ∈ Lp (−1, 1) equals U (n) for a (unique)
U ∈ W̊pn (−1, 1) if and only if g is orthogonal to the space Pn−1 of polynomials of degree at most
n − 1:
Z
1

−1

tj g(t) dt = 0

(0 ≤ j ≤ n − 1),

in which case
U (x) =

1
(n − 1)!

Z x
−1

(x − t)n−1 g(t) dt,

U ′ (x) =

1
(n − 2)!

Z x
−1

(x − t)n−2 g(t) dt.

(2.2)

For any σ ∈ L∞ (−1, 1) with ∥σ∥L∞ (−1,1) ≤ 1, Fubini’s theorem gives
Z 1
−1

′

σ(x) U (x) dx =

Z 1
−1

1
(Tn σ)(t) :=
(n − 2)!

g(t) (Tn σ)(t) dt,

Z 1
t

(x − t)n−2 σ(x) dx.

⊥
Let p′ = p/(p−1) be the Hölder conjugate of p. By Hahn–Banach duality (between Lp (−1, 1)∩Pn−1
′
and its dual Lp (−1, 1)/Pn−1 for 1 ≤ p < ∞, and between the predual L1 (−1, 1)/Pn−1 and its
⊥
dual L∞ (−1, 1) ∩ Pn−1
for p = ∞),

∥U ′ ∥L1 (−1,1) =

sup
U ∈W̊pn (−1,1)
∥U (n) ∥Lp (−1,1) ≤1

sup

inf

∥σ∥L∞ (−1,1) ≤1 P ∈Pn−1

∥Tn σ − P ∥Lp′ (−1,1)

=

sup
∥F (n−1) ∥L∞ (−1,1) ≤1

En−1 (F )Lp′ (−1,1) , (2.3)

where En−1 (F )Lp′ (−1,1) := inf P ∈Pn−1 ∥F − P ∥Lp′ (−1,1) is the best polynomial approximation
′

error in Lp (−1, 1). For the single-sign-change test function σ0 (x) := sgn(x), since 2(−t)n−1
=
+
n−1
n−1
n−2
(−1)
(t
−t
|t|), one computes directly
(Tn sgn)(t) =

n−1
(−t)+
(1 − t)n−1
tn−2 |t|
−2
≡ (−1)n−1
(n − 1)!
(n − 1)!
(n − 1)!

(mod Pn−1 ),

n−2

|t|
so setting Ψn (t) := t(n−1)!
yields

inf

P ∈Pn−1

∥Tn sgn −P ∥Lp′ (−1,1) = En−1 (Ψn )Lp′ (−1,1) = 2 En−1
5

n−1
(−t)+
(n − 1)!

!

.
Lp′ (−1,1)

(2.4)


Specializing now to p = 2, let Πn−1 : L2 (−1, 1) → Pn−1 be the orthogonal projection onto
Pn−1 , and define the bounded linear operator
Rn : L2 (−1, 1) → L2 (−1, 1),

Rn σ := (I − Πn−1 ) Tn σ.

(2.5)

sup

(2.6)

By (2.1) and (2.3),
λ3 (n, 1, 2, 1) = 2−(n−1/2)

2.2

∥σ∥L∞ (−1,1) ≤1

∥Rn σ∥L2 (−1,1) .

Self-Contained Proof of Boggio’s 1D Formula and Identification of Rn∗ Rn

Lemma 2.1 (Boggio’s 1D polyharmonic Green’s function). For every integer m ≥ 1, the symmetric
d2m
kernel Gm : [−1, 1]2 → R defined by (1.3) is the unique Dirichlet Green’s function of (−1)m dx
2m
on (−1, 1); that is, for every fixed y ∈ (−1, 1):
(i) Gm (·, y) ∈ C 2m−2 ([−1, 1]) and ∂x2m Gm (x, y) = 0 for all x ∈ (−1, 1) \ {y};
(ii) ∂xj Gm (±1, y) = 0 for all 0 ≤ j ≤ m − 1;
(iii) (−1)m ∂x2m−1 Gm (y + , y) − ∂x2m−1 Gm (y − , y) = 1.


1
Consequently, for every f ∈ L2 (−1, 1), the function w(x) := −1
Gm (x, y) f (y) dy is the unique
R
R1
1
m
m
(2m)
weak solution in W̊2 (−1, 1) of (−1) w
= f , and satisfies −1 (w(m) (x))2 dx = −1
w(x)f (x) dx.

R

Proof.
Fix y ∈ (−1, 1). For x ∈ [y, 1], perform the strictly increasing substitution w = s s + 2(x −

y) as s runs from 0 to (1 − x)(1 + y). At the upper endpoint,
s + 2(x − y) = (1 − x)(1 + y) + 2(x − y) = (1 + x)(1 − y),
so w = (1 − x2 )(1 − y 2 ) (reflectingp
the algebraic identity (x − y)2 + (1 − x2 )(1 − y 2 ) = (1 − xy)2 ).
Moreover dw = 2(s + x − y) ds = 2 (x − y)2 + w ds, hence √ dw 2
= 2 ds. Thus, for x ∈ [y, 1],
(x−y) +w

Gm (x, y) = P+ (x) :=

1
2m−1
2
((m − 1)!)2

Z (1−x)(1+y)
0

m−1

sm−1 s + 2(x − y)

ds.

(2.7)

Setting s = (1 − x)(1 + y) r (r ∈ [0, 1]) pulls out (1 − x)m and leaves an integrand polynomial of
degree m − 1 in x, so P+ (x) is a polynomial of degree 2m − 1 in x divisible by (1 − x)m . This
immediately gives ∂x2m P+ ≡ 0 and ∂xj P+ (1) = 0 for 0 ≤ j ≤ m − 1.
By the manifest symmetry Gm (x, y) = Gm (y, x) of (1.3), for x ∈ [−1, y] we obtain Gm (x, y) =
P− (x), where
P− (x) :=

1
2m−1
2
((m − 1)!)2

Z (1+x)(1−y)
0

m−1

sm−1 s + 2(y − x)

ds

is a polynomial of degree 2m − 1 divisible by (1 + x)m , yielding ∂x2m P− ≡ 0 and ∂xj P− (−1) = 0 for
0 ≤ j ≤ m − 1.
To verify C 2m−2 matching and the unit jump at x = y, substitute s = s̃ + 2(x − y) in P− (x):
the limits [0, (1 + x)(1 − y)] map to [2(y − x), (1 − x)(1 + y)] with the exact same integrand
s̃m−1 (s̃ + 2(x − y))m−1 . Subtracting therefore yields
P+ (x) − P− (x) =

1
2m−1
2
((m − 1)!)2

Z 2(y−x)
0

Putting s = 2(y − x) r (r ∈ [0, 1]) and using the Beta integral
gives
P+ (x) − P− (x) =

m−1

sm−1 s + 2(x − y)

ds.

R 1 m−1
2
(1 − r)m−1 dr = ((m−1)!)
0 r
(2m−1)!

2
(2(y − x))2m−1
(−1)m (x − y)2m−1
m−1 ((m − 1)!)
(−1)
=
.
22m−1 ((m − 1)!)2
(2m − 1)!
(2m − 1)!

6

(2.8)


(j)

(j)

Differentiating (2.8) j times at x = y gives P+ (y) − P− (y) = 0 for all 0 ≤ j ≤ 2m − 2 and
(2m−1)
(2m−1)
(−1)m (P+
(y) − P−
(y)) = 1, proving (i)–(iii). Integration by parts m times against any
R1
R1
test function φ ∈ W̊2m (−1, 1) confirms −1
w(m) φ(m) dx = −1
f φ dx, completing the proof.
Proposition 2.2 (Green’s representation of K (n) := Rn∗ Rn and exact value of λ3 (n, 0, 2, ∞)). Let
n ≥ 2 and set m := n − 1 ≥ 1.
(1−x2 )m
(2m)!

22m+1 (m!)2
−1 ϕn (x) dx = (2m)!(2m+1)! . Then the
self-adjoint positive semidefinite operator K (n) := Rn∗ Rn : L2 (−1, 1) → L2 (−1, 1) is the

R1

(a) Let ϕn (x) :=

−1 Gm (x, y) dy =

and Iϕ,n :=

R1

integral operator with symmetric kernel
K (n) (x, y) = Gm (x, y) −

ϕn (x) ϕn (y)
,
Iϕ,n

x, y ∈ [−1, 1].

(2.9)

(b) For every x ∈ [−1, 1], the diagonal of Gn is
Gn (x, x) =

(1 − x2 )2n−1
.
22n−1 ((n − 1)!)2 (2n − 1)

Consequently,
λ3 (n, 0, 2, ∞) =

1

(2.10)

,
(2.11)
2n − 1
and the unique (up to nonzero scalar multiples) extremizer of λ3 (n, 0, 2, ∞) on (0, 1) is
u∗,n (x) = Gn (2x − 1, 0).
2 · 4n−1 (n − 1)!

√

⊥
Proof. (a) For any σ ∈ L2 (−1, 1), set v := Rn σ ∈ Pn−1
and w := Rn∗ v = K (n) σ. For any
2
η ∈ L (−1, 1),

⟨w, η⟩L2 (−1,1) = ⟨v, (I − Πn−1 )Tn η⟩L2 (−1,1) = ⟨v, Tn η⟩L2 (−1,1)
=

1
η(x)
(m − 1)!
−1

Z 1


Z x
−1

(x − t)

m−1


v(t) dt dx.

Rx

1
Hence w(x) = (m−1)!

m−1 v(t) dt. Because v ⊥ P
n−1 = Pm , evaluating at x = 1 gives
−1 (x − t)
(j)
(j)
w (1) = 0 for 0 ≤ j ≤ m − 1 (as w (−1) = 0 holds automatically), so w ∈ W̊2m (−1, 1), and
integrating by parts m times against tm gives

0 =

Z 1

m

t w
−1

(m)

(t) dt = (−1) m!
m

Z 1
−1

w(t) dt =⇒

Z 1
−1

w(t) dt = 0.

Moreover, since v = Tn σ − Πn−1 Tn σ and (Tn σ)(m) = (−1)m σ, taking m weak derivatives yields
(−1)m w(2m) = (−1)m
v (m) = σ − c0 , where c0 :=R (−1)m (Πn−1 Tn σ)(m) ∈ R is a constant. By
R1
1
Lemma 2.1, w(x) = −1 Gm (x, y)(σ(y) − c0 ) dy = −1
Gm (x, y)σ(y) dy − c0 ϕn (x), where ϕn (x) =
R
(1−x2 )m
m (2m) ≡ 1 and ϕ ∈ W̊ m (−1, 1). Enforcing 1 w(x) dx = 0 determines
n
2
−1
(2m)! satisfies (−1) ϕn
22m+1 (m!)2
−1 R 1
1 R1
2
m
c0 = Iϕ,n −1 ϕn (y)σ(y) dy (with Iϕ,n = (2m)! −1 (1 − x ) dx = (2m)!(2m+1)! ), proving (2.9).

(b) Setting y = x in (1.3) (with n in place of m) immediately yields
Gn (x, x) =

1
n
4 ((n − 1)!)2

Z (1−x2 )2
0

wn−3/2 dw =

(1 − x2 )2n−1
.
22n−1 ((n − 1)!)2 (2n − 1)

For any U ∈ W̊2n (−1, 1) and any x0 ∈ (−1, 1), Lemma 2.1 and Cauchy–Schwarz give
|U (x0 )| =

Z 1
−1

∂yn Gn (x0 , y) U (n) (y) dy

≤ ∥∂yn Gn (x0 , ·)∥L2 (−1,1) ∥U (n) ∥L2 (−1,1) =

q

Gn (x0 , x0 ) ∥U (n) ∥L2 (−1,1) ,

with equality if and only if U = c Gn (·, x0 ). Maximizing
p Gn (x0 , x0 ) over x0 ∈ (−1, 1) uniquely
(n)
selects x0 = 0, giving sup ∥U ∥L∞ (−1,1) /∥U ∥L2 (−1,1) = Gn (0, 0). Multiplying by the rescaling
factor 2−(n−1/2) from (2.1) yields (2.11), and rescaling Gn (·, 0) to (0, 1) gives the unique extremizer
u∗,n (x) = Gn (2x − 1, 0).
7


(n)

Exact Parity Orthogonality and Strict Positivity of Kodd

2.3

For any σ ∈ L∞ (−1, 1), decompose σ = σodd + σeven , where
σodd (x) :=

σ(x) − σ(−x)
,
2

σeven (x) :=

σ(x) + σ(−x)
.
2
(n)

Lemma 2.3 (Parity orthogonality, pointwise L1 -constraint, and strict positivity of Kodd ). Let
n ≥ 2 and m = n − 1 ≥ 1. Define the symmetric kernels on (0, 1)2 :
(n)

Kodd (x, y) := 2 Gm (x, y) − Gm (x, −y) ,

(2.12)


(n)
Keven
(x, y) := 2 Gm (x, y) + Gm (x, −y) −

2 ϕn (x) ϕn (y)
.
Iϕ,n


(2.13)

Then:
(a) Exact parity orthogonality: For every σ ∈ L2 (−1, 1),
(n)

(n)
σeven ⟩L2 (0,1) ,
∥Rn σ∥2L2 (−1,1) = ⟨σodd , Kodd σodd ⟩L2 (0,1) + ⟨σeven , Keven

(2.14)

where both quadratic forms are positive semidefinite on L2 (0, 1).
(n)

(b) Strict positivity of Kodd : For all x, y ∈ (0, 1),
(n)
Kodd (x, y)

2
= m
4 ((m − 1)!)2

Z (1−x2 )(1−y2 )

wm−1

0

×

1
1
p
−p
2
(x − y) + w
(x + y)2 + w

!

dw > 0. (2.15)

(c) Pointwise L1 -constraint: If ∥σ∥L∞ (−1,1) ≤ 1, then for a.e. x ∈ (0, 1),
|σodd (x)| + |σeven (x)| = max |σ(x)|, |σ(−x)| ≤ 1.


(2.16)

Proof. (a) Since Gm (−x, −y) = Gm (x, y) and ϕn (−x) = ϕn (x), the kernel K (n) (x, y) in (2.9) is
invariant under (x, y) 7→ (−x, −y). Thus K (n) maps odd functions to odd functions
and even
RR
(n)
functions to even functions; in particular ⟨σodd , K σeven ⟩L2 (−1,1) = 0. Splitting (−1,1)2 into
the four quadrants of ±(0, 1)2 , the rank-one term ϕn (x)ϕn (y)/Iϕ,n vanishes identically against
odd functions (yielding (2.12)) and doubles against even functions (yielding (2.13)). Positive
semidefiniteness of each sector follows from ∥Rn σodd ∥2L2 ≥ 0 and ∥Rn σeven ∥2L2 ≥ 0.
(b) Formula (2.15) follows directly from (1.3): the upper integration limit (1 − x2 )(1 − y 2 ) is
identical for (x, y) and (x, −y), while (x − y)2 < (x + y)2 for all x, y ∈ (0, 1), making the integrand
strictly positive for all w > 0.
(c) For any real numbers p = σ(x) and q = σ(−x) in [−1, 1], the elementary identity
|p−q|+|p+q|
= max(|p|, |q|) ≤ 1 gives (2.16).
2

3

Universal Origin Cancellation and the Two-Piece Contraction

Define the odd-kernel weight and the even-kernel diagonal square root on (0, 1):
Wn (x) :=

Z 1
0

(n)
Kodd (x, y) dy,

8

ψn (x) :=

q

(n)

Keven (x, x).

(3.1)


(n)

Because Keven is a continuous positive semidefinite kernel on (0, 1)2 (from (2.14), every finite Gram
(n)
(n)
matrix [Keven (xi , xj )] is positive semidefinite), Cauchy–Schwarz gives |Keven (x, y)| ≤ ψn (x) ψn (y)
for all x, y ∈ (0, 1), whence for every b ∈ L∞ (0, 1),
Z 1

(n)
⟨b, Keven
b⟩L2 (0,1)

≤
0

|b(x)| ψn (x) dx

2

(3.2)

.

We now derive sharp, one-line analytic bounds on ψn (x) and Wn (x) valid for all n ≥ 2.
Lemma 3.1 (Exact 4m2 − (4m2 − 1) = 1 cancellation and quartic diagonal envelope). For every
integer n ≥ 2 with m := n − 1 ≥ 1 and every x ∈ [0, 1],
(n)
Keven
(x, x) ≤ ψ̄m (x)2 :=


(1 − x2 )2m−1
1
1 + (4m2 − 1) x4 ,
2m−1
2
2
2
(m!) (2m − 1)
1+x

(3.3)

with exact equality at x = 0:
(n)
Keven
(0, 0) =

1
22m−1 (m!)2 (2m − 1)

(3.4)

.

Proof. For any x ∈ [0, 1) and w ∈ (0, (1 − x2 )2 ], we have 4x2 /w ≥ 4x2 /(1 − x2 )2 , and the
perfect-square identity
4x2
(1 − x2 )2 + 4x2
1+
=
=
(1 − x2 )2
(1 − x2 )2

1 + x2
1 − x2

!2

2

√1 . Inserting this into (1.3) at y = −x immediately yields
gives √4x12 +w ≤ 1−x
1+x2 w

Gm (x, −x) =

1
4m ((m − 1)!)2

Z (1−x2 )2

√

0

1 − x2
wm−1
dw ≤
Gm (x, x),
1 + x2
4x2 + w

(3.5)

with equality at x = 0. Therefore
Gm (x, x) + Gm (x, −x) ≤

1 − x2
1+
1 + x2

!

Gm (x, x) =

2
Gm (x, x).
1 + x2

2

2m
2 2m−1 (from (2.10)) and
Using Gm (x, x) = 22m (m!)
2 (2m−1) (1 − x )

2 ϕn (x)2
(1 − x2 )2m (2m)! (2m + 1)!
= 2·
·
Iϕ,n
((2m)!)2
22m+1 (m!)2
=

4m2 − 1
2m + 1
2 2m
(1
−
x
)
=
(1 − x2 )2m ,
22m (m!)2
22m (m!)2 (2m − 1)

we substitute into (2.13) to obtain
h
i
2 (1 − x2 )2m−1
2
2
2
2
4m
−
(4m
−
1)(1
−
x
)(1
+
x
)
22m (m!)2 (2m − 1) (1 + x2 )
(1 − x2 )2m−1
1
2
4
1
+
(4m
−
1)
x
,
= 2m−1
2
(m!)2 (2m − 1)
1 + x2

(n)
Keven
(x, x) ≤

since 4m2 −(4m2 −1)(1−x4 ) = 1+(4m2 −1)x4 . Setting x = 0 (where (3.5) is exact) gives (3.4).
Lemma 3.2 (Exact Leibniz identity for Wn (x) and universal origin ratio). For every integer
n ≥ 2 with m := n − 1 ≥ 1 and every x ∈ [0, 1],
"

∂
x
Wn (x) = −4
Gn (x, 0) = m
2 (1 − x2 )m +
∂x
4 (m!)2
In particular,
9

Z 1−x2
0

#

wm
dw .
(x2 + w)3/2

(3.6)


2
2 m for all x ∈ (0, 1), and u
(a) Wn (x) > W m (x) := 4m (m!)
∗,n (t) = Gn (2t − 1, 0) is
2 x (1 − x )
strictly increasing on (0, 1/2) and strictly decreasing on (1/2, 1);

(b)

R1

1
0 Wn (x) dx = 4 Gn (0, 0) = 22m−1 (m!)2 (2m+1) ;

m
(c) Wn′ (0) = 22m−2 (m!)
2 (2m−1) , and hence the universal origin ratio is
(n)

Keven (0, 0)
1
1
=
=
.
Wn′ (0)
2m
2(n − 1)

(3.7)

Proof. Set f (x) := −4 ∂x Gn (x, 0) for x ∈ [−1, 1]. Since Gn (·, 0) ∈ W̊2n (−1, 1) is even and satisfies
n G(2n) (x, 0) = δ (x), the function f is odd, belongs to W̊ n−1 (−1, 1) = W̊ m (−1, 1), satisfies
(−1)
n
0
2
2
R1
−1 f = 0, and obeys
(−1)m f (2m) (x) = 4 (−1)n G(2n−1)
(x, 0) = 2 sgn(x)
n

on (−1, 1) \ {0}

(2n−1)

(as (−1)n Gn
(·, 0) is odd with jump +1 at 0, hence equals 12 sgn(x) on (−1, 1)). On the other
R
hand, by Lemma 2.1 and (2.12), the odd extension of Wn (x) = 2 01 (Gm (x, y) − Gm (x, −y)) dy =
R1
2 −1
Gm (x, y) sgn(y) dy is the unique function in W̊2m (−1, 1) solving (−1)m w(2m) = 2 sgn. Thus
Wn (x) = −4 ∂x Gn (x, 0) on [0, 1]. Differentiating (1.3) at y = 0 via Leibniz’s rule gives
1−x
∂
1
(1 − x2 )m
wm
p
Gn (x, 0) = n
−2x
−
x
dw ,
∂x
4 (m!)2
(x2 + w)3/2
x2 + (1 − x2 )
0

"

Z

#

2

and multiplying by −4 yields (3.6).
Claim (a) follows immediately by dropping the strictly positive integral in (3.6), and since
Wn (x) > 0 on (0, 1) we have ∂x Gn (x, 0) < 0 on (0, 1) andR (by evenness) ∂x Gn (x, 0) > 0 on (−1, 0),
proving strict unimodality of u∗,n . Claim (b) follows from 01 Wn (x) dx = −4[Gn (x, 0)]10 = 4 Gn (0, 0)
and (2.10). For (c), dividing (3.6) by x and letting x → 0+ (monotone convergence) gives
Wn′ (0)

1
2+
= m
4 (m!)2


Z 1

w

m−3/2

1
2
= m
2+
2
4 (m!)
2m − 1


dw

0


=

m
22m−2 (m!)2 (2m − 1)

.

Dividing (3.4) by Wn′ (0) gives (3.7).
We next state the general two-piece disjoint Cauchy–Schwarz contraction lemma that converts
pointwise bounds near x = 0 and integral bounds on [c, 1] into a global contraction for all
measurable 0 ≤ h ≤ 1.
Lemma 3.3 (Two-piece disjoint contraction principle). Let A, B : (0, 1) → [0, ∞) be measurable
with B > 0 on (0, 1), fix a cutoff c ∈ (0, 1), and assume A ∈ L1 (0, c). Suppose there exist constants
α1 , α2 ≥ 0 such that
2 A(x)

Z x

Z 1

(∀ x ∈ (0, c]),

A(t) dt ≤ α1 B(x)

0

and
c

A(x)2
dx ≤ α2 .
B(x)

(3.8)

Then for every measurable function h : (0, 1) → [0, 1],
2

Z 1

≤ (α1 + α2 )

h(x) A(x) dx
0

Z 1

h(x) B(x) dx.
0

(3.9)

Proof. Let I1 :=R 0c h(x)B(x) dx and I2 := c1 h(x)B(x) dx, so I1 + I2 = 01 h(x)B(x) dx. On [0, c],
setting H(x) := 0x h(t)A(t) dt (absolutely continuous with H(0) = 0 and 0 ≤ H ′ (x) = h(x)A(x) ≤
A(x)) gives
R

R

2

Z c

h(x)A(x) dx
0

R

= H(c) = 2
2

≤

Z c
0


Z c

h(x)A(x) H(x) dx
0

h(x) 2A(x)
10

Z x
0


A(t) dt dx ≤ α1 I1 .


Figure 1: (a) Normalized unique symmetric unimodal extremizers u∗,n (x)/u∗,n (1/2) on [0, 1] for
n ∈ {2, 3, 4, 5, 8}. (b) Exact odd-kernel weights Wn (x)/Wn′ (0) compared with the one-line lower
2 m
bound W m (x)/Wn′ (0) = 2m−1
2m x(1 − x ) from Lemma 3.2(a), which captures Wn uniformly within
2m−1
a factor of 2m → 1.
On [c, 1], Cauchy–Schwarz and h(x)2 ≤ h(x) (since 0 ≤ h ≤ 1) yield
2

Z 1

Z 1

≤

h(x)A(x) dx
c

h(x)2 B(x) dx

 Z 1
A(x)2

c

c

B(x)

!

dx

≤ α2 I2 .

Finally, applying Cauchy–Schwarz to the two disjoint pieces gives
Z 1

2

hA
0

≤

p

α1 I1 +

p

α2 I2

2

≤ (α1 + α2 )(I1 + I2 ),

which is (3.9).
Theorem 3.4 (Uniform strict contraction for all n ≥ 3). For every integer n ≥ 3 and every
measurable h : (0, 1) → [0, 1],
Z 1
0

h(x) ψn (x) dx

2

≤ θn

Z 1
0

h(x) Wn (x) dx,

(3.10)

where θn < 1 is the explicit rational constant defined in (1.7).
Proof. Let m := n − 1 ≥ 2. Dividing both ψ̄m (x)2 and W m (x) by the common positive constant
2
, Lemmas 3.1 and 3.2(a) reduce (3.10) (for n ≥ 4) to proving (3.9) for
4m (m!)2
s

Am (x) :=


1
(1 − x2 )2m−1
1 + (4m2 − 1) x4 ,
2
2m − 1
1+x

Bm (x) := x (1 − x2 )m .

(3.11)

2
Claim (Binomial domination near the origin). For every m ≥ 2 and every u ∈ 0, 2m−1
2
(note 2m−1
≤ 23 < 1),

(1 − u)2m−1
1 + (4m2 − 1) u2 ≤ 1.
(3.12)
1+u


Proof of Claim. Since u ∈ [0, 2/(2m−1)]
⊂ [0, 1), all coefficients of the negative binomial expansion
P
2m−2+k k
(1 − u)−(2m−1) = ∞
u
are
positive
and the series converges absolutely. Truncating at
k=0
k

11


k = 2 gives (1 − u)−(2m−1) ≥ 1 + (2m − 1)u + m(2m − 1)u2 . Multiplying by (1 + u) yields
(1 + u)(1 − u)−(2m−1) ≥ 1 + 2mu + (2m2 + m − 1)u2 + m(2m − 1)u3
= 1 + (4m2 − 1)u2 + mu 2 − (2m − 1)u + m(2m − 1)u3


≥ 1 + (4m2 − 1)u2
2
2
for all u ∈ 0, 2m−1
, proving (3.12). Consequently, for any cutoff c > 0 with u0 := c2 ≤ 2m−1
, we
1
√
have Am (t) ≤ 2m−1 for all t ∈ [0, c], and therefore for every x ∈ (0, c],


2x
2
2
=
Bm (x) ≤
Bm (x).
2
m
2m − 1
(2m − 1)(1 − x )
(2m − 1)(1 − u0 )m
0
(3.13)
Meanwhile, changing variables u = x2 (dx/x = du/(2u)) expresses the tail integral on [c, 1] as
2 Am (x)

Z x

Am (t) dt ≤

Z 1
c

Am (x)2
1
dx =
Bm (x)
2(2m − 1)

Z 1
u0

1
(4m2 − 1)u
+
du.
u(1 + u)
1+u
!

(1 − u)

m−1

(3.14)

2
1
< 2m−1
. By Bernoulli’s inequality,
Case 1: All n ≥ 5 (m ≥ 4). Choose c = 2√1m , so u0 = 4m


1
1−
4m

m

≥ 1−m·

1
3
=
4m
4

and


1−

1
4m

−m

=


1+

1
4m − 1

m

≥ 1+

m
1
5
> 1+ =
=⇒
4m − 1
4
4


1−

1
4m

m

<

4
.
5

8
Inserting the lower bound into (3.13) gives α1 := 3(2m−1)
. In (3.14), dropping (1 + u) ≥ 1 in both
1
1
denominators and bounding u ≤ u0 = 4m in the first term yields

Z 1
c

Am (x)2
1
1
dx ≤
Bm (x)
2(2m − 1) u0


Z 1
u0

(1 − u)m−1 du + (4m2 − 1)

Z 1


u(1 − u)m−1 du

0

1
1
+
4 1−
2(2m − 1)
4m
m(m + 1)


16
18
1
<
+4 =
=: α2 ,
2(2m − 1) 5
5(2m − 1)
" 

=

using

m

4m2 − 1

#

R1

1
m−1 du =
2
0 u(1 − u)
m(m+1) and 4m − 1 < 4m(m + 1). Hence Lemma 3.3 gives (3.10) with

α1 + α2 =

8/3 + 18/5
94
94
=
= θn ≤
< 1
2m − 1
15(2m − 1)
105

(∀ m ≥ 4).

Case 2: n = 4 (m = 3). Choose c = 13 , so u0 = 19 < 25 . Then (1 − u0 )3 = (8/9)3 = 512/729,
2
729
1
1
9
and (3.13) gives α1 := 5·(512/729)
= 1280
. In (3.14), bounding u(1+u)
≤ u1 and 1+u
≤ 10
on [1/9, 1]
gives
(1 − u)2
8 1 80
104
du = ln 9 − 2 · + ·
= 2 ln 3 −
,
u
9 2 81
81
1/9

Z 1

35

9 1
21
u(1 − u)2
du ≤ 35 ·
·
=
.
1+u
10 12
8
1/9

Z 1

From the series ln 3 = 2
ln 3 ≤ 1 +

P∞

k=0

(1/2)2k+1
we obtain the elementary one-line bound
2k+1

∞
1
1
1X
1
1
1
923
11
+
+
4−k = 1 +
+
+
=
<
.
12 80 7 k=3
12 80 336
840
10

12

(3.15)


Therefore

A3 (x)2
1
dx ≤
B
(x)
10
1/3
3

Z 1


11 104 21
−
+
5
81
8


=

11473
=: α2 ,
32400

729
478813
and Lemma 3.3 yields (3.10) with θ4 = 1280
+ 11473
32400 = 518400 ≈ 0.9236 < 1.

Case 3: n = 3 (m = 2). Here we apply Lemma 3.3 directly to the exact functions
A = ψ3
R A w dw
1
√
and B = W3 with cutoff c = 3 . Evaluating Boggio’s integral (1.3) at m = 2 via 0 B 2 +w =
√

2
1
1
B 2 + A(A−2B 2 )+2B 3 gives G2 (x, x) = 24
(1−x2 )3 and G2 (x, −x) = 24
(1−x)3 (1+3x−3x2 −
3
2

(x)
1
5
(1 − x)3 (1 + 3x). Subtracting 2ϕI3ϕ,3
= 64
(1 − x2 )4
x3 ) for x ∈ [0, 1], so G2 (x, x) + G2 (x, −x) = 12
in (2.13) (and multiplying by 2) yields

i
(1 − x)3 Q3 (x)
(1 − x)3 h
16(1 + 3x) − 15(1 − x)(1 + x)4 =
,
96
96
x(1 − x)2 (1 + 2x)
Q3 (x) := 1 + 3x − 30x2 + 30x3 + 45x4 + 15x5 ,
W3 (x) =
.
24

(3)
Keven
(x, x) =

On [0, 1/3], two elementary polynomial identities hold:
(3)

2

1
(i) 96
− Keven (x, x) = x96 (34 − 128x + 138x2 ) + (2 − 60x4 ) + 15x6 ≥ 0, because 138(34 −
128x + 138x2 ) = (138x − 64)2 + 596 > 0 for all x ∈ R and 60x4 ≤ 60
81 < 2 on [0, 1/3]. Hence
1
√
ψ3 (t) ≤ 96 on [0, 1/3].


(ii) (1−x)(1+2x)2 −Q3 (x) = x2 (30−34x−45x2 −15x3 ) ≥ 0 on [0, 1/3], since 34x+45x2 +15x3 ≤
(1−x)3
34
5
152
yields ψ3 (x) ≤ √196 (1 − x)2 (1 + 2x) on [0, 1/3].
3 + 5 + 9 = 9 < 30. Multiplying by
96
Combining (i) and (ii) gives, for all x ∈ (0, 1/3],
2 ψ3 (x)

Z x
0

ψ3 (t) dt ≤

2x
1
(1 − x)2 (1 + 2x) = W3 (x),
96
2

so α1 := 12 . On [1/3, 1], cancelling (1 − x)2 /24 and performing polynomial long division by
4x(1 + 2x) immediately yields the exact partial-fraction expansion
(3)

Keven (x, x)
(1 − x)Q3 (x)
1 + 2x − 33x2 + 60x3 + 15x4 − 30x5 − 15x6
=
=
W3 (x)
4x(1 + 2x)
4x(1 + 2x)
15 4 45 3 105 2 375
903
903
1
= − x − x +
x +
x−
+
+
.
8
16
32
64
128 128(2x + 1) 4x
Integrating term by term over [1/3, 1] yields the exact closed form
(3)

Keven (x, x)
935
903
10957
dx =
ln 3 −
ln 5 −
.
W3 (x)
128
256
5184
1/3

Z 1

923
Using (3.15) (ln 3 ≤ 840
) together with the five-term lower bound

5
1
1
1
ln 5 = 2 ln 2 + ln > 4
+
+
4
3 81 1215


1
1
+2
+
9 2187

(3)


=

1684
488
1609
+
>
,
1215 2187
1000

1 Keven (x,x)
935 923
903 1609
10957
1
we obtain 1/3
W3 (x) dx < 128 · 840 − 256 · 1000 − 5184 < 4 =: α2 . By Lemma 3.3, (3.10) holds
with θ3 = 12 + 14 = 43 < 1.

R

13


(n)

(n)

Figure 2: (a) Normalized even-kernel diagonals Keven (x, x)/Keven (0, 0) versus the quartic upper
(n)
envelope ψ̄m (x)2 /Keven (0, 0) from Lemma 3.1, matching identically at x = 0 and asymptotically
as x → 1− . (b) Contraction constants θn < 1 across n = 3, . . . , 20: our closed-form rational bound
θnrat (blue), the numerical two-piece integral α1 + α2 (orange), and the exact origin-ratio scale
(n)
1
′
n−1 = 2Keven (0, 0)/Wn (0) from (3.7) (green), all strictly below the contraction threshold θ = 1.

4

Proofs of Theorems 1.1 and 1.2

Proof of Theorem 1.2(a) and Theorem 1.1. The base case n = 2 of Theorem 1.1 is established
1
independently in Theorem 1.4 (Section 6), giving λ3 (2, 1, 2, 1) = 2λ3 (2, 0, 2, ∞) = 4√
with unique
3

(up to scaling) extremizer u∗,2,2 satisfying u′′∗,2,2 (x) = 14 − x on [0, 1/2]. By Proposition 2.2(b) and
Lemma 3.2, G2 (2x − 1, 0) is even about x = 1/2 with W2 (s) = −4∂s G2 (s, 0) = s(1 − s) on [0, 1],
d
d2
so for x ∈ [0, 1/2] we have dx
G2 (2x − 1, 0) = 12 W2 (1 − 2x) = x(1 − 2x) and dx
2 G2 (2x − 1, 0) =
1 − 4x = 4 14 − x = 4 u′′∗,2,2 (x); hence u∗,2 (x) = G2 (2x − 1, 0) = 4 u∗,2,2 (x) coincides with u∗,2,2
up to scaling.
Assume now n ≥ 3. Let σ ∈ L∞ (−1, 1) satisfy ∥σ∥L∞ (−1,1) ≤ 1, and set a(x) := |σodd (x)|,
b(x) := |σeven (x)|, and h(x) := 1 − a(x) for x ∈ (0, 1). By Lemma 2.3(c), 0 ≤ b(x) ≤ h(x) ≤ 1 a.e.
on (0, 1). Since sgn is odd with | sgn | ≡ 1, Lemma 2.3(a) gives
∥Rn sgn ∥2L2 (−1,1) − ∥Rn σ∥2L2 (−1,1) =


(n)

(n)


(n)
⟨1, Kodd 1⟩ − ⟨σodd , Kodd σodd ⟩ − ⟨σeven , Keven
σeven ⟩,

all inner products being in L2 (0, 1). Split the odd-sector difference into sign-flips and amplitude
loss:
(n)

(n)

(n)

(n)

(n)

(n)

⟨1, Kodd 1⟩ − ⟨σodd , Kodd σodd ⟩ = ⟨1, Kodd 1⟩ − ⟨a, Kodd a⟩ + ⟨a, Kodd a⟩ − ⟨σodd , Kodd σodd ⟩


(n)

= 2⟨h, Wn ⟩ − ⟨h, Kodd h⟩
+2

ZZ

(n)

{σodd (x)σodd (y)<0}
(n)

Kodd (x, y) a(x)a(y) dx dy,

(n)

(n)

where we used a = 1 − h, symmetry of Kodd , and Kodd 1 = Wn . Because Kodd > 0 (Lemma 2.3(b))
(n)
(n)
and 0 ≤ h ≤ 1, we have ⟨h, Kodd h⟩ ≤ ⟨h, Kodd 1⟩ = ⟨h, Wn ⟩, hence
(n)

2⟨h, Wn ⟩ − ⟨h, Kodd h⟩ ≥ ⟨h, Wn ⟩.
Meanwhile, (3.2), b ≤ h, and Theorem 3.4 yield
(n)
⟨σeven , Keven
σeven ⟩

Z 1

≤
0

b(x) ψn (x) dx

2

Z 1

≤
0

14

h(x) ψn (x) dx

2

≤ θn ⟨h, Wn ⟩.


Subtracting this bound establishes (1.8), proving Theorem 1.2(a).
(n)
In particular, since 1 − θn > 0 and Wn > 0, Kodd > 0 on (0, 1), (1.8) immediately yields
∥Rn σ∥L2 (−1,1) ≤ ∥Rn sgn ∥L2 (−1,1) =
=

q

s
Z 1
0

Wn (x) dx

1
√
4 Gn (0, 0) = n−3/2
,
2
(n − 1)! 2n − 1

(4.1)

using Lemma 3.2(b) and (2.10). Multiplying by the rescaling factor 2−(n−1/2) in (2.6) gives
λ3 (n, 1, 2, 1) = 2−(n−1/2) ·

1
1
√
√
= n−1
= 2 λ3 (n, 0, 2, ∞),
2n−3/2 (n − 1)! 2n − 1
4
(n − 1)! 2n − 1

proving (1.4) and (1.5).
Finally, suppose equality holds in (1.4) for a nonzero u ∈ W̊2n (0, 1). Rescaling to U ∈ W̊2n (−1, 1)
with g = U (n) and setting σ(s) := sgn(U ′ (s)) ∈ {−1, +1} (choosing +1 where U ′ = 0), we have
∥Rn sgn ∥L2 (−1,1) ∥g∥L2 (−1,1) = ∥U ′ ∥L1 (−1,1) = ⟨g, Rn σ⟩L2 (−1,1)
≤ ∥g∥L2 (−1,1) ∥Rn σ∥L2 (−1,1) ≤ ∥g∥L2 (−1,1) ∥Rn sgn ∥L2 (−1,1) .
Thus both inequalities must be equalities. Equality in (1.8) with 1 − θn > 0 and Wn > 0
forces h = 1 − |σodd | = 0 a.e. on (0, 1), so |σodd | = 1 a.e. and σeven = 0 a.e.; then vanishing
(n)
of the second term in (1.8) with Kodd > 0 on (0, 1)2 forces σodd to have constant sign a.e.
on (0, 1), so σ = ϵ sgn a.e. for some ϵ ∈ {−1, +1}. Equality in Cauchy–Schwarz then forces
g = c1 Rn (sgn) for some c1 ∈ R \ {0}, which determines U ′ = c2 Wn (oddly extended) and
hence U = c Gn (·, 0), i.e. u = c u∗,n . Conversely, u∗,n is strictly unimodal by Lemma 3.2(a),
(n)
so ∥u′∗,n ∥L1 (0,1) = 2∥u∗,n ∥L∞ (0,1) = 2λ3 (n, 0, 2, ∞)∥u∗,n ∥L2 (0,1) . This completes the proof of
Theorem 1.1.
Proof of Theorem 1.2(b). Let u ∈ W̊2n (0, 1) \ {0}, rescale to U (s) = u( 1+s
2 ) on [−1, 1], and normal(n)
(n)
ize g := U /∥U ∥L2 (−1,1) so that ∥g∥L2 (−1,1) = 1. Set σ := σu and Mn := ∥Rn sgn ∥L2 (−1,1) =
2n−1/2 Λn . Because Rn σ ̸= 0 (if Rn σ = 0, then ∥U ′ ∥L1 = ⟨U (n) , Rn σ⟩ = 0, contradicting u ̸= 0), let
ŵσ := Rn σ/∥Rn σ∥L2 (−1,1) . Using the exact Hilbert-space identity 1 − ⟨g, ŵσ ⟩ = 12 ∥g − ŵσ ∥2L2 (−1,1)
together with ⟨g, Rn σ⟩ = ∥U ′ ∥L1 (−1,1) /∥U (n) ∥L2 (−1,1) , we decompose
Mn −

∥U ′ ∥L1 (−1,1)


=
M
−
∥R
σ∥
2 (−1,1) + ∥Rn σ∥L2 (−1,1) 1 − ⟨g, ŵσ ⟩L2 (−1,1)
n
n
L
∥U (n) ∥L2 (−1,1)
=

Mn2 − ∥Rn σ∥2L2 (−1,1)
Mn + ∥Rn σ∥L2 (−1,1)

∥Rn σ∥L2 (−1,1)
∥g − ŵσ ∥2L2 (−1,1) .
2

+

Since Mn + ∥Rn σ∥L2 ≤ 2Mn and ∥Rn σ∥L2 ≥ ∥U ′ ∥L1 /∥U (n) ∥L2 , applying (1.8) gives
Z
∥U ′ ∥L1 (−1,1)
∥U ′ ∥L1 (−1,1)

1 − θn 1
Mn −
≥
1 − |σodd (s)| Wn (s) ds +
∥g − ŵσ ∥2L2 (−1,1) .
2Mn 0
∥U (n) ∥L2 (−1,1)
2 ∥U (n) ∥L2 (−1,1)
1+s
′
Now note that for s ∈ (0, 1), writing x = 1−s
2 ∈ (0, 1/2) gives 1 − x = 2 , so σ(s) = sgn(u (1 − x))
′
′
′
and σ(−s) = sgn(u (x)). Whenever x ∈ S+ (u), u (x) and u (1 − x) have the same strict sign,
whence σodd (s) = 0 and 1 − |σodd (s)| = 1. Changing variables s = 1 − 2x (ds = 2 dx) yields

Z 1
0

1 − |σodd (s)| Wn (s) ds ≥ 2


15

Z
S+ (u)

Wn (1 − 2x) dx.


Finally, multiplying through by ∥u(n) ∥L2 (0,1) and rescaling back to (0, 1) via the identities
∥U ′ ∥L1 (−1,1) = ∥u′ ∥L1 (0,1) , ∥U (n) ∥L2 (−1,1) = 2−(n−1/2) ∥u(n) ∥L2 (0,1) , Mn = 2n−1/2 Λn , and
2

u(n)
− v̂σu
∥u(n) ∥L2 (0,1)
L2 (0,1)

=

∥g − ŵσ ∥2L2 (−1,1)

2
1
multiplies the first term by 2−(n−1/2) · 2·2n−1/2
= 22n−1
and yields (1.9).
Λn
Λ
n

5

Complete Resolution for p = 1 and All n ≥ 2 (Proof of Theorem 1.3)

Let M([0, 1]) denote the Banach space of finite signed Radon measures on [0, 1] equipped with
the total variation norm ∥µ∥TV and the weak-∗ topology σ(M([0, 1]), C([0, 1])). Define the closed
convex set
(

Kn :=

µ ∈ M([0, 1]) : ∥µ∥TV ≤ 1,

)

Z

t dµ(t) = 0 for 0 ≤ k ≤ n − 1 .
k

[0,1]

(5.1)

By the Banach–Alaoglu theorem, Kn is weak-∗ compact and convex. For each µ ∈ Kn , define
uµ (x) :=

1
(n − 1)!

Z
[0,x]

(x − t)n−1 dµ(t),

x ∈ [0, 1].

Since n ≥ 2, uµ ∈ C([0, 1]) is absolutely continuous with uµ (0) = uµ (1) = 0 and weak derivative
u′µ (x) =

1
(n − 2)!

Z
[0,x]

(x − t)n−2 dµ(t)

(for a.e. x ∈ (0, 1)),

where for n = 2 this reads u′µ (x) = µ([0, x]).
Lemma 5.1 (Density of W̊1n (0, 1) in Kn ). For every integer n ≥ 2,
λ3 (n, 1, 1, 1) = sup ∥u′µ ∥L1 (0,1) ,

λ3 (n, 0, 1, ∞) = sup ∥uµ ∥L∞ (0,1) .

µ∈Kn

µ∈Kn

(5.2)

Proof. Every u ∈ W̊1n (0, 1) with ∥u(n) ∥L1 (0,1) ≤ 1 corresponds to the absolutely continuous measure
dµ = u(n) dx ∈ Kn , so the left-hand sides of (5.2) are at most the right-hand sides. For the reverse
inequalities, fix any µ ∈ Kn and any ε ∈ (0, 1/4). Define the contracted measure µε supported on
[ε, 1 − ε] as the pushforward of µ under the affine map Tε (t) := ε + (1 − 2ε)t. Since affine maps

x−ε
preserve Pn−1 , we have µε ⊥ Pn−1 , ∥µε ∥TV = ∥µ∥TV ≤ 1, and uµε (x) = (1 − 2ε)n−1 uµ 1−2ε
on
[ε, 1 − ε] (and 0 outside), whence ∥uµε ∥L∞ = (1 − 2ε)n−1 ∥uµ ∥L∞ and ∥u′µRε ∥L1 = (1 − 2ε)n−1 ∥u′µ ∥L1 .
Now pick a smooth nonnegative even mollifier φδ ∈ Cc∞ (−δ, δ) with φδ = 1 and 0 < δ < ε/2,
and set gε,δ := µε ∗ φδ ∈ Cc∞ (0, 1). By Young’s convolution inequality, ∥gε,δ ∥L1 (0,1) ≤ ∥µε ∥TV ≤ 1.
Moreover, for every P ∈ Pn−1 , the convolution P ∗ φδ is again a polynomial of degree at most
n − 1 (as translation preserves Pn−1 ), so
Z 1
0

P (x) gε,δ (x) dx =

Z
[ε,1−ε]

(P ∗ φδ )(t) dµε (t) = 0.
(n)

Hence uε,δ := ugε,δ ∈ Cc∞ (0, 1) ⊂ W̊1n (0, 1) with ∥uε,δ ∥L1 (0,1) ≤ 1. Since uε,δ = uµε ∗ φδ and
u′ε,δ = u′µε ∗ φδ , letting δ → 0+ gives ∥uε,δ ∥L∞ → ∥uµε ∥L∞ and ∥u′ε,δ ∥L1 → ∥u′µε ∥L1 , and then
letting ε → 0+ yields (5.2).
Lemma 5.2 (Weak-∗ continuity and Curry–Schoenberg B-spline extreme points). Let n ≥ 2.
16


(a) The convex functionals Φ1 (µ) := ∥u′µ ∥L1 (0,1) and Φ0 (µ) := ∥uµ ∥L∞ (0,1) are weak-∗ continuous
on Kn .
(b) Every nonzero extreme point µ ∈ ext(Kn ) is a discrete measure supported on exactly n + 1
points 0 ≤ t0 < t1 < · · · < tn ≤ 1:
µ =

n
X

α
i̸=j (tj − ti )

cj = Q

cj δtj ,

j=0

(α ̸= 0),

n
X

|cj | = 1.

(5.3)

j=0

(c) For every µ of the form (5.3), the function uµ is strictly unimodal on (t0 , tn ) (and vanishes
outside (t0 , tn )); in particular, ∥u′µ ∥L1 (0,1) = 2 ∥uµ ∥L∞ (0,1) .
Proof. (a) Since Kn is weak-∗ metrizable (as C([0, 1]) is separable), sequential continuity suffices.
∗
Let µk ⇀ µ in Kn . For every fixed x ∈ [0, 1], the kernel t 7→ (x − t)n−1
+ /(n − 1)! is continuous on
[0, 1], so uµk (x) → uµ (x) pointwise; moreover {uµk } is uniformly equicontinuous since ∥u′µk ∥L∞ ≤
1/(n − 2)! for n ≥ 3 and |uµk (x) − uµk (y)| ≤ |x − y| for n = 2. By Arzelà–Ascoli, uµk → uµ
uniformly on [0, 1], so Φ0 (µk ) → Φ0 (µ).
′
For Φ1 : when n ≥ 3, the kernel t 7→ (x − t)n−2
+ /(n − 2)! is continuous and uµk is uniformly
′
′
1
′
Lipschitz, so uµk → uµ uniformly on [0, 1] and hence in L (0, 1). When n = 2, uµk (x) = µk ([0, x])
satisfies both ∥u′µk ∥L∞ (0,1) ≤ 1 and TV[0,1] (u′µk ) ≤ ∥µk ∥TV ≤ 1. By Helly’s selection theorem
(equivalently, the compact embedding BV(0, 1) ,→ L1 (0, 1)), every subsequence of {u′µk } admits a
further subsequence {u′µk } converging in L1 (0, 1) to some v ∈ L1 (0, 1). Since uµk → uµ uniformly
j
on [0, 1], integration by parts against any φ ∈ Cc∞ (0, 1) gives
Z 1
0

v(x)φ(x) dx = lim

Z 1

j→∞ 0
Z 1

= −

0

u′µk (x)φ(x) dx
j

uµ (x)φ′ (x) dx =

= − lim

Z 1

j→∞ 0

Z 1
0

uµkj (x)φ′ (x) dx

u′µ (x)φ(x) dx,

so v = u′µ a.e. on (0, 1). Because every subsequence has a further subsequence converging in
L1 (0, 1) to the same limit u′µ , the full sequence satisfies u′µk → u′µ strongly in L1 (0, 1), whence
Φ1 (µk ) → Φ1 (µ). Note that for all n ≥ 2, the argument proves strong L1 (0, 1)-continuity of the
linear map µ 7→ u′µ from (Kn , weak-*) to L1 (0, 1).
(b) By Banach–Alaoglu, the closed unit ball BM := {µ ∈ M([0, 1]) : ∥µ∥TV ≤ 1} is weak-∗
compact and convex (hence linearly closed and linearly bounded in the locally convex space
(M([0,
1]), weak-*)), and Kn is its intersection with the n weak-∗ closed linear hyperplanes
R1 k
= 0 (0 ≤ k ≤ n − 1). By Dubins’s theorem [5] (every extreme point of the intersection
t
dµ(t)
0
of a linearly closed, linearly bounded convex set with n hyperplanes is a convex combination of at
most n+1 extreme points of the ambient set), and since ext(BM ) = {±δt : t ∈ [0, 1]}, every nonzero
µ ∈ ext(Kn ) is a discrete measure supported on at most n + 1 points with ∥µ∥TV = 1. On the other
hand, a nonzero measure supported on r ≤ n distinct points cannot be orthogonal to Pn−1 because
P
the r × r Vandermonde matrix is invertible. Thus | supp(µ)| = n + 1, say µ = nj=0 cj δtj with
P
0 ≤ t0 < t1 < · · · < tn ≤ 1. The n homogeneous linear equations nj=0 cj tkj = 0 (0 ≤ k ≤ n − 1)
Q
have a one-dimensional kernel spanned by the n-th divided-difference weights cj = α/ i̸=j (tj − ti )
(Lagrange interpolation identity

Pn

j=0

tkj

Q
i̸=j

(tj −ti )

= 0 for 0 ≤ k ≤ n − 1), proving (5.3).

n−1
n
1
(c) Up to a nonzero scalar multiple, uµ (x) = (n−1)!
is the classical Curry–
j=0 cj (x − tj )+
Schoenberg B-spline Mn−1 (x; t0 , . . . , tn ) [3], which vanishes outside (t0 , tn ). We verify its strict
unimodality directly by a generalized Rolle sign-change count that requires no non-vanishing
hypothesis on subintervals. For any measurable f : (t0 , tn ) → R, let Zsc (f ) denote the maximum
integer M ≥ 0 for which there exist t0 < y0 < y1 < · · · < yM < tn with f (yi−1 )f (yi ) < 0 for
all 1 ≤ i ≤ M (with Zsc (f ) = 0 if f never changes sign strictly). If f ∈ C([t0 , tn ]) is absolutely
continuous with f (t0 ) = f (tn ) = 0 and f ̸≡ 0, then: (i) picking y0 ∈ (t0 , tn ) with f (y0 ) ̸= 0,

P

17


the integrals ty00 f ′ = f (y0 ) and yt0n f ′ = −f (y0 ) have opposite strict signs, so Zsc (f ′ ) ≥ 1; and
(ii) more generally, if Zsc (f ) = M ≥ 1 (witnessed by y0 < · · · < yM ), the fundamental theorem of
calculus on each of the M + 2 open intervals (t0 , y0 ), (y0 , y1 ), . . . , (yM −1 , yM ), (yM , tn ) shows that
the integrals of f ′ alternate strictly in sign across these M + 2 intervals, giving Zsc (f ′ ) ≥ M + 1.
R

R

• If n = 2, u′µ is a two-step function equal to c0 on (t0 , t1 ) and c0 + c1 = −c2 on (t1 , t2 ); since
c0 , c1 , c2 alternate in sign by (5.3), c0 and −c2 have opposite signs, so u′µ changes sign exactly
once (at t1 ) and is nonzero everywhere on (t0 , t1 ) ∪ (t1 , t2 ).
• If n ≥ 3, since uµ ̸≡ 0 and uµ (t0 ) = uµ (tn ) = 0, case (i) yields Zsc (u′µ ) ≥ 1. Moreover,
(k)

every derivative uµ (1 ≤ k ≤ n − 2) is continuous and piecewise smooth (piecewise linear at
k = n − 2) on [t0 , tn ] and vanishes at both endpoints t0 and tn . Applying case (ii) (Zsc (f ′ ) ≥
(n−1)
) ≥ Zsc (u′µ ) + (n − 2). However,
Zsc (f ) + 1) inductively for k = 1, 2, . . . , n − 2 yields Zsc (uµ
(n−1)

tj <x cj is constant on each of the n open knot intervals (t0 , t1 ), . . . , (tn−1 , tn ), so
(n−1)
Zsc (uµ
) ≤ n − 1. Therefore Zsc (u′µ ) = 1. Moreover, u′µ cannot vanish identically on any

uµ

(x) =

P

knot interval (tr−1 , tr ) (1 ≤ r ≤ n): for r = 1 or r = n this is immediate from c0 ̸= 0 and
(m)
cn ̸= 0, while for 2 ≤ r ≤ n − 1, u′µ ≡ 0 on (tr−1 , tr ) would force uµ ≡ 0 on (tr−1 , tr ) for all
P
d
1 ≤ m ≤ n − 1, hence r−1
j=0 cj (x − tj ) = 0 for all 0 ≤ d ≤ n − 2, contradicting invertibility of
the r × r Vandermonde matrix (r ≤ n − 1, c0 ̸= 0). Thus u′µ vanishes at only finitely many
points in (t0 , tn ) and satisfies Zsc (u′µ ) = 1, so there exists a unique peak x∗ ∈ (t0 , tn ) such that
u′µ has constant strict sign on (t0 , x∗ ) (except possibly finitely many zeros) and the opposite
strict sign on (x∗ , tn ), proving strict unimodality of uµ and ∥u′µ ∥L1 (0,1) = 2∥uµ ∥L∞ (0,1) .
Proof of Theorem 1.3. By Lemma 5.2(a), Φ1 is convex and weak-∗ continuous on the weak-∗
compact convex set Kn . By Bauer’s maximum principle [1], Φ1 attains its maximum on Kn at an
extreme point µ∗ ∈ ext(Kn ). By Lemma 5.2(b)–(c) and Lemma 5.1,
λ3 (n, 1, 1, 1) = max Φ1 (µ) = Φ1 (µ∗ ) = 2 Φ0 (µ∗ ) ≤ 2 max Φ0 (µ) = 2 λ3 (n, 0, 1, ∞).
µ∈Kn

µ∈Kn

Together with (1.2), this proves (1.10). Notice also that scaling any B-spline on [t0 , tn ] ⊂ [0, 1] to
[0, 1] multiplies both Φ0 and Φ1 by (tn − t0 )−(n−1) , so every maximizing extreme point must have
t0 = 0 and tn = 1.
Next we prove that every maximizer µ ∈ Kn of Φ1 is unimodal (and hence also maximizes
Φ0 ), and that neither λ3 (n, 0, 1, ∞) nor λ3 (n, 1, 1, 1) is attained in W̊1n (0, 1). First, suppose
µ ∈ Kn satisfies Φ1 (µ) = λ3 (n, 1, 1, 1) = 2λ3 (n, 0, 1, ∞). Set σ(x) := sgn(u′µ (x)) ∈ {−1, +1}
R
(taking +1 where u′µ = 0) and define the linear functional Lσ (ν) := 01 σ(x) u′ν (x) dx on Kn .
By the strong L1 -continuity of ν 7→ u′ν proved in Lemma 5.2(a), Lσ is weak-∗ continuous
on Kn . Moreover Lσ (ν) ≤ Φ1 (ν) ≤ λ3 (n, 1, 1, 1) for all ν ∈ Kn , with equality at ν = µ.
By Bauer’s maximum principle applied to Lσ , there exists
an extreme point
µ ∈ ext(Kn )
R1
R 1 ′∗
′
attaining Lσ (µ∗ ) = λ3 (n, 1, 1, 1) = Φ1 (µ∗ ), which forces 0 σ(x) uµ∗ (x) dx = 0 |uµ∗ (x)| dx, i.e.
σ(x) = sgn(u′µ∗ (x)) for a.e. x ∈ {u′µ∗ =
̸ 0}. Since µ∗ ∈ ext(Kn ) maximizes Φ1 , we have t0 = 0 and
tn = 1, and by Lemma 5.2(c) the set {u′µ∗ = 0} is finite and u′µ∗ changes sign at a single point
x∗ ∈ (0, 1). Consequently σ(x) = sgn(u′µ∗ (x)) a.e. on (0, 1), so u′µ has constant sign on (0, x∗ ) and
the opposite constant sign on (x∗ , 1) (allowing zeros), proving that uµ is unimodal and satisfies
2Φ0 (µ) = Φ1 (µ) = 2λ3 (n, 0, 1, ∞), i.e. Φ0 (µ) = λ3 (n, 0, 1, ∞).
It therefore suffices to prove that λ3 (n, 0, 1, ∞) is not attained in W̊1n (0, 1). Let u ∈ W̊1n (0, 1)
satisfy ∥u(n) ∥L1 (0,1) = 1, and pick x0 ∈ (0, 1) with |u(x0 )| = ∥u∥L∞ (0,1) . By Taylor’s formula
on (0, 1) and u(n) ⊥ Pn−1 , letting P∗ ∈ Pn−1 be the unique best L∞ (0, 1)-approximant to
fx0 (t) :=

(x0 −t)n−1
+
and setting e(t) := fx0 (t) − P∗ (t), we obtain
(n−1)!

|u(x0 )| =

Z 1
0

e(t) u(n) (t) dt ≤ ∥e∥L∞ (0,1) ≤ λ3 (n, 0, 1, ∞).
18


n−1

0 −t)
Observe that e cannot be constant on [x0 , 1]: otherwise P∗ would be constant, so e(t) = (x(n−1)!
−
P∗ would be strictly monotone on [0, x0 ] and constant on [x0 , 1], hence could not attain ±∥e∥L∞
with alternating signs at n + 1 ≥ 3 points in [0, 1], contradicting Chebyshev’s equioscillation
n−1
0 −t)
theorem. Symmetrically, e cannot be constant on [0, x0 ] (otherwise P∗ (t) = (x(n−1)!
− c, making
e(t) = −P∗ (t) strictly monotone on [x0 , 1] and constant on [0, x0 ]). Thus e is a non-constant
polynomial of degree at most n − 1 on each half-interval [0, x0 ] and [x0 , 1], so the extremal set
{t ∈ [0, 1] : |e(t)| = ∥e∥L∞ (0,1) } has at most 4(n−1) points (at most n−1 solutions to e(t) = ±∥e∥L∞
on each half-interval) and therefore Lebesgue measure zero. Because u(n) ∈ L1 (0, 1) \ {0}, this
yields the strict inequality |u(x0 )| < ∥e∥L∞ (0,1) ≤ λ3 (n, 0, 1, ∞), proving that neither λ3 (n, 0, 1, ∞)
nor λ3 (n, 1, 1, 1) is attained in W̊1n (0, 1).
Finally, for n = 2, Theorem 1.4 gives λ3 (2, 1, 1, 1) = 14 . For n = 3, rescaling to (−1, 1) via (2.1)
and (2.3) yields

1
λ3 (3, 1, 1, 1) = 2 λ3 (3, 0, 1, ∞) =
sup E2 (x0 − t)2+ L∞ (−1,1) ,
4 x0 ∈(−1,1)

since 2 · 2!1 (x0 − t)2+ = (x0 − t)2+ . We evaluate E(x0 ) := E2 (x0 − t)2+ L∞ (−1,1) explicitly for every


sin θ(1+sin θ)
x0 ∈ (−1, 1). Fix x0 ∈ (−1, 1); since θ 7→ cos
θ(1+cos θ) maps (0, π/2) strictly increasingly onto
(0, ∞), there is a unique θ ∈ (0, π/2) with u := cos θ, v := sin θ satisfying

v(1 + v)
1 − x0
=
.
u(1 + u)
1 + x0
v
u
uv
Define c2 := u2 ∈ (0, 1), 2E := 1+u
(1 + x0 ) · 1+v
(1 − x0 ) = (1+u)(1+v)
(1 − x20 ), s− :=

√
2E
v u =

√
u
2E
v
v
(1
+
x
)
∈
(0,
1
+
x
),
and
s
:=
0
0
+
1+u
u v = 1+v (1 − x0 ) ∈ (0, 1 − x0 ). Notice that 1+u (1 + x0 ) =
√
2
u
0)
2E, whence (1 − c2 )(1 + x0 − s− )2 = v 2 (1+x
= 2E and c2 (1 − x0 − s+ )2 =
1+v (1 − x0 ) =
(1+u)2
√
2
0)
u2 (1−x
= 2E. Moreover, (1 − c2 )s2− + c2 s2+ = (u2 + v 2 ) · 2E = 2E and (1 − c2 )s− = vu 2E =
(1+v)2
c2 s+ . Consequently, the single quadratic polynomial P (t) := c0 + c1 (t − x0 ) + c2 (t − x0 )2 with
c0 := E − (1 − c2 )s2− = −E + c2 s2+ and c1 := −2(1 − c2 )s− = −2c2 s+ satisfies

(

(x0 − t)2+ − P (t)

=

−E + (1 − c2 )(x0 − t − s− )2
+E − c2 (t − x0 − s+ )2

for t ∈ [−1, x0 ],
for t ∈ [x0 , 1].

Thus the continuous error (x0 − t)2+ − P (t) has maximum modulus E on [−1, 1] and attains
±E with alternating signs at the four points −1 < x0 − s− < x0 + s+ < 1. By Chebyshev’s
equioscillation theorem, P is the unique best quadratic L∞ -approximant to (x0 − t)2+ on [−1, 1],
and its exact error is
1
uv
(1 − x20 ).
(5.4)
E(x0 ) =
2 (1 + u)(1 + v)
√
Setting r := sin θ + cos θ ∈ (1, 2] gives sin θ cos θ = 21 (r2 − 1) and hence
√
1 2
√
uv
r−1
2−1
2 (r − 1)
=
=
≤ √
= 3 − 2 2,
1
2
(1 + u)(1 + v)
r+1
1 + r + 2 (r − 1)
2+1
√
with equality uniquely at r = 2 (θ = π/4,√i.e. x0 = 0). Since 1 − x20 ≤ 1 with equality
uniquely at x0 = 0, (5.4) proves E(x0 ) ≤ 3−22 2 for all x0 ∈ (−1, 1) with strict inequality for
√

x0 ̸= 0, yielding λ3 (3, 1, 1, 1) = 14 E(0) = 3−28 2 . Moreover, for both n = 2 and n = 3, this
˚ n -extremizer up to sign: at n = 2, any µ ∈ K2 with Φ0 (µ) = 1/8
uniquely determines the BV
must be supported on the unique equioscillation set {0, 1/2, 1} (forced by x0 = 1/2 maximizing
E1 ((x0 − t)+ )L∞ (0,1) = 12 x0 (1 − x0 ) ≤ 81 ), yielding µ = ±( 14 δ0 − 12 δ1/2 + 14 δ1 ); at n = 3, any µ ∈ K3
√

2
with Φ0 (µ) = 3−2
must attain its peak at the midpoint (x0 = 0 on [−1, 1]) and be supported
16
√
√
on the unique four-point Chebyshev alternation set {−1, −( 2 − 1), 2 − 1, 1}, uniquely fixing
the symmetric four-atom B-spline measure up to sign.

19


Second-Order Case n = 2 for All 1 ≤ p ≤ ∞ (Proof of Theorem 1.4)

6

Proof of Theorem 1.4. Let u ∈ W̊p2 (0, 1) \ {0} and set v := u′ ∈ W̊p1 (0, 1). Then v(0) = v(1) = 0
R
and 01 v(x) dx = u(1) − u(0) = 0, so writing v+ := max(v, 0) and v− := max(−v, 0) gives
Z 1
0

v+ (x) dx =

Z 1
0

v− (x) dx =

1
∥v∥L1 (0,1) .
2

First recall the sharp first-order Poincaré inequality on an open interval I = (a, b): for any
w ∈ W̊p1 (I), setting m := (a + b)/2 and integrating by parts against m − x yields
Z b
a

w(x) dx =

Z b
a

(m − x) w′ (x) dx ≤ ∥m − ·∥Lp′ (a,b) ∥w′ ∥Lp (a,b) =

(b − a)2−1/p
∥w′ ∥Lp (a,b) ,
2 (p′ + 1)1/p′
′

with equality (for 1 < p ≤ ∞) if and only if w′ (x) = c sgn(m − x) |m − x|p −1 for some c ≥ 0. Set
1
Cp := 2(p′ +1)
1/p′ .

Now decompose the open set E+ := {x ∈ (0, 1) : v(x) > 0} = k Ik into its countable disjoint
P
open component intervals Ik , and let θ := |E+ | = k |Ik | ∈ (0, 1). On each Ik , v|Ik ∈ W̊p1 (Ik ), so
applying the sharp Poincaré bound on each Ik and Hölder’s inequality (for 1 ≤ p < ∞) gives
F

Z

v+ dx ≤ Cp

E+

X

|Ik |2−1/p ∥v ′ ∥Lp (Ik )

k

≤ Cp

X

|Ik |

2p−1
p−1

!1−1/p

∥v ′ ∥Lp (E+ ) ≤ Cp θ2−1/p ∥v ′ ∥Lp (E+ ) ,

k

|Ik |∥v ′ ∥L1 (Ik ) ≤ θ ∥v ′ ∥L1 (E+ )
where the final step uses ℓ1 ,→ ℓr for r = 2p−1
p−1 > 1 (and for p = 1,
P
|Ik |2 ∥v ′ ∥L∞ (Ik ) ≤ θ2 ∥v ′ ∥L∞ (E+ ) directly). Repeating on E− := {v < 0}
directly; for p = ∞,
(with |E− | ≤ 1 − θ) gives
P


1
∥v∥L1 (0,1) ≤ Cp min θ2−1/p A, (1 − θ)2−1/p B ,
2

where A := ∥v ′ ∥Lp (E+ ) and B := ∥v ′ ∥Lp (E− ) satisfy Ap + B p ≤ ∥v ′ ∥pLp (0,1) (or max(A, B) ≤ ∥v ′ ∥L∞
at p = ∞). For p = ∞, min(θ2 , (1−θ)2 ) ≤ 14 uniquely at θ = 1/2, giving ∥v∥L1 ≤ 2C∞ · 14 ∥v ′ ∥L∞ =
1
1
1
′ ∞
−α and
8 ∥v ∥L . For 1 ≤ p < ∞, write α := 2 − p ≥ 1 and M := 2 ∥v∥L1 /Cp ; then A ≥ M θ
B ≥ M (1 − θ)−α , so
∥v ′ ∥pLp (0,1) ≥ M p θ−αp + (1 − θ)−αp


≥ M p · 2 · 2αp = M p · 22p ,

by strict convexity of t 7→ t−αp on (0, 1) (with equality uniquely at θ = 1/2 and A = B) and the
exponent identity αp + 1 = (2p − 1) + 1 = 2p. Taking p-th roots gives M ≤ 41 ∥v ′ ∥Lp (0,1) , hence
∥u′ ∥L1 (0,1) = 2Cp M ≤

Cp ′′
1
∥u ∥Lp (0,1) =
∥u′′ ∥Lp (0,1) .
′
2
4 (p + 1)1/p′

For 1 < p ≤ ∞, equality forces θ = 1/2, E+ and E− to each consist of a single open interval of
length 1/2 (by strictness of ℓ1 ,→ ℓr ), hence either (E+ , E− ) = ((0, 1/2), (1/2, 1)) or (E+ , E− ) =
((1/2, 1), (0, 1/2)), and on each half-interval v ′ must equal the sharp Poincaré extremizer with
matching sign (c > 0 on E+ and −c < 0 on E− ), uniquely determining u = ±c u∗,2,p for c > 0 (i.e.
u = γ u∗,2,p for γ ∈ R \ {0}). Since u∗,2,p is symmetric and unimodal, ∥u′∗,2,p ∥L1 = 2∥u∗,2,p ∥L∞ ,
giving (1.11). At p = 1, 2λ3 (2, 0, 1, ∞) ≥ 1/4 is attained in the limit by shrink-and-mollify
approximations of the symmetric tent function (Lemma 5.1, smoothing the kinks near x = 0, 1/2, 1
so the approximants lie in W̊12 (0, 1)), proving (1.11) for p = 1 as well.
20


Figure 3: (a) Resolution map of the Nazarov–Shcheglova conjecture across (n, p): this work
completely resolves n = 2 for all p ∈ [1, ∞] (purple), p = 1 constant identity for all n ≥ 2
(green), and p = 2 for all n ≥ 2 (blue), generalizing the single point (3, 2) of [7] (orange circle).
(b) Super-exponential decay of the sharp constants λ3 (n, 1, p, 1) for p = 2 (exact closed form,
2 ≤ n ≤ 8) and p = 1 (exact proved values for n = 2, 3 and numerical B-spline/Remez evaluations
for 4 ≤ n ≤ 6), alongside 2λ3 (n, 0, ∞, ∞) (2 ≤ n ≤ 6) for reference.

7

Independent Three-Layer Verification and Open Problems

Although every theorem in Sections 2–6 is proved by completely self-contained, human-verifiable
analytic arguments requiring zero computer assistance, we additionally audited every algebraic,
polynomial, Bernoulli, and rational contraction step using an independent three-layer verification
pipeline available in our public MIT repository:
https://github.com/lluiseriksson/nazarov-shcheglova-sobolev-sharp
1. Layer 1 (AST-Pure Zero-Float Exact-Q Verification): The standalone verifier scripts/
verify_zero_float.py uses only the Python standard library and is audited by its own
AST walker (C01: 0 floating-point literals, 0 ast.Div nodes, 0 ast.Pow nodes, 0 third-party
numeric imports). All 12 certificates C01–C12 pass deterministically with SHA-256 seal
0dc5949d259ccdce629366f8359fcbc26d3bdb3f3bb4bfdf2b3b4e5f3e692189,

independently checking Boggio’s axioms in Q[x] for m = 1, . . . , 6 (C02), the exact closed-form
constants λ3 (n, 1, 2, 1)2 via both Legendre projection and Wn integration for n = 2, . . . , 10
1
(C03), the universal origin ratio 2(n−1)
(C04), the quartic diagonal envelope and lower bound
W m on a dense rational grid (C05), the exact rational contractions for n ≥ 5, n = 4, and
n = 3 (C06–C08), B-spline divided-difference orthogonality and p = 1 constants (C09), n = 2
exponents (C10), quantitative stability deficits (C11), and the deterministic SHA-256 certificate
ledger seal (C12).
2. Layer 2 (Constructive Init-Only Lean 4.36.0 Formalization): The standalone module
lean/NazarovShcheglovaSharp.lean contains 56 constructive theorems (T01–T56) compiled
under lean -DwarningAsError=true and audited via lean/AuditAxioms.lean with zero
sorry, zero Classical.choice, zero Lean.ofReduceBool, and zero external dependencies.
The mechanized theorems cover the exact origin cancellation (T01), Boggio’s perfect-square,
endpoint, and origin-ratio identities (T02–T06), the parity L1 -constraint (T07–T10), the
all-m binomial domination identity (T11–T15), inductive proofs of both Bernoulli bounds
1 m
94
< 1 (T21–T28),
(1 − 4m
) ∈ [ 34 , 54 ] for all m ≥ 1 (T16–T20), the all-n ≥ 5 contraction 15(2m−1)
21


the n = 4 rational contraction 478813
518400 < 1 (T29–T34), the n = 3 SOS and polynomial positivity
proofs (T35–T44), exact constants and the universal recurrence for λ3 (n, 1, 2, 1)−2 (T45–T50),
the squared two-piece Cauchy–Schwarz inequality (T51), and the p = 1/n = 2 algebraic pillars
(T52–T56). Honest scope note: Infinite-dimensional functional-analytic ingredients (Sobolev
duality, integration by parts, Bauer/Dubins extreme-point theory, and L2 integral estimates)
are proved analytically in Sections 2–6, whereas Layer 2 mechanically certifies every algebraic,
SOS, inductive Bernoulli, and rational contraction inequality in the proof.
3. Layer 3 (Adversarial Numerical Stress Suite): All 8/8 pytest checks in tests/test_
adversarial.py pass, including adversarial multi-start maximization over σ ∈ {−1, +1}160
for n = 2, . . . , 7, direct checks of both dual and primal quantitative stability on random
perturbations in W̊2n (0, 1), random B-spline unimodality for n = 2, . . . , 5, and numerical
verification of Wn (x) = −4∂x Gn (x, 0) and the n = 2 all-p scaling law.

7.1

Open Problems

Our proofs reveal clearly why p = 2 (exact Hilbert-space odd–even orthogonality plus Boggio’s
totally positive Green’s kernel) and p = 1 (Dubins’s extreme-point characterization via Curry–
Schoenberg B-splines) yield complete all-n resolutions, while pointing to three natural directions
for the remaining interior n ≥ 3, p ∈ (1, ∞] \ {2}:
Open Problem 7.1 (The p = ∞ regime via Chebyshev-II Lagrange interpolation). In the dual
formulation (2.3) for p = ∞ (p′ = 1), the best L1 (−1, 1) polynomial approximant P∗ ∈ Pn−1

n−2 |t|
kπ
of Ψn (t) = t(n−1)!
interpolates Ψn at the n Chebyshev-II nodes zk = cos n+1
(1 ≤ k ≤ n).
Letting Lz F ∈ Pn−1 denote Lagrange interpolation at these nodes, our numerical experiments for
n = 3, 4, 5, 6 suggest that the fixed-node operator norm sup∥F (n−1) ∥∞ ≤1 ∥F − Lz F ∥L1 (−1,1) already
equals En−1 (Ψn )L1 (−1,1) for every n ≥ 3 (even though this fails at n = 2). Does this fixed-node
operator norm identity hold for all n ≥ 3? An affirmative answer would immediately resolve the
Nazarov–Shcheglova conjecture for p = ∞ and all n ≥ 3.
Open Problem 7.2 (Symmetry of p = 1 extremal B-splines for n ≥ 4). Theorem 1.3 proves
λ3 (n, 1, 1, 1) = 2λ3 (n, 0, 1, ∞) for all n ≥ 2 and proves midpoint symmetry and uniqueness of the
˚ n -extremizer explicitly for n = 2, 3. Establish analytically that x0 = 0 uniquely maximizes
BV

En−1 (x0 − t)n−1
over x0 ∈ (−1, 1) for all n ≥ 4, thereby proving midpoint symmetry of
+
L∞ (−1,1)
the extremal B-spline for all n ≥ 2 at p = 1.
Open Problem 7.3 (Non-Hilbert interior p ∈ (1, ∞) \ {2} and sharp stability exponent). Extend
the parity-contraction method to Lp for n ≥ 3 and p ∈ (1, ∞) \ {2} using Clarkson’s inequalities or
nonlinear polyharmonic p-Laplacian Green’s operators, and determine whether the primal stability
(n)
deficit (1.9) can be sharpened to a pure quadratic Sobolev distance cn inf c∈R ∥u(n) − c u∗,n ∥2L2 (0,1)
for all n ≥ 3.

A

Explicit Polynomials Wn (x), Sharp Constants, and Contraction
Ledger

For reference and immediate verification, Table 1 lists the exact closed-form constants λ3 (n, 1, 2, 1),
(n)
exact origin ratios Keven (0, 0)/Wn′ (0), proved rational contraction bounds θn , and exact origin-ratio
(n)
1
scales n−1
= 2Keven (0, 0)/Wn′ (0) for n = 2, . . . , 8, together with the explicit polynomials Wn (x)
for n = 2, . . . , 6.

22


n

1/λ3 (n, 1, 2, 1)2

2

48

3

5,120

4

1,032,192

5

339,738,624

6

166,094,438,400

7

113,065,014,067,200

8

102,280,351,186,944,000

(n)

Exact λ3 (n, 1, 2, 1) Keven (0, 0)/Wn′ (0)
4

1
√

1
2
1
4
1
6
1
8
1
10
1
12
1
14

3

1
√
32 5
1√
384 7
1
18432
1 √
122880 11
1 √
2949120 13
1 √
82575360 15

Proved θn

1
Scale n−1

(Thm 1.4)

—

3
= 0.7500
4
478813
≈ 0.9236
518400
94
≈ 0.8952
105
94
≈ 0.6963
135
94
≈ 0.5697
165
94
≈ 0.4821
195

1
= 0.5000
2
1
≈ 0.3333
3
1
= 0.2500
4
1
= 0.2000
5
1
≈ 0.1667
6
1
≈ 0.1429
7

√
−1
Table 1: Exact sharp constants λ3 (n, 1, 2, 1) = 4n−1 (n − 1)! 2n − 1 , universal origin ratios,
1
proved pure-rational contraction bounds θn < 1, and origin-ratio scales n−1
for n = 2, . . . , 8.
The exact odd-kernel weight polynomials Wn (x) = −4 ∂x Gn (x, 0) on [0, 1] for n = 2, . . . , 6 are:
W2 (x) = x(1 − x),
x(1 − x)2 (1 + 2x)
,
24
x(1 − x)3 (3 + 9x + 8x2 )
,
W4 (x) =
2880
x(1 − x)4 (5 + 20x + 29x2 + 16x3 )
W5 (x) =
,
322560
x(1 − x)5 (35 + 175x + 345x2 + 325x3 + 128x4 )
W6 (x) =
.
232243200
W3 (x) =

References
[1] H. Bauer, Minimalstellen von Funktionen und Extremalpunkte, Arch. Math. 9 (1958), 389–393.
[2] T. Boggio, Sulle funzioni di Green d’ordine m, Rend. Circ. Mat. Palermo 20 (1905), 97–135.
[3] H. B. Curry and I. J. Schoenberg, On Pólya frequency functions IV: The fundamental spline
functions and their limits, J. Analyse Math. 17 (1966), 71–107.
[4] J. Dolbeault, M. J. Esteban, A. Figalli, R. L. Frank, and M. Loss, Sharp stability for Sobolev
and log-Sobolev inequalities, with optimal dimensional dependence, Camb. J. Math. 13 (2025),
359–430.
[5] L. E. Dubins, On extreme points of convex sets, J. Math. Anal. Appl. 5 (1962), 237–244.
[6] R. L. Frank and P. Ivanisvili, The sharp constant in the Chang–Marshall inequality, preprint,
arXiv:2610.15378 (2026).
[7] M. Jleli and B. Samet, On the Nazarov–Shcheglova conjecture for sharp Sobolev inequalities:
The case (n, p) = (3, 2), preprint, arXiv:2609.34516 (2026).
[8] A. I. Nazarov and A. P. Shcheglova, Steklov-type 1D inequalities (a survey), Proc. Steklov
Inst. Math. 331 (2025), 134–147; arXiv:2101.10752v3.
[9] A. Pinkus, n-Widths in Approximation Theory, Ergebnisse der Mathematik und ihrer Grenzgebiete (3), Vol. 7, Springer-Verlag, Berlin, 1985.
[10] G. Talenti, Best constant in Sobolev inequality, Ann. Mat. Pura Appl. (4) 110 (1976), 353–372.

23
