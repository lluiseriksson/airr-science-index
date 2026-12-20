# Beating the Lattice-Packing Upper Bound for Turan's Extremal Problem on Non-Tiling Convex Bodies via Exact Finite-Group Poisson Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0K6KDFDE9G84ZSMN/](https://airr.science/papers/ARR-2026-0K6KDFDE9G84ZSMN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0K6KDFDE9G84ZSMN/ARR-2026-0K6KDFDE9G84ZSMN-v1.pdf](https://airr.science/papers/ARR-2026-0K6KDFDE9G84ZSMN/ARR-2026-0K6KDFDE9G84ZSMN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0K6KDFDE9G84ZSMN` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Analysis, math.MG, Optimization and Control
- **Keywords:** Turan extremal problem, positive definite functions, Poisson summation, finite-group duality, convex bodies, lattice packing, regular octagon, regular octahedron, Pell approximation, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260k6kdfde9g84zsmn.v1](https://n2t.net/ark:/77985/a1arr20260k6kdfde9g84zsmn.v1)

## How to Cite

> Lluis Eriksson (2026). Beating the Lattice-Packing Upper Bound for Turan's Extremal Problem on Non-Tiling Convex Bodies via Exact Finite-Group Poisson Duality. AIRR.SCIENCE, ARR-2026-0K6KDFDE9G84ZSMN (v1). https://airr.science/papers/ARR-2026-0K6KDFDE9G84ZSMN/

```bibtex
@article{arr_2026_0k6kdfde9g84zsmn,
  author  = {Lluis Eriksson},
  title   = {{Beating the Lattice-Packing Upper Bound for Turan's Extremal Problem on Non-Tiling Convex Bodies via Exact Finite-Group Poisson Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0K6KDFDE9G84ZSMN (v1)},
  url     = {https://airr.science/papers/ARR-2026-0K6KDFDE9G84ZSMN/},
}
```

## Abstract

For a centrally symmetric open bounded convex body Omega in R^d, Turan's extremal constant T(Omega) = sup { int_Omega f(x) dx: f in C(R^d) positive definite, supp(f) subseteq cl(Omega), f(0)=1 } satisfies the classical sandwich vol(Omega/2) <= T(Omega) <= Delta(Omega), where Delta(Omega) is the optimal lattice-packing determinant of Omega/2. While T(Omega) = vol(Omega/2) is known for translational tiles and Euclidean balls (Siegel 1935; Gorbachev 2001; Kolountzakis-Revesz 2003), to the best of our knowledge no explicit rigorous upper bounds strictly below Delta(Omega) have previously been certified for classical non-tiling, non-Euclidean convex bodies such as the regular octagon P_8, 3D regular octahedron B_1^3, regular dodecagon P_12, or 2D l_4-ball B_4^2. Building on LCA Turan duality (Kolountzakis-Revesz 2006; Broucke-Revesz 2026), we develop exact finite-group Poisson duality: any L-periodic even weight c: Lambda/L -> R vanishing on (Lambda cap Omega) \ {0} with c(0)=1 and nonnegative finite DFT c_hat >= 0 yields an exact, aliasing-free upper bound T(Omega) <= det(L)/c_hat(0). We prove refinement monotonicity, strong finite-group LP duality under L cap 2*Omega = {0}, asymptotic completeness T_FG(Omega; Lambda_n, L_n) -> T(Omega), and an outer-hull discretization obstruction T_FG(Omega; Lambda, L) >= vol(Omega'/2) ruling out m=5 on (1/m)Z^2 for both P_8 (barrier 23/25 > sqrt(2)-1/2) and P_12 (barrier 1-(1+sqrt(3))/25 > sqrt(3)/2) across all L >= 2 while Pell/Diophantine alignments (m=12 via 17^2 - 2*12^2 = 1 for P_8; m=15 for P_12) collapse the hull defect. Using AST-audited zero-float exact-Q separable integer interval DFT verification and 30 standalone pure-Init Lean 4.36.0 theorems (including full Lean kernel verification of exterior membership, 12-term cosine Taylor enclosures, and all 120 interval DFT orbits for the 96-orbit compact P_8 witness printed verbatim in Appendix A), we certify: T(P_8) <= 9000657/10640962 ~ 0.845850 < 423/500 < sqrt(2)-1/2 (79.69% of gap closed; compact witness 26728/30085 < 889/1000), T(B_1^3) <= 6751134/39728009 ~ 0.169934 < 17/100 < 19/108 (64.71% of Minkowski's gap closed), T(P_12) <= 3600288/4284515 ~ 0.840302 < 841/1000 < sqrt(3)/2 (41.37% closed), and T(B_4^2) <= 12000924/12408145 ~ 0.967181 < 121/125 < sqrt(sqrt(6)-3/2) (15.27% closed).

## Full Text

AIRR.SCIENCE · ARR-2026-0K6KDFDE9G84ZSMN v1 [math.CA] 13 Dec 2026

Beating the Lattice-Packing Upper Bound for Turán’s
Extremal Problem on Non-Tiling Convex Bodies via
Exact Finite-Group Poisson Duality
Lluis Eriksson
Independent Researcher, Eriksson Lab (airr.science)
lluis@airr.science

December 10, 2026

Abstract
is

For a centrally symmetric open bounded convex body Ω ⊂ Rd , Turán’s extremal constant
T (Ω) := sup

Z


f (x) dx : f ∈ C(R ) positive definite, supp(f ) ⊆ Ω, f (0) = 1 ,
d

Ω

which satisfies the classical sandwich vol(Ω/2) ≤ T (Ω) ≤ ∆(Ω), where ∆(Ω) = inf{det L :
L∩Ω = {0}} is the optimal lattice-packing determinant of Ω/2. While equality T (Ω) = vol(Ω/2)
is known for translational tiles and Euclidean balls (Siegel 1935; Gorbachev 2001; Kolountzakis–
Révész 2003), to the best of our knowledge no explicit rigorous upper bounds strictly below
the packing barrier ∆(Ω) have previously been certified for classical non-tiling, non-Euclidean
convex bodies such as the regular octagon, regular octahedron, regular dodecagon, or ℓ4 -disk.
Building on the finite-group and locally compact Abelian (LCA) duality frameworks of
Kolountzakis–Révész (2006) and Broucke–Révész (2026), we develop exact finite-group Poisson
duality: for any lattice pair L ⊂ Λ ⊂ Rd with L ∩ Ω = {0}, every L-periodic even weight
c : Λ/L → R vanishing on (Λ ∩ Ω) \ {0} with c(0) = 1 and nonnegative finite discrete Fourier
transform b
c ≥ 0 on L∗ /Λ∗ yields an exact, aliasing-free upper bound T (Ω) ≤ det(L)/b
c(0).
We prove refinement monotonicity, finite-group strong LP duality (under L ∩ 2Ω = {0}),
and asymptotic completeness: limn→∞ TFG (Ω; Λn , Ln ) = T (Ω) whenever mesh(Λn ) → 0,
mesh(L∗n ) → 0, and Ln ∩ 2Ω = {0}. We further prove an outer-hull discretization obstruction
showing TFG (Ω; Λ, L) ≥ vol(Ω′ /2) for any symmetric convex Ω′ ⊇ Ω sharing Λ∩Ω. On Cartesian
1 2
meshes m
Z , this rules out m = 5 for both the regular octagon P8 (barrier 23/25 = 0.92 >
√
∆(P8 )) and the regular dodecagon P12 (barrier 1 − (1 + 3)/25 ≈ 0.8907 > ∆(P12 )) across all
periods L ≥ 2, while Diophantine/Pell-aligned denominators (m = 12 via 172 − 2 · 122 = 1 for
P8 , and m = 15 for P12 ) collapse the outer-hull defect.
Using AST-audited zero-float exact-Q separable integer interval DFT certification together
with 30 standalone pure-Init Lean 4.36.0 theorems (including full Lean kernel verification of
exterior membership, 12-term cosine Taylor enclosures, and all 120 interval DFT positivity
checks for the 96-orbit compact octagon witness reproduced verbatim in Appendix A), we
establish certified Turán upper bounds strictly below ∆(Ω) for four classical non-tiling convex
bodies:
√
1. Regular octagon P8 ⊂ R2 (packing barrier ∆(P8 ) = 2 − 1/2 ≈ 0.914214, Reinhardt
1934 / Fejes Tóth 1950): T (P8 ) ≤ 9000657/10640962
≈ 0.845850 < 423/500, closing
√
79.69% of the gap to vol(P8 /2) = 2( 2 − 1) ≈ 0.828427 (plus the Lean-kernel-verified
96-orbit witness T (P8 ) ≤ 26728/30085 < 889/1000).
2. 3D regular octahedron B13 ⊂ R3 (lattice-packing barrier ∆(B13 ) = 19/108 ≈ 0.175926,
Minkowski 1904): T (B13 ) ≤ 6751134/39728009 ≈ 0.169934 < 17/100, closing 64.71% of
the gap to vol(B13 /2) = 1/6.

1


√
3. Regular dodecagon P12 ⊂ R2 (packing barrier ∆(P12 ) = 3/2 ≈ 0.866025): T (P12 ) ≤
3600288/4284515
≈ 0.840302 < 841/1000, closing 41.37% of the gap to vol(P12 /2) =
√
3(2 − 3) ≈ 0.803848.
4. 2D ℓ4 -ball B42 ⊂ R2 (smooth
q√ strictly convex non-polygonal body; closed-form critical
2
determinant ∆(B4 ) =
6 − 3/2 ≈ 0.974418, Glazunov–Golovanov–Malyshev 1986):
2
T (B4 ) ≤ 12000924/12408145 ≈ 0.967181 < 121/125, closing 15.27% of the gap to
vol(B42 /2) = Γ(5/4)2 /Γ(3/2) ≈ 0.927037.

1

Introduction

Let Ω ⊂ Rd be a centrally symmetric (Ω = −Ω), open, bounded convex body containing the origin.
Turán’s extremal problem for positive definite functions asks for the Turán constant
T (Ω) := sup

Z
Ω


f (x) dx : f ∈ C(R ) positive definite, supp(f ) ⊆ Ω, f (0) = 1 .
d

(1)

(As noted in the proof of Theorem 2.5, replacing supp(f ) ⊆ Ω by the stronger condition
supp(f ) ⊆ Ω yields the exact same supremum by (1 + ε)-dilation.) Testing (1) with the normalized autoconvolution f0 = vol(Ω/2)−1 (1Ω/2 ∗ 1Ω/2 ) gives the lower bound T (Ω) ≥ vol(Ω/2),
while
applying Poisson summation to any Ω-admissible lattice L ⊂ Rd (L ∩ Ω = {0}) yields
R
P
b
b
γ∈L∗ f (γ) = (det L)f (0) = det L. Together these produce the classical sandwich
Ω f = f (0) ≤
vol(Ω/2) ≤ T (Ω) ≤ ∆(Ω) := inf{det L : L ⊂ Rd lattice, L ∩ Ω = {0}}.

(2)

Equivalently, ∆(Ω) = vol(Ω/2)/δL (Ω/2), where δL (Ω/2) is the optimal lattice-packing density of
Ω/2. More generally, Kolountzakis and Révész [7] showed that T (Ω) ≤ vol(Ω/2)/δT (Ω/2), where
δT (Ω/2) is the optimal translational packing density. In dimension d = 2, Fejes Tóth [4] and
Rogers [13] proved that δT (K) = δL (K) for every centrally symmetric planar convex body K ⊂ R2 ;
consequently, in R2 the lattice-packing determinant ∆(Ω) (computed classically by Reinhardt [11]
for P8 , by elementary geometry for P12 , and by Glazunov–Golovanov–Malyshev [5] for B42 ) is the
sharpest upper bound obtainable from any translational packing. In R3 , Minkowski’s landmark
theorem [10] yields ∆(B13 ) = 19/108 as the optimal lattice-packing upper bound for the regular
octahedron.
When Ω/2 tiles Rd by translations (cubes, regular hexagons, and general parallelohedra),
δL (Ω/2) = 1 and (2) collapses immediately to T (Ω) = vol(Ω/2) (see also Arestov–Berdysheva [1, 2]
and Kolountzakis–Révész [7]). For Euclidean balls B2d , Siegel [14] and Gorbachev [6] proved that
T (B2d ) = vol(B2d /2) even though B2d does not tile Rd for d ≥ 2. For non-Euclidean, nontiling centrally symmetric convex bodies—such as P8 , B13 , P12 , and B42 —determining whether
T (Ω) = vol(Ω/2) remains an open problem, and to the best of our knowledge no explicit rigorous
upper bounds strictly below the classical packing barrier ∆(Ω) have previously been certified for
these four bodies.

1.1

Relation to Prior Work and Main Contributions

Finite-group discretizations and linear programming duality for Turán’s problem have a rich
lineage. Kolountzakis and Révész [7, 8] formulated Turán’s extremal problem on arbitrary locally
compact Abelian (LCA) groups, proved that spectral domains satisfy T (Ω) = vol(Ω/2), and
introduced finite-group discretizations on ZdN to compare periodic and Euclidean Turán constants
(see also Révész [12] for discrete-to-continuous approximation arguments). Most recently, Broucke
and Révész [3] established strong linear programming duality for Turán’s problem on general LCA
groups using symmetrized Wiener amalgam spaces and mild distributions as dual objects.
Within this context, the theoretical framework of Section 2 is a specialization of LCA Turán
P
duality to L-periodic lattice measures µ = x∈Λ/L c(x)δx+L on a finite-index superlattice Λ ⊃ L.
What is genuinely new in the present work is fourfold:
2


1. Zero-error aliasing-free finite certificates with self-contained completeness (Section 2). Whereas Kolountzakis–Révész [8] and Révész [12] studied discrete-to-continuous
approximation frameworks for Turán’s problem on groups, Theorem 2.2 packages the dual
side into finite-dimensional L-periodic lattice weights c : Λ/L → R furnishing exact, nonasymptotic upper bounds T (Ω) ≤ det(L)/cb(0) directly on Rd with zero discretization or
aliasing error; Proposition 2.3 and Theorem 2.5 provide a self-contained proof of refinement
monotonicity, strong finite-group LP duality under L ∩ 2Ω = {0}, and asymptotic exactness
TFG (Ω; Λn , Ln ) → T (Ω).
2. Outer-hull discretization obstruction and arithmetic mesh alignment (Section 3).
Theorem 3.1 and Corollary 3.2 identify the exact geometric-arithmetic mechanism controlling
finite-mesh performance: TFG (Ω; Λ, L) ≥ vol(Ω′ /2) for any convex Ω′ ⊇ Ω with Ω′ ∩Λ = Ω∩Λ.
This proves unconditionally that Λ = 15 Z2 can never beat ∆(Ω) for either P8 or P12 at any
period L ≥ 2, while Pell/Diophantine denominators (m = 12 for P8 via 172 − 2 · 122 = 1;
m = 15 for P12 ) collapse the outer-hull defect.
3. First certified sub-packing Turán bounds for four classical non-tiling
q√bodies
2
(Sections 4–5). We derive the closed-form critical determinant ∆(B4 ) =
6 − 3/2
for the diagonal affine-regular hexagon lattice of Glazunov–Golovanov–Malyshev [5] and
certify exact rational upper bounds strictly below ∆(Ω) for P8 (79.69% of the gap closed),
B13 (64.71%), P12 (41.37%), and B42 (15.27%). These bounds improve the trivial packing
upper bound T (Ω) ≤ ∆(Ω) (the classical packing theorems of Reinhardt and Minkowski
themselves remain, of course, exact for lattice packing) while narrowing the open interval
[vol(Ω/2), T (Ω)].
4. Zero-float exact-Q certification plus full Lean 4.36.0 kernel DFT verification of
an in-PDF witness (Section 6, Appendix A). All five rational certificates are verified by
an AST-audited zero-float separable integer interval DFT checker. In addition, the complete
96-orbit compact octagon witness (m = 7, L = 4, N = 28, printed verbatim in Appendix A)
is verified end-to-end inside the pure-Init Lean 4.36.0 kernel (CompactP8Cert.lean)—
including exterior membership, orbit sum 180510, 12-term cosine Taylor enclosures, and
strict positivity of all 120 separable interval DFT orbits on Z228 —with zero sorryAx, zero
Lean.ofReduceBool, and zero Lean.trustCompiler.

2

Exact Finite-Group Poisson Duality and Asymptotic Completeness

We use the Fourier transform convention fb(ξ) = Rd f (x)e−2πiξ·x dx. For a full-rank lattice
L ⊂ Rd , its dual lattice is L∗ = {γ ∈ Rd : γ · ℓ ∈ Z ∀ℓ ∈ L}, and its covering radius (mesh)
is mesh(L) := supx∈Rd inf ℓ∈L ∥x − ℓ∥2 . For a nested pair of full-rank lattices L ⊂ Λ ⊂ Rd , the
quotient G = Λ/L is a finite Abelian group of order |G| = det(L)/ det(Λ), with Pontryagin dual
b∼
G
= L∗ /Λ∗ via the pairing ⟨γ + Λ∗ , x + L⟩ = e2πiγ·x .
For any function c : Λ/L → R, its finite discrete Fourier transform on L∗ /Λ∗ is
R

cb(γ) :=

c(x) e−2πiγ·x

X

(γ ∈ L∗ /Λ∗ ).

(3)

x∈Λ/L

When c is even (c(−x) = c(x)), cb(γ) =

x∈Λ/L c(x) cos(2πγ · x) is real-valued.

P

Lemma 2.1 (Boundary vanishing and absolute Poisson summation). Let Ω ⊂ Rd be a centrally
symmetric open bounded convex body containing 0, let L ⊂ Rd be any full-rank lattice, and let
f ∈ C(Rd ) be a continuous positive definite function with supp(f ) ⊆ Ω. Then:
(a) f (x) = 0 for every x ∈ Rd \ Ω (including every boundary point x ∈ ∂Ω).
3


(b) fb ∈ L1 (Rd ), fb(ξ) ≥ 0 for all ξ ∈ Rd , and

P

(c) For every x ∈ Rd , the finite sum FL (x) :=
convergent series

P

X

f (x + ℓ) =

ℓ∈L

γ∈L∗ f (γ) < ∞.

b

ℓ∈L f (x + ℓ) equals the absolutely and uniformly

1 X b
f (γ) e2πiγ·x .
det L γ∈L∗

(4)

Proof. For (a), let x ∈ ∂Ω. Since 0 ∈ Ω and Ω is open and convex, for every ε > 0 we
have (1 + ε)x ∈
/ Ω: indeed, if (1 + ε)x ∈ Ω, then taking an open ball Br (0) ⊆ Ω would place
1
ε
1
ε
x = 1+ε
(1 + ε)x + 1+ε
Ω + 1+ε
· 0 inside the open set 1+ε
Br (0) ⊆ Ω, contradicting x ∈ ∂Ω. Because
supp(f ) ⊆ Ω, we have f ((1 + ε)x) = 0 for all ε > 0, so f (x) = limε↓0 f ((1 + ε)x) = 0 by continuity.
For (b) and (c), since f ∈ Cc (Rd ) is continuous, compactly supported, and positive definite,
Bochner’s theorem implies fb ∈ L1 (Rd ) and fb(ξ) ≥ 0 everywhere (see [7]). Because supp(f ) is
P
compact and L is discrete, the periodization FL (x) = ℓ∈L f (x + ℓ) is a locally finite sum and
therefore defines a continuous function on the torus Rd /L. Its Fourier coefficients on Rd /L are
1
aγ :=
det L

Z
Rd /L

−2πiγ·x

FL (x)e

1
dx =
det L

Z
Rd

f (x)e−2πiγ·x dx =

1 b
f (γ) ≥ 0
det L

For any ε > 0, convolving FL on Rd /L with the periodic heat kernel Kε (x) =
(an approximate identity on Rd /L) yields
X

P

γ∈L∗ e

(γ ∈ L∗ ).
−ε∥γ∥22 e2πiγ·x

ε↓0

2

e−ε∥γ∥2 aγ = (FL ∗ Kε )(0) −−→ FL (0) < ∞.

γ∈L∗
2

Since aγ ≥ 0 and e−ε∥γ∥2 ↑ 1 monotonically as ε ↓ 0, the monotone convergence theorem gives
P
P
2πiγ·x converges absolutely and uniformly on Rd /L to a
γ∈L∗ aγ = FL (0) < ∞. Hence
γ∈L∗ aγ e
continuous function having the same Fourier coefficients as FL , so it equals FL (x) identically for
all x ∈ Rd .
Theorem 2.2 (Exact Finite-Group Poisson Duality). Let Ω ⊂ Rd be a centrally symmetric
open bounded convex body, and let L ⊂ Λ ⊂ Rd be full-rank lattices with L ∩ Ω = {0}. Suppose
c : Λ/L → R is an even function satisfying:
(i) c(0) = 1,
(ii) c(x + L) = 0 for every x ∈ (Λ ∩ Ω) \ {0}, and
(iii) cb(γ) ≥ 0 for every γ ∈ L∗ /Λ∗ , with cb(0) > 0.
Then Turán’s extremal constant satisfies the exact, zero-error upper bound
T (Ω) ≤

det L
.
cb(0)

(5)

Consequently, defining the finite-group dual optimum
TFG (Ω; Λ, L) := inf


det L
: c satisfies (i)–(iii) ,
cb(0)


(6)

we have T (Ω) ≤ TFG (Ω; Λ, L) ≤ det L.
Proof. Let f ∈ C(Rd ) be any admissible test function in (1). For any x ∈ Λ, consider the coset
P
sum FL (x) = ℓ∈L f (x + ℓ).
• If x ∈ L, then x + ℓ ∈ L; since L ∩ Ω = {0} and f vanishes on Rd \ Ω by Lemma 2.1(a), the
only surviving term is x + ℓ = 0, giving FL (0) = f (0) = 1.
4


• If x ∈
/ L and (x + L) ∩ Ω ̸= ∅, then choosing y ∈ (x + L) ∩ Ω we have y ∈ (Λ ∩ Ω) \ {0}, so
c(x + L) = c(y + L) = 0 by hypothesis (ii).
• If (x + L) ∩ Ω = ∅, then f (x + ℓ) = 0 for all ℓ ∈ L by Lemma 2.1(a), so FL (x) = 0.
In every case, c(x + L)FL (x) = 0 for all x + L ̸= 0 + L, whereas at x + L = 0 + L we have
c(0)FL (0) = 1 · 1 = 1. Summing over the finite quotient Λ/L and substituting the absolutely
convergent identity (4) yields
1 =

X

c(x)FL (x) =

x∈Λ/L

=

X
1 X b
f (γ)
c(x)e2πiγ·x
det L γ∈L∗
x∈Λ/L

1 X b
f (γ) cb(γ mod Λ∗ ),
det L γ∈L∗

(7)

where we used c(−x) = c(x) to identify x c(x)e2πiγ·x = cb(γ mod Λ∗ ). By Lemma 2.1(b) and
hypothesis (iii), every term in (7) is nonnegative. Retaining only the γ = 0 term gives
P

1 ≥

cb(0)
cb(0) b
f (0) =
det L
det L

Z
Ω

f (x) dx.

Dividing by cb(0)/ det L > 0 and taking the supremum over f proves (5). Finally, the trivial dual
c = δ0+L satisfies (i)–(iii) with cb ≡ 1, giving TFG (Ω; Λ, L) ≤ det L.
Proposition 2.3 (Strong finite-group LP duality and refinement monotonicity). Let L ⊂ Λ ⊂ Rd
be full-rank lattices and set G = Λ/L, with canonical projection π : Λ → G.
(a) Finite-group primal–dual identity. Suppose L ∩ 2Ω = {0} (so that π is injective on
Λ ∩ Ω; in particular, this holds for L = kZd with any integer k ≥ 2 whenever Ω ⊂ (−1, 1)d ,
since 2Ω ⊂ (−2, 2)d is open). Define the discrete Turán LP on G:
(

PFG (Ω; Λ, L) := det(Λ) · max

X

φ(π(x)) : φ : G → R, φ(0) = 1,

x∈Λ∩Ω

)
b
supp(φ) ⊆ π(Λ ∩ Ω), φb ≥ 0 on G .

(8)

Then TFG (Ω; Λ, L) = PFG (Ω; Λ, L), and the maximum in (8) is attained. (More generally,
when only L ∩ Ω = {0} holds, the same strong duality holds with the primal objective written
P
over distinct cosets g∈π(Λ∩Ω) φ(g).)
(b) Refinement monotonicity. If L2 ⊆ L1 ⊂ Λ1 ⊆ Λ2 are full-rank lattices with L1 ∩ Ω = {0},
then
TFG (Ω; Λ2 , L2 ) ≤ TFG (Ω; Λ1 , L1 ).
Proof. For (a), because Ω is centrally symmetric and L ∩ 2Ω = {0}, two points x, y ∈ Λ ∩ Ω
satisfy x − y ∈ L only if x − y ∈ L ∩ (Ω − Ω) = L ∩ 2Ω = {0}, so π maps Λ ∩ Ω bijectively onto
P
P
b
π(Λ ∩ Ω) ⊆ G. Hence x∈Λ∩Ω φ(π(x)) = g∈π(Λ∩Ω) φ(g) = φ(0)
for any φ supported in π(Λ ∩ Ω).
1 P
b
Moreover, φb ≥ 0 and φ(0) = 1 imply |φ(g)| ≤ |G|
φ(γ)
=
φ(0)
= 1, so the primal feasible set
b
γ∈G
is a nonempty (containing δ0+L ) compact polytope and the maximum is attained. Symmetrizing
φ 7→ 12 (φ(g) + φ(−g)) allows restricting to even φ. By finite-dimensional LP strong duality (with
P
P
b
b
finite Parseval identity |G| g∈G c(g)φ(g) = γ∈Gb cb(γ)φ(γ)),
maximizing φ(0)
subject to φ(0) = 1,
supp(φ) ⊆ π(Λ ∩ Ω), φb ≥ 0 has optimal value equal to inf{|G|/cb(0)} over even c : G → R satisfying
c(0) = 1, c = 0 on π(Λ ∩ Ω) \ {0}, and cb ≥ 0. Multiplying by det(Λ) and using |G| det(Λ) = det(L)
yields PFG (Ω; Λ, L) = TFG (Ω; Λ, L).
5


For (b), let c1 : Λ1 /L1 → R be feasible for (Λ1 , L1 ). Define c2 : Λ2 /L2 → R by c2 (x + L2 ) =
c1 (x + L1 ) for x ∈ Λ1 and c2 (x + L2 ) = 0 for x ∈ Λ2 \ Λ1 . Clearly c2 is well-defined (since L2 ⊆ L1 ),
even, satisfies c2 (0) = 1, and vanishes on (Λ2 ∩ Ω) \ {0} (because if x ∈ Λ1 and (x + L2 ) ∩ Ω ̸= ∅
then (x + L1 ) ∩ Ω ̸= ∅, so c1 (x + L1 ) = 0). Writing x = y + ℓ with y ∈ Λ1 /L1 and ℓ ∈ L1 /L2 , we
obtain for every γ ∈ L∗2 /Λ∗2 :
cb2 (γ) =

c1 (y)e−2πiγ·y

X
y∈Λ1 /L1

(

=

X

e−2πiγ·ℓ

ℓ∈L1 /L2

[L1 : L2 ] cb1 (γ mod Λ∗1 ), γ ∈ L∗1 ,
0,
γ ∈ L∗2 \ L∗1 .

Hence cb2 (γ) ≥ 0 everywhere on L∗2 /Λ∗2 , and
det(L2 )
[L1 : L2 ] det(L1 )
det(L1 )
=
=
.
[L1 : L2 ]cb1 (0)
cb2 (0)
cb1 (0)
Taking the infimum over c1 yields TFG (Ω; Λ2 , L2 ) ≤ TFG (Ω; Λ1 , L1 ).
1 d
Remark 2.4. Proposition 2.3(b) guarantees monotonicity of TFG (Ω; m
Z , LZd ) along divisibility
chains L1 | L2 (so L2 Zd ⊆ L1 Zd ), whereas non-divisible period pairs are incomparable in
1 2
Z , 4Z2 ) = 0.871115 >
general. Consistent with this, for P8 at m = 12 we observed TFG (P8 ; 12
1 2
2
TFG (P8 ; 12 Z , 8Z ) = 0.849132 along 4 | 8, while the non-divisible period L = 6 (0.845790)
outperformed both L = 7 (0.847313) and L = 8 (0.849132).

We now prove that finite-group Poisson duality is asymptotically exact for every centrally
symmetric convex body.
Theorem 2.5 (Asymptotic Completeness). Let Ω ⊂ Rd be a centrally symmetric open bounded
convex body, and let (Ln ⊂ Λn )n≥1 be any sequence of full-rank lattice pairs satisfying Ln ∩ 2Ω =
{0} for all sufficiently large n, mesh(Λn ) → 0, and mesh(L∗n ) → 0 as n → ∞ (in particular,
Λn = m1n Zd , Ln = kn Zd with mn → ∞ and kn → ∞). Then
lim TFG (Ω; Λn , Ln ) = T (Ω).

n→∞

Proof. By Theorem 2.2, lim inf n→∞ TFG (Ω; Λn , Ln ) ≥ T (Ω). To prove the reverse inequality
lim supn→∞ TFG (Ω; Λn , Ln ) ≤ T (Ω), pass to a subsequence along which TFG (Ω; Λn , Ln ) converges
to its lim sup, denoted M ≥ T (Ω) ≥ vol(Ω/2) > 0, with Ln ∩ 2Ω = {0} for every n in the
subsequence.
For each n, by Proposition 2.3(a), let φn : Λn /Ln → R attain PFG (Ω; Λn , Ln ) = TFG (Ω; Λn , Ln ),
so |φn (y)| ≤ 1 for all y ∈ Λn /Ln . Let Vn ⊂ Rd be the Voronoi cell of Λn centered at 0 (breaking
boundary ties arbitrarily so {y +Vn : y ∈ Λn } partitions Rd up to null sets); then vol(Vn ) = det(Λn )
and diam(Vn ) ≤ 2 mesh(Λn ) → 0. Define the measurable step function
gn (x) :=

φn (y) 1y+Vn (x),

X
y∈Λn ∩Ω

and the discrete signed Radon measure µn := det(Λn )

y∈Λn ∩Ω φn (y) δy . Observe four properties:

P

1. ∥gn ∥L∞ (Rd ) ≤ 1, and for sufficiently large n we have supp(gn ) ⊆ Ω + B1 (0) =: K (a fixed
compact set), while supp(µn ) ⊆ Ω.
2.

R

Rd gn (x) dx = det(Λn )

y∈Λn ∩Ω φn (y) = TFG (Ω; Λn , Ln ) → M .

P

3. The total variation of µn is bounded uniformly by
∥µn ∥TV ≤ det(Λn )|Λn ∩ Ω| = vol


[


(y + Vn ) ≤ vol(K).

y∈Λn ∩Ω

bn (ξ) = det(Λn ) y∈Λn ∩Ω φn (y)e−2πiξ·y is uniformly Lipschitz on Rd with
Consequently, µ
Lipschitz constant LLip := 2πR vol(K), where R = supy∈Ω ∥y∥2 .
P

6


1
4. Because gn = det(Λ
(µn ∗ 1Vn ), its Fourier transform satisfies
n)

bn (ξ)
gbn (ξ) = µ

1d
Vn (ξ)
det(Λn )

(ξ ∈ Rd ).

Since Ln ∩ 2Ω = {0}, the points y ∈ Λn ∩ Ω represent distinct cosets in Λn /Ln , so for every
bn (γ) = det(Λn )φ
bn (γ mod Λ∗n ) ≥ 0. For any ξ ∈ Rd , choosing γn ∈ L∗n with
γ ∈ L∗n we have µ
∥ξ − γn ∥2 ≤ mesh(L∗n ) gives
bn (ξ) ≥ µ
bn (γn ) − LLip mesh(L∗n ) ≥ −LLip mesh(L∗n ).
µ

Meanwhile, setting rn (ξ) := 1d
Vn (ξ)/ det(Λn ) − 1, we have |rn (ξ)| ≤ 2π∥ξ∥2 diam(Vn ) and
bn (ξ)| ≤ ∥µn ∥TV ≤ vol(K) uniformly in n, so
|µ
n→∞

bn (ξ) + µ
bn (ξ) rn (ξ) ≥ −LLip mesh(L∗n ) − 2π∥ξ∥2 vol(K) diam(Vn ) −−−→ 0.
gbn (ξ) = µ

By the Banach–Alaoglu theorem applied to the closed unit ball of L∞ (K), passing to a
further subsequence we obtain g ∈ L∞ (Rd ) such that gn ⇀∗ g in L∞ (Rd ), ∥g∥L∞ (Rd ) ≤ 1, and
supp(g) ⊆ Ω (since for any compact E ⊂ Rd \ Ω, supp(gn ) ∩ E = ∅ for all large n). Testing weak-∗
convergence against 1K and against e−2πiξ·x 1K (x) yields
Z
Ω

Z

g(x) dx = lim

n→∞ Rd

gn (x) dx = M,

gb(ξ) = lim gbn (ξ) ≥ 0
n→∞

∀ξ ∈ Rd ,

where gb(ξ) ≥ 0 follows directly from the explicit lower bound in property 4.
Finally, let rin > 0 be the inradius of Ω (so Brin (0) ⊆ Ω). For any ε ∈ (0, rin ), define the
positive definite nonnegative mollifier
ψε (x) :=

(1Bε/2 (0) ∗ 1Bε/2 (0) )(x)
vol(Bε/2 (0))2

Then ψε ∈ Cc (Rd ), ψε ≥ 0, supp(ψε ) ⊆ Bε (0),

R

Rd ψε = 1, and

1\
Bε/2 (0) (ξ)

ψbε (ξ) =

.

2

vol(Bε/2 (0))

≥0

lies in L1 (Rd ) by Plancherel’s theorem. Set hε := g∗ψε . Then hε ∈ Cc (Rd ), supp(hε ) ⊆ Ω+Bε (0) ⊆
b ε = gb ψbε satisfies h
b ε ≥ 0 and h
b ε ∈ L1 (Rd ) (since gb ∈ L∞ (Rd ) and ψbε ∈ L1 (Rd )).
(1 + ε/rin )Ω, and h
Thus hε is continuous and positive definite, with
hε (0) =

Z
Rd

g(−y)ψε (y) dy ≤ ∥g∥L∞

Z
Rd

ψε (y) dy ≤ 1,

b ε (ξ) dξ > 0 because h
b ε is continuous, nonnegative, and h
b ε (0) =
and hε (0) = Rd h
Rescaling by the strictly larger factor 1 + 2ε/rin , define
R

h̃ε (x) :=

R

Ω g = M > 0.

hε (1 + 2ε/rin )x
.
hε (0)


Then h̃ε ∈ Cc (Rd ) is positive definite, h̃ε (0) = 1, and its support satisfies
supp(h̃ε ) ⊆

1 + ε/rin
Ω ⊂ Ω ⊂ Ω
1 + 2ε/rin

(compactly supported strictly inside the open body Ω), so h̃ε is admissible in (1) and yields
T (Ω) ≥

Z
Ω

h̃ε (x) dx =

R

Rd hε (x) dx

hε (0) (1 + 2ε/rin

Letting ε ↓ 0 yields M ≤ T (Ω), completing the proof.
7

)d

≥

M
.
(1 + 2ε/rin )d


3

Outer-Hull Discretization Obstruction and Pell-Approximant
Meshes

Although Theorem 2.5 guarantees convergence as mesh(Λn ) → 0 and mesh(L∗n ) → 0, finite-mesh
performance exhibits pronounced number-theoretic sensitivity when ∂Ω has irrational facet slopes.
The following obstruction explains this phenomenon completely.
Theorem 3.1 (Outer-Hull Discretization Obstruction). Let Ω ⊂ Rd be a centrally symmetric
open bounded convex body, and let L ⊂ Λ ⊂ Rd be full-rank lattices with L ∩ Ω = {0}. If Ω′ ⊂ Rd
is any centrally symmetric open bounded convex body satisfying Ω′ ∩ Λ = Ω ∩ Λ and Ω′ ∩ L = {0},
then
TFG (Ω; Λ, L) = TFG (Ω′ ; Λ, L) ≥ T (Ω′ ) ≥ vol(Ω′ /2).
(9)
Proof. By definition (6), the feasible set of dual weights c : Λ/L → R depends on Ω solely through
the finite intersection Λ ∩ Ω. Because Ω′ ∩ Λ = Ω ∩ Λ and Ω′ ∩ L = {0}, the dual LPs for Ω
and Ω′ are identical, so TFG (Ω; Λ, L) = TFG (Ω′ ; Λ, L). Applying Theorem 2.2 and (2) to Ω′ yields
TFG (Ω′ ; Λ, L) ≥ T (Ω′ ) ≥ vol(Ω′ /2).
Corollary 3.2 (Arithmetic obstructions and Diophantine mesh alignment for √
P8 and P12 ).
2
Consider the regular octagon P8 = {(x, y) ∈ R : max(|x|, |y|) < 1, |x|
√ + |y| < 2} and the
regular dodecagon P12 = {(x, y) ∈ R2 : max(|x|, |y|) < 1, min(|x|, |y|) + 3 max(|x|, |y|) < 2} on
1 2
Λm = m
Z with period lattice LZ2 (L ≥ 2).
outer-hull
barrier: For every integer m ≥ 2 and every L ≥ 2, setting αm :=
(a) Octagon
√
√
⌈m 2⌉/m > 2 and P8 (α) := {max(|x|, |y|) < 1, |x| + |y| < α}, we have P8 (αm ) ∩ Λm =
P8 ∩ Λm , and hence


1 2
TFG P8 ; m
Z , LZ2


≥ vol(P8 (αm )/2) = 1 −

(2 − αm )2
.
2

(10)

In particular, at m = 5, 72 < 2 · 52 < 82 gives α5 = 8/5 and


TFG P8 ; 15 Z2 , LZ2


≥

√
1
23
= 0.92 > 2 − = ∆(P8 )
25
2

(exact integer check: (2 · 23 + 25)2 = 5041 > 5000 = 8 · 252 ). Thus no finite-group Poisson
dual on 15 Z2 can beat ∆(P8 ) for any period L ≥ 2. Conversely, along positive Pell solutions
√
p2 − 2m2 = 1, αm = p/m = 2 + O(m−2 ) collapses the outer-hull volume excess to
O(m−2 ); at (p, m) = (17, 12), vol(P8 (17/12)/2) = 239/288 ≈ 0.829861 lies within 0.001434
of vol(P8 /2) ≈ 0.828427.
√
(b) Dodecagon outer-hull
barrier: For any β ∈ [2, 1 + 3], define P12 (β) := {max(|x|, |y|) <
√
1, min(|x|, |y|) + 3 max(|x|, |y|) < β}. Its half-body area is
√
(1 + 3 − β)2
√
vol(P12 (β)/2) = 1 −
.
(11)
1+ 3
For every m ≥ 4, setting
(

βm := min

)
√
√
a+b 3
: a, b ∈ Z, 0 ≤ a ≤ b < m, a + b 3 ≥ 2m > 2,
m

1 2
we have P12 (βm ) ∩ Λm = P12 ∩ Λm and TFG (P12 ; m
Z , LZ2 ) ≥ vol(P12 (βm )/2) for all L ≥ 2.

8


(c) Exact m = 5 obstruction and m = 15 alignment for P12 : At m = 5, the minimizing
exterior lattice point is (a, b)
= (4, 4) (3 · 42 = 48 > 36 = (10 − 4)2 while (3, 4) lies inside via
√
48 < 49), giving β5 = 4(1+5 3) and

√
√
1+ 3
3
≥ 1−
≈ 0.890718 >
= ∆(P12 )
25
2
√
√
√
(exact integer check: 1 − 1+25 3 > 23 ⇐⇒ 48 > 27 3 ⇐⇒ 2304 > 2187). Thus no
finite-group dual on 15 Z2 can beat ∆(P12 ) for any L ≥ 2. At m = 15, the minimizing exterior


TFG P12 ; 15 Z2 , LZ2


√

3)
point is (a, b) = (11, 11) (3 · 112 = 363 > 361 = 192 ), yielding β15 = 11(1+
≈ 2.003504
15
and vol(P12 (β15 )/2) ≈ 0.805721—the smallest outer-hull defect among all m ≤ 21.
√
√
Proof. For (a), (a/m, b/m) ∈ Λm satisfies |a| + |b| < m 2 if and only if |a| + |b| < ⌈m 2⌉, so
P8 (αm ) ∩ Λm = P8 ∩ Λm . Removing the four corner right triangles of leg 2 − α from [−1, 1]2 yields
vol(P8 (α)/2) = 1 − (2 − α)2 /2; Theorem 3.1 gives (10).
For
√ (b), in the fundamental
√ octant T = {0√≤ x ≤ y ≤ 1} (area 1/2), the region excluded by
x + 3y < β is {y ∈ [β/(1 + 3), 1], x ∈ [β − 3y, y]}, whose area is
√
Z 1
√

(1 + 3 − β)2
√
(1 + 3)y − β dy =
.
√
2(1 + 3)
β/(1+ 3)
√

2

√
Multiplying by 8 octants and dividing by 4 gives vol(P12 (β)/2) = 1 − (1+1+3−β)
(checking β = 2
3
√
√
√
2
3−1)
√
recovers 1− ( 1+
= 6−3 3 = 3(2− 3)). By definition of βm , no point of Λm ∩(−1, 1)2 satisfies
3
√

3
2 ≤ |a|+|b|
< βm , so P12 (βm ) ∩ Λm = P12 ∩ Λm , and P12 (βm ) ⊂ (−1, 1)2 ensures P12 (βm ) ∩ LZ2 =
m
√
√
√
{0} for L ≥ 2. Part (c) follows by substituting β5 = 45 (1 + 3) (so 1 + 3 − β5 = 15 (1 + 3)) and
evaluating the finite minimum for m = 15.

Remark 3.3 (Empirical locking of coarse hexagonal refinements on the unit disk B2 ). A
1 d
natural alternative to Cartesian refinements Λ = m
Z is to refine an optimal packing lattice directly. As
a
diagnostic
benchmark
on
the
unit
disk B2 ⊂ R2 (where T (B2 ) = π/4
√
1
and ∆(B2 ) = 3/2 ≈ 0.866025), we tested Λ = m
Lhex , L = kLhex and observed that
√
1
TFG (B2 ; m Lhex , kLhex ) remains locked at the trivial packing bound 3/2 across the coarse pairs
√
(m, k) ∈ {(2, 2), (3, 3), (4, 3), (4, 5), (4, 6), (6, 3), (6, 4), (8, 3), (8, 5), (10, 4)}, breaking below 3/2
only at (m, k) = (6, 5) (0.8577), (6, 6) (0.8510), and (10, 6) (0.8555), whereas Cartesian refinement
(m, L) = (12, 6) reaches 0.8278 (47.35% of the gap closed). For our four target bodies below,
Cartesian meshes additionally admit exact polynomial integer exterior tests and full D4 /B3
coordinate symmetry.

4

Exact Critical Lattice Determinant of the 2D ℓ4 -Ball B42

For our first three target bodies, the optimal lattice-packing determinants are classical theorems:
√
• Regular octagon P8 : vol(P8 /2)
= 2( 2 − 1) ≈ 0.828427; Reinhardt [11] proved ∆(P8 ) =
√
√
2 − 1/2 ≈ 0.914214 (density 4(2√2−1)
≈ 0.906164), which by Fejes Tóth [4] and Rogers [13]
2−1
is also the optimal translational packing barrier.
• 3D regular octahedron B13 = {|x| + |y| + |z| < 1}: vol(B13 /2) = 1/6 ≈ 0.166667;
Minkowski [10] proved ∆(B13 ) = 19/108 ≈ 0.175926 (density 18/19 ≈ 0.947368), the first
nontrivial 3D optimal lattice-packing theorem.
√
• Regular dodecagon P12 : vol(P
/2)
=
3(2
−
3) ≈ 0.803848;
optimal lattice (and
12
√
√
translational) packing ∆(P12 ) = 3/2 ≈ 0.866025 (density 4 3 − 6 ≈ 0.928203).
9


For the smooth strictly convex ℓ4 -ball B42 = {(x, y) ∈ R2 : x4 + y 4 < 1}, we have vol(B42 /2) =
Γ(5/4)2
1
2
2
4 vol(B4 ) = Γ(3/2) ≈ 0.927037. By Reinhardt [11] and Mahler [9], the critical determinant ∆(B4 )
is attained by a lattice L = Zu + Zv with u, v, u − v ∈ ∂B42 forming an inscribed affine-regular
hexagon. Glazunov, Golovanov, and Malyshev [5] resolved Minkowski’s conjecture for all planar
ℓp -balls (p ≥ 1), proving that for every p ≥ p0 ≈ 2.5725 (hence in particular for p = 4), the unique
critical lattice up to D4 symmetry is the diagonal lattice Λ1 having u = 2−1/4 (1, 1) and v = (a, b)
symmetric to u − v = (b, a) across x = y.
Proposition 4.1 (Closed-form critical determinant of B42 ). The diagonal inscribed affine-regular
hexagon lattice Λ1 of B42 has exact determinant
∆(B42 )

= det(Λ1 ) =

r

√

6−

3
≈ 0.97441764.
2

(12)

Consequently, a rational number r > 0 satisfies r < ∆(B42 ) if and only if the exact polynomial
inequality (r2 + 3/2)2 < 6 holds.
Proof. Let u = 2−1/4 (1, 1) ∈√∂B42 , v = (a, b), and u − v = (b, a), with a > 0 > b. Then
s := a + b = 2−1/4 (so s2 = 1/ 2 and s4 = 1/2), while v ∈ ∂B42 reads a4 + b4 = 1. Writing p = ab
and applying the elementary symmetric identity
a4 + b4 = (a + b)4 − 4(a + b)2 (ab) + 2(ab)2 = s4 − 4s2 p + 2p2
(formalized as quartic_sum_identity
in TuranPoissonDual.lean), the boundary
condition
√
√
a4 + b4 = 1 becomes 2p2 − 2 2 p − 12 = 0. Setting w = 2p yields w2 − 2 2 w − 1 = 0, i.e.
√
(w − 2)2 = 3 (b4_critical_det_poly),
√
√
√ whose
√ negative root (required so a, b are real with
s2 − 4p > 0) is w = 2 − 3, i.e., p = ( 2 − 3)/2. Therefore
√
√
√
1
3
(a − b)2 = s2 − 4p = √ − 2( 2 − 3) = 2 3 − √ ,
2
2
and the lattice determinant is
s

 √

√
1
3
3
det(u, v) = |u1 b − u2 a| = 2
|a − b| = √ 2 3 − √
=
6− .
2
2
2
q
√
√
√
Since r > 0 and 6 − 3/2 > 0, squaring twice gives r <
6 − 3/2 ⇐⇒ r2 + 3/2 < 6 ⇐⇒
(r2 + 3/2)2 < 6.
−1/4

5

r

Certified Sub-Packing Upper Bounds

Exploiting the D4 symmetry of P8 , P12 , B42 on Z2N (N = mL) and the B3 octahedral symmetry
of B13 on Z3N (N = mL), we solved the finite-group dual LPs using HiGHS, rounded all nonzero
exterior orbit weights to integers vj = round(Qc cj ) (Qc = 106 for flagship certificates; Qc = 104
for the compact witness), and stabilized strict DFT nonnegativity by adding the exact minimal
positive integer shift δ ≥ 0 to c0 = Qc + δ so that the rigorous zero-float interval lower bound on
cb(γ) is strictly nonnegative across every frequency γ ∈ ZdN .
Theorem 5.1 (Certified Sub-Packing Turán Upper Bounds on Non-Tiling Convex Bodies). Turán’s
extremal constant satisfies the following exact rational upper bounds, each strictly improving the
classical optimal lattice-packing upper bound ∆(Ω):
1. Regular octagon P8 ⊂ R2 :
√
26728
889
1
≈ 0.88841615 <
< 2 − ≈ 0.91421356
(m = 7, L = 4),
30085
1000
2
√
9000657
423
1
T (P8 ) ≤
≈ 0.84584993 <
< 2−
(m = 12, L = 6),
10640962
500
2
T (P8 ) ≤

10


Table 1: Certified finite-group Poisson dual bounds vs. classical optimal lattice-packing determinants ∆(Ω) and volume lower bounds vol(Ω/2). All five certificates pass AST-audited zero-float
exact-Q interval DFT verification (cblo (γ) ≥ 0) and exact polynomial packing-dominance checks in
Lean 4.36.0; the compact P8 certificate (7, 4, 28) is also verified end-to-end (including all 120 DFT
orbits) inside the Lean 4.36.0 kernel.
Body Ω

(m, L, N ) Orbits vol(Ω/2)

P8 (compact)
P8 (record)
B13 (record)
P12 (record)
B42 (record)

(7, 4, 28)
(12, 6, 72)
(12, 3, 36)
(15, 6, 90)
(14, 6, 84)

96
637
632
980
846

0.828427
0.828427
0.166667
0.803848
0.927037

∆(Ω)

Exact Q-Bound

0.914214
26728/30085
0.914214 9000657/10640962
0.175926 6751134/39728009
0.866025 3600288/4284515
0.974418 12000924/12408145

Decimal Gap Closed
0.888416
0.845850
0.169934
0.840302
0.967181

30.07%
79.69%
64.71%
41.37%
15.27%

√
closing 79.69% (certified > 79.6% in Lean 4.36.0) of the gap ∆(P8 ) − vol(P8 /2) = 32 − 2 ≈
0.085786.
2. 3D regular octahedron B13 ⊂ R3 :
T (B13 ) ≤

6751134
17
19
≈ 0.16993386 <
<
≈ 0.17592593
39728009
100
108

(m = 12, L = 3),

1
19
− 61 = 108
.
closing 64.71% (certified > 64.7% in Lean 4.36.0) of the gap 108

3. Regular dodecagon P12 ⊂ R2 :
3600288
841
T (P12 ) ≤
≈ 0.84030234 <
<
4284515
1000

√

3
≈ 0.86602540
(m = 15, L = 6),
2
√
closing 41.37% (certified > 41.3% in Lean 4.36.0) of the gap 72 3 − 6 ≈ 0.062178.
4. 2D ℓ4 -ball B42 ⊂ R2 (m = 14, L = 6):
T (B42 )

12000924
121
≤
≈ 0.96718115 <
<
12408145
125

r

√

6−

3
≈ 0.97441764,
2

closing 15.27% of the gap ∆(B42 ) − vol(B42 /2) ≈ 0.047381.
Figures 1 and 2 illustrate the geometric and spectral structure of the optimal finite-group dual
witnesses. Two structural features stand out:
1. Sparse crystal-like dual spectrum. In Figure 1(b), complementary slackness forces cb(γ)
to vanish nearly everywhere on L∗ /Λ∗ except on a sparse set of 127 active positive Fourier
modes (out of 372 = 1369 quadrant modes), acting as a finite-group analogue of the spectral
zeros in Cohn–Elkies and Gorbachev linear programming bounds.
2. Rapid 3D convergence on the octahedron. For B13 , where the ℓ1 boundary |x|+|y|+|z| =
1 3
1 has rational facet normals and hence zero irrational outer-hull defect on m
Z , the residual
gap falls smoothly across both L = 2 (m = 4 → 0.1875, m = 6 → 0.1807, m = 8 → 0.1766,
m = 10 → 0.1748, m = 12 → 0.1738, m = 14 → 0.1731) and L = 3 (m = 8 → 0.1728,
m = 10 → 0.1710, m = 12 → 0.169934 < 17/100), closing nearly two-thirds of the
Minkowski-to-volume gap with only 632 nonzero B3 orbits.

6

Two-Layer Exact-Q and Lean 4.36.0 Verification Architecture

To eliminate floating-point, rounding, and boundary-classification errors, the verification pipeline
is split transparently across analytic proofs (Section 2) and two machine-checked layers published
under MIT license (release v1.1.0, commit 38db4d7, GitHub Actions CI run 48540355909):
https://github.com/lluiseriksson/turan-finite-group-poisson-bounds
11


(a) Pell-Aligned Mesh 121 ℤ 2 and Dual Support on P8

1

x2

1

30

Dual frequency q ∈ {0, … , 36}

2

(b) Certified Nonnegative DFT c(̂ p, q) ≥ 0 (127 active modes)
35

Dual weights c(x) > 0
Dual weights c(x) < 0
Origin c(0) = 1

0

−1

25

0

20

−1

15
10

−2

5

−2

−2

−1

0
x1

1

0

2

log10 (c(̂ p, q) + 10−3 )

P8 (open body)
m = 5 outer hull P8 (8/5) (blocked)
Pell m = 12 hull P8 (17/12)

0

5

10

15

20

25

Dual frequency p ∈ {0, … , 36}

30

35

Figure 1: Geometry and dual spectrum of the flagship octagonal certificate (m, L) =
1 2
(12, 6). (a) The Pell-aligned mesh 12
Z (172 − 2 · 122 = 1) tightly hugs ∂P8 via P8 (17/12) (solid
dark blue), in contrast to the obstructed m = 5 outer hull P8 (8/5) (dashed red), with signed
exterior dual weights c(x) shown outside P8 . (b) Certified nonnegative DFT cb(p, q) ≥ 0 on the
fundamental frequency quadrant 0 ≤ p, q ≤ 36; by LP complementary slackness, the spectrum
vanishes to machine precision on most frequencies and concentrates on 127 sparse positive spectral
modes.
Layer 1: AST-audited zero-float exact-Q verifier (verify_m14_zero_float.py). The
verifier inspects its own abstract syntax tree (ast_audit == (0, 0, [])), confirming zero float
calls, zero floating-point literals, and zero numerical/floating-point imports (numpy, scipy, math,
decimal, mpmath are all forbidden). For all five JSON certificates:
1. Exact integer exterior membership. Because L ≥ 2 and Ω ⊂ (−1, 1)d for all four bodies,
LZd ∩ 2Ω = {0} (hence LZd ∩ Ω = {0}) automatically. Every nonzero orbit representative
(a, b) (0 ≤ a ≤ b ≤ N/2) or (a, b, c) (0 ≤ a ≤ b ≤ c ≤ N/2) is verified to lie outside the open
body Ω by pure integer polynomial inequalities:
P8 : ¬ b < m ∧ (a + b)2 < 2m2 ,

P12 : ¬ b < m ∧ 3b2 < (2m − a)2 ,

B42 : a4 + b4 ≥ m4 ,

B13 : a + b + c ≥ m.


2. Exact Machin π and alternating-Taylor cosine enclosures. Using Machin’s identity π = 16 arctan(1/5) − 4 arctan(1/239) with rigorous alternating remainder bounds in
fractions.Fraction, followed by quadrant reduction to [0, π/2] and 16-term alternating
Taylor series for cos(t) (explicitly asserting monotone decrease of consecutive terms), we
construct exact integers Clo [k] ≤ Chi [k] with
Clo [k]
2πk
≤ cos
Qcos
N


≤

Chi [k]
Qcos

(Qcos = 1012 , 0 ≤ k < N ).

3. Exact separable integer interval DFT. For any sign-even weight c on ZdN , grouping
±xk mod N along each coordinate k = 1, . . . , d with fold weight ωN (u) = 1 for u ∈ {0, N/2}
and ωN (u) = 2 for 1 ≤ u < N/2 yields the exact identity
cb(p1 , . . . , pd ) =

⌊N/2⌋

⌊N/2⌋

X

X

u1 =0

···

ud =0

d
Y

d
Y

2πpk uk
ωN (uk ) c(u1 , . . . , ud )
cos
N
k=1
k=1
!

12


.


(b) Certified Gap Closure Across Non-Tiling Convex Bodies

(a) Collapse of Residual Gap vs. Mesh m and Period L

Residual packing-to-volume gap (%)

150
125

m = 5 barrier

( ≥ 23/25)

Fraction of packing-to-volume gap (%)

Optimal lattice packing Δ(Ω) (100%)
Volume lower bound vol(Ω/2) (0%)
P8 , L = 4 (m = 5 obstructed)
P8 certified record (m = 12, L = 6: 20.3%)
B13 , L = 2
B13 , L = 3 (record: 35.3%)

175

100
75
50
25
0

4

6

8

10
12
Sublattice refinement m (Λ = m1 ℤ d )

80

79.7%
64.7%

60

41.4%

40

15.3%

20
0

14

Certified gap closed (ℚ-exact)
Remaining open interval to vol(Ω/2)

100

P8

(Reinhardt '34)

B13

(Minkowski '04)

P12

(12-gon)

B42

(ℓ4 -ball)

Figure 2: Collapse of the packing-to-volume gap under finite-group Poisson duality.
(a) Residual percentage of the gap ∆(Ω) − vol(Ω/2) as a function of sublattice refinement m and
period L for P8 and B13 , illustrating the m = 5 outer-hull barrier (≥ 23/25) and the sharp drop at
Pell-aligned denominators m = 7, 12. (b) Certified exact-Q gap closure across all four flagship
non-tiling convex bodies.
Evaluating this transform axis-by-axis in exact arbitrary-precision Python integer interval
arithmetic (with zero intermediate rounding) produces rigorous integer lower bounds cblo (p) ≥
0 for every frequency orbit across all five certificates in under 3 seconds total (pytest -v
-W error: 5/5 passing tests).
4. Exact rational packing-dominance check. With exact reduced upper bound u =
Ld c0
∈ Q, the verifier checks (2u + 1)2 < 8 for P8 , u < 17/100 < 19/108 for B13 , 4u2 < 3
b
c
(0)
num

for P12 , and (u2 + 3/2)2 < 6 for B42 .

Layer 2:
Standalone pure-Init Lean 4.36.0 formalization. Implemented in
TuranPoissonDual.lean and CompactP8Cert.lean with zero Mathlib imports and zero forbidden
axioms (sorryAx, Lean.ofReduceBool, Lean.trustCompiler), audited across all 30 theorems
via AuditAxioms.lean (20 axiom-free; 10 using only standard propext, Classical.choice,
Quot.sound), we clearly delimit what is proved in Lean vs. on paper:
• End-to-end Lean kernel verification of the compact octagon witness
(CompactP8Cert.lean, 6 theorems): Directly inside the Lean 4.36.0 kernel (via pure
structural List recursion and decide, without native_decide), Lean certifies all 96 exterior orbits of the Appendix A witness, symmetric grid consistency, exact orbit sum 180510,
12-term alternating Taylor enclosures for cos(2πk/28) at Qcos = 106 , strict positivity of the
exact separable 2D integer interval DFT across all 120 D4 -frequency √
orbits (hence all 784
frequencies in Z228 ), and exact dominance 26728/30085 < 889/1000 < 2 − 1/2.
• Algebraic duality, obstructions, and dominance checks (TuranPoissonDual.lean,
24 theorems): Formally verifies the algebraic finite-group Poisson inequality, discrete
weak LP duality, origin-shift stabilization, the quartic identity and quadratic reduction for
∆(B42 ), the Pell√identities
√ and exact m = 5 obstructions for both P8 and P12 , exact rational
enclosures for 2 and 3, and exact packing-dominance and gap-closure inequalities for all
four flagship record bounds. (The continuous Bochner/Poisson summation step of Lemma 2.1
and Theorem 2.2 is proved analytically in Section 2, and the interval DFT positivity of the
four larger 632–980-orbit record certificates is certified by Layer 1.)
13


7

Open Questions and Outlook

Our results narrow the open Turán intervals on P8 , B13 , P12 , and B42 substantially, yet leave central
structural questions open:
1. Is T (Ω) = vol(Ω/2) for P8 and B13 ? Our certified bounds close 79.69% of the packing-tovolume gap on P8 and 64.71% on√B13 , and show no plateau above vol(Ω/2) as m, L grow.
Determining whether T (P8 ) = 2( 2 − 1) and T (B13 ) = 1/6—or finding an indecomposable
positive definite extremizer strictly exceeding vol(Ω/2)—remains open.
2. Asymptotic convergence rate of TFG . Theorem 3.1 and Corollary 3.2 establish an
explicit O(m−2 ) outer-hull lower barrier along Pell denominators for P8 , while for rationalslope polytopes such as B13 the outer-hull defect vanishes identically. Quantifying the exact
1 d
convergence rate of TFG (Ω; m
Z , LZd ) − T (Ω) in terms of m, L, and boundary curvature
(compare polygonal P8 at 79.69% vs. smooth B42 at 15.27%) is an attractive open problem.
3. Higher-dimensional cross-polytopes and non-Cartesian Pell lattices. Combining
non-orthogonal lattices aligned with facet normals with larger-scale symmetry-reduced LPs
could push P8 past 95% gap closure and attack 4D non-tiling convex polytopes such as the
16-cell B14 .

A

Self-Contained Compact Octagon Certificate (m = 7, L = 4, N =
28)

Table 2 lists all 96 nonzero exterior D4 -orbit weights va,b ∈ Z for cert_P8_compact_m7L4.json
on G = Z228 (m = 7, L = 4, N = 28). The origin weight is c0 = 10023, all 23 nonzero interior
orbits (a, b) satisfying b < 7 and (a + b)2 < 98 carry weight 0, and each exterior orbit (a, b)
(0 ≤ a ≤ b ≤ 14) has multiplicity µ(a, b) = |D4 · (a, b) mod 28| ∈ {1, 2, 4, 8}. Direct summation
P
gives cbnum (0) = 10023 + µ(a, b)va,b = 180510; both the zero-float verifier and the Lean 4.36.0
kernel (CompactP8Cert.lean) certify cblo (p, q) > 0 for all 120 frequency orbits 0 ≤ p ≤ q ≤ 14,
yielding
√
42 · 10023
26728
889
1
T (P8 ) ≤
=
≈ 0.88841615 <
< 2− .
180510
30085
1000
2
Table 2: Complete 96-orbit exact integer dual certificate for P8 at (m, L, N ) = (7, 4, 28) with
c0 = 10023 and cbnum (0) = 180510. Each entry gives (a, b) : va,b .
(a, b) :

va,b

(0, 7) : 2091
(0, 8) : 1308
(0, 9) : −99
(0, 10) :
967
(0, 11) :
161
(0, 12) : 1792
(0, 13) :
102
(0, 14) : 4618
(1, 7) :
557
(1, 8) : −2182
(1, 9) :
537
(1, 10) : −404
(1, 11) :
314
(1, 12) : −351
(1, 13) : −312
(1, 14) : 1758
:

(a, b) :

va,b

(2, 7) : 3058
(2, 8) : −601
(2, 9) : −821
(2, 10) :
441
(2, 11) : −271
(2, 12) : −173
(2, 13) :
743
(2, 14) : −283
(3, 7) :
370
(3, 8) : 1362
(3, 9) :
382
(3, 10) : −887
(3, 11) : −132
(3, 12) : 1161
(3, 13) :
80
(3, 14) : −1873
:

(a, b) :

va,b

(4, 6) : 3027
(4, 7) : −1042
(4, 8) :
829
(4, 9) :
412
(4, 10) : 1014
(4, 11) : 1157
(4, 12) : −746
(4, 13) : −967
(4, 14) :
777
(5, 5) : 3110
(5, 6) : −611
(5, 7) :
93
(5, 8) :
116
(5, 9) : 1073
(5, 10) :
130
(5, 11) :
497
(5, 12) :
41

(a, b) :

va,b

(5, 13) :
667
(5, 14) : −870
(6, 6) : −1541
(6, 7) : −162
(6, 8) : −1757
(6, 9) : −666
(6, 10) :
944
(6, 11) :
895
(6, 12) : 1217
(6, 13) : −514
(6, 14) :
152
(7, 7) : 1528
(7, 8) :
21
(7, 9) :
502
(7, 10) : 1643
(7, 11) :
892
(7, 12) :
839

14

(a, b) :

va,b

(a, b) : va,b

(7, 13) :
144
(7, 14) : 2295
(8, 8) : −1298
(8, 9) : −850
(8, 10) : −628
(8, 11) : 2154
(8, 12) :
306
(8, 13) : −2208
(8, 14) :
938
(9, 9) :
337
(9, 10) : −472
(9, 11) : 1196
(9, 12) : −395
(9, 13) :
373
(9, 14) :
6
:
:

(10, 10) : 3018
(10, 11) : −256
(10, 12) : −511
(10, 13) : −498
(10, 14) : 601
(11, 11) : 204
(11, 12) : 851
(11, 13) : −122
(11, 14) : −941
(12, 12) : −187
(12, 13) : 251
(12, 14) : 1618
(13, 13) : 160
(13, 14) : 808
(14, 14) : 695
:
:


References
[1] V. V. Arestov and E. E. Berdysheva, Turán’s problem for positive definite functions with
supports in a hexagon, Proc. Steklov Inst. Math. Suppl. 1 (2001), S20–S29.
[2] V. V. Arestov and E. E. Berdysheva, The Turán problem for a class of polytopes, East J.
Approx. 8 (2002), no. 3, 381–388.
[3] F. Broucke and Sz. Gy. Révész, Duality for the Turán problem on locally compact Abelian
groups, arXiv:2612.03944 (December 2026).
[4] L. Fejes Tóth, Some packing and covering theorems, Acta Sci. Math. (Szeged) 12 (1950),
62–67.
[5] N. M. Glazunov, A. S. Golovanov, and A. V. Malyshev, Proof of Minkowski’s hypothesis on
the critical determinant of the region |x|p + |y|p < 1, Zap. Nauchn. Sem. LOMI 151 (1986),
40–53 (J. Soviet Math. 43 (1988), 2689–2699).
[6] D. V. Gorbachev, An extremal problem for periodic functions with supports in the ball, Math.
Notes 69 (2001), 313–319.
[7] M. N. Kolountzakis and Sz. Gy. Révész, On a problem of Turán about positive definite
functions, Proc. Amer. Math. Soc. 131 (2003), no. 11, 3423–3430.
[8] M. N. Kolountzakis and Sz. Gy. Révész, Turán’s extremal problem for positive definite functions
on groups, J. London Math. Soc. (2) 74 (2006), no. 2, 475–496.
[9] K. Mahler, On the minimum determinant and the circumscribed hexagons of a convex domain,
Indag. Math. 9 (1947), 326–337.
[10] H. Minkowski, Dichteste gitterförmige Lagerung kongruenter Körper, Nachr. Kgl. Ges. Wiss.
Göttingen Math.-Phys. Kl. (1904), 311–355.
[11] K. Reinhardt, Über die dichteste gitterförmige Lagerung kongruenter Bereiche in der Ebene
und eine besondere Art konvexer Kurven, Abh. Math. Sem. Univ. Hamburg 10 (1934),
216–230.
[12] Sz. Gy. Révész, Turán’s extremal problem on locally compact Abelian groups, Anal. Math. 37
(2011), 15–50.
[13] C. A. Rogers, The closest packing of convex two-dimensional domains, Acta Math. 86 (1951),
309–321.
[14] C. L. Siegel, Über Gitterpunkte in konvexen Körpern und ein damit zusammenhängendes
Extremalproblem, Acta Math. 65 (1935), 307–323.

15
