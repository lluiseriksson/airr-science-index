# Exponentially Sharper Rational LP Gaps, Effective Payoff-Rank Support Compression, and Sharp b-ary Matching-Tree PPAD-Hardness for Extensive-Form NFCE

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/](https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/ARR-2026-6WVCZF6C6291YANZ-v1.pdf](https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/ARR-2026-6WVCZF6C6291YANZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6WVCZF6C6291YANZ` (`v1`) · **Date:** `2026-11-27` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computer and information sciences, Mathematics
- **Keywords:** Computer and information sciences, Mathematics
- **AIRR-RATING-1.4 Screening:** 3.80/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24642270](https://doi.org/10.5281/zenodo.24642270) · **ARK:** [ark:/77985/a1arr20266wvczf6c6291yanz.v1](https://n2t.net/ark:/77985/a1arr20266wvczf6c6291yanz.v1)

## How to Cite

> Lluis Eriksson (2026). Exponentially Sharper Rational LP Gaps, Effective Payoff-Rank Support Compression, and Sharp b-ary Matching-Tree PPAD-Hardness for Extensive-Form NFCE. AIRR.SCIENCE, ARR-2026-6WVCZF6C6291YANZ (v1). https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/ https://doi.org/10.5281/zenodo.24642270

```bibtex
@article{arr_2026_6wvczf6c6291yanz,
  author  = {Lluis Eriksson},
  title   = {{Exponentially Sharper Rational LP Gaps, Effective Payoff-Rank Support Compression, and Sharp b-ary Matching-Tree PPAD-Hardness for Extensive-Form NFCE}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6WVCZF6C6291YANZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/},
  doi     = {10.5281/zenodo.24642270},
}
```

## Abstract

Cheval, Horn, Paul, and Shirmohammadi (arXiv:2611.34897v1, 2026) recently placed exact normal-form correlated equilibrium (NFCE) computation in perfect-recall extensive-form games inside PPAD for arbitrary numbers of players, with output support at most K = 1 + sum_i d_i(d_i+1), and proved PPAD-completeness for two-player games under the quadratic support bounds kappa_d = (d_1+1)(d_2+1) and kappa_+ = max{kappa_d, floor(|V|^2/36)}. We strengthen every quantitative pillar of their framework. First (Theorem 1), we prove an exponentially sharper uniform rational LP gap by replacing their tree-wide denominator product B with the exact path-LCM denominator L = lcm_{z,i} den(p_c(z) u_i(z)) (cutting denominator bit-length by 632x-884x on depth-10 binary chance trees) and applying Cramer's rule with an unscaled simplex row and column-norm Hadamard estimation on the active support of size r <= K: every nonzero LP optimum satisfies t*(S) >= (sqrt(r) (1 + r L^2)^(r/2) L)^(-1), halving the dimension exponent and reducing total oracle bit-precision by 4.91x-26.96x on certified benchmarks up to depth h = 6. Second (Theorem 2), we prove the exact two-player support collapse 2(K - kappa_d) = d_1^2 + d_2^2 + (d_1 - d_2)^2 >= 0 and introduce the polynomial-time computable effective payoff-deviation rank r_i <= d_i, sharpening the general n-player Caratheodory support bound to K_eff = min(prod_i (d_i+1), 1 + sum_i (d_i+1) r_i) <= K. Third (Theorem 3), we remove the power-of-two restriction m = 2^k via arbitrary-m balanced binary matching trees (|V| = 6m - 5, N = 3m - 2 for every m >= 2), slashing PPAD-hardness tree sizes by 8.4x-15.9x under kappa_d and 43.8x-86.5x under kappa_+; we prove exact optimality of node slope 6 uniquely at b in {2, 3} (with ternary b = 3 halving matching info sets) and unique leaf-count optimality 3m - 2 at b = 2, proving leaf-count PPAD-completeness under kappa_N = floor(N^2/9) for all r >= 3; and we exhibit explicit correlated (2m^2 support, c = 1/18, Nash regret 1/12) and parallel chance-branch (2q-player m^2-support) barriers. All results are backed by 20 constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-audited zero-float SHA-256 certificates, and 56 adversarial tests.

## Full Text

--- Page 1 ---
Exponentially Sharper Rational LP Gaps, Effective
Payoff-Rank Support Compression, and Sharpb-ary
Matching-Tree PPAD-Hardness for Extensive-Form
NFCE
Lluis Eriksson
Independent Researcher
https://github.com/lluiseriksson/nfce-extensive-form-sharp-gap-and-support
November 27, 2026
Abstract
Cheval, Horn, Paul, and Shirmohammadi ( arXiv:2611.34897v1, 2026) recently resolved
a major open problem in algorithmic game theory by placing exact normal-form correlated
equilibrium (NFCE) computation in perfect-recall extensive-form games inside PPAD for
arbitrary numbers of players, with output support at most K = 1 + Pn
i=1 di(di + 1), and
proving PPAD-completeness for two-player games under the quadratic support bounds
κd = (d1 + 1)(d2 + 1) and κ+ = max{κd,⌊|V| 2/36⌋}. We strengthen every quantitative
pillar of their framework and resolve structural optimality questions left open by their
analysis. First (Theorem 1), we prove an exponentially sharper uniform rational LP
gap by replacing their tree-wide denominator product B = Q
r∈R den(r) with the exact
path-LCM denominator L = lcmz,i den(pc(z)ui(z)) (cutting denominator bit-length log2 B
by 632×–884× on depth-10 binary chance trees) and applying Cramer’s rule with an unscaled
simplex row and column-norm Hadamard estimation on the active support of size r≤K :
every nonzero LP optimum satisfies t∗(S) ≥
√r (1 + rL2)r/2L
−1
, halving the dimension
exponent from (K + 1)K+1 to K1/2(1 + KL2)K/2 and reducing the total oracle bit-precision
log2(1/ϵΓ) by 4.91×–26.96× on certified chance-tree benchmarks up to depth h = 6 (and
asymptotically by Θ(|Z|/h)). Second (Theorem 2), we prove the exact two-player support
collapse 2(K−κ d) = d2
1 + d2
2 + (d1 −d 2)2 ≥ 0 (sharp on matching trees) and introduce the
polynomial-time computable effective payoff-deviation rank ri ≤d i, sharpening the general n-
player Carath´ eodory support bound toKeff = min
Q
i(di + 1), 1 +P
i(di + 1)ri

≤K . Third
(Theorem 3), we remove the power-of-two restriction m = 2k via arbitrary-m balanced
binary matching trees (|V| = 6m− 5, N = 3m− 2, di = m− 1 for every m≥ 2), slashing the
PPAD-hardness tree size by 8.4×–15.9× under κd and 43.8×–86.5× under κ+; we prove exact
optimality of the node slope 6 uniquely at branching factors b∈ {2, 3} (with ternary trees
b = 3 halving the number of information sets!) and unique leaf-count optimality 3 m− 2 at
b = 2, yielding PPAD-completeness under the leaf-count bound κN = ⌊N2/9⌋ already for all
r≥ 3; and we exhibit two explicit structural barriers showing why the matching-tree decoder
breaks at support 2 m2 (c = 1/18 > 1/36, constant Nash regret 1 /12) and why chance-
selected parallel matching pairs cannot amplify support lower bounds past m2. All results
are backed by 20 constructive Lean 4.36.0 theorems (zero sorry, zero Classical.choice),
16 AST-audited zero-float SHA-256 certificates, and 56 adversarial tests.
AI Disclosure.Google Antigravity assisted with symbolic determinant bounds, exact rational
Carath´ eodory/BFS verification, Lean 4 formalization, and manuscript drafting. All mathematical
proofs, exact rational certificates, Lean proofs, and final claims were audited and verified by the
author, who takes full responsibility for this work.
1

--- Page 2 ---
1 Introduction
Computing an exact normal-form correlated equilibrium (NFCE) in a finite, multiplayer extensive-
form game with imperfect information and perfect recall had long stood open between polynomial-
time extensive-form correlated equilibrium (EFCE) computation [ 7, 4, 5] and PPAD-complete
Nash equilibrium computation [ 2, 3]. Cheval, Horn, Paul, and Shirmohammadi [ 1] recently
resolved this problem via a two-stage PPAD algorithm (Theorem 1, Corollary 2, Theorem 6,
Theorem 7, and Lemma 14 of [1]):
1. Invoke the PPAD weak approximate-Nash oracle of Etessami [ 3] at binary accuracy
ϵΓ := 1
2((K + 1)B)−(K+1), where K = 1 + Pn
i=1 di(di + 1), di = P
I∈Ii(|A(I)| −1),
and B = Q
r∈R den(r) is the product of all input chance-edge and normalized payoff
denominators across the entire tree;
2. Decompose each player’s behavioral strategy into a realization-equivalent mixed strategy
αi of support mi ≤d i + 1 [6], compress the independent product N
i αi via sequential
prefix-expansion and Carath´ eodory BFS into an unnormalizedϵΓ-NFCE µ0 on at most K
pure-plan profiles (Algorithm 1 and Theorem 7 of [1]), and solve the compact sequence-form
reweighting LP (Lemma 13 of [ 1]) at t = 0, whose feasibility is guaranteed by the uniform
rational LP gapt ∗(S)∈ {0} ∪[ηCHPS,1] (Lemma 14 and Appendix B of [1]).
Complementing this upper bound, Theorem 3 and Corollary 20 of [ 1] prove PPAD-completeness
for two-player games under the prescribed support bounds κd = (d1 + 1)(d2 + 1) and κ+ =
max{κd,⌊|V| 2/36⌋}, by combining a source r×r bimatrix game with a depth-k binary matching
tree onm= 2 k labels (m≥8r 3 forκ d;m≥8r 4 andr≥5 forκ +).
Four sharp quantitative and structural questions arise immediately from [1]:
1. Oracle precision bottleneck:Multiplying every chance-edge and payoff denominator across
the entire tree into B = Q
r∈R den(r) inflates log2(1/ϵΓ) by a factor proportional to the tree
size |Z|, and scaling the simplex row and column t by B doubles the dimension exponent
in Hadamard’s inequality. How sharply can the uniform rational LP gapηbe tightened?
2. Support-size tightness:Can the general support bound K = 1+ P
i di(di +1) be compressed
using the payoff-weighted deviation subspace without breaking polynomial-time prefix
compression?
3. Hardness tree size and branching optimality:Is m = 2k necessary? Can the 8 r3 and 8r4
blowups be eliminated? Does a b-ary matching tree ( b≥ 3) beat the constant 1 /36 in
κV = ⌊|V| 2/36⌋, or is 1 /36 optimal across all b-ary trees? What happens for leaf-count
boundsκ N ?
4. Structural barriers:Why does the matching-tree entropy decoder fail past c = 1/36, and
can parallel chance-selected matching branches amplify the m2 support lower bound to
m2q?
Table 1 summarizes our complete answers to all four questions.
2 Main Theorems
We follow the exact extensive-form notation of [ 1, Section 2]: Γ is a finite n-player perfect-recall
game tree with node set V , terminal set Z (N = |Z|), chance-path probabilities pc(z) ∈Q >0,
normalized terminal payoffs ui(z) ∈Q∩ [0, 1], player-i information sets Ii, action sets A(I),
realization-polytope affine dimension di = P
I∈Ii(|A(I)| −1), pure-plan compatibility indicator
χi(σi, z) ∈ {0, 1}, and unnormalized deviation gainRi,σi,σ′
i
(µ) = P
τ:τi=σi µ(τ)[Ui(σ′
i, τ−i)−Ui(τ)].
2

--- Page 3 ---
Table 1: Quantitative and structural improvements over Cheval, Horn, Paul, and Shirmohammadi
(arXiv:2611.34897v1) [1]. All claims are backed by 20 Lean 4.36.0 theorems and 16 zero-float
rational certificates.
Quantity / Property Cheval et al. [1] Present Work
Denominator scale in LP
gap
Tree-wide product
B= Q
r∈R den(r)
Path-LCML= lcm z,i den(pc(z)ui(z))|B
Uniform LP gap lower
bound
((K+ 1)B) −(K+1) (Lem. 14,
App. B)
√
K(1 +KL 2)K/2L
−1
(Thm. 1)
Oracle bit budget
log2(1/ϵΓ)
Θ(K· |Z|logD) on depth-h
trees
Θ(K(hlogD+ logK)) (26.96×ath= 6;
log2 B/log 2 L: 632×–884×ath= 10)
Generaln-player support
bound
K= 1 + P
i di(di + 1) (Thm. 1,
Thm. 7)
Keff = min(Q
i(di + 1),1 + P
i(di + 1)ri)
2-player gapKvs.κ d ImplicitK≥κ d (Sec. 4.5) Exact 2(K−κ d) =d 2
1 +d 2
2 + (d1 −d 2)2
Hardness matching labels
m
Power of twom= 2 k only Arbitrary integerm≥2 (|V|= 6m−5
exact)
PPAD-hardness size (κd /
κ+)
m≥8r 3 (r≥2) /m≥8r 4
(r≥5)
8.4×–15.9×/ 43.8×–86.5×smaller|V|
b-ary matching tree
optimality
Binaryb= 2 only Node slope 6 optimal iffb∈ {2,3}(b= 3
halves|I i|)
Leaf-count boundκ N Not analyzedκ N =⌊N 2/9⌋PPAD-complete for allr≥3
Barriers past 1/36 andm 2 Open (Sec. 5) Explicit 2m 2 NFCE (c= 1/18) & 2q-player
m2 NFCE
For any nonempty finite support S⊆ Σ, t∗(S) denotes the optimal value of the conceptual
reweighting LP [1, Eq. (11)].
Theorem 1(Exponentially Sharper Uniform Rational LP Gap and Exact Realization).Assume
terminal payoffs are normalized to[0 , 1]. Define the playerwise and global path-LCM denominators
Li := lcmz∈Z den

pc(z)ui(z)

, L:= lcm i∈[n] Li.(1)
Then:
(a) Divisibility and exponential separation. L divides the tree-wide denominator product
B = Q
r∈R den(r)of [ 1, Theorem 6]. On a two-player (or n≥ 2-player) depth-h binary
chance tree ( N = 2 h leaves) with fair coins and constant payoff denominator D≥ 2,
log2 B≥ (2N− 2) + 2Nlog 2 D whereas log2 L≤h + log2 D (e.g., at h = 10, D= 10:8850
bits vs.14bits, a632×reduction;cert02).
(b)Unscaled-simplex column-Hadamard uniform LP gap.For every nonempty finite support
S⊆ Σwith |S| ≤K, let r≤ |S|be the active support size |supp (µ∗)| of an optimal vertex
(µ∗, t∗)of [1, Eq. (11)]. Then eithert ∗(S) = 0or
t∗(S)≥η sharp(r, L) := 1√r(1 +rL 2)r/2 L ≥ 1√
K(1 +KL 2)K/2 L
=:η sharp(K, L).(2)
Consequently, replacing ϵΓ in Theorem 6 of [ 1] by ϵ∗
Γ := 1
2ηsharp(K, L)preserves exact
reweighting while strictly improving upon ηCHPS = ((K + 1)B)−(K+1) for every K≥ 1and
B≥L≥2(Lean Theorem 1), halving the exponent ofKeven whenL=B.
(c) Exact r = 2 determinant bound and O(1/L) realization.For r = 2, every nonsingular
active unscaled-simplex vertex determinant satisfies |det (A′)| ≤4L (vs. Cheval et al.’s
27L3; Lean Theorem 19, cert15), and for every integer L≥ 2there exists a2 × 2rational
game with payoff denominator L and a2-profile support S achieving exact t∗(S) = 1
2L > 0
(Lean Theorem 15,cert03).
3

--- Page 4 ---
Theorem 2(Effective Payoff-Rank Support Compression and Two-Player Collapse).For each
player i∈ [n], let V dir
i := span{χi(σ′
i,·) −χ i(σi,·) : σi, σ′
i ∈ Σi} ⊆QZ be the leaf-realization
direction space of dimensionq i ≤d i, and define theeffective payoff-deviation rank
ri := dim span

(pc(z)ui(z))z∈Z ⊙v:v∈V dir
i
	
≤min

qi,|{z∈Z:p c(z)ui(z)̸= 0}|

,(3)
where⊙denotes coordinatewise product. Then:
(a) Polynomial-time payoff-rank compression.A rational basis of the weighted subspace in (3)
is computable in polynomial bit time directly from the sequence-form equations without
enumeratingΣ i. Running Algorithm 1 of [ 1] with the Deff = Pn
i=1 miri payoff-weighted
features (or taking the direct product when Q
i mi ≤D eff + 1) yields in PPAD an exact
rational NFCEµ ∗ with support size at most
Keff := min
 nY
i=1
(di + 1),1 +
nX
i=1
(di + 1)ri
!
≤K= 1 +
nX
i=1
di(di + 1) (4)
(Lean Theorem 5, cert04, cert06, cert16), reducing quadratic support to O(di)whenever
payoff rankr i =O(1).
(b) Exact two-player collapse and sharpness.For every2-player game,2( K−κ d) = d2
1 + d2
2 +
(d1 −d 2)2 ≥ 0(Lean Theorem 3, cert05), achieving a2 × reduction along d1 = d2 = d.
Moreover, κd = (d1 + 1)(d2 + 1)is tight: on every matching tree Mm (d1 = d2 = m− 1),
every exact NFCE has|supp(µ)| ≥m 2 =κ d.
Theorem 3(Arbitrary- m Trees, b-ary Optimality, Leaf-Count Completeness, and Structural
Barriers).The following sharp tightenings and structural limits hold for the two-player matching-
treePPAD-hardness framework of [1, Section 4]:
(a) Arbitrary-m binary trees and 8 .4×–86.5× reduction savings.Every integer m≥ 2(not
merely powers of two m = 2 k) admits a perfect-recall binary matching tree Mm with
m− 1internal prefixes, |V (Mm)| = 6m− 5, N(Mm) = 3 m− 2, and d1 = d2 = m− 1
(Lean Theorem 10, cert09). Taking m∗
κd := r2(r− 1) + 1(for r≥ 2) and m∗
κ+ :=
⌊r2(r2 + r− 3)/6⌋+ 1(for r≥ 5) proves PPAD-completeness of exact NFCE under κd and
κ+ = max{κd,⌊|V| 2/36⌋} with strict decoder regret ζ <1/r, shrinking |V| by8 .4×–15.9×
(r∈ [2, 20]) under κd and43 .8×–86.5× (r∈ [5, 25]) under κ+ (Lean Theorems 11–12,
cert10–cert11).
(b) Exact b-ary branching optimality and ternary info-set halving.A full b-ary ( b≥ 2)
matching tree withIinternal prefixes andm= (b−1)I+ 1labels has
|Vb(m)|= b2 +b
b−1 m− b2 + 1
b−1 , N b(m) = (b+ 1)m−b,
|Ii(Mb,m)|= m−1
b−1 , d i =m−1
(5)
(Lean Theorem 6). The node slope( b2 + b)/(b− 1)achieves its exact global minimum6if
and only if b∈ {2, 3} (Lean Theorem 7, cert07), so ternary matching trees ( b = 3) attain
the identical node count6 m− 5while cutting the number of matching information sets
in exact half (Lean Theorem 8, cert08). The leaf slope b + 1achieves its unique global
minimum3atb= 2(Lean Theorem 9).
(c) Leaf-count PPAD-completeness for all r≥ 3.Define κN := ⌊N2/9⌋ and κN+ :=
max{κd, κN }. Using m∗
N := ⌊r2(r2−2)/3⌋+1on Mm yields N−3(m+r−1) = r2−3r+1 ≥ 1
forevery r≥ 3(strictly earlier than the r≥ 5threshold for κV ; Lean Theorems 13–14),
provingPPAD-completeness underκ N+ (cert12).
4

--- Page 5 ---
Figure 1:Exponential Path-LCM bit savings and effective support compression.
(a) Comparison of Cheval et al.’s tree-wide product log2 B against our path-LCM log2 Lpath on
depth-h binary chance trees (N = 2h leaves, payoff denominator D = 10; cert02), reaching a
632× bit reduction at h = 10. (b) Support bounds on symmetric 2-player games ( d1 = d2 = d):
Cheval et al.’s general K = 1 + 2d(d + 1) vs. the sharp 2-player collapse κd = (d + 1)2 and linear
payoff-rank compressionK eff atr i = 2.
(d) Two structural barriers.(i)Constant-1 /36 correlated barrier:On2 × 2normalized Battle
of the Sexes combined with Mm, there exists an explicit exact NFCE of support2 m2
(limm→∞ 2m2/|V| 2 = 1 /18 > 1/36) whose source-game marginals x = y = (1 /2, 1/2)
suffer constant Nash regret1 /12 > 0independent of m (Lean Theorem 16, cert13).
(ii)Parallel chance-branch barrier:In any2 q-player game selecting uniformly among q
disjoint matching pairs of size m, synchronizing X2j−1 = X1 and X2j = X2 yields an exact
NFCE of support m2 ≪m 2q (Lean Theorem 17, cert14), showing that chance-selected
parallel matching branches cannot amplify support lower bounds pastm 2.
3 Proof of Theorem 1: Unscaled-Simplex Column-Hadamard
Gap
Proof of Theorem 1. Part (a).For every terminal node z∈Z , the chance probability pc(z)
is the product of chance-edge probabilities along the unique root-to- z path (each edge used
at most once), so den(pc(z)ui(z)) divides Q
e∈path(z) den(pe) ·den (ui(z)), which divides B =Q
r∈R den(r). Since B is a common multiple of all den(pc(z)ui(z)), their least common multiple
L = lcmz,i den(pc(z)ui(z)) divides B. On a complete depth- h binary chance tree (N = 2h leaves,
2(N− 1) fair-coin edges of denominator 2) with two players whose payoffs have denominator
D≥2, we haveB= 2 2(N−1) D2N whereas every path hasp c(z) = 2−h, soL|2 hD.
Part (b).Let S = {τ1, . . . , τk} (k≤K ) and let x∗ = (µ∗, t∗) be an optimal vertex of the
conceptual LP [ 1, Eq. (11)] with t∗ > 0. Because t∗ > 0, the inequality t≥ 0 is slack, and
since t∗ = 1 ≥η sharp holds trivially (as ηsharp < 1), we may assume 0 < t∗ < 1, so both box
constraints 0 ≤t≤ 1 are slack. Let J := {ℓ∈ [k] : µ∗(τℓ) > 0} be the active support, with size
r := |J| ∈ {1, . . . , k}. Every inactive variable µ∗(τℓ) = 0 ( ℓ /∈J) satisfies its tight boundary
constraint µ(τℓ) = 0 and is eliminated from the active vertex equations. The remaining r + 1
active variables (µ∗
J , t∗) are uniquely determined by r + 1 linearly independent tight constraints:
 Row 1: the probability-simplex equality P
j∈J µj = 1 (coefficient vector (1 , . . . ,1, 0), RHS
1).
5

--- Page 6 ---
Table 2: Exact zero-float comparison of oracle precision bit-budgets log2(1/η) (cert01) and
tree-size savings in the PPAD-hardness reductions (cert10–cert11).
Benchmark / Reduction Instance Cheval et al. [1] Present Work Reduction Cert
LP gap: 2-player (K= 13, h= 2, D= 2) 334 bits 68 bits 4.91×cert01
LP gap: Kuhn-like (K= 41, h= 3, D= 10) 2405 bits 379 bits 6.35×cert01
LP gap: chance tree (K= 127, h= 6, D= 10) 44238 bits 1641 bits 26.96×cert01
LP gap: same denom (K= 10, L=B= 10) 75 bits 55 bits 1.36×cert01
Hardnessκ d,r= 2 (m= 64 vs. 5)|V|= 387|V ∗|= 33 11.73×cert10
Hardnessκ d,r= 10 (m= 8192 vs. 901)|V|= 49259|V ∗|= 5513 8.94×cert10
Hardnessκ +,r= 5 (m= 8192 vs. 113)|V|= 49179|V ∗|= 705 69.76×cert11
Hardnessκ +,r= 20 (m= 2 21 vs. 27801)|V|= 12583329|V ∗|= 167223 75.25×cert11
 Rows 2, . . . , r+ 1: r active regret equalities P
j∈J am,jµj −t = 0 (m = 1, . . . , r), where
eacha m,j =1{τ j
i =σ i}[Ui(σ′
i, τj
−i)−U i(τj)]∈[−1,1]∩L −1Z.
(Indeed, if P
j∈J µj = 1 were not among the r + 1 independent rows, the r + 1 active regret
rows alone would form a homogeneous system Mhom(µ∗
J, t∗)T = 0 with zero RHS, contradictingP
j∈J µ∗
j = 1!)
Now multiply Rows 2, . . . , r+ 1 by L (leaving Row 1 unscaled!) and introduce the scaled
scalar variable ˜t:=Lt ∗. This produces the equivalent integer system
A′
µ∗
J
˜t

=


1
0
...
0

, A ′ =


1···1 0
La1,1 ···La 1,r −1
... ... ... ...
Lar,1 ···La r,r −1

 ∈Z (r+1)×(r+1),
with every entry Lam,j ∈Z∩ [−L, L]. By Cramer’s rule, ˜t = det(A′
˜t)/det (A′) where A′
˜t ∈
Z(r+1)×(r+1) replaces the last column of A′ by (1, 0, . . . ,0)T. Because t∗ > 0, ˜t = Lt∗ > 0, so
det(A′
˜t) is a nonzero integer and |det (A′
˜t)| ≥1. Applying Hadamard’s determinant inequality to
thecolumnsofA ′:
Each of the firstrcolumns has squared Euclidean norm 1 + Pr
m=1(Lam,j)2 ≤1 +rL 2;
The (r+ 1)-th column (0,−1, . . . ,−1)T has squared Euclidean norm exactlyr.
Therefore|det(A ′)| ≤√r(1 +rL 2)r/2, and dividing ˜tbyLgives
t∗ =
˜t
L ≥ 1
L|det(A ′)| ≥ 1√r(1 +rL 2)r/2 L =η sharp(r, L)≥ηsharp(K, L).
Strict dominance over ηCHPS for all r≥ 1, L≥ 2 follows by squaring: r(1 + rL2)rL2 ≤
r(r+ 1) rL2(r+1) <(r+ 1) 2(r+1)L2(r+1) (formalized constructively in Lean Theorem 1).
Part (c).For r = 2, expanding det(A′) along Row 1 gives det
1 1 0
a b−1
c d−1

= (a−b ) − (c−d )
with |a|,|b|,|c|,|d| ≤L , so |det (A′)| ≤4L (Lean Theorem 19, cert15). For the 2 × 2 game
with P = Q =
 0 1/L
1/L0

and 2-profile support S = {(0, 0), (1, 1)}, the regret inequalities are
1
Lµ(0, 0) ≤t and 1
Lµ(1, 1) ≤t subject to µ(0, 0) + µ(1, 1) = 1, attaining the unique minimum
t∗(S) = 1
2L atµ(0,0) =µ(1,1) = 1/2 (Lean Theorem 15,cert03).
6

--- Page 7 ---
4 Proof of Theorem 2: Effective Payoff-Rank Support Compres-
sion
Proof of Theorem 2. Part (a).By Lemma 8 of [ 1], for any distribution µ supported on Qn
i=1 Ai,
every deviation gain obeys
Ri,σi,σ′
i
(µ) =
X
z∈Z

χi(σ′
i, z)−χi(σi, z)

pc(z)ui(z)E µ

1{τi =σ i}
Y
j̸=i
χj(τj, z)

.
Let vσi,σ′
i
(z) := pc(z)ui(z)[χi(σ′
i, z) −χ i(σi, z)] be the payoff-weighted deviation vector. Using
the sequence-form equations of Koller and Megiddo [ 6] (exactly as in [ 1, Section 3.2]), we first
compute in polynomial bit time a rational basis {bi,1, . . . , bi,qi} (qi ≤d i) of V dir
i , scale each
basis vector coordinatewise by pc(z)ui(z), and apply exact rational Gaussian elimination to
extract a basis {wi,1, . . . , wi,ri} of the weighted subspace Wi := span{pc ⊙u i ⊙v : v∈V dir
i },
withr i = dimW i ≤min(q i,|{z:p c(z)ui(z)̸= 0}|). Defining the compressed feature vector
eΨi,σi,ℓ(τ) :=1{τ i =σ i}
X
z∈Z
wi,ℓ(z)
Y
j̸=i
χj(τj, z) (1≤ℓ≤r i, σi ∈ Ai),
any two distributions with equal expectation of eΨ have identical unnormalized deviation gains
Ri,σi,σ′
i
for all σ′
i ∈ Σi, because every vσi,σ′
i
∈W i is a linear combination of wi,1, . . . , wi,ri.
Running Algorithm 1 of [ 1] on the Deff = P
i miri ≤ P
i(di + 1)ri coordinates of eΨ (and taking
the explicit product N
i αi directly whenever Q
i mi ≤ 1 + Deff) computes in polynomial bit
time an unnormalized ϵ∗
Γ-NFCE µ0 with |supp (µ0)| ≤Keff ≤K (Lean Theorem 5). Exact
reweighting via Theorem 1 produces an exact NFCEµ ∗ with supp(µ∗)⊆supp(µ 0).
Part (b).Expanding 2( K−κ d) = 2[1 + d1(d1 + 1) + d2(d2 + 1) − (d1 + 1)(d2 + 1)] =
2(d2
1 + d2
2 −d 1d2) = d2
1 + d2
2 + (d1 −d 2)2 ≥ 0 (Lean Theorem 3). Sharpness on Mm (d1 =
d2 = m− 1) follows directly from Lemmas 17–18 of [ 1]: every exact NFCE µ on Mm satisfies
H(τ1, τ2)≥H(X 1 |τ 2) +H(X 2 |τ 1) = 2 logm, hence|supp(µ)| ≥m 2 =κ d.
5 Proof of Theorem 3: Arbitrary- m Trees, b-ary Optimality, and
Barriers
Proof of Theorem 3. Part (a).For any integer m≥ 2 (not necessarily a power of two), construct
a full rooted binary tree Tm with m leaves (e.g., recursively splitting m into ⌊m/2⌋ and ⌈m/2⌉).
Every full binary tree with m leaves has exactly m− 1 internal vertices. Turning each internal
vertex of Tm into a simultaneous binary match-mismatch stage (one Player 1 node, one 2-node
Player 2 information set, two disagreement leaves with payoff (0 , 1), and two continuations
to the left/right children) and each of the m leaves of Tm into an agreement leaf with payoff
(1, 0) yields a perfect-recall matching branch Mm with |V (Mm)| = 5(m− 1) + m = 6m− 5,
N(Mm) = 2(m− 1) +m = 3m− 2, and d1(Mm) = d2(Mm) = m− 1 (Lean Theorem 10, cert09).
Each player’s matching label Xi(σi) ∈ [m] is uniquely defined by following their prescribed
Left/Right bits from the root ofT m to a leaf, and Lemmas 16–19 of [1] apply verbatim.
Substituting intoζ=
q
1
2 log(κ/m2) with log(1 +x)≤x:
 Under κd = (m + r− 1)2, 1
2 log(κd/m2) = log(1 + r−1
m ) ≤ r−1
m . Setting m∗
κd = r2(r− 1) + 1
gives r−1
m∗κd
< 1
r2 and hence ζ <1/r, while shrinking m by > 8× (up to 15.9×) relative to
Cheval et al.’sm= 2 ⌈log2(8r3)⌉ (Lean Theorem 11,cert10).
7

--- Page 8 ---
Figure 2:Exact b-ary matching-tree optimality and PPAD-hardness tree-size savings.
(a) Node slope |Vb|/m = ( b2 + b)/(b− 1) attains its sharp global minimum 6 precisely at
b∈ {2, 3} (with ternary b = 3 halving the number of matching information sets), while leaf slope
Nb/m = b + 1 attains its unique minimum 3 at b = 2 (cert07–cert08). (b) Tree-size reduction
|VCHPS|/|V ∗| across r∈ [5, 25] achieved by arbitrary-m balanced binary trees and sharp Pinsker
thresholds: 8.4×–15.9×underκ d and 43.8×–86.5×underκ + (cert10–cert11).
 Under κ+ = max{κd,⌊|V| 2/36⌋} for r≥ 5, |V| −6(m + r− 1) = r2 − 5r + 3 ≥ 3 > 0
(Lean Theorem 13) gives κ+ = κV and 1
2 log(κV /m2) ≤log (1 + r2+r−3
6m ) ≤ r2+r−3
6m . Setting
m∗
κ+ = ⌊r2(r2 + r− 3)/6⌋ + 1 gives ζ <1/r while shrinking |V| by 43.8×–86.5× across
r∈[5,25] (Lean Theorem 12,cert11).
Part (b).In a full b-ary (b≥ 2) matching tree with I internal prefixes and m = (b− 1)I + 1
agreement leaves, each internal prefix contains 1 Player 1 node, b Player 2 nodes (one b-action
information set), and b(b− 1) disagreement leaves, totaling b2 + 1 nodes per prefix. Hence
|Vb(m)| = (b2 + 1)I + m = (b2 + b)I + 1 = b2+b
b−1 m− b2+1
b−1 , Nb(m) = b(b− 1)I + m = (b + 1)m−b ,
|Ii| = I = m−1
b−1 , and di = (b− 1)I = m− 1 (Lean Theorem 6). Since ( b2 + b) − 6(b− 1) =
(b− 2)(b− 3) ≥ 0 for all integers b≥ 2 with equality iff b∈ {2, 3} (Lean Theorem 7, cert07),
both b = 2 and b = 3 achieve the exact minimal node slope 6, while b = 3 cuts the number of
matching information sets in exact half ( I3 = (m− 1)/2 vs. I2 = m− 1 for every odd m; Lean
Theorem 8, cert08). Meanwhile Nb(m) − (3m− 2) = (b− 2)(m− 1) ≥ 0 with equality iff b = 2
for allm≥2 (Lean Theorem 9).
Part (c).Combining the source game G with Mm (b = 2) gives N = 3m− 2 + r2. For every
r≥ 3, N− 3(m+r−1) = r2−3r+1 ≥ 1 > 0 (Lean Theorem 14), so κd = (m+r−1)2 ≤ ⌊N2/9⌋ =
κN = κN+ . Setting m∗
N = ⌊r2(r2 − 2)/3⌋ + 1 gives 1
2 log(κN /m2) ≤log (1 + r2−2
3m ) ≤ r2−2
3m < 1
r2 ,
hence ζ < 1/r, proving PPAD-completeness of exact NFCE under κN+ (with membership
immediate fromκ d ≤κ N+ ;cert12).
Part (d).(i) Take the normalized 2 × 2 Battle of the Sexes source game P =
1 0
0 2/3

,
Q =
2/3 0
0 1

combined with Mm. Let µ play (Y1, Y2) = (1, 1) with probability 1 /2 and (2 , 2)
with probability 1/2, independently of uniform ( X1, X2) ∈ [m]2. Then |supp (µ)| = 2m2 (with
2m2/|V| 2 → 1/18 as m→ ∞). Conditional on any recommendation ( yi, xi), the opponent’s
source action is deterministically yi (a pure Nash equilibrium of ( P, Q)) and the opponent’s
matching label is uniform on [ m], so µ is an exact NFCE. Yet its marginals x = y = (1/2, 1/2)
yield Player 1 payoff 5 /12 vs. pure action 1 payoff 1 /2, a constant Nash regret 1 /12 > 0
independent of m (Lean Theorem 16, cert13). (ii) In a 2 q-player game where a public chance
node selects uniformly among q disjoint matching pairs (1, 2), . . . ,(2q− 1, 2q) each on [m], sample
(u, v) uniformly in [ m]2 and recommend X2j−1 = u, X2j = v for all j∈ [q]. Every player sees
8

--- Page 9 ---
their partner’s matching label uniformly on [ m] conditional on their own recommendation, so
this distribution is an exact NFCE with support size m2 < m2q for all q≥ 2, m≥ 2 (Lean
Theorem 17,cert14).
6 Formal Verification and Reproducibility
All code, Lean 4 proofs, certificates, and manuscript sources are publicly available at https:
//github.com/lluiseriksson/nfce-extensive-form-sharp-gap-and-support under MIT
(code, Lean proofs, certificates) and CC-BY-4.0 (manuscript, figures):
1. Constructive Lean 4.36.0( lean/NFCESharpGapAndSupport.lean ): 20 theorems
compiled with -DwarningAsError=true, zero sorry, zero Classical.choice, zero custom
axioms, and zero external dependencies.
2. AST-Audited Zero-Float Verifier( verification/verify_nfce_sharp_gap.py ):
Pure int/Fraction verifier emitting 16 SHA-256 certificates ( certificates/manifest.
json), including exact rational LP solving, exact sequence-form payoff-rank compression,
exact rational BFS execution of Algorithm 1 on a 3-player game, arbitrary- m and ternary
matching tree constructions, and both structural barriers.
3. Adversarial Test Suite( tests/test_adversarial.py): 56 passing tests verifying AST
zero-float compliance, SHA-256 integrity, Hadamard determinant bounds, exact Pinsker
bounds acrossr∈[2,100], and barrier counterexamples.
7 Conclusion
We have sharpened the PPAD algorithm and matching-tree hardness framework of Cheval et
al. [1] along every quantitative axis: replacing tree-wide denominator products with path-LCMs
and halving the Cramer–Hadamard dimension exponent, introducing polynomial-time effective
payoff-rank support compression Keff ≤K , shrinking the PPAD-hardness tree sizes by up to
86.5× via arbitrary-m trees while characterizing exact b-ary optimality (b∈ {2, 3} for nodes,
b = 2 for leaves) and proving leaf-count PPAD-completeness for all r≥ 3, and identifying
exact correlated and chance-parallel barriers explaining why pushing hardness beyond quadratic
support requires fundamentally new correlation-busting gadgets.
References
[1] V. Cheval, F. Horn, S. Paul, and M. Shirmohammadi,Computing Normal-Form Correlated
Equilibria in Extensive-Form Games is in PPAD, arXiv:2611.34897v1 (Nov. 2026).
[2] X. Chen, X. Deng, and S.-H. Teng,Settling the complexity of computing two-player Nash
equilibria, J. ACM56(3), 14:1–14:57 (2009).
[3] K. Etessami,The complexity of computing a (quasi-)perfect equilibrium for an n-player
extensive-form game of perfect recall, Games Econ. Behav.125, 107–140 (2021).
[4] W. Huang and B. von Stengel,Computing an extensive-form correlated equilibrium in
polynomial time, in WINE 2008, LNCS 5385, pp. 506–513 (2008).
[5] A. X. Jiang and K. Leyton-Brown,Polynomial-time computation of exact correlated equilib-
rium in compact games, Games Econ. Behav.91, 347–359 (2015).
[6] D. Koller and N. Megiddo,Finding mixed strategies with small supports in extensive form
games, Int. J. Game Theory25(1), 73–92 (1996).
9

--- Page 10 ---
[7] B. von Stengel and F. Forges,Extensive-form correlated equilibrium: Definition and compu-
tational complexity, Math. Oper. Res.33(4), 1002–1022 (2008).
10
