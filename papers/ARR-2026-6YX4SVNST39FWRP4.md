# Physical SU(3) Multi-Block (B_2, B_4, B_16) Heat-Bath Stein Certification on Four-Dimensional D_4: Exact Multi-Link L^2 Gradient Intertwining, Self-Contained Weingarten and Witten-Laplacian Envelopes, D_4 Reflection Positivity, and Infinite-Volume Mass Gaps Beyond the Single-Link Ceiling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6YX4SVNST39FWRP4/](https://airr.science/papers/ARR-2026-6YX4SVNST39FWRP4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6YX4SVNST39FWRP4/ARR-2026-6YX4SVNST39FWRP4-v2.pdf](https://airr.science/papers/ARR-2026-6YX4SVNST39FWRP4/ARR-2026-6YX4SVNST39FWRP4-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6YX4SVNST39FWRP4` (`v2`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Yang-Mills mass gap, SU(3) lattice gauge theory, 4D D_4 lattice, B_16 heat-bath Stein, character hypercontractivity, integrated-Stein operator norm, linear-leading subtraction, zero-float interval arithmetic
- **AIRR-RATING-1.4 Screening:** 6.05/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266yx4svnst39fwrp4.v2](https://n2t.net/ark:/77985/a1arr20266yx4svnst39fwrp4.v2)

## How to Cite

> Lluis Eriksson (2026). Physical SU(3) Multi-Block (B_2, B_4, B_16) Heat-Bath Stein Certification on Four-Dimensional D_4: Exact Multi-Link L^2 Gradient Intertwining, Self-Contained Weingarten and Witten-Laplacian Envelopes, D_4 Reflection Positivity, and Infinite-Volume Mass Gaps Beyond the Single-Link Ceiling. AIRR.SCIENCE, ARR-2026-6YX4SVNST39FWRP4 (v2). https://airr.science/papers/ARR-2026-6YX4SVNST39FWRP4/

```bibtex
@article{arr_2026_6yx4svnst39fwrp4,
  author  = {Lluis Eriksson},
  title   = {{Physical SU(3) Multi-Block (B_2, B_4, B_16) Heat-Bath Stein Certification on Four-Dimensional D_4: Exact Multi-Link L^2 Gradient Intertwining, Self-Contained Weingarten and Witten-Laplacian Envelopes, D_4 Reflection Positivity, and Infinite-Volume Mass Gaps Beyond the Single-Link Ceiling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6YX4SVNST39FWRP4 (v2)},
  url     = {https://airr.science/papers/ARR-2026-6YX4SVNST39FWRP4/},
}
```

## Abstract

Upgrades ARR-2026-6YX4SVNST39FWRP4 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/SU3MultiBlockD4V2.lean, 56/56 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_su3_multiblock_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-6YX4SVNST39FWRP4 v2 · arr:version:a651835f-8e80-421d-9d0e-5451291e3cd1

Physical SU(3) Multi-Block (B2, B4, B16) Heat-Bath Stein
Certification on Four-Dimensional D4: Exact Multi-Link
L2 Gradient Intertwining, Self-Contained Weingarten
and Witten–Laplacian Envelopes, D4 Reflection
Positivity, and Infinite-Volume Mass Gaps Beyond the
Single-Link Ceiling
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

18 December 2026

Abstract
We establish self-contained, zero-seed, infinite-volume mass-gap and Gibbs-uniqueness certificates for four-dimensional D4 lattice Yang–Mills theory with physical Quantum Chromodynamics
gauge group SU(3) under both the Wilson plaquette action and the Menotti–Onofri heat-kernel
action, pushing rigorously past the single-link Dobrushin–Stein ceiling in both models simultaneously at fixed unit lattice spacing (a = 1; the continuum scaling limit remains open). After exact
Color-0 link decimation on 4D D4 , we construct the infinite-volume periodic nested link-block
tiling tower B2 ⊂ B4 ⊂ B16 explicitly via the index-2 sublattice D4even = {x ∈ D4 : x0 + x1 ≡ 0
(mod 2)} and prove exact per-link incidence conservation across all three block scales.
To close all analytic gaps identified in version 1, we establish four completely selfcontained pillars: (i) exact positive-character L = 2/L ≥ 3 split hypercontractivity on SU(3)
(∥χ8 ∥4 = 81/4 , ∥χ6 ∥4 = 31/4 ), sharp N = 3 Weingarten fourth-moment constants (C4,4 = 3,
∥XδF ∥4 = 3cF (5/4)1/4 , ∥δF ∥6√= 3cF 1301/6 ), and a five-line integrated-Stein operator-norm
bound ∥Eµa [ua ]∥op ≤ min(1, 4 3 σsame ); (ii) an exact Poisson-series multi-link L2 (µ) gradientintertwining inequality for arbitrary smooth multi-link observables F ∈ C ∞ (SU(3)E ), constructing
e (k) with exact transpose indexing
an explicit symmetrized nonnegative Stein-majorant matrix Γ
(k) ⊤
e
(Γ ) and uniform row/column sums αBk , which directly yields the block spectral gap
k
k
λB
≥ λ1,1 (1 − αint,k ), the global Poincaré gap λP ≥ λB
1
1 (1 − αBk ), infinite-volume Gibbs
uniqueness via path-integrated multi-link boundary gradients (bypassing marginal vs. joint block
W1 gaps), and exponential decay of connected correlations; (iii) a complete self-contained proof
of Osterwalder–Seiler reflection positivity of the triangular-plaquette D4 action across every
integer coordinate hyperplane xµ = k ∈ Z (via zero-crossing of all D4 triangles and the exact
(4, 2, 2) in-plane star kernel), its exact preservation under Color-0 decimation, positivity and
self-adjointness of the two-step transfer operator T2 = S(2,0,0,0) = e−2H ≥ 0, and 4-axis isotropy
via the Color-0-preserving Weyl subgroup G0 ≤ W (D4 ) yielding spec(Hµ ) ⊆ {0} ∪ [miso , ∞)
identically for all µ ∈ {0, 1, 2, 3}; and (iv) full self-contained proofs of every two-Weingarten,
Gram-matrix, baryon cross-product, corrected Witten ground-state conjugation, two-block
Courant–Fischer, and second-order quotient-tilt envelope in Appendix A.
A pure Python standard-library verifier (src/verify_su3_multiblock_v2.py, outwardrounded pure-integer rational intervals at scale 1036 , zero third-party imports, machine-enforced
AST_AUDIT = (0, 0, 0)) re-certifies all 24 table rows, widening the contraction margins at v1’s
frontiers (β = 1081/2500, t = 13363/10000) by > 33× and > 34×, and certifying new B16
frontiers simultaneously beating 1-link, B2 , B4 , and naive B16 at β = 1733/4000 = 0.43325
(αB16 ≤ 0.998394, λP ≥ 0.002049, miso ≥ 0.000803) for SU(3) Wilson and at t = 13353/10000 =
1.33530 (γ ≥ 1.2318 γDK , αB16 ≤ 0.997546, λP ≥ 0.003557, miso ≥ 0.001228) for SU(3) heatkernel. All 56 algebraic, combinatorial, and cleared-integer theorems are formalized in pure

1


Init-only Lean 4.36.0 (0 sorryAx, 0 Classical.choice, 0 ofReduceBool) and cross-checked
by 72 adversarial pytest checks.

Contents
1 Introduction, Main Results, and Version 2 Revision Notice

2

2 Metric Normalization, Color-0 Decimation, and SU(3) Harmonic Analysis
2.1 Hilbert–Schmidt metric and SU(3) conventions . . . . . . . . . . . . . . . . . . . . .
2.2 4D D4 lattice, Color-0 decimation, and plaquette kernels . . . . . . . . . . . . . . . .
2.3 Positive-character L = 2/L ≥ 3 split hypercontractivity on SU(3) . . . . . . . . . . .
2.4 Five-line integrated-Stein operator-norm bound on SU(3) . . . . . . . . . . . . . . .

4
4
4
5
5

3 Linear-Leading Subtraction and Exact Multi-Link L2 (µ) Gradient Intertwining
3.1 Linear-leading subtraction (Ac 7→ Ac − 1) and quotient-tilt bound . . . . . . . . . . .
3.2 Exact Poisson-series multi-link L2 (µ) gradient intertwining . . . . . . . . . . . . . .

6
6
7

4 Nested D4 Multi-Block Hierarchy (B2 ⊂ B4 ⊂ B16 ) and Amplification Law

10

5 Global Spectral Gap, Gibbs Uniqueness, D4 Reflection Positivity, and Isotropic
Mass Gap
11
6 Pure-Stdlib Zero-Float Certification Results and Trust Boundary
6.1 Lean 4.36.0 Trust Boundary, Cryptographic Certificates, and Limitations . . . . . .

15
15

A Self-Contained Proofs of All SU(3) Harmonic, Weingarten, Witten–Laplacian, and
Tilt Envelopes
19
A.1 Representation bounds, exact fundamental moments, and Schur r = 3 couplings . . . 19
DT,(4)
A.2 Gram-matrix proofs of Zbg
, B1+3 , B4,DT , and y4,DT . . . . . . . . . . . . . . . . 20
A.3 Corrected Witten conjugation, two-block Courant–Fischer gap, and quotient tilt . . 21
A.4 Two-Weingarten Mop , N -ality, baryon cross-product, and full (r, s) multi-index tables 22

1

Introduction, Main Results, and Version 2 Revision Notice

Constructive control of four-dimensional non-Abelian lattice Yang–Mills theory [11, 10] at strong
and intermediate couplings provides a rigorous non-perturbative baseline for infinite-volume Gibbs
uniqueness, Poincaré spectral gaps, Osterwalder–Seiler reflection positivity, and exponential decay
of gauge-invariant correlations. While the four-dimensional continuum scaling limit (β → ∞,
t → 0 at vanishing lattice spacing a → 0) remains open, pushing rigorous infinite-volume mass-gap
certificates for the physical Quantum Chromodynamics gauge group SU(3) beyond the single-link
Dobrushin–Stein barrier at fixed unit lattice spacing (a = 1) requires genuine multi-link block
contraction.
Multi-link heat-bath Stein block contraction on the four-dimensional root lattice D4 has been
explored for SU(2) ∼
= S 3 [7], while single-link character-splitting bounds have certified SU(N )
heat-kernel measures above the Douglas–Kazakov coupling γDK = 1/π 2 [6, 8]. Extending multiblock (B2 , B4 , B16 ) heat-bath Stein certification to physical SU(3) faces three concrete structural
obstructions absent on S 3 :
1. SU(3) is an 8-dimensional non-symmetric compact Lie group with complex fundamental representation 3 ∼
̸ 3̄, nontrivial r = 3 baryon invariants (det U = 1), and L = 2 remainder characters
=
(8, 6, 6̄) whose Lq norms cannot be reduced to univariate Gegenbauer integrals.

2


2. Neither the S 3 Picone–Barta Sturm–Liouville spectral-gap bound nor S 3 Bessel variance identities
apply on SU(3); controlling bilinear staple covariances requires combining a two-block Courant–
Fischer Witten–Laplacian gap with an explicit operator-norm bound on single-link conditional
expectations ∥Eµa [ua ]∥op .
3. Above the single-link ceiling (α1-link ≥ 1), larger link blocks suffer a strictly larger internal
Gauss–Seidel amplification factor (1 − αint,k )−1 . By Theorem 4.2, naive block updates satisfy
naive > αnaive > αnaive > α
αB
1-link ≥ 1; breaking the single-link ceiling with B16 is algebraically
B4
B2
16
impossible without star-level linear-leading cancellation on (4, 2)-stars.

Version 2 Revision and Erratum Notice
This version 2 (arr:version:a651835f-8e80-421d-9d0e-5451291e3cd1) supersedes version 1
(arr:version:877493dc-7798-494b-bbd7-7c7e092f8cb9) and resolves every material objection
and minor slip identified during post-v1 cross-provider blind peer review:
R1. Multi-link L2 (µ) gradient intertwining, joint boundary coupling, and exact transpose
indexing: Version 1 built its block matrix Γ(k) from single-link 1-Lipschitz marginals fi (ui ) and
(k)
(k)
asserted an L2 (µ) Grönwall inequality with a transposed entry Γi,y instead of Γy,i . Version 2
replaces this entirely by a direct Poisson-series proof on C 1 (SU(3)B ) for arbitrary smooth
multi-link observables F ∈ C ∞ (SU(3)E ) (Lemmas 3.2–3.3 and Theorems 4.3–5.1). The explicit
e (k) yields the exact L2 (µ) intertwining inequality with
symmetrized Stein-majorant matrix Γ
⊤
(k)
e ) , proves global Poincaré contraction via Schur’s test without unproved L2
transpose (Γ
commutators, and proves infinite-volume Gibbs uniqueness directly by integrating multi-link
boundary gradients along geodesics (eliminating any marginal vs. joint block W1 gap).
R2. Self-contained Appendix A, Witten sign correction, and Theorem 2.1(b) nonnegativity: Version 1 misprinted the Witten ground-state conjugation as −∆HS + 12 ∆HS Ha + 14 ∥∇HS Ha ∥2
(wrong sign on 12 ∆HS Ha and omitted drift term) and stated Appendix A envelopes without proofs. Version 2 writes the exact conjugation e−Ha /2 (−∆HS + ∇HS Ha · ∇HS )eHa /2 =
−∆HS − 12 ∆HS Ha + 14 ∥∇HS Ha ∥2 , explicitly proving that subtracting V1 = − 12 λfree
1 xF leaves the
1 free 2
nonnegative excess + 2 λ1 xF /ρs ≥ 0. Version 2 proves nonnegativity cR ≥ 0 of every character
coefficient for both actions in Theorem 2.1(b) and provides complete self-contained proofs of
every envelope in Appendix A (eliminating reliance on unrefereed preprints [8, 7] for any lemma
or bound).
R3. Complete proof of D4 Osterwalder–Seiler reflection positivity, Color-0 preservation,
and W (D4 ) isotropy: Section 5 proves zero-crossing of all D4 edges and triangles across
xµ = k ∈ Z, reflection positivity before decimation, exact preservation under Color-0 decimation
(both via the exact marginal identity and the (4, 2, 2) in-plane star kernel), positivity and selfadjointness of the two-step transfer operator T2 = S(2,0,0,0) = e−2H ≥ 0 via S(−2,0,0,0) ◦ θ1 = θ0 ,
and exact 4-axis isotropy under the Color-0-preserving subgroup G0 ≤ W (D4 ).
R4. Sharp N = 3 Weingarten constants, pure-stdlib exact rational intervals, and 56theorem Lean 4.36.0 audit: Replacing loose N -general constants by sharp N = 3 identities
proved in Appendix A (C4,4 = 3 vs. 27/8, ∥XδF ∥4 = 3cF (5/4)1/4 , ∥δF ∥6 = 3cF 1301/6 , dR ≤
(1 + L/2)3 , C2 ≤ 23 L2 + 2L, and exact Wilson (1 − rinv )xF splitting) widens the contraction
margins at v1’s frontiers by > 33× (Wilson) and > 34× (heat-kernel) and advances both
certified frontiers to β = 1733/4000 and t = 13353/10000. The certifier is rewritten in pure
Python standard library with outward-rounded integer intervals at scale 1036 (AST_AUDIT =
(0, 0, 0), zero third-party dependencies), accompanied by 56 publicly audited pure Init-only
Lean 4.36.0 theorems and 72 adversarial pytest checks.

3


2

Metric Normalization, Color-0 Decimation, and SU(3) Harmonic
Analysis

2.1

Hilbert–Schmidt metric and SU(3) conventions

Equip the Lie algebra su(3) = {X ∈ C3×3 : X † = −X, Tr X = 0} (dimR su(3) = 8) with the
bi-invariant Hilbert–Schmidt inner product
gHS (X, Y ) := Tr(X † Y ),

∥X∥HS :=

q

Tr(X † X).

(1)

For any gHS -orthonormal basis {Tk }8k=1 of su(3), Ad-invariance and Tr(Tk2 ) = −1 give 8k=1 Tk2 =
d
− 83 I3 . Writing Xf (u) := ds
f (uesX ) for left-invariant directional derivatives, the Laplace–
P

P s=0

Beltrami operator ∆HS = 8k=1 Tk2 acts on irreducible characters χR indexed by Dynkin labels
(a1 , a2 ) ∈ Z2≥0 (partition coordinates (p0 , p1 , p2 ) = (a1 + a2 , a2 , 0), level L := a1 + a2 ) via
−∆HS χR = C2 (R)χR ,

2
C2 (a1 , a2 ) = (a21 + a1 a2 + a22 ) + 2(a1 + a2 ),
3

(2)

equivalently C2 (a1 , a2 ) = p0 (p0 + 2) + p21 − 13 (p0 + p1 )2 , with Weyl dimension dR = 12 (a1 + 1)(a2 +
1)(a1 + a2 + 2). In particular,
8
λfree
= C2 (3) = C2 (3̄) = ,
1
3

λfree
= C2 (8) = 6,
2

C2 (6) = C2 (6̄) =

Every unit tangent X ∈ su(3) (∥X∥HS = 1) has eigenvalues iθ1 , iθ2 , iθ3 satisfying
p
P
P3
P
2
2/3 and 3j=1 θj4 = 12 ( 3j=1 θj2 )2 = 12 .
j=1 θj = 1, whence ∥X∥op = maxj |θj | ≤

2.2

20
.
3

(3)

j=1 θj = 0 and

P3

4D D4 lattice, Color-0 decimation, and plaquette kernels

4
The four-dimensional root lattice D4 = {x
√ ∈ Z : x0 + x1 + x2 + x3 ≡ 0 (mod 2)} has 24 nearestneighbor root vectors of Euclidean length 2, whose 12 positive roots partition into three orthogonal
4-root color classes:

C0 = {(1, ±1, 0, 0), (0, 0, 1, ±1)},

C1 = {(1, 0, ±1, 0), (0, 1, 0, ±1)},

C2 = {(1, 0, 0, ±1), (0, 1, ±1, 0)}.
Every elementary triangular plaquette △ on D4 contains exactly one edge from each color class
C0 , C1 , C2 . Consequently, no plaquette contains two Color-0 edges, and every Color-0 edge e0 =
(x, y) ∈ I0 belongs to exactly 8 triangles forming an 8-staple star s(e0 ) = {(aj , bj )}8j=1 of 16 distinct
Color-(1, 2) edges with staple holonomies Sj = uaj ubj ∈ SU(3). Given a normalized
class-function
R
plaquette Boltzmann weight K(W ) = 1 + 6cF Re Tr W + δrem (W ) > 0 ( SU(3) K(W ) dW = 1),
Q
integrating out all Color-0 link variables Ue0 from the full D4 gauge measure dνΛ ∝ △ K(U△ ) dU
produces the exact marginal Gibbs measure on the surviving Color-(1, 2) links Λ12 :


dµΛ (u) ∝ exp −

X

 Y

hs (S1 , . . . , S8 )

s∈I0

due ,

hs := − log

e∈Λ12

Z

8
Y

SU(3) j=1

K(U Sj ) dU.

(4)

Every surviving link a ∈ Λ12 belongs to exactly 8 Color-0 stars, giving 8 same-staple neighbor links
and 8 × 14 = 112 distinct-staple neighbor incidences. We treat both standard lattice Yang–Mills
kernels simultaneously:
• Wilson action (β > 0, γ := β/9): K(W ) = Wβ (W ) := ZW (β)−1 exp( β3 Re Tr W ), whose
character integrals are given by the Bars–Green determinant [2, 3]
I(λ; β) :=

Z
SU(3)

β

e 3 Re Tr U χλ (U ) dU =

∞
X
n=−∞

4

det Iλj −j+k+n (β/3).

1≤j,k≤3

(5)


• Menotti–Onofri heat-kernel action (t > 0, γ := 1/(6t)): The normalized kernel is K(W ) =
P
Kt (W ) := R dR e−tC2 (R) χR (W ) [9], summed exactly for Dynkin levels L ≤ Lcut = 10 and
enclosed rigorously for L > 10 via the universal bounds C2 (a1 , a2 ) ≥ 12 L2 + 2L, C2 (a1 , a2 ) ≤
2 2
1
3
3 L + 2L, and dR ≤ (1 + 2 L) proved in Appendix A.1.

2.3

Positive-character L = 2/L ≥ 3 split hypercontractivity on SU(3)

Write the single-plaquette remainder δrem (U ) := K(U ) − 1 − 6cF Re Tr U =
with Parseval L2 norm B0,rem = ∥δrem ∥2 and L∞ bound A0,rem ≥ δrem (I).

R∈{1,3,
/
3̄} dR cR χR (U ),

P

Theorem 2.1 (Positive-Character L = 2/L ≥ 3 Split Hypercontractivity on SU(3)). On SU(3)
equipped with normalized Haar measure:
(a) The adjoint (8) and symmetric-square (6, 6̄) characters satisfy the exact L4 norms
∥χ8 ∥L4 (SU(3)) = 81/4 ,

∥χ6 ∥L4 (SU(3)) = ∥χ6̄ ∥L4 (SU(3)) = 31/4 .

(6)

(b) For both the Wilson kernel Wβ (β > 0) and the heat-kernel Kt (t > 0), every character
coefficient satisfies cR ≥ 0 unconditionally. Consequently, for any enclosure A0,rem ≥ δrem (I),
the level-L ≥ 3 remainder δ≥3 := δrem − 8c8 χ8 − 6c6 (χ6 + χ6̄q
) satisfies ∥δ≥3 ∥∞ = δ≥3 (I) ≤
2
− 64c28 − 72c26 ),
A0,≥3 := max(0, A0,rem − 64c8 − 72c6 ) and ∥δ≥3 ∥2 ≤ B0,≥3 := max(0, B0,rem
and for every real q ≥ 4,
2/q

1−2/q

∥δrem ∥Lq (SU(3)) ≤ (8 · 81/4 c8 )4/q (64c8 )1−4/q + 2 (6 · 31/4 c6 )4/q (36c6 )1−4/q + B0,≥3 A0,≥3 . (7)
(c) For Wilson, ∥K∥Lq = (ZW (qβ)/ZW (β)q )1/q is exact via (5). For heat-kernel, (7) combines
via minimum with L2 –L∞ interpolation and Bakry–Émery hypercontractivity ∥et∆HS f ∥q ≤
∥e(t−sq )∆HS f ∥2 at sq = 31 log(q − 1) (using RicHS (SU(3)) = 32 gHS [1]).
Proof. (a) By Schur orthogonality, SU(3) |χR |4 dU = λ m(R⊗R̄ → λ)2 . The Littlewood–Richardson
decompositions 8 ⊗ 8 = R1 ⊕ 8 ⊕ 8 ⊕ 10 ⊕ 10 ⊕ 27 (1 + 8 + 8 + 10 + 10 +R27 = 64) and 6 ⊗ 6̄ = 1 ⊕ 8 ⊕ 27
(1 + 8 + 27 = 36) yield |χ8 |4 dU = 12 + 22 + 12 + 12 + 12 = 8 and |χ6 |4 dU = 12 + 12 + 12 = 3.
(b) For heat-kernel (t > 0), cR = e−tC2 (R) > 0 for every irrep R directly by definition. For
β
P
(β/6)m
m
Wilson (β > 0), expand e 3 Re Tr U = ∞
m=0
m! (χ3 (U ) + χ3̄ (U )) ; because every tensor power
P
(χ3 + χ3̄ )m = R nm,R χR has nonnegative integer Littlewood–Richardson multiplicities nm,R ∈ Z≥0 ,
P
(β/6)m
integrating against χR gives dR cR (β) = ZW (β)−1 ∞
m=0
m! nm,R ≥ 0 for every irrep R. Since
|χR (U )| ≤ dR = χR (I) on SU(3), nonnegativity of all coefficients implies ∥δ≥3 ∥∞ = δ≥3 (I) =
2
2
δrem (I)−64c8 −72c6 ≤ A0,≥3 , while Parseval orthogonality gives ∥δ≥3 ∥22 = B0,rem
−64c28 −72c26 ≤ B0,≥3
.
p
4
∞
2
∞
Applying the triangle
inequality and L log-convexity (L –L on 8, 6, 6̄ and L –L on δ≥3 ) yields (7).
R
(c) For Wilson, Wβ (U )q dU = ZW (qβ)/ZW (β)q is immediate. For heat-kernel, the bi-invariant
Ricci curvature of SU(N ) in gHS is N2 gHS , giving ρLS = 32 for N = 3 and hypercontractive time shift
sq = 2ρ1LS log(q − 1) = 13 log(q − 1) [1].
R

2.4

P

Five-line integrated-Stein operator-norm bound on SU(3)

Define the conditional operator norm µop and uniform same-staple derivative sensitivity σsame by
µop := sup Eµa (·|η) [ua ] op ,
η

σsame :=

sup

s∋a, η, ∥X∥HS =1

∥Xa hs ∥L2 (µa ) .

Theorem 2.2 (Integrated-Stein Operator-Norm Bound on SU(3)). For any single-link conditional
P
law µa (du) ∝ exp(− s∋a hs (u)) du of (4) on SU(3) with 8 incident stars,
√

∥Eµa [ua ]∥op ≤ min 1, 4 3 σsame .
(8)

5


Proof. Fix unit vectors v, w ∈ C3 and set f (u) := Re⟨v, uw⟩, z(u) := ⟨v, uw⟩ = f (u) + iy(u) (|z| ≤ 1).
For any T ∈ su(3), T f (u) = Re Tr(T M ) where M := wv † u has rank 1, ∥M ∥HS = 1, Tr M = z, and
Tr(M 2 ) = z 2 . Thus ∥∇HS f (u)∥2 = ∥Πsu(3) (M )∥2HS for Πsu(3) (M ) = 12 (M − M † ) − 16 Tr(M − M † )I3 ,
giving
∥∇HS f (u)∥2 =

 4y 2
1
1 1
1
1 1
2
2∥M ∥2HS − 2 Re(z 2 ) −
= − f (u)2 + y(u)2 ≤ + =
4
12
2 2
6
2 6
3

pointwise for all u ∈ SU(3). Since −∆HS f = 38 f , Haar integration by parts yields
X


8
Eµa ⟨∇HS f, ∇HS hs ⟩HS .
Eµa [f ] = Eµa [−∆HS f ] = −
3
s∋a

For each of the 8 stars s ∋ a, ∥∇HS hs ∥L2 (µa ) = (

1/2 ≤
2
k=1 ∥Tk hs ∥L2 (µa ) )

√

8 σsame . Cauchy–Schwarz
√
√
and division by 8/3 give |Eµa [Re⟨v, ua w⟩]| ≤ 38 · 8 · 23 · 8 σsame = 4 3 σsame . Taking the supremum
over ∥v∥ = ∥w∥ = 1 and combining with ∥ua ∥op = 1 yields (8).
P8

q

3

Linear-Leading Subtraction and Exact Multi-Link L2 (µ) Gradient
Intertwining

3.1

Linear-leading subtraction (Ac 7→ Ac − 1) and quotient-tilt bound

For a Color-0 star s containing link a in staple S
= ua ub and an external link y in a distinct staple
R1
Q
S2 , write Zs = Zbg (1 + xF + xrem ) with Zbg = SU(3) 8j=2 K(U Sj ) dU and
−1
xF (ua ) = Zbg

−1
xrem (ua ) = Zbg

Z
SU(3)

Z
SU(3)

6cF Re Tr(U S1 )

8
Y

K(U Sj ) dU,

j=2

δrem (U S1 )

8
Y

K(U Sj ) dU.

j=2

√
P
Let M6 = 8j=3 Sj with m6 := ∥M6 ∥HS / 3 ∈ [0, 6] and alignment α := Re Tr(S2† M6 )/(3m6 ) ∈ [−1, 1].
As derived in Appendix A.4, the leading distinct-staple derivative of hs along a unit tangent Xy ∈ su(3)
is the constant-coefficient bilinear staple
√

g1 (S1 ) := −6c2F Re Tr (Sy Xy )† S1 ,
∥g1 ∥L2 (Haar) = 6 c2F ,
(9)
where Sy = S2 is the staple containing y. On a (2, 1)-star (one full internal staple S1 = ua ub ) or
(4, 2)-star (two full internal staples S1 = ua ub , S2in = uc ud ), decompose
Xy hs = g1 (S1 ) + Rs(2,1)

on (2, 1)-stars,

Xy hs = g1 (S1 ) + g1 (S2in ) + Rs(4,2)

on (4, 2)-stars. (10)

Theorem 3.1 (Exact Linear-Leading Subtraction (Ac 7→ Ac − 1) and Quotient-Tilt Bound). On
SU(3), let Mop = Ac I − Bc T6 + 6c2F Dc (M6 ⊗ M6 ) be the real-symmetric two-Weingarten operator
governing the numerator gnum,F /(1 + xF ) of Xy hs (Appendix A.4). Subtracting g1 (S1 ) gives the
exact identity
gnum,F
gnum,F − g1 (S1 ) g1 (S1 ) xF
− g1 (S1 ) =
−
.
(11)
1 + xF
1 + xF
1 + xF
Consequently:
(a) Replacing Ac 7→ Ac − 1 inside Mop strictly captures the leading cancellation in (gnum,F − g1 )/(1 +
xF ) uniformly over (m6 , α) ∈ [0, 6] × [−1, 1].

6


√
(b) Using the sharp N = 3 fundamental fourth-moment constant C4,4 = 3, C4,2 = 3 (Lemma A.1)
and the unconditional pointwise density bound dµa /du ≤ ρ2rem := eH1,∞ +Hrem,osc ,
g1 xF
1 + xF

!

ρrem
≤
min
q
∥g
∥
x
,
C4,2 ∥g1 ∥2 xF,L2 ,
1
2
F
F,∞
1 − xF,∞
L2 (µa )

(12)

where ∥g1 ∥2 := ∥g1 ∥L2 (Haar) and qF is the second-order L = 1 quotient-tilt factor proved in
Appendix A.3.
√ √
(c) Letting σlead := τg1 6 c2F and σR42 be thepresulting uniform L2 (µp
a ) bound on Xy hs − g1 (S1 ),
the Stein sensitivities satisfy clead = σlead / λ1,1 and cR42 = σR42 / λ1,1 , where λ1,1 > 0 is the
audited two-block Courant–Fischer spectral gap of µa on SU(3) (Proposition A.3).
Proof. Identity (11) is algebraic. Because g1 (S1 ) is precisely the unit multiple of I in Ac I of Mop
with zero xrem dependence, subtracting g1 shifts Ac 7→ Ac − 1 without changing Bc , Dc , enorm , or
xrem . For (12), the first branch bounds |xF (u)| ≤ xF,∞ pointwise and applies the L = 1 quotient-tilt
bound ∥g1 /(1 + xF )∥L2 (µa ) ≤ qF ∥g1 ∥2 . The second branch pulls out (1 − xF,∞ )−1 and bounds the
L = 0 ⊕ 2 product g1 xF via dµa /du ≤ ρ2rem , Cauchy–Schwarz, and Lemma A.1:
√
∥g1 xF ∥L2 (µa ) ≤ ρrem ∥g1 xF ∥L2 (Haar) ≤ ρrem ∥g1 ∥4 ∥xF ∥4 ≤ ρrem 3 ∥g1 ∥2 ∥xF ∥2 .

3.2

Exact Poisson-series multi-link L2 (µ) gradient intertwining

We now eliminate all single-link marginal restrictions and unproved L2 commutators from version 1
by establishing the exact gradient-intertwining framework directly on C ∞ (SU(3)V ) for arbitrary
smooth multi-link observables.
Lemma 3.2 (Single-Link L2 Gradient Intertwining and Poisson-Series Block Contraction). Let
B ⊂ Λ12 be any finite link block with conditional Gibbs measure µB , single-link conditional expectations
Pi F := Eµi [F ] (i ∈ B), single-link spectral gap λ1,1 > 0, and symmetric nonnegative internal Stein
matrix C = (cij )i,j∈B defined by cii := 0 and
cij := p

1 X
sup
∥Xj hs ∥L2 (µi (·|η))
λ1,1 s∋i,j η, ∥Xj ∥HS =1

(i ̸= j).

Suppose every row sum of C satisfies j∈B cij ≤ αint < 1. Then for every smooth multi-link
observable F ∈ C ∞ (SU(3)B ):
(a) (Dimension-free single-link intertwining). For every i, j ∈ B with j ̸= i, pointwise in u̸=i ,
P

∥∇j (Pi F )∥HS ≤ Eµi ∥∇j F ∥HS + cij ∥∇i F ∥L2 (µi ) ,


∥∇i (Pi F )∥HS = 0.

(13)

Taking L2 (µB ) norms gives Gj (Pi F ) ≤ (1 − δij )Gj (F ) + cij Gi (F ), where Gr (g) := ∥∇r g∥L2 (µB ) .
(b) (Exact Poisson-series semigroup decay). Let Pt := etLB be the continuous-time single-link
P
Glauber semigroup with generator LB = i∈B (Pi − I). Then for every t ≥ 0, entrywise on B,
⊤

G(Pt F ) ≤ et(C −I) G(F ).

(14)

(c) (Block Poincaré gap and multi-link Poisson-solution gradient bound). The conditional measure
µB satisfies the Hilbert–Schmidt
Poincaré inequality with block gap λB
1 ≥ λ1,1 (1 − αint ), and the
R∞
Poisson solution Ψ := 0 (Pt F − EµB [F ]) dt solving (−LB )Ψ = F − EµB [F ] satisfies, entrywise
for every j ∈ B,
∥∇j Ψ∥L2 (µB ) ≤

(I − C ⊤ )−1 j,i ∥∇i F ∥L2 (µB ) =

X


i∈B

(I − C)−1 i,j ∥∇i F ∥L2 (µB ) .

X


(15)

i∈B

̸ i, differentiating Pi F along any T ∈ su(3) gives Tj (Pi F ) = Eµi [Tj F ] −
Proof. (a) For j =
P
Covµi (F, Tj Hi ), where Hi = s∋i hs . Thus ∇j (Pi F ) = Eµi [∇j F ] + vj (u̸=i ) where vj (u̸=i ) :=
7


− Covµi (F, ∇j Hi ) ∈ su(3) depends only on u̸=i (it is constant with respect to ui ). At each fixed u̸=i ,
choose a unit vector Xj∗ ∈ su(3) aligned with vj (u̸=i ). Because Xj∗ is independent of ui , it passes
√
inside Covµi with no 8 dimension factor:
∥vj (u̸=i )∥HS = ⟨Xj∗ , vj (u̸=i )⟩HS = − Covµi (F, Xj∗ Hi ).
2
By Cauchy–Schwarz and the single-link Poincaré inequality Varµi (F ) ≤ λ−1
1,1 ∥∇i F ∥L2 (µi ) ,

| Covµi (F, Xj∗ Hi )| ≤

∥∇i F ∥L2 (µi ) X
p
∥Xj∗ hs ∥L2 (µi ) ≤ cij ∥∇i F ∥L2 (µi ) .
λ1,1
s∋i,j

The triangle inequality yields (13). Taking L2 (µB ) norms and applying Minkowski’s inequality,
Jensen’s inequality ∥Eµi [∥∇j F ∥]∥L2 (µB ) ≤ Gj (F ), and the tower property EµB [∥∇i F ∥2L2 (µi ) ] =
Gi (F )2 gives Gj (Pi F ) ≤ Gj (F ) + cij Gi (F ).
(i)
(b) Define the nonnegative matrices Mj,r := δjr (1 − δij ) + δri cij so that part (a) reads G(Pi g) ≤
P
M (i) G(g) entrywise for every g ∈ C 1 (SU(3)B ). Summing over i ∈ B gives S := i∈B Pi satisfying
G(Sg) ≤

X

G(Pi g) ≤

i∈B

X


M (i) G(g) = (|B| − 1)I + C ⊤ G(g)


i∈B

entrywise. Because µi has smooth bounded density on compact SU(3)B , S is a bounded linear
P
tn n
operator on the Banach space C 1 (SU(3)B ), so the Poisson series Pt F = e−|B|t ∞
n=0 n! S F converges
absolutely in C 1 (SU(3)B ) and ∇j commutes term-by-term with the sum. Because (|B| − 1)I + C ⊤
has nonnegative entries, induction on n gives G(S n F ) ≤ ((|B| − 1)I + C ⊤ )n G(F ) for every n ≥ 0.
Applying Minkowski’s inequality in L2 (µB ) yields
G(Pt F ) ≤ e

−|B|t

∞ n
X
t
n=0

n!

⊤

n

(|B| − 1)I + C ⊤ G(F ) = et(C −I) G(F ).

(c) Since C is symmetric and nonnegative with row sums ≤ αint , Schur’s test gives ∥C ⊤ ∥2→2 =
⊤
∥C∥2→2 ≤ αint , whence ∥et(C −I) ∥2→2 ≤ e−(1−αint )t and ∥G(Pt F )∥22 ≤ e−2(1−αint )t ∥G(F )∥22 . Since
d
LB is irreducible on compact SU(3)B , limt→∞ VarµB (Pt F ) = 0. Integrating dt
VarµB (Pt F ) =
P
2
1
2
−2 i∈B EµB [Varµi (Pt F )] ≥ − λ1,1 ∥G(Pt F )∥2 over t ∈ [0, ∞) gives VarµB (F ) ≤ λ1,1 (1−α
∥G(F )∥22 ,
int )
proving λB
1 ≥ λ1,1 (1 − αint ). Finally, integrating (14) over t ∈ [0, ∞) via Minkowski’s integral
R
⊤
inequality proves (15) since 0∞ et(C −I) dt = (I − C ⊤ )−1 and C ⊤ = C.
Lemma 3.3 (Multi-Link Bilinear Staple Covariance Bound and Explicit Stein-Majorant Matrix).
Let B ⊂ Λ12 be a finite link block whose symmetric internal Stein matrix C = (cij )i,j∈B has constant
row sum αint < 1, and set clip := 6c2F /λ1,1 and
(B)


γlead := min (1 − αint ) clead + (µop + αint ) clip , 2 clead .

(16)

For any smooth multi-link observable F ∈ C ∞ (SU(3)B ) with Gi (F ) := ∥∇i F ∥L2 (µB ) , any star s with
external link y ∈
/ B and unit tangent Xy ∈ su(3):
(a) (General / remainder covariance). For any smooth function h on SU(3)B depending only on
{uj : j ∈ s ∩ B} with uniform single-link bounds ∥h∥L2 (µj ) ≤ σj ,


CovµB (F, h) ≤

X

i∈B



X 

j∈s∩B

8

(I − C)

−1 
j,i

σj 
Gi (F ).
λ1,1

p

(17)


(b) (Bilinear staple covariance). For any full internal staple (a, b) ⊂ B of s and Φ(ua , ub ) := g1 (ua ub ),
(a,b)
define the symmetrized nonnegative link weights Ki
(i ∈ B) by

(a,b)

Ki

:=



X

1

−1 

c
δ
+
c
µ
(I
−
C)

i,q
op
lead
lip
p,i


2


 (p,q)∈{(a,b),(b,a)}
X

 

cq,j (I − C)−1 j,i

+ clip










clead (I − C)−1

a,i

+

j∈B\{q}
 
(I − C)−1 b,i


(branch 1),

(18)

(branch 2),

according to which branch attains the minimum in (16). Then for every smooth multi-link
F ∈ C ∞ (SU(3)B ),
(B)

CovµB F, g1 (ua ub )


X

≤

(a,b)

Ki

Gi (F ),

X

with exact sum

i∈B

(a,b)

Ki

=

i∈B

Proof. (a) Let Ψ = (−LB )−1 (F − EµB [F ]). By the Dirichlet-form identity for LB =
Cauchy–Schwarz, single-link Poincaré on µj , and (15):
| CovµB (F, h)| =

X

EµB Covµj (Ψ, h) ≤


j∈B

j∈s∩B



≤

X

i∈B

∥∇j Ψ∥L2 (µB )

X

γlead
. (19)
1 − αint
j∈B (Pj − I),

P

∥h − Pj h∥L2 (µB )
p
λ1,1



σj 
p
Gi (F ),
j,i λ
1,1

−1 

(I − C)

X 
j∈s∩B

using ∥h − Pj h∥L2 (µB ) = (EµB [Varµj (h)])1/2 ≤ σj .
(b) Branch 2 of (18) follows directly from part (a) applied to Φ = g1 (ua ub ) (which depends only
P
P
(a,b)
on j ∈ {a, b} with σa = σb = σlead ), and i∈B [(I − C)−1 ]j,i = (1 − αint )−1 gives i∈B Ki
=
2clead /(1 − αint ).
For branch 1, fix either ordering (p, q) ∈ {(a, b), (b, a)} and apply the law of total covariance at
link q:


CovµB (F, Φ) = EµB Covµq (F, Φ) + CovµB (Pq F, Pq Φ).
By single-link Poincaré on µq and ∥Φ∥L2 (µq ) ≤ σlead , the first term is bounded by clead Gq (F ). For
the second term, apply part (a) to Pq F and Pq Φ. By Lemma 3.2(a), Gq (Pq F ) = 0 and Gr (Pq F ) ≤
Gr (F ) + cq,r Gq (F ) for r ̸= q; in vector form this reads G(Pq F ) ≤ G(F ) − (I − C ⊤ )(Gq (F )eq )
entrywise. Multiplying by the nonnegative matrix (I − C)−1 = (I − C ⊤ )−1 gives
(I − C)−1 G(Pq F ) j ≤ (I − C)−1 G(F ) j − δj,q Gq (F ) ≤


(I − C)−1 j,i Gi (F )

X


(j ∈ B \ {q}).

i∈B

Next we bound ∥Pq Φ − Pj (Pq Φ)∥L2 (µB ) / λ1,1 purely via single-link Poincaré (requiring zero W1
duality). For fixed up , Tq Φ(up , uq ) = −6c2F Re Tr(T M ) with ∥M ∥HS = ∥(Sy Xy )† up uq ∥HS = 1, so
∥∇q Φ∥∞ ≤ 6c2F pointwise. At j = q, Pq Φ − Pq (Pq Φ) ≡ 0.
• For j ∈ B \ {p, q} and any unit Xj ∈ su(3), differentiating Pq Φ yields |Xj (Pq Φ)| =
−1/2
| Covµq (Φ, Xj Hq )| ≤ λ1,1 ∥∇q Φ∥L2 (µq ) ∥Xj Hq ∥L2 (µq ) ≤ 6c2F cq,j pointwise. Because Pq Φ is
a scalar function, ∥∇j (Pq Φ)∥∞ = sup∥Xj ∥=1 |Xj (Pq Φ)| ≤ 6c2F cq,j , and single-link Poincaré on µj
p
gives ∥Pq Φ − Pj (Pq Φ)∥L2 (µB ) / λ1,1 ≤ ∥∇j (Pq Φ)∥∞ /λ1,1 ≤ clip cq,j .
• For j = p and any unit Xp ∈ su(3), Xp (Pq Φ) = Eµq [Xp Φ] − Covµq (Φ, Xp Hq ). Using | Tr(ABC)| ≤
∥A∥op ∥B∥HS ∥C∥HS with A = Eµq [uq ], ∥B∥HS = 1, ∥C∥HS = ∥Xp ∥HS = 1, the direct term is at
most 6c2F µop (Theorem 2.2), while the covariance term is at most 6c2F cq,p p
by single-link Poincaré
2
on µq . Thus ∥∇p (Pq Φ)∥∞ ≤ 6cF (µop + cq,p ) and ∥Pq Φ − Pp (Pq Φ)∥L2 (µB ) / λ1,1 ≤ clip (µop + cq,p ).
Substituting into part (a) and averaging over (p, q) ∈ {(a, b), (b, a)} establishes the first relation of (19).
P
P
(a,b)
Finally, summing Ki
over i ∈ B using i∈B [(I − C)−1 ]r,i = (1 − αint )−1 and j∈B\{q} cq,j = αint
p

(B)

gives clead + clip (µop + αint )/(1 − αint ) = γlead /(1 − αint ).
9


4

Nested D4 Multi-Block Hierarchy (B2 ⊂ B4 ⊂ B16 ) and Amplification Law

Theorem 4.1 (Infinite-Volume D4even Disjoint Tiling Tower and Incidence Conservation). Define
the index-2 sublattice D4even := {x ∈ D4 : x0 + x1 ≡ 0 (mod 2)} and the set of Color-0 center links
(0,even)
I0
:= {(x, x + (1, 1, 0, 0)) : x ∈ D4even }. Then:
(a) Infinite-volume disjoint B16 tiling T16 : Every Color-(1, 2) link e ∈ Λ12 on the entire infinite
(0,even)
4D D4 lattice belongs to the 16-link boundary star B16 (e0 ) of a unique e0 ∈ I0
. On the
periodic L = 4 torus (128 sites, 1536 links, 512 Color-0, 1024 Color-(1, 2)), this yields 64
disjoint B16 blocks (64 × 16 = 1024).
(b) Nested periodic refinements T2 ≺ T4 ≺ T16 : Intersecting each B16 (e0 ) with the 4 (4, 2)-stars
of Color-0 direction (1, −1, 0, 0) partitions B16 (e0 ) into 4 disjoint B4 blocks (256 × 4 = 1024 on
L = 4), and splitting each B4 into its 2 full staples of B16 (e0 ) partitions B4 into 2 disjoint B2
blocks (512 × 2 = 1024 on L = 4).
(c) Exact per-link incidence conservation and star histograms: For each k ∈ {2, 4, 16},
every link inside Bk has identical internal/external degrees:
• B2 : histogram 8 (1, 0) + 3 (2, 0) + 1 (2, 1), internal (1, 3), external (7, 109), 3 + 95 + 7 · 2 = 112.
• B4 : histogram 8 (1, 0) + 8 (2, 0) + 2 (4, 2), internal (2, 8), external (6, 104), 8 + 80 + 6 · 4 = 112.
• B16 : histogram 1 (16, 8) + 16 (1, 0) + 12 (4, 0) + 12 (4, 2), internal (4, 29), external (4, 83),
29 + 47 + 9 · 4 = 112.
Proof. (a) Every root r ∈ C1 ∪C2 satisfies r0 +r1 = 1 ≡ 1 (mod 2) (hence ±r satisfies (±r)0 +(±r)1 =
±1). Thus every Color-(1, 2) edge e = {v, w} on D4 has exactly one endpoint x ∈ D4even and the other
endpoint z ∈ D4 \ D4even . Write d := z − x ∈ ±(C1 ∪ C2 ). If d0 + d1 = +1, then (1, 1, 0, 0) − d has (0, 1)components matching (1, 1) − (d0 , d1 ) (one entry 0, one entry 1) and (2, 3)-components (−d2 , −d3 )
(one entry 0, one entry ±1), so (1, 1, 0, 0) − d ∈ ±(C1 ∪ C2 ) and e = (x, z) lies in B16 (x, x + (1, 1, 0, 0)).
If d0 + d1 = −1, then x′ := x − (1, 1, 0, 0) ∈ D4even (since (x0 − 1) + (x1 − 1) ≡ x0 + x1 ≡ 0 (mod 2))
and z − x′ = (1, 1, 0, 0) + d ∈ ±(C1 ∪ C2 ), so e = (z, x) lies in B16 (x′ , x). Uniqueness follows because
any e0 = (u, u + (1, 1, 0, 0)) containing e must contain its unique D4even endpoint x as either u (forcing
d0 + d1 = +1) or u + (1, 1, 0, 0) (forcing d0 + d1 = −1).
(b)–(c) Within B16 (e0 ) (e0 = (x, y), y − x = (1, 1, 0, 0)), the 8 apex vertices z lie at x + r1 (r1 ∈
C1 ∪ C2 ). Grouping the 8 staples into 4 disjoint pairs sharing a Color-0 edge in direction (1, −1, 0, 0)
yields 4 disjoint B4 blocks (verified exhaustively on L = 4 D4 in test_su3_multiblock_v2.py).
Per-link distinct-staple counts are: B2 : (8·14+3·2·13)/2 = 95 non-(2, 1) plus (1·2·14)/2 = 14 = 7·2;
B4 : (8 · 14 + 8 · 2 · 13)/4 = 80 non-(4, 2) plus (2 · 4 · 12)/4 = 24 = 6 · 4; B16 : (16 · 14 + 12 · 4 · 11)/16 = 47
non-(4, 2) plus (12 · 4 · 12)/16 = 36 = 9 · 4. All conservation identities are formally verified in
Lean 4.36.0 (d4_nested_multiblock_incidence_conservation).
Theorem 4.2 (Exact Naive Block-Amplification Law). Let α1-link = 8cs + 112cd , αint,2 = cs + 3cd ,
αint,4 = 2cs + 8cd , and αint,16 = 4cs + 29cd < 1. Without linear-leading cancellation, the naive block
naive := (α
upper bounds αB
1-link − αint,k )/(1 − αint,k ) satisfy
k
naive
naive
αB
− αB
=
big
small

(α1-link − 1) (αint,big − αint,small )
.
(1 − αint,big )(1 − αint,small )

(20)

naive > αnaive > αnaive > α
Whenever α1-link > 1, we have αB
1-link > 1.
B4
B2
16

Proof. Setting α1-link = 1 + E, 1 − αint,big = D > 0, and 1 − αint,small = D + ∆ with
∆ = αint,big − αint,small > 0, the identity (D + E)(D + ∆) = (D + ∆ + E)D + E∆ divides
by D(D + ∆) to yield (20) (formalized in Lean 4.36.0 as naive_block_amplification_identity
and naive_block_amplification_strict_order).
e (k) and Exact Contraction Bounds). Fix
Theorem 4.3 (Explicit Multi-Link
Stein-Majorantp
Matrix Γ
p
p
p
k ∈ {2, 4, 16}, set cs := σsame / λ1,1 , cd := σdiff / λ1,1 , clead := σlead / λ1,1 , cR42 := σR42 / λ1,1 ,

10


clip := 6c2F /λ1,1 , and define
(2)

(B )

(k)

ω21 := min γlead2 + 2cR42 , 2cd ,

(B )

ω42 := min 2γleadk + 4cR42 , 4cd


(k ∈ {4, 16}).

(21)

(k)

e (k) = (Γ
e )
For every block B ∈ Tk , define the explicit nonnegative Stein-majorant matrix Γ
i,y i,y∈Λ12 by
(k)

e
Γ
/ B, by summing the link-i coefficients of Lemma 3.3
i,y := 0 if y ∈ Bk (i) and, for i ∈ B and y ∈
over all stars s ∋ y intersecting B (choosing the subtracted bound (19) plus cR42 on (2, 1)-stars
for B2 or (4, 2)-stars for B4 , B16 whenever the first branch of (21) attains the minimum, and the
unsubtracted bound (17) otherwise). Then:
(a) (Exact multi-link gradient intertwining). For every finite volume Λ, every block B ∈ Tk (B ⊂ Λ),
every external link y ∈
/ B, and every smooth multi-link observable F ∈ C ∞ (SU(3)Λ ), pointwise
in uB c :

 X (k)
e ∥∇i F ∥ 2
∥∇y (EµB [F ])∥HS ≤ EµB ∥∇y F ∥HS +
Γ
(22)
L (µB ) .
i,y
i∈B

Consequently, for any Gibbs measure µ compatible with µB ,
∥∇y (EµB [F ])∥L2 (µ) ≤ ∥∇y F ∥L2 (µ) +

e (k) )⊤
(Γ
∥∇i F ∥L2 (µ) .
y,i

X


(23)

i∈B

(b) (Exact uniform row and column sums). For every link i ∈ Λ12 and every link y ∈ Λ12 ,
X

(k)

e
Γ
i,y =

y ∈B
/ k (i)

X

(k)

e
Γ
i,y = αBk ,

(24)

i∈B
/ k (y)

where
(2)

αB2 :=

7cs + 95cd + 7 ω21
,
1 − (cs + 3cd )

(4)

αB4 :=

6cs + 80cd + 6 ω42
,
1 − (2cs + 8cd )

(16)

αB16 :=

4cs + 47cd + 9 ω42
.
1 − (4cs + 29cd )
(25)

/ B, ∇y (EµB [F ]) = EµB [∇y F ] + vy (uB c ), where vy (uB c ) := − CovµB (F, ∇y HB ) ∈
Proof. (a) For y ∈
su(3) is constant with respect to uB . Choosing a unit vector Xy∗ (uB c ) ∈ su(3) aligned with vy (uB c )
yields
X
∥vy (uB c )∥HS = − CovµB (F, Xy∗ HB ) = −
CovµB (F, Xy∗ hs ).
s∋y, s∩B̸=∅

Applying Lemma 3.3 to each star s ∋ y intersecting B and summing the resulting link-i coefficients
yields (22) directly. Taking L2 (µ) norms (Minkowski, Jensen, and tower property) gives (23) with
e (k) .
e (k) )⊤ ]y,i = Γ
exact transpose entry [(Γ
i,y
(b) For a fixed block B ∈ Tk , summing

P

e (k)
/ B using the exact sum
i∈B Γi,y over all external links y ∈

(a,b)
(B)
= γlead /(1 − αint,k ) of Lemma 3.3(b) and the star histograms of Theorem 4.1(c) yields
i∈B Ki
P
1 P
e (k)
e (k) is strictly invariant
i∈B
y ∈B
/ Γi,y = αBk . Because (18) is symmetrized over (a, b) and (b, a), Γ
|B|

P

under the automorphism group Aut(Tk ), which acts transitively on all surviving links Λ12 (as verified
over exact Q on all 1024 links of L = 4 D4 in test_23–test_25 of test_su3_multiblock_v2.py).
P
e (k)
Hence every row sum Ri = y∈B
/ k (i) Γi,y is independent of i and equals its block average αBk , and
every column sum Cy =
on any periodic torus.

5

P

e (k)
i∈B
/ k (y) Γi,y is independent of y and equals Ri = αBk by double counting

Global Spectral Gap, Gibbs Uniqueness, D4 Reflection Positivity,
and Isotropic Mass Gap

Theorem 5.1 (Infinite-Volume Gibbs Uniqueness, Global Poincaré Gap, D4 Reflection Positivity,
and Isotropic Mass Gap). Suppose that for k ∈ {2, 4, 16} the certified bounds satisfy αint,k < 1 and
αBk < 1 uniformly over all boundary conditions on 4D D4 . Then:
11


(a) Block spectral gap: Every finite block measure µBk satisfies the Hilbert–Schmidt Poincaré
k
inequality with gap λB
1 ≥ λ1,1 (1 − αint,k ) > 0.
(b) Unique infinite-volume Gibbs measure, global Poincaré gap, and exponential correlation decay: The infinite-volume Gibbs measure µ∞ of (4) on 4D D4 is unique, invariant
under D4 translations, coordinate reflections θk , and the Color-0-preserving Weyl subgroup
G0 ≤ W (D4 ), and satisfies the global Poincaré inequality
k
λP ≥ λB
1 (1 − αBk ) > 0.

(26)

Moreover, for any smooth local observables F (supported in ∆1 ) and G (supported in ∆2 ),
Covµ∞ (F, G) ≤

1 
k
λB
1

max ∥∇B G∥L2 (µ∞ )

B∩∆2 ̸=∅

 X

∥∇j F ∥L2 (µ∞ )

j∈∆1

 αdblk (∆1 ,∆2 )
Bk

1 − αBk

,

(27)

where dblk is graph distance on the block-interaction graph Tk .
(c) D4 Osterwalder–Seiler reflection positivity, Color-0 decimation preservation, and
4-axis isotropic mass gap: Both the full D4 gauge measure ν∞ and the Color-0-decimated
marginal µ∞ satisfy Osterwalder–Seiler reflection positivity across every integer coordinate
hyperplane Πk,µ := {x ∈ D4 : xµ = k} (k ∈ Z, µ ∈ {0, 1, 2, 3}). Along every axis µ ∈ {0, 1, 2, 3},
the two-step translation operator T2,µ := S2eµ is self-adjoint, positive semidefinite, and contractive
(µ)

(0 ≤ T2,µ ≤ I) on the Osterwalder–Seiler physical Hilbert space HOS , defining a physical
Hamiltonian Hµ ≥ 0 via T2,µ = e−2Hµ with identical isotropic spectral gap
spec(Hµ ) ⊆ {0} ∪ [miso , ∞),

miso ≥

1  1 
log
> 0
2
αBk

(∀ µ ∈ {0, 1, 2, 3}).

(28)

Proof. (a) Immediate from Lemma 3.2(c) applied to B = Bk .
(b) Infinite-volume Gibbs uniqueness via multi-link boundary gradients. Let Λ ⊂ Λ12 be any finite
union of blocks B ∈ Tk (Nblk blocks), let F be any smooth local observable supported in ∆ ⊂ Λ with
linkwise L∞ -Lipschitz norms Lj (F ) := ∥∇j F ∥∞ , and let η, η ′ be arbitrary boundary configurations
Λ,η

on ∂Λ. Consider the continuous-time finite-volume block-Glauber semigroup Ptblk,Λ,η = etLblk with
P
LΛ,η
B⊂Λ (PB − I). By (22) with ∥∇i g∥L2 (µB ) ≤ Li (g), every single block update PB (B ⊂ Λ)
blk =
satisfies
X (k)
e Li (g) (y ∈
Ly (PB g) ≤ Ly (g) +
Γ
/ B),
Ly (PB g) = 0 (y ∈ B).
i,y
i∈B

Repeating the norm-convergent Poisson-series proof of Lemma 3.2(b) for the semigroup
Ptblk,Λ,η = e−Nblk t

∞ n X
X
t
n=0

n! B⊂Λ

PB

n

on C 1 (SU(3)Λ∪∂Λ ) gives, for interior links i ∈ Λ,
e(k) ⊤

LΛ (Ptblk,Λ F ) ≤ et((ΓΛ,Λ ) −I) LΛ (F )

(∀ t ≥ 0).

For any boundary link z ∈ ∂Λ (which belongs to no block B ⊂ Λ), Lz (F ) = 0 and summing
P
e (k) Li (g) over B ⊂ Λ yields in Duhamel form
Lz (PB g) ≤ Lz (g) + i∈B Γ
i,z
Lz (Ptblk,Λ F ) ≤

Z tX
0 i∈Λ

(k)

e Li (P blk,Λ F ) ds.
Γ
s
i,z

Sending t → ∞ (where Ptblk,Λ,η F → Eµη [F ] in C 1 on the boundary variables) and substituting
Λ

(k)
R ∞ s((e
ΓΛ,Λ )⊤ −I)

0

e

e (k) )⊤ )−1 yields, with A := Γ
e (k) ,
ds = (I − (Γ
Λ,Λ

∇z Eµη [F ] ∞ ≤
Λ

∞
X X

(Am )j,z Lj (F ).

j∈∆ m=1

12


Because Ai,y = 0 unless Bk (i) ∼ Bk (y), we have (Am )j,z = 0 for all m < dblk (∆, ∂Λ). Integrating
along minimal geodesics on SU(3) (of diameter DHS := diamHS (SU(3)) < ∞) from η to η ′ across all
P
m (Theorem 4.3(b)) yields
z ∈ ∂Λ and using y (Am )j,y ≤ αB
k
Eµη [F ] − Eµη′ [F ] ≤ DHS
Λ

Λ

X

sup ∥∇z Eµη̃ [F ]∥∞ ≤ DHS

X

Λ

z∈∂Λ η̃

Lj (F )

 αdblk (∆,∂Λ) Λ↗D
4
Bk

j∈∆

1 − αBk

−−−−−→ 0.

Thus the infinite-volume Gibbs measure µ∞ is unique, and therefore inherits all symmetries of the
interaction (4) (including D4 translations, reflections θk , and G0 ).
Global Poincaré gap and exponential decay. On any finite periodic box Λ, (23) and the iden(k) ⊤
tical Poisson-series argument for Ptblk give G(Ptblk F ) ≤ et((eΓ ) −I) G(F ) entrywise for Gy (g) :=
∥∇y g∥L2 (µΛ ) . By Theorem 4.3(b) and Schur’s test,
e (k) )⊤
(Γ
≤
2→2

q

e (k) ∥∞ ∥Γ
e (k) ∥1 = αB < 1,
∥Γ
k

so ∥G(Ptblk F )∥22 ≤ e−2(1−αBk )t ∥G(F )∥22 . Because C is symmetric, integrating from 0 to ∞ via the
finite-volume generator identity
X 

d
2
VarµΛ (Ptblk F ) = −2
E VarµB (Ptblk F ) ≥ − B ∥G(Ptblk F )∥22
dt
λ1 k
B⊂Λ

yields VarµΛ (F ) ≤

1
∥G(F )∥22 , and passing to the unique thermodynamic limit Λ ↗ D4
B
λ1 k (1−αBk )

establishes (26) (cf. Zegarliński block sweeping [12]).
R
For (27), define Ψ := 0∞ (Ptblk,Λ F − EµΛ [F ]) dt. By (23),
∥∇y Ψ∥L2 (µΛ ) ≤

∞
X X

(An )j,y ∥∇j F ∥L2 (µΛ ) ,

j∈∆1 n=0

where (An )j,y = 0 for n < dblk (∆1 , ∆2 ) whenever y ∈ B with B ∩ ∆2 ̸= ∅. Using block Poincaré on
P
µB and ∥∇B Ψ∥L2 ≤ y∈B ∥∇y Ψ∥L2 :
| CovµΛ (F, G)| =

EµΛ [CovµB (Ψ, G)] ≤

X
B∩∆2 ̸=∅

≤

1 
k
λB
1

max ∥∇B G∥L2

B∩∆2 ̸=∅

 X
j∈∆1

1

X

k
λB
1 B∩∆2 ̸=∅

∥∇j F ∥L2

∥∇B Ψ∥L2 (µΛ ) ∥∇B G∥L2 (µΛ )
∞
X

(An )j,y .

X
S

n=dblk (∆1 ,∆2 ) y∈

B∩∆2 ̸=∅

B

n ; summing the geometric series and taking
Because the blocks B are disjoint, y (An )j,y ≤ αB
k
Λ ↗ D4 proves (27).
(c) Reflection positivity before and after Color-0 decimation. Fix an integer k ∈ Z and consider
the reflection θk (x0 , x1 , x2 , x3 ) := (2k − x0 , x1 , x2 , x3 ) across Πk := {x ∈ D4 : x0 = k} (Figure 2(a)).
(i) Parity and color preservation: (2k − x0 ) + x1 + x2 + x3 ≡ x0 + x1 + x2 + x3 ≡ 0 (mod 2), so
θk (D4 ) = D4 ; moreover, flipping the sign of r0 maps each ±Cc onto itself for c ∈ {0, 1, 2}.
(ii) Zero-crossing property: Every D4 root r has r0 ∈ {−1, 0, +1}, so every edge e = {x, y}
satisfies |x0 − y0 | ≤ 1 and every elementary triangle △ = {x, y, z} satisfies max(x0 , y0 , z0 ) −
min(x0 , y0 , z0 ) ≤ 1 (formalized in Lean 4.36.0 as d4_triangle_zero_crossing). Hence no
edge and no triangle ever crosses Πk strictly from {x0 ≤ k − 1} to {x0 ≥ k + 1}. The edges
partition disjointly as E = E+ ⊔ E− ⊔ E0 (where E0 lies in Πk and is fixed with orientation
by θk , while θk (E+ ) = E− ), and the triangles partition disjointly as P = P+ ⊔ P− ⊔ P0 with
θk (P+ ) = P− .
(iii) Full D4 reflection positivity: On any θk -symmetric periodic box Λ2L = (Z/2LZ)4 ∩ D4 (with reflection planes x0 = 0 and x0 = L), because K(W ) = K(W † ) = K(W ) > 0 for both Wilson and

P

13


heat-kernel, the Boltzmann weight factorizes exactly as W0 (UE0 )W+ (UE+ , UE0 )W− (UE− , UE0 )
with W0 > 0 and W− (UE− , UE0 ) = W+ (θk UE− , UE0 ). Defining (Θk F )(U ) := F (θk U ), for every
observable F (UE+ , UE0 ) supported in {x0 ≥ k},
EνΛ2L F · Θk F = ZΛ−1
2L


Z

W0 (UE0 )

2

Z

F (UE+ , UE0 ) W+ (UE+ , UE0 ) dUE+ dUE0 ≥ 0.

(iv) Exact preservation under Color-0 decimation: Any observable F depending only on Color-(1, 2)
(12)
(12)
links in E+ ∪ E0 is constant in all Color-0 variables UI0 , and θk preserves color classes.
Because µΛ2L is the exact marginal of νΛ2L over UI0 , Fubini’s theorem gives
EµΛ2L F · Θk F = EνΛ2L F · Θk F


≥ 0.

Equivalently, at the star level, every in-plane Color-0 edge e0 ⊂ Πk (directions (0, 0, 1, ±1))
splits its 8 triangles into 4 in-plane (P0 ), 2 upper (P+ ), and 2 mirror lower (P− ), so integrating
out Ue0 produces the manifestly reflection-positive kernel
Z
SU(3)

K0 (U ; uE0 ) K+ (U ; uE+ ) K+ (U ; θk uE− ) dU,

while every cross-slice Color-0 edge with x0 = k has (4, 4, 0) triangles lying wholly in Λ+ .
Taking the unique limit L → ∞ preserves reflection positivity on µ∞ .
Transfer operator T2 = S(2,0,0,0) = e−2H and spectral gap. Let HOS be the Osterwalder–Seiler
Hilbert space obtained by completing A+ /N under ⟨[F ], [G]⟩OS := Eµ∞ [(Θ0 F )G], with vacuum
Ω = [1]. Because (2, 0, 0, 0) ∈ D4 satisfies θ0 ◦ S(2,0,0,0) ◦ θ0 = S(−2,0,0,0) , D4 -translation invariance
of µ∞ implies that T2 := S(2,0,0,0) is symmetric on HOS : ⟨[F ], T2 [G]⟩OS = ⟨T2 [F ], [G]⟩OS . Moreover,
the exact identity S(−2,0,0,0) ◦ θ1 = θ0 (Theorem 3 of SU3MultiBlockD4V2.lean) implies Θ0 F =
Θ1 (S(2,0,0,0) F ) while S(2,0,0,0) F is supported in {x0 ≥ 2} ⊂ {x0 ≥ 1}; hence reflection positivity
across x0 = 1 gives
⟨[F ], T2 [F ]⟩OS = Eµ∞ Θ1 (S(2,0,0,0) F ) · (S(2,0,0,0) F ) ≥ 0.


By Cauchy–Schwarz and iteration, ∥T2 ∥op ≤ 1, so 0 ≤ T2 ≤ I is bounded, positive, and self-adjoint
on HOS , defining H ≥ 0 via T2 = e−2H with HΩ = 0.
For any Color-0 edge e0 = (x, y) and triangle apex z, every link midpoint m(e)
√ inside the 8-star
s(e0 ) satisfies |m0 (e) − m0 (e0 )| = |(z − y)0 |/2 ≤ 12 (and ∥m(e) − m(e0 )∥2 = 1/ 2). Hence two links
in the same Color-0 star satisfy |m0 (e) − m0 (e′ )| ≤ 1, and two interacting blocks Bk (e0 ) ∼ Bk (e′0 )
have centers satisfying |m0 (e′0 ) − m0 (e0 )| ≤ 21 + 1 + 12 = 2. By induction on block distance
(d4_block_center_midpoint_induction), |m0 (e1 ) − m0 (e2 )| ≤ 2dblk (B1 , B2 ) + 1. For any smooth
local F ∈ A+ with Eµ∞ [F ] = 0 (so [F ] ⊥ Ω), Θ0 F is supported in {x0 ≤ 0} while S(2n,0,0,0) F
is supported in {x0 ≥ 2n}, giving |m0 (e1 ) − m0 (e2 )| ≥ 2n and hence dblk ≥ n for all n ≥ 1.
Applying (27) yields
n
0 ≤ ⟨[F ], T2n [F ]⟩OS = Covµ∞ Θ0 F, S(2n,0,0,0) F ≤ C(F ) αB
k


(∀ n ≥ 1).

By the spectral theorem on the dense core of mean-zero local observables in Ω⊥ , spec(T2 |Ω⊥ ) ⊆
[0, αBk ], whence spec(H) ⊆ {0} ∪ [ 21 log(1/αBk ), ∞).
Exact 4-axis isotropy via G0 ≤ W (D4 ). Consider the subgroup G0 := ⟨(01), (02)(13)⟩ ≤ S4 ⊂
W (D4 ) permuting the four Euclidean coordinate axes (x0 , x1 , x2 , x3 ). Both generators preserve the
(0, 1)/(2, 3) plane pairing of C0 setwise, and their product (02)(13) ◦ (01) = (0 3 1 2) is a 4-cycle
acting transitively on {0, 1, 2, 3} (d4_color0_group_axis_transitivity). Since µ∞ is unique and
therefore G0 -invariant, the identical construction and spectral gap (28) hold along every coordinate
axis µ ∈ {0, 1, 2, 3}.

14


6

Pure-Stdlib Zero-Float Certification Results and Trust Boundary

All 24 rows of Tables 1–3 are computed by a completely standalone, pure Python standard-library
verifier (src/verify_su3_multiblock_v2.py) with zero third-party dependencies (no mpmath, no
numpy). Every rational coupling is an exact fractions.Fraction, and every numerical bound is
enclosed in an outward-rounded pure-integer rational interval [lo/1036 , hi/1036 ] using only integer
arithmetic (+, -, *, //, math.isqrt) with machine-enforced AST_AUDIT = (0, 0, 0) (zero float
literals, zero ast.Div operators, zero float() calls). The verifier uses Mboxes = 36, Nm6 = 24,
Nα = 16 and completes all 24 rows in ∼ 10 s on OVH Limburgo.
Theorem 6.1 (Certified Physical SU(3) Multi-Block Frontier on 4D D4 (Version 2)). Under the
self-contained bounds of Theorems 2.1–5.1 and Appendix A, outward-rounded pure-integer rational
interval verification at scale 1036 certifies:
(a) Physical SU(3) Wilson on 4D D4 (Table 1): At v2 frontier β = 1733/4000 = 0.43325
16
(γ = β/9 = 0.048139), the 16-link star-block B16 certifies αB16 ≤ 0.998394 < 1, λB
≥
1
1.276233, λP ≥ 0.002049 > 0, and miso ≥ 0.000803 > 0, whereas all four competing bounds fail
naive = 1.013406). At
simultaneously (α1-link = 1.009238, αB2 = 1.004318, αB4 = 1.001004, αB
16
v1’s frontier β = 1081/2500 = 0.43240, v2 sharpens αB16 from 0.999299 to 0.976592 (> 33×
wider margin below 1, miso ≥ 0.011843).
(b) Physical SU(3) Heat-Kernel on 4D D4 (Table 2): At v2 frontier t = 13353/10000 = 1.33530
1
16
≥ 0.124815 = 1.2318 γDK ), B16 certifies αB16 ≤ 0.997546 < 1, λB
(γ = 6t
≥ 1.449072, λP ≥
1
0.003557 > 0, and miso ≥ 0.001228 > 0, whereas all four competing bounds fail simultaneously
naive = 1.017642). At v1’s frontier
(α1-link = 1.012132, αB2 = 1.006088, αB4 = 1.001863, αB
16
t = 13363/10000 = 1.33630, v2 sharpens αB16 from 0.999212 to 0.972523 (> 34× wider margin
below 1, miso ≥ 0.013931).

Table 1: Pure-stdlib zero-float (1036 -scale rational interval) certification of physical SU(3) Wilson
lattice Yang–Mills on 4D D4 . Row 6 (β = 1081/2500) shows the > 33× margin expansion at v1’s
frontier; Row 7 (β = 1733/4000) is the v2 certified B16 frontier breaking all four competing ceilings
simultaneously; Row 8 is the diagnostic crossing.
γ

αhi
1-link

αhi
B2

αhi
B4

αnaive,hi
B
16

αhi
B16

16 ,lo
λB
1

λlo
P

mlo
iso

0.042222
0.044444
0.046667
0.047179
0.047644
0.048044
0.048139

0.439136
0.587474
0.804795
0.869116
0.933591
0.994170
1.009238

0.422304
0.570563
0.791828
0.858227
0.925203
0.988513
1.004318

0.402362
0.550365
0.776938
0.846265
0.916827
0.984116
1.001004

0.349431
0.494987
0.740036
0.821054
0.906718
0.991595
1.013406

0.337392
0.481612
0.725463
0.806271
0.891790
0.976592
0.998394

1.942997
1.744342
1.487345
1.418000
1.351246
1.290900
1.276233

1.287446
0.904247
0.408332
0.274708
0.146218
0.030217
0.002049

0.543255
0.365309
0.160473
0.107667
0.057262
0.011843
0.000803

0.43340 (2167/5000) 0.048156 1.011928 1.007142 1.004026 1.017331

1.002319

1.273628 0.000000 0.000000

β (exact)
0.38000 (19/50)
0.40000 (2/5)
0.42000 (21/50)
0.42461 (42461/105 )
0.42880 (268/625)
0.43240 (1081/2500)
0.43325 (1733/4000)

6.1

Lean 4.36.0 Trust Boundary, Cryptographic Certificates, and Limitations

To ensure complete transparency, Table 4 delineates the exact trust boundary separating machinechecked Lean 4.36.0 theorems, exact pure-integer Python verification, and human-proved analytic
theorems, while Table 5 records the verbatim SHA-256 digests of the certified data artifacts bundled
in data/.
Scope and limitations. All certified mass-gap, Poincaré-gap, and Gibbs-uniqueness theorems
hold at fixed unit lattice spacing (a = 1) in the strong-to-intermediate coupling regime of 4D
D4 SU(3) lattice Yang–Mills theory; establishing uniform mass-gap control in the weak-coupling
continuum scaling limit (β → ∞, t → 0) remains open. Within the B16 framework itself, the 12
(4, 0)-stars remain ungrouped (contributing 33cd of the 47cd non-(4, 2) numerator in (25)); multi-star
vector cancellation across (4, 0)-stars is a natural direction for future strong-coupling extensions.

15


Table 2: Pure-stdlib zero-float (1036 -scale rational interval) certification of physical SU(3) Menotti–
1
Onofri heat-kernel lattice Yang–Mills on 4D D4 (γ = 6t
, γDK = 1/π 2 ). Row 6 (t = 13363/104 ) shows
the > 34× margin expansion at v1’s frontier; Row 7 (t = 13353/104 , γ ≥ 1.2318 γDK ) is the v2
certified B16 frontier breaking all four competing ceilings simultaneously; Row 8 is the diagnostic
crossing.
t (exact)

lo
γ/γDK

αhi
1-link

αhi
B2

αhi
B4

αnaive,hi
B
16

αhi
B16

16 ,lo
λB
1

λlo
P

mlo
iso

1.60000 (8/5)
1.50000 (3/2)
1.40000 (7/5)
1.36000 (34/25)
1.34365 (26873/20000)
1.33630 (13363/104 )
1.33530 (13353/104 )

1.0280
1.0966
1.1749
1.2095
1.2242
1.2309
1.2318

0.071184
0.151727
0.405385
0.683837
0.879671
0.994803
1.012132

0.065523
0.141516
0.387856
0.666926
0.867945
0.987915
1.006088

0.059534
0.130354
0.367582
0.647279
0.855486
0.982451
1.001863

0.048744
0.107580
0.317770
0.598115
0.834607
0.992500
1.017642

0.043754
0.099221
0.303813
0.580798
0.815522
0.972523
0.997546

2.547014
2.422764
2.083129
1.768424
1.572379
1.464816
1.449072

2.435574
2.182377
1.450248
0.741328
0.290070
0.040249
0.003557

1.564595
1.155207
0.595671
0.271676
0.101963
0.013931
0.001228

1.33500 (267/200)

1.2321 1.017416 1.011635 1.007798 1.025384

1.005252

1.444292 0.000000 0.000000

Table 3: Structural diagnostic audit of physical SU(3) harmonic constants, linear-leading subtraction
(16)
(clead , cR42 , reduction factor ρ42 := ω42 /(4cd )), internal block weight αint,16 , and strict B16 advantage
hi − αhi > 0 across frontier couplings.
αB
B16
2
Action

Param.

chi
F

hi
B0,rem,L
4

µhi
op

chi
lead

chi
R42

ρhi
42

αhi
int,16

hi
αhi
B2 − αB16

Wilson
Wilson
Wilson
Wilson

0.42880
0.43240
0.43325
0.43340

0.024672
0.024886
0.024937
0.024946

0.017699
0.018019
0.018095
0.018109

0.229406
0.240025
0.242626
0.243089

0.001356
0.001406
0.001418
0.001420

0.005344
0.005741
0.005840
0.005858

0.955400
0.959074
0.959944
0.960098

0.288085
0.306395
0.310947
0.311760

+0.033413
+0.011921
+0.005923
+0.004824

Heat-Kernel
Heat-Kernel
Heat-Kernel
Heat-Kernel

1.34365
1.33630
1.33530
1.33500

0.027791
0.028341
0.028417
0.028439

0.006337
0.006635
0.006677
0.006690

0.236062
0.258795
0.262144
0.263162

0.001642
0.001764
0.001782
0.001787

0.004671
0.005407
0.005519
0.005553

0.937781
0.945442
0.946500
0.946818

0.272470
0.307129
0.312339
0.313927

+0.052423
+0.015392
+0.008542
+0.006383

(a) Physical SU(3) Wilson on 4D D4

(b) Physical SU(3) Heat-Kernel on 4D D4
1.0

naive
B16
(zero cancellation)

Certified contraction upper bound α hi

Certified contraction upper bound α hi

Certification ceiling α = 1

1.00

1-link Stein
B2 (staple-pair)

0.95

B4 ((4, 2)-block)
B16 (v2 certified)

0.90

0.85

0.80

v2 frontier β = 1733/4000
αB16 ≤ 0.998394 < 1

0.75

0.9

0.8

0.7

v2 frontier t = 13353/10000
γ ≥ 1.2318 γDK, αB16 ≤ 0.997546

0.6
0.420

0.422

0.424

0.426

0.428

0.430

0.432

0.434

1.210

1.215

1.220

1.225

1.230

Douglas--Kazakov ratio γ/γDK (γ = 1/(6t))

Wilson coupling β (γ = β/9)

Figure 1: Audited multi-block contraction bounds αhi near the frontier for physical SU(3) on 4D
naive
D4 : (a) Wilson action vs. β, and (b) Menotti–Onofri heat-kernel action vs. γ/γDK . At α = 1, B16
crosses sharply above 1-link, B2 , and B4 (Theorem 4.2), whereas linear-leading subtraction keeps
B16 strictly below 1 at β = 1733/4000 and t = 13353/10000 while all four competitors fail.

16


(a) D4 Reflection Positivity at x0 = k ∈ ℤ (Zero-Crossing)
Λ − : x0 ≤ k

Λ + : x0 ≥ k

2 mirror △ ∈  −

2 upper △ ∈  +

In-plane e0 ⊂ Πk: 4 ∈ 0, 2 ∈  + , 2 ∈  −

T2 = S(2, 0, 0, 0) = e −2H ≥ 0

k

k−1

k+1

k+2

Distinct-staple incidences per link (sum = 112)

(b) Exact Per-Link Incidence Conservation (B2 ⊂ B4 ⊂ B16)

Hyperplane Πk : x0 = k

Internal absorbed (αint, k)
Linear-subtracted (2, 1)/(4, 2) stars

120

Unsubtracted external diff-staple

100
47

80
80

60

95
112
36

40

24

20

29

14
8

3

0
1-link

B2

B4

B16

Figure 2: (a) Zero-crossing reflection positivity across integer hyperplanes Πk : x0 = k on 4D D4 ,
showing the (4, 2, 2) in-plane Color-0 star decomposition and the two-step positive transfer operator
T2 = S(2,0,0,0) = e−2H ≥ 0. (b) Exact per-link distinct-staple incidence conservation across the
nested tower B2 ⊂ B4 ⊂ B16 (3 + 14 + 95 = 8 + 24 + 80 = 29 + 36 + 47 = 112).

(b) v1 → v2 Margin Expansion & New Certified Frontiers

(a) Certified Wilson Spectral & Isotropic Mass Gaps

10−1

10−2
Global Poincaré gap λPlo
lo
Isotropic mass gap miso

10

v1 margin 103(1 − αBhi16 )

30

Contraction margin 103(1 − αBhi16 )

Certified lower bound (log scale)

10

0

v1 frontier β = 0.43240

−3

25

34.9 ×
33.4 ×

20

15

10

5
N/A

0
0.39

0.40

2.45

1.61

v2 frontier β = 0.43325

0.38

v2 margin 103(1 − αBhi16 )

0.41

0.42

0.43

Wilson
β = 1081/2500
(v1 frontier)

Wilson coupling β

Heat-Kernel
t = 13363/104
(v1 frontier)

Wilson
β = 1733/4000
(v2 frontier)

N/A

Heat-Kernel
t = 13353/104
(v2 frontier)

lo
Figure 3: (a) Certified global Poincaré gap λlo
P and isotropic mass gap miso for physical SU(3) Wilson
hi ),
across the certified regime. (b) Direct comparison of v1 vs. v2 contraction margins 103 (1 − αB
16
illustrating the 33.4× (Wilson) and 34.9× (heat-kernel) margin expansion at v1’s frontiers and the
wider margins at the advanced v2 frontiers.

17


Table 4: Verification and Trust Boundary for ARR-2026-6YX4SVNST39FWRP4 v2.
Layer

Artifact / Scope

Verified Guarantee & Explicit Boundary

Lean 4.36.0 (Init-only)

lean/SU3MultiBlockD4V2.lean (56 audited theorems)

Pure-stdlib Python verifier

src/verify_su3_multiblock_v2.py (24 rows, 6 certs)

Adversarial pytest

tests/test_su3_multiblock_v2.py (72 tests)

Human analytic proofs

Sections 2–5 & Appendix A

Compiled with -DwarningAsError=true
(exit 0, 0 warnings, 0 imports, 0
sorryAx, 0 Classical.choice, 0
ofReduceBool, 0 Quot.sound).
Machine-checks D4 zero-crossing,
reflection/translation conjugation, G0
axis transitivity, D4even parity, all-L
SU(3) Casimir & Weyl-dim bounds,
C4,4 = 3, traceless quartic identity,
Witten excess, quotient-tilt
monotonicity, Gram-matrix algebra,
B2 ⊂ B4 ⊂ B16 incidence conservation,
naive amplification, Schur’s test, and all
cleared-integer frontier inequalities.
Does not formalize Lie-group Haar
measure, PDE semigroups, or
Osterwalder–Seiler Hilbert-space
completion.
Pure stdlib (AST_AUDIT = (0, 0, 0): 0
float literals, 0 ast.Div, 0 float()
calls). Outward-rounded pure-integer
rational intervals at scale 1036 certify all
24 table rows and emit SHA-256-sealed
JSON certificates.
Passes 72/72 under pytest -W error,
independently checking AST hygiene,
L = 4 D4 exact graph & e
Γ(k) exact-Q
row/column sums on all 1024 links, all
Appendix A identities, and live
recomputations of both v1 and v2
frontiers.
Complete self-contained proofs of
Haar/Weingarten integrals,
Poisson-series multi-link L2 (µ) gradient
intertwining, global Poincaré gap,
boundary-gradient Gibbs uniqueness,
and D4 Osterwalder–Seiler reflection
positivity.

Table 5: Verbatim SHA-256 digests of the pure-stdlib zero-float certification artifacts in data/.
Artifact path

Bytes

Verbatim SHA-256 digest

data/verification_report.json
data/certificates/MANIFEST.json
data/certificates/cert_01_wilson_table.json
data/certificates/cert_02_heatkernel_table.json
data/certificates/cert_03_structural_audit.json
data/certificates/cert_04_wilson_frontier.json
data/certificates/cert_05_heatkernel_frontier.json
data/certificates/cert_06_constants_and_ast_audit.json

13,584
1,464
5,182
5,371
2,629
1,266
1,317
504

5c5b69e9ec5865bc35f7fa651a7ebb7fc88d7deb1313d0f28b504e2d14ae2ecf
c41df1feff99269aebf0580cd50ed5883bf8b942b4854a589a6c13a229651c44
d2ce6a5dce579ea847c063af1d7e237776e3e683d076f57c5ba1d1866a3a114c
369fed2c0cc79b20456a438fd3775a3bf82ae95aa4278ceaa650516f0399f77f
280ca2097c2e7d8341ee40a9fd0299cb6a72c424948e110a509fee316e09992b
3609034debaa3b12ec30318798afd616b68f28a75e288a93a28be396245cf695
5edec5f3d5cffd037b21e7ba453f1092dbc67f8bb30bb90e78eba66521f82cb3
4f419e07a5be68fb0549b14b7a6e8257a1f4b59df9dcf43388eede80d315b279

18


A

Self-Contained Proofs of All SU(3) Harmonic, Weingarten,
Witten–Laplacian, and Tilt Envelopes

Every numerical bound implemented in src/verify_su3_multiblock_v2.py is derived completely
self-containedly below, with N = 3, dim su(3) = 8, λfree
= 8/3, λfree
= 6, and exact SU(3) degree-2
1
2
1
1
1
2
Weingarten coefficients [4] Wg(1 ) = N 2 −1 = 8 and Wg(2) = − N (N12 −1) = − 24
(which coincide with
U(3) for degree 2 < 3 because baryon invariants require degree ≥ 3).

A.1

Representation bounds, exact fundamental moments, and Schur r = 3
couplings

Lemma A.1 (Universal SU(3) Irrep Envelopes and Sharp Fundamental Moments). On SU(3) with
normalized Haar measure:
(a) For every irrep (a1 , a2 ) with L = a1 + a2 ≥ 0,
1 2
2
L + 2L ≤ C2 (a1 , a2 ) ≤ L2 + 2L,
2
3


dR (a1 , a2 ) ≤ 1 +

L 3
.
2

(b) For any real L = 1 function f (U ) = 2 Re Tr(A† U ) (A ∈ C3×3 ), ∥f ∥22 = 32 ∥A∥2HS and
1

∥f ∥44 = 6

4

∥A∥4HS −


1
4
∥A† A∥2HS ≤ ∥A∥4HS = 3 ∥f ∥42 ,
12
3

establishing the sharp N = 3 fourth-moment constants C4,4 = 3 and C4,2 =
(c) For δF (U ) := 6cF Re Tr U and any unit tangent X ∈ su(3) (∥X∥HS = 1):
∥δF ∥4 = 3cF · 121/4 ,
 5 1/4
,
∥XδF ∥4 = 3cF
4

∥δF ∥6 = 3cF · 1301/6 ,
∥XδF ∥r ≤ (r − 1)8/9 ∥XδF ∥2

(29)
√

3.

∥δF ∥2k ≤ 6cF (k!)1/(2k) ,
(r ≥ 2).

Proof. (a) By (2), 3C2 (a1 , a2 ) = 2(a21 + a1 a2 + a22 ) + 6L = 32 L2 + 12 (a1 − a2 )2 + 6L. Since 0 ≤
(a1 − a2 )2 ≤ L2 , dividing by 3 yields 12 L2 + 2L ≤ C2 ≤ 23 L2 + 2L. For dR , AM–GM gives
4(a1 + 1)(a2 + 1) ≤ (a1 + a2 + 2)2 = (L + 2)2 , so 8dR = 4(a1 + 1)(a2 + 1)(L + 2) ≤ (L + 2)3 , i.e.
dR ≤ (1 + L/2)3 (all three inequalities are formalized in Lean 4.36.0).
(b) Expand f 4 = (Tr(A† U ) + Tr(U † A))4 . By N -ality mod 3, only 6| Tr(A† U )|4 survives Haar
integration.
Summing the 4 pairs in S2 × S2 via Wg(12 ) = 1/8 and Wg(2) = −1/24 gives
R
1
†
4
| Tr(A U )| dU = 14 ∥A∥4HS − 12
∥A† A∥2HS . By 3-variable Cauchy–Schwarz
on the squared singular valR
1
1
†
2
4
ues of A, ∥A A∥HS ≥ 3 ∥A∥HS (su3_c44_sharp_bound_all_sv), giving f 4 dU ≤ 6( 14 − 36
)∥A∥4HS =
4
4
4
3 ∥A∥HS = 3∥f ∥2 (sharp at A = I3 ).
R
(c) At A = I3 (∥A∥2HS = ∥A† A∥2HS = 3), (29) gives (χ3 + χ3̄ )4 dU = 12, so ∥δF ∥4 = 3cF 121/4 .
For L6 ,R N -ality mod 3 leaves χ63 + 20|χ3 |6 +Rχ63̄ ; since 3⊗3 = 1 ⊕ 8 ⊕ 8 ⊕ 10, Schur orthogonality
yields |χ3 |6 dU = 12 + 22 + 12 = 6 and χ63 dU = ⟨χ33 , χ33̄ ⟩ = 12 + 22 + 0 = 5, giving 5 +
20 · 6 + 5 = 130 andR ∥δF ∥6 = 3cF 1301/6 . For general 2k, | Re Tr U | ≤ | Tr U | and Diaconis–
Shahshahani [5] give SU(3) | Tr U |2k dU ≤ k! (for k ≤ 3 exact; for k ≥ 4 we take the minimum
P
with L6 –L∞ interpolation). For XδF , A = X † satisfies ∥A∥2HS = 1 and ∥A† A∥2HS = 3j=1 θj4 = 12
1
(su3_traceless_quartic_identity), so (29) yields 6( 14 − 24
) = 54 , i.e. ∥XδF ∥4 = 3cF (5/4)1/4 .
Finally, since −∆HS (XδF ) = 83 XδF , Bakry–Émery hypercontractivity at sr = 13 log(r − 1) yields
8
∥XδF ∥r ≤ e 3 sr ∥XδF ∥2 = (r − 1)8/9 ∥XδF ∥2 .
m+2k

(y/2)
Bars–Green and heat-kernel infinite tails. In (5) with y = β/3, Im (y) = K−1
k=0 k!(m+k)! +
RK has positive geometric tail 0 ≤ RK ≤ termK /(1 − r) (r = (y/2)2 /((K + 1)(m + K + 1)) < 1/10),
and each 3 × 3 determinant for |n| > neff has magnitude ≤ 3! I|n|−shift (y)3 , yielding the Hadamard
geometric tail 2 · 3! Im0 (y)3 /(1 − (y/(2(m0 + 1)))3 ). For heat-kernel, the L + 1 irreps at level

P

19


L ≥ Lcut + 1 are bounded term-by-term via Lemma A.1(a) up to Lex = Lcut + 40 and closed by a
geometric tail with ratio rmax < 1/10.
Schur-filtered r = 3 (F, F, rem) couplings. Consider any triple Haar integral
Z
SU(3)

δF (U Sa ) δF (U Sb ) δrem (U Sc ) dU.

Tensoring 3 ⊗ 3 = 6 ⊕ 3̄, 3̄ ⊗ 3̄ = 6̄ ⊕ 3, and 3 ⊗ 3̄ = 1 ⊕ 8 shows by Schur orthogonality that
only R ∈ {8, 6, 6̄} couple to δF δF (with multiplicity 2 for 8√and 2 combined for 6, 6̄).
p Each
p irrep
R contributes at most wR p
:= multR (3cF )2 dR cR in L∞ , wR / dR in L2 (dS1 ), wR min( 2/3, 3/dR )
under XδF , wR √
min(opR , C2p
(R)) under Xδrem (where opR = ∥λR − λ̄R ∥2 is the highest-weight
spectral radius, 2 for 8 and 8/3 for 6), and wR C2 (R) under ∆HS δrem .

A.2

DT,(4)

Gram-matrix proofs of Zbg

, B1+3 , B4,DT , and y4,DT

Lemma A.2 (Exact Gram-Matrix Envelopes for n-Staple Two-Weingarten Sums). Let S1 , . . . , Sn ∈
√
Pn
†
1
SU(3), M :=
j=1 Sj , m := ∥M ∥HS / 3 ∈ [0, n], gjk := 3 Re Tr(Sj Sk ) ∈ [−1, 1] (gjj = 1),
sj := nk=1 gjk = 13 Re Tr(Sj† M ), and W := nj=1 sj Sj . Then:
P
(a) (Exact r = 4 double-trace identity and bounds, n = 7). Letting S2 := 1≤j<k≤7 gjk = 12 (m2 − 7)
P

P

DT,(4)

and Sg := i<j<k<l (gij gkl + gik gjl + gil gjk ), we have Zbg
P7
2
j=1 (sj − 1) , and
P

=

4·36 c4F
2 P
2
j<k gjk −
8 Sg , 2Sg = S2 +


5m2 + 7
(m2 − 7)2 21 
11 2
(m − 7)2 −
≤ Sg ≤ min 105,
+
.
84
2
8
2

(30)

(b) (Combined B1+3 , B4,DT , and y4,DT HS-norm bounds). For any real scalars α, β,
n
X
1
s2j ,
∥αM − βW ∥2HS ≤ α2 m2 − (2αβ − nβ 2 )
3
j=1

n
X
m4
s2j ≤ nm2 .
≤
n
j=1

(31)

In particular, for n = 7 with c4 := 81c2F /8, αM := 1q
+ c4 (m2 − 5), βM := 2c4 , the matrix B1+3 =
2
√ 2
2αM βM −7βM
2
2
3c2F (αM M − βM W ) satisfies ∥B
m4 when 2αM βM ≥
1+3 ∥HS ≤ 3 3 cF αM m −
7
p
2
†
2
2
7βM , and ∥B1+3 X ∥HS ≤ min( 2/3∥B1+3 ∥HS , 3cF (7αM − βM m )) when αM ≥ βM m. Setting
(α, β) = (m2 − 5, 2) at n = 7 gives 2αβ − 7β 2 = 4(m2 − 12) (yielding B4,DT ), and (α, β) =
(m26 − 4, 2) at n = 6 gives 2αβ − 6β 2 = 4(m26 − 10) (yielding y4,DT ).
Proof. (a) For each 4-subset {i < j < k < l} and each of its 3 pairings {{a, b}, {c, d}}, summing
the 4 (U, U † )-assignments pairing a with b and c with d under Wg(12 ) = 1/8 produces (3cF )4 18 ·
4·36 c4

2 +2
4 Re Tr(Sa Sb† ) Re Tr(Sc Sd† ) = 8 F gab gcd . Expanding S22 = j<k gjk
j
k<l,̸=j gjk gjl + 2Sg
P P
P7
P
P
2
2 −
2
and substituting 2 j k<l,̸=j gjk gjl = j=1 (sj − 1) − 2 j<k gjk proves 2Sg = S22 + j<k gjk
P7
P
2
2 ≤ 1 (and trivially S ≤
(sj − 1)2 ≤ 0 and uses gjk
g
j=1 (sj − 1) . The upper bound drops −

P
2 ≥ 1 S2,
3 74 = 105). For the lower bound, Cauchy–Schwarz over the 21 pairs gives j<k gjk
21 2
√ √
P
2 ≥ 22 S 2 = 11 (m2 − 7)2 , while |s | = 1 | Re Tr(S † M )| ≤ 1 3( 3m) = m gives
so S22 + j<k gjk
j
j
21 2
42
3
3
P7
2 = P7
2 − 2m2 + 7 ≤ 5m2 + 7. Dividing by 2 yields (30).
(s
−
1)
s
j
j=1
j=1 j
√ Pn
Pn
2
(b) We have 13 ∥M ∥2HS = m2 , 13 Re Tr(M † W ) =
3 j=1 |sj | so
j=1 sj , and ∥W ∥HS ≤
Pn
Pn
1
2
2
2
j=1 sj , proving the first inequality of (31). The second follows
HS ≤ ( j=1 |sj |) ≤ n
3 ∥W ∥P
from nj=1 sj = m2 (Cauchy–Schwarz) and |sj | ≤ m. Finally, when αM ≥ βM m, every weight
P
αM − βM sj ≥ 0, so ∥B1+3 X † ∥HS ≤ 3c2F 7j=1 (αM − βM sj )∥Sj X † ∥HS = 3c2F (7αM − βM m2 ) (since
∥Sj X † ∥HS = ∥X∥HS = 1).

P

P P

Single-trace Weingarten (r = 4, Wg(2) = −1/24) and r = 3 baryon bounds. For Zbg , the
1
4
4-subset single-trace sum has 74 · 12 = 420 ordered 4-cycles, each bounded by (3cF )4 · 24
· 3 = 81
8 cF ,
20


ST,(4)

3
3
4
giving Zbg
≤ 420·81
8 cF . For the r = 3 baryon sum, | SU(3) a=1 6cF Re Tr(U Sa ) dU | = (3cF ) ·
P
2| Re 16 ϵijk ϵpqr (S1 )pi (S2 )qj (S3 )rk | ≤ 2(3cF )3 (since each unitary row/column has norm 1 and

 √
rest and 7 · 9 2 c3 to Z rest . For B
| det(S1 , S2 , S3 )| ≤ 6), contributing 73 · 2(3cF )3 to Zbg
F,ST (one link
F
1,F
2
† M M via ∥M † M ∥
S1 and 3 distinct staples among S2 , . . . , S8 ), removing diagonal repeats from
M
op ≤
√
27 4
2
2
min(49, 3m ) gives ∥BF,ST ∥HS ≤ 8 cF (max(12, min(49, 3m ) − 12) + 7) 3 m; analogously for n =
√
√
9 6 4
ST ≤ 54 c4 (max(10, min(36, 3m2 ) − 10) + 6) 3 m and y ST
2
6, ybg,4
≤
6
6
1,F,4
8 F
8 cF (min(36, 3m6 ) + 6 +
2 max(6, min(36, 3m26 ) − 6)).

A.3

R

Q

Corrected Witten conjugation, two-block Courant–Fischer gap, and quotient
tilt

Proposition A.3 (Corrected Witten Conjugation and Two-Block Courant–Fischer Gap on
P
SU(3)). For µa (du) = Za−1 e−Ha (u) du (Ha =
s∋a hs ) on SU(3), the Dirichlet generator
−1/2
Aµa f = −∆HS f + ⟨∇HS Ha , ∇HS f ⟩HS is unitarily equivalent via (U f )(u) := Za e−Ha (u)/2 f (u) to
the Witten Schrödinger operator
1
1
1
La := U Aµa U −1 = −∆HS − ∆HS Ha + ∥∇HS Ha ∥2 ≥ −∆HS − ∆HS Ha .
2
4
2

(32)

†
Write − 12 ∆HS Ha = V1 + Wex + Vrem , where V1 (u) := − 12 λfree
s∋a xF,s (u) = 2 Re Tr(CV u)
1
4
1 free P
2
(∥CV ∥HS ≤ CV,HS := 3 Ctot,HS ), Wex (u) := 2 λ1
s∋a xF,s /ρs ≥ 0 pointwise, and Vrem ≥
hi
hi
−4 maxm∈[0,7] ∆rem (m), with ∆rem := min(∆char , ∆Wilson ) given by (34)–(35) below. Then the
single-link spectral gap satisfies

P

λ1,1 ≥

am + dm −

q

2
(dm − am )2 + 4βoff

2

− 4 max ∆hi
rem (m),
m∈[0,7]

(33)

√
p
where am = 83 − δdiag , dm = 6 − V1,∞ , δdiag = CV,HS / 3, βoff = 19/12 CV,HS , and V1,∞ =
√

min( 8 3 3 Ctot,HS , 32
3 xF,∞ ).
1/2

Proof. Setting f = Za eHa /2 ψ, the product rule gives ∇HS (eHa /2 ψ) = eHa /2 (∇HS ψ + 21 (∇HS Ha )ψ)
and ∆HS (eHa /2 ψ) = eHa /2 (∆HS ψ + ⟨∇HS Ha , ∇HS ψ⟩ + 12 (∆HS Ha )ψ + 14 ∥∇HS Ha ∥2 ψ). Substituting
into Aµa (eHa /2 ψ) cancels the drift term identically and yields (32).
For each star hs = − log(Zbg ρs ) (ρs = 1 + xF + xrem ≥ 1 − xtot > 0), ∆HS hs = −∆HS ρs /ρs +
∥∇HS ρs ∥2 /ρ2s . Since ∆HS xF = −λfree
1 xF ,
1
λfree
λfree x2F λfree
xF xrem ∆HS xrem ∥∇HS ρs ∥2
− ∆HS hs = − 1 xF + 1
+ 1
+
−
.
2
2
2 ρs
2
ρs
2ρs
2ρ2s
|

{z

≥0

}

1
1 free
1
2
Dropping the nonnegative excess + 12 λfree
1 xF /ρs ≥ 0 leaves − 2 ∆HS hs − (− 2 λ1 xF ) ≥ − 2 ∆char ,
where
λfree xF,∞ xrem,∞ ∥∆HS xrem ∥∞ (∥∇HS xF ∥∞ + ∥∇HS xrem ∥∞ )2
∆char := 1
+
+
.
(34)
1 − xtot
1 − xtot
(1 − xtot )2
β
2
For the Wilson action, ∆HS Wβ = − 8β
9 (Re Tr U )Wβ + ∥∇HS ( 3 Re Tr U )∥ Wβ . Letting dνs (U ) :=
Q8
−1
Zs
j=1 Wβ (U Sj ) dU , Cauchy–Schwarz yields


β


∆HS Zs ∥∇HS Zs ∥2
8β
−
=
−
E
Re
Tr(U
S
)
+
Var
∇
Re
Tr(U
S
)
ν
1
ν
1
HS
s
s
Zs
Zs2
9
3
2
xF + Ep7 (δF ) + Ep7 (δF δrem )
≥ −λfree
,
1 rinv
ρs

21


where rinv := β/(18cF ). Using the exact identity xF − rinv xF /ρs = (1 − rinv )xF + rinv x2F /ρs +
rinv xF xrem /ρs (witten_wilson_rinv_splitting_identity) and dropping the nonnegative term
rinv x2F /ρs ≥ 0 gives the alternative lower bound − 12 ∆Wilson with
hi (δ 2 ) + E hi (δ δ
xF,∞ xrem,∞ + Ep7
p7 F rem )
F
.
|1 − rinv |xF,∞ + rinv
1 − xtot

!

∆Wilson := λfree
1

(35)

Next, decompose L2 (SU(3), Haar) ⊖ C = H1 ⊕ H≥2 , where H1 = 3 ⊕ 3̄ (Casimir λfree
= 8/3) and
1
free
†
2
H≥2 has Casimir ≥ λ2 = 6. For any unit
√ ψ(U ) = 2 Re Tr(B U ) ∈ H1 (∥B∥HS = 3/2):
• L = 1 diagonal shift δdiag = CV,HS / 3: By N -ality mod 3 and the SU(3) baryon integral
R
†
1
2
†
SU(3) Ui1 j1 Ui2 j2 Ui3 j3 dU = 6 ϵi1 i2 i3 ϵj1 j2 j3 , we have ⟨ψ, V1 ψ⟩ = 3 Re Tr(CV adj(B )). Letting
P
σ1 , σ2 , σ3 be the singular values of B, ∥ adj(B † )∥2HS = σ12 σ22 +σ22 σ32 +σ32 σ12 ≤ 13 ( σj2 )2 = 13 ∥B∥4HS =
√
√
3
3
2
(su3_adjugate_diagonal_shift_ineq),
whence
|⟨ψ,
V
ψ⟩|
≤
∥C
∥
1
V HS 2 = CV,HS / 3.
4
3
p
• Off-diagonal coupling βoff = 19/12 CV,HS : Expanding ∥V1 ψ∥22 via N -ality mod 3 and Wg(12 ) =
1/8, Wg(2) = −1/24 gives, with z := Tr(CV† B) (|z| ≤ ∥CV ∥HS ∥B∥HS ) and |⟨1, V1 ψ⟩|2 = 49 (Re z)2 ,
∥PH≥2 (V1 ψ)∥22 ≤ ∥V1 ψ∥22 − |⟨1, V1 ψ⟩|2
 1
1
5
1
= ∥CV ∥2HS ∥B∥2HS + (Re z)2 −
Tr (CV† B + B † CV )2 − Tr(CV† CV B † B).
2
9
12
6
Because CV† B + B † CV is Hermitian and CV† CV , B † B ⪰ 0, both negative trace terms are ≤ 0;
3
19
2
2
dropping them yields ∥PH≥2 (V1 ψ)∥22 ≤ ( 12 + 95 )∥CV ∥2HS ∥B∥2HS = 19
18 · 2 ∥CV ∥HS = 12 ∥CV ∥HS .
am −βoff
Because −∆HS + V1 on H1 ⊕ H≥2 is bounded below by the 2 × 2 block matrix −β
, Courant–
off dm
Fischer gives (33) (since La ψ0 = 0 on the positive ground state ψ0 = U (1) and λ1,1 is the second
eigenvalue of La , which by minimax is ≥ the lowest eigenvalue of La restricted to C⊥ ).
Self-contained proofs of Taylor–Bennett tilt τg1 and quotient tilt qF . Write Ha =
p
†
H1 + Hrem with H1 (u) = −2 Re Tr(Ctot
u) (∥H1 ∥∞ ≤ H1,∞ = 8xF,∞ , ∥H1 ∥2R ≤ H1,L2 = 2/3 Ctot,HS )
and osc(Hrem ) ≤ Hrem,osc = 8 max(−xtot − log(1 − xtot ) + 2xrem ). Since H1 du = 0, Jensen gives
Za ≥ e− max Hrem , so dµa /du ≤ eHrem,osc e−H1 (u) ≤ eHrem,osc (1 − H1 (u) + ψ2 (H1,∞ )H1 (u)2 ) where
ψ2 (b) := (eb − 1 −R b)/b2 (ψ1 (b) := (eb − 1)/b).
For any unit g ∈ H1R, integrating against g 2 via the
√
2 ) yields
adjugate bound | (−H1 )g 2 du| ≤ Ctot,HS / 3 and Lemma A.1(b) ( H12 g 2 du ≤ C4,4 H1,L
2


√
H1,∞ +Hrem,osc
2 
τg1 := min eHrem,osc 1 + Ctot,HS / 3 + ψ2 (H1,∞ )C4,4 H1,L
.
2 , e

For qF (a, xF,L2 ) bounding ∥g/(1+xF )∥L2 (µa ) /∥g∥2 when |xF | ≤ a < 1, use the exact algebraic identity
3+2xF
3+2xF
1
2
= 1 − 2xF + (1+x
2 xF (quotient_tilt_quadratic_identity) together with (1+x )2 ≤
(1+xF )2
F)
F
3−2a
(1−a)2

on [−a, a] (quotient_tilt_coeff_monotone). Writing dµa /du = c0 eH̄rem −Hrem e−H1 with

H̄rem = (min Hrem + max Hrem )/2, c0 ≤ eHrem,osc , |eH̄rem −Hrem − 1| ≤ eHrem,osc /2 − 1, |e−H1 − 1| ≤
R
x
2
x ∥HS
√
ψ1 (H1,∞ )|H1 |, and | xF g 2 du| ≤ ∥C√
= F,L
gives
3
2
√

s

τg1
3 − 2a H1,∞ +Hrem,osc
qF (a, xF,L2 ) := min
, τg1 + 2eHrem,osc δodd +
e
C4,4 x2F,L2 ,
1−a
(1 − a)2
xF,L2
δodd := √ + (eHrem,osc /2 − 1)C4,2 xF,L2 + eHrem,osc /2 ψ1 (H1,∞ )C4,4 H1,L2 xF,L2 .
2

A.4

!

Two-Weingarten Mop , N -ality, baryon cross-product, and full (r, s) multiindex tables

In the distinct-staple 2D sweep over (m6 , α) ∈ [0, 6] × [−1, 1] (m2 = m26 + 2m6 α + 1), differentiating
hs = − log(Zbg (1 + xF + xrem )) along unit Xy on staple S2 produces the leading L = 1 numerator
22


†
gnum,F (S1 ) = 2 Re Tr(Vmain
S1 ) where Vmain is controlled by the real-symmetric operator Mop =
P
2
Ac I − Bc T6 + 6cF Dc (M6 ⊗ M6 ) acting on S2 Xy , with T6 = 8j=3 Sj ⊗ Sj and

Ac :=

2
2
1 + 81
8 cF (m6 − 6)
,
Zbg

54 2
c
Bc := 8 F ,
Zbg

9

Dc := 8

Zbg − 1
,
2
Zbg

D̃ := 6c2F Dc −

Bc
.
6

8
2
By Cauchy–Schwarz on the 6 rank-one terms, 16 M6 ⊗ M6 ⪯ T6 ⪯
j=3 ∥Sj ∥HS I = 18I,
hi
while ∥M6 ⊗ M6 ∥op = ∥M6 ∥2HS = 3m26 . Hence the spectrum of Mop lies in [Alo
c − 18Bc −
2
hi
2
2
3(−6cF Dc )+ m6,hi , Ac + 3D̃+ m6,hi ], bounding ∥Mop ∥op , and subtracting I replaces Ac 7→ Ac − 1
√
√
(2)
identically. Separating the component enorm parallel to S2 via y2 := |Xy Zbg | ≤ 6 3 c2F m6 1 − α2
q
√
lo,2
gives ∥Vmain ∥HS ≤ 3c2F ∥Mop ∥2op + e2norm + cross, with enorm =
3 y2 /Zbg
and cross =
√
√
√
lo,2
2(y2 /Zbg )(18 3 Bchi + 3 3|6c2F Dc |m26 |α| 1 − α2 ).
Exact N -ality mod 3 (ro6 = 3) and m6 -dependent baryon cross-product bounds.
rest , fixing Tr(U S ) leaves 4 factors (X δ )δ 3 with 24 = 16
(i) For ro6 = 3 pure-F terms in y1,F
1
y F F
(U, U † )-assignments; the N -ality condition 1 + nU − nU † ≡ 0 (mod 3) eliminates 11 of 16
(formalized in Lean 4.36.0 as Theorem 23), leaving
4 terms of type (3, 1) and 1 of type (0, 4),
√
2
5
whose exact L (dS1 ) norm is bounded by 243 34 cF . R
(ii) For the r = 3 baryon term Ibaryon (S1 ) = 27c3F · 2 Re Tr(U S1 ) Tr(U S2 Xy ) Tr(U M6 ) dU =
27 3
= 1) and C = M6 (∥C∥2HS = 3m26 ,
6 cF · 2 Re Tr(S1 (B × C)) with B = S2 Xy (∥B∥
P HS
2
2
∥C∥op ≤ min(36, 3m6 )), where (B × C)ip =
ϵijk ϵpqr Bqj Crk . Passing to the SVD basis
P
B = diag(b1 , b2 , b3 ) ( b2k = 1) leaves ∥B × C∥HS , ∥C∥HS , and ∥C∥op invariant, with |(B ×
C)ip |2 = b2k′ |Cip |2 (i =
̸ p) and |(B × C)ii |2 = |bj1 Cj2 j2 + bj2 Cj1 j1 |2 . Setting xk := bk |Ckk | and
P
P
applying 2(x1 x2 + x2 x3 + x3 x1 ) − x2k ≤ x2k (su3_baryon_cross_product_ineq) yields

P

∥B × C∥2HS ≤ ∥B∥2HS ∥C∥2HS +

3
X

b2k |Ckk |2 ≤ ∥B∥2HS ∥C∥2HS + ∥C∥2op ≤ 3m26 + min(36, 3m26 ).


k=1
√

√

q

3
Multiplying by 27
2/3 = 9 6 6 c3F yields ∥Ibaryon ∥L2 (dS1 ) ≤ 9 6 6 c3F min(36, 3m26 ) + 3m26 .
6 cF ·
Complete multi-index specification of all
remainder sums. Define the Hölder–
R
s
hypercontractive primitives I(f0 ; f, s) (bounding | f0 δFf δrem
dU | via the minimum over Hölder
exponents (1 + f + s, . . . ), Cauchy–Schwarz (2, 2(f + s)), L∞ extraction, and L4 extraction
s ∥
using Theorem 2.1 and Lemma A.1) and P2 (f0 ; f, s) (bounding ∥f0 δFf δrem
L2 analogously). Every
remainder sum implemented in src/verify_su3_multiblock_v2.py is explicitly enumerated in
Table 6.

p

Table 6: Explicit multi-index enumeration of every remainder sum implemented in the pure-stdlib
verifier (no omitted terms).
Quantity

Exact multi-index decomposition over (r, s) or (ro , s)

rest
Zbg

(1)
420·81 4
cF + 105r3 +
8

rest,L
Z1,F

2

(L2 )

42r3

7
3


2(3cF )3 +

P7
√
+ 189 2 c3F +
r =4
o

7
ro


P7


Pr

P7

 

7
r
I(δrem ; r − s, s − 1).
s=1
r
s
(r,s)̸=(3,1)
7
ro
ro
7
ro
min(∥δF ∥rroo +1
min(I(δF ; ro −
s=1
+1 , cF ∥δF ∥2ro ) +
ro
s
ro =2
(ro ,s)̸=(2,1)
r=5

7
r

∥δF ∥rr +

r=3

P

∞,∇,∆
Z1,rem

s, s), cF P2 (1; ro − s, s)).
P7 Pro
2
(•)
(•)
Minimum of ΨL
7 -factored product and 7B0 B0,rem + 21r3 +
r =2

rest
ybg

(•) ∈ {0, ∇, ∆}.
P6
√
(dF )
(dR)
DT + y ST + 6B
ybg,4
+ 15r3
+ 135 6 c3F +
1,rem B0,rem + 30r3
bg,4
r
ro6 =2

rest,L
y1,F

2

s=0
(ro ,s)̸=(2,0)

o

P6

Pro6

 r 
6
o6

s=1
(2,1) excl.

ro6

2

(dF,L2 )

s

I(XδF ; ro6 − s, s) +
(dR,L2 )

Pro6

P6
ro6 =2


P

o6 =4

s=0
(2,0) excl.

7
ro


 ro 
s


6
I(XδF ; ro6 , 0) +
ro6
6
ro6
I(Xδrem ; ro6 − s, s).
ro6
s


P6
6
min(I(XδF ; ro6 +
ro6 =3 ro6
P6
Pro6 6  ro6 
√
1, 0), cF P2 (XδF ; ro6 , 0), 1ro6 =3 243 34 c5F ) +
min(I(XδF ; ro6 − s +
s
ro6 =2  s=1 ro6
P6
Pro6
6
r
ST
L
y1,F,4
+ Ibaryon
+ 6(r3

+ r3

1, s), cF P2 (XδF ; ro6 − s, s)) +

ro6 =1

(•)

I(δrem ; ro − s, s) for

)+

s=0
(1,0) excl.

o6

ro6

23

s

min(I(Xδrem ; ro6 − s + 1, s), cF P2 (Xδrem ; ro6 − s, s)).


References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de Probabilités
XIX, Lecture Notes in Mathematics, 1123:177–206, 1985.
[2] Itzhak Bars and Frederic Green. Complete integration of U(N ) lattice gauge theory in a large-N
limit. Physical Review D, 20(12):3311–3330, 1979.
[3] Richard C. Brower, Paolo Rossi, and Chung-I Tan. The external field problem for QCD. Nuclear
Physics B, 190(4):699–718, 1981.
[4] Benoît Collins and Piotr Śniady. Integration with respect to the Haar measure on unitary,
orthogonal and symplectic groups. Communications in Mathematical Physics, 264(3):773–795,
2006.
[5] Persi Diaconis and Mehrdad Shahshahani. On the eigenvalues of random matrices. Journal of
Applied Probability, 31A:49–62, 1994.
[6] Michael R. Douglas and Vladimir A. Kazakov. Large N phase transition in continuum QCD2 .
Physics Letters B, 319(1–3):219–230, 1993.
[7] Lluis Eriksson. Disjoint 16-link star-block (b16 ) heat-bath Stein contraction, exact low-rank
Witten–Laplacian gaps, and anisotropic infinite-volume mass gap beyond the single-link ceiling
on four-dimensional d4 . AIRR Preprint ARR-2026-4W6R86Q70Y8NZT8C, 2026.
[8] Lluis Eriksson. Zero-box constructive infinite-volume mass gap and Gibbs uniqueness beyond
the Douglas–Kazakov coupling γdk = 1/π 2 simultaneously for SU(2) through SU(10) on fourdimensional d4 . AIRR Preprint ARR-2026-6MD4VY7H669NKAS6, 2026.
[9] Pietro Menotti and Enrico Onofri. The action of SU(N ) lattice gauge theory in terms of the
heat kernel on the group manifold. Nuclear Physics B, 190(2):288–300, 1981.
[10] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[11] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
[12] Bogusław Zegarliński. The strong decay to equilibrium for the stochastic dynamics of unbounded
spin systems on a lattice. Communications in Mathematical Physics, 175(2):401–432, 1996.

24
