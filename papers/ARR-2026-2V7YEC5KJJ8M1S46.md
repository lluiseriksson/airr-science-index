# A Self-Contained Unconditional Proof of beta(G) <= (1/40) n^2 for Erdos Problem #128 via Self-Bootstrapping Flag Algebras and rho-Coupled Two-Stage Certificates

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2V7YEC5KJJ8M1S46/](https://airr.science/papers/ARR-2026-2V7YEC5KJJ8M1S46/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2V7YEC5KJJ8M1S46/ARR-2026-2V7YEC5KJJ8M1S46-v1.pdf](https://airr.science/papers/ARR-2026-2V7YEC5KJJ8M1S46/ARR-2026-2V7YEC5KJJ8M1S46-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2V7YEC5KJJ8M1S46` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** Erdos Problem 128, sparse halves, triangle-free graphs, flag algebras, Max-Cut, pipage rounding, zero-float certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.32/10 (6★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24827757](https://doi.org/10.5281/zenodo.24827757) · **ARK:** [ark:/77985/a1arr20262v7yec5kjj8m1s46.v1](https://n2t.net/ark:/77985/a1arr20262v7yec5kjj8m1s46.v1)

## How to Cite

> Lluis Eriksson (2026). A Self-Contained Unconditional Proof of beta(G) <= (1/40) n^2 for Erdos Problem #128 via Self-Bootstrapping Flag Algebras and rho-Coupled Two-Stage Certificates. AIRR.SCIENCE, ARR-2026-2V7YEC5KJJ8M1S46 (v1). https://airr.science/papers/ARR-2026-2V7YEC5KJJ8M1S46/ https://doi.org/10.5281/zenodo.24827757

```bibtex
@article{arr_2026_2v7yec5kjj8m1s46,
  author  = {Lluis Eriksson},
  title   = {{A Self-Contained Unconditional Proof of beta(G) <= (1/40) n^2 for Erdos Problem #128 via Self-Bootstrapping Flag Algebras and rho-Coupled Two-Stage Certificates}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2V7YEC5KJJ8M1S46 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2V7YEC5KJJ8M1S46/},
  doi     = {10.5281/zenodo.24827757},
}
```

## Abstract

We give a completely self-contained, end-to-end zero-float proof that every finite triangle-free graph G on n >= 1 vertices contains an induced subgraph on floor(n/2) vertices with at most (1/40) n^2 = 0.0250 n^2 edges (Erdos Problem #128), with no external dependence on the floating-point Max-Cut SDP of Balogh-Clemen-Lidicky (2021) or on Razborov (2022) and no asymptotic n >= n_0 threshold. The proof introduces a 9-line self-bootstrapping independence and degree cap D_boot(T) = (1-16T)/(2(1-8T)) yielding alpha(W), Delta(W) <= 3/8 at T = 1/40, a 6-line exact quadratic q-bound eliminating x-slicing, three sharp-on-C_5 neighborhood-in-Y completions (SH-Y1--SH-Y3), and a rho-coupled two-stage flag-algebra architecture (N=8 uncolored Stage-1 ceilings 0.0445, 0.0438, 0.0430 feeding N=6 2-colored Stage-2 refutations). All finite-graph and algebraic bridges are formalized in Lean 4.31.0 (0 sorry, standard axioms only), and all 7 exact rational certificates (751 KB compressed) plus mutation negative controls and an exact C_5 semantic graphon audit are verified with zero floating-point arithmetic by AST-audited pure-stdlib Python 3 verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-2V7YEC5KJJ8M1S46 v1 [Mathematics] 4 Dec 2026

1 2
A Self-Contained Unconditional Proof of β(G) ≤ 40
n
for Erdős Problem #128 via Self-Bootstrapping Flag
Algebras and ρ-Coupled Two-Stage Certificates
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 4, 2026
AIRR Working Paper ARR-2026-2V7YEC5KJJ8M1S46 (v1) · Code & Certificates:
https://github.com/lluiseriksson/erdos-128-one-fortieth (v1.1.0)

Abstract
Erdős’s 1975 Sparse-Half Conjecture (Erdős Problem #128) asserts that every triangle-free
graph G on n vertices contains an induced subgraph on ⌊n/2⌋ vertices with at most n2 /50
edges. Over three decades, published unconditional upper bounds on β(G)/n2 progressed from
1/30 (Erdős–Faudree–Rousseau–Schelp, 1994) and 1/36 (Krivelevich, 1995) to 27/1024 ≈
0.026367 (Razborov, 2022), followed by the self-contained zero-float bound 251/10000 =
0.02510 (Eriksson, 2026a). We give a completely self-contained proof that every finite
triangle-free graph G on n ≥ 1 vertices satisfies
β(G) ≤

1 2
n = 0.0250 n2 ,
40

with no external dependence on the floating-point Max-Cut SDP of Balogh–Clemen–Lidický
(2021) or on Razborov (2022), and with no asymptotic n ≥ n0 threshold (strict inequality
β(G) < n2 /40 follows from the strictly negative certificate margins).
The proof combines four ingredients: (i) a 9-line self-bootstrapping independence and degree
cap proving that any extremal {0, 1}-valued triangle-free graphon attaining βmax ≥ T > 0
1−16T
satisfies α(W ), ∆(W ) ≤ Dboot (T ) = 2(1−8T
) , which evaluates exactly to 3/8 at T = 1/40;
(ii) a 6-line exact quadratic self-bootstrapping q-bound q + x(1/2−x)
− 4T x(1 − x) ≥ 0 valid
2
for every bipartition (X, Y ) with x ∈ [3/8, 1/2], eliminating x-slicing; (iii) three sharp-on-C5
neighborhood-in-Y completions (SH-Y1–SH-Y3) attaining zero slack on the blow-up of C5
for roots in X; and (iv) a ρ-coupled two-stage flag-algebra architecture in which Stage 1
(N = 8, uncolored, 410 graphs, 48 unlabeled SOS blocks, 8 explicitly specified rooted PSD
blocks, 96 rational-16 H-rooted local cuts, and degree-8 ρ-isolation) certifies self-contained
Max-Cut ceilings D2 (W ) < 89/2000, 219/5000, 43/1000 across three rational bins covering
ρ ∈ [1/5, 3/8] under β ∗ (W ) ≥ 1/40, and Stage 2 (N = 6, 2-colored Max-Cut, 1,031 graphs,
63 SOS blocks) refutes both x ∈ [0, 3/8] globally (using no Stage-1 input) and x ∈ [3/8, 1/2]
bin by bin. All finite-graph and algebraic bridges are formalized in Lean 4.31.0 (zero sorry,
standard axioms only), all seven exact rational certificates (751 KB compressed) are verified
with strict negativity by AST-audited pure-stdlib Python 3 verifiers using zero floating-point
arithmetic, and an independent zero-float semantic graphon audit confirms nonnegativity
and exact normalization across all Stage-1 and Stage-2 constraint rows on the C5 blow-up.
We also explicitly compare our self-contained 1/40 bound with the numerically stronger
unpublished preprint bound 0.02435 of Garman (2026), which imports the published floatingpoint Max-Cut bound D2 (G) ≤ n2 /23.5 of Balogh–Clemen–Lidický (2021) as an external
input.

1


L. Eriksson

1

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Introduction

For a finite simple graph G = (V, E) on n = |V | ≥ 1 vertices, let
n

β(G) = min e(G[S]) : S ⊆ V, |S| = ⌊n/2⌋

o

denote the minimum number of edges spanned by an induced subgraph of G on ⌊n/2⌋ vertices. In
1975, Erdős conjectured that every triangle-free graph on n vertices satisfies β(G) ≤ n2 /50 (Erdős
1 2
Problem #128 [3]). The balanced blow-up of the 5-cycle C5 achieves β(G) = 50
n + O(n) (take
two non-adjacent parts plus half of a third part adjacent to only one of them), so 1/50 = 0.0200
would be sharp if true.
Over the past three decades, published unconditional upper bounds on β(G)/n2 progressed
from 1/30 ≈ 0.03333 (Erdős–Faudree–Rousseau–Schelp, 1994 [5]) and 1/36 ≈ 0.02778 (Krivelevich, 1995 [8]) to 27/1024 ≈ 0.026367 (Razborov, 2022 [11]) via uncolored N = 8 flag
algebras [10]. More recently, Eriksson (2026a) [6] obtained the self-contained zero-float bound
251/10000 = 0.02510 using uncolored N = 8 certificates. In parallel, Garman (2026) [7] posted
an unpublished preprint repository reporting a numerically stronger bound β(G) ≤ 0.02435 n2
via 2-colored Max-Cut flag algebras; that proof imports the published peer-reviewed Max-Cut
theorem of Balogh, Clemen, and Lidický (2021) [2]—namely D2 (G) ≤ n2 /23.5 ≈ 0.04255 n2
(improving the classical n2 /18 of Erdős–Faudree–Pach–Spencer [4], with n2 /25 established for
ρ ≤ 0.2486 or ρ ≥ 0.3197)—as an external axiom, where [2] itself relies on a large unverified
floating-point flag-algebra SDP.
1 2
n = 0.0250 n2 in a completely
Our goal here is to establish the clean threshold β(G) ≤ 40
self-contained, end-to-end zero-float manner—importing neither Balogh–Clemen–Lidický (2021)
nor Razborov (2022), with no floating-point trust and no asymptotic n ≥ n0 threshold.
Theorem 1.1 (Self-Contained Unconditional n2 /40 Bound for All n ≥ 1). Every finite trianglefree graph G on n ≥ 1 vertices contains an induced subgraph on ⌊n/2⌋ vertices with at most
β(G) ≤

1 2
n = 0.0250 n2
40

edges.
Theorem 1.1 improves Razborov’s peer-reviewed bound 27/1024 by 7/5120 = 0.0013671875
(closing 21.47% of the gap to 1/50) and improves the prior self-contained zero-float bound
251/10000 of [6], establishing the strongest completely self-contained, zero-float verified bound
known for Erdős Problem #128 (Table 1 and Figure 1).
Table 1: Progress on Erdős Problem #128 (β(G) ≤ c n2 for all triangle-free graphs), distinguishing
completely self-contained bounds from proofs importing external floating-point Max-Cut SDPs.
Bound c

Decimal

Reference

Verification / External Dependency Status

1/30
1/36
27/1024
251/10000
1/40

0.03333
0.02778
0.02637
0.02510
0.02500

EFRS (1994) [5]
Krivelevich (1995) [8]
Razborov (2022) [11]
Eriksson (2026a) [6]
This work (2026b)

Published, self-contained
Published, self-contained
Published, self-contained (N = 8 flag algebras)
Working paper, self-contained (Lean 4 + zero-float N = 8)
Working paper, self-contained (Lean 4 + zero-float 2-stage)

0.02435
1/50

0.02435
0.02000

Garman (2026) [7]
Unpublished preprint; imports BCL (2021) [2] SDP (n2 /23.5)
Erdős (1975) (C5 blow-up) Lower bound / conjectured optimum

1.1

Architectural Overview: Self-Bootstrapping Two-Stage Closure

Single-stage uncolored N = 8 flag algebras cannot directly encode a global Max-Cut bipartition
(X, Y ) and stall near 0.0251, whereas 2-colored N = 6 flag algebras see (X, Y ) directly but
2


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Progress on Erdős Problem #128: Self-Contained vs. External-BCL Bounds
n 2/40 barrier

1/30 (0.03333)

EFRS (1994)
1/36 (0.02778)

Krivelevich (1995)

27/1024 (0.02637)

Razborov (2022)
Eriksson (2026a)

251/10000 (0.02510)

This work (2026b)

1/40 = 0.02500 [self-contained zero-float]
Prior self-contained unconditional bounds
0.02435 [imports BCL 2021 SDP]
This work (self-contained, Lean 4 + zero-float)
Unpublished preprint importing BCL (2021) SDP
1/50 = 0.02000 [lower bound]
Conjectured optimum (C5 blow-up)

Garman (2026, prepr.)
Conjecture (C5 blow-up)

0.020

0.025

0.030

0.035

0.040

Upper bound constant c in β(G) ≤ c n 2 (for all triangle-free G)

Figure 1: Thirty-two years of progress on Erdős Problem #128, distinguishing self-contained
proofs (solid bars) from Garman’s unpublished preprint importing the floating-point Max-Cut
SDP of Balogh–Clemen–Lidický (2021) (hatched bar).
lack the order needed to bound the Max-Cut uncut density D2 (W ) sharply on their own.
Instead of importing the external floating-point SDP of Balogh–Clemen–Lidický [2] (D2 (W ) ≤
1/23.5 ≈ 0.04255), we observe that Erdős Problem #128 only requires Max-Cut ceilings on
counterexamples satisfying β ∗ (W ) ≥ 1/40 across three narrow ρ-bins covering [1/5, 3/8]. Stage 1
(uncolored N = 8, exact zero-float) proves self-contained ceilings D2 (W ) < 0.0445, 0.0438,
and 0.0430—comfortably weaker than BCL’s 0.04255 yet strictly strong enough, once paired
with our self-bootstrapping cap Dboot (1/40) = 3/8, exact quadratic q-bound, and sharp-on-C5
completions SH-Y1–SH-Y3, to let Stage 2 (2-colored N = 6, only 1,031 graphs) refute every
counterexample with exact rational margin.

2

Graphon Formulation, Extremal Existence, and Exact Finite
Bridges

To avoid any factor-of-2 ambiguity, we distinguish unnormalized from normalized weights and
unordered from ordered densities throughout:
• Finite graphs: For G = (V, E) on n = |V | ≥ 1 vertices and µ : V → [0, 1], define the
unnormalized edge weight EG (µ), the normalized edge weight ẽG (µ), and the ordered edge
density ρ(G) by
EG (µ) =

1 X
1uv∈E µ(u)µ(v),
2 u,v∈V

ẽG (µ) =

EG (µ)
,
n2

ρ(G) =

2|E(G)|
.
n2

A weighting µ : V → [0, 1] is a fractional half if v∈V µ(v) = n/2. Write βfrac (G) = inf µ ẽG (µ)
over fractional halves µ, and HasSparseHalfBound(G, T ) if ∃µ fractional half with ẽG (µ) ≤ T .
P

• Graphons: For a symmetric measurable graphon W : [0, 1]2 → [0, 1] [9], let t(F, W ) denote
homomorphism density and p(H, W ) denote induced subgraph density. Triangle-freeness
means t(K3 , W ) = 0. For measurable S, A, B ⊆ [0, 1] (A ∩ B = ∅), we define the unordered
edge densities
eW (S) :=

1
2

Z
S×S

W (u, w) du dw,

eW (A, B) :=

3

Z
A×B

W (u, w) du dw,


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

and the corresponding ordered edge densities
rW (S) := 2 eW (S) =

Z
S×S

rW (A, B) := 2 eW (A, B) = 2

W (u, w) du dw,

Z
A×B

W (u, w) du dw,

so that ρ(W ) = rW ([0, 1]) = 2 eW ([0, 1]), and for any partition [0, 1] = A ⊔ B, ρ(W ) =
rW (A) + rW (A, B) + rW (B) and eW ([0, 1]) = eW (A) + eW (A, B) + eW (B). Define
(
∗

β (W ) = inf

1
2

Z
[0,1]2

W (u, w) µ(u)µ(w) du dw : µ : [0, 1] → [0, 1],

1
µ=
2
0

Z 1

)

,

and the normalized Max-Cut uncut density D2 (W ) := inf A⊔B=[0,1] (eW (A) + eW (B)).
Under this normalization, the balanced blow-up of C5 has ρ(C5 ) = 2/5 = 0.40, eC5 ([0, 1]) = 1/5,
D2 (C5 ) = 1/25 = 0.04, and β ∗ (C5 ) = 1/50 = 0.02.
Lemma 2.1 (Uniform Half Base Case). For every finite graph G and every T ∈ R, if ρ(G) ≤ 8T
then βfrac (G) ≤ T . In particular, for T = 1/40, every triangle-free graph (or graphon) with
ρ ≤ 1/5 satisfies βfrac ≤ 1/40.
Proof. Set µ ≡ 1/2. Then v µ(v) = n/2 and ẽG (µ) = 2n1 2
Formalized as uniform_half_bound in Basic.lean.
P

1
u,v 1uv∈E · 4

P

= ρ(G)/8 ≤ T .

Theorem 2.2 (Balanced Blow-Up Invariance). Let G be a finite graph on n ≥ 1 vertices and let
G[m] denote its balanced m-blow-up (m ≥ 1) on V × {1, . . . , m}, where (u, i) ∼ (v, j) iff u ∼G v.
Then:
1. G[m] is triangle-free if and only if G is triangle-free;
2. ρ(G[m]) = ρ(G);
3. HasSparseHalfBound(G[m], T ) ⇐⇒ HasSparseHalfBound(G, T ) for every T ∈ R.
Proof. For the backward implication (⇐) of item 3, any fractional half µ on G lifts to
µ̃(u, i) = µ(u) on G[m] with EG[m] (µ̃) = m2 EG (µ), hence ẽG[m] (µ̃) = EG[m] (µ̃)/(mn)2 = ẽG (µ).
For the forward implication (⇒), given a fractional half ν on G[m], averaging over each
1 Pm
fiber µ(u) = m
i=1 ν(u, i) preserves [0, 1]-bounds, preserves the total mass n/2, and satisfies EG[m] (ν) = m2 EG (µ) (hence ẽG[m] (ν) = ẽG (µ)) because edges between distinct fibers
(u, ·) and (v, ·) form complete bipartite graphs while each fiber is independent. Formalized as
blowup_hasSparseHalfBound_iff in BlowupPipage.lean.
Theorem 2.3 (Exact Pipage Rounding for All n ≥ 1). Let G be any finite simple graph on
n ≥ 1 vertices (even or odd) and let µ : V → [0, 1] be a fractional half. Then there exists an
actual subset S ⊆ V of cardinality |S| = ⌊n/2⌋ such that
e(G[S]) ≤ EG (µ).
Proof. Because G has no self-loops, EG (µ) is multilinear in each coordinate µ(v) (following [1, 6]).
Whenever two distinct vertices u =
̸ v have fractional weights µ(u), µ(v) ∈ (0, 1), shifting
(µ(u), µ(v)) 7→ (µ(u) + t, µ(v) − t) changes EG (µ) by −c t2 + ℓt with c = 1uv∈E ≥ 0, which is
concave in t and attains its minimum at one of the two boundary endpoints where at least
one coordinate becomes 0 or 1. Iterating reduces the number of strictly fractional coordinates
P
to at most one while never increasing EG (µ) and preserving v µ(v) = n/2. If n is even, all
coordinates are in {0, 1} and the {1}-set S has |S| = n/2. If n is odd, exactly one vertex w
has µ(w) = 1/2 and all others are in {0, 1}; dropping w (µ(w) 7→ 0) preserves or lowers EG (µ)
and yields |S| = (n − 1)/2 = ⌊n/2⌋. Formalized as pipage_rounding_exists_half_subset in
BlowupPipage.lean.
4


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Lemma 2.4 (Extremal {0, 1}-Valued Graphon, Measurable Max-Cut, and Flag Limits). Define
βmax := sup{β ∗ (W ) : W is a triangle-free graphon}. Then:
1. There exists a {0, 1}-valued triangle-free graphon W attaining β ∗ (W ) = βmax .
2. There exists a 2-colored {0, 1}-valued triangle-free graphon (W ′ , X, Y ) whose uncolored projection is weakly isomorphic to W (hence β ∗ (W ′ ) = βmax , ρ(W ′ ) = ρ(W ), D2 (W ′ ) = D2 (W )),
with x = µ(X) ≤ 1/2 and eW ′ (X) + eW ′ (Y ) = D2 (W ′ ), such that every finite-graph Max-Cut
optimality inequality in Stage 2 (Section 5) holds in expectation against every nonnegative
2-colored flag polynomial of total order ≤ 6.
3. For every triangle-free graph H on k vertices and every probability assignment pa ∈ [0, 1] (a ∈
{0, 1}k ) on adjacency patterns to H, the expected uncut density of the H-rooted independent
Bernoulli(pa ) random coloring satisfies EH [uncut] ≥ p(H, W ) D2 (W ).
f0 , δ□ ) under cut
Proof. (1) By Lovász’s compactness theorem [9, Ch. 9], the quotient space (W
distance δ□ is compact, and t(K3 , ·) is continuous in δ□ , so T = {W : t(K3 , W ) = 0} is compact.
Furthermore, β ∗ (W ) is invariant under measure-preserving bijections and weak isomorphism
(every measurable µ : [0, 1] → [0, 1] pulls back under any measure-preserving map φ with identical
integral and edge weight, and weak isomorphism preserves step-function approximations), and
is Lipschitz
continuous in the cut norm with constant 1/2: for any µ : [0, 1] → [0, 1], writing
R
µ(x) = 01 1µ(x)>t dt gives

1
2

Z

(W1 − W2 )µµ ≤

1
2

Z 1Z 1 Z
0

0

Ss ×St

(W1 − W2 ) ds dt ≤

1
∥W1 − W2 ∥□ ,
2

so |β ∗ (W1 ) − β ∗ (W2 )| ≤ 12 δ□ (W1 , W2 ). Hence β ∗ attains βmax on some W0 ∈ T . Replacing W0
by its {0, 1}-valued support W = 1W0 >0 preserves t(K3 , W ) = 0 and satisfies W ≥ W0 pointwise,
so βmax ≥ β ∗ (W ) ≥ β ∗ (W0 ) = βmax .
(2) Let Gn = G(n, W ) be a sequence of W -random finite triangle-free graphs (n → ∞),
which converge almost surely to W in δ□ [9]. On each Gn , choose a true Max-Cut bipartition
V (Gn ) = Xn ⊔ Yn with |Xn | ≤ |Yn |. Any single-vertex flip (‘MC-1‘), any flip of an independent
neighborhood subset N (v) ∩ Xn or N (v) ∩ Yn (‘MC-3a/b‘), any simultaneous swap of disjoint
independent sets N (u) ∩ Yn ↔ N (v) ∩ Xn for an edge uv (‘MC-4‘), and any comparison against
an explicit neighborhood-seeded bipartition (‘MC-2‘, ‘MC-5/6/8‘, ‘GC-1‘, ‘GC-2a/b‘, ‘GC-3‘)
cannot decrease the uncut edge count of (Xn , Yn ), so the corresponding normalized rooted flag
expression f satisfies f (v1 , . . . , vr ) ≥ −O(1/n) on every r-tuple of vertices of Gn . Multiplying f
by any nonnegative 2-colored rooted flag F and averaging over all tuples yields a finite linear
combination of 2-colored induced subgraph densities of order ≤ 6 that is ≥ −O(1/n). Passing to
a convergent subsequence of (Gn , Xn , Yn ) in the compact 2-colored cut-metric space [9, Ch. 9]
yields a 2-colored {0, 1}-valued triangle-free graphon (W ′ , X, Y ) whose uncolored projection
is weakly isomorphic to W (preserving β ∗ , ρ, D2 ), attaining eW ′ (X) + eW ′ (Y ) = D2 (W ′ ), and
satisfying every such unrooted flag-product inequality ≥ 0 by continuity of 2-colored induced
subgraph densities in the 2-colored cut metric.
(3) On the same W -random sequence Gn = G(n, W ), condition on any induced copy H0
of H in Gn and assign each vertex u ∈
/ V (H0 ) independently to side An with probability
ppat(u,H0 ) and to Bn otherwise (and assign V (H0 ) arbitrarily, contributing O(1/n) edges). Every
single realization (An , Bn ) is a genuine integral bipartition of Gn , hence its normalized uncut
edge count is at least D2 (Gn ). Taking expectations over the random coloring and multiplying
by the indicator of H0 being an induced copy of H, then averaging over all k-tuples, yields
EH [uncut(Gn )] ≥ p(H, Gn ) D2 (Gn ) − O(1/n). Since Gn → W in δ□ a.s. and both p(H, ·) and
D2 (·) (like β ∗ , Lipschitz in δ□ with constant 1) are continuous in δ□ , sending n → ∞ gives
EH [uncut(W )] ≥ p(H, W ) D2 (W ).

5


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Corollary 2.5 (Asymptotic-to-All-n Lift). Suppose no extremal {0, 1}-valued triangle-free
graphon W attaining βmax satisfies βmax ≥ T (in particular, if a finite covering family of
flag-algebra refutation certificates achieves strict negative margin −ε < 0 across all cases under
βmax ≥ T ). Then every finite triangle-free graph G on n ≥ 1 vertices satisfies β(G) < T n2 (and
in particular β(G) ≤ T n2 ).
Proof. Suppose for contradiction that a finite triangle-free graph G on n ≥ 1 vertices satisfies
β(G) ≥ T n2 . By Theorem 2.3, βfrac (G) ≥ T . By Theorem 2.2, the balanced blow-ups G[m]
(m → ∞) satisfy βfrac (G[m]) = βfrac (G) ≥ T , so the step-function graphon WG is triangle-free
with β ∗ (WG ) = βfrac (G) ≥ T , hence βmax ≥ T , contradicting the refutation via Lemma 2.4.

3

Self-Bootstrapping Analytical Engines

Lemma 3.1 (Triangle-Free High-Degree Disjointness). Let G = (V, E) be a triangle-free graph
and let X ⊆ V be any vertex subset (not necessarily independent). For every edge uw ∈ E, the
neighborhoods NX (u) and NX (w) inside X are disjoint, so dX (u) + dX (w) ≤ |X|. Consequently,
Yhi (X) :=


u ∈ V \ X : dX (u) > |X|/2

is an independent set in G. The exact same statement holds a.e. in any {0, 1}-valued triangle-free
graphon W .
Proof. If z ∈ NX (u) ∩ NX (w) for an edge uw ∈ E, then u, w, z form a triangle, impossible.
Thus |NX (u)| + |NX (w)| = |NX (u) ∪ NX (w)| ≤ |X|. If u, w ∈ Yhi (X) were adjacent, then
|X| < dX (u) + dX (w) ≤ |X|, a contradiction. Formalized as hiSet_isIndep in SelfBootstrap.
lean.

3.1

The 9-Line Self-Bootstrapping Independence and Degree Cap

Theorem 3.2 (Self-Bootstrapping Independence and Degree Cap). Let W be an extremal
{0, 1}-valued triangle-free graphon attaining β ∗ (W ) = βmax ≥ T , where 0 < T < 1/8. Then
every independent measurable subset I ⊆ [0, 1] (i.e., eW (I) = 0) satisfies
µ(I) ≤ Dboot (T ) :=

1 − 16T
.
2(1 − 8T )

In particular, α(W ) := sup{µ(I) : eW (I) = 0} ≤ Dboot (T ) and d(v) = µ(N (v)) ≤ Dboot (T ) for
almost every v ∈ [0, 1].
Proof. Because W is {0, 1}-valued and triangle-free, N (v) = {u : W (v, u) = 1} is independent for
a.e. v, so d(v) = µ(N (v)) ≤ α := α(W ) a.e. Since β ∗ (W ) ≥ T > 0, we cannot have α = 0 (which
would force d(v) = 0 a.e., hence W = 0 a.e. and β ∗ (W ) = 0 < T ), nor can we have α ≥ 1/2
(which would give independent sets of measure > 1/2 − η for all η > 0, hence β ∗ (W ) = 0 < T ).
Thus 0 < α < 1/2.
Fix any δ ∈ (0, min(α, 1/2 − α)) and choose an independent measurable set I with α′ :=
µ(I) ∈ (α − δ, α]. Partition [0, 1] \ I = Bhi ⊔ Blo , where
Bhi = {u ∈
/ I : dI (u) > α′ /2},

Blo = {u ∈
/ I : dI (u) ≤ α′ /2}.

By Lemma 3.1, Bhi is independent, so µ(Bhi ) ≤ α. Therefore
b := µ(Blo ) = 1 − α′ − µ(Bhi ) ≥ 1 − α′ − α = 2(1/2 − α′ ) − (α − α′ ) > 2(1/2 − α′ ) − δ.
For all sufficiently small δ > 0, b > 0. By extremality of W , the induced triangle-free sub-graphon
W [Blo ] satisfies β ∗ (W
[B ]) ≤ βmax = β ∗ , so for any η > 0 there exists a measurable weighting
R lo
ν : Blo → [0, 1] with Blo ν = b/2 and internal edge weight at most (β ∗ + η)b2 .
6


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Set r := 1/2 − α′ , r′ := min(r, b/2) ∈ (0, b/2], and ∆ := r − r′ ∈ [0, δ/2) (note ∆ ≤ µ(Bhi )
since 1/2 − α′ ≤ 1 − α′ − b/2 = b/2 + µ(Bhi )). Define the valid fractional half µcand : [0, 1] → [0, 1]
by


1,
u ∈ I,




 2r ′
ν(u), u ∈ Blo ,
µcand (u) =
b

 ∆



, u ∈ Bhi (set to 0 if ∆ = 0).

µ(Bhi )
Then µcand ∈ [0, 1] and 01 µcand = α′ + r′ + ∆ = 1/2. Because I and Bhi are independent and
the total mass on Bhi is ∆ < δ (contributing at most ∆ < δ to the edge weight),
R

β ∗ ≤ eW (µcand ) ≤ eW (I) +
| {z }
=0

≤ r′ ·

Z
Blo

µcand (u) dI (u) du +

 2r ′ 2

b

eW [Blo ] (ν) + ∆

α′ 4(r′ )2 ∗
α′ (1/2 − α′ )
2
(β
+
η)b
+
δ
≤
+
+ 4(β ∗ + η)(1/2 − α′ )2 + δ.
2
b2
2

Sending η → 0 and then δ → 0 (so α′ → α) yields β ∗ ≤ α(1/2−α)
+ 4β ∗ (1/2 − α)2 . Using the
2
exact identity 1 − 4(1/2 − α)2 = 4α(1 − α), canceling α > 0, and substituting β ∗ ≥ T :
4(1 − α)T ≤

1/2 − α
1
1 − 16T
⇐⇒ α(1 − 8T ) ≤ − 8T ⇐⇒ α ≤
.
2
2
2(1 − 8T )

Thus d(v) = µ(N (v)) ≤ α ≤ Dboot (T ) for a.e. v. Formalized as self_bootstrap_alpha_cap in
SelfBootstrap.lean.
Corollary 3.3 (Exact 3/8 Cap at T = 1/40). Any extremal {0, 1}-valued triangle-free graphon
W attaining βmax ≥ 1/40 satisfies α(W ) ≤ Dboot (1/40) = 3/8, d(v) ≤ 3/8 a.e., and ρ(W ) ∈
[1/5, 3/8].
1−16/40
Proof. Dboot (1/40) = 2(1−8/40)
= 3/8; ρ(W ) = d(v) dv ≤ 3/8; and ρ(W ) ≥ 8/40 = 1/5 by
Lemma 2.1. Formalized in SelfBootstrap.lean (self_bootstrap_alpha_le_three_eighths).

R

3.2

The 6-Line Exact Quadratic Self-Bootstrapping q-Bound

Theorem 3.4 (Exact Quadratic Self-Bootstrapping q-Bound). Let W be an extremal {0, 1}valued triangle-free graphon with β ∗ (W ) = βmax ≥ T (0 < T < 1/8), and let [0, 1] = X ⊔ Y be
any measurable bipartition with x = µ(X) ∈ [Dboot (T ), 1/2] and q = eW (X). Then
q+

x(1/2 − x)
− 4T x(1 − x) ≥ 0.
2

(1)

Proof. If x = 1/2, then 1X is a fractional half, so q = eW (X) ≥ β ∗ ≥ T , and (1) reduces
directly to q − T ≥ 0. Assume x ∈ [Dboot (T ), 1/2). Partition Y = Yhi (X) ⊔ Ylo (X) where
Yhi (X) = {u ∈ Y : dX (u) > x/2}. By Lemma 3.1, Yhi (X) is independent even when q > 0, so by
Theorem 3.2, µ(Yhi (X)) ≤ α(W ) ≤ Dboot (T ) ≤ x. Thus b := µ(Ylo (X)) = 1 − x − µ(Yhi (X)) ≥
1 − 2x = 2(1/2 − x) > 0. Completing X inside Ylo (X) using a rescaled (β ∗ + η)-optimal half of
W [Ylo (X)] (with r = 1/2 − x ≤ b/2) and sending η → 0 gives β ∗ ≤ q + x(1/2−x)
+ 4β ∗ (1/2 − x)2 .
2
2
∗
Using 1 − 4(1/2 − x) = 4x(1 − x) ≥ 0 and β ≥ T yields (1). Formalized as self_bootstrap_
q_quadratic in SelfBootstrap.lean.

7


L. Eriksson

4

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Sharp-on-C5 Neighborhood-in-Y Completions

For a rooted vertex v in an extremal {0, 1}-valued triangle-free graphon W with Max-Cut
bipartition X ⊔ Y (x = µ(X) ≤ 1/2), let N (v) = {u : W (v, u) = 1} (independent for a.e. v),
s = µ(N (v)) = d(v) ≤ 3/8 < 1/2, sY = µ(N (v) ∩ Y ) ≤ s < 1/2, and BY = Y \ N (v) with
bY = µ(BY ) = 1 − x − sY .
Theorem 4.1 (Sharp-on-C5 Degree-5 Completions SH-Y1, SH-Y2, SH-Y3). Let W be a {0, 1}valued triangle-free graphon with β ∗ (W ) ≥ T , d(v) ≤ 1/2 a.e., and bipartition X ⊔ Y with
x = µ(X) ≤ 1/2. Then for a.e. v ∈ [0, 1],
(SH-Y1)
(SH-Y2)
(SH-Y3)

bY (1/2 − sY ) eW (N (v) ∩ Y, BY ) + (1/2 − sY )2 eW (BY ) − T b2Y ≥ 0,
bY (1/2 − s) eW (N (v), BY ) + (1/2 − s) eW (BY ) − T b2Y
b2Y eW (X) + bY (1/2 − x) eW (X, BY ) + (1/2 − x)2 eW (BY ) − T b2Y
2

(2)

≥ 0,

(3)

≥ 0.

(4)

Proof. In each case we complete an anchor A uniformly inside the disjoint reservoir BY = Y \N (v)
with weight p = (1/2 − µ(A))/bY ∈ [0, 1]:
1. SH-Y1 (A = N (v) ∩ Y , independent): bY = 1 − x − sY ≥ 1/2 − sY ≥ 0. If bY = 0 then
1/2 − sY = 0 and (2) is 0 ≥ 0; if bY > 0, 1A + p1BY gives p eW (A, BY ) + p2 eW (BY ) ≥ T ,
and multiplying by b2Y yields (2).
2. SH-Y2 (A = N (v), independent): N (v) ∪ BY = N (v) ∪ Y ⊇ Y , so s + bY ≥ 1 − x ≥ 1/2,
hence bY ≥ 1/2 − s ≥ 0. Both bY = 0 and bY > 0 yield (3).
3. SH-Y3 (A = X, internal edges eW (X) = q): sY ≤ d(v) ≤ 1/2 =⇒ x + bY = 1 − sY ≥ 1/2, so
bY ≥ 1/2 − x ≥ 0. If bY = 0 then 1/2 − x = 0 and (4) is 0 ≥ 0; if bY > 0, 1X + p1BY gives
eW (X) + p eW (X, BY ) + p2 eW (BY ) ≥ T , and clearing b2Y yields (4).
Each inequality has 1 rooted vertex and at most 4 unrooted vertices (order 5 ≤ 6). Formalized as
sh_y1_algebraic, sh_y2_algebraic, and sh_y3_algebraic in SharpYCompletions.lean.
Proposition 4.2 (Zero Slack on the Blow-Up of C5 for Roots in X). Label the five equal parts of
the balanced blow-up of C5 cyclically as V1 , . . . , V5 , with Max-Cut bipartition X = V1 ∪V3 (x = 2/5,
q = 0) and Y = V2 ∪ V4 ∪ V5 (inducing K2 ⊔ K1 : 1 − x = 3/5, j = eW (V4 , V5 ) = 1/25). For every
root vertex v ∈ X (by symmetry, v ∈ V1 ), N (v) = V2 ∪ V5 ⊆ Y , giving s = sY = 2/5, BY = V4
(bY = 1/5), eW (N (v) ∩ Y, BY ) = eW (N (v), BY ) = eW (X, BY ) = 1/25, and eW (BY ) = 0. Hence
SH-Y1, SH-Y2, and SH-Y3 all attain T = 1/50 = 0.020000 with zero slack for roots v ∈ X (while
roots v ∈ Y have strictly positive slack).
1
1
Proof. Direct substitution gives (1/5)(1/10)(1/25) + 0 − (1/50)(1/5)2 = 1250
− 1250
= 0 for (2)–
(4) (verified as scalar identities sh_y1_sharp_C5 and sh_y3_sharp_C5 in SharpYCompletions.
lean).

5

ρ-Coupled Two-Stage Flag-Algebra Architecture

We partition the nontrivial edge-density interval ρ ∈ [1/5, 3/8] (Corollary 3.3) into three exact
rational bins:
h1 3 i
h3 8i
h 8 3i
I1 = ,
,
I2 =
,
,
I3 =
, .
5 10
10 25
25 8

8


L. Eriksson

5.1

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Stage 1: Self-Contained ρ-Coupled Max-Cut Ceilings at N = 8

In Stage 1 we work in the uncolored flag algebra of triangle-free graphs of order N = 8, which
has M1 = 410 non-isomorphic graphs (OEIS A006785(8)). Let p ∈ ∆410 be the induceddensity vector ph = p(Hh , W ) of an extremal {0, 1}-valued triangle-free graphon W with
β ∗ (W ) ≥ T = 1/40, d(v) ≤ 3/8 a.e., and ρ(W ) ∈ [ρlo , ρhi ].
To make the proof 100% self-contained, we state and prove every Stage-1 linear and rootedPSD constraint directly here in consistent ordered (rW = 2eW ) and unordered (eW ) notation.
Proposition 5.1 (Self-Contained Stage-1 Sparse-Half and Max-Cut Inequalities). Let W be a
{0, 1}-valued triangle-free graphon with β ∗ (W ) ≥ T > 0, ρ = rW ([0, 1]) ≥ 8T , d(v) ≤ 3/8 a.e.,
and D2 (W ) ≥ Ub . Then the following inequalities hold a.e. for rooted vertices v, edges x1 x2 ∈ E,
and non-edges x1 x2 ∈
/ E:
1. Random-cut baseline (rand_cut): 14 ρ − Ub ≥ 0.
2. Vertex-rooted completions (k1_A1, k1_A2, v_lin): Set A = N (v) (independent, mass a =
d(v) ≤ 3/8) and B = [0, 1] \ A (mass 1 − a ≥ 5/8). Then:
(k1_A1)

(1 − a)

(k1_A2)

1

2


− a eW (A, B) +

(v_lin)

1

2

2

− a eW (B) − T (1 − a)2 ≥ 0,
eW (B) − 4T (1 − a)2 ≥ 0,
(1 − 2a) ρ − 8T (1 − a)2 ≥ 0.

3. Disjoint independent-set vise (sh_shE, neV6, sh_K2, sh_neV4): Let A1 , A2 ⊆ [0, 1] be any
two disjoint independent measurable sets (specifically A1 = N (x1 ), A2 = N (x2 ) for an edge
x1 x2 ∈ E, or A1 = N (x1 ), A2 = N (x2 ) \ N (x1 ) for a non-edge x1 x2 ∈
/ E) with masses
a1 , a2 ≤ 1/2 and c = 1 − a1 − a2 . Then:
(sh_shE / neV6)
(sh_K2 / sh_neV4)

(1 − 2a1 )(1 − 2a2 ) ρ − rW (A1 , A2 ) − 8T (1 − a1 − a2 )2 ≥ 0,

1
ρ − rW (A1 , A2 ) − 2T ≥ 0.
4


4. Universal Partition Theorem on non-edges (E2): For any non-edge (x1 , x2 ), let U = N (x1 ) ∪
N (x2 ) (u = µ(U ) ∈ [0, 1]), D = [0, 1] \ U , and ordered internal densities rU = rW (U ) =
2eW (U ), rD = rW (D) = 2eW (D). For every κ ∈ [0, 1/2] and λ > 0 (we use κ ∈ {0, 1/2} and
λ ∈ {1/50, 3/50, 7/50, 3/10, 7/10}):
rU + rD
+ κ(1 − 2u)(rD − rU ) − κ(1 − 2u)2 ρ
2
ρ
 (1 − 2u)2

λ
+
− 4T
+
− 2T 1 + (1 − 2u)2 ≥ 0.
2
2λ
2
Proof. (1) Coloring each vertex independently into A or B with probability 1/2 leaves each edge
uncut with probability 1/2, so Ub ≤ D2 (W ) ≤ 12 eW ([0, 1]) = 14 ρ.
1
(2) Since a ≤ 3/8 < 1/2 < 1 − a, both p1 := 1/2−a
1−a and p2 := 2(1−a) lie in [0, 1]. The fractional
half 1A + p1 1B has edge weight p1 eW (A, B) + p21 eW (B) ≥ T , and multiplying by (1 − a)2 gives
eW (B)
k1_A1. The uniform half p2 1B has edge weight p22 eW (B) = 4(1−a)
2 ≥ T , giving k1_A2. For
2

+(1−2a)
1−2a
v_lin, observe the exact algebraic identity p21 + (1 − 2a)p22 = (1−2a)
= 2(1−a)
= p1 .
4(1−a)2
2
2
Adding k1_A1 (divided by (1 − a) ) plus (1 − 2a) ≥ 0 times k1_A2 (divided by 4(1 − a) ) gives

2(1 − a)T = 1 + (1 − 2a) T ≤ p1 eW (A, B) + p1 eW (B) = p1 eW ([0, 1]) =


9

(1 − 2a)ρ
,
4(1 − a)


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

which rearranges to (1 − 2a)ρ − 8T (1 − a)2 ≥ 0.
(3) Set C = [0, 1] \ (A1 ∪ A2 ) of mass c = 1 − a1 − a2 ≥ 0. If c = 0, then a1 + a2 = 1 with
a1 , a2 ≤ 1/2 forces a1 = a2 = 1/2, so sh_shE/neV6 reduces to 0 ≥ 0 (and β ∗ = 0 is impossible).
If c > 0, then p1 := (1/2 − a1 )/c ∈ [0, 1] and p2 := (1/2 − a2 )/c ∈ [0, 1] satisfy the exact identity
p1 + p2 = (1 − a1 − a2 )/c = 1. Weighting the fractional half 1A1 + p1 1C by p2 and 1A2 + p2 1C
by p1 yields
T = (p1 + p2 )T ≤ p1 p2 eW (A1 , C) + eW (A2 , C) + (p1 + p2 )eW (C)


= p1 p2 eW ([0, 1]) − eW (A1 , A2 ) ,


2)
since eW (A1 ) = eW (A2 ) = 0. Substituting p1 p2 = (1−2a14c)(1−2a
and eW ([0, 1]) − eW (A1 , A2 ) =
2
1
2 gives sh_shE (for an edge) and neV6 (for a non(ρ
−
r
(A
,
A
))
and
multiplying
by
8c
1
2
W
2
edge). Applying AM-GM p1 p2 ≤ 14 (p1 + p2 )2 = 14 directly yields T ≤ 18 (ρ − rW (A1 , A2 )), i.e.,
1
4 (ρ − rW (A1 , A2 )) − 2T ≥ 0 (sh_K2 and sh_neV4).
1
(4) Suppose first u ≤ 1/2 (so s := 1 − 2u ≥ 0). Taking p1 = 1/2−u
1−u and p2 = 2(1−u) on D
gives 8(1 − u)2 T ≤ rD (from p2 1D ) and, by the same p21 + sp22 = p1 combination of 1U + p1 1D
and p2 1D ,

2(1 − u)T ≤ eW (U ) + p1 eW (U, D) + eW (D) = (1 − p1 )eW (U ) + p1 eW ([0, 1]) =


rU + sρ
,
4(1 − u)

hence 8(1 − u)2 T ≤ rU + sρ. Because κ ∈ [0, 1/2] and s ∈ [0, 1], the weights θ1 = 12 + κs and
θ2 = 12 −κs are nonnegative and sum to 1. Forming θ1 ·[8(1−u)2 T ≤ rD ]+θ2 ·[8(1−u)2 T ≤ rU +sρ]
and applying the algebraic identity 8(1 − u)2 = 2(1 + s2 ) + 4s yields
2T (1 + s2 ) + 4T |s| ≤

rU + rD
ρ
+ κs(rD − rU ) − κs2 ρ + |s|.
2
2

By U ↔ D symmetry (u 7→ 1 − u, s 7→ −s, rU ↔ rD ), the exact same inequality holds when
s2
+ λ2 yields E2.
u ≥ 1/2. Finally, since ρ ≥ 8T =⇒ ρ2 − 4T ≥ 0, applying AM-GM |s| ≤ 2λ
In addition to Proposition 5.1, Stage 1 uses:
• Degree-8 ρ-interval isolation: ρ − ρlo ≥ 0, ρhi − ρ ≥ 0, (ρ − ρlo )F6 ≥ 0 and (ρhi − ρ)F6 ≥ 0
for all 38 order-6 triangle-free graphs F6 , and (ρlo + ρhi )ρ − ρ2 − ρlo ρhi ≥ 0 (rho_interval_
isolation), eliminating convex combinations of graphons lying strictly outside [ρlo , ρhi ].
• 96 exact rational-16 H-rooted local cuts: For k ∈ {3, 4, 5, 6} and pa = ma /16 ∈ [0, 1] (ma ∈
{0, . . . , 16}), by Lemma 2.4(3) and the spin identity Pr[c(u) = c(w)] = pa pb +(1−pa )(1−pb ) =
1+(2pa −1)(2pb −1)
(local_cut_prob_identity), Cutc (W ; Ub ) := EH [uncut] − p(H, W ) Ub ≥ 0
2
whenever D2 (W ) ≥ Ub .
• 48 unlabeled SOS blocks and 8 rooted PSD blocks: 48 unlabeled SOS blocks (1,690 total
integer rows Vb , Qb = 10−10 Vb⊤ Vb ⪰ 0) plus the 8 rooted PSD blocks (75 total integer rows
Wr , Rr = 10−10 Wr⊤ Wr ⪰ 0) explicitly defined in Table 2.
Assuming D2 (W ) ≥ Ub , any nonnegative dual combination evaluates to
where
L(Hh ) :=

X
j

yj Cj (Hh ) +

96
X

h=1 ph L(Hh ) ≥ 0,

P410

wc Cutc (Hh ; Ub )

c=1

48
8


1 X
1 X
+ 10
tr Vb⊤ Vb Mb (Hh ) + 10
tr Wr⊤ Wr Rr (Hh ) .
10 b=1
10 r=1

10

(5)


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Table 2: Complete mathematical specification of all 8 Stage-1 rooted PSD multipliers (75
total integer rows). Every multiplier gr ≥ 0 a.e. is paired with a constructive PSD form
Rr = 10−10 Wr⊤ Wr ⪰ 0.
Block

Root Size

sh_K2
sh_shE
sh_neV4
deg_cap
mc_K1_0
mc_K1_2
mc_K2
mc_E2

K2
K2
E2
K1
K1
K1
K2
E2

Certified Pointwise Nonnegative Multiplier gr ≥ 0 (with Proof)

10×10 14 (ρ − rW (N (x1 ), N (x2 ))) − 2T ≥ 0 (Prop. 5.1(3))
3×3
(1 − 2a1 )(1 − 2a2 )(ρ − rW (N (x1 ), N (x2 ))) − 8T (1 − a1 − a2 )2 ≥ 0 (Prop. 5.1(3))
15×15 14 (ρ − rW (A1 , A2 )) − 2T ≥ 0, A1 = N (x1 ), A2 = N (x2 ) \ N (x1 ) (Prop. 5.1(3))
12×12 83 − d(v) ≥ 0 (Corollary 3.3)
5×5
eW (B) − Ub ≥ 0, B = V \ N (v) (cut (N (v), B) leaves only B-edges uncut)
1
5×5
e (N (v), B) + 17
e (B) − Ub ≥ 0 (random cut: pN (v) = 1, pB = 51 , p2B + (1 − pB )2 = 17
)
5 W
25 W
25
1
10×10 4 (ρ − rW (N (x1 ), N (x2 ))) − Ub ≥ 0 (cut: N (x1 ) → A, N (x2 ) → B, rest p = 21 )
15×15 14 (ρ − rW (A1 , A2 )) − Ub ≥ 0 (cut: A1 → A, A2 → B, rest p = 21 )

Theorem 5.2 (Stage-1 Self-Contained ρ-Coupled Max-Cut Ceilings). Every extremal {0, 1}valued triangle-free graphon W with β ∗ (W ) = βmax ≥ 1/40 satisfies:
89
3i
=⇒ D2 (W ) < U1 :=
= 0.0445,
5 10
2000
h3 8i
219
ρ(W ) ∈
,
=⇒ D2 (W ) < U2 :=
= 0.0438,
10 25
5000
h 8 3i
43
,
=⇒ D2 (W ) < U3 :=
= 0.0430.
ρ(W ) ∈
25 8
1000
ρ(W ) ∈

h1

,

Proof. Certified by s1_bin1.json.gz, s1_bin2.json.gz, and s1_bin3.json.gz, each using 96
rational-16 local cuts, 48 unlabeled SOS blocks (1,690 rows), and the 8 rooted PSD blocks of
Table 2 (75 rows) in (5), verifying strict negativity max1≤h≤410 L(Hh ) < −2.80 × 10−4 < 0 in
exact zero-float arithmetic (Table 3).

5.2

Stage 2: 2-Colored Max-Cut Refutations at N = 6 and Master Closure

In Stage 2 we work in the 2-colored flag algebra of triangle-free graphs of order N = 6
(color 0 for X, color 1 for Y ), containing M2 = 1,031 graphs and 63 constructive SOS blocks
P
⊤ , w
mb
(Qb = k wb,k vb,k vb,k
b,k ∈ Q>0 , vb,k ∈ Z ). By Lemma 2.4(2), any extremal counterexample
yields a 2-colored {0, 1}-valued triangle-free graphon (W ′ , X, Y ) with x = µ(X) ∈ [0, 1/2]
and q + j = D2 (W ′ ), satisfying the following explicit linear blocks (rebuilt from scratch in
verify/verify_stage2_zero_float.py):
• Max-Cut optimality (A_mc, 3,168 rows): O-1 (1 − 2x ≥ 0), MC-1 (single-vertex flip dY (v) ≥
dX (v) on X, dX (v) ≥ dY (v) on Y ), MC-2/GC-1 (cut (N (v), V \ N (v))), MC-3a/MC-3b (moving
independent N (v) ∩ X or N (v) ∩ Y across), MC-4 (simultaneously swapping disjoint independent N (u) ∩ Y ↔ N (v) ∩ X for an edge uv), and MC-5/MC-6/MC-8/GC-2a/GC-2b/GC-3
(comparing D2 against explicit neighborhood-seeded global cuts), multiplied by nonnegative
2-colored flags up to order N = 6;
• Sparse-half completions (SH_all, 638 rows): SH-Y1, SH-Y2, SH-Y3 (Theorem 4.1), uniform
half ρ/8 ≥ T , uniform Y -half eW (Y ) ≥ 4T (1 − x)2 , α-weighted X-vs-Y completions (α ∈
{1/4, 2/4, 3/4, 1}), and uncolored neighborhood completion N(v), up to order N = 6;
• Degree cap and ρ-isolation (DEG_cap, 760 rows; RHO_lo/RHO_hi/RHO_var, 118 rows): (3/8 −
d(v))F ≥ 0, (ρ − ρlo )F4 ≥ 0, (ρhi − ρ)F4 ≥ 0, and (ρlo + ρhi )ρ − ρ2 − ρlo ρhi ≥ 0;
• x-regime isolation (X_hi_D or X_lo_D, 212 rows): (3/8−x)F ≥ 0 in Case 1, or (x−3/8)F ≥ 0
in Case 2;
• Case 2 only (STAGE1_U, 56 rows; Q_boot, 56 rows): (Ub − q − j)F4 ≥ 0 (Theorem 5.2) and
(q + x(1/2−x)
− 4T x(1 − x))F4 ≥ 0 (Theorem 3.4).
2
11


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

For each Stage-2 certificate, the exact Farkas functional on each 2-colored graph Hh (h =
1, . . . , 1,031) is
Sh :=

X

yi Ai,h +

i∈A

63 X
X

⊤
wb,k vb,k
Mb (Hh ) vb,k

(yi , wb,k ∈ Q>0 ).


(6)

b=1 k

Theorem 5.3 (Stage-2 Refutations and Master Contradiction Closure). No extremal {0, 1}valued triangle-free graphon W satisfies β ∗ (W ) = βmax ≥ 1/40. Consequently, Theorem 1.1
holds for every finite triangle-free graph on n ≥ 1 vertices.
Proof. By Lemma 2.4 and Corollary 3.3, any counterexample yields a 2-colored {0, 1}-valued
extremal triangle-free graphon (W ′ , X, Y ) with ρ ∈ [1/5, 3/8], d(v) ≤ 3/8 a.e., x = µ(X) ∈
[0, 1/2], and u = q + j = D2 (W ′ ).
• Case 1 (x ∈ [0, 3/8]): Certificate s2_case1_global.json.gz certifies maxh Sh = −2.06876 ×
10−7 < 0 across all 1,031 graphs on ρ ∈ [1/5, 3/8], with zero Stage-1 input.
• Case 2 (x ∈ [3/8, 1/2]): By rho_three_bin_cover, ρ ∈ Ib for some b ∈ {1, 2, 3}, so
u < Ub by Theorem 5.2. Certificates s2_case2_bin1.json.gz, s2_case2_bin2.json.gz,
and s2_case2_bin3.json.gz certify maxh Sh < 0 with exact margins −1.34237 × 10−7 ,
−3.74594 × 10−7 , and −9.14116 × 10−7 .
The logical closure is formalized inside SharpYCompletions.lean (theorem two_stage_one_
fortieth_assembly). Applying Corollary 2.5 completes the proof of Theorem 1.1 for all
n ≥ 1.
(b) Self-Contained Stage-1 Ceilings (N = 8, β ≥ 1/40)

1/50 (17/42)

External BCL (2021) floating-point SDP: D2 ≤ 1/23.5 ≈ 0.04255 (not used)

0.048

Blow-up C5 benchmark: D2(C5) = 1/25 = 0.0400

0.046

219
Bin 2: U2 = 5000
(0.0438)

A⊔B

0.40

Max-Cut distance D2 = min (e(A) + e(B))

Self-bootstrapped cap α(W), Δ(W) ≤ Dboot(T)

(a) Exact Self-Bootstrapping Independence Cap
0.42

0.38

T = 1/40 ⇒ Dboot = 3/8

0.36

27/1024
1/36 (5/14)

0.34

1 − 16T
Dboot(T) = 2(1
− 8T)

Forbidden (α > Dboot(T))

0.020

0.022

0.024

0.026

0.044
89
Bin 1: U1 = 2000
(0.0445)

0.042

43
Bin 3: U3 = 1000
(0.0430)

0.040
Stage 2 (N = 6, 2-col): refutes ALL x ∈ [3/8, 1/2] below Ub
(x ∈ [0, 3/8] refuted globally with zero Stage-1 input)

0.038
0.028

0.030

0.032

0.034

0.200

0.225

0.250

0.275

0.300

0.325

0.350

0.375

Edge density ρ ∈ [1/5, 3/8]

Target threshold T (β * (W) ≥ T)

1−16T
Figure 2: (a) Exact self-bootstrapping cap Dboot (T ) = 2(1−8T
) , reaching 3/8 at T = 1/40. (b)
Self-contained Stage-1 Max-Cut ceilings U1 = 89/2000, U2 = 219/5000, U3 = 43/1000 certified
under β ∗ ≥ 1/40 (solid blue) vs. the unused external floating-point SDP bound 1/23.5 ≈ 0.04255
of Balogh–Clemen–Lidický [2] (dashed red) and the C5 blow-up benchmark 1/25 = 0.0400
(dash-dot green).

6

Zero-Float Verification, Semantic Graphon Audit, and Lean 4
Formalization

All computational artifacts are archived in our public GitHub repository (release tag v1.1.0) at
https://github.com/lluiseriksson/erdos-128-one-fortieth

and continuously verified on clean Ubuntu Linux runners via GitHub Actions.
12


L. Eriksson

6.1

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Pure-Stdlib AST-Audited Zero-Float Certificate Verification

The two verifiers inside verify/—verify_stage1_zero_float.py and verify_stage2_zero_
float.py, orchestrated by python -O verify/verify_all.py—use only Python 3 standard
library modules, self-audit their own AST for zero floating-point literals or references, reconstruct
all 410 uncolored N = 8 graphs, all 1,031 2-colored N = 6 graphs, all multiplication tables,
and all 96 rational-16 local cuts per Stage-1 bin from scratch, and form every PSD matrix
P
⊤ ). Table 3 reports
constructively (Qb = 10−10 Vb⊤ Vb , Rr = 10−10 Wr⊤ Wr , or Qb = k wb,k vb,k vb,k
all seven exact certificates (769,408 bytes ≈ 751.4 KB gzipped).
Table 3: Manifest of all seven exact rational certificates verified under python -O
verify/verify_all.py (zero floating-point arithmetic, pure Python 3 stdlib).
Certificate

Regime / Proved Assertion

s1_bin1.json.gz
s1_bin2.json.gz
s1_bin3.json.gz

3
89
S1, ρ ∈ [ 15 , 10
] ⇒ D2 < 2000
3
8
219
S1, ρ ∈ [ 10
, 25
] ⇒ D2 < 5000
8 3
43
S1, ρ ∈ [ 25
, 8 ] ⇒ D2 < 1000

−2.800 × 10−4
−3.178 × 10−4
−3.277 × 10−4

132,753 fb3f6ab40c...7695e1
134,074 c5a0ab8818...db2d33
129,973 0bf790df81...10648a

s2_case1_global.json.gz
s2_case2_bin1.json.gz
s2_case2_bin2.json.gz
s2_case2_bin3.json.gz

S2, x ∈ [0, 83 ], ρ ∈ [ 15 , 38 ] (no S1)
89
S2, x ∈ [ 83 , 12 ], Bin 1 (U1 = 2000
)
219
)
S2, x ∈ [ 38 , 12 ], Bin 2 (U2 = 5000
43
S2, x ∈ [ 38 , 12 ], Bin 3 (U3 = 1000
)

−2.069 × 10−7
−1.342 × 10−7
−3.746 × 10−7
−9.141 × 10−7

100,353
81,577
92,590
98,088

6.2

Worst-Case Slack Size (B) SHA-256 Prefix/Suffix

0b5a39adea...307f9b2
cbe40dd505...9c5cd
27431a21db...156b05
a8f16bb93f...c6d163

Negative-Control Mutation Audits and Semantic Exact-Graphon Audit

To rule out both vacuous acceptance and sign/normalization bugs in the Python row generators (particularly important given the O(10−7 ) Stage-2 margins), verify_all.py runs two
independent audits:
1. Mutation negative controls (--mutate): Dropping half of the local cuts in s1_bin1.json.gz
fails with witness maxh L(Hh ) = +0.0126893057 ≥ 0 at h = 399; perturbing dual weights in
s2_case1_global.json.gz fails with witness maxh Sh = +0.000572312998 ≥ 0 at h = 1029.
2. Independent zero-float semantic graphon audit (verify/ verify_ semantic_ audit. py ):
Computes the exact induced density vector p(Hh , C5 ) in Fraction arithmetic across all 410
uncolored N = 8 graphs and all 1,031 2-colored N = 6 graphs (with Max-Cut X = V1 ∪ V3 ,
Y = V2 ∪ V4 ∪ V5 ), verifies exact density identities (ρ = 2/5, x = 2/5, q = 0, j = 1/25,
D2 = 1/25), and confirms with zero violations:
• All 3,168 Stage-2 A_mc rows evaluate ≥ 0 on (C5 , X, Y ) (exact minimum 0);
• All 638 Stage-2 SH_all rows at T = 1/50 evaluate ≥ 0 with exact zero minimum (0,
confirming Proposition 4.2), all 760 DEG_cap rows at D = 2/5 vanish identically, all 56
Q_boot rows at T = 1/50 evaluate ≥ 0, and all 63 Stage-2 SOS blocks evaluate ≥ 0;
• All 96 × 3 = 288 Stage-1 rational-16 H-rooted local cuts across s1_bin1–s1_bin3 evaluate
≥ 0 identically on C5 at its true D2 (C5 ) = 1/25, and all Stage-1 analytical inequalities
match their exact closed-form graphon values on C5 (with exact zero slack on mc_K1_0).

6.3

Lean 4.31.0 Formalization and Exact Verification Boundary

The finite-graph and algebraic analytical theorems listed in Table 4 are formally proved in Lean 4
(v4.31.0, Mathlib v4.31.0) with zero sorry, zero native_decide, and only standard axioms
(propext, Classical.choice, Quot.sound), audited by CheckAxioms.lean.

13


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

Table 4:
Lean
CheckAxioms.lean).

4.31.0

formalization

inventory

(lake build && lake env lean

Module

Key Formalized Theorems

Mathematical Role

Basic.lean
BlowupPipage.lean
BlowupPipage.lean
SelfBootstrap.lean
SelfBootstrap.lean
SelfBootstrap.lean
SharpYCompletions.lean
SharpYCompletions.lean
SharpYCompletions.lean

uniform_half_bound
blowup_hasSparseHalfBound_iff
pipage_rounding_exists_half_subset
hiSet_isIndep
self_bootstrap_alpha_cap, ..._three_eighths
self_bootstrap_q_quadratic
sh_y1_algebraic, sh_y2_..., sh_y3_...
local_cut_prob_identity, rho_interval_isolation
rho_three_bin_cover, two_stage_..._assembly

Base case ρ ≤ 8T ⇒ βfrac ≤ T
Exact balanced blow-up invariance
Exact rounding for all n ≥ 1
Yhi (X) always independent
α, ∆ ≤ Dboot (T ), exact 3/8
Exact quadratic q-bound (1)
SH-Y1–SH-Y3 + C5 scalar checks
Spin identity & ρ-isolation
3-bin cover & contradiction closure

Explicit Verification Boundary. Our proof has three transparently separated layers: (1)
the Lean 4 kernel verifies every finite-graph and algebraic theorem in Table 4; (2) the pure-stdlib
zero-float Python 3 suite verifies all seven exact rational Farkas certificates, mutation controls,
and exact C5 graphon semantic soundness across all Stage-1 and Stage-2 constraint generators
(though the correspondence between prose specifications and Python row generators is audited
via exact graphon tests rather than formalized inside Lean 4); and (3) Lemma 2.4 (Lovász’s
cut-metric compactness for {0, 1}-valued extremal graphons, 2-colored Max-Cut limits, and
integral sampling of local cuts) and Proposition 5.1 are proved in prose in Sections 2 and 5.

7

Discussion and Future Directions

1 2
n completely self-containedly demonstrates that 2-colored Max-Cut flag
Establishing β(G) ≤ 40
algebras need not depend on external floating-point Max-Cut SDPs. While Garman’s unpublished
preprint [7] achieves a numerically lower bound (0.02435) by importing Balogh–Clemen–Lidický’s
published floating-point SDP (n2 /23.5 [2]), our self-contained ρ-coupled two-stage pipeline
proves 1/40 = 0.02500 end-to-end in exact rational arithmetic with zero external flag-algebra
dependencies, and naturally extends (via finer ρ-binning, k = 6 local cuts, and 2-colored N = 7)
toward pushing the self-contained zero-float bound below 0.0245.

AI Assistance Disclosure and Licensing. This work was developed by Lluis Eriksson
with computational, Lean 4 formalization, and manuscript-drafting assistance from Google
Antigravity. All mathematical proofs were audited end to end, all finite-graph and algebraic
bridges in Table 4 are formally verified in Lean 4.31.0, and all seven certificates plus semantic
graphon checks are independently verified in exact zero-float arithmetic. The manuscript is
released under CC-BY-4.0, and the code and certificates are released under the MIT License.

References
[1] Alexander A. Ageev and Maxim I. Sviridenko. Pipage rounding: A new method of
constructing algorithms with proven performance guarantee. Journal of Combinatorial
Optimization, 8(3):307–328, 2004.
[2] József Balogh, Felix Christian Clemen, and Bernard Lidický. Max cuts in triangle-free
graphs. In Extended Abstracts EuroComb 2021, volume 14 of Trends in Mathematics, pages
509–514. Birkhäuser, 2021. arXiv:2103.14179.
[3] Thomas F. Bloom. Erdős Problem #128. https://www.erdosproblems.com/128, 2026.
Accessed December 2026.

14


L. Eriksson

|

1 2
Self-Contained Proof of β(G) ≤ 40
n for Erdős Problem #128ARR-2026-2V7YEC5KJJ8M1S46

[4] Paul Erdős, Ralph Faudree, János Pach, and Joel Spencer. How to make a graph bipartite.
Journal of Combinatorial Theory, Series B, 45(1):86–98, 1988.
[5] Paul Erdős, Ralph J. Faudree, Cecil C. Rousseau, and Richard H. Schelp. A local density
condition for triangles. Discrete Mathematics, 127(1–3):153–161, 1994.
[6] Lluis Eriksson. Erdős Problem #128: Breaking the Clebsch barrier on sparse halves in
triangle-free graphs. AIRR Working Paper ARR-2026-23V2TB4BYA9GZBG2, https:
//airr.science/papers/ARR-2026-23V2TB4BYA9GZBG2/, 2026. Repository: https://
github.com/lluiseriksson/erdos-128-sparse-halves.
[7] Drew Garman. Conditional upper bound on Erdős Problem #128 via two-colored
flag algebras. Public preprint repository, https://github.com/BeaconLight-Research/
beaconlight-lean4-preprints-2027, 2026. Proves β(G) ≤ 0.02435 n2 conditionally on
the Max-Cut bound of Balogh–Clemen–Lidický (2021).
[8] Michael Krivelevich. On the edge distribution in triangle-free graphs. Journal of Combinatorial Theory, Series B, 63(2):245–260, 1995.
[9] László Lovász. Large Networks and Graph Limits, volume 60 of American Mathematical
Society Colloquium Publications. American Mathematical Society, 2012.
[10] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.
[11] Alexander A. Razborov. More about sparse halves in triangle-free graphs. Sbornik: Mathematics, 213(1):109–128, 2022. arXiv:2104.09406.

15
