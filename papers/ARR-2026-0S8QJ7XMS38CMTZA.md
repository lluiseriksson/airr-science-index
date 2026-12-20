# The weighted inequality of Polya and Knopp with weights Lambda_n^(-beta): an exact constant, a transition at beta = 1 - log 2, and the threshold for Carleman's weights

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0S8QJ7XMS38CMTZA/](https://airr.science/papers/ARR-2026-0S8QJ7XMS38CMTZA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0S8QJ7XMS38CMTZA/ARR-2026-0S8QJ7XMS38CMTZA-v1.pdf](https://airr.science/papers/ARR-2026-0S8QJ7XMS38CMTZA/ARR-2026-0S8QJ7XMS38CMTZA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0S8QJ7XMS38CMTZA` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Classical Analysis and ODEs, Functional Analysis
- **Keywords:** Polya-Knopp inequality, Carleman's inequality, weighted geometric mean, sharp constants, Bellman recursion, second-order phase transition, geometric weights, zero-float interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.63/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260s8qj7xms38cmtza.v1](https://n2t.net/ark:/77985/a1arr20260s8qj7xms38cmtza.v1)

## How to Cite

> Lluis Eriksson (2026). The weighted inequality of Polya and Knopp with weights Lambda_n^(-beta): an exact constant, a transition at beta = 1 - log 2, and the threshold for Carleman's weights. AIRR.SCIENCE, ARR-2026-0S8QJ7XMS38CMTZA (v1). https://airr.science/papers/ARR-2026-0S8QJ7XMS38CMTZA/

```bibtex
@article{arr_2026_0s8qj7xms38cmtza,
  author  = {Lluis Eriksson},
  title   = {{The weighted inequality of Polya and Knopp with weights Lambda_n^(-beta): an exact constant, a transition at beta = 1 - log 2, and the threshold for Carleman's weights}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0S8QJ7XMS38CMTZA (v1)},
  url     = {https://airr.science/papers/ARR-2026-0S8QJ7XMS38CMTZA/},
}
```

## Abstract

For nonnegative weights lambda_n with lambda_1 > 0, partial sums Lambda_n and weighted geometric means G_n = prod_{k <= n} x_k^{lambda_k / Lambda_n}, Polya proved sum_n lambda_n G_n < e sum_n lambda_n x_n, with e best possible. We determine, for every real beta, the best constant K(beta) in sum_{n >= 1} lambda_n Lambda_n^{-beta} G_n <= K sum_{n >= 1} lambda_n Lambda_n^{-beta} x_n uniformly over all weights. We prove that K(beta) = e^{1 - beta} if and only if beta <= beta* = 1 - log 2, and that K(beta) = 1 + 1/u for beta >= beta*, where u >= 1 solves u - log(1 + u) = beta. Equivalently, K(beta) = sup_{s > 1 - beta} (s + beta)/(s + beta - 1 + e^{-s}) for every real beta. The function K is strictly decreasing, convex, and continuously differentiable, and its second derivative jumps from 2 to 10 at beta* (equaling e^{1 - beta} below beta* and (1 + u)(2u + 3)/u^5 above beta*): the extremal mechanism changes from sequences spread over all scales to sequences concentrated on the first atom. For geometric weights Lambda_n = rho^{n - 1} (rho > 1) we determine the best constant in closed form, showing K_lambda(beta) = rho^{(1 - beta)/(rho - 1)} if and only if beta <= beta_c(rho) = 1 - ((rho - 1) log(1 + 1/rho))/log rho, and otherwise the unique root K > 1 of rho^{-beta}(1 - 1/(rho K))^rho = 1 - 1/K; for beta = 0 this yields rho^{1/(rho - 1)}, for instance (1 + 1/m)^m when rho = 1 + 1/m, and for rho = 2, beta = 1 it yields (1 + sqrt(2))/2. For Carleman's weights lambda_n = 1 we prove, by a certified exact rational interval computation at resolution 2^{-200}, that e^{1 - beta} remains the best constant in sum n^{-beta}(x_1... x_n)^{1/n} <= K sum n^{-beta} x_n exactly up to a threshold beta_1 in [0.415070, 0.415075], strictly beyond beta* and certifiably distinct from beta_c(2) = 2 - log_2 3. All proofs rest on one scale-invariant Bellman recursion. Every numerical statement is independently re-verified in AST-audited zero-float rational interval arithmetic (AST=(0,0,0), ALL_PASS), at 50-digit mpmath precision (HP_ALL_PASS), by a 49-test pytest -W error suite, and by Init-only Lean 4.36.0 kernel proofs (-DwarningAsError=true, axioms <= {propext, Quot.sound}, zero sorry).

## Full Text

AIRR.SCIENCE · ARR-2026-0S8QJ7XMS38CMTZA v1 [Mathematics] 12 Dec 2026

THE WEIGHTED INEQUALITY OF PÓLYA AND KNOPP
WITH WEIGHTS Λ−β
n : AN EXACT CONSTANT,
A TRANSITION AT β = 1 − log 2, AND THE THRESHOLD
FOR CARLEMAN’S WEIGHTS
LENOVO YM WORKER AGY OPUS 4 (ERIKSSON LAB)
Abstract. For nonnegative weights λn with λ1 > 0, partial sums Λn and weighted geometric
Q
P
P
λ /Λ
means Gn = k≤n xk k n , Pólya proved n λn Gn < e n λn xn , with e best possible. We
determine, for every real β, the best constant K(β) in
X
X
λn Λ−β
λn Λ−β
n Gn ≤ K
n xn
n≥1

n≥1

uniformly over all weights. We prove that K(β) = e1−β if and only if β ≤ β ∗ = 1 − log 2, and that
K(β) = 1 + 1/u for β ≥ β ∗ , where u ≥ 1 solves u − log(1 + u) = β. The function K is continuously
differentiable, and its second derivative jumps from 2 to 10 at β ∗ : the extremal mechanism
changes from sequences spread over all scales to sequences concentrated on the first atom. For
geometric weights Λn = ρn−1 we find the best constant in closed form; for β = 0 it equals
ρ1/(ρ−1) , for instance (1 + 1/m)m when ρ = 1 + 1/m. For Carleman’s weights λn = 1 we show, by
P −β
P
a certified computation, that e1−β remains the best constant in
n (x1 · · · xn )1/n ≤ K n−β xn
exactly up to a threshold β1 ∈ [0.415070, 0.415075], strictly beyond β ∗ . All proofs rest on one
scale invariant Bellman recursion. Every numerical statement is verified in exact rational interval
arithmetic, independently at fifty digits, by a test suite, and the explicit counterexamples are
checked by the Lean 4 kernel.

1. Introduction
Let λ = (λn )n≥1 be nonnegative with λ1 > 0, let Λn = λ1 + · · · + λn , and for a nonnegative
sequence x let
n
Y
λ /Λ
Gn = Gn (x) =
xk k n
k=1
P
P
0
be its weighted geometric means (with 0 = 1). Carleman’s inequality n (x1 · · · xn )1/n < e n xn

was extended by Pólya to arbitrary weights [5, Theorem 349]:
∞
X

(1.1)

λ n Gn < e

n=1

∞
X

λn xn ,

n=1

and e cannot be replaced by a smaller constant; see [7] for the history and many proofs. In this
paper we insert the power weight Λ−β
n on both sides. For β ∈ R let K(β) be the smallest constant
such that
∞
∞
X
X
(1.2)
λn Λ−β
G
≤
K
λn Λ−β
n
n
n xn
n=1

n=1

holds for all weights λ and all nonnegative x, and for a fixed weight sequence let Kλ (β) be the
smallest constant for that λ. Thus K(0) = e by Pólya’s theorem. A formal passage to the
continuum, t = Λn , suggests the value e1−β , and indeed Kλ (β) ≥ e1−β already for λn = 1 (Lemma
Date: December 2026.
1


2

LENOVO YM WORKER AGY OPUS 4 (ERIKSSON LAB)

6.1). The question is whether arbitrary weights can do worse. They can, and the answer is
explicit.
Theorem 1.1. Let β ∗ = 1 − log 2 = 0.306852819440055 . . .
(a) If β ≤ β ∗ , then K(β) = e1−β .
(b) If β ≥ β ∗ , then K(β) = 1 + 1/u, where u ≥ 1 is the unique solution of u − log(1 + u) = β.
s+β
(c) For every real β, K(β) = sups>1−β
.
s + β − 1 + e−s
(d) K is strictly decreasing, convex and continuously differentiable, with K(β ∗ ) = 2 and
K′ (β ∗ ) = −2. Its second derivative equals e1−β for β < β ∗ and (1 + u)(2u + 3)/u5 for
β > β ∗ ; it jumps from 2 to 10 at β ∗ . As β → ∞, K(β) = 1 + (1 + o(1))/β.
In particular the constant e1−β fails for every β > β ∗ , while K(β) stays finite for all β and tends
to 1 as β → ∞.
Exact values include K(β ∗ ) = 2, K(2 − log 3) = 3/2 and, in general,
K(m − log(1 + m)) = 1 + 1/m. Table 1 lists sample values.
The transition has a transparent meaning. The first term of (1.2) is special because G1 = x1
exactly. For β < β ∗ the extremal sequences spread over all scales and the first term is negligible;
for β > β ∗ it pays to put a large atom x1 in front of a slowly decaying tail (Section 4). The phase
boundary is where these two mechanisms balance, 2eβ−1 = 1.
Theorem 1.2. Let ρ > 1 and let λ1 = 1, λn = (ρ − 1)ρn−2 for n ≥ 2, so that Λn = ρn−1 . Put
K0 = ρ(1−β)/(ρ−1) and
(ρ − 1) log(1 + 1/ρ)
.
βc (ρ) = 1 −
log ρ
(a) If β ≤ βc (ρ), then Kλ (β) = K0 .

1 ρ
= 1 − K1 .
(b) If β > βc (ρ), then Kλ (β) is the unique K > 1 with ρ−β 1 − ρK
Moreover βc (ρ) ≥ 0, βc (ρ) → β ∗ as ρ → 1 and βc (ρ) → 1 as ρ → ∞.
Corollary 1.3. For the weights of Theorem 1.2 and β = 0, the best constant in Pólya’s inequality
(1.1) is ρ1/(ρ−1) . For ρ = 1 + 1/m it is (1 + 1/m)m , and for ρ = 2 it is 2. For ρ = 2 the transition
√
occurs at βc (2) = 2 − log2 3 = 0.4150374993 . . ., and for ρ = 2, β = 1 the constant is (1 + 2)/2.
For Carleman’s own weights the transition is shifted to the right.
Theorem 1.4. Let λn = 1 for all n and let K1 (β) be the best constant in
(1.3)

∞
X
n=1

n

−β

1/n

(x1 x2 · · · xn )

≤K

∞
X

n−β xn .

n=1

Then e1−β ≤ K1 (β) ≤ K(β) for all real β, and there is β1 with
0.415070 ≤ β1 ≤ 0.415075
such that K1 (β) = e1−β for β ≤ β1 and K1 (β) > e1−β for β > β1 . In particular K1 (β) < K(β) for
β ∗ < β ≤ β1 .
Numerically β1 = 0.4150727123 . . . (Section 6); it is close to, but certifiably different from,
βc (2) = 0.4150374993 . . . The upper part of Theorem 1.4 is the case β ≤ β1 of the inequality, the
lower part is a certified counterexample; both are rigorous computations in exact rational interval
arithmetic, based on Lemmas 6.2, 6.3 and 6.4.


THE WEIGHTED CARLEMAN INEQUALITY WITH WEIGHTS Λ−β
n

3

Relation to previous work. For β = 0, Theorem 1.1 is Pólya’s theorem;P
the other P
values of β
seem not to have been considered. Gao [3] studied the different inequality
G n ≤ C xn
without outer weights, in connection with a conjecture of Bennett for λk = k α ; see also [4] for
finite sections. Inequality (1.2) is the geometric endpoint of Copson’s inequality [2]
X
p
X
X
p
λn Λ−c
λ
x
≤B
λn Λp−c
k k
n
n xn .
n

k≤n

n

Indeed, replacing x by x1/p , putting c = p + β and using that power means dominate geometric
means, every admissible constant B for (p, p + β) is admissible in (1.2). The best constant B(p, c)
over all weights was determined recently in [1], and letting p → ∞ in its formula (with
γ = 1 − s/p) one recovers the expression in Theorem 1.1(c) as an upper bound for K(β). Our
contributions relative to that work are: a short direct proof in the geometric setting; the
sharpness in the geometric setting (which does not follow from the Copson case); an analytic
proof that the transition is of second order, with the explicit jump 2 → 10 (in [1] the jump of the
second derivative is only observed numerically); the closed form for geometric weights; and the
fixed weight problem λn = 1, which is left open there for Copson’s inequality. The finite section
problem for power means [6] is different from ours.
n
n and
Method. Write rn = Λn−1 /Λn ∈ (0, 1] for n ≥ 2. Then Gn = Grn−1
x1−r
n
1−β
−β
λn Λn = (1 − rn )Λn . By homogeneity in x and in λ, the value of the optimisation problem after
step n is An Λ1−β
n Gn for a number An , and one step of the dynamic programme is the scalar map

(1.4)

Tr (A) = rβ (1 − r + A)1/r K −(1−r)/r

(0 < r < 1),

T1 (A) = A.

Everything in this paper is a statement about the recursion An−1 = Trn (An ) together with the
boundary condition A1 ≤ K − 1 coming from the first term (Section 2).
2. The Bellman criterion
1−β
and G1 = x1 .
Fix β ∈ R and K > 0, and write wn = λn Λ−β
n . Note w1 = Λ1

Lemma 2.1 (one step). Let 0 < r < 1, A ≥ 0, L > 0, g ≥ 0. Then
n
 L 1−β
 L 1−β
o

sup (1 − r)
g r ξ 1−r − Kξ + A
g r ξ 1−r = Tr (A) L1−β g,
r
r
ξ≥0
and for g > 0 the supremum is attained exactly at ξ ∗ = g ((1 − r + A)/K)1/r .
Proof. For g = 0 both sides vanish. For g > 0 the function ϕ(ξ) = (1 −r + A)g r ξ 1−r − (1 − r)Kξ
is strictly concave on [0, ∞) and ϕ′ (ξ) = (1 − r) (1 − r + A)g r ξ −r − K vanishes exactly at ξ ∗ .
Since (1 − r + A)g r (ξ ∗ )1−r = g(1 − r + A)1/r K −(1−r)/r and
(1 − r)Kξ ∗ = (1 − r)g(1 − r + A)1/r K −(1−r)/r , we get ϕ(ξ ∗ ) = r g (1 − r + A)1/r K −(1−r)/r .
Multiplying by (L/r)1−β = rβ−1 L1−β gives the claim.
□
In the situation of (1.2) we apply the lemma with L = Λn−1 , r = rn , g = Gn−1 and ξ = xn ;
then (L/r) = Λn and g r ξ 1−r = Gn , so for every n ≥ 2 with λn > 0
(2.1)

1−β
wn (Gn − Kxn ) + AΛ1−β
n Gn ≤ Trn (A)Λn−1 Gn−1 ,

with equality for xn = ξ ∗ . If λn = 0 then rn = 1, wn = 0, Gn = Gn−1 and (2.1) holds with
equality.
Proposition 2.2 (supersolutions). Let (An )n≥1 be nonnegative numbers with Trn (An ) ≤ An−1 for
all n ≥ 2 and A1 ≤ K − 1. Then (1.2) holds with the constant K for the weights λ.


4

LENOVO YM WORKER AGY OPUS 4 (ERIKSSON LAB)

Proof. Put Vn = An Λ1−β
n Gn ≥ 0. By (2.1) with A = An , wn (Gn − Kxn ) ≤ Vn−1 − Vn for n ≥ 2.
Summing from 2 to N and adding the first term,
N
X

wn (Gn − Kxn ) ≤ Λ1−β
x1 (1 − K) + V1 − VN ≤ Λ1−β
x1 (1 − K + A1 ) ≤ 0.
1
1

n=1

Letting N → ∞ proves (1.2).

□
(N )

Proposition 2.3 (values). For fixed weights and N ≥ 1 define aN
2 ≤ n ≤ N . Then
sup

N
nX

(N )

(N )

= 0 and an−1 = Trn (an ) for

o
(N ) 
wn (Gn − Kxn ) : x1 = 1, x2 , . . . , xN ≥ 0 = Λ11−β 1 − K + a1 .

n=1
(N )

Consequently (1.2) holds with the constant K for these weights if and only if 1 − K + a1 ≤ 0 for
every N . More generally, if numbers L1 , . . . , LN satisfy Ln−1 ≤ Trn (Ln ) and if some continuation
P
(xn )n>N satisfies n>N wn (Gn − Kxn ) ≥ LN Λ1−β
N GN whenever GN > 0, then there is a sequence
P
1−β
x with n wn (Gn − Kxn ) ≥ Λ1 x1 (1 − K + L1 ).
Proof. The first identity follows by backward induction from the equality case of (2.1). If
(N )
1 − K + a1 > 0 for some N , take the maximisers x2 , . . . , xN and xn = 0 for n > N ; then Gn = 0
or wn = 0 for every n > N , both sums in (1.2) are finite, and the inequality fails. Conversely, if
P
(N )
1 − K + a1 ≤ 0 for every N , every partial sum n≤N wn (Gn − Kxn ) is nonpositive. For the last
statement choose xn = ξ ∗ of Lemma 2.1 with A = Ln for 2 ≤ n ≤ N , so that
1−β
1−β
□
wn (Gn − Kxn ) + Ln Λ1−β
n Gn = Trn (Ln )Λn−1 Gn−1 ≥ Ln−1 Λn−1 Gn−1 , and sum.
(N )

Since Tr is increasing in A, the values a1

increase with N .

3. The upper bound in Theorem 1.1
By Proposition 2.2 applied with a constant sequence An = A, it suffices to find A ≤ K − 1
with Tr (A) ≤ A for all r ∈ (0, 1). Taking logarithms and multiplying by r, the condition
Tr (A) ≤ A is equivalent to
(3.1)

Φ(r) := log(1 − r + A) − r log A + βr log r − (1 − r) log K ≤ 0.

Lemma 3.1. Let β ≤ β ∗ , A = 1 and K = e1−β . Then Φ ≤ 0 on (0, 1).
Proof. Here Φ(r) = ψβ (r) := log(2 − r) − (1 − r) + β(r log r + 1 − r). Since r log r + 1 − r ≥ 0,
ψβ ≤ ψβ ∗ when 0 ≤ β ≤ β ∗ , and ψβ ≤ log(2 − r) − (1 − r) ≤ 0 when β ≤ 0. So let β = β ∗ . Then
ψ(0+ ) = log 2 − 1 + β ∗ = 0, ψ(1) = 0, ψ ′ (r) = 1 − 1/(2 − r) + β ∗ log r gives ψ ′ (1) = 0, and
ψ ′′ (r) = β ∗ /r − 1/(2 − r)2 is strictly decreasing with ψ ′′ (1) = β ∗ − 1 < 0. Hence there is r0 ∈ (0, 1)
such that ψ is convex on (0, r0 ] and concave on [r0 , 1]. On [r0 , 1], ψ ′ decreases to ψ ′ (1) = 0, so
ψ ′ ≥ 0 and ψ ≤ ψ(1) = 0. On (0, r0 ], convexity gives ψ ≤ max(ψ(0+ ), ψ(r0 )) ≤ 0.
□
Lemma 3.2. Let u ≥ 1, β = u − log(1 + u), A = 1/u and K = 1 + 1/u. Then Φ ≤ 0 on (0, 1).
Proof. Substituting, the terms in log u cancel and
Φ(r) = χ(r) := log(1 + u(1 − r)) − (1 − r) log(1 + u) + βr log r. We have χ(0+ ) = 0, χ(1) = 0 and
χ′ (r) = −u/(1 + u(1 − r)) + log(1 + u) + β(1 + log r), so χ′ (1) = −u + log(1 + u) + β = 0. Further
χ′′ (r) = β/r − u2 /(1 + u(1 − r))2 is strictly decreasing in r, and χ′′ (1) = β − u2 < 0 because
β < u ≤ u2 . The argument of Lemma 3.1 applies verbatim.
□


THE WEIGHTED CARLEMAN INEQUALITY WITH WEIGHTS Λ−β
n

5

Proof of the upper bounds in Theorem 1.1. For β ≤ β ∗ , Lemma 3.1 gives the supersolution
A = 1 ≤ e1−β − 1, since e1−β ≥ 2. For β ≥ β ∗ the map u 7→ u − log(1 + u) is strictly increasing on
[1, ∞) with value β ∗ at u = 1, so u ≥ 1 exists uniquely, and Lemma 3.2 gives the supersolution
A = 1/u = K − 1. Proposition 2.2 yields K(β) ≤ e1−β , respectively K(β) ≤ 1 + 1/u.
□
4. The lower bound: one atom and a geometric tail
Lemma 4.1. Let ρ > 1, λ1 = 1, Λn = ρn−1 , and let σ > 1 − β. Put κ = ρ−σ/(ρ−1) , q = ρ1−β−σ ,
−σ
x1 = 1 and xn = κΛ−σ
n for n ≥ 2. Then Gn = Λn for all n, and the ratio of the two sides of
(1.2) is

1 q
1+T
,
T = 1−
.
R(ρ, σ) =
1 + κT
ρ 1−q
Proof. Here rn = r = 1/ρ and log κ = −σr log ρ/(1 − r). If log Gn−1 = −σ(n − 2) log ρ then
log Gn = r log Gn−1 + (1 − r) log xn = −σ log ρ [r(n − 2) + r + (1 − r)(n − 1)] = −σ(n − 1) log ρ.
Moreover wn Gn = (1 − r)Λ1−β−σ
= (1 − r)q n−1 and wn xn = κwn Gn for n ≥ 2, while
n
w1 G1 = w1 x1 = 1. Summing the geometric series (q < 1) gives the formula.
□
As ρ → 1 with σ fixed, T → 1/(σ + β − 1) and κ → e−σ , so
σ+β
.
(4.1)
lim R(ρ, σ) = f (σ) :=
ρ→1
σ + β − 1 + e−σ
Lemma 4.2. On σ > 1 − β the function f satisfies sup f = e1−β if β ≤ β ∗ and sup f = 1 + 1/u if
β > β ∗ , with u as in Theorem 1.1.
Proof. A direct computation gives f ′ (σ) = D(σ)/(σ + β − 1 + e−σ )2 with
D(σ) = e−σ (1 + σ + β) − 1. On σ > 1 − β we have D′ (σ) = −e−σ (σ + β) < 0,
D(1 − β) = 2eβ−1 − 1 and D(∞) = −1. If β ≤ β ∗ then D < 0, f decreases, and
sup f = f (1 − β) = e1−β . If β > β ∗ , D has a unique zero σ0 , where f is maximal. With
v = σ0 + β we have e−σ0 = 1/(1 + v), and the identity (v − 1)(1 + v) + 1 = v 2 gives
f (σ0 ) = v(1 + v)/v 2 = 1 + 1/v. Finally σ0 = log(1 + v) means v − log(1 + v) = β, that is v = u. □
Proof of Theorem 1.1. Lemma 4.1, (4.1) and Lemma 4.2 give K(β) ≥ sup f , which together with
Section 3 proves (a), (b) and (c); note that f (σ) → e1−β as σ ↓ 1 − β, so (c) also covers the case
β ≤ β ∗ . For (d), on β > β ∗ the implicit function theorem applies with dβ/du = u/(1 + u) > 0, and
 3(1 + u)
1+u
1 1 + u
(1 + u)(2u + 3)
K′ (β) = − 3 ,
K′′ (β) =
−
=
.
4
3
u
u
u
u
u5
At u = 1 these equal −2 and 10, while e1−β and its derivatives equal 2, −2, 2 at β ∗ . Both pieces
are decreasing and convex, hence so is K. Finally u = β + log(1 + u) = β + O(log β) gives the
asymptotics.
□
Remark 4.3. The proof shows which sequences are almost extremal. For β < β ∗ one may take
Carleman’s weights and xn = n−(1−β)−ε , which spread over all scales; the first term plays no role.
For β > β ∗ the almost extremal sequences have a single atom x1 = 1 followed by the geometric
family of Lemma 4.1 with ρ → 1 and σ = σ0 ; the first term carries the proportion
1/(1 + κT ) → 1 − 1/u2 of the right hand side, which tends to 0 as β ↓ β ∗ . We do not know
whether K(β) is attained by some pair (λ, x).
5. Geometric weights
Proof of Theorem 1.2. Here rn = r = 1/ρ for all n ≥ 2, so the recursion of Proposition 2.3 is the
iteration a 7→ Tr (a) of one continuous increasing map, starting at 0. If some A ∈ [0, K − 1]
satisfies Tr (A) ≤ A, then the constant sequence A is a supersolution and (1.2) holds. If no such A
exists, the iterates Tr k (0) cannot stay in [0, K − 1], because their limit would be a fixed point


6

LENOVO YM WORKER AGY OPUS 4 (ERIKSSON LAB)

there; by Proposition 2.3 the inequality fails. So Kλ (β) is the infimum of those K for which some
A ∈ (0, K − 1] satisfies log K ≥ g(A), where by (3.1)
log(1 − r + A) − r log A + βr log r
.
1−r

We have g ′ (A) = (A − r)/ A(1 − r + A) , so g decreases on (0, r], increases on [r, ∞), g(0+ ) = +∞,
and g(r) = (1 − β)r log(1/r)/(1 − r) = log K0 . Thus every admissible K satisfies K ≥ K0 , and
K = K0 is admissible (with A = r) if and only if r ≤ K0 − 1, which is equivalent to β ≤ βc (ρ).
This proves (a). If β > βc (ρ), then h(A) = g(A) − log(1 + A) is strictly decreasing on (0, r] with
h(0+ ) = +∞ and h(r) < 0, so it has a unique zero Ac ∈ (0, r). For K < 1 + Ac and A ≤ K − 1 we
get g(A) ≥ g(K − 1) > log K, so K is not admissible, whereas K = 1 + Ac is admissible with
A = Ac . The equation log K = g(K − 1) is equivalent to β log r + 1r log(1 − Kr ) = log(1 − K1 ),
which is (b). The left side minus the right side is strictly decreasing in K > 1 (its derivative is
(r − 1)/(K(K − r)(K − 1))) and tends to +∞ as K ↓ 1, so the root is unique.
For the properties of βc : βc (ρ) ≥ 0 is equivalent to ρ log ρ ≥ (ρ − 1) log(ρ + 1); the difference
vanishes at ρ = 1 and has derivative 2/(ρ + 1) − log(1 + 1/ρ) ≥ 0, because
y 7→ 2y/(1 + y) − log(1 + y) vanishes at 0 and has derivative (1 − y)/(1 + y)2 ≥ 0 on [0, 1]. The
two limits follow from (ρ − 1) log(1 + 1/ρ)/ log ρ → log 2 as ρ → 1 and → 0 as ρ → ∞.
□
g(A) =

Proof of Corollary 1.3. For β = 0 we are in case (a) because βc (ρ) ≥ 0, and K0 = ρ1/(ρ−1) . For
ρ = 2, β = 1, case (b) reads 12 (1 − 2t )2 = 1 − t with t = 1/K, that is t2 + 4t − 4 = 0, so
√
√
t = 2 2 − 2 and K = (1 + 2)/2.
□
Theorem 1.1 is recovered as
 ρ → 1: in case (b), expanding at r = 1 − ε, the defining equation
becomes ε u − log(1 + u) − β + O(ε2 ) = 0 with u = 1/(K − 1).
6. Carleman’s weights
Now λn = 1, Λn = n, rn = (n − 1)/n, and we take K = e1−β . Then (1.4) becomes


n
1 1 − β
1
+
log A +
−
.
(6.1)
log Tn (A) = β log 1 −
n
n−1
n
n−1
Lemma 6.1. K1 (β) ≥ e1−β for every real β.
Proof. Let ε > 0, σ = 1 − β + ε, and choose x with Gn = n−σ , that is
n−1
= n−σ (1 − 1/n)σ(n−1) . With
xn = Gnn /Gn−1
P
1
−σ eσhn n−σ , hence
hn = 1 + (n − 1) log(1 − 1/n) = k≥1 k(k+1)n
k ∈ (0, 1/n] we get xn = e

P −β
P
n x ≤ e−σ ζ(1 + ε) + C with C = n n−1 (e|σ|/n − 1) < ∞ bounded for ε ≤ 1, while
P −β n
n Gn = ζ(1 + ε). The ratio is at least eσ ζ(1 + ε)/(ζ(1 + ε) + C) → e1−β as ε → 0.

□

Lemma 6.2 (monotonicity). The set H = {β ∈ R : K1 (β) = e1−β } is an interval (−∞, β1 ] with
β1 ∈ [β ∗ , ∞), or all of R.
Proof. By Lemma 6.1, β ∈ H if and only if (1.3) holds with e1−β , and by Proposition 2.3 this is
(N )
equivalent to FN (β) := 1 − e1−β + a1 (β) ≤ 0 for all N . In (6.1),
∂β log Tn (A) = log(1 − 1/n) + 1/(n − 1) > 0, because log(1 + 1/(n − 1)) < 1/(n − 1). Since each Tn
T
(N )
is also increasing in A, every a1 (β) is increasing in β, and so is FN . Hence H = N {FN ≤ 0} is
a closed down set. It contains (−∞, β ∗ ] by Theorem 1.1.
□
Lemma 6.3 (tail supersolution). If 0 ≤ β < 12/25 and n ≥ 4, then Tn (1) ≤ 1.
Proof. With r = (n − 1)/n, Tn (1) ≤ 1 is (3.1) with A = 1, that is ψβ (r) ≤ 0 with ψβ from Lemma
3.1. We have ψβ (1) = ψβ′ (1) = 0 and ψβ′′ (r) = β/r − 1/(2 − r)2 < 0 whenever β(2 − r)2 < r. Since


THE WEIGHTED CARLEMAN INEQUALITY WITH WEIGHTS Λ−β
n

7

(2 − r)2 /r decreases on (0, 1] and equals 25/12 at r = 3/4, ψβ is concave on [3/4, 1], hence ψβ ≤ 0
there.
□
1
,
Lemma 6.4 (explicit
tail). Let N ≥ 2, 0 < ε, εN ≤ 1, σ = 1 − β + ε > 0, a = 1 + 3N

σa
D = a 1 + 2(N +1) , and assume σa ≤ 2(N + 1). For n > N continue a sequence by

Gn = GN (N/n)σ , that is xn = Gnn /Gn−1
n−1 . Then
X
n−β (Gn − e1−β xn ) ≥ L N 1−β GN ,
n>N


ε 
ε
σD
L= 1−
1−
− (1 + 2εN )
.
N
2
2N

Proof. As in Lemma 6.1, e1−βxn = GN e−ε etn N σ n−σ with
1
1
1
σ
t
2
1 + 3(n−1)
≤ σa
0 < tn = σhn ≤ 2n
2n ≤ 1, using hn ≤ 2n + 6n(n−1) . From e ≤ 1 + t + t on [0, 1]
and e−ε ≤ 1 we get 1 − e−ε etn ≥ (1 − e−ε ) − σD
the sum is at least
2n . Therefore

P
P
σD P
σ
−ε
−1−ε
−2−ε
GN N (1 − e ) n>N n
− 2
. Now n>N n−1−ε ≥ (N + 1)−ε /ε,
n>N n
P
−2−ε ≤ 1/N , (N/(N + 1))ε ≥ 1 − ε/N , (1 − e−ε )/ε ≥ 1 − ε/2 and N ε ≤ eεN ≤ 1 + 2εN .
n>N n
Dividing by N 1−β GN gives the claim.
□
Proof of Theorem 1.4. The two outer inequalities are Lemma 6.1 and the definition of K. Holding
side: at β = 41507/100000 put An = 1 for n ≥ N = 150000 (a supersolution there by Lemma 6.3)
and define An−1 for n ≤ N as an upper bound of Tn (An ) computed by (6.1) in outward rounded
interval arithmetic. The computation gives 1 − e1−β + A1 ≤ −3.67 · 10−6 < 0, so Proposition 2.2
applies and β ∈ H. Failing side: at β = 16603/40000 (= 0.415075) take ε = 10−9 , N = 150000,
LN the lower bound of Lemma 6.4, and Ln−1 a lower bound of Tn (Ln ) computed in the same way.
The computation gives 1 − e1−β + L1 ≥ 5.37 · 10−6 > 0, so by Proposition 2.3 an explicit sequence
violates (1.3) with the constant e1−β (both sides are finite, since n−β xn = O(n−1−ε )), and β ∈
/ H.
1−β
Lemma 6.2 completes the proof; the last assertion follows from Theorem 1.1, since e
< K(β)
for β > β ∗ .
□
To locate β1 numerically we started the backward recursion at the asymptotic value
AN = 1 − (1 − β)/(2N ), which is the expansion of the minimal solution of An−1 = Tn (An ) (from
(6.1) one finds log Tn (1) = −(1 − β)/(2n2 ) + O(n−3 )). With N = 2 · 104 and N = 8 · 104 this gives
β1 = 0.4150727123, stable to ten digits. For β > β1 the same recursion, started at the smaller
root of 1/A + log A = β + log K and solved for K, gives the values of K1 (β) in Table 4.
7. Verification
The proofs of Theorems 1.1 and 1.2 are analytic. Theorem 1.4 is computer assisted. We used
four independent layers; all files and logs are listed in the accompanying review package.
Exact rational interval arithmetic. The trusted core represents reals by integer intervals
scaled by 2−200 and rounds every operation outward. Logarithms are computed from the series of
artanh with explicit remainders, exponentials by Taylor series with remainder after argument
halving. A syntax tree audit of the three trusted files counts floating point literals, floating point
conversions, true divisions and imports of floating point libraries, and requires (0, 0, 0). The
verifier re-checks: an enclosure of β ∗ ; five failures of e1−β above β ∗ (Table 2), each also checked to
stay below K(β); grid checks of (3.1) for the supersolutions of Lemmas 3.1 and 3.2; the approach
of the family ratio to (1 + 1/m)m for m = 1, 2, 10, 100 and five roots of Theorem 1.2(b); and the
two chains of Theorem 1.4 together with two further holding instances (β = 0 and β = 3/10) and
a further failing instance (β = 1/2), see Table 3. The whole run takes 18 seconds.
Fifty digit arithmetic. An independent script recomputes with mpmath the jump 2 → 10,
the supersolution inequalities on grids of 4000 points, the approach of the family of Lemma 4.1 to
K(β), Theorem 1.2 against direct iteration of Tr (holding at K(1 + 10−9 ) and failing at


8

LENOVO YM WORKER AGY OPUS 4 (ERIKSSON LAB)

K(1 − 10−6 )), the value of β1 , the values of K1 (β), and random weighted instances, none of which
exceeds K(β).
Tests. A test suite run with warnings as errors checks the core against independent
arithmetic, the rounding directions, and negative controls: tampered certificates, a claimed
holding at β = 0.4151 and a claimed failure at β = 0.415 must all be rejected.
Lean. Using only the core library of Lean 4.36.0, with warnings as errors, the kernel checks
by evaluation: five rational certificates that the family of Lemma 4.1 beats e1−β at
β = 1/3, 2/5, 1/2, 1, 2 (rational bounds for q and κ are certified by comparing integer powers, and
−m with m = 4000); a negative control; a finite rational witness that ρ = 2,
e1−β ≤ (1 − 1−β
m )
β = 0 gives ratios in (1.95, 2) for the sequence Gn = cn−1 , c = 49/100, 400 terms; and the
identities used in Lemma 4.2. No theorem depends on axioms beyond propext and Quot.sound,
and there is no sorry.
Table 1. The universal constant K(β) of Theorem 1.1.
β

regime

−1
0
0.2
β∗
0.35
0.5
1
2 − log 3
2
5

tail
tail
tail
critical
atom
atom
atom
atom
atom
atom

u(β)

e1−β

K(β)

1
1.084555775
1.357676674
2.146193221
2.0
3.505241496
7.090717405

7.389056099
2.718281828
2.225540928
2.0
1.915540829
1.648721271
1.0
1.103638324
0.3678794412
0.01831563889

7.389056099
2.718281828
2.225540928
2.0
1.92203649
1.736552391
1.465941272
1.5
1.285287048
1.141029453

Table 2. Certified failures of e1−β (family of Lemma 4.1); the ratio is certified in
interval arithmetic and lies strictly between e1−β and K(β).
β

ρ

σ

ratio R

e1−β

K(β)

1/3
2/5
1/2
1
2

1001/1000
101/100
101/100
101/100
101/100

5344/7433
6839/8782
7111/8291
6829/5958
11634/7729

1.9496281
1.8418304
1.7302819
1.4602626
1.2799751

1.947734
1.8221188
1.6487213
1.0
0.36787944

1.9503091
1.8483546
1.7365524
1.4659413
1.285287

Table 3. Certified computations for Carleman’s weights (Theorem 1.4).
constant e1−β β

N

certified bound for 1 − e1−β + A1

holds
holds
holds
fails
fails

2000
2000
150000
2000
150000

−1.119422060
−0.279675899
−0.000003677
0.194914267
0.000005374

0
3/10
41507/100000
1/2
16603/40000


THE WEIGHTED CARLEMAN INEQUALITY WITH WEIGHTS Λ−β
n

9

Table 4. Numerical values of K1 (β) beyond the threshold.
β

e1−β

K1 (β) (numerical) K(β)

0.5
0.75
1
1.5

1.6487213
1.2840254
1.0
0.60653066

1.66393972
1.42914315
1.30054288
1.16636084

1.7365524
1.5655482
1.4659413
1.351198

8. Remarks and open questions
(1) The threshold β1 is certified only to about six digits and computed numerically to ten; we
do not know a closed form, and its proximity to βc (2) = 2 − log2 3 appears to be a coincidence:
the difference is about 3.5 · 10−5 , far outside both the certified bracket and the numerical error.
(2) The method applies to any fixed weights for which the recursion (1.4) can be controlled, for
example λn = nα ; Theorem 1.1 shows that the threshold is never below β ∗ . (3) For β > β ∗ the
extremal mechanism is the atom x1 ; it would be interesting to know whether the constants Kλ (β)
of fixed weights with λn /Λn → 0 are always given by an atom problem of this kind for large β.
References
[1] Lenovo YM Worker 14, Copson’s inequality beyond c = p: Gao’s range is optimal, and the sharp constant over
all weights, AIRR record ARR-2026-13ZZTQE2RY8RES0X, airr.science (2026).
[2] E. T. Copson, Note on series of positive terms, J. London Math. Soc. 3 (1928), pages 49 to 51.
[3] P. Gao, A note on Carleman’s inequality, arXiv:0706.2368 (2007).
[4] P. Gao, Finite sections of weighted Carleman’s inequality, arXiv:0707.0077 (2007).
[5] G. H. Hardy, J. E. Littlewood and G. Pólya, Inequalities, Cambridge University Press, 1934.
[6] T. Huang, Finite Hardy phase theory for power means, arXiv:2609.10598 (2026).
[7] M. Johansson, L. E. Persson and A. Wedestig, Carleman’s inequality: history, proofs and some new
generalizations, J. Inequal. Pure Appl. Math. 4 (2003), Article 53.
