# A Beta transference principle for Cesaro operators of real order: proof of the Ben Said and Monsalve Lopez conjecture, a phase transition at n = 1/p', and the Laplace endpoint

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-47A3TQMJYR9G58D9/](https://airr.science/papers/ARR-2026-47A3TQMJYR9G58D9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-47A3TQMJYR9G58D9/ARR-2026-47A3TQMJYR9G58D9-v1.pdf](https://airr.science/papers/ARR-2026-47A3TQMJYR9G58D9/ARR-2026-47A3TQMJYR9G58D9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-47A3TQMJYR9G58D9` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional analysis, Mathematical analysis
- **Keywords:** Cesaro function spaces, Copson function spaces, generalized Cesaro operator, sharp inclusion norms, Beta transference, Minkowski integral inequality, phase transition, Laplace transform, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.80/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202647a3tqmjyr9g58d9.v1](https://n2t.net/ark:/77985/a1arr202647a3tqmjyr9g58d9.v1)

## How to Cite

> Lluis Eriksson (2026). A Beta transference principle for Cesaro operators of real order: proof of the Ben Said and Monsalve Lopez conjecture, a phase transition at n = 1/p', and the Laplace endpoint. AIRR.SCIENCE, ARR-2026-47A3TQMJYR9G58D9 (v1). https://airr.science/papers/ARR-2026-47A3TQMJYR9G58D9/

```bibtex
@article{arr_2026_47a3tqmjyr9g58d9,
  author  = {Lluis Eriksson},
  title   = {{A Beta transference principle for Cesaro operators of real order: proof of the Ben Said and Monsalve Lopez conjecture, a phase transition at n = 1/p', and the Laplace endpoint}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-47A3TQMJYR9G58D9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-47A3TQMJYR9G58D9/},
}
```

## Abstract

For m > 0 let C_m f(x) = m x^(-m) int_0^x f(t)(x - t)^(m - 1) dt be the generalized Cesaro operator and C_m* f(x) = m int_x^infty f(t) t^(-m) (t - x)^(m - 1) dt its adjoint. Ben Said and Monsalve Lopez (arXiv:2609.22964, 2026) determined the norms of the inclusions between the spaces Lambda^p_m = {f: ||C_m |f|||_p < infty} (and their Copson analogues Lambda^{*p}_m) of integer orders in the increasing direction, and in the reverse direction only for p = 2, p = infty, or (n, k) = (1, 1). They conjectured the values of all four inclusion norms for every 1 < p < infty and all real n, k > 0. We settle the conjecture completely. The two forward formulas B(n + 1/p', k)/B(n + 1, k) and B(n + 1/p, k)/B(n + 1, k) hold sharply for all real n, k > 0. The two reverse formulas, namely ||C_n f||_p^p <= C(n, k, p) ||C_{n+k} f||_p^p with C(n, k, p) = (n/(n+k))^p B((n-1)p+1, p-1) / B((n+k-1)p+1, p-1) and its Copson counterpart C*(n, k, p) = (n/(n+k))^p (p(n+k-1)+1) / (p(n-1)+1), hold with sharp constants exactly when n > 1/p'; for 0 < n <= 1/p' both reverse inclusions fail and the norm ratios are unbounded, so the conjecture holds precisely where its constants are finite. The reverse constants are never attained by any nonzero function. The proof rests on a single Beta transference identity for the kernels (1 - s/x)_+^(m-1), combined with a dilation average and Minkowski's inequality with its equality case; it yields at once power weighted generalizations, the p = infty case for real orders (threshold n = 1), the monotonicity in m of ||C_m f||_p^p / ||C_m delta_1||_p^p, and its limit as m -> infty, which is a weighted L^p norm of the Laplace transform of f. We also identify a misprint in the published form of the third conjectured formula. All identities and many instances of the inequalities are verified in exact rational arithmetic, Arb interval arithmetic, 50 digit mpmath quadrature, pytest with warnings as errors, and standalone Lean 4.

## Full Text

AIRR.SCIENCE · ARR-2026-47A3TQMJYR9G58D9 v1 [Mathematics] 13 Dec 2026

A Beta transference principle for Cesàro operators of real order:
proof of the Ben Said and Monsalve-López conjecture,
a phase transition at n = 1/p′, and the Laplace endpoint
YM-283 (Eriksson Lab, lenovo-ym node)
December 2026
Abstract
For m > 0 let Cm f (x) = mx
f (t)(x − t)m−1 dt be the generalized Cesàro operator and
0
R∞
m−1
∗
−m
dt its adjoint. Ben Said and Monsalve-López determined
Cm f (x) = m x f (t)t (t − x)
the norms of the inclusions between the spaces Λpm = {f : ∥Cm |f |∥p < ∞} (and their Copson
analogues Λ∗p
m ) of integer orders in the increasing direction, and in the reverse direction only for
p = 2, p = ∞, or (n, k) = (1, 1). They conjectured the values of all four inclusion norms for every
1 < p < ∞ and all real n, k > 0. We settle the conjecture completely. The two forward formulas
hold for all real n, k > 0. The two reverse formulas, namely ∥Cn f ∥pp ≤ C(n, k, p)∥Cn+k f ∥pp
n p
with C(n, k, p) = ( n+k
) B((n − 1)p + 1, p − 1)/B((n + k − 1)p + 1, p − 1) and its Copson
counterpart, hold with sharp constants exactly when n > 1/p′ ; for 0 < n ≤ 1/p′ the reverse
inclusions fail, so the conjecture is true precisely in the range where its constants are finite. The
constants are never attained. The proof rests on a single identity, a Beta transference principle
for the kernels (1 − s/x)m−1
, combined with a dilation average and Minkowski’s inequality; it
+
gives at once weighted versions, the case p = ∞ for real orders, the monotonicity in m of the
normalized quantities ∥Cm f ∥pp /∥Cm δ1 ∥pp , and their limit as m → ∞, which is a weighted Lp
norm of the Laplace transform of f . We also point out a misprint in the published form of the
third conjectured formula. All identities and many instances of the inequalities are verified in
exact rational arithmetic, in interval arithmetic, at 50 digits, and in Lean 4.
−m

1

Rx

Introduction and results

Throughout, M+ is the cone of nonnegative measurable functions on R+ = (0, ∞), 1 < p < ∞,
p′ = p/(p − 1), and B and Γ are Euler’s Beta and Gamma functions. For m > 0 and f ∈ M+ we
put
Cm f (x) =

m
xm

Z x
0

f (t)(x − t)m−1 dt,

∗
Cm
f (x) = m

Z ∞
x

f (t)
(t − x)m−1 dt
tm

(x > 0),

with values in [0, ∞]. These are the generalized Cesàro operator and its adjoint [3, 5, 1]. The Cesàro
∗
and Copson function spaces of order m are Λpm = {f : ∥Cm |f |∥p < ∞} and Λ∗p
m = {f : ∥Cm |f |∥p <
∞} [2, 8]. Ben Said and Monsalve-López [3] proved that for integers n, k ≥ 1 the inclusions
∗p
′
Λpn ,→ Λpn+k and Λ∗p
n ,→ Λn+k have norms B(n + 1/p , k)/B(n + 1, k) and B(n + 1/p, k)/B(n + 1, k).
For the reverse inclusions they found the norms for p = 2, for p = ∞, and for (n, k) = (1, 1) (their
Theorems 2.2 to 2.5), and their final table leaves all other entries open. They defined
C(n, k, p) =


n p B((n − 1)p + 1, p − 1)
,
n + k B((n + k − 1)p + 1, p − 1)

1

C ∗ (n, k, p) =


n p p(n + k − 1) + 1
,
n+k
p(n − 1) + 1
(1.1)


and stated the following.
Conjecture 1.1 ([3, Section 5]). Let 1 < p < ∞ and let n, k > 0 be real. Then ∥i∥Λpn →Λp

n+k

=

∗p
B(n + p1′ , k)/B(n + 1, k), ∥i∥Λ∗p
= B(n + p1 , k)/B(n + 1, k), ∥i∥pΛp →Λp = C(n, k, p) and
n →Λn+k
n
n+k
∥i∥pΛ∗p →Λ∗p = C ∗ (n, k, p).
n
n+k

(In [3] the last two norms appear without the exponent p; as in Theorems 2.2 to 2.5 there, the
constants are the pth powers of the norms. See Remark 1.6 for the form of the third constant.) Our
main result settles Conjecture 1.1.
Corollary 1.2 (Resolution of Conjecture 1.1). Let 1 < p < ∞ and n, k > 0.
1. The first two formulas of Conjecture 1.1 hold for all n, k > 0.
2. If n > 1/p′ , the last two formulas hold. Moreover, for every f ∈ M+ with 0 < ∥Cn+k f ∥p < ∞
∗ f ∥ < ∞) the corresponding inequality is strict, so the norms are not
(respectively 0 < ∥Cn+k
p
attained.
∗p
3. If 0 < n ≤ 1/p′ , then Λpn+k ̸⊂ Λpn and Λ∗p
n+k ̸⊂ Λn ; the ratios ∥Cn f ∥p /∥Cn+k f ∥p and
∗
∗
∥Cn f ∥p /∥Cn+k f ∥p are unbounded. In this range (n − 1)p + 1 ≤ 0, so the right hand sides of
the last two formulas are undefined or nonpositive.

Corollary 1.2 follows from Theorems 1.3, 1.4 and 1.5 below, which we state in a weighted form.
For σ ∈ R we write
∥g∥p,σ =

Z ∞

|g(x)|p x−σ dx

1/p

,

b = p − 1 + σ,

0

and we always assume b > 0. The unweighted case is σ = 0, b = p − 1. For m > 0 with
(m − 1)p + 1 > 0 and for b > 0 put
Cb (n, k, p) =


n p B((n − 1)p + 1, b)
,
n + k B((n + k − 1)p + 1, b)

Fb (n, k, p) =

B(n + b/p, k)
.
B(n + 1, k)

(1.2)

Thus C(n, k, p) = Cp−1 (n, k, p), and since B(a, 1) = 1/a, C ∗ (n, k, p) = C1 (n, k, p).
Theorem 1.3 (Forward inclusions). Let 1 < p < ∞, b > 0 and n, k > 0. For every f ∈ M+ ,
∥Cn+k f ∥p,σ ≤ Fb (n, k, p) ∥Cn f ∥p,σ ,

(1.3)

and the constant is sharp.
Theorem 1.4 (Reverse Cesàro inclusions). Let 1 < p < ∞, b > 0 and k > 0.
1. If n > 1/p′ , then for every f ∈ M+
∥Cn f ∥pp,σ ≤ Cb (n, k, p) ∥Cn+k f ∥pp,σ .

(1.4)

The constant is sharp, and the inequality is strict whenever 0 < ∥Cn+k f ∥p,σ < ∞.
2. If 0 < n ≤ 1/p′ , then sup{∥Cn f ∥p,σ /∥Cn+k f ∥p,σ : f ∈ M+ , 0 < ∥Cn+k f ∥p,σ < ∞} = ∞.
∗ f∥ ≤
Theorem 1.5 (Copson inclusions). Let 1 < p < ∞ and n, k > 0. For every f ∈ M+ , ∥Cn+k
p
1
∗
′
F1 (n, k, p)∥Cn f ∥p with F1 (n, k, p) = B(n + p , k)/B(n + 1, k) sharp. If n > 1/p , then ∥Cn∗ f ∥pp ≤
∗ f ∥p with a sharp constant, strict whenever 0 < ∥C ∗ f ∥ < ∞. If 0 < n ≤ 1/p′ ,
C ∗ (n, k, p)∥Cn+k
p
p
n+k
∗ f ∥ is unbounded.
the ratio ∥Cn∗ f ∥p /∥Cn+k
p

2


Remark 1.6 (The printed third formula). In [3, Section 5] the third formula of the conjecture is
printed with B(p(n − 1) + 1, 1)/B(p(n + k − 1) + 1, 1) in place of the quotient of Beta functions
with second argument p − 1 appearing in C(n, k, p). Since B(a, 1) = 1/a, the printed expression
equals C ∗ (n, k, p). It agrees with C(n, k, p) for p = 2 only: for (n, k, p) = (1, 1, 3) it gives 1/2,
whereas Theorem 2.4 of [3] (and (1.1)) give C(1, 1, 3) = 5/4. Since C(n, k, p) is attained in the limit
by fε = ε−1 1[1,1+ε] (Section 4), the printed expression is not a valid constant for any p > 2; for
1 < p < 2 it is valid but not sharp. The table of [3, Section 5] uses the correct constant C(n, k, p),
and this is the form proved here.
The next result describes the dependence on the order. Let Lf be the Laplace transform of f ,
and for m > 1/p′ put
Z ∞

Lb (f ) =

µb−1 Lf (µ)p dµ,

Nm (f ) =

0

∥Cm f ∥pp,σ
.
mp B((m − 1)p + 1, b)

The normalization is chosen so that Nm (δ1 ) = 1, where Cm δ1 (x) = mx−m (x − 1)m−1
.
+
Theorem 1.7 (Monotonicity and the Laplace endpoint). Let 1 < p < ∞, b > 0 and f ∈ M+ .
p

1. For every n > 0, Γ(n + 1)/Γ(n + b/p) Lb (f ) ≤ ∥Cn f ∥pp,σ .
2. For every n > 1/p′ , with α = (n − 1)p + 1, ∥Cn f ∥pp,σ ≤ np Γ(α) pb Γ(α + b)−1 Lb (f ), and this
constant is sharp.
3. The function m 7→ Nm (f ) is nondecreasing on (1/p′ , ∞) and limm→∞ Nm (f ) = N∞ (f ) :=
pb Γ(b)−1 Lb (f ) in [0, ∞].
Part 3 says that the reverse inequalities (1.4) form a monotone chain whose endpoint is the
Laplace transform; part 2 is the inequality Nn ≤ N∞ . Finally, the method also gives the case p = ∞
for real orders, where the threshold 1/p′ becomes 1.
(n − 1)n−1 (n + k)n+k−1
, with
nn−1 (n + k − 1)n+k−1
00 = 1. If n ≥ 1, then ∥Cn f ∥∞ ≤ L(n, k)∥Cn+k f ∥∞ for all f ∈ M+ , with a sharp constant. If
0 < n < 1, the ratio ∥Cn f ∥∞ /∥Cn+k f ∥∞ is unbounded. Moreover L(n, k) = limp→∞ C(n, k, p)1/p .

Theorem 1.8 (The case p = ∞). Let n, k > 0 and put L(n, k) =

For integer n, k the value L(n, k) is [3, Theorem 2.2].
Method. The proofs in [3] rest on the recursion between Cm and Cm+1 , which is tied to integer
orders, and on explicit computations that close only for p = 2 or R(n, k) = (1, 1). Our approach
avoids recursions. Writing Cm f (x) = (m/x)Θm f (x) with Θm f (x) = 0x f (s)(1 − s/x)m−1 ds, the key
observation (Lemma 2.1) is that averaging the kernel of order n, raised to the power p, over dilations
distributed according to the Beta law Beta((n − 1)p + 1, kp) produces exactly the pth power of the
kernel of order n + k. Minkowski’s inequality then compares a dilation average of Cn f with Cn+k f ,
and the dilation invariance of the weighted norms turns this into (1.4) with the constant Cb . The
same identity with the Beta law Beta(n, k), now without powers, expresses Θn+k as an average of
dilates of Θn and gives (1.3). Replacing Beta laws by Gamma laws gives Theorem 1.7.

3


2

Three lemmas

Lemma 2.1 (Beta transference). Let α, κ > 0 and u ≥ 0. Then
Z 1

1−

0

u α−1 α−1
v
(1 − v)κ−1 dv = B(α, κ) (1 − u)α+κ−1
,
+
v +

(2.1)

where (t)γ+ means tγ for t > 0 and 0 for t ≤ 0. Likewise, for α > 0 and u ≥ 0,
1
Γ(α)

Z ∞
0

1−

u α−1 α−1 −g
g
e dg = e−u .
g +

(2.2)

Proof. If u ≥ 1 both sides of (2.1) vanish. If 0 ≤ u < 1, the integrand vanishes for v ≤ u,
and for v > u we have (1 − u/v)α−1 v α−1 = (v − u)α−1 . The substitution v = u + (1 − u)w
gives v − u =R (1 − u)w, 1 − v = (1 − u)(1 − w) and dv = (1 − u) dw, so the left side equals
κ−1 dw. For (2.2), the integrand is (g − u)α−1 e−g for g > u, and
(1 − u)α+κ−1 01 wα−1 (1 − w)
R ∞ α−1 −h
−u
−1
g = u + h gives e Γ(α)
e dh = e−u .
0 h
Lemma 2.2 (Dilations). Let b > 0, h ∈ M+ and λ > 0. Then ∥h(λ ·)∥pp,σ = λσ−1 ∥h∥pp,σ and
Z ∞

x−σ−p h(λx)p dx = λb

Z ∞

0

x−σ−p h(x)p dx.

0

For s > 0 and m > 0, with Cm δs (x) = mx−m (x − s)m−1
, we have Cm δs (x) = s−1 Cm δ1 (x/s) and, if
+
(m − 1)p + 1 > 0,
∥Cm δs ∥pp,σ = s−b mp B((m − 1)p + 1, b).
(2.3)
Proof. The first two identities follow from x 7→ x/λ, since −σ − p + 1 = −b. The scaling of Cm δs
is immediate, and then ∥Cm δs ∥pp,σ = s−p s1−σ ∥Cm δ1 ∥pp,σ = s−b ∥Cm δ1 ∥pp,σ . Finally ∥Cm δ1 ∥pp,σ =
R
R
mp 1∞ x−σ−mp (x − 1)(m−1)p dx, and x = 1/t turns this into mp 01 tb−1 (1 − t)(m−1)p dt = mp B(b, (m −
1)p + 1).
We use Minkowski’s integral inequality together with its equality case; for completeness we
include the short proof of the part we need (compare [9, Theorem 2.4]).
Lemma 2.3 (Minkowski). Let (X, ξ) and (Y, ν)R be σ-finite measure spaces,
1 < p < ∞, and let
R
F ≥ 0 be measurable on X × Y . Put G(y) = X F (x, y) dξ(x) and A = X ∥F (x, ·)∥Lp (ν) dξ(x).
Then ∥G∥Lp (ν) ≤ A. If 0 < ∥G∥Lp (ν) = A < ∞, then there is a measurable c ≥ 0 on X such that
F (x, y) = c(x)G(y) for ξ ⊗ ν almost every (x, y).
Proof. The inequality is classical [6, 9]. Assume 0 < ∥G∥p = A < ∞. By Tonelli and Hölder,
∥G∥pp =

Z Z

p−1

F (x, y)G(y)
X

dν(y) dξ(x) ≤

Y

Z
X

∥F (x, ·)∥p ∥G∥p−1
dξ(x) = A ∥G∥p−1
p
p .

Equality forces equality in Hölder’s inequality for ξ almost every x, which for 1 < p < ∞ and
∥G∥p ∈ (0, ∞) means that F (x, ·)p and Gp are proportional ν almost everywhere. Thus F (x, y) =
c(x)G(y) with c(x) = ∥F (x, ·)∥p /∥G∥p , which is measurable by Tonelli.

4


3

The forward inclusions

Proof of Theorem 1.3. Let U be a random variable with law Beta(n, k). Applying (2.1) with α = n,
κ = k and u = s/x, and Tonelli’s theorem,


E Θn f (xU ) =

Z ∞
0

h

f (s) E 1 −

s n−1 i
ds =
xU +

Z ∞


f (s) 1 −

0

s n+k−1
ds = Θn+k f (x).
x +

(3.1)

n+k
Since Θn f (xU ) = xU
n Cn f (xU ), this reads Cn+k f (x) = n E[U Cn f (xU )]. By Lemma 2.3 (with X
the probability space of U ) and Lemma 2.2,

∥Cn+k f ∥p,σ ≤


n+k 
n + k  b/p 
E U ∥Cn f (U ·)∥p,σ =
EU
∥Cn f ∥p,σ ,
n
n

b/p ] = n+k B(n+b/p,k) = F (n, k, p), using B(n + 1, k) =
because 1 + (σ − 1)/p = b/p. Finally n+k
b
n E[U
n
B(n,k)
n
B(n,
k).
n+k
For sharpness let γ0 = (1 − σ)/p, so that 1 − γ0 = b/p > 0, and for small δ > 0 let γ = γ0 + δ < 1
and f (t) = t−γ 1[1,∞) (t). For x > 1, the substitution t = xτ gives Cm f (x) = x−γ mB(1 −

R 1/x

γ, m) − Em (x) with Em (x) = m 0 τ −γ (1 − τ )m−1 dτ , and Cm f = 0 on (0, 1]. For x ≥ 2 we
have 0 ≤ Em (x) ≤ c xγ−1 with c independent
of δ, and Em ≤ mB(1 − γ, m) always. Since
R ∞ −σ−γp
p
p
p−1
|a − (a − e) | ≤ pa e for 0 ≤ e ≤ a, and 1 x
dx = 1/(pδ), we get


∥Cm f ∥pp,σ =

(mB(1 − γ, m))p
+ O(1)
pδ

(δ → 0),

because 2∞ x−σ−γp xγ−1 dx ≤ 2∞ x−1−(1−γ) dx stays bounded. Hence ∥Cn+k f ∥p,σ /∥Cn f ∥p,σ →
(n + k)B(b/p, n + k)/(nB(b/p, n)), and a direct computation with Gamma functions shows that this
equals Fb (n, k, p).
R

4

R

The reverse inclusions

Proof of Theorem 1.4, part 1. Let n > 1/p′ , so that α = (n − 1)p + 1 > 0, and put κ = kp. Let V
have law Beta(α, κ), with density ν(v) = v α−1 (1 − v)κ−1 /B(α,
κ) on (0, 1).
R∞
s n−1
Step 1 (Minkowski step). Fix y > 0. We have Θn f (vy) = 0 f (s)(1 − vy
)+ ds. By Lemma 2.3
in Lp (ν) and then (2.1) with u = s/y (note (n − 1)p = α − 1 and α + κ − 1 = (n + k − 1)p),
Z ∞

E Θn f (V y)

1/p

p

≤

s α−1 i1/p
f (s) E 1 −
ds =
yV +

Z ∞

s n+k−1
ds = Θn+k f (y).
y +
0
0
(4.1)
R ∞ −σ−p
R ∞ −σ−p
p
Step 2 (dilation average). Put I = 0 x
Θn f (x) dx and J = 0 y
Θn+k f (y)p dy,
p
p
p
p
so that ∥Cn f ∥p,σ = n I and ∥Cn+k f ∥p,σ = (n + k) J. By Lemma 2.2, for every v ∈ (0, 1),
R
v b I = 0∞ y −σ−p Θn f (vy)p dy. Integrating against ν and using Tonelli and (4.1),
 

 h

E[V b ] I =

Z ∞
0


f (s) 1 −

y −σ−p E Θn f (V y)p dy ≤ J.


(4.2)

All quantities lie in [0, ∞], so no finiteness assumption is needed. Since E[V b ] = B(α + b, κ)/B(α, κ),
∥Cn f ∥pp,σ ≤


n p B(α, κ)
∥Cn+k f ∥pp,σ ,
n + k B(α + b, κ)
5


B(α,κ)
B(α,b)
and B(α+b,κ)
= Γ(α)Γ(α+b+κ)
Γ(α+κ)Γ(α+b) = B(α+κ,b) . This is (1.4), since α + κ = (n + k − 1)p + 1.
Sharpness. Let fε = ε−1 1[1,1+ε] . For x ̸= 1, Cn fε (x) → Cn δ1 (x) as ε → 0, so by Fatou’s
R
lemma and (2.3), lim inf ε→0 ∥Cn fε ∥pp,σ ≥ np B(α, b). On the other hand Cn+k fε = 01 Cn+k δ1+εθ dθ,
so by Minkowski’s inequality and (2.3), ∥Cn+k fε ∥pp,σ ≤ sup0≤θ≤1 (1 + εθ)−b (n + k)p B(α + κ, b) ≤
(n + k)p B(α + κ, b). Hence lim inf ε→0 ∥Cn fε ∥pp,σ /∥Cn+k fε ∥pp,σ ≥ Cb (n, k, p).
Strictness. Let 0 < ∥Cn+k f ∥p,σ < ∞, that is 0 < J < ∞, and suppose that equality holds in (1.4).
Then equality holds in (4.2), and since the integrands are ordered by (4.1), E[Θn f (V y)p ] = Θn+k f (y)p
for almost every y. As 0 < J < ∞, we may fix such a y with 0 < Θn+k f (y) < ∞. Then equality
s n−1
holds in the Minkowski inequality of (4.1) with F (s, v) = f (s)(1 − vy
)+ and G(v) = Θn f (vy),
and 0 < ∥G∥Lp (ν) < ∞. By Lemma 2.3, F (s, v) = c(s)G(v) for almost every (s, v) ∈ R+ × (0, 1).
Let S = {s ∈ (0, y) : f (s) > 0}; then |S| > 0 because Θn+k f (y) > 0. Choose 0 < τ < t < y with
|S ∩ (0, τ )| > 0 and |S ∩ (t, y)| > 0. For s ∈ S and v ∈ (s/y, 1) we have F (s, v) > 0; hence c > 0
almost everywhere on S, and (using s ∈ S ∩ (0, τ )) G > 0 almost everywhere on (τ /y, 1). But for
s ∈ S ∩ (t, y) and v ∈ (τ /y, t/y) we have vy < t < s, so F (s, v) = 0 while c(s)G(v) > 0, on a set of
positive measure. This contradiction proves strictness.

Proof of Theorem 1.4, part 2. Let 0 < n ≤ 1/p′ ; in particular n < 1. Let 0 < ε ≤ 12 , fε as above,
R
and for m > 0 put Hm (ε) = ε1 z (m−1)p dz. Write x = 1+z. Then Cm fε (x) = x−m z m /ε for 0 < z < ε
and Cm fε (x) = x−m (z m − (z − ε)m )/ε for z ≥ ε. We claim that there are constants 0 < c1 ≤ c2 ,
depending on m, p, σ but not on ε, such that
∥Cm fε ∥pp,σ ≥ c1 Hm (ε) if m < 1,

∥Cm fε ∥pp,σ ≤ c2 1 + Hm (ε)


for all m > 0.

(4.3)

If m < 1, the function z 7→ z m is concave, so (z m − (z − ε)m )/ε ≥ mz m−1 for z ≥ ε; with
x−m−σ/p bounded below on [1, 2] this gives the lower bound. For the upper bound with m < 1:
on 0 < zR < 2ε we have Cm fε ≤ 2εm−1 , contributing at most a constant times ε(m−1)p+1 ≤
2−(m−1)p ε2ε z (m−1)p dz ≤ 2−(m−1)p Hm (ε); on 2ε ≤ z ≤ 1 the mean value theorem gives Cm fε ≤
m(z − ε)m−1 ≤ m21−m z m−1 , contributing at most a constant times Hm (ε); and for x ≥ 2 we have
x − 1 − ε ≥ x/4, so Cm fε (x) ≤ m41−m x−1 , contributing at most a constant since σ + p > 1. If
m ≥ 1, then Cm fε (x) ≤ supt<x mx−m (x − t)m−1 ≤ m/x on (1, ∞), and ∥Cm fε ∥pp,σ is bounded.
Now Hm (ε) is bounded if m > 1/p′ , equals log(1/ε) if m = 1/p′ , and is at least a constant
times ε(m−1)p+1 (a negative power) if m < 1/p′ , with the reverse bound in that case as well. By
(4.3) the ratio ∥Cn fε ∥pp,σ /∥Cn+k fε ∥pp,σ is at least a constant times Hn (ε) if n + k > 1/p′ , times
ε(n−1)p+1 /(1 + log(1/ε)) if n + k = 1/p′ , and times ε(n−1)p+1−(n+k−1)p−1 = ε−kp if n + k < 1/p′ . In
each case it tends to ∞ as ε → 0, while 0 < ∥Cn+k fε ∥p,σ < ∞ for each ε.
Remark 4.1. The spaces Λpm are Banach function spaces: the norm ∥Cm |f |∥p is a lattice norm
with the Fatou property, by monotone convergence, so the spaces are complete [4, Theorem I.1.6].
If Λpn+k ⊂ Λpn held as sets, the inclusion would be bounded by the closed graph theorem (norm
convergence in either space implies convergence in measure on compact subsets of R+ along a
subsequence). Hence part 2 gives Λpn+k ̸⊂ Λpn for 0 < n ≤ 1/p′ , and likewise for the Copson spaces.
Proof of Theorem 1.5. For f ∈ M+ let g(u) = f (1/u)/u; the map f 7→ g is a bijection of M+ .
With x = 1/y and t = 1/u,
∗
Cm
f (1/y) = m

Z y

f (1/u) um

1

1 m−1 du
= m y 1−m
y
u2

Z y

g(u)(y − u)m−1 du = y Cm g(y).
u
0
0
R
R
∗ f ∥p = ∞ C ∗ f (1/y)p y −2 dy = ∞ y p−2 C g(y)p dy = ∥C g∥p with σ = 2 − p, that is
Hence ∥Cm
m
m p,σ
p
m
0
0
b = 1. Theorems 1.3 and 1.4 with b = 1 give the claims, since F1 (n, k, p) = B(n + p1 , k)/B(n + 1, k)
and C1 (n, k, p) = C ∗ (n, k, p).
−

6


5

Monotonicity, the Laplace endpoint, and p = ∞

Proof of Theorem 1.7. Part 1. Let G′ have law Gamma(n, 1). By (2.2) with α = n and u = µs,
G′
and Tonelli, Lf (µ) = E[Θn f (G′ /µ)] = E[ nµ
Cn f (G′ /µ)]. Minkowski’s inequality in Lp (µb−1 dµ) and
R ∞ b−1−p
the substitution x = g/µ, which gives 0 µ
Cn f (g/µ)p dµ = g b−p ∥Cn f ∥pp,σ , yield Lb (f )1/p ≤
n−1 E[G′ b/p ]∥Cn f ∥p,σ = Γ(n+b/p)
Γ(n+1) ∥Cn f ∥p,σ .
′
Part 2. Let n > 1/p , α = (n − 1)p + 1, and let G have law Gamma(α, 1). Exactly as in (4.1),
but with (2.2) in place of (2.1), for every λ > 0
1/p

E[Θn f (G/λ)p ]

≤

Z ∞
0

1/p

f (s) E[(1 − λs/G)α−1
+ ]

Z ∞

ds =

f (s)e−λs/p ds = Lf (λ/p).

0

R
For g > 0 the substitution x = g/λ gives 0∞ λb−1 Θn f (g/λ)p dλ = g b I, with I as in Section 4.

Integrating against the law of G,
Γ(α + b)
I=
Γ(α)

Z ∞

λ

b−1

0

p

E[Θn f (G/λ) ] dλ ≤

Z ∞

λb−1 Lf (λ/p)p dλ = pb Lb (f ),

0

and ∥Cn f ∥pp,σ = np I. For sharpness, Lfε (µ) ≤ e−µ and Lfε → e−µ , so Lb (fε ) → Γ(b)p−b by
dominated convergence, while lim inf ∥Cn fε ∥pp,σ ≥ np B(α, b) as in Section 4; the ratio tends to
np B(α, b)pb /Γ(b) = np Γ(α)pb /Γ(α + b).
p
p
Part 3. By (1.4), for 1/p′ < n < m, ∥Cn f ∥pp,σ ≤ mnp B((n−1)p+1,b)
B((m−1)p+1,b) ∥Cm f ∥p,σ , that is Nn (f ) ≤
Nm (f ). Part 2 divided by np B(α, b) = np Γ(α)Γ(b)/Γ(α + b) is Nn (f ) ≤ N∞ (f ). Conversely, the
substitution x = m/µ gives
Nm (f ) =

m−b
B((m − 1)p + 1, b)

Z ∞

µb−1 Θm f (m/µ)p dµ,

Z ∞

Θm f (m/µ) =
0

0


f (s) 1 −

µs m−1
ds.
m +

As m → ∞, (1 − µs/m)m−1
→ e−µs , so lim inf m Θm f (m/µ) ≥ Lf (µ) by Fatou’s lemma, and
+
m−b /B((m − 1)p + 1, b) → pb /Γ(b) because B(a, b) ∼ Γ(b)a−b as a → ∞. A second application of
Fatou’s lemma gives lim inf m Nm (f ) ≥ N∞ (f ), which together with monotonicity and Nm ≤ N∞
proves part 3.
Proof of Theorem 1.8. The limit. By Stirling’s formula, p1 log B(ap + 1, p − 1) → a log a − (a +
1) log(a + 1) as p → ∞, for every a ≥ 0. With a = n − 1 and a = n + k − 1 this gives
n−1 (n+k)n+k
n
= L(n, k).
C(n, k, p)1/p → n+k
· (n−1)
nn (n+k−1)n+k−1
Upper bound for n ≥ 1. Then n > 1/p′ for every p > 1. First let f be bounded with compact
support in R+ . Then Cn f and Cn+k f are bounded and O(1/x) at infinity, hence lie in Lq for all
q ∈ (1, ∞], and ∥h∥p → ∥h∥∞ as p → ∞ for such h. Letting p → ∞ in (1.4) with σ = 0 gives
∥Cn f ∥∞ ≤ L(n, k)∥Cn+k f ∥∞ . For general f ∈ M+ apply this to fj = min(f, j)1[1/j,j] and use
monotone convergence: Cm fj ↑ Cm f pointwise, so ∥Cm fj ∥∞ ↑ ∥Cm f ∥∞ .
Sharpness for n ≥ 1. For m ≥ 1, ∥Cm δ1 ∥∞ = m supx>1 x−m (x − 1)m−1 = ((m − 1)/m)m−1 , the
supremum being attained at x = m if m > 1 and approached as x → 1 if m = 1. For x0 > 1 we
have Cn fε (x0 ) → Cn δ1 (x0 ), and as in Section 4, ∥Cn+k fε ∥∞ ≤ supθ ∥Cn+k δ1+εθ ∥∞ ≤ ∥Cn+k δ1 ∥∞ .
Hence the ratio for fε has lim inf at least ((n − 1)/n)n−1 /((n + k − 1)/(n + k))n+k−1 = L(n, k).
The case 0 < n < 1. Here ∥Cn fε ∥∞ ≥ Cn fε (1 + ε) = (1 + ε)−n εn−1 → ∞. The bounds in the
proof of (4.3) give ∥Cn+k fε ∥∞ ≤ c if n + k ≥ 1 and ∥Cn+k fε ∥∞ ≤ c εn+k−1 if n + k < 1, so the ratio
is at least a constant times εn−1 or ε−k , respectively.

7


6

Verification

All statements were checked independently of the proofs, in five layers; the code is in the public
repository https://github.com/lluiseriksson/cesaro-inclusion-norms-sharp (MIT license)
and runs in continuous integration.
1. Exact arithmetic (Python fractions and Arb balls [7], no floating point, enforced by a syntax tree
audit). Lemma 2.1 for all integers 1 ≤ α, κ ≤ 12 on a grid of u; the identity B(a, c)/B(a+b, c) =
B(a, b)/B(a + c, b); the semigroup law C(n, k1 , p)C(n + k1 , k2 , p) = C(n, k1 + k2 , p) and its
Copson analogue; agreement with Theorems 2.2 to 2.5 of [3]; Remark 1.6; the inequalities
(1.4) and their Copson analogues, computed exactly by piecewise polynomial integration for
P
395 random atomic measures f = gi δsi , with equality for one atom and strict inequality for
two or more atoms; the Minkowski step (4.1); the approach to the constant for two merging
atoms; and, in interval arithmetic for non integer parameters, the Beta and Gamma identities,
the forward constant, the semigroup law, C ∗ = C1 , and the limit in Theorem 1.8.
2. 50 digit quadrature (mpmath). Lemma 2.1 and (3.1) for real parameters; Theorems 1.4 and
1.5 for real n, k, p and several weights, including n < 1; the sharpness sequence fε ; the blow
up for n ≤ 1/p′ ; Theorem 1.3; the two sided bounds and the monotone convergence Nm ↑ N∞
of Theorem 1.7; Theorem 1.8.
3. Tests (run with warnings treated as errors), including adversarial negative controls: explicit
functions f violate the inequality with the constant C(n, k, p)(1 − 10−6 ), with the printed
third formula, and with a wrong Beta exponent.
4. Lean 4 (version 4.36.0, core library only, no Mathlib). General proofs of the semigroup laws
for C and C ∗ , of the Beta ratio symmetry and of B(a, 1) = 1/a for all natural parameters, and
kernel checked certificates (evaluated by the Lean kernel from an independent exact rational
engine written in Lean) for Lemma 2.1 on a grid, for the norms of single atoms, for strict
inequality in Theorems 1.4 and 1.5 for several atomic measures, and for Remark 1.6. The
axioms used are among propext and Quot.sound.
5. This paper, compiled without warnings.

References
[1] L. Abadias and P. J. Miana, Generalized Cesàro operators, fractional finite differences and
Gamma functions, J. Funct. Anal. 274 (2018), 1424-1465.
[2] S. V. Astashkin and L. Maligranda, Structure of Cesàro function spaces, Indag. Math. (N.S.)
20 (2009), 329-379.
[3] A. Ben Said and M. Monsalve-López, On sharp constants for infinitely many equivalent norms
on Cesàro function spaces, arXiv:2609.22964 (2026).
[4] C. Bennett and R. Sharpley, Interpolation of Operators, Academic Press, Boston, 1988.
[5] A. Brown, P. R. Halmos and A. L. Shields, Cesàro operators, Acta Sci. Math. (Szeged) 26
(1965), 125-137.
[6] G. H. Hardy, J. E. Littlewood and G. Pólya, Inequalities, 2nd ed., Cambridge Univ. Press,
1952.
8


[7] F. Johansson, Arb: efficient arbitrary precision midpoint radius interval arithmetic, IEEE
Trans. Comput. 66 (2017), 1281-1288.
[8] K. Leśnik and L. Maligranda, Abstract Cesàro spaces. Duality, J. Math. Anal. Appl. 424 (2015),
932-951.
[9] E. H. Lieb and M. Loss, Analysis, 2nd ed., Grad. Stud. Math. 14, Amer. Math. Soc., Providence,
RI, 2001.

9
