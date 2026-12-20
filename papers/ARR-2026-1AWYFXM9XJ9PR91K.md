# Killing-Cartan Classification of Character Sub-Gaussianity, Polyakov-Loop Deconfinement, Multicritical Sp(n) Exponents, and the Painleve II SO(N) Scaling Law

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1AWYFXM9XJ9PR91K/](https://airr.science/papers/ARR-2026-1AWYFXM9XJ9PR91K/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1AWYFXM9XJ9PR91K/ARR-2026-1AWYFXM9XJ9PR91K-v1.pdf](https://airr.science/papers/ARR-2026-1AWYFXM9XJ9PR91K/ARR-2026-1AWYFXM9XJ9PR91K-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1AWYFXM9XJ9PR91K` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Representation theory, Statistical mechanics
- **Keywords:** Polyakov-loop lattice gauge theory, strict sub-Gaussianity, Killing-Cartan classification, Larsen's alternative, Painleve II, Tracy-Widom distribution, Ferrari-Spohn determinant, multicritical exponents, reflection positivity, Biskup-Chayes coexistence, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.76/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261awyfxm9xj9pr91k.v1](https://n2t.net/ark:/77985/a1arr20261awyfxm9xj9pr91k.v1)

## How to Cite

> Lluis Eriksson (2026). Killing-Cartan Classification of Character Sub-Gaussianity, Polyakov-Loop Deconfinement, Multicritical Sp(n) Exponents, and the Painleve II SO(N) Scaling Law. AIRR.SCIENCE, ARR-2026-1AWYFXM9XJ9PR91K (v1). https://airr.science/papers/ARR-2026-1AWYFXM9XJ9PR91K/

```bibtex
@article{arr_2026_1awyfxm9xj9pr91k,
  author  = {Lluis Eriksson},
  title   = {{Killing-Cartan Classification of Character Sub-Gaussianity, Polyakov-Loop Deconfinement, Multicritical Sp(n) Exponents, and the Painleve II SO(N) Scaling Law}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1AWYFXM9XJ9PR91K (v1)},
  url     = {https://airr.science/papers/ARR-2026-1AWYFXM9XJ9PR91K/},
}
```

## Abstract

We classify strict sub-Gaussianity for irreducible characters of compact connected simple Lie groups and establish its exact correspondence with the phase-transition and dynamical-mixing landscape of effective Polyakov-loop lattice gauge theories across all Lie types A_n, B_n, C_n, D_n, G_2, F_4, E_6, E_7, E_8. For any compact Lie group G and non-trivial irreducible unitary representation V with character chi_V(g) = tr_V(g), variance sigma_{G,V}^2 = Var(Re chi_V), and cumulant generating function Lambda_{G,V}(h) = log int_G exp(h Re chi_V(g)) dg, we define the Gaussian-excess ratio R(G,V) = sup_{h != 0} 2 Lambda_{G,V}(h)/(sigma_{G,V}^2 h^2) >= 1. Our five main theorems prove: (1) Killing-Cartan Sub-Gaussianity Classification: among all compact connected simple Lie groups G (simply connected or not) and all non-trivial irreps V, chi_V is strictly sub-Gaussian (R(G,V) = 1) if and only if (G,V) is isomorphic to (Sp(n), 2n) (n >= 1). Strict sub-Gaussianity for (Sp(n), 2n) and the non-simple companions (U(N), N) and (O(N), N) follows term-by-term from Schur-Weyl and Robinson-Schensted-Knuth (RSK) partition positivity, with exact leading non-Gaussian cumulants kappa_{2n+2}(Sp(n)) = -1, kappa_{2n+4}(Sp(n)) = 2n+3, kappa_{2N+2}(O(N)) = -C_{N+1}, and kappa_{2N+2}(U(N)) = -2^{-(2N+2)} C(2N+2, N+1). Every other simple pair falls into an exhaustive three-tier obstruction hierarchy (Tier I cubic invariants, Tier II quartic tensor-square multiplicity floors via Larsen-type Lie-algebra rigidity, and Tier III determinant anomalies for SU(N) with N >= 4 and SO(N) with N >= 5), with a uniform spectral-isolation gap R(G,V) >= 2 log(5/3) > 1.02165 (real/pseudoreal) and R(G,V) >= 4 log(83/64) > 1.03982 (complex) across all Tier I and Tier II pairs. (2) Mean-Field Deconfinement, Multicritical Exponents, and Mixing Collapse: in the Curie-Weiss Polyakov-loop model, (Sp(n), 2n), (U(N), N), and (O(N), N) undergo continuous transitions at kappa_c = 1 with f_MF(1+eps) ~ c eps^{1+1/r}, exact exponents beta = 1/(2r), delta = 2r+1, gamma = 1, alpha_+ = 1 - 1/r, and at least polynomial critical slowing down lambda_1(M;1) <= C_r M^{-r/(r+1)}, whereas every other simple (G,V) undergoes a strictly first-order transition at kappa_c(G,V) = R(G,V)^{-1} < 1 with unconditional exponential Glauber and Langevin mixing collapse lambda_1(M;kappa_c) <= C M^{2D} exp(-M Delta Phi(G,V)). (3) Exact Large-N Painleve II / Ferrari-Spohn Law for SO(N): combining parity identities for SO(N) with Baik-Rains Tracy-Widom asymptotics, an elementary first-column RSK tail bound for both even and odd N, and a Miura-transform uniqueness proof yields lim_{N->inf} N^2(1 - kappa_c(SO(N), N)) = 8 C_TW (numerically 3.2986933626...) and a non-vanishing coexistence barrier lim_{N->inf} Delta Phi(SO(N), N) = C_TW (numerically 0.4123366703..., interval-certified C_TW >= 0.409785), where C_TW = max_s log det(I + A_s) is attained uniquely at s* (numerically -1.8729287041...). (4) Non-Perturbative Z^d Lattice Deconfinement: a positive-spectrum Hubbard-Stratonovich upper bound and Frohlich-Simon-Spencer reflection-positivity infrared bound establish two-sided high-d asymptotics around R(G,V)^{-1}, unconditional 3D spontaneous Z_2 center-symmetry breaking strictly below kappa_sp = 1 for SO(2n) at n = 2, 3, 4 (50-digit outward-rounded interval bounds kappa_c^{SSB} <= 0.978003, 0.989932, 0.994234) and all sufficiently large n (via a rigorous interval-certified Rayleigh-trace lower bound 2 C_TW >= 0.819571 > 0.720511 >= theta_3), macroscopic Polyakov-loop bounds for centerless groups, and high-dimensional first-order coexistence via Biskup-Chayes theory. (5) 1D Transfer-Operator Spectral Dichotomy: exact Mehler trace comparison and L=1 parity/phase degeneracy versus strict L >= 2 excess (equal at L=2 to 2 kappa^N/N! for SU(N) and 2^{2n+1} kappa^{2n+1}/(2n+1)! for SO(2n+1)). Verified across four layers in a public MIT repository including 20 zero-float certificates (AST=(0,0,0)), 50-digit outward-rounded mpmath.iv enclosures, 11/11 pytest -W error tests, and a 34-theorem pure-Init Lean 4.36.0 discrete arithmetic skeleton.

## Full Text

AIRR.SCIENCE · ARR-2026-1AWYFXM9XJ9PR91K v1 [Mathematical physics] 13 Dec 2026

Killing–Cartan Classification of Character
Sub-Gaussianity, Polyakov-Loop Deconfinement,
Multicritical Sp(n) Exponents, and the Painlevé II
SO(N ) Scaling Law
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 13, 2026
Abstract
We classify strict sub-Gaussianity for irreducible characters of compact connected simple
Lie groups and establish its exact correspondence with the phase-transition and dynamicalmixing landscape of effective Polyakov-loop lattice gauge theories across all Lie types
An , Bn , Cn , Dn , G2 , F4 , E6 , E7 , E8 . For any compact Lie group G and non-trivial irreducible
2
unitary representation V with character χV (g) = trV (g), variance σG,V
:= VarµG (Re χV ),
R h Re χ (g)
V
and cumulant generating function ΛG,V (h) := log G e
dg, we define the Gaussian2
excess ratio R(G, V ) := suph̸=0 2ΛG,V (h)/(σG,V
h2 ) ≥ 1. Our five main theorems prove:
(1) Killing–Cartan Sub-Gaussianity Classification: among all compact connected simple Lie groups G (simply connected or not) and all non-trivial irreps V , χV is strictly
sub-Gaussian (R(G, V ) = 1) if and only if (G, V ) ∼
= (Sp(n), 2n) (n ≥ 1). Strict subGaussianity for (Sp(n), 2n) and the non-simple companions (U(N ), N) and (O(N ), N) follows
term-by-term from Schur–Weyl and Robinson–Schensted–Knuth (RSK) partition positivity (Rains; Baik–Rains), with exact leading non-Gaussian cumulants κ2n+2 (Sp(n)) = −1,

+2
κ2n+4 (Sp(n)) = 2n + 3, κ2N +2 (O(N )) = −CN +1 , and κ2N +2 (U(N )) = −2−(2N +2) 2N
N +1 .
Every other simple pair (G, V ) falls into an exhaustive three-tier obstruction hierarchy (Tier I
cubic invariants, Tier II quartic tensor-square multiplicity floors via Larsen-type Lie-algebra
rigidity, and Tier III determinant anomalies for SU(N ) with N ≥ 4 and SO(N ) with N ≥ 5),
with a uniform spectral-isolation gap R(G, V ) ≥ 2 log(5/3) > 1.02165 (real/pseudoreal) and
R(G, V ) ≥ 4 log(83/64) > 1.03982 (complex) across all Tier I and Tier II pairs. (2) MeanField Deconfinement, Multicritical Exponents, and Mixing Collapse: in the Curie–Weiss
Polyakov-loop model, (Sp(n), 2n), (U(N ), N), and (O(N ), N) undergo continuous transitions
at κc = 1 with fMF (1 + ε) ∼ c ε1+1/r , exact exponents β = 1/(2r), δ = 2r + 1, γ = 1,
α+ = 1 − 1/r, and at least polynomial critical slowing down λ1 (M ; 1) ≤ Cr M −r/(r+1) ,
whereas every other simple (G, V ) undergoes a strictly first-order transition at κc (G, V ) =
R(G, V )−1 < 1 with unconditional exponential Glauber and Langevin mixing collapse
λ1 (M ; κc ) ≤ CM c e−M ∆Φ(G,V ) . (3) Exact Large-N Painlevé II / Ferrari–Spohn Law for
SO(N ): combining the parity identities for SO(N ) with Baik–Rains Tracy–Widom asymptotics, an elementary first-column RSK tail bound for both even and odd N , and a Miuratransform uniqueness proof yields limN →∞ N 2 (1 − κc (SO(N ), N)) = 8CTW (numerically
3.2986933626 . . .) and a non-vanishing coexistence barrier limN →∞ ∆Φ(SO(N ), N) = CTW
(numerically 0.4123366703 . . ., with interval-certified lower bound CTW ≥ 0.409785), where
CTW = maxs∈R log det(I + As ) is attained uniquely at s∗ (numerically −1.8729287041 . . .).
(4) Non-Perturbative Zd Lattice Deconfinement: a self-contained positive-spectrum Hubbard–
Stratonovich upper bound and Fröhlich–Simon–Spencer reflection-positivity infrared bound establish two-sided high-dimensional asymptotics around R(G, V )−1 , unconditional 3D spontaneous Z2 center-symmetry breaking strictly below κsp = 1 for SO(2n) at n = 2, 3, 4 (outwardrounded interval bounds κSSB
≤ 0.978003, 0.989932, 0.994234) and all sufficiently large n (via
c

1


a rigorous interval-certified Rayleigh-trace lower bound 2CTW ≥ 0.819571 > 0.720511 ≥ ϑ3 ),
macroscopic Polyakov-loop bounds for centerless groups, and high-dimensional first-order
coexistence via Biskup–Chayes theory. (5) 1D Transfer-Operator Spectral Dichotomy: exact
Mehler trace comparison and an L = 1 parity/phase degeneracy versus strict L ≥ 2 excess
(equal at L = 2 to 2κN /N ! for SU(N ) and 22n+1 κ2n+1 /(2n + 1)! for SO(2n + 1)). Algebraic,
combinatorial, Cartan-matrix, and rational-gap certificates are verified across four layers in a
public MIT repository, including 20 zero-float certificates (AST=(0,0,0)), 50-digit outwardrounded mpmath.iv enclosures, and a 34-theorem pure-Init Lean 4.36.0 discrete arithmetic
skeleton.1

Contents
1 Introduction and Main Results
1.1 Summary of Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3

2 Killing–Cartan Classification of Strict Sub-Gaussianity
2.1 Exact RSK Partition Positivity for U(N ), O(N ), and Sp(n) . . . . . . . . . . . .
2.2 Lie-Theoretic Tensor-Square Rigidity and Three-Tier Obstruction Hierarchy . . .

8
8
9

3 Mean-Field Deconfinement, Multicritical Exponents, and Mixing Collapse

12

4 Exact Large-N Painlevé II / Ferrari–Spohn Scaling Law for SO(N )

16

5 Non-Perturbative Zd Lattice Deconfinement and 1D Transfer Operators
19
5.1 Proof of Theorem 1.4 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19
5.2 Proof of Theorem 1.5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23
6 Four-Layer Machine Verification and Honest Scope
24
6.1 Four-Layer Independent Verification . . . . . . . . . . . . . . . . . . . . . . . . . 24
6.2 Honest Scope and Relation to Full 3 + 1D Lattice Yang–Mills . . . . . . . . . . . 24

1

Introduction and Main Results

Understanding how the gauge group G and matter representation V govern the order of the finitetemperature confinement–deconfinement phase transition is a central theme of lattice Yang–Mills
theory [27, 29, 30]. In the Svetitsky–Yaffe framework [30], integrating out spatial gauge links in
(d + 1)-dimensional finite-temperature lattice Yang–Mills theory yields an effective d-dimensional
ferromagnetic spin system whose leading single-character nearest-neighbor truncation couples
Polyakov loops gx ∈ G via Re(χV (gx )χV (gy )) [26, 17, 16, 10, 23]. While center-symmetry
universality links SU(2) (Z = Z2 ) to second-order Ising behavior and SU(3) (Z = Z3 ) to firstorder Potts transitions, two classical puzzles highlighted the inadequacy of center symmetry
alone:
1. Centerless and higher-rank exceptional groups [20, 25]: G2 has trivial center yet exhibits a
strong first-order transition in lattice simulations (with analogous discontinuous transitions
expected for centerless F4 , E8 and for Z2 -centered E7 on Polyakov-loop and center-symmetry
grounds).
2. Symplectic gauge theories [21]: all Sp(n) (n ≥ 1) share the center Z(Sp(n)) = Z2 with
SU(2) ∼
= Sp(1), yet in full 3 + 1D lattice Yang–Mills simulations Sp(2) and Sp(3) undergo
first-order transitions.
1

Companion MIT repository: https://github.com/lluiseriksson/polyakov-killing-cartan-rigidity.

2


In parallel, in probability theory and harmonic analysis, a centered real random variable
X with variance σ 2 = Var(X) is called strictly sub-Gaussian [9, 1, 6] if log E[ehX ] ≤ 21 σ 2 h2 for
all h ∈ R. For Haar-random matrices in compact classical groups, the Diaconis–Shahshahani
theorem [11] and Rains’s RSK moment formulas [28, 2] match traces to Gaussian moments up to
rank-dependent orders, while Larsen’s alternative [24, 22, 18] characterizes compact groups with
fourth moment M4 ≤ 3. The present paper unifies these threads: strict character sub-Gaussianity
is the exact algebraic criterion separating continuous from first-order mean-field Polyakov-loop
deconfinement across the entire Killing–Cartan classification, and its failure in SO(N ) is governed
quantitatively at large N by a universal Painlevé II constant that in turn drives unconditional 3D
spontaneous Z2 center-symmetry breaking below the Gaussian spinodal for SO(2n) at n = 2, 3, 4
and all sufficiently large n.
Let G be a compact Lie group equipped with normalized Haar measure µG , and let V be a
non-trivial irreducible unitary representation of G of dimension dV = dim V ≥ 1 with character
χV (g) = trV (g) (when G is connected and simple, automatically dV ≥ 2; allowing general
compact G accommodates the non-simple companions
U(N ) and O(N ) for all N ≥ 1). Recall
R
that V has Frobenius–Schur indicator ϵV := G χV (g 2 ) dg ∈ {+1, −1, 0} according as V is real
(ϵ
= +1), pseudoreal
(ϵV = −1), or complex
(ϵV = 0, i.e., V ̸∼
= V ∗ ). By Schur orthogonality,
RV
R
R
2
2
=V ∗ . Hence Re χV has mean 0 and
G χV (g) dg = 0, G |χV (g)| dg = 1, and G χV (g) dg = 1V ∼
exact variance
(
2
σG,V
:= VarµG (Re χV ) =

1, if V ∼
= V ∗ (real or pseudoreal, D = 1),
1
∼
̸ V ∗ (complex, D = 2).
2 , if V =

(1)

Define the normalized real √
spin map ϕ̃G,V : G → RD by ϕ̃G,V (g) = χV (g) ∈ R when V ∼
= V∗
2
∗
∼
(D = 1), and ϕ̃G,V (g) = 2 (Re χV (g), Im χV (g)) ∈ R when V =
̸ V (D = 2), so that
E[ϕ̃G,V ] = 0 and Cov(ϕ̃G,V ) = ID . Set
ZG,V (h) :=

Z

eh Re χV (g) dg,

G

ΛG,V (h) := log ZG,V (h)

(h ∈ R),

(2)

R u·ϕ̃ (g)
e
G,V
and Λ
dg for u ∈ RD . By Lemma 3.1 (V ∼
̸ V ∗ ) and non-negativity
=
G,V (u) := log G e
e
of all moments (V ∼
= V ∗ , Lemma 2.3), sup∥u∥=ρ Λ
G,V (u) = ΛG,V (ρ/σG,V ) is attained along the
positive real axis u = ρe1 . We define the Gaussian-excess ratio
e
ΛG,V (h)
Λ
G,V (u)
R(G, V ) := sup 1 2
=
sup
≥ 1.
1
2
2
h̸=0 2 σG,V h
u∈RD \{0} 2 ∥u∥

(3)

Strict sub-Gaussianity of Re χV (equivalently of ϕ̃G,V ) is precisely the condition R(G, V ) = 1.

1.1

Summary of Main Theorems

Theorem 1.1 (Killing–Cartan Classification of Strict Character Sub-Gaussianity). Let G be
any compact connected simple Lie group (not necessarily simply connected) and let V be any
non-trivial irreducible unitary representation of G.
(a) Uniqueness of strict sub-Gaussianity. We have R(G, V ) = 1 if and only if (G, V ) ∼
=
∼ Spin(3) in 2 and Sp(2) =
∼ Spin(5)
(Sp(n), 2n) for some n ≥ 1 (including Sp(1) ∼
= SU(2) =
in 4). In particular, no non-simply-connected compact connected simple Lie group admits
any strictly sub-Gaussian non-trivial irreducible character.
(b) Exact RSK partition positivity and leading cumulants. For (Sp(n), 2n) (n ≥ 1) and
the non-simple classical companions (U(N ), N) (N ≥ 1) and (O(N ), N) (N ≥ 1), every
1 2
2
Taylor coefficient of e 2 σG,V h − ZG,V (h) is non-negative, vanishes identically through degree
3


2r (r = n for Sp(n), r = N for U(N ), O(N )), and is strictly positive at every even degree
≥ 2r + 2. The first non-Gaussian cumulants of Re χV are exact:
κ2n+2 (Sp(n), 2n) = −1,

κ2N +2 (O(N ), N) = −CN +1 ,
1

!

κ2N +2 (U(N ), N) = − 2N +2
2
+2
where CN +1 = N 1+2 2N
N +1
κ2n+4 (Sp(n), 2n) = 2n + 3.


(4)

2N + 2
,
N +1

denotes the (N + 1)-th Catalan number, and moreover

(c) Exhaustive three-tier obstruction hierarchy. Every simple pair (G, V ) ∼
̸ (Sp(n), 2n)
=
satisfies R(G, V ) > 1 via one of three mutually exhaustive algebraic tiers:
• Tier I (Cubic invariant κ3 > 0): dim(V ⊗3 )G > 0 or dim HomG (V, V ⊗2 ) > 0; this
includes every adjoint representation (G, g), (SO(3), 3), (SU(3), 3), and the exceptional
fundamentals (G2 , 7), (F4 , 26), (E6 , 27), (E8 , 248).
• Tier II (Quartic tensor-square obstruction κ4 > 0): every remaining pair whose image
(ρ(G), V ) is not isomorphic to (SU(N ), N), (SU(N ), N), or (SO(N ), N) (thus excluding
the low-rank defining images (Sp(2), 5) → (SO(5), 5), (SU(4), 6) → (SO(6), 6), and
Spin(8) triality 8s , 8c → (SO(8), 8)) satisfies ∥V ⊗ V ∗ ∥22 ≥ 3 (complex, giving κ4 ≥ 3/8)
or ∥V ⊗ V ∥22 ≥ 4 (real/pseudoreal, giving κ4 ≥ 1). This includes (E7 , 56) (κ4 = 1),
(Spin(7), 8) (κ4 = 1), (Spin(9), 16) (κ4 = 2), (Spin(10), 16) (κ4 = 5/8), and all
remaining non-defining irreps of Sp(n) outside Tier I (e.g. Λ20 (2n), whereas Adj(Sp(n)) =
Sym2 (2n) lies in Tier I).
• Tier III (Determinant anomaly κ3 = · · · = κN −1 = 0, κN > 0): the sole remaining
simple pairs are (SU(N ), N) and (SU(N ), N) (N ≥ 4, with κN = 21−N and κN +2 =
−(N + 2)2−(N +1) ), and pairs with image (SO(N ), N) (N ≥ 5, including Spin(N ) in N
and Spin(8) triality 8s , 8c , with κN = 1 and κN +2 = −(N + 1)).
(d) Uniform spectral-isolation gap. Every Tier I or Tier II pair satisfies R(G, V ) ≥
2 log(5/3) = 1.021651 . . . in the real or pseudoreal case (improving to R ≥ 2 log(43/24) =
1.166292 . . . for Tier I real/pseudoreal) and R(G, V ) ≥ 4 log(83/64) = 1.039830 . . . in
the complex case (improving to R ≥ 4 log(127/96) = 1.119355 . . . for Tier I complex).
Consequently, only Tier III defining families can ever enter the open interval (1, 2 log(5/3)).
Outward-rounded interval arithmetic (mpmath.iv) certifies R(SU(N ), N) > 2 log(5/3) for
3 ≤ N ≤ 8 and R(SO(N ), N) > 2 log(5/3) for 3 ≤ N ≤ 10, while Theorem 1.3 proves
rigorously that SO(N ) enters (1, 2 log(5/3)) for all sufficiently large N (for the computed
values in Table 2, at N = 11, 14, 20, 30, 40 for SO(N ), and numerically at N = 9 for SU(N ),
where no large-N asymptotic theorem is proved here).
Consider now the normalized Curie–Weiss (mean-field) Polyakov-loop lattice gauge model
on M sites with Hamiltonian and Gibbs measure
M
κ X
HM (g1 , . . . , gM ) := −
ϕ̃G,V (gi )
2M i=1

2

,

µM,κ (dg) :=

M
Y
1
e−HM (g)
dgi .
ZM (κ)
i=1

(5)

With Cov(ϕ̃G,V ) = ID , the Gaussian spinodal threshold is universally κsp = 1.
Theorem 1.2 (Mean-Field Deconfinement, Multicritical Exponents, and Dynamical Mixing
1
2
e
Collapse). Let fMF (κ) := limM →∞ M
log ZM (κ) = supu∈RD {Λ
G,V (u) − ∥u∥ /(2κ)} be the exact
−1
free energy per site of (5), and set κc (G, V ) := R(G, V ) ≤ 1.
(a) Order-of-transition dichotomy. For (G, V ) ∈ {(Sp(n), 2n), (U(N ), N), (O(N ), N)}, the
model undergoes a continuous deconfinement transition at κc = 1: the order parameter
4


1
m(κ) = limM →∞ EµM,κ [∥ M
i ϕ̃(gi )∥] vanishes for κ ≤ 1, is continuous at κ = 1, and
obeys the multicritical scaling tower (r = n for Sp(n), r = N for U(N ), O(N )) with
fMF (1 + ε) ∼ cr ε1+1/r as ε = κ − 1 → 0+ (and external field J → 0+ at κ = 1):

P

β=

1
,
2r

δ = 2r + 1,

1
α+ = 1 − ,
r

γ = 1,

(6)

satisfying the Rushbrooke (α+ + 2β + γ = 2) and Widom (γ = β(δ − 1)) scaling identities
identically for all r ≥ 1, with non-Gaussian critical fluctuations M −1/(2r+2) W2r+2 of density
proportional to exp(−ar ∥w∥2r+2 ). As r → ∞, β → 0 and α+ → 1, so the continuous
transition formally steepens toward a jump discontinuity (by contrast with the third-order
Gross–Witten–Wadia transition under ’t Hooft scaling). Conversely, for every compact
connected simple (G, V ) =
̸∼ (Sp(n), 2n), the transition occurs strictly below the spinodal
−1
at κc (G, V ) = R(G, V )
< 1 and is strictly first-order: setting ρmin
:= min{ρ > 0 :
∗
max
Φκc (ρe1 ) = 0} > 0 and ρ∗ := max{ρ > 0 : Φκc (ρe1 ) = 0}, the right-hand magnetization
jump satisfies m+ := ρmax
/κc > 0, the latent heat is Llat (G, V ) = 12 m2+ > 0, and the
∗
e
coexistence free-energy barrier ∆Φ(G, V ) := max0≤ρ≤ρmin
{ρ2 /(2κc ) − Λ
G,V (ρe1 )} is strictly
∗
positive.
(b) Dynamical mixing collapse vs. polynomial critical slowing. Let λGl
1 (M ; κ) and
λLan
(M
;
κ)
denote
the
spectral
gaps
of
the
continuous-time
single-site
Glauber
heat-bath
1
dynamics and the bi-invariant Riemannian Langevin diffusion on GM reversible for µM,κ .
Whenever R(G, V ) > 1, both spectral gaps collapse exponentially at coexistence κ = κc (G, V )
without any non-degeneracy hypothesis:
2D −M ∆Φ(G,V )
λGl
e
,
1 (M ; κc ) ≤ C1 M

2D −M ∆Φ(G,V )
λLan
e
.
1 (M ; κc ) ≤ C2 M

(7)

In contrast, for (Sp(n), 2n), (U(N ), N), and (O(N ), N), the potential Φκ has a unique
global minimum at 0 with strictly positive curvature (κ−1 − 1)ID for all κ < 1, and at κ = 1
−r/(r+1)
the spectral gaps undergo at least polynomial critical slowing down λGl
1 (M ; 1) ≤ Cr M
Lan
−r/(r+1)
(and identically λ1 (M ; 1) ≤ Cr M
on connected (Sp(n), 2n) and (U(N ), N); on
disconnected O(N ), Langevin diffusion is non-ergodic and the Glauber bound governs mixing),
reducing to M −1/2 for SU(2) and M −2/3 for Sp(2).
The Tier III special orthogonal family (SO(N ), N) links finite-temperature deconfinement
directly to Painlevé II integrable probability and the Tracy–Widom Airy edge. Let As be the
Hankel integral operator on L2 ([0, ∞)) with kernel As (x, y) = Ai(x + y + s), so that F1 (s) =
det(I − As ) is the GOE Tracy–Widom distribution and F2 (s) = det(I − A2s ) = F1 (s) det(I + As )
is the GUE Tracy–Widom distribution [32, 12].
Theorem 1.3 (Exact Large-N Painlevé II / Ferrari–Spohn Scaling Law for SO(N ) Deconfinement). Let q(s) denote the Hastings–McLeod solution of the Painlevé II equation q ′′ (s) =
sq(s)+2q(s)3 with q(s) ∼ Ai(s) as s → +∞, and define the universal Ferrari–Spohn / Painlevé II
constant
CTW := max log det(I + As ) = max log
s∈R

s∈R


F2 (s)
F1 (s)


= max
s∈R

1
2

 Z ∞
s

q(t) dt −

1
2

Z ∞
s


(t − s)q(t)2 dt .
(8)

Then:
(a) The maximum in (8) is attained at the unique root s∗ < 0 (numerically s∗ ≈ −1.8729287041
R
2
by Bornemann Nyström quadrature) of the Painlevé II critical equation q(s∗ ) = s∞
∗ q(t) dt =
(q ′ (s∗ ))2 − s∗ q(s∗ )2 − q(s∗ )4 , with CTW ≈ 0.4123366703 and 8CTW ≈ 3.2986933626 (and
interval-certified lower bound CTW ≥ 0.409785 in Theorem 1.4(c)).
5


(b) As N → ∞ (through both even and odd N ), the critical coupling κc (SO(N ), N), the
Gaussian-excess ratio R(SO(N ), N), and any positive maximizer h∗ (SO(N ), N) > 0 of
ΛSO(N ) (h)/(h2 /2) obey
lim N 2 (R(SO(N ), N) − 1) = lim N 2 (1 − κc (SO(N ), N)) = 8CTW ,

N →∞

N →∞

N
s∗ N
h∗ (SO(N ), N) =
−
2
2 2


1/3

(9)

+ o(N 1/3 ).

(c) Non-vanishing large-N coexistence barrier. Although 1 − κc (SO(N ), N) = Θ(N −2 ) →
0, the coexistence free-energy barrier ∆Φ(SO(N ), N) converges to the exact same Painlevé II
constant:
lim ∆Φ(SO(N ), N) = CTW > 0

(CTW ≥ 0.409785, numerically 0.4123366703 . . .).

N →∞

(10)

We next lift the analysis to the d-dimensional hypercubic lattice Zd (d ≥ 1) with periodic
boxes Λℓ = (Z/ℓZ)d (ℓ even), nearest-neighbor ferromagnetic Polyakov-loop Hamiltonian
HΛℓ (g; κ, h) := −

X
X
κ
ϕ̃G,V (gx ) · ϕ̃G,V (gy ) −
h · ϕ̃G,V (gx ),
2d ⟨x,y⟩∈E(Λ )
x∈Λ

(11)

ℓ

ℓ

and infinite-volume free energy fd (κ, h) := limℓ→∞ |Λℓ |−1 log GΛℓ e−HΛℓ (g;κ,h) x dgx , writing
P
ˆ
fd (κ) := fd (κ, 0) and J(k)
:= d1 dj=1 cos kj . Define the d-dimensional Watson integral Id :=
R
−1 dd k and the positive-spectrum infrared integral
ˆ
d (1 − J(k))
d
R

[−π,π]

Q

(2π)

ϑd :=

Jˆ+ (k) dd k
1
≤ (Id − 1) + √ ,
d
ˆ
2 2d
[−π,π]d 1 − J(k) (2π)

Z

ˆ
Jˆ+ (k) := max(J(k),
0).

(12)

We call a pair (G, V ) center-charged if some central element z ∈ Z(G) acts on V by a non-trivial
scalar ωV (z) ̸= 1 (this includes SU(N ) in N, Sp(n) in 2n, SO(2n) in 2n, Spin(N ) spinors, E6
in 27, and E7 in 56). For center-charged pairs, center invariance forces ⟨ϕ̃G,V (g0 )⟩Λℓ ,κ = 0 on
every finite periodic box, so Md (κ)2 > 0 signals genuine spontaneous center-symmetry breaking
(deconfinement). For centerless pairs (such as G2 (7), SO(3)(3), SO(5)(5)), ⟨ϕ̃G,V (g0 )⟩ > 0 already
for all κ > 0 (as M3 > 0 or M5 > 0), so (15) provides a quantitative macroscopic lower bound
while true phase coexistence is governed by energy-density discontinuity.
Theorem 1.4 (Non-Perturbative Zd Free-Energy Sandwich, High-d Asymptotics, and Painlevé–
Driven 3D Center-Symmetry Breaking). For every compact Lie group G, every non-trivial irrep
V , and every dimension d ≥ 1:
(a) Exact positive-spectrum Hubbard–Stratonovich upper bound. For every κ <
R(G, V )−1 and every external field h ∈ RD ,
fMF (κ) ≤ fd (κ) ≤ Ud (κR(G, V )),
where Ud (α) := − D
2

R

fd (κ, h) ≤ Ud (κR(G, V )) +

R(G, V )∥h∥2
, (13)
2(1 − κR(G, V ))

dd k
D
α
ˆ
√
[−π,π]d log(1 − αJ+ (k)) (2π)d ≤ 4 2d 1−α for α ∈ [0, 1).

(b) Two-sided high-d asymptotics and 3D reflection-positivity deconfinement. For
every κ < R(G, V )−1 , limd→∞ fd (κ) = 0 and every translation-invariant Gibbs state µ
of (11) at h = 0 satisfies
Eµ [ϕ̃G,V (g0 )]

2

≤

2R(G, V )
Ud (κR(G, V )) = O(d−1/2 ).
1 − κR(G, V )
6

(14)


Conversely, for every d ≥ 3 and every κ > 0, reflection positivity and the Fröhlich–Simon–
Spencer infrared bound combined with convexity of fd yield
*

Md (κ)2 := lim inf
ℓ→∞

1 X
ϕ̃G,V (gx )
|Λℓ | x∈Λ

2+

≥ 2fd′ (κ−) −

ℓ

Dϑd
2fMF (κ) − Dϑd
≥
, (15)
κ
κ

Λℓ ,κ

where fd′ (κ−) denotes the left derivative of the convex function fd . Consequently, for every
κ > R(G, V )−1 , lim inf d→∞ Md (κ)2 ≥ 2fMF (κ)/κ > 0; in particular, for every centercharged pair (G, V ), the spontaneous center-symmetry breaking threshold κSSB
(Zd ; G, V ) :=
c
2
SSB
d
−1
inf{κ > 0 : Md (κ) > 0} satisfies lim supd→∞ κc (Z ; G, V ) ≤ R(G, V ) .
(c) Painlevé-driven 3D Z2 center-symmetry breaking below κsp = 1. In physical spatial
dimension d = 3 (where Watson’s exact elliptic AGM identity gives I3 = 1.516386059 . . .
and outward-rounded interval arithmetic certifies ϑ3 ≤ 0.720510205), any center-charged
pair (G, V ) exhibits rigorous spontaneous center-symmetry breaking M3 (κ)2 > 0 whenever
2fMF (κ) > D · 0.720510205. For the center-charged even orthogonal family (SO(2n), 2n)
(D = 1, Z = Z2 ), Theorem 1.3 and a self-contained interval-certified Rayleigh-trace lower
bound on log det(I + A−1.87 ) give
SO(2n)

lim 2fMF

n→∞

(1) = 2CTW ≥ 0.819571 > 0.720511 ≥ ϑ3 ,

implying unconditionally that κSSB
(Z3 ; SO(2n), 2n) < 1 strictly for all sufficiently
c
large n, while 50-digit outward-rounded interval arithmetic in Table 3 certifies κSSB
≤
c
0.978003, 0.989932, 0.994234 (< 1) for SO(4), SO(6), and SO(8) respectively.
(d) High-dimensional first-order Gibbs-state coexistence. Combining Theorem 1.2(a),
Theorem 1.4(a)–(b), and the Biskup–Chayes mean-field comparison theorem [5, Section 1.4
(Main Theorem, Corollary 1.2, Key Estimate) and Section 3.2 (Lemma 3.3 with Eq. (3.30) in
its proof, and Corollary 3.4), numbering of arXiv:math/0207242] applied to (11), for every
compact connected simple (G, V ) ∼
̸ (Sp(n), 2n), there exists d0 (G, V ) < ∞ such that for
=
all d ≥ d0 (G, V ) the Zd Polyakov-loop model undergoes a genuine discontinuous first-order
phase transition with coexisting translation- and rotation-invariant Gibbs states (attached to
extreme points of the free-energy subdifferential) of strictly separated magnetization norms
and energy densities at a coupling κt (d; G, V ) → R(G, V )−1 .
R

Finally, on the 1-dimensional chain (d = 1), the Polyakov-loop transfer operator (Tκ f )(g) :=
κ Re(χV (g)χV (h)) f (h) dh acting on L2 (G) satisfies an exact trace and baryon-sector dichotomy.
Ge

Theorem 1.5 (1D Transfer-Operator Spectral Trace and Baryon-Sector Dichotomy). For every
compact Lie group G, every non-trivial irrep V , and every κ > 0, Tκ is compact, self-adjoint,
positive semidefinite, trace-class, and block-diagonal across the center-symmetry character sectors
[ Moreover:
q ∈ Z(G).
(a) For (Sp(n), 2n) and (O(N ), N), Tr(Tκ ) < (1 − 2κ)−1/2 for all κ ∈ (0, 1/2), and for
(U(N ), N), Tr(Tκ ) < (1 − κ)−1 for all κ ∈ (0, 1), with every Taylor coefficient bounded by
the Gaussian Mehler trace.
(b) For every Tier II pair and every Tier I pair with ∥V ⊗ V ∥22 ≥ 4 (real/pseudoreal) or
∥V ⊗ V ∗ ∥22 ≥ 3 (complex) (which includes all five exceptional groups G2 , F4 , E6 , E7 , E8 ,
every adjoint representation with dim g > 3, and every non-defining irrep up to image
isomorphism other than (SO(3), 3)), Tr(Tκ ) strictly exceeds the Gaussian Mehler trace for
small κ > 0 already at order κ2 .

7


(c) L = 1 parity/phase degeneracy versus L ≥ 2 strict excess for SU(N ) and SO(2n+1).
SU(N )
U(N )
For every N ≥ 3 and all κ > 0, Tr(Tκ
) = Tr(Tκ
) identically (strictly less than
SU(N ) L
−1
(1 − κ) for κ ∈ (0, 1)), whereas for every periodic ring length L ≥ 2, Tr((Tκ
) )>
U(N ) L
N
Tr((Tκ
) ) strictly, with exact leading L = 2 baryon-sector excess 2κ /N !. Analogously,
for every odd orthogonal group SO(2n + 1) (n ≥ 1, including SO(3)) and all κ > 0,
SO(2n+1)
O(2n+1)
Tr(Tκ
) = Tr(Tκ
) at L = 1 (strictly less than (1 − 2κ)−1/2 for κ ∈ (0, 1/2)),
SO(2n+1) L
O(2n+1) L
whereas Tr((Tκ
) ) > Tr((Tκ
) ) strictly for all L ≥ 2, with exact leading L = 2
2n+1
2n+1
excess (2κ)
/(2n + 1)! = 2
κ2n+1 /(2n + 1)!.

2

Killing–Cartan Classification of Strict Sub-Gaussianity

2.1

Exact RSK Partition Positivity for U(N ), O(N ), and Sp(n)

We first prove Theorem 1.1(b) using the Schur–Weyl and RSK partition expansions of Gessel [14],
P
Rains [28], and Baik–Rains [2]. For a partition λ = (λ1 ≥ λ2 ≥ · · · ≥ λℓ > 0), let |λ| = i λi ,
Q
ℓ(λ) = ℓ, λ′ be the conjugate partition, and f λ = |λ|!/ (i,j)∈λ hλ (i, j) be the number of standard
Young tableaux of shape λ.
Proposition 2.1 (Exact Schur–Weyl / RSK Partition Expansions [14, 28, 2]). For all h ∈ R
and all N, n ≥ 1:
ZU(N ),N (h) =

X  h 2|λ|
ℓ(λ)≤N

ZO(N ),N (h) =

fλ
|λ|!

2

!2

h|λ| λ
f ,
|λ|!
λ even rows
X

,

e

h2 /4

− ZU(N ),N (h) =

ℓ(λ)>N
2

eh /2 − ZO(N ),N (h) =

ℓ(λ)≤N

ZSp(n),2n (h) =

X  h 2|λ|

2

fλ
|λ|!

h|λ| λ
f ,
|λ|!
λ even rows
X

!2

, (16)
(17)

ℓ(λ)>N

h|λ|

X
λ′ even rows
ℓ(λ)≤2n
1

|λ|!
2

f λ,

2

eh /2 − ZSp(n),2n (h) =

X
λ′ even rows
ℓ(λ)>2n

h|λ| λ
f .
|λ|!

(18)

2

In particular, ZG,V (h) < e 2 σG,V h strictly for all h =
̸ 0, hence R(G, V ) = 1, for all three families.
Proof. For U(N ), Schur–Weyl duality gives (tr U )k = |λ|=k, ℓ(λ)≤N f λ sλ (U ), where sλ denotes
the irreducible U(N ) Schur character. Summing over k ≥ 0 yields the uniform expansion
P

h

e 2 tr U =

(h/2)|λ| λ
f sλ (U )
|λ|!
ℓ(λ)≤N
X

on U(N ). Taking the L2 (U(N )) norm squared via U(N ) sλ (U )sµ (U ) dU = δλµ yields the first
P
identity in (16). By the Plancherel identity |λ|=k (f λ )2 = k!, removing ℓ(λ) ≤ N produces
R

P∞

k=0

2
(h/2)2k
= eh /4 , giving the second identity in (16).
k!

For O(N ) and Sp(n), odd moments vanish by −I ∈ O(N ), Sp(n), and the 2k-th moment
L
equals dim((Cd )⊗2k )G . Decomposing (Cd )⊗2k = |λ|=2k, ℓ(λ)≤d S λ ⊗Sλ (Cd ) under S2k ×GL(d, C),
classical invariant theory [34, 28, 2] states that dim Sλ (CN )O(N ) = 1 if every row of λ is even
and 0 otherwise, while dim Sλ (C2n )Sp(n) = 1 if every column of λ is even (i.e., λ′ has all even
rows) and 0 otherwise. Summing dim S λ = f λ gives the left-hand identities of (17)–(18). By
the RSK bijection on fixed-point-free involutions in S2k (whose count is (2k − 1)!!), we have
P
P
λ
λ
h2 /2 and
|λ|=2k, λ even rows f =
|λ|=2k, λ′ even rows f = (2k − 1)!!; summing over k ≥ 0 yields e
establishes the right-hand identities of (17)–(18). Since every omitted partition contributes
1 2
2
f λ > 0, the strict inequality ZG,V (h) < e 2 σG,V h follows for all h ̸= 0.
8


Corollary 2.2 (Exact Leading Non-Gaussian Cumulants of Sp(n), O(N ), and U(N )). For all
n, N ≥ 1, the cumulants κm of Re χV vanish for 3 ≤ m ≤ 2r + 1 and satisfy (4), together with
κ2n+4 (Sp(n), 2n) = 2n + 3.
1

1

2 2

2 2

1

2 2

Proof. Writing ZG,V (h) = e 2 σ h (1 − D(h)) where D(h) = e− 2 σ h (e 2 σ h − ZG,V (h)) starts at
1 2 2
degree 2r + 2, the first non-zero higher cumulant is κ2r+2 = −(2r + 2)! [h2r+2 ](e 2 σ h − ZG,V (h)).
• For Sp(n), the unique column-even partition with ℓ(λ) > 2n of minimal size is λ = (12n+2 )
2n+2 )
with f (1
= 1, giving κ2n+2 (Sp(n)) = −1. At the next even degree 2n + 4 (note
4n + 4 > 2n + 4 for all n ≥ 1, so D(h)2 does not enter), the omitted column-even partitions
2n+4 )
with ℓ(λ) > 2n are (12n+4 ) (with f (1
= 1) and (2, 2, 12n ). For (2, 2, 12n ), the first column
has hook lengths 2n + 3, 2n + 2, 2n, 2n − 1, . . . , 1 and the second column has hook lengths 2, 1,
2n
(2n+4)!
so f (2,2,1 ) = (2n+3)(2n+2)·2·(2n)!
= (n + 2)(2n + 1). Combining both partitions gives total
2

2

deficit coefficient 1 + (n + 2)(2n + 1) = 2n2 + 5n + 3. Multiplying by e−h /2 = 1 − h2 + · · ·
2
2n+4
adds + 12 (2n+4)!
to the h2n+4 /(2n + 4)! coefficient of log(e−h /2 ZSp(n) (h)), yielding
2
(2n+2)! =

2n + 4
(2n + 4)(2n + 3)
−(2n2 +5n+3) = 2n+3.
− 1+(n+2)(2n+1) =
2
2
!

κ2n+4 (Sp(n)) =

• For O(N ), the unique row-even partition with ℓ(λ) > N of minimal size is the 2 × (N + 1) rectN +1
(2N +2)!
angle λ = (2N +1 ), whose hook-length count is the Catalan number f (2 ) = (N +2)!(N
+1)! =
CN +1 , so κ2N +2 (O(N )) = −CN +1 .
N +1

• For U(N ), the unique partition with ℓ(λ) > N of minimal size is λ = (1N +1 ) with f (1 ) =
+2) /((N + 1)!)2 , so multiplying by −(2N + 2)! yields
1; its coefficient in (16) is 2−(2N
2N +2
−(2N
+2)
κ2N +2 (U(N )) = −2
N +1 .

2.2

Lie-Theoretic Tensor-Square Rigidity and Three-Tier Obstruction Hierarchy

e ′ is a quotient of its compact
We now prove parts (a), (c), and (d) of Theorem 1.1. If G = G/Z
e by a central subgroup Z ′ ⊂ Z(G),
e pulling V back along
simply-connected universal cover G
e
π : G → G preserves Haar pushforward π∗ µGe = µG , so ZG,V (h) = ZG,V
e ◦π (h) identically.

Lemma 2.3 (Universal Cumulant Formulas in Terms of Tensor-Square Norms). Let G be any
compact group and V any non-trivial irreducible unitary representation of G.
R
2
(a) If V ∼
= 1), then every moment Mk := G χV (g)k dg =
= V ∗ (real or pseudoreal, χV ∈ R, σG,V
dim(V ⊗k )G is a non-negative integer, M1 = 0, M2 = 1, M3 = dim(V ⊗3 )G = κ3 ≥ 0, and
P
M4 = ∥V ⊗ V ∥22 := λ∈Gb mλ (V ⊗ V )2 , so

κ4 (χV ) = ∥V ⊗ V ∥22 − 3.
2
(b) If V ∼
̸ V ∗ (complex, σG,V
= 1/2), then every moment mk :=
=
non-negative rational number, m1 = 0, m2 = 1/2, and

(19)
k
G (Re χV (g)) dg

R

1
3
dim(V ⊗3 )G + dim HomG (V, V ⊗2 ) ≥ 0,
4
4
 1
3
1
∗ 2
κ4 (Re χV ) =
∥V ⊗ V ∥2 − 2 + dim HomG (V, V ⊗3 ) + dim(V ⊗4 )G .
8
2
8

κ3 (Re χV ) =

9

is a

(20)
(21)


Proof. For (a), G χkV dg = dim(V ⊗k )G ∈ Z≥0 and G χ4V dg = ∥V ⊗ V ∥22 by Peter–Weyl; since
M1 = 0 and M2 = 1, κ3 = M3 and κ4 = M4 − 3M22 = ∥V ⊗ V ∥22 − 3. For (b), expanding
Re χV = 12 (χV + χV ) gives
R

R

−k

mk = 2

k
X
k
j=0

j

!


dim V ⊗j ⊗ (V ∗ )⊗(k−j)

G

≥ 0.

Using χaV χV b = χbV χV a ∈ Z≥0 (via g 7→ g −1 ), k = 3 yields (20) and k = 4 gives m4 =
1
⊗4 )G + 1 dim Hom (V, V ⊗3 ) + 3 ∥V ⊗ V ∗ ∥2 ; subtracting 3m2 = 3 produces (21).
G
2
2
8 dim(V
2
8
4
R

R

The following proposition recovers the fourth-moment characterization of Larsen’s alternative [24, 22, 18] for compact connected simple Lie groups via a direct Lie-algebra embedding
proof without casework.
Proposition 2.4 (Tensor-Square Rigidity for Compact Simple Lie Groups; cf. Larsen’s Alternative [24, 22, 18]). Let G be a compact connected simple Lie group with Lie algebra g, and let V
be a non-trivial irreducible unitary representation of G of dimension d = dim V .
(a) Complex case (V ̸∼
= V ∗ ). We have ∥V ⊗ V ∗ ∥22 ≥ 2, with equality if and only if G ∼
= SU(d)
∗
2
∼
(d ≥ 3) and V = d or d. For every other complex pair (G, V ), ∥V ⊗ V ∥2 ≥ 3 and
κ4 (Re χV ) ≥ 3/8.
(b) Real case (ϵV = +1). We have d ≥ 3 and ∥V ⊗ V ∥22 ≥ 3, with equality if and only if
g∼
= so(d) (d = 3 or d ≥ 5) and the image ρ(G) ⊂ SO(d) is all of SO(d) (namely V is the
vector representation d of SO(d) or Spin(d), including (Sp(2), 5) and (SU(4), 6), or one of
the Spin(8) triality spinors 8s , 8c ). For every other real pair (G, V ), ∥V ⊗ V ∥22 ≥ 4 and
κ4 (χV ) ≥ 1.
(c) Pseudoreal case (ϵV = −1). Writing d = 2n, we have ∥V ⊗ V ∥22 = 2 if and only if
(G, V ) ∼
= (Sp(1), 2) ∼
= (SU(2), 2). For n ≥ 2, we have ∥V ⊗ V ∥22 ≥ 3, with equality if and
∼ (Sp(n), 2n) (necessarily simply connected). For every other pseudoreal pair
only if (G, V ) =
(G, V ), ∥V ⊗ V ∥22 ≥ 4 and κ4 (χV ) ≥ 1.
Proof. Since G is connected and simple and V is non-trivial, dρ : g → su(V ) is a non-zero homomorphism of a simple Lie algebra, hence injective. Thus gC is an irreducible subrepresentation
∼ V ⊗ V ∗ , distinct from the scalar subrepresentation 1 ⊂ End(V ).
of sl(V ) ⊂ End(V ) =
(a) Complex case. Since 1 ⊕ gC ⊂ V ⊗ V ∗ with 1 of multiplicity 1 and gC of multiplicity
madj ≥ 1, ∥V ⊗ V ∗ ∥22 ≥ 1 + m2adj ≥ 2. Equality forces V ⊗ V ∗ = 1 ⊕ gC , hence dim g = d2 − 1 =
∼
∼ V ∗ ). Every automorphism of su(d) (d ≥ 3) is inner
dim su(d) and dρ : g −
→ su(d) (d ≥ 3 as V ̸=
∼
∼
∼ SU(d). Otherwise
(V = d) or complex conjugation (V = d); faithfulness on SU(d) forces G =
∗
2
∥V ⊗ V ∥2 ≥ 3 and (21) yields κ4 ≥ 3/8.
(b) Real case. Since ρ(G) ⊂ SO(d) and no compact simple Lie algebra embeds in so(2),
we have d ≥ 3. Decompose V ⊗ V = Sym2 (V ) ⊕ Λ2 (V ), where Sym2 (V ) = 1 ⊕ Sym20 (V ) has

dim Sym20 (V ) = d(d+1)
− 1 ≥ 5 > 0, while gC ,→ so(d)C ∼
= Λ2 (V ). If dim g < d2 = dim Λ2 (V ),
2
then Λ2 (V ) = gC ⊕ U with U ̸= 0, so V ⊗ V contains at least four non-zero irreducible summands
counted with multiplicity: letting (mi ) be the multiplicities of the distinct irreps in V
⊗V,

P
P
P
we have i mi ≥ 4, hence ∥V ⊗ V ∥22 = i m2i ≥ i mi ≥ 4 and κ4 ≥ 1. If dim g = d2 , then
∼
dρ : g −
→ so(d) (d = 3 or d ≥ 5, as so(4) ∼
= su(2) ⊕ su(2) is not simple; for d = 3 and d ≥ 5,
both Sym20 (Cd ) and Λ2 (Cd ) ∼
= so(d)C are irreducible so(d)-modules, confirming ∥V ⊗ V ∥22 = 3).
Every automorphism of so(d) (d ̸= 8) is conjugate in O(d) to the identity (V ∼
= d), while for
∼
d = 8, Out(so(8)) = S3 permutes 8v , 8s , 8c , each having image SO(8) and identical character
distribution.
(c) Pseudoreal case. Here d = 2n and ρ(G) ⊂ Sp(n), so Λ2 (V ) = 1 ⊕ Λ20 (V ) and gC ,→
sp(n)C ∼
= Sym2 (V ). If n = 1, dim g ≤ 3 forces (G, V ) ∼
= (Sp(1), 2) with ∥V ⊗ V ∥22 = 2. If n ≥ 2,
10


dim Λ20 (V ) = n(2n − 1) − 1 ≥ 5 > 0; if dim g < n(2n + 1), the same multiplicity bound yields
∼
∥V ⊗ V ∥22 ≥ 4 and κ4 ≥ 1. If dim g = n(2n + 1), then dρ : g −
→ sp(n), all automorphisms of
sp(n) are inner (V ∼
= 2n), and −I2n ∈ Z(Sp(n)) acts as −1 on 2n, preventing factorization
through PSp(n) and forcing G ∼
= Sp(n).
Lemma 2.5 (Tier III Determinant Anomaly for SO(N ) and SU(N ), N ≥ 3). For every integer
N ≥ 3:
(a) For (SO(N ), N), the first non-zero cumulants beyond κ2 = 1 are κN = +1 and κN +2 =
−(N + 1) (with κ3 = · · · = κN −1 = 0 and κN +1 = 0). In particular, ΛSO(N ),N (h) =
h2
hN
N +2 ) > h2
2 + N ! + O(h
2

for small h > 0, so R(SO(N ), N) > 1.

(b) For (SU(N ), N) (and identically (SU(N ), N)), the first non-zero cumulants beyond κ2 = 12
are κN = 21−N and κN +2 = −(N + 2)2−(N +1) (with κ3 = · · · = κN −1 = 0 and κN +1 =
2
2
0). In particular, ΛSU(N ),N (h) = h4 + N2 ! (h/2)N + O(hN +2 ) > h4 for small h > 0, so
R(SU(N ), N) > 1.
Proof. For SO(N ), averaging over the two components of O(N ) gives
ZSO(N ) (h) = ZO(N ) (h) +

Z
O(N )

det(g) ehχN (g) dg.

2

By Proposition 2.1, ZO(N ) (h) = eh /2 + O(h2N +2 ). Meanwhile, O(N ) det(g) χN (g)k dg =
dim HomO(N ) (ΛN CN , (CN )⊗k ). By Weyl’s first fundamental theorem for O(N ), a GL(N, C)irrep Sλ (CN ) carries a det-covariant vector if and only if ℓ(λ) = N and every row of λ is odd
(equivalently, λ − (1N ) has all even rows); in particular, ℓ(λ) < N cannot carry det. Thus
N
the integral vanishes for k < N , equals f (1 ) = 1 for k = N , vanishes for k = N + 1 by
−I ∈ O(N ) parity, and at k = N + 2 receives a unique contribution from λ = (3, 1N −1 ) with

2
N −1
2
f (3,1 ) = N 2+1 = N (N2+1) . Since N + 2 < 2N + 2, multiplying by e−h /2 = 1 − h2 + O(h4 )
yields
−h2 /2

e

R

hN
N (N + 1)
1
ZSO(N ) (h) = 1 +
+
−
hN +2 + O(hN +4 )
N!
2(N + 2)!
2N !
hN
N + 1 N +2
=1+
−
h
+ O(hN +4 ).
N!
(N + 2)!


Since 2N > N + 2 for every N ≥ 3, taking the logarithm gives κN = 1 and κN +2 = −(N + 1).
For SU(N ), Fourier projection onto det U = 1 gives
ZSU(N ) (h) = ZU(N ) (h) + 2

∞ Z
X
q=1 U(N )

(det U )q eh Re tr U dU.

2

Here ZU(N ) (h) = eh /4 +O(h2N +2 ) by (16), and the q ≥ 2 terms start at degree qN ≥ 2N > N +2
R
(N ≥ 3). For q = 1, U(N ) (det U )(tr U )a (tr U )b dU = 0 unless b − a = N , so the terms of degree
≤ N + 2 are (a, b) = (0, N ) (integral 1, contributing 2(h/2)N /N !) and (a, b) = (1, N + 1)
N −1
(since (det U )(tr U ) = s(2,1N −1 ) (U ), integral f (2,1 ) = N , contributing 2N (h/2)N +2 /(N + 1)!).
2
Multiplying by e−h /4 yields
e

−h2 /4

2 h N
N
1
h N +2
+2
−
+ O(hmin(2N,N +4) )
ZSU(N ) (h) = 1 +
N! 2
(N + 1)! N !
2
21−N N
N +2
=1+
h − N +1
hN +2 + O(hmin(2N,N +4) ),
N!
2
(N + 2)!
 


 

which gives κN = 21−N and κN +2 = −(N + 2)2−(N +1) for all N ≥ 3.
11


Proof of Theorem 1.1. Parts (a)–(c) combine Proposition 2.1, Corollary 2.2, Lemma 2.3, Proposition 2.4, and Lemma 2.5. For every adjoint representation (G, g), the Lie bracket gives a
non-zero G-invariant map Λ2 (g) → g, so dim(g⊗3 )G ≥ 1 (Tier I), and when dim g > 3 we also
have dim Λ2 (g) > dim g, hence ∥g ⊗ g∥22 ≥ 4.
For part (d), every moment mk of Re χV is non-negative by Lemma 2.3. Evaluating
P
ZG,V (1) = ∞
k=0 mk /k! and truncating at k = 4:
4
• Tier II real/pseudoreal (m2 = 1, m4 ≥ 4): ZG,V (1) ≥ 1 + 12 + 24
= 53 > e1/2 , so R(G, V ) ≥
2 log(5/3) = 1.021651 . . . > 1.021.

• Tier I real/pseudoreal (m2 = 1, m3 ≥ 1, and m4 ≥ 3 by Proposition 2.4(b)–(c)): ZG,V (1) ≥
3
1/2 , so R(G, V ) ≥ 2 log(43/24) = 1.166292 . . . > 1.166.
1 + 21 + 16 + 24
= 43
24 > e
9
1/4 ,
• Tier II complex (m2 = 12 , ∥V ⊗ V ∗ ∥22 ≥ 3 =⇒ m4 ≥ 98 ): ZG,V (1) ≥ 1 + 14 + 8·24
= 83
64 > e
so R(G, V ) ≥ 4 log(83/64) = 1.039830 . . . > 1.039.

• Tier I complex (m2 = 12 , m3 ≥ 14 by (20), and m4 ≥ 43 since ∥V ⊗ V ∗ ∥22 ≥ 2): ZG,V (1) ≥
1
3
83
1/4 , so R(G, V ) ≥ 4 log(127/96) = 1.119355 . . . > 1.119.
1 + 41 + 24
+ 4·24
= 127
96 > 64 > e
All four inequalities are certified purely in Q (and in Lean 4.36.0) via degree-10 rational Taylor
upper bounds on ex . Thus only Tier III pairs can enter (1, 2 log(5/3)). Finally, 50-digit outwardrounded mpmath.iv evaluation in hp_certify.py certifies R(SU(N ), N) > 2 log(5/3) for 3 ≤
P
N ≤ 8 (using ZSU(N ) (h) ≥ Z0 +2 3q=1 Zq where every Zq (h) > 0) and R(SO(N ), N) > 2 log(5/3)
for 3 ≤ N ≤ 10; by Theorem 1.3, R(SO(N ), N) = 1 + O(N −2 ) < 2 log(5/3) for all sufficiently
large N .
Table 1: Complete Killing–Cartan classification across all five exceptional Lie groups, low-rank
spinor representations, and classical defining families. Tensor-square decompositions and exact
cumulants (κ3 , κ4 ) are derived from the Cartan matrices via Freudenthal weight multiplicities
and the Brauer–Klimyk formula in verify_zero_float.py (AST=(0,0,0)).
Group G

3

Irrep

Type

Z(G)

V ⊗ V (or V ⊗ V ∗ )

(κ3 , κ4 )

Tier

Order

Sp(n) (n ≥ 1)
U(N ) (N ≥ 1)
O(N ) (N ≥ 1)

2n
N
N

H
C
R

Z2
U(1)
Z2

1 ⊕ Λ20 ⊕ Sym2 (Λ20 =0 at n=1)
1 ⊕ su(N )
1 ⊕ Λ2 ⊕ Sym20

(0, −δn,1 ) Sub-G Cont. (r=n)
(0, − 83 δN,1 ) Sub-G Cont. (r=N )
(0, −2δN,1 ) Sub-G Cont. (r=N )

SO(3)
SU(3)
G2
G2
F4
E6
E8

3
3
7
14 (adj)
26
27
248 (adj)

R
C
R
R
R
C
R

{1}
Z3
{1}
{1}
{1}
Z3
{1}

1⊕3⊕5
1⊕8
1 ⊕ 7 ⊕ 14 ⊕ 27
1 ⊕ 14 ⊕ 27 ⊕ 77 ⊕ 77′
1 ⊕ 26 ⊕ 52 ⊕ 273 ⊕ 324
1 ⊕ 78 ⊕ 650
1 ⊕ 248 ⊕ 3875 ⊕ 27000 ⊕ 30380

(1, 0)
(1/4, 0)
(1, 1)
(1, 2)
(1, 2)
(1/4, 3/8)
(1, 2)

I
I
I
I
I
I
I

1st
1st
1st
1st
1st
1st
1st

E7
Spin(7)
Spin(9)
Spin(10)

56
8
16
16

H
R
R
C

Z2
Z2
Z2
Z4

1 ⊕ 133 ⊕ 1463 ⊕ 1539
1 ⊕ 7 ⊕ 21 ⊕ 35
1 ⊕ 9 ⊕ 36 ⊕ 84 ⊕ 126
1 ⊕ 45 ⊕ 210

(0, 1)
(0, 1)
(0, 2)
(0, 5/8)

II
II
II
II

1st
1st
1st
1st

SU(N ) (N ≥ 4) N
SO(N ) (N ≥ 5) N

C
R

κN = 21−N
κN = 1

III
III

1st
1st

ZN
1 ⊕ su(N )
Z2 /triv 1 ⊕ Λ2 ⊕ Sym20

Mean-Field Deconfinement, Multicritical Exponents, and Mixing Collapse

Lemma 3.1 (Phase Optimality Along the Positive Real Axis). For any compact group G, any
irrep V with V ∼
̸ V ∗ , and any ρ ≥ 0 and α ∈ R,
=
Z
G

−iα χ

eρ Re(e

V (g))

dg ≤

Z
G

eρ Re χV (g) dg = ZG,V (ρ).

12


For ρ > 0, equality holds if and only if ei(b−a)α = 1 for every pair (a, b) ∈ Z2≥0 with dim(V ⊗a ⊗
(V ∗ )⊗b )G > 0 (which holds in particular whenever eiα ∈ χV (Z(G))/dV ).
Proof. Expanding the exponential in powers of χV and χV gives
Z

ρ

−iα χ

e 2 (e

iα
V +e χV )

G

dg =

∞
X
(ρ/2)a+b
a,b=0

a! b!


ei(b−a)α dim V ⊗a ⊗ (V ∗ )⊗b

G

.

Since every coefficient dim(V ⊗a ⊗ (V ∗ )⊗b )G is a non-negative integer, the triangle inequality
bounds the real part term-by-term by ZG,V (ρ), with equality for ρ > 0 precisely when every
non-zero term has ei(b−a)α = 1.
Proof of Theorem 1.2. (a) Variational representation and transition order. Applying the Ddimensional Hubbard–Stratonovich identity and integrating over g1 , . . . , gM yields the exact
finite-volume integral
ZM (κ) =


M
2πκ

D/2 Z

e−M Φκ (u) du,

RD

Φκ (u) :=

∥u∥2 e
− ΛG,V (u).
2κ

(22)

e
Since ∥ϕ̃G,V (g)∥ ≤ Rmax := dV /σG,V , we have Λ
G,V (u) ≤ Rmax ∥u∥ and Φκ (u) → +∞ quadratically as ∥u∥ → ∞, so Laplace’s method gives fMF (κ) = − inf u∈RD Φκ (u). By Lemma 3.1 (and
for V ∼
= V ∗ , ZG,V (−ρ) ≤ ZG,V (ρ) for all ρ > 0 since all moments Mk ≥ 0), inf u∈RD Φκ (u) is
e
attained on the non-negative real half-line u = ρe1 (ρ ≥ 0), where Λ
G,V (ρe1 ) = ΛG,V (ρ/σG,V ).
−1
Thus inf ρ≥0 Φκ (ρe1 ) < 0 if and only if κ > R(G, V ) = κc (G, V ).
1 2
e
• Case R(G, V ) = 1 (Sp(n), U(N ), O(N )). By Proposition 2.1, Λ
G,V (ρe1 ) < 2 ρ strictly
for every ρ > 0. Hence for all κ ≤ 1, ρ = 0 is the unique global minimizer of Φκ , with
fMF (κ) = 0. For κ = 1 + ε (ε > 0 small), every global minimizer ρ∗ (ε) > 0 converges
2r+2
to 0+ as ε → 0+ . Writing c2r+2 := −κ2r+2 /(σG,V
(2r + 2)!) > 0 (Corollary 2.2), we have
1 2
2r+2 + O(ρ2r+4 ), so Φ′
e
Λ
G,V (ρe1 ) = 2 ρ − c2r+2 ρ
1+ε (ρ) = 0 yields

ε
ρ = (2r + 2)c2r+2 ρ2r+1 + O(ρ2r+3 ) =⇒ ρ∗ (ε) ∼
1+ε


ε
(2r + 2)c2r+2

1

2r

.

1
r
Thus m(κ) = ρ∗ (κ)/κ ∼ Cε1/(2r) (β = 2r
), fMF (1 + ε) ∼ 2r+2
((2r + 2)c2r+2 )−1/r ε1+1/r
(α+ = 1 − 1r ), χ(κ) = (1 − κ)−1 for κ < 1 (γ = 1), and in an external field J → 0+ at κ = 1,
ρ ∼ J 1/(2r+1) (δ = 2r + 1). At κ = 1, rescaling u = M −1/(2r+2) w in (22) gives the limiting
density proportional to exp(−c2r+2 ∥w∥2r+2 ).
2
e
• Case R(G, V ) > 1 (all other simple (G, V )). Since Λ
G,V (ρe1 )/(ρ /2) → 1 < R(G, V ) as
+
ρ → 0 and → 0 as ρ → ∞, the set of positive global minimizers {ρ > 0 : Φκc (ρe1 ) = 0} is
non-empty and compact, with ρmin
> 0 and ρmax
≥ ρmin
> 0. Since Φ′′κc (0) = R(G, V )−1 > 0,
∗
∗
∗
ρ = 0 is a strict local minimum, so ∆Φ(G, V ) := maxρ∈[0,ρmin
Φκc (ρe1 ) > 0 is attained at
∗ ]
min
some ρb ∈ (0, ρ∗ ). For κ > κc , the global minimizer jumps discontinuously to ρ ≥ ρmax
> 0,
∗
′ (κ +) − f ′ (κ −) = 1 m2 > 0.
giving m+ = ρmax
/κ
>
0
and
latent
heat
L
(G,
V
)
=
f
c
lat
∗
MF c
MF c
2 +

(b) Unconditional exponential mixing collapse vs. polynomial slowing. Suppose R(G, V ) > 1
and set κ = κc (G, V ). Let ρb ∈ (0, ρmin
b e1 ) = ∆Φ(G, V ) > 0, set mb := ρb /κc , and
∗ ) satisfy Φκc (ρP
1
D
denote the empirical magnetization by ϕ̄M (g) := M M
i=1 ϕ̃G,V (gi ) ∈ R . Define the open wells
W0 := {∥ϕ̄M ∥ < mb } and W1 := {∥ϕ̄M ∥ > mb }, and choose a smooth cutoff F (g) := ψ(∥ϕ̄M (g)∥)
with ψ(t) = 0 for t ≤ mb − 1/M , ψ(t) = 1 for t ≥ mb + 1/M , and |ψ ′ | ≤ 2M .
Step 1 (Unconditional polynomial lower bound on both well masses). Under the joint Hubbard–
Q
e(u)
u·ϕ̃(gi )−Λ
Stratonovich measure on (u, g) ∈ RD × GM proportional to e−M Φκc (u) M
du dg,
i=1 e
13


e
conditional on u the spins ϕ̃(g1 ), . . . , ϕ̃(gM ) are i.i.d. with mean ∇Λ(u)
and bounded covariance.
min
min
e
At u∗ := ρ∗ e1 , stationarity gives ∇Λ(u∗ ) = u∗ /κc = (ρ∗ /κc )e1 , whose norm exceeds mb
e and Chebyshev’s inequality, there exists δ > 0
strictly (since ρmin
> ρb ). By continuity of ∇Λ
0
∗
such that for all u ∈ B(u∗ , δ0 ) and all sufficiently large M , P(∥ϕ̄M ∥ > mb + 1/M | u) ≥ 1/2.
Because Φκc is C ∞ with Φκc (u∗ ) = 0 and ∇Φκc (u∗ ) = 0, Taylor’s theorem gives L1 > 0 such that
Φκc (u) ≤ L21 ∥u − u∗ ∥2 on B(u∗ , δ0 ) (requiring no non-degeneracy of ∇2 Φκc (u∗ )). Integrating
over ∥u − u∗ ∥ ≤ M −1/2 in (22) gives
Z

e

−HM (g)

{g:F (g)=1}

1
dg ≥
2


M
2πκc

D/2 Z

L1

∥u−u∗ ∥≤M −1/2

2

e−M 2 ∥u−u∗ ∥ du ≥ c1 > 0.

e
The exact same estimate around u = 0 (where ∇Λ(0)
= 0) gives {F =0} e−HM (g) dg ≥ c0 > 0.
Meanwhile, since Φκc (u) ≥ 0 globally and Φκc (u) ≥ 4κ1 c ∥u∥2 − C0 , the normalizing constant
satisfies 1 ≤ ZM (κc ) ≤ C3 M D/2 (the lower bound ZM (κc ) ≥ 1 holds by Jensen’s inequality
on (5)). Therefore µM,κc (F = 0) ≥ c0 C3−1 M −D/2 and µM,κc (F = 1) ≥ c1 C3−1 M −D/2 , yielding
unconditionally VarµM,κc (F ) ≥ c′ M −D .
Step 2 (Non-asymptotic shell bound via exponential Chebyshev and angular covering). Set
K := 2Rmax + 1 and define the separating shell AM := {g ∈ GM : mb − K/M ≤ ∥ϕ̄M (g)∥ ≤
M
mb + K/M }. Cover the unit sphere S D−1 by NM unit vectors {e(j) }N
j=1 (NM = 2 for D = 1;
NM = ⌈2π max(1, mb + K) M ⌉ for D = 2) so that for every m ∈ RD with ∥m∥ ∈ [mb −
K/M, mb + K/M ], there exists j with e(j) · m ≥ mb − (K + 1)/M . Using ZM (κc ) ≥ 1, the
shell bound κ2c ∥ϕ̄M ∥2 ≤ κ2c (mb + K/M )2 , exponential Chebyshev with tilt uj = ρb e(j) , and
Lemma 3.1 (D = 2) together with moment non-negativity in Lemma 2.3 (D = 1, giving
(j)
e
e
e
e
Λ
G,V (−ρb ) ≤ ΛG,V (ρb )), so that ΛG,V (ρb e ) ≤ ΛG,V (ρb e1 ):
R

µM,κc (AM ) ≤

Z

κc M

κc M

2

e 2 ∥ϕ̄M ∥ dg ≤ e 2 (mb +K/M )

2

N
M Z
X

eM ρb (e

(j) ·ϕ̄

M −mb +(K+1)/M )

dg

M
j=1 G

AM


≤ NM eC4 exp M


κc 2
e
m − ρb mb + Λ
G,V (ρb e1 )
2 b

e
since κ2c m2b − ρb mb + Λ
G,V (ρb e1 ) = −


ρ2b
e
2κc − ΛG,V (ρb e1 )


= NM eC4 e−M ∆Φ(G,V ) ,

= −∆Φ(G, V ). Thus µM,κc (AM ) ≤

C5 M D−1 e−M ∆Φ(G,V ) non-asymptotically.
Step 3 (Dirichlet forms). For continuous-time Glauber heat-bath dynamics (updating each
site independently at rate 1, shifting ∥ϕ̄M ∥ by at most 2Rmax /M ), F (g) ̸= F (g ′ ) implies g ∈ AM ,
so EGl (F, F ) ≤ M µM,κc (AM ) ≤ C5 M D e−M ∆Φ(G,V ) . For the bi-invariant Riemannian Langevin
diffusion on GM (where |∇G ϕ̃G,V |2 ≤ CLip by smoothness on compact G), |∇GM F (g)|2 ≤
CLip
′
2
D −M ∆Φ(G,V ) . Dividing by
M |ψ (∥ϕ̄M ∥)| 1AM ≤ 4CLip M 1AM , so ELan (F, F ) ≤ 4CLip C5 M e
′
−D
VarµM,κc (F ) ≥ c M
yields (7).
Finally, for (Sp(n), 2n), (U(N ), N), (O(N ), N) at κ = 1, test the Rayleigh quotient with
F (g) = ϕ̄M,1 (g). Under the Hubbard–Stratonovich coupling of Step 1, conditional on u we
e
have E[ϕ̄M,1 | u] = ∂1 Λ(u)
= u1 + O(∥u∥2r+1 ), while u has marginal density proportional to
−M
Φ
(u)
1
e
with Φ1 (u) = c2r+2 ∥u∥2r+2 + O(∥u∥2r+4 ). By the law of total variance, VarµM,1 (F ) ≥
Var(E[ϕ̄M,1 | u]) ≍ M −1/(r+1) , whereas both EGl (F, F ) and ELan (F, F ) are O(M −1 ), yielding
Lan
−r/(r+1) .
λGl
1 (M ; 1), λ1 (M ; 1) ≤ Cr M

14


Table 2: High-precision phase-transition observables (hp_certify.py): top three rows use
float64 2D periodic trapezoidal Weyl quadrature (962 vs. 1282 grids agreeing to < 10−11 ); SU(N )
and SO(N ) rows use 35–65 digit mpmath golden-section optimization (assuming a unique positive
maximizer h∗ of ΛG,V (h)/(σ 2 h2 /2)), with 50-digit outward-rounded mpmath.iv enclosures independently certifying R > 2 log(5/3) for SU(3..8) and SO(3..10). Note that (SO(4), 4) is semisimple (so(4) ∼
= su(2) ⊕ su(2)) rather than simple and is included for completeness via Lemma 2.5.
Columns: R, κc = R−1 , h∗ , m+ , Llat = 12 m2+ , ∆Φ, and N 2 (R − 1) → 8CTW = 3.2986933626 . . ..
h∗

m+ (norm.)

Llat

∆Φ(G, V )

N 2 (R − 1)

1.69977669 0.58831257
4.33269054 0.23080347
2.88613420 0.34648424

2.468943
2.559264
2.016413

4.196652
11.088499
5.819640

8.805946
61.477402
16.934104

0.1631440
1.4918277
0.3531367

·
·
·

(SU(3), 3)
(SU(4), 4)
(SU(5), 5)
(SU(6), 6)
(SU(7), 7)
(SU(8), 8)
(SU(9), 9)

1.24127747
1.11622671
1.06840060
1.04483995
1.03150130
1.02323588
1.01777468

0.80562165
0.89587535
0.93597851
0.95708438
0.96946072
0.97729177
0.98253574

2.348974
3.753371
4.999197
6.169525
7.296593
8.396129
9.476865

2.061731
2.962503
3.776760
4.558128
5.322000
6.074910
6.820266

2.125368
4.388213
7.131958
10.388264
14.161844
18.452266
23.258015

0.0227176
0.0500339
0.0716429
0.0882114
0.1010072
0.1110199
0.1189555

·
·
·
·
·
·
·

(SO(3), 3)
(SO(4), 4)
(SO(5), 5)
(SO(6), 6)
(SO(7), 7)
(SO(8), 8)
(SO(9), 9)
(SO(10), 10)
(SO(11), 11)
(SO(14), 14)
(SO(20), 20)
(SO(30), 30)
(SO(40), 40)
SO(∞) limit

1.27128564
1.14279805
1.09042939
1.06312825
1.04686490
1.03631110
1.02903753
1.02379456
1.01988116
1.01262992
1.00645476
1.00299856
1.00173463
1+

0.78660528 1.314607
0.87504524 2.083959
0.91706993 2.765998
0.94062029 3.405692
0.95523309 4.020142
0.96496120 4.617769
0.97178185 5.203352
0.97675846 5.779864
0.98050639 6.349284
0.98752761 8.027057
0.99358663 11.300006
0.99701041 16.632860
0.99826837 21.888430
1−
N/2

1.671241
2.381544
3.016125
3.620687
4.208545
4.785445
5.354445
5.917394
6.475515
8.128438
11.372944
16.682734
21.926398
N/2

1.396523
0.0161348
2.441571
2.835877
0.0378746
2.284769
4.548506
0.0574097
2.260735
6.554687
0.0743537
2.272617
8.855926
0.0890825
2.296380
11.450244 0.1020014
2.323910
14.335039 0.1134440
2.352040
17.507774 0.1236716
2.379456
20.966147 0.1328873
2.405621
33.035754 0.1559017
2.475464
64.671932 0.1886348
2.581906
139.156815 0.2231695
2.698703
240.383465 0.2456005
2.775412
N 2 /8
0.4123367 3.298693

Group (G, V )

R(G, V )

(G2 , 7)
(G2 , 14)
(SU(3), 8)

κc (G, V )

15


4

Exact Large-N Painlevé II / Ferrari–Spohn Scaling Law for
SO(N )

We fix our exact Tracy–Widom convention: let q(s) be the Hastings–McLeod solution of
q ′′ (s) = sq(s) + 2q(s)3 with q(s) ∼ Ai(s) as s → +∞, set


F2 (s) := exp −

Z ∞
s


(t − s)q(t) dt ,
2

1
E(s) := exp −
2


Z ∞


q(t) dt ,
s

F1 (s) :=

q

F2 (s) E(s),
(23)

and define the unrescaled symplectic Tracy–Widom distribution
1
F4TW (s) :=

1
F2 (s)
=
F1 (s) +
.
(24)
2
2
F1 (s)
√
In random-matrix normalization, the GSE edge CDF is F4GSE (x) = F4TW ( 2 x); here F1 (s), F2 (s),
and F4TW (s) share the common argument s. By Ferrari and Spohn [12], the Hankel operator
As (x, y) = Ai(x + y + s) on L2 ([0, ∞)) satisfies det(I − As ) = F1 (s) and det(I − A2s ) = F2 (s),
whence
p
F2 (s)
F2 (s)
TW
2F4 (s) − F1 (s) =
=
= det(I + As ) =: F+ (s).
(25)
F1 (s)
E(s)
q

1
F2 (s) E(s) +
E(s)


Lemma 4.1 R(Miura-Transform
Uniqueness for the Maximum of log F+ (s)). Define g(s) :=
R
log F+ (s) = 12 s∞ q(t) dt − 12 s∞ (t − s)q(t)2 dt. Then:
3

(a) g(s) → 0+ as s → +∞ and g(s) ∼ − |s|
24 → −∞ as s → −∞.
(b) g ′ (s) = 12 s∞ q(t)2 dt − q(s) vanishes at a uniqueR critical point s∗ ∈ R, which is the unique
2
∗
′ ∗ 2
∗ 2
∗ 4
global maximizer of g on R and satisfies q(s∗ ) = s∞
∗ q(t) dt = (q (s )) − s q(s ) − q(s ) .
R


′
Proof. The Hastings–McLeod solution
p satisfies q(s) > 0 and q (s) < 0 for all+s ∈ R, with
q(s) ∼ Ai(s) as s → +∞ and q(s) ∼ −s/2 as s → −∞ [19, 31]. Hence g(s) → 0 as s → +∞
3
1
′
and
g(s) ∼ − |s|
24 → −∞ as s → −∞. Differentiating gives g (s) = 2 (I(s) − q(s)), where I(s) :=
R∞
2
′
2
2
4
s q(t) dt satisfies the Tracy–Widom first integral I(s) = (q (s)) − sq(s) − q(s) . To prove
uniqueness of the zero of h(s) := I(s) − q(s), introduce the Miura transform u(s) := q ′ (s) + q(s)2 ,
so h′ (s) = −u(s) and q ′′ = sq + 2q 3 yields

u′ (s) = q ′′ (s) + 2q(s)q ′ (s) = sq(s) + 2q(s) q ′ (s) + q(s)2 = sq(s) + 2q(s)u(s).


√
As s → +∞, q(s) ∼ Ai(s) and q ′ (s) ∼ − s Ai(s), so u(s) < 0 for all sufficiently large
s > 0. If u had a zero on (0, ∞), its largest positive zero s2 > 0 would satisfy u(s2 ) = 0 and
u′ (s2 ) = s2 q(s2 ) > 0, contradicting u(s) < 0 for all s > s2 ; thus u(s) < 0 on (0, ∞). Moreover
u(0) < 0 (if u(0) = 0 then u′ (0) = 0 and u′′ (0) = q(0) > 0, contradicting u < 0 on (0, ∞)). On
(−∞, 0), at any zero s0 < 0 of u, u′ (s0 ) = s0 q(s0 ) < 0, so u crosses 0 at most once on (−∞, 0),
from positive to negative. Since u(s) ∼ −s/2 → +∞ as s → −∞ and u(0) < 0, u has a unique
zero s1 < 0. Consequently, h′ (s) = −u(s) is strictly negative on (−∞, s1 ) and strictly positive
on (s1 , ∞). Because h(s) ∼ s2 /4 → +∞ as s → −∞ and h(s) → 0− as s → +∞, h decreases
strictly from +∞ to h(s1 ) < 0 on (−∞, s1 ) and increases strictly from h(s1 ) < 0 to 0− on
(s1 , ∞). Therefore h has a unique zero s∗ ∈ (−∞, s1 ), with g ′ (s) > 0 for s < s∗ and g ′ (s) < 0
for s > s∗ , proving that s∗ is the unique global maximizer of g on R.
Remark 4.2. Solving g ′ (s) = Tr((I + As )−1 A′s ) = 0 by bisection with Bornemann Nyström
quadrature [7] (m = 100, 120, 150, with |s∗120 − s∗150 | = 7.4 × 10−14 and |CTW,120 − CTW,150 | =
6.0 × 10−15 ) yields s∗ = −1.872928704097, CTW = 0.41233667033004, 8CTW = 3.2986933626403,
and F+ (s∗ ) = 1.51034283836387.
16


Lemma 4.3 (Elementary First-Column Deletion Tail Bound for Involution Plancherel Measures).
2
2
Define p2n (h) := e−h /2 ZSp(n−1) (h) (even N = 2n ≥ 4) and p2n+1 (h) := e−h /2 ZSO(2n+1) (−h)
(odd N = 2n + 1 ≥ 3). Then:
2

|λ|

(a) p2n (h) = e−h /2 λ′ even, ℓ(λ)≤2n−2 h|λ|! f λ is the CDF P(ℓ(λ) ≤ 2n − 2) under the Poissonized fixed-point-free involution Plancherel measure of rate h2 /2, and p2n+1 (h) =
P
|λ|
2
e−h−h /2 ℓ(λ)≤2n h|λ|! f λ is the CDF P(ℓ(λ) ≤ 2n) under the Poissonized general involution
Plancherel measure (fixed points at rate h, 2-cycles at rate h2 /2) [2, Theorem 4.2 and
Corollary 4.3]. In both parities, h 7→ pN (h) is strictly decreasing on (0, ∞).
P

(b) For all h > 0,
1 − p2n (h) ≤

∞
X
h2r
r=n (2r)!

1 − p2n+1 (h) ≤

,

∞
X

hℓ
.
ℓ!
ℓ=2n+1

(26)
N

h
In particular, for every N ≥ 3 and every 0 < h ≤ N/10, 1 − pN (h) ≤ 10
9 N! .

Proof. Part (a) is (18) for even N and [2, Theorem 4.2 and Corollary 4.3] (restated in [3,
Theorem 4.1]) for odd N (independently checked through degree 10 for N = 1, 3, 5, 7 in
certificate C16). Strict monotonicity in h > 0 follows by monotone Poisson coupling in the
symmetric point-configuration model [2]: increasing h1 < h2 superposes an independent non-zero
Poisson process of symmetric pairs (rate (h22 − h21 )/2) and, in the odd-N model, diagonal points
(rate h2 − h1 ), which never decreases ℓ(λ) = LDS(π) and with strictly positive probability creates
a decreasing subsequence of length exceeding 2n (or 2n − 2).
For part (b), let λ be any partition of size m with ℓ(λ) = ℓ ≥ L. Deleting the entire first
column of λ produces a valid partition µ = (λ1 − 1, . . . , λℓ − 1) (dropping trailing zeros) of size
j = m − ℓ; the map λ 7→ (ℓ, µ) is injective, and if every column of λ is even then ℓ is even and
every column of µ remains even. In
any standard Young tableau of shape λ, the ℓ entries of

column 1 are strictly increasing ( m
choices
for their labels, uniquely ordered)
and the remaining
ℓ
m µ
λ
m − ℓ entries form a standard Young tableau of shape µ; hence f ≤ ℓ f . Summing over all
λ with ℓ(λ) ≥ 2n + 1 gives




∞
∞
∞
X
hj X µ  X
hℓ X
hℓ  h+h2 /2
h|λ| λ
f ≤
f =
e
,
|λ|!
ℓ! j=0 j! |µ|=j
ℓ!
ℓ=2n+1
ℓ=2n+1
ℓ(λ)≥2n+1

X

since

µ = I (total number of involutions in S ) has exponential generating function
j
j
2 /2
−h−h
. Multiplying by e
gives the second inequality in (26). Restricting to column-even

P

h+h2 /2

|µ|=j f

e
P
2
partitions (where ℓ = 2r ≥ 2n and |µ|=2k, µ′ even f µ = (2k − 1)!! has EGF eh /2 ) yields the
first inequality in (26). Finally, for 0 < h ≤ N/10, every tail series in (26) is bounded by
hN P∞
10 hN
k
k=0 (h/(N + 1)) ≤ 9 N ! .
N!
Proof of Theorem 1.3. Part (a) is Lemma 4.1. For part (b), the component averages of O(N )
yield
2
2
e−h /2 ZSO(N ) (h) = 2 e−h /2 ZO(N ) (h) − pN (h)
(27)
for both even N = 2n (where O− (2n) ehχ dg = ZSp(n−1) (h)) and odd N = 2n + 1 (where
R
hχ dg = Z
SO(2n+1) (−h)). Denoting Baik–Rains’s α-model (diagonal fixed points)
O− (2n+1) e
and β-model (anti-diagonal/negated points) Poissonized involution generating functions [3,
Section 4, Theorem 4.1] (from [2, Theorem 4.2 and Corollary 4.3]) by Pl□ (t; α) and Pl⊠ (t; β), we
2
⊠
have the exact dictionary e−h /2 ZO(N ) (h) = PN□ (h; 0) for all N , p2n (h) = P2n−2
(h; 0) for even
□
N = 2n, and p2n+1 (h) = P2n (h; 1) for odd N = 2n + 1. By Baik–Rains [3, Proposition 7.3] (see
also [3, Theorem 3.1]), along the scaling 2t = l − x(l/2)1/3 (x ∈ R fixed), Pl□ (t; 0) → F4TW (x),
R

17


Pl⊠ (t; 0) → F1 (x), and Pl□ (t; 1) → F1 (x) as l → ∞ (where [3, Section 2] uses the same F1 and
F4TW normalizations as (25)). Setting t = hN (s) = N2 − 2s ( N2 )1/3 and l ∈ {N, N − 1, N − 2}
gives x = s + O(N −1/3 ); since Pl□ , Pl⊠ are non-increasing in t and F4TW , F1 are continuous, the
O(N −1/3 ) shift drops out and yields, for both parities of N and every fixed s ∈ R,
2

lim e−hN (s) /2 ZO(N ) (hN (s)) = F4TW (s),

lim pN (hN (s)) = F1 (s).

N →∞

(28)

N →∞

Combining (27), (28), and (25) gives pointwise convergence for all s ∈ R:
2

lim e−hN (s) /2 ZSO(N ) (hN (s)) = 2F4TW (s) − F1 (s) = F+ (s) = det(I + As ).

(29)

N →∞

2

2

Lower bound. Evaluating 2N
log(e−h /2 ZSO(N ) (h)) at h = hN (s∗ ) = N2 (1 + O(N −2/3 )) yields
h2
lim inf N 2 (R(SO(N ), N) − 1) ≥ 8 log F+ (s∗ ) = 8CTW .
N →∞

Upper bound and location of h∗ . Fix any ε > 0. By Lemma 4.1(a), choose M > 0 so that
1 − F1 (M ) < ε/400, 2F4TW (−M ) < 21 , and F+ (s) < 1 + ε/400 for |s| ≥ M . Split h ∈ (0, ∞) into
four regions:
2

(i) Deep sub-critical region 0 < h ≤ N/10. By Proposition 2.1, e−h /2 ZO(N ) (h) ≤ 1, so (27)
N

2

h
and Lemma 4.3(b) give e−h /2 ZSO(N ) (h) ≤ 1 + (1 − pN (h)) ≤ 1 + 10
9 N ! . Hence


2N 2
20 N 2 hN −2
20 N 2 (N/10)N −2
2000
−h2 /2
log
e
Z
(h)
≤
≤
=
SO(N
)
2
N
h
9
N!
9
(N/e)
9


e
10

N

N →∞

−−−−→ 0.

(ii) Intermediate sub-critical region N/10 ≤ h ≤ hN (M ). On this interval, 2N 2 /h2 ≤ 200, and
2
monotonicity of pN (Lemma 4.3(a)) gives e−h /2 ZSO(N ) (h) ≤ 2−pN (hN (M )) → 2−F1 (M ) <
2
2
1+ ε/400. Thus for all sufficiently large N , 2N
log(e−h /2 ZSO(N ) (h)) ≤ 200 log(1+ ε/200) <
h2
ε.
2

2

2

k

(h /2)
(iii) Super-critical region h ≥ hN (−M ). By (17), e−h /2 ZO(N ) (h) = e−h /2 ∞
qk ,
k=0
k!
′
where qk := P(ℓ(RSK(π) ) ≤ N ) = P(LIS(π) ≤ N ) for a uniform fixed-point-free involution
π ∈ S2k (whose transposed RSK shape RSK(π)′ has all even rows). Deleting a 2-cycle
cannot increase LIS(π), so qk is non-increasing in k; moreover qk = 1 for 0 ≤ k ≤ N
2
and qk < 1 for all k ≥ N + 1 (matching Corollary 2.2), so d(hd2 /2) (e−h /2 ZO(N ) (h)) =
2

2

k

P

2

(h /2)
e−h /2 ∞
(qk+1 − qk ) < 0. Hence h 7→ e−h /2 ZO(N ) (h) is strictly decreasing on
k=0
k!
(0, ∞). Since pN (h) > 0, (27) gives

P

2

N →∞

2

e−h /2 ZSO(N ) (h) ≤ 2 e−hN (−M ) /2 ZO(N ) (hN (−M )) −−−−→ 2F4TW (−M ) <

1
< 1,
2

2

so log(e−h /2 ZSO(N ) (h)) < 0 identically on [hN (−M ), ∞) for all sufficiently large N .
(iv) Critical Tracy–Widom window h = hN (s), s ∈ [−M, M ]. On [−M, M ], the monotone
2
functions s 7→ e−hN (s) /2 ZO(N ) (hN (s)) and s 7→ pN (hN (s)) converge pointwise to the
continuous limits F4TW (s) and F1 (s). By Pólya’s theorem (Dini’s theorem for monotone
2
functions), e−hN (s) /2 ZSO(N ) (hN (s)) converges uniformly to F+ (s) on [−M, M ]. Since
2
hN (s)2 = N4 (1 + O(M N −2/3 )) uniformly on [−M, M ],
ΛSO(N ) (hN (s))
−1
hN (s)2 /2

!

sup
s∈[−M,M ]

N

2

18

N →∞

−−−−→ 8

max

s∈[−M,M ]

log F+ (s) = 8CTW .


Since ε > 0 was arbitrary, combining (i)–(iv) proves limN →∞ N 2 (R(SO(N ), N) − 1) = 8CTW
and, by uniqueness of s∗ in Lemma 4.1(b), h∗ (SO(N ), N) = hN (s∗ + o(1)).
Finally, for part (c), rewrite the coexistence potential at κc = R−1 as
Φκc (h) =


h2
2
(R(SO(N )) − 1) − log e−h /2 ZSO(N ) (h) .
2

Fix any δ ∈ (0, 1) and ε > 0, and choose M > 0 so that 1 − F1 (M ) < ε. For all sufficiently large
−h2 /2
N , hδ := (1 − δ) N2 ≤ hN (M ) < hmin
∗ (SO(N )), so monotonicity of pN gives e δ ZSO(N ) (hδ ) ≤
2−pN (hN (M )) → 2−F1 (M ) < 1+ε. Hence lim inf N →∞ ∆Φ(SO(N )) ≥ (1−δ)2 CTW −log(1+ε);
letting δ, ε → 0+ yields lim inf ∆Φ ≥ CTW . Conversely, for every h ∈ [0, hN (M )], monotonicity
2
2
2
of e−h /2 ZO(N ) (h) and pN (h) ≤ 1 give e−h /2 ZSO(N ) (h) ≥ 2e−hN (M ) /2 ZO(N ) (hN (M )) − 1 →
2F4TW (M ) − 1 > 1 − ε/2 for M large enough. Choose η > 0 small enough that F+ (s) > 1 on
∗
[s∗ − η, s∗ ] (possible by continuity from F+ (s∗ ) = eCTW > 1). Since hmin
∗ (SO(N )) = hN (s +
o(1)) ≤ hN (s∗ − η) for all large N , uniform convergence on [s∗ − η, M ] where F+ (s) > 1
2
(Lemma 4.1) yields log(e−h /2 ZSO(N ) (h)) ≥ −ε uniformly on [0, hmin
∗ (SO(N ))] for all large N .
Consequently,
max

0≤h≤hmin
∗

Φκc (h) ≤

2
(hmin
∗ )
(R(SO(N )) − 1) + ε = CTW + o(1) + ε.
2

Sending N → ∞ and ε → 0+ establishes limN →∞ ∆Φ(SO(N ), N) = CTW .

5

Non-Perturbative Zd Lattice Deconfinement and 1D Transfer
Operators

5.1

Proof of Theorem 1.4

Proof of Theorem 1.4. (a) Free-energy sandwich. The lower bound fd (κ) ≥ fMF (κ) is the Gibbs
e(u)
variational principle tested on product trial measures ρ⊗Λℓ with ρ(dg) = eu·ϕ̃(g)−Λ
dg. For
P
1
the upper bound, let J be the normalized adjacency operator (Jψ)(x) = 2d
ψ(y)
on
y∼x
1 Pd
d
ˆ
Λℓ = (Z/ℓZ) , with Fourier eigenvalues J(k) = d j=1 cos kj ∈ [−1, 1], and let J+ be the positive
ˆ
semidefinite operator with eigenvalues Jˆ+ (k) = max(J(k),
0) ≥ 0. Since J ≤ J+ , for every
Λ
ℓ
g∈G ,
κ X
κ
κ
ϕ̃(gx ) · ϕ̃(gy ) = ⟨ϕ̃, J ϕ̃⟩ ≤ ⟨ϕ̃, J+ ϕ̃⟩.
2d ⟨x,y⟩
2
2
Applying exact Gaussian Hubbard–Stratonovich with ξ ∼ N (0, κJ+ ⊗ ID ), integrating over
1
2
e
g ∈ GΛℓ first by Fubini’s theorem, and substituting the global envelope Λ
G,V (u) ≤ 2 R∥u∥
yields a Gaussianpintegral that decouples in Fourier modes k ∈ Λ∗ℓ : the k = 0 mode has Jˆ+ (0) = 1
and linear shift |Λℓ | h, while k ̸= 0 modes have zero shift. Thus for all κ < R−1 ,


1
D X
R∥h∥2
log ZΛℓ (κ, h) ≤ −
log 1 − κRJˆ+ (k) +
.
|Λℓ |
2|Λℓ | k∈Λ∗
2(1 − κR)
ℓ

α
Taking ℓ → ∞ gives (13). For α ∈ [0, 1), − log(1 − αu) ≤ 1−α
u on u ∈ [0, 1], and by
ˆ + π1) = −J(k)
ˆ
J(k
symmetry and Cauchy–Schwarz,

dd k
1
Jˆ+ (k)
=
d
(2π)
2
[−π,π]d

Z

dd k
1
ˆ
|J(k)|
≤
d
(2π)
2
[−π,π]d

Z

α
establishing Ud (α) ≤ 4√D2d 1−α
.

19

Z

d
ˆ 2 d k
J(k)
(2π)d

!1/2

1
= √ ,
2 2d

(30)


(b) Two-sided asymptotics and reflection-positivity deconfinement. By Jensen’s inequality on
E[ϕ̃] = 0, fd (κ, 0) ≥ 0. For any translation-invariant Gibbs state µ at (κ, 0) with magnetization
m = Eµ [ϕ̃(g0 )] ∈ RD , convexity of h 7→ fd (κ, h) gives h · m ≤ fd (κ, h) − fd (κ, 0) ≤ fd (κ, h).
Choosing h = tm (t > 0) in (13) and minimizing over t > 0 gives (14).
κ P
κP
2
2
For d ≥ 3 and κ > 0, rewriting HΛℓ (g; κ, 0) as 4d
⟨x,y⟩ ∥ϕ̃(gx ) − ϕ̃(gy )∥ − 2
x∈Λℓ ∥ϕ̃(gx )∥
shows that the model is reflection-positive [13, 4]. By the Gaussian domination infrared bound,
⟨∥ϕ̃(k)∥2 ⟩Λℓ ,κ ≤ κ(1−DJ(k))
for all k ∈ Λ∗ℓ \ {0}. Using Parseval’s identity on the periodic finiteˆ
b

volume derivative 2fΛ′ ℓ (κ) = d1
*

2fΛ′ ℓ (κ) =

j=1 ⟨ϕ̃(0) · ϕ̃(ej )⟩Λℓ ,κ ,

Pd

1 X
ϕ̃(gx )
|Λℓ | x

≤ MΛℓ (κ)2 +

2+

+
Λℓ ,κ

1 X ˆ
b
J(k) ⟨∥ϕ̃(k)∥2 ⟩Λℓ ,κ
|Λℓ | k̸=0

X Jˆ+ (k)

D
.
ˆ
κ|Λℓ | k̸=0 1 − J(k)

ˆ
For d ≥ 3, 1 − J(k)
≍ ∥k∥2 near k = 0 is integrable on [−π, π]d , so the Riemann sums
1 P
ˆ
ˆ
k̸=0 J+ (k)/(1 − J(k)) converge to ϑd as ℓ → ∞ (cutting out a small ball ∥k∥ < δ
|Λℓ |
where the sum is O(δ d−2 ) uniformly in ℓ). Since fΛℓ are convex and converge pointwise
to fd , lim inf ℓ→∞ fΛ′ ℓ (κ) ≥ fd′ (κ−), yielding the first inequality in (15). Since fd (0) = 0 and fd is
convex on [0, ∞), κfd′ (κ−) ≥ fd (κ) ≥ fMF (κ) for all κ > 0, giving the second inequality in (15).
Moreover,
ϑd =

dd k
1
− 1 1{J>0}
= (Id − 1) +
ˆ
ˆ
(2π)d
1 − J(k)
!

Z
[−π,π]d

≤ (Id − 1) +

Z
ˆ
{J<0}

ˆ
(−J(k))

ˆ
−J(k)
dd k
ˆ
ˆ
(2π)d
{J<0}
1 − J(k)

Z

dd k
1
≤ (Id − 1) + √
(2π)d
2 2d

by (30). As d → ∞, Id → 1 and ϑd → 0, so for every κ > R−1 , lim inf d→∞ Md (κ)2 ≥
2fMF (κ)/κ > 0, yielding lim supd→∞ κSSB
(Zd ; G, V ) ≤ R(G, V )−1 for every center-charged pair.
c
(c) Painlevé-driven 3D Z2 center-symmetry breaking (with pure interval proof of 2CTW > ϑ3 ).
For d = 3, Watson’s triple integral [33] in the Glasser–Zucker elliptic-integral form [15] gives
√
√
√
√ √
√
3(18 + 12 2 − 10 3 − 7 6)
,
k∗ = (2 − 3)( 3 − 2);
I3 =
 p
2
AGM 1, 1 − k∗2
monotone arithmetic-geometric mean enclosures in 50-digit outward-rounded mpmath.iv certify
I3 ∈ [1.516386059151977, 1.516386059151979] and ϑ3 ≤ 0.720510205. To prove 2CTW > ϑ3
unconditionally without relying on floating-point Nyström quadrature, fix s0 = −187/100. On
L2 ([0, ∞)), factor the self-adjoint Hankel operator As0 = B1 ◦B2 into two genuine Hilbert–Schmidt
−t and B (t, y) := et Ai′ (t + y + s ): indeed
integral operators
with kernels B1 (x, t) := −1t≥x eRR
2
0
R ∞R ∞ −2t
1
2
2
∥B1 ∥HS = 0 x e dt dx = 4 < ∞, ∥B2 ∥HS = [0,∞)2 e2t Ai′ (t + y + s0 )2 dt dy < ∞ (since
2

3/2

| Ai′ (u)| = O(u1/4 e− 3 u ) as u → +∞), and (B1 B2RR
)(x, y) = − x∞ Ai′ (t + y + sR0 ) dt = Ai(x + y +
s0 ). Hence As0 is trace-class with trace Tr(As0 ) = B1 (x, t)B2 (t, x) dt dx = 0∞ Ai(2x + s0 ) dx
by Fubini’s theorem (cf. [32, 12]). Let µ1 be the largest eigenvalue
of As0 and {µk }k≥2 its
R∞
′′
remaining eigenvalues (in any order). By Ai (u) = u Ai(u) and 0 Ai(u) du = 13 ,
Tr(As0 ) =

1 1
+
6 2

Z 0
s0

Ai(u) du,

R

2
2
1
Tr(A2s0 ) = − s0 Ai′ (s0 )2 + s20 Ai(s0 )2 − Ai(s0 ) Ai′ (s0 ).
3
3
3

Testing against the compactly supported unit vector v(x) = 13 (3 − x)1[0,3] (x) (∥v∥L2 = 1)
R
3
gives the exact Rayleigh lower bound µ1 ≥ α := ⟨v, As0 v⟩ = 19 03 (9u − 3u2 + u6 ) Ai(u +
20


s0 ) du + 19

R 6 (6−u)3

2
2
2
2
2
2
k≥2 µk = Tr(As0 ) − µ1 ≤ Tr(As0 ) − α =: ρ and
µ2
µ2
|µk | ≤ ρ < 1 for all k ≥ 2. Since log(1+µ)−µ ≥ − 2(1−ρ) on [−ρ, ρ] and µ 7→ log(1+µ)−µ+ 2(1−ρ)
3

6

Ai(u + s0 ) du > 0, whence

P

is strictly increasing on [0, ∞),

CTW ≥ log det(I + As0 ) ≥ Tr(As0 ) − α + log(1 + α) −

Tr(A2s0 ) − α2
.
2(1 − ρ)

Evaluating the Borwein–Borwein AGM enclosure of Γ(1/3) [8] and term-by-term Airy power
series in 50-digit outward-rounded mpmath.iv (implemented in hp_certify.py, routine
certify_iv_3d_ssb_and_painleve) certifies α ∈ [0.717334, 0.717335], ρ ≤ 0.153420, and
2CTW ≥ 2 log det(I + As0 ) ≥ 0.8195717 > 0.7205103 ≥ ϑ3 .
SO(2n)

For (SO(2n), 2n) (D = 1, −I2n 7→ −1), evaluating fMF

2

(1) = suph>0 log(e−h /2 ZSO(2n) (h))

SO(2n)

at h = h2n (s0 ) via (29) gives lim inf n→∞ 2fMF (1) ≥ 2 log F+ (s0 ) = 2 log det(I + As0 ) ≥
SO(2n)
0.8195717 > ϑ3 (and indeed limn→∞ 2fMF (1) = 2CTW by the four-region argument of
SO(2n)
Theorem 1.3). By continuity of fMF (κ), for all sufficiently large n there exists κ < 1
SO(2n)
with 2fMF (κ) > ϑ3 , proving κSSB
(Z3 ; SO(2n), 2n) < 1. For n = 2, 3, 4, 50-digit outwardc
rounded mpmath.iv evaluation at rational witnesses h = 276/100, 393/100, 508/100 certifies
κSSB
≤ 0.978003, 0.989932, 0.994234 (all strictly below 1; Table 3).
c
(d) High-dimensional first-order coexistence. Let Ω := ϕ̃G,V (G) ⊂ RD (compact with
e ∗ (m) := sup
e
∥ϕ̃∥ ≤ Rmax ), let Λ
u∈RD {u · m − ΛG,V (u)} be the Legendre dual, and define the
BC
e ∗ (m) − κ ∥m∥2 , whose global minimum equals
Biskup–Chayes mean-field free energy Φκ (m) := Λ
2
−fMF (κ). Let K⋆ (κ, 0) := ∂fd (κ, 0) ⊂ R × RD denote the compact convex subdifferential of the
convex free energy (κ, h) 7→ fd (κ, h) at (κ, 0), consisting of pairs [e, m] with fd (κ + ∆κ, ∆h) −
fd (κ, 0) ≥ e ∆κ + m · ∆h, and let M⋆ (κ, 0) be the set of m⋆ for which [e⋆ , m⋆ ] ∈ ext K⋆ (κ, 0) for
some e⋆ . For any simple (G, V ) ∼
̸ (Sp(n), 2n), let ρb ∈ (0, ρmin
=
∗ ) and mb = ρb /κc > 0 be as in
e ∗ (m) at
Theorem 1.2(a). For every m ∈ conv(Ω) with ∥m∥ = mb , testing the supremum in Λ
u = ρb m/∥m∥ and applying Lemma 3.1 yields
e
ΦBC
κc (m) ≥ ρb mb − ΛG,V (ρb e1 ) −

ρ2
κc 2
e
mb = b − Λ
G,V (ρb e1 ) = ∆Φ(G, V ) > 0.
2
2κc

By continuity in κ and compactness, there exist δ, η0 > 0 such that ΦBC
κ (m) + fMF (κ) ≥
1
∆Φ(G,
V
)
uniformly
on
[κ
−
δ,
κ
+
δ]
whenever
|∥m∥
−
m
|
≤
η
.
By
Biskup–Chayes [5,
c
c
0
b
2
Section 1.4 (Main Theorem, Corollary 1.2, Key Estimate) and Section 3.2 (Lemma 3.3 with
Eq. (3.30) in its proof, and Corollary 3.4)] (referring to the numbering of arXiv:math/0207242),
for every extreme point [e⋆ , m⋆ ] ∈ ext K⋆ (κ, 0) on Zd (d ≥ 3), the Zd -translation- and rotationinvariant Gibbs state νκ,0 constructed in Lemma 3.3 (Eq. (3.30)) and used in Corollary 3.4 and
the Key Estimate realizes both the energy-density coordinate and magnetization of [e⋆ , m⋆ ];
with our convention (11) summing each nearest-neighbor bond once with coefficient κ/(2d), this
reads 2e⋆ = ⟨ϕ̃(0) · ϕ̃(e1 )⟩νκ,0 and m⋆ = ⟨ϕ̃(0)⟩νκ,0 (whereas Eq. (3.30) of [5] absorbs the factor 2
into its definition of e⋆ ), and satisfies both
ΦBC
κ (m⋆ ) + fMF (κ) ≤
where I˜d :=

2
κDRmax
I˜d ,
2

2
0 ≤ 2e⋆ − ∥m⋆ ∥2 ≤ DRmax
I˜d ,

ˆ 2 dd k
J(k)
1
= Id − 1 = 2d
(1 + o(1)). Choose d0 (G, V ) so large that for
[−π,π]d 1−J(k)
ˆ
(2π)d
2
all d ≥ d0 (G, V ): (i) (κc + δ) DR2max I˜d < min{ 12 ∆Φ(G, V ), 2δ (m2+ − m2b )}, which forbids any

R

m⋆ ∈ M⋆ (κ, 0) from lying in |∥m∥ − mb | ≤ η0 for κ ∈ [κc − δ, κc + δ], and at κc + δ forces
δ
δ 2
BC
2
∥m⋆ ∥ > mb + η0 (since for all ∥m∥ ≤ mb , ΦBC
κc +δ (m) = Φκc (m) − 2 ∥m∥ ≥ − 2 mb while
21


δ
′ (κ +)δ = δ m2 , giving ΦBC (m) + f
2
2
fMF (κc + δ) ≥ fMF
c
MF (κc + δ) ≥ 2 (m+ − mb ) > 0); (ii) at
κc +δ
2 +
2
κc − δ < R−1 , (14) forces ∥m⋆ ∥ < mb − η0 ; and (iii) DRmax
I˜d < 2mb η0 . Setting elo := m2b + η02
2
2
and ehi := mb + 2mb η0 + η0 , every extreme point [e⋆ , m⋆ ] ∈ ext K⋆ (κ, 0) for κ ∈ [κc − δ, κc + δ]
satisfies either ∥m⋆ ∥ < mb − η0 and 2e⋆ < (mb − η0 )2 + 2mb η0 = elo , or ∥m⋆ ∥ > mb + η0 and
2e⋆ > (mb + η0 )2 = ehi . Define

A− := κ ∈ [κc − δ, κc + δ] : ∃ [e, m] ∈ K⋆ (κ, 0) with 2e ≤ elo ,


A+ := κ ∈ [κc − δ, κc + δ] : ∃ [e, m] ∈ K⋆ (κ, 0) with 2e ≥ ehi .


Both A− and A+ are non-empty (κc − δ ∈ A− , κc + δ ∈ A+ ), closed (by upper hemicontinuity
of the compact-valued convex subdifferential κ 7→ K⋆ (κ, 0), without needing extremality to
be preserved under limits), and cover [κc − δ, κc + δ] (since ext K⋆ (κ, 0) ̸= ∅ at every κ). By
connectedness, there exists κt (d; G, V ) ∈ A− ∩ A+ . At κt , K⋆ (κt , 0) contains pairs with 2e− ≤ elo
and 2e+ ≥ ehi , giving the strict energy-density jump 2fd′ (κt +)−2fd′ (κt −) ≥ ehi −elo = 2mb η0 > 0;
moreover, by the Krein–Milman theorem, since convex combinations of extreme points with
2e⋆ ≥ ehi (resp. ≤ elo ) cannot achieve 2e ≤ elo (resp. ≥ ehi ), ext K⋆ (κt , 0) must contain both a
(1)
low-magnetization extreme point (∥m⋆ ∥ < mb − η0 ) and a high-magnetization extreme point
(2)
(∥m⋆ ∥ > mb + η0 ), realized by distinct translation- and rotation-invariant Gibbs states. Since
δ > 0 may be taken arbitrarily small as d → ∞, κt (d; G, V ) → R(G, V )−1 .

Table 3: Certified Z3 effective Polyakov-loop sufficient spontaneous center-symmetry breaking
upper bounds κSSB
3 (G, V ) from Theorem 1.4(b)–(c) for strictly center-charged representations
(ωV (z) ̸= 1, where ⟨ϕ̃(g0 )⟩Λℓ ,κ = 0 on every finite periodic box). Every entry in the κSSB
column
3
is an outward-rounded-up 50-digit mpmath.iv upper bound at an explicit rational witness h
using the pure AGM enclosure ϑ3 ≤ 0.720510205 (certify_iv_3d_ssb_and_painleve() in
hp_certify.py, executed in CI). For n = 2, 3, 4 and all sufficiently large n (Theorem 1.4(c)),
SO(2n) breaks Z2 center symmetry strictly below κsp = 1.
Center-charged (G, V )

Center action

D

κMF
c (G, V )

κSSB
(mpmath.iv u.b.)
3

Ratio κSSB
/κMF
c
3

(SO(4), 4)
(SO(6), 6)
(SO(8), 8)
(SU(3), 3)
(SU(4), 4)
(Sp(3), 6)
(Sp(2), 4)
(SU(2), 2)

Z2 (−I 7→ −1)
Z2 (−I 7→ −1)
Z2 (−I 7→ −1)
Z3 (e2πi/3 )
Z4 (i)
Z2 (−I 7→ −1)
Z2 (−I 7→ −1)
Z2 (−I 7→ −1)

1
1
1
2
2
1
1
1

0.875045
0.940620
0.964961
0.805622
0.895875
1.000000
1.000000
1.000000

0.978003 < 1
0.989932 < 1
0.994234 < 1
1.014315
1.019076
1.094320
1.194400
1.619973

1.1177
1.0524
1.0303
1.2590
1.1375
1.0943
1.1944
1.6200

Remark 5.1 (Centerless Groups in d = 3). For centerless pairs such as (G2 , 7), (SO(3), 3),
and (SO(5), 5), all moments Mk = dim(V ⊗k )G are non-negative with M3 > 0 or M5 > 0, so
⟨ϕ̃(g0 )⟩Λℓ ,κ > 0 for every κ > 0. Thus M3 (κ)2 > 0 does not signify symmetry breaking for these
groups; instead, (15) provides an explicit macroscopic lower bound on the squared Polyakov-loop
expectation once 2fMF (κ) > ϑ3 (occurring numerically, non-interval-certified, at κ ≈ 0.6256
for (G2 , 7), 0.9619 for (SO(3), 3), and 0.9857 for (SO(5), 5)), while true phase coexistence is
characterized by energy-density discontinuity (Theorem 1.4(d)).

22


5.2

Proof of Theorem 1.5

Proof of Theorem 1.5. Expanding the continuous symmetric kernel Kκ (g, h) = eκ Re(χV (g)χV (h)) ,
we obtain
Kκ (g, h) =

 ∞ m
X κ



χV (g)m χV (h)m ,


m!

V ∼
= V ∗,

X (κ/2)a+b


b
a

a χ (h)b ,

χ
(g)
χ
(g)
χ
(h)
V
V
V
V


a! b!

V ̸∼
= V ∗.

m=0
∞

a,b=0

Every term is a non-negative multiple of a rank-1 positive operator |ψ⟩⟨ψ|, so Tκ ≥ 0 is compact,
self-adjoint, and trace-class, with Mercer trace
Tr(Tκ ) =

Z

κ|χV (g)|2

e
G

Z
∞
X
κm

dg =

m!
m=0

|χV (g)|2m dg.

G

[
Center translation invariance |ωV (z)|2 = 1 yields block-diagonalization over q ∈ Z(G).
P
m
∞
∗
−1/2
(a) and (b). For V ∼
= m=0 κm! (2m − 1)!!
= V , the Gaussian Mehler trace is (1 − 2κ)
(κ
∈ (0, 1/2)). By Proposition 2.1, for (Sp(n), 2n) and (O(N ), N), every moment satisfies
R
2m
χ
Tr(Tκ ) < (1 − 2κ)−1/2 .
G V dg ≤ (2m − 1)!! with strict inequality for m ≥ r + 1, proving
P
∞
For
(U(N ), N), the complex Gaussian Mehler trace is (1 − κ)−1 = m=0 κm (κ ∈ (0, 1)), and
R
2m dg = P
λ 2
|λ|=m, ℓ(λ)≤N (f ) ≤ m! with strict inequality for m ≥ N + 1, proving
U(N ) |χN |
Tr(Tκ ) < (1 − κ)−1 . Conversely, whenever ∥V ⊗ V ∥22 ≥ 4 (V ∼
̸ V ∗ ),
= V ∗ ) or ∥V ⊗ V ∗ ∥22 ≥ 3 (V ∼
=
2
the κ /2 coefficient of Tr(Tκ ) strictly exceeds that of the Gaussian Mehler trace.
(c) L = 1 degeneracy versus
L ≥ 2 excess. RFor SU(N ) vs. U(N ), phase invariance
R
|χN (eiθ g)|2 = |χN (g)|2 gives SU(N ) |χN |2m dg = U(N ) |χN |2m dg for all m ≥ 0, proving
SU(N )

Tr(Tκ

U(N )

) = Tr(Tκ


Tr (Tκ )

L


) for all κ > 0. For any periodic ring length L ≥ 2 (both even and odd),
L
Y

κ
κ
=
exp χN (gj )χN (gj+1 ) + χN (gj )χN (gj+1 ) dg1 · · · dgL .
L
2
2
G j=1
Z


Expanding
every bond exponential produces a sum of products of single-site integrals
QL R
aj
bj
χ
χ
j=1 G N N dg with non-negative coefficients. Every term in U(N ) (aj = bj for all j) equals
the corresponding SU(N ) term, while every remaining SU(N ) term is non-negative. Taking the N th power of the single bond (1, 2) term κ2 χN (g1 )χN (g2 ) and the 0-th power of all other bonds yields
N

N

N

(κ/2)
N
the strictly positive contribution (κ/2)
SU(N ) χN (g1 ) dg1 SU(N ) χN (g2 ) dg2 =
N!
N!
every L ≥ 2. At L = 2 (two parallel bonds between g1 and g2 , doubling κ to 2κ),


Tr (Tκ )

2


=

ZZ

R

R

κχN (g)χN (h)+κχN (g)χN (h)

e
G2

dg dh =

Z
∞
X
κa+b
a,b=0

a! b!

G

> 0 for

2

χaN χN b dg ,
N

whose leading SU(N ) − U(N ) excess occurs at (a, b) = (N, 0) and (0, N ), equal to 2κ
N! .
Analogously, for odd orthogonal groups SO(2n + 1) (n ≥ 1, including SO(3)), −I2n+1 ∈
SO(2n+1)
O(2n+1)
O− (2n + 1) negates χ2n+1 without altering χ22n+1 , so Tr(Tκ
) = Tr(Tκ
) at L = 1.
For any L ≥ 2, taking the (2n + 1)-th power on a single bond (1, 2) produces the strictly positive
κ2n+1 R
κ2n+1
2
excess (2n+1)!
( SO(2n+1) χ2n+1
2n+1 dg) = (2n+1)! > 0. At L = 2 (two parallel bonds between g1 and
g2 , giving kernel e2κχ(g)χ(h) with no factor 1/2),


Tr

(TκSO(2n+1) )2


− Tr

(TκO(2n+1) )2


∞
X
(2κ)2m+1

=
=

(2m + 1)!

m=0
22n+1 κ2n+1

4 5
yielding e.g. 43 κ3 for SO(3) and 15
κ for SO(5).

23

(2n + 1)!

Z
SO(2n+1)

+ O(κ2n+3 ),

!2

χ2m+1
2n+1 dg


6

Four-Layer Machine Verification and Honest Scope

6.1

Four-Layer Independent Verification

All algebraic, combinatorial, representation-theoretic, and numerical computations in this
paper are independently verifiable across four layers in the public MIT repository https:
//github.com/lluiseriksson/polyakov-killing-cartan-rigidity:
1. Zero-float exact-Q algebraic certifier (src/verify_zero_float.py, AST=(0,0,0)):
Self-audits its own AST for zero float literals, zero float conversions, and zero floating-point
imports, then executes 20 exact certificates (C01–C16, including sub-certificates C06b and
C10b–C10d): Bessel-determinant cumulants for Sp(1..4), U(1..4), O(1..5), SO(3..6), SU(3..5);
Hook-Length RSK partition positivity through degree 10; first-principles Cartan-matrix
+ Freudenthal + Brauer–Klimyk tensor-square decompositions and exact cumulants for
G2 (7, 14), F4 (26), E6 (27), E7 (56), E8 (248), Spin(7)(8), Spin(9)(16), Spin(10)(16); all
1039/4000 , 43 > e1166/2000 ,
five certified rational spectral-isolation gaps ( 53 > e1021/2000 , 83
64 > e
24
127
1119/4000 , 1415 > e1351/2000 ); non-circular RSK vs. Bessel parity identities; exact L = 1
>
e
96
720
and L = 2 transfer-trace series for SU(3..5) and SO(3, 5); multicritical Rushbrooke/Widom
laws; and the odd-N general-involution identity (C16) for SO(1, 3, 5, 7) through degree 10.
2. Strict test suite (pytest -W error): 11/11 tests pass with zero warnings.
3. Pure Init-only Lean 4.36.0 discrete algebraic skeleton (lean/PolyakovRigidity.
lean): 34 machine-checked theorems (all 34 audited in lean/AuditAxioms.lean) compiling cleanly under lake build and strict warning-as-error checking, with zero external dependencies, zero sorry, zero Classical.choice, and all axioms strictly within
{propext, Quot.sound} (16 zero-axiom kernel proofs). To be completely candid about scope,
this Lean module formalizes the discrete combinatorial, integer, and rational-arithmetic core
of the proofs (multiplicity sum-of-squares floors, exceptional Lie codimension inequalities,
degree-10 rational Taylor gap certificates, SO(N )/SU(N ) cumulant and SO(3, 5) L = 2 excess identities, abstract RSK partial-sum deficit monotonicity, Rushbrooke/Widom rational
identities, and the algebraic steps of the variational and convexity-infrared inequalities);
continuous Lie groups, Haar integrals, Painlevé II analysis, and reflection positivity are
proved analytically in Sections 2–5.
4. Interval and high-precision numerical verifier (src/hp_certify.py): Provides
50-digit outward-rounded mpmath.iv certificates (executed directly in CI) verifying
R(SU(N )) > 2 log(5/3) (3 ≤ N ≤ 8), R(SO(N )) > 2 log(5/3) (3 ≤ N ≤ 10), the
pure AGM Watson bound ϑ3 ≤ 0.720510205, the Rayleigh-trace Painlevé II lower bound
2CTW ≥ 0.8195717 > ϑ3 , and all eight outward-rounded-up 3D SSB bounds in Table 3,
together with 35–65 digit mpmath optimization and 2D Weyl quadrature for Table 2 and
m = 100, 120, 150 Bornemann Nyström root-finding of Tr((I + As )−1 A′s ) = 0 (agreeing to
7.4 × 10−14 for s∗ and 6.0 × 10−15 for CTW ).

6.2

Honest Scope and Relation to Full 3 + 1D Lattice Yang–Mills

Our theorems are completely unconditional for the single-character effective Polyakov-loop
models (5) and (11), which represent the leading single-character nearest-neighbor truncation of
the βs = 0 strong-spatial-coupling effective Polyakov-loop action of (d + 1)-dimensional finitetemperature lattice Yang–Mills theory [26, 23]. Two physical caveats merit explicit emphasis:
• Heuristic comparison with 3 + 1D Sp(2) and Sp(3) Yang–Mills [21]: Theorem 1.1 proves that
the pure fundamental effective Polyakov-loop model (Sp(n), 2n) is strictly sub-Gaussian and
has a continuous transition with vanishing quartic cumulant κ4 (Sp(n), 2n) = 0 for every
n ≥ 2 (in contrast to κ4 (SU(2), 2) = −1 < 0). In full 3 + 1D Yang–Mills at finite spatial
24


coupling βs > 0, integrating out spatial plaquettes generates additional higher-representation
Polyakov-loop couplings (such as Λ20 (2n) and Adj(Sp(n)) = Sym2 (2n), all of which lie in
Tiers I–III with R > 1). Heuristically, the marginal vanishing of κ4 at n ≥ 2 makes
(Sp(n), 2n) far more susceptible than SU(2) to being tipped into a first-order transition
by higher-representation effective couplings, offering a plausible representation-theoretic
mechanism behind the numerical n = 1 versus n ≥ 2 flip observed in [21], though proving
this rigorously for the full 3 + 1D Yang–Mills path integral remains open.
• Dimension threshold in Theorem 1.4(d): While Theorem 1.4(c) establishes unconditional
3D spontaneous Z2 center-symmetry breaking below κsp = 1 for SO(2n) at n = 2, 3, 4 and
all sufficiently large n, proving true non-differentiability (first-order Gibbs-state coexistence)
specifically at d = 3 rather than d ≥ d0 (G, V ) via Biskup–Chayes theory remains an open
quantitative problem.

Acknowledgments and AI-Assistance Disclosure
The author thanks the open-source Lean 4 and Python scientific computing communities. Mathematical exploration, symbolic and numerical scripting, Lean 4 formalization, and manuscript
drafting were assisted by AI research tooling (Google Antigravity); all proofs, zero-float algebraic certificates, interval enclosures, and Lean 4 kernel checks have been independently
machine-verified.

References
[1] J. Arbel, O. Marchal, and H. D. Nguyen, On strict sub-Gaussianity, optimal proxy variance
and symmetry for bounded random variables, ESAIM Probab. Stat. 24 (2020), 39–55.
[2] J. Baik and E. M. Rains, Algebraic aspects of increasing subsequences, Duke Math. J. 109
(2001), no. 1, 1–65.
[3] J. Baik and E. M. Rains, The asymptotics of monotone subsequences of involutions, Duke
Math. J. 109 (2001), no. 2, 205–281.
[4] M. Biskup, Reflection positivity and phase transitions in lattice spin models, in Methods of
Contemporary Mathematical Statistical Physics, Lecture Notes in Math. 1970, Springer,
2009, pp. 1–86.
[5] M. Biskup and L. Chayes, Rigorous analysis of discontinuous phase transitions via mean-field
bounds, Commun. Math. Phys. 238 (2003), 53–93.
[6] S. G. Bobkov, G. P. Chistyakov, and F. Götze, Strictly subgaussian probability distributions,
Electron. J. Probab. 29 (2024), Paper No. 62.
[7] F. Bornemann, On the numerical evaluation of Fredholm determinants, Math. Comp. 79
(2010), 871–915.
[8] J. M. Borwein and P. B. Borwein, Pi and the AGM: A Study in Analytic Number Theory
and Computational Complexity, Wiley, New York, 1987.
[9] V. V. Buldygin and Yu. V. Kozachenko, Metric Characterization of Random Variables and
Random Processes, Translations of Mathematical Monographs 188, AMS, 2000.
[10] P. H. Damgaard and A. Patkós, Analytic results for the effective theory of thermal Polyakov
loops, Phys. Lett. B 172 (1986), 369–376.

25


[11] P. Diaconis and M. Shahshahani, On the eigenvalues of random matrices, J. Appl. Probab.
31A (1994), 49–62.
[12] P. L. Ferrari and H. Spohn, A determinantal formula for the GOE Tracy–Widom distribution,
J. Phys. A 38 (2005), L557–L561.
[13] J. Fröhlich, B. Simon, and T. Spencer, Infrared bounds, phase transitions and continuous
symmetry breaking, Commun. Math. Phys. 50 (1976), 79–95.
[14] I. M. Gessel, Symmetric functions and P-recursiveness, J. Combin. Theory Ser. A 53 (1990),
257–285.
[15] M. L. Glasser and I. J. Zucker, Extended Watson integrals for the cubic lattices, Proc. Natl.
Acad. Sci. USA 74 (1977), 1800–1801.
[16] F. Green and F. Karsch, Mean field analysis of SU(N ) deconfining transitions in the presence
of dynamical quarks, Nucl. Phys. B 238 (1984), 297–306.
[17] M. Gross and J. F. Wheater, On the order of the SU(N ) deconfinement phase transition,
Nucl. Phys. B 240 (1984), 253–269.
[18] R. M. Guralnick and P. H. Tiep, Decompositions of small tensor powers and Larsen’s
conjecture, Represent. Theory 9 (2005), 138–208.
[19] S. P. Hastings and J. B. McLeod, A boundary value problem associated with the second
Painlevé transcendent and the Korteweg–de Vries equation, Arch. Rational Mech. Anal. 73
(1980), 31–51.
[20] K. Holland, P. Minkowski, M. Pepe, and U.-J. Wiese, Exceptional confinement in G(2)
gauge theory, Nucl. Phys. B 668 (2003), 207–236.
[21] K. Holland, M. Pepe, and U.-J. Wiese, The deconfinement phase transition of Sp(2) and
Sp(3) Yang–Mills theories in 2 + 1 and 3 + 1 dimensions, Nucl. Phys. B 694 (2004), 35–58.
[22] N. M. Katz, Moments, Monodromy, and Perversity: A Diophantine Perspective, Annals of
Mathematics Studies 159, Princeton Univ. Press, 2005.
[23] J. Langelage, S. Lottini, and O. Philipsen, Centre symmetric 3d effective actions for thermal
SU(N ) Yang–Mills from strong coupling series, JHEP 02 (2011), 057.
[24] M. Larsen, Maximality of Galois actions for compatible systems, Duke Math. J. 80 (1995),
601–630; see also N. M. Katz, Larsen’s alternative, moments, and the monodromy of
Lefschetz pencils, in Contributions to Automorphic Forms, Geometry, and Number Theory,
Johns Hopkins Univ. Press, 2004, pp. 521–560.
[25] M. Pepe and U.-J. Wiese, Exceptional deconfinement in G(2) gauge theory, Nucl. Phys. B
768 (2007), 21–37.
[26] J. Polónyi and K. Szlachányi, Phase transition from strong-coupling expansion, Phys. Lett.
B 110 (1982), 395–398.
[27] A. M. Polyakov, Thermal properties of gauge fields and quark liberation, Phys. Lett. B 72
(1978), 477–480.
[28] E. M. Rains, Increasing subsequences and the classical groups, Electron. J. Combin. 5 (1998),
#R12.

26


[29] L. Susskind, Lattice models of quark confinement at high temperature, Phys. Rev. D 20
(1979), 2610–2618.
[30] B. Svetitsky and L. G. Yaffe, Critical behavior at finite-temperature confinement transitions,
Nucl. Phys. B 210 (1982), 423–447.
[31] C. A. Tracy and H. Widom, Level-spacing distributions and the Airy kernel, Commun. Math.
Phys. 159 (1994), 151–174.
[32] C. A. Tracy and H. Widom, On orthogonal and symplectic matrix ensembles, Commun.
Math. Phys. 177 (1996), 727–754.
[33] G. N. Watson, Three triple integrals, Quart. J. Math. Oxford Ser. 10 (1939), 266–276.
[34] H. Weyl, The Classical Groups: Their Invariants and Representations, Princeton Univ.
Press, 1939.

27
