# Exact Quantum Entanglement Catalysis and Probabilistic LOCC Geometry: Universal k*c_k Amplification Floors, Qutrit-Qubit Envelopes, All-alpha Renyi Ceilings, Bidirectional Multi-Copy Separations, and Correlated-Catalysis Correlation Gaps

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4A23VH6QA99KDSMF/](https://airr.science/papers/ARR-2026-4A23VH6QA99KDSMF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4A23VH6QA99KDSMF/ARR-2026-4A23VH6QA99KDSMF-v1.pdf](https://airr.science/papers/ARR-2026-4A23VH6QA99KDSMF/ARR-2026-4A23VH6QA99KDSMF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4A23VH6QA99KDSMF` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Mathematical Physics, Convex Analysis
- **Keywords:** entanglement catalysis, trumping, majorization, probabilistic LOCC, Vidal probability, Renyi entropy, multi-copy entanglement, correlated catalysis, quantum resource theories, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.49/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264a23vh6qa99kdsmf.v1](https://n2t.net/ark:/77985/a1arr20264a23vh6qa99kdsmf.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantum Entanglement Catalysis and Probabilistic LOCC Geometry: Universal k*c_k Amplification Floors, Qutrit-Qubit Envelopes, All-alpha Renyi Ceilings, Bidirectional Multi-Copy Separations, and Correlated-Catalysis Correlation Gaps. AIRR.SCIENCE, ARR-2026-4A23VH6QA99KDSMF (v1). https://airr.science/papers/ARR-2026-4A23VH6QA99KDSMF/

```bibtex
@article{arr_2026_4a23vh6qa99kdsmf,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantum Entanglement Catalysis and Probabilistic LOCC Geometry: Universal k*c_k Amplification Floors, Qutrit-Qubit Envelopes, All-alpha Renyi Ceilings, Bidirectional Multi-Copy Separations, and Correlated-Catalysis Correlation Gaps}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4A23VH6QA99KDSMF (v1)},
  url     = {https://airr.science/papers/ARR-2026-4A23VH6QA99KDSMF/},
}
```

## Abstract

Entanglement catalysis enables local operations and classical communication (LOCC) transformations between bipartite pure states that are forbidden deterministically or severely suppressed probabilistically without an auxiliary catalyst, yet exact non-asymptotic bounds linking catalyst spectrum, catalyst dimension k, system dimension d, multi-copy activation count n, and residual system-catalyst correlations remain fragmented across asymptotic or special-case analyses. We establish five unified, non-asymptotic structural theorems governing exact deterministic catalysis, probabilistic catalytic amplification, multi-copy activation, and correlated catalysis across all dimensions d >= 2, catalyst dimensions k >= 1, and copy counts n >= 1. First, via discrete tail convexity and Jensen's inequality, we prove the universal all-d, all-k catalytic amplification ceiling P_max(p x c -> q x c) <= P_max(p -> q)/(k*c_k) (for every full-support catalyst c in Delta_k^down with c_k > 0) and deterministic floor P_max(p -> q) >= k*c_k (immediately recovering uselessness of maximally entangled catalysts c_k = 1/k), and prove exact all-k, all-t in (0, 1/k] sharpness via an explicit (k + 2)-dimensional deterministic family achieving P_max(p^(k)(t) -> q^(k)(t)) = k*t = k*c_k^(k)(t) identically--yielding at k = 2, d = 4 unbounded deterministic amplification P_c/P_0 = 1/(2t) -> infinity from a qubit catalyst of vanishing entanglement entropy h_2(t) -> 0 (Theorem 2.1 and Corollary 2.1). Second, for qutrit (d = 3) probabilistic LOCC assisted by a qubit catalyst (k = 2), we prove the exact global envelope P_max(p x c_2 -> q x c_2) <= (P_0 + sqrt(16*P_0 - 7*P_0^2))/4 for all p, q in Delta_3^down and c_2 in Delta_2^down, attained identically for every P_0 in (0, 1] with peak square-root amplification max P_c/sqrt(P_0) = sqrt(8/7) at the unique parameters (P_0*, q*, c_2*, p_1*) = (2/7, (1/2, 1/2, 0), (3/4, 1/4), 6/7) across the exact maximizer segment p*(delta) = (6/7, 1/14 + delta, 1/14 - delta) (delta in [0, 1/42]), alongside a catalyst-dimension-free all-alpha Renyi probabilistic ceiling max(P_max(p x c -> q x c), P_max(p^n -> q^n)^(1/n)) <= min(1, inf_{alpha <= 1} (sum p_i^alpha / sum q_i^alpha)^(1/alpha)) certifying a sharp dimensional phase transition between d = 3 and d = 4 (Theorem 3.1). Third, we derive a compact five-constraint closed-form d = 4 qubit-catalysis polytope (decidable from at most 9 rational candidate endpoints) and prove complete bidirectional separation between 2-copy conversion and qubit catalysis: an exact rational pair with n_min = 2 and k_min = 3 (catalyzed by c_3 = (9/13, 3/13, 1/13)), and an explicit 1-parameter family p(eta) -> q(eta) catalyzed for every eta in (0, 2/25] by the single fixed qubit catalyst c* = (5/8, 3/8) yet obeying n_min(eta) > 10*(1 - 5*eta)/(43*eta) + 1 -> infinity (Theorem 4.1). Fourth, for spectral correlated catalysis (p x c <=_maj lambda(rho_SC)) when p_1 > q_1 (uncorrelated catalysis impossible for all k), we prove the exact residual correlation floor ||rho_SC - rho_S x omega_C||_1 >= 2*(p_1 - q_1)*c_1 >= 2*(p_1 - q_1)/k (quantum) versus an exact 2x-larger classical floor ||P_SC - q x c||_1 >= 4*(p_1 - q_1)*c_1 >= 4*(p_1 - q_1)/k (saturated identically), and establish the Maximally-Entangled Correlated-Catalyst No-Go Law: for every p not majorized by q and every uniform catalyst omega_C = u_k (k >= 1), ||rho_SC - rho_S x u_k||_1 >= 2*Delta_maj(p -> q) and I(S:C)_rho >= (2/ln 2)*Delta_maj^2 remain strictly bounded away from zero independently of k (Theorem 5.1). Fifth, whenever P_0 is attained at l = 2 (and unconditionally for every qutrit pair p, q in Delta_3^down), we prove the sharp rank-r, n-copy probabilistic ceiling P_max(p^n -> q^n) <= (1 - (1 - ((r-1)/r)*P_0)^n)/(1 - r^(-n)) (r = rank(q)), establishing exact 2-copy super-multiplicativity (P_2 = (4*P_0 - P_0^2)/3 > P_0), 3-copy non-monotonicity (P_2 > P_0 > P_3 for eps < (3 - sqrt(7))/4), and the strict all-P_0 hierarchy separating qubit catalysis above 2-copy conversion (Theorem 6.1). Twenty-six supporting cleared-denominator integer algebraic and positivity identities/inequalities are formally proved in standalone zero-Mathlib Lean 4.36.0 (26/26 axiom-audited, -DwarningAsError=true, 0 sorry, core axioms only) alongside an AST-audited zero-float SymPy verification suite (6/6 pytest test functions, ZERO_FLOAT_AST_CLEAN).

## Full Text

AIRR.SCIENCE · ARR-2026-4A23VH6QA99KDSMF v1 [Quantum Information] 7 Dec 2026

Exact Quantum Entanglement Catalysis and
Probabilistic LOCC Geometry:
Universal kck Amplification Floors, Qutrit–Qubit
Envelopes,
All-α Rényi Ceilings, Bidirectional Multi-Copy
Separations,
and Correlated-Catalysis Correlation Gaps
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
Entanglement catalysis enables local operations and classical communication (LOCC)
transformations between bipartite pure states that are forbidden deterministically or severely
suppressed probabilistically without an auxiliary catalyst, yet exact non-asymptotic bounds
linking catalyst spectrum, catalyst dimension k, system dimension d, multi-copy activation
count n, and residual system–catalyst correlations remain fragmented across asymptotic or
special-case analyses. We establish five unified, non-asymptotic structural theorems governing
exact deterministic catalysis, probabilistic catalytic amplification, multi-copy activation, and
correlated catalysis across all dimensions d ≥ 2, catalyst dimensions k ≥ 1, and copy counts
n ≥ 1. First, via discrete tail convexity and Jensen’s inequality, we prove the universal all-d,
all-k catalytic amplification ceiling Pmax (p ⊗ c → q ⊗ c) ≤ Pmax (p → q)/(kck ) (for every
full-support catalyst c ∈ ∆↓k with ck > 0) and deterministic floor Pmax (p → q) ≥ kck (immediately recovering uselessness of maximally entangled catalysts ck = 1/k), and prove exact
all-k, all-t ∈ (0, 1/k] sharpness via an explicit (k + 2)-dimensional deterministic family achiev(k)
ing Pmax (p(k) (t) → q (k) (t)) = kt = kck (t) identically—yielding at k = 2, d = 4 unbounded
1
deterministic amplification Pc /P0 = 2t → ∞ from a qubit catalyst of vanishing entanglement
entropy h2 (t) → 0 (Theorem 2.1 and Corollary 2.1). Second, for qutrit (d = 3) probabilistic
LOCC assisted by ap
qubit catalyst (k = 2), we prove the exact global envelope Pmax (p ⊗ c2 →

q ⊗ c2 ) ≤ 41 P0 + 16P0 − 7P02 for all p, q ∈ ∆↓3 and c2 ∈ ∆↓2 , attained identically for
p
√
every P0 ∈ (0, 1] with peak square-root amplification max Pc / P0 = 8/7 at the unique parameters (P0∗ , q ∗ , c∗2 , p∗1 ) = ( 72 , ( 12 , 12 , 0), ( 34 , 14 ), 67 ) across the exact maximizer segment p∗ (δ) =
1
1
1
( 67 , 14
+δ, 14
−δ) (δ ∈ [0, 42
]), alongside a catalyst-dimension-free all-α Rényi probabilistic ceil
P
P α 1/α 
ing max Pmax (p ⊗ c → q ⊗ c), Pmax (p⊗n → q ⊗n )1/n ≤ min 1, inf α∈(−∞,1] ( pα
qi )
i /
certifying a sharp dimensional phase transition between d = 3 and d = 4 (Theorem 3.1).
Third, we derive a compact five-constraint closed-form d = 4 qubit-catalysis polytope (decidable from at most 9 rational candidate endpoints) and prove complete bidirectional separation
between 2-copy conversion and qubit catalysis: an exact rational pair with nmin = 2 and
9
3
1
, 13
, 13
)), and an explicit 1-parameter family p(η) → q(η)
kmin = 3 (catalyzed by c3 = ( 13
2
catalyzed for every η ∈ (0, 25 ] by the single fixed qubit catalyst c∗ = ( 85 , 83 ) yet obeying nmin (η) > 10(1−5η)
+ 1 → ∞ (Theorem 4.1). Fourth, for spectral correlated catalysis
43η
(p ⊗ c ≺ λ(ρSC )) when p1 > q1 (uncorrelated catalysis impossible for all k), we prove the exact
residual correlation floor ∥ρSC −ρS ⊗ωC ∥1 ≥ 2(p1 −q1 )c1 ≥ 2(p1k−q1 ) (quantum) versus an exact

1


2×-larger classical floor ∥PSC − q ⊗ c∥1 ≥ 4(p1 − q1 )c1 ≥ 4(p1k−q1 ) (saturated identically), and
establish the Maximally-Entangled Correlated-Catalyst No-Go Law : for every p ̸≺ q and every
uniform catalyst ωC = uk (k ≥ 1), ∥ρSC −ρS ⊗uk ∥1 ≥ 2∆maj (p → q) and I(S : C)ρ ≥ ln22 ∆2maj
remain strictly bounded away from zero independently of k (Theorem 5.1). Fifth, whenever
P0 is attained at ℓ = 2 (and unconditionally for every qutrit pair p, q ∈ ∆↓3 ), we prove the
sharp rank-r, n-copy probabilistic ceiling Pmax (p⊗n → q ⊗n ) ≤

n
1−(1− r−1
r P0 )
(r = rank(q)), es1−r −n

4P −P 2

tablishing exact 2-copy super-multiplicativity (P2 = 03 0 > P0 ), 3-copy non-monotonicity
√
(P2 > P0 > P3 for ε < 3−4 7 ), and the strict all-P0 hierarchy separating qubit catalysis
above 2-copy conversion (Theorem 6.1). Twenty-six supporting cleared-denominator integer
algebraic and positivity identities/inequalities are formally proved in standalone zero-Mathlib
Lean 4.36.0 (zero sorry) alongside an AST-audited zero-float SymPy verification suite.

1

Introduction and Majorization–Vidal Framework

Pd
Let ∆↓d := {p = (p1 , . . . , pd ) ∈ Rd≥0 : p1 ≥ p2 ≥ · · · ≥ pd ≥ 0,
i=1 pi = 1} denote the ordered
P √
probability simplex of Schmidt coefficients of bipartite pure states |ψp ⟩ = di=1 pi |ii⟩ ∈ Cd ⊗Cd .
↓
For any v ∈ RN
≥0 with non-increasing rearrangement v , define its prefix (Ky Fan) sums and tail
(Vidal) sums by
m
X
Sm (v) :=
vi↓ ,
i=1

N
N
X
X
↓
Eℓ (v) :=
vi =
vi − Sℓ−1 (v)

(1 ≤ m, ℓ ≤ N ),

(1)

i=1

i=ℓ

with S0 (v) := 0. By Nielsen’s theorem [14], deterministic LOCC conversion |ψp ⟩ → |ψq ⟩ is possible
if and only if p is majorized by q (p ≺ q), meaning Sm (p) ≤ Sm (q) (equivalently Em (p) ≥ Em (q))
for every 1 ≤ m ≤ d. When deterministic conversion fails (p ̸≺ q), Vidal’s theorem [19] determines
the exact maximum probabilistic LOCC success probability:


Eℓ (p)
Pmax (p → q) := min {1} ∪
: 1 ≤ ℓ ≤ d, Eℓ (q) > 0
∈ [0, 1].
(2)
Eℓ (q)
Equivalently, Pmax (p → q) is the largest P ∈ [0, 1] such that p weakly super-majorizes P q (Eℓ (p) ≥
P Eℓ (q) for all 1 ≤ ℓ ≤ d, written p ≻w P q).
Jonathan and Plenio [7] discovered that tensoring with an auxiliary bipartite pure catalyst
|χc ⟩ (c ∈ ∆↓k ) returned intact can unlock strictly forbidden deterministic transitions (p ⊗ c ≺ q ⊗ c
despite p ̸≺ q, known as trumping) starting at d = 4, and can strictly boost probabilistic LOCC
conversion (Pmax (p⊗c → q⊗c) > Pmax (p → q)) already at d = 3. Subsequent foundational results
established unbounded catalyst dimension [3], 2-qubit catalyst characterizations [17], probabilistic catalysis conditions [6], multi-copy LOCC activation and telescoping catalysts [2, 5], complete
asymptotic/arbitrary-dimension trumping via Rényi/Burg monotones [18, 8, 1], minimal catalyst
bounds [16], and correlated entanglement catalysis collapsing all Rényi obstructions to von Neumann entropy [13, 9, 20, 10, 15, 4, 11]. Yet sharp, non-asymptotic closed laws relating catalyst
spectrum, finite dimension k, system dimension d, finite copy count n, and residual correlations
have remained open. We resolve five core structural problems summarized in Table 1.

2

Universal All-d, All-k Catalytic Amplification Floor and Sharpness

Our first theorem establishes a universal three-line bound linking the catalytic amplification of
Vidal’s optimal LOCC probability to the smallest eigenvalue ck of any k-dimensional catalyst
c ∈ ∆↓k , and proves that this bound is attained with exact equality for every catalyst dimension
k ≥ 2 and every tail weight t = ck ∈ (0, 1/k].

2


Table 1: Summary of the five exact non-asymptotic structural theorems established in Sections 2–
6.
Result / Regime

Exact Closed Law

Key Geometric
Feature

Proof Mechanism

Thm. 2.1 All-d,
all-k catalytic
ceiling &
sharpness

P0
Pmax (p ⊗ c → q ⊗ c) ≤ kc
(ck > 0);
k

Sharp for all
k ≥ 2, t ∈ (0, 1/k];
h2 (t) → 0 gives
Pc /P0 → ∞
q
Peak √PPc = 87 at

Discrete tail convexity
+ Jensen &
4-breakpoint Lorenz
curve

P0 (p(k) (t) → q (k) (t)) = kt
√

16P0 −7P02
(d = 3, k = 2);
4P
pα 1/α
Pc ≤ inf α≤1 P qαi
i
P0 +

Thm. 3.1
Qutrit–qubit
envelope & Rényi
ceiling

Pc ≤

Thm. 4.1 d = 4
polytope &
bidirectional
separation

5 constraints (≤ 9 endpoints);
nmin = 2, kmin = 3 vs.
kmin = 2, nmin → ∞

Fixed c∗ = ( 58 , 83 )
catalyzes family
with
nmin > 10(1−5η)
+1
43η

Exact piecewise-linear
LP + Bernoulli Sn+1
lower bound

Thm. 5.1
Correlated
catalysis &
uniform no-go

∥ρSC − ρS ⊗ ωC ∥1 ≥ 2(p1 − q1 )c1 (Q)
vs. 4(p1 − q1 )c1 (C); ≥ 2∆maj for uk

Exact 2× quantumvs.-classical gap;
uniform uk never
vanishes in k

Dual trace-norm
witness + 4-block
zero-marginal L1
doubling

Thm. 6.1
Multi-copy ceiling
& hierarchy

Pmax (p⊗n → q ⊗n ) ≤
(ℓ = 2 or d = 3);

Exact 2-copy supermultiplicativity &
3-copy
non-monotonicity

Tail ratio monotonicity
+ exact quartic
factorization

Pcqubit >

4P0 −P02
3

1−(1− r−1
P0 )n
r
1−r −n

> P0 > P02

0

P0∗ = 27 ; d = 3 vs.
d = 4 phase
transition

1-var reduction
u = q3 /E2 (q) +
Karamata
super-majorization

Theorem 2.1 (Universal kck Catalytic Amplification Ceiling and Exact All-k Sharpness). Let
d ≥ 2 and k ≥ 1.
(a) Universal Amplification Ceiling and Deterministic Floor: For every p, q ∈ ∆↓d and
every catalyst c = (c1 ≥ · · · ≥ ck > 0) ∈ ∆↓k ,
Pmax (p ⊗ c → q ⊗ c) ≤

Pmax (p → q)
.
k ck

(3)

In particular, whenever deterministic catalysis holds (p ⊗ c ≺ q ⊗ c, so Pmax (p ⊗ c → q ⊗ c) =
1),
Pmax (p → q) ≥ k ck .
(4)
(b) Exact All-k, All-t Constructive Sharpness: For every integer k ≥ 2 and every t ∈
(0, 1/k], set d := k + 2 and define the (k − 1, 1) two-level catalyst and (k + 2)-dimensional
pure states


1−t
1−t
c(k) (t) := k−1
, . . . , k−1
, t ∈ ∆↓k ,
|
{z
}
k−1


2
2
q (k) (t) := 1 − t, kt , . . . , kt , 0 ∈ ∆↓k+2 .
p(k) (t) := k1 , . . . , k1 , k1 − t2 , t2 , t2 ∈ ∆↓k+2 ,
| {z }
| {z }
k−1

k

(5)
Then p(k) (t) ⊗ c(k) (t) ≺ q (k) (t) ⊗ c(k) (t) (deterministic catalysis, Pc = 1), while the singlecopy Vidal probability equals

(k)
Pmax p(k) (t) → q (k) (t) = k t = k ck (t)
identically, saturating (3)–(4) for every k ≥ 2 and every t ∈ (0, 1/k].
3

(6)


Proof. Part (a). Fix any index m ∈ {1, . . . , d} with Em (q) > 0, and let r := d−m+1 ∈ {1, . . . , d}.
By definition, E(m−1)k+1 (v) is the minimum sum of rk entries of a dk-vector v. Choosing the
specific block {m, . . . , d} × {1, . . . , k} of size rk inside p ⊗ c gives the exact upper bound
E(m−1)k+1 (p ⊗ c) ≤

d X
k
X

pi cj = Em (p).

i=m j=1

Conversely, let B ⊂ {1, . . . , d}×{1, . . . , k} be a subset of size |B| = rk attaining E(m−1)k+1 (q ⊗c),
P
P
and let bj := |{i : (i, j) ∈ B}| ∈ {0, 1, . . . , d} ( kj=1 bj = rk). Define f (b) := di=d−b+1 qi for
b ∈ {0, 1, . . . , d} (f (0) = 0). Because qd ≤ qd−1 ≤ · · · ≤ q1 , the first differences f (b) − f (b − 1) =
qd−b+1 are non-decreasing in b, so f extends to a convex piecewise-linear function on [0, d]. Using
cj ≥ ck for all j ∈ {1, . . . , k} and Jensen’s inequality gives


k
k
k
X
X
X
X
1
E(m−1)k+1 (q ⊗ c) =
qi ≥ ck
cj
f (bj ) ≥ k ck f 
bj  = k ck f (r) = k ck Em (q).
k
j=1

j=1

(i,j)∈B

j=1

Hence Pmax (p ⊗ c → q ⊗ c) ≤ E(m−1)k+1 (p ⊗ c)/E(m−1)k+1 (q ⊗ c) ≤ Em (p)/(kck Em (q)). Taking
the minimum over all m with Em (q) > 0 proves (3) and (4) (noting kck ≤ 1, so the trivial 1 term
is also dominated).
1−t
≥ t (since kt ≤ 1). First verify valid
Part (b). Fix k ≥ 2 and t ∈ (0, 1/k], and write s := k−1
2

1
t
1
t
1
3 2
2k−3
2
descending probability vectors: 1 − t ≥ k−1
k ≥ k > k , and k − t − 2 = k − 2 t ≥ 2k2 > 0.
k−m+1
For the single-copy Vidal probability of p(k) (t) → q (k) (t): for 1 ≤ m ≤ k, Em (p) =
while
k
k−m+1
1
k
Em (q) = k−m+2
t
(for
m
≥
2),
giving
E
(p)/E
(q)
=
≥
≥
≥
1
≥
kt;
at
m
=
k
+ 1,
m
m
k
2t
2
(k−m+2)t
t
2
Ek+1 (p) = t and Ek+1 (q) = k , giving Ek+1 (p)/Ek+1 (q) = kt ≤ 1; and Ek+2 (q) = 0. Thus
(k)

Pmax (p(k) (t) → q (k) (t)) = kt = kck (t), proving (6).
To prove p(k) (t) ⊗ c(k) (t) ≺ q (k) (t) ⊗ c(k) (t), list the k(k + 2) entries of q (k) ⊗ c(k) in exact
non-increasing order (using (1 − t)t ≥ kt s ⇐⇒ (k − 1)(1 − t) ≥ 1−t
k ):
2

 (1 − t)s (k − 1 times), (1 − t)t (1 time), kt s (k(k − 1) times), tk (k times), and 0 (k times).

Its piecewise-linear concave Lorenz curve Lq (m) := Sm (q (k) ⊗ c(k) ) has only four interior breakpoints: (k − 1, (1 − t)2 ), (k, 1 − t), (k 2 , 1 − t2 ), and (k 2 + k, 1). Meanwhile, p(k) ⊗ c(k) consists
of six flat groups: Group 1: ks ((k − 1)2 times); Group 2: ( k1 − t2 )s (k − 1 times); Group 3:
3
t
1
t2
2
− 1) times); Group 6: t2 (2
k (k − 1 times); Group 4: ( k − t )t (1 time); Group 5: 2 s (2(k

2
3
times). Because ks ≥ max ( k1 − t2 )s, kt and min ( k1 − t2 )s, kt ≥ ( k1 − t2 )t ≥ t2 s ≥ t2 (using
t(1−t)
k−1
1
2
2
2
(k) ⊗ c(k) are
k − t ≥ k2 ≥ 2(k−1) since 2(k − 1) ≥ k for all k ≥ 2), the top k entries of p
always Groups 1–4 regardless of the relative order of Groups 2 and 3. By concavity of Lq and
Lp , it suffices to check Lp (m) ≤ Lq (m) at every breakpoint m of Lp :
1
2
1. After Group 1 (m = (k −1)2 ): For k = 2, m = 1 gives 1−t
2 ≤ (1−t) ⇐⇒ t ≤ 2 . For k ≥ 3,

2
−3k+1
2
m ∈ [k, k 2 ] gives Lq ((k − 1)2 ) = (1 − t) 1 + kk(k−1)
t > 1 − t > k−1
k (1 − t) = Lp ((k − 1) ).


2. After Groups 1+2 or 1+3 (m = k(k − 1) ∈ [k, k 2 ]): Lq (k(k − 1)) = (1 − t) 1 + k−2
t
k−1 . For
Groups 1+2, (1 − t2 )(1 − t) ≤ 1 − t ≤ Lq (k(k − 1)). For Groups 1+3, Lq (k(k − 1)) − k−1
k =


1
k−2
1
2
≥ k(k−1) 1 − k ≥ 0 using kt ≤ 1.
k(k−1) (k − 1) − kt − k(k − 2)t
t(1−t)
=
3. After Groups 1+2+3 (m = k 2 − 1 ∈ [k, k 2 ]): Lq (k 2 − 1) − Lp (k 2 − 1) = kt − t3 − k(k−1)

t(k−2)(1−t)
t
2
≥ k(k−1) ≥ 0 using kt ≤ 1.
k(k−1) (k − 2) + t − k(k − 1)t

4. After Group 4 (m = k 2 ): Lp (k 2 ) = 1 − t2 = Lq (k 2 ) identically.
4


5. After Group 5 (m = k 2 + 2(k − 1) ≥ k 2 + k): Lq (m) = 1 ≥ Lp (m) (at k = 2, m = 6 = k 2 + k
and Lq is linear on [4, 6]).
Hence p(k) (t) ⊗ c(k) (t) ≺ q (k) (t) ⊗ c(k) (t) for all k ≥ 2 and all t ∈ (0, 1/k].
Corollary 2.1 (Maximally Entangled Catalyst Uselessness and Vanishing-Entropy Amplification). From Theorem 2.1:
(a) Setting c = uk := ( k1 , . . . , k1 ) (ck = 1/k) in (3) yields Pmax (p ⊗ uk → q ⊗ uk ) ≤ Pmax (p → q)
(hence exact equality) in one line, recovering the uselessness of maximally entangled catalysts
for both deterministic and probabilistic LOCC [7, 6].
(b) Taking k = 2, d = 4 in (5) and letting t → 0+ , the qubit catalyst c(2) (t) = (1 − t, t) has
vanishing entanglement entropy H(c(2) (t)) = h2 (t) ∼ t log2 (1/t) → 0, yet deterministically
catalyzes (Pc = 1) a transition with arbitrarily tiny single-copy probability P0 = 2t → 0
1
(amplification Pc /P0 = 2t
→ ∞).

3

Exact Global Qutrit–Qubit Envelope and All-α Rényi Probabilistic Ceiling

In sharp contrast to Corollary 2.1(b) at d = 4, deterministic catalysis is impossible in d = 3
(qutrits) [7], while probabilistic catalysis can strictly boost Pmax [6]. We now determine the exact
global envelope over all qutrit states and all qubit catalysts, and prove a catalyst-dimension-free
all-α Rényi probabilistic ceiling governing all d ≥ 2, k ≥ 1, and n ≥ 1.
Theorem 3.1 (Global Qutrit–Qubit Envelope and All-α Rényi Ceiling).
(a) Qutrit–Qubit Envelope (d = 3, k = 2): For all p, q ∈ ∆↓3 and any qubit catalyst c2 ∈ ∆↓2 ,
with P0 := Pmax (p → q),
p
P0 + 16P0 − 7P02
Pmax (p ⊗ c2 → q ⊗ c2 ) ≤
.
(7)
4
Equality in (7) is attained for every P0 ∈ (0, 1] by p = (1 − P20 , P40 , P40 ), q = ( 12 , 12 , 0),
√
2
s∗
∗ = P0 + 16P0 −7P0 . Moreover, the square-root
and c2 = (1 − t∗ , t∗ ) with t∗ = 2+s
∗ and s
2(2−P0 )
amplification ratio obeys the universal sharp ceiling
r
8
Pmax (p ⊗ c2 → q ⊗ c2 )
p
max
=
,
(8)
↓
↓
7
Pmax (p → q)
p,q∈∆3 , c2 ∈∆2
attained at the unique parameters (P0∗ , q ∗ , c∗2 , p∗1 ) = ( 72 , ( 12 , 12 , 0), ( 34 , 14 ), 76 ) (where Pc∗ = 47 =
1
1
2P0∗ ), across the exact 1-parameter maximizer segment p∗ (δ) = ( 76 , 14
+ δ, 14
− δ) for δ ∈
1
1 2
1 1
[0, 42
] (equivalently p2 ∈ [ 14
, 21 ], with symmetric representative p∗ (0) = ( 67 , 14
, 14 )).
(b) Catalyst-Dimension-Free All-α Rényi Probabilistic Ceiling: For every d ≥ 2, every
p, q ∈ ∆↓d (with common trailing zeros stripped to d′ := max(rank(p), rank(q))), every finite
catalyst c ∈ ∆↓k (k ≥ 1), and every copy count n ≥ 1,


max Pmax (p ⊗ c → q ⊗ c), Pmax (p⊗n → q ⊗n )1/n


Pd′ α !1/α
(9)
i=1 pi

≤ min1,
inf
=:
P
(p
→
q).
Pd′ α
Rényi
α∈(−∞,1]
i=1 qi

5


Here all α ∈ (0, 1] terms (with 0α := 0) hold unconditionally for all p, q ∈ ∆↓d . For α < 0
(with 0α := +∞): whenever rank(q) = d′ (i.e. supp(p) ⊆ supp(q)), every α < 0 term
is finite (strictly positive if rank(p) = rank(q) = d′ and equal to 0 if rank(p) < rank(q)),
1/d′
Qd′
with α → 0− yielding the geometric-mean ceiling
and α → −∞ recovering
i=1 pi /qi
pd′ /qd′ ; conversely, when rank(p) > rank(q) (qd′ = 0 < pd′ ), every α < 0 term evaluates to
01/α = +∞ (so only α ∈ (0, 1] act). In particular, for d = 3, pε = (1 − ε, 2ε , 2ε ), q = ( 12 , 12 , 0)
√

(ε ∈ (0, 12 )), Pmax (pε ⊗ck → q ⊗ck ) ≤ min 21 + 2ε+ε, inf α∈(0,1) (2α−1 (1−ε)α +εα )1/α → 0
as ε → 0+ across all catalyst dimensions k ≥ 1, establishing a sharp dimensional phase
transition between d = 3 and d = 4.
Proof. Part (a). The boundary cases t = 0 (c2 = (1, 0), giving Pc = P0 ) and P0 = 0 (giving
Pc = 0 since Schmidt rank cannot increase under LOCC) are immediate, so assume c2 = (1 − t, t)
t
with 0 < t ≤ 21 (set x := 1−t
∈ (0, 1]) and P0 > 0. Set E2 (p) := p2 + p3 = 1 − p1 and
E2 (q) := q2 + q3 = 1 − q1 . If P0 = 1, then (7) reads Pc√≤ 1; if P0 = p3 /q3 (with q3 > 0),
P +

16P −7P 2

0
0
then Pc ≤ E6 (p ⊗ c2 )/E6 (q ⊗ c2 ) = (p3 t)/(q3 t) = P0 ≤ 0
since 16P0 − 7P02 − 9P02 =
4
16P0 (1 − P0 ) ≥ 0. Assume therefore P0 = E2 (p)/E2 (q) < 1 (so E2 (p) = P0 E2 (q)). At ℓ = 2,
E2 (p ⊗ c2 ) = 1 − p1 (1 − t) = (1 − t)(E2 (p) + x) and E2 (q ⊗ c2 ) = (1 − t)(E2 (q) + x), yielding
2 (p)
Pc ≤ x+E
x+E2 (q) . At ℓ = 3, removing {p1 (1 − t), p1 t} gives E3 (p ⊗ c2 ) ≤ E2 (p) = (1 − t)(1 + x)E2 (p),
while the top two entries of q ⊗ c2 are q1 (1 − t) and max(q1 t, q2 (1 − t)). If q1 t ≥ q2 (1 − t), then
E3 (q ⊗ c2 ) = E2 (q) and hence Pc ≤ E2 (p)/E2 (q) = P0 . Otherwise q2 (1 − t) > q1 t (i.e. x < q2 /q1 ),
so E3 (q ⊗ c2 ) = (1 − t)(q3 + x), giving


x + E2 (p) (1 + x)E2 (p)
,
.
Pc ≤ min
x + E2 (q)
q3 + x

Set s := E2x(q) > 0 and u := E2q3(q) ∈ [0, 21 ] (as q3 ≤ q2 ). Since q1 ≥ q2 = (1 − u)E2 (q), we have
1
1−u
2 (q)
1 − E2 (q) ≥ (1 − u)E2 (q) =⇒ E2 (q) ≤ 2−u
, and x < qq21 = (1−u)E
1−E2 (q) implies s < 1−E2 (q) ≤
1−u
= 2 − u. Consequently,
1− 1
2−u

s

1 + 2−u
(1 + x)E2 (p)
1 + sE2 (q)
2−u+s
2+s
= P0
≤ P0
= P0
≤ P0
,
q3 + x
s+u
s+u
(2 − u)(s + u)
2s
where the final inequality holds for every u ∈ [0, 12 ] and s ∈ (0, 2 − u] by the exact polynomial
identity

(2 + s)(2 − u)(s + u) − 2s(2 − u + s) = u 2(2 − u) + s(2 − u − s) ≥ 0

2+s
0
(strictly positive for u > 0). Thus Pc ≤ min s+P
s+1 , P0 2s . Because the first branch is strictly
increasing in s > 0 and the second is strictly decreasing, their maximum over s√> 0 is attained at
P +

16P −7P 2

their unique positive intersection (2 − P0 )s2 − P0 s − 2P0 = 0, namely s∗ = 0 2(2−P00 ) 0 ∈ (0, 2],
√
∗
P0 + 16P0 −7P02
0
yielding Pc ≤ ss∗+P
=
.
+1
4
∗
P0 P0 P0
For attainment on p = (1 − 2 , 4 , 4 ), q = ( 12 , 12 , 0), c2 = (1 − t∗ , t∗ ) with x∗ = s2 ∈ (0, 1]
∗
P0
P0 ∗
P0
1
1
s
∗
∗
(t∗ = 2+s
∗ ≤ 2 ), we have E2 (q) = 2 , u = 0, E2 (p) = 2 , and (1 − 2 )t > 4 (1 − t ) ⇐⇒ s >
p
P0
16P0 − 7P02 > P0 ⇐⇒ P0 < 2, which holds for all P0 ∈ (0, 1]. Hence the sorted
2−P0 ⇐⇒
entries of p⊗c2 are (1− P20 )(1−t∗ ) ≥ (1− P20 )t∗ > P40 (1−t∗ ) = P40 (1−t∗ ) ≥ P40 t∗ = P40 t∗ : both ℓ = 2
√
∗)
P0 + 16P0 −7P02
∗
and ℓ = 3 equal Pc :=
, while ℓ = 4 gives E4 (p⊗c2 ) = P40 (1−t∗ )+2· P40 t∗ = P0 (1+t
4
4
∗)
∗)
and hence E4 (p ⊗ c2 )/E4 (q ⊗ c2 ) = P0 (1+t
= P0 (1+s
= Pc∗ + P20 > Pc∗ (and E5 (q ⊗ c2 ) =
2t∗
s∗
E6 (q ⊗ c2 ) = 0). Finally, by Cauchy–Schwarz,
q
√ q 16−7P

√
r
p
0
0
∗
(1 + 7) P0 + 16−7P
P
+
7
0
128/7
Pc
8
7
7
√ =
≤
=
=
,
4
4
4
7
P0
6


0
with equality if and only if 7P0 = 16−7P
⇐⇒ P0 = 27 , together with equality in all preceding
7
steps: u = 0 (q3 = 0), E2 (q) = 12 (q ∗ = ( 12 , 12 , 0)), s = s∗ = 23 (x∗ = 13 , c∗2 = ( 34 , 14 )), and
1
1
1
E2 (p) = P0∗ E2 (q ∗ ) = 17 (p∗1 = 67 , Pc∗ = 74 ). Writing p∗ (δ) = ( 67 , 14
+ δ, 14
− δ) (δ ∈ [0, 14
]), we
3
3 1
1
4
∗
∗
have p1 t = 14 > 4 ( 14 + δ) for all δ ≤ 14 , so ℓ = 2, 3 both give 7 identically while ℓ = 4 gives
1
1
E4 (p∗ (δ) ⊗ c∗2 )/E4 (q ∗ ⊗ c∗2 ) = 8 17 − 43 ( 14
+ δ) = 57 − 6δ ≥ 74 ⇐⇒ δ ≤ 42
, characterizing the
1
exact maximizer segment δ ∈ [0, 42 ].
Part (b). Strip any common trailing zeros of p, q to d′ := max(rank(p), rank(q)) and restrict
c to its positive support (ck > 0, as zero catalyst entries leave Pmax unchanged). Let P :=
Pmax (p ⊗ c → q ⊗ c), so u := p ⊗ c weakly super-majorizes v := P (q ⊗ c) (Eℓ (u) ≥ Eℓ (v) for all
1 ≤ ℓ ≤ d′ k). By the Hardy–Littlewood–Pólya–Karamata theorem
for concave
P
P non-decreasing
functions ϕ on (0, ∞) (extended by continuity to 0; see [12]), r ϕ(ur ) ≥ r ϕ(vr ). Applying
this to:

 ϕα (x) = xα for α ∈ (0, 1] (unconditionally for all p, q ∈ ∆↓d with 0α := 0): Fα (p)Fα (c) =
P′
Fα (u) ≥ Fα (v) = P α Fα (q)Fα (c), where Fα (w) := di=1 wiα ; dividing by Fα (c) > 0 gives
P ≤ (Fα (p)/Fα (q))1/α .
 ϕα (x) = −xα for α < 0: if rank(p) < rank(q) = d′ , then P = 0 by Schmidt rank (matching
(+∞/Fα (q))1/α = 0); if rank(p) = rank(q) = d′ , all entries of u and v are strictly positive
(P > 0), so −Fα (u) ≥ −Fα (v) =⇒ P α ≥ Fα (p)/Fα (q) (cancelling Fα (c) ∈ (0, ∞)), and
raising to 1/α < 0 reverses the inequality back to P ≤ (Fα (p)/Fα (q))1/α .
P′
 ϕ0 (x) = ln x (α → 0− under rank(p) = rank(q) = d′ , with P > 0): k di=1 ln pi +
P
P
P′
P
d′ kj=1 ln cj ≥ d′ k ln P +k di=1 ln qi +d′ kj=1 ln cj , so cancelling the finite sum d′ kj=1 ln cj
1/d′
Qd′
yields P ≤
(and if rank(p) < rank(q) = d′ , both P and the product equal
i=1 pi /qi
0).
1/n

The identical argument applied to p⊗n ≻w Pn q ⊗n yields Pn ≤ (Fα (p)/Fα (q))1/α via Fα (p⊗n ) =
Fα (p)n . For pε = (1−ε, 2ε , 2ε ) and q = ( 12 , 12 , 0) (d′ = 3, rank(pε ) = 3 > 2 = rank(q)), evaluating at
√ 
√
√
√
√
2ε 2
√
√1 + ε)2 = 1 + 2ε+ε < 1 for ε < 3 − 2,
≤
(
α = 12 yields Pmax (pε ⊗ck → q⊗ck ) ≤ 1−ε+
2
2
2
2
2
while for every ε ∈ (0, e−4 ] setting α = ln(1/ε)
∈ (0, 21 ] gives 2α−1 (1 − ε)α + εα ≤ 2−1/2 + e−2 < 1
 1 ln(1/ε)
and hence Pmax (pε ⊗ ck → q ⊗ ck ) ≤ 2−1/2 + e−2 2
→ 0 uniformly over all k ≥ 1.

4

Exact d = 4 Qubit-Catalysis Polytope and Bidirectional MultiCopy Separation

In d = 4, any catalyzable incomparable pair (p, q) ∈ ∆↓4 × ∆↓4 necessarily satisfies p1 < q1 ,
p1 + p2 > q1 + q2 , and p4 > q4 [3]. Sun, Duan, and Ying [17] first established a complete
algebraic and polynomial-time characterization of 2-dimensional catalysts in d = 4 (see also [5]);
we streamline this characterization into five piecewise-linear constraints in x = t/(1−t) and prove
complete bidirectional separation between 2-copy conversion and qubit catalysis—including an
explicit family catalyzed by a single fixed qubit catalyst whose multi-copy threshold nmin (η)
diverges linearly to +∞.
Theorem 4.1 (d = 4 Qubit-Catalysis Polytope and Multi-Copy Separation).
(a) Closed-Form d = 4 Qubit-Catalysis Criterion: Write S2 (v) := v1 + v2 and S3 (v) :=
1 − v4 . Let p, q ∈ ∆↓4 satisfy p1 < q1 , p4 > q4 , and δ2 := S2 (p) − S2 (q) > 0. A qubit catalyst

7


c2 =

1
x
1+x , 1+x


(x ∈ (0, 1]) satisfies p ⊗ c2 ≺ q ⊗ c2 if and only if x obeys the five constraints
S2 (p) − q1
q4
,
x≥
,
q1
p3 + p4 − q4

S2 (p) + xp1 ≤ max S3 (q), S2 (q) + xq1 ,

S2 (p)(1 + x) ≤ max 1, S3 (q) + xq1 ,

p4 + x(p3 + p4 ) ≥ min x(1 − q1 ), q4 + x(q3 + q4 ) .
x≥

(10)

In particular, because all five constraints are non-strict closed inequalities on (0, 1], existence
of a qubit catalyst is decidable in exact rational arithmetic by testing at most 9 rational
candidate endpoints.
(b) Bidirectional Separation Between 2-Copy Conversion and Qubit Catalysis:
 2-Copy Convertible (nmin = 2), Zero Qubit Catalyst (kmin = 3): The rational pair


47
42
9
2
71
14
14
1
p = 100
, 100
, 100
, 100
,
q = 100
, 100
, 100
, 100

satisfies p ̸≺ q, p⊗2 ≺ q ⊗2 (nmin = 2), admits no qubit catalyst (kmin ≥ 3 because the
1
18
1
first and fifth inequalities of (10) require x ≥ 18
71 and x ≤ 4 , contradicting 71 > 4 ),
and admits an explicit rational qutrit catalyst (kmin = 3).
 Single Fixed Qubit Catalyst (kmin = 2), Unbounded Multi-Copy Threshold (nmin (η) →
2
∞): For every η ∈ (0, 25
], define


43
19
21
η,
η,
η,
η
,
q(η) := 1 − 5η, 2η, 2η, η .
(11)
p(η) := 1 − 51
10
20
10
20
η
> 0), the single η-independent qubit
Then p(η) ̸≺ q(η) (S2 (p(η)) − S2 (q(η)) = 20
2
catalyst c∗ = ( 58 , 83 ) deterministically catalyzes p(η)⊗c∗ ≺ q(η)⊗c∗ for every η ∈ (0, 25
],
⊗n
⊗n
yet p(η) ̸≺ q(η) for every integer n satisfying


10(1 − 5η)
10(1 − 5η)
1≤n≤
+ 1 =⇒ nmin (η) >
+ 1 = Ω(1/η) → +∞ (12)
43η
43η

as η → 0+ .
Proof. Part (a). Clearing the common denominator 1 + x > 0, p ⊗ c2 ≺ q ⊗ c2 is equivalent to
Sm (p⊗(1,
 x)) ≤ Sm (q⊗(1, x)) for m = 1, . . . , 7, where Sm (v⊗(1, x)) = maxa+b=m, 0≤a,b≤4 Sa (v)+
xSb (v) . Since p1 < q1 and p4 > q4 , m = 1 (p1 ≤ q1 ) and m = 7 (1 + x(1 − p4 ) ≤ 1 + x(1 − q4 ))
hold automatically.
 At m = 2: max(S2 (p), p1 (1 + x)) ≤ max(S2 (q), q1 (1 + x)). Since S2 (p) > S2 (q) and p1 < q1 ,
1
this holds iff S2 (p) ≤ q1 (1 + x) ⇐⇒ x ≥ S2 (p)−q
.
q1
 At m = 6: passing to complements of size 2, min(p4 (1 + x), x(p3 + p4 )) ≥ min(q4 (1 +
x), x(q3 + q4 )). Since p4 > q4 and p3 + p4 < q3 + q4 , this holds iff x(p3 + p4 ) ≥ q4 (1 + x) ⇐⇒
x ≥ p3 +pq44 −q4 (with denominator p3 + p4 − q4 ≥ p4 > 0).
 At m = 3: since x ≤ 1 and v1 ≥ v2 ≥ v3 , S3 (v ⊗ (1, x)) = max(S3 (v), S2 (v) + xv1 ). As
S3 (p) < S3 (q), m = 3 reduces to S2 (p) + xp1 ≤ max(S3 (q), S2 (q) + xq1 ).
 At m = 4: similarly S4 (v ⊗ (1, x)) = max(1, S3 (v) + xv1 , S2 (v)(1 + x)). Because 1 ≤ 1,
S3 (p)+xp1 < S3 (q)+xq1 , and S2 (p)(1+x) > S2 (q)(1+x) for all x > 0 (so S2 (q)(1+x) cannot
exceed S2 (p)(1 + x) and drops from the right-hand max), m = 4 reduces to S2 (p)(1 + x) ≤
max(1, S3 (q) + xq1 ).

8


 At m = 5: passing to complements of size 3, since x ≤ 1 the bottom-3 sum of v ⊗ (1, x)
equals min x(1 − v1 ), v4 + x(v3+ v4 ) . As 1 − p1 > 1 − q1 , m = 5 reduces to p4 + x(p3 + p4 ) ≥
min x(1 − q1 ), q4 + x(q3 + q4 ) .

Because each constraint in (10) is a Boolean combination of at most two closed linear inequalities
in x, the feasible set is a finite union of closed subintervals of (0, 1] whose endpoints lie among {1}
and the ≤ 8 pairwise intersections of the defining affine functions; hence testing those ≤ 9 rational
1 1
endpoints alone decides feasibility. (On the Jonathan–Plenio benchmark p = ( 52 , 25 , 10
, 10 ), q =
3 2
3 2
1 1 1
( 2 , 4 , 4 , 0), (10) yields the exact window x ∈ [ 5 , 3 ], i.e. t ∈ [ 8 , 5 ].)
47 42
9
2
71 14 14
1
89
85
Part (b). For p = ( 100
, 100 , 100
, 100
) and q = ( 100
, 100 , 100 , 100
), S2 (p) = 100
> 100
= S2 (q)
gives p ̸≺ q, while direct exact rational verification confirms p⊗2 ≺ q ⊗2 (16 entries) and p ⊗ c3 ≺
g
g2
1
9 3 1
1
q ⊗ c3 for the geometric qutrit catalyst c3 = ( 1+g+g
2 , 1+g+g 2 , 1+g+g 2 ) at g = 3 (c3 = ( 13 , 13 , 13 ),
where g ≥ 18
71 is required by S2 and all 11 prefix sums of 1300 p ⊗ c3 lie strictly below those of
1300 q ⊗c3 : 423 < 639, 801 < 852, . . . , 1298 < 1299). Yet in (10), the first constraint requires x ≥
89−71
18
2
11
29
1
15
2 1
1
71 = 71 , while the fifth requires 100 + 100 x ≥ min( 100 x, 100 + 100 x) ⇐⇒ x ≤ max( 18 , 4 ) = 4
(checking 19 < 41 ). Since 18 × 4 = 72 > 71, no x ∈ (0, 1] satisfies (10), proving kmin = 3.
2
For the 1-parameter family (11) with c∗ = ( 58 , 38 ) and any η ∈ (0, 25
], both p(η)⊗c∗ and q(η)⊗
c∗ share the exact descending order (1c1 , 1c2 , 2c1 , 3c1 , 2c2 , 3c2 , 4c1 , 4c2 ) because every adjacent
2
521
229
difference is non-negative on (0, 25
] (the tightest being p1 c2 − p2 c1 = 38 − 160
η ≥ 2000
> 0).
Summing in this exact order yields all seven cumulative gaps as pure positive monomials in η:


7
1
1
11
1
1
3
1
, 10
, 160
, 160
, 80
, 20
, 160
η > 0,
Sm (q(η) ⊗ c∗ ) − Sm (p(η) ⊗ c∗ ) m=1 = 16
2
proving p(η) ⊗ c∗ ≺ q(η) ⊗ c∗ for all η ∈ (0, 25
]. Conversely, for every integer n ≥ 1, the top n + 1
n−1
⊗n
n
entries of p(η) are p1 and n copies of p1 p2 , while the top n + 1 entries of q(η)⊗n are q1n and
η
n copies of q1n−1 q2 (as q2 = q3 = 2η < 1 − 5η = q1 ). Writing s := 10
(p1 = q1 − s, p2 = q2 + 32 s)

n−1
and applying Bernoulli’s inequality pq11
gives
= (1 − qs1 )n−1 ≥ 1 − (n−1)s
q1

q11−n Sn+1 (p(η)⊗n ) − Sn+1 (q(η)⊗n )


p1
q1

n−1

(p1 + np2 ) − (q1 + nq2 )


(n − 1)s
≥ 1−
q1 − s + n q2 + 32 s − (q1 + nq2 )
q1

η 
=
10n(1 − 5η) − (n − 1)(43n − 2)η > 0
200 q1

whenever (n−1)(43n−2)η < 10n(1−5η), equivalently (n−1) 43− n2 η < 10(1−5η), which holds for
every integer n ≥ 1 obeying n − 1 ≤ 10(1−5η)
(since 43 − n2 < 43), i.e. every 1 ≤ n ≤ ⌊ 10(1−5η)
+ 1⌋.
43η
43η
Thus p(η)⊗n ̸≺ q(η)⊗n , proving (12).

5

=

Correlated-Catalysis Floors, 2× Quantum–Classical Gap, and
Uniform No-Go

Allowing residual correlations between system S and catalyst C in the final joint state ρSC
collapses the infinite Rényi hierarchy to the single von Neumann entropy inequality, with residual
mutual information I(S : C)ρ → 0 achievable in the k → ∞ limit [13, 9, 20, 15, 11]. Here we
analyze the spectral majorization correlated-catalysis constraint p⊗c ≺ λ(ρSC ) with exact reduced
states TrC (ρSC ) = ρS (spectrum q ∈ ∆↓d ) and TrS (ρSC ) = ωC (spectrum c ∈ ∆↓k ); this is the
entanglement-LOCC dual of the unital/noisy-operations correlated-catalysis relation λ(ρSC ) ≺
p⊗c studied in [13, 20, 15] (and distinct from mixed-global-state bipartite correlated entanglement
catalysis where the global output is mixed with pure bipartite marginals [9]). Complementing the
general entropy-based correlation trade-offs of Rubboli and Tomamichel [15], we establish exact
9


non-asymptotic trace-distance and mutual-information lower bounds at finite catalyst dimension
k, uncover an exact 2× separation between quantum and classical correlated catalysis, and prove
that maximally entangled (uniform) catalysts can never achieve vanishing correlations even as
k → ∞.
Theorem 5.1 (Correlated-Catalysis Residual Correlation Floors, 2× Gap, and Uniform No-Go
Law). Let d ≥ 2, k ≥ 1, p, q ∈ ∆↓d , and c ∈ ∆↓k . Let ρSC be any bipartite quantum state on
Cd ⊗ Ck with reduced states TrC (ρSC ) = ρS (spectrum q) and TrS (ρSC ) = ωC (spectrum c)
satisfying p ⊗ c ≺ λ(ρSC ).
(a) Finite-k Residual Correlation Floors and Exact 2× Quantum-vs.-Classical Gap:
If p1 > q1 (where uncorrelated catalysis is impossible for all k), then
2(p1 − q1 )
,
k
2(p1 − q1 )2
≥
(bits).
k 2 ln 2

∥ρSC − ρS ⊗ ωC ∥1 ≥ 2(p1 − q1 )c1 ≥
2(p1 − q1 )2 c21
I(S : C)ρ ≥
ln 2

(13)

If ρSC is classical (diagonal in the product eigenbasis of ρS ⊗ ωC , represented by a joint
distribution PSC with marginals q and c), then the trace-distance floor doubles exactly:
∥PSC − q ⊗ c∥1 ≥ 4(p1 − q1 )c1 ≥

4(p1 − q1 )
.
k

(14)

Analogously, if qd > pd , then ∥ρSC −ρS ⊗ωC ∥1 ≥ 2(qd −pd )ck (quantum) and ∥PSC −q⊗c∥1 ≥
4(qd − pd )ck (classical). The quantum factor 2 is sharp among zero-marginal Hermitian
operators (attained by the Bell difference M = |Φ+ ⟩⟨Φ+ | − |Ψ− ⟩⟨Ψ− | on C2 ⊗ C2 , which
has TrC M = TrS M = 0 and ∥M ∥1 = 2λmax (M )), while the classical factor 4 in (14) is
9 9 1
attained with exact equality on p = ( 21 , 16 , 16 , 16 ), q = ( 20
, 20 , 10 , 0), c = ( 12 , 12 ).
(b) Maximally-Entangled (Uniform) Correlated-Catalyst No-Go Law: For every p ̸≺
q and every uniform catalyst ωC = uk (c = ( k1 , . . . , k1 )) of arbitrary dimension k ≥ 1,
2
∆maj (p → q)2 > 0 (bits),
ln 2
(15)

where ∆maj (p → q) := max1≤m≤d−1 Sm (p)−Sm (q) + > 0 is strictly independent of k. Thus
maximally entangled catalysts can never achieve vanishing residual correlation as k → ∞;
equality in ∥ρSC − ρS ⊗ uk ∥1 = 2∆maj (p → q) is attained for every even k = 2m on
9 9 1
p = ( 21 , 16 , 61 , 16 ), q = ( 20
, 20 , 10 , 0).

∥ρSC − ρS ⊗ uk ∥1 ≥ 2 ∆maj (p → q) > 0,

I(S : C)ρ ≥

Proof. Part (a). Since p ⊗ c ≺ λ(ρSC ), λ1 (ρSC ) ≥ λ1 (p ⊗ c) = p1 c1 , while ∥ρS ⊗ ωC ∥∞ = q1 c1 .
Let |v1 ⟩ be a unit top eigenvector of ρSC . By the variational trace-norm formula 21 ∥A∥1 =
max0≤Π≤I Tr(ΠA) for traceless Hermitian A := ρSC − ρS ⊗ ωC , setting Π := |v1 ⟩⟨v1 | yields
1
p 1 − q1
∥ρSC − ρS ⊗ ωC ∥1 ≥ ⟨v1 |ρSC |v1 ⟩ − ⟨v1 |(ρS ⊗ ωC )|v1 ⟩ ≥ p1 c1 − q1 c1 = (p1 − q1 )c1 ≥
,
2
k
1
2
as c1 ≥ 1/k. Quantum Pinsker’s inequality I(S : C)ρ = D(ρSC ∥ρS ⊗ ωC ) ≥ 2 ln
2 ∥ρSC − ρS ⊗ ωC ∥1
yields the second bound in (13). For the tail case qd > pd , λdk (ρSC ) ≤ pd ck < qd ck = λmin (ρS ⊗
ωC ), so choosing Π = I − |vdk ⟩⟨vdk | gives 21 ∥ρSC − ρS ⊗ ωC ∥1 ≥ (qd − pd )ck .
with matrix difference M := PSC − q ⊗ c ∈ Rd×k obeying
P Now suppose ρSC is classical,
P
∗ ∗
j Mij = 0 for all i and
i Mij = 0 for all j. Pick (i , j ) attaining the largest entry of PSC ,
∗
∗
so a := Mi∗ j ∗ = PSC (i , j ) − qi∗ cj ∗ ≥ p1 c1 − q1 c1 = (p1 − q1 )c1 > 0. Partitioning M into four
disjoint blocks around (i∗ , j ∗ ) gives:
X
X
X
X
Mi∗ j = −a,
Mij ∗ = −a,
Mij = −
Mij ∗ = +a.
j̸=j ∗

i̸=i∗

i̸=i∗ , j̸=j ∗

10

i̸=i∗


By the triangle inequality on each of the four disjoint blocks, ∥M ∥1 ≥ |a|+|−a|+|−a|+|a| = 4a ≥
4(p1 − q1 )c1 , proving (14) (and identically 4(qd − pd )ck when picking the minimal entry of PSC ).
Direct evaluation confirms TrC M = TrS M = 0 and ∥M ∥1 = 2 for M = |Φ+ ⟩⟨Φ+ | − |Ψ− ⟩⟨Ψ− |,
9 9 1
while for p = ( 21 , 61 , 16 , 16 ), q = ( 20
, 20 , 10 , 0), u2 = ( 12 , 12 ) (note H(p) ≈ 1.7925 > 1.3690 ≈ H(q)
bits), the joint matrix


1
4
1

(2)
5
PSC := 
1
 20

0
(2)

1
5
1 

4 
1 
20 

0
(2)

1
1
has exact marginals (q, u2 ), satisfies p ⊗ u2 ≺ PSC , and achieves ∥PSC − q ⊗ u2 ∥1 = 4 · 40
= 10
=
4(p1 − q1 )c1 .
Part (b). Pick m ∈ {1, . . . , d − 1} maximizing Sm (p) − Sm (q) = ∆maj (p → q) > 0. Because uk
repeats every eigenvalue k times with weight 1/k, Smk (p⊗uk ) = Sm (p) and Smk (ρS ⊗uk ) = Sm (q)
identically for every k ≥ 1. Let Πmk be the rank-mk projector
onto the top mk eigenvectors of

ρSC . By Ky Fan’s variational principle, Tr Πmk (ρS ⊗ uk ) ≤ Smk (ρS ⊗ uk ) = Sm (q), whereas
Tr(Πmk ρSC ) = Smk (λ(ρSC )) ≥ Smk (p ⊗ uk ) = Sm (p). Hence


1
∥ρSC − ρS ⊗ uk ∥1 ≥ Tr Πmk (ρSC − ρS ⊗ uk ) ≥ Sm (p) − Sm (q) = ∆maj (p → q),
2
and Pinsker’s inequality gives I(S : C)ρ ≥ ln22 ∆maj (p → q)2 . For every even k = 2m, taking
(2m)

(2)

(2m)

PSC := PSC ⊗ um preserves marginals (q, u2m ) and p ⊗ u2m ≺ PSC
(2)
1
= 2∆maj (p → q).
q ⊗ u2m ∥1 = ∥PSC − q ⊗ u2 ∥1 = 10

6

(2m)

while attaining ∥PSC

−

Multi-Copy Probabilistic Ceiling and Catalytic Dominance

Finally, we compare catalytic probabilistic amplification against n-copy parallel LOCC conversion
Pmax (p⊗n → q ⊗n ), proving an exact rank-dependent n-copy ceiling whenever P0 is attained at
ℓ = 2 (and unconditionally for all qutrits d = 3), exact 2-copy super-multiplicativity (P2 > P0 )
versus 3-copy non-monotonicity (P2 > P0 > P3 ), and strict dominance of qubit catalysis over
2-copy conversion across all P0 ∈ (0, 1).
Theorem 6.1 (Multi-Copy Probabilistic Ceiling, Non-Monotonicity, and Hierarchy). Let d ≥ 2
and n ≥ 1.
(a) Rank-r, n-Copy Probabilistic Ceiling (ℓ = 2 or d = 3) and Non-Monotonicity:
For every p, q ∈ ∆↓d with r := rank(q) ∈ {2, . . . , d} and P0 := Pmax (p → q) ∈ (0, 1],
n
1 − 1 − r−1
⊗n
⊗n
r P0
Pmax (p → q ) ≤
,
(16)
1 − r−n
provided P0 is attained at ℓ = 2 (or unconditionally for every p, q ∈ ∆↓3 , where ℓ ∈ {2, 3}
and ℓ = 3 gives Pmax (p⊗n → q ⊗n ) ≤ P0n , which lies at or below (16) and strictly below for
n ≥ 2 and P0 < 1). At n = 2, (16) simplifies to the exact quadratic ceiling
Pmax (p⊗2 → q ⊗2 ) ≤

2rP0 − (r − 1)P02
2r
<
P0 .
r+1
r+1

(17)

On pε = (1 − ε, 2ε , 2ε ) and q = ( 12 , 12 , 0) (d = 3, r = 2, P0 = 2ε ∈ (0, 1]), (17) is attained

4P0 −P02
> P0 for every P0 ∈ (0, 1), whereas at
3
√
4− 11
⊗3
2
3
n = 3 one has Pmax (p⊗3
], exhibiting strict
ε → q ) = 8(3ε − 2ε ) for every ε ∈ (0,
5
⊗2 ) > P
⊗3 → q ⊗3 ) for every
n-copy non-monotonicity Pmax (p⊗2
→
q
(p
→
q)
>
P
(p
max
ε
max
ε
ε

with exact equality Pmax (p⊗2
→ q ⊗2 ) =
ε

11


√

ε ∈ (0, 3−4 7 ). (By contrast, in d ≥ 4 when ℓ ≥ 3 binds—as on the Theorem 4.1(b) witness
⊗2 → q ⊗2 ) = 1 > 319 , confirming that
where P0 = 11
15 at ℓ = 3, r = 4—one can have Pmax (p
375
the ℓ = 2 hypothesis is essential for d ≥ 4.)
(b) Strict All-P0 Dominance of Qubit Catalysis Over 2-Copy Conversion in d = 3:
For every P0 ∈ (0, 1),
p
P0 + 16P0 − 7P02
4P0 − P02
2
P0 < P0 <
<
,
(18)
3
4
where the gap between qubit catalysis and 2-copy conversion is certified identically by

2

9 16P0 − 7P02 − 13P0 − 4P02 = 8P0 (1 − P0 ) 18 − 11P0 + 2P02 > 0.
(19)
Proof. Part (a). Let a := E2 (q) = 1 − q1 . Since rank(q) = r, q1 ≥ 1/r and hence a ≤ r−1
r . When
P0 = E2 (p)/E2 (q) (E2 (p) = P0 a), evaluating (2) at ℓ = 2 on p⊗n → q ⊗n yields
Pmax (p⊗n → q ⊗n ) ≤

E2 (p⊗n )
1 − (1 − P0 a)n
=: Φn (a; P0 ).
=
⊗n
E2 (q )
1 − (1 − a)n

1−y
Writing x := 1 − a ∈ [ 1r , 1) and y := 1 − P0 a ∈ (x, 1) (so 1 − y = P0 (1 − x), i.e. P0 = 1−x
),
n
1−y
differentiating Φn (a; P0 ) = 1−xn with respect to a gives

∂Φn
≥ 0 ⇐⇒ nP0 y n−1 (1 − xn ) ≥ nxn−1 (1 − y n )
∂a
⇐⇒

n−1
n−1
X
X
1 − xn
1 − yn
−j
≥
⇐⇒
x
≥
y −j ,
xn−1 (1 − x)
y n−1 (1 − y)
j=0

j=0

which holds strictly term-by-term for every n ≥ 2 since 0 < x < y < 1 implies x−j > y −j
for all j ≥ 1. Evaluating at a = r−1
r proves (16), and expanding n = 2 gives

P0 )2
1−(1− r−1
r
−2
1−r

=

2rP0 −(r−1)P02
. In d = 3, the only other possible binding index for P0 is ℓ = 3 (P0 = p3 /q3 ), where
r+1
⊗n
E3n (p )/E3n (q ⊗n ) = P0n ≤ P0 ≤ Φn ( r−1
r ; P0 ); the final inequality holds (strictly for n ≥ 2
and P0 ∈ (0, 1)) because for any a ∈ (0, 1), g(P0 ) := 1 − (1 − P0 a)n − P0 (1 − (1 − a)n ) satisfies
g(0) = g(1) = 0 and g ′′ (P0 ) = −n(n − 1)a2 (1 − P0 a)n−2 ≤ 0 (concave on [0, 1]).
For pε = (1 − ε, 2ε , 2ε ) and q = ( 21 , 12 , 0) (r = 2, P0 = 2ε ∈ (0, 1]): at n = 2, q ⊗2 has four equal
⊗2
2
entries 14 and five zeros, so Em (q ⊗2 ) = 5−m
4 (1 ≤ m ≤ 4); meanwhile pε has top entries (1−ε) (1
2
2
4P0 −P02
2ε−ε
⊗2
time), ε(1−ε)
(4 times), and ε4 (4 times), giving exact ratios E2 (p⊗2
,
ε )/E2 (q ) = 3/4 =
2
3
2
2
4P
−P
(3ε−ε )/2
0
ε
⊗2
⊗2
0
E3 (p⊗2
= 23 P0 − 14 P02 ≥
, and E4 (p⊗2
ε )/E3 (q ) =
ε )/E4 (q ) = 1/4 = 4ε =
3
1/2
4P −P 2
4P0 −P02
⊗2
2P0 > 03 0 . Hence Pmax (p⊗2
> P0 identically. At n = 3, q ⊗3 has eight
ε → q ) =
3
1
⊗3
3
equal entries 8 , and pε has top entry (1 − ε) (1 time) followed by 2ε (1 − ε)2 (6 times); at
3
2
2
3
m = 8 (the last nonzero entry of q ⊗3 ), E8 (p⊗3
ε ) = 1 − (1 − ε) − 3ε(1 − ε) = 3ε − 2ε and
E8 (q ⊗3 ) = 81 , yielding ratio 8(3ε2 − 2ε3 ) (which is the global minimum over m = 1, . . . , 8 for
√
24
⊗3
2
3
2
every ε ∈ (0, 4−5 11 ], since E2 (p⊗3
ε )/E2 (q ) − 8(3ε − 2ε ) = 7 ε(5ε − 8ε + 1) ≥ 0 and affinity
⊗3
⊗3
of Em (pε ) on m ∈ [2, 8]—because entries 2 through 7 of pε are equal—makes its ratio to linear
monotone on [2, 8], hence minimized at an endpoint m ∈ {2, 8}). Comparing
Em (q ⊗3 ) = 9−m
8
√
√
√
2
3
8(3ε − 2ε ) < 2ε ⇐⇒ 8ε2 − 12ε + 1 > 0 ⇐⇒ ε < 3−4 7 (with 3−4 7 < 4−5 11 ) proves strict

non-monotonicity.
4P −P 2
Part (b). For P0 ∈ (0, 1), P02 < P0 < 03 0 follows from P0 (1 − P0 ) > 0. For the final strict
√
p
P + 16P0 −7P02
4P −P 2
inequality, 0
> 03 0 ⇐⇒ 3 16P0 − 7P02 > 13P0 −4P02 > 0, which upon squaring
4
reduces to (19), strictly positive for all P0 ∈ (0, 1) since 8(18 − 11P0 + 2P02 ) = (4P0 − 11)2 + 23 >
0.

12


(a) Qutrit (d = 3) Conversion Hierarchy vs. P0 (b) Fixed Qubit c∗ = ( 58 , 38 ) vs. nmin (η)
q
P0 + 16P0 −7P02
4
4P0 −P02
3

Optimal Probability Pmax

2-copy LOCC (r = 2):

Required Copies nmin / Dim. kmin

Qubit catalysis:

Single-copy Vidal P0
Independent 2-copy P02
1.0
( 72 , 47 ): √PPc =

0.8

q

0

8
7

0.6
0.4
0.2
0.0
0

0.2

0.4

0.6

0.8

1.0

P0

Exact Sn+1 lower bound on nmin (η)
10(1−5η)
+1
43η
Fixed qubit catalyst c∗ = ( 58 , 83 ) (kmin = 2)

Bernoulli bound

25
20
15
10
5
0
12.5

25

50

75

100 1/η

Figure 1: Exact probabilistic catalysis hierarchy and unbounded catalyst-vs.-multi-copy separation. (a) Qutrit (d = 3) global hierarchy (Theorems 3.1 and 6.1): qubit catalysis (blue) strictly
dominates 2-copy LOCC (teal), single-copy Vidal
P02 (red) for every
pP0 (gray),∗and∗ independent
2 4
P0 ∈ (0, 1), hitting its unique square-root peak 8/7 at (P0 , Pc ) = ( 7 , 7 ) (orange). (b) Linear
multi-copy divergence nmin (η) → ∞ (blue, with analytic Bernoulli floor in red) on the d = 4
family (11) despite deterministic catalysis by the single η-independent qubit catalyst c∗ = ( 58 , 38 )
(kmin = 2, teal; Theorem 4.1).

7

Independent Verification Artifacts and Scope Boundary

All quantitative pillars of Theorems 2.1–6.1 are backed by two independent verification artifacts
in https://github.com/lluiseriksson/quantum-entanglement-catalysis-geometry:
1. Standalone Zero-Mathlib Lean 4.36.0 Formalization
(lean/QuantumEntanglementCatalysis.lean, lean/AuditAxioms.lean): Contains 26 formally
proved cleared-denominator integer algebraic and positivity theorems compiled with
-DwarningAsError=true, zero sorry, zero external imports, and audited via #print axioms to
depend exclusively on Lean 4 core axioms:
 Theorem 2.1 & Corollary 2.1 (5 theorems): tail_convexity_jensen_split,
universal_k_ck_amplification_ceiling, sharp_k2_d4_all_t_majorization,
sharp_all_k_family_identities, and max_entangled_useless_and_unbounded_amplification.
 Theorem 3.1 (4 theorems): qutrit_qubit_core_factorization,
qutrit_qubit_envelope_discriminant_and_beats_P0, qutrit_qubit_sqrt_peak_8_over_7, and
d3_renyi_half_strictly_below_one.
 Theorem 4.1 (6 theorems): d4_qubit_polytope_denominators_pos,
witness_2copy_yes_qubit_cat_no_certificate, fixed_qubit_catalyst_family_ordering,
fixed_qubit_catalyst_family_all_7_majorization,
fixed_qubit_catalyst_nmin_bernoulli_divergence, and jonathan_plenio_exact_qubit_window.
 Theorem 5.1 (5 theorems): correlated_catalysis_c1_floor,
classical_zero_marginal_4block_doubling, correlated_catalysis_exact_saturation_4x2,
uniform_catalyst_nogo_k_independent, and correlated_catalysis_tail_obstruction.
 Theorem 6.1 (6 theorems): multicopy_n2_rank_r_ceiling_identity,
multicopy_2copy_beats_single_copy_strict, multicopy_3copy_nonmonotonicity_below_P0,
qubit_catalysis_beats_2copy_all_P0, multicopy_n2_ceiling_le_one, and
d3_vs_d4_dimensional_phase_transition.

13


2. Zero-Float Exact Symbolic and Rational Suite
(scripts/verify_quantum_entanglement_catalysis.py,
tests/test_quantum_entanglement_catalysis.py): Six pytest test functions using exact rational
and symbolic SymPy arithmetic exclusively, enforced by a static AST audit
(ZERO_FLOAT_AST_CLEAN):
 Exact all-k (k = 2, 3, 4, 5, 6, dimensions d = 4, . . . , 8) deterministic sharpness
(k)
verification of Pmax (p(k) (t) → q (k) (t)) = kt = kck (t) and maximally entangled
catalyst uselessness;
√
p
P + 16P0 −7P02
 Exact symbolic derivation of the qutrit–qubit envelope 0
, unique 8/7
4
peak at P0∗ = 27 , and all-α Rényi ceilings at α ∈ {−2, −1, 0, 12 };
 Exact rational d = 4 polytope checks (Jonathan–Plenio window [ 53 , 23 ]),
2-copy-yes/qubit-no/qutrit-yes witness, symbolic all-7 majorization for fixed
1
c∗ = ( 58 , 83 ), and exact Sn+1 violations up to n = 23 at η = 100
;
 Exact 4 × 2, 4 × 4, and 4 × 6 classical correlated-catalysis matrices saturating
1
∥Pk − q ⊗ uk ∥1 = 2∆maj = 10
and the exact 4 × 4 zero-marginal Bell operator
achieving ∥M ∥1 = 2λmax (M );
 Exact 2-copy and 3-copy Vidal probabilities confirming
4P −P 2
P2 = 03 0 > P0 > P3 = 8(3ε2 − 2ε3 ) and symbolic verification of the quartic
hierarchy gap (19).

Scope Boundary and Open Problems
Our exact laws address bipartite pure-state deterministic and probabilistic LOCC catalysis, multicopy LOCC activation, and correlated catalysis under the pure-state majorization spectrum condition p ⊗ c ≺ λ(ρSC ). Four open questions emerge naturally:
1. Exact qutrit (d = 3) envelope for k ≥ 3 catalysts: While Theorem 3.1(a) closes
d = 3, k = 2 completely and Theorem 3.1(b) bounds all k ≥ 1 via PRényi (p → q), determining
whether supk,c Pmax (p ⊗ c → q ⊗ c) = PRényi (p → q) holds identically in d = 3 (and closing
the exact finite-k envelope for k ≥ 3) remains open.
2. Minimal dimension dmin (k) for saturating P0 = kck : Theorem 2.1(b) saturates P0 =
kck in dimension d = k + 2 for every k ≥ 2; whether d = 4 already suffices to saturate
P0 = kck for k ≥ 3 remains open.
3. Sharp universal lower bound on kmin (p → q) across ∆↓4 : Characterizing the exact
minimal catalyst dimension kmin as a closed function of (p, q) near the boundary of the
Turgut–Klimesh Rényi cone remains open.
4. Exact quantum saturation of 2(p1 − q1 )/k in correlated catalysis: Theorem 5.1(a)
proves the sharp factor 2 on zero-marginal Hermitian Bell operators and saturates the
classical factor 4 explicitly; constructing an exact bipartite quantum state ρSC with p ⊗ c ≺
λ(ρSC ) achieving ∥ρSC − ρS ⊗ ωC ∥1 < 4(p1 − q1 )c1 (down to 2(p1 − q1 )c1 ) is an inviting
quantum marginal problem.

Acknowledgments and AI-Assistance Disclosure
The author thanks the open-source Lean 4 and SymPy communities for verification tooling. Computational exploration, Lean 4 formalization drafting, zero-float symbolic verification scripting,
and manuscript typesetting were assisted by Google Antigravity, with all mathematical statements, proofs, and verification artifacts audited and approved by the author.
14


References
[1] G. Aubrun and I. Nechita, Catalytic majorization and ℓp norms, Commun. Math. Phys. 278,
133–144 (2008).
[2] S. Bandyopadhyay, V. Roychowdhury, and U. Sen, Classification of nonasymptotic bipartite
pure-state entanglement transformations, Phys. Rev. A 65, 052315 (2002).
[3] S. Daftuar and M. Klimesh, Mathematical structure of entanglement catalysis, Phys. Rev. A
64, 042314 (2001).
[4] C. Datta, T. V. Kondra, M. Miller, and A. Streltsov, Catalysis of entanglement and other
quantum resources, Rep. Prog. Phys. 86, 116002 (2023).
[5] R. Duan, Y. Feng, X. Li, and M. Ying, Multiple-copy entanglement transformation and
entanglement catalysis, Phys. Rev. A 71, 042319 (2005).
[6] Y. Feng, R. Duan, and M. Ying, Catalyst-assisted probabilistic entanglement transformation,
IEEE Trans. Inf. Theory 51, 1090–1101 (2005).
[7] D. Jonathan and M. B. Plenio, Entanglement-assisted local manipulation of pure quantum
states, Phys. Rev. Lett. 83, 3566–3569 (1999).
[8] M. Klimesh, Inequalities that collectively completely characterize the catalytic majorization
relation, arXiv:0709.3680 (2007).
[9] T. V. Kondra, C. Datta, and A. Streltsov, Catalytic transformations of pure entangled states,
Phys. Rev. Lett. 127, 150503 (2021).
[10] P. Lipka-Bartosik and P. Skrzypczyk, Catalytic quantum teleportation, Phys. Rev. Lett. 127,
080502 (2021).
[11] P. Lipka-Bartosik, H. Wilming, and N. H. Y. Ng, Catalysis in quantum information theory,
Rev. Mod. Phys. 96, 025005 (2024).
[12] A. W. Marshall, I. Olkin, and B. C. Arnold, Inequalities: Theory of Majorization and Its
Applications, 2nd ed., Springer, New York (2011).
[13] M. P. Müller, Correlating thermal machines and the second law at the nanoscale, Phys. Rev.
X 8, 041051 (2018).
[14] M. A. Nielsen, Conditions for a class of entanglement transformations, Phys. Rev. Lett. 83,
436–439 (1999).
[15] R. Rubboli and M. Tomamichel, Fundamental limits on correlated catalytic state conversions,
Phys. Rev. Lett. 129, 120506 (2022).
[16] Y. R. Sanders and G. Gour, Necessary conditions for entanglement catalysts, Phys. Rev. A
79, 054302 (2009).
[17] X. Sun, R. Duan, and M. Ying, The existence of quantum entanglement catalysts, IEEE
Trans. Inf. Theory 51, 75–80 (2005).
[18] S. Turgut, Catalytic transformations for bipartite pure states, J. Phys. A: Math. Theor. 40,
12185–12212 (2007).
[19] G. Vidal, Entanglement of pure states for a single copy, Phys. Rev. Lett. 83, 1046–1049
(1999).
[20] H. Wilming, Entropy and reversible catalysis, Phys. Rev. Lett. 127, 260402 (2021).

15
