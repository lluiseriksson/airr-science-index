# Universal Plancherel Hook-Length Resolvent, All-r Catalan-Free Half-Integer Extinction Law with Odd-Harmonic Constants, Inverse-Square Bridge, and Order-3 Alternating Hook-Parity Oscillations

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/](https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/ARR-2026-1XQA10SDPE8QXT96-v2.pdf](https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/ARR-2026-1XQA10SDPE8QXT96-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1XQA10SDPE8QXT96` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.03/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261xqa10sdpe8qxt96.v2](https://n2t.net/ark:/77985/a1arr20261xqa10sdpe8qxt96.v2)

## How to Cite

> Lluis Eriksson (2026). Universal Plancherel Hook-Length Resolvent, All-r Catalan-Free Half-Integer Extinction Law with Odd-Harmonic Constants, Inverse-Square Bridge, and Order-3 Alternating Hook-Parity Oscillations. AIRR.SCIENCE, ARR-2026-1XQA10SDPE8QXT96 (v2). https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/

```bibtex
@article{arr_2026_1xqa10sdpe8qxt96,
  author  = {Lluis Eriksson},
  title   = {{Universal Plancherel Hook-Length Resolvent, All-r Catalan-Free Half-Integer Extinction Law with Odd-Harmonic Constants, Inverse-Square Bridge, and Order-3 Alternating Hook-Parity Oscillations}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1XQA10SDPE8QXT96 (v2)},
  url     = {https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/},
}
```

## Abstract

Upgrades ARR-2026-1XQA10SDPE8QXT96 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/PlancherelHookResolventSharp.lean, 72/72 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/compute_cw_high_precision.py, pytest -W error).

## Full Text

AIRR.SCIENCE | ARR-2026-1XQA10SDPE8QXT96 | v2

Universal Plancherel Hook-Length Resolvent, All-r
Catalan-Free Half-Integer Extinction Law with
Odd-Harmonic Constants, Inverse-Square Bridge,
and Order-3 Alternating Hook-Parity Oscillations
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract
We establish a self-contained determinantal, algebraic, and asymptotic framework for
(2)
global hook-length spectral observables under the Plancherel measure Pn (λ) = fλ2 /n!
on integer partitions λ ⊢ n. Starting solely from the classical Borodin–Okounkov–
Olshanski/Johansson discrete Bessel determinantal point process for Poissonized Plancherel
partitions, we derive a one-line Poissonized master integral for the expected multiplicity
(2)
(h)
Fn := E[dh (λn )] of hook length h, yielding a completely self-contained proof of the
exact finite-n formula (independently obtained by Han and Xiong, arXiv:2611.40999),
R 16
a Mellin-convolution Laguerre representation Fn = 0 (1 − Ln (t))wF (t) dt with closed
s Γ(s−1/2)Γ(s+1/2)
Mellin transform MF (s) = 16
4π
Γ(s+1)Γ(s+2) , a universal 1-term monomial Zeilberger
certificate for the order-4 recurrence LF [F ](n) = −2, and a self-contained derivation of
the smooth and oscillatory asymptotics of Fn . Building on this foundation, we prove four
main structural
resolvent
P and sharp asymptotic theorems for the universal hook-length
P
Rn (z) := E[ □∈λ(2) (h2□ − z)−1 ] and the alternating parity statistic ∆n := E[ □ (−1)h□ −1 ]:
n
(1) an exact finite-n resolvent formula via Lagrange divided differences yielding closed
P −(2r+2)
(r)
expressions for all negative even hook-power moments Wn := E[ □ h□
] in terms of
−2
−2
complete homogeneous symmetric polynomials
h
(1
,
.
.
.
,
m
);
(2)
at
z
=
0, the exact
r
Pn
inverse-square bridge Wn = 21 Fn + 21 k=1 Fk /k, an order-5 recurrence LW [W ](n) = 1
1
with vanishing coefficient sum, an explicit smooth expansion Wnsmooth through + 48n
2 with
ten-digit Euler–Maclaurin constant CW ≈ −0.7886078325 (numerical convergence stability
≤ 10−9 ), and two independent proofs (Mellin–Laguerre and rigorous
Abel summation by
√
e8 cos(8 n+π/4)
parts) of the exact half-amplitude leading oscillation − 1024π3/2 n7/4 + O(n−9/4 ); (3) at
every half-integer squared spectral point z = (r − 21 )2 (r ∈ Z≥1 ), complete Catalan and
double-factorial cancellation producing a sharp all-r expansion all the way to the leading
O(n−7/4 ) oscillation,
Rn


r − 21

2 

√
1
γ
8 δr,1 − (2r − 1)
1
√
= 2 δr,1 n − log n − − log 2 + Sr +
−
4
2
8n
32 n
 √
c3/2 (r)
(2r − 1) e8
π
√ 7/4 cos 8 n +
+ 3/2 + (−1)r
+ Or (n−2 ),
4
n
2048 π n

r
7
with Sr := Hrodd − 2r−1
, c3/2 (1) = 256
, and c3/2 (r) = (2r−1)(144−r(r−1))
(r ≥ 2), exhibiting
12288
√
exact n-extinction for all r ≥ 2, exact Bufetov-density telescoping, and an indicial-root
flip θ = + 21 7→ − 12 between order-4 recurrences at r = 1, 2; and (4) the single-Catalan
collapse, order-3 recurrence, zero-logarithm formal algebraic series, and exact O(n−1 ) oscil√
e8
lation + 256πn
cos(8 n) + O(n−3/2 ) of ∆n , proved via a unified Bessel–Volterra and Fejér–
Szegő Laguerre-integral engine. We also record universally mechanized Durfee-square and

1


triangular-sum upper bounds for β-Plancherel distinct parts alongside exact rational monotonicity up to n = 15. All algebraic, combinatorial, partition-level, universal bivariate Zeilberger, and operator-factorization identities are independently verified in standalone zeroimport Lean 4.36.0 (42 theorems, zero sorry, zero warnings, zero custom axioms) and an
AST-clean pure-Q Python suite (4/4 pytest checks).

1

Introduction

Let P(n) denote the set of integer partitions of n ≥ 1. For λ = (λ1 ≥ λ2 ≥ · · · ≥ λℓ ≥ 1) ∈ P(n)
and a cell □ = (i, j) of its Young diagram, let h□ = λi + λ′j − i − j + 1 be its hook length, where λ′
Q
is the conjugate partition, and let fλ = n!/ □∈λ h□ be the number of standard Young tableaux
of shape λ given by the Frame–Robinson–Thrall hook-length formula [4]. The β-Plancherel
probability measure on P(n) (β ≥ 0) is defined by [1]
Pn(β) (λ) := P

fλβ

β
µ∈P(n) fµ

(1)

,

interpolating between the uniform measure (β = 0), the Gelfand measure (β = 1), and the
(2)
canonical Plancherel measure Pn (λ) = fλ2 /n! (β = 2). Hook-length observables under the
Plancherel measure are central to asymptotic representation theory, random partitions, and
Seiberg–Witten theory [7, 14, 2, 6, 8, 12, 3, 9, 11].
Let dh (λ) := #{□ ∈ λ : h□ = h} denote the number of cells of hook length h, so that d(λ) :=
(h)
(2)
d1 (λ) counts the corners (equivalently, distinct part sizes) of λ, and write Fn := E[dh (λn )]
√
2
(1)
(2)
and Fn := Fn . Bufetov [3] established the law of large numbers dh (λn )/ n → (4h32h
2 −1)π 2 in
probability for each fixed h ≥ 1. Recently, Han and Xiong [5] derived the finite-n formula
n
X

Fn(h) =

n
h2 (m + 1)!
Cm−1 Cm
m m(m − h)!(m + h)!
!

(−1)

m=h

m−h

(1 ≤ h ≤ n),

(2)

1 2k
where Ck = k+1
k is the k-th Catalan number, together with an order-4 inhomogeneous recurrence and complete asymptotic expansion for Fn ,


Fn =


32 √
1 3 log n + 6γ + 36 log 2 + 29
√
n− +
+ O n−3/2 log n ,
2
2
3π
2
24π n
8

(3)

√

cos(8 n+π/4)
whose leading oscillatory term is − e 512π
.
3/2 n7/4

Self-contained foundation and scope of contributions. A central goal of this version 2
manuscript is complete mathematical self-containment: every theorem stated below is proved
from classical, peer-reviewed foundations—specifically the Borodin–Okounkov–Olshanski / Johansson discrete Bessel determinantal point process [2, 6], classical Bessel addition and product
identities [15], and Szegő’s Laguerre polynomial theory [13]—without taking any unverified external preprint result as a black box. While we attribute the first appearance of (2)–(3) and
the order-4 recurrence for Fn to Han and Xiong [5], Section 2 supplies a short, self-contained
determinantal proof of (2) via a new one-line Poissonized master integral, a self-contained universal 1-term monomial Zeilberger proof of LF [F ](n) = −2, and a self-contained Mellin–Laguerre
derivation of (3) and its leading O(n−7/4 ) oscillation. Passing from fixed-h counts to global
(2)
spectral functionals of {h2□ : □ ∈ λn }, we establish five interlocking results:
1. Determinantal master integral, Mellin–Laguerre representation, and self(h)
contained proof of Fn and Fn (Theorem 2.1). From the discrete Bessel kernel [2, 6] and Graf’s addition theorem [15], the Poissonized hook-length multiplicity
2


Fb (h) (θ2 ) := e−θ

2

(h) 2n
n≥0 Fn θ /n! equals

P

b (h)

F

1
(θ ) =
π

Z π

2

0

1 − J0 (4θ sin ϕ2 )2 cos(hϕ) + Jh (4θ sin ϕ2 )2
dϕ.
4 sin2 (ϕ/2)


Termwise Bessel-square expansion and Wallis orthogonality immediately yield (2) via the
algebraic cancellation m2 − (m − h)(m + h) = h2 . At h = 1, de-Poissonization gives
R
s Γ(s−1/2)Γ(s+1/2)
Fn = 016 (1−Ln (t))wF (t) dt, whose Mellin transform MF (s) = 16
yields (3)
4π
Γ(s+1)Γ(s+2)
2

y
in two lines of residue calculus and whose endpoint behavior wF (16 − y) = 32768π
+ O(y 3 )
8 cos(8√n+π/4)
produces the exact oscillation − e 512π
.
3/2 n7/4

2. Universal hook-length resolvent and negative even hook-power moments (Theorem 2.4). Summing (2) against (h2 − z)−1 collapses the inner h-sum via an explicit
Lagrange divided-difference identity on {02 , 12 , . . . , m2 }, giving for all z ∈ C \ {12 , . . . , n2 },




n
m
X
Y
1 
1
m−1 n Λm−1
=
(−1)
,

2
m m! m j=1 1 − z/j 2
h□ − z
(2)
m=1

!

 X
Rn (z) := E

□∈λn

where Λm−1 := 21 (m + 1)Cm−1 Cm , and yielding exact closed formulas for every negative
(r)

even moment Wn := E[

−(2r+2)
] (r ≥ 0).
□ h□

P

3. Exact inverse-square bridge to Fn , order-5 recurrence, certified CW , and halfP
amplitude oscillation (Theorem 2.5). At z = 0, Wn :=
Rn (0) = E[ □ h−2
□ ] satisR
P
fies Wn = 21 Fn + 12 nk=1 Fk /k, the Laguerre integral Wn = 016 (1 − Ln (t))wW (t) dt with
1 R 16
wW (t) = 21 wF (t) + 2t
t wF (s) ds, and an order-5 recurrence LW [W ](n) = 1 with iden1
tically vanishing coefficient sum. We define Wnsmooth explicitly through + 48n
2 , evaluate
CW ≈ −0.7886078325 via 3-term Euler–Maclaurin acceleration
at N = 20,000 (empirical
√
e8 cos(8 n+π/4)
−9
smooth
stability ≤ 10 ), and prove Wn − Wn
= − 1024π3/2 n7/4 + O(n−9/4 ) by two independent routes: directly from wW (16 − y) = 21 wF (16 − y) + O(y 3 ) and via rigorous Abel
summation by parts.
√
4. All-r Catalan-free half-integer family, exact n-extinction, odd-harmonic constants, and sharp expansion through O(n−7/4 ) oscillations (Theorem 3.1). At
every half-integer squared point z = (r − 21 )2 (r ∈ Z≥1 ), every Catalan and double-factorial
factor cancels identically, leaving a rational kernel Fr (m) and a 1D Laguerre density ϕr (u)
satisfying ϕr (1) = ϕ′r (1) = 0 and ϕ′′r (1) = (−1)r−1 2r−1
16 for all r ≥ 1. Applying our unified Laguerre-integral engine (Lemma 2.2) sharpens the asymptotic law all the way to the
leading O(n−7/4 ) oscillation:
Rn


r − 12

2 

√
1
γ
8 δr,1 − (2r − 1)
1
√
= 2 δr,1 n − log n − − log 2 + Sr +
−
4
2
32 n
8n


8


√
c3/2 (r)
(2r − 1) e
π
√ 7/4 cos 8 n +
+ 3/2 + (−1)r
+ Or n−2 ,
4
n
2048 π n

r
7
with Sr := Hrodd − 2r−1
, c3/2 (1) = 256
, and c3/2 (r) = (2r−1)(144−r(r−1))
(r ≥ 2). We
12288
√
confirm the n-extinction via the Bufetov-density telescoping identity and via explicit
order-4 recurrences at r = 1, 2 whose indicial roots flip from θ = + 12 to θ = − 12 , and clarify
the general-r holonomic structure in Proposition 3.2.

5. Order-3 alternating hook-parity collapse and O(n−1 ) oscillations (Theorem 4.1).
P
For ∆n := E[ □ (−1)h□ −1 ], the central-binomial second-moment identity cancels one full
3


√
P
n  4m−1 Cm−1
1 R 16 1−Ln (t)
Catalan factor, yielding ∆n = nm=1 (−1)m−1 m
16 − t dt, an
= 8π
0
m!
t3/2
order-3 recurrence L∆ [∆](n) = 1, a zero-logarithm formal algebraic series, and an exact
√
e8
O(n−1 ) oscillation + 256πn
cos(8 n) + O(n−3/2 )—a full n3/4 stronger than Fn , Wn , and
√
Rn ((r − 12 )2 ) because 16 − t vanishes only to order α = 12 at t = 16 rather than α = 2.
Section 5 records the elementary deterministic Durfee-square and triangular-sum upper
(β)
bounds on E[d(λn )] together with exact rational β-monotonicity certificates for 1 ≤ n ≤ 15,
and Section 6 documents our dual machine verification: 42 standalone zero-import Lean 4.36.0
theorems (including a verified dense bivariate polynomial reflection engine proving all five Zeilberger certificates universally over Z[n, m] with zero finite-grid shortcuts, plus a first-principles
Young-diagram/hook-length library) and an AST-clean pure-Q Python suite.

2

Determinantal Master Integral, Laguerre Engine, Universal
Resolvent, and Inverse-Square Bridge

2.1

Self-contained determinantal proof of Fn(h) and Fn

Recall that the Poissonized Plancherel measure with intensity x = θ2 > 0 is PPois(θ2 ) (λ) :=
S
2
e−θ θ2|λ| fλ2 /(|λ|!)2 on n≥0 P(n). By the classical theorem of Borodin–Okounkov–Olshanski [2,
Theorem 2] and Johansson [6, Theorem 1.2], the Maya particle configuration X(λ) := {λi − i :
i ≥ 1} ⊂ Z under PPois(θ2 ) is a determinantal point process on Z with Hermitian projection kernel
∞
X

θ Ja (2θ)Jb+1 (2θ) − Ja+1 (2θ)Jb (2θ)
K(a, b; θ) :=
Ja+k (2θ) Jb+k (2θ) =
a−b
k=1
and diagonal K(a, a; θ) =


(a ̸= b ∈ Z), (4)

P∞

2
k=1 Ja+k (2θ) , where Jν denotes the Bessel function of the first kind.

Theorem 2.1 (Determinantal master integral, finite-n hook multiplicity, order-4 recurrence,
and asymptotics of Fn ).
(a) (Poissonized master integral.) For every integer h ≥ 1 and every θ ≥ 0,
b (h)

F

−θ2

(θ ) := e
2

∞
X

1
=
n!
π

θ
Fn(h)

n=0

2n

Z π
0

1 − J0 (4θ sin ϕ2 )2 cos(hϕ) + Jh (4θ sin ϕ2 )2
dϕ. (5)
4 sin2 (ϕ/2)


(b) (Exact finite-n hook-length multiplicity, cf. [5].) For all integers 1 ≤ h ≤ n, equation (2)
holds:
!
n
X
n
h2 (m + 1)!
(−1)m−h
Fn(h) =
Cm−1 Cm .
m m(m − h)!(m + h)!
m=h
(c) (Mellin–Laguerre representation, order-4
Zeilberger recurrence, and asymptotics of Fn .)
P
n  Cm−1 Cm
For h = 1, Fn = nm=1 (−1)m−1 m
admits the exact Laguerre-polynomial reprem!
sentation
Fn =

Z 16
0

1 − Ln (t) wF (t) dt,


with closed Mellin transform MF (s) :=

wF (t) :=

4π 2

Z 4 p

t

t/4

(4 − u)(4 − t/u)
du,
u2

s

Moreover, Fn satisfies the order-4 inhomogeneous recurrence LF [F ](n) :=
(F )

(6)

Γ(s−1/2)Γ(s+1/2)
t wF (t) dt = 16
for Re s > 21 .
4π
Γ(s+1)Γ(s+2)

R 16 s
0

1
√

(F )

(F )
j=0 pj (n)Fn+j =

P4

−2 (n ≥ 0), where p0 (n) = −(n + 1)(n + 2)(n + 3), p1 (n) = (4n − 5)(n + 2)(n + 3),
(F )
(F )
(F )
p2 (n) = −(6n2 + 7n − 16)(n + 3), p3 (n) = 4n3 + 29n2 + 73n + 72, and p4 (n) =
−(n + 4)2 (n + 5), certified universally over Z[n, m] by the 1-term monomial Zeilberger
4


3

(m+1)
certificate GF (n, m) := + m n+4
TF (n + 4, m), and satisfies the complete asymptotic
expansion (cf. [5, Theorem B])

√

32 √
1 3 log n + 6γ + 36 log 2 + 29 a3 log n + b3 e8 cos 8 n + π4
√
Fn = 2 n− +
+
−
+O n−9/4 ,
2
3/2
3/2
7/4
3π
2
24π n
n
512 π n
(7)
191
17329
191 6γ+36 log 2+29
where a3 = − 4096π
and
b
=
−
·
.
3
2
512
24576π 2
24π 2

Proof. (a) In the Maya particle-hole representation of a partition λ, the occupied sites are ai =
λi − i ∈ Z (i ≥ 1) and the empty sites are bj = j − 1 − λ′j ∈ Z (j ≥ 1). A cell (i, j) lies in λ if and
only if ai > bj , and its hook length is precisely h(i,j) = λi + λ′j − i − j + 1 = ai − bj . Consequently,
P
dh (λ) = a∈Z 1{a∈X(λ), a−h∈X(λ)}
. By the determinantal property of (4),
/
PPois(θ2 ) a ∈ X, a − h ∈
/ X = K(a, a) 1 − K(a − h, a − h) + K(a, a − h)2 ,


so Fb (h) (θ2 ) = Σ1 +Σ2 , where Σ1 := a∈Z K(a, a)(1−K(a−h, a−h)) and Σ2 := a∈Z K(a, a−h)2 .
To evaluate Σ2 , recall Graf’s addition theorem [15, §11.3], obtained directly from the LauP
−1
a
rent generating function eθ(z−z ) =
a∈Z Ja (2θ)z on |z| = 1 by expanding the product
iϕ
iϕ
−1
−1
iϕ
−iϕ
−1
eθ(ze −(ze ) ) e−θ(z−z ) = eθ(e −1)z+θ(1−e )z : for every r ∈ Z and ϕ ∈ [0, 2π],
P

gr (ϕ) :=

X

P

r

Ja (2θ)Ja−r (2θ) eiaϕ = ieiϕ/2 Jr 4θ sin ϕ2 .

(8)


a∈Z

From (4), K(a, a − h) = hθ (Ja Ja−h+1 − Ja+1 Ja−h ), whose Fourier series is
X

K(a, a − h) eiaϕ =

a∈Z


h−1 

θ
θ
Jh−1 (u) + Jh+1 (u)
gh−1 (ϕ) − e−iϕ gh+1 (ϕ) = ieiϕ/2
h
h

with u := 4θ sin(ϕ/2). Applying the Bessel recurrence Jh−1 (u) + Jh+1 (u) = 2h
u Jh (u) cancels
iϕ/2
h−1
both θ and h, yielding (ie
) Jh (u)/(2 sin(ϕ/2)). By Parseval’s identity and evenness of the
integrand on [−π, π],
Z
1 π Jh (4θ sin ϕ2 )2
Σ2 =
dϕ.
π 0 4 sin2 (ϕ/2)
∞
2
2
To evaluate Σ1 , note that K(a, a) = ∞
k=1 Ja+k (2θ) and 1−K(a−h, a−h) =
ℓ=0 Ja−h−ℓ (2θ)
P
2
(since
= 1). Setting r = k + ℓ + h ≥ h + 1 (which occurs for exactly
m∈Z Jm (2θ)
P∞
r − h pairs (k, ℓ) ∈ Z≥1 × Z≥0 ) and shifting a gives Σ1 =
r=h+1 (r − h)cr , where cr :=
P
2J
2 . By (8) at r = 0, the Fourier series of {J (2θ)2 } is J (4θ sin ϕ ),
J
(2θ)
(2θ)
m−r
m
0
m∈Z m
2
R
so by convolution cr = π1 0π J0 (4θ sin ϕ2 )2 cos(rϕ) dϕ with rapid super-exponential decay
in r. Define f (ϕ) := 1 − J0 (4θ sin ϕ2 )2 , which is C ∞ , even, 2π-periodic, and vanishes as
O(ϕ2 ) at
ϕ = 0, so F (ϕ) := f (ϕ)/(4 sin2 (ϕ/2)) is smooth on [0, 2π] with Fourier coefficients
R
Fbr = π1 0π F (ϕ) cos(rϕ) dϕ. Since 4 sin2 (ϕ/2) = 2 − 2 cos ϕ, the discrete second difference of Fbr
satisfies −Fbr−1 + 2Fbr − Fbr+1 = −cr for all r ≥ 1. Because Fbr → 0 faster than any power of r,
P
telescoping twice gives Fbh = ∞
r=h+1 (r − h)cr = Σ1 . Summing Σ1 + Σ2 proves (5).
(b) Recall Watson’s Bessel-square series [15, §5.41]:

P

P

∞
X
√
Jk (2 y)2 =
(−1)m−k
m=k

(2m)!
ym.
(m − k)!(m + k)!(m!)2

Substituting y = 4x sin2 (ϕ/2) (x = θ2 ) into (5) and integrating termwise over ϕ ∈ [0, π] using
the elementary Wallis–binomial integrals
1
π
1
π

Z π
0

Z π
0

2m − 2
,
m−1
!

m−1

4

sin

2m−2

(ϕ/2) cos(hϕ) dϕ = (−1)

2m−2

(ϕ/2) dϕ =

2m − 2
m−1−h

!

4

m−1

sin

h

5


(with

2m−2 
m b (h) (x) = 0 for 1 ≤ m < h, while for m ≥ h,
m−1−h = 0 for h > m − 1) shows that [x ]F

(2m)!
2m − 2
(2m)! 2m − 2
+ (−1)m−1+h
2
(m − h)!(m + h)!(m!)
(m!)4 m − 1 − h
m−1
!

[x ]Fb (h) (x) = (−1)m−h
m

!

(m − h)(m + h)
(2m)!(2m − 2)!
1−
= (−1)
2
2
(m − h)!(m + h)!(m!) ((m − 1)!)
m2
h2 (m + 1)!
= (−1)m−h
Cm−1 Cm
m! m(m − h)!(m + h)!


m−h


using m2 − (m − h)(m + h) = h2 (Lean 4 Theorem 19; also valid at m = h where the second
term vanishes and 1 − 0 = h2 /m2 ). Multiplying Fb (h) (x) by ex and extracting [xn /n!] yields (2).
P
n Cm−1 Cm
(c) For h = 1, (2) simplifies to Fn = nm=1 (−1)m−1 m
. Substituting the Wigner
m!
p
R
4 k
1
semicircle moment formula Ck = 2π 0 x (4 − x)/x dx for both Cm−1 and Cm , setting t = uv ∈
P
n tm
[0, 16], and summing nm=1 (−1)m−1 m
m! = 1 − Ln (t) gives (6). By Fubini’s theorem and the
Beta integral

√
R 4 a−1
1/2 du = 4a+1/2 Γ(a) π/2 ,
u
(4
−
u)
0
Γ(a+3/2)

1
MF (s) = 2
4π

Z 4

s−3/2

u
0

(4 − u)

1/2

 Z 4

v

du
0

s−1/2

(4 − v)

1/2


dv =

16s Γ(s − 12 )Γ(s + 12 )
.
4π Γ(s + 1)Γ(s + 2)

m3 (m+1)
m=1 TF (n, m) and GF (n, m) := + n+4 TF (n +
reduces LF [TF ](n, m) =
4, m), the ratio TF (n + 4, m + 1)/TF (n + 4, m) = − 4(n+4−m)(2m−1)(2m+1)
(m+1)3 (m+2)

For the order-4 recurrence, writing Fn =

Pn

GF (n, m+1)−GF (n, m) upon multiplying by (n+1)(n+2)(n+3)(n+4)/TF (n+4, m) to an exact
bivariate identity over Z[n, m] proved universally for all n, m ∈ Z in Lean 4 Theorem 33 (and
symbolically in Python Module M3). Summing over m = 1, . . . , n + 4 telescopes to −GF (n, 1) =
13 ·2
− n+4
(n + 4) = −2.
1 R c+i∞ −s−1
For the asymptotics (7), Mellin inversion wF (t) = 2πi
MF (s) ds (c > 12 ) shifts
c−i∞ t
the contour across the simple pole at s = 12 (residue 3π8 2 t−3/2 ) and the double poles at s = − 12
2

1
(16/t)ε (1 + ε + O(ε2 )) Γ( 1Γ(1+ε)
· π has
and s = − 32 . At s = − 21 + ε, t−s−1 MF (s) = − 8π2 √
+ε)Γ( 3 +ε) 2
t ε2
2

2

logarithmic derivative (4 log 2 − log t) + 1 + (2ψ(1) − ψ( 12 ) − ψ( 23 )) = 8 log 2 − 1 − log t at ε = 0.
− 1 +ε

2

Γ(1+ε)
2
At s = − 23 + ε, Γ(−2 + ε)Γ(−1 + ε)/(Γ(− 12 + ε)Γ( 12 + ε)) = ε2 (ε−1)
yields residue
2 (ε−2)
Γ( 1 +ε)2
√

2

t
(8 log 2 + 12 − log t). Because the next pole lies at s = − 25 , contour shifting yields
1024π 2

8
log t − 8 log 2 + 1
√
wF (t) = 2 3/2 +
+
3π t
8π 2 t

√


t (8 log 2 + 12 − log t)
+ O t3/2 log(1/t)
2
1024π

(t → 0+ ),

(9)
1
1 Γ(−1/2)Γ(1/2)
=
−
.
At
the
upper
together with the Hadamard-finite-part constant MF (0) = 4π
2
Γ(1)Γ(2)
endpoint t = 16 − y (y → 0+ ), substituting u = 4 − s (s ∈ [0, y/4]) into (6) gives 4 − t/u =
(y − 4s)/(4 − s) = y−4s
4 (1 + O(y)), hence
1
wF (16 − y) = 2
4π · 64

s(y − 4s)
y2
ds (1 + O(y)) =
+ O(y 3 ).
2
32768π

Z y/4 p
0

(10)

Applying Lemma 2.2 below (with its 3-term Volterra expansion
and O(n−9/4 ) remainder) to (6)
√
√
−3/2
t/2
with (9)–(10): (i) the t
piece against 1 − e J0 (2 νt) (ν = n + 21 ) contributes 3π8 2 (4 ν −
1
32 √
√
+ 32ν13/2 + O(n−5/2 )) = 3π
n + 3π24√n + 12π21n3/2 + O(n−5/2 ); (ii) the finite-part constant
2
2 ν
√
R
is MF (0) = − 21 ; (iii) differentiating Weber’s integral 0∞ ta+β J0 (2 νt) dt = ν −a−β−1 Γ(a + β +
√
R
1)/Γ(−β − a) at a = 0 gives 0∞ t−1/2 log t J0 (2 νt) dt = (− log ν − 2γ − 4 log 2)ν −1/2 (β = − 12 )
√
R
and 0∞ t1/2 log t J0 (2 νt) dt = 14 (log ν+2γ+4 log 2−4)ν −3/2 (β = + 21 ). Integrating the t−1/2 and
√
√
√ log 2−1
t1/2 terms of (9) against −et/2 J0 (2 νt) = −(1 + 2t + O(t2 ))J0 (2 νt) produces log n+2γ+12
8π 2 n
6


√ log 2+29 , since 4 · 8 − 3 = 29, Lean 4 Theorem 42)
(which combines with 3π24√n to give 3 log n+6γ+36
24π 2 n

together with the exact n−3/2 sum
1
− log n − 2γ − 12 log 2 + 3 − log n − 2γ − 12 log 2 + 5
+
+
12π 2
32π 2
64π 2
log n + 2γ + 12 log 2 − 72
+
= a3 log n + b3 ,
4096π 2
matching the recurrence LF [F smooth ](n) = −2 identically; (iv) by Lemma 2.2(a), the O(t3/2 log(1/t))
tail of (9) and the Volterra iterates u1 , u2 , u3 contribute O(n−5/2 log n), while R4 (n, t) contributes
1
O(n−9/4 ); and (v) Lemma 2.2(b) at α = 2 with c2 = 32768π
gives the exact leading oscillation

√


√
e8 cos 8 n + π4
π
e8 · 43 · Γ(3)
−9/4
cos 8 n +
+ O(n−9/4 ).
+ O(n
)=−
− √
4
2 π · 32768π n7/4
512 π 3/2 n7/4

2.2

Unified Laguerre-integral asymptotics engine

To make every analytic proof in Sections 2–4 transparent and refereeable line by line, we isolate
the exact Bessel–Volterra and Fejér–Szegő estimates on Ln (t) into one self-contained lemma.
1
Lemma 2.2
√ (Unified Bessel–Volterra and Fejér–Szegő Laguerre-integral engine). Set ν := n + 2
and x := 2 νt for n ≥ 1 and t ∈ [0, 16].

(a) (3-term Bessel–Volterra expansion with explicit et/2 factor, O(n−9/4 ) Grönwall remainder,
and Bessel-IBP reduction.) Uniformly for t ∈ [0, 2],


Ln (t) = et/2 J0 (x) +

u2 (x)
u3 (x)
u1 (x)
+
+
+ R4 (n, t) ,
2
4
16ν
256ν
4096ν 6


2

4

2

(11)
4

2

−168)
+14)
where u1 (x) = 61 (x3 J1 (x) − x2 J2 (x)), u2 (x) = x (−5x +63x
J0 (x) + x(x −7x
J1 (x),
360
15
and

x2 (329x6 − 7977x4 + 66960x2 − 178560)
J0 (x)
45360
x(35x8 − 2071x6 + 30834x4 − 178560x2 + 357120)
−
J1 (x),
45360

u3 (x) = −

and there exists an absolute constant C > 0 such that
R4 (n, t) ≤ C t23/4 ν −9/4

(∀n ≥ 1, t ∈ [0, 2]).

(12)

Furthermore, for any h ∈ C ∞ ([0, 2]) vanishing to infinite order at t = 2:
√
R
(i) 02 tp h(t)J0 (2 νt) dt = OK (n−K ) for every integer p ≥ 0 and every K > 0;
(ii) for γ ∈ {− 32 , − 21 , 12 } (including an optional log t factor when γ ≥ − 21 ) and k ∈ {1, 2, 3},
√
R2 γ
2 −k dt = O(n−5/2 log n);
0 t h(t) uk (2 νt)(16ν )
√
R
(iii) for γ = −1 and k ∈ {1, 2, 3}, 02 t−1 h(t) uk (2 νt)(16ν 2 )−k dt = O(n−2k ); and
(iv)

R2 γ

R
′ −9/4 2 tγ+23/4 dt = O(n−9/4 ) for every γ ≥ − 3 .
0 t |h(t)| |R4 (n, t)| dt ≤ C ν
0
2

(b) (Endpoint phase-coordinate and Abel-regularization oscillation formula.) Let α > −1, let
χ ∈ C ∞ ([0, 16]) vanish on [0, 1] and equal 1 on [2, 16], and suppose w(t) = (16 − t)α Φ(t)
on [1, 16] with Φ ∈ C ∞ ([1, 16]) (extended smoothly across t = 16). Then as n → ∞,
−

Z 16
1

√
e8 4α+1 Γ(α + 1) Φ(16)
π (α + 1)π
√ α/2+3/4
χ(t) w(t) Ln (t) dt = −
cos 8 n − −
4
2
2 πn


+ Oα,Φ n−α/2−5/4 . (13)
7


Proof. (a) Set y(t) := e−t/2 Ln (t). The Laguerre differential equation tL′′n + (1 − t)L′n + nLn √
=0
transforms into ty ′′ + y ′ + νy = 4t y with y(0) = 1, y ′ (0) = −ν. Changing variables to x = 2 νt
yields
d2 y
1 dy
dy
x2
+
y,
y(0) = 1,
+
y
=
(0) = 0.
2
2
dx
x dx
16ν
dx
2
By variation of parameters using the Wronskian J0 (s)Y0′ (s) − Y0 (s)J0′ (s) = πs
[13, §8.64], y
satisfies the exact Volterra integral equation

1
y(x) = J0 (x) +
16ν 2

Z x
0

K0 (x, s) s2 y(s) ds,

K0 (x, s) :=


π
s Y0 (x)J0 (s) − J0 (x)Y0 (s) . (14)
2

Because |J0 (u)| ≤ CJ (1 + u)−1/2 for all u ≥ 0 and |Y0 (u)| ≤ CY (1 + | log u|)(1 + u)−1/2 for u > 0
while Y0 (x)J0 (s) − J0 (x)Y0 (s) = O(log(x/s)) for 0 < s ≤ x ≤ 1, the kernel satisfies the uniform
bound
s (1 + | log(x/s)|)
|K0 (x, s)| ≤ C0
(0 < s ≤ x).
(15)
(1 + x)1/2 (1 + s)1/2
Direct differentiation using J0′ = −J1 , (xJ1 )′ = xJ0 , and J2 = x2 J1 − J0 verifies u′′1 + x1 u′1 + u1 =
x2 J0 , u′′2 + x1 u′2 + u2 = x2 u1 , and u′′3 + x1 u′3 + u3 = x2 u2 with uk (0) = u′k (0) = 0 (k = 1, 2, 3; indeed
u (x) = O(x12 ) as x → 0); hence u1 = V[J0 ], u2 = V[u1 ], and u3 = V[u2 ], where (Vf )(x) :=
R 3x
u1
u2
u3
2
0 K0 (x, s)s f (s) ds. Iterating (14) three times yields y = J0 + 16ν 2 + 256ν 4 + 4096ν 6 + R4 , where
R4 satisfies
1
1
R4 (x) =
(Vu3 )(x) +
(VR4 )(x).
2
4
(16ν )
16ν 2
√
√
On t ∈ [0, 2], we have x = 2 νt ≤ 2 2ν, and since |u3 (s)| ≤ C3 s9 (1 + s)−1/2 for all s ≥ 0,
applying (15) yields
1
C4
x12
(Vu
)(x)
≤
·
≤ C5 t23/4 ν −9/4
(t ∈ [0, 2]).
3
(16ν 2 )4
ν 8 (1 + x)1/2
√
Setting M (x) := sup0≤s≤x s−23/2 |R4 (s)| (for x ≤ 2 2ν), noting that (s/x)23/2 (1 + | log(x/s)|) ≤
C ′ uniformly for 0 < s ≤ x so the logarithmic factor in (15) is absorbed into the constant, and
√
1 R x s3
3
2
−1/2 ) = O(1)
applying Grönwall’s inequality on [0, 2 2ν] (using 16ν
2 0 1+s ds = O(x /ν ) = O(ν
on t ∈ [0, 2]) yields |R4 (n, t)| ≤ Ct23/4 ν −9/4 uniformly for t ∈ [0, 2], proving (11)–(12) and (iv).
For (i)–(iii), observe the Bessel derivative identities
√
√ 
d √
J0 (2 νt) = ν −1/2
t J1 (2 νt) ,
dt

√ d
√
√ 
J1 (2 νt) = −ν −1/2 t
J0 (2 νt) .
dt

For any f ∈ C ∞ ([0, 2]) vanishing√to infinite
order at t = 2, two
√
√ integrations by parts give zero
boundary
terms
at
t
=
0
(since
tJ
(2
νt)
=
O(t)
and
tJ
(2
νt) = O(t) as t → 0) and yield
1
0
√
√
R2
R2
−1
′
′
(i). For (ii) and (iii),
0 f (t)J0 (2 νt) dt = −ν
0 (tf (t)) J0 (2 νt) dt; iterating K times proves
√
uk (x)
j−2k
j
every monomial of (16ν 2 )k (k ∈ {1, 2, 3}) has the form c ν
t J0 (2 νt) (1 ≤ j ≤ k + 1) or
√
j+1/2−2k
j+1/2
γ
cν
t
J1 (2 νt)
√ (0 ≤ j ≤ k + 1). Multiplying by t h(t) and integrating by parts in
t (or changing to x = 2 νt after Taylor-expanding h(t) at t = 0, where the smooth remainder
vanishes to arbitrary order at t = 0 and integrates by (i) to OK (n−K )) yields order ν −γ−1−2k
(with an extra log n factor if log t is present): for γ ∈ {− 21 , 12 } this is O(n−1/2−2k log n) ⊂
O(n−5/2 log n); for γ = − 32 and k ≥ 2 this is O(n1/2−2k ) ⊂ O(n−7/2 ); for γ = − 32 and k = 1,
√
√
√
(2 νt)
1 d
the exact identity t−3/2 u116ν
= 12ν
by parts on [0, 2]
2
dt [ t J2 (2 νt)] allows direct integration
√
√
1 R2 ′
(with vanishing boundary terms at t = 0 and t = 2) to give − 12ν 0 h (t) t J2 (2 νt) dt =
√
√
√
√

1 R2 ′
− 12ν
h (t) ν −1/2 J1 (2 νt) − t J0 (2 νt) dt = O(ν −1 · ν −3/2 ) = O(n−5/2 ) (using J1 (2 νt) =
0√
√
d
−ν −1/2 t dt
J0 (2 νt) once more on the first term); and for γ = −1, every J0 monomial has
8


√
tj−1 with j − 1 ≥ 0 (giving OK (n−K ) by (i)), while the j = 0 term t−1/2 J1 (2 νt) contributes
O(ν 1/2−2k · ν −1/2 ) = O(n−2k ), proving (ii) and (iii).
(b) On t ∈ [1, 16], Fejér–Szegő’s uniform multi-term expansion [13, Thm. 8.22.1, Eq. (8.22.2)]
holds with M ≥ ⌈α + 2⌉ smooth terms ak (t) ∈ C ∞ ([1, 16]):
"

√
et/2
π
Ln (t) = √ 1/4 1/4 cos 2 nt −
4
πt n


M
X
ak (t)

 √

π kπ
+
cos 2 nt − −
k/2
4
2
n
k=1

#


+ OM n−(2M +3)/4 .

(16)
Fix a smooth cutoff η ∈ C ∞ ([1, 16]) with η ≡ 1 on [1, 15]
and
η
≡
0
on
[15.5,
16].
On
the
√
∞
′
−1/2
interior support of χη ∈ Cc ((1, 15.5)), the phase ψ(t) = 2 t has ψ (t) =
t
≥ 1/4 bounded
√
√
d 2i nt
away from 0, so repeated integration by parts against (i nψ ′ (t))−1 dt
bounds the interior
e
contribution by OK (n−K ) for every K > 0.
On the endpoint region t = 16−y (y ∈ [0, 1]), where ρend (y) := χ(16−y)(1−η(16−y)) equals
1 on [0, 0.5] and vanishes to infinite order at y = 1, introduce the exact phase diffeomorphism
√
p
u := 8 − 2 16 − y ∈ [0, u0 ]
(u0 := 8 − 2 15),
√
√
√
whose inverse is y(u) = 4u − 41 u2 with dy = (4 − 12 u) du and 2 nt = 8 n − n u identically.
The leading cosine term of (16) transforms into
−

1

n

√


Re ei(8 n−π/4)
1/4

Z u0
0

√


uα Ψ(u) e−i n u du ,

where√ρ(u) := ρend (y(u)) ∈ C ∞ ([0, ∞)) (extended by 0 on [u0 , ∞)) equals 1 on [0, u1 ] (u1 :=
8 − 2 15.5 > 0) and vanishes to infinite order at u0 , and Ψ(u) := ρ(u)Ψraw (u) with
e(16−y(u))/2
Ψraw (u) := √
Φ(16 − y(u))
π (16 − y(u))1/4


u
4−
4

α 

u
4−
,
2


Ψ(0) =

e8 4α+1 Φ(16)
√
.
2 π

e
e ∈ C ∞ ([0, u0 ]) vanishing to infinite order at u0 . By Abel
Write Ψ(u) = Ψ(0)ρ(u) + u Ψ(u)
with Ψ
regularization,
Z u0

α

√
−i n u

u ρ(u)e

du = lim

ε→0+

0

Z ∞

√
α −(ε+i n)u

u e

du −

Z ∞
u1

0

u (1 − ρ(u))e
α

√
−(ε+i n)u


du .

√
The first integral equals Γ(α + 1)(ε + i n)−(α+1) → Γ(α + 1) n−(α+1)/2 e−i(α+1)π/2 . In the second
integral, 1−ρ vanishes to infinite order
√ at u1 and equals 1 on [u0 , ∞), so K > α+2 integrations by
√
d −(ε+i n)u
parts against −(ε + i n)−1 du
e
yield zero boundary terms and an integrand dominated
α−K
1
uniformly in ε > 0 by CK u
∈ L ([u1 , ∞)), contributing OK (n−K/2 ). Applying the exact
α+1
e
same decomposition to u
Ψ(u)
bounds its integral by O(n−(α+2)/2 ) (and hence O(n−α/2−5/4 )
after multiplying by n−1/4 ), and each higher Fejér term ak (t)n−k/2 (k ≥ 1) gains at least n−1/2
to give O(n−α/2−5/4 ). Taking the real part establishes (13).

2.3

Exact Lagrange divided-difference evaluation of the resolvent

Lemma 2.3 (Symmetric divided-difference identity on squares). For every integer m ≥ 1 and
every z ∈ C \ {12 , 22 , . . . , m2 },
m
X

(−1)m−h

h=1

m
h2
1
(−1)m−1 Y
1
=
.
2
2
(m − h)!(m + h)! h − z
2 (m!) j=1 1 − z/j 2

(17)

Proof. For z ∈
/ {0, 12 , . . . , m2 }, the k-th divided difference of gz (x) := (x − z)−1 on xh := h2
Q
(0 ≤ h ≤ m) satisfies gz [x0 , . . . , xk ] = (−1)k / kj=0 (xj − z) by induction on k, since (x0 −
z) − (xk − z) = −(xk − x0 ) (Lean 4 Theorem 20). Equating this with the Lagrange form
9


gz [02 , . . . , m2 ] =

2
−1 Q
2
2 −1 and using Qm (0 − j 2 ) = (−1)m (m!)2 and
h=0 (h − z)
j̸=h (h − j )
j=1
Q
(m−h)!(m+h)!
2
2
m−h
(1 ≤ h ≤ m) yields
j̸=h (h − j ) = (−1)
2

Pm

m
X
(−1)m−h
(−1)m
(−1)m
+
2
.
=
(−z) j=1 (j 2 − z)
(−z)(m!)2
(m − h)!(m + h)!(h2 − z)
h=1

Qm

Multiplying by z/2, using z/(h2 − z) = h2 /(h2 − z) − 1, and cancelling the −1 contribution via
Pm
(−1)m−1
2
m−h
yields (17) for z ̸= 0, and at z = 0 by continuity.
h=1 (−1)
(m−h)!(m+h)! = (m!)2
Theorem 2.4 (Universal Plancherel hook-length resolvent and negative even moments). Let
n ≥ 1 and define Λm−1 := 21 (m + 1)Cm−1 Cm = (2m−2)!(2m)!
(m ≥ 1).
2(m−1)!(m!)3
(a) For every z ∈ C \ {12 , 22 , . . . , n2 },




n
m
X
Y
1 
1
m−1 n Λm−1
=
(−1)
.

2
m m! m j=1 1 − z/j 2
h□ − z
(2)
m=1

!

 X
Rn (z) := E

(18)

□∈λn

(r)

(b) For every integer r ≥ 0, Wn := E[
Wn(r) =

n
X

(2)

□∈λn

h□

] satisfies

1 1
1
n (m + 1) Cm−1 Cm
hr 2 , 2 , . . . , 2 ,
2 m! m
1 2
m
m
!

(−1)

m−1

m=1

where hr (x1 , . . . , xm ) :=

−(2r+2)

P


(19)

1≤i1 ≤···≤ir ≤m xi1 · · · xir (h0 ≡ 1).

P

(h)

Proof. Substituting Theorem 2.1(b) into Rn (z) = nh=1 Fn /(h2 − z), exchanging the finite
sums, and applying Lemma 2.3 gives (18). Expanding both sides of (18) in powers of z for
|z| < 1 gives (19).
P

2.4

The inverse-square bridge at z = 0

Theorem 2.5 (Exact inverse-square bridge, order-5 recurrence, ten-digit constant CW , and
P
(0)
half-amplitude oscillation of Wn ). Let Wn := Wn = Rn (0) = E[ □∈λ(2) h−2
□ ] (n ≥ 1, W0 :=
n
F0 := 0).
(a) (Exact finite-sum bridge and Laguerre integral.) For every n ≥ 1,
n
1
1X
Fk
Wn = Fn +
=
2
2 k=1 k

Z 16
0

1−Ln (t) wW (t) dt,


1
1
wW (t) := wF (t)+
2
2t

t

wF (s) ds,
(20)

equivalently 2n(Wn − Wn−1 ) = (n + 1)Fn − nFn−1 .
(b) (Exact order-5 recurrence.) For every n ≥ 1, LW [W ](n) :=

Z 16

j=0 wj (n)Wn+j = 1, where

P5

w0 (n) = −n4 − 10n3 − 35n2 − 50n − 24,
w1 (n) = 5n4 + 44n3 + 121n2 + 94n − 24,
w2 (n) = −10n4 − 92n3 − 255n2 − 131n + 228,
w3 (n) = 10n4 + 112n3 + 437n2 + 668n + 288,
w4 (n) = −5n4 − 74n3 − 418n2 − 1081n − 1093,
w5 (n) = n4 + 20n3 + 150n2 + 500n + 625 = (n + 5)4 ,
with 5j=0 wj (n) ≡ 0, certified universally over Z[n, m] both by operator factorization from
m5
LF and by the 1-term monomial Zeilberger certificate GW (n, m) := − n+5
TW (n + 5, m).
P

10


(c) (Explicit smooth expansion, high-precision constant CW , and half-amplitude oscillation.)
Define explicitly the smooth expansion through O(n−2 ),
Wnsmooth :=

cW,−1/2 1 dW,1 log n + dW,0
1
1
16 √
log n
√ + √
n− log n+CW −
+
− +
, (21)
2
2
π
4
16π n
n
8n
48n2
n3/2

log 2
6γ+36 log 2+29
32
1
where cW,−1/2 = A4 −2a1 − 12 b1 = 29−2γ−12
(with A = 3π
),
2 , a1 = 8π 2 , b1 =
16π 2
24π 2
577
1
1
2
A
119953A
577
,
d
=
b
+
b
−
a
−
=
−
c
,
and
dW,1 = 61 a3 + 14 a1 = 24576π
W,0
2
6 3
4 1
9 3
48
1572864
1536 W,−1/2

√
∞
32
k + 12
Fk − 3π
16  1  1 X
1 γ
2
≈ −0.7886078325
CW = − − + 2 ζ 2 +
4 4 3π
2 k=1
k

(22)

(numerically stable to ≤ 10−9 under 3-term Euler–Maclaurin acceleration at N = 20,000).
Then Wn − Wnsmooth has exact half-amplitude leading oscillation relative to Fn :

√

e8 cos 8 n + π4
smooth
Wn − Wn
=−
+ O n−9/4 .
(23)
3/2
7/4
1024 π n
n am
Proof. (a) From (19) (r = 0), Wn = 12 Fn + 12 nm=1 (−1)m−1 m
Cm−1 Cm /m!.
m with am :=P


k
n
n−1
=
The Pascal absorption identity m m = n m−1 (Lean 4 Theorem 22) implies nk=m k1 m

1 n
1
1 Pn
sums yields Wn = 2 Fn + 2 k=1 Fk /k. For the Laguerre integral, since
m m , so exchanging
R 16 m
R
Cm−1 Cm = 0 s wF (s) ds, writing sm /m = 0s tm−1 dt and applying Fubini’s theorem yields

R
R
Cm−1 Cm
= 016 tm 1t t16 wF (s) ds dt, establishing (20).
m
(b) Both proofs are completely mechanized universally in Lean 4: (i) summation by parts
P
with cj (n) := 5r=j wr (n) = (n + j)qj (n) and substitution of (20) yields the exact operator
factorization 2LW [W ](n) = (n + 4)LF [F ](n) − (n + 5)LF [F ](n + 1) = 2 (Lean 4 Theorem 39);
and (ii) the 1-term monomial Zeilberger identity LW [TW ](n, m) = GW (n, m + 1) − GW (n, m)
reduces to a degree-(9, 5) identity over Z[n, m] proved universally for all n, m ∈ Z in Lean 4
Theorem 34 (and symbolically in Python Module M3), telescoping to −GW (n, 1) = 1. In the
forward-difference basis (Lean 4 Theorem 40), LW = (n + 5)4 ∆5 + (26n3 + 332n2 + 1419n +
2032)∆4 + (16n3 + 265n2 + 1344n + 2166)∆3 + (48n2 + 387n + 784)∆2 + (12n + 49)∆, with indicial
polynomial 4θ(4θ2 − 1) and logarithmic action −4c = 1 =⇒ c = − 41 (Lean 4 Theorem 41).
√
32
(c) Substituting (7) into (20), write rk := Fk − 3π
k + 21 = (a1 log k + b1 )k −1/2 + (a3 log k +
2
√
P
b3 )k −3/2 + Fkosc . Applying Euler–Maclaurin summation to nk=1 k −1/2 = 2 n + ζ( 12 ) + 2√1 n −

P


P
1
1
1
−4 ), and the tails P
−p log k =
+ O(n−5/2 ), nk=1 k −1 = log n + γ + 2n
− 12n
2 + O(n
k>n k
24n3/2

log n
log
n
1
3
5
1−p −
−p−1 log n) (p ∈ { , }) produces the exact smooth coeffip−1 + (p−1)2 n
2np + O(n
2 2
1
1
1
smooth ](n) − 1 =
cients of (21)—including the harmonic term − 4 (− 12n2 ) = + 48n
2 so that LW [W
−5/2
O(n
log n) identically—together with the absolutely convergent representation (22). To eval-

uate CW to ten digits, we compute F1 , . . . , FN (N = 20,000) at 45-digit precision via the exact
recurrence LF [F ](n) = −2 and add the 3-term Euler–Maclaurin tail for (a1 log k + b1 )k −3/2 +
(a3 log k + b3 )k −5/2 (src/compute_cw_high_precision.py): the accelerated estimates stabilize
from −0.7886078456 (N = 1,000) through −0.78860783299 (N = 5,000) and −0.788607832488
(N = 10,000) to −0.788607832477 (N = 20,000), with a shift of 1.2 × 10−11 between N = 10,000
and N = 20,000 consistent with the O(N −5/2 log N + N −9/4 ) neglected tail scale, supporting
CW ≈ −0.7886078325 to empirical uncertainty ≤ 10−9 .
Finally, we verify (23) by two independent proofs: Route 1 (Self-contained Mellin–
y2
+ O(y 3 ), so the integral term in (20) satLaguerre). From (10), wF (16 − y) = 32768π
R
16
y2
1
1
3
3
isfies 2(16−y)
Applying
16−y wF (s) ds = O(y ), hence wW (16 − y) = 2 · 32768π + O(y ).
Lemma 2.2(b)√ at α = 2 immediately yields (23). Route 2 (Rigorous Abel summation by parts).
√
√
P
Let ek := ei(8 k+π/4) and S(M, N ) := N
k + 1 − k = 2√1 k − 8k13/2 + O(k −5/2 ),
k=M ek . Since
11


√

√

write dk := e8i( k+1− k) − 1 = √4ik + O(k −1 ). Writing ek =

ek+1 −ek
and summing by parts gives
dk

N
−1
X
eN +1
eM
1
1
S(M, N ) =
−
+
ek+1
−
,
dN
dM k=M
dk
dk+1


√
√
where |1/dk | ≤ C k and |1/dk − 1/dk+1 | ≤ C ′ k −1/2 , so |S(M, N )| ≤ C ′′ N uniformly for
P
P∞
−11/4 −
1 ≤ M ≤ N . Applying Abel summation by parts to the tail k=n+1 k −11/4 ek = ∞
k=n+1 k
√

P
P
(k + 1)−11/4 S(n + 1, k) bounds it by C ′′′ k>n k −15/4 · k = O(n−9/4 ). Thus 12 k>n Fkosc /k =
O(n−9/4 ), leaving solely 12 Fnosc as the leading oscillation of Wn − Wnsmooth .

3

√
All-r Catalan-Free Half-Integer Family, n-Extinction, and
Sharp Expansion Through O(n−7/4 ) Oscillations

Evaluating the universal resolvent (18) at any squared half-integer z = (r − 12 )2 (r ∈ Z≥1 ) cancels
every Catalan number and double factorial, yielding a purely rational Laguerre-type kernel with
√
exact n-extinction for all r ≥ 2 and a sharp asymptotic expansion all the way to the O(n−7/4 )
oscillation.
√
Theorem 3.1 (All-r Catalan-free family, n-extinction, odd-harmonic constants, sharp O(n−2 )
P
1
expansion, and indicial flip). Let r ≥ 1 and n ≥ 1 be integers, and let Hrodd := rk=1 2k−1
.
(a) (Exact Catalan-free formula, residues, and endpoint vanishing for all r ≥ 1.) For every
n ≥ 1,
Rn


2
r − 21


=

n
X

n 16m−1
Fr (m) =
m
m!
!

(−1)

m−1

m=1

Z 1
0

1 − Ln (16u) ϕr (u) du,


(24)

where the rational kernel Fr (m) contains no Catalan or factorial factors,
4
F1 (m) =
,
m(4m2 − 1)

r−1 4(2r − 1)

Fr (m) = (−1)

m

j=1 (2m − 2j − 1)

Qr−2

j=1 (2m + 2j − 1)

Qr

(r ≥ 2),
(25)

admits the simple partial-fraction decomposition
Fr (m) = −

r
X
4
4 δr,1
cr,j
+
+
,
m 2m − 1 j=1 2m + 2j − 1

(26)

with exact leading residues cr,1 = 4(2r − 1) (r ≥ 1) and cr,2 = − 23 (r − 1)r(2r − 1) (r ≥ 2),
and the corresponding Laguerre density




r
1
4 2 δr,1 1 X
ϕr (u) := − + 3/2 +
cr,j uj−3/2 
16
u
2 j=1
u

(27)

vanishes to second order at u = 1 for every r ≥ 1:
ϕr (1) = 0,

ϕ′r (1) = 0,

(b) (Sharp all-r asymptotic law with exact
Sr :=

√

ϕ′′r (1) = (−1)r−1

2r − 1
.
16

(28)

n-extinction and O(n−7/4 ) oscillation.) Define

r−1
X

2k
r
= Hrodd −
(2k
−
1)(2k
+
1)
2r
−1
k=1
12

(r ≥ 1, S1 = 0),

(29)


7
and set c3/2 (1) := 256
and c3/2 (r) := (2r−1)(144−r(r−1))
(r ≥ 2). Then for every fixed r ≥ 1,
12288
as n → ∞,

√
1
γ
8 δr,1 − (2r − 1)
1
√
= 2 δr,1 n − log n − − log 2 + Sr +
−
4
2
32 n
8n


8


√
c3/2 (r)
(2r − 1) e
π
√ 7/4 cos 8 n +
+ 3/2 + (−1)r
+ Or n−2 . (30)
4
n
2048 π n
√
Moreover, the n-extinction coincides with the exact Bufetov-density telescoping identity
Rn


r − 12

2 

∞
X

32h2
4
· 2
= 2 δr,1
2
2
(4h − 1)π 4h − (2r − 1)2
h=1

(∀r ≥ 1).

(31)

(c) (Order-4 recurrences, universal Zeilberger certificates, and indicial flip at r = 1, 2.) Let
T1/4 (n, m) and T9/4 (n, m) be the summands of (24) at r = 1, 2. Then for every n ≥ 1:
(1)
(1)
1
3
j=0 pj (n)Rn+j ( 4 ) = 4 with p0 (n) = 2n +
(1)
(1)
12n2 + 22n + 12, p1 (n) = −8n3 − 29n2 + 7n + 66, p2 (n) = 12n3 + 47n2 + 8n − 75,
(1)
(1)
p3 (n) = −8n3 − 55n2 − 141n − 147, p4 (n) = 2n3 + 25n2 + 104n + 144, certified
3
T1/4 (n + 4, m).
universally over Z[n, m] by G1/4 (n, m) := − m (2m+1)
n+4
P
(2)
(2)
• At r = 2 (z = 94 ), L9/4 [R( 94 )](n) := 4j=0 pj (n)Rn+j ( 49 ) = 4 with p0 (n) = −2n3 −
(2)
(2)
12n2 − 22n − 12, p1 (n) = 8n3 + 31n2 + 3n − 54, p2 (n) = −12n3 − 53n2 − 12n + 117,
(2)
(2)
p3 (n) = 8n3 + 61n2 + 151n + 125, p4 (n) = −2n3 − 27n2 − 120n − 176, certified
3
T9/4 (n + 4, m).
universally over Z[n, m] by G9/4 (n, m) := + m (2m+3)
n+4

• At r = 1 (z = 14 ), L1/4 [R( 14 )](n) :=

P4

(r)

• Both operators satisfy 4j=0 pj (n) ≡ 0, yielding the indicial-root flip 16θ(2θ − 1) = 0
(r = 1: θ ∈ {0, + 21 }) 7→ −16θ(2θ + 1) = 0 (r = 2: θ ∈ {0, − 12 }), while both map c log n
to −16c + O(n−1 ) = 4, forcing c = − 14 .
P

Proof. (a) Write a := 2r −1 ≥ 1. Using (2k)! = 2k k!(2k −1)!! (Lean 4 Theorem 17) gives Λm−1 =
Q
Qm
4m−1 (2m−3)!!(2m−1)!!
1
2
2
(Lean 4 Theorem 18), while m
j=1 (1−a /(4j )) = 4m (m!)2
j=1 (2j−a)(2j+a).
(m!)2
4
2
For r = 1 (a = 1), m
j=1 (2j − 1)(2j + 1) = (2m + 1)((2m − 1)!!) , leaving F1 (m) = m(4m2 −1) .
Qm
For r ≥ 2, both regimes m ≥ r − 1 and 1 ≤ m ≤ r − 2 satisfy j=1 (2j − a)(2j + a) =

Q

Q
(−1)r−1
(2m−3)!!
Qr−2
(2m − 1)!! rj=1 (2m + 2j − 1) identically, establishing (25).
2r−1
(2m−2j−1)
j=1

r−2

(2r−3)!!
For (26), Gr (m) := − 14 mFr (m) satisfies Gr (0) = (−1)r (2r − 1) (−1)(2r−1)!!
= 1, giving
1
residue −4 at m = 0. At m = − 2 (2m = −1, r ≥ 2),
r−1 4(2r − 1)

cr,1 = (−1)

j=1 (−2j − 2)

Qr−2

j=2 (2j − 2)

Qr

−1/2

= (−1)r 8(2r − 1)

(−2)r−2 (r − 1)!
= 4(2r − 1).
2r−1 (r − 1)!

At m = − 32 (2m = −3, r ≥ 2),
j=1 (−2j − 4)
Q
−3/2 (−2) rj=3 (2j − 4)
4(2r − 1) (−2)r−2 r!/2
2

Qr−2

r−1 4(2r − 1)

cr,2 = (−1)

= (−1)r−1

3

·

2r−2 (r − 2)!

= − (r − 1)r(2r − 1).
3

R 1 m−1
R
1 R 1 m−3/2
2
2
du = m
, 0u
du = 2m−1
, and 01 um+j−3/2 du = 2m+2j−1
converts (26)
0 u
R
1
1
m

Using

into 16 Fr (m) =

0 u

ϕr (u) du for all m ≥ 1, giving the integral in (24). Furthermore, because
13


ϕr ∈ C ∞ ((0, 1]) satisfies
gives as m → ∞:

R1 m
1
m
0 u ϕr (u) du = 16 Fr (m), integrating by parts three times against u

ϕr (1)
ϕ′r (1)
ϕ′′r (1)
1
Fr (m) =
−
+
+ Or (m−4 ).
16
m + 1 (m + 1)(m + 2) (m + 1)(m + 2)(m + 3)
r−1

1
Comparing directly with (25), which obeys 16
+ Or (m−4 ) as m → ∞,
Fr (m) = (−1)16 m(2r−1)
3
uniquely forces (28): ϕr (1) = 0, ϕ′r (1) = 0, and ϕ′′r (1) = (−1)r−1 2r−1
16 for every r ≥ 1.
P
mcr,j
(b) Differentiating Gr (m) = 1 − 14 rj=1 2m+2j−1
(r ≥ 2) at m = 0 and equating with the
logarithmic derivative of (25) gives





r
r
X
X
1 X
r
cr,j
1
1 r−2
2
2 
= Hrodd −
= − G′r (0) = − 
−
= Sr
16 j=1 2j − 1
4
4 j=1 −2j − 1 j=1 2j − 1
2r − 1
r−1
2k
odd − r
(the identity Sr = k=1
2r−1 is proved universally for all r ≥ 1 in Lean 4
(2k−1)(2k+1) = Hr
Theorem 30).
R
Now rewrite (24) in t = 16u ∈ [0, 16] as Rn ((r − 21 )2 ) = 016 (1 − Ln (t))wR,r (t) dt, where
1
wR,r (t) := 16
ϕr (t/16). Introduce a smooth partition of unity χ ∈ C ∞ ([0, 16]) with χ ≡ 1 on

P

(r)

(r)

[0, 1] and χ ≡ 0 on [2, 16], splitting the integral into Iorig (n) + Iosc (n).
(r)

Upper/oscillatory part Iosc (n) (t ∈ [1, 16]). By (28), near t = 16 − y (u = 1 − y/16) we have
wR,r (16 − y) =

1 ϕ′′r (1) y
·
16
2
16


2

+ Or (y 3 ) = (−1)r−1

2r − 1 2
y + Or (y 3 ).
131072

2r−1
gives
Applying Lemma 2.2(b) at α = 2 with Φ(16) = (−1)r−1 131072

−

Z 16
1

√
(2r − 1) e8 · 64 · 2
π
(1 − χ(t))wR,r (t)Ln (t) dt = (−1)r √
n+
+ Or (n−9/4 )
cos
8
4
2 π · 131072 n7/4


√
(2r − 1) e8
π
√ 7/4 cos 8 n +
+ Or (n−9/4 ).
= (−1)r
4
2048 π n


(r)

Origin part Iorig (n) (t ∈ [0, 2]). Substitute Lemma 2.2(a) (Ln (t) = et/2 [J0 (x)+u1 (x)/(16ν 2 )+
√
u2 (x)/(256ν 4 ) + u3 (x)/(4096ν 6 ) + R4 (n, t)], x = 2 νt, ν = n + 12 ). By Lemma 2.2(a)(ii)–(iv),
the Volterra iterates u1 , u2 , u3 contribute Or (n−2 ) (from the t−1 weightR at k = 1) and Or (n−5/2 )
(from all half-integer weights), while the remainder R4 (n, t) contributes 02 |wR,r (t)| |R4 (n, t)| dt ≤
R
Cr ν −9/4 02 t17/4 dt = Or (n−9/4 ) ⊂ Or (n−2 ). Expanding et/2 = 1 + 2t +O(t2 ) against each singular
power of wR,r (t):
1
• From − 4t
(1 − et/2 J0 (x)): using 01 1−Jt0 (x) dt = log ν + 2γ + O(n−2 ) (after smooth cutR
1
1
off cancellation with 116 (1 − χ(t))(− 4t
)dt) and log(n + 21 ) = log n + 2n
+ O(n−2 ), plus
R ∞ 1−et/2
χ(t)J0 (x) dt = O(n−2 ) (smooth integrand vanishing at t = 2, integrated by parts
0
t
twice), we obtain
1
γ
1
− log n − − log 2 −
+ O(n−2 ),
4
2
8n
1
which produces the universal r-independent term − 8n
!
√
R
cr,1 −1/2
• From the j = 1 term 128
t
(c = 4(2r − 1)): using 0∞ t−1/2 J0 (2 νt) dt = ν −1/2 and
√
R ∞r,11/2
R
the Abel-regularized integral 0 t J0 (2 νt) dt = − 41 ν −3/2 (since 0∞ e−εx x2 J0 (x) dx =
d2
(1 + ε2 )−1/2 |ε=0 = −1),
dε2

R

−

cr,1
128

Z 2
0

cr,1 −1/2 1 −3/2
ν
− ν
+ Or (n−2 )
128
8
2r − 1
3 cr,1
=− √ +
+ Or (n−2 ),
32 n
1024 n3/2

χ(t)t−1/2 et/2 J0 (x) dt = −

using ν −1/2 = n−1/2 − 41 n−3/2 + O(n−5/2 ).
14


c

r,2 1/2
• From the j = 2 term 2048
t
(r ≥ 2, cr,2 = − 23 (r − 1)r(2r − 1)):

−

cr,2
2048

Z 2
0

χ(t)t1/2 et/2 J0 (x) dt = +

cr,2
+ Or (n−2 ).
8192 n3/2
3c

c

r,1
r,2
Combining j = 1 and j = 2 for r ≥ 2 gives c3/2 (r) = 1024
+ 8192
= (2r−1)(144−r(r−1))
12288
(Lean 4 Theorem 31). Every j ≥ 3 term carries tj−3/2 ≥ t3/2 and integrates by parts to
Or (n−5/2 ) ⊂ Or (n−2 ).
√
√
• For r = 1, the additional 12 t−3/2 term in wR,1 (t) yields 2 ν− 4√1 ν − 32ν13/2 +· · · = 2 n+ 4√1 n +

R
t/2
t/2
1
1 1/2
+O(n−2 ) after adding 02 χ(t) 1−e
J (x) dt (with 1−e
= − 41 t−1/2 − 16
t +O(t3/2 )),
64n3/2
2t3/2 0
2t3/2
√
which combines with j = 1 (− 321√n + 256n3 3/2 ) to give 2 n + 327√n + 256n7 3/2 + O(n−2 ),

matching the exact formal smooth series of L1/4 (verified in Python Module M3)!
(r)

(r)

Combining Iorig (n) and Iosc (n) (cancelling χ identically to leave the constant term Sr ) es2

2

(a −1)
tablishes (30). The Bufetov-density telescoping identity (31) follows from (4h24h
=
−1)(4h2 −a2 )

P
a2
1
− 4h21−1 (Lean 4 Theorem 27) and ∞
h=1 4h2 −a2
4h2 −a2
P
2
8h
16
h≥1 (4h2 −1)2 = 2 at r = 1).
π2

= 2a12 for odd a = 2r − 1 ≥ 3 (and

(c) Multiplying the Zeilberger equations by (n + 1)(n + 2)(n + 3)(n + 4)/T (n + 4, m) yields
exact bivariate polynomial identities over Z[n, m] proved universally for all n, m ∈ Z via dense
polynomial reflection in Lean 4 Theorems 35–36 (and symbolically in Python Module M3),
telescoping to −G1/4 (n, 1) = 4 and −G9/4 (n, 1) = 4. The forward-difference basis expansions
and indicial-root flip are certified universally over Z in Lean 4 Theorems 40–41.
Proposition 3.2 (General-r holonomic structure). For every fixed integer r ≥ 1, the sequence
R
n 7→ Rn ((r − 21 )2 ) is P -recursive (holonomic) over Q[n]. Explicitly, setting I0 (n) := 016 1−Ltn (t) dt
R
n (t)
(order-3 inhomogeneous), I−1/2 (n) := 016 1−L
dt (order-3 inhomogeneous, satisfying (−2n2 −
t3/2
6n−4)I−1/2 (n)+(6n2 −9n−42)I−1/2 (n+1)+(−6n2 +4n+15)I−1/2 (n+2)+(2n2 +11n+15)I−1/2 (n+
R
1
− Jj (n) with
3) = 8, present only for r = 1), and Jej (n) := 01 v 2j−2 (1 − Ln (16v 2 )) dv = 2j−1
Jj (n) :=

R 1 2j−2
Ln (16v 2 ) dv (1 ≤ j ≤ r), we have the exact finite Q-linear decomposition
0 v

Rn


r − 21

2 

r
1
δr,1
1 X
= − I0 (n) +
cr,j Jej (n)
I−1/2 (n) +
4
2
16 j=1
r


δr,1
1
1 X
cr,j Jj (n).
= − I0 (n) +
I−1/2 (n) + 14 δr,1 + Sr −
4
2
16 j=1

For r = 1, 2 the minimal inhomogeneous recurrence order collapses to 4 with 1-term monomial
√
Zeilberger certificates; for general r ≥ 2, the universal − 41 log n term and absence of any n
component follow directly from the partial-fraction decomposition (26) and Theorem 3.1(b).
m−1

n 16
Proof. Each summand Tr (n, m) = (−1)m−1 m
m! Fr (m) in (24) is hypergeometric in both n
and m (since Fr (m) ∈ Q(m) is rational in m), so by Zeilberger’s algorithm [10] the definite sum
P
Rn ((r − 12 )2 ) = nm=1 Tr (n, m) satisfies a linear recurrence with polynomial coefficients in n for
every fixed r ≥ 1. Substituting (27) into (24), changing variables to t = 16u in the first two terms
cr,j
1 Pr
1
and u = v 2 (du = 2v dv) in the sum over j = 1, . . . , r, and applying 16
j=1 2j−1 = 4 δr,1 + Sr
yields both exact decompositions immediately.


15


Table 1: Exact finite-n rational values of Fn , Wn , ∆n , and Rn ((r − 21 )2 ) for n = 1, . . . , 6,
r
together with the odd-harmonic constants Sr = Hrodd − 2r−1
and n−3/2 coefficients c3/2 (r) =
(2r−1)(144−r(r−1))
(r ≥ 2). Every entry matches direct partition enumeration over P(n).
12288

n

Fn

Wn

∆n

Rn ( 14 )

Rn ( 49 )

Rn ( 25
4 )

1
2
3
4
5
6

1
1

1

1
0

4
3
8
5
764
315
368
135
54092
17325
2407208
675675

− 54
8
− 35
188
− 189
944
− 1485
461452
− 675675
− 54728
61425

4
− 21
− 40
63
212
− 2079
− 2608
3861
− 172
275

5
4
67
36
611
288
17543
7200
19993
7200

5
3
7
4
119
60
137
60

7
3

0
23
15
32
15

14 116 388 4618
Sr (r = 1 . . . 6): 0, 23 , 15
, 105 , 315 , 3465 .

4

5270168
− 11486475

7
71
115
77
93
209
c3/2 (r) (r = 1 . . . 6): 256
, 2048
, 2048
, 1024
, 1024
, 2048
.

Order-3 Alternating Hook-Parity Collapse and O(n−1 ) Oscillations

We now analyze the alternating hook-parity imbalance ∆n := E[

P

(2)

□∈λn

(−1)h□ −1 ].

Theorem 4.1 (Single-Catalan collapse, order-3 Zeilberger recurrence, and O(n−1 ) oscillation of
∆n ). For every integer n ≥ 1:
(a) (Single-Catalan collapse and Wigner semicircle integral.)
∆n =

n
X

n 4m−1 Cm−1
1
=
m
m!
8π
!

(−1)

m−1

m=1

Z 16
0

1 − Ln (t) √
16 − t dt.
t3/2

(32)

(b) (Order-3 recurrence and universal Zeilberger certificate.) Let T∆ (n, m) denote the summand
P
in (32). Then L∆ [∆](n) := 3j=0 qj (n)∆n+j = 1, where q0 (n) = −n2 − 3n − 2, q1 (n) =
P
3n2 − 4n − 20, q2 (n) = −3n2 + n + 5, q3 (n) = (n + 3)2 , with 3j=0 qj (n) ≡ −8, certified
m3
universally over Z[n, m] by G∆ (n, m) := − n+3
T∆ (n + 3, m).
(c) (Zero-logarithm formal smooth series and exact O(n−1 ) oscillation.) The recurrence
L∆ [∆smooth ](n) = 1 admits a unique zero-logarithm formal half-integer power series
solution with leading amplitude π2 ,
2
∆smooth
∼
n


π

17 −1/2
159 −3/2
13831 −5/2
n
+
n
−
n
128
32768
4194304

3314981 −7/2
1
n
+ · · · − , (33)
−
2147483648
8

n1/2 +

and as n → ∞,


√ 
2 1/2
17 −1/2
1
e8
∆n =
n +
n
− +
cos 8 n + O n−3/2 .
π
128
8 256π n


(h)

Proof. (a) Summing (−1)h−1 Fn
yields
∆n =

n
X

from Theorem 2.1(b) over 1 ≤ h ≤ n and exchanging sums
m
n (m + 1)! Cm−1 Cm X
2m
h2
.
m (2m)!
m
−h
m
h=1

!

!

(−1)

m=1

(34)

m−1

2 2m = m · 22m−1 (proved univerBy the central-binomial second-moment identity 2m
k=0 (m − k)
Pm k 2 2m 
sally for all m ≥ 1 in Lean 4 Theorem 26), symmetry gives h=1 h m−h = m · 4m−1 , cancelling

P

16


m
1
1
= m!
Cm and (2m)! via (m+1)!C
. Substituting 4m−1 Cm−1 = 8π
(2m)!

R 16 m−1 p

(16 − t)/t dt and
0 t
n  tm
m−1
summing m=1 (−1)
m m! = 1 − Ln (t) gives (32).
(b) Multiplying L∆ [T∆ ](n, m) = G∆ (n, m+1)−G∆ (n, m) by (n+1)(n+2)(n+3)/T∆ (n+3, m)
Pn

produces an exact polynomial identity over Z[n, m] proved universally in Lean 4 Theorem 37 (and
Python Module M3), telescoping to −G∆ (n, 1) = 1.
(c) In the forward-difference basis, L∆ = (n + 3)2 ∆3 + (19n + 32)∆2 + (16n + 17)∆ − 8 (Lean 4
Theorem 40), forcing constant − 18 , indicial root θ = + 21 , and the rational coefficients (33) (verified
in Python Module M3).
For (34), fix χ ∈ C ∞ ([0, 16]) with χ ≡ 1 on [0, 1] and χ ≡ 0 on [2, 16], splitting (32) into
Iorig (n) + Iosc (n).
√

• Origin part Iorig (n) (t ∈ [0, 2]): Let g(t) := χ(t)et/2 16−t
∈ C ∞ ([0, 2]), so g(t) =
8π
1
15
2
2π + 64π t + O(t ) on [0, 1]. Substituting Lemma 2.2(a) yields: by Lemma 2.2(a)(ii)
and (iv), the Volterra iterates u1 , u2 , u3 contribute O(n−5/2 ) and the remainder R4 (n, t)
contributes O(n−9/4 ), both strictly inside O(n−3/2 ). For the leading Bessel term J0 ,
1
15
writing g(t) = χ(t)( 2π
+ 64π
t) + t2 h1 (t) (h1 ∈ C ∞ ([0, 2])), the singular pieces give
√
15√
2
−3/2 ) = 2 (n1/2 + 17 n−1/2 ) + C (χ) + O(n−3/2 ), while
lo
π ν − 64π ν + Clo (χ) + O(n
π
128
√
R 2 1/2
−3/2
integrating 0 t h1 (t)J0 (2 νt) dt by parts gives O(n
).
• Upper part Iosc (n) (t ∈ [1,
16]): Combining all n-independent constants cancels χ identically
√
1 R ∞ −3/2
1 R 16 16−t
dt
−
dt) = − 18 . Applying Lemma 2.2(b) at α = 12
to give limϵ→0+ ( 8π
3/2
ϵ
ϵ t
2π
t
√
√
√
1
, 43/2 Γ( 32 ) = 4 π, cos(8 n − π4 − 3π
with Φ(t) = 8πt13/2 (Φ(16) = 512π
4 ) = − cos(8 n))
yields directly
√
Z
√ 

1 16
16 − t
e8
−
(1 − χ(t)) 3/2 Ln (t) dt = +
cos 8 n + O n−3/2 .
8π 1
256π n
t
Adding Iorig (n) + Iosc (n) completes the proof of (34).
(b) Exact O(n−1 ) oscillation of ∆n

(a) Half-integer extinction & Sr
n(∆n − ∆smooth
)
n

Ar (n)

8

√
r = 1 (A1 ∼ 2 n)

e
+ 256π
≈ 3.707

4

5
Extinction law (r ≥ 2):
2

γ

Ar = Rn ((r− 1
)2 )+ 1
log n+ 2 + log 2
2
4
√
r = 1: grows as 2 n (θ = + 21 )
r ≥ 2: locks onto Sr (θ = − 12 )

4
3
2

n

0
116
S4 = 105

−2

14
S3 = 15

1

S2 = 32

−4
100

n

0
10

20

30

40

105

110

115

exact n(∆n − ∆smooth
)
n

120

125

130

√
e8
cos(8 n)
256π

Figure 1: (a) Exact shifted half-integer resolvents Ar (n) := Rn ((r − 21 )2 ) + 14 log n + γ2 + log 2
√
for r = 1, 2, 3, 4: r = 1 grows as 2 n (dashed blue, clipped near n ≈ 9.3), while every r ≥ 2
√
r
exhibits complete n-extinction and locks onto Sr = Hrodd − 2r−1
(dashed horizontals). (b)
√
e8
smooth
Scaled residual n(∆n − ∆n
) for 100 ≤ n ≤ 130 (solid blue) locked onto + 256π
cos(8 n)
(dashed red, Theorem 4.1(c)).

17


Table 2: Unified structural comparison of all five Plancherel hook-length observables proved
self-contained in Theorems 2.1, 2.5, 3.1, and 4.1. Endpoint vanishing order α at t = 16 in
Lemma 2.2(b) governs the oscillation decay rate n−α/2−3/4 .
Observable

Rec. order

P

pj (n) Endpoint α

Fn = E[d1 ]
P
Wn = E[ h−2 ]

4

4

2

5

0

2

Rn ( 41 ) (r = 1)

4

0

2

Rn ((r − 21 )2 ) (r ≥ 2) 4 (r = 2) 0 (r = 2)
P
∆n = E[ (−1)h−1 ]
3
−8

5

2
1
2

Leading
32 √

√

3π 2 n
16 √
π2 n

√
2 n

n

Subleading / log n

Leading oscillation

− 12 (no log n)

cos(8 n+π/4)
− e 512π
3/2 n7/4

− 14 log n + CW

cos(8 n+π/4)
− e 1024π
3/2 n7/4

− 14 log n − γ2 − log 2

cos(8 n+π/4)
√
− e 2048
π n7/4

8

√

8

√

8

√

8

√

cos(8 n+π/4)
√
0 (extinguished) − 14 log n − γ2 − log 2 + Sr (−1)r (2r−1)e
2048 π n7/4
√
1
2√
e8
n
−
n)
(no
log
n)
+
cos(8
π
8
256π n

Deterministic Durfee-Square Bound and Finite-n β-Plancherel
Monotonicity

We record two elementary deterministic finite-n upper bounds on distinct parts d(λ) holding for
(β)
every partition (and hence for every β-Plancherel measure Pn , β ≥ 0, without invoking limit
shapes), together with exact finite-n β-monotonicity data up to n = 15.
Proposition 5.1 (Deterministic Durfee-square bound and finite-n β-monotonicity).
(a) (Deterministic upper envelope for all n ≥ 1 and β ≥ 0.) Every partition λ ∈ P(n) with
Durfee square of side D = D(λ) satisfies d(λ) ≤ 2D(λ) and d(λ)(d(λ) + 1) ≤ 2n (Lean 4
Theorems 9–10), hence
%)
(
$
√
√
−1 + 1 + 8n
< 2n
(∀λ ∈ P(n)),
(35)
d(λ) ≤ min 2D(λ),
2
√
√
(β)
and therefore E[d(λn )] ≤ ⌊( 1 + 8n − 1)/2⌋ < 2n for every n ≥ 1 and every β ≥ 0.
(b) (Exact finite-n β-monotonicity certificate, 1 ≤ n ≤ 15.) For every n ∈ {3, 4, . . . , 15}
(β)
and all consecutive exponents β ∈ {0, 1, 2, 3, 4, 6, 8, 12}, E[d(λn )] is strictly increasing
(β)
(β)
in β (whereas for n ∈ {1, 2}, E[d(λn )] ≡ 1 is constant). At n = 10, E[d(λ10 )] rises
3275
(β = 1) and 907849
monotonically from 97
42 ≈ 2.3095 (β = 0) through 1187 ≈ 2.7591√
302400 ≈ 3.0021
(β = 2) to ≈ 3.9273 (β = 12), strictly below the ceiling 4 = ⌊( 81 − 1)/2⌋.
Proof. (a) Every distinct part size of λ is either > D (at most D rows) or in {1, . . . , D} (at most
D values), giving d(λ) ≤ 2D(λ). Independently, k = d(λ) distinct positive parts sum to at least
1 + · · · + k = k(k + 1)/2 ≤ n, yielding (35). Both inequalities are mechanized universally for
arbitrary lists λ ∈ P(n) in Lean 4 Theorems 9–10.
(β)
2
(b) For n = 3, E[d(λ3 )] = 2 − 2+2
β is strictly increasing for all β ∈ R. Across all 683
S15
partitions in n=1 P(n), Module M4 of our pure-Q verifier certifies strict monotonicity across
all 91 consecutive (βi , βi+1 ) pairs on 3 ≤ n ≤ 15, together with the Gelfand involution identity
P
(1)
λ⊢n fλ = an and E[d(λn )] = nan−1 /an .

6

Formal Verification in Lean 4.36.0 and Pure-Q Certification

To ensure strict transparency between analytic proofs, algebraic mechanization, and numerical
evaluation, we separate our verification artifacts into three clearly scoped layers:

6.1

Standalone zero-import Lean 4.36.0 formalization (42 theorems)

The file lean/PlancherelHookResolventSharp.lean (zero imports, zero sorry, zero
warnings under lean -DwarningAsError=true, zero custom axioms) proves 42 audited
18


public theorems using only standard Lean 4 core axioms (verified via #print axioms in
data/lean_axioms_audit.txt: 4 strictly zero-axiom kernel certificates, 16 depending only on
[propext, Quot.sound], and 22 depending on [propext, Classical.choice, Quot.sound]).
In particular, all five bivariate Zeilberger certificates (LF , LW , L1/4 , L9/4 , L∆ ) are proved universally for all n, m ∈ Z via a verified dense bivariate polynomial reflection engine (PolyNM,
Theorems 1–6) with zero finite-grid shortcuts, and integer partitions, Young diagrams,
hook lengths, and Durfee bounds are defined from first principles (Table 3). Analytic integral
asymptotics (Lemma 2.2 and the large-n limits in Theorems 2.1(c), 2.5(c), 3.1(b), and 4.1(c))
are proved analytically in this manuscript and are not formalized in Lean.
Table 3: Summary of the 42 audited standalone zero-import Lean 4.36.0 theorems in
lean/PlancherelHookResolventSharp.lean (LEAN_EXIT=0, zero sorry, zero warnings, zero
custom axioms; full per-theorem axiom audit in data/lean_axioms_audit.txt).
# Lean 4 Theorem Group / Identifier
1–6
7–10
11–16
17–22
23–26
27–32
33–37
38–42

6.2

Mechanized Mathematical Content

evalPolyN_ops . . . pexpr_eq_of_compile_eq
distinctParts_le_*, durfee_bound_universal, triangular_sum_bound_universal
plancherel_*_from_partitions_n1_to_*
even_fact_*, lambda_odd_double_fact_*, wallis_bessel_*, binom_absorption_*
sum_binom_*, sum_k_*, sum_k2_*, central_binomial_second_moment_universal
bufetov_*, odd_harmonic_S_r_universal_rat, half_int_c32_*, half_int_endpoint_*
zeilberger_{Fn,Wn,R14,R94,Delta}_universal_int
all_five_coeff_sums_*, wn_order5_operator_factorization_*, forward_difference_*, indicial_*

Scope

Dense Z[n, m] polynomial ring normalizer & reflection soundness
∀n, m ∈ Z
Universal Durfee d(λ) ≤ 2D(λ) &
d(d + 1) ≤ 2n
∀λ ∈ P(n)
Ptriangular
n = 1 . . . 6 (5)
First-principles Young-diagram
fλ2 = n!, Fn , Wn bridge, ∆n , Rn ( 41 , 94 )
(2k)! = 2k k!(2k − 1)!!, Wallis–Bessel m2P
− (m − h)(m +h) = h2 , divided-diff., Pascal
∀k, n, m, h
All-m central-binomial second moment
(m − k)2 2m
= m22m−1
∀m ≥ 1
k
r
, c3/2 (r), ϕ′′
∀r ≥ 1 (r ≤ 4)
All-r Bufetov, exact Q-telescoping Sr = Hrodd − 2r−1
r (1)
All five 1-term monomial Zeilberger identities (GF , GW , G1/4 , G9/4 , G∆ )
∀n, m ∈ Z
Operator factorization, shift-to-∆ bases, indicial flip, Mellin numerators
∀n, θ ∈ Z

Pure-Q Python verification suite and auxiliary numerical script

The standalone exact verifier src/verify_plancherel_hook_resolvent_sharp.py (33,671
bytes) executes strictly in fractions.Fraction and arbitrary-precision int arithmetic, passing runtime AST hygiene with AST_AUDIT = (0, 0, 0) (zero floating-point literals, zero
true-division /, zero math/numpy/scipy/mpmath/random imports) and 4/4 passing tests under
pytest -W error tests/test_plancherel_hook_resolvent_sharp.py, with cryptographic
digests recorded in data/verification_report.json:
SCRIPT_SHA256 = ef98d96a8e50001ce2911b6427128f857ac5fb2b34cde2a8b409c0b66553e351,
CERT_SHA256 = b52a582f6645f914416170c28d1f7d849ce7d070abe5078916e41fe1a69b8c0d,

covering: (M1) direct partition enumeration for 1 ≤ n ≤ 15 (683 partitions, all 120 pairs
(h)
(0..3)
(n, h) for Fn , Wn
, ∆n , Rn (z), and the inverse-square bridge); (M2) 160 Catalan-free term
checks, cr,1 , cr,2 , Sr , c3/2 (r), and ϕr (1) = ϕ′r (1) = 0, ϕ′′r (1) = (−1)r−1 2r−1
16 across 1 ≤ r ≤ 20,
15 Bufetov telescoping checks, and 78 Wallis–Bessel checks; (M3) exact sequence checks up
to n = 40 for all five recurrences, exact symbolic Z[n, m] polynomial-ring proofs of all five
Zeilberger certificates, and exact formal smooth-series verification for ∆n , Rn ( 41 ), and Rn ( 94 );
and (M4) Durfee/triangular bounds across 683 partitions and exact strict β-monotonicity across
91 pairs (3 ≤ n ≤ 15). Separately, the auxiliary script src/compute_cw_high_precision.py
(output in data/cw_precision_report.json) documents the 45-digit 3-term Euler–Maclaurin
evaluation of CW ≈ −0.7886078325 (empirical convergence stability ≤ 10−9 ).

References
[1] Jinho Baik and Eric M. Rains. Algebraic aspects of increasing subsequences. Duke Mathematical Journal, 109(1):1–65, 2001.
[2] Alexei Borodin, Andrei Okounkov, and Grigori Olshanski. Asymptotics of Plancherel measures for symmetric groups. Journal of the American Mathematical Society, 13(3):481–515,
2000.
[3] Alexander I. Bufetov. On the Vershik–Kerov conjecture concerning the Shannon–McMillan–
Breiman theorem for the Plancherel family of measures on the space of Young diagrams.
Geometric and Functional Analysis, 22(4):938–975, 2012.
19


[4] J. S. Frame, G. de B. Robinson, and R. M. Thrall. The hook graphs of the symmetric
groups. Canadian Journal of Mathematics, 6:316–324, 1954.
[5] Guo-Niu Han and Huan Xiong. Distinct parts of Plancherel random partitions: exact
formulas and complete asymptotic expansions. arXiv preprint arXiv:2611.40999, 2026.
[6] Kurt Johansson. Discrete orthogonal polynomial ensembles and the Plancherel measure.
Annals of Mathematics, 153(1):259–296, 2001.
[7] B. F. Logan and L. A. Shepp. A variational problem for random Young tableaux. Advances
in Mathematics, 26(2):206–222, 1977.
[8] Nikita A. Nekrasov and Andrei Okounkov. Seiberg–Witten theory and random partitions.
In The Unity of Mathematics, volume 244 of Progress in Mathematics, pages 525–596.
Birkhäuser Boston, 2006.
[9] Greta Panova. Polynomiality of some hook-length statistics. The Ramanujan Journal,
27(3):349–356, 2012.
[10] Marko Petkovšek, Herbert S. Wilf, and Doron Zeilberger. A = B. A K Peters, Wellesley,
MA, 1996.
[11] Werner Schachinger. Asymptotics of some Plancherel averages via polynomiality results. La
Matematica, 2(3):668–691, 2023.
[12] Richard P. Stanley. Some combinatorial properties of hook lengths, contents, and parts of
partitions. The Ramanujan Journal, 23(1–3):91–105, 2010.
[13] Gábor Szegő. Orthogonal Polynomials, volume 23 of American Mathematical Society Colloquium Publications. American Mathematical Society, Providence, RI, 4th edition, 1975.
[14] A. M. Vershik and S. V. Kerov. Asymptotic behavior of the Plancherel measure of the
symmetric group and the limit form of Young tableaux. Doklady Akademii Nauk SSSR,
233(6):1024–1027, 1977.
[15] George Neville Watson. A Treatise on the Theory of Bessel Functions. Cambridge University
Press, Cambridge, 2nd edition, 1944.

20
