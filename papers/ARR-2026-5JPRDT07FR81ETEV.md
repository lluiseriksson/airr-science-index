# Certified Hard-Core Lattice Gas Uniqueness and Strong Spatial Mixing Bounds via Zero-Grid Double-Legendre Contraction and Dynamic Weitz SAW Automata

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5JPRDT07FR81ETEV/](https://airr.science/papers/ARR-2026-5JPRDT07FR81ETEV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5JPRDT07FR81ETEV/ARR-2026-5JPRDT07FR81ETEV-v1.pdf](https://airr.science/papers/ARR-2026-5JPRDT07FR81ETEV/ARR-2026-5JPRDT07FR81ETEV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5JPRDT07FR81ETEV` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics, Probability Theory, Combinatorics, Statistical Mechanics
- **Keywords:** hard-core lattice gas, hard-square model, strong spatial mixing, Gibbs measure uniqueness, Weitz self-avoiding walk tree, Double-Legendre contraction, continuous-interval certification, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 7.25/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265jprdt07fr81etev.v1](https://n2t.net/ark:/77985/a1arr20265jprdt07fr81etev.v1)

## How to Cite

> Lluis Eriksson (2026). Certified Hard-Core Lattice Gas Uniqueness and Strong Spatial Mixing Bounds via Zero-Grid Double-Legendre Contraction and Dynamic Weitz SAW Automata. AIRR.SCIENCE, ARR-2026-5JPRDT07FR81ETEV (v1). https://airr.science/papers/ARR-2026-5JPRDT07FR81ETEV/

```bibtex
@article{arr_2026_5jprdt07fr81etev,
  author  = {Lluis Eriksson},
  title   = {{Certified Hard-Core Lattice Gas Uniqueness and Strong Spatial Mixing Bounds via Zero-Grid Double-Legendre Contraction and Dynamic Weitz SAW Automata}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5JPRDT07FR81ETEV (v1)},
  url     = {https://airr.science/papers/ARR-2026-5JPRDT07FR81ETEV/},
}
```

## Abstract

We establish new certified lower bounds on the uniqueness and Strong Spatial Mixing (SSM) fugacity threshold lambda_c(L) of the hard-core lattice gas across all four canonical crystal lattices L in {Z^2, H, T, Z^3}, proving exponential SSM throughout the entire continuous intervals lambda in (0, lambda_0(L)] without assuming monotonicity of uniqueness in lambda. On the two-dimensional square lattice Z^2 (the hard-square model), we improve the ten-year standing threshold lambda_c(Z^2) > 2.538 of Sinclair, Srivastava, Stefankovic, and Yin (2017) to lambda_c(Z^2) >= 2.580 (and already >= 2.548 using 6,700 automaton states, or >= 2.547 via a purely polynomial, logarithm-free 1-step certificate). Simultaneously, we certify lambda_c(H) >= 5.260 on the hexagonal lattice (vs. 4.9769 unpruned SSY+DCS and 5.0607 linear SSY on our pruned automaton), lambda_c(T) >= 1.433 on the triangular lattice (vs. 0.9617 rigorous Alm/SSY, 0.9965 Jensen/SSY series estimate, and 1.3551 pruned-automaton linear SSY), and lambda_c(Z^3) >= 0.906 on the three-dimensional simple cubic lattice (vs. 0.8224 rigorous Ponitz-Tittmann/SSY and 0.8998 pruned-automaton linear SSY, closing 35.8% of the gap to lambda_c^phys(Z^3) = 1.0559(1)). Our advance combines four ingredients: (i) dynamic relative straight-first turn orderings in Weitz's self-avoiding walk (SAW) tree compressed into complete finite-memory super-automata via a dropped-prefix intersection rule (slashing effective branching below sqrt(2+sqrt(2)) on H to 1.8373); (ii) sound state-dependent marginal lower bounds R_min(d) = lambda/(1+lambda)^d coupled with exact 1-dimensional Lagrange concavity reduction; (iii) two zero-grid, derivative-free contraction certificates -- a purely polynomial, logarithm-free 1-step tangent certificate (Theorem 3) and a zero-grid Double-Legendre 2-step certificate (Theorem 4) -- deduced entirely from ln x <= x - 1, with an explicit-constant SSM reduction handling boundary-layer pinnings and odd/even depths (Theorem 5); and (iv) a continuous-interval and zero-gap KKT-bracket certification theorem (Theorem 6) proving gapless interval covers of (0, lambda_0] across 18 zero-float sub-intervals with zero monotonicity assumption. All 16 core analytic inequalities are formally proved with zero axioms in standalone pure-Init Lean 4.36.0 (0 sorry, 0 warnings, 0 native_decide), and all 12 point certificates and 18 continuous-interval segments are independently audited by a stdlib-only, self-AST-audited zero-float pure-integer verifier (float_literals=0, truediv=0).

## Full Text

AIRR.SCIENCE · ARR-2026-5JPRDT07FR81ETEV v1 [Mathematical Physics] 11 Dec 2026

Certified Hard-Core Lattice Gas Uniqueness and
Strong Spatial Mixing Bounds via Zero-Grid
Double-Legendre Contraction and Dynamic Weitz
SAW Automata
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
Abstract
We establish new certified lower bounds on the uniqueness and Strong Spatial Mixing
(SSM) fugacity threshold λc (L) of the hard-core lattice gas across all four canonical crystal
lattices L ∈ {Z2 , H, T, Z3 }, proving exponential SSM throughout the entire continuous intervals
λ ∈ (0, λ0 (L)] without assuming monotonicity of uniqueness in λ. On the two-dimensional square
lattice Z2 (the hard-square model), we improve the ten-year standing threshold λc (Z2 ) > 2.538
of Sinclair, Srivastava, Štefankovič, and Yin (2017) to λc (Z2 ) ≥ 2.580 (and already ≥ 2.548
using 6,700 automaton states, or ≥ 2.547 via a purely polynomial, logarithm-free 1-step
certificate). Simultaneously, we certify λc (H) ≥ 5.260 on the hexagonal lattice (vs. 4.9769
unpruned SSY+DCS and 5.0607 linear SSY on our pruned automaton), λc (T) ≥ 1.433 on the
triangular lattice (vs. 0.9617 rigorous Alm/SSY, 0.9965 Jensen/SSY series estimate, and 1.3551
pruned-automaton linear SSY), and λc (Z3 ) ≥ 0.906 on the three-dimensional simple cubic
lattice (vs. 0.8224 rigorous Pönitz–Tittmann/SSY and 0.8998 pruned-automaton linear SSY,
closing 35.8% of the gap to λphys
(Z3 ) = 1.0559(1)).
c
Our advance combines four ingredients: (i) dynamic relative straight-first turn orderings in
Weitz’s self-avoiding walk (SAW) tree compressed into complete finite-memory p
super-automata
√
via a dropped-prefix intersection rule (slashing effective branching below 2 + 2 on H
to µ̃16 = 1.8373); (ii) sound state-dependent marginal lower bounds Rmin (d) = λ/(1 + λ)d
coupled with exact 1-dimensional Lagrange concavity reduction; (iii) two zero-grid, derivativefree contraction certificates—a purely polynomial, logarithm-free 1-step tangent certificate
(Theorem 3) and a zero-grid Double-Legendre 2-step certificate (Theorem 4)—deduced entirely
from ln x ≤ x − 1, with an explicit-constant SSM reduction handling boundary-layer pinnings
and odd/even depths (Theorem 5); and (iv) a continuous-interval and zero-gap KKT-bracket
certification theorem (Theorem 6) proving gapless interval covers of (0, λ0 ] across 18 zero-float subintervals with zero monotonicity assumption. All 16 core analytic inequalities are formally proved
with zero axioms in standalone pure-Init Lean 4.36.0 (0 sorry, 0 warnings, 0 native_decide),
and all 12 point certificates and 18 continuous-interval segments are independently audited by a
stdlib-only, self-AST-audited zero-float pure-integer verifier (float_literals=0, truediv=0).

1

Introduction and Main Results

The hard-core lattice gas (or independent-set model) at fugacity λ > 0 on a finite graph G = (V, E)
assigns to every independent set I ⊆ V the Gibbs probability
µG,λ (I) =

λ|I|
,
ZG (λ)

ZG (λ) =

X

λ|I| .

(1)

I∈I(G)

Determining the critical fugacity λc (L) below which the infinite-volume Gibbs measure on a crystal
lattice L is unique and satisfies exponential Strong Spatial Mixing (SSM) is a benchmark problem
1


in mathematical statistical physics and theoretical computer science. On the square lattice Z2 (the
hard-square model), transfer-matrix and Monte Carlo studies place the physical order–disorder
transition at λphys
(Z2 ) ≈ 3.796255 [10], yet rigorous uniqueness and coexistence bounds remain
c
widely separated.
On the uniqueness (subcritical) side, Weitz [1] introduced the self-avoiding walk (SAW) tree
TSAW (G, v), establishing λc (∆) = (∆ − 1)∆−1 /(∆ − 2)∆ for graphs of maximum degree ∆ (giving
λc (Z2 ) ≥ 27/16 = 1.6875). Combining Weitz’s tree with damped correlation-decay potentials
and finite-memory SAW pruning, Restrepo, Shin, Tetali, Vigoda, and Yang [2] proved λc (Z2 ) >
2.3882; Vera, Vigoda, and Yang [3] reached 2.48; and Sinclair, Srivastava, Štefankovič, and
Yin [4] introduced the optimal potential ψ(R) = (R(1 + R))−1/2 and connective-constant theorem
λtree (µ) = µµ /(µ − 1)µ+1 , achieving the ten-year standing record λc (Z2 ) > 2.538 via a pruned SAW
branching bound µ̃ ≤ 2.429. On the phase-coexistence (supercritical) side, Blanca, Chen, Galvin,
Randall, and Tetali [11] proved non-uniqueness for λ > 5.3506.
For the other canonical crystal lattices—the hexagonal (honeycomb) lattice H (∆ = 3,
λphys
≈ 7.92), √
the triangular (hard-hexagon) lattice T (∆ = 6, exact Baxter critical fugacity
c
phys
λc
= (11 + 5 5)/2 ≈ 11.0902 [6]), and the three-dimensional simple cubic lattice Z3 (∆ = 6,
phys
λc
= 1.0559(1) [12, 13])—evaluating λtree (µ) at unpruned connective constants yields the natural
unpruned SSY baselines:
q

• H: exact connective constant µ(H) =
q
√
λtree ( 2 + 2) = 4.9769 (rigorous);

2+

√

2 (Duminil-Copin and Smirnov [5]) gives

• T: Alm’s rigorous upper bound µ(T) ≤ 4.25152 [8] gives λtree (4.25152) = 0.9617 (rigorous),
while Jensen’s non-rigorous series-extrapolation estimate µ(T) ≈ 4.1508 [9] gives 0.9965;
• Z3 : Pönitz and Tittmann’s rigorous upper bound µ(Z3 ) ≤ 4.7387 [7] gives λtree (4.7387) =
0.8224 (rigorous).
To separate the gain from our dynamic relative-order pruning automata from the gain of our
nonlinear 1-step and 2-step certificates, Table 1 also reports the linear SSY formula λtree (µ̃M )
evaluated directly on our same pruned automata.
Theorem 1 (Certified Continuous-Interval Uniqueness and SSM on Z2 , H, T, Z3 ). Without assuming monotonicity of uniqueness in λ, the hard-core model exhibits exponential Strong Spatial
Mixing (with explicit constant in Theorem 5) and a unique infinite-volume Gibbs measure for every
real fugacity λ in the following gapless zero-float-certified continuous intervals (verified segment by
segment in Table 3):
2580
1. 2D Square lattice Z2 : λ ∈ 0, 1000
= (0, 2.580] (7 continuous segments using Theorem 3
with smin = 0 on (0, 2.000] and Theorem 4 up to M = 11, 41,012 states), improving SSY [4]
(2.538) by +0.042 (+1.7%) and exceeding λtree (µ̃11 ) = 2.4551 on the same automaton by +0.125;
also (0, 2.548] at M = 9 (6,700 states) and point-certified λ = 2.547 via the logarithm-free
polynomial 1-step certificate (Theorem 3, M = 12, 100,971 states).


5260
2. 2D Hexagonal lattice H: λ ∈ 0, 1000
= (0, 5.260] (6 continuous segments up to M = 16,
28,284 states), improving unpruned SSY+DCS (4.9769) by +0.283 (+5.7%) and prunedautomaton linear SSY λtree (µ̃16 ) = 5.0607 by +0.199; also point-certified λ = 5.120 via
Theorem 3 (M = 14).


1433
3. 2D Triangular lattice T: λ ∈ 0, 1000
= (0, 1.433] (3 continuous segments at M = 6,
3,329 states), combining dynamic S-first SAW pruning (λtree (µ̃6 ) = 1.3551 vs. 0.9617 rigorous
Alm/SSY and 0.9965 Jensen/SSY series estimate) with +0.078 from Theorem 4; also pointcertified λ = 1.401 via Theorem 3 (M = 6).


906
4. 3D Cubic lattice Z3 : λ ∈ 0, 1000
= (0, 0.906] (2 continuous segments at M = 5,
3,102 states), combining S-first SAW pruning (λtree (µ̃5 ) = 0.8998 vs. 0.8224 rigorous Pönitz–


2


Table 1: Certified hard-core uniqueness and SSM lower bounds across four crystal lattices, separating
unpruned SSY baselines, linear SSY λtree (µ̃M ) on our pruned automata, Theorem 3 (1-step zerolog), and Theorem 4 (2-step Double-Legendre).
Lattice ∆ Weitz
Z2
H
T
Z3

4
3
6
6

Unpruned SSY Pruned SSY Thm. 3 (1S) Thm. 4 (2S)

1.6875
2.5380∗
4.0000
4.9769
0.7629 0.9617† /0.9965‡
0.7629
0.8224

2.4551
5.0607
1.3551
0.8998

2.547
5.120
1.401
0.902

2.580
5.260
1.433
0.906

Gain vs. Base

λphys
c

+0.042 (+1.7%)
≈ 3.7963
+0.283 (+5.7%)
≈ 7.92
+49.0%† / + 43.8%‡
11.0902
+0.084 (+10.2%) 1.0559(1)

∗ Published SSY [4] pruned Z2 record (µ̃ ≤ 2.429). † Rigorous Alm [8] µ(T) ≤ 4.25152. ‡ Non-rigorous Jensen [9] series estimate

µ(T) ≈ 4.1508.

Tittmann/SSY) with +0.006 from Theorem 4, closing 35.8% of the gap to λphys
(Z3 ) = 1.0559(1);
c
also point-certified λ = 0.902 via Theorem 3 (M = 5).
Scope and attribution. Our bounds improve subcritical uniqueness and SSM thresholds on
Z2 , H, T, Z3 , building directly upon Weitz’s SAW tree recursion [1] and the potential ψ(R) =
(R(1 + R))−1/2 of Sinclair et al. [4]. We do not claim to close the gap to λphys
(Z2 ) ≈ 3.796
c
or improve the coexistence upper bound 5.3506 [11]. To our knowledge, no prior pruned-SAW
uniqueness bounds were published for H, T, or Z3 ; accordingly, the unpruned SSY baselines in
Table 1 come from substituting published connective-constant bounds into SSY’s theorem, while the
pruned-automaton column λtree (µ̃M ) explicitly separates the pruning gain (+0.359 on T, +0.077
on Z3 ) from the nonlinear 1-step and 2-step contraction gains (+0.125 on Z2 , +0.199 on H, +0.078
on T, +0.006 on Z3 ).

2

Dynamic Relative-Order Weitz Automata and Sound Marginals

2.1

Weitz’s recursion with dynamic local neighbor orderings

For a finite subgraph G = (V, E) of a lattice L, a vertex v ∈ V , and any boundary pinning
σΛ : Λ → {0, 1} on Λ ⊆ V \ {v}, let R(G, v; σΛ ) = µG,λ (v ∈ I | σΛ )/µG,λ (v ∈
/ I | σΛ ) ∈ [0, λ] ∪ {∞}
denote the marginal occupation ratio at v. By Weitz’s theorem [1], for any choice of ordering
(u1 , . . . , ud ) of the unpinned neighbors of v in G, the marginal ratio satisfies the exact telescoping
recursion
d
Y
1
R(G, v; σΛ ) = λ
,
(2)
(k)
k=1 1 + R(Gk , uk ; σΛ )
where Gk := G \ {v, u1 , . . . , uk−1 } deletes both v and all earlier siblings u1 , . . . , uk−1 (which are
permanently pinned unoccupied in the k-th subproblem). Because (2) is an exact graph identity at
every node independently, the neighbor ordering (u1 , . . . , ud ) may be chosen dynamically at every
tree node as a function of the incoming path history in TSAW (G, v).

2.2

Relative straight-first finite-memory pruning automata

Instead of fixed compass orderings (which break rotational symmetry and inflate state counts by
4×), we employ rotationally invariant dynamic relative straight-first turn orderings. At depth 1
(immediately after the root edge v0 → v1 ), we fix the initial ordering convention tprev := −1:
1. 2D Square lattice Z2 (Same-turn-first, S-first): Headings h ∈ {0, 1, 2, 3} correspond to
(+1, 0), (0, +1), (−1, 0), (0, −1), and non-backtracking relative turns are t ∈ {0, 1, 2} = {S, L, R}
with ∆h ∈ {0, +1, +3} (mod 4). If the previous turn was R (tprev = 2), children are ordered
S < R < L; otherwise S < L < R.

3


2. 2D Hexagonal lattice H (Alternating-turn-first): On axial coordinates (q, r) with the 6
unit headings (1, 0), (0, 1), (−1, 1), (−1, 0), (0, −1), (1, −1), each non-backtracking step turns by
+60◦ (t = 0) or −60◦ (t = 1). If tprev = 0 we order 1 < 0; otherwise 0 < 1.
3. 2D Triangular lattice T (S-first symmetric): Using the 6 axial headings, non-backtracking
turns t ∈ {0, 1, 2, 3, 4} have increments {0, +1, +5, +2, +4} (mod 6), ordered S < L60 < R60 <
L120 < R120 (independent of tprev ).
4. 3D Cubic lattice Z3 (S-first cyclic-axis ordering): Headings d ∈ {0, 1, 2, 3, 4, 5} correspond to +ex , −ex , +ey , −ey , +ez , −ez (with opposite direction d ⊕ 1). Given incoming heading
din , the 5 non-backtracking outgoing directions are ordered by the explicit table OUT3 [din ]:
OUT3 [0] = (0, 2, 3, 4, 5),

OUT3 [1] = (1, 2, 3, 4, 5),

OUT3 [2] = (2, 4, 5, 0, 1),

OUT3 [3] = (3, 4, 5, 0, 1),

OUT3 [4] = (4, 0, 1, 2, 3),

OUT3 [5] = (5, 0, 1, 2, 3),

which places the straight step din first, followed by the two ±-pairs on the next two coordinate
axes cyclically (independent of earlier turns beyond din ).
Dropped-prefix intersection rule for sound finite-memory truncation. At memory depth
M ≥ 1, a state s = (t1 , . . . , tM ) records the last M relative turns (on Z2 , H, T) or the last M
absolute step directions (d1 , . . . , dM ) ∈ {0, . . . , 5}M (on Z3 ) of a walk at depth ℓ ≥ M + 1 (or
ℓ ≥ M on Z3 ). Crucially, for any history-dependent rule whose ordering depends on the preceding
step t0 (or d0 ), which is dropped upon truncating to length M , forbidding an earlier sibling at
the oldest window position idx = 0 is sound only for siblings that precede t1 under every possible
dropped predecessor:
• On Z2 , the intersection of S < L < R and S < R < L places only S (t = 0) strictly before both
L and R; hence at idx = 0 we forbid only the forward vertex S whenever t1 ̸= 0 (never L).
• On H, the intersection of 0 < 1 and 1 < 0 is empty; hence at idx = 0 we forbid no siblings.
• On Z3 , the incoming heading d0 prior to d1 is unknown at idx = 0, and the intersection of
earlier-sibling sets over all d0 =
̸ d1 ⊕ 1 is empty; hence at idx = 0 we forbid no siblings (only
the visited origin vertex itself).
• On T, the relative ordering is memoryless and exact at every idx ≥ 0.
All automata AM = (SM , adjM ) are built as the complete, untruncated reachable closure of all
valid initial M -step windows under these transition rules: on Z2 , H, T we expand from the empty
relative-turn prefix of length 0 up to length M , and on Z3 we explicitly seed all 6 initial root
directions d1 ∈ {0, 1, 2, 3, 4, 5} and expand up to length M (zero state-count capping; e.g. Z2 at
M = 12 closes at 100,971 states and Z3 at M = 5 closes at 3,102 states).
Proposition 1 (Finite-Memory Super-Tree Soundness at Depths ℓ ≥ M + 1). Let G ⊆ L be any
finite subgraph, v ∈ V (G), and σΛ any boundary pinning. Every node u of TSAW (G, v; σΛ ) at depth
ℓ ≥ M + 1 maps to a unique automaton state s(u) ∈ SM determined by its last M relative turns
(on Z2 , H, T) or last M absolute step directions (on Z3 ), such that the set of surviving unpinned
children of u in TSAW (G, v; σΛ ) embeds as a subset S ⊆ adjM [s(u)].
Proof. We check two claims purely from the definitions above: (1) every walk prefix of length
ℓ0 = M + 1 on Z2 , H, T (resp. ℓ0 = M on Z3 ) in TSAW (L, v) maps to a state in the initial seed
of SM , and (2) whenever a walk w of length ℓ ≥ ℓ0 maps to s(w) ∈ SM , every child w′ of w in
TSAW (G, v; σΛ ) satisfies s(w′ ) ∈ adjM [s(w)].
For (1), on Z2 , H, T a depth-(M + 1) walk consists of one root edge v0 → v1 followed by M
relative turns (t1 , . . . , tM ). At each prefix length j ∈ {0, . . . , M −1}, the true Weitz forbidden-vertex
4


set Ftrue (v0 , t1 , . . . , tj ) contains the root v0 , all visited vertices v1 , . . . , vj , and all earlier siblings
at every step 1 ≤ i ≤ j under the exact convention tprev = −1 at i = 1. By construction of
the dropped-prefix intersection rule, the automaton’s forbidden-vertex set Faut (t1 , . . . , tj ) omits
v0 and at idx = 0 includes only siblings that are also earlier siblings under tprev = −1; hence
Faut (t1 , . . . , tj ) ⊆ Ftrue (v0 , t1 , . . . , tj ) for every j. Therefore every true depth-(M + 1) walk passes
every prefix test and lies in the seed of SM . On Z3 , a depth-M walk begins with some root direction
d1 ∈ {0, 1, 2, 3, 4, 5}, all 6 of which are explicitly included in the length-1 seed; at every prefix length
j ∈ {1, . . . , M − 1}, Faut (d1 , . . . , dj ) forbids the visited vertices and the exact OUT3 [di−1 ] earlier
siblings for 2 ≤ i ≤ j while forbidding no siblings at i = 1, so Faut (d1 , . . . , dj ) ⊆ Ftrue (d1 , . . . , dj ).
Hence every true depth-M walk in TSAW (Z3 , v) lies in the seed of SM , and by one induction step
every depth-(M + 1) walk lies in SM .
For (2), let w have depth ℓ ≥ ℓ0 with suffix window s(w) of length M . Relative to the starting
vertex of the M -step window, every vertex forbidden by the automaton transition check is either
one of the M visited vertices in the window (which is visited by w), an earlier sibling at step
idx ∈ {1, . . . , M − 1} (whose predecessor tidx−1 or didx−1 is explicitly recorded in s(w), so the
ordering is exact), or—at idx = 0—an earlier sibling under every possible dropped predecessor
(hence necessarily an earlier sibling under the actual predecessor in w). Thus Faut (s(w)) ⊆ Ftrue (w),
so every non-backtracking extension allowed in TSAW (L, v) is present in adjM [s(w)]. Because SM
is closed under all adjM -transitions, s(w′ ) ∈ SM follows by induction on ℓ. Finally, restricting
to a finite subgraph G ⊆ L and adding unoccupied pinnings in σΛ only removes children, so the
surviving children form a subset S ⊆ adjM [s(w)].
Proposition 2 (Soundness of State-Dependent Marginal Lower Bounds Rmin (d)). For every
surviving unpinned node c of TSAW (G, v; σΛ ) at depth ℓ ≥ M + 1 in automaton state sc ∈ SM
with out-degree dc = |adjM [sc ]| that has no occupied-pinned neighbor in σΛ , its marginal ratio Rc
satisfies
s

λ
≤ Rc ≤ λ,
Rmin (dc ) :=
(1 + λ)dc
where smax :=

λ/(1 + λ) and smin (d) :=

p

and hence

smin (dc ) ≤

Rc
≤ smax ,
1 + Rc

(3)

Rmin (d)/(1 + Rmin (d)).

p

Proof. By Proposition 1, c has r ≤ dc surviving children with ratios Rj ∈ [0, λ] (including leaves
Q
r = 0, where Rc = λ). Hence Rc = λ rj=1 (1 + Rj )−1 ≥ λ(1 + λ)−r ≥ λ(1 + λ)−dc = Rmin (dc ), and
Rc ≤ λ since 1 + Rj ≥ 1. Monotonicity of R 7→ R/(1 + R) = 1 − (1 + R)−1 on (0, ∞) yields the
s-bounds.

3

Derivative-Free Analytic Core and Explicit SSM Reduction

√
R
Following Sinclair et al. [4], let ϕ(R) := 0R (t(1 + t))−1/2 dt = 2 arsinh( R) be the SSY potential
with derivative ψ(R) = (R(1 + R))−1/2 . Note that
√ ϕ is strictly increasing and maps [0, λ] onto
[0, Φmax (λ)] with finite range Φmax (λ) := 2 arsinh( λ). Differentiating (2) in ϕ-coordinates yields
the exact 1-step Jacobian entry
∂ϕ(Rv )
=
∂ϕ(Rk )

s

Rv
1 + Rv

s

Rk
1 + Rk

v
u
u
= t

λ j∈S (1 − s2j )
Q
sk ,
1 + λ j∈S (1 − s2j )
Q

(4)

where sk := Rk /(1 + Rk ) ∈ [smin (dk ), smax ], so 1/(1+Rk ) = 1−s2k = e−yk with yk := ln(1+Rk ) =
− ln(1 − s2k ) > 0. For a positive state-weight vector w : SM → (0, ∞), define the 1-step and 2-step
p

5


nonlinear contraction operators
s

(Tλ w)s :=
(2)
(Tλ w)s

max

λ k∈S (1 − s2k ) X
Q
wk sk ,
1 + λ k∈S (1 − s2k ) k∈S
Q

sup

∅̸=S⊆adjM [s] sk ∈[smin (dk ),smax ]

:=

v
u
u
t

sup
(yu )u∈adjM [s]

λe−

P

1 + λe−

u

yu

P
u

Qu (yu ),

X
yu

(5)
(6)

u∈adjM [s]

where a pruned child takes yu = 0, Qu (0) = 0, a leaf child takes yu = ln(1 + λ) and Qu = 0, and
an active child with yu = ln(1 + λPu ) satisfies
Qu (yu ) = (1 − e−yu ) Φu

−1
,
λ

 yu

e


Φu (P ) :=

max

sup

X

∅̸=S⊆adjM [u] sg ∈[smin (dg ),smax ]

Q
g∈S

(1−s2g )=P

wg sg .

(7)

g∈S

All analytic reductions below follow algebraically from the single inequality ln x ≤ x − 1 (∀x > 0),
without derivatives or grid discretization.
Lemma 1 (Algebraic Secant-Concavity and Clamped KKT Tangent Bound). For all s, s∗ ∈ (0, 1),
1 − s∗2
s ≤ s +
2s∗
∗

1 − s2
1−
1 − s∗2

!

1 − s∗2
1 − s2
≤ s −
ln
2s∗
1 − s∗2

!

∗

(8)

.

Consequently, for any w ≥ 0, c ≥ 0, and s∗ ∈ (0, 1) satisfying the clamped KKT condition
w(1 − s∗2 ) = cs∗ ∨ s ≤ s∗ ∧ cs∗ ≤ w(1 − s∗2 ) ∨ s∗ ≤ s ∧ w(1 − s∗2 ) ≤ cs∗ ,


2

1−s
one has ws ≤ ws∗ − 2c ln 1−s
∗2 . Summing over any finite subset S with P =
Q
P
∗
∗2
∗
P = k∈S (1 − sk ), and S = k∈S wk s∗k gives


X

wk sk ≤ S ∗ −

k∈S

(9)


2
k∈S (1 − sk ),

Q

c
P
ln
.
2
P∗


(10)
∗2

2

∗ 2

(s−s )
1−s
≥ 0.
Proof. The first inequality in (8) is the exact algebraic identity s∗ + 1−s
2s∗ (1− 1−s∗2 )−s =
2s∗
The second applies 1 − r ≤ − ln r to r = (1 − s2 )/(1 − s∗2 ) > 0. In the upper-clamp branch s ≤ s∗
∗2
c
we have r ≥ 1 (ln r ≥ 0), so −w 1−s
branch s∗ ≤ s we have
2s∗ ln r ≤ − 2 ln r; in the lower-clamp
P
Q
r ≤ 1 (ln r ≤ 0), yielding the same bound. Summing over k ∈ S uses ln rk = ln rk .

Theorem 2 (Universal Log-AM-GM Inequality). For all α > 0 and u > 0 such that t :=
ln u
1 − 2(1+α)
≥ 0,

2
ln u
α
αu
1−
≤
.
(11)
1 + αu
2(1 + α)
1+α
√
1+αu
Proof. Set θ := (1 + α)−1 ∈ (0, 1) and M := u(1+α)
= uθ + (1 − θ) > 0, with m = M > 0. Taking
the θ, (1 − θ) convex combination of ln((uM )−1 ) ≤ (uM )−1 − 1 and ln(M −1 ) ≤ M −1 − 1 gives
−θ ln u−ln M ≤ θ/u+(1−θ)
−1 = 0. Since ln M = 2 ln m, dividing by 2 yields − 2θ ln u ≤ ln m ≤ m−1,
M
αu
hence 0 ≤ t ≤ m. Squaring gives t2 ≤ M , and multiplying by 1+αu
> 0 yields (11).
Theorem 3 (Zero-Logarithm 1-Step Tangent Contraction Certificate). Fix a subset S ⊆ adjM [s]
and any multiplier c > 0. Let s∗k ∈ [smin (dk ), smax ] be the unique clamped KKT witnesses for (wk , c),
Q
P
∗
∗
with P ∗ = k∈S (1 − s∗2
k∈S wk sk . If the purely polynomial certificate inequality
k ) and S =
c (1 + λP ∗ ) ≥ S ∗
holds, then for every (sk )k∈S ∈

k∈S [smin (dk ), smax ] with P =

Q



(12)
2
k∈S (1 − sk ),

Q

2

λP  X
wk sk  ≤ c2 λP ∗ (1 + λP ∗ ).
1 + λP k∈S
6

(13)


Proof. Set α := λP ∗ and u := P/P ∗ , so αu = λP . Combining (10) and (12) gives 0 ≤ k∈S wk sk ≤
P
ln u
λP
S ∗ − 2c ln u ≤ c(1 + α)(1 − 2(1+α)
). Squaring and applying Theorem 2 yields 1+λP
( wk sk )2 ≤
α 2
2
2
1+α c (1 + α) = c α(1 + α).
P

Theorem 4 (Zero-Grid Double-Legendre 2-Step Contraction Certificate). Fix λ > 0, weights
w > 0, and an outer Legendre multiplier η ≥ 0 at parent state s ∈ SM .
1. (Inner Bound, c > 0): For any child u ∈ adjM [s], non-empty grandchild subset S ⊆ adjM [u],
Q
P
∗
∗
and c ≥ 0 with clamped KKT witnesses s∗g , u∗ := λ g∈S (1 − s∗2
g ), and S :=
g∈S wg sg : if
( 2c + η)(1 + u∗ ) ≥ S ∗ , then for all uval = λP > 0,
uval X
wg sg − η ln(1 + uval ) ≤
1 + uval g∈S


c
+ η u∗ − η ln(1 + u∗ ).
2


(14)

2. (Inner Boundary Bound, c = 0): Set ulo := λ(1 + λ)−|S| and S0 := smax
η(1 + ulo ) ≥ S0 , then for all uval ≥ ulo ,
uval X
ulo
wg sg − η ln(1 + uval ) ≤
S0 − η ln(1 + ulo ).
1 + uval g∈S
1 + ulo

P

g∈S wg .

If

(15)

3. (Outer Bound): Let Hu (η) ≥ 0 upper-bound the maximum of 0 and the bounds (14)–(15)
P
over all ∅ =
̸ S ⊆ adjM [u], and set A := u∈adjM [s] Hu (η).
(2)

• If η > 0 and v ∗ ∈ (0, λ] satisfies 2η(1 + v ∗ ) − η ln(λ/v ∗ ) ≥ A, then (Tλ w)s
v ∗ ).
(2)

• If η = 0 or 2η(1 + λ) ≤ A, then (Tλ w)s

2

2

≤ 4η 2 v ∗ (1 +

λ
≤ 1+λ
A2 .

Proof. For (1), Lemma 1 and the hypothesis give g∈S wg sg ≤ ( 2c + η)(1 + u∗ ) − 2c ln(uval /u∗ ), and
subtracting the resulting upper bound on the LHS of (14) from the RHS yields the exact identity
P

c uval
RHS − LHS =
2 1 + uval
For (2),

P


u∗
u∗
− 1 − ln
uval
uval


+η


1 + u∗
1 + u∗
− 1 − ln
1 + uval
1 + uval


≥ 0.

1 + ulo
− 1−
1 + uval


≥ 0.

wg sg ≤ S0 and the analogous identity gives

uval − ulo
1 + uval
RHS − LHS = η(1 + ulo ) − S0
+ η ln
(1 + uval )(1 + ulo )
1 + ulo
 


For (3), note that a pruned child (yu = 0, Qu = 0) satisfies Qu − ηyu = 0 ≤ Hu (η) and a leaf
child (Su = ∅, yu = ln(1 + λ) > 0, Qu = 0) satisfies Qu − ηyu = −η ln(1 + λ) ≤ 0 ≤ Hu (η) since
P
η ≥ 0. Summing Qu (yu ) − ηyu ≤ Hu (η) over u ∈ adjM [s] gives u Qu (yu ) ≤ ηY + A where
P
Y = u yu ≥ 0 and v := λe−Y ∈ (0, λ], so Y = ln(λ/v). The interior case follows from Theorem 3
with (c, λ, P, P ∗ ) 7→ (2η, 1, v, v ∗ ); the boundary case 2η(1 + λ) ≤ A follows from Theorem 2 at
(α, u) = (λ, v/λ) because ln(λ/v) = − ln(v/λ) ≥ 0 implies η ln(λ/v) + A ≤ A(1 − ln(v/λ)
2(1+λ) ).
We now give the complete, explicit-constant reduction from weighted k-step automaton contraction (k ∈ {1, 2}) to Strong Spatial Mixing, explicitly resolving boundary-layer occupied pinnings
and odd/even depth parity.
Theorem 5 (Weighted Automaton Contraction =⇒ Explicit Strong Spatial Mixing). Suppose
(k)
k ∈ {1, 2}, w : SM → (0, ∞), and 0 ≤ ρ̄ < 1 satisfy (Tλ w)s ≤ ρ̄k ws for every state s ∈ SM . Then
for every finite subgraph G ⊆ L, every vertex v ∈ V (G), every integer L ≥ M + 6, and any two
boundary pinnings σ1 , σ2 on Λ ⊆ V (G) \ {v} that agree on all vertices at graph distance < L from
v,
µG,λ (v ∈ I | σ1 ) − µG,λ (v ∈ I | σ2 ) ≤ C(λ, M, w, ρ̄) ρ̄L ,
(16)
where
C(λ, M, w, ρ̄) :=

√
maxs∈SM ws
4
√ ∆M +1
arsinh( λ) ρ̄−(M +6) .
mins∈SM ws
3 3
7

(17)


(b) Double-Legendre Supporting Bound (λ = 2.58)

(a) Exact Algebraic Concavity Core (Lemma 1)
1.2

2-Step Child Influence Qc(yc)

1.2

s = √ R/(1 + R)

1.0
0.8
0.6
g(y) = √ 1

− e−y (strictly concave)
Algebraic envelope s * + 1 2s− s (1 − e−(y − y ))
Lemma 1 KKT tangent s * + c2 (y − y * )

0.4

*

*2

*

0.2

Tangency (y * , s * ) = (0.70, 0.71)

0.0

0.5

1.0

1.5

1.0
0.8
0.6
0.4
0.2
0.0

2.0

Child response Qc(y) = (1 − e−y)Φc((ey − 1)/λ)
Theorem 4(1) dual bound ηy + Hc(η) (η = 0.42)
Pruned (y = 0) & Theorem 4(1) tangency

0.0

0.2

0.4

y = ln(1 + R)

0.6

0.8

1.0

1.2

yc = ln(1 + Rc)

Figure 1: Analytic geometry of Lemma
1 and Theorem 4: (a) exact algebraic quadratic envelope
√
and KKT tangent line for g(y) = 1 − e−y ; (b) 2-step child influence curve Qc (y) at λ = 2.58 and
its zero-grid Double-Legendre supporting line ηy + Hc (η).
Proof. Let δ(u) := |ϕ(R(u; σ1 )) − ϕ(R(u; σ2 ))| denote the ϕ-discrepancy at node u of TSAW (G, v).
Because R ∈ [0, λ] for every unpinned node u (and pinned
vertices at distance < L agree identically
√
under σ1 , σ2 ), we have δ(u) ≤ Φmax (λ) = 2 arsinh( λ) at all unpinned nodes. Set Ltop := M + 1,
let m := ⌊(L − 4 − Ltop )/k⌋ ≥ 0, and set Lbot := Ltop + km. Notice that Lbot ≤ L − 4 and
km ≥ L − 4 − (M + 1) − (k − 1) ≥ L − M − 6 for both k = 1 and k = 2 (handling odd and even L
uniformly).
Step 1 (Interior MVT contraction free of boundary-layer pinning artefacts). Consider any
node u of TSAW (G, v) at depth ℓ ∈ [Ltop , Lbot − k]. Every child c of u lies at depth ℓ + 1 ≤ L − 3,
every grandchild g lies at depth ℓ + 2 ≤ L − 2, and every neighbor of c or g lies at depth
≤ L − 1 < L. Because σ1 and σ2 agree identically on all vertices at graph distance < L from v,
any child c (or grandchild g) either has an occupied-pinned neighbor in both σ1 and σ2 —forcing
Rc (σ1 ) = Rc (σ2 ) = 0 identically, so c contributes 0 to δ(u) and factor 1 to (2) and is omitted
from the active subset S—or has no occupied-pinned neighbor in either σ1 or σ2 . In the latter
case, by Proposition 2, both endpoints Rc (σ1 ), Rc (σ2 ) lie in [Rmin (dc ), λ]. By strict monotonicity
of ϕ, the entire linear interpolating segment ϕc (t) = (1 − t)ϕ(Rc (σ1 )) + tϕ(Rc (σ2 )) (t ∈ [0, 1]) has
Rc (t) := ϕ−1 (ϕc (t)) ∈ [Rmin (dc ), λ].
Applying the Mean Value Theorem along t ∈ [0, 1] to the 1-step map Fu (ϕc1 , . . . , ϕcr ) =
Q
P
ϕ(λ j (1 + ϕ−1 (ϕcj ))−1 ) gives a point t∗ ∈ (0, 1) with δ(u) ≤ c∈S |∂Fu /∂ϕc |(t∗ ) δ(c). When
k = 1, substituting δ(c) ≤ Aj ws(c) and maximizing over sc (t∗ ) ∈ [smin (dc ), smax ] gives δ(u) ≤
(2)

(Tλ w)s(u) Aj ≤ ρ̄ws(u) Aj . When k = 2, applying the MVT directly to the 2-step composition Fu
yields the chain-rule Jacobian entry at t∗ ∈ (0, 1):
∂ϕ(Ru ) ∂ϕ(Rc )
·
=
∂ϕ(Rc ) ∂ϕ(Rg )

s

Ru
1 + Ru

s

Rc
1 + Rc

! s

Rc
1 + Rc

s

Rg
1 + Rg

s

!

=

Ru
Rc
1 + Ru 1 + Rc

s

Rg
,
1 + Rg

Rc
where the middle factor 1+R
= 1 − e−yc matches (7) exactly (and any grandchild with δ(g) = 0
c
(2)

only increases g∈Sc wg sg while preserving Pc ), giving δ(u) ≤ (Tλ w)s(u) Aj ≤ ρ̄2 ws(u) Aj .
Step 2 (Induction across m blocks, root prefix, and Lipschitz conversion). At depth Lbot , every
unpinned node u satisfies δ(u) ≤ Φmax (λ) ≤ (Φmax (λ)/ mins ws ) ws(u) . Inducting upward m times
P

(k)

(by positive homogeneity of Tλ ) yields at depth Ltop = M + 1:
δ(u) ≤

√
Φmax (λ) km
maxs ws
ρ̄ ws(u) ≤
2 arsinh( λ) ρ̄L−M −6 .
mins ws
mins ws
8


Across
the M + 1 prefix layers 0 ≤ ℓ < M + 1, every 1-step Jacobian entry (4) satisfies
q
q
Ru
Rc
M +1 max
depth(u)=M +1 δ(u). Finally,
1+Ru
1+Rc ≤ 1, so the root discrepancy satisfies δ(v) ≤ ∆
R
the marginal occupation probability p(R) = 1+R
satisfies


dp
dϕ

2

=

R
4
≤
3
(1 + R)
27

since

4(1 + R)3 − 27R = (2R − 1)2 (R + 4) ≥ 0

(∀R ≥ 0).

2
Hence |p(R(v; σ1 )) − p(R(v; σ2 ))| ≤ 3√
δ(v), establishing (16)–(17).
3

Because monotonicity of uniqueness in λ is not established in general on crystal lattices—and
Rmin (d; λ) = λ/(1 + λ)d is non-monotone in λ for d ≥ 2—a single-point certificate at λ = λ0 does
not by itself establish SSM for λ < λ0 . Moreover, a pure-integer verifier cannot represent irrational
interior KKT roots s∗k (c) exactly. The next theorem resolves both issues simultaneously with zero
approximation gap and zero monotonicity assumptions.
Theorem 6 (Continuous-Interval Certification and Zero-Gap KKT Bracket Bridge). Let 0 <
λlo ≤ λhi and let [sk,lo , sk,hi ] ⊆ (0, 1) be rational intervals enclosing the exact real clamped KKT
witnesses s∗k (c) ∈ [sk,lo , sk,hi ] for every k ∈ S (certified by exact sign change of the strictly antitone
KKT residual wk (1 − s2 ) − cs), with directed bounds
0 < Plo ≤

Y

(1 − s2k,hi ) ≤ P ∗ ≤

k∈S
∗

S =

X

Y

(1 − s2k,lo ) ≤ Phi ,

k∈S

wk s∗k

k∈S

≤

X

wk sk,hi ≤ Shi .

k∈S

1. (Algebraic Endpoint Minimum of Rmin ): For every integer d ≥ 0 and every real λ ∈
[λlo , λhi ],
Rmin (d; λ) =


λ
int
≥ min Rmin (d; λlo ), Rmin (d; λhi ) =: Rmin
(d).
d
(1 + λ)

(18)

Hence [smin (d; λ), smax (λ)] embeds into [sint
min (d), smax (λhi )] on [λlo , λhi ] (and into [0, smax (λhi )]
on (0, λhi ]).
2. (Zero-Gap 1-Step Interval-Bracket Bridge): If Shi ≤ c(1 + λhi Plo ) with c > 0, then for
every real λ ∈ (0, λhi ] and every (sk )k∈S in the enlarged box,


2

λP  X
wk sk  ≤ c2 λhi Phi (1 + λhi Phi ).
1 + λP k∈S

(19)

In particular, setting smin ≡ 0 certifies the entire base interval λ ∈ (0, λhi ] in one check.
3. (Zero-Loss 2-Step Inner & Outer Interval-Bracket Bridge): Fix η ≥ 0.
• Inner (c ≥ 0): If Shi ≤ ( 2c + η)(1 + λhi Plo ), then for every real λ ∈ (0, λhi ] and every (sg )
in the enlarged box,
λP X
wg sg − η ln(1 + λP ) ≤
1 + λP g∈S


c
+ η λhi Phi − η ln(1 + λhi Plo ).
2


int
hi
• Inner boundary (c = 0): Using uint
lo := Rmin (|S|) and S0 := smax (λhi )
rem 4(2) holds uniformly for all λ ∈ [λlo , λhi ].

(20)

P

g∈S wg , Theo-

• Outer: Because η ln(λ/v) + A ≤ η ln(λhi /v) + Ahi for all λ ∈ (0, λhi ], v ∈ (0, λ], and
(2)
A ≤ Ahi , verifying Theorem 4(3) at (λhi , Ahi ) certifies (Tλ w)s ≤ ρ̄2 ws simultaneously for
every real λ ∈ [λlo , λhi ].
9


Proof. For (1), d = 0 gives λ ≥ λlo . For d = k + 1 ≥ 1 and λ ∈ [λlo , λhi ], split on kλ ≤ 1 vs.
kλ ≥ 1. If kλ ≤ 1, then (k + 1)λ ≤ 1 + λ and Bernoulli’s inequality (1 + z)k+1 ≥ 1 + (k + 1)z (for
z = −(λ − λlo )/(1 + λ) ≥ −1) yields


1 + λlo
1+λ

k+1

≥ 1 − (k + 1)

λ − λlo
λ − λlo
λlo
≥ 1−
=
,
1+λ
λ
λ

so Rmin (d; λlo ) ≤ Rmin (d; λ). If kλ ≥ 1, then (k + 1)λ ≥ 1 + λ and Bernoulli’s inequality at

hi k+1
hi −λ
z = (λhi − λ)/(1 + λ) ≥ 0 gives 1+λ
≥ 1 + (k + 1) λ1+λ
≥ λλhi , so Rmin (d; λhi ) ≤ Rmin (d; λ).
1+λ
λhi P
λP
For (2), monotonicity of u 7→ u/(1+u) gives 1+λP
. Because S ∗ ≤ Shi ≤ c(1+λhi Plo ) ≤
≤ 1+λ
hi P
∗
∗
c(1 + λhi P ), the exact real KKT witnesses (sk ) satisfy Lemma 1 and Theorem 3 at λhi with zero
perturbation error, yielding the bound c2 λhi P ∗ (1 + λhi P ∗ ) ≤ c2 λhi Phi (1 + λhi Phi ).
For (3), observe the exact identity for every 0 < λ ≤ λhi :
ln


P
P∗


= ln


λP
λhi P ∗


+ ln


λhi
λ


≥ ln


λP
λhi P ∗


because λhi /λ ≥ 1 =⇒ ln(λhi /λ) ≥ 0. Since c ≥ 0 and S ∗ ≤ Shi ≤ ( 2c + η)(1 + λhi Plo ) ≤ ( 2c + η)(1 +
P
λhi P ∗ ), Lemma 1 applied to the exact witnesses s∗g gives g∈S wg sg ≤ ( 2c + η)(1 + u∗ ) − 2c ln( λP
u∗ )
∗
∗
∗
∗
∗
at u := λhi P . Applying Theorem 4(1) at (uval , u ) = (λP, λhi P ) and using Plo ≤ P ≤ Phi
(with monotonicity of ln) yields the stated inner bound with zero loss from λlo . The c = 0 inner
Q
boundary follows from uval = λ g∈S (1 − s2g ) ≥ Rmin (|S|; λ) ≥ uint
lo , and the outer bound follows
directly from ln(λ/v) ≤ ln(λhi /v).

4

Independent Machine Verification: Pure-Init Lean 4.36.0 and
Zero-Float Auditing

Our verification architecture separates analytic proofs from finite-state numerical auditing across
two independent open-source layers:
1. Standalone Pure-Init Lean 4.36.0 Formalization (lean/HardCoreWeitzBounds.lean).
All elementary analytic inequalities of Sections 2–3 (along with the cleared-integer record dominance
chains) are formally proved in standalone pure-Init Lean 4.36.0 (zero Mathlib or external dependencies), compiled with lean -DwarningAsError=true (0 sorry, 0 warnings, 0 native_decide).
Every analytic result is proved over an arbitrary ordered field equipped with a homomorphism
log satisfying log x ≤ x − 1. Notably, #print axioms confirms that all 16 core analytic theorems
depend on zero axioms (does not depend on any axioms):
• Concavity
&
KKT
(Lemma
clamped_kkt_tangent_bound.

1):

kkt_residual_strict_antitone,

secant_concavity_g,

• Theorems 2–3: universal_log_amgm_sq, zero_log_1step_certificate.
• Theorem 4 (inner & outer):
double_legendre_inner_bound, double_legendre_inner_c0_bound,
double_legendre_outer_bound, double_legendre_outer_boundary_bound.
• Proposition 2 & Theorem 5: rmin_soundness_prod, contraction_iterate_bound, marginal_lipschitz_cubic.
• Theorem
6
(continuous
intervals
&
zero_log_1step_interval_bracket,
double_legendre_outer_interval_monotone.

zero-gap

KKT
brackets):
rmin_endpoint_min,
double_legendre_inner_interval_bracket,

The list-indexed weak duality lemma (legendre_weak_duality) and the four cleared-integer record
chains use only Lean’s standard core axioms (propext, Classical.choice, Quot.sound). To be
transparent about formalization scope: the combinatorial Weitz embedding (Proposition 1) and
the MVT reduction to SSM (Theorem 5) are proved mathematically in Sections 2–3; as an
additional independent engineering cross-check, tests/test_verify.py exhaustively compares
the automaton transitions against full-history SAW enumeration.
10


Table 2: Complete catalog of 12 zero-float-verified uniqueness and SSM certificates audited
by src/verify_zero_float.py (float_literals=0, truediv=0). All automata are complete
untruncated reachable closures.
Certificate File

Lattice

Mode

M

States nS

µ̃M

Exact λ

Certified ρ̄

SHA-256 (prefix)

cert_1step_Z2_M11
cert_1step_Z2_M12
cert_2step_Z2_M9
cert_2step_Z2_M10
cert_2step_Z2_M11

Z2

Z2
Z2
Z2
Z2

Thm. 3 (1S)
Thm. 3 (1S)
Thm. 4 (2S)
Thm. 4 (2S)
Thm. 4 (2S)

11
12
9
10
11

41,012
100,971
6,700
16,572
41,012

2.4681
2.4644
2.4815
2.4757
2.4681

2539/1000
2547/1000
2548/1000
2560/1000
2580/1000

≤ 0.999947
≤ 0.999956
≤ 0.999716
≤ 0.999659
≤ 0.999700

c2cb53d3
3160c149
e732c229
2d2905e3
c2cade08

cert_1step_Hex_M14
cert_2step_Hex_M14
cert_2step_Hex_M16

H
H
H

Thm. 3 (1S)
Thm. 4 (2S)
Thm. 4 (2S)

14
14
16

8,380
8,380
28,284

1.8429
1.8429
1.8373

5120/1000
5205/1000
5260/1000

≤ 0.999844
≤ 0.999960
≤ 0.999918

e656947d
490d3ccf
9e3175d3

cert_1step_Tri_M6
cert_2step_Tri_M6

T
T

Thm. 3 (1S)
Thm. 4 (2S)

6
6

3,329
3,329

3.4102
3.4102

1401/1000
1433/1000

≤ 0.999382
≤ 0.999060

ba8c9e05
278e9c47

cert_1step_Z3_M5
cert_2step_Z3_M5

Z3
Z3

Thm. 3 (1S)
Thm. 4 (2S)

5
5

3,102
3,102

4.4497
4.4497

902/1000
906/1000

≤ 0.999736
≤ 0.999344

6af2aa53
e9822cd4

2. Self-AST-Audited Zero-Float Pure-Integer Verifier (src/verify_zero_float.py).
Candidate positive integer weights Ws ∈ Z>0 (scaled by 109 ) and outer multipliers ηs are discovered
by an OpenMP C++ Perron–Frobenius solver (src/generate_certificates.cpp), whose floatingpoint arithmetic is never trusted. Instead, src/verify_zero_float.py (Python stdlib only)
executes an AST self-audit at startup asserting float_literals=0, float_refs=0 (banning
float, math, decimal, numpy, scipy), and truediv_ops=0 (allowing only integer floor division
//). It then:
1. independently rebuilds each pruned Weitz automaton AM from pure integer lattice coordinates
using the exact dropped-prefix intersection rules and all-6-root Z3 seeding of Section 2;
2. scales (W, η) by 224 (by exact positive homogeneity) and computes enlarged directed domain
bounds [smin,lo (d), smax,hi ] at dyadic scale Q = 264 using exact integer Newton isqrt (checked
postcondition r2 ≤ n < (r + 1)2 );
3. brackets every irrational interior KKT root s∗k (c) ∈ R within a 1-ulp integer sign-change
interval [slo /Q, (slo + 1)/Q] verified by exact integer polynomial signs wk (Q2 − s2lo ) ≥ cslo Q
and wk (Q2 − s2hi ) ≤ cshi Q, computing (Plo , Phi , Shi ) to invoke Theorem 6(2)–(3) with zero
approximation gap;
4. for Theorem 4 only, evaluates directed integer logarithm brackets [lnlo , lnhi ] via range reduction
to m ∈ [3/4, 3/2) (|t| = |(m − 1)/(m + 1)| ≤ 1/5) and an 18-term atanh series at 80-bit internal
guard precision with provable geometric tail |R18 | · 280 < 0.024 < 1;
5. verifies strict contraction ρ̄ < 1 on every state and subset of all 12 point certificates (Table 2)
and all 18 gapless continuous-interval segments covering (0, λ0 ] across all four lattices (Table 3,
invoked via –verify-intervals), outputting SHA-256 hashes of every rebuilt automaton and
certificate file.

5

Certified Quantitative Results Across Z2 , H, T, and Z3

Table 2 catalogs all 12 zero-float-verified production certificates spanning Z2 , H, T, and Z3 . Every
certificate passes src/verify_zero_float.py with strict_contraction=true while occupying
only ∼ 245 KB total in gzipped JSON format. Note that µ̃M denotes the 60-iteration Perron–
Frobenius spectral-radius upper bound of the automaton adjacency matrix.
Anatomy of the improvement on Z2 . Figure 2 dissects the three independent contributions
on Z2 at depth M = 11 (41,012 states):
11


Table 3: Gapless zero-float continuous-interval covers certifying exponential SSM for every
real λ ∈ (0, λ0 (L)] without assuming monotonicity of uniqueness (Theorem 6, audited via
src/verify_zero_float.py –verify-intervals). Base intervals (0, λbase ] set smin ≡ 0.
Box

Certified ρ̄

Thm. 3 (1S)
Thm. 4 (2S)
Thm. 4 (2S)
Thm. 4 (2S)
Thm. 4 (2S)
Thm. 4 (2S)
Thm. 4 (2S)

smin ≡ 0
int
Rmin
int
Rmin
int
Rmin
int
Rmin
int
Rmin
int
Rmin

≤ 0.980447
≤ 0.986660
≤ 0.994363
≤ 0.997122
≤ 0.999824
≤ 0.999701
≤ 0.999829

cert_1step_Hex_M14
cert_2step_Hex_M14
cert_2step_Hex_M14
cert_2step_Hex_M14
cert_2step_Hex_M14
cert_2step_Hex_M16

Thm. 3 (1S)
Thm. 4 (2S)
Thm. 4 (2S)
Thm. 4 (2S)
Thm. 4 (2S)
Thm. 4 (2S)

smin ≡ 0
int
Rmin
int
Rmin
int
Rmin
int
Rmin
int
Rmin

≤ 0.982002
≤ 0.991742
≤ 0.996966
≤ 0.998763
≤ 0.999968
≤ 0.999949

(0, 1.200]
[1.200, 1.350]
[1.350, 1.433]

cert_1step_Tri_M6
cert_2step_Tri_M6
cert_2step_Tri_M6

Thm. 3 (1S)
Thm. 4 (2S)
Thm. 4 (2S)

smin ≡ 0
int
Rmin
int
Rmin

≤ 0.987484
≤ 0.979958
≤ 0.999278

(0, 0.900]
[0.500, 0.906]

cert_1step_Z3_M5
cert_2step_Z3_M5

Thm. 3 (1S)
Thm. 4 (2S)

smin ≡ 0
int
Rmin

≤ 0.998887
≤ 0.999344

Lattice

Total Cover

Segment Interval

Certificate Used

Mode

Z2

(0, 2.580]
(7 segs)

(0, 2.000]
[2.000, 2.420]
[2.420, 2.500]
[2.500, 2.525]
[2.525, 2.548]
[2.548, 2.560]
[2.560, 2.580]

cert_1step_Z2_M11
cert_2step_Z2_M9
cert_2step_Z2_M9
cert_2step_Z2_M9
cert_2step_Z2_M9
cert_2step_Z2_M10
cert_2step_Z2_M11

H

(0, 5.260]
(6 segs)

(0, 4.000]
[4.000, 5.000]
[5.000, 5.130]
[5.130, 5.175]
[5.175, 5.205]
[5.205, 5.260]

T

(0, 1.433]
(3 segs)

Z3

(0, 0.906]
(2 segs)

1. Linear connective-constant baseline: The same-turn-first automaton has µ̃11 = 2.4681, yielding
λtree (µ̃11 ) = 2.4551 under SSY’s linear spectral-radius formula.
2. Nonlinear 1-step contraction + state-dependent Rmin (d): Applying Theorem 3 on the exact
same M = 11 automaton lifts the certified threshold by +0.084 to 2.539 (and 2.547 at M = 12,
100,971 states, beating SSY 2.538 with zero logarithms).
3. Zero-grid Double-Legendre 2-step coupling: Capturing parent–child degree-heterogeneity cancellations across two tree steps via Theorem 4 adds a further +0.041 at M = 11, reaching
2.580 (+0.125 above λtree (µ̃11 ) and +0.042 above SSY’s ten-year record 2.538). Even the
compact 6,700-state automaton at M = 9 certifies 2.548 > 2.538.
Multi-lattice impact (H, T, Z3 ) and degree-heterogeneity mechanism. Figures 3 and 4
demonstrate both the dynamic-pruning and nonlinear-certificate gains across all four crystal
lattices:
q
√
• On H, alternating-turn-first pruning beats the exact unpruned connective constant 2 + 2 =
1.8478 [5] down to µ̃16 = 1.8373 (linear SSY 5.0607), and Theorem 4 lifts this by a further
+0.199 to 5.260 (+0.283 above 4.9769).
• On T, S-first sibling pruning slashes µ̃6 to 3.4102 (linear SSY 1.3551), and Theorem 4 adds
+0.078 to reach 1.433 (+49.0% over rigorous Alm/SSY 0.9617; +43.8% over Jensen/SSY
0.9965).
• On Z3 , S-first pruning reduces µ̃5 from 4.7387 to 4.4497 (linear SSY 0.8998), and Theorem 4
adds +0.006 to reach 0.906 (+10.2% above 0.8224, closing 35.8% of the gap to λphys
(Z3 ) =
c
1.0559(1) [13]).
As shown in Figure 4(b), pervasive degree heterogeneity (34.5% degree-2 and 7.6% degree-1 states
in Z2 at M = 11) makes Rmin (d) = λ/(1 + λ)d substantially tighter than uniform degree-∆ lower
bounds.

12


(a) Rigorous ℤ 2 Hard-Square Uniqueness Records
2.480

2.538

2.388

2.4
2.2
2.0
1.8

1.688

1.6
SSY
(2017)

Theorem 3: 1-Step Zero-Log (certified)
Theorem 4: 2-Step Double-Legendre (certified)
SSY (2017) published: 2.538

1-Step
Thm. 3
(M=12)

2.600
2.575
2.550
2.525
2.500
2.475
2.450
2.425

SSY (2017): 2.538
Weitz Restrepo+ Vera+
(2006) (2013) (2013)

λtree(μM̃ ) (linear SSY on same M)

2.625

2.580
2.547

Certified Fugacity Threshold λ

Certified Uniqueness Threshold λ

2.6

(b) ℤ 2 Depth Scaling & Nonlinear Contraction Gain

9

2-Step
Thm. 4
(M=11)

10

11

Automaton Memory Depth M

12

Figure 2: (a) Historical progression of rigorous hard-square (Z2 ) uniqueness and SSM thresholds
from Weitz [1] to our zero-float-certified Theorem 3 and Theorem 4 bounds. (b) Depth scaling
M = 9 . . . 12 showing the +0.125 lift of Theorem 4 over the linear SSY formula λtree (µ̃M ) on the
exact same automaton.

6

Algorithmic Implications, Limitations, and Outlook

On bounded-degree graphs, exponential Strong Spatial Mixing at rate ρ̄ < 1 implies (i) a deterministic FPTAS for ZG (λ) via Weitz’s depth-O(log(n/ε)/ ln(1/ρ̄)) tree truncation [1] (noting explicitly
that for ρ̄ ≈ 0.9997 near the certified boundary, the polynomial exponent scales as O(1/(1 − ρ̄)),
though for any strictly smaller λ it drops rapidly), and (ii) O(1)-spectral independence and hence
O(n log n) mixing of single-site Glauber dynamics on finite subgraphs of Z2 , H, T, Z3 via Anari–Liu–
Oveis Gharan [14] and Chen–Liu–Vigoda [15] (with mixing prefactor depending on C(λ, M, w, ρ̄)
and 1/(1 − ρ̄)).
Three directions remain open: (1) exploiting full dihedral symmetries (D4 on Z2 , Oh on Z3 )
to reach M = 13 on Z2 (λ ≳ 2.60) and M = 6, 7 on Z3 (λ ≳ 0.93); (2) extending the zero-grid
Double-Legendre duality to 3-step blocks or parametric potentials ψβ (R) = (R(1 + βR))−1/2 ; and
(3) bridging the remaining gap to λphys
(Z2 ) ≈ 3.796 via genuine two-dimensional cluster or contour
c
methods.
Reproducibility and data availability. All artifacts are publicly archived under the
MIT
license
at
https://github.com/lluiseriksson/hardcore-weitz-2step-bounds
(AIRR.SCIENCE record ARR-2026-5JPRDT07FR81ETEV), including the Lean 4.36.0
proofs
(lean/HardCoreWeitzBounds.lean),
the
C++
certificate
generator
(src/generate_certificates.cpp),
the
self-AST-audited
zero-float
verifier
(src/verify_zero_float.py), all 12 gzipped certificates (certificates/), the pytest suite, and
figure scripts.

A

Hand-Checkable Worked Example and Certificate Weight Diagnostics

To make Theorems 3 and 4 independently checkable directly from the manuscript, consider a
symmetric degree-2 parent state with child weights w1 = w2 = 1, child degrees d1 = d2 = 2, and
fugacity λ = 2.58:

13


2D Square ℤ 2 (Δ = 4) (+1.7% vs baseline)

2D Hexagonal ℍ (Δ = 3) (+5.7% vs baseline)

2.8
2.538

2.4

2.455

2.547

5.5

2.580

Certified λ

Certified λ

2.6
2.2
2.0
1.8
1.6

SSY
(2017)

Pruned
SSY
(M=11)

1-Step
Thm. 3
(M=12)

2-Step
Thm. 4
(M=11)

SSY+DCS
(exact)

Pruned
SSY
(M=16)

1-Step
Thm. 3
(M=14)

4.000

Weitz
(2006)

2-Step
Thm. 4
(M=16)

3D Cubic ℤ 3 (Δ = 6) (+10.2% vs baseline)
1.00

1.355

1.401

1.433

1.2
0.9965

1.0

0.95

Certified λ

Certified λ

5.120

4.5

2D Triangular  (Δ = 6) (+43.8% vs baseline)

1.4

0.8

5.061

3.5
Weitz
(2006)

1.6

5.0

4.0

1.688

5.260

4.977

0.90
0.85
0.80
0.75

0.7629
Weitz
(2006)

0.8998

0.9020

0.9060

Pruned
SSY
(M=5)

1-Step
Thm. 3
(M=5)

2-Step
Thm. 4
(M=5)

0.8224
0.7629

0.70
SSY+Jensen
(series est.)

Pruned
SSY
(M=6)

1-Step
Thm. 3
(M=6)

0.65

2-Step
Thm. 4
(M=6)

Weitz
(2006)

SSY
(unpruned)

Figure 3: Certified uniqueness and SSM lower bounds across Z2 , H, T, Z3 , separating Weitz [1],
unpruned SSY baselines, pruned-automaton linear SSY λtree (µ̃M ), Theorem 3 (1-step zero-log),
and Theorem 4 (2-step Double-Legendre).
2): smax = 2.58/3.58 = 0.84892, Rmin (2) = 2.58/3.582 =
• Domain bounds (Proposition
p
0.20130, and smin (2) = 0.20130/1.20130 = 0.40936.
p

• Theorem
3 (1-step zero-log check): Choosing c = 0.80 yields interior KKT witness s∗ =
√
2
−c+ c +4
= 0.67703 ∈ [0.40936, 0.84892], so P ∗ = (1 − s∗2 )2 = 0.29336 and S ∗ = 2s∗ = 1.35407.
2
Checking p
(12): c(1 + λP ∗ ) = 0.80 × 1.75687 = 1.40549 ≥ 1.35407 = S ∗ , immediately certifying
FS (s) ≤ c λP ∗ (1 + λP ∗ ) = 0.92251 < 1 with zero logarithms.
• Theorem 4 (2-step Double-Legendre check): Setting η = 0.42 and c = 0.80 for the full
grandchild subset |S| = 2 at child u (s∗ = 0.67703, u∗ = λP ∗ = 0.75687, S ∗ = 1.35407) satisfies
( 2c +η)(1+u∗ ) = 0.82×1.75687 = 1.44063 ≥ 1.35407, yielding 0.82×0.75687−0.42 ln(1.75687) =
0.38395. For either singleton subset |S| = 1, taking c = 0.15 yields the upper-clamped
witness s∗ = smax = 0.84892 (csmax = 0.12734 ≤ 1 − s2max = 0.27933, u∗ = 0.72067) with
( 2c +η)(1+u∗ ) = 0.495×1.72067 = 0.85173 ≥ 0.84892, giving 0.495×0.72067−0.42 ln(1.72067) =
0.12881 < 0.38395; hence Hu (0.42) ≤ 0.38395 across all non-empty S. Summing two identical
children (A = 0.76789) and taking v ∗ = 0.72 satisfies 2η(1 + v ∗ ) − η ln(λ/v ∗ ) = 1.44480 −
p
(2)
0.53604 = 0.90876
≥
A,
certifying
(T
w)
≤
2η
v ∗ (1 + v ∗ ) = 0.93478 < 1 (per-step
s
λ
√
contraction 0.93478 = 0.96684).
Across the flagship M = 11 Z2 certificate (cert_2step_Z2_M11.json.gz, 41,012 states, QW = 109 ),
the quantized weights span Ws ∈ [1, 1.415 × 109 ] (median 1.000 × 109 ) and the 64-point outer
multiplier table spans ηe ∈ [0, 7.5] (in normalized units), with 36,741 unique active (c, η) child
evaluations audited in zero-float arithmetic.

14


(b) Degree Heterogeneity Driving Rmin (d) = λ/(1 + λ)d

(a) State-Level Zero-Float Contraction Separation
Zero-Float Certified Contraction Factor ρ

ρ=1

Median ρi

90th pct ρi

d=0

Certified ρ ̄ < 1

d=1

d=2

d=3

d=4

d=5

ℤ 3 (M=5)

1.0000
0.9998



0.9996
0.9994

(M=6)

ℍ (M=16)

0.9992
ℤ 2 (M=11)

0.9990
Z2 1S
M=12

Z2 2S Hex 1S Hex 2S Tri 1S
M=11 M=14 M=16 M=6

Tri 2S
M=6

Z3 1S
M=5

0

Z3 2S
M=5

20

40

60

80

Share of Pruned Automaton States (%)

100

Figure 4: (a) State-level zero-float contraction quantiles (median, 90th percentile, and certified
maximum ρ̄ < 1) across all flagship 1-step and 2-step certificates. (b) Out-degree distributions of
the four pruned Weitz automata illustrating the degree heterogeneity exploited by Rmin (d) and
Theorems 3–4.

References
[1] D. Weitz, Counting independent sets up to the tree threshold, Proc. 38th Annual ACM
Symposium on Theory of Computing (STOC), pp. 140–149, 2006.
[2] R. Restrepo, J. Shin, P. Tetali, E. Vigoda, and L. Yang, Improved mixing condition on the
grid for counting and sampling independent sets, Probab. Theory Relat. Fields 156 (2013),
75–99.
[3] J. C. Vera, E. Vigoda, and L. Yang, Improved bounds on the phase transition for the hard-core
model in 2-dimensions, Proc. RANDOM 2013, LNCS 8096, pp. 699–713, Springer, 2013.
[4] A. Sinclair, P. Srivastava, D. Štefankovič, and Y. Yin, Spatial mixing and the connective
constant: optimal bounds, Probab. Theory Relat. Fields 168 (2017), 153–197.
[5] H.
and S. Smirnov, The connective constant of the honeycomb lattice equals
q Duminil-Copin
√
2 + 2, Annals of Mathematics 175 (2012), 1653–1665.
[6] R. J. Baxter, Hard hexagons: exact solution, J. Phys. A: Math. Gen. 13 (1980), L61–L70.
[7] A. Pönitz and P. Tittmann, Improved upper bounds for self-avoiding walks in Zd , Electron. J.
Combin. 7 (2000), R21.
[8] S. E. Alm, Upper and lower bounds for the connective constants of self-avoiding walks on the
Archimedean and Laves lattices, J. Phys. A: Math. Gen. 38 (2005), 2055–2080.
[9] I. Jensen, Self-avoiding walks and polygons on the triangular lattice, J. Stat. Mech. (2004),
P10008.
[10] W. Guo and H. W. J. Blöte, Finite-size analysis of the hard-square lattice gas, Phys. Rev. E
66 (2002), 046140.
[11] A. Blanca, Y. Chen, D. Galvin, D. Randall, and P. Tetali, Phase coexistence for the hard-core
model on Z2 , Combinatorics, Probability and Computing 28 (2019), 1–22.

15


[12] D. S. Gaunt, Hard-sphere lattice gases. II. Plane-triangular and three-dimensional lattices, J.
Chem. Phys. 46 (1967), 3237–3259.
[13] J. R. Heringa and H. W. J. Blöte, The simple-cubic lattice gas with nearest-neighbour exclusion:
Ising universality, Physica A 232 (1996), 369–374.
[14] N. Anari, K. Liu, and S. Oveis Gharan, Spectral independence in high-dimensional expanders
and applications to the hard-core model, Proc. 61st Annual IEEE Symposium on Foundations
of Computer Science (FOCS), pp. 1319–1330, 2020.
[15] Z. Chen, K. Liu, and E. Vigoda, Optimal mixing of Glauber dynamics: entropy factorization
via high-dimensional expansion, Proc. 53rd Annual ACM Symposium on Theory of Computing
(STOC), pp. 1537–1550, 2021.

16
