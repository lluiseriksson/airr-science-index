# Exponentially Sharper Rational LP Gaps, Effective Payoff-Rank Support Compression, and Sharp b-ary Matching-Tree PPAD-Hardness for Extensive-Form NFCE

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/](https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/ARR-2026-6WVCZF6C6291YANZ-v2.pdf](https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/ARR-2026-6WVCZF6C6291YANZ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6WVCZF6C6291YANZ` (`v2`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Computer and information sciences, Mathematics
- **AIRR-RATING-1.4 Screening:** 5.95/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266wvczf6c6291yanz.v2](https://n2t.net/ark:/77985/a1arr20266wvczf6c6291yanz.v2)

## How to Cite

> Lluis Eriksson (2026). Exponentially Sharper Rational LP Gaps, Effective Payoff-Rank Support Compression, and Sharp b-ary Matching-Tree PPAD-Hardness for Extensive-Form NFCE. AIRR.SCIENCE, ARR-2026-6WVCZF6C6291YANZ (v2). https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/

```bibtex
@article{arr_2026_6wvczf6c6291yanz,
  author  = {Lluis Eriksson},
  title   = {{Exponentially Sharper Rational LP Gaps, Effective Payoff-Rank Support Compression, and Sharp b-ary Matching-Tree PPAD-Hardness for Extensive-Form NFCE}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6WVCZF6C6291YANZ (v2)},
  url     = {https://airr.science/papers/ARR-2026-6WVCZF6C6291YANZ/},
}
```

## Abstract

Upgrades ARR-2026-6WVCZF6C6291YANZ v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/ExtensiveFormNFCEV2.lean, 52/52 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_nfce_v2.py, pytest -W error).

## Full Text

--- Page 1 ---
AIRR.SCIENCE · ARR-2026-6WVCZF6C6291YANZ v2 · arr:version:713312e5-cf20-4c25-bc1a-36fc2c17b2cf
Exponentially Sharper Rational LP Gaps, Effective
Payoff-Rank Support Compression, and Sharp b-ary
Matching-Tree PPAD-Hardness for Extensive-Form
NFCE
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
13 December 2026
Abstract
Cheval, Horn, Paul, and Shirmohammadi [3] recently resolved a major open problem in
algorithmic game theory by placing exact normal-form correlated equilibrium (NFCE) computation
in finite n-player perfect-recall extensive-form games inside PPAD, with output support at most
K = 1 + Pn
i=1 di(di + 1), and establishing PPAD-completeness for two-player games under the
quadratic support bounds κd = (d1 + 1)(d2 + 1) and κ+ = max{κd, ⌊|V |2/36⌋}. We strengthen
every quantitative pillar of their framework, provide a self-contained formulation of all game-
theoretic interfaces, and resolve structural optimality and infeasibility questions left open by their
analysis.
First (Theorem 2.1), we replace the tree-wide denominator product B = Q
r∈R den(r) with
the exact path-LCM denominator L = lcmz,i den(pc(z)ui(z)) | B (cutting denominator bit-length
on depth-10 fair-coin binary chance trees with uniform payoff denominator D ∈{2, 10, 100}
by 341.25×, 632.14×, and 920.76×, respectively) and apply Cramer’s rule with an unscaled
probability-simplex row and column-norm Hadamard estimation on the active support of size
r ≤K: every nonzero LP optimum satisfies t∗(S) ≥(√r(1 + rL2)r/2L)−1, halving the dimension
exponent. Defining the explicit binary-accuracy dyadic rational εdyadic(K, L) := 2−pdyadic(K,L) ≤
1
2ηsharp(K, L) where pdyadic(K, L) := ⌈1
2 log2(4K(1 + KL2)KL2)⌉, we prove universal strict
dominance εdyadic(K, L) > εCHPS(K, B) for all K ≥1 and B ≥L ≥2, cut oracle precision bit-
budgets from Θ(K·|Z|(log Dc+n log D)) to Θ(K(h log Dc+log D+log K)) (Θ(K(h+log D+log K))
for fair coins, yielding an asymptotic Θ(|Z|/h) speedup under stated regime hypotheses and
8.51×–141.90× on explicit depth-2 to depth-6 trees), and close the r = 2 tightness gap down to
the exact leading constant 1/4 via t∗(S) = 1/(L(L+2)) (2-player 2×2) and t∗(S) = 1/(4L(L−1))
(3-player 2 × 2 × 2) matching the | det(A′)| ≤4L lower bound 1/(4L2) with ratio L/(L −1) →1.
Second (Theorem 2.2), we prove the exact two-player support collapse 2(K −κd) = d2
1 + d2
2 +
(d1 −d2)2 ≥0 and introduce the polynomial-time computable effective payoff-deviation rank
ri ≤di, compressing the general n-player Carathéodory support bound to Keff = min
Q
i(di +
1), 1 +P
i(di + 1)ri

≤K. We give a complete self-contained proof via sequence-form {−1, 0, +1}
kernel bases, Bareiss fraction-free Gaussian elimination with Hadamard minor bit-length bound
O(ri log(riLi)), and explicit player-prefix factorization Eα>t[eΨ(τ≤t, τ>t)].
Third (Theorem 2.3 and Proposition 2.4), we eliminate the power-of-two restriction m = 2k
via arbitrary-m balanced binary matching trees (|V | = 6m −5, N = 3m −2, di = m −1 for
all m ≥2), provide a self-contained first-principles proof of the matching-tree entropy–Pinsker
decoder with exact regret constant NashRegretG ≤
q
1
2 ln(κ/m2) parametrized in arbitrary
source regret scale c0 ≥1 (ζ < 1/(c0r)), and shrink hardness tree sizes by 8.44×–15.93× (κd)
and 43.79×–86.49× (κ+) at c0 = 1. We establish global mixed-arity optimality over all rooted
matching trees (|V | ≥6m −5 iff every internal degree kv ∈{2, 3}, with ternary b = 3 halving
matching info sets; N ≥3m −2 iff every kv = 2). We prove PPAD-completeness under the
leaf-count bound κN+ := max{κd, ⌊N 2/9⌋} (with κN+ = κN on every reduction instance with
r ≥3, and hardness asymptotic in r), while explicitly proving that pure κN = ⌊N 2/9⌋is infeasible
1


--- Page 2 ---
(not even total) on Mm for every m ≥2 with shortfall ⌈(12m −4)/9⌉≥2. Finally, we exhibit
explicit 2m2-support (c = 1/18, Nash regret 1/12) and 2q-player m2-support parallel-chance
barriers. All finite algebraic, divisibility, cleared-square, primal–dual, and combinatorial claims are
machine-checked by 52 pure Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice,
0 ofReduceBool, 0 warnings; Trust Boundary in Table 3), 16 zero-float exact-Q/Z SHA-256
certificates (AST_AUDIT = (0, 0, 0)), and 88 adversarial pytest checks.
Contents
1
Introduction and Version 2 Revision Notice
2
1.1
Version 2 Revision & Erratum Notice . . . . . . . . . . . . . . . . . . . . . . . . . . .
3
2
Self-Contained Extensive-Form NFCE Framework and Main Theorems
3
2.1
Extensive-Form Notation and Conceptual Interfaces
. . . . . . . . . . . . . . . . . .
3
2.2
Statements of the Main Theorems
. . . . . . . . . . . . . . . . . . . . . . . . . . . .
5
3
Proof of Theorem 2.1: Path-LCM, Dyadic Rounding, and Exact r = 2 Tightness
8
4
Proof of Theorem 2.2: Sequence-Form Bareiss Compression and Prefix Factoriza-
tion
10
5
Proofs of Theorem 2.3 and Proposition 2.4
12
6
Formal Verification, Lean 4.36.0 Trust Boundary, and Cryptographic Repro-
ducibility
15
7
Conclusion
16
1
Introduction and Version 2 Revision Notice
Computing an exact normal-form correlated equilibrium (NFCE) in finite multiplayer extensive-form
games of imperfect information and perfect recall had long stood open between polynomial-time
extensive-form correlated equilibrium (EFCE) computation [9, 6, 7] and PPAD-complete Nash
equilibrium computation [2, 5]. Cheval, Horn, Paul, and Shirmohammadi [3] recently resolved this
problem by placing exact NFCE computation inside PPAD for arbitrary numbers of players n (with
output support at most K = 1 + Pn
i=1 di(di + 1)) via a two-stage pipeline—invoking Etessami’s
weak approximate-Nash PPAD oracle [5], compressing the product of Koller–Megiddo realization-
equivalent strategies [8] via sequential Carathéodory basic feasible solutions (BFS), and reweighting
via a compact sequence-form LP—and proving two-player PPAD-completeness under the quadratic
support bounds κd = (d1 + 1)(d2 + 1) and κ+ = max{κd, ⌊|V |2/36⌋}.
Four structural and quantitative questions arise immediately from [3]:
1. Uniform rational LP gap and dyadic oracle precision: Can the tree-wide denominator product
B = Q
r∈R den(r) (which grows exponentially in |Z| on chance trees) and the (K + 1)K+1
Hadamard exponent be sharpened while supplying an explicit binary-encoded dyadic rational
εdyadic to Etessami’s oracle? How tight is the resulting gap at r = 2?
2. Effective support compression in polynomial bit-time: Can K = 1 + P
i di(di + 1) be compressed
using the payoff-weighted deviation subspace of rank ri ≤di while provably preserving polynomial
bit-lengths during exact rational Gaussian elimination and preserving player-prefix factorization
in sequential Carathéodory BFS?
3. Matching-tree optimality, parametric hardness size, and leaf-count bounds: Is m = 2k necessary?
What are the exact global minimum node and leaf counts over all rooted matching trees (including
mixed branching arities)? Does a leaf-count bound κN = ⌊N2/9⌋yield PPAD-completeness, or
must it be paired with κd as κN+ = max{κd, κN}?
2


--- Page 3 ---
4. Structural barriers beyond quadratic support: Why does the marginal-product matching-tree
decoder fail at support 2m2, and can chance-selected parallel matching branches amplify support
lower bounds past m2?
Table 1 summarizes our answers to all four questions.
1.1
Version 2 Revision & Erratum Notice
This Version 2 manuscript (arr:version:713312e5-cf20-4c25-bc1a-36fc2c17b2cf) supersedes
Version 1 (arr:version:904b7396-5262-4a36-8f6b-6bba04f262d9) and addresses every material
objection, proof gap, and minor imprecision identified during adversarial v1 audit:
1. Retraction of pure κN completeness overclaim and proof of infeasibility: In v1, the
Abstract, Table 1, and Conclusion erroneously stated PPAD-completeness under pure κN =
⌊N2/9⌋, whereas Theorem 3(c) only establishes completeness under κN+ = max{κd, κN}. We
strictly state κN+ everywhere completeness is claimed, add Proposition 2.4 proving that pure
κN-NFCE is infeasible (not even total) on every binary matching tree Mm (m ≥2), and clarify
that r ≥3 is the exact threshold for the tree-size inequality κN ≥κd on reduction instances while
PPAD-hardness is asymptotic in r (fixed-r bimatrix Nash lies in P).
2. Dyadic rational oracle accuracy εdyadic: Replaced the generically irrational ε∗
Γ = 1
2ηsharp(K, L)
with the explicit dyadic rational εdyadic(K, L) = 2−pdyadic(K,L) ≤1
2ηsharp(K, L), certified via cleared-
square integer arithmetic in Lean 4.36.0 to strictly beat εCHPS(K, B) for all K ≥1, B ≥L ≥2.
3. Self-contained interfaces and parametric c0-hardness:
Section 2 explicitly states
the conceptual reweighting LP, the sequential Carathéodory BFS contract, and a complete
first-principles proof of the matching-tree entropy–Pinsker–Nash-regret decoder (proving
NashRegretG ≤TV(ν, ν1 ⊗ν2) ≤
q
1
2 ln(κ/m2) with exact constant 1/2 and no hidden L1 = 2 TV
loss), parametrized in arbitrary source regret constant c0 ≥1 (ζ < 1/(c0r)).
4. Complete proof of Theorem 2.2(a) and real polynomial-time implementation: Explicitly
proves the {−1, 0, +1} sequence-form kernel basis Gi, Bareiss/Hadamard polynomial bit-length
bound O(ri log(riLi)), and per-stage player-prefix factorization Eα>t[ eΨ(τ≤t, τ>t)], and executes
the actual Bareiss sequence-form algorithm and prefix-factorized Carathéodory BFS in Python
(cert05, cert06).
5. Closed r = 2 tightness gap and global mixed-arity tree optimality: Upgraded Theo-
rem 2.1(c) from v1’s 1/(2L) realization (which left an O(L) gap to 1/(4L2)) to exact 1/(L(L + 2))
(2-player) and 1/(4L(L−1)) (3-player, asymptotically matching 1/(4L2) to exact leading constant
1/4), and upgraded Theorem 2.3(b) to global mixed-arity optimality over all rooted matching
trees (while explicitly stating m ≡1 (mod b −1) for uniform full b-ary trees).
6. Fixed asymptotics, explicit benchmark specifications, Trust Boundary, and verbatim
SHA-256 digests: Corrected Table 1’s depth-h bit budget to Θ(K(h + log D + log K)) (general
Θ(K(h log Dc + log D + log K))), proved the Θ(|Z|/h) asymptotic speedup under explicit regime
hypotheses, replaced all under-documented v1 benchmarks (eliminating the undefined “884×”
endpoint) with explicit game trees in Table 2, stated the exact terminal-denominator hypothesis
in Theorem 2.1(a), bundled all complete Lean 4.36.0/Python/pytest/certificate artifacts inside
the deposit, added a Lean 4.36.0 Trust Boundary (Table 3), and printed all individual SHA-256
digests verbatim (Table 4).
2
Self-Contained Extensive-Form NFCE Framework and Main
Theorems
2.1
Extensive-Form Notation and Conceptual Interfaces
Let Γ = (V, E, Z, I, A, pc, u) be a finite n-player extensive-form game with imperfect information
and perfect recall, where V is the node set, Z ⊂V is the set of N = |Z| terminal leaves, pc(z) =
Q
e∈pathc(z) pe ∈Q>0 is the chance-path probability of reaching leaf z, and ui(z) ∈Q ∩[0, 1] is
3


--- Page 4 ---
Table 1: Quantitative and structural improvements over Cheval, Horn, Paul, and Shirmohammadi [3].
Every finite algebraic, divisibility, cleared-square, primal–dual, and combinatorial claim is verified by
52 pure Init-only Lean 4.36.0 theorems and 16 zero-float certificates (Trust Boundary in Table 3).
Quantity /
Property
Cheval et al. [3]
Present Work (v2)
Denominator scale
in LP gap
Tree-wide product
B = Q
r∈R den(r)
Path-LCM L = lcmz,i den(pc(z)ui(z)) | B (depth-10:
341.25×–920.76× fewer bits for D ∈{2, 10, 100})
Uniform LP gap
lower bound
((K + 1)B)−(K+1)
ηsharp(K, L) = (
√
K(1 + KL2)K/2L)−1; dyadic
εdyadic = 2−pdyadic > εCHPS ∀K ≥1, B ≥L ≥2
Depth-h oracle bit
budget (Dc = 2,
payoff den. D)
Θ(K · |Z|(1 + n log D))
Θ(K(h + log D + log K)) (general
Θ(K(h log Dc + log D + log K)); Θ(|Z|/h) speedup;
8.51×–141.90× in Table 2)
Exact r = 2 LP
tightness
27L3 det. ceiling
| det(A′)| ≤4L (t∗≥
1
4L2 ); realized at
1
L(L+2) (n = 2) and
1
4L(L−1) (n = 3, ratio
L
L−1 →1)
General n-player
support
K = 1 + P
i di(di + 1)
Keff = min(Q
i(di + 1), 1 + P
i(di + 1)ri) ≤K via Bareiss
sequence form + prefix-factorized BFS
2-player gap K vs.
κd
Implicit K ≥κd
Exact identity 2(K −κd) = d2
1 + d2
2 + (d1 −d2)2 ≥0 (zero iff
d1 = d2 = 0)
Hardness labels m
Power of two m = 2k only
Arbitrary integer m ≥2 (|V | = 6m −5, N = 3m −2);
parametric in c0 ≥1 (ζ < 1/(c0r))
Hardness tree size
(κd / κ+ at c0 = 1)
m = 2⌈log2(8r3)⌉/ 2⌈log2(8r4)⌉
8.44×–15.93× (r ∈[2, 25]) / 43.79×–86.49× (r ∈[5, 25])
smaller |V |
Matching-tree
branching
optimality
Binary b = 2 only
Global mixed-arity: |V | ≥6m −5 iff all kv ∈{2, 3} (b = 3
halves |Ii|); N ≥3m −2 iff all kv = 2
Leaf-count bound
κN+ vs. pure κN
Not analyzed
κN+ = max{κd, ⌊N 2/9⌋} PPAD-complete (κN+ = κN for
r ≥3); pure κN infeasible on Mm ∀m ≥2
Structural barriers
Open beyond 1/36 and m2
Explicit 2m2 BoS NFCE (c = 1/18, regret 1/12; (1/36, 1/18)
open) & 2q-player m2 chance-parallel NFCE
player i’s normalized terminal payoff at z. For each player i ∈[n], let Ii be player i’s information
sets with action sets A(I) (|A(I)| ≥2), sequence set Σseq
i
= {∅} ∪{(I, a) : I ∈Ii, a ∈A(I)} of
size mseq
i
= 1 + P
I∈Ii |A(I)|, realization-polytope affine dimension di = P
I∈Ii(|A(I)| −1), pure-
plan set Σi = Q
I∈Ii A(I), and compatibility indicator χi(σi, z) ∈{0, 1}. On a pure-plan profile
τ = (τ1, . . . , τn) ∈Σ := Qn
i=1 Σi, player i’s expected payoff is
Ui(τ) =
X
z∈Z
pc(z) ui(z)
n
Y
j=1
χj(τj, z) ∈[0, 1].
(1)
For any distribution µ ∈∆(Σ), the unnormalized deviation gain of player i switching from recom-
mended plan σi to σ′
i ∈Σi is
Ri,σi,σ′
i(µ) :=
X
τ:τi=σi
µ(τ)
Ui(σ′
i, τ−i) −Ui(τ)

=
X
z∈Z
pc(z) ui(z)
χi(σ′
i, z) −χi(σi, z)
 Eµ
h
1{τi = σi}
Y
j̸=i
χj(τj, z)
i
.
(2)
A distribution µ ∈∆(Σ) is an exact NFCE if Ri,σi,σ′
i(µ) ≤0 for all i, σi, σ′
i, and an unnormalized
ε-NFCE if Ri,σi,σ′
i(µ) ≤ε for all i, σi, σ′
i.
To make all proofs self-contained without requiring external inspection of [3], we record the three
exact interfaces used by Theorems 2.1–2.3:
1. Conceptual Reweighting LP (Interface [3, Eq. (11) & Lemma 13]): Given a nonempty
4


--- Page 5 ---
finite support S = {τ 1, . . . , τ k} ⊆Σ, define t∗(S) as the optimal value of
min
µ∈Rk, t∈R t
subject to
k
X
j=1
µj = 1,
µj ≥0 (j ∈[k]),
0 ≤t ≤1,
k
X
j=1
1{τ j
i = σi}
Ui(σ′
i, τ j
−i) −Ui(τ j)
µj −t ≤0
(∀i ∈[n], σi ∈πi(S), σ′
i ∈Σi).
(3)
By Koller–Megiddo sequence-form duality [8, 3], the exponentially many constraints over σ′
i ∈Σi
are equivalent to a polynomially sized LP with dual sequence-form variables whose projection
onto (µ, t) is identical to (3), hence sharing the exact same optimum t∗(S) and feasible set at
t = 0.
2. Sequential Carathéodory BFS Contract (Interface [3, Algorithm 1]): Given mixed
strategies αi on supports Ai ⊆Σi (|Ai| = mi ≤di + 1) and any feature map eΨ : Qn
i=1 Ai →QD
whose prefix expectations eΨ(t)(τ≤t) := Eτ>t∼α>t[ eΨ(τ≤t, τ>t)] are computable in polynomial bit-
time for every t ∈[n], sequential Carathéodory BFS starts at µ(1) = α1 and at stage t →t + 1
expands µ(t) ⊗αt+1 (support ≤(D + 1)mt+1) and computes an exact rational basic feasible
solution µ(t+1) of support ≤D + 1 preserving E[ eΨ(t+1)] and P µ = 1. At t = n, µ0 := µ(n)
satisfies | supp(µ0)| ≤D + 1 and Eµ0[ eΨ] = EN
i αi[ eΨ].
3. Parametric Two-Player Source-Game PPAD-Hardness Interface: By Chen–Deng–
Teng [2], for any fixed constant c0 ≥1, computing a (1/(c0r))-approximate Nash equilibrium
in r × r bimatrix games G = (P, Q) with P, Q ∈([0, 1] ∩Q)r×r is PPAD-hard as r →∞(via
standard polynomial padding of r−c-Nash hardness). We prove the matching-tree decoder directly
from first principles in Lemma 5.1 below, parametrized cleanly in c0 ≥1.
2.2
Statements of the Main Theorems
Theorem 2.1 (Exponentially Sharper Uniform Rational LP Gap, Dyadic Oracle Accuracy, and
Exact r = 2 Realizations). Assume terminal payoffs are normalized to [0, 1]. Define the playerwise
and global path-LCM denominators
Li := lcmz∈Z den
pc(z) ui(z)
,
L := lcmi∈[n] Li.
(4)
Then:
(a) (Divisibility, Chance-Tree Separation, and Exact Denominator Hypothesis). L divides the
tree-wide denominator product B = Q
r∈R den(r) of [3]. On an n-player (n ≥2) complete
depth-h binary chance tree (N = |Z| = 2h leaves, 2(N −1) chance edges each of denominator
Dc ≥2) with terminal payoff denominators Di,z := den(ui(z)) ≥1,
log2 B = 2(N −1) log2 Dc +
X
z∈Z
n
X
i=1
log2 Di,z,
log2 L ≤h log2 Dc + log2 lcmz,i Di,z.
In particular, when every terminal payoff has exact denominator Di,z = D ≥2 (no integer 0/1
payoffs), log2 B = 2(N −1) log2 Dc + nN log2 D while log2 L ≤h log2 Dc + log2 D. At n = 2,
h = 10, Dc = 2: binary bit-lengths drop from 4095 to 12 bits (341.25×) for D = 2, from 8850
to 14 bits (632.14×) for D = 10, and from 15653 to 17 bits (920.76×) for D = 100 (Lean
Theorems 1–7, cert02).
(b) (Unscaled-Simplex Column-Hadamard Gap and Binary Dyadic Oracle Precision). For every
nonempty finite support S ⊆Σ with |S| ≤K, let r := | supp(µ∗)| ∈{1, . . . , |S|} be the active
support size of an optimal vertex (µ∗, t∗) of (3). Then either t∗(S) = 0 or
t∗(S) ≥ηsharp(r, L) :=
1
√r (1 + rL2)r/2 L ≥
1
√
K (1 + KL2)K/2 L
=: ηsharp(K, L).
(5)
5


--- Page 6 ---
Defining the exact integer bit-precision exponent and binary-accuracy dyadic rational
pdyadic(K, L) := min
n
p ∈N : 22p ≥4K(1 + KL2)KL2o
=
l
1
2 log2
4K(1 + KL2)KL2m
,
εdyadic(K, L) := 2−pdyadic(K,L),
(6)
we have 1
4ηsharp(K, L) < εdyadic(K, L) ≤1
2ηsharp(K, L), so passing εdyadic(K, L) to Etessami’s
binary-accuracy weak-Nash oracle [5] guarantees exact reweighting to t∗(S) = 0 while universally
dominating εCHPS(K, B) = 1
2((K + 1)B)−(K+1):
εdyadic(K, L) > εCHPS(K, B)
∀K ≥1, B ≥L ≥2
(Lean Theorems 8–14, cert03).
On depth-h binary chance trees, the oracle bit budget is
pdyadic = O(K(h log Dc + log D + log K)) (Θ(K(h + log D + log K)) for fair coins Dc = 2
when L = Θ(2hD)), yielding an asymptotic Θ(|Z|/h) precision speedup over pCHPS whenever
n = O(1), Dc = O(1), D = O(1), and log K = O(h) (Corollary 3.1, cert01, cert16).
(c) (Exact r = 2 Determinant Tightness and Asymptotically Exact 1/(4L2) Realization). At
active support r = 2, every nonsingular active unscaled-simplex vertex determinant satisfies
| det(A′)| ≤4L (vs. 27L3 in [3]), which is tight at a = d = L, b = c = −L (where the numerator
ad −bc = 0) and yields t∗(S) ≥
1
4L2 . Moreover, for every integer L ≥1 there is an explicit
2 × 2 two-player game and 2-profile support S achieving exact t∗(S) =
1
L(L+2) (within a factor
< 4), and for every L ≥2 there is an explicit 2 × 2 × 2 three-player game and 2-profile support
S achieving exact
t∗(S) =
1
4L(L −1),
(7)
matching the determinant lower bound 1/(4L2) asymptotically to the exact leading constant 1/4
(ratio L/(L −1) →1; Lean Theorems 17–24, cert04).
Theorem 2.2 (Effective Payoff-Rank Support Compression and Two-Player Collapse). For each
player i ∈[n], let V dir
i
:= span{χi(σ′
i, ·) −χi(σi, ·) : σi, σ′
i ∈Σi} ⊆QZ be the leaf-realization direction
space of dimension qi ≤di, and define the effective payoff-deviation rank
ri := dim span
(pc(z) ui(z))z∈Z ⊙v : v ∈V dir
i
	 ≤min
qi, |{z ∈Z : pc(z) ui(z) ̸= 0}|
,
(8)
where ⊙denotes coordinatewise product. Then:
(a) (Polynomial-Time Sequence-Form Bareiss Compression and Prefix-Factorized BFS). A basis
{wi,1, . . . , wi,ri} ⊂(L−1
i Z∩[−1, 1])Z of the weighted subspace Wi := span{pc ⊙ui ⊙v : v ∈V dir
i
}
is computable in polynomial bit-time directly from the sequence-form constraints Ei via an
explicit {−1, 0, +1} basis Gi of ker(Ei) and Bareiss fraction-free Gaussian elimination on
f
Wi = diag(Lipc ⊙ui)MiGi ∈Z|Z|×di, with every intermediate integer bounded in bit-length
by ri
2 log2 ri + ri log2 Li + 1 = O(di log(|Z|Li)) and every output basis coordinate bounded by
⌈log2(Li + 1)⌉bits. Defining the Deff := Pn
i=1 miri compressed features eΨi,σi,ℓ(τ) := 1{τi =
σi} P
z∈Z wi,ℓ(z) Q
j̸=i χj(τj, z), the per-stage prefix expectations Eα>t[ eΨ(τ≤t, τ>t)] factorize in
polynomial time, yielding in PPAD an exact rational NFCE µ∗of support at most
Keff := min
 n
Y
i=1
(di + 1), 1 +
n
X
i=1
(di + 1) ri
!
≤K = 1 +
n
X
i=1
di(di + 1)
(9)
(Lean Theorems 15, 28–30; cert05–cert06).
(b) (Exact Two-Player Support Collapse). For every two-player game,
2(K −κd) = d2
1 + d2
2 + (d1 −d2)2 ≥0,
(10)
with equality if and only if d1 = d2 = 0; moreover, κd = (d1+1)(d2+1) is sharp on matching trees
Mm (d1 = d2 = m −1, where every exact NFCE has support ≥m2 = κd; Lean Theorems 25–27,
cert07).
6


--- Page 7 ---
Theorem 2.3 (Arbitrary-m Matching Trees, Global Mixed-Arity Optimality, Parametric κN+
Completeness, and Structural Barriers). Let G = (P, Q) be a normalized r × r bimatrix game
(P, Q ∈[0, 1]r×r), and let c0 ≥1 be any fixed integer source-regret scale (ζ < 1/(c0r)).
(a) (Arbitrary-m Balanced Binary Matching Trees and Parametric Tree-Size Savings). For every
integer m ≥2 (not restricted to powers of two), there exists a perfect-recall two-player binary
matching tree Mm with |V (Mm)| = 6m −5, N(Mm) = 3m −2, |Ii(Mm)| = m −1, and
d1(Mm) = d2(Mm) = m −1. Combining G and Mm via a root fair-coin chance node yields
Γ(G, Mm) with |V | = 6m + r2 + r −3, N = 3m + r2 −2, and κd = (m + r −1)2. Every exact
NFCE µ of Γ(G, Mm) with | supp(µ)| ≤κ decodes via its source-game marginals (ν1, ν2) to a
ζ-approximate Nash equilibrium of G with ζ =
q
1
2 ln(κ/m2) (Lemma 5.1). Setting
m∗
κd(r, c0) := c2
0r2(r −1) + 1 (r ≥2),
m∗
κ+(r, c0) :=
jc2
0r2(r2 + r −3)
6
k
+ 1 (r ≥5)
ensures ζ < 1/(c0r). At c0 = 1, this shrinks |V | relative to [3] (m = 2⌈log2(8r3)⌉and 2⌈log2(8r4)⌉)
by 8.44×–15.93× under κd (r ∈[2, 25]) and 43.79×–86.49× under κ+ (r ∈[5, 25]; Lean
Theorems 31–32, 43–44, 47–48, 50; cert08, cert11–cert12).
(b) (Global Mixed-Arity and Uniform b-ary Optimality). Consider any rooted matching tree T with
m ≥2 agreement leaves and internal vertex out-degrees k1, . . . , kI ≥2 (PI
v=1(kv −1) = m −1).
Its exact node and leaf counts satisfy
|V (T)| = m +
I
X
v=1
(k2
v + 1) ≥6m −5,
N(T) = m +
I
X
v=1
kv(kv −1) ≥3m −2,
(11)
with |V (T)| = 6m −5 if and only if every kv ∈{2, 3}, and N(T) = 3m −2 if and only
if every kv = 2. In particular, for arbitrary m ≥2, using ⌊(m −1)/2⌋ternary nodes and
(m−1) mod 2 binary nodes attains the exact global minimum |V | = 6m−5 with only ⌈(m−1)/2⌉
matching information sets. For uniform full b-ary trees (b ≥2 and m ≡1 (mod b −1), so
I = (m −1)/(b −1) ∈N),
|Vb(m)| = b2 + b
b −1 m−b2 + 1
b −1 ,
Nb(m) = (b+1)m−b,
|Ii(Mb,m)| = m −1
b −1 ,
di = m−1, (12)
confirming node slope 6 uniquely at b ∈{2, 3} (with ternary b = 3 halving |Ii| for all odd m)
and unique leaf slope 3 at b = 2 (Lean Theorems 35–42, cert10).
(c) (Leaf-Count PPAD-Completeness under κN+). Define κN := ⌊N2/9⌋and κN+ := max{κd, κN}.
On Γ(G, Mm), N −3(m + r −1) = r2 −3r + 1 ≥1 holds for every r ≥3 (failing at r = 2), so
κd ≤κN = κN+ for every r ≥3 (strictly earlier than the r ≥5 threshold for κV = ⌊|V |2/36⌋,
which fails at r = 4). Setting m∗
κN+(r, c0) := ⌊c2
0r2(r2 −2)/3⌋+ 1 guarantees ζ < 1/(c0r) for
every r ≥3. Since κN+ ≥κd universally guarantees PPAD membership and 1/(c0r)-Nash
is PPAD-hard as r →∞, computing an exact NFCE of support at most κN+ in two-player
perfect-recall extensive-form games is PPAD-complete (Lean Theorems 45–46, 49; cert13).
(d) (Two Structural Barriers and Scope Boundaries).
(i) Correlated 2m2-support barrier: On normalized 2 × 2 Battle of the Sexes P =
 1
0
0 2/3
,
Q =
 2/3 0
0
1
 combined with Mm, there exists an explicit exact NFCE of support 2m2
(with ⌊|V |2/36⌋< 2m2 < |V |2/18 for all m ≥2 and 2m2/|V |2 →1/18) whose marginals
x = y = (1/2, 1/2) suffer constant Nash regret 1/12 > 0 independent of m. This rules
out the marginal-product decoder at any c ≥1/18, leaving open both c ∈(1/36, 1/18) and
non-marginal decoders (Lean Theorem 51, cert14).
(ii) Parallel chance-branch barrier: In a 2q-player game (q ≥2) where a public chance node
selects uniformly among q disjoint matching pairs on [m], synchronizing (X2j−1, X2j) =
(u, v) uniformly over (u, v) ∈[m]2 yields an exact NFCE of support m2 ≪m2q. This
rules out support amplification via chance-selected parallel matching pairs, while leaving
open simultaneously or sequentially coupled multi-player gadgets without disjoint chance
selection (Lean Theorem 52, cert15).
7


--- Page 8 ---
1
2
3
4
5
6
7
8
9
10
Chance-tree depth h (|Z| = 2h leaves, fair coins Dc = 2)
101
102
103
104
Denominator bit-length (log scale)
632.1 ×  (8850 vs 14 bits)
920.8 ×  (15653 vs 17 bits)
(a) Denominator Bit-Length on Depth-h Binary Chance Trees
Cheval et al. log2 B (D = 100)
Cheval et al. log2 B (D = 10)
Cheval et al. log2 B (D = 2)
Path-LCM log2 L (D = 100)
Path-LCM log2 L (D = 10)
B1: Depth-2
(K=13, D=2)
B2: Depth-3
(K=41, D=10)
B3: Depth-6
(K=145, D=10)
B4: Control
(K=13, L=B=10)
102
103
104
105
106
Oracle precision bits (log scale)
8.51x
25.64x
141.90x
1.36x
(b) Certified Dyadic Oracle Precision Budgets (pCHPS vs pdyadic)
Cheval et al. pCHPS
Present work pdyadic
Figure 1: Path-LCM denominator separation and certified dyadic oracle bit budgets.
(a) Tree-wide product log2 B vs. path-LCM log2 L on depth-h fair-coin binary chance trees (n = 2,
D ∈{2, 10, 100}; cert02). (b) Exact dyadic oracle bit-precision pCHPS vs. pdyadic across the four
explicit game-tree benchmarks of Table 2 (cert01).
Proposition 2.4 (Infeasibility of Pure κN = ⌊N2/9⌋). For every integer m ≥2, the standalone
binary matching tree Mm has N = 3m −2 leaves and satisfies
κN(Mm) =
j(3m −2)2
9
k
= m2 −
l12m −4
9
m
≤m2 −2 < m2 ≤| supp(µ)|
(13)
for every exact NFCE µ of Mm. Hence exact NFCE computation under the pure leaf-count bound
κN (without max{κd, ·}) is infeasible on infinitely many two-player games (not even total in TFNP),
with linear shortfall ⌈(12m −4)/9⌉= ⌊(12m + 4)/9⌋→∞(Lean Theorems 33–34, cert09).
3
Proof of Theorem 2.1: Path-LCM, Dyadic Rounding, and Exact
r = 2 Tightness
Proof of Theorem 2.1. Part (a). For every terminal z ∈Z, the chance-path probability pc(z) =
Q
e∈pathc(z) pe uses each tree edge at most once. Writing each rational in reduced form, den(pc(z)ui(z))
divides
Q
e∈pathc(z) den(pe)
 den(ui(z)), which divides the tree-wide product B = Q
r∈R den(r)
because every edge and terminal payoff of player i appears as a distinct factor in R. Since B is
a common multiple of all den(pc(z)ui(z)), their least common multiple L = lcmz,i den(pc(z)ui(z))
divides B (Lean Theorem 1).
On an n-player complete depth-h binary chance tree, there are N = |Z| = 2h leaves and
2(N −1) chance edges. When every chance edge has denominator Dc ≥2 and terminal payoffs
have reduced denominators Di,z ≥1, taking log2 gives log2 B = 2(N −1) log2 Dc + P
z,i log2 Di,z,
whereas every root-to-z path traverses exactly h chance edges so L | Dh
c lcmz,i Di,z and log2 L ≤
h log2 Dc +log2 lcmz,i Di,z. When every terminal payoff has exact reduced denominator Di,z = D ≥2
(no integer 0/1 payoffs), B = D2(N−1)
c
DnN and L | Dh
c D. At n = 2, h = 10, Dc = 2 (N = 1024,
2(N −1) = 2046, 2N = 2048):
• D = 2: B = 24094 (4095 bits) vs. L = 211 = 2048 (12 bits): 341.25× in bit-length (372.18× in
log2);
• D = 10: 28849 < B = 22046102048 < 28850 (8850 bits) vs. 213 < L = 10240 < 214 (14 bits): 632.14×
(664.27× in log2);
• D = 100: 215652 < B = 220461002048 < 215653 (15653 bits) vs. 216 < L = 102400 < 217 (17 bits):
920.76× (940.44× in log2).
All three exact integer bracketings are formally proved in Lean Theorems 5–7 (cert02, Figure 1(a)).
8


--- Page 9 ---
Part (b). Let S = {τ 1, . . . , τ k} (1 ≤k ≤K) and let x∗= (µ∗, t∗) be an optimal vertex of (3)
with t∗> 0. Since t∗= 1 ≥ηsharp(r, L) is trivial, assume 0 < t∗< 1, so both box constraints
0 ≤t ≤1 are slack. Let J := {j ∈[k] : µ∗
j > 0} be the active support, of size r := |J| ∈{1, . . . , k}.
Eliminating the inactive variables µ∗
j = 0 (j /∈J) leaves r + 1 active variables (µ∗
J, t∗) uniquely
determined by r +1 linearly independent tight constraints of (3). Notice that the probability-simplex
equality P
j∈J µj = 1 must be among these r +1 independent rows: otherwise, r +1 tight regret rows
alone would form a homogeneous system Mhom(µ∗
J, t∗)T = 0 whose unique solution is (µ∗
J, t∗) = 0,
contradicting P
j∈J µ∗
j = 1. Thus the active vertex system consists of:
• Row 1 (unscaled): P
j∈J µj = 1, coefficient vector (1, . . . , 1, 0), RHS 1;
• Rows 2, . . . , r + 1: r active regret equalities P
j∈J am,jµj −t = 0 (m = 1, . . . , r), where by (1)–(4),
every am,j = 1{τ j
i = σi}[Ui(σ′
i, τ j
−i) −Ui(τ j)] ∈[−1, 1] ∩L−1Z.
Multiply Rows 2, . . . , r + 1 by L—leaving Row 1 unscaled—and substitute ˜t := Lt∗. This yields the
exact integer linear system
A′
 
µ∗
J˜t
!
=






1
0
...
0






,
A′ :=






1
· · ·
1
0
La1,1
· · ·
La1,r
−1
...
...
...
...
Lar,1
· · ·
Lar,r
−1






∈Z(r+1)×(r+1),
(14)
with every entry Lam,j ∈Z∩[−L, L]. By Cramer’s rule, ˜t = det(A′
˜t)/ det(A′), where A′
˜t ∈Z(r+1)×(r+1)
replaces the last column of A′ by (1, 0, . . . , 0)T . Because t∗> 0, ˜t = Lt∗> 0, so det(A′
˜t) is a nonzero
integer and | det(A′
˜t)| ≥1. Applying Hadamard’s determinant inequality to the columns of A′:
• Each of the first r columns has squared Euclidean norm 1 + Pr
m=1(Lam,j)2 ≤1 + rL2 (Lean
Theorem 8);
• The (r + 1)-st column (0, −1, . . . , −1)T has squared Euclidean norm exactly r.
Hence | det(A′)| ≤√r (1 + rL2)r/2, and dividing ˜t by L gives (5) (monotonicity in r ≤K: Lean
Theorem 10).
For the binary-accuracy dyadic rational εdyadic(K, L) = 2−pdyadic(K,L) in (6), by definition
22pdyadic ≥4K(1 + KL2)KL2, so taking square roots yields εdyadic(K, L) ≤
1
2ηsharp(K, L) <
ηsharp(K, L) (Lean Theorem 13). By minimality of pdyadic, 22(pdyadic−1) < 4K(1 + KL2)KL2, so
(2pdyadic)2 < 16K(1 + KL2)KL2 (rounding costs at most 1 bit; Lean Theorem 14). Moreover, for all
K ≥1 and B ≥L ≥2, 1 + KL2 ≤(K + 1)L2 and 4K < (K + 1)3 ≤(K + 1)K+2, whence
4K(1 + KL2)KL2 ≤4K(K + 1)KL2K+2 < (K + 1)K+2(K + 1)KL2K+2 ≤
(K + 1)B
2(K+1)
(Lean Theorem 11).
Combining this with 22(pdyadic−1) < 4K(1 + KL2)KL2 gives 2pdyadic−1 <
((K + 1)B)K+1, so 2pdyadic < 2((K + 1)B)K+1, proving strict universal dominance εdyadic(K, L) >
εCHPS(K, B) for all K ≥1, B ≥L ≥2 (Lean Theorem 12).
Note also that pdyadic(K, L) is
computable in polynomial time by computing the integer bit-length of 4K(1 + KL2)KL2 (or directly
via (K + 1) log2 L + K+1
2
log2 K with one exact integer squaring check).
Corollary 3.1 (Exact Depth-h Oracle Bit Budget and Θ(|Z|/h) Speedup Regime). Since KL2 <
1 + KL2 ≤2KL2, equation (6) gives
pdyadic(K, L) = (K + 1) log2 L + K + 1
2
log2 K + Θ(K) = Θ
K(log L + log K)
.
On an n-player depth-h complete binary chance tree (|Z| = 2h, chance denominator Dc ≥2, uniform
payoff denominator D ≥2), log2 L ≤h log2 Dc+log2 D yields pdyadic = O(K(h log Dc+log D+log K))
(Θ(K(h + log D + log K)) for fair coins Dc = 2 when L = Θ(2hD)), whereas pCHPS(K, B) =
(K + 1)(log2 B + log2(K + 1)) + O(1) = Θ(K · |Z|(log Dc + n log D) + K log K). Therefore:
pCHPS(K, B)
pdyadic(K, L) = Θ
|Z|(log Dc + n log D) + log K
h log Dc + log D + log K

.
9


--- Page 10 ---
Table 2: Exact zero-float benchmarks on fully specified game trees (cert01, cert11–cert12). In B1–
B3, a complete depth-h fair-coin binary chance tree (2(2h −1) chance edges) precedes a simultaneous
2 × 2 stage where each player observes the top s chance bits (2s info sets, d1 = d2 = 2s, N = 4 · 2h
leaves, all 2N payoffs of exact denominator D). B4 is a 3 × 3 normal-form control (d1 = d2 = 2,
K = 13) with a single payoff 1/10 and all others in {0, 1}, so L = B = 10 identically.
Benchmark / Instance
Parameters Den. bits
Cheval et al. [3]
Present Work
Ratio
Cert
B1: Depth-2 chance + 2 × 2
K = 13, N = 16, D = 2
39 →4
pCHPS = 587 b
pdyadic = 69 b
8.51× cert01
B2: Depth-3 Kuhn-style
K = 41, N = 32, D = 10
227 →7
pCHPS = 9,745 b
pdyadic = 380 b
25.64× cert01
B3: Depth-6 chance tree
K = 145, N = 256, D = 10 1827 →10 pCHPS = 267,768 b pdyadic = 1,887 b 141.90× cert01
B4: Control (L = B = 10)
K = 13, N = 9, h = 0
4 →4
pCHPS = 101 b
pdyadic = 74 b
1.36× cert01
Hardness κd, r = 2 (c0 = 1)
m = 64 vs. 5
—
|V | = 387
|V ∗| = 33
11.73× cert11
Hardness κd, r = 10 (c0 = 1)
m = 8192 vs. 901
—
|V | = 49,259
|V ∗| = 5,513
8.94× cert11
Hardness κ+, r = 5 (c0 = 1)
m = 8192 vs. 113
—
|V | = 49,179
|V ∗| = 705
69.76× cert12
Hardness κ+, r = 20 (c0 = 1)
m = 221 vs. 27,801
—
|V | = 12,583,329
|V ∗| = 167,223
75.25× cert12
In the natural regime n = O(1), Dc = O(1), D = O(1), and log K = O(h) (which holds automatically
for any perfect-recall game on a depth-h binary tree with n = O(1), since di ≤|V | = O(|Z|)
implies K = O(|Z|2) and log K = O(h)), the precision speedup is exact Θ(|Z|/h) (and even larger,
Θ(|Z| log D/h), whenever log D = ω(1) with log D = O(h); verified in cert16 and Figure 4(b)).
Part (c). At r = 2, let a = La1,1, b = La1,2, c = La2,1, d = La2,2 ∈Z ∩[−L, L]. Expanding (14)
along Row 1 gives
det(A′) = det



1
1
0
a
b
−1
c
d
−1


= (a −b) −(c −d),
det(A′
˜t) = det



1
1
1
a
b
0
c
d
0


= ad −bc
(Lean Theorems 17–18). Hence | det(A′)| ≤|a| + |b| + |c| + |d| ≤4L (Lean Theorem 19), yielding
t∗(S) = ˜t/L ≥1/(L| det(A′)|) ≥1/(4L2). The determinant bound 4L is tight at a = d = L, b = c =
−L, though there ad −bc = 0 (Lean Theorem 20). To realize t∗(S) = Θ(1/L2) in actual normalized
games:
1. 2-player 2 × 2 realization (L ≥1): Set P =
0
1
1/L 0
, Q =
 1/L 0
0
0
, and S = {(0, 0), (0, 1)}.
The only nontrivial regret constraints are 1
Lµ1 −µ2 ≤t (Player 1 recommended 0 →1) and
1
Lµ2 ≤t (Player 2 recommended 1 →0; Player 2 0 →1 has gain −1
Lµ1 ≤0). Primal witness
(µ1, µ2) = (L+1
L+2,
1
L+2) gives exact t =
1
L(L+2); dual multipliers (λ1, λ2) = (
1
L+2, L+1
L+2) sum to 1 and
yield λ1( 1
Lµ1 −µ2) + λ2( 1
Lµ2) =
1
L(L+2)(µ1 + µ2) =
1
L(L+2) ≤t (Lean Theorem 21).
2. 3-player 2 × 2 × 2 realization (L ≥2): Take S = {(0, 0, 0), (0, 0, 1)}, Player 3 payoffs identically
0, Player 1 payoffs P(0, 0, 0) = 0, P(1, 0, 0) = (L −1)/L, P(0, 0, 1) = 1, P(1, 0, 1) = 0, Player 2
payoffs Q(0, 0, 0) = (L −2)/L, Q(0, 1, 0) = 0, Q(0, 0, 1) = 0, Q(0, 1, 1) = (L −1)/L, and all other
entries 0. Every payoff lies in [0, 1] ∩L−1Z, and the only active constraints are L−1
L µ1 −µ2 ≤t
and −L−2
L µ1 + L−1
L µ2 ≤t (corresponding to a = L −1, b = −L, c = −(L −2), d = L −1
with ad −bc = (L −1)2 −L(L −2) = 1 and (a −b) −(c −d) = 4L −4). Primal witness
(µ1, µ2) = (2L−1
4L−4, 2L−3
4L−4) achieves t =
1
4L(L−1), and dual multipliers (λ1, λ2) = (2L−3
4L−4, 2L−1
4L−4)
(summing to 1) prove t∗(S) ≥
1
4L(L−1) (Lean Theorems 22–24, cert04, Figure 2(b)).
This completely closes v1’s O(L) gap at r = 2 down to the exact leading constant 1/4 (ratio
L/(L −1) →1).
4
Proof of Theorem 2.2: Sequence-Form Bareiss Compression and
Prefix Factorization
Proof of Theorem 2.2. Part (a). We give a complete self-contained polynomial bit-time construction
in four steps:
10


--- Page 11 ---
Step 1: Sequence-form reachability pruning and explicit {−1, 0, +1} kernel basis. Fix player i ∈[n]
and order Ii topologically by precedence (possible by perfect recall). Any sequence s ∈Σseq
i
unable
to reach a leaf z ∈Z with pc(z) > 0 is pruned; since pc(z) > 0 on Z, all sequences on root-to-Z paths
remain. By Koller–Megiddo [8], player i’s realization-plan polytope is Qi = {x ∈R
Σseq
i
≥0
: Eix = ei},
where Ei ∈{−1, 0, 1}(1+|Ii|)×mseq
i
encodes x(∅) = 1 and P
a∈A(I) x(I, a) −x(seqi(I)) = 0 for each
I ∈Ii. Because Ei is triangular with 1’s on the diagonal in topological order, rank(Ei) = 1 + |Ii|
and dim ker(Ei) = mseq
i
−(1 + |Ii|) = di.
Fix an arbitrary anchor action a∗
I ∈A(I) at each I ∈Ii, and let Fi := {(I, a) : I ∈Ii, a ∈
A(I) \ {a∗
I}} be the di free coordinates. For each (I, a) ∈Fi, define gI,a ∈{−1, 0, 1}Σseq
i
recursively
in topological order by setting gI,a(I, a) = +1, gI,a(I, a∗
I) = −1, gI,a(J, a∗
J) = gI,a(seqi(J)) and
gI,a(J, b) = 0 (b ̸= a∗
J) for all J ̸= I, and gI,a(∅) = 0. Clearly EigI,a = 0, every entry lies in {−1, 0, 1},
and the restriction of Gi := [gI,a](I,a)∈Fi ∈{−1, 0, 1}mseq
i
×di to the free rows Fi is the di × di identity
matrix. Furthermore, each gI,a = x(σ′
i) −x(σi) is the difference of two pure realization plans (anchor
everywhere vs. switching to a at I), so colspan(Gi) = ker(Ei) = span{x(σ′
i) −x(σi)}.
Step 2: Leaf-incidence map Mi and exact integer payoff-weighted matrix f
Wi. Define Mi ∈
{0, 1}|Z|×mseq
i
by (Mi)z,s := 1{seqi(z) = s}.
Since χi(σi, z) = (Mix(σi))z for every pure plan
σi ∈Σi, we obtain V dir
i
= Mi(ker Ei) = colspan(MiGi), and because each row of Mi has a single
1, every entry of MiGi still lies in {−1, 0, 1}. Scaling each row z ∈Z by the nonnegative integer
Lipc(z)ui(z) ∈{0, 1, . . . , Li} yields the exact integer matrix
f
Wi := diag
Li pc(z) ui(z)

z∈Z MiGi ∈
Z ∩[−Li, Li]
|Z|×di,
whose column space over Q equals Wi = span{pc ⊙ui ⊙v : v ∈V dir
i
}, with rank(f
Wi) = ri ≤
min(qi, |{z ∈Z : pc(z)ui(z) ̸= 0}|).
Step 3: Bareiss fraction-free Gaussian elimination and polynomial bit-length bound. Run Bareiss’s
multistep fraction-free Gaussian elimination [1] on f
Wi to identify a maximal set Ji ⊆Fi of ri linearly
independent pivot columns. By Bareiss’s theorem [1], at step k ∈{1, . . . , ri} every intermediate
matrix entry and pivot is an exact k × k minor det(Asub) of f
Wi (obtained by exact integer division
by the preceding (k −1) × (k −1) pivot). Because every entry of f
Wi lies in [−Li, Li], Hadamard’s
inequality bounds every k × k minor by
| det(Asub)| ≤
k
Y
j=1
∥cj∥2 ≤
√
k Li
k ≤rri/2
i
Lri
i
(cleared-square monotonicity: Lean Theorem 15). Hence every intermediate integer has bit-length at
most ri
2 log2 ri + ri log2 Li + 1 = O(di log(|Z|Li)), which is strictly polynomial in the input bit-size
of Γ (since ri ≤di ≤|V | and log Li ≤log B ≤size(Γ)). Crucially, we then output the original
uneliminated columns wi,ℓ:= L−1
i
f
Wi(·, jℓ) (jℓ∈Ji, ℓ= 1, . . . , ri), whose scaled integer entries lie in
[−Li, Li] (at most ⌈log2(Li + 1)⌉bits per coordinate, zero bit-growth!).
Step 4: Explicit per-stage player-prefix factorization and exact support compression. Given Koller–
Megiddo supports Ai = supp(αi) (|Ai| = mi ≤di + 1), define the Deff := Pn
i=1 miri compressed
features
eΨi,σi,ℓ(τ) := 1{τi = σi}
X
z∈Z
wi,ℓ(z)
Y
j̸=i
χj(τj, z)
(i ∈[n], σi ∈Ai, 1 ≤ℓ≤ri).
Because every vector pc⊙ui⊙(χi(σ′
i, ·)−χi(σi, ·)) lies in Wi = span{wi,1, . . . , wi,ri}, it admits rational
coefficients c1, . . . , cri such that Ri,σi,σ′
i(µ) = Pri
ℓ=1 cℓEµ[ eΨi,σi,ℓ] by (2); hence any two distributions
matching E[ eΨ] have identical unnormalized deviation gains for all i, σi, σ′
i.
Precompute each player’s leaf-realization probability ¯χj(z) := Eτj∼αj[χj(τj, z)] (evaluated as
P
σj∈Aj αj(σj)χj(σj, z) in O(mj|Z|) operations). For any stage t ∈{1, . . . , n} and prefix τ≤t =
(τ1, . . . , τt) ∈Qt
j=1 Aj, linearity of expectation and independence of τt+1, . . . , τn yield the exact
11


--- Page 12 ---
0
5
10
15
20
25
Realization affine dimension d
0
200
400
600
800
1000
1200
Maximum NFCE support size
(a) Exact Support Collapse & Payoff-Rank Compression (d1 = d2 = d)
General K = 1 + 2d(d + 1) [1]
2-player collapse κd = (d + 1)2
Rank-2 Keff (ri = 2)
Rank-1 Keff = 2d + 3 (ri = 1)
101
102
Path-LCM denominator L (log scale)
10−4
10−3
10−2
10−1
Minimum nonzero LP value t * (S) (log scale)
(b) Exact r = 2 LP Gap Tightness Across Denominator L
v1 realization 1/(2L) (O(L) gap)
v2 2-player 1/(L(L + 2)) (factor ≤4)
v2 3-player 1/(4L(L −1)) (ratio L/(L −1) →1)
Determinant lower bound 1/(4L2)
Figure 2: Two-player support collapse, payoff-rank compression, and exact r = 2 LP
tightness. (a) General K = 1 + 2d(d + 1) vs. κd = (d + 1)2 and linear rank-1/rank-2 compression
Keff (cert05, cert07). (b) Closing v1’s O(L) gap at r = 2: our 2-player 1/(L(L + 2)) and 3-player
1/(4L(L −1)) exact realizations match the determinant lower bound 1/(4L2) down to exact leading
constant 1/4 (cert04).
factorization of eΨ(t)
i,σi,ℓ(τ≤t) := Eα>t[ eΨi,σi,ℓ(τ≤t, τ>t)]:
eΨ(t)
i,σi,ℓ(τ≤t) =















1{τi = σi}
X
z∈Z
wi,ℓ(z)
Y
j≤t
j̸=i
χj(τj, z)
Y
j>t
¯χj(z)

,
i ≤t,
αi(σi)
X
z∈Z
wi,ℓ(z)
Y
j≤t
χj(τj, z)
Y
j>t
j̸=i
¯χj(z)

,
i > t.
(15)
Each coordinate of (15) is evaluated in O(n|Z|) rational operations with polynomial bit-length
(inheriting the polynomial bit-lengths of αj and wi,ℓ). Executing sequential Carathéodory BFS
on eΨ (or outputting N
i αi directly whenever Q
i mi ≤Deff + 1) produces in polynomial bit-time
an unnormalized εdyadic-NFCE µ0 of support at most min(Q
i mi, Deff + 1) ≤Keff ≤K (Lean
Theorems 28–29), and Theorem 2.1(b) reweights µ0 to an exact NFCE µ∗with supp(µ∗) ⊆supp(µ0).
Both the Bareiss sequence-form extraction and the exact prefix-factorized BFS are executed end-to-
end on multi-player imperfect-information trees in cert05–cert06 (compressing a 64-profile 3-player
exact mixed Nash equilibrium with d = (3, 3, 3), K = 37, r = (1, 1, 1), Keff = 13 down to support 12
with exact 0 NFCE regret across all 72 pure deviations).
Part (b). Direct expansion gives
2(K−κd) = 2
1+d1(d1+1)+d2(d2+1)−(d1+1)(d2+1)
 = 2(d2
1+d2
2−d1d2) = d2
1+d2
2+(d1−d2)2 ≥0,
vanishing iff d1 = d2 = 0 (Lean Theorems 25–27, cert07, Figure 2(a)). Sharpness on Mm (d1 =
d2 = m −1, κd = m2) follows immediately from Lemma 5.1 below, which proves | supp(µ)| ≥m2 for
every exact NFCE µ on Mm.
5
Proofs of Theorem 2.3 and Proposition 2.4
We begin with the self-contained first-principles proof of the matching-tree entropy–Pinsker decoder,
resolving any ambiguity regarding constant factors in Pinsker’s inequality (L1 vs. TV).
Lemma 5.1 (Self-Contained Matching-Tree Uniformity and Exact-Constant Pinsker Decoder). Let
Mm (m ≥2) be any perfect-recall matching tree implementing the m × m constant-sum matching
game on [m] (payoff (1, 0) if X1(σ1) = X2(σ2) and (0, 1) otherwise), and let Γ(G, Mm) combine an
12


--- Page 13 ---
r × r normalized bimatrix game G = (P, Q) (P, Q ∈[0, 1]r×r) with Mm via a root fair-coin chance
node (disjoint information sets). Then for every exact NFCE µ of Γ(G, Mm):
(i) Conditional on any τ1 ∈supp(µ1), X2 | τ1 is exact uniform on [m]; conditional on any
τ2 ∈supp(µ2), X1 | τ2 is exact uniform on [m]. In particular, | supp(µ)| ≥m2 (and the same
holds for standalone Mm).
(ii) If | supp(µ)| ≤κ, then the source-game marginal profile (ν1, ν2) on G is a ζ-approximate Nash
equilibrium of G with exact Nash regret at most
NashRegretG(ν1, ν2) ≤TV(ν, ν1 ⊗ν2) ≤
q
1
2 ln(κ/m2) =: ζ.
(16)
Proof. Part (i). Because the root chance node selects Mm with positive probability 1/2 and player i’s
information sets in Mm are disjoint from G, player 1 recommended τ1 ∈supp(µ1) can deviate solely
inside Mm to select any label x ∈[m] without altering Y1, earning conditional Mm-payoff Pr[X2 = x |
τ1]. Exact NFCE requires player 1’s conditional Mm-payoff v1(τ1) ≥maxx∈[m] Pr[X2 = x | τ1] ≥1/m.
Symmetrically, player 2 recommended τ2 ∈supp(µ2) can deviate inside Mm to any x ∈[m], earning
1 −Pr[X1 = x | τ2], so v2(τ2) ≥1 −minx∈[m] Pr[X1 = x | τ2] ≥1 −1/m. Taking expectations over µ
and summing yields Eµ[v1(τ1) + v2(τ2)] = 1 (since Mm has payoff sum 1 at every leaf), forcing every
inequality to hold with equality: maxx Pr[X2 = x | τ1] = 1/m and minx Pr[X1 = x | τ2] = 1/m, so
both conditionals are exact uniform on [m].
Using Shannon entropy in nats [4], H(X1 | τ2) = H(X2 | τ1) = ln m. Since Xi is a deterministic
function of τi, H(τ1 | τ2) ≥H(X1 | τ2) = ln m and H(τ2 | τ1) ≥H(X2 | τ1) = ln m. By the
chain-rule identity H(τ1, τ2) = H(τ1 | τ2) + H(τ2 | τ1) + I(τ1; τ2) and I(τ1; τ2) ≥0, we obtain
ln | supp(µ)| ≥H(τ1, τ2) ≥2 ln m, hence | supp(µ)| ≥m2, and
I(Y1; Y2) ≤I(τ1; τ2) = H(τ1, τ2) −H(τ1 | τ2) −H(τ2 | τ1) ≤ln(κ/m2).
Part (ii). Let ν be the marginal of µ on (Y1, Y2) ∈[r]2 with product of marginals ν1 ⊗ν2. Because
µ is an exact NFCE and choices in G are independent of Mm, ν is an exact correlated equilibrium of
G: for any deviation y′
1 ∈[r], P
y1,y2 ν(y1, y2)P(y′
1, y2) ≤P
y1,y2 ν(y1, y2)P(y1, y2). Observing that
U1(y′
1, ν2) = P
y2 ν2(y2)P(y′
1, y2) = P
y1,y2 ν(y1, y2)P(y′
1, y2) identically, we obtain
U1(y′
1, ν2) −U1(ν1, ν2) ≤
X
y1,y2
ν(y1, y2) −ν1(y1)ν2(y2)
P(y1, y2).
Since P
y1,y2(ν −ν1 ⊗ν2) = 0 and P(y1, y2) ∈[0, 1], the positive part of ν −ν1 ⊗ν2 sums to
exactly TV(ν, ν1 ⊗ν2) = 1
2∥ν −ν1 ⊗ν2∥1, whence the right-hand side is at most TV(ν, ν1 ⊗ν2) (and
symmetrically for Player 2 since Q ∈[0, 1]r×r). Applying Pinsker’s inequality TV(ν, ν1 ⊗ν2) ≤
q
1
2DKL(ν∥ν1 ⊗ν2) =
q
1
2I(Y1; Y2) [4] establishes (16) with exact constant 1/2 and no factor-of-2
loss.
Proof of Theorem 2.3 and Proposition 2.4. Part (a). For any integer m ≥2, recursively splitting
m into ⌊m/2⌋and ⌈m/2⌉produces a full rooted binary tree Tm with m leaves and m −1 internal
vertices. Replacing each internal vertex by a simultaneous binary match-mismatch stage (1 Player 1
node, one 2-node Player 2 information set, 2 disagreement leaves of payoff (0, 1), and 2 continuations)
and each leaf of Tm by an agreement leaf of payoff (1, 0) yields a perfect-recall matching tree Mm
with |V (Mm)| = 5(m −1) + m = 6m −5, N(Mm) = 2(m −1) + m = 3m −2, and d1 = d2 = m −1
(Lean Theorem 31, cert08). Combining Mm with G (1 + r + r2 nodes, r2 leaves, di = r −1) under a
root fair-coin chance node gives |V | = 1 + (6m −5) + (1 +r + r2) = 6m + r2 + r −3, N = 3m + r2 −2,
and κd = (m + r −1)2 (Lean Theorem 32).
Applying Lemma 5.1 and ln(1 + x) ≤x for x ≥0:
• Under κd = (m + r −1)2 (r ≥2):
1
2 ln(κd/m2) = ln(1 + r−1
m ) ≤r−1
m . Setting m∗
κd(r, c0) =
c2
0r2(r −1) + 1 gives
r−1
m∗
<
1
c2
0r2 and hence ζ < 1/(c0r) (Lean Theorem 47).
At c0 = 1,
8(r2(r −1) + 1) < 8r3 for all r ≥2 (Lean Theorem 50), yielding 8.44×–15.93× smaller |V | across
r ∈[2, 25] (cert11).
13


--- Page 14 ---
2
3
4
5
6
7
8
9
10
Branching factor b
2
4
6
8
10
12
Asymptotic slope per matching label m
Ternary b = 3:
same |V| = 6m −5,
halves |i|
(a) Exact b-ary Matching-Tree Node & Leaf Slopes
Node slope (b2 + b)/(b −1)
Leaf slope b + 1
Node optima b ∈{2, 3} (slope 6)
Unique leaf optimum b = 2 (slope 3)
0
10
20
30
40
50
60
Number of matching labels m
0
10
20
30
40
50
60
70
80
Support shortfall m2 −κN(Mm)
Pure κN infeasible for ALL m ≥2:
deficit ≥2, grows as 4
3m →∞
(b) Infeasibility Deficit of Pure κN = ⌊N2/9⌋ on Mm
Deficit m2 −⌊(3m −2)2/9⌋= ⌈(12m −4)/9⌉
Asymptote 4
3m
Figure 3: Exact b-ary optimality and pure κN infeasibility. (a) Uniform b-ary node slope
(b2 + b)/(b −1) attains its global minimum 6 iff b ∈{2, 3} (ternary halving |Ii|), while leaf slope
b + 1 uniquely attains 3 at b = 2 (cert10). (b) Exact support shortfall m2 −⌊(3m −2)2/9⌋=
⌈(12m −4)/9⌉≥2 proving pure κN is infeasible on Mm for all m ≥2 (Proposition 2.4, cert09).
• Under κ+ = max{κd, ⌊|V |2/36⌋} (r ≥5): |V | −6(m + r −1) = r2 −5r + 3 ≥3 > 0 for all
r ≥5 (failing at r = 4, where r2 −5r + 3 = −1; Lean Theorems 43–44), so κ+ = ⌊|V |2/36⌋and
1
2 ln(κ+/m2) ≤ln(|V |/(6m)) = ln(1 + r2+r−3
6m
) ≤r2+r−3
6m
. Setting m∗
κ+(r, c0) = ⌊c2
0r2(r2 + r −
3)/6⌋+ 1 gives ζ < 1/(c0r) (Lean Theorem 48), yielding 43.79×–86.49× smaller |V | at c0 = 1
across r ∈[5, 25] (cert12, Figure 4(a)).
Part (b). In any rooted matching tree T with m ≥2 agreement leaves and internal vertices
v = 1, . . . , I of out-degrees kv ≥2, the tree-degree identity gives PI
v=1(kv −1) = m −1. Turning
internal vertex v into a simultaneous kv × kv match-mismatch stage contributes 1 Player 1 node, kv
Player 2 nodes (one kv-action info set), and kv(kv −1) disagreement leaves, totaling k2
v + 1 nodes and
kv(kv −1) disagreement leaves. Hence |V (T)| = m + PI
v=1(k2
v + 1) and N(T) = m + PI
v=1 kv(kv −1).
For every integer k ≥2,
(k2 + 1) −5(k −1) = (k −2)(k −3) ≥0,
k(k −1) −2(k −1) = (k −2)(k −1) ≥0,
with equality in the first iff k ∈{2, 3} and in the second iff k = 2. Summing over v = 1, . . . , I
immediately establishes (11) and both exact equality characterizations (Lean Theorems 35–38,
cert10). When all internal vertices have uniform arity b ≥2, m = (b−1)I+1 (so m ≡1 (mod b−1)),
yielding (12) directly, with (b2+b)−6(b−1) = (b−2)(b−3) ≥0, Nb(m)−(3m−2) = (b−2)(m−1) ≥0,
and I3 = (m −1)/2 = 1
2I2 for every odd m (Lean Theorems 39–42, Figure 3(a)).
Part (c) and Proposition 2.4.
First, on standalone Mm (m ≥2), N = 3m −2 gives
9m2 −N2 = 12m −4, so κN(Mm) = ⌊(3m −2)2/9⌋= m2 −⌈(12m −4)/9⌉≤m2 −2 < m2 (Lean
Theorems 33–34, cert09, Figure 3(b)). By Lemma 5.1(i), every exact NFCE µ on Mm satisfies
| supp(µ)| ≥m2 > κN(Mm), proving Proposition 2.4.
In contrast, κN+ := max{κd, κN} ≥κd universally ensures PPAD membership for all two-
player perfect-recall games via Theorem 2.2(b). On Γ(G, Mm), N = 3m + r2 −2 satisfies N −
3(m + r −1) = r2 −3r + 1 ≥1 for every r ≥3 (failing at r = 2, where r2 −3r + 1 = −1;
Lean Theorems 45–46), so κN+ = κN = ⌊N2/9⌋on every reduction instance with r ≥3. Setting
m∗
κN+(r, c0) = ⌊c2
0r2(r2−2)/3⌋+1 gives 1
2 ln(κN/m2) ≤ln(1+ r2−2
3m ) ≤r2−2
3m <
1
c2
0r2 , hence ζ < 1/(c0r)
(Lean Theorem 49, cert13). Since m∗
κN+(r, c0) = O(r4) is polynomial in r and 1/(c0r)-Nash is
PPAD-hard as r →∞[2], exact NFCE under κN+ is PPAD-complete.
Part (d). (i) Combine normalized 2 × 2 Battle of the Sexes P =
 1
0
0 2/3
, Q =
 2/3 0
0
1
 with Mm
(|V | = 6m + 3). Let µ play (Y1, Y2) = (1, 1) with probability 1/2 and (2, 2) with probability 1/2,
independently of uniform (X1, X2) ∈[m]2. Then | supp(µ)| = 2m2, satisfying ⌊|V |2/36⌋< 2m2 <
|V |2/18 for all m ≥2 with 2m2/|V |2 →1/18. Conditional on any recommendation (yi, xi), the
14


--- Page 15 ---
5.0
7.5
10.0
12.5
15.0
17.5
20.0
22.5
25.0
Source bimatrix game size r
0
20
40
60
80
Tree-size reduction factor
(a) PPAD-Hardness Tree-Size Savings |VCHPS|/|V * | (c0 = 1)
Under κ + : 43.8 × --86.5 ×  (c0 = 1)
Under κd: 8.4 × --15.9 ×  (c0 = 1)
2
3
4
5
6
7
8
9
10
Chance-tree depth h (Dc = 2, D = 10, d1 = d2 = h)
101
102
Speedup / |Z|/h (log scale)
(b) Certified Θ(|Z|/h) Oracle Bit-Precision Speedup Regime
Exact speedup pCHPS/pdyadic
Reference |Z|/h = 2h/h
Ratio (pCHPS/pdyadic)/(|Z|/h)
0
2
4
6
8
10
12
Normalized constant Θ(1)
Figure 4: PPAD-hardness tree-size savings and asymptotic Θ(|Z|/h) speedup verification.
(a) Tree-size reduction |VCHPS|/|V ∗| across r ∈[5, 25] at c0 = 1: 8.44×–15.93× under κd and 43.79×–
86.49× under κ+ (cert11–cert12). (b) Exact precision ratio pCHPS/pdyadic vs. |Z|/h = 2h/h on
depth-h binary chance trees (Dc = 2, D = 10, d1 = d2 = h, h = 2, . . . , 10), confirming the Θ(|Z|/h)
scaling law of Corollary 3.1 (cert16).
opponent plays yi deterministically (a pure Nash equilibrium of (P, Q)) and a uniform label on [m],
so µ is an exact NFCE. Yet its marginals x = y = (1/2, 1/2) earn Player 1 payoff 5/12 vs. pure action
1 payoff 1/2, a constant Nash regret 1/12 > 0 independent of m (Lean Theorem 51, cert14). (ii) In
a 2q-player game (q ≥2) where a root chance node selects uniformly among q disjoint matching
pairs (1, 2), . . . , (2q −1, 2q) on [m], sample (u, v) uniformly in [m]2 and recommend X2j−1 = u,
X2j = v for all j ∈[q]. Every player sees their active partner’s label uniformly on [m] conditional on
their own recommendation, giving an exact NFCE of support m2 < m2q for all q ≥2, m ≥2 (Lean
Theorem 52, cert15).
6
Formal Verification, Lean 4.36.0 Trust Boundary, and Crypto-
graphic Reproducibility
All verification artifacts are bundled directly in this v2 AIRR deposit under MIT (code, Lean 4,
certificates, tests) and CC-BY-4.0 (manuscript, figures):
1. Pure Init-only Lean 4.36.0 (lean/ExtensiveFormNFCEV2.lean): 52 publicly audited the-
orems compiled via lean -DwarningAsError=true with exit code 0, 0 warnings, 0 external
imports, 0 sorryAx, 0 Classical.choice, and 0 Lean.ofReduceBool (full axiom output in
data/lean_axioms_audit.txt).
2. AST-Audited Zero-Float Python Engine (src/verify_nfce_v2.py):
Pure int and
Fraction verifier (using Python’s fractions module) enforcing AST_AUDIT = (0, 0, 0) (zero
float literals, zero float() calls, zero float-module imports) on both itself and the test suite,
emitting 16 deterministic SHA-256 certificates under data/certificates/.
3. Adversarial Test Suite (tests/test_nfce_v2.py): 88 tests passing under pytest -W error
(1.12 s on OVH Limburgo), testing AST compliance, SHA-256 integrity, Bareiss elimination
bit-bounds, prefix-factorized BFS exact zero-regret NFCEs, r = 2 primal–dual optimality, pure
κN infeasibility across m ∈[2, 100], mixed-arity partitions, parametric c0 Pinsker bounds, and
both structural barriers.
To ensure complete transparency about formalization scope, Table 3 delineates what is machine-
checked inside Lean 4.36.0 versus what rests on prose proofs and zero-float rational certificates, and
Table 4 prints every individual artifact SHA-256 digest verbatim.
15


--- Page 16 ---
Table 3: Lean 4.36.0 Trust Boundary for ARR-2026-6WVCZF6C6291YANZ v2.
Theorem /
Component
Formally Proved in Lean 4.36.0 (52
Theorems, 0 sorry, 0
Classical.choice)
Proved in Prose + Audited in Zero-Float
Exact-Q Python (AST_AUDIT = (0,0,0))
Theorem 2.1
(Path-LCM,
Hadamard, dyadic
rounding, r = 2)
List LCM divisibility, depth-h divisibility,
exact depth-10 D ∈{2, 10, 100}
bracketings, column-norm bound,
cleared-square dominance, universal
εdyadic > εCHPS, 1-bit rounding overhead,
| det(A′)| ≤4L, primal–dual proofs for
1
L(L+2) and
1
4L(L−1) (Thms 1–14, 16–24).
Real-valued Hadamard determinant inequality,
Cramer’s rule on (3), Etessami PPAD oracle
reduction [5], Corollary 3.1 asymptotics
(cert01–cert04, cert16).
Theorem 2.2 (Bareiss
compression,
collapse)
Cleared-square Bareiss/Hadamard minor
monotonicity, exact
2(K −κd) = d2
1 + d2
2 + (d1 −d2)2,
K = κd ⇐⇒d1 = d2 = 0,
Keff ≤min(Q
(di + 1), K), rank-1
collapse (Thms 15, 25–30).
Koller–Megiddo sequence-form duality, Bareiss
divisibility theorem [1], prefix-factorized BFS
polynomial bit-time execution on concrete
2-/3-player trees (cert05–cert07).
Theorem 2.3 &
Prop. 2.4 (Trees,
κN+, barriers)
Arbitrary-m counts, combined game
counts, universal pure κN infeasibility
⌊(3m −2)2/9⌋< m2 & exact shortfall
∀m ≥2, global mixed-arity node/leaf
lower bounds & iff characterizations,
uniform b-ary & ternary halving, r ≥5 /
r ≥3 thresholds, general c0 rational
Pinsker bounds, BoS regret & support
bracket, parallel m2 < m2q
(Thms 31–52).
Shannon entropy chain rule, Pinsker’s inequality [4],
Chen–Deng–Teng PPAD-hardness of
1/(c0r)-Nash [2], concrete tree/NFCE verification
(cert08–cert15).
7
Conclusion
We have established self-contained, quantitatively sharp improvements across every algorithmic
and complexity-theoretic pillar of exact NFCE computation in extensive-form games [3]: replacing
tree-wide denominator products with path-LCMs and proving universally dominant binary-accuracy
dyadic oracle precision εdyadic (with Θ(|Z|/h) asymptotic speedup and asymptotically exact 1/(4L(L−
1)) tightness at r = 2); proving polynomial bit-time Bareiss sequence-form effective payoff-rank
compression Keff ≤K with explicit player-prefix factorization and exact two-player collapse 2(K −
κd) = d2
1 + d2
2 + (d1 −d2)2; shrinking hardness trees by up to 86.49× via arbitrary-m matching trees
while proving global mixed-arity optimality (kv ∈{2, 3} for |V | = 6m −5, kv = 2 for N = 3m −2);
establishing PPAD-completeness strictly under κN+ = max{κd, ⌊N2/9⌋} while proving pure κN
is infeasible on every Mm (m ≥2); and delineating exact correlated (2m2, regret 1/12) and
chance-parallel (m2) barriers beyond which correlation-busting gadgets must go.
References
[1] Erwin H. Bareiss. Sylvester’s identity and multistep integer-preserving Gaussian elimination.
Mathematics of Computation, 22(103):565–578, 1968.
[2] Xi Chen, Xiaotie Deng, and Shang-Hua Teng. Settling the complexity of computing two-player
Nash equilibria. Journal of the ACM, 56(3):14:1–14:57, 2009.
[3] Vincent Cheval, Florian Horn, Soumyajit Paul, and Mahsa Shirmohammadi.
Comput-
ing normal-form correlated equilibria in extensive-form games is in PPAD, November 2026.
arXiv:2611.34897v1.
[4] Thomas M. Cover and Joy A. Thomas. Elements of Information Theory. Wiley-Interscience,
2nd edition, 2006.
16


--- Page 17 ---
Table 4: Verbatim SHA-256 digests of all bundled v2 verification sources, audits, manifest, and
zero-float certificates.
Bundled File
SHA-256 Digest (64 hex)
lean/ExtensiveFormNFCEV2.lean
4c53628f186f5ebeac892fdfffb901370ee2f193d29617e2cfedbb8f1e3661de
data/lean_axioms_audit.txt
7277b33d9808378aade8bfd234d33ed3a8ffc1d790f9b6046398784ab25f0b5b
src/verify_nfce_v2.py
41eb1c02d0f1c377c050aa8c747439e53870310d002b5abd3cfb5c8d12f83625
tests/test_nfce_v2.py
2be973c40842a86b83ff3b6f4136f3396d6c622c56915a23440607d7bd3ca74b
scripts/generate_figures_v2.py
75621675b7181cfcf994623b07cebd529845df25e5d5e7cb06e091964b26fc52
data/verification_report.json
d95d1983bb81089064e6979e3264af12a19a27b6e79c9a1ea30c0e1569616fa
data/certificates/MANIFEST.json
f7a68118d04d81d03ddf5b6f680e4327db6bf2a96920ed731353a594dcc0f7d3
data/certificates/cert01_lp_gap_benchmarks.json
983f3240f0ed2c3e2d749b14a0f60d325fd41aae43eb9042ffea0b3b09be2a85
data/certificates/cert02_depth10_path_lcm.json
9c6eccdc11640b824bd3e0bca22a426b9affbd41393fa024b1e12c9d8a29b8d1
data/certificates/cert03_dyadic_oracle_rounding.json
b1ff1d0bf9f9c1c4c2b9f4a7073b558dc3250e6958c1223aac781a8b820507de
data/certificates/cert04_r2_tight_realizations.json
5b7ce3e69376742896379c39258fa1a2f606b64dd57735f4afc22610920e919d
data/certificates/cert05_sequence_form_bareiss_compression.json
a8da2b6b6a6577e307122fb0ef3c0cafd479d2eca70e7195519dbe62fa643b3d
data/certificates/cert06_prefix_factorization_bfs.json
2559b7ef02e47926b841afab2e9d59198a322877ca6b1590e5cb83839e08b10e
data/certificates/cert07_two_player_collapse.json
9687d2dcfb553c26534364e4a50d3f4cb123d1d460c903b811bf9f122786da71
data/certificates/cert08_arbitrary_m_trees.json
10acfa1db2a819a25be9939ad615dd3d70b3a9d06f9cc73574728015161a3968
data/certificates/cert09_pure_kappa_N_infeasibility.json
2803045c51985661577453153a5f2e4243a1c08045dc7a65103a340d6b70e3ed
data/certificates/cert10_mixed_arity_and_b_ary_opt.json
0fb337b94273756fca2d318d2279b0baa2565ce29f42a2005975c31806b913f9
data/certificates/cert11_parametric_kappa_d_savings.json
c0aa0567fd63d68d52c6023148e46572e1574143c12c0e5865339b7c9dec9b9d
data/certificates/cert12_parametric_kappa_plus_savings.json
dce48a2004434b4009e10393767229e2e19da07f30cb043506974251b7e3fbdf
data/certificates/cert13_parametric_kappa_Nplus_completeness.json
6e296e8549b59736e99c9ca9974b28ee875c6902ea6c5437417b9929ae83294e
data/certificates/cert14_bos_2m2_barrier.json
fcb218e3e72d2ed0469792352f99190da7c2d7c41d881c0a2e580e5b8857ec48
data/certificates/cert15_parallel_chance_barrier.json
62aacaa9e10b93e730b11d77a2181f8ec28baa034d7c81d4bdb945bcd3b050e5
data/certificates/cert16_asymptotic_speedup_regime.json
06fc7c978acdcbc0104acc43e7a83755556cd721629986521a1e4ca486819225
[5] Kousha Etessami. The complexity of computing a (quasi-)perfect equilibrium for an n-player
extensive-form game of perfect recall. Games and Economic Behavior, 125:107–140, 2021.
[6] Wan Huang and Bernhard von Stengel. Computing an extensive-form correlated equilibrium in
polynomial time. In Internet and Network Economics (WINE 2008), volume 5385 of Lecture
Notes in Computer Science, pages 506–513. Springer, 2008.
[7] Albert Xin Jiang and Kevin Leyton-Brown. Polynomial-time computation of exact correlated
equilibrium in compact games. Games and Economic Behavior, 91:347–359, 2015.
[8] Daphne Koller and Nimrod Megiddo. Finding mixed strategies with small supports in extensive
form games. International Journal of Game Theory, 25(1):73–92, 1996.
[9] Bernhard von Stengel and Françoise Forges. Extensive-form correlated equilibrium: Definition
and computational complexity. Mathematics of Operations Research, 33(4):1002–1022, 2008.
17
