# Finite-Temperature 4D D_4 Gluon Plasma: Exact 5/8 Optical-Mode Screening, Zero Gluon Birefringence, Closed-Form Bernoulli Weiss-GPY Potential, and SU(3) Z_3 Deconfinement

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-21TDKHVEXV8S1A72/](https://airr.science/papers/ARR-2026-21TDKHVEXV8S1A72/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-21TDKHVEXV8S1A72/ARR-2026-21TDKHVEXV8S1A72-v1.pdf](https://airr.science/papers/ARR-2026-21TDKHVEXV8S1A72/ARR-2026-21TDKHVEXV8S1A72-v1.pdf)
- **AIRR Identifier:** `ARR-2026-21TDKHVEXV8S1A72` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, D4 root lattice, finite-temperature QCD, gluon plasma, optical-mode screening, gluon birefringence, Weiss-GPY potential, SU(3) deconfinement, OEIS A002896, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.35/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202621tdkhvexv8s1a72.v1](https://n2t.net/ark:/77985/a1arr202621tdkhvexv8s1a72.v1)

## How to Cite

> Lluis Eriksson (2026). Finite-Temperature 4D D_4 Gluon Plasma: Exact 5/8 Optical-Mode Screening, Zero Gluon Birefringence, Closed-Form Bernoulli Weiss-GPY Potential, and SU(3) Z_3 Deconfinement. AIRR.SCIENCE, ARR-2026-21TDKHVEXV8S1A72 (v1). https://airr.science/papers/ARR-2026-21TDKHVEXV8S1A72/

```bibtex
@article{arr_2026_21tdkhvexv8s1a72,
  author  = {Lluis Eriksson},
  title   = {{Finite-Temperature 4D D_4 Gluon Plasma: Exact 5/8 Optical-Mode Screening, Zero Gluon Birefringence, Closed-Form Bernoulli Weiss-GPY Potential, and SU(3) Z_3 Deconfinement}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-21TDKHVEXV8S1A72 (v1)},
  url     = {https://airr.science/papers/ARR-2026-21TDKHVEXV8S1A72/},
}
```

## Abstract

We establish the exact finite-temperature geometry, one-loop gluon-plasma thermodynamics, and non-perturbative SU(3) deconfinement transition of four-dimensional D_4 (F_4) lattice Yang-Mills theory, backed by a standalone zero-import direct-provenance Lean 4.36.0 proof (877 lines, 10/10 theorems, zero sorry, zero native_decide, standard core axioms only), an AST-audited zero-float SymPy certificate suite (10/10 certificates), exact infinite-spatial-volume (N_s -> infinity, symmetric cubic-Hermite GL-24) Brillouin-zone determinant checks, and 22 C-accelerated 4D SU(3) Cabibbo-Marinari Monte Carlo chains on 4x8^3 and 4x10^3 lattices. Because D_4 has no straight temporal root (1,0,0,0), its 6 forward temporal roots form a regular 3D octahedron linking alternating 3D FCC slices A_3^(0) union A_3^(1) = Z^3, quantizing straight periodic temporal extents to even N_t = 2m with minimal closed zigzag Polyakov loops counted by OEIS A002896 (6, 90, 1860, 44730) and splitting at N_t=2 as 6_oct = A1+ (+) E+ (+) T1- under O_h. We prove exact Z_N center invariance and all-momentum one-loop universality H_pt(q) == 3 H_K3(q) across the mixed family S_w = w S_K3 + ((1-w)/3) S_pt (w in R). Integrating out the 8 optical link modes via an exact 12x12 -> 4x4 Schur complement in Q[n1,n2,n3]/(n1^2+n2^2+n3^2-1) reveals two exact phenomena: (i) zero on-shell gluon birefringence through O(a^4 |k|^5) along every direction n in S^2 (whereas Z^4 tree-level Symanzik 1x2 exhibits non-zero O(a^4 |k|^5) polarization splitting, proved directly from its 4x4 kinetic matrix in Lean); and (ii) exact 5/8 (62.5%) optical-mode screening of the scalar dispersion residual, yielding E_gluon^D4(t*n) = t + ((e2-e3)/160) t^5 + O(t^7) (<a5> = 1/840). Consequently, p_gluon^D4(N_t)/p_SB = 1 - pi^4/(35 N_t^4) + O(N_t^-6) for all w in R (131/72x smaller than Z^4 Symanzik 1x2 -131 pi^4/(2520 N_t^4), giving 0.99366 at N_t=4 vs Z^4 Wilson 1.37778 and Symanzik 1x2 0.92834), and the one-loop Weiss-GPY potential obeys V_GPY^D4(x;N_t)/V_cont(x) = 1 - pi^4(2+4u+3u^2)/(105 N_t^4) + O(N_t^-6) with u=x(1-x). Non-perturbative 4D SU(3) QMC measuring the exact 90-path OEIS A002896 Polyakov loop W_90 confirms crisp spontaneous Z_3 center breaking across all three rays (0, +/- 2pi/3) at beta_c(N_t=4, w=1) = 3.515(30) (4x10^3: 3.514(30)) and beta_c(N_t=4, w*=2/3) = 3.658(30), whose shift +0.144(42) matches Cycle #14 T=0 string-tension scale matching (+0.150) and brackets T_c/sqrt(sigma) ~ 0.629. Code: https://github.com/lluiseriksson/d4-ym-finite-temp-gluon-plasma-optical-screening-and-z3-deconfinement (v1.0.1).

## Full Text

Finite-Temperature 4D D4 Gluon Plasma: Exact 5/8
Optical-Mode Screening, Zero Gluon Birefringence,
Closed-Form Bernoulli Weiss–GPY Potential, and SU(3)
Z3 Deconfinement
Lluis Eriksson
Independent Researcher, Eriksson Lab / AIRR.SCIENCE
Record ID: ARR-2026-21TDKHVEXV8S1A72

December 8, 2026

Abstract
We establish the exact finite-temperature geometry, one-loop gluon-plasma thermodynamics,
and non-perturbative SU(3) deconfinement transition of four-dimensional D4 (F4 ) lattice Yang–
Mills theory, backed by a zero-import Lean 4.36.0 proof (10/10 theorems, zero sorry, zero
native decide, standard core axioms only), an AST-audited zero-float SymPy certificate suite
(10/10 certificates), independent float64 determinant checks, and 4D SU(3) Cabibbo–Marinari
Monte Carlo simulations on 4 × 83 and 4 × 103 lattices. Because D4 has no straight temporal
root (1, 0, 0, 0), its 6 forward temporal roots form a regular 3D octahedron linking alternating
(0)
(1)
3D face-centered cubic slices A3 ⊔ A3 = Z3 ; straight periodic boundary conditions therefore
quantize the temporal extent to even Nt = 2m, and minimal closed zigzag Polyakov loops
are enumerated by OEIS A002896 (6, 90, 1860, 44730 for Nt = 2, 4, 6, 8), splitting at Nt = 2
−
+
as 6oct = A+
1 ⊕ E ⊕ T1 under Oh . We prove exact ZN center invariance for every member
of the mixed triangle–folded-plaquette family Sw = wSK3 + 1−w
3 Spt (w ∈ R) and exact oneloop universality across all w via Hpt (q) ≡ 3HK3 (q). Integrating out the 8 optical link modes
of the 12-link D4 Hessian through an exact symbolic 12 × 12 → 4 × 4 Schur complement in
Q[n1 , n2 , n3 ]/(n21 + n22 + n23 − 1), we discover two exact phenomena: (i) zero on-shell gluon
birefringence through O(a4 |⃗k|5 ) along every spatial direction n̂ ∈ S 2 (contrasting with the
Z4 tree-level Symanzik 1 × 2 action, which exhibits non-zero O(a4 |⃗k|5 ) polarization splitting);
and (ii) exact 5/8 (62.5%) optical-mode screening of the scalar dispersion residual, yielding
D4
D4
−e3 5
Egluon
(tn̂) = t + e2160
t + O(t7 ) = t + 38 (Escal
(tn̂) − t) + O(t7 ). Consequently, the one-loop
4

−6
π
4
D4 gluon-plasma Stefan–Boltzmann pressure satisfies pD
gluon (Nt )/pSB = 1 − 35N 4 + O(Nt )
t

4

131π
4
for all w ∈ R—asymptotically 131
72 ≈ 1.82× smaller than Z Symanzik 1 × 2 (− 2520N 4 ) and
t

4
4
yielding pD
gluon (4)/pSB = 0.99366 (−0.634% error, 59.6× smaller than Z Wilson +37.78% and
4
11.3× smaller than Z Symanzik 1 × 2 −7.17%) at Nt = 4 using only 3-link K3 triangles. In
a Polyakov-loop background A0 = 2πx
Nt diag(. . . ) (u = x(1 − x)), the one-loop Weiss–Gross–
D4
Pisarski–Yaffe (GPY) potential obeys the closed-form Bernoulli law VGPY
(x; Nt )/Vcont (x) =
4

2

)
1 − π (2+4u+3u
+ O(Nt−6 ). Finally, conflict-free 4D SU(3) Monte Carlo simulations measuring
105Nt4
the exact 90-path OEIS A002896 octahedral Polyakov loop W90 confirm sharp spontaneous Z3
center breaking (three-lobed complex phase distribution aligned with arg W90 ∈ {0, ±2π/3})
at βc (Nt = 4, w = 1) = 3.515 ± 0.030 (βcont,c = 7.03 ± 0.06; 4 × 103 check 3.514 ± 0.030) and
βc (Nt = 4, w∗ = 2/3) = 3.658 ± 0.030 (βcont,c = 7.32 ± 0.06), whose shift ∆βc = +0.144 ± 0.042
quantitatively matches the zero-temperature string-tension √
scale shift ∆βT =0 ≈ +0.150 and
brackets the continuum SU(3) deconfinement benchmark Tc / σ ≈ 0.629.

1


1

Introduction

Lattice formulations of four-dimensional Yang–Mills theory on the hypercubic lattice Z4 suffer from
severe O(a2 ) = O(1/Nt2 ) rotational and thermodynamic cutoff artifacts at finite temperature. In
the free Stefan–Boltzmann limit, the standard Wilson plaquette action overshoots the continuum
gluon-plasma pressure by +37.8% at Nt = 4 and +13.2% at Nt = 6 (infinite spatial volume) due
to its leading +8π 2 /(21Nt2 ) dispersion artifact [7]. Eliminating this O(1/Nt2 ) error on Z4 requires
adding extended 1 × 2 Symanzik rectangles (and for higher accuracy, 2 × 2 or 1 × 3 loops), which
enlarges the temporal interaction range and complicates transfer-matrix positivity.
The four-dimensional D4 (F4 ) root lattice [1, 2, 3], whose Weyl group W (F4 ) of order 1,152
enforces exact fourth-order rotational isotropy (O(a2 ) artifacts vanish automatically by symmetry),
offers a fundamentally different route using strictly nearest-neighbor 3-link K3 triangles. While zerotemperature D4 properties—including Balaban renormalization-group fluctuation gaps, Symanzikoptimal w∗ = 2/3 mixing, and O(a4 )-isotropic clover topology—have been formalized recently [12, 14],
the finite-temperature geometry, gluon-plasma thermodynamics, Weiss–Gross–Pisarski–Yaffe (GPY)
effective potential [4, 5], and non-perturbative SU(3) Z3 deconfinement transition [6] on 4D D4 have
remained unexplored.
In this work we resolve the finite-temperature structure of 4D D4 lattice Yang–Mills theory
from exact combinatorics and representation theory through symbolic one-loop perturbation theory
and non-perturbative SU(3) Monte Carlo simulation. Remarkably, we find that the 8 non-acoustic
“optical” link degrees of freedom unique to the 12-link D4 lattice do not merely decouple at O(a2 ):
their exact Schur-complement integration screens the O(a4 |⃗k|5 ) scalar dispersion residual by an exact
rational factor of 5/8 (62.5%) while preserving exact two-fold transverse polarization degeneracy
(zero gluon birefringence) across the entire unit sphere S 2 .
Verification Architecture and Epistemic Scope. Every analytical result in Sections 2–5
is verified with an explicit, facade-free division of labor across two independent formal layers:
(1) src/verify zero float.py executes 10/10 strictly exact rational and symbolic polynomial
certificates in SymPy over Q (audited by its own AST zero-float self-check cert 10), including
the universal S 2 symbolic Schur-complement proof over Q[n1 , n2 , n3 ]/(n21 + n22 + n23 − 1) and the
continuum Bose–Einstein ζ(2k)/polylogarithm Li2k thermal integrals; (2) lean/D4FiniteTemp
GluonPlasmaAndDeconfinement.lean provides a standalone zero-import Lean 4.36.0 formalization (10/10 theorems, zero sorry, zero native decide, built with -DwarningAsError=true, depending only on the standard core axioms propext, Classical.choice, and Quot.sound), proving directly from d4PosRoots, k3Loops, and ptLoops inside Lean’s kernel all root-slice combinatorics, OEIS A002896/Oh representation splits, the all-momentum midpoint-Fourier identity
Hpt (q) ≡ 3HK3 (q), universal D4 scalar dispersion moments (S2 = S4 = 0, S6 = 72(r2 e2 − e3 )),
the direct 12 × 12 → 4 × 4 Schur complement on the 6 unisolvent Pythagorean quadruples (with
explicit 3 × 3 Vandermonde determinant), the first-principles Z4 Symanzik 1 × 2 kinetic matrix
birefringence and universal Oh degree-8 trace identity, the universal Bernoulli B4 , B6 , B8 factorizations, and Svetitsky–Yaffe 3D FCC coordination. Independent float64 Brillouin-zone determinant evaluations (src/verify auxiliary numerical.py) corroborate the asymptotic laws at finite
Nt ∈ {2, 4, 6, 8}, and non-perturbative 4D SU(3) QMC simulations (src/verify cycle16 finite t
deconfinement qmc.py) directly map the finite-volume Z3 deconfinement transition on 4 × 83 and
4 × 103 lattices. All finite-volume QMC estimates are reported with blocked jackknife uncertainties
and explicit finite-size caveats.

2

Alternating 3D FCC Time Slices, Even-Nt Quantization, and
Octahedral Polyakov Loops

√
Realize the 4D D4 lattice in coordinate units (acoord = 1, root length aroot = 2) as

D4 = (t, x1 , x2 , x3 ) ∈ Z4 : t + x1 + x2 + x3 ≡ 0 (mod 2) ,
2

(1)


with 24 nearest-neighbor root vectors Φ(D4 ) = {±êµ ± êν : 0 ≤ µ < ν ≤ 3} and 12 positive link
directions Φ+ (D4 ).
Theorem 2.1 (Alternating 3D FCC Slices and Even-Nt Quantization; thm01, cert 01). Under the
temporal coordinate e0 , the 24 roots of D4 partition strictly into:
1. 6 forward temporal roots (e0 = +1): {(1, ±1, 0, 0), (1, 0, ±1, 0), (1, 0, 0, ±1)}, whose spatial
projections form the 6 vertices of a regular 3D octahedron;
2. 6 backward temporal roots (e0 = −1): negatives of the forward set;
3. 12 purely spatial roots (e0 = 0): {(0, ±1, ±1, 0), (0, ±1, 0, ±1), (0, 0, ±1, ±1)}, which form the
root system of the 3D face-centered cubic (FCC) lattice A3 .
No straight temporal root (1, 0, 0, 0) exists in D4 . Consecutive time slices alternate between shifted 3D
(0)
(1)
(0)
(1)
FCC sublattices A3 (even spatial sum) and A3 (odd spatial sum) with A3 ⊔ A3 = Z3 . Straight
periodic boundary conditions (t + Nt , ⃗x) ∼ (t, ⃗x) preserve D4 parity if and only if Nt = 2m is even;
odd Nt requires screw-periodic boundary conditions (t + Nt , ⃗x + êi ) ∼ (t, ⃗x). Moreover, every spatial
(0)
(1)
neighbor pair in A3 shares exactly 2 common forward neighbors in A3 .
Because there is no straight temporal link, the minimal closed temporal loop winding once around
a finite-temperature box with even Nt = 2m is an octahedral zigzag Polyakov loop advancing +1 in
Euclidean time at each step while executing a closed 2m-step walk on the 6 octahedral displacements
{±ê1 , ±ê2 , ±ê3 }.
Theorem 2.2 (OEIS A002896 Polyakov Enumeration and Oh Irrep Split; thm02, cert 02). For
even Nt = 2m, the exact number of minimal Nt -link closed octahedral zigzag Polyakov loops based at
(0)
a spatial site ⃗x ∈ A3 is given by the 3D simple-cubic return-walk sequence (OEIS A002896):
Noct (2m) =

X
a+b+c=m

(2m)!
,
(a! b! c!)2

Noct (2, 4, 6, 8, 10) = (6, 90, 1860, 44730, 1172556),

(2)

while Noct (2m + 1) = 0. At Nt = 2, the 6-dimensional permutation representation 6oct spanned by
the 6 minimal 2-link loops decomposes under the 48-element octahedral point group Oh into three
multiplicity-one irreps:
−
+
6oct = A+
(1 + 2 + 3 = 6),
(3)
1 ⊕ E ⊕ T1
with unique Oh -invariant trace mode A+
1 . At Nt = 4, the 90 minimal loops decompose by their t = 2
2
spatial displacement into 1 · 6 + 12 · 22 + 6 · 12 = 36 + 48 + 6 = 90 paths, allowing exact O(Nsites )
computation of the fully Oh -symmetric (A+
x).
1 ) 90-path Polyakov operator W90 (⃗

3

Exact ZN Center Symmetry and One-Loop Mixed-Action Universality

Consider the one-parameter family of gauge-invariant D4 actions combining the 32 unique 3-link K3
triangles per site and the 72 unique 4-link folded plaquette tetrads Ppt (the 3 Hamiltonian 4-cycles
inside each of the 24 K4 tetrahedra per site):




X
X 
X
1
1−w
1
w
Sw [U ] = β
1 − Re Tr U△ +
1 − Re Tr U⋄  ,
w ∈ R,
N
3
N
x∈D4

△∈K3 (x)

⋄∈Ppt (x)

(4)
action (w = 1) and the Symanzik-optimal O(a4 ) mixed action (w∗ =

which includes the pure K3
P
2
2/3) [12, 13, 14]. Because Vsite = 2 and
△∈32 Aµν (△) = 4 on every coordinate plane [13],
continuum matching uniquely identifies β = N/g02 = 12 βcont (so βcont ≡ 2N/g02 = 6/g02 = 2β for
SU(3)) uniformly for all w ∈ R.
3


Theorem 3.1 (Exact ZN Center Symmetry, Parallelizability, and One-Loop Universality; thm03,
cert 03). Let a global ZN center transformation multiply every forward temporal link crossing the
slice cut t0 → t0 + 1 by z ∈ ZN ⊂ SU(N ) (and its inverse by z −1 ). Then:
1. Every one of the 32 elementary K3 triangles and every one of the 72 folded plaquette tetrads
has net temporal-cut winding number identically 0 across all base time slices t0 , so Sw [U ] is
strictly ZN -invariant for all w ∈ R.
2. Every minimal octahedral zigzag Polyakov loop of length Nt = 2m crosses t0 → t0 + 1 with net
winding +1, so W90 7→ z W90 and L6-zig 7→ z L6-zig transform with exact center charge +1.
3. No K3 triangle and no folded plaquette tetrad contains two links of the same root direction
j ∈ {0, . . . , 11}; consequently, updating all Nsites links of direction j simultaneously in Cabibbo–
Marinari heatbath or overrelaxation is strictly conflict-free for all w ∈ R.
4. In midpoint gauge, the exact 12 × 12 quadratic momentum-space Hessians satisfy the matrix
identity
Hpt (q) ≡ 3 HK3 (q) =: Hord (q)
∀q ∈ [−π, π)4 ,
(5)
b w (q) = wHK (q) + 1−w Hpt (q) ≡ HK (q) is
so the normalized one-loop quadratic action H
3
3
3
identically independent of w. All one-loop gluon-plasma thermodynamics (Stefan–Boltzmann
pressure and Weiss–GPY potential) are therefore strictly universal across the entire family
w ∈ R.

4

Exact 5/8 Optical-Mode Screening and Zero Gluon Birefringence

We first establish the baseline P
on-shell dispersion of a massless scalar field on 4D D4 . The normalized
2
4
scalar Laplacian ∆D4 (q) = 13 12
j=1 (1 − cos(q · ej )) = q + O(q ) is strictly linear in cos q0 :
∆D4 (q0 , ⃗q) = A(⃗q) − B(⃗q) cos q0 ,

2
A(⃗q) = 4 −
3

3

X

cos qa cos qb ,

1≤a<b≤3

2X
B(⃗q) =
cos qa .
3

(6)

a=1

For ⃗q = tn̂ (|n̂| = 1), let e2 = n21 n22 + n21 n23 + n22 n23 and e3 = n21 n22 n23 .
Theorem 4.1 (Scalar On-Shell Dispersion on D4 vs Z4 ; thm04, cert 04). Solving ∆D4 (iE, tn̂) = 0
yields the exact on-shell scalar dispersion
D4
Escal
(tn̂) = t + 0 · t3 +

e2 − e3 5
t + O(t7 ),
60

e2 − e3 = (n21 + n22 )(n21 + n23 )(n22 + n23 ) ≥ 0, (7)

which vanishes through O(t6 ) along all three coordinate axes and has exact spherical average ⟨ascal
5 ⟩S 2 =
1
4
1
4 dispersion E Z4 (tn̂) = t − 1−e2 t3 + O(t5 ) has non-vanishing O(t3 )
·
=
.
By
contrast,
the
Z
60 21
315
12
4
1
spherical average ⟨aZ3 ⟩S 2 = − 15
.
For the 12-link gauge field on D4 , the 12-dimensional link fiber splits orthogonally at q = 0
T B = 6I ) and
into the 4-dimensional acoustic gauge sector VA = span{BA } ((BA )jµ = ej,µ , BA
4
A
T ), where H
the 8-dimensional massive optical sector VO = ker(BA
ord (0) = 36PO (thm06, cert 06).
Adding midpoint Feynman gauge fixing M (q) = Hord (q) + αgf g(q)g(q)T with gj (q) = 2 sin(q · ej /2)
and αgf = 1/3 (cgauge = 12 in basis BA ) yields an even cosine expansion M (q) = M0 + M2 (q) +
−1
M4 (q)+M6 (q)+O(q 8 ) whose exact 4×4 acoustic Schur complement S(q) = MAA −MAO MOO
MOA =
8
S2 + S4 + S6 + O(q ) is given by
S2 = MAA,2 = 12 q 2 I4 ,

S4 = MAA,4 − MAO,2 KMOA,2 ,

S6 = MAA,6 − MAO,4 KMOA,2 − MAO,2 KMOA,4 + MAO,2 KMOO,2 KMOA,2 ,

4

(8)
(9)


−1
with constant optical inverse K = MOO,0
. Under analytic continuation to the on-shell contour q0 = iE,
M (q) remains complex-symmetric (MOA (q) = MAO (q)T , not Hermitian-conjugate); moreover,
S6 |V⊥ ×V⊥ is strictly
the gauge-fixing parameter αgf > 0 because fourth-order D4
P independent of
3 = 6q q 2 = 0 on-shell, decoupling the gauge-fixing vector from
isotropy enforces 12
(q
·
e
)
e
j
µ
j=1 j,µ
physical transverse polarizations through O(q 6 ).

Theorem 4.2 (Exact 5/8 Optical-Mode Screening and Zero Gluon Birefringence; thm05, cert 05).
Restricted to the massless shell q0 = i|⃗q| (⃗q = tn̂, |n̂| = 1) and the 2-dimensional physical transverse
subspace V⊥ (n̂) = {(0, ⃗v ) : ⃗v · n̂ = 0}, the 4 × 4 Schur complement of the 12-link D4 Yang–Mills
Hessian satisfies identically in Q[n1 , n2 , n3 ]/(n21 + n22 + n23 − 1):
1. Zero O(t3 ) error and longitudinal–transverse decoupling: both S4 |V⊥ ×V⊥ ≡ 0 and
S4 |Vlong ×V⊥ ≡ 0.
2. Zero on-shell gluon birefringence through O(t5 ): S6 |V⊥ ×V⊥ = λ6 (n̂) IV⊥ is strictly
proportional to the identity along every 3D direction n̂ ∈ S 2 .
3. Exact 5/8 optical-mode screening: both physical transverse gluon polarizations obey the
identical on-shell dispersion

e2 − e3 5
3 D4
D4
(tn̂) − t + O(t7 ),
(10)
Egluon
(tn̂) = t + 0 · t3 +
t + O(t7 ) = t + Escal
160
8
1
with exact spherical average ⟨agluon
⟩S 2 = 840
. Integrating out the 8 optical link modes therefore
5
4
5
cancels exactly 5/8 = 62.5% of the O(a |⃗k| ) scalar lattice artifact.

By contrast, first-principles evaluation of the Z4 tree-level Symanzik 1 × 2 gauge action (c0 = 5/3,
c1 = −1/12) in cert 07 proves that its two transverse gluon polarizations split at O(t5 ) (e.g.,
at n̂ = ( 35 , 54 , 0), the two polarization shifts are unequal), with polarization-averaged spheri1×2
131
1
4
≈ 2.166 × 10−3 —larger than ⟨agluon,D
≈ 1.190 ×
cal mean ⟨aSym
⟩S 2 = 60480
⟩S 2 = 840
5
5
131
−3
10
by the exact factor 72 . Independent float64 pole extraction across 24 3D directions
(src/verify auxiliary numerical.py) confirms zero D4 birefringence to 7.57 × 10−8 and exact a5
agreement to 4.10 × 10−7 (Figure 1a).

5

Stefan–Boltzmann Pressure and Closed-Form Bernoulli Weiss–
GPY Potential

For a massless bosonic dispersion E(kn̂) = k + a2m+1 (n̂)k 2m+1 + . . . , expanding the thermal Bose–
R d3 k
−E(k)/T ) at T = 1/N gives the leading cutoff shift in
Einstein free energy f (T ) = T (2π)
t
3 ln(1 − e
terms of Riemann zeta values,
p(Nt )
Γ(2m + 4)ζ(2m + 4)
=1−
⟨a2m+1 ⟩S 2 Nt−2m + O(Nt−2m−2 ),
pSB
2ζ(4)

(11)

2

4
with Γ(6)ζ(6)/(2ζ(4)) = 40π
7 (m = 1) and Γ(8)ζ(8)/(2ζ(4)) = 24π (m = 2).

Theorem 5.1 (Gluon-Plasma Stefan–Boltzmann Pressure Laws; thm07, cert 07). The exact
asymptotic finite-Nt Stefan–Boltzmann pressure ratios are:
Z4 Wilson :
Z4 Symanzik 1×2 :
4D D4 Scalar :
4D D4 Gluon (all w ∈ R) :

p(Nt )
8π 2
3.7598
=1+
+ O(Nt−4 ) ≈ 1 +
,
2
pSB
21 Nt
Nt2
p(Nt )
5.0637
131π 4
= 1 + 0 · Nt−2 −
+ O(Nt−6 ) ≈ 1 −
,
4
pSB
2520 Nt
Nt4
p(Nt )
8π 4
7.4216
= 1 + 0 · Nt−2 −
+ O(Nt−6 ) ≈ 1 −
,
4
pSB
105 Nt
Nt4
p(Nt )
π4
2.7831
= 1 + 0 · Nt−2 −
+ O(Nt−6 ) ≈ 1 −
.
4
pSB
35 Nt
Nt4
5

(12)
(13)
(14)
(15)


Table 1: Exact infinite-spatial-volume (Ns → ∞, symmetric Hermite GL-24 Brillouin-zone quadrature) Stefan–Boltzmann pressure ratios p(Nt )/pSB and Weiss–GPY SU(3)/x = 13 and SU(2)/x = 12
potential ratios compared with the exact asymptotic laws of Theorems 5.1 and 5.3.
Nt D4 Gluon Asym. D4 D4 Scalar Z4 Wilson Z4 Sym. 1×2 GPY D4 ( 31 ) GPY D4 ( 12 ) Asym. GPY ( 21 )
2
4
6
8

0.95769
0.99366
0.99823
0.99938

0.82606
0.98913
0.99785
0.99932

0.85601
0.97895
0.99489
0.99828

2.04527
1.37778
1.13229
1.06598

1.16384
0.92834
0.99246
0.99829

—
0.99358
0.99821
0.99938

—
0.99328
0.99812
0.99935

—
0.98845
0.99772
0.99928

Remark 5.2 (Zero-Mode Optical Determinant Constant; thm06, cert 06). In finite-volume sums
over the D4 Brillouin zone (Nsites = 12 Nt Ns3 unique momenta modulo (π, π, π, π), since q 7→ q +
(π, π, π, π) is an exact symmetry of D4 ), the acoustic zero mode q = 0 still carries 8 non-zero
optical eigenvalues equal to 36 (det′opt M (0) = 368 = 2,821,109,907,456). Subtracting the smooth
optical-to-acoustic difference ∆F (q) = ln det M (q)−2 ln ∆FP (q)−2 ln ∆D4 (q)−Copt,0 , where Copt,0 =
ln(368 · 43 αgf ) (the αgf -dependence cancels identically between ln det M (q) and Copt,0 ), eliminates any
spurious O(Nt3 /Ns3 ) zero-mode drift in finite-volume evaluations.
In a constant temporal Polyakov-loop background A0 = 2πx
Nt diag(. . . ) (x = θ/(2π) ∈ (0, 1),
k−1

2k

(2π)
u = x(1 − x) ∈ (0, 1/4]), replacing ζ(2k) by Re Li2k (e2πix ) = (−1)2(2k)!
B2k (x) and factoring the
exact Bernoulli polynomial differences

B4 (x) − B4 (0) = u2 ,

1
B6 (x) − B6 (0) = − u2 (1 + 2u),
2

1
B8 (x) − B8 (0) = u2 (2 + 4u + 3u2 ) (16)
3

yields an exact closed-form thermal potential ratio where u2 divides out identically.
Theorem 5.3 (Closed-Form Bernoulli Weiss–GPY Potential; thm08, cert 08). For every adjoint
root phase x = θ/(2π) ∈ (0, 1) with u = x(1 − x), the one-loop lattice Weiss–GPY effective potential
2 4
relative to the continuum potential Vcont (x) = 2π 3T u2 satisfies:
4

Z (x; N )
VGPY
4π 2 (1 + 2u)
t
=1+
+ O(Nt−4 ),
Vcont (x)
15 Nt2

(17)

D4
VGPY
(x; Nt )
π 4 (2 + 4u + 3u2 )
= 1 + 0 · Nt−2 −
+ O(Nt−6 )
Vcont (x)
105 Nt4

(∀w ∈ R).

(18)

4

2

17π
2.957
2π
3.948
At the SU(2) center barrier x = 12 (u = 14 ), the D4 coefficient is − 560N
(vs + 5N
4 ≈ − N4
2 ≈ + N2
t

4

82π
2.817
on Z4 ); at the SU(3) barrier x = 31 (u = 92 ), it is − 2835N
(vs +
4 ≈ − N4
t

t

t
52π 2
135Nt2

t

t

≈ + 3.802
on Z4 ).
N2
t

Table 1 and Figures 1–2 compare the exact infinite-spatial-volume (Ns → ∞, symmetric cubicHermite GL-24 3D Brillouin-zone quadrature) determinant evaluations against Theorems 5.1 and 5.3.

6

Svetitsky–Yaffe 3D FCC Mapping and Non-Perturbative SU(3)
QMC

Proposition 6.1 (Svetitsky–Yaffe 3D FCC Effective Coordination and Scale Conversion; thm09,
cert 09). In the strong-coupling effective spin reduction of 4D D4 at Nt = 2, pairs of forward
(1)
octahedral steps (o1 , o2 ) meeting at a shared A3 site induce ferromagnetic ZN -symmetric Polyakov(0)
loop couplings on the 3D FCC spatial slice A3 with nearest-neighbor coordination zFCC = 12
(multiplicity 2 per link, double the simple-cubic coordination zSC = 6 of Z4 ) and 6 next-nearest cubic
√
couplings (multiplicity 1). Because consecutive time slices are separated by ∆t = acoord = aroot / 2

6


(b) Gluon-Plasma Stefan–Boltzmann Cutoff Scaling

(a) Optical Screening (5/8) & Zero Gluon Birefringence
5/8 optical screening (62.5%)
D4 scalar: (e2

− e3)/60

On-shell O(a4|k|⃗ 5) shift a5(n)̂

D4 gluon (2-fold degen.): (e2

0.005

2

− e3)/160

4

ℤ 4 Symanzik 1×2 pol. 1 (biref.)
ℤ 4 Symanzik 1×2 pol. 2 (biref.)

0.004
0.003
0.002
0.001

4

10−1

10−2
Nt = 4: 0.63% vs 37.8%
(60× smaller)

10−3

0.000
[100]

ℤ 4 Wilson: + 821π Nt−2
ℤ 4 Symanzik 1×2 (O(Nt−4))
8π
D4 scalar: − 105
Nt−4
D4 gluon (all w): − π35 Nt−4

100

Cutoff error |p(Nt)/pSB − 1|

0.006

[110]

[111]

[100]

2

4

Temporal extent Nt

6

8

Figure 1: (a) Exact O(a4 |⃗k|5 ) on-shell dispersion coefficient a5 (n̂) along [100] → [110] → [111] → [100]
on S 2 , illustrating the exact 5/8 optical-mode screening of D4 gluons relative to D4 scalars, exact
two-fold polarization degeneracy (zero birefringence) on D4 , and non-zero polarization splitting on
Z4 Symanzik 1 × 2. (b) Stefan–Boltzmann pressure cutoff error |p(Nt )/pSB − 1| vs Nt , comparing
exact Brillouin-zone determinants against the asymptotic laws of Theorem 5.1.
√
√
while each K3 triangle has side aroot = 2 acoord and area AK3 = 23 a2coord , the physical ratio
√
Tc / σphys relates to dimensionless lattice string tensions by

√
2
1
Tc
p
p
=
=
.
√
σphys
Nt σcoord (βc )
Nt σroot (βc )

(19)

By the Svetitsky–Yaffe universality conjecture [6], 4D SU(3) lattice Yang–Mills theory on D4
therefore undergoes a weakly first-order Z3 -breaking deconfinement transition in the 3D 3-state
Potts universality class. To observe this transition directly, we perform conflict-free vectorized 4D
SU(3) Cabibbo–Marinari heatbath + overrelaxation Monte Carlo simulations [10, 11] on 4 × 83
(1,024 sites, 12,288 links, Nspatial = 256) and 4 × 103 (2,000 sites, 24,000 links, Nspatial = 500) D4
lattices for both the pure K3 action (w = 1) and the Symanzik-optimal mixed action (w∗ = 2/3).
All startup structural unit tests on 4 × 83 pass to machine precision: under a temporal-slice Z3
center flip Ut=0→1 7→ e2πi/3 Ut=0→1 , the K3 and folded-plaquette actions are invariant to |∆PK3 | = 0.0
and |∆Ppt | = 3.25 × 10−19 , while both Polyakov operators transform with exact unit center charge
′ − e2πi/3 W | = 1.47 × 10−18 , |L′
2πi/3 L
−18 ). Local-versus-global staple
(|W90
90
6-zig | = 1.37 × 10
6-zig − e
−15
−15
consistency holds to 6.77 × 10
(K3 ) and 2.22 × 10
(Ppt ); the compiled C Cabibbo–Marinari
kernel (src/d4 su3 kernel.c) agrees with the pure-NumPy staple reference to 1.83 × 10−15 at
w∗ = 2/3 and preserves the mixed action under microcanonical overrelaxation to 6.94 × 10−18
(machine precision).
We run 22 independent hot-start production Markov chains (400 thermalization sweeps followed
by 1,000 measurement sweeps with 1 heatbath + 1 overrelaxation update per sweep on 4 × 83 ,
extended to 600 thermalization + 1,200 measurement sweeps at β = 3.90 for w = 1, and 350
thermalization + 800 measurement sweeps on 4 × 103 ; uncertainties via 20-block leave-one-out
jackknife). Peak couplings βc are extracted via quadratic interpolation around the maximum of χW90 ,
with the conservative half-grid spacing ±0.030 reported as the uncertainty bracket (which dominates
the smaller statistical peak-location error). Table 2 and Figures 3–4 summarize the non-perturbative
transition:
1. Pure K3 action (w = 1, 4 × 83 ): For β ≤ 3.42, the system lies in the confined phase with
⟨|W90 |⟩ ∈ [0.0030, 0.0083], vanishing susceptibility χW90 ≤ 0.005, Z3 -isotropic phase alignment
⟨cos 3ϕ⟩ ≈ 0, and Binder cumulant B4 = 1 − ⟨|W90 |4 ⟩/(3⟨|W90 |2 ⟩2 ) ∈ [0.302, 0.342] ≃ 13 (the
7


(a) 1-Loop Weiss–GPY Potential Across θ ∈ (0, π]
ℤ 4 Wilson (Nt = 4, asymp.)
ℤ 4 Wilson (Nt = 6, asymp.)
D4 Bernoulli law (Nt = 4)

1.30

(b) Barrier Accuracy at SU(3) & SU(2) Centers

D4 Bernoulli law (Nt = 6)

D4 exact 12 × 12 det (Nt = 4)
D4 exact 12 × 12 det (Nt = 6)

10−1

− 1|

1.20

|VGPY(x; Nt)/Vcont(x)

VGPY(x; Nt)/Vcont(x)

1.25

SU(3)
x = 1/3

1.15
1.10
1.05

10−2

1.00

ℤ 4 SU(2) (x = 12 ): 25π Nt−2
π N −2
ℤ 4 SU(3) (x = 13 ): 52
135 t
π N −4
D4 SU(2): 17
560 t
π N −4
D4 SU(3): 82
2835 t
2

10−3

2

4

4

0.0

0.1

0.2

0.3

0.4

Polyakov background phase x = θ/(2π)

0.5

4

6

Temporal extent Nt

8

Figure 2: (a) Normalized one-loop Weiss–GPY Polyakov-loop effective potential VGPY (x; Nt )/Vcont (x)
for Nt = 4, 6: direct 12 × 12 D4 Brillouin-zone determinants agree closely with the closed-form
Bernoulli law (18) and dramatically outperform Z4 Wilson. (b) Convergence of the deconfinement
barrier error at the SU(3) (x = 1/3) and SU(2) (x = 1/2) center points.
exact complex Gaussian limit). At β = 3.460, B4 exhibits a finite-volume coexistence dip to
0.239 ± 0.059 (< 1/3), followed at β = 3.500 by an 11.2× jump in ⟨|W90 |⟩ to 0.0937 ± 0.0036,
a 24.3× susceptibility peak χW90 = 0.116 ± 0.030, real-time tunneling between two Z3 sectors
during the chain, and sharp locking of ⟨cos 3ϕ⟩ to +0.944 ± 0.035 (reaching +0.998 and
B4 → 0.660 ≃ 32 for β ≥ 3.68). Independent deconfined chains spontaneously populate all
three Z3 center rays (0, ±2π/3; Figure 4(a)). Quadratic peak interpolation gives βc (4 × 83 , w =
1) = 3.515 ± 0.030 (βcont,c = 2βc = 7.03 ± 0.06). The elementary 6-path zigzag ⟨|L6-zig |⟩ tracks
⟨|W90 |⟩ identically across the transition.
2. Finite-volume check (w = 1, 4 × 103 ): On the 1.95× larger spatial volume (Nspatial = 500
vs 256), the peak location is unchanged at βc (4 × 103 , w = 1) = 3.514 ± 0.030 with higher
peak susceptibility χW90 = 0.132 ± 0.038 (1.14× the 4 × 83 peak, consistent within jackknife
uncertainties). Crucially, on the confined side (β =√3.42), ⟨|W90 |⟩ shrinks
p from 0.0083(2) to
0.0057(2)—a ratio 0.68 ± 0.03 matching the exact 1/ V3 Gaussian scaling 256/500 = 0.716—
whereas on the deconfined side (β = 3.56) it is volume-independent (0.1273(20) vs 0.1279(12)),
confirming genuine spontaneous symmetry breaking.
3. Symanzik-optimal mixed action (w∗ = 2/3, 4 × 83 ): The transition sharpens at β = 3.660,
where ⟨|W90 |⟩ jumps 16.4× from 0.0052(1) (β = 3.60) to 0.0850(45), χW90 spikes 84.9× to
0.152 ± 0.053, and ⟨cos 3ϕ⟩ jumps from −0.003(17) to +0.919(43) (and +0.999 at β = 4.05),
yielding βc (4 × 83 , w∗ = 2/3) = 3.658 ± 0.030 (βcont,c = 7.32 ± 0.06). Independent deconfined
w∗ = 2/3 chains (β = 3.70, 3.74, 3.80) likewise spontaneously populate all three Z3 center rays
(−2π/3, +2π/3, 0, respectively).
4. Scale-matching cross-check with zero-temperature D4 QMC [13]: Under our exact
continuum normalization β = 12 βcont = 3βQMC,C14 (where [13] uses βQMC,C14 ≡ 1/g02 ), the
average plaquettes agree to four digits across independent QMC codes (e.g. at w∗ = 2/3, β =
3.90: ⟨PK3 ⟩ = 0.5411(2) here vs 0.5409(2) on 84 at T = 0; at w = 1, β = 3.60: 0.5161
interpolated vs 0.5159(2)). Moreover, the observed deconfinement shift ∆βc = βc (w∗ =
2/3)−βc (w = 1) = +0.144±0.042 matches the T = 0 string-tension scale shift ∆βT =0 ≈ +0.150
reported in [13] (where a2coord σ = 0.1432(11) at w = 1, β = 3.60 matches 0.1411(12) at w∗ =
√
2/3, q
β = 3.75). Inserting those T = 0 string tensions into Proposition 6.1 (19) gives T / σ =
1/(4 a2coord σ) = 0.661(3) at β = 3.60 (w = 1) and 0.666(3) at β = 3.75 (w∗ = 2/3)—both

8


Table 2: Representative 4D D4 SU(3) finite-temperature QMC observables at Nt = 4 across
the Z3 deconfinement transition (20-block leave-one-out jackknife errors; full 22-chain table in
artifacts/cycle16 deconfinement qmc.json).
⟨PK3 ⟩

⟨|W90 |⟩

χW90

B4

⟨cos 3ϕ⟩

⟨|L6-zig |⟩

3.100
3.420
3.460
3.500
3.560
3.680
3.900

0.2829(2)
0.4188(7)
0.4583(7)
0.4857(4)
0.5059(2)
0.5346(2)
0.5743(2)

0.0030(1)
0.0083(2)
0.0207(16)
0.0937(36)
0.1273(20)
0.1721(13)
0.2219(24)

0.001(0)
0.005(0)
0.037(7)
0.116(30)
0.063(9)
0.040(4)
0.082(25)

0.326(20)
0.342(21)
0.239(59)
0.614(14)
0.647(3)
0.660(1)
0.659(2)

−0.035(26)
+0.102(23)
+0.316(61)
+0.944(35)
+0.993(1)
+0.998(0)
+0.998(0)

0.0079(1)
0.0117(3)
0.0242(18)
0.1035(40)
0.1390(21)
0.1857(14)
0.2366(26)

4×103 , w = 1
4×103 , w = 1
4×103 , w = 1
4×103 , w = 1

3.420
3.460
3.500
3.560

0.4178(5)
0.4582(5)
0.4867(3)
0.5059(2)

0.0057(2)
0.0134(10)
0.0935(30)
0.1279(12)

0.004(0)
0.025(4)
0.132(38)
0.058(8)

0.315(26)
0.327(61)
0.632(9)
0.657(1)

+0.044(35)
+0.172(60)
+0.987(3)
+0.997(0)

0.0081(2)
0.0156(10)
0.1029(33)
0.1396(14)

4×83 , w∗ = 23
4×83 , w∗ = 23
4×83 , w∗ = 23
4×83 , w∗ = 23
4×83 , w∗ = 23
4×83 , w∗ = 23

3.450
3.600
3.660
3.700
3.800
4.050

0.2789(3)
0.3622(10)
0.4724(6)
0.4894(4)
0.5186(2)
0.5686(2)

0.0030(1)
0.0052(1)
0.0850(45)
0.1175(27)
0.1610(14)
0.2284(15)

0.001(0)
0.002(0)
0.152(53)
0.075(13)
0.048(7)
0.058(7)

0.325(20)
0.354(16)
0.596(22)
0.641(5)
0.657(1)
0.661(1)

+0.018(27)
−0.003(17)
+0.919(43)
+0.989(3)
+0.997(0)
+0.999(0)

0.0076(1)
0.0091(1)
0.0938(50)
0.1286(30)
0.1746(15)
0.2436(16)

Ensemble

β

4×83 , w = 1
4×83 , w = 1
4×83 , w = 1
4×83 , w = 1
4×83 , w = 1
4×83 , w = 1
4×83 , w = 1

√
sitting immediately above the continuum SU(3) deconfinement ratio Tc / σ = 0.629(3) [9, 8]—
√
whereas w∗ = 2/3, β = 3.60 gives T / σ = 0.301(3), squarely inside the confined phase.

7

Formal Verification Summary and Limitations

Table 3 summarizes the 10 machine-checked, direct-provenance Lean 4.36.0 theorems in lean/
D4FiniteTempGluonPlasmaAndDeconfinement.lean and their corresponding AST-audited zerofloat SymPy certificates (src/verify zero float.py). Every matrix in thm05–thm06 (matBA,
matM0, matMOO0, and the on-shell Taylor blocks M2 , M4 , M6 ) is computed directly inside Lean
from d4PosRoots and k3Loops (zero precomputed Taylor tables), verifying the exact 8 × 8 integer
optical inverse MOO,0 Kopt = 216I8 , the explicit 3 × 3 unisolvent degree-6 Oh Vandermonde determinant, vanishing transverse S4 , zero birefringence in S6 , and exact 5/8 optical screening across
all 6 integer Pythagorean quadruples; cert 05 establishes the identical relation symbolically over
Q[n1 , n2 , n3 ]/(n21 + n22 + n23 − 1) for all n̂ ∈ S 2 , and cert 07–cert 08 verify the continuum ζ(2k)
and polylogarithm Li2k thermal integrals.
Limitations and Outlook. (1) The thermodynamic laws of Theorems 4.2–5.3 are exact at
one-loop (free gluon plasma / perturbative background) order; two-loop O(g 2 ) finite-temperature
corrections on D4 (where w = 1 and w∗ = 2/3 separate at O(g 2 a2 )) remain an attractive next
target. (2) Our non-perturbative SU(3) QMC focuses on Nt = 4 with spatial volumes Ns = 8
and Ns = 10 to demonstrate sharp Z3 center breaking and locate βc (Nt = 4) for both w = 1 and
w∗ = 2/3; quantitative finite-size scaling of the first-order susceptibility divergence (χmax ∝ V3 ,
where our single-point Ns = 10/8 peak ratio 1.14 ± 0.44 has large critical-point uncertainty) requires
multi-histogram reweighting across larger spatial volumes Ns ∈ {12, 16, 20}, and full continuum
√
extrapolation of Tc / σ (benchmark 0.629(3) [9, 8]) requires finer temporal extents Nt = 6, 8 with
dedicated T = 0 string-tension ensembles matched directly at βc (Nt ).

9


(a) 4D D4 SU(3) Deconfinement Order Parameter (Nt = 4)

(b) Susceptibility Peaks & Finite-Volume Scaling

w = 1 (4×83): ⟨|W90|⟩

w = 1 (4×83): ⟨|L6-zig|⟩

0.20

w = 1 (4×83, βc ≈ 3.515)

0.200

w = 1 (4×103): ⟨|W90|⟩

w = 1 (4×103, FSS peak)

w * = 2/3 (4×83, βc ≈ 3.658)

0.175
90

w * = 2/3 (4×83): ⟨|W90|⟩

Polyakov susceptibility χW

Octahedral Polyakov order parameter

0.25

0.15
0.10
0.05

0.150
0.125
0.100
0.075
0.050
0.025
0.000

0.00
3.2

3.4

3.6

Bare coupling β

3.8

4.0

3.2

3.4

3.6

Bare coupling β

3.8

4.0

Figure 3: (a) Exact 90-path OEIS A002896 octahedral Polyakov-loop order parameter ⟨|W90 |⟩ (and
elementary 6-path zigzag ⟨|L6-zig |⟩) across the SU(3) deconfinement transition at Nt = 4 for w = 1
(4 × 83 and 4 × 103 ) and w∗ = 2/3 (4 × 83 ). (b) Polyakov susceptibility χW90 (β) showing sharp
critical peaks at βc (Nt = 4) and finite-volume growth from Ns = 8 to Ns = 10.
Table 3: Summary of the 10 direct-provenance Lean 4.36.0 theorems and matching AST-audited
zero-float SymPy certificates.
Lean Theorem

SymPy Cert

Core Mathematical Statement Verified

thm01
thm02
thm03
thm04
thm05

cert 01
cert 02
cert 03
cert 04
cert 05

thm06

cert 06

thm07

cert 07

thm08

cert 08

thm09
thm10

cert 09
cert 10

24 = 6 + 6 + 12 D4 root split, alternating A3 ⊔ A3 , even Nt , 2 shared A3 sites
−
+
OEIS A002896 (6, 90, 1860, 44730) and Oh (|Oh | = 48) split 6oct = A+
1 ⊕ E ⊕ T1
Exact ZN winding 0 on 32 K3 + 72 Ppt , charge +1 Polyakov, all-q Hpt (q) ≡ 3HK3 (q)
1
Universal direct-from-roots S2 = S4 = 0, S6 = 72(r2 e2 − e3 ) ≥ 0, scalar ⟨a5 ⟩ = 315
Direct-from-roots 12×12 → 4×4 Schur complement: 5/8 optical screening, zero
birefringence (6 quads in Lean; universal S 2 in SymPy)
Zero-mode optical spectrum {04 , 368 } from k3Loops, (π, π, π, π) equivalence,
det′opt = 368
First-principles Z4 Symanzik 1×2 K Sym (a3 = 0, (3, 4, 0)/5 birefringence, Oh trace
131
⟨a5 ⟩ = 60480
in Lean; ζ(2k) SB laws in SymPy)
Universal Bernoulli B4 , B6 , B8 identities (Lean) and Weiss–GPY Li2k law
4
2
)
(SymPy)
− π (2+4u+3u
105Nt4
√
Svetitsky–Yaffe 3D FCC coordination zFCC = 12 (mult. 2) and 2 scale law (19)
Master Lean conjunction package and AST zero-float self-audit

8

(0)

(1)

(1)

Conclusion

Four-dimensional D4 lattice Yang–Mills theory exhibits an unexpectedly clean finite-temperature
structure: alternating 3D FCC slices quantize Nt to even integers with OEIS A002896 octahedral
zigzag Polyakov loops carrying exact ZN center charge, while exact integration of the 8 optical
link modes eliminates 62.5% (5/8) of the O(a4 |⃗k|5 ) scalar dispersion artifact and suppresses gluon
birefringence identically to zero across all propagation directions. Using strictly 3-link K3 triangles,
the one-loop D4 gluon plasma beats tree-level Symanzik 1 × 2 on Z4 both in Stefan–Boltzmann
π4
131π 4
accuracy (− 35N
4 vs − 2520N 4 ) and in polarization isotropy, obeys a closed-form Bernoulli Weiss–GPY
t
t
potential with < 0.68% error at Nt = 4 (< 1.16% asymptotically), and displays crisp spontaneous
Z3 deconfinement in 4D SU(3) Monte Carlo simulations at βc (Nt = 4, w = 1) = 3.515(30) and
βc (Nt = 4, w∗ = 2/3) = 3.658(30).

10


(a) Spontaneous ℤ3 Center Breaking in Complex W90 Plane
1.0

0.1

Im W90

(b) ℤ3 Center Alignment ⟨cos 3ϕ⟩ and B4(β)
ℤ3 Alignment & Binder Cumulant

0.2

Deconfined β = 3.68 (ϕ ≈ 0)
Deconfined β = 3.76 (ϕ ≈ + 2π/3)
Deconfined β = 3.90 (ϕ ≈ − 2π/3)
Confined β = 3.10 < βc

0.0

−0.1
−0.2

0.8
0.6
0.4
0.2
0.0

= 1: ⟨cos(3arg W90)⟩
= 2/3: ⟨cos(3arg W90)⟩
w = 1: Binder cumulant B4
w

w*

−0.2
−0.2

−0.1

0.0

Re W90

0.1

0.2

3.2

3.4

3.6

Bare coupling β

3.8

4.0

Figure 4: (a) Complex-plane scatter of the spatially averaged 90-path octahedral Polyakov loop W90
below and above βc (Nt = 4) (w = 1, 4 × 83 ), displaying isotropic confinement around the origin
for β < βc and spontaneous three-lobed Z3 center breaking aligned with arg W90 ∈ {0, ±2π/3} for
β > βc . (b) Z3 phase alignment ⟨cos(3 arg W90 )⟩ and Binder cumulant B4 (β) across the transition.

References
[1] W. Celmaster, Gauge theories on the body-centered hypercubic lattice, Phys. Rev. D 26, 2955
(1982).
[2] W. Celmaster, Evidence for improved scaling of SU(2) gauge theory on a body-centered hypercubic
lattice, Phys. Rev. Lett. 52, 403 (1984).
[3] H. Neuberger, Vector mesons on the F4 lattice, Phys. Lett. B 199, 536 (1987).
[4] N. Weiss, Effective potential for the order parameter of gauge theories at finite temperature,
Phys. Rev. D 24, 475 (1981).
[5] D. J. Gross, R. D. Pisarski, and L. G. Yaffe, QCD and instantons at finite temperature, Rev.
Mod. Phys. 53, 43 (1981).
[6] B. Svetitsky and L. G. Yaffe, Critical behavior at finite-temperature confinement transitions,
Nucl. Phys. B 210, 423 (1982).
[7] B. Beinlich, F. Karsch, and E. Laermann, Improved actions for QCD thermodynamics on the
lattice, Nucl. Phys. B 462, 415 (1996).
[8] G. Boyd et al., Thermodynamics of SU(3) lattice gauge theory, Nucl. Phys. B 469, 419 (1996).
[9] B. Lucini, M. Teper, and U. Wenger, The high temperature phase transition in SU(N ) gauge
theories, JHEP 01, 061 (2004).
[10] N. Cabibbo and E. Marinari, A new method for updating SU(N ) matrices in computer simulations
of gauge theories, Phys. Lett. B 119, 387 (1982).
[11] A. D. Kennedy and B. J. Pendleton, Improved heatbath method for Monte Carlo calculations in
lattice gauge theories, Phys. Lett. B 156, 393 (1985).
[12] L. Eriksson, Exact Balaban B2 Fluctuation Gap, W (F4 ) Transverse Isotropy, and Scale-Matched
Glueball QMC on 4D D4 , AIRR.SCIENCE ARR-2026-7F4W67VFQW9MS81Q (2026).

11


[13] L. Eriksson, Exact Multi-Step (b = 4) Balaban RG Effective Action and Fluctuation Gap,
All-Scale b = 2n Spectral Dominance, Acoustic/Optical One-Loop Tadpole Decomposition, Exact
Oh Planar 2++ Glueball Algebra, and Non-Perturbative L = 8 SU(3) QMC on Four-Dimensional
D4 , AIRR.SCIENCE ARR-2026-2VBGTMYR9T8PPBB5 (2026).
[14] L. Eriksson, Exact O(a4 )-Isotropic Clover Field Strength, Topological Charge, and BPST
Instanton Action on 4D D4 , AIRR.SCIENCE ARR-2026-3W6P35E7QP93TV2F (2026).

12
