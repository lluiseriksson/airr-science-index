# Unconditional All-n Resolution of the An-Tung-Zhang 'If' Direction, Universal Frozen-Background Pattern Inheritance, Arbitrary-k Shift Obstructions, and Refutation of Shah's Slides Open Problem

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/](https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/ARR-2026-1XXNXQSX719B8BW3-v2.pdf](https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/ARR-2026-1XXNXQSX719B8BW3-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1XXNXQSX719B8BW3` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Postnikov-Stanley polynomials, Bruhat order, single-chain Newton polytope, pattern avoidance, Schubert polynomials, slides, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.42/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731691](https://doi.org/10.5281/zenodo.24731691) · **ARK:** [ark:/77985/a1arr20261xxnxqsx719b8bw3.v2](https://n2t.net/ark:/77985/a1arr20261xxnxqsx719b8bw3.v2)

## How to Cite

> Lluis Eriksson (2026). Unconditional All-n Resolution of the An-Tung-Zhang 'If' Direction, Universal Frozen-Background Pattern Inheritance, Arbitrary-k Shift Obstructions, and Refutation of Shah's Slides Open Problem. AIRR.SCIENCE, ARR-2026-1XXNXQSX719B8BW3 (v2). https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/ https://doi.org/10.5281/zenodo.24731691

```bibtex
@article{arr_2026_1xxnxqsx719b8bw3,
  author  = {Lluis Eriksson},
  title   = {{Unconditional All-n Resolution of the An-Tung-Zhang 'If' Direction, Universal Frozen-Background Pattern Inheritance, Arbitrary-k Shift Obstructions, and Refutation of Shah's Slides Open Problem}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1XXNXQSX719B8BW3 (v2)},
  url     = {https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/},
  doi     = {10.5281/zenodo.24731691},
}
```

## Abstract

Upgrades ARR-2026-1XXNXQSX719B8BW3 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/ScnpPatternSlidesSharp.lean, 36/36 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_scnp_pattern_slides_sharp.py, pytest -W error).

## Full Text

Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

11 December 2026
arr:version:aeb9378c-d5c8-4d38-9330-f92f968eda17

AIRR.SCIENCE · ARR-2026-1XXNXQSX719B8BW3 v2 [math.CO] 11 Dec 2026

Unconditional All-n Resolution of the An–Tung–Zhang
‘If ’ Direction,
Universal Frozen-Background Pattern Inheritance,
Arbitrary-k
Shift Obstructions, and Refutation of Shah’s Slides
Open Problem

Abstract
A Postnikov–Stanley polynomial Dw
u (x1 , . . . , xn−1 ) associated to a Bruhat interval [u, w] in
Sn has the single-chain Newton polytope (SCNP) property if some single saturated Bruhat chain
C ∈ [u, w] achieves supp(mC ) = supp(Dw
u ). In arXiv:2611.37903v1, Shah disproved the ‘only
if’ direction of An, Tung, and Zhang’s SCNP Conjecture (Algebr. Comb. 8(6), 2025) at n = 6
via 214365 ≤ 541632, while highlighting two open problems: even the ‘if’ direction (w contains
4231, or dually u contains 1324, implies badness) remained unproved beyond n ≤ 10 (Open
Problem 1), and whether every bad pair admits competing chains differing by a slide moving the
first step to the end (Open Problem 3). We establish five self-contained theorems that prove the
4231/1324 ‘if’ direction unconditionally for all n ≥ 4, refute Open Problem 3 completely across
five slide/shift hierarchies, and develop the structural theory of pattern inheritance and shift
obstructions (while leaving interior insertions into the seven non-4231 minimal bad patterns
open).
First (Theorem 2.2), using Hall’s Marriage Theorem and interval-component decomposition,
we prove from first principles that every chain polynomial mC has saturated Newton polytope
(supp(mC ) = Newt(mC ) ∩ Zn−1 ), that exact dominance supp(mC ′ ) ⊆ supp(mC ) is equivalent
in
in
in
to gC
([a, b]) ≤ gC
′ ([a, b]) across all contiguous windows [a, b] ⊆ [n − 1] (where gC (W ) :=
|{s : [is , js − 1] ⊆ W }|), and that Pareto dynamic programming over the Bruhat DAG
computes the exact maximal support classes. Second (Theorem 2.5), we prove unconditionally
for every n ≥ 4 that every w ∈ Sn containing 4231 admits an explicit u ≤ w with Dw
u
non-SCNP (and dually for 1324 in u), via a Universal Cap Lemma (t1,r occurs at most
once in any chain of Sr ), an interior consecutive-value ascent lemma, and explicit closedform two-phase chains CL , CR of length 2r − 4. Third (Theorem 3.1), we prove a Universal
Frozen-Background, Gap-Splitting, and Strong Dominance Invariance Theorem: for any bad
pair (u0 , w0 ) ∈ S2r (r ≥ 1) and any bounding-box-closed embedding B = {k1 < · · · < kr }
in w ∈ Sn (including all boundary/exterior insertions), the frozen-background lift u ≤ w
Pkm+1 −1
w0
satisfies [u, w] ∼
xc , and exact dominance
= [u0 , w0 ], Dw
u (x) = Du0 (y) under ym =
c=km
invariance supp(mC ′ ) ⊆ supp(mC ) ⇐⇒ supp(mC0′ ) ⊆ supp(mC0 ), bijecting competing chains
and preserving non-SCNP unconditionally; moreover, minimal-box 4231-interiors are always
{231, 312}-avoiding (layered). Fourth (Theorem 4.3), under exact ordered-pair conventions,
unconditional exhaustive censuses of all 213 intervals in S4 and all 3,781 intervals in S5 (crosschecked against exact monomial supports) show that 14 of 77 bad pairs in S5 satisfy A = 0,
8 satisfy A = B = C = 0 (starting at 21435 ≤ 45231), 24 satisfy E1 = 0 (starting at
13254 ≤ 42351), and Shah’s 214365 ≤ 541632 satisfies A = B = D = 0. Fifth (Theorem 5.1),

1


bounding-box-closed gap-splitting yields three explicit infinite families refuting slides and shifts
simultaneously: all-n ≥ 5 non-slide lifts (A = B = C = 0), gap-4 stretched lifts ũ(k) ≤ w̃(k)
in Sk+5 with A = B = C = 0, Ej = 0 for all j ≥ 1, and zero ℓ∞ -radius-≤ k endpoint shifts,
minimal length-4 stretched Boolean cubes u(k) ≤ w(k) in Sk+4 , and double-gap stretched Shah
lifts û(k) ≤ ŵ(k) in S2k+6 with A = B = D = 0 and Ej = 0 for all j ≥ 1. Core algebraic,
combinatorial, gap-splitting, shift-obstruction, and finite-interval theorems (36 theorems) are
formalized in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, zero sorry,
zero Classical.choice), complemented by an AST-audited zero-float Python verifier (6/6
pytest tests) and public AIRR archival bundle.

Keywords: Postnikov–Stanley polynomials; Bruhat order; single-chain Newton polytope; pattern
avoidance; Hall’s marriage theorem; slides; Lean 4 formalization.

1

Introduction

For a Bruhat interval [u, w] in the symmetric group Sn (equipped with strong Bruhat order ≤ and
Coxeter length ℓ(v) = inv(v), [2, 8]), each saturated Bruhat chain C = (u = v0 ⋖ v1 ⋖ · · · ⋖ vℓ = w)
with cover steps vs−1 ⋖ vs = vs−1 tis ,js (1 ≤ is < js ≤ n, 1 ≤ s ≤ ℓ) defines the chain polynomial
mC and the Postnikov–Stanley (or dual Schubert) polynomial Dw
u [6, 1]:
mC (x1 , . . . , xn−1 ) :=

ℓ jX
s −1
Y

Dw
u (x1 , . . . , xn−1 ) :=

xc ,

s=1 c=is

X

mC (x).

C∈[u,w]

Motivated by the saturated Newton polytope (SNP) and M-convexity program in algebraic
combinatorics [5, 3], An, Tung, and Zhang [1] introduced the single-chain Newton polytope
(SCNP) property: Dw
u has SCNP if there exists a single saturated chain C ∈ [u, w] such that
w
supp(mC ) = supp(Du ) (equivalently, Newt(mC ) = Newt(Dw
u ); see Theorem 2.2). Call a pair (u, w)
(u ≤ w) bad if Dw
lacks
SCNP,
and
call
w
bad
(respectively
u bad ) if some u ≤ w (respectively
u
w ≥ u) makes (u, w) bad.
An, Tung, and Zhang [1, Conjecture 6.2] conjectured that w ∈ Sn is bad iff w contains the
pattern 4231 (and dually u is bad iff u contains 1324). In [7], Shah disproved the ‘only if’ direction
at n = 6 via 214365 ≤ 541632 (541632 avoids 4231) and introduced a window-vector framework for
chain dominance: for each contiguous window W = [a, b] ⊆ [1, n − 1], defining the interior window
count
in
gC
(W ) := {s ∈ [ℓ] : [is , js − 1] ⊆ W }
out (W ) := ℓ − g in (W ) = |{s ∈ [ℓ] : [i , j − 1] ̸⊆
(equivalently, the complementary exterior count gC
s s
C
in (W ) ≤ g in (W ) for all
W }|), a chain C dominates C ′ (supp(mC ′ ) ⊆ supp(mC )) if and only if gC
C′
out (W ) ≥ g out (W ); note the reversed inequality for exterior counts!). In
windows W (equivalently gC
C′
Section 2.1, we prove this characterization—together with saturation of Newt(mC ) and exactness
of Pareto dynamic programming—completely from first principles via Hall’s Marriage Theorem [4],
removing all black-box dependence on external lemmas.
Shah highlighted two central open problems in [7]:

 Open Problem 1 (open:inherit): Prove pattern inheritance of badness; in particular, even
the ‘if ’ direction of An–Tung–Zhang’s conjecture (w contains 4231 =⇒ w bad) had only been
verified computationally for n ≤ 10.
 Open Problem 3 (open:slides): Are slides general—i.e., does every bad pair admit two
competing Pareto-maximal-support chains belonging to distinct minimal g in -classes that differ
by moving the first cover step to the end (as in 1324 ≤ 4231, [7, Example 4.2, Lemma 4.2])?

We prove the first-principles window-vector and Pareto-DP characterization (Section 2.1),
settle the 4231/1324 ‘if’ direction unconditionally for all n ≥ 4 (Section 2), prove universal frozenbackground, gap-splitting, and strong competing-chain dominance invariance for all bounding-boxclosed embeddings plus minimal-box layeredness (Section 3), refute Open Problem 3 completely
2


across five exact ordered-pair metrics in unconditional S4 /S5 censuses and on Shah’s counterexample
(Section 4), and construct three explicit infinite obstruction families killing slides, all rigid ±j-shifts
(j ≥ 1), and all ℓ∞ -radius-≤ k endpoint shifts simultaneously (Section 5).

2

Window-Vector Dominance and the All-n An–Tung–Zhang ‘If ’
Direction

Throughout the prose we use 1-indexed positions {1, . . . , r} and values {1, . . . , r} (the Lean 4
formalization uses 0-indexed {0, . . . , r − 1}). For a saturated chain C = (v0 ⋖ v1 ⋖ · · · ⋖ vℓ ) in Sn ,
step s ∈ {1, . . . , ℓ} applies the transposition tis ,js (1 ≤ is < js ≤ n) to vs−1 to obtain vs = vs−1 tis ,js .

2.1

First-Principles Window-Vector Dominance and Pareto-DP Exactness

Definition 2.1 (Interior Window Count and Dominance). For any subset W ⊆ [1, n − 1] and any
chain C = ((i1 , j1 ), . . . , (iℓ , jℓ )) with 1 ≤ is < js ≤ n, define the interior window count
in
gC
(W ) := {s ∈ [ℓ] : [is , js − 1] ⊆ W } .

When W = [a, b] (1 ≤ a ≤ b ≤ n − 1) is a contiguous interval window, [is , js − 1] ⊆ [a, b] holds iff

(n2 )
in := g in ([a, b])
a ≤ is and js ≤ b + 1. We write gC
∈
Z
C
≥0 for the interior window vector
1≤a≤b≤n−1
′
of C. A chain C dominates C if supp(mC ′ ) ⊆ supp(mC ).
P s −1
Because every linear factor jc=i
xc of mC has strictly positive
s
P integer coefficients, no cancellation occurs when expanding the product mC or the sum Dw
=
u
C∈[u,w] mC . Consequently:
S
(i) supp(Dw
u) =
C∈[u,w] supp(mC );
(ii) an exponent vector α = (α1 , . . . , αn−1 ) ∈ Zn−1
≥0 lies in supp(mC ) iff there exists a choice
function ϕ : [ℓ] → [n − 1] with ϕ(s) ∈ [is , js − 1] for all s ∈ [ℓ] and |ϕ−1 (c)| = αc for all
c ∈ [n − 1].
Theorem 2.2 (Self-Contained Window-Vector Dominance, Saturation, and Pareto-DP Exactness).
Let C = ((i1 , j1 ), . . . , (iℓ , jℓ )) and C ′ = ((i′1 , j1′ ), . . . , (i′ℓ , jℓ′ )) be chains of equal length ℓ in Sn .
(a) Saturation: supp(mC ) = Newt(mC ) ∩ Zn−1 . More explicitly, for every α ∈ Zn−1
≥0 with
Pn−1
c=1 αc = ℓ,
X
in
α ∈ supp(mC ) ⇐⇒ ∀ W ⊆ [n − 1],
αc ≥ gC
(W ).
c∈W

(b) Exact Dominance Equivalence: The following four statements are equivalent:
(1) supp(mC ′ ) ⊆ supp(mC );
(2) Newt(mC ′ ) ⊆ Newt(mC );
in (W ) ≤ g in (W ) for every subset W ⊆ [n − 1];
(3) gC
C′
in ([a, b]) ≤ g in ([a, b]) for every contiguous interval window [a, b] ⊆ [n − 1].
(4) gC
C′

(c) SCNP and Pareto-DP Exactness: On any Bruhat interval [u, w] ⊆ Sn , the Paretomaximal support classes {supp(mC )}max under ⊆ correspond bijectively to the Pareto-minimal
in }
w
interior window vectors {gC
min under componentwise ≤. In particular, Du has SCNP iff
in
in + g in
there is a unique Pareto-minimal window vector. Moreover, exact additivity gC
= gC
C2
1 ·C2
1
implies that pruning strictly dominated prefixes at every intermediate vertex of the Bruhat
DAG computes the exact set of Pareto-minimal window vectors and competing chains.
3


P
Proof. (a) For any W ⊆ [n − 1], consider the linear functional λW (α) := c∈W αc . On each simplex
P s −1
∆[is ,js −1] = Newt( jc=i
xc ), minβ∈∆[is ,js −1] λW (β) = 1[is ,js −1]⊆W , which is attained constructively
s
by choosing cs ∈ [is , js − 1] \ W whenever [is , js − 1] ̸⊆ W and cs = is otherwise (formalized
for contiguousPwindows in Lean 4 as supp sum ge gInWin and supp attains gInWin). Since
Newt(mC ) = ℓs=1 ∆[is ,js −1] and the minimum of a linear functional over a Minkowski sum is the
sum of its minima on the summands,
X

min
α∈Newt(mC )

αc =

ℓ
X

in
1[is ,js −1]⊆W = gC
(W ).

s=1

c∈W

P
In particular, every α ∈ Newt(mC )∩Zn−1 (and every α ∈ supp(mC )) satisfies α ∈ Zn−1
, c αc = ℓ,
≥0
P
in (W ) for all W ⊆ [n − 1].
and c∈W αc ≥ gC
Pn−1
P
in
Conversely, suppose α ∈ Zn−1
c=1 αc = ℓ and
c∈W αc ≥ gC (W ) for all W ⊆ [n − 1].
≥0 satisfies
Form Fthe bipartite graph G(C, α) with left vertex set L := [ℓ] (steps of C), right vertex set
R := n−1
c=1 Rc with |Rc | = αc (so |R| = ℓ = |L|), and an edge between s ∈ L and every vertex of
Rc iff c ∈ [is , js − 1]. A perfect matching of G(C, α) is precisely a choice function ϕ witnessing
α ∈ supp(mC ). For any U ⊆ R, let S := {c ∈ [n − 1] : U ∩ Rc ̸= ∅}; since vertices in the same Rc
share identical neighborhoods in L,
X
X
in
|U | ≤
αc = ℓ −
αc ≤ ℓ − gC
(S c ) = {s ∈ [ℓ] : [is , js − 1] ∩ S ̸= ∅} = |NL (U )|.
c∈S

c∈S c

By Hall’s Marriage Theorem [4], G(C, α) admits a perfect matching, so α ∈ supp(mC ). This proves
both the equivalence and supp(mC ) = Newt(mC ) ∩ Zn−1 .
(b) (1) ⇒ (2) holds by taking convex hulls. (2) ⇒ (3) holds by taking min λW over
in (W ) ≤ g in (W ) (direct support-to-window proof formalized as
Newt(mC ) ⊇ Newt(mC ′ ), giving gC
C′
supp inclusion implies gInWin le). (3) ⇒ (4) is immediate. For (4) ⇒ (3), write any nonempty
W ⊆ [n − 1] uniquely as a disjoint union of maximal contiguous intervals W = I1 ⊔ · · · ⊔ Iq separated by gaps of at least one missing index. Because each [is , js − 1] is contiguous and nonempty,
[is , js − 1] ⊆ W iff [is , js − 1] ⊆ It for a unique t ∈ [q] (interval in separated comps iff); hence
in
gC
(W )

=

q
X

in
gC
(It )

≤

t=1

q
X

in
in
gC
′ (It ) = gC ′ (W )

t=1

(interval
dominance). Finally, for (3) ⇒ (1), every α ∈ supp(mC ′ )
P dominanceinimplies subset
in
satisfies c∈W αc ≥ gC ′ (W ) ≥ gC (W ) for all W , so α ∈ supp(mC ) by (a).
in is an order-reversing bijection between ({supp(m ) : C ∈
(c) By (b), the map supp(mC ) 7→ gC
C
in : C ∈ [u, w]}, ≤
[u, w]}, ⊆) and ({gC
a
unique
global
minimum
iff
it has
comp ). A finite poset has
S
in }
a unique minimal element; thus ∃ C ∗ with supp(mC ∗ ) = C supp(mC ) = supp(Dw
)
iff
{g
u
C min
in
in
in + g in (gInWin append) implies that if g in <
has cardinality 1. Additivity gC
=
g
comp gC ′
C1
C2
C1
1 ·C2
1

in
in
on [u, v], then gC
<comp gC
for every suffix C2 on [v, w] (pareto dp monotone), so pruning
′
1 ·C2
1 ·C2
strictly dominated subchains at every intermediate vertex never discards any Pareto-minimal
chain.

Example 2.3 (Sanity Check on [123, 321]). In S3 , the interval [123, 321] has 4 saturated chains.
Ordering windows as ([1, 1], [1, 2], [2, 2]):
 C1 = ((1, 2), (1, 3), (2, 3)) and C2 = ((2, 3), (1, 3), (1, 2)) give mC1 = mC2 = x1 (x1 + x2 )x2 (2
monomials) with g in = (1, 3, 1);
 C3 = ((1, 2), (2, 3), (1, 2)) yields x21 x2 (g in = (2, 3, 1)), and C4 = ((2, 3), (1, 2), (2, 3)) yields x1 x22
(g in = (1, 3, 2)).

Minimizing g in selects the unique dominant class {C1 , C2 } (certified in Lean 4 as cert 123 321
scnp), confirming SCNP; note that minimizing the exterior count g out = 3 − g in would invert
dominance and falsely select {C3 , C4 }.
4


2.2

Universal Cap Lemma and All-n Resolution of the ‘If ’ Direction

Specializing Theorem 2.2(a) to the two complementary boundary windows WR := [2, r − 1] (steps
not touching position 1) and WL := [1, r − 2] (steps not touching position r) in Sr (r ≥ 3), notice
that a step (is , js ) contains x1 in its linear factor iff is = 1 (equivalently [is , js − 1] ̸⊆ WR ), and
contains xr−1 iff js = r (equivalently [is , js − 1] ̸⊆ WL ). Because all coefficients of mC are strictly
positive (zero cancellation), choosing x1 from every factor with is = 1 (and an arbitrary variable
from the rest) attains the maximum possible x1 -degree, and symmetrically for xr−1 :
max
α∈supp(mC )

max
α∈supp(mC )

in
α1 = {s ∈ [ℓ] : is = 1} = ℓ − gC
(WR ),

in
αr−1 = {s ∈ [ℓ] : js = r} = ℓ − gC
(WL ),

in (W )) and gRightMissing (= g in (W )) (gInWin WR eq
matching Lean 4’s gLeftMissing (= gC
R
L
C
gLeftMissing, gInWin WL eq gRightMissing, max boundary deg le). Consequently, if [ũ, w̃] ⊆
Sr admits chains CL with r − 1 steps touching 1 and CR with r − 1 steps touching r, then any
dominant chain C ∈ [ũ, w̃] must simultaneously contain at least r − 1 steps touching 1 and at least
r − 1 steps touching r.

Lemma 2.4 (Universal Cap Lemma and Inclusion–Exclusion Obstruction). Let r ≥ 4.
(a) Universal Cap (count t0last le one): In any saturated Bruhat chain v0 ⋖ v1 ⋖ · · · ⋖ vℓ
in Sr , the longest transposition t1,r occurs at most once.
(b) Inclusion–Exclusion Obstruction (no dominant chain all r): No saturated chain C in
Sr of length |C| = 2r − 4 can simultaneously have at least r − 1 steps touching position 1 and
at least r − 1 steps touching position r.
Proof. (a) At every upward Bruhat cover vs−1 ⋖ vs = vs−1 tis ,js (1 ≤ s ≤ ℓ, 1 ≤ is < js ≤ r),
vs−1 (is ) < vs−1 (js ); hence vs (1) is monotonically non-decreasing in s and vs (r) is monotonically nonincreasing in s. If t1,r occurs at step s, then vs−1 (1) < vs−1 (r), so vs (1) = vs−1 (r) > vs−1 (1) = vs (r).
For all s′ ≥ s, vs′ (1) ≥ vs (1) > vs (r) ≥ vs′ (r), so t1,r can never be an upward cover again.
(b) Every step tis ,js (1 ≤ is < js ≤ r) satisfies 1is =1 + 1js =r − 1is =1∧js =r ≤ 1. Summing over
s = 1, . . . , 2r − 4 and applying (a) gives
#{s : is = 1} + #{s : js = r} ≤ |C| + #{s : (is , js ) = (1, r)} ≤ (2r − 4) + 1 = 2r − 3,
whereas (r − 1) + (r − 1) = 2r − 2 > 2r − 3.
Theorem 2.5 (Unconditional All-n Resolution of the An–Tung–Zhang ‘If’ Direction). For every
integer n ≥ 4:
(a) Every permutation w ∈ Sn containing the pattern 4231 admits an explicit u ≤ w in Sn such
that Dw
u does not have SCNP.
(b) Dually, every permutation u ∈ Sn containing the pattern 1324 admits an explicit w ≥ u in Sn
such that Dw
u does not have SCNP.
Proof. By value-reversal symmetry v 7→ w0 v (where w0 = (n, n − 1, . . . , 1) reverses Bruhat order,
induces [u, w] ∼
= [w0 w, w0 u] preserving transposition indices (i, j) and hence mC and Dw
u , [7,
Lemma 2.1]), (b) follows immediately from (a). For (a), pick any occurrence p1 < p2 < p3 < p4 of
4231 in w (so w(p4 ) < w(p2 ) < w(p3 ) < w(p1 )), and let B := {k ∈ [p1 , p4 ] : w(p4 ) ≤ w(k) ≤ w(p1 )}
be its bounding-box closure, of size r = |B| ≥ 4. Standardizing w|B yields w̃ ∈ Sr with w̃(1) = r,
w̃(r) = 1, and an interior ascent 2 ≤ a < c ≤ r − 1 with w̃(a) < w̃(c). By Theorem 3.1 (proved
independently in Section 3), it suffices to construct ũ ≤ w̃ in Sr such that Dw̃
ũ lacks SCNP.
Step 1: Consecutive-value ascent (exists consecutive ascent). If w̃−1 (t + 1) < w̃−1 (t) held
for all t ∈ {2, . . . , r − 2}, transitivity would give w̃−1 (y) < w̃−1 (x) for all 2 ≤ x < y ≤ r − 1,
5


contradicting a < c for x = w̃(a) < w̃(c) = y. Hence there exists b ∈ {2, . . . , r − 2} with
2 ≤ i2 := w̃−1 (b) < w̃−1 (b + 1) =: i3 ≤ r − 1.
Step 2: Explicit lower permutation and exact length. Define ũ := w̃ t1,r ti2 ,i3 , so ũ(1) = 1,
ũ(r) = r, ũ(i2 ) = b + 1, ũ(i3 ) = b, and ũ(j) = w̃(j) elsewhere. Relative to the interior restriction
w̃|{2,...,r−1} , placing (r, 1) at (1, r) contributes (r − 1) + (r − 2) = 2r − 3 inversions to w̃ versus 0 to
ũ, while swapping the consecutive values (b, b + 1) at i2 < i3 adds exactly +1 inversion to ũ (every
y∈
/ {b, b + 1} preserves its relative order with both b and b + 1). Hence ℓ(w̃) − ℓ(ũ) = 2r − 4.
Step 3: Closed-form two-phase witness chains CL , CR (explicit CL CR all r).
 Left chain CL (r − 1 steps touching 1, length 2r − 4): Phase 1 (r − 1 steps, all touching
position 1): For k = 2, 3, . . . , r in order, swap position 1 (currently holding k − 1) with ũ−1 (k)
(holding k). Every step swaps consecutive values (k − 1, k), hence is a Bruhat cover; because
ũ−1 (2), . . . , ũ−1 (r) are distinct and ̸= 1, the resulting permutation vL satisfies vL (1) = r and
vL (j) = ũ(j) − 1 for 2 ≤ j ≤ r (so vL (i2 ) = b, vL (i3 ) = b − 1, vL (r) = r − 1). Phase 2
(r − 3 steps, all touching position r and avoiding 1): Walk position r downward through
(r − 2, . . . , b + 1, b − 1, . . . , 1) (skipping b, already at i2 ): first swap vL−1 (t) with r for t =
r − 2, . . . , b + 1 (this subloop is empty when b = r − 2), reaching vM with vM (r) = b + 1
and vM (i3 ) = b − 1; next execute the single jump cover (i3 , r) carrying (b − 1, b + 1) (valid
because the sole intermediate value b sits at i2 < i3 , outside (i3 , r)); finally swap with r for
t = b − 2, . . . , 1 (empty when b = 2), arriving identically at w̃.
 Right chain CR (r − 1 steps touching r, length 2r − 4): Phase 1 (r − 1 steps, all touching
position r): For k = r − 1, r − 2, . . . , 1 in order, swap ũ−1 (k) with position r (consecutive
values (k, k + 1)), reaching vR (r) = 1 and vR (j) = ũ(j) + 1 for 1 ≤ j ≤ r − 1 (so vR (1) = 2,
vR (i2 ) = b + 2, vR (i3 ) = b + 1). Phase 2 (r − 3 steps, all touching position 1 and avoiding r):
Walk position 1 upward through (3, . . . , b, b + 2, . . . , r) (skipping b + 1, already at i3 ): swap
consecutively for t = 3, . . . , b (empty when b = 2), execute the single jump cover (1, i2 ) carrying
(b, b + 2) (valid because b + 1 sits at i3 > i2 , outside (1, i2 )), and swap consecutively for
t = b + 3, . . . , r (empty when b = r − 2), arriving identically at w̃.
in (W ) = r − 3) and C
Because CL attains max α1 = r − 1 (gC
R
R attains max αr−1 = r − 1
L
in
in (W ) ≤ r − 3 and
(gCR (WL ) = r − 3), any dominant chain C ∈ [ũ, w̃] would satisfy both gC
R
in
gC (WL ) ≤ r − 3, contradicting Lemma 2.4(b) (formalized directly on monomial supports in Lean 4
as atz if direction scnp all r).

r−3 steps
touching r
(jump (i3 , r))

w̃ (w̃(1) = r, w̃(r) = 1)

r−3 steps
touching 1
(jump (1, i2 ))

Gap-splitting stretch: u(k) ≤ w(k) and ũ(k) ≤ w̃(k)
active prefix

vL
vL (1) = r

r−1 steps
touching 1

Cap: #{t1,r } ≤ 1
(r−1) + (r−1) > 2r−3

ũ = w̃ t1,r ti2 ,i3

vR
vR (r) = 1

r−1 steps
touching r

k frozen exterior values

last active pos

t1,3 / t2,4 (span 2)

Competing step t2, k+4 / t3, k+5 (span k+2)
Lower jump = 1, upper jump = k+1 =⇒ Ej = 0 (∀ j ≥ 1) and ℓ∞ > k

Figure 1: Left: Closed-form two-phase witness chains CL , CR in [ũ, w̃] ⊂ Sr of exact length
2r − 4 proving Theorem 2.5 for all r ≥ 4. Right: Bounding-box-closed gap-splitting stretch
(Theorem 5.1(a)–(b)), where k frozen exterior values force asymmetric endpoint jumps (1, k + 1),
refuting every rigid ±j-shift (j ≥ 1) and every ℓ∞ -radius-≤ k shift simultaneously.

6


3

Universal Frozen-Background, Gap-Splitting, and Dominance
Invariance

Recall that for α ∈ Sp and β ∈ Sq , their direct sum α ⊕ β ∈ Sp+q is defined by (α ⊕ β)(i) = α(i)
for 1 ≤ i ≤ p and (α ⊕ β)(p + j) = p + β(j) for 1 ≤ j ≤ q; we write δc := (c, c − 1, . . . , 1) ∈ Sc for
the reverse permutation of length c. A permutation is layered if it is a direct sum δc1 ⊕ · · · ⊕ δct of
decreasing blocks.
Theorem 3.1 (Universal Frozen-Background, Gap-Splitting, and Dominance Invariance). Let
w ∈ Sn , and let B = {k1 < k2 < · · · < kr } ⊆ [n] be a nonempty (r ≥ 1) bounding-boxclosed subset for w: whenever k ∈ [k1 , kr ] and vmin ≤ w(k) ≤ vmax (where vmin := minj∈B w(j),
vmax := maxj∈B w(j)), we have k ∈ B. Let w0 ∈ Sr be the standardization of (w(k1 ), . . . , w(kr )).
For any u0 ≤ w0 in Sr , define u ∈ Sn by freezing u(j) := w(j) for j ∈
/ B and permuting
{w(k) : k ∈ B} according to u0 . Then:
(a) u ≤ w, and every π ∈ [u, w] satisfies π(j) = w(j) for all j ∈
/ B.
∼

→ [u0 , w0 ] mapping
(b) Restriction and standardization on B is a poset isomorphism Φ : [u, w] −
each cover tka ,kb to ta,b (frozen background cover iff).
Pkm+1 −1
xc (1 ≤ m ≤ r −1), every chain C ∈ [u, w]
(c) Under the gap-splitting substitution ym := c=k
m
corresponding to C0 ∈ [u0 , w0 ] satisfies mC (x1 , . . . , xn−1 ) = mC0 (y1 , . . . , yr−1 ) and Dw
u (x) =
w
0
Du0 (y).
(d) Strong Dominance Invariance and Badness Inheritance (gap splitting dominance
iff, gap splitting preserves non scnp): For any two chains C, C ′ ∈ [u, w] corresponding
to C0 , C0′ ∈ [u0 , w0 ],
supp(mC ′ ) ⊆ supp(mC ) ⇐⇒ supp(mC0′ ) ⊆ supp(mC0 ).
Hence Φ induces a bijection between the Pareto-maximal support classes (and competing
chains) of [u, w] and [u0 , w0 ]; in particular, (u, w) is bad iff (u0 , w0 ) is bad, and inserting any
exterior/boundary element (p, v) (p ∈ {1, m + 1} or v ∈ {1, m + 1}) into any bad w0 ∈ Sm
preserves badness unconditionally.
(e) Minimal-box layered interior: Choosing a 4231-occurrence in w that minimizes the
bounding-box size r = |B| forces the standardized interior π ∈ Sr−2 (obtained by standardizing
(w(k2 ), . . . , w(kr−1 ))) to avoid both 231 and 312, hence to be a layered permutation π =
δc1 ⊕ · · · ⊕ δct (t ≥ 2).
Proof. (a) Any sequence of upward transpositions from u0 to w0 lifts to upward transpositions on
B from u to w, so u ≤ w. Recall the Bruhat tableau criterion [2, Theorem 2.6.3]: α ≤ β in Sn iff for
every 1 ≤ i ≤ n and 1 ≤ y ≤ n, the prefix count Rα (i, y) := |{t ≤ i : α(t) ≥ y}| satisfies Rα (i, y) ≤
Rβ (i, y) (equivalently, sorted prefixes {α(1), . . . , α(i)}sort ≤ {β(1), . . . , β(i)}sort componentwise).
Since u(t) = w(t) for all t < k1 , induction on i = 1, . . . , k1 − 1 forces {π(1), . . . , π(i)}sort =
{w(1), . . . , w(i)}sort and hence π(i) = w(i) for all i < k1 ; symmetrically (considering suffixes),
π(i) = w(i) for all i > kr . For every j ∈ (k1 , kr ) \ B, bounding-box closure implies w(j) < vmin or
w(j) > vmax . Since inversion is a Bruhat automorphism (u−1 ≤ π −1 ≤ w−1 ) and u−1 (y) = w−1 (y)
for all y < vmin and all y > vmax , the exact same prefix/suffix argument applied to [u−1 , w−1 ]
forces π −1 (y) = w−1 (y) for all such y, hence π(j) = w(j) for all j ∈
/ B.
(b) Let F := {π ∈ Sn : π(j) = w(j) ∀ j ∈
/ B}. By (a), [u, w] ⊆ F, and standardization on
B gives a bijection Φ : F → Sr . For any π, σ ∈ F, let π0 = Φ(π) and σ0 = Φ(σ), and write
v1 < v2 < · · · < vr for the sorted values {w(k) : k ∈ B} (so v1 = vmin , vr = vmax ). Because π and
σ agree on all j ∈
/ B, for any 1 ≤ i ≤ n and 1 ≤ y ≤ n the difference Rσ (i, y) − Rπ (i, y) depends

7


only on positions ka ∈ B with ka ≤ i and values vm ≥ y: letting a∗ (i) := max{a : ka ≤ i} (or 0)
and m∗ (y) := min{m : vm ≥ y} (or r + 1), we have identically
Rσ (i, y) − Rπ (i, y) = Rσ0 (a∗ (i), m∗ (y)) − Rπ0 (a∗ (i), m∗ (y)).
Since (a∗ (i), m∗ (y)) ranges over all pairs in {1, . . . , r}2 (realized at i = ka , y = vm ), π ≤ σ
∼
in Sn holds iff π0 ≤ σ0 in Sr . Thus Φ restricts to a poset isomorphism [u, w] −
→ [u0 , w0 ].
Moreover, for any 1 ≤ a < b ≤ r and π ∈ [u, w], every exterior position c ∈ (ka , kb ) \ B satisfies
π(c) = w(c) ∈
/ [vmin , vmax ], so π(c) can never lie strictly between π(ka ) and π(kb ); thus (ka , kb ) is a
cover of π in Sn iff (a, b) is a cover of π0 in Sr (frozen background cover iff).
(c) Under Φ, each cover step tka ,kb of C ∈ [u, w] carries the linear factor
kX
b −1
c=ka

xc =

b−1 km+1
X
X−1
m=a c=km

xc =

b−1
X

ym ,

m=a

w0
so mC (x) = mC0 (y) and Dw
u (x) = Du0 (y).
(d) Let [p, q] ⊆ [1, n − 1] be any contiguous ambient window, and define a(p) := min{m ∈
[r − 1] : km ≥ p} (or r if none) and b(q) := max{m ∈ [r − 1] : km+1 − 1 ≤ q} (or 0 if none). Because
k1 < · · · < kr is strictly increasing, for every embedded step (ka , kb ) (1 ≤ a < b ≤ r) we have

[ka , kb − 1] ⊆ [p, q] ⇐⇒ p ≤ ka and kb − 1 ≤ q ⇐⇒ a(p) ≤ a and b − 1 ≤ b(q).
in ([p, q]) = g in ([a(p), b(q)]) whenever a(p) ≤ b(q), and g in ([p, q]) = 0 whenever a(p) > b(q)
Hence gC
C0
C
(gap splitting window reduction). Conversely, for every base window [a0 , b0 ] ⊆ [1, r − 1],
in ([k , k
in
choosing [p, q] = [ka0 , kb0 +1 − 1] yields gC
a0 b0 +1 − 1]) = gC0 ([a0 , b0 ]) (gap splitting window
embedding). By Theorem 2.2(b), supp(mC ′ ) ⊆ supp(mC ) holds iff supp(mC0′ ) ⊆ supp(mC0 )
(gap splitting dominance iff). Independently, because the variable blocks {xc : km ≤ c <
km+1 } are pairwise disjoint and every mC0 (y) has positive coefficients, the substitution ym =
Pkm+1 −1
xc is block-wise cancellation-free, and specializing xkm 7→ zm (1 ≤ m ≤ r − 1) and
c=km
xc 7→ 0 elsewhere recovers mC0 (z) directly (gap splitting preserves non scnp). Finally, for any
boundary insertion (p, v) (p ∈ {1, m + 1} or v ∈ {1, m + 1}) into w0 ∈ Sm , the m original indices
form a bounding-box-closed subset B.
(e) Let B = {k1 < · · · < kr } be the bounding-box closure of a 4231-occurrence in w minimizing
r = |B|, with standardization w̃ ∈ Sr (w̃(1) = r, w̃(r) = 1) and standardized interior π ∈ Sr−2
defined by π(t) := w̃(t + 1) − 1 for 1 ≤ t ≤ r − 2. If π contained 231 at positions 1 ≤ s1 <
s2 < s3 ≤ r − 2 (so π(s3 ) < π(s1 ) < π(s2 )), then positions (1, s1 + 1, s2 + 1, s3 + 1) of w̃
would form a 4231-occurrence whose corresponding positions (k1 , ks1 +1 , ks2 +1 , ks3 +1 ) in w lie
inside [k1 , ks3 +1 ] ⊊ [k1 , kr ] with value range [w(ks3 +1 ), w(k1 )] ⊊ [w(kr ), w(k1 )]; by bounding-box
closure of B, its bounding-box closure in w is a proper subset of B (omitting kr ), contradicting
minimality of r. Symmetrically, a 312-occurrence in π at (s1 , s2 , s3 ) yields a 4231-occurrence at
(ks1 +1 , ks2 +1 , ks3 +1 , kr ) whose bounding-box closure in w omits k1 , again contradicting minimality.
Permutations avoiding {231, 312} are precisely layered permutations δc1 ⊕ · · · ⊕ δct [8], and t ≥ 2
since π has an ascent.

Remark 3.2 (Honest Scope Boundary for Interior Insertions). Theorem 3.1 settles pattern inheritance unconditionally for all bounding-box-closed embeddings (all exterior/boundary insertions)
of any bad pattern, while Theorem 2.5 settles all embeddings (interior and exterior) of 4231 and
1324. General interior insertions (2 ≤ p ≤ m and 2 ≤ v ≤ m) into the seven non-4231 minimal bad
patterns of [7, Table 2] remain open in full generality, though exhaustive computation confirms
25/25 lifts of (1324, 4231) in S5 and 49/49 lifts of Shah’s (214365, 541632) in S7 (32 with ∆ℓ = 0,
13 with ∆ℓ = 2, 4 with ∆ℓ = 4; zero failures, Check 3).

8


4

Complete Negative Resolution of Shah’s Open Problem 3

Shah’s Open Problem 3 (open:slides, [7]) asks whether every bad pair (u, w) admits two competing
Pareto-maximal-support chains (belonging to distinct minimal g in -classes) differing by a slide
moving the first cover step to the end [7, Lemma 4.2]. To eliminate all ambiguity in pair counting,
we fix the following exact convention.
Definition 4.1 (Ordered-Pair Slide and Shift Metrics). Let [u, w] ⊆ Sn be a bad Bruhat interval,
and let P(u, w) be the set of all ordered pairs (C1 , C2 ) of competing chains belonging to distinct
in ̸= g in ). For each chain C of length ℓ, let
Pareto-minimal interior window-vector classes (gC
C2
1

vsC (s) ∈ [n]
denote
the
unordered
pair
of
values
swapped
at step s (1 ≤ s ≤ ℓ). Define the counts
2
over (C1 , C2 ) ∈ P(u, w):
 A (directed exact slide): C1 [2..ℓ] = C2 [1..ℓ − 1];
 B (directed reordered-tail boundary slide): C1 [2..ℓ] and C2 [1..ℓ − 1] have identical step multisets
and vsC1 (1) = vsC2 (ℓ);
 C (directed boundary value-swap match): vsC1 (1) = vsC2 (ℓ) (ignoring all other steps);
 D (arbitrary-position value-swap slide): step multisets differ in exactly one transposition each,
mset(C1 ) \ mset(C2 ) = {s1 } and mset(C2 ) \ mset(C1 ) = {s2 }, and some occurrence of s1 in C1
swaps the same unordered value pair as some occurrence of s2 in C2 ;
 Ej (rigid ±j-shift, j ≥ 1; j = 1 is [7, Lemma 4.1]): step multisets differ in one transposition
each, (a1 , b1 ) ↔ (a2 , b2 ), satisfying (a1 , b1 ) = (a2 + j, b2 + j) or (a2 , b2 ) = (a1 + j, b1 + j).

Note that A ≤ B ≤ C (directed predicates), whereas D and Ej are symmetric on ordered
pairs (C1 , C2 ) (hence always even integers, twice the unordered-pair count). For any single-step
multiset difference (a1 , b1 ) ↔ (a2 , b2 ), we also record the minimum ℓ∞ endpoint jump ∆∞ :=
min max(|a1 − a2 |, |b1 − b2 |).
Example 4.2 (Hand-Checkable Baseline: [1324, 4231] in S4 ). Among all 24 saturated chains of
[1324, 4231], exactly 4 chains are undominated (each attaining 5 of the 6 support monomials of
in
D4231
1324 ), forming 2 Pareto-minimal g -classes:
Class L :

L1 = ((1, 3), (1, 2), (1, 4), (3, 4)),

L2 = ((3, 4), (1, 4), (1, 2), (1, 3)),

Class R :

R1 = ((2, 4), (3, 4), (1, 4), (1, 2)),

R2 = ((1, 2), (1, 4), (3, 4), (2, 4)),

in = (1, 1, 4, 0, 2, 1) on windows ([1, 1], [1, 2], [1, 3], [2, 2], [2, 3], [3, 3]).
with gLin = (1, 2, 4, 0, 1, 1) and gR
Across the |P| = 2 · 2 + 2 · 2 = 8 ordered pairs between Class L and Class R:

 A = 2: precisely (L1 , R2 ) and (R1 , L2 ) satisfy C1 [2..4] = C2 [1..3];
 B = 2: the same 2 ordered pairs (since vsL1 (1) = {1, 2} = vsR2 (4) and vsR1 (1) = {3, 4} =
vsL2 (4));
 C = 4: (L1 , R2 ), (R1 , L2 ), (L2 , R1 ) (sharing {2, 4}), and (R2 , L1 ) (sharing {1, 3});
 D = 4: the step-multiset difference is identically (1, 3) ↔ (2, 4), sharing a value swap on the 4
ordered pairs {(L1 , R2 ), (R2 , L1 ), (R1 , L2 ), (L2 , R1 )};
 E1 = 8 (all 8 ordered pairs differ by (1, 3) ↔ (2, 4), a ±1-shift with ∆∞ = 1).

These exact counts (24, 2, 4, 2, 2, 4, 4, 8) are kernel-verified in Lean 4 as cert 1324 4231 baseline.
Theorem 4.3 (Complete Negative Resolution of Open Problem 3 in S5 and S6 ). Slides and
±1-shifts are not general for non-SCNP Bruhat intervals:

9


(a) Unconditional S4 and S5 censuses: Over all 213 Bruhat intervals in S4 , [1324, 4231]
is the unique bad pair. Over all 3,781 Bruhat intervals in S5 (enumerating all 120 × 120
pairs without restriction on length or pattern avoidance, and cross-checking exact monomial
in on all 77 bad pairs), there are exactly 77 bad pairs across
supports supp(mC ) against gC
17 bad tops (all containing 4231) and 17 bad bottoms (all containing 1324), with minimum
length 4. Of these 77 bad pairs:
 14 have zero exact slides (A = B = 0);
 8 satisfy the far stronger obstruction A = B = C = 0 (4 of length 6: 21435 ≤ 45231,
14235 ≤ 52431, 13425 ≤ 53241, 13254 ≤ 53412, each having 648 chains and 12 competing
chains across 2 classes; and 4 of length 7);
 0 have D = 0;
 24 have zero ±1-shifts (E1 = 0, starting at the length-4 Boolean cube 13254 ≤ 42351 with
16 vertices, 24 chains, 4 competing chains, A = 2, E1 = 0, ∆∞ = 2).

(b) Refutation on Shah’s own counterexample (214365 ≤ 541632 in S6 ): The interval
[214365, 541632] has 80 vertices, 260 covers, 2,688 saturated chains, 81 support monomials
(maximum single chain 73), 6 Pareto-maximal classes, 22 competing chains, and 370 ordered
competing pairs, with exact metrics A = B = D = 0, C = 16, and E1 = 154: not even
an arbitrary-position single-value-swap reinsertion connects two competing chains of distinct
classes.
Proof. On 21435 ≤ 45231, the 12 competing chains partition into Class 0 (10 chains, first valueswap set {(1, 4), (2, 3), (4, 5)}, last value-swap set {(1, 2), (2, 5), (3, 4)}) and Class 1 (2 chains:
((1, 4), (2, 4), (2, 3), (2, 5), (1, 5), (4, 5)) and ((4, 5), (1, 5), (2, 5), (2, 3), (2, 4), (1, 4)), with first valueswap set {(2, 3), (3, 5)} and last value-swap set {(1, 3), (3, 4)}). Since {(1, 4), (2, 3), (4, 5)} ∩
{(1, 3), (3, 4)} = ∅ and {(2, 3), (3, 5)} ∩ {(1, 2), (2, 5), (3, 4)} = ∅, no ordered pair across distinct classes satisfies vsC1 (1) = vsC2 (6), proving A = B = C = 0 directly (kernel-verified in
Lean 4 as cert refute open problem 3 s5 with exact counts (648, 2, 12, 0, 0, 0, 20, 40); similarly
13254 ≤ 42351 is kernel-verified as cert refute pm1 shift length4). The unconditional S4 (213
intervals) and S5 (3,781 intervals) censuses and complete audit of 214365 ≤ 541632 are verified
deterministically in Check 4 and summarized in Table 1 and Figure 2.
(a) Unconditional 5 Bad-Pair Breakdown
All metrics > 0
(slides & ±1-shifts)

(b) Exact Ordered Slide/Shift Obstruction Matrix (Red = Zero)
1324 ≤ 4231 (4)

2

2

4

4

8 (j = 1)

1

13254 ≤ 42351 (5)

2

2

4

4

0

2 ( > 1)

21435 ≤ 45231 (5)

0

0

0

20

40 (j = 1)

1

214365 ≤ 541632 (6)

0

0

16

0

154 (j = 1)

1

u (k) ≤ w (k) (k + 4)

2

2

4

4

0

k+1

(k + 5)

0

0

0

20

0

k+1

(2k + 6)

0

0

16

0

0

k+1

A
Exact

B
Reord.

C
End VS

D
Any VS

E∀j ≥ 1
Shift

Min ℓ∞
Jump

39

E₁ = 0 only
(zero ±1-shifts)

24

A = B = 0, C > 0
(zero slides)

6

(k)

A=B=C=0
(disjoint end swaps)

ũ

≤ w̃

(k)

≤ ŵ

(k)

8
û
0

10

20

30

(k)

40

Number of bad Bruhat intervals in 5 (total 77 / 3,781)

Figure 2: (a) Exact breakdown of all 77 bad Bruhat intervals in the unconditional S5 census
(3,781 intervals total, zero skipped). (b) Exact ordered-pair slide/shift obstruction matrix across
canonical finite intervals and the three infinite families of Theorem 5.1, showing red cells where
each metric vanishes (or where ∆∞ = k + 1 > k).

10


Table 1: Exact ordered-pair audit of slide/shift metrics across competing pairs of distinct Paretominimal g in -classes (Theorems 4.3–5.1, Check 4 & Check 6).
Metric / Structure

1324 ≤ 4231
(S4 )

13254 ≤ 42351
(S5 )

21435 ≤ 45231
(S5 )

214365 ≤ 541632
(S6 )

ũ(k) ≤ w̃(k)
(Sk+5 , k ≥ 1)

û(k) ≤ ŵ(k)
(S2k+6 , k ≥ 1)

Chains / classes / comp.
Total ordered pairs |P|
A (directed exact slide)
B (reordered-tail slide)
C (boundary val-swap)
D (any-pos val-swap)
Ej (rigid ±j-shift)
Min ℓ∞ jump ∆∞

24 / 2 / 4
8
2
2
4
4
8 (j=1)
1

24 / 2 / 4
8
2
2
4
4
0 (∀j≥1)
2

648 / 2 / 12
40
0
0
0
20
40 (j=1)
1

2,688 / 6 / 22
370
0
0
16
0
154 (j=1)
1

648 / 2 / 12
40
0
0
0
20
0 (∀j≥1)
k+1

2,688 / 6 / 22
370
0
0
16
0
0 (∀j≥1)
k+1

5

Infinite Simultaneous Non-Slide and Arbitrary-Shift Families

Combining Theorem 3.1(a)–(d) (Strong Dominance Invariance under arbitrary bounding-box-closed
gap-splitting) with Theorem 4.3 upgrades the finite counterexamples into three unconditional
infinite obstruction families across all ranks and all shift radii k ≥ 1.
Theorem 5.1 (Infinite Simultaneous Non-Slide and Arbitrary-k Shift-Obstruction Families).
(a) All-n ≥ 5 non-slide family (A = B = C = 0) and all-k ≥ 1 simultaneous non-slide +
arbitrary-shift family: For every n ≥ 5, the exterior tail lift
un := (2, 1, 4, 3, 5, 6, . . . , n) ≤ (4, 5, 2, 3, 1, 6, . . . , n) =: wn

in Sn

has exact poset [un , wn ] ∼
= [21435, 45231] (648 chains, 2 classes, 12 competing chains) and
satisfies A = B = C = 0. Moreover, for every k ≥ 1, inserting k frozen exterior values
6, . . . , k + 5 in gap 4 yields
ũ(k) := (2, 1, 4, 3, 6, . . . , k + 5, 5) ≤ (4, 5, 2, 3, 6, . . . , k + 5, 1) =: w̃(k)

in Sk+5 ,

which simultaneously satisfies A = B = C = 0, Ej = 0 for every integer j ≥ 1, and
∆∞ = k + 1 > k (zero independent endpoint shifts of ℓ∞ -radius ≤ k).
(b) Minimal length-4 Boolean-cube arbitrary-shift family (u(k) ≤ w(k) in Sk+4 ): For
every k ≥ 1, inserting k frozen exterior values 5, . . . , k + 4 in gap 3 of 1324 ≤ 4231 yields
u(k) := (1, 3, 2, 5, . . . , k + 4, 4) ≤ (4, 2, 3, 5, . . . , k + 4, 1) =: w(k)

in Sk+4 ,

with exact poset [u(k) , w(k) ] ∼
= [1324, 4231] (16 vertices, 32 covers, 24 chains, 2 classes, 4
competing chains), Ej = 0 for every j ≥ 1, and ∆∞ = k + 1 > k (span jump = k).
(c) Double-gap stretched Shah family (û(k) ≤ ŵ(k) in S2k+6 ): For every k ≥ 1, inserting k
frozen exterior values 7, . . . , k + 6 in gap 1 and k frozen exterior values k + 7, . . . , 2k + 6 in
gap 2 of 214365 ≤ 541632 yields
û(k) := (2, 7, . . . , k+6, 1, k+7, . . . , 2k+6, 4, 3, 6, 5),
ŵ(k) := (5, 7, . . . , k+6, 4, k+7, . . . , 2k+6, 1, 6, 3, 2),
with û(k) ≤ ŵ(k) and exact poset [û(k) , ŵ(k) ] ∼
= [214365, 541632] (80 vertices, 260 covers, 2,688
chains, 6 classes, 22 competing chains), satisfying simultaneously A = B = D = 0, Ej = 0
for every j ≥ 1, and ∆∞ = k + 1 > k.
Proof. In all three parts, the active index set B holds the smallest r values {1, . . . , r} while every
exterior index j ∈
/ B holds a value > r = vmax . Hence B is bounding-box-closed for the top
11


permutation. By Theorem 3.1(a)–(d), the poset isomorphism Φ maps every cover tka ,kb to ta,b
preserving every unordered value swap identically, and Strong Dominance Invariance (gap
splitting dominance iff) guarantees that the Pareto-maximal support classes and competing
chains biject verbatim with the base interval. Consequently, A, B, C, and D are invariant under Φ.
(a) For un ≤ wn , B = {1, 2, 3, 4, 5} gives A = B = C = 0 identically (cert s6 exterior lift
non slide). For ũ(k) ≤ w̃(k) , B = {1, 2, 3, 4, k + 5}. In [21435, 45231], every single-step multiset
difference across the two classes is t2,4 ↔ t3,5 (verified in Check 4). Under a 7→ ka , this lifts to
t2,4 ↔ t3,k+5 , whose endpoint jumps are 3−2 = 1 and (k+5)−4 = k+1 ≥ 2. Since 1 ̸= k+1, no rigid
shift (a2 , b2 ) = (a1 ±j, b1 ±j) exists for any j ≥ 1, and ∆∞ = max(1, k+1) = k+1 > k (stretched
nonslide all k obstruction, kernel-certified at k = 1 in cert stretched nonslide k1).
(b) Here B = {1, 2, 3, k+4}. By Example 4.2, the sole single-step competing difference t1,3 ↔ t2,4
of [1324, 4231] lifts to t1,3 ↔ t2,k+4 , with lower jump 2 − 1 = 1, upper jump (k + 4) − 3 = k + 1, and
span jump k. Hence Ej = 0 for all j ≥ 1 and ∆∞ = k + 1 > k (arbitrary k shift obstruction
all k, kernel-certified at k = 2, 3 in cert k2 k3 stretched cubes).
(c) Here B = {1, k + 2, 2k + 3, 2k + 4, 2k + 5, 2k + 6}. In [214365, 541632], the competing
single-step multiset differences are precisely the three unordered pairs t1,4 ↔ t2,5 , t1,5 ↔ t2,6 , and
t2,5 ↔ t3,6 (Check 4). Under a 7→ ka , they lift to t1,2k+4 ↔ tk+2,2k+5 , t1,2k+5 ↔ tk+2,2k+6 , and
tk+2,2k+5 ↔ t2k+3,2k+6 , each having lower jump k + 1 and upper jump 1. Hence Ej = 0 for every
j ≥ 1 and ∆∞ = k + 1 > k, while A = B = D = 0 is inherited from [214365, 541632] (stretched
shah all k obstruction).

6

Machine Verification, Exact Scope, and Archival Reproducibility

All formal, algebraic, and computational artifacts for this v2 release are permanently archived
in the public AIRR bundle at https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/
(version identifier arr:version:aeb9378c-d5c8-4d38-9330-f92f968eda17):
(1) Standalone zero-dependency Lean 4.36.0 (lean/ScnpPatternSlidesSharp.lean):
Compiles cleanly under lean -DwarningAsError=true with exit code 0, zero sorry, zero
Classical.choice, zero native decide, and zero custom axioms across all 36 exported
theorems (Table 2; complete #print axioms log in data/lean axioms audit.txt). To be
completely explicit about formalization scope: Lean 4 certifies the chain-support dominance
direction, interval-component reduction, Pareto-DP monotonicity, the Universal Cap and direct monomial-support all-r ≥ 4 An–Tung–Zhang ‘if’ theorem (atz if direction scnp all
r), gap-splitting non-SCNP and strong dominance invariance (gap splitting dominance
iff), the bounding-box-closed cover bijection (frozen background cover iff), all three
all-k/all-j shift-obstruction lemmas, and 8 kernel-decided interval certificates. Hall’s matching
converse (Theorem 2.2(a)), the Bruhat-tableau exterior freezing argument (Theorem 3.1(a)),
minimal-box layeredness (Theorem 3.1(e)), and the full S4 /S5 /S6 /S7 censuses are proved in
prose and/or checked by the exact Python verifier.
(2) AST-audited zero-float Python verifier (src/verify scnp pattern slides sharp.py):
Pure Python standard library with automated AST self-audit confirming float consts = 0,
float calls = 0, and div ops = 0. Running pytest tests/test scnp pattern slides
sharp.py passes 6/6 tests (including unconditional S4 /S5 censuses and exact monomialsupport cross-checks) and seals all verification suites into data/scnp pattern slides sharp
certs.json with canonical SHA-256 digest
ead8a39ba14d42be27542f60c8d9cfae183c94fcf4cd35086c376279bd582ad3.

12


Table 2: Summary of the 36 exported theorems in lean/ScnpPatternSlidesSharp.lean
(lean -DwarningAsError=true, exit 0, zero sorry, zero Classical.choice; full log in data/
lean axioms audit.txt).
Lean Theorem Group / Identifiers (36 Total)

Mathematical Statement Certified

Axioms Used

swapAt zero ge, swapAt last le, no t0last when ge,
count t0last le one, incl excl ends, no dominant chain all r

Monotonicity of endpoints, Universal Cap (t1,r occurs ≤ 1 time),
inclusion–exclusion obstruction for length 2r − 4 (Lemma 2.4)

[propext, Quot.sound]

supp sum ge gInWin, supp attains gInWin,
supp inclusion implies gInWin le, gInWin append,
pareto dp monotone, gInWin WR eq gLeftMissing,
gInWin WL eq gRightMissing, max boundary deg le,
interval in separated comps iff, interval dominance implies subset dominance

Exact InChainSupp window lower bound & attainment,
TRUE dominance direction, exact additivity & Pareto-DP monotonicity,
boundary-degree bridge, separated interval-component reduction
for arbitrary non-contiguous subsets W (Theorem 2.2)

[propext, Quot.sound]
(gInWin append, pareto dp:
[propext]; interval dom:
0 axioms)

exists consecutive ascent, explicit CL CR all r,
atz if direction all r, atz if direction scnp all r

Interior consecutive-value ascent, closed-form CL , CR (∀r ≥ 4),
direct monomial-support non-SCNP Theorem 2.5 (∀r ≥ 4)

[propext, Quot.sound]

gap splitting preserves non scnp
gap splitting window embedding, gap splitting window reduction,
gap splitting dominance iff, frozen background cover iff

Abstract gap-splitting non-SCNP inheritance (Theorem 3.1(d))
Exact ambient-to-base window reduction, Strong Dominance Invariance,
and bounding-box-closed cover bijection (Theorem 3.1(b),(d))

None (0 axioms)
[propext, Quot.sound]

arbitrary k shift obstruction all k, stretched nonslide all k obstruction,
stretched shah all k obstruction

All-k ≥ 1, all-j ≥ 1, and ℓ∞ -radius-≤ k shift obstructions
for u(k) ≤ w(k) , ũ(k) ≤ w̃(k) , û(k) ≤ ŵ(k) (Theorem 5.1)

[propext, Quot.sound]

cert 123 321 scnp, cert 1324 4231 baseline,
cert refute open problem 3 s5, cert refute pm1 shift length4,
cert shah thm1 witnesses, cert k2 k3 stretched cubes,
cert s6 exterior lift non slide, cert stretched nonslide k1

Kernel-decided interval summaries (decide) for [123, 321],
[1324, 4231], [21435, 45231], [13254, 42351], [214365, 541632],
stretched cubes (k = 2, 3), n = 6 non-slide lift, and k = 1 simultaneous
non-slide + non-shift lift [214365, 452361] (Theorems 4.3–5.1)

[propext]

7

Open Frontier

Two sharp open questions remain beyond Theorems 2.2–5.1:
(i) Interior pattern inheritance for non-4231 minimal bad patterns: Extending Theorem 3.1 to arbitrary interior insertions into the seven non-4231 minimal bad patterns of [7,
Table 2] (e.g. 541632, where all 49/49 lifts into S7 are bad in Check 3).
(ii) Universal structural certificate replacing slides: Since neither exact slides (A), reorderedtail slides (B), boundary value-swap matches (C), arbitrary-position value-swap slides (D),
rigid ±j-shifts (Ej , ∀ j ≥ 1), nor ℓ∞ -bounded endpoint shifts (∆∞ ≤ k) are general, identifying
a canonical poset-theoretic certificate characterizing all non-SCNP intervals [u, w] remains
open.

References
[1] Serena An, Katherine Tung, and Yuchong Zhang. Newton polytopes of dual Schubert polynomials. Algebraic Combinatorics, 8(6), 2025. arXiv:2411.16654.
[2] Anders Björner and Francesco Brenti. Combinatorics of Coxeter Groups, volume 231 of
Graduate Texts in Mathematics. Springer, New York, 2005.
[3] Alex Fink, Karola Mészáros, and Avery St. Dizier. Schubert polynomials as integer point
transforms of generalized permutahedra. Advances in Mathematics, 332:465–475, 2018.
[4] Philip Hall. On representatives of subsets. Journal of the London Mathematical Society,
s1-10(1):26–30, 1935.
[5] Cara Monical, Neriman Tokcan, and Alexander Yong. Newton polytopes in algebraic combinatorics. Selecta Mathematica, 25(5):Article 66, 2019.
[6] Alexander Postnikov. Permutohedra, associahedra, and beyond. International Mathematics
Research Notices, 2009(6):1026–1106, 2009.
[7] Kian C. Shah. A counterexample to the conjecture on single-chain Newton polytopes of
Postnikov–Stanley polynomials. arXiv:2611.37903v1 [math.CO], 2026.
[8] Richard P. Stanley. Enumerative Combinatorics, Volume 1. Cambridge University Press,
Cambridge, 2nd edition, 2012.

13
