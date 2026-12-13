# Fat Gauss Fibres, Affine-Graphing Hessian Rigidity, Sharp Defect Thresholds, and Polynomial-Degree Global Realization under Osculating Absorption

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2MZWECWVEN97ARVQ/](https://airr.science/papers/ARR-2026-2MZWECWVEN97ARVQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2MZWECWVEN97ARVQ/ARR-2026-2MZWECWVEN97ARVQ-v2.pdf](https://airr.science/papers/ARR-2026-2MZWECWVEN97ARVQ/ARR-2026-2MZWECWVEN97ARVQ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2MZWECWVEN97ARVQ` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** projective duality, Gauss map, Tjurina number, Milnor number, osculating absorption, scheme-theoretic fibre, ramification
- **AIRR-RATING-1.4 Screening:** 7.00/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262mzwecwven97arvq.v2](https://n2t.net/ark:/77985/a1arr20262mzwecwven97arvq.v2)

## How to Cite

> Lluis Eriksson (2026). Fat Gauss Fibres, Affine-Graphing Hessian Rigidity, Sharp Defect Thresholds, and Polynomial-Degree Global Realization under Osculating Absorption. AIRR.SCIENCE, ARR-2026-2MZWECWVEN97ARVQ (v2). https://airr.science/papers/ARR-2026-2MZWECWVEN97ARVQ/

```bibtex
@article{arr_2026_2mzwecwven97arvq,
  author  = {Lluis Eriksson},
  title   = {{Fat Gauss Fibres, Affine-Graphing Hessian Rigidity, Sharp Defect Thresholds, and Polynomial-Degree Global Realization under Osculating Absorption}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2MZWECWVEN97ARVQ (v2)},
  url     = {https://airr.science/papers/ARR-2026-2MZWECWVEN97ARVQ/},
}
```

## Abstract

Upgrades ARR-2026-2MZWECWVEN97ARVQ v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/FatGaussTjurinaCore.lean, 23/23 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_tjurina_fibres.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-2MZWECWVEN97ARVQ v2 · arr:version:39d26063-4ac6-44ae-85fd-2e19ccc14dc4 · 8 Dec 2026

Fat Gauss Fibres, Affine-Graphing Hessian Rigidity,
Sharp Defect Thresholds, and Polynomial-Degree
Global Realization under Osculating Absorption
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract
Let X d ⊂ Pd+1
be a smooth hypersurface of dimension d ≥ 1 and degree D ≥ 2, let
C
γX : X → X ∨ ⊂ (Pd+1 )∨ be its finite birational Gauss morphism, and let Γη = X×X ∨ Spec κ(η)
be the scheme-theoretic fibre over a tangent hyperplane η = [W ] ∈ X ∨ , with reduced support
Z = (Γη )red . We establish five interlocking results sharpening the local-to-global geometry of
fat Gauss fibres and their Tjurina–Milnor defects.
First (Theorem 1.2 and Proposition 2.2), we sharply separate two local invariants that
cannot be conflated: for any local defining equation gp of the tangent section X ∩ W at
∼
b
p ∈ Z, the Artinian fibre ring OΓη ,p ∼
= OΓanη ,p ∼
=O
= C{z}/(gp , ∂gp ) is contact-invariant,
P
P Γη ,p
∨
µ(g
giving length(Γη ) = p∈Z τ (g
),
mult
(X
)
=
η
p ), and the quasihomogeneity defect
p∈Z
Pp
multη (X ∨ ) − length(Γη ) = p∈Z (µ(gp ) − τ (gp )) ≥ 0; by contrast, the exact ramification
an
Fitting-ideal identity Fitt0 (ΩX/X ∨ ,p ) · OX,p
= (det Hess(hp )) holds specifically for the affine
graphing function w = hp (z) extracted after fixing affine-linear ambient coordinates on Pd+1
and fails for arbitrary unit multiples gp = uhp (explicitly witnessed both by h = x3 + y 3 and on
the globally smooth projective cubic wz 2 − x3 − y 3 − w3 = 0, whereas genuine projective-linear
chart changes preserve the ideal by exact cancellation).
Second (Theorem 1.3), we give a completely self-contained proof over C—eliminating all
external preprint dependencies—that if Z is point-span
in H m = OX (m)
 s-osculating-absorbing
d+m
s
(1 ≤ s ≤ m), then |Z| ≥ dimC SZ ≥ Nd,m = d , Spec(OX,p /mX,p ) ,→ Γη at every p ∈ Z,


length(Γη ) ≥ d+s−1
|Z| ≥ d+s−1
Nd,m (strictly below the Milnor floor sd Nd,m for all
d
d
d, s ≥ 2), and ordp (det Hess(hp )) ≥ d(s − 1).
Third (Theorem 1.4), we prove a sharp threshold dichotomy for minimum-Milnor germs
(µ = sd ) in ms+1 : when d(s−1) ≤ s+1 (precisely s = 1, d = 1, or (d, s) ∈ {(2, 2), (2, 3), (3, 2)}),
every such germ satisfies ms+2 ⊆ m2 j(hs+1 ) and is forced to be analytically quasihomogeneous
with zero defect; conversely, whenever d(s − 1) > s + 1, explicit single-monomial deformations
Pd
fα = i=1 xs+1
+ λxα satisfying the no-wraparound condition 2|α| − maxi αi ≥ d(s − 1) + 2
i

Qd
are right d(s − 1) + 2 -determined with µ(fα ) = sd and exact defect i=1 (s − αi ), yielding
consecutive local defects 0, 1, . . . , cmax (d, s).

Fourth (Theorem 1.5), exploiting right d(s − 1) + 2 -determinacy, we sharpen the sufficient
realization degree from exponential (sd + 2)Nd,m + 1 to the polynomial-in-d bound D ≥
d(s−1)+3 Nd,m +1, realizing every integral defect 0 ≤ q ≤ cmax (d, s)Nd,m with multη (X ∨ ) =
sd Nd,m and length(Γη ) = sd Nd,m − q. Fifth (Theorem 1.6), we exhibit concrete globally
smooth projective surfaces in P3 with explicit integer coefficients: the smooth sextic X6 =
V (z(x5 + y 5 ) + x3 y 3 + wz 5 + w6 ) realizing mult[W ] (X6∨ ) = 16, length(Γ[W ] ) = 15, and exact
defect 1, and the smooth quartic X4 = V (x2 y 2 + y 2 z 2 + z 2 x2 + w(x3 + y 3 + z 3 + w3 )) realizing
a sharp N2,1 = 3 point-span absorbing fibre. All core formal-power-series, counterexample,
elimination, binomial-gap, rigidity, and degree-threshold theorems are machine-verified in zeroimport Lean 4.36.0 (23 audited theorems, 0 sorry, 0 custom axioms) alongside a pure-Z/Q
Python verification suite (AST_AUDIT = (0,0,0), 7/7 side-effect-free pytest passes).

1


1

Introduction and main theorems

Throughout this paper we work over the complex field C and enforce d ≥ 1. Let X d ⊂
Pd+1
be a smooth hypersurface of degree D ≥ 2, cut out by a homogeneous polynomial F ∈
C
C[X0 , . . . , Xd+1 ]D with isolated singularity only at the origin of Cd+2 . The Gauss morphism
γX : X −→ X ∨ ⊂ (Pd+1 )∨ ,

p 7−→ [Tp X] = [∂X0 F (p) : · · · : ∂Xd+1 F (p)],

is well-defined everywhere because X is smooth. It is finite and birational onto the dual
hypersurface X ∨ (hence is the normalization of X ∨ ): indeed, if a curve C ⊂ X contracted to a
point η = [W ], then the linear combinations of ∂Xi F defining W ⊥ would vanish identically along
C, forcing a linear relation among the partial derivatives on C; since D ≥ 2 and X is smooth, the
polar linear system |∂X0 F, . . . , ∂Xd+1 F | is base-point-free of degree D − 1 ≥ 1, so its pullback to
any positive-dimensional subvariety C ⊂ X is ample and cannot be constant (cf. Wallace [14],
Kleiman [7], Zak [15, Chapter I], and Tevelev [13, Chapter 1]).
For a reduced complex point η = [W ] ∈ X ∨ , let
Γη := X ×X ∨ Spec κ(η),

Z := (Γη )red ⊂ X ∩ W

denote the scheme-theoretic Gauss fibre over η and its reduced support. Because γX is finite
and surjective onto X ∨ , Γη is a nonempty finite (zero-dimensional, Artinian) C-scheme. Fix an
integer m ≥ 1 and write H := OX (1). The linear evaluation span of the reduced fibre in the dual
of the complete linear system H 0 (X, H m ) is


SZ := Im H 0 (Z, H m |Z )∗ −→ H 0 (X, H m )∗ .
For each p ∈ Z and 1 ≤ s ≤ m, principal-parts evaluation defines the affine order-s osculating
subspace
s


d (H m ) := Im H 0 Spec(OX,p /ms+1 ), H m |
Osc
p
X,p
Spec(OX,p /ms+1 )
X,p

∗


−→ H 0 (X, H m )∗ .

Definition 1.1 (Point-span s-osculating absorption). For integers 1 ≤ s ≤ m, the reduced Gauss
fibre Z is point-span s-osculating-absorbing in H m = OX (m) if
s

d (H m ) ⊆ SZ
Osc
p

for every p ∈ Z.

For an isolated analytic hypersurface germ g ∈ m ⊂ C{z1 , . . . , zd } with Jacobian ideal
j(g) := (∂1 g, . . . , ∂d g), we recall the classical Milnor and Tjurina numbers [12, 4, 6]:
µ(g) := dimC

C{z1 , . . . , zd }
,
j(g)

τ (g) := dimC

C{z1 , . . . , zd }
.
(g) + j(g)

Our first theorem establishes the exact local dictionary for Γη , multη (X ∨ ), and Fitt0 (ΩX/X ∨ ,p ),
carefully distinguishing contact-invariant fibre invariants from the affine-graphing Hessian determinant.
Theorem 1.2 (Local Gauss fibre, Tjurina–Milnor defect, and affine-graphing Hessian). Let d ≥ 1,
let X d ⊂ Pd+1
be a smooth hypersurface of degree D ≥ 2, and let η = [W ] ∈ X ∨ with Z = (Γη )red .
C
an (identified
(1) (Contact-invariant fibre and defect dictionary.) For each p ∈ Z, let gp ∈ OX,p
with C{z1 , . . . , zd }) be any local defining equation of the tangent hyperplane section X ∩ W
at p. Then the Artinian local fibre ring satisfies

bΓ ,p ∼
OΓη ,p ∼
= OΓanη ,p ∼
= O
=
η

2

C{z1 , . . . , zd }
,
(gp , ∂1 gp , . . . , ∂d gp )


independent of unit scaling gp 7→ ugp (u ∈ C{z}× ) and analytic coordinate changes. Consequently,
X
X
length(Γη ) =
τ (gp ),
multη (X ∨ ) =
µ(gp ),
p∈Z
∨

multη (X ) − length(Γη ) =

X

p∈Z

(1)

µ(gp ) − τ (gp ) ≥ 0,


p∈Z

with equality multη (X ∨ )

= length(Γη ) if and only if every tangent-section germ gp is
analytically quasihomogeneous.
(2) (Affine-graphing Hessian Fitting ideal.) Fix p ∈ Z. Choose affine-linear ambient coordinates
(z1 , . . . , zd , w) on an affine chart Ad+1 ⊂ Pd+1 centred at p = (0, . . . , 0) such that W ∩Ad+1 =
{w = 0}, and apply the analytic implicit function theorem to represent X locally near p
as the graph w = hp (z1 , . . . , zd ) with hp ∈ m2p ⊂ C{z1 , . . . , zd }. Then ΩX/X ∨ ∼
= ΩX/(Pd+1 )∨ ,
an ,
and under faithfully flat base change to OX,p
an
Fitt0 (ΩX/X ∨ ,p ) · OX,p
= Fitt0 Ωan
X/(Pd+1 )∨ ,p


an
= det Hess(hp ) ⊂ OX,p
.


(2)

The affine-graphing hypothesis on hp is strictly necessary: replacing hp by an arbitrary unit
multiple gp = uhp can change the ideal (det Hess(gp )) even on a smooth projective cubic
surface (Proposition 2.2), whereas projective-linear ambient chart changes preserve (2).
The identities in Theorem 1.2 refine classical first-jet, polar-class, and discriminant constructions of Aluffi–Cukierman [1], Dimca [3], Parusiński [9], Piene [10], and Saito [11]; they are
formulated here to fix the exact coordinate-dependence boundary of (2) and to serve as the
foundation for the global absorption and realization theorems below.
Our second theorem gives a completely self-contained proof over C of both the point-span
support floor and the infinitesimal thickening of Γη .
Theorem 1.3 (Self-contained support floor and fat-fibre obstruction). Let d ≥ 1, let X d ⊂ Pd+1
C
be a smooth hypersurface of degree D ≥ 2, and let η = [W ] ∈ X ∨ with Z = (Γη )red . Assume

1 ≤ s ≤ m and Z is point-span s-osculating-absorbing in H m = OX (m). Put Nd,m := d+m
d .
Then:
(1) The restriction map H 0 (W, OW (m)) → H 0 (Z, OZ (m)) is injective, and hence
d+m
.
d
!

|Z| ≥ dimC SZ ≥ Nd,m =

(3)

(2) For every p ∈ Z, there is an algebraic closed immersion Spec(OX,p /msX,p ) ,→ Γη . Consequently,
!
!
d+s−1
d+s−1
length(Γη ) ≥
|Z| ≥
Nd,m ,
(4)
d
d
and for all d ≥ 2 and s ≥ 2 the local fat-point floor satisfies the strict gap

d+s−1
< sd .
d

(3) For every p ∈ Z, the ramification equation in (2) satisfies ordp (det Hess(hp )) ≥ d(s − 1). If
s ≥ 2, then Γη is nonreduced at every support p ∈ Z.
Next, we determine the exact arithmetic boundary separating forced quasihomogeneity from
realizable Tjurina–Milnor defects among minimum-Milnor germs (µ = sd ) in ms+1 , and establish
a multi-step defect catalog.
Theorem 1.4 (Exact threshold dichotomy and multi-step defect catalog). Let d ≥ 1 and s ≥ 1 be
integers, and let h ∈ ms+1 ⊂ C{z1 , . . . , zd } be an isolated hypersurface germ whose degree-(s + 1)
initial form hs+1 has an isolated singularity at 0 (equivalently, µ(h) = sd ).
3


(1) (Rigidity regime: d(s − 1) ≤ s + 1.) The inequality d(s − 1) ≤ s + 1 holds if and only if
s = 1,

d = 1,

or

(d, s) ∈ {(2, 2), (2, 3), (3, 2)}.

In every such case, ms+2 ⊆ m2 j(hs+1 ), hs+1 is right (s + 1)-determined, h is right-equivalent
to hs+1 , and hence τ (h) = µ(h) = sd (zero Tjurina–Milnor defect is forced).
(2) (Defect-realizable regime: d(s − 1) > s + 1.) Let α = (α1 , . . . , αd ) ∈ {0, . . . , s − 1}d satisfy
P
|α| := di=1 αi ≥ s + 2 and the no-wraparound condition
2|α| − max αi ≥ d(s − 1) + 2.

(5)

1≤i≤d

For any λ ∈ C∗ , the germ
fα (z1 , . . . , zd ) :=

d
X

zis+1 + λ

i=1

d
Y
z αi

(6)

i

i=1

satisfies md(s−1)+1 ⊆ j(fα ), is right d(s − 1) + 2 -determined, has µ(fα ) = sd , exact Tjurina
number and defect


τ (fα ) = sd −

d
Y

(s − αi ),

µ(fα ) − τ (fα ) =

i=1

d
Y

(s − αi ),

(7)

i=1

and exact Hessian order ord0 (det Hess(fα )) = d(s − 1).
(3) (Consecutive defect cap.) Putting


cmax (d, s) := min s, d(s − 1) − s − 1,


(d − 1)(s − 1)
2


,

(8)

one has cmax (d, s) ≥ 1 whenever d(s − 1) > s + 1, and for each c ∈ {1, . . . , cmax (d, s)} the
multi-index α(c) := (s − 1, . . . , s − 1, s − c) satisfies (5) with µ(fα(c) ) − τ (fα(c) ) = c.
Using the right d(s − 1) + 2 -determinacy established in Theorem 1.4(2) rather than the
generic contact (τ + 1)-determinacy threshold sd + 1, we obtain a polynomial-in-d ambient degree
bound that strictly improves the exponential threshold (sd + 2)Nd,m + 1 in every admissible
regime while realizing the wider consecutive defect ladder 0 ≤ q ≤ cmax (d, s)Nd,m .


Theorem 1.5 (Sharpened polynomial-degree global realization).
Let d, m, s be positive integers
d+m
with 1 ≤ s ≤ m and d(s − 1) > s + 1. Set N := Nd,m = d and let cmax := cmax (d, s) ≥ 1 be
as in (8). Suppose

D ≥ d(s − 1) + 3 N + 1.
(9)
(Notice that d(s − 1) + 3 < sd + 2 strictly in every admissible regime d ≥ 2, s ≥ 2, d(s − 1) > s + 1.)
Then for every integer q with 0 ≤ q ≤ cmax N , there exist a smooth integral degree-D hypersurface
X d ⊂ Pd+1
and a tangent hyperplane η = [W ] ∈ X ∨ such that:
C
−1
(1) Z = (γX
(η))red has cardinality exactly N ;

(2) dimC SZ = N < h0 (X, H m ) = d+m+1
and Z is point-span s-osculating-absorbing in H m ;
d+1


(3) every tangent-section germ at p ∈ Z has Milnor number sd , and the sum of local Tjurina–
Milnor defects equals q, so that
multη (X ∨ ) = sd N,

length(Γη ) = sd N − q;

(4) for every p ∈ Z, the affine-graphing ramification equation in (2) has order exactly d(s − 1).
4


Finally, complementing the Zariski-open realization of Theorem 1.5, we construct two explicit
low-degree globally smooth projective surfaces in P3C with small integer coefficients and fully
explicit algebraic smoothness proofs.
Theorem 1.6 (Explicit globally smooth projective surfaces in P3 ). Consider the hyperplane
W = {w = 0} ⊂ P3[x:y:z:w] and η = [W ] ∈ (P3 )∨ .
(1) (Smooth sextic with fat Gauss fibre and exact defect 1.) The sextic surface
X6 := V z(x5 + y 5 ) + x3 y 3 + wz 5 + w6 ⊂ P3C


is globally smooth over C. Its reduced Gauss fibre over η = [W ] is the single point Z =
{[0 : 0 : 1 : 0]}, with multη (X6∨ ) = 16, length(Γη ) = 15, exact Tjurina–Milnor defect
multη (X6∨ ) − length(Γη ) = 1, and affine-graphing Hessian order ord[0:0:1:0] (det Hess(h)) = 6
(initial term 400x3 y 3 ).
(2) (Smooth quartic with sharp N2,1 = 3 point-span absorbing fibre.) The quartic surface
X4 := V x2 y 2 + y 2 z 2 + z 2 x2 + w(x3 + y 3 + z 3 + w3 ) ⊂ P3C


is globally smooth over C. Its reduced Gauss fibre over η = [W ] is Z = {[1 : 0 : 0 :
0], [0 : 1 : 0 : 0], [0 : 0 : 1 : 0]}, which is point-span 1-osculating-absorbing in OX4 (1) with
|Z| = dimC SZ = 3 = N2,1 < 4 = h0 (X4 , OX4 (1)), and every point of Z is an A1 node,
giving sharp equality multη (X4∨ ) = length(Γη ) = 3 in Theorem 1.3.

2

Local Gauss fibres, affine-graphing Hessian rigidity, and counterexamples

We begin with the proof of Theorem 1.2, taking special care with the coordinate hierarchy,
closed-immersion differentials, Artinian completion invariance, and flat base change of Fitting
ideals.
Proof of Theorem 1.2. Fix p ∈ Z = (Γη )red . First choose affine-linear ambient coordinates
(z1 , . . . , zd , w) on an affine open chart Ad+1 = Pd+1 \ H∞ containing p such that p = (0, . . . , 0) and
W ∩ Ad+1 = {w = 0}. Let Faff (z1 , . . . , zd , w) = 0 be the affine defining polynomial of X ∩ Ad+1 .
Because p ∈ X is smooth and Tp X = W = {w = 0}, we have
∂Faff
(0, 0) = 0
∂zi

Faff (0, 0) = 0,

∂Faff
(0, 0) ̸= 0.
∂w

(1 ≤ i ≤ d),

Second, apply the analytic implicit function theorem to Faff (z, w) = 0 near (0, 0): there exists a
unique holomorphic germ hp ∈ m2p ⊂ C{z1 , . . . , zd } (the affine graphing function of X relative to
(z, w)) such that X is defined locally near p by w = hp (z1 , . . . , zd ), and z1 , . . . , zd serve as local
an ∼ C{z , . . . , z }.
analytic coordinates on X at p, identifying OX,p
=
1
d
Because (z1 , . . . , zd , w) are affine-linear coordinates on Ad+1 ⊂ Pd+1 , the embedded projective
tangent hyperplane T(z,hp (z)) X at a nearby point (z, hp (z)) ∈ X has the exact linear equation in
ambient coordinates (Z1 , . . . , Zd , Y ):
Y −

d
X
i=1

hp,i (z) Zi +

d
X

!

zi hp,i (z) − hp (z)

= 0,

i=1

where hp,i := ∂zi hp . On the dual affine chart of (Pd+1 )∨ where the coefficient of Y is 1, the point
γ
η = [W ] corresponds to the origin (0, . . . , 0) ∈ Ad+1 , and the composite morphism γ̃X : X −−X
→
X ∨ ,→ (Pd+1 )∨ is represented locally by
γ̃X (z) =

−hp,1 (z), . . . , −hp,d (z),

d
X
i=1

5

!

zi hp,i (z) − hp (z) .

(10)


Since X ∨ ,→ (Pd+1 )∨ is a closed immersion, the fibre Γη = X ×X ∨ Spec κ(η) coincides schemetheoretically with X ×(Pd+1 )∨ Spec κ(η). Pulling back the maximal ideal of η along (10) therefore
gives the analytic local fibre ideal
Iη,p =

−hp,1 , . . . , −hp,d ,

d
X

!

= (hp , hp,1 , . . . , hp,d ) ⊂ C{z1 , . . . , zd },

zi hp,i − hp

(11)

i=1

where the second equality uses only the elementary ring identity di=1 zi hp,i ∈ (hp,1 , . . . , hp,d )
(without assuming quasihomogeneity). This recovers the hypersurface specialization of the first-jet
incidence description of Aluffi–Cukierman [1, §1, pp. 247–249].
To prove Part (1), note first that if gp ∈ C{z1 , . . . , zd } is any local defining equation of
the tangent section X ∩ W at p, then gp = uhp for a unit u ∈ C{z}× . By the Leibniz rule
∂i (uhp ) = (∂i u)hp + u∂i hp ∈ (hp , ∂hp ), and conversely u∂i hp = ∂i (uhp ) − (∂i u)hp ∈ (uhp , ∂(uhp ));
multiplying by u−1 gives (gp , ∂gp ) = (hp , ∂hp ). (The same invariance holds under biholomorphic
coordinate changes by the chain rule.) Since γX is finite, OΓη ,p is a finite-dimensional (hence
Artinian) local C-algebra. An Artinian local C-algebra is automatically complete for its maximalideal topology and coincides with its analytic local ring and formal completion:
P

b
∼ Oan ∼
∼
OΓη ,p =
Γη ,p = OΓη ,p = C{z1 , . . . , zd }/(gp , ∂gp ).

In particular, the tangent section X ∩W has an isolated singularity at p and length(OΓη ,p ) = τ (gp ),
P
P
giving length(Γη ) = p∈Z τ (gp ). The dual multiplicity identity multη (X ∨ ) = p∈Z µ(gp ) is
Dimca’s theorem [3] (see also Parusiński [9] and Dimca–Ilardi [5, (1.3)]). Because j(gp ) ⊆
(gp ) + j(gp ), we have τ (gp ) ≤ µ(gp ) for every p ∈ Z, with equality if and only if gp ∈ j(gp ), which
by Saito’s theorem [11] holds if and only if gp is analytically quasihomogeneous. Summing over
p ∈ Z proves (1) and Part (1).
To prove Part (2), recall that X ∨ ,→ (Pd+1 )∨ is a closed immersion, so ΩX ∨ /(Pd+1 )∨ = 0. The
first exact sequence of Kähler differentials for X → X ∨ ,→ (Pd+1 )∨ therefore yields a canonical
an is faithfully flat over
isomorphism ΩX/X ∨ ∼
= ΩX/(Pd+1 )∨ . Because the analytic local ring OX,p
OX,p and Fitting ideals commute with arbitrary base change, we have
an
Fitt0 (ΩX/X ∨ ,p ) · OX,p
= Fitt0 Ωan
X/(Pd+1 )∨ ,p .


Differentiating the local coordinate formula (10) gives the (d + 1) × d Jacobian matrix presenting
T : its first d rows form − Hess(h ) = (−∂ ∂ h )
Ωan
as the cokernel of dγ̃X
p
i j p 1≤i,j≤d , while
X/(Pd+1 )∨ ,p
its (d + 1)-st row is
d

d
X
i=1

!

zi hp,i − hp

=

d
X

zi dhp,i = −

i=1

d
X

zi · (−dhp,i ),

i=1

an -linear combination of the first d rows. Consequently, every d × d minor of
which is a OX,p
the (d + 1) × d presentation matrix is a multiple of the top d × d minor det(− Hess(hp )) =
(−1)d det Hess(hp ) (cf. Piene [10]). Hence Fitt0 (Ωan
) = (det Hess(hp )), proving (2).
X/(Pd+1 )∨ ,p

Remark 2.1 (Length versus Hilbert–Samuel multiplicity). The fibre length length(OΓη ,p ) = τ (gp )
should not be conflated with either the Milnor number µ(gp ) or the Hilbert–Samuel multiplicity
P
e(Iη,p , OX,p ). In particular, Dimca’s formula multη (X ∨ ) = p∈Z µ(gp ) measures the multiplicity
P
of the dual hypersurface X ∨ at η, whereas length(Γη ) = p∈Z τ (gp ) measures the scheme-theoretic
thickness of the Gauss fibre.
We now prove that the affine-graphing hypothesis in Theorem 1.2(2) is strictly indispensable,
and contrast unit scaling against genuine projective-linear chart changes.
Proposition 2.2 (Sharpness of the affine-graphing hypothesis). Let d = 2 with coordinates (x, y).
6


(1) (Unit-scaling failure for h = x3 + y 3 .) Set h(x, y) := x3 + y 3 and g(x, y) := (1 + x)h(x, y).
Although (g, gx , gy ) = (h, hx , hy ) (so τ (g) = τ (h) = 4), one has
det Hess(h) = 36xy,
det Hess(g) = 36xy + 108x2 y + 72x3 y − 9y 4 ∈
/ (det Hess(h)) ⊂ C[[x, y]].
(2) (Failure on a globally smooth projective cubic surface.) The cubic surface
X3 := V (wz 2 − x3 − y 3 − w3 ) ⊂ P3[x:y:z:w]
is globally smooth over C, and its tangent plane at p = [0 : 0 : 1 : 0] is W = {w = 0}. On
the affine chart z = 1, the affine graphing function hp ∈ C{x, y} satisfies hp = x3 + y 3 + h3p .
Along the line x = 0, det Hess(hp )(0, y) ≡ 0, whereas for the unit-scaled local equation
gp := (1 + x)hp ,
2

det Hess(gp )(0, y) = − ∂y hp (0, y)

= −9y 4 − 54y 10 + O(y 16 ) ̸≡ 0.

an .
Hence (det Hess(gp )) ̸= (det Hess(hp )) = Fitt0 (ΩX3 /X3∨ ,p ) · OX
3 ,p

(3) (Projective-linear chart invariance.) By contrast, under the projective-linear change of
affine chart (x′ , y ′ , w′ ) = x/(1 + x), y/(1 + x), w/(1 + x) on the graph w = x3 + y 3 , the
transformed affine graphing function is h′ (x′ , y ′ ) = (x′3 + y ′3 )/(1 − x′ )2 , and its Hessian
determinant obeys the exact cancellation
det Hessx′ ,y′ (h′ ) =

(6x′ + 6y ′3 )(6y ′ ) − (6y ′2 )2
36x′ y ′
=
,
(1 − x′ )6
(1 − x′ )6

preserving the intrinsic Fitting ideal (det Hessx′ ,y′ (h′ )) = (x′ y ′ ) = (xy).
Proof. For (1), direct differentiation of h = x3 + y 3 gives hxx = 6x, hxy = 0, hyy = 6y, so
det Hess(h) = 36xy. For g = x3 + x4 + y 3 + xy 3 , we have gxx = 6x + 12x2 , gxy = 3y 2 ,
gyy = 6y + 6xy, whence
det Hess(g) = (6x + 12x2 )(6y + 6xy) − (3y 2 )2 = 36xy + 108x2 y + 72x3 y − 9y 4 .
Every element of (36xy) in C[[x, y]] has vanishing coefficient of y 4 , whereas the y 4 -coefficient of
det Hess(g) is −9 ̸= 0. Hence det Hess(g) ∈
/ (det Hess(h)).
For (2), let F3 (x, y, z, w) := wz 2 − x3 − y 3 − w3 . Its partial derivatives are ∂x F3 = −3x2 ,
∂y F3 = −3y 2 , ∂z F3 = 2wz, and ∂w F3 = z 2 − 3w2 . Direct polynomial identities in Q[x, y, z, w]
give
1
x2 = − ∂x F3 ,
3

1
y 2 = − ∂y F3 ,
3

1
1
w3 = z ∂z F3 − w ∂w F3 ,
6
3

3
z 3 = w ∂z F3 + z ∂w F3 .
2

Hence any common zero of ∇F3 in C4 satisfies x = y = z = w = 0, so X3 is globally smooth over
C. At p = [0 : 0 : 1 : 0], ∇F3 (p) = (0, 0, 0, 1), so Tp X3 = {w = 0}. On z = 1, F3 (x, y, 1, w) = 0
reads w = x3 + y 3 + w3 , so the affine graphing function hp satisfies hp (x, y) = x3 + y 3 + hp (x, y)3 .
Differentiating this functional equation with respect to x gives
(1 − 3h2p ) ∂x hp = 3x2 ,
(1 − 3h2p ) ∂xx hp − 6hp (∂x hp )2 = 6x,
(1 − 3h2p ) ∂xy hp − 6hp (∂x hp )(∂y hp ) = 0.
Setting x = 0 and dividing by the unit 1 − 3hp (0, y)2 yields ∂x hp (0, y) ≡ 0, ∂xx hp (0, y) ≡ 0, and
∂xy hp (0, y) ≡ 0, so det Hess(hp )(0, y) ≡ 0. On the other hand, for gp = (1 + x)hp , the Leibniz
7


rule gives ∂xx gp (0, y) = 2∂x hp (0, y) + ∂xx hp (0, y) = 0 and ∂xy gp (0, y) = ∂y hp (0, y) + ∂xy hp (0, y) =
∂y hp (0, y). Since hp (0, y) = y 3 + y 9 + O(y 15 ), we obtain
2

det Hess(gp )(0, y) = − ∂y hp (0, y)

2

= − 3y 2 + 9y 8 + O(y 14 )

= −9y 4 − 54y 10 + O(y 16 ) ̸≡ 0.

Since gp defines the same tangent section X3 ∩ W , this proves that (2) fails for gp even on a
smooth projective cubic surface.
For (3), inverting (x′ , y ′ ) = (x/(1 + x), y/(1 + x)) gives x = x′ /(1 − x′ ), y = y ′ /(1 − x′ ), and
1 + x = (1 − x′ )−1 , so w′ = (x3 + y 3 )/(1 + x) = (x′3 + y ′3 )/(1 − x′ )2 =: h′ (x′ , y ′ ). Differentiating
gives
h′x′ =

3x′2 − x′3 + 2y ′3
,
(1 − x′ )3

h′x′ x′ =

6x′ + 6y ′3
,
(1 − x′ )4

h′x′ y′ =

6y ′2
,
(1 − x′ )3

h′y′ y′ =

6y ′
.
(1 − x′ )2

The 36y ′4 terms cancel identically in h′x′ x′ h′y′ y′ − (h′x′ y′ )2 , leaving 36x′ y ′ /(1 − x′ )6 , which differs
from 36xy = 36x′ y ′ /(1 − x′ )2 by the unit (1 − x′ )−4 .

3

Self-contained support floor and fat-fibre obstruction

We now prove Theorem 1.3 completely over C, without importing any external preprint.
Lemma 3.1 (Annihilator reversal). Assume Z = (Γη )red is point-span s-osculating-absorbing in
H m = OX (m) (1 ≤ s ≤ m). If a ∈ H 0 (X, IZ/X ⊗ H m ), then
m
ap ∈ ms+1
X,p Hp

for every p ∈ Z.

Proof. In H 0 (X, H m ), the annihilator of SZ ⊂ H 0 (X, H m )∗ is H 0 (X, IZ/X ⊗ H m ), while the
d s (H m ) consists of all sections whose germs at p lie in ms+1 H m . The defining
annihilator of Osc
p
X,p p
s

d (H m ) ⊆ SZ reverses under annihilators and yields the claim.
inclusion Osc
p

Proposition 3.2 (Self-contained support floor over C). Let d ≥ 1, let X d ⊂ Pd+1
be a smooth
C
∨
hypersurface of degree D ≥ 2, and let η = [W ] ∈ X with Z = (Γη )red . If Z is point-span
s-osculating-absorbing in H m (1 ≤ s ≤ m), then
H 0 (W, IZ/W (m)) = 0,
and consequently |Z| ≥ dimC SZ ≥ Nd,m = d+m
d .


Proof. Choose homogeneous coordinates [X0 : · · · : Xd : Y ] on Pd+1 so that W = {Y = 0}, and
view H 0 (W, OW (m)) as the space of homogeneous degree-m polynomials in X0 , . . . , Xd . Suppose
Q ∈ H 0 (W, IZ/W (m)). We prove by induction on k ∈ {0, 1, . . . , m} that for every multi-index
β = (β0 , . . . , βd ) ∈ Nd+1 with |β| = k, the partial derivative ∂ β Q ∈ H 0 (W, OW (m − k)) vanishes
at every point p ∈ Z.
The base case k = 0 is the hypothesis Q ∈ H 0 (W, IZ/W (m)). Suppose the claim holds for
k < m, and fix β with |β| = k and any point p ∈ Z. Choose a linear form ℓ ∈ H 0 (W, OW (1))
with ℓ(p) ̸= 0, and form the degree-m homogeneous polynomial on W ,
P := ℓk · ∂ β Q ∈ H 0 (W, IZ/W (m)).
Lift P to Pe (X0 , . . . , Xd , Y ) := P (X0 , . . . , Xd ) ∈ H 0 (Pd+1 , O(m)). Then Pe |X ∈ H 0 (X, IZ/X ⊗
H m ), so by Lemma 3.1 and s ≥ 1,
m
2
m
(Pe |X )p ∈ ms+1
X,p Hp ⊆ mX,p Hp .

8


Choose an affine-linear chart on Pd+1 centred at p with W = {w = 0} and affine graphing
function w = hp (z) ∈ m2p as in Section 2 (say by normalizing a coordinate Xr (p) = 1, r ≤ d,
and setting zj = Xj /Xr − Xj (p) for j ̸= r and w = Y /Xr ). Because Pe is independent of Y , its
dehomogenization restricted to X coincides identically with the dehomogenization Paff (z) of P
on W :
(Pe |X )aff (z) = Paff (z) ∈ m2p .
Hence Paff (0) = 0 and ∂zj Paff (0) = 0 for all j ̸= r, i.e., ∂Xj P (p) = 0 for all j ̸= r. By Euler’s
P
identity mP (p) = dj=0 Xj (p)∂Xj P (p) = 0 and Xr (p) = 1, we obtain ∂Xr P (p) = 0 as well, so
∂Xj P (p) = 0 for every j ∈ {0, . . . , d}. Applying the product rule to P = ℓk ∂ β Q and using
(∂ β Q)(p) = 0 from the induction hypothesis gives
0 = ∂Xj P (p) = kℓ(p)k−1 (∂Xj ℓ)(p)(∂ β Q)(p) + ℓ(p)k (∂Xj ∂ β Q)(p) = ℓ(p)k (∂Xj ∂ β Q)(p).
Since ℓ(p) ̸= 0, every (k + 1)-st partial derivative ∂Xj ∂ β Q vanishes at p. Because p ∈ Z was
arbitrary, the induction closes.
At k = m, pick any p ∈ Z (which exists since γX : X → X ∨ is surjective). Every m-th partial
derivative ∂ β Q (|β| = m) is a constant vanishing at p, hence ∂ β Q ≡ 0. Because char(C) = 0, the
coefficient of X β in Q is (β!)−1 ∂ β Q = 0, forcing Q ≡ 0. Thus H 0 (W, IZ/W (m)) = 0.
Finally, the natural evaluation composite
eX
Q7→Q|

ev

Z
H 0 (W, OW (m)) −−−−−−→ H 0 (X, H m ) −−−
→ H 0 (Z, H m |Z )

has kernel H 0 (W, IZ/W (m)) = 0, so it is injective. Because it factors through evZ , whose image
has dimension dimC SZ , we conclude
d+m
.
d
!

|Z| = dimC H (Z, H |Z ) ≥ dimC Im(evZ ) = dimC SZ ≥ dimC H (W, OW (m)) =
0

m

0

Proof of Theorem 1.3. Part (1) is Proposition 3.2. For Part (2), let ℓW ∈ H 0 (Pd+1 , O(1)) define
W . For each p ∈ Z, choose gp ∈ H 0 (X, H m−1 ) with gp (p) ̸= 0 (taking gp = 1 when m = 1).
Then (ℓW |X )gp ∈ H 0 (X, IZ/X ⊗ H m ), so Lemma 3.1 and division by the local unit (gp )p give
(ℓW |X )p ∈ ms+1
X,p Hp . In the affine-linear coordinates of Section 2, this states precisely that the
affine graphing function satisfies hp ∈ ms+1
⊂ C{z1 , . . . , zd }. Therefore every partial derivative
p
∂i hp belongs to msp , and hence
an
Iη,p = (hp , ∂1 hp , . . . , ∂d hp ) ⊆ msp ⊂ OX,p
.

∼ Oan /ms and OΓ ,p =
∼ Oan /Iη,p , so the ideal
By Artinian completion invariance, OX,p /msX,p =
p
η
X,p
X,p
s
s
inclusion Iη,p ⊆ mp induces a surjection OΓη ,p ↠ OX,p /mX,p , i.e., an algebraic closed immersion
Spec(OX,p /msX,p ) ,→ Γη . Taking lengths gives
d+s−1
.
d
!

τ (hp ) = length(OΓη ,p ) ≥

length(OX,p /msX,p ) =

Summing over p ∈ Z and combining
with (3) yields (4).

d+s−1
To verify the strict gap
< sd for all d ≥ 2, s ≥ 2, induct on d: at d = 2, s+1
=
d
2
s(s+1)
d+s
d+s−1
2
< s since s + 1 < 2s for s ≥ 2; for the step d → d + 1, using (d + 1) d+1 = (d + s) d
<
2
d
d
d+1
(d + s)s ≤ (d + 1)s · s = (d + 1)s
(since (d + 1)s − (d + s) = d(s − 1) ≥ 2 > 0) completes the
induction.
s−1
For Part (3), since hp ∈ ms+1
p , every entry ∂i ∂j hp of Hess(hp ) lies in mp , so det Hess(hp ) ∈
d(s−1)

mp
. Moreover, det Hess(hp ) ̸≡ 0 because γX is finite birational over C (hence generically

étale). Finally, when s ≥ 2 and d ≥ 1, d+s−1
≥ d + 1 ≥ 2, so Γη is nonreduced at every
d
p ∈ Z.
9


4

Exact threshold dichotomy and multi-step defect catalog

We recall the classical Mather finite right-determinacy criterion [8, Theorem 3.5] (see also Greuel–
Lossen–Shustin [6, Theorem 2.23]): an isolated holomorphic germ f ∈ m ⊂ C{z1 , . . . , zd } is
right k-determined (meaning every g ∈ C{z} with g − f ∈ mk+1 is right-equivalent to f via a
biholomorphic germ ϕ : (Cd , 0) → (Cd , 0) with g = f ◦ ϕ) whenever
mk+1 ⊆ m2 · j(f ).

(12)

For completeness, the mechanism behind (12) is short: for Ft (z) := f (z)+tr(z) with r ∈ mk+1 and
t ∈ [0, 1], ∂i r ∈ mk implies mk+1 ⊆ m2 jz (Ft ) + mk+2 ; Nakayama’s lemma over OCd ×C,(0,t0 ) gives
r ∈ m2 jz (Ft ), so integrating the resulting holomorphic time-dependent vector field ξt ∈ m2 ΘCd ,0
produces a local biholomorphic isotopy fixing 0 with Ft ◦ ϕt = f .
Proof of Theorem 1.4. Part (1). For integers d ≥ 1, s ≥ 1, the classification d(s − 1) ≤ s +
1 ⇐⇒ s = 1 or d = 1 or (d, s) ∈ {(2, 2), (2, 3), (3, 2)} is immediate: if d ≥ 4 and s ≥ 2, then
d(s − 1) ≥ 4(s − 1) > s + 1 (as 3s > 5); at d = 3, 3(s − 1) ≤ s + 1 ⇐⇒ s ≤ 2; at d = 2,
2(s − 1) ≤ s + 1 ⇐⇒ s ≤ 3.
Now suppose h ∈ ms+1 has initial form hs+1 with an isolated singularity at 0 (note that
µ(h) ≥ sd holds for all h ∈ ms+1 by upper semicontinuity / Bezout on initial forms, with
equality precisely when ∂1 hs+1 , . . . , ∂d hs+1 form a homogeneous regular sequence of degree s; cf.
[4, 6]). The graded Milnor algebra C[z1 , . . . , zd ]/j(hs+1 ) is an Artinian complete intersection with
Hilbert–Poincaré polynomial
P (t) =


1 − ts
1−t

d

= (1 + t + · · · + ts−1 )d ,

whose top nonzero degree (the socle degree) is d(s − 1). Hence every homogeneous polynomial of
degree at least d(s − 1) + 1 lies in j(hs+1 ):
md(s−1)+1 ⊆ j(hs+1 ).
When d(s − 1) ≤ s + 1, we have d(s − 1) + 1 ≤ s + 2, so ms+2 ⊆ j(hs+1 ). Moreover, since j(hs+1 )
P
is generated by homogeneous forms of degree s, any homogeneous element u = di=1 ci ∂i hs+1 ∈
j(hs+1 ) of degree r ≥ s + 2 has homogeneous cofactors ci of degree r − s ≥ 2, so ci ∈ m2 . Therefore
ms+2 ⊆ m2 · j(hs+1 ).
By the Mather criterion (12) at k = s + 1, hs+1 is right (s + 1)-determined. Since h − hs+1 ∈ ms+2 ,
h is right-equivalent to the homogeneous form hs+1 , and therefore τ (h) = τ (hs+1 ) = µ(hs+1 ) = sd .
Part (2). Assume d(s − 1) > s + 1 (which forces d ≥ 2, s ≥ 2), let α ∈ {0, . . . , s − 1}d satisfy
P
k := |α| ≥ s + 2 and (5), and put fα = f0 + λz α with f0 = di=1 zis+1 and λ ∈ C∗ . For each
i ∈ {1, . . . , d},
∂i fα = (s + 1)zis + λαi z α−ei ,
(13)
where the second term vanishes if αi = 0 and otherwise has degree k − 1 ≥ s + 1 > s. Thus the
initial forms of ∂1 fα , . . . , ∂d fα are (s + 1)z1s , . . . , (s + 1)zds , which form a homogeneous regular
sequence. Consequently, the associated graded algebra of M (fα ) := C{z}/j(fα ) with respect
to the m-adic filtration is C[z]/(z1s , . . . , zds ), with monomial basis {z β : 0 ≤ βi ≤ s − 1}, giving
µ(fα ) = sd .
Next, let z γ be any monomial of degree |γ| = d(s − 1) + 1. By the pigeonhole principle, γi ≥ s
for some i, so z γ = zis · z γ−sei . Substituting (13) gives
zγ ≡ −

λαi γ+α−(s+1)ei
z
s+1
10

(mod j(fα )),


where the right-hand side is either 0 (if αi = 0) or a monomial of degree |γ|+k−(s+1) ≥ d(s−1)+2
(since k ≥ s + 2). Hence md(s−1)+1 ⊆ j(fα ) + md(s−1)+2 , and Nakayama’s lemma yields
md(s−1)+1 ⊆ j(fα ).

(14)

Multiplying (14) by m2 gives md(s−1)+3 ⊆ m2 j(fα ), so by (12), fα is right d(s−1)+2 -determined.
To compute τ (fα ) exactly, apply Euler’s identity in the Milnor algebra M (fα ):


0=

d
X

zi [∂i fα ] = (s+1)[f0 ]+kλ[z α ] =⇒ [fα ] = [f0 ]+λ[z α ] = c [z α ],


c := 1 −

i=1

k
λ ̸= 0
s+1


because k ≥ s + 2 > s + 1. Now consider z β [fα ] = c[z α+β ] ∈ M (fα ) for any β ∈ Nd :
• If αi + βi ≤ s − 1 for every i, then the classes [z α+β ] have distinct leading monomials z α+β
in gr M (fα ) = C[z]/(z1s , . . . , zds ) and are therefore linearly independent in M (fα ); there are
Q
precisely di=1 (s − αi ) such classes.
• If αi + βi ≥ s for some i, then βi ≥ s − αi , and by (13),
[z α+β ] = [zis · z α+β−sei ] = −

λαi 2α+β−(s+1)ei
[z
].
s+1

If αi = 0 this is zero; otherwise, the monomial z 2α+β−(s+1)ei has total degree
2|α|+|β|−(s+1) ≥ 2|α|+(s−αi )−(s+1) = 2|α|−αi −1 ≥ 2|α|−max αj −1 ≥ d(s−1)+1
j

by (5). By (14), this monomial lies in j(fα ), so [z α+β ] = 0 in M (fα ).
Therefore the principal ideal ([fα ]) ⊂ M (fα ) has exact C-basis {[z α+β ] : 0 ≤ βi ≤ s − 1 − αi }
Q
of dimension di=1 (s − αi ), proving (7). Finally, ∂i2 fα = s(s + 1)zis−1 + O(ms ) and ∂i ∂j fα ∈ ms
Q
(i ̸= j), so the Leibniz expansion of det Hess(fα ) has leading term (s(s + 1))d di=1 zis−1 of exact
degree d(s − 1) (all non-identity permutations contribute terms in md(s−1)+2 ).
Part (3). When d(s − 1) > s + 1, we have d ≥ 2, s ≥ 2, d(s − 1) − s − 1 ≥ 1, and
(d − 1)(s − 1) = d(s − 1) − (s − 1) ≥ (s + 2) − (s − 1) = 3, so ⌊(d − 1)(s − 1)/2⌋ ≥ 1 and
cmax (d, s) ≥ 1. For 1 ≤ c ≤ cmax (d, s) and α(c) = (s − 1, . . . , s − 1, s − c), we have 0 ≤ s − c ≤ s − 1,
(c)
|α(c) | = d(s − 1) − (c − 1) ≥ s + 2, maxi αi = s − 1, and
2|α(c) | − (s − 1) = 2d(s − 1) − 2c + 2 − (s − 1) = d(s − 1) + 2 + (d − 1)(s − 1) − 2c ≥ d(s − 1) + 2,


so (5) holds and

(c)
d−1 · c = c.
i=1 (s − αi ) = 1

Qd

Remark 4.1 (Necessity of the no-wraparound condition (5)). When (5) fails, a reduced monomial
z 2α+β−(s+1)ei can land back inside the box {0 ≤ γj ≤ s − 1} outside α + Nd , strictly inflating the
Q
defect above (s−αi ). For instance, at (d, s) = (2, 7) with α = (6, 3), we have 2|α|−max αi = 12 <
14 = d(s − 1) + 2, and exact rational Macaulay computation certifies µ(f(6,3) ) = 49, τ (f(6,3) ) = 44,
giving defect 5 > 4 = (7 − 6)(7 − 3) (because x · x6 y 3 = x7 y 3 ≡ − 34 x5 y 6 (mod j(f(6,3) )), landing
inside the box outside (6, 3) + N2 ).

5

Polynomial-degree global realization via prescribed jets

We now prove Theorem 1.5. While the general fact that isolated hypersurface singularities
occur on hyperplane sections of smooth hypersurfaces is classical [4, Proposition 11.6] (compare
also the squared-point independence methods of Ballico–Chiantini [2]), the construction below
simultaneously controls exact reduced support |Z| = Nd,m , point-span s-osculating absorption,
exact consecutive defect ladders up to cmax (d, s)Nd,m , exact Hessian order d(s − 1), and the
explicit polynomial-in-d degree bound (9).
11


Lemma 5.1 (Simultaneous jet surjectivity from linear separators). Let p1 , . . . , pt be distinct
P
points of PdC and let a1 , . . . , at ≥ 0. If k ≥ ti=1 (ai + 1) − 1, then the jet restriction map
H 0 (Pd , O(k)) −→

t
M


H 0 O(k) ⊗ OPd ,pi /mpaii +1


i=1

is surjective.
Proof. For each pair i =
̸ j, choose a linear form ℓij ∈ H 0 (Pd , O(1)) vanishing at pj and nonzero
Q
a +1
at pi . The product Pi := j̸=i ℓijj vanishes to order ≥ aj + 1 at every pj (j ̸= i) and is a unit at
pi . Multiplying Pi by all homogeneous forms of degree ai achieves every order-ai jet at pi while
P
P
annihilating all other targets; the degree is ai + j̸=i (aj + 1) = tj=1 (aj + 1) − 1. Multiplying by
P
a form of degree k − ( (aj + 1) − 1) nonzero at all pi raises the degree to k.
Fix d ≥ 1, 1 ≤ s ≤ m with d(s − 1) > s + 1, N = Nd,m = d+m
d , and D ≥ d(s − 1) + 3 N + 1.
d
∼
Identify W = PC . Because the evaluation functionals {evp : p ∈ W } span H 0 (W, OW (m))∗ ,
choose N distinct points Z = {p1 , . . . , pN } ⊂ W forming a basis of H 0 (W, OW (m))∗ , so that


∼

H 0 (W, OW (m)) −−→ H 0 (Z, OZ (m)).

(15)

Set the right-determinacy jet order and separator degree
a := d(s − 1) + 2,

E := (a + 1)N = d(s − 1) + 3 N,


so that D ≥ E + 1. Given any integer 0 ≤ q ≤ cmax N , write q = kcmax + r with k = ⌊q/cmax ⌋
and 0 ≤ r < cmax . If r = 0, then k ≤ N ; if r > 0, then kcmax < q ≤ cmax N gives k + 1 ≤ N .
Assign the model germ fα(cmax ) (defect cmax ) to the first k points of Z, assign fα(r) (defect r) to
one further point if r > 0, and assign the Fermat germ f0 (defect 0) to all remaining points of Z.
(c)
Note that the degree of every perturbation monomial z α is d(s − 1) − (c − 1) ≤ d(s − 1) < a, so
each model germ is completely determined by its a-jet.
Because D ≥ E + 1 > (a + 1)N − 1, Lemma 5.1 yields a section f∗ ∈ H 0 (W, OW (D)) realizing
the assigned a-jet (in local affine-linear coordinates on W ) at every pi ∈ Z. Put
V := H 0 W, I(a+1)Z/W (D) ,


A := f∗ + V ⊂ H 0 (W, OW (D)).

Proposition 5.2 (Hyperplane section with exact singular locus and prescribed types). For
D ≥ E + 1, a general f ∈ A defines a hypersurface V (f ) ⊂ W that is smooth on W \ Z and whose
germ at every pi ∈ Z is right-equivalent (hence contact-equivalent) to the assigned model germ.
Proof. Every f ∈ A agrees with the assigned model germ fmod,i at pi modulo ma+1
W,pi . By
d(s−1)+1
s
s
Theorem 1.4(2) (and (14) for f0 , where m
⊆ (z1 , . . . , zd ) = j(f0 )), every assigned model
germ satisfies ma+1 = md(s−1)+3 ⊆ m2 j(fmod,i ) and is therefore right a-determined by (12). Thus
every f ∈ A is right-equivalent to fmod,i at pi .
Now fix u ∈ W \ Z. For each p ∈ Z, choose a linear form ℓp,u ∈ H 0 (W, OW (1)) vanishing
Q
0
at p with ℓp,u (u) ̸= 0. Then Au := p∈Z ℓa+1
p,u ∈ H (W, I(a+1)Z/W (E)) is a unit in OW,u . Since
D − E ≥ 1, the map H 0 (W, OW (D − E)) → H 0 (OW,u /m2W,u ) is surjective (as D − E ≥ 1 separates
1-jets on Pd ), so multiplication by Au shows that V surjects onto the (d + 1)-dimensional space of
1-jets at u. Hence the affine condition ju1 (f ) = 0 defines a codimension-(d + 1) affine subspace
of A for each u ∈ W \ Z. The incidence locus {(u, f ) ∈ (W \ Z) × A : ju1 (f ) = 0} therefore has
dimension dim(W \ Z) + dim A − (d + 1) = dim A − 1. Its projection to A has proper Zariski
closure; any f ∈ A outside this closure is smooth away from Z.
Now embed W = {y = 0} ⊂ Pd+1
with coordinates [x0 : · · · : xd : y], lift f ∈ A from
C
Proposition 5.2 independently of y, and for G ∈ H 0 (Pd+1 , O(D − 1)) set
FG := f + yG ∈ H 0 (Pd+1 , O(D)).
12


Proposition 5.3 (Smooth integral extension and exact Gauss support). For a general G ∈
H 0 (Pd+1 , O(D − 1)) nonvanishing at every point of Z, the hypersurface X := V (FG ) ⊂ Pd+1
is
C
−1
smooth and integral, (γX
([W ]))red = Z, and at each pi ∈ Z the affine graphing function hpi of X
relative to W is contact-equivalent to the assigned model germ.
Proof. Along W = {y = 0}, ∇FG = (∇x f, G|W ), so X is smooth at every point of W \ Z (where
∇x f =
̸ 0 by Proposition 5.2) and at every pi ∈ Z provided G(pi ) ̸= 0. For any u ∈ Pd+1 \ W ,
we have y(u) ̸= 0. Because D − 1 ≥ E = (d(s − 1) + 3)N ≥ 7 ≥ 1, the complete linear system
H 0 (Pd+1 , O(D − 1)) separates 1-jets at every point u ∈ Pd+1 \ W ; multiplying by the local unit y
shows that the affine map G 7→ ju1 (f + yG) surjects onto the (d + 2)-dimensional space of 1-jets at
u. Thus the singularity condition at u has codimension d + 2 in H 0 (Pd+1 , O(D − 1)). Over the
(d+1)-dimensional base Pd+1 \W , the incidence variety has dimension dim H 0 (Pd+1 , O(D −1))−1,
so its projection has proper Zariski closure. Choosing G outside this closure and outside the N
hyperplanes {G(pi ) = 0} makes X = V (FG ) globally smooth.
Because d ≥ 1 (so d + 1 ≥ 2), the cohomology exact sequence of 0 → OPd+1 (−D) →
OPd+1 → OX → 0 together with H 1 (Pd+1 , O(−D)) = 0 gives H 0 (X, OX ) = C; hence the smooth
hypersurface X is connected and integral. A point p ∈ X satisfies γX (p) = [W ] if and only
if p ∈ X ∩ W and Tp X = W , which happens precisely at Sing(X ∩ W ) = Sing(V (f )) = Z.
Finally, on an affine-linear chart centred at pi ∈ Z with W = {w = 0}, the equation FG (z, w) =
f (z) + wG(z, w) = 0 has G(0, 0) ̸= 0, so the analytic implicit function theorem yields a unique
affine graphing function hpi (z) ∈ m2 satisfying
hpi (z) = upi (z) · f (z),

upi (z) := −

1
∈ C{z}× .
G(z, hpi (z))

(16)

Since upi is a unit and f is right-equivalent to the assigned model germ at pi , hpi is contactequivalent to the assigned model germ.
Proof of Theorem 1.5. Apply Propositions 5.2 and 5.3. Because D > E > m and d ≥ 1, the
restriction map H 0 (Pd+1 , O(m)) → H 0 (X, H m ) is an isomorphism. If Q ∈ H 0 (Pd+1 , O(m))
vanishes on Z, then (15) forces Q|W = 0, so Q = yR for some R ∈ H 0 (Pd+1 , O(m − 1)).
s+1
m
At every pi ∈ Z, (16) shows that y|X = hpi = upi f ∈ ms+1
X,pi , hence (Q|X )pi ∈ mX,pi Hpi .
Reversing annihilators as in Lemma 3.1 proves that Z is point-span s-osculating-absorbing
in H m . Moreover, (15) gives dimC SZ = N < d+m+1
= h0 (X, H m ) (by Pascal’s identity,
d+1


d+m+1
− d+m
= d+m
d+1
d
d+1 > 0).
By contact invariance of µ and τ over C [6, Section 2.2], Theorem 1.4(2)–(3), and TheoP
rem 1.2(1), every germ hpi has µ(hpi ) = sd and total defect N
i=1 (µ(hpi ) − τ (hpi )) = kcmax + r = q,
proving multη (X ∨ ) = sd N and length(Γη ) = sd N − q.
For Part (4), expand (16): since f (z) = f0 (z) + O(ms+2 ) (in the local affine-linear coordinates
where the a-jet was prescribed) and upi (z) = ci + O(m) with ci = −1/G(pi ) ̸= 0, the affine
graphing function satisfies
hpi (z) = ci

d
X

zjs+1 + Ri (z),

Ri ∈ ms+2 .

j=1

Even when upi is non-constant, ∂j2 hpi = ci s(s + 1)zjs−1 + O(ms ) on the diagonal and ∂j ∂ℓ hpi ∈ ms
P
Q
off the diagonal (j ̸= ℓ). In the Leibniz expansion det Hess(hpi ) = σ∈Sd sgn(σ) dj=1 ∂j ∂σ(j) hpi ,
Q
the identity permutation contributes (ci s(s + 1))d dj=1 zjs−1 + O(md(s−1)+1 ) with nonzero leading
coefficient (ci s(s + 1))d , whereas every σ ̸= id has at least two off-diagonal factors in ms and
therefore lies in md(s−1)+2 . Hence ordpi (det Hess(hpi )) = d(s − 1) exactly.
Finally, to confirm d(s − 1) + 3 < sd + 2 for all d ≥ 2, s ≥ 2 with d(s − 1) > s + 1: at d = 2
(s ≥ 4), 2(s − 1) + 1 = 2s − 1 < s2 ; at d = 3 (s ≥ 3), 3(s − 1) + 1 = 3s − 2 < s3 ; at d = 4 (s ≥ 2),
4(s−1)+1 = 4s−3 < s4 ; and inductively for d ≥ 4, (d+1)(s−1)+1 < sd +(s−1) < 2sd ≤ sd+1 .
13


Table 1 illustrates the quantitative sharpening from the exponential threshold (sd + 2)N + 1
to the polynomial-in-d threshold (9), together with the consecutive defect cap cmax (d, s).
Table 1: Comparison of sufficient degree thresholds at m = s (N = d+s
d ): exponential v1 bound
(sd + 2)N + 1 versus sharpened polynomial-in-d v2 bound (d(s − 1) + 3)N + 1, and consecutive
local defect cap cmax (d, s).


6

(d, s)

Nd,s

cmax (d, s)

sd + 2

d(s − 1) + 3

Dv1

Dv2

Factor reduction

(2, 4)
(2, 5)
(3, 3)
(3, 4)
(4, 2)
(5, 2)
(5, 3)
(6, 4)

15
21
20
35
15
21
56
210

1
2
2
3
1
2
3
4

18
27
29
66
18
34
245
4098

9
11
9
12
7
8
13
21

271
568
581
2311
271
715
13721
860581

136
232
181
421
106
169
729
4411

2/1 = 2.0×
27/11 ≈ 2.5×
29/9 ≈ 3.2×
11/2 = 5.5×
18/7 ≈ 2.6×
17/4 = 4.25×
245/13 ≈ 18.8×
1366/7 ≈ 195.1×

Explicit globally smooth projective surfaces in P3

We now prove Theorem 1.6, providing concrete integer-coefficient projective hypersurfaces whose
smoothness and Gauss-fibre invariants are certified without Zariski-open existential choices.
Proof of Theorem 1.6. Part (1): The smooth sextic X6 . Let F6 (x, y, z, w) := z(x5 + y 5 ) + x3 y 3 +
wz 5 + w6 ∈ Z[x, y, z, w]. Its partial derivatives are
∂x F6 = x2 (5zx2 + 3y 3 ),

∂y F6 = y 2 (5zy 2 + 3x3 ),

∂z F6 = x5 + y 5 + 5wz 4 ,

∂w F6 = z 5 + 6w5 .

Suppose (x, y, z, w) ∈ C4 satisfies ∇F6 (x, y, z, w) = 0.
• Case 1: w = 0. Then ∂w F6 = z 5 = 0 =⇒ z = 0. Now ∂x F6 = 3x2 y 3 = 0 and
∂y F6 = 3x3 y 2 = 0 force xy = 0, and ∂z F6 = x5 + y 5 = 0 then forces x = y = 0.
• Case 2: w =
̸ 0. Then ∂w F6 = 0 gives z 5 = −6w5 ̸= 0, so z ̸= 0. If x = 0, then
∂y F6 = 5zy 4 = 0 =⇒ y = 0, whence ∂z F6 = 5wz 4 = 0, contradicting wz ̸= 0. Symmetrically
y = 0 is impossible. Hence x ̸= 0 and y ̸= 0, so
5zx2 = −3y 3 ,

5zy 2 = −3x3 .

Subtracting x2 (5zy 2 + 3x3 ) from y 2 (5zx2 + 3y 3 ) gives 3(y 5 − x5 ) = 0, so x5 = y 5 . Raising
5zx2 = −3y 3 to the fifth power yields 55 z 5 x10 = −35 y 15 = −35 x15 ; cancelling x10 ̸= 0 gives
5
x5 = y 5 = − 355 z 5 . Substituting into ∂z F6 = x5 + y 5 + 5wz 4 = 0 and cancelling z 4 ̸= 0 yields
5w = 2 ·

55
1250
z =⇒ w =
z.
5
3
243

Finally, substituting into ∂w F6 = z 5 + 6w5 = 0 gives
z5 ·

2435 + 6 · 12505
= 0.
2435

Since 2435 + 6 · 12505 = 18,311,394,163,609,443 > 0, this forces z = 0, a contradiction.

14


Therefore ∇F6 = 0 has only the trivial solution (0, 0, 0, 0) ∈ C4 , proving that X6 is globally
smooth over C.
Next, intersect X6 with W = {w = 0}: the tangent section is f (x, y, z) = z(x5 + y 5 ) + x3 y 3 = 0
in P2[x:y:z] , with ∂x f = x2 (5zx2 + 3y 3 ), ∂y f = y 2 (5zy 2 + 3x3 ), and ∂z f = x5 + y 5 . If x = 0 or
y = 0, then ∂z f = 0 forces x = y = 0, giving p0 = [0 : 0 : 1 : 0]. If xy ̸= 0, then as above
y 2 (5zx2 +3y 3 )−x2 (5zy 2 +3x3 ) = 0 forces y 5 = x5 ; adding x5 +y 5 = 0 yields 2y 5 = 0, contradicting
−1
y ̸= 0. Hence Z = (γX
([W ]))red = {p0 }.
6
On the affine-linear chart z = 1, X6 is cut out by w + w6 = −(x5 + y 5 + x3 y 3 ). Because
ord0 (w) = 5, we have ord0 (w6 ) = 30, so the affine graphing function satisfies
hp0 (x, y) = −(x5 + y 5 + x3 y 3 ) + O(m30 ).
Since f1 = x5 +y 5 +x3 y 3 is right 8-determined by Theorem 1.4(2) (here d(s−1)+2 = 8 < 30), hp0 is
right-equivalent to −f1 , which has µ = 16, τ = 15, defect 1, and det Hess(hp0 ) = 400x3 y 3 + O(m7 )
of exact order 6. Theorem 1.2 completes Part (1).
Part (2): The smooth quartic X4 . Let F4 (x, y, z, w) := x2 y 2 +y 2 z 2 +z 2 x2 +w(x3 +y 3 +z 3 +w3 ) ∈
Z[x, y, z, w]. Its four partial derivatives are homogeneous cubics in Q[x, y, z, w]. By exact rational
Gaussian elimination on the degree-9 homogeneous Macaulay matrix of (∂x F4 , ∂y F4 , ∂z F4 , ∂wF4 )
(certified in Section 7), the degree-9 homogeneous slice of the Jacobian ideal has full rank 9+3
=
3
220 over Q. Consequently (x, y, z, w)9 ⊆ (∇F4 ) in Q[x, y, z, w], so in particular x9 , y 9 , z 9 , w9 ∈
(∇F4 ); by Hilbert’s Nullstellensatz, ∇F4 = 0 has no nontrivial complex zero, proving that X4 is
globally smooth over C.
On W = {w = 0}, the tangent section is the nodal quartic f4 (x, y, z) = x2 y 2 + y 2 z 2 + z 2 x2 = 0,
with partial derivatives
∂x f4 = 2x(y 2 + z 2 ),

∂y f4 = 2y(z 2 + x2 ),

∂z f4 = 2z(x2 + y 2 ).

If xyz ̸= 0, then y 2 + z 2 = z 2 + x2 = x2 + y 2 = 0 forces x2 = y 2 = z 2 = 0, impossible. If exactly
one coordinate vanishes, say x = 0 with yz ̸= 0, then ∂y f4 = 2yz 2 ̸= 0, impossible. Hence at least
two coordinates vanish, giving precisely the three coordinate vertices
Z = {[1 : 0 : 0 : 0], [0 : 1 : 0 : 0], [0 : 0 : 1 : 0]}.
These three points are non-collinear in W ∼
= P2 , so their evaluations form the identity matrix of
0
rank 3 = N2,1 on H (W, OW (1)). Any linear form Q ∈ H 0 (P3 , O(1)) vanishing on Z is a scalar
multiple of w, and on X4 at p3 = [0 : 0 : 1 : 0] (chart z = 1) we have x2 + y 2 + x2 y 2 + w(1 +
x3 + y 3 + w3 ) = 0, so hp3 (x, y) = −(x2 + y 2 ) + O(m4 ) ∈ m2 ; by symmetry w|X4 ∈ m2X4 ,p at all
three points of Z. Reversing annihilators shows that Z is point-span 1-osculating-absorbing in
OX4 (1) with dimC SZ = 3 < 4 = h0 (X4 , OX4 (1)). Finally, each hpi has nondegenerate quadratic
part −(x2 + y 2 ) (det Hess(hpi )(0, 0) = 4 ̸= 0), hence is an A1 node with µ = τ = 1, giving
multη (X4∨ ) = length(Γη ) = 3.

7

Formal verification, exact-Z/Q certification, and open frontiers

To ensure strict reproducibility and zero silent arithmetic errors, the v2 release ships two
independent verification layers alongside this manuscript, whose scope is explicitly demarcated
below.

7.1

Standalone zero-import Lean 4.36.0 core

The file lean/FatGaussTjurinaCore.lean compiles under leanprover/lean4:v4.36.0 with
zero import statements and lean -DwarningAsError=true (0 errors, 0 warnings, 0 sorry, 0
native_decide, 0 custom axioms; see data/lean_axioms_audit.txt). Its 23 audited main
theorems formalize:
15


• Universal bivariate formal power series differential algebra (FPS2 := Nat -> Nat -> Int):
Cauchy multiplication associativity, universal Leibniz product rules (thm_dx_mul, thm_dy_
mul), and universal forward and backward unit-scaling invariance of the Tjurina ideal
(uh, ∂(uh)) = (h, ∂h) via thm_tjurina_unit_invariance_fwd and thm_tjurina_unit_
invariance_bwd.
• Affine-graphing Hessian rigidity and counterexamples (Proposition 2.2): exact universal
coefficient identities for det Hess(x3 + y 3 ) = 36xy and det Hess((1 + x)(x3 + y 3 )) = 36xy +
108x2 y + 72x3 y − 9y 4 , formal non-membership ¬∃q ∈ FPS2 with det Hess((1 + x)(x3 + y 3 )) =
q · det Hess(x3 + y 3 ), the smooth cubic 10-jet counterexample (thm_smooth_cubic_graph_
counterexample), and the projective-chart 36y 4 -cancellation identity (thm_projective_
chart_cancellation).
• Defect-1 and defect-2 Euler/Hessian certificates: exact Euler identities and Hessian orders 6
and 8 (leading coefficients 400 and 900) for f1 = x5 + y 5 + x3 y 3 and f2 = x6 + y 6 + x4 y 3 .
• Explicit smooth sextic X6 and global combinatorics: 2435 +6·12505 = 18,311,394,163,609,443
>
d+s−1
d
5
5
5
5
0, x + y = 0 ∧ y = x =⇒ x = y = 0, universal binomial bounds
≤ s (d, s ≥ 1)
d
d+m+1
d+s−1
d
and strict gap
< s (d, s ≥ 2), proper span gap Nd,m < d+1 , complete rigidity
d
classification d(s − 1) ≤ s + 1, universal strict degree improvement d(s − 1) + 3 < sd + 2,
no-wraparound sufficiency for cmax (d, s) ≥ 1, and consecutive defect realizability for all
0 ≤ q ≤ cmax N .
Scope boundary: the Lean file mechanizes the algebraic, differential-power-series, elimination,
and combinatorial cores listed above; analytic geometry steps (implicit function theorem, Saito’s
theorem, Dimca’s multiplicity formula, Mather ODE flows, and Bertini incidence counts) are
proved mathematically in Sections 2–5.

7.2

Pure-Z/Q Python verification and side-effect-free pytest

The standalone standard-library script src/verify_tjurina_fibres.py uses exclusively exact
int and fractions.Fraction arithmetic, with no float literals, no float/complex calls, and no
external numeric imports (AST_AUDIT = (0, 0, 0) on both src/verify_tjurina_fibres.py
and tests/test_tjurina_fibres.py). It certifies:
(1) Exact unit-scaling Hessian non-invariance, Tjurina invariance (τ = 4), projective-chart
Hessian invariance mod m9 , smooth cubic X3 Nullstellensatz identities, and smooth cubic
affine-graphing Hessian vanishing along x = 0 mod y 11 versus −9y 4 − 54y 10 after (1 + x)scaling;
(2) Explicit smooth sextic X6 elimination identities, constant 18,311,394,163,609,443, affinegraphing jet mod m13 , µ = 16, τ = 15, Hessian order 6; and explicit smooth quartic X4
degree-9 homogeneous Macaulay Nullstellensatz full rank 220/220 over Q, rank-3 point
span, and local A1 nodes;
(3) Exact rational Macaulay stabilization for 8 multi-step defect catalog germs across (d, s, c) ∈
{(2, 4, 1), (2, 5, 1), (2, 5, 2), (2, 6, 1), (2, 6, 2), (3, 3, 1), (3, 3, 2), (4, 2, 1)}, 3 rigidity confirmations at (2, 2), (2, 3), (3, 2) (defect = 0), the wraparound witness (2, 7) with α = (6, 3)
(µ = 49, τ = 44, defect 5 > 4), and finite-grid threshold checks.
The side-effect-free test suite tests/test_tjurina_fibres.py passes 7/7 checks under pytest
-W error and verifies byte-for-byte strict-LF parity with data/verification_report.json
(SHA256_16 = b5fc0d8a29223a04) and data/lean_axioms_audit.txt.

16


7.3

Limitations and open frontiers

Open Problem 7.1 (Sharp lower Tjurina floor under
s-osculating absorption). For d ≥ 2

and s ≥ 2, Theorem 1.3 gives the lower floor d+s−1
N
d,m , whereas Theorem 1.5 explores the
d
d+s−1
d
d
near-Milnor range [s Nd,m − cmax Nd,m , s Nd,m ] (note
< sd strictly). What is the sharpest
d
s+1
achievable lower bound on τ (hp ) for an isolated germ hp ∈ m
occurring as a tangent section of
d+1
d
a smooth hypersurface X ⊂ PC ?
Open Problem 7.2 (Minimal realization degree and positive characteristic). Determine the
minimal ambient degree Dmin (d, m, s, q) realizing a smooth degree-D hypersurface in Theorem 1.5
(note that Theorem 1.6(1) realizes a single defect-1 fat point at (d, s) = (2, 4) already in degree
D = 6). Separately, investigate extensions of Theorems 1.2–1.3 to positive characteristic p > 0,
where Gauss maps can be inseparable, Saito’s theorem fails, and the iterated-differentiation proof
of Proposition 3.2 breaks down at p ≤ m.

References
[1] Paolo Aluffi and Fernando Cukierman. Multiplicities of discriminants. Manuscripta Mathematica, 78:245–258, 1993.
[2] Edoardo Ballico and Luca Chiantini. On the terracini locus of projective varieties. Milan
Journal of Mathematics, 89:1–17, 2021.
[3] Alexandru Dimca. Milnor numbers and multiplicities of dual varieties. Revue Roumaine de
Mathématiques Pures et Appliquées, 31(6):535–538, 1986.
[4] Alexandru Dimca. Topics on Real and Complex Singularities. Advanced Lectures in
Mathematics. Friedr. Vieweg & Sohn, Braunschweig, 1987.
[5] Alexandru Dimca and Giovanna Ilardi. On the duals of smooth projective complex hypersurfaces. Publicacions Matemàtiques, 68:431–438, 2024.
[6] Gert-Martin Greuel, Christoph Lossen, and Eugenii Shustin. Introduction to Singularities
and Deformations. Springer Monographs in Mathematics. Springer, Berlin, 2007.
[7] Steven L. Kleiman. Tangency and duality. In Proceedings of the 1984 Vancouver Conference
in Algebraic Geometry, volume 6 of CMS Conference Proceedings, pages 163–225, Providence,
RI, 1986. American Mathematical Society.
[8] John N. Mather. Stability of C ∞ mappings, III: Finitely determined map-germs. Publications
Mathématiques de l’IHÉS, 35:127–156, 1968.
[9] Adam Parusiński. Multiplicity of the dual variety. Bulletin of the London Mathematical
Society, 23(5):429–436, 1991.
[10] Ragni Piene. Polar classes of singular varieties. Annales Scientifiques de l’École Normale
Supérieure, 11(2):247–276, 1978.
[11] Kyoji Saito. Quasihomogene isolierte Singularitäten von Hyperflächen. Inventiones Mathematicae, 14:123–142, 1971.
[12] Bernard Teissier. Cycles évanescents, sections planes et conditions de Whitney. In Singularités
à Cargèse, volume 7–8 of Astérisque, pages 285–362. Société Mathématique de France, 1973.
[13] Evgueni A. Tevelev. Projective Duality and Homogeneous Spaces, volume 133 of Encyclopaedia
of Mathematical Sciences. Springer, Berlin, 2005.
17


[14] Andrew H. Wallace. Tangency and duality over arbitrary fields. Proceedings of the London
Mathematical Society, 6:321–342, 1956.
[15] Fyodor L. Zak. Tangents and Secants of Algebraic Varieties, volume 127 of Translations of
Mathematical Monographs. American Mathematical Society, Providence, RI, 1993.

18
