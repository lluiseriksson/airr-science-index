# Maximal Codimension-Two Projections of the Regular Simplex: All-Dimension Resolution of Filliman's Conjecture via Skew-Symmetric Gale Contraction

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-69NAJGNZV58SM8MH/](https://airr.science/papers/ARR-2026-69NAJGNZV58SM8MH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-69NAJGNZV58SM8MH/ARR-2026-69NAJGNZV58SM8MH-v1.pdf](https://airr.science/papers/ARR-2026-69NAJGNZV58SM8MH/ARR-2026-69NAJGNZV58SM8MH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-69NAJGNZV58SM8MH` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Convex Geometry, Spectral Graph Theory, Probability
- **Keywords:** regular simplex, orthogonal projections, Filliman conjecture, Gale duality, skew-symmetric matrices, antipodal cycle Poincare inequality, discrete contraction, random triangle area, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.88/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202669najgnzv58sm8mh.v1](https://n2t.net/ark:/77985/a1arr202669najgnzv58sm8mh.v1)

## How to Cite

> Lluis Eriksson (2026). Maximal Codimension-Two Projections of the Regular Simplex: All-Dimension Resolution of Filliman's Conjecture via Skew-Symmetric Gale Contraction. AIRR.SCIENCE, ARR-2026-69NAJGNZV58SM8MH (v1). https://airr.science/papers/ARR-2026-69NAJGNZV58SM8MH/

```bibtex
@article{arr_2026_69najgnzv58sm8mh,
  author  = {Lluis Eriksson},
  title   = {{Maximal Codimension-Two Projections of the Regular Simplex: All-Dimension Resolution of Filliman's Conjecture via Skew-Symmetric Gale Contraction}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-69NAJGNZV58SM8MH (v1)},
  url     = {https://airr.science/papers/ARR-2026-69NAJGNZV58SM8MH/},
}
```

## Abstract

Let Delta_n = conv{e_1,...,e_{n+1}} in R^{n+1} be the regular n-simplex of edge length sqrt(2), lying in the affine hyperplane {z in R^{n+1}: sum z_a = 1} parallel to 1^perp = R^n. In 1990, Paul Filliman determined the maximal (n-2)-dimensional orthogonal projections of Delta_n for n <= 8 and conjectured that, for every n >= 3, the maximal (n-2)-dimensional projection volume is attained by projecting along a two-dimensional subspace whose Gale diagram consists of three balanced clusters of cardinalities w_1*, w_2*, w_3* in {floor((n+1)/3), ceil((n+1)/3)} summing to N = n+1. We resolve Filliman's codimension-two conjecture unconditionally for all dimensions n >= 3 and establish the complete necessary-and-sufficient characterization of all maximizing subspaces in G(n,n-2): max vol_{n-2}(proj_H(Delta_n)) = sqrt(w_1* w_2* w_3*) / (n-2)!, attained if and only if H = {z in R^N: sum_{a in V_i} z_a = 0 for i=1,2,3} for a balanced partition V_1 u V_2 u V_3 = {1,...,N}. The proof introduces a skew-symmetric Gale spectral formulation equating the scaled projection volume of every non-antipodal subspace to (1/(2 sqrt(N))) u*(-iK)u <= ||K||_op / sqrt(N), collapses adjacent rays to an odd m-star K_m(p) (m = 2r+1 >= 3), proves the cumulative polygon variational identity v*(-iK_m(p))v = Phi_m(P) and exact isospectrality between -K_m(p)^2 and the antipodal-cycle Poincare operator L_p^+ V, and establishes a universal zero-sum conservation law sum_k Delta_k / (p_{k-1} p_{k+r}) = 0 for two-vertex antipodal contractions that yields strict spectral monotonicity ||K_m(p)||_op < max_k ||K_{m-2}(p^(k))||_op for all odd m >= 5. Corollaries include the sharp antipodal-cycle discrete Poincare constant 1/27, the exact uniform odd-star spectrum sigma_j = 1/(2m sin(pi j/m)), and the sharp planar random-triangle area inequality E[area(X_1 X_2 X_3) 1_{0 in int}] <= (1/(2 sqrt(3))) E[||X||^2] for all square-integrable Borel laws on R^2. Core cleared-denominator integer identities, the 27-case Boolean sign identity, all-N discrete balanced-triple maximality and uniqueness, and the universal all-odd-m zero-sum conservation law (26 declarations) are formalized in pure Init-only Lean 4.36.0 (standard axioms within {propext, Quot.sound}), alongside AST=(0,0,0) exact-Q and 256-bit Arb certifications.

## Full Text

AIRR.SCIENCE · ARR-2026-69NAJGNZV58SM8MH v1 [Mathematics] 16 Dec 2026

Maximal Codimension-Two Projections of the
Regular Simplex:
All-Dimension Resolution of Filliman’s Conjecture via
Skew-Symmetric Gale Contraction
Lluis Eriksson
December 2026

Abstract
√
Let ∆n = conv{e1 , . . . , en+1 } ⊂ Rn+1 be the regular n-simplex of edge length 2, lying
P
n+1
in the affine hyperplane {z ∈ Rn+1 : a=1 za = 1} parallel to 1⊥ ∼
= Rn . In 1990, Paul
Filliman determined the maximal (n − 2)-dimensional orthogonal projections of ∆n for n ≤ 8
and conjectured that, for every n ≥ 3, the maximal (n − 2)-dimensional projection volume
is attained by projecting along a two-dimensional subspace whose Gale diagram consists
of three balanced clusters of cardinalities w1∗ , w2∗ , w3∗ ∈ {⌊(n + 1)/3⌋, ⌈(n + 1)/3⌉} summing
to N = n + 1. We resolve Filliman’s codimension-two conjecture unconditionally for all
dimensions n ≥ 3 and establish the complete necessary-and-sufficient characterization of all
maximizing subspaces in the Grassmannian G(n, n − 2):
p ∗ ∗ ∗

w1 w2 w3
max
voln−2 projH (∆n ) =
,
(n − 2)!
H∈G(n,n−2)
P
with equality if and only if H = {z ∈ RN : a∈Vi za = 0 for i = 1, 2, 3} for a balanced
partition {1, . . . , N } = V1 ⊔ V2 ⊔ V3 with |Vi | = wi∗ .
The proof introduces a skew-symmetric Gale spectral formulation that equates the
scaled projection volume for every non-antipodal subspace to a Hermitian Rayleigh quotient
1
√
u∗ (−iK)u ≤ √1N ∥K∥op , whose top eigenvector automatically satisfies the centering and
2 N
isotropy constraints (zero relaxation gap whenever the top eigenvector realizes the sign pattern
S). After collapsing adjacent rays to an odd m-star (m = 2r + 1 ≥ 3) with positive weights
Pm−1
p ∈ Rm
>0 , we prove that the cumulative polygon functional Φm (P ) = 2
a=0 det(Pa , Pa+r )
satisfies v ∗ (−iKm (p))v = Φm (P ) identically, inducing an exact isospectrality (with identical
even multiplicities) between −Km (p)2 and the one-dimensional antipodal-cycle Poincaré
operator L+
p V . For every odd m ≥ 5, contracting an antipodal pair of vertices (k, k + r)
produces an (m − 2)-star whose spectral gain ∆k obeys the universal zero-sum conservation
Pm−1
law k=0 ∆k /(pk−1 pk+r ) = 0. Combining this conservation law with a uniform eigenvectorcascade argument yields strict spectral monotonicity ∥Km (p)∥op < maxk ∥Km−2 (p(k) )∥op
for all m ≥ 5, driving every weighted odd star strictly down to m = 3. As immediate
consequences, we obtain the sharp antipodal-cycle discrete Poincaré constant 1/27, the exact
spectrum σj = (2m sin(πj/m))−1 of uniform odd stars, and the sharp planar random-triangle
1
area inequality E[area(△X1 X2 X3 ) 1{0∈int △} ] ≤ 2√
E[∥X∥2 ] for every square-integrable
3
2
Borel random vector X in R . Core cleared-denominator integer identities, the 27-case
Boolean sign identity, all-N discrete balanced-triple maximality and uniqueness, and the
universal all-odd-m zero-sum conservation law (26 declarations total) are formalized in pure
Init-only Lean 4.36.0 (standard axioms within {propext, Quot.sound}), alongside exact-Q
and 256-bit Arb certifications.

1


1

Introduction and Main Results

Finding the subspaces of a given dimension k onto which a classical convex body projects
with maximal or minimal k-dimensional volume is a central problem in convex geometry and
geometric tomography. For the regular n-simplex ∆n , represented canonically as
∆n := conv{e1 , . . . , eN } ⊂ RN ,

N := n + 1 ≥ 4,
√
PN
∼ n
with edge length 2 and ambient direction space 1⊥ := {z ∈ RN :
a=1 za = 0} = R ,
we denote by G(n, k) the Grassmannian of k-dimensional linear subspaces
H ⊂ 1⊥ , and by
√
N
projH : R → H orthogonal projection onto H. Note that voln (∆n ) = N /n!, and scaling ∆n
by any factor scales volk (projH (∆n )) uniformly without affecting maximizing subspaces.
In his landmark 1990 paper [3] (accompanied by his exterior-algebra framework [4] and
earlier work on zonotopes and cubes [1, 2]), Paul Filliman determined the maximal k-dimensional
projections of ∆n for k ∈ {1, 2, n − 1} in all dimensions n, for (n, k) = (6, 3), and for codimension
two (k = n − 2) in dimensions n ≤ 8. For k = n − 2 and general n ≥ 3, Filliman conjectured that
the maximal projection volume is always attained by a balanced three-cluster subspace: partition
{1, . . . , N } = V1 ⊔ V2 ⊔ V3 into three nonempty sets of cardinalities (w1∗ , w2∗ , w3∗ ) differing by at
most 1, i.e.,

w1∗ + w2∗ + w3∗ = N,
wi∗ ∈ ⌊N/3⌋, ⌈N/3⌉ ,
(1)
and set

n
o
X
H∗ (V1 , V2 , V3 ) := z ∈ RN :
za = 0 for i = 1, 2, 3 ⊂ 1⊥ .

(2)

a∈Vi

Geometrically, H∗ (V1 , V2 , V3 ) has dimension (w1∗ − 1) + (w2∗ − 1) + (w3∗ − 1) = N − 3 = n − 2,
and projH∗ (∆n ) is the orthogonal free sum of three p
centered regular simplices of dimensions
∗
∗
∗
w1 − 1, w2 − 1, and w3 − 1, whose (n − 2)-volume is w1∗ w2∗ w3∗ /(n − 2)!. For n ≥ 9, Filliman’s
exterior-algebra case analysis became intractable and the codimension-two conjecture remained
open; it was highlighted in the survey of Nayar and Tkocz [8]. Recent progress on projections of
regular polytopes has addressed hyperplane projections (k = n − 1) of the simplex [9, 6] and
maximal k-dimensional projections of the cross-polytope [5], while codimension-two projections
of ∆n for n ≥ 9 remained unresolved.
The main contribution of this paper is a complete, unconditional proof of Filliman’s
codimension-two conjecture for all n ≥ 3, together with a sharp iff classification of all maximizers
and several structural spectral and probabilistic consequences.

1.1

Notation and Planar Conventions

Throughout, we identify R2 with C via (x, y) ↔ x + iy, and define the signed planar determinant
(twice the signed triangle area with the origin) by
det(z, w) := Im(z̄w) = x1 y2 − y1 x2

(z = x1 + iy1 , w = x2 + iy2 ∈ C).

For H ∈ G(n, n − 2), let U = [x, y] ∈ RN ×2 be an orthonormal basis of the two-dimensional
orthogonal complement H ⊥ ∩ 1⊥ , so that x, y ∈ 1⊥ , ∥x∥2 = ∥y∥2 = 1, and x ⊥ P
y. The rows
ua := xa + iya ∈ C (a = 1, . . . , N ) form the planar Gale diagram of H, satisfying N
a=1 ua = 0,
P
PN
2 = 2, and the isotropy condition
T = I . We say that H (or U ) is
∥u∥22 = N
|u
|
u
u
2
a=1 a
a=1 a a
non-antipodal if ua ̸= 0 for all a and no two vectors ua , ub lie on opposite open rays from the
origin (equivalently, det(ua , ub ) = 0 =⇒ Re(ūa ub ) > 0). Note that collinear vectors on the
same open ray are explicitly permitted.
For a non-antipodal configuration u = (u1 , . . . , uN ) ∈ (C \ {0})N , define the skew-symmetric
orientation matrix S ∈ {−1, 0, 1}N ×N by Sab := sgn(det(ua , ub )). For each ordered triple

2


(a, b, c) ∈ {1, . . . , N }3 , let


+1 if Sab = Sbc = Sca = +1,
τ (a, b, c) := −1 if Sab = Sbc = Sca = −1,


0
otherwise,
which is nonzero precisely when 0 ∈ int △(ua , ub , uc ), with sign equal to the orientation of
(ua , ub , uc ). Define the integer skew-symmetric opposite-wedge matrix K ∈ ZN ×N by
Kab :=

N
X

τ (a, b, c) = Sab Nab ,

c=1

where Nab := |{c ∈ {1, . . . , N } : 0 ∈ int △(ua , ub , uc )}| counts the points in the open antipodal
wedge opposite the open arc from ua to ub . Let T (u) := |{{a, b, c} ⊂ {1, . . . , N } : 0 ∈
int △(ua , ub , uc )}| denote the total number of origin-enclosing triangles.

1.2

Statement of Main Theorems

Theorem 1.1 (Codimension-Two Gale Spectral Formula and Combinatorial Identities). Let
n ≥ 3, N = n + 1, and let H ∈ G(n, n − 2) be non-antipodal with Gale vector u = x + iy ∈ CN
(∥u∥22 = 2) and matrices S, K. Then:
(a) The (n − 2)-dimensional projection volume satisfies

2
(n − 2)! voln−2 projH (∆n ) = √
N

X

area(△ua ub uc )

1≤a<b<c≤N
0∈int △(ua ,ub ,uc )

(3)

1
1
= √ u∗ (−iK)u ≤ √ ∥K∥op .
2 N
N
(b) The matrix K satisfies K1 = 0. Consequently, every eigenvector z = ξ + iη ∈ CN of
the Hermitian matrix −iK corresponding to its top eigenvalue ∥K∥op > 0 (normalized so
∥z∥22 = 2) automatically satisfies ξ, η ∈ 1⊥ , ξ ⊥ η, and ∥ξ∥2 = ∥η∥2 = 1, so the spectral
upper bound in (3) has zero relaxation gap whenever z realizes the sign pattern S.
(c) With d := S1 and P := IN − N1 11T , the matrix K obeys the exact integer identity
4K = N S + 1dT − d1T + S ◦ S 2 = N P SP + S ◦ S 2 ,

(4)

where ◦ denotes the Hadamard product, and the exact Frobenius-triangle identity
X
j≥1

1
σj (K)2 = ∥K∥2F = N · T (u),
2

(5)

where σ1 (K) ≥ σ2 (K) ≥ . . . are the nonzero singular values of K counted once per
conjugate pair.
Remark 1.2 (Why Frobenius Relaxations Fail). On a regular odd m-star (m = 2r + 1 ≥ 5) with
1
equal cluster weights wa = N/m, one has T = N 3 (m2 − 1)/(24m2 ), so (5) gives √2N
∥K∥F =
p
√
3/2
3/2
N
(m2 − 1)/(24m2 ), which strictly exceeds the sharp Filliman bound N / 27 for every
3
odd m ≥ 5 (by a factor approaching 2√
≈ 1.060660171779821286601267 as m → ∞). Hence
2
any proof of Filliman’s conjecture must control the operator norm ∥K∥op directly rather than
the Frobenius norm.
3


For any odd integer m = 2r + 1 ≥ 3 and weight vector p = (p0 , . . . , pm−1 ) ∈ Rm
>0 with
Pm−1
a=0 pa = 1, define the m × m real skew-symmetric weighted odd-star matrix Km (p) (with
indices in Z/mZ) by
d
X

√
Km (p) a,a+d := pa pa+d
pa+r+t ,


Km (p) a+d,a := − Km (p) a,a+d

(1 ≤ d ≤ r).

t=1

(6)
For a closed polygon P = (P0 , . . . , Pm−1 ) ∈ Cm (indices mod m), define the signed diagonal area
functional and weighted cycle Dirichlet energy by
Φm (P ) := 2

m−1
X

det(Pa , Pa+r ) = P ∗ Am P,

Ep (P ) :=

a=0

m−1
X
a=0

|Pa+1 − Pa |2
= P ∗ Lp P,
pa

(7)

where (Am )a,a+r = −i, (Am )a,a−r = +i, and Lp is the weighted cycle Laplacian (Lp P )k =
(Pk − Pk−1 )/pk−1 − (Pk+1 − Pk )/pk . Let ν ∈ Rm
>0 be the antipodally shifted probability vector
νk := pk+r (equivalently νk = pk−r−1
mod m), letPV := diag(ν) − νν T be the covariance matrix
Pm−1
T
of ν, and let Varν (f ) := f V f = k=0 νk (fk − j νj fj )2 for f ∈ Rm .
Theorem 1.3 (Odd-Star Collapse and Antipodal-Cycle Poincaré Duality). (a) Odd-star collapse: For every non-antipodal configuration u = (u1 , . . . , uN ) ∈ (C \ {0})N with K =
̸ 0,
merging adjacent rays that have no antipodal ray between them leaves ∥K∥op invariant and
reduces K to an odd m-star (m = 2r + 1 ≥ 3) with integer cluster sizes w0 , . . . , wm−1 ∈ Z≥1
summing to N and normalized weights pa = wa /N , such that
∥K∥op = N 2 ∥Km (p)∥op .
(b) Polygon variational identity: For every odd m = 2r + 1 ≥ 3, every p ∈ Rm
>0 with
Pm−1
P
√
√
m
with v ⊥ p, setting ea := pa va and Pa := a−1
a=0 pa = 1, and every v ∈ C
s=0 es
yields
v ∗ (−iKm (p))v = Φm (P ),
∥v∥22 = Ep (P ).
(8)
Consequently,
∥Km (p)∥op =

max

P ∈Cm \C1

Φm (P )
.
Ep (P )

(9)

√
(c) Antipodal-cycle Poincaré isospectrality: The positive eigenvalues of −Km (p)2 on ( p)⊥
coincide identically, with the same even multiplicities 2dσ (where dσ := dimC ker(−iKm (p)−
σIm )), with the positive eigenvalues of the real generalized eigenvalue problem V f = σ 2 Lp f
on Rm /R1 (equivalently, the positive spectrum of L+
p V ). In particular,
∥Km (p)∥2op =

max

f ∈Rm \R1

Varν (f )
.
Ep (f )

(10)

(d) Three-cluster base case: For m = 3 and any p = (p0 , p1 , p2 ) ∈ R3>0 with p0 + p1 + p2 = 1,
√
one has Varν (f ) = p0 p1 p2 Ep (f ) identically for all f ∈ R3 , and ∥K3 (p)∥op = p0 p1 p2 .
The heart of our proof is a discrete vertex-contraction mechanism that strictly increases
∥Km (p)∥op whenever m ≥ 5, while preserving positive integer cluster sums N . For odd m =
2r + 1 ≥ 5 and k ∈ Z/mZ, let j := k + r (mod m) and define the contracted (m − 2)-star weight
vector p(k) ∈ Rm−2
by deleting vertices k and j from the cycle Z/mZ and replacing the two
>0
pairs of incident edges (k − 1, k) and (j − 1, j) by single merged edges of weights pk−1 + pk and
P
(k)
pj−1 + pj respectively, keeping all remaining edge weights unchanged. Notice that m−3
s=0 ps = 1,
(k)
(k)
(k)
and if pa = wa /N with wa ∈ Z≥1 , then ps = ws /N with ws ∈ Z≥1 summing to N . Similarly,
for any P ∈ Cm , let P (k) ∈ Cm−2 denote the sub-polygon obtained by deleting Pk and Pj in
cyclic order.
4


Theorem 1.4 (Antipodal Contraction Conservation
Pm−1 Law and Strict Spectral Monotonicity).
m
Let m = 2r + 1 ≥ 5 be odd, let p ∈ R>0 satisfy a=0 pa = 1, and set λ := ∥Km (p)∥op > 0. Let
P ∈ Cm \C1 be a maximizer of (9) (so Am P = λLp P ), with edge velocities ua := (Pa+1 −Pa )/pa .
a−1 pa
For each k ∈ Z/mZ and j = k + r, define the harmonic edge weight Ha := ppa−1
+pa and the
contraction gain


∆k := Φm−2 (P (k) ) − Φm (P ) + λ Ep (P ) − Ep(k) (P (k) ) = Φm−2 (P (k) ) − λEp(k) (P (k) ).
Then:
(a) The edge velocities satisfy the exact antipodal difference equation
uk−1 − uk =

i
pk+r uk+r
λ

(∀k ∈ Z/mZ).

(11)

(b) For every k ∈ Z/mZ, the sub-polygon P (k) is nonconstant (Ep(k) (P (k) ) > 0), and the
contraction gain satisfies the exact quadratic identity
∆k =

Hj 2
Hk 2
pk−1 |uk−1 |2 +
p |uj |2 + 2pk−1 pj det(uk−1 , uj ).
λ
λ j

(12)

(c) Universal zero-sum conservation law:
m−1
X
k=0

∆k
= 0.
pk−1 pk+r

(13)

(d) Strict spectral monotonicity: There exists k ∈ Z/mZ with ∆k ≥ 0, and in fact
∥Km (p)∥op < max ∥Km−2 (p(k) )∥op .

(14)

k∈Z/mZ

1
In particular, ∥Km (p)∥op < 3√
for every odd m ≥ 5 and every p ∈ Rm
>0 with
3
p
2
∗
∗
and for integer weights pa = wa /N one has N ∥Km (p)∥op < N w1 w2 w3∗ .

P

pa = 1,

Iterating Theorem 1.4 from any odd m-star down to m = 3 and closing over degenerate
subspaces in G(n, n−2) via a Bolzano-Weierstrass argument yields the full resolution of Filliman’s
conjecture.
Theorem 1.5 (All-Dimension Resolution of Filliman’s Conjecture and Equality Classification).
For every integer n ≥ 3 (N = n + 1) and every subspace H ∈ G(n, n − 2),
p ∗ ∗ ∗

w1 w2 w3
voln−2 projH (∆n ) ≤
,
(15)
(n − 2)!
where (w1∗ , w2∗ , w3∗ ) is the balanced triple (1) summing to N = n + 1. Equality holds in (15)
if and only if H = H∗ (V1 , V2 , V3 ) as in (2) for some partition {1, . . . , N } = V1 ⊔ V2 ⊔ V3 with
{|V1 |, |V2 |, |V3 |} = {w1∗ , w2∗ , w3∗ } as multisets.
Finally, Theorems 1.3 and 1.4 yield three sharp structural corollaries in spectral graph theory
and planar stochastic geometry.
Theorem 1.6 (Spectral and Probabilistic Consequences).

5


(a) SharpPantipodal-cycle Poincaré bound: For odd m = 2r + 1 ≥ 3, positive weights p ∈ Rm
>0
with
pa = 1, and any f ∈ Rm ,
Varν (f ) ≤

1
Ep (f ),
27

(16)

with strict inequality whenever f ∈
/ R1 and either m ≥ 5 or p ̸= (1/3, 1/3, 1/3). When
pa = wa /N with wa ∈ Z≥1 summing to N , the sharp constant improves to Varν (f ) ≤
w1∗ w2∗ w3∗
Ep (f ).
N3
(b) Exact uniform odd-star spectrum: For every odd m = 2r + 1 ≥ 3 and uniform weights
1
1
1
p = (m
,..., m
), the r distinct positive singular values of Km ( m
1) are

1
1) =
σj Km ( m

1
2m sin(πj/m)

(j = 1, . . . , r),

(17)

P
2 −1
satisfying rj=1 σj2 = m
. As m increases through odd integers 3, 5, 7, . . . , the top singular
24m2
1
−1
value σ1 = (2m sin(π/m)) decreases strictly from 3√
≈ 0.19245008972987525484 down
3
1
to the continuous Wirtinger limit 2π
≈ 0.15915494309189533577.

(c) Sharp planar random-triangle area inequality: Let X be any Borel random vector in R2
with E[∥X∥2 ] < ∞ (with no centering or isotropy assumption), and let X1 , X2 , X3 be
independent copies of X. Then


1
E area(△X1 X2 X3 ) 1{0∈int △(X1 ,X2 ,X3 )} ≤ √ E[∥X∥2 ].
2 3

(18)

Equality is attained by the uniform distribution on the three vertices of any equilateral
triangle centered at 0 (and trivially by δ0 ). Moreover, among all finitely supported probability
measures µ ̸= δ0 on R2 having no atom at 0 and no antipodal pair of support points, equality
holds in (18) if and only if µ is uniform on the vertices of an equilateral triangle centered
at 0.
Remark 1.7 (Necessity of the Antipodal Shift in (16)). The antipodal shift νk = pk+r is
essential for the constant 1/27 in (16), even within the odd-m setting. For m = 3 with unshifted
1 2 1
measure ν = p = ( 10
, 5 , 2 ) ∈ R3>0 and f = (0, 0, 1), one has Varp (f ) = 14 and Ep (f ) = 52 + 2 = 92 ,
1
1
yielding Varp (f )/Ep (f ) = 18
> 27
; letting p = (ε, 12 − ε, 12 ) with ε → 0+ drives the unshifted
1
1
ratio to 16 > 27 (the same value achieved on an unshifted two-atom cycle with weights ( 12 , 12 )
and f = (0, 1)).

2

Gale Spectral Reduction and Combinatorial Identities (Proof
of Theorem 1.1)

Proof of Theorem 1.1. Let H ∈ G(n, n − 2) be non-antipodal, let Q ∈ RN ×(N −3) have orthonormal columns spanning H, and let U = [x, y] ∈ RN ×2 have orthonormal columns spanning H ⊥ ∩1⊥ .
Set W := [ √1N 1, x, y] ∈ RN ×3 , so that [Q | W ] ∈ O(N ) is orthogonal. Let va := projH (ea ) ∈ H
(a = 1, . . . , N ) be the rows of Q, and let P := projH (∆n ) = conv{v1 , . . . , vN } ⊂ H.
Step 1: Facet P
bijection and Gale volume formula. Since {e1 , . . . , eN } spans RN , {v1 , . . . , vN }
1
1
spans H, and N N
a=1 va = projH ( N 1) = 0; hence 0 ∈ int(P) (any h ∈ H \ {0} with h · va ≥ 0
for all a would satisfy h · va = 0 for all a, contradicting span{va } = H). By standard Gale
duality [7, 10], a nonempty subset F = conv{va : a ∈ S} is a facet of P if and only if there exists
h ∈ H such that h · va = 1 for a ∈ S and h · va < 1 for a ∈ I := S c , withP
dim aff(F ) = N − 4.
Writing z := 1 − Qh ∈ RN , we have za = 0 for a ∈ S, za > 0 for a ∈ I, a∈I za = 1T z = N ,
6


P
and U T z = 0, i.e., a∈I za ua = 0. Because dim aff(F ) = N − 4, we have |S| ≥ N − 3, so
|I| ≤ 3. Since H is non-antipodal, |I| = 1 is impossible (za ua = 0 =⇒ ua = 0) and |I| = 2
is impossible (za ua + zb ub = 0 with za , zb > 0 forces an antipodal pair). Thus every facet has
|I| = 3, say I = {a, b, c} with za ua + zb ub + zc uc = 0 (za , zb , zc > 0), which holds precisely
when 0 ∈ int △(ua , ub , uc ). Conversely, for every triple I =P{a, b, c} with 0 ∈ int
P△(ua , ub , uc ),
there is a unique z supported on I with za , zb , zc > 0,
=
N
,
and
z
i∈I i
i∈I zi ui = 0;
⊥
since 1 − z ⊥ {1, x, y} = H , there is a unique h ∈ H with Qh = 1 − z, defining a facet
FI = conv{vj : j ∈ I c } (which is (N − 4)-dimensional because | det QI c | = | det WI | > 0).
Coning all facets FI of P from 0 ∈ int(P) triangulates P into (n − 2)-simplices conv({0} ∪ FI )
of volume | det QI c |/(n − 2)!. By Jacobi’s complementary minor theorem for the orthogonal
matrix [Q | W ], | det QI c | = | det WI |, and expanding the 3 × 3 determinant WI yields


1 xa ya
1
2
| det W{a,b,c} | = √
det 1 xb yb  = √ area(△ua ub uc ).
N
N
1 x y
c

c

Summing over all origin-enclosing triples gives the first equality in (3).
Step 2: Hermitian quadratic form and spectral upper bound. Whenever 0 ∈ int △(ua , ub , uc ),
we have

2 area(△ua ub uc ) = τ (a, b, c) det(ua , ub ) + det(ub , uc ) + det(uc , ua ) .
Summing over all unordered triples {a, b, c} and grouping by ordered pairs (a, b) gives
N

X

2 area(△ua ub uc ) =

1 X
Kab det(ua , ub ).
2
a,b=1

a<b<c
0∈int △(ua ,ub ,uc )

Since K T = −K is real skew-symmetric, −iK is Hermitian, and for every z ∈ CN ,
z ∗ (−iK)z =

X

N
X
X

z̄a (−iKab )zb + z̄b (iKab )za = 2
Kab det(za , zb ).
Kab Im(z̄a zb ) =

a<b

a<b

a,b=1

Therefore
N
X
2
1 X
1
√
area(△ua ub uc ) = √
Kab det(ua , ub ) = √ u∗ (−iK)u
N 0∈int △
2 N a,b=1
2 N

1
1
≤ √ ∥K∥op ∥u∥22 = √ ∥K∥op ,
2 N
N
since ∥u∥22 = ∥x∥22 + ∥y∥22 = 2. This establishes part (a).
Step 3:PZero relaxation gap (part (b)). Since τ (a, b, c) = −τ (a, c, b) for all a, b, c, we have
N satisfy (−iK)z = σz with
(K1)a = N
b,c=1 τ (a, b, c) = 0, so K1 = 0. Let z = ξ + iη ∈ C
σ = ∥K∥op > 0 and ∥z∥22 = 2. Taking real and imaginary parts gives Kη = σξ and −Kξ = ση.
Because K1 = 0 and K T = −K, we obtain 1T ξ = − σ1 (K1)T η = 0 and 1T η = σ1 (K1)T ξ = 0, so
ξ, η ∈ 1⊥ . Moreover, σξ T η = (Kη)T η = 0 by skew-symmetry, so ξ ⊥ η; and σ∥ξ∥22 = ξ T Kη =
−η T Kξ = σ∥η∥22 , so ∥ξ∥22 = ∥η∥22 = 12 ∥z∥22 = 1.
Step 4: Boolean master identity and Frobenius-triangle identity (part (c)). For every
s1 , s2 , s3 ∈ {−1, 0, 1} that arise as (Sab , Sbc , Sca ) of a non-antipodal configuration, one checks
directly across all possible cases that
4τ (a, b, c) = Sab + Sbc + Sca + Sab Sbc Sca .

(19)

Indeed, if s1 = s2 = s3 = ±1, the right-hand side equals ±4 = 4τ (a, b, c). If all three are
nonzero but not all equal, two are ±1 and one is ∓1, so the sum is ±1 ∓ 1 = 0 = 4τ . If s1 = 0,
7


then ua and ub lie on the same open ray (by non-antipodality), so Sbc = Sac = −Sca , whence
s1 + s2 + s3 + s1 s2 s3 = 0 + Sbc − Sbc + 0 = 0 = 4τ ; the cases s2 = 0 and s3 = 0 are identical by
cyclic symmetry. Summing (19) over c = 1, . . . , N yields
4Kab = N Sab +

N
X
c=1

Sbc −

N
X

Sac + Sab

c=1

N
X

Sac Scb = N Sab + db − da + Sab (S 2 )ab ,

c=1

since Sbc Sca = (−Scb )(−Sac ) = Sac Scb . Because P = IN − N1 11T and S T = −S, we have
1T S = −dT and 1T S1 = 0, so N P SP = N S + 1dT − d1T , giving (4).
For (5), write
∥K∥2F =

N X
N
X

τ (a, b, c)

2

a,b=1 c=1

=

N
X

τ (a, b, c)τ (a, b, d).

a,b,c,d=1

For any fixed pair (a, b), every nonzero term τ (a, b, c) has the same sign Sab , so τ (a, b, c)τ (a, b, d) ∈
{0, 1}, and it equals 1 if and only if both uc and ud lie in the open antipodal wedge W (a, b) opposite
the open arc of angle less than π between ua and ub . Let T be the set of all T (u) unordered originenclosing triples {x, y, z}, and consider the map Ψ sending each ordered quadruple (a, b, c, d) with
τ (a, b, c)τ (a, b, d) = 1 to ({a, b, c}, d) ∈ T × {1, . . . , N }. For any ({x, y, z}, d) ∈ T × {1, . . . , N },
the three antipodal rays −ux , −uy , −uz partition S 1 \{−ux , −uy , −uz } into three pairwise disjoint
open arcs: the antipodal wedges W (y, z) (containing ux ), W (z, x) (containing uy ), and W (x, y)
(containing uz ). By non-antipodality, ud ∈
/ {−ux , −uy , −uz }, so ud falls into a unique one of these
three open wedges, say W (a, b) with {a, b, c} = {x, y, z}. Consequently, the fiber Ψ−1 ({x, y, z}, d)
consists of precisely the two quadruples (a, b, c, d) and (b, a, c, d). Summing over T × {1, . . . , N }
gives ∥K∥2F = 2N · T (u), i.e., 12 ∥K∥2F = N · T (u). Finally, since K is real
Pskew-symmetric, its
nonzero singular values occur in equal pairs σj (K), σj (K), so ∥K∥2F = 2 j≥1 σj (K)2 , proving
(5).

3

Odd-Star Collapse and Antipodal-Cycle Poincaré Duality
(Proof of Theorem 1.3)

Proof of Theorem 1.3. Part (a): Odd-star collapse. Given a non-antipodal family u1 , . . . , uN ∈
C \ {0}, group indices into distinct open rays R1 , . . . , Rs in counterclockwise cyclic order on S 1 .
For every pair of indices a, b on the same ray Rα , rows a and b of K are identical (and similarly
columns a and b). Moreover, if two adjacent rays Rα and Rα+1 have no antipodal ray strictly
between −Rα and −Rα+1 , then no origin-enclosing triangle separates them: every ray c has
the same orientation relative to Rα and Rα+1 , so Kac = Kbc for all a ∈ Rα , b ∈ Rα+1 , and all c
(in particular, Kab = 0 because the open antipodal wedge between −Rα and −Rα+1 is empty).
Hence Rα and Rα+1 have identical rows and columns in K, and merging them into a single
cluster (replacing both rays by a single representative ray in their common open arc, whose
antipodal ray lies in the empty open arc between −Rα and −Rα+1 ) preserves non-antipodality
and leaves K unchanged.
Repeating this merge until no two adjacent merged clusters lack an antipodal representative
ray between them yields m clusters represented by distinct rays P
R0 , . . . , Rm−1 in counterclockwise
cyclic order with integer cluster sizes w0 , . . . , wm−1 ∈ Z≥1 ( m−1
a=0 wa = N ) such that every
open arc (Ra , Ra+1 ) contains at least one antipodal ray −Rb . Since there are m open arcs
(Ra , Ra+1 ) and m antipodal rays −Rb (none coinciding with any Ra by non-antipodality), the
pigeonhole principle forces exactly one antipodal ray in each open arc (Ra , Ra+1 ). Because the
antipodal map preserves cyclic order on S 1 , there is a single shift s ∈ {1, . . . , m − 1} such that
−Ra+s ∈ (Ra , Ra+1 ) for all a ∈ Z/mZ. Replacing a by a − s gives −Ra ∈ (Ra−s , Ra−s+1 ). On
the other hand, applying the antipodal map to −Ra+s ∈ (Ra , Ra+1 ) yields Ra+s ∈ (−Ra , −Ra+1 );
8


since each open arc between consecutive rays −Rc , −Rc+1 contains a unique ray Rd , the antipodal
ray −Ra lies in the open arc (Ra+s−1 , Ra+s ). Comparing the two open arcs containing −Ra gives
a − s ≡ a + s − 1 (mod m), i.e., 2s ≡ 1 (mod m). Therefore m must be odd, say m = 2r + 1,
and s = r + 1 (so −Ra ∈ (Ra+r , Ra+r+1 ) for all a ∈ Z/mZ). Since K ̸= 0, we must have m ≥ 3
(m = 1 gives K = 0).
For each cluster a ∈ Z/mZ, let eCa := √1wa 1Ca ∈ RN be the unit cluster indicator vector. Since K is constant on each block Ca × Cb , its image and row space lie in the span of
{eC0 , . . . , eCm−1 }, and in this orthonormal basis K is represented by the m × m matrix M
P
√
with entries Ma,a+d = wa wa+d dt=1 wa+r+t (1 ≤ d ≤ r). Substituting wa = N pa gives
M = N 2 Km (p), whence ∥K∥op = ∥M ∥op = N 2 ∥Km (p)∥op .
Pm−1
Part (b): Polygon variational identity. Fix odd m = 2r + 1 ≥ 3, p ∈ Rm
pa = 1,
>0 with
a=0P
P
√
√
a−1
and v ∈ Cm with v ⊥ p. Set ea := pa va , so m−1
e
=
0,
and
define
P
:=
a
a
a=0 P
s=0 es
m−1
2
2
(P0 = 0, indices mod m), so Pa+1 − Pa = ea and Ep (P ) = a=0 |ea | /pa = ∥v∥2 . Expanding
v ∗ (−iKm (p))v directly from (6) yields
!
m−1
r
d
m−1
XX
X
X
∗
v (−iKm (p))v = 2
pa+r+t det(ea , ea+d ) =
pc Cc (P ),
a=0 d=1

t=1

c=0

where Cc (P ) is the coefficient of pc . For any fixed c ∈ Z/mZ, a pair (a, b) = (a, a + d) (1 ≤ d ≤ r)
satisfies c ∈ {a + r + 1, . . . , a + r + d} (mod m) if and only if a = c + α and b = c + r + β with
1 ≤ β ≤ α ≤ r: indeed, b − a = r + β − α ∈ {1, . . . , r} precisely when β ≤ α, and the cyclic
arc from a + r + 1 = c + r + 1 + α to b + r = c + 2r + β ≡ c + β − 1 crosses c precisely when
α ∈ {1, . . . , r} and β ∈ {1, . . . , α}. Summing over β first telescopes ec+r+β = Pc+r+β+1 − Pc+r+β :
r
α


X
X
1
Cc (P ) =
det Pc+α+1 − Pc+α ,
(Pc+r+β+1 − Pc+r+β )
2

=

α=1
r
X

β=1

det Pc+α+1 − Pc+α , Pc+r+α+1 − Pc+r+1


α=1


= − det Pc+r+1 − Pc+1 , Pc+r+1
r
r
X
X
+
det(Pc+α+1 , Pc+r+α+1 ) −
det(Pc+α , Pc+r+α+1 ).
α=1

α=1

In the first term, − det(Pc+r+1 − Pc+1 , Pc+r+1 ) = det(Pc+1 , Pc+1+r ). In the third term, since
m = 2r + 1 implies c + α ≡ (c + r + α + 1) + r (mod m), antisymmetry of det gives

− det(Pc+α , Pc+r+α+1 ) = det Pc+r+α+1 , P(c+r+α+1)+r .
As α runs over 1, . . . , r, the indices c + 1 (first term), c + α + 1 ∈ {c + 2, . . . , c + r + 1} (second
term), and P
c + r + α + 1 ∈ {c + r + 2, . . . , c + 2r + 1} (third term) cover Z/mZ bijectively.
Pm−1 Hence
Cc (P ) = 2 m−1
det(P
,
P
)
=
Φ
(P
)
is
independent
of
c.
Summing
over
c
using
a
a+r
m
a=0
c=0 pc = 1
√
gives v ∗ (−iKm (p))v = Φm (P ), proving (8). Since Km (p) p = 0, the spectrum of −iKm (p) is
√
√
symmetric about 0, and every nonconstant P ∈ Cm defines a nonzero va = (Pa+1 −Pa )/ pa ⊥ p
(with Φm and Ep both invariant under P 7→ P + c1), (9) follows immediately.
Part (c): Antipodal-cycle Poincaré isospectrality. Define two real m × m matrices D and B
by
Pa+1 − Pa
√
,
(Bv)k := pk+r vk+r
(a, k ∈ Z/mZ).
(DP )a :=
√
pa
√
Then DT D = Lp , ker(D) = span{1}, ker(DT ) = span{ p}, and BB T = diag(ν) where
νk = pk+r . Moreover, since k − r ≡ k + r + 1 (mod m), we have
√
(Am P )k = −iPk+r + iPk−r = i(Pk+r+1 − Pk+r ) = i pk+r (DP )k+r = i(BDP )k ,
9


so Am = iBD. Because Am is Hermitian (A∗m = Am ), taking adjoints gives iBD = −iDT B T ,
i.e., BD = −DT B T .
Now
let P ∈ Cm \ C1 satisfy Am P = λLp P with λ ∈ R \ {0}, shifted by a constant so
Pm−1
that k=0 νk Pk = 0 (hence V P = diag(ν)P = BB T P ). From DT DP = Lp P = λ1 Am P =
√
− λi DT B T P , thePvector DP + λi B TP
P lies in ker(DT ) = span{ p}. Taking its inner product
√
with p yields a (Pa+1 − Pa ) + λi k νk Pk = 0 + 0 = 0, so
i
DP = − B T P.
λ

(20)

Applying Lp = λi BD then gives
Lp P =

1
1
i  i T 
B − B P = 2 BB T P = 2 V P.
λ
λ
λ
λ

Thus both Re(P ) and Im(P ) satisfy V f = λ2 LP
/ C1).
p f (and cannot both vanish since P ∈
Conversely,Psuppose f ∈ Rm \ {0} satisfies k νk fk = 0 and V f = σ 2 Lp f with σ > 0. Then
√
√
⟨ p, B T f ⟩ = k νk fk = 0, so B T f ∈ ( p)⊥ = im(D); let g ∈ Rm be the unique ν-centered
vector solving Dg = σ1 B T f . Then
Am f = iBDf = −iDT B T f

and Lp g = DT Dg =

1 T T
D B f =⇒ Am f = −iσLp g,
σ

while Am g = iBDg = σi BB T f = σi V f = iσLp f . Setting P± := f ± ig gives
P Am P± = ∓σLp P± .
To verify exact multiplicity equality, fix σ > 0, let Eσ := {f ∈ Rm : k νk fk = 0, V f =
σ 2 Lp f }, and let W± := ker(−iKm (p) ∓ σIm ) ⊂ Cm . Since Km (p) is real skew-symmetric,
complex conjugation maps W+ bijectively onto W− , so dimC W+ = dimC W− =: dσ , and
ker(−Km (p)2 − σ 2 Im ) = W+ ⊕ W− has complex dimension 2dσ . The R-linear map Ψ : Eσ → W−
1 T
given by Ψ(f ) := D(f + igf ) (where gf is the unique ν-centered real
P solution of Dgf = σ B f ) is
injective: if Ψ(f ) = 0, then Df = Re(Ψ(f )) = 0, so f ∈ R1, and k νk fk = 0 forces f = 0. It is
√
also surjective onto W− : every v ∈ W− lies in ( p)⊥ = im(D) and thus equals DP for a unique
ν-centered P = f + ig ∈ Cm satisfying Am P = −σLp P ; by (20) (with λ = −σ), D(f + ig) =
i T
1 T
σ B (f + ig), so Dg = σ B f , f ∈ Eσ , and v = Ψ(f ). Hence Ψ is an R-linear isomorphism
∼
Eσ −
→ W− , giving dimR Eσ = dimR W− = 2 dimC W− = 2dσ = dimC ker(−Km (p)2 − σ 2 Im ).
This establishes exact isospectrality with identical even multiplicities and (10).
Part (d): Base case m = 3. When m = 3 (r = 1), ν = (p1 , p2 , p0 ). Write δ0 = f1 − f0 ,
δP
1 = f2 − f1 , δ2 = f0 − f2 =
P−(δ0 + δ1 ). Using the standard variance identity Varν (f ) =
2 (for
ν
ν
(f
−
f
)
νa = 1), we obtain directly
a
0≤a<b≤2 a b b
Varν (f ) = p1 p2 δ02 + p2 p0 δ12 + p0 p1 δ22 = p0 p1 p2
By (10), ∥K3 (p)∥op =

4

√

 δ2
0

p0

+

δ12
δ2 
+ 2 = p0 p1 p2 Ep (f ).
p1 p2

p0 p1 p2 .

Two-Vertex Antipodal Contraction and Strict Monotonicity
(Proof of Theorem 1.4)

Pm−1
Proof of Theorem 1.4. Let m = 2r + 1 ≥ 5, p ∈ Rm
>0 with
a=0 pa = 1, λ = ∥Km (p)∥op > 0,
and let P ∈ Cm \ C1 satisfy Am P = λLp P with ua = (Pa+1 − Pa )/pa .
Part (a): Antipodal difference equation. Component k of Lp P = λ1 Am P reads
uk−1 − uk =

Pk − Pk−1 Pk+1 − Pk
1
i
i
−
= (−iPk+r + iPk−r ) = (Pk+r+1 − Pk+r ) = pk+r uk+r ,
pk−1
pk
λ
λ
λ
10


since k − r ≡ k + r + 1 (mod m). This proves (11).
Part (b): Nonconstancy of P (k) and exact formula for ∆k . By cyclic relabeling, assume
k = 0 and j = r. First suppose for contradiction that P (0) is constant on the kept vertex set
{1, . . . , r − 1} ∪ {r + 1, . . . , 2r}. Then every unmerged edge vanishes: ua = 0 for a ∈ {1, . . . , r − 2}
(empty when r = 2) and ua = 0 for a ∈ {r + 1, . . . , 2r − 1} (nonempty since r ≥ 2), while the
two merged edges vanish:
p2r u2r + p0 u0 = 0,

pr−1 ur−1 + pr ur = 0.

Applying (11) at vertex 1 gives u0 − u1 = λi pr+1 ur+1 = 0, so u0 = u1 .
 If r ≥ 3, then 1 ∈ {1, . . . , r − 2}, so u1 = 0, giving u0 = 0, and p2r u2r + p0 u0 = 0 yields
u2r = 0. Applying (11) at vertex 2r then gives 0 = u2r−1 − u2r = λi pr−1 ur−1 , so ur−1 = 0,
and hence ur = 0. Thus ua = 0 for all a, contradicting P ∈
/ C1.
 If r = 2 (m = 5), then u3 = 0 and u1 = u0 . Applying (11) at vertex 4 gives −u4 =
u3 − u4 = λi p1 u1 = λi p1 u0 . Substituting into p4 u4 + p0 u0 = 0 yields (p0 − λi p4 p1 )u0 = 0.
Since Re(p0 − λi p4 p1 ) = p0 > 0, we obtain u0 = 0, whence u1 = 0, u4 = 0, and u2 = 0,
again contradicting P ∈
/ C1.

Hence P (k) is nonconstant and Ep(k) (P (k) ) > 0 for every k ∈ Z/mZ.
We now compute Φm−2 (P (k) ) − Φm (P ) and Ep (P ) − Ep(k) (P (k) ) for general k and j = k + r.
P
In Φm (P ) = 2 m−1
/ {k, j} remains an
a=0 det(Pa , Pa+r ), every chord (Pa , Pa+r ) with a, a + r ∈
(k)
antipodal chord of distance r − 1 in P , because the open cyclic arc from a to a + r (length
r) contains exactly one of the two deleted vertices k, j: indeed, k and j = k + r are separated
by r steps in one direction and r + 1 steps in the other, so every length-r arc not starting or
ending at {k, j} contains strictly one of {k, j}. Thus the chords deleted from Φm (P ) are the
three chords incident to k or j, namely (Pj+1 , Pk ) (since j + 1 + r ≡ k), (Pk , Pj ), and (Pj , Pk−1 )
(since j + r ≡ k − 1), while the single new antipodal chord created in Φm−2 (P (k) ) is (Pj+1 , Pk−1 )
(as the cyclic path from j + 1 to k − 1 has length r − 1 in P and avoids both k and j, so it is an
antipodal chord of length r − 1 in P (k) ). Therefore:

Φm−2 (P (k) ) − Φm (P ) = 2 det(Pj+1 , Pk−1 ) − det(Pj+1 , Pk ) − det(Pk , Pj ) − det(Pj , Pk−1 ) .
By bilinearity and antisymmetry of det, the right-hand side factors cleanly as
Φm−2 (P (k) ) − Φm (P ) = 2 det(Pk−1 − Pk , Pj − Pj+1 )
= 2 det(−pk−1 uk−1 , −pj uj ) = 2pk−1 pj det(uk−1 , uj ).

(21)

(Indeed, expanding by bilinearity yields
det(Pk−1 − Pk , Pj − Pj+1 ) = det(Pk−1 , Pj ) − det(Pk−1 , Pj+1 ) − det(Pk , Pj ) + det(Pk , Pj+1 )
= − det(Pj , Pk−1 ) + det(Pj+1 , Pk−1 ) − det(Pk , Pj ) − det(Pj+1 , Pk ),
matching the preceding expression identically.)
For the Dirichlet energy drop, merging two consecutive edges of weights pa−1 , pa and velocities
ua−1 , ua changes the energy by
|pa−1 ua−1 |2 |pa ua |2 |pa−1 ua−1 + pa ua |2
pa−1 pa
+
−
=
|ua−1 − ua |2 = Ha |ua−1 − ua |2 . (22)
pa−1
pa
pa−1 + pa
pa−1 + pa
Deleting k and j performs two disjoint edge merges (at k and at j, which share no edges because
r ≥ 2 implies j − 1 ̸= k − 1 and j ̸= k − 1), so
Ep (P ) − Ep(k) (P (k) ) = Hk |uk−1 − uk |2 + Hj |uj−1 − uj |2 .
11


Applying the eigenvector equation (11) at k (where k + r = j) and at j (where j + r ≡ k − 1
(mod m)) gives
|uk−1 − uk |2 =

p2j
|uj |2 ,
λ2

|uj−1 − uj |2 =

p2k−1
|uk−1 |2 .
λ2

Combining this with (21) yields
∆k =

Hj 2
Hk 2
pk−1 |uk−1 |2 +
p |uj |2 + 2pk−1 pj det(uk−1 , uj ),
λ
λ j

proving (12).
Part (c): Universal zero-sum conservation law. Divide (12) by pk−1 pj (remembering j =
k + r):
Hj
Hk
∆k
=
pk−1 |uk−1 |2 +
pj |uj |2 + 2 det(uk−1 , uj ).
pk−1 pj
λpj
λpk−1
H

p

pk
Hk
Notice that pjj = pj−1j−1
+pj and pk−1 = pk−1 +pk . Now pair each index k with the shifted index
k ′ := k + r + 1 = j + 1 (mod m). For k ′ = j + 1, we have k ′ − 1 = j and j ′ = k ′ + r = j + r + 1 ≡ k
(mod m). Thus the determinant terms of k and k ′ combine via (11) as:
i

2
2 det(uk−1 , uj ) + 2 det(uj , uk ) = 2 det(uk−1 − uk , uj ) = 2 det pj uj , uj = − pj |uj |2 ,
λ
λ

because det(iw, w) = Im(iw w) = Im(−i|w|2 ) = −|w|2 . Meanwhile, the coefficient of λ1 pj |uj |2
coming from the second term of k and the first term of k ′ = j + 1 (where Hj ′ /pj ′ = Hk /pk =
pk−1
pk−1 +pk ) is
pk
pk−1
+
= 1.
pk−1 + pk
pk−1 + pk
Therefore, summing over k ∈ Z/mZ gives
2

m−1
X
k=0

m−1 

X
∆k
=
pk−1 pk+r
=

k=0
m−1
X
k=0

∆k
∆k+r+1
+
pk−1 pj
pj pk


pj−1
pj+1
1
2
2
2
pk−1 |uk−1 | +
pk |uk | − pj |uj | .
λ(pj−1 + pj )
λ(pj + pj+1 )
λ

In the last sum, re-index the first term by k 7→ k + 1 (so k − 1 7→ k and j 7→ j + 1): its coefficient
p
pj+1
of λ1 pk |uk |2 becomes pj +pjj+1 , which adds to pj +p
from the second term to give +1, canceling
j+1
P
m−1
1
2
− λ pj |uj | after re-indexing j 7→ k. Hence 2 k=0 pk−1∆pkk+r = 0, proving (13).
Part (d): Strict spectral monotonicity. Since pk−1 pk+r > 0 for every k, the zero-sum identity
(13) guarantees the existence of at least one k ∈ Z/mZ with ∆k ≥ 0. Since Ep(k) (P (k) ) > 0, we
obtain
Φm−2 (P (k) )
∆k
∥Km−2 (p(k) )∥op ≥
=λ+
≥ λ = ∥Km (p)∥op .
(23)
Ep(k) (P (k) )
Ep(k) (P (k) )
Suppose for contradiction that equality holds in (23), i.e., ∥Km−2 (p(k) )∥op = λ. By cyclic
relabeling, assume k = 0 and j = r. Then ∆0 = 0 and P (0) maximizes Φm−2 /Ep(0) with
maximum value λ, so P (0) satisfies the (m−2)-star Euler-Lagrange equation (11) (with parameter
r′ = r − 1 ≥ 1).
Label the vertices of P (0) in cyclic order as q0 = P1 , . . . , qr−2 = Pr−1 , qr−1 = Pr+1 , . . . , q2r−2 =
P2r . Consider the vertex q2r−2 = P2r in the contracted (m − 2)-star:
 Its incoming edge (from P2r−1 to P2r ) is unmerged for every r ≥ 2 (since 2r − 1 ≥ r + 1),
so its velocity is u2r−1 .

12


 Its outgoing edge (from P2r to P1 ) is the merged edge (2r, 0), with weight p̃2r−2 = p2r + p0
+p0 u0
.
and velocity ũ2r−2 = p2rpu2r2r+p
0
 Its antipodal edge at index (2r − 2) + r′ = 3r − 3 ≡ r − 2 (mod 2r − 1) is the merged edge
(r − 1, r) from Pr−1 to Pr+1 , whose weighted velocity is p̃r−2 ũr−2 = pr−1 ur−1 + pr ur .

Therefore, the contracted Euler-Lagrange equation at q2r−2 reads
u2r−1 − ũ2r−2 =

i
(pr−1 ur−1 + pr ur ).
λ

On the other hand, the original m-star equation (11) at vertex 2r (where 2r + r ≡ r − 1
(mod 2r + 1)) gives
i
u2r−1 − u2r = pr−1 ur−1 .
λ
Subtracting these two equations yields u2r − ũ2r−2 = λi pr ur . By definition of ũ2r−2 , u2r − ũ2r−2 =
p0
i
p2r +p0 (u2r − u0 ), while (11) at vertex 0 gives u2r − u0 = λ pr ur . Hence
p0
p2r
(u2r − u0 ) = u2r − u0 =⇒
(u2r − u0 ) = 0.
p2r + p0
p2r + p0
Since p2r > 0, this forces u2r = u0 , and consequently ur = 0 (from u2r − u0 = λi pr ur ).
Substituting ur = 0 into ∆0 = 0 via (12) gives
0 = ∆0 =

Hr 2
p |u2r |2 ,
λ 2r

which forces u2r = 0 (since Hr , λ, p2r > 0), and hence u0 = u2r = 0.
Finally, we show by finite induction on t = 1, 2, . . . , r that ur−t = 0 and u2r−t = 0. At the
base step (t = 0), we already have ur = 0 and u2r = 0. Assuming ur−t+1 = 0 and u2r−t+1 = 0
for some 1 ≤ t ≤ r:
1. Equation (11) at vertex a = r − t + 1 (where a + r = 2r − t + 1) gives ur−t − ur−t+1 =
i
λ p2r−t+1 u2r−t+1 = 0, so ur−t = 0.
2. Equation (11) at vertex a = 2r − t + 1 (where a + r = 3r − t + 1 ≡ r − t (mod 2r + 1))
gives u2r−t − u2r−t+1 = λi pr−t ur−t = 0, so u2r−t = 0.
Thus ua = 0 for all a ∈ {0, 1, . . . , 2r}, contradicting P ∈
/ C1. This establishes the strict inequality
(14).
Iterating (14) reduces any odd m-star (m ≥ 5) strictly to a 3-star with positive weights
p′ = (p′0 , p′1 , p′2 )psumming to 1. By Theorem 1.3(d) and the three-variable AM-GM inequality,
1
1
∥K3 (p′ )∥op = p′0 p′1 p′2 ≤ 3√
, giving ∥Km (p)∥op < 3√
. When pa = wa /N with wa ∈ Z≥1
3
3
summing to N , every contraction preserves positive integer numerators summing to N , reaching
a 3-star with positivepintegers w0′ + w1′p+ w2′ = N ; by Lemma 5.1 below, w0′ w1′ w2′ ≤ w1∗ w2∗ w3∗ , so
N 2 ∥Km (p)∥op < N 2 w1∗ w2∗ w3∗ /N 3 = N w1∗ w2∗ w3∗ .

5

Resolution of Filliman’s Conjecture and Equality Classification
(Proof of Theorem 1.5)

We first record the elementary discrete balanced-triple optimization lemma (also formally proved
in Lean 4 as discrete balanced triple max and discrete balanced triple eq iff).
Lemma 5.1 (Discrete Balanced-Triple Maximality and Uniqueness). Let N ≥ 3 and let
w1 , w2 , w3 ∈ Z≥1 satisfy w1 + w2 + w3 = N . Then w1 w2 w3 ≤ w1∗ w2∗ w3∗ , where (w1∗ , w2∗ , w3∗ ) is
defined by (1), with equality if and only if max(w1 , w2 , w3 ) − min(w1 , w2 , w3 ) ≤ 1 (equivalently,
{w1 , w2 , w3 } = {w1∗ , w2∗ , w3∗ } as multisets).
13


Proof. Whenever two weights satisfy wi ≥ wj + 2, replacing (wi , wj ) by (wi − 1, wj + 1) preserves
positive integer positivity and sum N , strictly decreases w12 + w22 + w32 (by 2(wi − wj − 1) ≥ 2),
and strictly increases the product because (wi − 1)(wj + 1) − wi wj = wi − wj − 1 ≥ 1. By
induction on w12 + w22 + w32 , every unbalanced triple strictly precedes a balanced triple, and all
balanced triples summing to N are permutations of (w1∗ , w2∗ , w3∗ ).
Proof of Theorem 1.5. Step 1: Balanced three-cluster attainability. Let {1, . . . , N } = V1 ⊔ V2 ⊔ V3
satisfy |Vi | = wi∗ and set H∗ := H∗ (V1 , V2 , V3 ) as in (2).PThen H∗ decomposes as the orthogonal
direct sum H∗ = E1 ⊕ E2 ⊕ E3 , where Ei := {z ∈ RVi : a∈Vi za = 0} has dimension di := wi∗ − 1
P
( 3i=1 di = n − 2). For each a ∈ Vi , projH∗ (ea ) = projp
Ei (ea ) is a vertex of the centered regular
di -simplex Si ⊂ Ei , whose di -volume is voldi (Si ) = wi∗ /di ! (with vol0 ({0}) = 1 if di = 0).
Hence projH∗ (∆n ) = conv(S1 ∪ S2 ∪ S3 ) is the orthogonal free sum of S1 , S2 , S3 in mutually
orthogonal subspaces, whose (n − 2)-volume is

voln−2 projH∗ (∆n ) =

p ∗ ∗ ∗
3
3 p
w1 w2 w3
d1 ! d2 ! d3 ! Y
d1 ! d2 ! d3 ! Y wi∗
voldi (Si ) =
=
.
(d1 + d2 + d3 )!
(n − 2)!
di !
(n − 2)!
i=1

i=1

Step 2: Global upper bound for all H ∈ G(n, n − 2) via Bolzano-Weierstrass closure. Let
H ∈ G(n, n − 2) be arbitrary (possibly degenerate, with zero coordinates ua = 0 or antipodal
pairs), and let U = [x, y] ∈ V2 (1⊥ ) be an orthonormal 2-frame spanning H ⊥ ∩ 1⊥ . On the
connected real-analytic Stiefel manifold V2 (1⊥ ) (which is nonempty and irreducible for n ≥ 3),
the non-antipodal set G := {U ∈ V2 (1⊥ ) : ua =
̸ 0 ∀a, det(ua , ub ) ̸= 0 ∀a ̸= b} is the complement
of a finite union of proper real-analytic hypersurfaces (nonempty since for any N ≥ 4 one may
place ua at slightly perturbed angles on the unit circle and orthonormalize in 1⊥ ). Therefore
G is dense in V2 (1⊥ ), so there exists a sequence U (ℓ) ∈ G converging to U , corresponding to
non-antipodal subspaces H (ℓ) → H in G(n, n − 2).
Each U (ℓ) has an associated integer opposite-wedge matrix K (ℓ) ∈ {−N, . . . , N }N ×N . Since
{−N, . . . , N }N ×N is finite, passing to a subsequence ensures K (ℓ) ≡ K is constant for all ℓ,
where K is the opposite-wedge matrix of the actual non-antipodal configuration U (1) . Because
voln−2 (projH (∆n )) depends continuously on H ∈ G(n, n − 2), taking the limit ℓ → ∞ in
Theorem 1.1(a) yields
p

1
1
(n − 2)! voln−2 projH (∆n ) = √ u∗ (−iK)u ≤ √ ∥K∥op ≤ w1∗ w2∗ w3∗ ,
2 N
N

(24)

where the final inequality follows from Theorem 1.3(a,d), Theorem 1.4(d), and Lemma 5.1 (and
holds trivially if K = 0). This proves (15) for all H ∈ G(n, n − 2).
Step 3: Necessary and sufficient equality classification. Suppose equality holds in (15) for
some H ∈ G(n, n − 2). Then every inequality in (24) must be an equality:
p
1. ∥K∥op = N w1∗ w2∗ w3∗ > 0. Because K is the opposite-wedge matrix of the non-antipodal
configuration U (1) , Theorem 1.3(a) reduces K to an odd m-star (m ≥ 3) with integer
cluster sizes w0 , . . . , wm−1 ≥ 1 summing to N and ∥K∥op p
= N 2 ∥Km (w/N )∥op . By
∗ ∗ ∗
Theorem 1.4(d), m ≥ 5 would give
√ strict inequality ∥K∥op <∗ ∗ N∗w1 w2 w3 ; hence m = 3.
By Theorem 1.3(d), ∥K∥op = N w0 w1 w2 , so w0 w1 w2 = w1 w2 w3 . By Lemma 5.1, the
cluster partition {1, . . . , N } = V1 ⊔ V2 ⊔ V3 has {|V1 |, |V2 |, |V3 |} = {w1∗ , w2∗ , w3∗ } as multisets.
2. 12 u∗ (−iK)u = ∥K∥op =: σ > 0 with ∥u∥22 = 2. Since −iK is Hermitian with largest
eigenvalue σ, this forces u ∈ ker(−iK−σIN ). For the three-cluster matrix K of the partition
V1 ⊔ V2 ⊔ V3 , all rows a, b ∈ Vi of K are identical; therefore (−iKu)a = (−iKu)b , whence
σua = σub and ua = ub for all a, b ∈ Vi (i = 1, 2, 3). Thus both basis vectors x = Re(u)
and y = Im(u) of H ⊥ ∩ 1⊥ are constant on each cluster V1 , V2 , V3 . Since the subspace
W∗ (V1 , V2 , V3 ) := {z ∈ 1⊥ : z is constant on each Vi } has dimension 3 − 1 = 2 and contains
14


the two-dimensional subspace span{x, y} = H ⊥ ∩1⊥ , we conclude H ⊥ ∩1⊥ = W∗ (V1 , V2 , V3 ).
Taking orthogonal complements inside 1⊥ gives uniquely
H = W∗ (V1 , V2 , V3 )⊥ ∩ 1⊥ = H∗ (V1 , V2 , V3 ).

6

Poincaré Constant, Uniform Odd-Star Spectrum, and Random
Triangles (Proof of Theorem 1.6)

Proof of Theorem 1.6. Part (a): Sharp antipodal-cycle Poincaré inequality. By Theorem 1.3(c),
Varν (f ) ≤ ∥Km (p)∥2op Ep (f ) for all f ∈ Rm . For m = 3, Theorem 1.3(d) gives ∥K3 (p)∥2op =
p0 p1 p2 ≤ 1/27, with equality if and only if p0 = p1 = p2 = 1/3 (by AM-GM); for integer weights
pa = wa /N , Lemma 5.1 sharpens this to w1∗ w2∗ w3∗ /N 3 . For odd m ≥ 5, Theorem 1.4(d) gives
strict inequality ∥Km (p)∥2op < 1/27 (and < w1∗ w2∗ w3∗ /N 3 for integer weights), proving (16) and
its strictness conditions.
1
1
Part (b): Exact uniform odd-star spectrum. Let m = 2r + 1 ≥ 3 and p = ( m
,..., m
). Then
1
d
Km ( m 1) is a real skew-symmetric circulant matrix with (a, a + d)-entry m2 for 1 ≤ d ≤ r
(j)

and − m−d
for r + 1 ≤ d ≤ 2r. Its eigenvectors are the discrete Fourier modes ea := ω ja
m2
1
1) on e(j) is
(j = 0, 1, . . . , m − 1, ω := e2πi/m ). For 1 ≤ j ≤ r, the eigenvalue of −iKm ( m
µj = −i

r
X
d
d=1

r
 2πjd 

2 X
jd
−jd
d
sin
ω
−
ω
=
.
m2
m2
m
d=1

P
Using the standard trigonometric identity (verified via Im rd=1 dz d at z = e2πij/m with z r+1/2 =
(−1)j ):
r
 2πjd 
X
(−1)j−1 m
d sin
=
.
m
4 sin(πj/m)
d=1

(Indeed, setting θ = πj/m so z = e2iθ , z r = (−1)j e−iθ , and z r+1 = (−1)j eiθ , we have

r
X
(−1)j re3iθ − (r + 1)eiθ + e2iθ
rz r+2 − (r + 1)z r+1 + z
d
dz =
=
(z − 1)2
−4 sin2 θ · e2iθ
d=1

(−1)j−1 reiθ − (r + 1)e−iθ − 1
=
,
4 sin2 θ
j−1

j−1

(2r+1) sin θ
m
1
whose imaginary part is (−1) 4 sin
= (−1)
2θ
4 sin θ .) Therefore |µj | = 2m sin(πj/m) for
P
1
1
j = 1, . . . , r, proving (17). Since ∥Km ( m
1)∥2F = 2 rj=1 σj2 and also ∥Km ( m
1)∥2F = m ·
Pr
P
2
2
r
−1
m −1
2
2 d=1 (d/m2 )2 = m23 r(r+1)(2r+1)
= m
, we obtain
j=1 σj = 24m2 . Strict monotonic6
12m2
ity of σ1 = (2m sin(π/m))−1 follows because x 7→ sinx x is strictly decreasing on (0, π/2), so
2m sin(π/m) = 2π sin(π/m)
increases strictly to 2π as m → ∞.
π/m
P
Part (c): Sharp planar random-triangle area inequality. First suppose µ = M
a=1 pa δua is
PM
2
∼
a finitely supported probability measure on R = C with pa > 0, a=1 pa = 1, no atom at 0
(ua =
̸ 0), and no antipodal pair among {u1 , . . . , uM }. Let X1 , X2 , X3 ∼ µ be i.i.d. Counting all
3! = 6 ordered permutations of each unordered origin-enclosing triple {a, b, c} gives
X


E area(△X1 X2 X3 ) 1{0∈int △} = 6
pa pb pc area(△ua ub uc )
1≤a<b<c≤M
0∈int △(ua ,ub ,uc )

=3

X
1≤a<b≤M

15

3
K(p)ab det(va , vb ) = v ∗ (−iK(p))v,
2


P
P
√
√
2
2
where va := pa ua (so ∥v∥22 = M
pa pb M
a=1 pa |ua | = E[∥X∥ ]) and K(p)ab :=
c=1 pc τ (a, b, c).
By the same adjacent-ray collapse as in Theorem 1.3(a), either K(p) = 0 or ∥K(p)∥op =
∥Km (p̃)∥op for an odd m-star (m ≥ 3) with positive weights p̃0 , . . . , p̃m−1 summing to 1. By
1
Theorem 1.3(d) and Theorem 1.4(d), ∥K(p)∥op ≤ 3√
, hence
3

 3
3
1
1
E area(△X1 X2 X3 ) 1{0∈int △} ≤ ∥K(p)∥op ∥v∥22 ≤ · √ E[∥X∥2 ] = √ E[∥X∥2 ]. (25)
2
2 3 3
2 3
R
To extend (25) to an arbitrary Borel probability measure µ on R2 with ∥x∥2 dµ(x) < ∞,
note that the set

U := (x1 , x2 , x3 ) ∈ (R2 )3 : 0 ∈ int △(x1 , x2 , x3 )
is open (defined by det(x1 , x2 ), det(x2 , x3 ), det(x3 , x1 ) being all positive or all negative). Hence
F (x1 , x2 , x3 ) := area(△x1 x2 x3 ) 1U (x1 , x2 , x3 ) is nonnegative and lower semicontinuous on (R2 )3 .
For each k ≥ 1, partition the closed ball Bk := {∥x∥ ≤ k} into finitely many Borel cells
of diameter at most 1/k, pick one representative point in each cell, perturb those finitely
many representatives by at most 1/k so they are nonzero and pairwise non-antipodal, and
choose one additional point qk of exact norm ∥qk ∥ = 1/k not antipodal to any representative.
Define Tk : R2 → R2 to send every x in a cell of Bk to its perturbed representative (so
∥Tk (x) − x∥ ≤ 2/k on Bk ) and every x ∈ Bkc to qk , and set µk := (Tk )# µ. Then µk is finitely
supported and non-antipodal, Tk (x) → x pointwise so µk ⇒ µ weakly, and for x ∈ Bk we have
∥Tk (x)∥2 − ∥x∥2 ≤ ∥Tk (x) − x∥(∥Tk (x)∥ + ∥x∥) ≤ k2 (2∥x∥ + k2 ), giving
Z

2

∥x∥ dµk −

Z

5
4
∥x∥ dµ ≤ E[∥X∥] + 2 +
k
k
2

Z

∥x∥2 dµ(x) −−−→ 0,

∥x∥>k

k→∞

since E[∥X∥] ≤ (E[∥X∥2 ])1/2 < ∞ and the tail integral vanishes by dominated convergence.
⊗3 weakly, and the Portmanteau theorem for nonnegative lower semicontinuous
Therefore µ⊗3
k ⇒µ
functions gives
Z
Z
Z
Z
1
1
⊗3
2
⊗3
∥x∥ dµk = √
∥x∥2 dµ,
F dµ ≤ lim inf F dµk ≤ lim inf √
k→∞
k→∞ 2 3
2 3
proving (18).
P
Finally, let µ = M
̸ δ0 be finitely supported with no atom at 0 and no antipodal
a=1 pa δua =
1
1
pair. Equality in (25) forces ∥K(p)∥op = 3√
and v ∈ ker(−iK(p) − 3√
I). By Theorem 1.4(d)
3
3
and three-variable AM-GM equality, the collapsed odd star must have m = 3 and equal cluster
weights p̃0 = p̃1 = p̃2 = 13 . Let the three clusters be C0 , C1 , C2 . For a ∈ Cα , the eigenvector
√
√
1
v divides by pa to show that ua = va / pa depends only on
equation (−iK(p)v)a = 3√
3 a
the cluster α, so all points in Cα coincide at a single point zα ∈ C \ {0}. Solving the 3 × 3
1
Hermitian eigenproblem −iK3 ( 13 , 31 , 31 )(z0 , z1 , z2 )T = 3√
(z , z , z )T gives zα = z0 e2πiα/3 (or
3 0 1 2
its conjugate, corresponding to the opposite orientation), so µ is the uniform distribution
on
P
the three vertices of an equilateral triangle centered at 0. Conversely, for µ = 13 2α=0 δre2πiα/3
√

1
6
(r > 0), E[∥X∥2 ] = r2 and E[F (X1 , X2 , X3 )] = 27
· 3 4 3 r 2 = 2√
r2 .
3

Remark 6.1 (Equality Scope for General Borel Measures). In Theorem 1.6(c), we establish
the sharp inequality (18) for all square-integrable Borel laws on R2 , and the exact iff equality
classification for all finitely supported non-antipodal nonzero laws. Characterizing equality
among general (possibly continuous or antipodal) Borel measures is not claimed here and remains
an interesting open question.

16


7

Lean 4 Formalization Scope and Multi-Layer Verification

All computational artifacts, formal Lean 4 proofs, and test suites are publicly archived under
the MIT license at https://github.com/lluiseriksson/filliman-simplex-codim2. The
verification architecture comprises four independent layers:
1. Exact-Q and 256-bit Arb certification (verify/verify zero float.py, AST=(0,0,0) with
zero floating-point literals, calls, or imports): verifies the combinatorial identities (4) and
(5) over Z, balanced-triple maximality and uniqueness for 3 ≤ N ≤ 60, the exact m = 3
Poincaré identity over Q, the uniform odd-star Fourier spectrum (17) for m ∈ {3, 5, 7, 9, 11},
and 256-bit certified ball enclosures for the eigenvector equation (11), contraction gain
(12), zero-sum conservation law (13), and strict spectral gap (14) on seven uniform and
strongly asymmetric profiles for m ∈ {5, 7, 9}.
2. 60-digit mpmath cross-check (verify/hp check.py): independently checks isospectrality of
−Km (p)2 and L+
p V (multiplicity 2), eigenvector equations, zero-sum conservation residuals
(< 10−52 ), and manifest constant agreement.
3. Adversarial test suite (tests/test filliman.py, run under pytest -W error): includes
negative controls (Frobenius obstruction for m ≥ 5, unbalanced three-cluster strict gap,
two-atom non-antipodal Poincaré ratio 1/16 > 1/27, degenerate zero-coordinate and
antipodal subspaces strictly below the Filliman bound) and automated digit-for-digit
consistency checks between every constant printed in this paper and the generated manifest
verify/constants manifest.json.
4. Pure Init-only Lean 4.36.0 formalization: the modules lean/FillimanCodim2.lean and
lean/AuditAxioms.lean compile cleanly with -DwarningAsError=true, zero sorry, zero
admit, and zero native decide. Without importing Mathlib or external tactics, the
26 exported theorems are proved constructively over Z and N via explicit distributivity
and ac rfl rewrites, omega linear arithmetic, structural induction on a2 + b2 + c2 for
all-N balanced triples, and shift-invariance of Fin m sums for the universal all-odd-m
zero-sum conservation law. Every audited theorem depends only on standard axioms
within {propext, Quot.sound} (with zero Classical.choice).
Table 1 documents the exact correspondence between the mathematical results in this paper
and the machine-checked Lean 4 declarations, explicitly distinguishing what is verified in Lean 4
from the continuous analytic steps proved in Sections 2 to 6 and certified numerically in Arb
and mpmath.

A

Certified Constants and Explicit Verification Tables

Every numerical value in Tables 2, 3, 4, and 5 is reproduced directly from the 256-bit Arb
output verify/constants manifest.json generated by verify/verify zero float.py and
independently checked to 60 digits by verify/hp check.py.

References
[1] G. D. Chakerian and P. Filliman, The measures of the projections of a cube, Studia Sci.
Math. Hungar. 21 (1986), 103-110.
[2] P. Filliman, Extremum problems for zonotopes, Geom. Dedicata 27 (1988), 251-262.
[3] P. Filliman, The extreme projections of the regular simplex, Trans. Amer. Math. Soc. 317
(1990), no. 2, 611-629.
17


Table 1: Honest Lean 4.36.0 formalization scope (lean/FillimanCodim2.lean, audited
via AuditAxioms.lean). All 26 exported theorems depend strictly on axioms within
{propext, Quot.sound}.
Paper Result

Lean 4 Declaration (FillimanCodim2.*)

Scope / Formalized Content

2D determinant, Lagrange,
and Cauchy-Schwarz identities
Triangle area sum and
contraction area identity (21)
Boolean master identity (19)
(Theorem 1.1(c))
Edge-merge Dirichlet energy
drop (22)
Three-cluster Poincaré and
sharp area bound
(Thm. 1.3(d))
Three-variable AM-GM bound
and iff equality
All-N discrete balanced-triple
bound and iff uniqueness
(Lemma 5.1)
Universal all-odd-m zero-sum
conservation law (13)
(Thm. 1.4(c,d))

det2 antisymm, det2 self, normSq nonneg,
lagrange identity 2d, cauchy schwarz det 2d
triangle area sum,
contraction area identity
tau boolean identity

Exact Z2 bilinear and norm
identities
Exact signed determinant
identities over Z2
All 27 sign triples in {−1, 0, 1}3
(axiom: propext)
Cleared-denominator identity
and nonnegativity over Z
Exact 3-cluster variance-energy
identity and sharp area bound
over Z
Exact cubic SOS identity, bound,
and equality iff over Z>0
All integers N ≥ 3: exact max
product and iff balanced
characterization
All odd m = 2r + 1 ≥ 5 over Fin
m: cleared-denominator zero-sum
ˆk ≥ 0
and ∃k, ∆

edge merge energy drop identity,
edge merge energy drop nonneg
three cluster variance energy identity,
quad form det bound,
three cluster sharp area bound
am gm three identity, am gm three int,
am gm three eq iff
discrete swap strict,
discrete balanced triple max,
discrete balanced triple eq iff
eigenvector det identity,
local zero sum pairing,
all m zero sum conservation,
exists nonneg contraction all m
Frobenius obstruction (m ≥ 5) odd star triangle count,
All odd m ≥ 5
and 2-atom negative control
frob exceeds op for all odd ge 5,
(27(m2 − 1) > 24m2 );
two atom poincare exceeds one over 27
1/16 > 1/27 (0 axioms)
Proved analytically in Sections 2 to 6; verified
Real/complex spectral
Not formalized in Init-only Lean
analysis, Gale duality,
numerically in Arb (256-bit) and mpmath (60-digit) (no real-analysis library
strictness cascade, and
imported)
Portmanteau extension

Table 2: Certified universal constants appearing in Theorems 1.1 to 1.6 (256-bit Arb).
Constant
Maximal weighted 3-star norm
Sharp antipodal-cycle Poincaré constant
Random-triangle area constant
Regular 3-star scaled constant
Continuous Wirtinger limit (σ1 as m → ∞)
Continuous Wirtinger Poincaré limit
Asymptotic Frobenius factor
Asymptotic Frobenius/Filliman excess ratio

Exact Expression
√
1/(3 3)
1/27√
1/(2
√ 3)
1/ 3
1/(2π)
2
1/(4π
√ )
1/ 24
√
3/(2 2)

18

Certified Value (25 significant digits)
0.1924500897298752548363829
0.03703703703703703703703704
0.2886751345948128822545744
0.5773502691896257645091488
0.1591549430918953357688838
0.02533029591058444286096987
0.2041241452319315081831070
1.060660171779821286601267


Table
Balanced-triple parameters, maximal scaled volumes (n − 2)! voln−2 (projH∗ (∆n )) =
p ∗ 3:
∗
w1 w2 w3∗ , and runner-up three-cluster products for 3 ≤ n ≤ 20 (4 ≤ N ≤ 21). Filliman [3]
settled n ≤ 8; all n ≥ 9 are newly resolved.
n N (w1∗ , w2∗ , w3∗ )

Q

wi∗ Runner-up

p

w1∗ w2∗ w3∗ (20-digit Arb) Status

3
4
5
6
7
8

4
5
6
7
8
9

(2, 1, 1)
(2, 2, 1)
(2, 2, 2)
(3, 2, 2)
(3, 3, 2)
(3, 3, 3)

2
4
8
12
18
27

0
3
6
9
16
24

1.4142135623730950488
2.0000000000000000000
2.8284271247461900976
3.4641016151377545871
4.2426406871192851464
5.1961524227066318806

Filliman (1990)
Filliman (1990)
Filliman (1990)
Filliman (1990)
Filliman (1990)
Filliman (1990)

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

(4, 3, 3)
(4, 4, 3)
(4, 4, 4)
(5, 4, 4)
(5, 5, 4)
(5, 5, 5)
(6, 5, 5)
(6, 6, 5)
(6, 6, 6)
(7, 6, 6)
(7, 7, 6)
(7, 7, 7)

36
48
64
80
100
125
150
180
216
252
294
343

32
45
60
75
96
120
144
175
210
245
288
336

6.0000000000000000000
6.9282032302755091741
8.0000000000000000000
8.9442719099991587856
10.000000000000000000
11.180339887498948482
12.247448713915890491
13.416407864998738178
14.696938456699068589
15.874507866387543543
17.146428199482246687
18.520259177452134134

First open case, resolved
Resolved
Resolved
Resolved
Resolved
Resolved
Resolved
Resolved
Resolved
Resolved
Resolved
Resolved

1
TableP
4: Certified spectral invariants of uniform odd m-stars Km ( m
1) (Theorem 1.6(b)). Note
r
2
2
2
that
j=1 σj = (m − 1)/(24m ) > 1/27 for every m ≥ 5, demonstrating the Frobenius
obstruction.

m

Tm

σ1 = (2m sin(π/m))−1

σ12

Pr

3
5
7
9
11

1
5
14
30
55

0.19245008972987525484
0.17013016167040798644
0.16462606221160617895
0.16243357778683818068
0.16133934240382833299

0.037037037037037037037
0.028944271909999158786
0.027101740359299627914
0.026384667192632810035
0.026030383407299759213

8/216 = 1/27
24/600 = 1/25
48/1176 = 2/49
80/1944 = 10/243
120/2904 = 5/121

2
j=1 σj (exact Q)

Table 5: Certified 256-bit Arb verification of the strict antipodal contraction gap between
∗
∥Km−2 (p(k ) )∥op and ∥Km (p)∥op for uniform and asymmetric rational profiles (m ∈ {5, 7, 9}).
In every profile, the zero-sum residual encloses 0 to 256-bit Arb precision (< 10−52 in 60-digit
mpmath).
∗

Profile

Exact weights p = w/N k∗ ∥Km (p)∥op

∥Km−2 (p(k ) )∥op

Strict gap

m5 uniform
m5 N9 w31221
m5 N10 w13213
m7 uniform
m7 N12 asym
m9 uniform
m9 N15 asym

(1, 1, 1, 1, 1)/5
(3, 1, 2, 2, 1)/9
(1, 3, 2, 1, 3)/10
(1, 1, 1, 1, 1, 1, 1)/7
(3, 1, 2, 2, 1, 2, 1)/12
(1, . . . , 1)/9 (m = 9)
(3, 1, 2, 1, 2, 2, 1, 2, 1)/15

0.17888543819998317571
0.19245008972987525484
0.18973665961010275992
0.17307809472481640831
0.18420250285444803384
0.16802774186233767087
0.17361474167856303399

0.00875527652957519
0.0133622028687978
0.00958776550560455
0.00845203251321023
0.0124653940082765
0.00559416407549949
0.00887504604723188

0
2
1
0
3
0
3

0.17013016167040798644
0.17908788686107740737
0.18014889410449821109
0.16462606221160617895
0.17173710884617155652
0.16243357778683818068
0.16473969563133115301

19


[4] P. Filliman, Exterior algebra and projections of polytopes, Discrete Comput. Geom. 5 (1990),
no. 3, 305-322.
[5] G. Ivanov, The maximal volume of projections of the cross-polytope, arXiv:2607.12072
(2026).
[6] J. Jakimiuk and C. Pandis, Stability of hyperplane projections of the regular simplex and
Lp -projection bodies of balls in ℓnq (R), arXiv:2610.23489 (2026).
[7] P. McMullen, Transforms, diagrams and representations, in Contributions to Geometry,
Birkhäuser, Basel (1979), 92-130.
[8] P. Nayar and T. Tkocz, Extremal sections and projections of certain convex bodies: a survey,
in Harmonic Analysis and Convexity, De Gruyter (2023), arXiv:2210.00885.
[9] C. Pandis, On extremal volume projections of the simplex and the cube, arXiv:2601.18436
(2026).
[10] G. M. Ziegler, Lectures on Polytopes, Graduate Texts in Mathematics 152, Springer, New
York (1995).

20
