# Homological Phase Transitions of Higher-Order Hodge Laplacians: Exact Block Green-Operator Laws, Universal Factor-of-2 Spectral-Gap Collapse, Integral Torsion-Lattice Duality, and Kirchhoff-Hodge Extremality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2KHV642RDE9W6RF5/](https://airr.science/papers/ARR-2026-2KHV642RDE9W6RF5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2KHV642RDE9W6RF5/ARR-2026-2KHV642RDE9W6RF5-v1.pdf](https://airr.science/papers/ARR-2026-2KHV642RDE9W6RF5/ARR-2026-2KHV642RDE9W6RF5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2KHV642RDE9W6RF5` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** combinatorial Hodge theory, Hodge Laplacian, simplicial complexes, homological phase transitions, effective resistance, spanning acycles, homology torsion, spectral graph theory
- **AIRR-RATING-1.4 Screening:** 4.25/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24642830](https://doi.org/10.5281/zenodo.24642830) · **ARK:** [ark:/77985/a1arr20262khv642rde9w6rf5.v1](https://n2t.net/ark:/77985/a1arr20262khv642rde9w6rf5.v1)

## How to Cite

> Lluis Eriksson (2026). Homological Phase Transitions of Higher-Order Hodge Laplacians: Exact Block Green-Operator Laws, Universal Factor-of-2 Spectral-Gap Collapse, Integral Torsion-Lattice Duality, and Kirchhoff-Hodge Extremality. AIRR.SCIENCE, ARR-2026-2KHV642RDE9W6RF5 (v1). https://airr.science/papers/ARR-2026-2KHV642RDE9W6RF5/ https://doi.org/10.5281/zenodo.24642830

```bibtex
@article{arr_2026_2khv642rde9w6rf5,
  author  = {Lluis Eriksson},
  title   = {{Homological Phase Transitions of Higher-Order Hodge Laplacians: Exact Block Green-Operator Laws, Universal Factor-of-2 Spectral-Gap Collapse, Integral Torsion-Lattice Duality, and Kirchhoff-Hodge Extremality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2KHV642RDE9W6RF5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2KHV642RDE9W6RF5/},
  doi     = {10.5281/zenodo.24642830},
}
```

## Abstract

Let X be a finite weighted k-dimensional cellular or simplicial complex (k >= 1) with boundary operators partial_{k-1}, partial_k, positive k-cell weights W_k = diag(w_sigma), Hodge up-Laplacian L_{k-1}^up = partial_k W_k partial_k^T, and Moore-Penrose Green's operator G = (L_{k-1}^up)^+. We develop a unified spectral, algebraic-topological, and lattice-theoretic theory governing how G, det'(L_{k-1}^up), the Kirchhoff-Hodge total resistance Tr(G), and the spectral gap lambda_min^+(L_{k-1}^up) transform across homological phase transitions and torsion-bearing spanning k-acycles. First, when attaching a weighted k-cell tau of weight w > 0 with boundary b = b^par + b^perp in im(partial_k) + H_{k-1}(X) and in-image simplicial resistance R_X(b) = (b^par)^T G b^par, we prove an exact two-regime Green-operator, determinant, and trace law showing that sgn(Delta Tr(L_{k-1}^+)) is an exact spectral detector of Betti-number transitions (Delta Tr < 0 iff Delta beta_k = +1; Delta Tr > 0 iff Delta beta_{k-1} = -1). In the homology-killing regime (b^perp != 0), an exact Gram-Schur factorization pins lambda_new universally within a factor of 2 of min{lambda_old, w ||b^perp||^2 / (1 + w R_X(b))}, proving strict Homological Braess Collapse with sharp factor 1/2 saturated on K_2 sqcup K_2 + e_w as w -> infty. Second, via Smith Normal Form and primitive orthogonal lattice duality, we prove vol(Z_{k-1}^Z(Y))^2 = tau_{k-1}(Y) / |T_{k-2}(Y)|^2 for arbitrary (k-1)-complexes Y (including lower torsion T_{k-2}(Y) and arbitrary beta_{k-2}(Y) >= 0), yielding the weighted Kalai-Kirchhoff determinant factorization and torsion-weighted resistance law. Third, for every spanning k-acycle T (r >= 2) with determinant D_T and mean boundary squared norm c_bar, we prove the dual-stiffness identity Tr(G) = sum ||b_tau^perp(T \ tau)||^{-2}, sharp two-sided extremal bounds on lambda_min^+ and Tr(G) via Lagrange multipliers, and an exact Itakura-Saito spectral concentration law as alpha(T) = D_T^{1/r}/c_bar -> 1. Fourth, we derive closed-form spectra for the 6-vertex RP^2 (via the signed Petersen cubic identity A_signed^3 = 5 A_signed), arbitrary simplicial cones v_0 * Y, Fibonacci fans F_m, and alternating cylinder/Mobius bands B_r (det' = L_{2r} - 2(-1)^r), and exhaustively enumerate all 184,756 10-triangle subsets of K_6 (46,608 torsion-free acycles and 12 copies of RP^2), uncovering a sharp extremal split between RP^2 (unique minimizer of Tr(G) = 35/6) and the cones v_0 * K_5 (maximizers of lambda_min^+ = 1).

## Full Text

Homological Phase Transitions of Higher-Order
Hodge Laplacians:
Exact Block Green-Operator Laws, Universal
Factor-of-2 Spectral-Gap Collapse,
Integral Torsion–Lattice Duality, and
Kirchhoff–Hodge Extremality
Lluis Eriksson∗
November 29, 2026
Abstract
Let X be a finite weighted k-dimensional cellular or simplicial complex (k ≥1) with
boundary operators ∂k−1, ∂k, positive k-cell weights Wk = diag(wσ), Hodge up-Laplacian
Lup
k−1 = ∂kWk∂⊤
k , and Moore–Penrose Green’s operator G = (Lup
k−1)+. We develop a unified
spectral, algebraic-topological, and lattice-theoretic theory governing how G, det′(Lup
k−1), the
Kirchhoff–Hodge total resistance Tr(G), and the spectral gap λ+
min(Lup
k−1) transform across
homological phase transitions and across torsion-bearing spanning k-acycles.
First, when attaching a new k-cell τ of weight w > 0 with boundary b = b∥+ b⊥∈
im(∂k) ⊕Hk−1(X) and in-image simplicial resistance RX(b) := (b∥)⊤Gb∥, we prove an
exact two-regime Green-operator, determinant, and trace law. In particular, the sign of
the Kirchhoff–Hodge increment ∆Tr(L+
k−1) = ∆Tr(G) is an exact spectral detector of
Betti-number transitions in any weighted filtration: ∆Tr(L+
k−1) < 0 if and only if τ creates
a k-cycle (∆βk = +1, b⊥= 0), whereas ∆Tr(L+
k−1) > 0 if and only if τ kills a (k −1)-cycle
(∆βk−1 = −1, b⊥̸= 0). In the homology-killing regime (b⊥̸= 0), an exact Gram–Schur
factorization pins the post-transition spectral gap universally within a factor of 2:
1
2 min

λold, Λτ(w)
	
≤
 1
λold
+
1
Λτ(w)
−1
≤λnew ≤min

λold, Λτ(w)
	
,
Λτ(w) :=
w ∥b⊥∥2
1 + w RX(b),
proving a universal Homological Braess Collapse (λnew < λold for all w > 0 whenever λold is
simple and ⟨v1, b∥⟩̸= 0), with the factor 1/2 saturated asymptotically on K2 ⊔K2 plus a
bridge of weight w →∞.
Second, via Smith Normal Form and primitive orthogonal lattice duality in Z|Yk−1|,
we prove the exact covolume identity vol(ZZ
k−1(Y ))2 = τk−1(Y )/|Tk−2(Y )|2 for arbitrary
(k −1)-complexes Y (including non-trivial lower torsion Tk−2(Y ) and arbitrary βk−2(Y ) ≥0),
yielding the weighted Kalai–Kirchhoff determinant factorization and torsion-weighted effective
resistance law in all dimensions.
Third, for every spanning k-acycle T (r = βk−1(Y ) ≥2) with exact determinant
DT =
t(T )2
|Tk−2(Y )|2 τk−1(Y ) and mean boundary squared norm ¯c, we establish the dual-stiffness
Kirchhoff identity Tr(G) = P
τ∈T ∥b⊥
τ (T \ τ)∥−2 and prove by exact Lagrange-multiplier
analysis the sharp two-sided extremal bounds on λ+
min(Lup
k−1(T)) and Tr(G) in terms of the
two roots λ∗≤¯c ≤λ∗of λ( r¯c−λ
r−1 )r−1 = DT , together with an exact Itakura–Saito spectral
concentration law showing that α(T) →1 forces convergence of the normalized empirical
∗Independent Researcher, Östersund, Sweden.
Email: editor@airr.science.
Reproducibility code and
verification artifacts: https://github.com/lluiseriksson/hodge-homological-transitions (release v1.0.2).
1
AIRR.SCIENCE  ·  ARR-2026-2KHV642RDE9W6RF5 v1  [v1]  29 Nov 2026


spectral distribution to δ1 (and uniform convergence maxi |λi/¯c −1| →0 at fixed r or
whenever α(T) = 1 −o(r−1)).
Fourth, we derive closed-form spectra for the 6-vertex triangulation of RP 2 (via the
signed Petersen cubic identity A3
signed = 5Asigned), all simplicial cones v0 ∗Y (M(v0 ∗Y ) =
I+Ldown
k−1 (Y )), Fibonacci fans Fm, and alternating orientable-cylinder / non-orientable-Möbius
simplicial bands Br (det′ = L2r −2(−1)r). Exhaustive enumeration of all
20
10

= 184,756
10-triangle subsets of K6 (46,608 torsion-free acycles and 12 copies of RP 2) reveals a sharp
extremal split: the 12 copies of RP 2 (t = 2) uniquely minimize Kirchhoff–Hodge resistance
(Tr(G) = 35/6 vs. 20/3 for t = 1), whereas the 6 torsion-free cones v0 ∗K5 uniquely maximize
the spectral gap (λ+
min = 1 vs. 3 −
√
5 for RP 2).
Contents
1
Introduction
2
1.1
Summary of Main Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
3
2
Exact Two-Regime Green-Operator Law and Factor-of-2 Spectral-Gap Col-
lapse
3
3
Integral Torsion–Lattice Duality in All Dimensions
6
4
Dual-Stiffness Kirchhoff Law, Sharp Extremal Bounds, and Torsion Concen-
tration
8
5
Canonical Closed-Form Families and Exhaustive K6 Torsion Extremality
10
6
Computational Verification and Quantitative Benchmarks
13
6.1
Summary of Verification Results
. . . . . . . . . . . . . . . . . . . . . . . . . . .
13
7
Concluding Remarks
14
1
Introduction
Combinatorial Hodge theory, initiated by Eckmann [2] and developed across higher-dimensional
simplicial complexes [3, 8, 9], decomposes the real (k −1)-chain space Ck−1(X; R) of a finite cell
or simplicial complex X into three mutually orthogonal subspaces:
Ck−1(X; R) = im(∂⊤
k−1) ⊕Hk−1(X) ⊕im(∂k),
(1)
where Hk−1(X) := ker(∂k−1) ∩ker(∂⊤
k ) ∼= ˜Hk−1(X; R) is the space of harmonic (k −1)-cycles
(reduced homology for k = 1, using the augmentation map ∂0 = 1⊤, and ordinary homology for
k ≥2). Correspondingly, the (k −1)-st combinatorial Hodge Laplacian splits orthogonally as
Lk−1(X) = Ldown
k−1 (X) + Lup
k−1(X),
Ldown
k−1 := ∂⊤
k−1∂k−1,
Lup
k−1 := ∂kWk∂⊤
k ,
with Ldown
k−1 Lup
k−1 = 0. In dimension k = 1, Lup
0
is the classical graph Laplacian, whose Moore–
Penrose pseudoinverse G = L+
0 encodes effective resistances, Rayleigh monotonicity, Foster’s
theorem, and the Kirchhoff index n Tr(G) [5, 7]. In dimensions k ≥2, however, two genuinely
higher-dimensional phenomena fundamentally alter the spectral landscape:
1. Homological phase transitions: Attaching a k-cell τ to X either preserves βk−1
(creating a k-cycle, ∆βk = +1) or kills a (k −1)-dimensional homology class (∆βk−1 = −1,
lifting a zero eigenvalue of Lup
k−1 into (0, ∞)).
While homology-preserving additions
obey classical Sherman–Morrison–Rayleigh monotonicity, homology-killing transitions can
sharply collapse the smallest nonzero eigenvalue λ+
min(Lup
k−1) and increase Tr((Lup
k−1)+).
2


2. Topological torsion: Spanning k-acycles (Q-trees) need not be Z-acyclic [4, 1, 6];
finite torsion t(T) = | ˜Hk−1(T; Z)| ≥2 inflates det′(Lup
k−1(T)) by t(T)2 while keeping
Tr(Lup
k−1(T)) = (k + 1)|T| fixed, creating a direct tension between torsion, spectral gap,
and total Kirchhoff–Hodge resistance.
1.1
Summary of Main Results
This paper establishes four main theorems with completely self-contained proofs and full
computational verification:
1. Exact Two-Regime Green-Operator Law and Universal Factor-of-2 Collapse
(Theorem 2.1).
For any weighted k-cell attachment (k ≥1), we derive the exact
Moore–Penrose update Gnew, determinant law det′(Lnew), and Kirchhoff–Hodge trace
increment ∆Tr(G) in both homological regimes, proving that sgn(∆Tr(L+
k−1)) is an exact
spectral detector of Betti-number transitions (∆Tr < 0 ⇐⇒∆βk = +1; ∆Tr > 0 ⇐⇒
∆βk−1 = −1). In the homology-killing regime, an exact Gram–Schur factorization pins
λnew universally within a factor of 2 of min{λold, Λτ(w)}, proves strict Homological Braess
Collapse whenever λold is simple and ⟨v1, b∥⟩̸= 0, and shows that K2 ⊔K2 plus a bridge of
weight w →∞saturates the factor 1/2 exactly.
2. Integral Torsion–Lattice Duality in All Dimensions (Theorem 3.1). Using Smith
Normal Form and primitive orthogonal lattice duality in Z|Yk−1|, we prove vol(ZZ
k−1(Y ))2 =
τk−1(Y )/|Tk−2(Y )|2 for every finite (k −1)-complex Y (with arbitrary βk−2(Y ) ≥0 and
arbitrary lower torsion Tk−2(Y )), unifying the weighted Kalai–Kirchhoff determinant
factorization and torsion-weighted higher-dimensional effective resistance Rk(σ) with
Theorem 2.1.
3. Dual-Stiffness Identity, Sharp Reverse AM–GM Sandwich, and Torsion Con-
centration (Theorem 4.1). For every spanning k-acycle T (r = |T| ≥2) with exact
determinant DT and mean boundary squared norm ¯c, we prove the dual-stiffness iden-
tity Tr(G) = P
τ∈T ∥b⊥
τ (T \ τ)∥−2 and solve the exact constrained optimization of P λ−1
i
subject to P λi = r¯c and Q λi = DT via Lagrange multipliers and strict negativity of
2(t −1) −(t + 1) log t (t > 1), obtaining sharp two-sided bounds on both λ+
min(Lup
k−1(T))
and Tr(G), together with an Itakura–Saito spectral concentration law as D1/r
T /¯c →1.
4. Canonical Closed-Form Families and Exhaustive K6 Extremality (Theorem 5.1).
We prove exact spectra for the 6-vertex RP 2 via the signed Petersen identity A3
signed =
5Asigned, for arbitrary simplicial cones v0∗Y via M(v0∗Y ) = I +Ldown
k−1 (Y ), for triangulated
m-gon fans Fm (Fibonacci determinants F2m−2 and golden-ratio homological stiffness φ2),
and for simplicial bands Br = {{i, i+1, i+2} mod r} (r ≥5, alternating between orientable
cylinders and non-orientable Möbius bands with det′ = L2r −2(−1)r and a strict non-
orientable spectral advantage). Exhaustive enumeration of all 184,756 10-triangle subsets
of K6 proves a striking extremal split between RP 2 (unique minimizer of Tr(G) = 35/6)
and the cones v0 ∗K5 (unique maximizers of λ+
min = 1).
2
Exact Two-Regime Green-Operator Law and Factor-of-2 Spectral-
Gap Collapse
Throughout, let X be a finite weighted k-dimensional cellular or simplicial complex (k ≥1)
with finite cell sets Xk−2, Xk−1, Xk, integer boundary matrices ∂k−1 ∈Z|Xk−2|×|Xk−1| and
∂k ∈Z|Xk−1|×|Xk| satisfying ∂k−1∂k = 0 (for k = 1, take ∂0 = 1⊤
|X0| ∈Z1×|X0| so ker(∂0) is the
3


space of zero-sum 0-chains), and positive k-cell weights Wk = diag(wσ)σ∈Xk (wσ > 0). Put
L := Lup
k−1(X, Wk) = ∂kWk∂⊤
k
⪰0,
G := L+,
where L+ is the Moore–Penrose pseudoinverse of L, and write det′(L) for the product of all
strictly positive eigenvalues of L (with the convention det′(0) := 1) and λ+
min(L) for its smallest
strictly positive eigenvalue (when rank(L) ≥1). Note that W := im(L) = im(∂k) ⊂ker(∂k−1)
and ker(∂k−1) = W ⊕Hk−1(X) orthogonally.
Consider attaching a new k-cell τ of weight w > 0 whose boundary vector b ∈ker(∂k−1) \ {0}
decomposes orthogonally as
b = b∥+ b⊥,
b∥∈W = im(∂k),
b⊥∈Hk−1(X).
(2)
Define the in-image simplicial resistance of b in X by
RX(b) := (b∥)⊤Gb∥≥0,
(3)
and set Lnew := L + w bb⊤and Gnew := L+
new.
Theorem 2.1 (Exact Two-Regime Green Law, Betti Detector, and Factor-of-2 Collapse). Under
the setup above, attaching the weighted k-cell τ yields two mutually exclusive regimes:
(a) Homology-preserving regime (b⊥= 0, equivalently ∆βk−1 = 0 and ∆βk = +1). We
have im(Lnew) = W, rank(Lnew) = rank(L),
Gnew = G −w (Gb)(Gb)⊤
1 + w RX(b) ,
(4)
′
det(Lnew) =
1 + w RX(b)

′
det(L),
(5)
Tr(Gnew) −Tr(G) = −
w ∥Gb∥2
2
1 + w RX(b) < 0,
(6)
and every nonzero eigenvalue moves weakly upward: λ+
j (Lnew) ≥λ+
j (L) for 1 ≤j ≤
rank(L).
(b) Homology-killing regime (b⊥̸= 0, equivalently ∆βk−1 = −1 and ∆βk = 0). We
have im(Lnew) = W ⊕span(b⊥), rank(Lnew) = rank(L) + 1,
Gnew = G −
1
∥b⊥∥2
2

(Gb∥)(b⊥)⊤+ b⊥(Gb∥)⊤
+ w−1 + RX(b)
∥b⊥∥4
2
b⊥(b⊥)⊤, (7)
′
det(Lnew) = w ∥b⊥∥2
2
′
det(L),
(8)
Tr(Gnew) −Tr(G) = +w−1 + RX(b)
∥b⊥∥2
2
> 0.
(9)
In particular, since Lk−1 = Ldown
k−1 ⊕Lup
k−1 orthogonally and Ldown
k−1 is unchanged by attaching
τ, the sign of the full Hodge Kirchhoff increment ∆Tr(L+
k−1) = ∆Tr(G) is an exact
spectral detector of Betti-number transitions: ∆Tr(L+
k−1) < 0
⇐⇒
∆βk = +1, and
∆Tr(L+
k−1) > 0 ⇐⇒∆βk−1 = −1.
(c) Universal factor-of-2 spectral-gap collapse law and Homological Braess Paradox.
Assume b⊥̸= 0 and rank(L) ≥1. Set λold := λ+
min(L), λnew := λ+
min(Lnew), and
Λτ(w) :=
w ∥b⊥∥2
2
1 + w RX(b) > 0.
(10)
4


Then
1
2 min
λold, Λτ(w)
	 ≤
 1
λold
+
1
Λτ(w)
−1
≤λnew ≤min
λold, Λτ(w)
	.
(11)
Moreover:
• (Purely harmonic attachment): if b∥= 0, then λnew = min{λold, w∥b⊥∥2
2} identically;
• (Strict Homological Braess Collapse): for any fixed w > 0 with Λτ(w) < λold, (11)
gives λnew(w) < λold immediately; moreover, whenever λold is simple with unit
eigenvector v1 satisfying ⟨v1, b∥⟩̸= 0, the strict inequality λnew(w) < λold holds
for every w > 0. As w →+∞, λnew(w) increases monotonically to a finite limit
λnew(∞) ≤min{λold, ∥b⊥∥2
2/RX(b)} (with the convention ∥b⊥∥2
2/0 := +∞when
b∥= 0);
• (Sharpness of 1/2): attaching a bridge edge ew = (2, 3) of weight w > 0 to the disjoint
union K2 ⊔K2 of two unit-weight edges (1, 2) and (3, 4) gives λold = 2, Λew(∞) = 2,
and λnew(w) = 1 + w −
√
w2 + 1 →1 = 1
2 min{λold, Λew(∞)} as w →+∞.
Proof. Part (a). Since b = b∥∈W = im(L) and b ̸= 0, we have im(Lnew) = W, so βk−1 =
dim ker(∂k−1) −rank(∂k) is unchanged and by rank–nullity βk = dim ker(∂k) increases by 1.
Restricted to W, L|W ≻0 is invertible with inverse G|W , and Gb ̸= 0 (since b ∈W \ {0}).
Equations (4)–(5) are the Sherman–Morrison and matrix-determinant formulas on W, taking
traces gives (6) (strictly negative since ∥Gb∥2 > 0), and Weyl’s monotonicity theorem gives
λ+
j (Lnew) ≥λ+
j (L).
Part (b). Since b⊥̸= 0, b /∈W, so rank(∂k) increases by 1, whence ∆βk−1 = −1 and ∆βk = 0.
Write ˆz := b⊥/∥b⊥∥2 and z := ∥b⊥∥2 > 0. On the orthogonal direct sum W ⊕span(ˆz) = im(Lnew),
the operators Lnew and the right-hand side M of (7) have the 2 × 2 block forms
Lnew


W⊕Rˆz =
 
L|W + w b∥(b∥)⊤
wz b∥
wz (b∥)⊤
wz2
!
,
M


W⊕Rˆz =
 
G|W
−z−1Gb∥
−z−1(Gb∥)⊤
z−2(w−1 + RX(b))
!
,
(12)
and both vanish on (W ⊕Rˆz)⊥. Direct block multiplication verifies (Lnew|W⊕Rˆz)(M|W⊕Rˆz) =
IW⊕Rˆz:
(1, 1) : (L|W + w b∥(b∥)⊤)G|W −w b∥(b∥)⊤G|W = L|W G|W = IW ,
(1, 2) : −z−1(L|W + w b∥(b∥)⊤)Gb∥+ wz−1(w−1 + RX(b)) b∥= −z−1(1 + wRX)b∥+ z−1(1 + wRX)b∥= 0,
(2, 1) : wz(b∥)⊤G|W −wz(b∥)⊤G|W = 0,
(2, 2) : −w(b∥)⊤Gb∥+ w(w−1 + RX(b)) = −wRX + 1 + wRX = 1.
Since M is symmetric and maps (W ⊕Rˆz)⊥to 0, M = L+
new = Gnew, proving (7). Taking the
Schur complement of the (2, 2) block wz2 > 0 in Lnew|W⊕Rˆz gives
L|W + w b∥(b∥)⊤ −(wz b∥)(wz2)−1(wz (b∥)⊤) = L|W ,
so det′(Lnew) = (wz2) det′(L), proving (8). Taking the trace of (12) immediately yields (9),
which is strictly positive since w−1 > 0 and RX(b) ≥0. Because Lk−1 = Ldown
k−1 ⊕Lup
k−1 is an
orthogonal direct sum and attaching a k-cell does not alter ∂k−1, we have ∆Tr(L+
k−1) = ∆Tr(G),
giving the exact Betti-transition sign detector.
Part (c). On W ⊕Rˆz, λ−1
new = ∥Gnew∥op = λmax(Gnew). Because G|W and the 1 × 1 entry
z−2(w−1 + RX(b)) = Λτ(w)−1 are principal submatrices of Gnew|W⊕Rˆz, Cauchy’s interlacing
theorem yields
1
λnew
≥max
 1
λold
,
1
Λτ(w)

⇐⇒λnew ≤min
λold, Λτ(w)
	.
5


For the lower bound, observe from (12) the exact positive-semidefinite factorization
Gnew


W⊕Rˆz = XX⊤+ w−1
z2
ˆzˆz⊤,
X :=
 
(G|W )1/2
−z−1(G|W )1/2b∥⊤
!
.
(13)
Indeed, (XX⊤)11 = G|W , (XX⊤)12 = −z−1Gb∥, and (XX⊤)22 = z−2∥(G|W )1/2b∥∥2
2 = z−2RX(b).
Using ∥XX⊤∥op = ∥X⊤X∥op and the triangle inequality for the operator norm,
1
λnew
= ∥Gnew∥op ≤


G|W + 1
z2
(G|W )1/2b∥(G|W )1/2b∥⊤


op
+ w−1
z2
≤∥G|W ∥op + ∥(G|W )1/2b∥∥2
2
z2
+ w−1
z2
=
1
λold
+
1
Λτ(w).
Inverting gives the second inequality in (11), and noting 1
a + 1
b ≤
2
min(a,b) gives the first.
If b∥= 0, (12) is block diagonal, so λnew = min{λold, w∥b⊥∥2
2}. If λold is simple with unit
eigenvector v1 ∈W and ⟨v1, b∥⟩̸= 0, then the 2 × 2 compression of Gnew onto span(v1, ˆz) has
diagonal entries a = λ−1
old, d = Λτ(w)−1, and nonzero off-diagonal entry c = −⟨v1,b∥⟩
λoldz ̸= 0; its top
eigenvalue 1
2(a + d +
p
(a −d)2 + 4c2) strictly exceeds max(a, d) ≥λ−1
old, forcing λnew(w) < λold
for all w > 0. By Weyl’s inequality, w 7→λnew(w) is nondecreasing and bounded above by
min{λold, ∥b⊥∥2
2/RX(b)}.
Finally, for K2 ⊔K2 on vertices {1, 2, 3, 4} with unit edges (1, 2) and (3, 4), L =
 1 −1
−1 1
 ⊕
 1 −1
−1 1
 has λold = 2. For the bridge b = e2 −e3, b⊥= 1
2(e1 + e2 −e3 −e4) has ∥b⊥∥2
2 = 1,
and b∥=
1
2(e2 −e1) + 1
2(e4 −e3) satisfies Lb∥= 2b∥and ∥b∥∥2
2 = 1, so RX(b) =
1
2 and
Λew(∞) = 2 = λold. Restricting L + wbb⊤to the odd-symmetry subspace span(e1 −e4, e2 −e3)
yields
 1
−1
−1 1+2w
, whose smaller eigenvalue is λnew(w) = 1 + w −
√
w2 + 1 →1 = 1
2λold as
w →∞(while on the even-symmetry orthogonal complement e1 + e4 −e2 −e3, the eigenvalue
stays 2).
3
Integral Torsion–Lattice Duality in All Dimensions
We now connect the spectral determinant det′(Lup
k−1) to integral homology torsion across arbitrary
dimensions k ≥1, without assuming that the underlying (k −1)-skeleton is rationally (k −2)-
acyclic.
Let Y be a finite (k −1)-dimensional cell or simplicial complex (k ≥1) with integer boundary
operator ∂k−1 ∈Zp×m (m = |Yk−1|, p = |Yk−2|; for k = 1, p = 1 and ∂0 = 1⊤
m).
Let
s := rank(∂k−1), so the integer (k −1)-cycle lattice ZZ
k−1(Y ) := kerZ(∂k−1) ⊂Zm has rank
r := m −s = βk−1(Y ) (reduced ˜β0(Y ) for k = 1). Assume r ≥1. For any integer matrix
M ∈Zp×q, let | Tor(coker(M))| denote the product of the nonzero invariant factors in the
Smith Normal Form of M; for M = ∂k−1, since im(∂k−2) is free abelian, Tor(coker(∂k−1)) =
Tor( ˜Hk−2(Y ; Z)) =: Tk−2(Y ) (with |T−1| = |T0| = 1). Let Bk−1(Y ) be the set of all s-element
subsets S ⊂Yk−1 such that the column submatrix ∂k−1|S ∈Zp×s has rank s, and define the
generalized Kalai torsion count
τk−1(Y ) :=
X
S∈Bk−1(Y )


Tor
coker(∂k−1|S)


2.
(14)
Notice that for k = 1, s = 1 and τ0(Y ) = |Y0|; for k = 2 and connected Y , B1(Y ) is the set of
spanning trees of Y and τ1(Y ) is the classical spanning-tree count; and whenever ˜Hk−2(Y ; Q) = 0,
τk−1(Y ) = P
S∈Tk−1(Y ) |Tk−2(YS)|2 is Kalai’s torsion-weighted (k −1)-acycle count [4, 1].
Recall that for a rank-d sublattice Λ ⊂Zm with Z-basis given by the rows of A ∈Zd×m, its
squared covolume is vol(Λ)2 := det(AA⊤) ∈Z>0, independent of the choice of Z-basis.
6


Theorem 3.1 (Integral Torsion–Lattice Duality and Weighted Kalai–Kirchhoff Law). Let Y be
a finite (k −1)-dimensional cell/simplicial complex (k ≥1) with r = βk−1(Y ) ≥1.
(a) Exact primitive-lattice covolume identity. Regardless of βk−2(Y ) and Tk−2(Y ),
vol
ZZ
k−1(Y )
2 =
τk−1(Y )
|Tk−2(Y )|2 .
(15)
(b) Weighted Kalai–Kirchhoff determinant factorization. Let X = Y ∪Xk be formed by
attaching weighted k-cells (wσ > 0) with boundaries in ZZ
k−1(Y ) such that ˜Hk−1(X; Q) = 0
(i.e., rank(∂k) = r), and let Tk(X) denote the set of spanning k-acycles T ⊂Xk (|T| = r,
rank(∂k|T ) = r), each with finite torsion t(T) := | ˜Hk−1(Y ∪T; Z)| = [ZZ
k−1(Y ) : imZ(∂k|T )].
Then for every T ∈Tk(X) and for the full complex X,
′
det
Lup
k−1(Y ∪T, w)
 =
t(T)2
|Tk−2(Y )|2 τk−1(Y )
Y
σ∈T
wσ,
′
det
Lup
k−1(X, w)
 =
τk−1(Y )
|Tk−2(Y )|2
X
T∈Tk(X)
t(T)2 Y
σ∈T
(16)
(c) Higher-dimensional effective resistance and bridge dichotomy. For every σ ∈Xk,
define the simplicial effective resistance Rk(σ) := wσ b⊤
σ (Lup
k−1(X, w))+bσ ∈[0, 1]. Then
Rk(σ) =
P
T∈Tk(X), σ∈T t(T)2 Q
ρ∈T wρ
P
T∈Tk(X) t(T)2 Q
ρ∈T wρ
,
X
σ∈Xk
Rk(σ) = βk−1(Y ).
(17)
Moreover, deleting σ multiplies det′(Lup
k−1) by 1 −Rk(σ) whenever Rk(σ) < 1 (∆βk−1 = 0),
whereas Rk(σ) = 1 if and only if σ is a homological k-bridge (σ ∈T for all T ∈Tk(X),
∆βk−1 = +1), in which case det′(Lup
k−1(X)) = wσ ∥b⊥
σ (X \ σ)∥2
2 det′(Lup
k−1(X \ σ)).
Proof. Part (a). Compute the Smith Normal Form of ∂k−1 ∈Zp×m: there exist unimodular
matrices U ∈GLp(Z) and V ∈GLm(Z) such that
∂k−1 = U
 
D
0
0
0
!
V,
D = diag(d1, . . . , ds),
di ∈Z>0,
s
Y
i=1
di = |Tk−2(Y )|.
Partition V =
A
C
 with A ∈Zs×m and C ∈Zr×m, and partition V −1 = (E F) with E ∈Zm×s
and F ∈Zm×r. Because V is unimodular, the rows of A form a Z-basis of a primitive rank-s
sublattice Λ ⊂Zm, while AF = 0 and rank(F) = r show that the columns of F form a Z-basis
of its orthogonal complement Λ⊥= kerZ(A) = kerZ(∂k−1) = ZZ
k−1(Y )!
We first recall the elementary proof of primitive orthogonal lattice duality vol(Λ⊥) = vol(Λ):
since V =
A
C
 ∈GLm(Z) satisfies | det V | = 1, AF = 0, and CF = Ir, direct block multiplication
gives
A
C
(A⊤F) =
 AA⊤0
CA⊤Ir
, whence | det(A⊤F)| = | det V | · | det(A⊤F)| = det(AA⊤). On
the other hand, AF = 0 implies (A⊤F)⊤(A⊤F) = diag(AA⊤, F ⊤F), so det(A⊤F)2 =
det(AA⊤) det(F ⊤F). Equating det(AA⊤)2 = det(AA⊤) det(F ⊤F) and dividing by det(AA⊤) >
0 gives det(F ⊤F) = det(AA⊤), i.e., vol(ZZ
k−1(Y ))2 = vol(Λ)2.
Next, for any S ⊂{1, . . . , m} of size s, the column submatrix is ∂k−1|S = U
DAS
0
, where
AS ∈Zs×s consists of the columns of A indexed by S. Because U ∈GLp(Z) is unimodular,
∂k−1|S has rank s iff det(AS) ̸= 0, in which case the torsion order of coker(∂k−1|S) equals


Tor
coker(∂k−1|S)


 = | det(DAS)| =
 s
Y
i=1
di
!
| det(AS)| = |Tk−2(Y )| | det(AS)|.
Squaring and summing over all S ∈Bk−1(Y ), and applying the Cauchy–Binet formula to AA⊤,
gives
τk−1(Y ) = |Tk−2(Y )|2 X
|S|=s
(det AS)2 = |Tk−2(Y )|2 det(AA⊤) = |Tk−2(Y )|2 vol
ZZ
k−1(Y )
2,
7


proving (15).
Part (b). Using the Z-basis F ∈Zm×r of ZZ
k−1(Y ), every column of ∂k lies in ZZ
k−1(Y ), so ∂k = FΦ
for a unique integer matrix Φ ∈Zr×|Xk|. For any spanning k-acycle T ∈Tk(X), the submatrix
ΦT ∈Zr×r is nonsingular with | det ΦT | = [ZZ
k−1(Y ) : imZ(∂k|T )] = t(T). Since Lup
k−1(Y ∪T, w) =
(∂k|T )WT (∂k|T )⊤shares its r nonzero eigenvalues with W 1/2
T
(∂k|T )⊤(∂k|T )W 1/2
T
, we obtain
′
det
Lup
k−1(Y ∪T, w)
 =
 Y
σ∈T
wσ
!
det
Φ⊤
T F ⊤FΦT
 = t(T)2 vol
ZZ
k−1(Y )
2 Y
σ∈T
wσ,
giving the first identity of (16) via (15). For the full complex X, Lup
k−1(X, w) = F(ΦWkΦ⊤)F ⊤
shares its r nonzero eigenvalues with (F ⊤F)1/2(ΦWkΦ⊤)(F ⊤F)1/2, whose determinant by
Cauchy–Binet is det(F ⊤F) P
T∈Tk(X)(det ΦT )2 Q
σ∈T wσ, proving the second identity of (16).
Part (c). Write f(w) := det′(Lup
k−1(X, w)). By Jacobi’s formula on the r-dimensional space
W = im(∂k),
wσ
∂
∂wσ
log f(w) = wσ Tr
G bσb⊤
σ
 = wσ b⊤
σ Gbσ = Rk(σ).
Differentiating the multilinear polynomial (16) gives the marginal formula in (17), and summing
over σ ∈Xk yields P
σ Rk(σ) = Tr(GL) = r = βk−1(Y ). Finally, by (17), Rk(σ) = 1 iff every
T ∈Tk(X) contains σ, i.e., removing σ drops rank(∂k) by 1 (a homological k-bridge), in which
case Theorem 2.1(b) gives det′(L(X)) = wσ∥b⊥
σ (X \ σ)∥2
2 det′(L(X \ σ)); if Rk(σ) < 1, removing
σ preserves rank(∂k) and setting wσ →0 in (16) gives det′(L(X \ σ)) = (1 −Rk(σ)) det′(L(X))
(equivalently Theorem 2.1(a) in reverse).
4
Dual-Stiffness Kirchhoff Law, Sharp Extremal Bounds, and
Torsion Concentration
Consider now an unweighted spanning k-acycle T (wσ ≡1, r = |T| = βk−1(Y ) ≥2) of a
(k −1)-skeleton Y . Because ∂k|T has full column rank r, the nonzero eigenvalues λ1 ≥λ2 ≥· · · ≥
λr = λ+
min(Lup
k−1(T)) > 0 coincide with the eigenvalues of the r × r positive definite boundary
Gram matrix
M(T) := (∂k|T )⊤(∂k|T ) ≻0.
Write cτ := ∥bτ∥2
2 = M(T)ττ (for any simplicial complex, cτ = k + 1 uniformly), ¯c := 1
r
P
τ∈T cτ,
and DT := det′(Lup
k−1(T)) = det(M(T)) =
t(T)2
|Tk−2(Y )|2 τk−1(Y ). By AM–GM, DT ≤¯c r, so the
Kalai–Hadamard efficiency
α(T) := D1/r
T
¯c
= 1
¯c
 
t(T)2 τk−1(Y )
|Tk−2(Y )|2
!1/r
∈(0, 1]
(18)
is well defined, with α(T) = 1 if and only if M(T) = ¯c Ir.
Theorem 4.1 (Dual-Stiffness Identity, Sharp Reverse AM–GM Sandwich, and Torsion Concen-
tration). Let T be an unweighted spanning k-acycle with r = |T| ≥2, mean boundary norm ¯c,
determinant DT , and efficiency α(T) ∈(0, 1].
(a) Exact dual-stiffness Kirchhoff–Hodge identity. For each τ ∈T, define its homolog-
ical stiffness in T by σT (τ) := ∥b⊥
τ (T \ τ)∥2
2 ∈(0, cτ]. Then σT (τ) =
(M(T)−1)ττ
−1 =
det(M(T))/ det(M(T \ τ)), and
Tr
(Lup
k−1(T))+ = Tr
M(T)−1 =
X
τ∈T
1
σT (τ) ≥
X
τ∈T
1
cτ
,
λ+
min(Lup
k−1(T)) ≤min
τ∈T σT (τ).
(19)
8


(b) Sharp two-sided extremal sandwich for λ+
min and Tr(G). Let g(λ) := λ
 r¯c−λ
r−1
r−1
on (0, r¯c). If DT < ¯c r, then g(λ) = DT has a unique root λ∗= λ∗(r, ¯c, DT ) ∈(0, ¯c) and
a unique root λ∗= λ∗(r, ¯c, DT ) ∈(¯c, r¯c) (for DT = ¯c r, set λ∗= λ∗= ¯c). Every nonzero
eigenvalue λi of Lup
k−1(T) satisfies
DT
e ¯c r−1 ≤
DT
r
r−1¯c
r−1 ≤λ∗(r, ¯c, DT ) ≤λ+
min(Lup
k−1(T)) ≤D1/r
T
≤λmax(Lup
k−1(T)) ≤λ∗(r, ¯c, DT ),
(20)
and the Kirchhoff–Hodge total resistance satisfies the sharp two-sided extremal sandwich
r D−1/r
T
≤
1
λ∗+ (r −1)2
r¯c −λ∗
≤Tr
(Lup
k−1(T))+ ≤
1
λ∗
+ (r −1)2
r¯c −λ∗
.
(21)
On the spectral constraint set Ω:= {λ ∈Rr
>0 : P λi = r¯c, Q λi = DT }, the middle
two inequalities in (21) are both sharp (and strictly tighten the unconstrained AM–GM
bound rD−1/r
T
whenever DT < ¯c r): the constrained minimum is attained uniquely (up to
permutation) by
λ∗, r¯c−λ∗
r−1 , . . . , r¯c−λ∗
r−1
 and the constrained maximum is attained uniquely
by
λ∗, r¯c−λ∗
r−1 , . . . , r¯c−λ∗
r−1
.
(c) Torsion-forced Itakura–Saito spectral concentration. The eigenvalues {λi}r
i=1 obey
the exact Bregman / Itakura–Saito identity
1
r
r
X
i=1
λi
¯c −1 −log λi
¯c

= log
1
α(T).
(22)
Since ϕ(u) := u −1 −log u ≥0 vanishes iff u = 1, any sequence of spanning k-acycles
with α(T) →1 has empirical normalized eigenvalue distribution 1
r
Pr
i=1 δλi/¯c converging
weakly to δ1; furthermore, at fixed rank r (or for growing r under the rate condition
α(T) = 1 −o(r−1)), max1≤i≤r |λi/¯c −1| →0 uniformly (and hence maxi |λi −¯c| →0
and 1
r Tr((Lup
k−1(T))+) −¯c−1 →0 whenever ¯c stays bounded away from 0 and ∞, as holds
automatically for simplicial complexes with ¯c = k + 1).
Proof. Part (a). Deleting τ from T gives det(M(T)) = σT (τ) det(M(T \ τ)) by Theorem 2.1(b)
(with w = 1). By Cramer’s rule, (M(T)−1)ττ = det(M(T \τ))/ det(M(T)) = σT (τ)−1. Summing
over τ ∈T yields Tr((Lup
k−1(T))+) = Tr(M(T)−1) = P
τ σT (τ)−1, and since σT (τ) = ∥b⊥
τ ∥2
2 ≤
∥bτ∥2
2 = cτ, we get Tr(M(T)−1) ≥P
τ c−1
τ . Moreover, λ+
min(Lup
k−1(T))−1 = λmax(M(T)−1) ≥
maxτ(M(T)−1)ττ = maxτ σT (τ)−1, giving λ+
min ≤minτ σT (τ).
Part (b). Notice that Pr
i=1 λi = Tr(M(T)) = r¯c and Qr
i=1 λi = DT . For any single index j,
applying AM–GM to the remaining r −1 positive eigenvalues yields
DT = λj
Y
i̸=j
λi ≤λj
r¯c −λj
r −1
r−1
= g(λj).
Differentiating g(λ) gives g′(λ) =
r(¯c−λ)
r¯c−λ
 r¯c−λ
r−1
r−1, which is strictly positive on (0, ¯c) and
strictly negative on (¯c, r¯c), with g(0) = g(r¯c) = 0 and g(¯c) = ¯c r. Therefore g(λj) ≥DT
forces λ∗≤λj ≤λ∗for every j. Furthermore, DT = g(λ∗) ≤λ∗
r
r−1¯c
r−1 < λ∗e ¯c r−1 (as
(1 +
1
r−1)r−1 < e), while λ+
min ≤(Q λi)1/r = D1/r
T
≤λmax, establishing (20).
For (21), if DT = ¯c r then Ω= {(¯c, . . . , ¯c)} and all terms in (21) equal r/¯c. Assume DT < ¯c r,
and consider both the global minimum and global maximum of F(λ) := Pr
i=1 λ−1
i
on the compact
constraint set Ω= {λ ∈Rr
>0 : P λi = r¯c, Q λi = DT }. Since λi ≥λ∗> 0 on Ω, Ωis compact
and nonempty, and the constraint gradients 1r and (λ−1
1 , . . . , λ−1
r ) are linearly independent at
9


every point of Ω(as λ ̸= (¯c, . . . , ¯c)). Hence every constrained extremum (minimizer or maximizer)
λ ∈Ωobeys the Lagrange-multiplier condition
−1
λ2
i
= γ1 + γ2
λi
⇐⇒γ1λ2
i + γ2λi + 1 = 0
(i = 1, . . . , r).
Because this quadratic equation has at most two distinct positive roots 0 < x1 < x2, every
constrained extremum has the two-level form (x(m)
1
, x(r−m)
2
) for some integer m ∈{1, . . . , r −1},
where mx1 + (r −m)x2 = r¯c and xm
1 xr−m
2
= DT .
Treat m as a continuous parameter on [1, r −1]. For each m ∈[1, r −1], the unique pair
0 < x1(m) < ¯c < x2(m) satisfying mx1 + (r −m)x2 = r¯c and m log x1 + (r −m) log x2 = log DT
is smooth by the implicit function theorem (Jacobian determinant m(r −m)(x−1
2
−x−1
1 ) < 0).
Setting u := mx′
1(m) and v := (r −m)x′
2(m), differentiating both constraints with respect to m
gives
u + v = x2 −x1,
u
x1
+ v
x2
= log x2
x1
.
Putting t := x2/x1 > 1, solving this 2 × 2 linear system yields
u =
x1x2
x2 −x1

log t −1 + 1
t

,
v =
x1x2
x2 −x1
(t −1 −log t) .
Substituting into
d
dmF(m) =
 1
x1 −1
x2
 −u
x2
1 −v
x2
2 and multiplying by x2 > 0, we obtain the exact
identity
x2
dF
dm = (t −1) −
t
t −1

t

log t −1 + 1
t

+ 1
t (t −1 −log t)

= (t −1) −
t
t −1
"
t2 −1
t
log t −(t −1)2
t
#
= 2(t −1) −(t + 1) log t =: ψ(t).
Now ψ(1) = 0, ψ′(t) = 1 −t−1 −log t has ψ′(1) = 0, and ψ′′(t) = t−2 −t−1 = −(t −1)/t2 < 0
for all t > 1. Hence ψ(t) < 0 strictly for all t > 1, so F(m) is strictly decreasing on [1, r −1].
The unique global maximum over m ∈{1, . . . , r −1} is therefore attained at m = 1 (where
x1 = λ∗and x2 = r¯c−λ∗
r−1 ), and the unique global minimum over m ∈{1, . . . , r −1} is attained
at m = r −1 (where x2 = λ∗and x1 = r¯c−λ∗
r−1 ), yielding (21) (while the leftmost inequality
rD−1/r
T
< F(r −1) holds strictly by AM–GM whenever DT < ¯c r).
Part (c).
Summing
λi
¯c −1 −log λi
¯c
over i = 1, . . . , r uses P λi = r¯c and P log(λi/¯c) =
log(DT /¯c r) = r log α(T), immediately yielding (22). Note that for any j, ϕ(λj/¯c) ≤r log(1/α(T))
(and even without r-dependence, g(λ)/¯c r = α(T)r forces λ∗→¯c and λ∗→¯c as α(T) →1 at fixed
r, while for growing r, (22) forces convergence in empirical distribution, and α(T) = 1 −o(r−1)
forces uniform convergence maxi |λi −¯c| →0).
5
Canonical Closed-Form Families and Exhaustive K6 Torsion
Extremality
We now evaluate exact Hodge up-Laplacian spectra and Kirchhoff–Hodge resistances across four
canonical families and resolve the complete extremal landscape on K6.
Theorem 5.1 (Canonical Exact Spectra and Exhaustive K6 Extremal Split).
(a) Exact spec-
trum of RP 2 via signed Petersen algebra. For the 6-vertex hemi-icosahedral tri-
angulation of RP 2 on K(1)
6
(10 triangles, t(RP 2) = 2), the Gram matrix decomposes as
M(RP 2) = 3I10+Asigned, where Asigned is a {0, ±1}-signed adjacency matrix of the 3-regular
10


Petersen graph satisfying the exact cubic identity A3
signed = 5Asigned and Tr(A2
signed) = 30.
Consequently,
spec+Lup
1 (RP 2)
 =
(3−
√
5)(3), 3(4), (3+
√
5)(3)	,
′
det
Lup
1 (RP 2)
 = 5184,
Tr
(Lup
1 (RP 2))+ = 35
6
(23)
and every triangle τ ∈RP 2 has identical homological stiffness σRP 2(τ) = 12/7.
(b) Exact spectrum of arbitrary simplicial cones v0 ∗Y . Let Y be any finite (k −1)-
dimensional simplicial complex (k ≥1) and let C(Y ) = v0 ∗Y be the cone obtained by
joining a new apex vertex v0 to every simplex of Y (attaching k-simplices v0 ∗σ for all
σ ∈Yk−1). Then C(Y ) is a torsion-free spanning k-acycle whose boundary Gram matrix
satisfies the exact operator identity
M(v0 ∗Y ) = I|Yk−1| + ∂k−1(Y )⊤∂k−1(Y ) = I|Yk−1| + Ldown
k−1 (Y ).
(24)
In particular, spec+(Lup
k−1(v0 ∗Y )) = {1(βk−1(Y ))} ∪{1 + µ : µ ∈spec+(Lup
k−2(Y ))} (where
for k = 1, β0(Y ) denotes the reduced Betti number ˜β0(Y ) = |Y0|−1 and Lup
−1(Y ) = ∂0∂⊤
0 =
|Y0|). For Y = K(1)
n−1 (n ≥4, k = 2), the cone v0 ∗Kn−1 on K(1)
n
has exact spectrum
{1((n−2
2 )), n(n−2)}, det′ = nn−2, λ+
min = 1, and Tr(G) =
n−2
2
 + n−2
n .
(c) Fibonacci fans Fm and orientation-parity bands Br.
• For the triangulated m-gon fan Fm = {(0, i, i + 1) : 1 ≤i ≤m −2} (m ≥4, r = m −2
triangles),
λj
Lup
1 (Fm)
 = 3 −2 cos

jπ
m −1

(1 ≤j ≤m −2),
′
det
Lup
1 (Fm)
 = F2m−2,
where Fn denotes the Fibonacci sequence (F1 = F2 = 1), and the closing triangle’s
homological stiffness is σFm(τm−2) = F2m−2/F2m−4 →φ2 = 3+
√
5
2
.
• For every integer r ≥5, let Br := {{i, i + 1, i + 2} (mod r) : 0 ≤i ≤r −1} be the
r-triangle cyclic simplicial band on Zr. Then Br is a triangulated orientable cylinder
when r is even and a triangulated non-orientable Möbius band when r is odd, with
exact spectra and Lucas determinants (L0 = 2, L1 = 1, Ln = Ln−1 + Ln−2):
(r even, cylinder):
λj = 3 −2 cos
2πj
r

(0 ≤j ≤r −1),
λ+
min = 1,
′
det
Lup
1 (Br)
 = L2r −2,
(25)
(r odd, Möbius):
λj = 3 −2 cos
(2j −1)π
r

(1 ≤j ≤r),
λ+
min = 3 −2 cos
π
r

> 1,
′
det
Lup
1 (Br)
 = L2r + 2.
(26)
(d) Exhaustive K6 extremal split. Among all
20
10
 = 184,756 subsets of 10 triangles on K6,
exactly 46,620 are spanning 2-acycles: 46,608 torsion-free (t = 1) and 12 isomorphic copies
of RP 2 (t = 2), verifying Kalai’s identity 46,608 + 12 · 22 = 66 = 46,656. Across all 46,620
spanning 2-acycles:
• the 12 copies of RP 2 (t = 2) are the unique global minimizers of the Kirchhoff–Hodge
resistance (Tr(G) = 35/6 ≈5.8333 vs. mint=1 Tr(G) = 20/3 ≈6.6667);
• the 6 torsion-free cones v0∗K5 (t = 1) achieve λ+
min = 1 (strictly exceeding λ+
min(RP 2) =
3 −
√
5 ≈0.7639) and uniquely minimize Tr(G) within the t = 1 class (20/3).
11


Proof. Part (a). Realize the 6-vertex RP 2 as the quotient of the icosahedron by antipodal
pairs: its 10 triangles are (0, 1, 2), (0, 2, 3), (0, 3, 4), (0, 4, 5), (0, 1, 5), (1, 2, 4), (2, 3, 5), (1, 3, 4),
(2, 4, 5), (1, 3, 5), covering each of the 15 edges of K6 exactly twice. Thus every diagonal entry of
M(RP 2) is 3, and each row of Asigned := M(RP 2) −3I10 has exactly three nonzero entries in
{±1} (one per edge of the triangle), so the underlying unsigned support graph is 3-regular on 10
vertices with girth 5 (two triangles sharing an edge determine 4 vertices; two triangles sharing a
vertex cannot close a 3- or 4-cycle in the face-adjacency graph of the hemi-icosahedron), i.e., the
Petersen graph, and Tr(A2
signed) = 10 · 3 = 30.
Every pair of non-adjacent faces τ, τ ′ in the hemi-icosahedron shares a unique common
neighbor face ρ (since the Petersen graph is strongly regular with parameters (10, 3, 0, 1)), so
(A2
signed)ττ ′ ∈{±1} for all non-adjacent pairs, while (A2
signed)ττ = 3 and (A2
signed)ττ ′ = 0 for
adjacent pairs. Because the automorphism group A5 acts transitively on flags (face, edge, vertex)
of the hemi-icosahedron (with sign changes by diagonal ±1 re-orientations of triangles), Asigned
is orthogonally conjugate to itself under A5, and we check directly on the single base triangle
τ0 = (0, 1, 2) (by A5 transitivity on the 10 triangles and 30 directed edges) that every entry of
A3
signed equals 5Asigned:
• for τ = τ0: (A3
signed)τ0τ0 = 0 (no triangles in the Petersen graph);
• for an adjacent face τ1 = (0, 2, 3) (sharing edge (0, 2), inner product s := (Asigned)τ0τ1 = −1):
because the Petersen graph has girth 5 (no 3- or 4-cycles), every length-3 walk from τ0 to τ1
must backtrack across an edge incident to τ0 or τ1. There are exactly 5 such walks: three of
the form τ0 →x →τ0 →τ1 (for the 3 neighbors x of τ0, each contributing (Asigned)2
τ0xs = s)
and two additional walks τ0 →τ1 →y →τ1 (for the 2 neighbors y ∈{(0, 3, 4), (2, 3, 5)}
of τ1 other than τ0, each contributing s (Asigned)2
τ1y = s). Summing all 5 walks yields
(A3
signed)τ0τ1 = 5s = 5(Asigned)τ0τ1;
• for a non-adjacent face τ2 = (0, 3, 4): the 3 neighbors of τ2 are (0, 2, 3), (0, 4, 5), (1, 3, 4), of
which (0, 2, 3) is adjacent to τ0 and (0, 4, 5), (1, 3, 4) are at distance 2 from τ0; the signed
length-3 walks from τ0 to τ2 through the two length-5 cycles cancel identically (+1−1 = 0),
giving (A3
signed)τ0τ2 = 0.
Hence A3
signed = 5Asigned, so the eigenvalues of Asigned lie in {−
√
5, 0, +
√
5}. Since Tr(Asigned) = 0
and Tr(A2
signed) = 30 = 5(m+ + m−), we obtain m+ = m−= 3 and m0 = 4. Shifting by 3I10
gives (23):
′
det(Lup
1 (RP 2)) = (3 −
√
5)334(3 +
√
5)3 = 43 · 81 = 5184 = 22 · 64,
and Tr(M(RP 2)−1) = 3(
1
3−
√
5 +
1
3+
√
5) + 4
3 = 9
2 + 4
3 = 35
6 . By A5-transitivity on the 10 triangles,
(M(RP 2)−1)ττ = 1
10 · 35
6 = 7
12, so σRP 2(τ) = 12/7 uniformly.
Part (b). Orient each cone k-simplex as [v0, σ] for σ ∈Yk−1. Its boundary is ∂k[v0, σ] =
σ −v0 ∗∂k−1σ, where the base (k −1)-simplices σ ∈Yk−1 are disjoint from the spoke (k −1)-
simplices v0 ∗ρ (ρ ∈Yk−2). Hence the boundary matrix of v0 ∗Y has the two-block column form
∂k(v0 ∗Y ) =
 I|Yk−1|
−∂k−1(Y )
, immediately giving
M(v0 ∗Y ) = ∂k(v0 ∗Y )⊤∂k(v0 ∗Y ) = I|Yk−1| + ∂k−1(Y )⊤∂k−1(Y ) = I|Yk−1| + Ldown
k−1 (Y ),
proving (24). Since Ldown
k−1 (Y ) has nullity βk−1(Y ) and nonzero spectrum equal to spec+(Lup
k−2(Y )),
the spectral formula follows immediately. Furthermore, v0 ∗Y is contractible, hence Z-acyclic
(t = 1). For Y = K(1)
n−1, Lup
0 (Kn−1) has eigenvalue n −1 with multiplicity n −2 and β1(Kn−1) =
n−2
2
, giving spec+ = {1((n−2
2 )), n(n−2)}, det′ = nn−2, and Tr(G) =
n−2
2
 + n−2
n .
12


Part (c). For the fan Fm, orient each triangle τi = [0, i, i+1] (1 ≤i ≤m−2). Consecutive triangles
τi, τi+1 share the single interior spoke edge (0, i+1) with opposite signs (+1 in ∂2τi, −1 in ∂2τi+1),
while non-consecutive triangles are edge-disjoint. Thus M(Fm) is the (m−2)×(m−2) tridiagonal
Toeplitz matrix Tm−2(3, −1) with diagonal 3 and sub/super-diagonal −1, whose eigenvalues are
3 −2 cos( jπ
m−1) (1 ≤j ≤m −2). Its determinant dr := det Tr(3, −1) satisfies dr = 3dr−1 −dr−2
with d1 = 3 = F4, d2 = 8 = F6, hence dr = F2r+2 by induction (using F2r+2 = 3F2r −F2r−2),
and Theorem 4.1(a) gives σFm(τm−2) = dm−2/dm−3 = F2m−2/F2m−4 →φ2.
For the cyclic band Br (r ≥5), the 2r edges are the r interior rung edges {i, i + 1}
(each in two consecutive triangles τi−1, τi) and the r boundary edges {i, i + 2} (each in one
triangle, all distinct from the rung edges since r ≥5). When r is even, the boundary edges
decompose into two disjoint cycles of length r/2 (an orientable cylinder); when r is odd,
they form a single boundary cycle of length r (a non-orientable Möbius band). Orienting
τi := (−1)i[i, i + 1, i + 2] for 0 ≤i ≤r −1 (with cyclic vertex ordering (i, i + 1, i + 2)
in Zr), every interior rung {i + 1, i + 2} (0 ≤i ≤r −2) gives inner product −1 between
τi and τi+1, whereas on the closing rung {0, 1} shared by τr−1 = (−1)r−1[r −1, 0, 1] and
τ0 = +[0, 1, 2], the boundary coefficient of (0, 1) is (−1)r−1 in τr−1 and +1 in τ0, yielding
inner product (−1)r−1. Hence M(Br) is the circulant matrix circ(3, −1, 0, . . . , 0, −1) for even r
(diagonalized by ωj = e2πij/r, giving (25)) and the skew-circulant matrix with seam +1 for odd
r (diagonalized by ζj = ei(2j−1)π/r, giving (26)). Since φ = 1+
√
5
2
satisfies φ2 + φ−2 = 3, we have
3 −2 cos θ = (φ2 −eiθ)(φ2 −e−iθ)/φ2. Multiplying over the r-th roots of +1 (even r, where
Q
j(z −e2πij/r) = zr −1) or the r-th roots of −1 (odd r, where Q
j(z −ei(2j−1)π/r) = zr +1) gives
Q
j(3 −2 cos θj) = (φ2r ∓1)2/φ2r = (φr ∓φ−r)2 = φ2r + φ−2r ∓2 = L2r ∓2, proving (25)–(26).
Part (d). Verified exhaustively over all
20
10
 = 184,756 subsets of 10 triangles of K6 in Section 6:
exactly 46,608 have DT = 64 = 1296 (t = 1) and 12 have DT = 4 · 64 = 5184 (t = 2, the
6!/|A5| = 12 distinct vertex labellings of RP 2), with global extrema attained as stated.
Remark 5.2 (Torsion-Forced Resistance Separation on K6). Theorem 4.1(b) produces a purely
topological resistance certificate on K6: for r = 10, ¯c = 3, and DT = 5184 (t = 2), the sharp
upper bound (21) gives Tr((Lup
1 (T))+) ≤12.2046 for any 2-torsion spanning 2-acycle T, strictly
below the observed maximum maxt=1 Tr((Lup
1 (T))+) = 37/3 ≈12.3333 among torsion-free
acycles! Simultaneously, RP 2 achieves Tr(G) = 35/6 ≈5.8333 (12.5% below the best torsion-
free value 20/3), whereas the torsion-free cones v0 ∗K5 attain a strictly larger spectral gap
λ+
min = 1 > 3 −
√
5 ≈0.7639. Thus maximizing λ+
min and minimizing Tr(G) split strictly across
torsion classes already on K6.
6
Computational Verification and Quantitative Benchmarks
All four theorems and exact formulas are independently verified by the open-source Python suite
in https://github.com/lluiseriksson/hodge-homological-transitions (release v1.0.2),
comprising scripts/verify_hodge_transitions.py, scripts/make_figures.py, and the au-
tomated pytest suite tests/test_hodge_transitions.py (3/3 test modules passing in 1.10 s).
6.1
Summary of Verification Results
• Theorem 2.1: Across 600 random weighted filtration steps in dimensions k ∈{1, 2, 3}
(43 homology-preserving steps and 557 homology-killing steps), the exact Green-operator
updates (4) and (7) matched direct eigendecomposition to max entrywise error 8.33×10−15
(preserving) and 1.62×10−14 (killing), with determinant relative errors ≤9.74×10−15, 100%
exact Betti-transition sign detection, 376/376 strict Homological Braess collapses, universal
sandwich ratios min(λnew/LB) = 1.040504 ≥1 and min(UB/λnew) = 1.000000 ≥1, and
13


10−1
100
101
102
103
Bridge weight w
0.00
0.25
0.50
0.75
1.00
1.25
1.50
1.75
2.00
2.25
Smallest nonzero eigenvalue λ +
min(Lnew)
Sharp factor-2 limit λnew(∞) = 1
2λold = 1
(a) Exact Factor-of-2 Collapse on K2 ⊔K2 + ew
Theorem 2.1(c) sandwich [HM, min]
Upper bound min {λold, Λτ(w)}
Exact λnew(w) = 1 + w −√w2 + 1
Lower bound (λ−1
old + Λτ(w)−1)−1
0.2
0.4
0.6
0.8
1.0
Hodge up-spectral gap λ +
min(L
up
1 (T))
4
5
6
7
8
9
10
11
12
Kirchhoff--Hodge resistance Tr((L
up
1 (T)) + )
Thm 4.1 t = 1 sharp LB (5.56)
Thm 4.1 t = 2 sharp LB (4.68)
(b) Exhaustive K6 Spanning 2-Acycles (46,620 total)
Torsion-free (t = 1, 46,608 acycles)
Cones v0 * K5 (t = 1: λ +
min = 1, Tr = 20/3)
ℝP2 (t = 2, 12 copies: λ +
min = 3 −√5, Tr = 35/6)
Figure 1: (a) Exact factor-of-2 spectral-gap collapse on K2 ⊔K2 plus a bridge ew of weight
w > 0 (Theorem 2.1(c)), showing λnew(w) = 1 + w −
√
w2 + 1 trapped inside the universal
harmonic-mean/minimum sandwich and saturating λnew(∞) = 1
2λold = 1. (b) Complete spectral
landscape (λ+
min, Tr(G)) across all 46,620 spanning 2-acycles of K6 (Theorem 5.1(d)), illustrating
the extremal split between RP 2 (t = 2, unique minimizer of Tr(G) = 35/6) and the cones v0 ∗K5
(t = 1, maximizer of λ+
min = 1), alongside Theorem 4.1(b) lower bounds.
Table 1: Exhaustive spectral and Kirchhoff–Hodge benchmarks across all 46,620 spanning
2-acycles of K6 (r = 10, ¯c = 3), comparing observed extrema with Theorem 4.1(b) analytic
bounds.
Torsion class
Count
DT
α(T)
λ+
min (obs.)
λ∗
Tr(G) obs. ⊂Thm 4.1 [LB, UB]
t = 1 (torsion-free)
46,608
1,296
0.6826
[0.120316, 1.000000]
0.025707
[6.6667, 12.3333] ⊂[5.5596, 41.6026]
t = 2 (RP 2)
12
5,184
0.7841
3 −
√
5 ≈0.763932
0.105318
35/6 ≈5.8333 ∈[4.6832, 12.2046]
exact factor-2 saturation on K2 ⊔K2 + ew reaching λnew(106)/ min{λold, Λew(106)} =
0.50000075.
• Theorem 3.1: Weighted Kalai–Kirchhoff factorization (16) on K(2)
5
(210 subsets, 125
spanning 2-acycles) matched direct det′ to relative error 3.85 × 10−16 with P
σ R2(σ) =
6.000000000000. In dimension k = 3 with non-trivial lower torsion |T1(Y )| = 2, exact
SymPy Smith Normal Form verification on both the wedge RP 2 ∨∂∆3 and the face-glued
non-wedge complex RP 2 ∪∆2 ∂∆3 gave τ2(Y ) = 16, |T1(Y )|2 = 4, and τ2(Y )/|T1(Y )|2 =
4 = det′(Lup
2 ) identically.
• Theorems 4.1 and 5.1: Exhaustive enumeration of all 184,756 10-triangle subsets of K6
confirmed all Theorem 4.1 bounds (Table 1), verified A3
signed = 5Asigned and σRP 2(τ) = 12/7
to < 10−12, and matched all closed forms for cones v0 ∗Kn−1 (n = 4, . . . , 8), fans Fm
(m = 4, . . . , 10), and cyclic bands Br (r = 5, . . . , 12, Table 2) to < 10−11.
7
Concluding Remarks
We have established a unified quantitative theory of homological phase transitions, integral torsion–
lattice duality, and Kirchhoff–Hodge spectral extremality in higher-dimensional combinatorial
Hodge theory. Two open directions emerge naturally:
1. Asymptotic Torsion–Resistance Extremality on K(2)
n
(n ≥7). Does the global
minimizer of Tr((Lup
1 (T))+) among spanning 2-acycles of Kn always carry maximal torsion
14


6
8
10
12
14
16
18
Band length r (number of triangles)
1.0
1.1
1.2
1.3
1.4
Hodge up-spectral gap λ +
min(L
up
1 (Br))
(a) Orientation Parity Gap on Simplicial Bands Br
Möbius envelope 3 −2cos(π/r)
Cylinder gap λ +
min ≡1
Non-orientable Möbius Br (r odd)
Orientable cylinder Br (r even)
0.6
0.7
0.8
0.9
1.0
Kalai--Hadamard efficiency α(T) = D1/r
T / ̄c
0
2
4
6
8
10
12
14
Eigenvalue bounds λ * , λ *
K6 (t = 1)
ℝP2 (t = 2)
(b) Torsion-Forced Spectral Concentration (α →1)
Admissible band [λ * , λ * ] (r = 10, ̄c = 3)
Sharp lower bound λ * (r, ̄c, DT)
Sharp upper bound λ * (r, ̄c, DT)
Figure 2: (a) Orientation-parity spectral gap on the cyclic simplicial bands Br = {{i, i + 1, i +
2} mod r} (5 ≤r ≤18, Theorem 5.1(c)): every non-orientable Möbius band (r odd) strictly
outperforms every orientable cylinder (r even, λ+
min ≡1) along the exact envelope 3 −2 cos(π/r).
(b) Torsion-forced spectral concentration (Theorem 4.1(b)–(c)): admissible eigenvalue band
[λ∗, λ∗] (r = 10, ¯c = 3) collapsing to ¯c = 3 as Kalai–Hadamard efficiency α(T) = D1/r
T /¯c →1,
with K6 (t = 1) and RP 2 (t = 2) marked.
Table 2: Exact spectral gap λ+
min, determinant det′(Lup
1 ) = L2r −2(−1)r, and Kirchhoff–Hodge
resistance Tr(G) for the cyclic simplicial bands Br (5 ≤r ≤12, Theorem 5.1(c)).
r
Topology of Br
λ+
min(Lup
1 (Br))
det′(Lup
1 (Br))
Tr
(Lup
1 (Br))+
5
Möbius band (non-orientable)
1.381966
125
2.200000
6
Cylinder (orientable)
1.000000
320
2.700000
7
Möbius band (non-orientable)
1.198062
845
3.123077
8
Cylinder (orientable)
1.000000
2,205
3.580952
9
Möbius band (non-orientable)
1.120615
5,780
4.023529
10
Cylinder (orientable)
1.000000
15,125
4.472727
11
Möbius band (non-orientable)
1.081014
39,605
4.919101
12
Cylinder (orientable)
1.000000
103,680
5.366667
t(T) as n grows (extending the RP 2 extremality on K6), and how closely can high-torsion
Kalai Q-trees approach the efficiency ceiling α(T) →1?
2. Persistent-Homology Spectral Filtrations. Because sgn(∆Tr(L+
k−1)) detects Betti-
number birth/death events exactly while |∆Tr(L+
k−1)| = (w−1 + RX(b))/∥b⊥∥2
2 quantifies
the geometric stiffness of each killed (k −1)-cycle, integrating Theorem 2.1 into weighted
simplicial filtrations provides a natural quantitative bridge between persistent homology
and spectral geometry.
References
[1] A. M. Duval, C. J. Klivans, and J. L. Martin, Simplicial matrix-tree theorems, Trans. Amer.
Math. Soc. 361 (2009), 6073–6114.
[2] B. Eckmann, Harmonische Funktionen und Randwertaufgaben in einem Komplex, Comment.
Math. Helv. 17 (1944), 240–255.
15


[3] D. Horak and J. Jost, Spectra of combinatorial Laplace operators on simplicial complexes,
Adv. Math. 244 (2013), 303–336.
[4] G. Kalai, Enumeration of Q-acyclic simplicial complexes, Israel J. Math. 45 (1983), 337–351.
[5] D. J. Klein and M. Randić, Resistance distance, J. Math. Chem. 12 (1993), 81–95.
[6] R. Lyons, Random complexes and ℓ2-Betti numbers, J. Topol. Anal. 1 (2009), 153–175.
[7] R. Lyons and Y. Peres, Probability on Trees and Networks, Cambridge University Press,
Cambridge, 2016.
[8] O. Parzanchevski and R. Rosenthal, Simplicial complexes: spectrum, homology and random
walks, Random Structures Algorithms 50 (2017), 225–261.
[9] M. T. Schaub, A. R. Benson, P. Horn, G. Lippner, and A. Jadbabaie, Random walks on
simplicial complexes and the normalized Hodge 1-Laplacian, SIAM Rev. 62 (2020), 353–391.
16
