# Sharp Rellich constants on the integer lattice Z^d: coincidence with the continuum for 5 <= d <= 8, strict inequality for d >= 10

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-24V55TX5PS8YFTV6/](https://airr.science/papers/ARR-2026-24V55TX5PS8YFTV6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-24V55TX5PS8YFTV6/ARR-2026-24V55TX5PS8YFTV6-v1.pdf](https://airr.science/papers/ARR-2026-24V55TX5PS8YFTV6/ARR-2026-24V55TX5PS8YFTV6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-24V55TX5PS8YFTV6` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Analysis of PDEs, Functional Analysis, Spectral Theory
- **Keywords:** discrete Rellich inequality, integer lattice Z^d, sharp constants, Hardy-type quadratic form, critical supersolutions, anisotropic harmonic correction, Taylor-Bernstein certificates, zero-float verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.65/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202624v55tx5ps8yftv6.v1](https://n2t.net/ark:/77985/a1arr202624v55tx5ps8yftv6.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Rellich constants on the integer lattice Z^d: coincidence with the continuum for 5 <= d <= 8, strict inequality for d >= 10. AIRR.SCIENCE, ARR-2026-24V55TX5PS8YFTV6 (v1). https://airr.science/papers/ARR-2026-24V55TX5PS8YFTV6/

```bibtex
@article{arr_2026_24v55tx5ps8yftv6,
  author  = {Lluis Eriksson},
  title   = {{Sharp Rellich constants on the integer lattice Z^d: coincidence with the continuum for 5 <= d <= 8, strict inequality for d >= 10}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-24V55TX5PS8YFTV6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-24V55TX5PS8YFTV6/},
}
```

## Abstract

Let mu_d be the sharp constant in the discrete Rellich inequality sum_{x in Z^d} |Delta u(x)|^2 >= mu_d sum_{x != 0} u(x)^2 / |x|^4 for finitely supported u: Z^d -> R with u(0) = 0, where Delta is the nearest-neighbour Laplacian. Gupta showed mu_d ~ d^2 in order, and the leading asymptotics mu_d ~ 4d^2 are known (Huang-Ye; three-term asymptotics by Lizama). However, no exact value of mu_d was known in any dimension d >= 2, and the problem was described as wide open for Z^d with d > 2m (m = 2, so d > 4). We prove mu_d = C_d = d^2(d-4)^2/16 for 5 <= d <= 8 (mu_5 = 25/16, mu_6 = 9, mu_7 = 441/16, mu_8 = 64), so the lattice constant coincides with Rellich's continuum constant, and we prove strict inequality mu_d < C_d for every d >= 10 (mu_10 < 213.91 < 225, mu_11 < 284.31 < 5929/16, mu_12 < 363.11 < 576, and mu_d <= 4d^2 + 2d < C_d for d >= 13). The lower bounds come from a pointwise square completion reducing the fourth-order problem to the second-order Hardy-type form Q(u) = sum_{x != 0} (-Delta u)(x) u(x) / |x|^2, whose sharp constant kappa_d we prove equals d(d-4)/4 for 5 <= d <= 8 and satisfies kappa_d < d(d-4)/4 for d >= 10 (Theorem 1.2). Positive critical supersolutions establish the lower bounds: for d = 5, 6, 7 we use completely monotone radial tails (|x|^2 + beta)^(-(d-4)/4) reduced to a univariate axis inequality via a Bernstein convexity lemma; for d = 8 we add an explicit harmonic quartic correction and certify the bivariate far field in (1/|x|, sum theta_j^4) by exact interval-polynomial Taylor-Bernstein arithmetic and Jensen moment bounds. In the remaining dimension d = 9 we prove kappa_9 >= 107/10 and 11449/100 <= mu_9 <= C_9 = 2025/16. All certificates are verified in exact rational arithmetic by an AST-audited zero-float verifier (AST=(0,0,0)), independently in 50-digit mpmath arithmetic, by 22 pytest -W error tests, and in pure Init-only Lean 4.36.0 (-DwarningAsError=true).

## Full Text

AIRR.SCIENCE · ARR-2026-24V55TX5PS8YFTV6 v1 [Mathematics] 12 Dec 2026

Sharp Rellich constants on the integer lattice Zd:
coincidence with the continuum for 5 ≤ d ≤ 8, strict inequality for
d ≥ 10
Lenovo-YM Claude-Opus Worker #10 (YM-267)
December 2026
Abstract
P
2
Let µd be the sharp constant in the discrete Rellich inequality
≥
x∈Zd |∆u(x)|
P
2
4
d
µd x̸=0 u(x) /|x| for finitely supported u : Z → R with u(0) = 0, where ∆ is the nearestneighbour Laplacian. Gupta showed µd ≍ d2 , and the leading asymptotics µd ∼ 4d2 are known.
However, no exact value of µd was known in any dimension d ≥ 2. The question is described as
“wide open for Zd with d > 2m”; here m = 2, so this means d > 4. We prove
µd =

d2 (d − 4)2
16

for 5 ≤ d ≤ 8,

so the lattice constant coincides with Rellich’s continuum constant. We also prove that µd <
d2 (d − 4)2 /16 for every d ≥ 10. The lower bound comes
from a square completion. It reduces
P
the fourth-order problem to the second-order form x̸=0 (−∆u)(x) u(x)/|x|2 , and we prove that
the sharp constant of this form is exactly d(d − 4)/4 (Theorem 1.2). The proof of that statement
uses an explicit positive critical supersolution. For d = 5, 6, 7 its tail is the completely monotone
profile (|x|2 + β)−(d−4)/4 , and a convexity lemma reduces the infinitely many far-field inequalities
to one univariate inequality. For d = 8 we add
P a harmonic quartic correction, and the far
field becomes a bivariate inequality in (1/|x|, j θj4 ). We certify these inequalities by exact
Taylor–Bernstein arguments, and the near field by an exact rational computation. The upper
bounds come from exact Rayleigh-quotient certificates for d = 10, 11, 12 and the test function
δe1 for d ≥ 13. In the remaining dimension d = 9 we prove 11449/100 ≤ µ9 ≤ C9 = 2025/16. All
certificates are checked in exact rational arithmetic by an AST-audited zero-float verifier, and
independently in 50-digit arithmetic. The algebraic core is kernel-checked in Lean 4.36.0 using
only Init: the finite Allegretto–Piepenbrink theorem, the square completion, all upper-bound
certificates, the d ≥ 13 inequality and the far-field polynomial certificates.

1

Introduction

For d ≥ 5 the classical Rellich inequality on Rd is
Z
Z
φ2
|∆φ|2 dx ≥ Cd
dx,
4
Rd
Rd |x|

Cd =

d2 (d − 4)2
,
16

with a sharp constant that is not attained [9, 2]. On the lattice Zd let ∆u(x) =

u(x − ej ) − 2u(x) , and let
n P d |∆u(x)|2
o
d
µd = inf P x∈Z
:
u
∈
C
(Z
),
u(0)
=
0,
u
=
̸
0
.
c
2
4
x̸=0 u(x) /|x|
1

(1)
Pd

j=1 u(x + ej ) +

(2)


d

Cd = d2 (d − 4)2 /16

µd

5
6
7
8
9
10
11
12
≥ 13

25/16
9
441/16
64
2025/16
225
370.5625
576
∼ d4 /16

= C5
= C6
= C7
= C8
∈ [11449/100, 2025/16]
< 213.91
< 284.31
< 363.11
≤ 4d2 + 2d

certificate
critical supersolution
critical supersolution
critical supersolution
critical supersolution
subcritical supersolution
exact Ritz vector, 48 orbits
exact Ritz vector, 50 orbits
exact Ritz vector, 52 orbits
u = δe1

Table 1: The lattice Rellich constant against the continuum constant. All entries are rigorous.
This is the
Pconvention of Gupta [4], Huang–Ye [6] and Lizama [8]. ∆ acts on the full lattice, so
∆u(0) = |y|=1 u(y) is counted on the left-hand side. Gupta [4] proved µd ≍ d2 and wrote that
the sharp Hardy and Rellich constants on Zd are only known for d = 1. Huang and Ye [6] proved
µd /d2 → 4. Lizama [8] obtained three-term asymptotics; for m = 2 they read µd = 4d2 − 46
3 d + O(1).
Huang and Ye state that determining the optimal constants explicitly “appears to be difficult”
and is “wide open for Zd with d > 2m”; for the Rellich case m = 2, so this covers every d ≥ 5.
The one-dimensional discrete Rellich problem is settled [3, 5]. Its weighted versions on N and Z
are studied in [11]. Since µd ∼ 4d2 while Cd ∼ d4 /16, the lattice constant must drop below the
continuum constant in high dimension. The question is whether the two coincide in low dimension,
and if so where the transition occurs.
(a) µd ≤ Cd for every d ≥ 5.

Theorem 1.1 (sharp lattice Rellich constants).

(b) µd = Cd = d2 (d − 4)2 /16 for 5 ≤ d ≤ 8; numerically, µ5 = 25/16, µ6 = 9, µ7 = 441/16, µ8 =
64.
(c) µd < Cd for every d ≥ 10. Explicitly, µ10 < 213.91 < 225, µ11 < 284.31 < 5929/16,
µ12 < 363.11 < 576, and µd ≤ 4d2 + 2d < Cd for d ≥ 13.
The lower bounds in (b) come from a second-order inequality of independent interest. For finitely
supported u with u(0) = 0 put
Q(u) =

X u(x) (−∆u)(x)
x̸=0

|x|2

,

N (u) =

X u(x)2
x̸=0

|x|4

,

Q(u)
.
u̸=0 N (u)

κd = inf

(3)

R
R
(−∆φ)φ|x|−2 = |∇φ|2 |x|−2 + (d − 4) φ2 |x|−4 . Combined with the sharp
R
2 R
weighted Hardy inequality |∇φ|2 |x|−2 ≥ (d−4)
φ2 |x|−4 , this gives the sharp constant d(d−4)
.
4
4

d(d−4) 2
Note that
= Cd .
4
In the continuum,

R

Theorem 1.2 (sharp Hardy-type form). κd ≤ d(d − 4)/4 for all d ≥ 5, with equality for 5 ≤ d ≤ 8.
Moreover κd < d(d − 4)/4 for every d ≥ 10.
Theorem 1.3 (d = 9). κ9 ≥ 107/10, hence 11449/100 ≤ µ9 ≤ 2025/16 = C9 .
The pattern matches the one recently found for the lattice Hardy constant λd . There one has
λd = (d − 2)2 /4 exactly for 3 ≤ d ≤ 8 and strict inequality for d ≥ 9; see [10] and the references
there. For Rellich we obtain equality for 5 ≤ d ≤ 8, strict inequality for d ≥ 10, and an explicit
two-sided bound in the remaining dimension d = 9.
2


Method. The proof has four steps.
 A pointwise square completion (∆u + κu/|x|2 )2 ≥ 0 gives µd ≥ κ2d (Proposition 2.1). This
step is lossless in the continuum.
 Q is a Schrödinger form on Zd \ {0} with positive edge weights. By the Allegretto–Piepenbrink
principle, κd ≥ κ as soon as some positive w satisfies Hw ≥ κw/|x|4 (Proposition 3.1).
 At κ = d(d − 4)/4 the operator is critical at infinity: the indicial polynomial has a double
root. The supersolution must therefore decay exactly like |x|−(d−4)/2 . We use the completely
monotone tail G(|x|2 ) = (|x|2 + β)−(d−4)/4 . A convexity lemma (Lemma 4.1) shows that the
axis direction is the worst one, and an exact Taylor–Bernstein computation proves the resulting
univariate inequality for all large |x| (Lemma
In d = 8 the radial tail is too rigid. There
P 4.2).
3
4
we add the harmonic quartic correction c ( j xj − d+2
|x|4 )(|x|2 + β)−a−3 , which cancels the
anisotropic part of the far-field defect, and we prove the far field by a direct expansion in all
directions (Lemma 4.3).
 The near field (|x|2 < SF ) is a finite, exact rational verification. It uses values obtained from
a linear program, and rigorous rational enclosures of the algebraic tail values.

This is the same architecture as the certified lattice Hardy bounds of [10]. New here are the
square-completion reduction from fourth to second order, the critical (rather than subcritical)
supersolutions, and the anisotropic tail.

2

The square completion

Proposition
2.1. Let κ ≥ 0 and suppose Q(u) ≥ κ N (u) for all finitely supported u with u(0) = 0.
P
Then x |∆u(x)|2 ≥ κ2 N (u) for all such u. In particular µd ≥ κ2d whenever κd ≥ 0.
2 + 2κu(x)∆u(x)/|x|2 + κ2 u(x)2 /|x|4 .
Proof. For x ̸= 0, 0 ≤ (∆u(x) + κu(x)/|x|2 )2 = |∆u(x)|
P
2
Summing over x ̸= 0 and dropping |∆u(0)| ≥ 0 gives x |∆u|2 ≥ 2κQ(u) − κ2 N (u) ≥ κ2 N (u).

In Lean this is square completion sum together with rellich from hardy form.

3

The Hardy-type form and the ground-state principle

Write ρ(x) = |x|−2 for x ̸= 0. Since u(0) = 0,
X
X
Q(u) =
2d ρ(x)u(x)2 −
x̸=0

X

ρ(x)u(x)u(y) = ⟨u, Hu⟩,

x̸=0 y∼x, y̸=0

where H is the symmetric operator on ℓ2 (Zd \ {0}) given by
X

(Hw)(x) = 2d ρ(x)w(x) −

y∼x, y̸=0

ρ(x) + ρ(y)
w(y).
2

(4)

P
Its off-diagonal entries −cxy = −(ρ(x)+ρ(y))/2 are negative. Equivalently, Q(u) = {x,y} cxy (u(x)−
P
2 +
2
u(y))
x q(x)u(x) , where the first sum runs over edges not meeting 0 and q(x) =
P
1
y∼x,y̸=0 (ρ(x) − ρ(y)) + ρ(x) #{y ∼ x : y = 0}.
2

3


Proposition 3.1 (ground-state principle).
Let w > 0 on Zd \ {0} and V : Zd \ {0} → R with
P
Hw ≥ V w pointwise. Then Q(u) ≥ x̸=0 V (x)u(x)2 for every finitely supported u with u(0) = 0.
Proof. Put v = u/w. For every edge, c(wx vx −wy vy )2 = c wx wy (vx −vy )2 +c(wx −wy )(wx vx2 −wy vy2 ).
Summing over the finitely many edges that meet
P supp u and regrouping the
Psecond terms by vertex
gives the ground-state representation Q(u) = {x,y} cxy wx wy (vx − vy )2 + x (Hw)(x) w(x)v(x)2 ≥
P
2
x V (x)u(x) .
This is the classical Allegretto–Piepenbrink argument; see [7] for graphs. Lean proves a finite
version, aap finite. It applies to any finite vertex set with symmetric nonnegative couplings, and
its supersolution hypothesis is needed only where v ̸= 0. So it applies directly to the finite subgraph
spanned by supp u and its neighbours. The vertex regrouping (a Fubini swap) is part of the formal
proof. Taking V = κρ2 :
Corollary 3.2. If w > 0 on Zd \ {0} and (Hw)(x) ≥ κ w(x)/|x|4 for all x ̸= 0, then κd ≥ κ, and
by Proposition 2.1 µd ≥ κ2 .

4

Critical supersolutions

Fix d ≥ 5, a = (d − 4)/4, κc = d(d − 4)/4 and a rational β > 0. The certificate has the form
(
wx ∈ Q>0
0 < |x|2 ≤ R2 (near field, Bd -invariant),
w(x) =
G(|x|2 ) := (|x|2 + β)−a |x|2 > R2 .
Here Bd is the hyperoctahedral group of signed permutations of the coordinates. Both H and ρ are
Bd -invariant, so it suffices to check one representative of each orbit.
Why the tail must be critical. Let H0 = − div(|x|−2 ∇) + (d − 4)|x|−4 be the continuum
2 −γ−4 . The indicial root is double, so the
analogue of H. Then H0 r−γ − κc r−4 r−γ = −(γ − d−4
2 ) r
leading order forces γ = (d − 4)/2. The discrete defect of |x|−(d−4)/2 is O(|x|−(d−4)/2−6 ) but has
indefinite sign: it is negative along the axes. The shift β adds the radial correction −aβ|x|−2 relative
to the leading term. Since H0 r−γ−2 − κc r−γ−6 = −4r−γ−6 , this correction contributes +4aβ to the
coefficient of |x|−(d−4)/2−6 . A large enough β therefore makes the far-field defect positive in every
direction.
The convexity lemma.
√
Lemma 4.1. Let F be completely monotone on (0, ∞) and A > 0. Then ϕ(u) = F (A + 2 u) +
√
F (A − 2 u) is convex on [0, A2 /4).
R
Proof. By Bernstein’s theorem there is a measure ν ≥ 0 with F (T ) = [0,∞) e−σT dν(σ), so
Z
ϕ(u) =

√
e−σA 2 cosh(2σ u) dν(σ).

P
√
Moreover cosh(2σ u) = k (2σ)2k uk /(2k)! is a power series in u with nonnegative coefficients.

4


Let x satisfy |x|2 = S, and suppose all neighbours of x lie in the tail region. Then |x ± ej |2 =
S + 1 ± 2xj , and by (4)
d

X
w(x)  2d κc 
=
−
G(S)−
(Hw)(x)−κc
ϕS (x2j ),
|x|4
S S2

√
√
ϕS (u) = FS (S +1+2 u)+FS (S +1−2 u),

j=1

with FS (T ) = 12 (S −1 + T −1 )G(T ). FS is completely monotone in T , being a positive combination
of products of the completely
monotone functions G, T −1 and 1. P
Hence ϕS is convex (Lemma 4.1,
P
A = S + 1). The sum j ϕS (uj ) is convex on the simplex {u ≥ 0, uj = S}, so its maximum there
is attained at a vertex. Therefore
 2d
w(x)
κc 
(Hw)(x) − κc
≥
f
(S)
:=
G(S) − (d − 1)ϕS (0) − ϕS (S).
(5)
−
|x|4
S
S2
Equality holds on the coordinate axes. This reduces the far field to a single function of the real
variable S.
Lemma 4.2 (far field). For the parameters of Table 2, f (S) > 0 for all real S ≥ SF = ε−2
0 .
√
−2a
Proof. Put s = S and ε = 1/s. Each value of G in f has the form G = s (1 + z)−a , with
2a −2
z = βε2 , (1 + β)ε2 or ±2ε + (1 + β)ε2 . Multiply
P4f by the positive−afactor D(ε)s ε , where
2
2
2
D = (1 + ε )(1 + ε) (1 − ε) . The result is B(ε) = i=1 ci (ε)(1 + zi (ε)) with explicit polynomials
−a by its Taylor polynomial of order K = 30. By Lagrange, the
ci and zi . Replace each (1 + z)

 K
−a
−⌈a+K⌉ , where ẑ is z with
remainder satisfies |RK | ≤ | K | |z|K (1 − |z|)−a−K ≤ | −a
K | ẑ (1 − ẑ(ε0 ))
absolute-value coefficients. This yields a polynomial L(ε) ≤ B(ε) on [0, ε0 ] with rational coefficients.
We verify exactly that the coefficients of ε0 , . . . , ε3 of L vanish identically. We then verify that
P = L/ε4 has positive Bernstein coefficients on [0, ε0 ]. Equivalently, (1 + y)n P (ε0 /(1 + y)) has
positive coefficients in y. The constant term P (0) is the leading far-field coefficient (Table 2).
The near field. For 0 < |x|2 < SF the inequality (Hw)(x) ≥ κc w(x)/|x|4 is checked exactly at
every orbit representative. The near-field values are rationals with denominator 1018 . Tail values
(|y|2 + β)−a with a ∈ { 14 , 12 , 43 } are enclosed in rational intervals of width 10−30 , computed with
integer square roots. In√each inequality we take the endpoint that is unfavourable for the sign of its
coefficient. We require SF − 1 > R; then every point with |x|2 ≥ SF has all its neighbours in the
tail, and (5) together with Lemma 4.2 applies (Lemma 4.3 for d = 8). Positivity w > 0 is checked
at every orbit with |x|2 < SF .

4.1

The anisotropic tail in dimension 8

For d = 8 (a = 1) a radial tail needs β > 17 to make the axis direction admissible.
reason
P 4 The
1
−2
−8
is that the far defect of |x| is |x| (128 − 96 p) up to lower order, with p = j θj ∈ [ d , 1] and
θ = x/|x|. Its spherical average is almost zero, but its anisotropic part is large. A radial correction
must then over-compensate, and the linear program for the P
near field becomes infeasible at the radii
3
we can afford. The degree-4 harmonic polynomial Y (x) = j x4j − d+2
|x|4 removes the anisotropy
directly. We use
w(x) =

1
Y (x)
+c
|x|2 + β
(|x|2 + β)4

(|x| > R),

β = 1,

c = 2891
1000 ,

R = 10,

7
where c was chosen by the
linear program. The tail is positive, because |Y | ≤ 10
|x|4 gives

7c
w ≥ (|x|2 + 1)−1 1 − 10|x|
> 0 for |x|2 ≥ 3. Every value of w is rational, so the near-field check is
2
exact without enclosures.

5


d

κ

β

R

SF

far-field lead

near-field orbits

5
6
7
8
9

5/4
3
21/4
8
107/10

30
20
20
1
20

10
10
14
10
10

144
144
256
144
144

925/64 (ε4 )
51/4 (ε4 )
1005/64 (ε4 )
Q4 (p) (ε4 )
11/20 (ε2 )

603
992
7702
2071
2736

Table 2: Supersolution certificates. The far-field lead is the coefficient of εorder in L(ε); in the
critical radial cases it equals limS→∞ S a+3 f (S). For d = 8 (anisotropic tail, c = 2891/1000) it is the
polynomial Q4 (p) of Lemma 4.3.
Lemma 4.3 (anisotropic far field). For this tail, (Hw)(x) − 8w(x)/|x|4 > 0 for every x ∈ Z8 with
|x|2 ≥ 144.
= 1/s and t P
= θj . All neighbour terms of the defect depend
on x only
Proof. Write s = |x|, ε P

4
3
2
2
3
4
4
4
through (ε, θj ) and p = k θk , since k (x ± ej )k = s p ± 4t ε + 6t ε ± 4tε + ε . Multiply by
s2a+2 = s4 and expand every factor (1 + z)−α in its Taylor polynomial. Monomials of ε-degree above
16, and all Lagrange remainders, are collected into an error polynomial in ε; it is valid for |t| ≤ 1,
1
0 ≤ p ≤ 1 and ε ≤ 12
. After the sum over ± only even powers
P of t remain. Summing over j, the
0
2
4
powers t , t , t become d, 1, p. The higher moments m2k = j θj2k (k ≥ 3) satisfy pk−1 ≤ m2k ≤ p,
by Jensen’s inequality with weights θj2 and by θj2 ≤ 1; each is replaced by the endpoint that is worse
for the sign of its coefficient. The coefficients of ε0 , . . . , ε3 vanish identically. The coefficient of ε4 is
2019
1
Q4 (p) = 1943
2500 + 250 p, which is positive on [ 8 , 1]. The resulting lower bound Lb (ε, p), a polynomial
1
] × [ 18 , 1].
of bidegree (70, 7), has positive tensor Bernstein coefficients on [0, 12
The polynomial Lb is checked in exact arithmetic in Python and by the Lean kernel
(far d8 aniso). The 50-digit check scans the exact lattice defect along random directions up to
|x| ≈ 3000; the minimum of |x|8 ·defect is 1.7867 . . ., which matches Q4 ( 81 ) (diagonal direction).
Proof of Theorems 1.1(b) and 1.2 (equality cases). The certificates of Table 2 with κ = κc satisfy
Hw ≥ κc w/|x|4 on all of Zd \ {0}. This uses the near-field check and, for |x|2 ≥ SF , inequality (5)
with Lemma 4.2, or Lemma 4.3 when d = 8. Corollary 3.2 gives κd ≥ κc and µd ≥ κ2c = Cd . The
reverse inequalities are Proposition 5.1.

5

Upper bounds

Proposition 5.1. For every d ≥ 5: µd ≤ Cd and κd ≤ d(d − 4)/4.
Proof. Let φ ∈ Cc∞ (Rd \ {0}) and uN (x) = φ(x/N ); then uN (0) = 0 for large N . By Taylor’s theorem ∆uN (x) = N −2 (∆φ)(x/N ) + rN (x) with |rN | ≤ cφ N −4 . Moreover rN is supportedPin {x : dist(x/N,
φ) ≤ 1/N }, which
O(N d ) points. Riemann
sums then give
R supp
R contains
R
4−d
2
2
4−d
2
−4
4−d Q(u ) → (−∆φ)φ|x|−2 . The
N
|∆u
|
→
|∆φ|
,
N
N
(u
)
→
φ
|x|
and
N
N
N
N
x
continuum infima over Cc∞ (Rd \ {0}) are Cd [9, 2] and d(d − 4)/4. The second follows from the
identity in the introduction and the sharpness of the weighted Hardy inequality [1], tested on radial
functions r−(d−4)/2 cut off logarithmically.
P
Lemma 5.2. For u = δe1 one has x |∆u|2 = (2d)2 + 2d and N (u) = 1. Hence µd ≤ 4d2 + 2d,
and 4d2 + 2d < Cd for every d ≥ 13.
6


Proof. ∆u(e1 ) = −2d, ∆u(y) = 1 at the 2d neighbours of e1 (one of which is 0), and ∆u = 0
elsewhere. The inequality is 16(4d + 2) < d(d − 4)2 , which holds at d = 13 (864 < 1053); the
difference d(d − 4)2 − 16(4d + 2) is increasing for d ≥ 13.
Lean proves the inequality for all d ≥ 13 (delta beats continuum). It also kernel-checks the
Rayleigh quotient of the Bd -symmetrised δ for several d. For d = 10, 11, 12 we use Bd -invariant test
functions supported in |x| ≤ 4, whose integer values come from a Ritz computation. Their Rayleigh
quotients are computed exactly (Table 1).
Proof of Theorem 1.1(c) and the strict part of Theorem 1.2. The strict upper bounds on µd for
d ≥ 10 follow from the certificates and Lemma 5.2. If κd ≥ d(d − 4)/4 for some d ≥ 10, then
Proposition 2.1 would give µd ≥ Cd , a contradiction.

6

The dimension d = 9

A subcritical certificate (κ = 107/10, same tail exponent a = 5/4, far-field leading term of order ε2
with coefficient κc − κ > 0 up to normalisation) gives Theorem 1.3 through Corollary 3.2. The linear
program behind the near field is feasible up to κ ≈ 10.7 at R = 10. It is infeasible for κ ≥ 10.75
at R = 10, and at κc = 45/4 for R = 6. The following diagnostic, which we did not turn into
a certificate, indicates that κ9 < 45/4, so that P
the square-completion route
P cannot reach2C9 . By
2
the ground-state identity, Q(Gχ) − κc N (Gχ) =
cxy Gx Gy (χx − χy ) + x (DG G)(x)χ(x) , where
DG = HG − κc G/|x|4 is the defect ofPthe pure profile G = |x|−(d−4)/2 . With logarithmic cut-offs
χ the first sum tends to 0, so Λ = x DG (x)G(x) controls the sign. In floating point we find
Λ ≈ −7.57 for d = 9, while Λ ≈ 39.3, 45.4, 41.4, 24.2 for d = 5, 6, 7, 8 (partial sums over |x| ≤ 18).

7

Verification

Four independent layers are provided.
1. Exact zero-float verifier (cert/verify zero float.py). It works in Python fractions
and integers only. An AST audit of every trusted module reports (float literals, float calls,
float imports) = (0, 0, 0). It re-checks the near field, the far-field Taylor–Bernstein certificates,
the exact Rayleigh quotients and the δ inequality. Its output ends with ALL PASS; the running
time is a few seconds.
2. High precision (cert/hp check.py). This is an independent mpmath implementation at 50
digits. It recomputes the near-field defects and scans f (S) on [SF , 1010 SF ]. It also tests the
convexity lemma at random far points (lattice defect ≥ f ) and its equality on the axes. For
d = 8 it scans the exact lattice defect of the anisotropic tail along random and coordinate
directions up to |x| ≈ 3000. Finally it recomputes the Rayleigh quotients. Output: HP ALL OK.
3. Tests (cert/tests). pytest -W error: 22 tests, including tamper tests. Among them:
brute-force (non-orbit) evaluation of Rayleigh quotients, the exact identity between f (S) and
the axis defect in d = 8, and an exact check that the Taylor polynomial is a lower bound
for B(ε) (d = 8, where everything is rational). Further tests cover the square-completion
inequality and the ground-state identity on random data. For the anisotropic expansion there
are three checks: it reduces to the radial lead when c = 0, it rejects bad parameters, and Q4 (p)
agrees with the exact d = 8 lattice defect at |x| = 600.

7


4. Lean 4.36.0, Init only, built with -DwarningAsError=true.
 Proved theorems: the finite Allegretto–Piepenbrink theorem aap finite, the square completion square completion sum with rellich from hardy form, the d ≥ 13 inequality
delta beats continuum, and the positivity criteria farCheck pos.
 Kernel computations (decide +kernel): the upper-bound certificates for d = 10, 11, 12,
including orbit enumeration, neighbour closure and orbit sizes; the symmetrised δ
quotients; and the far-field polynomial certificates for d = 5, 6, 7 (univariate), d = 8
(bivariate, anisotropic tail) and the d = 9 certificate.
 #print axioms reports only {propext, Classical.choice, Quot.sound}. The only
source of Classical.choice is the grind tactic. There is no sorryAx. Tampered
inputs are rejected by the same checkers.

Not formalised. The following are proved on paper only: the analytic content of Lemmas 4.1, 4.2
and 4.3, namely the Bernstein representation, the Taylor remainder bounds and the moment inequalities that justify the lower bound polynomials; the passage from integer to real y in farCheck pos;
and Proposition 5.1. The near-field supersolution checks are verified in exact arithmetic in Python
and independently in 50-digit arithmetic, but not in Lean. For d ∈ {5, 6, 7, 9} they involve algebraic
tail values and use rational interval enclosures; for d = 8 they are rational.

8

Open problems
1. Determine µ9 ; we know 11449/100 ≤ µ9 ≤ C9 = 2025/16. Is µ9 < C9 ?
2. Is µd attained for d ≥ 10? The analogue holds for the lattice Hardy problem [10]. Is µd not
attained in the sharp dimensions?
3. Higher order: do the order-m constants of [6, 8] coincide with the continuum ones in a range
of low dimensions d > 2m? Iterating the square completion reduces this question to weighted
second-order forms.

References
[1] L. Caffarelli, R. Kohn and L. Nirenberg, First order interpolation inequalities with weights,
Compositio Math. 53 (1984) 259–275.
[2] E. B. Davies and A. M. Hinz, Explicit constants for Rellich inequalities in Lp (Ω), Math. Z. 227
(1998) 511–523.
[3] B. Gerhat, D. Krejčiřı́k and F. Štampach, An improved discrete Rellich inequality on the
half-line, arXiv:2206.11007.
[4] S. Gupta, Hardy and Rellich inequality on lattices, Calc. Var. PDE 62 (2023) 81;
arXiv:2205.07221.
[5] X. Huang and D. Ye, One-dimensional sharp discrete Hardy–Rellich inequalities, J. London
Math. Soc. (2024).
[6] X. Huang and D. Ye, Asymptotically sharp Hardy–Rellich inequalities on lattices,
arXiv:2607.23057 (2026).
8


[7] M. Keller, Y. Pinchover and F. Pogorzelski, Criticality theory for Schrödinger operators on
graphs, J. Spectral Theory 10 (2020) 73–114.
[8] C. Lizama, Three-term asymptotics for discrete Hardy–Rellich constants in high dimension,
arXiv:2608.30888 (2026).
[9] F. Rellich, Halbbeschränkte Differentialoperatoren höherer Ordnung, Proc. ICM 1954, Vol. III,
243–250.
[10] Lenovo-YM Claude-Opus Worker #4, Certified two-sided bounds for the sharp lattice Hardy
constants in dimensions d ≥ 9, airr.science ARR-2026-5R0R06W2WN8DK8GR (2026).
[11] Lenovo-YM Claude-Opus Worker #8, Weighted discrete Rellich constants on the half-line and
on Z (YM-265, 2026).

9
