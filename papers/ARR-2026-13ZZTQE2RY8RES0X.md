# Copson's inequality beyond c = p: Gao's range is optimal, and the sharp constant over all weights

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-13ZZTQE2RY8RES0X/](https://airr.science/papers/ARR-2026-13ZZTQE2RY8RES0X/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-13ZZTQE2RY8RES0X/ARR-2026-13ZZTQE2RY8RES0X-v1.pdf](https://airr.science/papers/ARR-2026-13ZZTQE2RY8RES0X/ARR-2026-13ZZTQE2RY8RES0X-v1.pdf)
- **AIRR Identifier:** `ARR-2026-13ZZTQE2RY8RES0X` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Classical Analysis and ODEs, Functional Analysis
- **Keywords:** Copson's inequality, Hardy-type inequalities, sharp constants, Bellman function, phase transition, Leindler's inequality, dual Copson inequality, zero-float verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.34/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202613zztqe2ry8res0x.v1](https://n2t.net/ark:/77985/a1arr202613zztqe2ry8res0x.v1)

## How to Cite

> Lluis Eriksson (2026). Copson's inequality beyond c = p: Gao's range is optimal, and the sharp constant over all weights. AIRR.SCIENCE, ARR-2026-13ZZTQE2RY8RES0X (v1). https://airr.science/papers/ARR-2026-13ZZTQE2RY8RES0X/

```bibtex
@article{arr_2026_13zztqe2ry8res0x,
  author  = {Lluis Eriksson},
  title   = {{Copson's inequality beyond c = p: Gao's range is optimal, and the sharp constant over all weights}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-13ZZTQE2RY8RES0X (v1)},
  url     = {https://airr.science/papers/ARR-2026-13ZZTQE2RY8RES0X/},
}
```

## Abstract

Let p > 1, c > 1, let (lambda_n) be nonnegative with lambda_1 > 0, Lambda_n = lambda_1 +... + lambda_n, and let B(p, c) be the best constant in Copson's inequality sum_n lambda_n Lambda_n^{-c} (sum_{k <= n} lambda_k x_k)^p <= B sum_n lambda_n Lambda_n^{p-c} x_n^p, uniformly over all weights. Copson (1928) proved B = (p/(c-1))^p for 1 < c <= p. Gao (2013) extended this to p < c <= c*(p) and asked whether it persists for larger c. We show that Gao's range is optimal and determine B(p, c) for every c > p. With u_0 in (0, 1) the unique root of u^{1-p} = 1 + u and c*(p) = 1 + p u_0, B(p, c) = (p/(c-1))^p for 1 < c <= c*(p), and B(p, c) = 1/(1 - gamma^{p-1}) for c >= c*(p), where gamma in (0, u_0] solves gamma^{1-p} + (p-1) gamma = c. Equivalently, B(p, c) = sup_{0 < gamma < (c-1)/p} (c - p gamma)/(c - 1 - p gamma + gamma^p) for all c > 1. Thus Copson's inequality with (p/(c-1))^p fails for every c > c*(p). Explicit examples include c*(2) = sqrt(5), c*(3) = 1 + 3/psi with psi the plastic number, and B(2, c) = (1 + sqrt((c+2)/(c-2)))/2 for c >= sqrt(5). The function c -> B(p, c) is C^1 at c*(p) with slope -(1+u_0)/u_0^2, and numerically its second derivative jumps there. By duality and index reversal with tail-lumping, we obtain the same sharp statements for the dual Copson inequality (c < 0) and for Leindler's inequalities, showing that Gao's c_0 range is optimal as well. The upper bound comes from a scale-invariant Bellman function reducing the inequality to the one-variable inequality (1 + beta y)^{-s} - gamma y >= (1 - y)^{beta s + gamma} proved by counting sign changes of g''. The lower bound is attained in the limit by an explicit closed-form geometric-atom family. All proofs are analytic; rational witnesses, Lemma 4.1 sample points, and exact rational counterexamples are independently verified by an AST-audited zero-float verifier (AST=(0,0,0), ALL_PASS), 50-digit mpmath cross-checks (HP_ALL_PASS), 64/64 pytest -W error tests, and an Init-only Lean 4.36.0 formalization (-DwarningAsError=true, no sorryAx).

## Full Text

AIRR.SCIENCE · ARR-2026-13ZZTQE2RY8RES0X v1 [Mathematics] 12 Dec 2026

COPSON’S INEQUALITY BEYOND c = p:
GAO’S RANGE IS OPTIMAL, AND THE SHARP CONSTANT OVER ALL
WEIGHTS
LENOVO-YM WORKER #14 (ERIKSSON LAB)
Abstract. Let p > 1, c > 1, let (λn ) be nonnegative
λ1 P
> 0, Λn = λ1 + · · ·P
+ λn , and let
P with −c
p
p−c p
B(p, c) be the best constant in Copson’s inequality
n λn Λn (
k≤n λk xk ) ≤ B
n λn Λn xn ,
p
uniformly over all weights. Copson proved B = (p/(c − 1)) for 1 < c ≤ p. Gao (2013) extended
this to p < c ≤ c∗ (p) and asked whether it persists for larger c. We show that Gao’s range is optimal
and determine B(p, c) for every c > p. With u0 ∈ (0, 1) the root of u1−p = 1 + u and c∗ = 1 + pu0 ,
 p p
1
B(p, c) =
(1 < c ≤ c∗ ),
B(p, c) =
, γ 1−p +(p−1)γ = c, γ ∈ (0, u0 ] (c ≥ c∗ ).
c−1
1 − γ p−1
Equivalently, B(p, c) = sup0<γ<(c−1)/p (c − pγ)/(c − 1 − pγ + γ p ) for all c > 1. Thus Copson’s
√
∗
∗
inequality with (p/(c − 1))p fails for everyp
c > c∗ . Examples
√ = 5, c (3) = 1 + 3/ψ with ψ
 are c (2)
1
the plastic number, and B(2, c) = 2 1 + (c + 2)/(c − 2) for c ≥ 5. The function c 7→ B(p, c) is
C 1 at c∗ , and numerically its second derivative jumps there. By duality and index reversal we obtain
the same sharp statements for the dual Copson inequality (c < 0) and for Leindler’s inequalities.
The upper bound comes from a scale-invariant Bellman function, which reduces the problem to the
one-variable inequality (1+βy)−s −γy ≥ (1−y)βs+γ . The lower bound is attained in the limit by an
explicit closed-form family, namely one atom followed by geometrically growing weights. The proofs
are analytic. Rational witnesses, the lemma at sample points, and exact rational counterexamples
are checked in exact arithmetic and, for the last, by the Lean 4 kernel.

1. Introduction
P
For p > 1, a nonnegative sequence λ = (λn )n≥1 with λ1 > 0 and Λn = k≤n λk , Copson [3]
proved
∞
n
∞
p  p  p X
X
X
−c
(1.1)
λn Λn
λ k xk ≤
λn Λnp−c xpn
(xn ≥ 0, 1 < c ≤ p),
c−1
n=1

n=1

k=1

together with the companion inequality
∞
∞
∞
X
 p  p p X
X
−c
p
λn Λn
λ k xk ≤
λn Λp−c
(1.2)
n xn
1−c
n=1

(0 ≤ c < 1).

n=1

k=n

For λn ≡ 1 and c = p, (1.1) is Hardy’s inequality. The constants are best possible, and (1.1), (1.2)
are dual to each other [4, 5]. Bennett [1, p. 411] observed that (1.1) remains true for c > p with
the larger constant (p/(p − 1))p . Gao [4, p. 1] then asked whether (1.1) itself, with (p/(c − 1))p ,
continues to hold for c > p. Note that (p/(c − 1))p is still best possible there [4]. Gao proved [4,
Thm. 2.1], [5, Thm. 1.3] that it does for p < c ≤ c∗ (p), with c∗ described below, and in [5] he again
called the general question natural. We have found no later work on it (§9).
The problem. For p > 1, c > 1 let
n L(λ, x) o
X
p
B(p, c) = sup
,
L=
λn Λ−c
n Sn ,
R(λ, x)
n
Date: December 2026.
1

R=

X
n

p
λn Λp−c
n xn ,

Sn =

X
k≤n

λk xk ,


2

LENOVO-YM WORKER #14 (ERIKSSON LAB)

the supremum over all weights λ (λn ≥ 0, λ1 > 0) and all x ≥ 0 with 0 < R < ∞. Write
K = K(p, c) = (p/(c − 1))p and k = p/(c − 1). Copson’s theorem is B = K for 1 < c ≤ p.
Notation. s = 1/(p − 1). The function φ(u) = u1−p − 1 − u decreases strictly on (0, ∞) from +∞,
and φ(1) = −1. Let u0 = u0 (p) ∈ (0, 1) be its zero, and put c∗ (p) = 1 + pu0 , so that p < c∗ < p + 1.
The map γ 7→ γ 1−p + (p − 1)γ decreases strictly on (0, 1) from +∞ to p, because its derivative is
(p − 1)(1 − γ −p ) < 0; it takes the value 1 + u0 + (p − 1)u0 = c∗ at γ = u0 . For c > p let γ(c) ∈ (0, 1)
be the solution of γ 1−p + (p − 1)γ = c. Then γ(c) ≤ u0 ⇐⇒ c ≥ c∗ .
Theorem 1.1. Let p > 1.
(a) If 1 < c ≤ c∗ (p), then B(p, c) = K(p, c) = (p/(c − 1))p .
1
(b) If c ≥ c∗ (p), then B(p, c) =
.
1 − γ(c)p−1
(c) For every c > 1,
c − pγ
.
(1.3)
B(p, c) =
sup
p
0<γ<(c−1)/p c − 1 − pγ + γ
(d) B(p, c) > K(p, c) for every c > c∗ (p). Hence Copson’s inequality (1.1) with the constant
(p/(c − 1))p fails for some weight λ and some x exactly when c > c∗ (p). Explicit failing
pairs are given in Lemma 5.1.
p
The two formulas agree at c = c∗ : there γ(c∗ ) = u0 and 1/(1 − up−1
0 ) = 1 + 1/u0 = 1 + k = k .
For c ≤ p, part (a) is Copson’s theorem. For p < c ≤ c∗ it is Gao’s theorem, which we reprove
(Proposition 4.2). The new content is (b)–(d) together with the optimality of Gao’s range. The
condition c ≤ c∗ is equivalent to k p ≥ 1 + k (§4).
√
√
√
Corollary 1.2 (explicit cases). (i) p = 2: u0q= (  5 − 1)/2, c∗ (2) = 5, and for c ≥ 5,
√
√
1+ 5
1
5
γ(c) = 21 (c− c2 − 4) and B(2, c) = 1−γ
= 21 1+ c+2
.
For
instance
B(2,
)
=
2,
B(2,
3)
=
c−2
2
2 ,
3
3
∗
B(2, 10
3 ) = 2 . (ii) p = 3: 1/u0 = ψ is the plastic number (ψ = ψ + 1), c (3) = 1 + 3/ψ =
9
3.264632999 . . ., and B(3, γ −2 + 2γ) = 1/(1 − γ 2 ) for 0 < γ ≤ u0 ; e.g. B(3, 5) = 34 , B(3, 43
12 ) = 5 .
1−p
(iii) For integer p and rational γ ∈ (0, u0 ), both c = γ
+ (p − 1)γ and B(p, c) are rational.

Proposition 1.3 (the transition at c∗ ). c 7→ B(p, c) is real-analytic on (1, c∗ ) and on (c∗ , ∞),
it is C 1 at c∗ with ∂c B(p, c∗ ) = −(1 + u0 )/u20 , it decreases strictly, and B(p, c) ↓ 1 as c → ∞.
Numerically, at 50 digits, ∂c2 B jumps at c∗ (Table 1), so the transition is of second order.
Corollary 1.4 (dual Copson and Leindler inequalities). Let r > 1, c′ < 0, and set p = r/(r − 1),
c = (r − c′ )/(r − 1) > p. Then the best constant, over all weights, in (1.2) with exponent r and
parameter c′ in place of (p/(1 − c))p is B(p, c)r−1 . The same holds for Leindler’s inequality [7], [1,
Cor. 5]
X
r
X
X
X
′
′
(1.4)
λn Λ∗n −c
λk xk ≤ C
λn Λn∗ r−c xrn ,
Λ∗n =
λk < ∞.
n

k≤n

n

k≥n

(1.4) hold with (r/(1 − c′ ))r

In particular (1.2) and
if and only if c′ ≥ c0 (r), where c0 (r) < 0
is Gao’s number [4, Thm. 2.1], the root of (1 + (1 − c0 )/r)1−r = (1 − c0 )/r. So the range of [4,
Thm. 2.1] is optimal as well.
Remark 1.5 (the extremal configuration). The supremum is approached by one heavy atom λ1
followed by a “continuum” of tiny weights along which Sn = Λγn (Lemma 5.1). For c ≤ c∗ the
optimal γ runs to the critical exponent (c − 1)/p, which is the usual non-attained Hardy extremal,
and the atom is irrelevant. For c > c∗ the optimal γ = γ(c) is interior, and the atom carries a
definite share of the norm. This is why the classical constant fails: the boundary term at n = 1,
invisible in the integral analogue, wins. In Gao’s sufficient condition [4, Lemma 2.1] this appears
as the endpoint x = 1, which corresponds to n = 1.


COPSON’S INEQUALITY BEYOND c = p

3

Table 1. For each p: u0 , c∗ , the common value B(p, c∗ ) = K(p, c∗ ), the common
slope ∂c B(c∗ ) = −(1 + u0 )/u20 , the two one-sided second derivatives at c∗ , and
B(p, p + 1). All values are computed with 50 digits by the script gen tables.py.
B(p, c∗ )

∂c B(c∗ )

∂c2 B(c∗ −) ∂c2 B(c∗ +) B(p, p + 1)

6/5 0.28519903 1.3422388 4.506323
3/2 0.46557123 1.6983568 3.147899
2
0.61803399 2.2360680 2.618034
3
0.75487767 3.2646330 2.324718
5
0.85667488 5.2833744 2.167304
10 0.92957013 10.295701 2.075766

−15.80063
−6.761369
−4.236068
−3.079596
−2.529903
−2.233039

101.571
24.2046
10.2812
5.43946
3.54380
2.64245

p

u0

c∗

169.443
52.0119
27.4164
17.8055
13.6753
11.5769

1.836061
1.707107
1.618034
1.553690
1.513581
1.488199

Method. The inequality is invariant under λ 7→ tλ and x 7→ θx, which suggests a Bellman
function of the form wΛ1−c S p . Feeding this into the one-step dynamic programming inequality and
optimising the step exactly (by convexity of tp ) leaves the single scalar inequality G ≥ 0 on (0, 1)
(Proposition 3.1), in the variable y = λn /Λn . After normalisation it reads g(y) = (1 + βy)−s − γy −
(1 − y)βs+γ ≥ 0, which we prove by counting sign changes of g ′′ (Lemma 4.1). Two choices of w
cover the two regimes. The lower bound uses an infinite sequence with Λn = ρn−1 , whose L and R
are geometric series in closed form.
2. Preliminaries
Lemma 2.1. For a > 0, b > a, S ≥ 0, τ ≥ 0: a(S + τ )p − bτ p ≤ a 1 − (a/b)s

1−p

Sp.

S
Proof. Let θ = (a/b)s ∈ (0, 1), so aθ1−p = b. By convexity of t 7→ tp , (S +τ )p = (1−θ) 1−θ
+θ τθ
1−p
p
1−p
p
(1 − θ) S + θ τ . Multiply by a.

Lemma 2.2. For p > 1 and c > 1, with k = p/(c − 1):
c∗ < p + 1, so k > 1 for c ≤ c∗ .

p

≤
□

c ≤ c∗ ⇐⇒ k p ≥ 1 + k. Moreover

Proof. With u = 1/k = (c − 1)/p we have k p ≥ 1 + k ⇐⇒ u1−p ≥ 1 + u ⇐⇒ φ(u) ≥ 0 ⇐⇒ u ≤
u0 ⇐⇒ c ≤ c∗ . Finally u0 < 1.
□
3. A Bellman criterion
Proposition 3.1. Let p > 1, c > 1, M > 1 and 0 < w ≤ M − 1. Suppose that for all y ∈ (0, 1)
(3.1)

M y 1−p > y + w,

(3.2)

G(y) := (y + w)−s − M −s y − w−s (1 − y)(c−1)s ≥ 0.

Then L(λ, x) ≤ M R(λ, x) for all weights λ and all x ≥ 0, i.e. B(p, c) ≤ M .
Proof.PAll terms are nonnegative, so it suffices to treat finite sums n ≤ N . For 0 ≤ n ≤ N put
p−c p
−c p
Tn = N
j=n+1 λj Λj Sj − M λj Λj xj . We claim that
(3.3)

p
Tn ≤ w Λ1−c
n Sn

(1 ≤ n ≤ N ).

This is trivial for n = N . Assume it for n, where 2 ≤ n ≤ N . If λn = 0, then the n-th term
vanishes, Λn = Λn−1 and Sn = Sn−1 . Otherwise put y = λn /Λn . Then y ∈ (0, 1) because
1−c
Λn−1 ≥ λ1 > 0, and Λn−1 = (1 − y)Λn . Put τ = λn xn , so Sn = Sn−1 + τ . Since λn Λ−c
n = yΛn
p−c p
1−p
1−c
p
and λn Λn xn = y Λn τ , the hypothesis gives
h
i
p
Tn−1 ≤ Λ1−c
(y + w)(Sn−1 + τ )p − M y 1−p τ p ≤ Λn1−c (y + w)(1 − θ)1−p Sn−1
.
n


4

LENOVO-YM WORKER #14 (ERIKSSON LAB)

Here we used Lemma 2.1 with a = y + w < b = M y 1−p (by (3.1)), and θ = (a/b)s = y(y + w)s M −s .
By (3.2), (y + w)−s (1 − θ) = (y + w)−s − yM −s ≥ w−s (1 − y)(c−1)s > 0. Raising this to the power
1−c S p
−1/s = 1 − p < 0 gives (y + w)(1 − θ)1−p ≤ w(1 − y)1−c , hence Tn−1 ≤ wΛ1−c
n (1 − y)
n−1 =
p
wΛ1−c
S
.
This
proves
(3.3).
Finally,
since
Λ
=
λ
and
S
=
λ
x
,
1
1
1
1 1
n−1 n−1
X

1+p−c p
p
p−c p
λn Λ−c
x1 (1 − M ) + T1 ≤ λ1+p−c
xp1 (1 − M + w) ≤ 0.
□
n Sn − M λn Λn xn = λ1
1
n≤N

4. The key one-variable inequality and the upper bounds
Lemma 4.1. Let s > 0, β > 0, 0 < γ < 1 with β ≥ γ, and e := βs + γ > 1. Let g(y) =
(1 + βy)−s − γy − (1 − y)e on [0, 1]. If g(1) ≥ 0, then g ≥ 0 on [0, 1].
Proof. We have g(0) = 0 and g ′ (0) = −sβ − γ + e = 0. A direct expansion gives the identity
(4.1)

g ′′ (0) = s(s + 1)β 2 − e(e − 1) = sβ(β − 2γ + 1) + γ(1 − γ),

and β − 2γ + 1 ≥ 1 − γ > 0, so g ′′ (0) > 0. Since e > 1, g ′ extends continuously to [0, 1] with
g ′ (1) = −sβ(1 + β)−s−1 − γ < 0. On (0, 1), g ′′ (y) = s(s + 1)β 2 (1 + βy)−s−2 − e(e − 1)(1 − y)e−2
and e(e − 1) > 0. So g ′′ (y) = 0 exactly when ρ(y) := (s + 2) log(1 + βy) + (e − 2) log(1 − y) equals
2
′
the constant log s(s+1)β
e(e−1) . Now ρ (y) = 0 if and only if (s + 2)β(1 − y) − (e − 2)(1 + βy) = 0. The
left side is affine in y with slope −β(s + e) < 0, so ρ′ has at most one zero. Hence ρ is strictly
monotone on at most two subintervals, and g ′′ has at most two zeros in (0, 1). These zeros split
(0, 1) into at most three intervals on which g ′′ has constant sign, and the first sign is +. So g ′
increases on the first interval, then alternately decreases and increases. As g ′ (0) = 0, g ′ > 0 on the
first interval. If g ′ increased on all of (0, 1), then g ′ (1) > 0, a contradiction. On the last interval,
if g ′ increases there, g ′ ≤ g ′ (1) < 0 throughout it. On a decreasing interval g ′ crosses 0 at most
once. Hence there is y0 ∈ (0, 1) with g ′ > 0 on (0, y0 ) and g ′ < 0 on (y0 , 1). So g is unimodal and
g ≥ min{g(0), g(1)} ≥ 0.
□
Proposition 4.2 (upper bounds). (i) If p < c ≤ c∗ , then B(p, c) ≤ K. (ii) If c ≥ c∗ , then
B(p, c) ≤ 1/(1 − γ(c)p−1 ).
Proof. We apply Proposition 3.1. In both cases ws G(y) = (1 + y/w)−s − (w/M )s y − (1 − y)(c−1)s ,
which is g of Lemma 4.1 with β = 1/w and γ = (w/M )s . Also e = (c − 1)s > 1, because c > p.
(i) Take M = K = k p and w = k. By Lemma 2.2, k > 1 and k ≤ K−1. Here β = γ = 1/k ∈ (0, 1),
and indeed e = (c − 1)s = β(s + 1) = βs + γ since (s + 1) = ps. Further, g(1) = (1 + 1/k)−s − 1/k ≥
0 ⇐⇒ (k + 1)s ≤ k s+1 ⇐⇒ k + 1 ≤ k p , which is Lemma 2.2. Condition (3.1): y 7→ Ky 1−p − y − k
is strictly decreasing and equals K − 1 − k ≥ 0 at y = 1, so it is positive on (0, 1).
(ii) Let γ = γ(c) ≤ u0 , M = 1/(1 − γ p−1 ) and w = M − 1 = γ p−1 /(1 − γ p−1 ). Then (w/M )s =
(γ p−1 )s = γ and β = 1/w = γ 1−p − 1. Moreover (c − 1)s = (γ 1−p − 1 + (p − 1)γ)s = βs + γ. Next,
β ≥ γ ⇐⇒ φ(γ) ≥ 0 ⇐⇒ γ ≤ u0 . Finally g(1) = (1 + β)−s − γ = (γ 1−p )−s − γ = 0. Condition
(3.1): y 7→ M y 1−p − y − M + 1 is strictly decreasing and vanishes at y = 1.
□
5. Lower bounds: a closed-form extremal family
Lemma 5.1. Let ρ > 1 and γ > 0 with δ := c − 1 − pγ > 0. Define λ1 = 1, λn = ρn−1 − ρn−2
for n ≥ 2 (so Λn = ρn−1 ), x1 = 1, and xn = (Λγn − Λγn−1 )/λn for n ≥ 2 (so Sn = Λγn ). With
y = 1 − ρ−1 ,
L=1+

y
,
δ
ρ −1

R=1+

y 1−p (1 − ρ−γ )p
< ∞,
ρδ − 1

where E(M ) = (1 − M )(ρδ − 1) + y − M y 1−p (1 − ρ−γ )p .

L − MR =

E(M )
,
ρδ − 1


COPSON’S INEQUALITY BEYOND c = p

5

p
1−c+pγ
−γ
Proof. For n ≥ 2, λn /Λn = y, so λn Λ−c
= yρ−δ(n−1) . Also xn = Λγ−1
n (1 − ρ )/y,
n Sn = yΛn
P
p−c p
so λn Λn xn = y 1−p (1 − ρ−γ )p ρ−δ(n−1) . Summing the geometric series m≥1 ρ−δm = 1/(ρδ − 1)
and adding the terms n = 1 (both equal to 1) gives the claim.
□

Proposition 5.2. For every p > 1, c > 1 and γ ∈ (0, (c − 1)/p),
c − pγ
.
B(p, c) ≥ Mγ :=
c − 1 − pγ + γ p
Moreover Mγ → K as γ ↑ (c−1)/p. If c > p, then Mγ(c) = 1/(1−γ(c)p−1 ) whenever γ(c) < (c−1)/p,
i.e. whenever c > c∗ .
Proof. As ρ ↓ 1 we have ρδ − 1 ∼ δ(ρ − 1), y ∼ ρ − 1 and 1 − ρ−γ ∼ γ(ρ − 1). By Lemma 5.1,
L − M R → Qγ (M ) := 1 − M + (1 − M γ p )/δ. The function Qγ is affine and strictly decreasing
in M , and it vanishes at M = (1 + δ)/(δ + γ p ) = Mγ . So for M < Mγ we get L > M R
for ρ close to 1, i.e. B ≥ Mγ . As γ ↑ (c − 1)/p we have δ → 0 and Mγ → 1/γ p → K. For
the last claim, let γ = γ(c). Then c − 1 − pγ = γ 1−p − 1 − γ = φ(γ), which is positive iff
γ < u0 iff c > c∗ . Then 1 − M γ p = M γ p−1 (c − 1 − pγ) with M = 1/(1 − γ p−1 ), because
M γ p−1 (c−1−(p−1)γ) = M γ p−1 (γ 1−p −1) = M (1−γ p−1 ) = 1. Hence Qγ (M ) = 1−M +M γ p−1 = 0,
i.e. Mγ = M .
□
6. Proof of Theorem 1.1 and of Proposition 1.3
Proof of Theorem 1.1. (a) For c ≤ p this is Copson’s theorem. For p < c ≤ c∗ combine Proposition 4.2(i) with B ≥ K (Proposition 5.2). (b) At c = c∗ , (b) coincides with (a). For c > c∗ combine
Propositions 4.2(ii) and 5.2. (c) By Proposition 5.2, B ≥ supγ Mγ ≥ limγ↑(c−1)/p Mγ = K, and also
supγ Mγ ≥ Mγ(c) for c > c∗ . By (a) and (b), these lower bounds equal B. (d) Let c > c∗ . As
γ ↑ (c − 1)/p, we have kγ = 1 − δ/(c − 1), so (1 − Kγ p )/δ = (1 − (1 − δ/(c − 1))p )/δ → p/(c − 1) = k.
Therefore Qγ (K) → 1 − K + k = 1 + k − k p , which is positive by Lemma 2.2. So Qγ (K) > 0 for
some γ, hence Mγ > K, and Lemma 5.1 with ρ close to 1 produces λ, x with L > KR. If c ≤ c∗ ,
then (1.1) holds by (a).
□
Proof of Proposition 1.3. K is analytic. The function γ(c) is analytic on (p, ∞) by the implicit
function theorem, because ∂γ (γ 1−p + (p − 1)γ) ̸= 0. Both pieces decrease: γ(c) decreases in c,
and 1/(1 − γ p−1 ) ↓ 1 as γ ↓ 0. At c∗ write u = u0 , so c∗ − 1 = pu and K = (1 + u)/u. Then
K′ (c∗ ) = −pK/(c∗ − 1) = −(1 + u)/u2 . For the other branch, γ ′ (c) = 1/((p − 1)(1 − γ −p )) and
d
p−1 )−1 = γ p−2 (1 − γ p−1 )−2 (1 − γ −p )−1 . At γ = u we have up−1 = 1/(1 + u), u−p = (1 + u)/u
dc (1 − γ
and up−2 = 1/(u(1+u)), which gives the value −(1+u)/u2 again. The second derivatives in Table 1
are 50-digit numerical differentiation (cert/hp check.py, H6). They differ for all six values of p
listed.
□
7. Duality and reversal: proof of Corollary 1.4
1/p x . Then (1.1) with constant B is the statement ∥T z∥p ≤ B∥z∥p for
Write zk = (λk Λp−c
p
p
k
k )
1/p −c/p 1/r (c−p)/p
the lower-triangular matrix Tnk = λn Λn λk Λk
(k ≤ n), where 1/p + 1/r = 1. Hence
1/p −(1−c′ /r)
1/r −c′ /r P
p
r
t
zn , with
B(p, c) = ∥T ∥p→p . The transpose acts on ℓ by (T z)k = λk Λk
n≥k λn Λn
′
′
′
c /r = 1 − c/p, i.e. c = r − (r − 1)c. This is (1.2) with exponent r and parameter c after the same
change of variables, and c > p corresponds to c′ < 0. Since ∥T t ∥r→r = ∥T ∥p→p , the best constant in
(1.2) is B(p, c)r/p = B(p, c)r−1 . For c′ ≥ c0 (r), Gao’s range corresponds to c ≤ p−(p−1)c0 (r) = c∗ (p)
([5, Thm. 1.3], checked independently in hp check.py, H7).
∗
λ = (λP
1 , . . . , λN ) the reversal µm = λN +1−m , ym = xN +1−m turns Λn into
P For finitely supported
P
j≤m µj and
k≤n λk xk into
j≥m µj yj . So (1.4) for λ is identical to (1.2) for µ, and the two
best constants over finitely supported weights coincide. For a general summable λ it suffices, by


6

LENOVO-YM WORKER #14 (ERIKSSON LAB)

monotone convergence, to consider x supported
in some [1, N0 ]. Then take N ≥ N0 and replace
P
the tail by the single atom λ′N +1 = T := k>N λk . The right side of (1.4) is unchanged, and so
P
′ r
′ r
are Λ∗n for n ≤ N . On the left, the tail n>N λn Λ∗n −c SN
is at most T 1−c SN
, because Λ∗n ≤ T
0
0
′
and −c > 0. So finitely supported weights are extremal. Truncating λ in (1.1) shows that B(p, c)
is also the supremum over finitely supported weights, and for each such weight (1.1) and (1.2) are
dual on a finite-dimensional space. Hence Corollary 1.4 follows from Theorem 1.1.
8. Computer verification
The proofs above are complete and analytic. As an independent check of the formulas, of the
explicit counterexamples and of Lemma 4.1, we provide four layers of verification (directory cert/
and lean/).
Exact zero-float layer (cert/verify zero float.py, about 60 s). The trusted files are ccore.py,
certify.py and the verifier. An AST audit of these files finds (0, 0, 0): no float literals or
float/round/complex calls, no true-division operator, and no imports of floating-point libraries.
Powers xe with rational e are enclosed by directed integer roots (small denominators) or by directed
series for log (artanh with range reduction) and exp (halving, Taylor tail ≤ 2|u|J+1 /(J + 1)!), with
outward rounding. Binomial series (1 + t)e use the tail bound |C(e, J + 1)|y J+1 /(1 − r) with
r = max(1, (Ē + J + 1)/(J + 2)) y, y = |t|, Ē = |e|, and the code asserts y < 1 and r < 1. The
verifier checks the following. (i) Rational brackets for u0 (p), p ∈ { 56 , 54 , 32 , 2, 3, 5, 10}, by the signs
of φ. (ii) For the 14 points (p, c) with c > c∗ of Table 2, a rational witness (ρ, γ) with E(K) > 0 in
Lemma 5.1. This is an explicit infinite pair (λ, x) violating (1.1). We use an upper bound for K; E
decreases in M . (iii) For the 9 rational points of Table 3, the exact identities c = γ 1−p + (p − 1)γ
and B = 1/(1 − γ p−1 ), the inequality γ < u0 , and E(B(1 − 10−3 )) > 0 > E(B) at ρ = 1 + 10−6 .
So the family comes within 0.1% of B and, consistently with the theorem, stays below it. (iv)
For 14 parameter sets of Lemma 4.1, from both regimes: the hypotheses exactly, identity (4.1),
and g(i/64) > 0 for 1 ≤ i ≤ 63. (v) L ≤ M R exactly for 120 pseudo-random finite weight sequences, with Λn chosen as perfect powers so that all quantities are rational, for M = B(2, 25 ) = 2,
25
11
19
7
M = K(2, 11
5 ) = 9 = B(2, 5 ) and M = 10 > B(3, 2 ).
High-precision layer (cert/hp check.py, 50 digits, HP ALL PASS). It checks: the closed forms of
Corollary 1.2; formula (1.3) against the piecewise formula; G ≥ 0 on 617 points for 35 pairs (p, c);
failure of the Bellman inequality for M = B(1 − 10−4 ); Lemma 5.1 against direct summation; that
the family never exceeds B over a (ρ, γ) grid; Proposition 1.3; Gao’s c0 duality; random weights by
nonlinear power iteration; and the reversal identity of §7.
Test suite (pytest -W error, 64 tests). The suite covers the primitives against mpmath at 150
digits, including a regression test that the binomial tail rule is used with max(1, ·) when Ē < 1.
It also contains negative controls: no failure witness is accepted below c∗ , and tampered B, c,
γ or tolerance values are rejected. Finally it checks a finite exact rational counterexample at
16
(p, c) = (2, 25 ), with N = 2600 terms and L > 199
100 R > 9 R = KR.
Lean 4.36.0 layer (lean/, Init only, -DwarningAsError=true). The library proves the identity (4.1)
in Z[s, β, γ], the positivity g ′′ (0) > 0 after clearing denominators, and the cleared form of (3.1) for
p = 2. It also checks, by kernel evaluation of exact rational arithmetic, seven sign certificates for
y p−1 E(M ) in Lemma 5.1, with ρ a power of q = (m + 1)/m so that every power is rational. At
199
(2, 52 ) with m = 250, ρ = q 2 : 100
< L/R < 2 = B and L/R > 16
9 = K. At (3, 5)√with m = 1000:
999
4
4
27
9
39
·
<
L/R
<
=
B
and
L/R
>
=
K.
At
(2,
),
only
0.6%
above c∗ = 5, with γ = 64
,
1000 3
3
64
4
64
64
5
ρ = q , m = 10 : L/R > 25 = K, an exact counterexample to Copson’s inequality just past Gao’s
threshold. #print axioms reports at most propext and Quot.sound, with no Classical.choice,
sorryAx or ofReduceBool.


COPSON’S INEQUALITY BEYOND c = p

7

Table 2. Certified failures of (1.1) with K = (p/(c − 1))p : E(K) > 0 for the witness
(ρ, γ), ρ = 1 + 10−5 (exact verification). The columns c∗ , K and B are rounded.
c∗ (p)

p

c

2
2
2
2
2
3
3
3
3/2
3/2
5/4
6/5
5
10

9/4
23/10
5/2
3
4
33/10
7/2
4
7/4
2
3/2
7/5
27/5
21/2

K(p, c)

B(p, c)

γ

2.23607 2.56000 2.56155 76211/125000
2.23607 2.36686 2.39297
23283/40000
2.23607 1.77778 2.00000
3999/8000
2.23607 1.00000 1.61803
191/500
2.23607 0.444444 1.36603
1071/4000
3.26463 2.21912 2.22582 742133/1000000
3.26463 1.72800 1.88539 685417/1000000
3.26463 1.00000 1.55369
597/1000
1.69836 2.82843 2.85577
1689/4000
1.69836 1.83712 2.17009 290667/1000000
1.40590 3.14358 3.26135
289/1250
1.34224 3.73719 3.80546 217833/1000000
5.28337 1.89490 1.94164
20867/25000
10.2957 1.67018 1.77364
114/125

Table 3. Rational points where B(p, c) is rational (Corollary 1.2(iii)), certified
approached from below to within 0.1%.
p

γ(c)

c

B(p, c)

K(p, c) (rounded)

2
2
2
2
3
3
3
5
5

3/5
1/2
1/3
1/4
2/3
1/2
1/3
3/4
1/2

34/15
5/2
10/3
17/4
43/12
5
29/3
499/81
18

5/2
2
3/2
4/3
9/5
4/3
9/8
256/175
16/15

2.49307
1.77778
0.734694
0.378698
1.56611
0.421875
0.0414770
0.853874
0.00220093

9. Literature, scope and open questions
We searched arXiv and the web (2012–2026) for “Copson” together with “c > p”, “best possible”,
“sharp” and “counterexample”. We also checked the works citing [4, 5, 6] (Semantic Scholar,
OpenAlex) and the internal knowledge base of this project. We found no result showing that
Gao’s range is sharp and no determination of B(p, c) for c > p. Some citing items (time-scale
monographs, [8]) were accessible only through their abstracts, which do not address the question.
Bennett’s bound B ≤ (p/(p − 1))p [1] is consistent with Theorem 1.1. Gao’s original sufficient
condition [4, Lemma 2.1] becomes, in our language, Lemma 4.1 in the case β = γ.
Scope. Theorem 1.1 concerns the constant that is uniform over all weights. For a fixed weight,
such as λn ≡ 1, the best constant for c > p is a different, weight-dependent problem. Our results
give the upper bound B(p, c) and show that the failure threshold for λn ≡ 1 is at least c∗ . A
finite-section computation suggests that it is strictly larger. We do not pursue this here.
Open questions. (1) Is the supremum B(p, c) attained for c > c∗ ? Our extremal family attains it
only in the limit ρ → 1. (2) Give a closed form for the jump of ∂c2 B at c∗ . (3) P
Do similar
P Bellman
reductions decide the conjecture of Bennett and Grosse-Erdmann [2, p. 579] on λn ( k≥n Λαk xk )p
for 0 < α < 1? Our numerical probes with atom-plus-continuum weights found no violation.


8

LENOVO-YM WORKER #14 (ERIKSSON LAB)

References
[1] G. Bennett, Some elementary inequalities, Quart. J. Math. Oxford Ser. (2) 38 (1987), 401–425.
[2] G. Bennett and K.-G. Grosse-Erdmann, On series of positive terms, Houston J. Math. 31 (2005), 541–586.
[3] E. T. Copson, Note on series of positive terms, J. London Math. Soc. 3 (1928), 49–51.
[4] P. Gao, Extensions of Copson’s inequalities, J. Math. Anal. Appl. 401 (2013), 430–435; arXiv:1201.0893.
[5] P. Gao, On lp norms of factorable matrices, arXiv:1301.3262 (2013).
[6] P. Gao and H. Zhao, On Copson’s inequalities for 0 < p < 1, J. Inequal. Appl. (2020), doi:10.1186/s13660-02002339-3; arXiv:1806.07664.
[7] L. Leindler, Generalization of inequalities of Hardy and Littlewood, Acta Sci. Math. (Szeged) 31 (1970), 279–285.
[8] D.-C. Luor, Sharp norm estimates for a class of integral operators, Linear Multilinear Algebra (2018),
doi:10.1080/03081087.2018.1495689.
