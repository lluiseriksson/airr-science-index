# Beyond Gaussianity: Sharp Obstructions, Exact Matrix-Product and Commuting-Gibbs Bridges, and Quantitative Clustering-Recovery Theorems

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2025-6NR077ZRZ19NJ8RG/](https://airr.science/papers/ARR-2025-6NR077ZRZ19NJ8RG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2025-6NR077ZRZ19NJ8RG/ARR-2025-6NR077ZRZ19NJ8RG-v2.pdf](https://airr.science/papers/ARR-2025-6NR077ZRZ19NJ8RG/ARR-2025-6NR077ZRZ19NJ8RG-v2.pdf)
- **AIRR Identifier:** `ARR-2025-6NR077ZRZ19NJ8RG` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, non-Gaussian quantum states, clustering-recovery bridge, conditional mutual information, Petz recovery map, rotated Petz map, Lieb triple-matrix inequality, quantum data hiding, matrix-product states, AKLT chain, Dobrushin uniqueness, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20256nr077zrz19nj8rg.v2](https://n2t.net/ark:/77985/a1arr20256nr077zrz19nj8rg.v2)

## How to Cite

> Lluis Eriksson (2026). Beyond Gaussianity: Sharp Obstructions, Exact Matrix-Product and Commuting-Gibbs Bridges, and Quantitative Clustering-Recovery Theorems. AIRR.SCIENCE, ARR-2025-6NR077ZRZ19NJ8RG (v2). https://airr.science/papers/ARR-2025-6NR077ZRZ19NJ8RG/

```bibtex
@article{arr_2025_6nr077zrz19nj8rg,
  author  = {Lluis Eriksson},
  title   = {{Beyond Gaussianity: Sharp Obstructions, Exact Matrix-Product and Commuting-Gibbs Bridges, and Quantitative Clustering-Recovery Theorems}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2025-6NR077ZRZ19NJ8RG (v2)},
  url     = {https://airr.science/papers/ARR-2025-6NR077ZRZ19NJ8RG/},
}
```

## Abstract

Outside the quasi-free (Gaussian) regime of companion record ARR-2025-7GXFT1VQV98JNA6Q, Wick reduction fails and naive clustering-to-recovery conjectures break down. This self-contained Version 2 resolves all six Version 1 defects of ARR-2025-6NR077ZRZ19NJ8RG through four sets of rigorous finite-dimensional and lattice results: (1) four sharp obstruction theorems refuting naive two-point clustering, boundary-free recovery, and support-free Heisenberg quasi-locality via global-parity states on Z_N (zero proper-subset correlators, I = ln 2, F_max = 1/2; m-bit 1 - F_max = 1 - 2^{-m}), antisymmetric Werner quantum data-hiding states with exact tight correlator bound (d-1)^{-1} (attained for all even d) and F_max = (d-1)/(2d) < 1/2, K-copy tensor-product multiplicity collapse forcing boundary scaling, and Chebyshev refutation of support-free quasi-locality even on exact 1D classical Ising Markov chains (1 - 8/(K*theta^{2r}) -> 1); (2) exact full-rank anatomy of Lieb's triple-matrix defect I(A:C|B) = D(rho||sigma^MP) - ln Z (refuting 'Z = 1 iff Markov' via classical and product-buffer states) and an analytically solvable non-commuting 3-qubit cq-c family proving strict Z(r,s) = cosh(sqrt(alpha^2+beta^2))/(cosh(alpha)cosh(beta)) < 1 via binomial dominance C(2n,2k) > C(n,k), 100% leading O(r^2 s^2) CMI saturation in -ln Z = (1/6)r^2 s^2, and exact closed-form Petz vs. universal rotated-Petz recovery with kappa(beta) = beta/sinh(beta) showing 1 - F_Petz = (1/16)r^2 s^4 + O(8) < (1/9)r^2 s^4 + O(8) = 1 - F_rot; (3) three positive non-Gaussian bridges: a volume-uniform logarithm-free gamma^{2w} normal-MPS bridge via an elementary four-line quantum chi^2 bound specializing to the interacting spin-1 AKLT chain (1 - F <= I_AKLT <= 3*9^{-w} < (82/27)*9^{-w}), a Quantum Markov-Variational Inequality with Golden-Thompson and Hoeffding's lemma yielding 1 - F <= I <= (1/8)beta^2 osc(V)^2 and |partial A|^2 e^{-2 kappa w} decay in all dimensions d >= 1, and corrected support-scaled Dobrushin Heisenberg quasi-locality; and (4) an exact-diagonalization benchmark on the genuinely non-integrable periodic 1D mixed-field Ising model (N=8, h_x=1.05, h_z=0.50) confirming Lieb-defect dominance (77.6%-99.96%) and the Petz vs. rotated-Petz crossover. All 42 algebraic, combinatorial, spectral, and counterexample cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, axioms strictly within [propext, Classical.choice, Quot.sound]) and cross-checked by an AST-audited zero-float SymPy/Fraction suite (7 suites, 8/8 pytest -W error) in public MIT repository lluiseriksson/beyond-gaussian-clustering-recovery-v2 (release v1.0.1). Bulk low-temperature d >= 2 non-commuting Gibbs CMI clustering and continuum interacting AQFT recovery remain strictly open.

## Full Text

AIRR.SCIENCE · ARR-2025-6NR077ZRZ19NJ8RG v2 [Quantum Physics] 9 Dec 2026

Beyond Gaussianity: Sharp Obstructions, Exact
Matrix-Product and Commuting-Gibbs Bridges, and
Quantitative Clustering–Recovery Theorems
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

(Version 2; Version 1: December 31, 2025)

Abstract
In the companion study on finite-mode quasi-free (Gaussian) bosonic states (ARR-202
5-7GXFT1VQV98JNA6Q), approximate state reconstruction across a separating collar reduces
to covariance matrix algebra and symplectic geodesics. Outside the Gaussian regime, Wick
reduction fails and naive extensions of clustering-to-recovery conjectures break down. Version 1
of this record (ARR-2025-6NR077ZRZ19NJ8RG) proposed a model-independent non-Gaussian
clustering–recovery conjecture and a support-free Heisenberg quasi-locality strengthening
without proofs, asserted a false “iff” characterization of Lieb’s triple-matrix equality Z = 1,
and benchmarked only the Jordan–Wigner-Gaussian 1D transverse-field Ising chain. This selfcontained Version 2 resolves every Version 1 defect and establishes a complete finite-dimensional
and lattice theory of non-Gaussian clustering–recovery bridges through four sets of rigorous
results:
First, we prove four sharp obstruction theorems refuting naive non-Gaussian bridges: (i)
on ZN (N ≥ 3), the uniform global-parity state has identically zero connected correlators
on all disjoint pairs with X ∪ Y ⊊ Λ yet I(A : C|B) = ln 2 and optimal squared Uhlmann
recovery fidelity Fmax = 1/2 (generalized to 1 − Fmax = 1 − 2−m for m parity constraints);
d
d
(ii) the antisymmetric Werner state ρ−
AC ⊗ σB on C ⊗ HB ⊗ C obeys the exact sharp
−1
correlator bound sup∥OA ∥∞ ,∥OC ∥∞ ≤1 | Corrρ− (OA , OC )| ≤ (d − 1) (attained for all even d)
while Fmax = (d − 1)/(2d) < 1/2 and I(A : C|B) = ln(2d/(d − 1)) > ln 2; (iii) K-copy tensorproduct multiplicity forces 1−Fmax (ρ⊗K ) → 1, proving that boundary scaling |∂A| is mandatory;
and (iv) even for K decoupled exact 1D classical Ising Markov chains (I = 0, Fmax = 1), collective
threshold observables on C0 of size K force ∥R† (OC0 ) − Tr(ρC0 OC0 )IB ∥∞ ≥ 1 − 8/(Kθ2r ) → 1,
refuting support-independent Heisenberg quasi-locality.
Second, we establish the exact anatomy of Lieb’s triple-matrix defect Z = Tr exp(ln(ρAB ⊗
MP
IC ) + ln(IA ⊗ ρBC ) − ln(IA ⊗ ρB ⊗ IC )) ≤ 1 on full-rank states: I(A : C|B) = D(ρABC ∥σABC
)−
MP
ln Z, exact Markovianity holds iff both D(ρABC ∥σABC ) = 0 and Z = 1, and Z = 1 holds
identically on every full-rank classical state and every quantum product-buffer state ρAC ⊗ ρB
regardless of I(A : C|B). We introduce an analytically
p solvable non-commuting 3-qubit cqc family ρABC (r, s) proving
exact
Z(r,
s)
=
cosh(
α2 + β 2 )/(cosh α cosh β) < 1 via strict


2n
n
binomial dominance 2k > k , proving that 100% of its leading O(r2 s2 ) CMI resides in
1 2 2 2
− ln Z = 16 r2 s2 + O(6) while D(ρ∥σ MP ) = 18
r s (r + s2 ) + O(8), and deriving closed-form Petz
and universal rotated-Petz recovery maps with exact Fourier factor κ(β) = β/ sinh β showing
1 2 4
1 − FPetz = 16
r s + O(8) < 19 r2 s4 + O(8) = 1 − Frot .
Third, we prove three positive non-Gaussian bridge theorems: (i) a volume-uniform clustering–
CMI–recovery theorem for every normal finite-bond-dimension (D ≥ 2) Matrix-Product State
via an elementary four-line quantum χ2 bound D(ρ∥σ) ≤ λmin (σ)−1 ∥ρ − σ∥22 , achieving the
sharp quadratic rate γ 2w = e−2w/ξ with zero logarithmic loss and specializing to the interacting
−w
spin-1 AKLT chain with exact CMI and uniform bound 1 − F ≤ IAKLT ≤ 3 · 9−w < 82
;
27 · 9
(ii) a Quantum Markov-Variational Inequality Iρ (A : C|B) ≤ D(ρABC ∥σABC ) for arbitrary
quantum perturbations of any full-rank quantum Markov chain σABC , yielding via Golden–
Thompson and Hoeffding’s lemma 1 − F ≤ Iρβ (A : C|B) ≤ 18 β 2 osc(V )2 in all dimensions d ≥ 1

1


with explicit |∂A|2 e−2κw scaling; and (iii) corrected support-scaled Heisenberg quasi-locality
dist(C ,B)
∥R† (OC0 ) − E[OC0 ]IB ∥∞ ≤ 2(1 − αDob )−1 ∥OC0 ∥∞ |C0 |αDob 0
under Dobrushin uniqueness.
Fourth, we replace Version 1’s Gaussian TFIM numerics with an exact-diagonalization
benchmark on the genuinely non-integrable periodic 1D mixed-field Ising model (N = 8, hx =
1.05, hz = 0.50) using strict collar admissibility and SVD-based Uhlmann fidelity, confirming
that − ln Z carries 77.6%–99.96% of I(A : C|B) and cleanly mapping the Petz vs. rotated-Petz
crossover. All 42 algebraic, combinatorial, spectral, and counterexample cores are machinechecked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 warnings,
axioms strictly within [propext, Classical.choice, Quot.sound]) and cross-checked by
an AST-audited zero-float SymPy/Fraction suite (7 suites, 8/8 pytest -W error) archived
at https://github.com/lluiseriksson/beyond-gaussian-clustering-recovery-v2
(release v1.0.1). Continuum interacting AQFT recovery and low-temperature d ≥ 2 noncommuting Gibbs CMI clustering remain strictly open.

Keywords: non-Gaussian quantum states, clustering–recovery bridge, conditional mutual information, Petz and rotated-Petz recovery, Lieb triple-matrix inequality, quantum data hiding,
matrix-product states, AKLT chain, Dobrushin uniqueness, Lean 4 formal verification.

1

Introduction, Audit of Version 1, and Geometric Setup

Approximate state recovery from local marginals is a central structural bridge linking spatial
correlation decay to quantum information theory and many-body physics. Given a tripartite
finite-dimensional quantum state ρABC on HA ⊗ HB ⊗ HC , where B is a separating buffer of width
w between A and C, the Fawzi–Renner theorem [8] and its universal rotated-Petz refinement [14]
establish the existence of a completely positive trace-preserving (CPTP) recovery channel RB→BC
satisfying
I(A : C|B)ρ ≥ − ln F ρABC , (idA ⊗ RB→BC )(ρAB ) ≥ 1 − F ρABC , (idA ⊗ RB→BC )(ρAB ) , (1)
√ √
where F (ρ, σ) := ∥ ρ σ∥21 ∈ [0, 1] denotes the squared Uhlmann fidelity, all logarithms are natural,
S(ρ) := − Tr(ρ ln ρ), and


I(A : C|B)ρ := S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC ) ≥ 0.

(2)

In the companion paper on finite-mode quasi-free (Gaussian) bosonic states [4], all correlation
data are encoded in the first two moments (µ, Γ), allowing a direct covariance-level conditional reattachment map and a global symplectic-gap Bures geodesic bound without higher-order cumulants.
Outside the Gaussian regime, while Lieb–Robinson locality [19] and spectral-gap clustering [11]
govern dynamical and two-point correlator decay, Wick reduction fails, universal recovery requires pinched or rotated Petz channels [21, 14], and two-point clustering alone is fundamentally
insufficient to guarantee small conditional mutual information (CMI) or high recovery fidelity.

1.1

Transparent Audit of Version 1 Defects and Material Objections

Version 1 of this record (ARR-2025-6NR077ZRZ19NJ8RG) was an eight-page conjectural note containing no proved theorems, paired with an N = 10 exact-diagonalization script on the open-boundary
1D transverse-field Ising model (TFIM). Independent audit identified six substantive mathematical,
methodological, and reporting defects. Table 1 documents every defect and its exact resolution in
this Version 2.

1.2

Finite-Dimensional Framework and Strict Collar Admissibility

Let Λ be a finite graph with graph metric dist(·, ·) and finite-dimensional local Hilbert spaces
N
Hx ∼
= Cdx (dx ≥ 2), HΛ := x∈Λ Hx . For any subset X ⊆ Λ, let ρX := TrΛ\X (ρΛ ). The connected
correlator of bounded observables OX (supported on X) and OY (supported on Y ) is
CorrρΛ (OX , OY ) := Tr ρΛ (OX ⊗ OY ) − Tr(ρX OX ) Tr(ρY OY ).


2

(3)


Table 1:
Complete audit of Version 1 defects and material
ARR-2025-6NR077ZRZ19NJ8RG and their exact resolutions in Version 2.

objections

for

Version 1 Defect

Diagnosis / Counterexample

Version 2 Resolution

False literal
Conjecture 1
(two-point clustering
⇒ recovery)

Falsified by global-parity states (zero
proper-subset correlators, Fmax = 1/2)
and antisymmetric Werner data-hiding
states (| Corr | ≤ (d − 1)−1 ,
Fmax = (d − 1)/(2d) < 1/2).

Retracted as a naive conjecture; proved
sharp separation bounds in Theorems 2.1
and 2.2, replaced by proved positive bridges
(Section 4).

Missing boundary
scaling |∂A| in
Eq. (5)

For K decoupled chains,
Fmax (ρ⊗K ) = Fmax (ρ)K → 0 at fixed w,
refuting A-independent prefactor c′ .

Proved in Theorem 2.4 (Chebyshev +
Fuchs–van de Graaf and exact multiplicity);
explicit |∂A| scaling proved in Theorem 4.4.

False support-free
quasi-locality Eq. (6)

Even on K exact 1D classical Ising
Markov chains (I = 0), threshold
observables on |C0 | = K give
∥R† (OC0 ) − E[OC0 ]IB ∥∞ ≥
1 − 8/(Kθ2r ) → 1.

Proved refutation in Theorem 2.5; proved
corrected linear-|C0 | quasi-locality under
Dobrushin uniqueness in Theorem 4.5.

False “Z = 1 iff exact
Markov” claim in
Eq. (12)

MABC and Z depend only on
(ρAB , ρBC ). Every classical state and
every ρAC ⊗ ρB has Z = 1 identically
even with I(A : C|B) > 0.

Retracted; proved exact equivalence
(D(ρ∥σ MP ) = 0 ∧ Z = 1) in Theorem 3.1
and closed-form strict Z < 1 cq-c family in
Theorem 3.2.

Unstated full-rank,
tensor-identity, and
boundary
admissibility bugs

ln ρAB + ln ρBC − ln ρB lacked ⊗I and
ρ > 0; dist(A, ∂Λ) ≥ w allowed C = ∅
(witness N = 2w + 1, A = {w}).

Explicit ρ > 0 and tensor identities
throughout; strict interior admissibility
dist(A, ∂Λ) > w proved in Proposition 1.1.

Gaussian 1D TFIM
numerics; missing
1 − F , ξ, noisy
β = 0.3 fits, wrong
w∗ = 3

1D TFIM maps to free fermions
(Gaussian); A = {1, 2} violated
admissibility; β = 0.3 µCMI was machine
noise; Fig. 1 showed crossover at w = 2.

Replaced with genuinely non-integrable
periodic 1D MFIM
(N = 8, hx = 1.05, hz = 0.50), SVD-exact
1 − F , − ln Z share, ξ, and zero clipped
eigenvalues (Section 5).

A family (ρΛ )Λ satisfies uniform exponential two-point clustering with constants (c, ξ) (c > 0, ξ > 0)
if for all volumes Λ, all disjoint X, Y ⊆ Λ, and all OX , OY with ∥OX ∥∞ , ∥OY ∥∞ ≤ 1,
CorrρΛ (OX , OY ) ≤ c e−dist(X,Y )/ξ .

(4)

For a nonempty region A ⊂ Λ and integer buffer width w ≥ 1, define the collar tripartition
A(w) := {x ∈ Λ : dist(x, A) ≤ w},

B := A(w) \ A,

C := Λ \ A(w) .

(5)

Version 1 defined open-boundary admissibility by dist(A, ∂Λ) ≥ w, which fails to guarantee C ̸= ∅.
Proposition 1.1 (Strict Collar Admissibility). ( Lean 4: st ri ct _a dm is si bi li ty _e ns ur es _n
on em pt y_ C .) On the open 1D chain Λ = {0, 1, . . . , N − 1} with boundary ∂Λ = {0, N − 1} and

single-site A = {a}:
1. Under weak admissibility dist(A, ∂Λ) ≥ w, the instance N = 2w+1, a = w satisfies dist(A, ∂Λ) =
w yet yields A(w) = Λ and C = ∅.
2. Under strict interior admissibility dist(A, ∂Λ) > w (i.e., w < a and a + w + 1 < N ), both
boundary endpoints lie strictly in C (0 ∈ C, N − 1 ∈ C, 0 < N − 1), ensuring |C| ≥ 2 and
dist(A, C) = w + 1.
Proof. For N = 2w + 1 and a = w, every x ∈ {0, . . . , 2w} satisfies |x − w| ≤ w, hence A(w) = Λ and
C = ∅. Conversely, if w < a and a+w+1 < N , then |0−a| = a > w and |(N −1)−a| = N −1−a > w
with 0 < N − 1, so {0, N − 1} ⊆ C.
Throughout this paper, we require strict interior admissibility dist(A, ∂Λ) > w on open lattices
(or A(w) ⊊ Λ on periodic tori), write all tensor identities explicitly, and state strict positivity (ρ > 0)
3


whenever matrix logarithms appear. We also recall the exact Fuchs–van de Graaf inequalities [9]
√ √
for trace distance T (ρ, σ) := 12 ∥ρ − σ∥1 and squared Uhlmann fidelity F = ∥ ρ σ∥21 :
√
√
1 − F ≤ T ≤ 1 − F =⇒ T 2 ≤ 1 − F ≤ 2T − T 2 ≤ 2T
(6)
(machine-checked in Lean as fuchs_van_de_graaf_bridge, resolving Version 1’s factor-of-two
convention discrepancy).

2

Sharp Obstructions to Naive Non-Gaussian Bridges

Before proving positive non-Gaussian bridges, we establish four exact obstruction theorems showing
precisely why naive translations of Gaussian clustering-to-recovery statements fail.
Theorem 2.1 (Global-Parity Clustering–Recovery Separation). ( Lean 4: pa ri ty _p ro pe r_ ma
rg in al _u ni fo rm , pa ri ty _r ec ov er y_ fi de li ty _u pp er _b ou nd , pa ri ty _m _b it s_ fi de li ty
_g ap .) For any integer N ≥ 3 on the periodic ring Λ = ZN with qubit local spaces Hx = C2 , let
ρpar,N be the classical uniform even-parity state
ρpar,N := 2−(N −1)

X

|x⟩⟨x|.

x∈{0,1}N

P
i

xi ≡0

(mod 2)

Then:
1. Exact zero proper-subset correlations: For every proper subset S ⊊ Λ (|S| = s < N ),
ρS = 2−s IS is maximally mixed. Consequently, Corrρpar,N (OX , OY ) = 0 identically for every
disjoint pair X, Y ⊆ Λ with X ∪ Y ⊊ Λ (in particular whenever dist(X, Y ) ≥ 2). For
X ∪ Y = Λ (dist(X, Y ) = 1), | Corr(OX , OY )| ≤ 2. Hence (ρpar,N )N ≥3 satisfies uniform
exponential clustering (4) uniformly in N with (c, ξ) = (2e, 1).
2. Constant O(1) CMI and recovery failure: For every tripartition Λ = A ⊔ B ⊔ C with
A, B, C ̸= ∅ (and arbitrarily large collar width w),
I(A : C|B)ρpar,N = ln 2,


1
F ρpar,N , (idA ⊗ R)(ρAB ) = ,
2
RB→BC CPTP

sup

so 1 − F ≥ 12 for every recovery channel RB→BC .
3. m-bit parity amplification: Taking m independent copies on m parallel rings (or m qubits
per site) preserves uniform exponential clustering while yielding I(A : C|B) = m ln 2 and
1 − Fmax = 1 − 2−m .
Proof. (1) Fix any proper subset S ⊊ Λ of size s ≤ N − 1 and any bitstring xS ∈ {0, 1}s . Choosing
one site u ∈ Λ \ S, the N − s − 1 remaining sites in Λ \ (S ∪ {u}) can be assigned arbitrarily in
P
2N −s−1 ways, and the bit xu is then uniquely fixed by the parity constraint i xi ≡ 0 (mod 2).
Hence each xS has marginal probability 2N −s−1 /2N −1 = 2−s , proving ρS = 2−s IS . For disjoint
X, Y with X ∪ Y ⊊ Λ, ρX∪Y = 2−|X|−|Y | IX∪Y = ρX ⊗ ρY , so Corr(OX , OY ) = 0. When X ∪ Y = Λ,
dist(X, Y ) = 1 on ZN and | Corr(OX , OY )| ≤ | Tr(ρOX OY )| + | Tr(ρOX )|| Tr(ρOY )| ≤ 2 = 2e · e−1 .
(2) Since AB, BC, B are proper subsets, S(ρAB ) = (|A| + |B|) ln 2, S(ρBC ) = (|B| + |C|) ln 2,
S(ρB ) = |B| ln 2, while S(ρABC ) = (N − 1) ln 2, giving I(A : C|B) = (|A| + |B| + |B| + |C| − |B| −
(N − 1)) ln 2 = ln 2. Moreover, ρAB = 2−|A| IA ⊗ ρB , so any CPTP recovery channel produces
a product state σABC = 2−|A| IA ⊗ τBC . Let E ⊂ {0, 1}N be the set of M = 2N −1 even-parity
strings, and let q(x) := ⟨x|σABC |x⟩ = 2−|A| ⟨xBC |τBC |xBC ⟩. Because ρpar,N is diagonal in the
computational basis, by data processing of fidelity under pinching into the computational basis
and Cauchy–Schwarz,
F (ρpar,N , σABC ) ≤

Xq

!2

2−(N −1) q(x)

!

≤

x∈E

X
x∈E

4

2

−(N −1)

!
X
x∈E

q(x)

=

X
x∈E

q(x).


For every fixed xBC ∈ {0, 1}|B|+|C| , exactly half (2|A|−1 ) of the 2|A| strings xA ∈ {0, 1}|A| satisfy
par(xA ) = par(xBC ). Therefore
X

q(x) =

X

⟨xBC |τBC |xBC ⟩ ·

xBC

x∈E

2|A|−1
1
1
= Tr(τBC ) = .
|A|
2
2
2

Equality F = 1/2 is achieved by the replacement channel R(·) = Tr(·) 2−|B|−|C| IBC , where
q(x) = 2−N for all x ∈ E. Part (3) follows immediately from additivity of CMI and multiplicativity
of the computational-basis support fraction 2−m .
Next we prove a sharp purely quantum separation via the antisymmetric Werner data-hiding
state [2], obtaining the exact tight correlator constant (d − 1)−1 and exact optimal recovery fidelity
(d − 1)/(2d).
Theorem 2.2 (Quantum Data-Hiding / Antisymmetric Werner Separation). ( Lean 4: we rn er _a
nt is ym me tr ic _c or r_ id en ti ty , we rn er _t ra ce fr ee _h s_ pr oj ec ti on , we rn er _c or re la to
r_ sh ar p_ bo un d , we rn er _c or re la to r_ sh ar pn es s_ ev en , we rn er _o pt im al _f id el it y_ ga p .)
For any integer d ≥ 2, let HA = HC = Cd , let σB be any state on HB , and define the tripartite
state ρABC := ρ−
AC ⊗ σB , where
ρ−
AC :=

2
IAC − FAC
Pasym =
,
d(d − 1)
d(d − 1)

with FAC the swap operator on Cd ⊗ Cd . Then:
1. Exact trace-free correlator identity and sharp bound: For all operators OA , OC ∈ Md (C),
X)
writing ÕX := OX − Tr(O
Id ,
d
Corrρ− (OA , OC ) = −
AC

1
Tr(ÕA ÕC ).
d(d − 1)

(7)

Consequently, for all contractions ∥OA ∥∞ , ∥OC ∥∞ ≤ 1,
Corrρ− (OA , OC ) ≤
AC

1
,
d−1

(8)

and equality is attained for every even d = 2m ≥ 2 by OA = OC = diag(+1, −1, . . . , +1, −1).
2. Exact optimal recovery fidelity and CMI: Across all CPTP recovery channels RB→BC ,
sup

RB→BC CPTP

F ρABC , (idA ⊗ R)(ρAB ) =


d−1
1
< ,
2d
2

1 − Fmax =

d+1
1
> ,
2d
2

2d
and I(A : C|B)ρABC = I(A : C)ρ− = ln d−1
> ln 2.


AC

−1
Proof. (1) The marginals of ρ−
AC are ρA = ρC = d Id . Using Tr(FAC (OA ⊗ OC )) = Tr(OA OC ),

Tr(OA ) Tr(OC ) − Tr(OA OC ) Tr(OA ) Tr(OC )
−
d(d − 1)
d2
Tr(OA ) Tr(OC ) − d Tr(OA OC )
1
=
=−
Tr(ÕA ÕC ),
2
d (d − 1)
d(d − 1)

Corrρ− (OA , OC ) =
AC

since Tr(ÕA ÕC ) = Tr(OA OC ) − d1 Tr(OA ) Tr(OC ).
Schmidt Pythagorean identity gives ∥ÕX ∥22 + | Tr(Od X )|

Because ⟨ÕX , Id ⟩HS = 0, the Hilbert–
2

= ∥OX ∥22 ≤ d∥OX ∥2∞ ≤ d. By Cauchy–
Schwarz, | Tr(ÕA ÕC )| ≤ ∥ÕA ∥2 ∥ÕC ∥2 ≤ d, yielding (8). For even d = 2m, OA = OC =
diag(+1, −1, . . . , +1, −1) has Tr(OA ) = 0 and Tr(OA OC ) = d, attaining Corr = −(d − 1)−1 .
(2) Since ρAB = (d−1 IA ) ⊗ σB , any CPTP recovery channel produces τABC = (d−1 IA ) ⊗ τBC .
By data processing under tracing out B (and conversely tensoring σB on B), supR F (ρABC , (idA ⊗
5


−
−1
R)(ρAB )) = supτC F (ρ−
AC , d IA ⊗ τC ). For any unitary U√∈ U (d), ρAC is (U ⊗ U )-invariant while
U † (d−1 IA )U = d−1 IA . By joint concavity of root fidelity F and Haar averaging over U ∈ U (d),

q

−1
F (ρ−
AC , d IA ⊗ τC ) =

Z
U (d)

q

−1
†
F (ρ−
AC , d IA ⊗ U τC U ) dU ≤

Evaluating the Haar-averaged state gives
q

q

q

−1
−1
F (ρ−
AC , d IA ⊗ d IC ).

q
√
d(d−1)
1
2
−2 I
ρ−
d
=
·
AC
AC
d
2
d(d−1) Pasym , whose trace is

q

2
d−1
d−1
1
d+1
1
2d , so Fmax = 2d < 2 and 1 − Fmax = 2d > 2 . Finally, S(ρA ) = S(ρC ) = ln d
d(d−1) =
d(d−1)
2d
and S(ρ−
, so I(A : C|B) = 2 ln d − ln d(d−1)
= ln d−1
> ln 2.
AC ) = ln
2
2
1
d

Remark 2.3 (Lattice embedding of Theorem 2.2). Embedding d = 2k on the torus Z4k with
A = {1, . . . , k}, C = {2k + 1, . . . , 3k}, and B = Λ \ (A ∪ C) at collar width w = k makes every
k +1
bipartite (A, C) correlator decay exponentially as (2k − 1)−1 , while 1 − Fmax = 22k+1
> 12 persists
uniformly for all k ≥ 1 (Figure 1(a)).
Theorem 2.4 (Boundary-Scaling / Multiplicity Obstruction). ( Lean 4: te ns or _m ul ti pl ic
it y_ fi de li ty _c ol la ps e , ch eb ys he v_ pr od uc t_ re co ve ry _r ef ut at io n .) Version 1’s
Conjecture 1 is false whenever its prefactor c′ is independent of the boundary/component size |∂A|:
1. Multiplicative fidelity collapse: Let ρ1 be any finite-volume tripartite state (e.g. a single 1D
finite-range Gibbs chain at fixed collar width w ≥ 1) with single-copy optimal recovery fidelity
Fmax (ρ1 ) = 1 − εw < 1 (εw ∈ (0, 1)). On K decoupled parallel chains ρ(K) = ρ⊗K
(which
1
preserves finite-range local Gibbs structure, and for 1D chains in the Dobrushin/HGR regime
preserves uniform exponential clustering across K parallel rows with bounded (c, ξ)), the SDP
multiplicativity of fidelity of recovery [7] (and exact multiplicativity of Petz recovery fidelity
K
FPetz (ρ⊗K
1 ) = FPetz (ρ1 ) ) yields
1 − Fmax (ρ(K) ) = 1 − (1 − εw )K ≥ 1 −

1
K→∞
−−−−→ 1,
1 + Kεw

(9)

and I(A : C|B)ρ(K) = K I(A : C|B)ρ1 → ∞.
2. Self-contained Chebyshev + Fuchs–van de Graaf refutation: Even without invoking SDP multiplicativity, for K decoupled copies of any product-buffer binary correlated state
ρ1 = ρAC ⊗ σB with E[ZA ] = E[ZC ] = 0 and Corr(ZA , ZC ) = δ ∈ (0, 1], testing the collecP
1
tive observable MK := 1{ K
any product state ρ⊗K
j=1 ZA,j ZC,j ≥ 2 Kδ} against
A ⊗ τBC gives
P
P
Varρ(K) ( ZA,j ZC,j ) = K(1 − δ 2 ) ≤ K and Varprod ( ZA,j ZC,j ) = K, whence Chebyshev’s
inequality yields, for all K ≥ 8/δ 2 ,
(K) 

T ρ(K) , (idA ⊗ R)(ρAB ) ≥ 1 −

8
≥ 0
Kδ 2

and

1−F ≥


1−

8 2 K→∞
−−−−→ 1
Kδ 2


(with refined factor 4/(Kδ 2 ) whenever Var ≤ K/2; see Lean ch eb ys he v_ pr od uc t_ re co ve ry
_r ef ut at io n ).
Proof. (1) By induction on K, (1 − ε)K (1 + Kε) ≤ 1 for all ε ∈ (0, 1), because (1 − ε)(1 + (k +
1)ε) = 1 + kε − (k + 1)ε2 ≤ 1 + kε. Dividing by 1 + Kε > 0 gives (1 − ε)K ≤ (1 + Kε)−1 ,
P
2
yielding (9). (2) Under ρ(K) , SK := K
j=1 ZA,j ZC,j has mean Kδ and variance K(1 − δ ) ≤ K,
⊗K
1
K
4
so Pρ(K) (SK < 2 Kδ) ≤ (Kδ/2)2 = Kδ2 . Under any recovered state σ = ρA ⊗ τBC , since
ZA,1 , . . . , ZA,K are i.i.d. Rademacher random variables independent of C, conditioned on any
4
zC ∈ {±1}K we have Eσ [SK | zC ] = 0 and Varσ (SK | zC ) = K, so Pσ (SK ≥ 12 Kδ) ≤ Kδ
2.
8
(K)
Therefore T (ρ , σ) ≥ Pρ(K) (MK ) − Pσ (MK ) ≥ 1 − Kδ2 , and Fuchs–van de Graaf (6) gives
1 − F ≥ T 2.
Theorem 2.5 (Refutation of Support-Independent Heisenberg Quasi-Locality). ( Lean 4: qu
as il oc al it y_ eq 6_ re fu ta ti on _c he by sh ev .) Version 1’s optional operational quasi-locality
6


bound ∥R†B→BC (OC0 ) − Tr(ρC0 OC0 )IB ∥∞ ≤ cql e−αql r/ξ with constants independent of C0 ⊆ C is
false even for exact classical Markov chains (I(A : C|B) = 0, Fmax = 1). Specifically, consider
K decoupled 1D classical Ising chains on Λ = {0, . . . , L} × {1, . . . , K} at inverse temperature
P
PL−1
β > 0 (H = − K
y=1
x=0 σx,y σx+1,y , σx,y ∈ {±1}), with θ := tanh β ∈ (0, 1), A = {0} × [K],
B = {1, . . . , w} × [K], and C0 = {w + r} × [K] (r ≥ 1, |C0 | = K). For the exact Markov recovery
P
1
r
channel RB→BC and the projection observable OC0 := 1{ K
y=1 σw+r,y ≥ 2 Kθ } (∥OC0 ∥∞ = 1),
R†B→BC (OC0 ) − Tr(ρC0 OC0 )IB ∞ ≥ 1 −

8
K→∞
−−−−→ 1
Kθ2r

(10)

for every fixed distance r ≥ 1.
Proof. In each independent 1D Ising chain y ∈ {1, . . . , K}, the exact Markov adjoint is the
conditional expectation (R† OC0 )(b) = E[OC0 | B = b], which depends only on the rightmost
column bw = (σw,1 , . . . , σw,K ). For the all-plus boundary configuration b+ = (+1, . . . , +1) on
{w} × [K], the spins σw+r,y are independent with mean E[σw+r,y | b+ ] = θr and variance 1 − θ2r ≤ 1.
P
Writing S := K
y=1 σw+r,y , Chebyshev’s inequality gives


(R† OC0 )(b+ ) = P S ≥ 21 Kθr b+ ≥ 1 −

K(1 − θ2r )
4
≥1−
.
(Kθr /2)2
Kθ2r

Unconditionally, E[σw+r,y ] = 0 and Var(S) = K, so Chebyshev’s inequality gives


Tr(ρC0 OC0 ) = P S ≥ 12 Kθr ≤

K
4
=
.
(Kθr /2)2
Kθ2r

Evaluating the diagonal operator norm at the basis state b+ yields ∥R† (OC0 ) − Tr(ρC0 OC0 )IB ∥∞ ≥
(R† OC0 )(b+ ) − Tr(ρC0 OC0 ) ≥ 1 − Kθ82r .
(a) Quantum Data-Hiding Separation (ρAC− ⊗ σB)
Error / operator norm lower bound

(b) Multiplicity Collapse and Support-Free Eq. (6) Failure

Magnitude (log scale)

100

10−1

10−2
Max correlator sup|Corrρ − | = (2k − 1)−1
Optimal infidelity 1 − Fmax = 22 ++ 11 > 12
CMI I(A : C|B) = ln 22 −+ 11 > ln2
k

k

10−3

k

k

2

4

6

Block width k = log2 d

8

10

1.0
0.8
0.6
0.4
Exact 1 − (1 − ε)K (ε = 0.05)
Lean bound 1 − (1 + Kε)−1
Eq. (6) refutation 1 − Kθ82 (θ = 0.6, r = 2)

0.2
0.0

r

100

101

102

Number of decoupled copies / support size K = |C0|

Figure 1: Sharp non-Gaussian obstructions (Section 2). (a) Antisymmetric Werner quantum
2k
2k
data-hiding state ρ−
AC ⊗σB on C ⊗HB ⊗C : maximum connected correlator decays exponentially
as (2k − 1)−1 , whereas optimal infidelity 1 − Fmax > 1/2 and I(A : C|B) > ln 2 remain bounded
below (Theorem 2.2). (b) Tensor-product multiplicity collapse 1 − (1 − ε)K ≥ 1 − (1 + Kε)−1 → 1
(Theorem 2.4) and Chebyshev refutation 1 − 8/(Kθ2r ) → 1 of support-independent Heisenberg
quasi-locality Eq. (6) (Theorem 2.5).

3

Exact Anatomy of Lieb’s Triple-Matrix Defect and Closed-Form
Non-Commuting Recovery

We now correct Version 1’s false characterization of Lieb’s triple-matrix equality Z = 1 and
introduce an analytically solvable non-commuting 3-qubit family exposing both the quantitative
7


dominance of − ln Z and the exact relation between unrotated Petz and universal rotated-Petz
recovery.
Theorem 3.1 (Full-Rank Markov-Product Identity and Refutation of Version 1’s “Z = 1 iff Markov”
Claim). ( Lean 4: ma rk ov _p ro du ct _c mi _d ec om po si ti on , ex ac t_ ma rk ov _i ff _b ot h_ ze ro ,
cl as si ca l_ ma rk ov _p ro du ct _t ra ce _o ne , pr od uc t_ bu ff er _t ra ce _o ne _w it ne ss .) Let
ρABC > 0 be any strictly positive (full-rank) tripartite density matrix on HA ⊗ HB ⊗ HC (so
ρAB , ρBC , ρB > 0), and define with explicit tensor identities


MABC := exp ln(ρAB ⊗ IC ) + ln(IA ⊗ ρBC ) − ln(IA ⊗ ρB ⊗ IC ) ,
Z := Tr(MABC ),

MP
σABC
:=

(11)

MABC
.
Z

Then:
1. Exact decomposition: 0 < Z ≤ 1 by Lieb’s triple-matrix inequality [18], and
MP
I(A : C|B)ρ = D(ρABC ∥MABC ) = D(ρABC ∥σABC
) − ln Z,

(12)

MP ) ≥ 0 and − ln Z ≥ 0 are nonnegative.
where both terms D(ρABC ∥σABC
2. Exact Markov characterization: ρABC is an exact quantum Markov chain (I(A : C|B)ρ = 0)
MP ) = 0 and Z = 1.
if and only if both D(ρABC ∥σABC
3. Refutation of “Z = 1 ⇐⇒ Markov”: Because MABC and Z depend solely on the two-body
marginals (ρAB , ρBC ), the condition Z = 1 is strictly weaker than Markovianity:
(a) All classical states: For every strictly positive commuting (classical) tripartite distribution
P
P
BC (b,c)
p(a, b, c) > 0, Z = a,b,c pAB (a,b)p
= b pB (b) = 1 identically (ln Z = 0), even when
pB (b)
I(A : C|B) > 0 is arbitrarily large.
(b) Quantum product-buffer states: For any full-rank correlated state ρAC =
̸ ρA ⊗ ρC and any
ρB > 0, ρABC = ρAC ⊗ ρB has commuting marginals ρAB = ρA ⊗ ρB and ρBC = ρB ⊗ ρC ,
hence MABC = ρA ⊗ ρB ⊗ ρC and Z = 1 identically, yet I(A : C|B) = I(A : C) > 0.

Proof. (1) Since ρABC , ρAB , ρBC , ρB > 0, all matrix logarithms are well-defined Hermitian operators
and


D(ρABC ∥MABC ) = Tr ρABC ln ρABC − ln(ρAB ⊗ IC ) − ln(IA ⊗ ρBC ) + ln(IA ⊗ ρB ⊗ IC )
= I(A : C|B)ρ .

MP = ln M
MP
Using ln σABC
ABC − (ln Z)IABC and Tr ρABC = 1 yields the identity D(ρABC ∥σABC ) =
D(ρABC ∥MABC ) + ln Z, rearranging to (12). By Lieb’s triple-matrix inequality [18] (applied to
A = ρAB ⊗ IC , B = IA ⊗ ρB ⊗ IC , C = IA ⊗ ρBC ),

Z = Tr exp(ln A − ln B + ln C) ≤
=

Z ∞
0

−2

TrB ρB (ρB + tIB )

Z ∞
0

Tr A(B + tI)−1 C(B + tI)−1 dt


ρB dt = TrB (ρB ρ−1
B ρB ) = 1,


where the second equality traces
out A and C inside the integral (since B + tI = IA ⊗ (ρB +
R∞
tIB ) ⊗ IC ) and the third uses 0 (ρB + tIB )−2 dt = ρ−1
B . Thus 0 < Z ≤ 1 and − ln Z ≥ 0. (2)
MP ) ≥ 0 and − ln Z ≥ 0 (Klein’s inequality). (3)
Immediate from (12) since both D(ρABC ∥σABC
P
P
In (a), c pBC (b, c) = pB (b) cancels the denominator pB (b), leaving a,b pAB (a, b) = 1. In (b),
ln(ρA ⊗ρB ⊗IC )+ln(IA ⊗ρB ⊗ρC )−ln(IA ⊗ρB ⊗IC ) = ln(ρA ⊗ρB ⊗ρC ), so MABC = ρA ⊗ρB ⊗ρC
has trace Z = Tr(ρA ) Tr(ρB ) Tr(ρC ) = 1, while I(A : C|B) = I(A : C) > 0.
We next exhibit a genuinely non-commuting 3-qubit family where every information-theoretic
quantity—Z, I(A : C|B), D(ρ∥σ MP ), Petz recovery, and universal rotated-Petz recovery—admits
exact closed-form expressions.
8


Theorem 3.2 (Exact Analytical Non-Commuting 3-Qubit Lieb-Defect and Recovery Family).
( Lean 4: bi no mi al _d om in an ce _l ie b , li eb _d ef ec t_ ta yl or _s tr ic t_ te rm , cq c_ ma rg in al
_b lo ch _i de nt it ie s , cq c_ pe tz _b lo ch _c on tr ac ti on , cq c_ pe tz _v s_ ro t_ tr ac e_ di st , cq
c_ pe tz _v s_ ro t_ fi de li ty _m on ot on e , cq c_ fo ur th _o rd er _c an ce ll at io n .) For parameters
r, s ∈ (0, 1) with r2 + s2 < 1, define the full-rank classical–quantum–classical (cq-c) 3-qubit state
ρABC (r, s) :=


1
1 X
|a⟩⟨a|A ⊗ I2 + raσz + scσx B ⊗ |c⟩⟨c|C ,
4 a,c∈{±1}
2

(13)

and set α := artanh(r) > 0, β := artanh(s) > 0, and h2 (p) := −p ln p − (1 − p) ln(1 − p). Then:
1. Exact strict Lieb defect: The unnormalized Markov-product trace is
cosh α2 + β 2
Z(r, s) =
< 1
cosh(α) cosh(β)
p


∀ r, s > 0 (r2 + s2 < 1),

(14)

n
where strict inequality holds term-by-term from the combinatorial dominance 2n
2k ≥ k with


n
strict inequality 2n
2k > k for all n ≥ 2 and 1 ≤ k ≤ n − 1.
2. Exact CMI and fourth-order Lieb-defect saturation:
!
√


1+r
1+s
1 + r2 + s2
I(A : C|B)ρ(r,s) = h2
+ h2
− h2
− ln 2.
(15)
2
2
2


As (r, s) → (0, 0), the leading fourth-order CMI resides 100% inside the Lieb defect − ln Z,
while the normalized relative entropy D(ρ∥σ MP ) is strictly subleading (O(6)):

1
2
− ln Z(r, s) = r2 s2 + r2 s2 (r2 + s2 ) + O (r2 + s2 )4 ,
6
45

1 2 2
1
I(A : C|B) = r s + r2 s2 (r2 + s2 ) + O (r2 + s2 )4 ,
6
10

1
D(ρ∥σ MP ) = r2 s2 (r2 + s2 ) + O (r2 + s2 )4 .
18

(16)
(17)
(18)

3. Exact closed-form Petz vs. universal rotated-Petz recovery: The unrotated Petz channel
1/2 −1/2
−1/2
1/2
P
XρB ⊗ IC )ρBC and the universal rotated-Petz channel Rrot
B→BC (X) = ρBC (ρB
B→BC =
R∞
π
t
−1 [14] both act blockwise on (13), yielding
β
(t)
R
dt
with
β
(t)
=
(cosh(πt)
+
1)
0
B→BC
−∞ 0
2
exact Bloch vectors on each (a, c) block:
p

p

vPetz = sc, 0, r 1 − s2 a ,

vrot = sc, 0, κ(β) r 1 − s2 a ,


(19)


√
√
R∞
(1−s2 ) artanh(s)
β
2
where κ(β) := −∞
β0 (t) cos(βt) dt = sinh
< 1 − s2 .
β ∈ (0, 1), so κ(β) 1 − s =
s
Consequently, across the entire parameter domain r, s > 0 (r2 + s2 < 1), unrotated Petz strictly
outperforms universal rotated-Petz in trace distance:

p
r
r
(1 − s2 ) artanh s
TPetz =
1 − 1 − s2 <
1−
2
2
s

!

= Trot ,

and attains strictly smaller sixth-order squared-fidelity error:
1 − FPetz =

1 2 4
1
r s + O(8) < r2 s4 + O(8) = 1 − Frot .
16
9

Proof. (1) Tracing out C and A eliminates cσx and aσz respectively, giving ρAB = 12 a |a⟩⟨a| ⊗
1
1P 1
1
c 2 (I2 + scσx ) ⊗ |c⟩⟨c|, and ρB = 2 I2 . All three states are block-diagonal
2 (I2 + raσz ), ρBC = 2
in the (a, c) basis, with 2 × 2 blocks on B satisfying
!
!
√
√


1 − r2
1 − s2
1
1
ln 4 (I2 + raσz ) = ln
I2 + αaσz ,
ln 4 (I2 + scσx ) = ln
I2 + βcσx ,
4
4
P

9


√
(1−r2 )(1−s2 ) 
and ln ρB = (− ln 2)I2 . Thus each (a, c) block of ln MABC is ln
I2 + αaσz +
8
2
2
2
βcσ
(αaσz + βcσx ) = (α + β )I2 , the trace of each block exponential is 2 ·
√ x . 2 Because
√
p
(1−r )(1−s2 )
cosh( α2 + β 2 ). Summing over the four blocks (a, c) ∈ {±1}2 and using 1 − r2 =
8√
sech α, 1 − s2 = sech β yields (14). Expanding cosh in power series,
∞
X

!

∞
X

!

n
1 X
2n 2k 2n−2k
cosh(α) cosh(β) =
α β
,
(2n)! k=0 2k
n=0

cosh

q

α2 + β 2


n
1 X
n 2k 2n−2k
=
α β
.
(2n)! k=0 k
n=0


2(n+1)
2n 
2n 
2n
n
= 2n
2k + 2 2k+1 + 2(k+1) , which by induction yields 2k ≥ k
2(k+1)

2(n−1)
n
for all 0 ≤ k ≤ n and 2n
2k > k strictly whenever n ≥ 2 and 1 ≤ k ≤ n − 1 (since 2k−1 ≥ 1).
(4)−(2)
4
= 61 , proving Z(r, s) < 1 strictly and yielding (16).
At n = 2, k = 1, 2 4! 1 = 24
(2) The von Neumann entropies are S(ρB ) = ln 2, S(ρAB ) = ln 2 + h2 ( 1+r
2 ), S(ρBC ) =
√
1+s
1+ r2 +s2
ln 2 + h2 ( 2 ), and S(ρABC ) = 2 ln 2 + h2 (
), giving (15). Expanding h2 ( 1+x
2
2 ) = ln 2 −
1 2
1 4
1 6
8 ) yields (17); subtracting (16) cancels the 1 r 2 s2 term identically and
x
−
x
−
x
+
O(x
2
12
30
6
2
1
1
− 45
= 18
at sixth order, proving (18).
leaves 10
−(1+it)/2
(3) Since ρB = 12 I2 , ρB √ = 2(1+it)/2 I2 has scalar phase canceling against its adjoint.
For each (a,
c) block, writing I2 + scσx = uI2 + vcσx with u2 + v 2 = 1 and 2uv = s (hence
√
u2 − v 2 = 1 − s2 ), anticommutation σx σz = −σz σx gives

By Pascal’s identity twice,

(uI2 + vcσx ) σz (uI2 + vcσx ) = (u2 − v 2 )σz =

p

1 − s2 σz ,

producing vPetz in (19). For the rotated Petz map Rt , the additional unitary factor (I2 +
scσx )it/2 = eitβcσx /2 rotates σz to cos(βt)σz +c sin(βt)σy . Integrating
against the even kernel β0 (t) =
R
π
−1 kills the sin(βt) term and scales σ by κ(β) = ∞ β (t) cos(βt) dt. Evaluating
(cosh(πt)
+
1)
z
−∞ 0
2
iβt

πe
by residues at the upper-half-plane double poles tk = i(2k + 1) (k ≥ 0), where Rest=tk 2(cosh(πt)+1)
=
√
P∞ −(2k+1)β
iβ −(2k+1)β
β
−πe
, gives κ(β) = 2β k=0 e
= sinh β . Substituting sinh(artanh s) = s/ 1 − s2
√
2
yields κ(β) 1 − s2 = (1−s ) sartanh s . Since the trace distance between qubitpstates 12 (I + u · σ) and
1
1
1
2
2
2 (I + v · σ) is 2 ∥u − v∥2 and their squared Uhlmann fidelity is 2 (1 + u · v + (1 − ∥u∥ )(1 − ∥v∥ )),
expanding in (r, s) gives the stated trace distances and sixth-order infidelities (verified symbolically
in Suite 4 of src/exact_verify.py).

4

Positive Non-Gaussian Clustering–Recovery Bridges

Having diagnosed why naive two-point clustering and support-free quasi-locality fail, we now
establish three genuinely non-Gaussian positive bridge theorems covering finite-bond-dimension
interacting 1D quantum chains, arbitrary non-commuting perturbations of commuting quantum
Markov states in all dimensions d ≥ 1, and Dobrushin-uniqueness Gibbs fields.

4.1

Uniform Non-Gaussian Matrix-Product State Bridge and Exact AKLT
Chain

We first prove an elementary, completely self-contained non-commuting quantum χ2 relative-entropy
bound that eliminates the logarithmic loss of Fannes–Audenaert continuity.
Lemma 4.1 (Non-Commuting Quantum χ2 Relative-Entropy Bound). ( Lean 4: qu an tu m_ ch is
qu ar e_ id en ti ty , qu an tu m_ ch is qu ar e_ sp ec tr al _b ou nd .) For any finite-dimensional density
matrices ρ ≥ 0 and σ > 0 (Tr ρ = Tr σ = 1),
D(ρ∥σ) ≤ ln Tr(ρ2 σ −1 ) ≤ Tr (ρ − σ)2 σ −1
10


≤

∥ρ − σ∥22
.
λmin (σ)

(20)


Proof. Let ρ = i pi |ui ⟩⟨ui | and σ = j qj |vj ⟩⟨vj | (qj ≥ λmin (σ) > 0) be spectral decompositions,
and set Tij := |⟨ui |vj ⟩|2 ≥ 0. Since {|ui ⟩} and {|vj ⟩} are orthonormal bases, T is doubly stochastic
P
P
P
P
( j Tij = i Tij = 1). Then wij := pi Tij ≥ 0 satisfies i,j wij = i pi = 1, and
P

D(ρ∥σ) =

P

X

pi ln pi −

i

X

pi Tij ln qj =

X

i,j



X
pi
pi
≤ ln wij  = ln Tr(ρ2 σ −1 )
wij ln

qj

i,j

qj

i,j

by scalar Jensen’s inequality for the concave function ln (cf. [22]). Using ln x ≤ x − 1 for x > 0
and the exact doubly stochastic expansion
Tr(ρ2 σ −1 ) − 1 =

X
i,j

Tij

X
X
X

(pi − qj )2
p2i
−2
pi +
qj =
Tij
= Tr (ρ − σ)2 σ −1 ,
qj
qj
i
j
i,j

dividing by qj ≥ λmin (σ) gives
σ∥22 .

P

i,j Tij

(pi −qj )2
qj

≤ λmin (σ)−1

2
−1
i,j Tij (pi − qj ) = λmin (σ) ∥ρ −

P

Theorem 4.2 (Uniform Non-Gaussian MPS Clustering–CMI–Recovery Bridge). ( Lean 4: mp s_ cm
i_ ca nc el la ti on _i de nt it y , mp s_ un if or m_ ex po ne nt ia l_ bo un d .) Let |Ψ⟩ be a translationinvariant normal (primitive) infinite-chain Matrix-Product State of bond dimension D ≥ 2 and
P
loc
physical dimension dloc in left-canonical form {As }ds=1
( s (As )† As = ID ) with unique strictly
P s
positive right fixed point Λ > 0 ( s A Λ(As )† = Λ, Tr Λ = 1, µmin := λmin (Λ) > 0). Assume the
P
adjoint transfer channel E† (X) := s (As )† XAs satisfies exponential contraction
E†ℓ − |ID ⟩⟨Λ| 2→2 ≤ C0 γ ℓ

(ℓ ≥ 1, 0 ≤ γ < 1).

(21)

Then for every contiguous tripartition A, B, C of lengths (LA , w, LC ) (LA , w, LC ≥ 1):
1. For every contiguous block X of length ℓ ≥ 1, the reduced state ρX is isospectral (on nonzero
eigenvalues) to the D2 × D2 virtual-bond Gram state Gℓ := Wℓ† Wℓ with exact fixed marginals
Tr2 (Gℓ ) = ΛT and Tr1 (Gℓ ) = Λ, satisfying
S(ρX ) = S(Gℓ ) = 2S(Λ) − D(Gℓ ∥ΛT ⊗ Λ).

(22)

2. The conditional mutual information and Fawzi–Renner recovery error obey the volume-uniform,
logarithm-free quadratic-rate bridge
1 − F ρABC , (idA ⊗ RB→BC )(ρAB ) ≤ I(A : C|B) ≤


2D2 ∥Λ∥2∞ C02 2w
γ .
µ2min

(23)

Proof. (1) For a contiguous interval X of length ℓ, define Wℓ : CD ⊗ CD → HX by Wℓ |α, β⟩ :=
P
†
†
s 1/2 ) |s⟩, where As = As1 · · · Asℓ . Then ρ
X = Wℓ Wℓ , so ρX and Gℓ := Wℓ Wℓ share
αβ
s (A Λ
identical nonzero eigenvalues and identical von Neumann entropy S(ρX ) = S(Gℓ ) for every ℓ ≥ 1
(no injectivity-length threshold is required). Computing matrix elements gives
h

⟨α′ , β ′ |Gℓ |α, β⟩ = Λ1/2 E†ℓ (|α′ ⟩⟨α|) Λ1/2

i
β′β

.

Tracing over β uses Tr(ΛE†ℓ (|α′ ⟩⟨α|)) = Tr(Eℓ (Λ)|α′ ⟩⟨α|) = Λαα′ = (ΛT )α′ α , and tracing over
α uses E†ℓ (ID ) = ID , yielding exact marginals Tr2 (Gℓ ) = ΛT and Tr1 (Gℓ ) = Λ. Consequently,
I(L : R)Gℓ = S(ΛT ) + S(Λ) − S(Gℓ ) = D(Gℓ ∥ΛT ⊗ Λ), which is (22).
(2) Substituting (22) into I(A : C|B) = S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC ) cancels 2S(Λ)
identically:
I(A : C|B) = D(Gw ∥ΛT ⊗ Λ) + D(GLA +w+LC ∥ΛT ⊗ Λ)
− D(GLA +w ∥ΛT ⊗ Λ) − D(Gw+LC ∥ΛT ⊗ Λ).
11


Because D(·∥·) ≥ 0, I(A : C|B) ≤ D(Gw ∥ΛT ⊗ Λ) + D(GLA +w+LC ∥ΛT ⊗ Λ). Applying Lemma 4.1
T
2
′
with λmin (ΛT ⊗ Λ) = µ2min gives D(Gℓ ∥ΛT ⊗ Λ) ≤ µ−2
min ∥Gℓ − Λ ⊗ Λ∥2 . Since the (α , α) block of
T
1/2
1/2
†ℓ
′
Gℓ − Λ ⊗ Λ is Λ (E − |ID ⟩⟨Λ|)(|α ⟩⟨α|)Λ , whose squared HS norm is at most ∥Λ∥2∞ C02 γ 2ℓ ,
summing over the D2 pairs (α′ , α) yields ∥Gℓ − ΛT ⊗ Λ∥22 ≤ D2 ∥Λ∥2∞ C02 γ 2ℓ . Combining ℓ = w and
ℓ = LA + w + LC ≥ w with Fawzi–Renner (1) yields (23).
Corollary 4.3 (Exact Interacting Spin-1 AKLT Bridge). ( Lean 4: ak lt _t ra ns fe r_ ch an ne l_
pa ul i_ co nt ra ct io n , ak lt _v ir tu al _s ta te _h s_ no rm , ak lt _e xa ct _c mi _u ni fo rm _b ou nd .)
For the unique thermodynamic-limit ground state of the genuinely interacting,
non-Gaussian
q
q
2
+
spin-1 Affleck–Kennedy–Lieb–Tasaki (AKLT) chain [1, 6] (D = 2, A = 3 σ+ , A0 = − 13 σz ,
q

A− = − 23 σ− , Λ = 21 I2 , γ = 13 , correlation length ξAKLT = 1/ ln 3):
1. The transfer channel acts exactly as E(I2 ) = I2 and E(σα ) = − 13 σα (α ∈ {x, y, z}), and

ℓ
ℓ
the virtual-bond state Gℓ has exact spectrum [5] 1+3λ
(mult. 1), 1−λ
(mult. 3) with λℓ =
4
4
1
1
3
ℓ
2
−ℓ
2
−ℓ
(−1/3) , giving exact ∥Gℓ − 4 I4 ∥2 = 4 · 9 and χP (Gℓ ∥ 4 I4 ) = 3 · 9 .
3(1−λ)
2. Setting Φ(λ) := 1+3λ
ln(1 − λ) (with 0 ln 0 := 0), for every LA , w, LC ≥ 1,
4 ln(1 + 3λ) +
4
IAKLT (A : C|B) = Φ(λw ) + Φ(λLA +w+LC ) − Φ(λLA +w ) − Φ(λw+LC ),
and Φ(λ) ≤ 3λ2 holds directly from ln(1 + x) ≤ x, yielding the explicit uniform recovery bridge
1 − F ρABC , (idA ⊗ RB→BC )(ρAB ) ≤ IAKLT (A : C|B) ≤


82 −w
82 −2w/ξAKLT
·9
=
e
27
27

(24)

(and in fact IAKLT ≤ 3 · 9−w , asymptotically within a factor of 2 of the exact leading term
Φ(λw ) = 32 · 9−w + O(27−w ); Figure 2(a)).
1
Proof. Direct matrix evaluation gives s (As )† As = I2 , E(I2 ) = 2+1
3 I2 = I2 , and E(σα ) = − 3 σα ,
†ℓ
ℓ
so E is the exact depolarizing channel with λℓ = (−1/3) . Its 4 × 4 Gram matrix Gℓ is
ℓ
ℓ
the two-qubit isotropic state with eigenvalues 1+3λ
and 1−λ
(×3), whence ∥Gℓ − 41 I4 ∥22 =
4
4
λℓ 2
3λℓ 2
−2
3 2
3
1
( 4 ) + 3(− 4 ) = 4 λℓ = 4 · 9−ℓ and µmin ∥Gℓ − 4 I4 ∥22 = 3 · 9−ℓ . By Theorem 4.2, IAKLT ≤
−w for all L , L ≥ 1. Moreover,
D(Gw ∥ 14 I4 ) + D(GLA +w+LC ∥ 14 I4 ) ≤ 3 · 9−w + 3 · 9−(w+2) = 82
A
C
27 · 9
because Φ((−1/3)ℓ ) is strictly decreasing in ℓ ≥ 1 (Φ(λLA +w+LC ) ≤ Φ(λLA +w )), the sharper bound
IAKLT ≤ Φ(λw ) ≤ 3 · 9−w holds as well.

P

4.2

Quantum Markov-Variational Inequality and Arbitrary Non-Commuting
Perturbations in All Dimensions

We next prove a dimension-independent variational bridge that handles arbitrary non-commuting,
non-Gaussian perturbations of any full-rank quantum Markov state (including classical Ising/Potts
Gibbs states, cluster-state Hamiltonians, and 2D/3D commuting stabilizer models) with explicit
boundary scaling |∂A|.
Theorem 4.4 (Quantum Markov-Variational Inequality and Non-Commuting Perturbation Bridge).
( Lean 4: qu an tu m_ ma rk ov _v ar ia ti on al _b ou nd , ho ef fd in g_ va ri an ce _o sc il la ti on _b ou
nd , pe rt ur ba ti on _c mi _a re a_ sc al in g .) Let σABC > 0 be any full-rank exact quantum Markov
chain on HA ⊗ HB ⊗ HC (I(A : C|B)σ = 0).
1. Exact Markov-Variational Identity: For every quantum state ρABC (arbitrary rank, noncommuting, non-Gaussian),
I(A : C|B)ρ = D(ρABC ∥σABC ) − D(ρAB ∥σAB ) − D(ρB ∥σB ) − D(ρBC ∥σBC )


≤ D(ρABC ∥σABC ).

12

(25)


10−1
10−2
10−3
10−4

Lean uniform bound 82
⋅ 9−w
27
Quantum χ2 bound 3 ⋅ 9−w
Exact IAKLT (LA, LC → ∞)
Exact IAKLT (LA = LC = 1)

10−5
1

2

3

100

Information / infidelity (log scale)

Conditional mutual information

(a) Interacting Spin-1 AKLT Exact Bridge (9−w = e−2w/ξ)

4

Buffer width w (spin-1 sites)

5

(b) 3-Qubit Non-Commuting cq-c Family (Theorem 3.2)

10−2
10−4
10−6

Exact I(A : C|B) = 16 ε4 + 15 ε6 + ⋯
Lieb defect −ln Z = 16 ε4 + 454 ε6 + ⋯

10−8

⋯

0.4

0.5

Rotated-Petz 1 − Frot = 19 ε6 + ⋯
Unrotated Petz 1 − FPetz = 161 ε6 + ⋯

10−10

6

‖

D(ρ σ MP) = 19 ε 6 +

0.1

0.2

0.3

Bloch amplitude ε = r = s (2ε2 < 1)

0.6

Figure 2: Exact analytical non-Gaussian bridges and Lieb-defect anatomy. (a) Interacting
spin-1 AKLT ground state (Corollary 4.3): exact CMI vs. our uniform quantum χ2 bound 3 · 9−w
−w , matching the exact quadratic correlation rate e−2w/ξAKLT within
and Lean-verified bound 82
27 · 9
an asymptotic factor of 2. (b) Non-commuting 3-qubit cq-c family ρABC (ε, ε) (Theorem 3.2): 100%
1 6
of leading O(ε4 ) CMI sits in − ln Z, while D(ρ∥σ MP ) = 19 ε6 and unrotated Petz (1 − FPetz = 16
ε )
1 6
strictly beats universal rotated-Petz (1 − Frot = 9 ε ).
2. Golden–Thompson–Hoeffding Perturbation Bridge: Let σβ = e−βH0 /Z0 be any full-rank
P
exact quantum Markov Gibbs state (e.g., any commuting finite-range Hamiltonian H0 = X hX
with range ≤ w) and let V = V † be any (possibly non-commuting, non-Gaussian) Hermitian
perturbation with oscillation osc(V ) := λmax (V ) − λmin (V ) ≤ 2∥V ∥∞ . For ρβ := e−β(H0 +V ) /Z,
1 − F ρβ , (idA ⊗ RB→BC )(ρβ,AB ) ≤ I(A : C|B)ρβ ≤ D(ρβ ∥σβ )


≤

β 2 osc(V )2
1
≤ β 2 ∥V ∥2∞ .
8
2

3. Explicit boundary-scaled exponential decay: If V =

(26)

P

x∈A,y∈C Vxy consists of exponentially
P
|∂A| w
decaying non-commuting cross-buffer interactions satisfying x∈A,y∈C ∥Vxy ∥∞ ≤ J01−r
r (r =
−κ
e ∈ (0, 1)), then

1 − F ρβ , (idA ⊗ RB→BC )(ρβ,AB ) ≤ I(A : C|B)ρβ ≤


β 2 J02
|∂A|2 e−2κw .
2(1 − r)2

Proof. (1) Because σABC > 0 is an exact quantum Markov chain, the Petz–Hayden–Jozsa–Winter
structure theorem [20, 12] gives ln σABC = ln(σAB ⊗ IC ) + ln(IA ⊗ σBC ) − ln(IA ⊗ σB ⊗ IC ).
Taking Tr(ρABC ·) yields Tr(ρABC ln σABC ) = Tr(ρAB ln σAB ) + Tr(ρBC ln σBC ) − Tr(ρB ln σB ).
Expanding D(ρABC ∥σABC ) − D(ρAB ∥σAB ) − D(ρBC ∥σBC ) + D(ρB ∥σB ), the four cross-entropy
terms cancel identically, leaving S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC ) = I(A : C|B)ρ . By data
processing of quantum relative entropy under partial trace over A, D(ρAB ∥σAB ) − D(ρB ∥σB ) ≥ 0,
and D(ρBC ∥σBC ) ≥ 0, proving (25).
(2) Directly from ln ρβ = −β(H0 + V ) − ln Z and ln σβ = −βH0 − ln Z0 ,
D(ρβ ∥σβ ) = −β Tr(ρβ V ) + ln

Z0
.
Z

Applying the Golden–Thompson inequality [10, 23] to −βH0 = −β(H0 + V ) + βV ,
Z0 = Tr e−β(H0 +V )+βV


≤ Tr e−β(H0 +V ) eβV = Z Tr(ρβ eβV ).


Hence D(ρβ ∥σβ ) ≤ ln Tr(ρβ eβV ) − β Tr(ρβ V ). Let V = k vk |k⟩⟨k| be a spectral decomposiP
tion (vk ∈ [λmin (V ), λmax (V )]) and set pk := ⟨k|ρβ |k⟩ ≥ 0 ( k pk = 1). Then ln Tr(ρβ eβV ) −
P

13


β Tr(ρβ V ) = ln Ep [eβ(X−Ep X) ] for the bounded scalar random variable X taking values vk with
probabilities pk . By Popoviciu’s variance inequality Varq (X) ≤ 14 osc(V )2 (for every tilted distribution q on [λmin (V ), λmax (V )], machine-checked in Lean as hoeffding_variance_oscillation_bound),
Hoeffding’s lemma [13] gives ln Ep [eβ(X−Ep X) ] ≤ 18 β 2 osc(V )2 ≤ 21 β 2 ∥V ∥2∞ . Combining with (25)
|∂A| w
and Fawzi–Renner (1) yields (26). Part (3) substitutes ∥V ∥∞ ≤ J01−r
r into (26).

4.3

Dobrushin Uniqueness and Corrected Support-Scaled Heisenberg QuasiLocality

Finally, we pair the negative obstruction Theorem 2.5 with its exact positive counterpart: under
Dobrushin’s uniqueness condition [3], Heisenberg quasi-locality holds rigorously in all graph
dimensions once the linear support factor |C0 | is restored.
Theorem 4.5 (Corrected Support-Scaled Heisenberg Quasi-Locality under Dobrushin Uniqueness).
( Lean 4: do br us hi n_ co nt ra ct io n_ it er at io n , do br us hi n_ qu as il oc al it y_ su pp or
t_ bo un d .) Let µ be a finite-range (nearest-neighbor) classical Gibbs measure—equivalently, a
commuting diagonal quantum Gibbs state ρΛ —on a finite
graph Λ with finite local state space X .

′
Let Cxy := supη=η′ off y dTV µx (· | ηΛ\{x} ), µx (· | ηΛ\{x} ) be its Dobrushin interdependence matrix
(Cxy = 0 if dist(x, y) ̸= 1), and assume Dobrushin’s uniqueness condition
αDob := max
x∈Λ

X

Cxy < 1.

y∈Λ

Then for every collar tripartition (A, B, C) with w ≥ 1, the exact Markov recovery channel RB→BC
satisfies F = 1, I(A : C|B) = 0, and for every subset C0 ⊆ C at distance r := dist(C0 , B) ≥ 1 and
every diagonal observable OC0 supported on C0 :
R†B→BC (OC0 ) − Tr(ρC0 OC0 )IB ∞ ≤

2∥OC0 ∥∞
r
|C0 | αDob
.
1 − αDob

(27)

Proof. Because µ is a nearest-neighbor Markov field, R†B→BC (OC0 )(b) = Eµ [OC0 | B = b], so
R†B→BC (OC0 ) − Tr(ρC0 OC0 )IB ∞ ≤ 2∥OC0 ∥∞ max dTV µC0 |B=b , µC0 .


b

Fix any two boundary configurations b, b′ on B and view µC|B=b and µC|B=b′ as Gibbs specifications on C differing only on B. By Dobrushin’s comparison theorem [3] (iterated single-site
Glauber/Gibbs optimal coupling on C), there exists a joint coupling (X, Y ) of µC|B=b and µC|B=b′
P
whose sitewise disagreement probabilities ux := P(Xx ̸= Yx ) (x ∈ C) satisfy ux ≤ y∈C Cxy uy +
P
P
P∞
k
z∈B Cxz , which iterates to u ≤
z∈B Cxz ≤ αDob 1{dist(x, B) = 1}.
k=0 CC δB where (δB )x =
k
Because Cxy = 0 for dist(x, y) ̸= 1, (CC δB )x = 0 for all k < dist(x, B) − 1. By finite-step
P
k , so for
Dobrushin contraction (Lean dobrushin_contraction_iteration), maxx y (CCk )xy ≤ αDob
every x ∈ C0 (dist(x, B) ≥ r),
ux ≤

∞
X

k
αDob
· αDob =

k=r−1

r
αDob
.
1 − αDob

Applying the coupling inequality and union bound over the joint coupling (X, Y ) gives
dTV (µC0 |B=b , µC0 |B=b′ ) ≤ P(XC0 ̸= YC0 ) ≤

X
x∈C0

ux ≤ |C0 |

r
αDob
.
1 − αDob

r
Averaging b′ over µB by convexity of total variation yields dTV (µC0 |B=b , µC0 ) ≤ |C0 | αDob
/(1−αDob ),
establishing (27).

14


5

Non-Integrable Periodic 1D Mixed-Field Ising Benchmark

To replace Version 1’s Jordan–Wigner-Gaussian 1D open-boundary TFIM numerics, we benchmark
the genuinely non-integrable, non-Gaussian periodic 1D Mixed-Field Ising Model (MFIM) on
N = 8 qubits:
HMFIM = −

N
−1
X

Zi Z(i+1) mod N + hx Xi + hz Zi ,


hx = 1.05,

hz = 0.50.

(28)

i=0

The nonzero longitudinal field hz = 0.50 breaks Z2 spin-flip symmetry and destroys the Jordan–
Wigner free-fermion mapping. Working on a periodic ring with single-site A = {0} and symmetric
collar B = {−w, . . . , −1, 1, . . . , w} mod N for w ∈ {1, 2, 3} (|B| = 2w, |C| = 8 − 1 − 2w ∈ {5, 3, 1})
guarantees strict collar admissibility with zero boundary-collapse artifacts.
In contrast to Version 1, we apply zero eigenvalue regularization or PSD clipping (every marginal
ρB is strictly full-rank with λmin (ρB ) ≥ 2.68 × 10−11 ), verify trace preservation | Tr ρ̃ − 1| ≤
3.82 × 10−14 on every row, compute the true
1 − F via full-precision
√ squared Uhlmann fidelity error
√ √
√ √
singular values of ρ σ (avoiding the δλ precision loss of squaring ρσ ρ), and assert both
Fuchs–van de Graaf T 2 ≤ 1 − F ≤ 2T and Fawzi–Renner 1 − Frot ≤ I(A : C|B) on every row. The
universal rotated-Petz channel uses the 61-node midpoint quadrature on [−6, 6] normalized to unit
weight (verified against 121-node refinement on [−8, 8] across all nine rows, with maximum relative
discrepancy 6.5 × 10−6 in Trot and 7.9 × 10−5 in 1 − Frot ). Table 2 and Figure 3 summarize the
exact-diagonalization results produced by scripts/generate_figures.py.
Table 2: Exact-diagonalization benchmark on the genuinely non-integrable periodic 1D MFIM
(N = 8, hx = 1.05, hz = 0.50, A = {0}, symmetric collar |B| = 2w, |C| = 7 − 2w). Zero
eigenvalue clipping; every row passes T 2 ≤ 1 − F ≤ 2T and 1 − Frot ≤ I(A : C|B) with trace error
| Tr ρ̃Petz − 1| ≤ 3.82 × 10−14 . Connected ZZ correlation length estimates ξ12 := 1/ ln(C(1)/C(2))
are 1.117 (β = 0.60), 0.985 (β = 1.00), and 0.627 (β = 1.50).
− ln Z
I

D(ρ∥σ MP )

w

λmin (ρB )

I(A : C|B)

− ln Z

0.60
0.60
0.60

1
2
3

2.49 × 10−2

7.938 × 10−4

7.732 × 10−4

7.05 × 10−4
1.56 × 10−5

5.503 × 10−6 5.480 × 10−6
4.250 × 10−8 4.249 × 10−8

1.00
1.00
1.00

1
2
3

2.31 × 10−3
1.12 × 10−5
3.19 × 10−8

1.551 × 10−3 1.403 × 10−3 90.45%
3.805 × 10−5 3.762 × 10−5 98.89%
9.678 × 10−7 9.656 × 10−7 99.78%

1.482 × 10−4
4.207 × 10−7
2.173 × 10−9

2.212 × 10−4
5.338 × 10−7
5.085 × 10−10

1.794 × 10−4
4.215 × 10−7
2.545 × 10−9

9.534 × 10−3 / 8.986 × 10−3
5.600 × 10−4 / 4.683 × 10−4
9.527 × 10−6 / 3.613 × 10−5

1.50
1.50
1.50

1
2
3

1.61 × 10−4 1.620 × 10−3 1.256 × 10−3 77.57%
1.33 × 10−7 6.783 × 10−5 6.394 × 10−5 94.26%
2.68 × 10−11 3.271 × 10−6 3.214 × 10−6 98.25%

3.633 × 10−4
3.896 × 10−6
5.729 × 10−8

3.617 × 10−4
2.707 × 10−6
1.163 × 10−8

3.343 × 10−4
5.138 × 10−6
5.993 × 10−8

9.553 × 10−3 / 9.686 × 10−3
1.034 × 10−3 / 1.158 × 10−3
4.123 × 10−5 / 1.178 × 10−4

β

1 − FPetz

1 − Frot

TPetz / Trot

97.41% 2.056 × 10−5 9.572 × 10−5 3.687 × 10−5 6.780 × 10−3 / 4.582 × 10−3
99.57% 2.366 × 10−8 3.590 × 10−8 2.144 × 10−8 1.293 × 10−4 / 1.061 × 10−4
99.96% 1.848 × 10−11 3.089 × 10−12 1.964 × 10−11 1.057 × 10−6 / 3.300 × 10−6

Two sharp physical findings emerge from Table 2:
1. Many-body confirmation of Lieb-defect dominance (Theorem 3.2): Across every
temperature, the fraction − ln Z/I(A : C|B) approaches 100% as the collar widens (97.41% →
99.57% → 99.96% at β = 0.60; 90.45% → 98.89% → 99.78% at β = 1.00), while D(ρ∥σ MP )
decays significantly faster than I(A : C|B)—precisely mirroring the analytical fourth-vs.-sixthorder hierarchy (16)–(18).
2. Metric- and temperature-dependent Petz vs. rotated-Petz crossover: At β = 0.60
and β = 1.00, universal rotated-Petz achieves lower 1 − F and T at w = 1, 2, while unrotated
Petz overtakes strictly at w = 3 (e.g. 1 − FPetz = 3.09 × 10−12 vs. 1 − Frot = 1.96 × 10−11 at
β = 0.60). At β = 1.50, rotated-Petz wins in 1 − F at w = 1 while unrotated Petz already
overtakes in 1 − F at w = 2 (and leads in T at all w ∈ {1, 2, 3}).

15


(a) Periodic 1D Non-Integrable MFIM (hx = 1.05, hz = 0.50)
Trace-distance recovery error T(w)

10−3

Magnitude (log scale)

10−4
10−5
10−6
10−7
10−8

I(A : C|B) (β = 0.6)

10−9

−ln Z (β = 0.6)
D(ρ‖σ MP) (β = 0.6)
1 − FPetz (β = 0.6)
1 − Frot (β = 0.6)

10−10
10−11

I(A : C|B) (β = 1.0)

1

2

Symmetric collar width w (periodic N = 8)

3

(b) Petz vs. Rotated-Petz Trade-Off on Non-Integrable MFIM
10−2
10−3
10−4
Petz T(w) (β = 0.60)
Rotated T(w) (β = 0.60)
Petz T(w) (β = 1.00)
Rotated T(w) (β = 1.00)
Petz T(w) (β = 1.50)
Rotated T(w) (β = 1.50)

10−5
10−6
1

2

Symmetric collar width w (periodic N = 8)

3

Figure 3: Periodic 1D non-integrable MFIM exact-diagonalization benchmark (N = 8,
hx = 1.05, hz = 0.50). (a) Exponential decay of I(A : C|B), Lieb defect − ln Z (accounting for
> 97% of I at β = 0.60), normalized Markov divergence D(ρ∥σ MP ), and true SVD-computed
infidelities 1 − FPetz , 1 − Frot . (b) Trace-distance prefactor–slope trade-off between unrotated Petz
and universal rotated-Petz across β ∈ {0.60, 1.00, 1.50}.

6

Machine-Checked Verification (Lean 4.36.0 and Zero-Float Exact Python)

Every algebraic, combinatorial, spectral, and counterexample theorem in Sections 1–4 is independently machine-checked in two complementary artifacts archived under the MIT License at
https://github.com/lluiseriksson/beyond-gaussian-clustering-recovery-v2 (release
v1.0.1):
1. Standalone zero-Mathlib Lean 4.36.0 formalization (lean/): Four proof modules (Orde
redFieldCore.lean, Obstructions.lean, LiebDefectAndRecovery.lean, MPSAndDobrushinBridg
e.lean) plus AuditAxioms.lean, comprising 42 audited headline theorems compiled with
-DwarningAsError=true, zero sorry, zero warnings, zero native_decide, and axioms strictly
within [propext,Classical.choice,Quot.sound].
2. AST-audited zero-float exact Python/SymPy suite (src/, tests/): src/ast_zero
_float_audit.py enforces zero float/complex literals, zero float()/complex() casts, and
zero float-backed imports across src/ and tests/; src/exact_verify.py verifies seven exact
rational/symbolic suites; tests/test_exact_verify.py passes 8/8 tests under pytest -W
error.
Table 3 records the exact theorem-to-Lean cross-reference and cleanly delineates which analytic/transcendental theorems (Lieb’s triple-matrix trace inequality [18], Fawzi–Renner recovery
existence [8], Golden–Thompson [10, 23], residue integration for κ(β) = β/ sinh β, and Dobrushin’s
comparison coupling [3]) are proved in prose and cross-checked symbolically in SymPy rather than
formalized over R in Lean.
Reproducibility commands. From the root of beyond-gaussian-clustering-recovery-v2:
lake build && lake env lean -DwarningAsError=true lean/AuditAxioms.lean
python src/ast_zero_float_audit.py && python src/exact_verify.py
pytest -W error -v
OPENBLAS_NUM_THREADS=1 python scripts/generate_figures.py

16


Table 3: Cross-reference of manuscript results to standalone Lean 4.36.0 declarations (42 audited
theorems total) and zero-float SymPy verification suites.
Paper Result

Lean Module

Audited Lean 4.36.0 Declarations

Python Suite / Prose
Boundary

Core inequalities
(Sec. 1–4)

OrderedFieldCo
re (6 thms)

Concrete ordered-field
foundation (all suites)

Prop. 1.1,
Thm. 2.1

Obstructions (4

Thm. 2.2
(Werner)

Obstructions (5

Thms. 2.4–2.5

Obstructions (3

of_sq_nonneg,
of_two_mul_le_sum_sq,
of_cauchy_schwarz_fin,
of_bernoulli_lower,
of_geom_sum_identity,
of_chebyshev_finite
strict_admissibility_ensures_non
empty_C,
parity_proper_marginal_uniform,
parity_recovery_fidelity_upper_b
ound, parity_m_bits_fidelity_gap
werner_antisymmetric_corr_identi
ty,
werner_tracefree_hs_projection,
werner_correlator_sharp_bound,
werner_correlator_sharpness_even,
werner_optimal_fidelity_gap
tensor_multiplicity_fidelity_col
lapse, chebyshev_product_recovery
_refutation, quasilocality_eq6_re
futation_chebyshev
markov_product_cmi_decomposition,
exact_markov_iff_both_zero, clas
sical_markov_product_trace_one,
product_buffer_trace_one_witness,
fuchs_van_de_graaf_bridge
binomial_dominance_lieb,
lieb_defect_taylor_strict_term,
cqc_marginal_bloch_identities,
cqc_petz_bloch_contraction,
cqc_petz_vs_rot_trace_dist, cqc_
petz_vs_rot_fidelity_monotone,
cqc_fourth_order_cancellation
quantum_chisquare_identity,
quantum_chisquare_spectral_bound,
mps_cmi_cancellation_identity,
mps_uniform_exponential_bound,
aklt_transfer_channel_pauli_cont
raction,
aklt_virtual_state_hs_norm,
aklt_exact_cmi_uniform_bound
quantum_markov_variational_bound,
hoeffding_variance_oscillation_b
ound,
perturbation_cmi_area_scaling,
dobrushin_contraction_iteration,
dobrushin_quasilocality_support_
bound

thms)

thms)

thms)

Eq. (6),
Thm. 3.1

LiebDefectAndR
ecovery (5 thms)

Thm. 3.2 (cq-c)

LiebDefectAndR
ecovery (7 thms)

Lem. 4.1,
Thm. 4.2,
Cor. 4.3

MPSAndDobrushi
nBridge (7 thms)

Thms. 4.4–4.5

MPSAndDobrushi
nBridge (5 thms)

17

Suite 1 (exact enumeration
N = 3 . . . 6, m = 1 . . . 5)

Suite 2 (d = 2, 3, 4 exact
matrices); Haar twirling in
prose

Suite 3; SDP multiplicativity
cited [7]

Suite 4; Lieb Z ≤ 1 [18] in
prose

Suite 4 (exact symbolic Taylor
to O(t6 )); residue integral
κ(β) = β/ sinh β in prose

Suite 5 (exact AKLT Kraus,
Gℓ , rational ln brackets);
scalar Jensen ln x ≤ x − 1 and
FR [8] in prose

Suites 6–7 (3-qubit Gibbs
perturbation, 1D/2D
Dobrushin);
Golden–Thompson [10, 23] &
coupling [3] in prose


7

Scope, Honest Limitations, and Open Problems

To maintain strict epistemic hygiene, we partition the clustering–recovery landscape into three
tiers:
• Tier S1 (Proved and Machine-Checked in Version 2): All finite-dimensional obstruction
theorems (Theorems 2.1–2.5), the full-rank Lieb triple-matrix anatomy and non-commuting
3-qubit cq-c family (Theorems 3.1–3.2), the uniform normal-MPS and interacting spin-1 AKLT
bridge (Lemma 4.1, Theorem 4.2, Corollary 4.3), the Quantum Markov-Variational and Golden–
Thompson–Hoeffding perturbation bridge (Theorem 4.4), and Dobrushin support-scaled Heisenberg quasi-locality (Theorem 4.5).
• Tier S2 (Finite-Lattice Numerical Validation): Exact-diagonalization confirmation on
the periodic non-integrable 1D MFIM (N = 8, hx = 1.05, hz = 0.50) for β ∈ {0.60, 1.00, 1.50}
and w ∈ {1, 2, 3} (Section 5). These are finite-size checks and do not by themselves establish
thermodynamic-limit uniformity.
• Tier S3 (Strictly Open Problems): (i) Proving uniform-in-Λ exponential CMI decay
I(A : C|B) ≤ c′′ |∂A|e−αw/ξ for general non-commuting interacting quantum Gibbs states in
d ≥ 2 at all inverse temperatures β below a phase transition (currently known unconditionally
only above a high-temperature cluster-expansion threshold [16, 17] or conditionally via local
indistinguishability/belief propagation [15]); (ii) establishing a general Heisenberg quasi-locality
theorem with optimal |∂C0 | scaling for universal rotated-Petz channels of non-commuting
quantum Gibbs states; and (iii) extending split-inclusion state recovery in continuum interacting
algebraic quantum field theory beyond the quasi-free bosonic regime treated in [4].

References
[1] I. Affleck, T. Kennedy, E. H. Lieb, and H. Tasaki, Rigorous results on valence-bond ground
states in antiferromagnets, Phys. Rev. Lett. 59 (1987), 799–802.
[2] D. P. DiVincenzo, D. W. Leung, and B. M. Terhal, Quantum data hiding, IEEE Trans. Inf.
Theory 48 (2002), 580–598.
[3] R. L. Dobrushin, The description of a random field by means of conditional probabilities and
conditions of its regularity, Theory Probab. Appl. 13 (1968), 197–224.
[4] L. Eriksson, Clustering, Conditional Reattachment, and Locality for Finite-Mode Quasi-Free
Bosonic States: Exact Covariance, Fidelity, and Lattice Bounds, AIRR.SCIENCE record
ARR-2025-7GXFT1VQV98JNA6Q (v2), https://airr.science/papers/ARR-2025-7GXFT1VQV
98JNA6Q/.
[5] H. Fan, V. Korepin, and V. Roychowdhury, Entanglement in a valence-bond solid state, Phys.
Rev. Lett. 93 (2004), 227203.
[6] M. Fannes, B. Nachtergaele, and R. F. Werner, Finitely correlated states on quantum spin
chains, Commun. Math. Phys. 144 (1992), 443–490.
[7] H. Fawzi and O. Fawzi, Efficient optimization of the quantum relative entropy, J. Phys. A 51
(2018), 154003.
[8] O. Fawzi and R. Renner, Quantum conditional mutual information and approximate Markov
chains, Commun. Math. Phys. 340 (2015), 575–611.
[9] C. A. Fuchs and J. van de Graaf, Cryptographic distinguishability measures for quantummechanical states, IEEE Trans. Inf. Theory 45 (1999), 1216–1227.
[10] S. Golden, Lower bounds for the Helmholtz function, Phys. Rev. 137 (1965), B1127–B1128.
18


[11] M. B. Hastings and T. Koma, Spectral gap and exponential decay of correlations, Commun.
Math. Phys. 265 (2006), 781–804.
[12] P. Hayden, R. Jozsa, D. Petz, and A. Winter, Structure of states which satisfy strong
subadditivity of quantum entropy with equality, Commun. Math. Phys. 246 (2004), 359–374.
[13] W. Hoeffding, Probability inequalities for sums of bounded random variables, J. Amer. Statist.
Assoc. 58 (1963), 13–30.
[14] M. Junge, R. Renner, D. Sutter, M. M. Wilde, and A. Winter, Universal recovery maps
and approximate sufficiency of quantum relative entropy, Ann. Henri Poincaré 19 (2018),
2955–2978.
[15] K. Kato and F. G. S. L. Brandão, Quantum approximate Markov chains are thermal, Commun.
Math. Phys. 370 (2019), 117–149.
[16] M. Kliesch, C. Gogolin, M. J. Kastoryano, A. Riera, and J. Eisert, Locality of temperature,
Phys. Rev. X 4 (2014), 031019.
[17] T. Kuwahara, K. Kato, and F. G. S. L. Brandão, Clustering of conditional mutual information
for quantum Gibbs states above a threshold temperature, Phys. Rev. Lett. 124 (2020), 220601.
[18] E. H. Lieb, Convex trace functions and the Wigner–Yanase–Dyson conjecture, Adv. Math. 11
(1973), 267–288.
[19] E. H. Lieb and D. W. Robinson, The finite group velocity of quantum spin systems, Commun.
Math. Phys. 28 (1972), 251–257.
[20] D. Petz, Sufficient subalgebras and the relative entropy of states of a von Neumann algebra,
Commun. Math. Phys. 105 (1986), 123–131.
[21] D. Sutter, M. Tomamichel, and A. W. Harrow, Strengthened monotonicity of relative entropy
via pinched Petz recovery map, IEEE Trans. Inf. Theory 62 (2016), 2907–2913.
[22] K. Temme, M. J. Kastoryano, M. B. Ruskai, M. M. Wolf, and F. Verstraete, The χ2 -divergence
and mixing times of quantum Markov processes, J. Math. Phys. 51 (2010), 122201.
[23] C. J. Thompson, Inequality with applications in statistical mechanics, J. Math. Phys. 6 (1965),
1812–1813.

19
