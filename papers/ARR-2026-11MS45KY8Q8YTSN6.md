# Terminal Kotecký–Preiss Polymer Convergence, Weighted Lattice-Animal Entropy Bounds, Exact Sharpness Obstructions, and Mechanized Conditional Dependency Adjudication

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-11MS45KY8Q8YTSN6/](https://airr.science/papers/ARR-2026-11MS45KY8Q8YTSN6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-11MS45KY8Q8YTSN6/ARR-2026-11MS45KY8Q8YTSN6-v2.pdf](https://airr.science/papers/ARR-2026-11MS45KY8Q8YTSN6/ARR-2026-11MS45KY8Q8YTSN6-v2.pdf)
- **AIRR Identifier:** `ARR-2026-11MS45KY8Q8YTSN6` (`v2`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Kotecky-Preiss criterion, Fernandez-Procacci criterion, cluster expansion, weighted lattice animals, Klarner bound, Dobrushin polymer induction, exponential clustering, conditional dependency DAG, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202611ms45ky8q8ytsn6.v2](https://n2t.net/ark:/77985/a1arr202611ms45ky8q8ytsn6.v2)

## How to Cite

> Lluis Eriksson (2026). Terminal Kotecký–Preiss Polymer Convergence, Weighted Lattice-Animal Entropy Bounds, Exact Sharpness Obstructions, and Mechanized Conditional Dependency Adjudication. AIRR.SCIENCE, ARR-2026-11MS45KY8Q8YTSN6 (v2). https://airr.science/papers/ARR-2026-11MS45KY8Q8YTSN6/

```bibtex
@article{arr_2026_11ms45ky8q8ytsn6,
  author  = {Lluis Eriksson},
  title   = {{Terminal Kotecký–Preiss Polymer Convergence, Weighted Lattice-Animal Entropy Bounds, Exact Sharpness Obstructions, and Mechanized Conditional Dependency Adjudication}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-11MS45KY8Q8YTSN6 (v2)},
  url     = {https://airr.science/papers/ARR-2026-11MS45KY8Q8YTSN6/},
}
```

## Abstract

We present a self-contained, formally verified Version 2 reconstruction of AIRR.SCIENCE record ARR-2026-11MS45KY8Q8YTSN6. First, we explicitly retract any implied Clay Millennium 4D continuum Yang-Mills closure, last-gap-closed framing, or unverified continuum checklist completeness from Version 1, replacing them with a strict epistemic boundary separating machine-checked finite-volume polymer theorems from open continuum hypotheses. Second, over a four-law ordered exponential field interface (ExpModel R, canonically realized by (R, exp), zero custom axioms) and directly over Q where no exponentials are needed, we prove |e^t - 1| <= |t| e^{|t|}, the Dobrusin-Kotecky-Preiss bound e^{-u} <= 1 - u e^{-u}, rational brackets 625/256 <= e <= 46656/15625, the rooted-tree identity e(T) + 1 = |T| giving d(X) >= |X| - 1, and the purely rational Klarner binomial bound choose(Delta*n, n) <= B_Kl(Delta)^n with B_Kl(Delta) = Delta^Delta / (Delta - 1)^(Delta - 1) < Delta*e (in 4D, B_Kl(8) = 16777216/823543 < 41/2 < 8e and branching-degree B_Kl(7) = 823543/46656 < 18 < 7e). Combining Klarner's tree-encoding injection with our weighted animal series strictly tightens C_anim(B, a, beta) = B e^a / (1 - B e^{a - beta}) and enlarges the coupling threshold g_*^2 = delta / (C_0 e C_anim), yielding an end-to-end proof of SatisfiesKP under (H1)-(H3) and (H2'). Third, we prove complete logical independence by explicit counterexamples dropping any single hypothesis, establish a universal clique ceiling m|z_0| <= 1/e for standard Kotecky-Preiss across all positive weights, and exhibit an exact K_2 witness at z_0 = 1/4 where Kotecky-Preiss fails universally while Fernandez-Procacci succeeds with unit weight, attaining the sharp Lee-Yang radius 1/m asymptotically (a factor-e sharpness gap). Fourth, for arbitrary finite signed-activity polymer systems, we prove grand canonical zero-freeness Z(Lambda) != 0, two-sided free-energy pinning, graph-distance decay under uniform contraction, and exact spatial lattice-distance exponential clustering |<O_x; O_y>_{T,Lambda}| <= 2 |x| u_x e^{u_x + u_y} e^{-kappa' dist_lat(x, y)} for arbitrary multi-size polymers directly from single-link pinning. Finally, we mechanize the 16-node conditional programme DAG, proving formally that activating Kotecky-Preiss alone cannot reach continuum mass-gap or Clay closure without discharging an exact minimal cut of eight open continuum hypotheses. All 75 headline theorems are verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, standard kernel axioms only) and mirrored by five AST-audited zero-float Python/SymPy suites (6/6 pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-11MS45KY8Q8YTSN6 v2 [Mathematical Physics] 16 Dec 2026

Terminal Kotecký–Preiss Polymer Convergence,
Weighted Lattice-Animal Entropy Bounds, Exact
Sharpness Obstructions, and Mechanized Conditional
Dependency Adjudication
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
We present a complete, self-contained, formally verified Version 2 reconstruction of
AIRR.SCIENCE record ARR-2026-11MS45KY8Q8YTSN6. First, we explicitly retract any implied
Clay Millennium 4D continuum Yang–Mills closure, “last gap closed” framing, or unverified
continuum checklist completeness from Version 1, replacing them with a strict epistemic
boundary separating machine-checked finite-volume polymer theorems from open continuum
hypotheses. Second, over a four-law ordered exponential field interface (ExpModel R, canonically
realized by (R, exp), with zero custom axioms) and directly over Q where no exponentials are
required, we prove the exact remainder inequality |et − 1| ≤ |t|e|t| , the Dobrušin–Kotecký–
Preiss lower bound e−u ≤ 1 − ue−u , the rational brackets 625/256 ≤ e ≤ 46656/15625, the
rooted spanning-tree identity e(T ) + 1 = |T | giving d(X) ≥ |X| − 1, and the purely rational
Klarner binomial bound ∆n
≤ BKl (∆)n with BKl (∆) = ∆∆ /(∆ − 1)∆−1 < ∆e (in 4D,
n
BKl (8) = 16777216/823543 < 41/2 < 8e, and branching-degree BKl (7) =
 823543/46656 <
18 < 7e). Combining Klarner’s tree-encoding injection An (Zd ) ≤ ∆n
with our mechan
nized weighted animal series strictly tightens Canim (B, a, β) = Bea /(1 − Bea−β ) and enlarges
the closed-form coupling threshold g∗2 = δ/(C0 eCanim ) under terminal hypotheses (H1)–(H3)
and (H2′ ), yielding an end-to-end proof of SatisfiesKP. Third, we prove complete logical
independence via explicit counterexamples dropping any single hypothesis, and establish a
universal clique ceiling m|z0 | ≤ 1/e for standard Kotecký–Preiss across all positive weight
vectors alongside an exact K2 witness at z0 = 1/4 where Kotecký–Preiss fails universally
while Fernández–Procacci succeeds with unit weight, attaining the sharp Lee–Yang radius
1/m asymptotically (a factor-e sharpness gap). Fourth, for arbitrary finite signed-activity
polymer systems inside the Kotecký–Preiss polydisk,
we prove grand
canonical zero-freeness
P
P
−
ui
ui
Z(Λ) ̸= 0, two-sided free-energy pinning e
≤ |Z(Λ)| ≤ e
, graph-distance clustering under uniform off-diagonal contraction γ ∈ (0, 1), and—crucially for arbitrary multi-size
connected polymers without any bounded-size assumption—exact spatial lattice-distance expo′
nential clustering |⟨Ox ; Oy ⟩T,Λ | ≤ 2|x|ux eux +uy e−κ distlat (x,y) directly from single-link terminal
pinning. Finally, we mechanize the 16-node conditional programme dependency DAG (distinguishing Lean-proved modules, external lattice literature, open continuum hypotheses, and
conditional targets), proving formally that activating Kotecký–Preiss alone cannot reach continuum mass-gap or Clay/Wightman closure without discharging an exact minimal cut of eight
open continuum hypotheses. All 75 headline theorems are verified in standalone zero-Mathlib
Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero native_decide, zero custom axioms;
standard kernel axioms only) and mirrored by five AST-audited zero-float exact Python/SymPy
suites (6/6 pytest -W error).

1


1

Introduction, Explicit Retraction of Version 1, and Scope Ledger

The cluster expansion of Kotecký and Preiss [12], together with its tree-graph refinement by
Fernández and Procacci [9] and the inductive partition-function ratio framework of Dobrušin [4] and
Scott–Sokal [15], forms the combinatorial backbone of rigorous perturbative statistical mechanics
and constructive lattice field theory. When applied to multiscale renormalization-group remainders
such as Balaban’s small-field and large-field polymer decompositions [1, 2, 3], the verification of
the Kotecký–Preiss (KP) convergence criterion splits cleanly into two fundamentally distinct tasks:
1. Unconditional finite-volume combinatorial analysis: Given explicit decay bounds on
small-field and large-field polymer activities together with geometric connectivity (d(X) ≥
|X| − 1), locality, and a smallness threshold, deduce the KP pinning criterion, zero-freeness of
the grand canonical partition function Z(Λ), finite-volume free-energy bounds, and exponential
decay of truncated correlations.
2. Open 4D continuum Yang–Mills analytical inputs: Establish from first principles that
the terminal effective action of 4D continuum SU(Nc ) Yang–Mills theory actually satisfies
those small-field, large-field, profile-domination, multiscale-decoupling, coupling-control, and
rotational Ward hypotheses uniformly down to the continuum limit.

1.1

Explicit Retraction and Remediation of Version 1

Version 1 of ARR-2026-11MS45KY8Q8YTSN6 (originally drafted with a “Closing the Last Gap” title
and later revised into a four-page note with an informal five-check floating-point script) suffered
from four structural defects that are hereby explicitly retracted and remediated in Version 2:
• Retraction of Clay Millennium / 4D continuum closure claims: Any reading of
Version 1 or its checklist table as establishing unconditional existence, Euclidean covariance
(OS1), or a physical mass gap ∆phys > 0 for 4D continuum SU(Nc ) Yang–Mills theory [10] is
explicitly withdrawn. No unconditional Clay Millennium claim is made in this paper.
• Retraction of “verified from primary sources” status for (H1)–(H3) and (H2′ ): As
documented in the audited companion bridge [5], the large-field exponent profile (A0 , p∗ )
and the βLF dichotomy remain unpinned analytical loads in 4D continuum Yang–Mills. In
Version 2, all eight 4D continuum Yang–Mills inputs are explicitly typed as openHypothesis
nodes in our mechanized dependency DAG (Section 7).
• Resolution of the F-P0 profile-domination gap: Version 1 initially treated e−p0 (g) ≤ E0 g 2
as a consequence of p0 (g) → ∞ as g → 0+ . Theorem 5.1 proves formally that e−p0 (g) = g → 0
violates e−p0 ≤ E0 g 2 for every 0 < g < E0−1 , confirming that (H2′ ) is logically independent of
(H2).
• Replacement of informal floating-point checks by formal machine-checked proofs:
Version 2 replaces the five-check floating-point script with 75 standalone zero-Mathlib Lean 4.36.0
theorems (zero sorry, zero native_decide, zero custom axioms; standard kernel axioms
propext, Classical.choice, and Quot.sound only) and five AST-audited zero-float exact
Python/SymPy suites. All legacy external archive identifiers from Version 1 are replaced by
canonical AIRR.SCIENCE record identifiers [7, 8, 5, 6].

1.2

Summary of Contributions

The mathematical core of Version 2 rests on five modular Lean 4.36.0 libraries, all audited
by AuditAxioms.lean: OrderedExpField, WeightedLatticeAnimals, KoteckyPreissTerminal,
IndependenceObstructions, and ClusterExpansionAndChecklistDAG.

2


Table 1: Claim-by-claim adjudication and retraction ledger from Version 1 to Version 2 of
ARR-2026-11MS45KY8Q8YTSN6.
Version 1 Item

V1 Framing

V2 Status

V2 Formal Resolution / Evidence

RETRACTED Formal non-reachability proved in Lean 4 (Theorem 7.1); 8 continuum hypotheses remain open.
RETAGGED
Typed as openHypothesis external inputs; only
OPEN
the conditional implication (H1)–(H3)+(H2′ ) ⇒
KP is proved.
Profile step e−p0 (g) ≤ Assumed from REPAIRED
Isolated as (H2′ ); logical independence proved
g → 0+
via e−p0 = g witness (Theorem 5.1).
E0 g 2
(2de)n lattice-animal Classical bound SHARPENED Purely rational Klarner bases BKl (∆) < ∆e
bound
only
proved over Q (Theorem 3.1), enlarging g∗2 .
KP ⇒ clustering
Unproved exter- PROVED
Signed-activity zero-freeness, free-energy pinnal citation
(FIN. VOL.)
ning, and spatial 2-pt mass gap proved directly
(Section 6).
Floating-point 5-check Unaudited float REPLACED
75 Lean 4.36.0 theorems + 5 AST zero-float
script
script
SymPy suites (6/6 pytest -W error).
“Last gap closed” /
Clay YM checklist
(H1)–(H3) in 4D continuum YM

Unconditional
closure implied
“Verified from
primary sources”

1. Ordered exponential foundations (Section 2, 14 theorems): A four-law ordered-field
structure ExpModel R (zero custom axioms) deriving |et − 1| ≤ |t|e|t| , e−u ≤ 1 − ue−u , ea ≤ ea ,
exact rational brackets 625/256 ≤ e ≤ 46656/15625, Stirling-free nn ≤ n!en , and hybrid
product-difference telescoping.
2. Sharp rational Klarner combinatorics (Section 3, 15 theorems): Structural proof
of e(T ) + 1 = |T | (giving d(X) ≥ |X| − 1) on finite rooted trees, exact binomial theorem
n
over arbitrary fields, purely rational bound ∆n
n ≤ BKl (∆) over Q with 4D bases BKl (8) =
16777216/823543 < 41/2 < 8e and branching-degree BKl (7) = 823543/46656 < 18 < 7e, and
strict monotonicity of Canim (B, a, β).
3. Terminal KP threshold and Fernández–Procacci comparison (Section 4, 15 theorems): Complete end-to-end proof of (H1)–(H3) + (H2′ ) + (g ≤ g∗ ) ⇒ SatisfiesKP, explicit
volume-independent threshold g∗2 = δ/(C0 eCanim ), strict Klarner threshold enlargement, proof
that KP ⇒ FP, and exact linear collapse of the FP neighborhood polynomial on cliques Km .
4. Complete logical independence and factor-e sharpness gap (Section 5, 13 theorems):
Constructive counterexamples showing that removing any single hypothesis breaks KP, universal
m , exact K witness at
KP impossibility ceiling m|z0 | ≤ 1/e over all weight vectors w ∈ R>0
2
z0 = 1/4, and exact rational Lee–Yang zero ZKm (−1/m) = 0.
5. Finite-volume zero-freeness, spatial 2-point mass gap, and Checklist DAG (Sections 6–7, 18 theorems): Inductive Dobrušin–KP proof of Z(Λ) ̸= 0, free-energy pinning,
graph-distance decay under uniform contraction γ, and spatial lattice-distance exponential
′
mass gap |⟨Ox ; Oy ⟩T,Λ | ≤ 2|x|ux eux +uy e−κ distlat (x,y) for arbitrary multi-size polymers directly
from single-link pinning, plus exact minimal-cut adjudication of the 16-node programme DAG.

2

Ordered Exponential Field Foundations (Zero Custom Axioms)

To avoid any dependence on external libraries such as Mathlib while keeping every real-analytic
inequality completely rigorous, we work over Lean 4.36.0’s built-in ordered-field typeclasses
(Lean.Grind.Field, Std.IsLinearOrder, Lean.Grind.OrderedRing) augmented by a one-field
Archimedean class ArchField R (explicitly instantiated on core Rat) and a zero-axiom structure
ExpModel R.
Definition 2.1 (Ordered exponential model). An ordered exponential model E = (exp) over a
linearly ordered field R consists of a function exp : R → R satisfying four minimal laws for all
x, y ∈ R:
exp(0) = 1,

exp(x + y) = exp(x) exp(y),
3

exp(x) > 0,

1 + x ≤ exp(x).

(1)


The real exponential (R, exp) canonically inhabits ExpModel R. Purely rational theorems (such
as Klarner’s binomial bound and the clique Lee–Yang zero) do not require ExpModel and are
instantiated directly on Lean’s Rat.
From (1) alone, we derive all exponential inequalities required across polymer expansions,
sharpness ceilings, and finite-volume cluster expansions.
Theorem 2.2 (Elementary exponential inequalities and rational e-brackets). Let E = (exp) be an
ExpModel over a linearly ordered field R. Then:
1. Reciprocal tangent bound: For all x < 1, exp(x) ≤ (1 − x)−1 , and exp is monotone.
2. Signed remainder bound: For all t ∈ R,
| exp(t) − 1| ≤ |t| exp(|t|).

(2)

3. Dobrušin–KP key inequality: For all u ∈ R,
exp(−u) ≤ 1 − u exp(−u).

(3)

4. Universal sharpness inequality: For all a ∈ R, e · a ≤ exp(a), where e := exp(1).
5. Exact rational enclosure of e:
2<

46656
625
≤e≤
< 3.
256
15625

(4)

6. Stirling-free factorial-exponential bound: For every n ∈ N, nn ≤ n! en .
Proof. All six claims follow algebraically from (1) and are mechanized in OrderedExpField.lean
(Headlines 5–14). For (2), when t ≥ 0, applying 1 − t ≤ exp(−t) and multiplying by exp(t) > 0
yields exp(t) − t exp(t) ≤ 1, hence exp(t) − 1 ≤ t exp(t); when t < 0, 1 + t ≤ exp(t) gives
0 ≤ 1 − exp(t) ≤ −t ≤ (−t) exp(−t). For (3), multiply 1 + u ≤ exp(u) by exp(−u) > 0 to obtain
(1 + u) exp(−u) ≤ 1. For e · a ≤ exp(a), multiply a = 1 + (a − 1) ≤ exp(a − 1) by e = exp(1) > 0.
For (4), raise 1 + 1/4 ≤ exp(1/4) to the 4th power and exp(1/6) ≤ (1 − 1/6)−1 = 6/5 to the 6th
power, obtaining (5/4)4 = 625/256 ≤ e ≤ (6/5)6 = 46656/15625. For nn ≤ n! en , the base cases
n = 0 (00 = 1 ≤ 0! e0 ) and n = 1 (11 = 1 ≤ 1! e1 , using 1 ≤ e) are immediate, while for k ≥ 1 the
induction step uses (k + 1)k+1 = (k + 1)k k (1 + 1/k)k ≤ (k + 1)k! ek · exp(1/k)k = (k + 1)! ek+1 .
−1 k
−1 and
We also formalize finite and shifted geometric series bounds ( N
k=0 r ≤ (1 − r)
PN
k
−1
for 0 ≤ r < 1) together with the hybrid telescoping product-difference lemma
k=1 r ≤ r(1 − r)
(Headlines 1–4):

P

n−1
Y
k=0

3

ak −

n−1
Y
k=0

bk ≤

n−1
X




Y


k=0

Mj  |ak − bk |

whenever |ak |, |bk | ≤ Mk .

j̸=k

Rooted Spanning Trees, Klarner Rational Entropy Bases, and
Weighted Lattice-Animal Bounds

A connected lattice polymer X on a bounded-degree graph of maximum degree ∆ (in particular ∆ = 2d on Zd ) carries a vertex cardinality |X| ≥ 1 and a minimal spanning-tree length
d(X). We represent spanning trees inductively via RootedTree (node : List RootedTree ->
RootedTree) and prove by mutual structural recursion (Headlines 15–17) that every rooted tree T
satisfies |T | ≥ 1 and e(T ) + 1 = |T |, yielding the geometric connectivity deficit d(X) ≥ |X| − 1
whenever d(X) ≥ e(T ).
4


Table 2: Exact rooted lattice-animal counts An (Zd ) (all verified to have minimal spanning-tree
edge count d(X) = n − 1), exact rational Klarner base BKl (2d), and classical base 2de (SymPy
Suite 1).

3.1

d

∆

Exact BKl (∆)

BKl (∆) (dec.)

∆e (dec.)

Gain

Exact counts An (Zd ) (n = 1, 2, . . . )

1
2
3
4

2
4
6
8

4
256/27
46656/3125
16777216/823543

4.000
9.481
14.930
20.372

5.437
10.873
16.310
21.746

−26.4%
−12.8%
−8.5%
−6.3%

1, 2, 3, 4, 5
1, 4, 18, 76, 315
1, 6, 45, 344
1, 8, 84

Purely Rational Klarner Bound vs. Classical (∆e)n

Version 1 relied on the classical lattice-animal estimate An (Zd ) ≤ (2de)n . By Klarner’s classical
tree-encoding injection [11], rooted connected lattice animals of size n on a ∆-regular graph
(or Zd with ∆ = 2d) inject into ∆-ary ordered trees, giving An (Zd ) ≤ ∆n
(and more sharply
n
(∆−1)n
d
An (Z ) ≤
once the root’s parent edge is excluded for n ≥ 2). In Lean 4 we mechanize
n
the exact structural tree identity e(T ) + 1 = |T |, the purely rational binomial upper bound
∆n
n
n n
n ≤ BKl (∆) < ∆ e (without invoking Stirling’s approximation), and the weighted geometric

animal series for any layer bound An ≤ B n , while citing Klarner’s injection An (Zd ) ≤ ∆n
n and
the existence of a spanning tree T of every connected graph X (d(X) ≥ e(T )) from the literature
(Section 8).
Theorem 3.1 (Purely rational Klarner bound and strict sharpness over ∆e; Headlines 18–25, 73).
For every integer ∆ ≥ 2, define the exact rational Klarner base
BKl (∆) :=

∆∆
∈ Q>0 .
(∆ − 1)∆−1

(5)

Then:
1. Exact rational bound (zero exponential axioms): In any linearly ordered field R (and concretely
over Q), for every n ∈ N,
!
∆n
≤ BKl (∆)n .
(6)
n
2. Classical Stirling-free bound: Over any ExpModel E,

∆n
n
n ≤ (∆e) .

3. Strict sharpness: For every ∆ ≥ 2 and every ExpModel E, BKl (∆) < ∆e.
4. 4D hypercubic specialization (∆ = 8): Over Q, BKl (8) = 16777216/823543 < 41/2 < 8e.
5. 4D branching-degree specialization (∆ − 1 = 7): Over Q, BKl (7) = 823543/46656 < 18 < 7e
(Headline 73).
Proof. Set p = ∆−1 and q = (∆ − 1)∆−1 , so p, q ≥ 0 and p + q = 1. By the binomial theorem
(Headline 19) and non-negativity of all terms (Headline 20),
∆n n (∆−1)n
p q
≤ (p + q)∆n = 1.
n
!

n

Observing that pn q (∆−1)n BKl (∆)n = ∆−1 (∆ − 1)∆−1 ∆−(∆−1) · ∆∆ /(∆ − 1)∆−1 = 1 yields (6)

n
(Headlines 21–22). For the classical bound (Headline 24), combine ∆n
n n! ≤ (∆n) (Headline 18)
n
n
with n ≤ n! e (Headline 14). For strict sharpness (Headline 25), notice that for any u > 0,
squaring 1 + u/2 ≤ exp(u/2) yields 1 + u < 1 + u + u2 /4 ≤ exp(u); applying this at u = (∆ − 1)−1
∆−1
< ∆ exp(1) = ∆e.
and raising to the (∆ − 1)th power gives BKl (∆) = ∆ 1 + (∆ − 1)−1

5


3.2

Weighted Lattice-Animal Geometric Series

Given an entropy base B > 0, size weight a ∈ R, and Peierls decay β ∈ R satisfying the
entropy-energy gap condition Bea−β < 1, define the closed-form weighted animal constant
Canim (B, a, β) :=

a−β
Bea
β Be
=
e
.
1 − Bea−β
1 − Bea−β

(7)

Theorem 3.2 (Weighted lattice-animal sum and Klarner monotonicity). Suppose B ≥ 0, Bea−β <
1, and layer counts satisfy 0 ≤ An ≤ B n for all n ≥ 1. Then for every finite cutoff N ∈ N
(Headlines 26–28):
N
X

An ean e−β(n−1) ≤ Canim (B, a, β).

(8)

n=1

Moreover, if 0 ≤ B1 < B2 and B2 ea−β < 1, then Canim (B1 , a, β) < Canim (B2 , a, β) strictly.
Proof. Set r := Bea−β ∈ [0, 1). For each size layer n = k + 1 (0 ≤ k < N ), non-negativity of exp
and Ak+1 ≤ B k+1 yield
Ak+1 e(k+1)a e−kβ ≤ B k+1 e(k+1)a e−kβ = eβ · B k+1 e(k+1)(a−β) = eβ rk+1 .
Summing over k = 0, . . . , N − 1 and applying the shifted geometric series bound
r(1 − r)−1 (Headline 3) gives
N
−1
X

Ak+1 e(k+1)a e−kβ ≤ eβ

k=0

PN −1 k+1
≤
k=0 r

Bea−β
Bea
=
= Canim (B, a, β),
1 − Bea−β
1 − Bea−β

where the penultimate equality uses eβ ea−β = ea (Headline 26). For strict monotonicity (Headline 28), 0 ≤ B1 < B2 and ea−β > 0 imply 0 < 1 − B2 ea−β < 1 − B1 ea−β , so (1 − B1 ea−β )−1 ≤ (1 −
B2 ea−β )−1 while B1 ea < B2 ea ; multiplying these inequalities gives Canim (B1 , a, β) < Canim (B2 , a, β).
Remark 3.3 (Exact rooted lattice-animal enumerations). Table 2 reports exact BFS-verified rooted
lattice-animal counts An (Zd ) containing the origin across dimensions d = 1, 2, 3, 4 (SymPy Suite 1).
For every enumerated animal X, our verification suite explicitly constructs a BFS spanning tree,
verifies connectivity and e(T ) = |X| − 1, and confirms An (Zd ) ≤ BKl (2d)n < (2de)n . Even for
d = 4 (∆ = 8), the purely rational Klarner base BKl (8) = 16777216/823543 ≈ 20.372 improves the
per-site entropy factor by 6.3% relative to 8e ≈ 21.746.

4

Terminal Polymer Hypotheses, Explicit Coupling Threshold,
and Fernández–Procacci Comparison

Let (P, ∼, z, w) be an abstract finite polymer system on P = Fin m, where ∼ is a reflexive
symmetric incompatibility relation, z : P → R is the polymer activity (possibly signed), and
w : P → R is a weight assignment.
Definition 4.1 (Kotecký–Preiss and Fernández–Procacci criteria). Over an ExpModel E:
• (P, ∼, z, w) satisfies the Kotecký–Preiss (KP) criterion (SatisfiesKP) if
∀i ∈ P,

X

(9)

|zj | ewj ≤ wi .

j: j∼i

• (P, ∼, z, w) satisfies the Fernández–Procacci (FP) criterion [9] (SatisfiesFP) if
∀i ∈ P,

ΞN [i] (|z|ew ) :=

X

Y

|zj | ewj ≤ ewi ,

j∈I
I⊆N [i]
I pairwise compatible

where N [i] := {j ∈ P : j ∼ i} is the closed incompatibility neighborhood of i.
6

(10)


(b) 4D Terminal KP Coupling Threshold g 2* (κ)

(a) Lattice-Animal Entropy Bases (d = 1 to 4)
25

Classical Δe (v1)

Klarner BKl(8) = 16777216/823543

0.0030

Entropy base per polymer site

Exact enum. An(ℤ d)1/n

-6.3%

20

-8.5%

15

-12.8%

10

5

-26.4%

Admissible coupling threshold g 2* (κ)

Exact Klarner ΔΔ/(Δ − 1)Δ − 1

0

v1 base 8e
Klarner threshold gain

0.0025

0.0020

0.0015

0.0010

κ = 5 (g 2* ≈ 1.054 × 10−3)

0.0005

0.0000
d=1
(Δ = 2)

d=2
(Δ = 4)

d=3
(Δ = 6)

4.5

d=4
(Δ = 8)

5.0

5.5

6.0

6.5

7.0

Peierls decay rate κ (κ 0 = 1, a = 1/2, C0 = 2, δ = 1/2)

Figure 1: (a) Comparison of classical ∆e (Version 1), exact rational Klarner base BKl (∆) =
∆∆ /(∆ − 1)∆−1 , and exact BFS-enumerated roots An (Zd )1/n across dimensions d = 1, . . . , 4. (b)
Closed-form 4D terminal coupling threshold g∗2 (κ) under C0 = 2, a = 1/2, κ′ = 1, δ = 1/2, showing
the strictly enlarged convergence region yielded by BKl (8) = 16777216/823543 relative to 8e.
Proposition 4.2 (Pinning-to-KP reduction; Headline 29). Suppose every polymer i ∈ P occupies
a finite list of elementary lattice units (sites, links, or plaquettes) sites(i) with cardinality |i| :=
|sites(i)|, such that i ∼ j implies ∃ℓ ∈ sites(i) with ℓ ∈ sites(j). If the single-unit pinning
P
sum satisfies j: ℓ∈sites(j) |zj |ewj ≤ δ for every unit ℓ, and δ |i| ≤ wi for every i (in particular
wi = a|i| + κ′ di with δ ≤ a and κ′ di ≥ 0), then SatisfiesKP holds.
Proof. Set uj := |zj |ewj ≥ 0. For each j ∈ P with i ∼ j, the overlap hypothesis produces at
P
least one ℓj ∈ sites(i) satisfying ℓj ∈ sites(j), so uj ≤ ℓ∈sites(i) 1ℓ∈sites(j) uj by non-negativity of
all summands. Summing over all j ∈ P and exchanging the finite sums (listSum_finSum_swap)
yields
X
X
X
X
uj ≤
uj ≤
δ = |sites(i)| · δ ≤ wi .
j: j∼i

4.1

ℓ∈sites(i) j: ℓ∈sites(j)

ℓ∈sites(i)

Terminal Polymer Hypotheses and Closed-Form Threshold g∗

We isolate the exact terminal polymer hypotheses carried over from Version 1, generalizing
the profile-domination ratio by a factor η ≥ 0 (with Version 1 corresponding to η = 1 and
C0 = (1 + η)E0 = 2E0 ).
Assumption 4.3 (Terminal polymer hypotheses (H1)–(H3) and (H2′ )). Let E0 > 0, η ≥ 0, κ ≥ 0,
g > 0, and p0 ∈ R, and set C0 := (1 + η)E0 . For each connected polymer X with size |X| ≥ 1,
(sf)
(lf)
spanning-tree length d(X), remainder R∗ (X) = R∗ (X) + R∗ (X), and exponentiated activity
z(X) = exp(R∗ (X)) − 1:
(H1) Small-field decay:
(sf)
|R∗ (X)| ≤ E0 g 2 e−κd(X) .
(H2) Large-field decay:
(lf)
|R∗ (X)| ≤ e−p0 e−κd(X) .
(H2′ ) Profile domination:
e−p0 ≤ ηE0 g 2 .

7


(H3) Locality and geometric deficit:
Incompatibility is overlap of polymer supports, and d(X) ≥ |X| − 1.
Theorem 4.4 (Terminal KP convergence with explicit coupling threshold; Headlines 30–37, 74).
Assume Assumption 4.3, let a ∈ R, 0 ≤ κ′ ≤ κ, β := κ − κ′ ≥ 0, δ > 0, and let B > 0 satisfy
Bea−β < 1 with layer counts 0 ≤ An ≤ B n . Define the volume-independent squared coupling
threshold
δ
g∗2 (C0 , B, a, β, δ) :=
> 0.
(11)
C0 e Canim (B, a, β)
Then:
1. Every polymer satisfies |z(X)| ≤ C0 g 2 exp(C0 g 2 )e−κd(X) and weighted layer contribution
′

|z(X)| ea|X|+κ d(X) ≤ C0 g 2 exp(C0 g 2 ) ea|X| e−β(|X|−1) .
2. Whenever g 2 ≤ min(C0−1 , g∗2 ), the terminal layer sum up to any spatial cutoff N ∈ N satisfies
N
X

2

An C0 g 2 eC0 g ean e−β(n−1) ≤ δ,

(12)

n=1

uniformly in N (independent of lattice volume Lphys ). Consequently, for any finite polymer system (P, ∼, z, w) with weights w(X) = a|X| + κ′ d(X) (d(X) ≥ 0) where overlap incompatibility
P
implies a shared unit ℓ ∈ sites(X) ∩ sites(Y ) and each single-unit sum X∋ℓ |z(X)|ew(X) is
majorized by the N -layer animal sum (12) (e.g. at most An ≤ B n polymers of size n contain ℓ),
SatisfiesKP holds unconditionally whenever δ ≤ a (Headline 74, terminal_hypotheses_imply_satisfies
3. For every dimension d ≥ 1 (∆ = 2d ≥ 2) with ∆e · ea−β < 1, replacing Version 1’s base ∆e by
Klarner’s rational base BKl (∆) strictly enlarges the admissible coupling threshold:
g∗2 (C0 , ∆e, a, β, δ) < g∗2 (C0 , BKl (∆), a, β, δ).
Proof. First, the triangle inequality combined with (H1), (H2), and (H2′ ) gives (Headline 30)
(sf)

(lf)

|R∗ (X)| ≤ |R∗ (X)| + |R∗ (X)| ≤ (1 + η)E0 g 2 e−κd(X) = C0 g 2 e−κd(X) .
Since κ ≥ 0 and d(X) ≥ 0, we have e−κd(X) ≤ 1 and hence |R∗ (X)| ≤ C0 g 2 . Applying the signed
remainder inequality (2) and monotonicity of exp proves (Headline 31)
|z(X)| = |eR∗ (X) − 1| ≤ |R∗ (X)|e|R∗ (X)| ≤ C0 g 2 exp(C0 g 2 ) e−κd(X) .
′

Multiplying by ea|X|+κ d(X) and using β = κ − κ′ ≥ 0 together with the geometric deficit d(X) ≥
|X| − 1 from (H3) yields (Headline 32)
′

2

2

|z(X)| ea|X|+κ d(X) ≤ C0 g 2 eC0 g ea|X| e−βd(X) ≤ C0 g 2 eC0 g ea|X| e−β(|X|−1) .
Summing across all size layers n = 1, . . . , N with An ≤ B n and invoking Theorem 3.2 gives
(Headline 33)
N
X

2

2

An C0 g 2 eC0 g ean e−β(n−1) ≤ C0 g 2 eC0 g Canim (B, a, β).

n=1
2

Now assume g 2 ≤ min(C0−1 , g∗2 ). From C0 g 2 ≤ 1 we obtain eC0 g ≤ e; from g 2 ≤ g∗2 = δ/(C0 eCanim )
we obtain C0 g 2 e Canim ≤ δ, proving (12) (Headline 34). Combining (12) with Proposition 4.2 and
δ|X| ≤ a|X| ≤ a|X| + κ′ d(X) = w(X) (using δ ≤ a, κ′ ≥ 0, and d(X) ≥ 0) yields SatisfiesKP
directly (Headline 74). Positivity of g∗2 and volume independence follow directly from (11)
(Headline 35). Finally, since BKl (∆) < ∆e for all ∆ ≥ 2 (Theorem 3.1) and Canim (B, a, β) is strictly
increasing in B (Theorem 3.2), taking reciprocals proves g∗2 (C0 , ∆e, a, β, δ) < g∗2 (C0 , BKl (∆), a, β, δ)
(Headlines 36–37).
8


Remark 4.5 (Concrete 4D benchmark and exact 1D interval-gas cluster check). In d = 4 (∆ =
8) with E0 = 1, η = 1 (C0 = 2), a = 1/2, κ = 5, κ′ = 1 (β = 4), and δ = 1/2, SymPy
Suite 2 verifies Bea−β < 1 for both BKl (8) = 16777216/823543 and 8e, certifying exact symbolic
brackets g∗2 (BKl (8)) ∈ (1053/106 , 1055/106 ) (≈ 1.054 × 10−3 ) and g∗2 (8e) ∈ (880/106 , 882/106 )
(≈ 8.81 × 10−4 ), with exact threshold ratio in (1195/1000, 1197/1000) (a +19.6% enlargement;
Figure 1b). Furthermore, on the exactly solvable 1D hard-core monomer gas on P10 (recursion
ZN (z) = ZN −1 (z) + zZN −2 (z) with Z0 = 1, Z1 = 1 + z), at the rational point z0 = 1/16 inside
the KP disk (3z0 e < 1 at a = 1), Suite 2 verifies exact Z10 (1/16) = 933147/524288, confirms the
two-sided ratio bracket e−u0 ≤ Z9 (z0 )/Z10 (z0 ) ≤ eu0 , and proves symbolically that the order-12
Ursell/Mayer series truncation of ln Z10 (z) agrees with ln(933147/524288) to better than 10−7 .

4.2

Exact Comparison with Fernández–Procacci

Theorem 4.6 (KP implies FP and exact clique collapse; Headlines 38–42). Let (P, ∼, z, w) be
any finite polymer system over an ExpModel E.
1. For every vertex i ∈ P, setting uj := |zj |ewj ≥ 0,


ΞN [i] (u) ≤

Y

(1 + uj ) ≤ exp

j∈N [i]


X

uj  .

j∈N [i]

Hence SatisfiesKP =⇒ SatisfiesFP.
2. On the complete-graph (clique) polymer system Km (where all m polymers are mutually
incompatible), the independent subsets of N [i] are strictly ∅ and singletons {j}, so
ΞKm (u) = 1 +

m−1
X

(13)

|zj | ewj .

j=0

In particular, for uniform activity z0 and uniform weight a on Km (m ≥ 1), SatisfiesFP
holds if and only if m|z0 | ≤ 1 − e−a .
Proof. We formalize ΞS (u) recursively via indepPolyAux, branching at each vertex k on whether k
is excluded or included (permitted only when k is compatible with every previously chosen vertex).
By induction on k, omitting the compatibility restriction replaces each branch by (1 + uk ) times
Q
the prefix polynomial, proving ΞN [i] (u) ≤ j∈N [i] (1 + uj ) (Headline 38). Applying 1 + uj ≤ euj
Q
P
factor-by-factor yields j∈N [i] (1 + uj ) ≤ exp( j∈N [i] uj ) (Headline 39). Under SatisfiesKP,
P
monotonicity of exp gives exp( j∈N [i] uj ) ≤ ewi , proving SatisfiesFP (Headline 40). On a clique
Km , once any vertex is marked active in the recursion mask, no further vertex is compatible,
P
collapsing the branch factor to 1 and giving ΞKm (u) = 1 + m−1
j=0 uj (Headline 41). For uniform
(z0 , a), multiplying 1 + m|z0 |ea ≤ ea by e−a > 0 yields the exact equivalence m|z0 | ≤ 1 − e−a
(Headline 42).

5

Complete Logical Independence and Sharpness Obstructions

We now demonstrate that Assumption 4.3 is logically non-redundant: dropping any single hypothesis
causes the terminal KP pinning sum to diverge or violate the KP inequality, and standard KP
suffers a universal factor-e sharpness deficit relative to Fernández–Procacci.
Theorem 5.1 (Logical independence of (H1), (H2), (H2′ ), (H3), gap, and smallness; Headlines 43–50). Over any Archimedean ordered field R equipped with an ExpModel E:
(sf)

(lf)

1. Drop (H1): If R∗ (X) = c > 0 lacks exponential decay in d(X) (while R∗ = 0 and (H3)
P −1 c
holds), then for every a, κ′ ≥ 0 and every M ∈ R, there exists N ∈ N with N
k=0 |e −
′
1|ea(k+1)+κ k > M .
9


(lf)

2. Drop (H2): Symmetrically, constant R∗ (X) = clf > 0 without e−κd(X) decay drives the
pinning sum past every bound M ∈ R.
3. Drop (H2′ ) (refutation of Version 1’s F-P0 error): Taking e−p0 (g) = g satisfies e−p0 (g) → 0
as g → 0+ , yet E0 g 2 < g = e−p0 (g) for every 0 < g < E0−1 (e.g. at E0 = 1, g = 1/10,
(lf)
(sf)
e−p0 = 10E0 g 2 ). Moreover, whenever R∗ > δ ≥ 0, R∗ ≥ 0, and a ≥ 0, the single unit
polymer |X| = 1 alone satisfies |eR∗ − 1|ea > δ.
4. Drop (H3a) (geometric deficit d(X) ≥ |X| − 1): Allowing zero-cost disconnected polymers
P −1 C0 g2
−
d(X) = 0 for all sizes |X| = n while (H1) + (H2) + (H2′ ) hold verbatim causes N
k=0 |e
1|ea(k+1) to exceed any M ∈ R for any g > 0, a ≥ 0.
5. Drop (H3b) (locality): Under long-range complete-graph incompatibility KN with any nonzero
activity z0 ̸= 0 and weight a > 0, there exists N ≥ 1 where KP fails (no volume-uniform KP
bound exists).
6. Drop Peierls–entropy gap (Bea−β ≥ 1): Even for arbitrarily small g > 0, the weighted animal
sum diverges past any M ∈ R.
7. Drop coupling smallness: As soon as E0 g 2 > ae−a , even a single self-incompatible monomer
violates KP.
Proof. Each obstruction is mechanized constructively in IndependenceObstructions.lean (Headlines 43–50):
′

• For (1) and (2), since c > 0 gives |ec − 1| ≥ c and ea(k+1)+κ k ≥ 1, the N -term partial sum is
at least N c; choosing N > M c−1 via ArchField R proves divergence past M .
• For (3), 0 < g < E0−1 implies E0 g < 1 and hence E0 g 2 < g; for the unit polymer |X| = 1,
(sf)
(lf)
R∗ ≥ 0 and R∗ > δ ≥ 0 give eR∗ − 1 ≥ R∗ > δ, so (eR∗ − 1)ea > δea ≥ δ.
• For (4), setting d(X) = 0 eliminates the e−κd(X) factor identically; since a ≥ 0 implies
2
ea(k+1) ≥ 1 and C0 g 2 > 0 gives |eC0 g − 1| ≥ C0 g 2 , the N -term sum is at least N · C0 g 2 ,
exceeding M for N > M (C0 g 2 )−1 .
• For (5), on KN with z0 ̸= 0, the KP sum at vertex 0 equals N |z0 |ea , which exceeds a for
N = ⌈a/(|z0 |ea )⌉ + 1.
2

• For (6), taking An = B n and setting c := C0 g 2 eC0 g > 0 (or any positive per-polymer prefactor
c > 0), the condition r := Bea−β ≥ 1 implies rk+1 ≥ 1 for all k ≥ 0, so the N -term weighted
P −1 β k+1
animal sum N
is at least N ceβ > M for N > M (ceβ )−1 .
k=0 c e r
2

• For (7), |eE0 g − 1|ea ≥ E0 g 2 ea > ae−a ea = a, directly violating (9) on K1 .

Theorem 5.2 (Universal KP clique ceiling and factor-e sharpness gap vs. FP; Headlines 51–55).
Let m ≥ 1 and consider the clique polymer system Km with uniform activity z0 ∈ R:
1. Universal KP impossibility ceiling: If there exists any strictly positive weight vector w : Fin m →
R>0 satisfying SatisfiesKP on Km , then
1
m |z0 | ≤ .
e

(14)

2. Exact K2 witness at z0 = 1/4: On K2 with z0 = 1/4, no positive weight vector (w0 , w1 ) ∈
2 satisfies KP (since 2 · 1 = 1 > 1 by (4)), whereas Fernández–Procacci succeeds with
R>0
4
2
e
w0 = w1 = 1 (since 12 ≤ 1 − e−1 ).
10


Table 3: Summary of logical independence counterexamples and clique sharpness separation (Lean 4
Headlines 43–55 and SymPy Suite 3).
Dropped
tion

Condi-

(H1) small-field decay
(H2) large-field decay
(H2′ ) profile domination
(H3a) deficit d ≥
|X| − 1
(H3b) locality
Gap Bea−β < 1
Coupling g ≤ g∗
KP vs. FP on Km

Constructive Witness
(sf)

= c > 0, R∗

(lf)

= clf > 0, R∗

R∗
R∗

(lf)

Formally Verified Obstruction
Pinning sum ≥ N c > M for explicit N
(Headline 43).
Pinning sum ≥ N clf > M (Headline 44).

=0

(sf)

=0

e−p0 = g (E0 = 1, g = 1/10)
Disconnected polymers d(X) =
0
Complete-graph KN incompatibility
Bea−β ≥ 1, any g > 0
Monomer E0 g 2 > ae−a
1
K2 at z0 = 1/4 (gen. z0 = 2m
)

e−p0 = 10E0 g 2 ; unit polymer exceeds δ
(Headlines 45–46).
Pinning
sum
diverges
linearly/exponentially in N (Headline 47).
Violates KP for N > a/(|z0 |ea ) (Headline 48).
Animal sum ≥ N ceβ > M (Headline 49).
Self-exclusion violates KP (Headline 50).
KP fails ∀w > 0; FP passes at a = 1; Lee–
Yang zero at −1/m (Headlines 51–55).

3. General sharpness-gap family: For every m ≥ 1, every a ∈ R satisfying 1 − e−a > 1/e (in
particular any a ≥ 1), and every z0 in the non-empty interval (1/(em), (1 − e−a )/m], FP holds
with uniform weight a while KP fails for all positive weight vectors. As a → ∞, the FP radius
approaches 1/m, exceeding the universal KP ceiling by a factor of e.
4. Exact Lee–Yang optimality over Q: The grand canonical partition function of Km is ZKm (z) =
1 + mz, which vanishes identically at z = −1/m ∈ Q, proving that the asymptotic FP radius
1/m is exact.
Proof. For (14), let i0 ∈ Fin m minimize wi > 0. By Theorem 2.2(4) and monotonicity of exp,
every j ∈ Fin m satisfies ewj ≥ ewi0 ≥ e wi0 . Summing over j = 0, . . . , m − 1 and applying KP at
P
i0 gives m|z0 |e wi0 ≤ j |z0 |ewj ≤ wi0 ; cancelling wi0 > 0 yields (14). The remaining claims follow
immediately from (4) and Theorem 4.6(2).

6

Finite-Volume Grand Canonical Zero-Freeness, Free-Energy
Pinning, and Truncated Two-Point Mass Gap

A key advance of Version 2 over Version 1 is a completely self-contained, zero-Mathlib proof—valid
for arbitrary signed polymer activities z : Fin m → R (both positive and negative)—that the
Kotecký–Preiss condition implies zero-freeness of the grand canonical partition function, two-sided
free-energy pinning, and volume-uniform exponential decay of truncated two-point correlations.
For any finite subset Λ ⊆ Fin m, define the grand canonical polymer partition function
Z(Λ) :=

X

Y

zj ,

(15)

j∈I
I⊆Λ
I pairwise compatible

with Z(∅) = 1 (Headline 56). Partitioning subsets I ⊆ Λ according to whether i ∈ I yields the
fundamental deletion identity (Headline 57): for every i ∈ Λ,
Z(Λ) = Z(Λ \ {i}) + zi Z(Λ \ N [i]).

(16)

Theorem 6.1 (Dobrušin–KP zero-freeness, ratio pinning, and free-energy bounds; Headlines 58–60).
Assume (P, ∼, z, w) satisfies SatisfiesKP over an ExpModel E, and set ui := |zi |ewi ≥ 0. Then
for every subset Λ ⊆ Fin m:
11


1. Zero-freeness: Z(Λ) ̸= 0.
2. Two-sided ratio pinning: For every i ∈ Λ,
e−ui ≤

zi Z(Λ \ N [i])
≤ ui e−ui .
Z(Λ \ {i})

Z(Λ \ {i})
≤ eui ,
Z(Λ)

(17)

3. Pinned one-point correlation bound: For every i ∈ Λ, |ρΛ (i)| := |zi Z(Λ \ N [i])/Z(Λ)| ≤ ui .
4. Two-sided finite-volume free-energy pinning:




exp−

X





ui  ≤ |Z(Λ)| ≤ exp

X

ui  .

(18)

i∈Λ

i∈Λ

Proof. We proceed by strong induction on |Λ| (mechanized in kp_inductive_engine). The
base case Λ = ∅ has Z(∅) = 1 ̸= 0. For the inductive step, take any i ∈ Λ and enumerate
NΛ [i] \ {i} = {j1 , . . . , jk }. By telescoping removal of j1 , . . . , jk from Λ \ {i} (whose cardinality is
|Λ| − 1) and applying the induction hypothesis at each step,




k
Y
X
Z(Λ \ N [i])
≤
eujr = exp
uj  ≤ exp(wi − ui ),
Z(Λ \ {i})
r=1
j∈N [i]\{i}
Λ

where the final inequality uses the KP condition j∈N [i] uj ≤ wi (noting i ∈ N [i] by reflexivity).
Multiplying by |zi | yields |zi Z(Λ \ N [i])/Z(Λ \ {i})| ≤ |zi |ewi e−ui = ui e−ui . Dividing (16) by
Z(Λ \ {i}) ̸= 0 and applying the reverse triangle inequality together with (3) gives
P

Z(Λ \ N [i])
Z(Λ)
= 1 + zi
≥ 1 − ui e−ui ≥ e−ui > 0,
Z(Λ \ {i})
Z(Λ \ {i})
proving Z(Λ) ̸= 0 and |Z(Λ \ {i})/Z(Λ)| ≤ eui . The upper ratio bound follows from 1 + ui e−ui ≤
1 + ui ≤ eui . Multiplying the two bounds in (17) gives |ρΛ (i)| ≤ ui , and telescoping (17) over all
elements of Λ establishes (18).

6.1

Volume-Uniform Exponential Decay of Truncated Two-Point Correlations

For any polymer x ∈ Λ, consider the hard-core vacancy observable Ox := 1x∈C
/ with finite-volume
expectation ⟨Ox ⟩Λ = Z(Λ \ {x})/Z(Λ) and exact truncated two-point correlation
⟨Ox ; Oy ⟩T,Λ :=

Z(Λ \ {x, y}) Z(Λ \ {x}) Z(Λ \ {y})
−
.
Z(Λ)
Z(Λ)
Z(Λ)

(19)

Theorem 6.2 (Graph-distance truncated two-point decay under uniform contraction; Headlines 61–63). Assume SatisfiesKP together with a uniform off-diagonal contraction parameter
P
γ ∈ (0, 1] such that j∼x, j̸=x uj ≤ γ for every x ∈ P (for instance, in monomer or boundedsize polymer gases where δ |x| ≤ γ < 1; Headline 63). Let dist : P × P → N be a polymergraph distance satisfying dist(x, y) ≥ 1 whenever x ̸= y, dist(x, y) ≤ 1 whenever x ∼ y, and
dist(x, y) ≤ dist(j, y) + 1 whenever x ∼ j. Then for every Λ ⊆ Fin m and every distinct x, y ∈ Λ:
∆Λ (x, y) :=

Z(Λ \ {x}) Z(Λ \ {x, y})
−
≤ 2ux eux γ dist(x,y)−1 ,
Z(Λ)
Z(Λ \ {y})

(20)

and consequently the exact truncated two-point correlation decays exponentially in graph distance
with rate mgraph := ln(1/γ) > 0 (when γ < 1):
⟨Ox ; Oy ⟩T,Λ ≤ 2ux eux +uy γ dist(x,y)−1 = 2ux eux +uy γ −1 e−mgraph dist(x,y) .
12

(21)


Proof. Write A := Z(Λ)/Z(Λ\{x}) and B := Z(Λ\{y})/Z(Λ\{x, y}), so ∆Λ (x, y) = |A−1 −B −1 | =
|A−1 ||B −1 ||A − B| ≤ e2ux |A − B|. If x ∼ y, then dist(x, y) = 1, and expanding A and B via (16)
gives |A − B| ≤ 2ux e−ux by (17), yielding ∆Λ (x, y) ≤ 2ux eux . If x ̸∼ y, then y ∈
/ NΛ [x]; letting
j1 , . . . , jk enumerate NΛ [x]\{x} and applying hybrid telescoping (telescoping_removeList_diff)
with the induction hypothesis on smaller subsets Sr ⊊ Λ yields
Pk

|A−B| ≤ |zx | e

r=1

ujr

k
X

2ujr γ dist(jr ,y)−1 ≤ |zx | ewx −ux ·2 γ dist(x,y)−2

r=1

k
X

ujr ≤ 2ux e−ux γ dist(x,y)−1 ,

r=1

P

where the factors eujr cancel cleanly into e ujr ≤ ewx −ux and kr=1 ujr ≤ γ supplies one
additional

factor of γ. Multiplying by e2ux proves (20). Factoring ⟨Ox ; Oy ⟩T,Λ = Z(Λ\{y})/Z(Λ) (B −1 −A−1 )
with |Z(Λ \ {y})/Z(Λ)| ≤ euy establishes (21).
P

Remark 6.3 (Why multi-size polymers require a spatial lattice-distance theorem). When a polymer
system contains arbitrarily large connected lattice animals |X| = 1, 2, 3, . . . (as in Theorem 4.4),
two obstructions prevent Theorem 6.2 from yielding a genuine spatial mass gap: (i) single-link
pinning bounds the overlap sum of x by δ|x|, which grows with |x| rather than remaining below
a uniform γ < 1; and (ii) a single large polymer bridging x and y collapses the polymer-graph
step distance dist(x, y) to ≤ 2 regardless of the physical lattice separation. The next theorem
resolves both obstructions unconditionally in Lean 4 by absorbing |j| into a split size weight a0 + a1
and routing decay through the spatial lattice metric distlat (x, y) via the Peierls tree-span margin
κ′ span(j).
Theorem 6.4 (Spatial lattice-distance mass gap for arbitrary multi-size polymers directly from
single-link pinning; Headline 75). Let (P, ∼, z, w) be a finite polymer system on lattice units Fin L
with non-empty supports sites(i) (|i| := |sites(i)| ≥ 1), overlap incompatibility (i ∼ j =⇒ ∃ℓ ∈
sites(i) ∩ sites(j)), and non-negative spatial spans span(j) ≥ 0 (e.g. span(j) = d(j) or the lattice
diameter of j). Let distlat : P × P → R satisfy distlat (x, y) = 0 whenever x ∼ y and the overlap
triangle inequality distlat (x, y) ≤ distlat (j, y) + span(j) whenever x ∼ j. Suppose a0 , a1 , κ′ , δ ∈ R
satisfy a1 > 0, κ′ ≥ 0, δ ≤ min(a0 , a1 ), wi = a0 |i|, and the single-unit terminal pinning bound
holds with split size weight a0 + a1 and spatial margin κ′ :
∀ℓ ∈ Fin L,

|zj | exp (a0 + a1 )|j| + κ′ span(j) ≤ δ.

X


(22)

j: ℓ∈sites(j)

Then SatisfiesKP holds with wi = a0 |i|, and for every subset Λ ⊆ Fin m and every distinct
x, y ∈ Λ (with ui := |zi |ea0 |i| and NO bounded-size assumption on |j|):
′

⟨Ox ; Oy ⟩T,Λ ≤ 2 |x| ux eux +uy e−κ distlat (x,y) .

(23)

Proof. Set Fj := |zj | exp((a0 + a1 )|j| + κ′ span(j)) ≥ 0. By (22) and the overlap swap of PropoP
sition 4.2, every polymer i satisfies j∼i Fj ≤ |i|δ. Since a1 |j| + κ′ span(j) ≥ 0 and δ ≤ a0 , we
P
have uj ≤ Fj and j∼i uj ≤ |i|δ ≤ a0 |i| = wi , establishing SatisfiesKP (and hence Theorem 6.1).
Moreover, from a1 |j| < 1 + a1 |j| ≤ ea1 |j| and a1 > 0 we obtain the key linear-absorption inequality
′

|j| uj eκ span(j) ≤ a−1
1 Fj

(∀j ∈ P).

′

We now prove ∆S (a, b) ≤ 2|a|ua eua e−κ distlat (a,b) by strong induction on |S| (mechanized in
kp_spatial_lattice_mass_gap_from_pinning). If a ∼ b, then distlat (a, b) = 0, e0 = 1, and
1 ≤ |a|, so the base estimate ∆S (a, b) ≤ 2ua eua ≤ 2|a|ua eua holds immediately. If a ̸∼ b, hybrid
telescoping along NS [a] \ {a} together with the induction hypothesis yields
|A − B| ≤ |za | ewa −ua

X
j∈NS [a]\{a}

13

′

2|j|uj e−κ distlat (j,b) .


(a) Universal KP Ceiling vs. Fernández–Procacci on Km

(b) Signed 2-Point Exponential Clustering (Thms 6.2 & 6.4)

1.0

Truncated correlation magnitude (log scale)

Exact Lee--Yang radius 1/m
FP (a = 2): (1 − e −2)/m

Admissible activity radius |z0|

FP (a = 1): (1 − e −1)/m
Universal KP ceiling 1/(em)

0.8

Factor-e sharpness gap

0.6
K2, z = 1/4
(FP pass, KP fail ∀w > 0)

0.4

0.2

10−2
10−4
10−6
10−8
10−10
10−12
Thm 6.2 (P8): 2u0e 2u0 γ d − 1 (γ = 1/3)

10−14

Exact P8 signed |⟨O0; Od⟩T|
Thm 6.4 (multi-size): 2|x|uxe ux + uy e −κ dlat
0

10−16

Exact multi-size gas (|X| ≤ 3, κ 0 = 1/2)

0.0
1

2

3

4

5

6

7

8

1

Clique size m (mutually incompatible polymers Km)

2

3

4

5

6

7

Separation distance d (graph d on P8; lattice dlat on multi-size gas)

Figure 2: (a) Universal Kotecký–Preiss ceiling 1/(em) vs. Fernández–Procacci convergence curves
(1 − e−a )/m and exact Lee–Yang singularity 1/m on cliques Km , highlighting the K2 witness
at z0 = 1/4 (Theorem 5.2). (b) Exact rational signed-activity 2-point clustering: P8 monomer
gas (zi = (−1)i /25) below Theorem 6.2 (γ = 1/3) and the 18-polymer multi-size 1D lattice gas
′
(|X| ≤ 3, κ′ = 1/2) strictly below Theorem 6.4 (2|x|ux eux +uy e−κ distlat ).
Table 4: Exact zero-float rational verification of signed-activity partition functions and truncated
2-point clustering across four graph-distance systems (Theorem 6.2) and the 18-polymer multi-size
1D lattice spatial gas (|X| ∈ {1, 2, 3}, κ′ = 1/2; Theorem 6.4) in SymPy Suite 4.
Polymer System
Path P8 (graph γ = 1/3)
Cycle C6 (graph γ = 1/3)
Star S5 (graph γ = 1/3)
Grid 2 × 4 (graph γ = 1/3)
Multi-size 1D gas (|X| ≤ 3, κ′ = 1/2)

Polymers m

Exact Z(P, Λ) ∈ Q

Pairs

Max Dist.

Result

8
6
5
8
18

392501/390625
628/625
405001/390625
389377/390625
100960309929199/1014

28
15
10
28
153

7
3
2
4
6 (distlat )

PASS
PASS
PASS
PASS
PASS

For every j ∼ a, the triangle inequality distlat (a, b) ≤ distlat (j, b) + span(j) and κ′ ≥ 0 give
P
′
′
′
′
e−κ distlat (j,b) ≤ eκ span(j) e−κ distlat (a,b) . Combining this with |j|uj eκ span(j) ≤ a−1
j∼a Fj ≤
1 Fj and
−1
|a|δ ≤ |a|a1 cancels a1 a1 = 1 exactly:
X

′

′

2|j|uj e−κ distlat (j,b) ≤ 2e−κ distlat (a,b) a−1
1

X

′

Fj ≤ 2|a| e−κ distlat (a,b) .

j∼a

j∈NS [a]\{a}

Multiplying by |za |ewa −ua e2ua = ua eua closes the induction, and factoring ⟨Ox ; Oy ⟩T,Λ by Z(Λ \
{y})/Z(Λ) with |Z(Λ \ {y})/Z(Λ)| ≤ euy proves (23).

7

Mechanized Source-Mapped Conditional Checklist DAG

To prevent any recurrence of Version 1’s overclaiming, we mechanize the full 16-node dependency
graph connecting our finite-volume KP theorems to the companion conditional 4D lattice Yang–
Mills programme [7, 8, 5] and the Osterwalder–Schrader/Wightman reconstruction axioms [13,
14, 10]. Every node carries an explicit four-way epistemic status (proved, externalLiterature,
openHypothesis, or derivedConditional) and a topological rank witnessing strict acyclicity
(Headline 64). Notably, lattice-level Osterwalder–Seiler axioms (T_LatticeOS023) are typed
explicitly as externalLiterature rather than as Lean-proved in this repository, and the latticeanimal node is named P_WeightedAnimalSeriesBound to match precisely what Lean 4 mechanizes.

14


Proved in Lean 4.36.0 (3 nodes)
External Lattice Literature (OS 1978)
Open 4D Continuum Hypothesis (8 total)
Derived Conditional Target (4 nodes)

Small coupling
g <= g* [OPEN]
P_ZeroFreeCluster
(Z!=0 & spatial exp decay)
[PROVED IN LEAN 4]

P_TerminalKPImp
((H1)-(H3)+(H2')=>KP)
[PROVED IN LEAN 4]

KP-Only Barrier (Headlines 67–71):
Discharging 5 KP inputs alone CANNOT cross to Continuum Mass Gap or Clay

(H-R_beta)+(H-P0')
Coupling ctrl [OPEN]

Rotational Ward
(O(4) / OS1) [OPEN]

(H-LOC) + Lem 6.2
Decoupling [OPEN]

T_ContinuumOS1
Euclidean Cov.
[CONDITIONAL]

T_ContinuumOS4
Mass Gap Delta>0
[CONDITIONAL]

(H3) Locality &
deficit [OPEN]

(H2') Profile
domination [OPEN]

T_KP_Activated
Terminal KP holds
[CONDITIONAL]

T_ClayWightman
4D Continuum YM
+ Mass Gap
[CONDITIONAL]

(H2) Large-field
decay [OPEN]
P_WeightedAnimalSeries
(Klarner B_Kl, tree e+1=|T|)
[PROVED IN LEAN 4]

T_LatticeOS023
Lattice OS0,2,3
[EXT. LIT. OS 1978]

(H1) Small-field
decay [OPEN]

Figure 3:
Mechanized 16-node source-mapped conditional dependency DAG
(ClusterExpansionAndChecklistDAG.lean, Headlines 64–72). Green solid nodes are unconditionally proved in Lean 4.36.0; teal dash-dot denotes classical external lattice literature
(T_LatticeOS023, Osterwalder–Seiler 1978); amber dashed nodes represent the eight open 4D
continuum Yang–Mills hypotheses; blue nodes are conditional derived targets. The red dashed
barrier illustrates Theorem 7.1: discharging all five KP inputs alone activates T_KP_Activated
yet cannot cross into continuum mass gap or Clay/Wightman closure.
Theorem 7.1 (Exact minimal-cut adjudication and KP-only non-reachability; Headlines 64–72).
Let isClosedUnder(D, v) denote formal closure of node v under a set D of discharged open hypotheses
(defined structurally by traversing checklistDeps and nodeStatus). Then:
1. Strict acyclicity: Every dependency edge u ∈ deps(v) satisfies rank(u) < rank(v).
2. Unconditional proved core: Under D = ∅, all three Lean-proved nodes (P_WeightedAnimalSeriesBound,
P_TerminalKPImplication, and P_ZeroFreeAndClustering) and the external lattice baseline
(T_LatticeOS023) are closed.
3. KP activation iff 5 inputs: isClosedUnder(D, T_KP_Activated) holds if and only if D contains
all five KP inputs {(H1), (H2), (H2′ ), (H3), g ≤ g∗ }.
4. Formal refutation of “last gap closed”: Discharging only the five KP inputs (D = DKP ) activates
T_KP_Activated, yet leaves both T_ContinuumOS4_MassGap and T_ClayWightmanMassGap
strictly unclosed (false).
5. Exact minimal cuts: Closing T_ContinuumOS4_MassGap requires an exact 7-hypothesis cut
(the 5 KP inputs plus (H-LOC)/Lemma 6.2 decoupling and (H-Rβ ) + (H-P0′ ) coupling control
from [7]); closing T_ClayWightmanMassGap requires an exact 8-hypothesis minimal cut
adding the open rotational Ward / OS1 input [8]. Removing any single open hypothesis blocks
T_ClayWightmanMassGap, and closure is monotone in D.

15


Table 5: Exact epistemic classification of the 16-node conditional programme checklist DAG.
Node Identifier

Status

Rank

Role / Source Mapping

P_WeightedAnimalSeriesBound

proved

0

P_TerminalKPImplication
P_ZeroFreeAndClustering

proved
proved

1
0

T_LatticeOS023

externalLit.

0

H1, H2, H2p, H3, H_SmallCoupling

openHypothesis

0

H_LOC_MultiscaleDecoupling

openHypothesis

0

H_CouplingControl
H_RotationalWardOS1

openHypothesis
openHypothesis

0
0

T_KP_Activated
T_ContinuumOS1
T_ContinuumOS4_MassGap
T_ClayWightmanMassGap

derivedCond.
derivedCond.
derivedCond.
derivedCond.

2
1
3
4

Spanning-tree e(T ) + 1 = |T |, Klarner BKl (∆),
weighted series (Sec. 3).
(H1)–(H3) + (H2′ ) + (g ≤ g∗ ) ⇒ KP (Sec. 4).
Signed Z =
̸ 0, free-energy pinning, spatial 2-pt
mass gap (Sec. 6).
Classical lattice Osterwalder–Seiler OS0, 2, 3 [14,
7].
Five 4D continuum terminal polymer inputs [1,
3, 5].
Multiscale decoupling load (H-LOC) +
Lemma 6.2 [7].
Running-coupling loads (H-Rβ ) + (H-P0′ ) [7].
Continuum O(4) covariance / rotational Ward
identity [8].
Requires 5 KP open hypotheses (Headline 66).
Requires H_RotationalWardOS1.
Requires 7 open hypotheses (Headline 69).
Requires all 8 open hypotheses (Headlines 70–
71).

Table 6:
Summary of the standalone zero-Mathlib Lean 4.36.0 formalization
(-DwarningAsError=true, 0 sorry, 0 admit, 0 native_decide, zero custom axioms; all
axioms strictly in [propext, Classical.choice, Quot.sound]).
Lean Module

Headlines

Range

Axioms

Core Formalized Content

OrderedExpField

14

1–14

Standard

WeightedLatticeAnimals

15

15–28, 73

Standard

KoteckyPreissTerminal

15

29–42, 74

Standard

IndependenceObstructions

13

43–55

Standard

ClusterExpansionAndChecklistDAG

18

56–72, 75

Standard

ExpModel, |et − 1|, DKP bound, ebrackets, nn ≤ n!en , telescoping.
Rooted trees, e + 1 = |T |, rational Klarner BKl (∆) < ∆e, BKl (7),
Canim .
Pinning⇒KP,
end-to-end
SatisfiesKP, g∗2 , KP⇒FP, clique
FP.
7 hypothesis drops, universal KP
ceiling 1/e, K2 witness, Lee–Yang
zero.
Signed Z ̸= 0, free-energy pinning, spatial 2-pt mass gap, 16-node
DAG.

Total (AuditAxioms.lean)

75

1–75

0 custom

8

19/19 Lake jobs green, 0 warnings.

Machine-Checked Verification Architecture and Scope Boundaries

All code, Lean 4 proofs, exact Python/SymPy suites, figure-generation scripts, and verification
summaries are publicly archived under MIT license in https://github.com/lluiseriksson/
terminal-kp-polymer-convergence-v2 (tag v1.0.1).

8.1

Explicit Trust Boundaries and Scope Limitations

In the interest of complete audit transparency, we state four explicit trust boundaries:
1. Canonical real realization of ExpModel R: Because Lean 4.36.0 core (without Mathlib) does
not construct R or transcendental exp, our exponential theorems are proved parametrically
over any linearly ordered field equipped with ExpModel R, whose four laws (1) are standard
theorems for (R, exp). All purely rational results (Headlines 15–23, 55, 64–73) require zero
exponential interface and instantiate directly over Rat or Nat.
16


2. Combinatorial injection and graph spanning-tree existence: Lean 4 mechanizes
the rooted-tree edge-vertex identity e(T ) + 1 = |T |, the purely rational binomial bound
∆n
≤ BKl (∆)n < ∆n en , and the weighted geometric animal series under any layer count
n

hypothesis An ≤ B n , whereas Klarner’s tree-encoding injection An (Zd ) ≤ ∆n
n [11] and the
existence of a spanning tree T of every connected lattice animal X (ensuring d(X) ≥ e(T )) are
classical external graph-theoretic inputs (independently verified for small animals up to n ≤ 5
in SymPy Suite 1). Likewise, T_LatticeOS023 is an external lattice-literature baseline [14].
3. Finite polymer spaces and hard-core vacancy observables: Theorems 6.1–6.4 operate
on arbitrary finite polymer systems (Fin m, ∼, z, w) with volume-uniform constants; infinitevolume thermodynamic limits (Λ ↑ Zd ) are not mechanized in Lean 4 here, though every
constant in (17)–(23) is strictly independent of |Λ|.
4. Open 4D continuum Yang–Mills hypotheses: None of the eight openHypothesis nodes
in Table 5 is proved in this manuscript. Closing them for 4D continuum SU(Nc ) Yang–Mills
remains an open problem in constructive quantum field theory.

9

Conclusion

Version 2 of ARR-2026-11MS45KY8Q8YTSN6 establishes a sharp, self-contained, and completely
machine-verified mathematical theory of terminal Kotecký–Preiss polymer convergence. Across 75
audited zero-Mathlib Lean 4.36.0 theorems and five AST-audited zero-float Python/SymPy suites,
we sharpen Version 1’s lattice-animal bound via the purely rational Klarner bases BKl (∆) < ∆e
(including BKl (8) = 16777216/823543 and branching-degree BKl (7) = 823543/46656), derive
explicit volume-independent coupling thresholds g∗2 and an end-to-end proof of SatisfiesKP, prove
complete logical independence of every terminal hypothesis and a universal factor-e sharpness gap
between standard KP and Fernández–Procacci, establish finite-volume zero-freeness together with
genuine spatial lattice-distance exponential clustering for arbitrary multi-size polymers directly
from single-link pinning, and prove formally in a mechanized 16-node dependency DAG that
activating KP alone cannot reach continuum Yang–Mills mass-gap or Clay/Wightman closure.

References
[1] Tadeusz Balaban. Convergent renormalization expansions for lattice gauge field theories.
Communications in Mathematical Physics, 119(2):243–285, 1988.
[2] Tadeusz Balaban. Large field renormalization I. The basic step of the R operation. Communications in Mathematical Physics, 122(2):175–202, 1989.
[3] Tadeusz Balaban. Large field renormalization II. Localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[4] Roland L. Dobrushin. Estimates of semi-invariants for the Ising model at low temperatures.
In Topics in Statistical and Theoretical Physics, volume 177 of American Mathematical Society
Translations: Series 2, pages 59–81. American Mathematical Society, 1996.
[5] Lluis Eriksson. The Balaban–Dimock structural package: Derivation of polymer representation,
oscillation bounds, and large-field suppression for lattice Yang–Mills theory. AIRR.SCIENCE
Record ARR-2026-5FCQWZC9RM9TF9DV, 2026.
[6] Lluis Eriksson. Entropy tensorization, Herbst sub-Gaussian concentration, and sharp compactrotor and double-well obstructions to uniform log-Sobolev inequalities. AIRR.SCIENCE
Record ARR-2026-3TG8KQ8WTF9M4SP7 (Version 2), 2026.

17


[7] Lluis Eriksson. Exponential clustering and mass gap for four-dimensional SU(N) lattice
Yang–Mills theory via Balaban’s renormalization group and multiscale correlator decoupling.
AIRR.SCIENCE Record ARR-2026-4P13YY8RKA84FRBQ, 2026.
[8] Lluis Eriksson. Irrelevant operators, anisotropy bounds, and operator insertions in
Balaban’s RG for 4d SU(N) lattice Yang–Mills. AIRR.SCIENCE Record ARR-20262BNVY391BQ9A5VM6, 2026.
[9] Roberto Fernández and Aldo Procacci. Cluster expansion for abstract polymer models. New
bounds from an old approach. Communications in Mathematical Physics, 274(1):123–140,
2007.
[10] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. In The Millennium Prize
Problems, pages 129–152. Clay Mathematics Institute and American Mathematical Society,
2006.
[11] David A. Klarner. Cell growth problems. Canadian Journal of Mathematics, 19:851–863,
1967.
[12] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
[13] Konrad Osterwalder and Robert Schrader. Axioms for Euclidean Green’s functions II. Communications in Mathematical Physics, 42(3):281–305, 1975.
[14] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[15] Alexander D. Scott and Alan D. Sokal. The repulsive lattice gas, the independent-set
polynomial, and the Lovász local lemma. Journal of Statistical Physics, 118(5–6):1151–1261,
2005.

18


A

Complete 75-Theorem Formal Audit Index (AuditAxioms.lean)

All 75 declarations below are verified by lake build and lake env lean lean/AuditAxioms.lean
under Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero admit, zero native_decide, zero
custom axioms). Every declaration depends strictly on a subset of [propext, Classical.choice,
Quot.sound].
Table 7:
Module 1 (OrderedExpField.lean,
(WeightedLatticeAnimals.lean, 15 theorems).

14

theorems)

and

Module

#

Lean Declaration (TerminalKpPolymerV2.*)

Mathematical Statement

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
11
12
13
14

finite_geom_sum_identity
finite_geom_sum_le
shifted_geom_sum_le
telescoping_prod_diff_bound
exp_neg
exp_le_inv_one_sub
exp_mono
exp_sub_one_le_mul_exp
abs_exp_sub_one_le_abs_mul_exp
one_sub_mul_exp_neg_ge_exp_neg
exp_one_mul_le_exp
e_exact_rational_brackets
two_lt_e_lt_three
pow_le_fact_mul_exp

(1 − r) k=0 rk = 1 − rn
Pn−1
0 ≤ r < 1 ⇒ Pk=0 rk ≤ (1 − r)−1
n
k
−1
0Q
≤ r < 1Q
⇒
k=1
Pr Q≤ r(1 − r)
|
ak −
bk | ≤
( j̸=k Mj )|ak − bk |
exp(−x) = (exp x)−1
x < 1 ⇒ exp(x) ≤ (1 − x)−1
x ≤ y ⇒ exp(x) ≤ exp(y)
exp(t) − 1 ≤ t exp(t)
| exp(t) − 1| ≤ |t| exp(|t|)
exp(−u) ≤ 1 − u exp(−u) (Dobrušin–KP key)
e · a ≤ exp(a) (universal sharpness)
625/256 ≤ e ≤ 46656/15625
2<e<3
nn ≤ n! en (Stirling-free)

15
16
17
18

rooted_tree_size_pos
rooted_tree_edges_eq_size_sub_one
connected_polymer_tree_deficit
choose_mul_fact_le_pow

|T | ≥ 1 for every finite rooted tree
e(T ) + 1 = |T | by mutual structural induction
d(X)
 ≥ e(Tn) ⇒ d(X) ≥ |X| − 1
m
n! ≤ m
n

19
20
21
22
23
73
24
25
26
27
28

binomial_theorem_field
single_term_le_binomial_sum
klarner_rational_binom_bound
klarner_binom_bound_rat
klarner_base_4d_exact_rat
klarner_branching_4d_exact_rat
binom_le_delta_e_pow
klarner_strictly_sharper_than_delta_e
cAnim_eq_v1_form
weighted_animal_sum_bound
cAnim_strict_mono_in_base

Pn−1

Pm


m
(x + y)m =
xk y m−k
k
k=0
m
k
m−k
x, y ≥ 0 ⇒ k x y
≤ (x + y)m

∆n
n
≤ BKl (∆) over any ordered field
n
Concrete Rat instantiation of Klarner bound
BKl (8) = 16777216/823543 < 41/2 over Rat
BKl (7)
< 18 over Rat
 = 823543/46656
∆n
≤ (∆e)n over ExpModel R
n
BKl (∆) < ∆e for all ∆ ≥ 2
eβ Bea−β /(1 − Bea−β ) = Canim (B, a, β)
PN
A ean e−β(n−1) ≤ Canim (B, a, β)
n=1 n
B1 < B2 ⇒ Canim (B1 , a, β) < Canim (B2 , a, β)

19

2


Table 8: Modules 3–5 (KoteckyPreissTerminal.lean (15), IndependenceObstructions.lean
(13), ClusterExpansionAndChecklistDAG.lean (18)).
#

Lean Declaration (TerminalKpPolymerV2.*)

Mathematical Statement

29
30
31
32
33
34
74
35
36
37
38
39
40
41
42

pinning_implies_kp
terminal_remainder_bound
terminal_activity_bound
terminal_weighted_polymer_bound
terminal_pinning_sum_bound
terminal_kp_explicit_threshold
terminal_hypotheses_imply_satisfiesKP
gStarSq_pos
klarner_enlarges_gStarSq
terminal_kp_4d_klarner_advantage
indep_poly_le_one_add_prod
one_add_prod_le_exp_sum
kp_implies_fp
fp_clique_exact_formula
fp_clique_uniform_iff

Overlap single-unit pinning ≤ δ ⇒ KP
(H1) + (H2) + (H2′ ) ⇒ |R∗ | ≤ C0 g 2 e−κd
2
|z(X)| ≤ C0 g 2 eC0 g e−κd
′
2
a|X|+κ
d
|z(X)|e
≤ C0 g 2 eC0 g ea|X| e−β(|X|−1)
2
2
N -layer pinning sum ≤ C0 g eC0 g Canim
−1
g 2 ≤ min(C0 , g∗2 ) ⇒ layer sum ≤ δ
End-to-end (H1)–(H3) + (H2′ ) + (g ≤ g∗ ) ⇒ SatisfiesKP
g∗2 > 0, independent of volume cutoff N
g∗2 (∆e) < g∗2 (BKl (∆)) for all ∆ ≥ 2
4D specialization
g∗2 (8e) < g∗2 (BKl (8))
Q
ΞS (u) ≤ j∈S (1 + uj )
Q
P
(1 + uj ) ≤ exp( j∈S uj )
j∈S
SatisfiesKP ⇒ SatisfiesFP
Pm−1
uj
ΞKm (u) = 1 +
j=0
Uniform Km : SatisfiesFP ⇐⇒ m|z0 | ≤ 1 − e−a

43
44
45
46
47
48
49
50
51
52
53
54
55

drop_H1_unbounded_divergence
drop_H2_unbounded_divergence
drop_H2p_profile_trichotomy_obstruction
drop_H2p_violates_kp_at_unit_polymer
drop_H3_connectivity_deficit_divergence
drop_H3_locality_complete_graph_blowup
drop_peierls_entropy_gap_divergence
drop_smallness_threshold_monomer_fails
kp_universal_clique_upper_bound
kp_fails_universally_on_K2_at_quarter
fp_succeeds_on_K2_at_quarter
fp_strictly_beats_kp_family
clique_partition_lee_yang_zero_rat

Dropping (H1) diverges past every M
Dropping (H2) diverges past every M
e−p0 = g beats E0 g 2 for 0 < g < E0−1
(lf)
Unpinned R∗ > δ violates KP at |X| = 1 (a ≥ 0)
Zero-cost d(X) = 0 diverges past every M
Long-range KN breaks volume-uniform KP
Bea−β ≥ 1 diverges for every g > 0
E0 g 2 > ae−a breaks monomer KP
Universal KP ceiling m|z0 | ≤ 1/e ∀w > 0
K2 , z0 = 1/4: KP fails ∀(w0 , w1 ) > 0
K2 , z0 = 1/4: FP succeeds at w0 = w1 = 1
General Km sharpness gap approaching factor e
Exact Rat zero 1 + m(−1/m) = 0

56
57
58
59

partition_fn_empty
partition_fn_deletion
kp_zero_free_and_ratio_bound
kp_one_point_correlation_bound

60
61
62
63
75
64
65
66
67
68
69
70
71
72

Z(P, ∅) = 1
Z(Λ) = Z(Λ \ {i}) + zi Z(Λ \ N [i])
Signed KP ⇒ Z(Λ) ̸= 0 and ratio ∈ [e−ui , eui ]
|ρΛP
(i)| ≤ |zi |ewi
P

kp_free_energy_pinning_bounds
kp_ratio_discrepancy_exp_decay
kp_truncated_two_point_exp_decay
uniform_neighborhood_pinning_gives_graph_decay
kp_spatial_lattice_mass_gap_from_pinning
checklist_dag_acyclic
checklist_proved_nodes_unconditionally_closed
kp_activates_iff_all_five_inputs
kp_alone_cannot_reach_continuum_mass_gap
kp_alone_cannot_reach_clay_wightman
continuum_mass_gap_exact_open_cut
clay_wightman_exact_minimal_cut
removing_any_open_hypothesis_blocks_clay
checklist_closure_monotone

20

−

u

u

i
i
e
≤ |Z(Λ)| ≤ e
∆Λ (x, y) ≤ 2ux eux γ dist(x,y)−1
|⟨Ox ; Oy ⟩T,Λ | ≤ 2ux eux +uy γ dist(x,y)−1
Uniform nbhd sum ≤ δ < 1 ⇒ graph decay δ d−1
′
Multi-size single-link pinning ⇒ spatial e−κ distlat
Strict rank increase along every DAG edge
Proved nodes closed under D = ∅
KP activation iff all 5 KP inputs discharged
KP-only discharge leaves continuum mass gap open
KP-only discharge cannot reach Clay closure
Exact 7-hypothesis cut for continuum mass gap
Exact 8-hypothesis minimal cut for Clay closure
Dropping any single open hypothesis blocks Clay
Monotonicity of formal DAG closure in D
