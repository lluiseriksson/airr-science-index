# Exact All-SU(N) Non-Abelian Background-Field Magnetic Plaquette Zeeman Factorization, Exact Rational Wilson Cosine-Softening, Savvidy Tachyon Dispersion, and One-Loop Asymptotic-Freedom Flow on 4D tilde-D4 vs. Z^4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6XXQY9PF5F8CA8N6/](https://airr.science/papers/ARR-2026-6XXQY9PF5F8CA8N6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6XXQY9PF5F8CA8N6/ARR-2026-6XXQY9PF5F8CA8N6-v1.pdf](https://airr.science/papers/ARR-2026-6XXQY9PF5F8CA8N6/ARR-2026-6XXQY9PF5F8CA8N6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6XXQY9PF5F8CA8N6` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills theory, lattice gauge theory, D4 root lattice, background-field gauge, asymptotic freedom, Savvidy instability, Hofstadter spectrum, Balaban renormalization group, interval arithmetic, computer-assisted proof
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266xxqy9pf5f8ca8n6.v1](https://n2t.net/ark:/77985/a1arr20266xxqy9pf5f8ca8n6.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) Non-Abelian Background-Field Magnetic Plaquette Zeeman Factorization, Exact Rational Wilson Cosine-Softening, Savvidy Tachyon Dispersion, and One-Loop Asymptotic-Freedom Flow on 4D tilde-D4 vs. Z^4. AIRR.SCIENCE, ARR-2026-6XXQY9PF5F8CA8N6 (v1). https://airr.science/papers/ARR-2026-6XXQY9PF5F8CA8N6/

```bibtex
@article{arr_2026_6xxqy9pf5f8ca8n6,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) Non-Abelian Background-Field Magnetic Plaquette Zeeman Factorization, Exact Rational Wilson Cosine-Softening, Savvidy Tachyon Dispersion, and One-Loop Asymptotic-Freedom Flow on 4D tilde-D4 vs. Z^4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6XXQY9PF5F8CA8N6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6XXQY9PF5F8CA8N6/},
}
```

## Abstract

We establish the exact one-loop non-Abelian background-field gauge (BFG) Hessian and magnetic vacuum-polarization framework around a constant chromomagnetic flux B for all SU(N) (N >= 2) Wilson lattice gauge theories on the four-dimensional unit-volume D_4 root lattice tilde-D4 = 2^{-1/4} D_4 and on the hypercubic lattice Z^4. Three exact theorems are proved and verified by a zero-float, 65-/35-digit outward-rounded interval certifier (24 certified rows across three tables), a 7-test independent verification suite, and 5 standalone zero-axiom Lean 4.36.0 Nat arithmetic consistency checks. First (Theorem 2.1), for every m-gon Wilson plaquette (m = 3 triangles on tilde-D4, m = 4 squares on Z^4), the quadratic fluctuation Hessian in a charged root sector E_alpha ([H, E_alpha] = (h_a - h_b) E_alpha = q_alpha E_alpha) factorizes identically as (1/2) cos((h_a+h_b) Phi_p / 2) M_m(theta) with M_m(theta) = cos(theta/2) 1_m 1_m^T - i sin(theta/2) S_m, (S_m)_{rs} = sgn(s - r), and theta = q_alpha Phi_p. Combining the exact all-SU(N) Casimir completeness identity sum_{A=1}^{N^2-1} Tr(T_A^2 H^2) = (N^2-1)/(4N) with the exact orthogonal-projector trace Tr(H_BFG^Lambda(k)^{-1} H_{W,phys}^Lambda(k)) = rank P_{ker G_Lambda^*(k)} (11 on tilde-D4 vs. 3 on Z^4 at every k != 0), we obtain the closed-form rational Wilson cosine-softening susceptibility chi_cos^{Z^4}(N) = -(N^2-1)/(8N) vs. chi_cos^{tilde-D4}(N) = -11(N^2-1)/(64N) (exact ratio 11/8 = 1.375, excess -3(N^2-1)/(64N) from the 8 optical link modes of tilde-D4). Second (Theorem 3.1), we prove exact non-perturbative gauge invariance H_W^Lambda(B) G_Lambda(B) = 0 and xi-independence of Gamma_{1-loop}(B; xi) at all fluxes, exact full-spectrum unitary equivalence between the M x M magnetic torus (even M >= 4) at B_coord = 4*pi/M and a 1D Landau-gauge Bloch chain, exact Hofstadter ghost edges 3 - sqrt(3) (M=6) and 4 - 2*sqrt(2) (M=8) on Z^4, certified Savvidy tachyon eigenvalues lam_Sav^Lambda(B) < 0 for M in {6,8,12,16}, and the exact O(B_phys^2) lowest Landau-level expansion lam_FP^Lambda(B_phys) = B_phys - c_LL^Lambda B_phys^2 + O(B_phys^3) with c_LL^{tilde-D4} = 1/(6*sqrt(2)) < 1/8 = c_LL^{Z^4} (ratio 3*sqrt(2)/4), where non-commuting Weyl-squeezing {Pi_0, Pi_1}^2 doubles the naive O(4)-isotropic value 1/(12*sqrt(2)). Third (Theorem 4.1), we derive the exact all-SU(N) three-channel decomposition +1 - 3 - 9 = -11 of b_0(N) = 11N/(48*pi^2) — isolating -9N/(48*pi^2) (81.8% of asymptotic freedom) in the Wilson skew-Toeplitz Zeeman term — and certify strictly negative finite-mass one-loop susceptibility chi_det^Lambda(m^2) < 0 via 35-digit Hermitian interval Cholesky log-determinants on the M = 6 magnetic strip for m^2 in {8,6,5,4}.

## Full Text

AIRR.SCIENCE · ARR-2026-6XXQY9PF5F8CA8N6 v1 [Mathematical Physics] 6 Dec 2026

Exact All-SU(N ) Non-Abelian Background-Field Magnetic
Plaquette Zeeman Factorization, Exact Rational Wilson
Cosine-Softening, Savvidy Tachyon Dispersion, and One-Loop
Asymptotic-Freedom Flow on 4D D̃4 vs. Z4
Lluís Eriksson∗
December 6, 2026

Abstract
We establish the exact one-loop non-Abelian background-field gauge (BFG) Hessian and
magnetic vacuum-polarization framework around a constant chromomagnetic flux B for all
SU(N ) (N ≥ 2) Wilson lattice gauge theories on the four-dimensional unit-volume D4 root lattice
D̃4 = 2−1/4 D4 and on the hypercubic lattice Z4 . Three exact theorems are proved and verified by
a zero-float, 65-/35-digit outward-rounded interval certifier (24 certified rows across three tables),
a 7-test independent verification suite, and 5 standalone zero-axiom Lean 4.36.0 Nat arithmetic
consistency checks. First (Theorem 2.1), for every m-gon Wilson plaquette (m = 3 triangles
on D̃4 , m = 4 squares on Z4 ), the quadratic fluctuation Hessian in a charged root sector Eα
b
([H, Eα ] = (ha −hb )Eα = qα Eα , Tr(Eα E−α ) = 12 ) factorizes identically as 12 cos( ha +h
Φp ) Mm (θ)
2
T
with Mm (θ) = cos(θ/2)1m 1m − i sin(θ/2)Sm , (Sm )rs = sgn(s − r), and θ = qα Φp . Combining
PN 2 −1
the exact all-SU(N ) Casimir completeness identity A=1 Tr(TA2 H 2 ) = (N 2 − 1)/(4N ) with the
Λ
Λ
exact orthogonal-projector trace Tr(HBFG
(k)−1 HW,phys
(k)) = rank Pker G∗Λ (k) (11 on D̃4 vs. 3 on
4
Z at every k ̸= 0), we obtain the closed-form rational Wilson cosine-softening susceptibility
4
2
4
χZcos (N ) = −(N 2 − 1)/(8N ) vs. χD̃
cos (N ) = −11(N − 1)/(64N ) (exact ratio 11/8 = 1.375,
2
excess ∆χcos (N ) = −3(N − 1)/(64N ) arising from the 8 optical link modes of D̃4 ). Second
Λ
(Theorem 3.1), we prove exact non-perturbative gauge invariance HW
(B)GΛ (B) = 0 and ξindependence of Γ1-loop (B; ξ) at all fluxes, exact full-spectrum unitary equivalence between
the M × M magnetic torus
√ at Bcoord = 4π/M and
√ a 1D Landau-gauge Bloch chain, exact
Hofstadter ghost edges 3 − 3 (M = 6) and 4 − 2 2 (M = 8) on Z4 , certified Savvidy tachyon
2
eigenvalues λΛ
Sav (B) < 0 for M ∈ {6, 8, 12, 16}, and the exact O(Bphys ) lowest Landau-level
√
4
2
3
4
expansion λΛ
(Bphys ) = Bphys − cΛ
Bphys
+ O(Bphys
) with cD̃
= 1/(6 2) < 1/8 = cZLL (exact
FP
LL
LL
√
ratio 3 2/4), where the non-commuting
Weyl-squeezing commutator {Π0 , Π1 }2 doubles the
√
naive O(4)-isotropic value 1/(12 2). Third (Theorem 4.1), we derive the exact all-SU(N )
three-channel decomposition +1 − 3 − 9 = −11 of b0 (N ) = 11N/(48π 2 )—isolating −9N/(48π 2 )
(81.8% of asymptotic freedom) in the Wilson skew-Toeplitz Zeeman term—and certify strictly
2
negative finite-mass one-loop susceptibility χΛ
det (m ) < 0 via 35-digit Hermitian interval Cholesky
log-determinants on the M = 6 magnetic strip for m2 ∈ {8, 6, 5, 4}.

1

Introduction

In Bałaban’s constructive renormalization group (RG) program for four-dimensional SU(N ) Yang–
Mills theory [1, 2, 9], every ultraviolet blocking step shifts the effective inverse squared coupling by the
universal one-loop beta-function coefficient b0 (N ) ln L plus a lattice-dependent finite renormalization
constant, classically accessed via the background-field method around a constant chromomagnetic
flux [13, 12, 7, 4, 10]. While Z4 has a single square plaquette per coordinate plane and 4 links
per site, the 4D D4 root lattice D̃4 = 2−1/4 D4 (body-centered hypercubic lattice [3]) possesses 12
∗

Independent
Researcher,
ARR-2026-6XXQY9PF5F8CA8N6.

Östersund,

Sweden.

1

Correspondence:

airr.science,

record


positive root links and 32 triangular plaquettes per site, W (F4 ) isotropy through order O(p4 ), and
strictly sharper single-step Bałaban fluctuation-covariance and Landau-gauge saddle-point regularity
constants [5, 6].
Constructing the exact non-Abelian background-field Hessian around a finite constant chromomagnetic field B on D̃4 poses three mathematical questions that have not previously been resolved
in closed form or certified without floating-point arithmetic:
1. How does the exact second variation of the SU(N ) Wilson triangular plaquette action (m = 3)
compare to the hypercubic square (m = 4) around an arbitrary finite Abelian flux Φp H, and
4
what is the exact closed-form rational Wilson cosine-softening (tadpole) susceptibility χD̃
cos (N )
4
Z
2
versus Dashen–Gross’s χcos (N ) = −(N − 1)/(8N ) [4]?
2. Does the continuum-matched D̃4 magnetic BFG operator preserve exact non-perturbative
D̃4
gauge invariance HW
(B)GD̃4 (B) = 0 and ξ-independence of Γ1-loop (B; ξ) at arbitrary finite
flux B, how does the 4D magnetic torus reduce to a 1D Landau-gauge Bloch chain, and what
2
Z4
4
is the exact O(Bphys
) lowest Landau-level dispersion cD̃
LL versus cLL = 1/8 despite the O(4)
classical isotropy of D4 at O(p4 )?
3. How does the universal one-loop asymptotic-freedom coefficient b0 (N ) = 11N/(48π 2 ) decompose into Landau diamagnetism, minimal covariant curvature, and the Wilson skew-Toeplitz
Zeeman spin coupling, and can strictly negative finite-mass one-loop magnetic susceptibility
2
4
χΛ
det (m ) < 0 be certified rigorously on both D̃4 and Z ?
Scope. This paper establishes exact one-loop non-Abelian background-field structural theorems,
exact closed-form rational susceptibilities, exact non-commuting Landau-level asymptotics, and
computer-assisted interval certifications of the finite-flux Savvidy/Hofstadter spectrum and strip
log-determinant flow on D̃4 and Z4 . It addresses the one-loop background-field and perturbative
coupling-flow sector of constructive lattice Yang–Mills theory and does not claim a non-perturbative
construction of the 4D continuum limit or mass gap.

2

Exact All-SU(N ) Plaquette Zeeman Factorization and Rational
Wilson Cosine-Softening

Let Λ ∈ {Z4 , D̃4 } be normalized to unit physical 4-volume per site. On Z4 , sites lie in Z4 with
4 positive unit links eµ (µ = 0, 1, 2, 3) and 6 unit square plaquettes per site. On D4 = {x ∈
P
Z4 : 3µ=0 xµ ∈ 2Z}, the unit cell has coordinate volume 2, so rescaling by aphys = 2−1/4 gives
D̃4 = 2−1/4 D4 with unit physical volume per site, 12 positive root links Φ+ = {ei ±ej : 0 ≤ i < j ≤ 3}
of physical length 21/4 , and 32 canonical equilateral triangular plaquettes per site (each bounded by
three roots e1 + e2 + e3 = 0).
2 −1
1
Fix an orthonormal Hermitian basis {TA }N
A=1 of su(N ) with Tr(TA TB ) = 2 δAB , and let H ∈
1
1
2
su(N ) be any Cartan generator normalized to Tr(H ) = 2 (concretely, H = 2 diag(1, −1, 0, . . . , 0)).
For a constant chromomagnetic field Bphys in the (0, 1)-plane, let Bcoord = Bphys on Z4 and
Bcoord = 2−1/2 Bphys on D̃4 (since physical areas scale by a2phys = 2−1/2 ). The continuum-matched
Wilson action is
1
2c X
Λ
SW
(U ) = 2Λ
Re Tr(IN − Up ),
cZ4 = 1,
cD̃4 = ,
(1)
2
g0 p∈P
Λ

where each plaquette p = (e1 , . . . , em ) (m = 4 on Z4 , m = 3 on D̃4 ) has background holonomy
(0)
Up = eiΦp H with Φp = Bcoord for (0, 1)-squares on Z4 and Φp = 12 a01 (p)Bcoord on D̃4 , where
aµν (p) = e1,µ e2,ν − e1,ν e2,µ ∈ {−1, 0, +1} is the exact doubled projected area. Out of the 32 triangles
P
(0)
per site of D̃4 , 8 have a01 = +1, 8 have a01 = −1, and 16 have a01 = 0, so p/site Re Tr(IN − Up ) =
2
4
2
4
16 · 41 · 18 Bphys
+ O(Bphys
) = 12 Bphys
+ O(Bphys
); with cD̃4 = 12 , the classical magnetic action density
2
equals 2g12 Bphys
on both Z4 and D̃4 .
0

2


Theorem 2.1 (All-SU(N ) m-Gon Zeeman Factorization and Rational Wilson Cosine-Softening).
(0)
Let N ≥ 2 and expand Ue = eiAe Ue (Ae ∈ su(N )) around an Abelian constant-flux background
(0)
Up = eiΦp H with Tr(H 2 ) = 12 . For any m-gon plaquette p = (e1 , . . . , em ) (m ≥ 3), denote the
(0)

(0)

parallel-transported edge fluctuations by Xr = Wr Aer Wr−1 , where Wr = Ue1 · · · Uer−1 (W1 = IN ).
Then:
1. Exact m-gon Hessian and Zeeman factorization. The second-order variation of
Re Tr(IN − Up ) is
δ (2) Re Tr(IN − Up ) =

m
X


1X
Tr cos(Φp H) Xr2 +
Re Tr eiΦp H Xr Xs .
2 r=1
1≤r<s≤m

(2)

In any Cartan mode ([H, Ta ] = 0), eiΦp H acts via cos(Φp H) alone. Diagonalizing H =
diag(h1 , . . . , hN ), in any charged root sector Eα = √12 eab ∈ su(N )C (a < b, Tr(Eα E−α ) = 12 ,
[H, Eα ] = qα Eα with qα = ha − hb ) and Xr = xr Eα + x̄r E−α , setting θ = qα Φp , the exact
Hermitian quadratic form on x = (x1 , . . . , xm )T ∈ Cm is
ha + hb
1
cos
Φp x† Mm (θ) x,
2
2
 
 
θ
θ
1m 1Tm − i sin
Sm ,
Mm (θ) = cos
2
2


δ (2) Re Tr(IN − Up ) =


(Sm )rs = sgn(s − r) ∈ {−1, 0, +1},
(3)

which reduces to 12 x† Mm (θ) x whenever ha + hb = 0 (in particular, for all of SU(2) and for
the maximal-charge (1, 2) root of every SU(N ) under H = 21 diag(1, −1, 0, . . . , 0)).
2. Exact all-SU(N ) Casimir sum. Independently of the choice of normalized H ∈ su(N ) with
Tr(H 2 ) = 12 ,
2 −1
NX

Tr(TA2 H 2 ) =

A=1

N2 − 1
.
4N

(4)

2
3. Exact rational orthogonal-projector cosine-softening law. Averaging the O(Bphys
)
cos
Wilson cosine-softening perturbation δHW,A (B) of Γ1-loop (B) over the six coordinate planes in
Feynman BFG (ξ = 1), the exact m2 = 0 infinite-volume susceptibilities are rational functions
of N :

11(N 2 − 1)
,
64N
3(N 2 − 1)
4
D̃4
∆χcos (N ) = χcos
(N ) − χZcos (N ) = −
,
64N
4

χZcos (N ) = −

N2 − 1
,
8N

4
χD̃
cos (N ) = −

(5)

4

11
Z
4
with universal N -independent ratio χD̃
cos (N )/χcos (N ) = 8 = 1.375. On the 256-site periodic
torus T4Λ = Λ/(4Λ) at m2 = 0 (excluding k = 0), both susceptibilities scale identically by
4
4
255/256: for SU(2), χZcos (2; T4 ) = −765/4096 and χD̃
cos (2; T4 ) = −8415/32768, preserving the
exact ratio 11/8.
(0)

(0)

Proof. Part 1. Writing Up = eiX1 eiX2 · · · eiXm Up by iteratively conjugating Uer = eiAer Uer past
Wr , the exact O(X 2 ) Taylor expansion of the ordered product is




m
X

m
X
1X

Xr2 −
Xr Xs + O(X 3 ) eiΦp H .
Up = I N + i
Xr −
2
r=1
r=1
1≤r<s≤m

Taking − Re Tr(·) and using cyclicity of trace plus Hermiticity Xr† = Xr , H † = H yields (2) directly
(since Re Tr(eiΦp H Xr2 ) = Tr(cos(Φp H)Xr2 )). Now let H = diag(h1 , . . . , hN ) and Eα = √12 eab ,
3


E−α = √12 eba (a < b), so Xr = xr Eα + x̄r E−α satisfies Xr2 = 12 |xr |2 (eaa + ebb ) and Xr Xs =
1
2 (xr x̄s eaa + x̄r xs ebb ). Setting qα = ha − hb and θ = qα Φp , the diagonal terms (r = s) evaluate to


θ
1
1
ha + hb
1
|xr |2 .
Tr cos(Φp H)Xr2 =
cos(ha Φp ) + cos(hb Φp ) |xr |2 = cos
Φp cos
2
4
2
2
2


 

For each off-diagonal pair 1 ≤ r < s ≤ m, using Re(uz + vz̄) = Re((u + v̄)z) with z = x̄r xs ,
h
i

1
Re eihb Φp + e−iha Φp x̄r xs
2 


ha + hb
= cos
Φp Re e−iθ/2 x̄r xs
2


1
ha + hb
= cos
Φp x̄r e−iθ/2 xs + x̄s e+iθ/2 xr .
2
2

Re Tr eiΦp H Xr Xs =


Since e∓iθ/2 = cos(θ/2) ∓ i sin(θ/2) for r < s and r > s respectively, summing over all r, s yields (3)
identically.

P 2 −1
1
1
Part 2. By the su(N ) completeness relation N
A=1 (TA )ij (TA )kl = 2 δil δjk − N δij δkl , contracting
P 2 −1 2
N 2 −1
2
j = k gives the quadratic Casimir N
A=1 TA = 2N IN . Multiplying by H and taking the trace
P
2 −1
N 2 −1
2 2
with Tr(H 2 ) = 12 yields N
A=1 Tr(TA H ) = 4N , proving (4).
Part 3. Expanding cos(Φp H) = IN − 21 Φ2p H 2 + O(Φ4p ) in (2), the unperturbed plaquette weight
in color channel A is Tr(TA2 ) = 12 while the O(Φ2p ) softening perturbation is − 21 Φ2p Tr(TA2 H 2 ). Hence
the exact relative cosine-softening factor on plaquette p in color channel A is
1
2
εA
p =−

Φ2p Tr(TA2 H 2 )
= −Φ2p Tr(TA2 H 2 ).
Tr(TA2 )

2
Averaging Φ2p over the six coordinate planes (µ < ν) gives a plaquette-independent constant Φ̄2Λ Bphys
:

• On Z4 , each square lies in exactly one of the 6 planes, so 16

(µν) 2
2
= 16 Bphys
, i.e. Φ̄2Z4 = 16 .
µ<ν Φp

P

• On D̃4 , every triangle p has edge vectors e1 , e2 ∈ D4 with ∥e1 ∥2 = ∥e2 ∥2 = 2 and e1 · e2 = −1,
so by Lagrange’s identity
aµν (p)2 = ∥e1 ∥2 ∥e2 ∥2 − (e1 · e2 )2 = 4 − 1 = 3.

X
0≤µ<ν≤3
(µν) 2

1
2
2
2
2
Since Φp
= 14 aµν (p)2 Bcoord
= 18 aµν (p)2 Bphys
, the 6-plane average is 16 · 38 Bphys
= 16
Bphys
,
1
2
i.e. Φ̄D̃ = 16 .
4

Hence the color-diagonal 6-plane-averaged cosine-softening operator equals
cos

2
Λ
δH W,AA = −Φ̄2Λ Bphys
Tr(TA2 H 2 ) HW,phys
.
Λ
Because the unperturbed B = 0 propagator HBFG,phys
(k)−1 ⊗ IN 2 −1 is proportional to the identity
in color space, any off-diagonal color couplings Tr(H 2 {TA , TB }) (A ̸= B, possible in rotated Cartan
cos 
−1
bases for N ≥ 3) drop out identically from the first-order trace 12 Tr (HBFG,phys
⊗ IN 2 −1 )δH W .
Λ
Λ
Λ
Using the exact orthogonality HW,phys
(k)GΛ (k) = 0, the product HBFG,phys
(k)−1 HW,phys
(k) =
Pker G∗Λ (k) is an exact orthogonal projector of constant rank dΛ − 1 at every k ̸= 0 (dZ4 − 1 = 3,
2
2
dD̃4 − 1 = 11). Dividing the O(Bphys
) vacuum-energy density by 12 Bphys
yields
2
χΛ
cos (N ) = −Φ̄Λ (dΛ − 1)

2 −1
NX

Tr(TA2 H 2 ) = −Φ̄2Λ (dΛ − 1)

A=1
2

N2 − 1
.
4N

(6)

2

1
Substituting (Φ̄2Z4 , dZ4 − 1) = ( 16 , 3) gives − 12 · N4N−1 = − N8N−1 ; substituting (Φ̄2D̃ , dD̃4 − 1) = ( 16
, 11)
4

11(N 2 −1)
N 2 −1
gives − 11
. On T4Λ (256 sites), excluding the single k = 0 mode multiplies the
16 · 4N = −
64N

Brillouin-zone average by 255/256, giving −765/4096 and −8415/32768 for N = 2.
4


Table 1: Certified Table 1 (8 rows, verbatim from ym231_certified.json): exact all-SU(N ) Casimir
P
Z4
4
completeness sum A Tr(TA2 H 2 ) and Wilson cosine-softening susceptibilities χD̃
cos vs. χcos in infinite
volume (m2 = 0, Rows 1–4) and on the 256-site periodic torus T4Λ at m2 ∈ {4, 2, 1, 0} (Rows 5–8, all
256 momenta evaluated in 35-digit interval Cholesky without orbit assumptions). Decimal entries
χΛ
and ratio are strict outward lower bounds.
cos
P

Row Regime

A

4

4

Tr(TA2 H 2 )

4
χD̃
cos exact

χZcos exact

4
χD̃
cos

χZcos

4

Z
4
χD̃
cos /χcos

−33/128
−11/24
−165/256
−385/384

−3/16
−1/3
−15/32
−35/48

−0.257813
−0.458334
−0.644532
−1.002605

−0.187500
−0.333334
−0.468750
−0.729167

1.375000
1.375000
1.375000
1.375000

−0.205126
−0.227550
−0.241287
−0.256806

−0.120818
−0.145915
−0.163417
−0.186768

1.697819
1.559468
1.476506
1.375000

1
2
3
4

SU(2), m2 = 0 (∞ vol)
SU(3), m2 = 0 (∞ vol)
SU(4), m2 = 0 (∞ vol)
SU(6), m2 = 0 (∞ vol)

3/8
2/3
15/16
35/24

5
6
7
8

SU(2) T4 , m2 = 4
SU(2) T4 , m2 = 2
SU(2) T4 , m2 = 1
SU(2) T4 , m2 = 0

3/8
3/8
3/8
3/8

35-digit iv
65-digit iv
35-digit iv
65-digit iv
35-digit iv
65-digit iv
−8415/32768 −765/4096

Remark 2.2 (Optical-mode origin of the 11/8 ratio). Equation (6) gives a transparent structural
3(N 2 −1)
3
N 2 −1
4
decomposition of χD̃
cos (N ): the 3 acoustic transverse modes contribute − 16 · 4N = − 64N ,
2
2
8
· N4N−1 = − N8N−1 .
while the 8 gapped optical link modes of the 12-link D4 star contribute − 16
At finite IR regulator m2 > 0, the optical modes remain strictly stiffer than the acoustic modes
√
D̃4
Z4
4
(HBFG,phys
(k) has optical gap ≥ 2 2 [5]), which enhances χD̃
cos /χcos monotonically above 1.375 as
m2 grows (Table 1, Rows 5–8).

3

Magnetic BFG Gauge Invariance, 1D Bloch Chains, Savvidy
Tachyon Spectrum, and Quantum Weyl-Squeezing Landau Levels

We now construct the exact finite-flux magnetic BFG operators on Z4 and D̃4 in the qα = 1
charged root sector (which governs SU(2) and the maximal-charge sector of every SU(N )). Fix
a Landau-gauge magnetic potential Acoord (x) = (0, Bcoord x0 , 0, 0) in coordinate units. On Z4 , the
link phases are u(x,e0 ) = 1, u(x,e1 ) = eiBcoord x0 , and u(x,e2 ) = u(x,e3 ) = 1. On D̃4 , we assign to every
positive root link (x, x + r) (r ∈ Φ+ ) the exact midpoint Peierls phase

1 
u(x,r) = exp iBcoord r1 x0 + r0 ,
2


(7)

with u(x+r,−r) = u∗(x,r) . Around every canonical triangle (x, x + v1 , x + v2 ) with edges e1 = v1 ,
e2 = v2 − v1 , e3 = −v2 , the signed sum of Peierls phases simplifies algebraically to
h


Φp = Bcoord e1,1 x0 + 12 e1,0 + e2,1 x0 + e1,0 + 12 e2,0 + e3,1 x0 + e1,0 + e2,0 + 12 e3,0

i

1
1
(8)
= Bcoord (e1,0 e2,1 − e1,1 e2,0 ) = a01 (p)Bcoord ,
2
2
using e1 + e2 + e3 = 0, independently of the base site x.
Λ (B)
Let GΛ (B) be the magnetic covariant gradient (GΛ (B)ω)(x,r) = ωx − u(x,r) ωx+r , and let HW
be the Wilson Hessian assembled from (3) with M4 (Bcoord ) on Z4 and 12 M3 ( 12 a01 (p)Bcoord ) on D̃4 .
Defining the continuum-matched physical operators
1
4
Z4
Z4
HBFG,phys
(B; ξ) = HW
(B) + GZ4 (B)GZ4 (B)∗ ,
−∆ZFP,phys (B) = GZ4 (B)∗ GZ4 (B), (9)
ξ
√
1
D̃4
D̃4
(B) + √ GD̃4 (B)GD̃4 (B)∗ ,
HBFG,phys
(B; ξ) = 3 2 HW
3 2ξ
1
∗
4
−∆D̃
(10)
FP,phys (B) = √ GD̃4 (B) GD̃4 (B),
3 2
we establish the following theorem.
5


Theorem 3.1 (Non-Perturbative Gauge Invariance, ξ-Independence, Bloch Reduction, and Quantum
Weyl-Squeezing Landau Levels). For all Bcoord ∈ R and both lattices Λ ∈ {Z4 , D̃4 }:
1. Exact non-perturbative gauge invariance and ξ-independence. The constant-flux
Λ (U ) for every B
Abelian configuration (7) is an exact stationary point of SW
coord ∈ R. Consequently,
Λ
HW
(B) GΛ (B) = 0
identically for all Bcoord ∈ R,
(11)
and on any finite periodic magnetic torus where GΛ (B)∗ GΛ (B) > 0, the one-loop effective action (evaluated with ln | det | at m2 = 0, or equivalently with the standard real loga1
∗
Λ
Λ
rithm at any IR shift m2 > |λΛ
Sav (B)| on ker G ) Γ1-loop (B; ξ) = 2 ln | det HBFG,phys (B; ξ)| −
ln det(−∆Λ
FP,phys (B)) satisfies
1
Λ
ΓΛ
1-loop (B; ξ) − Γ1-loop (B; 1) = − |V | ln ξ,
2

(12)

Λ
which is independent of B (so ΓΛ
1-loop (B; ξ) − Γ1-loop (0; ξ) is strictly ξ-independent, and the
phase from any negative Savvidy eigenvalues inside ker G∗ is likewise strictly ξ-independent).

2. Exact 1D Landau-gauge Bloch reduction. For any even integer M ≥ 4 (so that
(M, 0, 0, 0), (0, M, 0, 0) ∈ D4 without a transverse twist; odd M requires a standard shifted
quotient) and rational flux Bcoord = 4π/M , u(x,r) is strictly M -periodic in x0 and independent
of (x1 , x2 , x3 ). Hence on the M × M magnetic torus in the (0, 1)-plane (with k2 = k3 = 0),
the discrete Fourier transform in x1 yields an exact full-spectrum unitary equivalence to
LM −1 Λ,1D
4
n=0 HBFG,phys (M, k1 = 2πn/M ) (full size 4M × 4M on Z —splitting orthogonally into the
4

2M × 2M (0, 1)-plane block H01 plus two M × M transverse copies of −∆ZFP,phys —and full
size 12M × 12M on D̃4 ). For Z4 at k1√= 0, the lowest ghost Hofstadter
eigenvalues [8] are
√
4
4
algebraically exact: λZFP (M = 6) = 3 − 3 and λZFP (M = 8) = 4 − 2 2.
3. Exact quantum Weyl-squeezing lowest Landau-level dispersion. As Bphys → 0+ , the
lowest eigenvalue of −∆Λ
FP,phys (B) obeys
1
= 0.125,
8

1
4
cD̃
LL = √ ≈ 0.117851,
6 2
(13)
√
4
D̃4
Z
4
with exact ratio cLL /cLL = 3 2/4 ≈ 1.06066 > 1. Although the classical O(p ) symbol of
√
4
−∆D̃
FP,phys is O(4)-isotropic (which naively suggests 1/(12 2)), the non-commuting harmonic√
2
4
oscillator squeezing term ⟨0|{Π0 , Π1 }2 |0⟩ = 2Bphys
doubles cD̃
LL to 1/(6 2).
4

Λ
2
3
λΛ
FP (Bphys ) = Bphys −cLL Bphys +O(Bphys ),

cZLL =

Proof. Part 1. Fix any directed link e = (x, x + r). On Z4 , the two (0, 1)-squares incident to
e carry opposite orientations relative to e and identical flux Φp = Bcoord , so the first variation
Z4 ∝ sin(B
∂Ae SW
coord ) − sin(Bcoord ) = 0. On D̃4 , the triangles incident to e = (x, x + r) occur in pairs
reflected across the midpoint of e (specifically, (x, x+r, x+v) and (x, x+r, x+r−v)), which share the
P
same doubled area a01 (p) with opposite orientation along e, hence p∋e ± sin(Φp ) = 0. Thus U (0) is
Λ (U (0) ) = 0. For an arbitrary fluctuation A, differentiating exact gauge
an exact critical point, ∇SW
Λ (g(t) · (eiA U (0) )) = S Λ (eiA U (0) ) once with respect to t at t = 0 along g(t) = eitω yields
invariance SW
W
Λ (eiA U (0) ), G ω⟩ = 0 for all A, ω, where G = G (B). Differentiating this identity
the identity ⟨∇SW
0
A
Λ
Λ (U (0) ) = 0 eliminates the (dG )
once with respect to A at A = 0 along any direction δA and using ∇SW
A
Λ
term identically, giving ⟨δA, HW (B)GΛ (B)ω⟩ = 0 for all δA and ω (without assuming definiteness of
Λ (B)), which proves (11). By (11), H
∗
HW
link = ker GΛ (B) ⊕im GΛ (B) is an orthogonal decomposition
Λ
Λ
Λ
reducing HBFG,phys
(B; ξ) into HW,phys
(B)|ker G∗ ⊕ 1ξ (−∆Λ
FP,phys (B)), whence | det HBFG,phys (B; ξ)| =
Λ
Λ
2
2
Λ
ξ −|V | | det(HW,phys
|ker G∗ )| det(−∆Λ
FP,phys ) (and similarly with HW,phys + m I > 0 for m > |λSav |),
proving (12).
Part 2. At Bcoord = 4π/M , shifting x0 7→ x0 + M shifts the exponent of (7) by 4πr1 ∈ 2πZ
(since r1 ∈ Z), so u(x,r) is strictly M -periodic in x0 with trivial seam on the M × M torus. Fourier
6


4

transforming in x1 diagonalizes Tx1 into the M blocks k1 = 2πn/M . On Z4 at k1 = 0, −∆ZFP (B) is
the M -site Harper operator (−∆FP ψ)x = (4 − 2 cos(Bx))ψx − ψx+1 − ψx−1 . For M = 6 (B = 2π/3),
on the even-parity period-3 invariant subspace ψ0 = ψ3 = a, ψ1 = ψ2 = ψ4 = ψ5 = b (with diagonal
entries 4 − 2 cos(0) = 2 and 4 − 2 cos(2π/3) = 5), the eigenvalue system is (2 −√λ)a − 2b = 0,
4
−a + (4 − λ)b = 0, i.e. λ2 − 6λ + 6 = 0, whose smallest root is λZFP (M = 6) = 3 − 3. For M = 8
(B = π/2), on the period-4 symmetric vector (ψ0 , ψ1 , ψ2 , ψ3 ) = (a, b, c, b) with diagonal (2, 4, 6, 4),
2
the characteristic equation is (2 − λ)(4
√ − λ)(6 − λ) − 4(4 − λ) = (4 − λ)(λ − 8λ + 8) = 0, whose
4
Z
smallest root is λFP (M = 8) = 4 − 2 2.
Part 3. Let Π0 = −i∂0 and Π1 = −i∂1 + Bphys x0 be the physical gauge-covariant momenta in
the (0, 1)-plane ([Π0 , Π1 ] = −iBphys ). Because 12 [rphys,0 Π0 , rphys,1 Bphys x0 ] = − 2i Bphys rphys,0 rphys,1 =
− 2i Bcoord r0 r1 , the Baker–Campbell–Hausdorff formula implies that the midpoint Peierls phase (7)
implements the exact Weyl exponential u(x,r) ψ(x + r) = ei(rphys,0 Π0 +rphys,1 Π1 ) ψ(x) with zero higher
commutator corrections. Therefore, at k2 = k3 = 0,
−∆Λ
FP,phys (B) = κΛ


2 1 − cos(Π · rphys ) = Π20 + Π21 −

X
r∈Φ+
Λ

κΛ X
3
(Π · rphys )4 + O(Bphys
),
12
+
r∈ΦΛ

√
p
where κZ4 = 1 and κD̃4 = 1/(3 2). Define harmonic-oscillator operators a = (Π0 − iΠ1 )/ 2Bphys ,
p
i
a† = (Π0 + iΠ1 )/ 2Bphys , which satisfy [a, a† ] = 2Bphys
([Π0 , Π1 ] − [Π1 , Π0 ]) = +1, Π20 + Π21 =
Bphys (2a† a + 1), and {Π0 , Π1 } = iBphys (a2 − a†2 ). On the lowest Landau level |0⟩, we have
2
⟨0|Π20 + Π21 |0⟩ = Bphys , ⟨0|Π40 |0⟩ = ⟨0|Π41 |0⟩ = 43 Bphys
, and
2
2
⟨0|{Π0 , Π1 }2 |0⟩ = Bphys
∥a†2 |0⟩∥2 = 2Bphys
.
1 3
3
1
4
4
4
Z4
r∈Φ+4 (Π · r) = Π0 + Π1 , giving cLL = 12 ( 4 + 4 ) = 8 . On D̃4 , the 12 positive roots have
Z
rphys = 2−1/4 r and split into 2 diagonal roots (1, ±1, 0, 0), 4 roots with r0 = 1, r1 = 0, 4 roots

On Z4 ,

P

with r0 = 0, r1 = 1, and 2 roots orthogonal to (0, 1). Using the exact non-commuting identity
(Π0 + Π1 )4 + (Π0 − Π1 )4 = 2(Π20 + Π21 )2 + 2{Π0 , Π1 }2 , we obtain
D

0

X

E

(Π · rphys )4 0 =

r∈Φ+


1
2⟨0|(Π20 + Π21 )2 |0⟩ + 2⟨0|{Π0 , Π1 }2 |0⟩ + 4⟨0|Π40 + Π41 |0⟩
2

1
2
2
= (2 + 4 + 6)Bphys
= 6Bphys
.
2
√
√
√
4
Multiplying by κD̃4 /12 = 1/(36 2) yields cD̃
LL = 6/(36 2) = 1/(6 2), proving (13).

4

Three-Channel +1 − 3 − 9 = −11 Asymptotic-Freedom Decomposition and Certified Finite-Mass Susceptibility Flow

In the continuum limit Bphys → 0 with an IR mass m2 > |λΛ
Sav |, the universal logarithmic ultraviolet
Λ
divergence of the one-loop background-field effective action ΓΛ
1-loop (B) − Γ1-loop (0) is controlled by
the gyromagnetic ratio g of the charged vector boson [11]. On the lattice, (3) splits the spin coupling
directly into its minimal covariant piece and its Wilson skew-Toeplitz piece.
Theorem 4.1 (Three-Channel +1 − 3 − 9 = −11 Beta-Function Decomposition and Certified
Negative Strip Flow). Let N ≥ 2 and let H ∈ su(N ) satisfy Tr(H 2 ) = 12 so that the classical
2
magnetic action density is 2g12 Bphys
.
0

1. Exact three-channel decomposition of b0 (N ). The positive roots α ∈ Φ+
su(N ) with [H, Eα ] =
P
2
qα Eα satisfy the exact charge sum rule α∈Φ+ qα = N/2. For a charged vector boson of

7


Table 2: Certified Table 2 (8 rows, verbatim from ym231_certified.json): exact 1D Landau-gauge
magnetic Bloch chain (k1 = k2 = k3 = 0, Bcoord = 4π/M ) Savvidy tachyon λΛ
Sav (B) < 0 and lowest
Λ
4
ghost Landau level λFP (B) > 0 on Z (Rows 1–4) and D̃4 (Rows 5–8). Every eigenvalue bracket
[λ, λ] is certified unconditionally by a 65-digit interval Rayleigh quotient (upper bound) and a
35-digit shifted complex Hermitian interval Cholesky factorization (lower bound).
Row

Lattice

M

B phys

[λSav , λSav ]

[λFP , λFP ]

λSav /Bphys

λFP /Bphys

1
2
3
4

4

Z
Z4
Z4
Z4

6
8
12
16

2.09439
1.57079
1.04719
0.78539

[−2.37229, −2.37228]
[−1.76656, −1.76655]
[−1.15174, −1.15173]
[−0.84901, −0.84900]

[1.26794, 1.26795]
[1.17157, 1.17158]
[0.90442, 0.90443]
[0.70934, 0.70935]

−1.1327
−1.1247
−1.0999
−1.0810

0.6054
0.7458
0.8636
0.9031

5
6
7
8

D̃4
D̃4
D̃4
D̃4

6
8
12
16

2.96192
2.22144
1.48096
1.11072

[−3.56355, −3.56354]
[−2.57292, −2.57291]
[−1.64280, −1.64279]
[−1.20330, −1.20329]

[1.96569, 1.96570]
[1.69329, 1.69330]
[1.25065, 1.25066]
[0.97835, 0.97836]

−1.2032
−1.1583
−1.1093
−1.0834

0.6636
0.7622
0.8444
0.8808

2
ln(Λ2UV /m2 ) in Γ1-loop /Vphys is χUV (g; N ) =
gyromagnetic ratio g, the coefficient of 12 Bphys
N
(1 − 3g 2 ), yielding the exact three-channel decomposition at g = 2:
48π 2

11N
=
−b0 (N ) = −
48π 2

N
+
2
| 48π
{z }

Landau (g=0)

+


3N
−
48π 2


|

{z

}

cov. [Dµ ,Dν∗ ] (g:0→1)

+

9N
−
48π 2


{z

}


|

.

(14)

Wilson Zeeman Sm (g:1→2)

In particular, the Wilson skew-Toeplitz Zeeman term −i sin(θ/2)Sm of Theorem 2.1 supplies
exactly 9/11 ≈ 81.8% of universal asymptotic freedom on both D̃4 and Z4 .
2. Certified strictly negative finite-mass one-loop susceptibility on the M = 6 magnetic
strip. On the transverse slice k1 = k2 = k3 = π/2 of the M = 6 magnetic Bloch chain (qα = 1),
define the mass-regulated one-loop susceptibility

2
χΛ
det (m ) =

Λ
2
ln det(HBFG,phys
(B) + m2 I) − 2 ln det(−∆Λ
FP,phys (B) + m I) − [B = 0]
. (15)
2
M Bphys


For every m2 ∈ {8, 6, 5, 4}, m2 > |λΛ
Sav (B)| on both lattices so all shifted operators are
unconditionally Hermitian positive definite, and 35-digit Hermitian interval Cholesky log2
4
determinant certification establishes strictly negative asymptotic-freedom flow χD̃
det (m ) <
4
2
2
χZdet (m2 ) < 0 (Table 3, Rows 5–8). Note that dividing by M Bphys
(rather than 12 M Bphys
)
1
Λ
2
2
normalizes χdet (m ) to Bphys (continuum logarithmic slope − 2 b0 (2)), and comparing both
√
D̃4
lattices at identical integer strip period M = 6 compares D̃4 at Bphys
= 2 2π/3 ≈ 2.962
4

Z
against Z4 at Bphys
= 2π/3 ≈ 2.094 on the single slice k1 = k2 = k3 = π/2 in the charged root
sector.

Proof. Part 1. In the adjoint representation of su(N ), Trad (H 2 ) = 2N Trfund (H 2 ) = N . Since the
P
adjoint eigenvalues of adH are 0 (Cartan) and ±qα (α ∈ Φ+ ), we have Trad (H 2 ) = 2 α∈Φ+ qα2 ,
P
hence α∈Φ+ qα2 = N/2. For a single positive root α (one complex charged vector field, 4 complex
Lorentz components minus 2 complex Faddeev–Popov ghost components = 2 complex orbital modes

8


Table 3: Certified Table 3 (8 rows, verbatim from ym231_certified.json): exact all-SU(N ) threechannel +1 − 3 − 9 = −11 decomposition of −b0 (N ) (Rows 1–4, strict 6-decimal lower bounds
alongside exact algebraic formulas) and 35-digit Hermitian-Cholesky log-determinant certification
2
of strictly negative finite-mass one-loop susceptibility χΛ
det (m ) < 0 on the M = 6 magnetic strip
(k1 = k2 = k3 = π/2, Rows 5–8; χΛ
det < 0 are strict upper bounds certifying negativity, and [∆, ∆]
4
D̃4
Z
encloses χdet − χdet ).
Part A: All-SU(N ) three-channel decomposition of −b0 (N ) = (+1 − 3 − 9)N/(48π 2 ) (strict lower bounds)
Row Gauge group
bdia (+1)
bmin (−3) bZee (−9) −b0 (−11)
Exact numerator /(48π 2 )
1
2
3
4

SU(2)
SU(3)
SU(4)
SU(6)

+0.004221
+0.006332
+0.008443
+0.012665

−0.012666
−0.018998
−0.025331
−0.037996

−0.037996
−0.056994
−0.075991
−0.113987

−0.046439
−0.069659
−0.092878
−0.139317

+2 − 6 − 18 = −22
+3 − 9 − 27 = −33
+4 − 12 − 36 = −44
+6 − 18 − 54 = −66

2
Part B: M = 6 magnetic strip (k1 = k2 = k3 = π/2), 35-digit Cholesky log-determinant susceptibility χΛ
det (m ) < 0
D̃4
Z4
Row Mass slice
χdet (< 0) χdet (< 0)
∆χdet
∆χdet
Certification

5
6
7
8

M = 6, m2 = 8
M = 6, m2 = 6
M = 6, m2 = 5
M = 6, m2 = 4

−0.074566
−0.084320
−0.090451
−0.097784

−0.037044
−0.044408
−0.049348
−0.055575

−0.037523
−0.039913
−0.041104
−0.042210

−0.037522
−0.039912
−0.041103
−0.042209

strictly < 0 (Cholesky)
strictly < 0 (Cholesky)
strictly < 0 (Cholesky)
strictly < 0 (Cholesky)

plus two transverse spin-shifted modes ±gqα Bphys ), Schwinger’s proper-time representation yields
(α)

(α)

Γ1-loop (B) − Γ1-loop (0)
Vphys

2

#

"


qα Bphys s
ds e−sm
= − −2
2 + 2 cosh(gqα Bphys s) − 2 − 2
2
sinh(qα Bphys s)
ΛUV s (4πs)
Z ∞

2

ds e−sm
= − −2
2 2
ΛUV s 16π s
Z ∞

1
2
4
− + g 2 qα2 Bphys
s2 + O(Bphys
s4 )
3


Λ2UV
1 2
2qα2
2
= Bphys
·
(1
−
3g
)
ln
2
48π 2
m2


!

+ O(1).

N
2
Summing over α ∈ Φ+ with 2 α∈Φ+ qα2 = N yields χUV (g; N ) = 48π
2 (1 − 3g ). The Weitzenböck
∗
∗
covariant-curl identity dB dB + dB dB = −∆B + iF accounts for g = 1 (1 − 3(1)2 = −2, shift −3),
while the non-Abelian Wilson plaquette skew-Toeplitz Zeeman term −i sin(θ/2)Sm supplies the
second iF factor lifting g = 1 to g = 2 (shift −3(22 − 12 ) = −9), proving (14).
Part 2. On Z4 , the 4M × 4M magnetic BFG operator on the k2 = k3 = π/2 slice decomposes
orthogonally into the 2M × 2M (0, 1)-plane block H01 (B) + λ⊥ I (retaining both the transverse
and longitudinal modes in the (0, 1)-plane) and two identical transverse (2, 3) blocks, each equal to
4
4
−∆ZFP,phys (B) = −∆ZFP,01 (B) + λ⊥ I with λ⊥ = 2(1 − cos π2 ) + 2(1 − cos π2 ) = 4. These two transverse
(2, 3) blocks cancel identically against the two Faddeev–Popov ghost determinants in (15), leaving

P

ln det H01 (B) + (4 + m2 )I − ln det H01 (0) + (4 + m2 )I .


D̃4
On D̃4 , all 12 link directions couple through the 32 triangles, and both 72×72 matrices HBFG,phys
(B)+
2
4
m2 I (B > 0 and B = 0) and both 6 × 6 ghost matrices −∆D̃
FP,phys (B) + m I are factored via
P
outward-rounded complex Hermitian interval Cholesky A = LLH , yielding ln det A = i ln(L2ii )
rigorously enclosed in Table 3.

5

Independent Verification, Zero-Float Certification, and Lean 4
Formalization

All numerical, spectral, and algebraic claims in Theorems 2.1–4.1 are verified by a three-tier
reproducible artifact suite:
9


(b) +1 − 3 − 9 = −11 Flow (Table 3)

(a) Ghost Landau Level (Table 2)
λΛ
FP /Bphys

Weight in units of N/(48π 2 )
continuum = 1

1.00

+1
+1
0

0.90

-3

0.80

Landau
g=0

Cov.
0→1

Zeeman
1→2

Total
−b0

−3

-6

0.70
1
D̃4 (cLL = √
)
6 2
1
4
Z (cLL = 8 )

0.60

-9
-11

Bphys
0

1.0

2.0

−9 (81.8%)
−11

3.0

Figure 1: Visual synthesis of certified results. (a) Lowest ghost Landau-level ratio λΛ
FP (Bphys )/Bphys
2
from Table 2 (M ∈ {6, 8, 12, 16}) alongside the exact O(Bphys ) Weyl-squeezing asymptotes 1 −
√
D̃4
4
cΛ
LL Bphys : D̃4 (cLL = 1/(6 2)) stays strictly closer to the continuum Landau limit than Z
4
(cZLL = 1/8) at matched Bphys . (b) Exact three-channel decomposition of −b0 (N ) (Theorem 4.1),
showing that 9/11 ≈ 81.8% of universal asymptotic freedom originates in the Wilson plaquette
skew-Toeplitz Zeeman term −i sin(θ/2)Sm .
1. Zero-float 65-digit interval certifier (src/certify_ym231.py). Audited via AST inspection to contain zero IEEE-754 floating-point literals, zero calls to float, and zero
numpy/scipy imports. Every entry of Tables 1–3 (24 rows) is computed in exact Fraction
and outward-rounded mpmath.iv arithmetic (65-digit construction and Rayleigh quotients,
35-digit complex Hermitian interval Cholesky factorizations with exact structural sparsity),
writing artifacts/ym231_certified.json (CERTIFIED_YM231_OK rows=24).
2. Independent pytest verification suite (tests/test_ym231.py, 7/7 passing). Independently checks: (i) strict zero-float AST audit; (ii) 24-row certified JSON schema integrity;
(iii) direct matrix verification of the SU(N ) Casimir sum (4) and m-gon Zeeman factorization (3) via explicit su(N ) Gell-Mann generators for N ∈ {2, 3, 4, 6}, including both symmetric
(ha + hb = 0) and non-symmetric (ha + hb ̸= 0, e.g. (0, 2) for N ≥ 3) roots; (iv) exact
orthogonal-projector ranks (11 on D̃4 , 3 on Z4 ) and independent torus T4Λ checks against TaΛ (B)G (B)∥
−12 , exact ξ-independence
ble 1; (v) non-perturbative gauge invariance ∥HW
∞ < 10
Λ
√
√
across ξ ∈ {0.25, 0.5, 1.0, 2.5, 4.0}, exact Hofstadter edges 3− 3 and 4−2 2, Table 2 brackets,
√
Z4
4
and a live M ∈ {64, 128} Richardson check of cD̃
LL = 1/(6 2) vs. cLL = 1/8; (vi) independent
eigenvalue-sum log-determinants matching Table 3 Rows 5–8; and (vii) full-spectrum unitary
equivalence (< 10−11 across all 432 link modes and 36 ghost modes on the 6 × 6 D̃4 magnetic
torus with 1152 triangles) against the direct sum of M = 6 1D Bloch chains.
3. Zero-axiom Lean 4.36.0 arithmetic consistency checks (lean/Core.lean). Five standalone Nat decide lemmas checked with lean -DwarningAsError=true and #print axioms
(each reporting does not depend on any axioms) verifying the underlying integer/rational
algebraic identities (not formalizing Lie algebras or spectral operators):
• ym231_all_sun_casimir_and_cosine_softening,
• ym231_d4_triangle_area_and_continuum_matching,
• ym231_landau_level_weyl_squeezing_ratio,
• ym231_three_channel_asymptotic_freedom_1_3_9,
• ym231_hofstadter_exact_algebraic_edges.

10


6

Outlook

The exact background-field machinery established here supplies the exact one-loop coupling-flow
and finite-flux Hessian counterpart to the single-step Bałaban fluctuation-covariance [5] and Landaugauge saddle-point regularity [6] theorems on D̃4 . Three natural next steps are: (i) evaluating the
4
Z4
4
exact finite O(1) continuum-matching constant ∆cD̃
lat − ∆clat (the D̃4 /Z Λ-parameter ratio [3, 4])
in zero-float interval arithmetic by combining Theorem 2.1’s exact rational cosine-softening shift
2 −1)
− 3(N
with the finite B → 0 continuum-subtracted log-determinant difference; (ii) coupling
64N
the exact m-gon Zeeman kernel M3 (θ) to non-Abelian covariant Bałaban blocking operators on
D̃4 /2D̃4 ; and (iii) analyzing the nonlinear Savvidy-mode stabilization on finite magnetic tori within
Bałaban’s small-field domain.

References
[1] T. Bałaban. Renormalization group approach to lattice gauge field theories. I. Generation of
effective actions in a small field approximation and a coupling constant renormalization in four
dimensions. Commun. Math. Phys., 109:249–301, 1987.
[2] T. Bałaban. Convergent renormalization expansions for lattice gauge theories. Commun. Math.
Phys., 119:243–285, 1988.
[3] W. Celmaster. Gauge theories on the body-centered hypercubic lattice. Phys. Rev. D, 26:2955–
2960, 1982.
[4] R. Dashen and D. J. Gross. Relationship between lattice and continuum definitions of the
gauge-theory coupling. Phys. Rev. D, 23:2340–2348, 1981.
[5] L. Eriksson. Exact all-SU(N ) Balaban single-step (b = 2) fluctuation-covariance spectrum, 4D
Hubbard–Stratonovich heat-kernel collapse, and block-commuting Combes–Thomas decay on
4D D̃4 vs. Z4 . AIRR Preprint ARR-2026-49D4VSMGP3803T2B, 2026.
[6] L. Eriksson. Exact all-SU(N ) constructive Newton–Kantorovich existence, uniqueness, and
quantitative Fréchet regularity of the Balaban Landau-gauge classical saddle-point minimizer
on 4D D̃4 /2D̃4 vs. Z4 /2Z4 . AIRR Preprint ARR-2026-2ZAG430E1A932R35, 2026.
[7] A. Hasenfratz and P. Hasenfratz. The connection between the Λ parameters of lattice and
continuum QCD. Phys. Lett. B, 93:165–169, 1980.
[8] D. R. Hofstadter. Energy levels and wave functions of Bloch electrons in rational and irrational
magnetic fields. Phys. Rev. B, 14:2239–2249, 1976.
[9] A. Jaffe and E. Witten. Quantum Yang–Mills theory. The Millennium Prize Problems, Clay
Math. Inst., pages 129–152, 2006.
[10] M. Lüscher and P. Weisz. Computation of the relation between the bare lattice coupling and
the MS coupling in SU(N ) gauge theories to two loops. Nucl. Phys. B, 452:234–260, 1995.
[11] N. K. Nielsen. Asymptotic freedom as a spin effect. Am. J. Phys., 49:1171–1178, 1981.
[12] N. K. Nielsen and P. Olesen. An unstable Yang–Mills field mode. Nucl. Phys. B, 144:376–396,
1978.
[13] G. K. Savvidy. Infrared instability of the vacuum state of gauge theories and asymptotic
freedom. Phys. Lett. B, 71:133–134, 1977.

11
