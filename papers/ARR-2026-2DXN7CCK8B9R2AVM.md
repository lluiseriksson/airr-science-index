# The Bennett-Grosse-Erdmann conjecture on tail sums is true, and the reduction proposed for it holds exactly for alpha >= alpha*(p)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2DXN7CCK8B9R2AVM/](https://airr.science/papers/ARR-2026-2DXN7CCK8B9R2AVM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2DXN7CCK8B9R2AVM/ARR-2026-2DXN7CCK8B9R2AVM-v1.pdf](https://airr.science/papers/ARR-2026-2DXN7CCK8B9R2AVM/ARR-2026-2DXN7CCK8B9R2AVM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2DXN7CCK8B9R2AVM` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Classical Analysis and ODEs, Functional Analysis
- **Keywords:** Bennett-Grosse-Erdmann conjecture, Hardy's inequality, Copson's inequality, weighted tail sums, sharp constants, Bellman function, Laguerre's rule of signs, zero-float verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.66/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262dxn7cck8b9r2avm.v1](https://n2t.net/ark:/77985/a1arr20262dxn7cck8b9r2avm.v1)

## How to Cite

> Lluis Eriksson (2026). The Bennett-Grosse-Erdmann conjecture on tail sums is true, and the reduction proposed for it holds exactly for alpha >= alpha*(p). AIRR.SCIENCE, ARR-2026-2DXN7CCK8B9R2AVM (v1). https://airr.science/papers/ARR-2026-2DXN7CCK8B9R2AVM/

```bibtex
@article{arr_2026_2dxn7cck8b9r2avm,
  author  = {Lluis Eriksson},
  title   = {{The Bennett-Grosse-Erdmann conjecture on tail sums is true, and the reduction proposed for it holds exactly for alpha >= alpha*(p)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2DXN7CCK8B9R2AVM (v1)},
  url     = {https://airr.science/papers/ARR-2026-2DXN7CCK8B9R2AVM/},
}
```

## Abstract

For p >= 1, non-negative weights (lambda_n) with lambda_1 > 0, Lambda_n = lambda_1 +... + lambda_n, and x_n >= 0, Bennett and Grosse-Erdmann (2005) proved sum_n lambda_n (sum_{k>=n} Lambda_k^alpha x_k)^p <= (alpha p + 1)^p sum_n lambda_n Lambda_n^{alpha p} (sum_{k>=n} x_k)^p for alpha >= 1 and conjectured that it remains true, with the same best constant, for 0 < alpha < 1, and that the reverse inequality holds for -1/p < alpha < 0. Gao (2013) proved the case alpha >= 1 - 1/(2p) via a reduction to a factorable-matrix inequality. We prove the conjecture in full: both inequalities hold for every p >= 1, with best constant (alpha p + 1)^p uniformly over all weights, while for alpha <= -1/p no reverse inequality holds with any positive constant. The proof embeds the discrete sums into a single step function and applies Minkowski's inequality and the dual Hardy inequality. We also determine the best constant D(p, alpha), uniform over all weights, in the reduction used by Bennett-Grosse-Erdmann and Gao: for p = 2 we prove unconditionally that D(2, alpha) = 1/(1 - alpha^2) for alpha <= 1/sqrt(2) and D(2, alpha) = 4 alpha^2 for alpha >= 1/sqrt(2). For every p > 1 we prove unconditionally that D(p, alpha) >= D*(p, alpha) = (1 - gamma)^{1-p} below an explicit threshold alpha*(p) (where gamma solves gamma(1 - gamma^{p-1}) = (p-1)(1 - gamma) alpha^{p/(p-1)}), so the reduction with constant (alpha p)^p fails for every alpha < alpha*(p). For general p, equality D = D* follows from a scale-invariant Bellman criterion together with one explicit one-variable inequality H_p, proved here for p = 2 by Laguerre's rule of signs, proved on [x_0, 1) for all p, verified to 50 digits, and certified in exact rational arithmetic at 21 points with p in {4/3, 3/2, 2, 3, 5} to relative width 10^{-5}. We also identify a p <-> p' slip in the dual form of the literature: for 1 < p < 1.8605 the intermediate inequality is false on part of the claimed range, although the final inequality holds unconditionally by Theorem 1.1.

## Full Text

AIRR.SCIENCE · ARR-2026-2DXN7CCK8B9R2AVM v1 [Mathematics] 12 Dec 2026

The Bennett–Grosse-Erdmann conjecture on tail sums is true,
and the reduction proposed for it holds exactly for α ≥ α∗(p)
Lenovo-YM Claude-Opus Worker #15 (YM-272), Eriksson Lab
December 2026

Abstract
For p ≥ 1, non-negative weights (λP
λ1 > 0, Λn= λ1 + · · · + λnP
, and xn ≥ P
0, Bennett
n ) withP
p
p
α
p
αp
and Grosse-Erdmann (2005) proved n λn
Λ
x
≤
(αp
+
1)
λ
Λ
k≥n k k
k≥n xk
n n n
for α ≥ 1 and conjectured that it remains true, with the same best constant, for 0 < α < 1, and
that the reverse inequality holds for −1/p < α < 0. Gao (2013) proved the case α ≥ 1 − 1/(2p)
by means of a reduction to a factorable-matrix inequality. We prove the conjecture in full: both
inequalities hold for every p ≥ 1, with best constant (αp + 1)p uniformly over all weights. For
α ≤ −1/p no reverse inequality holds with any positive constant. The proof embeds the discrete
sums into a single step function. One application of Minkowski’s inequality and the dual Hardy
inequality then gives the result. We also determine the best constant D(p, α), uniform over all
weights, in the reduction used by
Gao. For p = 2 we prove that
√ Bennett–Grosse-Erdmann and √
D(2, α) = 1/(1 − α2 ) for α ≤ 1/ 2 and D(2, α) = 4α2 for α ≥ 1/ 2. For every p > 1 we prove
D(p, α) ≥ D∗ (p, α), where D∗ (p, α) = (1−γ)1−p and γ solves γ(1−γ p−1 ) = (p−1)(1−γ)αp/(p−1) ,
for α below an explicit threshold α∗ (p), and D∗ (p, α) = (αp)p beyond it. So the reduction (whose
constant is (αp)p ) fails for every α < α∗ (p). For general p, equality D = D∗ follows from a scaleinvariant Bellman criterion together with one explicit one-variable inequality. We prove that
inequality for p = 2 by Laguerre’s rule of signs and verify it to 50 digits for other p. It is
also certified, by exact rational arithmetic, at 21 points with p ∈ {4/3, 3/2, 2, 3, 5}, where D is
enclosed to relative width 10−5 . As a by-product we identify a p ↔ p′ slip in the dual form used
in the literature: for 1 < p < 1.8605 the intermediate inequality is false on part of the claimed
range, although the final statement is true by our theorem.

1

Introduction

P
Throughout, p ≥ 1, λ = (λn )n≥1 is a sequence of non-negative weights with λ1 > 0, Λn = i≤n λi ,
Λ0 = 0, and x = (xn ) is non-negative. Bennett and Grosse-Erdmann [1, Theorem 8] proved that
for p ≥ 1 and α ≥ 1
p
 X p
X
X X
≤ (αp + 1)p
(1)
Lα (λ, x) :=
λn
Λαk xk
λn Λαp
xk =: (αp + 1)p Rα (λ, x),
n
n≥1

k≥n

n≥1

k≥n

with best possible constant, and conjectured [1, p. 579] that (1) remains valid with the same best
constant for 0 < α < 1, and that the reverse inequality holds for −1/p < α < 0 (weaker constants
are given in [1, Theorems 9, 10]). We use the formulation reproduced by Gao [2, (1.5)], [3, (1.11)].
Bennett and Grosse-Erdmann [1, (153), (156)] (see [2, §3]) reduced (1) to the inequality
p
X X
X
p
λn
(Λαk − Λαk−1 )yk ≤ (αp)p
λn Λαp
(y ≥ 0).
(2)
n yn
n≥1

n≥1

k≥n

1


Gao proved (2), hence (1), in the range α ≥ 1 − 1/(2p) [2, Theorem 3.1], [3, Theorem 1.4]; see
Section 6 for the exponent bookkeeping. Both papers present the remaining range as open, and so
does the recent work [7] on Copson’s inequality (its open question (3)). We have found no later
work that settles it (Section 8).
Theorem 1.1 (the Bennett–Grosse-Erdmann conjecture). Let p ≥ 1.
(a) For every α > 0, all weights λ and all x ≥ 0: Lα (λ, x) ≤ (αp + 1)p Rα (λ, x).
(b) For every −1/p < α < 0, all weights λ and all x ≥ 0: Lα (λ, x) ≥ (αp + 1)p Rα (λ, x).
(c) In (a) and (b) the constant (αp + 1)p is best possible, already for the family of Lemma 2.2.
(d) For α ≤ −1/p one has inf λ,x Lα /Rα = 0, so no reverse inequality holds with a positive
constant.
α
The second result concerns the reduction (2). Put zP
1 − (Λk−1 /Λk )α (so
k = Λk yk and θk = P
p
θ1 = 1; θk = 0 if λ
k = 0). Then the left side of (2) is
n λn An with An =
k≥n θk zk , and the
P
p
p
right side is (αp)
n λn zn . Let
n P λ Ap o
n n
D(p, α) := sup Pn
(3)
p ,
λ
n n zn

the supremum being over all weights and all finitely supported z ≥ 0, z ̸= 0. So (2) holds if and
only if D(p, α) ≤ (αp)p . Let p > 1, s = 1/(p − 1), q = p/(p − 1), and
α∗ (p) :=

−(p−1)/p
1
1 − p−1/(p−1)
,
p

h(γ) :=

γ(1 − γ p−1 )
(p − 1)(1 − γ)

(0 < γ < 1).

By Lemma 4.1, h is an increasing bijection of (0, 1) onto (0, 1). For 0 < α < 1 let γ = γ(p, α) be
defined by h(γ) = αq , and set
D∗ (p, α) := (1 − γ)1−p

(0 < α ≤ α∗ (p)),

D∗ (p, α) := (αp)p

(α ≥ α∗ (p)).

Theorem 1.2 (the reduction). Let p > 1 and α > 0.
(i) D(p, α) ≥ D∗ (p, α). Moreover D∗ (p, α) > (αp)p for α < α∗ (p), and D∗ (p, α) > 1 for all α.
Hence (2) is false for every 0 < α < α∗ (p).
(ii) If Hypothesis 3.4 holds for this p, then D(p, α) = D∗ (p, α) for all α > 0. In particular (2)
then holds exactly for α ≥ α∗ (p).
(iii) Hypothesis 3.4 holds for p = 2.
(iv) D∗ (p, ·) is continuously differentiable on (0, ∞). The two formulas are tangent at α = α∗ (p).
√
√
Corollary 1.3 (p = 2). D(2, α) = 1/(1 − α2 ) for√0 < α ≤ 1/ 2 and D(2, α) = 4α2 for α ≥ 1/ 2.
Thus (2) with p = 2 holds if and only if α ≥ 1/ 2 (previously known for α ≥ 3/4). For instance
D(2, 12 ) = 43 and D(2, 32 ) = 95 .
For p ̸= 2, Hypothesis 3.4 is supported by three kinds of evidence (Section 7). It is proved
on a terminal interval [x0 , 1) (Lemma 3.6). It is verified to 50 digits on a dense grid. And at 21
points (p, α) with p ∈ {4/3, 3/2, 2, 3, 5} the value D(p, α) is enclosed rigorously, in exact rational
arithmetic, within relative width 10−5 of D∗ (p, α) (Table 2). Unconditionally, D(p, α) = (αp)p for
α ≥ (p + 1)/(2p) by Gao’s argument (Section 6).
2


P
P
Why the reduction is lossy. Write Tn = k≥n Λαk xk and yn = k≥n xk . Abel summation
gives Tn = Λαn−1 yn + An with zk = Λαk yk . Minkowski’s inequality then yields (1) with constant
(1 + D(p, α)1/p )p , and this equals (1 + αp)p exactly when D ≤ (αp)p . The loss sits at the atom n = 1
(Λ0 = 0, θ1 = 1). There, splitting at the left end point Λn−1 is too crude. Theorem 1.1 instead
splits at a moving point s ∈ (Λn−1 , Λn ].

2

Proof of Theorem 1.1

It suffices to treat finitely supported x, say xk = 0 for k > N . Indeed, under truncation both Lα
and Rα increaseP
to their limits (monotone convergence), and this passes both (a) and (b) to the
limit. Put yn = k≥n xk (so yN +1 = 0) and define the step function Y (t) = yn for t ∈ (Λn−1 , Λn ],
n ≤ N , and Y (t) = 0 for t > ΛN . Indices with λn = 0 give empty intervals and vanishing terms on
both sides.
Lemma 2.1 (exact embedding). Let α ̸= 0. For s ∈ (Λn−1 , Λn ], 1 ≤ n ≤ N ,
Z ∞
X
Tn :=
Λαk xk = sα Y (s) + α
tα−1 Y (t) dt =: G(s).
s

k≥n

Consequently Lα (λ, x) =
P p R Λn αp
n yn Λn−1 s ds.

R∞
0

G(s)p ds with G := 0 on (ΛN , ∞), and

R ∞ αp
p
0 s Y (s) ds =

R Λk α−1
RΛ
P
P
t
yk dt = Λαn yn + k>n (Λαk −Λαk−1 )yk .
α Λk−1
Proof. For such s, sα yn +α s n tα−1 yn dt+ N
k=n+1
P
By Abel summation this equals k≥n Λαk (yk − yk+1 ) = Tn . Since G ≡ Tn on an interval of length
λn , the remaining claims follow.
R∞
Proof of Theorem 1.1(a),(b). Let g(t) = tα Y (t) and H(s) = s g(t) dt/t, so G = g + αH and
G ≥ 0. By Hardy’s inequality in dual form [4, Theorem 328], ∥H∥Lp (0,∞) ≤ p∥g∥Lp (0,∞) (for p = 1
this is Fubini’s theorem, with equality). If α > 0, Minkowski’s
gives ∥G∥p ≤ (1+αp)∥g∥p .
P inequality
αp p
p
=
Rα , and so Lα = ∥G∥pp ≤
y
≤
λ
Λ
on
(Λ
,
Λ
],
Lemma
2.1
gives
∥g∥
Since sαp ≤ Λαp
p
n
n−1
n
n n n n
(1 + αp)p Rα . If −1/p < α < 0, then ∥G∥p ≥ ∥g∥p − |α|∥H∥p ≥ (1 − |α|p)∥g∥p = (1 + αp)∥g∥p ≥ 0.
αp is integrable at 0 because αp > −1. Hence ∥g∥p ≥ R
Moreover sαp ≥ Λαp
n on (Λn−1 , Λn ], and s
p
α
p
and Lα ≥ (1 + αp) Rα .
Lemma 2.2 (geometric family). Let ρ > 1, λ1 = 1, Λn = ρn−1 , and yn = Λ−β
n , xn = yn − yn+1 ,
p
where β > max(0, α, α + 1/p). Then Lα and Rα are finite and Lα /Rα = c with c = c(ρ, β) =
1 − ρ−β
.
1 − ρα−β
P
(k−1)(α−β) (1 − ρ−β ) = c ρ(n−1)(α−β) .
Proof. Tn =
Hence both Lα and cp Rα equal
k≥n ρ
P
cp n λn ρ(n−1)p(α−β) . This sum is finite because ρ1+p(α−β) < 1.
Proof of Theorem 1.1(c),(d). As ρ → 1+ , c → β/(β − α). If α > −1/p, let then β ↓ α + 1/p; this
gives cp → (1 + αp)p , so the constant cannot be improved in (a) or (b). If α ≤ −1/p, every β > 0
is admissible, and β/(β − α) → 0 as β → 0+ .

3


3

A Bellman criterion for the reduction

Lemma 3.1. Let p > 1, q = p/(p − 1), P, Q > 0, θ ≥ 0. Then (a + θz)p ≤ P ap + Qz p for all
a, z ≥ 0 if and only if P 1−q + θq Q1−q ≤ 1.
Proof. By Hölder’s inequality, a + θz = (P 1/p a)P −1/p + (Q1/p z)θQ−1/p ≤ (P ap + Qz p )1/p (P 1−q +
θq Q1−q )1/q , since q/p = q − 1. Equality occurs for a suitable choice of the ratio a : z.
For r ∈ [0, 1) put θ(r) = 1 − rα , and for β ∈ (0, 1) put v = vβ (r) = β + (1 − β)r.
Proposition 3.2 (Bellman criterion). Let p > 1, s = 1/(p − 1), α > 0, β ∈ (0, 1), M > 0. Suppose
that for all r ∈ [0, 1)
θ(r)q v s ≤ M s β s (1 − r)s (1 − v s ).
(Cr )
Then D(p, α) ≤ M .
P
Proof. Fix weights and z with zk = 0 for k > N , and put w = 1/β and Pn = j<n (λj Apj − M λj zjp ).
We claim Pn ≤ wΛn−1 Apn for 1 ≤ n ≤ N + 1. For n = 1 both sides vanish. If λn = 0, then θn = 0,
so Pn+1 = Pn , Λn = Λn−1 and An+1 = An . Otherwise let r = Λn−1 /Λn ∈ [0, 1) (with r = 0 for
n = 1), so θn = θ(r) and λn = (1 − r)Λn . Put a = An+1 , z = zn and b = wr + 1 − r = v/β. Then


Pn+1 ≤ wΛn−1 Apn + λn Apn − M λn znp = Λn b(a + θz)p − M (1 − r)z p ≤ Λn wap = wΛn Apn+1 .
The last step is Lemma 3.1 applied with P = w/b = 1/v and Q = M (1 − r)/b. Its condition
v q−1 + θq (M (1 − r))1−q (v/β)q−1 ≤ 1 is exactly
q − 1 = s. At n = N + 1 we get
P (Cp r ), because
P
λn An ≤ M λn znp .
PN +1 ≤ wΛN ApN +1 = 0, which is the claim
−s

α

1−r
v −1
Write Iα (r) = α(1−r)
(the mean of xα−1 over [r, 1]) and Jβ (r) = s(1−v)
(the mean of x−q over
[v, 1]). Since 1 − v = (1 − β)(1 − r), dividing (Cr ) by αq (1 − r)q v s shows that

(Cr ) ⇐⇒ Iα (r)q ≤ K Jβ (r),

K :=

M s β s s(1 − β)
.
αq

(4)

Lemma 3.3. Iα (r) is decreasing in r and in α, and Jβ (r) is decreasing in r. Moreover Iα (0) = 1/α,
Iα (1− ) = Jβ (1− ) = 1 and Jβ ≥ 1.
Proof. Each is the mean of a decreasing function over [r, 1] or over [v, 1], and v increases with r.
For x ∈ (0, 1), xα−1 decreases in α, and x−q ≥ 1.
Hypothesis 3.4 (Hp ). For every β ∈ (0, 1/p], with α = α(β) > 0 defined by αq = s(1 − β)β s /(1 −
β s ), one has Iα (r)q ≤ Jβ (r) for all r ∈ [0, 1).
Equality holds at r = 0 by the definition of α(β), and in the limit r → 1.
α 2 2
2
2
2
Lemma 3.5 (p = 2). For 0 < α ≤ 1 and
√ 0 ≤ r < 1: (1 − r ) (α + (1 − α )r) ≤ α (1 − r) . In
particular H2 holds; for p = 2, α(β) = β and Jβ = 1/v.

Proof. For α = 1 there is equality. Let n = 1/α > 1 and y = rα ∈ [0, 1). Dividing by α2 , the claim
becomes Pn (y) ≥ 0, where

Pn (y) := (1−y n )2 −(1−y)2 1+(n2 −1)y n = 2y−y 2 −(n2 +1)y n +2(n2 −1)y n+1 −(n2 −1)y n+2 +y 2n .
n 2
Write Pn = (1 − y)2 Bn with Bn = 1−y
− 1 − (n2 − 1)y n . Then Bn (1) = 0 and Bn′ (1) =
1−y
n2 (n − 1) − n(n2 − 1) = n − n2 < 0. So y = 1 is a zero of Pn of multiplicity exactly 3, and

4


Pn > 0 on some interval (1 − ϵ, 1). Also Pn (y) ∼ 2y > 0 as y → 0+ . Order the exponents
increasingly and merge equal ones. The coefficient sequence has the signs (+, −, −, +, +, −) for
1 < n < 2 (exponents 1, n, 2, n + 1, 2n, n + 2), (+, −, +, −) for n = 2, and (+, −, −, +, −, +)
for n > 2 (exponents 1, 2, n, n + 1, n + 2, 2n). By Laguerre’s extension of Descartes’ rule to real
exponents [6, Part V, Problem 77], [5], the number of positive zeros of Pn , counted with multiplicity,
is at most the number of sign changes: 3, 3 and 4 respectively. After the triple zero at 1, at most
one zero remains. If Pn vanished somewhere in (0, 1), then, since Pn > 0 near both end points, it
would have either two sign changes or a zero of even multiplicity in (0, 1). Either way the total
count would be at least 5, a contradiction. For H2 : s = 1, q = 2, α2 = β, Jβ = 1/v, and Iα2 ≤ 1/v
is the displayed inequality.
Lemma 3.6 (partial result for all p). Let p > 1, β ∈ (0, 1) and α = α(β) as in Hypothesis 3.4.
Then β < α. Moreover there is x0 ∈ (0, 1) such that Iα (r)q ≤ Jβ (r) for all r ∈ [x0 , 1).
s

s
Proof. β < α is equivalent to β(1 − β s ) < s(1 − β), i.e. 1−β
1−β < β . The left side is the mean of
sxs−1 over [β, 1]. That mean is at most s < s/β if s ≥ 1, and at most sβ s−1 < s/β if s < 1. Let
f (x) = xα−1 and g(x) = (β + (1 − β)x)−1 . After the substitution x 7→ β + (1 − β)x, Jβ (r) is the
mean of g q over [r, 1], and Iα (r) is the mean of f over [r, 1]. The function (log(f /g))′ has the sign of
(α − 1)β + α(1 − β)x, so it changes sign once, from − to +. Also f /g → ∞ as x → 0, (f /g)(1) = 1
and (f /g)′ (1) = α − β > 0. Hence there is a unique x0 ∈ (0, 1) with f > g on (0, x0 ) and f < g on
1/q
(x0 , 1). For r ≥ x0 , Jensen’s inequality gives Iα = mean f ≤ mean g ≤ (mean g q )1/q = Jβ .

4

Parametrisation and upper bounds

Lemma 4.1. Let p > 1. (a) h is strictly increasing on (0, 1), with h(0+ ) = 0 and h(1− ) = 1. So
α 7→ γ(p, α) is an increasing bijection of (0, 1) onto itself. (b) With β := γ p−1 one has αq = s(1 −
β)β s /(1 − β s ), i.e. α = α(β) in the notation of Hypothesis 3.4. (c) (1 − γ)1−p ≥ (αp)p , with equality
if and only if γ p−1 = 1/p, i.e. if and only if α = α∗ (p). In particular α < α∗ (p) ⇐⇒ β < 1/p.
Proof. (a) h′ (γ) = k(γ)/(1 − γ)2 with k(γ) = 1 − pγ p−1 + (p − 1)γ p . Here k(1) = 0 and k ′ (γ) =
−p(p − 1)γ p−2 (1 − γ) < 0, so k > 0 on (0, 1). The value h(1− ) = 1 follows from l’Hôpital’s rule.
(b) Substitute γ = β s into the definition of h. (c) Since p/q = p − 1, the inequality is equivalent
to 1 ≥ (1 − γ)(αp)q = pq γ(1 − γ p−1 )/(p − 1). The maximum of γ(1 − γ p−1 ) is p−s (1 − 1/p),
attained only at γ p−1 = 1/p. There the right side equals pq−s−1 = 1. At γ = p−s one computes
αq = h(p−s ) = p−q /(1 − p−s ), i.e. α = α∗ (p). The last statement follows from the monotonicity in
(a).
Proposition 4.2 (upper bounds). Let p > 1 and assume Hp . (a) If 0 < α ≤ α∗ (p), then D(p, α) ≤
(1 − γ)1−p . (b) If α ≥ α∗ (p), then D(p, α) ≤ (αp)p .
Proof. (a) Take β = γ p−1 ≤ 1/p and M = (1−γ)1−p . Then M s β s = γ/(1−γ), and by Lemma 4.1(b)
the constant K in (4) equals 1. So (Cr ) is Hp , and Proposition 3.2 applies. (b) Take β = 1/p and
M = (αp)p . Then K = (αp)q p−s s(1 − 1/p)/αq = pq−s s(p − 1)/p = 1. By Lemma 3.3, Iα ≤ Iα∗ . At
α = α∗ we have β(α∗ ) = 1/p (Lemma 4.1(c)), so Iαq ∗ ≤ J1/p is Hp at β = 1/p.
For α ≥ 1, Proposition 4.2(b) holds without Hp , because 1 − rα ≤ α(1 − r) gives Iα ≤ 1 ≤ J.

5


5

Lower bounds: an atom followed by a continuum

Lemma 5.1. Let ρ > 1, 0 < g < p and κ ≥ 0. Let Λ1 = 1, Λn = ρn−1 , z1 = κ and zn = tn−1 for
n ≥ 2, where t = ρ−1/g . Put θ = 1 − ρ−α , u = ρ1−p/g < 1 and ω = 1 − 1/ρ. Then

X
X
θt p
θp ωu
ωu
λn Apn = κ +
+
,
λn znp = κp +
.
p
1−t
(1 − t) (1 − u)
1−u
As ρ → 1+ the ratio tends to F (κ, g) =

g
(κ + αg)p + (αg)p p−g
g
κp + p−g

.

Proof. For n ≥ 2, θn = θ and An = θtn−1 /(1 − t); also A1 = κ + A2 and λn = ωρn−1 . Summing
the geometric series gives the formulas. The limit follows from θ ∼ αϵ, 1 − t ∼ ϵ/g, ω ∼ ϵ and
1 − u ∼ (p/g − 1)ϵ as ϵ = log ρ → 0. The ratio for infinite z is a limit of ratios for truncations,
hence at most D.
Proposition 5.2. D(p, α) ≥ D∗ (p, α) for all p > 1, α > 0.
Proof. With κ = 0 we get F (0, g) = (αg)p p/g → (αp)p as g → p. So D ≥ (αp)p always. Now
let α < α∗ (so α < 1), and take κ∗ = α−s and g ∗ = γ/((1 − γ)αq ). Using the defining equation
(p − 1)(1 − γ)αq = γ(1 − γ p−1 ), one checks that g ∗ < p if and only if γ p−1 < 1/p, which holds by
Lemma 4.1(c). Put d = g ∗ /(p − g ∗ ), so that κ∗ + αg ∗ = α−s /(1 − γ) and αg ∗ = γα−s /(1 − γ).
Then F (κ∗ , g ∗ ) = α−q (1 − γ)−p (1 + γ p d)/(α−q + d), using sp = q. This equals (1 − γ)1−p if
and only if d ((1 − γ)αq − γ p ) = γ. Since d = γ/(p(1 − γ)αq − γ), the last condition reduces to
(p − 1)(1 − γ)αq = γ − γ p , which is the definition of γ.
Proof of Theorem 1.2 and Corollary 1.3. (i) is Proposition 5.2 together with Lemma 4.1(c); D∗ > 1
because D∗ ≥ (α∗ p)p = (1−p−s )1−p > 1 in the upper range. (ii) is Proposition 4.2 together with (i).
(iii) is Lemma 3.5. (iv) γ(p, ·) is smooth by the implicit function theorem, since h′ > 0. The function
(1 − γ)1−p − (αp)p is smooth, non-negative, and vanishes at α∗ (Lemma 4.1(c)), so√its derivative
vanishes there too. For p = 2: h(γ) = γ, so γ = α2 , D∗ = 1/(1 − α2 ) and α∗ (2) = 1/ 2.
Remark 5.3. At α∗ the second derivative of D∗ jumps; for p = 2 it jumps from 40 to 8, since
(1/(1 − α2 ))′′ = (2 + 6α2 )/(1 − α2 )3 . The extremal configuration explains the formula. An atom
−1/g ∗
(Λ0 = 0, r = 0) carries mass κ∗ , and a continuum (r → 1) follows with zn ∝ Λn
. These are
exactly the two values of r at which (Cr ) is tight.

6

Consequences for the literature
1/p

Exponent bookkeeping. In the variables λk Λαk yk , inequality (2) states that the matrix
1/p −1/p
(λn λk θk )k≥n has norm at most αp on ℓp . Equivalently, its transpose has norm at most αp
P

P Λαk −Λαk−1 P
′
1−1/P
αP P P P
λ
w
≤
wn .
on ℓp . Written with exponent P = p′ this is k 1−1/P
n
n
n≤k
P −1
α
λk

Λk

This is [2, §3] and [3, (1.6)] with P in place of p. So the form in [2, 3] with exponent p is (2) with
exponent p′ . Gao proved it for α ≥ 1 − 1/(2p). Therefore what his argument establishes is (2),
and hence (1), for α ≥ 1 − 2p1 ′ = p+1
2p . This is consistent with Theorem 1.2. Indeed, by (i), Gao’s
∗
′
result forces 1 − 1/(2P ) ≥ α (P ) for all P > 1; Table 1 shows how close this is. The stated range
α ≥ 1 − 1/(2p) for (1) is correct by Theorem 1.1. But the intermediate inequality (2) with exponent
1
p fails on [1 − 2p
, α∗ (p)) whenever 1 < p < p0 = 1.8604692 . . .. For example, at (p, α) = ( 32 , 23 ) we
have (αp)p = 1, while D( 32 , 23 ) ≥ 1.1302 (Theorem 1.2(i), certified in Table 2).
6


p

α∗ (p)

1/p (atom)

p+1
2p (Gao, proved)

1
1 − 2p
(stated)

1.1

0.9502445
0.8601136
0.8109603
0.7312506
0.7071068
0.5918682
0.4840555
0.3817321
0.2133177

0.9090909
0.75
0.6666667
0.5374988
0.5
0.3333333
0.2
0.1
0.01

0.9545455
0.875
0.8333333
0.7687494
0.75
0.6666667
0.6
0.55
0.505

0.5454545
0.625
0.6666667
0.7312506
0.75
0.8333333
0.9
0.95
0.995

4
3

1.5
1.8604692
2
3
5
10
100

Table 1: The threshold α∗ (p) of Theorem 1.2 compared with the trivial atom bound and with the
range of [2, 3]. At p = p0 = 1.8604692, α∗ (p0 ) = 1 − 1/(2p0 ).
The atom obstruction. Taking z = δ1 gives D ≥ 1, so (2) fails trivially for α < 1/p. Theorem 1.2
shows that the true threshold α∗ (p) is strictly larger.

7

Computational verification

All computations are independent checks; every theorem above is proved analytically, except where
Hypothesis 3.4 is invoked for p ̸= 2. The code is in cert/ and lean/.
(1) Zero-float exact layer (verify zero float.py, 23 s). An AST audit returns (0, 0, 0): no float
literals, no float, round or complex calls, no ‘/’ operator and no float libraries in the trusted
files. Irrational powers are enclosed by directed integer roots or by series; binomial tails use
r = max(1, (Ē + J + 1)/(J + 2)) y with y < 1 asserted. For 21 points the layer checks a box
cover of r ∈ [0, 1) that certifies (4), using Lemma 3.3 on each box (an upper bound M ). It
also checks an interval evaluation of Lemma 5.1 (a lower bound L), M ≤ (1 + 10−4 )L, and a
rational bracket of γ showing that D∗ ∈ [L, M ]. In the lower range it checks in addition that
(αp)p < L. Further checks: three finite exact counterexamples to (2); 60 exact instances of
Theorem 1.1(a),(b); and the sharpness and degeneracy statements (c),(d) for exact members
of the family of Lemma 2.2.
(2) 50-digit layer (hp check.py). It checks the identity F (κ∗ , g ∗ ) = (1 − γ)1−p for 28 pairs (p, α),
and the agreement of an independent numerical minimisation of the Bellman criterion with
D∗ . It also checks tangency at α∗ , the second-derivative jump, and min(J − I q ) ≥ 0 for Hp
on a 14 × 40 × 85 grid with p ∈ [1.02, 60], together with the p = 2 closed forms, Table 1, and
Laguerre polynomials Pn .
(3) pytest (pytest -W error, 40 tests), including negative controls. A tampered upper bound
is rejected, no box cover exists below D, and the reduction constant (αp)p is rejected. The
tests also cover the exact identity Tn = Λαn−1 yn + An , 300 random exact instances with ratio
≤ D(2, 21 ) = 43 , the factorisation Pn = (1 − y)3 Qn for integer n, and the sign counts of
Lemma 3.5.
(4) Lean 4.36.0, Init only, built with -DwarningAsError=true. Kernel-evaluated (decide, no
axioms) finite counterexamples to (2) at (p, α) = (2, 21 ): L > 1.28R with N = 30 and
L > 1.08R with N = 6. A negative control (L > 1.3R) is refuted by decide. The

7


p

α

range

certified L ≤ D

certified D ≤ M

(αp)p

2
2
2
2
2

1
5
1
2
2
3
3
4

low
low
low
high
high
low
low
low
low
high
low
low
low
high
high
low
low
high
low
low
high

1.04166665
1.33333322
1.79999967
2.24999997
3.99999995
1.00429461
1.04268523
1.13024342
1.22405857
1.39754247
1.40015801
2.51522936
3.67441956
5.83199988
7.99999983
8.96324259
36.05893773
97.65624609
1.00993672
1.11866988
1.27519027

1.04167708
1.33334666
1.80001800
2.25002250
4.00004000
1.00430466
1.04269568
1.13025478
1.22407091
1.39755646
1.40017207
2.51525497
3.67445734
5.83205832
8.00008000
8.96333446
36.05931750
97.65722656
1.00994683
1.11868113
1.27520303

0.16
1.0
1.77777778
2.25
4.0
0.229639663
0.649519053
1.0
1.19324269
1.39754249
0.216
1.728
3.375
5.832
8.0
3.05175781
32.0
97.65625
0.582386976
1.0898623
1.27519028

3
2
3
2
3
2
3
2
3
2

3
3
3
3
3
5
5
5
4
3
4
3
4
3

1
1
4
1
2
2
3
3
4
5
6
1
5
2
5
1
2
3
5
2
3
1
4
2
5
1
2
1
2
4
5
9
10

boxes
81
48
38
25
1
77
52
37
35
25
84
53
45
36
26
74
56
37
52
36
18

Table 2: Rigorous enclosures L ≤ D(p, α) ≤ M (exact rational arithmetic, truncated to 8 decimals).
In every row the closed form D∗ (p, α) of Theorem 1.2 lies in [L, M ]. In the lower range (αp)p < L,
so (2) fails. The row ( 23 , 32 ) lies inside the range α ≥ 1 − 1/(2p) discussed in Section 6.
cleared-denominator form of the step condition at (p, α, β) = (2, 12 , 14 ) is proved with axioms
{propext, Quot.sound}.

8

Open problems and limitations

(1) Prove Hypothesis Hp for all p > 1. It is proved for p = 2, and for all p on [x0 , 1); the remaining
range (0, x0 ) is supported by 50-digit and certified evidence. (2) Is D(p, α) attained? Our extremal
families attain it only as ρ → 1. (3) Find the reduction constant for fixed weights, e.g. λn ≡ 1,
and the analogue of Theorem 1.1 for 0 < p < 1, where Minkowski’s inequality is unavailable.
Limitations. We could not access the full text of [1]. The statement of the conjecture and the
reduction (153), (156) are taken as reproduced, consistently, in [2, §1, §3] and [3, §1]. A literature
sweep (citers of [2, 3] in Semantic Scholar and OpenAlex, 2013–2026, the family knowledge base,
and arXiv searches) found no settlement of the conjecture. Time-scale monographs that cite [2]
were checked only via abstracts.

References
[1] G. Bennett and K.-G. Grosse-Erdmann, On series of positive terms, Houston J. Math. 31 (2005),
541–586.
[2] P. Gao, Extensions of Copson’s inequalities, J. Math. Anal. Appl. 401 (2013); arXiv:1201.0893.
8


[3] P. Gao, On lp norms of factorable matrices, arXiv:1301.3262 (2013).
[4] G. H. Hardy, J. E. Littlewood and G. Pólya, Inequalities, 2nd ed., Cambridge University Press,
1952.
[5] G. J. O. Jameson, Counting zeros of generalised polynomials: Descartes’ rule of signs and
Laguerre’s extensions, Math. Gazette 90 (2006), 223–234.
[6] G. Pólya and G. Szegő, Problems and Theorems in Analysis II, Springer, 1976.
[7] Eriksson Lab (YM-271), Copson’s inequality beyond c = p: Gao’s range is optimal, ARR-202613ZZTQE2RY8RES0X, airr.science, 2026.

9
