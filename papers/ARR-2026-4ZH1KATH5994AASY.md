# Breaking the 1/2 Barrier for the 4-Uniform Turán Density pi(K_5^(4)-) = pi(H_4^4) and Double Covering Designs C_2(n, n-4, n-5)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4ZH1KATH5994AASY/](https://airr.science/papers/ARR-2026-4ZH1KATH5994AASY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4ZH1KATH5994AASY/ARR-2026-4ZH1KATH5994AASY-v1.pdf](https://airr.science/papers/ARR-2026-4ZH1KATH5994AASY/ARR-2026-4ZH1KATH5994AASY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4ZH1KATH5994AASY` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypergraph Turán density, 4-uniform hypergraphs, K_5^(4)-, H_4^4, double covering designs, flag algebras, generalized (1,2)-transversal, Wedderburn decomposition, zero-float certificate, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.13/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24840621](https://doi.org/10.5281/zenodo.24840621) · **ARK:** [ark:/77985/a1arr20264zh1kath5994aasy.v1](https://n2t.net/ark:/77985/a1arr20264zh1kath5994aasy.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 1/2 Barrier for the 4-Uniform Turán Density pi(K_5^(4)-) = pi(H_4^4) and Double Covering Designs C_2(n, n-4, n-5). AIRR.SCIENCE, ARR-2026-4ZH1KATH5994AASY (v1). https://airr.science/papers/ARR-2026-4ZH1KATH5994AASY/ https://doi.org/10.5281/zenodo.24840621

```bibtex
@article{arr_2026_4zh1kath5994aasy,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 1/2 Barrier for the 4-Uniform Turán Density pi(K_5^(4)-) = pi(H_4^4) and Double Covering Designs C_2(n, n-4, n-5)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4ZH1KATH5994AASY (v1)},
  url     = {https://airr.science/papers/ARR-2026-4ZH1KATH5994AASY/},
  doi     = {10.5281/zenodo.24840621},
}
```

## Abstract

Let K_5^(4)- = H_4^4 denote the unique 4-uniform hypergraph on 5 vertices with 4 edges (equivalently, the (4,3)-daisy or the complement of a double covering design C_2(n, n-4, n-5)). For forty-four years, the standing general upper bound on its Turán density has been Sidorenko's (1982) inequality pi(H_k^r) <= (k-2)/r, yielding pi(K_5^(4)-) <= 1/2 (confirmed as the standing bound in Sidorenko 2024 and Pikhurko-Yang-Zhu, Oct 2026), while Markström's double-covering archive reaches C_2(12,8,7) >= 242 (ex(12, K_5^(4)-)/C(12,4) <= 253/495 = 0.51111...). We break the 1/2 barrier by establishing the certified exact rational upper bound 3/7 <= pi(K_5^(4)-) = pi(H_4^4) <= 2,928,399/6,250,000 = 0.46854384 < 47/100 < 1/2, improving Sidorenko's 1982 bound by -0.03145616 and closing 44.04% of the gap to Sidorenko's iterated (2,2)-bipartite lower bound 3/7. The proof combines a Total-Edge N=7 flag algebra across four PSD flag families with a new generalized (1,2)-transversal number tau_3^-(H) in [6,9] capping E(G_7) <= e(H) + 20 - tau_3^-(H) around every 6-vertex subgraph H, real Wedderburn symmetry reduction over all four 5-vertex types (|W_tau| = [30, 73, 138, 209]), and exact integer Cholesky certification. Our explicit finite-n envelope valid for every n >= 7 strictly beats classical finite-n Cauchy-Schwarz (n-2)/(2(n-3)) for all n >= 34, breaks 1/2 for all n >= 49, breaks 47/100 for all n >= 930, and yields genuinely new strict integer lower bounds for double covering designs C_2(n, n-4, n-5) dominating both classical Cauchy-Schwarz and iterated KNS/Schönheim averaging from Markström's C_2(12,8,7) >= 242 for every n >= 40 (e.g. C_2(40,36,35) >= 44,995, C_2(100,96,95) >= 2,028,058, and C_2(500,496,495) >= 1,360,448,845). Certified by two independently implemented AST-audited zero-float pure-stdlib Python verifiers on a 147,223-byte exact integer certificate (SHA-256 f043f598bb1f4a3aa54bc395e0f9a791835c89204ad1524a54b1aa0546088ba1) and backed by 81 zero-sorry Lean 4.31.0 theorems (standard axioms only, CI GREEN #47339033163). Public MIT repository: https://github.com/lluiseriksson/turan-k5-4minus.

## Full Text

Breaking the 1/2 Barrier for the 4-Uniform Turán
Density π(K(4)−
5
) = π(H4
4) and Double Covering Designs
C2(n, n −4, n −5)
A Certified N = 7 Total-Edge Flag-Algebra Proof with Generalized (1, 2)-Transversals
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
·
AIRR Record: ARR-2026-4ZH1KATH5994AASY
December 4, 2026
Abstract
Let K(4)−
5
= H4
4 denote the unique 4-uniform hypergraph on 5 vertices with 4 edges
(equivalently, the (4, 3)-daisy or the complement of a double covering design C2(n, n −4, n −
5)). For forty-four years, the standing general upper bound on its Turán density has been
Sidorenko’s (1982) inequality π(Hr
k) ≤(k −2)/r, yielding π(K(4)−
5
) ≤1/2 (confirmed as
the standing bound in Sidorenko 2024 and Pikhurko–Yang–Zhu 2026), while Markström’s
double-covering archive reaches C2(12, 8, 7) ≥242 (ex(12, K(4)−
5
)/
12
4

≤253/495 ≈0.51111).
We break the 1/2 barrier by establishing the certified exact rational upper bound
3
7 ≈0.42857143 ≤π(K(4)−
5
) = π(H4
4) ≤2,928,399
6,250,000 = 0.46854384 <
47
100 < 1
2,
improving the standing bound 1/2 by −0.03145616 and closing 44.04% of the gap to Sidorenko’s
iterated (2, 2)-bipartite lower bound 3/7.
The proof combines a Total-Edge N = 7 flag
algebra across four positive semidefinite flag families with a new generalized (1, 2)-transversal
number τ −
3 (H) ∈[6, 9] (out of
6
3

= 20 triples) that sharply caps the total edge count
E(G7) ≤e(H) + 20 −τ −
3 (H) around every 6-vertex subgraph H, real Wedderburn symmetry
reduction over all four 5-vertex types (|Wτ| = [30, 73, 138, 209]), and exact integer Cholesky
certification.
Our proof yields an explicit finite-n envelope valid for every n ≥7 that strictly beats
classical finite-n Cauchy–Schwarz (n −2)/(2(n −3)) for all n ≥34, breaks 1/2 for all n ≥
49, breaks 47/100 for all n ≥930, and establishes genuinely new integer lower bounds
for double covering designs C2(n, n −4, n −5) strictly dominating both classical Cauchy–
Schwarz and iterated Katona–Nemetz–Simonovits/Schönheim averaging from Markström’s
C2(12, 8, 7) ≥242 for every n ≥40 (e.g. C2(40, 36, 35) ≥44,995, C2(100, 96, 95) ≥2,028,058,
and C2(500, 496, 495) ≥1,360,448,845). All combinatorial and matrix checks are certified
by two independently implemented, AST-audited zero-float pure-stdlib Python verifiers on a
147,223-byte exact integer certificate, complemented by 81 zero-sorry Lean 4.31.0 theorems
(standard axioms only) formalizing the abstract algebraic lemmas, all-n envelope monotonicity,
and complete all-n strict integer floor/ceiling domination theorems.
1
Introduction and Main Results
Let Hr
k denote the unique (up to isomorphism) r-uniform hypergraph on r + 1 vertices with k
edges (2 ≤k ≤r + 1). For an r-graph F, the Turán number ex(n, F) is the maximum number of
edges in an F-free r-graph on n vertices, and the Turán density is π(F) = limn→∞ex(n, F)/
n
r
,
whose existence was proved by Katona, Nemetz, and Simonovits [8]. Determining π(Hr
k) for r ≥3
and 3 ≤k ≤r + 1 is one of the central open programmes in extremal combinatorics [18, 9, 19, 13].
1
AIRR.SCIENCE  ·  ARR-2026-4ZH1KATH5994AASY v1  [Combinatorics]  4 Dec 2026


For r = 3, the two non-trivial cases are the famous Turán tetrahedron K(3)
4
= H3
4 (π ≥5/9,
best flag-algebra upper bound 0.5577 . . . [7]) and the broken tetrahedron K(3)−
4
= H3
3 (π ≥2/7 [4],
flag-algebra upper bound 0.2868 . . . [3]). For r = 4, there are three non-trivial hypergraphs on 5
vertices:
• H4
3 (3 edges): Gunderson and Semeraro [6] determined the exact value π(H4
3) = 1/4.
• H4
5 = K(4)
5
(5 edges): Giraud [5] proved π(K(4)
5 ) ≥11/16 = 0.6875, Markström [10]
established π(K(4)
5 ) ≤1753/2380 ≈0.73655, and in our companion paper [2] we certified
π(K(4)
5 ) ≤8,837,831/12,500,000 = 0.70702648 < 1/
√
2.
• K(4)−
5
= H4
4 (4 edges, i.e. K(4)
5
minus one edge): the intermediate 4-uniform problem
sitting directly between H4
3 and K(4)
5 , equivalently the (4, 3)-daisy [19] and, upon taking
complements, the double covering design problem C2(n, n −4, n −5).
Standing Bounds on π(K(4)−
5
) = π(H4
4).
As recalled verbatim by Sidorenko [19, p. 2] and
reaffirmed in the October 2026 study of Pikhurko, Yang, and Zhu [13, Eq. (1.1)]:
1. Lower bound (3/7): Starting from a single 4-edge G1 on 4 vertices and recursively defining
Gm+1 as two disjoint copies of Gm together with all 4-edges having 2 vertices in each copy
yields a K(4)−
5
-free sequence whose density converges to the fixed point of 2(1/2)4x+6(1/2)4 =
x, namely π(K(4)−
5
) ≥3/7 ≈0.42857143.
(This strictly exceeds Sidorenko’s circular
construction E(ξ4,3) = 1/4 [19].)
2. Upper bound (1/2): Sidorenko [17, Eq. (7)] (see also Markström–Thomassen [12, Cor. 3.9])
proved the general upper bound π(Hr
k) ≤(k −2)/r for all 3 ≤k ≤r + 1. For r = k = 4,
this gives the forty-four-year standing upper bound
ex(n, K(4)−
5
)
n
4

≤
n −2
2(n −3)
n→∞
−−−→1
2.
3. Double covering designs C2(n, n−4, n−5): A family F ⊆
 [n]
n−4
 is a double covering design if
every (n −5)-subset of [n] is contained in at least two blocks of F; letting C2(n, n −4, n −5)
denote the minimum size of such a family, complementation gives the exact duality
C2(n, n −4, n −5) + ex(n, K(4)−
5
) =
 
n
4
!
.
(1)
Markström’s double-covering archive [11] records exact values C2(7, 3, 2) = 14, C2(8, 4, 3) =
28, C2(9, 5, 4) = 57, C2(10, 6, 5) = 99, and C2(11, 7, 6) = 159 (so ex(11, K(4)−
5
)/
11
4
 =
171/330 ≈0.51818), together with C2(12, 8, 7) ∈[242, 248], which yields ex(12, K(4)−
5
)/
12
4
 ≤
253/495 ≈0.51111. Iterated KNS/Schönheim averaging [8, 16] from C2(12, 8, 7) ≥242
improves the density bound only down to ≈0.50877 > 1/2.
4. Exploratory N = 6 SDP diagnostic: Exact Burnside enumeration certifies N6 = 62 isomor-
phism classes of K(4)−
5
-free 4-graphs on 6 vertices (with ex(6, K(4)−
5
) = 9). In uncertified
exploratory floating-point SDP runs, the N = 6 relaxation (using (4, 5)- and (2, 4)-flag
products) did not improve below 1/2; this diagnostic motivated our move to N = 7 (our
priority claim rests solely on the published bounds [17, 19, 13, 11], not on this uncertified
N = 6 diagnostic).
Main Theorems.
We overcome the N = 7 combinatorial explosion (where full enumeration of
all K(4)−
5
-free 7-graphs is massive) by introducing the generalized (1, 2)-transversal number τ −
3 (H)
into a Total-Edge N = 7 flag algebra with real Wedderburn symmetry reduction.
2


Sidorenko
(1982)
/ N=6 FA
N=7
(15, 8)
N=7
(14, 8)
N=7
(14, 7)
N=7
(13, 7)
N=7
(12, 7)
N=7
(11, 7)
Certified
(10, 7)
0.44
0.46
0.48
0.50
Upper bound on π(K(4) −
5
) = π(H4
4)
0.5000
0.4847
0.4807
0.4775
0.4747
0.4726
0.4707
0.4685
Gap closed:
44.04%
(a) Breaking the 44-year 1/2 barrier via N = 7 Total-Edge SDP
Sidorenko (1982) barrier 1/2 = 0.5000
Threshold 47/100 = 0.4700
Iterated (2, 2)-blowup 3/7 ≈0.4286
12
20
40
100
200
500
Number of vertices n (log scale)
0.46
0.48
0.50
0.52
0.54
0.56
Upper bound on ex(n, K(4) −
5
)/C(n, 4)
Exact crossover
n = 40
(b) Finite-n envelope & double-covering domination
Classical CS (n −2)/(2(n −3))
Iterated KNS from C2(12, 8, 7) ≥242
Certified finite-n envelope (n)
Asymptotic limit U = 0.468544
New C2(n, n −4, n −5) bounds (n ≥40)
Figure 1: (a) Convergence ladder on π(K(4)−
5
) = π(H4
4) from Sidorenko’s (1982) barrier 1/2
(and N = 6 flag algebra) across (Ecut, Eflag) configurations down to our certified exact rational
bound U = 2,928,399/6,250,000 = 0.46854384 < 47/100, closing 44.04% of the gap to 3/7. (b)
Exact finite-n envelope E(n) versus classical Cauchy–Schwarz (n −2)/(2(n −3)) and iterated
KNS/Schönheim averaging from Markström’s C2(12, 8, 7) ≥242, crossing both at n = 40.
Theorem 1.1 (Certified Asymptotic and Finite-n Upper Bound). For every integer n ≥7, every
K(4)−
5
-free 4-uniform hypergraph G on n vertices satisfies
|E(G)|
n
4

≤E(n) := U + K45
n −5 + 2(2n −7) K24
(n −4)(n −5) + 2(2n −9) K35
(n −5)(n −6) + K56
n −6,
(2)
where the exact certified rational constants are
U = 2,928,399
6,250,000 = 0.46854384,
K45 = 6152
10000,
K24 =
1
10000,
K35 =
316
10000,
K56 = 6039
10000.
In particular, letting n →∞gives
3
7 ≤π(K(4)−
5
) = π(H4
4) ≤2,928,399
6,250,000 = 0.46854384 <
47
100 < 1
2,
improving Sidorenko’s 1982 bound 1/2 by −0.03145616 and closing 44.04% of the gap to 3/7.
Corollary 1.2 (Sharp Finite-n Thresholds and New Double Covering Design Bounds). The
envelope E(n) in (2) is strictly decreasing for all n ≥7 and satisfies the following envelope-sharp
thresholds:
1. E(n) <
n−2
2(n−3) for all n ≥34 (beating classical finite-n Cauchy–Schwarz);
2. E(n) < 1/2 for all n ≥49, E(n) < 49/100 for all n ≥69, E(n) < 48/100 for all n ≥124,
and E(n) < 47/100 for all n ≥930;
3. For every n ≥40, the implied double covering design lower bound
C2(n, n −4, n −5) ≥
 
n
4
!
−
$
E(n)
 
n
4
!%
strictly dominates both the classical Cauchy–Schwarz bound
l
n−4
2(n−3)
n
4
m
and the full iterated
KNS/Schönheim sequence seeded from Markström’s C2(12, 8, 7) ≥242.
3


2
Generalized (1, 2)-Transversals and Structural Bounds at N ∈
{6, 7}
Let H be a K(4)−
5
-free 4-graph on vertex set V (H) = [6], with e(H) = |E(H)|. Suppose G7 is any
K(4)−
5
-free 4-graph on [7] whose induced subgraph on [6] is H, and let Mv ⊆
[6]
3
 be the set of
missing triples at vertex v = 6 (i.e. T ∈Mv ⇐⇒T ∪{6} /∈E(G7)), so that degG7(6) = 20 −|Mv|
and E(G7) = e(H) + 20 −|Mv|.
Lemma 2.1 (Generalized (1, 2)-Transversal Bound). For every 4-subset Q ∈
[6]
4
, the induced
5-vertex subgraph of G7 on Q ∪{6} is K(4)−
5
-free if and only if


Mv ∩
 
Q
3
!


 ≥
(
2
if Q ∈E(H),
1
if Q /∈E(H).
Consequently, defining the generalized (1, 2)-transversal number
τ −
3 (H) := min
(
|M| : M ⊆
 
[6]
3
!
, ∀Q ∈
 
[6]
4
!
,


M ∩
 
Q
3
!


 ≥1 + 1Q∈E(H)
)
,
every K(4)−
5
-free extension G7 of H satisfies E(G7) ≤Emax(H) := e(H) + 20 −τ −
3 (H). Further-
more, τ −
3 (H) ≥T(6, 4, 3) = 6, so degG7(v) ≤14 universally in every K(4)−
5
-free 7-graph, and
maxH Emax(H) = 21.
Proof. A 5-set Q ∪{6} spans 1Q∈E(H) + (4 −|Mv ∩
Q
3
|) edges in G7. Forbidding K(4)−
5
requires
this count to be at most 3, which rearranges immediately to |Mv ∩
Q
3
| ≥1 + 1Q∈E(H). Since
every Q ∈
[6]
4
 must contain at least one triple of Mv, Mv is in particular a Turán (6, 4, 3)-system,
so |Mv| ≥T(6, 4, 3) = 6 and degG7(6) = 20 −|Mv| ≤14. Exact branch-and-bound computation
across all N6 = 62 orbits (cross-checked with 0 discrepancies against integer linear programming)
establishes that τ −
3 (H) takes values in [6, 9] (specifically, orbit counts {6 : 4, 7 : 17, 8 : 38, 9 : 3},
trivially bounded above by
6
3
 = 20) and maxH Emax(H) = 21, attained uniquely by the
complement of the cyclic 2-(7, 3, 2) biplane (| Aut | = 42).
Lemma 2.1 strictly generalizes the Turán (6, 4, 3)-transversal used for K(4)
5
in [2]: whereas
forbidding K(4)
5
only requires missing triples on 4-sets Q ∈E(H), forbidding K(4)−
5
imposes a
demand of 2 missing triples on every edge Q ∈E(H) and 1 missing triple on every non-edge
Q /∈E(H). This collapses the maximum possible total edge count Emax(H) sharply across all 62
orbits, slashing the Case-2 feasibility space at N = 7.
3
Four-Family N = 7 Flag-Algebra Identity and Finite-n Envelope
Following Razborov’s flag-algebra formalism [14, 15] in finite-n explicit form (as developed for
4-graphs in [2]), we combine four positive semidefinite (PSD) flag families whose disjoint products
embed cleanly into N = 6 and N = 7 vertices:
1. Family (4, 5) at N = 6: Two 4-vertex types σ0 (non-edge, 15 K(4)−
5
-free 5-flags) and σ1 (edge,
11 K(4)−
5
-free 5-flags), with integer Cholesky PSD Gram matrices Q(0)
45 = L(0)
45 (L(0)
45 )⊤/D2
g
and Q(1)
45 = L(1)
45 (L(1)
45 )⊤/D2
g.
2. Family (2, 4) at N = 6: The unique 2-vertex type with 2 four-vertex flags (edge/non-edge),
with 2 × 2 integer Cholesky PSD Gram matrix Q24 = L24L⊤
24/D2
g.
3. Family (3, 5) at N = 7: The unique 3-vertex type with 19 K(4)−
5
-free 5-flags (modulo
swapping the 2 unlabelled vertices), symmetrized over S3 on the 3-vertex root: Q35 =
1
6
P
π∈S3 P ⊤
π Q35Pπ, where Q35 = L35L⊤
35/D2
g.
4


4. Family (5, 6) at N = 7: All four K(4)−
5
-free 5-vertex types τ ∈{0, 1, 2, 3} (classified by edge
count e5(τ) ∈{0, 1, 2, 3}, with stabilizer orders |Gτ| = [120, 24, 12, 12]). Restricting flags to
the dense 6-vertex family Sflag = {H ∈H6 : e(H) ≥Eflag} with Eflag = 7 (|Sflag| = 18 orbits
out of 62) yields exact flag dimensions
|W0| = 30,
|W1| = 73,
|W2| = 138,
|W3| = 209.
For each type τ, we store a raw integer Cholesky factor L(τ)
5
and form the exact Gτ-invariant
PSD matrix Q(τ)
5
=
1
|Gτ|
P
g∈Gτ P ⊤
g (L(τ)
5 (L(τ)
5 )⊤/D2
g)Pg. Crucially, 21|Gτ| divides 5040 for
every τ ∈{0, 1, 2, 3} (21 · 120 = 2520, 21 · 24 = 504, 21 · 12 = 252), so the entire N = 7
functional Ψ(G7) shares the exact integer common denominator 5040 D2
g!
For any K(4)−
5
-free n-vertex 4-graph G (n ≥7), define the 6-vertex density functional
B6(H) := e(H)
15
+
1
720
X
π∈S6

Q(t(π))
45
(fa(π), fb(π)) + Q24(ea(π), eb(π))

,
and the 7-vertex total functional
Ψ(G7) := 1
7
X
v∈V (G7)
B6(G7 −v) +
1
105
X
(R;A,B)
Q35(fA, fB) + 1
21
X
{u,v}
Q(τ(G7−{u,v}))
5
(wu, wv), (3)
where the middle sum ranges over the
7
3
 · 3 = 105 partitions of V (G7) into a 3-root R and two
unordered disjoint pairs {A, B}, and the third sum ranges over the
7
2
 = 21 unordered vertex
pairs {u, v} (setting Q(τ)
5 (wu, wv) = 0 whenever either induced 6-graph G7 −u or G7 −v lies
outside Sflag).
For any K(4)−
5
-free n-vertex 4-graph G = (V, E) with n ≥7, define the four finite-n normalized
disjoint-pair quadratic sums explicitly as follows:
Sdisj
45 (G) :=
1
(n)6
X
r=(r1,r2,r3,r4)∈V (4)
u,v∈V \{r1,r2,r3,r4}, u̸=v
Q(t(r))
45
fr(u), fr(v)
,
Sdisj
24 (G) :=
1
n
2
n−2
2
n−4
2

X
R∈(V
2)
X
A,B∈(V \R
2 )
A∩B=∅
Q24
1R∪A∈E, 1R∪B∈E
,
Sdisj
35 (G) :=
1
n
3
n−3
2
n−5
2

X
R∈(V
3)
X
A,B∈(V \R
2 )
A∩B=∅
Q35
fR(A), fR(B)
,
Sdisj
56 (G) :=
1
n
5
(n −5)(n −6)
X
R∈(V
5)
X
u,v∈V \R
u̸=v
Q(τ(R))
5
wR(u), wR(v)
,
where (n)6 = n(n−1)(n−2)(n−3)(n−4)(n−5), V (4) is the set of ordered 4-tuples of distinct vertices,
t(r) = 1{r1,r2,r3,r4}∈E, fr(u) is the 4-bit flag encoding the 4-subsets of {r1, r2, r3, r4}∪{u} containing
u, fR(A) is the 5-vertex (3, 5)-flag on R ∪A (evaluated modulo the S3-invariant average Q35),
and wR(u) is the 10-bit link of u on the canonicalized 5-root R (with Q(τ(R))
5
(wR(u), wR(v)) := 0
whenever G[R ∪{u}] or G[R ∪{v}] lies outside Sflag).
Proposition 3.1 (Exact Finite-n Averaging Identity and Overlapping-Pair Error). For every
K(4)−
5
-free 4-graph G on n ≥7 vertices,
|E(G)|
n
4

+ Sdisj
45 (G) + Sdisj
24 (G) + Sdisj
35 (G) + Sdisj
56 (G) =
1
n
7

X
W∈(V (G)
7 )
Ψ(G[W]).
(4)
5


Moreover, if every diagonal entry of Q(t)
45 , Q24, Q35, Q(τ)
5
is bounded above by K45, K24, K35, K56
respectively, then:
Sdisj
45 (G) ≥−K45
n −5,
Sdisj
24 (G) ≥−2(2n −7) K24
(n −4)(n −5),
Sdisj
35 (G) ≥−2(2n −9) K35
(n −5)(n −6),
Sdisj
56 (G) ≥−K56
n −6.
Proof. Step 1 (Averaging identity (4)). Each 6-subset H ∈
V
6
 lies in exactly n −6 seven-subsets
W ∈
V
7
, so
1
(n
7)
P
W
1
7
P
v∈W B6(G[W] −v) =
1
(n
6)
P
H∈(V
6) B6(G[H]). Inside B6(G[H]), every
4-edge appears in
n−4
2
 six-subsets, giving
1
(n
6)
P
H
e(H)
15
= |E(G)|/
n
4
. Each ordered 6-tuple
(r1, r2, r3, r4, u, v) determines a unique 6-subset H (with 6! = 720 orderings per H), so the Q45
contribution equals Sdisj
45 (G); likewise, each (R; A, B) with |R| = 2 and disjoint A, B ∈
V \R
2

determines a unique 6-subset H = R ∪A ∪B with 2! 2! 2! = 8 ordered tuples per (R; A, B) and
6
2
4
2
 = 90 ordered (R; A, B) per H (90 · 8 = 720), so the Q24 contribution equals Sdisj
24 (G). For
the 7-vertex terms in (3), every disjoint triple (R; {A, B}) with |R| = 3, |A| = |B| = 2 spans a
unique 7-subset W = R ∪A ∪B, and each W contains
7
3
 · 3 = 105 such unordered pairs (i.e. 210
ordered pairs (R; A, B), matching
n
3
n−3
2
n−5
2
 = 210
n
7
), so the middle sum in (3) averages to
Sdisj
35 (G). Finally, every (R; {u, v}) with |R| = 5 and u ̸= v /∈R spans a unique 7-subset W, with
7
2
 = 21 unordered pairs (42 ordered pairs, matching
n
5
(n −5)(n −6) = 42
n
7
), so the last sum
in (3) averages to Sdisj
56 (G).
Step 2 (Overlapping-pair lower bounds). For each fixed root in any of the four families, adding
back the non-disjoint (overlapping) pairs yields a complete quadratic form P
x,y Q(f(x), f(y)) =
P
k(P
x Lf(x),k)2 ≥0 because Q = LL⊤/D2
g is PSD (integer-algebraic core in gram_quad_nonneg).
By Cauchy–Schwarz, every entry satisfies Qij ≤1
2(Qii + Qjj) ≤K (gram_entry_le_max_diag).
Hence for each root, the disjoint sum is bounded below by −(number of overlapping pairs) · K, so
after dividing by the number of disjoint pairs per root:
• For (4, 5) (m = n −4 vertices outside r): m diagonal pairs (u = v) out of m(m −1) disjoint
pairs gives ratio m/(m(m −1)) = 1/(n −5).
• For (5, 6) (m = n −5 vertices outside R): m diagonal pairs out of m(m −1) disjoint pairs
gives ratio 1/(n −6).
• For (2, 4) (m = n −2) and (3, 5) (m = n −3): among all
m
2
2 ordered pairs (A, B) of
2-subsets of an m-set,
m
2
m−2
2
 are disjoint and
m
2
m
2
 −
m−2
2
 overlap (|A ∩B| ≥1).
Thus the exact ratio of overlapping to disjoint pairs is
m
2
 −
m−2
2

m−2
2

= m(m −1) −(m −2)(m −3)
(m −2)(m −3)
=
2(2m −3)
(m −2)(m −3)
(identity verified in pair_overlap_count_identity), giving
2(2n−7)
(n−4)(n−5) for m = n −2 and
2(2n−9)
(n−5)(n−6) for m = n −3.
In addition, identity (4) is directly audited in exact Fraction arithmetic (LHS = RHS with
zero discrepancy) on 5 concrete maximal K(4)−
5
-free 8-graphs in verify_cross_and_invariance.
py.
4
Total-Edge Split, Pairwise Envelopes, and Exact Zero-Float
Certification
To certify Ψ(G7) ≤U over every K(4)−
5
-free 7-graph G7 without enumerating sparse 7-graphs, we
fix the split threshold (Ecut, Eflag) = (10, 7):
6


Case 1 (E(G7) ≥10): Complete Aut(H0)-Rooted Canonical Enumeration.
Every K(4)−
5
-
free 7-graph G7 with E(G7) ≥10 has at least one induced 6-subgraph H0 = G7 −v∗attaining the
maximum rank (e(H0), id(H0)) among its 7 induced 6-subgraphs, and double counting 3E(G7) =
P6
v=0 e(G7 −v) forces 7e(H0) ≥3Ecut = 30, hence e(H0) ≥5.
Fixing H0 to its canonical
representative on [6] and enumerating all valid 20-bit link masks at vertex 6 (pruned online by
the (1, 2)-transversal forbidden bitmasks of Lemma 2.1, modulo Aut(H0), and keeping extensions
whose maximum induced 6-subgraph rank equals rank(H0)) generates a complete covering family
of exactly
367,795
Aut(H0)-rooted canonical Case-1 representatives
(distinct from full S7-isomorphism classes; as an independent cross-check, our second verifier
computes exact full S7-isomorphism class counts for the top layers E ≥19, obtaining {19 : 57, 20 :
2, 21 : 1} and confirming Ψ(G7) ≤U on every class). Every Case-1 representative is evaluated
in pure integer arithmetic at common denominator 5040 D2
g with Dg = 105, achieving exact
maximum
max
Case 1 Ψ(G7) =
655,961,366,399
1,400,000,000,000 ≈0.4685438331 < U = 2,928,399
6,250,000.
Case 2 (E(G7) ≤9): Pairwise Envelopes + (1, 2)-Transversal Degree Slices.
We certify
exact nonnegative integer vectors v5 ∈Z4
≥0 and uF ∈Z18
≥0 (scaled by Du = 108) satisfying the
exact pairwise inequalities
2 Q35(i, j) ≤v5(e(fi)) + v5(e(fj))
Du
(∀0 ≤i ≤j < 19),
2 Q(τ)
5 (i, j) ≤uF (c(wi)) + uF (c(wj))
Du
(∀τ ∈{0, 1, 2, 3}, ∀0 ≤i ≤j < |Wτ|).
Summing over all 105 (3, 5)-partitions absorbs the entire Q35 term into 6-vertex subgraphs
with weight
10
2·105 =
1
21 =
1
7 · 1
6 · 2 (specifically, each 5-subset appears in 2 of the 7 six-
subgraphs and in 10 of the 105 partitions, contributing 1
6v5(e(F5)) per 6-subgraph, formalized in
q35_absorption_weight_identity). Defining Bc2
6 (H) := B6(H) + 1
6
P
F5⊂H v5(e(F5))/Du, and
letting kF ∈{0, . . . , 7} count how many of the 7 induced 6-subgraphs of G7 lie in Sflag, each
6-subgraph in Sflag pairs with kF −1 other Sflag-subgraphs out of
7
2
 = 21 pairs, contributing
kF −1
42 uF (H)/Du = 1
7 · kF −1
6
uF (H)/Du (q56_case2_weight_identity).
Crucially, by Lemma 2.1, any 6-subgraph H occurring in a K(4)−
5
-free 7-graph of total
edge count E MUST satisfy e(H) ≤E ≤Emax(H) = e(H) + 20 −τ −
3 (H), and the sorted
7-tuple (e0 ≤· · · ≤e6) of induced 6-subgraph edge counts MUST satisfy P6
i=0 ei = 3E and
e6 −e0 ≤
5
3
 = 10 (sub6_spread_le_ten). Across E ∈{0, . . . , 9}, there are exactly 1,015 feasible
7-tuples, and exact rational slice maximization verifies
max
Case 2 Ψ(G7) ≤327,980,596,259
700,000,000,000 ≈0.4685437089 < U = 2,928,399
6,250,000.
Discovery Strategy (Real Wedderburn Reduction).
To compute the floating-point SDP
prior to integer Cholesky rounding, we block-diagonalized each Gτ-invariant PSD matrix Q(τ)
5
over R via numerical real Wedderburn decomposition of the stabilizer action on Wτ (reducing the
largest SDP variable dimension from 209 down to 36 across 3,049 scalar upper-triangular entries)
and solved a lazy active-set cutting-plane loop with Clarabel [1] in 5 iterations (609 s). Crucially,
the Wedderburn basis and Clarabel solver lie strictly outside the verification trust boundary: the
final certificate stores only explicit integer lower-triangular Cholesky factors L at Dg = 105, and
the verifiers reconstruct Q = LL⊤and exact stabilizer averages directly from integers.
7


Table 1: Progression of N = 6 and N = 7 Total-Edge + (1, 2)-transversal bounds on π(K(4)−
5
) =
π(H4
4). Rows (15, 8) through (11, 7) and the N = 6 diagnostic are uncertified exploratory floating-
point SDP runs; the final row (10, 7) is our exact zero-float certified theorem.
Configuration
Case-1 Reps
Case-2 Tuples
Upper Bound
Gain vs. 1/2
Gap Closed
Sidorenko (1982) / N = 6 FA
—
—
0.50000000
0.00000000
0.00%
N = 7, (Ecut, Eflag) = (15, 8)
69,902
2,989
0.48468814
−0.01531186
21.44%
N = 7, (Ecut, Eflag) = (14, 8)
139,786
2,721
0.48066794
−0.01933206
27.06%
N = 7, (Ecut, Eflag) = (14, 7)
139,786
2,721
0.47753839
−0.02246161
31.45%
N = 7, (Ecut, Eflag) = (13, 7)
220,056
2,367
0.47471628
−0.02528372
35.40%
N = 7, (Ecut, Eflag) = (12, 7)
290,957
1,943
0.47263491
−0.02736509
38.31%
N = 7, (Ecut, Eflag) = (11, 7)
340,045
1,479
0.47068136
−0.02931864
41.05%
Certified (10, 7) (zero-float)
367,795
1,015
0.46854384
−0.03145616
44.04%
5
Finite-n Double Covering Design Bounds and Convergence
Ladder
Table 1 documents the monotone improvement as (Ecut, Eflag) tightens from N = 6 to (10, 7),
while Table 2 presents concrete new double covering design lower bounds C2(n, n −4, n −5)
strictly exceeding both iterated KNS/Schönheim from Markström’s C2(12, 8, 7) ≥242 and classical
Cauchy–Schwarz for every n ≥40.
To establish strict integer domination in Corollary 1.2(3) for every n ≥40—explicitly ac-
counting for the floor and ceiling operations beyond the range n ≤500 checked by the Python
cross-verifier—let N :=
n
4
, Cnew
2
(n) := N −⌊E(n)N⌋, and CCS
2 (n) := ⌈
n−4
2(n−3)N⌉.
1. Finite base (40 ≤n ≤49):
Direct exact integer verification (proved inside Lean 4
via ourC2_gt_csC2_40_to_49, knsC2_40_exact, and ourC2_gt_knsC2_40_to_69, and
independently checked in verify_cross_and_invariance.py) establishes Cnew
2
(n) >
max(CCS
2 (n), CKNS
2
(n)) for every 40 ≤n ≤49.
2. All-n tail against classical Cauchy–Schwarz (n ≥50): By monotonicity (env_lt_499_1000_
all_n), E(n) ≤E(50) < 499/1000 and N =
n
4
 ≥
50
4
 = 230,300 (comb4_ge_230300_all_n)
for all n ≥50. Hence ⌊E(n)N⌋≤⌊499
1000N⌋, while
n−4
2(n−3) < 1
2 forces CCS
2 (n) ≤⌊N/2⌋+ 1.
Since ⌊499
1000N⌋+ ⌊N/2⌋+ 1 < N for every N ≥230,300 (with integer margin > 228), we
obtain the strict integer inequality CCS
2 (n) < Cnew
2
(n) for every n ≥50 (formalized in
ourC2_gt_csC2_all_n_ge_40).
3. All-n tail against iterated KNS/Schönheim (n ≥50): Since CKNS
2
(m)/
m
4
 ≤CKNS
2
(m −
1)/
m−1
4
 + 1/
m
4
 and P∞
m=101 1/
m
4
 =
4
3(100
3 ) =
4
485,100, evaluating CKNS
2
(100) = 1,926,191
(chained via knsC2_40_exact, knsC2_70_exact, and knsC2_100_from_70) gives
CKNS
2
(n)
n
4

≤1,926,191
3,921,225 +
4
485,100 = 1,155,734
2,352,735 ≈0.49122999 <
4913
10000
for all n ≥100 (and directly for 40 ≤n ≤100 via checkKnsDom_sound, ourC2_gt_
knsC2_40_to_69, and ourC2_gt_knsC2_70_to_100). Whenever CKNS
2
(n) ≤⌊4913
10000N⌋and
n ≥50, combining ⌊E(n)N⌋≤⌊499
1000N⌋with N ≥230,300 yields ⌊499
1000N⌋+ ⌊4913
10000N⌋< N
(integer margin > 2,230), hence CKNS
2
(n) < Cnew
2
(n) for every n ≥40 (formalized in
ourC2_gt_kns_all_n_ge_50).
6
Independent Verification Architecture and Lean 4.31.0 Formal-
ization
All artifacts (including this LaTeX manuscript and its figure) are released under the MIT License at
https://github.com/lluiseriksson/turan-k5-4minus (tag v1.0.1), with automated Ubuntu
8


Table 2: Selected new double covering design lower bounds C2(n, n−4, n−5) ≥
n
4
−⌊E(n)
n
4
⌋ver-
sus the best prior bound max(iterated KNS from C2(12, 8, 7) ≥242, classical Cauchy–Schwarz).
n
n
4

E(n)
New C2(n, n −4, n −5) ≥
Best Prior (Source)
Improvement
40
91,390
0.507665
44,995
44,888 (KNS)
+107
45
148,995
0.502700
74,096
73,184 (KNS)
+912
50
230,300
0.498854
115,415
113,122 (KNS)
+2,293
60
487,635
0.493282
247,094
239,540 (CS)
+7,554
75
1,215,450
0.487935
622,390
599,285 (CS)
+23,105
100
3,921,225
0.482800
2,028,058
1,940,400 (CS)
+87,658
200
64,684,950
0.475467
33,929,400
32,178,300 (CS)
+1,751,100
500
2,573,031,125
0.471266
1,360,448,845
1,283,927,000 (CS)
+76,521,845
CI running both zero-float Python verifiers and the Lean 4.31.0 build.
1. Exact Zero-Float Certificate (certs/cert_turan_k5_4minus.json): 147,223 bytes,
zero floating-point literals anywhere in the JSON tree, with SHA-256 digest
f043f598bb1f4a3aa54bc395e0f9a791835c89204ad1524a54b1aa0546088ba1.
2. Primary Exhaustive Pure-Stdlib Verifier (verify/verify_zero_float.py): Enforces
its own AST audit (strict stdlib whitelist, zero float literals, zero float() calls, zero true-
division / operators). Independently enumerates all N6 = 62 orbits, solves every exact τ −
3 (H)
via pure-integer branch-and-bound, verifies all Gram matrices Q = LL⊤, all diagonal bounds
K45, K24, K35, K56, all pairwise envelopes, all 367,795 Aut(H0)-rooted Case-1 representatives,
all 1,015 Case-2 feasible 7-tuples, and all envelope-sharp thresholds in ≈133 s.
3. Independent
Cross-Check
Verifier (verify/verify_cross_and_invariance.py):
Written from scratch with zero imports from the primary verifier and its own AST zero-float
audit. It independently confirms Burnside orbit count N6 = 62, ex(6, K(4)−
5
) = 9, exact
|Wτ| = [30, 73, 138, 209], exact zero-float n = 8 finite identity LHS = RHS on 5 maximal
K(4)−
5
-free 8-graphs, 60/60 S7-relabelling invariance checks, full S7-isomorphism enumer-
ation for E ≥19 ({19 : 57, 20 : 2, 21 : 1}), 100/100 random Case-2 graphs, and strict
double-covering domination for n = 40..500 in ≈6.9 s.
4. Lean 4.31.0 Formalization (TuranK5FourMinus, 81 theorems, zero external depen-
dencies):
• Basic.lean (26 theorems): abstract integer/arithmetic consequences taking graph-
specific
combinatorial
hypotheses
as
explicit
parameters—specifically,
integer
PSD quadratic nonnegativity (gram_quad_nonneg), Cauchy–Schwarz entry bounds
(gram_entry_le_max_diag), overlapping-pair count identities (pair_overlap_count_
identity, family24_overlap_numerator, family35_overlap_numerator), classical
finite-n Cauchy–Schwarz (classical_cs_finite_n_bound), 3/7 blowup fixed point
(bipartite_22_blowup_fixed_point), arithmetic hitting-set degree cap (hitting_
set_minus_Emax_bound, universal_deg_le_14), Case-2 weight identities and slice-
combination master inequality (total_edge_case2_master), and double-covering du-
ality (double_covering_duality).
• Certificates.lean (55 theorems):
exact rational headline inequalities (3/7 <
U < 469/1000 < 47/100 < 1/2, > 44.03% gap closure), inductive all-n envelope
monotonicity (env_mono_step, env_lt_rational_all_n), all-n crossovers against
1/2 (n ≥49), 49/100 (n ≥69), 48/100 (n ≥124), 47/100 (n ≥930), clas-
sical Cauchy–Schwarz (n ≥34, env_lt_cs_all_n_ge_34), iterated KNS double-
covering tail (kns_c2_tail_lt_4913_10000, env_lt_kns_limit_all_n_ge_40), con-
crete double covering lower bounds at n ∈{40, 45, 50, 60, 100, 200, 500}, and com-
plete all-n strict integer floor/ceiling domination over both classical Cauchy–Schwarz
(ourC2_gt_csC2_all_n_ge_40) and iterated KNS (knsC2_40_exact, knsC2_70_exact,
9


knsC2_100_from_70, checkKnsDom_sound, ourC2_gt_knsC2_40_to_69, ourC2_gt_
knsC2_70_to_100, ourC2_gt_kns_all_n_ge_50).
All 81 theorems compile with zero warnings, zero sorry/admit/native_decide, and depend
strictly on Lean’s standard axioms [propext,Classical.choice,Quot.sound] (verified
by CheckAxioms.lean). Explicitly, Lean 4 formalizes the abstract arithmetic/algebraic
implications and all-n rational and floor/ceiling envelope deductions, whereas the hypergraph-
specific enumeration (N6 = 62, 367,795 Case-1 reps, 1,015 Case-2 tuples, exact τ −
3 (H)),
averaging identity, and integer Cholesky Gram evaluations are certified outside the Lean
kernel by the two independent AST-audited zero-float Python verifiers.
7
Open Problems for Future Work
We conclude with three concrete frontier problems emerging from this work:
Open Problem 7.1 (Pushing π(K(4)−
5
) Below 0.45 via Eflag = 6 and N = 8). Lowering
the (5, 6)-flag cutoff from Eflag = 7 (|Sflag| = 18, P
τ |Wτ| = 450) to Eflag = 6 (|Sflag| = 33,
|Wτ| = [165, 235, 295, 317]) or incorporating (6, 7)-flags at N = 8 could further compress the gap
toward 3/7 ≈0.42857. Is π(K(4)−
5
) = 3/7, or does an asymmetric/algebraic construction beat
3/7?
Open Problem 7.2 (Higher-Uniformity Broken Cliques π(Hr
r) = π(K(r)−
r+1 ) for r ≥5). Does
the generalized (1, 2)-transversal Total-Edge framework break Sidorenko’s (r −2)/r barrier for
r = 5 (π(H5
5) ≤3/5) and r = 6 (π(H6
6) ≤2/3), where the standing bounds have likewise stood
since 1982?
Open Problem 7.3 (Exact Values of C2(n, n −4, n −5) for 12 ≤n ≤39). Our certified envelope
closes the asymptotic gap for all n ≥40, leaving a clean finite window 12 ≤n ≤39 (starting
from Markström’s 242 ≤C2(12, 8, 7) ≤248) amenable to exact SAT/ILP symmetry breaking and
small-n double-covering searches.
References
[1] P. J. Goulart and Y. Chen, Clarabel: An interior-point solver for conic programs with quadratic
objectives, arXiv:2405.12762 (2024).
[2] L. Eriksson, A Certified N = 7 Flag-Algebra Upper Bound on the 4-Uniform Turán Density π(K(4)
5 ) ≤
0.70702648 < 1/
√
2, AIRR Record ARR-2026-2737072Z308YFV4P, https://airr.science/papers/
ARR-2026-2737072Z308YFV4P/ (2026).
[3] V. Falgas-Ravry and E. R. Vaughan, Applications of the semi-definite method to the Turán density
problem for 3-graphs, Combin. Probab. Comput. 22 (2013), 21–54.
[4] P. Frankl and Z. Füredi, An exact result for 3-graphs, Discrete Math. 50 (1984), 323–328.
[5] G. R. Giraud, Remarques sur deux problèmes extrémaux, Discrete Math. 84 (1990), 319–321.
[6] K. Gunderson and J. Semeraro, Tournaments, 4-uniform hypergraphs, and an exact extremal result, J.
Combin. Theory Ser. B 126 (2017), 114–136.
[7] G. Jeong, S. Park, S. Im, J. Lee, and H. Yang, A new upper bound for the Turán density of the
tetrahedron, arXiv:2609.27495 (2026).
[8] G. Katona, T. Nemetz, and M. Simonovits, On a problem of Turán in the theory of graphs, Mat.
Lapok 15 (1964), 228–238.
[9] P. Keevash, Hypergraph Turán problems, in Surveys in Combinatorics 2011, London Math. Soc. Lecture
Note Ser. 392, Cambridge Univ. Press (2011), 83–139.
10


[10] K. Markström, Extremal hypergraphs and bounds for the Turán density of the 4-uniform K5, Discrete
Math. 309 (2009), 5231–5234.
[11] K. Markström, Small Double Covering Designs Archive, Umeå University, http://abel.math.umu.
se/~klasm/Data/hypergraphs/coveringdesign-2.html.
[12] K. Markström and C. Thomassen, Partite Turán-densities for complete r-uniform hypergraphs on
r + 1 vertices, J. Comb. 12 (2021), 235–245.
[13] O. Pikhurko, J. Yang, and X. Zhu, Turán densities of hypergraph augmentations, arXiv:2610.11757v2
(Oct. 22, 2026).
[14] A. A. Razborov, Flag algebras, J. Symbolic Logic 72 (2007), 1239–1282.
[15] A. A. Razborov, On 3-hypergraphs with forbidden 4-vertex configurations, SIAM J. Discrete Math. 24
(2010), 946–963.
[16] J. Schönheim, On coverings, Pacific J. Math. 14 (1964), 1405–1411.
[17] A. F. Sidorenko, The method of quadratic forms in a combinatorial problem of Turán, Vestnik Moskov.
Univ. Ser. I Mat. Mekh. 76(1) (1982), 3–6.
[18] A. Sidorenko, What we know and what we do not know about Turán numbers, Graphs Combin. 11
(1995), 179–199.
[19] A. Sidorenko, Turán numbers of r-graphs on r + 1 vertices, J. Combin. Theory Ser. B 169 (2024),
150–160 (arXiv:2205.02006v4).
11
