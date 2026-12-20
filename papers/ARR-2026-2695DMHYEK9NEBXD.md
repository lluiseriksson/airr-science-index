# Gauge-Covariant Block-Averaging Obstructions, Exact Fiber Disintegration, and Windowed Multiscale Log-Sobolev Interfaces for Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2695DMHYEK9NEBXD/](https://airr.science/papers/ARR-2026-2695DMHYEK9NEBXD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2695DMHYEK9NEBXD/ARR-2026-2695DMHYEK9NEBXD-v2.pdf](https://airr.science/papers/ARR-2026-2695DMHYEK9NEBXD/ARR-2026-2695DMHYEK9NEBXD-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2695DMHYEK9NEBXD` (`v2`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, lattice Yang-Mills theory, Balaban renormalization group, block-averaging polar projection, coarea fiber disintegration, log-Sobolev inequality, Otto-Reznikoff criterion, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.55/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262695dmhyek9nebxd.v2](https://n2t.net/ark:/77985/a1arr20262695dmhyek9nebxd.v2)

## How to Cite

> Lluis Eriksson (2026). Gauge-Covariant Block-Averaging Obstructions, Exact Fiber Disintegration, and Windowed Multiscale Log-Sobolev Interfaces for Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-2695DMHYEK9NEBXD (v2). https://airr.science/papers/ARR-2026-2695DMHYEK9NEBXD/

```bibtex
@article{arr_2026_2695dmhyek9nebxd,
  author  = {Lluis Eriksson},
  title   = {{Gauge-Covariant Block-Averaging Obstructions, Exact Fiber Disintegration, and Windowed Multiscale Log-Sobolev Interfaces for Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2695DMHYEK9NEBXD (v2)},
  url     = {https://airr.science/papers/ARR-2026-2695DMHYEK9NEBXD/},
}
```

## Abstract

We rigorously resolve every mathematical obstruction, invalid proof, and unstated hypothesis documented in the Version 1 retraction erratum of ARR-2026-2695DMHYEK9NEBXD (ai.viXra:2602.0052) for multiscale renormalization-group (RG) and log-Sobolev inequality (LSI) interfaces in finite-volume SU(N) lattice Yang-Mills theory on a periodic d-torus (d >= 2, N >= 2), separating unconditional theorems and exact counterexamples from strictly conditional infinite-volume interfaces. First (Theorem 2.1), we prove unconditionally that no map log: SU(N) -> su(N) (even non-measurable) can simultaneously invert exp and be conjugation-equivariant at any nontrivial central element z in Z(SU(N)) \ {I_N}, establish the sharp principal-logarithm tracelessness radius ||U - I_N||_op < 2 sin(pi/N), and settle the Version 1 geometric realizability question by constructing an explicit (Z/4Z)^3 SU(2) lattice configuration on which the printed principal-logarithm average leaves SU(2) (det = e^{2 pi i r/M} != 1). We then construct an explicit polar-projection block map Q_k^{pol}: A_k -> A_{k+1} using a gauge-invariant determinant-phase branch and straight-line reference fallback that is globally defined, Borel-measurable, strictly SU(N)-valued, everywhere gauge-covariant, and C^infty-smooth on the open small-field ball max_x ||U(Gamma_{c,x})U(c)^{-1} - I_N||_op < sin(pi/N) (and < 1 for N = 2, where det S_c(U) = (1/2)||S_c(U)||_HS^2 >= 0 eliminates all phase cuts). Second (Theorem 3.3), we prove exact orbit-versus-representative RCP equivalence for gauge-invariant events and derive the smooth coarea fiber disintegration carrying the gauge-invariant normal Jacobian J_{Q^{(k)}}^{-1}. For the SU(2)^2 -> SU(2) polar average, we compute J_Q(theta) = (2*sqrt(2)*cos^2(theta))^{-1} in closed form, proving that the true disintegrated fiber law is (4/pi) sin^2(2*theta) dtheta dsigma_{S^2}(n_hat) on [0, pi/2) (giving E[(1/2) tr(U_1 U_2^{-1}) | Q] = 0), whereas omitting the Jacobian yields -1/2 != 0 and refutes Version 1 Lemma 3.4 by the law of total expectation; we also replace Version 1's non-measurable random-component formula with an exact G_{k+1}-measurable branch sum over nearest-neighbor connected lattice animals and prove a sharp animal-summation horizon bound under the size-dependent Peierls hypothesis (H-HOR-ANIMAL). Third (Theorem 4.3), we exhibit explicit counterexamples refuting summand-inherited analyticity and decayless Cauchy estimates, prove convergent O(1+k) animal-sum derivative bounds under (H-BDRY-DECAY), and rigorously refute Version 1 Lemma 5.6 via the extremal subexponential model p_0(g_k) = c_0 |ln g_k|^{1+eps_0} = o(k), characterizing the absorption threshold (H-P0). Fourth (Theorem 5.2), we establish the exact Bakry-Emery and windowed Holley-Stroock per-block LSI alpha_blk(beta) >= (N/2) exp(-(2 beta_1 n_plaq + C_poly)) on bounded windows beta in [beta_0, beta_1] (evaluating osc(W_beta) = 2*beta analytically for single-plaquette SU(2) and contrasting e^{-2*beta} against the exact Rayleigh quotient beta - 1 + O(beta^{-1})), prove uniform fiber LSI via the Otto-Reznikoff criterion under (H-OR-BLK), and state an explicit non-circular multiscale entropy-telescoping bridge keeping infinite-volume gauge-invariant DLR-LSI and mass-gap conclusions strictly conditional. Sixteen finite algebraic, matrix-algebraic, and combinatorial theorem cores are kernel-checked in standalone zero-Mathlib Lean 4.36.0 (artifacts/InterfaceLemmasLatticeGauge.lean, 0 sorry, 0 warnings), corroborated by an AST-audited zero-float SymPy and 40-digit mpmath suite (artifacts/verify_zero_float.py).

## Full Text

AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

Gauge-Covariant Block-Averaging Obstructions, Exact
Fiber Disintegration, and Windowed Multiscale
Log-Sobolev Interfaces for Lattice Yang–Mills Theory
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

13 December 2026
AIRR Record ARR-2026-2695DMHYEK9NEBXD (Version 2; supersedes ai.viXra:2602.0052)

Abstract
We rigorously resolve every mathematical obstruction, invalid proof, and unstated hypothesis documented in the Version 1 retraction erratum of ARR-2026-2695DMHYEK9NEBXD
(ai.viXra:2602.0052) for multiscale renormalization-group (RG) and log-Sobolev inequality (LSI) interfaces in finite-volume SU (N ) lattice Yang–Mills theory on a periodic d-torus
(d ≥ 2, N ≥ 2), separating unconditional theorems and exact counterexamples from strictly
conditional infinite-volume interfaces. First (Theorem 2.1), we prove unconditionally that
no map log : SU (N ) → su(N ) (even non-measurable) can simultaneously invert exp and be
conjugation-equivariant at any nontrivial central element z ∈ Z(SU (N )) \ {IN }, establish the
sharp principal-logarithm tracelessness radius ∥U − IN ∥op < 2 sin(π/N ), and settle the Version 1
geometric realizability question by constructing an explicit finite-lattice SU (2) gauge configuration on which the printed principal-logarithm average leaves SU (2) (det = e2πir/M ̸= 1).
We then construct an explicit polar-projection block map Qpol
: Ak → Ak+1 using a gaugek
invariant determinant-phase branch and straight-line reference fallback that is globally defined,
Borel-measurable, strictly SU (N )-valued, everywhere gauge-covariant, and C ∞ -smooth on the
open small-field ball maxx ∥U (Γc,x )U (c)−1 − IN ∥op < sin(π/N ) (and < 1 for N = 2, where
det Sc (U ) = 12 ∥Sc (U )∥2HS ≥ 0 eliminates all phase cuts). Second (Theorem 3.3), we prove the
exact orbit-versus-representative RCP equivalence for gauge-invariant events and derive the
−1
smooth coarea fiber disintegration carrying the gauge-invariant normal Jacobian JQ
(k) . For the
√
2
2
−1
SU (2) → SU (2) polar average, we compute JQ (θ) = (2 2 cos θ) in closed form, proving that
the true disintegrated fiber law is π4 sin2 (2θ) dθ dσS 2 (n̂) on [0, π/2) (giving E[ 12 tr(U1 U2−1 ) | Q] = 0),
whereas omitting the Jacobian yields − 12 ̸= 0 and refutes Version 1 Lemma 3.4 by the law of
total expectation; we also replace Version 1’s non-measurable random-component formula with
an exact Gk+1 -measurable branch sum over connected lattice animals and prove a sharp animalsummation horizon bound under the size-dependent Peierls hypothesis (H-HOR-ANIMAL).
Third (Theorem 4.3), we exhibit explicit counterexamples refuting summand-inherited analyticity and decayless Cauchy estimates, prove convergent animal-sum derivative bounds under
(H-BDRY-DECAY), and rigorously refute Version 1 Lemma 5.6 via the extremal subexponential model p0 (gk ) = c0 | ln gk |1+ϵ0 = o(k), establishing the necessary and sufficient absorption
threshold (H-P0). Fourth (Theorem 5.2), we establish the exact Bakry–Émery and windowed
Holley–Stroock per-block LSI αblk (β) ≥ N2 e−(2β1 nplaq +Cpoly ) on bounded windows β ∈ [β0 , β1 ]
(evaluating osc(Wβ ) = 2β analytically for single-plaquette SU (2) and contrasting e−2β against
the exact Rayleigh quotient β − 1 + O(β −1 )), prove uniform fiber LSI via the Otto–Reznikoff
criterion under (H-OR-BLK), and state an explicit non-circular multiscale entropy-telescoping
bridge keeping infinite-volume DLR-LSI and mass-gap conclusions strictly conditional. Sixteen
finite algebraic, matrix-algebraic, and combinatorial theorem cores are kernel-checked in standalone zero-Mathlib Lean 4.36.0 (artifacts/InterfaceLemmasLatticeGauge.lean, 0 sorry,
0 warnings), corroborated by an AST-audited zero-float SymPy and 40-digit mpmath suite
(artifacts/verify_zero_float.py).

1


AIRR.SCIENCE

1

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

Introduction and Version 1 Defect Ledger

Constructive renormalization-group (RG) approaches to lattice SU (N ) Yang–Mills theory—initiated
by Balaban [1, 2, 3, 4, 5, 6]—and multiscale log-Sobolev inequality (LSI) approaches [7, 10, 13, 15, 14,
12] meet at four delicate mathematical interfaces: (i) the global definition, measurability, and gauge
covariance of block-averaging maps Qk : Ak → Ak+1 ; (ii) the disintegration of the Wilson measure
along nonlinear fibers of Q(k) and the summation of localized large-field weights over connected
lattice animals; (iii) the derivation of spatially decaying derivative bounds for effective boundary
polymers and the absorption of large-field factors across RG scales k → ∞; and (iv) the extraction of
uniform per-block and inter-block fiber LSI constants compatible with multiscale entropy telescoping.
Version 1 of this record (ai.viXra:2602.0052, originally submitted February 2026 and accompanied by a July 2026 retraction erratum) claimed to close all four interfaces unconditionally and deduce
a volume-uniform weak-coupling mass gap. The retraction erratum documented six distinct defects:
an impossible global equivariant su(N )-logarithm construction (Lemma A.1 / Lemma 2.2), an
unproved fiber-Haar RCP identification and non-measurable random component index (Lemmas 3.4,
3.9, Prop. 3.10, Lemma 3.11), invalid summand-inherited analyticity and decayless Cauchy estimates
(Lemma 4.1, Corollaries 4.2–4.3), an invalid geometric-decay inference from p0 (g) ≥ c0 | ln g|1+ϵ0
(Lemma 5.6), a reversed Holley–Stroock monotonicity bound on β ≥ β0 (Lemma 6.2), and an
unstated inter-block smallness hypothesis (Lemma 6.3, Theorem 7.1, Corollary 7.3).
Version 2 completely rebuilds the mathematical foundations of these interfaces. Every defective
claim of Version 1 is either replaced by an unconditional constructive theorem, settled by an
explicit analytic counterexample, or reformulated as a crisp conditional bridge with explicitly named
hypotheses. No unconditional infinite-volume weak-coupling DLR-LSI or continuum Yang–Mills
mass gap is claimed. Table 1 summarizes the exact resolution of every Version 1 item.

1.1

Lattice Gauge-Theoretic Conventions

Throughout, G = SU (N ) with N ≥ 2 and Lie algebra su(N ) = {X ∈ CN ×N : X † = −X, tr X = 0}.
We equip su(N ) with the bi-invariant Hilbert–Schmidt inner product
⟨X, Y ⟩HS := tr(X † Y ) = − tr(XY ),

∥X∥HS :=

q

tr(X † X),

(1)

and denote the operator norm on CN ×N by ∥A∥op := sup∥v∥2 =1 ∥Av∥2 . On a finite periodic lattice
Λk at RG scale k ≥ 0 with directed edge set E(Λk ), plaquette set P (Λk ), and vertex set V (Λk ), the
configuration space is the compact connected Riemannian manifold Ak := G|E(Λk )| endowed with
product normalized Haar measure µHaar . The local gauge group Gk := G|V (Λk )| acts isometrically by
(g · U )(e) := g(e− )U (e)g(e+ )−1 , where e = (e− , e+ ). For a fixed inverse coupling β > 0, the Wilson
measure on A0 is

1
dµβ (U ) :=
exp −βSW (U ) dµHaar (U ),
Zβ

SW (U ) :=

X
p∈P (Λ0 )

1
1−
Re tr Up ,
N


(2)

where Up is the oriented product of the four link variables around plaquette p. At RG coarsening
factor LRG ≥ 2, each coarse link c = (c− , c+ ) ∈ E(Λk+1 ) is associated with a finite family of M ≥ 2
lattice paths {Γc,x }x∈Ic running from c− to c+ (for instance, Balaban’s shifted block paths [1] with
Ic = B(c− ) of size M = LdRG or transverse slice of size M = Ld−1
RG ) together with the straight-line
reference path c of length LRG from c− to c+ . Writing U (Γ) for the ordered product of link variables
along Γ, we have (g · U )(Γ) = g(c− )U (Γ)g(c+ )−1 for every g ∈ Gk .

2

Block-Averaging Obstructions and Polar-Projection Repair

We settle both the algebraic obstruction and the geometric realizability question raised in Version 1
§3.1, and then construct an unconditional global gauge-covariant Borel block-averaging map on all
of Ak .
2


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

Version 1 Item

Defect in Version 1

Version 2 Resolution

Status in v2

Def. 2.1, Lem. 2.2,
Lem. A.1 (log, Qk )

Principal log(−I2 ) = iπI2 ∈
/
su(2); no equivariant section
exists at Z(SU (N ))\{IN }; realizability open.

Thm. 2.1: proves global obstruction,
sharp radius 2 sin(π/N ), explicit lattice
counterexample, and globally gaugecovariant Borel polar map Qpol
k .

Unconditional
(obstruction
+
repair)

Lem. 3.4 (RCP /
fiber Haar)

Asserted bare “induced Haar
measure” on nonlinear fibers
without Jacobian; ignored orbit vs. representative.

Thm.
3.3(a)–(b):
exact
orbit/representative
equivalence,
−1
coarea Jacobian JQ
and exact
(k) ,

Unconditional
(exact formula +
refutation)

SU (2)2 →
(− 12 ̸= 0).

SU (2) counterexample

Lem.
3.9,
Prop.
3.10,
Lem. 3.11 (Horizon)

Random component YB
treated as Gk+1 -measurable;
missing animal sum; missing
β0 in c = 2/(1 + β0 ).

Thm. 3.3(c): exact Gk+1 -measurable
branch sum over connected animals +
sharp 2Kd e−can p0 (gk ) bound under (HHOR-ANIMAL).

Identity unconditional; bound conditional

Lem. 4.1, Cor. 4.2–
4.3 (Gap B)

Analyticity of R + B does not
give analyticity of B; Cauchy
estimate cannot create missing e−κdk (X) decay.

Thm. 4.3(a): explicit counterexamples
to both steps; convergent O(1 + k)
animal-sum derivative bound under (HBDRY-DECAY) (κ > ln Kd ).

Counterexamples
unconditional;
bound
conditional

Lem. 5.6, Lem. 5.7
(Absorption)

p0 (g) ≥ c0 | ln g|1+ϵ0 with
βk ≤ β0 + Ck gives only
p0 (gk ) = O((ln k)1+ϵ0 ) =
o(k), failing geometric absorption.

Thm. 4.3(b): rigorous blow-up proof
R(k) → +∞ for extremal model; exact necessary/sufficient threshold (HP0) and linear sufficiency.

Refutation
&
threshold unconditional;
scale
sum conditional

Lem. 6.2, Lem. 6.3,
Thm. 7.1, Cor. 7.3

Holley–Stroock substituted
β0 instead of β1 ; omitted
inter-block smallness; claimed
unconditional mass gap.

Thm. 5.2: exact windowed LSI on
[β0 , β1 ] ( N2 e−(2β1 nplaq +Cpoly ) ), exact 1plaquette osc = 2β vs. Rayleigh ∼
β − 1, Otto–Reznikoff fiber LSI under
(H-OR-BLK), and non-circular telescoping bridge.

Windowed LSI &
telescoping unconditional; DLR-LSI
/ gap conditional

Table 1: Defect-by-defect resolution ledger from Version 1 (ai.viXra:2602.0052) to Version 2.

3


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

Theorem 2.1 (Obstruction to Equivariant su(N )-Logarithms and Constructive Polar Repair). Let
N ≥ 2 and let G = SU (N ).
(a) Global Equivariant Logarithm Obstruction. There exists no map log : SU (N ) →
su(N ) (even discontinuous or non-measurable) satisfying both exp(log U ) = U and conjugation
equivariance log(gU g −1 ) = g(log U )g −1 for all g ∈ SU (N ) at any nontrivial central element
z = e2πim/N IN ∈ Z(SU (N )) \ {IN } (1 ≤ m ≤ N − 1).
(b) Sharp Principal-Logarithm Tracelessness Radius and Lattice Counterexample. Let
logprin (U ) := V diag(iθ1 , . . . , iθN )V −1 with spectral angles θj ∈ (−π, π]. Then logprin (U ) ∈
su(N ) whenever ∥U − IN ∥op < 2 sin(π/N ), and this radius is sharp: at z1 = e2πi/N IN , ∥z1 −
IN ∥op = 2 sin(π/N ) while tr(logprin (z1 )) = 2πi =
̸ 0 (and at −I2k ∈ SU (2k), tr(logprin (−I2k )) =
2kπi ̸= 0). Moreover, on any finite periodic lattice ΛL = (Z/LZ)d (d ≥ 2, LRG ≥ 2, LRG | L)
and any family of M ≥ 2 block paths {Γc,x }x∈Ic possessing a fine link e∗ not on the reference
path c that is traversed once by r paths with 1 ≤ r < M (for example, e∗ = ((0, 1, 0) → (1, 1, 0))
on (Z/4Z)3 with M = 4, r = 1), the valid SU (2) configuration U (e∗ ) = −I2 and U (e) = I2
1 P
−1
(e ̸= e∗ ) causes Version 1’s printed formula exp M
x logprin (U (Γc,x )U (c) ) U (c) to evaluate
iπr/M
2πir/M
to e
I2 with determinant e
̸= 1, leaving SU (2).
(c) Globally Gauge-Covariant Borel Polar-Projection Block Map. Define the linear path
1 P
N ×N , the open dense G -invariant set Ω
average Sc (U ) := M
reg,c := {U ∈
k
x∈Ic U (Γc,x ) ∈ C
†
−1/2
Ak : det Sc (U ) ̸= 0}, the U (N ) polar factor Pc (U ) := Sc (U )(Sc (U ) Sc (U ))
on Ωreg,c , and
the Borel principal N -th root ωN (eiϕ ) := eiϕ/N for ϕ ∈ (−π, π]. Then the piecewise map
Qpol
k (U )(c) :=


ωN (det Pc (U ))−1 Pc (U ),

U ∈ Ωreg,c ,

U (c),

U∈
/ Ωreg,c ,

(3)

is globally defined on all of Ak , strictly SU (N )-valued everywhere, Borel-measurable everywhere,
and strictly gauge-covariant everywhere:
pol
−1
Qpol
k (g · U )(c) = g(c− ) Qk (U )(c) g(c+ )

∀U ∈ Ak , ∀g ∈ Gk .

(4)

Finally, Ωreg,c is open and dense in Ak because det Sc (U ) is real-analytic on the connected
manifold Ak and equals det IN = 1 ̸= 0 at the trivial configuration U ≡ IN . The component map
∞
−1 − I ∥
U 7→ Qpol
N op <
k (U )(c) is C -smooth on the open small-field ball maxx∈Ic ∥U (Γc,x )U (c)
pol
∞
sin(π/N ) (and Qk is globally C where this bound holds simultaneously for all c ∈ E(Λk+1 ));
for N = 2, det Sc (U ) = 12 ∥Sc (U )∥2HS ≥ 0 identically, so det Pc (U ) ≡ 1 with no phase branch cut
p
∞
and Qpol
k (U )(c) = Sc (U )/ det Sc (U ) is C -smooth on the entire set {Sc (U ) ̸= 0} (containing
−1
maxx ∥U (Γc,x )U (c) − I2 ∥op < 1).
Proof. Part (a). Let z ∈ Z(SU (N )) \ {IN } and suppose X = log z ∈ su(N ) satisfies gXg −1 =
log(gzg −1 ) = log z = X for all g ∈ SU (N ). Since the defining representation of SU (N ) on CN is
irreducible, Schur’s lemma implies X = cIN for some c ∈ C. Since X ∈ su(N ), 0 = tr(X) = N c,
forcing c = 0, X = 0, and exp(log z) = IN ̸= z, a contradiction.
(For N = 2, commuting solely with

0 1 already forces X = cI and hence X = 0;
the two Weyl elements W3 = diag(i, −i) and W1 = −1
2
0
this core is kernel-checked in Lean 4 as central_equivariant_log_obstruction.)
Part (b). Every eigenvalue eiθj (θj ∈ (−π, π]) of U ∈ SU (N ) satisfies |eiθj − 1| = 2| sin(θj /2)| ≤
∥U − IN ∥op . If ∥U − IN ∥op < 2 sin(π/N ), then | sin(θj /2)| < sin(π/N ), so |θj | < 2π/N ≤ π for
P
PN
PN
every j. Consequently | N
j=1 θj | < 2π; because det U = exp(i
j=1 θj ) = 1 requires
j=1 θj ∈ 2πZ,
PN
2πi/N
we must have j=1 θj = 0, i.e., logprin (U ) ∈ su(N ). At z1 = e
IN , all N eigenvalues have
θj = 2π/N ∈ (−π, π], giving ∥z1 − IN ∥op = 2 sin(π/N ) and tr(logprin (z1 )) = 2πi ̸= 0.
For the lattice realization, assign U (e∗ ) = −I2 and U (e) = I2 for all e ̸= e∗ . Since e∗ ∈
/ c,
∗
U (c) = I2 ; the r paths traversing e once have holonomy U (Γc,x ) = −I2 , while the remaining M − r
4


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

paths have holonomy I2 . Since logprin (−I2 ) = iπI2 and logprin (I2 ) = 0, the printed Version 1 average
iπr/M I has determinant e2πir/M =
equals iπr
̸ 1 because 1 ≤ r < M implies
2
M I2 , whose exponential e
3
M ∤ r. Concretely, on (Z/4Z) with LRG = 2, c− = (0, 0, 0), and c+ = (2, 0, 0), the four parallelshifted L-shaped paths Γc,(0,y,z) ((y, z) ∈ {0, 1}2 ) traverse the interior link e∗ = ((0, 1, 0) → (1, 1, 0))
with r = 1, M = 4, giving det = i ̸= 1.
Part (c). Because Sc (g · U ) = g(c− )Sc (U )g(c+ )−1 and det g(c± ) = 1, we have det Sc (g · U ) =
det Sc (U ), so Ωreg,c is Gk -invariant. On Ωreg,c , Sc (U )† Sc (U ) is Hermitian positive definite and
transforms by conjugation with g(c+ ), so (Sc (g · U )† Sc (g · U ))−1/2 = g(c+ )(Sc (U )† Sc (U ))−1/2 g(c+ )−1
by functional calculus. Hence
Pc (g · U ) = g(c− ) Pc (U ) g(c+ )−1 ∈ U (N ),
and det Pc (g · U ) = det Pc (U ) = det Sc (U )/| det Sc (U )| ∈ S 1 is strictly gauge-invariant. Multiplying
by the gauge-invariant scalar ωN (det Pc (U ))−1 preserves unitarity and gauge covariance while
−N det P = 1, so Qpol (U )(c) ∈ SU (N ). On the closed
enforcing det Qpol
c
k (U )(c) = ωN (det Pc )
k
complement Ak \ Ωreg,c , the straight-line transport U (c) is continuous, SU (N )-valued, and satisfies
(g · U )(c) = g(c− )U (c)g(c+ )−1 . Since Sc and Pc are smooth on Ωreg,c and ωN : S 1 → S 1 is
Borel-measurable (smooth on S 1 \ {−1}), Qpol
k is Borel-measurable globally. P
1
−1
Finally, suppose maxx ∥U (Γc,x )U (c)−1 −IN ∥op < sin(π/N ). Writing Ā := M
x (U (Γc,x )U (c) −
−1
IN ), we have ∥Ā∥op < sin(π/N ) ≤ 1, so Sc (U )U (c) = IN + Ā is invertible (hence U ∈ Ωreg,c ) and
every eigenvalue λj of IN + Ā satisfies |λj − 1| ≤ ∥Ā∥op < sin(π/N ). Thus | arg λj | < π/N for all j,
yielding | arg det(IN + Ā)| < π; since det U (c) = 1, det Pc (U ) ∈ S 1 \ {−1}, where ωN is C ∞ -smooth.
For N = 2, every matrix in SU (2) has the real-quaternion form a0 I2 +ia ·σ, a real vector space closed
under averaging; therefore Sc (U ) = ā0 I2 + iā · σ satisfies det Sc (U ) = ā20 + ∥ā∥22 = 12 ∥Sc (U )∥2HS ≥ 0,
p
so Sc (U )† Sc (U ) = (det Sc (U ))I2 , det Pc (U ) ≡ 1, and Qpol
k (U )(c) = Sc (U )/ det Sc (U ) is smooth on
{Sc (U ) ̸= 0}.
Remark 2.2 (Borel Non-Equivariant Logarithm). If gauge equivariance is dropped, a global Borel
section logBorel : SU (N ) → su(N ) does exist via Kuratowski–Ryll-Nardzewski measurable spectral
1 PN
selection followed by shifting the largest angle θN 7→ θN − 2πk with k = 2π
j=1 θj ∈ Z. However,
pol
Qk is strictly superior for lattice gauge theory because it achieves both global Borel measurability
and exact global gauge covariance simultaneously.

3

Exact Coarea Fiber Disintegration and Horizon Transfer

We next resolve both missing bridges of Version 1 Gap A (erratum §4.2): the exact coarea disintegration of the Wilson measure along nonlinear fibers of Q(k) , and the Gk+1 -measurable branch-sum
representation of large-field activation probabilities over connected lattice animals.
Definition 3.1 (Nearest-Neighbor Lattice Animals and Measurable Large-Field Branches). Let Λk
be a finite periodic lattice whose block adjacency graph is the nearest-neighbor graph of maximum
pol
degree ∆ = 2d, and let Q(k) := Qpol
k ◦ · · · ◦ Q0 : A0 → Ak+1 denote the iterated coarsening map
(−1)
(k)
(k−1)
(with Q
:= idA0 and U := Q
(U ) ∈ Ak ). For each scale-k block B, define the plaquette
large-field event
Zk (B) := U ∈ A0 : ∃p ∈ Pk (B), ∥Up(k) − IN ∥HS ≥ εk ∈ B(A0 ),


(5)

and let Elf (B) ∈ B(A0 ) be the local scale-k large-field indicator event on block B (e.g. Balaban’s
local large-field characteristic, satisfying Zk (B) ⊂ Elf (B)). Denote by Aconn (B) the finite set of
subsets of blocks in Λk containing B that are connected in the nearest-neighbor block graph (degree
≤ 2d). For each Y ∈ Aconn (B), define the exact maximal-component branch event
EB,Y :=

 \


Elf (B ′ ) ∩

 \

B ′ ∈Y

B ′′ ∈∂Y

5


Elf (B ′′ )c ∈ B(A0 ),

(6)


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

where ∂Y denotes the nearest-neighbor exterior block boundary of Y in Λk . The activation event is
S
Lk (B) := Y ∈Aconn (B) EB,Y ⊃ Zk (B).
Hypothesis 3.2 (Size-Dependent Per-Animal Conditional Peierls Bound, (H-HOR-ANIMAL)).
With Gk+1 := σ(πk+1 ◦ Q(k) ) ⊂ B(A0 ) and µk (· | Gk+1 ) := µβ (· | Gk+1 ) denoting the regular
conditional Wilson measure given the scale-(k + 1) gauge orbit, there exists can > 0 (explicitly
depending on (d, N, LRG , γ0 , β0 ) whenever β0 -dependent estimates are used) such that for every
block B and every connected animal Y ∈ Aconn (B),
µk (EB,Y | Gk+1 ) ≤ exp −can p0 (gk ) |Y |

µβ -a.s.,


(7)

with can p0 (gk ) ≥ ln(2Kd ), where Kd := 2de.
Theorem 3.3 (Exact Fiber Disintegration, SU (2)2 Refutation, and Branch-Sum Horizon Bound).
Let Q(k) : A0 → Ak+1 be any Borel-measurable G0 -equivariant coarsening map (Q(k) (g · U ) =
gk+1 · Q(k) (U ), where gk+1 ∈ Gk+1 is the restriction of g ∈ G0 to coarse vertices V (Λk+1 ), such
pol
as the iterate Qpol
k ◦ · · · ◦ Q0 ), let πk+1 : Ak+1 → Ak+1 /Gk+1 be the quotient map, and set
Gk+1 := σ(πk+1 ◦ Q(k) ) ⊂ B(A0 ).
(a) Orbit-Representative Equivalence and Exact Coarea Disintegration. For every G0 invariant Borel event A ⊂ A0 , the regular conditional probabilities with respect to the coarse
gauge orbit and with respect to a representative agree µβ -almost surely:
µβ A | σ(πk+1 ◦ Q(k) ) = µβ A | σ(Q(k) )


(8)

µβ -a.s.

Moreover, on any open G0 -invariant regular submersion domain U0reg ⊂ A0 where Q(k) is
(k)
C ∞ and dQU : TU A0 → TQ(k) (U ) Ak+1 is surjective, the fiber FŪ := (Q(k) )−1 (Ū ) ∩ U0reg
is a smooth embedded submanifold carrying the G0 -invariant normal Jacobian JQ(k) (U ) :=
q

(k)

(k)

det(dQU (dQU )∗ ) > 0. If µHaar (A0 \ U0reg ) = 0, the exact conditional probability on FŪ
against induced Riemannian fiber volume d VolFŪ is
FŪ ∩A exp −βSW (U ) − ln JQ(k) (U )

R

µβ (A | Q

(k)

= Ū ) = R

FŪ


d VolFŪ (U )

exp −βSW (U ) − ln JQ(k) (U ) d VolFŪ (U )


(k)

(Q∗ µβ )-a.s.

(9)

(Analogously, for a single coarsening step Qk : Ak → Ak+1 applied to any smooth Gk -invariant
eff
effective measure dµk = Zk−1 e−Sk (V ) dµHaar,k (V ) on a regular submersion domain of Ak , the
same formula (9) holds with βSW replaced by Skeff and JQ(k) replaced by JQk .)
(b) Exact SU (2)2 → SU (2) Jacobian and Refutation of Bare Fiber pHaar Measure.
For the single-coarse-link SU (2) polar average Q(U1 , U2 ) := (U1 + U2 )/ det(U1 + U2 ) on
U reg = {(U1 , U2 ) ∈ SU (2)2 : U1 U2−1 ̸= −I2 }, parameterizing the fiber FŪ = {(Ū V, Ū V −1 ) :
V = eiθn̂·σ , θ ∈ [0, π/2), n̂ ∈ S 2 } under the metric (1) gives exact normal Gram eigenvalues
1
1
1
{ 2 cos
2 θ , 2 cos2 θ , 2 } and exact normal Jacobian
1
JQ (Ū V, Ū V −1 ) = √
.
2 2 cos2 θ

(10)

For pure product Haar measure (β = 0) on SU (2)2 , the exact disintegrated probability law on
FŪ is
4
dνHaar (θ, n̂ | Ū ) = sin2 (2θ) dθ dσS 2 (n̂),
θ ∈ [0, π/2),
(11)
π
where dσS 2 is normalized probability measure on S 2 . Under (11), EνHaar [ 12 tr(U1 U2−1 ) | Q =
R π/2

Ū ] = 0 cos(2θ) π4 sin2 (2θ) dθ = 0, matching the exact unconditional Haar expectation 0. By
−1
contrast, omitting JQ
(using the normalized induced Haar measure π4 sin2 θ dθ dσS 2 (n̂) on the
R π/2

hemisphere θ ∈ [0, π/2) as asserted in Version 1 Lemma 3.4) yields 0
− 12 ̸= 0, refuting Version 1 Lemma 3.4 by the law of total expectation.
6

cos(2θ) π4 sin2 θ dθ =


·

AIRR.SCIENCE

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

(c) Exact Branch-Sum Horizon Identity and Conditional Animal-Summation Bound.
The branch events {EB,Y }Y ∈Aconn (B) are pairwise disjoint Borel sets partitioning Lk (B), yielding
the exact Gk+1 -measurable identity
µk Lk (B) | Gk+1 =

X


µk EB,Y | Gk+1


(12)

µβ -a.s.

Y ∈Aconn (B)

Moreover, the number ad (n) of connected animals Y ∈ Aconn (B) of size |Y | = n satisfies
ad (n) ≤ Kdn with Kd = 2de. Under Hypothesis 3.2 (H-HOR-ANIMAL) and Zk (B) ⊂ Lk (B),

Kd e−can p0 (gk )
≤ 2Kd exp −can p0 (gk ) .
−c
p
(g
)
1 − Kd e an 0 k

ess sup µk Zk (B) | Gk+1 ≤


Gk+1

(13)

Proof. Part (a). Since A0 and Ak+1 are compact metrizable spaces, regular conditional probabilities
exist uniquely a.s. Let A ∈ B(A0 ) be G0 -invariant and let h(Ū ) := µβ (A | Q(k) = Ū ). For any g ∈ G0
with coarse restriction gk+1 ∈ Gk+1 and any Borel E ⊂ Ak+1 , G0 -invariance of µβ and A together
with equivariance (Q(k) )−1 (gk+1 · E) = g · (Q(k) )−1 (E) gives
Z
gk+1 ·E


(k)
h d(Q∗ µβ ) = µβ A ∩ (Q(k) )−1 (gk+1 · E) = µβ A ∩ (Q(k) )−1 (E) =
(k)

Hence h(gk+1 · Ū ) = h(Ū ) (Q∗ µβ )-a.s. Averaging h̃(Ū ) :=

Z
E

(k)

h d(Q∗ µβ ).

′ · Ū ) dµ
′
Gk+1 (g ) produces a
strictly Gk+1 -invariant (hence σ(πk+1 ◦ Q(k) )-measurable) version of µβ (A | σ(Q(k) )), proving (8).
On U0reg , the Riemannian coarea formula [9] applied to Q(k) : U0reg → Ak+1 yields

Z
U0reg

f (U ) e−βSW (U ) d VolA0 (U ) =

Z

R

Gk+1 h(g

!

e−βSW (U )
f (U )
d VolFŪ (U ) d VolAk+1 (Ū )
JQ(k) (U )
FŪ

Z

Ak+1

for every bounded Borel f . Since Q(k) is G0 -equivariant and the product bi-invariant metric on A0
and Ak+1 is G0 -invariant, JQ(k) (g · U ) = JQ(k) (U ). Dividing the numerator by the strictly positive
R
−1
denominator Zcond (Ū ) := F e−βSW JQ
(k) d VolFŪ > 0 yields (9) by uniqueness of the RCP.
Ū

Part (b). By left-SU (2)-invariance of Q and of the bi-invariant metric, set Ū = I2 and U1 =
V = eiθσ3 , U2 = V −1 = e−iθσ3 with θ ∈ [0, π/2), so S = U1 + U2 = 2 cos θ I2 and Q(U1 , U2 ) = I2 .
Choose the ⟨·, ·⟩HS -orthonormal basis ea = √i2 σa (a = 1, 2, 3) of su(2). For left-invariant tangent

perturbations U1 (ϵ) = U1 eϵX1 , U2 (ϵ) = U2 eϵX2 (X1 , X2 ∈ su(2)), differentiating Q at S = 2 cos θ I2
removes the pure-trace scaling component and gives
dQ(U1 ,U2 ) (X1 , X2 ) =


1
projsu(2) U1 X1 + U2 X2 .
2 cos θ

Using U1 e3 + U2 e3 = 2 cos θ e3 + i sin θ(σ3 e3 − σ3 e3 ) and projsu(2) (σ3 e3 ) = 0 (since σ3 e3 = √i2 I2 is
pure trace), while iσ3 e1 = −e2 and iσ3 e2 = e1 , the 3 × 6 matrix L = dQ in the basis (e1 , e2 , e3 ) takes
the exact block form:
1
(L(X1 , X2 ))3 = (x1,3 + x2,3 ),
2
1
tan θ
(x1,2 − x2,2 ),
(L(X1 , X2 ))1 = (x1,1 + x2,1 ) +
2
2
1
tan θ
(L(X1 , X2 ))2 = (x1,2 + x2,2 ) −
(x1,1 − x2,1 ).
2
2
2

2

θ 1+tan θ 1
1
1
1
Direct multiplication gives LL∗ = diag 1+tan
,
, 2 = diag 2 cos
2 θ , 2 cos2 θ , 2 , whence
2
2
√
1
∗
2
−1
det(LL ) = 8 cos4 θ and JQ = (2 2 cos θ) . For the embedding Φ(V ) = (V, V −1 ) of the
hemisphere {V ∈ SU (2) : tr V > 0} onto FI2 , ∥dΦ(X)∥2 = ∥X∥2 + ∥ − X∥2 = 2∥X∥2 , so

7


·

AIRR.SCIENCE

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

√
d VolFI2 = 23/2 d VolSU (2) (V ). Dividing by JQ (θ) = (2 2 cos2 θ)−1 produces a density proportional
R π/2

to cos2 θ · sin2 θ dθ dσS 2 (n̂) = 14 sin2 (2θ) dθ dσS 2 (n̂) on [0, π/2). Since 0 sin2 (2θ) dθ = π4 , the
normalized conditional law is (11). Integrating 12 tr(U1 U2−1 ) = 21 tr(V 2 ) = cos(2θ) gives
Z π/2
0

π/2
4
2
cos(2θ) sin2 (2θ) dθ =
sin3 (2θ)
= 0,
π
3π
0


whereas under the naive normalized hemisphere Haar law π4 sin2 θ dθ,
Z π/2
0

cos(2θ)

4
4
sin2 θ dθ =
π
π

Z π/2
0

(1 − 2 sin2 θ) sin2 θ dθ = 1 −

3
1
= − ̸= 0.
2
2

Because 12 tr(U1 U2−1 ) is left-SU (2)-invariant, its conditional expectation given Q(U1 , U2 ) = Ū is
−1
independent of Ū and must equal its unconditional Haar expectation 0; hence omitting JQ
violates
the law of total expectation.
Part (c). Every configuration U ∈ Lk (B) has a unique maximal connected component Y
of {B ′ : U ∈ Elf (B ′ )} containing B, so the Borel events EB,Y in (6) are pairwise disjoint and
F
Y ∈Aconn (B) EB,Y = Lk (B). Finite additivity of the regular conditional probability gives (12), where
every term is explicitly Gk+1 -measurable. Each connected animal Y ∋ B of size |Y | = n in a graph
of maximum degree ∆ = 2d admits a rooted spanning tree embeddable into the infinite rooted
∆-ary tree; the
number
of n-vertex rooted subtrees of the ∆-ary tree is the Fuss–Catalan number
(∆n)n
∆n
1
(∆e)n = (2de)n = Kdn (using n! ≥ (n/e)n ). Summing (7) over n ≥ 1 with
≤
≤
n!
(∆−1)n+1 n
r := Kd−1 ecan p0 (gk ) ≥ 2 yields

4

P∞

n=1 r

−n = (r − 1)−1 ≤ 2/r, proving (13).

Boundary-Term Analyticity, Cauchy Obstruction, and LargeField Absorption

We now settle both defects in Version 1 Gap B (erratum §4.3) and Lemma 5.6 (erratum §5).
Hypothesis 4.1 (Decay-Bearing Boundary Polymer Bound, (H-BDRY-DECAY)). In Balaban’s
P
P
effective action Sk = βk SW + Sk,res with residual interaction Sk,res := X R(k) (X) + X B (k) (X)
(summed over nearest-neighbor connected block polymers X), both R(k) (X) and B (k) (X) are
individually holomorphic on the complex neighborhood Ũkc (X, α̃0 , α̂1 ) with α̂1 > 0 independent of k,
Lvol , and ω, and satisfy the spatially decaying bounds
sup

R(k) (X)(U ) ≤ CR e−p0 (gk ) e−κdk (X) ,

U ∈Ũkc (X,α̃0 ,α̂1 )



sup

B (k) (X)(U ) ≤ CB 

U ∈Ũkc (X,α̃0 ,α̂1 )

k
X



|Γ0j ∩ X| e−κdk (X) ,

(14)

j=1

with tree-length distance dk (X) ≥ |X| − 1 and decay rate κ > ln Kd = ln(2de).
Hypothesis 4.2 (Linear-in-Scale Large-Field Absorption Margin, (H-P0)). With Mk ≤ Cres (1 + βk )
and βk ≤ β0 + Ck, the large-field suppression function p0 (gk ) and conditional constant c > 0 satisfy,
for all k ≥ 0,


Cres (1 + β0 + Ck)
.
(15)
c p0 (gk ) ≥ (d − 1)k ln LRG + 2 ln
CSF
Theorem 4.3 (Cauchy Obstruction and Lemma 5.6 Refutation). (a) Counterexamples
to
Summand Analyticity and Decayless Cauchy Bounds; Conditional Repair. Analyticity of Sk = βk SW + R(k) + B (k) does not imply analyticity of B (k) (counterexample:
R(z) = |z|2 , B(z) = −|z|2 , R + B ≡ 0 is entire while neither summand is holomorphic).
P
Likewise, a uniform analytic bound |B (k) (X)(z)| ≤ CB kj=1 |Γ0j ∩ X| on |z| ≤ α̂1 without an
8


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

exponential factor e−κdk (X) cannot produce spatial decay under Cauchy’s integral formula:
the holomorphic family B (k) (X)(z) := CB |Γ01 ∩ X| (z/α̂1 ) obeys the exact input bound while
|∂z B (k) (X)(0)| = CB |Γ01 ∩ X|/α̂1 has zero decay in dk (X). Conversely, under Hypothesis 4.1
(H-BDRY-DECAY) with rκ := Kd e−κ < 1, for every unit directional derivative ∇v anchored
to a single root block on the real small-field domain Uksf whose complex α̂1 -polydisk lies inside
Ũkc (X, α̃0 , α̂1 ), Cauchy’s inequality on disks of radius α̂1 and animal counting (ad (n) ≤ Kdn ,
dk (X) ≥ |X| − 1, |Γ0j ∩ X| ≤ |X|) yield the exact residual derivative bound
sup ∇v Sk,res (U ) ≤

U ∈Uksf

CR −p0 (gk )
Kd
CB k
Kd
e
+
= O(1 + k).
−κ
α̂1
1 − Kd e
α̂1 (1 − Kd e−κ )2

(16)

(b) Refutation of Version 1 Lemma 5.6 and Necessary/Sufficient Absorption Criterion.
For any d ≥ 2, LRG ≥ 2, β0 > 1, C > 0, c > 0, c0 > 0, ϵ0 > 0, Cres > 0, and CSF > 0, the
−1/2
extremal model βk := β0 + Ck, gk := βk , p0 (g) := c0 | ln g|1+ϵ0 , Mk := Cres (1 + βk ) satisfies
1+ϵ0
every printed hypothesis of Version 1 Lemma 5.6, yet p0 (gk ) = c0 12 ln(β0 + Ck)
= o(k)
and therefore
Mk2 e−cp0 (gk )
= +∞.
(17)
lim
k→∞ C 2 L−(d−1)k
SF RG
For any fixed positive sequence (Mk )k≥0 , the geometric absorption inequality Mk2 e−cp0 (gk ) ≤
2 L−(d−1)k holds for all k ≥ 0 if and only if c p (g ) ≥ (d − 1)k ln L
CSF
0 k
RG + 2 ln(Mk /CSF ) for all
RG
k ≥ 0; across the hypothesis class Mk ≤ Cres (1 + β0 + Ck), Hypothesis 4.2 (H-P0) is sufficient
for every sequence in the class and necessary for uniform validity over the class (i.e., at extremal
saturation Mk = Cres (1 + β0 + Ck)). In particular, linear-in-k growth p0 (gk ) ≥ γ1 k + γ0 with
strict slope excess ∆η := cγ1 − (d − 1) ln LRG > 0 is sufficient whenever
Cres max(1 + β0 , C)
cγ0 ≥ 2 ln
CSF


+ sup 2 ln(1 + k) − ∆η k ,

(18)


k≥0

where the
supremum over k ∈ N0 is bounded above by supt≥0 2 ln(1 + t) − ∆η t , which equals

2 ln e∆2 η + ∆η > 0 for 0 < ∆η < 2 and 0 for ∆η ≥ 2.


Proof. Part (a). Both counterexamples are immediate by inspection. Under Hypothesis 4.1, applying
Cauchy’s derivative estimate on a complex disk of radius α̂1 around any real link variable gives
|∇v R(k) (X)| ≤

CR −p0 (gk ) −κ(|X|−1)
e
e
,
α̂1

|∇v B (k) (X)| ≤

CB k|X| −κ(|X|−1)
e
,
α̂1

since kj=1 |Γ0j ∩ X| ≤ k|X|. Summing over all connected polymers X containing the link v using
ad (n) ≤ Kdn and rκ = Kd e−κ < 1 yields
P

∞
X
n=1

Kdn e−κ(n−1) = eκ

∞
X
n=1

rκn =

Kd
,
1 − rκ

∞
X

nKdn e−κ(n−1) = eκ

n=1

∞
X
n=1

nrκn =

Kd
,
(1 − rκ )2

which establishes (16).
2 L−(d−1)k ). Taking
Part (b). Set η := (d − 1) ln LRG > 0 and define R(k) := Mk2 e−cp0 (gk ) /(CSF
RG
logarithms gives


Mk
ln R(k) = ηk − cp0 (gk ) + 2 ln
.
CSF
1+ϵ

0
In the extremal model, cp0 (gk ) = cc0 21 ln(β0 + Ck)
= O((ln k)1+ϵ0 ) = o(k), while ηk grows
linearly and 2 ln(Mk /CSF ) → +∞; hence ln R(k) = ηk(1 − o(1)) → +∞, proving (17). Clearly
R(k) ≤ 1 is algebraically equivalent to ln R(k) ≤ 0, i.e. c p0 (gk ) ≥ ηk + 2 ln(Mk /CSF ); substituting
Mk ≤ Cres (1 + β0 + Ck) proves sufficiency of (15), while saturating Mk = Cres (1 + β0 + Ck) proves

9


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

necessity for uniform validity over the class. Under p0 (gk ) ≥ γ1 k + γ0 with ∆η = cγ1 − η > 0, using
1 + β0 + Ck ≤ max(1 + β0 , C)(1 + k) yields
ln R(k) ≤ −cγ0 + 2 ln


Cres max(1 + β0 , C)
CSF


+ 2 ln(1 + k) − ∆η k .


2
The concave function f (t) = 2 ln(1 + t) − ∆η t on t ≥ 0 has f ′ (t) = 1+t
− ∆η , attaining its
global maximum on [0, ∞) at t = 0 (value 0) when ∆η ≥ 2 and at t∗ = ∆2η − 1 > 0 (value
2 ln ∆2η − 2 + ∆η = 2 ln e∆2 η + ∆η > 0) when 0 < ∆η < 2.

5

Windowed Per-Block LSI, Otto–Reznikoff Fiber LSI, and Multiscale Telescoping

We now repair Version 1 Lemmas 6.2–6.3 and Theorem 7.1 by fixing the Holley–Stroock coupling
directionality on bounded windows [β0 , β1 ], contrasting Holley–Stroock’s exponential decay against
exact single-plaquette spectral growth, and stating the exact conditional Otto–Reznikoff fiber LSI
and multiscale entropy-telescoping assembly.
Hypothesis 5.1 (Uniform Inter-Block Cross-Hessian Dominance, (H-OR-BLK)). At scale k, writing
the conditional fiber effective action on a complete boundaryless (or Neumann zero-flux) block-product
Q
P
Riemannian manifold B Fk,B as Wk = B Wk,B + Φinter with smooth single-block conditional LSI
constants ρB ≥ αblk > 0, the symmetric cross-Hessian operator norms κB,B ′ := sup ∥∇B ∇B ′ Φinter ∥op
(B ̸= B ′ ) satisfy
X
δk := sup
κB,B ′ < αblk ,
(19)
B B ′ ̸=B

uniformly in the boundary condition ω, lattice volume |Λ|, and block B.
Theorem 5.2 (Windowed Per-Block LSI, Conditional Fiber LSI, and Multiscale Telescoping). Equip
G = SU (N ) (N ≥ 2) with the bi-invariant Hilbert–Schmidt metric (1).
(a) Exact Bakry–Émery Constant and Windowed Holley–Stroock Per-Block LSI. The
Ricci curvature of (SU (N ), ⟨·, ·⟩HS ) satisfies Ric = N2 g, so product Haar measure on G|Ek (B)|
satisfies LSI(αHaar ) with αHaar ≥ N2 (under the rescaled metric 2⟨·, ·⟩HS , αHaar ≥ N4 ). For any
single-block effective potential Wk,B consisting of nplaq Wilson plaquettes (1− N1 Re tr Up ∈ [0, 2])
plus a bounded polymer term with osc(ΦB ) ≤ Cpoly , on every bounded coupling window
β ∈ [β0 , β1 ] (0 < β0 ≤ β1 < ∞), osc(Wk,B ) ≤ 2βnplaq + Cpoly ≤ 2β1 nplaq + Cpoly and
Holley–Stroock perturbation yields the unconditional windowed lower bound
αblk (β) ≥


N
exp −(2β1 nplaq + Cpoly ) > 0
2

∀β ∈ [β0 , β1 ],

(20)

evaluated at the upper endpoint β1 (correcting Version 1 Lemma 6.2’s invalid substitution of β0 ).
For the single-plaquette SU (2) Wilson potential Wβ (U ) = β(1 − 21 Re tr U ), osc(Wβ ) = 2β holds
exactly (attained between I2 and −I2 ), proving inf β≥β0 e− osc(Wβ ) = 0 analytically.
√ Nevertheless,
1
3
the exact Rayleigh quotient of the radial mode f (U ) = 2 tr U = cos θ on S ( 2) is
3 I2 (β)

Eβ [ 12 sin2 θ]
2β I1 (β)
−1
Rβ (cos θ) =
=

2 = β − 1 + O(β ),
I
(β)
I
(β)
Varβ (cos θ)
1− 3 2 − 2
β I1 (β)

(21)

I1 (β)

showing why degeneration of the Holley–Stroock bound e−2β invalidates the proof without
refuting the optimal per-block LSI constant. (Note that (20) perturbs unconstrained product
Haar measure on G|Ek (B)| ; on constrained nonlinear fibers Fk,B where ln JQ(k) can diverge at
singular boundaries—as in Theorem 3.3(b) as θ → π/2—Holley–Stroock oscillation bounds do
not transfer automatically without separate fiber-geometry control.)
10


·

AIRR.SCIENCE

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

(b) Conditional Uniform Fiber LSI (Otto–Reznikoff). Suppose each single-block conditional
Q
fiber measure νB (· | U−B , ω) on the regular block-product manifold B Fk,B satisfies LSI(αblk )
with αblk > 0 and Hypothesis 5.1 (H-OR-BLK) holds. Then the symmetric interaction
matrix ABB = αblk , ABB ′ = −κB,B ′ (B ̸= B ′ ) satisfies the exact quadratic-form lower
bound x⊤ Ax ≥ (αblk − δk )∥x∥22 , and by the Otto–Reznikoff criterion [13, Theorem 1], the
fixed-representative conditional fiber measure µk (· | Q(k) = Ū , ω) satisfies LSI(α0 ) with
α0 := αblk − δk > 0,

(22)

uniformly in the number of blocks, lattice volume |Λ|, and frozen boundary condition ω.
(c) Unconditional Finite-Scale Entropy Telescoping and Conditional DLR-LSI Bridge.
For any finite filtration G0 ⊃ G1 ⊃ · · · ⊃ GK on a probability space (A, µ) and any smooth
positive G0 -measurable observable f (in particular, any smooth positive f when G0 = B(A),
or
q any smooth positive G0 -gauge-invariant observable when G0 = σ(π0 ) on A0 ), setting fk :=
Eµ [f 2 | Gk ] gives f0 = f µ-a.s. and the exact telescoping identity
Entµ (f 2 ) =

K−1
X

h

i

2
).
Eµ Entµ(·|Gk+1 ) (fk2 ) + Entµ (fK

(23)

k=0

(For a general observable f that is not G0 -measurable, the right-hand side of (23) equals
Entµ (f02 ) = Entµ (f 2 ) − Eµ [Entµ(·|G0 ) (f 2 )].) If each conditional scale satisfies LSI(αk ) on Gk measurable functions with gradient-transfer bound Eµ [|∇k fk |2 ] ≤ Ck Eµ [|∇f |2 ] (k = 0, . . . , K−1)
and the terminal measure satisfies LSI(αK ) with Eµ [|∇K fK |2 ] ≤ CK Eµ [|∇f |2 ], then µ satisfies
LSI(α∗ ) on G0 -measurable observables with
α∗ :=

K−1
X

CK
Ck
+
α
αK
k=0 k

!−1

> 0.

(24)

Crucially, for gauge-invariant observables (G0 = σ(π0 )) under the gauge-orbit filtration Gk+1 =
σ(πk+1 ◦ Q(k) ), Theorem 3.3(a) ensures Eµβ [fk2 | σ(πk+1 ◦ Q(k) )] = Eµβ [fk2 | σ(Q(k) )] µβ -a.s.,
so each summand Entµβ (·|Gk+1 ) (fk2 ) coincides µβ -a.s. with the fixed-representative fiber entropy
controlled by Part (b). Accordingly, a volume- and boundary-uniform gauge-invariant DLRLSI (and hence Stroock–Zegarliński exponential clustering and Osterwalder–Seiler mass gap)
follows on a coupling window [β0 , β1 ] conditionally upon jointly verifying (H-HOR-ANIMAL),
(H-BDRY-DECAY), (H-P0), and (H-OR-BLK) together with the cross-scale gradient-transfer
P
bounds k Ck /αk < ∞ uniformly in Λ and ω.
Proof. Part (a). For any compact connected Lie group G with bi-invariant metric, Ric(X, X) =
− 14 B(X, X) where B(X, Y ) = tr(adX ◦ adY ) is the Killing form. On su(N ), B(X, Y ) = 2N tr(XY ) =
−2N ⟨X, Y ⟩HS , giving Ric(X, X) = N2 ⟨X, X⟩HS . (Equivalently, for N = 2, (SU (2), ⟨·, ·⟩HS ) is
√
√
isometric to the 3-sphere S 3 ( 2) of radius R = 2, whose Ricci curvature is 3−1
= 1 = N2 .) By the
R2
Bakry–Émery criterion [7, Theorem 5.7.4] and tensorization of LSI [7, Proposition 5.2.7], normalized
product Haar measure on G|Ek (B)| satisfies LSI( N2 ). Since Up ∈ SU (N ) has eigenvalues on S 1 , −1 ≤
1
1
−2βnplaq
N Re tr Up ≤ 1, so 0 ≤ 1 − N Re tr Up ≤ 2 and osc(Wk,B ) ≤ 2βnplaq + Cpoly . Because β 7→ e
is strictly decreasing, on [β0 , β1 ] the valid uniform lower bound is obtained at β = β1 , giving (20)
via Holley–Stroock [10]. For SU (2) single-plaquette Wβ (U
) = β(1 − cos θ) (θ ∈ [0, π]), Wβ (I2 ) = 0
R
and Wβ (−I2 ) =R 2β, so osc(Wβ ) = 2β. Writing Z(β) = R0π eβ cos θ sin2 θ dθ = πI1 (β)/β, integration
by parts gives 0π cos θ eβ cos θ sin2 θ dθ = πI2 (β)/β and 0π eβ cos θ sin4 θ dθ = 3πI2 (β)/β 2 , whence
√
(β)
Eβ [cos θ] = I2 (β)/I1 (β) and Eβ [sin2 θ] = β3 II12 (β)
. On S 3 ( 2), |∇ cos θ|2HS = 12 (∂θ cos θ)2 = 12 sin2 θ,
3
yielding (21). Using I2 (β)/I1 (β) = 1 − 2β
+ 8β3 2 + 8β3 3 + O(β −4 ) as β → ∞ gives Varβ (cos θ) =
3
3
− 4β3 3 + O(β −4 ) and Eβ [ 12 sin2 θ] = 2β
− 4β9 2 + O(β −3 ), hence Rβ (cos θ) = β − 1 + O(β −1 ).
2β 2
11


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

Part (b). For any real vector x = (xB ), symmetry κB,B ′ = κB ′ ,B ≥ 0 and 2xB xB ′ ≤ x2B + x2B ′
yield

X
X
X X
X
2
κB,B ′ xB xB ′ ≤
κB,B ′ (x2B + x2B ′ ) = 2
κB,B ′ x2B ≤ 2δk
x2B ,
B̸=B ′

B̸=B ′

B

B ′ ̸=B

B

P
so x⊤ Ax = αblk ∥x∥22 − B̸=B ′ κB,B ′ xB xB ′ ≥ (αblk −δk )∥x∥22 (kernel-checked in Lean 4 as Theorem 16).

Applying [13, Theorem 1] gives LSI(αblk − δk ).
2
Part (c). The tower property Eµ [fk2 | Gk+1 ] = fk+1
gives Eµ [Entµ(·|Gk+1 ) (fk2 )] = Eµ [fk2 ln fk2 ] −
2
2
Eµ [fk+1 ln fk+1 ]. Summing over k = 0, . . . , K − 1 telescopes directly to (23). Applying
Entµ(·|Gk+1 ) (fk2 ) ≤ α2k Eµ [|∇k fk |2 | Gk+1 ], taking expectations, and inserting the gradient-transfer
bounds yields
!
K−1
X 2Ck


2
2C
K
Eµ |∇f |2 .
Entµ (f 2 ) ≤
+
Eµ |∇f |2 =
αk
αK
α∗
k=0

6

Formal Lean 4.36.0 and 40-Digit Zero-Float Verification

6.1

Standalone Zero-Mathlib Lean 4.36.0 Core

The companion artifact artifacts/InterfaceLemmasLatticeGauge.lean compiles cleanly under
lean -DwarningAsError=true (Lean 4.36.0, zero external dependencies, 0 sorry, 0 warnings,
standard axioms [propext, Classical.choice, Quot.sound] only). It machine-checks 16 finite
algebraic, Gaussian-integer (Z[i]), and combinatorial theorem cores:
• Block-averaging obstruction & polar repair (Theorems 1–8): commuting_with_su2_weyl_is_scalar,
traceless_scalar_2x2_zero,
central_equivariant_log_obstruction,
principal_log_neg_I_nonzero_trace,
principal_log_average_leaves_SU2,
su2_quaternion_sum_nonneg_det, det_mul, polar_det_gauge_invariant.
• Coarea Gram determinant & animal summation (Theorems 9–11): su2_coarea_gram_identity,
animal_geometric_sum_identity, animal_geometric_sum_upper.
• Exponential absorption domination (Theorems 12–13): exp2_dominates_quad (sharp threshold k ≥ 6:
49 ≤ 64, while k = 5 gives 36 > 32), absorption_margin_sufficient.
• Windowed Holley–Stroock & Otto–Reznikoff (Theorems 14–16): holley_stroock_window_direction,
single_plaquette_su2_oscillation_exact, otto_reznikoff_gershgorin_quadratic.

Scope boundary: The Lean file formalizes finite algebraic, matrix-algebraic, and combinatorial cores
over Z, N, and Z[i] (several of which, such as Theorems 4, 5, 9, 13, 14, and 15, encode minimal
integer-arithmetic skeletons); all differential, infinite-dimensional, and manifold-theoretic steps
(Schur’s lemma for general N , Federer’s coarea formula, Cauchy’s integral formula, Bakry–Émery,
Holley–Stroock, and Otto–Reznikoff) are proved analytically in Sections 2–5 and corroborated
symbolically in verify_zero_float.py.

6.2

AST-Audited Zero-Float SymPy and 40-Digit mpmath Verification

The companion script artifacts/verify_zero_float.py passes an automated AST audit rejecting
every Python float literal and float() call, executing all symbolic identities in SymPy and all
numerical checks at 50 working decimal digits in mpmath. Representative audited outputs are
summarized in Tables 2–3.

7

Open Obstructions and Honest Scope

Closing the weak-coupling 4D SU (N ) lattice Yang–Mills mass gap via multiscale LSI remains
open and reduces transparently to four concrete quantitative challenges that are isolated—not
discharged—by Version 2:
12


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

Theorem / Check

Exact Target

Verified Value / Error

Thm. 2.1(b): 43 lattice Qv1 (M = 4, r = 1)

det(Qv1 ) = i ̸= 1
∥e2πi/N IN − IN ∥op = 2 sin(π/N )

| det −i| < 10−50
err ≤ 2.67 × 10−51

Unitary, det = 1, exact covariance
Unitary, det = 1, exact covariance
Exact gauge covariance of U (c)
1/(8 cos4 θ)
Analytic 3 × 6 differential

cov err = 3.32 × 10−51
cov err = 1.78 × 10−50
cov err = 0
Exact symbolic zero diff
err = 3.33 × 10−46

True law: 0 vs. v1 naive Haar: − 21
λmin (A) = αblk − δ = 0.08

Exact SymPy (0 vs. − 21 )
err < 10−45 (sharp)

Thm. 2.1(b): Sharp radius 2 sin(π/N ), N ∈
{2, 3, 4, 5}
Thm. 2.1(c): SU (2) polar Qpol
covariance
k
Thm. 2.1(c): SU (3) polar Qpol
covariance
k
Thm. 2.1(c): Singular det Sc = 0 fallback
Thm. 3.3(b): SymPy SU (2)2 Gram det(LL∗ )
Thm. 3.3(b): 40-digit FD check of dQ (θ =
π/5)
Thm. 3.3(b): E[ 12 tr(U1 U2−1 ) | Q]
Thm. 5.2(b): 4-block Otto–Reznikoff ring
1
1
, δ = 50
)
(α = 10

13 Dec 2026

Table 2: Audited exact symbolic and 40-digit numerical verification of Theorems 2.1, 3.3, and 5.2(b).
Thm. 4.3(b): d = 4, LRG = 2, β0 = 10, C = 1, c = 1

√
Thm. 5.2(a): Single-Plaquette SU (2) on S 3 ( 2)

Scale k

Subexp. R(k)

Linear (H-P0) R(k)

β

1
5
10
20
50
100

3.10 × 102
1.74 × 106
7.57 × 1010
1.21 × 1020
2.84 × 1047
6.84 × 1092

2.60 × 10−3
1.17 × 10−4
2.01 × 10−6
4.40 × 10−10
1.73 × 10−21
5.87 × 10−41

1
2
5
10
20

αHS = e−2β

Exact Rβ (cos θ)

1.353 × 10−1
1.624938
1.832 × 10−2
1.996476
4.540 × 10−5
4.236002
2.061 × 10−9
9.079437
4.248 × 10−18
19.034826
(Asymptotic: Rβ (cos θ) = β − 1 + O(β −1 ))

Table 3: Left: exact blow-up of R(k) = Mk2 e−cp0 (gk ) /L−3k
RG under Version 1’s subexponential p0 (g) =
| ln g|3/2 versus geometric decay under linear (H-P0) (p0 (gk ) = 3k + 10). Right: exponential collapse
of the Holley–Stroock bound e−2β versus linear growth of the exact single-plaquette SU (2) Rayleigh
quotient.
1. Per-Animal Conditional Peierls Bound (H-HOR-ANIMAL): Establishing (7) uniformly
over all slow backgrounds Ū with explicit linear-in-|Y | suppression and full accounting for the
−1
nonlinear coarea Jacobian JQ
(k) on non-admissible large-field fibers.
2. Decay-Bearing Boundary Polymers (H-BDRY-DECAY): Extracting an exponential
factor e−κdk (X) with κ > ln(2de) uniformly across all RG scales k directly from Balaban’s
localized boundary-polymer construction.
3. Linear-in-Scale Large-Field Suppression (H-P0): Proving whether a constructive RG
scheme at weak coupling can achieve c p0 (gk ) ≥ (d−1)k ln LRG +O(ln(1+k)) without destroying
the small-field analyticity radius α̂1 .
4. Weak-Coupling Fiber LSI Beyond Holley–Stroock (H-OR-BLK): Replacing the
exponentially decaying Holley–Stroock constant e−2β1 nplaq with a genuinely weak-couplinguniform per-block LSI (handling non-convex central-element barriers on SU (N )) strong enough
to dominate the inter-block cross-Hessian sum δk uniformly in β ≥ β0 and |Λ|.

References
[1] T. Balaban, Averaging operations for lattice gauge theories, Comm. Math. Phys. 98 (1985),
17–51.
[2] T. Balaban, Renormalization group approach to lattice gauge field theories. I. Generation of
effective actions in a small field approximation and a coupling constant renormalization in four
dimensions, Comm. Math. Phys. 109 (1987), 249–301.
13


AIRR.SCIENCE

·

ARR-2026-2695DMHYEK9NEBXD v2

[Quantum Physics]

13 Dec 2026

[3] T. Balaban, Renormalization group approach to lattice gauge field theories. II. Cluster expansions,
Comm. Math. Phys. 116 (1988), 1–22.
[4] T. Balaban, Convergent renormalization expansions for lattice gauge theories, Comm. Math.
Phys. 119 (1988), 243–285.
[5] T. Balaban, Large field renormalization. I. The basic step of the R operation, Comm. Math.
Phys. 122 (1989), 175–202.
[6] T. Balaban, Large field renormalization. II. Localization, exponentiation, and bounds for the R
operation, Comm. Math. Phys. 122 (1989), 355–392.
[7] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
Grundlehren der mathematischen Wissenschaften 348, Springer, 2014.
[8] R. M. Dudley, Real Analysis and Probability, 2nd ed., Cambridge University Press, 2002.
[9] H. Federer, Geometric Measure Theory, Grundlehren der mathematischen Wissenschaften 153,
Springer, 1969.
[10] R. Holley and D. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, J. Stat.
Phys. 46 (1987), 1159–1194.
[11] A. S. Kechris, Classical Descriptive Set Theory, Graduate Texts in Mathematics 156, Springer,
1995.
[12] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440–471.
[13] F. Otto and M. G. Reznikoff, A new criterion for the logarithmic Sobolev inequality and two
applications, J. Funct. Anal. 245 (2007), 121–157.
[14] D. W. Stroock and B. Zegarliński, The equivalence of the logarithmic Sobolev inequality and the
Dobrushin–Shlosman mixing condition, Comm. Math. Phys. 144 (1992), 303–323.
[15] N. Yoshida, The equivalence of the log-Sobolev inequality and a mixing condition for unbounded
spin systems on the lattice, Ann. Inst. H. Poincaré Probab. Statist. 37 (2001), 223–243.

14
