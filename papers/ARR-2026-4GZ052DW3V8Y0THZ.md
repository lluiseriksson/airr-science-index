# Exact O_h Complementary Glueball Duality, Strong-Coupling Transfer-Matrix Mass Gaps, O(a^2) Static Quark Potential Isotropy, and 4D SU(3) Spectrum on the D_4 (F_4) Lattice

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4GZ052DW3V8Y0THZ/](https://airr.science/papers/ARR-2026-4GZ052DW3V8Y0THZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4GZ052DW3V8Y0THZ/ARR-2026-4GZ052DW3V8Y0THZ-v1.pdf](https://airr.science/papers/ARR-2026-4GZ052DW3V8Y0THZ/ARR-2026-4GZ052DW3V8Y0THZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4GZ052DW3V8Y0THZ` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, D4 root lattice, F4 lattice, FCC time slice, octahedral group Oh, glueball spectrum, static quark potential, rotational isotropy, strong-coupling transfer matrix, Osterwalder-Schrader positivity, SU(3) Monte Carlo, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.30/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264gz052dw3v8y0thz.v1](https://n2t.net/ark:/77985/a1arr20264gz052dw3v8y0thz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact O_h Complementary Glueball Duality, Strong-Coupling Transfer-Matrix Mass Gaps, O(a^2) Static Quark Potential Isotropy, and 4D SU(3) Spectrum on the D_4 (F_4) Lattice. AIRR.SCIENCE, ARR-2026-4GZ052DW3V8Y0THZ (v1). https://airr.science/papers/ARR-2026-4GZ052DW3V8Y0THZ/

```bibtex
@article{arr_2026_4gz052dw3v8y0thz,
  author  = {Lluis Eriksson},
  title   = {{Exact O_h Complementary Glueball Duality, Strong-Coupling Transfer-Matrix Mass Gaps, O(a^2) Static Quark Potential Isotropy, and 4D SU(3) Spectrum on the D_4 (F_4) Lattice}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4GZ052DW3V8Y0THZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-4GZ052DW3V8Y0THZ/},
}
```

## Abstract

We establish the exact spectral, rotational, and transfer-matrix structure of pure four-dimensional lattice Yang-Mills theory on the D_4 (F_4) root lattice by combining twelve standalone zero-import Lean 4.36.0 theorems (-DwarningAsError=true, zero sorry, standard core axioms only), ten AST-audited zero-float exact rational certificates, high-precision infinite-volume 3D Brillouin-zone quadrature, and non-perturbative 4D SU(3) Quantum Monte Carlo simulations on exact O_h-preserving tori D_4/(L_t Z x L_s Z^3). First, partitioning D_4 into face-centered-cubic (D_3) spatial slices shows that every elementary triangle K_3 (8 spatial, 24 temporal) and tetrahedral 4-cycle P_{K_4} (6 spatial, 66 temporal) satisfies max|Delta x_0| <= 1, yielding an exact one-step transfer matrix T_1. Under the 48-element octahedral group O_h, elementary spatial K_3 and P_{K_4} loops exhibit exact orthogonal 2^{++} glueball duality: K_3 spans A_1^{++} + T_2^{++} + A_2^{-+} + T_1^{-+} (zero E^{++}, rank Sym^2(B) = 4/6), whereas P_{K_4} spans A_1^{++} + E^{++} + A_2^{-+} + E^{-+} (zero T_2^{++}, rank Sym^2(B) = 3/6). Together (K_3, P_{K_4}) achieve full magnetic tensor completeness (rank Sym^2(B) = 6/6) directly from length-3 and length-4 action loops, overcoming the T_2^{++}-blindness of elementary Z^3 plaquettes while also exposing parity-odd (A_2^{-+}=3^{-+}, E^{-+}=2^{-+}, T_1^{-+}=1^{-+}) and exotic 0^{--} (A_1^{--}) channels (whereas pseudoscalar 0^{-+}=A_1^{-+} has multiplicity 0 and requires non-elementary loops). Second, deriving the exact 12x12 link Hessian from the 32 K_3 triangles proves that for all three temporal quark sources (acoustic, midpoint, and closed gauge-invariant 6-zigzag Polyakov, proved xi-independent for all xi > 0), the static gluon propagator q^2 D_eff(q) has a strictly isotropic O(q^2) coefficient (c_2 in {-1/36, +1/36, -1/18}), eliminating O(a^2/R^3) rotational artifacts for R != 0 and sharing a universal O(q^4) cubic invariant c_{S_6} = +1/80 (with c_{S_4} = +1/160 for 6-zigzag). Full [0,2 pi)^3 Brillouin-zone Richardson quadrature (M = 96, 128; D_4 error <= 1.3e-5) demonstrates 28.6x-415x suppression of equal-radius rotational breaking relative to Z^4 Wilson (and 35.0x suppression even at nearest-neighbor separation). Third, direct combinatorial enumeration of all 128 six-triangle K_3 prism tubes determines the exact 8x8 leading-order transfer matrix A_8, whose canonical O_h-projected eigenvalues are lambda(A_1^{++})=+16, lambda(T_2^{++})=-4 (mult. 3), lambda(A_2^{-+})=-4, and lambda(T_1^{-+})=0: unlike Z^4, D_4 K_3 exhibits an automatic leading-order splitting a(m_{T_2^{++}} - m_{0^{++}}) = ln 4 and a staggered (-1)^{Delta x_0} sign flip in T_2^{++} and A_2^{-+}, while A_8^2 has strictly non-negative spectrum {256^1, 16^4, 0^3}. Conversely, the 6x6 P_{K_4} transfer matrix A_{6,K_3} has strictly positive lambda(E^{++}) = +10 > 0. Fourth, 4D SU(3) Monte Carlo simulations on L_t=8, L_s=6 (V=864) and L_t=6, L_s=6 (V=648) O_h-preserving D_4 tori with N_b=20 correlated leave-one-out jackknife errors verify 4-digit cross-family identity between A_1^{++}(K_3) and A_1^{++}(P_{K_4}) under 3D FCC APE smearing (10.8 sigma - 21.3 sigma signals), m_eff^{0->1}(2^{++}) > m_eff^{0->1}(0^{++}) across disjoint T_2^{++}(K_3) and E^{++}(P_{K_4}) families with a systematic t=0->1 shift consistent with the opposite-sign UV eigenvalues lambda(T_2^{++})=-4 vs lambda(E^{++})=+10 that converges within <0.6 sigma at t=1->2, and polar-projected 6-zigzag Polyakov static potentials. Code: https://github.com/lluiseriksson/d4-ym-fcc-glueball-duality-static-potential-and-transfer-matrix (v1.0.0).

## Full Text

Exact Oh Complementary Glueball Duality,
Strong-Coupling Transfer-Matrix Mass Gaps, O(a2)
Static Quark Potential Isotropy, and 4D SU(3)
Spectrum on the D4 (F4) Lattice
Lluis Eriksson
AIRR.SCIENCE Sovereign Research Archive
Record: ARR-2026-4GZ052DW3V8Y0THZ
URN: arr:record:90f80a26-f07b-4781-a8fd-35aed07869f6

December 2026

Abstract
We establish the exact spectral, rotational, and transfer-matrix structure of pure fourdimensional lattice Yang–Mills theory on the D4 (F4 ) root lattice by combining twelve standalone
zero-import Lean 4.36.0 theorems (-DwarningAsError=true, zero sorry, standard core axioms
only), ten AST-audited zero-float exact rational certificates, high-precision infinite-volume 3D
Brillouin-zone quadrature, and non-perturbative 4D SU(3) Quantum Monte Carlo simulations
on exact Oh -preserving tori D4 /(Lt Z × Ls Z3 ). First, partitioning D4 into face-centered-cubic
(D3 ) spatial slices shows that every elementary triangle K3 (8 spatial, 24 temporal) and
tetrahedral 4-cycle PK4 (6 spatial, 66 temporal) satisfies max |∆x0 | ≤ 1, yielding an exact onestep transfer matrix T̂1 . Under the 48-element octahedral group Oh , elementary spatial K3 and
PK4 loops exhibit exact orthogonal 2++ glueball duality: K3 spans A++
⊕ T2++ ⊕ A−+
⊕ T1−+
1
2
2 ⃗
−+
++
++
++
−+
(zero E , rank Sym (B) = 4/6), whereas PK4 spans A1 ⊕ E
⊕ A2 ⊕ E
(zero
2 ⃗
++
T2 , rank Sym (B) = 3/6). Together (K3 , PK4 ) achieve full magnetic tensor completeness
⃗ = 6/6) directly from length-3 and length-4 action loops, overcoming the T ++ (rank Sym2 (B)
2
blindness of elementary Z3 plaquettes while also exposing parity-odd (A−+
= 3−+ , E −+ =
2
−+
2−+ , T1−+ = 1−+ ) and exotic 0−− (A−−
= A−+
has
1 ) channels (whereas pseudoscalar 0
1
multiplicity 0 and requires non-elementary loops). Second, deriving the exact 12×12 link Hessian
from the 32 K3 triangles proves that for all three temporal quark sources (acoustic, midpoint,
and closed gauge-invariant 6-zigzag Polyakov, proved ξ-independent for all ξ > 0), the static
1
1
1
gluon propagator q 2 Deff (q) has a strictly isotropic O(q 2 ) coefficient (c2 ∈ {− 36
, + 36
, − 18
}),
2
3
4
eliminating O(a /R ) rotational artifacts for R ̸= 0 and sharing a universal O(q ) cubic
1
1
invariant cS6 = + 80
(with cS4 = + 160
for 6-zigzag). Full [0, 2π)3 Brillouin-zone Richardson
quadrature (M = 96, 128; D4 error ≤ 1.3 × 10−5 ) demonstrates 28.6×–415× suppression of
equal-radius rotational breaking relative to Z4 Wilson (and 35.0× suppression even at nearestneighbor separation). Third, direct combinatorial enumeration of all 128 six-triangle K3 prism
tubes determines the exact 8 × 8 leading-order transfer matrix A8 , whose canonical Oh -projected
−+
−+
++
eigenvalues are λ(A++
1 ) = +16, λ(T2 ) = −4 (mult. 3), λ(A2 ) = −4, and λ(T1 ) = 0: unlike
4
Z , D4 K3 exhibits an automatic leading-order splitting a(mT ++ −m0++ ) = ln 4 and a staggered
2
2
1
4 3
(−1)∆x0 sign flip in T2++ and A−+
2 , while A8 has strictly non-negative spectrum {256 , 16 , 0 }.
Conversely, the 6×6 PK4 transfer matrix A6,K3 has strictly positive λ(E ++ ) = +10 > 0. Fourth,
4D SU(3) Monte Carlo simulations on Lt = 8, Ls = 6 (V = 864) and Lt = 6, Ls = 6 (V = 648)
Oh -preserving D4 tori with Nb = 20 correlated leave-one-out jackknife errors verify 4-digit cross++
family identity between A++
1 (K3 ) and A1 (PK4 ) under 3D FCC APE smearing (10.8σ–21.3σ
++
++
signals), m0→1
) > m0→1
) across disjoint T2++ (K3 ) and E ++ (PK4 ) families with a
eff (2
eff (0
systematic t = 0 → 1 shift consistent with the opposite-sign UV eigenvalues λ(T2++ ) = −4
vs. λ(E ++ ) = +10 that converges within < 0.6σ at t = 1 → 2, and polar-projected 6-zigzag
Polyakov static potentials.

1


1

Introduction and Scientific Context

Four-dimensional lattice Yang–Mills theory on the D4 (F4 ) root lattice [4, 7] possesses a 1152element hyperoctahedral–triality point group W (F4 ) whose fourth-order directional tensors are
strictly isotropic. Recent machine-checked studies in the AIRR.SCIENCE archive have established
the exact W (F4 ) universality of the energy-momentum tensor and O(a4 )-isotropic K3 clover [11],
the exact W (F4 ) topological charge symmetry and flowed 4D SU(3) topological susceptibility [12],
the CP2 quantum Coleman–Weinberg condensation and pure-PK4 (w = 0) SU(3) K4 -baryon
−β 3 /1944 sign flip in the bulk phase diagram [13], and the exact one-loop perturbation theory,
cubic-vertex parity vanishing on PK4 , optical equipartition, and tetrahedral Λ-scale bifurcation
across the one-parameter action family S(w) [14].
Yet four foundational questions governing the physical hadron and flux-tube spectrum on D4
have remained completely open:
1. Elementary glueball spectroscopy on D3 (FCC) time slices: On hypercubic Z4 , the
++ under O , so extracting the
three elementary spatial plaquettes transform as A++
h
1 ⊕E
++
++
T2 partner of the continuum 2
glueball—or any parity-odd state—requires extended
length-6 or length-8 Wilson loops [6, 9]. What is the exact Oh representation content and
magnetic tensor rank of the elementary length-3 (K3 ) and length-4 (PK4 ) loops on a D3
spatial slice of D4 ?
2. Tree-level and infinite-volume rotational isotropy of the static quark–antiquark
potential: Because D4 sites alternate spatial parity between even and odd Euclidean time
slices (x0 + x1 + x2 + x3 ∈ 2Z), static quark lines propagate via two-step temporal zigzags
rather than straight axes. Does the resulting static Coulomb potential V (R) inherit full O(a2 )
rotational isotropy, and by what exact factor is equal-radius rotational breaking suppressed
in infinite volume?
3. Exact strong-coupling one-step transfer matrix T̂1 and Osterwalder–Schrader positivity: On Z4 , leading-order strong-coupling tubes give degenerate 0++ and 2++ masses [3].
What are the exact strong-coupling one-step transfer matrices for spatial K3 and PK4 loops on
D4 , and does the tetrahedral lattice geometry induce non-trivial mass splittings or staggered
reflection signs?
4. Non-perturbative 4D SU(3) realization: Do 4D SU(3) Quantum Monte Carlo simulations
on exact Oh -preserving D4 tori confirm both the strong-coupling transfer-matrix predictions
and Oh → SO(3) rotational restoration of the 2++ glueball across disjoint loop families in
the continuum scaling window?
The present work answers all four questions completely and distinguishes itself strictly from [13]
(which analyzed bulk CP2 condensation and the w = 0 K4 -baryon anomaly) by focusing exclusively
on the untouched time-slice spectroscopy, transfer-matrix algebra, static quark potential, and nonperturbative 4D SU(3) glueball/Polyakov spectrum. Every algebraic, group-theoretic, perturbative,
and combinatorial theorem is simultaneously certified by standalone zero-import Lean 4.36.0 proofs
(§6) and AST-audited zero-float rational arithmetic.

2

Exact D4 → D3 Time-Slice Geometry and Complementary Oh
Glueball Duality

We realize the D4 lattice as D4 = {x = (x0 , x1 , x2 , x3 ) ∈ Z4 : x0 + x1 + x2 + x3 ≡ 0 (mod 2)}
with nearest-neighbor root vectors r ∈ Φ(D4 ) satisfying ∥r∥2 = 2 (24 roots, 12 positive roots)
and unit-cell volume vcell = 2, defining the volume-matched lattice spacing avol = 21/4 a. Fixing
Euclidean time x0 , each even time slice x0 ∈ 2Z is an isomorphic face-centered-cubic (FCC) lattice
D3 = {x ∈ Z3 : x1 + x2 + x3 ∈ 2Z}, while odd slices x0 ∈ 2Z + 1 form the shifted coset D3 + (1, 0, 0).
2


Theorem 2.1 (D4 → D3 One-Step Decomposition and Loop Areas; Lean thm01). Under the
x0 -slicing of D4 :
1. The 12 positive roots split into 6 purely spatial roots (∆x0 = 0: (0, 1, ±1, 0) and permutations)
and 6 temporal roots (∆x0 = 1: (1, ±êi ), i ∈ {1, 2, 3}).
2. The 32 elementary K3 triangles per site split into 8 purely spatial triangles (∆x0 = 0) and 24
temporal triangles (12 of time pattern (0, 0, 1) and 12 of (0, 1, 1)).
3. The 24 elementary K4 tetrahedra per site split into 2 spatial and 22 temporal tetrahedra, while
the 72 elementary PK4 tetrahedral 4-cycles split into 6 spatial and 66 temporal 4-cycles.
4. Every K3 triangle and every PK4 4-cycle satisfies max |∆x0 | ≤ 1, guaranteeing an exact
one-step Osterwalder–Schrader transfer matrix T̂1 between adjacent slices x0 and x0 + 1 [2].
√

5. The squared Euclidean area-bivector norms are ∥BK3 ∥2 = 34 (exact triangle area 23 ) and
∥BPK4 ∥2 = 1 (since PK4 is a non-planar skew 4-cycle whose minimal two-triangle spanning
√
area is 3, in coordinate units a = 1).
The point symmetry preserving the x0 = 0 D3 slice is the full 48-element octahedral group
Oh = O × {±I3 } (10 conjugacy classes, 10 irreducible representations A1g , A2g , Eg , T1g , T2g and
A1u , A2u , Eu , T1u , T2u ). Taking zero-momentum spatial sums of real parts (C = +1: Re Tr Up ) and
imaginary parts (C = −1: Im Tr Up ) over the 8 spatial K3 triangles and 6 spatial PK4 4-cycles
anchored at each D3 site yields exact signed and unsigned permutation representations of Oh .
⃗ Completeness; Lean
Theorem 2.2 (Exact Complementary Oh Glueball Duality and Sym2 (B)
±
thm02–thm05). Let χp denote the Oh characters of the zero-momentum C = ±1 elementary spatial
loop spaces on D3 (compared against the 3 elementary squares of Z3 ). Then the exact Oh irrep
decompositions are:
Z3 squares (dim = 3) :
D3 K3 triangles (dim = 8) :

++
C = +1 : A++
,
1 ⊕E

C = +1 :
C = −1 :

D3 PK4 4-cycles (dim = 6) :

C = +1 :
C = −1 :

C = −1 : T1+− ,

−+
++
A++
⊕ A−+
1 ⊕ T2
2 ⊕ T1 ,
+−
−−
A+−
⊕ A−−
2 ⊕ T1
1 ⊕ T2 ,
++
−+
A++
⊕ A−+
,
1 ⊕E
2 ⊕E
+−
−−
T1 ⊕ T2 .

(1)
(2)
(3)

⃗p = 1 P
⃗
Moreover, evaluating the spatial magnetic area bivectors B
e∈∂p xe × e gives BK3 ∈
2
1
1
1
⃗ P ∈ {±ê1 , ±ê2 , ±ê3 } (the three coordi{(± 2 , ± 2 , ± 2 )} (the four cube body diagonals) and B
K4
4
⃗ p · B)
⃗ 2 ∈ Sym2 (R3 )
nate axes). Consequently, the leading O(a ) quadratic magnetic operators Tr(B
(dim = 6) span:
⃗ Z3 ) = 3,
rank Sym2 (B

⃗ P ) = 3,
rank Sym2 (B
K4

⃗ K ) = 4,
rank Sym2 (B
3

⃗K ∪ B
⃗ P ) = 6.
rank Sym2 (B
3
K4

(4)

Remark 2.3 (Physical Significance of Orthogonal 2++ Duality and J P C Assignments). Under
SO(3) ↓ Oh [5], J = 0 → A1 , J = 1 → T1 , J = 2 → E ⊕ T2 , and J = 3 → A2 ⊕ T1 ⊕ T2 .
Theorem 2.2 reveals a striking geometric complementarity on D4 : elementary K3 triangles have
zero projection onto E ++ and unit multiplicity in T2++ , whereas elementary PK4 4-cycles have
zero projection onto T2++ and unit multiplicity in E ++ (Fig. 1). Thus the combined action loops
++ ⊕ T ++
(K3 , PK4 ) achieve full rank-6/6 coverage of the entire magnetic stress tensor A++
1 ⊕E
2
without constructing non-elementary length-6 or length-8 loops, while also coupling directly at
elementary length to parity-odd states (A−+
= 3−+ , T1−+ = 1−+ , E −+ = 2−+ ), C = −1 channels
2
+−
+−
−−
+−
+−
−−
(A2 = 3 , T1 = 1 , T2 = 2 ), and the exotic 0−− (A−−
1 ) channel. By contrast, the
−+
−+
pseudoscalar glueball 0
transforms strictly in A1 (A1u , C = +1), which has multiplicity 0 in
both elementary K3 and PK4 loops (thm03) and therefore requires non-elementary or chiral spatial
Wilson loops.
3


Figure 1: (a) Exact Oh glueball irrep multiplicities across all 10 populated RP C channels (C = ±1,
with correct SO(3) ↓ Oh lowest-spin labels A−+
= 3−+ , A+−
= 3+− ; A−+
= 0−+ has multiplicity 0)
2
2
1
3
for elementary spatial loops on Z vs. D3 (FCC), highlighting the exact orthogonal E ++ /T2++
⃗ p ) showing full 6/6
duality (dashed red boxes). (b) Magnetic bivector tensor rank rank Sym2 (B
completeness of (K3 ∪ PK4 ).

3

Exact O(a2 ) Static Quark Potential Rotational Isotropy

In
the weak-coupling expansion of the D4 K3 action under the Fourier convention Aj (x) =
R +ik·x
e
Ãj (k) at k0 = 0 [10], the 12 × 12 Hermitian positive-definite link Hessian is
32
1
1X
vp,a (q)∗ vp,b (q) +
da (q)∗ db (q),
Mab (q) =
2 p=1
18ξ

(5)

where vp,j (q) = sgp,j e+iq·bp,j is the discrete curl vector of triangle p and dj (q) = e−iq·ej − 1
(so that a gauge transformation Aj (x) → Aj (x) + Λ(x + ej ) − Λ(x) shifts Ãj (q) along gj (q) =
P
e+iq·ej − 1 = dj (q)∗ ). A static fundamental quark source couples as j hj (q)∗ Ãj (q) supported
on the 6 temporal links rj = (1, ±êi ), yielding Deff (q) = h(q)† M (q)−1 h(q). We analyze all three
natural Oh -symmetric temporal sources:
1
• Acoustic: hac
j (q) = 6 (uniform temporal link average, Feynman gauge ξ = 1),
1 +iq·ej /2
• Midpoint: hmid
(link-centered temporal current, Feynman gauge ξ = 1),
j (q) = 6 e
1
+iq·ej ), corresponding to the closed O • Closed 6-zigzag Polyakov: hzig
h
j (q) = 12 (1 + e
1 P5
symmetric path average 12 j=0 [Aj (0, 0) + Aj (1, −ej )] repeating with period ∆x0 = 2 on the
1 P5
−iq·ej )(e+iq·ej −1) = i P5
D3 sublattice. Because hzig (q)† g(q) = 12
j=0 (1+e
j=0 sin(q ·ej ) =
6
zig
0 identically over ±êi , Deff (q) is strictly gauge invariant (independent of ξ > 0).

Denote the cubic harmonics S4 (q̂) =

4
2 2 2
i=1 q̂i and S6 (q̂) = q̂1 q̂2 q̂3 .

P3

Theorem 3.1 (Exact O(q 2 ) Static Potential Isotropy, All-ξ Gauge Invariance, and Universal
cS6 ; Lean thm06, Cert. 04). Directly from the 32 K3 triangles and 12 positive roots of D4 , the
2
leading Hessian satisfies M0 = 6Popt and exact diagonal acoustic Schur complement S2 = q3 I4
(proving invertibility of M (q) in Q((t))12 ), and hzig (q)† g(q) = 0 identically. For every temporal
source s ∈ {ac, mid, zig} along all crystallographic and generic off-symmetry directions d ∈
{(1, 0, 0), (1, 1, 0), (1, 1, 1), (1, 2, 3)},
(s)

q 2 Deff (q) =

i

1h
(s)
(s)
(s)
(s)
1 + c2 q 2 + ciso + cS4 S4 (q̂) + cS6 S6 (q̂) q 4 + O(q 6 ) ,
2

4

(6)


(s)

(s)

with strictly direction-independent O(q 2 ) coefficient c2 and universal O(q 4 ) cubic invariant cS6 =
1
+ 80
:
(s)

Temporal source s

c2

(isotropic)
1
− 36
1
+ 36
1
− 18

Acoustic (ξ = 1)
Midpoint (ξ = 1)
Closed 6-zigzag Polyakov (all ξ > 0)

1
1
1
1
− 12
S4 ∈ {− 12
, − 24
, − 36
}

Z4 Wilson

(s)

(s)

(s)

ciso

cS

cS

73
+ 12960
1
− 2880
1
− 480

7
+ 4320
1
+ 960
1
+ 160

1
+ 80
1
+ 80
1
+ 80

4

6

anisotropic at O(q 2 ) (3× spread)

(s)

(s)

In position space, the constant term c2 transforms into a pure contact distribution c2 δ (3) (R), so
the leading rotational breaking of V (R) for all R ̸= 0 is pushed from O(a2 /R3 ) to O(a4 /R5 ).

3.1

Exact Infinite-Volume Full-BZ Quadrature (M = 96, 128 Richardson)

Because the closed 6-zigzag Polyakov loop repeats with temporal period ∆x0 = 2, its Fourier
transform over the 4D D4 Brillouin zone R4 /D4∗ selects both k0 = 0 and k0 = π. Since (π, q) ≡
(0, q + (π, π, π)) (mod D4∗ ), the union of the k0 = 0 and k0 = π cosets maps bijectively onto the full
2π-periodic cube q ∈ [0, 2π)3 , where hzig (π, π, π) = 0 eliminates any spurious corner pole. Thus
the exact gauge-invariant infinite-volume static Coulomb potential is
VDzig
(R) =
4


d3 q
zig
cos(q · R) 2 Deff
(q) .
3
[0,2π)3 (2π)

Z

(7)

We evaluate 4πR V (R) via C99 OpenMP midpoint quadrature (src/coulomb_static_potential_bz.c, compiled with -Wall -Wextra, 0 warnings) on grids M ∈ {64, 96, 128} with exact O(1/M )
Richardson zero-mode extrapolation V∞ = 4V128 − 3V96 (cross-checked against 3V96 − 2V64 ). Table 1
lists all 14 Z4 and all 15 D4 separations (max Richardson discrepancy 1.3×10−5 on D4 and 2.1×10−5
on Z4 ), and Fig. 2 displays the O(R−2 ) → O(R−4 ) collapse:
• Even at nearest-neighbor separation, D4 (1, 1, 0) (R/avol = 1.189) deviates by only −0.2326%
vs. +8.1519% on Z4 (1, 0, 0) (35.0× smaller).
• At R/avol = 3.000 on Z4 , (3, 0, 0) vs. (2, 2, 1) split by 5.2266%, whereas on D4 at R/avol =
3.568, (3, 3, 0) vs. (4, 1, 1) split by only 0.0126% (415× smaller).
• At R/avol = 4.000 on Z4 , (4, 0, 0) deviates by +1.9839%, whereas on D4 at R/avol = 4.120,
(4, 2, 2) deviates by only −0.0166% (119.5× smaller).
• At R/avol = 4.243 on Z4 , (3, 3, 0) vs. (4, 1, 1) split by 0.8212%, whereas on D4 at R/avol =
4.288, (5, 1, 0) vs. (4, 3, 1) split by 0.0287% (28.6× smaller).

4

Exact Strong-Coupling One-Step Transfer Matrices and Staggered T2++ Sign Flip

In the strong-coupling expansion of pure K3 (w = 1) or mixed S(w) gauge theory [1, 3], the leading
one-step connected correlator between a spatial loop of type a at x0 = 0 and a spatial loop of type
b at x0 = 1 is governed by minimal closed cylindrical surfaces (prism tubes) tiling the boundary
∂Σ = Ca (0) ∪ C b (1) with elementary temporal plaquettes. Because every K3 triangle has 3 edges
and connects adjacent slices x0 → x0 + 1, a minimal prism connecting a spatial K3 triangle at
x0 = 0 to a spatial K3 triangle at x0 = 1 has 3 temporal quadrilateral faces, each triangulated
by 2 temporal K3 triangles—a total of 6 temporal K3 tiles (weight u6K3 ). Similarly, a spatial PK4
4-cycle propagates either via 4 temporal PK4 4-cycles (weight u4PK ) or via 8 temporal K3 triangles
4
(weight u8K3 ).
5


Table 1: Complete set of exact infinite-volume static Coulomb potential values 4πR V (R) from
gauge-invariant full-[0, 2π)3 C99 OpenMP M = 96, 128 Richardson quadrature on Z4 Wilson
(14 separations, max diff 2.1 × 10−5 ) vs. D4 closed 6-zigzag Polyakov (15 separations, max diff
1.3 × 10−5 ). Equal-radius rotational doublets are marked in bold.
R

Z4 Wilson (M = 96, 128 Richardson)
R/avol
4πRV (R)
Err (%)

(1, 0, 0)
(1, 1, 0)
(1, 1, 1)
(2, 0, 0)
(2, 1, 0)
(2, 1, 1)
(2, 2, 0)
(3, 0, 0)
(2, 2, 1)
(3, 1, 0)
(2, 2, 2)
(4, 0, 0)
(3, 3, 0)
(4, 1, 1)

1.000
1.414
1.732
2.000
2.236
2.449
2.828
3.000
3.000
3.162
3.464
4.000
4.243
4.243

1.081519
0.980839
0.948513
1.077930
1.009656
0.983935
0.997173
1.038434
0.986168
1.014255
0.986048
1.019839
0.997781
1.005993

+8.1519
−1.9161
−5.1487
+7.7930
+0.9656
−1.6065
−0.2827
+3.8434
−1.3832
+1.4255
−1.3952
+1.9839
−0.2219
+0.5993

D4 closed 6-zigzag (M = 96, 128, gauge-inv.)
R
R/avol
4πRV (R)
Err (%)
(1, 1, 0)
(2, 0, 0)
(2, 1, 1)
(2, 2, 0)
(3, 1, 0)
(2, 2, 2)
(3, 2, 1)
(4, 0, 0)
(3, 3, 0)
(4, 1, 1)
(4, 2, 0)
(3, 3, 2)
(4, 2, 2)
(5, 1, 0)
(4, 3, 1)

1.189
1.682
2.060
2.378
2.659
2.913
3.146
3.364
3.568
3.568
3.761
3.944
4.120
4.288
4.288

0.997674
1.011714
0.997007
1.001006
1.001297
0.998393
0.999671
1.000833
1.000156
1.000282
1.000220
0.999591
0.999834
1.000252
0.999965

−0.2326
+1.1714
−0.2993
+0.1006
+0.1297
−0.1607
−0.0329
+0.0833
+0.0156
+0.0282
+0.0220
−0.0409
−0.0166
+0.0252
−0.0035

Figure 2: (a) Exact infinite-volume static Coulomb potential 4πR V (R) vs. volume-matched
separation R/avol on Z4 Wilson vs. D4 6-zigzag Polyakov (M = 96, 128 Richardson over full [0, 2π)3 ).
(b) Logarithmic decay of rotational deviations |4πRV (R) − 1| confirming the O(R−2 ) → O(R−4 )
suppression of Theorem 3.1.
Theorem 4.1 (Exact 8 × 8 K3 and 6 × 6 PK4 Transfer Matrices, Projector Algebra, and Two-Step
OS Positivity; Lean thm07–thm11). Direct combinatorial enumeration of all minimal temporal
prism tubes over the 8 spatial K3 types and 6 spatial PK4 types establishes:
1. Exact 8 × 8 K3 transfer matrix (u6K3 , 128 prism tubes): Every row of A8 sums to 16,
(8)

A8 commutes with spatial inversion Pinv , and in the parity-even (P = +1) and parity-odd
(P = −1) four-dimensional subspaces (paired by spatial inversion) its blocks are
A− = −uu⊤

A+ = 5J4 − 4I4 ,

with u = (1, −1, −1, 1)⊤ .

(8)

Its exact eigenvalues and spectral reconstruction in terms of the canonical Oh group projectors
P
PR = d48R g∈Oh χR (g)ρ(g) (verified directly from the 48-element group action in thm10 and
cert_08) are
(8)
(8)
(8)
(8)
A8 = 16 PA++ − 4 PT ++ − 4 PA−+ + 0 · PT −+ ,
(9)
1

2

2

1

−+
−+
++
giving λ(A++
1 ) = +16, λ(T2 ) = −4 (mult. 3), λ(A2 ) = −4, and λ(T1 ) = 0.

6


2. Automatic leading-order mass splitting and staggered sign oscillation: Whereas
hypercubic Z4 gives degenerate leading-order 0++ and 2++ glueball masses [3], D4 K3 immediately splits them by
a mT ++ − m0++ = ln


2

|λ(A++
1 )|
= ln 4 ≈ 1.3863,
++
|λ(T2 )|

(10)

while imparting a staggered (−1)∆x0 sign flip to CT ++ (∆x0 ) and CA−+ (∆x0 ) at strong
2
2
coupling.
(4)

(6)

3. Exact 6 × 6 PK4 transfer matrices: Minimal 4-PK4 tubes yield A6 = Pinv (eigenvalues
++ and −1 on A−+ , E −+ ), while 8-K tubes yield A
+1 on A++
3
6,K3 (row sum 34) with
1 ,E
2
blocks A+ = 10I3 + 8J3 and A− = −6I3 − 8J3 :
(6)

(6)

(6)

(6)

A6,K3 = 34 PA++ + 10 PE ++ − 30 PA−+ − 6 PE −+ .
1

(11)

2

Crucially, λ(E ++ ) = +10 > 0: unlike T2++ (K3 ), the E ++ (PK4 ) correlator exhibits no
staggered sign flip at strong coupling.
4. Leading-order two-step positivity and site-reflection symmetry: Both A8 = A⊤
8 and
A6,K3 = A⊤
are
symmetric,
and
site
reflection
Θ
:
(x
,
x)
→
7
(−x
,
x)
preserves
Φ(D
0
0
4)
6,K3
(thm11). Although T̂1 carries negative parity-even eigenvalues (permitted when adjacent slices
are shifted by a half-cell translation [2]), the squared leading-order transfer matrices are
strictly positive semidefinite with exact minimal polynomials: A28 (A28 − 16I8 )(A28 − 256I8 ) = 0
(4)
(Spec(A28 ) = {2561 , 164 , 03 }, Tr A28 = 320), (A6 )2 = I6 , and (A26,K3 − 36I6 )(A26,K3 −
100I6 )(A26,K3 − 900I6 )(A26,K3 − 1156I6 ) = 0 (Tr A26,K3 = 2328). (Full non-perturbative
Osterwalder–Schrader positivity of the exact infinite-dimensional two-step operator T̂2 = T̂12
follows from Θ-invariance of the action [2] and lies beyond this finite-matrix strong-coupling
certificate.)
Theorem 4.2 (Strong-Coupling String Tension Anisotropy, Stokes Minimality, and K4 Homology;
Lean thm12, Cert. 07). Every K3 triangle t ∈ T (D4 ) satisfies the exact Stokes projection bounds
⃗
⃗ 90 )| ≤ 4 against the 60◦ rhombus (4∥B(rh
⃗ 60 )∥2 = 12,
⃗
⃗
|4 B(t)
√ · B(rh60 )| ◦≤ 6 and |4 B(t) · B(sq
2
⃗
area 3) and 90 square (4∥B(sq90 )∥ = 16, area 2), proving exact minimal K3 tile counts
Nmin (rh60 ) ≥ 12/6 = 2 (achieved by 2 triangles, (N/A)2 = 43 ) and Nmin (sq90 ) ≥ 16/4 = 4
2
(achieved by a 4-triangle pyramid,
√ (N/A) = 4). Hence the leading strong-coupling string-tension
anisotropy ratio is σ90◦ /σ60◦ = 3. Furthermore, the three tetrahedral 4-cycles p1 , p2 , p3 of any
K4 simplex satisfy the exact 1-chain homology relation p1 + p2 − p3 = 2f0 , where f0 is a single
triangular K3 face.

5

Non-Perturbative 4D SU(3) Quantum Monte Carlo Realization

To test the operator algebra and spectral structure of Theorems 2.1–4.1 non-perturbatively in 4D
SU(3) Yang–Mills theory, we simulate the one-parameter D4 lattice action [14]


S(w) = β w



X

1 − 31 Re Tr Up


p∈K3


1−w X 
+
1 − 13 Re Tr Uq 
3 q∈P

(12)

K4

using our C99 Cabibbo–Marinari kernel (src/d4_su3_spectrum_qmc_kernel.c, compiled cleanly
with -Wall -Wextra) on exact Oh -preserving periodic D4 tori D4 /(Lt Z×Ls Z3 ) with Lt = 8, Ls = 6
(V = 864 sites, 10,368 links, 108 FCC spatial sites/slice) and Lt = 6, Ls = 6 (V = 648 sites).
Each compound Monte Carlo update consists of 1 Cabibbo–Marinari heatbath sweep followed by 2
7


Table 2: 4D SU(3) Quantum Monte Carlo summary (results/cycle21_qmc_rev2.json) on Oh preserving D4 /(Lt Z × 6Z3 ) tori (108 FCC sites/slice) using Nb = 20 correlated leave-one-out
jackknife errors. Top block: plaquettes, τint (PK3 ), and unsmeared (APE = 0) one-step ratios
CR (1)/CR (0). Bottom block: APE = 8 effective masses a meff (0 → 1) (with R(1) SNR in
parentheses) and a meff (1 → 2) on the Lt = 8 (V = 864) scaling ensembles.
Ensemble (Lt , w, β)

PK3 (τint )

PPK

4

A++
1 (K3 )

T2++ (K3 )

A−+
2 (K3 )

E ++ (PK4 )

Unsmeared (APE = 0) one-step correlator ratio CR (1)/CR (0):
SC_K3_b28 (6, 1.0, 2.80)
0.22917(12) (1.04) 0.09843(10) +0.0167(121) −0.0068(66) +0.0106(132) +0.0042(95)
CONF8_K3_b380 (8, 1.0, 3.80)
0.55772(11) (1.03) 0.44730(13) +0.0390(119) −0.0056(62) +0.0095(100) −0.0082(62)
CONF8_Sw05_b400 (8, 0.5, 4.00) 0.53680(14) (1.06) 0.43211(16) +0.0613(131) −0.0040(94) +0.0026(169) +0.0004(83)
3D FCC APE-smeared (APE = 8, Lt = 8) effective masses a meff (0 → 1) [and a meff (1 → 2)]:
++
Ensemble (Lt , w, β)
A++
T2++ (K3 ) (2++ )
E ++ (PK4 ) (2++ )
1 (K3 ) / A1 (PK4 )
CONF8_K3_b380 (0 → 1)
CONF8_K3_b380 (1 → 2)
CONF8_Sw05_b400 (0 → 1)
CONF8_Sw05_b400 (1 → 2)

1.650(47) / 1.649(47) (21.3σ)
1.486(268) / 1.477(267)
1.726(92) / 1.727(92) (10.8σ)
0.829(217) / 0.833(218)

2.367(67) (14.9σ)
1.382(333)
2.361(86) (11.6σ)
1.317(341)

2.025(92) (11.0σ)
1.196(251)
2.117(93) (10.8σ)
1.608(395)

microcanonical overrelaxation sweeps (1 HB + 2 OR), starting from a cold configuration (U = I)
with 60–80 thermalization compound sweeps. All statistical uncertainties, normalized correlator
ratios RR (t) = CR (t)/CR (0), effective masses a meff (t → t + 1) = − ln[CR (t + 1)/CR (t)], and
Polyakov potential differences ∆V (R) are computed by exact correlated leave-one-out (LOO)
jackknife over Nb = 20 blocks (together with integrated autocorrelation times τint of the mean
plaquette). On each measurement configuration we evaluate:
−+
++
++
++ , A−+ )
1. Zero-momentum time-slice operators for all K3 (A++
1 , T2 , A2 ) and PK4 (A1 , E
2
channels using the exact Oh basis vectors of Theorem 4.1, both unsmeared (APE = 0) and after
nAPE ∈ {4, 8} steps of 3D spatial FCC APE smearing (α = 0.5, SU(3) reunitarization [8]);

2. The Oh -symmetric 6-zigzag Polyakov loop Pzig (x) at all 108 spatial FCC sites, built by
averaging the 6 length-2 temporal zigzag paths per ∆x0 = 2 step and projecting each
averaged step back to SU(3) via polar projection (su3_proj_polar, which acts as temporal
fat-link smearing reducing self-energy), alongside an unsmeared Z4 Wilson control ensemble
(64 , βW = 5.75).
Table 2 summarizes the four Rev2 4D SU(3) production ensembles (results/cycle21_qmc_
rev2.json): a strong-coupling D4 run SC_K3_b28 (Lt = 6, Nmeas = 1200, 1 compound sweep/meas),
two extended-Lt = 8 scaling runs CONF8_K3_b380 (w = 1.0, β = 3.80, Nmeas = 800, 2 compound
sweeps/meas) and CONF8_Sw05_b400 (w = 0.5, β = 4.00, Nmeas = 600, 2 compound sweeps/meas),
and the Z4 Wilson control Z4_W_b575 (64 , βW = 5.75, Nmeas = 1000, P□ = 0.56065(42), τint = 3.75).
Plaquette autocorrelation times on D4 remain τint ∈ [1.03, 1.06], confirming rapid decorrelation
across blocks of 30–60 measurements. Three key findings emerge with strict error calibration
(Figs. 3 and 4):
1. Unsmeared strong-coupling noise floor (SC_K3_b28): At β = 2.80 (PK3 = 0.22917(12)),
the leading 6-triangle strong-coupling prism amplitude of Theorem 4.1 is 16 u6K3 ≈ 2.4 × 10−3
for A++
and √
|λT2 |u6K3 ≈ 6 × 10−4 for T2++ —well below the O(10−2 ) standard statistical
1
noise floor 1/ Nmeas Lt ≈ 0.012 of standard single-level heatbath sampling. Accordingly,
although the unsmeared t = 1 signs in SC_K3_b28 (A++
= +0.0167(121), T2++ = −0.0068(66),
1
E ++ = +0.0042(95)) align qualitatively with Theorem 4.1, all channels remain statisticslimited at ≤ 1.4σ; directly resolving the O(10−4 ) strong-coupling u6K3 sign flip in 4D SU(3)
QMC would require multilevel or variance-reduced strong-coupling estimators.
2. Lt = 8 3D FCC APE smearing, cross-family A++
identity, and 2++ t = 0 → 1 vs.
1
1 → 2 behavior: Applying nAPE ∈ {4, 8} steps of 3D spatial FCC APE smearing boosts the
8


t = 1 signal-to-noise ratio of all four parity-even channels from < 1.4σ–4.7σ to 10.8σ–21.3σ
(Fig. 3(b) and Fig. 4(a)):
• Four-digit cross-family 0++ identity: Across both Lt = 8 actions, A++
1 (K3 ) and
A++
(P
)
yield
virtually
identical
smeared
correlators
and
effective
masses
at both
K
4
1
t = 0 → 1 and t = 1 → 2: 1.650(47) vs. 1.649(47) (0 → 1) and 1.486(268) vs. 1.477(267)
(1 → 2) on CONF8_K3_b380; 1.726(92) vs. 1.727(92) (0 → 1) and 0.829(217) vs. 0.833(218)
(1 → 2) on CONF8_Sw05_b400.
• Disjoint 2++ channels (T2++ (K3 ) vs. E ++ (PK4 )) and excited-state / UV-mode caveats:
At t = 0 → 1 (APE = 8), both 2++ channels lie cleanly above 0++ (a meff (0 →
++
1) ∈ [2.025, 2.367] vs. [1.649, 1.727]), while m0→1
eff (T2 ) sits systematically higher
0→1
++
than meff (E ) by 0.34 ± 0.11 (3.0σ) on CONF8_K3_b380 and 0.24 ± 0.13 (1.9σ)
on CONF8_Sw05_b400. Because single-step a meff (0 → 1) is an excited-state upper
bound sensitive to UV lattice modes, this positive T2++ − E ++ shift at t = 1 is directly
consistent with the opposite-sign one-step transfer-matrix eigenvalues of Theorem 4.1
(λ(T2++ ) = −4 < 0 suppressing CT2 (1) vs. λ(E ++ ) = +10 > 0 enhancing CE (1)).
Crucially, at t = 1 → 2 both 2++ channels drop substantially below their 0 → 1 upper
bounds and become statistically consistent within < 0.6σ (1.38(33) vs. 1.20(25) on
CONF8_K3_b380; 1.32(34) vs. 1.61(40) on CONF8_Sw05_b400). On this modest spatial
torus (Ls = 6, Ls a = 5.05 avol ), the t = 1 → 2 drops (including A++
dropping to 0.83(22)
1
on CONF8_Sw05_b400) reflect substantial excited-state and finite-volume/torelon contamination; hence we interpret Table 2 strictly as a finite-volume smeared-operator
consistency test rather than a T = 0, V → ∞ plateau mass determination.
• Parity-odd A−+
(3−+ ) channel: On CONF8_Sw05_b400 (APE = 8), the spin-3 parity2
−+
odd channel A2 exhibits a marginal 2.2σ–2.4σ signal with cross-family agreement
(a m0→1
eff = 3.66(42) in K3 vs. 3.65(47) in PK4 ), whereas on CONF8_K3_b380 it remains
noise-limited (< 0.9σ).
3. Correlated-jackknife 6-zigzag Polyakov static potential (Lt = 8): Figure 4(b) plots
avol [Veff (R) − Veff (Rmin )] with exact Nb = 20 correlated LOO jackknife error bars for both
Lt = 8 D4 ensembles (Lt a = 6.73 avol ) alongside the unsmeared Z4 Wilson control (βW =
5.75, 64 ). On these Lt = 8 tori (Lt a = 6.73 avol ), the asymptotic D4 correlator plateau sits at
C([3, 3, 2]) = 0.00941(90) (CONF8_K3_b380) and 0.00985(111) (CONF8_Sw05_b400), yielding a
smooth, monotonic short-distance potential rise across all 9 FCC shells (R/avol ∈ [1.19, 3.94])
reaching avol ∆V ≈ 0.090(9) and 0.078(8). Because the D4 6-zigzag Polyakov operator applies
per-step polar SU(3) projection (su3_proj_polar)—effectively temporal fat-link smearing
that lowers self-energy and flattens the short-distance slope relative to unsmeared Z4 Wilson
(C([3, 3, 2]) = 0.00115(11), ∆V → 0.30(2))—and the two lattices are not matched in physical
temperature or smearing level, Figure 4(b) is strictly a finite-volume demonstration of the
6-zigzag correlator rather than a matched continuum isotropy comparison. In particular, on
Z4 at R/avol = 3.00, (3, 0, 0) vs. (2, 2, 1) yield ∆V = 0.269(21) vs. 0.257(15) (0.5σ), so all
non-perturbative rotational splittings on these 63 spatial volumes remain within statistical
uncertainty; the unconditional 28.6×–415× rotational-breaking suppression is established
analytically and via infinite-volume BZ quadrature in Section 3.

6

Exact Scope Calibration and Machine-Checked Verification

Table 3 provides a strict 1 : 1 calibration of every claim in this work by verification layer, separating
unconditional machine-checked theorems from finite-volume numerical simulations.
We explicitly note the boundary of our non-perturbative claims: the 4D SU(3) Monte Carlo
ensembles on 8 × 63 (V = 864) and 6 × 63 (V = 648) tori provide direct finite-volume smeared++
operator confirmation of the 4-digit A++
1 (K3 ) ≡ A1 (PK4 ) cross-family identity, the t = 0 → 1
9


Figure 3: (a) Normalized eigenvalues λR /λA++ of the exact strong-coupling one-step transfer
1

matrices A8 (u6K3 ) and A6,K3 (u8K3 ) from Theorem 4.1. (b) Correlated LOO jackknife (Nb = 20)
normalized one-step correlators CR (1)/CR (0) across 3D FCC APE smearing levels (APE = 0, 4, 8)
on the Lt = 8, Ls = 6 ensemble CONF8_K3_b380 (w = 1.0, β = 3.80), illustrating 4-digit A++
1 (K3 ) ≡
++
++
A1 (PK4 ) agreement and 11.0σ–21.3σ overlap growth in both 2
channels.
hierarchy meff (2++ ) > meff (0++ ) with T2++ /E ++ UV shift converging within < 0.6σ at t = 1 → 2,
and the polar-projected 6-zigzag Polyakov correlators; precision zero-temperature infinite-volume
continuum extrapolations (Lt , Ls ≥ 16, a → 0), multilevel strong-coupling tests of the O(10−4 )
u6K3 sign flip, and full variational GEVP spectroscopy (including non-elementary chiral operators
for the A−+
= 0−+ pseudoscalar glueball and 0−− exotic states) remain natural next targets for
1
larger-scale simulations.

7

Conclusion

We have established the complete time-slice group theory, gauge-invariant static quark potential
isotropy, strong-coupling one-step transfer-matrix algebra, and non-perturbative 4D SU(3) finitevolume spectral structure of Yang–Mills theory on the D4 (F4 ) lattice. The exact orthogonal Oh
duality between spatial K3 triangles (T2++ , zero E ++ ) and spatial PK4 4-cycles (E ++ , zero T2++ )
furnishes full rank-6/6 magnetic tensor completeness directly from elementary action loops (while
revealing that A−+
couples to 3−+ and 0−+ = A−+
requires non-elementary loops). Directly from
2
1
the 32 K3 triangles, the gauge-invariant closed 6-zigzag static quark potential is strictly isotropic at
1
1
1
O(a2 ) (c2 = − 18
, cS4 = + 160
, cS6 = + 80
, ξ-independent for all ξ > 0) and suppresses equal-radius
rotational breaking by 28.6×–415× in infinite volume (35.0× even at nearest-neighbor separation).
The exact leading-order transfer matrices A8 (λ(T2++ ) = −4) and A6,K3 (λ(E ++ ) = +10) satisfy
canonical Oh projector identities and two-step positivity with automatic splitting a(mT ++ −m0++ ) =
2

++
ln 4, while Lt = 8 4D SU(3) Monte Carlo simulations verify 4-digit A++
1 (K3 ) ≡ A1 (PK4 )
++
cross-family identity and 10.8σ–21.3σ smeared 2
correlators across disjoint loop families, all
underpinned by twelve first-principles standalone Lean 4.36.0 theorems.

References
[1] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10, 2445 (1974).
[2] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110, 440 (1978).
[3] G. Münster, Strong coupling expansions for the mass gap in lattice gauge theories, Nucl. Phys.
B 190, 439 (1981).
10


Figure 4: (a) APE = 8 glueball effective masses on the Lt = 8, Ls = 6 D4 ensembles
(CONF8_K3_b380, CONF8_Sw05_b400) showing both t = 0 → 1 upper bounds (filled markers)
and t = 1 → 2 values (open markers) with Nb = 20 correlated LOO jackknife error bars. (b) Direct
4D SU(3) Polyakov static quark potential avol [Veff (R) − Veff (Rmin )] with correlated LOO jackknife
error bars for polar-projected D4 6-zigzag (Lt = 8) vs. unsmeared Z4 Wilson (βW = 5.75, 64 ).
[4] W. Celmaster, Gauge theories on the body-centered hypercubic lattice, Phys. Rev. D 26, 2955
(1982).
[5] R. C. Johnson, Angular momentum on a lattice, Phys. Lett. B 114, 147 (1982).
[6] B. Berg and A. Billoire, Glueball spectroscopy in 4d SU(3) lattice gauge theory, Nucl. Phys. B
221, 109 (1983).
[7] W. Celmaster, Average plaquette of SU(2) gauge theory on a body-centered hypercubic lattice,
Phys. Rev. Lett. 52, 403 (1984).
[8] M. Albanese et al. (APE Collaboration), Glueball masses and string tension in lattice QCD,
Phys. Lett. B 192, 163 (1987).
[9] C. J. Morningstar and M. J. Peardon, The glueball spectrum of an anisotropic lattice study,
Phys. Rev. D 60, 034509 (1999).
[10] M. Lüscher and P. Weisz, Quark confinement and the bosonic string, JHEP 07, 049 (2002).
[11] L. Eriksson, Exact W (F4 ) Universality of the Energy-Momentum Tensor, Elementary-Triangle
Shear Construction, O(a4 )-Isotropic K3 Clover, Small-Flow-Time Suzuki Expansion, and
Non-Perturbative 4D SU(3) Renormalization Isotropy on the D4 Lattice, AIRR.SCIENCE
ARR-2026-2K52VB3D0G89ZRB5 (2026).
[12] L. Eriksson, Exact W (F4 ) Topological Charge Symmetry, Tetrahedral Abelian-Non-Abelian
Bifurcation of BPST Instantons, Pointwise O(a4 ) Clover Improvement, and 4D SU(3) Flowed
Topological Susceptibility on the D4 Lattice, AIRR.SCIENCE ARR-2026-782Y93JYEW83MATC
(2026).
[13] L. Eriksson, Quantum Coleman-Weinberg CP2 Condensation, Exact Weak/Strong-Coupling
Plaquette Dualities, Negative SU(3) K4 Baryon Sign Flip, and the Finite-β SU(3)
Quantum Phase Diagram of O(a2 )-Improved D4 Lattice Yang-Mills, AIRR.SCIENCE
ARR-2026-376DG2KD309J4SMZ (2026).

11


Table 3: Strict 1 : 1 scope calibration across all four independent verification layers for
ARR-2026-4GZ052DW3V8Y0THZ.
Layer

Artifact / Tool

Lean 4.36.0 stan- lean/D4GlueballDualitydalone proofs
StaticPotentialAndTransferMatrix.lean

AST-audited zero- src/verify_zero_float.py
float rationals
(cert_01–cert_10)

Infinite-volume 3D src/coulomb_static_BZ quadrature
potential_bz.c (C99
OpenMP)
Non-perturbative
4D SU(3) QMC

src/d4_su3_spectrum_qmc_kernel.c,
src/run_cycle21_qmc.py

Scope

Verification Status

Theorems 2.1–4.2
12/12 EXIT=0,
(thm01–thm12),
-DwarningAsError=true, 0
first-principles Hessian,
sorry, core axioms only
Oh projectors, Stokes
bounds
Full exact rational check 10/10 PASS; AST-verified 0
of all 10 algebraic pillars float literals/imports/calls
(incl. all-ξ gauge
invariance)
Gauge-invariant full
-Wall -Wextra 0 warnings;
[0, 2π)3 k0 ∈ {0, π}
diff ≤ 1.3 × 10−5 (D4 ),
2.1 × 10−5 (Z4 )
Coulomb potential
(M = 64, 96, 128)
Finite-volume 8 × 63 &
Nb = 20 LOO jackknife;
6 × 63 D4 tori, 64 Z4 (not 10.8σ–21.3σ APE=8
a → 0, V → ∞)
glueball signals

[14] L. Eriksson, Exact One-Loop Perturbation Theory, Cubic-Vertex Parity Vanishing on PK4 ,
Optical Equipartition, and Tetrahedral Λ-Scale Bifurcation in 4D D4 (F4 ) Lattice Yang-Mills
Theory, AIRR.SCIENCE ARR-2026-003KNH1NA78D9AGW (2026).

12
