# Exact Quantum k-Antidistinguishability (k-State Exclusion): Cauchy-Binet Hypersimplex Criterion, Full-Spark Grassmannian Collapse, and the Complete (n, k) Phase Transition

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1K20N0WC7W89YSCZ/](https://airr.science/papers/ARR-2026-1K20N0WC7W89YSCZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1K20N0WC7W89YSCZ/ARR-2026-1K20N0WC7W89YSCZ-v1.pdf](https://airr.science/papers/ARR-2026-1K20N0WC7W89YSCZ/ARR-2026-1K20N0WC7W89YSCZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1K20N0WC7W89YSCZ` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** General Research
- **Keywords:** quantum k-antidistinguishability, k-state exclusion, Cauchy-Binet hypersimplex criterion, full-spark Grassmannian frames, equiangular tight frames, semidefinite programming duality, Beta tube packing phase transition, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.52/10 (7★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24928388](https://doi.org/10.5281/zenodo.24928388) · **ARK:** [ark:/77985/a1arr20261k20n0wc7w89yscz.v1](https://n2t.net/ark:/77985/a1arr20261k20n0wc7w89yscz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantum k-Antidistinguishability (k-State Exclusion): Cauchy-Binet Hypersimplex Criterion, Full-Spark Grassmannian Collapse, and the Complete (n, k) Phase Transition. AIRR.SCIENCE, ARR-2026-1K20N0WC7W89YSCZ (v1). https://airr.science/papers/ARR-2026-1K20N0WC7W89YSCZ/ https://doi.org/10.5281/zenodo.24928388

```bibtex
@article{arr_2026_1k20n0wc7w89yscz,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantum k-Antidistinguishability (k-State Exclusion): Cauchy-Binet Hypersimplex Criterion, Full-Spark Grassmannian Collapse, and the Complete (n, k) Phase Transition}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1K20N0WC7W89YSCZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-1K20N0WC7W89YSCZ/},
  doi     = {10.5281/zenodo.24928388},
}
```

## Abstract

A collection of n pure quantum states {|psi_i>}_{i=1}^n subset C^d is k-antidistinguishable (1 <= k <= n - 1) if there exists a POVM {M_S}_{|S|=k} such that <psi_i|M_S|psi_i> = 0 for every i in S, conclusively ruling out k states simultaneously. The optimal threshold c_opt^F(n, k) (F in {R, C})--the supremum of c >= 0 guaranteeing k-antidistinguishability whenever max_{i != j} |<psi_i|psi_j>| <= c across all Hilbert-space dimensions--interpolates between classical antidistinguishability (k = 1, where 1 - c_opt(n, 1) = Theta(1/ln n)) and perfect distinguishability (k = n - 1, where c_opt(n, n - 1) = 0). We develop a self-contained spectral, combinatorial, and asymptotic theory across the entire (n, k) plane via four main theorems. First, we establish a triple equivalence between k-antidistinguishability, Gram-support decomposition G = sum_{|S|=k} X_S (X_S >= 0 supported on S^c x S^c), and a scale-free orthogonal-complement dual Pi_{W_S} Z Pi_{W_S} <= 0 (Tr(Z) > 0, rank(Z_+) <= k), and prove the Cauchy-Binet Hypersimplex Spectral Theorem: whenever the average ensemble state rho = (1/n) sum |psi_i><psi_i| satisfies lambda_max(rho) <= 1/(k + 1) (equivalently lambda_max(G) <= n/(k + 1)), the ensemble is unconditionally k-antidistinguishable via an explicit exterior-power POVM on wedge^k C^d scaled by the unique minimizer of the strictly coercive hypersimplex potential Phi(y) = ln e_{k+1}(e^y) - (k + 1) sum_j mu_j y_j (including the exact boundary lambda_max(rho) = 1/(k + 1)). Immediately, every tight frame in C^d with d >= k + 1 is k-antidistinguishable, c_opt(n, k) >= (n - k - 1)/((k + 1)(n - 1)) universally, and at k = 1 a 3-line fourth-moment identity proves Tr(rho^2) <= 1/2 => 1-antidistinguishable. Second, we prove the exact closed-form threshold c_opt^R(n, n - 2) = c_opt^C(n, n - 2) = 1/(n - 1) for all n >= 3, classify the real equiangular cone identically as c <= (n - k - 1)/(n - 1), prove orthogonal-addition monotonicity c_opt^F(n, k) <= c_opt^F(n - k + r, r), derive exact Woodbury cross-polytope lifts (a^2 = D/(D + k)), and shatter the equiangular cone already at k = 2 via explicit Z_5 and Z_6 weighted circulants (c_opt^C(5, 2) <= 1/sqrt(5) < 1/2, c_opt^C(6, 2) <= 1/2 < 3/5). Third, we prove full-spark Grassmannian frame collapse: c_opt^F(n, k) <= mu_Grass^F(n, k) for all n > k >= 1, yielding the exact zero-Gamma Beta(1, k - 1) tube bound c_opt(n, k) <= sqrt(1 - n^{-1/(k - 1)}) <= sqrt(ln n / (k - 1)) and unconditional infinite asymptotic separation from the equiangular cone via machine-certified full-spark Paley ETFs and Zariski-perturbed complete MUBs (1/sqrt(k) -> 0 vs. 1 - k/(k^2+k-1) -> 1, alongside 1/sqrt(k + 1) for SIC-POVMs where they exist). Fourth, we map the (n, k) phase transition along k - 1 = gamma * ln n + O(1), where c_opt(n, k) detaches strictly below 1 at sqrt(1 - e^{-1/gamma}) (~0.7951 at gamma = 1) before collapsing to 0 for k >> ln n. Verified in 30 constructive zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q checks (C01-C16, including 924/924 minors of complex Paley ETF(12, 6) and 3,432/3,432 minors of real Paley ETF(14, 7)), and 78 adversarial pytest cases.

## Full Text

AIRR.SCIENCE · ARR-2026-1K20N0WC7W89YSCZ v1 [replace-me] 7 Dec 2026

Exact Quantum k-Antidistinguishability (k-State
Exclusion):
Cauchy–Binet Hypersimplex Criterion, Full-Spark
Grassmannian
Collapse, and the Complete (n, k) Phase Transition
Lluis Eriksson
Independent Researcher, Östersund, Sweden
Repository: https://github.com/lluiseriksson/quantum-k-antidistinguishability-phase-transition

December 7, 2026
Abstract
A collection of n pure quantum states {|ψi ⟩}ni=1 ⊂ Cd is k-antidistinguishable (1 ≤ k ≤ n−
1) if there exists a POVM {MS }S∈([n]) such that ⟨ψi |MS |ψi ⟩ = 0 for every i ∈ S, conclusively
k

ruling out k states simultaneously. The optimal threshold cFopt (n, k) (F ∈ {R, C})—the
supremum of c ≥ 0 guaranteeing k-antidistinguishability whenever maxi̸=j |⟨ψi |ψj ⟩| ≤ c
across all Hilbert-space dimensions—interpolates between classical antidistinguishability
(k = 1, where 1 − copt (n, 1) = Θ(1/ ln n)) and perfect distinguishability (k = n − 1, where
copt (n, n−1) = 0). We develop a self-contained spectral, combinatorial, and asymptotic theory
across the entire (n, k) plane via four main theorems. First, we establishPa triple equivalence
between k-antidistinguishability, Gram-support decomposition G = |S|=k XS (XS ⪰ 0
supported on S c ×S c ), and a scale-free orthogonal-complement dual ΠWS ZΠWS ⪯ 0 (Tr(Z) >
0, rank(Z+ ) ≤ k), and prove the
Theorem: whenever the
PnCauchy–Binet Hypersimplex Spectral
1
average ensemble state ρ = n1 i=1 |ψi ⟩⟨ψi | satisfies λmax (ρ) ≤ k+1
(equivalently λmax (G) ≤
n
k+1 ), the ensemble is unconditionally k-antidistinguishable via an explicit exterior-power
Vk d
POVM on
C scaled by the unique
P minimizer of the strictly coercive hypersimplex
1
potential Φ(y) = ln ek+1 (ey ) − (k + 1) j µj yj (including the exact boundary λmax (ρ) = k+1
).
d
Immediately, every tight frame in C with d ≥ k + 1 is k-antidistinguishable, copt (n, k) ≥
n−k−1
1
2
(k+1)(n−1) universally, and at k = 1 a 3-line fourth-moment identity proves Tr(ρ ) ≤ 2 =⇒ 1R
antidistinguishable. Second, we prove the exact closed-form threshold copt (n, n − 2) =
1
n−k−1
cC
opt (n, n − 2) = n−1 for all n ≥ 3, classify the real equiangular cone identically as c ≤ n−1 ,
F
F
prove orthogonal-addition monotonicity copt (n, k) ≤ copt (n − k + r, r), derive exact Woodbury
D
cross-polytope lifts (a2 = D+k
), and shatter the equiangular cone already at k = 2 via explicit
√1 < 1 , cC (6, 2) ≤ 1 < 3 ). Third, we prove
Z5 and Z6 weighted circulants (cC
opt (5, 2) ≤
opt
2
2
5
5
full-spark Grassmannian frame collapse: cFopt (n, k) ≤ µFGrass (n, k) for all n > k ≥ 1, yielding
q
√
ln n
the exact zero-Gamma Beta(1, k − 1) tube bound copt (n, k) ≤ 1 − n−1/(k−1) ≤ k−1
and
unconditional infinite asymptotic separation from the equiangular cone via machine-certified
k
full-spark Paley ETFs and Zariski-perturbed complete MUBs ( √1k → 0 vs. 1 − k2 +k−1
→ 1,
1
alongside √k+1 for SIC-POVMs where they exist). Fourth, we map the (n, k) phase transition
√
along k −1 = γ ln n+O(1), where copt (n, k) detaches strictly below 1 at 1 − e−1/γ (≈ 0.7951
at γ = 1) before collapsing to 0 for k ≫ ln n. All core algebraic, list-induction, and pureinteger ring certificates (including full-spark verification of all 924 minors of complex Paley
ETF(12, 6) and all 3,432 minors of real Paley ETF(14, 7)) are verified in 30 constructive
zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q
checks (C01–C16), and 78 adversarial pytest cases.

1


1

Introduction and Main Results

Quantum state exclusion—certifying with zero error that an unknown prepared state was not
drawn from a forbidden subset of candidates—underlies the Pusey–Barrett–Rudolph (PBR)
theorem [6], quantum state compatibility [5], and quantum communication complexity [7, 8, 9].
Whereas single-state exclusion (k = 1, antidistinguishability) has recently seen a complete
asymptotic resolution establishing 1 − copt (n, 1) = Θ(1/ ln n) [10, 11, 12], the general problem
of k-antidistinguishability (simultaneous conclusive exclusion of k states out of n, for 1 ≤ k ≤
n − 1) interpolates continuously between single-state exclusion (k = 1) and full quantum state
discrimination (k = n − 1, where ruling out n − 1 states uniquely identifies the remaining state).
Definition 1.1 (Quantum k-Antidistinguishability and Optimal Thresholds). Let n ≥ 2 and 1 ≤
k ≤ n−1. A finite ensemble of pure quantum states {|ψi ⟩}ni=1 ⊂ Cd is k-antidistinguishable if there
P
exists a positive operator-valued measure (POVM) {MS }S∈([n]) on Cd (MS ⪰ 0, |S|=k MS = Id )
k

such that

[n]
, ∀ i ∈ S.
k
!

⟨ψi |MS |ψi ⟩ = 0

∀S ∈

For F ∈ {R, C}, define the dimension-free optimal overlap threshold
n

cFopt (n, k) := sup c ≥ 0 : ∀ d ≥ 1, ∀ unit vectors {|ψi ⟩}ni=1 ⊂ Fd ,
o

max |⟨ψi |ψj ⟩| ≤ c =⇒ {|ψi ⟩}ni=1 is k-antidistinguishable in Cd ,

1≤i<j≤n

and write copt (n, k) := cC
opt (n, k).
Note that for real ensembles {|ψi ⟩} ⊂ Rd , complex and real symmetric k-antidistinguishability
coincide via MS 7→ 12 (MS + MS⊤ ), and for d = 1 any two unit vectors have |⟨ψ1 |ψ2 ⟩| = 1, so
the implication is vacuous for c < 1 and never forces cFopt (n, k) to vanish. At k = n − 1,
k-antidistinguishability is equivalent to mutual orthogonality (cFopt (n, n − 1) = 0).
We establish a self-contained four-theorem framework resolving the spectral, exact combinatorial, Grassmannian, and asymptotic phase-transition structure of cFopt (n, k).
Theorem 1 (Triple Exact Characterization and the Cauchy–Binet Hypersimplex Spectral
Theorem). Let n ≥ 2, 1 ≤ k ≤ n − 1, and let {|ψi ⟩}ni=1 ⊂ Cd be unit vectors with Gram

P
matrix Gij = ⟨ψi |ψj ⟩ and average state ρ := n1 ni=1 |ψi ⟩⟨ψi |. For each S ∈ [n]
k , denote by
WS := (span{|ψi ⟩ : i ∈ S})⊥ ⊂ Cd the orthogonal complement and by ΠWS its orthogonal
projector.
(a) Exact Triple Equivalence: The following three statements are equivalent:
(i) {|ψi ⟩}ni=1 is k-antidistinguishable;
(ii) G =

n×n with supp(X ) ⊆ S c × S c ;
S
|S|=k XS for positive semidefinite matrices XS ∈ C

P

(iii) There is no Hermitian operator Z on Cd with Tr(Z) > 0 and ΠWS ZΠWS ⪯ 0 for all

S ∈ [n]
k .
Moreover, any dual witness Z in (iii) has at most k strictly positive eigenvalues.
(b) Cauchy–Binet Hypersimplex Spectral Criterion: If
λmax (ρ) ≤

1
k+1


2

⇐⇒ λmax (G) ≤

n 
,
k+1

(1)


Figure 1: The (n, k) phase transition for quantum k-antidistinguishability (Theorems 1, 3, and 4).
(a)
p Slice at n = 1024 across k ∈ [2, 1022] showing the exact Beta(1, k − 1) Grassmannian collapse
1 − n−1/(k−1) shattering the equiangular cone n−k−1
n−1 , together with the Cauchy–Binet floor
n−k−1
(k+1)(n−1) .

(b) Critical curve along k − 1 = γ ln n, detaching strictly below 1 at

(≈ 0.7951 at γ = 1) and collapsing as

p

p

1 − e−1/γ

1/γ → 0.

1
then {|ψi ⟩}ni=1 is k-antidistinguishable. On the interior λmax (ρ) < k+1
(restricted to im(ρ)
′
of dimension d ≥ k + 2), an explicit POVM is given by the exterior-power Cauchy–Binet
operators

MS (B) = det(VS† BVS ) B 1/2 Id′ − ΠB 1/2 S B 1/2 ⪰ 0,
(2)

where VS = [|ψi ⟩]i∈S and B = diag(b1 , . . . , bd′ ) ≻ 0 in the eigenbasis of ρ = diag(µ1 , . . . , µd′ )
P
′
is determined by the unique global minimizer y ∗ ∈ Rd ( j yj∗ = 0) of the strictly coercive
P ′
convex hypersimplex potential Φ(y) = ln ek+1 (ey1 , . . . , eyd′ )−(k+1) dj=1 µj yj . The boundary
1
λmax (ρ) = k+1
follows explicitly via B = Ik+1 (d′ = k +1) and an exact scaling limit R → ∞
inside the closed cone Kk (d′ ≥ k + 2).
(c) Immediate Corollaries:
(i) Tight-Frame Universality: Every tight frame of n unit vectors in Cd with d ≥ k + 1
(ρ = d1 Id ) is k-antidistinguishable.
(ii) Universal Linear Lower Bound: For all n ≥ 3 and 1 ≤ k ≤ n − 1,
C
cR
opt (n, k) ≥ copt (n, k) ≥

n−k−1
.
(k + 1)(n − 1)

(3)

(iii) Three-Line Fourth-Moment Purity Proof (k = 1): For k = 1, Tr(ρ2 ) ≤ 12 (equivalently
2
Tr(G2 ) ≤ n2 ) implies 1-antidistinguishability via the elementary fourth-moment identity
S4 ≥ S22 − 12 (S12 − S2 )2 .
Theorem 2 (Exact Closed-Form Laws, Monotonicity, and k = 2 Equiangular Shattering). For
all integers n ≥ 3 and 1 ≤ k ≤ n − 1:
(a) Exact Closed Form at k = n − 2: For every n ≥ 3,
C
cR
opt (n, n − 2) = copt (n, n − 2) =

3

1
.
n−1

(4)


(b) Exact Real Equiangular Cone Classification: The real equiangular ensemble {|ψi ⟩}ni=1
with ⟨ψi |ψj ⟩ = c ∈ [0, 1) (i ̸= j) is k-antidistinguishable if and only if
n−k−1
k
= 1−
.
n−1
n−1

c ≤ ceq (n, k) :=

(5)

(c) Orthogonal-Addition Monotonicity: For all n > k ≥ r ≥ 1 and F ∈ {R, C},
cFopt (n, k) ≤ cFopt (n − k + r, r).

(6)

(d) Woodbury Cross-Polytopes and Exact k = 2 Circulant Shattering: Lifting the
D
2D-vertex cross-polytope {±e1 , . . . , ±eD } ⊂ RD into RD+1 yields cR
opt (2D, k) ≤ D+k for all
1 ≤ k ≤ D (strictly beating ceq (2D, 2) = 2D−3
2D−1 for every D ≥ 4). Furthermore, explicit
3
weighted Z5 and Z6 circulants in C shatter the equiangular cone already at n = 5, 6 for
k = 2:
1
1
1
3
cC
≈ 0.447214 < ,
cC
< .
(7)
opt (5, 2) ≤ √
opt (6, 2) ≤
2
2
5
5
Theorem 3 (Full-Spark Grassmannian Collapse and Exact Beta(1, k − 1) Tube Bound). Let
n > k ≥ 1 and F ∈ {R, C}, and define the Grassmannian frame coherence
µFGrass (n, k) :=

inf

max |⟨vi |vj ⟩|.

k
1≤i<j≤n
{|vi ⟩}n
i=1 ⊂F , ∥|vi ⟩∥2 =1

(a) Universal Full-Spark Collapse: Every full-spark frame of n unit vectors in Fk (every

k-subset linearly independent) satisfies WS = {0} for all S ∈ [n]
k , hence is never kantidistinguishable (certified by Z = Ik ). By Zariski density of full-spark frames in (Fk )n ,
cFopt (n, k) ≤ µFGrass (n, k).

(8)

(b) Exact Zero-Gamma Beta(1, k − 1) Projective Tube Bound: For all n > k ≥ 2,
cC
opt (n, k)

q

≤

s

1−n

1
− k−1

≤

ln n
,
k−1

cR
opt (n, k)

q

≤

2

1 − n− k−1 .

(9)

(c) Machine-Certified Full-Spark ETFs and Infinite Separation: Explicitly certifying
all principal k × k minors in pure algebraic integer rings yields Table 1, including complex
√1 < 5 ), real Paley ETF(14, 7) (cR (14, 7) ≤ √1 <
Paley ETF(12, 6) (cC
opt (12, 6) ≤
opt
11
11
13

6
1
5
C
13 , 1.66× sharper than ceq ), and Zariski-perturbed Hesse SIC(9, 3) (copt (9, 3) ≤ 2 < 8 ).
Unconditionally across complete MUB families (n = k(k + 1), prime powers k = pr ),
k
√1
cC
opt (k(k + 1), k) ≤ k → 0 while ceq (k(k + 1), k) = 1 − k2 +k−1 → 1: an infinite asymptotic
separation; likewise, in every dimension k admitting a SIC-POVM (n = k 2 , conjectured for
k
2
2
√1
all k by Zauner [4]), cC
opt (k , k) ≤ k+1 against ceq (k , k) = 1 − k2 −1 .

Theorem 4 (Complete (n, k) Phase Diagram and Critical Collapse Along k − 1 = γ ln n).
Combining Theorems 1–3 with the k = 1 complex spherical-code lifting bound [12] partitions the
(n, k) plane as n → ∞ into three regimes:
(a) Subcritical Regime (k ≥ 1 fixed): For all n > k,
1
≤ lim inf copt (n, k) ≤ 1,
n→∞
k+1

copt (n, k) ≤ 1 −

with limn→∞ copt (n, 1) = 1 [11, 12].
4


0.206833
1 − o(1) ,
ln n


Figure 2: Explicit collapse of the equiangular cone (Theorems 2 and 3). (a) Infinite asymptotic
separation: Paley ETFs (n = 2k), Zariski-perturbed complete MUBs (n = k(k +1), unconditional
r ), and SIC-POVMs (n = k 2 , where extant per Zauner’s conjecture) drive
for prime powers k = p√
copt (n, k) → 0 as O(1/ k) while equiangular
√ cones tend to 1/2 or 1. (b) Exact k = 2 landscape
(n = 4..14): exact copt (4, 2) = 1/3, Z5 (1/ 5) and Z6 (1/2) circulant shatterings, and Woodbury
cross-polytopes (n = 8, 12: 2/3, 3/4).
(b) Critical Phase-Transition Curve (k = k(n) with k(n) − 1 = γ ln n + O(1), γ > 0
fixed):
q
lim sup copt n, k(n) ≤


n→∞

1 − e−1/γ < 1,

detaching strictly below 1 across the entire logarithmic threshold (with
at γ = 1).

(10)

√

1 − e−1 ≈ 0.79506

(c) Supercritical Collapse Regime (k(n)/ ln n → ∞):

n − k(n) − 1
≤ copt n, k(n) ≤
(k(n) + 1)(n − 1)

s

ln n
−→ 0,
k(n) − 1

1
with elementary logarithm-free power-of-two collapse copt (2m , 1 + mt) ≤ √t+1
for all integers
m
m, t ≥ 1 satisfying 1 + mt < 2 .

2

Proof of Theorem 1: Triple Equivalence and the Cauchy–Binet
Hypersimplex Spectral Theorem

Proof of Theorem 1(a). Write V = [|ψ1 ⟩, . . . , |ψn ⟩] ∈ Cd×n , so G = V † V ⪰ 0.
(i) ⇐⇒ (ii). If {MS }|S|=k is a k-antidistinguishability POVM on Cd , set XS := V † MS V ⪰ 0.
For every i ∈ S, (XS )ii = ⟨ψi |MS |ψi ⟩ = 0; since XS ⪰ 0, the entire i-th row and column of
P
P
XS vanish, so supp(XS ) ⊆ S c × S c . Moreover |S|=k XS = V † ( |S|=k MS )V = V † Id V = G.
P
Conversely, suppose G = |S|=k XS with XS ⪰ 0 and supp(XS ) ⊆ S c × S c . Since 0 ⪯ XS ⪯ G,
ker(G) ⊆ ker(XS ). Letting V + denote the Moore–Penrose pseudoinverse of V (so V V + = Πim(V )
and V + V = Πker(G)⊥ ), define
+ †

MS := (V ) XS V

+

+

5

n
k

!−1

Πim(V )⊥ ⪰ 0.


Then |S|=k MS = (V + )† GV + + Πim(V )⊥ = Πim(V ) + Πim(V )⊥ = Id , and for every i ∈ S,
⟨ψi |MS |ψi ⟩ = (V † (V + )† XS V + V )ii = (XS )ii = 0.
(i) ⇐⇒ (iii). A PSD operator MS ⪰ 0 satisfies ⟨ψi |MS |ψi ⟩ = 0 for all i ∈ S if and only if
im(MS ) ⊆ WS , i.e., MS = ΠWS AS ΠWS for some AS ⪰ 0. Hence {|ψi ⟩} is k-antidistinguishable
if and only if Id belongs to the convex cone
P

Kk :=

ΠWS PSDd ΠWS ⊆ PSDd .

X
|S|=k

Because PSDd is closed and pointed (PSDd ∩ (−PSDd ) = {0}), the finite Minkowski sum
P
(m)
Kk of closed subcones of PSDd is closed (any bounded sequence of sums S MS → X has
P
(m)
(m)
0 ≤ Tr(MS ) ≤ Tr( T MT ) → Tr(X), so each component is bounded and admits a convergent
subsequence in ΠWS PSDd ΠWS ). By the Hahn–Banach hyperplane separation theorem in the real
Hilbert space of d × d Hermitian matrices with inner product ⟨A, B⟩ = Tr(AB), Id ∈
/ Kk if and
only if there exists a Hermitian matrix Z with Tr(Z) = ⟨Z, Id ⟩ > 0 and ⟨Z, MS ⟩ ≤ 0 for every

MS ∈ ΠWS PSDd ΠWS , which is equivalent to ΠWS ZΠWS ⪯ 0 for all S ∈ [n]
. Finally, for any
k
[n]
S ∈ k , dim(WS ) ≥ d − k; if Z had k + 1 strictly positive eigenvalues, the (k + 1)-dimensional
positive eigenspace V+ would intersect WS nontrivially (since (k + 1) + (d − k) > d), yielding a
nonzero w ∈ V+ ∩ WS with ⟨w|Z|w⟩ > 0, contradiction. Thus rank(Z+ ) ≤ k.
′

Lemma 2.1 (Exterior-Power Cauchy–Binet Summation Identity). Let {|ψi ⟩}ni=1 ⊂ Cd , let B ≻ 0
P
be any positive definite d′ × d′ Hermitian matrix, and let A := B 1/2 ni=1 |ψi ⟩⟨ψi | B 1/2 ⪰ 0
have eigenvalues a1 , . . . , ad′ ≥ 0 in an orthonormal eigenbasis {f1 , . . . , fd′ }. For each S =

†
{i1 , . . . , ik } ∈ [n]
k , define MS (B) ⪰ 0 by (2) (understood as 0 whenever det(VS BVS ) = 0). Then
⟨ψi |MS (B)|ψi ⟩ = 0 for all i ∈ S, and


MS (B) = B 1/2 

X



′

d
X

(11)

cj , . . . , ad′ |fj ⟩⟨fj |B 1/2 ,
ek a1 , . . . , a


j=1

|S|=k

where ek denotes the k-th elementary symmetric polynomial (with e0 ≡ 1 and er ≡ 0 for r
exceeding the number of arguments).
Proof. For every S = {i1 , . . . , ik }, write |ui ⟩ := B 1/2 |ψi ⟩. Clearly (Id′ − ΠB 1/2 S )|ui ⟩ = 0 for
′
every i ∈ S, so ⟨ψi |MS (B)|ψi ⟩ = 0. For any vector |x⟩ ∈ Cd , the base-times-squared-height
V
′
determinant formula in the (k + 1)-st exterior power k+1 Cd gives
det(VS† BVS ) ⟨x|(Id′ − ΠB 1/2 S )|x⟩

=

2
|x⟩ ∧ |ui1 ⟩ ∧ · · · ∧ |uik ⟩ 2

!

⟨x|x⟩ ⟨x|US
= det
,
US† |x⟩ US† US

where US := [|ui1 ⟩, . . . , |uik ⟩] (which also vanishes automatically whenever det(US† US ) = 0). Write
′ 
V
′
uS := |ui1 ⟩ ∧ · · · ∧ |uik ⟩ ∈ k Cd and FJ := fj1 ∧ · · · ∧ fjk for J = {j1 < · · · < jk } ∈ [dk ] . By the
V
P ′
′
Cauchy–Binet identity on k Cd for U = [|u1 ⟩, . . . , |un ⟩] (satisfying U U † = A = dj=1 aj |fj ⟩⟨fj |),
X

uS u†S

=

k
^

†

(U U ) =

k
^

A =

X Y
|J|=k r∈J

|S|=k

Applying the linear exterior-multiplication operator Lx :
P
2
and using ∥|x⟩ ∧ FJ ∥22 = j ∈J
/ |⟨fj |x⟩| gives

X

2
|x⟩ ∧ uS 2

= TrLx

|S|=k

uS u†S


L†x  =

j=1

′

Cd →

X Y
|J|=k r∈J

|S|=k

X

Vk

Vk+1

′

Cd , Lx (ω) := |x⟩ ∧ ω,


X

d′

=


ar FJ FJ† .

ar

X

|⟨fj |x⟩|2

j ∈J
/

d′

|⟨fj |x⟩|2

X

Y

J⊂[d′ ]\{j} r∈J
|J|=k

6

ar =

X
j=1

cj , . . . , ad′ |⟨fj |x⟩|2 .
ek a1 , . . . , a


′

Since this holds for all |x⟩ ∈ Cd , sandwiching by B 1/2 establishes (11).
′
Proof of Theorem 1(b) and (c).
Restrict without loss of generality to im(ρ) ∼
= Cd (any orthog
−1
onal complement receives nk Πim(ρ)⊥ ). Let ρ = diag(µ1 , . . . , µd′ ) in its eigenbasis with µ1 ≥
Pd′
P ′
d′
1
. Note immediately that 1 = dj=1 µj ≤ d′ µ1 ≤ k+1
,
· · · ≥ µd′ > 0, j=1 µj = 1, and µ1 ≤ k+1
′
so d ≥ k + 1.
′
1
Case 1: Strict interior (µ1 < k+1
, hence d′ ≥ k + 2). Seek B = n−k/(k+1) diag(aj /µj )dj=1 ≻ 0
in the eigenbasis of ρ, with a1 , . . . , ad′ > 0. Then A = n B 1/2 ρB 1/2 = n1/(k+1) diag(a1 , . . . , ad′ ),
P
so ek (A\j ) = nk/(k+1) ek (a\j ) and the j-th diagonal entry of |S|=k MS (B) in Lemma 2.1 is
P
a
bj ek (A\j ) = µjj ek (a\j ). Thus |S|=k MS (B) = Id′ if and only if

cj , . . . , ad′
aj ek a1 , . . . , a


(∀ j = 1, . . . , d′ ).

= µj

′

Consider the smooth convex potential on the hyperplane H0 := {y ∈ Rd :




Φ(y) := ln

X
|T |=k+1

X

exp

(12)
Pd′

j=1 yj = 0}:

′


yj  − (k + 1)

d
X

µj yj .

j=1

j∈T

For any nonzero direction v ∈ H0 , its recession slope is
′

d
X
X
Φ(tv)
vj − (k + 1)
µj vj .
= max
lim
t→+∞
t
|T |=k+1
j=1
j∈T

P ′

′

The vector w := (k + 1)µ ∈ Rd satisfies 0 < wj < 1 for all j and dj=1 wj = k + 1, hence lies in
P ′
′
the relative interior of the hypersimplex ∆k+1,d′ := {z ∈ [0, 1]d : dj=1 zj = k + 1} = conv{1T :
|T | = k + 1}. Therefore w is a strict convex combination of all vertices 1T (|T | = k + 1), and
P
because d′ ≥ k + 2 and v ∈ H0 \ {0} is non-constant, the subset sums j∈T vj are non-constant
over |T | = k + 1, giving both strict coercivity
′

max

|T |=k+1

X
j∈T

vj >

d
X

′

wj vj = (k + 1)

j=1

d
X

µj vj

(∀ v ∈ H0 \ {0})

j=1

and strict convexity on H0 via the log-sum-exp Hessian variance identity v ⊤ ∇2 Φ(y)v =

P
P
d′ 
VarT ∼py j∈T vj > 0, where py (T ) ∝ exp( j∈T yj ) > 0 on all k+1
subsets. Hence Φ attains a unique global minimizer y ∗ ∈ H0 . Since Φ(y + c1) = Φ(y), the unconstrained gradient
∗
vanishes at y ∗ : setting ãj := eyj > 0,
0 =

ãj ek (ã\j )
∂Φ ∗
(y ) =
− (k + 1)µj
∂yj
ek+1 (ã)

Rescaling

−1/(k+1)

aj := (k + 1)ek+1 (ã)

(∀ j = 1, . . . , d′ ).

ãj > 0

solves (12) identically; hence B = n−k/(k+1) diag(aj /µj ) satisfies |S|=k MS (B) = Id′ in (2).
1
Case 2: Exact boundary (µ1 = · · · = µm = k+1
> µm+1 ≥ · · · ≥ µd′ > 0, 1 ≤ m ≤ k + 1).
P

k/(k+1)

1
Ik+1 ; choosing B = k+1
Ik+1 gives
If m = k + 1, then d′ = k + 1 and ρ = k+1
n
P
1/(k+1)
−1/(k+1)
A=n
(k + 1)
Ik+1 and directly yields |S|=k MS (B) = Ik+1 . If 1 ≤ m ≤ k, then
P
m
k+1−m
k+1
1
j>m µj = 1 − k+1 =
k+1 , so µ̃j := k+1−m µj satisfies 0 < µ̃j < k+1−m strictly for all
j ∈ {m + 1, . . . , d′ }. By Case 1 applied to (k ′ := k − m, d′ − m) (or trivially aj := µj when
k − m = 0, where e0 ≡ 1), there exist am+1 , . . . , ad′ > 0 solving aj ek−m (a>m\j ) = µj for all

7


j > m. Note by the Euler symmetric identity j>m aj ek−m (a>m\j ) = (k + 1 − m)ek−m+1 (a>m )
that
k+1 X
(k + 1) ek−m+1 (a>m ) =
µj = 1.
k + 1 − m j>m
P

For R > 0, set a1 (R) = · · · = am (R) := R, aj (R) := aj (j > m), and bj (R) := n−k/(k+1) aj (R)/µj .
P
Then A(R) = n1/(k+1) diag(a(R)) and R−m |S|=k MS (B(R)) ∈ Kk is diagonal with entries:
aj (R) ek (a(R)\j )
= (k + 1) ek−m+1 (a>m ) + O(R−1 ) −→ 1
µj Rm
aj (R) ek (a(R)\j )
aj ek−m (a>m\j )
+ O(R−1 ) −→ 1
=
m
µj R
µj

(1 ≤ j ≤ m),
(m < j ≤ d′ ).

Since Kk is closed (part (a)), taking R → ∞ gives Id′ ∈ Kk , completing the proof of (b).
1
Proof of (c). (i) A tight frame in Cd (d ≥ k + 1) has ρ = d1 Id , so λmax (ρ) = d1 ≤ k+1
. (ii) By
n
n−k−1
Gershgorin’s circle theorem, λmax (G) ≤ 1 + (n − 1)c ≤ k+1 whenever c ≤ (k+1)(n−1) , yielding
(3). (iii) For k = 1, suppose {|ψi ⟩}ni=1 is not 1-antidistinguishable. By part (a), there exists a
P
Hermitian dual witness Z = diag(1, −t1 , . . . , −td−1 ) with tj ≥ 0, d−1
j=1 tj < 1, and Πψi⊥ ZΠψi⊥ ⪯ 0
for all i. By the standard rank-1 Schur normal form [11] (choosing global phases so ai ≥ 0), each
P
P
2
2
state |ψi ⟩ = ai |e0 ⟩ + d−1
j:tj >0 |vi,j | /tj ≤ ai .
j=1 vi,j |ej ⟩ satisfies vi,j = 0 whenever tj = 0 and
Pd−1
Averaging over i = 1, . . . , n with p0 := ⟨e0 |ρ|e0 ⟩ and pj := ⟨ej |ρ|ej ⟩ (p0 + j=1 pj = 1) gives
P
P
P
P
√
pj ≥ 0 (S1 := j xj , S2 := j x2j = 1 − p0 , S4 := j x4j ),
j:tj >0 pj /tj ≤ p0 . Writing xj :=
P
P
P
Cauchy–Schwarz with j tj < 1 yields S12 ≤ ( tj )( pj /tj ) < p0 . If p0 ≥ √12 , then Tr(ρ2 ) ≥
p20 ≥ 21 (strict unless S2 = 0, impossible since p0 = 1 =⇒ Tr(ρ2 ) = 1 > 12 ). Otherwise
P
S2 ≤ S12 < p0 (so p0 > 12 and 0 ≤ 2 i<j xi xj = S12 − S2 < p0 − S2 = 2p0 − 1), whence the 3-line
fourth-moment identity
2



S4 = S22 − 2

X

x2i x2j ≥ S22 − 2 

i<j

X

xi xj  = S22 −

i<j

> (1 − p0 )2 −

(2p0

− 1)2

1
− p20
2

=

2

(S12 − S2 )2
2

yields Tr(ρ2 ) ≥ p20 + S4 > 12 unconditionally (formalized for arbitrary lists in Lean Theorem 12).

3

Proof of Theorem 2: Exact Closed-Form Laws and k = 2
Equiangular Shattering

Proof of Theorem 2. (b) Exact real equiangular cone. Let G = (1 − c)In + cJn with
c ∈ [0, 1), realized as |ψi ⟩ = a|0⟩ + b|ei ⟩ ∈ Rn where {ei }ni=1 are the regular simplex vertices in
1
Rn−1 (⟨ei |ej ⟩ = − n−1
), a2 = 1+(n−1)c
, and b2 = (n−1)(1−c)
.
n
n
[n]
c
Sufficiency (c ≤ n−k−1
n−1 ). For each S ∈ k (with m := |S | = n − k), the all-ones matrix
JS c supported on S c × S c is rank-1 PSD, and summing over all nk subsets yields


1

X

JS
n−1
k
|S|=k

c

= In +

n−2
k
n−1
k

Jn − In


= In +


n−k−1
Jn − In = G ceq (n, k) .
n−1

−1

Hence at c = ceq (n, k), XS := n−1
JS c ⪰ 0 certifies k-antidistinguishability
via Theok

c
c
rem 1(a)(ii). For any 0 ≤ c < ceq (n, k), writing G(c) = ceq
G(ceq ) + 1 − ceq
In and setting
e S := c XS + 1 − c
X
ceq
ceq

 n−1−1
k

IS c ⪰ 0 gives an explicit Gram decomposition.
8


Figure 3: Exact thresholds and the sharp dimensional cliff (Theorems 1–3). (a) Complete n = 14
1
slice across k = 1..13, showing exact copt (14, 12) = 13
, copt (14, 13) = 0, and full-spark Paley
ETF(14, 7) at √113 ≈ 0.2774 (1.66× below the equiangular cone). (b) Sharp dimensional cliff
between d = k (full-spark tight frames, never k-antidistinguishable) and d = k + 1 (tight frames,
always k-antidistinguishable via Theorem 1(b)).
n
Necessity (c > n−k−1
n−1 ). By Sn symmetry, test Z = diag(λ, −t, . . . , −t) on R with t > 0 and

Tr(Z) = λ − (n − 1)t > 0. For any S ∈ [n]
k , the vector wS :=


k(k−1)
2
i∈S ei has ∥wS ∥2 = k − n−1 =

P

k(n−k)
n−k
orthogonal directions
n−1 , and for each i ∈ S, ⟨ei |wS ⟩ = n−1 . Thus on span{|0⟩, ŵS } (whileP
n−1
in R
have nonnegative entries ≥ t > 0), the 2 × 2 block of PS − Z = i∈S |ψi ⟩⟨ψi | − Z is




ka2 − λ
q

ab

q



k(n−k)
n−1 
.
n−k
2
b n−1 + t

ab

k(n−k)
n−1

2 2 k(n−k)
2
2 n−k
Its determinant is (ka2 − λ) b2 n−k
n−1 + t − a b n−1 = ka t − λ b n−1 + t , which is strictly
positive simultaneously with λ > (n − 1)t for small t > 0 if and only if ka2 > (n − k)b2 .
Substituting a2 and b2 gives


k 1 + (n − 1)c > (n − k)(n − 1)(1 − c) ⇐⇒ n(n − 1)c > n(n − k − 1) ⇐⇒ c >


n−k−1
.
n−1

For any such c, PS − Z ≻ 0 for all S, so ΠWS ZΠWS ⪯ ΠWS PS ΠWS = 0 with Tr(Z) > 0, certifying
non-k-antidistinguishability by Theorem 1(a)(iii).
R
(a) Exact closed form at k = n − 2. By part (b), cC
opt (n, n − 2) ≤ copt (n, n − 2) ≤
n−(n−2)−1
1
1
= n−1
. Conversely, let {|ψi ⟩}ni=1 ⊂ Cd be any ensemble with |Gij | ≤ n−1
for all i ̸= j.
n−1

[n]
c
n×n
For each subset S ∈ n−2 , its complement S = {i, j} is a pair; define XS ∈ C
supported on

{i, j} × {i, j} by

1
n−1
Gji

(XS )|{i,j} :=

Gij
1
n−1

!

.

1
c
Since |Gij |2 ≤ (n−1)
2 , each XS ⪰ 0. Each index i lies in n−1 pairs S and each distinct pair {i, j}
P
occurs once, so |S|=n−2 XS = G. By Theorem 1(a)(ii), {|ψi ⟩} is (n − 2)-antidistinguishable,
proving (4).
(c) Orthogonal-addition monotonicity. Let n1 := n − k + r (1 ≤ r ≤ k) and let
A = {|ψ1 ⟩, . . . , |ψn1 ⟩} ⊂ Fd1 be any non-r-antidistinguishable ensemble with max overlap c.
Adjoin k − r mutually orthogonal unit states B = {|e1 ⟩, . . . , |ek−r ⟩} orthogonal to Fd1 , forming n

9


unit states in Fd1 +k−r with identical max overlap c and block-diagonal Gram matrix GA ⊕ Ik−r .
P
Suppose for contradiction that GA ⊕ Ik−r = |S|=k XS with XS ⪰ 0 supported on S c × S c .
For every S ∈ [n]
k , since |S ∩ B| ≤ k − r, pigeonhole gives |S ∩ A| ≥ r; choose any r-subset
RS ⊆ S ∩ A. Then the principal submatrix (XS )|A×A ⪰ 0 is supported on (A \ RS ) × (A \ RS ),
P
and |S|=k (XS )|A×A = GA , contradicting non-r-antidistinguishability of A. Taking the infimum
over c gives (6).
(d) Woodbury cross-polytopes and exact k = 2 circulant shattering. For any unit
vectors {vi }ni=1 ⊂ CD lifted to |ψi ⟩ = a|0⟩ + b|vi ⟩ ∈ CD+1 (a2 + b2 = 1) and Z = diag(λ, −tID )
(Tr(Z) = λ − Dt > 0), taking the Schur complement of tID + b2 VS VS† ≻ 0 in PS − Z and applying
the Woodbury identity VS† (tID + b2 VS VS† )−1 VS = (tIk + b2 GS )−1 GS yields


2
−1
2
⊤
2
−1
PS − Z ≻ 0 ⇐⇒ λ < ka2 − a2 b2 1⊤
k (tIk + b GS ) GS 1k = a t 1k (tIk + b GS ) 1k .

For the real cross-polytope {±e1 , . . . , ±eD } ⊂ RD (n = 2D, 1 ≤ k ≤ D), any k-tuple S
splits into antipodal pairs (whose sum cancels, giving block eigenvalue t > 0) and mutually
orthogonal singletons (where GS has block Ir ), with minimum achieved at k mutually orthogonal
ka2 t
+ whenever
vectors (GS = Ik ), giving λ < t+b
2 . This is compatible with λ > Dt as t ↓ 0
D
ka2 > Db2 ⇐⇒ a2 > D+k
. Since the maximum pairwise overlap is a2 (realized on orthogonal
D
D
D
2D−3
pairs), letting a2 ↓ D+k
proves cR
opt (2D, k) ≤ D+k . For k = 2 and D ≥ 4, D+2 < 2D−1 because
(2D − 3)(D + 2) − D(2D − 1) = 2D − 6 > 0. √
√
√
For the k = 2 circulants in C3 , write |ψj ⟩ = a2 |0⟩ + b2 ω j |1⟩ + c2 ω f2 j |2⟩ (a2 + b2 + c2 = 1,
ω = e2πi/n ). For any pair S = {j, j + d} (1 ≤ d ≤ n − 1), WS is 1-dimensional, spanned by the
conjugate cross product wd := |ψj ⟩ × |ψj+d ⟩ whose squared coordinate moduli depend only on d:
|wd,0 |2 = b2 c2 |ω d − ω f2 d |2 ,

|wd,1 |2 = a2 c2 |1 − ω f2 d |2 ,

|wd,2 |2 = a2 b2 |1 − ω d |2 .

• n = 5, f2 = 2: Take Z = diag(−t, 0, 1) (Tr(Z) = 1 − t > 0). Since |ω d − ω 2d | = |1 − ω d | > 0
for all d ∈ {1, 2, 3, 4}, we have
⟨wd |Z|wd ⟩ = b2 |1 − ω d |2 (a2 − tc2 ) < 0

(∀ d ∈ {1, 2, 3, 4})

whenever a2 < c2 and t ∈ (a2 /c2 , 1). Choosing b2 = 15 , a2 = 25 − ε, c2 = 25 + ε (ε ↓ 0+ )
1
4
gives limiting overlaps | 45 cos 2π
5 + 5| = |5 ·
√

|−

√

5−1
1
+ 15 | = √15 (d = 1, 4) and | 45 cos 4π
4
5 + 5| =
5+1
√1
+ 15 | = √15 (d = 2, 3), proving cC
opt (5, 2) ≤ 5 .
5

• n = 6, f2 = 3 (ω = eiπ/3 , ω 3j = (−1)j ): Take a2 = c2 = 14 − ε, b2 = 12 + 2ε, and
Z = diag(−t, 1, −t) (Tr(Z) = 1 − 2t > 0). Direct evaluation gives |wd,0 |2 + |wd,2 |2 = 4a2 b2
and |wd,1 |2 = 4a4 for d ∈ {1, 3, 5}, while |wd,1 |2 = 0 and |wd,0 |2 +|wd,2 |2 = 6a2 b2 for d ∈ {2, 4}.
Hence ⟨wd |Z|wd ⟩ < 0 for all d ∈ {1, . . . , 5} whenever t ∈ (a2 /b2 , 21 ). Letting ε ↓ 0+ sends all
1
pairwise overlaps to | 12 eiπ/3 | = | 12 + 21 e2iπ/3 | = | − 12 | = 12 , proving cC
opt (6, 2) ≤ 2 .

4

Proof of Theorems 3 and 4: Full-Spark Grassmannian Collapse
and the Complete (n, k) Phase Transition

Proof of Theorem 3. (a) Full-spark collapse. If {|vi ⟩}ni=1 ⊂ Fk has full spark (det(VS ) ̸= 0

k
for every S ∈ [n]
k ), then span{|vi ⟩ : i ∈ S} = F and WS = {0} for every S. Setting Z := Ik
gives Tr(Z) = k > 0 and ΠWS ZΠWS = 0 ⪯ 0 for all S, so Theorem 1(a)(iii) certifies non-kantidistinguishability. Because the complement of full-spark k ×n matrices is the zero locus of the
Q
nonzero polynomial |S|=k det(VS ), full-spark frames are dense in (Fk )n : any unit-vector frame
10


Table 1: Explicit Grassmannian frame collapses (Theorem 3) versus the real equiangular cone
ceq (n, k) = n−k−1
n−1 , including pure-integer algebraic minor certifications (C07–C10).
Grassmannian Frame Family

Space

Icosahedron ETF(6, 3)
Hesse SIC(9, 3) (Zariski pert.)
Complex Paley ETF(12, 6)
Real Paley ETF(14, 7)
Complete MUBs (k = pr )
SIC-POVMs (where extant)

3

R
C3
C6
R7
Ck
Ck

(n, k)

Certified Overlap Equiangular ceq Exact Minor Check
√
√
(6, 3)
1/ 5 (0.4472)
2/5 (0.4000)
20/20 in Z[ 5]
(9, 3)
1/2
5/8 (0.6250)
36/36 pairs in√Z[ω]
√ (0.5000)
(12, 6)
1/√11 (0.3015)
5/11 (0.4545)
924/924 in Z[ 11,
√ i]
(14, 7)
1/ 13
(0.2774)
6/13 (0.4615) 3,432/3,432 in Z[ 13]
√
k
(k2 + k, k)
1/ k → 0
1 − k2 +k−1
→1
Zariski density
√
2
(k , k)
1/ k + 1
1 − k2k−1
Zariski density

{vi }ni=1 ⊂ Fk with max overlap c can be perturbed by arbitrarily small ε > 0 and renormalized
to a full-spark frame with max overlap ≤ c + O(ε). Taking ε ↓ 0+ and the infimum over all
frames proves (8).
(b) Exact zero-Gamma Beta(1, k − 1) tube bound. Let k ≥ 2 and let w ∼ Unif(S 2k−1 )
be uniformly distributed on the unit sphere of Ck . By rotational invariance, for any fixed unit
vector v ∈ S 2k−1 , the distribution of |⟨v|w⟩|2 equals that of |w1 |2 , where w = g/∥g∥2 for g =
iid
(g1 , . . . , gk ) with i.i.d. standard complex Gaussians gj ∼ CN (0, 1). Since Ej := |gj |2 ∼ Exp(1),
E1 /(E1 + · · · + Ek ) ∼ Beta(1, k − 1) has probability density (k − 1)(1 − u)k−2 on [0, 1], giving
the exact survival probability (with zero Gamma functions or approximations)
µS 2k−1 T (v, ρ) := Pw∼Unif(S 2k−1 ) |⟨v|w⟩| ≥ ρ =


Z 1
ρ2

(k − 1)(1 − u)k−2 du = (1 − ρ2 )k−1

for every ρ ∈ [0, 1). Choose a maximal subset {v1 , . . . , vN } ⊂ S 2k−1 satisfying |⟨vi |vj ⟩| < ρ
for all i ̸= j. By maximality, the projective tubes T (vi , p
ρ) cover S 2k−1 , so union bound yields
k−1
−(k−1)
2
2
−1/(k−1) gives N ≥ n. Selecting
1 ≤ N (1 − ρ ) , i.e., N ≥ (1 − ρ )
. Setting
p ρ := 1 − n
n vectors and applying part (a) yields cC
1 − n−1/(k−1) , and the elementary inequality
opt (n, k) ≤
ln n
) gives
1 − e−x ≤ x (x = k−1

p

1 − n−1/(k−1) ≤

q

ln n
k−1 .

Over Rk (S k−1 ), the union of the two antipodal spherical caps {w ∈ S k−1 : |⟨v|w⟩| ≥ ρ} has
normalized measure at most 2 · 21 (1 − ρ2 )(k−1)/2 = (1 − ρ2 )(k−1)/2 (by the 3-line spherical-cap
2 −(k−1)/2 and
bound [1, 2, 3, 11]),
p so the same maximal greedy argument yields N ≥ (1 − ρ )
hence cR
1 − n−2/(k−1) .
opt (n, k) ≤
(c) Explicit full-spark ETFs and infinite separation. For a conference matrix Cn
of order n = 2k (Cii = 0, Cij = ±1 for i =
̸ j), if Cn⊤ = Cn and Cn2 = (n − 1)In (e.g., Paley
1
q = 5, 13), then Gn = In + √n−1 Cn satisfies G2n = 2Gn , hence is real PSD of exact rank k = n/2

1
with off-diagonal modulus √n−1
. Similarly, if Cn⊤ = −Cn and Cn2 = −(n − 1)In (e.g., Paley

i
q = 11), then Gn = In + √n−1
Cn is Hermitian PSD of exact rank k = n/2 with off-diagonal
√
1
√
modulus n−1 . In either case, the frame is full spark if and only if det( n − 1 Ik + (Cn )S,S ) ̸= 0
√

(resp. det( n − 1 Ik + i(Cn )S,S ) ̸= 0) for all nk subsets S, which we certify exhaustively via
√
√
√
pure-integer Newton identities in Z[ 5] (20 minors), Z[ 11, i] (924 minors), and Z[ 13] (3,432
minors) (C07–C09). Hesse SIC(9, 3) in C3 has exact overlap 12 in Z[ω] (C10), complete MUBs in
√
Ck (n = k(k + 1), prime powers k = pr , overlap 1/ k) give unconditional infinite separation
via
√
part (a), and SIC-POVMs in any dimension k where they exist (n = k 2 , overlap 1/ k + 1 [4])
2
√1
likewise yield cC
opt (k , k) ≤ k+1 via part (a).

Proof of Theorem 4. (a) Subcritical regime. For fixed k ≥ 1, Theorem 1(c)(ii) yields
1
n−k−1
1
lim inf n→∞ copt (n, k) ≥ k+1
, since (k+1)(n−1)
→ k+1
as n → ∞. Conversely, Theorem 2(c)

11


with r = 1 and Theorem 1(a) of [12] give
copt (n, k) ≤ copt (n − k + 1, 1) ≤ 1 −


0.206833
0.206833
1 − o(1) = 1 −
1 − o(1) .
ln(n − k + 1)
ln n

(b) Critical curve. Along k(n)−1 = γ ln n+O(1), we have n

1
− k(n)−1

ln n
= exp − γ ln n+O(1)
→


e−1/γ , so Theorem 3(b) yields (10).
(c) Supercritical collapse. Combining (3) and (9) yields the two-sided bracket as
k(n)/ ln n → ∞. For the logarithm-free finite bound at n = 2m , k = 1 + mt (m, t ≥ 1 with
1
t
1+mt < 2m ), Bernoulli’s inequality (1+ 1t )t ≥ 2 (Lean Theorem 29) implies n− k−1 = 2−1/t ≥ t+1
,
1

1
1
whence 1 − n− k−1 ≤ t+1
and copt (2m , 1 + mt) ≤ √t+1
.

5

Formal Verification in Lean 4.36.0 and AST-Pure Exact-Q
Certificates

Following the strict verification-boundary standard of [11, 12], we separate analytic arguments
from machine-verified algebraic and rational certificates:
1. Purely Analytic Steps (Sections 2–4): Hahn–Banach separation for the closed cone Kk ,
exterior-power Cauchy–Binet expansion, coercivity of the convex hypersimplex potential
Φ(y) on H0 and the R → ∞ boundary limit, Zariski density of full-spark frames, and the
Gaussian Beta(1, k − 1) survival integral on S 2k−1 .
2. Standalone Zero-Import Lean 4.36.0 Kernel: The standalone file in the companion
repository (lean/QuantumKAntidistinguishability.lean) compiles cleanly under lean
-DwarningAsError=true (EXIT 0), mechanizing 30 constructive theorems (0 sorry, 0
Classical.choice, audited via #print axioms). Substantive universal proofs include the
cleared equiangular dual Schur equivalence and primal binomial ratio (Theorems 1–3), the
k = n − 2 PSD criterion and exact bound matching (Theorems 4–5), orthogonal-addition
pigeonhole and Gershgorin thresholds (Theorems 6–8), full list-induction proofs of the 3-line
P
fourth-moment strict purity theorem S 2 < 2(P02 + S4 ) (i.e., p20 + j x4j > 21 ) from the
homogeneous hypothesis S12 < P0 across arbitrary dimension (Theorems 9–12), all-length
P
list-induction proofs of the hypersimplex Euler identities j aj ek (a\j ) = (k + 1)ek+1 (a) for
k = 1, 2, 3 and the boundary limit identity (Theorems 13–17), Woodbury cross-polytope
dominance for all D ≥ 4 and exact Z5 , Z6 circulant shatterings (Theorems 18–22), full-spark
trace barriers and Paley ETF checks (Theorems 23–26), universal all-k ≥ 3 SIC-POVM
and MUB dominance over the equiangular cone (Theorems 27–28), universal Bernoulli
induction 2tt ≤ (t + 1)t for all t ≥ 1 (Theorem 29), and the γ = 1 critical bracket plus
the universal Titu purity inequality supporting orthogonal-addition persistence in Open
Problem 1 (Theorem 30).
3. AST-Pure Exact-Q Verifier (C01–C16) and 78 Adversarial pytest Checks: Audited by its own AST walker (C16: zero float literals, zero float(), zero / or **, zero
math/numpy/scipy imports, zero limit_denominator), verify_k_antidistinguishability.py
verifies the basis-free Cauchy–Binet identity for k = 1, 2 and exact tight-frame POVMs (C02),
exact complex 2 × 2 Gram decompositions at k = n − 2 (C04), exhaustive LDL⊤ positivity
on all 49 cross-polytope k-tuples (C06), exhaustive pure-integer
√ Newton-identity full-spark
certification of all 20 minors of√Icosahedron ETF(6, 3) in Z[ 5] (C07), all 924 minors of
complex
√ Paley ETF(12, 6) in Z[ 11, i] (C08), and all 3,432 minors of real Paley ETF(14, 7)
in Z[ 13] (C09), Hesse SIC(9, 3) in Z[ω] (C10), exact Z5 and Z6 circulant shatterings (C11),
and the hypersimplex Euler and boundary identities (C15).
12


6

Open Problems

Open Problem 1 (The Master Rényi-2 Purity Conjecture for k-Antidistinguishability).
Theorem 1(c)(iii) proves via a 3-line fourth-moment identity that Tr(ρ2 ) ≤ 12 implies 1antidistinguishability, strictly strengthening λmax (ρ) ≤ 12 . Extensive adversarial numerical
optimization across (n, k) (4 ≤ n ≤ 8, 2 ≤ k ≤ 4) found zero counterexamples to the general
purity threshold
Tr(ρ2 ) ≤

1
k+1


⇐⇒ Tr(G2 ) ≤

n2 
=⇒ {|ψi ⟩}ni=1 is k-antidistinguishable.
k+1

Does this hold for all n > k ≥ 2? An affirmativeqanswer would immediately imply the sharp
n−k−1
Welch-matching universal threshold copt (n, k) ≥ (k+1)(n−1)
, tightening (3) quadratically and
matching SIC-POVMs at n = k 2 to leading constant 1.
Open Problem 2 (Exact Subcritical Convergence limn→∞ copt (n, k) = 1 for Fixed k ≥ 2).
1
Theorem 4(a) confines lim inf n→∞ copt (n, k) ∈ [ k+1
, 1] for every fixed k ≥ 2, while Theorem 4(b)
shows strict detachment below 1 at k ≍ ln n. Does limn→∞ copt (n, k) = 1 hold unconditionally
for every fixed k ≥ 2 with exact two-sided scaling 1 − copt (n, k) = Θ(k/ ln n)?
1
Open Problem 3 (Exact Small-(n, k) Thresholds for k = 2). Theorem 2 proves cC
opt (4, 2) = 3
1
1
1
C
C
exactly and establishes copt (5, 2) ≤ √5 and copt (6, 2) ≤ 2 via weighted circulants. Are √5 and 12

C
R
C
the exact values of cC
opt (5, 2) and copt (6, 2), and does copt (5, 2) strictly exceed copt (5, 2)?

References
[1] C. Chabauty, Résultats sur l’empilement de calottes égales sur une périsphère de Rn et
correction à un travail antérieur, Comptes Rendus de l’Académie des Sciences 236,
1462–1464 (1953).
[2] C. E. Shannon, Probability of error for optimal codes in a Gaussian channel, Bell System
Technical Journal 38, 611–656 (1959).
[3] A. D. Wyner, Capabilities of bounded discrepancy decoding, Bell System Technical Journal
44, 1061–1122 (1965).
[4] G. Zauner, Quantendesigns—Grundzüge einer nichtkommutativen Designtheorie, Ph.D.
thesis, University of Vienna (1999); English translation in Int. J. Quantum Inf. 9, 445–507
(2011).
[5] C. M. Caves, C. A. Fuchs, and R. Schack, Conditions for compatibility of quantum-state
assignments, Physical Review A 66, 062111 (2002).
[6] M. F. Pusey, J. Barrett, and T. Rudolph, On the reality of the quantum state, Nature
Physics 8, 475–478 (2012).
[7] S. Bandyopadhyay, R. Jain, J. Oppenheim, and C. Perry, Conclusive exclusion of quantum
states, Physical Review A 89, 022336 (2014).
[8] T. Heinosaari and O. Kerppo, Antidistinguishability of pure quantum states, Journal of
Physics A: Mathematical and Theoretical 51, 365303 (2018).
[9] N. Johnston, V. Russo, and J. Sikora, Tight bounds for antidistinguishability and circulant
sets of pure quantum states, Quantum 9, 1622 (2025).

13


[10] L. Eriksson, Complete classification
√ of the Johnston–Russo–Sikora antidistinguishability
bound (n ≥ 6), shattering of the 1/ 2 asymptotic barrier, and exact circulant upper bounds,
AIRR Science Preprint ARR-2026-114NRFWAHG9A49HZ (2026).
[11] L. Eriksson, Exact two-sided Θ(1/ ln n) asymptotic law and unconditional convergence
lim copt (n) = 1 for quantum state antidistinguishability, AIRR Science Preprint
ARR-2026-417E7GZQZC82YSPM (2026).
[12] L. Eriksson, Complex spherical-code lifting, exact real-vs.-complex quadratic separation, and
the fixed-dimension phase transition for quantum state antidistinguishability, AIRR Science
Preprint ARR-2026-2MT65J6ERH8PWV8Q (2026).

14
