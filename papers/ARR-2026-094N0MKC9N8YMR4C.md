# Complete Planar Resolution and All-Dimension Phase Classification for the Brunn-Minkowski Inequality for Lp Surface Area

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-094N0MKC9N8YMR4C/](https://airr.science/papers/ARR-2026-094N0MKC9N8YMR4C/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-094N0MKC9N8YMR4C/ARR-2026-094N0MKC9N8YMR4C-v2.pdf](https://airr.science/papers/ARR-2026-094N0MKC9N8YMR4C/ARR-2026-094N0MKC9N8YMR4C-v2.pdf)
- **AIRR Identifier:** `ARR-2026-094N0MKC9N8YMR4C` (`v2`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Convex Geometry, Analysis
- **Keywords:** Brunn-Minkowski inequality, Lp surface area, Lutwak surface area measure, convex geometry, quantitative stability, Picone inequality, Wirtinger inequality, origin-symmetric convex bodies, axis-aligned boxes, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026094n0mkc9n8ymr4c.v2](https://n2t.net/ark:/77985/a1arr2026094n0mkc9n8ymr4c.v2)

## How to Cite

> Lluis Eriksson (2026). Complete Planar Resolution and All-Dimension Phase Classification for the Brunn-Minkowski Inequality for Lp Surface Area. AIRR.SCIENCE, ARR-2026-094N0MKC9N8YMR4C (v2). https://airr.science/papers/ARR-2026-094N0MKC9N8YMR4C/

```bibtex
@article{arr_2026_094n0mkc9n8ymr4c,
  author  = {Lluis Eriksson},
  title   = {{Complete Planar Resolution and All-Dimension Phase Classification for the Brunn-Minkowski Inequality for Lp Surface Area}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-094N0MKC9N8YMR4C (v2)},
  url     = {https://airr.science/papers/ARR-2026-094N0MKC9N8YMR4C/},
}
```

## Abstract

For a convex body K in R^n containing the origin in its interior and real p, Lutwak's total L_p surface area is S_p(K) = integral over S^{n-1} of h_K(u)^{1-p} dS_K(u). The Brunn-Minkowski inequality for L_p surface area asks whether S_p(K + L)^{1/(n-p)} >= S_p(K)^{1/(n-p)} + S_p(L)^{1/(n-p)} holds for p in [0, 1] (AIM Problem List symconvgeomineq, Problem 1.3, organized by Boroczky, Livshyts, and Werner). We deliver a complete planar resolution, an explicit quantitative L^2 stability theorem, and an all-dimension phase classification for p < n across four natural classes of convex bodies: (1) Origin-symmetric planar bodies K_e^2 (all p in [0, 1]): we prove the inequality globally with a scale-invariant quantitative L^2 stability bound surviving smooth approximation and characterizing equality for p in [0, 1) as positive homothety L = lambda K without smoothness assumptions, combining a Liouville completing-the-square and Wirtinger bound on [0, 4*sqrt(3)-6) with a diameter-normalized Picone inequality on (2 - 4/pi, 1) overlapping on an interval of width exceeding 1/5; (2) General origin-containing bodies K_0^n (all n >= 2): we refute the inequality for every p in (0, 1) (even Minkowski symmetrization S_p((K - K)/2) >= S_p(K) fails), proving it holds on K_0^n for p < n if and only if p in {0, 1}, via an analytic odd-perturbation proof on thin ellipses lifted to cylinders (yielding smooth strictly convex and rational-polytope witnesses) plus explicit rational Pythagorean 6-gons and prisms; (3) Axis-aligned origin-symmetric boxes B_e^n (all n >= 2): we prove the inequality holds on B_e^n for p < n if and only if p in [-2, 1], with strict inequality away from dilates for p in [-2, 1) and (p = 1, n >= 3), via an exact matrix-determinant-lemma factorization of the log-Hessian; (4) Origin-symmetric bodies outside [0, 1] (K_e^n, all n >= 2): we refute the inequality for every p in (-inf, 0) union (1, n) using a disjoint-support two-mode construction (tip tent plus bulk cosine mode) on thin ellipses lifted via thin cylinders as R -> 0^+. In particular, for p < 2, the inequality holds on K_e^2 if and only if p in [0, 1], and the remaining open case is isolated to pairs (K, L) in K_e^n x K_e^n not both in B_e^n for n >= 3 and p in (0, 1). All algebraic identities, rational witnesses, FLINT-Arb interval enclosures, high-precision mpmath checks, and 21 Init-only Lean 4.36.0 algebraic and arithmetic certificates are archived in a public MIT repository with CI green.

## Full Text

AIRR.SCIENCE · ARR-2026-094N0MKC9N8YMR4C v2 [Mathematics] 15 Dec 2026

Complete Planar Resolution and All-Dimension Phase
Classification
for the Brunn-Minkowski Inequality for Lp Surface Area
Lluis Eriksson
December 2026
Abstract
For a convex body K ⊂ Rn containing the origin in its interior and p ∈ R, Lutwak’s total
Lp surface area is defined by
Z
Sp (K) =
hK (u)1−p dSK (u),
Sn−1

where hK is the support function and SK is the surface area measure of K. The BrunnMinkowski inequality for Lp surface area asks whether
1

1

1

Sp (K + L) n−p ≥ Sp (K) n−p + Sp (L) n−p
holds for p ∈ [0, 1] (posed as Problem 1.3 in the AIM problem list Symmetry and Convexity
in Geometric Inequalities by Böröczky, Livshyts, and Werner). We deliver a complete
planar resolution, an explicit quantitative L2 stability theorem, and an all-dimension phase
classification for p < n across four natural classes of convex bodies:
1. Origin-symmetric planar bodies (Ke2 , all p ∈ [0, 1]). We prove the inequality globally for every p ∈ [0, 1] and all K, L ∈ Ke2 , together with a scale-invariant quantitative
L2 stability bound that survives smooth approximation and characterizes equality for
p ∈ [0, 1) as positive homothety L = λK without any smoothness assumptions. The
proof combines two overlapping analytic regimes for
√ the second variation: a Liouville
completing-the-square and Wirtinger bound on [0, 4 3 − 6) and a diameter-normalized
Picone inequality on (2 − 4/π, 1), overlapping on an interval of width exceeding 1/5.
2. General origin-containing bodies (K0n , all n ≥ 2). We refute the inequality for every
n ≥ 2 and every p ∈ (0, 1): even Minkowski symmetrization Sp ((K − K)/2) ≥ Sp (K)
fails. Consequently, for p < n, the inequality holds on K0n if and only if p ∈ {0, 1}. We
give an analytic odd-perturbation proof on thin ellipses for all p ∈ (0, 1) (lifted to all
n ≥ 3 by cylinders K × [−R, R]n−2 as R → ∞, with both smooth strictly convex and
rational-polytope witnesses via Hausdorff continuity), together with an explicit family
of rational-vertex Pythagorean 6-gons and hexagonal prisms.
3. Axis-aligned origin-symmetric boxes (Ben , all n ≥ 2). For p < n, we prove that
the inequality holds on Ben if and only if p ∈ [−2, 1], with strict inequality away from
dilates for p ∈ [−2, 1) and for p = 1, n ≥ 3, via an exact matrix-determinant-lemma
factorization of the log-Hessian.
4. Origin-symmetric bodies outside [0, 1] (Ken , all n ≥ 2). We refute the inequality
on Ken for every n ≥ 2 and every p ∈ (−∞, 0) ∪ (1, n). For p < 0, a disjoint-support
two-mode construction (tip tent plus bulk cosine mode) on thin ellipses produces a
two-dimensional strictly unstable subspace and lifts to all n ≥ 3 via thin cylinders
K± × [−R, R]n−2 as R → 0+ . In particular, for p < 2, the inequality holds on Ke2 if
and only if p ∈ [0, 1].
The remaining open case of the problem is thus isolated to pairs (K, L) ∈ Ken × Ken not both
in Ben , for n ≥ 3 and p ∈ (0, 1). All algebraic identities, exact rational witnesses, FLINT-Arb
interval enclosures, high-precision mpmath checks, and Lean 4.36.0 Init-only formalizations
of the algebraic and arithmetic certificates are archived in a public MIT-licensed repository.

1


1

Introduction and Main Results

Let K0n denote the class of convex bodies (compact convex sets with nonempty interior) in Rn
containing the origin in their interior, let Ken ⊂ K0n be the subclass of origin-symmetric convex
bodies (K = −K), and let Ben ⊂ Ken be the subclass of axis-aligned origin-symmetric boxes
Qn
n
n−1 ) be its support
i=1 [−ai , ai ] with ai > 0. For K ∈ K0 , let hK (u) = maxx∈K ⟨x, u⟩ (u ∈ S
n−1
function and let SK = Sn−1 (K, ·) be its surface area measure on S
(see Schneider [15]).
In his foundational work on the Brunn-Minkowski-Firey theory [10], Lutwak introduced for
every p ∈ R the Lp surface area measure dSp (K, u) = hK (u)1−p dSK (u) and the total Lp surface
area
Z
Sp (K) :=
hK (u)1−p dSK (u).
(1)
Sn−1

The functional Sp is positively homogeneous of degree n − p: Sp (λK) = λn−p Sp (K) for all λ > 0.
At the two classical endpoints p = 0 and p = 1, we recover
S0 (K) =

Z
Sn−1

hK (u) dSK (u) = n|K|

and

S1 (K) =

Z
Sn−1

dSK (u) = S(K),

where |K| is the n-dimensional volume and S(K) is the ordinary surface area. At both endpoints
p ∈ {0, 1}, the functional Sp (K)1/(n−p) is concave with respect to Minkowski addition on all of
K0n : for p = 0 this is the classical Brunn-Minkowski inequality for volume, and for p = 1 this is
the Brunn-Minkowski inequality for surface area (which follows from the Aleksandrov-Fenchel
inequality [15], and is an identity when n = 2).
It is therefore natural to ask whether the intermediate functionals Sp satisfy the corresponding
Brunn-Minkowski inequality
1

1

1

Sp (K + L) n−p ≥ Sp (K) n−p + Sp (L) n−p

(2)

for p ∈ (0, 1) (or for more general p < n). This question is posed explicitly as Problem 1.3
in the American Institute of Mathematics (AIM) problem list Symmetry and Convexity in
Geometric Inequalities [1], organized by K. J. Böröczky, G. Livshyts, and E. M. Werner, who ask
whether (2) holds for p ∈ [0, 1] and highlight the role of origin symmetry. Note that for p ≤ 1,
since 1 − p ≥ 0, the functional Sp extends continuously in the Hausdorff metric to all compact
convex sets containing the origin.
Relation to the literature. Inequality (2) sits at the intersection of two major research
programs in convex geometry. First, in the Lp -Brunn-Minkowski program initiated by Firey,
Lutwak [10], and Böröczky-Lutwak-Yang-Zhang [2, 3], one replaces ordinary Minkowski addition
by Lp -addition K +p L and studies concavity of volume |K|1/n (see Gardner [8], Saroglou [14],
Colesanti-Livshyts-Marsiglietti [6], Chen-Huang-Li-Liu [4], Putterman [13], and KolesnikovMilman [9]). In particular, BLYZ [2] proved the planar log-Brunn-Minkowski inequality for
Ke2 via a geometric comparison with mixed volumes and uniqueness for the planar logarithmic
Minkowski problem, whereas local-to-global arguments in [5, 6, 9, 13] study spectral gaps of the
Hilbert-Brunn-Minkowski operator. By contrast, (2) keeps ordinary (L1 ) Minkowski addition
K + L and replaces volume by the Lp surface area Sp (K) (which plays a central role in Lp
isoperimetric and Lp John ellipsoid theory [11, 12] and in the Lp Minkowski problem [10, 16]).
Second, (2) parallels Brunn-Minkowski inequalities for non-translation-invariant boundary or
variational functionals, such as electrostatic and p-capacities (Borell; Colesanti-Nyström-SalaniXiao-Yang-Zhang [7]). Unlike p-capacity, however, Sp (K) for p ∈ (0, 1) is strictly sensitive
to the position of the origin, which is why our planar proof of Theorem 1.1 does not follow
from the planar log-Brunn-Minkowski inequality of [2] and instead leads directly to a weighted
Sturm-Liouville and Picone spectral problem on S1 , while dropping origin symmetry destroys (2)
in every dimension (Theorem 1.2).
2


Table 1: Complete phase classification of the Brunn-Minkowski inequality (2) for Sp (p < n).
Class of bodies

Dimension

Valid range of p < n

Reference

General K0n
Origin-symmetric Ke2
Origin-symmetric boxes Ben
Origin-symmetric Ken

all n ≥ 2
n=2
all n ≥ 2
n≥3

{0, 1} only
[0, 1] (sharp)
[−2, 1] (sharp)
fails outside [0, 1]; holds at {0, 1};
(0, 1) open unless K, L ∈ Ben

Theorem 1.2
Theorems 1.1, 1.4
Theorem 1.3
Theorems 1.3, 1.4

In this paper, we completely resolve (2) in dimension n = 2 (both with and without origin
symmetry, and for all p < 2), establish the exact sharp threshold p ∈ [−2, 1] for axis-aligned
origin-symmetric boxes in every dimension n ≥ 2, and refute (2) in every dimension n ≥ 2 both
on K0n for all p ∈ (0, 1) and on Ken for all p ∈ (−∞, 0) ∪ (1, n). Table 1 summarizes the resulting
phase portrait.
We now state our four main theorems precisely. For K, L ∈ Ke2 , denote the maximal
radius of K about the origin (which coincides with its circumradius by origin symmetry) by
RK := maxθ∈S1 hK (θ), let Rmax (K, L) := max(RK , RL ), and define the scale-covariant L2
projective discrepancy between hK and hL by
∆(K, L) := min
2

where ∥f ∥2L2 (S1 ) =
i.e., L = αK.

R 2π
0


inf ∥hL − αhK ∥2L2 (S1 ) , inf ∥hK − βhL ∥2L2 (S1 )
α∈R
β∈R


,

(3)

f (θ)2 dθ. Note that ∆(K, L) = 0 if and only if hL = αhK for some α > 0,

Theorem 1.1 (Global planar proof, quantitative L2 stability, and non-smooth rigidity). For
every p ∈ [0, 1] and all K, L ∈ Ke2 ,
1

1

1

Sp (K + L) 2−p − Sp (K) 2−p − Sp (L) 2−p ≥
where

1−p
− 1−p
(2π) 2−p c0 (p) Rmax (K, L)−1 ∆(K, L)2 , (4)
4(2 − p)

12 − 12p − p2 4
, − (2 − p)
2−p
π

!

c0 (p) := max

>

1
6

for all p ∈ [0, 1].

(5)

In particular, (2) holds for every p ∈ [0, 1] and all K, L ∈ Ke2 (and by continuity for degenerate
origin-symmetric compact convex sets in R2 ). Moreover, for every p ∈ [0, 1), equality holds in (2)
for K, L ∈ Ke2 if and only if L = λK for some λ > 0.
The stability constant in (4) vanishes linearly as p → 1− , which is unavoidable: for any fixed
K, L ∈ Ke2 , the left-hand side of (4) is differentiable in p on [0, 1] and vanishes identically at
p = 1 (where S1 is the additive planar perimeter), so it is O(1 − p) as p → 1− . The proof of
Theorem 1.1 requires no reflection symmetry of K or L (only origin symmetry h(θ + π) = h(θ))
and combines two elementary, overlapping second-variation bounds: a√Liouville completing-thesquare and Wirtinger estimate strictly positive on [0, p1 ) with p1 = 4 3 − 6 ≈ 0.928203, and a
diameter-normalized Picone inequality strictly positive on (p2 , 1) with p2 = 2 − 4/π ≈ 0.726760,
overlapping on (p2 , p1 ) of width exceeding 0.2014 > 1/5.
Our second theorem shows that origin symmetry is strictly necessary in every dimension
n ≥ 2 and for every interior exponent p ∈ (0, 1): in fact, Sp is not even quasiconcave under
Minkowski symmetrization K 7→ (K − K)/2.
Theorem 1.2 (Complete refutation on K0n for all n ≥ 2 and p ∈ (0, 1)). For every dimension
n ≥ 2 and every p ∈ (0, 1), there exists a convex body K ∈ K0n (which may be chosen smooth
and strictly convex, or as a rational polytope) such that


Sp

K −K
2


3

< Sp (K),

(6)


and consequently
1

1

1

Sp (K + (−K)) n−p < Sp (K) n−p + Sp (−K) n−p .
Combining this with Theorems 1.3 and 1.4 below, for p < n, inequality (2) holds on K0n if and
only if p ∈ {0, 1}.
For concrete finite-arithmetic witnesses, we also construct an explicit family of rational-vertex
Pythagorean 6-gons in R2 and hexagonal prisms in Rn ; for instance, at p = 1/2 in R2 , an explicit
rational 6-gon built from the Pythagorean triple (200, 9999, 10001) (whose six vertices are listed in
Section 4) violates (2) by more than 1.25%, with ratio S1/2 (K − K)2/3 /(2S1/2 (K)2/3 ) ≈ 0.987406.
Our third theorem determines the exact range of p < n for axis-aligned origin-symmetric
boxes in all dimensions n ≥ 2. Boxes obey a strictly wider stability interval [−2, 1] than general
origin-symmetric bodies.
Theorem 1.3 (Exact all-dimension classification on axis-aligned boxes). Let n ≥ 2 and p < n.
Inequality (2) holds for all K, L ∈ Ben if and only if p ∈ [−2, 1]. Moreover:
1. For p ∈ [−2, 1), and for p = 1 with n ≥ 3, equality holds in (2) for K, L ∈ Ben if and only
if L = λK for some λ > 0.
2. For every p ∈ (−∞, −2) ∪ (1, n), inequality (2) fails on Ben . In particular, for K = [−2, 2] ×
[−1, 1] and L = [−1, 1] × [−2, 2]√in R2 , exact violations occur at p = −3 (1944 < 2304)
and at p = 3/2 (192 < 144 + 64 2).
Finally, we show that the extended range [−2, 0) enjoyed by boxes is an artifact of axis-aligned
polytopes: on general origin-symmetric bodies Ken , inequality (2) fails for every p < 0 in every
dimension n ≥ 2, matching the planar lower threshold p = 0 sharply.
Theorem 1.4 (Complete refutation on Ken for all n ≥ 2 and p ∈ (−∞, 0) ∪ (1, n)). For every
dimension n ≥ 2 and every p ∈ (−∞, 0) ∪ (1, n), there exist smooth strictly convex originsymmetric bodies K+ , K− ∈ Ken violating (2). Specifically, for every p < 0 and every n ≥ 2,
there exist K+ , K− ∈ Ken with


Sp
1

K+ + K−
2


< min Sp (K+ ), Sp (K− ) ,


1

(7)

1

which implies Sp (K+ + K− ) n−p < Sp (K+ ) n−p + Sp (K− ) n−p . In particular, for p < 2, inequality (2) holds on Ke2 if and only if p ∈ [0, 1].
Organization. Section 2 derives the exact planar first- and second-variation formulas and the ψform, Liouville, and curvature representations. Section 3 proves Theorem 1.1 (including Range I,
Range II, quantitative L2 stability, and non-smooth rigidity). Section 4 proves Theorem 1.2
analytically for all p ∈ (0, 1) (including smooth and rational-polytope witnesses in all dimensions
n ≥ 2) and constructs the explicit rational Pythagorean 6-gons and prisms. Section 5 proves
Theorem 1.3. Section 6 proves Theorem 1.4 via the disjoint-support two-mode construction
and small-R cylindrical lift. Section 7 documents the five-layer computational and Lean 4.36.0
verification suite, and Section 8 discusses the remaining higher-dimensional open problem (n ≥ 3,
p ∈ (0, 1), pairs (K, L) ∈ Ken × Ken not both in Ben ).

2

Planar Variational Formulas and Exact Identities

∞ (S1 ) denote the cone of smooth 2π-periodic functions h : R → (0, ∞) such that ρ(θ) :=
Let C+
∞ (S1 ) is the support function of a smooth strictly
h(θ) + h′′ (θ) > 0 for all θ. Each h ∈ C+
2
convex body K ∈ K0 with radius of curvature ρ, and K ∈ Ke2 if and only if h is π-periodic:

4


∞ (S1 ) and any p ∈ R, the planar L surface area (1) takes the
h(θ + π) = h(θ). For h ∈ C+
p
explicit form
Z
2π

Sp (h) =

h(θ)1−p h(θ) + h′′ (θ) dθ.

(8)


0

For any smooth 2π-periodic perturbation v ∈ C ∞ (S1 ), define the first and second variations at
h by
d2
d
Sp (h + sv),
Sp (h + sv),
Qh [v, v] := 2
gh (v) :=
ds s=0
ds s=0
and let Qh [v1 , v2 ] denote the associated symmetric bilinear form.
∞ (S1 ), v ∈ C ∞ (S1 ), and
Lemma 2.1 (Euler homogeneity and kernel invariance). Let h ∈ C+
p ∈ R \ {2}. Define the normalized Hessian quadratic form

Mh [v, v] := Qh [v, v] −

1 − p gh (v)2
.
2 − p Sp (h)

(9)

Then:
∞ (S1 ) with v = h − h , the function f (t) :=
1. For any path ht = (1 − t)hK + thL in C+
L
K
1

Sp (ht ) 2−p satisfies

1
− 1−p
Sp (ht ) 2−p Mht [v, v].
2−p

f ′′ (t) =

(10)

2. Euler’s homogeneity identities hold:
gh (h) = (2−p)Sp (h),

Qh [h, v] = (1−p)gh (v),

Qh [h, h] = (2−p)(1−p)Sp (h). (11)

3. The quadratic form Mh is invariant under radial shifts: for every λ ∈ R,
Mh [v − λh, v − λh] = Mh [v, v].
1

(12)
1

−1

1
Proof. Differentiating f (t) = Sp (ht ) 2−p gives f ′ (t) = 2−p
Sp (ht ) 2−p ght (v), and a second
2−p
differentiation immediately yields (10). Since Sp (µh) = µ Sp (h) for µ > 0, differentiating at
µ = 1 gives gh (h) = (2−p)Sp (h) and Qh [h, h] = (2−p)(1−p)Sp (h), while differentiating gµh (v) =
µ1−p gh (v) at µ = 1 gives Qh [h, v] = (1 − p)gh (v). Substituting (11) into Mh [v − λh, v − λh] gives

Mh [v − λh, v − λh] = Qh [v, v] − 2λ(1 − p)gh (v) + λ2 (2 − p)(1 − p)Sp (h)
1 − p gh (v) − λ(2 − p)Sp (h)
−
2−p
Sp (h)

2

= Qh [v, v] −

1 − p gh (v)2
= Mh [v, v].
2 − p Sp (h)

We now derive three equivalent representations of −Qh [v, v]/(1−p), which power Theorems 1.1
and 1.4.
∞ (S1 ),
Proposition 2.2 (Three representations of the planar second variation). Let h ∈ C+
∞
1
−p
−p/2
p/2
v ∈ C (S ), and p ∈ R \ {1}. Define ψ := h v and u := h
v = h ψ. Then

Qh [v, v] = (1 − p)

Z 2π h
0

i

− ph−p−1 ρ v 2 + 2h−p v(v + v ′′ ) dθ,

(13)

1
and the normalized energy Eh [v] := − 1−p
Qh [v, v] satisfies the following three identities:

Eh [v] =
Eh [v] =

Z 2π h
0

Z 2π
0

i

2hp (ψ ′ )2 − (2 − p)hp ψ 2 + p(1 − p)hp−2 (h′ )2 ψ 2 dθ,

"

2
u−
u′
h
2−p

 ′
h

p(2 − p)
2

Eh [v] = Eh [u] :=

Z 2π "
0

2

+

4(1 − p) ′ 2
(u ) − (2 − p)u2 dθ
2−p

ρ
p2
2(u ) − 2u + p u2 −
h
2
′ 2

(14)
#

2

5

 ′ 2
h

h

(p ̸= 2),

(15)

#
2

u

dθ.

(16)


Proof. Differentiating (8) twice with respect to s at s = 0 directly gives (13), and hence
Eh [v] =

Z 2π h
0

i

ph−p−1 (h + h′′ )v 2 − 2h−p v 2 − 2h−p vv ′′ dθ.

To obtain (14), write v = hp ψ, so v ′ = hp ψ ′ + php−1 h′ ψ and h−p v = ψ. Integrating the third
term by parts on S1 (where periodic boundary terms vanish) yields
−2

Z 2π
0

h−p vv ′′ dθ = 2
=2
=2

Z 2π
0

Z 2π
0

Z 2π
0

ψ ′ (hp ψ ′ + php−1 h′ ψ) dθ
hp (ψ ′ )2 dθ + p
′ 2

h (ψ ) dθ − p
p

Z 2π
0

hp−1 h′ (ψ 2 )′ dθ

Z 2π h

i

hp−1 h′′ + (p − 1)hp−2 (h′ )2 ψ 2 dθ.

0

Adding ph−p−1 (h + h′′ )v 2 − 2h−p v 2 = (p − 2)hp ψ 2 + php−1 h′′ ψ 2 cancels php−1 h′′ ψ 2 identically
and gives (14).
′ 
Next, substitute ψ = h−p/2 u into (14). Since ψ ′ = h−p/2 u′ − p2 hh u , we obtain
′ 2

2h (ψ ) + p(1 − p)h
p

p−2

h′
(h ) ψ = 2(u ) − 2p uu′ +
h
′ 2

′ 2

2

p2
+ p(1 − p)
2

p(2 − p)
h′
= 2(u ) − 2p uu′ +
h
2
′ 2

!

 ′ 2
h

h

h′
h

2

u2

u2 .

(17)

′

Completing the square in hh u (for p ̸= 2) gives
h′
p(2 − p)
2(u ) − 2p uu′ +
h
2
′ 2

 ′ 2
h

h

p(2 − p)
u =
2
2

2
u−
u′
h
2−p

 ′
h

2

+

4(1 − p) ′ 2
(u ) ,
2−p

and subtracting (2 − p)hp ψ 2 = (2 − p)u2 yields (15).
′
′
Finally, integrating −2p hh uu′ = −p hh (u2 )′ by parts in (17) gives
−p

Z 2π
0

2π
h′ 2 ′
(u ) dθ = p
h
0

h′′
−
h

Z

 ′ 2 !
h

h

′

u2 dθ.
′′

2

Combining this with p(2−p)
( hh )2 u2 −(2−p)u2 and noting that p+p hh = p hρ and p(2−p)
−p = − p2
2
2
yields (16).

3

Proof of Theorem 1.1: Planar Origin-Symmetric Bodies

We establish two overlapping spectral lower bounds for Eh [v] on π-periodic smooth support
∞ (S1 ). Neither lemma assumes any reflection symmetry of h.
functions h ∈ C+
√
∞ (S1 ) and
Lemma 3.1 (Range I bound: p ∈ [0, 1), strictly positive on [0, 4 3 − 6)). Let h ∈ C+
∞
1
v ∈ C (S ) be π-periodic, and let p ∈ [0, 1). If
(I)
ℓh (v) :=

then
Eh [v] ≥

Z 2π
0

h(θ)−p/2 v(θ) dθ = 0,

12 − 12p − p2
2−p

Z 2π
0

h(θ)−p v(θ)2 dθ.

√
In particular, the coefficient is strictly positive on [0, p1 ), where p1 := 4 3 − 6 ≈ 0.928203.
6

(18)


Proof. Set u := h−p/2 v. Then u is smooth, π-periodic, and has zero mean: 02π u(θ) dθ = 0.
P
Expanding u in its Fourier series u(θ) = k∈Z\{0} c2k e2ikθ (only nonzero even harmonics appear
by π-periodicity and zero mean), Wirtinger’s inequality gives
R

Z 2π
0

′

u (θ) dθ = 2π
2

X

(2k) |c2k | ≥ 4 · 2π
2

2

k̸=0

X

|c2k | = 4
2

Z 2π

k̸=0

u(θ)2 dθ.

0

In identity (15), the first integrand term is nonnegative because p(2−p)/2 ≥ 0, and the coefficient
4(1−p)
2−p is positive for p ∈ [0, 1). Applying Wirtinger’s inequality gives
12 − 12p − p2 2π −p 2
h v dθ.
2−p
0
0
√
√
The quadratic 12 − 12p − p2 has positive root p1 = −6 + 48 = 4 3 − 6.
Eh [v] ≥


16(1 − p)
− (2 − p)
2−p

 Z 2π

Z

u2 dθ =

∞ (S1 ) and
Lemma 3.2 (Range II bound: p ∈ [0, 1), strictly positive on (2 − 4/π, 1)). Let h ∈ C+
∞
1
v ∈ C (S ) be π-periodic, and let p ∈ [0, 1). If
(II)
ℓh (v) :=

then
Eh [v] ≥


Z 2π
0

v(θ) dθ = 0,

4
− (2 − p)
π

 Z 2π

h(θ)−p v(θ)2 dθ.

(19)

0

In particular, the coefficient is strictly positive on (p2 , 1), where p2 := 2 − 4/π ≈ 0.726760.
Proof. Let K ∈ Ke2 be the origin-symmetric convex body with support function h, and let
R := RK = maxx∈K ∥x∥ = maxθ∈S1 h(θ). Choose x0 ∈ K with ∥x0 ∥ = R. By origin symmetry,
−x0 ∈ K, so the segment [−x0 , x0 ] is contained in K, while K ⊂ BR (0). Rotating coordinates
R
(II)
in R2 (which leaves Eh [v], ℓh (v), and h−p v 2 invariant) so that x0 = (R, 0), the inclusions
[−Re1 , Re1 ] ⊂ K ⊂ BR (0) give
R| cos θ| ≤ h(θ) ≤ R

for all θ ∈ S1 .

(20)

Since 0 ≤ cos θ ≤ 1 on [−π/2, π/2] and p ∈ [0, 1), it follows from (20) that
Rp cos θ ≤ Rp (cos θ)p ≤ h(θ)p ≤ Rp

for all θ ∈ [−π/2, π/2].

(21)

Now let ψ := h−p v and set ψ̃(θ) := ψ(θ) − ψ(0) on [−π/2, π/2]. Since ψ̃ is smooth with
ψ̃(0) = 0, we have ψ̃(θ) = O(θ) as θ → 0, so cosθ θ ψ̃(θ)2 → 0 as θ → 0, while cos(±π/2) = 0.
Integrating by parts on (0, π/2] gives the Picone identity
0≤

Z π/2
0

ψ̃(θ)
cos θ ψ̃ ′ (θ) −
θ

!2

dθ =
=

d
since dθ


cos θ
θ


cos θ 2 ′ cos θ 2
cos θ(ψ̃ ) −
(ψ̃ ) + 2 ψ̃ dθ
θ
θ

Z π/2 
0

Z π/2
0


′ 2

′ 2

cos θ(ψ̃ ) dθ −

Z π/2
0

sin θ 2
ψ̃ dθ,
θ

θ
θ
= − sinθ θ − cos
cancels cos
identically and both boundary terms vanish. Applying
θ2
θ2

the same identity to θ 7→ ψ̃(−θ) on [0, π/2] and summing over [−π/2, 0] and [0, π/2] yields
sin θ
2
cos θ ψ (θ) dθ ≥
(ψ(θ) − ψ(0))2 dθ ≥
π
−π/2
−π/2 θ

Z π/2

′

2

Z π/2

Z π/2
−π/2

(ψ(θ) − ψ(0))2 dθ,

where we used sinθ θ ≥ π2 on [−π/2, π/2] (by concavity of sin on [0, π/2]).
7


By π-periodicity of h and ψ, the condition
this with (21), we obtain
Z π/2

h(θ)p ψ ′ (θ)2 dθ ≥ Rp

−π/2

≥
≥

Z π/2

2
R
π

2
=
π

−π/2

0

v dθ = 0 implies

R π/2

p
−π/2 h ψ dθ = 0. Combining

cos θ ψ ′ (θ)2 dθ

−π/2
Z π/2
p

−π/2
Z π/2
2

π

R 2π

(ψ(θ) − ψ(0))2 dθ

h(θ)p (ψ(θ) − ψ(0))2 dθ

Z π/2

h ψ dθ + ψ(0)
p

−π/2

2

2

Z π/2

!
p

h dθ
−π/2

2
≥
π

Doubling the interval by π-periodicity gives 02π hp (ψ ′ )2 dθ ≥ π2
nonnegative third term p(1 − p)hp−2 (h′ )2 ψ 2 ≥ 0 in (14) yields
R


Eh [v] ≥ 2 ·

2
− (2 − p)
π

 Z 2π
0

hp ψ 2 dθ =


4
− (2 − p)
π

Z π/2

h(θ)p ψ(θ)2 dθ.

−π/2

R 2π p 2
0 h ψ dθ. Dropping the
 Z 2π

h−p v 2 dθ.

0

Proof of Theorem 1.1. First verify the uniform lower bound c0 (p) > 1/6 in (5). For p ∈
[0, 9/10], the decreasing quadratic 12 − 12p − p2 attains its minimum at p = 9/10, where
12 − 12(9/10) − (9/10)2 = 39/100, so
12 − 12p − p2
39/100
39
1
≥
=
> .
2−p
2
200
6
For p ∈ [9/10, 1], since π < 60/19 ≈ 3.15789, we have
4 11
19 11
1
4
− (2 − p) ≥ −
>
−
= .
π
π 10
15 10
6
√
(In fact, p2 = 2 − 4/π < 0.727 < 0.928 < 4 3 − 6 = p1 , so the two strictly positive intervals
overlap with width p1 − p2 > 0.201 > 1/5.)
Now fix p ∈ [0, 1) and let K, L ∈ Ke2 be smooth and strictly convex, with π-periodic support
∞ (S1 ). Let h := (1 − t)h + th for t ∈ [0, 1], v := h − h , and
functions hK , hL ∈ C+
t
K
L
L
K
1

(I)

(II)

f (t) := Sp (ht ) 2−p . Choose ℓht = ℓht if Range I achieves the maximum in (5), and ℓht = ℓht
otherwise. Since ht > 0, we have ℓht (ht ) > 0, so we may set λ(t) := ℓht (v)/ℓht (ht ) and
ṽt := v − λ(t)ht , which satisfies ℓht (ṽt ) = 0.
By Lemma 2.1, Mht [v, v] = Mht [ṽt , ṽt ]. Since p ∈ [0, 1), the rank-one term in (9) satisfies
2

1−p ght (ṽt )
2−p Sp (ht )

≥ 0, so
−Mht [v, v] = −Qht [ṽt , ṽt ] +

1 − p ght (ṽt )2
≥ (1 − p)Eht [ṽt ].
2 − p Sp (ht )

Applying Lemma 3.1 or Lemma 3.2 (whichever achieves c0 (p)) and noting ht (θ) ≤ Rmax :=
Rmax (K, L) for all θ and t ∈ [0, 1], we obtain
−Mht [v, v] ≥ (1 − p)c0 (p)

Z 2π
0

−p
ht (θ)−p ṽt (θ)2 dθ ≥ (1 − p)c0 (p)Rmax
∥ṽt ∥2L2 (S1 ) .

Write ṽt explicitly in terms of hK and hL :
ṽt = (hL − hK ) − λ(t) (1 − t)hK + thL = a(t)hL − b(t)hK ,


8


where a(t) := 1 − λ(t)t and b(t) := 1 + λ(t)(1 − t). Observe the exact convex-combination identity
(1 − t)a(t) + tb(t) = (1 − t)(1 − λ(t)t) + t(1 + λ(t)(1 − t)) = 1.
Since t ∈ [0, 1], it follows that max(|a(t)|, |b(t)|) ≥ 1. If |a(t)| ≥ 1, then ∥ṽt ∥L2 = |a(t)|∥hL −
(b(t)/a(t))hK ∥L2 ≥ inf α ∥hL −αhK ∥L2 ; if |b(t)| ≥ 1, then ∥ṽt ∥L2 = |b(t)|∥hK −(a(t)/b(t))hL ∥L2 ≥
inf β ∥hK − βhL ∥L2 . In both cases,
∥ṽt ∥2L2 (S1 ) ≥ ∆(K, L)2

for every t ∈ [0, 1].

Next, every convex body Kt = (1 − t)K + tL satisfies Kt ⊂ BRmax (0), so hKt ≤ Rmax and its
perimeter obeys S1 (Kt ) ≤ S1 (BRmax (0)) = 2πRmax . Therefore
Sp (ht ) =
− 1−p
2−p

and hence Sp (ht )
t ∈ [0, 1],

Z
S1

− 1−p
2−p

≥ (2π)

1−p
2−p
h1−p
Kt dSKt ≤ Rmax · 2πRmax = 2πRmax ,
−(1−p)

Rmax

−f ′′ (t) ≥ A :=

. Substituting these bounds into (10) gives, for every

1−p
− 1−p
−1
∆(K, L)2 .
(2π) 2−p c0 (p) Rmax
2−p

(22)

Integrating (22) against the midpoint Green’s kernel 12 min(t, 1 − t) on [0, 1] (noting
t) dt = 1/4) yields

1
1
f (1/2) − f (0) + f (1) =
2
2

Z 1
0

min(t, 1 − t) − f ′′ (t) dt ≥


1

R1

0 min(t, 1 −

A
.
8

1

Multiplying by 2 and using 2f (1/2) = 2Sp ((K + L)/2) 2−p = Sp (K + L) 2−p establishes (4) for
all smooth strictly convex K, L ∈ Ke2 .
To pass to arbitrary (possibly non-smooth) K, L ∈ Ke2 , approximate hK and hL by convolving
with a standard smooth even nonnegative mollifier on S1 and adding 1/m, yielding sequences
∞ (S1 ) converging uniformly to h , h as m → ∞.
Km , Lm ∈ Ke2 with support functions in C+
K
L
1−p
1−p
1
Since 1 − p ≥ 0, hKm → hK uniformly on S and SKm ⇀ SK weakly, so Sp (Km ) → Sp (K)
(and similarly for Lm and Km + Lm ). Moreover Rmax (Km , Lm ) → Rmax (K, L) > 0 and
∆(Km , Lm ) → ∆(K, L) because inf α ∥hL − αhK ∥22 = ∥hL ∥22 − ⟨hL , hK ⟩2 /∥hK ∥22 is continuous
in L2 (S1 ) on nonzero functions. Passing to the limit m → ∞ yields (4) for all K, L ∈ Ke2 and
p ∈ [0, 1), while at p = 1 both sides of (4) vanish identically.
Finally, for p ∈ [0, 1) and K, L ∈ Ke2 , equality in (2) forces ∆(K, L) = 0 by (4). Hence
hL = αhK in L2 (S1 ), and by continuity of support functions hL (θ) = αhK (θ) for all θ ∈ S1 .
Since hK , hL > 0, we have α > 0, so L = αK. Conversely, L = λK (λ > 0) trivially gives
equality by (2 − p)-homogeneity of Sp .

4

Proof of Theorem 1.2: Refutation on K0n

We prove Theorem 1.2 in two complementary ways: first an analytic proof valid simultaneously
for every p ∈ (0, 1) and every n ≥ 2 (yielding both smooth strictly convex bodies and rational
polytopes), and second an explicit family of rational-vertex Pythagorean 6-gons and hexagonal
prisms giving concrete finite-arithmetic counterexamples.

4.1

Analytic proof for all p ∈ (0, 1) and n ≥ 2

For b ∈ (0, 1), let Eb := {(x, y) ∈ R2 : x2 + y 2 /b2 ≤ 1} ∈ Ke2 . Its support function and radius of
curvature are
hb (θ) =

p

cos2 θ + b2 sin2 θ,

ρb (θ) = hb (θ) + h′′b (θ) =
9

b2
> 0.
hb (θ)3


Consider the odd (π-antiperiodic) two-mode perturbation v(θ) = a1 cos θ + a3 cos(3θ), and let
Kε have support function hε := hb + εv. For fixed b > 0 and (a1 , a3 ), we have hε > 0 and
ρε = ρb + ε(v + v ′′ ) > 0 for all sufficiently small |ε|, so Kε ∈ K02 . Because v(θ + π) = −v(θ) while
hb (θ + π) = hb (θ), the reflection −Kε has support function h−Kε = hb − εv, so (Kε − Kε )/2 = Eb
and Sp (−Kε ) = Sp (Kε ). Moreover, by parity, ghb (v) = 0, hence
Sp (Kε ) = Sp (Eb ) +

ε2
Qhb [v, v] + O(ε3 )
2

(ε → 0).

(23)

Write Qhb [a1 cos θ + a3 cos 3θ] = Q11 a21 + 2Q13 a1 a3 + Q33 a23 .
Lemma 4.1 (Asymptotics of the odd-mode 2 × 2 Hessian). For every p ∈ (0, 1), as b → 0+ :
Q11 (b; p) = O(b1−p ) → 0,


√
3−p
π
Γ
16 p(1 − p)
2

 > 0,
lim Q13 (b; p) =
4−p
4−p
b→0+
Γ

(24)
(25)

2

lim Q33 (b; p) = −16(1 − p)

Z 2π

b→0+

0

| cos θ|−p cos2 (3θ) dθ ∈ (−∞, 0).

(26)

Proof. Let v1 (θ) = cos θ and v3 (θ) = cos 3θ, so v1 + v1′′ = 0 and v3 + v3′′ = −8v3 . By the polarized
form of (13),
Q11 (b; p) = −p(1 − p)b

2

Q13 (b; p) = (1 − p)
Q33 (b; p) = (1 − p)

Z 2π

Z 2π h
0

Z 2π h
0

0

h−p−4
cos2 θ dθ,
b
i

− pb2 h−p−4
cos θ cos 3θ − 8h−p
b
b cos θ cos 3θ dθ,
i

2
− pb2 h−p−4
cos2 (3θ) − 16h−p
b
b cos (3θ) dθ.

R
2 2π −p−4

To estimate I(b; p) := b √0 hb
cos2 θ dθ = 4b2 0 h−p−4
cos2 θ dθ, split [0, π/2] at π/4. √
On
b
2
1−p
[0, π/4], hb ≥ cos θ ≥ 1/ 2, so the integral is O(b ) = o(b ). On [π/4, π/2],√sin θ ≥ 1/ 2.
Substitute u = (cos θ)/b. As θ increases from π/4 to π/2, u√decreases from 1/( 2 b) to 0, and
du = −(sin θ/b) dθ, that is, dθ = −b du/ sin θ with sin θ = 1 − b2 u2 . Reversing the limits
of

2
2
2
2
2
2
2
2
integration absorbs the minus sign. Since also cos θ = b u and hb = b u + (1 − b u ) , we
obtain
Z π/2
Z 1/(√2 b)
u2 du
−p−4
2
2
1−p
b
hb
cos θ dθ = b
√
(p+4)/2
π/4
0
1 − b2 u2 u2 + 1 − b2 u2
√ 1−p Z ∞
u2
du = O(b1−p ),
≤ 2b
(u2 + 1/2)(p+4)/2
0
R π/2

because both occurrences of 1 − b2 u2 = sin2 θ are at least 1/2 on the range of integration, and
where the u-integral converges because u2 /(u2 + 1/2)(p+4)/2 ∼ u−p−2 as u → ∞ and p > 0. This
proves (24).
Since cos 3θ = cos θ(4 cos2 θ − 3) with |4 cos2 θ − 3| ≤ 3, we have | cos θ cos 3θ| ≤ 3 cos2 θ and
cos2 (3θ) ≤ 9 cos2 θ. Hence the curvature terms in both Q13 and Q33 are bounded by multiples
of I(b; p) = O(b1−p ) → 0. In the remaining terms, hb (θ) ≥ | cos θ| and hb (θ) → | cos θ| pointwise,
while | cos θ|−p cos2 θ = | cos θ|2−p ≤ 1. By the dominated convergence theorem,
lim Q33 (b; p) = −16(1 − p)

Z 2π

b→0+

0

| cos θ|−p cos2 (3θ) dθ ∈ (−∞, 0),

proving (26), and
lim Q13 (b; p) = −32(1 − p)

b→0+

Z π/2
0

10

4(cos θ)4−p − 3(cos θ)2−p dθ.


Using the Beta/Wallis recursion

R π/2


lim Q13 (b; p) = −32(1 − p) −

b→0+

(cos θ)α+2 dθ = α+1
α+2

R π/2

α
0 √(cos θ) dθ at α = 2 − p and the
R π/2
p
2−p dθ = π Γ((3−p)/2) , we obtain
identity 4 3−p
4−p − 3 = − 4−p , together with 0 (cos θ)
2 Γ((4−p)/2)
0

p
4−p


√
3−p
 √π Γ 3−p
π
Γ
16 p(1 − p)
2
2
 =
 > 0.


2Γ

4−p

4−p
2

Γ

4−p
2

Proof of Theorem 1.2. Fix p ∈ (0, 1). By Lemma 4.1,
lim Q11 (b; p) Q33 (b; p) − Q13 (b; p)

2

b→0+

=−


2

lim Q13 (b; p)

b→0+

< 0.

Pick b > 0 small enough that Q33 (b; p) < 0 and Q11 Q33 − Q213 < 0. Setting a1 = 1 and
a3 = −Q13 /Q33 gives Qhb [v, v] = Q11 − Q213 /Q33 > 0. By (23), choosing ε > 0 sufficiently small
gives a smooth strictly convex body K := Kε ∈ K02 with Sp ((K − K)/2) = Sp (Eb ) < Sp (K),
proving (6) for n = 2.
For any n ≥ 3, consider the cylinder PR := K × [−R, R]n−2 ∈ K0n (R > 0). Then (PR −
PR )/2 = ((K − K)/2) × [−R, R]n−2 . The boundary of PR decomposes into the lateral boundary
(∂K) × [−R, R]n−2 (with normals in S1 × {0}n−2 ) and 2(n − 2) flat end-caps of (n − 1)-volume
|K|(2R)n−3 at support distance R from the origin. Hence


Sp(n) (PR ) = (2R)n−2 Sp(2) (K) + 2(n − 2)|K| (2R)n−3 R1−p = (2R)n−2 Sp(2) (K) + (n − 2)|K| R−p .
(27)
Since p > 0, we have R−p → 0 as R → ∞, so
(2)

(n)

lim

R→∞

Sp ((PR − PR )/2)
(n)

Sp (PR )

=

Sp ((K − K)/2)
(2)

Sp (K)

< 1.

Choosing R sufficiently large yields K0 := PR ∈ K0n (or K0 := Kε when n = 2) satisfying the
strict inequality Sp ((K0 − K0 )/2) < Sp (K0 ).
To obtain both smooth strictly convex witnesses and rational-polytope witnesses for every
n ≥ 2 and every p ∈ (0, 1), observe that since p < 1, the functional Sp is Hausdorff-continuous on
n−1 ) and S
K0n (as h1−p
M varies weakly continuously in the Hausdorff
M varies continuously in C(S
metric [15]), and Minkowski symmetrization M 7→ (M −M )/2 is Hausdorff-continuous. Therefore
the strict inequality (6) persists on a Hausdorff neighborhood of K0 in K0n :
• Smooth strictly convex witness: Convolving hK0 on SO(n) with a smooth nonnegative
mollifier supported in a small neighborhood of the identity produces a smooth body
Mη ∈ K0n close to K0 (see [15], Section 3.4), and then adding a small Euclidean ball δB2n
∞ arbitrarily close to K
yields a smooth strictly convex body Mη,δ = Mη + δB2n ∈ K0n ∩ C+
0
in Hausdorff distance, hence satisfying (6).
• Rational-polytope witness: Polytopes with rational vertices are Hausdorff-dense in K0n (for
instance, taking the convex hull of a finite rational η-net of ∂K0 for sufficiently small η > 0
preserves 0 ∈ int(P ) and converges to K0 in Hausdorff metric), so any sufficiently fine
rational polytope P ∈ K0n satisfies (6).
Since Sp (−M ) = Sp (M ) and n − p > 0, raising (6) to the power 1/(n − p) and multiplying by 2
1

1

1

gives Sp (M + (−M )) n−p < Sp (M ) n−p + Sp (−M ) n−p .
Finally, for p ∈ {0, 1}, (2) holds on K0n by the classical Brunn-Minkowski inequalities for
volume and surface area. For p ∈ (−∞, 0) ∪ (1, n), Theorem 1.4 refutes (2) already on Ken ⊂ K0n .
Hence, for p < n, inequality (2) holds on K0n if and only if p ∈ {0, 1}.
11


4.2

Explicit rational Pythagorean 6-gons and hexagonal prisms

To provide concrete, self-contained finite-arithmetic counterexamples for Theorem 1.2, fix an
integer k ≥ 2 and the rational Pythagorean unit vector components
2k
k2 − 1
,
c
=
,
s2 + c2 = 1.
k2 + 1
k2 + 1
Define six unit outer normals u0 = (1, 0), u1 = (s, c), u2 = (−s, c), u3 = (−1, 0), u4 = (−s, −c),
u5 = (s, −c), and for rational parameters α1 , δ ∈ Q with 0 < δ < 2 and α1 > sδ, set the six
positive edge lengths
δ
δ
δ
δ
w0 = α1 − sδ, w1 = 1 + , w2 = 1 − , w3 = α1 + sδ, w4 = 1 − , w5 = 1 + .
2
2
2
2
P5
The Minkowski closure condition j=0 wj uj = (0, 0) holds identically (formalized in Lean as
pyth_6gon_closure_x and pyth_6gon_closure_y). Tracing the counterclockwise boundary
edges ej = wj (−uj,y , uj,x ) starting from (0, 0) yields a closed convex 6-gon with vertices qj =
Pj
m=0 em (j = 0, . . . , 5, q5 = (0, 0)). Centering its axis-aligned bounding box at the origin via
cx = (maxj qj,x + minj qj,x )/2, cy = (maxj qj,y + minj qj,y )/2, and then translating horizontally
by a shift (t, 0) with t ∈ Q gives the vertices vj = qj − (cx , cy ) + (t, 0). Because s, c, α1 , δ ∈ Q,
every edge length wj and every edge vector ej is rational, hence so are the partial sums
qj , the center (cx , cy ) and the vertices vj . This yields the exact rational-vertex convex 6-gon
K = conv{v0 , . . . , v5 } ∈ K02 (whenever all six support values hj = ⟨vj , uj ⟩ > 0), whose Minkowski
symmetrization (K −K)/2 shares the same six normals with averaged edge lengths (wj +wj+3 )/2
and support values (hj √
+ hj+3 )/2. The rationality of α1 and δ cannot be dropped: for k = 2,
δ = 1, t = 0 and α1 = 2, √
all inequalities above hold and all six support values are positive,
but the vertical edge w0 = 2 − 4/5 is irrational and so cannot join two vertices with rational
coordinates.
For the concrete parameter choice k = 100 (s = 200/10001, c = 9999/10001), α1 = 1/50,
δ = 9/10, and t = 9/10, the six edge lengths are


1001 29 11 19001 11 29
(w0 , w1 , w2 , w3 , w4 , w5 ) =
,
,
,
,
,
,
500050 20 20 500050 20 20
and the six explicit rational vertices are


189999
1001
90027
30001
9981
19001
v0 =
,
,
v1 =
,
,
v2 = −
,
,
100010 1000100
200020 1000100
100010 1000100


19001
90027
30001
189999
1001
9981
v3 = −
, −
, v4 =
, −
, v5 =
, −
.
100010
1000100
200020
1000100
100010
1000100
This rational 6-gon violates (2) by more than 1.25% at p = 1/2:
s=

S1/2 (K − K)2/3
≈ 0.987406381654615 < 1.
2 S1/2 (K)2/3
Using (27), the hexagonal prism PR = K × [−R, R]n−2 with R = 20 gives an explicit rationalpolytope violation at p = 1/2 in dimensions n = 3, 4, 5 (for n = 5, ratio ≈ 0.997577304713854 <
1). Additional rational parameters certified in Layer 1 cover p ∈ {1/10, 1/4, 1/2, 3/4, 9/10} in
R2 and p ∈ {1/4, 1/2, 3/4} in R3 , R4 , R5 .

5

Proof of Theorem 1.3: Exact All-Dimension Box Classification

For an axis-aligned origin-symmetric box K(a) = ni=1 [−ai , ai ] ∈ Ben (a = (a1 , . . . , an ) ∈ Rn>0 ),
Q
the two facets orthogonal to ±ei each have (n − 1)-volume 2n−1 j̸=i aj and support value ai , so
Q



Sp (K(a)) = 2 F (a),
n

n
X

aj
a−p
i

j=1

i=1

F (a) := 
12



n
Y

!

.


1

Since K(a) + K(b) = K(a + b) and G(a) := F (a) n−p is positively homogeneous of degree 1 on
the convex cone Rn>0 , superadditivity G(a + b) ≥ G(a) + G(b) is equivalent to concavity of G on
Rn>0 , which is equivalent to −∇2 G(a) ⪰ 0 for all a ∈ Rn>0 .
P
Set W := ni=1 a−p
and define the probability weight vector µ = (µ1 , . . . , µn ) ∈ ∆◦n := {x ∈
i
P
n
n
R>0 : i=1 xi = 1} by µi := a−p
i /W . Direct differentiation gives
−p2 µi µj + δij − 1 + p(p + 1)µi
∂ 2 log F
=
.
∂ai ∂aj
ai aj

1 − pµi
∂ log F
=
,
∂ai
ai


Let Da := diag(a1 , . . . , an ), c := 1 − pµ (where 1 = (1, . . . , 1)T ), and
H(µ, p) := In − p(p + 1) diag(µ) + p2 µµT .

(28)

1
2
2
T
Since n−p
G ∇ G = ∇ log F + n−p (∇ log F )(∇ log F ) , conjugating by Da yields

M (µ, p) := −Da


n−p 2
1
∇ G(a) Da = H(µ, p) −
ccT .
G(a)
n−p


(29)

Lemma 5.1 (Cauchy-Schwarz reduction to H(µ, p)). For every n ≥ 2, p < n, and µ ∈ ∆◦n , we
have H(µ, p)1 = c, 1T H(µ, p)1 = n − p > 0, and:
1. M (µ, p) ⪰ 0 if and only if H(µ, p) ⪰ 0.
2. If H(µ, p) ≻ 0, then ker M (µ, p) = span{1}, so xT M (µ, p)x > 0 for all x ∈
/ span{1}.
Proof. Since nj=1 µj = 1, the i-th entry of H1 is 1 − p(p + 1)µi + p2 µi = 1 − pµi = ci , and hence
P
1
1T H1 = 1T c = ni=1 (1 − pµi ) = n − p > 0. If M ⪰ 0, then H = M + n−p
ccT ⪰ 0 immediately.
n
Conversely, if H ⪰ 0, then for every x ∈ R the Cauchy-Schwarz inequality for the positive
semidefinite form ⟨u, v⟩H = uT Hv gives
P

(cT x)2 = (1T Hx)2 ≤ (1T H1)(xT Hx) = (n − p)(xT Hx),
T

2

x)
so xT M x = xT Hx − (cn−p
≥ 0. If H ≻ 0, equality in Cauchy-Schwarz holds if and only if
x ∈ span{1}.

Proof of Theorem 1.3. Let α := p(p + 1) and D := In − α diag(µ) with diagonal entries di :=
1 − αµi , so H(µ, p) = D + p2 µµT .
Sufficiency (p ∈ [−2, 1]). For p ∈ [−2, 1], we have α = 2 − (1 − p)(p + 2) ≤ 2. Since µi > 0 and
Pn
i=1 µi = 1, at most one coordinate (after relabeling, i = 1) can satisfy αµi > 1.
Case 1: di ≥ 0 for all i = 1, . . . , n. Then D ⪰ 0 and p2 µµT ⪰ 0, so H ⪰ 0. Moreover, if
p ∈ (−2, 1), then α < 2, so at most one di can vanish (and only when α > 1, hence p ̸= 0); if
P
d1 = 0 and di > 0 for i ≥ 2, then xT Hx = i≥2 di x2i + p2 (µT x)2 = 0 forces x2 = · · · = xn = 0
P
and µ1 x1 = 0, hence x = 0. The same holds at p = 1 for n ≥ 3 (since α = 2 and ni=1 µi = 1
with n ≥ 3 positive summands implies at most one µi = 1/2) and at p = −2 unless n = 2 and
µ1 = µ2 = 1/2. Thus H ≻ 0 everywhere in Case 1 except at (n = 2, p = 1) and at the single
point (n = 2, p = −2, µ = (1/2, 1/2)).
Case 2: d1 < 0. Write t := µ1 . Then αt > 1, so α > 1 (hence p ̸= 0) and t > 1/α ≥ 1/2.
P
Consequently ni=2 µi = 1 − t < 1/2 ≤ 1/α, so di = 1 − αµi > 0 for every i ≥ 2. Therefore D
has exactly one negative eigenvalue (d1 < 0) and n − 1 positive eigenvalues. By the Cauchy
interlacing theorem, the positive rank-one update H = D + p2 µµT has at least n − 1 positive
eigenvalues, so H ⪰ 0 if and only if det H ≥ 0, and H ≻ 0 if and only if det H > 0. By the
matrix determinant lemma,
det H = det(D) 1 + p

2

n
X
µ2
i

i=1

13

di

!

.


Since det(D) = d1

i=2 di < 0, we have det H ≥ 0 (respectively > 0) if and only if

Qn

n
X
p2 µ2i
p2 t2
≥0
−1−
αt − 1
1 − αµi
i=2

(respectively > 0).

(30)

2

u
On the interval [0, 1 − t] ⊂ [0, 1/α), the function ϕ(u) := 1−αu
satisfies ϕ(0) = 0 and ϕ′′ (u) =
µi
2
> 0. By strict convexity and ϕ(0) = 0, for every i ≥ 2 we have ϕ(µi ) ≤ 1−t
ϕ(1 − t), with
(1−αu)3
strict inequality whenever n ≥ 3 (since 0 < µi < 1 − t). Summing over i = 2, . . . , n yields
n
X

µ2i
(1 − t)2
≤
,
1 − αµi
1 − α(1 − t)
i=2

(31)

with strict inequality whenever n ≥ 3. Substituting (31) into (30) and applying the exact rational
identity (verified in Lean as box_det_lemma_factorization_int)
(1 − p) 1 − p2 t(1 − t)
p2 t2
p2 (1 − t)2
,
−1−
=
αt − 1
1 − α(1 − t)
(αt − 1) 1 − α(1 − t)


(32)

together with the sum-of-squares identity 4 1 − p2 t(1 − t) = (4 − p2 ) + p2 (1 − 2t)2 , we see that for
p ∈ [−2, 1] the right-hand side of (32) is nonnegative, and strictly positive whenever p ∈ [−2, 1)
(since 1 − p > 0 and either 4 − p2 > 0 or p = −2 with t > 1/2 =⇒ (1 − 2t)2 > 0). For p = 1
and n ≥ 3, inequality (31) is strict while (32) equals 0, so (30) is again strictly positive.
Hence H(µ, p) ⪰ 0 for all µ ∈ ∆◦n and p ∈ [−2, 1], so by Lemma 5.1, G is concave on Rn>0 .
Moreover, for p ∈ (−2, 1) and for (p = 1, n ≥ 3), we have H ≻ 0 everywhere on ∆◦n , so along any
non-radial line segment a(s) = (1 − s)a + sb (where b is not a scalar multiple of a), the vector
−1
d2
Da(s)
(b − a) is never parallel to 1, giving ds
2 G(a(s)) < 0 for all s ∈ [0, 1] and strict inequality
in (2). For p = −2 and n = 2, H ≻ 0 everywhere except on the single ray a1 = a2 , which a
d2
non-radial segment meets at most once; thus ds
2 G(a(s)) < 0 for all but at most one s ∈ [0, 1],
which still forces strict inequality.


Necessity (p ∈ (−∞, −2)∪(1, n)). For p ∈ (−∞, −2)∪(1, n), we have 2−α = (1−p)(p+2) < 0.
Consider a = (1, 1, R, . . . , R) ∈ Rn>0 (or a = (1, 1) if n = 2), sending R → ∞ when p > 1 and
R → 0+ when p < −2. Then µ1 = µ2 → 1/2 and µ3 , . . . , µn → 0. For x = (1, −1, 0, . . . , 0)T , we
have µT x = 0 and cT x = 0, so
xT M (µ, p)x = xT H(µ, p)x = 2(1 − αµ1 ) −→ 2 − α = (1 − p)(p + 2) < 0.
Thus G fails to be concave on Rn>0 , refuting (2) on Ben .
For the two explicit witnesses in R2 , let K = [−2, 2] × [−1, 1] and L = [−1, 1] × [−2, 2], so
K + L = [−3, 3]2 . At p = −3 (2 − p = 5), we have S−3 (K) = S−3 (L) = 4(24 · 1 + 2 · 14 ) = 72
and S−3 (K + L) = 4(34 · 3 + 3 · 34 ) = 1944, whereas (2 · 721/5 )5 = 32 · 72 = 2304 > 1944. √
At
p = 3/2 (2 − p = 1/2, exponent 2), we have S3/2 (K) = S3/2 (L) = 4(2−1/2 + 2) = 8 + 2 2
√
√
√
and S3/2 (K + L) = 8 3, giving S3/2 (K + L)2 = 192 versus 2(8 + 2 2)2 = 144 + 64 2, and
√
192 < 144 + 64 2 ⇐⇒ 482 = 2304 < 8192 = 642 · 2.

6

Proof of Theorem 1.4: Refutation on Ken for p ∈ (−∞, 0) ∪ (1, n)

For p ∈ (1, n), Theorem 1.3 already refutes (2) on Ben ⊂ Ken (and smoothing the boxes via
SO(n)-mollification followed by adding a small Euclidean ball preserves origin symmetry and
the strict violation by continuity of Sp ). It remains to treat p < 0 for every n ≥ 2.

14


∞ (S1 ) and
Fix p < 0 and write |p| = −p > 0. Recall from Proposition 2.2 that for h ∈ C+
1
u = h−p/2 v, the Liouville-transformed energy Eh [u] = Eh [hp/2 u] = − 1−p
Qh [hp/2 u, hp/2 u] (where
1 − p > 1 > 0) has the curvature representation (16):

Eh [u] =

Z 2π "
0

ρ
p2
2(u ) − 2u − |p| u2 −
h
2
′ 2

2

 ′ 2
h

h

#
2

u

dθ.

1
Notice that Eh extends continuously to the Sobolev space Hper,π
(S1 ) of π-periodic H 1 functions
√
on S1 . We evaluate Ehb on the thin origin-symmetric ellipse Eb (hb (θ) = cos2 θ + b2 sin2 θ,
ρb /hb = b2 /h4b , (h′b /hb )2 = (1 − b2 )2 cos2 θ sin2 θ/h4b ).

Lemma 6.1 (Disjoint-support two-mode instability for p < 0). Fix p < 0. Choose L :=
max(2, ⌊16/|p|⌋ + 1) and ε := min(1/4, p2 /512). For b ∈ (0, ε/(2L)), define two π-periodic
1
functions u1 , u2 ∈ Hper,π
(S1 ) by
|π/2 − θ|
u1 (θ) := max 1 −
,0
Lb


(θ ∈ [0, π]),

u2 (θ) := max(| cos θ| − ε, 0),

with u1 extended π-periodically to S1 . Then:
1. supp(u1 ) and supp(u2 ) are disjoint compact subsets of S1 separated by positive distance.
2. Ehb [u1 ] < 0 for every b ∈ (0, ε/(2L)).
3. Ehb [u2 ] < 0 for all sufficiently small b ∈ (0, ε/(2L)).
Proof. Disjointness. Note that Lb < ε/2 ≤ 1/8 < π/2. On supp(u1 ), |π/2 − θ| ≤ Lb (modulo
π), so | cos θ| ≤ sin(Lb) ≤ Lb < ε/2, whereas on supp(u2 ) we have | cos θ| ≥ ε. Thus the closed
supports are separated by a strictly positive angular gap.
Tip mode u1 . Since Lb < π/2, by fourfold symmetry across quadrants, the kinetic energy of
u1 is
Z π/2
8
1
· Lb =
.
4
2(u′1 )2 dθ = 8 ·
2
(Lb)
Lb
π/2−Lb
2

Dropping the nonpositive terms −2u21 ≤ 0 and − p2 (h′b /hb )2 u21 ≤ 0, and substituting θ = π/2 − bs
(s ∈ [0, L]), we have cos θ = sin(bs) ≤ bs and sin θ ≤ 1, hence hb (θ)2 ≤ b2 (1 + s2 ). Restricting
the integral to s ∈ [0, 1] ⊂ [0, L] (since L ≥ 2), where u1 (π/2 − bs) = 1 − s/L ≥ 1 − 1/L ≥ 1/2,
gives
4

Z π/2
π/2−Lb

b2
−|p| 4 u21
hb

!

4|p|
1
dθ ≤ −
1−
b
L


2 Z 1
0

ds
4|p|
1
=−
1−
2
2
(1 + s )
b
L


2 

π 1
+
.
8 4


Since (1 − 1/L)2 ≥ 1/4 and π8 + 41 > 12 , we obtain for every b ∈ (0, ε/(2L)):
8
4|p| 1 1
2
Ehb [u1 ] <
−
· · =
Lb
b
4 2
b


4
|p|
−
L
4


< 0,

because L|p| > 16.
Bulk mode u2 . Let Aε := {θ ∈ [0, 2π] : | cos θ| ≥ ε}. On Aε , u2 = | cos θ|−ε and (u′2 )2 = sin2 θ,
so
2(u′2 )2 − 2u22 = 2(sin2 θ − cos2 θ) + 4ε| cos θ| − 2ε2 .
c = {| cos θ| < ε}, since ε ≤ 1/4, we have sin2 θ − cos2 θ = 1 − 2 cos2 θ >
On the complement A
R ε2π
R
7/8
> 0. Because 0 (sin2 θ − cos2 θ) dθ = 0, it follows that Aε 2(sin2 θ − cos2 θ) dθ =
R
− Acε 2(sin2 θ − cos2 θ) dθ < 0, and therefore

Z
Aε


2(u′2 )2 − 2u22 dθ < 4ε

15

Z 2π
0

| cos θ| dθ = 16ε.


Dropping the nonpositive curvature term −|p| hρbb u22 ≤ 0, note that on Aε we have hb (θ) ≥ ε > 0,
so (h′b /hb )2 → tan2 θ uniformly on Aε as b → 0+ . Hence
lim sup Ehb [u2 ] ≤ 16ε −
b→0+

p2
2

Z
Aε

tan2 θ(| cos θ| − ε)2 dθ.

Restricting the integral to the two√arcs [−π/4, π/4] and [3π/4, 5π/4] (equivalently four half-arcs
of length π/4, where | cos θ| ≥ 1/ 2 > 1/2, so | cos θ| − ε ≥ 12 | cos θ| since ε ≤ 1/4) gives
Z
Aε

tan θ(| cos θ| − ε) dθ ≥ 4
2

2

Z π/4
0

sin2 θ cos2 θ
·
dθ =
cos2 θ
4

Therefore
lim sup Ehb [u2 ] < 16ε −
b→0+

Z π/4
0

sin2 θ dθ =

π 1
1
− > .
8 4
8

p2
p2
p2
p2
≤ 16 ·
−
= − < 0,
16
512 16
32

so Ehb [u2 ] < 0 for all sufficiently small b > 0.
Proof of Theorem 1.4. For p ∈ (1, n), Theorem 1.3 yields boxes K, L ∈ Ben strictly violating (2);
convolving their support functions with a tiny rotationally invariant smooth mollifier on SO(n)
and then adding a small Euclidean ball δB2n produces smooth strictly convex bodies in Ken
strictly violating (2).
Now fix p < 0. Choose b ∈ (0, ε/(2L)) as in Lemma 6.1 so that Ehb [u1 ] < 0 and Ehb [u2 ] < 0
with disjoint compact supports separated by distance d > 0. Convolving u1 and u2 with a smooth
π-periodic mollifier supported in (−δ, δ) with δ < d/4 produces smooth π-periodic functions
∞ (S1 ) with disjoint supports that converge to u , u in H 1 (S1 ) as δ → 0+ . By
ũ1 , ũ2 ∈ Cper,π
1 2
continuity of Ehb on H 1 (S1 ), for sufficiently small δ > 0 we still have Ehb [ũ1 ] < 0 and Ehb [ũ2 ] < 0.
p/2
∞ (S1 ) (j = 1, 2). Because ũ , ũ have disjoint supports, Q [αv +
Set vj := hb ũj ∈ Cper,π
1 2
1
hb
2
βv2 ] = −(1 − p)(α Ehb [ũ1 ] + β 2 Ehb [ũ2 ]) > 0 for all (α, β) ̸= (0, 0). Since the linear functional ghb
∞ (S1 )
has codimension at most 1, there exists a nonzero linear combination v = αv1 + βv2 ∈ Cper,π
satisfying ghb (v) = 0 and Qhb [v, v] > 0.
For small τ > 0, let K± ∈ Ke2 be the smooth strictly convex origin-symmetric bodies with
∞ (S1 ). Then (K + K )/2 = E , and Taylor’s theorem gives
support functions hb ± τ v ∈ C+
+
−
b
Sp(2) (K± ) = Sp(2) (Eb ) ± τ ghb (v) +

τ2
τ2
Qhb [v, v] + O(τ 3 ) = Sp(2) (Eb ) + Qhb [v, v] + O(τ 3 ).
2
2
(2)

(2)

(2)

Choosing τ > 0 sufficiently small ensures that both Sp (K+ ) > Sp (Eb ) and Sp (K− ) >
(2)
Sp (Eb ), establishing (7) for n = 2.
For any n ≥ 3, form the thin cylinders PR,± := K± × [−R, R]n−2 ∈ Ken (R > 0), so
(PR,+ + PR,− )/2 = Eb × [−R, R]n−2 . By the exact cylinder formula (27),
(n)

Sp (PR,± )
= Sp(2) (K± ) + (n − 2)|K± | R|p| ,
(2R)n−2
(n)

Sp ((PR,+ + PR,− )/2)
= Sp(2) (Eb ) + (n − 2)|Eb | R|p| .
(2R)n−2
Because |p| > 0, we have R|p| → 0 as R → 0+ . Hence for sufficiently small R > 0,
Sp(n)


PR,+ + PR,−
2


< min Sp(n) (PR,+ ), Sp(n) (PR,− ) .


Smoothing the cylinders via SO(n)-mollification followed by adding a small Euclidean ball
∞ . Raising to the positive power
preserves origin symmetry and this strict inequality in Ken ∩ C+
(n)

1

(n)

1

(n)

1

1/(n − p) and adding yields Sp (PR,+ + PR,− ) n−p < Sp (PR,+ ) n−p + Sp (PR,− ) n−p . Combining
this with Theorem 1.1 shows that, for p < 2, inequality (2) holds on Ke2 if and only if p ∈ [0, 1].
16


7

Computational and Formal Verification

Although all four theorems are proved analytically above, every algebraic factorization, regime
overlap, rational counterexample, interval bound, and sign check has been independently verified
across five machine-checked layers in our public MIT repository:
https://github.com/lluiseriksson/lp-surface-area-brunn-minkowski
The five layers are structured as follows:
1. Layer 1 (verify/verify_zero_float.py). A zero-float verifier using exact rationals
(fractions.Fraction) and rigorous FLINT-Arb ball arithmetic (80 decimal digits working
precision), enforcing an AST (0, 0, 0) discipline: zero floating-point literals, zero float()
calls, and zero floating-point library imports. It certifies seven independent suites:
• Check 1 (Theorem 1.1): Rigorous FLINT-Arb enclosures p2 ∈ [0.726760455265 ±
1.63 × 10−13 ] < 73/100 < 92/100 < p1 ∈ [0.928203230276 ± 4.91 × 10−13 ], overlap
width p1 − p2 > 1/5, and rational positivity margins on [0, 1].
• Check 2 (Theorem 1.2, n = 2): Exact rational-vertex Pythagorean 6-gons with full
convexity, Minkowski closure, shoelace-area, and interiority assertions, certifying
Sp ((K − K)/2) < Sp (K) at p ∈ {1/10, 1/4, 1/2, 3/4, 9/10} (with ratio < 0.988 at
p = 1/2).
• Check 3 (Theorem 1.2, n ∈ {3, 4, 5}): Exact rational hexagonal prisms K ×[−R, R]n−2
certifying (6) at p = 1/4 (R = 10000), p = 1/2 (R = 20), and p = 3/4 (R = 10).
• Check 4 (Lemma 4.1): Exact rational identity 4(3 − p)/(4 − p) − 3 = −p/(4 − p)
and rigorous FLINT-Arb positivity of the Gamma coupling limit (25) across p ∈
{1/100, 1/10, 1/4, 1/2, 3/4, 9/10, 99/100}.
• Check 5 (Theorem 1.3): Exact rational verification of the determinant-lemma factorization (32), pure integer/algebraic 2-box refutations at p = −3 and p = 3/2 in R2 ,
and FLINT-Arb 2-box refutations in R3 and R4 .
• Check 6 (Theorem 1.4): Rigorous FLINT-Arb interval Riemann-sum enclosures
(256 subintervals per integral) certifying disjoint supports and both Ehb [u1 ] < 0
and Ehb [u2 ] < 0 at three concrete valid parameter instances (chosen with larger L
and ε than the conservative closed-form prescriptions of Lemma 6.1): (p, b, L, ε) =
(−1/2, 10−4 , 40, 1/50), (−1, 10−4 , 20, 1/20), and (−3/2, 10−3 , 15, 1/20).
• Check 7 (Theorem 1.1 positive sanity checks): Rigorous FLINT-Arb verification
of strict inequality (2) on square plus diamond and orthogonal rectangles across
p ∈ {1/4, 1/2, 3/4, 9/10}.
2. Layer 2 (verify/hp_check.py). An independent high-precision mpmath cross-check with
55 working decimal digits (mp.dps = 55) across five numerical suites, including direct
numerical quadrature of smooth odd-perturbed ellipses Kε at p ∈ {1/4, 1/2, 3/4} and
direct evaluation of Ehb [u1 ], Ehb [u2 ] at p ∈ {−1/2, −3/2}. All twelve mp.quad calls pass no
method argument and therefore use the mpmath default, tanh-sinh (double-exponential)
quadrature. The working precision is not a certified accuracy bound. In particular, the
relative gains (Sp (Kε ) − Sp (K0 ))/Sp (K0 ), of order 10−8 to 10−7 , are differences of nearly
equal integrals and lose roughly seven to eight significant digits to cancellation. Layer 2 is
therefore a non-rigorous check of signs and magnitudes that supplements, and does not
replace, the analytic proofs and the Layer 1 enclosures.
3. Layer 3 (tests/test_all.py). Automated pytest -W error suite of 13 test cases
(7 test functions, two of them parametrized) covering the AST (0, 0, 0) gate, an endto-end run of the seven Layer 1 checks, a dilation-equality and strict-deficit check at
17


p = 1/2, and fixed-sign negative and positive controls at sampled parameters. The negative
controls assert that the relevant quantity has the opposite sign outside its range of validity:
12 − 12p − p2 < 0 at p = 93/100 (beyond Range I), 4/π − (2 − p) < 0 at p = 72/100
(below Range II, in FLINT-Arb), S1/2 (K) > S1/2 ((K − K)/2) for the non-symmetric
k = 100 6-gon (together with the classical comparisons at p = 0 and p = 1 for the
same body), and w⊤ M w < −10−2 for the box matrix M in double-precision NumPy
at p ∈ {−2.05, 1.05, 1.5}. The positive control checks λmin (M ) ≥ −10−12 at 120 seeded
random simplex points for each p ∈ {−2, −1, 0, 1/2, 1}. These are assertions of particular
signs and sample values. The suite does not mutate the verifier (for example by flipping
an inequality sign), and it does not test that such a mutation raises an assertion failure.
4. Layer 4 (lean/LpSurfaceAreaBM.lean). Formal verification in Lean 4.36.0 (Init-only,
zero external dependencies, compiled with -DwarningAsError=true, zero sorry, zero
admit, zero native_decide; the 21 #print axioms outputs have union exactly {propext,
Quot.sound}, with 15 declarations depending on both axioms, one (p_neg_tip_energy_
threshold) on propext only and 5 on no axioms, so none uses Classical.choice and
all lie within the standard set {propext, Classical.choice, Quot.sound}) of 21 core
algebraic identities and rational/integer arithmetic certificates underlying Theorems 1.1
through 1.4 (note that the analytic integrals and measure-theoretic passages are proved
by hand in Sections 2 through 6, while the Lean development certifies the algebraic and
arithmetic skeletons): the ψ-form and Liouville completing-the-square identities, Range I
polynomial positivity on [0, 9/10], the overlap certificate p2 < 727/1000 < 928/1000 < p1
(conditional on the rational upper bound π < 31416/10000, which is independently certified
unconditionally by FLINT-Arb in Layer 1), the quantitative stability convex-combination
identity, Sylvester rank-one and Euler kernel invariance, the Gamma numerator identity,
Pythagorean triple norm and 6-gon Minkowski closure and positivity, the polynomial
identity 1 − p(p + 1)µ + p2 µ = 1 − pµ underlying the Box Hessian row-sum formula H1 =
1 − pµ (Lean name box_hessian_one_eigenvector; 1 is not in general an eigenvector
of H), the box instability factorization, matrix-determinant-lemma factorization (32),
sum-of-squares factor nonnegativity, exact p = −3 and p = 3/2 box refutations, and the
p < 0 tip-energy threshold 16 < L|p|.
5. Layer 5 (Continuous Integration). All four computational and formal layers run
automatically on GitHub Actions CI.

8

The Remaining Open Problem in Higher Dimensions

Together, Theorems 1.1 through 1.4 resolve the Brunn-Minkowski inequality (2) for Lp surface
area everywhere for p < n except on the single remaining slice
n ≥ 3,

p ∈ (0, 1),

(K, L) ∈ Ken × Ken not both in Ben .

Two natural obstructions explain why extending Theorem 1.1 to n ≥ 3 is genuinely harder
than the planar case. First, in dimension n ≥ 3, the surface area measure dSK is a nonlinear
elementary symmetric function Sn−1 (D2 hK + hK I) of the principal radii of curvature rather than
the linear operator h + h′′ ; consequently, the second variation of Sp involves mixed discriminant
operators coupled to the h1−p weight, which closely parallels the higher-dimensional local Lp Brunn-Minkowski operator studied by Colesanti, Livshyts, and Marsiglietti [6] and Kolesnikov
and Milman [9]. Second, our box theorem (Theorem 1.3) shows that at every p ∈ (0, 1), the
reduced Hessian M (µ, p) on Ben is strictly positive definite modulo the radial direction (that is, on
1⊥ ) in every dimension n ≥ 3, with no dimension-dependent upper threshold on p ∈ (0, 1), which
provides positive structural evidence in favor of (2) on Ken for n ≥ 3 and p ∈ (0, 1). Investigating
18


whether a higher-dimensional analogue of our two-regime spectral decomposition (combining a
Liouville-weighted Bochner identity near p = 0 with a Hilbert-Brunn-Minkowski spectral gap
near p = 1) settles Ken for n ≥ 3 is an inviting direction for future work.

References
[1] K. J. Böröczky, G. Livshyts, and E. M. Werner, Problem List: Symmetry and Convexity in
Geometric Inequalities, American Institute of Mathematics (AIM) Workshop, Problem 1.3,
https://aimpl.org/symconvgeomineq/1/.
[2] K. J. Böröczky, E. Lutwak, D. Yang, and G. Zhang, The log-Brunn-Minkowski inequality,
Adv. Math. 231 (2012), no. 3-4, 1974-1997.
[3] K. J. Böröczky, E. Lutwak, D. Yang, and G. Zhang, The logarithmic Minkowski problem, J.
Amer. Math. Soc. 26 (2013), no. 3, 831-852.
[4] S. Chen, Y. Huang, Q.-R. Li, and J. Liu, The Lp -Brunn-Minkowski inequality for p < 1,
Adv. Math. 368 (2020), 107166.
[5] A. Colesanti, From the Brunn-Minkowski inequality to a class of Poincaré-type inequalities,
Commun. Contemp. Math. 10 (2008), no. 5, 765-772.
[6] A. Colesanti, G. V. Livshyts, and A. Marsiglietti, On the stability of Brunn-Minkowski type
inequalities, J. Funct. Anal. 273 (2017), no. 3, 1120-1139.
[7] A. Colesanti, K. Nyström, P. Salani, J. Xiao, D. Yang, and G. Zhang, The Hadamard
variational formula and the Minkowski problem for p-capacity, Adv. Math. 277 (2015),
151-183.
[8] R. J. Gardner, The Brunn-Minkowski inequality, Bull. Amer. Math. Soc. (N.S.) 39 (2002),
no. 3, 355-405.
[9] A. V. Kolesnikov and E. Milman, Local Lp -Brunn-Minkowski inequalities for p < 1, Mem.
Amer. Math. Soc. 277 (2022), no. 1360.
[10] E. Lutwak, The Brunn-Minkowski-Firey theory. I. Mixed volumes and the Minkowski
problem, J. Differential Geom. 38 (1993), no. 1, 131-150.
[11] E. Lutwak, D. Yang, and G. Zhang, On the Lp -Minkowski problem, Trans. Amer. Math.
Soc. 356 (2004), no. 11, 4359-4370.
[12] E. Lutwak, D. Yang, and G. Zhang, Lp John ellipsoids, Proc. London Math. Soc. (3) 90
(2005), no. 2, 497-520.
[13] E. Putterman, Equivalence of the local and global versions of the Lp -Brunn-Minkowski
inequality, J. Funct. Anal. 280 (2021), no. 9, 108956.
[14] C. Saroglou, Remarks on the conjectured log-Brunn-Minkowski inequality, Geom. Dedicata
177 (2015), 353-365.
[15] R. Schneider, Convex Bodies: The Brunn-Minkowski Theory, 2nd expanded ed., Encyclopedia of Mathematics and its Applications, vol. 151, Cambridge University Press, Cambridge,
2014.
[16] A. Stancu, Centro-affine invariants for smooth convex bodies, Int. Math. Res. Not. IMRN
(2012), no. 10, 2289-2320.
19
