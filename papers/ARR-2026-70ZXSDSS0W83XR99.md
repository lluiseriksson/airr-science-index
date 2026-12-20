# Supercritical Magnetic Catalysis versus Entanglement Sudden Death: Exact Bosonic-Fermionic Dichotomy, Kubo-Ando Fermionic Negativity Bounds, and Charge-Superselection Thresholds in Relativistic Vacua

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-70ZXSDSS0W83XR99/](https://airr.science/papers/ARR-2026-70ZXSDSS0W83XR99/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-70ZXSDSS0W83XR99/ARR-2026-70ZXSDSS0W83XR99-v1.pdf](https://airr.science/papers/ARR-2026-70ZXSDSS0W83XR99/ARR-2026-70ZXSDSS0W83XR99-v1.pdf)
- **AIRR Identifier:** `ARR-2026-70ZXSDSS0W83XR99` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Quantum field theory, Quantum information, Lattice field theory
- **Keywords:** vacuum entanglement negativity, supercritical magnetic catalysis, entanglement sudden death, Kubo-Ando geometric mean, fermionic partial time reversal, Klein-Gordon lattice vacuum, Wilson-Dirac fermions, U(1) charge superselection, lowest Landau level, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.80/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202670zxsdss0w83xr99.v1](https://n2t.net/ark:/77985/a1arr202670zxsdss0w83xr99.v1)

## How to Cite

> Lluis Eriksson (2026). Supercritical Magnetic Catalysis versus Entanglement Sudden Death: Exact Bosonic-Fermionic Dichotomy, Kubo-Ando Fermionic Negativity Bounds, and Charge-Superselection Thresholds in Relativistic Vacua. AIRR.SCIENCE, ARR-2026-70ZXSDSS0W83XR99 (v1). https://airr.science/papers/ARR-2026-70ZXSDSS0W83XR99/

```bibtex
@article{arr_2026_70zxsdss0w83xr99,
  author  = {Lluis Eriksson},
  title   = {{Supercritical Magnetic Catalysis versus Entanglement Sudden Death: Exact Bosonic-Fermionic Dichotomy, Kubo-Ando Fermionic Negativity Bounds, and Charge-Superselection Thresholds in Relativistic Vacua}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-70ZXSDSS0W83XR99 (v1)},
  url     = {https://airr.science/papers/ARR-2026-70ZXSDSS0W83XR99/},
}
```

## Abstract

We establish four exact, non-asymptotic theorems governing vacuum entanglement negativity between spacelike separated regions in relativistic bosonic and fermionic lattice quantum field theories subjected to a uniform supercritical magnetic field B >> B_c = m^2/e. First (Theorem 1.1), for every particle-conserving fermionic Gaussian state rho_{AB} with correlation matrix C, Hermitian covariance G = 2C - I, and bipartition involution Lambda = I_A oplus (-I_B), we prove that the Shapourian-Shiozaki-Ryu fermionic logarithmic negativity admits an exact operator-geometric-mean representation in terms of the Kubo-Ando mean D_- # D_+ of D_+- = (Lambda +- G)^2: exp(2 E_N^f(rho_{AB})) = det((D_- + D_+ + 2(D_- # D_+))/4), yielding the universal sharp two-sided sandwich log(1 + 2||C_{AB}||_op^2) <= E_N^f(rho_{AB}) <= 2||C_{AB}||_1 and ruling out fermionic entanglement sudden death whenever C_{AB} != 0. Second (Theorem 1.2), for the (1+1)D massive lattice Klein-Gordon vacuum of mass M > 0, we prove via an exact elliptic-integral power series (z = 4/(M^2+4)) and Soni's modified-Bessel monotonicity I_d(x) > I_{d+1}(x) > 0 that single-site (L=1) bosonic negativity vanishes identically for every M > 0 and d >= 2 (and hence in (3+1)D on T^2_perp x Z_z for every B > 0 and m >= 0). For two-site blocks (L=2), we prove an exact sharp separation dichotomy: at d = 2 entanglement persists for all large M (4 nu_min^2 = 1 - (1/4) M^{-4} + O(M^{-6}) < 1, no sudden death), whereas for every d >= 3 all states with M >= 6 are unconditionally PPT with zero re-entrance, proving complete (3+1)D bosonic magnetic quenching for every eB > 0 satisfying eB >= 36 - m^2. Third (Theorem 1.3), for the (3+1)D semi-discrete charged Wilson-Dirac Hamiltonian H_{3+1D} = alpha_perp. Pi_perp + alpha_z sin k_z + beta(m + 1 - cos k_z) on T^2_perp x Z_z, the protected lowest Landau level (M_0^D = m, degeneracy N_Phi) and an exact Cauchy-product correlator expansion yield the UV-finite excited-level bound 0 <= E_N^D/N_Phi - E_N^{1D,D} <= 3 sqrt(2) b_{d-1} L^{3/2} (m+1)^{d-1} zeta(d - 1/2) (eB)^{-(d - 1/2)} for all m >= 0, eB > 0, L >= 1, and d >= 2, proving linear-in-B supercritical magnetic catalysis with zero transverse cutoff, alongside sharp Theta(u^{-2} e^{-u^2/2}) two-sided Mills-ratio bounds for transverse half-plane negativity in the filled lowest Landau level on R^2_perp (u = d_perp sqrt(eB)). Fourth (Theorem 1.4), imposing local U(1) charge superselection on two-site Dirac spinors yields a closed-form Wick-factorized PPT criterion exhibiting a sharp distance and Wilson-parameter dichotomy: all-mass survival at d = 1, r_w = 1 (giving a rigorous LOCC-monotonicity lower bound E_N^{U(1)_tot} >= N_Phi E_N^{U(1)}({0}:{1}; m) proportional to B in (3+1)D), a critical large-mass transition at d = 2, r_w = 1 (-7/256 eps^4 < 0 versus large-mass rebirth for r_w > 1), and universal large-mass U(1)-SSR sudden death for d >= 3. Twenty algebraic, inductive, and exact rational certificate theorems (including pure kernel decide verification of Lemma 3.2's finite-k and tail certificates) are formalized in pure-Init Lean 4.36.0 (0 sorry, 0 native_decide), backed by zero-float rational and 50-70 digit multi-precision certificates at https://github.com/lluiseriksson/magnetic-vacuum-negativity-lean4.

## Full Text

AIRR.SCIENCE · ARR-2026-70ZXSDSS0W83XR99 v1 [Mathematical physics] 16 Dec 2026

Supercritical Magnetic Catalysis versus Entanglement
Sudden Death:
Exact Bosonic–Fermionic Dichotomy, Kubo–Ando
Fermionic Negativity Bounds,
and Charge-Superselection Thresholds in Relativistic
Vacua
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
We establish four exact, non-asymptotic theorems governing vacuum entanglement negativity
between spacelike separated regions in relativistic bosonic and fermionic lattice quantum field
theories subjected to a uniform supercritical magnetic field B ≫ Bc = m2 /e. First, for
every particle-conserving fermionic Gaussian state ρAB with correlation matrix C, Hermitian
covariance G = 2C − I, and bipartition involution Λ = IA ⊕ (−IB ), we prove that the
Shapourian–Shiozaki–Ryu fermionic logarithmic negativity admits an exact operator-geometricmean representation in terms of the Kubo–Ando mean D− #D+ of D± = (Λ ± G)2 :


D− + D+ + 2 (D− #D+ )
f
exp 2 EN
(ρAB ) = det
,
4
f
yielding the universal sharp two-sided sandwich log(1 + 2∥CAB ∥2op ) ≤ EN
(ρAB ) ≤ 2∥CAB ∥1
and ruling out fermionic entanglement sudden death whenever CAB ̸= 0. Second, for the
(1 + 1)-dimensional massive lattice Klein–Gordon vacuum of mass M > 0, we prove via an
exact elliptic-integral power series (z = 4/(M 2 + 4)) and Soni’s modified-Bessel monotonicity
Id (x) > Id+1 (x) > 0 that single-site (L = 1) bosonic negativity vanishes identically for every
M > 0 and d ≥ 2 (and hence in (3 + 1)D on T2⊥ × Zz for every B > 0 and m ≥ 0). For
two-site blocks (L = 2), we prove an exact sharp separation dichotomy: at d = 2 entanglement
2
persists for all large M (4ν̃min
= 1 − 14 M −4 + O(M −6 ) < 1, no sudden death), whereas for
every d ≥ 3 all states with M ≥ 6 are unconditionally PPT with zero re-entrance, proving
complete (3 + 1)D bosonic magnetic quenching for every eB > 0 satisfying eB ≥ 36 − m2 .
Third, for the (3 + 1)-dimensional semi-discrete charged Wilson–Dirac Hamiltonian H3+1D =
α⊥ · Π⊥ + αz sin kz + β(m + 1 − cos kz ) on T2⊥ × Zz , the protected lowest Landau level (M0D = m,
degeneracy NΦ ) and an exact Cauchy-product correlator expansion yield the UV-finite excitedlevel bound

0 ≤

D
EN
(T2⊥ × A : T2⊥ × B; B)
1D,D
− EN
(A : B; m)
NΦ
√

≤ 3 2 bd−1 L3/2 (m + 1)d−1 ζ d − 21 (eB)−(d−1/2)

for all m ≥ 0, eB > 0, L ≥ 1, and d ≥ 2, proving linear-in-B supercritical magnetic catalysis
2
with zero transverse cutoff, alongside sharp Θ(u−2 e−u /2 ) two-sided Mills-ratio
√ bounds for
transverse half-plane negativity in the filled lowest Landau level on R2⊥ (u = d⊥ eB). Fourth,
imposing local U (1) charge superselection on two-site Dirac spinors yields a closed-form Wickfactorized PPT criterion exhibiting a sharp distance and Wilson-parameter dichotomy: all-mass

1


U (1)

survival at d = 1, rw = 1 (giving a rigorous LOCC-monotonicity lower bound EN tot ≥
U (1)
NΦ EN ({0} : {1}; m) ∝ B in (3 + 1)D), a critical large-mass transition at d = 2, rw = 1
7 4
(− 256 ε < 0 versus large-mass rebirth for rw > 1), and universal large-mass U (1)-SSR sudden
death for d ≥ 3. Twenty key algebraic, inductive, and exact rational certificate theorems
(including the complete finite-k and tail rational verification of Lemma 3.2 via pure kernel
decide) are formalized in pure-Init Lean 4.36.0 (zero sorry, zero native decide), backed by
zero-float rational and 50–70 digit multi-precision certificates.

Keywords: Vacuum entanglement negativity; supercritical magnetic catalysis; entanglement
sudden death; Kubo–Ando geometric mean; fermionic partial time reversal; Klein–Gordon lattice
vacuum; Wilson–Dirac fermions; U (1) charge superselection; Lean 4 formal verification.
Code & Certificates (MIT): github.com/lluiseriksson/magnetic-vacuum-negativity-lean4

1

Introduction

The vacuum of a relativistic quantum field theory carries nontrivial spacelike entanglement across
arbitrary finite separations, a structural consequence of the Reeh–Schlieder theorem [23, 28].
Yet when one passes from pure-state bipartitions to two disjoint spacelike regions A and B
separated by a finite gap d, the mixed-state entanglement detected by the Peres–Horodecki
partial-transpose negativity [20, 27, 21] displays stark statistical, dynamical, and gauge-theoretic
thresholds. In the bosonic Klein–Gordon vacuum, numerical studies by Marcovitch, Retzker,
Plenio, and Reznik [17] and by Klco, Beck, and Savage [13, 14] uncovered an intricate spatial
structure of “negativity spheres” and finite-distance entanglement sudden death, where the
reduced state ρAB becomes positive under partial transposition (PPT) at finite separation even
though two-point correlations decay only exponentially or algebraically. Conversely, for free
fermions, Eisler and Zimborás [7] showed that the ordinary bosonic partial transpose of a fermionic
Gaussian state fails to remain Gaussian, motivating Shapourian, Shiozaki, and Ryu [24, 25] to
f , which preserves Gaussianity and satisfies
introduce the fermionic partial time-reversal negativity EN
monotonicity under local fermionic operations and classical communication. Recently, Matsuda
and Gong [18] derived twisted-characteristic-polynomial formulas, area laws, and entropy/singularvalue upper bounds for free-fermion negativity, while Negari, Lessa, and Sahu [19] proved that
fermionic parity superselection prevents high-temperature thermal sudden death. Our Theorem 1.1
complements [18] by establishing an exact closed-form Kubo–Ando operator-geometric-mean
f , a three-line Riccati-equation proof of the sharp upper bound
determinant representation of EN
2∥CAB ∥1 , and a universal non-vanishing lower bound log(1 + 2∥CAB ∥2op ) directly in terms of the
off-diagonal correlation operator norm.
A strong uniform magnetic field B = Bẑ exceeding the Schwinger critical scale Bc = m2 /e
provides a canonical relativistic laboratory in which bosonic and fermionic vacua respond with
opposite qualitative physics. In QED, Gusynin, Miransky, and Shovkovy [11, 12] demonstrated that
the dimensional reduction (3 + 1)D → (1 + 1)D of the lowest Landau level (LLL) catalyzes chiral
symmetry breaking because the Dirac LLL carries zero magnetic zero-point energy (M0D = m)
with macroscopic Landau degeneracy NΦ = eBLx Ly /(2π), whereas charged
spin-0 Klein–Gordon
√
bosons acquire a strictly positive magnetic mass shift M0KG (B) = m2 + eB. While bipartite
particle–antiparticle entanglement in the electric Schwinger effect has recently been studied in [15]
and superselection-resolved entanglement in lattice gauge theories and fermionic multipartite
settings in [10, 1], no non-asymptotic theorem has previously established the exact supercritical
magnetic dichotomy for spacelike vacuum negativity between disjoint regions, nor resolved how local
U (1) charge superselection rules (U (1)-SSR) alter magnetic catalysis of distillable entanglement.
The present work is the third installment in a formally verified program on quantitative
vacuum entanglement, modular locality, and relativistic information bounds, following our exact
non-asymptotic Reeh–Schlieder bounds [8] and discrete quantum null energy conditions [9]. We
resolve all four questions above with self-contained non-asymptotic proofs and a four-layer formal
verification pipeline.
2


1.1

Lattice Setup and Disjoint-Block Conventions

Throughout the paper we work in natural units ℏ = c = 1 with lattice spacing alat = 1 along the
longitudinal axis Zz and a compact transverse magnetic torus T2⊥ = (R/Lx Z) × (R/Ly Z) threaded
by quantized uniform magnetic flux
eBLx Ly
∈ Z≥1 ,
(1.1)
2π
with B = Bẑ, eB > 0 (while in Theorem 1.3(b) we work in the infinite-plane thermodynamic limit
R2⊥ for transverse half-planes). In longitudinal (1 + 1)D slices (each Landau level), we consider two
disjoint blocks of length L ≥ 1 at minimum site-to-site separation d ≥ 1 (so that d − 1 lattice sites
lie strictly between A and B):
NΦ :=

A := {0, 1, . . . , L − 1},

B := {L − 1 + d, L + d, . . . , 2L − 2 + d}.

(1.2)

For single-site regions (L = 1), A = {0} and B = {d}. In (3 + 1)D on T2⊥ × Zz , the longitudinal
slab regions are T2⊥ × A and T2⊥ × B; by orthogonality of the magnetic Landau orbitals on T2⊥ ,
the free vacuum factorizes as an exact tensor product over Landau levels n ≥ 0 and degeneracy
labels j ∈ {1, . . . , NΦ } (and spin helicity σ = ±1 for excited Dirac levels n ≥ 1). Because both
bosonic and fermionic logarithmic negativities are strictly additive over tensor products [27, 25],
the (3 + 1)D longitudinal slab negativities decompose exactly into (1 + 1)D Landau-level sums.
We adopt the following global symbol discipline to prevent collisions: m ≥ 0 denotes physical
(3+1)D rest mass; M > 0 denotes an effective (1+1)D mass (e.g. MnKG (B)); z := 4/(M 2 +4) ∈ (0, 1)
denotes the elliptic modulus parameter; C and G = 2C − I denote the fermionic correlation
and covariance matrices; Λ = IA ⊕ (−IB ) and S = IA ⊕ iIB denote the bipartition involution
and partial-reflection
unitary; XM , PM denote Klein–Gordon field and momentum correlators;
√
u := d⊥ eB > 0 denotes dimensionless transverse LLL separation; and a, ξ, η denote the two-site
Dirac spinor correlation entries.

1.2

Statement of Main Results

Theorem 1.1 (Kubo–Ando Geometric-Mean Representation and Universal Fermionic Negativity
Bounds). Let ρAB be any particle-conserving
fermionic Gaussian state on nA + nB modes with

AA CAB
correlation matrix C = C
(0
≤
C
≤
I),
Hermitian covariance G = 2C − I (−I ≤ G ≤ I),
CBA CBB
bipartition involution Λ = IA ⊕ (−IB ), and positive semidefinite operators
D− := (Λ − G)2 ≥ 0,

D+ := (Λ + G)2 ≥ 0.

Let D− #D+ denote the Kubo–Ando operator geometric mean [16], defined for D− , D+ > 0 by
1/2
−1/2
−1/2
1/2
D− #D+ := D− (D− D+ D− )1/2 D− and extended to singular positive semidefinite matrices
by limδ↓0 (D− + δI)#(D+ + δI). Then:
(a) (Exact Kubo–Ando determinant identity) The Shapourian–Shiozaki–Ryu fermionic logarithTf

f (ρ
B
mic negativity EN
AB ) := log ∥ρAB ∥1 satisfies


 


q

D− + D+ + 2 (D− #D+ )
W
f
2
b
exp 2 EN (ρAB ) = det
= det
det I + I − N , (1.3)
4
2

b := 2W −1/2 H0 W −1/2
where W := I + G2 , H0 := 12 (ΛG + GΛ) = GAA ⊕ (−GBB ), and N
b ∥op ≤ 1. In particular, on pure states (G2 = I) one recovers E f (ρAB ) =
satisfies
∥N
N
Pr
1
j=1 log(1 + 2σj (CAB )), while on states with maximally mixed marginals (CAA = 2 IA ,
CBB = 12 IB , i.e. H0 = 0) one obtains the exact formula
f
EN
(ρAB ) =

r
X


log 1 + 4σj (CAB )2 ,

j=1

where σ1 (CAB ) ≥ · · · ≥ σr (CAB ) > 0 are the nonzero singular values of CAB .
3

(1.4)


(b) (Universal sharp two-sided sandwich and absence of sudden death) For every particleconserving fermionic Gaussian state ρAB ,

f
log 1 + 2∥CAB ∥2op ≤ EN
(ρAB ) ≤ 2 ∥CAB ∥1 ,
(1.5)
P
f (ρ
where ∥CAB ∥op = σ1 (CAB ) and ∥CAB ∥1 = j σj (CAB ). Consequently, EN
AB ) > 0 if and
only if CAB ̸= 0: fermionic Gaussian states exhibit zero entanglement sudden death. Both
constants are sharp: the upper bound is saturated as ∥CAB ∥1 → 0 on pure states, while
f / log(1 + 2|α|2 ) → 1+ on two-mode states in the dilute limit
the lower bound satisfies EN
pA = pB = p ↓ 0 with 0 < |α| ≤ p.
Theorem 1.2 (All-Mass Single-Site Bosonic Separability, Sharp L = 2 Dichotomy, and Finite-B
Quenching). Consider
the (1 + 1)D lattice Klein–Gordon
vacuum of mass p
M > 0 with Hamiltonian

P
HKG (M ) = 12 x∈Z πx2 + M 2 ϕ2x + (ϕx+1 − ϕx )2 , dispersion ωM (k) = M 2 + 4 sin2 (k/2), and
R π cos(kr)
R π ωM (k) cos(kr)
1
1
two-point correlators XM (r) = 2π
dk.
2
−π 2ωM (k) dk, PM (r) = 2π −π
(a) (Exact single-site all-mass separability for d ≥ 2) For single-site regions A = {0}, B = {d}
(L = 1), the minimum partially transposed symplectic eigenvalue ν̃− (M, d) satisfies


4ν̃− (M, d)2 = 4 XM (0) − XM (d) PM (0) + PM (d) .
(1.6)
At d = 2 with elliptic parameter z := 4/(M 2 + 4) ∈ (0, 1),
g(z) := 4ν̃− (M, 2)2 =


64
(2
−
z)E(z)
−
2(1
−
z)K(z)
45π 2 z 4
∞
(1.7)
X

× (7z 2 + 8z − 8)E(z) + 4(1 − z)(2 − z)K(z) = 1 +
γk z k ,
k=4

1
1
where γk > 0 for every integer k ≥ 4 (γ4 = 16384
, γ5 = 8192
). Hence g(z) is strictly increasing
448
on (0, 1) with 1 < g(z) < 45π
2 ≈ 1.00870867. Furthermore, for every M > 0 and every d ≥ 2,

4ν̃− (M, d + 1)2 > 4ν̃− (M, d)2 ≥ 4ν̃− (M, 2)2 > 1,

(1.8)

and in the massless limit M ↓ 0 one has the exact closed form 4ν̃− (0+ , d)2 = π82 1 −
 Pd
1D,KG
1
1
({0} : {d}; M ) ≡ 0 for all M > 0 and all d ≥ 2, whereas at
j=1 2j−1 . Thus EN
4d2 −1
2
d = 1 one has 4ν̃− (M, 1) < 1 for every M > 0. In (3 + 1)D on T2⊥ ×p
Zz with uniform field
KG
B = Bẑ (charged complex Klein–Gordon Landau masses Mn (B) = m2 + (2n + 1)eB >
KG (T2 × {0} : T2 × {d}; B) ≡ 0 for all m ≥ 0, eB > 0, and
0), single-site slabs satisfy EN
⊥
⊥
d ≥ 2.
(b) (Sharp L = 2 separation dichotomy and unconditional (3 + 1)D magnetic quenching) For
two-site blocks A = {0, 1}, B = {d + 1, d + 2} (L = 2):
(i) (d = 2: permanent large-mass entanglement) As M → ∞, the parity-odd partially
transposed symplectic block satisfies 4ν̃min (2, 2; M )2 = 1 − 14 M −4 + O(M −6 ) < 1, so no
finite sudden-death mass or finite magnetic quenching field exists at (L, d) = (2, 2).
(ii) (d ≥ 3: unconditional non-asymptotic separability and magnetic quenching) For every d ≥ 3 and every M ≥ 6, all partially transposed symplectic eigenvalues satisfy
1D,KG
4ν̃min (2, d; M )2 > 1, so EN
(A : B; M ) ≡ 0 for all M ≥ 6 with zero re-entrance.
Consequently, for a (3 + 1)D charged complex Klein–Gordon field of rest mass m ≥ 0
on T2⊥ × Zz in uniform field B = Bẑ (eB > 0, NΦ ≥ 1), every Landau level n ≥ 0 is
simultaneously PPT as soon as eB ≥ 36 − m2 :
KG
EN
(T2⊥ × A : T2⊥ × B; B) ≡ 0

∀ d ≥ 3, ∀ eB > 0 with eB ≥ 36 − m2 ,

including at m = 0 (and for every eB > 0 whenever m ≥ 6).
4

(1.9)


Theorem 1.3 (Supercritical Magnetic Catalysis in (3 + 1)D Semi-Discrete Wilson–Dirac and
Transverse LLL Quenching). Consider the (3+1)D semi-discrete charged Wilson–Dirac Hamiltonian
of rest mass m ≥ 0 and longitudinal Wilson parameter rw = 1 on T2⊥ × Zz in a uniform magnetic
field B = Bẑ with quantized flux NΦ ≥ 1,

H3+1D = α⊥ · Π⊥ + αz sin kz + β m + 1 − cos kz ,
(1.10)
where Π⊥ = −i∇⊥ − eA⊥ is the continuum transverse magnetic kinetic momentum on T2⊥
and kz ∈ [−π, π] is the longitudinal lattice momentum. In the Landau-orbital basis, H3+1D
decomposes into one spin-polarized lowest Landau level (n = 0, degeneracy NΦ , block Hamiltonian
h0 (kz ) = sin kz σx + (m + 1 − cos kz )σz ) and excited Landau levels (n ≥ 1, NΦ copies each of the
√
(±)
two 2 × 2 blocks hn (kz ) = sin kz σx ± 2neB σy + (m + 1 − cos kz )σz , which are related by the
(−)
(+)
strictly local particle-hole unitary hn (kz ) = −σy hn (kz ) σy and therefore contribute identically
f ).
to EN
(a) (Unconditional UV-finite supercritical longitudinal magnetic catalysis for all d ≥ 2) For every
block length L ≥ 1, separation d ≥ 2, bare mass m ≥ 0, and field strength eB > 0, the infinite
sum over excited Landau levels converges unconditionally with zero transverse UV cutoff and
obeys the exact non-asymptotic bound
D (T2 × A : T2 × B; B)

EN
1D,D
⊥
⊥
(A : B; m) ≤ CL,d (m) ζ d − 12 (eB)−(d−1/2) ,
− EN
NΦ
(1.11)
√
 −n
1D,D
where CL,d (m) := 3 2 bd−1 L3/2 (m + 1)d−1 and bn := 2n
4
.
Moreover,
E
(A
:
B;
m) >
N
n
0 for every m ≥ 0 (including m = 0). Consequently, in the supercritical regime the (3 + 1)D
D = N E 1D,D (A : B; m) + O(B 3/2−d )) at
Dirac vacuum negativity grows linearly with B (EN
Φ N
every (L = 1, d ≥ 2) and (L = 2, d ≥ 3) configuration where the charged Klein–Gordon
vacuum is provably separable (1.9).

0 ≤

2

(b) (Sharp Θ(u−2 e−u /2 ) transverse Gaussian quenching in the filled LLL on R2⊥ ) Consider
the filled-LLL Slater determinant (ν = 1 integer quantum Hall LLL ground state at fixed
longitudinal momentum) on the infinite transverse plane R2⊥ , partitioned into two disjoint
half-planes
√ A⊥ = {x ≤ −d⊥ /2} and B⊥ = {x ≥ d⊥ /2} with dimensionless separation
u := d⊥ eB > 0. Each guiding-center orbital ky induces a rank-2 two-mode mixed state
whose ordinary bosonic partial transpose TB and fermionic partial time reversal TBf share
the identical logarithmic
negativity, yielding the per-length transverse negativity density
√
1 LLL
eB
Ly EN (A⊥ : B⊥ ) = 2π ILLL (u) with
Z ∞


p
log a(s) + (1 − a(s))2 + 4pA (s)pB (s) ds,
−∞

pA,B (s) = 12 erfc u2 ± s ,
a(s) = pA (s) + pB (s).

ILLL (u) :=

(1.12)

For every u > 0, ILLL (u) obeys the non-asymptotic matching-order two-sided Mills-ratio
bounds
r


2
2
2 2
u
e−u /2
16 e−u /2
√
erf √
+ RLLL (u),
(1.13)
≤ ILLL (u) ≤ √
3 π
2 (u + u2 + 2)2
3 2π erf(u) u2
where the subleading tail remainder
√
2
2
2
2u e−u
20 2 e−121u /200
u e−9u /16

RLLL (u) :=
+
+
2 erf(u)
11u
5 erfc(u/10) − erfc(u)
2

2

is exponentially suppressed relative to u−2 e−u /2 as u → ∞, so ILLL (u) = Θ(u−2 e−u /2 )
rigorously for all u ≥ 1.
5


Theorem 1.4 (Exact U (1) Charge-Superselection Negativity Dichotomy on Two-Site Dirac
Spinors). Let ρAB be the reduced state of any translation- and charge-conjugation-symmetric
particle-conserving fermionic Gaussian state on two Dirac spinor sites A = {0} and B = {d} (four
fermionic modes), with 2 × 2 block correlators


a
0
ξ iη
C(0) =
,
C(d) =
,
a ∈ (0, 12 ], ξ, η ∈ R.
(1.14)
0 1−a
iη −ξ
U (1)

P

qA ,qB ∈{0,1,2} (ΠqA ⊗ ΠqB ) ρAB (ΠqA ⊗ ΠqB ) denote the state projected onto local U (1)
U (1)
U (1)
charge sectors, and let EN (ρAB ) := log ∥(ρAB )TB ∥1 be its gauge-invariant U (1)-SSR logarithmic

Let ρAB :=

negativity.
(a) (Exact Wick-factorized sector PPT criterion) Every sector (qA , qB ) ̸= (1, 1) has at least one
one-dimensional local factor and is trivially PPT. In the unique active sector (qA , qB ) = (1, 1)
(with four-state basis {|10, 10⟩, |10, 01⟩, |01, 10⟩, |01, 01⟩}), the partially transposed block
splits into two 2 × 2 subblocks with exact perfect-square diagonals and off-diagonal couplings
+ξ 2 and −η 2 , yielding

U (1)
EN (ρAB ) = log 1 + 2 max(0, −λ1 ) + 2 max(0, −λ2 ) ,
(1.15)
where
p
(p10,10 − p01,01 )2 + 4ξ 4
λ1 :=
,
(1.16)
2


2
λ2 := a(1 − a) + ξ 2 − η 2 − η 2 = a(1 − a) + ξ 2 − η 2 − |η| a(1 − a) + ξ 2 − η 2 + |η| ,
(1.17)
p10,10 + p01,01 −

U (1)

with p10,10 = (a2 − ξ 2 + η 2 )2 and p01,01 = ((1 − a)2 − ξ 2 + η 2 )2 . Consequently, EN (ρAB ) > 0
if and only if either |η| + η 2 − ξ 2 > a(1 − a) or ξ 2 > (a2 − ξ 2 + η 2 )((1 − a)2 − ξ 2 + η 2 ).
(b) (Sharp distance and Wilson-parameter dichotomy) For the (1 + 1)D Wilson–Dirac vacuum
with mass m ≥ 0 and Wilson parameter rw > 0, Hamiltonian h(k) = sin(k)σx + (m + rw (1 −
cos k))σz :
(i) (d = 1, rw = 1: all-mass survival and (3 + 1)D linear-B gauge-invariant lower bound)
For every m ≥ 0, one has 0 < ξ(1; m) ≤ 12 |η(1; m)| and |η(1; m)| > a(m)(1 − a(m)),
U (1)

whence λ2 < 0 and EN ({0} : {1}; m) > 0 for all m ≥ 0. In (3 + 1)D on T2⊥ × Zz under
P
(n,j)
physical total-charge local U (1) superselection (QA = n,j QA ), LOCC monotonicity
yields the rigorous linear-B catalysis lower bound

U (1)
U (1)
EN tot T2⊥ × {0} : T2⊥ × {1}; B ≥ NΦ EN ({0} : {1}; m) ∝ B.
(1.18)
(ii) (d = 2: exact critical large-mass transition at rw = 1) Setting ε := (m + rw )−1 , the
Block 2 entanglement margin expands as
|η(2)|+η(2)2 −ξ(2)2 −a(1−a) =

3 − 20r 2 − 24r + 21
rw − 1 2 16rw
w
w
ε +
ε4 +O(ε6 ). (1.19)
8
256

Thus rw = 1 is a sharp critical large-mass threshold: for rw < 1 the single-orbital state
suffers large-mass U (1)-SSR sudden death; at rw = 1 the ε2 term cancels identically,
U (1)
7 4
leaving − 256
ε < 0 (asymptotic large-mass death, with EN = 0 verified numerically
rw −1 2
on m ∈ [0, 4]); while for rw > 1 the positive 8 ε term triggers large-mass U (1)-SSR
entanglement rebirth.
(iii) (d ≥ 3: universal large-mass U (1)-SSR sudden death) For every rw > 0 and every d ≥ 3,
U (1)
|ξ(d)|, |η(d)| = O(m−d ) while a(1 − a) = Θ(m−2 ), so EN ({0} : {d}; m) ≡ 0 for all
sufficiently large m.
6


2

Kubo–Ando Geometric-Mean Representation of Fermionic Negativity

In this section we prove Theorem 1.1. All operator inequalities are self-contained and require no
external variational ansatz.

2.1

Exact Unitary Reduction to the Kubo–Ando Geometric Mean

Let ρAB be a particle-conserving fermionic Gaussian state on n = nA + nB modes with Hermitian
correlation matrix Cij = ⟨c†j ci ⟩ (0 ≤ C ≤ I) and Hermitian covariance G = 2C − I (−I ≤ G ≤ I).
Let Λ := IA ⊕ (−IB ) (Λ† = Λ, Λ2 = I) and S := IA ⊕ iIB (S † S = I, S 2 = Λ). According to
Tf

B
Shapourian, Shiozaki, and Ryu [24, 25] (see also [18]), the fermionic partial time reversal ρAB
is a
non-Hermitian Gaussian operator whose normalized complex-fermion covariances are G+ := SGS
and G− := S † GS † = G†+ , and whose trace norm is determined by the composite Gaussian state

Tf

Tf

B
B †
Ξ := ρAB
(ρAB
) / Tr(ρ2AB ) with Hermitian covariance

G× := I − (I − G+ )(I + G− G+ )−1 (I − G− ).

(2.1)

Because the 2n × 2n Majorana covariance matrix of a particle-conserving state splits into two
unitarily equivalent n × n blocks with spectrum Spec(G) ∪ Spec(−G), the Majorana determinant
formula of [25] simplifies in terms of the n × n complex-fermion matrices G and G× (with exponent
1/2 rather than 1/4) to
!
r
r

1/2
I + G2
I + G×
I − G×
TBf
∥ρAB ∥1 = det
det
+
.
(2.2)
2
2
2
q
q
√
1−x 2
2
Squaring (2.2) and using ( 1+x
+
2
2 ) = 1 + 1 − x for x ∈ [−1, 1], we obtain
f
exp 2 EN
(ρAB )


q
I + G2
2
= det
det I + I − G× .
2

(2.3)

Proof of Theorem 1.1(a). Since S 2 = Λ, Λ2 = I, and S † = ΛS, we observe the exact product
cancellation
G− G+ = (S † GS † )(SGS) = S † G2 S.
(2.4)
Let W := I + G2 , which is strictly positive definite (I ≤ W ≤ 2I). Then I + G− G+ = S † W S, so
(I + G− G+ )−1 = S † W −1 S. Substituting this into (2.1) yields
I − G× = (I − SGS)S † W −1 S(I − S † GS † )
= S(Λ − G)W −1 (Λ − G)S † ,

(2.5)

where we used S † = SΛ and S = ΛS † so that (I − SGS)S † = S(Λ − G) and S(I − S † GS † ) =
(Λ − G)S † . Because S is unitary, I − G× is unitarily congruent to T T † , where T := (Λ − G)W −1/2 .
The Hermitian operator T T † has the same spectrum as
T † T = W −1/2 (Λ − G)2 W −1/2 .

(2.6)

Decompose G into its block-diagonal and block-off-diagonal parts with respect to Λ:


ΛG + GΛ
G − ΛGΛ
GAA
0
0
2CAB
H0 :=
=
,
H1 :=
=
.
0
−GBB
2CBA
0
2
2
Because Λ2 = I, we have the algebraic identities
D− := (Λ − G)2 = W − 2H0 ,

D+ := (Λ + G)2 = W + 2H0 ,
7

D− + D+ = 2W.

(2.7)


b := 2W −1/2 H0 W −1/2 , equation (2.6) becomes
Defining the normalized Hermitian operator N
b ≥ 0,
W −1/2 D− W −1/2 = I − N

b ≥ 0.
W −1/2 D+ W −1/2 = I + N

(2.8)

b ≤ I (so ∥N
b ∥op ≤ 1), and the spectrum of G× coincides with the spectrum
In particular, −I ≤ N
b . Hence I − G2× is unitarily equivalent to I − N
b 2 , proving the second equality
of I − T † T = N
in (1.3):

 

q

W
f
2
b .
det I + I − N
exp 2 EN (ρAB ) = det
2
b and I + N
b commute, their Kubo–Ando geometric mean is simply
Furthermore, sincep
I−N
2
b
b
b
(I − N )#(I + N ) = I − N . By the congruence-invariance property of the Kubo–Ando geometric
mean [16], (XAX † )#(XBX † ) = X(A#B)X † for every invertible X (and by continuity as δ ↓ 0),
multiplying on both sides by W 1/2 gives
q
1/2
b 2 W 1/2 .
D− #D+ = W
I −N
(2.9)
p
p


b 2 = det 1 (W + W 1/2 I − N
b 2 W 1/2 ) and substiFactoring W 1/2 out of det W
+
I
−
N
det
I
2
2
tuting W = 12 (D− + D+ ) yields the first equality in (1.3).
For the two specializations:
b = H0 = ΛGdiag . Since G2 = I implies G2 +
 Pure states (G2 = I): Here W = 2I, N
AA
2
4CAB CBA = IA and GBB + 4CBA CAB = IB , the nonzero singular values {σj }rj=1 of CAB occur
b 2 having eigenvalues 4σ 2 (multiplicity 2 each) and 0
in matched pairs on A and B with I − N
j
p
P
Qr
2
f
2
b
(1 + 2σj ) , giving E = r log(1 + 2σj ).
otherwise. Thus det(I + I − N ) =
j=1

N

j=1

p
b2 =
b = 0 and I − N
 Maximally mixed marginals (CAA = 12 IA , CBB = 12 IB ): Here H0 = 0, so N
r
I. Meanwhile G = H1 , whose nonzero eigenvalues are {±2σj }j=1 . Equation (1.3) gives
Qr
f ) = det(W ) =
2 2
exp(2EN
j=1 (1 + 4σj ) , proving (1.4).

2.2

Universal Sharp Two-Sided Sandwich

Lemma 2.1 (Trace bound for the Kubo–Ando geometric mean). For any positive semidefinite
n × n matrices P, Q ≥ 0,
Tr(P #Q) ≤ ∥P 1/2 Q1/2 ∥1 ,
(2.10)
√
where ∥X∥1 := Tr X † X is the trace norm.
Proof. Suppose first that P, Q > 0 are strictly positive definite, and set R := P #Q > 0. By the
classical Riccati characterization of the operator geometric mean (Pusz–Woronowicz [22], Ando [2],
Kubo–Ando [16]), R is the unique positive definite solution of RP −1 R = Q, which rewrites as
(P −1/2 R)† (P −1/2 R) = Q = (Q1/2 )† Q1/2 . By polar equivalence, there exists a unitary matrix V
such that P −1/2 R = V Q1/2 , i.e. R = P 1/2 V Q1/2 . Applying | Tr(V X)| ≤ ∥X∥1 for unitary V yields
Tr(P #Q) = Tr(P 1/2 V Q1/2 ) = Tr(V Q1/2 P 1/2 ) ≤ ∥Q1/2 P 1/2 ∥1 = ∥P 1/2 Q1/2 ∥1 .
For general P, Q ≥ 0, replace (P, Q) by (P + δI, Q + δI) and send δ ↓ 0; both sides are continuous
in δ ≥ 0.
Proof of Theorem 1.1(b). Upper bound. Applying log det(Y ) ≤ Tr(Y −I) (valid for every Hermitian
Y > 0, from log y ≤ y − 1) to Y = 14 (D− + D+ + 2(D− #D+ )) in (1.3) gives


W − 2I + D− #D+
1
1
f
2 EN (ρAB ) ≤ Tr
= Tr(G2 − I) + Tr(D− #D+ ).
(2.11)
2
2
2
8


1/2

1/2

Since D− = |Λ − G| and D+ = |Λ + G| differ from the Hermitian operators Λ − G and Λ + G
1/2 1/2
only by Hermitian sign unitaries U± , the product D− D+ has the exact same singular values as
(Λ − G)(Λ + G) = (I − G2 ) + [Λ, G] = (I − G2 ) + 2ΛH1 .

(2.12)

Applying Lemma 2.1 and the triangle inequality for the trace norm, using I − G2 ≥ 0 and the
unitarity of Λ, we obtain
Tr(D− #D+ ) ≤ ∥(I − G2 ) + 2ΛH1 ∥1 ≤ Tr(I − G2 ) + 2∥H1 ∥1 .
Substituting this bound into (2.11), the terms ± 21 Tr(I − G2 ) cancel identically, leaving
f
2 EN
(ρAB ) ≤ ∥H1 ∥1 = 2∥2CAB ∥1 = 4∥CAB ∥1 ,
f (ρ
which proves EN
≤ 2∥CAB ∥1 . Sharpness of the constant
2 follows immediately from pure
AB ) P
P
states as σj ↓ 0, where j log(1 + 2σj ) = 2∥CAB ∥1 − O( j σj2 ).
Lower bound.
Consider first a two-mode state (nA = nB = 1) with correlation matrix
pA α 
C = α∗ pB , where pA , pB ∈ [0, 1] and |α|2 ≤ min(pA pB , (1−pA )(1−pB )) (from 0 ≤ C ≤ I). Direct
evaluation of the 4×4 two-mode fermionic density matrix ρAB in the Fock basis {|00⟩, |10⟩, |01⟩, |11⟩}
gives ρAB = diag(p00 , M1 , p11 ) with p00 = (1 − pA )(1 − pB ) − |α|2 , p11 = pA pB − |α|2 , and

p (1−p )+|α|2
α
M1 = A αB∗
. Under fermionic partial time reversal TBf , the two-mode trace
2
(1−pA )pB +|α|
norm evaluates in closed form [25] to
Tf

B
∥ρAB
∥1 = 1 − s +

p
4|α|2
s2 + 4|α|2 = 1 + p
s2 + 4|α|2 + s

(α ̸= 0),

(2.13)

f ≥ 0 is
where s := p00 + p11 = (1 − pA )(1 − pB ) + pA pB − 2|α|2 ≥ 0 (at α = 0 the lower bound EN
2
2
2
trivial). Note that 1 − s = pA (1 − pB ) + (1 − pA )pB + 2|α| ≥ 2|α| ≥ |α| , and s ≤ 1. Therefore,
p
s2 + 4|α|2 ≤ s2 + 4(1 − s) = (2 − s)2 =⇒
s2 + 4|α|2 + s ≤ 2

(cleared integer core formalized in Lean 4 as fermionic 2mode denom le two int). Inserting this
f (ρ
2
into (2.13) gives EN
AB ) ≥ log(1 + 2|α| ) for every two-mode state, with asymptotic sharpness
f
2
2
EN / log(1 + 2|α| ) = 1 + 2p + O(p ) → 1+ in the dilute limit pA = pB = p ↓ 0 with 0 < |α| ≤ p
(where s = 1 − 2p + 2p2 − 2|α|2 → 1).
For general nA , nB ≥ 1, compute the singular value decomposition CAB = UA ΣVB† with
top singular value σ1 = ∥CAB ∥op . Applying the local particle-conserving Gaussian unitary
†
f (ρ
corresponding to UA
⊕ VB† leaves EN
AB ) invariant and transforms CAB into Σ. Tracing out all
modes except the top singular pair (1A , 1B ) produces a two-mode fermionic Gaussian state with
f under local partial trace [25],
off-diagonal entry |α| = σ1 = ∥CAB ∥op . By monotonicity of EN

f
f
EN
(ρAB ) ≥ EN
(ρ1A ,1B ) ≥ log 1 + 2∥CAB ∥2op .
f (ρ
In particular, EN
AB ) > 0 ⇐⇒ CAB ̸= 0.

Remark 2.2P
(Sharpness of the constant 2 and open additive strengthening). The half-filled formula (1.4) ( j log(1 + 4σj2 )) does not hold as a general lower bound away from H0 = 0: on a dilute
f / log(1 + 2|α|2 ) → 1+ , proving
two-mode state with pA = pB = p ↓ 0 and 0 < |α| ≤ p, one has EN
that the constant 2 in (1.5) cannot be increased. Whether the single-singular-value
lower bound
P
log(1+2∥CAB ∥2op ) in (1.5) strengthens unconditionally to the additive sum rj=1 log(1+2σj (CAB )2 )
for arbitrary non-commuting local marginals CAA , CBB remains an open problem (numerically
supported across 500 adversarial multi-mode trials tested in Layer 4).

9


3

Exact Bosonic Separability, L = 2 Dichotomy, and Magnetic
Quenching

We now prove Theorem 1.2, establishing a complete analytical proof of single-site separability for
all M > 0 and d ≥ 2, the exact M ↓ 0 closed form, and the sharp L = 2 separation dichotomy
(d = 2 permanent entanglement versus d ≥ 3 unconditional magnetic quenching).

3.1

Exact Elliptic Power Series for L = 1, d = 2

For two single-site modes A = {0} and B = {d} in the (1 + 1)D Klein–Gordon vacuum of mass
M > 0, the reduced covariance matrix is Γ = 2(Xsub ⊕ Psub ) with


XM (0) XM (d)
PM (0) PM (d)
Xsub =
,
Psub =
.
XM (d) XM (0)
PM (d) PM (0)
TB
Under bosonic partial transposition (momentum reversal πd 7→ −πd on B), Psub becomes Psub
=

PM (0) −PM (d)
. By Williamson’s theorem [3], denoting by ν̃± the symplectic eigenvalues of
−PM (d) PM (0)
TB
TB
Xsub ⊕ Psub
(PPT threshold ν̃ ≥ 12 , so that the symplectic eigenvalues of ΓTB = 2(Xsub ⊕ Psub
)
TB
are 2ν̃± with PPT threshold 2ν̃ ≥ 1), the invariants 4ν̃± (M, d)2 are the eigenvalues
of
4X
P
sub sub ,
√
which diagonalizes explicitly in the symmetric/antisymmetric basis (1, ±1)/ 2 to


4ν̃± (M, d)2 = 4 XM (0) ± XM (d) PM (0) ∓ PM (d) .
(3.1)

By Lemma 3.3 below, XM (d) > 0 and PM (d) < 0 for every d ≥ 1 and M > 0. Hence XM (0) −
XM (d) < XM (0) + XM (d) and PM (0) + PM (d) < PM (0) − PM (d), so the smaller eigenvalue
is unequivocally 4ν̃− (M, d)2 = 4(XM (0) − XM (d))(PM (0) + PM (d)), and the two-site state is
separable (PPT) if and only if 4ν̃− (M, d)2 ≥ 1.
Lemma 3.1 (Elliptic-integral reduction at d = 2). Set z := M 24+4 ∈ (0, 1). Then
√
√
 2 z
4 z
XM (0) − XM (2) =
(2 − z)E(z) − 2(1 − z)K(z) =
f1 (z),
(3.2)
3πz 2
3

4
2
√ 2 (7z 2 + 8z − 8)E(z) + 4(1 − z)(2 − z)K(z) = √ f2 (z), (3.3)
PM (0) + PM (2) =
15π z z
15 z
 −n 2
P
P
cn
cn z n , E(z) = π2 ∞
where K(z) = π2 ∞
z n with cn := 2n
4
, and the power series
n=0
n=0
1−2n
n
P∞
P∞
15
k
k
f1 (z) = k=0 αk z , f2 (z) = 2 − k=1 |βk |z have exact positive coefficients
αk =

12(k + 1)(k + 2)
ck+2 > 0
(2k + 1)(2k + 3)2

(k ≥ 0),

|βk | =

20(k 2 + k + 1)
αk > 0
(2k − 1)(2k + 1)

(k ≥ 1). (3.4)

p

p
1 − z sin2 θ.

Proof. Substitute k = π − 2θ (θ ∈ [0, π/2]) in ωM (k) =

M 2 + 4 sin2 (k/2) = √2z

Using 1 − cos(2k) = 8 sin2 θ cos2 θ and 1 + cos(2k) = 2(1 − 4 sin2 θ cos2 θ), we have
√ Z
4 z π/2 sin2 θ cos2 θ
p
dθ,
π 0
1 − z sin2 θ
Z π/2
p
4
PM (0) + PM (2) = √
1 − 4 sin2 θ cos2 θ 1 − z sin2 θ dθ.
π z 0

XM (0) − XM (2) =

R π/2
Elementary integration-by-parts reduction of 0 sin2p θ(1 − z sin2 θ)±1/2 dθ (p = 0, 1, 2) to K(z)
and E(z) (derived explicitly in Appendix A and cross-checked numerically to < 10−55 in Layer 2)
2
yields (3.2)–(3.3). Expanding K(z) and E(z) in powers of z and using cn+1 = (2n+1)
c :
(2n+2)2 n
10


 For f1 (z) = πz2 2 ((2 − z)E(z) − 2(1 − z)K(z)), the z 0 and z 1 terms cancel identically, and for
every k ≥ 0 the coefficient of z k is


12(k + 1)(k + 2)
2
1
ck+1 =
αk =
− 2 ck+2 + 2 −
ck+2 > 0,
1 − 2(k + 2)
1 − 2(k + 1)
(2k + 1)(2k + 3)2
9
3
with α0 = 12·2
1·9 · 64 = 8 .

 For f2 (z) = πz2 2 ((7z 2 + 8z − 8)E(z) + 4(1 − z)(2 − z)K(z)), the z 0 and z 1 terms in the
16
16 3 15
numerator cancel, the z 2 term gives f2 (0) = 15
2 (so 45 α0 f2 (0) = 45 · 8 · 2 = 1), and for every
2

2

2

(2k+4)
k ≥ 1 the coefficient of z k simplifies via ck+1 = (2k+4)
c
and ck = (2k+2)
c
to
(2k+3)2 k+2
(2k+1)2 (2k+3)2 k+2
2

+k+1)
− 240(k+1)(k+2)(k
c
= −|βk |, matching (3.4).
(2k−1)(2k+1)2 (2k+3)2 k+2

Lemma 3.2 (Strict positivity
of all Taylor coefficients γk for k ≥ 4). In the Cauchy product
P∞
k , one has γ = 1, γ = γ = γ = 0, and γ > 0 for every integer
g(z) = 16
f
(z)f
(z)
=
γ
z
2
0
1
2
3
k
k=0 k
45 1
k ≥ 4.

15
Proof. For every k ≥ 1, γk = 16
45 αk 2 − Sk , where
Sk :=

k
X
αk−j
j=1

αk

|βj |.

(3.5)

Exact rational evaluation in Layer 1 (src/verify zero float.py) and independent kernel reduction in Layer 3 (Lean 4 theorem gamma pos 4 to 79 exact, proved via decide with zero
1
1
175
205
native decide) certify γ0 = 1, γ1 = γ2 = γ3 = 0, γ4 = 16384
, γ5 = 8192
, γ6 = 1048576
, γ7 = 1048576
,
and γk > 0 for every 4 ≤ k ≤ 79.
To prove Sk < 15
2 for all k ≥ K0 := 80, define α̃k := (k +1)(k +2)αk and β̃k := (k +1)(k +2)|βk |.
Using ck+3 /ck+2 = (2k + 5)2 /(2k + 6)2 , we obtain the exact algebraic cancellation (formalized in
Lean 4 as kg alpha scaled ratio identity and kg alpha full cleared ratio):
(k + 3)2 (2k + 1)(2k + 3)
(2k + 1)(2k + 3)
1
α̃k+1
=
=
=1−
< 1.
2
2
2
α̃k
(k + 1) (2k + 6)
4(k + 1)
4(k + 1)2

(3.6)

1
3
Thus α̃k is strictly decreasing in k ≥ 0. By Wallis’s product cn ∼ πn
, limk→∞ α̃k = 2π
. Since
22
3
21
Archimedes’ bound π < 7 gives 2π > Alo := 44 , every k ≥ 0 satisfies α̃k > Alo . Moreover, for
2

20(k +k+1)
every k ≥ 1, the ratio rk := |βk |/αk = (2k−1)(2k+1)
is strictly decreasing in k (formalized as kg

beta over alpha strictly decreasing), so β̃k = rk α̃k is also strictly decreasing for k ≥ 1. Observe

next two elementary inequalities for k ≥ K0 = 80:


(k+1)(k+2)
r
r
 For any fixed r ∈ {0, . . . , 20}, the function k 7→ (k−r+1)(k−r+2)
= 1 + k−r+1
1 + k−r+2
is
strictly decreasing in k ≥ K0 , hence bounded above by its value at k = K0 = 80.
 For every k, m ∈ N with k ≤ 2m, one has (k + 1)(k + 2) ≤ (2m + 1)(2m + 2) = 4m2 + 6m + 2 <
4m2 + 12m + 8 = 4(m + 1)(m + 2) (formalized in Lean 4 as kg middle factor lt four), so
(k+1)(k+2)
(m+1)(m+2) < 4.
(1)

(2)

(3)

Now decompose Sk = Sk + Sk + Sk

with Msplit := 20 and k ≥ K0 = 80:

(k+1)(k+2)
81·82
(i) Head (1 ≤ j ≤ 20): Here k − j ≥ 60, so α̃k−j /α̃k ≤ α̃60 /Alo and (k−j+1)(k−j+2)
≤ (81−j)(82−j)
,
giving
20
α̃60 X
81 · 82
(1)
Sk ≤ T1 :=
|βj | < 3.135401.
Alo
(81 − j)(82 − j)
j=1

11


(ii) Symmetric middle (21 ≤ j ≤ k − 21): Split at ⌊k/2⌋. On 21 ≤ j ≤ ⌊k/2⌋, we have
(k+1)(k+2)
β̃21
k − j ≥ ⌈k/2⌉ ≥ k/2, so (k−j+1)(k−j+2)
. On
< 4, α̃k−j ≤ α̃21 , and |βj | ≤ (j+1)(j+2)
⌊k/2⌋ + 1 ≤ j ≤ k − 21, set i = k − j ∈ {21, . . . , ⌈k/2⌉ − 1}; then j > k/2, so (k+1)(k+2)
(j+1)(j+2) < 4,
P
∞
α̃21
1
1
β̃j ≤ β̃21 , and αi ≤ (i+1)(i+2)
. Applying the telescoping sum m=21 (m+1)(m+2)
= 22
(finite
partial sums proved inductively in Lean 4 as telescope inv prod exact) to both halves yields
(2)

Sk ≤ T2 := 8

α̃21 β̃21
< 0.933773.
22 Alo

(iii) Tail (k − 20 ≤ j ≤ k): Setting i = k − j ∈ {0, . . . , 20}, we have j = k − i ≥ 60, so
(k+1)(k+2)
81·82
β̃j /α̃k ≤ β̃60 /Alo and (k−i+1)(k−i+2)
≤ (81−i)(82−i)
, giving
20

(3)

Sk ≤ T3 :=

β̃60 X
81 · 82
αi < 3.269669.
Alo
(81 − i)(82 − i)
i=0

Exact zero-float rational arithmetic in Layer 1 (src/verify zero float.py) and kernel reduction
in Layer 3 (Lean 4 theorem tail bound k80 exact, zero native decide) certify
Sk ≤ T1 + T2 + T3 < 7.338842 <

15
= 7.5
2

∀ k ≥ 80.

Hence γk > 0 for every integer k ≥ 4.

3.2

Modified-Bessel Monotonicity and the Sharp L = 2 Dichotomy

Lemma 3.3 (Modified-Bessel Laplace representation, Soni’s inequality, and M −2r decay). For
every M > 0 and every integer d ≥ 0, the Klein–Gordon correlators satisfy
Z ∞
1
2
XM (d) = √
t−1/2 e−(M +2)t Id (2t) dt,
2 π 0
Z ∞
(3.7)
1
−3/2 −(M 2 +2)t
PM (d) = − √
t
e
Id (2t) dt
(d ≥ 1),
4 π 0
Rπ
where Id (x) = π1 0 ex cos k cos(dk) dk is the modified Bessel function of the first kind. Moreover:
(i) (Soni’s monotonicity [26]) Id (x) > Id+1 (x) > 0 for every x > 0 and every d ≥ 0, whence
XM (d) > XM (d + 1) > 0 and PM (d) < PM (d + 1) < 0 for all d ≥ 1.
(ii) (Non-asymptotic large-M decay) For every M > 0 and every r ≥ 1,
0 < XM (r) ≤
where br :=

br
,
2 M 2r+1

0 < |PM (r)| ≤

br
,
2(2r − 1) M 2r−1

(3.8)

2r −r
r 4 .


Proof. Inserting w−1/2 = √1π

R ∞ −1/2 −wt
e
dt at w = M 2 + 2 − 2 cos k into XM (d) and apply0 t

ing Fubini’s
yields the first formula in (3.7). For PM (d) (d ≥ 1), inserting w1/2 =
R ∞ −3/2 theorem
1
−wt
√
t
(1 − e
) dt kills the constant term against cos(dk) and yields the second formula
2 π 0
in (3.7).
For (i), using a short first-zero ODE proof of Soni’s inequality [26], note that Id (x) =
P∞ (x/2)2n+d
(x/2)d
n=0 n!(n+d)! > 0 and fd (x) := Id (x) − Id+1 (x) =
d! (1 − O(x)) > 0 as x ↓ 0. If fd vanished
on (0, ∞), its smallest positive zero x0 > 0 would satisfy Id (x0 ) = Id+1 (x0 ) > 0 and fd′ (x0 ) ≤ 0.
′
Yet the Bessel derivative relations Id′ (x) = Id+1 (x) + xd Id (x) and Id+1
(x) = Id (x) − d+1
x Id+1 (x) give
12


fd′ (x0 ) = 2d+1
x0 Id (x0 ) > 0, a contradiction. Hence Id (x) > Id+1 (x) > 0, implying strict monotonicity
of XM (d) and PM (d).
1
For (ii), the binomial inequality (n + r)! ≥ n! r! yields n!(n+r)!
≤ (n!)12 r! for all n, r ≥ 0, whence
Ir (2t) =

∞
X
n=0

∞

t2n+r
tr X t2n
tr
tr 2t
≤
=
I
(2t)
≤
e
0
n!(n + r)!
r!
(n!)2
r!
r!

(∀ t ≥ 0),

n=0

where the last step uses I0 (2t) = π1
1
XM (r) ≤ √
2 π r!

Rπ

0 e

Z ∞
0

2t cos k dk ≤ e2t . Substituting I (2t) ≤ tr e2t into (3.7) yields
r
r!

Γ(r + 1/2)
br
2
tr−1/2 e−M t dt = √
=
,
2 M 2r+1
2 π r! M 2r+1

and analogously |PM (r)| ≤ 4√Γ(r−1/2)
= 2(2r−1)brM 2r−1 using Γ(r + 1/2) = (r − 1/2)Γ(r − 1/2).
π r! M 2r−1
P
k
Proof of Theorem 1.2. Part (a). By Lemmas 3.1 and 3.2, g(z) = 4ν̃− (M, 2)2 = 1 + ∞
k=4 γk z has
448
γk > 0 for all k ≥ 4. Thus g(z) is strictly increasing on (0, 1) with 1 < g(z) < limz→1− g(z) = 45π
2
355
448
(and 45π2 > 1 via π < 113 , formalized in Lean 4 as archimedes m0 limit gt one). By Lemma 3.3(i),
as d ≥ 2 increases, both XM (0) − XM (d) and PM (0) + PM (d) strictly increase while remaining
positive, yielding (1.8). In the massless limit M ↓ 0 (ω0 (k) = 2 sin(k/2)), the IR singularity at
2 (dk/2)
Pd
k = 0 cancels in XM (0) − XM (d), giving via sin
j=1 sin((2j − 1)k/2):
sin(k/2) =
d

Z π

sin2 (dk/2)
1X 1
dk =
,
π
2j − 1
0 2 sin(k/2)
j=1


Z

 1 π
2
1
sin(k/2) 1 + cos(dk) dk =
1− 2
,
lim PM (0) + PM (d) =
M ↓0
π 0
π
4d − 1

 1
lim XM (0) − XM (d) =
M ↓0
π

 Pd
1
whose product times 4 yields the exact closed form 4ν̃− (0+ , d)2 = π82 1 − 4d21−1
j=1 2j−1 .
Conversely, at d = 1, substituting k = π − 2θ (z = 4/(M 2 + 4) ∈ (0, 1)) gives 4ν̃− (M, 1)2 =
A1 (z) B1 (z), where
4
A1 (z) :=
π

Z π/2

4
π

Z π/2

B1 (z) :=

0

∞
X
cn
p
dθ = 1 +
zn,
2
n+1
1 − z sin θ

cos2 θ

n=1

∞
p
X
2
2
sin θ 1 − z sin θ dθ = 1 −

0

n=1

2n + 1
cn z n .
(2n − 1)(n + 1)

P
cn n
2n+1
Setting T (z) := ∞
n=1 n+1 z > 0 and noting 2n−1 > 1 for all n ≥ 1, we have A1 (z) = 1 + T (z) and
2
B1 (z) < 1 − T (z), whence 4ν̃− (M, 1) < 1 − T (z)2 < 1 for all M > 0. In (3 + 1)D on T2⊥ × Zz with
eB > 0, a charged complex Klein–Gordon field decomposes into two
p real scalar degrees of√freedom
per Landau orbital (n, j) with strictly positive mass MnKG (B) = m2 + (2n + 1)eB ≥ eB > 0,
P∞
1D,KG
KG /N = 2
so EN
(MnKG (B)) vanishes identically for L = 1, d ≥ 2.
Φ
n=0 EN
Part (b)(i): L = 2, d = 2 permanent entanglement. Set ε := M −2 and A = {0, 1}, B = {3, 4}.
TB
Spatial reflection x 7→ 4 − x commutes with both Xsub and Psub
. In the parity-odd subspace
spanned by u1 = √12 (0, 1, −1, 0)⊤ and u2 = √12 (1, 0, 0, −1)⊤ , expanding M XM (r) and M −1 PM (r)
(r = 0, . . . , 4) in powers of ε = M −2 up to O(ε4 ) (derived explicitly in Appendix A and cross-checked
in SymPy in Layer 4) yields for the 2 × 2 block Aodd := 4Xodd Podd − I2 :
Tr(Aodd ) = O(ε4 ),

det(Aodd ) = −

1 4 1 5
ε + ε + O(ε6 ).
16
2

Hence the eigenvalues of Aodd are ± 41 ε2 +O(ε3 ), proving 4ν̃min (2, 2; M )2 = 1− 41 M −4 +O(M −6 ) < 1
for all sufficiently large M .
13


Part (b)(ii): L = 2, d ≥ 3 unconditional separability for all M ≥ 6. Decompose X = X0 + ∆X

0 X
and P TB = P0 + ∆P , where X0 = XAA ⊕ XBB , P0 = PAA ⊕ PBB , ∆X = X ⊤ AB
, and
0
AB
0
−PAB 
∆P = −P ⊤
. Because XAA and PAA are commuting 2 × 2 symmetric Toeplitz matrices,
0
AB

1/2

1/2

the eigenvalues of S0 := 4X0 P0 X0 are precisely µ± (M ) := 4(XM (0) ± XM (1))(PM (0) ± PM (1))
(each of multiplicity 2). Substituting k = π − 2θ with z = 4/(M 2 + 4) ∈ (0, 1/10] (for M ≥ 6)
yields the exact power series
∞
X


cn z n
µ− (M ) = 1 + SA (z) 1 − SB (z) , SA (z) =
,
n+1


µ+ (M ) = 1 + TA (z) 1 − TB (z) ,

TA (z) =

n=1
∞
X

n=1

(2n + 1)cn
n+1

SB (z) =
zn

, TB (z) =

∞
X
n=1
∞
X
n=1

cn z n
,
(2n − 1)(n + 1)
(2n + 1)cn z n
.
(2n − 1)(n + 1)

1 2
In both products the z 1 term cancels identically. Using SA − SB ≥ 29 c2 z 2 = 32
z , TA − TB ≥
10
2 = 5 z 2 , and bounding the remaining geometric tails at z ≤ 1 (certified in exact zero-float
c
z
2
9
32
10

rational arithmetic in Layer 1), we obtain for every M ≥ 6:

δloc (2, M ) := min µ− (M ), µ+ (M ) − 1 ≥ 0.035513 M −4 .
Meanwhile, for every d ≥ 3 and M ≥ 6, every entry of XAB and PAB has separation r ≥ d ≥ 3, so
5
by Lemma 3.3(ii) (and br ≤ b3 = 16
),
∥∆X∥op ≤ 2XM (d) ≤

b3
,
M7

∥∆P ∥op ≤ 2|PM (d)| ≤

b3
.
5M 5

Moreover, because X and X0 are principal submatrices of the infinite Toeplitz symbol (2ωM (k))−1 ∈
√
√
1/2
[(2 M 2 + 4)−1 , (2M )−1 ], we have λmin (X), λmin (X0 ) ≥ (2 M 2 + 4)−1 , ∥X0 ∥op ≤ (2M )−1/2 ,
√
1/2
and ∥P0 ∥op ≤ 12 M 2 + 4. Writing EX := X 1/2 − X0 , the operator square-root Lipschitz bound
p
p
2 +4)1/4
1/2
∥X 1/2 − X0 ∥op ≤ ∥∆X∥op /( λmin (X) + λmin (X0 )) [4] gives ∥EX ∥op ≤ (M √
∥∆X∥op . By
2
Weyl’s perturbation theorem applied to 4X 1/2 P TB X 1/2 − S0 ,
1/2

4X 1/2 P TB X 1/2 − S0 op ≤ 4∥X0 ∥2op ∥∆P ∥op


1/2
+ 4 2∥X0 ∥op + ∥EX ∥op ∥EX ∥op ∥P0 ∥op + ∥∆P ∥op
≤ 0.024777 M −4
for all M ≥ 6 (certified rationally in Layer 1). Since 0.024777 < 0.035513, every eigenvalue of
4X 1/2 P TB X 1/2 is strictly greater than 1 for all M ≥ 6 and all d ≥ 3, proving zero re-entrance
and (1.9).
Remark 3.4 (Larger blocks (L ≥ 3): site-resolved congruence scaling and numerical crossings). For
L ≥ 3, interior sites of A sit at distance ≥ 2 from Ac , causing the global local purity gap δloc (L, M )
to decay faster than M −4 (e.g. δloc (3, M ) = Θ(M −12 )), so an unweighted global Weyl bound
does not capture the sharp sudden-death threshold at (L, d) = (3, 5). Applying the site-resolved
diagonal congruence D = diag(M −2 , M −6 , M −2 ) on each block explains why (L = 3, d = 4) remains
2 − 1) → c
entangled for large M while (L = 3, d = 5) crosses into the PPT regime (M 12 (4ν̃min
3,5 > 0,
verified numerically up to M = 32). Table 2 records high-precision 45-dps numerical crossing
brackets on M ∈ [0.15, 6.0] for (L, d) ∈ {(3, 5), (3, 6), (4, 5), (4, 6)} (clearly distinguished from the
analytically proved all-M ≥ 6 quenching of Theorem 1.2(b)(ii)).

4

Supercritical Magnetic Catalysis and Transverse LLL Quenching

We now prove Theorem 1.3 for the exact (3 + 1)D semi-discrete Wilson–Dirac Hamiltonian (1.10)
and the filled-LLL transverse half-plane state on R2⊥ .
14


Table 1: Layer 2 (70-dps mpmath.iv at M = 0+ via the exact closed form, 75-dps midpoint
quadrature cross-checked against (1.7) to < 10−55 ) single-site (L = 1) Klein–Gordon minimum
2 < 1) occurs exclusively at d = 1; for every
symplectic invariant 4ν̃− (M, d)2 . Entanglement (4ν̃−
2 > 1).
d ≥ 2 and every M > 0 the state is strictly PPT (4ν̃−
M

d = 1 (entangled)

2
d = 2 (PPT; ∆ = 4ν̃−
− 1)

d = 3 (PPT)

d = 4 (PPT)

0+
1/2
1
2
4
10

0.54037965
0.61084663
0.71120004
0.84882636
0.94653882
0.99026689

1.00870867 (+8.7087 × 10−3 )
1.00192637 (+1.9264 × 10−3 )
1.00031981 (+3.1981 × 10−4 )
1.00001344 (+1.3439 × 10−5 )
1.00000015 (+1.5058 × 10−7 )
1.00000000 (+1.4440 × 10−10 )

1.20736252
1.11866596
1.05536857
1.01298641
1.00148991
1.00004772

1.33710265
1.17031620
1.07080533
1.01463619
1.00155190
1.00004807

Table 2: Layer 2 (45-dps numerical bisection on [0.15, 6.0] with directed-rounded 12-decimal brackets) larger-block Klein–Gordon sudden-death crossings Mc (L, d) and implied magnetic quenching
values eBc (m) = max(0, Mc2 − m2 ) at m = 0 and m = 1 (see Remark 3.4).

4.1

L

d

Mc (L, d)

Directed bracket [Mlo , Mhi ]

eBc (m = 0)

eBc (m = 1)

3
3
4
4

5
6
5
6

2.596237
0.981994
3.935007
1.433397

[2.596237148334, 2.596237148336]
[0.981994312180, 0.981994312182]
[3.935006909046, 3.935006909048]
[1.433396858959, 1.433396858961]

6.740447
0.964313
15.484279
2.054627

5.740447
0.000000
14.484279
1.054627

Exact Cauchy-Product Kernel for H3+1D and Excited-Level Convergence

In each excited Landau level n ≥ 1 of (1.10), the 4×4 block Hamiltonian
√ in the Dirac representation
takes the form Hn (k) = (m + 1 − cos k)(σz ⊗ I2 ) + sin k (σx ⊗ σz ) + 2neB (σx ⊗ σx ). It commutes
with the k-independent Hermitian involution Q := σz ⊗ σy , which is strictly local in longitudinal
position z and therefore preserves the A : B bipartition while decoupling Hn (k) unitarily into its
Q = ±1 eigenspace 2 × 2 blocks (NΦ copies each):
√

h(±)
(k)
=
sin(k)
σ
±
2neB σy + m + 1 − cos k σz ,
k ∈ [−π, π].
(4.1)
x
n
(+)

(−)

Although hn (k) and hn (k) are not unitarily equivalent via a k-independent unitary, they satisfy
(−)
(+)
the exact strictly local particle-hole unitary relation hn (k) = −σy hn (k) σy . Their ground-state
projectors therefore obey P (−) (k) = σy I − P (+) (k) σy , so their real-space Hermitian covariances
G = I − 2C satisfy G(−) = −(I ⊗ σy ) G(+) (I ⊗ σy ). In Theorem 1.1(a), the sign flip G 7→ −G
b 7→ −N
b , leaving N
b 2 unchanged, while
leaves W = I + G2 unchanged and maps H0 7→ −H0 , N
(+)
(−)
conjugation by the local unitary I ⊗ σy preserves Λ = IA ⊕ (−IB ). Hence hn and hn have
(n)
identical fermionic logarithmic negativity EN for every bipartition A : B, yielding the exact factor
(+)
of 2 per flux quantum NΦ in each excited level n ≥ 1. Writing hn (k) := hn (k), its dispersion
satisfies (using the polynomial identity formalized in Lean 4 as wilson r1 dispersion identity and
true3d wilson gap identity)

En (k)2 = 2neB + sin2 k + (m + 1 − cos k)2 = An − 2(m + 1) cos k = Rn2 1 − 2ρn cos k + ρ2n , (4.2)
where An := 2neB + (m + 1)2 + 1, κn := (m + 1)/An ∈ (0, 21 ), and
r
2κn
m+1
p
ρn :=
∈ (0, 1),
Rn :=
> 0.
2
ρn
1 + 1 − 4κn
Note immediately that Rn2 (1 + ρ2n ) = An , Rn2 ρn = m + 1, and
p
p
Rn (1 − ρn ) = An − 2(m + 1) = m2 + 2neB.
15

(4.3)

(4.4)


Lemma 4.1 (Exact Cauchy-product kernel and universal (neB)−(d−1/2) correlator bound). For

R π cos(kr)
(n)
2q −q
1
every m ≥ 0, eB > 0, n ≥ 1, and integer r ≥ 0, define Fr := 2π
−π En (k) dk and bq := q 4 .
Then:
(i) (Exact positive Cauchy series)
∞

Fr(n) =

ρrn X
bq+r bq ρ2q
n > 0,
Rn

(n)

Fr+1 < Fr(n) .

(4.5)

q=0

(ii) (Universal Frobenius bound for all r ≥ d ≥ 2) The 2 × 2 vacuum correlator block Cn (r) =
R π eikr
1
− 2π
−π 2En (k) hn (k) dk (r ≥ 1) has Pauli decomposition Cn (r) = −(cx (r)σx + cy (r)σy +
cz (r)σz ) with
i (n)
1√
(n) 
cx (r) = Fr−1 − Fr+1 ,
cy (r) =
2neB Fr(n) ,
4
2!
(n)
(n)
(4.6)
Fr−1 + Fr+1
1
(n)
(m + 1)Fr −
,
cz (r) =
2
2
and satisfies, for every r ≥ d ≥ 2, every m ≥ 0, and every neB > 0,
q

∥Cn (r)∥F = 2 |cx |2 + |cy |2 + |cz |2
(4.7)

3
bd−1 ρd−1
3
n
≤ √ √
≤ bd−1 (m + 1)d−1 (neB)−(d−1/2) .
2
4
2 2 m + 2neB

P∞
p ±ipk
Proof. Since ρn ∈ (0, 1), expanding (1 − ρn e±ik )−1/2 =
and multiplying the
p=0 bp ρn e
two uniformly convergent series projects onto the r-th Fourier mode to yield (4.5). Because
(n)
(n)
bq+r+1 < bq+r and ρn < 1, Fr+1 < Fr term-by-term.
2
√ For (ii), using bq+r ≤ br ≤ br−1 , bq ≤ 1, and (4.4) (Rn (1 − ρn ) = Rn (1 − ρn )(1 + ρn ) ≥
2
m + 2neB), we obtain for every r ≥ d ≥ 2:
(n)

0 < Fr−1 ≤

br−1 ρr−1
bd−1 ρd−1
n
n
√
≤
.
Rn (1 − ρ2n )
m2 + 2neB

Next observe two universal inequalities valid for all m ≥ 0 and all neB > 0:
An
1
2neB
1
−1 is strictly
(1) Since ρn + ρ−1
n = m+1 = (m + 1) + m+1 + m+1 > (m + 1) + m+1 and t 7→ t + t
(n)

decreasing on (0, 1), we have (m+1)ρn < 1. Hence (m+1)Fr
√

r−1

ρd−1

n ·ρn
≤ br (m+1)ρ
Rn (1−ρ2 )

d−1 n
< √m
.
2 +2neB

p

(m + 1)ρn < 1,

n

(2) Since Rn2 > Rn2 (1 − ρn )2 = m2 + 2neB, we have m2 + 2neB ρn < Rn ρn =
√
√
(n)
b
ρd−1
ρrn
√ d−1 n
whence 2neB Fr ≤ b√rm22neB
<
.
+2neB
m2 +2neB

b

Inserting (1) and (2) into (4.6) yields |cx (r)| ≤ 14 U , |cy (r)| ≤ 12 U , and |cz (r)| ≤ 12 U where
b

ρd−1

1
d−1 n
U := √m
. Therefore ∥Cn (r)∥2F = 2(|cx |2 + |cy |2 + |cz |2 ) ≤ 2( 16
+ 14 + 14 )U 2 = 98 U 2 , giving
2 +2neB
2(m+1)
m+1
the first inequality in (4.7). Finally, from (4.3) we have ρn ≤ 2κn = 2neB+(m+1)
2 +1 ≤ neB and
√
√
m2 + 2neB ≥ 2neB, establishing the second inequality in (4.7).
f ,
Proof of Theorem 1.3(a). By exact Landau-level factorization and additivity of EN
∞

D (T2 × A : T2 × B; B)
X (n)
EN
1D,D
⊥
⊥
= EN
(A : B; m) + 2
EN (A : B; m, B).
NΦ
n=1

16


KG /N =
Table 3: Layer 2 (50-dps mpmath) comparison of charged complex Klein–Gordon (EN
Φ
P
1D,KG
KG
2 n≥0 EN
(Mn )) versus the exact (3 + 1)D semi-discrete Wilson–Dirac Hamiltonian (1.10)
(rw = 1) per flux quantum NΦ at m = 1. Panel A: (L, d) = (2, 3) (bosonic separability proved
unconditionally for B/Bc ≥ 35 by Theorem 1.2(b)(ii), labelled “0 (Thm. 1.2)”, and verified
numerically to be PPT at B/Bc ∈ {0.5, 1, 5}, labelled “0 (num. PPT)”); Panel B: (L, d) = (3, 5)
(finite-field numerical bosonic crossing at B/Bc = 5.740447). Infinite excited Dirac sums are
converged to < 10−12 via direct summation plus 16-point Gauss–Legendre Euler–Maclaurin tail
acceleration (cross-checked at N = 60 vs. N = 100).

B/Bc

KG
EN
/NΦ

D
EN
/NΦ

1D,D
LLL EN
(m = 1)

Excited tail

Analytic UB (1.11)

Panel A: (L, d, m) = (2, 3, 1) (proved KG quenching for B/Bc ≥ 35)
0.5
0 (num. PPT) 0.03738479
0.01439758
2.2987 × 10−2
1.0
0 (num. PPT) 0.02229942
0.01439758
7.9018 × 10−3
5.0
0 (num. PPT) 0.01461059
0.01439758
2.1301 × 10−4
35.0
0 (Thm. 1.2)
0.01439789
0.01439758
3.0826 × 10−7
100.0
0 (Thm. 1.2)
0.01439758
0.01439758
5.5123 × 10−9

1.3659 × 102
2.4147 × 101
4.3195 × 10−1
3.3319 × 10−3
2.4147 × 10−4

Panel B: (L, d, m) = (3, 5, 1) (bosonic crossing at B/Bc = 5.740447)
0.5
2.9630 × 10−6 0.00091910
0.00069875
2.2035 × 10−4
−7
1.0
8.3585 × 10
0.00073916
0.00069875
4.0414 × 10−5
−8
3.0
2.2229 × 10
0.00069942
0.00069875
6.7503 × 10−7
−10
5.0
7.4890 × 10
0.00069880
0.00069875
5.0763 × 10−8
6.0
0 (num. PPT) 0.00069877
0.00069875
1.8178 × 10−8
10.0
0 (num. PPT) 0.00069875
0.00069875
7.9170 × 10−10
50.0
0 (num. PPT) 0.00069875
0.00069875
7.8319 × 10−15

2.3018 × 103
1.0173 × 102
7.2507 × 10−1
7.2789 × 10−2
3.2044 × 10−2
3.2168 × 10−3
2.3018 × 10−6

(n)

For each n ≥ 1, the 2L × 2L off-diagonal block CAB consists of L2 spinor blocks Cn (rij ) with
(n)
rij ≥ d ≥ 2. By Lemma 4.1(ii), ∥CAB ∥F ≤ 34 bd−1 L(m + 1)d−1 (neB)−(d−1/2) . Combining Cauchy–
√
(n)
(n)
(n)
(n)
Schwarz (∥CAB ∥1 ≤ 2L ∥CAB ∥F ) with Theorem 1.1(b) (EN ≤ 2∥CAB ∥1 ) and multiplying by
spin degeneracy 2 gives
√
(n)
2 EN (A : B; m, B) ≤ 3 2 bd−1 L3/2 (m + 1)d−1 (eB)−(d−1/2) n−(d−1/2) .
Summing over n ≥ 1 converges unconditionally for every d ≥ 2 (since d− 12 ≥ 23 > 1), proving (1.11).
1D,D
To verify strict positivity EN
(A : B; m) > 0 for every m ≥ 0 via Theorem 1.1(b), note
(0)
(0)
that for m > 0 the LLL correlator satisfies |ηm (r)| = 14 (Fr−1 − Fr+1 ) > 0 by Lemma 4.1(i) (at
n = 0, ρ0 = (m + 1)−1 < 1), while at m = 0 (E0 (k) = 2 sin(k/2)) direct integration gives
Z π
Z π
sin k sin(kr)
1
2r
1
η0 (r) = −
dk = −
cos(k/2) sin(kr) dk = −
̸= 0
2π 0 2 sin(k/2)
2π 0
π(4r2 − 1)
1D,D
for every r ≥ 1. Thus CAB (m) ̸= 0 and EN
(A : B; m) > 0 for every m ≥ 0.

Table 3 displays 50-dps mpmath results for the exact (3 + 1)D semi-discrete Wilson–Dirac
Hamiltonian (1.10) versus charged Klein–Gordon across two panels: Panel A at (L, d, m) = (2, 3, 1)
(where bosonic quenching at B/Bc ≥ 35 is proved unconditionally by Theorem 1.2(b)(ii)) and
Panel B at (L, d, m) = (3, 5, 1) (crossing
numerical bosonic death threshold B/Bc = 5.740447).
P the1D,KG
KG
All KG Landau levels (EN /NΦ = 2 n≥0 EN
(MnKG (B)), reflecting the two real components of
a complex scalar) are evaluated explicitly with zero hard-coded mass skips, and excited Dirac sums
(n)
are converged to < 10−12 via direct summation (to 2EN < 10−14 ) or direct summation (n ≤ 100)
plus 16-point Gauss–Legendre Euler–Maclaurin acceleration of the infinite tail (cross-checked
against n ≤ 60 to < 3 × 10−13 ).

17


4.2

Transverse LLL Half-Plane Quenching and Continuum Modular Remark

Proof of Theorem 1.3(b). In the Landau gauge A = (0, Bx, 0) on the infinite transverse plane R2⊥ ,
the normalized LLL orbitals with guiding center x0 = ky /(eB) are
1
ψky (x, y) = p eiky y
Ly


eB
π

1/4


eB
2
exp − (x − x0 ) .
2

√
√
Set s := x0 eB and u := d⊥ eB > 0. Because the half-planes A⊥ = {x ≤ −d⊥ /2} and
B⊥ = {x ≥ d⊥ /2} are translation-invariant along y, distinct ky orbitals remain strictly orthogonal
on A⊥ , B⊥ , and the intervening strip |x| < d⊥ /2. Hence the filled-LLL Slater determinant
factorizes across ky , and √
each occupied orbital ky induces a pure three-party single-particle state
√
√
pA |100⟩ + pB |010⟩ + 1 − a|001⟩, where
pA (s) =

u

1
erfc
+s ,
2
2

pB (s) =

u

1
erfc
−s ,
2
2

a(s) = pA (s) + pB (s) ∈ (0, 1).

Tracing out the intervening strip yields the rank-2 two-mode mixed state
 √

√
√
√
ρAB (s) = (1 − a)|00⟩⟨00| +
pA |10⟩ + pB |01⟩
pA ⟨10| + pB ⟨01| .
√

pA
pA pB

√

pA pB 
, for which p00 = 1 − a, p11 = 0, and
pB
B
|α|2 = pA pB . Both the ordinary partial transpose ρTAB
(whose sole negative eigenvalue is 12 (1 − a −
p
(1 − a)2 + 4pA pB )) and the fermionic two-mode formula (2.13) yield the identical logarithmic

Its 2 × 2 correlation matrix is C(s) =

negativity


p
f (s) := log a(s) + (1 − a(s))2 + 4pA (s)pB (s)
= log 1 + p

(4.8)

!

4pA (s)pB (s)

.

(1 − a(s))2 + 4pA (s)pB (s) + (1 − a(s))
√
R
P
eB ∞
Taking the Ly → ∞ thermodynamic limit L1y ky f (s) → 2π
−∞ f (s) ds proves (1.12).
To prove the matching-order two-sided bounds (1.13) for every u > 0:
 Lower bound. Since 4pA pB ≤ a2 , we have (1 − a)2 + 4pA pB ≤ 1 (cleared integer core formalized
in Lean 4 as lll radicand le one int), so the denominator in (4.8) is at most 2 and the
argument of log lies in [1, 2]. Using log(1 + t) ≥ 23 t for t ∈ [0, 1] (since log 2 > 2/3) gives
f (s) ≥ 43 pA (s)pB (s). Restricting to |s| ≤ u/2 and applying Komatsu’s lower Mills-ratio bound
−x2

2

erfc(x) ≥ √2π x+e√x2 +2 (x ≥ 0), together with ( u2 + s)2 + ( u2 − s)2 = u2 + 2s2 (formalized as lll
transverse exponent identity) and u2 ± s ≤ u, we obtain
4
ILLL (u) ≥
3

2

2

1 e−u /2−2s
2
√
ds =
2
2
3
−u/2 π (u + u + 2)

Z u/2

r


2
2
u
e−u /2
√
.
erf √
π
2 (u + u2 + 2)2

R∞
 Sharp matching-order upper bound (four-interval split). By symmetry, ILLL (u) = 2 0 f (s) ds.
Split [0, ∞) at u/4, u/2, and 3u/5:
(1) Core s ∈ [0, u/4]: Concavity of erf on [0, ∞) gives 1 − a(s) = 12 (erf( u2 + s) + erf( u2 − s)) ≥
2

u
u
u
u
e√−x
1
2 erf(u). Since 2 + s ≥ 2 and 2 − s ≥ 4 , the upper Mills bound erfc(x) ≤ π x (x > 0)
−u2 /2−2s2

2

2

e
4
−u /2−2s . Using f (s) ≤ 2pA pB ≤ 4pA pB yields
gives pA (s)pB (s) ≤ 4π(u
2 /4−s2 ) ≤ 3πu2 e
1−a
erf(u)

Z u/4
2
0

8
4 −u2 /2
f (s) ds ≤
·
e
erf(u) 3πu2
18

Z ∞
0

2

16 e−u /2
2
e−2s ds = √
.
3 2π erf(u) u2


Table 4: Layer 2 (40-dps mpmath) transverse LLL half-plane negativity integral ILLL (u) ver2
sus the matching-order
Θ(u−2 e−u /2 ) two-sided Mills-ratio bounds (1.13) and asymptotic ratio
p
2
ILLL (u)/( 2/π u−2 e−u /2 ).
√
u = d⊥ eB
0
1/2
1
2
3
4
5
8

Lower bound (1.13)
–
4.4938 × 10−2
2.9509 × 10−2
3.4707 × 10−3
1.4770 × 10−4
2.6262 × 10−6
1.9068 × 10−8
2.5911 × 10−17

Exact ILLL (u)
0

1.752609 × 10
9.864861 × 10−1
3.877466 × 10−1
2.428325 × 10−2
8.502583 × 10−4
1.464918 × 10−5
1.073981 × 10−7
1.510059 × 10−16

Upper bound (1.13)

Asymptotic ratio

–
1.9603 × 101
3.4751 × 100
3.1151 × 10−1
1.6043 × 10−2
3.3194 × 10−4
2.4089 × 10−6
1.3537 × 10−15

–
0.350250
0.801226
0.899530
0.863333
0.875687
0.902979
0.956439
2

(2) Shoulder s ∈ [u/4, u/2]: Here 1 − a(s) ≥ 12 erf(u), pB (s) ≤ 12 , and pA (s) ≤ 21 e−(3u/4) , so
R u/2
−9u2 /16
−9u2 /16
A pB
f (s) ≤ 2p1−a
≤ e erf(u) , giving 2 u/4 f (s) ds ≤ u 2e erf(u) .
u
(3) Transition s ∈ [u/2, 3u/5]: Here s − u2 ∈ [0, 10
] and s + u2 ≥ u, so 1 − a(s) = 12 (erfc(s −
u
u
1
u
1 −u2
. Thus
2 ) − erfc(s + 2 )) ≥ 2 (erfc( 10 ) − erfc(u)) > 0, pB (s) ≤ 1, and pA (s) ≤ 2 e
2
2
R 3u/5
2pA
2e−u
2u e−u
f (s) ≤ 1−a ≤ erfc(u/10)−erfc(u) , giving 2 u/2 f (s) ds ≤ 5(erfc(u/10)−erfc(u)) .
p
√
2
11
u and f (s) ≤ 2 pA (s) ≤ 2 e−w /2 . Using
(4) Far tail s ∈ [3u/5, ∞): Here w := s + u2 ≥ 10
√
R∞
2
2
2
w
e−w /2 ≤ 11u/10
e−w /2 integrates explicitly to 2 3u/5 f (s) ds ≤ 2011u2 e−121u /200 .
2

Summing (1)–(4) proves (1.13). Because the three terms in RLLL (u) decay as e−9u /16 ,
2
2
2
e−99u /100 , and e−121u /200 (all strictly faster than e−u /2 ), both the lower and upper bounds
2
scale as Θ(u−2 e−u /2 ) as u → ∞ (with asymptotic upper-to-lower ratio 16).
Remark 4.2 (Continuum heuristic: longitudinal modular locality on T2⊥ ×Rz ). While the longitudinal
lattice Zz breaks continuous Lorentz boosts, in the continuum (3 + 1)D theory on T2⊥ × Rz the
transverse magnetic field tensor Fxy = B is invariant under longitudinal (t, z)-boosts. Heuristically,
because distinct Landau orbitals decouple under the free Hamiltonian, the wedge algebra M(Wz )
(Wz = {z > |t|}) is expected to factorize across Landau levels (as a Z2 -graded tensor product in
the fermionic case), with the modular operator acting independently on each Landau sector as the
standard (1 + 1)D Bisognano–Wichmann boost [5, 6] even at B ≫ Bc .
Table 4 verifies the sharp matching-order sandwich (1.13) across u ∈ {0, 1/2, 1, 2, 3, 4, 5, 8} in
40-dps mpmath.

5

Exact U (1) Charge-Superselection Negativity Dichotomy

f never vanishes for
Theorem 1.1(b) guarantees that the unconstrained fermionic negativity EN
CAB =
̸ 0. In gauge theories with a local conserved U (1) electric charge, however, physically
accessible local operations must commute with local charge operators QA and QB [10], projecting
P
U (1)
ρAB onto ρAB = qA ,qB (ΠqA ⊗ ΠqB )ρAB (ΠqA ⊗ ΠqB ). We now prove Theorem 1.4.

5.1

Wick-Factorized Sector PPT Criterion

Proof of Theorem 1.4(a). On two Dirac spinor sites A = {0} (modes 1, 2) and B = {d} (modes
3, 4), the local charge Hilbert spaces decompose as HA = H0 ⊕ H1 ⊕ H2 with dimensions (1, 2, 1),
and identically for HB . Consequently, in every charge sector (qA , qB ) ̸= (1, 1), at least one local
factor has dimension 1, so that sector’s reduced block is automatically separable and PPT. The

19


sole sector capable of supporting U (1)-SSR negativity is (qA , qB ) = (1, 1), spanned by the ordered
two-particle basis |I⟩ = c†i1 c†i2 |0⟩ (i1 < i2 ) corresponding to {|10, 10⟩, |10, 01⟩, |01, 10⟩, |01, 01⟩}.
For 0 < C < I, the particle-conserving Gaussian state admits the exponential representation
ρAB = det(I − C) exp c† log(C(I − C)−1 )c (extending to 0 ≤ C ≤ I by continuity). By Wick’s
theorem, every matrix element in the (1, 1) sector evaluates without sign ambiguity to

 
⟨I|ρAB |J⟩ = det(I − C) det C(I − C)−1 I,J
(verified symbolically across all 16
entries in Layer 4). Evaluating this determinant for C(0) =
ξ iη 
diag(a, 1 − a) and C(d) = iη −ξ yields the exact X-state block


p10,10
0
0
−η 2
 0
p10,01
ξ2
0 
,
ρ(1,1) = 
(5.1)
 0
ξ2
p01,10
0 
−η 2
0
0
p01,01
with exact perfect-square diagonals p10,10 = (a2 − ξ 2 + η 2 )2 , p10,01 = p01,10 = (a(1 − a) + ξ 2 − η 2 )2 ,
and p01,01 = ((1 − a)2 − ξ 2 + η 2 )2 . Taking the ordinary bosonic partial transpose TB swaps
B
(−η 2 ) ↔ (+ξ 2 ), decoupling ρT(1,1)
into two 2 × 2 Hermitian blocks:

B1 =


p10,10
ξ2
,
ξ2
p01,01


B2 =


p10,01 −η 2
.
−η 2 p10,01

Because 0 ≤ C ≤ I, the 2×2 principal minors of C on modes (1, 3) and (2, 4) satisfy a2 −ξ 2 ≥ 0 and
(1 − a)2 − ξ 2 ≥ 0, whence both a2 − ξ 2 + η 2 ≥ η 2 ≥ 0 and (1 − a)2 − ξ 2 + η 2 ≥ η 2 ≥ 0 unconditionally.
√
Therefore p10,10 p01,01 = (a2 − ξ 2 + η 2 )((1 − a)2 − ξ 2 + η 2 ), and the smaller eigenvalue λ1 of B1
(given by (1.16)) is strictly negative iff ξ 2 > (a2 − ξ 2 + η 2 )((1 − a)2 − ξ 2 + η 2 ). Similarly, the 2 × 2
principal minor of C on modes (1, 4) satisfies a(1 − a) − η 2 ≥ 0, so a(1 − a) + ξ 2 − η 2 ≥ ξ 2 ≥ 0.
Factoring λ2 = p10,01 − η 2 as (1.17) (formalized in Lean 4 as u1 ssr block2 factorization), the
second factor a(1 − a) + ξ 2 − η 2 + |η| is strictly positive whenever η ̸= 0, so λ2 < 0 ⇐⇒
U (1)
U (1)
|η| + η 2 − ξ 2 > a(1 − a). Since Tr(ρAB ) = 1 and all other eigenvalues of (ρAB )TB are non-negative,
U (1)
∥(ρAB )TB ∥1 = 1 + 2 max(0, −λ1 ) + 2 max(0, −λ2 ), proving (1.15).

5.2

Sharp Wilson–Dirac Distance and rw Dichotomy

Proof of Theorem 1.4(b). Case (i): d = 1, rw = 1 (all-mass survival and (3 + 1)D lower bound).
At m = 0, E0 (k) = 2 sin(k/2) gives by elementary integration:
Z π
sin2 k
1
2
1 1
|η(1; 0)| =
dk =
,
a(0) = − ,
2 π
2π 0 2 sin(k/2)
3π
Z π
1
cos k(cos k − 1)
1
ξ(1; 0) =
dk =
.
2π 0
2 sin(k/2)
3π
2
Hence 0 < ξ(1; 0) = 12 |η(1; 0)| and |η(1; 0)| + η(1; 0)2 − ξ(1; 0)2 − a(0)(1 − a(0)) = 3π
+ 3π4 2 − 14 >
0.097 > 0.
Now let m > 0, so Em (k)2 = (m + 1)2 + 1 − 2(m + 1) cos k ≥ m2 > 0 and all Fr (m) :=
R
π
cos(kr)
1
−1 < 1).
π 0 Em (k) dk are finite and strictly positive by Lemma 4.1(i) (at n = 0, ρ0 = (m + 1)

 Positivity ξ(1; m) > 0: Folding onto [0, π/2] via k 7→ π − k gives

Z π
cos k cos k − (m + 1)
1
ξ(1; m) =
dk
2π 0
Em (k)


Z π/2
m + 1 + cos k m + 1 − cos k
1
=
cos k
−
dk.
2π 0
Em (π − k)
Em (k)

20


Squaring the two positive fractions gives
 

sin2 k
sin2 k
1−
− 1−
Em (π − k)2
Em (k)2


1
1
2
= sin k
−
> 0,
Em (k)2 Em (π − k)2

(m + 1 + cos k)2 (m + 1 − cos k)2
−
=
Em (π − k)2
Em (k)2


since Em (π − k)2 − Em (k)2 = 4(m + 1) cos k > 0 on (0, π/2), proving ξ(1; m) > 0.

d
 Exact integration-by-parts identity for m > 0: Integrating dk
sin k Em (k) = cos k Em (k) +
(m+1) sin2 k
over [0, π] gives
Em (k)

Z π
0


cos k (m + 1)2 + 1 − 2(m + 1) cos k + (m + 1) sin2 k
dk = 0,
Em (k)

1
whence ((m + 1)2 + 1)F1 (m) = m+1
2 (F0 (m) + 3F2 (m)). Using |η(1; m)| = 4 (F0 − F2 ) and
2ξ(1; m) = −(m + 1)F1 + 12 (F0 + F2 ),


4 |η(1; m)| − 2ξ(1; m) = 4(m + 1)F1 (m) − F0 (m) + 3F2 (m)

=

2m(m + 2)
4(m + 1)2 − 2((m + 1)2 + 1)
F1 (m) =
F1 (m) > 0
m+1
m+1

(numerator identity formalized in Lean 4 as wilson d1 v minus 2u coeff). Thus |η(1; m)| >
2ξ(1; m) > 0, giving η(1; m)2 − ξ(1; m)2 > 34 η(1; m)2 > 0.
k
=
 Strict margin |η(1; m)| > a(m)(1 − a(m)) for all m > 0: Rationalizing 1 − m+1−cos
Em (k)
sin2 k
Em (k)(Em (k)+m+1−cos k) yields

1
a(m) =
2π

Z π
0

sin2 k
 dk,
Em (k) Em (k) + m + 1 − cos k

1
|η(1; m)| =
2π

Z π
0

sin2 k
dk.
Em (k)

For every k ∈ (0, π), Em (k) + m + 1 − cos k > 2m, so for all m ≥ 12 we have a(m)(1 − a(m)) <
1
a(m) < 2m
|η(1; m)| ≤ |η(1; m)|. For m ∈ (0, 12 ], since ∂m (Em (k)2 ) = 2(m + 1 − cos k) > 0 on
(0, π), both Em (k) and Em (k) + m + 1 − cos k increase strictly with m, so the positive integrands
above show that a(m) and |η(1; m)| are strictly decreasing in m. Since a(m) < a(0) = 12 − π1 < 12 ,
18
49
we have a(m)(1 − a(m)) < 14 − π12 < 41 − 484
= 121
(using π < 22
by the positive
7 ). Meanwhile,
P
2 2q
series (4.5) at m = 12 (ρ0 = 23 ), keeping only q = 0, 1 of |η(1; 12 )| = ρ40 ∞
b
(b
q=0 q q − bq+2 ρ0 )ρ0
yields


5 4 4
1
3 4
1 1 1
1
|η(1; m)| ≥ |η(1; 2 )| >
1− ·
+ ·
−
·
6
8 9
6 2 2 16 9 9
5
13
37
18
=
+
=
>
36 972
243
121
(formalized as archimedes wilson d1 margin: 18 × 243 = 4374 < 4477 = 37 × 121).
U (1)

Combining |η(1; m)| > a(m)(1 − a(m)) with η(1; m)2 − ξ(1; m)2 > 0 gives λ2 < 0 and EN ({0} :
{1}; m) > 0 for every m ≥ 0.
For (3+1)D on T2⊥ ×Zz under physical total-charge local U (1) superselection, let DU (1)tot denote
P
P
(n,j)
(n,j)
dephasing onto eigenspaces
of the total local charges QA = n,j QA and QB = n,j QB ,
N
and let Dorb := n,j Dn,j denote finer per-orbital local charge dephasing. Because every local
(n,j)

orbital charge operator QA commutes with QA , Dorb is a local quantum channel satisfying
Dorb ◦ DU (1)tot = Dorb ; moreover, fixing local U (1) charges fixes local fermion parity within each
sector, rendering the ordinary partial transpose TB free of Jordan–Wigner sign ambiguity across
21


decoupled particle-conserving orbitals. By monotonicity of logarithmic negativity under LOCC [21]
and additivity over tensor products,
U (1)tot

EN


U (1)
(ρ) = EN DU (1)tot (ρ) ≥ EN Dorb (ρ) ≥ NΦ EN ({0} : {1}; m) ∝ B,

proving (1.18).
Case (ii): d = 2 (sharp critical large-mass transition at rw = 1). Set ε := (m + rw )−1 and
expand the negative-energy projector of h(k) = sin k σx + (m + rw (1 − cos k))σz up to O(ε5 ).
Integrating Fourier harmonics over [−π, π] (derived explicitly in Appendix A and cross-checked in
SymPy in Layer 4) gives
2 −9
1
12rw
a = ε2 +
ε4 + O(ε6 ),
8
128
1
3
ξ(2) = − ε2 + ε4 + O(ε6 ),
16
64
3 − 3r
rw 2 2rw
w 4
|η(2)| =
ε +
ε + O(ε6 ),
8
32

whose substitution into |η(2)| + η(2)2 − ξ(2)2 − a(1 − a) yields (1.19). At rw = 1, the ε2 coefficient
7
vanishes identically and the ε4 coefficient evaluates to − 256
< 0. Meanwhile, for every rw > 0 as
ε → 0, Block 1 satisfies
√


 4r2 + 3 4
1 4
ε + O(ε6 ) >
ε + O(ε6 ) = ξ(2)2 ,
p10,10 p01,01 = a2 − ξ(2)2 + η(2)2 1 + O(ε2 ) = w
256
256
U (1)

so λ1 > 0 unconditionally at large m. Hence the large-m sign of EN at d = 2 is controlled solely
by (1.19): asymptotic death for rw ≤ 1, and large-mass rebirth for rw > 1.
Case (iii): d ≥ 3 (universal large-mass U (1)-SSR sudden death). For any rw > 0 and d ≥ 3,
the lowest power of ε = (m + rw )−1 carrying cos(dk) or sin(dk) is εd , so |ξ(d)|, |η(d)| = O(m−d ) =
√
1
O(m−3 ), whereas a(1 − a) = 18 m−2 + O(m−3 ) and p10,10 p01,01 = 64
m−4 + O(m−5 ) ≫ O(m−6 ) =
2
ξ(d) . Hence λ1 , λ2 > 0 for all sufficiently large m.
Remark 5.1 (Multi-orbital superadditivity and activation under total-U (1) superselection). Because
total-charge dephasing DU (1)tot retains coherences between distinct orbital occupations sharing
U (1)

U (1)

the same total charges (QA , QB ), EN tot can strictly exceed NΦ EN
when NΦ ≥ 2 (while at
d ≥ 3 and sufficiently large m, both sides can vanish). In Layer 4, exact brute-force 256 × 256
fermionic Fock-space projection of two identical LLL orbitals (NΦ = 2, incorporating explicit
′
′
Jordan–Wigner Koszul grading signs (−1)q(a2 )q(b1 )+q(a2 )q(b1 ) ) confirms strong superadditivity at
U (1)
d = 1, m = 0 (EN tot ≈ 0.360 > 2 × 0.0617) and multi-orbital activation at d = 2, rw = 1, m = 0
U (1)
U (1)
(EN = 0 per single orbital, yet EN tot > 4 × 10−4 > 0 for two copies). Accordingly, the d = 2
death threshold in Theorem 1.4(b)(ii) is strictly a single-orbital (1 + 1)D result, whereas (1.18)
provides an unconditional linear-B lower bound for (3 + 1)D total-U (1) catalysis at d = 1, rw = 1.
Table 5 confirms all three single-orbital regimes of Theorem 1.4(b) across d ∈ {1, 2, 3}, rw ∈
{0.5, 1.0, 1.5}, and m ∈ {0.0, 0.5, 1.0, 2.0, 4.0} (note that the half-shifted midpoint rule with
Nquad = 32768 avoids the k = 0 jump discontinuity at m = 0 and agrees with the exact analytic
m = 0 values to < 3 × 10−10 ).

6

Four-Layer Verification Architecture and Honest Scope Disclosure

Every quantitative claim in this paper is backed by an open four-layer certificate suite in the
companion MIT repository (github.com/lluiseriksson/magnetic-vacuum-negativity-lean4):

22


Table 5: Layer 2 (Nquad = 32768 half-shifted midpoint quadrature) comparison of unconstrained
f versus single-orbital U (1)-SSR negativity E U (1) and Block 2 margin
fermionic negativity EN
N
∆2 := |η| + η 2 − ξ 2 − a(1 − a) on two-site (1 + 1)D Wilson–Dirac spinors.
EN

U (1)

Block 2 margin ∆2

0.496105
0.453868
0.381268
0.280349
0.180689

0.061713
0.045870
0.028265
0.013306
0.004925

+9.7302 × 10−2
+1.2337 × 10−1
+1.0371 × 10−1
+7.4913 × 10−2
+4.7211 × 10−2

0.0
1.0
4.0
0.0
0.5
1.0
2.0
4.0
0.0
0.5
1.0
2.0
4.0

0.037089
0.021240
0.002845
0.094053
0.073758
0.046383
0.021998
0.008156
0.127844
0.097730
0.064226
0.032930
0.013308

0.000000
0.000000
0.000000
0.000000
0.000000
0.000000
0.000000
0.000000
0.000000
0.002038
0.000964
0.000260
0.000043

−1.2831 × 10−1
−2.3994 × 10−2
−3.0307 × 10−3
−5.7041 × 10−2
−6.6101 × 10−3
−1.8996 × 10−3
−3.5312 × 10−4
−4.4451 × 10−5
−2.3625 × 10−2
+1.1201 × 10−2
+8.8001 × 10−3
+4.8798 × 10−3
+2.0366 × 10−3

0.0
1.0
4.0

0.039584
0.007263
0.000219

0.000000
0.000000
0.000000

−9.1217 × 10−2
−2.0978 × 10−2
−4.2719 × 10−3

d

rw

m

f
EN

1
1
1
1
1

1.0
1.0
1.0
1.0
1.0

0.0
0.5
1.0
2.0
4.0

2
2
2
2
2
2
2
2
2
2
2
2
2

0.5
0.5
0.5
1.0
1.0
1.0
1.0
1.0
1.5
1.5
1.5
1.5
1.5

3
3
3

1.0
1.0
1.0

Layer 1. Zero-Float Exact Rational Certification (src/verify zero float.py). Audited by its
own Python AST scanner (AST=(0, 0, 0): zero float literals, zero float calls, zero
floating-point imports), guarded against python -O, and supporting read-only --check
/ custom --out verification modes. Using exact fractions.Fraction arithmetic, it
certifies γk > 0 for 4 ≤ k ≤ 79, the 3-region tail bound T1 + T2 + T3 < 7.338842 < 15
2
for all k ≥ 80 (Lemma 3.2), the L = 2, d ≥ 3, M ≥ 6 rational local-purity dominance
0.024777 < 0.035513 (Theorem 1.2(b)(ii)), the rational lower bound 448·1132 /(45·3552 ) =
5720512/5671125 > 1, the two-mode cleared inequality, and the d = 2, rw = 1 quartic
7
coefficient − 256
.
Layer 2. High-Precision Interval and Multi-Precision Certification (src/hp certify.py). Supports --check / --out modes and certifies Table 1 (M = 0+ in 70-dps mpmath.iv;
finite M in 75-dps midpoint quadrature cross-checked to < 10−55 against (1.7)), Table 2
(45-dps numerical bisection on [0.15, 6.0] with directed-rounded 12-dp brackets), Table 3
(50-dps mpmath for the exact (3 + 1)D semi-discrete Wilson–Dirac Hamiltonian (1.10)
with 16-point Gauss–Legendre Euler–Maclaurin excited-level convergence and explicit
2
KG evaluation), Table 4 (40-dps mpmath with matching-order Θ(u−2 e−u /2 ) bounds),
and Table 5 (Nquad = 32768 half-shifted midpoint quadrature).
Layer 3. Pure-Init Lean 4.36.0 Formalization (Core.lean in the lean/ package). Machineverifies 20 theorems with zero Mathlib dependencies, zero sorry, zero native decide,
and axioms strictly in {propext, Quot.sound} (audited by lean/check axioms.py). The
substantive formal core consists of the two decisive rational certificates of Lemma 3.2
(gamma pos 4 to 79 exact and tail bound k80 exact), verified directly by Lean 4’s kernel
via decide, complemented by 18 cleared integer/polynomial lemmas (including kg middle
factor lt four, telescope inv prod exact, the scalar prototype kubo ando sum identity

23


mirroring D− + D+ = 2W , and cleared integer inequality cores fermionic 2mode denom
le two int, lll radicand le one int, true3d wilson gap identity, u1 ssr block2 factor
ization, wilson d1 v minus 2u coeff, and archimedes wilson d1 margin). Honest scope
disclosure: Lean 4 checks only the cleared integer statements and the exact rational
kernel certificates above; continuous analytic arguments (elliptic integrals, Soni’s Bessel
ODE proof, operator square-root perturbation, Kubo–Ando matrix polar factorization,
and infinite-dimensional Landau decompositions) are proved analytically in Sections 2–5
and Appendix A and cross-checked symbolically and numerically in Layers 2 and 4.
Layer 4. Deterministic Regression and Symbolic Suite (tests/test magnetic vacuum.py). Runs
under pytest -v -W error, independently verifying Kubo–Ando identities, the additive
lower-bound conjecture on 500 adversarial multi-mode states, SymPy symbolic expansions
of Lemma 3.1 Taylor coefficients, Theorem 1.2(b)(i) parity-odd L = 2, d = 2 block,
Theorem 1.4(a) Wick probabilities, and (1.19), exact 256 × 256 two-orbital U (1)-SSR
superadditivity and d = 2 activation (Remark 5.1), and exact digit-by-digit agreement
between Tables 1–5 in paper/main.tex and certificates/layer2 hp cert.json.

7

Discussion

Our four theorems establish a sharp, non-asymptotic picture of vacuum entanglement in supercritical
magnetic fields. At the level of unconstrained Gaussian correlations, relativistic bosons and
fermions exhibit an exact structural inversion under B ≫ Bc : for single-site slabs
p (L = 1, d ≥ 2)
and two-site slabs (L = 2, d ≥ 3), bosonic zero-point Landau shifts MnKG (B) = m2 + (2n + 1)eB
unconditionally quench spacelike negativity (with exact zero for all eB > 0 at L = 1, d ≥ 2, and
exact zero with zero re-entrance for all eB > 0 with eB ≥ 36 − m2 at L = 2, d ≥ 3), whereas
L = 2, d = 2 proves that sudden death is not universal at small separations. Conversely, for
the exact (3 + 1)D semi-discrete Wilson–Dirac Hamiltonian (1.10), the spin-polarized lowest
Landau level preserves its bare longitudinal mass M0D = m and amplifies longitudinal vacuum
negativity linearly in B with an unconditionally UV-finite O(B −(d−1/2) ) excited-level tail for
every d ≥ 2 (Theorem 1.3(a)). Across transverse half-planes in the filled LLL on R2⊥ , spatial
2
negativity obeys matching Θ(u−2 e−u /2 ) Gaussian quenching (Theorem 1.3(b)), contrasting sharply
with longitudinal catalysis and continuum longitudinal modular locality (Remark 4.2). Finally,
enforcing local U (1) charge superselection (Theorem 1.4) shows that linear-B gauge-invariant
catalysis survives unconditionally from below at nearest-neighbor separation (d = 1, rw = 1), while
single-orbital U (1)-SSR exhibits a critical large-mass transition at d = 2, rw = 1 (and multi-orbital
total-U (1) superselection displays strong superadditivity and activation at d = 2, Remark 5.1).
Extending the exact U (1)-SSR analysis to multi-orbital blocks and non-Abelian SU (N ) lattice
gauge theories remains an attractive open direction.
AI-Assistance Disclosure. This research and its four-layer verification pipeline (Python
rational/interval certificates, SymPy symbolic checks, pure-Init Lean 4.36.0 formalization, and
manuscript typesetting) were developed by the author in collaboration with Google Antigravity,
with every proof step, formal certificate, and numerical table audited independently.

A

Explicit Elementary Derivations of Series and Elliptic Reductions

For complete self-containment without external reliance on symbolic algebra, we record the
elementary steps behind the three series/integral reductions referenced in Sections 3 and 5.

24


A.1

Elliptic-Integral Reduction for Lemma 3.1

R π/2
sin2p θ (1 − z sin2 θ)−1/2 dθ and Ip := 0 sin2p θ (1 − z sin2 θ)1/2 dθ
R π/2
sin2 θ)
√
(J0 = K(z), I0 = E(z)). Directly, J1 = z1 0 1−(1−z
dθ = K(z)−E(z)
. Integrating the exact
z
2
For z ∈ (0, 1), let Jp :=

R π/2
0

1−z sin θ

derivatives
 1 − 2(1 + z) sin2 θ + 3z sin4 θ
d
,
sin θ cos θ (1 − z sin2 θ)1/2 =
dθ
(1 − z sin2 θ)1/2


d
sin θ cos θ (1 − z sin2 θ)3/2 = 1 − (2 + 4z) sin2 θ + 5z sin4 θ (1 − z sin2 θ)1/2
dθ
over [0, π/2] (where both boundary terms vanish) yields 3zJ2 = 2(1 + z)J1 − K(z) and 5zI2 =
(2 + 4z)I1 − E(z), together with I1 = J1 − zJ2 . Substituting J1 sequentially gives
(2 + z)K(z) − 2(1 + z)E(z)
(1 − z)K(z) + (2z − 1)E(z)
,
I1 =
,
3z 2
3z
2(1 − z)(2z + 1)K(z) + (8z 2 − 3z − 2)E(z)
.
I2 =
15z 2

J2 =

1
2
Hence J1 − J2 = 3z12 ((2 − z)E(z) − 2(1 − z)K(z)) and I0 − 4I1 + 4I2 = 15z
2 ((7z + 8z − 8)E(z) +
√

4
4(1 − z)(2 − z)K(z)), multiplying by 4 π z and π√
respectively to prove (3.2)–(3.3).
z

A.2

Explicit O(ε4 ) Correlators and Parity-Odd Block for Theorem 1.2(b)(i)

p
With ε := M −2 and ωM (k) = M 1 + 2ε(1 − cos k), expanding (1 + 2ε(1 − cos k))∓1/2 to O(ε4 )

Rπ
1
n cos(rk) dk = (−1)r 2n yields
and projecting onto cos(rk) (r = 0, . . . , 4) via 2π
(2
−
2
cos
k)
n−r
−π
3
5
1225 4
M XM (0) = 12 − 12 ε + 98 ε2 − 25
8 ε + 128 ε + O(ε ),

175 4
M −1 PM (0) = 12 + 12 ε − 83 ε2 + 58 ε3 − 128
ε + O(ε5 ),

3
5
245 4
M XM (1) = 41 ε − 34 ε2 + 75
32 ε − 32 ε + O(ε ),

3
5
35 4
M −1 PM (1) = − 14 ε + 14 ε2 − 15
32 ε + 32 ε + O(ε ),

3
5
3 2
245 4
M XM (2) = 16
ε − 15
16 ε + 64 ε + O(ε ),

4
5
1 2
3 3
M −1 PM (2) = − 16
ε + 16
ε − 35
64 ε + O(ε ),

4
5
5 3
M XM (3) = 32
ε − 35
32 ε + O(ε ),

1 3
5 4
M −1 PM (3) = − 32
ε + 32
ε + O(ε5 ),

35 4
M XM (4) = 256
ε + O(ε5 ),

5 4
M −1 PM (4) = − 256
ε + O(ε5 ).

In the parity-odd basis u1 = √12 (0, 1, −1, 0)⊤ , u2 = √12 (1, 0, 0, −1)⊤ for A = {0, 1}, B = {3, 4}, we
X(0)−X(2) X(1)−X(3) 
P (0)+P (2) P (1)+P (3) 
have Xodd = X(1)−X(3) X(0)−X(4) and Podd = P (1)+P (3) P (0)+P (4) , giving Aodd := 4Xodd Podd −
I2 explicitly as
 1 2

1 3
− 4 ε + ε3 − 219
ε4
ε − 38 ε4
5
64
16
Aodd =
3 3
1 2
111 4 + O(ε ),
3
− 16
ε + 98 ε4
4 ε − ε + 32 ε
3 4
1 4
whence Tr(Aodd ) = 64
ε + O(ε5 ) and det(Aodd ) = − 16
ε + 12 ε5 + O(ε6 ).

A.3

Explicit O(ε4 ) Fourier Expansion for Theorem 1.4(b)(ii)

Setting ε := (m + rw )−1 , the dispersion of h(k) = sin k σx + (m + rw (1 − cos k))σz reads ε2 E(k)2 =

2 cos2 k). Expanding εE(k) −1 to O(ε4 ) and multiplying by 1−r ε cos k
1−2rw ε cos k+ε2 (sin2 k+rw
w
and ε sin k respectively gives the trigonometric polynomials


1 − rw ε cos k
1 2 2
3 2
3
2
4 3
4
2
2
= 1 − ε sin k − rw ε sin k cos k + ε
sin k − rw sin k cos k + O(ε5 ),
εE(k)
2
8
2


ε sin k
1
2
3
2
2
2
= ε sin k + rw ε sin k cos k + ε sin k rw cos k − sin k
εE(k)
2


3
2
+ ε4 rw sin k cos k rw
cos2 k − sin2 k + O(ε5 ).
2
25


Using the elementary averages ⟨sin2 k⟩ = 12 , ⟨sin4 k⟩ = 38 , ⟨sin2 k cos2 k⟩ = 18 , ⟨sin2 k cos(2k)⟩ = − 14 ,
⟨sin4 k cos(2k)⟩ = − 14 , ⟨sin2 k cos2 k cos(2k)⟩ = 0, R⟨sin k cos k sin(2k)⟩ = 14 , ⟨sin k cos3 k sin(2k)⟩ =
π
1
1
1
3
8 , and ⟨sin k cos k sin(2k)⟩ = 8 (where ⟨f ⟩ := 2π −π f (k) dk) yields directly

2 −9
1 − rw ε cos k
1
12rw
1−
= ε2 +
ε4 + O(ε6 ),
εE(k)
8
128


1 1 − rw ε cos k
1
3
ξ(2) = −
cos(2k) = − ε2 + ε4 + O(ε6 ),
2
εE(k)
16
64


3 − 3r
1 ε sin k
rw 2 2rw
w 4
|η(2)| =
sin(2k) =
ε +
ε + O(ε6 ),
2 εE(k)
8
32
1
a=
2


which immediately produces (1.19).

References
[1] J. Allen, L. Lyu, and W. Witczak-Krempa, “Fermionic Genuine Multiparty Entanglement,”
arXiv:2607.20707 (2026).
[2] T. Ando, “Concavity of certain maps on positive definite matrices and applications to
Hadamard products,” Linear Algebra Appl. 26, 203–241 (1979).
[3] K. Audenaert, J. Eisert, M. B. Plenio, and R. F. Werner, “Entanglement properties of the
harmonic chain,” Phys. Rev. A 66, 042327 (2002).
[4] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics 169, Springer, New York (1997).
[5] J. J. Bisognano and E. H. Wichmann, “On the duality condition for a Hermitian scalar field,”
J. Math. Phys. 16, 985–1007 (1975).
[6] J. J. Bisognano and E. H. Wichmann, “On the duality condition for quantum fields,” J. Math.
Phys. 17, 303–321 (1976).
[7] V. Eisler and Z. Zimborás, “On the partial transpose of fermionic Gaussian states,” New J.
Phys. 17, 053048 (2015).
[8] L. Eriksson, “Sharp Quantitative Reeh–Schlieder Bounds, Modular Stability, and Exact
Mass-Gap Entanglement Thresholds in Relativistic Lattice Vacua,” AIRR.SCIENCE record
ARR-2026-0JYMFSK3WE9D19RX (2026).
[9] L. Eriksson, “Exact Discrete Quantum Null Energy Condition, Petz-Horizon RelativeEntropy Convexity, and Sharp Saturation Counterexamples,” AIRR.SCIENCE record
ARR-2026-3A2VCAF4VJ9X99K2 (2026).
[10] N. Feldman, J. Knaute, E. Zohar, and M. Goldstein, “Superselection-Resolved Entanglement
in Lattice Gauge Theories: A Tensor Network Approach,” arXiv:2401.01942 (2024).
[11] V. P. Gusynin, V. A. Miransky, and I. A. Shovkovy, “Catalysis of Dynamical Flavor Symmetry
Breaking by a Magnetic Field in 2 + 1 Dimensions,” Phys. Rev. Lett. 73, 3499–3502 (1994).
[12] V. P. Gusynin, V. A. Miransky, and I. A. Shovkovy, “Dimensional reduction and catalysis of
dynamical symmetry breaking by a magnetic field,” Nucl. Phys. B 462, 249–290 (1996).
[13] N. Klco and M. J. Savage, “Entanglement spheres and a UV-IR connection in effective field
theories,” Phys. Rev. Lett. 127, 211602 (2021), arXiv:2103.14999.

26


[14] N. Klco, D. H. Beck, and M. J. Savage, “Entanglement structures in quantum field theories:
Negativity cores and bound entanglement in the vacuum,” Phys. Rev. A 107, 012415 (2023),
arXiv:2110.10736.
[15] D. Kranas, A. Marchon, and S. Pla, “Entanglement in the Schwinger effect,” arXiv:2512.10091
(2025).
[16] F. Kubo and T. Ando, “Means of positive linear operators,” Math. Ann. 246, 205–224 (1980).
[17] S. Marcovitch, A. Retzker, M. B. Plenio, and B. Reznik, “Critical and noncritical long-range
entanglement in the Klein–Gordon field,” Phys. Rev. A 80, 012325 (2009).
[18] R. Matsuda and Z. Gong, “Entanglement negativity in free fermions: twisted characteristic
polynomial, universal bounds, and area laws,” arXiv:2507.20947 (2025).
[19] A.-R. Negari, L. A. Lessa, and S. Sahu, “Symmetry enforces entanglement at high temperatures,” arXiv:2508.20166 (2025).
[20] A. Peres, “Separability Criterion for Density Matrices,” Phys. Rev. Lett. 77, 1413–1415
(1996).
[21] M. B. Plenio, “Logarithmic Negativity: A Full Entanglement Monotone That is not Convex,”
Phys. Rev. Lett. 95, 090503 (2005).
[22] W. Pusz and S. L. Woronowicz, “Functional calculus for sesquilinear forms and the purification
map,” Rep. Math. Phys. 8, 159–170 (1975).
[23] H. Reeh and S. Schlieder, “Bemerkungen zur Unitäräquivalenz von Lorentzinvarianten Feldern,”
Nuovo Cimento 22, 1051–1068 (1961).
[24] H. Shapourian, K. Shiozaki, and S. Ryu, “Partial time-reversal transformation and entanglement negativity in fermionic systems,” Phys. Rev. B 95, 165101 (2017).
[25] H. Shapourian and S. Ryu, “Entanglement negativity of fermions: Monotonicity, separability
criterion, and classification of few-mode states,” Phys. Rev. A 99, 022310 (2019).
[26] R. P. Soni, “On an inequality for modified Bessel functions,” J. Math. Phys. (MIT) 44,
406–407 (1965).
[27] G. Vidal and R. F. Werner, “Computable measure of entanglement,” Phys. Rev. A 65, 032314
(2002).
[28] E. Witten, “APS Medal for Exceptional Achievement in Research: Invited article on entanglement properties of quantum field theory,” Rev. Mod. Phys. 90, 045003 (2018).

27
