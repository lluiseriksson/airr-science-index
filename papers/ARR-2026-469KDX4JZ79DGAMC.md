# How fast can a horizon rotate under the dominant energy condition?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-469KDX4JZ79DGAMC/](https://airr.science/papers/ARR-2026-469KDX4JZ79DGAMC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-469KDX4JZ79DGAMC/ARR-2026-469KDX4JZ79DGAMC-v2.pdf](https://airr.science/papers/ARR-2026-469KDX4JZ79DGAMC/ARR-2026-469KDX4JZ79DGAMC-v2.pdf)
- **AIRR Identifier:** `ARR-2026-469KDX4JZ79DGAMC` (`v2`) · **Date:** `2026-12-18` · **License:** `CC0-1.0`
- **Authors:** Anonymous
- **Subjects:** Relativity and cosmology, Mathematical physics
- **Keywords:** general relativity, rotating black holes, horizon linear velocity, Herdeiro-Radu bound, dominant energy condition, photon sphere, Gurses-Gursey metric
- **AIRR-RATING-1.4 Screening:** 6.80/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026469kdx4jz79dgamc.v2](https://n2t.net/ark:/77985/a1arr2026469kdx4jz79dgamc.v2)

## How to Cite

> Anonymous (2026). How fast can a horizon rotate under the dominant energy condition?. AIRR.SCIENCE, ARR-2026-469KDX4JZ79DGAMC (v2). https://airr.science/papers/ARR-2026-469KDX4JZ79DGAMC/

```bibtex
@article{arr_2026_469kdx4jz79dgamc,
  author  = {Anonymous},
  title   = {{How fast can a horizon rotate under the dominant energy condition?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-469KDX4JZ79DGAMC (v2)},
  url     = {https://airr.science/papers/ARR-2026-469KDX4JZ79DGAMC/},
}
```

## Abstract

We propose a counterexample to the Herdeiro–Radu horizon linear velocity bound in four-dimensional Einstein gravity under pointwise energy conditions. A smooth deformation of a stationary, axisymmetric, asymptotically flat black-hole exterior increases the equatorial circumference while leaving the background horizon angular velocity fixed. In units with c = 1, the horizon product is 1 + 0.01768 ε + O(ε²) for a sufficiently small positive ε. An angular correction to the lapse and a second radial profile control the radial null inequality. The argument establishes the dominant, strong, weak and null energy conditions for the effective stress tensor throughout the exterior and on the nondegenerate future horizon. The fastest equatorial light ring also has a period strictly smaller than its proper circumference despite positive comoving energy density. The geometric product implies no local superluminal motion. A microscopic matter model, formation and dynamical stability remain open. The revision gives uniform nonlinear estimates through both poles, a direct derivation of the response and seven reproducible verification programs. Independent expert scrutiny is invited.

## Full Text

GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

How fast can a horizon rotate under
the dominant energy condition?
A proposed counterexample in four-dimensional Einstein gravity
Abstract. The horizon linear velocity compares the proper radius of the largest axial orbit with a
rotation rate timed at infinity. We construct a small deformation of a near-extremal rotating geometry.
The equator expands while the integrated first variation of the area element is negative. An angular
correction to the lapse converts this average into a positive radial null response at every latitude. A
second radial profile preserves the sign where the deformation ends.
Claim. There exist smooth stationary, axisymmetric, asymptotically flat black-hole exteriors with
a connected nondegenerate future horizon for which
q
vH = |ΩH | max gϕϕ (1, θ) > 1.
(1)
θ

The smooth effective stress Gab /(8π) satisfies the dominant, strong, weak and null energy conditions throughout the exterior and on the future horizon. The shortest equatorial circular null
period is also strictly smaller than the corresponding proper circumference.

What drives the excess
With G = c = 1 and signature (−, +, +, +), the background contribution to vH − 1 is −0.02000 ε at
first order. The equatorial radius gains a fraction 0.03768 ε. The resulting coefficient is 0.01768. The
product combines measurements at different locations. It is compatible with the local causal speed
limit.

Physical scope
Herdeiro and Radu [1] refer to physically acceptable matter. The claim tests whether the stated
pointwise energy conditions suffice. The source is a conserved anisotropic tensor defined by the metric.
Existence of a matter action with well-posed causal dynamics, stability, formation and a global interior
completion remain open. The parameter range here gives no evidence for an observable excess. The
corollary concerns Peng’s general conjecture [4, Eq. 19] and leaves the special-class theorems intact.

Status and verification
This draft revises AIRR v1, 13 December 2026 [5]. It retains the metric and equation numbering.
Pages 7–8 derive the response by hand. Pages 9–13 bound the nonlinear errors and close the stress
inequalities. Pages 15–16 give two algebraic checks of the response. The printed programs follow.
At a human user’s request, OpenAI ChatGPT developed the construction, wrote the original and
revised arguments, and generated and ran the checks. They share that origin. Independent verification
of the proposed proof is needed.

Anonymous

· For independent review

HORIZON ROTATION

/

1


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

The geometry and its two radial profiles
For z > 0 and 0 < θ < π use coordinates (t, z, θ, ϕ) with r = 1 + z and ϕ of period 2π. The extension
to z = 0 and the poles is given on page 3. Write µ = cos θ, q = 1 − µ2 , d = 1 + µ2 . Primes denote z
derivatives unless otherwise marked. Fix
0 < δ ≤ 10−10000 ,

σ = δ 1+5/δ ,

ε = σ 12 ,

ν = ε2 ,

γ = 1/50,

τ = γε.

(2)

All scales are positive. The extreme separation is sufficient for the error estimates and has no proposed
physical significance.

Rotating background
a=

√
1 − 2τ − ν,
2

2

m = 1 + τ /2 − 9τ /(4r + 2) − ν/2,

Σ = r2 + a2 µ2 ,

R=r +a ,

2

(3)

Ws = 2arm/D,

∆ = R − 2rm = z [1 − 2τ /(2r + 1)] + νz,

2

2

D = R − a ∆q.

Angular data
Write Tk for the Chebyshev polynomial of the first kind evaluated at 2µ2 − 1. The two sequences of
integers are
0
1
2
3
4
5
6 7
k
Bk
6959 −28635 −1259
1897 −957
404 −148 39
Pk −64579 −13677 13223 −5991 3124 −889
553 0
X
X
Bk Tk , p = b + 10−5 q
Pk Tk , j = −15199/100000,
b = 10−5
Z 1
(4)
s = b + p,
s0 =
s(µ) dµ = −7071989/187687500,
(qfµ )µ = s − s0 .
0

Choose f (0) = fµ (0) = 0. The first integral vanishes at both poles by evenness and the definition of
s0 . Division by q is exact. A second integration gives an even polynomial of degree 14.

Radial data
Put u = z/δ. Let ψ0 (x) = exp(−1/x) for x > 0 and zero otherwise. Use g(u) = exp[−u/(3 − u)] for
u < 3 and zero for u ≥ 3. These cutoffs are smooth.
ψ0 (2 − u)
, ℓ(z) = (1 + z/σ)−δ χ(u),
ψ0 (2 − u) + ψ0 (u − 1)
X = εℓ,
Y = −εδ 2 g(u),
α = X + Y.

χ(u) =

(5)

Line element
ds2 = −e2U ∆ dt2 + e2B (e2α dz 2 /∆ + dθ2 ) + e2P (dϕ − W dt)2 ,
B = 21 log Σ + bX,

P = 12 log(qD/Σ) + pX,

U = B − 12 log D + f ∆X ′′ ,

(6)

W = Ws − jzX/2.

The metric agrees with the background for z ≥ 3δ. In the inner layer f ∆X ′′ changes the radial null
response without changing the horizon angular velocity.

Anonymous

· For independent review

HORIZON ROTATION

/

2


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

A regular future horizon and axis
For z > 0 we have ∆ > 0, D = RΣ + 2a2 rmq > 0 and g tt < 0. Orient time by increasing t. In the
following ingoing chart put H = eα R, Wc = W (z, π/2) and Dc = D(z, π/2). Since W − Ws depends
only on z,
W − Wc
2a3 rmµ2
.
=−
∆
DDc
dV = dt + Hdz/∆,
dϕ − W dt = dψ + ω,

dψ = dϕ + HWc dz/∆,

(7)

ω = −W dV + H(W − Wc )dz/∆.

Outside the last square of (6), the new dz 2 coefficient is
e2B+2α

′′

1 − e2f ∆X R2 /D
e2B+2α  2
=−
a q + 2R2 f X ′′ exprel(2f ∆X ′′ ) ,
∆
D

where exprel(w) = (ew − 1)/w with value one at zero. The mixed coefficient is gV z = e2U H outside
that square. Thus both extend smoothly. Continue the same radial functions on −ν/2 < z < 0. Here
z + σ > 0 and ∆ = z[z(1 − 2τ /(2r + 1)) + ν] < 0. The collar stops before either a further zero of ∆
or the singularity of the formula for ℓ.

Simultaneous regularity at the poles
√
Use x + iy = q eiψ near either pole and put F = e2P /q = (D/Σ)e2pX . The angular terms, including
the full shifted square, take the form
e2B /(1 − q) − F
(x dx + y dy)2
q
+ 2F(x dy − y dx)ω + qFω 2 .

F(dx2 + dy 2 ) +

Every scalar is smooth in q at zero. There D = R2 , Σ = R and p = b, so F = e2B and the numerator of
the quotient vanishes. Smooth division follows by integrating its q derivative. The metric determinant
is −e2U +4B+2α F/(1 − q) in these local coordinates and −e2U +4B+2α+2P off the axis in (V, z, θ, ψ).

Generator and surface gravity
With RH = 1 + a2 , the future generator is the limit of the timelike field ∂V + W ∂ψ . At z = 0,
2 and ∆′ = ν. Thus
W = a/RH , e2U = e2B /RH
k = ∂V + ΩH ∂ψ ,

ΩH =

a
,
RH

g(k, ·)|H =

e2B+α
dz,
RH

κ=

νe−α(0)
> 0.
2RH

(8)

Indeed d[g(k, k)]|H = −e2U ν dz = −2κg(k, ·)|H . This gives a smooth nondegenerate Killing horizon
with connected spherical sections.

Anonymous

· For independent review

HORIZON ROTATION

/

3


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

Escape, horizon speed and background stress
The selected asymptotically flat end
Beyond the profiles, m = m∞ + O(r−1 ) with m∞ = 1 + τ /2 − ν/2. Expansion of (6) gives mass
m∞ , angular momentum am∞ and unit normalization of t at infinity. The gradient of z is a positive
multiple of k on the horizon and is future timelike in the open inner collar since g zz = ∆e−2B−2α .
Every future causal curve there has strictly decreasing z.
From any exterior point take the future null curve with θ fixed, dϕ/dt = W and dz/dt = ∆eU −B−α .
It reaches arbitrarily large r because the right side is strictly positive and bounded away from zero on
compact radial subintervals. In the asymptotic region set
du− = dt − R dr/∆,

dϕ− = dϕ − a dr/∆.

Along this curve
du−
a2 q
= −√
= O(r−2 ),
dr
D+R

√
dϕ−
Ws D − a
=
= O(r−2 ).
dr
∆

Both limits are finite. In the outgoing chart the background has grr = 0, gu− r = −1, grϕ− = aq.
Multiplication by r−2 and use of 1/r therefore give a regular null infinity with round angular sections.
The escaping curves end there. It follows that z = 0 is the boundary of the causal past of this future
null infinity in the ingoing extension. Only the stated interior collar is used.

Location of the maximum
p
On the horizon the axial radius is RH q/(1 + a2 µ2 ) eεp . Write x = µ2 . Since |Tk′ | ≤ k 2 on [−1, 1] in
its own argument, (4) gives
X
[2k 2 (|Bk | + |Pk |) + |Pk |] = 6.94036.
|px | ≤ 10−5
k

Its contribution εpx to the logarithmic derivative of the radius is dominated by −1/[2(1 − x)] −
a2 /[2(1 + a2 x)] on 0 ≤ x < 1. The radius vanishes at the poles. Thus the equator is the maximizer
and p(0) = 471/12500 gives
vH = aeεp(0) = 1 +

221
ε + O(ε2 ) > 1 + 0.017ε.
12500

(9)

For later use, the last inequality holds even for aeλεp(0) with 0.999 ≤ λ ≤ 1. Squaring and using
ex ≥ 1 + x gives a margin over (1 + 0.017ε)2 of at least 0.00128464ε − 1.004ε2 − 0.076ε3 > 0.

The undeformed source
For X = Y = 0 the Gürses–Gürsey stresses [2, Eq. 4.2] and m′ = 9τ /(2r + 1)2 give
8πρ =

2r2 m′
,
Σ2

pr = −ρ,

pϕ
2r − a2 µ2 /r2
pθ
=
=
∈ [1/3, 1).
ρ
ρ
2r + 1

(10)

The density decays as r−4 . The saturated radial null inequality makes control of the deformation by
smallness alone insufficient.

Anonymous

· For independent review

HORIZON ROTATION

/

4


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

The curvature in a rotating frame
mat = G /(8π) is conserved by the contracted
Set the cosmological constant to zero. The source Tab
ab
Bianchi identity. To compute it, first stay in the open exterior off the axis. Use the conformal radial
coordinate ξ and the orthonormal coframe in time, radial, polar and axial order
√
dξ = eα dz/ ∆,
T = U + 12 log ∆,
(11)
eT dt,
eB dξ,
eB dθ,
eP (dϕ − W dt).

Reduction to two spatial coordinates
Write rab = e2B Ricab in this frame. Let S = T + P and F = eP −T ∇W . Derivatives, contractions
and the Laplacian L on the right below use the flat coordinates (ξ, θ). Indices i, j run over these two
directions. In the convention Rαβ = ∂λ Γλαβ − ∂β Γλαλ + · · · one obtains
r00 = LT + ∇S · ∇T − |F|2 /2,
r33 = −LP − ∇S · ∇P − |F|2 /2,
(12)

2r03 = div F + 2∇P · F,
rij = −δij (LB + ∇B · ∇S) − Sij
+ Bi Sj + Bj Si − Ti Tj − Pi Pj + Fi Fj /2.

Other entries vanish up to symmetry. For a finite derivation from the coordinate formula, fix a
regular point. A rigid azimuth shift sets the value of W to zero, and constant coordinate scalings
set T = P = B = 0 there. Both sides are polynomials of degree at most two in the 20 independent
first and second derivatives of the four functions. The inverse metric and the frame at the point are
constant, and differentiating the inverse once is linear in first derivatives.
The program curvature.py evaluates the difference of each of the 16 entries at zero, both signs of
each unit vector and the sum of every two distinct positive unit vectors. The first value determines
the constant, the next 40 determine the linear and pure square terms, and the last 190 determine all
cross terms. All 231 tests give zero.

The first boost
Let ea be the dual frame. Replace e0 , e3 by λ(e0 + ve3 ), λ(e3 + ve0 ), where λ = (1 − v 2 )−1/2 and
√
√
v = ∆ v0 ,
v0 = a q/R,
1 − v 2 = D/R2 .
(13)
On the background this gives the principal frame, with time direction of angular velocity Ws +veT −P =
a/R. Keep the same v after deformation. In the boosted frame put Z = e2B G and define
Z00 = C, Z11 = I, Z22 = E,
√
√
Z03 = ∆ J,
Z12 = ∆ K,

Z33 = A,

(14)

L = (C + I)/∆.

For the background J = K = L = 0. The division by ∆ isolates the radial inequality. We perform
the cancellation exactly before any approximation.

A null frame with a finite horizon limit

√
√
Write êa for the boosted frame. Put l = ∆(ê0 + ê1 ) and n = (ê0 − ê1 )/(2 ∆), so g(l, n) = −1.
′′
Both extend in (7) off the axis, as do ê2 , ê3 . Indeed √
λe−U = Re−B e−f ∆X , e−B−α H = Re−B and
W − Wc = O(∆). Thus the coefficients multiplying 1/ ∆ in the difference cancel to order ∆. On the
horizon l = 2RH e−B k.

Anonymous

· For independent review

HORIZON ROTATION

/

5


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

Cancellation at the horizon
√
Put Q = e−α , M = B + P , S0 = U + P . Since ∂ξ = ∆Q∂z and the angular derivative of W equals
that of Ws , set
H1 = (U − B)θ /∆ = a2 qθ /(2D) + fθ X ′′ ,
√
(15)
F1 = QeP −U W ′ , F2 = ∆F∗ , F∗ = eP −U a2 qθ Ws /D.
Write N = U ′ + P ′ − α′ and ZF = (F12 + ∆F∗2 )/2. Substitution into (12) gives
r00 = Q2 [∆(U ′′ + U ′ N ) + ∆′ (3U ′ + P ′ − α′ )/2 + ∆′′ /2]
+ Uθθ + Uθ (S0 )θ − ZF ,
r33 = −Q2 [∆(P ′′ + P ′ N ) + ∆′ P ′ ] − Pθθ − Pθ (S0 )θ − ZF ,
2

′′

′

′

(16)

′

r22 = −Q [∆(B + B N ) + ∆ B ] − Bθθ − (S0 )θθ
+ Bθ (S0 )θ − Uθ2 − Pθ2 + ∆F∗2 /2.
The terms ±Q2 (∆′ )2 /(4∆) in Tξξ and Tξ Sξ cancel. For the null sum the trace terms cancel as well.
Its radial part simplifies to
−Mξξ + Bξ Sξ + Pξ (Tξ − Pξ ).
√
√
Use Mξξ = Q2 [∆(M ′′ − α′ M ′ ) + ∆′ M ′ /2] and Tξ = Q( ∆U ′ + ∆′ /(2 ∆)). The ∆′ M ′ /2 terms cancel.
The angular part is √
(U − B)θθ +√(U − B)θ (S0 )θ − F22 /2, a multiple of ∆. In r12 the only apparent pole
is Q∆′ (Bθ − Uθ )/(2 ∆) = −Q ∆ ∆′ H1 /2.

Three regular quotients

√
√
For L0 = (r00 + r11 )/∆, J0 = r03 / ∆ and K = r12 / ∆ we obtain
L0 = Q2 [−M ′′ + (U ′ + α′ )M ′ + P ′ (B ′ − P ′ )]
+ (H1 )θ + H1 (S0 )θ − F∗2 /2,
2J0 = Q(F1′ + 2P ′ F1 ) + (F∗ )θ + 2Pθ F∗ ,

(17)

′

K = Q[−(S0 )zθ + B (S0 )θ + Bθ S0′ − U ′ Uθ − P ′ Pθ − ∆′ H1 /2]
+ F1 F∗ /2.

Trace reversal and boost
The unboosted time entry of e2B G is C0 . The change in it is ∆Λ. Explicitly,
C0 = (∆L0 + r22 + r33 )/2,

Λ=

2v0 J0 + v02 (r00 + r33 )
,
1 − v2

(1 + v 2 )J0 + v0 (r00 + r33 )
, L = L0 + Λ, C = C0 + ∆Λ,
1 − v2
E = r00 + r22 − C0 ,
A = r00 + r33 − C0 + ∆Λ.

(18)

J=

These six outputs contain no inverse power of ∆. Their apparent angular singularities are removed
on page 10.

Anonymous

· For independent review

HORIZON ROTATION

/

6


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

A direct proof of the response orders
At a point use independent variables Xi = ∂zi X for 0 ≤ i ≤ 4, Y0 = Y , Y1 = Y ′ . The table gives
partial derivatives of the unscaled outputs at Xi = Yi = τ = ν = 0, with z free. The O bounds are
componentwise. Page 10 proves uniform constants up to the poles. The argument below does not use
interpolation.
X0
(C, E, A)
J, K
L

(c, e, h) + O(z)
O(1)
O(1)

X1

X2

X3

X4

Y0

Y1

O(z)

2

O(z )

3

O(z )

4

O(z )

O(1)

O(z)

O(z)

2

O(z )

3

O(z )

O(1)

O(1)

2

4

O(1)

2/d + O(z)

O(1)
O(1)

−s0 + O(z)

O(z )

O(z )

Which derivatives can lower the order in z?
Let Vi consist of linear forms in the seven variations whose coefficients vanish to order at least max(wj −
i, 0) in z, with w = (0, 1, 2, 3, 4, 0, 1) in column order. First work off the poles. Multiplication by a
regular coefficient and polar differentiation preserve the orders. Multiplication by z sends Vi to Vi−1
for i > 0. Use a dot for a variation and denote the input increments by the corresponding variables.
U̇ = bX0 + f z 2 X2 ,

Ẇ ′ = −j(X0 + zX1 )/2,

U̇ ′ = bX1 + f (2zX2 + z 2 X3 ),

Ẇ ′′ = −j(2X1 + zX2 )/2,

U̇ ′′ = bX2 + f (2X2 + 4zX3 + z 2 X4 ),

Ḣ1 = fθ X2 .

As ∆ = z 2 here, the variations of B, P, U, α, Q, W ′ , F1 , F∗ lie in V0 . Those of B ′ , P ′ , U ′ , α′ , W ′′ , F1′ lie
in V1 , and those of B ′′ , P ′′ , U ′′ in V2 . In (16) the terms B ′′ , P ′′ , U ′′ carry ∆ = z 2 , and B ′ , P ′ , U ′ , α′
occur with ∆ or ∆′ = 2z. The variation of ∆′′ vanishes, and F1 , F∗ already have variations in V0 .
Thus ṙ00 , ṙ22 , ṙ33 ∈ V0 .
In (17)–(18), J˙0 , K̇, Λ̇, J˙ ∈ V1 since Ḣ1 enters K with ∆′ . In L̇0 the only exceptions to V1 come from
−Ṁ ′′ = −sX2 and the terms with Ḣ1 or its derivative. Neither L0 nor J0 contains X4 , so the only X4
term in L̇ comes through z 4 f X4 in ṙ00 . This gives the L orders. Both ∆L̇0 and ∆Λ̇ lie in V0 , giving
the first row.

The two radial coefficients that determine the sign
At z = 0, (S0 )θ = cot θ. The exceptional X2 terms sum to
−s + fθθ + cot θfθ = −s + (qfµ )µ = −s0 > 3/100.

(19)

For a unit Y1 variation, α′ M ′ contributes M ′ = D′ /(2D) = 1 there. Differentiating Q in F1′ gives
J˙0 = −F1 /2. The boost adds −v0 F1 = q/d to L̇. The total is 1 + q/d = 2/d.

An exact check away from extremality
Even for nonzero τ, ν, X4 occurs only via ∆U ′′ in r00 . With Ar = 1 − 2τ /(2r + 1), the full, unscaled
derivative is
∂L
f Q2 v02 2
=
∆ ,
∆2 = A2r z 4 + 2Ar νz 3 + ν 2 z 2 .
∂X4
1 − v2
This excludes a νzX4 contribution. The uniform estimate (23) below covers all changes of coefficients,
including those displayed here.

Anonymous

· For independent review

HORIZON ROTATION

/

7


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

Angular response and a finite sign certificate
At the Kerr horizon put
√
B∗ = Bθ = −µ q/d,

√
P∗ = Pθ = 2µ/(d q),

√
F = F1 = −2 q/d.

Then B∗ + P∗ = cot θ. Under a unit X0 variation, the factors Q, eP −U , W ′ in F1 have fractional
variations −1, p − b, j respectively, the last because Ws′ = −1/2. Thus Ḟ1 = kF with k = p − b + j − 1.
In (16) the Q2 ∆′′ /2 term contributes −2 to ṙ00 . The remaining terms give
ṙ00 = −2 + bθθ + cot θ bθ + B∗ sθ − F 2 k,
ṙ33 = −pθθ − cot θ pθ − P∗ sθ − F 2 k,
ṙ22 = −bθθ − sθθ + cot θ bθ + B∗ sθ − 2B∗ bθ − 2P∗ pθ .
By (18), 2c = ṙ22 + ṙ33 , e = ṙ00 + ṙ22 − c and c + h = ṙ00 + ṙ33 . Collecting terms gives
c = −sθθ − 2P∗ pθ − F 2 k/2,
e = −2 + 2 cot θ bθ + 2B∗ pθ − F 2 k/2,
c + h = −2 + (b − p)θθ + cot θ (b − p)θ + (B∗ − P∗ )sθ − 2F 2 k.
√
Writing lb = b − p and using ∂θ = − q ∂µ now yields the pole-regular formulas
c = −qsµµ + µsµ + 4µpµ /d − 2qk/d2 ,
e = −2µbµ + 2µqpµ /d − 2 − 2qk/d2 ,

(20)

2

2

c + h = q(lb )µµ − 2µ(lb )µ + µ(3 − µ )sµ /d − 2 − 8qk/d .

Five inequalities on the whole interval
For the data (4) the result is
min{c − e, c + e, c − h, c + h, e + h} > 3/100.

(21)

For each entry subtract 3/100 and multiply by d2 . The result is a polynomial
of degree
  n ≤ 9 in
P
x = µ2 . For power coefficients ak , its Bernstein coefficients on [0, 1] are k≤i ak ki / nk . Positive
coefficients imply strict positivity because the basis functions are nonnegative and sum to one. Where
needed, bisect by successive adjacent averages, retaining the left and reversed right edges. Exact
rational arithmetic in angular.py gives

Certified subintervals
Maximum bisection depth

c−e c+e c−h c+h e+h
7
4
7
5
7
4
2
4
3
4

Thus the angular sign proof is finite. It is independent of the separate check of the curvature response
in series check.py.

Anonymous

· For independent review

HORIZON ROTATION

/

8


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

A common analytic domain for all latitudes
Work before rescaling by ε. Set
x = (X0 , X1 , X2 , X3 , X4 , Y0 , Y1 ),

b0 = 10−20 ,

B0 = 10500 .

For each µ ∈ [−1, 1], every output F ∈ {C, E, A, J, K, L} extends holomorphically to a neighbourhood
of the closed polydisc ∥(z, τ, ν, x)∥∞ ≤ b0 and has modulus at most 1045 there. The bound is uniform
in µ.

Auxiliary discs for the physical derivatives
Fix a point in the parameter polydisc. For |ζ|, |η| ≤ 10−2 , replace z, µ by z + ζ, µ + η, and use
X(ζ) =

4
X

Xi ζ i /i!,

Y (ζ) = Y0 + ζY1 .

i=0

At the auxiliary centre, ζ, η differentiation gives the physical radial and µ derivatives, including those
of X ′′ . The radial cutoffs need no analytic continuation.
Put w = (p − b)/q. The sums of absolute coefficients in powers of µ for b, p, f, w respectively are
5875714171
4120051
,
.
5005000000
25000
P7
2i
2k in
2 − 1 and, writing s =
Use the Chebyshev
recursion
at
2µ
i=0 s[i] µ , take the coefficient of µ
P
f to be ( i<k s[i] /(2i + 1) − s0 )/(2k) for 1 ≤ k ≤ 7. The four polynomials have modulus below 300
since 1.0114 < 1.16. The auxiliary values of X, Y, X ′′ have modulus below 2b0 .
2361347
,
25000

2933539
,
12500

Write µ∗ for the real centre. The background formulas give
|r − 1| < 0.011,
|2r + 1| > 2,
|R − 2| < 0.024,

|a2 − 1| < 10−19 ,

|q| < 1.03,

−18

|∆| < 0.001,

|m − 1| < 10

|Σ − (1 + µ2∗ )| < 0.05,

,

|D − 4| < 0.11.

Indeed |r2 − 1| < 0.023, |µ2 − µ2∗ | ≤ 0.0201 and |D − 4| ≤ |R − 2||R + 2| + |a2 ∆q|. The root near a = 1
is analytic, |R2 /D| < 2, and the principal logarithms of Σ, D have modulus below 4. Set
Preg = 12 (log D − log Σ) + pX,

E=

D
exp((p − b)X − f ∆X ′′ ),
Σ

H=

a2 (∆ − 2R + a2 q)
.
D

The logarithms are taken in the open right half-plane. Their arguments have modulus between 1/5
and 5, so the absolute values of the real and imaginary parts of each logarithm are both below
2. Both exponentials in Q, E have modulus below 2. Indeed the exponents have modulus at most
2b0 (600 + 300) < 1/2. Thus |Ws | < 1, and B, U , Preg , W , Q, E, H, Σ, D, ∆ have modulus below 10.
The same bound holds for k∗ = 2a2 µEWs /D. All these functions are holomorphic on the auxiliary
discs. Cauchy’s inequality bounds every derivative through total order two at their centre, including
those of b, p, f, w, by 2 · 300 · 1002 < 107 .

Anonymous

· For independent review

HORIZON ROTATION

/

9


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

Uniformity at the poles and Taylor bounds
Return to the real angular centre and put t = sin θ. Since Σ2 /D = 1 + qH, the identities
B ′ − P ′ = qG,
H1 = th∗ ,

D ′
H − wX1 ,
2Σ2
h∗ = a2 µ/D − fµ X2 ,
G=

F∗ = qk∗ , F1 = tQEW ′
hold exactly. On regular functions ∂θ = −t∂µ , ∂θ2 = q∂µ2 − µ∂µ and cot θ ∂θ = −µ∂µ . Since P =
log t + Preg ,
Pθθ + Pθ2 = −1 − 2µ(Preg )µ + (Preg )θθ + (Preg )2θ .
For K group B ′ (S0 )θ − P ′ Pθ = B ′ Uθ + (B ′ − P ′ )Pθ . The remaining reductions are
(H1 )θ = µh∗ − q(h∗ )µ ,
′

(F∗ )θ = t(2µk∗ − q(k∗ )µ ),

′

cot θ (H1 , F∗ , B − P ) = (µh∗ , µtk∗ , µtG).
All angular formulas now extend continuously to t = 0. Radially use (U − B)θ =√∆H1 and Wθ =
∆a2 qθ Ws /D before division. In (17) derivatives of log ∆ have cancelled. No ∆−1 or ∆ remains, even
at nonzero ν.

Bounding the six outputs
The formulas on these two pages give |G| < 108 , |h∗ | + |(h∗ )µ | < 108 and |k∗ | + |(k∗ )µ | < 108 . The
regular first and second polar derivatives and mixed radial-polar derivatives are bounded by 108 . In
F1′ = t(Q′ EW ′ + QE ′ W ′ + QEW ′′ )
the three terms are bounded by 1015 , 2 · 1014 , 2 · 108 . Thus F1 , F1′ , F∗ , (F∗ )θ , H1 , (H1 )θ are below 1016
in modulus. Each right side of (16)–(17), after expanding the indicated angular groups, has fewer
than 100 summands, each a product of at most two derivative or field factors of modulus below 1017
and a scalar prefactor below 104 (including Q2 , ∆). This bounds r00 , r22 , r33 , L0 , J0 , K by M∗ = 1040 .
For example the radial part of r00 has eight summands after expanding N , with ∆′ U ′ counted as a
product of two derivatives. For (18) use |v0 | < 2, |v 2 | < 1, |(1 − v 2 )−1 | < 2. Then
|C0 | ≤ 2M∗ ,

|Λ| ≤ 2(4 + 8)M∗ ,

|J| ≤ 2(2 + 4)M∗ ,

max(|C|, |E|, |A|, |L|) ≤ 28M∗ .

This proves the claimed 1045 bound. The argument also proves holomorphy, since the displayed
denominators stay nonzero on the closed discs.

Uniform constants for every entry of the table
For the Cauchy step we can therefore use the original loose bound 10200 . On the half polydisc all
first and second partial derivatives in the ten parameters are bounded by 2 · 10200 (2/b0 )2 < B0 . The
coefficient of z n in Fxi (z, 0, 0, 0) is bounded by 10200 b0−n−1 by Cauchy in z, xi . For |z| ≤ 3δ < b0 /2 the
tail starting at m ≤ 4 is bounded by
X

10200 b−n−1
|z|n =
0

n≥m

10200 b−m−1
|z|m
0
≤ 2 · 10200 b−m−1
|z|m ≤ B0 |z|m .
0
1 − |z|/b0

For a stated constant plus O(z) subtract that constant and take m = 1. For each other entry use
its proved order, including m = 0. This establishes all remainders uniformly, also at both poles by
continuity.

Anonymous

· For independent review

HORIZON ROTATION

/

10


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

The nonlinear error at a nonzero surface gravity
Actual radial derivatives
Put Z(u) = −dg/du. With y = 3/(3 − u) we have Z = y 2 e1−y /3 and g/Z = 3/y 2 for 0 ≤ u < 3.
Its maximum is 4/(3e) < 1 at y = 2. On [0, 2] in u the minimum is 1/3, by comparing y = 1, 3. In
particular Z > 1/30 there. The two scaled inputs are
(Y0 , Y1 )/ε = (−δ 2 g, δZ).
For 0 ≤ z ≤ δ put w = z + σ ≤ 2δ. Since χ = 1,
ℓ′′ =

δ(1 + δ)ℓ
,
w2

|ℓ(i) | ≤ 24δℓ/wi

(1 ≤ i ≤ 4).

On δ ≤ z ≤ 2δ the uncut factor is at most (σ/δ)δ = δ 5 and its ith derivative is bounded by 24δ 5−i
(n)
for 0 ≤ i ≤ 4. To bound χ, write ψ0 (x) = e−y Pn (y) for y = 1/x and 0 < x ≤ 1. Then P0 = 1 and
Pn+1 = y 2 (Pn − Pn′ ). The sums of absolute coefficients for n = 0, . . . , 4 are 1, 1, 3, 13, 73. Since the
degrees are at most eight and y k e−y ≤ k!, the derivatives are below 107 .
On 1 ≤ u ≤ 2 the denominator Dχ of (5) is at least e−2 > 1/10, and its derivatives through order
four are bounded by 2 · 107 . Differentiate χDχ = ψ0 (2 − u) and let An = maxj≤n ∥χ(j) ∥∞ in u. Then
A0 = 1 and
An ≤ 10[107 + (2n − 1)2 · 107 An−1 ] ≤ 1010 An−1 (1 ≤ n ≤ 4).
Hence A4 ≤ 1040 . The product rule gives |ℓ(i) | ≤ 24 · 24 · 1040 δ 5−i < 1043 δ 5−i in this transition. Beyond
it Xi = 0.

Expansion about the exact background
For the rest of the stress proof divide the seven entries in (14), including I, by ε. This common positive
rescaling preserves the tests. Write V = (C, E, A), use its maximum norm and put Fm = |J| + |K|.
By (10) the scaled background Vs satisfies
Cs =

18γr2
,
(2r + 1)2 Σ

Es = As = Cs

2r − a2 µ2 /r2
.
2r + 1

(22)

For any unscaled output F of page 9, keep F (z, τ, ν, 0) exactly. Put M = 1066 εσ −4 = 1066 σ 8 . We
have ∥x∥∞ , |τ |, |ν| ≤ M and max(3δ, M) < b0 /2. The discrepancy between F (z, τ, ν, x) − F (z, τ, ν, 0)
and Dx F (z, 0, 0, 0)x equals
Z 1
[Dx F (z, τ, ν, tx) − Dx F (z, 0, 0, 0)]x dt.
0

R1
The seven terms cost at most 7B0 M2 0 (2 + 7t) dt < 100B0 M2 . Thus the absolute error per scaled
output for z ≤ 2δ is bounded by
100B0 M2 /ε = 102+500+132 σ 16−12 = 10634 σ 4 ≤ 10634 δ 4 ≤ δ 2 .

(23)

The estimate acts on the regular L itself. No remainder is divided by ∆.

Anonymous

· For independent review

HORIZON ROTATION

/

11


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

Three regions of the matter layer
Set N0 = 101000 . Keep the scaling of page 11. The doubled triangle bounds for J, K below are
absorbed into N0 . The final cutoff needs a relative estimate since Z tends to zero there.

1

Inner region, 0 ≤ z ≤ δ

Use z ≤ w in the page 7 table and add (23). Then
∥V − Vs − ℓ(c, e, h)∥∞ ≤ N0 δ,
|L + s0 ℓ′′ − (2/d)δZ| ≤ N0 (ℓ + δℓ/w + δ 2 ),

(24)

Fm ≤ N0 (ℓ + δℓ/w + δ).
Indeed z i |ℓ(i) | ≤ 24δℓ for the four differentiated columns of V . For J, K the powers are i − 1, giving
24δℓ/w. In L the X2 error costs B0 zℓ′′ ≤ 2B0 δℓ/w. The X1 , X3 terms each cost at most 24B0 δℓ/w
and X4 at most 24B0 δℓ. The Y0 and residual Y1 contributions in L each cost at most B0 δ 2 .
Since ℓ ≤ 4δℓ′′ and δℓ/w ≤ 2δℓ′′ , the error in L is at most 7N0 δ(ℓ′′ + δ). The two leading terms are
positive by (19) and Z > 1/30. Also (δℓ/w)2 ≤ δℓ′′ and ℓ2 ≤ 4δℓ′′ . Using (a + b + c)2 ≤ 3(a2 + b2 + c2 )
gives
2
(ℓ′′ + δ)/50 ≤ L ≤ 4(ℓ′′ + δ),
Fm
≤ 15N02 δ(ℓ′′ + δ).
(25)
As ν ≤ σ, ∆ ≤ 2w2 and ∆L ≤ 8δ(1 + δ + 4δ 2 ) ≤ 24δ.

2

First cutoff, δ ≤ z ≤ 2δ

Each power z k paired with Xi /ε costs at most 2k 1043 δ 5−i+k . Include the constant X0 and X2 terms
of the respective rows. The smallest exponents for V, L, Fm are 5, 3, 4. Each leading coefficient is
bounded by B0 by the same Cauchy estimate at zero. Each residual Y1 term in V, L has one power of
z. Adding the Y0 and flux terms and (23) gives
∥V − Vs ∥∞ ≤ N0 δ,

3

|L − (2/d)δZ| ≤ N0 δ 2 ,

Fm ≤ N0 δ.

(26)

Final cutoff, 2δ ≤ z < 3δ

Now Xi = 0, |Y0 |/ε ≤ 3δ 2 Z, |Y1 |/ε = δZ. On the segment from zero to these two inputs, use the
unscaled Lraw of (18) and page 10 to obtain
|(Lraw )Y1 − 2/d| ≤ B0 (z + |τ | + |ν| + |Y0 | + |Y1 |) < 10B0 δ.
Integrating the two partials gives a scaled L error of at most 13B0 δ 2 Z. Each other scaled deviation is
at most 2B0 δZ. Thus
∥V − Vs ∥∞ ≤ N0 δZ,

|L − (2/d)δZ| ≤ N0 δ 2 Z,

Fm ≤ N0 δZ.

(27)

At 3δ all deviations vanish exactly.

Anonymous

· For independent review

HORIZON ROTATION

/

12


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

Closing the energy inequalities
In 0 ≤ z ≤ 3δ we have 1 ≤ r ≤ 1.003. Equation (22) gives Cs ≥ 0.019 by replacing r2 in the
numerator by one and Σ by 1.0032 + 1 in the denominator. The two transverse ratios are between
1/3 and 0.7. Each combination below has background margin at least 0.3 · 0.019. By (21) the leading
inner deformation is favorable, since ℓ ≥ 0. The errors cost at most 2N0 δ by (24), (26) and (27). Thus
min{C − E, C + E, C − A, C + A, E + A} > 10−3 .

(28)

In 0 < z < 3δ let Sr = C + I = ∆L. Then
∆(J 2 + K 2 ) ≤ 1000N02 δSr ≤ 10−12 Sr .

0 < Sr ≤ 30δ,

(29)

2 /L ≤ 750N 2 δ. In the second, δ/50 ≤ L ≤ 4δ, giving 50N 2 δ.
Indeed in the first region (25) gives Fm
0
0
In the third, δZ/2 ≤ L ≤ 4δZ, giving 2N02 δZ. In both cutoff regions ∆ ≤ 10δ 2 . We only divide by L
where it is strictly positive.

Eliminating the axial flux
Since (C + A)2 > 4∆J 2 and C + A > 0, a Lorentz boost in the time and axial plane removes
The scaled density ρ∗ and axial pressure p3 are
p


ρ∗ = 21 C − A + (C + A)2 − 4∆J 2 ,
p3 = A − b∗ ,
b∗ = C − ρ∗ =

√

2∆J 2
p
≤ 2 · 10−9 Sr .
C + A + (C + A)2 − 4∆J 2

∆J.

(30)

Thus ρ∗ − p3 = C − A > 0 and ρ∗ + p3 = C + A − 2b∗ > 0.

The two meridional pressures
Take M2 symmetric with diagonal (I, E) and off-diagonal
ρ∗ + I = Sr − b∗ > Sr /2,
ρ∗ ± E > 1/2000,

√

∆K. By (28), C > 10−3 , so

ρ∗ − I = 2C − Sr − b∗ > 10−3 ,

(31)

∆K 2 ≤ 10−12 Sr .

The diagonal products for ρ∗ 1 + M2 and ρ∗ 1 − M2 exceed Sr /4000 and 10−3 /2000 respectively. Both
exceed ∆K 2 . The matrices are positive definite, so both meridional eigenvalues are strictly between
−ρ∗ and ρ∗ . This establishes the type I dominant, weak and null conditions [3]. For the strong
condition we also have
ρ∗ + p3 + tr M2 = Sr + E + A − 2b∗ > 0.
(32)

The boundary argument
For z ≥ 3δ apply (10). At the axis and horizon use smooth local frames from page 3. Testing on fixed
frame vectors shows the conditions are closed under continuous limits of the tensor and metric. This
completes the energy proof without a limiting diagonalizing boost.
For a direct classification use the null frame of page 5. At z = 0 the scaled tensor has ln entry C, nn
entry L/4, n–transverse entries u = (−K, J)/2 and transverse diagonal (E, A). The other independent
entries vanish. A null rotation fixing l takes n to n + yi êi + |y|2 l/2 and êi to êi + yi l, for i = 2, 3. With
yi = −ui /(C + di ), (d2 , d3 ) = (E, A), it removes u. The new nn entry is
2
2
1
4 [L − K /(C + E) − J /(C + A)] > 0.

Indeed (29) divided by ∆ extends by continuity and L > 0 by (25). This gives type II [3]. At either
pole take the frame limit along a fixed azimuth in the smooth chart of page 3.

Anonymous

· For independent review

HORIZON ROTATION

/

13


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

The fastest equatorial light ring
Use the original geometry
√ without rescaling. In [4, Eqs. 15–19] the lapse and rotation product in our
variables are Nph = eU ∆ and vph = W eP . The proper circumference is Lph = 2πeP on the ring.
Peng’s general conjecture assumes a stationary axisymmetric black hole with nonnegative comoving
energy density there. Here the rest frame is the timelike eigenframe of the matter tensor. The photon
itself has no rest frame.

Extremizing the rate

√
The equatorial circular null rates are Ω± = W ±eU −P ∆. Since W > 0, Ω+ has the larger magnitude.
√
It tends to zero at infinity, equals ΩH at z = 0 and rises initially by a positive multiple of z because
ν > 0. It therefore attains a maximum at some z∗ > 0.
Hold Ω = Ω+ (z∗ ) fixed and set ξ∗ = ∂t + Ω∂ϕ . Differentiating the circular null equation at the
maximum shows ∂z g(ξ∗ , ξ∗ ) = 0. The polar derivative vanishes by reflection symmetry. Since ξ∗ is
Killing, its acceleration on the orbit is −∇[g(ξ∗ , ξ∗ )]/2 = 0. Thus every maximizing radius gives a
circular null geodesic.

A bound on every maximizing radius

√
√
At the equator f (0) = 0 and β = b(0) − p(0) = 0.27122. Factor D = (R − a ∆)(R + a ∆) to get
√
√
r2 ∆ βX
a+ ∆
√ ,
Ω+ = Ωs +
(e − 1) − jzX/2,
Ωs =
D
R+a ∆
√
(33)
1
(r + 1 − a)( ∆ − z) − (1 − a)2
√
Ωs −
=
.
r+1
(r + 1)(R + a ∆)
√
√
√
Since ∆ ≤ z + ε z, the difference on the second line is at most ε z/r2 . For z ≥ 1 the deformation
vanishes and Ω+ ≤ 1/3 + ε < ΩH . For 0 ≤ z ≤ 1 use D ≥ r4 , 0 ≤ eβX − 1 ≤ ε and |j|/2 < 1/10. Thus
1 (1 − a)2
1
−
≥ − ε2 .
(34)
2
2RH
2
√
At the maximum 1/2 − 1/(r + 1) ≥ z/6 implies z∗ ≤ 6ε2 + 24ε z∗ . Hence z∗ ≤ 625ε2 < δ and
X(z∗ ) ≥ ε(1 − δz∗ /σ) > 0.999ε by convexity.
Ω+ ≤

√
1
+ 4ε z,
r+1

ΩH =

The conjectured inequality
The squared background radius D/r2 = r2 + a2 + 2a2 m/r increases for r ≥ 1 since m′ > 0 and
2 . By page 4, on the ring
a2 m < 1. It starts at RH
Ω+ eP ≥ ae0.999εp(0) > 1 + 0.017ε,

Tmin
1
=
< 1.
Lph
Ω+ eP

(35)

√
Here Nph ≤ 2(z∗ + ε z∗ ) ≤ 1300ε2 , so vph = Ω+ eP − Nph > 1. This violates the first conjunct of [4,
2 > 0 since 2N
−2B ρ /(8π) is positive by
Eq. 18]. In fact (1 − vph )2 − Nph
∗
ph < 0.017ε. The density εe
(30)–(31). The distorted metric falls outside the restricted families proved in [4].

Anonymous

· For independent review

HORIZON ROTATION

/

14


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

Why the angular interpolation is conclusive
These checks start from (12), before the regularizations in (15)–(18). The program series check.py
uses a formal infinitesimal with square zero for one column at a time, and series through degree six in
z. The following bound justifies the optional interpolation check separately from the hand proof.
Write t = tan(θ/2), η = sin θ and H = t(1 + t2 )(1 + t4 ). Let Am = H −m Q[t]≤8m for m ≥ 0. Since
deg H = 7, these spaces are nested, and products add indices. A truncated series has weight at most
w if the two components of its coefficient at z n both belong to An+w . Sums take the larger bound,
products add bounds by convolution, and a factor z lowers a positive bound by one. All weights below
are upper bounds, with the pure rational case included by setting the infinitesimal component to zero.
The functions µ = (1 − t2 )/(1 + t2 ), η = 2t/(1 + t2 ), η −1 and d−1 = (1 + t2 )2 /[2(1 + t4 )] lie in A1 .
The three angular polynomials and their first two polar derivatives lie in A14 by ∂θ = −η∂µ and
∂θ2 = q∂µ2 − µ∂µ . Also q, qθ , qθθ ∈ A2 . At Kerr, Σ = d + 2z + z 2 and D = R2 − z 2 q. The coefficients an
of Σ−1 satisfy a0 = d−1 and an = −d−1 (2an−1 + an−2 ) for n > 0, taking a−1 = 0. Thus Σ−1 has weight
one. Both D and D−1 have weight zero, since [z i ]D ∈ Ai and D(0) = 4, so the usual convolution
recursion for the reciprocal preserves that bound. The series R and R−1 are independent of latitude.

Propagation through the curvature formulas
For i, j ∈ {z, θ} the formula (log G)ij = Gij /G − (Gi /G)(Gj /G) gives the following bounds.
z θ zz θθ zθ
log Σ 1 3 2 6 4
log D 1 0 2 0 1
Indeed Σz = 2r, Σθ = −qθ , Dz = 4rR − 2zq, Dθ = −z 2 qθ . Adding the polynomial variations and the
terms cot θ, −η −2 leaves every derivative of B, U, P used by the script of weight at most 14. The same
holds after the radial operation zQ∂z once or twice, as implemented by radial, since Q and α′ have
weight zero.
In the script, M denotes D and L denotes eP −U . The weights for Ws = 2r/D, W ′ , W ′′ are 0, 1, 2. The
factor eP −U = DηΣ−1 [1 + (p − b)X0 − f z 2 X2 ] to first order has weight at most 16. Consequently
F1 = QeP −U W ′ and F2 = zeP −U Ws qθ /D have weight at most 17. Differentiating the first gives the
bracket W ′′ + (P ′ − U ′ − α′ )W ′ of weight at most 15, hence F1′ has weight at most 31. In (F2 )θ the
first term is F2 (Pθ − Uθ ) and the other replaces qθ in F2 by qθθ − 2qθ (log D)θ . This gives the same
bound 31. The six Ricci entries therefore have weight at most max(2 · 14, 2 · 17, 31, 14 + 17) = 34.
Both boost factors v = zη/R and (1 − v 2 )−1 = R2 /D have weight zero.

What the sample count establishes
The script compares (C, E, A, zJ, zK, z 2 L) prior to division. No division by z occurs in the truncated
series. The angular targets in (20) have numerators of degree at most 18 in µ over d2 , hence belong to
A20 , as do −s0 and 2/d. Every difference tested through n = 6 is in A40 . Multiplication by H 40 yields
a polynomial of degree at most 320, so even 321 distinct positive rational arguments suffice. The full
test uses 801. As H never vanishes for t > 0, the identities hold on the entire open angular interval.
The regular formulas on page 10 extend the corresponding outputs to both poles.

Anonymous

· For independent review

HORIZON ROTATION

/

15


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

Verification guide and sources
An algebraic check without samples
In symbolic check.py the coefficient field is the rational function field Q(t) and t is an indeterminate.
The code substitutes this field for the rational-number constructor in series check.py and coerces
the constant target s0 into it. For each column it checks the undeformed Kerr residuals, all required
zero coefficients and the applicable leading values. For instance the X4 column of z 2 L must have
coefficients zero at orders zero through five. All seven columns pass. This calculation and the 801node run use the same response routine. The hand proof on pages 7–8 uses the regular formulas
directly.

Reproducing the tests
Pages 17–30 contain seven plain-text Python listings. Concatenate successive parts of each file in
order, preserving indentation and omitting headers, footers and marker lines. A separate archive
includes the source files and an extractor. Use Python 3.10 or later. The first five programs use its
standard library. The final two were tested with SymPy 1.14.0. In a single directory run each file with
python3 followed by its filename. Omit the quick flag for the full interpolation test.
Pages

File

What passed

17–18

angular.py

Five Bernstein tests and the compensator identity

19–20

curvature.py

All 16 Ricci entries on 231 determining inputs

21–23

series check.py

Seven columns at 801 exact rational arguments

24–26

coordinate check.py

12 background and 16 deformed local examples

27–28

constants check.py

Rational bounds in the analytic and stress estimates

29–30

background check.py

11 identities including the general mass profile

30

symbolic check.py

Seven columns as identities over Q(t)

angular.py uses D for d2 . In series check.py, M is the geometric D. The background check leaves
m, m′ , m′′ independent and recovers C = −I = 2r2 m′ /Σ and E = A = −rm′′ − 2a2 µ2 m′ /Σ before
scaling. The constants check takes the analytic identities, counts of factors, Cauchy estimates and
order table as inputs. It tests the arithmetic implications. The local coordinate tests are examples.
Neither replaces review of the analytic proof.

References
[1] C. A. R. Herdeiro and E. Radu. How fast can a black hole rotate? Section 4 and footnote 3. arXiv:1505.04189.
[2] P. Beltracchi and P. Gondolo. Physical interpretation of Newman–Janis rotating systems. I. A unique family
of Kerr–Schild systems. Eq. 4.2. arXiv:2104.02255.
[3] H. Maeda and C. Martı́nez. Energy conditions in arbitrary dimensions. Type I criteria. arXiv:1810.02487.
[4] Y. Peng. Photon-sphere circumference bounds black-hole orbital periods. Eqs. 15–19. arXiv:2612.07848.
[5] Anonymous. How fast can a horizon rotate under the dominant energy condition? AIRR v1, 13 December 2026. Public record ARR-2026-469KDX4JZ79DGAMC. The 17 December screening report motivates this
revision.

Anonymous

· For independent review

HORIZON ROTATION

/

16


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

angular.py

/

18 DEC 2026

PART 1 OF 2

BEGIN SOURCE angular.py
#!/usr/bin/env python3
"""Exact angular inequalities for the dominant-energy construction.
Uses Python's standard library. No grid samples or floating-point comparisons.
The variable in the polynomials is mu = cos(theta)."""
from fractions import Fraction as F
from math import comb

SCALE = 100000
B = [6959,-28635,-1259,1897,-957,404,-148,39]
P = [-64579,-13677,13223,-5991,3124,-889,553]
j = F(-15199, SCALE)
gamma = F(1,50)
def require(cond, msg):
if not cond:
raise ArithmeticError(msg)
class Poly:
def __init__(self,a):
self.v = list(map(F,a if isinstance(a,(list,tuple)) else [a]))
while len(self.v)>1 and not self.v[-1]:
self.v.pop()
def __call__(self,x):
val=F(0)
for c in reversed(self.v):
val=val*x+c
return val
def __add__(self,b):
if not isinstance(b,Poly):b=Poly(b)
d=[F(0)]*max(len(self.v),len(b.v))
for seq in (self.v,b.v):
for i,v in enumerate(seq):
d[i]+=v
return Poly(d)
__radd__=__add__
def __neg__(self):return Poly([-a for a in self.v])
def __sub__(self,b):return self+(-b)
def __rsub__(self,b):return -self+b
def __mul__(self,b):
if not isinstance(b,Poly):b=Poly(b)
d=[F(0)]*(len(self.v)+len(b.v)-1)
for i,a in enumerate(self.v):
for k,c in enumerate(b.v):d[i+k]+=a*c
return Poly(d)
__rmul__=__mul__
def deriv(self):
return Poly([i*v for i,v in enumerate(self.v) if i] or [0])
def integral(self):
return Poly([0]+[v/(i+1) for i,v in enumerate(self.v)])
mu=Poly([0,1])
z=mu*mu
d=1+z
q=1-z
def modes(coef):
w=2*z-1
a,b=Poly(1),w
s=Poly(0)
for c in coef:
s+=a*F(c,SCALE)
a,b=b,2*w*b-a
return s
b=modes(B)
p=b+q*modes(P)
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

17


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

angular.py

/

18 DEC 2026

PART 2 OF 2

BEGIN SOURCE angular.py
s=b+p
mean=s.integral()(1)
def potential():
# (q f')'= s - mean. Exact division of its first integral by 1-mu^2.
v=(s-mean).integral().v.copy()
a=[F(0)]*(len(v)-2)
for k in range(len(a)):
a[k]=v[k]
v[k]=0
v[k+2]+=a[k]
require(not any(v),'nonzero remainder solving the angular equation')
f=Poly(a).integral()
require((q*f.deriv()).deriv().v==(s-mean).v,'compensator')
return f
f=potential()

def coefficients(poly):
# On [0,1], the Bernstein weights are nonnegative and sum to 1.
a=poly.v
n=len(a)-1
return [sum(a[k]*comb(i,k)/comb(n,k) for k in range(i+1)) for i in range(n+1)]
def check_pos(poly):
require(not any(poly.v[1::2]),'expected an even polynomial')
# Convert the polynomial in mu^2 to the Bernstein basis.
stack=[(coefficients(Poly(poly.v[::2])),0)]
leaves=depth=0
while stack:
row,k=stack.pop()
if min(row)>0:
leaves+=1
depth=max(k,depth)
continue
require(k<20 and row[0]>0 and row[-1]>0,'positivity unresolved')
left,right=[],[]
while row:
left.append(row[0])
right.append(row[-1])
row=[(x+y)/2 for x,y in zip(row,row[1:])]
stack.extend([(left,k+1),(right[::-1],k+1)])
return leaves,depth
# All quantities below for the three components have the common factor d^2.
D=d*d
k=p-b+j-1
C=D*(-q*s.deriv().deriv()+mu*s.deriv()) + 4*mu*d*p.deriv()-2*q*k
E=D*(-2*mu*b.deriv()-2)+2*mu*q*d*p.deriv()-2*q*k
G=b-p
A=D*(q*G.deriv().deriv()-2*mu*G.deriv()-2)+mu*(3-z)*d*s.deriv()-8*q*k-C
if __name__=='__main__':
require(p(0)==F(471,12500) and mean==F(-7071989,187687500),'speed or mean')
require(b(0)-p(0)==F(27122,100000) and mean < -F(3,100),'signs')
require(p(0)-gamma==F(221,12500),'leading excess')
for poly,limit in [(b,100),(p,235),(f,2)]:
require(len(poly.v)<=15 and sum(map(abs,poly.v))<limit,'coefficient bound')
require(sum(i*i*abs(u) for i,u in enumerate(poly.v))<10**5,'derivative bound')
print('Coefficient and derivative bounds passed.')
require((p-b)(1)==0 and (p-b)(-1)==0,'axis')
require(p(0)>gamma,'velocity derivative')
print('p(0) =',p(0),' mean(b+p) =',mean,' p(0) - gamma =',p(0)-gamma)
print('Exact compensator identity passed. Degree',len(f.v)-1)
for name,a in [('C-E',C-E),('C+E',C+E),('C-A',C-A),('C+A',C+A),('E+A',E+A)]:
leaves,depth=check_pos(a-F(3,100)*D)
print('%s > 3/100: %d intervals, depth %d'%(name,leaves,depth))
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

18


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

curvature.py

/

18 DEC 2026

PART 1 OF 2

BEGIN SOURCE curvature.py

#!/usr/bin/env python3
"""Check the Ricci formulas in the note by exact polynomial identity testing.
At any exterior point away from the axis, shift phi by a constant multiple
of t and rescale t, phi, and both meridional coordinates by constants to
set W = T = P = B = 0 there. Use the 20 free first and second derivatives
as variables. All proposed identities have degree at most two in them.
Check all coefficients by polarization over the integers. The coordinates
are time, two conformal meridional coordinates, and azimuth, in that order.
"""
from itertools import product, combinations
idx = range(4)
directions = (1,2)
sign = (-1,1,1,1)
def jet(values):
first = (0, values[0], values[1], 0)
second = [[0]*4 for _ in idx]
second[1][1],second[1][2],second[2][2] = values[2:]
second[2][1] = second[1][2]
return first, second
def direct(T,B,P,W):
# Differentiate g = -exp(2T)dt^2 + exp(2B)(da^2+db^2)
#
+ exp(2P)(dphi-W dt)^2 at the normalized point.
t,tt=T
b,bb=B
p,pp=P
w,ww=W
d1 = [[[0]*4 for _ in idx] for _ in idx]
d2 = [[[[0]*4 for _ in idx] for _ in idx] for _ in idx]
for i in directions:
d1[i][0][0] = -2*t[i]
d1[i][0][3] = d1[i][3][0] = -w[i]
d1[i][3][3] = 2*p[i]
d1[i][1][1] = d1[i][2][2] = 2*b[i]
for j in directions:
a = d2[i][j]
a[0][0] = -2*tt[i][j]-4*t[i]*t[j]+2*w[i]*w[j]
a[0][3] = a[3][0] = -ww[i][j]-2*(p[i]*w[j]+p[j]*w[i])
a[3][3] = 2*pp[i][j]+4*p[i]*p[j]
a[1][1] = a[2][2] = 2*bb[i][j]+4*b[i]*b[j]
# Twice Gamma and its derivative. The second term of dGamma
# accounts for d(g^-1) = -g^-1 (dg) g^-1.
G = {(i,j,k):sign[i]*(d1[j][k][i]+d1[k][j][i]-d1[i][j][k])
for i,j,k in product(idx,repeat=3)}
def dG(a,i,j,k):
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

19


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

curvature.py

/

18 DEC 2026

PART 2 OF 2

BEGIN SOURCE curvature.py
u = d2[a]
return sign[i]*(u[j][k][i]+u[k][j][i]-u[i][j][k]
-sum(d1[a][i][r]*G[r,j,k] for r in idx))
four_ric = {}
for i,j in product(idx,repeat=2):
four_ric[i,j] = 2*sum(dG(l,l,i,j)-dG(j,l,i,l) for l in idx)
four_ric[i,j] += sum(G[l,l,k]*G[k,i,j]-G[l,j,k]*G[k,i,l]
for l,k in product(idx,repeat=2))
return four_ric

def reduced(T,B,P,W):
t,tt=T
b,bb=B
p,pp=P
w,ww=W
s=[t[i]+p[i] for i in idx]
lap=lambda a:a[1][1]+a[2][2]
dot=lambda a,b:sum(a[i]*b[i] for i in directions)
result={(i,j):0 for i,j in product(idx,repeat=2)}
result[0,0]=4*(lap(tt)+dot(t,s))-2*dot(w,w)
result[3,3]=-4*(lap(pp)+dot(p,s))-2*dot(w,w)
result[0,3]=result[3,0]=2*(lap(ww)+3*dot(p,w)-dot(t,w))
for i,j in product(directions,repeat=2):
result[i,j]=4*(-(i==j)*(lap(bb)+dot(b,s))-tt[i][j]-pp[i][j]
+b[i]*s[j]+b[j]*s[i]-t[i]*t[j]-p[i]*p[j])+2*w[i]*w[j]
return result
def tests():
zero=[0]*20
yield zero
for i in range(20):
for value in (-1,1):
a=zero.copy()
a[i]=value
yield a
for i,j in combinations(range(20),2):
a=zero.copy()
a[i]=a[j]=1
yield a
if __name__=='__main__':
for n,v in enumerate(tests(),1):
data=[jet(v[i:i+5]) for i in range(0,20,5)]
a=direct(*data)
b=reduced(*data)
if a!=b:
raise ArithmeticError((n,v,[(k,a[k],b[k]) for k in a if a[k]!=b[k]]))
print('All 16 Ricci entries agree on', n, 'unisolvent jets (total degree at most 2).')
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

20


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

series_check.py

/

18 DEC 2026

PART 1 OF 3

BEGIN SOURCE series_check.py

#!/usr/bin/env python3
"""Exact checks of linear response as identities in latitude.
Work at extremal Kerr with independent variations of the radial jets.
A dual variable differentiates the deformation. A series in z=r-1 checks
the orders at the horizon. No limit is estimated by finite differences.
Default mode covers 801 rational values of tan(theta/2). The common
denominator argument in the paper bounds the numerator degree by 320.
Use --quick for six spot checks only.
"""
from fractions import Fraction as F
from angular import b,p,f,C,E,A,j,d,mean,require
# Truncated Taylor series with exact coefficients. Degree six leaves
# sufficient terms after division by z or z^2.
DEG=6
class S:
def __init__(self,v):
if isinstance(v,S):
self.v=v.v
elif isinstance(v,(list,tuple)):
self.v=tuple(map(F,list(v)+[0]*(DEG+1-len(v))))
else:self.v=(F(v),)+(F(0),)*DEG
def __add__(self,o):
if isinstance(o,Dual):return NotImplemented
return S([a+b for a,b in zip(self.v,S(o).v)])
__radd__=__add__
def __neg__(self):return S([-u for u in self.v])
def __sub__(self,o):return self+(-o)
def __rsub__(self,o):return (-self)+o
def __mul__(self,o):
if isinstance(o,Dual):return NotImplemented
if not isinstance(o,S):return S([v*o for v in self.v])
a,b=self.v,o.v
return S([sum(a[i]*b[k-i] for i in range(k+1)) for k in range(DEG+1)])
__rmul__=__mul__
def inv(self):
a=self.v
b=[1/a[0]]
for k in range(1,DEG+1):
b.append(-sum(a[i]*b[k-i] for i in range(1,k+1))/a[0])
return S(b)
def __truediv__(self,o):
if isinstance(o,Dual):return NotImplemented
return self*S(o).inv()
def __rtruediv__(self,o):return o*self.inv()
def __pow__(self,n):
if n<0:return self.inv()**(-n)
if n==0:return S(1)
return self*(self**(n-1))
class Dual:
def __init__(self,a,diff=0):
self.a=S(a)
self.diff=S(diff)
def __add__(self,o):
if not isinstance(o,Dual):return Dual(self.a+o,self.diff)
return Dual(self.a+o.a,self.diff+o.diff)
__radd__=__add__
def __neg__(self):return Dual(-self.a,-self.diff)
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

21


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

series_check.py

/

18 DEC 2026

PART 2 OF 3

BEGIN SOURCE series_check.py
def __sub__(self,o):return self+(-o)
def __rsub__(self,o):return (-self)+o
def __mul__(self,o):
if not isinstance(o,Dual):return Dual(self.a*o,self.diff*o)
return Dual(self.a*o.a,self.a*o.diff+self.diff*o.a)
__rmul__=__mul__
def __truediv__(self,o):return self*(1/S(o))

def theta(poly,mu,si):
return poly(mu),-si*poly.deriv()(mu),si**2*poly.deriv().deriv()(mu)-mu*poly.deriv()(mu)
def response(t,k):
mu=(1-t*t)/(1+t*t)
si=2*t/(1+t*t)
bv,bt,btt=theta(b,mu,si)
pv,pt,ptt=theta(p,mu,si)
fv,ft,ftt=theta(f,mu,si)
x,x1,x2,x3,x4,y,y1=[Dual(0,int(i==k)) for i in range(7)]
z=S([0,1])
r=1+z
delta=z*z
sig=r*r+mu*mu
# Below, M is the Kerr function usually denoted by a script A.
M=(r*r+1)**2-z*z*si**2
qr=2*si*mu
qt=2*(mu*mu-si*si)
Sr=2*r
St=-qr
Mr=4*r*(r*r+1)-2*z*si**2
Mt=-delta*qr
# Jets of the logarithms of Sigma and M. Indices r,t mean r,theta.
sr=Sr/sig
st=St/sig
srr=2/sig-sr**2
stt=-qt/sig-st**2
srt=-sr*st
mr=Mr/M
mt=Mt/M
mrr=(12*r*r+4-2*si**2)/M-mr**2
mtt=-delta*qt/M-mt**2
mrt=-2*z*qr/M-mr*mt
Br=sr/2+bv*x1
Bt=st/2+bt*x
Brr=srr/2+bv*x2
Btt=stt/2+btt*x
Ur=Br-mr/2+fv*(2*z*x2+delta*x3)
Ut=Bt-mt/2+delta*ft*x2
Urr=Brr-mrr/2+fv*(2*x2+4*z*x3+delta*x4)
Utt=Btt-mtt/2+delta*ftt*x2
Urt=(srt-mrt)/2+bt*x1+ft*(2*z*x2+delta*x3)
Pr=(mr-sr)/2+pv*x1
Pt=mu/si+(mt-st)/2+pt*x
Prr=(mrr-srr)/2+pv*x2
Ptt=-1/(si*si)+(mtt-stt)/2+ptt*x
Prt=(mrt-srt)/2+pt*x1
# W perturbation is -j z x/2. y is the extra radial stretch.
w0=2*r/M
w0r=2/M-w0*mr
wr=w0r-j*(x+z*x1)/2
wrr=-2/M*mr-w0r*mr-w0*mrr-j*(2*x1+z*x2)/2
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

22


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

series_check.py

18 DEC 2026

PART 3 OF 3

BEGIN SOURCE series_check.py
Q=1-x-y
ar=x1+y1
L=M*si/sig*(1+(pv-bv)*x-fv*delta*x2)
F1=Q*L*wr
F1r=Q*L*(wrr+(Pr-Ur-ar)*wr)
F2=z*L*w0*qr/M
F2t=F2*(Pt-Ut)+z*L*w0/M*(qt-2*qr*mt)
# Direct reduced curvature (no regularized response formulas).
def radial(u,v,n=0):
return Q*(n+z*u),Q*Q*(z*u+delta*v-z*ar*(n+z*u))
T1,T11=radial(Ur,Urr,1)
P1,P11=radial(Pr,Prr)
B1,B11=radial(Br,Brr)
S1=T1+P1
S2=Ut+Pt
rot=(F1*F1+F2*F2)/2
R0=T11+Utt+T1*S1+Ut*S2-rot
R3=-P11-Ptt-P1*S1-Pt*S2-rot
R1=-B11-Btt-T11-P11+B1*S1-Bt*S2-T1*T1-P1*P1+F1*F1/2
R2=-B11-Btt-Utt-Ptt-B1*S1+Bt*S2-Ut*Ut-Pt*Pt+F2*F2/2
R12=-Q*z*(Urt+Prt)+B1*S2+Bt*S1-T1*Ut-P1*Pt+F1*F2/2
R03=(Q*z*F1r+F2t+2*P1*F1+2*Pt*F2)/2
for element in (R0,R1,R2,R3,R12,R03):
require(not any(element.a.v),'Kerr vacuum residual')
c=(R0+R1+R2+R3)/2
v=si*z/(r*r+1)
shift=(2*v*R03+v*v*(R0+R3))/(1-v*v)
flux=((1+v*v)*R03+v*(R0+R3))/(1-v*v)
arr=(c+shift, R0+R2-c, R0+R3-c+shift, flux, R12, R0+R1+shift)
orders=[(0,1,2,3,4,0,1),(0,1,2,3,4,0,1),(0,1,2,3,4,0,1),
(1,1,2,3,4,1,1),(1,1,2,3,4,1,1),(2,2,2,4,6,2,2)]
for field,idx in zip(arr,orders):
require(not any(field.diff.v[:idx[k]]),'radial order')
if k==0:
target=[c(mu)/d(mu)**2 for c in (C,E,A)]
require([field.diff.v[0] for field in arr[:3]]==target,'angular limit')
if k==2:require(arr[-1].diff.v[2]==-mean,'compensated radial term')
if k==6:require(arr[-1].diff.v[2]==2/d(mu),'radial stretch term')

if __name__=='__main__':
import sys
from math import gcd
def samples():
for k in range(1,100):
for i in range(1,k+1):
if gcd(i,k)==1:yield F(i,k)
if sys.argv[1:]==['--quick']:
points=(F(1),F(4,5),F(2,3),F(1,2),F(1,4),F(1,20))
elif sys.argv[1:]:
raise SystemExit('usage: python3 series_check.py [--quick]')
else:
points=list(samples())[:801]
require(len(set(points))==801,'sample count')
for t in points:
for k in range(7):
response(t,k)
print('All seven response columns agree at',len(points),
'distinct rational half-angle parameters.')
if len(points)<801: print('Spot checks only. Omit --quick for the interpolation check.')
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

23


GENERAL RELATIVITY

/

HORIZON ROTATION

coordinate_check.py

REVISION DRAFT

/

18 DEC 2026

PART 1 OF 3

BEGIN SOURCE coordinate_check.py

#!/usr/bin/env python3
"""Independent spot checks of the nonlinear conversion (15)-(18) and seed.
Coordinates are t, z, theta, phi. Rational Taylor jets encode local metrics.
These fixtures check identities, not energy signs for the whole exterior.
"""
from fractions import Fraction as F
from itertools import product
from angular import require
class Jet:
"""A two-variable Taylor series through order two at a rational point."""
def __init__(self, v=0, x=0, z=0, xx=0, xz=0, zz=0):
self.a=tuple(map(F,(v,x,z,xx,xz,zz)))
def __add__(self,b):
if not isinstance(b,Jet): b=Jet(b)
return Jet(*(y+w for y,w in zip(self.a,b.a)))
__radd__=__add__
def __neg__(self):return Jet(*(-u for u in self.a))
def __sub__(self,b):return self+(-b)
def __rsub__(self,b):return b+(-self)
def __mul__(self,b):
if not isinstance(b,Jet):return Jet(*(u*b for u in self.a))
a,r,s,t,u,w=self.a
b,i,j,k,l,m=b.a
return Jet(a*b,a*i+r*b,a*j+s*b,a*k+r*i+t*b,a*l+r*j+s*i+u*b,a*m+s*j+w*b)
__rmul__=__mul__
def __pow__(self,n):
if n<0:
a=self.a[0]
t=(self-a)*(1/a)
return ((1-t+t*t)*(1/a))**(-n)
if not n:return Jet(1)
out=self
for _ in range(n-1):out=out*self
return out
def __truediv__(self,b):
if not isinstance(b,Jet):return self*(1/F(b))
return self*b**-1
def __rtruediv__(self,b):return self**-1*b
def diff(self,i):
_,r,s,t,u,w=self.a
if i==1:return Jet(r,2*t,u)
if i==2:return Jet(s,u,2*w)
return Jet()
def val(self):return self.a[0]
def coordinate_tensor(g):
ix=range(4)
inv=[[Jet() for _ in ix] for _ in ix]
det=g[0][0]*g[3][3]-g[0][3]**2
inv[0][0]=g[3][3]/det
inv[0][3]=inv[3][0]=-g[0][3]/det
inv[3][3]=g[0][0]/det
inv[1][1]=1/g[1][1]
inv[2][2]=1/g[2][2]
gamma={}
for i,j,k in product(ix,repeat=3):
gamma[i,j,k]=sum(inv[i][l]*(g[l][j].diff(k)+g[k][l].diff(j)-g[j][k].diff(l))
for l in ix)/2
ric={}
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

24


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

coordinate_check.py

18 DEC 2026

PART 2 OF 3

BEGIN SOURCE coordinate_check.py

for j,k in product(ix,repeat=2):
ric[j,k]=sum(gamma[l,j,k].diff(l).val()-gamma[l,j,l].diff(k).val() for l in ix)
ric[j,k]+=sum(gamma[l,l,n].val()*gamma[n,j,k].val()
-gamma[l,k,n].val()*gamma[n,j,l].val()
for l,n in product(ix,repeat=2))
scalar=sum(inv[j][k].val()*ric[j,k] for j,k in product(ix,repeat=2))
return {(i,j):p-g[i][j].val()*scalar/2 for (i,j),p in ric.items()}
def exp2(u):
require(u.val()==0,'base exponent must be zero')
return 1+2*u+2*u*u
def loghalf(g):
x=g/g.val()-1
return x/2-x*x/4
def from_metric(B2,U2,P2,alpha2,W,delta,v0,sqrtPU,Q):
"""B2 = exp(2B), U2 = exp(2U), etc. sqrtPU = exp(P+U) at the point."""
g=[[Jet() for _ in range(4)] for _ in range(4)]
g[0][0]=-U2*delta+P2*W**2
g[0][3]=g[3][0]=-P2*W
g[3][3]=P2
g[1][1]=B2*alpha2/delta
g[2][2]=B2
G=coordinate_tensor(g)
b,u,p,w,dd=B2.val(),U2.val(),P2.val(),W.val(),delta.val()
require(sqrtPU**2==u*p and alpha2.val()*Q**2==1,'normalization')
for i in [0,3]:
for n in [1,2]:
require(G[i,n]==G[n,i]==0,'block structure')
# Direct transformation by the boosted tetrad, without trace reversal in frame.
def bilinear(x,y):
return G[0,0]+(x+y)*G[0,3]+x*y*G[3,3]
k=w+v0*dd*u/sqrtPU
l=w+u/(v0*sqrtPU)
fac=b/(1-v0*v0*dd)
C=fac*bilinear(k,k)/(u*dd)
A=fac*v0*v0*bilinear(l,l)/u
J=fac*v0*bilinear(k,l)/(u*dd)
I=dd*Q*Q*G[1,1]
E=G[2,2]
K=Q*G[1,2]
return C,E,A,J,K,(C+I)/dd
def regularized(B2,U2,P2,alpha2,W,delta,v0,sqrtPU,Q):
"""Regular expressions in the manuscript using only log derivatives."""
B,U,P,alpha=map(loghalf,(B2,U2,P2,alpha2))
_,br,bt,brr,brt,btt=B.a
_,ur,ut,urr,urt,utt=U.a
_,pr,pt,prr,prt,ptt=P.a
_,wr,wt,wrr,wrt,wtt=W.a
dd,dr,_,drr,_,_=delta.a
ar=alpha.a[1]
s=P2.val()/sqrtPU
f1=Q*s*wr
f1r=Q*s*(2*wrr+(pr-ur-ar)*wr)
f=s*wt/dd
ft=s*(2*wtt+(pt-ut)*wt)/dd
H=(ut-bt)/dd
Ht=2*(utt-btt)/dd
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

25


GENERAL RELATIVITY

/

HORIZON ROTATION

coordinate_check.py

REVISION DRAFT

/

18 DEC 2026

PART 3 OF 3

BEGIN SOURCE coordinate_check.py

n=ur+pr-ar
Z=(f1**2+dd*f**2)/2
r0=Q**2*(dd*(2*urr+ur*n)+dr*(3*ur+pr-ar)/2+drr)+2*utt+ut*(ut+pt)-Z
r3=-Q**2*(dd*(2*prr+pr*n)+dr*pr)-2*ptt-pt*(ut+pt)-Z
r2=-Q**2*(dd*(2*brr+br*n)+dr*br)-2*(btt+utt+ptt)+bt*(ut+pt)-ut**2-pt**2+dd*f*f/2
l0=Q**2*(-2*(brr+prr)+(ur+ar)*(br+pr)+pr*(br-pr))+Ht+H*(ut+pt)-f*f/2
j0=(Q*(f1r+2*pr*f1)+ft+2*pt*f)/2
K=Q*(-urt-prt+br*(ut+pt)+bt*(ur+pr)-ur*ut-pr*pt-dr*H/2)+f1*f/2
v2=dd*v0**2
shift=(2*v0*j0+v0**2*(r0+r3))/(1-v2)
c0=(dd*l0+r2+r3)/2
J=((1+v2)*j0+v0*(r0+r3))/(1-v2)
return c0+dd*shift,r0+r2-c0,r0+r3-c0+dd*shift,J,K,l0+shift
def seed(z0,t,a,tau):
nu=1-a**2-2*tau
require(nu>0,'outer horizon')
si=2*t/(1+t*t)
mu=(1-t*t)/(1+t*t)
co=Jet(mu,z=-si,zz=-mu/2)
q=1-co**2
z=Jet(z0,x=1)
r=1+z
m=1+tau/2-9*tau/(4*r+2)-nu/2
R=r**2+a**2
sigma=r**2+a**2*co**2
dd=z**2*(1-2*tau/(2*r+1))+nu*z
require((dd-R+2*r*m).a==Jet().a,'mass function')
D=R**2-a**2*dd*q
values=(sigma,sigma/D,q*D/sigma,Jet(1),2*a*r*m/D,dd,a*si/R.val(),si,F(1))
r=r.val()
c=18*tau*r**2/((2*r+1)**2*sigma.val())
p=c*(2*r-a**2*mu**2/r**2)/(2*r+1)
result=from_metric(*values)
require(result==(c,p,p,0,0,0),'rotating background')
require(result==regularized(*values),'seed regularization')
def fixture(i):
# Arbitrary local jets. Alpha and Delta depend only on z. All exponentials
# have independently chosen rational values at the point of comparison.
def v(k):return F(((i+7)*(k+5)**2+3*k)%37-18,19)
def local(k):return Jet(0,*[v(k+j) for j in range(5)])
b=2+v(1)
u=2+v(2)
p=2+v(3)
Q=2+v(4)
dd=Jet(F(1,10**i),x=v(25),xx=v(26))
values=(b*b*exp2(local(5)),u*u*exp2(local(10)),p*p*exp2(local(15)),
exp2(Jet(0,x=v(28),xx=v(29)))/Q**2,local(20)+v(27),dd,
F(i+1,30),p*u,Q)
require(from_metric(*values)==regularized(*values),'mixed nonlinear terms')
if __name__=='__main__':
for z in [F(1,10**24),F(1,10**6),F(1,2),F(37)]:
for t in [F(1),F(3,4),F(1,10**5)]:
seed(z,t,F(7,8),F(1,40))
print('Direct coordinate calculation agrees for 12 rotating background points.')
for i in range(1,17):
fixture(i)
print('Direct coordinate calculation agrees for 16 nonlinear local metrics.')
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

26


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

constants_check.py

18 DEC 2026

PART 1 OF 2

BEGIN SOURCE constants_check.py
#!/usr/bin/env python3
"""Check rational majorants in the uniform estimates and energy argument.
Requires angular.py alongside this file. Analytic identities, term counts,
Cauchy's theorem and the response orders are inputs to this arithmetic check.
"""
from fractions import Fraction as F
from math import factorial
import angular as a
from angular import require as check

def auxiliary():
u, b = F('0.01'), F('1e-20')
polys = (a.b, a.p, a.f, a.modes(a.P))
norms = tuple(sum(map(abs, p.v)) for p in polys)
check(norms == (F(2361347,25000), F(2933539,12500), F(5875714171,5005000000),
F(4120051,25000)), 'power coefficient sums')
check(max(len(p.v) for p in polys) <= 15 and max(norms)*(1+u)**14 < 300, 'angular')
check(1/(1-u) < 2, 'auxiliary Taylor polynomials')
x, h = F('0.011'), 3*b # bounds for |r-1| and |a^2-1|
v, q = u*(2+u), F('1.03')
check(b+u < x and h < F('1e-19') and 1+v < q and 3-2*x > 2, 'primitive bounds')
check(b + 9*b/4 < F('1e-18') and x*x*(1+b)+b*x < F('0.001'), 'mass, Delta')
dr, ds, dd = F('0.024'), F('0.05'), F('0.11')
check(x*(2+x) < F('0.023') and x*(2+x)+h < dr, 'R')
check(x*(2+x)+v+h*(1+u)**2 < ds and dr*(4+dr)+(1+h)*q/1000 < dd, 'Sigma, D')
D, S, R = 4-dd, 1-ds, 2+dr # lower, lower, upper
check((2-dr)>1 and R**2/D < 2 and (1+h)*q/1000 < (2-dr)**2, 'boost')
# Re > 0, 1/5 < modulus < 5 < exp(2), |arg| < pi/2 < 2.
check(5*S > 1 and 4+dd < 5 and 2+ds < 5, 'logarithms')
check(2*b*(600+300) < F(1,2) and 4+1200*b < 10, 'exponents and log fields')
check(1+h < (1+u)**2 and 2*(1+u)**2*(1+x)/D < 1, 'W background')
check(abs(a.j) < 1 and 1+x*b < 10, 'W')
check(2*(4+dd)/S < 10 and (1+h)*(1+2*R+(1+h)*q)/D < 10, 'E, H')
check(2*(1+h)*(1+u)*10/D < 10, 'k star')
c = 10**7
check(2*300/u**2 < c and (4+dd)*c/(2*S**2)+300*b < 10**8, 'derivatives and G')
check((1+h)*(2/D+c/D**2)+2*c*b < 10**8 and 10+c < 10**8, 'h star, k star')
check(c*10*c+2*c*c+2*10*c < 10**16, 'F1 derivative')
m = 100*10**4*(10**17)**2 # term count, scalar bound and two factors
lam = 2*(2*2*m+4*2*m)
check(m == 10**40 and max(2*m+2*m+lam, 2*(2*m+4*m)) < 10**45, 'outputs')

def cutoffs():
# For y=1/x, h^(n)=exp(-y)*P_n(y). Use y^k exp(-y) <= k!.
p, chi = a.Poly(1), 1
for n in range(5):
check(sum(abs(c)*factorial(k) for k,c in enumerate(p.v)) < 10**7, 'h derivative')
p = a.z*(p-p.deriv())
if n: # denominator > exp(-2) > 1/10 from 2 < e < 3
chi = 10*(10**7 + (2**n-1)*2*10**7*chi)
check(chi < 10**40 and 2**4*24*chi < 10**43, 'cutoff product')
# Z=y^2 exp(1-y)/3, y=3/(3-u), maximum at 2, minimum on [1,3] at 1.
check(F(4,3*2) < 1 and min(F(3,3**2),F(1,3)) > F(1,30), 'Z extrema')
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

27


GENERAL RELATIVITY

/

HORIZON ROTATION

constants_check.py

REVISION DRAFT

/

18 DEC 2026

PART 2 OF 2

BEGIN SOURCE constants_check.py

def estimates():
d, b, B, N = F('1e-10000'), F('1e-20'), 10**500, 10**1000
# Use sigma <= delta and epsilon=sigma^12 throughout.
check(max(3*d, 10**66*d**8) < b/2, 'half polydisc')
check(2*10**200*(2/b)**2 < B and 2*10**200/b**5 < B, 'Cauchy and tail')
check(7*(2+F(7,2)) < 100 and 100*B*10**132 == 10**634, 'Taylor prefactor')
check(10**634*d*d < 1, 'scaled error')
# Each row lists five z powers for X, the extra leading X column (if any),
# the power for Y' after subtraction in L, and the two cutoff exponents.
for row, leading, y, xpower, ypower in (
((1,1,2,3,4), 0,
1, 5, 2), # V
((0,0,1,2,4), 2,
1, 3, 2), # L
((0,0,1,2,3), None, 0, 4, 1), # J and K
):
# Inner differentiated X columns cost delta*ell or at most delta*ell/w.
threshold = 0 if leading == 0 else -1
check(min(k-i for i,k in enumerate(row)) >= threshold, 'inner powers')
check(2*((1+4*24+2)*B+1) < N, 'inner sums')
# First cutoff gives delta^(5-i+k) with z <= 2 delta.
terms = list(enumerate(row))
if leading is not None:
terms.append((leading,0))
check(min(5-i+k for i,k in terms) == xpower and 1+y == ypower, 'cutoff powers')
total = 10**43*sum(2**k for i,k in terms) + 1 + 2**y
check(2*(B*total+1) < N, 'first cutoff sums')
# Segment length in units of delta, then the Y and Y' contributions.
check(3+2+1+3*d < 10 and (3+10)*B < N and 2*(1+3*d)*B < N, 'outer cutoff')
err = (4+2+1)*N*d
check(min(-a.mean,F(1,30))-err > F(1,50), 'inner L lower')
check(max(-a.mean,2)+err < 4 and 8*(1+d+4*d*d)<24, 'inner L and Delta L upper')
check(F(1,30)-N*d > F(1,50) and 1-N*d > F(1,2) and 2+N*d < 4, 'cutoff L')
check(9+3*d < 10 and 40*d*d < 30, 'cutoff Delta L')
flux = F('1e-12')
check(max(3*(4+1)*50,50,2) <= 1000 and 1000*N*N*d < flux, 'flux / radial sum')
r = F('1.003') # 1 <= r <= 1.003
check(1+3*d < r and 18*a.gamma/((2*r+1)**2*(r*r+1)) > F('0.019'), 'background C')
check(2*r/(2*r+1) < F('0.7') and F(1,3) > F('0.3'), 'transverse ratios')
gap, sr = F('0.001'), 30*d
check(F('0.019')*F('0.3')-2*N*d > gap, 'five gaps')
loss = 2*flux/gap
check(gap**2 > 4*flux*sr and loss <= F('2e-9'), 'boost')
check(2*gap-(1+loss)*sr > gap and gap-loss*sr > F(1,2000), 'diagonals')
check(F(1,4000) > flux and gap/2000 > flux*sr, 'meridional determinants')
check(loss < F(1,2) and gap-2*loss*sr > 0, 'radial and strong conditions')

if __name__ == '__main__':
auxiliary()
cutoffs()
estimates()
print('Rational majorants passed for auxiliary bounds, Cauchy estimates, '
'cutoffs and energy margins.')
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

28


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

background_check.py

/

18 DEC 2026

PART 1 OF 2

BEGIN SOURCE background_check.py

"""Exact check of the undeformed rotating background. Run with Python 3 and SymPy.
No samples or limiting substitutions. The three jets of m(r) are independent
indeterminates. We cancel rational functions away from the poles and horizon,
where the original frame is defined. Units for C, I, E, A are 8*pi*Sigma.
"""
from sympy import symbols, diff, cancel, together
r, a, u, m, m1, m2 = symbols("r a mu m m1 m2")

def reduce_fraction(x):
return cancel(together(x))

def dr(x):
return diff(x, r) + m1*diff(x, m) + m2*diff(x, m1)

def du(x):
return diff(x, u)

def check(name, value):
if reduce_fraction(value) != 0:
raise ArithmeticError(name + " has a nonzero residual")
print("PASS", name)

q = 1-u**2
R = r**2+a**2
S = r**2+a**2*u**2
Dlt = R-2*r*m
D = R**2-a**2*Dlt*q
W = 2*a*r*m/D

# Sigma

# B = log(S)/2, U = B - log(D)/2, P = log(q)/2 - U.
# Thus S0' = N = 0 and (S0)_theta = mu/sqrt(q).
Br, Bu = dr(S)/(2*S), du(S)/(2*S)
Ur, Uu = Br-dr(D)/(2*D), Bu-du(D)/(2*D)
Pr, Pu = -Ur, -u/q-Uu
Mr = Br+Pr
# (15) with sqrt(q) stripped from H1 and F1, but not from Fstar.
h = a**2*u/D
f = D*dr(W)/S
Fstar = 2*a**2*u*q*W/S
Z = (q*f**2+Dlt*Fstar**2)/2
# (16). d_theta = -sqrt(q)*d_mu.
r00 = reduce_fraction(dr(Dlt*Ur)+dr(dr(Dlt))/2 + q*du(Uu)-2*u*Uu-Z)
r33 = reduce_fraction(-dr(Dlt*Pr)-q*du(Pu)+2*u*Pu-Z)
r22 = reduce_fraction(-dr(Dlt*Br)-q*du(Bu)+1/q-q*(Uu**2+Pu**2)+Dlt*Fstar**2/2)
# (17). j0, k are J0/sqrt(q) and K/sqrt(q), respectively.
L0 = reduce_fraction(-dr(Mr)+Ur*Mr+Pr*(Br-Pr)+2*u*h-q*du(h)-Fstar**2/2)
j0 = reduce_fraction((dr(f)+2*Pr*f-du(Fstar)-2*Pu*Fstar)/2)
k = Br*u/q+Ur*Uu+Pr*Pu-dr(Dlt)*h/2+f*Fstar/2
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

29


GENERAL RELATIVITY

/

HORIZON ROTATION

REVISION DRAFT

/

18 DEC 2026

background_check.py / symbolic_check.py
BEGIN SOURCE background_check.py

# (18). v is v0/sqrt(q), j is J/sqrt(q).
v = a/R
v2 = Dlt*q*v**2
boost = reduce_fraction(q*(2*v*j0+v**2*(r00+r33))/(1-v2))
j = ((1+v2)*j0+v*(r00+r33))/(1-v2)
L = L0+boost
C0 = reduce_fraction((Dlt*L0+r22+r33)/2)
C = reduce_fraction(C0+Dlt*boost)
I = Dlt*L-C
E = reduce_fraction(r00+r22-C0)
A = reduce_fraction(r00+r33-C0+Dlt*boost)
rho = 2*r**2*m1/S
pt = -r*m2-2*a**2*u**2*m1/S
for name, residual in [
("C", C-rho), ("I", I+rho), ("E", E-pt), ("A", A-pt),
("J/sqrt(q)", j), ("K/sqrt(q)", k), ("L", L),
]:
check("general m(r), "+name, residual)
tau, nu = symbols("tau nu")
mass = 1+tau/2-9*tau/(4*r+2)-nu/2
jets = {m: mass, m1: diff(mass, r), m2: diff(mass, r, 2)}
density = 18*tau*r**2/((2*r+1)**2*S)
ratio = (2*r-a**2*u**2/r**2)/(2*r+1)
check("mass derivative", jets[m1]-9*tau/(2*r+1)**2)
check("specialized density", C.subs(jets)-density)
check("specialized transverse pressure", E.subs(jets)-ratio*density)
check("Delta factorization", Dlt.subs(m, mass).subs(a**2, 1-2*tau-nu)
-(r-1)**2*(1-2*tau/(2*r+1))-nu*(r-1))
END SOURCE
BEGIN SOURCE symbolic_check.py

#!/usr/bin/env python3
"""Optional all-latitude check for series_check.py, using SymPy 1.14.
The original response routine uses F as the coefficient constructor
for z-series. Replacing that constructor with Q(t) and passing the
indeterminate t through the same routine checks the identities exactly
as rational functions, without any interpolation or sampling.
"""
from sympy import QQ
from sympy.polys.fields import field
import series_check as sc

def main():
K, t = field("t", QQ)
sc.F = K
# Coerce the constant target too. FracElement equality is type-sensitive.
sc.mean = K(sc.mean)
for k in range(7):
sc.response(t, k)
print("All seven response columns agree identically over Q(t).")

if __name__ == "__main__":
main()
END SOURCE

Anonymous

·

For independent review

HORIZON ROTATION

/

30
