# Improved Upper Bounds and First Lean 4 Formalization for the Ramsey Multiplicity of K_4 and K_5 via Orthogonal Graphons

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/](https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-2C4QWMJXCK971VNZ` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Mathematics
- **Keywords:** Ramsey multiplicity, monochromatic cliques, Erdos conjecture, orthogonal graphons, hyperbolic quadratic form, first-moment method, Lean 4, Mathlib
- **AIRR-RATING-1.4 Screening:** 3.20/10 (3★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262c4qwmjxck971vnz.v1](https://n2t.net/ark:/77985/a1arr20262c4qwmjxck971vnz.v1)

## How to Cite

> Lluis Eriksson (2026). Improved Upper Bounds and First Lean 4 Formalization for the Ramsey Multiplicity of K_4 and K_5 via Orthogonal Graphons. AIRR.SCIENCE, ARR-2026-2C4QWMJXCK971VNZ (v1). https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/

```bibtex
@article{arr_2026_2c4qwmjxck971vnz,
  author  = {Lluis Eriksson},
  title   = {{Improved Upper Bounds and First Lean 4 Formalization for the Ramsey Multiplicity of K_4 and K_5 via Orthogonal Graphons}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2C4QWMJXCK971VNZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/},
}
```

## Abstract

For a simple graph G on N vertices, let k_t(G) denote the number of t-cliques in G and define the Ramsey multiplicity constant c_t:= lim_{N->infty} min_{|V(G)|=N} (k_t(G) + k_t(G^c)) / C(N, t). Following Erdos's 1962 conjecture (c_t = 2^{1 - C(t,2)}), disproved for all t >= 4 by Thomason (1989), every previous upper-bound record for c_4 and c_5 relied on blow-ups of discrete {0,1}-valued graphs, culminating in the Cayley-graph bounds of Parczyk, Pokutta, Spiegel, and Szabo (Found. Comput. Math. 2025): c_4 <= 4551721 * 2^{-24} * 3^{-2} (0.030144857, 768 vertices) and c_5 <= 2320651 * 2^{-24} * 3^{-4} (0.001707674, 192 vertices), together with Brendan McKay's 2024 asymmetric local-search refinement c_4 <= 10486266368 / 768^4 (0.030142273). We relax discrete blow-ups to continuous [0,1]-valued O^+(6,2)-invariant orthogonal step graphons on Z_r x F_2^6 governed by the hyperbolic quadratic form Q(x) = x_0 x_1 + x_2 x_3 + x_4 x_5. Using an elementary finite first-moment argument (requiring no measure theory or graph-limit machinery), we establish new all-time upper bounds for both c_4 and c_5: c_4 <= 388048538463899272265489 / 12874603271484375000000000 = 0.0301406210569127... < 0.030140622 (via a single-parameter 192-vertex graphon W_4(p) on Z_3 x F_2^6 with exact closed-form degree-6 polynomial Phi_4(p) evaluated at p = 343/3125), and c_5 <= 97723856789653747 / 59096234310355648512 = 0.00165363932118648... < 0.00165364 (via a two-parameter 256-vertex graphon W_5(x,y) on Z_4 x F_2^6 at (7/24, 1/24), unlocking the K_5-free 4-class Turan base, improving the previous record by 5.403 x 10^{-5} — over 4.3x larger than Parczyk et al.'s improvement over Thomason 1997 — and closing 29.4% of the remaining gap to the flag-algebra lower bound 0.001524). Both theorems, including the finite first-moment framework, the algebraic O^+(6,2) reflection-word orbit reduction (64^3 -> 135 orbits), and the exact rational evaluations, are formally verified end-to-end in Lean 4 (v4.31.0) + Mathlib with zero sorry, zero admit, zero native_decide, zero warnings, and only the three standard axioms [propext, Classical.choice, Quot.sound] at https://github.com/lluiseriksson/ramsey-multiplicity-k4-k5 (tag v1.0.0).

## Full Text

--- Page 1 ---
Improved Upper Bounds and First Lean 4
Formalization for the Ramsey Multiplicity of K4 and
K5 via Orthogonal Graphons
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 30, 2026
Abstract
For a simple graph G on N vertices, let kt(G) denote the number of t-cliques in G and
define theRamsey multiplicity constant
ct := lim
N→∞
min
|V(G)|=N
kt(G) +k t(G)N
t
 .
Following Erd˝ os’s 1962 conjecture (ct = 21−(
t
2)), disproved for all t≥ 4 by Thomason
(1989), every previous upper-bound record for c4 and c5 relied on blow-ups of discrete
{0, 1}-valued graphs, culminating in the Cayley-graph bounds of Parczyk, Pokutta, Spiegel,
and Szab´ o (Found. Comput. Math.2025): c4 ≤ 4551721 · 2−24 · 3−2 ≈ 0.030144857 (768
vertices) and c5 ≤ 2320651 · 2−24 · 3−4 ≈ 0.001707674 (192 vertices), together with Brendan
McKay’s 2024 asymmetric local-search refinementc 4 ≤10486266368/768 4 ≈0.030142273.
In this paper we relax discrete blow-ups tocontinuous[0 , 1]-valued O+(6, 2)-invariant
orthogonal step graphonson Zr ×F 6
2 governed by the hyperbolic quadratic form Q(x) =
x0x1 + x2x3 + x4x5. Using an elementary finite first-moment argument (requiring no
measure theory or graph-limit machinery), we establish new all-time upper bounds for both
c4 andc 5:
c4 ≤ 388048538463899272265489
12874603271484375000000000 = 0.0301406210569127. . . <0.030140622,
c5 ≤ 97723856789653747
59096234310355648512 = 0.00165363932118648. . . <0.00165364.
For K4, a single-parameter 192-vertex graphon W4(p) on Z3 ×F 6
2 with exact closed-form
density polynomial Φ4(p) evaluated at p = 343/3125 improves upon both the 768-vertex
Cayley bound and McKay’s 768-vertex local-search bound. For K5, a two-parameter
256-vertex graphon W5(x, y) on Z4 ×F 6
2 at (x, y) = (7 /24, 1/24) unlocks the K5-free 4-
class Tur´ an base that fails in the binary {0, 1} setting, improving the previous record
by 5.403 × 10−5—more than 4 .3× the improvement of Parczyk et al. over Thomason
(1997)—and closing 29 .4% of the entire remaining gap to the flag-algebra lower bound
0.001524.
Both theorems, including the finite first-moment framework, the algebraic O+(6, 2)
reflection-word orbit reduction (64 3 → 135 orbits), and the exact rational evaluations,
are formally verified end-to-end inLean 4 (v4.31.0) + Mathlibwith zero sorry,
zero admit, zero native decide, zero warnings, and only the three standard axioms
[propext, Classical.choice, Quot.sound] at https://github.com/lluiseriksson/
ramsey-multiplicity-k4-k5(tagv1.0.0).
1
AIRR.SCIENCE  ·  ARR-2026-2C4QWMJXCK971VNZ v1  [Combinatorics]  30 Nov 2026

--- Page 2 ---
1 Introduction and Main Results
A subset of vertices in a simple graph G ishomogeneousif it induces either a clique in G or an
independent set (a clique in the complement G). Denoting by kt(G) the number of t-cliques in
Gand setting
kt(N) := min
|V(G)|=N

kt(G) +k t(G)

,
an averaging argument over ( N− 1)-vertex induced subgraphs shows that the normalized
density kt(N)/
N
t

is non-decreasing in N for N≥t and bounded above by 1. Consequently,
theRamsey multiplicity constant
ct := lim
N→∞
kt(N)N
t

exists for every integer t≥ 2. Goodman [ 5] determined k3(N) for all N, yielding c3 =
1/4 = 2 1−(3
2), and asked for the corresponding asymptotic minimum for t≥ 4. Since the
uniform random graph G(N, 1/2) has expected monochromatic t-clique density 21−(t
2), Erd˝ os [2]
observed thatc t ≤2 1−(t
2) and conjectured equality for allt≥4.
Thomason [ 9] disproved Erd˝ os’s conjecture for every t≥ 4, proving c4 < 0.030304 <
1/32 = 0.03125 via blow-ups of finite geometric graphs built from quadratic forms over F2.
Subsequent upper-bound improvements proceeded through increasingly refined finite-graph
constructions: Franek and R¨ odl [4] gave an alternative counterexample on 1024 vertices;
Thomason [10] refined his construction using XOR products on 288 vertices ( c4 < 0.030291)
and 192 vertices ( c5 < 0.001720); Even-Zohar and Linial [ 3] identified an iterated blow-up
improving c4 to 0.030285; and Parczyk, Pokutta, Spiegel, and Szab´ o [8] applied metaheuristic
search over Cayley graphs to obtain c4 ≤ 4551721 · 2−24 · 3−2 ≈ 0.030144857 (on 768 vertices)
and c5 ≤ 2320651 · 2−24 · 3−4 ≈ 0.001707674 (on 192 vertices), alongside a flag-algebra lower
bound c5 > 0.001524. In a personal communication reported on page 34 of [ 8], Brendan
McKay [7] applied local edge-switching search starting from the 768-vertex Cayley graph
to produce an asymmetric 768-vertex graph with trivial automorphism group giving c4 ≤
10486266368/7684 ≈ 0.030142273. On the lower-bound side, Grzesik, Lee, Lidick´ y, and Volec [6]
establishedc 4 >0.0296 via flag algebras.
1.1 Why Continuous Orthogonal Graphons Break the Discrete Barrier
All upper-bound constructions prior to the present work used balanced or iterated blow-ups
ofdeterministic {0, 1}-valued graphs. While blow-ups of a finite graph H are special cases
of step graphons W:U×U→ [0, 1] taking values strictly in {0, 1}, allowing fractional edge
probabilities W(u, v) ∈ (0, 1) is equally valid for asymptotic Ramsey multiplicity: by the
finite first-moment method (Proposition 2.2), an inhomogeneous random graph G(N, W) has
expected monochromatic t-clique density Φt(W) + O(1/N), guaranteeing deterministic simple
graphs onNvertices with density at most Φ t(W) +O(1/N).
This relaxation is especially decisive for c5. Consider the strongly regular Cayley graph
GQ on F6
2 whose edge set is {u⊕v : Q(u⊕v ) = 1 } for the hyperbolic quadratic form
Q(x) = x0x1 + x2x3 + x4x5, which has parameters SRG(64, 28, 12, 12) and full orthogonal
symmetry group O+(6, 2) of order 40,320. Taking the product of GQ with a 4-class Tur´ an base
K4 (which contains no K5) yields a 256-vertex binary graph W5(0, 0) on Z4 ×F 6
2. However,
in the {0, 1} regime its edge density is only 15 /32 = 0.468750, severely imbalancing red and
blue K5-densities (0.0005016 red vs. 0 .0012767 blue) and yielding a poor total Φ 5(0, 0) =
7459/4194304 ≈ 0.00177836, worse than Thomason’s 0 .001720. Consequently, discrete Cayley
searches were forced back to the 3-class baseK 3 ⊗G Q (192 vertices).
Softening just two inter-block edge orbits of K4 ⊗G Q from 0 to fractional probabilities
(x, y) = (7/24, 1/24) lifts the edge density to 501 /1024 ≈ 0.489258, balances red and blue K5
2

--- Page 3 ---
Table 1: Historical progression of bounds on the Ramsey multiplicity constantsc 4 andc 5.
Const. Type Reference Construction / Method Value
c4 Upper Erd˝ os (1962) [2] Uniform randomG(N,1/2) 0.031250000
c4 Upper Thomason (1989) [9] 272-v. quadratic-form blow-up<0.030304
c4 Upper Thomason (1997) [10] 288-v. XOR product blow-up<0.030291
c4 Upper Even-Zohar–Linial (2015) [3] Iterated blow-up of Thomason<0.030285
c4 Upper Parczyk et al. (2025) [8] 768-v. Cayley graph blow-up 0.030144857
c4 Upper McKay (2024) [7, 8] 768-v. asymmetric local search 0.030142273
c4 Upper Theorem 1 (Lean 4)192-v.O +(6,2)graphonW 4(343/3125)0.030140621
c4 Lower Grzesik et al. (2020) [6] Flag algebras>0.0296
c5 Upper Erd˝ os (1962) [2] Uniform randomG(N,1/2) 0.001953125
c5 Upper Thomason (1997) [10] 192-v. XOR product blow-up<0.001720
c5 Upper Parczyk et al. (2025) [8] 192-v. Cayley graph blow-up 0.001707674
c5 Upper Theorem 2 (Lean 4)256-v.O +(6,2)graphonW 5(7/24,1/24)0.001653639
c5 Lower Parczyk et al. (2025) [8] Flag algebras>0.001524
densities (0.0007918 red vs. 0 .0008619 blue), and collapses the monochromatic K5 density
from 0.00177836 all the way down to 0 .001653639321. Analogously, on the 192-vertex 3-class
space Z3 ×F 6
2, softening the single intra-block orbit Q(u⊕v ) = 1 from 0 to p = 343/3125 lifts
the edge density from 23 /48 ≈ 0.479167 to 18569 /37500 ≈ 0.495173 and lowers Φ 4(p) from
3389/110592 ≈ 0.030644 down to 0.030140621, outperforming both 768-vertex records with 4 ×
fewer blocks and fullO +(6,2) symmetry.
1.2 Main Theorems
Theorem 1(Improved K4 Ramsey Multiplicity Bound).For the192-vertex1-parameter
O+(6, 2)-invariant symmetric graphon W4(p)on Z3×F6
2 defined in Section 4, the monochromatic
K4 density is given identically by the degree-6polynomial
Φ4(p) = 3389
110592 − 7
768p+ 1505
36864p2 + 35
13824p3 + 427
36864p4 + 7
12288p6.(1)
Evaluating atp= 343/3125 = 0.10976yields
c4 ≤ 388048538463899272265489
12874603271484375000000000 = 0.0301406210569127. . . <0.030140622.
Theorem 2(Improved K5 Ramsey Multiplicity Bound).Evaluating the256-vertex2-parameter
O+(6, 2)-invariant symmetric graphon W5(x, y)on Z4 ×F 6
2 defined in Section 5 at( x, y) =
(7/24,1/24)yields
c5 ≤ 97723856789653747
59096234310355648512 = 0.00165363932118648. . . <0.00165364.
Table 1 summarizes the historical progression. For c5, Theorem 2 reduces the upper bound
by 5.403 × 10−5 relative to [ 8]—a factor of 4 .38× larger than the 1 .233 × 10−5 reduction
achieved by [ 8] over Thomason [ 10]—and closes 29 .42% of the entire remaining interval
(0.001524, 0.001707674]. For c4, Theorem 1 improves upon [ 8] by 4.236 × 10−6 (0.78% of the
remaining gap above 0.0296) and upon McKay [7] by 1.652×10 −6 (0.30%).
2 Finite First-Moment Framework for Step Graphons
To keep both our mathematical exposition and our Lean 4 formalization completely elementary,
we bypass continuous measure theory and Lov´ asz–Szegedy graph-limit convergence entirely,
proving directly over finite probability spaces that every finite symmetric matrix W:U×U→
[0,1] yields an explicit finite-Nexistence bound for simple graphs.
3

--- Page 4 ---
Definition 2.1.Let U be a finite nonempty set of cardinality m = |U| ≥1, let W:U×U→
[0, 1] be symmetric ( W(u, v) = W(v, u) for all u, v∈U ), and let t≥ 1 be an integer. Define
thegraphon monochromatict-clique sumandnormalized densityby
St(W) :=
X
(u1,...,ut)∈Ut

 Y
1≤i<j≤t
W(ui, uj) +
Y
1≤i<j≤t

1−W(u i, uj)


,
Φt(W) := St(W)
mt .
Note that the diagonal values W(u, u) enter St(W) whenever two coordinates ui = uj
coincide; in particular, setting W(u, u) = 1 (as in our constructions) corresponds to edges
between distinct vertices of the same block being present with probability 1 (a complete block),
which is completely legitimate for simple graphs without loops.
Proposition 2.2(Finite First-Moment Existence Bound).Let U be a finite nonempty set of
size m≥ 1, let W:U×U→ [0, 1]be symmetric, and let t, N∈N . Then there exists a simple
graphGon vertex setV={0,1, . . . , N−1}such that
t!

kt(G) +k t(G)

≤
N
m
t
St(W).(2)
Proof. Fix a bijection ι:{ 0, . . . , m−1} ∼− →Uand assign each vertex x∈V = {0, . . . , N−1}
the block type τ(x) := ι(xmodm ) ∈U . Each block fiber τ−1(u) (u∈U ) has cardinality at
most⌈N/m⌉.
Let EN := {(x, y) ∈V 2 : x < y}denote the set of unordered pairs of distinct vertices.
Consider the finite product Bernoulli probability space Ω = {0, 1}EN where each pair e =
(x, y) ∈E N is independently placed in the edge set of a simple graph G(ω) with probability
P(x, y) :=W(τ(x), τ(y))∈[0,1]:
Pr(ω) :=
Y
e=(x,y)∈EN

ω(e)P(x, y) +

1−ω(e)

1−P(x, y)

.
Then Pr(ω) ≥ 0 for every ω∈ Ω, P
ω∈Ω Pr(ω) = 1, and for any fixed subset F⊆E N of
pairs, the marginal probability that every e∈F is present (resp. absent) is Q
e∈F P(e) (resp.Q
e∈F (1−P(e))).
For any t-element subset S⊆V , let E(S) := {(x, y) ∈E N : x, y∈S}. Then S is a t-clique
in G(ω) if and only if ω(e) = 1 for all e∈E (S), and a t-clique in G(ω) if and only if ω(e) = 0
for alle∈E(S). By linearity of expectation over all
N
t

subsetsS∈
V
t

,
E

kt(G) +k t(G)

=
X
S∈(V
t )

 Y
e∈E(S)
P(e) +
Y
e∈E(S)

1−P(e)


.
Each t-element subset S∈
V
t

corresponds to exactly t! injective t-tuples g = (g1, . . . , gt) ∈V t
with image S. Since P is symmetric, for any injective g with image S we have Q
e∈E(S) P(e) =Q
1≤i<j≤t P(gi, gj) and similarly for 1 −P . Dropping the injectivity restriction adds only
4

--- Page 5 ---
nonnegative terms, giving
E

t!

kt(G) +k t(G)

=
X
g∈V t
ginjective

Y
i<j
W(τ(g i), τ(gj)) +
Y
i<j

1−W(τ(g i), τ(gj))



≤
X
g∈V t

Y
i<j
W(τ(g i), τ(gj)) +
Y
i<j

1−W(τ(g i), τ(gj))



=
X
(u1,...,ut)∈Ut
 tY
k=1
|τ−1(uk)|
!
Y
i<j
W(ui, uj) +
Y
i<j

1−W(u i, uj)



≤
N
m
t
St(W).
Since Ω is finite and P
ω∈Ω Pr(ω) = 1, there exists at least one ω∈ Ω whose graph G = G(ω)
satisfies (2).
Corollary 2.3(Asymptotic Upper Bound).Under the hypotheses of Proposition 2.2, for every
N > tthere exists a simple graphGonNvertices satisfying
kt(G) +k t(G)N
t
 ≤
N+m
N−t
t
Φt(W).
Consequently, for every ε >0there exists N0 ∈N such that for all N≥N 0 there is an N-vertex
simple graphGwith

kt(G) +k t(G)

/
N
t

≤Φ t(W) +ε; in particular,c t ≤Φ t(W).
Proof. For N > t, we have t!
N
t

= N(N− 1) ··· (N−t + 1) ≥ (N−t )t > 0 and ⌈N/m⌉ ≤
(N+m)/m. Dividing (2) byt!
N
t

yields
kt(G) +k t(G)N
t
 ≤ ((N+m)/m) tSt(W)
(N−t) t =
N+m
N−t
t
Φt(W).
AsN→ ∞,

(N+m)/(N−t)
t →1, whencec t ≤Φ t(W).
3 The Hyperbolic Orthogonal Space( F6
2, Q)and Reflection-
Word Orbit Reduction
On the 6-dimensional vector space F6
2 (with bitwise addition denoted u⊕v ), define the standard
non-degenerate quadratic form of hyperbolic (plus) type
Q(x) :=x 0x1 +x 2x3 +x 4x5 ∈F 2, x= (x 0, x1, x2, x3, x4, x5)∈F 6
2.
Its associated alternating bilinear form is
B(x, y) :=Q(x⊕y) +Q(x) +Q(y) =x 0y1 +x 1y0 +x 2y3 +x 3y2 +x 4y5 +x 5y4 ∈F 2,
which satisfies B(x, x) = 0, B(x, y) = B(y, x), and bi-additivity B(x⊕z, y) = B(x, y) +B(z, y).
Direct counting over the three hyperbolic planes gives|{v∈F 6
2 : Q(v) = 1}| = 28 anisotropic
vectors and|{v∈F 6
2 \ {0}:Q(v) = 0}|= 35 nonzero isotropic vectors (plus 0 withQ(0) = 0).
The Cayley graph GQ := Cay(F6
2,{v : Q(v) = 1}) is a strongly regular graph with parameters
SRG(64,28,12,12), and its complement (excluding 0) is SRG(64,35,18,20).
5

--- Page 6 ---
Lemma 3.1(Orthogonal Reflections).For any anisotropic vector w∈F 6
2 with Q(w) = 1,
define the reflection
rw(x) :=x⊕B(x, w)w(x∈F 6
2).
Thenr w is an involutiveF 2-linear isometry of(F 6
2, Q): for allx, y∈F 6
2,
(i)r w(rw(x)) =x,
(ii)r w(x⊕y) =r w(x)⊕r w(y)andr w(0) = 0,
(iii)Q(r w(x)) =Q(x).
Proof. (i) Since B(w, w) = 0, we have B(rw(x), w) = B(x, w) + B(x, w)B(w, w) = B(x, w), so
rw(rw(x)) = x⊕B(x, w)w⊕B(x, w)w = x. (ii) Linearity follows immediately from the additivity
of B(·, w) in the first argument, and B(0, w) = 0 gives rw(0) = 0. (iii) Using the defining
identity Q(u⊕v ) = Q(u) +Q(v) +B(u, v) together with Q(w) = 1 and B(x, w)2 = B(x, w) in
F2,
Q(rw(x)) =Q(x) +B(x, w)Q(w) +B(x, w)B(x, w) =Q(x) +B(x, w) +B(x, w) =Q(x).
By Lemma 3.1, every finite word w = [w1, . . . , wℓ] of anisotropic vectors (Q(wj) = 1) defines
a bijective linear isometry Tw := rwℓ ◦ ··· ◦rw1 ∈O +(6, 2). The full orthogonal group O+(6, 2)
has order 40,320 = 8! and is generated by the 28 reflections{r w :Q(w) = 1}.
In evaluating Φ4(W4) and Φ 5(W5), translation invariance fixes the first vertex to (0 , 0),
leaving a sum over ( v1, v2, v3) ∈ (F6
2)3 (643 = 262,144 triples). To make both evaluations com-
pletely tractable inside the Lean 4 kernel without trusting external compilers ( native decide),
we collapse (F6
2)3 hierarchically using explicit reflection words.
Proposition 3.2(Hierarchical O+(6, 2) Orbit Reduction).Let F: (F6
2)3 →N be any function
that isO +(6,2)-invariant in the sense that
F

rw(v1), rw(v2), rw(v3)

=F(v 1, v2, v3)for allwwithQ(w) = 1and allv 1, v2, v3 ∈F 6
2.
Then there exists an explicit list O3 = {(r1,k, r2,k, r3,k, µk)}135
k=1 of135canonical orbit represen-
tatives and positive integer multiplicities with P135
k=1 µk = 262,144such that
X
v1,v2,v3∈F6
2
F(v1, v2, v3) =
135X
k=1
µk F(r1,k, r2,k, r3,k).(3)
Proof outline (formally verified inOrtho6.lean). We construct a three-level stabilizer chain
via breadth-first search over the 28 reflections:
 Level 1 (64 → 3):For each v1 ∈F 6
2, an explicit reflection word w(1)(v1) of length
≤ 2 satisfies Tw(1)(v1)(v1) = rep1(v1) ∈ {0, 1, 3} (where integers encode F6
2 in binary, so
Q(0) =Q(1) = 0 andQ(3) = 1), partitioningF 6
2 into 3 orbits of sizes 1,35,28.
 Level 2 (3 × 64 → 15):For each r1 ∈ {0, 1, 3} and each v2 ∈F 6
2, an explicit reflection
word w(2)(r1, v2) of length ≤ 4 fixes r1 and maps v2 to one of 15 canonical pairs ( r1, r2).
 Level 3 (15 × 64 → 135):For each canonical pair ( r1, r2) and each v3 ∈F 6
2, an explicit
reflection word w(3)(r1, r2, v3) of length ≤ 4 fixes both r1 and r2 and maps v3 to one of
135 canonical triples (r 1, r2, r3).
In total, 64 + 192 + 960 = 1,216 reflection words are checked explicitly. Because every Tw is a
bijection on F6
2 preserving F by Lemma 3.1, reindexing each level successively by Tw proves (3)
purely algebraically.
6

--- Page 7 ---
4 Proof of Theorem 1 (K 4 Ramsey Multiplicity)
Let U4 := Z3 ×F 6
2 (|U4| = 192). For any parameter p∈ [0, 1], define the symmetric graphon
W4(p):U 4 ×U 4 →[0,1] by
W4(p)

(a, u),(b, v)

:=



1 ifa=bandQ(u⊕v) = 0,
pifa=bandQ(u⊕v) = 1,
1 ifa̸=bandQ(u⊕v) = 1,
0 ifa̸=bandQ(u⊕v) = 0.
(4)
Since Q(0) = 0, the diagonal satisfies W4(p)((a, u), (a, u)) = 1, and symmetry follows from
u⊕v = v⊕u . At p = 0, W4(0) is the binary {0, 1} complement of the XOR product K3 ⊕G Q
(with 1s on the diagonal), having average edge density
1
192

36 + 2·28

= 92
192 = 23
48 ≈0.479167.
Raising the intra-block anisotropic weight from 0 to p∈ [0, 1] increases the edge density linearly
to
d

W4(p)

= 92 + 28p
192 = 23 + 7p
48 .
4.1 Symmetry Reduction and Closed-Form Polynomial
The group Z3 ×F6
2 acts transitively on U4 by translations (a, u) 7→ (a+a0, u⊕v0), leaving W4(p)
invariant. Moreover, every orthogonal reflection rw (Q(w) = 1) acts on U4 by (a, u) 7→ (a, rw(u))
and leavesW 4(p) invariant by Lemma 3.1(ii)–(iii).
Fixing the first vertex to (0,0)∈U 4 by translation invariance yields
S4

W4(p)

= 192
X
a1,a2,a3∈Z3
X
v1,v2,v3∈F6
2

 Y
0≤i<j≤3
W4(p)(xi, xj) +
Y
0≤i<j≤3

1−W 4(p)(xi, xj)


,
where x0 = (0, 0) and xi = (ai, vi) for i∈ {1, 2, 3}. Because each summand is invariant under
(v1, v2, v3) 7→ (rw(v1), rw(v2), rw(v3)), Proposition 3.2 collapses the 64 3 sum over (v1, v2, v3) to
just 135 canonical orbits, so the entire sum over 192 4 = 1,358,954,496 quadruples reduces to
27×135 = 3,645 terms.
Since each product has
4
2

= 6 factors affine-linear in p, Φ4(p) = S4(W4(p))/1924 is a
polynomial in p of degree at most 6. Evaluating Φ 4(p) exactly at the 7 distinct rational points
p∈ {0, 1/6, 2/6, 3/6, 4/6, 5/6, 1} (verified independently in verify records.py via direct 1923
summation without orbit reduction) uniquely determines the closed-form polynomial (1):
Φ4(p) = 3389
110592 − 7
768p+ 1505
36864p2 + 35
13824p3 + 427
36864p4 + 7
12288p6.
Observe that the linear coefficient is strictly negative ( −7/768), proving immediately that the
binary construction W4(0) (Φ4(0) = 3389/110592 ≈ 0.03064417) is strictly suboptimal within
this one-parameter family, and that Φ ′′
4(p)>0 for allp≥0, so Φ 4 is strictly convex on [0,1].
4.2 Exact Rational Evaluation atp= 343/3125
The unique real minimizer of (1) on [0,1] satisfies Φ ′
4(p∗) = 0 at
p∗ = 0.109756380897684. . . ,Φ 4(p∗) = 0.030140621056356. . .
7

--- Page 8 ---
Choosing the simple dyadic-quinary rational p = 343/3125 = 0 .10976 (within 3 .62 × 10−6
of p∗) gives edge density d(W4(343/3125)) = 18569 /37500 ≈ 0.4951733 and scaled integer
graphon Wint
4 = 3125 ·W 4(343/3125) ∈ {0, 343, 3125}. The exact integer orbit sum over the
135O +(6,2)-orbits and 27 color triples equals
Σ4 = 198 680 851 693 516 427 399 930 368,
whence
Φ4
 343
3125

= 192·Σ 4
1924 ·3125 6 = 388048538463899272265489
12874603271484375000000000 = 0.0301406210569127. . . ,
lying within 5.57 × 10−13 of the exact real minimum Φ 4(p∗). Separating red and blue contribu-
tions confirms near-perfect color balance:
t

K4, W4(343/3125)

= 194468991948133735684307
12874603271484375000000000 ≈0.015104853,
t

K4,1−W 4(343/3125)

= 10754419250875863143399
715255737304687500000000 ≈0.015035768.
Applying Corollary 2.3 completes the proof of Theorem 1.
5 Proof of Theorem 2 (K 5 Ramsey Multiplicity)
Let U5 := Z4 ×F 6
2 (|U5| = 256). For parameters x, y∈ [0, 1], define the symmetric graphon
W5(x, y):U5 ×U 5 →[0,1] by
W5(x, y)

(a, u),(b, v)

:=



1 ifa=bandQ(u⊕v) = 0,
0 ifa=bandQ(u⊕v) = 1,
xifa̸=bandu=v,
1 ifa̸=bandQ(u⊕v) = 1,
yifa̸=b, u̸=v,andQ(u⊕v) = 0.
(5)
Observe that W5(x, y) distinguishes the two isotropic inter-block orbits u = v (weight x) and
u̸=v, Q(u⊕v) = 0 (weighty). Its average edge density is
d

W5(x, y)

= 36 + 3(x+ 28 + 35y)
256 = 120 + 3x+ 105y
256 .
In the binary case ( x, y) = (0 , 0), the edge density is only 120 /256 = 15 /32 = 0 .468750,
producing t(K5, W5(0, 0)) ≈ 0.000501633 and t(K5, 1−W5(0, 0)) ≈ 0.001276731, for a combined
density Φ5(0,0) = 7459/4194304≈0.001778364>0.001720.
Allowing (x, y)∈[0,1] 2 to vary continuously reveals a sharp valley centered near
(x∗, y∗) = (0.2938139373. . . ,0.0415775102. . .),Φ 5(x∗, y∗) = 0.001653639144. . .
Choosing the remarkably simple rational point ( x, y) = (7/24, 1/24) = (0.291667, 0.041667)
yields edge density d(W5(7/24, 1/24)) = 501/1024 ≈ 0.489258 and lies within 1 .77 × 10−10 of
the two-parameter continuous minimum.
8

--- Page 9 ---
5.1 Symmetry Reduction (256 5 →15×135×256)
The graphonW 5(x, y) is invariant under three commuting families of symmetries:
(1) Translations of Z4 ×F 6
2:( a, u) 7→ (a + a0, u⊕v0), fixing x0 = (0, 0) and factoring out
256.
(2) Color permutations S3 fixing0 ∈Z 4:any permutation σ of {1, 2, 3} (extended
by σ(0) = 0) preserves equality of color indices ai = aj, reducing the 4 3 = 64 triples
(a1, a2, a3) ∈Z 3
4 to exactly 15 canonical color orbits (one orbit of size 1, seven of size 3,
and seven of size 6: 1 + 7·3 + 7·6 = 64).
(3) Orthogonal reflections O+(6, 2):by Lemma 3.1, every reflection rw (Q(w) = 1)
preserves both u = v and Q(u⊕v ), so for fixed ( a1, a2, a3) the inner sum over x4 =
(a4, v4) ∈U 5 is an O+(6, 2)-invariant function of (v1, v2, v3) ∈ (F6
2)3. By Proposition 3.2,
the 643 = 262,144 sum over (v1, v2, v3) collapses to the exact same 135 canonical orbits.
Let Wint
5 := 24 ·W 5(7/24, 1/24) ∈ {0, 1, 7, 24} and Bint
5 := 24 −W int
5 . For each canonical
triple (v1, v2, v3) and color triple ( a1, a2, a3), the inner sum factors cleanly across the six edges
among{x 0, x1, x2, x3}and the four edges incident tox 4:
T(a1, a2, a3;v 1, v2, v3) =R 6
X
x4∈U5
3Y
i=0
Wint
5 (xi, x4) +B 6
X
x4∈U5
3Y
i=0
Bint
5 (xi, x4),
whereR 6 = Q
0≤i<j≤3 Wint
5 (xi, xj) andB 6 = Q
0≤i<j≤3 Bint
5 (xi, xj).
5.2 Exact Five-Chunk Evaluation
Partitioning the 135 canonical O+(6, 2)-orbits into five contiguous slices of 27 orbits each yields
the exact integer subtotals reported in Table 2 (each individually certified by kernel definitional
equalityrflin Lean 4).
Table 2: Exact integer orbit-slice subtotals for Wint
5 = 24 ·W 5(7/24, 1/24) across the 135
O+(6,2)-orbits.
Lean 4 Module Orbit Indices Exact Integer Subtotal
EvalC5Chunk0.lean0. . .26 32 905 604 513 663 281 152
EvalC5Chunk1.lean27. . .53 118 602 675 986 076 495 360
EvalC5Chunk2.lean54. . .80 120 033 743 537 179 035 648
EvalC5Chunk3.lean81. . .107 70 215 007 540 313 438 208
EvalC5Chunk4.lean108. . .134 108 554 500 509 492 215 808
Total (Σ5)0. . .134450 311 532 086 724 466 176
Multiplying by the translation factor 256 and dividing by 256 5 ·24 10 gives
Φ5
 7
24, 1
24

= 256·Σ 5
2565 ·24 10 = 97723856789653747
59096234310355648512
= 0.00165363932118648. . . <0.00165364,
with balanced color components t(K5, W5) ≈ 0.000791754 and t(K5, 1 −W 5) ≈ 0.000861885.
Applying Corollary 2.3 completes the proof of Theorem 2.
6 Formal Verification in Lean 4 and Independent Checks
To eliminate any possibility of arithmetic, indexing, symmetry, or floating-point error, the
complete proofs of Proposition 2.2, Corollary 2.3, Proposition 3.2, Theorem 1, and Theorem 2
9

--- Page 10 ---
have been formalized end-to-end inLean 4 (v4.31.0) + Mathliband released under the
MIT license at
https://github.com/lluiseriksson/ramsey-multiplicity-k4-k5(tagv1.0.0).
Table 3: Module architecture of the Lean 4 formalization (RamseyMultiplicity).
File Formalized Content
Defs.lean monoCliqueCount,ramseyMultDensity,
IsRamseyMultUpperBound, and limit bridge
limit le of isRamseyMultUpperBound
FirstMoment.leanFinite product Bernoulli space,exists graph monoClique le
(Proposition 2.2), andgraphon isRamseyMultUpperBound
(Corollary 2.3)
Ortho6.leanHyperbolic formQ6, reflectionsrefl6, algebraic proof of
Lemma 3.1, verification of 1,216 reflection words, and
sum f2 6 cube eq orbs3(Proposition 3.2)
EvalC4.lean Definition of W4Real, kernel proof of Σ 4, and headline theorems
ramsey multiplicity k4 exactand
ramsey multiplicity k4 record
EvalC5Base.leanDefinition ofW5Real, translation andS 3 color-symmetry
reductions, and provably equivalent 64-bit bitmask evaluator
W5Fast(q6Mask = 0x8777788878887888)
EvalC5Chunk0..4.leanFive parallel kernelrflevaluations of the 135O +(6,2)-orbits
(Table 2)
EvalC5.leanAssembly oframsey multiplicity k5 exactand
ramsey multiplicity k5 record
CheckAxioms.lean #print axiomsaudit of all five headline theorems
Strict kernel-only trust boundary.Every finite calculation in Ortho6.lean, EvalC4.lean,
and EvalC5Chunk0..4.lean is checked strictly inside the Lean 4 kernel via definitional re-
duction (rfl) or decide, withzero native decide,zero sorry,zero admit,zero custom
axioms, andzero compiler warnings. To keep kernel reduction fast without leaving the ker-
nel, EvalC5Base.lean defines a raw-Nat evaluator W5Fast using the 64-bit lookup mask q6Mask
:= 0x8777788878887888 for Q(u⊕v ) and proves W5Fast eq W5Nat and sumU4 eq fast for-
mally before evaluating the five parallel chunks (each completing in 25–36 seconds). Running
lake env lean CheckAxioms.lean confirms that all five headline theorems depend exclusively
on Lean’s three standard axioms[propext, Classical.choice, Quot.sound]:
RamseyMultiplicity.ramsey multiplicity k4 exact,
RamseyMultiplicity.ramsey multiplicity k4 record,
RamseyMultiplicity.ramsey multiplicity k5 exact,
RamseyMultiplicity.ramsey multiplicity k5 record,
RamseyMultiplicity.limit le of isRamseyMultUpperBound.
Independent exact-arithmetic verification.As an additional cross-check independent of
the 135-orbit O+(6, 2) reduction, the repository includes a zero-dependency standard-library
Python script verify records.py using exact rational arithmetic ( Fraction). In under
10 seconds, it verifies: (i) the closed-form polynomial (1) directly at 7 rational points over all
1923 triples, confirming Φ4(343/3125) identically; and (ii) the exact K5 fraction Φ5(7/24, 1/24)
via direct matrix-vector contraction on 256 vertices using only the 3-orbit partition of v1 ∈F 6
2.
10

--- Page 11 ---
7 Concluding Remarks and Open Questions
Our results demonstrate that relaxing discrete {0, 1} Cayley-graph blow-ups to continuous
[0, 1]-valued symmetry-invariant step graphons yields substantial improvements on classical
Ramsey multiplicity constants while simultaneously simplifying the underlying structure (192
blocks with 1 parameter for c4, 256 blocks with 2 parameters for c5, both invariant under
O+(6,2)).
Several natural directions remain open:
(1) Tightening the remaining gaps:The exact values of c4 ∈ (0.0296, 0.030140622) and
c5 ∈ (0.001524, 0.00165364) remain open. Even within finite step graphons, optimizing
continuous edge weights on larger symmetry groups—such as O±(8, 2) on F8
2 (256 vertices
per block) or non-uniform vertex weights—may yield further reductions.
(2) Higher cliques (t≥ 6):Exploratory sweeps over Zr ×F6
2 with O+(6, 2)-invariant weights
yielded c6 ≤ 0.7567 · 2−14, which does not improve the best known bound 0 .7445 · 2−14
of Deza, Franek, and Liu [ 1] (built from 1024-vertex intersection graphs). Applying
continuous weight relaxation directly to the Johnson / intersection-graph architecture or
toO +(8,2) is a promising avenue forc 6.
(3) Finite-graph derandomization:While Corollary 2.3 guarantees explicit N-vertex
simple graphs approaching Φ4(343/3125) and Φ5(7/24, 1/24) as N→ ∞, constructing
small explicit deterministic graphs (e.g., on N≤ 1000 vertices) matching these continuous
graphon bounds via conditional expectations remains an interesting computational
challenge.
AI Assistance Disclosure and Code Availability
This research was conducted by Lluis Eriksson with AI assistance fromGoogle Antigravity
for continuous graphon parameter sweeps, O+(6, 2) reflection-word synthesis, Lean 4 proof
engineering, and manuscript drafting. All mathematical claims, exact rational identities, and
formal proofs are independently machine-checked by the Lean 4 kernel ( v4.31.0) and by
the standalone Python verifier. Complete source code, continuous-integration verification
logs, and exact-arithmetic scripts are publicly available under the MIT License at https:
//github.com/lluiseriksson/ramsey-multiplicity-k4-k5(tagv1.0.0).
References
[1] A. Deza, F. Franek, and M. J. Liu. On a conjecture of Erd˝ os for multiplicities of cliques.
Journal of Discrete Algorithms, 17:9–14, 2012.
[2] P. Erd˝ os. On the number of complete subgraphs contained in certain graphs.Magyar
Tudom´ anyos Akad´ emia Matematikai Kutat´ o Int´ ezet´ enek K¨ ozlem´ enyei, 7(3):459–464, 1962.
[3] C. Even-Zohar and N. Linial. A note on the inducibility of 4-vertex graphs.Graphs and
Combinatorics, 31(5):1367–1380, 2015.
[4] F. Franek and V. R¨ odl. 2-colorings of complete graphs with a small number of monochro-
maticK 4 subgraphs.Discrete Mathematics, 114(1–3):199–203, 1993.
[5] A. W. Goodman. On sets of acquaintances and strangers at any party.The American
Mathematical Monthly, 66(9):778–783, 1959.
[6] A. Grzesik, J. Lee, B. Lidick´ y, and J. Volec. On tripartite common graphs.Combinatorics,
Probability and Computing, 31(5):907–923, 2022 (arXiv:2012.02057, 2020).
11

--- Page 12 ---
[7] B. D. McKay. Personal communication (reported in O. Parczyk, S. Pokutta, C. Spiegel,
and T. Szab´ o,arXiv:2206.04036v3, p. 34), 2024.
[8] O. Parczyk, S. Pokutta, C. Spiegel, and T. Szab´ o. New Ramsey multiplicity bounds
and search heuristics.Foundations of Computational Mathematics, 25:1777–1814, 2025
(arXiv:2206.04036v3).
[9] A. Thomason. A disproof of a conjecture of Erd˝ os in Ramsey theory.Journal of the
London Mathematical Society, 2(2):246–255, 1989.
[10] A. Thomason. Graph products and monochromatic multiplicities.Combinatorica,
17(1):125–134, 1997.
12
