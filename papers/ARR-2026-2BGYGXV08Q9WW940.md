# The Exact Universal C3 Barrier, All-k-Copy Symmetric-Marginal Wall, and Non-Degeneracy Escape Phase Transition for Frankl's Union-Closed Sets Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2BGYGXV08Q9WW940/](https://airr.science/papers/ARR-2026-2BGYGXV08Q9WW940/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2BGYGXV08Q9WW940/ARR-2026-2BGYGXV08Q9WW940-v1.pdf](https://airr.science/papers/ARR-2026-2BGYGXV08Q9WW940/ARR-2026-2BGYGXV08Q9WW940-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2BGYGXV08Q9WW940` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Information Theory, Formal Mathematics
- **Keywords:** Frankl's union-closed sets conjecture, entropic method, coupled randomized protocols, information-theoretic impossibility barrier, comonotonic coupling, phase transition, Lean 4 formalization, exact rational interval arithmetic
- **AIRR-RATING-1.4 Screening:** 5.30/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262bgygxv08q9ww940.v1](https://n2t.net/ark:/77985/a1arr20262bgygxv08q9ww940.v1)

## How to Cite

> Lluis Eriksson (2026). The Exact Universal C3 Barrier, All-k-Copy Symmetric-Marginal Wall, and Non-Degeneracy Escape Phase Transition for Frankl's Union-Closed Sets Conjecture. AIRR.SCIENCE, ARR-2026-2BGYGXV08Q9WW940 (v1). https://airr.science/papers/ARR-2026-2BGYGXV08Q9WW940/

```bibtex
@article{arr_2026_2bgygxv08q9ww940,
  author  = {Lluis Eriksson},
  title   = {{The Exact Universal C3 Barrier, All-k-Copy Symmetric-Marginal Wall, and Non-Degeneracy Escape Phase Transition for Frankl's Union-Closed Sets Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2BGYGXV08Q9WW940 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2BGYGXV08Q9WW940/},
}
```

## Abstract

Following Gilmer's entropic breakthrough on Frankl's Union-Closed Sets Conjecture (1979), Costa and Sadhu (arXiv:2610.02295, 2026) recently proved an abundance lower bound of 0.382885254967 via a two-copy randomized protocol mixture over the coupling class C_3(P), together with a rank-1 product-kernel ceiling of 0.400361172398. We determine the exact sharp information-theoretic walls governing the entire symmetric-marginal one-coordinate paradigm and establish four main theorems. First (Universal C_3(P) Barrier), removing all rank-1 and kernel assumptions, every finite or countable mixture combining the independent two-copy protocol Pi^(0) with arbitrary conditionally i.i.d. protocols over C_3(P) and arbitrary k-copy independent protocols (k >= 3) is unconditionally bounded by c <= c_hat = 1 - max_{x in (0,1)} (x H_2(x) + (1 - H_2(x^2))/2) = 0.382885259966..., collapsing Costa and Sadhu's general ceiling by more than 0.017475912431 and proving their bound sits within 5.00e-9 of the absolute C_3(P) wall. Second (All-k-Copy Wall), even at zero coupling loss (rho = P^{otimes k}) for arbitrary mixed-arity zero-preserving maps (k >= 2), the achievable threshold is bounded above by c_max^{2-copy} = 1 - max x H_2(x) = 0.383051356586..., while pure k-copy walls decay strictly monotonically (k=3: 0.319719, k=4: 0.278123, k=5: 0.248067, k=6: 0.225045), proving k=2 is uniquely optimal. Third (Escape Phase Transition & Comonotonic Witness), over K_delta(P) = {(1-delta)rho + delta P^{x2}}, the exact upper barrier c_hat(delta) climbs strictly from c_hat(0) = 0.38288526 to a sharp critical kink at delta_c = 1/(2 m_2) = 0.810440229244... and plateaus at c_max^{2-copy}; constructively, we prove over the entire continuum [0,1]^2 (combining closed-form analytic boundary lemmas with a zero-float exact-Q 2D branch-and-bound cover of 6,614 certified rectangles) that the state-dependent comonotonic protocol Pi^(eta*) achieves exact diagonal optimality and strictly breaks c_hat in the product regime at c_1* = 0.382962 > c_hat. Fourth (Rank-K Additive + PSD No-Go), for every finite rank K in N, no additive plus PSD kernel lower bound vanishing at (0,0), (1,1), (0,1) can be positive anywhere along y = 1. All core reductions, identities, and rational interval bounds are formalized in 37 constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 11 axiom-free), backed by an AST-audited zero-float exact-Q verifier producing 17 SHA-256 certificates (C01-C17) and 87/87 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-2BGYGXV08Q9WW940 v1 [Combinatorics] 13 Dec 2026

The Exact Universal C3 Barrier, All-k-Copy
Symmetric-Marginal Wall,
and Non-Degeneracy Escape Phase Transition
for Frankl’s Union-Closed Sets Conjecture
Lluis Eriksson
December 6, 2026

Abstract
Following Gilmer’s entropic breakthrough on Frankl’s Union-Closed Sets Conjecture (1979),
Costa and Sadhu (arXiv:2610.02295, 2026) recently improved the proved abundance lower
bound to c ≥ 0.382885254967 via a two-copy randomized protocol mixture over the coupling class
C3 (P ), while establishing a rank-1 product-kernel ceiling of c < 0.400361172398. In this paper we
determine the exact sharp information-theoretic walls governing the entire symmetric-marginal
one-coordinate paradigm and reveal the precise mechanism required to transcend them. We
prove four main theorems:
(i) Exact Universal C3 (P ) Barrier (Theorem 3.4): Without any rank-1 or kernel-structure
assumption, every finite or countable convex mixture combining the independent two-copy
protocol Π(0) with arbitrary conditionally i.i.d. protocols over C3 (P )—and even arbitrary
k-copy independent protocols (k ≥ 3)—is unconditionally bounded by


c≤b
c = 1 − max xH2 (x) + 12 1 − H2 (x2 ) = 0.382885259966 . . . ,
x∈(0,1)

1
attained at the unique root x
b = 0.690907738725 . . . of (1 − x) ln 1−x
= x ln(1 + x). This
collapses the Costa–Sadhu general ceiling by more than 0.017475912431 and shows their
proved constant already sits within 5.00 × 10−9 of the absolute C3 (P ) wall.
(ii) Absolute All-k-Copy Symmetric-Marginal Wall (Theorem 4.2): Even if all C3 (P )
coupling degradation were eliminated completely (ρ = P ⊗k ) and arbitrary non-conditionallyi.i.d. zero-preserving k-copy maps were permitted across all arities k ≥ 2, the achievable
constant is bounded above by

c2-copy
= 1 − max xH2 (x) = 0.383051356586 . . . ,
max
x∈(0,1)

attained at x2 = 0.703506076430 . . ., while pure k-copy walls ck-copy
= 1−maxx xH2 (x)1/(k−1)
max
decay strictly monotonically (k = 3: 0.319718857173; k = 4: 0.278122948553; k = 5:
0.248067115703; k = 6: 0.225044557905), proving k = 2 is uniquely optimal.
∗
(iii) Non-Degeneracy Escape Phase Transition & Comonotonic Witness Π(η ) (Theorem 5.1): Over the δ-non-degenerate coupling family Kδ (P ) = {(1−δ)ρ+δP ⊗2 : ρ ∈ C3 (P )},
the exact upper barrier b
c(δ) climbs strictly monotonically from b
c(0) = b
c to a sharp
1
critical kink at δc = 2m
=
0.810440229244
.
.
.
and
plateaus
identically
at c2-copy
for
max
2
(η ∗ )
δ ∈ [δc , 1]. Constructively, we introduce the state-dependent comonotonic protocol Π
with kernel rη∗ (x, y) = xy + η ∗ (x)η ∗ (y)(min(x, y) − xy), prove exact diagonal optimality
H(gη∗ (x)) = maxu∈[x2 ,x] H(u), and prove over the entire continuum [0, 1]2 (combining closedform analytic boundary lemmas with a zero-float exact-Q 2D branch-and-bound cover of

1


6,614 certified rectangles) that in the product regime ρ = P ⊗2 it strictly breaks the C3 (P )
wall at c⋆1 = 0.382962 > b
c (within 1.6 × 10−7 of its slice critical value 0.382962158809 . . .).
(iv) Universal Rank-K Additive + PSD Corner-Identity No-Go (Theorem 6.1): For
every finite rank K ∈ N, no additive plus positive-semidefinite kernel lower bound vanishing
at (0, 0), (1, 1), (0, 1) can achieve a positive value anywhere along the boundary y = 1.
Every core algebraic reduction, derivative cancellation, corner identity, comonotonic kernel
identity, and certified rational interval bound is machine-checked in 37 constructive Lean 4.36.0
theorems (0 sorryAx, 0 Classical.choice, 11 axiom-free), backed by an AST-audited zerofloat exact-Q verifier generating 17 SHA-256 certificates (C01--C17, including the full
continuum 2D cover) and 87/87 adversarial pytest checks.

1

Introduction and Frontier Landscape

Frankl’s Union-Closed Sets Conjecture (1979) [5] asserts that in every finite union-closed family
F ⊆ 2[n] containing at least one nonempty set, there exists an element i ∈ [n] belonging to at least
half the members of F, i.e., maxi µ(i) ≥ 12 for the uniform distribution µ on F. For over four decades
the best general lower bounds vanished asymptotically as O(1/ log |F|), until Gilmer’s landmark
2022 entropic breakthrough [6] proved the first constant lower bound c = 0.01 by analyzing the
binary entropy of the union A ∪ B of two independent draws A, B ∼ µ.
Within weeks of Gilmer’s paper, Alweiss–Huang–Sellke [1], Chase–Lovett [3], Pebody [8], and
Sawin [9] sharpened the two-copy independent one-coordinate inequality to the exact golden-ratio
threshold
√
3− 5
= 0.381966011250 . . . ,
cgold =
2
which was quickly shown to be tight for the single independent two-copy protocol Π(0) via two-point
distributions supported on {0, x}. Sawin [9] also observed that coupling A and B sequentially via
the coordinate-by-coordinate chain rule could transcend the golden ratio, initiating the search for
coupled randomized protocols. Yu [10] achieved c ≥ 0.3823455 and Cambie [2] analyzed approximateunion-closed variants; Liu [7] formulated a refined coupled protocol conjecturing c ≈ 0.382709088.
Most recently, Costa and Sadhu [4] introduced a systematic framework of two-copy randomized
protocols over the three-condition coupling class C3 (P ), proving
cCS = 0.382885254967 . . .
by mixing the independent protocol Π(0) with a tailored conditionally i.i.d. protocol, while simultaneously proving a general ceiling c < 1 − xc = 0.400361172398 . . . (where H(xc ) − 12 H(x2c ) = 12 ln 2)
for rank-1 product-kernel constructions.
This left an intriguing gap of 0.017476 between the proved bound 0.382885255 and the general
ceiling 0.400361172, raising four fundamental questions:
Q1. Can richer (non-rank-1, multi-protocol, or mixed-arity k-copy) randomized mixtures over C3 (P )
push closer to 0.400361, or is 0.38288526 already the exact ceiling of C3 (P )?
Q2. What happens if all C3 (P ) coupling degradation disappears completely (ρ = P ⊗k ) and one
optimizes over all zero-preserving k-copy maps (k ≥ 2) with symmetric marginals?
Q3. How sharply does the barrier relax when a fraction δ ∈ (0, 1] of product coupling is guaranteed,
and can a simple conditionally i.i.d. protocol constructively cross b
c?
Q4. Can higher-rank additive plus positive-semidefinite (PSD) kernel lower bounds circumvent the
rank-1 boundary obstruction?
We resolve all four questions completely and sharply. Table 1 and Figure 1 summarize the
resulting 9-level landscape. The headline strategic conclusion is stark: the entire symmetric-marginal
2


Table 1: Complete 9-level certified hierarchy of abundance bounds and impossibility walls for
Frankl’s Union-Closed Sets Conjecture, verified in exact Q arithmetic (Certificate C14, Lean thm30).
Level
1
2
3
4
5
6
7
8
9

Milestone / Exact Information-Theoretic Wall

Certified Value

Universal 3-copy symmetric-marginal wall c3-copy
(Thm.
4.2)
max
√

Gilmer / AHS / CL / Pebody / Sawin (2022) (3 − 5)/2
Yu (2023) [10] coupled two-copy bound
Liu (2024) [7] conjectured coupled bound
Costa–Sadhu (2026) [4] proved C3 (P ) mixture
Universal C3 (P ) Impossibility Barrier b
c (Thm. 3.4, NEW)
∗
Comonotonic Π(η ) 2D Product Threshold c⋆1 (Thm. 5.1, NEW)
Universal All-2-Copy Wall c2-copy
(Thm. 4.2, NEW)
max
Costa–Sadhu (2026) Prop. 4.1 rank-1 general ceiling 1 − xc

0.319718857173 . . .
0.381966011250 . . .
0.3823455 . . .
0.382709088 . . .
0.382885254967
0.382885259966 . . .
0.382962 (2D cont.)
0.383051356586 . . .
0.400361172398 . . .

one-coordinate entropic paradigm—even with zero coupling loss and arbitrary mixed k-copy protocols—
cannot cross c2-copy
= 0.383051356587. Any future assault toward 0.40 or Frankl’s 0.50 must break
max
either identical marginals (P1 ̸= P2 ) or one-coordinate tensorization.

2

Preliminaries: One-Coordinate Protocols and the C3 (P ) Class

Throughout this paper, H(p) = −p ln p − (1 − p) ln(1 − p) denotes the binary entropy in nats
(0 ln 0 := 0) and H2 (p) = H(p)/ ln 2 ∈ [0, 1] denotes the binary entropy in bits.
Definition 2.1 (One-Coordinate Entropic Reduction). Let F ⊆ 2[n] be a finite union-closed family
with probability distribution µ satisfying maxi∈[n] µ(i) ≤ c < 12 , and let m := 1 − c ∈ ( 12 , 1). For
A ∼ µ written as a complement indicator vector Xi = 1i∈A
/ ∈ {0, 1}, we have E[Xi ] ≥ m for every
coordinate i, and union-closure of F becomes intersection-closure of X: if X (1) , . . . , X (k) are drawn
from F, then their coordinatewise product X (1) · · · X (k) also lies in F. By the chain rule of Shannon
entropy, if a randomized k-copy coupling protocol establishes a one-coordinate inequality
X


wj inf EX∼ρ H rj (X) ≥ γ EX∼P [H(X)]
(1)
j∈I

ρ∈Kj (P )

with γ ≥ 1 for every Borel probability measure P on [0, 1] satisfying EX∼P [X] ≥ m, then no
union-closed family can have maxi µ(i) ≤ 1 − m, yielding the abundance bound c > 1 − m.
Definition 2.2 (Conditionally i.i.d. Protocols and the Coupling Class C3 (P ) [4]). A two-copy
conditionally i.i.d. protocol Π is specified by a measurable response function ϕ : [0, 1] × Ω → [0, 1] on
a probability space (Ω, ν) satisfying the marginal-preservation identity
Z
ϕ(x, ω) dν(ω) = x
for all x ∈ [0, 1].
(2)
Ω

Its two-copy success-probability kernel is
Z
rΠ (x, y) :=
ϕ(x, ω)ϕ(y, ω) dν(ω) ∈ [0, min(x, y)].

(3)

Ω

In particular, ϕ(0, ω) = 0 ν-a.e. and ϕ(1, ω) = 1 ν-a.e., which immediately forces the boundary
identities
rΠ (x, 0) = rΠ (0, y) = 0,

rΠ (x, 1) = x,
3

rΠ (1, y) = y,

rΠ (1, 1) = 1.

(4)


Figure 1: (a) Exact Probe 2 barrier functionals J(x) (Universal C3 (P ) wall) and K(x) (Universal
All-2-Copy wall), showing the exact coupling penalty 12 (1 − H2 (x2 )) and maximizers x
b = 0.690908,
x2 = 0.703506. (b) Zoomed frontier comparison demonstrating how Theorem 3.4 collapses Costa–
Sadhu’s general ceiling (0.400361) down to b
c = 0.38288526, just 5.00 × 10−9 above their proved
∗
bound, while Π(η ) crosses b
c in the product regime and stays strictly below Theorem 4.2’s wall
c2-copy
=
0.38305136.
max
The independent two-copy protocol Π(0) corresponds to ϕ0 (x, ω) ≡ x with kernel r0 (x, y) = xy and
product coupling class K0 (P ) = {P ⊗2 }. For a general coupled two-copy protocol Π, sequential
chain-rule conditioning produces a symmetric coupling ρ on [0, 1]2 in the three-condition class
C3 (P ) [4], consisting of all symmetric probability measures ρ on [0, 1]2 with both marginals equal to
P such that:
(C1) E(X,Y )∼ρ [XY ] ≥ (EX∼P [X])2 (nonnegative correlation);
(C2) ρ is conditionally exchangeable on the positive-correlation
Psupport (in particular, ρ may be
any convex combination of product measures Q⊗2
with
a
a λa Qa = P , i.e., any symmetric
mixture of i.i.d. pairs with marginal P );
(C3) ρ preserves the one-coordinate marginal P on both coordinates.
Remark 2.3 (Admissibility
Couplings
in C3 (PP
)). Any finite mixture of
Ps of Mixture-of-Products
P
⊗2 with λ ≥ 0,
product measures ρ =
λ
Q
λ
=
1,
and
a
a=1 a a
a a
a λa Qa = P belongs to
C3 (P ): it is P
symmetric with marginal
P P , conditionally i.i.d. given the mixture index a, and satisfies
Eρ [XY ] = a λa (EQa [X])2 ≥ ( a λa EQa [X])2 = (EP [X])2 by Jensen’s inequality. Both of our
universal adversary probes (ρ1 (t) and ρ2 ) are explicit two-component or one-component mixtures of
product measures, so they lie inside C3 (P ) under every variant of the definition!

3

Theorem 1: The Exact Universal C3 (P ) Impossibility Barrier

We now prove that removing Costa–Sadhu’s rank-1 kernel restriction—and even allowing arbitrary
countable mixtures of conditionally i.i.d. protocols over C3 (P ) together with arbitrary k-copy
independent protocols (k ≥ 3)—cannot surpass the sharp constant b
c = 0.3828852599667978 . . ..
Definition 3.1 (Mixed-Protocol Admissibility over C3 (P )). Let M = {w0 , (wj , Π(j) )j∈JP
, (w
ek )k≥3 }
be
any
convex
combination
with
nonnegative
weights
summing
to
1,
namely
w
+
0
j∈J wj +
P
ek = 1, combining:
k≥3 w
4


 weight w0 on the independent two-copy protocol Π(0) (K0 (P ) = {P ⊗2 });
 weights wj on arbitrary conditionally i.i.d. two-copy protocols Π(j) evaluated worst-case over
C3 (P );
 weights w
ek on k-copy independent protocols rk (x1 , . . . , xk ) = x1 · · · xk (k ≥ 3) over P ⊗k .
We say M is (m, γ)-valid if for every Borel probability measure P on [0, 1] with EP [X] ≥ m,
X

 X
w0 EP ⊗2 [H(XY )] +
wj inf Eρ H(rj (X, Y )) +
w
ek EP ⊗k [H(X1 · · · Xk )] ≥ γ EP [H(X)].
ρ∈C3 (P )

j∈J

k≥3

(5)
Lemma 3.2 (Probe 1 — Decoupled Three-Point Mixture and Universal Weight Floor). Suppose
M is (m, γ)-valid for m ∈ (0, 32 ) and γ > 0. Then
X
2m w0 +
kmk−1 w
ek ≥ γ.
(6)
k≥3

In particular, since kmk−1 < 2m strictly for every k ≥ 3 and m ∈ (0, 23 ), we unconditionally have
X
γ
γ
w0 +
w
ek ≥
,
and if w
ek = 0 ∀k ≥ 3, w0 ≥
.
(7)
2m
2m
k≥3

Proof. Fix any y ∈ (0, 1) (for instance y = 12 ) and any t ∈ (0, 1), and consider the three-point
probability measure
P1 (t) := m δ1 + (1 − m) Q2 (t),

Q2 (t) := (1 − t) δ0 + t δy .

Its mean satisfies EP1 (t) [X] = m + (1 − m)ty > m (formalized in Lean thm01), so (5) applies to P1 (t)
for every t ∈ (0, 1). Moreover,
EP1 (t) [H(X)] = (1 − m) t H(y) > 0,
since H(0) = H(1) = 0. Now evaluate each of the three terms on the left-hand side of (5):
(a) Independent two-copy term Π(0) : Direct expansion (Lean thm02) gives

EP1 (t)⊗2 [H(XY )] = (1 − m) t 2m H(y) + (1 − m) t H(y 2 ) .
(b) Arbitrary C3 (P1 (t)) protocol term Π(j) : Define the decoupled two-component mixture-of-products
coupling

ρ1 (t) := m δ(1,1) + (1 − m) Q2 (t)⊗2 ∈ C3 P1 (t) .
Observe that ρ1 (t) puts mass m on (1, 1), mass (1 − m)(1 − t)2 on (0, 0), mass (1 − m)t(1 − t)
on each of (0, y) and (y, 0), and mass (1 − m)t2 on (y, y). By the boundary identities (4), every
conditionally i.i.d. protocol Π(j) satisfies rj (1, 1) = 1 and rj (0, 0) = rj (0, y) = rj (y, 0) = 0, so
H(rj (x, y)) = 0 on every atom of ρ1 (t) except (y, y)! Hence

inf
Eρ [H(rj (X, Y ))] ≤ Eρ1 (t) [H(rj (X, Y ))] = (1 − m) t2 H rj (y, y) ≤ (1 − m) t2 ln 2.
ρ∈C3 (P1 (t))

(c) Higher-copy independent term (k ≥ 3): A tuple (X1 , . . . , Xk ) ∼ P1 (t)⊗k has nonzero entropy
H(X1 · · · Xk ) only if no coordinate is 0 and at least one coordinate is y. The event of having
exactly one coordinate equal to y and k −1 coordinates equal to 1 has probability kmk−1 (1−m)t,
while all events with r ≥ 2 coordinates equal to y have total probability at most k2 (1 − m)2 t2 .
Thus

EP1 (t)⊗k [H(X1 · · · Xk )] = (1 − m) t kmk−1 H(y) + Ok (t) .
5


Dividing (5) by (1 − m)t H(y) > 0 and letting t → 0+ , uniform integrability for arbitrary countable
weights (w
ek )k≥3 follows immediately from the exact finite-difference bound: for every k ≥ 3 and
u := (1 − m)t > 0 small enough that m + u ≤ 23 ,
k  
X
k
mk−r ur H(y r )
r
r=1

4
≤ (m + u)k − mk ln 2 ≤ u k(m + u)k−1 ln 2 ≤ u ln 2.
3

EP1 (t)⊗k [H(X1 · · · Xk )] =

Hence dominated convergence applies unconditionally to all three terms, yielding (6). Finally, by
induction on k ≥ 3 (Lean thm03), m < 32 implies kmk−1 < 2m strictly for all k ≥ 3, yielding (7).
Lemma 3.3 (Probe 2 — Zero-Diluted Product Measure and Master Reduction). Suppose M is
(m, γ)-valid for m ∈ (0, 23 ). Then for every x ∈ [m, 1),


X  m k−2
X 
γ x H(x) ≤ m w0 H(x2 ) +
w
ek
H(xk ) + 1 − w0 −
w
ek ln 2 .
x
k≥3

(8)

k≥3

Combining (6) and (8) unconditionally yields
γ J(x) ≤ m

(9)

for all x ∈ [m, 1) whenever w
ek = 0 for all k ≥ 3, and also for arbitrary mixed-arity weights (w
ek )k≥3
1
3
3
2
at every x ∈ [m, 1) satisfying x ≤ 2 and (m/x)H(x ) ≤ H(x ) (both of which hold strictly at x = x
b
whenever m ≤ 0.62), where the exact Universal C3 Barrier Functional is
J(x) := x H2 (x) +

 2x H(x) + ln 2 − H(x2 )
1
1 − H2 (x2 ) =
.
2
2 ln 2

(10)

Proof. For any x ∈ [m, 1), consider the two-point zero-diluted probability measure

m
m
P2 (x) :=
δx + 1 −
δ0 ,
x
x
⊗2
which satisfies EP2 (x) [X] = m and EP2 (x) [H(X)] = m
x H(x). The product measure ρ2 := P2 (x)
⊗2
lies in C3 (P2 (x)). On P2 (x) , the only atom where rj (X, Y ) can be nonzero is (x, x), which has
probability (m/x)2 ; hence Eρ2 [H(r0 (X, Y ))] = (m/x)2 H(x2 ) and inf ρ∈C3 (P2 (x)) Eρ [H(rj (X, Y ))] ≤
(m/x)2 H(rj (x, x)) ≤ (m/x)2 ln 2. Similarly, for k ≥ 3, EP2 (x)⊗k [H(X1 · · · Xk )] = (m/x)k H(xk ).
Dividing (5) by m/x > 0Pgives (8).
Now let W := w0 + k≥3 w
ek = 0, the sum over k ≥ 3 vanishes identically. When
ek . When w
w
ek ≥ 0 are arbitrary and (m/x)H(x3 ) ≤ H(x2 ) with x3 ≤ 12 , monotonicity of H on [0, 12 ] gives
H(xk ) ≤ H(x3 ) and (m/x)k−2 ≤ m/x for every k ≥ 3, so (m/x)k−2 H(xk ) ≤ H(x2 ) for every k ≥ 3.
(At x = x
b ≈ 0.690908 and m ≤ 0.62, x
b3 ≈ 0.3298 < 21 and m
x3 ) ≤ 0.8974 × 0.6341 < 0.570 <
x
b H(b
0.6921 ≈ H(b
x2 ).) In both cases, (8) implies

γ x H(x) ≤ m W H(x2 ) + (1 − W ) ln 2 .
γ
Substituting W ≥ 2m
from (7) and using ln 2 − H(x2 ) ≥ 0 (exact algebraic elimination formalized
in Lean thm04) yields

2γ x H(x) ≤ 2m ln 2 − 2m W (ln 2 − H(x2 )) ≤ 2m ln 2 − γ(ln 2 − H(x2 )),
which rearranges identically to γ J(x) ≤ m.
6


Theorem 3.4 (Exact Universal C3 (P ) Impossibility Barrier). The barrier functional J(x) =
xH2 (x) + 12 (1 − H2 (x2 )) is strictly increasing on (0, 12 ], strictly concave on [ 12 , 1), has derivative
ln 2 · J ′ (x) = (x − 1) ln(1 − x) − x ln(1 + x),

(11)

1
and attains its unique global maximum on (0, 1) at the unique root x
b ∈ ( 12 , 1) of (1 − x) ln 1−x
=
x ln(1 + x), certified in exact Q arithmetic (Certificate C02) to

x
b = 0.690907738725 . . . ,

m
b = J(b
x) = 0.617114740033 . . . ,

b
c := 1 − m
b = 0.382885259966 . . .

Consequently, for every m ∈ (0, 23 ), no (m, 1)-valid protocol mixture M over C3 (P ) (with or
without arbitrary k-copy independent protocols, k ≥ 3) can certify an abundance bound c = 1 − m
exceeding b
c (i.e., c ≤ b
c). In particular, this improves the Costa–Sadhu general product ceiling
1 − xc = 0.400361172398 . . . by 0.017475912431 . . . (Certificate C03).
Proof. Differentiating xH(x) = −x2 ln x − x(1 − x) ln(1 − x) gives

d
xH(x) = −2x ln x + (2x − 1) ln(1 − x),
dx
while differentiating 21 H(x2 ) gives

d 1
1 − x2
H(x2 ) = x ln
= x ln(1 + x) + x ln(1 − x) − 2x ln x.
dx 2
x2
Subtracting these two expressions cancels −2x ln x identically (formalized in Lean thm31) to produce (11). Differentiating twice more yields
ln 2 · J ′′ (x) = ln

1−x
1
+
,
1+x 1+x

ln 2 · J ′′′ (x) = −

1
1
1
−
−
<0
1 − x 1 + x (1 + x)2

for every x ∈ (0, 1). Thus J ′ is strictly concave on (0, 1). Since limx→0+ J ′ (x) = 0 and J ′ ( 12 ) =
ln 2−ln(3/2)
> 0, strict concavity of J ′ forces J ′ (x) > 0 for all x ∈ (0, 12 ], so J is strictly increasing on
2 ln 2
2x
2x
1
1+x
2x
u
(0, 2 ]. On [ 12 , 1), using ln 1−x
1+x = − ln 1−x < − 1+x (from ln(1 + u) > 1+u = 1+x at u = 1−x > 0), we
1
′
obtain ln 2 · J ′′ (x) < 1−2x
1+x ≤ 0, proving strict concavity on [ 2 , 1). Since limx→1− J (x) = −1 < 0, J
attains its unique global maximum on (0, 1) at the unique root x
b ∈ ( 12 , 1). Constructive rational
interval arithmetic (Lean thm22--thm26 and Certificate C02) verifies J ′ (b
xlo ) > 0 > J ′ (b
xhi ) on
[b
xlo , x
bhi ] ⊂ [0.690907738725, 0.690907738726] and certifies m
b ∈ [0.617114740033, 0.617114740034],
giving b
c=1−m
b ∈ [0.382885259966, 0.382885259967]. Setting γ = 1 in Lemma 3.3 at x = x
b forces
m ≥ J(b
x) = m
b (note that if m ≥ 0.62 > m
b the bound 1 − m ≤ b
c already holds trivially, while if
m ∈ (0, 0.62) then m < x
b and (m/b
x)H(b
x3 ) < H(b
x2 ) holds strictly), hence c = 1 − m ≤ b
c.
Remark 3.5 (Sharpness to 5 × 10−9 ). Costa and Sadhu’s proved bound 0.382885254967 lies only
5.00 × 10−9 below b
c = 0.382885259967. Thus our Theorem 3.4 proves that their specific protocol
already extracted 99.9999987% of the entire information-theoretic capacity of C3 (P )!

4

Theorem 2: The Absolute All-k-Copy Symmetric-Marginal Wall

A natural reaction to Theorem 3.4 is to ask whether the barrier b
c = 0.38288526 is merely an artifact
of the C3 (P ) coupling relaxation, or whether eliminating coupling loss entirely—or passing to k ≥ 3
copies—can break through to 0.40 or 0.50. Theorem 4.2 gives a definitive negative answer.
7


Definition 4.1 (Zero-Preserving Symmetric-Marginal k-Copy Protocols at Zero Coupling Loss).
For any integer k ≥ 2, call a measurable map r : [0, 1]k → [0, 1] zero-preserving if r(x1 , . . . , xk ) = 0
whenever min(x1 , . . . , xk ) = 0. (Every valid union-closed one-coordinate protocol is automatically
zero-preserving, because if a coordinate marginal satisfies xi = P(i ∈
/SAi ) = 0, then i ∈ Ai almost
surely, forcing i ∈ A1 ∪ · · · ∪ Ak almost surely and hence r = P(i ∈
/P ks=1 As ) = 0.) An arbitrary
⋆
mixed-arity protocol mixture M = {(wj , kj , rj )}j∈J with kj ≥ 2, j wj = 1, and zero coupling
loss (ρ = P ⊗kj ) is (m, 1)-valid if for every Borel probability measure P on [0, 1] with EP [X] ≥ m,
X


wj EX∼P ⊗kj H rj (X) ≥ EX∼P [H(X)].
(12)
j∈J

Theorem 4.2 (Absolute All-k-Copy Symmetric-Marginal Wall). Let m ∈ (0, 1), and let M⋆ =
{(wj , kj , rj )}j∈J be any (m, 1)-valid mixed-arity zero-preserving protocol mixture at zero coupling
loss.
(a) Pure k-copy wall (kj ≡ k ≥ 2): For every k ≥ 2,
1

1 − m ≤ ck-copy
:= 1 − max x H2 (x) k−1 ,
max

(13)

x∈(0,1)

k-copy
= 0 (Table 2).
and the sequence (ck-copy
max )k≥2 is strictly decreasing in k with limk→∞ cmax
(b) Universal mixed-arity wall (kj ≥ 2 arbitrary): For every mixed-arity protocol M⋆ (even
non-conditionally-i.i.d. and at zero coupling loss),

1 − m ≤ c2-copy
:= 1 − max x H2 (x) = 0.383051356586 . . . ,
max

(14)

x∈(0,1)

attained at the unique root x2 = 0.703506076430 . . . of H(x)+x ln 1−x
x = 0, where m2 = K(x2 ) =
0.616948643413 . . . (Certificates C04, C05; Lean thm05, thm27--thm29).
m
Proof. Evaluate (12) on Probe 2, P2 (x) = m
x δx + (1 − x )δ0 , for any x ∈ [m, 1). By zerok
preservation, rj (X) = 0 unless X = (x, . . . , x) ∈ [0, 1] j , which occurs with probability (m/x)kj .
Since H(rj (x, . . . , x)) ≤ ln 2, we obtain

X  m kj
m
ln 2.
H(x) ≤
wj
x
x

(15)

j∈J

For pure k-copy protocols (kj ≡ k), (15) simplifies immediately to (m/x)k−1 ≥ H2 (x), i.e., m ≥
xH2 (x)1/(k−1) , giving (13). For strictly decreasing monotonicity in k, note that H2 (x) ∈ (0, 1) for all
x ̸= 12 (and at x = 12 , 12 H2 ( 12 )1/(k−1) = 12 < m2 ), so xH2 (x)1/(k−1) increases strictly with k at every
x ∈ ( 12 , 1), driving ck-copy
strictly downward; as k → ∞, taking xk = 1− k1 gives xk H2 (xk )1/(k−1) → 1,
max
so ck-copy
→ 0.
max
For arbitrary mixed-arity protocols (kj ≥ 2), since 0 < m ≤ x implies (m/x)kj ≤ (m/x)2 for
m 2
every kj ≥ 2 (Lean thm05), (15) collapses to m
x H(x) ≤ ( x ) ln 2, i.e., m ≥ K(x) := xH2 (x) for
′
all x ∈ [m, 1). Differentiating gives ln 2 · K (x) = −2x ln x + (2x − 1) ln(1 − x) and ln 2 · K ′′ (x) =
1
1
1
1
2 ln 1−x
x − 1−x < 0 on [ 2 , 1) (while K(x) ≤ 2 < K(x2 ) on (0, 2 ]), guaranteeing a unique global
1
maximizer x2 ∈ ( 2 , 1), certified in exact Q arithmetic by C04 to x2 = 0.703506076430 . . . and
c2-copy
max = 1 − K(x2 ) = 0.383051356586 . . ..

8


Table 2: Certified Universal All-k-Copy Symmetric-Marginal Walls ck-copy
for k = 2, . . . , 6 at zero
max
coupling loss (Certificate C05). Note that every k ≥ 3 falls far below Gilmer’s golden ratio 0.381966.
Copies k

Optimal Probe Atom xk

mk = maxx xH2 (x)1/(k−1)

Absolute Wall ck-copy
= 1 − mk
max

2
3
4
5
6

0.7035060764
0.7878398702
0.8341745129
0.8635823417
0.8839571001

0.6169486434
0.6802811428
0.7218770514
0.7519328842
0.7749554420

0.3830513565
0.3197188571
0.2781229485
0.2480671157
0.2250445579

5

Theorem 3: Non-Degeneracy Escape Phase Transition and Pro∗
tocol Π(η )

Between the Universal C3 (P ) Barrier b
c = 0.38288526 and the Absolute All-2-Copy Wall c2-copy
max =
−4
0.38305136 lies a narrow but structurally fascinating corridor of width 1.660966 × 10
(Certificate C04). We now characterize this corridor completely from both sides: an exact upper
phase-transition curve b
c(δ) quantifying how much independent coupling δ is required to climb out of
∗
C3 (P ), and an explicit, constructively verified conditionally i.i.d. protocol Π(η ) that strictly pierces
b
c in the product regime.

5.1

The δ-Non-Degenerate Escape Phase Transition

For δ ∈ [0, 1], define the δ-non-degenerate coupling class

Kδ (P ) := (1 − δ) ρ + δ P ⊗2 : ρ ∈ C3 (P ) ,
which interpolates continuously from pure C3 (P ) at δ = 0 to the zero-loss product class {P ⊗2 } at
δ = 1.
Theorem 5.1 (Escape Phase Transition and Comonotonic Witness).
(a) Exact Escape Barrier b
c(δ): For every m ∈ (0, 23 ) and every (m, 1)-valid two-copy mixture
combining Π(0) (weight w0 ) with arbitrary conditionally i.i.d. protocols over Kδ (P ), we have
1−m≤b
c(δ), where

2(1 − d) x H(x) + ln 2 − H(x2 )

b
c(δ) := 1 − max Jδeff (x),
Jd (x) :=
,
(16)
x∈(0,1)
2 ln 2 − d H(x2 )
with δeff = min(δ, δc ) and exact critical kink
δc :=

1
= 0.810440229244 . . .
2m2

(17)

On [0, δc ], b
c(δ) is strictly increasing (governed by the exact algebraic identities


(d2 − d1 ) ln 2 − H(x2 ) 2x H(x) − H(x2 )


Jd1 (x) − Jd2 (x) =
>0
(18)
2 ln 2 − d1 H(x2 ) ln 2 − d2 H(x2 )
√
for all 0 ≤ d1 < d2 ≤ δc and all x ∈ (0, 1) \ {1/ 2}, via the universal identity 2xH(x) − H(x2 ) =
(1 − x)[(1 + x) ln(1 + x) + (1 − x) ln(1 − x)] > 0, formalized in Lean thm33, thm36), climbing
continuously from b
c(0) = b
c = 0.38288526 to b
c(δc ) = c2-copy
= 0.38305136, and saturating
max
2-copy
identically at b
c(δ) = cmax for all δ ∈ [δc , 1] (Table 3, Figure 2).
9


∗

(b) Constructive Witness Π(η ) Crossing b
c (Rigorous Continuum 2D Proof ): Define the
∗)
(η
state-dependent comonotonic protocol Π
on (Ω, ν) = ([0, 1], Leb) by


ϕη∗ (x, u) := 1 − η ∗ (x) x + η ∗ (x) 1u≤x ,

η ∗ (x) :=


1,



s


1

0 ≤ x ≤ 12 ,

2 −x

2


x(1 − x)




0,

,

1
√1
2 < x < 2,

(19)

√1 ≤ x ≤ 1.
2

R1
∗
Then Π(η ) is a valid conditionally i.i.d. protocol (0 ≤ ϕη∗ ≤ 1, 0 ϕη∗ (x, u) du = x) with exact
closed-form kernel

rη∗ (x, y) = xy + η ∗ (x)η ∗ (y) min(x, y) − xy ,
(20)
achieving exact pointwise diagonal optimality H(rη∗ (x, x)) = maxu∈[x2 ,x] H(u) ≥ H(x) for every
∗
x ∈ [0, 1]. Moreover, in the product regime ρ = P ⊗2 , Π(η ) satisfies the continuum 2D dominance
inequality

xH(y) + yH(x)
H rη∗ (x, y) ≥
∀(x, y) ∈ [0, 1]2
(21)
2m⋆1
at the certified rational threshold m⋆1 := 0.617038, yielding an unconditional product-regime
−5
abundance threshold c⋆1 := 1 − m⋆1 = 0.382962 > b
c = 0.382885259966 . . . (margin > 7.674 × 10
√ ,
−7
within 1.6 × 10 of the slice critical value 1 − m1 = 0.382962158809 . . . at (0.68602294, 1/ 2);
Certificates C11, C12, C17; Lean thm15–thm20, thm35, thm37).
Proof. Part (a): On Probe 1 P1 (t) with coupling (1 − δ)ρ1 (t) + δP1 (t)⊗2 ∈ Kδ (P1 (t)), every non-Π(0)
protocol receives δ · 2m(1 − m)tH(y) + O(t2 ) from its δP1 (t)⊗2 component. Dividing by (1 − m)tH(y)
and taking t → 0+ yields the relaxed Probe 1 weight floor

2m w0 + (1 − w0 )δ ≥ 1 ⇐⇒ 2m(1 − δ)w0 ≥ 1 − 2mδ.
1
If 1 − 2mδ ≤ 0 (i.e., δ ≥ 2m
), then w0 = 0 is permitted and Probe 2 reduces directly to m ≥ K(x)
1
with optimum m2 = K(x2 ), hence the kink occurs precisely at δc = 2m
= 0.810440229244 . . . (Lean
2
1−2mδ
thm32). If δ < δc , eliminating w0 ≥ 2m(1−δ) against Probe 2 xH(x) ≤ m(w0 H(x2 ) + (1 − w0 ) ln 2)
(formalized constructively in Lean thm06, with specialization at δ = 0 recovering Theorem 3.4 in
thm07) yields

2(1 − δ)xH(x) + (ln 2 − H(x2 )) ≤ 2m(ln 2 − δH(x2 ))

⇐⇒

Jδ (x) ≤ m

for every x ∈ [m, 1). To confirm that the global maximizer x∗ (δ) of Jδ on (0, 1) lies in [m, 1)
(so P2 (x∗ (δ)) is a valid probability measure): if m ≥ maxx∈(0,1) Jδ (x), then 1 − m ≤ b
c(δ) holds
trivially; otherwise m < maxx∈(0,1) Jδ (x) ≤ m
b < 0.62, whereas for every x ∈ (0, 0.62] we have
Jδ (x) ≤ J0 (x) ≤ J0 (0.62) < 0.614 < m2 ≤ Jδ (x2 ) ≤ maxu∈(0,1) Jδ (u) (since J0 is strictly increasing
on (0, x
b] and x
b > 0.69), forcing x∗ (δ) > 0.62 > m. Thus m ≥ Jδ (x∗ (δ)) holds unconditionally.
Direct ring expansion (Lean thm33) proves the numerator identity (18). Furthermore, cancelling
−2x2 ln x + 2x2 ln x = 0 identically (formalized in Lean thm36) gives the closed-form identity
h
i
2xH(x) − H(x2 ) = (1 − x) (1 + x) ln(1 + x) + (1 − x) ln(1 − x) > 0
∀x ∈ (0, 1),
where strict positivity follows immediately from Jensen’s inequality applied to the strictly convex
function u 7→ u ln u on (0, ∞): 12 [(1 + x) ln(1 + x) + (1 − x) ln(1 − x)] > 1 · ln 1 = 0. Therefore
10


√
Jd2 (x) < Jd1 (x) holds √
pointwise for every 0 ≤ d1 < d2√≤ δc and every√x ∈ (0, 1) \ {1/ 2}. At the
lone exception x = 1/ 2 (where H(x2 ) = ln 2), Jd (1/ 2) = √12 H2 (1/ 2) = 0.6169007 . . . < m2 =
0.6169486 . . . ≤ maxx∈(0,1) Jd2 (x) (since Jd2 (x2 ) ≥ Jδc (x2 ) = m2 ), so any maximizer x∗ (d2 ) of Jd2
√
satisfies x∗ (d2 ) ̸= 1/ 2. Consequently,


max Jd2 (x) = Jd2 x∗ (d2 ) < Jd1 x∗ (d2 ) ≤ max Jd1 (x),
x∈(0,1)

x∈(0,1)

proving strict monotonicity of b
c(δ) on all of [0, δc ] without requiring any a priori localization of
1
∗
x (δ). At δ = δc = 2m2 , direct substitution gives Jδc (x2 ) = m2 , yielding continuity at the kink.
R1
Part (b): Marginal preservation 0 ϕη∗ (x, u) du = (1 − η ∗ (x))x + η ∗ (x)x = x and admissibility 0 ≤ ϕη∗ ≤ 1 are immediate (Lean thm15, thm16). Partitioning [0, 1] into [0, min(x, y)],
[min(x, y), max(x, y)], and [max(x, y), 1] integrates ϕη∗ (x, u)ϕη∗ (y, u) identically to (20) (Lean
thm17). On the diagonal x = y, gη∗ (x) := rη∗ (x, x) = x2 + η ∗ (x)2 x(1 − x) equals x on [0, 12 ],
equals 12 on ( 12 , √12 ) (Lean thm18, thm19), and equals x2 ∈ [ 12 , x] on [ √12 , 1] (Lean thm20), maximizing H(u) over [x2 , x].
We now give a complete, gap-free continuum proof of (21) over all (x, y) ∈ [0, 1]2 at m⋆1 = 0.617038.
By symmetry (x ↔ y), it suffices to treat 0 ≤ x ≤ y ≤ 1. We first record three elementary structural
properties:
2
(i) Monotonicity of η ∗ and rη∗ : On ( 12 , √12 ), differentiating η ∗ (u)2 = 1/2−u
u(1−u) gives the exact identity
(formalized in Lean thm35)
d ∗ 2  −(u − 21 )2 − 41
η (u) =
< 0,
du
u2 (1 − u)2
so η ∗ is monotonically non-increasing on all of [0, 1]. For 0 ≤ x ≤ y ≤ 1, writing α :=
η ∗ (x)η ∗ (y) ∈ [0, 1], we have rη∗ (x, y) = x(α + (1 − α)y), which is monotonically increasing in
each of x, y, and α.
√
∗
(ii) Universal cusp-free smooth lower bound H(r
√η∗ (x, y)) ≥ H(xy): For y ≥ 1/ 2 we have η (y) = 0
∗
and rη∗ (x, y) = xy.
q For 0 ≤ x ≤ y ≤ 1/ 2, Cauchy–Schwarz on (3) gives xy ≤ rη (x, y) ≤
p
1
1
1
1
∗
gη∗ (x)gη∗ (y) ≤
2 · 2 = 2 ; since H is increasing on [0, 2 ], H(rη (x, y)) ≥ H(xy) holds
everywhere on 0 ≤ x ≤ y ≤ 1.
(iii) Concavity product bound H(xy) ≥ yH(x) + xy ln(1/y): The function g(u) := −(1 − u) ln(1 − u)
1
is concave on [0, 1] (g ′′ (u) = − 1−u
< 0) with g(0) = 0, so g(xy) ≥ yg(x). Adding −xy ln(xy) =
y(−x ln x) + xy ln(1/y) yields H(xy) ≥ yH(x) + xy ln(1/y) ≥ yH(x) for all x, y ∈ (0, 1].
Now partition {(x, y) ∈ [0, 1]2 : x ≤ y} exhaustively into five pieces:
 Piece 1 (0 ≤ x ≤ y ≤ 21 ): Here η ∗ (x) = η ∗ (y) = 1, so rη∗ (x, y) = x. By concavity of H with
H(0) = 0, H(x)/x ≥ H(y)/y gives yH(x) ≥ xH(y). Since 2y ≤ 1 < 2m⋆1 , Lean thm37 gives
2m⋆1 H(x) ≥ 2yH(x) ≥ xH(y) + yH(x).
1
, 12 ≤ y ≤ 1): By (ii) and (iii), 2m⋆1 H(rη∗ (x, y)) − yH(x) − xH(y) ≥
 Piece 2 (0 ≤ x ≤ 500
 2m⋆1 −1 1

 2m⋆1 −1

2m⋆ −1
(2m⋆1 −1)yH(x)−xH(y) ≥ x
ln x −ln 2 ≥ x
ln 500−ln 2 > 0, since 21 ln 500 >
2
2
0.7273 > 0.6932 > ln 2 (certified in C17).
1
1
 Piece 3a (1 − 5000
≤ x ≤ y ≤ 1): Set x = 1 − a, y = 1 − b with 0 ≤ b ≤ a ≤ ε := 5000
. Since
1
rη∗ (x, y) = xy = 1−(a+b−ab) and a+b−ab ≥ (1−ε)(a+b), we have H(xy) ≥ (1−ε)(a+b) ln a+b
.
1
Using (1 − u) ln 1−u ≤ u and Jensen’s inequality on t 7→ −t ln t, (1 − a)H(b) + (1 − b)H(a) ≤
1
1
H(a) + H(b) ≤ (a + b)(ln a+b
+ 1 + ln 2). Since (2m⋆1 (1 − ε) − 1) ln 2ε
= (2m⋆1 (1 − ε) − 1) ln 2500 >
⋆
1.8294 > 1.6932 > 1 + ln 2 (certified in C17), 2m1 H(xy) ≥ (1 − a)H(b) + (1 − b)H(a) holds
identically on Piece 3a.
11


Table 3: Certified Non-Degeneracy Escape Phase Transition curve b
c(δ) over Kδ (P ) (Certificate C08),
climbing strictly from b
c(0) = 0.3828852599 to the critical kink δc = 0.810440229244 and plateauing
at c2-copy
max = 0.3830513565.
Non-Degeneracy δ

Regime

Optimal Probe x∗ (δ)

Exact Barrier b
c(δ)

0.00
0.05
0.10
0.20
0.40
0.60
0.80
δc = 0.81044023
0.90
1.00

Active C3 escape
Active C3 escape
Active C3 escape
Active C3 escape
Active C3 escape
Active C3 escape
Active C3 escape
Saturated 2-copy plateau
Saturated 2-copy plateau
Saturated 2-copy plateau

0.6909077387
0.6915758749
0.6922565118
0.6936566853
0.6966231178
0.6998329899
0.7033161258
0.7035060764
0.7035060764
0.7035060764

0.3828852599
0.3828940116
0.3829029331
0.3829213055
0.3829603200
0.3830026817
0.3830488338
0.3830513565
0.3830513565
0.3830513565

1
1
 Piece 3b ( 500
≤ x ≤ 1 − 5000
, 1 − 10−5 ≤ y ≤ 1): By (ii)–(iii) and concavity of H on
1
1
1
[ 500 , 1 − 5000 ], H(x) ≥ H( 5000 ) and H(y) ≤ H(10−5 ), so 2m⋆1 H(xy) − yH(x) − xH(y) ≥
1
(2m⋆1 − 1)(1 − 10−5 )H( 5000
) − H(10−5 ) > 0.000445 − 0.000126 > 0 (certified in C17).
1
1
 Piece 4 (Compact Interior Tint = {(x, y) : 500
≤ x ≤ 1 − 5000
, 12 ≤ y ≤ 1 − 10−5 , x ≤ y}):
12
Pure-stdlib zero-float integer-scaled (10 ) 2D branch-and-bound (Certificate C17) partitions
Tint into 6,614 exact-Q rectangles—5,449 certified
√ directly via the monotone enclosure (i) of
rη∗ (x, y) and 1,165 certified near the cusp y = 1/ 2 via the Mean-Value-Theorem centered form
of the smooth lower bound F (x, y) = H(xy) − xH(y)+yH(x)
≤ ∆η∗ (x, y; m⋆1 ) from (ii)—leaving 0
2m⋆
1

uncertified rectangles and certifying a strictly positive minimum lower bound (+4.0 × 10−11 > 0)
everywhere on Tint .
Integrating (21) against P ⊗2 for any P with EP [X] ≥ m⋆1 yields


EP [X]
EP ⊗2 H rη∗ (X, Y ) ≥
EP [H(X)] ≥ EP [H(X)],
m⋆1
c unconditionally in the product regime.
proving c⋆1 = 0.382962 > b
Remark 5.2 (Product-Regime Witness vs. Necessary Non-Degeneracy Condition). Theorem 5.1(b)
does not contradict Theorem 3.4: on pure C3 (P ) (δ = 0), Probe 1’s decoupled coupling ρ1 (t) forces
∗
∗
Π(η ) to contribute only O(t2 ) like every other conditionally i.i.d. protocol. Rather, Π(η ) proves
constructively that the corridor (b
c, c2-copy
max ) is genuinely populated in the zero-loss product regime
(δ = 1). Conversely, Theorem 5.1(a) provides a necessary upper barrier: no mixture over Kδ (P ) can
attain c⋆1 = 0.382962 unless δ ≳ 0.409 (where the upper bound b
c(δ) crosses 0.382962 in Figure 2(a)),
∗
1
and Π(η ) alone (with w0 = 0) fails Probe 1 whenever δ < 2m
⋆ ≈ 0.8103. Determining the sharp
1
achievable lower bound of mixtures over Kδ (P ) for intermediate δ ∈ (0, 1) remains open.

6

Theorem 4: Universal Rank-K Additive + PSD Corner-Identity
No-Go

In proving lower bounds over C3 (P ), Costa and Sadhu [4] lower-bounded H(r(x, y)) by additive
plus rank-1 positive-semidefinite (PSD) surrogates KLB (x, y) = c0 (x) + c0 (y) + ψ(x)ψ(y), since
12


Figure 2: (a) Exact Non-Degeneracy Escape Phase Transition b
c(δ) in Kδ (P ), exhibiting a sharp
2-copy
1
critical kink at δc = 2m
=
0.810440
where
b
c
(δ)
meets
c
=
0.38305136
and plateaus identically
max
2
for δ ∈ [δc , 1]. (b) Universal All-k-Copy Symmetric-Marginal Walls ck-copy
for k = 2, . . . , 10, showing
max
k = 2 is uniquely optimal and every k ≥ 3 drops well below the golden ratio 0.38197.

Eρ [ψ(X)ψ(Y )] ≥ (EP [ψ(X)])2 holds on C3 (P ) whenever ψ is monotone or admits an exchangeable
Jensen
PK lower bound. A natural idea to bypass the rank-1 bottleneck is to sum K ≥ 2 PSD features
k=1 ψk (x)ψk (y). We prove that every finite rank K ∈ N suffers the exact same algebraic collapse
on the boundary y = 1.
Theorem 6.1 (Universal Rank-K Additive + PSD Corner-Identity No-Go). Let K ∈ N be any
finite rank, and let KLB : [0, 1]2 → R be any symmetric additive plus rank-K PSD kernel
KLB (x, y) := c0 (x) + c0 (y) +

K
X

ψk (x)ψk (y).

k=1

Suppose KLB (x, y) ≤ H(r(x, y)) for all (x, y) ∈ [0, 1]2 for some zero-preserving, one-preserving
kernel r (so H(r(0, 0)) = H(r(1, 1)) = H(r(0, 1)) = H(r(x, 0)) = 0), and suppose KLB is tight at
the three boundary corners:
KLB (0, 0) = KLB (1, 1) = KLB (0, 1) = 0.
Then:
(1) ψk (0) = ψk (1) for every k ∈ {1, . . . , K};
(2) c0 (0) = c0 (1); and
(3) KLB (x, 1) = KLB (x, 0) ≤ 0 for every x ∈ [0, 1].
Proof. Direct algebraic expansion (formalized constructively over Z for arbitrary K : Nat in Lean

13


Figure 3: (a) State-dependent comonotonic profile η ∗ (x) and its optimal diagonal entropy
H2 (gη∗ (x)) = maxu∈[x2 ,x] H2 (u) exhibiting the exact 1-bit plateau on [ 12 , √12 ]. (b) Global 2D
product-regime slack ∆η∗ (x, y) = (H(rη∗ (x, y)) − xH(y)+yH(x)
)/ ln 2 ≥ 0, confirming unique interior
2m1
√
√
touchpoints at (0.686023, 1/ 2) and (1/ 2, 0.686023) with 1 − m1 = 0.38296216 > b
c.
thm13–thm14) yields the exact corner identity
K
K

 

X
X
KLB (0, 0) + KLB (1, 1) − 2 KLB (0, 1) = 2c0 (0) +
ψk (0)2 + 2c0 (1) +
ψk (1)2
k=1


− 2 c0 (0) + c0 (1) +

k=1
K
X


ψk (0)ψk (1)

k=1

=

K
X

2
ψk (0) − ψk (1) .

k=1

Since the left-hand side equals 0, every term in the sum of squares vanishes: ψk (0) = ψk (1) for
all k = 1, . . . , K. Substituting into KLB (0, 0) = KLB (1, 1) = 0 immediately forces c0 (0) = c0 (1).
Consequently, for every x ∈ [0, 1],
KLB (x, 1) = c0 (x) + c0 (1) +

= c0 (x) + c0 (0) +

K
X
k=1
K
X

ψk (x)ψk (1)
ψk (x)ψk (0) = KLB (x, 0) ≤ H(r(x, 0)) = 0.

k=1

Hence no finite-rank additive + PSD surrogate can ever capture any positive fraction of the boundary
entropy H(r(x, 1)) = H(x) > 0, forcing any such surrogate to rely exclusively on Π(0) along y = 1
(Certificate C10).

14


Table 4: Three-layer machine verification architecture for all results in this paper.
Layer

Artifact

Verified Scope

1. Lean 4.36.0

UnionClosedC3Barrier.lean
+ AuditAxioms.lean
verify zero float.py
+ certificates/C01--C17
tests/test adversarial.py

37 constructive theorems, -DwarningAsError=true,
0 sorryAx, 0 Classical.choice, 11 axiom-free
Pure stdlib Fraction + atanh + 2D B&B,
0 AST violations, 17 SHA-256 certs (6,614 2D boxes)
87/87 pytest checks (SHA-256, continuum C17,
k ≤ 20, Rank-K up to K = 50, Lean axiom audit)

2. Exact-Q
3. Adversarial

7

Formal Verification and Zero-Float Reproducibility

To ensure zero floating-point illusions and complete independent auditability, every algebraic
reduction, identity, and numerical constant in Theorems 3.4–6.1 has been verified through three
independent layers (Table 4):
 Constructive Lean 4.36.0 Formalization (UnionClosedC3Barrier.lean): Compiles cleanly
under Lean 4.36.0 with -DwarningAsError=true and passes AuditAxioms.lean with 0 sorryAx
and 0 Classical.choice across all 37 theorems: Probe 1 and Probe 2 master reductions
(thm01–thm07), arbitrary-rank-K corner-identity no-go (thm08–thm14), comonotonic protocol
∗
Π(η ) marginal preservation, admissibility, 4-region kernel expansion, and diagonal optimality (thm15–thm20), structural-recursion atanhSum rational certificates proving b
c < 0.382886,
2-copy
3-copy
cmax < 0.383052, cmax < 0.319720, the 0.017475 collapse over Costa–Sadhu’s ceiling, and
the complete 9-level hierarchy (thm21–thm30), derivative cancellation (thm31), critical kink
δc ∈ (0.810440, 0.810441) (thm32), exact escape monotonicity and universal cancellation (thm33–
thm34, thm36), exact η ∗ monotonicity (thm35), and Analytic Piece 1 lower-square dominance
(thm37).
 Pure-Stdlib AST-Audited Zero-Float Verifier (verify zero float.py): Implements
PN −1 z 2j+1
outward-rounded rational interval arithmetic for ln(r) via ln 1+z
j=0 2j+1 with proven
1−z = 2
2N +1

geometric tail (2N2z
in pure Python fractions.Fraction and integer fixed-point (1012 )
+1)(1−z 2 )
2D branch-and-bound (self-audited via ast.parse in C16 with 0 float literals, 0 ast.Div operators, and 0 floating-point library imports), emitting 17 SHA-256 JSON certificates (C01--C17 +
MANIFEST.json), including C17’s 6,614-box continuum cover of Tint .
 Adversarial Test Suite (tests/test adversarial.py): Executes 87 independent checks
validating all 17 SHA-256 digests, continuum certificate C17, mixed-arity Probe 1/Probe 2
contractions up to k = 20, rank-K corner identities up to K = 50, and 37-theorem Lean axiom
cleanliness.

8

Structural Roadmap: Three Open Problems to Break 0.383051

Theorems 3.4 and 4.2 draw an exact line in the sand: optimizing two-copy or k-copy protocols
with symmetric marginals in the one-coordinate entropic framework can never exceed c2-copy
=
max
0.383051356587, and inside C3 (P ) cannot even exceed b
c = 0.382885259967. Breaking past 0.383051
toward 0.40 or Frankl’s conjectured 0.50 therefore requires breaking at least one of the structural
hypotheses of Theorems 3.4–4.2. We highlight three concrete directions:
Open Problem 8.1 (Asymmetric-Marginal Two-Copy Entropic Protocols (P1 =
̸ P2 )). In Theorem 4.2, Probe 2 exploits the identical-marginal hypothesis A, B ∼ µ, forcing the probability
15


of the active atom (x, x) to scale as (m/x)2 . If one instead couples two distinct distributions
µ1 ̸= µ2 supported on F (for example, size-biased or exponentially tilted variants of µ with different coordinate-mean profiles P1 ̸= P2 ) and compares H(A ∪ B) against a weighted combination
αH(A) + (1 − α)H(B), does the asymmetric two-copy wall strictly exceed c2-copy
max = 0.38305136?
Open Problem 8.2 (Irreducible Two-Coordinate Non-Tensorized Entropic Inequalities). Both
Theorem 3.4 and Theorem 4.2 operate after the coordinate-by-coordinate chain rule reduces the
family F ⊆ 2[n] to a one-dimensional distribution P on [0, 1]. For genuine two-coordinate joint
distributions on {0, 1}2 , union-closure imposes a coupled nonlinear constraint on the four joint
probabilities (p00 , p01 , p10 , p11 ) that cannot be factored into independent single-coordinate probes
P2 (x). Determining the exact two-coordinate symmetric-marginal wall—even for k = 2 independent
copies—remains wide open.
Open Problem 8.3 (Finite-Family Sequential Non-Degeneracy δ(|F|) and Achievable Bounds in
Kδ (P )). Theorem 5.1(a) proves that b
c(δ) is an exact upper impossibility barrier on Kδ (P ): escaping
b
c(0) = 0.38288526 requires positive non-degeneracy δ > 0 (e.g., δ ≳ 0.409 is necessary for any
∗
1
mixture to reach c⋆1 = 0.382962, while Π(η ) alone requires δ ≥ 2m
⋆ ≈ 0.8103 to survive Probe 1).
1
Two complementary questions remain open: (i) Can genuine finite union-closed combinatorial
structure enforce an effective non-degeneracy lower bound δ ≥ δ0 > 0 inside Kδ (P )? (ii) Given such
a δ0 > 0, what is the sharpest achievable lower bound clow (δ0 ) ∈ (b
c(0), b
c(δ0 )] proved by an explicit
∗)
(0)
(η
mixture of Π and Π
(or a tailored protocol) over all couplings in Kδ (P )?

References
[1] R. Alweiss, B. Huang, and M. Sellke, Improved lower bound for the union-closed sets conjecture,
arXiv:2211.11731 (2022).
[2] S. Cambie, Better bounds for the union-closed sets conjecture using the entropy approach,
arXiv:2212.12500 (2022).
[3] Z. Chase and S. Lovett, Approximate union closed conjecture, arXiv:2211.11689 (2022).
[4] S. Costa and A. Sadhu, Beyond Liu’s 0.382709 threshold for the union-closed sets conjecture,
arXiv:2610.02295 (2026); Zenodo DOI: 10.5281/zenodo.22727713.
[5] P. Frankl, On the union-closed sets conjecture, Problem posed in 1979; see H. Bruhn and
O. Schaudt, The journey of the union-closed sets conjecture, Graphs Combin. 31 (2015),
2043–2074.
[6] J. Gilmer, A constant lower bound for the union-closed sets conjecture, arXiv:2211.09055 (2022).
[7] J. Liu, Improving the lower bound for the union-closed sets conjecture via conditionally IID
coupling, arXiv:2306.08824 (2023); Proc. 58th Annual Conference on Information Sciences and
Systems (CISS), 2024.
[8] L. Pebody, Extension of a method of Gilmer, arXiv:2211.13139 (2022).
[9] W. Sawin, An improved lower bound for the union-closed set conjecture, arXiv:2211.11504
(2022).
[10] L. Yu, Dimension-free bounds for the union-closed sets conjecture, Entropy 25 (2023), 767;
arXiv:2212.00658.

16
