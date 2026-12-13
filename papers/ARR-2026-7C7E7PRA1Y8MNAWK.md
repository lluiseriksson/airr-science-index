# Machine-Checked Finite-SU(2) Trace-Skein Closure for Makeenko-Migdal Crossing Terms: Pauli-Fierz Separation, Oriented Four-Branch Universality, All-Order Skein Trees, Spin-j Closure, and Fricke-Vogt Trace Algebra

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7C7E7PRA1Y8MNAWK/](https://airr.science/papers/ARR-2026-7C7E7PRA1Y8MNAWK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7C7E7PRA1Y8MNAWK/ARR-2026-7C7E7PRA1Y8MNAWK-v2.pdf](https://airr.science/papers/ARR-2026-7C7E7PRA1Y8MNAWK/ARR-2026-7C7E7PRA1Y8MNAWK-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7C7E7PRA1Y8MNAWK` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, SU(2), Makeenko-Migdal equation, trace-skein closure, Pauli-Fierz identity, two-dimensional Yang-Mills, Wilson loop, Chebyshev polynomials, Clebsch-Gordan, Fricke-Vogt trace algebra, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 5.33/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267c7e7pra1y8mnawk.v2](https://n2t.net/ark:/77985/a1arr20267c7e7pra1y8mnawk.v2)

## How to Cite

> Lluis Eriksson (2026). Machine-Checked Finite-SU(2) Trace-Skein Closure for Makeenko-Migdal Crossing Terms: Pauli-Fierz Separation, Oriented Four-Branch Universality, All-Order Skein Trees, Spin-j Closure, and Fricke-Vogt Trace Algebra. AIRR.SCIENCE, ARR-2026-7C7E7PRA1Y8MNAWK (v2). https://airr.science/papers/ARR-2026-7C7E7PRA1Y8MNAWK/

```bibtex
@article{arr_2026_7c7e7pra1y8mnawk,
  author  = {Lluis Eriksson},
  title   = {{Machine-Checked Finite-SU(2) Trace-Skein Closure for Makeenko-Migdal Crossing Terms: Pauli-Fierz Separation, Oriented Four-Branch Universality, All-Order Skein Trees, Spin-j Closure, and Fricke-Vogt Trace Algebra}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7C7E7PRA1Y8MNAWK (v2)},
  url     = {https://airr.science/papers/ARR-2026-7C7E7PRA1Y8MNAWK/},
}
```

## Abstract

In two-dimensional Yang-Mills theory at finite rank N, the Makeenko-Migdal loop equation replaces a local area variation at a self-intersection by a Lie-algebraic contraction that generally couples single-trace Wilson loops to products of multiple traces. For SU(2), this multitrace obstruction closes linearly on single fundamental traces, yet the closure is normalization-sensitive: passing from u(2) to traceless su(2) introduces a finite-rank 1/4 correction that cannot be omitted. This second version substantially expands and replaces the earlier Mathlib-dependent sketch of ARR-2026-7C7E7PRA1Y8MNAWK with a completely self-contained, standalone zero-Mathlib Lean 4.36.0 formalization (38 audited theorems importing only Init.Grind.Ring, compiled with -DwarningAsError=true, 0 sorry, 0 native_decide, and axioms strictly within [propext, Classical.choice, Quot.sound]), corroborated by an AST-audited zero-float exact rational/symbolic Python/SymPy suite (6 suites, 7/7 pytest -W error) in public MIT repository https://github.com/lluiseriksson/su2-trace-skein-makeenko-migdal-v2 (tag v1.0.0). Working over an arbitrary field F of characteristic 0 (with real inequalities specialized to F = R), we establish five interconnected algebraic pillars: (1) concrete M_2(F[i]) Pauli-Fierz algebra separating U(2) from SU(2), both same-loop splitting and two-loop joining contractions, their 1:4 Casimir synergy -(3/4) tau(AB), and a nonlinear all-N >= 3 involutive impossibility theorem with exact defect Delta_N = 8(N-2)/N^2 > 0 ruling out any function Phi(gh, gh^{-1}) reproducing tau_N(g) tau_N(h); (2) explicit separation of the det=1 (SL_2) Cayley-Hamilton skein from unitarity (SU(2)), single-crossing closure for both splitting and joining, exact orientation-chirality shift (1/4)(W(gh)-W(gh^{-1})), and a universal oriented four-branch interface closed under all 16 branch orientations, basepoint conjugation, strand swap, strand reversal, and global inversion; (3) all-order multitrace skein trees R(g; h_1,...,h_m) = W(g) prod W(h_r) realizing the exact uniform 2^{-m} signed-word measure with non-abelian swap invariance and multi-crossing spectator closure; (4) higher-representation spin-j closure via all-n winding Chebyshev identities W(g^n)=T_n(W(g)), all-(n,m) Clebsch-Gordan character multiplication U_n U_m = sum U_{n+m-2r}, exact SO(3) adjoint Fierz identity sum L_j M L_j = M^T - Tr(M)I_3, proof that the adjoint crossing contraction fails to close inside the SO(3) sector on (R(gh), R(gh^{-1})) (involutive defect 8) yet closes linearly on five fundamental single traces; and (5) 2- and 3-generator Fricke-Vogt character-algebra closure, including 1 - W(ghg^{-1}h^{-1}) = 2||g x h||^2 and the exact 3-generator Fricke quartic syzygy with discriminant 4 det(g,h,k)^2. We do not claim a formal derivation of the analytic Yang-Mills area-derivative Makeenko-Migdal equation or planar loop embedding certification.

## Full Text

AIRR.SCIENCE · ARR-2026-7C7E7PRA1Y8MNAWK v2 [Mathematical Physics] 8 Dec 2026

Machine-Checked Finite-SU(2) Trace-Skein Closure
for Makeenko–Migdal Crossing Terms: Pauli–Fierz
Separation, Oriented Four-Branch Universality,
All-Order Skein Trees, Spin-j Closure, and
Fricke–Vogt Trace Algebra
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

8 December 2026
AIRR.SCIENCE Record ARR-2026-7C7E7PRA1Y8MNAWK (Version 2)
Public MIT Artifact: github.com/lluiseriksson/su2-trace-skein-makeenko-migdal-v2 (tag
v1.0.0)

Abstract
In two-dimensional Yang–Mills theory at finite rank N , the Makeenko–Migdal loop
equation replaces a local area variation at a self-intersection by a Lie-algebraic contraction
that generally couples single-trace Wilson loops to products of multiple traces. For SU(2),
this multitrace obstruction closes linearly on single fundamental traces, yet the closure
is normalization-sensitive: passing from u(2) to traceless su(2) introduces a finite-rank
1/4 correction that cannot be omitted. This second version substantially expands and
replaces the earlier Mathlib-dependent sketch of ARR-2026-7C7E7PRA1Y8MNAWK with a
completely self-contained, standalone zero-Mathlib Lean 4.36.0 formalization (38 audited
theorems importing only Init.Grind.Ring, compiled with -DwarningAsError=true,
0 sorry, 0 native_decide, and axioms strictly within [propext, Classical.choice,
Quot.sound]), corroborated by an AST-audited zero-float exact rational/symbolic Python/SymPy
suite (6 suites, 7/7 pytest -W error). Working over an arbitrary field F of characteristic
0 (with real inequalities specialized to F = R), we establish five interconnected algebraic
pillars: (1) concrete M2 (F [i]) Pauli–Fierz algebra separating U(2) from SU(2), both
P3
same-loop splitting ( j=1 τ (AXj BXj ) = −τ (A)τ (B) + 14 τ (AB)) and two-loop joining
P3
( j=1 τ (AXj )τ (BXj ) = 14 τ (A)τ (B) − 14 τ (AB)) contractions, their 1:4 Casimir synergy
− 34 τ (AB), and a nonlinear all-N ≥ 3 involutive impossibility theorem with exact defect
∆N = 8(N − 2)/N 2 > 0 ruling out any function Φ(gh, gh−1 ) reproducing τN (g)τN (h);
(2) explicit separation of the det = 1 (SL2 ) Cayley–Hamilton skein from unitarity
(SU(2)), single-crossing closure for both splitting (− 14 W (gh) − 21 W (gh−1 )) and joining
(− 81 W (gh)+ 18 W (gh−1 )), exact orientation-chirality shift 14 (W (gh)−W (gh−1 )), and a universal oriented four-branch interface closed under all 16 branch orientations, basepoint conjugation, strand swap, strand reversal,
and global inversion; (3) all-order multitrace skein
Qm
trees R(g; h1 , . . . , hm ) = W (g) r=1 W (hr ) realizing the exact uniform 2−m signed-word
measure with non-abelian swap invariance and multi-crossing spectator closure; (4) higherrepresentation spin-j closure via all-n winding Chebyshev identities W (g n ) = Tn (W (g)),
Pmin(n,m)
all-(n, m) Clebsch–Gordan character
multiplication Un Um = r=0
Un+m−2r , exact
P
SO(3) adjoint Fierz identity j Lj M Lj = M T − Tr(M )I3 , proof that the adjoint crossing contraction fails to close inside the SO(3) sector on (R(gh), R(gh−1 )) (involutive
defect 8) yet closes linearly on five fundamental single traces; and (5) 2- and 3-generator
Fricke–Vogt character-algebra closure, including the commutator cross-product identity

1


1 − W (ghg −1 h−1 ) = 2∥⃗g × ⃗h∥2 and the exact 3-generator Fricke quartic syzygy with
discriminant 4 det(⃗g , ⃗h, ⃗k)2 . The foundational matrix, Chebyshev, and Fricke–Vogt identities are classical; the contribution is a unified, publicly reproducible, kernel-checked
normalization and closure bridge with explicit claim boundaries. We do not claim a
formal derivation of the analytic Yang–Mills area-derivative Makeenko–Migdal equation
or planar loop embedding certification.

1

Introduction and Claim Boundary

Makeenko and Migdal [12] showed that local area variations of Wilson loop expectations in
two-dimensional Yang–Mills theory obey a differential equation governed by Lie-algebraic
generator insertions at transverse self-intersections. Rigorous mathematical proofs on the
plane and on compact surfaces were subsequently developed by Lévy [11] and by Driver,
Hall, Kemp, and Gabriel [2, 1]. At finite rank N , the generator contraction on a single
self-intersecting loop yields a product of two Wilson traces, obstructing linearity unless one
passes to the large-N master field where expectations factorize.
Rank two is structurally exceptional. Because every 2 × 2 determinant-one matrix satisfies
the quadratic Cayley–Hamilton relation h + h−1 = Tr(h)I2 , products of fundamental SU(2)
Wilson traces collapse linearly to sums of single traces. Kazakov and Zheng [10] exploit this
mechanism in their finite-N lattice Yang–Mills bootstrap. Yet translating this observation into
a machine-checked formal interface exposes subtle normalization and representation-theoretic
interactions:
1. Traceless su(2) vs. u(2) contraction: removing the central generator X0 = 2i I2 introduces
an exact +1/4 finite-rank correction in the Fierz identity ( N12 for SU(N )). Dropping
it converts the SU(2) crossing term into the U(2) term and destroys the exact ratio
(−1/4, −1/2) between direct and reversed reconnections.
2. Splitting vs. joining contractions: loop dynamics requires both the same-loop splitting
P
P
contraction 3j=1 τ (gXj hXj ) and the two-loop fusion (joining) contraction 3j=1 τ (gXj )τ (hXj ).
Both close linearly on span{W (gh), W (gh−1 )}, and their 1:4 combination eliminates
W (gh−1 ) to recover the fundamental Casimir − 43 W (gh).
3. Sharp rank and representation boundaries: why does single-trace closure fail both for
SU(N ) at every N ≥ 3 and inside the adjoint (SO(3)) sector of SU(2) itself? We
show both obstructions arise from the same involutive fiber mechanism: non-central
involutions satisfy g 2 = I while shifting the trace product away from the identity
value, ruling out any functional (linear or nonlinear) of (gh, gh−1 ) alone. Remarkably,
however, the SU(2) adjoint crossing contraction does close linearly once lifted back to
five fundamental single traces.
4. All-order and character-variety closure: iterating the binary skein produces an exact
uniform 2−m measure over 2m signed words with non-abelian permutation symmetry,
while Fricke–Vogt syzygies reduce arbitrary 2- and 3-generator trace words to low-degree
algebraic coordinates governed by exact cross-product and triple-product discriminants.

1.1

Relation to Version 1 and the Companion SU(2) Corpus

Version 1 of ARR-2026-7C7E7PRA1Y8MNAWK [7] presented an 11-declaration Mathlib-dependent
sketch without a public source repository. This Version 2 completely rebuilds the formalization
in standalone zero-Mathlib Lean 4.36.0 (38 audited theorems) in a public MIT repository with
green continuous integration and a zero-float SymPy verification suite, adding splitting–joining
synergy, all-N ≥ 3 nonlinear impossibility, full four-branch crossing symmetries and chirality,
2


Mathematical Claim

Status

Artifact Evidence / Boundary

Pauli algebra, U(2) vs. SU(2) Fierz,
splitting, joining, 1:4 Casimir synergy
Faithful Φ : SU(2)(F ) → M2 (F [i]),
SL2 vs. SU(2) skein, splitting/joining
closure, chirality
All-N ≥ 3 involutive defect ∆N =
8(N −2)
̸= 0 & nonlinear SU(3) imN2
possibility
Oriented 4-branch closure (16 orientations) & gauge/swap/reversal/inversion laws
All-order skein tree, 2m uniform
signed-word measure, swap & spectator closure
Chebyshev W (g n ) = Tn (W (g)),
winding χn , all-(n, m) Clebsch–
Gordan, SO(3) adjoint Fierz, 5-term
closure & obstruction
Fricke–Vogt 2-gen commutator,
cross-product norm, 3-gen quartic
syzygy
Analytic area-derivative Makeenko–
Migdal equation & embedded planar
loop geometry

Lean 4.36.0
SymPy

+

Lean 4.36.0
SymPy

+

Lean 4.36.0
SymPy

+

Lean 4.36.0
SymPy

+

Lean 4.36.0
SymPy

+

Lean 4.36.0
SymPy

+

Lean 4.36.0
SymPy

+

Not claimed

Theorems
1–9
(pauli_*,
u2_fierz_matrix,
su2_fierz_matrix, su2_pauli_*) over arbitrary
char-0 field F .
Theorems
10–15
(su2_toMat2_homomorphism,
sl2_cayley_hamilton_skein, su2_makeenko_migdal_*,
su2_crossing_chirality_asymmetry).
Theorem 16 (sun_involutive_closure_impossibility_allN)
in Lean; explicit SU(N ) Fierz for N = 2, 3, 4, 5 and
non-diagonal SU(3) witness in SymPy.
Theorems 17–22 (fourBranch_*); 16/16 rational orientation table in Suite 3.
Theorems
23–27
(wilsonProductExpansion_*,
skeinWords_*, multiCrossing_*); depths m ≤ 5
& S4 check in Suite 4.
Theorems
28–34
(wilson_pow_eq_chebyshevT,
chebyshevU_*,
so3_adjoint_*,
su2_adjoint_*);
n, m ≤ 6 CG & higher-spin reductions in Suite 5.
Theorems 35–38 (fricke_vogt_*, fricke_3gen_*); real
nonnegativity 1−W ([g, h]) ≥ 0 holds over F = R (prose
corollary).
Requires heat-kernel analysis, continuum holonomy
fields, and geometric crossing certification (outside algebraic scope).

Table 1: Claim-boundary ledger for ARR-2026-7C7E7PRA1Y8MNAWK (v2). All 38 Lean declarations are kernel-checked with zero Mathlib dependencies and zero non-standard axioms.
the explicit 2m -leaf signed-word measure with spectator closure, all-spin Chebyshev/Clebsch–
Gordan and SO(3) adjoint closure/obstruction, and 2-/3-generator Fricke–Vogt syzygies.
Within the broader AIRR.SCIENCE machine-checked SU(2) Yang–Mills corpus, this paper
is strictly modular and non-duplicative: it consumes no heat-kernel integration, Haar measure,
or differential flows from the companion papers on Weyl integration and the simple-loop
area law [3], combinatorial disk cellulations [4], Haar integration by parts and two-generator
transfer [8], finite-edge crossing Ward identities [6], compensated-flow Haar/differential
descent [9], or extended gauge invariance and two-petal orbit collapse [5]. Instead, it provides
the self-contained algebraic trace-skein closure engine—covering fundamental splitting, twoloop joining, arbitrary spectator products, spin-j/adjoint representations, and Fricke–Vogt
character relations—that any analytic Makeenko–Migdal producer can invoke directly.

1.2

Exact Claim-Boundary Ledger

Table 1 states the exact verification status and boundary of every claim in this manuscript.

2

Pauli–Fierz Algebra, Splitting–Joining Synergy, and AllN ≥ 3 Impossibility

Let F be an arbitrary field of characteristic 0, and let F [i] = {x+yi : x, y ∈ F, i2 = −1} be its
formal quadratic extension with conjugation x + yi = x − yi. Denote by M2 (F [i]) the algebra
of concrete 2 × 2 matrices over F [i], equipped with conjugate transpose (A∗ )pq = Aqp , trace
Tr(A) = A00 +A11 , normalized trace !
τ (A) = 12 Tr(A), determinant det(A) = A00 A11 −A01 A10 ,
A11 −A01
and adjugate Aadj =
. When F = R, F [i] = C and M2 (F [i]) = M2 (C).
−A10 A00
Definition 2.1 (Normalized Pauli and u(2) generators). Define the three traceless antiHermitian su(2) basis matrices X1 , X2 , X3 ∈ M2 (F [i]) and the central u(2) direction X0 ∈
3


M2 (F [i]) by
!

i 1 0
X0 =
,
2 0 1

1 0 1
X2 =
,
2 −1 0

!

!

i 0 1
X1 =
,
2 1 0

!

i 1 0
X3 =
,
2 0 −1

(1)

together with the invariant bilinear form ⟨A, B⟩ := 2 Tr(A∗ B).
Note that Xj = 2i σj for the standard Pauli matrices σ1 , σ2 , σ3 , and that X1 X2 = − 12 X3
yields the left-handed commutation convention [X1 , X2 ] = −X3 (cyclic).
Theorem 2.2 (Normalized Pauli algebra and Casimir separation; Lean Thms. 1–4). Over
any characteristic-0 field F :
(i) Xj∗ = −Xj for j ∈ {0, 1, 2, 3}, Tr(X1 ) = Tr(X2 ) = Tr(X3 ) = 0, and τ (X0 ) = i/2.
(ii) [X1 , X2 ] = −X3 , [X2 , X3 ] = −X1 , and [X3 , X1 ] = −X2 .
(iii) ⟨Xj , Xk ⟩ = 2 Tr(Xj∗ Xk ) = δjk for all j, k ∈ {0, 1, 2, 3}.
(iv)

P3
3
2
2
j=1 Xj = − 4 I2 (fundamental su(2) Casimir), whereas
j=0 Xj = −I2 (u(2) Casimir).

P3

Proof. Direct entrywise matrix computation over F [i] using i2 = −1 and 2 ̸= 0 in characteristic
0. In particular, Xj2 = − 41 I2 for each j ∈ {0, 1, 2, 3}, so summing over j = 1, 2, 3 gives − 34 I2
while including X0 gives −I2 .
Theorem 2.3 (U(2) vs. SU(2) Fierz, splitting/joining contractions, and Casimir synergy;
Lean Thms. 5–9). For all matrices A, B ∈ M2 (F [i]):
3
X

Xj BXj = −τ (B)I2 ,

j=0
3
X

τ (AXj BXj ) = −τ (A)τ (B),

j=0

3
X

1
Xj BXj = −τ (B)I2 + B,
4
j=1

(2)

3
X

1
τ (AXj BXj ) = −τ (A)τ (B) + τ (AB),
4
j=1

3
X

1
1
τ (AXj )τ (BXj ) = τ (A)τ (B) − τ (AB),
4
4
j=1
3
X

τ (AXj BXj ) + 4

j=1

Proof. Expanding B =

(4)

3
X

3
τ (AXj )τ (BXj ) = − τ (AB).
4
j=1
!

(3)

(5)
!

b00 b01
b
b
gives X0 BX0 = − 41 B, X1 BX1 = − 41 11 10 , X2 BX2 =
b10 b11
b01 b00

!

!

−b11 b10
−b00 b01
, and X3 BX3 = 14
. Adding all four yields − 12 (b00 + b11 )I2 =
b01 −b00
b10 −b11
−τ (B)I2 , and subtracting X0 BX0 = − 14 B yields the su(2) identity (2). Left-multiplying by
A and applying τ gives (3). For (4), expand A in the orthogonal basis {I2 , X1 , X2 , X3 } via
P
τ (Xj Xk ) = − 41 δjk : A = τ (A)I2 − 4 3j=1 τ (AXj )Xj , so multiplying by B and taking τ gives
P
τ (AB) = τ (A)τ (B) − 4 3j=1 τ (AXj )τ (BXj ), proving (4). Adding (3) to 4 times (4) cancels
±τ (A)τ (B) identically and gives (5).
1
4

Equation (3) governs the splitting contraction at a same-loop self-intersection, while (4)
governs the joining (two-loop fusion) contraction when two distinct loops share a differentiated
edge. Equation (5) shows that the 1:4 combination of splitting and joining contractions
eliminates the double-trace term τ (A)τ (B) even before invoking det = 1.
4


Rank N

dim su(N )

Fundamental Casimir

Traceless Fierz Term

−2)
Involutive Defect ∆N = 8(N
N2

2
3
4
5
6

3
8
15
24
35

−3/4
−8/9
−15/16
−24/25
−35/36

1/4
1/9
1/16
1/25
1/36

0 (exact closure)
8/9 (non-diag. witness: τ3 = −1/3)
1 (global peak)
24/25
8/9

Table 2: Exact rank-N Casimir, traceless Fierz 1/N 2 correction, and nonlinear involutive
closure defect ∆N (exact zero-float Suite 1; Figure 1(b)).

2.1

Rank-N Generalization and Nonlinear All-N ≥ 3 Impossibility

For general SU(N ) (N ≥ 2) equipped with the normalized trace τN (A) = N1 Tr(A) and an
2 −1
orthonormal anti-Hermitian basis {Ta }N
⟨X, Y ⟩N := N Tr(X ∗ Y ) = δab
a=1 of su(N ) satisfyingP
(equivalently Tr(Ta Tb ) = − N1 δab ), the completeness identity a (Ta )ij (Ta )kl = − N1 (δil δjk −
P 2
1
N 2 −1
a Ta = − N 2 IN ,
N δij δkl ) gives
2 −1
NX

τN (ATa BTa ) = −τN (A)τN (B) +

a=1
2 −1
NX

τN (ATa )τN (BTa ) =

a=1

1
τN (AB),
N2

(6)

1
1
τN (A)τN (B) − 2 τN (AB),
2
N
N

(7)

explicitly verified symbolically in our zero-float SymPy Suite 1 for N ∈ {2, 3, 4, 5} (Table 2).
Why does single-trace closure on (gh, gh−1 ) break immediately for every N ≥ 3? The
obstruction is far stronger than failure of a specific linear skein ansatz: τN (g)τN (h) does not
even factor as a nonlinear function of (gh, gh−1 ).
Theorem 2.4 (All-N ≥ 3 involutive closure impossibility; Lean Thm. 16 & SymPy Suite
1). Let N ≥ 3 be an integer and let g0 := diag(−1, −1, 1, . . . , 1) ∈ SO(N ) ⊂ SU(N ). Then
−1
g02 = IN , g0−1 = g0 , and (g0 g0 , g0 g0−1 ) = (IN , IN ) = (IN IN , IN IN
), while the trace product
shifts by the strictly positive rational defect
∆N := τN (IN ) − τN (g0 ) = 1 −
2

2


N −4
N

2

=

8(N − 2)
>0
N2

(∀N ≥ 3).

(8)

Consequently, for every N ≥ 3, there exists no function Φ : SU(N ) × SU(N ) → C (linear or nonlinear) such that τN (g)τN (h) = Φ(gh, gh−1 ) for all g, h ∈ SU(N ), nor any
function Ψ(gh, gh−1 ) reproducing the splitting or joining contractions. In Lean 4.36.0,
−2)
sun_involutive_closure_impossibility_allN proves both ∆N = 8(N
̸= 0 for every
N2
N ≥ 3 over any char-0 field F and the explicit nonlinear non-existence ¬∃Φ : Mat3 (F )2 → F
on concrete SO(3) ⊂ SU(3).
Proof. Since g0 has two eigenvalues equal to −1 and N − 2 eigenvalues equal to +1,
det(g0 ) = (−1)2 = 1, g0∗ g0 = IN , g02 = IN , and τN (g0 ) = NN−4 . Evaluating any putative
identity τN (g)τN (h) = Φ(gh, gh−1 ) at (IN , IN ) and (g0 , g0 ) forces 1 = Φ(IN , IN ) =
contradicting 1 −


N −4
N

2


N −4
N

2

,

−2)
= 8(N
> 0 for N ≥ 3. For the splitting contraction, evaluating
N2

at (IN , IN ) vs. (g0 , g0 ) shifts −τN (g)τN (h) + N12 τN (gh) by +∆N ̸= 0 (and shifts the joining
contraction by −∆N /N 2 ̸= 0). At N = 2, g0 = −I2 is central and ∆2 = 0, matching exact
closure.

5


(b) Rank-N Nonlinear Closure Obstruction

(a) Oriented 4-Branch Crossing & Dual Single-Trace Closure

= u0ε0

H1

1.0

Splitting Contraction (Same-Loop)
∑τ(gCXjhCXj) = − 14 W(r + ) − 12 W(r − )

= u1

ε1

j

Exact rational magnitude

H0

Joining Contraction (Two-Loop Fusion)
∑τ(gCXj)τ(hCXj) = − 18 W(r + ) + 18 W(r − )

Xj

j

H3

= u3ε3

H2

= u2ε2

Strands: gC = H0H2, hC = H1H3
Reconnections: r + = gChC, r − = gChC−1

ΔN vs. 1/N 2

Involutive closure defect ΔN = 8(NN−2 2)
Traceless Fierz correction 1/N 2
SU(4) peak: Δ4 = 1

Casimir Synergy (1 : 4 Cancellation)
Split + 4Join = − 34 W(r + )

0.8

(3): Δ3 = 8/9

SU

0.6
0.4
0.2

(2) Δ = 0

SU : 2
(exact closure)

0.0
2

3

4

5

6

7

8

9

Special unitary rank N in SU(N)

10

11

12

Figure 1: (a) Universal oriented four-branch crossing interface with both splitting and joining
single-trace closures and their 1:4 Casimir synergy. (b) Exact rank-N involutive closure defect
∆N = 8(N − 2)/N 2 versus the traceless Fierz correction 1/N 2 , showing the unique vanishing
∆2 = 0 at SU(2) and the global peak ∆4 = 1.

3

SL2 vs. SU(2) Skein Boundary, Single-Crossing Closure, and
Chirality

To make the algebraic dependency structure completely transparent, we separate the
determinant-one Cayley–Hamilton skein (which holds on all of SL2 (F [i]) without unitarity)
from the real-valuedness and inversion invariance W (g −1 ) = W (g) ∈ F (which follow from
the concrete unitary realization of SU(2)(F )).
Definition 3.1 (Concrete SU(2)(F ) and faithful unitary embedding Φ). Define SU(2)(F ) :=
{(a, b, c, d) ∈ F 4 : a2 + b2 + c2 + d2 = 1} with group law
(a, b, c, d) · (a′ , b′ , c′ , d′ ) := aa′ − bb′ − cc′ − dd′ , ab′ + ba′ − cd′ + dc′ ,
ac′ + ca′ − db′ + bd′ , ad′ + da′ − bc′ + cb′ ,


(9)

inverse (a, b, c, d)−1 = (a, −b, −c, −d), normalized fundamental Wilson observable W (a, b, c, d) :=
a ∈ F , and matrix embedding Φ : SU(2)(F ) → M2 (F [i]) given by
!

Φ(a, b, c, d) := aI2 + 2bX1 + 2cX2 + 2dX3 =

a + di c + bi
.
−c + bi a − di

(10)

Theorem 3.2 (Faithful homomorphism and SL2 /SU(2) skein separation; Lean Thms. 10–12).
Over any characteristic-0 field F :
(i) Φ(1) = I2 , Φ(gh) = Φ(g)Φ(h), Φ(g −1 ) = Φ(g)∗ , det Φ(g) = 1, Φ(g)Φ(g)∗ = I2 , and
τ (Φ(g)) = W (g) ∈ F .
(ii) ( SL2 Cayley–Hamilton skein, requiring only det B = 1): For all A, B ∈ M2 (F [i]) with
det B = 1,
B + B adj = 2τ (B)I2 ,

BB adj = I2 ,

τ (A)τ (B) =


1
τ (AB) + τ (AB adj ) . (11)
2

(iii) ( SU(2) fundamental skein and class-function laws): For all g, h, v ∈ SU(2)(F ),

1
W (gh) + W (gh−1 ) ,
2
−1
W (g ) = W (g),
W (gh) = W (hg),

W (g)W (h) =

6

(12)
W (vgv −1 ) = W (g).

(13)


Proof. Part (i) follows by expanding the 2 × 2 matrix products and checking det Φ(a, b, c, d) =
a2 + b2 + c2 + d2 = 1. Part (ii) expands B + B adj = (b00 + b11 )I2 = 2τ (B)I2 directly, leftmultiplies by A, and applies τ . Part (iii) evaluates W (gh) + W (gh−1 ) = 2ga ha = 2W (g)W (h)
directly in unit-quaternion coordinates; conjugation invariance uses va2 + vb2 + vc2 + vd2 = 1.
Theorem 3.3 (Single-crossing splitting and joining closure, and chirality asymmetry; Lean
Thms. 13–15). For all g, h ∈ SU(2)(F ):
1
1
1
W (g)W (h) − W (gh) = W (gh) + W (gh−1 ),
4
4
2
3
X

1
1
τ Φ(g)Xj Φ(h)Xj = − W (gh) − W (gh−1 ),
4
2
j=1
3
X


1
1
τ Φ(g)Xj τ Φ(h)Xj = − W (gh) + W (gh−1 ).
8
8
j=1

(14)
(15)
(16)

Moreover, whereas the binary skein product W (g)W (h) is symmetric under h 7→ h−1 , the
finite-SU(2) splitting contraction is strictly chiral:
3
X
j=1

τ Φ(g)Xj Φ(h)Xj −


3
X

τ Φ(g)Xj Φ(h−1 )Xj =


j=1


1
W (gh) − W (gh−1 ) .
4

(17)

7
At the exact rational witness g0 = h0 = ( 35 , 45 , 0, 0) ∈ SU(2)(Q), we have W (g02 ) = − 25
,
43
11
8
W (I2 ) = 1, splitting values − 100 versus − 100 , and nonzero chirality shift − 25 ̸= 0.

Proof. Substitute W (g)W (h) = 12 W (gh) + 12 W (gh−1 ) into Theorem 2.3 via the homomorphism Φ, collecting 12 − 41 = 14 for (14)–(15) and 14 · 12 − 14 = − 18 for (16). Subtracting (15) at
(g, h−1 ) from (g, h) yields (− 14 + 12 )W (gh) + (− 12 + 14 )W (gh−1 ) = 14 (W (gh) − W (gh−1 )).
Remark 3.4 (Pointwise closure and expectation linearity). When F = R, equations (14)–(16)
hold pointwise on SU(2) × SU(2). Therefore, for any finite signed or probability measure
µ on a lattice or loop space on which the holonomy words are measurable and bounded
(|W (·)| ≤ 1), taking expectations commutes with (14)–(16) with no probabilistic factorization
hypothesis.

4

Universal Oriented Four-Branch Crossing Interface and
Symmetries

To decouple local word bookkeeping from downstream analytic or geometric layers, we package
the local crossing data into a quantified four-branch structure C = (u0 , u1 , u2 , u3 ; ϵ0 , ϵ1 , ϵ2 , ϵ3 ) ∈
ϵ
SU(2)(F )4 × {+1, −1}4 . Setting Hj := ujj , the two opposite-strand holonomies are gC :=
H0 H2 and hC := H1 H3 , and the two local reconnections are r+ (C) := gC hC (direct) and
r− (C) := gC h−1
C (reversed).
We equip this interface with four canonical crossing transformations:
• Basepoint gauge conjugation Gv (C): uj 7→ vuj v −1 for v ∈ SU(2)(F ), preserving all ϵj .
• Strand swap S(C): (u0 , u1 , u2 , u3 ; ϵ0 , ϵ1 , ϵ2 , ϵ3 ) 7→ (u1 , u0 , u3 , u2 ; ϵ1 , ϵ0 , ϵ3 , ϵ2 ), exchanging
(gC , hC ) 7→ (hC , gC ).
• Second-strand reversal RB (C): (u0 , u3 , u2 , u1 ; ϵ0 , −ϵ3 , ϵ2 , −ϵ1 ), mapping (gC , hC ) 7→
(gC , h−1
C ).

7


Orientations (ϵ0 , ϵ1 , ϵ2 , ϵ3 )

W (r+ )

W (r− )

Pauli Splitting

Pauli Joining

(+, +, +, +)
(+, +, +, −)
(+, +, −, +)
(+, +, −, −)

−62/147
334/735
34/105
26/735

2/7
−158/245
−6/245
94/245

−11/294
307/1470
−101/1470
−59/294

13/147
−101/735
−32/735
32/735

Table 3: Exact rational four-branch crossing outputs on four representative orientations out
of the 16 exhaustively verified in zero-float Suite 3.
• Global orientation reversal I(C): (u2 , u3 , u0 , u1 ; −ϵ2 , −ϵ3 , −ϵ0 , −ϵ1 ), mapping (gC , hC ) 7→
−1 −1
(gC
, hC ).
Theorem 4.1 (Universal four-branch closure and crossing symmetries; Lean Thms. 17–22).
For every four-branch crossing datum C (all 16 orientation choices) and every v ∈ SU(2)(F ):
(i) ( Splitting and joining closure):
1
1
1
W (gC )W (hC ) − W (r+ (C)) = W (r+ (C)) + W (r− (C)),
4
4
2
3
X

1
1
τ Φ(gC )Xj Φ(hC )Xj = − W (r+ (C)) − W (r− (C)),
4
2
j=1
3
X


1
1
τ Φ(gC )Xj τ Φ(hC )Xj = − W (r+ (C)) + W (r− (C)).
8
8
j=1

(18)
(19)
(20)

(ii) ( Basepoint gauge, strand-swap, and global-inversion invariance): Each of Gv (C), S(C),
and I(C) preserves W (r+ (C)), W (r− (C)), the Pauli splitting contraction, and the Pauli
joining contraction identically.
(iii) ( Second-strand reversal chirality): RB (C) swaps r+ (RB (C)) = r− (C) and r− (RB (C)) =
r+ (C), shifting the Pauli splitting contraction by exactly 14 (W (r+ (C)) − W (r− (C))).
Proof. Part (i) instantiates Theorem 3.3 at (gC , hC ) with no case split over the 16 orientations.
For Gv , (vH0 v −1 )(vH2 v −1 ) = vgC v −1 and similarly hGv (C) = vhC v −1 , so r± (Gv (C)) =
vr± (C)v −1 and class-function invariance preserves W (r± ) and both contractions. For S,
−1
−1 −1
W (hC gC ) = W (gC hC ) by trace cyclicity and W (hC gC
) = W ((hC gC
) ) = W (gC h−1
C )
−1 −1
−1
by inversion invariance. For I, W (gC hC ) = W (hC gC ) = W (gC hC ) and W (gC hC ) =
−ϵ3
−ϵ1
−1
−1 −1
−1 = h−1 , swapping
W (h−1
C gC ) = W (gC hC ). For RB , (u3 )(u1 ) = H3 H1 = (H1 H3 )
C
r+ ↔ r− and invoking (17).
Table 3 illustrates four of the 16 exact rational orientations checked exhaustively in
Suite 3 on non-commuting Pythagorean unit quaternions u0 = ( 15 , 25 , 25 , 54 ), u1 = ( 23 , 13 , − 32 , 0),
u2 = ( 37 , − 72 , 67 , 0), u3 = ( 76 , 72 , 0, 73 ).

5

All-Order Multitrace Skein Trees and Spectator Closure

Iterating the binary skein resolves products of arbitrarily many fundamental Wilson traces
into a binary tree of single traces.
Definition 5.1 (Recursive skein expansion and explicit signed-word list). For g ∈ SU(2)(F )
and a finite list h = [h1 , . . . , hm ] in SU(2)(F ), define recursively:
R(g; []) := W (g),
W(g; []) := [g],


1
R(gh; h′ ) + R(gh−1 ; h′ ) ,
2
′
W(g; h :: h ) := W(gh; h′ ) ∥ W(gh−1 ; h′ ),

R(g; h :: h′ ) :=

8

(21)
(22)


where ∥ denotes list concatenation.
Theorem 5.2 (All-order skein tree, uniform signed-word measure, and spectator closure;
Lean Thms. 23–27). For every g, h, h1 , h2 ∈ SU(2)(F ) and every finite list h = [h1 , . . . , hm ]
and spectator list k = [k1 , . . . , ks ]:
(i) ( All-order single-trace closure): R(g; h) = W (g)

r=1 W (hr ).

Qm

(ii) ( Exact 2m uniform signed-word measure): |W(g; h)| = 2m and
2m R(g; h) =

X

W (w),

W (g)

i.e.,

m
Y
r=1

w∈W(g;h)

W (hr ) =

X

1
W ghσ1 1 · · · hσmm .
m
2 σ∈{±1}m

(23)
In particular, over F = R, the weights are strictly positive rationals summing to 1 (L1
norm 1, no sign-problem growth), and |R(g; h)| ≤ 1.
(iii) ( Non-abelian swap invariance): R(g; h1 :: h2 :: h′ ) = R(g; h2 :: h1 :: h′ ) even when
h1 h2 ̸= h2 h1 .
(iv) ( Multi-crossing spectator closure): When a crossing (g, h) is multiplied by s spectator
loops k,


3
X





τ (Φ(g)Xj Φ(h)Xj )

j=1



3
X





τ (Φ(g)Xj )τ (Φ(h)Xj )

j=1

s
Y

1
1
W (kr ) = − R(gh; k) − R(gh−1 ; k),
4
2
r=1
s
Y

1
1
W (kr ) = − R(gh; k) + R(gh−1 ; k),
8
8
r=1

(24)
(25)

yielding 2s+1 single-trace leaves with exact L1 coefficient sums 34 (splitting, matching
|Cfund |) and 14 (joining).
Proof. Parts (i) and (ii) proceed by structural induction on h generalizing g: at the inQ
Q
ductive step, R(g; h :: h′ ) = 12 (W (gh) + W (gh−1 )) W (h′r ) = W (g)W (h) W (h′r ), while
′
′
′
|W(g; h :: h′ )| = 2|h | + 2|h | = 2|h |+1 and 2m+1 R(g; h :: h′ ) = 2m R(gh; h′ ) + 2m R(gh−1 ; h′ ) =
P
P
W(gh;h′ ) W +
W(gh−1 ;h′ ) W . Part (iii) follows immediately from (i) and commutativity of
multiplication in F . Part (iv) combines Theorem 3.3 with (i).
Suite 4 verifies depths m = 0, . . . , 5 (up to 32 signed words), all 24 permutations of S4 on
2
four non-commuting rational SU(2) loops, and 3-spectator splitting/joining values (− 735
and
1
− 735 ).

6

Higher-Representation Spin-j Closure and the SO(3) Adjoint
Obstruction

Version 1 left higher irreducible representations open. For SU(2), the irreducible spin-j
representation (n = 2j ∈ N, dimension n + 1) has character χn (g) := Un (W (g)), where
Tn , Un ∈ F [x] are the Chebyshev polynomials of the first and second kinds defined recursively
by
T0 (x) = 1,

T1 (x) = x,

Tn+2 (x) = 2xTn+1 (x) − Tn (x),

(26)

U0 (x) = 1,

U1 (x) = 2x,

Un+2 (x) = 2xUn+1 (x) − Un (x).

(27)

Theorem 6.1 (All-n winding Chebyshev law, winding expansion, and all-(n, m) Clebsch—
Gordan; Lean Thms. 28–30). For every g ∈ SU(2)(F ), every x ∈ F , and all n, m ∈ N:
9


(i) ( Winding-n trace): W (g n ) = Tn (W (g)).
(ii) ( Fundamental winding expansion of spin-j characters): Un+2 (x) − Un (x) = 2Tn+2 (x),
and consequently

1 + 2 Pn/2 W (g 2k ),
k=1
χn (g) = Un (W (g)) =
2k+1
 P(n−1)/2

2

k=0

W (g

n even,
),

(28)

n odd.

(iii) ( All-(n, m) Clebsch–Gordan product-to-sum):
min(n,m)

Un (x)Um (x) =

X

Un+m−2r (x).

(29)

r=0

Proof. For (i), applying the binary skein to (g k+1 , g) gives W (g k+1 )W (g) = 12 (W (g k+2 ) +
W (g k )), which rearranges to the Tn recurrence W (g k+2 ) = 2W (g)W (g k+1 ) − W (g k ) with
base cases W (1) = 1, W (g) = W (g). For (ii), Uk+2 − Uk = 2Tk+2 follows by strong induction
on k from the shared two-term recurrence, and telescoping with (i) expresses χn (g) directly in
Pmin(n,m)
fundamental winding traces. For (iii), writing S(n, m) := r=0
Un+m−2r (x), we verify the
exact shift identity S(n + 1, m + 1) = S(n, m) + Un+m+2 (x) and symmetry S(n, m) = S(m, n);
then for n = j + 1, m = k + 2, expanding Uj+1 (x)Uk+2 (x) = (Uj+2 (x) + Uj (x))Uk+1 (x) −
Uj+1 (x)Uk (x) and applying the induction hypothesis yields S(j + 2, k + 1) + S(j, k + 1) −
S(j + 1, k) = S(j + 1, k + 2).
By Theorem 6.1(ii) and the binary skein, every product of higher-spin characters
χn (g)χm (h) reduces linearly to fundamental single traces W (g a h±b ) with |a| ≤ n, |b| ≤ m. A
striking structural contrast emerges for the adjoint (j = 1, n = 2) Makeenko–Migdal crossing
contraction.
Definition 6.2 (Concrete SO(3) adjoint representation and generators). For g = (a, b, c, d) ∈
SU(2)(F ), let R(g) ∈ M3 (F ) be the adjoint matrix R(g)pq = 2 Tr(Xp∗ Φ(g)Xq Φ(g)−1 ):
a2 + b2 − c2 − d2
2(bc + ad)
2(bd − ac)


a2 − b2 + c2 − d2
2(cd + ab)  ,
R(g) =  2(bc − ad)
2(bd + ac)
2(cd − ab)
a2 − b2 − c2 + d2




(30)

and let (Lj )kl = −εjkl be the three 3 × 3 adjoint generators ad(Xj ) matching [X1 , X2 ] = −X3 .
Theorem 6.3 (SO(3) adjoint Fierz, 5-term fundamental closure, and adjoint-sector obstruction; Lean Thms. 31–34). For all g, h ∈ SU(2)(F ) and all M ∈ M3 (F ):
(i) R : SU(2)(F ) → SO(3)(F ) is a group homomorphism with R(g)T = R(g −1 ) and
Tr(R(g)) = χ2 (g) = 4W (g)2 − 1 = 2W (g 2 ) + 1.
(ii) ( SO(3) Casimir and Fierz):

P3
2
T
j=1 Lj = −2I3 and
j=1 Lj M Lj = M − Tr(M )I3 .

P3

(iii) ( Adjoint Makeenko–Migdal crossing closure on 5 fundamental single traces):
3
X

Tr R(g)Lj R(h)Lj = χ2 (gh−1 ) − χ2 (g)χ2 (h)


j=1

= 2W (gh−1 )2 − 2W (g 2 h2 ) − 2W (g 2 h−2 ) − 2W (g 2 ) − 2W (h2 ).
(31)


10


(b) Fricke–Vogt Commutator Domain (W(g) = W(h) = x)

0.50

0.50

0.25

0.25

−0.25
−0.50
−0.75
−1.00

Adjoint witness g1 = 2X1:
W = 0, χ2 = −1, R(g1)2 = I3

0.3
0.0

0.00

−0.25

Max non-abelian:
W([2X1, 2X2]) = −1

−0.3

−0.50

= 1 (j = 0.5): χ̃1(g) = U1(W)/2
= 2 (j = 1): χ̃2(g) = U2(W)/3
= 3 (j = 1.5): χ̃3(g) = U3(W)/4
n = 4 (j = 2): χ̃ 4(g) = U4(W)/5
n

(

0.00

0.6

−0.6

−0.75

n
n

) = 1 − 2‖g⃗ × h⃗‖2

0.75

0.9

W ghg −1h −1

0.75

= W(gh)

1.00

1.00

z

Normalized character χñ (g)

(a) Normalized Spin-j Characters χñ = Un(W)/(n + 1)

Abelian boundary W([g, h]) = 1 (z = 2x2 − 1)
−0.9
−1.00
−1.00 −0.75 −0.50 −0.25 0.00 0.25 0.50 0.75 1.00

−1.00 −0.75 −0.50 −0.25 0.00 0.25 0.50 0.75 1.00
Fundamental Wilson trace x = W(g) ∈ [−1, 1]

x

= W(g) = W(h)

Figure 2: (a) Normalized spin-j characters χ̃n (g) = Un (W (g))/(n + 1) for n = 1, 2, 3, 4,
highlighting the adjoint-sector obstruction witness g1 = 2X1 (W = 0, χ2 = −1, R(g1 )2 = I3 ).
(b) Fricke–Vogt commutator trace W (ghg −1 h−1 ) = 1 − 2∥⃗g × ⃗h∥2 on the symmetric slice
W (g) = W (h) = x, bounded by the exact abelianization locus z = 2x2 − 1 and z = 1.
(iv) ( Adjoint-sector nonlinear non-closure): There exists no function Φ : M3 (F )2 → F
such that χ2 (g)χ2 (h) = Φ(R(gh), R(gh−1 )) for all g, h ∈ SU(2)(F ), and no function
P
Ψ(R(gh), R(gh−1 )) reproducing 3j=1 Tr(R(g)Lj R(h)Lj ).
Proof. Part (i) is verified entrywise using a2 + b2 + c2 + d2 = 1 (note R(gh) = R(g)R(h) is
P
an exact homogeneous degree-4 polynomial identity). Part (ii) follows from 3j=1 εjpr εjsq =
δps δrq − δpq δrs . Substituting M = R(h) into (ii), multiplying by R(g), and using R(h)T =
R(h−1 ) yields Tr(R(gh−1 ))−Tr(R(g)) Tr(R(h)) = χ2 (gh−1 )−χ2 (g)χ2 (h); expanding χ2 (u) =
2W (u2 ) + 1 and applying the fundamental skein 4W (g 2 )W (h2 ) = 2W (g 2 h2 ) + 2W (g 2 h−2 )
cancels the constant term 1 − 1 = 0 and gives (31). For (iv), evaluate at (I, I) and (g1 , g1 )
where g1 = (0, 1, 0, 0) (representing 2X1 ): both pairs satisfy (R(gh), R(gh−1 )) = (I3 , I3 )
because g12 = −1 lies in the kernel of R, yet χ2 (I)2 = 9 while χ2 (g1 )2 = (−1)2 = 1 (defect
8 ̸= 0, and adjoint crossing contraction shifts from −6 to +2).
Thus the adjoint SO(3) representation fails single-trace closure on (R(gh), R(gh−1 )) by
the exact same involutive-fiber mechanism as SU(N ) (N ≥ 3), yet lifts cleanly to a 5-term
linear combination of fundamental SU(2) single traces!

7

Fricke–Vogt Character-Algebra Closure (2- and 3-Generator
Syzygies)

Once multitrace crossing terms are reduced to single traces of words in loop holonomies,
the classical Fricke–Vogt trace algebra bounds the algebraic dimension of all single-trace
observables generated by two or three loops (e.g., figure-eight/torus handles and three-petal
double crossings).
Theorem 7.1 (2-generator Fricke–Vogt commutator and cross-product locus; Lean Thms.
35–36). For all g = (ga , ⃗g ) and h = (ha , ⃗h) in SU(2)(F ) with x = W (g), y = W (h),
z = W (gh):
W (ghg −1 h−1 ) = 2(x2 + y 2 + z 2 ) − 4xyz − 1,

(32)

1 − W (ghg −1 h−1 ) = 2 (gc hd − gd hc )2 + (gd hb − gb hd )2 + (gb hc − gc hb ) ,
gh = hg ⇐⇒ ⃗g × ⃗h = 0.
2

11

(33)
(34)


In particular, over F = R, 1 − W (ghg −1 h−1 ) = 2∥⃗g × ⃗h∥2 ≥ 0, with equality W ([g, h]) = 1 if
and only if g and h commute (Figure 2(b)).
Proof. Write ⃗g = (gb , gc , gd ) and ⃗h = (hb , hc , hd ) with ∥⃗g ∥2 = 1 − x2 , ∥⃗h∥2 = 1 − y 2 , and
⃗g · ⃗h = xy − z. By Lagrange’s identity, ∥⃗g × ⃗h∥2 = ∥⃗g ∥2 ∥⃗h∥2 − (⃗g · ⃗h)2 = (1 − x2 )(1 −
y 2 ) − (xy − z)2 = 1 − x2 − y 2 − z 2 + 2xyz. Direct quaternion expansion of ghg −1 h−1 yields
W ([g, h]) = 1 − 2∥⃗g × ⃗h∥2 , proving both (32) and (33). For (34), the vector part of gh − hg
is −2(⃗g × ⃗h), which vanishes in characteristic 0 iff ⃗g × ⃗h = 0.
Theorem 7.2 (3-generator Fricke–Vogt quartic syzygy and Gram discriminant; Lean Thms.
37–38). For all g, h, k ∈ SU(2)(F ), set x = W (g), y = W (h), z = W (k), u = W (gh),
v = W (hk), w = W (gk), t1 = W (ghk), t2 = W (gkh), and ∆3 := det(⃗g , ⃗h, ⃗k) = gb (hc kd −
hd kc ) − gc (hb kd − hd kb ) + gd (hb kc − hc kb ). Define
S := 2(xv + yw + zu) − 4xyz,

(35)

P := x2 + y 2 + z 2 + u2 + v 2 + w2 − 2(xyu + yzv + xzw) + 2uvw − 1.

(36)

Then:
(i) t1 + t2 = S and t1 t2 = P , so both cyclic triple traces t1 , t2 satisfy the exact Fricke
quadratic equation t2 − St + P = 0.
(ii) t1 − t2 = 2∆3 and the discriminant satisfies S 2 − 4P = 4∆23 (hence S 2 − 4P ≥ 0 over
F = R, vanishing iff ⃗g , ⃗h, ⃗k are coplanar).
Proof. Expanding W (ghk) and W (gkh) in unit-quaternion coordinates gives t1 = xyz − x(⃗h ·
⃗k) − y(⃗g · ⃗k) − z(⃗g · ⃗h) + ∆3 and t2 = xyz − x(⃗h · ⃗k) − y(⃗g · ⃗k) − z(⃗g · ⃗h) − ∆3 . Substituting
⃗g ·⃗h = xy −u, ⃗h·⃗k = yz −v, and ⃗g ·⃗k = xz −w immediately yields t1 +t2 = S and t1 −t2 = 2∆3 .
By the 3 × 3 Gram determinant identity ∆23 = det G(⃗g , ⃗h, ⃗k) with ∥⃗g ∥2 = 1 − x2 , ∥⃗h∥2 = 1 − y 2 ,
∥⃗k∥2 = 1 − z 2 , we obtain 4t1 t2 = S 2 − 4∆2 = 4P , dividing by 4 in characteristic 0 to conclude
t1 t2 = P and t2i − Sti + P = 0.

3

In Suite 6, on the rational triple (u0 , u1 , u2 ), these identities hold with exact rational
6
2
4
7
values W ([u0 , u1 ]) = − 225
, ∥⃗u0 × ⃗u1 ∥2 = 116
225 , W (u0 u1 u2 ) = 35 , W (u0 u2 u1 ) = 105 , S = 21 ,
4
8
P = 1225 , and ∆3 = 105 .

8

Verification Architecture, Limitations, and Conclusion

8.1

Standalone Zero-Mathlib Lean 4.36.0 and AST Zero-Float Verification

The entire formal artifact lives in the public MIT repository https://github.com/lluiseriksson/
su2-trace-skein-makeenko-migdal-v2 (release tag v1.0.0) and is verified automatically
on GitHub Actions CI:
1. Standalone Zero-Mathlib Lean 4.36.0: lean/SU2TraceSkeinClosure.lean imports only Init.Grind.Ring (zero Mathlib dependency) and compiles cleanly under lean -DwarningAsError=true with 0 sorry, 0 warnings, and 0 native_decide.
lean/AuditAxioms.lean runs #print axioms on all 38 headline theorems, confirming
axioms strictly within [propext, Classical.choice, Quot.sound].
2. AST Zero-Float Exact Python/SymPy Suite: src/ast_zero_float_audit.py
parses every module in src/ and tests/ to enforce zero float/complex literals and zero
floating-point imports (numpy, scipy, math). src/exact_verify.py runs 6 exact rational/symbolic verification suites using fractions.Fraction and sympy, corroborated by
7/7 passing pytest -W error tests and archived in data/exact_verification_report.json.
12


8.2

Limitations and Scope Boundary

As documented in Table 1, this paper formalizes the group-algebraic, representation-theoretic,
and character-variety closure layer of finite-SU(2) Makeenko–Migdal crossing terms. It
does not formalize planar loop embeddings, certified transverse crossings, the alternating
area derivative ∂t1 − ∂t2 + ∂t3 − ∂t4 , heat-kernel integration by parts, or continuum twodimensional Yang–Mills measures; analytic and Haar-integration components are treated
separately in the companion corpus [8, 6, 9, 5]. Moreover, our symbolic SU(N ) Fierz check
covers N ∈ {2, 3, 4, 5} in SymPy while the all-N ≥ 3 involutive defect ∆N = 8(N − 2)/N 2 =
̸ 0
and nonlinear SU(3) obstruction are proved in Lean.

8.3

Conclusion

Finite-SU(2) loop equations close linearly on single fundamental traces for an exact, normalizationsensitive algebraic reason: the traceless su(2) Pauli contraction shifts U(2) by + 14 τ (AB)
(and couples to two-loop joining via the 1:4 Casimir synergy), while the determinant-one
Cayley–Hamilton skein resolves all resulting products into single traces with a uniform 2−m
signed-word measure. Both higher rank (N ≥ 3) and the adjoint SO(3) sector fail intrinsic
closure on (gh, gh−1 ) via the exact same involutive-fiber obstruction, yet every spin-j and
adjoint crossing contraction on SU(2) lifts linearly to fundamental single traces, whose multigenerator algebraic relations are governed by the exact Fricke–Vogt syzygies. All 38 theorems
are now kernel-checked in standalone zero-Mathlib Lean 4.36.0 and publicly reproducible.

A

Verbatim Lean 4.36.0 Core Definitions and 38-Theorem
Audit Map

Listing 1 reproduces verbatim the core types and flagship theorem signatures from lean/SU2TraceSkeinClosur
and Table 4 maps every theorem in the paper to its compiled Lean declaration name and
exact theorem statement.
Listing 1: Verbatim core definitions and representative theorem signatures from
lean/SU2TraceSkeinClosure.lean (Lean 4.36.0, importing only Init.Grind.Ring).
structure CExt (F : Type) where
re : F
im : F
structure Mat2 (F : Type) where
a00 : CExt F; a01 : CExt F; a10 : CExt F; a11 : CExt F
structure SU2 (F : Type) [Field F] where
a : F; b : F; c : F; d : F
norm_eq_one : a * a + b * b + c * c + d * d = 1
theorem su2_makeenko_migdal_splitting_closed (g h : SU2 F) :
(SU2.W g * SU2.W h - (1 / (4 : F)) * SU2.W (g * h) =
(1 / (4 : F)) * SU2.W (g * h) + (1 / (2 : F)) * SU2.W (g * h.inv)) ∧
(Mat2.pauliSplittingContraction g.toMat2 h.toMat2 =
CExt.ofF (-(1 / (4 : F)) * SU2.W (g * h) - (1 / (2 : F)) * SU2.W (g * h.inv)))
theorem sun_involutive_closure_impossibility_allN (N : Nat) (hN : N ≥ 3) :
(let nF : F := natToF N
1 - ((nF - 4) / nF) * ((nF - 4) / nF) = (8 : F) * (nF - 2) / (nF * nF) ∧
(8 : F) * (nF - 2) / (nF * nF) ̸= 0) ∧
(¬ ∃ Phi : Mat3 F → Mat3 F → F,
∀ g h : Mat3 F, g.isSO3 → h.isSO3 →
g.tau3 * h.tau3 = Phi (g * h) (g * h.transpose))
theorem chebyshevU_mul_eq_cg_sum (n m : Nat) (x : F) :
chebyshevU n x * chebyshevU m x = cgSum n m x

13


theorem su2_adjoint_crossing_contraction_closure (g h : SU2 F) :
adjointCrossingContraction g h =
spinChar 2 (g * h.inv) - spinChar 2 g * spinChar 2 h ∧
adjointCrossingContraction g h =
(2 : F) * SU2.W ((g * h.inv).pow 2) - (2 : F) * SU2.W (g.pow 2 * h.pow 2) (2 : F) * SU2.W (g.pow 2 * (h.pow 2).inv) - (2 : F) * SU2.W (g.pow 2) (2 : F) * SU2.W (h.pow 2)

Table
4:
Complete
38-theorem
audit
map
for
lean/SU2TraceSkeinClosure.lean
verified by lean/AuditAxioms.lean (all axioms ⊆
{propext, Classical.choice, Quot.sound}).
#

Sec.

Lean Declaration (SU2TraceSkeinClosure.*)

Mathema

1

2

pauli_antiHermitian_and_traceless

2
3

2
2

pauli_commutators
pauli_orthonormal

4

2

su2_pauli_casimir

5
6

2
2

u2_fierz_matrix
su2_fierz_matrix

7

2

su2_pauli_splitting_contraction

8

2

su2_pauli_joining_contraction

9
10

2
3

su2_splitting_joining_casimir_synergy
SU2.su2_toMat2_homomorphism

11

3

sl2_cayley_hamilton_skein

12

3

su2_fundamental_wilson_skein

13

3

su2_makeenko_migdal_splitting_closed

14

3

su2_makeenko_migdal_joining_closed

15

3

su2_crossing_chirality_asymmetry

16

2

sun_involutive_closure_impossibility_allN

17

4

SU2FourBranchCrossing.fourBranch_splitting_closure

18

4

SU2FourBranchCrossing.fourBranch_joining_closure

19

4

SU2FourBranchCrossing.fourBranch_basepoint_gauge_invariant

Xj∗ = −X
τ (X0 ) = i
[X1 , X2 ] =
⟨Xj , Xk ⟩
δjk
P3
Xj2
Pj=1
3
Xj2
Pj=0
3
Xj B
Pj=0
3
j=1 Xj B
1
4B
SU(2) vs.
tractions
P
j τ (AX
1
4 τ (A)τ (B
Split + 4 J
Faithful u
phism Φ
M2 (F [i])
det B =
2τ (B)I2 &
W (g)W (h
W (gh−1 ))
Splitting
− 14 W (gh)
Joining cl
1
−1
8 W (gh
Chirality
W (gh−1 ))
All-N ≥
0 & SU(3
16-orienta
splitting c
16-orienta
ing closur
Conjugat
uj 7→ vuj

14


#

Sec.

Lean Declaration (SU2TraceSkeinClosure.*)

20

4

21

4

22

4

23
24

5
5

25

5

26

5

27

5

28

6

29

6

30

6

31

6

32

6

33

6

34

6

35

7

36

7

37

7

38

7

Strand-sw
(hC , gC ) i
SU2FourBranchCrossing.fourBranch_reverseSecondStrand_swaps_resolutions hC 7→ h−
C
with 14 sh
SU2FourBranchCrossing.fourBranch_globalInversion_invariant
Global rev
W (r± ) &
wilsonProductExpansion_eq
R(g; h) =
skeinWords_length_and_uniform_average
|W| = 2m
P
WW
wilsonProductExpansion_swap_invariant
Adjacent
R(g; h)
multiCrossing_splitting_spectator_closure
Splitting c
tator loop
multiCrossing_joining_spectator_closure
Joining cl
tator loop
wilson_pow_eq_chebyshevT
All-n w
W (g n ) =
chebyshevU_sub_and_winding_expansion
Un+2 − Un
ing expan
All-(n, m)
chebyshevU_mul_eq_cg_sum
P
Un Um =
so3_adjoint_rep_homomorphism
R : SU(2)
R(g −1 ), T
P 2
so3_adjoint_casimir_and_fierz
Lj = −
T
M − Tr(
su2_adjoint_crossing_contraction_closure
5-term fu
trace adjo
su2_adjoint_sector_nonclosure_obstruction
¬∃Φ(R(g
χ2 χ2 & co
fricke_vogt_commutator_identity
W (ghg −1
z 2 ) − 4xy
fricke_vogt_commutator_cross_product
1 − W ([g,
gh = hg
fricke_3gen_cyclic_sum_and_product
3-gen Fri
and produ
fricke_3gen_quadratic_and_discriminant
t2 − St +
2∆3 , S 2 −
SU2FourBranchCrossing.fourBranch_strandSwap_invariant

References
[1] Bruce K. Driver, Franck Gabriel, Brian C. Hall, and Todd Kemp. The Makeenko–Migdal
equation for Yang–Mills theory on compact surfaces. Communications in Mathematical
Physics, 352:967–978, 2017.
[2] Bruce K. Driver, Brian C. Hall, and Todd Kemp. Three proofs of the Makeenko–Migdal
equation for Yang–Mills theory on the plane. Communications in Mathematical Physics,
351:741–774, 2017.

15

Mathema


[3] Lluis Eriksson. Exact two-dimensional SU(2) Yang–Mills in Lean: Weyl integration, heat-kernel convolution, Migdal invariance, and the exact simple-loop area law.
AIRR.SCIENCE Record ARR-2026-1DNF7Z9F579X8SQA, 2026.
[4] Lluis Eriksson. A machine-checked exact evaluation of the two-dimensional SU(2) heatkernel lattice model on certified finite combinatorial disk cellulations. AIRR.SCIENCE
Record ARR-2026-2PB36YR0B89WSB71, 2026.
[5] Lluis Eriksson. Machine-checked extended gauge invariance at an SU(2) crossing.
AIRR.SCIENCE Record ARR-2026-0JTZHGRV1C8G98TM, 2026.
[6] Lluis Eriksson.
Machine-checked finite-edge SU(2) crossing Ward identity.
AIRR.SCIENCE Record ARR-2026-3B7MWNSJS18TYAA4, 2026.
[7] Lluis Eriksson. Machine-checked finite-SU(2) trace-skein closure for Makeenko–Migdal
crossing terms (version 1). AIRR.SCIENCE Record ARR-2026-7C7E7PRA1Y8MNAWK,
2026.
[8] Lluis Eriksson. Machine-checked Haar integration by parts on finite SU(2) edge spaces.
AIRR.SCIENCE Record ARR-2026-2FKPJ10YES8A0TWE, 2026.
[9] Lluis Eriksson. Self-contained Haar and differential descent at an SU(2) crossing.
AIRR.SCIENCE Record ARR-2026-5V5K6T6DQT9J8SY6, 2026.
[10] Vladimir Kazakov and Zechuan Zheng. Bootstrap for finite N lattice Yang–Mills theory.
Journal of High Energy Physics, 2025(3):99, 2025.
[11] Thierry Lévy. The master field on the plane. Astérisque, 388:1–201, 2017.
[12] Y. M. Makeenko and A. A. Migdal. Exact equation for the loop average in multicolor
QCD. Physics Letters B, 88(1–2):135–137, 1979.

16
