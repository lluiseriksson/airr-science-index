# Exact Planar Constant, Symmetric Flatness Bounds, and Affine-to-Central Separations in Koldobsky's Discrete Slicing Problem

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-07R0NDKC3Y8V2R4K/](https://airr.science/papers/ARR-2026-07R0NDKC3Y8V2R4K/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-07R0NDKC3Y8V2R4K/ARR-2026-07R0NDKC3Y8V2R4K-v1.pdf](https://airr.science/papers/ARR-2026-07R0NDKC3Y8V2R4K/ARR-2026-07R0NDKC3Y8V2R4K-v1.pdf)
- **AIRR Identifier:** `ARR-2026-07R0NDKC3Y8V2R4K` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem101
- **AIRR-RATING-1.4 Screening:** 7.29/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202607r0ndkc3y8v2r4k.v1](https://n2t.net/ark:/77985/a1arr202607r0ndkc3y8v2r4k.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Planar Constant, Symmetric Flatness Bounds, and Affine-to-Central Separations in Koldobsky's Discrete Slicing Problem. AIRR.SCIENCE, ARR-2026-07R0NDKC3Y8V2R4K (v1). https://airr.science/papers/ARR-2026-07R0NDKC3Y8V2R4K/

```bibtex
@article{arr_2026_07r0ndkc3y8v2r4k,
  author  = {Lluis Eriksson},
  title   = {{Exact Planar Constant, Symmetric Flatness Bounds, and Affine-to-Central Separations in Koldobsky's Discrete Slicing Problem}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-07R0NDKC3Y8V2R4K (v1)},
  url     = {https://airr.science/papers/ARR-2026-07R0NDKC3Y8V2R4K/},
}
```

## Abstract

Let ^n denote the family of origin-symmetric convex bodies in ^n, and write G(S):= |S ^n| for the lattice point enumerator. Koldobsky's discrete slicing problem (2013) asks for the smallest constant d_n such that every K ^n with (K ^n) = n admits a central hyperplane H ^n satisfying G(K) d_n\, G(K H)\, _n(K)^1/n. We prove five theorems advancing this problem. First, we determine the exact planar constant d_2 = 3/2 (improving the bound d_2 4 of Alexander, Henk, and Zvavitch, 2017) and prove that equality holds if and only if K = U([-1, 1]^2) for some U _2(). Second, we establish a symmetric convex-hull covering bound G(K A) ((1+ _0)/(1- _0))^k G(K L) directly in terms of the central covering radius _0 = _ _0(K L) < 1, reducing the affine-to-central slicing constant Q_k and d_n to the origin-symmetric flatness constant _sym; via classical Banaszczyk (1996) alone this gives Q_k = O(k^2) and d_n = O(n^3) without logarithmic factors, and for ellipsoids (Banaszczyk 1993) and B-convex bodies gives O(n^3/ n). Third, we prove Q_1 = 4/3 and the super-constant lower bound Q_k > k/(2 k) for every k 2 using oblique lattice prisms K_k,2m+1. Fourth, combining a sharp factor-1/2 dual projection-width inequality with our covering bound yields linear order O(n) whenever (K) 4(n-1) _sym(n-1). Fifth, we establish the sharp order (n) for the continuous lattice-normalized volume slicing problem. Finite-dimensional integer/polynomial inequalities and rational transcendental bounds are independently checked by a zero-float exact rational Python suite, a 50-digit mpmath script, and 29 pure- Init Lean~4.36.0 integer/natural-number declarations (standard Init axioms contained in \ propext, Quot.sound\).

## Full Text

AIRR.SCIENCE · ARR-2026-07R0NDKC3Y8V2R4K v1 [Mathematics] 19 Dec 2026

Exact Planar Constant, Symmetric Flatness Bounds,
and Affine-to-Central Separations in Koldobsky’s
Discrete Slicing Problem
Lluis Eriksson
Independent Researcher (editor@airr.science)

December 16, 2026
Abstract
n
Let Kos
denote the family of origin-symmetric convex bodies in Rn , and write G(S) :=
n

|S ∩ Z | for the lattice point enumerator. Koldobsky’s discrete slicing problem (2013) asks
n
for the smallest constant dn such that every K ∈ Kos
with dim(K ∩ Zn ) = n admits a central
n
hyperplane H ⊂ R satisfying G(K) ≤ dn G(K ∩ H) voln (K)1/n . We prove five theorems
advancing this problem. First, we determine the exact planar constant d2 = 3/2 (improving
the bound d2 ≤ 4 of Alexander, Henk, and Zvavitch, 2017) and prove that equality holds
if and only if K = U ([−1, 1]2 ) for some U ∈ GL2 (Z). Second, we establish a symmetric
convex-hull covering bound G(K ∩ A) ≤ ((1 + µ0 )/(1 − µ0 ))k G(K ∩ L) directly in terms of the
central covering radius µ0 = µΛ0 (K ∩ L) < 1, reducing the affine-to-central slicing constant
Qk and dn to the origin-symmetric flatness constant ωsym ; via classical Banaszczyk (1996)
alone this gives Qk = O(k 2 ) and dn = O(n3 ) without logarithmic factors, and for ellipsoids
(Banaszczyk 1993) and B-convex bodies gives O(n3 / ln n). Third, we prove Q1 = 4/3 and
the super-constant lower bound Qk > k/(2 ln k) for every k ≥ 2 using oblique lattice prisms
Kk,2m+1 . Fourth, combining a sharp factor-1/2 dual projection-width inequality with our
covering bound yields linear√order O(n) whenever wdt(K) ≥ 4(n − 1)ωsym (n − 1). Fifth, we
establish the sharp order Θ( n) for the continuous lattice-normalized volume slicing problem.
Finite-dimensional integer/polynomial inequalities and rational transcendental bounds are
independently checked by a zero-float exact rational Python suite, a 50-digit mpmath script,
and 29 pure-Init Lean 4.36.0 integer/natural-number declarations (standard Init axioms
contained in {propext, Quot.sound}).

1

Introduction and Main Results

In 1986, Bourgain [5] posed the slicing problem (hyperplane conjecture): does there exist an absolute constant C > 0 such that every convex body K ⊂ Rn of volume one has a hyperplane section
of (n − 1)-dimensional volume at least 1/C? Following decades of progress and a breakthrough by
Guan, Bourgain’s continuous slicing problem was resolved affirmatively by Klartag and Lehec in
December 2024 [12] (see also Bizeul [4]), proving that the isotropic constant LK is bounded by a
universal constant CKL independent of dimension.
Motivated by continuous slicing inequalities for general measures [13, 14], Alexander Koldobsky
posed in 2013 (at an AIM workshop on sections of convex bodies) a discrete analogue for the lattice
point enumerator G(S) := |S ∩ Zn |, introduced in print by Alexander, Henk, and Zvavitch [1]:
what is the smallest constant dn depending only on n ≥ 2 such that every origin-symmetric convex
n satisfying dim(K ∩ Zn ) = n admits a central hyperplane H ⊂ Rn with
body K ∈ Kos
G(K) ≤ dn G(K ∩ H) voln (K)1/n ?

(1)

The full-dimensional lattice condition dim(K ∩ Zn ) = n is necessary: if K ∩ Zn lies in a proper
subspace, one can make voln (K) arbitrarily small while fixing G(K) and G(K ∩ H). Prior work
established the following milestones on (1):
1


• Alexander, Henk, and Zvavitch [1] proved d2 ≤ 4 ([1, Theorem 3]), established dn = Θ(n)
for unconditional convex bodies ([1, Theorem 6]), proved the discrete Brunn inequality
G(K ∩ A) ≤ 9n−1 G(K ∩ (A − A)) ([1, Theorem 7]), deduced the general exponential upper
bound dn ≤ O(1)n · n ([1, Theorem 8]), and exhibited the linear lower bound dn = Ω(n) via
the cross-polytope B1n = conv{±e1 , . . . , ±en }.
• Regev [18] established a partial lattice slicing inequality for origin-symmetric convex bodies
giving a linear-in-n factor with modified volume exponent voln (K)−1/(n−1) rather than
voln (K)−1/n .
• In a major breakthrough, Freyer and Henk [7] proved the first polynomial upper bound on
dn . Letting ω(k) denote the classical flatness constant for general (not necessarily symmetric)
convex bodies in Rk , they proved ([7, Proposition 3.1(ii) and Corollary 1.2]) that for every
n and every k-dimensional affine plane A ⊂ Rn (1 ≤ k ≤ n − 1), there exists a central
K ∈ Kos
k-plane L′ ⊂ Rn with
k ω(k)
G(K ∩ L′ ),
G(K ∩ A) ≤ O
log(k + 1)


and consequently

(2)

!

n2 ω(n)
dn ≤ O
.
log n

(3)

Combining (3) with the Reis-Rothvoss subspace flatness bound ω(n) = O(n log3 n) [19]
yielded dn = O(n3 log2 n).

1.1

Statement of Main Results

We establish five results that determine the exact planar constant, tighten the affine-to-central
reduction to the origin-symmetric flatness constant ωsym , prove a super-constant lower bound on
the affine-to-central slicing constant, identify an explicit large-width linear regime, and determine
√
the sharp order Θ( n) of the continuous lattice-normalized volume slicing problem.
2 satisfy dim(K ∩ Z2 ) = 2.
Theorem 1.1 (Exact planar discrete slicing constant). Let K ∈ Kos
Then
3
G(K) ≤ max G(K ∩ ξ ⊥ ) vol2 (K)1/2 ,
(4)
2 ξ∈S 1

with equality if and only if K = U ([−1, 1]2 ) for some unimodular matrix U ∈ GL2 (Z). In particular,
d2 = 3/2.
Theorem 1.1 sharpens [1, Theorem 3] (d2 ≤ 4) to the exact optimum and classifies all
extremizers. The proof combines Minkowski’s first theorem, Mahler’s exact planar volume product
inequality vol2 (P ) vol2 (P ⋆ ) ≥ 8 [17], Pick’s theorem, concave horizontal chord-length integration
along a width-minimizing direction, and an arithmetic divisibility lemma for lattice rows beyond the
maximal central ray length. Notably, the near-extremizer K1,3 = conv{±(0, 1), ±(3,
√1)} has G = 11,
maximal central slice count S = 3, and area A = 6, yielding R(K1,3 ) = 11/(3 6) ≈ 1.496910,
which misses equality in 4G2 ≤ 9S 2 A by only 486 − 484 = 2 (Figure 1(a)).
S
n , define the affine-toNext, for any integer k ≥ 1 and any family F = n>k Fn with Fn ⊆ Kos
central slicing constant
Qk (F) := sup
n>k

sup

K∈Fn
A⊂Rn , dim A=k

G(K ∩ A)
max{G(K ∩ L′ ) : L′ ⊂ Rn central, dim L′ = k}

,

(5)

where the supremum runs over all K ∈ Fn and k-dimensional affine planes A with G(K ∩ A) ≥ 1,
and write Qk := Qk (Kos ) for the unrestricted constant. Similarly, write dn (Fn ) for the optimal
2


constant in (1) restricted to K ∈ Fn with dim(K ∩ Zn ) = n. We specialize in particular to the
ell
family En of origin-symmetric ellipsoids (Qell
k := Qk (E), dn := dn (En )) and to the family Bn (C0 ) :=
n
{K ∈ Kos : κ(XK ) ≤ C0 } of origin-symmetric bodies whose Banach space XK = (Rn , ∥·∥K ) has Kk , write ω
convexity constant κ(XK ) at most C0 . For any M ∈ Kos
sym (M ) := supΛ wdtΛ (M )µΛ (M )
over full-rank lattices Λ ⊂ span M , and let ωsym (k) := supM ∈Kos
k ωsym (M ) be the k-dimensional
origin-symmetric flatness constant.
Theorem 1.2 (Symmetric convex-hull covering and affine-to-central slicing). Let n ≥ 2, 1 ≤ k ≤
n.
n − 1, and K ∈ Kos
(a) Let A = t + L be a k-dimensional affine lattice plane with L = A − A, Λ0 := Zn ∩ L, and
central covering radius µ0 := µΛ0 (K ∩ L). If µ0 < 1, then


G(K ∩ A) ≤

1 + µ0
1 − µ0

k

(6)

G(K ∩ L).

(b) For every k-dimensional affine plane A ⊂ Rn , letting L′ ⊂ Rn be a central k-plane maximizing
G(K ∩ L′ ) and setting L := A − A, we have
ωsym (K ∩ L)
+ 1 G(K ∩ L′ ).
τ

(7)

2k ωsym (k)
k ωsym (k)
Qk ≤
+ ωsym (k) + 1 = O
,
ln(2k ωsym (k)) − ln ln(2k ωsym (k))
log(k + 1)

(8)

G(K ∩ A) ≤

inf

τ ∈(0,1/2)

max

(

1+τ
1−τ

k


,

)


In particular, for every integer k ≥ 2,


and for every integer n ≥ 2,
6
n2 ωsym (n − 1)
dn ≤ (n!)1/n Qn−1 = O
.
π
log(n + 1)
!

(9)

In [7, Proposition 3.1(ii), eq. (41)], Freyer and Henk bounded G(K ∩ A) using the affine-slice
covering radius µΛ (K ∩ A) via µΛ0 (K ∩ L) ≤ 2µΛ (K ∩ A), giving the factor ((1 + µΛ (K ∩ A))/(1 −
2µΛ (K ∩ A)))k and forcing the complementary flatness case to apply to the non-symmetric section
K ∩ A (hence incurring ω(k)). Working directly with the central covering radius µ0 = µΛ0 (K ∩ L)
in (6) avoids both the factor-of-2 loss in the denominator and the appeal to non-symmetric flatness.
Corollary 1.3 (Consequences for general, ellipsoidal, and B-convex bodies).
(i) Classical elimination of logarithmic factors: By Banaszczyk’s classical symmetric
flatness theorem [3], ωsym (k) = O(k log(k + 1)), so Theorem 1.2 yields unconditionally
Qk = O(k 2 ) and dn = O(n3 ) without invoking subspace flatness. Contingent on the
√ recent
preprint of Letwin, Reis, and√Rothvoss [16] (which bounds
ω
(k)
≤
ω(k)
=
O(k
log k)),
sym
√
2
3
this improves to Qk = O(k / log k) and dn = O(n / log n).
(ii) Ellipsoids: Using Banaszczyk’s Euclidean transference theorem ωell (k) ≤ k [2, Theorem 2.2]
and the fact that every central section of an ellipsoid is an ellipsoid,
Qell
k ≤ 1 + o(1)

 k2

ln k

dell
n ≤ 1 + o(1)

,

 3

n3
.
πe ln n

(10)

(iii) B-convex bodies: For any C0 ≥ 1, every central section K ∩ L of K ∈ Bn (C0 ) satisfies κ(XK∩L ) ≤ κ(XK ) ≤ C0 , so Banaszczyk [3] gives ωsym (K ∩ L) ≤ C1 C0 k, yielding
Qk (B(C0 )) = OC0 (k 2 / log(k + 1)) and dn (Bn (C0 )) = OC0 (n3 / log(n + 1)).
3


While for parallel slices A and A − A the ratio G(K ∩ A)/G(K ∩ (A − A)) can be as large as 2k
(for instance on Kk,1 below), to our knowledge no super-constant lower bound on Qk (minimized
over all central k-planes L′ ) has appeared in the literature. Our third theorem proves that Qk
grows at least nearly linearly in k.
Theorem 1.4 (Super-constant lower bound on Qk and exact Q1 ). We have Q1 = 4/3. Moreover,
for every integer k ≥ 1 and every odd integer M = 2m + 1 ≥ 1, the origin-symmetric lattice
polytope


Kk,M := conv ± [0, M ]k × {1} ⊂ Rk+1
satisfies G(Kk,M ∩ {xk+1 = 1}) = (M + 1)k , G(Kk,M ∩ {xk+1 = 0}) = M k , and G(Kk,M ∩ H) ≤
2(M + 1)k−1 + M k−1 for every non-horizontal central hyperplane H ⊂ Rk+1 . Consequently,
Qk ≥ max min
m≥0

(

2m + 2
2m + 1

k

(2m + 2)k
,
2(2m + 2)k−1 + (2m + 1)k−1

and for every integer k ≥ 2,
Qk >

)

,

k
.
2 ln k

(11)

(12)

Theorem 1.4 shows that any black-box composition of the worst-case affine slicing constant
Θ(n) with the worst-case affine-to-central constant Qn−1 yields at least Ω(n2 / log n); beating
this threshold requires exploiting structural coupling between the initial slicing direction and the
subsequent central section.
Our fourth theorem demonstrates such coupling in the large-width regime, combining the
general-norm dual counterpart of the classical lattice projection-shrinkage bound (Kannan /
Lagarias-Lenstra-Schnorr style, where projecting orthogonal to a shortest lattice vector reduces λ1
by at most a factor of 2) with Theorem 1.2(a).
Theorem 1.5 (Dual projection-width bound and linear large-width slicing). Let n ≥ 2 and
n.
K ∈ Kos
(a) Suppose y0 ∈ Zn \ {0} attains wdt(K) = 2λ1 (K ⋆ , Zn ), and set H0 := y0⊥ and Λ0 := Zn ∩ H0 .
Then
1
wdtΛ0 (K ∩ H0 ) ≥ wdt(K).
(13)
2
The factor 1/2 is sharp in every dimension n ≥ 2: the full-lattice-rank polytope
K (n) := x ∈ Rn : |xn | ≤ 1, |2x1 + xn | ≤ 1, |xi | ≤ 1 for 2 ≤ i ≤ n − 1


satisfies dim(K (n) ∩ Zn ) = n, wdt(K (n) ) = 2 attained at y0 = en , and wdtΛ0 (K (n) ∩ e⊥
n ) = 1.
n satisfies wdt(K) ≥ 4(n − 1) ω
(b) If K ∈ Kos
sym (n − 1), then the width-attaining central
⊥
hyperplane H0 = y0 satisfies

G(K) ≤ 3 ⌊wdt(K)⌋ + 1 G(K ∩ H0 ) ≤


15
(n!)1/n G(K ∩ H0 ) voln (K)1/n .
π

(14)

As n → ∞, the leading coefficient in (14) sharpens to π4 n ≈ 1.273240 n. Thus, in this
large-width regime, H0 already achieves linear order O(n), matching the global lower bound
dn = Ω(n). (For asymptotically large dilates tK as t → ∞, Theorem 1.6 shows that the best
√
slicing constant drops further to O( n).)
Finally, we determine the exact asymptotic order of the continuous lattice-normalized volume
slicing problem (obtained from (1) by replacing G(K) with voln (K)/ det(Λ) and G(K ∩ H) with
voln−1 (K ∩ H)/ det(Λ ∩ H)).
4


(b) Affine-to-Central Bounds: Ω(k/lnk) vs. O(k 2/lnk)
104

(a) Exact 2D Extremizer [−1, 1]2 vs. K1, 3
1.0

x2

0.5
0.0

−0.5
−1.0

K1, 3: G = 11, S = 3, A = 6, R = 11/(3√ 6)
[−1, 1]2: G = 9, S = 3, A = 4, R = 3/2

−1.5
−3

−2

−1

0

x1

1

2

Affine-to-central ratio Qk

1.5
103

k 2 (reference scale)
Ellipsoid UB infτ max(⋅) (Thm. 1.2)
Prism LB Kk, 2m + 1 (Thm. 1.4)
Closed-form LB k/(2lnk)

102

101

3
100

101

Slice dimension k

102

Figure 1: (a) Planar extremizer [−1, 1]2 (G = 9, S = 3, A = 4, R = 3/2) compared
with the near√
extremizer K1,3 = conv{±(0, 1), ±(3, 1)} (G = 11, S = 3, A = 6, R = 11/(3 6) ≈ 1.496910). (b)
Affine-to-central slicing constant Qk : exact oblique prism lower bounds Kk,2m+1 and closed-form
lower bound k/(2 ln k) (Theorem 1.4) versus the balanced symmetric covering upper bound for
ellipsoids (Theorem 1.2).
√
Theorem 1.6 (Sharp-order Θ( n) lattice Busemann-Klartag volume slicing). Let n ≥ 2, let
n , and let Λ ⊂ Rn be a full-rank lattice. Write ω := vol (B n ) = π n/2 /Γ(n/2 + 1) and let
K ∈ Kos
n
n
2
LK denote the isotropic constant of K. Then there exists a primitive vector y0 ∈ Λ⋆ \ {0} such
that
√


voln (K)
4 3 LK voln−1 (K ∩ y0⊥ ) voln (K) 1/n
≤
1/n
det(Λ)
det(Λ)
det(Λ ∩ y0⊥ )
ωn
(15)
r


3n
voln−1 (K ∩ y0⊥ ) voln (K) 1/n
LK
.
≤4
2π
det(Λ)
det(Λ ∩ y0⊥ )
√
By the Klartag-Lehec bound LK ≤ CKL [12], the prefactor in (15) is O( n). Moreover, the
√
n (equivalently, B n with a
order n is sharp: for every n ≥ 2, there exists an ellipsoid E ∈ Kos
2
n
unimodular lattice Λ) such that for every primitive y0 ∈ Z \ {0},
1−2/n

ωn
voln−1 (E ∩ y0⊥ )
voln (E) ≥
(2ζ(n))1/n
voln (E)1/n
⊥
n
ωn−1
det(Z ∩ y0 )
√

n voln−1 (E ∩ y0⊥ )
voln (E)1/n .
= 1 + o(1) √
⊥)
n
det(Z
∩
y
e 2π
0

(16)

Theorem 1.6 provides an illuminating structural contrast: the continuous lattice-normalized
√
slicing constant is Θ( n), whereas Koldobsky’s discrete constant satisfies dn = Ω(n) (witnessed
by B1n of width 2). This indicates that the Ω(n) growth of dn cannot be explained by continuous
lattice-normalized volume slicing alone and reflects discrete lattice-counting effects at small lattice
width.

2

Preliminaries and Notation

n if
A convex body K ⊂ Rn is a compact convex set with nonempty interior; we write K ∈ Kos
K = −K. Its polar body is K ⋆ := {y ∈ Rn : ⟨x, y⟩ ≤ 1 for all x ∈ K}, its support function is
hK (y) := maxx∈K ⟨y, x⟩ = ∥y∥K ⋆ , and its radial function is ρK (θ) := max{t ≥ 0 : tθ ∈ K} for
θ ∈ S n−1 .

5


For a full-rank lattice Λ ⊂ L in a d-dimensional linear subspace L ⊆ Rn , let det(Λ) := vold (L/Λ)
denote its determinant and Λ⋆ := {y ∈ L : ⟨x, y⟩ ∈ Z for all x ∈ Λ} its dual lattice. For a convex
body M ⊂ L, we follow [7] and define:
• the covering radius µΛ (M ) := inf{µ > 0 : Λ + µM = L};
d ,
• the lattice width wdtΛ (M ) := miny∈Λ⋆ \{0} maxx∈M ⟨y, x⟩ − minx∈M ⟨y, x⟩ ; for M ∈ Kos
wdtΛ (M ) = 2λ1 (M ⋆ , Λ⋆ ), where λ1 (M ⋆ , Λ⋆ ) := miny∈Λ⋆ \{0} ∥y∥M ⋆ is the first successive
minimum.


When Λ = Zn , we omit the subscript and write µ(K), wdt(K), and G(K) = |K ∩ Zn |. For
an affine k-plane A = x0 + L containing a k-dimensional affine lattice Λ = Zn ∩ A = x0 + Λ0
(Λ0 = Zn ∩ L), both µΛ and wdtΛ are translation invariant. If y0 ∈ Zn \ {0} is primitive and
H0 = y0⊥ , then Λ0 = Zn ∩ H0 has det(Λ0 ) = ∥y0 ∥2 and dual lattice Λ⋆0 = πH0 (Zn ), where πH0
denotes orthogonal projection onto H0 (see [8]).
n : by Minkowski’s first theorem,
We use the standard width-to-volume estimate for K ∈ Kos
n
n
⋆
n
⋆
λ1 (K , Z ) voln (K ) ≤ 2 , while Kuperberg’s reverse Blaschke-Santalo inequality [15] (see also [7,
Section 2]) gives voln (K) voln (K ⋆ ) ≥ π n /n!. Combining the two yields
wdt(K) = 2λ1 (K ⋆ , Zn ) ≤

4
(n!)1/n voln (K)1/n .
π

(17)

For an ellipsoid E = T B2n (det T > 0), voln (E) voln (E ⋆ ) = ωn2 holds with equality, giving
wdt(E) = 2λ1 (E ⋆ , Zn ) ≤

4
2/n
ωn

voln (E)1/n .

(18)

Whenever dim(K ∩ Zn ) = n, every y ∈ Zn \ {0} satisfies ⟨y, x⟩ =
̸ 0 for some x ∈ K ∩ Zn , so
3
hK (y) ≥ 1 and hence wdt(K) ≥ 2. Therefore ⌊wdt(K)⌋ + 1 ≤ 2 wdt(K), and when wdt(K) ≥ 4
we have ⌊wdt(K)⌋ + 1 ≤ 54 wdt(K).

3

Proof of Theorem 1.1: Exact Planar Constant d2 = 3/2

2 satisfy dim(K ∩ Z2 ) = 2, and set P := conv(K ∩ Z2 ). Then
Proof of Theorem 1.1. Let K ∈ Kos
P ⊆ K is an origin-symmetric integral convex polygon with dim(P ) = 2, G(K) = G(P ), S :=
maxξ∈S 1 G(K ∩ ξ ⊥ ) = maxξ∈S 1 G(P ∩ ξ ⊥ ), and A := vol2 (P ) ≤ vol2 (K), with vol2 (P ) = vol2 (K)
if and only if K = P (since P and K are compact convex bodies with nonempty interior). By
origin-symmetry and dim(P ) = 2, S = 2m + 1 for an integer m ≥ 1. It suffices to prove that

4 G(P )2 ≤ 9 (2m + 1)2 A,

(19)

with equality if and only if P = U ([−1, 1]2 ) for some U ∈ GL2 (Z).
1
Step 1: Area bounds and lattice-width normalization. If v ∈ Z2 \ {0} belonged to m+1
P,
then (m + 1)v ∈ P and by symmetry and convexity {−(m + 1)v, . . . , (m + 1)v} ⊆ P ∩ Rv, giving
1
G(P ∩ Rv) ≥ 2m + 3 > S, a contradiction. Thus m+1
P contains no nonzero lattice point. By
1
Minkowski’s first theorem (compact form), vol2 ( m+1 P ) < 4, so A < 4(m + 1)2 . Since P is
origin-symmetric and integral, the number of boundary lattice points B is even (B ≥ 4) and the
number of interior lattice points I is odd (I ≥ 1); by Pick’s theorem, A = I + B/2 − 1 ∈ Z≥2 , and
hence
2 ≤ A ≤ 4(m + 1)2 − 1.
(20)

Let y0 ∈ Z2 \ {0} attain the integer half-width h := miny∈Z2 \{0} hP (y) = λ1 (P ⋆ , Z2 ). Because
P is an integral polygon with 0 ∈ int(P ), hP (y) ∈ Z≥1 for all y ∈ Z2 \ {0}, so h ∈ Z≥1 and y0 is
primitive. Applying a unimodular transformation U ∈ SL2 (Z) whose second row is y0⊤ (preserving
6


Z2 , origin-symmetry, G(P ), S, A, and h), we assume without loss of generality that y0 = (0, 1),
so P ⊆ R × [−h, h] and P meets y = ±h at lattice vertices.
Because int(hP ⋆ ) ∩ Z2 = {0}, Minkowski’s first theorem gives h2 vol2 (P ⋆ ) ≤ 4. By Mahler’s
exact two-dimensional volume product inequality vol2 (P ) vol2 (P ⋆ ) ≥ 8 [17] (see also [20, Section 10.7]), we obtain
8
A = vol2 (P ) ≥
≥ 2h2 .
(21)
vol2 (P ⋆ )
In particular, 2h2 ≤ A < 4(m + 1)2 .
Step 2: Horizontal chord-length slicing. For y ∈ [−h, h], let ℓ(y) := vol1 (P ∩ (R × {y})),
and for integers j ∈ {−h, . . . , h} set ℓj := ℓ(j) and nj := |P ∩ (Z × {j})|. By symmetry and
convexity, ℓ is even, concave on [−h, h], and non-increasing on [0, h]: ℓ0 ≥ ℓ1 ≥ · · · ≥ ℓh ≥ 0. Since
P ∩ (R × {0}) = [−ℓ0 /2, ℓ0 /2] × {0} contains n0 = 2⌊ℓ0 /2⌋ + 1 ≤ 2m + 1 lattice points, we must
have ℓ0 < 2(m + 1). Consequently,
A=2

Z h
0

ℓ(y) dy ≤ 2hℓ0 < 4h(m + 1) =⇒ A ≤ 4h(m + 1) − 1.

(22)

On the other hand, concavity of ℓ on each unit interval [j, j +1] (0 ≤ j ≤ h−1) gives jj+1 ℓ(y) dy ≥
1
2 (ℓj + ℓj+1 ), so summing over j yields
R

A=2

h−1
X Z j+1
j=0 j

ℓ(y) dy ≥ ℓ0 + 2

h−1
X

ℓj + ℓh .

(23)

j=1

Moreover, concavity on [0, h] gives A = 2 0h ℓ(y) dy ≥ h(ℓ0 + ℓh ) ≥ 2hℓh , whence ℓh ≤ A/(2h).
Since every closed interval of length ℓ contains at most ⌊ℓ⌋ + 1 ≤ ℓ + 1 integers, nj ≤ ℓj + 1 for
every j, and (23) implies
R

G(P ) = n0 + 2

h−1
X



nj + 2nh ≤ ℓ0 + 2

j=1

h−1
X



ℓj + ℓh  + ℓh + 2h + 1

j=1

1
≤ A + ℓh + 2h + 1 ≤ 1 +
A + 2h + 1.
2h


(24)


Step 3: Case h = 1 (exact bound and uniqueness). When h = 1, all vertices of the integral
polygon P lie on the three lines y ∈ {−1, 0, 1}, so ℓ(y) is affine on [0, 1] and [−1, 0], yielding the
exact identity A = ℓ0 + ℓ1 . The top edge P ∩ (R × {1}) has integer endpoints, so ℓ1 ∈ Z≥0 and
n1 = ℓ1 + 1. Since A ∈ Z and ℓ1 ∈ Z, we have ℓ0 = A − ℓ1 ∈ Z≥1 (as 0 ∈ int(P ) forces ℓ0 > 0),
with 0 ≤ ℓ1 ≤ ℓ0 ≤ 2m + 1.
If ℓ0 = 1, then ℓ1 ≤ 1 and A = 1 + ℓ1 ≥ 2 force ℓ1 = 1, A = 2, n0 = 1, n1 = 2, G(P ) = 5, and
4G(P )2 = 100 < 162 = 9(3)2 (2) ≤ 9(2m + 1)2 A.
If ℓ0 ≥ 2, write ℓ0 ∈ {2j, 2j + 1} for an integer j ≥ 1. Then n0 = 2j + 1 ≤ 2m + 1 (so j ≤ m),
G(P ) = 2j + 3 + 2ℓ1 , and A = ℓ0 + ℓ1 . Thus it suffices to verify
4(2j + 3 + 2ℓ1 )2 ≤ 9(2j + 1)2 (ℓ0 + ℓ1 )

(0 ≤ ℓ1 ≤ ℓ0 ),

with equality if and only if j = m = 1 and ℓ0 = ℓ1 = 2. Because ℓ1 7→ 4(2j + 3 + 2ℓ1 )2 − 9(2j +
1)2 (ℓ0 + ℓ1 ) is a strictly convex quadratic in ℓ1 (leading coefficient 16 > 0), its maximum on [0, ℓ0 ]
occurs at ℓ1 = 0 or ℓ1 = ℓ0 . Setting u := j − 1 ≥ 0, direct expansion of all four endpoint differences
yields:
ℓ0 = 2j, ℓ1 = 0 :

9(2j + 1)2 (2j) − 4(2j + 3)2 = 2(36u3 + 136u2 + 149u + 31) > 0,

ℓ0 = 2j, ℓ1 = 2j :

9(2j + 1)2 (4j) − 4(6j + 3)2 = 36(j − 1)(2j + 1)2 ≥ 0,
7


ℓ0 = 2j + 1, ℓ1 = 0 :

9(2j + 1)2 (2j + 1) − 4(2j + 3)2 = 72u3 + 308u2 + 406u + 143 > 0,

ℓ0 = 2j + 1, ℓ1 = 2j + 1 :

9(2j + 1)2 (4j + 2) − 4(6j + 5)2 = 2(72u3 + 252u2 + 222u + 1) > 0.

Hence (19) holds for all h = 1, with equality if and only if m = j = 1 and ℓ0 = ℓ1 = 2. In that
equality case, A = 4, P ∩(R×{1}) = [c, c+2]×{1} for some c ∈ Z, and P ∩(R×{0}) = [−1, 1]×{0}.
Since P0 := conv{±(c, 1), ±(c + 2, 1)} ⊆ P already has area 4 = A, we have P = P0 . The
unimodular shear (x1 , x2 ) 7→ (x1 − (c + 1)x2 , x2 ) ∈ SL2 (Z) maps P0 onto [−1, 1]2 .
Step 4: Case h ≥ 2 (strict inequality). We show 4G(P )2 < 9(2m + 1)2 A for all h ≥ 2. First
consider pairs (m, h) ∈
/ {(1, 2), (2, 3), (2, 4)}. By (24), it suffices to prove
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A

for all A ∈ [Amin , Amax ],

(25)

where Amin := 2h2 and Amax := min{4(m + 1)2 − 1, 4h(m + 1) − 1} (from (20), (21), (22)). Notice
that the function A 7→ (A + 2h)2 /A = A + 4h + 4h2 /A has derivative 1 − 4h2 /A2 > 0 for all
A > 2h; since Amin = 2h2 > 2h for all h ≥ 2, (A + 2h)2 /A is strictly increasing on [Amin , ∞).
Consequently, verifying (25) at any upper bound Aub ≥ Amax implies (25) on the entire interval
[Amin , Amax ] (for completeness, we also verify the left endpoint Amin explicitly):
• Left endpoint A = 2h2 for all m ≥ 3, h ≥ 2: Inequality (25) reduces to 2(2h + 1)2 (h + 1)2 <
9h2 (2m + 1)2 . Since h ≥ 2, we have 2(2h + 1)(h + 1) = 4h2 + 6h + 2 ≤ h(4h + 7). From 2h2 <
4(m + 1)2 we have (4h)2 < 2(4(m + 1))2 , and from m ≥ 3 we have 72 = 49 ≤ 50 ≤ 2(2m − 1)2 .
Multiplying yields (4h · 7)2 < (2 · 4(m + 1)(2m − 1))2 , so 4h · 7 < 2 · 4(m + 1)(2m − 1), and
expanding (4h + 7)2 gives
2

(4h + 7)2 < 2 4(m + 1) + (2m − 1)

= 2(6m + 3)2 = 18(2m + 1)2 .

Multiplying by h2 /2 yields 2(2h + 1)2 (h + 1)2 ≤ 21 h2 (4h + 7)2 < 9h2 (2m + 1)2 .
• Right endpoint for h = 2 and all m ≥ 2: Here Amax < Aub := 8(m + 1), so by monotonicity
on [Amin , ∞) it suffices to check (25) at Aub = 8(m + 1), i.e., 25(8(m + 1) + 4)2 < 36(2m +
1)2 · 8(m + 1), equivalently (40m + 60)2 < 288(2m + 1)2 (m + 1). Setting u := m − 2 ≥ 0,
the difference is 1152u3 + 7616u2 + 13280u + 2000 > 0.
• Right endpoint for h ≥ 3 and all m ≥ 4: Here Amax < Aub := 4(m + 1)2 , so by monotonicity
on [Amin , ∞) and taking square roots in (25) at Aub = 4(m + 1)2 , it suffices to show
(2h + 1)(4(m + 1)2 + 2h) < 6h(2m + 1)(m + 1). From 2h2 < 4(m + 1)2 we have (2h)2 <
8(m + 1)2 < 9(m + 1)2 , hence 2h < 3(m + 1) and (by parity) 4h + 2 ≤ 6(m + 1). Therefore
6h(2m + 1)(m + 1) − (2h + 1) 4(m + 1)2 + 2h


= h 6(2m + 1)(m + 1) − 8(m + 1)2 − (4h + 2) − 4(m + 1)2


≥ 3(m + 1)(4m − 8) − 4(m + 1)2 = (m + 1)(8m − 28) > 0.
• Remaining five pairs with m ∈ {2, 3}: For (m, h) ∈ {(2, 2), (3, 2), (3, 3), (3, 4), (3, 5)}, (25)
holds directly at both Amin and Amax (exact integer values are listed in Appendix Table 1).
Finally, for the three exceptional pairs (m, h) ∈ {(1, 2), (2, 3), (2, 4)} (all satisfying h > m), we
invoke the following observation: for any integer j ≥ m + 1, no lattice point (x, j) ∈ P ∩ (Z × {j})
can satisfy j | x. Indeed, if x = qj (q ∈ Z), then v := (q, 1) ∈ Z2 \ {0} satisfies jv ∈ P , so
{−jv, . . . , jv} ⊆ P ∩ Rv, yielding G(P ∩ Rv) ≥ 2j + 1 ≥ 2m + 3 > S, contradiction. Since
P ∩ (Z × {j}) is a block of consecutive integers omitting all multiples of j, we obtain nj ≤ j − 1,
and when j = h (integer endpoints) ℓh = nh − 1 ≤ h − 2.
• (m, h) = (1, 2): For j = 2 > 1, n2 ≤ 1 (ℓ2 = 0). Also n0 ≤ 3 and ℓ1 ≤ ℓ0 < 4 gives n1 ≤ 4.
If n1 ≤ 3, then G(P ) ≤ 3 + 6 + 2 = 11 and A ≥ 2(2)2 = 8, so 4G(P )2 ≤ 484 < 648 =
9(3)2 (8) ≤ 9S 2 A. If n1 = 4, then ℓ0 ≥ ℓ1 ≥ 3, so (23) gives A ≥ 3 + 6 + 0 = 9 while
G(P ) ≤ 3 + 8 + 2 = 13, whence 4G(P )2 ≤ 676 < 729 = 9(3)2 (9) ≤ 9S 2 A.
8


• (m, h) = (2, 3): For j = 3 > 2, ℓ3 ≤ 1, so (24) yields G(P ) ≤ A + 1 + 6 + 1 = A + 8 on
A ∈ [18, 35]. Convexity of (A + 8)2 /A reduces the check to the endpoints: 4(26)2 = 2704 <
4050 = 9(5)2 (18) and 4(43)2 = 7396 < 7875 = 9(5)2 (35).
• (m, h) = (2, 4): For j = 3, 4 > 2, we have n3 ≤ 2 and n4 ≤ 3. Together with n0 ≤ 5 and
n1 , n2 ≤ 6 (from ℓj ≤ ℓ0 < 6), we get G(P ) ≤ 5 + 2(6 + 6 + 2 + 3) = 39, while A ≥ 2(4)2 = 32,
giving 4G(P )2 ≤ 6084 < 7200 = 9(5)2 (32) ≤ 9S 2 A.
This completes the proof of Theorem 1.1.

4

Proof of Theorem 1.2 and Corollary 1.3: Symmetric Covering
Reduction

n has 0 ∈ int(K), the central section M := K ∩ L is
Proof of Theorem 1.2. Part (a). Since K ∈ Kos
a full-dimensional origin-symmetric convex body in the k-dimensional space L, with norm ∥ · ∥M .
Let Λ := Zn ∩ A = x0 + Λ0 (x0 ∈ Λ). Fix a lexicographic total order ≺ on Λ0 via a lattice basis,
and define the tie-broken Voronoi cell in ∥ · ∥M :

F0 := x ∈ L : ∥x∥M ≤ ∥x − z∥M ∀z ∈ Λ0 , and 0 ≺ z whenever ∥x∥M = ∥x − z∥M .


Then F0 is Borel measurable, the translates {z + F0 : z ∈ Λ0 } partition L pairwise disjointly,
volk (F0 ) = det(Λ0 ), and by definition of the covering radius µ0 = µΛ0 (M ) (attained by compactness
of M and discreteness of Λ0 ), every x ∈ F0 satisfies ∥x∥M ≤ µ0 . Hence F0 ⊆ µ0 M and, by
symmetry of M , −F0 ⊆ µ0 M .
If K ∩ Λ = ∅, (6) is trivial. Otherwise, the sets {z + F0 : z ∈ K ∩ Λ} are pairwise disjoint
subsets of (K ∩ A) + F0 ⊆ (K ∩ A) + µ0 M , so
G(K ∩ A) det(Λ0 ) ≤ volk (K ∩ A) + µ0 (K ∩ L) .


(26)

µ0
1
t
For any a ∈ K ∩ A and b ∈ K ∩ L, convexity of K gives 1+µ
a + 1+µ
b ∈ K ∩ ( 1+µ
+ L). Thus
0
0
0


1
(K ∩ A) + µ0 (K ∩ L) ⊆ K ∩
1 + µ0


t
+L .
1 + µ0


Taking k-dimensional volume and applying Brunn’s concavity principle for origin-symmetric
convex bodies [20], we obtain


volk (K ∩ A) + µ0 (K ∩ L) ≤ (1 + µ0 ) volk K ∩


k


t
+L
1 + µ0


≤ (1 + µ0 )k volk (K ∩ L). (27)

On the other hand, since µ0 < 1, for every x ∈ (1 − µ0 )M there exists z ∈ Λ0 with x ∈ z + F0 , i.e.,
z − x ∈ −F0 ⊆ µ0 M . Convexity of M gives z = x + (z − x) ∈ (1 − µ0 )M + µ0 M = M = K ∩ L.
S
Hence (1 − µ0 )M ⊆ z∈K∩Λ0 (z + F0 ), so
(1 − µ0 )k volk (K ∩ L) ≤ G(K ∩ L) det(Λ0 ).

(28)

Combining (26), (27), and (28) yields (6).
Part (b). First note two elementary properties of ωsym :
k and full-rank lattice Λ ⊂ span M , wdt (M )µ (M ) ≥ 1 (so ω
• For every M ∈ Kos
sym (M ) ≥ 1).
Λ
Λ
⋆
Indeed, if y0 ∈ Λ \ {0} attains wdtΛ (M ) = 2hM (y0 ), pick x ∈ span M with ⟨y0 , x⟩ = 1/2;
for every z ∈ Λ, |⟨y0 , x − z⟩| ≥ 1/2, so ∥x − z∥M ≥ 1/(2hM (y0 )) = 1/ wdtΛ (M ), giving
µΛ (M ) ≥ 1/ wdtΛ (M ).

9


k and lattice Λ ⊂ Rk , setting
• ωsym (k) ≤ ωsym (k + 1) for all k ≥ 1. Indeed, for any M ∈ Kos
M := M × [−R, R] and Λ := Λ ⊕ Zek+1 with R > max{wdtΛ (M )/2, 1/(2µΛ (M ))} yields
wdtΛ (M ) = wdtΛ (M ) and µΛ (M ) = µΛ (M ).

Now let A ⊂ Rn be a k-dimensional affine plane, and let L′ ⊂ Rn be a central k-plane attaining
e central, dim L
e = k} (the maximum is attained because K ∩ Zn is finite). If
e :L
max{G(K ∩ L)
n
e containing
dimaff (K ∩ A ∩ Z ) ≤ k − 1, then span(K ∩ A ∩ Zn ) extends to a central k-plane L
e ≤ G(K ∩L′ ). Assume now that Λ := Zn ∩A is a k-dimensional
K ∩A∩Zn , so G(K ∩A) ≤ G(K ∩ L)
affine lattice, and set L := A − A, Λ0 := Zn ∩ L, µ0 := µΛ0 (K ∩ L), and W := ωsym (K ∩ L) ≥ 1.
Fix any τ ∈ (0, 1/2). If µ0 ≤ τ , then Part (a) gives G(K ∩ A) ≤


1+τ
1−τ

k


1+τ
1−τ

k

G(K ∩ L) ≤

G(K ∩ L′ ). If µ0 > τ , then wdtΛ0 (K ∩ L) ≤ W/µ0 < W/τ . Because K is origin-symmetric

and convex, 12 (x − y) ∈ K ∩ L for all x, y ∈ K ∩ A, so (K ∩ A) − (K ∩ A) ⊆ 2(K ∩ L). Hence for
every u ∈ Λ⋆0 \ {0},
max ⟨u, x⟩ − min ⟨u, y⟩ =

x∈K∩A

y∈K∩A

max ⟨u, x − y⟩ ≤ 2 max ⟨u, z⟩,

x,y∈K∩A

z∈K∩L

and minimizing over u ∈ Λ⋆0 \{0} gives wdtΛ (K ∩A) ≤ wdtΛ0 (K ∩L) < W/τ . Letting u0 ∈ Λ⋆0 \{0}
attain wdtΛ (K ∩ A), the linear functional x 7→ ⟨u0 , x − x0 ⟩ takes at most ⌊wdtΛ (K ∩ A)⌋ + 1 ≤
⌊W/τ ⌋ + 1 integer values on K ∩ Λ. By the pigeonhole principle, some (k − 1)-dimensional affine
lattice plane B ⊂ A satisfies G(K ∩ A) ≤ (⌊W/τ ⌋ + 1) G(K ∩ B). Extending span(B) to a central
e gives G(K ∩ B) ≤ G(K ∩ L)
e ≤ G(K ∩ L′ ). Taking the infimum over τ ∈ (0, 1/2)
k-plane L
proves (7) for the single optimal central k-plane L′ .
To deduce (8), let k ≥ 2 and W := ωsym (k). Because B12 ⊂ R2 with Z2 has wdt(B12 ) = 2
and µ(B12 ) = 1 (since (1/2, 1/2) lies at ∥ · ∥B 2 -distance 1 from Z2 ), monotonicity gives W ≥
1
k
ωsym (2) ≥ 2, so 2kW ≥ 8 > e2 . On the other hand, by John’s
theorem [11], every M ∈ Kos
√
admits an origin-symmetric
ellipsoid E with E ⊆ M ⊆ k E, whence µΛ (M ) ≤ µΛ (E) and
√
wdtΛ (M ) ≤ k wdtΛ (E). Applying Banaszczyk’s Euclidean transference bound ωell (k) ≤ k [2,
Theorem 2.2] yields the explicit upper bound W = ωsym (k) ≤ k 3/2 . Setting
u := ln(2kW ) − ln ln(2kW ) > 0,
we verify that u < 2k for every integer k ≥ 2: indeed, since 2kW ≤ 2k 5/2 and x 7→ ln x − ln ln x is
increasing on (e, ∞),
u ≤ ln(2k 5/2 ) − ln ln(2k 5/2 ) < ln 2 +

5
ln k < 2k,
2

5
where the final inequality holds because g(k) := 2k − 25 ln k − ln 2 satisfies g ′ (k) = 2 − 2k
> 0 for
7
7
u
k ≥ 2 and g(2) = 4 − 2 ln 2 > 4 − 2 (0.7) = 1.55 > 0. Therefore τ := 2k+u lies strictly in (0, 1/2)
for every k ≥ 2, and gives


1+τ
1−τ

k


= 1+

u
k

k

< eu =

2kW
2kW
W
<
+W +1=
+ 1,
ln(2kW )
u
τ

establishing (8) unconditionally for all k ≥ 2.
n (n ≥ 2) have dim(K ∩ Zn ) = n. Slicing K orthogonal to a widthFinally, for (9), let K ∈ Kos
n
attaining vector y0 ∈ Z \{0} yields an affine hyperplane A with G(K) ≤ (⌊wdt(K)⌋+1) G(K ∩A).
Since wdt(K) ≥ 2, (17) gives ⌊wdt(K)⌋ + 1 ≤ 32 wdt(K) ≤ π6 (n!)1/n voln (K)1/n , and applying the
definition of Qn−1 gives dn ≤ π6 (n!)1/n Qn−1 (for n = 2, Q1 = 4/3 is proved in Theorem 1.4, while
for n ≥ 3, (8) with k = n − 1 gives the asymptotic order).
Proof of Corollary 1.3. Part (i) follows directly from (8) and (9) upon substituting
Banaszczyk’s
√
bound ωsym (k) ≤ Ck(1 + log k) [3] (or, contingently, the bound ω(k) = O(k log k) of [16]) and
(n!)1/n ≤ n.
10


For Part (ii), every central k-section E ∩ L of an ellipsoid E ∈ En is a k-dimensional ellipsoid,
so Banaszczyk [2, Theorem 2.2] gives ωsym (E ∩ L) ≤ k. Plugging W = k into (7) with u =
2k2
k2
ln(2k 2 ) − ln ln(2k 2 ) < 2k yields Qell
k ≤ ln(2k2 )−ln ln(2k2 ) + k + 1 = (1 + o(1)) ln k . Combining
with (18), ⌊wdt(E)⌋ + 1 ≤ 32 wdt(E) ≤
3

6
1/n ,
2/n voln (E)
ωn

−2/n

and ωn

n
= (1 + o(1)) 2πe
yields

3 n
dell
n ≤ (1 + o(1)) πe ln n .
For Part (iii), the K-convexity constant κ(X) of a normed space X is monotone under passage
to subspaces (κ(Y ) ≤ κ(X) for Y ⊆ X). Hence every central k-section K ∩ L of K ∈ Bn (C0 )
satisfies κ(XK∩L ) ≤ C0 , so [3] gives ωsym (K ∩ L) ≤ C1 C0 k, and substituting into (7) and (9)
yields the claim.

5

Proof of Theorem 1.4: Oblique Lattice Prisms and Qk >
k/(2 ln k)

n and let A = x + L be a 1Proof of Theorem 1.4. Step 1: Exact value Q1 = 4/3. Let K ∈ Kos
0
dimensional affine line containing r := G(K ∩ A) ≥ 1 lattice points. If r ≤ 3, pick u ∈ K ∩ A ∩ Zn ;
if u = 0 then A = L and the ratio is 1, while if u ̸= 0 then {−u, 0, u} ⊆ K ∩ Ru, giving
maxL′ G(K ∩ L′ ) ≥ 3 and ratio ≤ 1 < 4/3. If r ≥ 4, the r lattice points in K ∩ A span a segment of
length ath least r −1 iin units of the primitive generator v0 of Zn ∩L, so (K ∩A)−(K ∩A) ⊆ 2(K ∩L)
r−1
v0 ⊆ K ∩ L. Hence G(K ∩ L) ≥ 2⌊(r − 1)/2⌋ + 1. For every integer r ≥ 4,
implies − r−1
2 , 2
3r ≤ 4(2⌊(r − 1)/2⌋ + 1) (with equality at r = 4 and strict inequality for r ≥ 5). Thus Q1 ≤ 4/3.

Step 2: Lattice-point counts on the oblique prism Kk,M . Fix k ≥ 1 and an odd integer M =
2m + 1 ≥ 1, and let


Kk,M := conv ± [0, M ]k × {1} ⊂ Rk+1 .
k+1 and K
k
Clearly Kk,M ∈ Kos
k,M ⊆ R ×[−1, 1], so every lattice point of Kk,M has xk+1 ∈ {−1, 0, 1}.

• On xk+1 = 1: Kk,M ∩ {xk+1 = 1} = [0, M ]k × {1}, so G(Kk,M ∩ {xk+1 = 1}) = (M + 1)k .
By symmetry, G(Kk,M ∩ {xk+1 = −1}) = (M + 1)k .
• On xk+1 = 0: every point in Kk,M ∩ {xk+1 = 0} has the form 12 (u, 1) + 12 (−v, −1) =
with u, v ∈ [0, M ]k , so
M M
Kk,M ∩ {xk+1 = 0} = − ,
2 2


k

u−v
2 ,0


1
1 k
× {0} = −m − , m +
× {0}.
2
2


Because M = 2m + 1 is odd, the integer points in this slice are precisely {−m, . . . , m}k × {0},
of cardinality (2m + 1)k = M k . (Taking M even would yield (M + 1)k lattice points on
xk+1 = 0 and eliminate the separation.)
• On any non-horizontal central hyperplane H = {x ∈ Rk+1 : ⟨a, x⟩ = 0} (a ̸= 0, a not parallel
to ek+1 ): there exists j ∈ {1, . . . , k} with aj ̸= 0. On xk+1 = 1, for each fixed choice of the
P
k − 1 coordinates (xi )i∈{1,...,k}\{j} ∈ {0, . . . , M }k−1 , the linear equation ki=1 ai xi + ak+1 = 0
has at most one solution xj , so |Kk,M ∩ H ∩ {xk+1 = 1}| ≤ (M + 1)k−1 . By symmetry,
|Kk,M ∩ H ∩ {xk+1 = −1}| ≤ (M + 1)k−1 , and identically |Kk,M ∩ H ∩ {xk+1 = 0}| ≤ M k−1 .
Summing over xk+1 ∈ {−1, 0, 1} gives
G(Kk,M ∩ H) ≤ 2(M + 1)k−1 + M k−1 .
Comparing G(Kk,M ∩ {xk+1 = 1}) = (M + 1)k against max{M k , 2(M + 1)k−1 + M k−1 } establishes (11). Taking k = 1, m = 1 (M = 3) gives Q1 ≥ 4/3, completing Q1 = 4/3.
Step 3: Proof of Qk > k/(2 ln k) for all k ≥ 2. For 2 ≤ k ≤ 19, the explicit odd choices of M
listed in Appendix Table 2 satisfy both (M + 1)k /M k > k/(num/1000) and (M + 1)k /(2(M +
11


1)k−1 + M k−1 ) > k/(num/1000), where each rational lower bound num/1000 ≤ 2 ln k is certified
in our zero-float rational Python suite (via the convergent Gregory-Mercator series with explicit
tail bounds) and the integer cross-multiplied comparisons against num/1000 are additionally
machine-checked in Lean 4.
Now let k ≥ 20, and choose the odd integer
k
+ 1.
M := 2
2 ln k


Then lnkk + 1 ≤ M < lnkk + 3. We bound both terms in (11):
x
2x
1. Horizontal term ((M +1)/M )k : Using ln(1+x) ≥ 1+x/2
for x > 0 (since f (x) = ln(1+x)− 2+x
2

x
satisfies f (0) = 0 and f ′ (x) = (1+x)(2+x)
2 > 0), we obtain


k ln 1 +

1
M


≥

7(ln k)2
k
k
ln k
≥
ln
k
−
>
=
.
ln k
M + 1/2
k/ ln k + 7/2
2k
1 + 7 2k
2

On [20, ∞) (note 20 > e2 ), the function k 7→ 7(ln2kk) is strictly decreasing (its derivative is
7 ln k(2−ln k)
< 0), while k 7→ ln(2 ln k) is strictly increasing. Evaluating at k = 20 gives
2k2
7(ln 20)2
< 1.570523 < 1.790335 < ln(2 ln 20).
40


k
1
Hence k ln(1 + 1/M ) > ln k − ln(2 ln k) = ln 2 ln
k , i.e., 1 + M

k

k
> 2 ln
k.

2. Non-horizontal term (M + 1)/(2 + (M/(M + 1))k−1 ): Since M + 1 ≥ lnkk + 2, the desired

k
k
M +1
k−1 ,
inequality 2+(M/(M
> 2 ln
k is equivalent to 2(M + 1) > ln k 2 + (M/(M + 1))
+1))k−1
which follows from

k−1
M
k
< 4.
ln k M + 1
Using 1 − x ≤ e−x and M + 1 < lnkk + 4, we have
logarithms it suffices to prove
ln k −


M
M +1

k−1


≤ exp − k/ k−1
ln k+4 , so taking

4(ln k)2 + ln k
k−1
=
< ln 4 + ln ln k.
k/ ln k + 4
k + 4 ln k

2

k) +ln k
4 ln k+1
Set ψ(k) := 4(ln
= k/
k+4 ln k
ln k+4 and substitute t := ln k ≥ ln 20 > 2.99. Differentiating
4t+1
t
ψ(e ) = et /t+4 with respect to t yields numerator 4(et /t + 4) − (4t + 1)et (t − 1)/t2 =
16 − et (4t2 − 7t − 1)/t2 . For t ≥ ln 20, both 4t2 − 7t − 1 and et /t2 are strictly increasing
(for t ≥ 2), with 4t2 − 7t − 1 > 13.8 and et /t2 > 2.22 (as 20/(ln 20)2 ≈ 2.2286), so
et (4t2 − 7t − 1)/t2 > 13.8 × 2.22 > 30 > 16. Hence ψ(k) is strictly decreasing on [20, ∞),
and evaluating at k = 20 gives

4(ln 20)2 + ln 20
< 1.216067 < 1.386294 < ln 4 < ln 4 + ln ln k.
20 + 4 ln 20
Therefore both competing bounds in (11) strictly exceed k/(2 ln k) for every k ≥ 2.

12


6

Proof of Theorem 1.5: Dual Projection-Width Bound and
Linear Regime

Proof of Theorem 1.5. Part (a). Let y0 ∈ Zn \ {0} attain wdt(K) = 2λ1 (K ⋆ , Zn ), and set
λ1 := ∥y0 ∥K ⋆ = 12 wdt(K) > 0. Necessarily y0 is primitive, so H0 := y0⊥ and Λ0 := Zn ∩ H0 satisfy
Λ⋆0 = πH0 (Zn ). By section-projection duality for polar bodies [20], (K ∩ H0 )⋆H0 = πH0 (K ⋆ ), so for
every v ′ ∈ H0 ,
∥v ′ ∥(K∩H0 )⋆ = inf ∥v ′ + βy0 ∥K ⋆ .
β∈R
′
⋆
Take any nonzero v ∈ Λ0 \ {0}, and pick v ∈ Zn with πH0 (v) = v ′ . Then v = v ′ + αy0 for
some α ∈ R. Since K ⋆ is compact and 0 ∈ int(K ⋆ ), the infimum above is attained at some

β ∗ ∈ R: ∥v ′ + β ∗ y0 ∥K ⋆ = ∥v ′ ∥(K∩H0 )⋆ . Choose m ∈ Z such that |α − m − β ∗ | ≤ 21 , and set
w := v − my0 ∈ Zn . Because πH0 (w) = v ′ ̸= 0, we have w ∈ Zn \ {0}, so ∥w∥K ⋆ ≥ λ1 . By the
triangle inequality and symmetry of ∥ · ∥K ⋆ ,
λ1 ≤ ∥w∥K ⋆ = (v ′ + β ∗ y0 ) + (α − m − β ∗ )y0 K ⋆

1
≤ ∥v ′ ∥(K∩H0 )⋆ + |α − m − β ∗ | ∥y0 ∥K ⋆ ≤ ∥v ′ ∥(K∩H0 )⋆ + λ1 .
2
1
′
′
⋆
Hence ∥v ∥(K∩H0 )⋆ ≥ 2 λ1 for all v ∈ Λ0 \ {0}, and multiplying by 2 yields wdtΛ0 (K ∩ H0 ) ≥ λ1 =
1
2 wdt(K).
To verify sharpness in every dimension n ≥ 2, consider K (n) = {x ∈ Rn : |xn | ≤ 1, |2x1 + xn | ≤
1, |xi | ≤ 1 for 2 ≤ i ≤ n − 1}. Its lattice points include the n linearly independent vectors
en , −e1 + en , e2 , . . . , en−1 , so dim(K (n) ∩ Zn ) = n. Because K (n) = {x : |⟨cj , x⟩| ≤ 1, 1 ≤ j ≤ n}
with c1 = 2e1 + en , cn = en , and ci = ei (2 ≤ i ≤ n − 1), its polar is (K (n) )⋆ = conv{±c1 , . . . , ±cn }.
P
Writing any y = (y1 , . . . , yn ) ∈ Zn in the basis {c1 , . . . , cn } as y = y21 c1 + (yn − y21 )cn + n−1
i=2 yi ci ,
we have
2∥y∥(K (n) )⋆ = |y1 | + |2yn − y1 | + 2

n−1
X

|yi |.

i=2

For every y ∈ Zn \ {0}, if y1 is odd then both |y1 | ≥ 1 and |2yn − y1 | ≥ 1, while if y1 is even then
every term is an even nonnegative integer with at least one term ≥ 2; in all cases 2∥y∥(K (n) )⋆ ≥ 2,
i.e., ∥y∥(K (n) )⋆ ≥ 1, with equality at y0 = en . Hence wdt(K (n) ) = 2. On H0 = e⊥
n = {xn = 0},
(n)
n−2
the section is K ∩ H0 = [−1/2, 1/2] × [−1, 1]
, whose lattice width along e1 ∈ Λ⋆0 = Zn−1 is
1
(n)
(n)
wdtΛ0 (K ∩ H0 ) = 1 = 2 wdt(K ).
Part (b). Suppose wdt(K) ≥ 4(n − 1) ωsym (n − 1) (n ≥ 2). Since ωsym (n − 1) ≥ ωsym (1) = 1,
we have wdt(K) ≥ 4, so ⌊wdt(K)⌋ + 1 ≤ 54 wdt(K). Let y0 ∈ Zn \ {0} attain wdt(K), H0 = y0⊥ ,
Λ0 = Zn ∩ H0 , and µ0 := µΛ0 (K ∩ H0 ). By Part (a) and the symmetric flatness theorem in
dimension n − 1,
µ0 ≤

2 ωsym (n − 1)
1
1
ωsym (n − 1)
≤
≤
≤ < 1.
wdtΛ0 (K ∩ H0 )
wdt(K)
2(n − 1)
2

Choosing a parallel hyperplane A = t + H0 maximizing G(K ∩ (s + H0 )), we have G(K) ≤
(⌊wdt(K)⌋ + 1) G(K ∩ A). Applying Theorem 1.2(a) with k = n − 1 gives


G(K ∩ A) ≤


1 + µ0
1 − µ0

n−1

G(K ∩ H0 ) ≤


2n − 1
2n − 3

n−1

G(K ∩ H0 ).

n−1

We claim f (n) := 2n−1
≤ 3 for all n ≥ 2, with limn→∞ f (n) = e. Indeed, direct rational
2n−3
evaluation gives f (2) = 3, f (3) = 25/9 < 3, f (4) = 343/125 < 3, f (5) =
 6561/2401
 < 3, and
2
f (6) = 161051/59049 < 3, while for all n ≥ 7 we have ln f (n) = (n − 1) ln 1 + 2n−3 < 2(n−1)
2n−3 =
1
5
1 + 2n−3
≤ 12
11 < 1.091 < ln 3, so f (n) < 3. Combining with ⌊wdt(K)⌋ + 1 ≤ 4 wdt(K) ≤
5
1/n vol (K)1/n from (17) yields (14). As n → ∞, f (n) → e, (⌊wdt(K)⌋ + 1)/ wdt(K) → 1,
n
π (n!)
and (n!)1/n ∼ n/e, so the leading coefficient is e · π4 · ne = π4 n.

13


7

√
Proof of Theorem 1.6: Sharp-Order Θ( n) Volume Slicing

Proof of Theorem 1.6. Upper bound (15). Both sides of (15) are invariant under invertible linear
transformations (K, Λ) 7→ (T K, T Λ) (with dual vectors transforming as y 7→ T −⊤ y, so voln−1 (T K∩
(T −⊤ y)⊥ )/ det(T Λ ∩ (T −⊤ y)⊥ ) = voln−1 (K ∩ y ⊥ )/ det(Λ ∩ y ⊥ )), and separately homogeneous of
degree n under K 7→ αK and of degree −n under Λ 7→ βΛ (α, β > 0). Applying an invertible linear
transformation and rescaling K and Λ independently, we may assume without
loss of generality
R
that det(Λ) = 1 and that K is in isotropic position with voln (K) = 1, i.e., K ⟨x, θ⟩2 dx = L2K for
every θ ∈ S n−1 .
Define the intersection body IK of K via its radial function ρIK (θ) := voln−1 (K ∩ θ⊥ ) for
n , Busemann’s theorem [6] asserts that IK is an origin-symmetric
θ ∈ S n−1 . Because K ∈ Kos
n
convex body in R . For every θ ∈ S n−1 , the marginal densityR fθ (t) := voln−1 (K ∩ (tθ + θ⊥ ))
is an even log-concave probability density on R with variance R t2 fθ (t) dt = L2K . By Hensley’s
theorem [9, √
Lemma 4], every
even log-concave probability density f on R with variance σ 2 satisfies
√
f (0) σ ≥ 1/ 12 = 1/(2 3). Hence

Thus IK ⊇ 2√31L

K

1
for all θ ∈ S n−1 .
ρIK (θ) = fθ (0) ≥ √
2 3 LK
√
B2n , so voln (IK) ≥ (2 3 LK )−n ωn .

Set r := 2 voln (IK)−1/n . Then voln (r ·IK) = 2n = 2n det(Λ⋆ ), so by Minkowski’s first theorem
there exists a nonzero vector in (r · IK) ∩ Λ⋆ ; dividing by its integer content yields a primitive
vector y0 ∈ Λ⋆ \ {0} with y0 ∈ r · IK. Equivalently,
√
∥y0 ∥2
2
4 3 LK
= ∥y0 ∥IK ≤ r =
.
≤
1/n
voln (IK)1/n
voln−1 (K ∩ y0⊥ )
ωn
Since y0 ∈ Λ⋆ is primitive and det(Λ) = 1, we have det(Λ ∩ y0⊥ ) = ∥y0 ∥2 , giving the first inequality
p
√
−1/n
in (15). The second inequality follows from ωn
= Γ(n/2 + 1)1/n / π ≤ n/(2π) for all n ≥ 2
(equivalently Γ(x + 1) ≤ xx for all x = n/2
equality at n = 2 and strict inequality
√ ≥ 1, with
x
1/(12x)
for n ≥ 3 by Stirling’s bound Γ(x + 1) ≤ 2πx(x/e) e
for x ≥ 2 and direct evaluation at
x = 3/2). By Klartag and Lehec [12], LK ≤ CKL is bounded by an absolute constant, giving
√
O( n).
Matching lower bound (16). By the Minkowski-Hlawka theorem [10] together with Mahler’s
compactness theorem (see [8, Theorem 2, Section 19]), for every n ≥ 2 there exists a unimodular
lattice Λ′ ⊂ Rn achieving


2ζ(n) 1/n
.
λ1 (B2n , Λ′ ) ≥
ωn
Setting Λ := (Λ′ )⋆ yields a unimodular lattice whose dual is Λ⋆ = Λ′ . Take K = B2n (equivalently,
apply T ∈ SLn (R) mapping Λ to Zn and set E := T B2n ). For every primitive y0 ∈ Λ⋆ \ {0}, we
have voln−1 (B2n ∩ y0⊥ ) = ωn−1 and det(Λ ∩ y0⊥ ) = ∥y0 ∥2 ≥ λ1 (B2n , Λ⋆ ). Therefore
1−1/n

1−2/n

voln (B2n )
ωn
ωn
=
∥y0 ∥2 ≥
(2ζ(n))1/n .
n
⊥
ω
ω
voln−1 (B2 ∩ y0 )
n−1
n−1
voln (B2n )1/n
det(Λ ∩ y0⊥ )
p
√
−1/n
Using Stirling’s asymptotic ωn /ωn−1 = π Γ((n + 1)/2)/Γ(n/2 + 1) = (1 + o(1))
2π/n, ωn
=
√
p
n
1/n
(1+o(1)) n/(2πe), and (2ζ(n))
→ 1, the right-hand side equals (1+o(1)) e√2π , proving (16).

8

Formal Verification and Reproducibility

The discrete algebraic inequalities, rational certificates, and transcendental bounds in this work
are independently verified across four layers in the public MIT companion repository at https:
14


//github.com/lluiseriksson/koldobsky-discrete-slicing-bounds, each with an explicitly
delineated scope:
1. Zero-float exact rational verification (verify/verify_zero_float.py): Passes an
AST self-audit AST_AUDIT=(0,0,0) (zero float literals, zero float() calls, zero floating-point
library imports). All transcendental bounds (ln k for k = 2..19, ln 2, ln 4, ln 20, ln(2 ln 20), π,
e, and the k ≥ 20 derivative inequalities) are certified from scratch in fractions.Fraction
using convergent Gregory-Mercator and Machin series with explicit |y| < 1 assertions and
rigorous remainder tails. Produces verify/certificates.json.
2. 50-digit arbitrary-precision check (verify/hp_check.py): Independently checks all
asymptotic constants, Lambert-W ellipsoid balancing points, k = 2..500 prism lower bounds,
and Stirling volume bounds at 50 decimal digits via mpmath (HP_ALL_PASS).
3. Adversarial test suite (tests/test_verification.py): Runs under pytest -v -W
error, including negative controls demonstrating that (i) any constant c < 3/2 fails on
[−1, 1]2 and c = 1.49 fails on K1,3
√, (ii) dropping origin-symmetry violates d2 = 3/2 (simplex
conv{(0, 0), (1, 0), (0, 1)} gives 3/ 2 > 3/2), (iii) even M = 2m collapses the Kk,M separation
ratio to 1, and (iv) any constant c > 1/2 fails on the witness K (n) .
4. Pure-Init Lean 4.36.0 formalization (lean/): Compiles cleanly under lake build with
-DwarningAsError=true, zero Mathlib dependencies, zero sorry, admit, native_decide,
or grind, and zero Classical.choice. All 29 audited declarations in AuditAxioms.lean
depend only on standard Lean Init axioms contained in {propext, Quot.sound}.
Explicit scope boundary. Because pure-Init Lean 4.36.0 contains no real-number library, all
transcendental inequalities (including num/1000 ≤ 2 ln k for k = 2..19, the k ≥ 20 logarithmic
bounds in Theorem 1.4, the n ≥ 7 bound ln f (n) < ln 3 in Theorem 1.5(b), and the π, e bounds in
Theorem 1.6) are certified exclusively in our zero-float rational Python and 50-digit mpmath layers,
not in Lean. Likewise, the continuous convex-geometric theorems (Minkowski’s first theorem,
Mahler’s 2D volume product bound, Pick’s theorem, Brunn’s concavity principle, John’s theorem,
Banaszczyk’s flatness theorems, Kuperberg’s reverse Blaschke-Santalo inequality, Busemann’s
theorem, Hensley’s inequality, Klartag-Lehec’s isotropic constant bound, and Minkowski-Hlawka)
are established analytically on paper in Sections 3 through 7. Table 4 lists all 29 Lean 4.36.0
declarations and their exact integer/natural-number propositions.

A

Self-Contained Exact Certificates and Lean Scope Table

All exact integer and rational parameters below match verify/certificates.json digit-for-digit.

References
[1] M. Alexander, M. Henk, and A. Zvavitch, A discrete version of Koldobsky’s slicing inequality,
Israel J. Math. 222 (2017), no. 1, 261-278. (arXiv:1511.02702)
[2] W. Banaszczyk, New bounds in some transference theorems in the geometry of numbers, Math.
Ann. 296 (1993), no. 4, 625-635.
[3] W. Banaszczyk, Inequalities for convex bodies and polar reciprocal lattices in Rn . II. Application
of K-convexity, Discrete Comput. Geom. 16 (1996), no. 3, 305-311.
[4] P. Bizeul, The slicing conjecture via small ball estimates, preprint (2025), arXiv:2501.06854.
[5] J. Bourgain, On high-dimensional maximal functions associated to convex bodies, Amer. J.
Math. 108 (1986), no. 6, 1467-1476.
15


Table 1: Exact finite (m, h) endpoint verification for Theorem 1.1 (Step 4, m ∈ {2, 3} and the
three divisibility cases).
Case (m, h)

A

Inequality verified

LHS

RHS

Margin

(2, 2)
(2, 2)
(3, 2)
(3, 2)
(3, 3)
(3, 3)
(3, 4)
(3, 4)
(3, 5)
(3, 5)

8
23
8
31
18
47
32
63
50
63

(2h + 1) (A + 2h) < 9h (2m + 1) A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A
(2h + 1)2 (A + 2h)2 < 9h2 (2m + 1)2 A

3,600
18,225
3,600
30,625
28,224
137,641
129,600
408,321
435,600
644,809

7,200
20,700
14,112
54,684
71,442
186,543
225,792
444,528
551,250
694,575

3,600
2,475
10,512
24,059
43,218
48,902
96,192
36,207
115,650
49,766

(1, 2), n1 ≤ 3
(1, 2), n1 = 4
(2, 3)
(2, 3)
(2, 4)

8
9
18
35
32

4G2 < 9S 2 A (G ≤ 11)
4G2 < 9S 2 A (G ≤ 13)
4(A + 8)2 < 9S 2 A
4(A + 8)2 < 9S 2 A
4G2 < 9S 2 A (G ≤ 39)

484
676
2,704
7,396
6,084

648
729
4,050
7,875
7,200

164
53
1,346
479
1,116

2

2

2

2

Table 2: Exact oblique prism lower-bound certificates Qk (Kk,M ) > k/(2 ln k) for k = 2, . . . , 19 (Theorem 1.4). Here num/1000 ≤ 2 ln k is certified in zero-float rational Python; ⌊106 Qk (Kk,M )⌋/106
is the exact decimal truncation.
k

M

num (≤ 2000 ln k)

Qk (Kk,M ) exact decimal floor

k/(num/1000)

Strictly >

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

3
5
5
5
5
7
7
7
7
7
9
9
9
9
9
9
11
11

1386
2197
2772
3218
3583
3891
4158
4394
4605
4795
4969
5129
5278
5416
5545
5666
5780
5888

1.454545 (16/11)
1.728000 (216/125)
2.073600 (1296/625)
2.417158 (7776/3217)
2.498045 (46656/18677)
2.546499
2.910285
3.326040
3.477266
3.535012
3.540706
3.934117
4.371242
4.486783
4.533315
4.576026
4.788440
5.223753

1.443001
1.365498
1.443001
1.553760
1.674574
1.799023
1.924002
2.048248
2.171553
2.294056
2.414973
2.534607
2.652520
2.769572
2.885482
3.000353
3.114187
3.226902

Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes
Yes

Table 3: Explicit rational upper bounds on Qell
k from Theorem 1.2(b) with ωell (k) ≤ k, evaluated
at simple near-balanced rational τ ∈ Q ∩ (0, 1/2) (not globally optimized over R).
k

2

3

5

10

20

50

100

τ ∈ Q ∩ (0, 1/2)
Certified UB on Qell
k

1/4
9

23/100
14

1/5
26

3/20
67

21/200
191

61/1000
820

39/1000
2565

16


Table 4: The 29 pure-Init Lean 4.36.0 declarations audited in AuditAxioms.lean. Each declaration depends only on standard Lean Init axioms contained in {propext, Quot.sound}, with
no Mathlib, real numbers, or transcendental functions. In Exact2D, the identifier k denotes the
integer half-width h of Section 3.
Module (count)

Lean 4.36.0 Declarations

Exact Int/Nat Proposition Checked

Exact2D (12
decls., Thm. 1.1
Step 3)

k1_even_left, k1_even_right_identity,
k1_even_right, k1_even_right_strict,
k1_odd_left, k1_odd_right,
k1_quadratic_convex_le,
k1_quadratic_convex_lt_of_left,
k1_even_all, k1_even_strict_unless_eq,
k1_odd_all, k1_L0_eq_1

Exact integer endpoint polynomial
identities/inequalities and quadratic
interpolation in ℓ1 ∈ [0, ℓ0 ] for all j ≥ 1,
proving
4(2j + 3 + 2ℓ1 )2 ≤ 9(2j + 1)2 (ℓ0 + ℓ1 )
with equality iff j = 1, ℓ0 = ℓ1 = 2, plus
4 · 52 < 9 · 32 · 2.

Exact2D (5 decls.,
Thm. 1.1 Step 4)

k2_right_endpoint, kge2_left_endpoint,
kge3_right_endpoint,
finite_mk_endpoints,
divisibility_cases_exact

Integer inequalities
(40m + 60)2 < 288(2m + 1)2 (m + 1)
(m ≥ 2),
2(2h + 1)2 (h + 1)2 < 9h2 (2m + 1)2
(m ≥ 3),
(2h+1)(4(m+1)2 +2h) < 6h(2m+1)(m+1)
(m ≥ 4, h ≥ 3), plus all 15 rows of
Table 1.

ObliquePrism (7
decls., Thm. 1.4)

exact_Q1_upper, exact_Q1_small,
exact_Q1_lower_K13,
prism_nonhoriz_denom_bound,
prism_small_k_certs, k2_beats_asym,
prism_k2_to_19_rational_table

3r ≤ 4(2⌊(r − 1)/2⌋ + 1) (r ≥ 4), K1,3
counts,
2(M + 1)k−1 + M k−1 ≤ 3(M + 1)k−1 ,
rational ratios for k = 1..10, and integer
cross-multiplied inequalities against the
rational table num/1000 for k = 2..19
(num/1000 ≤ 2 ln k certified in Python,
not Lean).

ProjectionWidth
(5 decls.,
Thm. 1.5)

projection_width_algebraic_core,
integer_half_rounding,
sharpness_witness_dual_norm,
sharpness_witness_equality,
large_width_factor_small_n

Integer deduction λ1 ≤ nw ≤
nopt + r ∧ 2r ≤ λ1 =⇒ λ1 ≤ 2nopt ,
integer half-rounding,
2 ≤ |y1 | + |2yn − y1 | + 2r for nonzero
(y1 , yn , r) ∈ Z2 × N, and
(2n − 1)n−1 ≤ 3(2n − 3)n−1 for n = 2..12
(n ≥ 7 via ln 3 proved analytically /
Python).

17


[6] H. Busemann, A theorem on convex bodies of the Brunn-Minkowski type, Proc. Natl. Acad.
Sci. USA 35 (1949), 27-31.
[7] A. Freyer and M. Henk, Polynomial bounds in Koldobsky’s discrete slicing problem, Proc.
Amer. Math. Soc. 152 (2024), no. 7, 3063-3074. (arXiv:2303.15976)
[8] P. M. Gruber and C. G. Lekkerkerker, Geometry of Numbers, 2nd ed., North-Holland
Mathematical Library, vol. 37, North-Holland, Amsterdam, 1987.
[9] D. Hensley, Slicing convex bodies, bounds for slice area in terms of the body’s covariance,
Proc. Amer. Math. Soc. 79 (1980), no. 4, 619-625.
[10] E. Hlawka, Zur Geometrie der Zahlen, Math. Z. 49 (1943), 285-312.
[11] F. John, Extremum problems with inequalities as subsidiary conditions, Studies and Essays
Presented to R. Courant on his 60th Birthday, Interscience, New York, 1948, 187-204.
[12] B. Klartag and J. Lehec, Affirmative resolution of Bourgain’s slicing problem using Guan’s
bound, preprint (December 2024), arXiv:2412.15044.
√
[13] A. Koldobsky, A d estimate for measures of hyperplane sections of convex bodies, Adv.
Math. 254 (2014), 33-40.
[14] A. Koldobsky, Slicing inequalities for measures of convex bodies, Adv. Math. 283 (2015),
473-488.
[15] G. Kuperberg, From the Mahler conjecture to Gauss linking integrals, Geom. Funct. Anal. 18
(2008), no. 3, 870-892.
[16] B. Letwin, V. Reis, and T. Rothvoss, Strongly log-concave measures and lattices, preprint
(October 2026), arXiv:2610.29238.
[17] K. Mahler, Ein Minimalproblem für konvexe Polygone, Mathematica (Zutphen) B 7 (1939),
118-127.
[18] O. Regev, A note on Koldobsky’s lattice slicing inequality, preprint (August 2016),
arXiv:1608.04945.
[19] V. Reis and T. Rothvoss, The subspace flatness conjecture and faster integer programming,
Proc. 64th IEEE FOCS (2023), 974-988. (arXiv:2303.14605)
[20] R. Schneider, Convex Bodies: The Brunn-Minkowski Theory, 2nd expanded ed., Encyclopedia
of Mathematics and its Applications, vol. 151, Cambridge University Press, Cambridge, 2014.

18
