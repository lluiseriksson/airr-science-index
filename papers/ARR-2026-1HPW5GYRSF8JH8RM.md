# Global Refutation of the Dambrine-Kateb-Lamboley Conjecture for the Wentzell-Laplace Operator, All-Dimension Local Maximality, and Fixed-Perimeter Breakdown

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1HPW5GYRSF8JH8RM/](https://airr.science/papers/ARR-2026-1HPW5GYRSF8JH8RM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1HPW5GYRSF8JH8RM/ARR-2026-1HPW5GYRSF8JH8RM-v1.pdf](https://airr.science/papers/ARR-2026-1HPW5GYRSF8JH8RM/ARR-2026-1HPW5GYRSF8JH8RM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1HPW5GYRSF8JH8RM` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Analysis of PDEs, Spectral Theory, Differential Geometry
- **Keywords:** Wentzell-Laplace operator, isoperimetric inequality, Dambrine-Kateb-Lamboley conjecture, spectral geometry, concentric spherical shells, Dirichlet linear-data polarization, exponentially flared tunnel surgery, second shape derivative, fixed-perimeter breakdown, exact rational certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261hpw5gyrsf8jh8rm.v1](https://n2t.net/ark:/77985/a1arr20261hpw5gyrsf8jh8rm.v1)

## How to Cite

> Lluis Eriksson (2026). Global Refutation of the Dambrine-Kateb-Lamboley Conjecture for the Wentzell-Laplace Operator, All-Dimension Local Maximality, and Fixed-Perimeter Breakdown. AIRR.SCIENCE, ARR-2026-1HPW5GYRSF8JH8RM (v1). https://airr.science/papers/ARR-2026-1HPW5GYRSF8JH8RM/

```bibtex
@article{arr_2026_1hpw5gyrsf8jh8rm,
  author  = {Lluis Eriksson},
  title   = {{Global Refutation of the Dambrine-Kateb-Lamboley Conjecture for the Wentzell-Laplace Operator, All-Dimension Local Maximality, and Fixed-Perimeter Breakdown}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1HPW5GYRSF8JH8RM (v1)},
  url     = {https://airr.science/papers/ARR-2026-1HPW5GYRSF8JH8RM/},
}
```

## Abstract

We resolve the isoperimetric conjecture of Dambrine, Kateb, and Lamboley (Ann. Inst. H. Poincare C Anal. Non Lineaire 33, 2016) asserting that the Euclidean ball maximizes the first nontrivial eigenvalue lambda_{1,beta}(Omega) of the Wentzell-Laplace operator among smooth domains of prescribed volume homeomorphic to the ball. First, for every dimension d >= 3 and every boundary diffusion parameter beta > 0, we construct C^infinity domains diffeomorphic to B_1 with |Omega| = |B_1| and lambda_{1,beta}(Omega) > lambda_{1,beta}(B_1) = 1 + (d-1)beta, combining an explicit B_d-symmetric polynomial thin-cross cavity K_eta of diverging Dirichlet linear-data polarization-to-volume ratio with an exponentially flared C^infinity tunnel surgery whose weighted integration-by-parts estimate controls all tunnel mass from boundary tangential energy. Second, for concentric spherical shells B_R minus B_r of unit-ball volume across all d >= 2, we prove the exact sharp threshold beta_c(d) = (d+1)/2: shells beat the ball for small r > 0 if and only if 0 < beta < (d+1)/2, whereas lambda_{1,beta}(Omega_{r,R}) < lambda_{1,beta}(B_1) strictly for every beta >= (d+1)/2 and every r in (0,1). Third, we derive the exact closed-form trace of the second shape derivative at the ball as a sum of three manifestly negative terms for all d >= 2, l >= 3, and beta >= 0, establishing uniform H^1(S^{d-1})-coercivity across mixed modes and extending strict local maximality from d in {2,3} to all dimensions while uncovering a local-to-global breakdown for all d >= 3 and beta > 0. Fourth, in dimension d = 2 under fixed perimeter, we prove along the conformal family Phi'_{k,eps}(z) = I_0(eps)^{-1} exp(eps z^k) (strictly convex for |eps| < 1/k, exact perimeter 2 pi) that the exact second variation equals (k-1)((k-2)beta - 1)/(k(k-2)(k beta + 1)), which is strictly positive whenever k > 2 + 1/beta; hence the disk fails even to be a local maximizer under fixed perimeter for every beta > 0. All algebraic identities, exact rational inequalities, polynomial positivity certificates, and spectral witnesses are independently verified in a public MIT repository via zero-float exact rational arithmetic, 50-digit mpmath checks, pytest with adversarial negative controls, and 26 constructive Init-only Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-1HPW5GYRSF8JH8RM v1 [Mathematics] 13 Dec 2026

Global Refutation of the Dambrine-Kateb-Lamboley Conjecture
for the Wentzell-Laplace Operator, All-Dimension Local
Maximality, and Fixed-Perimeter Breakdown
Lluis Eriksson
December 2026

Abstract
We resolve the isoperimetric conjecture of Dambrine, Kateb, and Lamboley (Ann. Inst.
H. Poincaré C Anal. Non Linéaire 33, 2016) asserting that the Euclidean ball maximizes the
first nontrivial eigenvalue λ1,β (Ω) of the Wentzell-Laplace operator among smooth domains
of prescribed volume that are homeomorphic to the ball. Our four main results establish the
complete global and local phase portrait across dimensions d ≥ 2 and boundary diffusion
parameters β > 0:
1. Global refutation for smooth topological balls (all d ≥ 3, all β > 0): For
every d ≥ 3 and every β ∈ (0, ∞), there exists a C ∞ domain Ω ⊂ Rd diffeomorphic to
the unit ball B1 with |Ω| = |B1 | such that λ1,β (Ω) > λ1,β (B1 ) = 1 + (d − 1)β. The
proof combines an explicit Bd -symmetric thin-cross cavity Kη of diverging Dirichlet
linear-data polarization-to-volume ratio P (Kη )/|Kη | → ∞ with an exponentially flared
tunnel surgery (ρε (z) = εe2α(z−z1 )/(d−2) ) whose exact weighted integration-by-parts
lower bound controls all tunnel mass purely from boundary tangential energy.
2. Exact concentric spherical shell phase transition (all d ≥ 2): For concentric
shells Ωr,R = BR \ Br with Rd − rd = 1, we establish the exact sharp threshold
βc (d) = (d + 1)/2: shells beat the ball for small r > 0 if and only if 0 < β < (d + 1)/2,
whereas for every β ≥ (d + 1)/2 and every r ∈ (0, 1), λ1,β (Ωr,R ) < λ1,β (B1 ) strictly.
Without topological restriction, thin-cross cavities beat the ball for all d ≥ 2 and all
β > 0.
3. All-dimension strict local maximality (all d ≥ 2, all β ≥ 0): Extending Theorem 1.7 of Dambrine, Kateb, and Lamboley from d ∈ {2, 3} to every d ≥ 2, we derive
the exact closed-form trace of the second shape derivative Tr(EB1 (Yℓ )) as a sum of three
manifestly negative terms for all ℓ ≥ 3 and β ≥ 0, together with uniform H 1 (Sd−1 )coercivity across mixed modes, demonstrating a sharp local-to-global breakdown in
every dimension d ≥ 3 and every β > 0.
4. Fixed-perimeter breakdown in d = 2 (all β > 0): Along the fixed-perimeter
conformal family Φ′k,ε (z) = I0 (ε)−1 exp(εz k ) (strictly convex for |ε| < 1/k, univalent for
2

d
|ε| < π/2), we prove the exact second variation dε
2

ε=0

λ1,β (Ωk,ε ) = (k−1)((k−2)β−1)
k(k−2)(kβ+1) ,

which is strictly positive whenever k > 2 + 1/β. Thus for every β > 0, the disk fails
even to be a local maximizer under fixed perimeter among smooth strictly convex
planar domains.
The analytic proofs of Theorems 1.1 through 1.4 are presented in full in Sections 2 through 6,
while all algebraic identities, exact rational inequalities, polynomial positivity certificates, and
spectral witnesses are additionally verified independently in a companion public MIT repository via zero-float exact rational arithmetic, 50-digit arbitrary-precision checks, adversarial
test controls, and 26 constructive Init-only Lean 4.36.0 theorems.

1


1

Introduction and Main Results

Let d ≥ 2 and let Ω ⊂ Rd be a bounded connected open set with smooth (C ∞ ) boundary ∂Ω.
For a nonnegative boundary diffusion parameter β ≥ 0, the Wentzell-Laplace eigenvalue problem
seeks nontrivial solutions u ∈ H(Ω) := {v ∈ H 1 (Ω) : v|∂Ω ∈ H 1 (∂Ω)} to
−∆u = 0
in Ω,
−β∆τ u + ∂n u = λu on ∂Ω,

(

(1)

where ∆τ denotes the Laplace-Beltrami operator on ∂Ω and ∂n u is the outward unit normal
derivative. Equivalently, (1) is the spectral problem of the self-adjoint boundary operator
−β∆τ + DΩ , where DΩ is the Dirichlet-to-Neumann map of Ω. Its spectrum is discrete and
consists of 0 = λ0,β (Ω) < λ1,β (Ω) ≤ λ2,β (Ω) ≤ · · · → +∞, with the variational characterization
λ1,β (Ω) = inf
where
Aβ (u, v) :=

Z
Ω


Aβ (u, u)
: u ∈ H(Ω) \ {0},
B(u, u)

∇u · ∇v dx + β

Z

∇τ u · ∇τ v dσ,

∂Ω


Z
∂Ω

u dσ = 0 ,

B(u, v) :=

(2)

Z

uv dσ.
∂Ω

(3)

On the unit ball B1 ⊂ Rd , the coordinate functions uj (x) = xj (j = 1, . . . , d) span the first
nontrivial eigenspace of multiplicity d, yielding
λ1,β (B1 ) = 1 + (d − 1)β.

(4)

For β = 0, (1) reduces to the classical Steklov problem, where the Weinstock inequality
(d = 2, fixed perimeter, simply connected [8]) and Brock’s theorem (all d ≥ 2, fixed volume,
no topological assumption [1]) show that the ball maximizes λ1,0 . In the limit β → +∞,
β −1 λ1,β (Ω) → λLB
1 (∂Ω), the first nonzero Laplace-Beltrami eigenvalue of ∂Ω. Under fixed
enclosed volume, the ball maximizes λLB
1 (∂Ω) in d = 2 for simply connected domains (by the
planar isoperimetric inequality) and in d = 3 for topological balls (by Hersch’s theorem [4]
combined with the Euclidean isoperimetric inequality), whereas without topological restriction
λLB
1 (∂Ω) = 0 whenever ∂Ω is disconnected.
Motivated by these two limiting theorems and by generalized Brock-type upper bounds,
Dambrine, Kateb, and Lamboley [2] (preprint 2014) formulated the following conjecture:
Conjecture (Dambrine, Kateb, and Lamboley [2, p. 413]). For every β > 0, the Euclidean
ball maximizes the first nontrivial Wentzell-Laplace eigenvalue λ1,β (Ω) among smooth open sets
Ω ⊂ Rd of given volume that are homeomorphic to the ball.
In support of this conjecture, Dambrine, Kateb, and Lamboley proved that balls are critical
domains in every dimension d ≥ 2 and used second-order shape sensitivity analysis to prove
that balls are strict local maximizers in dimensions d = 2 and d = 3 [2, Theorem 1.7 and
Corollary 1.8], leaving both higher-dimensional local maximality (d ≥ 4) and global maximality
open. Subsequent works by Wang and Xia [7], Du, Mao, Wang, and Xia [3], and Ndiaye [5]
established geometric upper bounds and rigidity results, while the core conjecture itself remained
unresolved.
The purpose of the present paper is to give a complete, unconditional resolution of the
Dambrine-Kateb-Lamboley conjecture in every dimension d ≥ 3 and for every β > 0, together
with the complete local theory in all dimensions d ≥ 2, the exact global phase diagram for
concentric spherical shells, and the complete resolution of the fixed-perimeter problem in d = 2.

2


1.1

Statements of the Main Theorems

Theorem 1.1 (Global refutation for smooth topological balls, all d ≥ 3 and all β > 0). For
every dimension d ≥ 3 and every boundary diffusion parameter β ∈ (0, ∞), there exists a bounded
C ∞ domain Ω ⊂ Rd diffeomorphic to the unit ball B1 with |Ω| = |B1 | such that
λ1,β (Ω) > λ1,β (B1 ) = 1 + (d − 1)β.

(5)

In particular, the Dambrine-Kateb-Lamboley conjecture is false for every d ≥ 3 and every β > 0.
The geometric mechanism behind Theorem 1.1 is a sharp interplay between the tangential
penalty −β∆τ on a tiny interior cavity and harmonic polarization, coupled with a capacity-free
surgery in d ≥ 3. To separate the topological and metric phenomena cleanly, we first analyze
concentric spherical shells and general Bd -symmetric cavities.
Theorem 1.2 (Exact concentric spherical shell phase diagram and all-β cavity disproof). Let
d ≥ 2, and for r ∈ (0, 1) let Ωr,R := BR \ Br with R := (1 + rd )1/d so that |Ωr,R | = |B1 |. Let
t := r/R ∈ (0, 1).
(i) Subcritical regime 0 < β < (d + 1)/2: As r → 0+ ,
λ1,β (Ωr,R ) = λ1,β (B1 ) +


d−1
(d + 1) − 2β rd + O(rd+1 ),
d

(6)

and hence λ1,β (Ωr,R ) > λ1,β (B1 ) for all sufficiently small r > 0.
(ii) Critical regime β = (d + 1)/2: As t → 0+ ,
λ1,(d+1)/2 (Ωr,R ) = λ1,(d+1)/2 (B1 ) −

2d2
td+1 + O(td+2 ).
(d − 1)(d + 1)

(7)

(iii) Global supercritical inequality β ≥ (d + 1)/2: For every d ≥ 2, every β ≥ (d + 1)/2,
and every r ∈ (0, 1),
λ1,β (Ωr,R ) < λ1,β (B1 ).
(8)
(iv) All-β disproof without topological restriction (all d ≥ 2): For every d ≥ 2 and
every β > 0, there exists an explicit C ∞ Bd -symmetric star-shaped cavity Kη ⊂ B1/2 and
r > 0 such that, with R = (1 + rd |Kη |/ωd )1/d , the multiply connected domain BR \ rKη
has volume |B1 | and satisfies λ1,β (BR \ rKη ) > λ1,β (B1 ).
The topological hypothesis in [2] was motivated by the Laplace-Beltrami limit β → +∞
(where higher-genus boundaries in R3 beat the sphere); Theorem 1.2(i) shows that even the
simplest multiply connected domain, a concentric spherical shell, already beats the ball whenever
0 < β < (d + 1)/2, while Theorem 1.2(iii) proves that shells cannot beat the ball for any
β ≥ (d + 1)/2. More generally, for any Bd -symmetric cavity
K0 , the leading rd shift is governed
R
by the Dirichlet linear-data polarization P (K0 ) := inf{ Rd |∇v|2 dx : v ∈ Ḣ 1 (Rd ), v = x1 on K0 }
0 )/|K0 |−1
through the threshold βc (K0 ) = dP (K2(d−1)
. For the unit ball B1 , the unique minimizer is
d
d
v(x) = x1 on B1 and v(x) = x1 /|x| on R \ B1 , yielding directly P (B1 ) = |B1 | + (d − 1)|B1 | =
d|B1 | and hence βc (B1 ) = (d + 1)/2. Unlike the classical Neumann polarization tensor [6] (which
vanishes for thin plates), the Dirichlet linear-data polarization P (Kη ) of our explicit polynomial
Q
thin cross Kη = {|x|2 + η −2d dj=1 x2j ≤ 1/4} stays uniformly bounded away from 0 while
|Kη | ≤ 2dη → 0, driving P (Kη )/|Kη | → +∞ and overcoming any fixed β > 0. In dimensions
d ≥ 3, connecting rKη to ∂BR via a smooth exponentially flared tunnel ρε (z) = εe2α(z−z1 )/(d−2)
(Theorem 4.1) produces a C ∞ topological ball while preserving the strict spectral gain.
Remarkably, this global failure coexists with universal strict local maximality of the ball in
every dimension d ≥ 2.
3


Theorem 1.3 (All-dimension strict local maximality under fixed volume, all d ≥ 2 and
all β ≥ 0). Let d ≥ 2, βR ≥ 0, and let Yℓ ∈ Hℓ (Sd−1 ) (ℓ ≥ 3) be a spherical harmonic
of degree ℓ normalized by −Sd−1 Yℓ2 dω = 1. Along the volume-preserving radial perturbation
Ωε = {|x| < c(ε)(1 + εYℓ (x/|x|))} with |Ωε | = |B1 |, the trace of the second shape derivative of
the first d nontrivial Wentzell-Laplace eigenvalues at ε = 0 is given explicitly by
2
2
C−
ℓ
ℓ + d − 2 C+
Tr EB1 (Yℓ ) = −d µℓ + d + 1 + 2d(d − 1)β − 2d
+
2ℓ + d − 2 D− 2ℓ + d − 2 D+


!

,

(9)

where µℓ = ℓ(ℓ + d − 2) and
C− = −(d + ℓ − 1) 1 + β(d − ℓ) ,

D− = (ℓ − 2) 1 + β(d + ℓ − 2) ,

C+ = (ℓ − 1) 1 + β(2d + ℓ − 2) ,

D+ = ℓ 1 + β(d + ℓ) .


2 term)
Every term on the right-hand side of (9) is strictly negative (or nonpositive for the C−
for all d ≥ 2, ℓ ≥ 3, and β ≥ 0, yielding the explicit uniform coercivity bound


Tr EB1 (Yℓ ) < −d µℓ + d + 1 + 2d(d − 1)β < 0.


(10)

Consequently, for every d ≥ 2 and every β ≥ 0, combining the uniform H 1 (Sd−1 )-coercivity on
L
d−1 ) with the nondegenerate first-order splitting on H (Sd−1 ) via the shape-calculus
2
ℓ≥3 Hℓ (S
framework of [2, Section 2.2 and Corollary 1.8] shows that the unit ball B1 (and by scaling every
ball BR ⊂ Rd ) is a strict local maximizer of λ1,β among volume-preserving C 2,α normal-graph
perturbations modulo translations.
Theorem 1.3 extends [2, Theorem 1.7 and Corollary 1.8] from d ∈ {2, 3} to all d ≥ 2 by a
completely elementary spherical harmonic derivation that avoids Clebsch-Gordan coefficients
altogether. Combined with Theorem 1.1, it uncovers a striking local-to-global phenomenon: in
every dimension d ≥ 3 and for every β > 0, the ball is a strict local maximizer under smooth
boundary deformations yet fails globally within the class of smooth domains diffeomorphic to
the ball.
Finally, in dimension d = 2, the tunnel surgery of Theorem 1.1 does not apply because a
1-dimensional slit in R2 adds positive perimeter 2(R − r). It is therefore natural to ask whether
a Weinstock-type fixed-perimeter inequality holds for simply connected planar domains when
β > 0. Our fourth theorem shows that this fails completely, even locally among smooth strictly
convex domains, for every β > 0.
Theorem 1.4 (Complete fixed-perimeter breakdown in d = 2, all β > 0). For each integer
k ≥ 3 and real parameter ε with |ε| < π/2, let Φk,ε : D → C be the conformal map defined by
Φk,ε (0) = 0,

Φ′k,ε (z) =

1
exp(εz k ),
I0 (ε)

where I0 is the modified Bessel function of order 0. Then:
(i) For every |ε| < π/2, Φk,ε is univalent on D, and Ωk,ε := Φk,ε (D) is a C ∞ simply connected
planar domain of exact perimeter |∂Ωk,ε | = 2π; moreover, Ωk,ε is strictly convex whenever
|ε| < 1/k.
(ii) For every β ≥ 0 and every k ≥ 3, λ1,β (Ωk,ε ) has multiplicity 2 (by k-fold rotational
d
symmetry), is smooth in ε near 0, satisfies dε
λ1,β (Ωk,ε ) = 0, and has exact second
ε=0
variation

(k − 1) (k − 2)β − 1
d2
λ1,β (Ωk,ε ) =
.
(11)
dε2 ε=0
k(k − 2)(kβ + 1)
4


2

d
λ1,β (Ωk,ε ) > 0. Hence, for
(iii) For every β > 0, choosing any integer k > 2 + 1/β gives dε
2
ε=0
every β > 0, the unit disk fails even to be a local maximizer of λ1,β under fixed perimeter
among smooth strictly convex planar domains.

Table 1 summarizes the complete phase diagram established across Theorems 1.1 through 1.4.
The sole remaining open case is the global fixed-area problem for simply connected planar
domains (d = 2, |Ω| = π, Ω ∼
= B1 ), where local maximality holds (Theorem 1.3), fixed-perimeter
reduction fails (Theorem 1.4), and planar conformal optimization probes support ball maximality.
Table 1: Complete local and global phase diagram for ball maximality of λ1,β (Ω) across dimensions
d ≥ 2, parameters β ≥ 0, geometric constraints, and topological classes.
Setting
Fixed volume, local (C )
Fixed volume, shells Ωr,R
Fixed volume, shells Ωr,R
Fixed volume, multiply connected
Fixed volume, Ω ∼
= B1
Fixed perimeter, convex (d = 2)
Fixed perimeter, convex (d = 2)
Fixed area, simply connected
∞

2

Parameter range

Ball maximality

Reference

d ≥ 2, β ≥ 0
d ≥ 2, 0 < β < d+1
2
d ≥ 2, β ≥ d+1
2
d ≥ 2, β > 0
d ≥ 3, β > 0
d = 2, β = 0
d = 2, β > 0
d = 2, β > 0

True (strict)
False
True (strict)
False
False (DKL refuted)
True (Weinstock)
False (even locally)
Local true; global open

Thm. 1.3
Thm. 1.2(i)
Thm. 1.2(iii)
Thm. 1.2(iv)
Thm. 1.1
[8]
Thm. 1.4
Thm. 1.3

Concentric Spherical Shells and Proof of Theorem 1.2(i) to (iii)

Let d ≥ 2, r ∈ (0, 1), and R := (1 + rd )1/d , so that Ωr,R = {x ∈ Rd : r < |x| < R} has
volume |Ωr,R | = ωd (Rd − rd ) = ωd = |B1 |. Set t := r/R ∈ (0, 1), s := td ∈ (0, 1), and
x := R−1 = (1 − s)1/d ∈ (0, 1).

2.1

Exact Spectral Reduction on Concentric Shells

By O(d)-invariance, the space of harmonic functions in Ωr,R decomposes orthogonally into
spherical harmonic
sectors Hℓ (Sd−1 ) (ℓ ≥ 0), each spanned radially by functions u(ρ, θ) =
R
f (ρ)Yℓ (θ) with Sd−1 Yℓ2 dω = 1.
Radial sector (ℓ = 0). A harmonic function depending only on ρ with zero boundary mean
satisfies rd−1 u(r) + Rd−1 u(R) = 0 and ∇τ u ≡ 0 on ∂Ωr,R . Explicitly, f (ρ) = A + B ln ρ (d = 2)
or f (ρ) = A + Bρ2−d (d ≥ 3), giving the unique nonzero radial eigenvalue

λ

(0)

(Ωr,R ; β) =



 x(1 + t) ,

 t ln(1/t)

d = 2,


x(d − 2)(1 + td−1 )


,

d−2

t(1 − t

)

(12)
d ≥ 3.

Notice that λ(0) (Ωr,R ; β) is independent of β and diverges as t → 0+ .
Angular sectors (ℓ ≥ 1). Rescaling ρ̃ = ρ/R ∈ [t, 1] and setting τℓ := t2ℓ+d−2 ∈ (0, 1),
a harmonic radial profile f (ρ̃) = Aρ̃ℓ + B ρ̃2−d−ℓ is Runiquely determined
by its boundary
R
2
values (ut , u1 ) = (f (t), f (1)). Using Green’s identity Ωt,1 |∇u| = ∂Ωt,1 u ∂n u together with

5


−∆Sd−1 Yℓ = ℓ(ℓ + d − 2)Yℓ , the rescaled quadratic forms on (ut , u1 ) ∈ R2 are
M (ℓ) (ut , u1 ) = td−1 u2t + u21 ,

x h
(ℓ)
Kint (ut , u1 ) =
(ℓ + d − 2) + ℓτℓ td−2 u2t − 2(2ℓ + d − 2)tℓ+d−2 ut u1
1 − τℓ

(13)

i

+ ℓ + (ℓ + d − 2)τℓ u21 ,


(ℓ)

(14)

Ktan (ut , u1 ) = ℓ(ℓ + d − 2)βx2 td−3 u2t + u21 .

(15)


Changing variables to orthonormal coordinates (v1 , v2 ) = (t(d−1)/2 ut , u1 ) yields the 2 × 2 symmetric matrix
x (ℓ + d − 2) + ℓτℓ
ℓ(ℓ + d − 2)βx2
+


t(1 − τℓ )
t2




A (t, β) = 
(ℓ)

x(2ℓ + d − 2)tℓ+(d−3)/2
−
1 − τℓ



x(2ℓ + d − 2)tℓ+(d−3)/2
−
1 − τℓ



.


2

x ℓ + (ℓ + d − 2)τℓ
+ ℓ(ℓ + d − 2)βx
1 − τℓ


The spectrum of Ωr,R is the union of {λ(0) } and the eigenvalues of A(ℓ) (t, β) for ℓ ≥ 1.

2.2



(16)

Proof of Theorem 1.2(i) and (ii): Exact Small-r Asymptotics

Proof of Theorem 1.2(i) and (ii). Fix d ≥ 2 and β > 0, and let λB := 1+(d−1)β. For ℓ = 0, (12)
(ℓ)
gives λ(0) → +∞ as t → 0+ . For every ℓ ≥ 2, we have A22 ≥ ℓx + ℓ(ℓ + d − 2)βx2 ≥ 2x + 2dβx2
(ℓ)
(ℓ)
and A11 > A22 for t small, while the off-diagonal entry satisfies
(ℓ)

|A12 | =

x(2ℓ + d − 2)tℓ+(d−3)/2
x(d + 2)t(d+1)/2
≤
−→ 0
1 − τℓ
1 − td+2

(t → 0+ )

uniformly for all ℓ ≥ 2 (since (2ℓ+d)/(2ℓ+d−2)·t < 1 once t < (d+2)/(d+4)). By Gershgorin’s
circle theorem, every eigenvalue with ℓ ≥ 2 satisfies λ(ℓ) ≥ 2x + 2dβx2 − o(1) > λB + 12 for all
sufficiently small t > 0.
Therefore, for all sufficiently small t > 0, λ1,β (Ωr,R ) equals the smaller eigenvalue of A(1) (t, β).
(1)
Let aij := Aij (t, β). Since τ1 = td = s and x = (1 − s)1/d = 1 − ds + O(s2 ), we expand each
entry as t → 0+ :

(d − 1)β
1 + O(t) ,
2
t

x(1 + (d − 1)s)
d−1
a22 =
+ (d − 1)βx2 = λB +
(d + 1) − 2β s + O(s2 ),
1−s
d
2
2
d−1

x d t
a212 =
= d2 td−1 1 + O(td ) .
2
(1 − s)

a11 =

Since a11 − a22 = (d−1)β
(1 + O(t)) → +∞, the smaller eigenvalue satisfies the Schur expansion
t2

d−1
d2
(d + 1) − 2β td −
td+1 + O(td+2 ).
d
(d − 1)β
(17)
Because rd = s/(1 − s) = td + O(t2d ), equation (17) yields (6) for 0 < β < (d + 1)/2, and setting
β = (d + 1)/2 cancels the td term identically, leaving (7).

λmin A

(1) 

a212
a4
= a22 −
+ O 12
a11 − a22
a311

!

= λB +

6


2.3

Proof of Theorem 1.2(iii): Global Supercritical Inequality for All d ≥ 2

We now prove unconditionally that λ1,β (Ωr,R ) < λB for every d ≥ 2, every β ≥ (d + 1)/2, and
every t ∈ (0, 1). By (13) through (15) at ℓ = 1, for any ut ∈ R (with u1 = 1), the excess
(1)
(1)
quadratic form Bquad (ut ; β) := Kint (ut , 1) + Ktan (ut , 1) − λB M (1) (ut , 1) is affine in β:
Bquad (ut ; β) = P0 (ut ) + (d − 1)β P1 (ut ),

(18)

i

x h
(d − 1 + s)td−2 u2t − 2dtd−1 ut + 1 + (d − 1)s − td−1 u2t + 1 ,
1−s
P1 (ut ) := td−3 (x2 − t2 )u2t − (1 − x2 ).

(19)

where
P0 (ut ) :=

(20)

If for a given t ∈ (0, 1) we exhibit ut ∈ R such that P1 (ut ) ≤ 0 and Bc (ut ) := P0 (ut ) +
d2 −1
2 P1 (ut ) < 0, then (18) immediately implies Bquad (ut ; β) < 0 for every β ≥ (d + 1)/2, and
hence λ1,β (Ωr,R ) ≤ λmin (A(1) ) < λB .
Lemma 2.1 (Elementary power and sinh bounds). For every integer d ≥ 2 and every s = td ∈
(0, 21 ], with x = (1 − s)1/d and t = s1/d :
s2 , and x2 − t2 ≤ d2 (xt)1−2s
(a) 1 − x2 ≥ d2 s + d−2
(d−2)/2 .
d2
2

(b) Define F (d, s) := (1 − s)−(1−1/d) (1 + (d − 1)s) − 1 − d 2−1 (1 − x2 ). Then
F (d, s) <

3
s2
d
.
4 1−s

(21)

2/d =
Proof. (a) Since 2/d ∈ (0, 1], all binomial coefficients bn := (−1)n−1 2/d
n (n ≥ 1) in 1−(1−s)
P∞
n
2
n=1 bn s are nonnegative, with b1 = 2/d and b2 = (d − 2)/d , yielding the first inequality. For
the second, set u := x/t = ((1 − s)/s)1/d ≥ 1 and y := ln u ≥ 0. Since xd − td = 1 − 2s, we have


sinh( d2 y)
xd − t d
d
ud/2 − u−d/2
=
≥ ,
=
−1
(d−2)/2
2
2
u
−
u
sinh
y
2
(x − t )(xt)
because a 7→ sinh(ay)/(ay) is nondecreasing on (0, ∞) (its power series has nonnegative coefficients) and d/2 ≥ 1. Rearranging gives x2 − t2 ≤ d2 (xt)1−2s
(d−2)/2 .
1
n
(b) Write (1 − s)−α = ∞
n=0 an s with α := 1 − 1/d ∈ [ 2 , 1). Then a0 = 1, a1 = (d − 1)/d,
a2 = (d − 1)(2d − 1)/(2d2 ), and an+1 /an = (n + α)/(n + 1) < 1 for all n ≥ 0, so (an ) is strictly
P
n
2
decreasing. Expanding (1 − s)−α (1 + (d − 1)s) = ∞
n=0 cn s , we obtain c0 = 1, c1 = (d − 1)/d,
c2 = a2 + (d − 1)a1 = (d − 1)(2d2 − 1)/(2d2 ), and for all n ≥ 3,

P

cn = an + (d − 1)an−1 ≤ da2 =

(d − 1)(2d − 1)
.
2d

Combining with part (a) cancels the s0 and s1 terms identically and yields
(d2 − 1)(d − 2) 2 (d − 1)(2d − 1) s3
c2 −
s +
2d2
2d
1−s
!

F (d, s) ≤

s2
d3 − 1
(d − 1)(2d − 1)
=
(1 − s) +
s .
2
1−s
2d
2d
"

#

3

d
3
1
The affine function of s inside the brackets takes value d2d−1
2 < 2 < 4 d at s = 0, and at s = 2
2

+1)
takes value (d−1)(3d
< 43 d (since (d − 1)(3d2 + 1) = 3d3 − 3d2 + d − 1 < 3d3 for all d ≥ 2).
4d2
Hence (21) holds for all s ∈ (0, 12 ].

7


Proof of Theorem 1.2(iii). We split s = td ∈ (0, 1) into two regimes.
Regime 1: s ∈ [ 12 , 1). Choose ut := t (the coordinate function u(x) = x1 ). Since xd = 1 − s ≤
s = td , we have x ≤ t < 1, hence x2 − t2 ≤ 0. Substituting ut = t into (19) and (20) gives
P0 (t) = x(1 − s) − (1 + ts) < 1 − 1 = 0,

P1 (t) = td−1 (x2 − t2 ) − (1 − x2 ) ≤ −(1 − x2 ) < 0.

Thus Bquad (t; β) < 0 for all β ≥ 0.
Regime 2: s ∈ (0, 12 ]. Choose ut := td = s. First we verify P1 (s) < 0. If d = 2, P1 (s) =
t3 (1 − 2t2 ) − t2 = −t2 (1 − t + 2t3 ) < 0. If d ≥ 3, then x2 − t2 = d2
and td−3 ≤ 1, while 1 − x2 ≥ d2 s; since s ln(1/s) ≤ e−1 < 1,
P1 (s) = td−3 s2 (x2 − t2 ) − (1 − x2 ) ≤

R ln(1−s) (2/d)u
e
du ≤ d2 ln(1/s)
ln s


2
s s ln(1/s) − 1 < 0.
d

Next we show Bc (s) < 0. Regrouping (19) and (20) at ut = s and dropping −td−1 s2 < 0 gives
Bc (s) < F (d, s) + N (d, s) + P (d, s),
where F (d, s) is as in Lemma 2.1(b),
N (d, s) := −


x
std−1 2d − (d − 1 + s)td−1 ,
1−s

P (d, s) :=

d2 − 1 d−3 2 2
t s (x − t2 ).
2

x
dstd−1 (2 − td−1 ). By Lemma 2.1(a),
Since d − 1 + s < d, we have |N (d, s)| > N0 (d, s) := 1−s

P (d, s) ≤ P0′ (d, s) :=

td/2−2
d2 − 1
(1 − 2s)s2 d/2−1 .
d
x

Using s = td and 1 − s = xd , the ratio P0′ (d, s)/N0 (d, s) simplifies exactly to
P0′ (d, s)
d2 − 1 1 − 2s d/2 d/2−1 d2 − 1 (1 − 2s)(1 − s)1/2 s1/2−1/d
=
x t
=
.
N0 (d, s)
d2 2 − td−1
d2
2 − s(d−1)/d

(22)

56
for every d ≥ 2 and s ∈ (0, 21 ]:
We bound (22) by 137
√
√
2
• For d = 2, setting u := s ∈ (0, 1/ 2] and using (1 − u2 )1/2 ≤ 1 − u2 /2 and 15u4 ≤ 15
2 u ,
we have
75
8(2 − u) − 15(1 − 2u2 )(1 − u2 /2) = 1 − 8u + u2 − 15u4
2

2 2
7
2
+
> 0.
≥ 30u − 8u + 1 = 30 u −
15
15
P′

8
56
= 25 < 137
.
Hence N00 ≤ 34 · 15
63
• For d ≥ 3, we have 12 − d1 ≥ 61 so s1/2−1/d ≤ s1/6 , while s(d−1)/d ≤ (1/2)2/3 < 100
(since
63 3
250047
1
137
(d−1)/d
6
( 100 ) = 1000000 > 4 ), giving 2 − s
> 100 . By AM-GM on (1 − 2s) (2s),

1
1 66
23328
(1 − 2s) s = (1 − 2s)6 (2s) ≤ · 7 =
<
2
2 7
823543
6


56
100

6

,

P′

56/100
56
56
so (1 − 2s)(1 − s)1/2 s1/6 < 100
= 137
. Thus N00 < 137/100
.
7072
Finally, since s ∈ (0, 12 ], we have xtd−1 = s((1 − s)/s)1/d ≥ s and td−1 = s(d−1)/d ≤ √12 < 10000
2

s
(as 70722 · 2 > 100002 ), so N0 (d, s) > 12928
10000 d 1−s . Combining this with Lemma 2.1(b) gives

56
Bc (s) < F (d, s) − 1 −
N0 (d, s) <
137


3
81 12928
s2
4917
s2
−
·
d
=−
d
< 0.
4 137 10000
1−s
342500 1 − s


8


Thin Bd -Symmetric Cavities and Proof of Theorem 1.2(iv)

3

To break ball maximality for arbitrarily large β > 0, we replace the spherical cavity Br by a
Bd -symmetric star-shaped cavity rKη whose harmonic polarization-to-volume ratio is arbitrarily
large.

3.1

Explicit Polynomial Thin Cross and Box Polarization Lower Bound

Let Bd ⊂ O(d) be the hyperoctahedral group generated by coordinate reflections xj 7→ −xj and
coordinate permutations. For any compact Bd -symmetric body K ⊂ Rd with smooth boundary,
define its Dirichlet linear-data polarization by
P (K) := inf

Z
Rd


|∇v|2 dx : v ∈ Ḣ 1 (Rd ), v(x) = x1 on K ,

(23)

where Ḣ 1 (Rd ) is the completion of Cc∞ (Rd ) under the Dirichlet norm ∥∇v∥L2 (Rd ) . (For d = 2,
since K is symmetric under x1 7→ −x1 , we restrict to functions odd in x1 , which fixes the
additive constant to 0.) By Bd -symmetry, the infimum is identical for every coordinate xi
(i = 1, . .R. , d). For the unit ball B1 , the harmonic exterior extension v(x) = x1 /|x|d (|x| ≥ 1)
satisfies |x|≥1 |∇v|2 dx = (d − 1)|B1 |, giving P (B1 ) = d|B1 |.
Definition 3.1 (Explicit smooth thin-cross cavity). For d ≥ 2 and η ∈ (0, 1), define





d
1
1 Y
d
2
x2j ≤
.
Kη := x ∈ R : Fη (x) := |x| + 2d

η j=1
4

(24)

Lemma 3.2 (Geometry and polarization blowup of Kη ). For every d ≥ 2 and η ∈ (0, 1):
(i) Kη ⊂ B1/2 is Bd -symmetric, strictly star-shaped with respect to 0, and has C ∞ boundary
∂Kη = {ρη (θ)θ : θ ∈ Sd−1 } diffeomorphic to Sd−1 ; in particular, Kη is C ∞ -diffeomorphic
to the closed unit ball B1 .
(ii) The volume satisfies |Kη | ≤ 2dη.
(iii) The polarization satisfies the uniform lower bound
P (Kη ) ≥

1
6 · 2d dd/2

> 0,

(25)

and hence P (Kη )/|Kη | ≥ (12d · 2d dd/2 η)−1 → +∞ as η → 0+ .
Proof. (i) Writing x = ρθ (ρ ≥ 0, θ ∈ Sd−1 ), we have Fη (ρθ) = ρ2 + η −2d ρ2d dj=1 θj2 . For every
fixed θ, ∂ρ Fη (ρθ) ≥ 2ρ > 0 for all ρ > 0, while Fη (0) = 0 and Fη ( 12 θ) ≥ 41 . By the implicit
function theorem, ρη ∈ C ∞ (Sd−1 ) with 0 < ρη (θ) ≤ 12 , and a smooth radial reparametrization
∼ B1 .
matching y 7→ ρη (y/|y|)y near ∂B1 shows Kη =
Qd
1
(ii) If x ∈ Kη , then |x| ≤ 2 and j=1 |xj | ≤ 21 η d < η d , so at least one coordinate satisfies
S
|xj | < η. Thus Kη ⊂ dj=1 {x ∈ B1/2 : |xj | < η}, and since ωd−1 < 2d−1 ,
Q

|Kη | ≤ d · (2η) · ωd−1

1
2

 d−1

≤ 2dη.

(iii) Whenever x2 = 0 and |x| ≤ 12 , we have Fη (x) = |x|2 ≤ 14 , so Kη contains the flat
(2)

(d − 1)-disk D1/2 := {x ∈ Rd : x2 = 0, |x| ≤ 12 }. Let v ∈ Cc∞ (Rd ) satisfy v(x) = x1 on Kη .
Replacing v by its x1 -odd part vodd (x) := 12 (v(x1 , x′ ) − v(−x1 , x′ )) preserves the condition
vodd (x) = x1 on Kη (by reflection symmetry of Kη ) and does not increase the Dirichlet energy
9


1
( Rd |∇vodd |2 dx ≤ Rd |∇v|2 dx). Consider the cube Q := [0, a]d ⊂ B1/2 , where a := 2√
. For
d
′′
′′
′′
every x = (x1 , x2 , x ) ∈ Q, since vodd (0, x2 , x ) = 0 and vodd (x1 , 0, x ) = x1 (as (x1 , 0, x′′ ) ∈
(2)
D1/2 ⊂ Kη ), the fundamental theorem of calculus gives

R

R

x1 = vodd (x1 , 0, x′′ ) = vodd (x1 , x2 , x′′ ) −
=

Z x1
0

Z x2

∂2 vodd (x1 , τ, x′′ ) dτ

0
′′

∂1 vodd (t, x2 , x ) dt −

Z x2
0

∂2 vodd (x1 , τ, x′′ ) dτ.

Squaring and applying (A − B)2 ≤ 2A2 + 2B 2 together with Cauchy-Schwarz on [0, x1 ] and
[0, x2 ] gives
x21 ≤ 2x1

Z a
0

′′ 2

|∂1 vodd (t, x2 , x )| dt + 2x2

Z

|∂1 vodd |2 + |∂2 vodd |2 dx ≤ a2


Q

0

|∂2 vodd (x1 , τ, x′′ )|2 dτ.

Ra 2
Ra
3
2
0 x1 dx1 = a /3 and 0 xj dxj = a /2) yields

Integrating over x ∈ Q = [0, a]d (using
ad+2
≤ a2
3

Z a

Z
Rd

|∇vodd |2 dx ≤ a2

Z

|∇v|2 dx.

Rd

√
Dividing by a2 , substituting a = 1/(2 d), and taking the infimum over v gives P (Kη ) ≥ ad /3 =
1
> 6·2d1dd/2 , establishing (25).
3·2d dd/2

3.2

Rigorous Variational Lower Bound on BR \ rK0 and Proof of Theorem 1.2(iv)

The next proposition proves the polarization-volume criterion by a completely self-contained
variational argument requiring neither matched asymptotic expansions nor elliptic boundary
regularity.
Proposition 3.3 (Variational polarization-volume criterion). Let d ≥ 2, β > 0, and let
K0 ⊂ B1/2 be any Bd -symmetric compact body with C ∞ boundary. For r ∈ (0, 1), let R :=
(1 + rd |K0 |/ωd )1/d and Ωr := BR \ rK0 , so |Ωr | = |B1 |. If
d P (K0 ) > 1 + 2(d − 1)β |K0 |,

(26)


then there exists r0 = r0 (d, β, K0 ) > 0 such that for all r ∈ (0, r0 ),
λ1,β (Ωr ) > λ1,β (B1 ) = 1 + (d − 1)β.

(27)

Proof. Since K0 is fixed and smooth, the following positive geometric constants depend only on
(d, K0 ):
1. λLB
1 (∂K0 ) > 0, the first nonzero Laplace-Beltrami eigenvalue of ∂K0 ;
2. the Dirichlet-to-tangential
harmonic extension constant C1 (K0 ) < ∞ such that for every
R
f ∈ H 1 (∂K0 ) with ∂K0 f = 0, its harmonic extension vin ∈ H 1 (K0 ) and the unique
function vext ∈ H01 (B1 ) equal to vin on K0 and harmonic in B1 \ K0 satisfy
Z
K0

|∇vin | dy +
2

Z
B1

|∇vext | dy ≤ C1 (K0 )
2

Z

|∇τ f |2 dσy .

∂K0

(This follows immediately from continuity of the trace-lifting map H 1/2 (∂K0 ) → H01 (B1 )
and the Poincaré-bounded embedding H 1 (∂K0 ) ,→ H 1/2 (∂K0 ) on mean-zero functions.)

10


Rescaling y = x/r to rK0 ⊂ Br , for any f ∈ H 1 (∂(rK0 )) with ∂(rK0 ) f = 0, the rescaled
harmonic interior extension vin,r ∈ H 1 (rK0 ) and rescaled cutoff extension vext,r ∈ H01 (Br ) ⊂
H01 (BR ) satisfy
R

Z

|∇vin,r | dx +
2

rK0

Z

|∇vext,r | dx ≤ C1 (K0 ) r
2

BR

Z

(28)

|∇τ f |2 dσ,

∂(rK0 )

because the Dirichlet integral scales as rd−2 whereas ∂(rK0 ) |∇τ f |2 dσ scales as rd−3 .
Because Ωr is invariant under every coordinate reflection xj 7→ −xj , the Hilbert space H(Ωr )
and both forms Aβ , B decompose orthogonally into the 2d parity eigenspaces Eσ (σ ∈ {±1}d ),
where u ∈ Eσ satisfies u(x1 , . . . , −xj , . . . , xdR) = σj u(x). It suffices to prove Aβ (u, u) > λB B(u, u)
on each Eσ separately (for nonzero u with ∂Ωr u = 0), where λB := 1 + (d − 1)β.
R

Case 1: Odd sectors
(σ ̸= (+1, . . .R, +1)). Let u ∈ Eσ \ {0}. Since σj = −1 for some j,
R
oddness implies ∂(rK0 ) u dσ = 0 and ∂BR u dσ = 0 automatically. Let vin,r ∈ H 1 (rK0 ) and
vext,r ∈ H01 (Br ) be the extensions of f := u|∂(rK0 ) from (28), and define ũ ∈ H 1 (BR ) by ũ = u
on Ωr and ũ = vin,r on rK0 . Decompose u|∂BR = u1 + u≥2 into degree-1 and degree ≥ 2 spherical
harmonics on ∂BR , let h1 , h≥2 be their harmonic extensions to BR , and write ũ = h1 + h≥2 + w
with w ∈ H01 (BR ). By H 1 (BR )-orthogonality of H1 , H≥2 , and H01 (BR ),
Z

|∇u| dx =
2

Ωr

Z

|∇h1 | dx +
2

BR

Z
BR

|∇h≥2 | dx +
2

Z

2

|∇w| dx −

Z

BR

|∇vin,r |2 dx.

rK0

(29)

Let χ ∈ Cc∞ (B1 ) satisfy χ ≡ 1 on B3/4 ⊃ B1/2 , and define ψr (x) := χ(x/r)h≥2 (x) ∈ H01 (Br ) ⊂
P
P
H01 (BR ). Writing h≥2 (ρθ) = ℓ≥2 (ρ/R)ℓ uℓ (θ) with ℓ≥2 ∥uℓ ∥2L2 (Sd−1 ) = R−(d−1) ∥u≥2 ∥2L2 (∂BR ) ,

orthogonality of spherical harmonics on spheres and Green’s identity on Br give, for all r ≤ 21
(so r/R ≤ 12 and ℓ(r/R)2ℓ−4 ≤ 2 for all ℓ ≥ 2),
Z

|∇h≥2 | dx =
2

Br

1
r2

X

ℓR

d−2

ℓ≥2

Z
Br

h2≥2 dx =


r
R

2ℓ+d−2

∥uℓ ∥2L2 (Sd−1 ) ≤ 2R−1

X Rd−2  r 2ℓ+d−2
ℓ≥2

2ℓ + d

R


r
R

d+2

∥u≥2 ∥2L2 (∂BR ) ,

 
R−1 r d+2
2
∥uℓ ∥L2 (Sd−1 ) ≤
∥u≥2 ∥2L2 (∂BR ) .
d+4 R
2

∞
Since |∇ψr |2 ≤ 2|∇h≥2 |2 + 2r−2 ∥∇χ∥2∞ h2≥2 and R ≥ 1, setting C2 (d) := 4 + 2∥∇χ∥
yields
d+4

Z
BR

|∇ψr |2 dx ≤ C2 (d)


r
R

d+2

(30)

∥u≥2 ∥2L2 (∂BR ) .

Now set ŵ := w − vext,r + ψr ∈ H01 (BR ) ∩ Eσ . On rK0 ⊂ Br/2 ⊂ B3r/4 , we have vext,r = vin,r = ũ
and ψr = h≥2 , hence ŵ = −h1 identically on rK0 . Observe that within a fixed parity sector Eσ
(σ ̸= (+1, . . . , +1)), either at least two components of σ equal −1 (in which case u1 ≡ 0, h1 ≡ 0,
and (31) holds trivially), or exactly one component satisfies σi = −1 and σj = +1 for j ̸= i. In
the latter case, u1 (θ) = ai θi and h1 (x) = R−1 ai xi (so ∥u1 ∥2L2 (∂BR ) = R

d−1 |Sd−1 |

d

a2i ), while ŵ ∈ Eσ

is odd in xi and extends by 0 outside BR to an admissible function in Ḣ 1 (Rd ) equal to −R−1 ai xi
on rK0 . By Bd -symmetry (permuting xi with x1 ) and scaling y = x/r in (23), we obtain the
exact non-asymptotic lower bound
Z
BR

|∇ŵ| dx =
2

Z
Rd

|∇ŵ|2 dx ≥

rd
d P (K0 ) rd
2
P
(K
)
a
=
∥u1 ∥2L2 (∂BR ) .
0
i
R2
|Sd−1 | Rd+1

(31)

Applying Young’s inequality |∇w|2 = |∇(ŵ +vext,r −ψr )|2 ≥ (1−δ)|∇ŵ|2 − 2δ (|∇vext,r |2 +|∇ψr |2 )
11


with δ := r1/2 and combining (28), (29), (30), and (31), we obtain
d
1
(d − 1)β
1/2 d P (K0 ) r
−
λ
+
(1
−
r
)
∥u1 ∥2L2 (∂BR )
Aβ (u, u) − λB B(u, u) ≥
+
B
R
R2
|Sd−1 | Rd+1


2
2dβ
d+3/2
+
+ 2 − λB − 2C2 (d)r
∥u≥2 ∥2L2 (∂BR )
R
R

#

"

h

+ β − C1 (K0 )(r + 2r

1/2

)

iZ

2

|∇τ u| dσ − λB

∂(rK0 )

Z
∂(rK0 )

u2 dσ. (32)

Let us check the signs of all three brackets in (32) as r → 0+ :
0|
d
2d ), the first bracket equals
• Since R = (1 + rd |K0 |/ωd )1/d = 1 + |S|K
d−1 | r + O(r

d P (K0 ) − (1 + 2(d − 1)β)|K0 | d
r + O(rd+1/2 ),
|Sd−1 |
which is strictly positive for all small r > 0 by (26).
• The second bracket converges to 2 + 2dβ − (1 + (d − 1)β) = 1 + (d + 1)β > 1 > 0.
• For r small enough that C1 (K0 )(r + 2r1/2 ) ≤ β/2, the third line is bounded below by

βλLB
1 (∂K0 )
− λB ∥u∥2L2 (∂(rK0 )) > 0.
2r2

Hence Aβ (u, u) > λB B(u, u) for every nonzero u ∈ Eσ once r > 0 is sufficiently small.
Case 2: All-even sector (σ = (+1, . . . , +1)). Let u ∈ E+···+ \ {0} satisfy ∂Ωr u dσ = 0. Set
R
R
⊥
cout := −∂BR u dσ, cin := −∂(rK0 ) u dσ, u⊥
out := u|∂BR − cout , and uin := u|∂(rK0 ) − cin . Because
u is even in every coordinate, u⊥
out has no ℓ =R1 spherical harmonic component, so its harmonic
extension h≥2 to BR starts at ℓ ≥ 2. From ∂Ωr u = 0, we have |∂BR |cout + |∂(rK0 )|cin = 0,
which yields the exact identity
R

|∂BR |c2out + |∂(rK0 )|c2in =

|∂BR | |∂(rK0 )|
(cin − cout )2 < |∂K0 | rd−1 (cin − cout )2 .
|∂BR | + |∂(rK0 )|

(33)

Extending u⊥
in by vin,r inside rK0 and setting ũ := cin + vin,r on rK0 , we decompose ũ =
cout + h≥2 + w with w ∈ H01 (BR ) and set ŵ := w − vext,r + ψr ∈ H01 (BR ), where ψr = χ(x/r)h≥2
as in (30). On rK0 , ŵ = cin − cout is constant, so
Z
BR

|∇ŵ|2 dx ≥ Cap(rK0 , BR ) (cin − cout )2 ,

where Cap(rK0 , BR ) is the electrostatic capacity of rK0 in BR . Since K0 contains a small ball Bρ0 ,
monotonicity of capacity gives Cap(rK0 , BR ) ≥ c0 rd−2 (d ≥ 3) or Cap(rK0 , BR ) ≥ c0 / ln(1/r)
(d = 2). Using Young’s inequality with δ = 12 and (33), the constant-mode contribution to
Aβ (u, u) − λB B(u, u) is bounded below by


d−1
1
2 Cap(rK0 , BR ) − λB |∂K0 | r


(cin − cout )2 > 0

⊥
for all sufficiently small r > 0, while the u⊥
out and uin terms are bounded below by


2dβ
2
− λB − 4C2 rd+2 ∥u⊥
out ∥L2 (∂BR ) and
R2

2
R +


βλLB
2
1 (∂K0 )
− λB ∥u⊥
in ∥L2 (∂(rK0 )) (for r small enough that
2r2

4C1 (K0 )r ≤ β/2), both strictly positive for small r > 0. This completes the proof.

Proof of Theorem 1.2(iv). Given any d ≥ 2 and β > 0, Lemma 3.2(ii) and (iii) guarantee that for
η > 0 sufficiently small, the smooth Bd -symmetric body Kη satisfies d P (Kη ) > (1+2(d−1)β)|Kη |.
Proposition 3.3 with K0 = Kη then yields r > 0 such that λ1,β (BR \ rKη ) > λ1,β (B1 ).
12


4

Exponentially Flared Tunnel Surgery and Proof of Theorem 1.1

Let d ≥ 3 and β > 0. By Theorem 1.2(iv), there exists a smooth Bd -symmetric star-shaped cavity
K := rKη ⋐ BR (with R = (1 + |K|/ωd )1/d ) such that Ω0 := BR \ K has volume |Ω0 | = |B1 |
and satisfies λ1,β (Ω0 ) > λ1,β (B1 ). We now connect K to the exterior Rd \ BR along the positive
x1 -axis by a smooth exponentially flared tunnel whose radius vanishes as ε → 0+ .

4.1

Geometric Construction of the Smooth Topological Ball Ωε

Write points of Rd as x = (z, x′ ) ∈ R × Rd−1 . By Bd -symmetry of K, the boundary ∂K intersects
the positive x1 -axis orthogonally at a unique point pin = (z1 , 0) with 0 < z1 < R, and ∂BR
intersects the positive x1 -axis orthogonally at pout = (z2 , 0) with z2 := R. Fix a flare parameter
α > 0 large enough that
βα2 > λ1,β (Ω0 ).
(34)
For ε > 0 sufficiently small, define the exponentially flared radial profile


ρε (z) := ε exp

2α(z − z1 )
,
d−2


z ∈ [z1 , z2 ],

(35)

2α
so that ρε (z)d−2 = εd−2 e2α(z−z1 ) and |ρ′ε (z)| = d−2
ρε (z) = O(ε) uniformly on [z1 , z2 ].
0
′
To join the flared cylindrical shaft Tε := {(z, x ) : z ∈ [z1 +κε, z2 −κε], |x′ | < ρε (z)} smoothly
∞
(C ) to ∂K near pin and to ∂BR near pout , fix a convex even function ϕsm ∈ C ∞ (R) satisfying
ϕsm (t) = |t| for |t| ≥ 1, |ϕ′sm (t)| ≤ 1, and ϕsm (0) > 0, and set s(a, b) := 12 (a+b)− 12 ϕsm (a−b). Then
s ∈ C ∞ (R2 ) satisfies s(a, b) = min(a, b) whenever |a − b| ≥ 1, ∂a s ≥ 0, ∂b s ≥ 0, and ∂a s + ∂b s = 1.
Near pin , let d1 (x) be the signed distance to ∂K (negative inside K) and d2 (x) := |x′ | − ρε (z)
(negative inside the shaft); since ∇d1 (pin ) = (1, 0) and ∇d2 = (−ρ′ε (z), x′ /|x′ |) are orthogonal
up to O(ε), the smoothed union boundary εs(d1 (x)/ε, d2 (x)/ε) = 0 has nonvanishing gradient
|∇| ≥ √12 − O(ε) > 0 everywhere, is C ∞ by the implicit function theorem, agrees identically with
∂K outside a geodesic disk Dρin,ε (pin ) of radius ρin,ε = Θ(ε) and with the flared shaft ∂Tε0 for
z ≥ z1 + κε (for a fixed κ > 0), and forms a smooth collar C1,ε of meridian arclength O(ε) and
cross-sectional radii Θ(ε). Near pout , applying the identical construction to the signed distance
to Rd \ BR and d2 (x) (with max(a, b) smoothed by −s(−a, −b)) yields the C ∞ collar C2,ε joining
∂Tε0 to ∂BR outside Dρout,ε (pout ). Let Tε denote the resulting C ∞ -smoothed tunnel, and define

Ωε := BR \ K ∪ Tε .


(36)

Let us record the exact topological and metric properties of Ωε :
1. Diffeomorphism to the ball: Because K is star-shaped (hence C ∞ -diffeomorphic to
B1 ) and Tε is a smooth tubular neighborhood of the radial segment L := [z1 , z2 ] × {0}
meeting ∂K and ∂BR transversely via the C ∞ level-set collars C1,ε , C2,ε , the removed set
K ∪ Tε is a smooth closed d-ball meeting ∂BR in the smooth (d − 1)-disk Dρout,ε (pout ).
Retracting K ∪ Tε smoothly onto this boundary disk along an ambient radial-axial vector
field gives a C ∞ isotopy from BR to Ωε , so Ωε is C ∞ -diffeomorphic to B1 .
2. Boundary decomposition: The C ∞ boundary ∂Ωε splits into three pairwise-disjoint
pieces (up to codimension-2 spheres):
∂Ωε = Γ0,ε ∪ Γtun,ε ∪ Cε ,
where Γ0,ε := ∂Ω0 \ (Din,ε ∪ Dout,ε ) is ∂Ω0 minus two small geodesic disks of radii
ρin,ε , ρout,ε = Θ(ε) centered at pin , pout ; Γtun,ε = {(z, ρε (z)ω) : z ∈ [z1,ε , z2,ε ], ω ∈ Sd−2 }
13


is the flared shaft (with z1,ε = z1 + κε, z2,ε = z2 − κε); and Cε = C1,ε ∪ C2,ε consists of
the two C ∞ transition collars of meridian arclength O(ε) and cross-sectional radii Θ(ε)
(note that on C1,ε and C2,ε , ∂K and ∂BR differ from flat hyperplanes perpendicular to L
by O(ε2 ), so each collar is O(ε2 )-close in C 1 to an axisymmetric collar parameterized by
meridian arclength s ∈ [0, Li ε] and ω ∈ Sd−2 ).
3. Volume and area asymptotics: As ε → 0+ , |Ω0 \ Ωε | = O(εd−1 ) → 0, |Γtun,ε | =
O(εd−2 ) → 0, and |Cε | = O(εd−1 ) → 0.

4.2

Spectral Lower Semicontinuity Under Flared Tunnel Surgery

Theorem 4.1 (Exponentially flared tunnel surgery). Let d ≥ 3, β > 0, Ω0 = BR \ K, and Ωε
be constructed as in (35) and (36) with fixed flare rate α > 0. Then
lim inf λ1,β (Ωε ) ≥ min λ1,β (Ω0 ), βα2 .

(37)


ε→0+

Proof. Suppose for contradiction that there exist δ > 0 and a sequence εj → 0+ such that
λj := λ1,β (Ωεj ) ≤ Λ := min(λ1,β (Ω0 ), βα2 ) − δ. Let uj ∈ H(Ωεj ) be the corresponding
eigenfunction normalized by
Z
∂Ωεj

uj dσ = 0,

Z
∂Ωεj

u2j dσ = 1,

Aβ (uj , uj ) = λj ≤ Λ.

We carry out the proof in five completely explicit steps.
Step 1: Weak limit and H 1 -removability of L and {pin , pout }. For every Rcompact subset
E ⋐ Ω0 \ L, we have E ⊂ Ωεj for all large j, and the uniform energy bound Ωε |∇uj |2 dx +
j

β ∂Ωε |∇τ uj |2 dσ ≤ Λ together with ∥uj ∥L2 (∂Ωεj ) = 1 implies (by the standard Friedrichs
R

j

inequality on Ω0 \ Nη (L)) that (uj ) is uniformly bounded in H 1 (Ω0 \ Nη (L)) and H 1 (∂Ω0 \
(Dη (pin )∪Dη (pout ))) for every fixed η > 0. By diagonal extraction along a subsequence, uj ⇀ u∞
1 (Ω \ L) and strongly in L2 (∂Ω \ {p , p
weakly in Hloc
0
0
in out }), with
loc
Z
Ω0 \L

|∇u∞ |2 dx + β

Z
∂Ω0 \{pin ,pout }

|∇τ u∞ |2 dσ ≤ lim inf
j→∞

Z
Ωεj

|∇uj |2 dx + β

Z
Γ0,εj

!

|∇τ uj |2 dσ .
(38)

Because d ≥ 3, the 1-dimensional segment L has zero H 1 (Rd )-capacity and each puncture point

in {pin , pout } has zero H 1 (∂Ω0 )-capacity: specifically, taking radial cutoff functions ϕm (ρ⊥ )
2 } and equal to 1 on {ρ ≥ δ } (linear in ln ρ when d = 3, where
vanishing
on {ρ⊥ ≤ δm
m
⊥
⊥
R
R
d−3 ) → 0),
|∇ϕm |2 = O(1/ ln(1/δm )) → 0; linear in ρ⊥ when d ≥ 4, where |∇ϕm |2 = O(δm
(M )
testing the weak gradient of the bounded truncations u∞ := max(−M, min(M, u∞ )) against
(M )
(M )
ϕm φ for φ ∈ Cc∞ (Ω0 ) (and analogously on ∂Ω0 ) shows that u∞ ∈ H(Ω0 ) with ∇u∞ =
(M )
(M )
1{|u∞ |<M } ∇u∞ and ∇τ u∞ = 1{|u∞ |<M } ∇τ u∞ . Since ∥u∞ ∥L2 (∂Ω0 ) ≤ 1 (by Fatou’s lemma)
(M )

(M )

and ∥∇u∞ ∥2L2 (Ω0 ) + β∥∇τ u∞ ∥2L2 (∂Ω0 ) ≤ Λ uniformly in M , the Friedrichs inequality on Ω0
yields a uniform H(Ω0 ) bound as M → ∞, whence u∞ ∈ H(Ω0 ) with weak gradient and
boundary trace extending across L and {pin , pout } without singular part.
Step 2: Zero mass concentration near punctures and on the smooth collars. Fix a
small geodesic neighborhood Dτ0 (p) on ∂Ω0 around p ∈ {pin , pout }, and fix a smooth radial cutoff
χ0 (τ ) equal to 1 on [0, τ0 /2] and 0 on [ 34 τ0 , τ0 ]. For any ρ ∈ (0, τ0 /4) and v ∈ H 1 (Dτ0 (p) \ Dρ (p)),
extending χ0 v across ∂Dρ (p) via Kelvin reflection ṽ(τ, ω) := (χ0 v)(ρ2 /τ, ω) for τ ∈ (ρ2 /τ0 , ρ)
and ṽ := 0 on Dρ2 /τ0 (p) yields ṽ ∈ H01 (Dτ0 (p)) matching v on Dτ0 /2 (p) \ Dρ (p); under r = ρ2 /τ ∈
[ρ, τ0 ], the H 1 Jacobian factor in dimension n := d−1 ≥ 2 satisfies (ρ/r)2n−4 ≤ 1 for the Dirichlet
integral and (ρ/r)2n ≤ 1 for the L2 norm, so ∥ṽ∥H 1 (Dτ0 (p)) ≤ C∥v∥H 1 (Dτ0 (p)\Dρ (p)) uniformly in
14


ρ ∈ (0, τ0 /4). Applying the (d − 1)-dimensional Sobolev embedding H01 (Dτ0 (p)) ,→ Lq (Dτ0 (p))
with q := 4 when d = 3 and the critical exponent q := 2(d−1)
d−3 > 2 when d ≥ 4, Hölder’s inequality
q
with exponents (q/2, q−2
) yields, for every η ∈ (0, τ0 /2),
Z
Dη (p)\Dρj (p)

u2j dσ ≤ |Dη (p)|1−2/q ∥ũj ∥2Lq (Dτ (p)) ≤ Cη γd (Λ + 1) −→ 0

(η → 0+ ),

0

2
uniformly in j, where γ3 := 1 and γd := (d − 1)(1 − d−3
d−1 ) = 2 for every d ≥ 4. Hence no L mass
concentrates near {pin , pout }, and

lim

Z

j→∞ Γ0,ε
j

u2j dσ =

Z
∂Ω0

u2∞ dσ =: m0 ,

lim

Z

j→∞ Γ0,ε
j

uj dσ =

Z

(39)

u∞ dσ.
∂Ω0

Next, consider the two smooth axisymmetric collars C1,εj , C2,εj . Parameterize Ci,εj by meridian
arclength s ∈ [0, Li εj ] (Li = O(1)) and ω ∈ Sd−2 , where the cross-sectional radius satisfies
c1 εj ≤ ρ(s) ≤ c2 εj and s = Li εj is the boundary sphere ∂Dρi,j ⊂ ∂Ω0 (of radius ρi,j = Θ(εj )).
By 1-dimensional Cauchy-Schwarz along each meridian,
uj (s, ω)2 ≤ 2uj (Li εj , ω)2 + 2Li εj

Z Li εj
0

|∂s uj (s′ , ω)|2 ds′ .

Integrating over Ci,εj yields (with dHd−2 the (d − 2)-dimensional Hausdorff measure on ∂Dρi,j )
Z
Ci,εj

u2j dσ ≤ Cεj

Z
∂Dρi,j

u2j dHd−2 + Cε2j

Z

(40)

|∇τ uj |2 dσ.

Ci,εj

The second term in (40) is O(ε2j Λ/β) → 0. For the first term, split uj |∂Dρi,j = ūi,j + ũi,j
into its spherical mean and mean-zero part on ∂Dρi,j . On the mean-zero part, rescaling the
trace-Poincaré
inequalityR on the unit annulus to Ai,j := D2ρi,j (p) \ Dρi,j (p) ⊂ Γ0,εj gives
R
2
d−2
≤ Cρi,j Ai,j |∇τ uj |2 dσ, which upon multiplying by εj is O(ε2j Λ/β) → 0. On
∂Dρi,j ũi,j dH
the mean part ūi,j , we invoke
the geodesic polar trace estimate in Step 3 below, which shows
R
2 → 0 (and hence ε
2
d−2 = Θ(ε ρd−2 ū2 ) → 0). Therefore
ρd−2
ū
j ∂Dρ ūi,j dH
j i,j
i,j
i,j
i,j
i,j

lim

Z

u2j dσ = 0.

j→∞ Cε
j

(41)

Step 3: Geodesic polar trace bound at the tunnel endpoints. Around p ∈ {pin , pout } on
∂Ω0 , introduce
geodesic polar coordinates (τ, ω) ∈ [ρ, τ0 ] × Sd−2 (τ0 > 0 fixed, ρ = Θ(εj )), and
R
let ūj (τ ) := −Sd−2 uj (τ, ω) dω. By Cauchy-Schwarz,
|ūj (ρ) − ūj (τ0 )| ≤

Z τ0
ρ

|ū′j (τ )| dτ ≤

Z τ0

τ −(d−2) dτ

1/2 Z τ0

ρ

ρ

|ū′j (τ )|2 τ d−2 dτ

1/2

.

Since the area element on ∂Ω0 is (1 + O(τ 2 ))τ d−2 dτ dω and |ū′j (τ )|2 ≤ −Sd−2 |∇τ uj |2 dω by
Jensen’s inequality, the second integral is bounded by C(Λ/β), while ūj (τ0 ) is uniformly bounded
(by the trace inequality at fixed radius τ0 ). Evaluating the first integral yields
R

(
d−2

ρ

ūj (ρ) ≤
2

Cρ ln(τ0 /ρ),
Cρ,

d = 3,
d ≥ 4,

which vanishes as ρ = Θ(εj ) → 0+ in every dimension d ≥ 3. Across the collar C2,εj (parameterized by s ∈ [0, L2 εj ] with s = 0 at z = z2,εj and s = L2 εj at ∂Dρ2,j ), 1-dimensional
Cauchy-Schwarz and Jensen’s inequality give
ρεj (z2,εj )d−2 ūj (z2,εj ) − ū2,j

2

−(d−2)

≤ Cεd−2
· εj · εj
j
15

Z
C2,εj

|∇τ uj |2 dσ ≤ Cεj (Λ/β) −→ 0,


so the spherical average ūj (z2,εj ) at the wide end z = z2,εj of the flared shaft Γtun,εj satisfies
lim ρεj (z2,εj )d−2 ūj (z2,εj )2 = 0.

(42)

j→∞

Step 4: Exact integration-by-parts lower bound on the exponentially flared shaft.
On the flared shaft Γtun,εj = {(z, ρεj (z)ω) : z ∈ [z1,εj , z2,εj ], ω ∈ Sd−2 }, the induced surface
measure is
q
dσ = |Sd−2 | ρεj (z)d−2 1 + ρ′εj (z)2 dz dω̄
(with normalized spherical measure dω̄), and |ρ′εj (z)| ≤ Cεj uniformly on [z1,εj , z2,εj ]. Decompose
uj (z, ω) = ūj (z) + ũj (z, ω) into its cross-sectional mean and mean-zero part on Sd−2 . By
orthogonality on each cross-section and the Poincaré inequality on Sd−2
ρε (z) ,
j

Z

|∇τ ũj |2 dσ ≥

Γtun,εj

which forces

R

d−2
maxz ρεj (z)2

2
2
Γtun,εj ũj dσ ≤ Cεj (Λ/β) → 0.

Z
Γtun,εj

ũ2j dσ,

On the radial average ūj (z), substitute ūj (z) =

e−α(z−z1 ) gj (z) and use the elementary square identity
e2α(z−z1 ) (ū′j )2 = (gj′ − αgj )2 = (gj′ )2 + α2 gj2 − α

d 2
g .
dz j

Integrating over [z1,εj , z2,εj ] and dropping (gj′ )2 ≥ 0 and +αgj (z1,εj )2 ≥ 0 gives
Z z2,ε

j

e

2α(z−z1 )

z1,εj

(ū′j )2 dz ≥ α2

Z z2,ε

j

z1,εj

e2α(z−z1 ) ū2j dz − αe2α(z2,εj −z1 ) ūj (z2,εj )2 .

Multiplying by β|Sd−2 |εd−2
(1 + O(ε2j ))−1 and recalling ρεj (z)d−2 = εd−2
e2α(z−z1 ) together
j
j
with (42) yields
lim inf β
j→∞

Z

2

2

|∇τ uj | dσ ≥ βα mtun ,

Γtun,εj

mtun := lim

Z

j→∞ Γtun,ε
j

(43)

u2j dσ

(passing to a further subsequence so the limit mtun exists).
Step 5: Mass conservation, mean-zero limit, and contradiction. By (39) and (41),
m0 + mtun = 1. Moreover, by Cauchy-Schwarz,
Z
Γtun,εj ∪Cεj

uj dσ ≤ Γtun,εj ∪ Cεj

1/2

(d−2)/2

∥uj ∥L2 (∂Ωεj ) = O(εj

) −→ 0,

0
so (39) implies ∂Ω0 u∞ dσ = 0. Therefore AΩ
β (u∞ , u∞ ) ≥ λ1,β (Ω0 )m0 (trivially if u∞ ≡ 0, and
by the variational characterization (2) otherwise). Summing (38) and (43) produces

R

Λ ≥ lim inf Aβ (uj , uj ) ≥ λ1,β (Ω0 )m0 + βα2 mtun
j→∞

≥ min λ1,β (Ω0 ), βα2 (m0 + mtun ) = min λ1,β (Ω0 ), βα2 ,


contradicting Λ = min(λ1,β (Ω0 ), βα2 ) − δ.
Proof of Theorem 1.1. Fix d ≥ 3 and β > 0. By Theorem 1.2(iv), choose
q η, r > 0 so
that Ω0 = BR \ rKη has |Ω0 | = |B1 | and λ1,β (Ω0 ) > λ1,β (B1 ). Fix α > λ1,β (Ω0 )/β, so
min(λ1,β (Ω0 ), βα2 ) = λ1,β (Ω0 ). Let Ωε be the smooth topological ball from (36), and define its
16


e ε := cε Ωε with cε := (|B1 |/|Ωε |)1/d . Since |Ωε | = |B1 | − O(εd−1 ),
volume-normalized dilation Ω
we have cε = 1 + O(εd−1 ) → 1+ as ε → 0+ . By the exact scaling law of (2),
2
−2
2
c−1
ε
Ωε |∇v| + cε β ∂Ωε |∇τ v|
R
≥ c−2
ε λ1,β (Ωε ).
2
v=0
∂Ωε v

R

λ1,β

R

e ε ) = R inf
(Ω
∂Ωε

e ε ) ≥ λ (Ω0 ) > λ (B1 ). Hence for all sufficiently small
By Theorem 4.1, lim inf ε→0+ λ1,β (Ω
1,β
1,β
e ε is a C ∞ domain diffeomorphic to B1 with |Ω
e ε | = |B1 | and λ (Ω
e ε ) > λ (B1 ).
ε > 0, Ω
1,β
1,β

5

All-Dimension Local Maximality and Proof of Theorem 1.3

We now prove Theorem 1.3 for every d ≥ 2 and every β ≥ 0 by a direct, self-contained variational
Rayleigh-Schrödinger expansion on harmonic polynomials.

5.1

Two Elementary Spherical Harmonic Identities

Lemma 5.1 (Triple-gradient and coordinate-projection identities on Sd−1 ). Let d ≥ 2.
(a) If f, g, h ∈ C ∞ (Sd−1 ) are eigenfunctions of −∆Sd−1 with eigenvalues µf , µg , µh , then
1
f gh dω.
f (∇S g · ∇S h) dω = (µg + µh − µf )
2
Sd−1
Sd−1
Z

Z

(44)

(b) Let η ∈ Hℓ (Sd−1 ) (ℓ ≥ 1) and let θ1 , . . . , θd be the coordinate functions on Sd−1 . Then
θj η ∈ Hℓ−1 (Sd−1 ) ⊕ Hℓ+1 (Sd−1 ), and the orthogonal projections Πℓ±1 (θj η) satisfy
d
X

∥Πℓ−1 (θj η)∥2L2 (Sd−1 ) =

j=1
d
X
j=1

ℓ
∥η∥2L2 (Sd−1 ) ,
2ℓ + d − 2

(45)

ℓ+d−2
∥Πℓ+1 (θj η)∥2L2 (Sd−1 ) =
∥η∥2L2 (Sd−1 ) .
2ℓ + d − 2

Proof. (a) From ∆S (gh)
= g∆S h + h∆SRg + 2∇S g · ∇S h, multiplying
by f and integrating
by
R
R
R
d−1
parts on S
gives 2 f (∇S g · ∇S h) = (∆S f )gh + (µg + µh ) f gh = (µg + µh − µf ) f gh.
(b) For every j, θj η is the restriction to Sd−1 of the homogeneous polynomial xj Hℓ (x) of
degree ℓ + 1, whose Laplacian is 2∂j Hℓ (harmonic of degree ℓ − 1); hence θj η ∈ Hℓ−1 ⊕ Hℓ+1 . Let
P
P
P
P
p± := dj=1 ∥Πℓ±1 (θj η)∥2 /∥η∥2 . Using dj=1 θj2 = 1, dj=1 θj ∇S θj = 0, and dj=1 |∇S θj |2 = d−1,
we obtain
d Z
1 X
p− + p+ =
θ2 η 2 dω = 1,
∥η∥2 j=1 Sd−1 j
and
µℓ−1 p− +µℓ+1 p+ =

d
1 X
1
|∇S (θj η)|2 dω =
∥η∥2 j=1 Sd−1
∥η∥2

Z

Z
Sd−1

|∇S η|2 +(d−1)η 2 dω = µℓ +d−1.


Since µℓ+1 − µℓ−1 = 2(2ℓ + d − 2) and µℓ+1 − (µℓ + d − 1) = 2ℓ, solving this 2 × 2 linear system
ℓ
ℓ+d−2
yields p− = 2ℓ+d−2
and p+ = 2ℓ+d−2
.

17


5.2

Proof of Theorem 1.3

Proof of Theorem 1.3. Let η ∈ Hℓ (Sd−1 ) (ℓ ≥ 3) satisfy −Sd−1 η 2 dω = 1, and consider
Ωε =
R
{|x| < Rε (x/|x|)} where Rε (θ) := c(ε)(1 + εη(θ)) with |Ωε | = |B1 |. Expanding −Sd−1 (1 +
2
3
εη)d dω = 1 + d(d−1)
ε2 + O(ε3 ) gives c(ε) = 1 − d−1
2
2 ε + O(ε ), so
R

Rε (θ) = 1 + εη(θ) −

d−1 2
ε + O(ε3 ).
2

For any harmonic functions u, v on a neighborhood of B1 , define the perturbed excess form
Qε (u, v) :=

Z
Ωε

∇u · ∇v dx + β

Z

∇τ u · ∇τ v dσ − λB

∂Ωε

Z

λB := 1 + (d − 1)β,

uv dσ,
∂Ωε

with Taylor expansion Qε (u, v) = Q0 (u, v) + εQ1 (u, v) + ε2 Q2 (u, v) + O(ε3 ).
Step 1: Exact diagonal second-order curvature dj=1 Q2 (xj , xj ). Using |Ωε | = |B1 |
P
P
P
(constant in ε), dj=1 |∇xj |2 = d, dj=1 |∇τ xj |2 = d − 1 pointwise on ∂Ωε , and dj=1 x2j = |x|2 ,
we have
P

d
X

Qε (xj , xj ) = d|B1 | + β(d − 1)|∂Ωε | − λB

j=1

Using dσ = Rε
yields

p
d−1

Z

|x|2 dσ.

∂Ωε

1 + |∇S Rε |2 /Rε2 dω and −Sd−1 |∇S η|2 dω = µℓ , direct expansion to O(ε2 )
R


|∂Ωε |
ε2
=
1
+
µℓ − (d − 1) + O(ε3 ),
d−1
|S |
2
Z

1
ε2
µℓ + d + 1 + O(ε3 ).
|x|2 dσ = 1 +
d−1
|S | ∂Ωε
2

Substituting these into

j=1 Qε (xj , xj ), the β(d − 1)µℓ terms cancel identically, leaving

Pd

1

d
X

|Sd−1 | j=1

Q2 (xj , xj ) = −


1
µℓ + d + 1 + 2d(d − 1)β .
2

(46)

Step 2: Exact first-order off-diagonal coupling Q1 (xj , ρk Yk ). Let u(x) = xj = ρθj
and v(x) = ρk Yk (θ) with Yk ∈ Hk (Sd−1 ), k ≥ 1. On ∂Ωε , the outward unit normal is nε =
eρ − ε∇S η + O(ε2 ) and dσ = (1 + (d − 1)εη + O(ε2 ))dω. Evaluating the three contributions to
Q1 (u, v):
d
• Interior: dε

∇u · ∇v dx = Sd−1 η(kθj Yk + ∇S θj · ∇S Yk ) dω.
0 Ωε
R

R

d
• Boundary mass: −λB dε

uv dσ = −λB (k + d) Sd−1 ηθj Yk dω.
0 ∂Ωε
R

R

• Boundary tangential: using ∇τ u · ∇τ v = ∇u · ∇v − (∇u · nε )(∇v · nε ), noting ∇u = ej is
constant and ∇v is homogeneous of degree k − 1, expanding to order ε and multiplying by
dσ yields
Z

β
Sd−1

h

i

(k + d − 2)η(∇S θj · ∇S Yk ) + kYk (∇S θj · ∇S η) + θj (∇S Yk · ∇S η) dω.

Applying Lemma 5.1(a) to each gradient inner product (with µ1 = d − 1, µℓ = ℓ(ℓ + d − 2),
µk = k(k + d − 2)) gives
Q1 (xj , ρk Yk ) = C(d, ℓ, k, β)
18

Z
Sd−1

ηθj Yk dω,


where direct simplification at k = ℓ − 1 and k = ℓ + 1 (the only degrees with
yields

̸ 0)
Sd−1 ηθj Yk =

R

C− := C(d, ℓ, ℓ − 1, β) = −(d + ℓ − 1) 1 + β(d − ℓ) ,


C+ := C(d, ℓ, ℓ + 1, β) = (ℓ − 1) 1 + β(2d + ℓ − 2) .


Furthermore, for Yk ∈ Hk (Sd−1 ), Q0 (ρk Yk , ρk Yk ) = (k + βµk − λB )∥Yk ∥2L2 (Sd−1 ) , giving the
positive spectral gaps
D− := (ℓ − 1) + βµℓ−1 − λB = (ℓ − 2) 1 + β(d + ℓ − 2) > 0,


D+ := (ℓ + 1) + βµℓ+1 − λB = ℓ 1 + β(d + ℓ) > 0.


Step 3: Exact trace via first-order harmonic polynomial perturbation. Define the
C+ ℓ+1
C− ℓ−1
ρ Πℓ−1 (θj η) − D
ρ Πℓ+1 (θj η), which solves the
unique harmonic polynomial wj (x) := − D
−
+
first-order Euler-Lagrange equation Q0 (wj , v) + Q1 (xj , v) = 0 for all v ∈ H(B1 ) orthogonal to H1 .
Since ℓ ≥ 3, Q1 (xj , xm ) = 0 for all j, m ∈ {1, . . . , d} (hence the first-order eigenvalue derivatives
vanish identically, recovering [2, Proposition 1.6]). By analytic perturbation theory for the
self-adjoint pulled-back pencil on B1 (see [2, Section 3.2]), the sum of the second derivatives
of the

P
d branches λ1,β (Ωε ), . . . , λd,β (Ωε ) at ε = 0 equals 2 dj=1 Q2 (xj , xj ) − Q0 (wj , wj ) /B0 (xj , xj ),
where B0 (xj , xj ) = |Sd−1 |/d. (Indeed, the d-dimensional harmonic polynomial subspace span{xj +
εwj −cj,ε }dj=1 , with constants cj,ε = O(ε2 ) enforcing zero boundary mean on ∂Ωε , directly realizes
this exact O(ε2 ) trace in the Ky Fan min-max principle.) Substituting (46) and Lemma 5.1(b)
produces (9) immediately. Since d ≥ 2, ℓ ≥ 3, and β ≥ 0 imply µℓ + d + 1 + 2d(d − 1)β > 0,
D− > 0, D+ > 0, and C+ > 0, the strict coercivity bound (10) follows at once. Moreover,
P
L
for any general smooth volume-preserving normal perturbation η = ℓ≥3 ηℓ ∈ ℓ≥3 Hℓ (Sd−1 ),
the diagonal term (46) is exact and orthogonal across degrees ℓ, while the first-order harmonic
correction wj (η) ∈ H1⊥ satisfies Q0 (wj (η), wj (η))
≥ 0 by strict positivity of Q0 on H1⊥ . With the
R
standard unnormalized norm ∥η∥2H 1 (Sd−1 ) := Sd−1 (|∇S η|2 + η 2 ) dω, it follows that
Z

Tr EB1 (η) ≤ −d −


Sd−1


|∇S η|2 + d + 1 + 2d(d − 1)β η 2 dω ≤ −


d
|Sd−1 |

∥η∥2H 1 (Sd−1 ) ,

establishing uniform H 1 (Sd−1 )-coercivity across arbitrary mixed modes ℓ ≥ 3. Combining this
uniform coercivity with the nondegenerate first-order splitting on H2 (Sd−1 ) via the dimensionindependent shape-calculus reduction of [2, Proposition 1.6, Section 2.2, and Corollary 1.8]
proves that B1 (and by scaling every ball BR ⊂ Rd ) is a strict local maximizer of λ1,β among
volume-preserving C 2,α normal-graph perturbations modulo translations, for every d ≥ 2 and
every β ≥ 0.
Remark 5.2 (Comparison with Dambrine, Kateb, and Lamboley [2] at d = 2, 3). Setting d = 2
2 and D , yielding
in (9), the factor 1 + β(ℓ + 2) cancels between C+
+
2(ℓ2 − 1) 2(ℓ − 2)ℓ2 β 2 + (ℓ − 2)(ℓ2 − 2)β + (ℓ2 + 2)
Tr EB1 (Yℓ )
=−
(ℓ − 2)ℓ(1 + ℓβ)
d=2


(for instance, −16(18β 2 + 7β + 11)/(3(3β + 1)) at ℓ = 3 and −15(32β 2 + 14β + 9)/(2(4β + 1)) at
ℓ = 4), which agrees with two independent exact symbolic and Gauss-Jacobi boundary-integral
evaluations to full machine and arbitrary precision. In [2, eq. (46)], the linear-in-β term was
printed with (ℓ2 + 2) in place of (ℓ2 − 2) (a difference of 4(ℓ − 2)β in the numerator, giving
11β instead of 7β at ℓ = 3), and in [2, Proposition 4.3] (d = 3) a missing factor 2ℓ + 1 in the
denominator of Bℓ,α altered the polynomials Pm of Proposition 4.4 (giving − 866
7 instead of the
exact − 818
at
d
=
3,
ℓ
=
3,
β
=
0).
Importantly,
the
qualitative
conclusion
of
[2,
Theorem 1.7]
7
19


(strict local maximality in d ∈ {2, 3}) remains completely valid, and (9) gives the exact corrected
formula uniformly for all d ≥ 2. Moreover, clearing denominators in (9) and shifting d = 2 + D,
ℓ = 3 + L produces a polynomial of 129 monomials in (D, L, β), every single one of whose integer
coefficients lies in [1, 34176].

6

Fixed-Perimeter Breakdown in Two Dimensions and Proof of
Theorem 1.4

Proof of Theorem 1.4. Fix an integer k ≥ 3 and |ε| < π/2, and define the map Φk,ε (z) :=
R
k
I0 (ε)−1 0z eεζ dζ on D.
(i) Univalence, perimeter, and convexity. Since |ε| < π/2, there exists r1 > 1 such
k
that |ε|r1k < π/2, whence | Im(εz k )| < π/2 and Re(Φ′k,ε (z)) = I0 (ε)−1 eRe(εz ) cos(Im(εz k )) > 0
throughout the open disk Dr1 ⊃ D. By the Noshiro-Warschawski theorem, Φk,ε is univalent on
Dr1 and hence a C ∞ embedding of D onto Ωk,ε . Its boundary speed is wε (θ) := |Φ′k,ε (eiθ )| =
I0 (ε)−1 exp(ε cos(kθ)), whose integral over θ ∈ [0, 2π] equals
|∂Ωk,ε | =

Z 2π
0

wε (θ) dθ =

1
I0 (ε)

Z 2π
0

eε cos(kθ) dθ = 2π.

Furthermore, 1 + Re zΦ′′k,ε (z)/Φ′k,ε (z) = 1 + kε Re(z k ) ≥ 1 − k|ε| > 0 on D whenever |ε| < 1/k,
so Ωk,ε is strictly convex for all |ε| < 1/k.


(ii) Conformal pullback and exact second variation. Pulling back u ∈ H(Ω
) via v :=
R k,ε
u ◦ Φk,ε on D, conformal invariance of the 2-dimensional Dirichlet integral gives Ωk,ε |∇u|2 dx =
R
2
−1
D |∇v| dz, while the boundary arclength element is ds = wε (θ) dθ and ∂s u = wε (θ) ∂θ v. Thus


′
2
R
R


2 dz + β 2π v (θ) dθ




|∇v|
Z

 D
0
2π
wε (θ)
v(θ)wε (θ) dθ = 0 .
λ1,β (Ωk,ε ) = inf
: v ∈ H(D) \ {0},
R 2π
2


0




0 v(θ) wε (θ) dθ



(47)
Because wε (θ + 2π/k) = wε (θ) and wε (−θ) = wε (θ) with k ≥ 3, the dihedral group Dk acts on
the 2-dimensional first eigenspace as its irreducible 2-dimensional representation (spanned by an
(c)
(c)
(s)
(s)
even eigenfunction vε with v0 (θ) = cos θ and an odd eigenfunction vε with v0 (θ) = sin θ).
Because the Fourier series of wε (θ) contains only frequencies nk (n ≥ 0), every function in the
isotypic subspace span{cos((nk ± 1)θ) : n ≥ 0} is automatically orthogonal to the constant
function 1 in L2 (∂D, wε dθ) to all orders in ε. Hence λ1,β (Ωk,ε ) retains multiplicity 2 for small
ε, is real-analytic in ε near 0, and can be computed purely in the mean-zero even subspace
span{cos((nk ± 1)θ) : n ≥ 0}.
2
Using I0 (ε) = 1 + ε4 + O(ε4 ), we expand wε (θ) and wε (θ)−1 to order ε2 :
wε (θ) =

ε2
1−
4

!

!

ε2
1 + ε cos(kθ) +
cos2 (kθ) + O(ε3 )
2

ε2
cos(2kθ) + O(ε3 ),
4
!
!
ε2
ε2
2
1+
1 − ε cos(kθ) +
cos (kθ) + O(ε3 )
4
2

= 1 + ε cos(kθ) +
1
=
wε (θ)

= 1 − ε cos(kθ) +

ε2 ε2
+
cos(2kθ) + O(ε3 ).
2
4
20


Define the normalized excess quadratic form Qε (v) := π1 D |∇v|2 + β 02π (v ′ )2 wε−1 dθ − (1 +

R
β) 02π v 2 wε dθ = Q0 + εQ1 + ε2 Q2 + O(ε3 ), where for vm (θ) := cos(mθ) (m ≥ 1) we have
1 R
1 R 2π 2
m
2
π D |∇(r cos mθ)| = m and π 0 vm dθ = 1. Since k ≥ 3, cos(kθ) and cos(2kθ) are orthogonal
to 1 and cos(2θ), so:
R

d
• First-order diagonal: Q1 (v1 , v1 ) = 0 (hence dε

0

R

λ1,β (Ωk,ε ) = 0).

• Second-order diagonal:
Q2 (v1 , v1 ) =

β
π

Z 2π
0

sin2 θ


1 1
1+β
+ cos(2kθ) dθ −
2 4
π


Z 2π
0

cos2 θ


1
β
cos(2kθ) dθ = .
4
2


• First-order off-diagonal coupling: v1 couples only to vk−1 and vk+1 (as k ≥ 3, k − 1 ≥ 2).
Using sin θ sin(mθ) = 12 (cos((m − 1)θ) − cos((m + 1)θ)) and cos θ cos(mθ) = 12 (cos((m −
1)θ) + cos((m + 1)θ)), we obtain
β(k − 1) − (1 + β)
(k − 2)β − 1
=
,
2
2
−β(k + 1) − (1 + β)
(k + 2)β + 1
A1,+ := Q1 (v1 , vk+1 ) =
=−
.
2
2
A1,− := Q1 (v1 , vk−1 ) =

• Spectral gap denominators: Q0 (vm , vm ) = m + βm2 − (1 + β) = (m − 1)(1 + (m + 1)β), so
D− := Q0 (vk−1 , vk−1 ) = (k − 2)(1 + kβ),

D+ := Q0 (vk+1 , vk+1 ) = k 1 + (k + 2)β .


By second-order Rayleigh-Schrödinger perturbation theory, the factor 1 + (k + 2)β cancels
identically between A21,+ and D+ :
β A21,− A21,+
d2
λ
(Ω
)
=
2
−
−
1,β
k,ε
dε2 ε=0
2
D−
D+
(k − 2)β − 1
=
2


!

((k − 2)β − 1)2
β 1 + (k + 2)β
−
−
=2
2
4k
4(k − 2)(1 + kβ)

1
(k − 2)β − 1
−
k (k − 2)(1 + kβ)


!

(k − 1) (k − 2)β − 1
=
.
k(k − 2)(kβ + 1)


Part (iii) follows immediately: for any β > 0, choosing any integer k > 2 + 1/β makes
(k − 2)β − 1 > 0, so λ1,β (Ωk,ε ) > 1 + β = λ1,β (B1 ) for all sufficiently small ε ̸= 0, well inside the
strict convexity regime |ε| < 1/k.

7

Formal Verification and Exact Certificates

The infinite-dimensional variational, capacity, and surgery arguments of Sections 3 and 4
are proved analytically in this manuscript, while every algebraic identity, rational inequality,
polynomial positivity certificate, and spectral witness is additionally machine-verified across four
layers in the public MIT-licensed companion repository:
https://github.com/lluiseriksson/wentzell-laplace-isoperimetric-resolution
1. Zero-float exact rational verifier (verify/verify_zero_float.py): Enforces an AST
check guaranteeing (0, 0, 0) float literals, float casts, and floating-point library imports. In
pure exact Q and Z[D, L, β], it certifies: (a) all 129 monomials of the shifted numerator
of − Tr(EB1 (Yℓ )) in Theorem 1.3 have strictly positive integer coefficients in [1, 34176],
along with the exact d = 2, 3 identities of Remark 5.2; (b) every rational inequality in
81 12928
4917
Theorem 1.2(iii), culminating in the exact margin 137
· 10000 − 34 = 342500
> 0, plus 8 explicit
rational concentric-shell counterexamples across d ∈ {2, 3, 4, 5, 6} certifying all modes
21


ℓ = 0, 1, ≥ 2 via Sylvester’s criterion and Gershgorin’s theorem (with rigorous geometric
tail bounds on ln(1/t)); (c) the exact polynomial cancellation identity of Theorem 1.4;
and (d) the exact box polarization-to-volume ratio blowup and tunnel IBP identity of
Theorem 1.1.
2. 50-digit arbitrary-precision verification (verify/hp_check.py): Confirms all asymptotic expansions, global shell sweeps up to d = 50, exact all-dimension Tr(EB1 ) values, exact
Bessel-Galerkin eigenvalues of strictly convex fixed-perimeter planar domains (ε = 1/(2k)),
and the exact 1D boundary-only flared-tunnel surrogate eigenvalue β(α2 + π 2 /L2 ) at 50
decimal digits.
3. Adversarial test suite (tests/test_suite.py): Passes pytest -W error with six
negative controls confirming sharpness of every threshold (Brock’s theorem at β = 0, shell
suppression at β ≥ (d + 1)/2, Weinstock’s theorem at β = 0, subcritical k in Theorem 1.4,
loss of the boundary-only lower bound in the 1D unflared tunnel surrogate α = 0 at small
β, and AST float-injection rejection).
4. Lean 4.36.0 Init-only formalization (lean/WentzellIsoperimetric.lean): Proves
26 universal algebraic and inequality theorems with -DwarningAsError=true, zero sorry,
zero native_decide, zero Mathlib dependencies, and audited axioms strictly contained in
{propext, Quot.sound} (zero Classical.choice).

References
[1] F. Brock, An isoperimetric inequality for eigenvalues of the Stekloff problem, ZAMM Z.
Angew. Math. Mech. 81 (2001), no. 1, 69 to 71.
[2] M. Dambrine, D. Kateb, and J. Lamboley, An extremal eigenvalue problem for the WentzellLaplace operator, Ann. Inst. H. Poincaré C Anal. Non Linéaire 33 (2016), no. 2, 409 to 450
(arXiv:1401.7098).
[3] F. Du, J. Mao, Q. Wang, and C. Xia, Isoperimetric bounds for eigenvalues of the WentzellLaplace, the Laplacian and a biharmonic Steklov problem, Complex Var. Elliptic Equ. 65
(2020), no. 1, 146 to 164 (arXiv:1808.10578).
[4] J. Hersch, Quatre propriétés isopérimétriques de membranes sphériques homogènes, C. R.
Acad. Sci. Paris Sér. A-B 270 (1970), A1645 to A1648.
[5] A. Ndiaye, Isoperimetric bounds for Wentzell-Laplace eigenvalues on Riemannian manifolds,
arXiv:2005.12750 (2020).
[6] G. Pólya and G. Szegő, Isoperimetric Inequalities in Mathematical Physics, Annals of
Mathematics Studies, no. 27, Princeton University Press, Princeton, NJ, 1951.
[7] Q. Wang and C. Xia, Eigenvalues of the Wentzell-Laplace operator and of the fourth order
Steklov problems, J. Differential Equations 264 (2018), no. 10, 6486 to 6506.
[8] R. Weinstock, Inequalities for a classical eigenvalue problem, J. Rational Mech. Anal. 3
(1954), 745 to 753.

22
