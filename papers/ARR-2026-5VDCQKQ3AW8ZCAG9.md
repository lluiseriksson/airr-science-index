# Variational Spectral Theory of the Quantum Martingale Method: Sion Duality, Perron-Frobenius Graph Thresholds, Finite-Size Edge-Mode Bifurcations, and Distance-Resolved Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5VDCQKQ3AW8ZCAG9/](https://airr.science/papers/ARR-2026-5VDCQKQ3AW8ZCAG9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5VDCQKQ3AW8ZCAG9/ARR-2026-5VDCQKQ3AW8ZCAG9-v1.pdf](https://airr.science/papers/ARR-2026-5VDCQKQ3AW8ZCAG9/ARR-2026-5VDCQKQ3AW8ZCAG9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5VDCQKQ3AW8ZCAG9` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Functional analysis, Spectral theory, Quantum many-body systems
- **Keywords:** quantum spin systems, frustration-free Hamiltonians, spectral gap, martingale method, Sion minimax duality, Perron-Frobenius theory, Chebyshev-Robin quantization, AKLT model, PVBS model, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.56/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265vdcqkq3aw8zcag9.v1](https://n2t.net/ark:/77985/a1arr20265vdcqkq3aw8zcag9.v1)

## How to Cite

> Lluis Eriksson (2026). Variational Spectral Theory of the Quantum Martingale Method: Sion Duality, Perron-Frobenius Graph Thresholds, Finite-Size Edge-Mode Bifurcations, and Distance-Resolved Bounds. AIRR.SCIENCE, ARR-2026-5VDCQKQ3AW8ZCAG9 (v1). https://airr.science/papers/ARR-2026-5VDCQKQ3AW8ZCAG9/

```bibtex
@article{arr_2026_5vdcqkq3aw8zcag9,
  author  = {Lluis Eriksson},
  title   = {{Variational Spectral Theory of the Quantum Martingale Method: Sion Duality, Perron-Frobenius Graph Thresholds, Finite-Size Edge-Mode Bifurcations, and Distance-Resolved Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5VDCQKQ3AW8ZCAG9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5VDCQKQ3AW8ZCAG9/},
}
```

## Abstract

The martingale method of Fannes, Nachtergaele, and Werner (1992) and Nachtergaele (1996) is one of the three classical operator-theoretic pillars for proving uniform spectral gaps of frustration-free quantum many-body Hamiltonians. Building on the one-dimensional range-ell=2 constant (sqrt(1-eps^2)-eps)_+^2 of Spitzer and Starr (2003), we analyze the sharp variational constants of the abstract martingale method across arbitrary non-commutation ranges ell >= 2, finite system sizes, periodic higher-dimensional dependency graphs, and distance-resolved overlap profiles. First, we establish a rank-one orthogonal-projection collapse and a topological monotone cone elimination lemma on arbitrary directed acyclic dependency graphs (DAGs), extending Spitzer-Starr to every range ell >= 2 with the sharp abstract constant Phi_ell*(eps) = (sqrt(1-eps^2) - eps sqrt(ell-1))_+^2; this strictly improves Nachtergaele's bound (1 - eps sqrt(ell))_+^2 on all of (0, 1/sqrt(ell)) with critical amplification ratio ell/(ell-1). Second, for ell=2 and every finite directed tree, we determine the exact finite-size martingale gap Gamma_2(L; eps) for all L >= 1 and eps in [0,1) via the Chebyshev-Robin quantization equation U_L(z) - r^2 U_{L-2}(z) = 0 (r = eps/sqrt(1-eps^2)), yielding the critical law Gamma_2(L; 1/sqrt(2)) = 2 sin^2(pi/(4L)), an exact finite-size edge-mode bifurcation at eps_edge(L) = sqrt((L+1)/(2L)) with Gamma_2 = 1 - sqrt(L^2-1)/L, and supercritical localized edge-mode decay ((r^2-1)^2/(2r^2)) r^{-2L} (1 + O(L r^{-2L})). Third, for acyclic periodic liftings with nonzero irreducible quotient matrix B in Z_{>=0}^{m x m}, the quadratic change of variables p_i = x_i^2 renders the variational energy convex, yielding strong Sion minimax duality, thermodynamic Bloch saturation, and the necessary-and-sufficient Perron-Frobenius threshold rho(B D_eps) < 1; on bipartite (d_A, d_B) filtrations this surpasses the naive maximum-degree threshold 1/sqrt(d_max+1) up to eps_c = (1 + sqrt(d_A d_B))^{-1/2} with an explicit radical gap formula. Fourth, we prove a Halmos rigidity law eps_n^2 <= sum_{j=1}^{ell-1} sigma_{n,j}^2 for sigma_{n,j} = ||(I-g_n)E_{n-j}||, explaining why ell=2 admits no single-block refinement while establishing a sharp water-filling bound for ell >= 3 whose critical threshold strictly exceeds 1/sqrt(ell) in uniform 1D chains. Fifth, we prove universal dominance of Phi_2*(eps) over both FNW (1992) and Nachtergaele (1996) on (0, 1/sqrt(2)), self-contained full-space saturation by the 1D PVBS spin chain via exact free-fermion equivalence, the exact all-s parity-resolved two-block 1D AKLT overlap eps_AKLT^(2)(s), and immediate finite-volume improvements on the Warzel-Young (2023) nu=1/3 truncated Haldane pseudopotential (reaching +49.0% at |lambda|=7.4 on the exact finite-volume overlap supremum f(|lambda|^2/2)). Algebraic, polynomial-recurrence, all-L inductive, and integer dual-certificate cores are independently verified in Python (exact Q/Z, 65-digit interval arithmetic, 41 operator tests) and 34 machine-checked algebraic/certificate theorems in pure-Init Lean 4.36.0.

## Full Text

AIRR.SCIENCE · ARR-2026-5VDCQKQ3AW8ZCAG9 v1 [Mathematical physics] 15 Dec 2026

Variational Spectral Theory of the Quantum
Martingale Method:
Sion Duality, Perron–Frobenius Graph Thresholds,
Finite-Size Edge-Mode Bifurcations, and
Distance-Resolved Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 15, 2026
Abstract
The martingale method of Fannes, Nachtergaele, and Werner (1992) and Nachtergaele
(1996) is one of the three classical operator-theoretic pillars for proving uniform spectral
gaps of frustration-free quantum
many-body Hamiltonians. Building on the one-dimensional
√
range-ℓ = 2 constant ( 1 − ε2 − ε)2+ of Spitzer and Starr (2003), we analyze the sharp
variational constants of the abstract martingale method across arbitrary non-commutation
ranges ℓ ≥ 2, finite system sizes, periodic higher-dimensional dependency graphs, and distanceresolved overlap profiles. First, we establish a rank-one orthogonal-projection collapse and
a topological monotone cone elimination lemma on arbitrary directed acyclic dependency
graphs (DAGs),
extending
Spitzer–Starr to every range ℓ ≥ 2 with the sharp abstract
constant
√
√
√
Φ⋆ℓ (ε) = ( 1 − ε2 − ε ℓ − 1)2+ ; this strictly improves Nachtergaele’s bound (1 − ε ℓ)2+ on all of
√
(0, 1/ ℓ) with critical amplification ratio ℓ/(ℓ − 1). Second, for ℓ = 2 and every finite directed
tree, we determine the exact finite-size martingale gap Γ2 (L; ε) for all L ≥ 1√and ε ∈ [0, 1) via
the Chebyshev–Robin quantization
equation UL (z) − r2 UL−2 (z) = 0 (r = ε/ 1 − ε2 ), yielding
√
the critical lawpΓ2 (L; 1/ 2) = 2 sin2 (π/(4L)),√ an exact finite-size edge-mode bifurcation
at εedge (L) = (L + 1)/(2L) with Γ2 = 1 − L2 − 1/L, and supercritical localized edge2

2

mode decay (r 2r−1)
r−2L (1 + O(Lr−2L )). Third, for acyclic periodic liftings with nonzero
2
irreducible quotient matrix B ∈ Zm×m
, the quadratic change of variables pi = x2i renders
≥0
the variational energy convex, yielding strong Sion minimax duality, thermodynamic Bloch
saturation, and the necessary-and-sufficient Perron–Frobenius threshold ρ(BDε√
) < 1; on
bipartite (dA , dB√) filtrations this surpasses the naive maximum-degree threshold 1/ dmax + 1
up to εc = (1 + dA dB )−1/2 with an explicit radical gap formula. Fourth, we prove a Halmos
Pℓ−1 2
rigidity law ε2n ≤
j=1 σn,j for σn,j = ∥(I − gn )En−j ∥, explaining why ℓ = 2 admits no
single-block refinement while√establishing a sharp water-filling bound for ℓ ≥ 3 whose critical
threshold strictly exceeds 1/ ℓ in uniform 1D chains. Fifth, we √
prove universal dominance of
Φ⋆2 (ε) over both FNW (1992) and Nachtergaele (1996) on (0, 1/ 2), self-contained full-space
saturation by the 1D PVBS spin chain via exact free-fermion equivalence, the exact all-s parity(2)
resolved two-block 1D AKLT overlap εAKLT (s), and immediate finite-volume improvements
on the Warzel–Young (2023) ν = 1/3 truncated Haldane pseudopotential (reaching +49.0%
at |λ| = 7.4 on the exact finite-volume overlap supremum f (|λ|2 /2)). Algebraic, polynomialrecurrence, all-L inductive, and integer dual-certificate cores are independently verified in
Python (exact Q/Z, 65-digit interval arithmetic, 41 operator tests) and 34 machine-checked
algebraic/certificate theorems in pure-Init Lean 4.36.0.

Keywords: Quantum spin systems, frustration-free Hamiltonians, spectral gap, martingale
method, Sion minimax duality, Perron–Frobenius theory, Chebyshev–Robin quantization, AKLT
model, PVBS model, Lean 4 formal verification.
1


Companion Repository: https://github.com/lluiseriksson/exact-martingale-spectra
l-gap-lean4
(Manuscript: CC-BY-4.0; code, certificates, and Lean 4.36.0 formalization: MIT.)

1

Introduction and Main Results

Establishing a uniform lower bound on the spectral gap above the ground-state manifold of
P
a frustration-free quantum lattice Hamiltonian HΛ = X⊂Λ hX ≥ 0 is a central problem in
mathematical physics, underpinning exponential decay of correlations, area laws for entanglement
entropy, stability of topological phases, and incompressibility in fractional quantum Hall systems [7,
16, 18, 19, 23]. Three general operator-theoretic frameworks dominate rigorous gap proofs:
finite-size criteria originating with Knabe [11] and sharpened by Gosset–Mozgunov [8], Lemm–
Mozgunov [14], Anshu [3], and Lemm–Lucia [13]; the detectability lemma of Aharonov–Arad–
Landau–Vazirani [1] and Anshu–Arad–Vidick [2]; and the martingale method, originating in
classical interacting particle systems [15] and introduced in quantum spin chains by Fannes,
Nachtergaele, and Werner [7], formalized in abstract projection-filtration form by Nachtergaele [16],
and applied extensively to dissipative and higher-dimensional models [10, 4, 19, 23].
In Nachtergaele’s formulation [16, Theorem 5.1], one considers a finite-dimensional or separable
Hilbert space H equipped with a decreasing chain of orthogonal ground-space projections I =
G0 ≥ G1 ≥ · · · ≥ GL , orthogonal martingale increment projections
En := Gn−1 − Gn

(n = 1, . . . , L),

En Em = δnm En ,

L
X

En = I − GL ,

(1)

n=1

and local block ground-space projections g1 , . . . , gL (with local excitation projections Qn := I − gn )
satisfying three structural hypotheses for an integer non-commutation range ℓ ≥ 2 (denoted d2
in [16, 23]) and overlap bound ε ∈ [0, 1):
(H1) Local energy domination: H ≥ γdloc
1

γloc PL
n=1 (I − gn ) = d1
n=1 Qn .

PL

(H2) Range-ℓ causal commutation: Gn ≤ gn (equivalently Qn Em = 0 for all m > n and Qn GL = 0)
and [gn , Em ] = 0 for all m ≤ n − ℓ (equivalently [Qn , Em ] = 0 for all m ≤ n − ℓ).
(H3) Martingale overlap bound: ∥gn En ∥ ≤ ε for all n = 1, . . . , L (equivalently En Qn En ≥
(1 − ε2 )En ), with g1 = G1 (so Q1 E1 = E1 , ε1 = 0).
√
Under (H1)–(H3), Nachtergaele [16] proved that whenever ε < 1/ ℓ, the operator sum satisfies
L
X
n=1

√ 2
≥ ΦNac
ℓ (ε) := 1 − ε ℓ + ,

Qn

(2)

(I−GL )H

where t+ := max(t, 0). For one-dimensional chains
√ with ℓ = 2, Spitzer and Starr [22] ingeniously
improved the asymptotic constant in (2) to ( 1 − ε2 − ε)2+ (written in their convention εSS =
ε2 < 1/2) via a one-dimensional induction on system length, enabling an exact gap bound for the
spin-1/2 ferromagnetic XXZ chain with kink boundary conditions. However, their induction was
tailored specifically to uniform 1D chains with ℓ = 2. Consequently, modern applications with
ℓ ≥ 3, including the fractional quantum Hall ν = 1/3 truncated Haldane pseudopotential analyses
of Nachtergaele–Warzel–Young [19] and Warzel–Young [23] (where ℓ = d2 = 3), continue to rely on
Nachtergaele’s bound (2), while tensor-network gap analyses such as Rozmán–Molnár–Schuch [20]
rely on the Fannes–Nachtergaele–Werner (FNW) two-block anticommutator bound 1 − 2ε [7],
which vanishes at ε = 1/2.

2


1.1

General DAG Formulation and Statement of Main Results

To unify 1D chains of arbitrary range ℓ, finite trees, and higher-dimensional lattices under
one framework, let D = (V, A) be a finite directed acyclic graph (DAG) with vertices ordered
topologically as V = {1, . . . , L} so that every directed arc (u → v) ∈ A satisfies u < v. Denote
the predecessor set N − (v) := {u ∈ V : (u → v) ∈ A} and successor set N + (v) := {w ∈ V : (v →
w) ∈ A}. Given a vector of local overlap bounds ε = (εv )v∈V ∈ [0, 1)V (with εv = 0 whenever
N − (v) = ∅), we say that a tuple (H, {Ev }v∈V , {Qv }v∈V ) is an admissible D-martingale system
with parameter ε if Ev are pairwise orthogonal nonzero projections summing to IH and Qv are
orthogonal projections satisfying:
[Qv , Ew ] = 0 (∀ w ∈
/ {v} ∪ N − (v)),

Qv Ew = 0 (∀ w > v),

∥(I − Qv )Ev ∥ ≤ εv .

(3)

Notice that for the 1D chain of range ℓ ≥ 2, DL,ℓ has N − (n) = {m ∈ N : max(1, n−ℓ+1) ≤ m < n},
recovering (H2)–(H3) identically (restricted to (I − GL )H). We define the exact variational
martingale constant on (D, ε) by
(

ΓD (ε) := inf λmin

!)
X

Qv

,

λmin (A) := inf spec(A),

(4)

v∈V

where the infimum runs over all separable Hilbert spaces H and all admissible D-martingale
systems with parameter ε. Throughout, sharpness refers to optimality within this abstract
operator-filtration class (realized by spatially commuting rank-one projections; physical tensorproduct spin-chain saturation is established for ℓ = 2 in Theorem 1.5(b), while tensor-product
realizability for ℓ ≥ 3 and general periodic graphs remains open, see Section 8). For the 1D range-ℓ
chain DL,ℓ with uniform overlap ε1 = 0 and εn = ε (n ≥ 2), we write Γℓ (L; ε) := ΓDL,ℓ (ε) and
Γℓ (ε) := inf L≥1 Γℓ (L; ε); because (3) states the inequality ∥(I − Qv )Ev ∥ ≤ εv , any non-uniform
profile satisfying εn ≤ ε is automatically covered by the uniform lower bounds Γℓ (L; ε) ≥ Φ⋆ℓ (ε).
Theorem 1.1 (Exact Rank-One Collapse, Monotone Cone Elimination, and Sharp All-ℓ Law). Let
D = (V, A) be any finite DAG with topological order 1, . . . , L and parameters ε ∈ [0, 1)V (εv = 0 if
N − (v) = ∅).
(a) (Exact variational collapse) The infinite-dimensional operator infimum (4) equals the finitedimensional scalar program
2



ΓD (ε) = min FD (x; ε),
x∈RV
≥0
∥x∥2 =1

FD (x; ε) :=

q

X

1 − ε2v xv − εv



s

X
u∈N − (v)

v∈V

x2u  .

(5)

+

Moreover, the minimum is attained by an explicit system of rank-one projections Qv =
|uv ⟩⟨uv | on CL with Ev = |ev ⟩⟨ev | that simultaneously satisfies the kernel-intersection law
P
Gv = Gv−1 ∧ (I − Qv ) (with Gv = w>v Ew ) and spatial commutation [Qv , Qw ] = 0 whenever
({v} ∪ N − (v)) ∩ ({w} ∪ N − (w)) = ∅.
(b) (Monotone cone elimination) Every global minimizer x⋆ of (5) with FD (x⋆ ; ε) > 0 lies in the
positive cone
CD (ε) :=




x ∈ RV≥0 :

q

1 − ε2v xv ≥ εv



s

X

u∈N − (v)

x2u ∀ v ∈ V




,

(6)



and in all cases (including ΓD (ε) = 0) there exists a global minimizer in CD (ε). Consequently,
the positive-part nonlinearity (·)+ can be removed identically from (5) upon restricting to
CD (ε).
3


(c) (Sharp all-ℓ ≥ 2 thermodynamic constant) For every integer ℓ ≥ 2 and every ε ∈ [0, 1),
Γℓ (ε) = Φ⋆ℓ (ε) :=

2
√
1 − ε2 − ε ℓ − 1 .

p

+

(7)

√
√ 2
On the entire subcritical interval ε ∈ (0, 1/ ℓ), Φ⋆ℓ (ε) > ΦNac
ℓ (ε) = (1 − ε ℓ) , with exact
critical amplification ratio
Φ⋆ℓ (ε)
ℓ
lim√ Nac
=
.
(8)
ℓ−1
ε↑1/ ℓ Φℓ (ε)
Theorem 1.1(c) extends the ℓ = 2 asymptotic bound of Spitzer–Starr [22] to every noncommutation range ℓ ≥ 2 and establishes its exact optimality among all abstract martingale
systems (including those satisfying spatial commutation [gn , gm ] = 0 for |n − m| ≥ ℓ). For ℓ = 2
(and in fact for any finite directed tree T where |N − (v)| ≤ 1), Theorem 1.1(b) collapses the
nonlinear program (5) to a linear eigenvalue problem for all ε ∈ [0, 1), yielding an exact finite-size
spectral phase diagram.
Theorem 1.2 (Exact Finite-Size Gap Γ2 (L;√ε), Chebyshev–Robin Quantization, and Edge-Mode
Bifurcation). Let L ≥ 1, ε ∈ [0, 1), and c := 1 − ε2 . Define the bidiagonal matrix BL (ε) ∈ RL×L
by (BL x)1 = x1 and (BL x)n = cxn − εxn−1 (2 ≤ n ≤ L), and let JL (ε) := BL (ε)⊤ BL (ε). For
ε ∈ (0, 1), set a := εc and r := ε/c.
(a) (Exact linear collapse on chains and directed trees) For every L ≥ 1 and every ε ∈ [0, 1),
Γ2 (L; ε) = λmin (JL (ε)). When ε ∈ (0, 1), the positive unit ground eigenvector v of JL (ε) is
unique and satisfies BL (ε)v > 0 componentwise (at ε = 0, JL (0) = IL and Γ2 (L; 0) = 1).
More generally, for any finite directed tree T (each vertex having |N − (v)| ≤ 1) and any
ε ∈ [0, 1)V , ΓT (ε) = λmin (BT (ε)⊤ BT (ε)).
(b) (Chebyshev–Robin quantization) For all L ≥ 2 and ε ∈ (0, 1), with z := (1 − λ)/(2a),
the shifted characteristic matrix ML (z, r) := a−1 (JL (ε) − λIL ) (which has diagonal (2z +
r, 2z, . . . , 2z, 2z − r) and off-diagonal −1) satisfies the exact polynomial identity
det ML (z, r) = UL (z) − r2 UL−2 (z),

(9)

where Uk denotes the Chebyshev polynomial of the second kind (U0 (z) = 1, U1 (z) = 2z,
Uk+2 (z) = 2zUk+1 (z) − Uk (z)). Equivalently, eigenvalues λ = 1 − 2a cos θ (θ ∈ (0, π)) satisfy
sin((L + 1)θ) = r2 sin((L − 1)θ), while localized edge eigenvalues λ = 1 − 2a cosh κ (κ > 0)
satisfy sinh((L + 1)κ) = r2 sinh((L − 1)κ).
(c) (Three-regime spectral phase diagram and exact finite-size bifurcation, L ≥ 2)
√
(i) Subcritical bulk regime (0 < ε < 1/ 2, r < 1): All L modes are extended bulk waves
(and at finite L, bulk-only behavior
persists throughout 0 < ε < εedge (L) defined in (12)),
√
and for each fixed ε ∈ (0, 1/ 2),
√
ε 1 − ε2 π 2
⋆
Γ2 (L; ε) = Φ2 (ε) +
+ Oε (L−3 )
(L → ∞),
(10)
L2
√
where the Oε (L−3 ) remainder is non-uniform as ε ↑ 1/ 2 (where aπ 2 → π 2 /2 crosses
over to the critical coefficient π 2 /8 below).
√
(ii) Critical point (ε = 1/ 2, r = 1): UL (z) − UL−2 (z) = 2TL (z) identically, giving the exact

closed-form spectrum λk = 1 − cos (2k−1)π
(1 ≤ k ≤ L) and exact gap
2L
Γ2


1
L; √
2


= 2 sin

4

2


π
4L


=

π2
+ O(L−4 ).
8L2

(11)


(iii) Finite-size edge-mode bifurcation and supercritical decay: A unique lower localized
edge mode (κL (ε) > 0, z1 = cosh κL > 1; together with a mirror upper edge mode at
zL = − cosh κL by the parity Uk (−z) = (−1)k Uk (z)) bifurcates from the bulk band edge
z = 1 if and only if
s

L+1
r >
L−1
2

ε > εedge (L) :=

⇐⇒

L+1
.
2L

(12)

At the exact bifurcation threshold ε = εedge (L), the gap takes the closed algebraic value


s

Γ2 L;



L + 1
=1−
2L

√

1
L2 − 1
1
√
=
+ O(L−4 ).
 =
2
2
L
2L
L L+ L −1

(13)

√
For fixed ε ∈ (1/ 2, 1) (r > 1), as L → ∞, the localized edge mode decays exponentially
with exact prefactor and secular relative remainder:
(r2 − 1)2 −2L
(2ε2 − 1)2
−2L 
Γ2 (L; ε) =
r
1+O(Lr
)
=
2r2
2ε2 (1 − ε2 )

1 − ε2
ε2

!L

1+O(Lr−2L ) . (14)


Next, we resolve the martingale threshold and optimal gap constant for general periodic
higher-dimensional and non-regular dependency graphs. Let D∞ be a ZD -periodic infinite DAG on
ZD × {1, . . . , m} equipped with an admissible lexicographic total order (so every arc ((k − δ, j) →
(k, i)) has δ ≻lex 0, or δ = 0 with j < i) and finite interaction range. Its quotient dependency
matrix B ∈ Zm×m
has entry Bij equal to the number of type-j predecessors of any type-i vertex.
≥0
For each finite box ΛN = {1, . . . , N }D × {1, . . . , m}, the induced subgraph DΛN is a genuine finite
DAG; let ε = (ε1 , . . . , εm ) ∈ (0, 1)m assign overlap bound εi to every non-source vertex (k, i) in
DΛN (with εv = 0 at boundary sources where NΛ−N (v) = ∅, matching the DAG convention (3)),
and define the thermodynamic graph martingale constant ΓD∞ (ε) := limN →∞ ΓDΛN (ε).
Theorem 1.3 (Convex Sion Minimax Duality and Exact Perron–Frobenius Graph Threshold).
Let D∞ be an acyclic ZD -periodic DAG with nonzero irreducible quotient dependency matrix
P
B ∈ Zm×m
(B ̸= 0) and overlap vector ε ∈ (0, 1)m . Let ∆m−1 = {p ∈ Rm
: m
i=1 pi = 1} and
≥0
≥0

2
2
2
2
Dε := diag ε1 /(1 − ε1 ), . . . , εm /(1 − εm ) .
(a) (Convexity, strong Sion duality, and thermodynamic Bloch saturation) The thermodynamic
constant ΓD∞ (ε) exists and equals the exact convex minimax value
Γ⋆ (B; ε) := min

m q
X

p∈∆m−1

q

(1 − ε2i )pi − εi (Bp)i

i=1

2
+

m
X
αi
(1 − ε2i ) −
Bki αk ε2k .
1 + αi
k=1

!

= sup

min

1≤i≤m
α∈Rm
≥0

(15)

Every finite box satisfies the uniform lower bound ΓDΛN (ε) ≥ Γ⋆ (B; ε). When Γ⋆ (B; ε) > 0,
every primal minimizer p⋆ ∈ ∆m−1 is strictly positive (p⋆i > 0 and (Bp⋆ )i > 0 for all i) and
the thermodynamic limit is saturated by a sine-modulated
q Bloch test vector on an explicit
⋆
periodic rank-one projection system with weights cij = p⋆j /(Bp⋆ )i ; when Γ⋆ (B; ε) = 0, the
limit 0 is saturated by rescaling the local overlaps to ε̃i ≤ εi along the Perron–Frobenius
eigenvector of Dε B.
(b) (Necessary and sufficient Perron–Frobenius criterion)
Γ⋆ (B; ε) > 0

⇐⇒

where ρ(·) denotes the spectral radius.
5

ρ(BDε ) < 1,

(16)


√
(c) (Closed-form bipartite formula surpassing

the naive 1/ dmax + 1 threshold) For any bipartite
periodic dependency matrix B = d0B d0A (dA , dB ≥ 1) with uniform overlap ε ∈ (0, 1), the
critical threshold is
1
εc (dA , dB ) = q
,
(17)
√
1 + dA dB
which strictly exceeds the naive uniform-degree Nachtergaele threshold 1/ 1 + max(dA , dB )
whenever dA ̸= dB . For all ε ∈ [0, εc (dA , dB )], the exact optimal gap is given in radicals by
p

dA + dB − 2 2 1
Γ⋆bip (dA , dB ; ε) = 1 +
ε −
2

2

q

(dA − dB )2 ε4 + 4ε2 (1 − ε2 )

p

dA +

p

2

dB . (18)

√
Theorem 1.3 breaks the classical 1/ dmax + 1 barrier on any non-regular or bipartite graph
filtration
(such as Lieb, honeycomb, or staggered Zd filtrations). Can one also break the universal
√
1/ ℓ barrier on a uniform one-dimensional chain by supplying additional operator information?
In physical chains with range ℓ ≥ 3, the excitation projection Qn = I − gn has distance-resolved
operator norms σn,j := ∥Qn En−j ∥ ∈ [0, 1] (1 ≤ j ≤ ℓ − 1) that typically decay with distance j.
Our fourth theorem reveals a sharp dichotomy governed by Halmos’s two-projection geometry:
for ℓ = 2 no improvement√
is possible using σn,1 alone, whereas for every ℓ ≥ 3 distance-resolved
asymmetry breaks√the 1/ ℓ barrier under the profile hypotheses of Theorem 1.4(c), up to the
Halmos ceiling 1/ 2.
Theorem 1.4 (Halmos Rigidity Law and Barrier-Breaking Water-Filling Theorem for ℓ ≥ 3). Let
L
(H, {En }L
n=1 , {Qn }n=1 ) be any admissible range-ℓ 1D martingale system (ℓ ≥ 2) with εn = ∥(I −
Qn )En ∥ < 1 and distance-resolved excitation norms σn,j := ∥Qn En−j ∥ for 1 ≤ j ≤ min(ℓ−1, n−1).
(a) (Halmos rigidity law) For every n, the active window Wn := En ⊕ Fn with Fn :=
Lmin(ℓ−1,n−1)
En−j is reducing for Qn , and
j=1
v
u
umin(ℓ−1,n−1)
X
u
2 .
εn ≤ ∥Qn Fn ∥ ≤ t
σn,j

(19)

j=1

In particular, for ℓ = 2 one always has σn,1 ≥ εn , so adding the bound ∥Qn En−1 ∥ ≤ σ1 cannot
improve Φ⋆2 (ε).
(b) (Sharp water-filling bound for all ℓ ≥ 2) Suppose εn ≤ ε and σn,j ≤ σj uniformly in n for a
P
2
2
profile σ = (σ1 , . . . , σℓ−1 ) ∈ [0, 1]ℓ−1 obeying the Halmos feasibility condition ℓ−1
j=1 σj ≥ ε .
Define the water-filling functional
Ψℓ (ε, σ) := max


ℓ−1
X


cj : 0 ≤ cj ≤ σj ,

j=1

ℓ−1
X

c2j ≤ ε2

j=1




,

(20)



⋆ 2
2
⋆
whose unique maximizer c⋆ = (c⋆1 , . . . , c⋆ℓ−1 ) satisfies ℓ−1
j=1 (cj ) = ε and cj = min(σj , µ) for
Pℓ−1 2
a water level µ > 0 (which is unique whenever ε > 0 and j=1 σj > ε2 , while at the Halmos
P
boundary j σj2 = ε2 one has c⋆j = σj for all j). Then

P

λmin

L
X

!

Qn

≥ Φ⋆ℓ (ε, σ) :=

n=1

p

1 − ε2 − Ψℓ (ε, σ)

2
+

,

(21)

and the constant Φ⋆ℓ (ε, σ) is sharp as L → ∞, attained by the spatially commuting ([Qn , Qm ] =
0 for √
|n − m| ≥ ℓ) rank-one projection system Qn = |un ⟩⟨un | with un = en for 1 ≤ n < ℓ and
P
⋆
un = 1 − ε2 en − ℓ−1
j=1 cj en−j for n ≥ ℓ (no ancillas required).
6


√
(c) (Surpassing
1/ ℓ in uniform 1D) Whenever ℓ ≥ 3 and a profile σ satisfies min
√ j σj <
p
Pℓ−1 2
1/ ℓ(ℓ − 1) and the strict Halmos feasibility condition j=1 σj > 1/ℓ, one has Ψℓ (1/ ℓ, σ) <
p
p
(ℓ − 1)/ℓ = 1 − 1/ℓ. By continuity of Ψ√ℓ (·, σ), the resulting critical√threshold εc (σ) :=
P
sup{ε ∈ [0, 1) : j σj2 ≥ ε2 and Ψℓ (ε, σ) < 1 − ε2 } strictly exceeds 1/ ℓ (and approaches
√
√
1/ 2 as maxj≥2 σj → 0 with√σ1 ≥ 1/ 2), certifying a strictly positive uniform gap throughout
P
2
the supercritical interval 1/ ℓ ≤ ε < εc (σ). (When ℓ−1
(19)
j=1 σj = 1/ℓ, Halmos rigidity
√
√
√
⋆
itself caps ε ≤ 1/ ℓ, while Φℓ (1/ ℓ, σ) > 0 already holds√at the endpoint ε = 1/ ℓ.) In
particular, for ℓ = 3 at the supercritical point ε = 3/5 > 1/ 3 with (σ1 , σ2 ) = (3/5, 21/125),
Theorem 1.4(b) certifies the exact rational gap Φ⋆3 (3/5; 3/5, 21/125) = 49/15625 > 0, whereas
⋆
both ΦNac
3 (3/5) and Φ3 (3/5) vanish identically.
Finally, we connect our abstract variational theory directly to benchmark quantum many-body
spin chains and resolve the historical comparison between FNW [7] and Nachtergaele [16].
Theorem 1.5 (Universal FNW Dominance and Benchmark Spin Chains).
√
(a) (Universal dominance over FNW and Nachtergaele) For every ε ∈ (0, 1/ 2),


p
√
Φ⋆2 (ε) = 1 − 2ε 1 − ε2 > max (1 − 2ε)+ , (1 − 2 ε)2+ .

(22)

√
Thus Φ⋆2 (ε) resolves the crossover at εcross = 2 − 1 ≈ 0.4142, below which Nachtergaele’s
bound (2) falls strictly below FNW (1 − 2ε), and above which FNW falls below Nachtergaele
and vanishes at ε = 1/2.
(b) (Exact physical saturation by the 1D PVBS spin chain) For the nearest-neighbor frustrationP
free Product Vacua with Boundary States (PVBS) Hamiltonian HL = L−1
k=1 (|ϕk,k+1 ⟩⟨ϕk,k+1 | +
⊗L
2
|11⟩⟨11|k,k+1 ) on (C )
with parameter λ ∈ (0, 1] [6, 5], every N -particle sector VN (0 ≤
N ≤ L) is unitarily equivalent via the Jordan–Wigner ordering map to free spinless fermions
dΓ(h(1) )|VN CL , so the spectral gap of the full Hamiltonian on (C2 )⊗L equals the one-particle
gap for every
sector, the asymptotic martingale overlap is
√ L ≥ 2. In√the one-particle
⋆
2
ε(λ) = λ/ 1 + λ ∈ (0, 1/ 2], and Φ2 (ε(λ)) = (1 − λ)2 /(1 + λ2 ) coincides identically with
the exact thermodynamic spectral gap of the full Hamiltonian across the entire gapped phase
λ ∈ (0, 1) and at the gapless critical point λ = 1.
(c) (Exact all-s parity-resolved spectrum of the 1D spin-1 AKLT chain) For the spin-1 AKLT chain
on (C3 )⊗3s partitioned into three blocks of length s ≥ 1 with G2 = P[1,2s] ⊗Is , g3 = Is ⊗P[s+1,3s] ,
and G3 = P[1,3s] , set t := (−1/3)s . Although dim ran(G2 ) = 4 · 3s , the operator G2 g3 G2
vanishes identically on ran(G2 )⊖(PLM ⊗PR ) and reduces to the subspace PLM ⊗PR (dimension
16 for s ≥ 2, and dimension 12 for s = 1). Under SU(2), this reduced operator decomposes into
exact closed-form eigenvalues: 1 (multiplicity 4, corresponding to G3 ), the spin-2 quintuplet
λq (s) = t2 /(1 + t)2 (multiplicity 5), the spin-0 singlet λs (s) = t2 (1 + 3t)2 /((1 + t)2 (1 + 3t2 )2 )
(multiplicity 1 for s ≥ 2; absent at s = 1), and two spin-1 triplets (multiplicity 3 + 3 for
s ≥ 2; one nontrivial triplet at s = 1 with eigenvalue 1/36) whose eigenvalues are strictly
dominated by max(λq (s), λs (s)) for every s ≥ 1. Consequently, the exact two-block overlap
(2)
εAKLT (s) := ∥g3 G2 − G3 ∥ obeys the parity law

1



 3s − 1 ,

(2)
εAKLT (s) =






s ≥ 1 odd,

3s (3s + 3)
,
(3s + 1)(32s + 3)
(2)

(23)
s ≥ 2 even.

In particular, at the minimal block size
1 (εAKLT (1) = 1/2), FNW fails
√ s =
√ completely
2
⋆
(1 − 2ε = 0), Nachtergaele gives (1 − 2/2) ≈ 0.0858, and Φ2 (1/2) = 1 − 3/2 ≈ 0.1340
(+56.2%).
7


(d) (Immediate quantitative improvement on Warzel–Young ν = 1/3) For the truncated bosonic
e m :=
Haldane pseudopotential of Warzel and Young [23, Section 3.1, Theorem 3.1], relabeling G
∞
∞
∞
e
Gm+1 , Em := Em , and gem := gm+1 (1 ≤ m ≤ N − 1) satisfies every hypothesis (H1)–(H3)
∞
on C[1,L]
for every finite volume L = 2N + k ≥ 7 (N ≥ 3, k ∈ {1, 2}) with d1 = 3, ℓ = d2 = 3,
2
and ε = f (|λ|2 /2) := supn≥4 fn (|λ|2 /2) < 1/3 (for |λ| ≤ 7.4). Theorem 1.1(c) immediately
p
sharpens
the finite-volume
uniform bound of [23, Theorem 3.1] from 2κ
3f (|λ|2 /2))2
3 (1 −
p
p
2κ
2
2
2
2
to 3 ( 1 − f (|λ| /2) − 2f (|λ| /2)) for every λ ̸= 0 with f (|λ| /2) < 1/3, approaching the
exact amplification factor 3/2 as f ↑ 1/3 (and reaching +49.0% at |λ| = 7.4 on the exact
interval-certified finite-volume overlap supremum f (|λ|2 /2) = supn≥4 fn (|λ|2 /2) in Table 2).
The remainder of the paper proves Theorems 1.1–1.5 in Sections 2–6 and summarizes the
computational and formal verification artifacts in Section 7.

2

Exact Rank-One Collapse and Monotone Cone Elimination

We begin with the exact two-vector orthogonal projection inequality that forms the geometric
engine of our entire analysis.
Lemma 2.1 (Exact Two-Vector Orthogonal Projection Inequality). Let Q be an orthogonal
projection on a Hilbert space H, and let v, w ∈ H be orthogonal vectors (v ⊥ w) such that
∥(I − Q)v∥ ≤ ε∥v∥ for some ε ∈ [0, 1). Then
∥Q(v + w)∥2 ≥

p

1 − ε2 ∥v∥ − ε ∥w∥

2
+

(24)

.

Moreover, for any orthogonal v, w ∈ H with ∥v∥ = x > 0 and ∥w∥ = y > 0, equality is attained by
a rank-one orthogonal projection Q = |u⟩⟨u|√supported in span{v, w} with ∥(I − Q)v∥ ≤ ε∥v∥ (and
2
with equality ∥(I
√ − Q)v∥ = ε∥v∥ whenever 1 − ε x ≥ εy). When y = 0 and dim H ≥ 2, choosing
2
any unit u = 1 − ε v̂ + εê with ê ⊥ v attains equality with ∥(I − Q)v∥ = ε∥v∥.
Proof. Set x := ∥v∥ and y := ∥w∥. If x = 0, the right-hand side of (24) is (−εy)2+ = 0; if y = 0,
(24) is immediate since ∥Qv∥2 = ∥v∥2 − ∥(I − Q)v∥2 ≥ (1 − ε2 )x2 . Assume x, y > 0, and decompose
v = Qv + (I − Q)v and w = Qw + (I − Q)w. Write
p

∥Qv∥ = cx,

∥(I − Q)v∥ = sx,
∥Qw∥ = uy,
∥(I − Q)w∥ = 1 − u2 y,
√
√
where s ∈ [0, ε], c = 1 − s2 ≥ 1 − ε2 , and u ∈ [0, 1]. Because v ⊥ w, orthogonality of ran(Q)
and ker(Q) gives
0 = ⟨v, w⟩ = ⟨Qv, Qw⟩ + ⟨(I − Q)v, (I − Q)w⟩.
Hence |⟨Qv, Qw⟩| = |⟨(I − Q)v, (I − Q)w⟩|, and Cauchy–Schwarz simultaneously yields
p

− Re⟨Qv, Qw⟩ ≤ min ∥Qv∥∥Qw∥, ∥(I − Q)v∥∥(I − Q)w∥ = xy min cu, s 1 − u2 .


Consequently, ∥Q(v + w)∥2 = ∥Qv∥2 + ∥Qw∥2 + 2 Re⟨Qv, Qw⟩ ≥ f (u), where
p

f (u) := c2 x2 + u2 y 2 − 2xy min cu, s 1 − u2 ,


u ∈ [0, 1].

√
Since c2 + s2 = 1, the crossover condition cu ≤ s 1 − u2 holds if and only if c2 u2 ≤ s2 (1 − u2 ),
equivalently (c2 + s2 )u2 ≤ s2 , i.e., u ≤ s. We analyze f on the two subintervals:
• For u ∈ [0, s], f (u) = c2 x2 + u2 y 2 − 2cuxy = (cx − uy)2 . If sy ≥ cx, then u⋆ := cx/y ∈ [0, s]
gives f (u⋆ ) = 0 = (cx − sy)2+ . If sy < cx, then cx − uy > 0 on [0, s], so f is strictly decreasing
on [0, s] and achieves its minimum at u = s with value (cx − sy)2 .

8


√
• For u ∈ (s, 1), f (u) = c2 x2 + u2 y 2 − 2sxy 1 − u2 , whose derivative is
2sxyu
f ′ (u) = 2uy 2 + √
> 0.
1 − u2
Thus, since f is continuous on [s, 1] (including at the endpoint u = 1), f is strictly increasing
on [s, 1], so its global minimum on [0, 1] lies in [0, s] and equals (cx − sy)2+ .
√
√
Finally, s 7→ 1 − s2 x − sy is strictly decreasing on [0, 1], so (cx − sy)2+ ≥ ( 1 − ε2 x − εy)2+ for
all s ∈ [0, ε].
√
√
For sharpness, let v̂ = v/x and ŵ = w/y. If 1 −√ε2 x ≥ εy, set u = √
1 − ε2 v̂ − εŵ; then
2
2
2
∥u∥ = 1,p∥(I − |u⟩⟨u|)v∥ = εx, and |⟨u, v + w⟩| p= ( 1 − ε x − εy) . If 1 − ε2 x < εy, set
s0 := x/ x2 + y 2 ∈ (0, ε) and u′ = (yv̂ − xŵ)/ x2 + y 2 , which satisfies ⟨u′ , v + w⟩ = 0 and
∥(I − |u′ ⟩⟨u′ |)v∥ = s0 x < εx.
Lemma 2.2 (Exact Convex Young Linearization of (a − b)2+ ). For all real numbers a, b ≥ 0,
(a − b)2+ = sup


α≥0

α
a2 − αb2 ,
1+α


(25)

where for a > b > 0 the unique maximizer is α⋆ = (a − b)/b > 0, for a ≤ b the supremum is
attained at α⋆ = 0, and for a > 0 = b the supremum is a2 as α → ∞.
Proof. Direct expansion gives, for every α ≥ 0,
(a − b) −
2


α
1
a2 − αb2 =
a2 − 2ab + (1 + α)b2 =
1+α
1+α


2
√
a
√
− 1 + α b ≥ 0.
1+α


2

1
α
α
a2 − αb2 ≤ α 1+α
− 1 b2 = − 1+α
b2 ≤ 0 = (a − b)2+ for all α ≥ 0, with
When a ≤ b, we have 1+α
equality at α = 0. When a > b > 0, the squared residual vanishes uniquely at 1 + α⋆ = a/b, i.e.,
α⋆ = (a − b)/b.


Proof of Theorem 1.1. Part (b) (established first from the scalar functional FD ). Let
x ∈ RV≥0 \ {0} be arbitrary, and consider the Rayleigh quotient R(x) := FD (x; ε)/∥x∥22 . Perform
p
P
a single topological sweep through v = 1, 2, . . . , L: whenever 1 − ε2v xv < εv ( u∈N − (v) x2u )1/2 ,
replace xv by the strictly larger value
x̃v := p

εv
1 − ε2v

s

X

x2u > xv ,

u∈N − (v)

leaving all other coordinates unchanged. At step v, the v-th summand of FD remains 0; every
earlier summand w < v is untouched because v ∈
/ N − (w); and for every later vertex w > v with
P
−
v ∈ N (w), the subtracted term εw ( u∈N − (w) x2u )1/2 strictly increases, so the w-th summand
(·)2+ does not increase. Meanwhile, ∥x̃∥22 = ∥x∥22 + (x̃2v − x2v ) > ∥x∥22 . Consequently, R(x̃) ≤ R(x),
with strict inequality whenever
Because updating v never modifies any predecessor
p FD (x; ε) > 0. P
2
u < v, the cone inequality 1 − εw xw ≥ εw ( u∈N − (w) x2u )1/2 established at step w is preserved
for all subsequent steps v > w. After one sweep, the normalized output x̃/∥x̃∥2 belongs to CD (ε)
with R(x̃/∥x̃∥2 ) ≤ R(x), and no strict update can occur at a global minimizer with FD (x⋆ ; ε) > 0.
Part (a). Let (H, {Ev }, {Qv }) be any admissible D-martingale system with parameter ε,
P
and let ψ ∈ H be a unit vector. Decompose ψ = v∈V vv with vv := Ev ψ mutually orthogonal
P
and xv := ∥vv ∥ ≥ 0 satisfying v∈V x2v = 1. Fix v ∈ V . By (3), Qv vw = 0 for w > v, while
Qv commutes with Ew for every w < v with w ∈
/ N − (v). Therefore the subspaces Ew (w < v,
L
−
w∈
/ N (v)) and Ev ⊕ u∈N − (v) Eu are mutually orthogonal and invariant under Qv , giving
∥Qv ψ∥2 =

X


∥Qv vw ∥2 + Qv vv +

w<v
w∈N
/ − (v)

X
u∈N − (v)

9

vu

 2

≥ Qv vv + wv

 2

,


where wv := u∈N − (v) vu is orthogonal to vv and has norm ∥wv ∥ = ( u∈N − (v) x2u )1/2 . Applying
P
Lemma 2.1 to (Qv , vv , wv ) and summing over v ∈ V gives ⟨ψ, v∈V Qv ψ⟩ ≥ FD (x; ε), hence
ΓD (ε) ≥ min∥x∥2 =1,x≥0 FD (x; ε).
For the converse inequality, by Part (b) choose a global minimizer x⋆ ∈ CD (ε) with ∥x⋆ ∥2 = 1,
p
P
so 1 − ε2v x⋆v ≥ εv yv⋆ for every v ∈ V , where yv⋆ := ( u∈N − (v) (x⋆u )2 )1/2 . On H = CL with
orthonormal basis {e1 , . . . , eL } and Ev = |ev ⟩⟨ev |, define for each v ∈ V a unit vector uv ∈
span{ew : w ∈ {v} ∪ N − (v)}: if N − (v) = ∅, set uv = ev ; if N − (v) ̸= ∅ and yv⋆ > 0, set
P

P

uv :=

q

1 − ε2v ev −

εv
yv⋆

if N − (v) ̸= ∅ and yv⋆ = 0, pick any unit weights cvu (
P
εv u∈N − (v) cvu eu . Let Qv := |uv ⟩⟨uv |. Then:

x⋆u eu ;

X

(26)

u∈N − (v)
2
u∈N − (v) cvu = 1) and set uv :=

P

p

1 − ε2v ev −

(i) ∥uv ∥2 = (1 − ε2v ) + ε2v = 1, so Qv is an orthogonal projection.
(ii) For w > v, ⟨uv , ew ⟩ = 0, so Qv Ew = 0. For w ∈
/ {v} ∪ N − (v), ⟨uv , ew ⟩ = 0, so Qv Ew =
Ew Qv = 0.
(iii) Ev (I − Qv )Ev = (1 − |⟨uv , ev ⟩|2 )Ev = ε2v Ev , so ∥(I − Qv )Ev ∥ = εv .
(iv) Since 1 − ε2v > 0, a vector ϕ = w≥v ϕw ew ∈ ran(Gv−1 ) satisfies Qv ϕ = 0 if and only if
p
1 − ε2v ϕv = 0, i.e., ϕ ∈ ran(Gv ); hence Gv = Gv−1 ∧ (I − Qv ).
p

P

(v) If ({v} ∪ N − (v)) ∩ ({w} ∪ N − (w)) = ∅, then ⟨uv , uw ⟩ = 0, so Qv Qw = Qw Qv = 0.
Evaluating

v∈V Qv on the unit vector ψ

P

⋆ := P
⋆
v∈V xv ev yields

+

*
⋆

ψ ,

X

Qv ψ

⋆

=

X

|⟨uv , ψ ⋆ ⟩|2 =

1 − ε2v x⋆v − εv yv⋆

2

= FD (x⋆ ; ε),

v∈V

v∈V

v∈V

X q

which proves (5) and simultaneous attainment of all structural axioms.
Part (c). On the 1D chain DL,ℓ with ε1 = 0 and εn = ε (n ≥ 2), apply Lemma 2.2 at every
α
n ≥ 2 with a uniform dual parameter α ≥ 0 (using x21 ≥ 1+α
(1 − ε2 )x21 at n = 1):
L
X

L
X
α
αε2
FDL,ℓ (x; ε) ≥
(1 − ε2 )x2n −
1
+
α
n=1
n=2


≥

α
(1 − ε2 ) − α(ℓ − 1)ε2
1+α

min(ℓ−1,n−1)

X

x2n−j

j=1

X
L

x2n .

n=1

Each index m ∈ {1, . . . , L} appears as√a predecessor of at
√ most ℓ − 1 indices n > m. Maximizing
over α ≥ 0 by Lemma 2.2 (with a = 1 − ε2 and b = ε ℓ − 1) yields Γℓ (L; ε) ≥ Φ⋆ℓ (ε) for every
L ≥ 1.
q

2
πn
For sharpness as L → ∞, take the normalized sinusoidal test vector xn = L+1
sin L+1
πj
πn
(1 ≤ n ≤ L). For each n ≥ ℓ and 1 ≤ j ≤ ℓ − 1, | sin( π(n−j)
L+1 ) − sin( L+1 )| ≤ L+1 , so by Minkowski’s
P
2
3
inequality and ℓ−1
j=1 j < ℓ /3,

v
s
u
ℓ−1
uX
√
u
t
x2n−j − ℓ − 1 xn ≤
j=1

2
π
L+1 L+1

v
u
ℓ−1
uX
u
t
j2 ≤
j=1

πℓ3/2
.
(L + 1)3/2

Summing over n = ℓ, . . . , L and noting that the boundary terms 1 ≤ n ≤ ℓ − 1 contribute O(ℓ3 /L3 ),
we obtain FDL,ℓ (x; ε) ≤ Φ⋆ℓ (ε) + O(ℓ3/2 /L), proving limL→∞ Γℓ (L; ε) = Φ⋆ℓ (ε).
10


√
√
p
Finally, for 0 < ε < 1/ ℓ, we have 1 − ε2 > (ℓ − 1)/ℓ, whence
√
p
√
√

ε
ε/ ℓ
ε2
2
p
√
√
=√
1− 1−ε =
<
=ε ℓ− ℓ−1 .
1 + (ℓ − 1)/ℓ
1 + 1 − ε2
ℓ+ ℓ−1
√
√
√
2 − ε ℓ − 1 > 1 − ε ℓ > 0, proving Φ⋆ (ε) > ΦNac (ε). Differentiating at
Rearranging
gives
1
−
ε
ℓ
ℓ
√
εc = 1/ ℓ yields
√
√
√

d p
ℓ
1/ ℓ
2
,
1−ε −ε ℓ−1
− ℓ − 1 = −√
√ = −p
dε
(ℓ − 1)/ℓ
ℓ−1
ε=1/ ℓ
√
√
d
ℓ
whereas dε
(1 − ε ℓ) = − ℓ. Squaring the ratio gives limε↑1/√ℓ Φ⋆ℓ (ε)/ΦNac
ℓ (ε) = ℓ−1 .

3

Finite-Size Spectrum, Chebyshev–Robin Quantization, and
Edge-Mode Bifurcation

Proof of Theorem 1.2. Part (a). We prove the general directed-tree statement first, of which the
1D chain ℓ = 2 is the linear special case. Let T = (V, A) be a finite directed tree (topologically
ordered 1, . . . , L) in which every vertex v has at most one predecessor; denote this unique
predecessor by π(v) when N − (v) ̸= ∅, and call v a root if N − (v) = ∅ (where εv = 0). Define the
lower-triangular matrix BT ∈ RL×L by (BT x)v = xv for roots and (BT x)v = cv xv − εv xπ(v) for
p
non-roots, where cv = 1 − ε2v > 0. Since each non-root has a single predecessor, FT (x; ε) =
∥(BT x)+ ∥22 . By Theorem 1.1(a)–(b), there exists a minimizer x⋆ ∈ CT (ε) with ∥x⋆ ∥2 = 1, so
ΓT (ε) =

min

x≥0, ∥x∥2 =1
BT x≥0

∥BT x∥22 ≥ λmin (BT⊤ BT ).

For the reverse inequality, write T := BT⊤ BT . Since BT is lower triangular with strictly positive
diagonal cv > 0, T is symmetric positive definite. Moreover, every off-diagonal entry of T is
P
non-positive: for u ̸= w, (BT⊤ BT )uw = v∈V (BT )vu (BT )vw can be nonzero only when one of
u, w is the parent of the other, giving −cv εv ≤ 0. Thus µI − T is entrywise non-negative for
µ > maxv Tvv . By Perron–Frobenius (applied to each connected component), T has an entrywise
non-negative unit eigenvector v ≥ 0 with T v = λv, where λ = λmin (T ) > 0 (and v > 0 strictly
when T is connected with εv > 0 on non-roots). Let w := BT v. Then BT⊤ w = T v = λv ≥ 0, which
reads componentwise
cu wu −

X

εs ws = λvu ≥ 0

(cu = 1 at roots).

(27)

s∈N + (u)

We show wu ≥ 0 for all u (and wu > 0 when v > 0) by reverse topological induction from
u = L down to u = 1. Every child s ∈ N + (u) satisfies s > u; thus if u is a leaf (N + (u) = ∅),
(27) gives cu wu = λvu ≥ 0, hence wu ≥ 0. Inductively, if ws ≥ 0 for all s ∈ N + (u), then
P
cu wu = λvu + s∈N + (u) εs ws ≥ 0, so wu ≥ 0 (and > 0 when vu > 0). Hence v ∈ CT (ε) and
FT (v; ε) = ∥BT v∥22 = λmin (T ), proving ΓT (ε) = λmin (T ).
Part (b). For the 1D chain JL (ε) = BL (ε)⊤ BL (ε), direct multiplication yields the tridiagonal
Jacobi matrix
1 + ε2 −a 0 · · ·
0
 −a
1 −a · · ·
0 



.. 
..


.
−a 1
. ,
JL (ε) =  0
 .

..
..
 .

. 1
 .
.
−a 
0
0 · · · −a 1 − ε2




11

p

a = ε 1 − ε2 , r = √

ε
.
1 − ε2

(28)


Setting z := (1 − λ)/(2a) and dividing JL (ε) − λIL by a produces the normalized tridiagonal matrix
ML (z, r) with off-diagonal entries −1 and diagonal entries (2z + r, 2z, . . . , 2z, 2z − r) (since
ε2 /a = r). Let dk (z, r) denote the leading k × k principal minor of ML (z, r) for 0 ≤ k ≤ L − 1
(d0 = 1, d1 = 2z + r, and dk+2 = 2zdk+1 − dk ). By induction on k ≥ 0,
dk+1 (z, r) = Uk+1 (z) + rUk (z).

(29)

Indeed, for k = 0, d1 = 2z + r = U1 (z) + rU0 (z); for k = 1, d2 = 2z(2z + r) − 1 = (4z 2 − 1) + r(2z) =
U2 (z) + rU1 (z); and the three-term recurrence 2z(·) − (·) preserves this linear combination.
Expanding det ML (z, r) along its last row gives, for all L ≥ 2,
det ML (z, r) = (2z − r) dL−1 (z, r) − dL−2 (z, r)
= (2z − r) UL−1 (z) + rUL−2 (z) − UL−2 (z) + rUL−3 (z)


= 2zUL−1 (z) − UL−2 (z) − r2 UL−2 (z) + r 2zUL−2 (z) − UL−3 (z) − UL−1 (z)


= UL (z) − r2 UL−2 (z),
with U−1 := 0 for L = 2 (verified directly: (2z − r)(2z + r) − 1 = (4z 2 − 1) − r2 = U2 (z) − r2 U0 (z)).
Notice that the term linear in r cancels identically. (Tridiagonal Toeplitz determinants with
perturbed corner entries have classical Chebyshev representations [12, 25, 17]; the essential
feature here is the conjugate Robin boundary pair (+r, −r) arising from the exact nonlinear-tolinear collapse of JL (ε) = BL (ε)⊤ BL (ε).) Substituting z = cos θ (θ ∈ (0, π)) uses Uk (cos θ) =
sin((k + 1)θ)/ sin θ to give sin((L + 1)θ) = r2 sin((L − 1)θ), while z = cosh κ (κ > 0) uses
Uk (cosh κ) = sinh((k + 1)κ)/ sinh κ to give sinh((L + 1)κ) = r2 sinh((L − 1)κ).
Part (c). Define PL (z; r) := UL (z) − r2 UL−2 (z). Because JL (ε) is symmetric positive definite
with irreducible negative off-diagonals, its eigenvalues 0 < λ1 < · · · < λL are simple and correspond
to L simple real roots z1 > z2 > · · · > zL of PL (z; r) = 0, with Γ2 (L; ε) = λ1 = 1 − 2az1 .
(ii) Critical point (r = 1). The Chebyshev identity UL (z) − UL−2 (z) = 2TL (z) yields PL (z; 1) =

2TL (z), whose L roots are zk = cos (2k−1)π
(1 ≤ k ≤ L). At r = 1, 2a = 1, so λ1 =
2L
2
2
2
1 − cos(π/(2L)) = 2 sin (π/(4L)) = π /(8L ) + O(L−4 ).
(i) Subcritical regime (0 < r < 1). Since Uk (1) = k+1, we have PL (1; r) = (L+1)−r2 (L−1) > 0.
sinh((L+1)κ)
satisfies
Moreover, for z = cosh κ > 1, the function gL (κ) := sinh((L−1)κ)
d
ln gL (κ) = (L + 1) coth((L + 1)κ) − (L − 1) coth((L − 1)κ) > 0,
dκ
because t 7→ t coth t has strictly positive derivative (sinh(2t) − 2t)/(2 sinh2 t) > 0 on (0, ∞). Hence
2
gL (κ) > gL (0+ ) = L+1
L−1 > 1 > r for all κ > 0, so PL has no root in [1, ∞) and all L roots lie
in (−1, 1). Writing z1 = cos θ1 , we have sin((L + 1)θ1 ) = r2 sin((L − 1)θ1 ). At θ = π/(L + 1),
the LHS vanishes while the RHS is r2 sin( L−1
L+1 π) > 0; hence θ1 ∈ (0, π/(L + 1)). Rewriting
sin((L + 1)θ1 ) = r2 sin((L − 1)θ1 ) as
tan(Lθ1 ) = −

1 + r2
tan θ1 ,
1 − r2

2

π
we obtain Lθ1 = π − 1+r
+ O(L−2 ), hence θ1 = Lπ + O(L−2 ) and
1−r2 L

ε
Γ2 (L; ε) = 1 − 2a cos θ1 = (1 − 2a) + aθ12 + O(θ14 ) = Φ⋆2 (ε) +

√

1 − ε2 π 2
+ O(L−3 ).
L2

(iii) Finite-size edge-mode bifurcation and supercritical decay. By strict monotonicity of gL (κ)
from (L + 1)/(L − 1) to +∞ on (0, ∞), the equation gL (κ) = r2 has a (unique) root κL > 0
if and only if r2 > (L + 1)/(L − 1), which is equivalent to ε2 > (L + 1)/(2L) = εedge (L)2 . At

12


r2 = (L + 1)/(L − 1), z1 = 1 is the largest root (since gL (κ) > r2 for all κ > 0 and PL (1; r) = 0),
giving
s
√
L+1 L−1
L2 − 1
1
√
Γ2 (L; εedge (L)) = 1 − 2a = 1 − 2
.
·
=1−
=
2L
2L
L
L(L + L2 − 1)
−2(L+1)

1−r
2
2 −2L gives
Finally, fix r > 1 and let L → ∞. Since gL (ln r) = r2 1−r
−2(L−1) > r , while testing δ = r r

gL (ln r − δ) = r2 1 − (r2 + r−2 )r−2L + o(r−2L ) < r2 for all sufficiently large L, strict monotonicity
of gL brackets the unique root as κL = ln r − δL with 0 < δL < r2 r−2L , hence LδL → 0. Expanding
gL (ln r − δL ) = r2 and retaining the secular factor e2(L±1)δL = 1 + 2(L ± 1)δL + O(L2 δL2 ):

e−2δL


1 − r−2(L+1) e2(L+1)δL
r4 − 1 −2L
=
1
=⇒
2δ
=
r
1 + O(Lr−2L ) .
L
2
−2(L−1)
2(L−1)δ
L
r
1−r
e

Using 2a = 2r/(r2 + 1), cosh(ln r) = (r2 + 1)/(2r) (so 1 − 2a cosh(ln r) = 0), and sinh(ln r) =
(r2 − 1)/(2r), Taylor expansion at ln r yields
Γ2 (L; ε) = 1 − 2a cosh(ln r − δL ) = 2a sinh(ln r) δL + O(δL2 )
=


r2 − 1 r4 − 1 −2L
(r2 − 1)2 −2L
−2L 
·
r
1
+
O(Lr
)
=
r
1 + O(Lr−2L ) ,
2
2
2
r +1
2r
2r
4

−2L coming from
using (r4 − 1)/(r2 + 1) = r2 − 1 (with the leading relative correction +L r r−1
2 r
the secular term e2(L−1)δL ). Substituting r2 = ε2 /(1 − ε2 ) produces (14).

4

Convex Sion Duality and Perron–Frobenius Graph Thresholds

Proof of Theorem 1.3. Part (a). Define the primal objective on the compact simplex ∆m−1 by
EB (p; ε) :=

m q
X

q

(1 − ε2i )pi − εi (Bp)i

i=1

2
+

.

By Lemma 2.2, for every p ∈ ∆m−1 ,
EB (p; ε) = sup L(p, α),

L(p, α) :=

α∈Rm
≥0

m
X
i=1

m
X
αi
(1 − ε2i ) −
Bki αk ε2k pi .
1 + αi
k=1

!

(30)

Notice that L(p, α) is continuous on ∆m−1 × Rm
≥0 , affine (hence convex) in p ∈ ∆m−1 , and concave
αi
1
in α ∈ Rm
(since
α
→
7
=
1
−
is
concave
and −αk is linear). Because ∆m−1 is compact
i
≥0
1+αi
1+αi
m
and convex and R≥0 is convex, Sion’s minimax theorem [21] yields strong duality without gap:
min EB (p; ε) = min

p∈∆m−1

sup L(p, α) = sup

p∈∆m−1 α∈Rm

min L(p, α)

p∈∆m−1
α∈Rm
≥0

≥0

m
X
αi
(1 − ε2i ) −
Bki αk ε2k ,
1 + αi
k=1

!

= sup

min

1≤i≤m
α∈Rm
≥0

establishing (15).
Now let ΛN = {1, . . . , N }D × {1, . . . , m} be any finite box in the acyclic periodic lifting D∞ ,
m
N
and let x ∈ RΛ
≥0 with ∥x∥2 = 1. For any α ∈ R≥0 , assign the type-dependent dual parameter αi
to every vertex (k, i) ∈ ΛN . At any boundary source where NΛ−N (k, i) = ∅, the local contribution
αi
is x2k,i ≥ 1+α
(1 − ε2i )x2k,i ; at every non-source vertex, Lemma 2.2 yields the same lower bound
i
P
minus αi ε2i (k′ ,j)∈N − (k,i) x2k′ ,j . Summing over ΛN gives
ΛN



FDΛN (x; ε) ≥

X
(k,i)∈ΛN



 αi
(1 − ε2i )x2k,i − αi ε2i

1 + αi

X
−
(k′ ,j)∈NΛ
(k,i)
N

13

x2k′ ,j  .



Every vertex (k ′ , j) ∈ ΛN has at most Bij successors of type i inside ΛN (exact count Bij in the
interior, and possibly fewer near ∂ΛN ). Reordering the sum therefore gives
m
X
αj
(1 − ε2j ) −
Bij αi ε2i x2k′ ,j
1 + αj
i=1

!

FDΛN (x; ε) ≥

X
(k′ ,j)∈ΛN

m
X
αj
(1 − ε2j ) −
Bij αi ε2i .
1 + αj
i=1

!

≥ min

1≤j≤m

Taking the supremum over α ∈ Rm
≥0 and using Theorem 1.1(a) and (15) yields the uniform
finite-volume lower bound ΓDΛN (ε) ≥ Γ⋆ (B; ε) for every N ≥ 1.
For the matching upper bound and Bloch realization as N → ∞, we treat the subcritical
and critical/supercritical cases separately. First suppose Γ⋆ (B; ε) > 0, and let p⋆ ∈ ∆m−1 be
any primal minimizer. We claim that p⋆ satisfies the cone inequality (1 − ε2i )p⋆i ≥ ε2i (Bp⋆ )i
and strict positivity p⋆i > 0 for all i ∈ {1, . . . , m}. Indeed, if (1 − ε2i )p⋆i < ε2i (Bp⋆ )i for some i,
ε2

replacing p⋆i by p̃i := 1−εi 2 (Bp⋆ )i > p⋆i leaves the i-th summand equal to 0, does not increase
i

any other summand (since B ≥ 0), and strictly increases the total mass ∥p̃∥1 > 1; normalizing
p̃/∥p̃∥1 ∈ ∆m−1 strictly decreases the 1-homogeneous objective EB > 0, contradicting minimality of
p⋆ . Moreover, if p⋆i = 0 for some i, the cone inequality forces (Bp⋆ )i = 0, hence p⋆j = 0 for every j
with Bij > 0; iterating along directed paths using the irreducibility of B yields pq⋆ = 0, contradicting
P ⋆
⋆
⋆
⋆
p⋆j /(Bp⋆ )i are well
i pi = 1. Thus pi > 0 and (Bp )i > 0 for all i, so the Bloch weights cij =
defined and satisfy

⋆ 2
, define rank-one projections Qk,i = |uk,i ⟩⟨uk,i | with
j Bij (cij ) = 1. On ΛN
q
P
uk,i = ek,i at boundary sources and uk,i = 1 − ε2i ek,i − εi (k′ ,j)∈N − (k,i) c̃k,i;k′ ,j ek′ ,j (using c⋆ij
Λ

P

N

in the interior, where all Bij predecessors lie inside ΛN , and rescaled unit weights on the boundary
shell). Evaluating on the normalized sine-modulated test vector
(N )
xk,i :=

q

p⋆i ηN (k),


ηN (k) :=

2
N +1

D/2 Y
D

πkr
sin
,
N +1
r=1


for every displacement δ ∈ ZD with ∥δ∥∞ ≤ R (the finite interaction range of D∞ ), telescoping
π|δr |
−δr )
r
) − sin( Nπk+1
)| ≤ N
the D-fold sine product and using | sin( π(kNr+1
+1 gives
πDR
N +1

|ηN (k − δ) − ηN (k)| ≤


2
N +1

D/2

.

D
Hence at every interior cell k ∈ Λint
N := {R + 1, . . . , N − R} , Minkowski’s inequality yields

v
u
u
t

p⋆j ηN (k ′ )2 −

X

q

(Bp⋆ )i ηN (k) ≤

q

(Bp⋆ )i

−
(k′ ,j)∈NΛ
(k,i)
N

πDR
N +1


2
N +1

D/2

.

Since k∈{1,...,N }D ηN (k)2 = 1 and k∈Λint ( N 2+1 )D ≤ 2D , expanding the squares and summing
N
⋆
−1 ). Meanwhile, the
over k ∈ Λint
N gives an interior contribution of at most EB (p ; ε) + OB,D,R (N
D−1 . Directly in the
boundary shell ∂R ΛN := {1, . . . , N }D \ Λint
N has cardinality at most 2DRN
P
(N ) 2
2
scalar functional (5), (a − b)2+ ≤ a2 bounds each boundary-shell cell by m
i=1 (xk,i ) = ηN (k) ≤
2
( N +1 )D , immediately giving lim supN →∞ ΓDΛN (ε) ≤ EB (p⋆ ; ε) via Theorem 1.1(a). Furthermore,
for the explicit periodic rank-one
projections Q
= |uk,i ⟩⟨uk,i | themselves, every vertex (k, i) with
q
qk,i
P

P

(N )

k ∈ ∂R ΛN satisfies both 0 ≤ 1 − ε2i xk,i ≤
the cone inequality (1 − ε2i )p⋆i ≥ ε2i (Bp⋆ )i )
0 ≤ εi

X

(N )

q

(1 − ε2i )p⋆i ( N 2+1 )D/2 and (by Cauchy–Schwarz and

c̃k,i;k′ ,j xk′ ,j ≤ εi (Bp⋆ )i


−
(k′ ,j)∈NΛ
(k,i)
N

14

2
N +1

D/2

≤

q

(1 − ε2i )p⋆i


2
N +1

D/2

,


so their difference directly obeys |⟨uk,i , x(N ) ⟩|2 ≤ (1 − ε2i )p⋆i ( N 2+1 )D ≤ p⋆i ( N 2+1 )D . Summing over
P
i ∈ {1, . . . , m} and k ∈ ∂R ΛN bounds the entire boundary-shell energy of
Qk,i on x(N ) by
D+1
⋆
⋆
2
DR/N → 0. Thus lim supN →∞ ΓDΛN (ε) ≤ EB (p ; ε) = Γ (B; ε).
Second, suppose Γ⋆ (B; ε) = 0, so ρ := ρ(Dε B) ≥ 1 by Part (b) (proved independently
below from (15)). Let p⋆ ∈ ∆m−1 be the strictly positive Perron–Frobenius right eigenvector
ε2

of the irreducible non-negative matrix Dε B, satisfying 1−εi 2 (Bp⋆ )i = ρp⋆i ≥ p⋆i for all i. Define
i

p
ε̃2
p⋆
ε2
rescaled admissible local overlaps ε̃i ∈ (0, εi ] by 1−ε̃i 2 := ρ1 1−εi 2 = (Bpi⋆ )i . Then 1 − ε̃2i p⋆i =
i
i
p
ε̃i (Bp⋆ )i holds
q identically for all i, so the rank-one projections with overlaps ε̃i ≤ εi and Bloch
⋆
weights cij = p⋆j /(Bp⋆ )i are admissible for ε and yield energy O(N −1 ) → 0 on x(N ) . Hence
limN →∞ ΓDΛN (ε) = Γ⋆ (B; ε) in all regimes.
q

Part (b). Assume first that ρ(BDε ) < 1. Since B is irreducible and εi ∈ (0, 1), the nonnegative matrix Dε B ⊤ is irreducible and has the same spectral radius ρ := ρ(Dε B ⊤ ) = ρ(BDε ) < 1.
⊤
By Perron–Frobenius, there exists a strictly positive vector u ∈ Rm
>0 satisfying Dε B u = ρu, i.e.,
1−ε2

(B ⊤ u)i = ρ ε2 i ui for every i. Set αi := δui /ε2i > 0 with δ > 0. Then for every i ∈ {1, . . . , m},
i

m
X
αi
1 − ε2i
(1 − ε2i ) −
Bki αk ε2k = δ
ui
1 + αi
ε2i
k=1

1
−ρ .
1 + δui /ε2i
!

Choosing δ > 0 small enough that (1 + δui /ε2i )−1 > ρ for all i gives a strictly positive dual lower
bound, so Γ⋆ (B; ε) > 0.
Conversely, suppose ρ(BDε ) ≥ 1. Then ρ(Dε B) = ρ(BDε ) ≥ 1, and by Perron–Frobenius for
the irreducible non-negative matrix Dε B, there exists v ∈ Rm
ε Bv = ρv ≥ v. Equivalently,
>0 with Dq
ε2i (Bv)i ≥ (1 − ε2i )vi for every i. Setting p := v/∥v∥1 ∈ ∆m−1 yields (1 − ε2i )pi − εi (Bp)i ≤ 0
for all i, so Γ⋆ (B; ε) ≤ EB (p; ε)= 0.
ε2
Part (c). For B = d0B d0A and εA = εB = ε, we have BDε = 1−ε
2 B, whose spectral radius
√
√
2
ε
is 1−ε
dA dB . Thus ρ(BDε ) < 1 if and only if ε2 < (1 + dA dB )−1 , yielding (17). Moreover, for
2
any p = (x2A , x2B ) ∈ ∆1 with xA , xB ≥ 0, the primal objective is
p

EB (p; ε) =

p

2

1 − ε2 xA − ε dA xB + +
p

p

2

1 − ε2 xB − ε dB xA + .
p

Define the 2 × 2 Bloch matrix
√
√ !
1 − ε2 √
−ε dA
√
M :=
,
−ε dB
1 − ε2

!
√
√
√
2
2( d + d )
1
−
ε
1
+
(d
−
1)ε
−ε
A
B
B
√
√
√
M M=
.
−ε 1 − ε2 ( dA + dB )
1 + (dA − 1)ε2
√
For ε < εc (dA , dB ), det M = 1 − ε2 − ε2 dA dB > 0, so M ⊤ M is positive definite with strictly
⋆ , x⋆ )⊤ > 0
negative off-diagonal entries. Its Perron–Frobenius ground eigenvector
x⋆ = (x√
A B
√
⋆
⊤
⊤
⋆
2
has w√ = M x satisfying
M
w
=
λ
(M
M
)x
>
0:
explicitly,
1
−
ε
w
−
ε
dB wB > 0
min
A
√
√
√
and 1 − ε2 wB − ε dA wA > 0. Multiplying the first by 1 − ε2 and adding ε dB times
the second gives (det M ) wA > 0, hence wA > 0 and symmetrically wB > 0. Thus M x⋆ >
0, so Γ⋆bip (dA , dB ; ε) ≤ EB ((x⋆ )◦2 ; ε) = ∥M x⋆ ∥22 = λmin (M ⊤ M ). Conversely, setting αi⋆ :=
√
√
α⋆
wi /(ε di x⋆ī ) > 0 (Ā = B, B̄ = A) gives 1+αi ⋆ = wi /( 1 − ε2 x⋆i ) and therefore
⊤

i

αi⋆
(1 − ε2 ) − dī αī⋆ ε2 =
1 + αi⋆

√

1 − ε2 wi − ε dī wī
(M ⊤ w)i
=
= λmin (M ⊤ M )
x⋆i
x⋆i
p

for both i ∈ {A, B}. Hence the dual supremum in (15) is at least λmin (M ⊤ M ), proving equality on
(0, εc (dA , dB )). Computing the smaller eigenvalue of the 2 × 2 symmetric matrix M ⊤ M yields (18),
15


Table 1: Certified bipartite periodic graph
benchmarks (Theorem 1.3): exact thresholds εc (dA , dB )
√
vs. classical Nachtergaele barrier 1/ dmax + 1, exact rational dual lower bounds (Layer 1), and
65-digit interval enclosures of Γ⋆bip (dA , dB ; ε) (Layer 2).
(dA , dB )

ε

Classical εNac
c

(1, 3)
(1, 3)
(1, 4)
(2, 5)

1/2 0.500000 (fails)
3/5 0.500000 (fails)
1/2 0.447214 (fails)
2/5
0.408248

Bipartite εc (dA , dB )

Layer-1 Dual Cert

Γ⋆bip (dA , dB ; ε)

0.60500033 . . .
0.60500033 . . .
0.57735026 . . .
0.49015617 . . .

149/5360 ≈ 0.02780
2129/25432500 ≈ 0.0000837
37/2900 ≈ 0.01276
386709/9568750 ≈ 0.04041

0.040860201284 . . .
0.000099631543 . . .
0.022918271701 . . .
0.040433806299 . . .

which also agrees at both endpoints: at ε = 0 it gives 1, and at ε = εc (dA , dB ) it vanishes
identically, matching Part (b).

5

Halmos Rigidity and Distance-Resolved Water-Filling

Proof of Theorem 1.4. Part (a). By (3), Qn Em = 0 for all m > n and [Qn , Em ] = 0 for
L
L
all m ≤ n − ℓ. Hence Qn leaves both m>n Em and m≤n−ℓ Em invariant, so it reduces their
orthogonal complement Wn = En ⊕Fn . Write the block decomposition of the orthogonal projection
Qn |Wn with respect to Wn = En ⊕ Fn as
!

Qn |Wn =

A X
,
X∗ C

A = En Qn En ,

X = En Qn Fn ,

C = Fn Qn Fn .

Idempotence Q2n = Qn gives A−A2 = XX ∗ and C−C 2 = X ∗ X. Since ∥A∥ ≤ 1 and ∥(I−Qn )En ∥ =
εn < 1, we have spec(A) ⊂ [1 − ε2n , 1] and inf spec(A) = 1 − ε2n > 0. By p
Halmos’s two-projection
theorem
[9]
(using
the
polar
decomposition
X
=
U
|X|
with
|X|
=
C(I − C) and |X ∗ | =
p
∗
⊥
⊥
A(I − A), which intertwines A on (ker X ) with IFn − C on (ker X) via AU = U (IFn − C)),
every spectral value λ ∈ spec(A) ∩ (0, 1) has 1 − λ ∈ spec(C). If εn = 0, εn ≤ ∥Qn Fn ∥ is trivial; if
εn ∈ (0, 1), then λ = 1 − ε2n ∈ spec(A) ∩ (0, 1), so ε2n = 1 − λ ∈ spec(C), whence
ε2n ≤ ∥C∥ = ∥Fn Qn Fn ∥ = ∥Qn Fn ∥2 .
Furthermore, for any unit vector w =
∥Qn w∥ = sup

D

Qn u0 ,

∥u0 ∥=1

≤

k
X

j=1 wj ∈ Fn (k := min(ℓ − 1, n − 1), wj = En−j w),

Pk

k
X

wj

E

≤ sup

k
X

∥En−j Qn u0 ∥∥wj ∥

∥u0 ∥=1 j=1

j=1

v
u
k
uX
u
2 ,
t
σn,j
∥Qn En−j ∥∥wj ∥ ≤

j=1

j=1

by Cauchy–Schwarz (using ∥En−j Qn ∥ = ∥Qn En−j ∥ = σn,j and j ∥wj ∥2 = 1). Taking the
P
2 )1/2 , proving (19). For ℓ = 2 and n ≥ 2,
supremum over unit w ∈ Fn yields ∥Qn Fn ∥ ≤ ( kj=1 σn,j
Fn = En−1 , so σn,1 = ∥Qn Fn ∥ ≥ εn unconditionally.
P
Part (b). Fix n and a vector ψ = L
m=1 vm with vm = Em ψ and xm = ∥vm ∥. If xn = 0,
the lower bound (·)2+ is 0; assume xn > 0. Since ∥(I − Qn )vn ∥ ≤ εxn < xn , the vector Qn vn is
P
nonzero; define the unit vector u := Qn vn /∥Qn vn ∥ ∈ ran(Qn ). Projecting Qn (vn + ℓ−1
j=1 vn−j )
(setting vm := 0 for m ≤ 0) onto Cu ⊂ ran(Qn ) gives
P


∥Qn ψ∥2 ≥ Qn vn +

ℓ−1
X

vn−j

 2

≥ ⟨u, vn ⟩ +

j=1

ℓ−1
X

⟨u, vn−j ⟩

j=1

16

2



≥ ∥Qn vn ∥ −

ℓ−1
X
j=1

2

cj xn−j  ,
+


where cj := |⟨u, v̂n−j ⟩| (v̂n−j = vn−j /xn−j when xn−j > 0, else cj = 0). Because u ∈ ran(Qn ), we
have
cj = |⟨u, Qn v̂n−j ⟩| ≤ ∥u∥∥Qn v̂n−j ∥ ≤ σj
(1 ≤ j ≤ ℓ − 1),
and by Bessel’s inequality applied to the orthonormal vectors v̂n and {v̂n−j : xn−j > 0},
ℓ−1
ℓ−1
X
∥Qn vn ∥2 X
2
2
+
c
=
|⟨u,
v̂
⟩|
+
c2j ≤ ∥u∥2 = 1.
n
j
x2n
j=1
j=1
ℓ−1
2
2
2
2
Hence ℓ−1
j=1 cj ≤ 1 − ∥Qn vn ∥ /xn ≤ ε . Setting K := {c ∈ R≥0 : cj ≤ σj ,
conclude that for every n,

Pℓ−1 2
2
j=1 cj ≤ ε }, we

P

2

∥Qn ψ∥ ≥

p

1 − ε2 x

2

n − bn (x)

+

bn (x) := max

,

c∈K

ℓ−1
X

cj xn−j ,

j=1

with xm := 0 for m ≤ 0.
Now consider the water-filling maximization (20). If ε = 0, then K = {0}, Ψℓ (0, σ) = 0,
and (21) is immediate since Qn vn = vn gives ∥Qn ψ∥2 ≥ x2n for all n. Assume henceforth that
P
P
ε > 0. Because ℓ−1
σj2 ≥ ε2 > 0, every maximizer c⋆ ∈ K of the linear objective j cj lies on the
j=1
P
Euclidean sphere j (c⋆j )2 = ε2 (otherwise some coordinate satisfies c⋆j < σj and could be strictly
increased within K). Moreover, c⋆ is unique: if two distinct points c(1) , c(2) ∈ K both attained
Ψℓ (ε, σ), their midpoint c̄ := 12 (c(1) + c(2) ) ∈ K would achieve the same objective value while
satisfying ∥c̄∥22 < ε2 by strict convexity of the squared Euclidean norm, contradicting that every
maximizer lies on the sphere. By KKT optimality, c⋆ has the water-filling form c⋆j = min(σj , µ)
P
P
for a water level µ > 0 (which is unique whenever j σj2 > ε2 , while for j σj2 = ε2 we have
c⋆j = σj for all j and any µ ≥ maxj σj satisfies c⋆j = min(σj , µ)). Omit without loss of generality
any coordinates with σj = 0 (which force cj = c⋆j = 0), and partition the remaining indices into
S := {j : σj ≤ µ} (saturated, c⋆j = σj ) and U := {j : σj > µ} (unsaturated, c⋆j = µ). For every
c ∈ K,
ℓ−1 2
X
cj

ℓ−1
X
1X
1 X 2
c2j
c
=
c2j +
=
+
j
⋆
c
σ
µ
µ
j
j=1 j
j=1
j∈S
j∈S
j∈U

X c2j

ε2 X 2
≤
+
σ
µ j∈S j

1
1
−
σj
µ

!

=

σj +

X

1
1
−
σj
µ

ε2 −

!

2
j∈S σj

P

µ

j∈S

=

X

σj + |U |µ =

ℓ−1
X

c⋆j = Ψℓ (ε, σ),

j=1

j∈S

(31)
where we used σ1j − µ1 ≥ 0 for j ∈ S, cj ≤ σj , j c2j ≤ ε2 , and j∈S σj2 + |U |µ2 = j (c⋆j )2 = ε2 .
Applying Cauchy–Schwarz with the fixed weights wj := c⋆j > 0 (independent of n) and
invoking (31), we obtain for every n and every c ∈ K:
P

P



ℓ−1
X



2



cj xn−j  ≤ 

j=1

ℓ−1 2
X
cj



c⋆
j=1 j



ℓ−1
X



c⋆j x2n−j  ≤ Ψℓ (ε, σ)

j=1

P

ℓ−1
X

c⋆j x2n−j .

j=1

Taking the maximum over c ∈ K and summing over n = 1, . . . , L gives
L
X

bn (x)2 ≤ Ψℓ (ε, σ)

n=1

ℓ−1
X
j=1

c⋆j



L
X

x2n−j ≤ Ψℓ (ε, σ) 

n=1

ℓ−1
X



c⋆j  ∥x∥22 = Ψℓ (ε, σ)2 ∥x∥22 .

j=1

Applying Lemma 2.2 at each n with a uniform α ≥ 0 yields
L p
X

2

1 − ε2 xn − bn (x) + ≥

n=1

L
X
α
(1 − ε2 )∥x∥22 − α
bn (x)2
1+α
n=1


≥

α
(1 − ε2 ) − αΨℓ (ε, σ)2 ∥x∥22 .
1+α


17

(32)


Maximizing over α ≥ 0 by Lemma 2.2 establishes (21).
For sharpness, let Qn = |un ⟩⟨un | on CL with un = en for √
1 ≤ n < ℓ (so ∥(I − Qn )En ∥ = 0 ≤ ε
P
⋆
and ∥Qn En−j ∥ = 0 ≤ σj at the left boundary) and un = 1 − ε2 en − ℓ−1
j=1 cj en−j for n ≥ ℓ.
Pℓ−1 ⋆ 2
Because j=1 (cj ) = ε2 , we have ∥un ∥ = 1 without ancillas, ∥(I − Qn )En ∥ = ε, ∥Qn En−j ∥ =
c⋆j ≤ σj , and [Qn , Qm ] = 0 for |n − m| ≥ ℓ.
• If Ψℓ (ε, σ) ≤
⟨x,

√

1 − ε2 , evaluating on the sinusoidal test state xn =

q

2
πn
L+1 sin( L+1 ) yields

⋆
−1
n=1 Qn x⟩ = Φℓ (ε, σ) + O(L ).

PL

√
√
P
⋆ −j on [1, ∞).
• If Ψℓ (ε, σ) > 1 − ε2 (so Φ⋆ℓ (ε, σ) = 0), consider p(r) := 1 − ε2 − ℓ−1
j=1 cj r
√
P
Since c⋆j ≥ 0 with
c⋆j = Ψℓ > 1 − ε2 > 0, p is strictly increasing with p(1) < 0 and
√
limr→∞ p(r) = 1 − ε2 > 0, so there exists a unique root r⋆ > 1 satisfying p(r⋆ ) = 0. Taking
P
2m )1/2 , we have ⟨u , x⟩ = 0 identically
the normalized exponential test state xn = r⋆n /( L
n
m=1 r⋆ P
2 = (r 2ℓ−2 − 1)/(r 2L − 1) =
for all n ≥ ℓ, while the ℓ − 1 boundary terms contribute ℓ−1
x
⋆
⋆
n=1 n
O(r⋆−2L ) → 0.
Thus Φ⋆ℓ (ε, σ) is sharp in every regime.
√
P
Part (c). By Cauchy–Schwarz, ℓ−1
cj ≤ ε ℓ − 1 with equality if and only if c1 = · · · =
j=1
√
√
p
P
cℓ−1 = ε/ ℓ − 1. At ε = 1/ ℓ, whenever minj σj < 1/ ℓ(ℓ − 1) and j σj2 > 1/ℓ, the equal√
p
p
coordinate vector is infeasible for
K,
forcing
Ψ
(1/
ℓ,
σ)
<
(ℓ
−
1)/ℓ
=
1 − 1/ℓ. Because
ℓ
√
P 2
2
2
both j σj > ε and Ψℓ (ε, σ) < 1 − ε are open conditions in ε (by continuity of ε 7→ Ψℓ (ε, σ)),
√
√
both persist on
a
right
neighborhood
of
1/
ℓ,
yielding
ε
(σ)
>
1/
ℓ strictly. As maxj≥2 σj → 0
c
√
√
with σ1 ≥ 1/ 2 we have Ψℓ (ε, σ) → ε, pushing εc (σ) → 1/ 2. For ℓ = 3, ε = 3/5, σ1 = 3/5,
2 = 27/25 > 1, both ΦNac (3/5) and Φ⋆ (3/5) vanish; meanwhile
σ2 = 21/125: since 3(3/5)
3
3
p
2 − (21/125)2 = c⋆ < σ , giving Ψ = (72 + 21)/125 = 93/125 <
σ2 = 21/125 < 72/125
=
(3/5)
1
3
1
√
100/125 = 4/5 = 1 − ε2 and Φ⋆3 = (7/125)2 = 49/15625 > 0.

6

Benchmark Quantum Spin Chains: PVBS, 1D AKLT, and
Warzel–Young

√
√
√
Proof of Theorem 1.5. √
Part (a). For ε ∈ (0, 1/ 2), we have 0 < 1 − ε2 < 1, so 1 − 2ε 1 − ε2 >
1 − 2ε.
Φ⋆2 (ε) = ( 1 − ε2 − ε)2 > 0, we also have Φ⋆2 (ε) √
> (1 − 2ε)+ . Strict dominance
over
√
√ Since
2
2 + ε)2 = 1 + 2ε 1 − ε2 < 2).
(1 − 2 ε) is the ℓ = 2 case of Theorem 1.1(c) (equivalently,
(
1
−
ε
√
√
2 − (1 − 2ε) = 2ε(ε − ( 2 − 1)), which is
Comparing the two classical
bounds
directly,
(1
−
2
ε)
√
√
√
strictly negative on (0, 2 − 1) and strictly positive on ( 2 − 1, 1/ 2).
Part (b). In the 1D spin-1/2 PVBS model on (C2 )⊗L [6, 5], the nearest-neighbor interaction
hk,k+1 = |ϕk,k+1 ⟩⟨ϕk,k+1 | + |11⟩⟨11| with ϕk,k+1 = (1 + λ2 )−1/2 (λ|10⟩ − |01⟩) (λ ∈ (0, 1]) conserves
P
2 ⊗L = LL
total particle number N = L
k=1 |1⟩⟨1|k , decomposing (C )
N =0 VN . We first give a
self-contained proof (recovering [6, Theorem 3.1] directly) that every N -particle sector VN =
span{|x1 , . . . , xN ⟩ : 1 ≤ x1 < · · · < xN ≤ L} is unitarily equivalent to free spinless fermions.
P
(1)
(1)
(1)
L
Let h(1) = L−1
k=1 |ϕk,k+1 ⟩⟨ϕk,k+1 | on C denote the one-particle restriction, where |ϕk,k+1 ⟩ =
V
(1 + λ2 )−1/2 (λek − ek+1 ), and define the Jordan–Wigner ordering isometry UN : VN → N CL
by UN |x1 , . . . , xN ⟩ := ex1 ∧ · · · ∧ exN . On each bond (k, k + 1), compare hk,k+1 |VN with the
(1)
(1)
second-quantized operator dΓ(|ϕk,k+1 ⟩⟨ϕk,k+1 |)|VN CL across the four local occupation patterns of
{k, k + 1}:

• on (0, 0), both operators vanish;
• on (1, 0) and (0, 1), hopping a single particle between adjacent sites k and k + 1 crosses no
other occupied site
 (hence
 produces no fermionic sign), so both operators share the exact 2 × 2
2 −λ
2
−1
λ
block (1 + λ )
;
−λ 1
18


• on (1, 1), the PVBS penalty |11⟩⟨11| acts as +1, while on N CL hopping vanishes by Pauli
(1)
(1)
λ2
1
exclusion (ek ∧ek = ek+1 ∧ek+1 = 0) and the diagonal equals hk,k +hk+1,k+1 = 1+λ
2 + 1+λ2 = 1.
V

∗ = dΓ(h(1) )|V
Summing over k = 1, . . . , L − 1 establishes UN (HL |VN )UN
N L identically for every
C
0 ≤ N ≤ L. Letting 0 = µ0 < µ1 < · · · < µL−1 denote the eigenvalues of the irreducible
Jacobi matrix h(1) (with unique ground state |ΩL ⟩ at µ0 = 0), the eigenvalues of HL |VN are
µi1 + · · · + µiN (0 ≤ i1 < · · · < iN ≤ L − 1). Thus N = 0 has sole eigenvalue 0, N = 1 has ground
state µ0 = 0 and spectral gap µ1 = γ (1) (L), and every N ≥ 2 sector has minimum eigenvalue
µ0 + µ1 + · · · + µN −1 ≥ µ1 = γ (1) (L). Hence the full-space spectral gap of HL on (C2 )⊗L equals
γ (1) (L) for every L ≥ 2.
−1/2 Pn
k−1 |k⟩ with
In the one-particle sector, the ground state on [1, n] is |Ωn ⟩ = Zn
k=1 λ
Pn
2(k−1)
Zn = k=1 λ
. Thus Gn = Proj span{|Ωn ⟩, |n + 1⟩, . . . , |L⟩}, and En = Gn−1 − Gn =
−1/2
1/2
|en ⟩⟨en | has rank one with |en ⟩ = Zn (λn−1 |Ωn−1 ⟩ − Zn−1 |n⟩). Direct evaluation against
Qn = |ϕn−1,n ⟩⟨ϕn−1,n | gives

1 − ε2n = |⟨ϕn−1,n |en ⟩|2 =

1
Zn
n→∞
−−−→
,
2
(1 + λ )Zn−1
1 + λ2

since Zn → (1 − λ2 )−1 √
for λ ∈ (0, 1) and Zn = n ⇒ Zn /Zn−1 → 1 at the gapless critical point
λ = 1. Hence ε(λ) = λ/ 1 + λ2 , and Φ⋆2 (ε(λ)) = (1 − λ)2 /(1 + λ2 ) coincides identically with the
exact thermodynamic spectral gap mink∈[−π,π] (1 + λ2 )−1 |λ − eik |2 = (1 − λ)2 /(1 + λ2 ) of the full
PVBS spin chain across the entire gapped phase λ ∈ (0, 1) and at the critical point λ = 1.
Part (c). The spin-1 AKLT ground space on a chain of length n is spanned by the four
P
MPS vectors |ψ(M )⟩n = s1 ,...,sn Tr(M As1 · · · Asn )|s1 · · · sn ⟩ (M ∈ M2 (C)), with matrices A+ =
p
p
p
P
2/3 E01 , A0 = 1/3(−E00 + E11 ), A− = − 2/3 E10 . The transfer map E(X) = s As XA∗s
has eigenvalues 1 (on I2 ) and −1/3 (triply degenerate on Pauli matrices X, Y, Z), so setting
t := (−1/3)s gives E s (X) = 1−t
the inner product in
2 Tr(X)I2 + tX for all X ∈ M2 (C). Evaluating
√
the orthonormal Hilbert–Schmidt basis {B0 , B1 , B2 , B3 } = {I2 , X, Y, Z}/ 2 immediately yields
⟨ψ(Ba )|ψ(Bb )⟩s =

1−t
1−t
Tr(Ba∗ Bb ) + t Tr(Ba ) Tr(Bb ) =
δab + 2t δa0 δb0 ,
2
2

so the 4 × 4 Gram matrix of length s (and analogously length 2s, with t 7→ t2 ) is diagonal with
entries
g0 :=

1 + 3t
,
2

g1 :=

1−t
2

(mult. 3),

G0 :=

1 + 3t2
,
2

G1 :=

1 − t2
2

(mult. 3),

where Ga are the length-2s Gram weights. (For s = 1, t = −1/3 gives g0 = 0, so the singlesite singlet vector vanishes and dim P1 = 3, while for s ≥ 2 all ga , Ga > 0 and dim Ps = 4.)
Because the AKLT Hamiltonian is frustration-free, ker H[1,2s] ⊂ ker H[1,s] ⊗ ker H[s+1,2s] . Although
dim ran(G2 ) = dim(PLM ⊗ HR ) = 4 · 3s , since ran(g3 ) = HL ⊗ PM R ⊂ HL ⊗ PM ⊗ PR , any vector
in ran(G2 ) ⊖ (PLM ⊗ PR ) is annihilated by g3 . Hence the nonzero spectrum of G2 g3 G2 coincides
with the eigenvalues of K ∗ K on PLM ⊗ PR (dimension 16 for s ≥ 2, dimension 12 for s = 1), where
K : PLM ⊗ PR → PL ⊗ PM R has matrix entries in the orthonormal Pauli-MPS bases {eLM
⊗ eR
c
d}
L
M
R
and {ea ⊗ ef } given by
K(a,f ),(c,d) =

s

ga c
K
Gf (a,f ),(c,d)

r

gd
,
Gc

c
K
(a,f ),(c,d) :=

3
X

Cf,b,d Cc,a,b gb ,

b=0

√
√
√
√
with Cc,a,b = Tr(Bc∗ Ba Bb ) ( 2 C0,a,b = δab , 2 Cc,0,b = δcb , 2 Cc,a,0 = δca , and 2 Cc,a,b = iϵabc
for a, b, c ∈ {1, 2, 3}). Since K commutes with the diagonal SU(2) action, under the Clebsch–
c col splits into three
Gordan decomposition (0 ⊕ 1) ⊗ (0 ⊕ 1) = 0⊕2 ⊕ 1⊕3 ⊕ 2⊕1 , K = Wrow KW
explicit blocks (for s ≥ 2):
19


22
c
(i) Spin-2 quintuplet (5 × 1, representative e11√−e
): Evaluating K
(a,f ),(c,d) =
2

P3

b=0 Cf,b,d Cc,a,b gb

1
1+3t
c
directly from the Pauli structure constants yields K
(1,1),(1,1) = 2 g0 = 4 (from b = 0 alone)
√
√
1
1−t
c
and K
(1,1),(2,2) = 2 g1 = 4 (from b = 3 alone, since C1,3,2 C2,1,3 = (i/ 2)(−i/ 2) = 1/2).
(2)

(2)

c(2) = K
c
c
Subtracting gives K
(1,1),(1,1) − K(1,1),(2,2) = t. With weights Wrow = Wcol =
t2
t
and hence λq (t) = (1+t)
(1 + t)−1/2 , we obtain K (2) = 1+t
2 (multiplicity 5).

g1 /G1 =

p

c
(ii) Spin-0 singlet (1 × 2, orthonormal basis {e00 , e11 +e√223+e33 }): Evaluating K
(a,f ),(c,d) from Cc,a,b
directly gives
!
√

r
r
1
g0
g1
3(1
−
t)
1
+
3t
(0)
(0)
(0)
c
√
K =
,
.
,
Wrow
= Wcol = diag
3(1 − t)
3+t
4
G0
G1
c(0) = 1 (1 + 3t)(3 + t) − 3(1 − t)2 = t, so the real symmetric 2 × 2 matrix K (0) has
Hence det K
16
t(1+3t)
det K (0) = Gg00 gG11 t = (1+t)(1+3t
2 ) . Because G3 supplies one unit eigenvector in the spin-0 sector,


2

2

t (1+3t)
the remaining eigenvalue of K (0) equals det K (0) , giving λs (t) = (det K (0) )2 = (1+t)
2 (1+3t2 )2 .

(iii) Spin-1 triplet (3 × 3 repeated 3 times; m = 0 orthonormal basis {e03 , e30 , √i2 (e12 − e21 )}):
Direct evaluation from Cc,a,b yields


√
2(1 − t)
1 + 3t
1−t
√

c(1) = 1 
K
2(1 − t) ,
 1−t
√1 + 3t
4 √
2(1 − t)
2(1 − t) 2(1 + t)
(1)

(1)

with Wrow = diag( g0 /G1 , g1 /G0 , g1 /G1 ) and Wcol = diag( g1 /G0 , g0 /G1 , g1 /G1 ).
√
c(1) has eigenvectors (1, −1, 0)⊤ (eigenvalue t), (1, 1, − 2)⊤ (eigenvalue t), and
Notice that K
√
(1)
(1)
c(1) = t2 identically. Multiplying by det(Wrow
(1, 1, 2)⊤ (eigenvalue 1), so det K
Wcol ) =
p

p

p

p

p

p

g0 g12
= (1+t)1+3t
2 (1+3t2 ) yields
G0 G21

det (K (1) )∗ K (1) = (det K (1) )2 =


t4 (1 + 3t)2
.
(1 + t)4 (1 + 3t2 )2

1
1−t
Meanwhile, using Gg11 = 1+t
, Gg01 = 1+3t
, and Gg10 = 1+3t
2 , every factor of (1 − t) cancels
1−t2
(1)

(1)

(1)

2
c )2 (W
identically when summing the nine squared entries (Wrow,i )2 (K
ij
col,j ) in pairs ((1, 1) +
(2, 2), (1, 2), (2, 1), (1, 3) + (3, 2), (2, 3) + (3, 1), (3, 3)):

(1 + 3t)3 + 2(1 − t)3 (1 + 3t)2 + 4(1 + 3t)(1 − t)
(1 − t)4
1
+
+
+
2
2
2
2
8(1 + t)(1 + 3t )
16(1 + t)
16(1 + 3t )
4
2
t τ̄ (t)
=1+
,
τ̄ (t) := t4 + 16t3 + 7t2 + 6t + 2.
(1 + t)2 (1 + 3t2 )2

∥K (1) ∥2F =

Factoring out the unit eigenvalue coming from G3 (multiplicity 3 across the three m ∈ {−1, 0, 1}
copies, completing the 4-dimensional kernel G3 ), the two nontrivial eigenvalues of (K (1) )∗ K (1)
t2
are λ1,± (t) = (1+t)2 (1+3t
2 )2 y± (t), where y± (t) are the roots of
Ptrip (y) := y 2 − τ̄ (t) y + (1 + 3t)2 (1 + 3t2 )2 = 0.
For the degenerate case s = 1 (t = −1/3, g0 = 0), the basis vectors carrying g0 (e00 in spin-0, e03
in row spin-1, and e30 in column spin-1) drop out: spin-2 still gives K (2) = (−1/3)/(2/3) = −1/2
(λq = 1/4); spin-0 reduces to the 1 × 1 entry (3 + t)/(4(1 + t)) = 1 (solely in G3 ); and spin-1
reduces to the 2 × 2 subblock on rows {e30 , √i2 (e12 − e21 )} and columns {e03 , √i2 (e12 − e21 )} with
20


squared Frobenius norm 37/36 and squared determinant 1/36, hence eigenvalues 1 (in G3 ) and
(2)
1/36 < 1/4. Thus εAKLT (1) = 1/2 = 1/(31 − 1).
For all s ≥ 2, comparing the scaled quintuplet value yq := (1 + 3t2 )2 and singlet value
ys := (1 + 3t)2 against Ptrip yields the exact polynomial factorizations (machine-checked over Z[t]
in Benchmarks.lean):
2yq − τ̄ (t) = t(t − 1)(17t2 + t + 6),

Ptrip (yq ) = 8t2 (t − 1)2 (1 + 3t2 )2 ,

2ys − τ̄ (t) = t(1 − t)(t2 + 17t + 6),

Ptrip (ys ) = 8t2 (t − 1)2 (1 + 3t)2 .

For odd s ≥ 3 (t = −3−s ∈ (−1/3, 0)), we have 2yq − τ̄ (t) > 0 and Ptrip (yq ) > 0, so both roots
satisfy y± (t) < yq ; moreover, 1+3t < 1+3t2 implies ys < yq . Hence maxλ<1 λ = λq (t) = 1/(3s −1)2 .
For even s ≥ 2 (t = 3−s ∈ (0, 1/9]), 2ys − τ̄ (t) > 0 and Ptrip (ys ) > 0, so y± (t) < ys ; and 3t > 3t2
implies ys > yq . Hence maxλ<1 λ = λs (t), proving (23) for every s ≥ 1.
Part (d). Fix any finite volume L = 2N + k ≥ 7 (N ≥ 3, k ∈ {1, 2}) in the Warzel–Young
P
setup [23, Section 3.1, Theorem 3.1], where Hn = nj=2 hj (2 ≤ n ≤ N ) satisfies H[1,L] ≤ HN ≤
3H[1,L] , Gn is the orthogonal projection onto ker Hn , gn is the orthogonal projection onto ker hn ,
∞
and all operators block-diagonalize on the invariant subspace C[1,L]
(denoted by superscript ∞).
∞
∞
∞
∞
∞
∞ = G∞ . Define
In their indexing, E1 = I − G2 , Em = Gm − Gm+1 (2 ≤ m ≤ N − 1), and EN
N
∞ ∩ (ker H ∞ )⊥ by
the relabeled sequence of length N − 1 on H := C[1,L]
N
e 0 := I,
G

e m := G∞ ,
G
m+1

em := E ∞ = G
e m−1 − G
em,
E
m

∞
gem := gm+1
,

e m := I − gem
Q

for 1 ≤ m ≤ N − 1. We verify every hypothesis (H1)–(H3) of Theorem 1.1(c) with ℓ = 3 on H:
∞
e
(i) Local coercivity and covering: By [23, Theorem 3.1(1)], h∞
m+1 ≥ 2κ(I − gm+1 ) = 2κQm for
P
P
N −1 e
N −1 ∞
∞
every 1 ≤ m ≤ N − 1, so HN = m=1 hm+1 ≥ 2κ m=1 Qm , with covering multiplicity d1 = 3
from HN ≤ 3H[1,L] .

(ii) Filtration and annihilation: Because Hm+1 = m+1
j=2 hj ≥ hm+1 ≥ 0 and Hr ≥ Hm+1 for all
e m = G∞ ≤
r ≥ m + 1, frustration-freeness gives ker Hr ⊆ ker Hm+1 ⊆ ker hm+1 , hence G
m+1
∞
e
e
e
e
e
er = 0 for all
gm+1 = gem . Therefore Qm Gm = 0, which yields both Qm GN −1 = 0 and Qm E
e
e1 = G∞ (I − G∞ ) = 0
e1 E
r > m. At m = 1, H2 = h2 implies ge1 = g2∞ = G∞
2 = G1 , so g
2
2
(ε1 = 0).
P

∞ , E ∞ ] ̸= 0 only if r ∈
(iii) Finite-range commutation (ℓ = 3): By [23, Theorem 3.1(2)], [gm+1
r
em, E
er ] = 0 for every r ≤ m − 3.
{m − 2, m − 1, m}, so [Q

(iv) Uniform finite-volume overlap: By [23, Theorem 3.1(3) and Section 3.2] (and the analysis
2
em ∥2 = ∥g ∞ E ∞ ∥2 ≤ f (|λ|2 /2) := sup
in [19, Appendix A]), ∥gem E
n≥4 fn (|λ| /2) for every 2 ≤
m+1 m
√
n
1−β
m ≤ N − 1 and every L ≥ 7, where for r := |λ|2 /2 and βn = β1+ 1−β n+1 (β± = (1 ± 1 + 4r)/2,
β = β− /β+ ∈ (−1, 0)), the squared-norm computation in [23, Section 3.2] gives
fn (r) = r βn βn−2

[1 − βn−1 (1 + r)]2 r βn−3 (1 − βn−1 )2
+
1 + 2r
1+r

!

,

satisfying f (|λ|2 /2) < 1/3 for all |λ| ≤ 7.4.
Applying
Theorem 1.1(c) with chain length N − 1, ℓ = 3, and uniform overlap bound ε =
p
2
f (|λ| /2) (covering
the non-uniform profile ε1 = 0, εm ≤ ε for m ≥ 2) immediately yields
p
∞ ≥ 2κ Φ⋆ ( f (|λ|2 /2)) (I − G∞ ), and dividing by d = 3 establishes the uniform finite-volume
HN
1
3
N
bound
q

q
2
q
2κ ⋆
2κ
∞
2
2
2
E1 (C[1,L] ) ≥
Φ
f (|λ| /2) =
1 − f (|λ| /2) − 2f (|λ| /2)
3 3
3
21


Table 2: Quantitative comparison on benchmark many-body models (Theorem 1.5): 1D spin-1
AKLT (top, ℓ = 2) and Warzel–Young [23] ν = 1/3 truncated Haldane pseudopotential (bottom, ℓ =
3, evaluated on the exact interval-certified finite-volume supremum f (|λ|2 /2) = supn≥4 fn (|λ|2 /2)).
(2)

1D Spin-1 AKLT Chain (Two-Block Overlap εAKLT (s), ℓ = 2)
s

Exact εAKLT (s)

(2)

FNW (1 − 2ε)

Nachtergaele [16]

Φ⋆2 (ε)

Gain over Nac.

1
2
3
4
5

1/2
9/70
1/26
567/44854
1/242

0 (fails)
0.74285714
0.92307692
0.97471797
0.99173554

0.08578644
0.66940631
0.89417292
0.96456541
0.98834644

0.13397460
0.74499136
0.92313384
0.97471999
0.99173561

1.5617×
1.1129×
1.0324×
1.0105×
1.0034×

Warzel–Young (2023) ν = 1/3 Truncated Pseudopotential (ℓ = 3, f = supn≥4 fn )
√
√
|λ|
n⋆
f (|λ|2 /2)
ΦNac
Φ⋆3 ( f )
Gain over WY23
3 ( f)
1.0
2.0
4.0
6.0
7.0
7.4

4
4
8
14
16
18

0.006944
0.071111
0.209039
0.288871
0.315142
0.323985

0.732158
0.289573
0.043303
0.004772
0.000766
0.000199

0.772062
0.344176
0.058938
0.006921
0.001133
0.000297

1.0545×
1.1886×
1.3611×
1.4503×
1.4796×
1.4895×

for every L ≥ 7p
and every λ ̸= 0 with f (|λ|2 /2) < 1/3, approaching the exact amplification factor
2κ
3/2 over 3 (1− 3f (|λ|2 /2))2 as f ↑ 1/3 by (8). Table 2 reports the exact 65-digit interval-certified
finite-volume supremum f (|λ|2 /2) = supn≥4 fn (|λ|2 /2) (together with its maximizing index n⋆ ,
certified against an explicit tail enclosure for all n ≥ 200 in verify/hp_certify.py), yielding a
rigorous finite-volume improvement of 1.4895× (+49.0%) at |λ| = 7.4.

7

Four-Layer Computational and Formal Verification

All algebraic identities, exact certificates, numerical enclosures, and Hilbert-space realizations in
this paper are independently verified across four layers in the companion MIT-licensed repository
https://github.com/lluiseriksson/exact-martingale-spectral-gap-lean4:
Layer 1: Exact Rational/Integer Verification (verify/verify_zero_float.py): pure Q/Z arithmetic (statically checked to contain no float literals, float/complex casts, or floating-point
library imports, and guarded against -O). It certifies Pythagorean strict dominance (Φ⋆2 >
2
max(ΦFNW , ΦNac
2 )), the exact polynomial identity det ML (z, r) = UL (z)−r UL−2 (z) and
critical identity UL − UL−2 = 2TL in Q[z, r] for 2 ≤ L ≤ 12, explicit rational Sion dual
and Collatz–Wielandt certificates for every row of Table 1, doubly-Pythagorean ℓ = 3
water-filling barrier-breaking witnesses, exact Q[i] 16 × 16 AKLT matrix verification
for 1 ≤ s ≤ 5, exact Frobenius-norm and determinant checks of the 3 × 3 spin-1 block
K (1) (t) on 10 rational points (uniquely fixing the degree-≤ 8 polynomials in Q[t]), and
the degenerate s = 1 2 × 2 block.
Layer 2: High-Precision Interval Arithmetic and Operator Tests (verify/hp_certify.py and
tests/test_martingale.py): pure 65-digit interval arithmetic (mpmath.iv, guarded
against -O) certifying all Chebyshev–Robin roots across all four finite-size regimes,
bipartite radical enclosures, water-filling gaps, and Table 2, paired with 41 pytest -W
error tests checking random Hilbert-space projections, topological sweeps on random
DAGs, directed trees, lifted acyclic bipartite chains, supercritical secular remainder
scaling and exponential sharpness, full tensor-product (C3 )⊗3s AKLT projections, and
22


exact Jordan–Wigner free-fermion unitary equivalence on the full (C2 )⊗L PVBS Hilbert
space.
Layer 3: Machine-Checked Algebraic and Certificate Cores in Lean 4.36.0 (lean/): pureInit Lean 4.36.0 library with no Mathlib, compiled with -DwarningAsError=true,
without sorry, native_decide, or Classical.choice. All 34 declared theorems
are audited by check_axioms.py via AuditAxioms.lean with axioms strictly in
{propext, Quot.sound}. To be explicit about formalization scope, the Lean library formalizes only the integer-valued algebraic identities, all-L Chebyshev–Robin recurrences
evaluated over Z, and decidable rational dual-certificate inequalities across four modules
(OrthogonalProjection, ChebyshevRobin, PerronSion, and Benchmarks), including
all-L induction for det ML (z, r) = UL (z) − r2 UL−2 (z), exact Young linearization, strict
FNW/Nachtergaele dominance, all four Table 1 rational dual certificates, the ℓ = 3
water-filling weight inequality, the PVBS saturation identity, and the exact AKLT
spin-1 triplet polynomial factorizations; no Hilbert-space operator theory is formalized
in Lean, as all operator-theoretic arguments are proved analytically in Sections 2–6 and
numerically tested in Layer 2.
Layer 4: Reproducible Manuscript and Continuous Integration: self-contained LaTeX source
paired with GitHub Actions continuous integration running all verification layers (executing Python without -O so every assertion runs live).

8

Discussion and Open Directions

Together with variational finite-size criteria and sharp detectability lemma constants, Theorems 1.1–
1.5 complete an exact variational picture for the quantum martingale method. Three natural open
questions emerge from this framework:
(1) Tensor-product realizability for ℓ ≥ 3 and √
bipartite graphs: While Theorem 1.5(b) shows
that Φ⋆2 (ε) is saturated across all ε ∈ [0, 1/ 2] by a local spin-1/2 Hamiltonian on (C2 )⊗L ,
it remains open whether every periodic graph optimum Γ⋆ (B; ε) and every Φ⋆ℓ (ε) (ℓ ≥ 3)
is saturated by a translation-invariant frustration-free Hamiltonian on a finite-dimensional
tensor-product spin lattice rather than solely by abstract commuting projections.
(2) Multi-step higher-dimensional finite-size edge modes: For ℓ ≥ 3 and non-tree DAGs, TheP
orem 1.1(b) eliminates (·)+ , yet the residual functional v (cv xv − εv ∥xN − (v) ∥2 )2 remains
genuinely nonlinear in x (though convex in pv = x2v ). Characterizing its exact finite-size
edge-mode bifurcation threshold εedge (L; ℓ) for ℓ ≥ 3 is an inviting spectral problem.
(3) Distance-resolved applications to 2D AKLT and fractional quantum Hall models: Theorem 1.4
shows √
that bounding the secondary excitation norms σn,j = ∥(I − gn )En−j ∥ (j ≥ 2) breaks
the 1/ ℓ barrier whenever the profile hypotheses of Theorem 1.4(c) hold. Computing explicit
decay estimates on σn,2 in the Warzel–Young ν = 1/3 truncated pseudopotential (ℓ = 3) or in
two-dimensional boundary-state factorizations [24] could extend rigorous gapped parameter
regimes beyond the single-parameter threshold f (|λ|2 /2) < 1/3.

Disclosure
This research was directed, formulated, and audited by Lluis Eriksson, with computational
exploration, Lean 4 formalization, and manuscript drafting assisted by Google Antigravity AI tools.
All mathematical proofs, exact rational/interval certificates, and Lean 4.36.0 kernel verifications
are publicly reproducible via the companion MIT repository.

23


References
[1] D. Aharonov, I. Arad, Z. Landau, and U. Vazirani, The detectability lemma and quantum gap
amplification, Proc. 41st Annual ACM Symposium on Theory of Computing (STOC 2009),
pp. 417–426, 2009.
[2] A. Anshu, I. Arad, and T. Vidick, Simple proof of the detectability lemma and spectral gap
amplification, Phys. Rev. B 93, 205142 (2016).
[3] A. Anshu, Improved local spectral gap thresholds for lattices of finite dimension, Phys. Rev. B
101, 165104 (2020).
[4] H. Abdul-Rahman, M. Lemm, A. Lucia, B. Nachtergaele, and A. Young, A class of twodimensional AKLT models with a gap, in Analytic Trends in Mathematical Physics, Contemp.
Math. 741, pp. 1–21, Amer. Math. Soc., 2020.
[5] S. Bachmann, E. Hamza, B. Nachtergaele, and A. Young, Product vacua and boundary state
models in d-dimensions, J. Stat. Phys. 160, 636–658 (2015).
[6] S. Bachmann and B. Nachtergaele, Product vacua with boundary states, Phys. Rev. B 86,
035149 (2012).
[7] M. Fannes, B. Nachtergaele, and R. F. Werner, Finitely correlated states on quantum spin
chains, Commun. Math. Phys. 144, 443–490 (1992).
[8] D. Gosset and E. Mozgunov, Local gap threshold for frustration-free spin systems, J. Math.
Phys. 57, 091901 (2016).
[9] P. R. Halmos, Two subspaces, Trans. Amer. Math. Soc. 144, 381–389 (1969).
[10] M. J. Kastoryano and A. Lucia, Divide and conquer method for proving gaps of frustration
free Hamiltonians, J. Stat. Mech. (2018) 033105.
[11] S. Knabe, Energy gaps and elementary excitations for certain VBS-quantum antiferromagnets,
J. Stat. Phys. 52, 627–638 (1988).
[12] D. Kulkarni, D. Schmidt, and S.-K. Tsui, Eigenvalues of tridiagonal pseudo-Toeplitz matrices,
Linear Algebra Appl. 297, 63–80 (1999).
[13] M. Lemm and A. Lucia, Critical finite-size gap scaling for frustration-free Hamiltonians,
arXiv:2407.01247 (2024).
[14] M. Lemm and E. Mozgunov, Spectral gaps of frustration-free spin systems with boundary, J.
Math. Phys. 60, 051901 (2019).
[15] S. L. Lu and H.-T. Yau, Spectral gap and logarithmic Sobolev inequality for Kawasaki and
Glauber dynamics, Commun. Math. Phys. 156, 399–433 (1993).
[16] B. Nachtergaele, The spectral gap for some spin chains with discrete symmetry breaking,
Commun. Math. Phys. 175, 565–606 (1996).
[17] S. Noschese, L. Pasquini, and L. Reichel, Tridiagonal Toeplitz matrices: properties and novel
applications, Numer. Linear Algebra Appl. 20, 302–326 (2013).
[18] B. Nachtergaele, R. Sims, and A. Young, Quasi-locality bounds for quantum lattice systems. I.
Lieb–Robinson bounds, quasi-local maps, and spectral flow automorphisms, J. Math. Phys. 60,
061101 (2019).

24


[19] B. Nachtergaele, S. Warzel, and A. Young, Spectral gaps and incompressibility in a ν = 1/3
fractional quantum Hall system, Commun. Math. Phys. 383, 1093–1149 (2021).
[20] M. Á. Rozmán, A. Molnár, and N. Schuch, Lower bounds on spectral gaps of parent Hamiltonians via tensor networks, arXiv:2607.19078 (2026).
[21] M. Sion, On general minimax theorems, Pacific J. Math. 8, 171–176 (1958).
[22] W. L. Spitzer and S. Starr, Improved bounds on the spectral gap above frustration free ground
states of quantum spin chains, Lett. Math. Phys. 63, 165–177 (2003).
[23] S. Warzel and A. Young, A bulk spectral gap in the presence of edge states for a truncated
pseudopotential, Ann. Henri Poincaré 24, 133–178 (2023).
[24] A. Young, Spectral gap of the hexagonal AKLT model via boundary-state factorization,
arXiv:2605.12184 (2026).
[25] W.-C. Yueh, Eigenvalues of several tridiagonal matrices, Appl. Math. E-Notes 5, 66–74
(2005).

25
