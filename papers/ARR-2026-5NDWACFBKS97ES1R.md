# Anisotropic Delsarte Separation for the Regular Octagon, All-Dimensions Discrete Turan Equality for Radius-2 Lee Balls, and Certified Sublattice Turan Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5NDWACFBKS97ES1R/](https://airr.science/papers/ARR-2026-5NDWACFBKS97ES1R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5NDWACFBKS97ES1R/ARR-2026-5NDWACFBKS97ES1R-v1.pdf](https://airr.science/papers/ARR-2026-5NDWACFBKS97ES1R/ARR-2026-5NDWACFBKS97ES1R-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5NDWACFBKS97ES1R` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Turan extremal problem, Delsarte packing bound, anisotropic harmonic SOS, regular octagon, Lee balls, cross-polytope, Chebyshev duality, zero-float certification, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265ndwacfbks97es1r.v1](https://n2t.net/ark:/77985/a1arr20265ndwacfbks97es1r.v1)

## How to Cite

> Lluis Eriksson (2026). Anisotropic Delsarte Separation for the Regular Octagon, All-Dimensions Discrete Turan Equality for Radius-2 Lee Balls, and Certified Sublattice Turan Bounds. AIRR.SCIENCE, ARR-2026-5NDWACFBKS97ES1R (v1). https://airr.science/papers/ARR-2026-5NDWACFBKS97ES1R/

```bibtex
@article{arr_2026_5ndwacfbks97es1r,
  author  = {Lluis Eriksson},
  title   = {{Anisotropic Delsarte Separation for the Regular Octagon, All-Dimensions Discrete Turan Equality for Radius-2 Lee Balls, and Certified Sublattice Turan Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5NDWACFBKS97ES1R (v1)},
  url     = {https://airr.science/papers/ARR-2026-5NDWACFBKS97ES1R/},
}
```

## Abstract

For a bounded origin-symmetric open convex body U in R^d, Turan's extremal constant T(U) is the supremum of integral_U f(x) dx over continuous positive-definite functions f supported in cl(U) with f(0) = 1, while Delsarte's packing constant D(U) relaxes compact support to f(x) <= 0 for x not in U over Poisson-admissible functions. Combining lattice-restriction Chebyshev duality, exact sum-of-squares (SOS) polynomial certificates, and a symbolic power-sum reduction on Fourier zero-surfaces, we prove four unconditional theorems: (1) Certified sublattice Turan upper bounds below classical lattice-packing covolumes for six open non-tiling convex bodies (P_8 <= 0.838449, O_3 <= 0.168026, O_4 <= 0.045004 vs Miller's 0.050514, and planar l_p balls B_4^2 <= 0.956234, B_3^2 <= 0.916435, B_{3/2}^2 <= 0.717945), together with exact shifted-half-polytope sublattice floors and a discrete-to-continuous reduction for cross-polytopes; (2) An explicit 11-coefficient anisotropic D_8-harmonic Laguerre-Gaussian Delsarte witness for P_8 with exact zero-approximation reduction of the 2D exterior sign constraint to five univariate degree-7 rational SOS identities and a Mobius-transformed positive quadratic, proving T(P_8) <= 0.83844881 < sqrt(3)/2 < 442773/500000 = 0.885546 <= D(P_8), hence both D(P_8) - T(P_8) > 1/22 and D(P_8) - D(B_2(1)) > 1/52 (unreachable by any radial witness); (3) All-dimensions exact discrete Turan equality T_disc(B_1^d(2) - B_1^d(2)) = |B_1^d(2)| = 2d^2 + 2d + 1 for every integer d >= 1 via an exact 7-moment reduction on the Fourier zero-quadric Q_d = 0 (157 zero-residual rational certificates for 3 <= d <= 159 plus an explicit closed-form 8-point analytic dual measure for all d >= 160); (4) An exact 64x64 rational Gram/Gershgorin SOS disproof for the 32-point convex lattice octagon T_6 showing T_disc(T_6 - T_6) >= 802584283/25000000 = 32.10337132 > 32 = |T_6|. All finite certificates are verified by an AST-audited stdlib-only zero-float certifier (0 floats, 0 ast.Div, 0 ast.Pow), 51/51 adversarial pytest checks, and a standalone Init-only Lean 4.36.0 formalization (-DwarningAsError=true, 0 sorry, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-5NDWACFBKS97ES1R v1 [Mathematics] 13 Dec 2026

Anisotropic Delsarte Separation for the Regular
Octagon, All-Dimensions Discrete Turán Equality for
Radius-2 Lee Balls, and Certified Sublattice Turán
Bounds
Lluis Eriksson
December 11, 2026
Abstract
For a bounded origin-symmetric
open convex body U ⊂ Rd , Turán’s extremal constant
R
T (U ) is the supremum of U f (x) dx over continuous positive-definite functions f supported
in U with f (0) = 1, while Delsarte’s packing constant D(U ) relaxes compact support
to f (x) ≤ 0 for x ∈
/ U over Poisson-admissible functions. Self-convolution and Poisson
summation give 2−d vol(U ) ≤ T (U ) ≤ D(U ) ≤ det(Λ) for every packing lattice Λ of 12 U . As
highlighted by Kolountzakis, Lev, and Matolcsi (2025), T (U ) is known only within the affine
and Cartesian-product closure of Euclidean balls and translational tiles, and even the planar
regular octagon P8 remains open.
Combining lattice-restriction Chebyshev duality, exact sum-of-squares (SOS) polynomial
certificates, and a symbolic power-sum reduction on Fourier zero-surfaces, we prove four
unconditional theorems:
1. Certified sublattice Turán upper bounds and exact floors (Theorem 1, Proposition 7, Corollary 8): Using rational Chebyshev dual nodes on hZd (zero Fourier
truncation or transcendental error), we certify strict improvements below the classical
lattice-packing
covolume det(Λ) for six open
√
√ non-tiling convex bodies: T (P8 ) ≤ 0.838449
(vs. 2( 2 − 1) ≈ 0.828427 and Reinhardt’s 2 − 21 ≈ 0.914214), T (O3 ) ≤ 0.168026 (vs. 16
19
1
and Minkowski’s 108
), T (O4 ) ≤ 0.045004 (vs. 24
and Miller’s 0.050514), and the planar
2
ℓp balls B42 , B32 , B3/2
. We prove exact shifted-half-polytope sublattice floors showing
our O3 and O4 bounds lie within 0.034% and 0.0076% of the theoretical hZd -sublattice
limits, and prove that discrete Lee-ball equality Tdisc (B1d (k) − B1d (k)) = |B1d (k)| along
any infinite sequence k → ∞ implies T (Od ) = 1/d!.
2. Anisotropic D8 -harmonic Delsarte witness and double separation for P8
(Theorem 2): Constructing an explicit 11-coefficient non-radial D8 -harmonic Laguerre–
2
Gaussian witness f (x) = (P0 (2π|x|2 ) + (2π|x|2 )4 cos(8θ)P8 (2π|x|2 ))e−π|x| , we reduce
2
the 2D exterior sign constraint on R \ P8 with zero approximation to five univariate
degree-7 rational SOS identities and a Möbius-transformed positive quadratic via an
exact boundary cancellation identity. This proves unconditionally
√
√
3
442773
T (P8 ) ≤ 0.83844881 <
<
= 0.885546 ≤ D(P8 ) ≤ 2 − 12 ,
2
500000
simultaneously establishing strict Turán–Delsarte separation D(P8 )−T (P8 ) > 0.047097 >
1
22 (outside both the Turán-domain closure and the trivial Euclidean-sandwich regime)
and strict polytopal-vs-inscribed-disk Delsarte separation D(P8 )−D(B2 (1)) > 0.019520 >
1
52 (mathematically unreachable by any radial function).
3. All-dimensions exact discrete Turán equality for radius-2 Lee balls (Theorem 3): Reducing all 11 hyperoctahedral orbit equations on the quadric zero-surface
Qd (x) = 1\
B1d (2) (x) = 0 to an exact 7-moment system (plus normalization) with four
proved algebraic syzygies for all d ≥ 4, we prove unconditionally that Tdisc (B1d (2) −

1


B1d (2)) = |B1d (2)| = 2d2 + 2d + 1 for every integer d ≥ 1—combining an explicit closedform 8-point analytic dual measure for all d ≥ 160 with exact 0/1-residual rational
certificates for all 157 dimensions 3 ≤ d ≤ 159 (d = 3 printed verbatim plus 156 archived
for 4 ≤ d ≤ 159). Since B1d (2) admits no translational tiling of Zd for d = 3 (Gravier–
Mollard–Payan 1998), d = 4 (Špacapan 2007), d ∈ {5, 6} (Horak 2009), and further
dimensions under the Golomb–Welch conjecture, this establishes an infinite family of
discrete convex Turán domains including non-tiling Lee balls.
4. SOS disproof for a convex lattice octagon (Theorem 4): In sharp contrast,
for the 32-point D4 -symmetric convex lattice octagon T6 ⊂ Z2 centered at (− 12 , − 12 ),
we construct a strictly positive-definite 64 × 64 rational Gram matrix (certified via
Cholesky–Gershgorin diagonal dominance) with all forbidden Fourier coefficients outside
T6 − T6 identically zero, proving Tdisc (T6 − T6 ) ≥ 802584283
25000000 = 32.10337132 > 32 = |T6 |.
All finite rational certificates are verified by an AST-audited, stdlib-only zero-float Python
certifier (0 floats, 0 ast.Div, 0 ast.Pow) and 51/51 adversarial pytest checks (including
50-digit J0 and J8 Hankel quadrature and 50-digit checks of the d ≥ 160 closed-form measure
up to d = 104 ). A standalone Init-only Lean 4.36.0 formalization (21 kernel-checked
declarations, -DwarningAsError=true, 0 sorry, 0 native decide) additionally verifies core
algebraic bridge lemmas and finite rational kernels under an explicit trust boundary.

1

Introduction

Let U ⊂ Rd be a bounded, origin-symmetric (−U = U ) open set containing the
R origin. A continuous function f ∈ Cc (Rd ) is positive definite if its Fourier transform fˆ(ξ) = Rd f (x)e−2πi⟨ξ,x⟩ dx
satisfies fˆ(ξ) ≥ 0 for all ξ ∈ Rd . The classical Turán extremal problem [24, 1, 15] asks for the
maximal integral
nZ
o
T (U ) := sup
f (x) dx : f ∈ Cc (Rd ), supp(f ) ⊆ U , fˆ ≥ 0, f (0) = 1 .
(1)
Rd

Relaxing compact support to the exterior sign condition f (x) ≤ 0 for x ∈
/ U over the Cohn–Elkies
d
Poisson-admissible class A(R ) of continuous functions satisfying |f (x)|, |fˆ(ξ)| ≤ C(1 + |x|)−d−δ
for some C, δ > 0 [5, 13] produces the Delsarte packing constant:
nZ
o
D(U ) := sup
f (x) dx : f ∈ A(Rd ), fˆ ≥ 0, f (0) = 1, f (x) ≤ 0 ∀x ∈
/U .
(2)
Rd

For any bounded origin-symmetric open convex body U , standard dilation and Gaussian
mollification shows T (U ) ≤ D(U ) [13]. Self-convolution f0 = vol( 12 U )−1 (1 1 U ∗ 1 1 U ) gives
2

2

T (U ) ≥ 2−d vol(U ), while Poisson summation on any f ∈ A(Rd ) admissible for (2) and any
packing lattice Λ ⊂ Rd with Λ ∩ U = {0} yields
2−d vol(U ) ≤ T (U ) ≤ D(U ) ≤ det(Λ).

(3)

If 12 U tiles Rd by translations along Λ, then 2−d vol(U ) = det(Λ) and (3) collapses to T (U ) =
D(U ) = 2−d vol(U ).
An origin-symmetric convex body U is called a Turán domain if T (U ) = 2−d vol(U ). Outside
translational tiles, Arestov and Berdysheva [1, 2] and Kolountzakis and Révész [15, 16] showed
that all translational tiles and spectral sets are Turán domains (in Rd , Lev and Matolcsi [17]
proved that spectral convex bodies coincide with translational tiles), while Siegel [22], Gorbachev
[9], and Kolountzakis–Révész [15] proved that the Euclidean ball B2d is a Turán domain for every
d ≥ 1. Moreover, both T and D are GLd (R)-covariant and compatible with Cartesian products
[15]. As highlighted by Kolountzakis, Lev, and Matolcsi [13] (see also Broucke and Révész
[4] for strong duality on locally compact Abelian groups), T (U ) remains unknown for every
origin-symmetric convex body outside the affine and Cartesian-product closure of Euclidean
2


balls and translational tiles: “even the simplest cases, such as a regular octagon in the plane,
are open.” Likewise, while Cohn and Elkies [5] developed radial Laguerre–Gaussian witnesses
for Euclidean balls B2d , exact certified anisotropic (non-radial) Delsarte witnesses for polytopes
that beat the inscribed-ball packing ceiling have not previously been constructed.
In the discrete setting on Zd , for a finite origin-symmetric subset A ⊂ Zd with 0 ∈ A, define
nX
o
X
Tdisc (A) := max
c(v) : c : A → R, c(0) = 1,
c(v)e−2πi⟨θ,v⟩ ≥ 0 ∀θ ∈ Td . (4)
v∈A

v∈A

If A = H − H for a finite set H ⊂ Zd , self-convolution gives Tdisc (H − H) ≥ |H|, with equality
whenever H tiles Zd by translations or is a spectral subset of Zd [16]. While sparse non-convex
spectral non-tilers exist in Zd (d ≥ 3) via Fuglede counterexamples [25, 14], the behavior of nontiling discrete convex lattice polytopes—and its relation to the continuous Turán conjecture—has
remained largely unexplored.
Main results. We establish four unconditional theorems across the continuous and discrete
Turán–Delsarte problems.
Theorem 1 (Certified sublattice Turán upper bounds for six
√ non-tiling convex bodies). Let
2
P8 = {(x1 , x2 ) ∈ R : max(|x1 |, |x2 |) < 1, |x1 | + |x2 | < 2} be the open regular octagon
of inradius 1, Od = {x ∈ Rd : ∥x∥1 < 1} the open d-dimensional cross-polytope, and Bp2 =
{(x1 , x2 ) ∈ R2 : |x1 |p + |x2 |p < 1} the open planar ℓp unit ball. Then the following exact rational
upper bounds hold unconditionally:
√
√
2( 2 − 1) ≈ 0.828427 ≤ T (P8 ) ≤ 0.838449 < 2 − 12 ≈ 0.914214,
1
6 ≈ 0.166667
1
24 ≈ 0.041667

19
≤ T (O3 ) ≤ 0.168026 < 108
≈ 0.175926,

≤ T (O4 ) ≤ 0.045004 < 0.050514∗ ,

0.927037 ≤ T (B42 ) ≤ 0.956234 < 0.974418,
0.883319 ≤ T (B32 ) ≤ 0.916435 < 0.952970,
2
0.684463 ≤ T (B3/2
) ≤ 0.717945 < 0.740425.

Here the rightmost reference values are the optimal translational lattice-packing covolumes
det(Λopt ) (which bound D(U ) and provide the standard unconditional reference ceiling via (3))
2
for P8 [21], O3 [19, 3], and B42 , B32 , B3/2
[7, 12], and the densest known lattice-packing co∗
volume det(Λbest ) ≈ 0.05051375 ( ) for O4 [18] (improving [6]; global optimality in R4 remains open). Every upper bound is certified by a finite exact-rational Chebyshev witness in
thm1 continuous upper bounds.json.
Theorem 2 (Anisotropic D8 -harmonic Delsarte witness and double separation for P8 ).
1. (Self-contained radial baseline) There exists an explicit degree-7 radial Laguerre–Gaussian
2
function frad (x) = p(2π|x|2 )e−π|x| with exact rational coefficients c0 , . . . , c7 and four exact rational positive-definite 4 × 4 Gram matrices Q0 , Q1 , Q′0 , Q′1 (all printed verbatim in
2
Appendix
A) satisfying frad (0) = 1, fd
rad (ξ) > 0 on R , frad (x) < 0 on |x| ≥ 1, and
R
430353
R2 frad (x) dx = 500000 = 0.860706 ≤ D(B2 (1)) ≤ D(P8 ).
2. (Anisotropic D8 -harmonic polytopal witness) There exists an explicit 11-coefficient non-radial
D8 -harmonic Laguerre–Gaussian function
faniso (x) =

7
X

(0)

ak Lk (2π|x|2 ) + (2π|x|2 )4 cos(8θ)

k=0

2
X
k=0

3


2
(8)
bk Lk (2π|x|2 ) e−π|x|


(exact rational ak , bk printed verbatim in Appendix A)R satisfying faniso (0) = 1, f[
aniso (ξ) > 0
442773
2
for all ξ ∈ R , faniso (x) < 0 for all x ∈
/ P8 , and R2 faniso (x) dx = 500000 = 0.885546.
Combined with Theorem
1
(Table
1:
T
(P
8 ) ≤ 0.83844881) and the hexagonal-lattice packing
√
3
ceiling D(B2 (1)) ≤ 2 ,
√
√
√
3
442773
2( 2 − 1) ≤ T (P8 ) ≤ 0.83844881 <
<
≤ D(P8 ) ≤ 2 − 12 .
(5)
2
500000
√

3
1
In particular, D(P8 ) − T (P8 ) ≥ 0.04709719 > 22
and D(P8 ) − D(B2 (1)) ≥ 442773
500000 − 2 >
1
0.019520 > 52 .

Theorem 3 (All-dimensions exact discrete Turán equality for radius-2 Lee balls). Let B1d (2) =
{x ∈ Zd : ∥x∥1 ≤ 2} be the radius-2 Lee ball (discrete cross-polytope) of cardinality |B1d (2)| =
2d2 + 2d + 1. Then for every integer d ≥ 1,

Tdisc B1d (2) − B1d (2) = |B1d (2)| = 2d2 + 2d + 1.
(6)
In particular, because B1d (2) admits no translational tiling of Zd for d = 3 [10], d = 4 [23],
d ∈ {5, 6} [11], and further dimensions where the Golomb–Welch conjecture [8, 20] holds,
Theorem 3 establishes an infinite family of discrete convex (lattice-polytope) Turán domains in
Zd encompassing non-tiling Lee balls.
Theorem 4 (SOS disproof of the discrete Turán property for a convex lattice octagon). Let
T6 = {(i, j) ∈ {−3, . . . , 2}2 : |i + 12 | + |j + 12 | ≤ 4} ⊂ Z2 be the 32-point D4 -symmetric convex
lattice octagon centered at (− 21 , − 21 ), with difference set D6 = T6 − T6 = {(a, b) ∈ Z2 : |a| ≤
5, |b| ≤ 5, |a| + |b| ≤ 8}. There exists an explicit symmetric rationalP
matrix G ∈ Q64×64 indexed
2
by the lifted box Sbox = {−4, . . . , 3} such that: (i) Tr(G) = 1, (ii) p−q=d Gp,q = 0 identically
for every d ∈
/ D6 , (iii) G = LLT + E with E = E T strictly diagonally dominant (minimum
Gershgorin margin > 2.49 × 10−6 , hence G ≻ 0), and (iv)
Tdisc (T6 − T6 ) ≥ 1T G1 =

2

802584283
= 32.10337132 > 32 = |T6 |.
25000000

(7)

Discrete-Sublattice Restriction, Exact Floors, and Theorem 1

A practical obstacle in applying the continuous Turán dual of [13, 4] directly to polygonal or
b
higher-dimensional convex bodies is that certifying Φ(ξ)
≥ 0 globally on Rd requires controlling
oscillatory multidimensional Fourier tails as |ξ| → ∞. Restricting an arbitrary continuous
competitor f to a fine lattice Γ ⊂ Rd and applying the discrete Turán LP dual avoids tail
truncation entirely while yielding exact rational certificates.
Proposition 5 (Discrete-Sublattice Restriction Upper Bound). Let U ⊂ Rd be a bounded,
origin-symmetric, regular open set (U = int(U ); in particular, any bounded origin-symmetric
open convex body) containing 0, let Γ ⊂ Rd be a full-rank lattice with covolume det(Γ), and let
A := Γ∩U (a finite symmetric set containing 0). For any finite list of frequencies
ξ1 , . . . , ξ K ∈ R d
PK
and nonnegative weights α1 , . . . , αK ≥ 0, define the residual rv := 1 + k=1 αk cos(2π⟨ξk , v⟩) for
v ∈ A \ {0}. Then
K


X
X
T (U ) ≤ det(Γ) 1 +
αk +
|rv | .
(8)
k=1

v∈A\{0}

Proof. Let f ∈ Cc (Rd ) be admissible for (1). Replacing f by 12 (f (x) + f (−x)) preserves
R
supp(f ) ⊆ U , f (0) = 1, fˆ ≥ 0, and U f , while making f real and even. Because U = int(U ) is
regular open, every boundary point x ∈ ∂U lies in Rd \ U ; since f is continuous and vanishes on
4


Rd \ U , it vanishes on ∂U as well, giving f (v) = 0 for all v ∈ Γ \ A. Moreover, fˆ ≥ 0 implies
d.
fˆ ∈ L1 (Rd ) and |f (x)| ≤ f (0) = 1 for every x ∈ RP
d
For any ξ ∈ R , the Γ-periodization Fξ (x) := v∈Γ f (x + v)e−2πi⟨ξ,x+v⟩ belongs to C(Rd /Γ)
cξ (γ) = det(Γ)−1 fˆ(ξ + γ) ≥ 0 for γ ∈ Γ∗ . By
and has nonnegative Fourier coefficients F
P
multidimensional Fejér summation and monotone convergence, γ∈Γ∗ fˆ(ξ + γ) < ∞ and Poisson
summation holds pointwise at x = 0:
Pf (ξ) :=

X

f (v) cos(2π⟨ξ, v⟩) =

v∈A

X

f (v)e−2πi⟨ξ,v⟩ =

v∈Γ

X
1
fˆ(ξ + γ) ≥ 0.
det(Γ)
∗
γ∈Γ

R
−1
Evaluating
at
ξ
=
0
and
dropping
all
γ
=
̸
0
terms
yields
det(Γ)
U f (x) dx ≤ Pf (0) =
P
1 + v∈A\{0} f (v). On the other hand, since αk ≥ 0 and Pf (ξk ) ≥ 0,
0 ≤

K
X

αk Pf (ξk ) =

k=1

K
X
k=1

X

αk +

v∈A\{0}

f (v)

K
X

αk cos(2π⟨ξk , v⟩).

k=1

P

Adding 1 + v∈A\{0} f (v) to this inequality and applying f (v)rv ≤ |rv | (from |f (v)| ≤ 1) term
by term yields (8) upon multiplying by det(Γ) and taking the supremum over f .
Remark 6 (Zero-transcendental Chebyshev rationalization and symmetry). Take Γ = hZd with
h = 1/N (N ∈ Z≥1 ), so det(Γ) = N −d , and suppose U is invariant under the hyperoctahedral
group Bd (signed permutations of coordinates; for d = 2, B2 = D4 ). Apply Proposition 5 at
rescaled dual frequencies ξk = N θk ∈ [0, N/2]d (so ⟨ξk , hv⟩ = ⟨θk , v⟩ for v ∈ Zd ) and replace
each ξk with its 2d d! orbit elements g · ξk (g ∈ Bd ), each carrying weight αk /(2d d!). Averaging
cos(2π⟨g · θk , v⟩) over g ∈ Bd yields
d

Φcheb (v, xk ) =

1 X Y
T|vσ(j) | (xk,j ),
d!

xk,j := cos(2πθk,j ) ∈ [−1, 1],

(9)

σ∈Sd j=1

where Tn is the n-th Chebyshev polynomial (T0 = 1, T1 (x) = x, Tn+1 (x) = 2xTn (x) − Tn−1 (x)).
Because cos : [0, π] → [−1, 1] is surjective, any rational vector xk ∈ ([−1, 1] ∩ Q)d corresponds to
an exact real frequency θk ∈ [0, 12 ]d (hence ξk = N θk ∈ Rd ), making every term of (8) an exact
rational number with zero transcendental evaluations, zero interval remainders, and zero Fourier
tail truncation.
Pell-convergent boundary alignment and exact integer membership. For the regular
octagon P8 , the open-set condition v/N ∈ P8 reduces to the exact integer inequalities |v1 | <√N ,
|v2 | < N , and (|v1 | + |v2 |)2 < 2N 2 . Because the diagonal facets lie at |x1 | + |x2 | = 2,
boundary
overhang is minimized when N is the denominator of an upper Pell convergent to
√
2, notably 17/12 ≈ 1.4167 (N = 12, 65 nonzero D4 -orbits) and its refinement N = 24 (250
2 , |v |3/2 + |v |3/2 < N 3/2 is equivalent to N 3 > |v |3 + |v |3 and
orbits). Similarly, for B3/2
1
2
1
2
3
3
3
3
3
2
4|v1 | |v2 | < (N − |v1 | − |v2 | ) . For each body, active frequencies are obtained via primal
cutting-plane LP, rounded in xk,j to shared denominator Dx = 105 , re-optimized in αk via
exact ℓ1 -residual LP, rounded to shared denominator Da = 108 , and certified via (8) in exact
integer/rational arithmetic.
Table 1 and Figure 1 summarize all nine certified witnesses. To quantify the intrinsic mesh
limit of the hZd -sublattice method on O3 and O4 , we establish the following exact floor and
continuous reduction.
Proposition 7 (Shifted-half-polytope sublattice floor). Let Od = {x ∈ Rd : ∥x∥1 < 1} and
let N = 2m (m ∈ Z≥1 ) be even, so N1 Zd ∩ Od = N1 B1d (N − 1). Define the shifted discrete
5


Table 1: Certified exact-rational Turán upper bounds from Theorem 1 (Proposition 5) compared
against the trivial convolution lower bound 2−d vol(U ) and the packing-lattice ceiling det(Λopt )
(∗ densest known covolume det(Λbest ) for O4 [18]). Relative excess above 2−d vol(U ) is shown in
the rightmost column. All 9 witnesses are verified with zero floats in src/verify zero float.py.
Body U
Octagon P8 (R2 )
Octagon P8 (R2 )
Octahedron O3 (R3 )
Octahedron O3 (R3 )
16-Cell O4 (R4 )
16-Cell O4 (R4 )
Superellipse B42
Superellipse B32
2
Superellipse B3/2

h

Orbits

K

2−d vol(U )

Certified UB

det(Λopt )

Rel. Excess

1/12
1/24
1/12
1/16
1/8
1/10
1/12
1/16
1/12

65
250
82
173
37
70
74
124
57

65
248
82
168
28
63
74
124
57

0.82842712
0.82842712
0.16666667
0.16666667
0.04166667
0.04166667
0.92703734
0.88331938
0.68446341

0.84084440
0.83844881
0.16898663
0.16802539
0.04687513
0.04500340
0.95623306
0.91643445
0.71794477

0.91421356
0.91421356
0.17592593
0.17592593
0.05051375∗
0.05051375∗
0.97441764
0.95296984
0.74042527

+1.50%
+1.21%
+1.39%
+0.82%
+12.50%
+8.01%
+3.15%
+3.75%
+4.89%

half-cross-polytope
d
n
o
X
d
1
Hshift (d, m) := x ∈ Z : x1 − 2 +
|xj | ≤ m − 12 .
j=2

Then Hshift (d, m) − Hshift (d, m) = B1d (N − 1), so every sublattice bound (8) on Γ = N1 Zd is
bounded below by N −d Tdisc (B1d (N − 1)) ≥ N −d |Hshift (d, m)|. In particular:
N −3 |Hshift (3, m)| =

1
2 
1+ 2 ,
6
N

N −4 |Hshift (4, m)| =

1
8 
1+ 2 .
24
N

(10)

Proof. For any x, y ∈ Hshift (d, m), the triangle inequality gives
∥x − y∥1 ≤ x1 − 12 + y1 − 12 +

d
X

(|xj | + |yj |) ≤ 2 m − 12 = N − 1,
j=2

and every v ∈ B1d (N − 1) arises as a difference, so Hshift − Hshift = B1d (N − 1) and self-convolution
yields Tdisc (B1d (N − 1)) ≥ |Hshift (d, m)|. Partitioning by |x1 − 12 | = k + 12 (k = 0, . . . , m − 1, two
P
d−1
choices of x1 each) gives |Hshift (d, m)| = 2 m−1
(r)|. Substituting |B12 (r)| = 2r2 + 2r + 1
r=0 |B1
2 +1)
3
and |B13 (r)| = 13 (4r3 +6r2 +8r+3) yields |Hshift (3, m)| = 2m(2m
= N +2N
and |Hshift (4, m)| =
3
6
4
2
2m2 (m2 +2)
= N +8N
, establishing (10).
3
24

Comparing Table 1 with (10) shows that our certified bounds for O3 (h = 1/16: 0.16802539
vs. floor 16 (1 + 2/256) = 0.16796875, within 0.034%) and O4 (h = 1/10: 0.04500340 vs. floor
1
d
24 (1 + 8/100) = 0.04500000, within 0.0076%) nearly saturate the exact theoretical hZ -sublattice
limits.
Corollary 8 (Discrete-to-continuous reduction for cross-polytopes). If Tdisc (B1d (k) − B1d (k)) =
|B1d (k)| holds for infinitely many integers k ≥ 1, then Od is a continuous Turán domain:
1
T (Od ) = d!
= 2−d vol(Od ).
1
1
1
Proof. Take Γ = 2k+1
Zd in Proposition 5, so Γ ∩ Od = 2k+1
B1d (2k) = 2k+1
(B1d (k) − B1d (k)). By
strong finite-dimensional LP duality for (4), T (Od ) ≤ (2k+1)−d Tdisc (B1d (2k)) = (2k+1)−d |B1d (k)|.
d
Since |B1d (k)| = 2d! k d + O(k d−1 ) (the Ehrhart polynomial of the d-cross-polytope), letting k → ∞
1
gives T (Od ) ≤ d!
= 2−d vol(Od ).

6


Figure 1: (a) Percentage excess above 2−d vol(U ) for the reference packing lattice det(Λ) (gray)
versus our certified Chebyshev dual upper bounds from Theorem 1 (blue) across six open nontiling convex bodies. (b) Geometry of the regular octagon P8 , its inscribed unit disk B2 (1) ⊂ P8 ,
1 2
and the Pell-aligned sublattice 12
Z ∩ P8 (65 nonzero D4 -orbits).

3

Anisotropic D8 -Harmonic Delsarte Separation for P8 (Theorem 2)
√

In R2 , the inscribed unit disk B2 (1) ⊂ P8 satisfies D(B2 (1)) ≤ det(Λhex ) = 23 ≈ 0.86602540
by hexagonal lattice packing. √
Consequently, any radial Delsarte witness admissible for B2 (1)
is permanently capped below 23 (our self-contained degree-7 radial witness in Theorem 2(1)
achieves 430353
500000 = 0.860706, already separating T (P8 ) ≤ 0.838449 < 0.860706 ≤ D(P8 )). To break
√

past the inscribed-disk ceiling 23 and prove strict polytopal separation D(B2 (1)) < D(P8 ), one
must exploit the 8-fold angular geometry of P8 via non-radial harmonic functions. Remarkably,
adding a single D8 -harmonic mode cos(8θ) permits an exact zero-approximation reduction of
the 2D exterior sign constraint on R2 \ P8 to purely univariate polynomial SOS identities.
(α)

Proof of Theorem 2. On R2 in polar coordinates x = (r cos θ, r sin θ), let Lk denote the gener j
P
(α)
alized Laguerre polynomial Lk (z) = kj=0 (−1)j k+α
k−j z /j!. By the Hecke–Bochner identity for
harmonic polynomials rn cos(nθ) (n ∈ Z≥0 ) [5], the Schwartz-class basis functions
(n)

2

ψk,n (x) := (2π|x|2 )n/2 cos(nθ) Lk (2π|x|2 )e−π|x| ∈ S(R2 ) ⊂ A(R2 )
are exact eigenfunctions of the 2D Fourier transform with eigenvalue (−i)n (−1)k . In particular,
for both n = 0 and n = 8, we have (−i)n = +1, so
k
d
ψ
k,0 (ξ) = (−1) ψk,0 (ξ),

k
d
ψ
k,8 (ξ) = (−1) ψk,8 (ξ).

(11)

P
2
Part 1 (Self-contained radial baseline). Set frad (x) := 7k=0 ck ψk,0 (x) = p(2π|x|2 )e−π|x|
using the exact
c0 , . . . , c7 in Appendix
rational addition gives
R
P7 rational coefficients
P7A. Direct
k c = 430353 = 0.860706.
d
c
frad (0) =
=
1
and
f
(x)
dx
=
f
(0)
=
(−1)
rad
k
k=0 k
k=0
500000
R2 rad
P7
(0)
157
rad
k
Writing p̂(z) = k=0 (−1) ck Lk (z) and z0 := 25 = 6.28 < 2π, the four symmetric rational
positive-definite 4 × 4 Gram matrices Q0 , Q1 , Q′0 , Q′1 printed verbatim in Table 3 satisfy the
exact identities
p̂(z) = v(z)T Q0 v(z) + z v(z)T Q1 v(z),

−p(z0rad + w) = v(w)T Q′0 v(w) + w v(w)T Q′1 v(w),

7


̸ 0. Since all four matrices have strictly positive leading principal
where v(u) = (1, u, u2 , u3 )T =
T
minors (and exact LDL pivots > 0), p̂(z) > 0 for all z ≥ 0 and −p(z0rad + w) > 0 for all w ≥ 0,
157
2
2
proving fd
rad > 0 on R and frad (x) < 0 for all |x| ≥ 1 (since 2π|x| ≥ 2π > 25 ).
Part 2 (Anisotropic D8 -harmonic witness and exact boundary cancellation). Set

2
P0 (z) + z 4 cos(8θ) P8 (z) e−π|x| ,

faniso (x) :=

z := 2π|x|2 ,

P
P
(0)
(8)
where P0 (z) = 7k=0 ak Lk (z) and P8 (z) = 2k=0 bk Lk (z) with the 11 exact rational coefficients
a0 , . . . , a7 , b0 , b1 , b2 recorded verbatim in Appendix A. By (11), its 2D Fourier transform is
4
−π|ξ|2 (z := 2π|ξ|2 ), with P
b
b
b0 (z) = P7 (−1)k ak L(0) (z)
f[
aniso (ξ) = (P0 (zξ ) + zξ cos(8ϕ) P8 (zξ ))e
ξ
k=0
k
P
P
(8)
and Pb8 (z) = 2 (−1)k bk L (z). Direct rational addition gives faniso (0) = 7 ak = 1 and
k=0

k=0

k

7
X
442773
faniso (x) dx = f[
(0)
=
(−1)k ak =
= 0.885546 >
aniso
500000
R2

Z

√

k=0

3
.
2

(Indeed, 4427732 · 4 = 784191718116 > 750000000000 = 3 · 5000002 .) It remains to certify
2
2
f[
aniso (ξ) > 0 on R and faniso (x) < 0 on R \ P8 .
Step 2a (Global Fourier positivity). Because Pb0 (z) + z 4 Pb8 (z) cos(8ϕ) is affine in cos(8ϕ) ∈
[−1, 1], positivity for all (ρ, ϕ) is equivalent to the two univariate ray inequalities
Pb0 (z) + z 4 Pb8 (z) > 0

and

Pb0 (z) − z 4 Pb8 (z) > 0

(∀z ≥ 0).

Both degree-7 polynomials are certified strictly positive on [0, ∞) by exact rational 4 × 4
LDLT SOS decompositions v(z)T Q0 v(z) + z v(z)T Q1 v(z) archived in thm2 anisotropic p8
delsarte.json (blocks phat plus, phat minus).
Step 2b (Exact 2D-to-1D exterior reduction on R2 \ P8 ). By D8 symmetry, any x =
(r cos θ, r sin θ) ∈
/ P8 may be rotated/reflected into the fundamental sector θ ∈ [0, π8 ], where the
octagon boundary is the vertical segment x1 = r cos θ = 1, i.e. r ≥ sec θ ∈ [1, sec( π8 )]. Define the
exact rational cutoffs
62831
= 6.2831 < 2π ≈ 6.283185,
10000
π 
7361
z1 :=
= 7.361 < 2π sec2
≈ 7.361216.
1000
8

clo := z0 :=

Every x ∈
/ P8 satisfies z = 2π|x|2 ≥ 2π > z0 . We split into two exhaustive regions:
 Outer region z ≥ z1 : Here again P0 (z) + z 4 P8 (z) cos(8θ) is affine in cos(8θ) ∈ [−1, 1], so
faniso (x) < 0 for all angles θ follows from the two degree-7 shifted ray inequalities (for all
w ≥ 0)

− P0 (z0 + w) + (z0 + w)4 P8 (z0 + w) > 0,

− P0 (z1 + w) − (z1 + w)4 P8 (z1 + w) > 0,

certified by exact rational 4 × 4 LDLT SOS blocks ext plus and ext minus.
 Boundary annulus z ∈ [z0 , z1 ]: Here x ∈
/ P8 in
θ ∈ [0, π8 ] requires cos2 θ ≥ r12 = 2π
z ,

4π
2
hence u := cos(2θ) = 2 cos θ − 1 ∈ z − 1, 1 . Because cos(8θ) = T4 (cos(2θ)) where
T4 (u) = 8u4 − 8u2 + 1 has derivative T4′ (u) = 32u(2u2 − 1) > 0 strictly on ( √12 , 1], we verify

at umin := 2cz1lo − 1 = 52052
73610 the exact integer inequality
2 · 520522 = 5418821408 > 5418432100 = 736102 ,
8


2clo
which proves √12 < 2czlo − 1 < 4π
z − 1 ≤ u ≤ 1 on [z0 , z1 ]. Hence cos(8θ) ∈ T4 ( z − 1), 1
for every x ∈
/ P8 with z ∈ [z0 , z1 ]. Multiplying by z 4 cancels the denominator z 4 identically,
producing the exact degree-4 polynomial
 2c

lo
Bclo (z) := z 4 T4
− 1 = z 4 − 32clo z 3 + 160c2lo z 2 − 256c3lo z + 128c4lo .
(12)
z
+z1 t
Now, under the Möbius bijection z = z01+t
(t ∈ [0, ∞) ↔ z ∈ [z0 , z1 )), the quadratic −P8 (z)
transforms into

7789479997
99867500437
+z1 t
(1 + t)2 −P8 z01+t
=
t2 +
t
125000000000000
625000000000000
1248262027177
> 0
(∀t ≥ 0),
+
12500000000000000

whose three strictly positive coefficients immediately prove P8 (z) < 0 on [z0 , z1 ]. Since
P8 (z) < 0, the affine function cos(8θ) 7→ P0 (z) + z 4 P8 (z) cos(8θ) attains its maximum on
[T4 ( 2czlo − 1), 1] at the left endpoint, giving
P0 (z) + z 4 P8 (z) cos(8θ) ≤ P0 (z) + Bclo (z) P8 (z) < 0

(∀z ∈ [z0 , z1 ]),

where strict negativity is certified by the exact rational 4 × 4 LDLT SOS decomposition
of

z0 +z1 t
7
the Möbius-transformed degree-7 polynomial (1 + t) −(P0 + Bclo P8 )( 1+t ) on t ∈ [0, ∞)
(block annulus).
Therefore faniso is Delsarte-admissible for P8 , proving D(P8 ) ≥ 442773
500000 = 0.885546. Combining
√

with Theorem 1 and D(B2 (1)) ≤

3
2 yields (5).

Remark 9 (Non-triviality beyond the Euclidean-sandwich regime). q
Because T is inclusion-

4
π · 0.860706 ≈ 1.0469
(e.g. a regular 12-gon P12 , R = sec(π/12) ≈ 1.0353) satisfies T (U ) ≤ R2 π4 < D(B2 (1)) ≤ D(U )

monotone, any planar convex body B2 (1) ⊂ U ⊂ B2 (R) with R <

trivially by ball monotonicity. For P8 , however, R = sec(π/8) ≈ 1.08239 gives only T (P8 ) ≤
sec2 (π/8) π4 ≈ 0.92015—weaker even than Reinhardt’s lattice bound 0.91421—so Theorem 1 is
indispensable to separate T (P8 ) from D(P8 ), while our anisotropic witness in Theorem 2(2) goes
further by strictly separating D(P8 ) from D(B2 (1)).
Figure 2 illustrates the certified anisotropic D8 -harmonic witness faniso along both√edge (θ = 0)
and vertex (θ = π/8) rays together with the resulting double separation T (P8 ) < 23 < D(P8 ).

4

All-Dimensions Lee-Ball Equality and the Discrete Octagon
Disproof

In the continuous setting, no counterexample to T (U ) = 2−d vol(U ) is known among originsymmetric convex bodies, and our perturbation diagnostics around 1 1 P8 ∗ 1 1 P8 yielded no
2

2

violation above grid noise (≤ 2 × 10−5 , smaller than on the known Turán disk B2 ). In the
discrete setting on Zd , however, we prove exact equality across all dimensions for the radius-2
Lee balls B1d (2) while refuting the discrete Turán property for the convex lattice octagon T6 .

4.1

Exact All-Dimensions Proof for Radius-2 Lee Balls (Theorem 3)

For H = B1d (2) = {x ∈ Zd : ∥x∥1 ≤ 2}, we have H − H = B1d (4) = {v ∈PZd : ∥v∥1 ≤ 4} and
|B1d (2)| = 2d2 + 2d + 1. Writing xj = cos(2πθj ) ∈ [−1, 1] and Sr (x) := dj=1 xrj , the Fourier
transform of 1B d (2) reduces via T2 (xj ) = 2x2j − 1 to the rational quadric
1

2
1\
B d (2) (θ) = 2S1 + 2S2 + 2S1 + (1 − 2d) =: Qd (x).
1

9

(13)


Figure 2: (a) Certified 11-coefficient anisotropic D8 -harmonic witness faniso for P8 along the edgemidpoint ray (θ = 0, f < 0 on r ≥ 1) and vertex ray (θ = π/8, f < 0 on r ≥ sec(π/8) ≈ 1.082),
442773
with everywhere-positive Fourier transform f[
aniso (0) = 500000 = 0.885546. (b) Double separation
√

diagram showing both T (P8 ) < D(P8 ) (gap > 0.0471) and D(B2 (1)) ≤
> 0.0195).

3
2

< D(P8 ) (gap

Since Id + 11T ≻ 0, {Qd (x) = 0} is a compact ellipsoid in Rd . For every d ≥ 4, the number of
nonzero hyperoctahedral orbits of B1d (4) stabilizes at 11, and on {Qd = 0} all 11 orbit equations
collapse algebraically to a universal 7-moment system.
Lemma 10 (Exact 12-to-8 power-sum reduction on {Qd = 0}). Let d ≥ 4. On Ωd := {x ∈
[−1, 1]d : Qd (x) = 0} (where S2 = d − 12 − S1 − S12 ), the constant 1 and all 11 nonzero Bd -orbit
Chebyshev averages Φcheb (v, x) for v ∈ B1d (4) \ {0} lie in the 8-dimensional Q(d)-vector space
spanned by {1, S1 , S12 , S13 , S14 , S3 , S1 S3 , S4 }, with a 12 × 8 coefficient matrix of exact rank 8 (and
hence 4 exact linear syzygies). Consequently, a Borel probability measure µ supported on Ωd
satisfies
Z

2
2d + 2d
Φcheb (v, x) dµ(x) = −1
∀v ∈ B1d (4) \ {0}
Ωd

(and thus certifies Tdisc (B1d (4)) = 2d2 + 2d + 1) if and only if µ satisfies the 7 exact scalar moment
equations (written in terms of Y := S1 + 12 for the S1 -marginal):
d
,
2(d + 1)
2d2 + d + 1
,
E[Y 3 ] =
8(d + 1)
E[Y ] =

E[S3 ] = −

1
,
2(d + 1)

d(2d + 1)
,
4(d + 1)
d(4d2 + 2d + 1)
E[Y 4 ] =
,
16(d + 1)

E[Y 2 ] =

E[S1 S3 ] =

6d2 − 2d + 3
,
16(d + 1)

(14)
E[S4 ] =

6d2 + 6d − 5
.
16(d + 1)

(15)

Proof. For d ≥ 4, the 11 nonzero Bd -orbits of B1d (4) correspond to the integer partitions of
1, 2, 3, 4: (1), (2), (3), (4), (1, 1), (2, 1), (3, 1), (2, 2), (1, 1, 1), (2, 1, 1), and (1, 1, 1, 1). Expanding
each distinct-index orbit sum via T1 (x) = x, T2 (x) = 2x2 − 1, T3 (x) = 4x3 − 3x, T4 (x) =

10


8x4 − 8x2 + 1 gives
Φ(1) = Sd1 ,
S 2 −S

2
1
,
Φ(1,1) = d(d−1)

Φ(2) = 2S2d−d ,

Φ(1,1,1,1) =

2 +d
Φ(4) = 8S4 −8S
,
d

1 −(2S3 −S1 )
Φ(2,1) = (2S2 −d)S
,
d(d−1)

)S1 −(4S4 −3S2 )
Φ(3,1) = (4S3 −3S1d(d−1)
,

Φ(1,1,1) =

1
Φ(3) = 4S3 −3S
,
d

S13 −3S2 S1 +2S3
d(d−1)(d−2) ,

2

−(4S4 −4S2 +d)
Φ(2,2) = (2S2 −d) d(d−1)
,

Φ(2,1,1) =

(2S2 −d)(S12 −S2 )−2((2S3 −S1 )S1 −(2S4 −S2 ))
,
d(d−1)(d−2)

S14 −6S12 S2 +3S22 +8S1 S3 −6S4
.
d(d−1)(d−2)(d−3)

Substituting S2 = d − 12 − S1 − S12 leaves only the 8 monomials {1, S1 , S12 , S13 , S14 , S3 , S1 S3 , S4 }.
The 8 × 8 submatrix for the rows 1, Φ(1) , Φ(2) , Φ(3) , Φ(4) , Φ(2,1) , Φ(3,1) , Φ(2,2) is invertible over
Q(d), uniquely forcing
1
E[S1 ] = − 2(d+1)
,

2

2d +1
E[S12 ] = 4(d+1)
,

2

d
E[S13 ] = − 2(d+1)
,

3

2

+6d −3
E[S14 ] = 4d16(d+1)

together with (15); shifting to Y = S1 + 12 yields (14). Direct substitution into the remaining
1
four rows Φ(1,1) , Φ(1,1,1) , Φ(2,1,1) , Φ(1,1,1,1) yields − 2d(d+1)
identically as rational functions of d
1
1
1
(corresponding to the 4 linear syzygies induced by Qd = 0, e.g. 2d(d−1)
+ d−1
Φ(1) + d−1
Φ(2) +
1
2
Φ(1,1) ≡ 0). Equivalently, 2d2 +2d+1 (δ1 + (2d + 2d)µ) matches all degree-≤ 4 trigonometric
moments of the uniform Haar measure on Td .
Proof of Theorem 3. The lower bound Tdisc (B1d (4)) ≥ |B1d (2)| = 2d2 + 2d + 1 holds for every
d ≥ 1 by self-convolution of 1B d (2) . We prove the matching upper bound across all d ≥ 1 in four
1
exhaustive cases.
Case 1: d ∈ {1, 2}. Both B11 (2) (|B11 (2)| = 5) and B12 (2) (|B12 (2)| = 13) tile Zd by lattice
translations (generated by (5) and {(3, 2), (−2, 3)}), so Tdisc (B1d (4)) = |B1d (2)|.
Case 2: d = 3. Appendix A (Table 4) prints verbatim K = 7 exact rational points xk ∈ Ω3 ∩Q3
3
and positive rational weights
k ∈ Q>0 solving all 10 nonzero B3 -orbit equations of B1 (4) with
Pα
7
exact 0/1 residual and 1 + k=1 αk = 25.
Case 3: 4 ≤ d ≤ 159. For every d ≥ 4, Ωd contains the exact rational base point p0 with
coordinate multiplicities (+1)(d−3)/2 , (−1)(d−3)/2 , (− 56 )2 , 01 (odd d) or (+1)(d−4)/2 , (−1)(d−2)/2 ,
(+ 56 )2 , 01 (even d). For any rational base point q ∈ Ωd and rational target v ∈ Qd (written over
a common multiplicity refinement (qi , vi , mi ) with wi := vi − qi ), the chord q + tw intersects
Qd = 0 at t = 0 and at the exact rational parameter
P
X
X
(2S1 (q) + 1)W1 + 2 i mi qi wi
t = −
,
W
:=
m
w
,
W
:=
mi wi2 .
1
i
i
2
2
W1 + W2
i
i
First projecting p0 toward the constant-coordinate roots u± (d) of Qd (u, . . . , u) = 0 produces
two opposite interior rational base points p+ , p− ∈ Ωd ; transverse chord projection from p−
(for S1 ≥ 0) and p+ (for S1 < 0) toward 2-valued and sparse targets then yields, via exact
rational 8 × 8 linear inversion of Lemma 10, K = 8 rational points on Ωd ∩ Qd and strictly
positive rational weights α1 , . . . , α8 ∈ Q>0 solving all 11 orbit equations with 0/1 residual for
every integer 4 ≤ d ≤ 159. All 156 exact certificates are archived in thm3 lee balls d4 to
159.json and certified with zero floats in src/verify zero float.py (with d ∈ {4, 5, 6} also
kernel-checked by rfl in Lean 4.36.0).

11


Case 4: All d ≥ 160 (closed-form 8-point analytic dual measure). By Lemma 10, it
suffices to exhibit an explicit 8-point probability measure µ on Ωd satisfying (14)–(15).
Step 4a (Exact 4-node marginal law for Y = S1 + 21 ). Define
r
√
d
2d2 + d + 1
2d2 + 2d + 1
d3
a :=
,
b :=
,
P :=
,
Q
:=
,
2
4d
(d + 1)(d2 + d + 1)
(d + 1)(d2 + d + 1)
d
with weights p+ = p− := P2 at Y = ±a and q± := Q2 ± 4(d+1)b
at Y = ±b. Direct rational algebra
2

d(4d +2d+1)
d
4
4
confirms P + Q = 1, a2 P + b2 Q = d(2d+1)
4(d+1) , a P + b Q =
16(d+1) , (q+ − q− )b = 2(d+1) , and
2

+d+1
(q+ − q− )b3 = 2d8(d+1)
, matching (14) identically. Moreover,

Q2 b2 −

d2
d2 (2d2 + 2d + 1)(d3 − d2 − 1)
=
> 0
4(d + 1)2
4(d + 1)2 (d2 + d + 1)2

(∀d ≥ 2),

so p± , q± > 0. On Ωd , S2 = d − 14 − Y 2 takes the closed-form values S2,a := 3d−1
at Y = ±a
4
2d2 −2d−1
d
1
1
and S2,b :=
= 2 − 2 − 4d at Y = ±b.
4d
Step 4b (Exact 2-valued and sparse fiber vectors). Given any (s, S2 ) with V := S2 − s2 /d > 0,
d
any integer k ∈ {1, . . . , d − 1}, and σ ∈ {+1, −1}, let x(s,
q S2 ; k, σ) ∈ R have k coordinates equal

dV
to u1 and d − k coordinates equal to u2 , where ∆ := k(d−k)
, u2 := s−σk∆
, and u1 := u2 + σ∆.
d
Direct algebraic expansion verifies S1 = s, S2 = S2 , and

S3 =

s3
3s
d − 2k
+ V + σp
V 3/2 ,
2
d
d
dk(d − k)

(16)

S4 =

6s2
4s(d − 2k) 3/2 
s4
(d − 2k)2  V 2
p
+
V
+
σ
.
V
+
1
+
d3
d2
k(d − k) d
d dk(d − k)

(17)

Similarly, for any (s, S2 ) with |s| + 3 < S2 < d − 5, let p := ⌊s + 12 ⌋ (so δ1 := s − p ∈ [− 12 , 12 )),
let n ∈ {⌊S2 − 14 ⌋, ⌊S2 − 41 ⌋ − 1} have the same parity as p (so δ2 := S2 − n ∈ [ 14 , 94 )), and define
q
h 3
1
r :=
δ2 − δ12 ∈ 0, .
(18)
2
4
n−p
Define the sparse vector xsp (s, S2 ) ∈ [−1, 1]d to have n+p
2 entries +1,
2 entries −1, one
entry δ1 , two entries +r, two entries −r, and d − n − 5 entries 0. Direct summation yields
S1 = s, S2 = n + δ12 + 4r2 = S2 , S3 (xsp ) = s − δ1 (1 − δ12 ) (hence |S3 (xsp ) − s| ≤ 83 ), and
S4 (xsp ) = n + δ14 + 4r4 ≥ S2 − 94 .
Step 4c (Explicit rational inequality chain for all d ≥ 160). At Y = ±a (sa± = ±a − 12 ),
place a single point each: xa± := x(sa± , S2,a ; ⌊d/2⌋, +1) with weights p± . Setting


1
P
−
S3 (xa+ ) + S3 (xa− ) ,
2(d + 1)
2
2

6d − 2d + 3 P
RS1 S3 :=
−
sa+ S3 (xa+ ) + sa− S3 (xa− ) ,
16(d + 1)
2
2

6d + 6d − 5 P
−
S4 (xa+ ) + S4 (xa− ) ,
RS4 :=
16(d + 1)
2
RS3 := −

tgt
tgt
equations (15) hold if the conditional averages (S3,b±
, S4,b
) on the two fibers Y = ±b (sb± =
tgt
tgt
tgt
tgt
tgt
1
±b − 2 ) satisfy q+ S3,b+ + q− S3,b− = RS3 , q+ sb+ S3,b+ + q− sb− S3,b−
= RS1 S3 , and S4,b
= RS4 /Q.
1
Adding 2 times the first equation to the second gives the explicit closed-form solution
tgt
S3,b±
=

RS1 S3 + 12 RS3 
1 
RS3 ±
.
2q±
b
12


On each fiber Y = ±b, set k := ⌊ 2d
⌋ and take the three points P± := x(sb± , S2,b ; k, ±1) and
√5
√
Psp := xsp (sb± , S2,b ). Write ρ := d ≥ 160 > 12.649. Every inequality below holds for all
d ≥ 160 by direct arithmetic:
1
1. Parameter bounds: Since (d + 1)(d2 + d + 1) = d3 + 2d2 + 2d + 1, we have P < d2 ≤ 80
ρ
ρ
79
d
1
1
1
2
and Q = 1 − P > 1 − d ≥ 80 . Since b2 = 2 + 4 + 4d , we have √2 < b < √2 + 4 (as
ρ
1
d
( √ρ2 + 14 )2 = d2 + 2√
+ 16
< 2√12d ≤ 2√1320 < 0.0280, giving
> b2 ). Hence 0 < 4(d+1)b
2

0.465 <

79
1
− 0.0280 < q± < + 0.0280 < 0.529.
160
2

2. Cube membership (|xj | < 1 for all
q 8 points): On Y = ±a, m = ⌊d/2⌋ satisfies m(d − m) ≥

|
d2 −1
3d2
and Va < 3d
< 1.733 and max(|u1 |, |u2 |) ≤ |sa±
+ d−m
4
4 , so ∆a <
d
d ∆a ≤
d2 −1
ρ+1
161
63
< 0.916 < 1. On Y = ±b, k = ⌊2d/5⌋ satisfies 160
≤ kd ≤ 52 and Vb < d2 ,
2d + 320 · 1.733
q
√
1/2
97
giving ∆b < (63/160)(97/160)
+ 160
< 1.448 and max(|u1 |, |u2 |) ≤ ρ/ 2+3/4
·1.448 < 0.940 < 1.
d
For Psp , |δ1 | ≤ 12 , r < 43 , and |p| < ρ + 1 < d2 − 3 < n < d2 < d − 5.

3. Target fiber bounds: From (16) on xa± (with |sa± | ≤ 0.54ρ, Va < 3d
4 , d−2m ≤ 1), |S3 (xa± )| ≤
(0.54ρ)3
3d
3/2 < 1.5 ρ, while trivially 0 ≤ S (x ) ≤ S
+ 94 (0.54ρ) + √d23 −d ( 3d
4 a±
2,a < 4 . Using
4 )
d2
P < d2 therefore gives:

1
2
1
3
+ · 1.5 ρ ≤
+
< 0.241 < 0.35,
2(d + 1) d
322 12.649


2
2 −2d+3
≤
· (0.54ρ) · (1.5ρ) = 1.62 =⇒ RS1 S3 ∈ 38 d − 2.2, 38 d + 1.7 ,
RS1 S3 − 6d16(d+1)
d


3
RS4 
tgt
=
RS4 ∈ 8 d − 1.51, 83 d =⇒ S4,b
∈ 0.3655 d, 0.3798 d ,
Q
|RS3 | ≤

2

2

−2d+3
+6d−5
where we used 6d16(d+1)
∈ [ 38 d − 12 , 38 d], 6d16(d+1)
∈ [ 38 d − 0.01, 38 d], and

RS4
Q

> RS4 ≥
3d/8
30
(0.375 − 1.51
160 )d = 0.3655625 d > 0.3655 d together with 79/80 = 79 d < 0.3798 d. Substituting
these bounds with q± ∈ [0.465, 0.529] and b ∈ ( √ρ2 , √ρ2 + 14 ) into the explicit formula for
tgt
S3,b±
yields
√
(0.375 d − 2.4)/(ρ/ 2 + 1/4) − 0.35
> 0.441 ρ,
≥
2 · 0.529
√
(0.375 d + 1.9)/(ρ/ 2) + 0.35
tgt
±S3,b±
≤
< 0.619 ρ
2 · 0.465
tgt
±S3,b±

(since the lower ratio is strictly increasing and the upper ratio strictly decreasing in ρ ≥

√

160).

tgt
tgt
4. Strict 2D triangle containment (S3,b±
, S4,b
) ∈ int(conv{P+ , P− , Psp }): Write (x± , y± ) :=
tgt
tgt
(S3 (P± ), S4 (P± )), (x0 , y0 ) := (S3 (Psp ), S4 (Psp )), and (xt , yt ) := (S3,b±
, S4,b
). Since s2b± /d ≤
( √ρ2 + 34 )2 /d < 0.60, we have Vb = S2,b − s2b± /d ∈ [ d2 − 1.11, d2 ] ⊂ [0.493 d, 0.5 d]. With kd ∈
2
(17/80)2
63 2
1 17
√d−2k < 0.4352 and 1 + (d−2k)
[ 160
, 5 ] and d−2k
≤ 1 + (63/160)(97/160)
<
d ∈ [ 5 , 80 ], we have
k(d−k)
k(d−k)
1.1892. Using |sb± | ≤ ( √12 + 4√3160 )ρ < 0.767 ρ, the cross-term in (17) is bounded by
s4b±
6s2b± Vb
4·0.767·0.4352
√
ρ
<
0.48
ρ
while
< 0.36
3 +
160 + 1.80 < 2, so (17) gives
d
d2
2 2


1.1892
0.48
2 
d + 0.48 ρ + 2 ≤ 0.2973 +
+
d
4
12.649 160
< 0.348 d < 0.3655 d ≤ yt ,
d
3d
d
9
yt ≤ 0.3798 d < 0.48125 d =
−
≤
− 3 < S2,b − ≤ y0 .
2 160
2
4

max(y+ , y− ) ≤

13


−yt
∈ (0, 1). By Cauchy–Schwarz,
For the horizontal cross-section at height yt , let α± := yy00−y
±
2
2
2
y± ≥ S2,b /d ≥ Vb /d ≥ (0.493) d, so y0 − y± ≤ (0.5 − 0.4932 )d < 0.257 d, whence α± ≥
(0.48125−0.3798)d
> 0.394. Writing x± = C ± W from (16), the half-width satisfies
0.257 d

1/5 (0.493 d)3/2
0.4933/2
√
d > 0.1413 d.
W ≥ p
=
ρ
6
6/25
s3b±
3s Vb
+ b±
, and xt all carry the sign
d
d2
3
s
3s
b± d
of sb± (with |sb± | ∈ [0.7071ρ − 21 , 0.7072ρ + 34 ] and | db±
2 −
d ( 2 − Vb )| < 0.3, giving
|x0 |, |C| > 0.619 ρ ≥ |xt |), we have |x0 − xt | ≤ (0.7072 − 0.441)ρ + 1.125 < 0.267 ρ + 1.2 and

Meanwhile, since x0 = sb± − δ1 (1 − δ12 ), C =

|C − xt | ≤ (1.0608 − 0.441)ρ + 1.425 < 0.620 ρ + 1.5. Therefore the horizontal crossings
xR := (1 − α+ )x0 + α+ x+ and xL := (1 − α− )x0 + α− x− satisfy


min(xR − xt , xt − xL ) ≥ 0.394 0.1413 ρ2 − 0.620 ρ − 1.5 − 0.606 0.267 ρ + 1.2
> 0.0556 ρ2 − 0.407 ρ − 1.32 =: g(ρ).
√
Because g ′ (ρ) = 0.1112 ρ − 0.407 > 0 for all ρ ≥ 4 and g( 160) > g(12.649) > 2.42 > 0,
we have g(ρ) > 2.42 > 0 for every d ≥ 160. Hence (xt , yt ) is a strictly positive convex
combination of (x+ , y+ ), (x− , y− ), and (x0 , y0 ) on both fibers Y = ±b, completing the
8-point dual measure on Ωd .
Remark 11 (Contrast with non-convex spectral Fuglede counterexamples). By Kolountzakis and Révész [16], every finite spectral subset H ⊂ Zd with orthogonal spectrum Λ =
{0, λ1 , . . . , λ|H|−1 } ⊂ Td automatically satisfies Tdisc (H − H) = |H| via the uniform dual measure
P|H|−1
d
j=1 δλj . Consequently, sparse non-convex spectral non-tilers in Z (d ≥ 3) [25, 14] already
furnish non-convex, non-tiling discrete Turán domains. Theorem 3 differs fundamentally in that
B1d (2) is a discrete convex lattice polytope resolved uniformly across all dimensions d ≥ 1, and
its dual measure uses genuinely non-uniform weights on at most 8 hyperoctahedral orbits of
{Qd = 0}.

4.2

Exact 64 × 64 SOS Disproof for the Convex Lattice Octagon T6

While every translational tile and every radius-2 discrete cross-polytope B1d (2) satisfies Tdisc (H −
H) = |H|, discrete convexity alone does not guarantee this equality. Consider the 32-point
D4 -symmetric convex lattice octagon T6 = {(i, j) ∈ {−3, . . . , 2}2 : |i + 12 | + |j + 12 | ≤ 4} ⊂ Z2
centered at (− 12 , − 21 ), whose difference set is D6 = T6 − T6 = {(a, b) ∈PZ2 : |a| ≤ 5, |b| ≤
5, |a| + |b| ≤ 8}. Any trigonometric sum-of-squares polynomial
P (θ) = r |qr (e2πiθ )|2 whose
R
factors qr are supported solely on T6 satisfies P (0) ≤ |T6 | T2 P (θ) dθ = 32 c(0) by Cauchy–
Schwarz. Thus, any positive-definite sequence on D6 exceeding |T6 | = 32 witnesses an explicit
finite-dimensional failure of the multivariate Fejér–Riesz property on T6 —showing that discrete
lattice approximations to the regular octagon can violate Tdisc (H − H) = |H| even while the
continuous limit P8 is conjectured to satisfy T (P8 ) = 2−2 vol(P8 ).
Lifting the monomial basis by one lattice shell to the 8 × 8 square Sbox = {−4, . . . , 3}2 (64
monomials) suffices to express a violating trigonometric polynomial as a strictly positive-definite
Hermitian quadratic form P (θ) = v(θ)∗ Gv(θ), where vp (θ) = e2πi⟨Sbox [p],θ⟩ , with all Fourier
coefficients outside D6 cancelling to 0/1 identically.
Proof of Theorem 4. Let G, L ∈ Q64×64 be the exact rational matrices stored in thm4 octagon
sos disproof.json, indexed by Sbox = {−4, . . . , 3}2 . Exact rational arithmetic (verified both in
verify zero float.py and in Lean 4.36.0 via thm4 sym tr P0 exact, thm4 forb zero exact,
and thm4 gersh blk0 exact–blk7 exact) establishes:
14


Figure 3: (a) Exact 0% excess for the proved non-tiling radius-2 Lee balls B1d (2) (d = 3 [10],
d = 4 [23], d = 5, 6 [11]; generalized to all d ≥ 1 in Theorem 3) contrasted against the +0.323%
SOS violation on the 32-point convex lattice octagon T6 . (b) Log-scale heatmap of the certified
SOS trigonometric polynomial P (θ) = v(θ)∗ Gv(θ) > 0 on [0, 0.5]2 for T6 − T6 , peaking at
P (0, 0) = 32.103371 > 32.
1. G is real symmetric (GT = G), L is real lower-triangular, and Tr(G) = 1.
P
2
T
2. Define c(d) :=
Sbox [p]−Sbox [q]=d Gp,q for d ∈ {−7, . . . , 7} . Because G = G, we have
c(−d) = c(d); furthermore c(0, 0) = Tr(G) = 1, and c(d) = 0 identically for every d ∈
/ D6 , so
supp(c) ⊆ D6 = T6 − T6 .
3. Let E := G − LLT . Then E = E T is real symmetric, and for every row i ∈ {0, . . . , 63}, the
exact rational Gershgorin margin satisfies
Ei,i −

X
j̸=i

|Ei,j | ≥

7487144673089
≈ 2.4957 × 10−6 > 0.
3 × 1018

For any nonzero z ∈ C64 , z ∗ (LLT )z = ∥LT z∥22 ≥ 0, while applying 2| Re(z̄i zj )| ≤ |zi |2 +
2
|z
in two mul le sq add sq and neg two mul le sq add sq) to z ∗ Ez =
Pj | (formalized
P
2
∗
64
i Ei,i |zi | +
i<j Ei,j · 2 Re(z̄i zj ) yields z Ez > 0. Thus G ≻ 0 over C , and using
c(−d) = c(d),
X
X
P (θ) =
c(d)e−2πi⟨d,θ⟩ =
c(d)e2πi⟨d,θ⟩ = v(θ)∗ Gv(θ) > 0
∀θ ∈ T2 .
d∈D6

4. Finally,

d∈D6

802584283
T
d∈D6 c(d) = P (0) = 1 G1 = 25000000 = 32.10337132 > 32 = |T6 |.

P

Figure 3 contrasts the exact 0% excess of the non-tiling Lee balls against the +0.323% SOS
violation on T6 and displays the strictly positive trigonometric landscape of P (θ) = v(θ)∗ Gv(θ).

5

Verification Architecture, Lean 4.36.0 Formalization, and
Trust Boundary

All code, exact rational certificates, unit tests, and Lean 4.36.0 proofs are archived in the
companion supplementary bundle distributed with this AIRR record (airr.science). We
separate witness discovery from three independent verification layers with an explicit trust
boundary (Table 2):

15


Table 2: Explicit formalization scope and trust boundary separating kernel-checked Lean 4.36.0
proofs, zero-float Python certification, and human-proved analytic reductions.
Verification Layer

Exact Mathematical Claims Verified

Lean 4.36.0
(Init-only)

Five symbolic integer/rational bridge lemmas (sq nonneg int, abs mul
le of abs le, two mul le sq add sq, neg two mul le sq add sq,
weightedSqSum nonneg); plus by rfl kernel checks of: (i) the P8
(h = 1/12) Chebyshev bound and rational gap 0.840845 < 430353
500000 , (ii) all
four 4 × 4 LDLT SOS identities of Theorem 2(1), (iii) exact 0/1-residual
Lee-ball proofs for d ∈ {3, 4, 5, 6}, and (iv) the complete 64 × 64
symmetry, trace, P (0), forbidden-zero, and 8-block Gershgorin checks of
Theorem 4.

Zero-float Python +
pytest/mpmath

All 9/9 Theorem 1 witnesses, both Theorem 2(1) and the anisotropic D8
Theorem 2(2) SOS/Möbius certificates, all 157 exact rational Lee-ball
certificates (3 ≤ d ≤ 159) of Theorem 3, Theorem 4, 50–100 digit
numerical cross-checks (J0 /J8 Hankel quadrature and d ≥ 160 up to
d = 104 ), and 16 adversarial tampering tests.

Human-proved
analytic layer
(Sections 2–4)

Proposition 5, Remark 6, Proposition 7, Corollary 8, the Hecke–Bochner
identity (11), the exact boundary cancellation (12) and T4 monotonicity
(clo < 2π, z1 < 2π sec2 ( π8 )), Lemma 10 and the closed-form d ≥ 160 proof
of Theorem 3, and Theorem 4’s complex Hermitian expansion
P (θ) = v(θ)∗ Gv(θ).

1. AST-audited zero-float certifier (src/verify zero float.py): Uses only the Python
standard library and self-audits its own AST to enforce 0 floating-point literals, 0 float()
calls, 0 ast.Div (/) operators, and 0 ast.Pow (**) operators. It independently enumerates
all lattice orbits for all 9 Theorem 1 witnesses, verifies both the radial and anisotropic D8
witnesses of Theorem 2 (all 5 degree-7 LDLT SOS blocks, the Möbius quadratic, and the
integer monotonicity check 2 · 520522 > 736102 ), verifies all 157 exact rational Lee-ball
certificates (3 ≤ d ≤ 159) of Theorem 3 across all 10–11 orbits with 0/1 residual, verifies
Theorem 4, and writes the SHA-256 manifest.
2. Adversarial pytest suite (tests/test certificates.py, 51/51 passing): Verifies zero
IEEE-754 floats in all six JSON certificates, validates SHA-256 checksums, cross-checks
Theorems 1–3 independently at 50–100 decimal digits with mpmath—including direct 50digit J0 and J8 Hankel transform quadrature confirming the Hecke–Bochner identity (11)
to < 10−30 , a 3000-point 2D boundary scan on R2 \ P8 , and 50-digit verification of the
closed-form d ≥ 160 Lee-ball measure for d ∈ {160, 161, 200, 500, 2000, 10000} to < 10−40 —
checks eigenvalues and 500-point torus positivity of Theorem 4’s G, and runs 16 adversarial
tampering tests.
3. Standalone Init-only Lean 4.36.0 formalization (lean/TuranDelsarteProof.lean):
Compiles with lean -DwarningAsError=true in 1m 43s CPU time with zero external
dependencies, 0 warnings, 0 sorry, and 0 native decide. All 21 declarations pass #print
axioms using only standard Lean core axioms (propext, Quot.sound, Classical.choice).

6

Discussion and Open Problems

Our results introduce exact rational anisotropic Delsarte certification for polytopes (proving
both T (P8 ) < D(P8 ) and D(B2 (1)) < D(P8 )), prove exact discrete Turán equality for the entire
infinite family of radius-2 Lee balls B1d (2) across all d ≥ 1, certify sharp sublattice upper bounds
on six non-tiling convex bodies alongside exact sublattice floors, and exhibit a 64 × 64 SOS
16


disproof for the discrete convex octagon T6 . Three concrete open problems emerge directly from
this work:
1. Higher-radius Lee balls and the continuous cross-polytope Turán conjecture: Theorem 3
resolves k = 2 for every d ≥ 1, while our numerical zero-surface diagnostics on B13 (k) for
k = 3 (63) and k = 4 (129) match |B13 (k)| to 12–14 digits. By Corollary 8, extending
our moment-reduction method to prove Tdisc (B1d (k) − B1d (k)) = |B1d (k)| along any infinite
sequence k → ∞ immediately proves that the continuous cross-polytope Od is a Turán
1
domain (T (Od ) = d!
).
2. Sharp continuous Turán and Delsarte constants for P8 : Our bounds place T (P8 ) in
[0.828427,
0.838449] and D(P8 ) in [0.885546, 0.914214]. Determining whether T (P8 ) =
√
2( 2 − 1) holds exactly—despite the discrete violation
√ on T6 —and whether higher D8 harmonic degrees push D(P8 ) to Reinhardt’s covolume 2 − 12 remain prime open problems.
3. Anisotropic B3 -harmonic Delsarte separation for the 3D octahedron O3 : Because
the in√
1
3
√
scribed sphere of O3 has radius 3 , any radial witness satisfies D(B2 (1/ 3)) ≤ √154 ≈
0.13608 < 61 ≤ T (O3 ). Extending our anisotropic harmonic SOS method to B3 -invariant
19
spherical harmonics of degree 4, 6, 8 to surpass 0.168026 (toward Minkowski’s 108
≈ 0.175926)
3
would yield unconditional Turán–Delsarte separation in R .

A

Verbatim Exact Rational Core Witnesses and SHA-256 Manifest

A.1

Theorem 2: Anisotropic D8 Coefficients and Radial 4 × 4 Gram Matrices

The 11 exact rational coefficients of the anisotropic D8 -harmonic witness faniso (Theorem 2(2))
7361
with clo = z0 = 62831
10000 and z1 = 1000 are:
1001521
13809
19953
20009
,
a1 =
,
a2 = −
,
a3 =
,
1000000
1000000
250000
500000
10599
2401
67
999
a4 =
,
a5 =
,
a6 = −
,
a7 =
,
500000
1000000
500000
1000000
16443
5441
257
b0 = −
, b1 = −
, b2 = −
,
500000000
250000000
62500000
√
P
P
3
satisfying 7k=0 ak = 1 and 7k=0 (−1)k ak = 442773
500000 = 0.885546 > 2 . Its five exact rational 4 × 4 LDLT SOS decompositions are archived in certificates/thm2 anisotropic p8
delsarte.json.
For the self-contained radial baseline frad (Theorem 2(1), cutoff z0rad = 157
25 < 2π), the exact
rational Laguerre coefficients are
a0 =

1007319
4129
1779
7703
, c1 =
,
c2 = −
, c3 =
,
1000000
100000
20000
250000
14379
689
479
99
c4 =
, c5 = −
, c6 = −
, c7 =
,
1000000
200000
200000
100000
P
P
satisfying 7k=0 ck = 1 and 7k=0 (−1)k ck = 430353
500000 = 0.860706, and Table 3 prints verbatim all
40 exact rational upper-triangular entries of its four symmetric positive-definite 4 × 4 Gram
matrices Q0 , Q1 , Q′0 , Q′1 .
c0 =

A.2

Theorem 3: Verbatim K = 7 Exact Rational Proof of Tdisc (B13 (2) − B13 (2)) =
25

Table 4 lists all seven exact rational Chebyshev nodes xk ∈ [−1, 1]3 ∩ Q3 satisfying Q3 (xk ) =
2(xk,1 + xk,2 + xk,3 )2 + 2(x2k,1 + x2k,2 + x2k,3 ) + 2(xk,1 + xk,2 + xk,3 ) − 5 = 0 and their exact positive
17


Table 3: Verbatim exact rational upper-triangular entries of the four symmetric 4 × 4
Gram matrices Q0 , Q1 , Q′0 , Q′1 certifying the radial baseline Theorem 2(1). Each matrix
has four strictly positive leading principal minors; exact LDLT factors are archived in
thm2 delsarte separation.json and TuranDelsarteProof.lean.
(i, j)

Q0 (for p̂(z))

Q1 (for z-term of p̂(z))

(0, 0)
(0, 1)
(0, 2)
(0, 3)
(1, 1)
(1, 2)
(1, 3)
(2, 2)
(2, 3)
(3, 3)

430353/500000
−4593463/240000000
−138663459/10000000000
15037/31250000
49122253/5000000000
−11408651/10000000000
6114967/210000000000
11730311/26250000000
−2083783/150000000000
118189/270000000000

35575663/120000000
−101950647/5000000000
−26487489/10000000000
22530079/210000000000
509143/50000000
−49212883/42000000000
1118273/37500000000
8716283/37500000000
−451883/67500000000
11/56000000

(i, j)

Q′0 (for −p( 157
+ w))
25

Q′1 (for w-term of −p( 157
+ w))
25

(0, 0)
(0, 1)
(0, 2)
(0, 3)
(1, 1)
(1, 2)
(1, 3)
(2, 2)
(2, 3)
(3, 3)

75577779025356089/6152343750000000000
−105476282159/1464843750000000
−3366463247/195312500000000
−113832401/39375000000000
37028844850137/781250000000000
9771277099/39375000000000
−92320899/350000000000
42476491/350000000000
−250543/25000000000
564821/270000000000

3608142348386989/5859375000000000
5419559630503/195312500000000
−25047075013/19687500000000
−49436257/175000000000
94868637349/39375000000000
−17852659/350000000000
−239969/12500000000
214547/25000000000
16501/135000000000
11/56000000

3
rational
P7 weights αk , solving all 10 nonzero B3 -orbit equations of B1 (4) with 0/1 residual and
1 + k=1 αk = 25.

Table 4: Complete exact rational witness proving Tdisc (B13 (2) − B13 (2)) = 25 with 0/1 residual.
k

Exact rational node xk ∈ {Q3 = 0} ∩ [−1, 1]3

1 (0, − 56 , − 65 )
2 ( 12 , 21 , 0)
3 (− 14 , − 34 , − 34 )
4 ( 56 , 21 , − 23 )
3
5 ( 25
26 , 0, − 26 )
2
17
6 ( 3 , − 18 , − 17
18 )
11
9
,
,
−
7 ( 29
30 30
10 )
P7
Total 1 + k=1 αk

A.3

Exact rational weight αk

Decimal

118891234651307/350623813244992
17544781173729/7155588025408
4623323902144/1006254566073
8694153453141/3130569761116
3233470442666321/788903579801232
1725044036679/447224251588
4602983908750/782642440279

0.339085
2.451899
4.594587
2.777179
4.098689
3.857224
5.881337

25/1

25.000000

Certificate Integrity Manifest (SHA-256) and Independent Reproduction

All six exact rational certificates are distributed with this record under certificates/, together
with the zero-float stdlib certifier, the 51-test adversarial suite, and the standalone Init-only
Lean 4.36.0 formalization. Independent verification requires three commands:
 python3 src/python/verify zero float.py (Python stdlib only; 0 floats);
 pytest -q tests/test certificates.py (51 numerical and adversarial checks);
 lean -DwarningAsError=true src/lean/TuranDelsarteProof.lean (Lean 4.36.0).

18


b390402cc70c4a3b0ac9a10ef2b52f02a6d28f19c4023f2d153b1daa3bb57ff8
1ecac4acc6fcea79c66d0d804c477c5c6ab533f085d93a9ec25ab36f30d735e2
00a55e4d9d336f6ab7b2d3ca6922824b54806acc69fc91d52bbe5d97b43ccf8b
9864a75db08c17fbe97911d18abb085cb8de7fdf70260e74fc7bcba26c73b43d
f86eec89088c15a50a4bb8b42f8796391bdac10e9ddf6e0ed390d4e69318abd3
d269ed54feaf397938dfdac528715cbeaf5dc483cb000b54a5b151f8c71628fd

thm1 continuous upper bounds.json
thm2 delsarte separation.json
thm2 anisotropic p8 delsarte.json
thm3 lee balls exact.json
thm3 lee balls d4 to 159.json
thm4 octagon sos disproof.json

References
[1] Vitalii V. Arestov and Elena E. Berdysheva. Turán’s problem for positive definite functions
with supports in a hexagon. Proceedings of the Steklov Institute of Mathematics, Suppl.
2:S20–S29, 2001.
[2] Vitalii V. Arestov and Elena E. Berdysheva. The Turán problem for a class of polytopes.
East Journal on Approximations, 8(3):381–388, 2002.
[3] Ulrich Betke and Martin Henk. Densest lattice packings of 3-polytopes. Computational
Geometry, 16(3):157–186, 2000.
[4] Frederik Broucke and Szilárd Gy. Révész. Duality for the Turán problem on locally compact
Abelian groups, 2026.
[5] Henry Cohn and Noam Elkies. New upper bounds on sphere packings I. Annals of
Mathematics, 157(2):689–714, 2003.
[6] Ronald Cools and James N. Lyness. Three- and four-dimensional K-optimal lattice rules of
moderate trigonometric degree. Mathematics of Computation, 70(236):1549–1567, 2001.
[7] Nikolai M. Glazunov, A. S. Golovanov, and Alexander V. Malyshev. Proof of Minkowski’s
hypothesis about the critical determinant of the domain |x|p + |y|p < 1. Zapiski Nauchnykh
Seminarov LOMI, 151:40–53, 1986.
[8] Solomon W. Golomb and Lloyd R. Welch. Perfect codes in the Lee metric and the packing
of polyominoes. SIAM Journal on Applied Mathematics, 18(2):302–317, 1970.
[9] Dmitry V. Gorbachev. An extremal problem for periodic functions with supports in the
ball. Mathematical Notes, 69(3):313–319, 2001.
[10] Sylvain Gravier, Michel Mollard, and Charles Payan. On the non-existence of 3-dimensional
tiling in the Lee metric. European Journal of Combinatorics, 19(5):567–572, 1998.
[11] Peter Horak. On perfect Lee codes. Discrete Mathematics, 309(18):5551–5561, 2009.
[12] Yang Jiao, Frank H. Stillinger, and Salvatore Torquato. Optimal packings of superdisks
and the role of symmetry. Physical Review Letters, 100(24):245504, 2008.
[13] Mihail N. Kolountzakis, Nir Lev, and Máté Matolcsi. The Turán and Delsarte problems
and their duals, 2025.
[14] Mihail N. Kolountzakis and Máté Matolcsi. Complex Hadamard matrices and the spectral
set conjecture. Collectanea Mathematica, 57(Extra):281–291, 2006.
[15] Mihail N. Kolountzakis and Szilárd Gy. Révész. On a problem of Turán about positive
definite functions. Proceedings of the American Mathematical Society, 131(11):3423–3430,
2003.
[16] Mihail N. Kolountzakis and Szilárd Gy. Révész. Turán’s extremal problem for positive
definite functions on groups. Journal of the London Mathematical Society, 74(2):475–496,
2006.
19


[17] Nir Lev and Máté Matolcsi. The Fuglede conjecture for convex domains is true in all
dimensions. Acta Mathematica, 228(2):385–420, 2022.
[18] Niklas Miller. Lattices and Packings of Convex Bodies. PhD thesis, Aalto University, 2025.
[19] Hermann Minkowski. Dichteste gitterförmige Lagerung kongruenter Körper. Nachrichten
von der Gesellschaft der Wissenschaften zu Göttingen, pages 311–355, 1904.
[20] Karel A. Post. Nonexistence theorems on perfect Lee codes over large alphabets. Information
and Control, 29(4):369–380, 1975.
[21] Karl Reinhardt. Über die dichteste gitterförmige Lagerung kongruenter Bereiche in der
Ebene und eine besondere Art konvexer Kurven. Abhandlungen aus dem Mathematischen
Seminar der Universität Hamburg, 10:216–230, 1934.
[22] Carl Ludwig Siegel. Über Gitterpunkte in konvexen Körpern und ein damit zusammenhängendes Extremalproblem. Acta Mathematica, 65:307–323, 1935.
[23] Simon Špacapan. Non-existence of face-to-face four-dimensional tiling in the Lee metric.
European Journal of Combinatorics, 28(1):127–133, 2007.
[24] Sergei B. Stechkin. An extremal problem for trigonometric series with nonnegative coefficients. Acta Mathematica Academiae Scientiarum Hungaricae, 23:289–291, 1972.
[25] Terence Tao. Fuglede’s conjecture is false in 5 and higher dimensions. Mathematical Research
Letters, 11(2):251–258, 2004.

20
