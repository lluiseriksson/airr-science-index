# Bhattacharyya-Volatility Laplacian Decompositions, Harmonic-Risk Duality, Universal Factor-of-2 Le Cam Sandwiches, and Exact Chernoff Tensorization Exponents for chi^2 Strong Data-Processing Inequalities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-44PEEE4YMY96EBHH/](https://airr.science/papers/ARR-2026-44PEEE4YMY96EBHH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-44PEEE4YMY96EBHH/ARR-2026-44PEEE4YMY96EBHH-v1.pdf](https://airr.science/papers/ARR-2026-44PEEE4YMY96EBHH/ARR-2026-44PEEE4YMY96EBHH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-44PEEE4YMY96EBHH` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Information Theory
- **Keywords:** strong data-processing inequalities, chi-squared contraction coefficient, Bhattacharyya affinity, graph Laplacian, Le Cam divergence, Chernoff information, Markov channels, information theory
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24643094](https://doi.org/10.5281/zenodo.24643094) · **ARK:** [ark:/77985/a1arr202644peee4ymy96ebhh.v1](https://n2t.net/ark:/77985/a1arr202644peee4ymy96ebhh.v1)

## How to Cite

> Lluis Eriksson (2026). Bhattacharyya-Volatility Laplacian Decompositions, Harmonic-Risk Duality, Universal Factor-of-2 Le Cam Sandwiches, and Exact Chernoff Tensorization Exponents for chi^2 Strong Data-Processing Inequalities. AIRR.SCIENCE, ARR-2026-44PEEE4YMY96EBHH (v1). https://airr.science/papers/ARR-2026-44PEEE4YMY96EBHH/ https://doi.org/10.5281/zenodo.24643094

```bibtex
@article{arr_2026_44peee4ymy96ebhh,
  author  = {Lluis Eriksson},
  title   = {{Bhattacharyya-Volatility Laplacian Decompositions, Harmonic-Risk Duality, Universal Factor-of-2 Le Cam Sandwiches, and Exact Chernoff Tensorization Exponents for chi^2 Strong Data-Processing Inequalities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-44PEEE4YMY96EBHH (v1)},
  url     = {https://airr.science/papers/ARR-2026-44PEEE4YMY96EBHH/},
  doi     = {10.5281/zenodo.24643094},
}
```

## Abstract

Let K in R_{>=0}^{m x n} be a finite discrete Markov channel (m, n >= 2) and let eta_{chi^2}(q, K) and eta_{chi^2}(K):= sup_{q in Delta_m} eta_{chi^2}(q, K) denote its prior-dependent and global Pearson chi^2 strong data-processing inequality (SDPI) contraction coefficients. First, for every full-support prior q with output marginal r = qK and forward-backward Gram operator G(q, K), we prove an exact positive-semidefinite Laplacian splitting I_m - G(q, K) = tilde{L}_{BC}(q) + tilde{L}_{Var}(q) >= tilde{L}_{BC}(q) >= L_{BC}(q) >= 0, yielding full-spectrum Weyl contraction bounds, exact zero-volatility rigidity for single-overlap channels (recovering the exact gap sin^2(pi/m) on the lazy cycle W_m where Dobrushin eta_{TV}=1 is trivial, with a factor-m gain over L_{BC}), and a support-normalized Fourier-Bhattacharyya inequality on arbitrary finite abelian groups. Second, for binary-input channels K = (p; q), we establish the Bayesian harmonic-risk identity 1 - eta_{chi^2}(y; p, q) = H_{p,q}(y), closed-form posterior-covariance derivatives, an exact four-regime phase classification via (Delta_0, Delta_1), and exact three-class rigidity for global Bhattacharyya saturation eta_{chi^2}(p, q) = 1 - BC(p, q)^2. Third, pairing a five-line polytope-vertex proof of binary reduction with harmonic-risk duality, we prove H^2_{max}(K) <= LC_{max}(K) <= eta_{chi^2}(K) <= min{eta_{TV}(K), 1 - BC_{min}(K)^2} <= 2 H^2_{max}(K), showing that closed-form Le Cam divergence approximates eta_{chi^2}(K) universally within a sharp factor of 2 (attained by Z_eps as eps -> 0+, and exact on all involution-symmetric binary channels). Fourth, we prove an elementary uniform finite-d Chebyshev-tilted Chernoff sandwich for 1 - eta_{chi^2}(K^{otimes d}) and derive the exact parity-resolved sech-lattice prefactor law for BSC(p)^{otimes d}.

## Full Text

Bhattacharyya–Volatility Laplacian Decompositions,
Harmonic-Risk Duality, Universal Factor-of-2 Le Cam
Sandwiches, and Exact Chernoff Tensorization
Exponents for χ2 Strong Data-Processing Inequalities
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
November 29, 2026
Abstract
Let K ∈Rm×n
≥0
be a finite discrete Markov channel (m, n ≥2) and let ηχ2(q, K) and
ηχ2(K) := supq∈∆m ηχ2(q, K) denote its prior-dependent and global Pearson χ2 strong data-
processing inequality (SDPI) contraction coefficients. We develop a unified spectral, convex-
analytic, and information-geometric framework governing both the full singular spectrum of
K at fixed priors and the global multi-input and tensor-power contraction behavior of K.
First, for every full-support prior q ∈∆+
m with output marginal r = qK (restricted to
supp(r)) and symmetrized forward–backward Gram operator G(q, K) := D1/2
q
KD−1
r K⊤D1/2
q
,
we prove an exact positive-semidefinite Laplacian splitting
Im −G(q, K) = eLBC(q) + eLVar(q) ⪰eLBC(q) ⪰LBC(q) ⪰0,
where
eLBC(q)
carries
support-normalized
Bhattacharyya
edge
affinities
eBik(q)
:=
BC(Ki, Kk)2/r(Sik) (Sik := supp(Ki) ∩supp(Kk)) and eLVar(q) carries conditional posterior-
volatility edge weights Vik(q) := r(Sik) VarY ∼r(·|Sik)(√KiY KkY /rY ) ≥0.
This yields
all-eigenvalue Weyl contraction bounds σ2
r(q, K) ≤1 −λr( eLBC(q)), exact zero-volatility
rigidity for every single-overlap channel (|Sik| ≤1 for all i ̸= k, including simple weighted
graph-incidence channels and nearest-neighbor lazy cycle walks Wm where Dobrushin’s
coefficient ηTV(Wm) = 1 is trivial while eLBC(u) recovers the exact gap sin2(π/m) and improves
unnormalized LBC(u) by a factor of m), and a support-normalized Fourier–Bhattacharyya
inequality on arbitrary finite abelian groups Γ.
Second, for any binary-input channel K =
p
q

, we establish the exact Bayesian harmonic-
risk identity 1 −ηχ2(y; p, q) = Hp,q(y) := P
j∈S pjqj/((1 −y)pj + yqj), express its derivatives
in closed form via posterior-risk covariance H′
p,q(y) = −Covry(Π, Π(1 −Π))/(y2(1 −y)2),
classify the minimizer into an exact four-regime (flat BEC plus three non-degenerate phase)
trichotomy governed by the support-restricted Pearson discrepancies (∆0, ∆1), and prove that
global Bhattacharyya saturation ηχ2(p, q) = 1 −BC(p, q)2 holds if and only if (p, q) belongs to
exactly three canonical classes: trivial/disjoint pairs, generalized Z-channels, or full-support
two-ratio channels isomorphic to 2 × 2 binary asymmetric channels.
Third, combining a self-contained five-line polytope-vertex proof of binary-input reduction
ηχ2(K) = maxi<k ηχ2(Ki, Kk) (Cohen–Kemperman–Zbăganu; Ordentlich–Polyanskiy) with
harmonic-risk duality, we establish the universal two-sided sandwich
max
i<k H2(Ki, Kk) ≤max
i<k LC(Ki, Kk) ≤ηχ2(K)
≤min

ηTV(K), 1 −BCmin(K)2	
≤2 max
i<k H2(Ki, Kk),
proving that the closed-form symmetric Le Cam divergence LCmax(K) approximates ηχ2(K)
universally within a sharp factor of 2 (attained asymptotically by Z-channels Zϵ as ϵ →0+
with ratio 2 −ϵ, and equal to 1 on every involution-symmetric binary channel).
1
AIRR.SCIENCE  ·  ARR-2026-44PEEE4YMY96EBHH v1  [v1]  29 Nov 2026


Fourth, we resolve the dichotomy on d-fold tensor powers K⊗d: while fixed product priors
remain dimension-free (ηχ2(q⊗d, K⊗d) = ηχ2(q, K)), an elementary Chebyshev-tilted proof
establishes the uniform finite-d two-sided sandwich 1
2 exp(−dCmax(K) −
p
2dVmax(K)) ≤
1 −ηχ2(K⊗d) ≤exp(−dCmax(K)) governed by the exact pairwise Chernoff information
Cmax(K), and for BSC(p)⊗d we derive the exact parity-resolved hyperbolic-secant lattice
prefactor law 1 −ηχ2(BSC(p)⊗d) ∼
p
2/(πd) Sρ(α) e−dC(p) (d ≡ρ (mod 2)). All theorems
are verified computationally to machine precision via an open-source reproducibility suite.
Keywords: strong data-processing inequalities, χ2-contraction coefficient, Bhattacharyya affinity,
graph Laplacian, Le Cam divergence, Chernoff information, Markov channels.
1
Introduction
Strong data-processing inequalities (SDPIs) quantify the strict loss of statistical distinguishability
induced by a noisy Markov channel K ∈Rm×n
≥0
(Pn
j=1 Kij = 1 for all i ∈[m] := {1, . . . , m}).
Given a convex function f : (0, ∞) →R with f(1) = 0 and the associated Csiszár f-divergence
Df(p ∥q), the prior-dependent and global contraction coefficients are
ηf(q, K) :=
sup
p∈∆m\{q}
supp(p)⊆supp(q)
Df(pK ∥qK)
Df(p ∥q)
,
ηf(K) := sup
q∈∆m
ηf(q, K),
where ∆m := {q ∈Rm
≥0 : Pm
i=1 qi = 1} is the input probability simplex (with the convention
ηf(ei, K) := 0 for point-mass priors where the feasible set is empty) and ∆+
m := {q ∈∆m : qi >
0 ∀i}. Among all f-divergences, the Pearson χ2-divergence χ2(p ∥q) := P
i(pi −qi)2/qi occupies
a uniquely central position [1, 4, 9, 8]:
1. It equals the squared Hirschfeld–Gebelein–Rényi (HGR) maximal correlation ρm(X; Y )2 =
σ2(D1/2
q
KD−1/2
qK
)2 at every prior q (with D−1/2
qK
restricted to supp(qK)) [2, 6], bridging
information theory with spectral graph theory and reversible Markov chains.
2. It universalizes lower and upper bounds across f-divergences: for every twice-differentiable
strictly convex f with f′′(1) > 0, ηχ2(q, K) ≤ηf(q, K) ≤ηTV(K), where ηTV(K) :=
maxi<k TV(Ki, Kk) is Dobrushin’s ergodicity coefficient [5, 8].
3. As conjectured by Cohen, Kemperman, and Zbăganu [4] and resolved in full generality by
Ordentlich and Polyanskiy [7], the global contraction coefficient ηχ2(K) reduces to binary-
input subchannels, whereas the local spectral contraction ηχ2(q, K) at a fixed prior q is
genuinely multi-input and sensitive to the global connectivity of the channel’s overlap graph.
Despite this mature foundation, four fundamental structural questions have remained frag-
mented across spectral Markov theory, binary hypothesis testing, and f-divergence geometry:
1. Exact spectral decomposition beyond Dobrushin. When a multi-input channel K
is sparse or local—for example, a nearest-neighbor channel on a cycle where distant input
rows have disjoint supports—Dobrushin’s coefficient satisfies ηTV(K) = 1 and pairwise
minimum-overlap bounds vanish identically. Can Im −G(q, K) be decomposed exactly into an
explicit Bhattacharyya graph Laplacian plus a positive-semidefinite remainder that captures
full-spectrum contraction even when ηTV(K) = 1?
2. Exact geometry and saturation rigidity of binary-input SDPIs. While the closed-form
identity ηχ2(BAC(a, b)) = (
p
a(1 −b) −
p
b(1 −a))2 = 1 −BC2 is classical for 2 × 2 channels
BAC(a, b) :=
 a 1−a
b 1−b
 [1, 8], what governs the optimal prior y∗∈[0, 1] for arbitrary 2 × n
channels, when does y∗collapse to a boundary 0+ or 1−, and which channels exact-saturate
the Bhattacharyya ceiling 1 −BC(p, q)2?
2


3. Closed-form universal approximation of ηχ2(K). Computing ηχ2(K) requires optimizing
over priors q ∈∆m. Does a single elementary, closed-form symmetric divergence approximate
ηχ2(K) within a small universal constant across all discrete Markov channels, and what is
the sharp worst-case constant?
4. Tensor-power amplification vs. product-prior invariance. While ηχ2(q⊗d, K⊗d) =
ηχ2(q, K) is dimension-free for product priors, allowing correlated priors on K⊗d drives
ηχ2(K⊗d) →1. What is the exact finite-d exponential rate and sub-exponential prefactor
governing 1 −ηχ2(K⊗d)?
Summary of Main Results
This paper resolves all four questions through four tightly coupled theorems:
• Theorem 2.2 (Exact Support-Normalized Bhattacharyya–Volatility Laplacian
Decomposition): For every K ∈Rm×n
≥0
and q ∈∆+
m, Im −G(q, K) = eLBC(q) + eLVar(q) ⪰
eLBC(q) ⪰LBC(q) ⪰0. This yields full-spectrum Weyl bounds σ2
r(q, K) ≤1−λr( eLBC(q)), exact
trace-contraction bounds, zero-volatility rigidity for every single-overlap channel (|Sik| ≤1,
recovering the exact spectrum sin2(πt/m) of the lazy cycle Wm with a factor-m gain over
LBC(u)), and a support-normalized Fourier–Bhattacharyya inequality on every finite abelian
group Γ.
• Theorem 3.1 (Binary-Input Harmonic-Risk Duality, Four-Regime Trichotomy, and
Saturation Rigidity): For every binary-input channel K =
p
q
, 1 −ηχ2(y; p, q) = Hp,q(y) =
Ery[Π(1 −Π)]/(y(1 −y)) is convex with H′
p,q(y) = −Covry(Π, Π(1 −Π))/(y2(1 −y)2), admits
an exact classification into the flat BEC regime plus Phases I–III via (∆0, ∆1), and saturates
ηχ2(p, q) = 1 −BC(p, q)2 if and only if (p, q) is trivial/disjoint, a generalized Z-channel, or a
full-support two-ratio channel isomorphic to BAC(a, b).
• Theorem 4.1 (Polytope-Vertex Binary Reduction and Universal Factor-of-
2 Le Cam Sandwich):
Pairing a self-contained five-line polytope-vertex proof of
ηχ2(K) = maxi<k ηχ2(Ki, Kk) with Theorem 3.1, we prove H2
max(K) ≤LCmax(K) ≤
ηχ2(K) ≤min{ηTV(K), 1−BCmin(K)2} ≤2H2
max(K), yielding the universally sharp factor-of-
2 approximation 1 ≤ηχ2(K)/LCmax(K) ≤2 (saturated by Zϵ as ϵ →0+, and exact equality
ηχ2 = LC for every involution-symmetric binary channel).
• Theorem 5.1 (Chernoff Tensorization Exponents and Parity-Resolved sech-Lattice
Law): While product priors satisfy ηχ2(q⊗d, K⊗d) = ηχ2(q, K), an elementary Chebyshev-
tilted proof yields 1
2e−dCmax(K)−√
2dVmax(K) ≤1 −ηχ2(K⊗d) ≤e−dCmax(K) for all d ≥1 when
Sik ̸= ∅, establishing limd→∞−1
d log(1 −ηχ2(K⊗d)) = Cmax(K). For BSC(p)⊗d, we prove
the exact even/odd parity prefactor law 1 −ηχ2(BSC(p)⊗d) ∼
p
2/(πd) Sρ(α) e−dC(p) (d ≡ρ
(mod 2)) governed by the Jacobi hyperbolic-secant lattice sums S0(α) and S1(α).
All analytical formulas, spectral bounds, saturation classes, and asymptotic laws are
verified numerically in an open-source Python suite (https://github.com/lluiseriksson/
sdpi-bhattacharyya-laplacian).
2
Exact Bhattacharyya–Volatility Laplacian Decomposition
Throughout, K ∈Rm×n
≥0
(m, n ≥2) is a row-stochastic matrix with rows K1, . . . , Km ∈∆n.
For any full-support input prior q ∈∆+
m, let r := qK ∈∆n be the induced output marginal
(rj = Pm
i=1 qiKij); restricting outputs to supp(r) = {j ∈[n] : rj > 0} leaves all divergences
invariant, so without loss of generality rj > 0 for all j ∈[n] in local statements.
3


Define the normalized channel operator A(q, K) := D1/2
q
KD−1/2
r
∈Rm×n
≥0
and the symmetrized
forward–backward Gram matrix
G(q, K) := A(q, K)A(q, K)⊤= D1/2
q
KD−1
r K⊤D1/2
q
∈Rm×m
≥0
,
whose entries are G(q, K)ik = √qiqk Wik(q) with
Wik(q) :=
X
j∈supp(r)
KijKkj
rj
.
(1)
Since G(q, K)√q = √q and G(q, K) ⪰0 has eigenvalues 1 = σ2
1 ≥σ2
2 ≥· · · ≥σ2
m ≥0,
the variational characterization of Pearson χ2 contraction [1, 6] gives ηχ2(q, K) = σ2
2(q, K) =
λ2(G(q, K)) and, more generally, Im −G(q, K) has eigenvalues 0 = 1 −σ2
1 ≤1 −σ2
2 ≤· · · ≤
1 −σ2
m ≤1.
Definition 2.1 (Prior-Weighted Graph Laplacian and Support-Normalized Affinities). For any
symmetric nonnegative matrix M ∈Rm×m
≥0
and prior q ∈∆+
m, define the symmetric prior-weighted
normalized graph Laplacian
LM(q) := diag(Mq) −D1/2
q
MD1/2
q
∈Rm×m.
For each pair (i, k) ∈[m]2, let Sik := {j ∈[n] : KijKkj > 0} be the joint support, r(Sik) :=
P
j∈Sik rj ∈[0, 1] its marginal output mass, and BC(Ki, Kk) := Pn
j=1
pKijKkj the Bhattacharyya
coefficient. Define the three symmetric nonnegative affinity matrices B, eB(q), V (q) ∈Rm×m
≥0
by
Bik := BC(Ki, Kk)2,
eBik(q) :=





BC(Ki, Kk)2
r(Sik)
,
Sik ̸= ∅,
0,
Sik = ∅,
Vik(q) :=





r(Sik) VarY ∼r(·|Sik)
 √KiY KkY
rY
!
,
Sik ̸= ∅,
0,
Sik = ∅,
where r(· | Sik) is the conditional probability distribution rj/r(Sik) on Sik. Set LBC(q) := LB(q),
eLBC(q) := Le
B(q)(q), and eLVar(q) := LV (q)(q).
Note that for any v = D1/2
q
f ∈Rm and any symmetric M ∈Rm×m
≥0
,
v⊤LM(q)v =
m
X
i,k=1
qiqkMikf2
i −
m
X
i,k=1
qiqkMikfifk = 1
2
m
X
i,k=1
qiqkMik(fi −fk)2 ≥0,
(2)
with LM(q)√q = 0, and the diagonal entries Mii cancel identically in LM(q). We label the
eigenvalues of any PSD Laplacian LM(q) in non-decreasing order as 0 = λ1(LM(q)) ≤λ2(LM(q)) ≤
· · · ≤λm(LM(q)).
Theorem 2.2 (Exact Bhattacharyya–Volatility Laplacian Decomposition). Let K ∈Rm×n
≥0
be a
Markov channel and q ∈∆+
m any full-support prior.
(a) Exact PSD Operator Splitting and Loewner Hierarchy.
The forward–backward
contraction Laplacian decomposes identically as
Im −G(q, K) =
eLBC(q) + eLVar(q),
(3)
and satisfies the three-tier Loewner ordering
Im −G(q, K) =
eLBC(q) + eLVar(q) ⪰
eLBC(q) ⪰LBC(q) ⪰0.
(4)
4


(b) Full-Spectrum Weyl Bounds and Overlap-Graph Connectivity. For every index
r ∈{2, . . . , m}, the squared singular values σ2
r(q, K) of D1/2
q
KD−1/2
qK
satisfy
σ2
r(q, K) ≤1 −λr
 eLBC(q)
 ≤1 −λr
LBC(q)
 ≤1 −min
i̸=k BC(Ki, Kk)2.
(5)
Summing over r = 2, . . . , m yields the exact Hilbert–Schmidt trace contraction bound
m
X
r=2
σ2
r(q, K) ≤(m −1) −
m
X
i,k=1
i̸=k
qk eBik(q) ≤(m −1) −
m
X
i,k=1
i̸=k
qkBC(Ki, Kk)2.
(6)
In particular, ηχ2(q, K) = σ2
2(q, K) < 1 whenever the Bhattacharyya overlap graph
GBC := ([m], {{i, k} : BC(Ki, Kk) > 0}) is connected, even when ηTV(K) = 1 and
mini̸=k BC(Ki, Kk) = 0.
(c) Zero-Volatility Rigidity. Equality Im −G(q, K) = eLBC(q) (equivalently eLVar(q) = 0)
holds if and only if for every pair i ̸= k with Sik ̸= ∅, the ratio j 7→
pKijKkj/rj is constant
on Sik. In particular, every single-overlap channel (|Sik| ≤1 for all i ̸= k, including all
simple weighted graph-incidence channels, BEC(ϵ), Z-channels, and nearest-neighbor lazy
cycle walks) satisfies Im −G(q, K) = eLBC(q) identically for every prior q ∈∆+
m.
(d) Support-Normalized Finite Abelian Group Fourier–Bhattacharyya Inequality.
Let Γ be a finite abelian group, c ∈∆(Γ) a probability distribution on Γ with shifted
distributions (τdc)(x) := c(x + d) and overlap supports Sd := {x ∈Γ : c(x)c(x + d) > 0}, and
ˆc(χ) := P
x∈Γ c(x)χ(x) its Fourier transform for any character χ ∈bΓ. Then
1 −|ˆc(χ)|2 ≥
X
d∈Γ
Sd̸=∅
BC(c, τdc)2
|Sd|
1 −Re χ(d)
 ≥
1
|Γ|
X
d∈Γ
BC(c, τdc)21 −Re χ(d)
,
(7)
with exact equality in the first inequality for all χ ∈bΓ whenever |Sd| ≤1 for all d ̸= 0.
Proof. (a) First compute (Wq)i for each i ∈[m]: using rj = Pm
k=1 qkKkj and row stochasticity
P
j Kij = 1,
(Wq)i =
m
X
k=1
qk
X
j∈supp(r)
KijKkj
rj
=
X
j∈supp(r)
Kij
rj
 m
X
k=1
qkKkj
!
=
X
j∈supp(r)
Kij = 1.
Hence diag(Wq) = Im, and therefore Im −G(q, K) = diag(Wq) −D1/2
q
WD1/2
q
= LW (q).
Now fix any pair (i, k) ∈[m]2. If Sik = ∅, then Wik(q) = 0 = eBik(q) + Vik(q). If Sik ̸= ∅, then
since q ∈∆+
m we have rj ≥qiKij + qkKkj > 0 for every j ∈Sik, so r(Sik) > 0. Define the random
variable Zik(Y ) := √KiY KkY /rY under the conditional probability law Y ∼r(· | Sik). Direct
evaluation gives
Er(·|Sik)[Zik] =
X
j∈Sik
rj
r(Sik)
pKijKkj
rj
= BC(Ki, Kk)
r(Sik)
,
Er(·|Sik)[Z2
ik] =
X
j∈Sik
rj
r(Sik)
KijKkj
r2
j
= Wik(q)
r(Sik) .
By the identity E[Z2
ik] = (E[Zik])2 + Var(Zik), multiplying both sides by r(Sik) yields
Wik(q) = BC(Ki, Kk)2
r(Sik)
+ r(Sik) Varr(·|Sik)(Zik) =
eBik(q) + Vik(q).
(8)
5


Since the map M 7→LM(q) is linear in M, substituting (8) into Im −G(q, K) = LW (q) establishes
(3). Because Vik(q) ≥0 and eBik(q) ≥Bik ≥0 (as r(Sik) ≤1 whenever Sik ̸= ∅), (2) implies
eLVar(q) ⪰0 and eLBC(q) −LBC(q) = Le
B(q)−B(q) ⪰0, proving (4).
(b) By Weyl’s monotonicity theorem applied to (4), we have 1 −σ2
r(q, K) = λr(Im −
G(q, K)) ≥λr( eLBC(q)) ≥λr(LBC(q)) for every r ∈{2, . . . , m}.
Moreover, writing bmin :=
mini̸=k BC(Ki, Kk)2, for any v = D1/2
q
f ⊥√q with ∥v∥2 = 1 (so P
i qifi = 0 and P
i qif2
i = 1),
(2) gives
v⊤LBC(q)v = 1
2
X
i̸=k
qiqkBik(fi −fk)2
≥bmin
2
X
i,k
qiqk(fi −fk)2 = bmin

X
i
qif2
i −
 X
i
qifi
!2
= bmin,
so λr(LBC(q)) ≥λ2(LBC(q)) ≥bmin, proving (5). For (6), note that Tr(LM(q)) = P
i(Mq)i −
P
i qiMii = P
i̸=k qkMik, and taking traces in (4) gives Pm
r=2(1 −σ2
r) = Tr(Im −G(q, K)) ≥
Tr( eLBC(q)) ≥Tr(LBC(q)). Finally, by (2), v⊤eLBC(q)v = 0 iff fi = fk whenever BC(Ki, Kk) > 0;
hence if GBC is connected, ker( eLBC(q)) = span{√q}, so λ2( eLBC(q)) > 0 and ηχ2(q, K) ≤
1 −λ2( eLBC(q)) < 1.
(c) By (2), eLVar(q) = 0 iff qiqkVik(q) = 0 for all i ̸= k. Since qi, qk > 0, this holds iff
Varr(·|Sik)(√KiY KkY /rY ) = 0 whenever Sik ̸= ∅, i.e., j 7→
pKijKkj/rj is constant on Sik. When
|Sik| ≤1, any function on Sik is trivially constant, so Vik(q) = 0 for every q ∈∆+
m.
(d) Consider the convolution channel Kxy := c(y −x) on Γ with uniform prior ux = 1/|Γ|.
Then ry = 1/|Γ| for all y ∈Γ, and for any x, z ∈Γ with d := z −x, the joint support
Sx,x+d = {y ∈Γ : c(y −x)c(y −x −d) > 0} has cardinality |Sx,x+d| = |S−d| = |Sd| (via
w = y −x −d) and marginal mass r(Sx,x+d) = |Sd|/|Γ|, while BC(Kx, Kx+d) = BC(c, τdc).
Thus G(u, K), eLBC(u), and LBC(u) are all Γ-invariant convolution operators, simultaneously
diagonalized by the orthonormal character basis {|Γ|−1/2χ : χ ∈bΓ}. On the eigenvector χ,
G(u, K) has eigenvalue |ˆc(χ)|2, while eLBC(u) has eigenvalue
1
|Γ|
X
d∈Γ
Sd̸=∅
BC(c, τdc)2
|Sd|/|Γ|
1 −χ(d)
 =
X
d∈Γ
Sd̸=∅
BC(c, τdc)2
|Sd|
1 −Re χ(d)
,
using symmetry |S−d| = |Sd| and BC(c, τ−dc) = BC(c, τdc) to take real parts. Evaluating (4) on
the character χ yields (7), and part (c) gives exact equality when |Sd| ≤1 for all d ̸= 0.
Example 2.3 (Lazy Cycle Walk Wm on Zm: Exactness and Factor-m Improvement). Let Γ = Zm
(m ≥4) and c = 1
2(δ0 + δ1), defining the lazy cycle walk channel (Wm)ij = 1
2(δj,i + δj,i+1 mod m).
Because rows 0 and ⌊m/2⌋have disjoint supports, Dobrushin’s coefficient is trivial (ηTV(Wm) = 1)
and mini̸=k BC = 0. Yet S±1 has cardinality |S±1| = 1 with BC(c, τ±1c) = 1/2, while Sd = ∅for
all d /∈{0, ±1}. By Theorem 2.2(c)–(d), eLVar(u) ≡0, and for every non-trivial Fourier character
χt(x) = e2πitx/m (t ∈{1, . . . , m −1}), the corresponding mode eigenvalue ˜σ2
t (u, Wm) = |ˆc(χt)|2 of
G(u, Wm) and ˜λt( eLBC(u)) of eLBC(u) satisfy
1 −˜σ2
t (u, Wm) = ˜λt
 eLBC(u)
 = 2 · (1/2)2
1
1 −cos(2πt/m)
 = sin2
πt
m

,
matching the exact spectrum identically (with spectral gap λ2( eLBC(u)) = sin2(π/m) at t ∈
{1, m −1}), whereas unnormalized LBC(u) yields
1
m sin2(πt/m)—a strict factor-m improvement.
6


3
Binary-Input Harmonic-Risk Duality and Saturation Rigidity
We now specialize to an arbitrary binary-input discrete channel K =
p
q
 (p, q ∈∆n) with
joint support S := {j ∈[n] : pjqj > 0}. Under input prior Bern(y) (y ∈(0, 1)), the output
marginal is ry := (1 −y)p + yq, and the Bayesian posterior probability of X = 1 given Y = j is
Π(j) := yqj/ry(j) for j ∈supp(ry).
For m = 2, the unique unit vector v ⊥
p
(1 −y, y) corresponds to f1 =
p
y/(1 −y), f2 =
−
p
(1 −y)/y, so q1q2(f1 −f2)2 = 1. Substituting into I2 −G(y, K) = LW (y) from the proof of
Theorem 2.2(a) yields the exact harmonic overlap risk
Hp,q(y) := 1 −ηχ2(y; p, q) = W12(y) =
X
j∈S
pjqj
(1 −y)pj + yqj
,
y ∈(0, 1).
(9)
Notice that Hp,q(y) extends continuously to [0, 1] with boundary limits Hp,q(0+) = P
j∈S qj =
Q(supp(p)) and Hp,q(1−) = P
j∈S pj = P(supp(q)), where P(A) := P
j∈A pj and Q(A) := P
j∈A qj.
Define the support-restricted Pearson discrepancies
∆0(p, q) :=
X
j∈S
qj
 
qj
pj
−1
!
,
∆1(p, q) :=
X
j∈S
pj
 
pj
qj
−1
!
.
(10)
Theorem 3.1 (Harmonic-Risk Calculus, Four-Regime Trichotomy, and Exact Saturation Rigidity).
Let K =
p
q
 (p, q ∈∆n) be any binary-input channel with joint support S.
(a) Exact Posterior-Covariance Calculus and Strict Convexity. On (0, 1), Hp,q ∈
C∞(0, 1) satisfies
Hp,q(y) = Ery[Π(1 −Π)]
y(1 −y)
,
(11)
H′
p,q(y) =
X
j∈S
pjqj(pj −qj)
ry(j)2
= −Covry
Π, Π(1 −Π)

y2(1 −y)2
,
(12)
H′′
p,q(y) = 2
X
j∈S
pjqj(qj −pj)2
ry(j)3
=
2
y3(1 −y)3 Ery
h
Π(1 −Π)(Π −y)2i
≥0.
(13)
Consequently, Hp,q is convex on [0, 1], and strictly convex unless pj = qj for all j ∈S.
Moreover, for every y ∈(0, 1), the exact Bhattacharyya slack equals the posterior-volatility
variance:
1 −BC(p, q)2 −ηχ2(y; p, q) = Varry
 p
p(Y )q(Y )
ry(Y )
!
= Varry
p
Π(1 −Π)

y(1 −y)
≥0.
(14)
(b) Exact Minimizer Phase Classification.
Assume S ̸= ∅(otherwise Hp,q ≡0 and
ηχ2(p, q) = 1). Then H′
p,q(0+) = −∆0(p, q) and H′
p,q(1−) = +∆1(p, q), and (p, q) falls into
exactly one of four mutually exclusive regimes:
• Flat Generalized-BEC Regime (pj = qj ∀j ∈S, equivalently ∆0 = ∆1 = 0): Hp,q(y) ≡
P(S) = Q(S) is constant on [0, 1] and ηχ2(p, q) = 1 −P(S) = TV(p, q).
• Phase I (Left-Boundary Z-Regime: ∆0 ≤0 < ∆1): Hp,q is strictly increasing on [0, 1],
uniquely minimized at y∗= 0+, and ηχ2(p, q) = 1 −Q(supp(p)) = Q(supp(p)c).
• Phase II (Right-Boundary Reverse-Z Regime: ∆1 ≤0 < ∆0): Hp,q is strictly decreasing
on [0, 1], uniquely minimized at y∗= 1−, and ηχ2(p, q) = 1 −P(supp(q)) = P(supp(q)c).
• Phase III (Strict Interior Harmonic Regime: ∆0 > 0 and ∆1 > 0): Hp,q attains a unique
strict interior minimum at y∗∈(0, 1) solving Covry∗(Π, Π(1 −Π)) = 0. In particular,
every full-support pair (supp(p) = supp(q), p ̸= q) lies in Phase III.
7


(c) Exact Three-Class Global Bhattacharyya Saturation Rigidity. The upper bound
ηχ2(p, q) ≤1 −BC(p, q)2 holds with equality if and only if (p, q) belongs to one of three
canonical classes:
(i) Trivial or disjoint: p = q (ηχ2 = 0) or S = ∅(ηχ2 = 1).
(ii) Generalized Z-channel (boundary saturation): S ̸= ∅and either supp(p) ⊆supp(q) with
qj = cpj for all j ∈supp(p) (c ∈(0, 1), Phase I), or supp(q) ⊆supp(p) with pj = cqj
for all j ∈supp(q) (c ∈(0, 1), Phase II); in both cases ηχ2(p, q) = 1 −c = 1 −BC(p, q)2.
(iii) Full-support two-ratio channel (interior saturation): supp(p) = supp(q) and the likelihood-
ratio spectrum {pj/qj : j ∈S} takes exactly two distinct values {r1, r2} (so merging
outputs with equal likelihood ratio identifies K with a 2 × 2 binary asymmetric chan-
nel BAC(a, b)), with unique optimal prior y∗= √r1r2/(1 + √r1r2) and ηχ2(p, q) =
(
p
a(1 −b) −
p
b(1 −a))2 = 1 −BC(p, q)2.
Proof. (a) For every j ∈supp(ry), Π(j) = yqj/ry(j) and 1 −Π(j) = (1 −y)pj/ry(j), so
ry(j)Π(j)(1 −Π(j)) = y(1 −y)pjqj/ry(j) (which vanishes automatically outside S), giving
(11). Differentiating (9) termwise yields the first equalities in (12) and (13). Moreover,
y −Π(j) = y
1 −Π(j)
 −(1 −y)Π(j) = y(1 −y) pj −qj
ry(j) ,
so pjqj(pj−qj)
ry(j)2
=
1
y2(1−y)2 ry(j)Π(j)(1 −Π(j))(y −Π(j)). Summing over j ∈supp(ry) and using
Ery[Π] = y gives Ery[Π(1 −Π)(y −Π)] = −Covry(Π, Π(1 −Π)), proving (12). Similarly,
pjqj(qj −pj)2
ry(j)3
=
1
y3(1 −y)3 ry(j) Π(j)(1 −Π(j)) (Π(j) −y)2,
proving (13).
Clearly H′′
p,q(y) = 0 iff pj = qj for all j ∈S.
Finally, setting Z(Y ) :=
p
p(Y )q(Y )/ry(Y ) =
p
Π(Y )(1 −Π(Y ))/
p
y(1 −y) under Y ∼ry, we have Ery[Z] = P
j
√pjqj =
BC(p, q) and Ery[Z2] = P
j∈S pjqj/ry(j) = Hp,q(y), so Hp,q(y) −BC(p, q)2 = Varry(Z), proving
(14).
(b) Letting y →0+ and y →1−in the finite sum (12) gives H′
p,q(0+) = P
j∈S qj(1 −qj/pj) =
−∆0(p, q) and H′
p,q(1−) = P
j∈S pj(pj/qj −1) = ∆1(p, q). Since H′′
p,q ≥0, H′
p,q is non-decreasing
on [0, 1], so −∆0 ≤∆1 always holds, with equality −∆0 = ∆1 iff H′′
p,q ≡0, i.e., pj = qj for
all j ∈S (in which case ∆0 = ∆1 = 0 and Hp,q ≡P(S) = 1 −TV(p, q)). Otherwise Hp,q is
strictly convex and −∆0 < ∆1, partitioning cleanly into: 0 ≤−∆0 < ∆1 (Phase I, H′ > 0
on (0, 1), minimum at 0+), −∆0 < ∆1 ≤0 (Phase II, H′ < 0 on (0, 1), minimum at 1−), and
−∆0 < 0 < ∆1 (Phase III, unique interior root of H′(y∗) = 0). When supp(p) = supp(q) and
p ̸= q, ∆0 = χ2(q ∥p) > 0 and ∆1 = χ2(p ∥q) > 0, placing (p, q) automatically in Phase III.
(c) Recall ηχ2(p, q) = 1 −miny∈[0,1] Hp,q(y). Assume p ̸= q and S ̸= ∅. We analyze each
regime from part (b):
• Flat BEC regime: pj = qj on S and p ̸= q imply 0 < P(S) < 1 and BC(p, q) = P(S), so
Hp,q ≡P(S) > P(S)2 = BC(p, q)2; saturation never occurs.
• Phase I (∆0 ≤0 < ∆1): Here min Hp,q = Hp,q(0+) = Q(S). By Cauchy–Schwarz on S,
BC(p, q)2 =

X
j∈S
√pjqj


2
≤P(S) Q(S) ≤Q(S) = Hp,q(0+),
with equality iff P(S) = 1 (so supp(p) ⊆supp(q)) and there exists c > 0 such that qj = cpj
for all j ∈S. Summing over j ∈S forces c = Q(S) ∈(0, 1) (since p ̸= q). Conversely, any
such generalized Z-channel has ∆0 = c(c −1) < 0 < c−1 −1 = ∆1, hence lies in Phase I with
ηχ2 = 1 −c = 1 −BC2. Phase II is identical by exchanging p and q.
8


• Phase III (∆0, ∆1 > 0): Here the minimum is achieved at a unique interior y∗∈(0, 1). By
(14), Hp,q(y∗) = BC(p, q)2 iff Z(j) = √pjqj/ry∗(j) is constant across all j ∈supp(ry∗) =
supp(p) ∪supp(q). Since Z(j) > 0 on S ̸= ∅and Z(j) = 0 outside S, constancy forces
supp(p) = supp(q) = S and the existence of κ > 0 such that for every j ∈S,
√pjqj
(1 −y∗)pj + y∗qj
= κ
⇐⇒
(1 −y∗)
s
pj
qj
+ y∗
s
qj
pj
= 1
κ.
Setting Λj :=
q
pj/qj > 0, this is the quadratic equation (1 −y∗)Λ2
j −κ−1Λj + y∗= 0, which
has at most two positive roots Λ+, Λ−satisfying Λ+Λ−= y∗/(1 −y∗). Since p ̸= q, the
likelihood ratio rj := pj/qj = Λ2
j must take exactly two distinct values {r1, r2} on S (one > 1,
one < 1), and y∗/(1 −y∗) = √r1r2 ⇐⇒y∗= √r1r2/(1 + √r1r2). Merging outputs with
pj/qj = r1 into symbol 1 (total mass a under p, b under q) and outputs with pj/qj = r2 into
symbol 2 yields a BAC(a, b) with identical Hp,q(y) and BC(p, q) =
√
ab +
p
(1 −a)(1 −b),
giving 1 −BC(p, q)2 = (
p
a(1 −b) −
p
b(1 −a))2. Conversely, any full-support two-ratio
channel satisfies this quadratic equation at y∗= √r1r2/(1 + √r1r2) with constant Z(j), so
Varry∗(Z) = 0 and saturation holds.
4
Polytope-Vertex Binary Reduction and the Universal Factor-
of-2 Le Cam Sandwich
We next lift Theorem 3.1 to arbitrary m × n Markov channels K. Recall that the squared
Hellinger distance is H2(p, q) := 1 −BC(p, q) = 1
2
Pn
j=1(√pj −√qj)2 and the symmetric Le Cam
(triangular) discrimination is
LC(p, q) := 1
2
X
j:pj+qj>0
(pj −qj)2
pj + qj
= 1 −
X
j∈S
2pjqj
pj + qj
= 1 −Hp,q

1
2

.
For an m × n channel K, define the pairwise maxima H2
max(K) := maxi<k H2(Ki, Kk),
LCmax(K) := maxi<k LC(Ki, Kk), and BCmin(K) := mini<k BC(Ki, Kk).
Theorem 4.1 (Polytope-Vertex Binary Reduction and Universal Factor-of-2 Le Cam Sandwich).
Let K ∈Rm×n
≥0
(m, n ≥2) be any Markov channel.
(a) Binary-Input Reduction ([4, 7]; self-contained polytope proof). The global χ2-contraction
coefficient reduces identically to binary-input subchannels:
ηχ2(K) =
max
1≤i<k≤m ηχ2(Ki, Kk) = 1 −
min
1≤i<k≤m
inf
y∈(0,1) HKi,Kk(y).
(15)
(b) Universal Two-Sided Sandwich. Every Markov channel K satisfies
H2
max(K) ≤LCmax(K) ≤ηχ2(K) ≤min
n
ηTV(K), 1 −BCmin(K)2o
≤2H2
max(K).
(16)
In particular, whenever ηχ2(K) > 0,
1 ≤
ηχ2(K)
LCmax(K) ≤1 −BCmin(K)2
LCmax(K)
≤2.
(17)
(c) Universal Sharpness and Complementary Extremals.
9


(i) Exact lower bound for involution-symmetric channels:
If (p, q) is involution-
symmetric—meaning there exists an involution π of [n] (π2 = id) such that qj = pπ(j)
(and hence simultaneously pj = qπ(j)) for all j ∈[n], which covers every binary
memoryless symmetric (BMS) channel—then Hp,q(1 −y) = Hp,q(y), y∗= 1/2, and
ηχ2(p, q) = LC(p, q) identically. (Without π2 = id, cyclic permutations on n ≥3 outputs
can fail this symmetry.) Moreover, ηχ2(p, q)/LC(p, q) →1 both in the interior high-noise
limit (p ̸= q with fixed support supp(q) = supp(p) and maxj∈supp(p) |qj/pj −1| →0, in
sharp contrast to singular support perturbations such as Zϵ below) and in the disjoint
limit BC(p, q) →0.
(ii) Sharpness of the constant 2: For the Z-channel family Zϵ =
 1
0
1−ϵ
ϵ
 (ϵ ∈(0, 1)),
ηχ2(Zϵ) = ϵ while LC(Zϵ) = ϵ/(2 −ϵ), so ηχ2(Zϵ)/LC(Zϵ) = 2 −ϵ →2 as ϵ →0+.
(iii) Incomparability of the Dobrushin and Bhattacharyya ceilings: On BSC(1
2 −ε), (1 −
BC2)/ηTV = 2ε →0 (quadratic improvement), whereas on BEC(1−δ), ηTV/(1−BC2) =
1/(2 −δ) →1/2.
Proof. (a) Obviously ηχ2(K) ≥maxi<k ηχ2(Ki, Kk) by restricting priors to two-point supports.
For the reverse inequality, fix any q ∈∆m and any output function g ∈Rn with VarqK(g) > 0.
By the dual variational characterization ηχ2(q, K) = supVarqK(g)>0 Varq(Kg)/ VarqK(g), shift
g 7→g −EqK[g]1 so that Eq[Kg] = EqK[g] = 0. Set hi := (Kg)i and si := (Kg2)i ≥h2
i ≥0
(by Jensen’s inequality), and let λ := (P
i qih2
i )/(P
i qisi) ∈[0, 1] (assuming λ > 0, otherwise
trivial). Then q lies in the compact convex polytope Ph := {w ∈∆m : Pm
i=1 wihi = 0} and
satisfies Pm
i=1 qi(h2
i −λsi) = 0. Writing q = P
α tαw(α) as a convex combination of extreme points
(vertices) of Ph, every vertex of the intersection of the simplex ∆m with a single hyperplane has
| supp(w(α))| ≤2: either a single-coordinate vertex ei with hi = 0 (where h2
i −λsi = −λsi ≤0) or
a two-point vertex w = (1 −y)ei + yek with hi > 0 > hk and y = hi/(hi −hk) ∈(0, 1). Because
P
α tα
P
r w(α)
r
(h2
r −λsr) = 0 and P
i qih2
i > 0, at least one two-point vertex w∗= (1−y)ei +yek ∈
Ph satisfies P
r w∗
r(h2
r −λsr) ≥0. Since (1 −y)si + ysk ≥(1 −y)h2
i + yh2
k > 0, we obtain
ηχ2(Ki, Kk) ≥ηχ2(w∗, K) ≥Varw∗(Kg)
Varw∗K(g) = (1 −y)h2
i + yh2
k
(1 −y)si + ysk
≥λ.
Taking the supremum over g and q establishes (15).
(b) For any pair (p, q) of distributions on [n]:
• Comparing term-by-term for pj + qj > 0, (√pj + √qj)2 = pj + qj + 2√pjqj ≥pj + qj, so
LC(p, q) = 1
2
X
j
(√pj −√qj)2(√pj + √qj)2
pj + qj
≥1
2
X
j
(√pj −√qj)2 = H2(p, q).
• By (9), ηχ2(p, q) = 1 −infy∈(0,1) Hp,q(y) ≥1 −Hp,q(1/2) = LC(p, q).
• For every y ∈(0, 1) and j ∈S, (1 −y)pj + yqj ≤max(pj, qj), so Hp,q(y) ≥P
j min(pj, qj) =
1 −TV(p, q), giving ηχ2(p, q) ≤TV(p, q); simultaneously Theorem 3.1(a) gives ηχ2(p, q) ≤
1 −BC(p, q)2.
• Finally, 1 −BC(p, q)2 = (1 + BC(p, q))(1 −BC(p, q)) ≤2H2(p, q).
Taking max1≤i<k≤m across all inequalities and invoking (15) yields (16) and (17).
(c) For (i), if π is an involution (π2 = id) with qj = pπ(j) and pj = qπ(j) for all j, then
re-indexing the sum (9) via j 7→π(j) swaps pj and qj simultaneously and yields Hp,q(1 −y) =
Hp,q(y); by convexity, Hp,q(1/2) ≤1
2(Hp,q(y) + Hp,q(1 −y)) = Hp,q(y) for all y ∈(0, 1), so
y∗= 1/2 and ηχ2(p, q) = LC(p, q). For the interior high-noise limit, write qj = pj(1 + δj) on
the common support S = supp(p) = supp(q) with P
j∈S pjδj = 0 and ε := maxj∈S |δj| →0+:
10


then LC(p, q) =
1
4
P
j∈S pjδ2
j (1 + O(ε)) and 1 −BC(p, q)2 =
1
4
P
j∈S pjδ2
j (1 + O(ε)), forcing
1 ≤ηχ2/LC ≤(1 −BC2)/LC →1; as BC →0, H2 →1 and 1 −BC2 →1, again forcing
ηχ2/LC →1. Parts (ii) and (iii) follow immediately by direct substitution into Hp,q, LC, TV,
and BC.
5
Tensor-Power Chernoff Amplification and Parity-Resolved sech-
Lattice Laws
Consider the d-fold product channel K⊗d ∈Rmd×nd
≥0
acting independently on d parallel uses of K.
For any two distributions p, q ∈∆n, define the Chernoff function ψp,q(t) := P
j∈S pt
jq1−t
j
(t ∈[0, 1],
extended by ψp,q(0) = Q(S) and ψp,q(1) = P(S)) and the Chernoff information [3]
C(p, q) := −log inf
t∈[0,1] ψp,q(t) ∈[0, ∞],
Cmax(K) :=
max
1≤i<k≤m C(Ki, Kk).
Whenever Sik ̸= ∅for all i, k ∈[m], define the finite channel log-likelihood spread
Vmax(K) :=
max
1≤i<k≤m max
j∈Sik
 
log Kij
Kkj
!2
< ∞.
Theorem 5.1 (Product-Prior Invariance, Exact Chernoff Tensorization Exponent, and Parity
sech-Lattice Law). Let K ∈Rm×n
≥0
be a discrete Markov channel.
(a) Product-Prior Dimension-Free Invariance. For every full-support prior q ∈∆+
m and
every d ≥1, ηχ2(q⊗d, K⊗d) = ηχ2(q, K).
(b) Uniform Finite-d Chebyshev-Tilted Sandwich and Exact Chernoff Rate. Assume
Sik ̸= ∅for all i, k ∈[m] (otherwise ηχ2(K) = ηχ2(K⊗d) = 1 for all d ≥1). Then for every
integer d ≥1,
1
2 exp

−d Cmax(K) −
q
2d Vmax(K)

≤1 −ηTV(K⊗d)
≤1 −ηχ2(K⊗d) ≤exp
−d Cmax(K)
.
(18)
Consequently, the global χ2- and TV-contraction deficits share the exact asymptotic Chernoff
exponent:
lim
d→∞−1
d log
1 −ηχ2(K⊗d)
 =
lim
d→∞−1
d log
1 −ηTV(K⊗d)
 = Cmax(K).
(19)
(c) Exact Parity-Resolved sech-Lattice Law for BSC(p)⊗d. For the binary symmetric
channel BSC(p) (p ∈(0, 1/2)) with Chernoff information C(p) := −log(2
p
p(1 −p)) and
log-odds α := log((1 −p)/p) > 0,
1 −ηχ2
BSC(p)⊗d = 2−d e−dC(p)
d
X
k=0
 
d
k
!
sech

k −d
2

α

,
(20)
and as d →∞along even or odd d separately,
lim
d→∞
d≡ρ
(mod 2)
s
πd
2 edC(p) 1 −ηχ2(BSC(p)⊗d)
 = Sρ(α)
(ρ ∈{0, 1}),
(21)
where S0(α) := P
m∈Z sech(mα) =
π
α
P
n∈Z sech(π2n/α) and S1(α) := P
m∈Z sech((m +
1
2)α) = π
α
P
n∈Z(−1)n sech(π2n/α) satisfy S1(α) < π
α < S0(α) strictly for every α > 0.
11


Proof. (a) Because G(q⊗d, K⊗d) = G(q, K)⊗d has eigenvalues {Qd
r=1 σ2
jr : j1, . . . , jd ∈[m]} with
σ2
1 = 1 ≥σ2
2 ≥· · · ≥σ2
m, the second-largest eigenvalue of the tensor product is 1d−1 · σ2
2 =
ηχ2(q, K).
(b) Upper bound: Choose (i∗, k∗) attaining C(Ki∗, Kk∗) = Cmax(K) and let p := Ki∗, q := Kk∗.
For any t ∈(0, 1) and any output tuple j ∈Sd, weighted AM–GM gives (1−t)pj +tqj ≥p1−t
j
qt
j, so
1−ηχ2(K⊗d) ≤1−ηχ2(p⊗d, q⊗d) ≤Hp⊗d,q⊗d(t) =
X
j∈Sd
pjqj
(1 −t)pj + tqj
≤
X
j∈Sd
pt
jq1−t
j
= ψp,q(t)d.
Taking the infimum over t ∈(0, 1) (and noting ψp,q is continuous on [0, 1]) gives 1 −ηχ2(K⊗d) ≤
e−dCmax(K).
Lower bound:
By Theorem 4.1(b), 1 −ηχ2(K⊗d) ≥1 −ηTV(K⊗d) = mini,k∈[m]d(1 −
TV(Ki, Kk)). Fix any input pair (i, k) ∈[m]d × [m]d, set P := Ki = Nd
r=1 Kir, Q := Kk =
Nd
r=1 Kkr, and Si,k := Qd
r=1 Sir,kr ̸= ∅. Let ψ(t) := Qd
r=1 ψKir,Kkr (t) attain its minimum on [0, 1]
at t∗∈[0, 1]. Crucially,
ψ(t∗) =
d
Y
r=1
ψKir,Kkr (t∗) ≥
d
Y
r=1
inf
s∈[0,1] ψKir,Kkr (s) =
d
Y
r=1
e−C(Kir,Kkr) ≥e−d Cmax(K).
Define the tilted product probability measure R(j) := P(j)t∗Q(j)1−t∗/ψ(t∗) on Si,k, and let
L := Pd
r=1 Lr with independent summands Lr := log(Kir,Yr/Kkr,Yr) under Y ∼R. Since each
|Lr| ≤
p
Vmax(K) almost surely, VarR(L) = Pd
r=1 VarRr(Lr) ≤d Vmax(K). Setting µ := ER[L] =
ψ′(t∗)/ψ(t∗) and τ :=
p
2dVmax(K), we observe that if Vmax(K) = 0 then L ≡µ = 0 R-almost
surely so R(|L −µ| ≤τ) = 1 ≥1/2 trivially, while if Vmax(K) > 0 then Chebyshev’s inequality
ensures R(|L −µ| ≤τ) ≥1/2.
• If t∗∈(0, 1), then µ = 0.
On the event E := {|L| ≤τ}, we have min(P(j), Q(j)) =
P(j)t∗Q(j)1−t∗min(e(1−t∗)L, e−t∗L) ≥ψ(t∗)R(j)e−τ.
• If t∗= 0, then ψ′(0+) ≥0, so µ ≥0. On E := {L ≥µ −τ} (which has R(E) ≥1/2), L ≥−τ,
so P(j) = Q(j)eL ≥Q(j)e−τ and hence min(P(j), Q(j)) ≥Q(j)e−τ = ψ(0)R(j)e−τ.
• If t∗= 1, then ψ′(1−) ≤0, so µ ≤0; symmetrically on E := {L ≤µ + τ}, min(P(j), Q(j)) ≥
ψ(1)R(j)e−τ.
In all three cases, summing over j ∈E yields
1 −TV(Ki, Kk) =
X
j∈Si,k
min(P(j), Q(j)) ≥ψ(t∗) e−τ R(E) ≥1
2 e−d Cmax(K)−√
2dVmax(K).
Since this lower bound is uniform over all (i, k) ∈[m]d × [m]d, taking the minimum yields (18),
and taking −1
d log(·) as d →∞gives (19).
(c) For BSC(p)⊗d, by binary reduction (15), any pair (i, k) ∈{0, 1}d differing in h ≤d
coordinates gives a subchannel isomorphic to BSC(p)⊗h whose ηχ2 is non-decreasing in h (since
appending independent noisy coordinates can only increase distinguishability by data processing),
so the maximum is attained at Hamming distance h = d, i.e., P = (1 −p, p)⊗d and Q =
(p, 1 −p)⊗d. Because (P, Q) is involution-symmetric (under bit-flip), Theorem 4.1(c)(i) gives
1 −ηχ2(BSC(p)⊗d) = HP,Q(1/2). Grouping outputs by Hamming weight k ∈{0, . . . , d}:
HP,Q

1
2

=
d
X
k=0
 
d
k
!
2(p(1 −p))d
pk(1 −p)d−k + pd−k(1 −p)k
= 2−d2
q
p(1 −p)
d
d
X
k=0
 
d
k
!
2
e(k−d/2)α + e−(k−d/2)α ,
12


which is (20). Setting m := k −d/2 ∈Z + ρ/2 (for d ≡ρ (mod 2)), Stirling’s formula gives
p
πd/2 2−dd
d/2+m
 →1 pointwise for every fixed m while remaining uniformly bounded above by a
constant C0 (specifically 2−dd
⌊d/2⌋
 ≤
p
2/(πd)·
p
π/2 for all d ≥1). Since P
m∈Z+ρ/2 sech(mα) <
∞, the dominated convergence theorem yields (21). Finally, the Fourier transform of x 7→sech(αx)
is
R ∞
−∞sech(αx)e−2πiξx dx = π
α sech(π2ξ/α); Poisson summation on Z and Z + 1
2 gives the dual
series S0(α) =
π
α
P
n∈Z sech(π2n/α) >
π
α and S1(α) =
π
α
P
n∈Z(−1)n sech(π2n/α) <
π
α (an
alternating strictly decreasing series in |n|).
6
Computational Verification and Benchmark Tables
All four theorems were verified programmatically using scripts/verify_all.py and the auto-
mated test suite tests/test_sdpi_bhattacharyya.py (4/4 test modules passing). Key numeri-
cal benchmarks are summarized below and visualized in Figures 1 and 2.
• Theorem 2.2 (480 random channels across m ∈{2, 3, 4, 6}, n ∈{2, 3, 5, 7}): Exact
splitting error ∥(Im −G) −( eLBC + eLVar)∥∞≤4.72 × 10−16; zero Weyl spectral violations (≤
1.33 × 10−15); zero trace-bound violations (0.0). On the lazy cycle W20, ∥eLVar(u)∥∞= 0.0 and
λ2( eLBC(u)) = 0.02447174 = sin2(π/20) identically (a 20.0× improvement over unnormalized
LBC(u) = 0.00122359). On Z12 with asymmetric four-point support c = (0.4, 0.3, 0.2, 0.1) on
{0, 1, 2, 5}, the Fourier–Bhattacharyya inequality (7) holds across all 11 non-trivial characters
with minimum strict margin 1.38 × 10−3.
• Theorem 3.1 (200 random binary channels + 7 canonical phase/saturation bench-
marks): Posterior-covariance identities (11)–(14) matched direct formulas to max errors
7.77×10−16 (H), 8.88×10−16 (H′), 2.13×10−14 (H′′), and 3.87×10−15 (variance slack). Table 1
tests the following explicit distributions: BEC(0.4) (p = (0.6, 0.4, 0), q = (0, 0.4, 0.6)), Z0.3 (p =
(1, 0), q = (0.7, 0.3)), Gen-Z (p = (0.6, 0.4, 0), q = (0.42, 0.28, 0.30)), non-proportional Rev-Z
(p = (0.5, 0.2, 0.3), q = (0.75, 0.25, 0)), BAC(0.85, 0.25) (p = (0.85, 0.15), q = (0.25, 0.75)),
Two-Ratio (p = (0.45, 0.40, 0.10, 0.05), q = (0.15, 2
15, 43
90, 43
180) with exact likelihood ratios 3 and
9
43), and Three-Ratio (p = (0.60, 0.30, 0.10), q = (0.15, 0.35, 0.50)), confirming exact saturation
on the three canonical classes and strict slack on the remaining three.
• Theorem 4.1 (150 random multi-input channels + canonical benchmarks): Zero
violations of the sandwich (16) (0.0) and zero instances of multi-input priors exceeding
binary reduction (0.0).
On Zϵ at ϵ = 10−4, ηχ2/LC = 1.99990000 = 2 −ϵ.
Table 2
compares all local and global contraction functionals across six canonical channels, where
SC4(0.30) := 0.70 I4+0.10(J4−I4) denotes the 4-ary symmetric channel with total off-diagonal
error probability 0.30.
• Theorem 5.1 (Tensor powers and parity sech-lattice law): On the asymmetric 3 × 3
channel Kasym with rows (0.65, 0.25, 0.10), (0.20, 0.55, 0.25), (0.10, 0.30, 0.60) (Cmax = 0.256543,
achieved by rows 1 and 3), product-prior invariance at q = (0.2, 0.5, 0.3) held to 1.11 × 10−16
(d = 2) and 2.78 × 10−16 (d = 3), and the finite-d Chebyshev sandwich (18) held strictly for
all d = 1, . . . , 7. For BSC(0.10)⊗d at d = 500 (even) and d = 501 (odd), the scaled deficits
1.491056 and 1.362758 matched the exact parity limits S0(α) = 1.494572 and S1(α) = 1.366463
within 0.24% and 0.27%, respectively (Figure 2(b)).
7
Discussion and Open Directions
We have established a unified geometric and spectral theory of Pearson χ2 strong data-processing
inequalities linking local multi-input contraction spectra, binary harmonic-risk calculus, closed-
13


Table 1: Verification of the four-regime phase classification and three-class Bhattacharyya
saturation rigidity (Theorem 3.1).
Channel (p, q)
Regime
y∗
ηχ2(p, q)
1 −BC2
Slack
∆0, ∆1
BEC(0.4)
Flat BEC
any (0.5)
0.600000
0.840000
2.40 × 10−1
0.00, 0.00
Z0.3
Phase I (Left Z)
0+
0.300000
0.300000
0 (< 10−15)
−0.21, +0.43
Gen-Z (3 outputs)
Phase I (Left Z)
0+
0.300000
0.300000
0 (< 10−15)
−0.21, +0.43
Non-prop. Rev-Z
Phase II (Right Z)
1−
0.300000
0.301139
1.14 × 10−3
+0.44, −0.21
BAC(0.85, 0.25)
Phase III (Interior)
0.451941
0.365767
0.365767
0 (< 10−15)
+2.82, +1.92
Two-Ratio (4 outputs)
Phase III (Interior)
0.442091
0.329862
0.329862
0 (0.0)
+2.52, +1.58
Three-Ratio (3 outputs)
Phase III (Interior)
0.487626
0.270356
0.281500
1.11 × 10−2
+1.95, +1.68
Table 2: Comparison of uniform-prior spectral bounds (Theorem 2.2) and global contraction
bounds (Theorem 4.1) across canonical channels.
Channel K
ηχ2(u, K)
1 −λ2( eLBC(u))
LCmax(K)
ηχ2(K)
1 −BC2
min
ηTV(K)
BSC(0.45)
0.010000
0.010000
0.010000
0.010000
0.010000
0.100000
BSC(0.20)
0.360000
0.360000
0.360000
0.360000
0.360000
0.600000
BEC(0.80)
0.200000
0.200000
0.200000
0.200000
0.360000
0.200000
Z(0.05)
0.025641
0.025641
0.025641
0.050000
0.050000
0.050000
SC4(0.30)
0.360000
0.468340
0.450000
0.450000
0.468340
0.600000
W8 (lazy cycle)
0.853553
0.853553
1.000000
1.000000
1.000000
1.000000
5.0
7.5
10.0
12.5
15.0
17.5
20.0
22.5
25.0
Cycle size m
10−3
10−2
10−1
Spectral contraction gap 1 −ηχ2(u, Wm)
Factor-m gain (24 ×  at m = 24)
(a) Single-Overlap Rigidity on Lazy Cycle Wm (ηTV = 1)
Exact 1 −ηχ2(u, Wm) = sin2 (π/m)
Support-normalized λ2(
̃
BC(u)) (exact)
Unnormalized λ2(BC(u)) = 1
msin2 (π/m)
0.0
0.2
0.4
0.6
0.8
1.0
Prior probability y = ℙ(X = 1)
0.4
0.5
0.6
0.7
0.8
0.9
1.0
Harmonic overlap risk Hp, q(y) = 1 −ηχ2(y; p, q)
BC2 (strict gap)
(b) Harmonic-Risk Convexity & Three-Phase Trichotomy
Flat BEC(0.4)
Phase I: Z(0.30)
Phase III: BAC(0.85, 0.25)
Phase III: 3-Ratio Strict
Figure 1: (a) Spectral contraction gap 1 −ηχ2(u, Wm) = sin2(π/m) on the lazy cycle walk Wm
(ηTV = 1): support-normalized eLBC(u) is exact for every m (zero volatility), whereas unnormalized
LBC(u) loses a factor of m. (b) Harmonic overlap risk Hp,q(y) illustrating the flat BEC regime,
left-boundary Z-regime (Phase I), interior two-ratio saturation (BAC), and strict Bhattacharyya
slack on a 3-ratio channel.
14


0.0
0.2
0.4
0.6
0.8
1.0
Symmetric Le Cam divergence LC(p, q)
0.0
0.2
0.4
0.6
0.8
1.0
Exact χ2-contraction ηχ2(p, q)
(a) Universal Factor-of-2 Le Cam Sandwich
Universal region LC ≤ηχ2 ≤min {1, 2LC}
Lower boundary ηχ2 = LC (all BMS)
Z-channel envelope η =
2LC
1 + LC (slope 2 at 0)
300 random sparse channels
0
20
40
60
80
100
120
Tensor power d
1.15
1.20
1.25
1.30
1.35
1.40
1.45
1.50
√πd/2 edC(p)(1 −ηχ2(BSC(p)⊗d))
(b) Exact Parity-Resolved sech-Lattice Law (p = 0.10)
Even d: scaled 1 −ηχ2(BSC(0.1)⊗d)
Odd d: scaled 1 −ηχ2(BSC(0.1)⊗d)
S0(α) = 1.4946
S1(α) = 1.3665
Continuum π/α = 1.4298
Figure 2: (a) Universal factor-of-2 Le Cam sandwich across 300 random sparse channels: every
channel lies between ηχ2 = LC (exact on all involution-symmetric binary channels) and the sharp
Z-channel envelope η = 2LC/(1 + LC) with slope 2 at the origin. (b) Exact parity-resolved
sech-lattice prefactor convergence for BSC(0.10)⊗d: even and odd tensor powers converge to
distinct limits S0(α) = 1.4946 > π/α > S1(α) = 1.3665.
form Le Cam approximations, and tensor-power Chernoff amplification.
Two natural open
directions emerge directly from our framework:
1. Quantum Petz–Bhattacharyya Laplacian splitting. Does the operator splitting Im −
G(q, K) = eLBC(q) + eLVar(q) admit a non-commutative generalization for quantum CPTP
maps Φ using Uhlmann fidelity F(Φ(ρi), Φ(ρk))2 and the Petz recovery channel?
2. Parity-resolved prefactors for asymmetric channels. Theorem 5.1(c) reveals sharp
even/odd sech-lattice oscillations on BSC(p)⊗d; extending the Bahadur–Rao prefactor analysis
to non-lattice and asymmetric channels in Phase III via the tilted harmonic-risk saddle point
remains an appealing problem.
Reproducibility and Open-Source Code
All numerical experiments, tables, figures, and automated verification tests (4/4 pytest mod-
ules) are openly archived under the MIT license at https://github.com/lluiseriksson/
sdpi-bhattacharyya-laplacian.
References
[1] R. Ahlswede and P. Gács, Spreading of sets in product spaces and hypercontraction of the
Markov operator, Ann. Probab. 4 (1976), 925–939.
[2] V. Anantharam, A. Gohari, S. Kamath, and C. Nair, On maximal correlation, hypercon-
tractivity, and the data processing inequality studied by Erkip and Cover, arXiv:1304.6133
(2013).
[3] H. Chernoff, A measure of asymptotic efficiency for tests of a hypothesis based on the sum of
observations, Ann. Math. Statist. 23 (1952), 493–507.
[4] J. E. Cohen, J. H. B. Kemperman, and G. Zbăganu, Comparisons of Stochastic Matrices
with Applications in Information Theory, Statistics, Economics and Population Sciences,
Birkhäuser, Boston, 1998.
15


[5] R. L. Dobrushin, Central limit theorem for nonstationary Markov chains. I, Theory Probab.
Appl. 1 (1956), 65–80.
[6] A. Makur and Y. Polyanskiy, Comparison of channels: Criteria for domination by a symmetric
channel, IEEE Trans. Inform. Theory 64 (2018), 5704–5725.
[7] O. Ordentlich and Y. Polyanskiy, Strong data processing inequality for f-divergences: Reduc-
tion to binary inputs, IEEE Trans. Inform. Theory 68 (2022), 7726–7737.
[8] Y. Polyanskiy and Y. Wu, Strong data-processing inequalities for channels and Bayesian
networks, in Convexity and Concentration, IMA Vol. Math. Appl. 161, Springer, New York,
2017, pp. 211–249.
[9] M. Raginsky, Strong data processing inequalities and Φ-Sobolev inequalities for discrete
channels, IEEE Trans. Inform. Theory 62 (2016), 3355–3389.
16
