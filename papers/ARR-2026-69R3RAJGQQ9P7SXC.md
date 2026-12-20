# The Exact 3D Cube-Octahedron Polar Transference Constant Is the Golden Ratio: Global Proof, Uniqueness, and Zero-Float Certification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-69R3RAJGQQ9P7SXC/](https://airr.science/papers/ARR-2026-69R3RAJGQQ9P7SXC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-69R3RAJGQQ9P7SXC/ARR-2026-69R3RAJGQQ9P7SXC-v1.pdf](https://airr.science/papers/ARR-2026-69R3RAJGQQ9P7SXC/ARR-2026-69R3RAJGQQ9P7SXC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-69R3RAJGQQ9P7SXC` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Metric Geometry, Discrete Geometry
- **Keywords:** Geometry of numbers, Polar transference, Berge-Martinet constant, Golden ratio, Cube-octahedron, Successive minima, Farkas duality, Zero-float certification, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202669r3rajgqq9p7sxc.v1](https://n2t.net/ark:/77985/a1arr202669r3rajgqq9p7sxc.v1)

## How to Cite

> Lluis Eriksson (2026). The Exact 3D Cube-Octahedron Polar Transference Constant Is the Golden Ratio: Global Proof, Uniqueness, and Zero-Float Certification. AIRR.SCIENCE, ARR-2026-69R3RAJGQQ9P7SXC (v1). https://airr.science/papers/ARR-2026-69R3RAJGQQ9P7SXC/

```bibtex
@article{arr_2026_69r3rajgqq9p7sxc,
  author  = {Lluis Eriksson},
  title   = {{The Exact 3D Cube-Octahedron Polar Transference Constant Is the Golden Ratio: Global Proof, Uniqueness, and Zero-Float Certification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-69R3RAJGQQ9P7SXC (v1)},
  url     = {https://airr.science/papers/ARR-2026-69R3RAJGQQ9P7SXC/},
}
```

## Abstract

For an origin-symmetric convex body K in R^d with polar dual K^o, the polar transference (or generalized Berge-Martinet) constant is ll(K):= sup_Lambda lambda_1(K, Lambda) * lambda_1(K^o, Lambda*). We prove that for the three-dimensional unit cube C_3 = [-1,1]^3 and its dual octahedron O_3 = {||x||_1 <= 1}, the exact value is the golden ratio ll(C_3) = ll(O_3) = phi = (1+sqrt(5))/2 (approx 1.618033988749895), attained if and only if Lambda is equivalent (up to positive scaling and signed coordinate permutations in O_h) to the unique extremal Golden-Ratio Lattice Lambda_phi = A_phi Z^3, with det(A_phi) = sqrt(5) - 1 = 2/phi, 12 facet-interior primal contacts on dC_3, and 12 Z/3Z-symmetric dual contacts on d(phi O_3). We also prove the 2D companion ll(C_2) = (1+sqrt(2))/2 via the Silver-Ratio lattice, completing the exact sequence ll(C_d) in {1, (1+sqrt(2))/2, (1+sqrt(5))/2} for d = 1, 2, 3, and combined with Minkowski's first theorem and Iriyeh-Shibata (2020) establish the explicit 3D bracket phi <= ll(3) <= 6^(1/3) together with the Mahler-volume exclusion threshold vol(K)*vol(K^o) > 64/phi^3 => ll(K) < phi. Our global proof is completely elementary (Minkowski's 1896 theorems and 3D index I_V in {1,2}), closing the 2 x 5 = 10 canonical 8D domains via a 9,785,529-leaf zero-float Z[sqrt(5)] dyadic proof tree independently replayed by both a standalone C11 __int128 verifier and a compiled arbitrary-precision Lean 4.36.0 Int verifier, coupled with 18 exact unscaled 9D Q(sqrt(5)) Farkas local-uniqueness certificates on ||delta||_inf <= 3/128 and 24 standalone Init-only Lean 4.36.0 core theorems (0 sorryAx, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-69R3RAJGQQ9P7SXC v1 [Mathematics] 13 Dec 2026

The Exact 3D Cube–Octahedron Polar Transference
Constant
Is the Golden Ratio: Global Proof, Uniqueness, and
Zero-Float Certification
Lluís Eriksson
Independent Researcher, Östersund, Sweden
airr.science

December 2026

Abstract
For an origin-symmetric convex body K ⊂ Rd with polar dual K ◦ = {y ∈ Rd : ⟨x, y⟩ ≤
1 ∀x ∈ K}, the polar transference (or generalized Bergé–Martinet) constant is
ll(K) := sup λ1 (K, Λ) λ1 (K ◦ , Λ∗ ),
Λ⊂Rd

where the supremum ranges over all full-rank
lattices Λ ⊂ Rd and Λ∗ denotes the dual lattice.
p
3
While the Euclidean ball value ll(B2 ) = 3/2 is classical, the exact polar transference constant
of the three-dimensional unit cube C3 = [−1, 1]3 and its dual octahedron O3 = C3◦ = {∥x∥1 ≤ 1}
has remained open.
We prove that the exact value is the golden ratio:
√
1+ 5
≈ 1.618033988749895,
ll(C3 ) = ll(O3 ) = φ =
2
and that equality holds if and only if Λ is equivalent, up to positive scaling and signed
coordinate permutations in the hyperoctahedral group Oh , to the unique extremal GoldenRatio Lattice Λφ = Aφ Z3 , where


1
−φ−1 −1
√
1
φ−2  ,
Aφ = φ−1
det(Aφ ) = 5 − 1 = 2φ−1 .
0
−φ−2 φ−1
The extremizer Λφ achieves λ1 (C3 , Λφ ) = 1 with 12 primal contacts in the strict relative
interiors of the six facets of C3 (six of which are vertices of a regular icosahedron inscribed in C3 )
and λ1 (O3 , Λ∗φ ) = φ with 12 dual contacts on ∂(φO3 ) enjoying an exact Z/3Z cyclic symmetry.
√
We also give a complete self-contained proof of the 2D companion ll(C2 ) =√(1 + 2)/2 √
via the
Silver-Ratio lattice, completing the quadratic progression ll(Cd ) ∈ {1, (1 + 2)/2, (1 + 5)/2}
for d = 1, 2, 3. Combined with Minkowski’s first theorem and the 3D Mahler volume theorem
of Iriyeh and Shibata (2020), our result establishes the explicit universal 3D bracket
φ ≈ 1.618034 ≤ ll(3) ≤ 61/3 ≈ 1.817121,
and yields an exact Mahler-volume exclusion
√ threshold: every 3D origin-symmetric convex
body K with vol(K) vol(K ◦ ) > 64/φ3 = 64 5 − 128 ≈ 15.10835 strictly satisfies ll(K) < φ.
Our global proof of ll(C3 ) = φ is completely elementary—using only Minkowski’s 1896
first and second theorems and Minkowski’s 3D successive-minima index theorem (IV ∈ {1, 2}),
with no reliance on the 3D Mahler conjecture. The global search over the resulting 2 × 5 = 10
canonical 8D domains is closed by a 9,785,529-leaf dyadic proof tree (3.49 MB compressed)
verified in 100% zero-float arithmetic by two completely independent implementations—a

1


standalone C11 __int128 verifier and√a compiled arbitrary-precision Lean 4.36.0 Int verifier—
coupled with 18 exact unscaled 9D Q( 5) Farkas local-uniqueness certificates on ∥δ∥∞ ≤ 3/128
(given explicitly in Appendix A) and a standalone Init-only Lean 4.36.0 formalization of all 24
core structural, symmetry, multilinear/separately-concave, orbit, and local-exactness theorems
(zero sorryAx, zero native_decide).

1

Introduction and Main Results

Transference theorems in the geometry of numbers link the shortest nonzero vectors of a full-rank
lattice Λ ⊂ Rd with respect to an origin-symmetric convex body K to those of the dual lattice
Λ∗ = {y ∈ Rd : ⟨x, y⟩ ∈ Z ∀x ∈ Λ} with respect to the polar body K ◦ = {y ∈ Rd : ⟨x, y⟩ ≤ 1 ∀x ∈
K}. Let λ1 (K, Λ) ≤ λ2 (K, Λ) ≤ · · · ≤ λd (K, Λ) denote the successive minima of K with respect
to Λ,

λi (K, Λ) := inf t > 0 : dim span(tK ∩ Λ) ≥ i .
The polar transference constant (or generalized Bergé–Martinet invariant [8, 4, 6]) of K is
ll(K) := sup λ1 (K, Λ) λ1 (K ◦ , Λ∗ ),
Λ⊂Rd

(1)

and the universal d-dimensional constant over all origin-symmetric convex bodies is ll(d) :=
supK ll(K). Because λ1 (T K, T Λ) = λ1 (K, Λ) and λ1 ((T K)◦ , (T Λ)∗ ) = λ1 (K ◦ , Λ∗ ) for every
T ∈ GLd (R), the invariant ll(K) is GLd (R)-invariant and self-dual: ll(K) = ll(K ◦ ).
Mahler [8] proved the classical transference inequality λ1 (K, Λ) λd (K ◦ , Λ∗ ) ≤ d! (which immediately implies ll(K) ≤ d! since λ1 ≤ λd ), and Minkowski’s first theorem [9] applied to both
(K, Λ) and (K ◦ , Λ∗ ) ties ll(K) directly to the Mahler volume P(K) := vol(K) vol(K ◦ ) via
ll(K) ≤

4
.
P(K)1/d

(2)

Banaszczyk [2] established the landmark asymptotic bound ll(B2d ) ≤ d for Euclidean balls and
extended transference inequalities to general origin-symmetric
p convex bodies [3]. In low dimensions,
2) =
exact values
for
Euclidean
balls
are
classical:
ll(B
4/3 via the hexagonal lattice A2 , and
2
p
ll(B23 ) = 3/2 via the dual pair A3 /A∗3 [4, 6]. In dimension d = 3, related extremal latticewidth and hollow-body questions have been intensively studied [5, 1], and Iriyeh and Shibata [7]
proved Mahler’s 3D symmetric volume-product conjecture P(K) ≥ 32
3 (attained by cubes and
octahedra), which via (2) yields the universal upper bound ll(3) ≤ 61/3 ≈ 1.817121. Yet for
the canonical ℓ∞ /ℓ1 polar pair—the unit cube C3 = [−1, 1]3 and cross-polytope (octahedron)
O3 = C3◦ = {x ∈ R3 : ∥x∥1 ≤ 1}—neither the exact value of ll(C3 ) nor its extremal lattice has
previously been established.
We resolve the exact 3D cube–octahedron polar transference problem completely, including
global uniqueness and quantitative linear isolation.
Theorem 1.1 (Exact 3D Cube–Octahedron Polar Transference and Uniqueness). Let C3 = [−1, 1]3
and O3 = C3◦ = {x ∈ R3 : ∥x∥1 ≤ 1}. Then
√
1+ 5
∗
ll(C3 ) = ll(O3 ) = sup λ1 (C3 , Λ) λ1 (O3 , Λ ) = φ =
.
(3)
2
Λ⊂R3
Moreover, equality λ1 (C3 , Λ) λ1 (O3 , Λ∗ ) = φ holds if and only if Λ = s P Λφ for some scalar s > 0
and signed coordinate permutation matrix P ∈ Oh (the hyperoctahedral group of order 48), where
Λφ = Aφ Z3 is the Golden-Ratio Lattice generated by




√
2
1− 5
−2√
1
−φ−1 −1
√
1



1
φ−2  =  5 − 1 √ 2
Aφ = φ−1
(4)
3√− 5 .
2
0
−φ−2 φ−1
0
5−3
5−1
2


√
For completeness, we also give a self-contained proof and exact Q( 2) certification of the 2D
companion.
Theorem 1.2 (2D Square–Diamond Companion). For C2 = [−1, 1]2 and O2 = C2◦ , the exact
polar transference constant is
√
1+ 2
ll(C2 ) =
≈ 1.207106781186548,
(5)
2
attained by the Silver-Ratio lattice Λ√2 = A√2 Z2 with
A√ 2 =

√ !
1
1
−
2
√
,
2−1
1

√
det(A√2 ) = 4 − 2 2,
√

which achieves λ1 (C2 , Λ√2 ) = 1 (4 primal contacts) and λ1 (O2 , Λ∗√2 ) = 1+2 2 (4 dual contacts).
Together with ll(C1 ) = 1, Theorems 1.1 and 1.2 complete the exact quadratic progression
√
√
1+ 5
1+ 2
≈ 1.2071,
ll(C3 ) =
≈ 1.6180.
ll(C1 ) = 1,
ll(C2 ) =
2
2
Corollary 1.3 (Universal 3D Bracket and Mahler-Volume Exclusion). Over all origin-symmetric
convex bodies K ⊂ R3 ,
φ ≈ 1.618034 ≤ ll(3) ≤ 61/3 ≈ 1.817121,
where the lower bound follows from Theorem 1.1 and the upper bound follows from (2) and the
3
3D Mahler volume theorem P(K) ≥ 32
3 [7]. Furthermore, every origin-symmetric body K ⊂ R
satisfying
√
64
P(K) = vol(K) vol(K ◦ ) > 3 = 64 5 − 128 ≈ 15.108350
φ
strictly satisfies ll(K) < φ. In particular, ll(C3 ) = φ strictly exceeds ll(B23 ) =
the classical A3 /A∗3 rhombic dodecahedron value 3/2 = 1.5.

p

3/2 ≈ 1.2247 and

Proof Architecture
Our proof of Theorem 1.1 proceeds through five elementary, machine-verifiable stages:
√
1. Exact Algebraic Lower Bound (Section 2): Over Q( 5), the infinite-domain bounds
−1 < 2 and φ∥A ∥
3
3
∥A−1
φ max = φ < 2 reduce Z \ {0} to {−1, 0, 1} \ {0}, certifying
φ ∥∞ = 3φ
∗
λ1 (C3 , Λφ ) = 1 and λ1 (O3 , Λφ ) = φ.
2. Elementary Reduction to 10 Compact 8D Domains (Section 3): Using only
Minkowski’s 1896 first and second theorems and a 10-line proof of Minkowski’s 3D successiveminima index theorem (IV ∈ {1, 2}), every candidate lattice with λ1 (C3 , Λ) = 1 and
λ1 (O3 , Λ∗ ) ≥ φ is reduced to one of 2 × B3 = 10 canonical compact 8D dyadic boxes
(mode ∈ {1, 2}, Bell-number pattern pat ∈ {0, 1, 2, 3, 4}), with explicit generating matrices
for all residual Oh × {±1}3 sign/order normalizations.
√
3. Exact 18-Face Unscaled 9D Q( 5) Farkas Local Uniqueness (Section 4): On the
3
unscaled 9D perturbation cube M = Aφ + δ with ∥δ∥∞ ≤ r0 = 128
, where λ1 (C3 , M Z3 ) ≥
1 and λ1 (O3 , M −T Z3 ) ≥ φ hold simultaneously without
rescaling, we certify strict sign
√
17527 5
preservation of det(Aφ + δ) (exact lower bound 16384 − 1373329
1048576 ≈ 1.082355 > 0) and all
18 active dual cofactors, and construct 18 exact rational Farkas certificates (denominator
1024, printed in full in Appendix A) proving δ = 0 is the unique feasible point (min margin
3
+0.121012 > 0, rmax = 0.026617 > 0.023438 = 128
).
3


√
4. Zero-Float Z[ 5] Branch-and-Bound Certification (Section 5): All 10 root boxes
are covered by exact dyadic bisection trees totaling 9,785,529 leaves (3.49 MB compressed),
where every leaf is certified without a single floating-point operation via multilinear and
3
separately-concave corner evaluation and exact pullback ∥P −1 BU −1 − Aφ ∥∞ < 128
into one
of the 48 canonical Oh × GL3 (Z) copies of Aφ .
5. Dual Independent Replay and Lean 4.36.0 Formalization (Section 6): All 24
core structural, symmetry, multilinear/separately-concave, orbit, and 18-face 9D Farkas
theorems are formally verified in standalone Init-only Lean 4.36.0 (zero sorryAx, zero
native_decide). Moreover, all 9,785,529 leaves across all 10 trees are independently replayed
both by a standalone C11 __int128 verifier and by a compiled arbitrary-precision Lean 4
Int executable (lean/VerifyCerts.lean), alongside a pure-Python int Mode-2 replayer
and an adversarial pytest suite.

2

The Golden-Ratio Lattice and Exact Lower Bounds (d = 2, 3)
√

√

√

−2 = 2 − φ = 3− 5 . All entries of A ,
Let φ = 1+2 5 , so φ2 = φ + 1, φ−1 = φ − 1 = 5−1
φ
2 , and φ
2
√
its cofactor matrix cof(Aφ ), and its inverse A−1
lie
in
Q(
5).
φ
√
Lemma 2.1 (Exact Algebraic Structure of Aφ ). For Aφ in (4), we have det(Aφ ) = 5 − 1 =
2φ−1 > 0, and the scaled inverse and dual basis matrices are

2φ−1 2φ−1 2φ−1


−1
1
−φ
2Aφ = −φ−1
√ ,
−2
−1
−φ
φ
5


2φ−1 −φ−1 −φ−2
 −1

1
φ√−1  .
= 2φ
−1
2φ
−φ
5




2A−T
φ



(6)

√
√
Proof.
Direct multiplication over
Z[ 5] verifies (2Aφ )·cof(2Aφ )T = 8( 5−1)I3 , whence det(Aφ ) =
√
√
T
5 − 1 and A−1
φ = cof(Aφ ) /( 5 − 1) equals (6). Both identities are kernel-verified in Lean 4.36.0
0 0 1

(det_twoAphi_exact, adjugate_twoAphi_exact). Furthermore, letting R = 1 0 0 ∈ Oh be
010
the cyclic coordinate
shift
(x
,
x
,
x
)
→
7
(x
,
x
,
x
),
direct
multiplication
confirms
RAφ = Aφ UR
1
2
3
3
1
2


1 0

0

with UR = 0 −1 −1 ∈ SL3 (Z) (R3 = UR3 = I3 ), proving that Λφ and Λ∗φ are strictly invariant
1 1 0
under the cyclic group Z/3Z ∼
= ⟨R⟩ ⊂ Oh .

Proposition 2.2 (Exact 3D Lower Bound ll(C3 ) ≥ φ). The Golden-Ratio lattice Λφ = Aφ Z3
satisfies λ1 (C3 , Λφ ) = 1 (with exactly 12 shortest vectors, i.e., 6 antipodal pairs) and λ1 (O3 , Λ∗φ ) =
φ (with exactly 12 shortest dual vectors, i.e., 6 antipodal pairs). Consequently, ll(C3 ) ≥ φ.
Proof. We first reduce Z3 \ {0} to the finite cube {−1, 0, 1}3 \ {0} via exact operator-norm bounds.
Primal infinite-domain reduction. If z ∈ Z3 satisfies ∥Aφ z∥∞ < 1, then for every i ∈ {1, 2, 3},
|zi | = (A−1
φ (Aφ z))i ≤

3
X

−1
|(A−1
φ )i,j | · ∥Aφ z∥∞ < ∥Aφ ∥∞ .

j=1

From (6), the three row ℓ1 -norms of A−1
φ are
√

Row 1 : φ−1 + φ−1 + φ−1 = 3φ−1 = 3 25−3 ≈ 1.8541 < 2,
Row 2 :
Row 3 :

1
2
1
2

φ−1 + 1 + φ = φ ≈ 1.6180 < 2,
√
√ 
φ−2 + φ−1 + 5 = 1+2 5 = φ ≈ 1.6180 < 2,


√
since (3 5)2 = 45 < 49 = 72 and 5 < 9. Because zi ∈ Z, we conclude |zi | ≤ 1, so z ∈
{−1, 0, 1}3 \ {0}.
4


√
Table 1: Exact Q( 5) coordinates of all 6 antipodal primal contact pairs (∥Aφ z∥∞ = 1) and all 6
antipodal dual contact pairs (∥A−T
φ w∥1 = φ) of the Golden-Ratio lattice Λφ . Both contact sets
partition into two Z/3Z-cyclic orbits; the first primal orbit ±(1, φ−1 , 0) consists of 6 vertices of a
regular icosahedron inscribed in C3 , and all 12 primal contacts lie in the strict relative interiors of
the six facets of C3 (two per facet).
Aφ z ∈ ∂C3 (∥ · ∥∞ = 1)

Dual w ∈ Z3

(1, 0, 0)
(1, 0, 1)
(1, −1, 1)

(1, φ−1 , 0)
(0, 1, φ−1 )
(φ−1 , 0, 1)

(0, 0, 1)
(1, 1, 0)
(1, −1, −1)

A−T
φ w ∈ ∂(φO3 ) (∥ · ∥1 = φ)
√
1
−2
, φ−1 , 5)
2 (−φ √
1
−1
−φ−2 )
2 (φ
√ , 5,
1
−2
, φ−1 )
2 ( 5, −φ

(0, 0, 1)
(0, 1, 0)
(0, 1, −1)

(−1, φ−2 , φ−1 )
(−φ−1 , 1, −φ−2 )
(φ−2 , φ−1 , −1)

(0, 1, 0)
(0, 1, 1)
(1, 0, −1)

1
−1
, 1, −φ)
2 (−φ
1
(−1,
φ,
φ−1 )
2
1
−1
, −1)
2 (φ, φ

(b) Dual Λφ* on ∂(φO3) (12 contacts)

(a) Primal Λφ on ∂C3 (12 contacts)

a3

1

1
y3

x3

0

a2
a1

0

−1

−1

−1

−1
x2

−1

0

0
1

1

x1

y2

12 primal contacts (‖v‖∞ = 1)

0

0

1

1

12 dual contacts (‖u‖1 = φ)

−1
y1

(c) Exact ll(Cd) progression
Exact polar transference constant ll(K)

Primal z ∈ Z3

1.8

Cube ll(Cd) (exact)
Euclidean ball ll(B2d)
A3/A3* rhombic dodecahedron (1.5)
φ = 1 +2√ 5 ≈ 1.6180

1.6

1.5

1.4
1 + √2
2

≈ 1.2071

1.2
1.0

√ 3/2 ≈ 1.2247
1
d=1

d=2

d=3

Figure 1: Geometry of the unique extremal Golden-Ratio lattice Λφ . (a) Primal lattice Λφ with
basis a1 , a2 , a3 and all 12 primal contacts on ∂C3 . (b) Dual lattice Λ∗φ with all 12 dual contacts
√
√
on ∂(φO3 ). (c) Exact dimension progression ll(Cd ) ∈ {1, (1 + 2)/2, (1 + 5)/2} for d = 1, 2, 3
compared against Euclidean balls ll(B2d ) and the A3 /A∗3 rhombic dodecahedron (1.5).
Dual infinite-domain reduction. If w ∈ Z3 satisfies ∥A−T
φ w∥1 < φ, then for every i ∈ {1, 2, 3},
−T
|wi | = ⟨Aφ ei , A−T
φ w⟩ ≤ ∥Aφ ei ∥∞ ∥Aφ w∥1 < 1 · φ = φ < 2,

since every entry of Aφ has absolute value at most 1. Thus w ∈ {−1, 0, 1}3 \ {0}.
Exhaustive finite check.
Evaluating ∥Aφ z∥∞ and ∥A−T
φ w∥1 over all 13 antipodal
√
3
pairs in {−1, 0, 1} \ {0} in exact Q( 5) arithmetic (kernel-verified in Lean 4.36.0 as
golden_3d_lower_bound) yields ∥Aφ z∥∞ ≥ 1 and ∥A−T
φ w∥1 ≥ φ for every nonzero integer vector,
with equality at precisely the six primal pairs and six dual pairs listed in Table 1. By the Z/3Z
invariance RAφ = Aφ UR proved in Lemma 2.1, both contact sets decompose into two cyclic orbits
of size 3. In particular, the first primal orbit ±(1, φ−1 , 0), ±(0, 1, φ−1 ), ±(φ−1 , 0, 1) is a subset of
the 12 vertices ±(1, ±φ−1 , 0), ±(0, 1, ±φ−1 ), ±(±φ−1 , 0, 1) of a regular icosahedron inscribed in C3
(every adjacent pair lies at squared Euclidean distance 1+(1−φ−1 )2 +φ−2 = 4φ−2 = (2φ−1 )2 ).
Proof of Theorem 1.2. Lower bound. For A√
√

√ !
√
1
1
−
2
√
, we have det(A√2 ) = 4−2 2
2−1
1

2 =

!

√
√
1√
2−1
2√
1+ 2
1√
√ =
and A−1
,
whose
two
row
ℓ
-norms
both
equal
=
< 2.
1
2
2
4−2 2 1 − 2
4−2 2
1
√
√
Likewise 1+2 2 ∥A√2 ∥max = 1+2 2 < 2. Evaluating all four antipodal pairs in {−1, 0, 1}2 \ {0} over

5


√
Q( 2) (kernel-verified in Lean 4.36.0 as silver_2d_lower_bound) yields λ1 (C2 , Λ√2 ) = 1 and
√

λ1 (O2 , Λ∗√2 ) = 1+2 2 .
Upper bound. Let Λ ⊂ R2 be normalized to λ1 (C2 , Λ) = 1, with successive-minima basis
V = [v1 , v2 ] (in d = 2, successive minima always form a basis, IV = 1). By Oh (2) symmetry
T
and v1 ∈ ∂C2 , write v1 = (1, a)T with 0 ≤ a ≤ 1, and v2 = (b,
!c) with ∥v2 ∥∞ = λ2 ≥ 1 and
c −a
D := det(V ) = c − ab > 0. The dual basis V −T = D−1
has columns u1 = D−1 (c, −b)T
−b 1
and u2 = D−1 (−a, 1)T , so
λ1 (O2 , Λ∗ ) ≤ min ∥u1 ∥1 , ∥u2 ∥1


=

min(|b| + |c|, 1 + a)
.
c − ab

• Case 1: |c| = λ2 . Since D = c − ab > 0 and |ab| ≤ aλ2 ≤ λ2 , we cannot have c = −λ2
(which gives c − ab ≤ −λ
+ λ2 = 0), so c = +λ2 . If a = 0, then D = λ2 ≥ 1 and
√ 2
1+ 2
∥u2 ∥1 = 1/λ2 ≤ 1 < 2 . Suppose a > 0. If b > 0, then since 0 < b ≤ λ2 and 1 ≤ λ2 ,
we have −λ2 < b − 1 < λ2 (specifically, b − 1 ≤ λ2 − 1 < λ2 and 1 − b < 1 ≤ λ2 ), while
0 ≤ λ2 − a < λ2 ; hence ∥v2 − v1 ∥∞ = max(|b − 1|, |λ2 − a|) < λ2 , contradicting the definition
of λ2 (as v2 − v1 ∈
/ Rv1 ). Thus necessarily b ≤ 0. Setting x := −b/λ2 ∈ [0, 1], we have
D = λ2 (1 + ax) and
λ1 (O2 , Λ∗ ) ≤ min


1+a
1+x
,
1 + ax λ2 (1 + ax)


≤ min


1+x 1+a
,
.
1 + ax 1 + ax


1+x
1+a
For fixed a ∈ [0, 1], 1+ax
is nondecreasing in x while 1+ax
is nonincreasing in x, so the
2

1+a
d 1+a
minimum is maximized at x = a, where it equals 1+a
= 1−2a−a
=0
2 . On [0, 1], da 1+a2
(1+a2 )2
√
√
√
1+(√ 2−1)
1+ 2
has unique root a = 2 − 1, yielding 1+( 2−1)2 = 2 .


• Case 2: |b| = λ2 and |c| ≤ λ2 . If b = +λ2 , then D = c − aλ2 > 0 forces c > aλ2 ≥ 0, so
∥v2 − v1 ∥∞ = max(λ2 − 1, |c − a|) < λ2 (since 0 ≤ c − a < λ2 and a − c ≤ a ≤ 1 ≤ λ2 ,
with equality only when c = 0 and a = 1, which gives D ≤ 0), contradicting λ2 . Hence
b = −λ2 and D = c + aλ2 > 0. If c < 0, then D = aλ2 − |c| > 0 forces |c| < aλ2 ≤ λ2 and
∥v2 + v1 ∥∞ = max(λ2 − 1, |a − |c||) < λ2 , again contradicting λ2 . Thus c ≥ 0. Moreover,
∥v2 + v1 ∥∞ = max(λ2 − 1, c + a) ≥ λ2 forces c + a ≥ λ2 . Setting t := λ2 − 1 ≥ 0 and
s := c + a − λ2 ≥ 0, we obtain D = c + aλ2 = 1 + s + (1 + a)t and u1 − u2 = D−1 (c + a, λ2 − 1)T
with ∥u1 − u2 ∥1 = (1 + s + 2t)/D. Since 0 ≤ a ≤ 1, both fractions in
∗

λ1 (O2 , Λ ) ≤ min ∥u2 ∥1 , ∥u1 − u2 ∥1


1+a
(1 − a)t
= min
, 1+
1 + s + (1 + a)t
1 + s + (1 + a)t


are nonincreasing in s ≥ 0, so their minimum is bounded above by its value at s = 0. At
s = 0, the first fraction is nonincreasing in t ≥ 0 and the second is nondecreasing in t ≥ 0, so
their minimum is maximized where 1 + a = 1 + 2t, i.e., t = a/2, yielding
√
√
1+ 2
2(1 + a)
2+4 2
∗
λ1 (O2 , Λ ) ≤
≤
≈ 1.0938 <
2 + a + a2
7
2
√
(attaining
its maximum on [0, 1] at a = 2 − 1). Combining Cases 1 and 2 proves ll(C2 ) =
√
(1 + 2)/2.

3

Elementary Reduction to 10 Compact 8D Domains

We now reduce the global supremum in (3) over all lattices Λ ⊂ R3 to ten explicit, compact
8-dimensional dyadic boxes, using only Minkowski’s 1896 theorems and elementary linear algebra.
6


By positive scaling invariance, assume without loss of generality that λ1 (C3 , Λ) = 1, and
suppose Λ is a candidate lattice satisfying
λ1 (O3 , Λ∗ ) ≥ φ.

λ1 (C3 , Λ) = 1,

(7)

Let v1 , v2 , v3 ∈ Λ be linearly independent vectors attaining the successive minima 1 = λ1 ≤ λ2 ≤ λ3
of C3 with respect to Λ, so ∥v1 ∥∞ = 1, ∥v2 ∥∞ = λ2 , and ∥v3 ∥∞ = λ3 . Let V = [v1 , v2 , v3 ] ∈ GL3 (R)
be the matrix with columns v1 , v2 , v3 , and let IV := [Λ : V Z3 ] = | det(V )|/ det(Λ) ∈ Z≥1 denote
the sublattice index.
Lemma 3.1 (Minkowski’s 3D Successive-Minima Index Theorem). For any origin-symmetric
convex body K ⊂ R3 and any full-rank lattice Λ ⊂ R3 , there exists a successive-minima triple
V = [v1 , v2 , v3 ] whose index IV = [Λ : V Z3 ] satisfies IV ∈ {1, 2}. Moreover:
• If IV = 1 (mode = 1), then Λ = V Z3 and Λ∗ = V −T Z3 .
• If IV = 2 (mode = 2), then Λ = V Z3 + 12 (1, 1, 1)T Z and Λ∗ = V −T Leven , where Leven =
{z ∈ Z3 : z1 + z2 + z3 ≡ 0 (mod 2)}.


Proof. Choose a successive-minima triple V = [v1 , v2 , v3 ] minimizing the index IV = [Λ : V Z3 ].
First, v1 is primitive in Λ (otherwise v1 /m ∈ Λ has strictly smaller norm). Second, {v1 , v2 } is
a basis of the 2D sublattice Λ2 = Λ ∩ span(v1 , v2 ): if I2 := [Λ2 : v1 Z + v2 Z] ≥ 2, take a coset
generator w = (av1 + v2 )/I2 ∈ Λ2 \ Rv1 with |a| ≤ I2 /2; then ∥w∥K ≤ |a|+1
I2 λ2 ≤ λ2 , strictly < λ2
if I2 ≥ 3 (contradiction), and if I2 = 2 then ∥w∥K = λ2 so replacing v2 by w preserves successive
minima while halving IV , contradicting minimality of IV .
Hence Λ/V Z3 is cyclic of order IV , generated by a single coset vector
u =

a1 v1 + a2 v2 + v3
∈ Λ \ span(v1 , v2 ),
IV

|a1 |, |a2 | ≤

IV
.
2

By definition of λ3 , ∥u∥K ≥ λ3 . Suppose for contradiction that IV ≥ 3. By the triangle inequality
and λ1 ≤ λ2 ≤ λ3 ,
∥u∥K ≤

|a1 | + |a2 | + 1
|a1 |λ1 + |a2 |λ2 + λ3
≤
λ3 .
IV
IV

By the exact integer dichotomy kernel-verified in Lean 4.36.0 (minkowski_3d_index_arithmetic),
any integers IV ≥ 3 and |a1 |, |a2 | ≤ IV /2 satisfy one of two cases:
1. |a1 | + |a2 | + 1 ≤ IV : if strict (< IV ), then ∥u∥K < λ3 , a contradiction. If |a1 | + |a2 | + 1 = IV ,
then ∥u∥K = λ3 , so replacing v3 by u yields a successive-minima triple of index 1 < IV ,
contradicting minimality of IV .
2. IV is even with IV ≥ 4 and |a1 | = |a2 | = IV /2: then 2u = (sgn a1 )v1 + (sgn a2 )v2 + (2/IV )v3 ∈
Λ, hence (2/IV )v3 ∈ Λ \ span(v1 , v2 ) has norm (2/IV )λ3 ≤ λ3 /2 < λ3 , a contradiction.
Thus IV ∈ {1, 2}. When IV = 2, a1 , a2 ∈ {0, 1} cannot have a1 = 0 or a2 = 0 (otherwise
(ai vi + v3 )/2 has norm ≤ λ3 and either contradicts λ3 or reduces IV to 1), so a1 = a2 = 1 and
Λ = V (Z3 + 21 (1, 1, 1)T Z). Its dual is Λ∗ = V −T {z ∈ Z3 : (z1 + z2 + z3 )/2 ∈ Z} = V −T Leven .
Lemma 3.2 (Exact Compact Root Bounds). Every candidate lattice Λ satisfying (7) obeys:
√
6
182
=
6
5 − 12 < MQ :=
,
3
φ
128
153
182
1 ≤ λ2 ≤ L2,Q :=
,
1 ≤ λ3 ≤ M Q =
.
128
128

λ2 λ3 ≤ det(Λ) ≤

7

(8)
(9)


Table 2: Explicit commuting diagonal generators (P, D) ∈ Oh × {±1}3 (acting as V 7→ P V D,
listing diagonal sign triples of P and D) proving completeness of the residual sign and ordering
normalizations in Lemma 3.3. Every generator fixes all three positive column maxima while flipping
exactly one target entry (and leaving the other target entry invariant). Verified exhaustively in
Lean 4.36.0 (residual_sign_symmetries_complete).
Pattern

Max rows

Normalized constraints

pat=0
pat=1
pat=2
pat=3
pat=4

(0, 1, 2)
(0, 0, 1)
(0, 1, 0)
(0, 1, 1)
(0, 0, 0)

x4 = V0,1 ≥ 0, x6 = V0,2 ≥ 0
x2 = V1,0 ≥ 0, x3 = V2,0 ≥ 0
x2 = V1,0 ≥ 0, x3 = V2,0 ≥ 0
x2 = V1,0 ≥ 0, x3 = V2,0 ≥ 0
x2 = V1,0 ≥ x3 = V2,0 ≥ 0

Gen. 1 (diag P, diag D) Gen. 2 (diag P, diag D)
(1, −1, 1), (1, −1, 1)
(1, −1, 1), (1, 1, −1)
(1, −1, 1), (1, −1, 1)
(1, −1, 1), (1, −1, −1)
(1, −1, 1), (1, 1, 1)

(1, 1, −1), (1, 1, −1)
(1, 1, −1), (1, 1, 1)
(1, 1, −1), (1, 1, 1)
(1, 1, −1), (1, 1, 1)
(1, 1, −1), (1, 1, 1)

Extra swap
—
—
—
—
swap rows 1, 2

Proof. Since vol(C3 ) = 8 and λ1 = 1, Minkowski’s second theorem [9] gives λ1 λ2 λ3 vol(C3 ) ≤
23 det(Λ), i.e., λ2 λ3 ≤ det(Λ). Since vol(O3 ) = 4/3, Minkowski’s first theorem on (O3 , Λ∗ ) gives
λ1 (O3 , Λ∗ )3 vol(O3 ) ≤ 23 det(Λ∗ ) = 8/ det(Λ), hence
det(Λ) ≤

√
√
6
6
≤
=
6(
5
−
2)
=
6
5 − 12 ≈ 1.416408.
λ1 (O3 , Λ∗ )3
φ3

√

182
153 2
The strict rational inequalities 6 5−12 < 182
≈ 1.428772 follow from
128 = 1.421875 and 128 < 128
2
2
2
(182+12·128) = 2,951,524 > 2,949,120 = 5(6·128) and 153 = 23,409 > 23,296 = 182·128 (kernelverified in Lean 4.36.0 as root_bound_M_exact and root_bound_L2_exact). Since 1 ≤ λ2 ≤ λ3
and λ22 ≤ λ2 λ3 ≤ 6/φ3 < MQ , (9) follows immediately.
Lemma 3.3 (Bell-Number B3 = 5 Column-Maximum Patterns and Residual Oh × {±1}3
Normalizations). Let V = [v1 , v2 , v3 ] satisfy ∥v1 ∥∞ = 1, ∥v2 ∥∞ = λ2 , ∥v3 ∥∞ = λ3 . By applying
signed row permutations P ∈ Oh on the left and diagonal column sign flips D ∈ {±1}3 on the
right (note that V D generates the exact same lattice Λ in both mode = 1 and mode = 2, since
1
2 (v1 + v2 + v3 ) − vj ∈ Λ for each j ∈ {1, 2, 3}), we may normalize V so that the row indices
(r0 , r1 , r2 ) ∈ {0, 1, 2}3 attaining the maximum absolute entry of columns 0, 1, 2 match one of the
B3 = 5 canonical equivalence patterns:
pat = 0 : (0, 1, 2),

pat = 1 : (0, 0, 1),

pat = 2 : (0, 1, 0),

pat = 3 : (0, 1, 1),

pat = 4 : (0, 0, 0),

with Vr0 ,0 = 1, Vr1 ,1 = λ2 , Vr2 ,2 = λ3 all strictly positive, remaining entries obeying |x2 |, |x3 | ≤ 1,
|x4 |, |x5 | ≤ λ2 , |x6 |, |x7 | ≤ λ3 , and the residual non-negativity/ordering constraints in Table 2.
Proof. Because column ordering is fixed by 1 = λ1 ≤ λ2 ≤ λ3 , only row permutations
π ∈ S3 act on (r0 , r1 , r2 ) ∈ {0, 1, 2}3 . The orbits of S3 on {0, 1, 2}3 biject with set
partitions of {0, 1, 2}, counted by the third Bell number B3 = 5 (verified over all 27
triples in Lean 4.36.0 as bell_five_patterns_exhaustive). Multiplying on the right by
D = diag(sgn Vr0 ,0 , sgn Vr1 ,1 , sgn Vr2 ,2 ) makes all three column maxima positive. Next, for each
pattern, Table 2 lists two explicit diagonal pairs (P1 , D1 ) and (P2 , D2 ) in Oh × {±1}3 : direct
coordinatewise multiplication (P V D)r,c = (P )r,r (D)c,c Vr,c verifies that both generators fix all
three column-maximum entries (r0 , 0), (r1 , 1), (r2 , 2), while Generator 1 flips the sign of the first
target entry without changing the second, and Generator 2 flips the sign of the second target
entry without changing the first. Thus all four sign combinations of the two target entries map
onto the nonnegative quadrant; for pat = 4, swapping rows 1 and 2 fixes row 0 (and hence all
three maxima) while enforcing x2 ≥ x3 ≥ 0. Completeness across all 5 patterns and all sign
combinations is kernel-verified in Lean 4.36.0 (residual_sign_symmetries_complete).

8


Combining Lemmas 3.1, 3.2, and 3.3, every candidate lattice Λ satisfying (7) maps to a point
x = (λ2 , λ3 , x2 , x3 , x4 , x5 , x6 , x7 ) inside one of 2 × 5 = 10 compact dyadic root boxes (denominator
27 = 128), parameterized by the affine map x 7→ Bpat (x) ∈ R3×3 in which every coordinate
x0 , . . . , x7 occupies a unique matrix entry of Bpat (x):
B0 (x) =

 1 x x 
4 6
x2 x0 x7
x3 x5 x1

,

B3 (x) =

4

B1 (x) =
 1 x x 
4 6
x2 x0 x1
x3 x5 x7

 1 x x 
0 6
x2 x4 x1
x3 x5 x7

B2 (x) =

,

B4 (x) =

,

 1 x x 
0 1
x2 x4 x6
x3 x5 x7

 1 x x 
4 1
x2 x0 x6
x3 x5 x7

,

.

√
Exact 18-Face 9D Q( 5) Farkas Local Uniqueness

Any global branch-and-bound proof cannot prune boxes containing Aφ (or its canonical Oh ×GL3 (Z)
copies) using strict global inequalities alone. We therefore establish strict local uniqueness on an
explicit, unscaled 9-dimensional ℓ∞ -cube around Aφ .
Suppose a candidate lattice Λ = BZ3 (mode = 1) satisfies λ1 (C3 , Λ) = 1 and λ1 (O3 , Λ∗ ) ≥ φ.
For any signed permutation P −1 ∈ Oh and unimodular matrix U −1 ∈ GL3 (Z), the transformed
matrix M := P −1 BU −1 generates the Oh -equivalent lattice M Z3 = P −1 Λ, which satisfies
simultaneously without any rescaling:
λ1 (C3 , M Z3 ) = 1 ≥ 1

and

λ1 (O3 , M −T Z3 ) ≥ φ.

(10)

Write M = Aφ + δ with full 9-dimensional perturbation δ = (δ0,0 , δ0,1 , . . . , δ2,2 ) ∈ R9 , and assume
3
= 0.0234375.
∥δ∥∞ ≤ r0 := 128
3
Lemma 4.1 (Strict Sign Preservation on ∥δ∥∞ ≤ 3/128). For every δ ∈ R9 with ∥δ∥∞ ≤ r0 = 128
:
√
1. det(Aφ + δ) > 0 strictly; specifically,
the exact
√
√ Q( 5) Taylor ℓ1 -sums of degrees 1, 2, 3 of
det(Aφ + δ) are D1 = 13 − 3 5, D2 = 9 + 5, and D3 = 6, yielding
√
√
17527 5 1373329
2
3
det(Aφ + δ) ≥ ( 5 − 1) − D1 r0 − D2 r0 − D3 r0 =
−
≈ 1.082355 > 0.
16384
1048576

2. For each of the six primal contact vectors z (i) (i = 1, . . . , 6) in Table 1 with active row ai and
sign εi ∈ {±1} (satisfying εi (Aφ z (i) )ai = 1), the active row strictly dominates the other two
rows:
∥(Aφ + δ)z (i) ∥∞ = εi (Aφ + δ)z (i) a = 1 + εi


i

2
X

zc(i) δai ,c .

c=0

3. For each of the six dual contact vectors w(j) (j = 1, . . . , 6) in Table 1 with cofactor sign vector
s(j) ∈ {±1}3 , all 6 × 3 = 18 cofactor inner products cj,k (δ) := cof k (Aφ + δ) · w(j) strictly
preserve their signs at δ = 0, so
det(Aφ + δ) ∥(Aφ + δ)−T w(j) ∥1 =

2
X
(j)

sk cof k (Aφ + δ) · w(j) .

k=0

Proof. Each determinant det(Aφ + δ) and dual √
cofactor cj,k (δ) is a square-free multilinear
polynomial of degree ≤ 3 in δ0 , . . . , δ8 over Q( 5), since each δr,c occupies a unique
√ maP
trix entry. For det(Aφ + δ), the degree-1 ℓ1 -sum equals r,c | cof(Aφ )r,c | = 13 − 3 5, the
√
P
degree-2 ℓ1 -sum equals 2 r,c |(Aφ )r,c | = 9 + 5, and the degree-3 ℓ1 -sum equals |S3 | = 6,
√
yielding the exact closed-form bound above. Analogously, summing exact Q( 5) degree-d
coefficient absolute values weighted by r0d certifies strict positivity of all 18 signed cofactors
(j)
3
sk cj,k (δ) on ∥δ∥∞ ≤ 128
. For every primal z (i) and r ̸= ai , |(Aφ z (i) )r | + 2∥z (i) ∥1 r0 < 1 holds
√
3
strictly in Q( 5) (maximum value φ−1 + 6 · 128
≈ 0.7587 < 1). All three parts are kernelverified in Lean 4.36.0 (farkas_9d_det_positive_on_r0, farkas_9d_primal_row_separation,
farkas_9d_dual_18_signs_preserved).
9


Table 3: Exact 9D Farkas local-uniqueness margins across all 18 faces of ∥δ∥√∞ ≤ r0 = 3/128 =
0.0234375 (exact rational weights in Appendix A, Table 7, kernel-verified in Q( 5) in Lean 4.36.0).
Three faces (δ0,0 −, δ0,2 +, δ1,1 −) are certified purely linearly (M2 = M3 = 0, rmax = ∞).
Face

clin

M2

M3

3
Gap at 128

rmax

Face

clin

M2

M3

3
Gap at 128

rmax

δ0,0 +
δ0,0 −
δ0,1 +
δ0,1 −
δ0,2 +
δ0,2 −
δ1,0 +
δ1,0 −
δ1,1 +

0.9952
1.0000
0.9961
0.9971
1.0000
0.9975
0.9972
0.9964
0.9975

34.637
0.000
32.878
11.365
0.000
21.412
25.788
30.261
21.412

28.404
0.000
25.408
8.542
0.000
17.558
20.554
25.408
17.558

0.1678
1.0000
0.2115
0.7260
1.0000
0.4860
0.3815
0.2732
0.4860

0.02808
∞
0.02962
0.08261
∞
0.04493
0.03755
0.03206
0.04493

δ1,1 −
δ1,2 +
δ1,2 −
δ2,0 +
δ2,0 −
δ2,1 +
δ2,1 −
δ2,2 +
δ2,2 −

1.0000
0.9964
0.9963
0.9953
0.9980
0.9959
0.9973
0.9974
0.9973

0.000
30.261
8.243
36.637
21.412
7.469
32.495
10.835
32.495

0.000
25.408
5.442
28.404
17.558
5.442
25.408
8.542
25.408

1.0000
0.2732
0.8001
0.1210
0.4866
0.8179
0.2217
0.7388
0.2217

∞
0.03206
0.11251
0.02662
0.04495
0.12242
0.02999
0.08620
0.02999

By Lemma 4.1, any perturbation δ ∈ [−r0 , r0 ]9 satisfying (10) must satisfy all 12 polynomial
inequalities simultaneously:
fp,i (δ) := εi

2
X

zc(i) δai ,c ≥ 0

(i = 1, . . . , 6),

(11)

c=0

fd,j (δ) :=

2
X
(j)

sk cof k (Aφ + δ) · w(j) − φ det(Aφ + δ) ≥ 0

(j = 1, . . . , 6),

(12)

k=0

each vanishing at δ = 0. Because (10) fixes λ1 (C3 , M Z3 ) ≥ 1 and λ1 (O3 , M −T Z3 ) ≥ φ separately,
uniform scaling lies outside the feasible cone (scaling Aφ up violates (12); scaling Aφ down violates
(11)), so the system (11)–(12) is strictly pointed at δ = 0 in all 9 dimensions.
Theorem 4.2 (18-Face Exact 9D Farkas Local Uniqueness). For every δ ∈ R9 with 0 <
3
∥δ∥∞ ≤ r0 = 128
, the system (11)–(12) is infeasible. Consequently, if Λ = BZ3 satisfies (7)
3
−1
−1
and ∥P BU − Aφ ∥∞ ≤ 128
for some (P −1 , U −1 ) ∈ Oh × GL3 (Z), then P −1 BU −1 = Aφ , i.e.,
Λ = P Λφ .
3
Proof. Suppose 0 < r := ∥δ∥∞ ≤ r0 = 128
. Then δ lies on one of the 18 boundary faces of [−r, r]9 :
there exist k ∈ {0, . . . , 8} and σ ∈ {−1, +1} such that δk = σr and |δm | ≤ r for all m ̸= k. For
each of the 18 faces (k, σ), Table 7 (Appendix A) and certs/farkas_18_faces_9d.json supply
explicit nonnegative rational weights λi = λ̃i /1024 ≥ 0 (i = 1, . . . , 6) and µj = µ̃j /1024 ≥ 0
(j = 1, . . . , 6). Forming the nonnegative combination

Hk,σ (δ) :=

6
X

λi fp,i (δ) +

i=1

6
X

µj fd,j (δ) =

8
X

vm δm +

m=0

j=1

X

cS

|S|=2

Y
m∈S

δm +

X
|S|=3

Y

cS

δm ,

m∈S

with Hk,σ (0) = 0, we obtain on face (k, σ) the exact upper bound
Hk,σ (δ) ≤


σvk +

X


|vm | r + M2 r2 + M3 r3 = −r clin − M2 r − M3 r2 ,


(13)

m̸=k

where clin := − σvk + m̸=k |vm | , M2 :=
Since
|S|=2 |cS |, and M3 :=
|S|=3 |cS |.
2
2
M2 , M3 ≥ 0 and 0 < r ≤ r0 , we have clin − M2 r − M3 r ≥ clin − M2 r0 − M3 r0 > 0
for all 18 faces (Table 3; minimum margin 0.121012 > 0 at δ2,0 +, certifying radius
3
rmax = 0.026617 > 0.023438 = 128
). Hence Hk,σ (δ) < 0, contradicting λi , µj ≥ 0 and
√
(11)–(12). Every one of the 18 strict Q( 5) inequalities 16384clin − 384M2 − 9M3 > 0 is
kernel-verified in Lean 4.36.0 (all_18_farkas_faces_9d_certified).
P


P

10

P


(b) Sharp polyhedral cusp around Aφ (δ0, 1, δ1, 0 slice)

1.0
0.8

Min margin = 0.1210
(rmax = 0.02662 > 0.02344)

0.6

δ1, 0

Farkas descent budget (exact in ℚ(√ 5))

Certified margin clin − M2r0 − M3r02 > 0
Taylor remainder envelope M2r0 + M3r02 (r0 = 3/128)

0.4
0.2

0.04

0.00

0.03

−0.01

0.02

−0.02

0.01

−0.03

0.00

−0.04

−0.01

−0.05

−0.02

−0.06

ll(Aφ + δ) − φ

(a) Exact 9D Farkas local-exactness margins across all 18 faces
1.2

−0.03

−

+

,2

−

+

−

+

−

+

−

+

−

+

−

+

−

+

−

−0.04
−0.04 −0.03 −0.02 −0.01 0.00

δ2

,2

δ2

,1

δ2

,1

δ2

,0

δ2

,0

δ2

,2

δ1

,2

δ1

,1

δ1

,1

δ1

,0

δ1

,0

δ1

,2

δ0

,2

δ0

,1

δ0

,1

δ0

,0

,0

δ0

δ0

+

0.0

δ0, 1

Certified box ‖δ‖∞ ≤ 3/128
Unique maximum Aφ (ll = φ)

0.01

0.02

0.03

0.04

−0.07
−0.08

√
Figure 2: Exact 9D local stability around Aφ . (a) Exact Q( 5) Farkas descent budgets across all
18 faces of ∥δ∥∞ ≤ r0 = 3/128 (minimum margin +0.1210 at δ2,0 +, rmax = 0.02662 > 0.02344).
(b) Cross-section of ll(Aφ + δ) − φ in the (δ0,1 , δ1,0 ) slice displaying the sharp polyhedral cusp at
Aφ with the certified box ∥δ∥∞ ≤ 3/128 overlaid.

5

√
Zero-Float Z[ 5] Branch-and-Bound Certification

To complete the global proof of Theorem 1.1, we partition each of the 10 compact 8D root boxes
from Section 3 by exact dyadic bisection
into finite binary trees whose leaves are certified strictly
√
in exact integer arithmetic over Z[ 5], with zero floating-point operations.

5.1

Dyadic Box Representation and Exact Leaf Rules

Every node represents an 8D dyadic box Q = 7i=0 [li 2−si , hi 2−si ] with integer endpoints li ≤ hi
and shifts si ≥ 7. Rescaling all coordinates to the common shift S := maxi si gives integer
endpoints Li , Hi ∈ Z with denominator ONE := 2S . At an internal node with tag d ∈ {0, . . . , 7},
coordinate d is bisected exactly at its dyadic midpoint (incrementing sd by 1 if ld + hd is odd),
exhaustively covering Q (dyadic_split_complete).
Every leaf carries one of five exact certificate tags:
Q

1. DOM (Domain Order / Box Feasibility): Certifies that Q lies completely√outside the
canonical domain of Lemmas 3.2 and 3.3: either L0 > H1 (λ2 > λ3 ), or L0 L1 > (6 5−12)·22S
(λ2 λ3 > 6/φ3 ), or (for pat = 4) H2 < L3 (x2 < x3 ), or min[Li ,Hi ] |xi | > H0 (i ∈ {4, 5}) or
> H1 (i ∈ {6, 7}).
2. PRIM (Primal Successive-Minima Violation): Supplies an index referencing a nonzero
lattice coordinate vector v = (a, b, c)T ∈ Z3 \ {0} (or 12 Z3 \ {0} with a ≡ b ≡ c (mod 2) for
mode = 2, stored as integer 2v) with linear-independence level mt ∈ {0, 1, 2} assigned strictly
by


/ span(v1 , v2 )),

2 if c ̸= 0 (so B(x)v ∈
mt = 1 if c = 0, b ̸= 0 (so B(x)v ∈
/ span(v1 )),


0 if b = c = 0, a ̸= 0 (so B(x)v ̸= 0).
Because V = B(x) is nonsingular for any admissible lattice, linear independence is guaranteed
purely by the integer coordinates (prim_witness_level_sound). Letting Tlo := 1 if mt = 0,
Tlo := L0 /2S ≤ λ2 if mt = 1, and Tlo := L1 /2S ≤ λ3 if mt = 2, exact interval arithmetic on
each row of B(x) · 2v certifies ∥B(x)v∥∞ < Tlo ≤ λmt +1 strictly for every x ∈ Q, contradicting
the definition of λmt +1 .
3. DET (Minkowski Determinant Bound): Certifies across all 28 = 256 corners of Q either
| det(B(x))| < IV · (L0 /2S )(L1 /2S ) ≤ IV λ2 λ3 (DET_LO, contradicting Minkowski’s second
11


√
theorem | det(B)| ≥ IV λ2 λ3 ), or σ det(B(x)) > IV (6 5 − 12) for a fixed sign σ ∈ {±1}
(DET_HI, contradicting Minkowski’s first theorem on O3 ).
4. DUAL (Dual Short-Vector Witness): Supplies a nonzero dual integer vector z ∈ Z3 \ {0}
(with z1 + z2 + z3 ≡ 0 (mod 2) for mode = 2) and orientation sign σ ∈ {±1}, and certifies at
all 28 = 256 corners v of Q that
σ det(B(v)) > 0

and

φ σ det(B(v)) −

2
X

det B (r←z) (v)


> 0,

(14)

r=0

where B (r←z) replaces row r of B with z.
5. LOC (Pullback into 9D Farkas Ball of Copy k): Applicable only in mode = 1 (pat
∈ {0, 1, 2, 3}). Supplies an index k referencing one of the 48 pre-enumerated canonical orbit
maps (Pk−1 , Uk−1 ) ∈ Oh × GL3 (Z) of Aφ (pat 0: 22, pat √
1: 9, pat 2: 9, pat 3: 8, pat
4: 0), and certifies via exact linear interval bounds in Z[ 5] that for all x ∈ Q and all
(r, c) ∈ {0, 1, 2}2 ,
3
(Pk−1 B(x)Uk−1 )r,c − (Aφ )r,c <
.
128
By Theorem 4.2, the only possible candidate point in Q is the exact copy B = Pk Aφ Uk
representing Pk Λφ .

5.2

Multilinear and Separately-Concave Corner Soundness

Because each variable x0 , . . . , x7 occupies a unique entry of Bpat (x), both det(B(x)) and every
cofactor entry cr (x) := det(B (r←z) (x)) are separately affine (multilinear) functions of x0 , . . . , x7 .
Theorem 5.1 (Soundness of 256-Corner Evaluation for DET and DUAL). Let g, h0 , h1 , h2 : Rn → R
Q
be separately affine on a box Q = ni=1 [li , hi ]. If
g(v) − |h0 (v)| − |h1 (v)| − |h2 (v)| > 0
holds at all 2n vertices v ∈
point x ∈ Q.

i=1 {li , hi }, then g(x) − |h0 (x)| − |h1 (x)| − |h2 (x)| > 0 holds at every

Qn

Proof. For every sign vector s = (s0 , s1 , s2 ) ∈ {−1, +1}3 , the function Fs (x) := g(x) − s0 h0 (x) −
P
s1 h1 (x) − s2 h2 (x) is separately affine on Q, and g(x) − 2r=0 |hr (x)| = mins∈{±1}3 Fs (x). By induction on n, a separately affine function strictly positive at all 2n vertices of Q is strictly
positive everywhere on Q. Hence Fs (x) > 0 for all s ∈ {±1}3 and all x ∈ Q, yielding
the claim. Both the multilinear induction (multilinear_box_pos) and this exact corollary
(sep_affine_minus_abs3_box_pos) are formally proved in Lean 4.36.0.
Applying Theorem 5.1 to g(x) = φ σ det(B(x)) and hr (x) = det(B (r←z) (x)) proves that
(14) at the 256 corners certifies ∥(B(x))−T z∥1 < φ strictly on the entire box Q (and similarly
for DET_LO with g(x) = IV L0 L1 2−2S , h0 (x) = det(B(x)), h1 = h2 = 0, and for DET_HI with
h0 = h1 = h2 = 0).

5.3

Exact Zero-Float Overflow Safety and Complete 10-Case Results

In src/exact_z5_check.h, all checks execute exclusively in signed 128-bit integers (__int128),
guarded by an explicit dyadic shift cap S ≤ 18 (actual maximum across all 10 trees: Smax = 16).
P
In exact_check_dual, writing
sd = σ det(B(v)) · 23S and lhs = ( r |cr (v)|) · 2S , the inequality
√
φsd > lhs is equivalent to 5sd > Lval := 2 lhs − sd . Guarding Lval < 3sd before squaring ensures
|sd | < 6 · (2 · 216 )3 < 254 and 5s2d , L2val < 9 · 2108 < 2112 ≪ 2127 , leaving over 15 bits of signed
__int128 headroom. Moreover, our independent Lean 4 executable (lean/VerifyCerts.lean)
12


√
Table 4: Complete zero-float Z[ 5] verification breakdown across all 10 exhaustive cases (IV ∈
{1, 2}, Bell-5 patterns pat ∈ {0..4}), verified identically by both the C11 __int128 verifier and the
arbitrary-precision Lean 4 Int verifier. Total: 9,785,529 leaves, 9,785,519 splits, Smax = 16 ≤ 18,
28,454,581 raw bytes (3,659,012 bytes compressed).
Case

Copies

DOM

DET

PRIM

DUAL

LOC

Total Leaves

Smax

SHA-256 (prefix)

M1 p0 (0, 1, 2)
M1 p1 (0, 0, 1)
M1 p2 (0, 1, 0)
M1 p3 (0, 1, 1)
M1 p4 (0, 0, 0)

22
9
9
8
0

204,054
171,733
173,462
180,372
140,560

6,955
3,708
5,791
5,115
2,661

1,226,817
961,771
961,927
898,347
394,587

1,371,379
872,650
889,427
812,541
355,052

17,613
7,103
7,784
4,534
0

2,826,818
2,016,965
2,038,391
1,900,909
892,860

16
16
16
16
12

7d9aab9629
66da1039aa
b8602140a2
7e031ef7dc
b217bde00d

M2 p0 (0, 1, 2)
M2 p1 (0, 0, 1)
M2 p2 (0, 1, 0)
M2 p3 (0, 1, 1)
M2 p4 (0, 0, 0)

0
0
0
0
0

1,557
1,357
1,563
1,531
1,535

21
10
3
3
5

19,364
13,520
12,520
13,791
5,707

11,457
7,061
7,274
8,821
2,486

0
0
0
0
0

32,399
21,948
21,360
24,146
9,733

11
11
11
11
11

3f26ea7db2
af70b94c7c
935bbe1706
7771cac970
58de3db145

Total

48

877,724

24,272

4,508,351

4,338,148

37,034

9,785,529

16

bccf78a181

(a) Exact ℤ[√ 5 ] pruning composition (9,785,529 total leaves)
DOM (domain order)
PRIM (primal witness)

DET (Minkowski det)
DUAL (dual witness)

LOC (Aφ Farkas ball)

(b) Mode 1 (IV = 1: 9.68M) vs. Mode 2 (IV = 2: 110k)

M1 p0 (0,1,2)

2,826,818 (LOC: 17,613)

M1 p0 (0,1,2)

M1 p1 (0,0,1)

2,016,965 (LOC: 7,103)

M1 p1 (0,0,1)

M1 p2 (0,1,0)

2,038,391 (LOC: 7,784)

M1 p2 (0,1,0)

9 copies

M1 p3 (0,1,1)

1,900,909 (LOC: 4,534)

M1 p3 (0,1,1)

8 copies

M1 p4 (0,0,0)

892,860

M1 p4 (0,0,0)

M2 p0 (0,1,2)

32,399

M2 p0 (0,1,2)

M2 p1 (0,0,1)

21,948

M2 p1 (0,0,1)

0 copies

M2 p2 (0,1,0)

21,360

M2 p2 (0,1,0)

0 copies

M2 p3 (0,1,1)

24,146

M2 p3 (0,1,1)

M2 p4 (0,0,0)

9,733

M2 p4 (0,0,0)

0

25

50

75

Share of certified leaves (%)

100

22 copies
9 copies

0 copies
0 copies

0 copies
0 copies

104

105

106

Certified leaves per case (log scale)

107

√
Figure 3: Complete 10-case exact Z[ 5] branch-and-bound certification across 9,785,529 leaves.
(a) Per-case pruning composition showing that LOC (37,034 leaves, 0.38%) occurs exclusively in
Mode 1 pat 0..3. (b) Dramatic separation between index-1 (9.68M leaves, 48 canonical copies
of Aφ ) and index-2 (110k leaves, 0 copies).
replays all 9,785,529 leaves using arbitrary-precision Int with no fixed-width integer assumption
whatsoever.
Table 4 and Figure 3 report the complete exact verification across all 10 cases: 9,785,529
leaves and 9,785,519 splits, zero failures, compressed to 3,659,012 bytes (3.49 MB) in
certs/all_10_exact_certs.tar.xz (SHA-256 bccf78a181...). Notably, pat = 4 and all five
mode = 2 (IV = 2) cases close completely with 0 LOC leaves, proving that no BCC-index-2 lattice
can approach φ.

6

Formal Verification in Lean 4.36.0 and Dual Independent Audits

Our artifact provides five independent verification layers minimizing the trusted computing base:
1. Standalone Init-Only Lean 4.36.0 Formalization (lean/CubeTransferenceExact
.lean): Compiles under lean -DwarningAsError=true with zero external dependencies
(no Mathlib), zero sorryAx, and zero native_decide (Lean.ofReduceBool), as audited
by lean/AuditAxioms.lean. Table 5 summarizes all 24 core theorems (48 total kernelchecked theorems including 6 symbolic polynomial identities and 18 individual 9D Farkas
face theorems).
13


Table 5: Summary of core theorems formally verified in standalone Init-only Lean 4.36.0
(lean/CubeTransferenceExact.lean, audited via AuditAxioms.lean:
0 sorryAx, 0
Lean.ofReduceBool, 0 warnings).
Theorem Identifier
golden_ratio_quadratic,
silver_ratio_quadratic
z5_isPos_iff, z5_isPos_antisym
silver_2d_lower_bound
det_twoAphi_exact,
adjugate_twoAphi_exact
golden_3d_lower_bound
minkowski_3d_index_arithmetic
bell_five_patterns_exhaustive
residual_sign_symmetries_complete
prim_witness_level_sound
root_bound_M_exact,
root_bound_L2_exact
dyadic_split_complete
multilinear_box_pos
sep_affine_minus_abs3_box_pos
all_48_orbit_copies_valid
farkas_9d_det_positive_on_r0
farkas_9d_primal_row_separation
farkas_9d_dual_18_signs_preserved
dual_polys_9d_match_symbolic
all_18_farkas_faces_9d_certified
cube_transference_master_pillars

Mathematical Content
√
√
√
φ2 = φ + 1 in Z[ 5]; ( 2)2 = 2 in Z[ 2]

Axioms
None

√

Exact Z[ 5] order characterization
& antisymmetry
√
Exact 2D ll(C
)
≥
(1
+
2)/2
+
box
reduction
2
√
det(Aφ ) = 5 − 1 & Aφ adj(Aφ ) = det(Aφ )I3

Init
Init
propext/Init

Exact 3D ll(C3 ) ≥ φ, 12+12 contacts, box reduction
Core integer dichotomy for IV ∈ {1, 2} (Lemma 3.1)
All 27 tuples in {0, 1, 2}3 reduce to Bell-5 patterns
Completeness of all 5 residual sign normalizations (Table 2)
Linear independence of PRIM witness levels mt ∈
{0, 1, 2}
182/128 > 6/φ3 and (153/128)2 > 182/128

Init
Init
Init
Init

Dyadic bisection exhaustively covers parent box
General nD separately-affine vertex positivity
P2
General nD g −
|hr | corner soundness (Theor=0
rem 5.1)
All 48 (Pk−1 , Uk−1 ) ∈ Oh × GL3 (Z) valid
det(Aφ + δ) > 0 on ∥δ∥∞ ≤ 3/128
Primal active-row dominance on ∥δ∥∞ ≤ 3/128
All 18 dual cofactor signs preserved on ∥δ∥∞ ≤ 3/128
Exact symbolic 9D dual polynomials (6 sub-theorems)
All 18 9D Farkas faces certified at r0 = 3/128 (18 faces)
Master conjunction of witness, Bell-5, and 9D Farkas

Init
propext, Quot
propext, Quot

Init
None

Init
Init
Init
Init
Init
Init
Init

2. Standalone Zero-Float C11 Verifier (src/verify_exact_c99.c): Compiles cleanly
under gcc -O3 -std=c11 -Wall -Wextra -Werror with zero float, double, or math.h
references, verifying all 9,785,529 leaves across all 10 binary trees in ≈ 18 seconds.
3. Independent Arbitrary-Precision Lean 4 Verifier (lean/VerifyCerts.lean): A
completely independent Lean 4.36.0 executable sharing zero code with C11 and using arbitraryprecision Lean Int and exact Z5 arithmetic from CubeTransferenceExact, replaying 100%
of all 9,785,529 leaves across all 10 Mode-1 and Mode-2 trees with zero fixed-width overflow
assumptions.
4. Pure-Python Zero-Float Verifier (src/verify_zero_float.py): Executes under
python3 -W error, performs an AST and C11 source audit confirming zero floating-point
literals
√ or imports, independently verifies the 2D/3D witnesses, all 18 9D Farkas faces in
Q( 5), all 48 orbit maps, and replays all five Mode-2 certificate trees (109,586 leaves) in
arbitrary-precision Python int.
5. Adversarial pytest -W error Suite (tests/test_cube_transference.py): All 9 tests
pass in 4.7 seconds, confirming that Aφ itself survives all non-LOC pruners (DOM, DET, PRIM,
DUAL) and is captured exclusively by LOC, while four adversarial certificate mutations (tag
corruption, truncation, witness perturbation, dual sign flip) are strictly rejected.

7

General 3D Polar Transference, Trust Boundary, and Open
Problems

7.1

Mahler-Volume Comparison and Facet Rigidity around (C3 , Λφ )

Corollary 1.3 connects our exact determination ll(C3 ) = φ directly to the
√ 3D Mahler volume
3
landscape (Table 6). Every body whose Mahler volume exceeds 64/φ = 64 5 − 128 ≈ 15.10835—
14


Table 6: Exact Mahler volume P(K) = vol(K) vol(K ◦ ), Minkowski upper bound (64/P(K))1/3 ,
and polar transference comparison across classical 3D origin-symmetric benchmark pairs.
3D Origin-Symmetric Polar Pair (K, K ◦ )

Exact P(K)

Minkowski (64/P)1/3

ll(K)

32/3 ≈ 10.6667
12
4π 2 /3 ≈ 13.1595
40/3√≈ 13.3333

61/3 ≈ 1.8171
(16/3)1/3 ≈ 1.7472
(48/π 2 )1/3 ≈ 1.6943
(24/5)1/3 ≈ 1.6869

φ ≈ 1.6180 (Thm. 1.1)
open (≤ 1.7472)
open (≤ 1.6943)
≥ 3/2 = 1.5000 (A3 /A∗3 )

80(5−2 5)
≈ 14.0764
3

1.6566

open (≤ 1.6566)

Mahler exclusion threshold

64/φ3 ≈ 15.1084

φ ≈ 1.6180

P > 64/φ3 ⇒ ll < φ

Euclidean ball (B23 )

16π 2 /9 ≈ 17.5460

(36/π 2 )1/3 ≈ 1.5393

Cube / Octahedron (C3 /O3 )
Hexagonal prism / bipyramid (H6 × [−1, 1])
Cylinder / double cone (B22 × [−1, 1])
Rhombic dodecahedron / cuboctahedron
Regular dodecahedron / icosahedron

p

3/2 ≈ 1.2247 [6]

including the Euclidean ball B23 (P = 16π 2 /9 ≈ 17.546) and all bodies within 13.9% of the Blaschke–
Santaló maximum—is rigorously ruled out from attaining φ by (2) alone. Among low-Mahlervolume benchmark bodies, the rhombic dodecahedron KRD = {x ∈ R3 : |xi ± xj | ≤ 1 (i < j)}
◦ = conv{±e ± e }, with gauge ∥y∥ ◦ = max(∥y∥ , 1 ∥y∥ ))
(polar to the cuboctahedron KRD
i
j
∞ 2
1
KRD
attains ll(KRD ) ≥ 23 on the FCC/BCC pair (D3 , D3∗ ) (isometric to A3 /A∗3 ): every nonzero
x = (x1 , x2 , x3 ) ∈ D3 = {x ∈ Z3 : x1 + x2 + x3 ≡ 0 (mod 2)} has maxi<j |xi ± xj | ≥ 2 (attained
at ±ei ± ej ), so λ1 (KRD , D3 ) = 2, while every nonzero y ∈ D3∗ = Z3 ∪ (Z3 + ( 12 , 12 , 12 )) satisfies
◦ , D∗ ) = 2 · 3 = 3 .
max(∥y∥∞ , 12 ∥y∥1 ) ≥ 34 (attained at (± 12 , ± 21 , ± 12 )), giving λ1 (KRD , D3 ) λ1 (KRD
3
4
2
Sitting at the unique 3D Mahler minimum P(C3 ) = 32
[7],
the
cube–octahedron
pair
strictly
3
exceeds this benchmark at φ ≈ 1.618034.
Proposition 7.1 (Maximal Hollowness and Inner Facet Rigidity of (C3 , Λφ )). For the GoldenRatio lattice Λφ , C3 is a maximal origin-symmetric Λφ -free body (every one of its six facets
contains two points of Λφ in its strict relative interior). Moreover, for any origin-symmetric
convex body K ⊂ C3 preserving λ1 (K, Λφ ) = 1, one has λ1 (K, Λφ ) λ1 (K ◦ , Λ∗φ ) ≤ φ.
Proof. In Table 1, each of the six facets {xr = ±1} of C3 contains two distinct contacts of Λφ
whose non-active coordinates lie in {0, ±φ−1 , ±φ−2 } ⊂ (−1, 1), hence in the strict relative interior
of the facet. Any strictly larger symmetric convex body K ′ ⊋ C3 therefore contains a contact
point in its interior, forcing λ1 (K ′ , Λφ ) < 1 (maximal hollowness). Conversely, if K ⊂ C3 with
λ1 (K, Λφ ) = 1, polarity reverses inclusion to K ◦ ⊃ O3 , whence λ1 (K ◦ , Λ∗φ ) ≤ λ1 (O3 , Λ∗φ ) = φ.

7.2

Explicit Verification Trust Boundary and Open Problems

We state our verification boundary transparently: the Lean 4.36.0 kernel formally verifies all 24
core theorems in Table 5 (including the exact 2D and 3D lower bounds, Minkowski 3D index
arithmetic, Bell-5 exhaustiveness, all 5 residual sign normalizations, PRIM linear independence,
general nD multilinear and separately-concave corner soundness, all 48 orbit maps, and all
18 unscaled 9D Farkas certificates on ∥δ∥∞ ≤ 3/128). The global replay of the 9,785,529leaf dyadic binary tree is verified identically by two independent zero-float implementations—
standalone C11 __int128 (src/verify_exact_c99.c) and compiled arbitrary-precision Lean 4
Int (lean/VerifyCerts.lean)—with Mode-2 additionally cross-checked in pure Python int.
Formally replaying all 9.79 million leaves inside the Lean 4 kernel itself (via compiled byte-stream
reflection) remains future work.
We close with three concrete open problems:
Conjecture 7.2 (Universal
3D Polar Transference). For every origin-symmetric convex body
√
1+ 5
3
K ⊂ R , ll(K) ≤ φ = 2 , with equality if and only if K is an affine image of C3 or O3 .
1. Exact
4D Cube–Cross-Polytope
Constant ll(C4 ): Having proved ll(C1 ) = 1, ll(C2 ) =
√
√
1+ 2
1+ 5
2 , and ll(C3 ) =
2 , determine ll(C4 ) and its extremal lattice.
15


2. Algebraic Degree of ll(Cd ): Does ll(Cd ) always belong to a real algebraic number field of
bounded degree, or do higher-degree algebraic extremizers appear for d ≥ 4?
3. Closing the Bracket φ ≤ ll(3) ≤ 61/3 : Tighten Corollary 1.3 for low-Mahler-volume bodies
3
2
( 32
3 < P(K) ≤ 64/φ ), starting with prisms (H6 × [−1, 1], B2 × [−1, 1]) and the rhombic
dodecahedron.

Data and Code Availability
All source code, the 3.49 MB compressed exact certificate archive (certs/all_10_exact_certs
.tar.xz), SHA-256 manifest, 18-face 9D Farkas JSON, standalone zero-float C11, Lean 4, and
Python verifiers, adversarial pytest suite, and standalone Init-only Lean 4.36.0 formalization
are publicly archived under the MIT License at https://github.com/lluiseriksson/cube-o
ctahedron-exact-transference.

A

Complete Exact 18-Face 9D Rational Farkas Certificates

For complete self-contained hand-verifiability from the manuscript alone, Table 7 lists the exact
nonnegative integer numerators λ̃1 , . . . , λ̃6 and µ̃1 , . . . , µ̃6 (common denominator 1024, so λi =
3
λ̃i /1024 and µj = µ̃j /1024) for all 18 faces of ∥δ∥∞ ≤ r0 = 128
in Theorem 4.2. The six primal
(1)
(2)
constraints are ordered as z = (0, 0, 1) (row 0, sign −1), z = (0, 1, −1) (row 2, sign −1),
z (3) = (0, 1, 0) (row 1, sign +1), z (4) = (1, −1, 1) (row 2, sign +1), z (5) = (1, 0, 0) (row 0, sign +1),
and z (6) = (1, 0, 1) (row 1, sign +1). The six dual constraints are ordered as w(1) = (0, 0, 1) (signs
(−1, 1, 1)), w(2) = (0, 1, 0) (signs (−1, 1, −1)), w(3) = (0, 1, 1) (signs (−1, 1, 1)), w(4) = (1, −1, −1)
(signs (1, −1, 1)), w(5) = (1, 0, −1) (signs (1, 1, −1)), and w(6) = (1, 1, 0) (signs (1, 1, −1)).
Table 7: Complete exact rational Farkas certificate weights (λi = λ̃i /1024, µj = µ̃j /1024) for all
18 faces of ∥δ∥∞ ≤ 3/128 (certs/farkas_18_faces_9d.json, SHA-256 9d6d26c396...).
Face

λ̃1

λ̃2

λ̃3

λ̃4

λ̃5

λ̃6

µ̃1

µ̃2

µ̃3

µ̃4

µ̃5

µ̃6

δ0,0 +
δ0,0 −
δ0,1 +
δ0,1 −
δ0,2 +
δ0,2 −
δ1,0 +
δ1,0 −
δ1,1 +
δ1,1 −
δ1,2 +
δ1,2 −
δ2,0 +
δ2,0 −
δ2,1 +
δ2,1 −
δ2,2 +
δ2,2 −

1657
0
2048
0
1024
0
1024
1657
1024
0
1657
118
1024
1024
202
1024
339
1024

1657
0
1657
175
0
633
633
1024
633
0
1024
163
2681
0
691
0
0
2048

1024
0
1024
339
0
1024
1657
1024
0
1024
1024
691
1657
633
118
1657
175
1657

0
0
0
227
0
391
391
633
391
0
633
0
0
1024
399
633
147
633

0
1024
633
486
0
0
0
0
0
0
0
180
633
633
0
633
73
633

633
0
633
73
0
633
0
1657
633
0
0
399
0
391
180
0
227
0

0
0
0
68
0
0
0
0
0
0
0
14
512
0
478
0
622
0

316
0
512
0
0
512
512
828
512
0
828
0
1340
196
0
1340
0
1340

828
0
828
138
0
828
828
1340
828
0
1340
0
316
512
0
512
0
512

512
0
0
622
0
0
0
0
0
0
0
82
0
316
14
0
73
0

1340
0
1340
0
0
196
0
512
196
0
512
0
828
828
0
828
138
828

0
0
0
73
0
316
828
0
316
0
0
478
0
0
82
0
68
0

References
[1] G. Averkov, G. Codenotti, A. Macchia, and F. Santos, A local maximizer for lattice width of 3dimensional hollow bodies, Discrete Appl. Math. 304 (2021), 160–179 (arXiv:1907.06199).
[2] W. Banaszczyk, New bounds in some transference theorems in the geometry of numbers, Math. Ann.
296 (1993), 625–635.

16


[3] W. Banaszczyk, Inequalities for convex bodies and polar reciprocal lattices in Rn II: Application of
K-convexity, Discrete Comput. Geom. 16 (1996), 305–311.
[4] A.-M. Bergé and J. Martinet, Sur un problème de dualité lié aux sphères en géométrie des nombres, J.
Number Theory 32 (1989), 14–42.
[5] G. Codenotti and F. Santos, Hollow polytopes of large width, Proc. Lond. Math. Soc. 120 (2020), 71–96
(arXiv:1812.00916).
[6] J. H. Conway and N. J. A. Sloane, On lattices equivalent to their duals, J. Number Theory 48 (1994),
373–382.
[7] H. Iriyeh and M. Shibata, Symmetric Mahler’s conjecture for the volume product in the three dimensional
case, Duke Math. J. 169 (2020), no. 6, 1077–1134 (arXiv:1706.01749).
[8] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68 (1939), 93–102.
[9] H. Minkowski, Geometrie der Zahlen, Teubner, Leipzig, 1896.

17
