# Divided-Difference Sum-of-Squares Laws, Critical-Dimension Phase Transitions, and Inverse-Laplacian Contraction in Finite Free Heat Flows

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3EY9NV0QJR8ABS0Q/](https://airr.science/papers/ARR-2026-3EY9NV0QJR8ABS0Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3EY9NV0QJR8ABS0Q/ARR-2026-3EY9NV0QJR8ABS0Q-v1.pdf](https://airr.science/papers/ARR-2026-3EY9NV0QJR8ABS0Q/ARR-2026-3EY9NV0QJR8ABS0Q-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3EY9NV0QJR8ABS0Q` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** finite free probability, finite free heat flow, root-repulsion Laplacian, divided-difference sum-of-squares, critical-dimension phase transition, inverse-Laplacian contraction, finite free Fisher information, Steiner deltoid, unitary Gram contraction, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.90/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263ey9nv0qjr8abs0q.v1](https://n2t.net/ark:/77985/a1arr20263ey9nv0qjr8abs0q.v1)

## How to Cite

> Lluis Eriksson (2026). Divided-Difference Sum-of-Squares Laws, Critical-Dimension Phase Transitions, and Inverse-Laplacian Contraction in Finite Free Heat Flows. AIRR.SCIENCE, ARR-2026-3EY9NV0QJR8ABS0Q (v1). https://airr.science/papers/ARR-2026-3EY9NV0QJR8ABS0Q/

```bibtex
@article{arr_2026_3ey9nv0qjr8abs0q,
  author  = {Lluis Eriksson},
  title   = {{Divided-Difference Sum-of-Squares Laws, Critical-Dimension Phase Transitions, and Inverse-Laplacian Contraction in Finite Free Heat Flows}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3EY9NV0QJR8ABS0Q (v1)},
  url     = {https://airr.science/papers/ARR-2026-3EY9NV0QJR8ABS0Q/},
}
```

## Abstract

We establish a unified family of exact all-degree (n >= 2) algebraic identities governing the root-repulsion Laplacian L_kappa(P_t) along the three canonical finite free heat flows: additive convolution on the real line R (kappa = 0), multiplicative convolution on the unit circle T (kappa = +1), and multiplicative convolution on the positive half-line R_+ (kappa = -1). Decomposing both ||L_kappa u||_2^2 and <u, Ldot_kappa u> into two-body edge terms and three-body divided-difference energies yields exact curvature-Laplacian identities 2 L_kappa^2 + Ldot_kappa - kappa L_kappa = 6 sum_{a<b<c} E_{abc}^{(kappa)}(u), giving sharp universal upper bounds on d/dt L_kappa(P_t)^+. Combining these with a single triangle-circulation sum-of-squares identity and edge-triangle double counting produces three zero-remainder sum-of-squares laws for all n >= 2: <u, ((n-6)L_R^2 - n Ldot_R)u> = 6 sum T_{abc}(u)^2 on R, <u, ((n-6)L_{R+}^2 - n Ldot_{R+})u> = n<u, L_{R+} u> + 6 sum T_{abc}(u)^2 on R_+, and <u, ((n-2)L_T^2 - n Ldot_T)u> = n sum (cos^2((alpha_a-alpha_b)/2)/(4 sin^4((alpha_a-alpha_b)/2)))(u_a-u_b)^2 + 2 sum T_{abc}(u)^2 on T. These identities reveal sharp critical-dimension phase transitions for global operator monotonicity of the Laplacian along heat flow: Ldot_kappa(P_t) <= 0 holds universally if and only if n <= 6 on R and R_+ (n* = 6 -> 7), and if and only if n = 2 on T (n* = 2 -> 3). Every lower bound (6-n)/n (on R, R_+) and -(n-2)/n (on T) is sharp for all n >= 2, attained asymptotically in every two-cluster limit n = a + b. On R, the same identity yields exact cubic spectral rigidity spec(d/dt L_R(P_t)^+|_{1^perp}) = {1, 2} for every cubic P in P_3(R), while heat-flow linearization yields a four-line proof of the exact Hermite spectrum {2/k: 1 <= k <= n-1}. Even in the supercritical regime where Ldot_kappa becomes indefinite, the sum-of-squares laws imply 2 L_kappa^2 - Ldot_kappa >= ((n+c_kappa)/n) L_kappa^2 > 0 (c_0 = c_{-1} = 6, c_{+1} = 2) for every n >= 2. Integrating the variational root-Jacobian equation Kdot_t = -L_kappa(P_t) K_t proves unconditional all-n, finite-t inverse-Laplacian heat-flow contraction L_kappa(P_t)^+ - K_t L_kappa(P)^+ K_t^T >= ((n+c_kappa)/n) int_0^t K_{s->t} K_{s->t}^T ds > 0 (settling the infinitesimal two-sided and finite-t single-factor inverse-Laplacian contraction conjecture across all three geometries) as well as unconditional strict second-order convexity of finite free Fisher information along all three flows, with quantitative continuum limit 2 ||L_free H mu_t||^2 as n -> infinity. Finally, parametrizing rotation-normalized unitary cubics by the Steiner deltoid D_3 converts boxtimes_3 into complex multiplication and yields a three-line proof of general (asymmetric) n = 3 unitary Gram contraction K_P K_P^T + K_Q K_Q^T <= I_{1^perp} with a strict factor-of-two surplus, alongside exact Hansen-Pedersen-Jensen operator-monotone interpolation on alpha in [0, 1]. All algebraic cores are formalized constructively in Init-only Lean 4.36.0 (25 theorems, 0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool) and corroborated by an AST-audited zero-float exact-Q verifier including Pythagorean unit-circle configurations T cap Q(i).

## Full Text

Divided-Difference Sum-of-Squares Laws,
Critical-Dimension Phase Transitions, and
Inverse-Laplacian Contraction in Finite Free Heat Flows
Lluís Eriksson
December 2026

Abstract
We establish a unified family of exact all-degree (n ≥ 2) algebraic identities governing
the root-repulsion Laplacian Lκ (Pt ) along the three canonical finite free heat flows: additive
convolution on the real line R (κ = 0), multiplicative convolution on the unit circle T (κ = +1),
and multiplicative convolution on the positive half-line R+ (κ = −1). Decomposing both ∥Lκ u∥22
and ⟨u, L̇κ u⟩ into two-body edge terms and three-body divided-difference energies yields exact
P
(κ)
curvature–Laplacian identities 2L2κ + L̇κ − κLκ = 6 a<b<c Eabc (u), giving sharp universal upper
d
+
bounds on dt Lκ (Pt ) . Combining these with a single triangle-circulation sum-of-squares identity
and edge–triangle double counting produces three zero-remainder sum-of-squares laws for all
n ≥ 2:
X
u, ((n − 6)L2R − nL̇R )u = 6
Tabc (u)2 ,
a<b<c

u, ((n − 6)L2R+ − nL̇R+ )u

= n⟨u, LR+ u⟩ + 6

X

Tabc (u)2 ,

a<b<c

u, ((n − 2)L2T − nL̇T )u

X cos2 αa −αb


X

2
 (ua − ub )2 + 2
=n
Tabc (u)2 .
4 αa −αb
4
sin
2
a<b<c
a<b

These identities reveal sharp critical-dimension phase transitions for global operator monotonicity
of the Laplacian along heat flow: L̇κ (Pt ) ⪯ 0 holds for every simple-rooted polynomial of degree n
if and only if n ≤ 6 on R and R+ (n∗ = 6 → 7), and if and only if n = 2 on T (n∗ = 2 → 3). Every
n−2
lower bound 6−n
n (on R, R+ ) and − n (on T) is sharp for all n ≥ 2, attained asymptotically in
every two-cluster limit
n = a + b. On R, the same identity gives exact cubic spectral rigidity

d
spec dt
LR (Pt )+ |1⊥ ≡ {1, 2} for every cubic P ∈ P3 (R), while heat-flow linearization yields a
four-line proof of the exact Hermite spectrum {2/k : 1 ≤ k ≤ n − 1}.
Even in the supercritical regime where L̇κ becomes indefinite, the sum-of-squares laws imply
2
κ
2L2κ − L̇κ ⪰ n+c
n Lκ ≻ 0 (c0 = c−1 = 6, c+1 = 2) for every n ≥ 2. Integrating the variational
root-Jacobian equation K̇t = −Lκ (Pt )Kt proves unconditional all-n, finite-t single-factor inverseLaplacian heat-flow contraction
Z
n + cκ t
T
Lκ (Pt )+ − Kt Lκ (P )+ KtT ⪰
Ks→t Ks→t
ds ≻ 0
n
0
(together with the full two-sided inverse-Laplacian contraction for small-time heat kernels
(κ)
Q = Eε ) as well as unconditional strict second-order convexity of finite free Fisher information
along all three flows, whose leading coefficient (n + cκ )/n approaches 1 as n → ∞. Finally,
parametrizing rotation-normalized unitary cubics by the Steiner deltoid D3 converts ⊠3 into
complex multiplication and yields a three-line proof of general (asymmetric) n = 3 unitary
T
Gram contraction KP KPT + KQ KQ
⪯ I1⊥ with a strict factor-of-two surplus, alongside Hansen–
Pedersen–Jensen operator-monotone interpolation on α ∈ [0, 1]. All algebraic cores are formalized
constructively in Init-only Lean 4.36.0 (25 theorems, zero sorry, zero Classical.choice, zero
Lean.ofReduceBool) and corroborated by an AST-audited zero-float exact-Q verifier including
Pythagorean unit-circle configurations T ∩ Q(i).

1


Contents
1 Introduction and Main Results
1.1 Setup and Notation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
1.2 Statement of Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
1.3 Formal Verification and Organization . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
4
7

2 Tri-Geometry Finite Free Heat Flows and Variational Calculus

7

3 Proof of Theorem 1.1: Universal Divided-Difference Identities

10

4 Proof of Theorems 1.2 and 1.3: SOS Laws, Phase Transitions, and Rigidity
13
4.1 Proof of Theorem 1.2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
4.2 Proof of Theorem 1.3 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
5 Proof of Theorem 1.4: Finite-t Contraction and Fisher Convexity

16

6 Proof of Theorem 1.5: General n = 3 Unitary Gram Contraction and Operator
Interpolation
19
6.1 Proof of Theorem 1.5(a): Steiner Deltoid Pushforward Metric . . . . . . . . . . . . . 19
6.2 Proof of Theorem 1.5(b): Operator-Monotone Power Interpolation . . . . . . . . . . 21
7 Constructive Lean 4.36.0 Formalization and Zero-Float Exact-Q Verification

21

8 Discussion and Open Problems

23

1

Introduction and Main Results

Finite free probability, initiated by Marcus, Spielman, and Srivastava [10] and developed further
in [9, 4, 3, 11, 12, 8], equips spaces of degree-n polynomials with deterministic convolutions mirroring
Voiculescu’s free probability theory [13, 14, 5]. Three canonical geometries play a central role:
1. Additive real geometry (R, κ = 0): monic polynomials P ∈ Pn (R) with n distinct real
roots x1 < · · · < xn , endowed with finite free additive convolution ⊞n .
2. Multiplicative unitary geometry (T, κ = +1): monic polynomials P ∈ Pn (T) with n
distinct roots za = eiαa on the unit circle T = {z ∈ C : |z| = 1}, endowed with finite free
multiplicative convolution ⊠n .
3. Multiplicative positive geometry (R+ , κ = −1): monic polynomials P ∈ Pn (R+ ) with n
distinct positive real roots λa = exa > 0, also endowed with ⊠n .
A central theme in finite free probability is understanding the information-theoretic and
differential-geometric monotonicity properties of finite free convolutions and their heat semigroups [10, 11, 8, 6]. Recently, Garza-Vargas, Srivastava, and Stier [6] proved the finite free
Stam inequality and finite free entropy power inequality for ⊞n on R via root-Jacobian contractions
along additive convolution, raising natural questions about the exact second-order operator calculus
of the root-repulsion Laplacian Lκ (Pt ), the convexity of finite free Fisher information Φκn (Pt ) along
all three heat flows, and matrix-valued extensions of root-Jacobian contraction to multiplicative
convolutions on T and R+ . In particular, letting R = P ⋆n Q (⋆n = ⊞n on R, ⊠n on T or R+ ),
∂q(R)
∂q(R)
letting KP = ∂q(P
) and KQ = ∂q(Q) denote the root-coordinate Jacobians (in linear coordinates
qa = xa on R, angular coordinates qa = αa on T, and logarithmic coordinates qa = log λa on
R+ ), and letting Lκ (P ) be the weighted complete-graph root-repulsion Laplacian (Section 1.1),
the operator-valued Gram and inverse-Laplacian contraction inequalities (also highlighted in the
P
preprint [2]) ask whether on 1⊥ = {u ∈ Rn : a ua = 0}:
2


• Unitary Gram Contraction (on T):
T
KP KPT + KQ KQ
⪯ I1⊥ .

(1)

• Tri-Geometry Inverse-Laplacian Contraction (on R, T, and R+ ):
T
KP Lκ (P )+ KPT + KQ Lκ (Q)+ KQ
⪯ Lκ (R)+ ,

(2)

where Lκ (P )+ denotes the Moore–Penrose pseudoinverse of Lκ (P ).
In (1) and (2), the Loewner order A ⪯ B means B − A is positive semidefinite on 1⊥ .
The main discovery of this work is that the second-order variational geometry of the rootrepulsion Laplacian Lκ (Pt ) along all three canonical finite free heat flows is governed by an exact
family of all-n divided-difference and triangle-circulation sum-of-squares identities. These identities
yield sharp critical-dimension phase transitions for operator monotonicity of Lκ (Pt ) (n∗ = 6 → 7
on R and R+ ; n∗ = 2 → 3 on T), exact cubic spectral rigidity, a four-line heat-flow linearization
proof of the classical Calogero–Moser/Hermite spectrum [1], unconditional all-n strict second-order
convexity of finite free Fisher information across all three geometries, and unconditional all-n finite-t
single-factor inverse-Laplacian contraction (plus small-time two-sided (2)). Complementing the
heat-flow analysis, parametrizing rotation-normalized unitary cubics via the Steiner deltoid linearizes
⊠3 to complex multiplication and proves general asymmetric n = 3 unitary Gram contraction (1) in
three lines with an explicit factor-of-two surplus.

1.1

Setup and Notation

For P ∈ Pn (Mκ ) with distinct roots za ∈ Mκ and canonical coordinates qa (qa = xa on R, qa = αa
with za = eiαa on T, and qa = xa with λa = exa on R+ ), define the pairwise repulsion weights
wab = wba > 0 (a ̸= b) and root-repulsion score vector v κ (P ) = (v1κ , . . . , vnκ )T ∈ 1⊥ by
κ = 0 (R): wab =
κ = +1 (T): wab =
κ = −1 (R+ ): wab =

1
,
(xa − xb )2
1
b
4 sin2 αa −α
2

=

1
,
|za − zb |2

vaR =

X

1
,
x − xb
b̸=a a

(3)

vaT =

1X
αa − αb
cot
,
2 b̸=a
2

(4)

λa λb
1X
xa − xb
1 X λa + λb
1
R+
coth
=
. (5)
2 xa −xb = (λ − λ )2 , va = 2
2
2 b̸=a λa − λb
4 sinh 2
a
b
b̸=a

The associated symmetric root-repulsion Laplacian Lκ (P ) ∈ Rn×n has off-diagonal entries (Lκ )ab =
P
−wab (a ̸= b) and diagonal entries (Lκ )aa = b̸=a wab , so that for every u ∈ Rn ,
⟨u, Lκ u⟩ =

X

wab (ua − ub )2 ,

(Lκ u)a =

X

wab (ua − ub ).

b̸=a

1≤a<b≤n

Because wab > 0 for all a =
̸ b, Lκ (P ) is strictly positive definite on 1⊥ with kernel span{1}. Its
Moore–Penrose pseudoinverse Lκ (P )+ is symmetric, vanishes on span{1}, and equals (Lκ (P )|1⊥ )−1
on 1⊥ .
The finite free heat flow t 7→ Pt (t ≥ 0) is defined by the polynomial evolution equations
∂t Pt = − 21 ∂x2 Pt

(R),

∂t Pt = 12 D2 Pt − n2 DPt

(T),

∂t Pt = − 21 D2 Pt + n2 DPt

(R+ ), (6)

where D = z∂z on T and D = λ∂λ on R+ . As shown in Section 2, these correspond precisely to
convolution with the additive Hermite heat kernel Ht on R and the multiplicative heat semigroups
κ
ek (Pt ) = e− 2 k(n−k)t ek (P0 ) on T (κ = +1) and R+ (κ = −1), preserve simple roots in Mκ for all
t ≥ 0, induce the universal root ODE q̇a = vaκ (Pt ), and induce the universal root-Jacobian ODE

3


d
K̇t = −Lκ (Pt )Kt with K0 = In . Here and throughout, a dot denotes dt
along the heat flow, and
the finite free Fisher information and its dissipation functional are

Φκn (P ) := ∥v κ (P )∥22 ,

Ψκn (P ) := ⟨v κ (P ), Lκ (P )v κ (P )⟩.

For any vector u ∈ Rn and any triple of distinct indices (a, b, c), we introduce two fundamental
three-body invariants: the second divided difference (at nodes ζa ∈ C)
u[ζa , ζb , ζc ] :=

ua
ub
uc
+
+
,
(ζa − ζb )(ζa − ζc ) (ζb − ζa )(ζb − ζc ) (ζc − ζa )(ζc − ζb )

(7)

and the triangle circulation
Tabc (u) := Yab + Ybc + Yca ,

Yab := wab (ua − ub ).

(8)

Notice that Yba = −Yab , so Tabc (u) is antisymmetric under transpositions and invariant under cyclic
permutations of (a, b, c); hence Tabc (u)2 depends only on the unordered triple {a, b, c}.

1.2

Statement of Main Theorems

Theorem 1.1 (Universal Tri-Geometry Divided-Difference Identities). Let n ≥ 2, P ∈ Pn (Mκ ),
(κ)
and u ∈ Rn . Define the three-body divided-difference energy Eabc (u) on each unordered triple
1 ≤ a < b < c ≤ n by
2

(0)

2

(+1)

Eabc (u) := u[xa , xb , xc ] ,

Eabc (u) := u[za , zb , zc ] ,

(−1)

Eabc (u) := λa λb λc u[λa , λb , λc ] (λu)[λa , λb , λc ],
where (λu)j := λj uj . Then in all three geometries (κ ∈ {0, +1, −1}),
∥Lκ u∥22 = 2

2
wab
(ua − ub )2 + 2

X
1≤a<b≤n

⟨u, L̇κ u⟩ = −4

X

(κ)

Eabc (u),

X

(9)

1≤a<b<c≤n
2
wab
(ua − ub )2 + κ⟨u, Lκ u⟩ + 2

1≤a<b≤n

X

(κ)

Eabc (u),

(10)

1≤a<b<c≤n

and consequently
u, (2L2κ + L̇κ − κLκ )u = 6

X

(κ)

Eabc (u).

(11)

1≤a<b<c≤n
(κ)
In particular, on R and T we have Eabc (u) ≥ 0, yielding the universal Loewner upper bounds on 1⊥ :

d
LT (Pt )+ ⪯ 2 I1⊥ − LT (Pt )+ .
dt

d
LR (Pt )+ ⪯ 2 I1⊥ ,
dt

(12)

On R, the upper bound 2 is sharp for every n ≥ 2 and every P ∈ Pn (R): the score vector
d
v R (P ) = LR (P )x ∈ 1⊥ is an exact eigenvector of dt
LR (Pt )+ with eigenvalue 2. On T, equality holds
identically at n = 2.
Theorem 1.2 (All-n Triangle-Circulation SOS Laws and Sharp Phase Transitions). Let n ≥ 2,
P ∈ Pn (Mκ ), and u ∈ Rn . Then the following exact, zero-remainder sum-of-squares identities hold:
(a) Additive R:

u, (n − 6)L2R − nL̇R u = 6

(b) Positive R+ :


(n − 6)L2R+ − nL̇R+ u


X

Tabc (u)2 ≥ 0,

(13)

1≤a<b<c≤n

u,

= n ⟨u, LR+ u⟩ + 6

X

Tabc (u)2 ≥ 0,

(14)

1≤a<b<c≤n

(c) Unitary T:

u, (n − 2)L2T − nL̇T u


=n

b
X
cos2 αa −α
2
2
Tabc (u)2 ≥ 0.
αa −αb (ua − ub ) + 2
4
4
sin
2
1≤a<b<c≤n
1≤a<b≤n

X

4

(15)


Equivalently, on 1⊥ ,
d
6−n
LR (Pt )+ ⪰
I ⊥,
dt
n 1

6−n
d
LR (Pt )+ ⪰
I ⊥ + LR+ (Pt )+ ,
dt +
n 1

d
n−2
LT (Pt )+ ⪰ −
I ⊥ . (16)
dt
n 1

Consequently, global operator monotonicity of the root-repulsion Laplacian along heat flow exhibits
two sharp critical-dimension phase transitions:
• On R and R+ : L̇κ (Pt ) ⪯ 0 holds for every P ∈ Pn (Mκ ) if and only if n ≤ 6 (n∗ = 6 → 7).
• On T: L̇T (Pt ) ⪯ 0 holds for every P ∈ Pn (T) if and only if n = 2 (n∗ = 2 → 3).
Theorem 1.3 (Sharpness, Cubic Spectral Rigidity, and Equilibrium Spectra). Let n ≥ 2.
(a) Exact two-cluster asymptotic sharpness: For every n ≥ 2 and every integer split n = a+b
(a, b ≥ 1), taking two clusters of sizes a, b separated by distance R → ∞ on R (or at scale
ε ≪ 1 near λ = 1 on R+ ) shows that
inf

P ∈Pn (R)


λmin

d
LR (Pt )+ ⊥
dt
1


=

inf


P ∈Pn (R+ )

λmin

d
LR (Pt )+ ⊥
dt +
1


=

6−n
,
n

and taking two antipodal clusters of sizes a, b near z = +1 and z = −1 on T shows that
inf


P ∈Pn (T)

λmin

d
LT (Pt )+ ⊥
dt
1


=−

n−2
.
n

At n = 2, the infimum is attained
identically on R (value 2) and at antipodal root pairs on T

d +
6−n
2
(where dt
LT |1⊥ = 2 cos2 α1 −α
I
⊥
1 vanishes). On R+ (all n ≥ 2) the infimum n is strictly
2
n−2
unattained because LR+ (P )+ ≻ 0 on 1⊥ , and on T (n ≥ 3) the infimum − n is strictly
unattained because any nonzero u ∈ 1⊥ has at least two edges with ua ̸= ub that cannot both
b
satisfy cos αa −α
= 0 among n ≥ 3 distinct points on T.
2
(b) Cubic spectral rigidity on R: For every distinct-rooted real cubic P ∈ P3 (R), the 2 × 2
d
operator dt
LR (Pt )+ |1⊥ is isospectral with fixed eigenvalues
d
spec
LR (Pt )+ ⊥
dt
1


= {1, 2}.

(c) Exact Hermite and unitary equilibrium spectra: For the probabilists’ Hermite polynomial
Hn ∈ Pn (R) satisfying Hn′′ − xHn′ + nHn = 0, the Laplacian LR (Hn ) has exact eigenvalues
(k)
{k/2 : k = 0, 1, . . . , n − 1} with eigenvectors ηa = Hn−1−k (xa )/Hn′ (xa ), and


spec

d
LR (Hn,t )+
dt
t=0, 1⊥


= spec LR (Hn )+ |1⊥ =


2
: k = 1, 2, . . . , n − 1 .
k


Analogously, at the uniform unitary equilibrium Un (z) = z n − 1 ∈ Pn (T), LT (Un ) has exact

eigenvalues k(n−k)
: k = 0, 1, . . . , n − 1 and L̇T (Un ) = 0.
2
Theorem 1.4 (Unconditional All-n Finite-t Inverse-Laplacian Contraction and Fisher Convexity).
Let c0 = c−1 = 6 (on R and R+ ) and c+1 = 2 (on T). For every n ≥ 2 and every P ∈ Pn (Mκ ):
(a) Uniform operator positivity: Along the heat flow Pt ,
2Lκ (Pt )2 − L̇κ (Pt ) ⪰

n + cκ
Lκ (Pt )2 ≻ Lκ (Pt )2 ≻ 0
n

with an additional +LR+ (Pt ) term on R+ .

5

on 1⊥ ,

(17)


∂q(Pt )
(b) Finite-t single-factor inverse-Laplacian contraction: Let Ks→t := ∂q(P
denote the
s)
root-Jacobian propagator (Kt := K0→t ). Then for every finite t > 0,

Lκ (Pt ) − Kt Lκ (P )
+

+

n + cκ
⪰
n

KtT

Z t
0

T
Ks→t Ks→t
ds ≻ 0

on 1⊥ .

(18)

(κ)

(c) Small-time two-sided heat-kernel regime of (2): Let Eε denote the degree-n finite
(κ)
free heat kernel at time ε > 0, so Pε = P ⋆n Eε . Then for fixed P ∈ Pn (Mκ ) as ε → 0+ ,
√
(κ)
KE (κ) |1⊥ = OP ( ε) and KE (κ) Lκ (Eε )+ K T (κ) = OP (ε2 ), whereas the single-factor surplus (18)
Eε
ε
(κ)
n+cκ
2
is ⪰ ε n I1⊥ + OP (ε ). Hence the full two-sided inequality (2) holds strictly for Q = Eε
whenever 0 < ε < ε0 (P ) across all n ≥ 2 and all three geometries.
ε

(d) Strict second-order Fisher convexity: For every n ≥ 2 and every t ≥ 0,
d2 R
2(n + 6)
Φ (Pt ) ≥
∥LR (Pt )v R (Pt )∥22 > 0,
dt2 n
n
2(n + 2)
d2 T
Φ (Pt ) ≥
∥LT (Pt )v T (Pt )∥22 ≥ 0,
dt2 n
n
2(n + 6)
d2 R+
+
Φ (Pt ) ≥
∥LR+ (Pt )v R+ (Pt )∥22 + 2ΨR
n (Pt ) > 0,
dt2 n
n

(19)
(20)
(21)

with strict inequality in (20) whenever Pt is not a rotation of the uniform equilibrium z n − 1.
Theorem 1.5 (General n = 3 Unitary Gram Contraction and Interpolation). (a) Unitary Gram
contraction at n = 3: For any unitary cubics P, Q ∈ P3 (T) (without symmetry), letting
R = P ⊠3 Q, Gram contraction holds strictly on 1⊥ :
T
KP KPT + KQ KQ
≺ I1⊥ .

More precisely, after normalizing root products to 1 and mapping P 7→ wP = 13 (z1 + z2 + z3 )
into the open Steiner deltoid D3 = {w ∈ C : 2|w2 − w̄| < 1 − |w|2 }, the pushforward metric
G⊥ (w) = J⊥ (w)J⊥ (w)T satisfies the exact identity
!

T
6 J⊥ (wR ) I3 − KP KPT − KQ KQ
J⊥ (wR )T = A I2 − 2

Re B Im B
,
Im B − Re B

2 − w̄ ), yielding the universal
where A = (1 − |wP |2 )(1 − |wQ |2 ) > 0 and B = −(wP2 − w̄P )(wQ
Q
factor-of-two surplus


T
λmin 6 J⊥ (wR ) I3 − KP KPT − KQ KQ
J⊥ (wR )T = A − 2|B| >


1
(1 − |wP |2 )(1 − |wQ |2 ) > 0.
2
(22)

(b) Operator-monotone power interpolation: For any n ≥ 2 and any pair (P, Q) in R, T,
or R+ satisfying both Gram contraction (1) (α = 0) and Inverse-Laplacian contraction (2)
(α = 1), the interpolated inequality
T
KP (Lκ (P )+ )α KPT + KQ (Lκ (Q)+ )α KQ
⪯ (Lκ (R)+ )α

on 1⊥

(23)

holds for every exponent α ∈ [0, 1], whereas (23) fails strictly for every α < 0 already at n = 2
on R (and the Hansen–Pedersen–Jensen interpolation ceases to apply above α = 1, where
s 7→ sα is no longer operator monotone).

6


1.3

Formal Verification and Organization

Every polynomial identity, double-counting induction, critical-dimension dichotomy, and Steiner
deltoid factorization underlying Theorems 1.1–1.5 has been formalized constructively in standalone
Init-only Lean 4.36.0 (TriGeometryLaplacianSOS.lean, 25 audited theorems compiled under
-DwarningAsError=true with zero sorry, zero Classical.choice, and zero Lean.ofReduceBool).
In addition, an independent AST-audited zero-float rational verifier (verify_zero_float.py)
checks all nine tri-geometry identities across R, R+ , and Pythagorean unit-circle points T ∩ Q(i) for
n = 2, . . . , 8, certifies exact-Q supercritical negative Rayleigh quotients at n ≥ 7 (R, R+ ) and n ≥ 3
(T), verifies exact cubic trace/determinant rigidity (3, 2), checks the Hermite heat equation through
degree 10, and validates the deltoid metric and factor-of-two Gram surplus on 64 asymmetric
Pythagorean cubic pairs.
The remainder of the paper is organized as follows. Section 2 establishes the tri-geometry heat
PDEs, root-repulsion ODEs, Jacobian variational equations, and Fisher convexity derivatives in full
self-contained detail. Section 3 proves Theorem 1.1. Section 4 proves Theorems 1.2 and 1.3. Section 5
proves Theorem 1.4 and discusses the continuum n → ∞ scaling. Section 6 proves Theorem 1.5.
Section 7 summarizes the constructive Lean 4.36.0 formalization and exact-Q verification artifacts,
and Section 8 highlights concrete open problems.

2

Tri-Geometry Finite Free Heat Flows and Variational Calculus

We record the self-contained analytic foundations connecting the polynomial heat PDEs (6), finite
free convolutions, root dynamics, Jacobian propagators, and Fisher information derivatives across
all three geometries.
Proposition 2.1 (Heat PDEs, Convolutions, and Root ODEs). Let P0 ∈ Pn (Mκ ) have simple
roots in Mκ (κ ∈ {0, +1, −1}), and let Pt (t ≥ 0) solve (6). Then:
t

2

representation: On R, Pt = e− 2 ∂x P0 = P0 ⊞n Ht , where
(i) Semigroup and convolution
√
n/2
Ht (x) = t Hn (x/ t) is the scaled probabilists’ Hermite polynomial. On T (κ = +1) and
P
R+ (κ = −1), writing Pt (z) = nk=0 (−1)k ek (Pt )z n−k , the elementary symmetric polynomials
evolve diagonally as
κ
ek (Pt ) = e− 2 k(n−k)t ek (P0 )
(0 ≤ k ≤ n),
(24)
(κ)

so Pt = P0 ⊠n Et
free heat kernel.

(κ)

where Et (z) :=

k n − κ k(n−k)t z n−k is the multiplicative finite
k=0 (−1) k e 2

Pn


(ii) Preservation of simple roots: For every t ≥ 0, Pt remains in Pn (Mκ ) (all n roots remain
simple and stay in Mκ ) and depends smoothly on (t, q(0)).
(iii) Universal root ODE and variational Jacobian: In canonical coordinates q(t) ∈ Rn
(qa = xa on R, αa on T, log λa on R+ ), the roots satisfy
q̇a (t) = vaκ (Pt )

(1 ≤ a ≤ n),

(25)

κ

∂q(t)
a
the score velocity satisfies ∂v
∂qb = −(Lκ )ab , and the root-Jacobian propagator Ks→t = ∂q(s)
satisfies the matrix differential equation

∂
Ks→t = −Lκ (Pt ) Ks→t ,
∂t

Ks→s = In .

T 1 = 1, and K
Moreover, Ks→t 1 = 1, Ks→t
s→t |1⊥ is invertible for all 0 ≤ s ≤ t with


det Ks→t |1⊥ = exp −


7

Z t
s

tr Lκ (Pτ ) dτ


> 0.

(26)


Proof. (i) On R, write P (x) = ni=0 (−1)i ei (P )xn−i and Q(x) =
additive convolution is given explicitly by
P

(P ⊞n Q)(x) =

n
X

(−1)k xn−k

k=0

X (n − i)!(n − j)!
i+j=k

n! (n − k)!
t

j
n−j . Finite free
j=0 (−1) ej (Q)x

Pn

ei (P ) ej (Q) =

n
1 X
P (k) (x) Q(n−k) (0),
n! k=0
t

2

2

so differentiating commutes with ⊞n and e− 2 ∂x P0 = P0 ⊞n Ht since Ht (x) = e− 2 ∂x (xn ) [10]. On T
and R+ , the Euler operator D = z∂z acts on z n−k with eigenvalue n − k, so
n−k
1 2
n
= 21 (n − k)(n − k − n)z n−k = − 12 k(n − k)z n−k .
2D − 2 D z


Multiplying by κ ∈ {+1, −1} yields (24). Since ⊠n multiplies normalized elementary symmetric


(κ)
polynomials ek (P ⊠n Q)/ nk = (ek (P )/ nk )(ek (Q)/ nk ), we obtain Pt = P0 ⊠n Et .
(ii)–(iii) We prove preservation of simple roots, global C ∞ smoothness, and the universal root
ODE (25) simultaneously and completely self-containedly by solving the root ODE directly via
Coulomb log-energy monotonicity and matching it to the linear polynomial ODE (6).
Consider the open Weyl chamber Ωκ ⊂ Rn of strictly ordered simple root configurations:
Ω0 = Ω−1 := {q ∈ Rn : q1 < q2 < · · · < qn },

Ω+1 := {α ∈ Rn : α1 < α2 < · · · < αn < α1 + 2π}.

On Ωκ , the vector field v κ : Ωκ → Rn defined in (3)–(5) is C ∞ and equals the negative gradient
v κ (q) = −∇Vκ (q) of the Coulomb logarithmic potential
V0 (q) := −

X

log(qb − qa ),

V+1 (α) := −

a<b

X
a<b


log 2 sin

αb − αa 
,
2

qb − qa 
log 2 sinh
V−1 (q) := −
.
2
a<b
X


By Picard–Lindelöf, for any initial configuration q(0) ∈ Ωκ corresponding to P0 ∈ Pn (Mκ ), there
exists a unique maximal C ∞ solution q : [0, Tmax ) → Ωκ to q̇ = v κ (q). Along this trajectory:
(a) No finite-time escape to infinity: Since na=1 vaκ (q) = 0, the mean q̄ = n1
t. On T, Ω+1 with fixed mean ᾱ is bounded (|αa − ᾱ| < 2π). On R,
P

a qa (t) is constant in

P

n
n
X qa − qb
X
d X
2
qa vaR = 2
(qa − q̄) = 2
= n(n − 1),
dt a=1
q − qb
a=1
a<b a

so a (qa − q̄)2 grows linearly. On R+ , using the elementary bound u coth u ≤ 1 + u2 for all
u ∈ R,
P

n
n
X
d X
qa − qb
n
1X
nX
2
2
≤2
+
(qa − q̄) =
(qa − qb ) coth
(qa − qb ) = n(n − 1) +
(qa − q̄)2 ,
dt a=1
2
2
2
2
a=1
a<b
a<b

!

so Grönwall’s inequality prevents blowup to infinity on any bounded interval [0, T ].
(b) No finite-time root collision: Because q̇ = −∇Vκ (q), the Coulomb potential is monotonically
non-increasing:
d
Vκ (q(t)) = −∥v κ (q(t))∥22 ≤ 0 =⇒ Vκ (q(t)) ≤ Vκ (q(0)) < ∞.
dt
On any finite interval [0, T ] with T < Tmax , the pairwise gaps are bounded above by some
MT < ∞ (from (a)), so every term − log(· · · ) in Vκ (q(t)) is bounded below by a finite constant
−CT . Consequently, if any gap qb (t) − qa (t) → 0+ (or αn (t) − α1 (t) → 2π − on T), then
Vκ (q(t)) → +∞, contradicting Vκ (q(t)) ≤ Vκ (q(0)).
8


Hence q(t) stays in a compact subset of Ωκ on every bounded [0, T ], forcing Tmax = +∞ and C ∞
dependence of q(t) on (t, q(0)).
Q
Now define the monic polynomial Qt (z) := na=1 (z −za (t)) from this global simple-root trajectory
(za = xa on R, za = eiαa on T, za = exa on R+ ). We verify that Qt satisfies the exact linear
polynomial PDE (6):
• On R: ∂t Qt (x) = − na=1 ẋa b̸=a (x − xb ). At every root xa , both ∂t Qt (xa ) = −vaR Q′t (xa ) and
− 12 Q′′t (xa ) = −vaR Q′t (xa ) coincide. Since both ∂t Qt and − 12 ∂x2 Qt are polynomials of degree at
most n − 1 agreeing at n distinct points x1 , . . . , xn , they are identically equal: ∂t Qt = − 12 ∂x2 Qt .
P

Q

• On T: ∂t Qt (z) = − na=1 (iza α̇a ) b̸=a (z − zb ) has degree ≤ n − 1 with leading z n coefficient
P
0 and constant term 0 (since a α̇a = 0). Using D2 Qt (za ) = za2 Q′′t (za ) + za Q′t (za ) and
αa −αb
za
1
), we compute at each root za :
za −zb = 2 (1 − i cot
2
P

Q

1


1 2
n
2 D Qt − 2 DQt (za ) = (DQt )(za )

2

+

za
n
= −ivaT (DQt )(za ) = ∂t Qt (za ).
−
z
−
z
2
a
b
b̸=a
X

Since both sides have degree at most n − 1 and agree at n distinct points z1 , . . . , zn , ∂t Qt =
1 2
n
2 D Qt − 2 DQt identically.
• On R+ : ∂t Qt (λ) = − na=1 (λa ẋa )
xa −xb
λa
1
1
λa −λb − 2 = 2 coth
2 ,
P

b̸=a (λ − λb ) has degree ≤ n − 1, and at each root λa , using

Q

− 12 D2 Qt + n2 DQt (λa ) = −(DQt )(λa )


1

2

+

λa
n
−
= −vaR+ (DQt )(λa ) = ∂t Qt (λa ).
λ
−
λ
2
a
b
b̸=a
X

Again, both sides have degree ≤ n−1 and agree at n distinct points, so ∂t Qt = − 21 D2 Qt + n2 DQt
identically.
Because (6) is a linear finite-dimensional ODE on the space of monic degree-n polynomials with
initial condition Q0 = P0 , uniqueness forces Pt ≡ Qt for all t ≥ 0. In particular, Pt remains in
Pn (Mκ ) for all t ≥ 0 and its roots solve (25).
(κ)
(Moreover, for the heat kernels Et themselves at any t > 0, the implicit function theorem proof
(κ)
in Section 5 below shows Eε ∈ Pn (Mκ ) has simple roots for all sufficiently small ε > 0; propagating
(κ)
forward from t0 = ε by the global existence theorem just proved establishes Et ∈ Pn (Mκ ) for
every t > 0.)
κ
∂vaκ
a
Next, direct differentiation of (3)–(5) yields ∂v
∂qb = +wab = −(Lκ )ab for b ̸= a and ∂qa =
P
− b̸=a wab = −(Lκ )aa , i.e., Jvκ = −Lκ . Differentiating (25) with respect to q(s) gives (26). Since
Lκ is symmetric with Lκ 1 = 0, both 1 and 1⊥ are invariant under Ks→t , with Ks→t 1 = 1 and
T 1 = 1. Finally, Liouville’s formula applied to (26) restricted to 1⊥ gives det(K
Ks→t
s→t |1⊥ ) =
Rt
exp(− s tr Lκ (Pτ ) dτ ) > 0.
Lemma 2.2 (Pseudoinverse and Fisher Information Derivatives). Along any of the three finite free
heat flows Pt (κ ∈ {0, +1, −1}):
(i)


d
Lκ (Pt )+ = −Lκ (Pt )+ L̇κ (Pt )Lκ (Pt )+ .
dt

(ii) For any real scalar c and any symmetric matrix S with S1 = 0,

d
Lκ (Pt )+ ⪰ c I1⊥ + Lκ (Pt )+ SLκ (Pt )+
dt

and the same equivalence holds with ⪯.

9

⇐⇒

−L̇κ (Pt ) ⪰ c Lκ (Pt )2 + S

on Rn ,


(iii) The score vector satisfies v̇ κ (Pt ) = −Lκ (Pt )v κ (Pt ), and the first two time derivatives of the
finite free Fisher information Φκn (Pt ) = ∥v κ (Pt )∥22 are
d2 κ
Φ (Pt ) = 2 v κ , (2L2κ − L̇κ )v κ .
dt2 n

d κ
Φ (Pt ) = −2 Ψκn (Pt ) = −2⟨v κ , Lκ v κ ⟩ ≤ 0,
dt n

(27)

Proof. (i) Because Lκ (Pt ) has constant kernel span{1} and is symmetric, Lκ (Pt )Lκ (Pt )+ = P1⊥
d
+
+
is constant in t. Differentiating gives L̇κ L+
κ + Lκ dt (Lκ ) = 0. Left-multiplying by Lκ and using
d
d
+
+
L+
κ Lκ = P1⊥ and P1⊥ dt (Lκ ) = dt (Lκ ) yields (i).
(ii) Since Lκ |1⊥ is symmetric positive definite and therefore bijective on 1⊥ , setting u = L+
κw
+ )w⟩ = ⟨u, (−L̇ )u⟩ and
establishes a bijection between w ∈ 1⊥ and u ∈ 1⊥ , with ⟨w, (−L+
L̇
L
κ
κ κ κ
⟨w, w⟩ = ⟨u, L2κ u⟩. Since every term vanishes on span{1}, equivalence on 1⊥ and on Rn coincide.
(iii) By the chain rule and Proposition 2.1(iii), v̇ κ = Jvκ q̇ = −Lκ v κ . Hence
d κ
Φ = 2⟨v κ , v̇ κ ⟩ = −2⟨v κ , Lκ v κ ⟩ = −2Ψκn ,
dt n
and differentiating once more yields

d2 κ
Φn = −2 ⟨v̇ κ , Lκ v κ ⟩ + ⟨v κ , L̇κ v κ ⟩ + ⟨v κ , Lκ v̇ κ ⟩
2
dt

= −2 −2⟨v κ , L2κ v κ ⟩ + ⟨v κ , L̇κ v κ ⟩ = 2⟨v κ , (2L2κ − L̇κ )v κ ⟩.

3

Proof of Theorem 1.1: Universal Divided-Difference Identities

The proof of Theorem 1.1 rests on separating diagonal (two-body) and off-diagonal (three-body)
interactions in both ∥Lκ u∥22 and ⟨u, L̇κ u⟩, and recognizing that the exact same three-body algebraic
core governs all three geometries.
Lemma 3.1 (Universal Three-Body Algebraic Core). For any triple of distinct nodes and any real
numbers ua , ub , uc , let Yab := wab (ua − ub ), Ybc := wbc (ub − uc ), and Yca := wca (uc − ua ). Then in
all three geometries (κ ∈ {0, +1, −1}),
− Yab Ybc + Ybc Yca + Yca Yab


(κ)

= Eabc (u).

(28)

Proof. We verify (28) directly in each geometry (each cleared-denominator identity is also formalized
constructively in Lean 4.36.0 in Theorems 3, 5, and 7 of TriGeometryLaplacianSOS.lean).
Case κ = 0 (R). Write dab = xa − xb , dbc = xb − xc , dca = xc − xa , so dab + dbc + dca = 0.
Clearing the common denominator (dab dbc dca )2 , we have
(dab dbc dca )2 Yab Ybc + Ybc Yca + Yca Yab


= d2ca (ua − ub )(ub − uc ) + d2ab (ub − uc )(uc − ua ) + d2bc (uc − ua )(ua − ub ).
On the other hand,
u[xa , xb , xc ] =

−ua dbc − ub dca − uc dab
,
dab dbc dca

(0)

so (dab dbc dca )2 Eabc (u) = (ua dbc + ub dca + uc dab )2 . Expanding both sides using dab + dbc + dca = 0:
the coefficient of u2a on the left (with the overall minus sign) is d2bc , matching the right; the coefficient
of ua ub inside the parenthesis is +d2ca − d2ab + d2bc , and negating yields
d2ab − d2bc − d2ca = (dbc + dca )2 − d2bc − d2ca = 2dbc dca ,
which matches the ua ub coefficient 2dbc dca of (ua dbc + ub dca + uc dab )2 . By cyclic symmetry of (a, b, c),
all six monomial coefficients agree identically.
10


Case κ = −1 (R+ ). Set dab = λa − λb , dbc = λb − λc , dca = λc − λa , and wab = λa λb /d2ab .
Clearing (dab dbc dca )2 and dividing by λa λb λc , identity (28) is equivalent to
− λb d2ca (ua − ub )(ub − uc ) + λc d2ab (ub − uc )(uc − ua ) + λa d2bc (uc − ua )(ua − ub )


= (ua dbc + ub dca + uc dab )(λa ua dbc + λb ub dca + λc uc dab ).
Checking coefficients: the u2a coefficient on both sides is λa d2bc ; the ua ub coefficient on the left is
−λb d2ca + λc d2ab − λa d2bc , while on the right it is (λa + λb )dbc dca . Their difference is
λc (λa − λb )2 − λa (λb − λc )2 − λb (λc − λa )2 − (λa + λb )(λb − λc )(λc − λa ) = 0,
as verified directly by expanding in λc : the λ2c coefficient is −λa −λb +(λa +λb ) = 0; the λ1c coefficient
is (λa − λb )2 + 4λa λb − (λa + λb )2 = 0; and the λ0c coefficient is −λa λ2b − λb λ2a + (λa + λb )λa λb = 0.
By cyclic symmetry, (28) holds identically.
Case κ = +1 (T). By rotation invariance, assume without loss of generality that za , zb , zc =
̸ −1,
1+itj
and write zj = 1−itj via stereographic projection with tj = tan(αj /2) ∈ R (the boundary case where
one zj = −1 follows by continuity). Setting Pj := 1 + t2j and dab := ta − tb , we have
za − zb =

2i(ta − tb )
,
(1 − ita )(1 − itb )

wab =

Pa Pb
1
.
=
2
|za − zb |
4d2ab

Substituting za − zb into (7) gives
u[za , zb , zc ] =


i
(1 − ita )(1 − itb )(1 − itc ) h
ua dbc + ub dca + uc dab − i ta ua dbc + tb ub dca + tc uc dab ,
4dab dbc dca

and taking squared moduli yields
(+1)

Eabc (u) = |u[za , zb , zc ]|2 =

2 i
2
Pa Pb Pc h
.
+
t
u
d
+
t
u
d
+
t
u
d
u
d
+
u
d
+
u
d
a
a
ca
c
c
a
ca
c
bc
b b
ab
bc
b
ab
16d2ab d2bc d2ca

Clearing 16d2ab d2bc d2ca and factoring out Pa Pb Pc , identity (28) becomes
− Pb d2ca (ua − ub )(ub − uc ) + Pc d2ab (ub − uc )(uc − ua ) + Pa d2bc (uc − ua )(ua − ub )


= (ua dbc + ub dca + uc dab )2 + (ta ua dbc + tb ub dca + tc uc dab )2 .
Writing Pj = 1 + t2j , the constant part ‘1’ equals (ua dbc + ub dca + uc dab )2 by the already-proved
κ = 0 identity. For the quadratic part ‘t2j ’, the u2a coefficient is t2a d2bc on both sides, while the ua ub
coefficient on the left is −t2b d2ca + t2c d2ab − t2a d2bc . Using dab + dbc + dca = 0, we compute
t2c (ta − tb )2 − t2a (tb − tc )2 − t2b (tc − ta )2 − 2ta tb (tb − tc )(tc − ta ) = 0,
as seen by collecting powers of tc : the t2c coefficient is (ta − tb )2 − t2a − t2b + 2ta tb = 0; the t1c coefficient
is 2t2a tb + 2ta t2b − 2ta tb (ta + tb ) = 0; and the t0c coefficient is −t2a t2b − t2b t2a + 2t2a t2b = 0. By cyclic
symmetry, (28) holds identically.
Proof of Theorem 1.1. Step 1 (Proof of (9)). Using (Lκ u)a =
∥Lκ u∥22 =

n X
X
a=1 b̸=a

Yab

2

=

n X
X

2
Yab
+

a=1 b̸=a

P

2
b̸=a Yab , expand ∥Lκ u∥2 :

n X
X

Yab Yac .

a=1 b,c̸=a
b̸=c

2 (u −
In the first sum, each unordered pair {a, b} appears twice (since Yba = −Yab ), yielding 2 a<b wab
a
2
ub ) . In the second sum, grouping all six ordered triples (a, b, c) sharing the unordered triple {a, b, c}
and using Yac = −Yca gives

P

n X
X
a=1 b,c̸=a
b̸=c

Yab Yac = 2

X

Yab Yac + Yba Ybc + Yca Ycb = −2


1≤a<b<c≤n

X
1≤a<b<c≤n

11

Yab Ybc + Ybc Yca + Yca Yab .


Applying Lemma 3.1 immediately gives (9).
Step 2 (Proof of (10)). Differentiating wab along q̇a = vaκ yields
ẇab = −σab wab (vaκ − vbκ ),
where the unified factor σab is

σab =


2




x − xb


 a

(κ = 0, R),

αa − αb

2



xa − xb
λa + λb


coth
=
2
λa − λb
cot

(κ = +1, T),
(κ = −1, R+ ).

Observe the universal curvature identity linking σab to wab :
2
σab
= 4wab − κ

(κ ∈ {0, +1, −1}),

(29)

4
2
2
which holds because (xa −x
2 = 4wab (κ = 0), cot d = csc d − 1 = 4wab − 1 (κ = +1), and
b)

coth2 d = csch2 d + 1 = 4wab + 1 (κ = −1).
Now split the score difference vaκ − vbκ into the direct (a, b) repulsion term and the interaction
with all third particles c ∈
/ {a, b}:
vaκ − vbκ = σab +
Substituting this split into ⟨u, L̇κ u⟩ =

P


1 X
σac − σbc .
2 c̸=a,b

a<b ẇab (ua − ub )

2 yields:

• Two-body contribution: By (29),
−

X

2
σab
wab (ua − ub )2 =

1≤a<b≤n

X

2
(−4wab
+ κwab )(ua − ub )2

1≤a<b≤n

= −4

2
wab
(ua − ub )2 + κ⟨u, Lκ u⟩.

X
1≤a<b≤n

• Three-body contribution: Grouping by unordered triples {a, b, c}, the contribution of {a, b, c}
is
1X
(κ)
Habc (u) := −
σab wab (σac − σbc )(ua − ub )2 .
2 cyc
(κ)

(κ)

We verify Habc (u) = 2Eabc (u) in all three geometries:
1
1
(1) κ = 0 (R): 12 (σac − σbc ) = xa −x
− xb −x
= dbcdab
dca , so
c
c

X 2
−2
dab
(0)
Habc (u) = −
·
(ua − ub )2 =
3
cyc dab dbc dca

cyc dbc dca (ua − ub )
(dab dbc dca )2

P

2

.

Using dab + dbc + dca = 0, the coefficient of u2a in − cyc dbc dca (ua − ub )2 is −dbc (dca + dab ) =
d2bc , and the coefficient of ua ub is +2dbc dca , matching (ua dbc + ub dca + uc dab )2 identically.
(0)
(0)
Thus Habc (u) = 2Eabc (u).
P

λb +λc
λc dab
c
(2) κ = −1 (R+ ): 12 (σac − σbc ) = 21 λλaa +λ
−λc − λb −λc = dbc dca , hence


−λa λb λc
(−1)
Habc (u) =

cyc (λa + λb )dbc dca (ua − ub )
(dab dbc dca )2

P

2

.

Expanding the numerator, the coefficient of u2a is
−(λa + λb )dbc dca − (λc + λa )dab dbc = −λa dbc (dca + dab ) − dbc (λb dca + λc dab ) = 2λa d2bc
(since λb dca + λc dab = −λa dbc ), and the coefficient of ua ub is +2(λa + λb )dbc dca , matching
(−1)
(−1)
2(ua dbc +ub dca +uc dab )(λa ua dbc +λb ub dca +λc uc dab ) identically. Thus Habc (u) = 2Eabc (u).
12


a tb
(3) κ = +1 (T): In stereographic coordinates tj = tan(αj /2), we have σab = 1+t
ta −tb and

1
1
(σac − σbc ) =
2
2
so


1 + ta tc 1 + tb tc
−
ta − tc
tb − tc

−Pa Pb Pc
(+1)
Habc (u) =


=

(1 + t2c )(ta − tb )
Pc dab
,
=
2(tb − tc )(tc − ta )
2dbc dca

cyc (1 + ta tb )dbc dca (ua − ub )
8d2ab d2bc d2ca

P

2

.

Splitting 1 + ta tb : the ‘1’ part gives (ua dbc + ub dca + uc dab )2 by (1), while for the ‘ta tb ’ part
the u2a coefficient is −ta dbc (tb dca + tc dab ) = t2a d2bc and the ua ub coefficient is +2ta tb dbc dca ,
(+1)
matching (ta ua dbc + tb ub dca + tc uc dab )2 . Dividing by 8 yields 2Eabc (u).
Combining the two-body and three-body contributions establishes (10).
Step 3 (Proof of (11), (12), and sharpness). Multiplying (9) by 2 and adding (10) cancels
2 sum identically, giving (11). Since E (0) (u) ≥ 0 and E (+1) (u) ≥ 0, we obtain
the two-body wab
abc
abc
−L̇R ⪯ 2L2R and −L̇T ⪯ 2L2T − LT , which by Lemma 2.2(ii) are equivalent to (12). On R, setting
P
−xb
R
u = x = (x1 , . . . , xn )T gives (LR x)a = b̸=a (xxaa−x
2 = va (P ) ̸= 0, while every linear function
b)

has vanishing second divided difference x[xa , xb , xc ] = 0. Therefore ⟨x, (2L2R + L̇R )x⟩ =0. Since
+
d
+ R
2L2R + L̇R ⪰ 0, this forces (2L2R + L̇R )x = 0, so −L+
R L̇R LR (LR x) = 2LR x, i.e., dt LR (Pt ) v (P ) =
R
2
2v (P ). Finally, at n = 2 on T, the sum over triples is empty, so 2LT + L̇T − LT = 0 identically.

4

Proof of Theorems 1.2 and 1.3: SOS Laws, Phase Transitions,
and Rigidity

4.1

Proof of Theorem 1.2

Everything in Theorem 1.2 flows from a single three-variable identity combined with elementary
edge–triangle double counting.
2 (u − u )2 , E :=
Proof of Theorem 1.2. Let E1 := ⟨u, Lκ u⟩ = a<b wab (ua − ub )2 , E2 := a<b wab
a
3
b
P
P
(κ)
2
a<b<c Eabc (u), and ST :=
a<b<c Tabc (u) . For every unordered triple {a, b, c}, setting (x, y, z) =
(Yab , Ybc , Yca ) in the elementary identity

P

P

(x2 + y 2 + z 2 ) − 2 −(xy + yz + zx) = (x + y + z)2


and invoking Lemma 3.1 yields
(κ)

2
2
Yab
+ Ybc2 + Yca
− 2Eabc (u) = Tabc (u)2 .

Summing over all n3 unordered triples 1 ≤ a < b < c ≤ n and observing that every unordered
edge {a, b} lies in exactly n − 2 triangles {a, b, c} (formalized by induction on n in Theorem 11 of
TriGeometryLaplacianSOS.lean) gives the exact universal relation


(n − 2)E2 − 2E3 = ST .

(30)

By Theorem 1.1, we have L2 := ∥Lκ u∥22 = 2E2 + 2E3 and D := ⟨u, L̇κ u⟩ = −4E2 + 2E3 + κE1 . We
now evaluate the three linear combinations:
(a) Additive R (κ = 0):
(n − 6)L2 − nD = (n − 6)(2E2 + 2E3 ) − n(−4E2 + 2E3 ) = 6(n − 2)E2 − 12E3 = 6ST ≥ 0.
(b) Positive R+ (κ = −1):
(n − 6)L2 − nD = (n − 6)(2E2 + 2E3 ) − n(−4E2 + 2E3 − E1 )
= nE1 + 6 (n − 2)E2 − 2E3 = nE1 + 6ST ≥ 0.


13


(b) Unconditional All-n Heat-Flow Positivity Margin

Continuum limit −1 (n → ∞)

2.0

Contraction / convexity factor (n + cκ)/n

d
Sharp lower bound infP λmin ( dt
Lκ(Pt) + |1 ⟂ )

(a) Sharp Critical-Dimension Phase Transitions
6−n
ℝ and ℝL+̇κ: ≼
exact
n
0 (monotone)

Two-cluster witness (ℝ)
2
: exact − n −
n

1.5
n* =6→7
(ℝ, ℝ + )

1.0

Antipodal cluster witness ()

0.5

0.0

L̇κ̸ ≼ 0 (indefinite)

−0.5
n* =2→3
()

−1.0
2

4

6

8

10

12

14

16

ℝ, ℝ + : n +n 6 = 1 + 6n

4.0

: n +n 2 = 1 + 2n

Free continuum limit 1 (2‖LfreeHμt‖2)

3.5
3.0
2.5
2.0
1.5
1.0
2

4

6

Degree n

8

10

12

14

16

Degree n

Figure 1: Critical-dimension phase transitions and all-n positivity margins across R, R+,
n−2
d
+
and T. Panel (a): Exact lower bounds 6−n
n (R, R+ , blue) and − n (T, red) on λmin dt Lκ (Pt ) |1⊥
versus degree n, overlaid with two-cluster numerical witnesses matching both curves across n =
2, . . . , 16. Global operator monotonicity L̇κ ⪯ 0 breaks sharply at n∗ = 6 → 7 on R, R+ and at
n∗ = 2 → 3 on T; both curves converge to −1 as n → ∞. Panel (b): The finite-t contraction and
second-order Fisher convexity lower-bound factor (n + cκ )/n (1 + 6/n on R, R+ and 1 + 2/n on T),
remaining strictly above the continuum limit 1 for every n ≥ 2.
(c) Unitary T (κ = +1):
(n − 2)L2 − nD = (n − 2)(2E2 + 2E3 ) − n(−4E2 + 2E3 + E1 )
= n(4E2 − E1 ) + 2 (n − 2)E2 − 2E3 = n(4E2 − E1 ) + 2ST .


On T, every edge weight satisfies
2
4wab
− wab = wab (4wab − 1) = wab cot2

αa − αb
cos2 ((αa − αb )/2)
=
≥ 0,
2
4 sin4 ((αa − αb )/2)

proving (15).
Applying Lemma 2.2(ii) transforms (13)–(15) directly into (16). For the phase transitions, (16)
+
shows L̇R ⪯ 0 and L̇R+ ⪯ 0 for all n ≤ 6 (since 6−n
n ≥ 0 and LR+ ⪰ 0), and L̇T ⪯ 0 for n = 2
(since − 2−2
2 = 0). Conversely, Theorem 1.3(a) below constructs explicit configurations with strictly
d
Lκ (Pt )+ whenever n ≥ 7 (on R, R+ ) or n ≥ 3 (on T), establishing the
negative eigenvalues of dt
exact critical dimensions n∗ = 6 → 7 and n∗ = 2 → 3.

4.2

Proof of Theorem 1.3

Proof of Theorem 1.3. (a) Exact two-cluster attainment. Fix n ≥ 2 and any split n = a + b
with a, b ≥ 1. Partition {1, . . . , n} = A ⊔ B with |A| = a, |B| = b, and define the inter-cluster test
vector u ∈ 1⊥ by ui = b for i ∈ A and uj = −a for j ∈ B. Notice that ui − ui′ = 0 for any edge
inside A or inside B, while ui − uj = n for every cross edge (i, j) ∈ A × B.
On R: Place xi = i (i ∈ A) and xj = R + j (j ∈ B) with R → ∞. Every cross edge
(i, j) ∈ A × B has weight wij = R−2 + O(R−3 ), so (LR u)i = bnR−2 + O(R−3 ) for i ∈ A and
(LR u)j = −anR−2 + O(R−3 ) for j ∈ B, giving
∥LR u∥22 = ab2 n2 + ba2 n2 R−4 + O(R−5 ) = abn3 R−4 + O(R−5 ).


Now evaluate Tijk (u) on every triple {i, j, k}:
14


• If {i, j, k} ⊂ A or {i, j, k} ⊂ B, all three differences ui −uj , uj −uk , uk −ui vanish, so Tijk (u) = 0.
• If i, j ∈ A and k ∈ B, then ui − uj = 0, uj − uk = n, uk − ui = −n, so Tijk (u) = n(wjk − wik ) =
O(R−3 ). The case i ∈ A, j, k ∈ B is identical.
Hence i<j<k Tijk (u)2 = O(R−6 ). Dividing Theorem 1.2(a) by n∥LR u∥22 gives the exact Rayleigh
quotient for w = LR u ∈ 1⊥ :
P

d
(L+
⟨w, dt
⟨u, (−L̇R )u⟩
6−n 6
R )w⟩
=
=
+
n
∥w∥22
∥LR u∥22

P

i<j<k Tijk (u)
n∥LR u∥22

2

=

6−n
6−n
R→∞
+ O(R−2 ) −−−−→
.
n
n

On R+ : Set λi = 1 + εi (i ∈ A) and λj = 1 + εR + εj (j ∈ B) with ε → 0+ and εR → 0+
λi λj
−2 (1 + O(R−1 + εR)), so ∥L
2
while R → ∞ (e.g., ε = R−2 ). Then wij = (λi −λ
2 = (εR)
R+ u∥2 =
j)
abn3 (εR)−4 (1 + o(1)), whereas ⟨u, LR+ u⟩ = abn2 (εR)−2 (1 + o(1)) and
Dividing Theorem 1.2(b) by n∥LR+ u∥22 gives

P

Tijk (u)2 = O((εR)−4 R−2 ).


⟨u, (−L̇R+ )u⟩
6 − n ⟨u, LR+ u⟩ 6 Tijk (u)2
6−n
6−n
=
+
=
+
+ O (εR)2 + R−2 −→
.
2
2
2
n
n
n
∥LR+ u∥2
∥LR+ u∥2
n∥LR+ u∥2
P

On T: Place two antipodal clusters at αi = ri (i ∈ A) and αj = π + rj (j ∈ B) with r → 0+ .
α −α
Every cross edge (i, j) ∈ A × B has half-angle j 2 i = π2 + O(r), so
wij =

1
1
= + O(r2 ),
π
2
4
4 sin ( 2 + O(r))

cos2

αj − αi
= O(r2 ).
2

1
abn3 + O(r2 ), while both non-negative sums on the right-hand side
Consequently ∥LT u∥22 = 16
of Theorem 1.2(c) vanish as r → 0+ : every intra-cluster edge has ua − ub = 0, every cross edge
has cos2 ((αa − αb )/2) = O(r2 ), and every mixed triangle has Tijk (u) = n(wjk − wik ) = O(r2 ), so
P
Tijk (u)2 = O(r4 ). Dividing Theorem 1.2(c) by n∥LT u∥22 gives

⟨u, (−L̇T )u⟩
n−2
n−2
r→0+
=−
+ O(r2 ) −−−−→ −
.
2
n
n
∥LT u∥2
(b) Cubic spectral rigidity on R. At n = 3, there is a single unordered triple {1, 2, 3}. Let
τ ∈ 1⊥ denote the linear functional vector satisfying ⟨τ, u⟩ = T123 (u). Theorem 1.2(a) at n = 3
reads −3L2R − 3L̇R = 6τ τ T , i.e., −L̇R = L2R + 2τ τ T . Conjugating by L+
R gives
 + T
d
LR (Pt )+ = I1⊥ + 2 L+
R τ LR τ
dt

on 1⊥ .

Since dim(1⊥ ) = 2 and we add a rank-at-most-one positive semidefinite matrix to I1⊥ , the smaller
d
eigenvalue of dt
LR (Pt )+ |1⊥ is identically 1. By Theorem 1.1, the larger eigenvalue is at most 2 and

d
LR (Pt )+ |1⊥ = {1, 2} identically for
equals 2 on the eigenvector v R (P ) = LR x ̸= 0. Hence spec dt
every P ∈ P3 (R).
(c) Exact Hermite and unitary equilibrium spectra. For the probabilists’ Hermite
′′ − xH ′ + mH = 0, H ′ = mH
polynomials Hm (x) (Hm
m
√m
√ m−1 ), define the scaled heat-flow solutions
 m
m/2
Hm (x, t) := (1 + t)
Hm x/ 1 + t . Setting ξ = x/ 1 + t, direct differentiation shows


m
m
1
1
1
′
′′
∂t Hm (x, t) = (1 + t) 2 −1 mHm (ξ) − ξHm
(ξ) = − (1 + t) 2 −1 Hm
(ξ) = − ∂x2 Hm (x, t).
2
2
2

Hence for every k ∈ {0, 1, . . . , n − 1} and small ε, the perturbed polynomial Pε (x, t) := Hn (x, t) +
εHn−1−k (x, t) solves the heat equation ∂t Pε = − 21 ∂x2 Pε . Differentiating Pε (xεa (t), t) = 0 at ε = 0
yields the linearized root perturbation
ηa(k) (t) :=

∂xεa (t)
Hn−1−k (xa (t), t)
=−
∂ε ε=0
Hn′ (xa (t), t)
=−

(1 + t)(n−1−k)/2 Hn−1−k (xa )
= (1 + t)−k/2 ηa(k) (0),
(1 + t)(n−1)/2 Hn′ (xa )
15


(b) Finite-t Inverse-Laplacian Heat-Flow Contraction

(a) Universal Spectral Band, Hermite Flow & Cubic Rigidity

λmin(L(Pt) + − KtL(P) + KtT) on 1 ⟂

d
Eigenvalues of dt
Lℝ(Pt) + |1 ⟂

2.0

Every cubic P ∈ 3(ℝ)
has exact spec {1, 2}

1.5

1.0

0.5
n
Universal spectral band [ 6 −
n , 2]
n
Sharp lower boundary 6 −
n

0.0

Sharp upper boundary 2 (attained on vℝ = Lℝx)
−1
Hermite Hn spectrum {2/k}nk =
1

2

4

6

8

10−1
ℝ (n = 8, supercritical): exact λmin
ℝ (n = 8): Thm. 3 lower bound
 (n = 5): exact λmin

10

Cubic rigidity (n = 3): ≡ {1, 2} for all P ∈ 3(ℝ)

−0.5

100

 (n = 5): Thm. 3 lower bound

−2

ℝ + (n = 5): exact λmin

ℝ + (n = 5): Thm. 3 lower bound

10

12

0.0

Degree n

0.2

0.4

0.6

0.8

1.0

1.2

1.4

Heat-flow time t

Figure 2: Universal spectral band, Hermite spectrum, cubic rigidity, and finite-t cond
+
traction. Panel (a): Universal spectral envelope [ 6−n
n , 2] of dt LR (Pt ) |1⊥ (shaded), Hermite
eigenvalues {2/k}n−1
k=1 (blue circles), and exact cubic spectral rigidity at n = 3 (≡ {1, 2} for every
P ∈ P3 (R), orange diamonds). Panel (b): Exact finite-t inverse-Laplacian contraction margin
λmin (Lκ (PRt )+ − Kt Lκ (P )+ KtT ) on 1⊥ (solid curves) versus the Theorem 1.4(b) integral lower bound
t
n+cκ
T
n λmin ( 0 Ks→t Ks→t ds) (dashed curves) across supercritical R (n = 8 > 6), unitary T (n = 5),
and positive R+ (n = 5).
where xa = xa (0) are the roots of Hn . Since Hn−1−k has degree n − 1 − k < n, the n vectors
η (0) (0), . . . , η (n−1) (0) are linearly independent (by Lagrange interpolation at the simple roots of Hn ).
On the other hand, by Proposition 2.1(iii), any linearized root perturbation along the heat flow
satisfies η̇ (k) (t) = −LR (Hn,t )η (k) (t). Evaluating both expressions for η̇ (k) (0) at t = 0 immediately
gives
k
k
− η (k) (0) = η̇ (k) (0) = −LR (Hn ) η (k) (0) =⇒ LR (Hn ) η (k) (0) = η (k) (0)
(k = 0, 1, . . . , n − 1).
2
2
√
Furthermore, since xa (t) = 1 + t xa (0), we have LR (Hn,t ) = (1 + t)−1 LR (Hn ), so L̇R (Hn ) =
+
d
+
⊥
−LR (Hn ) and dt
LR (Hn,t )+ |t=0 = −L+
R (−LR )LR = LR (Hn ) , whose eigenvalues on 1 are {2/k :
k = 1, . . . , n − 1}. (This recovers the classical Ahmed–Bruschi–Calogero–Olshanetsky–Perelomov
spectrum [1] in four elementary lines.)
Analogously, on T at the uniform equilibrium Un (z) = z n − 1, note that k(n − k) is symmetric
under k ↔ n − k. Hence for each 1 ≤ k ≤ n − 1 and real phase ϕ, the self-inversive perturbation
1
Un (z) + εe− 2 k(n−k)t (eiϕ z n−k − e−iϕ z k ) solves ∂t P = ( 12 D2 − n2 D)P by (24) and retains all n simple
roots on T for small ε. Differentiating at ε = 0 shows the corresponding real angular Fourier
1
modes decay as e− 2 k(n−k)t , so LT (Un ) has exact eigenvalues k(n−k)
(k = 0, 1, . . . , n − 1). Since Un
2
is stationary under (6), L̇T (Un ) = 0.

5

Proof of Theorem 1.4: Finite-t Contraction and Fisher Convexity

A notable consequence of Theorem 1.2 is that although L̇κ ceases to be negative semidefinite once
n crosses the critical threshold (n ≥ 7 on R, R+ or n ≥ 3 on T), the combined curvature operator
2L2κ − L̇κ remains strictly positive definite for every n ≥ 2 with a uniform spectral margin exceeding
L2κ .
Proof of Theorem 1.4. (a) Uniform operator positivity. Multiplying 2L2κ − L̇κ by n and rewriting

16


via Theorem 1.2:
On R: n(2L2R − L̇R ) = (n + 6)L2R + (n − 6)L2R − nL̇R ⪰ (n + 6)L2R ,


On R+ : n(2L2R+ − L̇R+ ) = (n + 6)L2R+ + (n − 6)L2R+ − nL̇R+ ⪰ (n + 6)L2R+ + nLR+ ,


On T:

n(2L2T − L̇T ) = (n + 2)L2T + (n − 2)L2T − nL̇T ⪰ (n + 2)L2T .


Dividing by n > 0 gives (17).
(b) Finite-t single-factor inverse-Laplacian contraction. Restrict all operators to the
(n − 1)-dimensional invariant subspace 1⊥ , on which Lκ (Ps ) and Ks := K0→s are invertible for all
s ≥ 0 (Proposition 2.1(iii)). Define the smooth symmetric matrix-valued function on 1⊥ :
F (s) := Ks−1 Lκ (Ps )+ (KsT )−1

(s ≥ 0).

Differentiating Ks−1 Ks = I1⊥ using K̇s = −Lκ (Ps )Ks yields
d
(K −1 ) = −Ks−1 K̇s Ks−1 = Ks−1 Lκ (Ps ),
ds s


d
(KsT )−1 = Lκ (Ps )(KsT )−1 .
ds

d
Combining this with Lemma 2.2(i) ( ds
Lκ (Ps )+ = −Lκ (Ps )+ L̇κ (Ps )Lκ (Ps )+ ) and Lκ L+
κ = I1⊥ gives
T −1
+
T −1
T −1
F ′ (s) = Ks−1 Lκ L+
+ Ks−1 −L+
+ Ks−1 L+
κ (Ks )
κ L̇κ Lκ (Ks )
κ Lκ (Ks )


= Ks−1 Lκ (Ps )+ 2Lκ (Ps )2 − L̇κ (Ps ) Lκ (Ps )+ (KsT )−1 .
n+cκ
2
+
Applying part (a) (namely L+
κ (2Lκ − L̇κ )Lκ ⪰ n I1⊥ ) gives

F ′ (s) ⪰

n + cκ −1 T −1
Ks (Ks )
n

for all s ≥ 0.

Integrating F ′ (s) over s ∈ [0, t] (using F (0) = Lκ (P )+ ) gives
Kt−1 Lκ (Pt )+ (KtT )−1 − Lκ (P )+ ⪰

n + cκ
n

Z t
0

Ks−1 (KsT )−1 ds.

Finally, conjugating both sides by Kt on the left and KtT on the right, and noting the semigroup propT
erty Kt Ks−1 = Ks→t , yields (18). Strict positivity on 1⊥ follows immediately because Ks→t Ks→t
≻0
⊥
on 1 continuously for all s ∈ [0, t].
(c) Small-time two-sided heat-kernel regime of (2). Fix P ∈ Pn (Mκ ). As ε → 0+ ,
Ks→ε = I1⊥ + OP (ε) uniformly for s ∈ [0, ε], so (18) gives
Lκ (Pε )+ − Kε Lκ (P )+ KεT ⪰ ε

n + cκ
I1⊥ + OP (ε2 ).
n

(κ)

To control the second factor Eε rigorously as ε → 0+ , we first establish the exact small-ε root
√
(κ)
expansion qa (Eε ) = ε ha + O(ε3/2 ) (where h1 < · · · < hn are the distinct real roots of the
probabilists’ Hermite polynomial Hn ):
√
(κ)
(κ)
(0)
• Rigorous root expansion of Eε and scaling of Lκ (Eε )+ : On R, Eε (x) = εn/2 Hn (x/ ε) has
√
(0)
exact roots ya = ε ha , so LR (Eε )+ = εLR (Hn )+ . On T (κ = +1, γ = i) and R+ (κ = −1,
√
 κ
P
(κ)
γ = 1), note that γ 2 = −κ. Substituting z = eγ εξ into Eε (z) = nk=0 (−1)k nk e− 2 k(n−k)ε z n−k
√
n
and factoring out z n/2 = e 2 γ εξ yields the real-valued function (for ξ ∈ R)
n

√

n
X
e− 2 γ εξ (κ) γ √εξ 
1
n − κ k(n−k)ε ( n −k)γ √εξ
√ n Eε e
e 2
Fκ (ξ, ε) :=
= √ n
(−1)k
e 2
.
(γ ε)
(γ ε) k=0
k

!

√
ε 2
Comparing with the Taylor expansion of e− 2 ∂x (xn ): let s = γ ε (so s2 = −κε). Since
P
P
n
m
es( 2 −k)ξ = m≥0 sm! ( n2 − k)m ξ m and the finite difference nk=0 (−1)k nk p(k) vanishes for every
17


polynomial p(k) of degree < n while equaling (−1)n n! on k n , every power sr with r < n vanishes
s2

2j

identically in the sum! Evaluating the sn coefficient (matching e 2 k(n−k) = j≥0 2sj j! k j (n − k)j
P m
against m sm! ( n2 − k)m ξ m with 2j + m = n) gives precisely the Hermite polynomial Hn (ξ)
(κ)

P

(κ)

(as verified directly from the PDE ∂ε Eε = κ2 (D2 − nD)Eε , which rescales to ∂ε Fκ = O(1)
with initial limit Fκ (ξ, 0) = Hn (ξ)), and Fκ (ξ, ε) = Hn (ξ) + O(ε) smoothly in (ξ, ε) near
ε = 0! Because Hn has n simple real roots h1 < · · · < hn (Hn′ (ha ) ̸= 0), the Implicit
Function Theorem yields unique smooth real roots ξa (ε) = ha + O(ε) of Fκ (ξ, ε) = 0 for
(κ)
all sufficiently small ε > 0. Thus Eε has n simple roots in Mκ at canonical coordinates
√
(κ)
(κ)
qa (Eε ) = ε ha + O(ε3/2 ). Consequently wab (Eε ) = ε−1 (ha − hb )−2 (1 + O(ε)), giving
(κ)
Lκ (Eε )+ = εLR (Hn )+ + O(ε2 ) = O(ε) in all three geometries.
(κ)

(κ)

• Scaling of KE (κ) |1⊥ : Write Rε = P ⋆n Eε . For any root perturbation δq ∈ 1⊥ of Eε
ε
∥δq∥2 = 1:

with

√
P
(0)
(0)
– On R, δe1 (Eε ) = a δya = 0, while for every j ≥ 2, δej (Eε ) = O(ε(j−1)/2 ) = O( ε)
√
because ya = O( ε). Since P has simple roots, the roots of Rε depend smoothly on
(e1 (Rε ), . . . , en (Rε )) in a neighborhood of P (for ε sufficiently small depending on P ), and
(0)
δek (Rε ) is a linear combination of δej (Eε ) (1 ≤ j ≤ k) with P -dependent coefficients.
√
√
Because δe1 = 0, every δek (Rε ) = OP ( ε), whence KE (0) |1⊥ = OP ( ε).
ε

P
(κ)
– On T and R+ , the root product en (Eε ) = exp(γ a qa ) is invariant to first order under
√
√
δq ∈ 1⊥ . Writing za = eγqa with qa = O( ε), we have δza = γza δqa = γ(1 + O( ε))δqa , so

for every 1 ≤ k ≤ n,
δek (Eε(κ) ) =

n
X
∂ek
a=1

∂za

n
X
√
√
n−1
δqa + O( ε) = O( ε).
γ
k − 1 a=1

!

√

(1, . . . , 1) γδqa + O( ε) =

√
√
Therefore δek (Rε ) = OP ( ε) for all k, and since P has simple roots, KE (κ) |1⊥ = OP ( ε).
ε

√
(κ)
Combining KE (κ) |1⊥ = OP ( ε) with Lκ (Eε )+ = O(ε) gives
ε

KE (κ) Lκ (Eε(κ) )+ K T (κ) = OP (ε2 )
Eε

ε

on 1⊥ .

Therefore,
Lκ (Pε )+ − Kε Lκ (P )+ KεT − KE (κ) Lκ (Eε(κ) )+ K T (κ) ⪰ ε
Eε

ε

n + cκ
I1⊥ − OP (ε2 ) ≻ 0
n

for all 0 < ε < ε0 (P ).
d2 κ
(d) Strict second-order Fisher convexity. Combining Lemma 2.2(iii) ( dt
2 Φn (Pt ) =
κ
2
κ
κ
2⟨v , (2Lκ − L̇κ )v ⟩) with part (a) directly yields (19)–(21). On R and R+ , v (Pt ) ̸= 0 for all
t ≥ 0 (since the largest root has strictly positive score vnκ > 0), so Lκ v κ ̸= 0 and the right-hand
side is strictly positive. On T, LT v T = 0 if and only if v T = 0 (as v T ∈ 1⊥ ). Since v T = −∇V+1 (α)
P
a
and the Hessian of the angular Coulomb energy V+1 (α) = − a<b log(2 sin αb −α
) on Ω+1 ∩ 1⊥ is
2
⊥
precisely LT (α) ≻ 0, V+1 is strictly convex on the convex domain Ω+1 ∩ 1 and therefore has a
unique critical point modulo rotation, namely the equally spaced configuration Pt (z) = z n − eiθ .
Remark 5.1 (Formal Continuum Scaling Heuristic (n → ∞)). Under the standard free-probability
time rescaling τ = t/n (where empirical root measures µn (Pnτ ) converge to free Brownian motion
n−2
µτ [5, 11]), the finite-n curvature constants in Theorems 1.2 and 1.4 behave as 6−n
n → −1, − n →
n+cκ
−1, and n → 1 universally across all three geometries (Figure 1). Formally passing to the
continuum limit suggests that the continuum free-probability flow exhibits no global Laplacian
monotonicity (L̇free ̸⪯ 0), while retaining a positive second-order Fisher convexity bound with
18


coefficient 2. Establishing rigorous n → ∞ convergence of the operator bounds in (19)–(21) to the
continuum free Hilbert transform is an interesting open analytic problem; our finite-n theorems
prove that the sharp thresholds n∗ = 6 → 7 (R, R+ ) and n∗ = 2 → 3 (T) arise strictly from the
+6/n and +2/n discrete-curvature shifts.

6

Proof of Theorem 1.5: General n = 3 Unitary Gram Contraction
and Operator Interpolation

6.1

Proof of Theorem 1.5(a): Steiner Deltoid Pushforward Metric

Proof of Theorem 1.5(a). Because unitary multiplicative convolution ⊠3 commutes with rotations
T are rotation-invariant on 1⊥ , we may assume without loss of
z 7→ eiθ z and both KP KPT and KQ KQ
generality that the root products of P and Q equal 1, i.e., α1 + α2 + α3 = 0 (mod 2π) for P, Q, and
hence also for R = P ⊠3 Q.
Any monic cubic P ∈ P3 (T) with z1 z2 z3 = 1 satisfies e3 (P ) = 1 and e2 (P ) = e1 (P ) (since
z1 z2 + z2 z3 + z3 z1 = z1 z2 z3 (z̄3 + z̄1 + z̄2 ) = e1 (P )). Setting the normalized centroid
1
z1 + z2 + z3
w(P ) := e1 (P ) =
∈ C,
3
3
the polynomial is uniquely determined by w = w(P ) as P (z) = z 3 − 3wz 2 + 3w̄z − 1. Under ⊠3 ,
the normalized elementary symmetric polynomials multiply:
1
1
1
w(R) = e1 (P ⊠3 Q) = e1 (P ) · e1 (Q) = wP wQ .
3
3
3
∂(x,y)
Identify C ∼
= R2 via w = x + iy ↔ (x, y)T , and let J⊥ (P ) ∈ R2×3 denote the Jacobian ∂(α1 ,α2 ,α3 )
∂w
projected onto 1⊥ . Since ∂α
= 3i zj , subtracting the mean 3i w over j = 1, 2, 3 gives the j-th column
j
∼ R2 , the quadratic
of J⊥ (P ) as the real vector corresponding to i (zj − w) ∈ C. For any ξ ∈ C =
3

form of the 2 × 2 pushforward metric G⊥ (w) := J⊥ (P )J⊥ (P )T is
⟨ξ, G⊥ (w)ξ⟩ =

3 
X

2
 i
Re ξ¯ (zj − w)
3
j=1

3 

1 X
=
2|ξ|2 |zj − w|2 − ξ¯2 (zj − w)2 − ξ 2 (z̄j − w̄)2 .
36 j=1

Using |zj |2 = 1, 3j=1 zj = 3w, and
identically in terms of w:
P

3
X

2
2
2
j=1 zj = e1 − 2e2 = 9w − 6w̄, we evaluate both sums

P3

|zj − w|2 = 3 − 3|w|2 = 3(1 − |w|2 ),

j=1
3
X

(zj − w)2 = (9w2 − 6w̄) − 2w(3w) + 3w2 = 6(w2 − w̄).

j=1

Therefore, setting c(w) := w2 − w̄,
!

Re c(w) Im c(w)
6 G⊥ (w) = (1 − |w| )I2 − 2
.
Im c(w) − Re c(w)
2

The eigenvalues of 6G⊥ (w) are (1 − |w|2 ) ± 2|c(w)|, and its determinant is
det 6G⊥ (w) = (1 − |w|2 )2 − 4|w2 − w̄|2


= 1 − 6|w|2 − 3|w|4 + 8 Re(w3 ) =

19

Y
1
disc(P )
|za − zb |2 =
.
27 1≤a<b≤3
27

(31)


(Indeed, the polynomial discriminant of z 3 − 3wz 2 + 3w̄z − 1 is −27(1 − 6|w|2 − 3|w|4 + 8 Re(w3 )) =
Q
Q
− a<b (za − zb )2 , whose modulus equals a<b |za − zb |2 since |zj | = 1 and z1 z2 z3 = 1.) Because
P ∈ P3 (T) has distinct roots, G⊥ (w) is strictly positive definite, which is equivalent to the open
Steiner deltoid inequality:
1 − |w|2 > 0

and

2|w2 − w̄| < 1 − |w|2 .

(32)

Now differentiate the complex multiplication law wR = wP wQ with respect to the root angles of
P and Q (restricted to 1⊥ ). Denoting the real 2 × 2 matrix of multiplication by w ∈ C by
!

M (w) :=

Re w − Im w
,
Im w Re w

the chain rule gives
J⊥ (wR ) KP = M (wQ ) J⊥ (wP ),

J⊥ (wR ) KQ = M (wP ) J⊥ (wQ ).

To verify simultaneously that R = P ⊠3 Q has distinct roots on T (so J⊥ (wR ) : 1⊥ → R2 is invertible)
and that Gram contraction holds, define the 2 × 2 matrix
∆(wP , wQ ) := 6G⊥ (wP wQ ) − M (wQ ) 6G⊥ (wP ) M (wQ )T − M (wP ) 6G⊥ (wQ ) M (wP )T ,


where G⊥ (w) is defined
algebraically by (31) for every w ∈ C. For any 2 × 2 matrix S(A, c) :=

Re
c
Im
c
AI2 − 2 Im c − Re c and any w ∈ C, direct conjugation gives M (w)S(A, c)M (w)T = S(|w|2 A, w2 c),
because for every ξ ∈ C,
⟨M (w)T ξ, S(A, c)M (w)T ξ⟩ = |w̄ξ|2 A − 2 Re (w̄ξ)2 c = |w|2 A|ξ|2 − 2 Re(ξ¯2 w2 c).


Substituting (31) into ∆(wP , wQ ) immediately yields ∆(wP , wQ ) = S(A, B) with:
A = (1 − |wP |2 |wQ |2 ) − |wQ |2 (1 − |wP |2 ) − |wP |2 (1 − |wQ |2 ) = (1 − |wP |2 )(1 − |wQ |2 ),
2
2
2
2
B = (wP2 wQ
− w̄P w̄Q ) − wQ
(wP2 − w̄P ) − wP2 (wQ
− w̄Q ) = −(wP2 − w̄P )(wQ
− w̄Q ).

Multiplying the two strict deltoid inequalities (32) for wP and wQ yields
2|B| =


1
1
1
2
2|wP2 − w̄P | 2|wQ
− w̄Q | < (1 − |wP |2 )(1 − |wQ |2 ) = A,
2
2
2

so ∆(wP , wQ ) = S(A, B) ≻ 12 A I2 ≻ 0. Consequently,
6G⊥ (wR ) = ∆(wP , wQ ) + M (wQ ) 6G⊥ (wP ) M (wQ )T + M (wP ) 6G⊥ (wQ ) M (wP )T ≻ 0,


which implies det(6G⊥ (wR )) > 0, i.e., wR lies strictly inside the open Steiner deltoid D3 , proving
that R ∈ P3 (T) has three distinct roots on T and that J⊥ (wR ) : 1⊥ → R2 is a linear isomorphism.
Substituting the chain-rule relations J⊥ (wR )KP = M (wQ )J⊥ (wP ) and J⊥ (wR )KQ = M (wP )J⊥ (wQ )
then identifies
T
6 J⊥ (wR ) I3 − KP KPT − KQ KQ
J⊥ (wR )T = ∆(wP , wQ ) = S(A, B),


T ≺I
proving (22) and establishing KP KPT + KQ KQ
1⊥ for all P, Q ∈ P3 (T).

Example 6.1 (Symmetric n = 3 Unitary Cubics). When P, Q ∈ P3 (T) are conjugate-symmetric
with roots (e−ia , 1, eia ) and (e−ib , 1, eib ), setting x = sin2 (a/2) ∈ (0, 1) and y = sin2 (b/2) ∈ (0, 1)
gives wP = 1 − 34 x and wQ = 1 − 43 y on the real axis of D3 . The two eigenmodes on 1⊥ decouple into
√
√
an odd mode eodd = (1, 0, −1)/ 2 and an even mode eeven = (1, −2, 1)/ 6, with explicit rational
Gram surpluses
2xy 8(1 − x)(1 − y) + 1
 > 0,
(3x + 3y − 4xy) 3(1 − x)(1 − y) + xy
2xy(9 − 8xy)
2
2
1 − (kP,even
+ kQ,even
)=
> 0.
(3x + 3y − 4xy)2


2
2
1 − (kP,odd
+ kQ,odd
)=

20


(a) Steiner Deltoid 3 & Multiplication wR = wPwQ

(b) Exact Factor-of-Two Margin in General n = 3 Gram Contraction
1.0

0.45
−0.25
0.30
−0.50

2|w 2 − w|̄

0.60

wR = wPwQ

0.15
−0.75

Normalized Gram surplus

Im(w)

0.25
0.00

0.75

wP

Metric margin 1 − 1 − |w|2

wQ

0.50

A − 2|B|
A

0.90

0.75

0.8

0.6

0.4
Forbidden region ( < 1/2): impossible for any P, Q ∈ 3()
2,500 random asymmetric pairs (P, Q) ∈ 3()2

0.2

Exact identity: 1 −

Deltoid ∂3: 2|w 2 − w|̄ = 1 − |w|2

−0.5

0.0

0.5

1.0

2|B|
= 1 − 12 ρPρQ
A

Universal strict barrier 1/2 (ρP, ρQ < 1)

0.00

0.0

Re(w)

0.0

0.2

0.4

0.6

0.8

2|w 2 − w̄ |

1.0

2|w 2 − w̄ Q|

Anisotropy product ρPρQ = 1 −P |w |2P ⋅ 1 −Q|w |2
P

Q

Figure 3: Steiner deltoid geometry and factor-of-two surplus in general n = 3 unitary
Gram contraction. Panel (a): The open Steiner deltoid D3 = {w ∈ C : 2|w2 − w̄| < 1 − |w|2 }
shaded by the metric margin 1 − 2|w2 − w̄|/(1 − |w|2 ), together with an asymmetric multiplicative
convolution wR = wP wQ . Panel (b): Normalized Gram surplus (A − 2|B|)/A = 1 − 12 ρP ρQ across
2,500 random asymmetric pairs (P, Q) ∈ P3 (T)2 , lying identically on the line 1 − 12 ρP ρQ and strictly
above the universal Theorem 1.5(a) barrier 1/2.

6.2

Proof of Theorem 1.5(b): Operator-Monotone Power Interpolation

Proof of Theorem 1.5(b). Restrict all matrices to 1⊥ and write AP := Lκ (P )+ ≻ 0, AQ :=
Lκ (Q)+ ≻ 0, and AR := Lκ (R)+ ≻ 0. By hypothesis,
T
KP KPT + KQ KQ
⪯ I1⊥

and

T
KP AP KPT + KQ AQ KQ
⪯ AR .

For every α ∈ [0, 1], the function fα (s) = sα is operator concave and operator monotone on (0, ∞) [7].
By the Hansen–Pedersen operator Jensen inequality [7, Theorem 2.1] applied to the contractive
T ) (satisfying K K T + K K T ⪯ I ) and the positive operators (A , A ),
pair (KPT , KQ
P P
Q Q
P
Q
1⊥
T
T
KP AαP KPT + KQ AαQ KQ
⪯ KP AP KPT + KQ AQ KQ

α

⪯ AαR ,

where the second inequality uses operator monotonicity of s 7→ sα on [0, 1].
Conversely, (23) fails strictly for every α < 0 already
√ at n = 2 on R: takinga P with roots ±a band
Q with roots ±b (a, b > 0), R = P ⊞2 Q has roots ± a2 + b2 , so KP |1⊥ = √a2 +b2 , KQ |1⊥ = √a2 +b2 ,
2
2
2
2
and L+
R |1⊥ = 2a , 2b , 2(a + b ) respectively. Hence (23) reduces to

α
a2 (2a2 )α + b2 (2b2 )α
≤ 2(a2 + b2 )
⇐⇒ a2(α+1) + b2(α+1) ≤ (a2 + b2 )α+1 .
2
2
a +b

For every α < 0, the exponent p = α + 1 < 1 is strictly subadditive, so a2p + b2p > (a2 + b2 )p for
all a, b > 0. Above α = 1, the Hansen–Pedersen–Jensen interpolation mechanism ceases to apply
because s 7→ sα is neither operator concave nor operator monotone on (0, ∞) for any α > 1 [7].

7

Constructive Lean 4.36.0 Formalization and Zero-Float Exact-Q
Verification

To ensure complete mechanical certifiability of the algebraic core, we provide two independent
verification artifacts in the accompanying repository:

21


Table
1:
Audited
constructive
Init-only
Lean
4.36.0
declarations
in
TriGeometryLaplacianSOS.lean (-DwarningAsError=true, 0 sorry, 0 Classical.choice,
0 Lean.ofReduceBool).
#

Lean 4.36.0 Declaration

Mathematical Content

Axiom Footprint

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25

triangle_circulation_sos_identity
triangle_circulation_sos_nonneg
real_divided_diff_triangle_identity
real_heat_3body_cancellation_identity
positive_Rplus_divided_diff_triangle_identity
positive_Rplus_heat_3body_identity
unitary_T_stereographic_divided_diff_identity
unitary_T_stereographic_heat_3body_identity
unitary_T_edge_cot_sq_identity
unitary_T_edge_weight_nonneg
edge_triangle_double_counting
master_sos_identity_R
master_sos_identity_Rplus
master_sos_identity_T
master_upper_bound_tri_geometry
master_finite_t_integrand_R
master_finite_t_integrand_T
critical_dimension_phase_transitions
two_cluster_combinatorial_identity
cubic_rank1_rigidity_identity
deltoid_pushforward_metric_exact
deltoid_anisotropy_norm_multiplicative
deltoid_general_n3_unitary_gram_contraction
deltoid_discriminant_identity
symmetric_n3_unitary_gram_positivity

2(x2 + y 2 + z 2 ) − 4(−(xy + yz + zx)) = 2(x + y + z)2
4(−(xy + yz + zx)) ≤ 2(x2 + y 2 + z 2 )
Cleared-denominator R Lemma 3.1
Cleared-denominator R 3-body L̇ identity
Cleared-denominator R+ Lemma 3.1
Cleared-denominator R+ 3-body L̇ identity
Stereographic T Lemma 3.1
Stereographic T 3-body L̇ identity
(1 + t2a )(1 + t2b ) − (ta − tb )2 = (1 + ta tb )2
2 − w ≥ 0 on T
Non-negativity 4wab
ab
P
P
All-n induction (n − 2) a<b e = a<b<c (e + e + e)
All-n Theorem 1.2(a): (n − 6)L2 − nD = 6ST
All-n Theorem 1.2(b): (n − 6)L2 − nD = nE1 + 6ST
All-n Theorem 1.2(c): (n − 2)L2 − nD = n(4E2 − E1 ) + 2ST
All-n Theorem 1.1: 2L2 + D − κE1 = 6E3
All-n Theorem 1.4(a) on R, R+ : (n + 6)L2 ≤ n(2L2 − D)
All-n Theorem 1.4(a) on T: (n + 2)L2 ≤ n(2L2 − D)
Sharp dichotomies n ≤ 6 vs. n ≥ 7 and n = 2 vs. n ≥ 3
a(a − 1)b + ab(b − 1) = ab(a + b − 2)
n = 3 rank-one rigidity −D = L2 + 2ST
Exact 2 × 2 Deltoid factorization ∆(wP , wQ ) = S(A, B)
Complex norm multiplicativity |B|2 = |c1 |2 |c2 |2
Theorem 1.5(a): 16|B|2 < (A1 A2 )2 (2x margin)
det(6G⊥ (w)) = disc(P )/27
Example 6.1 odd/even numerator positivity

[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext]
[propext]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]

1. Constructive Init-only Lean 4.36.0 formalization (TriGeometryLaplacianSOS.lean):
Built with zero external dependencies (no Mathlib), using a self-contained verified multivariate
polynomial reflection engine (RingExpr.eq_of_norm) over Z, compiled cleanly under lean
-DwarningAsError=true. Table 1 catalogs all 25 audited theorems; #print axioms confirms
zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool across every declaration
(9 theorems use only [propext], and 16 theorems using omega or Nat induction use only
[propext, Quot.sound]).
2. AST-audited zero-float exact-Q verifier (verify_zero_float.py): Pure Python standardlibrary rational arithmetic (fractions.Fraction) that self-audits its own abstract syntax tree
to forbid all floating-point literals, float()/complex() casts, and numerical libraries. It passes
6/6 checks in under 5 seconds:
• Check 1: AST zero-float self-audit (0 violations).
• Check 2: All 9 tri-geometry identities of Theorems 1.1 and 1.2 across n = 2, . . . , 8 (3
rational configurations per n per geometry), including exact Pythagorean unit-circle points
2 +2it
a
a
za = 1−t1+t
∈ T ∩ Q(i) in exact Q(i) arithmetic.
2
a

• Check 3: Explicit rational two-cluster witnesses for n = 2, . . . , 10 certifying convergence
n−2
to 6−n
n (R, R+ ) and − n (T), and certifying strict negative Rayleigh quotients at n ∈
{7, 8, 9, 10} (R, R+ ) and n ∈ {3, . . . , 10} (T).
d +
d +
• Check 4: Exact-Q verification of tr( dt
LR |1⊥ ) = 3 and det( dt
LR |1⊥ ) = 2 (spectrum {1, 2})
across 12 distinct rational cubics.

• Check 5: Exact-Q Hermite ODE and polynomial heat-equation identities through degree 10.
• Check 6: Exact-Q verification of G⊥ (w), det(6G⊥ (w)) = disc /27, exact metric factorization
∆(wP , wQ ) = S(A, B), and strict factor-of-two surplus 16|B|2 < A2 across all 64 ordered
pairs of 8 distinct asymmetric Pythagorean unit-circle cubics with z1 z2 z3 = 1.

22


8

Discussion and Open Problems

Our results expose a tight algebraic hierarchy governing finite free heat flows across R, T, and R+ ,
while clarifying where new geometric ideas are needed to resolve the remaining finite free operator
conjectures:
1. Unitary Gram Contraction for n ≥ 4 (Conjecture 1.10 of [2]): Our Steiner deltoid
proof of Theorem 1.5(a) relies on the exact pushforward metric G⊥ (w) being quadratic in the
single complex coordinate w = e1 /3 at n = 3. For n ≥ 4, the rotation-normalized unitary
polynomial space Pn (T)/T has real dimension n − 1 parametrized by (e1 , . . . , e⌊n/2⌋ ), and the
T becomes an (n − 1) × (n − 1) polynomial matrix in (e , ē ). Extending
pushforward metric J⊥ J⊥
k k
the deltoid Schur-complement factorization to n ≥ 4 remains open (notably, naive Haar-unitary
expectation Jensen already fails slightly at tight symmetric n = 3 configurations, confirming
that the polynomial pushforward structure is sharper than Haar-averaging).
2. Global Finite-t Two-Sided Inverse-Laplacian Contraction (Conjecture 1.11 of [2]):
Theorem
1.4(b)–(c) proves the single-factor finite-t contraction Lκ (Pt )+ − Kt Lκ (P )+ KtT ⪰
R
n+cκ t
T
0 Ks→t Ks→t ds unconditionally for all n ≥ 2 and all t > 0, as well as the full two-sided
n
(κ)

2
κ
inequality for Q = Eε at small ε > 0. Upgrading the worst-case floor n+c
n Lκ to retain the
n+6 2
2
2
sharp v-mode factor (where 2LR − L̇R achieves eigenvalue 4LR rather than n LR ) appears
essential to dominate the finite-t second-factor term KEt Lκ (Et )+ KET t globally for all t > 0.

3. Higher-Order Discrete Bakry–Émery Calculus: Theorem 1.1 and Theorem 1.2 provide
exact second-order Bochner-type identities for finite free heat flows. Do third-order derivatives
of Φκn (Pt ) admit analogous four-body divided-difference sum-of-squares laws, yielding complete
monotonicity of finite free Fisher information or sharper quantitative finite free entropy power
inequalities?

References
[1] S. Ahmed, M. Bruschi, F. Calogero, M. A. Olshanetsky, and A. M. Perelomov. Properties
of the zeros of the classical polynomials and of the Bessel functions. Il Nuovo Cimento B,
49:173–199, 1979.
[2] AI Research Repository.
Unitary finite free information theory on the circle,
2026.
AIRR Record ARR-2026-6JH1PBJ008938A7P, https://airr.science/papers/
ARR-2026-6JH1PBJ008938A7P/.
[3] Octavio Arizmendi, Jorge Garza-Vargas, and Daniel Perales. Finite free cumulants: multiplicative convolutions, genus expansion and infinitesimal distributions. Transactions of the
American Mathematical Society, 376:4383–4420, 2023.
[4] Octavio Arizmendi and Daniel Perales. Cumulants for finite free convolution. Journal of
Combinatorial Theory, Series A, 155:244–266, 2018.
[5] Philippe Biane. Free Brownian motion, free stochastic calculus and random matrices. In
Free Probability Theory, volume 12 of Fields Institute Communications, pages 1–19. American
Mathematical Society, 1997.
[6] Jorge Garza-Vargas, Nikhil Srivastava, and Zack Stier. Finite free Stam inequality and finite
free entropy power inequality, 2026.
[7] Frank Hansen and Gert K. Pedersen. Jensen’s operator inequality. Bulletin of the London
Mathematical Society, 35(4):553–564, 2003.
[8] Zakhar Kabluchko. Repeated differentiation and free unitary Poisson process, 2022.
23


[9] Adam W. Marcus. Polynomial convolutions and (finite) free probability, 2021.
[10] Adam W. Marcus, Daniel A. Spielman, and Nikhil Srivastava. Finite free convolutions of
polynomials. Probability Theory and Related Fields, 182:807–848, 2022.
[11] Dimitri Shlyakhtenko and Terence Tao. Fractional free convolution powers. Indiana University
Mathematics Journal, 71(6):2551–2594, 2022.
[12] Stefan Steinerberger. Free convolution powers via roots of polynomials. Experimental Mathematics, 32(4):567–572, 2023.
[13] Dan Voiculescu. The analogues of entropy and of Fisher’s information measure in free probability
theory, I. Communications in Mathematical Physics, 155(1):71–92, 1993.
[14] Dan Voiculescu. The analogues of entropy and of Fisher’s information measure in free probability
theory, V: Noncommutative Hilbert transforms. Inventiones Mathematicae, 132:189–227, 1998.

24
