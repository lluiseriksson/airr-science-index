# John-Barthe Whitening, Unconditional Schur-Welch Extremality of Spherical 4-Designs on Real Grassmannians, and Divergent Non-Hadamard Ceilings on Higher Exterior Powers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PBHMV9QJA926VW1/](https://airr.science/papers/ARR-2026-5PBHMV9QJA926VW1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PBHMV9QJA926VW1/ARR-2026-5PBHMV9QJA926VW1-v1.pdf](https://airr.science/papers/ARR-2026-5PBHMV9QJA926VW1/ARR-2026-5PBHMV9QJA926VW1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5PBHMV9QJA926VW1` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Convex Geometry, Representation Theory, Linear Algebra
- **Keywords:** Grassmannian, Plucker embedding, John-Barthe whitening, spherical 4-designs, projective 2-designs, Schur lemma, Welch bound, D4 24-cell, exterior powers, weighing matrices, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.75/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265pbhmv9qja926vw1.v1](https://n2t.net/ark:/77985/a1arr20265pbhmv9qja926vw1.v1)

## How to Cite

> Lluis Eriksson (2026). John-Barthe Whitening, Unconditional Schur-Welch Extremality of Spherical 4-Designs on Real Grassmannians, and Divergent Non-Hadamard Ceilings on Higher Exterior Powers. AIRR.SCIENCE, ARR-2026-5PBHMV9QJA926VW1 (v1). https://airr.science/papers/ARR-2026-5PBHMV9QJA926VW1/

```bibtex
@article{arr_2026_5pbhmv9qja926vw1,
  author  = {Lluis Eriksson},
  title   = {{John-Barthe Whitening, Unconditional Schur-Welch Extremality of Spherical 4-Designs on Real Grassmannians, and Divergent Non-Hadamard Ceilings on Higher Exterior Powers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PBHMV9QJA926VW1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5PBHMV9QJA926VW1/},
}
```

## Abstract

Minimizing the entrywise l4 norm of Plucker coordinates ||u_1 ^... ^ u_k||_4^4 on real Grassmannians Gr(k, R^m) governs both geometric volume dispersion of tight frames and universal non-Hadamard barriers on exterior powers Lambda^k(O(m)) subset O(C(m,k)). Here we resolve the k = 3 Grassmannian problem unconditionally and establish the universal all-k architecture through five self-contained results. First, minimizing a quartic John-Barthe potential over SL(k, R)-whitening transforms proves a universal reduction for all k >= 1 and m >= k: every U in Gr(k, R^m) satisfies ||u_1 ^... ^ u_k||_4^4 >= (k^{2k}/(k! m^k)) inf_{mu in P_iso(S^{k-1})} E_{mu^{otimes k}}[det(x_1,...,x_k)^4]. Second, an elementary Gram-Schmidt Beta product yields the exact Haar moment E_k = k!(k+2)! / (2 k^k (k+2)^k) and proves universal strict quadratic stability c_2(k)/E_k = (k+2)/(2 k^2 (k+1)) > 0 for every projective 2-design (even-4-design) in every dimension k >= 2. Third, for k = 3 (S^2), combining the Welch bound ||H_4||_F^2 <= 54/5 with an exact SO(3)-Schur slice identity ||M_u||_F^2 = (572/245)||u||_F^2 on H_4(R^3) (verified by hand from five nonzero pairs of u_5 = z(x^3 - 3xy^2)) closes the purely rational inequality 1144 < 1323, proving unconditionally that E_{mu^{otimes 3}}[det(x,y,z)^4] >= 8/75 and min_{Gr(3,R^m)} ||u_1^u_2^u_3||_4^4 >= 324/(25 m^3), with equality iff U yields a projective 2-design (antipodal spherical 5-design) on S^2. This reveals a sharp arithmetic-geometric phase transition: exact saturation over Q(sqrt(5)) by the icosahedron (m=6), dodecahedron (m=10), icosidodecahedron (m=15), and m=9; exact Hodge-dual solutions below the DGS bound (m=3,4,5 -> 1, 1/4, 3/25); an unconditional Naimark parity obstruction at m=7; and non-equinorm symmetry breaking at m in {7,8}. Fourth, on Lambda^3(O(m)) we deduce ||Lambda^3(Q)||_4^4 >= (54/25)(1-1/m)(1-2/m) -> 2.16 (separating Lambda^3(O(6)) subset O(20) from H_20/sqrt(20) via 6/5 > 1), prove exact D_4 24-cell saturation C_4/12^4 = 5/1458 in Gr(4,12), and prove strict monotonicity and quadratic divergence C_k/k! ~ k^2/(2e^2). Fifth, we prove an exact Hadamard Lambda^3 weighing law Lambda^3(H_m/sqrt(m)) = 4 m^{-3/2} W(C(m,3), m^3/16), all-k Grover exterior laws generating twin infinite weighing families W(C(2k,k), k^2) and W(C(2k+2,k), (k+1)^2), and an exact coupled exterior-square trace identity for arbitrary Q in R^{m x m}. Backed by 38 zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice), 16 AST-pure exact-Q/Q(sqrt(5)) checks, and 22 adversarial pytest tests.

## Full Text

AIRR.SCIENCE · ARR-2026-5PBHMV9QJA926VW1 v1 [Mathematics] 9 Dec 2026

John–Barthe Whitening, Unconditional Schur–Welch
Extremality of Spherical 4-Designs on Real
Grassmannians, and Divergent Non-Hadamard
Ceilings on Higher Exterior Powers
Lluis Eriksson
Independent Researcher, Sweden
github.com/lluiseriksson/grassmannian-spherical-4designs-exterior-non-hadamard

December 9, 2026
Abstract
Minimizing the entrywise ℓ norm of Plücker coordinates ∥u1 ∧ · · · ∧ uk ∥44 on real Grassmannians Gr(k, Rm ) governs both geometric volume dispersion of tight frames and universal
non-Hadamard barriers on exterior powers Λk (O(m)) ⊂ O( m
k ). While the k = 2 floor
3/m2 was recently established via planar sum-of-squares duality, higher exterior degrees
k ≥ 3 encounter genuine non-Abelian spherical harmonics and cubic curvature. Here we
resolve the k = 3 Grassmannian problem unconditionally and establish the universal all-k
architecture through five self-contained results. First, minimizing a quartic John–Barthe
potential over SL(k, R)-whitening transforms proves a universal reduction for all k ≥ 1 and
2k
m ≥ k: every U ∈ Gr(k, Rm ) satisfies ∥u1 ∧ · · · ∧ uk ∥44 ≥ k!kmk inf µ Eµ⊗k [det(x1 , . . . , xk )4 ]
over isotropic probability measures µ on S k−1 . Second, an elementary Gram–Schmidt Beta
product yields the exact Haar moment Ek = 2kk!(k+2)!
k (k+2)k and proves universal strict quadratic
4

stability c2 (k)/Ek = 2k2k+2
(k+1) > 0 for every projective 2-design (even-4-design) in every
dimension k ≥ 2. Third, for k = 3 (S 2 ), combining the Welch bound ∥H4 ∥2F ≤ 54/5 with an
2
3
exact SO(3)-Schur slice identity ∥Mu ∥2F = 572
245 ∥u∥F on H4 (R ) (verified by hand from five
3
2
nonzero pairs of u5 = z(x − 3xy )) closes the purely rational inequality 1144 < 1323, proving
unconditionally that Eµ⊗3 [det(x, y, z)4 ] ≥ 8/75 and minGr(3,Rm ) ∥u1 ∧u2 ∧u3 ∥44 ≥ 324/(25m3 ),
with equality if and only if U yields a projective 2-design (antipodal spherical 5-design)
on S 2 . √This reveals a sharp arithmetic-geometric phase transition: exact saturation
over Q( 5) by the icosahedron (m = 6), dodecahedron (m = 10), icosidodecahedron
(m = 15), and m = 9; exact Hodge-dual solutions below the Delsarte–Goethals–Seidel
bound (m = 3, 4, 5 7→ 1, 1/4, 3/25); an unconditional Naimark parity obstruction at m = 7;
and non-equinorm symmetry breaking at m ∈ {7, 8}. Fourth, on Λ3 (O(m)) we deduce
54
the universal non-Hadamard floor ∥Λ3 (Q)∥44 ≥ 25
(1 − 1/m)(1 − 2/m) → 2.16 (separat√
3
ing Λ (O(6)) ⊂ O(20) from H20 / 20 via 6/5 > 1), show that the D4 24-cell saturates
C4 /124 = 5/1458 in Gr(4, 12), and prove that the design barrier Ck /k! ∼ k 2 /(2e2 ) increases
3
strictly and
quadratically
 3in k. Fifth, we prove an exact Hadamard Λ weighing law
√ diverges−3/2
m
3
Λ (Hm / m) = 4m
W ( 3 , m /16), all-k Grover exterior laws generating twin infinite
 2

2k+2
weighing families W ( 2k
, (k + 1)2 ), and an exact coupled exterior-square
k , k ) and W (
k
m×m
trace identity for arbitrary Q ∈ R
. All algebraic certificates are machine-checked across
five verification layers, including 38 zero-import constructive Lean 4.36.0 theorems with zero
sorryAx and zero Classical.choice.

1

Introduction

4
For any orthogonal matrix
PN Q ∈ 4O(N ), the entrywise ℓ norm√satisfies the elementary Cauchy–
4
Schwarz floor ∥Q∥4 := i,j=1 Qij ≥ 1, attained if and only if N Q is a real Hadamard matrix.

1


When Q is constrained to lie in an exterior-power representation Λk (O(m)) ⊂ O( m
k )—whose
entries are the k × k minors of an m × m orthogonal matrix—this Hadamard floor becomes
unattainable as soon as k ≥ 2 and m is large. In [5], it was shown for k = 2 that every 2-plane
U ∈ Gr(2, Rm ) satisfies the sharp Plücker ℓ4 floor ∥u1 ∧ u2 ∥44 ≥ m32 , implying the universal
1
Λ2 (O(m)) non-Hadamard barrier ∥Λ2 (Q)∥44 ≥ 32 (1 − m
) → 32 > 1 (with direct consequences for
stabilizer Rényi magic of two-qubit gates via Ad(SU(4)) = Λ2 (SO(6))).
Passing from k = 2 to k ≥ 3 crosses a profound structural threshold. On the circle S 1 (k = 2),
the fourth power of the 2 × 2 determinant sin4 (θ1 − θ2 ) = 38 − 21 cos(2(θ1 − θ2 )) + 18 cos(4(θ1 − θ2 ))
decomposes into Abelian characters with strictly positive degree-4 coefficient, making global
minimality of spherical 4-designs immediate. On S k−1 for k ≥ 3, however, det(x1 , . . . , xk )4 is
a multilinear degree-k functional of the fourth-moment tensor M4 = k 2 Eµ [x⊗4 ], introducing
cubic (k = 3) and higher-degree harmonic self-interactions Φ(H4 ) that can take strictly negative
values (for instance on the 3-cube in S 2 ). A priori, it is far from obvious whether spherical
4-designs remain global minimizers of Eµ⊗k [det4 ], whether non-equinorm frames in Gr(k, Rm )
can undercut isotropic measures, or how the non-Hadamard barrier behaves as k grows.
In this work we synthesize convex geometry (John–Barthe isotropic positions [8, 2]), SO(3)representation theory (Schur’s lemma on H4 (R3 )), frame theory (Welch bounds [10]), spherical
designs [4, 9, 7], Hodge duality, and combinatorial weighing matrices [6] to resolve these questions:
1. Universal SL(k, R) John–Barthe Whitening (Theorem 2.1): A five-line variational
argument eliminates all row-norm heterogeneity and reduces minGr(k,Rm ) ∥u1 ∧ · · · ∧ uk ∥44
to the Sylvester–Busemann L4 volume problem [3] over isotropic probability measures on
S k−1 for every k ≥ 1, m ≥ k.
2. All-k Rigidity & k = 3 Schur–Welch Closure (Lemma 3.1, Theorem 3.3, Proposition 3.4): We prove Ek = 2kk!(k+2)!
k (k+2)k and universal quadratic stability c2 (k)/Ek =
k+2
> 0 for all k ≥ 2 via a three-line two-point kernel identity. For k = 3, a purely
2k2 (k+1)
2
rational SO(3)-Schur slice norm (∥Mu ∥2F = 572
245 ∥u∥F , verified by hand via five sparse pairs)
paired with the Welch bound ∥H4 ∥2F ≤ 54/5 closes the strict inequality 1144 < 1323,
unconditionally establishing ∥u1 ∧ u2 ∧ u3 ∥44 ≥ 324/(25m3 ) on Gr(3, Rm ) with equality if
and only if the rows form an antipodal spherical 5-design on S 2 . Together with Hodge

duality Gr(k, Rm ) ∼
= Gr(m − k, Rm ), this maps the entire arithmetic-geometric landscape
across m ≥ 3.
3. Divergent Θ(k 2 ) Exterior Ceilings & D4 Saturation (Theorem 4.1, Corollary 4.2):
1
2
We establish the unconditional floor ∥Λ3 (Q)∥44 ≥ 54
25 (1 − m )(1 − m ) → 2.16 (separating
√
Λ3 (O(6)) ⊂ O(20) from H20 / 20 via 65 > 1), prove exact D4 24-cell saturation at k =
5
k2
4, m = 12 ( 1458
), and show that the spherical 4-design ceiling Ck /k! ∼ 2e
2 diverges
quadratically in k.
4. Higher-Exterior Weighing Laws & Coupled Trace Identity (Theorems 5.1–5.3):
 m3
√
We prove that Λ3 (Hm / m) is always an exact weighing matrix m43/2 W ( m
3 , 16 ) exceeding
the design floor by the universal factor 100
;
derive
exact
all-k
Grover
norms Λk (Gm )
81


2k+2
2
producing two infinite weighing families W ( 2k
, (k + 1)2 ); and prove
k , k ) and W (
k
an exact coupled exterior-square trace identity for arbitrary Q ∈ Rm×m .
√
Every algebraic identity, exact Q( 5) design check, exhaustive {±1}3×3 minor parity check,
and numerical bound is independently audited across five verification layers, including a standalone zero-import constructive Lean 4.36.0 formalization of 38 theorems with zero sorryAx
and zero Classical.choice.

2


2

Universal SL(k, R) John–Barthe Whitening and Hodge Duality

Let Gr(k, Rm ) denote the Grassmannian of k-dimensional subspaces of Rm , represented by
m × k matrices U = [u1P| · · · | uk ] with orthonormal columns (U T U = Ik ) and row vectors
T
4
r1 , . . . , rm ∈ Rk , so that m
i=1 ri ri = Ik . The Plücker ℓ functional is independent of the choice
of orthonormal basis of col(U ) and equals
X
∥u1 ∧ · · · ∧ uk ∥44 =
det(ri1 , . . . , rik )4 .
(1)
1≤i1 <···<ik ≤m

Let Piso (S k−1 ) denote the set of Borel probability measures µ on the unit sphere S k−1 ⊂ Rk
satisfying the isotropy condition Ex∼µ [xxT ] = k1 Ik .
Theorem 2.1 (Universal SL(k, R) John–Barthe Whitening Reduction). For every k ≥ 1, every
m ≥ k, and every U ∈ Gr(k, Rm ) with rows r1 , . . . , rm ∈ Rk ,


k 2k
4
inf
E
.
⊗k det(x1 , . . . , xk )
µ
k! mk µ∈Piso (S k−1 )

∥u1 ∧ · · · ∧ uk ∥44 ≥

(2)

k
Equality holds if and only if U is equinorm
(∥ri ∥2 = m
for all i = 1, . . . , m) and the uniform
1 Pm
discrete probability measure µU = m i=1 δri /∥ri ∥ achieves the infimum on the right-hand side.

Proof. Let S1+ := {A ∈ Sym+ (k) : det A = 1} be the smooth closed manifold of symmetric
positive-definite k × k matrices of unit determinant, and define the smooth quartic potential
F (A) :=

m
X
(riT Ari )2 ,

A ∈ S1+ .

i=1

Since

Pm

T
i=1 ri ri = Ik , we have

1
F (A) ≥
m

Pm

T
i=1 ri Ari = Tr(A). By Cauchy–Schwarz,

m
X

!2
riT Ari

=

i=1

1
1
(Tr A)2 ≥
λmax (A)2 .
m
m

(3)

Since det A = 1 forces λmin (A) ≥ λmax (A)−(k−1) , any divergent sequence in S1+ satisfies
λmax (A) → ∞ and hence F (A) → ∞. Thus F is coercive on S1+ and attains a global minimum
at some A∗ ∈ S1+ .
For every symmetric tangent perturbation H ∈ Sym(k) satisfying Tr(A−1
∗ H) = 0, first-order
stationarity yields
*m
+
X
d
F (A∗ + tH) = 2
(riT A∗ ri ) ri riT , H
.
0 =
dt t=0
i=1

F

P
T
T
−1
Hence there exists a Lagrange multiplier λ ∈ R such that m
i=1 (ri A∗ ri ) ri ri = λA∗ . Define
P
1/2
1/2
4
the whitened row vectors r̂i := A∗ ri ∈ Rk and Ŝ := F (A∗ ) = m
i=1 ∥r̂i ∥ . Conjugating by A∗
produces
m
X
Ŝ
∥r̂i ∥2 r̂i r̂iT = λIk ,
and taking traces gives λ = > 0.
k
i=1

P
∥r̂i ∥4
Consequently, the discrete weighted probability measure µ̂ :=
i:r̂i ̸=0 Ŝ δr̂i /∥r̂i ∥ lies in
P
1
2
T
Piso (S k−1 ): its weights sum to 1, and Eµ̂ [xxT ] = 1 m
i=1 ∥r̂i ∥ r̂i r̂i = k Ik .
Ŝ

1/2
Because det(A∗ ) = (det A∗ )1/2

= 1, every k × k minor is invariant under whitening:
det(r̂i1 , . . . , r̂ik ) = det(ri1 , . . . , rik ). Letting I+ := {i ∈ {1, . . . , m} : r̂i =
̸ 0} and expanding the
3


k-fold expectation over µ̂⊗k (where repeated indices and zero rows contribute zero determinant)
yields


4

Eµ̂⊗k det(x1 , . . . , xk )


=
=

1

X

Ŝ k i1 ,...,i ∈I+
k
X
k!
Ŝ k


r̂i1
r̂ik 4
∥r̂i1 ∥ · · · ∥r̂ik ∥ det
,...,
∥r̂i1 ∥
∥r̂ik ∥
4

4

det(r̂i1 , . . . , r̂ik )4 =

1≤i1 <···<ik ≤m

k!
Ŝ k

∥u1 ∧ · · · ∧ uk ∥44 .

Moreover, by Cauchy–Schwarz and the Cauchy–Binet determinant expectation identity, every µ ∈
Piso (S k−1 ) satisfies Eµ⊗k [det(x1 , . . . , xk )4 ] ≥ (Eµ⊗k [det(x1 , . . . , xk )2 ])2 = (k! det(Eµ [xxT ]))2 =
(k!/k k )2 > 0, so the infimum in (2) is strictly positive. Finally, combining (3) with the AM–GM
inequality Tr(A∗ ) ≥ k(det A∗ )1/k = k (formalized constructively for k = 3 in Lean 4, t09–t10)
gives
1
k2
Ŝ ≥
(Tr A∗ )2 ≥
,
(4)
m
m
with equality if and only if A∗ = Ik (equality in AM–GM) and all ∥ri ∥2 = riT A∗ ri coincide, i.e.,
k
∥ri ∥2 = m
(equality in Cauchy–Schwarz). Since the infimum is strictly positive, substituting
k
2k
Ŝ ≥ k /mk yields (2) and its exact equality characterization.
Corollary 2.2 (Two-Line k = 2 Reproof and Hodge Duality).
1. For k = 2, every µ ∈ Piso (S 1 ) satisfies Eµ [e2iθ ] = 0, hence Eµ⊗2 [sin4 (θ1 − θ2 )] = 38 +
3
24
3
1
3
4iθ 2
4
8 |Eµ [e ]| ≥ 8 , immediately recovering ∥u1 ∧ u2 ∥4 ≥ 2! m2 · 8 = m2 [5].
2. For all 0 ≤ k ≤ m and every U ∈ Gr(k, Rm ) with orthogonal complement U ⊥ ∈ Gr(m −
k, Rm ) (taking the unique Plücker coordinate of Gr(0, Rm ) to be 1), the Hodge star maps
the Plücker coordinates of U bijectively onto those of U ⊥ up to signs, giving the exact
duality
min
∥u1 ∧ · · · ∧ uk ∥44 =
min
∥v1 ∧ · · · ∧ vm−k ∥44 .
(5)
U ∈Gr(k,Rm )

3

V ∈Gr(m−k,Rm )

All-k Quadratic Stability and Unconditional Schur–Welch
Extremality on S 2 and Gr(3, Rm )

Recall that a measure µ ∈ P(S k−1 ) is a projective 2-design (equivalently, an even-4-design,
meaning that its antipodal symmetrization µ̃ := 12 (µ + (−µ)) is an antipodal spherical 5design on S k−1 ) if Eµ [P (x)] = Eσ [P (x)] for every even polynomial P of degree at most 4,
where σ = σk−1 denotes the normalized Haar probability measure on S k−1 . Notice that
det(x1 , . . . , xk )4 is invariant under independent sign flips xr 7→ −xr , so Eµ⊗k [det(x1 , . . . , xk )4 ] =
Eµ̃⊗k [det(x1 , . . . , xk )4 ] depends solely on the even moments of µ up to degree 4 (and is insensitive
to odd moments of degrees 1 and 3). For any µ ∈ Piso (S k−1 ), define the scaled fourth-moment
tensor M4 (µ) := k 2 Eµ [x⊗4 ] ∈ Sym4 (Rk ) and its harmonic deviation
H4 (µ) := M4 (µ) − Miso ,

Miso := k 2 Eσ [x⊗4 ].

Thus µ ∈ Piso (S k−1 ) is a projective 2-design if and only if H4 (µ) = 0. Contracting any two
indices of M4 (µ) yields k 2 Eµ [∥x∥2 x⊗2 ] = k 2 · k1 Ik = kIk , matching the contraction of Miso
identically. Therefore every pairwise contraction of H4 (µ) vanishes, so H4 (µ) lies strictly in the
irreducible O(k)-space H4 (Rk ) of totally symmetric, completely traceless 4-tensors (equivalently,
k
degree-4 solid
P spherical harmonics on R ), orthogonal to Miso in the Frobenius inner product
⟨A, B⟩F = i1 ,...,i4 Ai1 i2 i3 i4 Bi1 i2 i3 i4 .

4


Lemma 3.1 (Exact Telescoping Haar Moment and Universal All-k Quadratic Stability). For
every dimension k ≥ 1, the Haar fourth volume moment equals


Ek := Eσ⊗k det(x1 , . . . , xk )4 =
k−1

k! (k + 2)!
.
2 k k (k + 2)k

(6)

Moreover, for every k ≥ 2 and every µ = σk−1 + δ ∈ Piso (S k−1 ) with harmonic deviation
H4 = H4 (µ) ∈ H4 (Rk ), the multilinear expansion of Eµ⊗k [det(x1 , . . . , xk )4 ] in powers of δ has
vanishing linear term, strictly positive universal quadratic term, and higher-order remainder
given purely by degree-r homogeneous polynomials Ψr (H4 ) in H4 :
k

4


Eµ⊗k det(x1 , . . . , xk )


X
k+2
2
= Ek +
E
∥H
∥
+
Ψr (H4 ),
4
k
F
2 k 2 (k + 1)

(7)

r=3

R
⊗(k−r)
where Ψr (H4 ) := kr
det(x1 , . . . , xk )4 dδ ⊗r dσk−1
satisfies |Ψr (H4 )| = Ok (∥H4 ∥rF ). In particular, every projective 2-design (antipodal spherical 5-design) on S k−1 is a strict local minimizer
of Eµ⊗k [det4 ] within Piso (S k−1 ) in the fourth-moment norm ∥H4 (µ)∥F .
Q
Proof. For (6), write det(x1 , . . . , xk )4 = kr=1 dist(xr , Vr−1 )4 , where Vr−1 = span(x1 , . . . , xr−1 )
has dimension r − 1 almost surely. For r = 1, D1 := ∥x1 ∥2 = 1 deterministically, so E[D12 ] =
1 = k(k+2)
k(k+2) . For 2 ≤ r ≤ k, by O(k)-invariance of σk−1 , conditioned on x1 , . . . , xr−1 , the squared
distance Dr := dist(xr , Vr−1 )2 is distributed as the sum of squares of k − r + 1 coordinates
of a uniform unit vector on S k−1 , hence Dr ∼ Beta( k−r+1
, r−1
2
2 ) independently of x1 , . . . , xr−1 .
a(a+1)
k−r+1
2
Using E[B ] = (a+b)(a+b+1) for B ∼ Beta(a, b) with a =
and a + b = k2 , we obtain
2
E[Dr2 ] = (k−r+1)(k−r+3)
for all 1 ≤ r ≤ k. Setting j = k − r + 1 gives the telescoping product
k(k+2)
Ek =

k
Y
j(j + 2)
j=1

k(k + 2)

=

k! · 21 (k + 2)!
k! (k + 2)!
=
.
k
k
k (k + 2)
2 k k (k + 2)k

For (7), expand (σk−1 + δ)⊗k by powers of δ. At order r = 1, by O(k)-invariance of
R
the marginal det(x1 , x2 , . . . , xk )4 Rdσ(x2 ) · · · dσ(xk ) is constant in x1 ∈ S k−1 and
therefore integrates
to zero against δ (since 1 dδ = 0). At order r = 2, the two-point kernel
R
Kk (x1 · x2 ) := det(x1 , x2 , x3 , . . . , xk )4 dσ(x3 ) · · · dσ(xk ) factors by orthogonal projection onto
span(x1 , x2 )⊥ as
2
Kk (x1 · x2 ) = Ak 1 − (x1 · x2 )2 ,
⊗(k−1)
σk−1 ,

for a constant Ak > 0 fixed by Ex1 ,x2 ∼σ [Kk (x1 · x2 )] = Ek . Since t = x1 · x2 has E[t2 ] = k1
3
3
and E[t4 ] = k(k+2)
, we have E[(1 − t2 )2 ] = 1 − k2 + k(k+2)
= (k−1)(k+1)
(Lean 4, t11), giving
k(k+2)
k(k+2)
Ak = (k−1)(k+1)
Ek . Expanding (1 − (x1 · x2 )2 )2 = 1 − 2(x1 · x2 )2 + (x1 · x2 )4 , the degree-0 and

degree-2 terms vanish identically against δ ⊗ δ because µ ∈ Piso (S k−1 ), while the degree-4 term

RR
R
yields (x1 · x2 )4 dδ(x1 ) dδ(x2 ) = ∥ x⊗4 dδ∥2F = k −4 ∥H4 ∥2F . Multiplying by k2 = k(k−1)
yields
2
 
∥H4 ∥2F
∥H4 ∥2F
k
k(k − 1)
k(k + 2)
k+2
Ak
·
E
·
Ek ∥H4 ∥2F .
=
=
k
2
k4
2
(k − 1)(k + 1)
k4
2 k 2 (k + 1)
Finally, for each 3 ≤ r ≤ k, because det(x1 , . . . , xk )4 is a homogeneous degree-4 polynomial in each
R
⊗(k−r)
argument xs separately and x⊗4 dδ = k −2 H4 , integrating against σk−1
produces a fixed finite

4
(r)
k
⊗r
tensor contraction T
∈ (Sym (R )) independent of µ, so Ψr (H4 ) = kr k −2r ⟨T (r) , H4⊗r ⟩F
is an r-linear form solely in H4 satisfying |Ψr (H4 )| ≤ Ck′ ∥H4 ∥rF . Thus the positive quadratic
term dominates for small ∥H4 ∥F > 0, establishing (7) and strict local minimality (Lean 4,
t12–t13).
5


We now specialize to k = 3 (S 2 ), where the expansion (7) terminates exactly at order r = 3.
For symmetric 4-tensors A, B, C ∈ Sym4 (R3 ), define the SO(3)-invariant symmetric trilinear
form
4
X
Y
Φ(A, B, C) :=
Aa Bb Cc
εas bs cs ,
Φ(A) := Φ(A, A, A),
(8)
s=1

a,b,c∈{1,2,3}4

4
P
where εijk is the 3 × 3 Levi-Civita symbol. Since det(x, y, z)4 =
i,j,l εijl xi yj zl , we have
the exact identity Φ(M4 (µ)) = 93 Eµ⊗3 [det(x, y, z)4 ] = 729 Eµ⊗3 [det(x, y, z)4 ]. By Lemma 3.1
8
5
(E3 = 75
= 72
and 2k2k+2
),
(k+1)
27
1944
+
∥H4 ∥2F + Φ(H4 ).
25
5

Φ(M4 ) =

(9)

To control the potentially negative cubic term Φ(H4 ), for each u ∈ H4 (R3 ) let Mu ∈ Sym(H4 (R3 ))
denote the symmetric slice operator defined by ⟨v, Mu w⟩F = Φ(u, v, w) for all v, w ∈ H4 (R3 ).
Lemma 3.2 (Exact SO(3)-Schur Slice Norm on H4 (R3 )). For every u ∈ H4 (R3 ), the Frobenius
norm of the slice operator Mu satisfies
∥Mu ∥2F =

572
∥u∥2F .
245

(10)

P
Proof. Identify a homogeneous degree-4 harmonic polynomial P (x, y, z) = a+b+c=4 ca,b,c xa y b z c
with the unique symmetricP4-tensor T ∈ H4 (R3 ) satisfying P (x) = ⟨T, x⊗4 ⟩F , whose squared
4
Frobenius norm is ∥T ∥2F = a+b+c=4 c2a,b,c / a,b,c
. Under the orthogonal action of SO(3), H4 (R3 )
is the absolutely irreducible 9-dimensional spin-4 representation (its odd dimension ensures
EndSO(3) (H4 (R3 )) = RI9 ), and (u, v) 7→ Tr(Mu Mv ) is an SO(3)-invariant symmetric bilinear
form on H4 (R3 ) (since εijk is SO(3)-invariant). By Schur’s lemma over R, there exists a single
constant κ ≥ 0 such that ∥Mu ∥2F = Tr(Mu2 ) = κ∥u∥2F for all u ∈ H4 (R3 ).
Consider the standard orthogonal basis {u0 , . . . , u8 } of H4 (R3 ) with exact squared Frobenius
norms nj = ∥uj ∥2F :
u0 = 35z 4 − 30z 2 r2 + 3r4 (n0 = 280),

u1 = xz(7z 2 − 3r2 ) (n1 = 7),

u2 = yz(7z 2 − 3r2 ) (n2 = 7),

u3 = (x2 − y 2 )(7z 2 − r2 ) (n3 = 14),

u4 = 2xy(7z 2 − r2 ) (n4 = 14),

u5 = z(x3 − 3xy 2 ) (n5 = 1),

u6 = z(3x2 y − y 3 ) (n6 = 1),

u7 = x4 − 6x2 y 2 + y 4 (n7 = 8),

u8 = 4x3 y − 4xy 3 (n8 = 8),
where r2 = x2 + y 2 + z 2 . Evaluate κ = ∥Mu5 ∥2F at the unit vector u5 = x3 z − 3xy 2 z (∥u5 ∥2F =
1
9
4 + 12 = 1). By z-parity and azimuthal m-selection rules (m(u5 ) = ±3), only five upper-triangular
index pairs (j ≤ k) have nonzero contraction cjk := Φ(u5 , uj , uk ):
(j, k) ∈ {(0, 5), (1, 3), (1, 7), (2, 4), (2, 8)} with

cjk = (−12, 2, −4, −2, −4).

Summing 2c2jk /(nj nk ) over these five strictly off-diagonal pairs (and independently verified across
all 9 basis slices in Layer 1 Check C03 and Lean 4 t01) yields


144
4
16
4
16
κ=2
+
+
+
+
280 · 1 7 · 14 7 · 8 7 · 14 7 · 8


18
4
4
2(126 + 20 + 140)
572
=2
+
+
=
=
.
35 49 7
245
245

6


Theorem 3.3 (Unconditional Sylvester–Busemann L4 Extremum on S 2 and Universal Gr(3, Rm )
Floor). For every isotropic probability measure µ ∈ Piso (S 2 ),
!
r


1144
8
8
1
1−
∥H4 (µ)∥2F ≥
Eµ⊗3 det(x, y, z)4 ≥
+
,
(11)
75
135
1323
75
with equality if and only if H4 (µ) = 0, i.e., µ is a projective 2-design on S 2 (equivalently, its
antipodal symmetrization µ̃ = 12 (µ + (−µ)) is a spherical 5-design on S 2 ). Consequently, for
every m ≥ 3 and every U ∈ Gr(3, Rm ),
∥u1 ∧ u2 ∧ u3 ∥44 ≥

324
,
25 m3

(12)

3
with equality if and only if U is equinorm (∥ri ∥2 = m
) and its 2m antipodal normalized rows
m
{±ri /∥ri ∥}i=1 form a spherical 5-design (projective 2-design) on S 2 .

Proof. For any µ ∈ Piso (S 2 ), since |x·y| ≤ 1 on S 2 , we have (x·y)4 ≤ (x·y)2 . Taking expectations
over x, y ∼ µ yields the one-line Welch ceiling


1
∥M4 ∥2F = 81 Eµ⊗2 (x · y)4 ≤ 81 Eµ⊗2 (x · y)2 = 81 Tr Eµ [xxT ]2 = 81 · = 27.
3

(13)

2

Since Miso = 95 (x2 + y 2 + z 2 )2 has ∥Miso ∥2F = 3 · ( 95 )2 + 3 · (18/5)
= 81
6
5 and H4 ⊥ Miso , it follows
that
81
54
∥H4 ∥2F = ∥M4 ∥2F − ∥Miso ∥2F ≤ 27 −
=
.
(14)
5
5
Now bound |Φ(H4 )| via Cauchy–Schwarz, Lemma 3.2, and (14):
|Φ(H4 )| = ⟨H4 , MH4 H4 ⟩F ≤ ∥MH4 ∥op ∥H4 ∥2F ≤ ∥MH4 ∥F ∥H4 ∥2F
r
r
r
572
572 54
27 1144
3
2
∥H4 ∥F ≤
·
∥H4 ∥F =
∥H4 ∥2F .
=
245
245 5
5 1323
179
> 0, Lean 4 t02–t03), substituting into (9)
Because 1144 < 1323 (exact rational gap 1323
and dividing by 729 gives (11), with equality if and only if H4 (µ) = 0 (i.e., µ is a projective
2-design, equivalently µ̃ is a spherical 5-design on S 2 ). Combining (11) with Theorem 2.1 (k = 3:
36
324
· 8 = 25m
3 , Lean 4 t07) yields (12) and its rigidity characterization.
3! m3 75

Proposition 3.4 (Polytopal Extremals and Arithmetic-Geometric Phase Transition across
m ≥ 3).
1. Octahedron and Cube Extremals: On S 2 , the octahedron (3 axes, m = 3) saturates the
648
Welch ceiling with ∥Hoct ∥2F = 54
5 , Φ(Hoct ) = + 25 , and Φ(Moct ) = 162, while the cube (4
192
axes, m = 4) attains ∥Hcube ∥2F = 24
5 , Φ(Hcube ) = − 25 , and Φ(Mcube ) = 96. Both satisfy
the exact extremal cubic ratio
r
r
Φ(Hoct )
8
Φ(Hcube )
8
= +
,
= −
.
15
15
∥Hoct ∥3F
∥Hcube ∥3F
Along the octahedral/cubic ray (and wherever |Φ(H)| ≤

p
8/15 ∥H∥3F , as observed
q numeri-

cally on the entire unit sphere of H4 (R3 )), the stability slope sharpens to 27
5 −
q
27
12
27
144
5 −
25 = 5 − 5 = 3 (Lean 4, t04–t06).

8
( 15
)( 54
5 )=

324
2. Exact Regimes across m ≥ 3: The universal floor 25m
3 exhibits three regimes:

7


(a) Arithmetic-geometric phase transition on Gr(3, ℝ m )
Universal floor C3 = 324/25 = 12.96 (Thm. 3.3)
Exact Hodge duals m ∈ {3, 4, 5} ( < DGS = 6)
Non-equinorm gaps: m = 7 (proved), m = 8 (num.)
Exact S 2 spherical 5-designs (m = 6, 9, 10, 12, 15)

25.0
22.5

13.04

20.0

13.00

Cube (16)

17.5
15.0
12.5

Icosahedron

3

4

5

6

Schur-Welch lower bound (√ 1144/1323 < 1, Thm. 3.3)

140

Zoom: strict gap at m = 7, 8

Octahedron ( 545 , 162)

120

12.96

Pentagon ⟂ (15)

Exact cubic envelope ±√ 8/15 ‖H4 ‖3F (Prop. 3.4)
2
27
Quadratic core 1944
25 + 5 ‖H4 ‖F
2
Octahedral/cubic ray bound ( ≥ 1944
25 + 3‖H4 ‖F )

160

6

7

Dodecahedron

8

9

100

10

Icosidodec.

60

7 8 9 10 11 12 13 14 15
Ambient dimension m

Cube ( 245 , 96)

80

Welch ceiling ‖H4 ‖2F ≤ 545

Octahedron (27)

Cubic functional Φ(M4 ) = 729μ ⊗3 [det4 ]

U∈Gr(3, ℝ )

Scaled minimum m 3 min m ‖u1 ∧ u2 ∧ u3 ‖44

27.5

(b) Unconditional Schur-Welch stability funnel on S 2

4-designs (0, 77.76)

0

2
4
6
8
Harmonic deviation ‖H4 ‖2F on 4 (ℝ 3 )

10

Figure 1: (a) Arithmetic-geometric phase transition of m3 minU ∈Gr(3,Rm ) ∥u1 ∧ u2 ∧ u3 ∥44 : exact
Hodge duals at m ∈ {3, 4, 5}, exact spherical 5-design saturation at m ∈ {6, 9, 10, 12, 15},
and strict non-equinorm gaps at the design-obstructed dimensions m ∈ {7, 8} (inset). (b)
Unconditional Schur–Welch stability funnel for Φ(M4 ) on H4 (R3 ), bounded by the Welch ceiling
∥H4 ∥2F ≤ 54
5 and compared against the exact octahedron and cube rays.
 Exact
Hodge-dual regime (m ∈ {3, 4, 5}, below the Delsarte–Goethals–Seidel bound

4
1
2 = 6 [4]): By Corollary 2.2, minGr(3,R3 ) = 1 (octahedron), minGr(3,R4 ) = 4 (cube,
3
dual to Gr(1, 4)), and minGr(3,R5 ) = 25 (orthogonal complement of the regular pentagon
in Gr(2, 5)).
√
 Exact spherical 5-design saturation: Attained over Q( 5) by the icosahedron (m = 6,
3
81
12
50 ), dodecahedron (m = 10, 6250 ), and icosidodecahedron (m = 15, 3125 ), as well as
2
all (a, b) ∈ Z≥0 \ {(0, 0)} giving m = 6a + 10b (by block-orthogonal superposition of
4
rotated frames) and the 18-point antipodal spherical 5-design at m = 9 ( 225
[9, 7]).
 Unconditional parity obstruction at m = 7 and numerical gap at m = 8: For m = 7,
324
we prove strict inequality minGr(3,R7 ) ∥u1 ∧ u2 ∧ u3 ∥44 > 25·7
3 unconditionally (including
frames with repeated/collinear rows) via Reznick’s Naimark complementation [9]: if
normalized rows v1 , . . . , v7 ∈ S 2 formed a projective 2-design, then for every
traceless
2
1
2 P
3
T
2
symmetric M ∈ Sym0 (R ) (dim = 5), the Ai = vi vi − 3 I3 (∥Ai ∥F = 3 ,
Ai = 0)
P
2
would satisfy 17 7i=1 ⟨Ai , M ⟩2F = Eσ [(xT M x)2 ] = 15
∥M ∥2F (using Eσ [xa xb xc xd ] =
P7
1
14
7 2
i=1 Ai ⊗ Ai = 15 I5 = 5 · 3 I5 , so
15 (δab δcd + δac δbd + δad δbc ) and Tr M = 0). Hence
the scaled Gram matrix Gij = 32 ⟨Ai , Aj ⟩F has rank 5 and satisfies Gii = 1, G1 = 0,
and G2 = 75 G. Then P := I7 − 75 G − 17 J7 would be a rank-1 orthogonal projection with
√
P
Pii = 17 and P 1 = 0, so P = wwT with wi ∈ {±1/ 7} and 7i=1 wi = 0—impossible
since a sum of seven odd integers cannot vanish (Lean 4, t38). At m = 8, Hardin–
Sloane [7] report no 16-point antipodal spherical 5-design on S 2 , and our high-precision
BFGS minimization (Table 1) reveals non-equinorm symmetry breaking at both m = 7
and m = 8, with row-norm spreads 1.02 × 10−2 (m = 7, gap +0.0132) and 3.41 × 10−2
(m = 8, gap +0.0731).

8


Table 1: Exact and numerical landscape of minU ∈Gr(3,Rm ) ∥u1 ∧ u2 ∧ u3 ∥44 vs. the universal floor
C3 /m3 = 324/(25m3 ) (Theorem 3.3 and Proposition 3.4).
m Regime

min ∥u1 ∧ u2 ∧ u3 ∥44

Floor 324/(25m3 )

m3 min

Minimizer

3 Hodge (< 6) 1 (exact)
12/25 = 0.480000
27.000000 Octahedron (Gr(0, 3))
4 Hodge (< 6) 1/4 = 0.250000 (exact)
81/400 = 0.202500
16.000000 Cube (Gr(1, 4) dual)
5 Hodge (< 6) 3/25 = 0.120000 (exact)
324/3125 = 0.103680 15.000000 Pentagon⊥ (Gr(2,
√ 5) dual)
6 5-design
3/50 = 0.060000 (exact)
3/50 = 0.060000
12.960000 Icosahedron (Q( 5))
7 Proved obstr. 0.037823 (num.)
324/8575 ≈ 0.037784 12.973239 Non-equinorm (+0.0132)
8 Num. obstr. 0.025455 (num.)
81/3200 ≈ 0.025313 13.033063 Non-equinorm (+0.0731)
9 5-design
4/225 ≈ 0.017778 (exact)
4/225 ≈ 0.017778
12.960000 18-pt S 2 5-design √
10 5-design
81/6250 = 0.012960 (exact) 81/6250 = 0.012960 12.960000 Dodecahedron (Q( 5))√
15 5-design
12/3125 = 0.003840 (exact) 12/3125 = 0.003840 12.960000 Icosidodecahedron (Q( 5))

4

Universal Constants Ck , D4 Saturation, and Divergent Θ(k 2 )
Ceilings on Λk (O(m))

Define the universal spherical 4-design constant in exterior degree k ≥ 1 by substituting Ek from
Lemma 3.1 into Theorem 2.1:
Ck :=

k 2k
k k (k + 2)!
Ek =
.
k!
2 (k + 2)k

(15)


Summing (2) over all m
k orthonormal k-column blocks of an orthogonal matrix Q ∈ O(m)
4
relates the Grassmannian
constant

 CCk directly
Qk−1 to jthe entrywise ℓ norm of the k-th exterior
m
Ck m
k
k
power Λ (Q) ∈ O( k ) via mk k = k! j=0 (1 − m ).
Theorem 4.1 (Universal Design Constants, D4 Saturation, and Divergent Θ(k 2 ) Barrier).
1. Divergent Quadratic Scaling: For every k ≥ 1,
Ck
(k + 1)(k + 2)
(k + 1)(k + 2)
=
,
>
k
k!
2 e2
2 (1 + 2/k)

Ck
1
=
≈ 0.067668.
2
k→∞ k! k
2e2
lim

(16)

In particular, the spherical 4-design ℓ4 value on Λk (O(m)) grows strictly with k and diverges
as Θ(k 2 ) as k → ∞ (Table 2).
2. Exact D4 24-Cell Saturation at k = 4, m = 12: Let UD4 ∈ Gr(4, R12 ) be the rational equinorm tight frame formed by scaling
√ the 12 antipodal axes of the D4 root system {(±1, ±1, 0, 0) and permutations} by 1/ 6. Then the 24 antipodal normalized rows
3
{±ri /∥ri ∥}12
i=1 of UD4 form an exact antipodal spherical 5-design on S (above the tight
5
DGS lower bound 2 = 10 [1]) satisfying
∥u1 ∧ u2 ∧ u3 ∧ u4 ∥44 =

5760
5
C4
=
=
,
68
1458
124

Eµ⊗4 [det4 ] =
D4

5
= E4 ,
192

3
375
225
strictly beating the 4-cross-polytope ( 32
= 18
5 E4 ), 4-simplex ( 8192 = 128 E4 ), and 4-cube
33
( 1024
= 99
80 E4 ).

Proof. For Part (1), (15) yields Ck /k! = (k+1)(k+2)
. Since (1 + 2/k)k increases strictly to e2 as
2(1+2/k)k
k → ∞, we obtain both (1 + 2/k)k < e2 and the exact asymptotic limit 2e12 . Moreover, the
successive ratio simplifies identically for every k ≥ 1 (using (k + 1)(k + 2) − k(k + 3) = 2, Lean 4
t37):


k
Ck+1 /(k + 1)!
k+3
(1 + 2/k)k
(k + 1)(k + 2) k
2
=
·
=
= 1+
> 1,
Ck /k!
k + 1 (1 + 2/(k + 1))k+1
k(k + 3)
k(k + 3)
9


Table 2: Universal Haar moments Ek , Grassmannian 4-design constants Ck , asymptotic Λk (O(m))
non-Hadamard
barriers Ck /k!, quadratic stability ratios c2 (k)/Ek , and DGS cardinality floors

k+1
.
2
k

k

Ek = Eσ [det4 ]

(k+2)!
Ck = k2(k+2)
k

Ck /k! (exact)

Ck /k! (dec.)

c2 (k)/Ek

1
2
3
4
5
6

1
3/8
8/75
5/192
1728/300125
175/147456

1
3
324/25
640/9
1125000/2401
229635/64

1
3/2
54/25
80/27
9375/2401
5103/1024

1.000000
1.500000
2.160000
2.962963
3.904623
4.983398

—
1/6
5/72
3/80
7/300
1/63

k+1
2


DGS
1
3
6

10 (D4 at 12)
15
21

proving strict monotonicity for all k ≥ 1. P
For Part (2), each coordinate appears with weight ±1
2
1
T
T
2
in exactly 6 of the 12 root axes vi , giving 12
i=1 vi vi = 6I4 , so UD4 UD4 = I4 with ∥ri ∥ = 6 = 3 .
P12
Direct exact integer summation over all 12 axes yields i=1 vi,a vi,b vi,c vi,d = 2(δab δcd + δac δbd +
1
δad δbc ), matching the Haar fourth moment 12 · 22 · 24
(δab δcd + . . . ) identically; summing the

12
fourth powers of all 4 = 495 integer 4 × 4 minors gives 5760, hence ∥u1 ∧ u2 ∧ u3 ∧ u4 ∥44 =
5
(Layer 1 Check C08 and Lean 4 t15).
5760/68 = 1458
= 640/9
124
Corollary 4.2 (Unconditional Λ3 (O(m)) Non-Hadamard Floor and O(20) Separation). For
every m ≥ 3 and every orthogonal matrix Q ∈ O(m),


54
1
2
54
3
m→∞
3
4
∥Λ (Q)∥4 ≥
1−
1−
−−−−−→
= 2.16 >
> 1.
(17)
25
m
m
25
2
In particular, at m = 6 every Q ∈ O(6) satisfies ∥Λ3 (Q)∥44 ≥ 65 > 1, strictly separating the
3 (O(6)) ⊂ O(20) from every real 20 × 20 Hadamard matrix
15-dimensional
Lie subgroup Λ√
√
H20 / 20 (which satisfies ∥H20 / 20∥44 = 1).

3
Proof. Each of the m
3 columns of Λ (Q) consists of the Plücker coordinates of a 3-column
m
orthonormal
block US ∈ Gr(3, R ). Applying Theorem 3.3 to every block and summing over all

m
blocks
yields
3


 
X
54
1
2
m 324
3
4
4
∥Λ (Q)∥4 =
∥US ∥4 ≥
=
1−
1−
.
25
m
m
3 25m3
|S|=3

5 4
6
At m = 6, 54
25 · 6 · 6 = 5 > 1 (Lean 4, t16–t17).

5

Higher-Exterior Weighing Laws and Coupled Trace Identity

Recall that a real weighing matrix W (N, w) is an N × N matrix with entries in {−1, 0, +1}
satisfying W W T = wIN [6]. Remarkably, higher exterior powers of both real Hadamard matrices
and Grover reflections generate exact infinite hierarchies of weighing matrices with closed-form
ℓ4 and ℓ1 norms.
Theorem 5.1 (Hadamard Λ3 Weighing Law). For every real Hadamard matrix Hm ∈ {±1}m×m
(4 | m), every 3 × 3 minor of Hm lies in {−4, 0, +4}. Consequently, the third exterior power is
an exact scaled weighing matrix:
3

Λ


H
√m
m


4
=
W
m3/2

 

m
m3
,
,
3
16

Λ
10

3


H
√m
m

 4

8
=
3
4


1
1−
m


2
1−
.
m

(18)


(b) Λ3 (O(m)) universal floor vs. Hadamard & Grover

(a) Divergent Θ(k 2 ) non-Hadamard barrier on Λk (O(m))

Spherical 4-design ceiling Ck /k!

10

5
m = 9 : 1148
243 ≈ 4.72

k = 10 : 10.66

Exterior ℓ 4 norm ‖Λ3 (Q)‖44

Unconstrained O(N) Hadamard floor = 1
k + 2)
Asymptotic parabola (k + 1)(
∼ Θ(k 2 )
2e 2
Exact design ceiling Ck /k! (Thm. 4.1)

8
6
4

k = 3 : 54
25 = 2.16
k = 2 : 32

2

4

( ∼ m 3 /6 → ∞)

Hadamard Λ3 (Hm /√ m ) = 83 (1 − m1 )(1 − m2 ) (Thm. 5.1)
Grover Λ3 (Gm ) ∼ m 3 /6 (Thm. 5.2; m = 6, 8 weighing)

3

8/3 ≈ 2.67
54/25 = 2.16

2
1

k = 4 : 80
27 ≈ 2.96 (D4 )

Unconstrained Hadamard floor = 1
1
2
Universal floor 54
25 (1 − m )(1 − m ) → 2.16 (Cor. 4.2)

m = 6: floor 65 > 1

(H20 /√ 20 ∉ Λ3 (O(6)))

1

2

3

4
5
6
7
Exterior power degree k

8

9

10

2.5

5.0

7.5

10.0 12.5 15.0 17.5 20.0
Orthogonal matrix dimension m

22.5

2

k
Figure 2: (a) Divergent quadratic scaling of the spherical 4-design ℓ4 ceiling Ck /k! ∼ 2e
2
k
3
on Λ (O(m)) for k = 1, . . . , 10 (Theorem 4.1). (b) Comparison on Λ (O(m)) between the
1
2
unconditional floor 54
25 (1 − m )(1 − m ) → 2.16 (Corollary 4.2), the exact Hadamard family
√
8
1
2
3
Λ (Hm / m) = 3 (1 − m )(1 − m ) (Theorem 5.1), and the Grover family Λ3 (Gm ) (Theorem 5.2).

Thus every Hadamard matrix exceeds the unconditional Λ3 (O(m)) design floor (17) by the exact
8/3
universal factor 54/25
= 100
81 ≈ 1.234568 for all 4 | m.
Proof. Let M ∈ {±1}3×3 be any 3 × 3 submatrix of Hm . Negating rows and columns as needed
preserves | det M | and normalizes the
 1 1first
 row and first column of M to +1. Subtracting the
1
first row from rows 2 and 3 yields 0 a b with a, b, c, d ∈ {0, −2}, whose determinant ad − bc
0 c d

belongs strictly to {−4, 0, +4} (also verified exhaustively over all 29 = 512
sign matrices
P binary 3/2
√
3
in
4, t23). Since Λ (Hm / m) is orthogonal, every row r satisfies c (drc /m )2 = 1, i.e.,
P Lean
2
3
2
3
c drc = m . Because each drc ∈ {0, 16}, every row and column contains exactly w = m /16
√
3
m
44
nonzero entries, all equal to ±4/m3/2 , proving (18) and giving ∥Λ3 (Hm / m)∥44 = m
3 · 16 · m6 =
8
1
2
3 (1 − m )(1 − m ) (Lean 4, t24–t27).
Theorem 5.2 (All-k Grover Exterior Norm Law and Twin Weighing Families). Let Gm =
2
Im − m
Jm ∈ O(m) be the m-dimensional Grover reflection (Jm = 11T ). For all integers
1 ≤ k ≤ m, every entry of Λk (Gm ) indexed by k-subsets R, C ⊂ {1, . . . , m} satisfies

1 − 2k

m , |R ∩ C| = k (1 diagonal entry per row),


2
Λk (Gm )R,C =
|R ∩ C| = k − 1 (k(m − k) entries per row),
m,



0,
|R ∩ C| ≤ k − 2.
Consequently,
#
 "
4
m
2k
16
k(m
−
k)
+
,
∥Λk (Gm )∥44 =
1−
k
m
m4
 

m
2k
2k(m − k)
∥Λk (Gm )∥1 =
1−
+
,
k
m
m

(19)

and for every k ≥ 1 the Grover reflection generates two exact infinite weighing-matrix families:
 


1
2k
1
2k + 2
k
2
k
2
Λ (G2k ) = W
, k ,
Λ (G2k+2 ) =
W
, (k + 1) .
(20)
k
k
k
k+1
11


(a) Exact D4 24-cell saturation on Gr(4, 12) (k = 4)

3.5

18 = 3.600
5

3.0
2.5
2.0

225 ≈ 1.758
128

1.5

99 = 1.2375
80

1.0

1

(exact!)

W(56, 16)/4

101
W(15, 9)/3

W(70, 16)/4

100

0.5
0.0

Self-dual Λk (G2k ) = 1k W(C(2k, k), k 2 ): ‖ ⋅ ‖44 = C(2k, k)/k 2
Shifted Λk (G2k + 2 ) = k +1 1 W(C(2k + 2, k), (k + 1)2 )

102
Exterior ℓ 4 norm ‖Λk (Gm )‖44 (log scale)

Normalized S 3 volume moment μ [det4 ]/E4

4.0

(b) Twin Grover exterior weighing-matrix families (Thm. 5.2)

5 (Thm. 4.1)
Spherical 4-design floor E4 = 192

4-Cross
(m = 4)

4-Simplex
(m = 5)

4-Cube
(m = 8)

W(6, 4)/2

1

D4 24-Cell
(m = 12)

2

W(20, 9)/3

3
4
Exterior power degree k

5

6

Figure 3: (a) Exact S 3 (k = 4) normalized determinant moments Eµ [det4 ]/E4 : the D4 24-cell
(m = 12) achieves exact saturation (1.000), strictly below the 4-cross-polytope (3.600), 4-simplex
(1.758), and 4-cube (1.238) (Theorem 4.1). (b) Exact ℓ4 norms of the twin infinite Grover
weighing-matrix families Λk (G2k ) and Λk (G2k+2 ) for k = 1, . . . , 6 (Theorem 5.2).
2
Proof. For |R ∩ C| = k (R = C), the matrix determinant lemma gives det(Ik − m
1k 1Tk ) = 1 − 2k
m.
For |R ∩ C| = k − 1, permuting rows and columns so the shared k − 1 indices come first leaves
2
2 T
(Gm )R,C = diag(Ik−1 , 0) − m
1k 1Tk ; subtracting the last row − m
1k from each of the first k − 1
2
rows produces a lower-triangular block matrix with diagonal (1, . . . , 1, − m
), whose determinant
2
has magnitude m . For |R ∩ C| ≤ k − 2, at least two rows belong to R \ C and are identical copies
2 T
of − m
1k , so det((Gm )R,C ) = 0. Counting 1 subset with |R ∩ C| = k and k(m − k) subsets with
|R ∩ C| = k − 1 yields (19). At m = 2k, the diagonal entry 1 − 2k
m = 0 vanishes identically and all
2k
1
| = k+1
k 2 nonzero entries per row equal ± k1 ; at m = 2k + 2, the diagonal magnitude |1 − 2k+2
2
1
matches the off-diagonal magnitude 2k+2
= k+1
, yielding 1 + k(k + 2) = (k + 1)2 nonzero entries
of equal magnitude per row (Lean 4, t28–t32).

Finally, we record a universal matrix-trace identity expressing ∥Λ2 (Q)∥44 directly in terms
of entrywise Hadamard powers Q◦p ([Q◦p ]ij = Qpij ) for arbitrary m × m matrices Q, unifying
row-column duality and yielding one-line evaluations for Hadamard and Grover families.
Theorem 5.3 (Coupled Exterior-Square Trace Identity). For every real (not necessarily orthogonal) matrix Q ∈ Rm×m ,
2

2
(21)
2 ∥Λ2 (Q)∥44 = ∥Q∥44 − 4 Tr (Q◦3 QT )2 + 3 Q◦2 (Q◦2 )T F .
Proof. Expanding the three terms on the right-hand side over all index quadruples (i1 , i2 , j1 , j2 ) ∈
{1, . . . , m}4 gives
RHS =

m
X


Q4i1 j1 Q4i2 j2 − 4 Q3i1 j1 Qi2 j1 Q3i2 j2 Qi1 j2 + 3 Q2i1 j1 Q2i2 j1 Q2i1 j2 Q2i2 j2 .

i1 ,i2 ,j1 ,j2 =1

Whenever i1 = i2 or j1 = j2 , all three monomials coincide identically, so their sum vanishes by the
exact coefficient cancellation 1−4+3 = 0 (Lean 4, t33). For the non-degenerate quadruples (i1 =
̸
i2 and j1 ̸= j2 ), group
the
four
ordered
permutations
{(i
,
i
),
(i
,
i
)}
×
{(j
,
j
),
(j
,
j
)}
of
each
1 2
2 1
1 2
2 1

2×2 submatrix ac db : the three terms contribute respectively 2(a4 d4 +b4 c4 ), −8(a3 bcd3 +ab3 c3 d),
and +12a2 b2 c2 d2 , whose sum equals 2(ad − bc)4 identically (Lean 4, t34–t35). Summing over
2
all m
unordered 2 × 2 minors establishes (21).
2
12


Remark 5.4 (Instant One-Line Hadamard Application). For any scaled Hadamard matrix
√
1
1
1
Q = Hm / m, we have Q◦3 = m
Q (so Q◦3 QT = m
Im and Tr((Q◦3 QT )2 ) = m
), ∥Q∥44 = 1, and
√
1
T
T
2
◦2
◦2
◦2
◦2
Q (Q ) = m Jm (so ∥Q (Q ) ∥F = 1). Theorem 5.3 immediately gives 2∥Λ2 (Hm / m)∥44 =
√
4
2
4
1− m
+3=4− m
, i.e., ∥Λ2 (Hm / m)∥44 = 2 − m
(Lean 4, t36).

6

Five-Layer Formal and Computational Verification

All finite algebraic, rational, polynomial, and combinatorial certificates in this paper are independently audited across five verification layers in the accompanying open-source repository
(while the analytic manifold, Beta-distribution, and SO(3)-Schur arguments are proved in full in
Sections 2–4):
1. Layer 1 (verify grassmannian 4designs exterior.py): AST-audited
zero-float, zero√
complex, zero-ast.Div exact arithmetic verifier over Q and Q( 5) passing 16/16 checks
(C01–C16) and generating a SHA-256 MANIFEST.json.
2. Layer 2 (lean/GrassmannianSphericalDesigns.lean): Standalone zero-import constructive Lean 4.36.0 formalization compiling under -DwarningAsError=true with 38/38
theorems (t01–t38), zero sorryAx, and zero Classical.choice (audited via #print
axioms on all 38 theorems).
3. Layer 3 (tests/test adversarial.py): Adversarial pytest suite testing John–Barthe
SL(k, R) whitening convergence, Hodge duality, random Grassmannians Gr(3, Rm ) and
isotropic S 2 ensembles, D4 24-cell saturation, Hadamard and Grover exterior laws, random
coupled trace identities, every entry of Tables 1 and 2, and Lean source integrity.
4. Layer 4 (scripts/generate figures.py): Reproducible generation of Figures 1–3 at
300 DPI.
5. Layer 5 (paper/main.tex): Self-contained LaTeX compilation with zero overfull boxes
and zero warnings.

7

Open Problems

We close with three concrete open problems motivated by our framework:
Open Problem 7.1 (Global Extremality of Spherical 4-Designs on S k−1 for k ≥ 4). By
Theorem 2.1 and Lemma 3.1, every spherical 4-design on S k−1 is a strict local minimizer of
Eµ⊗k [det4 ] in Piso (S k−1 ) with exact positive quadratic curvature 2k2k+2
E , and Theorem 4.1
(k+1) k
4
verifies D4 24-cell saturation at k = 4, m = 12. Does Eµ⊗k [det(x1 , . . . , xk ) ] ≥ Ek hold globally for
all µ ∈ Piso (S k−1 ) at k = 4 (and all k ≥ 4), proving unconditional minGr(k,Rm ) ∥u1 ∧ · · · ∧ uk ∥44 ≥
Q
j
Ck /mk and ∥Λk (Q)∥44 ≥ Ck!k k−1
j=0 (1 − m )?
Open Problem 7.2 (Exact Non-Equinorm Minimizers of Gr(3, R7 ) and Gr(3, R8 )). At m = 7
(proved unconditionally above via Naimark parity) and m = 8 (where no 16-point antipodal
spherical 5-design is known on S 2 [7]), numerical minimization breaks equal-norm symmetry
and converges to m3 min ≈ 12.973239 (m = 7) and 13.033063 (m = 8), strictly above C3 =
12.96. Supply a self-contained proof ruling out 8-line projective 2-designs in R3 (including
weighted/repeated lines), determine exact algebraic coordinates and closed-form ℓ4 minima for
Gr(3, R7 ) and Gr(3, R8 ), and classify the symmetry group of their John–Barthe whitened images
µ̂.

13


p
3 ) and Tight Λ3 (O(m))
Open Problem 7.3 (Sharp Global Cubic Constant 8/15 on H4 (Rp
Realizability). Prove analytically that max∥H∥F =1,H∈H4 (R3 ) |Φ(H)| = 8/15 (attained by the
1
octahedral and cubic Oh -invariants), sharpening the unconditional stability slope in (11) to 243
2
(Φ(M4 ) ≥ 1944
25 + 3∥H
 4 ∥F ). Independently, does there exist an orthogonal matrix Q ∈ O(m) (for
m
m ≥ 6) whose 3 three-column subspaces simultaneously approximate spherical 5-designs so
3
that lim inf m→∞ minQ∈O(m) ∥Λ3 (Q)∥44 = 54
25 , or is the true Λ (O(m)) asymptote strictly larger
54
than 25
due to inter-column coupling?

References
[1] Eiichi Bannai and R. M. Damerell. Tight spherical designs, I. Journal of the Mathematical
Society of Japan, 31(1):199–207, 1979.
[2] Franck Barthe. On a reverse form of the Brascamp–Lieb inequality. Inventiones Mathematicae, 134(2):335–361, 1998.
[3] Herbert Busemann. Volume in terms of concurrent cross-sections. Pacific Journal of
Mathematics, 3(1):1–12, 1953.
[4] Philippe Delsarte, Jean-Marie Goethals, and Johan J. Seidel. Spherical codes and designs.
Geometriae Dedicata, 6(3):363–388, 1977.
[5] Lluis Eriksson. Exact Plücker–Grassmannian ℓ4 and ℓ1 extremal laws, universal
Λ2 (O(m)) non-Hadamard ceilings, hierarchy inversion on Ad(SU(4)) = Λ2 (SO(6)), and
Lie-algebraic realizability barriers for two-qubit gate magic. AIRR Sovereign Preprint
ARR-2026-4BQB4HEQAX8G6RG9, 2026.
[6] Anthony V. Geramita and Jennifer Seberry. Orthogonal designs: Quadratic forms and
Hadamard matrices. Lecture Notes in Pure and Applied Mathematics, 45, 1979.
[7] Ronald H. Hardin and Neil J. A. Sloane. McLaren’s improved snub cube and other new
spherical designs in three dimensions. Discrete & Computational Geometry, 15(4):429–441,
1996.
[8] Fritz John. Extremum problems with inequalities as subsidiary conditions. Studies and
Essays Presented to R. Courant on his 60th Birthday, pages 187–204, 1948.
[9] Bruce Reznick. Some constructions of spherical 5-designs. Linear Algebra and its Applications, 226–228:163–196, 1995.
[10] Lloyd R. Welch. Lower bounds on the maximum cross correlation of signals. IEEE
Transactions on Information Theory, 20(3):397–399, 1974.

14
