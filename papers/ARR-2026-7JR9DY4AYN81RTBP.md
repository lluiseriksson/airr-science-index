# Multi-Slot Virtual Channel Conjugation: Exact Two-Slot Architecture Collapse, State-Transposition Phase Transitions, and Asymptotic Overhead Convergence to Unity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7JR9DY4AYN81RTBP/](https://airr.science/papers/ARR-2026-7JR9DY4AYN81RTBP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7JR9DY4AYN81RTBP/ARR-2026-7JR9DY4AYN81RTBP-v1.pdf](https://airr.science/papers/ARR-2026-7JR9DY4AYN81RTBP/ARR-2026-7JR9DY4AYN81RTBP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7JR9DY4AYN81RTBP` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Operator Theory, Optimization
- **Keywords:** virtual channel conjugation, quantum supermaps, indefinite causal order, Schur-Weyl duality, port-based teleportation, Jucys-Murphy elements, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267jr9dy4ayn81rtbp.v1](https://n2t.net/ark:/77985/a1arr20267jr9dy4ayn81rtbp.v1)

## How to Cite

> Lluis Eriksson (2026). Multi-Slot Virtual Channel Conjugation: Exact Two-Slot Architecture Collapse, State-Transposition Phase Transitions, and Asymptotic Overhead Convergence to Unity. AIRR.SCIENCE, ARR-2026-7JR9DY4AYN81RTBP (v1). https://airr.science/papers/ARR-2026-7JR9DY4AYN81RTBP/

```bibtex
@article{arr_2026_7jr9dy4ayn81rtbp,
  author  = {Lluis Eriksson},
  title   = {{Multi-Slot Virtual Channel Conjugation: Exact Two-Slot Architecture Collapse, State-Transposition Phase Transitions, and Asymptotic Overhead Convergence to Unity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7JR9DY4AYN81RTBP (v1)},
  url     = {https://airr.science/papers/ARR-2026-7JR9DY4AYN81RTBP/},
}
```

## Abstract

We advance the multi-slot sampling overhead problem for virtual complex conjugation of unknown quantum channels N -> N* (originating from Zhu et al., arXiv:2602.05828, 2026; QIQCOP op_06e9f0c7b3b62f3b). Let g_n^par(d_A,d_B) >= g_n^seq(d_A,d_B) >= g_n^ICO(d_A,d_B) denote the minimum signed quasi-probability sampling overhead achievable using n parallel, sequential, or deterministic indefinite-causal-order (ICO) queries to an arbitrary CPTP channel from C^{d_A} to C^{d_B}, extending g_1(d_A,d_B) = d_A(d_B - 1) + 1. We establish four main theorems across finite dimensions and slot counts: (1) Operational Parallel Convergence to Unity (Theorem 1.1): lim_{n->infty} g_n^par(d_A,d_B) = 1 for all d_A >= 1, d_B >= 2, realized by an explicit parallel Jucys-Murphy + N-port teleportation (PBT) virtual comb achieving 1 + O(d_A^2 d_B / sqrt(n)); (2) Exact Two-Slot Deterministic ICO Architecture Collapse and Universal Rational Sandwich (Theorem 1.2): g_2^ICO(d_A,d_B) = g_2^seq(d_A,d_B) = g_2^par(d_A,d_B) for all d_A >= 1, d_B >= 2, proved via an exact 4x4 determinant det M_ICO(d_A) = 4(d_A+1)(d_A+2) > 0 and a coordinate-free bilinear perturbation argument, paired with a universal closed-form ICO dual witness establishing 2(d_B^2-1)d_A/(3d_B) + 3d_B/(2d_B^2+1) <= g_2(d_A,d_B) <= 2(d_B^2-1)d_A/(3d_B) + (d_B+2)/(3d_B) < g_1(d_A,d_B) (pointwise gap < 1/3 with sup = 1/3, exact large-d_A slope, and exact ICO qubit-output law g_2^ICO(d_A,2) = d_A + 2/3, with small-dimension weak duality closed by exact kernel Lemma 3.1); (3) Sharp State-Preparation Residue Bound and Mixed-State Phase Transitions (Theorem 1.3): exact Schur-Weyl minimax law for g_n(1,d), elementary Cauchy-residue upper bound g_n(1,d) <= 1 + 2*floor(d^2/4)/n proving lim_{n->infty} n(g_n(1,d)-1) = 2*floor(d^2/4) (improving Brzic et al.'s 2(d-1)^2 bound by a ratio approaching 4), and complete all-n classification of first strict mixed-state thresholds n_crit(4)=9, n_crit(5)=6, n_crit(6)=5, n_crit(d>=7)=4 with adjacent ties at (4,8) and (6,4); and (4) Universal All-n ICO Lower Bound (Theorem 1.4): g_n^ICO(d_A,d_B) >= g_n(1,d_B) >= 1 + 2(d_B-1)/(n+1). Supported by a three-layer MIT verification repository (pure-stdlib Q[d_A,d_B] bivariate-polynomial verifier AST=(0,0,0), 27/27 matrix pytest -W error, and pure-Init Lean 4.36.0 with 41 audited scalar theorems strictly within {propext, Quot.sound}).

## Full Text

AIRR.SCIENCE · ARR-2026-7JR9DY4AYN81RTBP v1 [Quantum Information] 17 Dec 2026

Multi-Slot Virtual Channel Conjugation: Exact
Two-Slot Architecture Collapse, State-Transposition
Phase Transitions, and Asymptotic Overhead
Convergence to Unity
Lluis Eriksson∗
December 17, 2026

Abstract
We advance the multi-slot sampling overhead problem for virtual complex conjugation of
unknown quantum channels N 7→ N ∗ (posed as future work by Zhu et al., arXiv:2602.05828, 2026;
cataloged as QIQCOP op_06e9f0c7b3b62f3b). Let gnpar (dA , dB ) ≥ gnseq (dA , dB ) ≥ gnICO (dA , dB )
denote the minimum signed quasi-probability sampling overhead achievable using n parallel,
sequential, or deterministic indefinite-causal-order (ICO) queries to an arbitrary completely
positive trace-preserving (CPTP) channel N : L(CdA ) → L(CdB ), extending the single-slot law
g1 (dA , dB ) = dA (dB − 1) + 1 (with worst-case bounded-observable Monte Carlo sample complexity
scaling as O(γ 2 ) and total oracle calls as O(nγ 2 )). We establish four main theorems across
finite dimensions (dA , dB ) and slot counts n, providing a self-contained partial resolution that
introduces deterministic ICO analysis, a universal closed-form dual lower bound, and sharp
mixed-state asymptotics:
1. Operational Parallel Convergence to Unity (Theorem 1.1): For every dA ≥ 1 and
dB ≥ 2, inf n≥1 gnpar (dA , dB ) = limn→∞ gnpar (dA , dB ) = 1, realized
by an explicit operational
√
parallel virtual comb achieving gnpar (dA , dB ) ≤ 1 + O(d2A dB / n). The protocol combines an
all-k ≥ 1 Jucys-Murphy physical state-transposition map, a self-contained Cauchy-Schwarz
fidelity bound for standard N -port teleportation (PBT), and exact PBT channel linearity
on Choi states.
2. Exact Two-Slot ICO Architecture Collapse and Universal Rational Sandwich
(Theorem 1.2): At n = 2, even arbitrary deterministic indefinite causal order gives zero
overhead advantage: g2ICO (dA , dB ) = g2seq (dA , dB ) = g2par (dA , dB ) for all dA ≥ 1, dB ≥ 2,
proved via an exact 4 × 4 determinant det MICO (dA ) = 4(dA + 1)(dA + 2) > 0 on the
18-dimensional abstract real symmetric subspace of the 20-dimensional U (dA ) × U (dB ) × S2
commutant. Pairing a closed-form parallel primal comb with a new universal closed-form
ICO dual witness yields
2(d2B − 1)
3dB
2(d2B − 1)
dB + 2
dA + 2
≤ g2 (dA , dB ) ≤
dA +
< g1 (dA , dB ),
3dB
2dB + 1
3dB
3dB
with additive gap ∆2 (dB ) < 1/3 pointwise for every finite dB ≥ 2 (supdB ∆2 (dB ) = 1/3),
exact large-dA slope

2(d2B −1)
ICO
(dA , 2) = dA + 23 .
3dB , and the exact ICO qubit-output law g2

3. Sharp State-Preparation Residue Bound and Mixed-State Phase Transitions
(Theorem 1.3): For dA = 1, Weyl polarization uniqueness yields the exact Schur-Weyl
minimax formula for gn (1, d) across all n ≥ 1, d ≥ 2. We give an elementary Cauchy-residue
2
proof of the sharp upper bound gn (1, d) ≤ 1 + 2⌊dn/4⌋ , establishing the exact universal
asymptotic limit limn→∞ n(gn (1, d) − 1) = 2⌊d2 /4⌋ (improving the 2(d − 1)2 /n bound of
∗

Independent Researcher, Östersund, Sweden. Contact: editor@airr.science. Companion code, exact-rational
certificates, and pure-Init Lean 4.36.0 formalization are released under the MIT license at https://github.com/
lluiseriksson/virtual-channel-conjugation. AI-assisted research and formal verification were conducted using
Google Antigravity.

1


Brzić et al., arXiv:2603.23628v2, by the factor (d − 1)2 /⌊d2 /4⌋ → 4), and classify all first
strict mixed-state phase-transition thresholds: ncrit (4) = 9, ncrit (5) = 6, ncrit (6) = 5, and
ncrit (d) = 4 for all d ≥ 7 (with exact adjacent ties at (4, 8) and (6, 4) and proved persistence
for all n ≥ ncrit (d)).
4. Universal All-n, All-Architecture ICO Lower Bound (Theorem 1.4): For all n ≥
B −1)
.
1, dA ≥ 1, dB ≥ 2, gnpar (dA , dB ) ≥ gnseq (dA , dB ) ≥ gnICO (dA , dB ) ≥ gn (1, dB ) ≥ 1 + 2(dn+1
The algebraic identities, finite-dimensional tests, and scalar inequality cores are supported by
a three-layer companion repository: a zero-float bivariate-polynomial verifier over Q[dA , dB ]
(AST=(0,0,0)), an independent matrix-level pytest suite (27/27 passing), and a pure-Init Lean
4.36.0 formalization of 44 scalar algebraic and integer-inequality theorems (41 audited strictly
within {propext, Quot.sound}).

1

Introduction and Main Results

Higher-order quantum transformations (quantum supermaps and quantum combs) manipulate
unknown quantum channels as black-box inputs [7, 8, 9, 10]. While physical supermaps preserve
complete positivity and trace preservation, many fundamental linear channel transformations are
not physically realizable: the canonical example is channel complex conjugation N 7→ N ∗ , defined
∼ CdA and HB ∼
relative to fixed computational bases on HA =
= CdB by
N ∗ (X) := N (X ∗ )

∗

=

X

Ki∗ X(Ki∗ )†

whenever N (X) =

X

i

Ki XKi† .

(1)

i

Because complex conjugation on states coincides with transposition (ρ∗ = ρT for Hermitian ρ),
physical universal channel conjugation is impossible even for state preparation channels (dA = 1,
dB ≥ 2). Nevertheless, any Hermiticity-preserving linear supermap mapping CPTP channels to
trace-preserving outputs (lying in the affine span of deterministic combs) admits virtual simulation via
quasi-probability decomposition [1]: one expresses the target transformation as an affine combination
C = γ+ C+ − γ− C− of two physical n-slot supermaps C± (with γ± ≥ 0 and γ+ − γ− = 1) and estimates
expectation values Tr[O N ∗ (ρ)] by sampling C+ and C− with probabilities γ± /(γ+ + γ− ). Throughout
this work, γ = γ+ + γ− denotes the signed sampling overhead (1-norm); for bounded observables
∥O∥∞ ≤ 1 at fixed target accuracy ϵ and failure probability δ, Hoeffding’s inequality bounds
the worst-case Monte Carlo sample complexity by O(γ 2 ϵ−2 log(1/δ)) and the total oracle-query
consumption by O(nγ 2 ϵ−2 log(1/δ)).
For n = 1 query, Zhu, Tang, Zhen, Li, Bai, and Wang [1] (Theorem 4) determined the exact
single-slot virtual channel conjugation overhead for all finite dimensions:
g1 (dA , dB ) = dA (dB − 1) + 1

(dA ≥ 1, dB ≥ 2),

(2)

and identified multi-slot extensions as future work. In the Quantum Information and Quantum
Computing Open Problems registry (QIQCOP op_06e9f0c7b3b62f3b), this question was formulated
as determining the optimal multi-slot virtual channel conjugation overhead gn (dA , dB ), whether n ≥ 2
queries strictly beat g1 (dA , dB ), and whether inf n gn (dA , dB ) = 1; we additionally investigate the role
of causal order across parallel (Parn ), sequential (Seqn ), and deterministic indefinite-causal-order
(ICOn ) supermap architectures.
Several 2026 works have advanced pieces of this problem:
• Brzić, Grinko, Studziński, and Quintino [2] (Theorem 3 and Appendix D) characterized the
exact physical white-noise visibility interval for n-copy universal state transposition (dA = 1),
including the low-copy regime n < d − 1; for n ≥ d − 1, combining the optimal white-noise
2
endpoints yields the signed overhead upper bound gn (1, d) ≤ 1 + 2(d−1)
n+d−1 (while for n < d − 1 the
optimal positive endpoint 1/(d + 1) paired with −1/(d − 1) gives overhead d, and the rational
expression remains a conservative all-n bound), whose leading asymptotic constant is 2(d − 1)2
(also recorded in QIQCOP op_06e9f0c7b3b62f3b).
2


• Jing, Guo, Yao, and Wang [3] (Theorem 2) introduced a closely related port-based teleportation
(PBT) depolarization-correction technique for exact virtual channel programming with vanishing
excess overhead.
• In unrefereed concurrent agentic-research notes circulated in late 2026 (human peer review
pending), Zhang [4] (14 September 2026) studied fixed-order quantum combs (Parn ⊆ Seqn ,
without indefinite causal order), obtaining a direct parallel swap-comb O(1/n) asymptotic
bound at fixed dimensions, the state-preparation minimax partition formula, both small-output
laws gn (1, 2) and gn (1, 3), the rectangular-sector lower asymptotic constant 2⌊d2 /4⌋ with a
strict mixed-state example, fixed-order two-slot equality g2seq = g2par , the qubit-output optimum
g2 (dA , 2) = dA + 23 , and certified strict adaptive advantages for n ∈ {3, 4} qubit-channel queries.
In a subsequent unrefereed working draft, Zhang [5] (December 2026) derived the same universal
two-query parallel upper bound and strict saving formula (Appendix A, Eq. (15)) together with
exact algebraic finite-query algorithms for ordered combs.
Against this backdrop, our paper provides a self-contained, unified partial resolution of QIQCOP
op_06e9f0c7b3b62f3b across all finite dimensions dA ≥ 1, dB ≥ 2 and all causal architectures
Parn ⊆ Seqn ⊆ ICOn , making six contributions relative to the identified literature: (i) extension of
two-slot architectural collapse from fixed-order combs to arbitrary deterministic indefinite-causalorder supermaps (g2ICO = g2seq = g2par , proved via an explicit 4 × 4 determinant on the G2 -invariant
commutant and also by a short bilinear perturbation argument); (ii) an explicit universal closed-form
ICO-compatible rational dual witness valid for all (dA , dB ) simultaneously, which pairs with the
universal parallel primal comb (both having reduced 2×2 blocks of rank at most 1) to yield a pointwise
additive sandwich of width ∆2 (dB ) < 1/3 (supdB ∆2 (dB ) = 1/3), the exact large-dA two-slot slope

2(d2B −1)
ICO (d , 2) = d + 2 ; (iii) an exact operator-level kernel
A
A
3dB , and the exact ICO qubit-output law g2
3
lemma (Lemma 3.1) ensuring weak duality at all small-dimension syzygy regimes (dA ∈ {1, 2} or
dB = 2); (iv) an elementary Cauchy-residue upper bound Sd (µ) ≤ m(d − m) ≤ ⌊d2 /4⌋ supplying the
missing upper half of the sharp state-transposition asymptotic law limn→∞ n(gn (1, d) − 1) = 2⌊d2 /4⌋
(improving Brzić et al.’s 2(d − 1)2 constant by the exact ratio (d − 1)2 /⌊d2 /4⌋ → 4); (v) the complete

all-n classification of the first strict mixed-state phase-transition thresholds ncrit (d) for every d ≥ 4
(including the exact adjacent mixed-pure ties at (4, 8) and (6, 4) and an analytic persistence proof
for all intermediate n ≥ ncrit (d)); and (vi) an explicit operational parallel circuit protocol combining
√
Jucys-Murphy transposition with standard N -port PBT achieving 1 + O(d2A dB / n) → 1, paired
B −1)
with the universal all-n ICO lower bound gnICO (dA , dB ) ≥ gn (1, dB ) ≥ 1 + 2(dn+1
. Compact analytic
closed forms (and more tractable exact evaluations beyond Zhang’s general algebraic root-selection
algorithm [5], Theorem 2) remain open for general ordered finite-query instances, and ICO versus
sequential comparisons for n ≥ 3 remain open.

1.1

Statement of Main Theorems

Throughout, let HA = CdA (dA ≥ 1) and HB = CdB (dB ≥ 2). For any integer n ≥ 1 and architecture
X ∈ {par, seq, ICO}, let SnX (dA , dB ) denote the convex set of valid physical n-slot supermaps of class
X mapping n input channels N1 , . . . , Nn ∈ CPTP(A → B) to an output channel in CPTP(A → B)
(formalized in Section 2). The optimal n-slot virtual channel conjugation overhead is
n

gnX (dA , dB ) := inf γ+ + γ− : γ± ≥ 0, C± ∈ SnX (dA , dB ),
o

(γ+ C+ − γ− C− )(N ⊗n ) = N ∗ ∀N ∈ CPTP(A → B) .

(3)

Because every physical supermap is trace-preserving on valid inputs, evaluating (3) on any channel
automatically forces γ+ −γ− = 1, hence gnX (dA , dB ) ≥ 1. Moreover, the inclusions Snpar ⊆ Snseq ⊆ SnICO
X
imply gnpar ≥ gnseq ≥ gnICO , and discarding unused slots implies gn+1
≤ gnX .

3


Theorem 1.1 (Asymptotic Overhead Collapse to Unity). For every dA ≥ 1 and dB ≥ 2, the
multi-slot virtual channel conjugation overhead converges to unity even under parallel strategies:
lim g par (dA , dB ) = lim gnseq (dA , dB ) = lim gnICO (dA , dB ) = 1.
n→∞ n
n→∞
n→∞

(4)

Explicitly, setting D = dA dB , for every pair of integers N ≥ 2 and k ≥ 1 with n ≥ N k, there exists
an explicit (N k)-slot parallel virtual comb realizing N 7→ N ∗ with overhead
k + 2D(D − 1) N + d2A − 1
d2A
2⌊d2B /4⌋
≤
≤
·
+
1+
.
k
N −1
N −1
Nk
√
√
In particular, balancing N = Θ( n/dB ) and k = Θ(dB n) yields
!

gnpar (dA , dB )

par
gN
k (dA , dB )

gnpar (dA , dB )

d2A dB
≤ 1+O √
n

(5)

!

(n → ∞).

(6)

Theorem 1.2 (Exact Two-Slot Architecture Collapse, Universal Strict Improvement, and Rational
Sandwich). At n = 2, the following hold for all dA ≥ 1 and dB ≥ 2:
(a) Exact Architecture Collapse: Neither sequential adaptivity nor indefinite causal order
provides any advantage over parallel querying:
g2ICO (dA , dB ) = g2seq (dA , dB ) = g2par (dA , dB ) =: g2 (dA , dB ).

(7)

In fact, within the G2 -invariant real symmetric subspace Asym
dA ,dB (the represented quotient of the
18-dimensional abstract real symmetric subspace of the 20-dimensional complex commutant), the
fixed-point cones of deterministic ICO, sequential, and parallel 2-slot supermaps coincide identically (without asserting equality of the unrestricted non-twirled physical architecture classes).
(b) Universal Two-Sided Rational Sandwich and Strict Improvement Over g1 :
2(d2B − 1)
3dB
2(d2B − 1)
dB + 2
dA + 2
≤ g2 (dA , dB ) ≤
dA +
< dA (dB − 1) + 1 = g1 (dA , dB ).
3dB
3dB
3dB
2dB + 1
(8)
Consequently, g2 (dA , dB ) strictly beats g1 (dA , dB ) for every (dA , dB ) with saving at least (dB −
1)(dA (dB − 2) + 2)/(3dB ) > 0, the sandwich gap
∆2 (dB ) :=

dB + 2
3dB
(dB − 2)(dB − 1)(2dB + 1) h 1 
− 2
=
∈ 0,
3dB
3
2dB + 1
3dB (2d2B + 1)

(9)

is independent of dA , strictly below 1/3 pointwise for every finite dB ≥ 2, and satisfies
supdB ≥2 ∆2 (dB ) = 1/3, while the large-dA asymptotic slope is determined exactly:
g2 (dA , dB )
2(d2B − 1)
=
.
dA →∞
dA
3dB
lim

(10)

(c) Exact Qubit-Output Law: At dB = 2, ∆2 (2) = 0 and the upper and lower bounds coincide
identically:
g2ICO (dA , 2) = g2seq (dA , 2) = g2par (dA , 2) = dA +

2
3

for all dA ≥ 1.

(11)

Theorem 1.3 (Exact All-(n, d) State-Preparation Law, Mixed-State Phase Transitions, and Residue
Bound). For state-preparation channels (dA = 1, output dimension d ≥ 2, where parallel, sequential,
and ICO architectures coincide trivially), the exact n-copy virtual state transposition overhead is
given for every n ≥ 1 and d ≥ 2 by the Schur-Weyl minimax formula
gn (1, d) = 1 +

2
max Sd (µ),
n µ⊢n

Sd (µ) :=

X
λ=µ+□, ℓ(λ)≤d
c(λ/µ)<0

ℓ(µ)≤d

4

−c(λ/µ)

 dim Uλ

dim Uµ

,

(12)


where µ ⊢ n ranges over Young diagrams with at most d rows, dim Uλ is the dimension of the
irreducible U (d)-representation labeled by λ, and c(λ/µ) = j − i is the box content of the cell (i, j)
added to µ. Moreover:
(a) Exact Closed Forms for Small d and Small n: For all n ≥ 1,
gn (1, 2) = 1 +

2
,
n+1

gn (1, 3) = 1 +

4
.
n+1

(13)

For all d ≥ 2,
g1 (1, d) = d,

2d + 1
g2 (1, d) =
,
3

d+1
g3 (1, d) =
,
2

(

g4 (1, d) =

2d+3
5 ,
d
2,

2 ≤ d ≤ 6,
d ≥ 7.
(14)

(b) Universal Bounds and Sharp Asymptotic Constant: For every n ≥ 1 and d ≥ 2,
1+

2(d − 1)
2⌊d2 /4⌋
≤ gn (1, d) ≤ 1 +
,
n+1
n

(15)

and the upper constant is asymptotically exact:
$

%

d2
.
lim n gn (1, d) − 1 = 2
n→∞
4

(16)


(c) Mixed-State Phase Transitions for d ≥ 4: The pure-state lower bound 1 + 2(d−1)
n+1 (corresponding to the single-row diagram µ = (n)) is strictly exceeded by mixed-state Schur sectors
µ ̸= (n) if and only if d ≥ 4 and n ≥ ncrit (d), with exact first strict thresholds
ncrit (4) = 9 (µ = (5, 4)),

ncrit (5) = 6 (µ = (3, 3)),

ncrit (6) = 5 (µ = (3, 2)),

(17)

and ncrit (d) = 4 (attained by µ = (2, 2)) for every d ≥ 7 (with exact mixed-pure ties occurring
one step earlier at (d, n) = (4, 8) via µ = (4, 4) and (d, n) = (6, 4) via µ = (2, 2)).
Theorem 1.4 (Universal All-n, All-Architecture Lower Bound). For every n ≥ 1, dA ≥ 1, and
dB ≥ 2,
gnpar (dA , dB ) ≥ gnseq (dA , dB ) ≥ gnICO (dA , dB ) ≥ gn (1, dB ) ≥ 1 +

2(dB − 1)
.
n+1

(18)

Table 1 delineates prior/concurrent results from the new contributions proved in Theorems 1.1
through 1.4.
Organization. Section 2 fixes Choi conventions, supermap causality conditions, and U (dA ) ×
U (dB ) × Sn twirling invariance. Section 3 proves Theorem 1.2 completely via the 18-dimensional
abstract real symmetric subspace of the 20-dimensional complex commutant, the 4 × 4 collapse
determinant, and closed-form primal and ICO dual witnesses with reduced 2 × 2 blocks of rank
at most 1. Section 4 proves Theorem 1.1 via three self-contained lemmas (Jucys-Murphy physical
transposition, Cauchy-Schwarz PBT fidelity, and exact PBT channel linearity). Section 5 proves
Theorems 1.3 and 1.4, including the rational-function residue bound and mixed-state phase-transition
analysis. Section 6 documents our three-layer machine verification stack (exact-rational JSON
certificates, independent matrix-level pytest, and pure-Init Lean 4.36.0) and highlights natural
follow-up directions.

5


Table 1: Comparison of prior and concurrent 2026 literature versus the contributions established in
this work for multi-slot virtual channel conjugation (QIQCOP op_06e9f0c7b3b62f3b).
Regime /
Question

Prior / Concurrent 2026
Work

This Work (New / Extended Contributions)

n = 1, all (dA , dB )
n = 2, ICO vs Seq vs
Par
n = 2, general
(dA , dB )

g1 = dA (dB − 1) + 1 [1] (Thm 4)
Fixed-order g2seq = g2par [4]; ICO
open
dB = 2 exact [4]; universal primal
UB [5] (App. A)

Recovered as baseline
Deterministic ICO collapse g2ICO = g2seq = g2par (4 × 4
det + bilinear proof, Thm 1.2(a))
New universal ICO dual witness; pointwise gap < 1/3

dA = 1, all (n, d)

(n ≥ d − 1) [2];
1 + 2(d−1)
n+d−1
partition formula, d = 2, 3, lower
const. [4]
Direct swap-comb O(1/n) at fixed
dims [4]; PBT programming [3]
Fixed-order lower bounds [4]; ICO
open

dA ≥ 2, n → ∞
All n, dA , dB , all
arch.

2

2(d2
B −1)
; ICO dB = 2
3dB

(sup = 1/3); exact slope
exactness (Thm 1.2(b,c))

2

2

Cauchy-residue upper bound 1 + 2⌊dn/4⌋ ; exact
lim n(gn − 1) = 2⌊d2 /4⌋; all-n classification of ncrit (d) +
ties (Thm 1.3)
Operational JM+PBT parallel circuit
√
1 + O(d2A dB / n) → 1 for all dA , dB (Thm 1.1)
Universal ICO lower bound
B −1)
gnICO (dA , dB ) ≥ gn (1, dB ) ≥ 1 + 2(dn+1
(Thm 1.4)

Preliminaries: Supermaps, Choi Operators, and Twirling

A −1
Let HA = CdA and HB = CdB with fixed orthonormal computational bases {|i⟩A }di=0
and
P
d
dB −1
+
A −1
{|j⟩B }j=0 . Denote the unnormalized maximally entangled vector on HA ⊗HA by |ΦA ⟩ = i=0 |i⟩|i⟩

−1/2

+
+
+
+
+
+
and its normalized counterpart by |ϕ+
|Φ+
A ⟩, with ΦA = |ΦA ⟩⟨ΦA | and ϕA = |ϕA ⟩⟨ϕA |. For
A ⟩ = dA
any linear map N : L(HA ) → L(HB ), its unnormalized Choi operator is

JN := (idA ⊗N )(Φ+
A) =

dX
A −1

|i⟩⟨j|A ⊗ N (|i⟩⟨j|) ∈ L(HA ⊗ HB ),

(19)

i,j=0

and its normalized Choi state is τN := d1A JN = (idA ⊗N )(ϕ+
A ). A map N is CPTP if and only
if JN ⪰ 0 and TrB (JN ) = IA (equivalently τN ⪰ 0 and TrB (τN ) = IA /dA ). Under complex
conjugation (1) in the computational basis, one checks directly that
∗
T
JN ∗ = JN
= JN
,

T
τN ∗ = τN
,

(20)

because JN is Hermitian for every Hermiticity-preserving map N .

2.1

Supermap Choi Representation and Causality Cones

An n-slot supermap C takes n input channels N1 , . . . , Nn ∈ CPTP(A → B) on slot registers
(A1 , B1 ), . . . , (An , Bn ) and produces an output channel C(N1 ⊗ · · · ⊗ Nn ) ∈ CPTP(A0 → B0 ) on the
global input-output register (A0 , B0 ). In the link-product formalism [8, 10], C is represented by its
positive semidefinite process (Choi) operator


C ∈ L HA0 ⊗ HA1 ⊗ · · · ⊗ HAn ⊗ HB0 ⊗ HB1 ⊗ · · · ⊗ HBn ,

C ⪰ 0,

(21)

whose action on n input channels with Choi operators J1 , . . . , Jn is the link product
h

i

JC(N1 ⊗···⊗Nn ) = TrA1 ...An B1 ...Bn C · IA0 B0 ⊗ J1T ⊗ · · · ⊗ JnT ,

(22)

T,
where transposition is taken in the computational basis on each Ar Br . Note that because JN ∗ = JN
using J T in (22) makes the target conjugation action particularly transparent: when all input
channels coincide (J1 = · · · = Jn = J), the target map J 7→ J T corresponds on HA0 B0 to swapping
register 0 with one of the slot registers without transposing.
For a scalar γ ≥ 0, a positive semidefinite operator C ⪰ 0 represents γC for a physical supermap
C of class X according to the following linear constraints:

6


• Parallel (Parn ): There exists R ∈ L(HA0 ⊗ HA1 ⊗ · · · ⊗ HAn ) such that TrB0 (C) = R ⊗ IB1 ...Bn
and TrA1 ...An (R) = γIA0 . (Physically, all n slots are queried in parallel between a fixed
pre-processing channel A0 → A1 . . . An E and a fixed post-processing channel B1 . . . Bn E → B0 .)
• Sequential (Seqn ): The convex hull over all n! slot orderings π ∈ Sn of fixed-order quantum
combs satisfying the causality hierarchy along π(1) ≺ π(2) ≺ · · · ≺ π(n): TrB0 (C) = C (n) ⊗IBπ(n) ,
TrAπ(k) (C (k) ) = C (k−1) ⊗ IBπ(k−1) for k = n, . . . , 2, and TrAπ(1) (C (1) ) = γIA0 . (Note that singleorder adaptive combs lie between Parn and Seqn ⊆ ICOn , so at n = 2 our collapse theorem
applies identically to both fixed-order and convex-mixture sequential combs.)
• Indefinite Causal Order (ICOn ): C maps every tensor product of n CPTP channels to a
trace-preserving map scaled by γ, i.e.,
h

TrB0 TrA1 ...An B1 ...Bn C·(IA0 B0 ⊗J1T ⊗· · ·⊗JnT )

i

= γIA0

∀J1 , . . . , Jn ∈ CPTP(A → B). (23)

Clearly Parn ⊆ Seqn ⊆ ICOn . A virtual supermap of class X realizing channel conjugation is a pair
(C+ , C− ) with C± ∈ Xn (γ± ) (scaled by γ± ≥ 0) such that
h

TrA1 ...An B1 ...Bn (C+ − C− ) · IA0 B0 ⊗ (J T )⊗n

i

= JT

∀J ∈ CPTP(A → B),

(24)

with overhead γ+ + γ− . Taking TrB0 of (24) and using TrB0 (J T ) = (TrB0 J)T = IA0 yields
(γ+ − γ− )IA0 = IA0 , hence γ+ − γ− = 1.

2.2

Unitary Covariance and Twirling Reduction

Channel conjugation is covariant under local unitaries and symmetric under slot permutations.
Specifically, for any U ∈ U (dA ), V ∈ U (dB ), and channel N , define NU,V (X) := V N (U † XU )V † . Its
Choi operator satisfies
JNU,V = (U ∗ ⊗ V ) JN (U ∗ ⊗ V )† ,

J(NU,V )∗ = (U ⊗ V ∗ ) JN ∗ (U ⊗ V ∗ )† .

T
T (U ⊗ V ∗ )† . Notice the structural alignment: the global output Choi
Hence JN
= (U ⊗ V ∗ ) JN
U,V
T and every slot argument J T in (22) transform under the exact same diagonal unitary
JN ∗ = JN
N
representation U ⊗ V ∗ on every register r ∈ {0, 1, . . . , n}.

Lemma 2.1 (Twirling Invariance). Let Gn := U (dA ) × U (dB ) × Sn act on HA0 ...An ⊗ HB0 ...Bn via
the unitary representation
W (U, V, π) := U ⊗(n+1) · (IA0 ⊗ PπA ) ⊗ (V ∗ )⊗(n+1) · (IB0 ⊗ PπB ) ,


(25)

where Pπ permutes slot registers 1, . . . , n while fixing register 0. For every X ∈ {par, seq, ICO}, the
Haar-and-permutation twirl
1 X
TGn (C) :=
n! π∈S

n

Z

Z

dU
U (dA )

U (dB )

dV W (U, V, π) C W (U, V, π)†

preserves positivity, preserves the cone Xn (γ) with the same normalization γ, and preserves (24).
Therefore, the infimum defining gnX (dA , dB ) is attained on Gn -invariant operators C± ∈ An (dA , dB ) :=
⊗(n+1)
⊗(n+1) Sn
EndU (dA ) (HA
) ⊗ EndU (dB ) (HB
) .
e RU
e † ⊗ IB ...B with
Proof. Conjugation by W (U, V, π) preserves C ⪰ 0. For Parn , TrB0 (W CW † ) = U
n
1
e RU
e † ) = U (γIA )U † = γIA . For Seq , local unitaries preserve the comb hierarchy for
TrA1 ...An (U
n
0
0
each ordering, and averaging over Sn takes a convex combination across all n! orderings, remaining
inside Seqn (γ). For ICOn , the set CPTP(A → B) is invariant under (U, V )-conjugation and n-tuples
are invariant under Sn -permutation, so (23) is preserved with TrB0 (. . . ) = U (γIA0 )U † = γIA0 .
T
T (U ⊗ V ∗ )† matches the representation on both slot and output
Finally, because JN
= (U ⊗ V ∗ )JN
U,V
registers, the action (24) commutes with TGn . Compactness of {C ∈ Xn (γ) : γ ≤ M } ensures
attainment.

7


By Schur-Weyl duality, EndU (d) (H⊗(n+1) ) is spanned by the permutation operators Pσ (σ ∈ Sn+1 )
acting on the (n + 1) tensor factors labeled {0, 1, . . . , n}. Thus An (dA , dB ) is a represented quotient
(image) of the complex Sn -invariant subalgebra of C[Sn+1 ] ⊗ C[Sn+1 ], whose dimension stabilizes
once dA , dB ≥ n + 1.

3

Exact Two-Slot Architecture Collapse and Universal Rational
Sandwich

We now specialize to n = 2 and give a complete, self-contained proof of Theorem 1.2.

3.1

The 18-Dimensional Real Symmetric Commutant and 13 Canonical Diagrams

⊗3
⊗3
For n = 2, each of HA
and HB
carries the representation of S3 acting on registers {0, 1, 2}, with slot
symmetry S2 = ⟨(12)⟩ fixing register 0. The group algebra C[S3 ] decomposes into three irreducible
blocks:

• the trivial (1-dimensional) representation T0 , spanned by PT0 = 16

σ∈S3 Pσ ,

P

• the alternating (1-dimensional) representation A0 , spanned by PA0 = 16

P

σ∈S3 sgn(σ)Pσ ,

• the standard (2-dimensional) representation M ∼
= M2 (C), whose matrix units adapted to the
subgroup S2 = ⟨(12)⟩ are E00 = M0 (S2 -even), E11 = M1 (S2 -odd), and E01 , E10 (swapping
parity under (12)).
More explicitly, using the six permutations of {0, 1, 2} ordered as
e,

s12 = (12),

s01 = (01),

s02 = (02),

c+ = (012),

c− = (021),

the S2 -adapted standard matrix units are

1
2e + 2s12 − s01 − s02 − c+ − c− ,
6

1
E01 = √ s01 − s02 − c+ + c− ,
2 3


1
2e − 2s12 + s01 + s02 − c+ − c− ,
6

1
E10 = √ s01 − s02 + c+ − c−
2 3

M0 =

M1 =

(under standard right-to-left composition Pp Pq = Ppq , which matches REPS_Q3 in verify_zero_float.py,
s12 E01 = +E01 and s12 E10 = −E10 ; reversing the composition order, as in concrete perm_mat, interchanges E01 ↔ E10 simultaneously on A and B, leaving all 18 symmetric paired basis elements below
strictly invariant). Because (12)Eab (12) = (−1)a+b Eab while PT0 and PA0 commute with (12), the
complex (12)A ⊗(12)B -invariant commutant Aabs := (C[S3 ]A ⊗C[S3 ]B )S2 is a 20-dimensional complex
⊗3
⊗3
C ∗ -algebra isomorphic to C12 ⊕ M2 (C) ⊕ M2 (C) (realized faithfully on HA
⊗ HB
when dA , dB ≥ 3).
∗
Moreover, entrywise complex conjugation C 7→ C preserves positivity, preserves Par2 /Seq2 /ICO2 ,
commutes with the real permutation matrices Pσ , and preserves the real channel-conjugation condition (24) (since (J T )∗ = J † = J for Hermitian J, and J ∈ CPTP ⇐⇒ J ∗ ∈ CPTP). Averaging
C 7→ 12 (C + C ∗ ) therefore reduces the optimization without loss of generality to the 18-dimensional
abstract real symmetric subspace Asym
abs ⊂ Aabs (a real Jordan subspace, not closed under ordinary
non-commutative multiplication, eliminating the two purely imaginary antisymmetric off-diagonal
A ⊗ E B − E A ⊗ E B ) and i(E A ⊗ E B − E A ⊗ E B )). Crucially, every basis element
coordinates i(E01
01
01
10
10
10
10
01
√
sym
of Aabs has purely rational coefficients in Q[S3 ] ⊗ Q[S3 ] because the off-diagonal factors 3 multiply
in pairs to 3:
• 12 scalar (1 × 1) blocks: (T0 , T0 ), (T0 , M0 ), (T0 , M1 ), (T0 , A0 ), (M0 , T0 ), (M1 , T0 ), (M1 , A0 ),
(M0 , A0 ), (A0 , T0 ), (A0 , M1 ), (A0 , M0 ), (A0 , A0 );
A ⊗
• Even 2 × 2 real symmetric block E: spanned by (M0 , M0 ), (M1 , M1 ), and Eoff := E01
B + EA ⊗ EB ;
E01
10
10

8


A ⊗
• Odd 2 × 2 real symmetric block O: spanned by (M0 , M1 ), (M1 , M0 ), and Ooff := E01
B
A
B
E10 + E10 ⊗ E01 .
⊗3
⊗3
Let ρdA ,dB : R18 → Asym
dA ,dB ⊂ L(HA ⊗ HB ) denote the concrete representation map sending abstract
P
coordinates c ∈ R18 to 17
k=0 ck ρdA ,dB (Bk ). For dA , dB ≥ 3, ρdA ,dB is injective (ker ρdA ,dB = {0}).
At exceptional small dimensions, ker ρdA ,dB is spanned by the union of all inactive rows (on A: the
four A0 -row blocks at dA = 2, or all 14 non-T0 -row blocks at dA = 1) and inactive columns (on B:
the four A0 -column blocks at dB = 2). In particular, dim ker ρ2,dB = 4 (dB ≥ 3), dim ker ρdA ,2 = 4
(dA ≥ 3), dim ker ρ1,dB = 14 (dB ≥ 3), while simultaneously exceptional pairs have dim ker ρ2,2 = 7
(leaving 11 active coordinates) and dim ker ρ1,2 = 15 (leaving 3 active coordinates). An operator
C = ρdA ,dB (c) is positive semidefinite if and only if every active scalar coordinate is nonnegative and
every active 2 × 2 real symmetric block in

c(M0 ,M0 )
cEoff
cEoff
c(M1 ,M1 )

!

c(M0 ,M1 )
cOoff
cOoff
c(M1 ,M0 )

⪰ 0,

!

⪰0

(26)

is positive semidefinite (in particular, satisfying (26) and nonnegativity of all 12 scalars is sufficient
for C ⪰ 0 at every dA ≥ 1, dB ≥ 2).
Action on degree-2 channels (13 canonical diagrams) and exact kernel characterization.
P
Expanding C = p,q∈S3 αp,q PpA ⊗ PqB and contracting with (J T )⊗2 on slots 1, 2 yields a linear
combination of polynomial tensor contractions of degree 2 in J T . By the trace-preserving identity
TrBr (J T ) = IAr , any B-loop on slot r ∈ {1, 2} (i.e., q(r) = r) eliminates the Br wire and contracts
J T into IAr , contributing a scalar factor dA whenever an A-cycle is entirely contained in the
eliminated (fixed-B) slots. Grouping the 36 permutation pairs (p, q) ∈ S3 × S3 by their S2 canonicalized reduced wire diagram yields 13 combinatorial diagram signatures (certificate C01),
defining an exact linear matrix Mact ∈ Q[dA , dB ]13×18 . Because transpose symmetry (p, q) ↔
(p−1 , q −1 ) on the 18-dimensional real symmetric subspace renders two canonical rows identically equal
in Q[dA , dB ] (rows 8 and 9 in zero-based indexing, verified symbolically in verify_zero_float.py),
we have rankQ(dA ,dB ) (Mact ) ≤ 12, while the exact rational rank-12 specialization at (dA , dB ) = (3, 3)
establishes generic rank rankQ(dA ,dB ) (Mact ) = 12 universally. The target conjugation map J 7→ J T
corresponds to the unique canonical diagram with p = q = (01) (equivalently (02)), encoded by
the basis vector yact ∈ {0, 1}13 . Thus Mact (c+ − c− ) = yact is universally sufficient for (24) at
every dA ≥ 1, dB ≥ 2. At small dimensions
(dA ∈ {1, 2} or dB = 2), the concrete channel-action

map ΨdA ,dB (c)(J) := TrA1 A2 B1 B2 ρdA ,dB (c)(IA0 B0 ⊗ (J T )⊗2 ) has rank strictly below 12 (namely
3, 4, 7, 10, 8 at (1, 2), (1, 3), (2, 2), (2, 3), (3, 2)) due to Schur-Weyl syzygies. To guarantee that weak
duality remains completely exact at every dimension including dA ∈ {1, 2} and dB = 2, we prove the
following exact kernel lemma.
Lemma 3.1 (Exact Channel-Action Kernel Across All Dimensions). For every dA ≥ 1 and dB ≥
2, the kernel of the concrete degree-2 channel-action map ΨdA ,dB : R18 → Poly2 CPTP(A →
B), L(A0 B0 ) satisfies
ker(ΨdA ,dB ) = ker(Mact ) + ker(ρdA ,dB ).
(27)
Proof. The inclusion ker(Mact ) + ker(ρdA ,dB ) ⊆ ker(ΨdA ,dB ) is immediate because ΨdA ,dB (c) factors
both through ρdA ,dB (c) and through Mact c. For the reverse inclusion, define on each slot r ∈ {1, 2}
the orthogonal linear projection onto spanC (CPTP(Ar → Br )) = {Y ∈ L(Ar Br ) : TrBr (Y ) ∝ IAr }
by


TrAr Br (Y )
IB
ΠTP,r (Y ) := Y − TrBr (Y ) −
IAr ⊗ r ,
dA
dB
⊗3
⊗3
and set Pch := idA0 B0 ⊗ΠTP,1 ⊗ ΠTP,2 on L(HA
⊗ HB
). Because {J ≻ 0 : TrB (J) = IA } is open
inside the affine subspace {J ∈ Herm(AB) : TrB (J) = IA } (real codimension d2A in Herm(AB)),
evaluating the quadratic map J 7→ Tr12 [X(I0 ⊗ (J T )⊗2 )] on convex combinations (1 − t)J1 + tJ2
recovers the symmetric bilinear form on all pairs J1 , J2 ∈ CPTP(A → B), whose complex linear

9


span is im(ΠTP ); hence an S2 -symmetric operator X ∈ Asym
dA ,dB satisfies ΨdA ,dB (X) = 0 if and only if
Pch (X) = 0.
Now lift Pch explicitly to the abstract 36-dimensional permutation algebra C[S3 ]A ⊗ C[S3 ]B : for
each slot r ∈ {1, 2}, let DA,r and DB,r denote the abstract normalized partial-trace-and-replacement
operators on C[S3 ]A and C[S3 ]B (splicing out register r when it is moved, or multiplying by d
b TP,r := I − (I − DA,r )DB,r and
when fixed, then dividing by d and fixing register r). Then Π
b TP,1 Π
b TP,2 (with Π
b TP,1 and Π
b TP,2 commuting) satisfy ρ
b
Pbch := Π
dA ,dB ◦ Pch = Pch ◦ ρdA ,dB . Next
define the canonical B-loop reduction map Rr on permutation pairs (p, q) ∈ S3 × S3 by applying
DA,r whenever q(r) = r and leaving (p, q) unchanged otherwise, and set R := R1 R2 = R2 R1 . On
each slot r:
• If q(r) ̸= r, then DB,r (p, q) fixes r on B, so Rr (I−DA,r )DB,r (p, q) = DA,r (I−DA,r )DB,r (p, q) = 0
2
b TP,r (p, q) = Rr (p, q); simultaneously Rr (p, q) = (p, q) gives
(since DA,r
= DA,r ), giving Rr Π
b TP,r Rr (p, q) = Π
b TP,r (p, q).
Π
b TP,r (p, q) = DA,r (p, q) = Rr (p, q), whence Rr Π
b TP,r =
• If q(r) = r, then DB,r (p, q) = (p, q), so Π
b TP,r Rr = Π
b2
b
Rr2 = Rr and Π
TP,r = ΠTP,r .
b TP,1 Π
b TP,2 = Π
b TP,2 Π
b TP,1 (without
Using ONLY the same-family commutations R1 R2 = R2 R1 and Π
b TP,2 , which do not commute), reordering the factors
invoking mixed commutation between R1 and Π
gives
b TP,1 Π
b TP,2 = R2 (R1 Π
b TP,1 )Π
b TP,2 = R1 (R2 Π
b TP,2 ) = R1 R2 = R,
RPbch = (R2 R1 )Π
b TP,2 Π
b TP,1 )R1 R2 = Π
b TP,2 (Π
b TP,1 R1 )R2 = Π
b TP,1 (Π
b TP,2 R2 ) = Π
b TP,1 Π
b TP,2 = P
bch .
Pbch R = (Π

Both composed identities also hold identically in Q[dA , dB ] on all 36 basis pairs (certified symbolically
in C01), which forces ker(Pbch ) = ker(R) identically. On the S2 -symmetric subspace Asym
abs , the 13-row
matrix Mact records precisely the S2 -orbit coefficients of R up to positive powers of dA and nonzero
orbit sizes, so ker(Pbch ) = ker(R) = ker(Mact ). Hence for any c ∈ ker(ΨdA ,dB ),
ρdA ,dB Pbch (c) = Pch ρdA ,dB (c) = 0 =⇒ Pbch (c) ∈ ker(ρdA ,dB ),


and therefore c = c − Pbch (c) + Pbch (c) ∈ ker(Pbch ) + ker(ρdA ,dB ) = ker(Mact ) + ker(ρdA ,dB ).


3.2

Proof of Theorem 1.2(a): Exact ICO = Sequential = Parallel Collapse

Let C ∈ AdA ,dB be any G2 -invariant operator. Tracing out B0 projects the B-register into the
S2 -invariant commutant EndU (dB ) (B1 B2 ) = span{IB1 B2 , FB1 B2 }, so we can write uniquely
TrB0 (C) = MI ⊗ IB1 B2 + MS ⊗ FB1 B2 ,
S

(28)
S 2

⊗3
⊗3
where MI , MS ∈ EndU (dA ) (HA
) 2 . Notice that dim EndU (dA ) (HA
)
by the four orthogonal S2 -invariant idempotents

= 4 for dA ≥ 3, spanned

{PT0 , M0 , M1 , PA0 } ⊂ C[S3 ]A
(and dimension 3 at dA = 2 where PA0 = 0, or dimension 1 at dA = 1 where M0 = M1 = PA0 = 0).
By definition, for C ⪰ 0 we have C ∈ Par2 (γ) if and only if MS = 0 and TrA1 A2 (MI ) = γIA0 .
We now prove that the weaker ICO condition (23) (with C ⪰ 0) already forces MS = 0 and
TrA1 A2 (MI ) = γIA0 .
For any two input channels N1 , N2 ∈ CPTP(A → B) with Choi operators J1 , J2 , substituting (28)
into the left-hand side of (23) and using TrB1 B2 (J1T ⊗ J2T ) = IA1 ⊗ IA2 gives
TrA1 A2 (MI ) + F Q(N1 , N2 ) = γIA0 ,


10

(29)


where F (Q) := TrA1 A2 MS (IA0 ⊗ Q) and


Q(N1 , N2 ) := TrB1 B2 FB1 B2 (J1T ⊗ J2T ) ∈ L(HA1 ⊗ HA2 ).


(30)


Since dB ≥ 2, choose orthogonal pure states |0⟩B , |1⟩B ∈ HB and consider the two constant
replacement channels N1 (X) = Tr(X)|0⟩⟨0|B and N2 (X) = Tr(X)|1⟩⟨1|B . Their Choi operators are
J1T = IA1 ⊗ |0⟩⟨0|B1 and J2T = IA2 ⊗ |1⟩⟨1|B2 , so
Q(N1 , N2 ) = Tr |0⟩⟨0||1⟩⟨1| IA1 A2 = 0.


Evaluating (29) at this pair immediately yields
TrA1 A2 (MI ) = γIA0

and

F Q(N1 , N2 ) = 0 ∀N1 , N2 ∈ CPTP(A → B).


(31)

We now evaluate F (Q) = 0 on two explicit CPTP channel pairs when dA ≥ 2 (for dA = 1, MS = c0 PT0
and the single pair N1 (X) = N2 (X) = Tr(X)|0⟩⟨0|B gives Q = 1, forcing c0 = 0 immediately):
1. Pair 1 (Qa = P ⊗ IA2 ): Let P = |0⟩⟨0|A , N1 (X) = ⟨0|X|0⟩|0⟩⟨0|B + Tr (I − P )X |1⟩⟨1|B , and
N2 (X) = Tr(X)|0⟩⟨0|B . Then J1T = P ⊗ |0⟩⟨0|B + (I − P ) ⊗ |1⟩⟨1|B and J2T = IA ⊗ |0⟩⟨0|B ,
so (30) gives Qa = P ⊗ IA2 .


2. Pair 2 (Qb on a 2-dimensional subspace V2 ): Fix V2 = span{|0⟩A , |1⟩A } ⊆ HA with projector
P2 = |0⟩⟨0| + |1⟩⟨1| and isometric embedding
W : V2 ,→ HB (W |i⟩A = |i⟩B for i = 0,1). Let

†
N1 (X) = W P2 XP2 W +Tr (I−P2 )X |0⟩⟨0|B and N2 (X) = W P2 XP2 W † +Tr (I−P2 )X |1⟩⟨1|B .
Direct evaluation of (30) gives
Qb = FV2 + (I − P2 ) ⊗ |0⟩⟨0| + |1⟩⟨1| ⊗ (I − P2 ),
where FV2 =

i,j∈{0,1} |i⟩⟨j| ⊗ |j⟩⟨i| is the swap operator on V2 ⊗ V2 .

P

Expand MS in the 4-dimensional S2 -invariant permutation basis B1 = e, B2 = s12 , B3 = s01 +s02 ,
P
B4 = c+ + c− as MS = 4j=1 xj Bj . For any operator Q on A1 A2 ,
TrA1 A2 e(IA0 ⊗ Q) = Tr(Q) IA0 ,


TrA1 A2 s12 (IA0 ⊗ Q) = Tr(FQ) IA0 ,


TrA1 A2 (s01 + s02 )(IA0 ⊗ Q) = TrA2 (Q) + TrA1 (Q),


TrA1 A2 (c+ + c− )(IA0 ⊗ Q) = TrA2 (FQ) + TrA1 (FQ).


We evaluate these four contractions explicitly on Qa and Qb :
• For Qa = P ⊗ IA2 : Tr(Qa ) = dA , Tr(FQa ) = 1, TrA2 (Qa ) + TrA1 (Qa ) = dA P + IA0 , and
TrA2 (FQa )+TrA1 (FQa ) = 2P . Thus ⟨1|F (Qa )|1⟩ = 0 gives dA x1 +x2 +x3 = 0, and ⟨0|F (Qa )|0⟩−
⟨1|F (Qa )|1⟩ = 0 gives dA x3 + 2x4 = 0.
• For Qb : Tr(Qb ) = 2+2(dA −2) = 2dA −2, Tr(FQb ) = 4, TrA2 (Qb )+TrA1 (Qb ) = dA P2 +2(I −P2 ),
and TrA2 (FQb ) + TrA1 (FQb ) = 4P2 . When dA ≥ 3, evaluating ⟨0|F (Qb )|0⟩ − ⟨2|F (Qb )|2⟩ = 0
gives (dA − 2)x3 + 4x4 = 0, and evaluating ⟨2|F (Qb )|2⟩ = 0 gives (2dA − 2)x1 + 4x2 + 2x3 = 0.
Stacking these four homogeneous equations for dA ≥ 3 produces the exact 4 × 4 linear system
MICO (dA )x = 0, where


dA
1
1
0

0
0
dA
2


MICO (dA ) = 
(32)
.

0
0 dA − 2 4
2dA − 2 4
2
0
Moving row 4 to row 2 (an even permutation) displays a 2 × 2 block-triangular matrix whose diagonal
blocks have determinants 4dA − (2dA − 2) = 2(dA + 1) and 4dA − 2(dA − 2) = 2(dA + 2), hence
det MICO (dA ) = 4(dA + 1)(dA + 2) > 0
11

for all dA ≥ 3.

(33)


Therefore x1 = x2 = x3 = x4 = 0, i.e., MS = 0 for every dA ≥ 3.
At dA = 2, I − P2 = 0, so Qb = F gives ⟨0|F (Qb )|0⟩ = 2x1 + 4x2 + 2x3 + 4x4 = 0. Together with
the two equations from Qa (2x1 + x2 + x3 = 0 and 2x3 + 2x4 = 0), the system has rank 3 (verified
in certificate C04 with augmented determinant −72) and its unique 1-dimensional kernel is spanned
by (x1 , x2 , x3 , x4 ) = (1, −1, −1, 1), corresponding to e − s12 − s01 − s02 + c+ + c− = 6PAA0 . Because
V3 2
C = {0}, the antisymmetrizer PAA0 vanishes identically as an operator on (C2 )⊗3 . Hence MS = 0
as an operator on (C2 )⊗3 as well.
Therefore, for every dA ≥ 1 and dB ≥ 2, every G2 -invariant ICO operator C ∈ ICO2 (γ) ∩ AdA ,dB
satisfies MS = 0 and TrA1 A2 (MI ) = γIA0 (noting that on the full 20-dimensional complex commutant,
the two imaginary antisymmetric elements vanish identically under TrB0 , so the collapse holds on all
of AdA ,dB as well as Asym
dA ,dB ), which is literally the defining condition of Par2 (γ). Combined with
Lemma 2.1 and Par2 ⊆ Seq2 ⊆ ICO2 , this proves Theorem 1.2(a).
Remark 3.2 (Alternative Bilinear Perturbation Proof of MS = 0). A complementary coordinate-free
proof of MS = 0 avoids S3 expansion altogether: for any Hermitian operators X, Y ∈ Herm(HA )
and any nonzero traceless Hermitian H ∈ Herm(HB ) (Tr H = 0, Tr(H 2 ) > 0), the perturbed Choi
operators J1T (t) = IA ⊗ dIBB + tX ⊗ H and J2T (s) = IA ⊗ dIBB + sY ⊗ H lie in CPTP(A → B) for all
sufficiently small t, s ∈ R. Extracting the ts-coefficient of (29) yields Tr(H 2 ) F (X ⊗ Y ) = 0, hence
F (X ⊗ Y ) = 0 for all product operators X ⊗ Y ∈ L(HA1 ⊗ HA2 ), which forces MS = 0 directly. The
explicit 4 × 4 determinant proof above additionally provides a finite certificate (C04) using only three
explicit channel pairs.

3.3

Explicit Universal Primal Two-Slot Comb (Upper Bound)

To establish the upper bound in Theorem 1.2(b) (an equivalent universal parallel bound also appears
in the December 2026 unrefereed working draft [5], Appendix A, Eq. (15)), we construct an explicit
closed-form pair (C+ , C− ) inside Asym
dA ,dB for every dA ≥ 1 and dB ≥ 2. Let
sT :=

1
,
(dA + 1)(dA + 2)

sM :=

1
,
dA + 1

xpad :=

3
.
(dA + 1)(dA + 2)(dB + 1)

Define C+ , C− ∈ AdA ,dB by setting all four A0 -row coordinates (A0 , ·) to zero and specifying the
remaining 14 coordinates as in Table 2.
Proposition 3.3 (Primal Feasibility and Overhead). For every dA ≥ 1 and dB ≥ 2, the operators
C+ , C− in Table 2 satisfy:
(i) C+ ⪰ 0 and C− ⪰ 0;
(ii) C± ∈ Par2 (γ± ) with exact normalizations
γ+ =

dA (d2B − 1) + 2dB + 1
,
3dB

γ− =

dA (d2B − 1) − dB + 1
;
3dB

(34)

(iii) (C+ − C− ) implements exact channel conjugation (24) on all N ∈ CPTP(A → B);
(iv) γ+ − γ− = 1 and the total overhead is
2(d2B − 1)
dB + 2
dA +
3dB
3dB

(dB − 1) dA (dB − 2) + 2
= g1 (dA , dB ) −
< g1 (dA , dB ).
3dB

g2par (dA , dB ) ≤ γ+ + γ− =

(35)

Proof. (i) Every scalar coordinate in Table 2 is manifestly nonnegative for dA ≥ 1, dB ≥ 2 (noting
(dB − 1)(dB − 2) ≥ 0 for all integers dB ≥ 2). Each of the four 2 × 2 blocks is explicitly rank-1
positive semidefinite:
(dB + 1)2
d2B − 1
2
dB − 1
(dB − 1)2

!

!

=


dB + 1 
dB + 1 dB − 1 ,
dB − 1

12

1 ±1
±1 1

!

!

=


1 
1 ±1 ,
±1


Table 2: Exact closed-form abstract real symmetric coordinates of the universal two-slot parallel
primal virtual comb (C+ , C− ) in the 18-dimensional real symmetric subspace Asym
abs (all four A0 row entries vanish identically; inactive blocks vanish upon representation ρdA ,dB at exceptional
dimensions).
Wedderburn Block / Basis Element

Coefficient in C+

Coefficient in C−

(T0 , T0 )

6sT

0

(T0 , M0 )

0

3sT

(T0 , M1 )

3sT + xpad

xpad

(T0 , A0 )

0

6sT

(M0 , T0 )

0

B −2)
sM (dB −1)(d
2d2

(M1 , T0 )

B −2)
sM (dB −1)(d
2d2

0

Block E:
Block O:

B

!

(M0 , M0 )

Eoff

Eoff
(M0 , M1 )

(M1 , M1 )
!
Ooff

Ooff

(M1 , M0 )

B

3sM
4d2B

(dB + 1)2

d2B − 1

d2B − 1
1

(d − 1)2
! B
1

1

1

sM (2d2B +1)
4d2B

!

sM (2d2B +1)
4d2B
3sM
4d2B

!
−1

1
−1

1

2

(dB − 1)

−(d2B − 1)

−(d2B − 1)

(dB + 1)2

(M1 , A0 )

0

B +2)
sM (dB +1)(d
2d2

(M0 , A0 )

B +2)
sM (dB +1)(d
2d2

0

!

B

B

and similarly for Block O of C− . Hence C± ⪰ 0.
(ii) Parallel causality TrB0 (C± ) = MI± ⊗ IB1 B2 (i.e., MS± = 0) reduces to four linear equations
corresponding to the PT0 , M0 , M1 , PA0 components of MS± . Direct partial traces over B0 give
dB + 2
(I + F),
6
dB + 1
TrB0 (M1B ) =
(I − F),
3

dB − 1
(I + F),
3
dB − 2
TrB0 (PAB0 ) =
(I − F),
6

TrB0 (M0B ) =

TrB0 (PTB0 ) =

so on the F-component the four basis elements (PTB0 , M0B , M1B , PAB0 ) carry weights ((dB + 2)/6, (dB −
1)/3, −(dB + 1)/3, −(dB − 2)/6):
• T0 -row of C+ : dB6+2 (6sT ) − dB3+1 (3sT + xpad ) = dB + 2 − (dB + 1) sT − dB3+1 xpad = sT − sT = 0.


• T0 -row of C− : dB3−1 (3sT ) − dB3+1 xpad − dB6−2 (6sT ) = (dB − 1 − dB + 2)sT − sT = 0.
2

B +1)
• M0 -row of C+ : dB3−1 · 3(d4d
− dB3+1 ·
2

1) − (d2B − 4) = 0.

B


2d2B +1
B +2)
B +1
− dB6−2 · (dB +1)(d
= d12d
3(d2B − 1) − (2d2B +
2
4d2B
2d2B
B


B −2)
• M1 -row of C+ : dB6+2 · (dB −1)(d
+ dB3−1 ·
2d2

1) − 3(d2B − 1) = 0.

B

 2
2
2d2B +1
B −1)
B −1
− dB3+1 · 3(d4d
= d12d
(dB − 4) + (2d2B +
2
2
4d2B
B
B


By symmetry of the M0 /M1 rows under C+ ↔ C− , the M0 and M1 causality equations for C−
vanish by the identical polynomial cancellations, and the A0 -row vanishes trivially. Evaluating
TrA1 A2 (MI± ) = γ± IA0 yields (34) directly (certified identically as bivariate polynomial equations in
Q[dA , dB ] in certificate C02, with the scalar normalization and overhead algebra formalized in Lean
4 theorems primal_tp_normalization and primal_overhead_formula).
(iii) Taking the difference C+ − C− cancels xpad completely and satisfies all 13 canonical
diagram equations Mact (c+ − c− ) = yact identically in the bivariate polynomial ring Q[dA , dB ]
(certified universally in C02 and checked independently on concrete d3A d3B × d3A d3B matrices in
tests/test_suite.py).
(iv) Subtracting (34) gives γ+ − γ− = 1, and adding them gives (35). Since dA ≥ 1 and dB ≥ 2,
we have (dB − 1)(dA (dB − 2) + 2) ≥ 2(dB − 1) > 0, proving strict improvement over g1 (dA , dB ) for
every finite (dA , dB ).
13


3.4

Explicit Universal ICO Dual Witness (Lower Bound and Qubit-Output
Exactness)

By Lemma 2.1, entrywise conjugation averaging, and Theorem 1.2(a), every feasible 2-slot virtual ICO
decomposition can be replaced by a G2 -invariant real symmetric decomposition C± = ρdA ,dB (c± ) with
the same overhead (so an invariant real symmetric optimizer exists), where c± ∈ R18 are supported
on active blocks and satisfy c± ⪰A 0, Ccaus c± = 0, and ΨdA ,dB (c+ − c− ) = ΨdA ,dB (cprim
− cprim
− ). Let
+
t ∈ Q[dA , dB ]18 be the trace-normalization vector ⟨t, c⟩ = γ, Mact ∈ Q[dA , dB ]13×18 the canonicaldiagram matrix, and Ccaus ∈ Q[dA , dB ]4×18 the four MS = 0 causality rows. On the two 2 × 2 blocks,
P
the Frobenius pairing ⟨s, c⟩ = 17
k=0 sk ck reads
"

s00 c00 + soff coff + s11 c11 = Tr

s00
soff /2
soff /2 s11

!

c00
coff

coff
c11

!#

,

so dual cone membership s ⪰∗A 0 means all 12 scalar entries are nonnegative and both 2 × 2 matrices
with off-diagonal entry soff /2 are positive semidefinite. Suppose (y, z+ , z− ) ∈ R13 × R4 × R4 satisfies
BOTH dual slack positivity
T
T
s+ := t − Mact
y − Ccaus
z+ ⪰∗A 0,

T
T
s− := t + Mact
y − Ccaus
z− ⪰∗A 0

(36)

T y)|
AND small-dimension kernel annihilation (Mact
ker(ρd ,d ) = 0. Then by Lemma 3.1, since
A

B

T
(c+ − c− ) − (cprim
− cprim
− ) ∈ ker(ΨdA ,dB ) = ker(Mact ) + ker(ρdA ,dB ), we have ⟨Mact y, c+ − c− ⟩ =
+
T y, cprim − cprim ⟩ = ⟨y, y ⟩, and hence for every d ≥ 1, d ≥ 2 (including d ∈ {1, 2} and
⟨Mact
act
A
B
A
−
+
dB = 2):
γ+ + γ− = ⟨t, c+ + c− ⟩ = ⟨y, yact ⟩ + ⟨s+ , c+ ⟩ + ⟨s− , c− ⟩ ≥ ⟨y, yact ⟩.

Proposition 3.4 (Universal Closed-Form ICO Dual Witness). Set D1 := 2d2B + 1. For every dA ≥ 1
and dB ≥ 2, the explicit rational dual witness (y, z+ , z− ) stated in full in Appendix A (and encoded
in dual_witness_exact of verify_zero_float.py, certificate C03) achieves dual objective
⟨y, yact ⟩ =

2(d2B − 1)
3dB
dA + 2
,
3dB
2dB + 1

(37)

T y)|
satisfies (Mact
ker(ρdA ,dB ) = 0 identically at dA = 1, dA = 2, and dB = 2, and produces the exact
completely factored dual slacks s+ , s− listed in Table 3. All 36 entries satisfy s+ , s− ⪰∗A 0 for every
dA ≥ 1, dB ≥ 2.

Proof. All 36 factored dual slack identities of Table 3, the dual objective (37), and the smallT y)|
dimension kernel annihilation (Mact
ker(ρdA ,dB ) = 0 at dA = 1, dA = 2, and dB = 2 are certified
identically as bivariate polynomial equations in Q[dA , dB ] by the pure-stdlib ring engine Poly2 in
scripts/verify_zero_float.py (certificate C03; note also that the prefactors (d2A − 1), (dA −
2)(dA − 1), and (dB − 2) automatically annihilate every inactive Wedderburn block in Table 3).
Nonnegativity of every scalar block and every diagonal entry of the 2 × 2 blocks in Table 3 for all
integers dA ≥ 1, dB ≥ 2 follows by inspection once we check the two non-linear polynomial factors
P3 and P4 :
P3 (dB ) = 2d3B + dB (17dB − 8) + 4 > 0

(dB ≥ 2),
2
2
3
P4 (dB ) = 2dB (dB − 2) + dB + dB (19dB − 8) + 4 > 0

(dB ≥ 2).

Each of the four 2 × 2 dual blocks has determinant zero and nonnegative diagonal entries (note
that off-diagonal entries can be negative while the 2 × 2 matrix remains PSD), hence is positive
semidefinite of rank at most 1 (vanishing identically at dA = 1, and formalized in Lean 4 theorems
dual_blockE_plus_rank1_det through dual_A0_quartic_pos).

14


Table 3: Complete closed-form factored dual slack entries s+ , s− of the universal ICO dual witness
(Proposition 3.4), with D1 = 2d2B + 1, P3 (dB ) = 2d3B + 17d2B − 8dB + 4, and P4 (dB ) = 2d4B − 7d3B +
s
s /2 
27d2B − 8dB + 4. For each 2 × 2 block, the matrix shown is soff00/2 off
, every one of which is positive
s11
semidefinite of rank at most 1 (rank 0 on the M -row when dA = 1).
Block

Dual Slack s+

Dual Slack s−

(T0 , T0 )

0

(T0 , M0 )

(dA +1)(dA +2)(dB −1)(dB +1)(dB +2)(2dB −1)
9dB D1

(dA +1)(dA +2)(dB +1)(dB +2)2 (2dB −1)
18dB D1

(T0 , M1 )

0

0
(dA +1)(dA +2)(dB −2)(dB −1)(dB +1)(2dB +1)
9dB D1

2

(M0 , T0 )

(dA +1)(dA +2)(dB −2) (dB −1)(2dB +1)
18dB D1
(d2
A −1)(dB −1)(dB +2)(2dB −1)
9D1

(M1 , T0 )

0

Block E

(d2
A −1)(dB −1)(2dB −1)
9dB D1

Block O

2
(d2
A −1)(dB −1)(dB +1) (2dB +1)
9dB D1

(M1 , A0 )

(d2
A −1)(dB −2)(dB −1)(2dB −1)
9D1

(M0 , A0 )

0

(T0 , A0 )

(A0 , T0 )
(A0 , M1 )


0
0

(dB − 1)2

−(d2B − 1)

−(d2B − 1)

(dB + 1)2


1

−1

−1

1


(A0 , M0 )

0
0

2
(d2
A −1)(dB −1) (dB +1)(2dB −1)
9dB D1

(d2
A −1)(dB +1)(2dB +1)
9dB D1


1

1


1

1

(dB + 1)2

d2B − 1

d2B − 1

(dB − 1)2


0
(d2
A −1)(dB −2)(dB +1)(2dB +1)
9D1

(dA −2)(dA −1)(dB −1)P3 (dB )
18dB D1
(dA −2)(dA −1)(dB −2)(dB −1)2 (2dB −1)
9dB D1

(A0 , A0 )


(d2
A −1)(dB +1)(dB +2)(2dB +1)
9D1

0
4(dA −2)(dA −1)
3(dB +2)
(dA −2)(dA −1)(dB −1)2 P3 (dB )
9dB (dB +2)D1
(dA −2)(dA −1)(dB −2)P4 (dB )
18dB (dB +2)D1

Table 4: Benchmark comparison of g1 (dA , dB ) against the proved rational sandwich of Theorem 1.2(b,c) and reduced-cone numerical SDP benchmarks (interior-point primal-dual tolerance
10−13 , for illustration alongside the exact proved bounds).
(dA , dB )

g1 (dA , dB )

Rational Lower Bd.

Numerical SDP Bench.

Rational Upper Bd.

Gap ∆2 (dB )

(2, 2)
(3, 2)
(2, 3)
(3, 3)
(4, 4)

3
4
5
7
13

8/3 ≈ 2.666667
11/3 ≈ 3.666667
689/171 ≈ 4.029240
331/57 ≈ 5.807018
114/11 ≈ 10.363636

8/3 ≈ 2.666667
11/3 ≈ 3.666667
4.032251
5.808694
10.367077

8/3 ≈ 2.666667
11/3 ≈ 3.666667
37/9 ≈ 4.111111
53/9 ≈ 5.888889
21/2 = 10.500000

0
0
14/171 ≈ 0.0819
14/171 ≈ 0.0819
3/22 ≈ 0.1364

Finally, subtracting (37) from (35) cancels the dA -linear term identically and leaves
∆2 (dB ) =

(dB − 2)(dB − 1)(2dB + 1)
(dB + 2)(2d2B + 1) − 9d2B
=
.
2
3dB (2dB + 1)
3dB (2d2B + 1)

Since dB (2d2B + 1) − (dB − 2)(dB − 1)(2dB + 1) = 5d2B − 2 > 0 for all dB ≥ 2 (Lean 4 sandwich_gap_
lt_one_third), we have 0 ≤ ∆2 (dB ) < 1/3 pointwise for every finite dB ≥ 2 with supdB ≥2 ∆2 (dB ) =
1/3, and ∆2 (2) = 0 gives g2ICO (dA , 2) = g2par (dA , 2) = dA + 23 identically (exact complementary
slackness between Tables 2 and 3 at dB = 2). This completes the proof of Theorem 1.2.
Table 4 illustrates how tight the closed-form dual witness is: at (2, 3), (3, 3), and (4, 4), the
proved analytical lower bound lies within 0.004 of the numerical SDP benchmark.

4

Asymptotic Collapse to Unity: Proof of Theorem 1.1

We now prove that limn→∞ gnpar (dA , dB ) = 1 for every dA ≥ 1, dB ≥ 2 via a completely self-contained
construction that requires zero external asymptotic citations. The architecture partitions n = N k
parallel queries into N independent blocks of k queries each. On each block of k queries, we prepare
15


D (D = d d ) and apply a physical Jucysk copies of the Choi state τN = (id ⊗N )(ϕ+
A B
A ) on C
T mixed
Murphy state-transposition channel (Lemma 4.1) to obtain an approximate copy of τN ∗ = τN
with white noise. We then feed the resulting N output states into standard N -port teleportation
(PBT) to simulate N ∗ , using an exact channel-linearity identity (Lemma 4.3) and an elementary
Cauchy-Schwarz bound on the PBT fidelity (Lemma 4.2) to isolate the two residual noise terms (a
state-preparation channel N (IA /dA )T and the completely depolarizing channel Ddep ), both of which
are cancelled cleanly by parallel virtual subtraction.

4.1

Lemma 4.1: Self-Contained Jucys-Murphy Physical State Transposition

Let D ≥ 2 and k ≥ 1. On (CD )⊗(k+1) (registers 1, . . . , k as inputs and register 0 as output), define
the (k + 1)-st Jucys-Murphy element of C[Sk+1 ] by
Jk+1 :=

k
X

(38)

P(0,j) ,

j=1

where P(0,j) swaps register 0 with register j.
Lemma 4.1 (Physical State Transposition for All k ≥ 1, D ≥ 2). For every D ≥ 2 and every k ≥ 1,
the operator
Jk+1 + (D − 1) ID⊗(k+1)
(k,D)
Cphys :=
(39)
k + D(D − 1)
is the Choi matrix of a CPTP map Eak : L (CD )⊗k → L(CD ) acting on every density matrix
σ ∈ D(CD ) by
ID
k
Eak (σ ⊗k ) = ak σ T + (1 − ak )
,
ak :=
.
(40)
D
k + D(D − 1)


Proof. By classical Jucys-Murphy theory (see, e.g., [17, 18]), Jk+1 is diagonal in the Gelfand-Tsetlin
basis of (CD )⊗(k+1) indexed by pairs of Young diagrams (µ ⊢ k, λ = µ + □ ⊢ k + 1) with ℓ(λ) ≤ D,
and its eigenvalue on the (µ, λ)-isotypic sector is the box content c(λ/µ) = j −i of the cell (i, j) = λ\µ.
Because ℓ(λ) ≤ D, every added box lies in row i ≤ D and column j ≥ 1, so c(λ/µ) = j − i ≥ 1 − D.
Therefore
Jk+1 + (D − 1)ID⊗(k+1) ⪰ 0,
(k,D)

proving Cphys ⪰ 0 for every k ≥ 1 (note that while the exact minimum eigenvalue of Jk+1
k
is − min(k, D − 1), so ak = k+D(D−1)
is conservative for k < D − 1 compared to the optimal
visibility of [2], Theorem 3, this single closed-form expression suffices uniformly for all k ≥ 1 and is
asymptotically optimal as k → ∞).
Next, tracing out the output register 0 gives Tr0 (P(0,j) ) = ID⊗k for each j = 1, . . . , k and
Tr0 (ID⊗(k+1) ) = D ID⊗k , hence
(k,D) 

Tr0 Cphys

=

k + D(D − 1)
I ⊗k = ID⊗k ,
k + D(D − 1) D
 (k,D)

so Eak is CPTP. Finally, via the link product Eak (X) = Tr1...k Cphys (I0 ⊗ X T ) on X = σ ⊗k , we


have Tr1...k P(0,j) (I0 ⊗ (σ T )⊗k ) = σ T for each j = 1, . . . , k and Tr1...k ID⊗(k+1) (I0 ⊗ (σ T )⊗k ) = ID ,
yielding
k σ T + (D − 1) ID
k
D(D − 1) ID
Eak (σ ⊗k ) =
=
σT +
.
k + D(D − 1)
k + D(D − 1)
k + D(D − 1) D

4.2


Lemma 4.2: Self-Contained Cauchy-Schwarz Bound for Standard N -Port
PBT

Recall standard N -port-based teleportation (PBT) [11, 12] on HA = CdA (dA ≥ 2; for dA = 1,
Theorem 1.1 already follows trivially from Theorem 1.3). Alice holds an input register A0 together
16


with N port registers A1 , . . . , AN , while Bob holds N registers B1 , . . . , BN sharing N copies of ϕ+
Aj Bj .
Define the N PBT signal operators on A0 A1 . . . AN :
σj := ϕ+
A0 Aj ⊗


I
dA

⊗(N −1)

(j = 1, . . . , N ),

ρ̄ :=

A\j

N
X

σj .

j=1

Alice measures the pretty-good measurement (PGM) POVM {Ej }N
j=1 on A0 A1 . . . AN given by
1
Πker ρ̄ ,
N

Ej := ρ̄−1/2 σj ρ̄−1/2 +

(41)

where ρ̄−1/2 is the Moore-Penrose pseudoinverse on supp(ρ̄) and Πker ρ̄ projects onto ker(ρ̄), sends
the classical outcome j ∈ {1, . . . , N } to Bob, and Bob outputs register Bj while discarding B\j . By
U (dA )-covariance of ϕ+ , the resulting quantum channel ΛPBT,N : L(HA ) → L(HA ) is an isotropic
depolarizing channel:
ΛPBT,N (X) = pN X + (1 − pN ) Tr(X)

IA
dA

∀X ∈ L(HA ),

pN =

d2A FN − 1
,
d2A − 1

(42)

where FN = ⟨ϕ+ |(id ⊗ΛPBT,N )(ϕ+ )|ϕ+ ⟩ is the entanglement fidelity [12].
Lemma 4.2 (Self-Contained Cauchy-Schwarz PBT Lower Bound [6]). For every dA ≥ 2 and every
N ≥ 2, the standard N -port PBT entanglement fidelity and depolarizing visibility satisfy
FN ≥

N
,
N + d2A − 1

N −1
> 0.
N + d2A − 1

pN ≥

(43)

Proof. A direct computation of the entanglement fidelity of the PGM (41) (see [12, 13]) gives
FN =

N
N

1 X
1 X
−1/2
−1/2 
=
Tr
σ
ρ̄
σ
ρ̄
Tr Xj2 ,
j
j
2
2
dA j=1
dA j=1

(44)

where we define Hermitian positive semidefinite operators on supp(ρ̄) by
1/2

Xj := ρ̄−1/4 σj ρ̄−1/4 ,

Yj := ρ̄1/4 σj ρ̄1/4

(j = 1, . . . , N ).

3/2

1/2

Observe that Tr(Xj Yj ) = Tr(σj ). Moreover, setting A := ρ̄1/2 and Bj := σj (both Hermitian
positive semidefinite), cyclicity of the trace and the commutator identity Tr(A2 Bj2 ) − Tr(ABj ABj ) =
1
2
2 ∥[A, Bj ]∥2 ≥ 0 give

1
Tr(Yj2 ) = Tr ABj ABj = Tr(A2 Bj2 ) − ∥[A, Bj ]∥22 ≤ Tr(ρ̄σj ).
2

Applying the Hilbert-Schmidt Cauchy-Schwarz inequality to each j and then the scalar CauchySchwarz inequality across j = 1, . . . , N yields


N
X



2



3/2

Tr(σj ) = 

j=1

N
X

2



Tr(Xj Yj ) ≤ 

j=1

N
X



Tr(Xj2 ) 

j=1

N
X



Tr(Yj2 ) ≤ d2A FN Tr(ρ̄2 ).


(45)

j=1

−1
Both traces in (45) evaluate in closed form without representation theory. Since σj is a rank-dN
A
−(N −1)
−(N −1)
projector scaled by dA
(as ϕ+
.
A0 Aj is rank 1), every nonzero eigenvalue of σj equals dA
Hence:
−(N −1) 3/2

3/2

−1
• Tr(σj ) = dN
· dA
A

−2(N −1)

−1
• Tr(σj2 ) = dN
· dA
A

−(N −1)/2

= dA

, so

−(N −1)

for each j;

= dA

17


3/2 2
−(N −1)
N
Tr(σ
)
= N 2 dA
;
j=1
j

P


−2(N −1)

• for j =
̸ ℓ, Tr(σj σℓ ) = dA
−(N +1)

dA

−2(N −1)

N −2
+
Tr (ϕ+
= dA
A0 Aj ⊗ IAℓ )(IAj ⊗ ϕA0 Aℓ ) · dA


N −2
· d−1
=
A · dA

−2
−1
+
, where we used TrA0 (ϕ+
A0 Aj ϕA0 Aℓ ) = dA FAj Aℓ whose trace is dA .

Summing over all N diagonal and N (N − 1) off-diagonal pairs gives
−(N −1)

Tr(ρ̄2 ) = N dA

−(N +1)

+ N (N − 1)dA

−(N +1)

= N dA

(N + d2A − 1).

Substituting into (45) yields
−(N −1)

FN ≥

N 2 dA

=

−(N +1)
d2A · N dA
(N + d2A − 1)

N
.
N + d2A − 1

Finally, substituting into (42) gives
pN =

4.3

N −1
d2A FN − 1
d2A N − (N + d2A − 1)
=
≥
.
2
2
2
dA − 1
(dA − 1)(N + dA − 1)
N + d2A − 1

Lemma 4.3: Exact Channel Linearity of N -Port PBT on Choi States

The next structural observation is the linchpin connecting state-level PBT to exact channel-level
simulation: the PBT measurement acts solely on Alice’s registers A0 A1 . . . AN , and therefore
commutes identically with any channel applied on Bob’s registers B1 . . . BN .
Lemma 4.3 (Exact Channel Linearity of N -Port PBT). Let dA ≥ 2, N ≥ 2, and let M : L(HA ) →
L(HB ) be any CPTP channel with normalized Choi state τM = (idA ⊗M)(ϕ+
A ). If Alice and Bob
⊗N
execute standard N -port PBT using the N -copy resource state τM
on (A1 B1 ) . . . (AN BN ) instead
⊗N , then the induced channel PBT (τ ⊗N ) : L(H ) → L(H ) satisfies
of (ϕ+
N M
A
B
A)
⊗N 
PBTN τM
(X) = pN M(X) + (1 − pN ) Tr(X) M


IA
dA


for all X ∈ L(HA ),

(46)

with the exact same scalar pN from (42) independent of M.
⊗N
⊗N . On outcome j ∈ {1, . . . , N }, Alice’s POVM
= (idA1 ...AN ⊗M⊗N ) (ϕ+
Proof. Write τM
A)
element Ej acts only on A0 A1 . . . AN and Bob discards B\j and outputs Bj . Because M is tracepreserving (Tr ◦M = Tr), discarding B\j eliminates M on every port ℓ =
̸ j and pulls the remaining
copy of M on port j strictly outside the measurement and trace:


⊗N
PBTN τM
(X) =


N
X

h

TrA0 A1 ...AN B\j (Ej ⊗ IB1 ...BN ) XA0 ⊗ (id ⊗M)⊗N ((ϕ+ )⊗N )

i

j=1



= M

N
X


i

TrA0 A1 ...AN B\j (Ej ⊗ IB1 ...BN ) XA0 ⊗ (ϕ+ )⊗N 
h

j=1

IA
= M ΛPBT,N (X) = pN M(X) + (1 − pN ) Tr(X) M
.
dA


4.4


Assembly of the Parallel (N k)-Slot Virtual Comb (Proof of Theorem 1.1)

Fix dA ≥ 1, dB ≥ 2, D = dA dB , N ≥ 2, and k ≥ 1. If dA = 1, Theorem 1.3(b) directly gives
2⌊d2 /4⌋

gn (1, dB ) ≤ 1 + Bn , which is strictly stronger than (5). Assume now dA ≥ 2. Given N k parallel
slots of an unknown channel N ∈ CPTP(A → B), we define three parallel supermaps:
main ∈ Par
1. Main physical comb CN,k
N k (1): Partition the N k slots into N blocks of k slots
+
each. On every slot, input half of ϕA to prepare k copies of τN per block. Apply the physical

18


Jucys-Murphy map Eak of Lemma 4.1 (with dimension D = dA dB ) independently to each block
of k Choi states. By (40) and (20), each block outputs the exact normalized Choi state
⊗k
T
Eak τN
= ak τN
+ (1 − ak )


IAB
= τMN ,
dA dB

where MN := ak N ∗ + (1 − ak ) Ddep is a CPTP channel (since τDdep = IAB /(dA dB )). Now
⊗N
feed the N identical Choi states τM
into standard N -port PBT. By Lemma 4.3, the overall
N
physical (N k)-slot parallel comb acts on every N ∈ CPTP(A → B) as
main
CN,k
(N ⊗N k )(X) = pN MN (X) + (1 − pN ) Tr(X) MN
∗

= pN ak N (X) + (1 − pN )ak N
∗

∗


Crucially, N ∗ (IA /dA ) = N ((IA /dA )∗ ) = N (IA /dA )
output state σN := N (IA /dA ) ∈ D(CdB ).


IA
dA


IA
IB
Tr(X) + (1 − ak )
Tr(X).
dA
dB


T

(47)

is simply the transpose of the single

2. Parallel virtual state-transposition comb TeNprep
k : Input IA /dA into all N k parallel slots
⊗N k
of N to obtain σN
, then apply the optimal (N k)-copy virtual state-transposition map
st T − γ st T
st
st
of Theorem 1.3 (with decomposition γ+
+
− − satisfying γ+ + γ− = gN k (1, dB ) and
st
st
γ+ − γ− = 1). This yields an (N k)-slot parallel virtual comb outputting the replacement
T Tr(ρ) = N ∗ (I /d ) Tr(ρ) with overhead g
channel ρ 7→ σN
A A
N k (1, dB ) ≤ 1 +

2⌊d2B /4⌋
Nk .

3. Constant depolarizing comb Cdep ∈ ParN k (1): Discards all slots and outputs Ddep (ρ) =
IB
dB Tr(ρ).
Solving (47) for N ∗ gives the exact linear decomposition
N∗ =

1 − pN e prep ⊗N k
1
1 − ak
main
CN,k
(N ⊗N k ) −
Cdep (N ⊗N k ).
TN k (N
)−
p N ak
pN
p N ak

(48)

1−ak
N
Notice that the coefficients sum to pN1ak − 1−p
pN − pN ak = 1, and grouping positive and negative
physical terms gives a valid (N k)-slot parallel virtual comb with total sampling overhead

1
1 − pN
1 − ak
+
gN k (1, dB ) +
p N ak
pN
pN ak
2 − ak 1
1 − pN
=
·
+
gN k (1, dB ).
ak
pN
pN

par
gN
k (dA , dB ) ≤

(49)

k+2D(D−1)
N −1
k
By Lemma 4.1, 2−a
. By Lemma 4.2, pN ≥ N +d
2 −1 > 0, so
ak =
k
A

1
≤
pN

N + d2A − 1
N −1

,

1 − pN
1
d2A
=
−1≤
.
pN
pN
N −1
2⌊d2 /4⌋

Substituting these two bounds together with gN k (1, dB ) ≤ 1 + NBk (proved independently in
par
Section 5 below without circularity) into (49) produces (5). For any n ≥ N k, monotonicity gnpar ≤ gN
k
√
2
holds by discarding n − N k unused slots. Finally, for all n ≥ 4dB , choose N = ⌊ n/dB ⌋ ≥ 2 and
√
√
√
√
k = ⌊n/N ⌋. Since N ≤ n/dB implies n/N ≥ dB n ≥ 2d2B ≥ 8, we have k > dB n − 1 ≥ 78 dB n
√
and N − 1 ≥ 12 N ≥ 41 n/dB . Hence
2D(D − 1)
16d2A dB
√ ,
≤
k
7 n

d2A
4d2A dB
≤ √
,
N −1
n
d2

A
and for all n ≥ 4d4A d2B the product cross-term 2D(D−1)
· N −1
= O(d4A d2B /n) is bounded by
k
√
O(d2A dB / n), establishing (6) (and in particular limn→∞ gnpar (dA , dB ) = 1 for every fixed dA ≥
1, dB ≥ 2) and completing the proof of Theorem 1.1.

19


5

Exact State-Preparation Law, Mixed-State Phase Transitions,
and Universal Lower Bound

We now set dA = 1 and dB = d ≥ 2, where a channel N ∈ CPTP(C → Cd ) is identified with a
density matrix ρ ∈ D(Cd ), and channel conjugation is virtual state transposition ρ⊗n 7→ ρT . All
proofs in this section are completely independent of Section 4, eliminating any circularity in our use
of (15) inside (49).

5.1

Weyl Polarization Uniqueness and Exact Schur-Weyl Minimax Formula

By Lemma 2.1 at dA = 1, an optimal n-copy virtual state-transposition map is given by a pair of Gn S
invariant Choi operators C+ , C− ∈ EndU (d) ((Cd )⊗(n+1) ) n satisfying C± ⪰ 0, Tr0 (C± ) = γ± I(Cd )⊗n ,
and
h
i
Tr1...n (C+ − C− ) I0 ⊗ (ρT )⊗n = ρT
∀ρ ∈ D(Cd ).
(50)
Notice that the n-copy Jucys-Murphy operator n1 Jn+1 = n1
Tr1...n

h1

n

Jn+1 I0 ⊗ (ρT )⊗n

A crucial fact is that on EndU (d) ((Cd )⊗(n+1) )
with zero null space.

Sn

i

=

j=1 P(0,j) already satisfies (50):

Pn

n
1X
ρT = ρT .
n j=1

, the difference C+ − C− is uniquely determined
S

Lemma 5.1 (Weyl Polarization Uniqueness). If X ∈ EndU (d) ((Cd )⊗(n+1) ) n satisfies Tr1...n X(I0 ⊗

ρ⊗n ) = 0 for all ρ ∈ D(Cd ), then X = 0. Consequently, every Gn -invariant virtual statetransposition decomposition satisfies
C+ − C− =

1
Jn+1
n


identically on (Cd )⊗(n+1) .

(51)

Proof. Consider the homogeneous degree-n polynomial map P (A) := Tr1...n X(I0 ⊗ A⊗n ) on
L(Cd ). For every strictly positive definite Hermitian matrix H ≻ 0, ρ = H/ Tr(H) ∈ D(Cd ), so
P (H) = (Tr H)n P (ρ) = 0. Since the cone of positive definite Hermitian matrices is a non-empty open
subset of the real vector space Herm(Cd ) (whose complexification is L(Cd )), the polynomial P (A)
vanishes identically on L(Cd ). Polarizing P (t1 A1 + · · · + tn An ) = 0 and extracting the coefficient of
t1 t2 · · · tn gives


X

Tr1...n X(I0 ⊗ Aπ(1) ⊗ · · · ⊗ Aπ(n) ) = 0


∀A1 , . . . , An ∈ L(Cd ).

π∈Sn

Because X is Sn -invariant (commutes
with I0 ⊗ Pπ for all π ∈ Sn ), all n! terms in the sum are equal.

Hence Tr1...n X(I0 ⊗ A1 ⊗· · · ⊗ An ) = 0 for all A1, . . . , An ∈ L(Cd ). Taking the inner product with
any A0 ∈ L(Cd ) gives Tr X(A0 ⊗ A1 ⊗ · · · ⊗ An ) = 0 for all product operators, whence X = 0.
Applying this to X = (C+ − C− ) − n1 Jn+1 proves (51).
L
Proof of (12) in Theorem 1.3. Decompose (Cd )⊗n ∼
= µ⊢n, ℓ(µ)≤d Uµ ⊗ Vµ under U (d) × Sn , where
Uµ is the irreducible U (d)-module and Vµ is the Specht Sn -module. Tensoring with register 0
L
branches each Uµ by Pieri’s rule into multiplicity-free irreducibles Uµ ⊗ Cd ∼
= λ=µ+□, ℓ(λ)≤d Uλ , so
S

the algebra EndU (d) ((Cd )⊗(n+1) ) n is abelian (multiplicity-free) and spanned by the orthogonal
minimal projections Πµ→λ onto Uλ ⊗ Vµ for all valid pairs (µ ⊢ n, λ = µ + □, ℓ(λ) ≤ d).
P
−
+
1
By Lemma 5.1, any Gn -invariant C± = µ,λ c±
µ,λ Πµ→λ ⪰ 0 must satisfy cµ,λ − cµ,λ = n c(λ/µ)
−
1
1
on every sector (µ, λ). Writing c+
µ,λ = n c(λ/µ)+ + tµ,λ and cµ,λ = n c(λ/µ)− + tµ,λ with slack
tµ,λ ≥ 0 (where x+ = max(x, 0), x− = max(−x, 0)), the partial trace over register 0 maps Πµ→λ to

20


dim Uλ
d ⊗n (by Schur’s lemma on U ⊗V and equality of traces Tr(Π
µ
µ
µ→λ ) = dim Uλ dim Vµ ).
dim Uµ Πµ on (C )

Therefore the trace-preserving constraint Tr0 (C− ) = γ− I reads
X
1
dim Uλ
= γ−
Sd (µ) +
tµ,λ
n
dim
U
µ
λ=µ+□

∀µ ⊢ n, ℓ(µ) ≤ d,

(52)

dim Uλ
where Sd (µ) = λ=µ+□, c(λ/µ)<0 (−c(λ/µ)) dim
Uµ . Since tµ,λ ≥ 0 can be chosen independently on
1
each µ-sector to pad n Sd (µ) up to any common constant γ− ≥ maxµ n1 Sd (µ), the exact minimum is
∗ = 1 max
∗
γ−
µ⊢n,ℓ(µ)≤d Sd (µ), giving gn (1, d) = 1 + 2γ− and establishing (12).
n

P

5.2

Exact Small-d and Small-n Laws (Proof of Theorem 1.3(a))

We recall the Weyl dimension formula for µ = (µ1 , . . . , µd ) (µ1 ≥ · · · ≥ µd ≥ 0): setting shifted row
lengths ℓr := µr + d − r (ℓ1 > ℓ2 > · · · > ℓd ≥ 0),
dim Uµ =

ℓi − ℓj
,
j−i
1≤i<j≤d
Y

wr (µ) :=

d
Y
dim Uµ+er
ℓr + 1 − ℓj
=
,
dim Uµ
ℓr − ℓj
j=1

(53)

j̸=r

where the product for wr (µ) automatically vanishes whenever row r is not addable (since µr−1 =
µr ⇐⇒ ℓr−1 = ℓr + 1). Moreover, the content of an addable box in row r is
cr := (µr + 1) − r = ℓr − (d − 1),

(54)

so cr < 0 ⇐⇒ ℓr ≤ d − 2.
Exact evaluation for µ = (n) (pure-state sector). For the single-row diagram µ = (n, 0, . . . , 0),
the only addable row with negative content is row r = 2 (c2 = −1, λ = (n, 1, 0, . . . , 0)). By (53),
ℓ1 = n + d − 1 and ℓj = d − j for j ≥ 2, so
d
(d − 2) + 1 − (d − j)
n
(d − 2) + 1 − (n + d − 1) Y
=
· (d − 1),
w2 ((n)) =
(d − 2) − (n + d − 1) j=3 (d − 2) − (d − j)
n+1

giving Sd ((n)) = n(d−1)
n+1 and hence the universal pure-state lower bound
gn (1, d) ≥ 1 +

2
2(d − 1)
Sd ((n)) = 1 +
n
n+1

for all n ≥ 1, d ≥ 2.

(55)

Case d = 2. For µ = (µ1 , µ2 ) with µ1 + µ2 = n, c1 = µ1 ≥ 0 and c2 = µ2 − 1 is negative if and
n
2
only if µ2 = 0, i.e., µ = (n). Thus maxµ S2 (µ) = S2 ((n)) = n+1
, proving gn (1, 2) = 1 + n+1
.
Case d = 3. Let µ = (µ1 , µ2 , µ3 ) with µ1 + µ2 + µ3 = n. Since c1 = µ1 ≥ 0, if µ2 = 0 then
2n
µ = (n, 0, 0) gives S3 ((n)) = n+1
. If µ2 ≥ 1, then c2 = µ2 − 1 ≥ 0, so only row 3 can contribute with
c3 = µ3 − 2 < 0, leaving three subcases:
1 +1)µ2
• µ3 = 0, µ1 ≥ µ2 ≥ 1, µ1 + µ2 = n: then c3 = −2 and S3 (µ) = 2 (µ1(µ+2)(µ
. Direct subtraction
2 +1)
gives

2 µ21 + µ1 µ2 + µ22 + 2µ1 + µ2
2n
− S3 (µ) =
> 0.
n+1
(n + 1)(µ1 + 2)(µ2 + 1)

• µ3 = 1: if µ2 = 1, then row 3 is not addable and S3 (µ) = 0; if µ1 ≥ µ2 ≥ 2, then n =
2n
2 −1)
µ1 + µ2 + 1 ≥ 5, c3 = −1, and S3 (µ) = µ(µ11(µ+1)µ
< 1 < 53 ≤ n+1
.
2
• µ3 ≥ 2: then c1 , c2 , c3 ≥ 0, so no addable row has negative content and S3 (µ) = 0.
4
Hence µ = (n) maximizes S3 (µ) for every n ≥ 1, proving gn (1, 3) = 1 + n+1
(the two-row scalar
comparison is formalized in Lean 4 theorem state_d3_pure_dominance).

21


Small n ∈ {1, 2, 3, 4} and the n = 4 bifurcation at d = 7. Restricting to partitions with
ℓ(µ) ≤ d: for n = 1, only µ = (1) exists, giving g1 (1, d) = d. For n = 2, the two partitions are (2)
(Sd = 2(d−1)
) and (1, 1) (Sd = 2(d−2)
< 2(d−1)
), giving g2 (1, d) = 2d+1
3
3
3
3 . For n = 3, the partitions
with ℓ(µ) ≤ d give
Sd ((3)) =

3(d − 1)
,
4

3(d − 2)
,
4

Sd ((2, 1)) =

Sd ((1, 1, 1)) =

3(d − 3)
(d ≥ 3),
4

and 3(d−1)
strictly dominates for all d ≥ 2 (scalar inequality formalized in Lean 4 state_n3_
4
pure_dominance), giving g3 (1, d) = d+1
2 . For n = 4, evaluating (53) on all partitions of 4 with
ℓ(µ) ≤ d yields
Sd ((4)) =

4(d − 1)
,
5

Sd ((3, 1)) =

4(d − 2)
,
5

Sd ((2, 2)) = d − 2,

while Sd ((2, 1, 1)) = 4(d−3)
(d ≥ 3) and Sd ((1, 1, 1, 1)) = 4(d−4)
(d ≥ 4) are strictly smaller.
5
5
4(d−1)
Comparing Sd ((2, 2)) = d − 2 against Sd ((4)) = 5 gives
(d − 2) −

4(d − 1)
d−6
=
,
5
5

which is ≤ 0 for 2 ≤ d ≤ 6 and strictly positive for all d ≥ 7 (Lean 4 theorems state_n4_phase_
transition_below and state_n4_phase_transition_above). Hence g4 (1, d) = 2d+3
5 for 2 ≤ d ≤ 6
d
and g4 (1, d) = 2 for d ≥ 7, completing Theorem 1.3(a).

5.3

Sharp Rational-Function Residue Proof and Mixed-State Phase Transitions

We now prove Theorem 1.3(b,c) via an elementary complex-analytic residue calculation.
Proof of Theorem 1.3(b,c). Fix any partition µ ⊢ n with ℓ(µ) ≤ d and shifted row lengths ℓ1 > ℓ2 >
· · · > ℓd ≥ 0. Consider the rational function
F (z) :=

d
Y
z − ℓj + 1
j=1

z − ℓj

.

Because the poles ℓ1 , . . . , ℓd are distinct and every non-addable row r (ℓr−1 = ℓr + 1) produces a
removable singularity with zero residue, (53) says precisely that wr (µ) = Resz=ℓr F (z) for every
r ∈ {1, . . . , d}. (Equivalently, the moment identities below follow directly from partial-fraction
expansion of gB (z) and coefficient comparison at z = ∞.) Partition {1, . . . , d} = A ⊔ B according to
the sign of the content cr = ℓr − (d − 1):
A := {r : ℓr ≥ d − 1},

B := {r : ℓr ≤ d − 2},

Factor F (z) = gA (z)gB (z), where gA (z) =
(B)

(B)

we have wr (µ) = gA (ℓr )wr , where wr

Q

j∈A

(B)

ℓj < ℓr ), hence wr

|A| = d − m.

Q
z−ℓj +1
z−ℓj +1
j∈B z−ℓj . For every r ∈ B,
z−ℓj and gB (z) =

:= Resz=ℓr gB (z). Observe two sign properties:

1. For every r ∈ B and j ∈ A, ℓj − ℓr ≥ 1, so
2. For every r ∈ B and j ∈ B \ {r},

m := |B|,

ℓr −ℓj +1
1
ℓr −ℓj = 1 − ℓj −ℓr ∈ [0, 1), hence 0 ≤ gA (ℓr ) ≤ 1.

ℓr +1−ℓj
ℓr −ℓj ≥ 0 (nonnegative when ℓj > ℓr , strictly positive when

≥ 0.

Because −cr = d − 1 − ℓr > 0 on B, it follows immediately that
Sd (µ) =

X
r∈B

(d − 1 − ℓr ) gA (ℓr ) wr(B) ≤

X

(d − 1 − ℓr ) wr(B) = (d − 1)

r∈B

X
r∈B

22

wr(B) −

X
r∈B

ℓr wr(B) . (56)


We evaluate both sums on the right-hand side of (56) exactly by Cauchy’s residue theorem at z = ∞.
Q
Expanding gB (z) = j∈B 1 + (z − ℓj )−1 as z → ∞ gives
m
gB (z) = 1 +
+
z

j∈B ℓj +
z2

P

m
2

+ O(z −3 ).

Therefore
!

X

wr(B) = − Resz=∞ gB (z) = m,

r∈B

m
ℓr wr(B) = − Resz=∞ zgB (z) =
ℓj +
.
2
r∈B
j∈B
X


Because {ℓj : j ∈ B} are m distinct nonnegative integers,

X

j∈B ℓj ≥ 0 + 1 + · · · + (m − 1) =

P

m
2 , so


(B)
≥2 m
r∈B ℓr wr
2 = m(m − 1). Substituting into (56) yields

P

$

Sd (µ) ≤ (d − 1)m − m(m − 1) = m(d − m) ≤

d2
4

%

(57)

(formalized in Lean 4 theorems residue_upper_bound_identity and residue_amgm_bound). Inserting (57) into (12) proves (15) for every n ≥ 1 and d ≥ 2.
To prove the sharp asymptotic equality (16), set k := ⌊d/2⌋ and m := ⌈d/2⌉ = d − k, so
km = ⌊d2 /4⌋. For any n ≥ k(k − 1), let µ(n) be the balanced k-row partition with k nonzero rows of
lengths ⌊n/k⌋ or ⌈n/k⌉ and m zero rows. Then every j ∈ {1, . . . , k} has ℓj ≥ ⌊n/k⌋ + d − k ≥ d − 1
(so A = {1, . . . , k} and B = {k + 1, . . . , d}), row r = k + 1 has content ck+1 = −k and B-residue
(B)
wk+1 = m, and
gA (ℓk+1 ) =

k
Y
j=1

1
1−
ℓj − (m − 1)

!

≥

⌊n/k⌋
−−−→ 1.
⌊n/k⌋ + k n→∞

⌊n/k⌋
Hence Sd (µ(n) ) ≥ km · ⌊n/k⌋+k
→ ⌊d2 /4⌋, proving limn→∞ n(gn (1, d) − 1) = 2⌊d2 /4⌋. Comparing
against the leading asymptotic constant 2(d − 1)2 of the white-noise visibility construction in [2] gives
2
the exact improvement ratio (d−1)
, which strictly exceeds 1 for every d ≥ 3 (e.g., factor 2 at d = 3,
⌊d2 /4⌋
9/4 at d = 4, 8/3 at d = 5; Lean 4 bgsq_strict_asymptotic_improvement proves d2 < 4(d − 1)2 ,
2
i.e., 2⌊d2 /4⌋ ≤ d2 < 2(d − 1)2 for all d ≥ 3) and approaches 4 from below as d → ∞.
Finally, for part (c), for d ∈ {2, 3} we already proved in part (a) that µ = (n) maximizes Sd (µ)
for all n ≥ 1. For d ≥ 4, exhaustive exact-rational evaluation of (12) over all partitions µ ⊢ n
(ℓ(µ) ≤ d) in certificate C05 verifies that µ = (n) maximizes Sd (µ) (with no strict mixed-state
exceedance) for every n < ncrit (d) (specifically, at d = 4 the mixed-sector maxima maxµ̸=(n) S4 (µ)
5 18 21 8
32 12 5 8
, 5 , 2 , 3 , compared against pure-state values 12
for n = 4, 5, 6, 7, 8 are 2, 15
5 , 2 , 7 , 8 , 3 ), with exact
mixed-pure ties at (d, n) = (4, 8) (µ = (4, 4) gives S4 = 8/3 = S4 ((8))) and (d, n) = (6, 4) (µ = (2, 2)
gives S6 = 4 = S6 ((4))), while strict mixed-state dominance holds at n = ncrit (d):
169
• d = 4: ncrit (4) = 9, where µ = (5, 4) gives g9 (1, 4) = 105
> 58 ;
15
• d = 5: ncrit (5) = 6, where µ = (3, 3) gives g6 (1, 5) = 11
5 > 7 ;
8
• d = 6: ncrit (6) = 5, where µ = (3, 2) gives g5 (1, 6) = 203
75 > 3 ;

• d ≥ 7: by part (a), µ = (n) strictly wins for 1 ≤ n ≤ 3 while µ = (2, 2) gives g4 (1, d) = d2 > 2d+3
5
at n = 4, so ncrit (d) = 4.
To prove that strict mixed-state dominance persists for every intermediate and asymptotic n ≥ ncrit (d)
(completing the “if and only if” statement with zero gaps), evaluate the explicit two-row partition
µbal := (⌈n/2⌉, ⌊n/2⌋, 0, . . . , 0) via (53) (row 3 is the only addable negative-content row, with c3 = −2;
rows r ≥ 4 have zero length and zero Weyl weight wr = 0):

23


q
• For even n = 2q ≥ 4: µbal = (q, q) gives Sd ((q, q)) = 2(d − 2) q+2
= 2(d−2)n
n+4 , which strictly

exceeds Sd ((n)) = (d−1)n
n+1 if and only if (d − 3)n > 2d (Lean 4 two_row_even_dominance). This
holds for every even n ≥ ncrit (d) across all d ≥ 4 (namely n ≥ 10 for d = 4, n ≥ 6 for d ∈ {5, 6},
and n ≥ 4 for d ≥ 7).
(q+2)q
= 2(d−2)(n+3)(n−1)
,
• For odd n = 2q+1 ≥ 5: µbal = (q+1, q) gives Sd ((q+1, q)) = 2(d−2) (q+3)(q+1)
(n+5)(n+1)
2
which strictly exceeds Sd ((n)) = (d−1)n
n+1 if and only if (d − 3)n − (d + 3)n − 6(d − 2) > 0 (Lean
4 two_row_odd_dominance). Since this quadratic is strictly increasing for n ≥ 5 and strictly
positive at (d, n) = (4, 9), (5, 7), (6, 5) and at n = 5 for all d ≥ 7 (where it equals 14d − 78 > 0),
it holds for every odd n ≥ ncrit (d) across all d ≥ 4.

All four boundary inequalities are additionally formalized in Lean 4 (mixed_state_exceeds_
pure_d4_n9 through d7_n4).

5.4

Proof of Theorem 1.4: Universal All-n, All-Architecture Lower Bound

Proof of Theorem 1.4. Let (C+ , C− ) be any n-slot virtual ICO supermap realizing N 7→ N ∗ for
all N ∈ CPTP(A → B) with total overhead γ+ + γ− . Restrict (C+ , C− ) to constant replacement
T = I ⊗ ρT and whose
channels Nρ (X) := Tr(X) ρ (ρ ∈ D(CdB )), whose Choi operators are JN
A
ρ
∗
T
conjugate channels satisfy Nρ (X) = Tr(X) ρ . Fix any state |0⟩A ∈ HA and define the reduced
n-copy state-transposition Choi operators on (CdB )⊗(n+1) by
h

i

Ce± := TrA0 A1 ...An C± |0⟩⟨0|A0 ⊗ IA1 ...An ⊗ IB0 ...Bn .
Clearly Ce± ⪰ 0. Tracing out B0 and applying the ICO normalization (23) to arbitrary product
replacement channels Nρ1 , . . . , Nρn gives
h

T
TrB1 ...Bn TrB0 (Ce± ) ρT
1 ⊗ · · · ⊗ ρn

i

= ⟨0|γ± IA0 |0⟩ = γ±

∀ρ1 , . . . , ρn ∈ D(CdB ),

which by multilinearity (since D(CdB ) spans L(CdB )) forces TrB0 (Ce± ) = γ± IB1 ...Bn . Finally,
evaluat
T
⊗n
T
e
e
ing (24) on Nρ and projecting onto |0⟩⟨0|A0 yields TrB1 ...Bn (C+ − C− )(IB0 ⊗ (ρ ) ) = ρ for all
ρ ∈ D(CdB ). Hence (Ce+ , Ce− ) is a valid n-copy virtual state-transposition protocol on CdB with overB −1)
head γ+ + γ− . Taking the infimum over (C+ , C− ) gives gnICO (dA , dB ) ≥ gn (1, dB ) ≥ 1 + 2(dn+1
.
Figure 1 displays both the mixed-state phase transition at d = 6 (Panel (a)) and the tight linear
scaling of the two-slot sandwich compared with g1 (Panel (b)).

6

Machine Verification Architecture and Open Directions

To support independent reproducibility and make explicit the exact verification scope of each
computational artifact, we maintain a three-layer companion repository under the MIT license:
https://github.com/lluiseriksson/virtual-channel-conjugation
1. Layer 1 (Zero-Float Exact Bivariate-Polynomial Verifier): The standalone Python
script scripts/verify_zero_float.py passes a syntactic AST check AST=(0,0,0) (checking
zero floating-point literals, zero float() calls, and zero floating-point library imports), implements an exact pure-stdlib bivariate polynomial ring Poly2 over Q[dA , dB ], and produces six
JSON verification records (C01.json through C06.json plus SHA-256 MANIFEST.json): the
18-dimensional real symmetric basis of the 20-dimensional commutant, symbolic check of duplicate rows 8 and 9 plus exact rational rank 12 at (3, 3) and (5, 5) (proving generic rank 12 over
Q(dA , dB )), and symbolic Q[dA , dB ] verification of Lemma 3.1’s abstract identities RPbch = R
and Pbch R = Pbch on all 36 basis pairs (C01); universal Q[dA , dB ] verification of all 13 primal
action equations, all 8 primal causality equations, and both TP normalizations together with 30
24


n gn (1, 6) − 1


Overhead gn (dA , dB )
20

true ceiling 2⌊d2 /4⌋ = 18
18
15

single-slot g1
two-slot g2 (gap < 1/3)

g1 (dA , 4)

exact n(gn (1, 6) − 1)
10n
pure-state n+1

16

g2 (dA , 4) band

pure ceiling 2(d − 1) = 10

12

g1 (dA , 3)
g2 (dA , 3) band

10
8
ncrit (6) = 5
µ = (3, 2)

5

g1 (dA , 2)
g2 (dA , 2) = dA + 23

4

n
2

4

6

8

10

12

1

(a) State-transposition phase transition (d = 6)

2

3

4

5

6

dA

(b) Two-slot sandwich vs. single-slot g1

Figure 1: (a) Exact rescaled virtual state-transposition overhead n(gn (1, 6) − 1) from Theorem 1.3
(solid blue), showing exact coincidence with the pure-state curve 10n/(n + 1) (dotted teal) for n ≤ 4,
the mixed-state phase transition at ncrit (6) = 5 (µ = (3, 2)), and ascent beyond the pure-state ceiling
2(d − 1) = 10 toward the exact universal ceiling 2⌊d2 /4⌋ = 18. (b) Proved two-slot rational sandwich
bands (shaded envelopes with solid midlines, pointwise width ∆2 (dB ) < 1/3 for dB ∈ {3, 4}; exact
line dA + 32 at dB = 2) compared with single-slot g1 (dA , dB ) (dashed) for dB ∈ {2, 3, 4}.
finite-grid PSD checks (C02); universal Q[dA , dB ] verification of all 36 factored dual slack entries
of Table 3, the dual objective (37), and small-dimension kernel annihilation at dA = 1, dA = 2,
and dB = 2 (C03); the exact 4 × 4 ICO collapse determinant for dA ∈ {2, . . . , 12} (C04); exact
state-transposition minimax values, d = 4 mixed-sector maxima for n = 4, . . . , 8, mixed-pure
ties at (4, 8) and (6, 4), phase-transition thresholds ncrit (4..8), and two-row domination checks
through n = 20 (C05); and finite-n explicit parallel convergence evaluations (C06). GitHub
Actions CI enforces sha256sum -c SHA256SUMS against committed digests before regenerating
certificates and asserts byte-identical regeneration via git diff --exit-code certificates/.
2. Layer 2 (Independent Floating-Point Matrix pytest Suite): tests/test_suite.py
(pytest -v -W error, 27/27 passing with zero warnings, numerical tolerances 10−12 , importing the basis and coefficient generators from Layer 1 to construct full Hilbert-space operators) builds explicit d3A d3B × d3A d3B Choi matrices C+ , C− at (dA , dB ) ∈ {(2, 2), (2, 3), (3, 2)},
checking PSD eigenvalues, parallel causality, and channel conjugation on 15 random nonunital complex Kraus channels; builds explicit Jucys-Murphy Choi matrices at (D, k) ∈
{(2, 1), (2, 2), (2, 3), (3, 1), (3, 2)}; builds explicit N -port PBT PGM POVMs at (dA , N ) ∈
{(2, 2), (2, 3), (2, 4), (3, 2)} and verifies Lemma 4.2 (including the explicit commutator trace
identity Tr(A2 B 2 ) − Tr(ABAB) = 12 ∥[A, B]∥22 > 0) and Lemma 4.3 on both density matrices
and general non-unit-trace operators (including X = 0 and traceless X) across all four (dA , N )
cases; performs a full end-to-end matrix composition of the 16 × 16 Jucys-Murphy Choi matrix,
16 × 16 3-port PBT POVM matrices, and explicit 16 × 16 signed Schur-Weyl state-transposition
st , C st ) on 10 random complex qubit channels; verifies negative tamper rejection for
branches (C+
−
corrupted primal/dual PSD data and corrupted manifest digests; and checks Theorem 1.3 directly on explicit Schur-Weyl matrices (in the pure-dominant regime) plus exact Weyl-dimension
verification at the mixed-state-dominant point (n = 4, d = 7).
3. Layer 3 (Pure-Init Lean 4.36.0 Formalization of Scalar Core Obligations): lean/
VirtualConjugation.lean compiles cleanly with zero external dependencies (lake build
--wfail, zero Mathlib, zero sorry, zero Classical.choice, zero native_decide, zero grind)
and passes kernel replay (lake env leanchecker --fresh VirtualConjugation). It contains 44 theorems: 41 audited scalar polynomial and integer-inequality obligations listed in
lean/AuditAxioms.lean (36 universally quantified over Z and 5 ground threshold/specialization
25


inequalities) plus 3 positivity lemmas, all strictly within {propext, Quot.sound}. We explicitly bound its scope: Lean 4 kernel-checks the scalar polynomial cancellations, reduced 2 × 2
block determinants, ICO determinant positivity, domain-restricted polynomial positivity proofs
(P3 , P4 > 0 for integers dB ≥ 2), pointwise sandwich gap < 1/3, the d = 3 two-row scalar
comparison and n = 3 scalar inequality, n = 4 bifurcation, even/odd two-row dominance reductions (given their elementary quadratic positivity hypotheses), residue bound identity, boundary
threshold inequalities, and PBT/JM scalar conversions, whereas full partition enumeration,
operator-level Wedderburn basis algebra, diagrammatic contractions, and Hilbert-space matrix
checks are handled by Layers 1 and 2 and the analytic proofs in Sections 2 through 5.
Open Directions.

Two sharp refinements remain open:

1. Tight Joint Dimension Dependence of the O(1/n) Asymptotic Rate: For fixed (dA , dB ),
Zhang [4] achieved an O(1/n) parallel swap-comb rate matching Theorem 1.4’s Ω(1/n) decay,
whereas our operational JM+PBT circuit (Theorem 1.1) achieves an explicit polynomial
√
dimension scaling O(d2A dB / n). Determining the exact joint dependence of gnpar (dA , dB ) − 1 on
(dA , dB , n) (and whether optimal generalized PBT [14] tightens the circuit-level rate to O(n−2/3 )
or O(n−1 )) remains open.
2. ICO vs. Sequential Separation at n ≥ 3: Theorem 1.2(a) establishes complete architectural
collapse g2ICO = g2seq = g2par at n = 2, while Zhang [4, 5] certified strict adaptive advantage
gnseq < gnpar at n ∈ {3, 4}. Determining whether deterministic indefinite causal order strictly
outperforms sequential combs (gnICO (dA , dB ) < gnseq (dA , dB )) for n ≥ 3 remains open.

Explicit Closed-Form ICO Dual Witness (y, z+ , z− )

A

For self-containment of Proposition 3.4, we record the exact 13+4+4 rational coordinates of (y, z+ , z− )
encoded in verify_zero_float.py:dual_witness_exact. Set D1 := 2d2B + 1, D2 := dB D1 , and
D3 := 3dB D1 . In the sorted canonical-diagram order of build_action_and_causality (where
yact = e2 , the unique diagram with p = q = (01)), the 13 action multipliers are:
9dA d2B + 4d4B − 2d2B − 2
4dA d4B − 2dA d2B − 2dA + 9d2B
,
y2 =
,
D3
D3
3d2 dB (d2B − 4dB + 2) + dA (2d4B − 24d3B + 17d2B − 12dB + 8) + 6dB (d2B − 4dB + 2)
y3 = y10 = − A
,
D3
d2 dB (3dB − 2) + dA (6d3B − 4d2B + 3dB − 2) − 2dB (d2B − 3dB + 1)
y4 = y12 = A
,
D2
d2 (2d4 − 2d3B + 9d2B − 4dB + 4) + 9dA dB (d2B − 4dB + 2) − 22d3B + 8d2B − 8dB + 4
y5 = − A B
,
D3
d2 (2d3 − 10d2B + dB − 2) − 3dA dB (2d2B − 9dB + 4) + 16d3B − 2d2B + 8dB − 4
y6 = A B
,
D3
d2 (11d3B − 4d2B + 4dB − 2) − 9dA dB (d2B − 4dB + 2) − 2d4B + 13d3B − 13d2B + 8dB − 6
y7 = A
,
D3
 2

2 dA (8d3B − d2B + 4dB − 2) − 3dA dB (2d2B − 9dB + 4) + 10d3B − 11d2B + 5dB − 4
y8 =
,
D3
d2 d2 (2dB − 3) − dA (6d3B − 4d2B + 3dB − 2) − 2dB (3dB − 2)
y9 = 0,
y11 = − A B
.
D2
y0 =

d2B + 2
,
D1

y1 =

The 4 + 4 causality multipliers (z+ , z− ) corresponding to the four rows (T0 , M0 , M1 , A0 ) of Ccaus are:
z+,0 = −

(dA + 1)(dA + 2)(5d2B − 2)
,
D3

z+,3 = z−,0 = z−,1 = z−,2 = 0,

2dB (d2A − 1)
,
D1
(dA − 2)(dA − 1)(dB − 2)(11d2B − 4dB + 2)
z−,3 = −
.
D3 (dB + 2)
z+,1 = −z+,2 =

26


4dA d4B −2dA d2B −2dA +9d2B
3dB (2d2B +1)
4
2
2
factorization 4dB − 2dB − 2 = 2(dB − 1)(2d2B + 1).

Notice that ⟨y, yact ⟩ = y2 =

=

2(d2B −1)
3dB
3dB dA + 2d2B +1

directly by polynomial

References
[1] C. Zhu, Z. Tang, G. Zhen, Y. Li, G. Bai, and X. Wang, Simulation of Adjoints and Petz Recovery Maps
for Unknown Quantum Channels, arXiv:2602.05828 (2026); open problem registered as QIQCOP
op_06e9f0c7b3b62f3b.
[2] V. Brzić, D. Grinko, M. Studziński, and M. T. Quintino, Optimal Pure State Cloning and Transposition
Are Complementary Channels, arXiv:2603.23628v2 (2026).
[3] M. Jing, M. Guo, H. Yao, and X. Wang, Exact Virtual Channel Programming with Vanishing Excess
Overhead, arXiv:2609.01419 (2026).
[4] Y. Zhang, Partial Progress on Multi-slot Virtual Channel Conjugation, unrefereed research note (14
September 2026),
https://yuxuanzhang1995.github.io/assets/pdf/agentic/multi-slot-conjugation.pdf.
[5] Y. Zhang, Adaptive Advantage and Exact Costs for Quantum Channel Conjugation, unrefereed working
draft (December 2026),
https:
//yuxuanzhang1995.github.io/assets/pdf/agentic/adaptive-channel-conjugation-v1.pdf.
[6] S. Beigi and R. König, Simplified Instantaneous Non-Local Quantum Computation with Applications to
Position-Based Cryptography, New J. Phys. 13, 093036 (2011).
[7] G. Chiribella, G. M. D’Ariano, and P. Perinotti, Quantum Circuit Architecture, Phys. Rev. Lett. 101,
060401 (2008).
[8] G. Chiribella, G. M. D’Ariano, and P. Perinotti, Theoretical Framework for Quantum Networks, Phys.
Rev. A 80, 022339 (2009).
[9] O. Oreshkov, F. Costa, and Č. Brukner, Quantum Correlations with No Causal Order, Nat. Commun. 3,
1092 (2012).
[10] M. Araújo, C. Branciard, F. Costa, A. Feix, C. Giarmatzi, and Č. Brukner, Witnessing Causal
Nonseparability, New J. Phys. 17, 102001 (2015).
[11] S. Ishizaka and T. Hiroshima, Asymptotic Teleportation Scheme as a Universal Programmable Quantum
Processor, Phys. Rev. Lett. 101, 240501 (2008).
[12] S. Ishizaka and T. Hiroshima, Quantum Teleportation Scheme by Selecting One of Multiple Output
Ports, Phys. Rev. A 79, 042306 (2009).
[13] M. Studziński, S. Strelchuk, M. Mozrzymas, and M. Horodecki, Port-Based Teleportation in Arbitrary
Dimension, Sci. Rep. 7, 10871 (2017).
[14] M. Christandl, F. Leditzky, C. Majenz, G. Smith, F. Speelman, and M. Walter, Asymptotic Performance
of Port-Based Teleportation, Commun. Math. Phys. 381, 379-451 (2021).
[15] M. T. Quintino, Q. Dong, A. Shimbo, A. Soeda, and M. Murao, Reversing Unknown Quantum
Transformations: Universal Quantum Circuit for Inverting General Unitary Operations, Phys. Rev. Lett.
123, 210502 (2019).
[16] S. Yoshida, A. Soeda, and M. Murao, Reversing Unknown Qubit-Unitary Operation, Deterministically
and Exactly, Phys. Rev. Lett. 131, 120602 (2023).
[17] W. Fulton and J. Harris, Representation Theory: A First Course, Graduate Texts in Mathematics 129,
Springer, New York (1991).
[18] R. Goodman and N. R. Wallach, Symmetry, Representations, and Invariants, Graduate Texts in
Mathematics 255, Springer, New York (2009).

27
