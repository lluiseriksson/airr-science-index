# Breaking Sidorenko's 1982 Barrier Across an Infinite Two-Parameter Cone: A Closed-Form Parity-Obstruction Upper Bound for pi(H_k^r)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6MPJ184EQF95YV6W/](https://airr.science/papers/ARR-2026-6MPJ184EQF95YV6W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6MPJ184EQF95YV6W/ARR-2026-6MPJ184EQF95YV6W-v1.pdf](https://airr.science/papers/ARR-2026-6MPJ184EQF95YV6W/ARR-2026-6MPJ184EQF95YV6W-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6MPJ184EQF95YV6W` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypergraph Turán density, H_k^r, Sidorenko barrier, Johnson scheme, flag algebras, Handshaking lemma, covering designs, Brown-Erdős-Sós, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.05/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266mpj184eqf95yv6w.v1](https://n2t.net/ark:/77985/a1arr20266mpj184eqf95yv6w.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking Sidorenko's 1982 Barrier Across an Infinite Two-Parameter Cone: A Closed-Form Parity-Obstruction Upper Bound for pi(H_k^r). AIRR.SCIENCE, ARR-2026-6MPJ184EQF95YV6W (v1). https://airr.science/papers/ARR-2026-6MPJ184EQF95YV6W/

```bibtex
@article{arr_2026_6mpj184eqf95yv6w,
  author  = {Lluis Eriksson},
  title   = {{Breaking Sidorenko's 1982 Barrier Across an Infinite Two-Parameter Cone: A Closed-Form Parity-Obstruction Upper Bound for pi(H_k^r)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6MPJ184EQF95YV6W (v1)},
  url     = {https://airr.science/papers/ARR-2026-6MPJ184EQF95YV6W/},
}
```

## Abstract

We prove a universal closed-form upper bound on the Turan density pi(H_k^r) of the r-uniform hypergraph H_k^r consisting of k edges on r+1 vertices across the entire infinite two-parameter cone of odd uniformities r >= 3 and even k with (r+5)/2 <= k <= r+1: for every N >= r+2, ex(N, H_k^r)/C(N, r) <= ((N-r)/(N-r-1)) * B(r, k) with B(r, k) = (k-2)/r - (2k - r - 3)/(k r (r+2)). Inside the strict sub-clique cone k <= r-1, this breaks Sidorenko's 44-year (1982) barrier (k-2)/r across infinitely many uniformities and edge counts (including H_{r-1}^r for every odd r >= 7), unconditionally improves Markstrom-Thomassen (2021, Cor. 3.9) for every N >= r+2 (r >= 5), and implies an exact parity dichotomy at N = r+2 via an explicit 3-graph dual obstruction {G_0, G_s, G_reg}. The universal algebraic, local complement-graph, diagonal convexity, finite-N SOS reduction, and all 10 Table 1 landmark bounds are formally proved in zero-dependency Lean 4.31.0 (85 zero-sorry theorems, standard axioms only), accompanied by two independent AST-audited zero-float Python verifiers (v1.0.3, commit 9e5ec2ca57d528de0a7976a038a80175bb47f0a3).

## Full Text

Breaking Sidorenko’s 1982 Barrier Across an Infinite
Two-Parameter Cone:
A Closed-Form Parity-Obstruction Upper Bound for
π(Hr
k)
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 2026
Abstract
For integers r ≥3 and 3 ≤k ≤r + 1, let Hr
k denote the unique r-uniform hypergraph on
r + 1 vertices with k edges. Since Sidorenko (1982), the general upper bound on its Tur´an
density has stood at π(Hr
k) ≤(k −2)/r, still cited as the standing general benchmark in
Markstr¨om–Thomassen (2021), Sidorenko (2024), Yang–Zhu (2026), and Pikhurko–Yang–Zhu
(2026). We break this 44-year barrier across an infinite two-parameter cone of uniformities and
edge counts via a completely elementary, closed-form Johnson-scheme flag-algebra identity
driven by the Handshaking Lemma on (r + 2)-vertex complement graphs. Specifically, for
every odd integer r ≥3, every even integer k satisfying (r + 5)/2 ≤k ≤r + 1, and every
integer N ≥r + 2, we prove
ex(N, Hr
k)
N
r

≤
N −r
N −r −1 · B(r, k),
B(r, k) := k −2
r
−2k −r −3
kr(r + 2) .
Sending N →∞yields π(Hr
k) ≤k−2
r
−2k−r−3
kr(r+2) < k−2
r
throughout the entire strict sub-
clique cone (r + 5)/2 ≤k ≤r −1.
In particular, for Hr
r−1 = K(r)
r+1 −2e we obtain
π(Hr
r−1) ≤
r−3
r
−
r−5
r(r+2)(r−1) for every odd r ≥7 (including π(H7
6) ≤107/189 < 4/7,
π(H9
8) ≤131/198 < 2/3, and π(H11
10) ≤47/65 < 8/11); combined with our companion
certified N = 7 bound π(H5
4) ≤0.38976884 < 2/5, Sidorenko’s barrier for Hr
r−1 is now
strictly broken for every odd r ≥5 without exception. We also establish an exact parity
dichotomy explaining why the (r + 2)-vertex Handshaking obstruction arises if and only if r
is odd and k is even, prove exact tightness on three extremal complement-graph families,
prove unconditional finite-N domination over Markstr¨om–Thomassen (2021, Cor. 3.9) for
every N ≥r + 2 (r ≥5), and derive explicit new all-N lower bounds for (r + 2 −k)-fold
covering designs and upper bounds for Brown–Erd˝os–S´os numbers. The complete algebraic,
local complement-graph, diagonal-convexity, finite-N reduction, crossover, and Markstr¨om–
Thomassen domination core is formalized in zero-dependency Lean 4.31.0 (85 theorems, zero
sorry, standard axioms only), while the finite-N hypergraph averaging bridge, exhaustive
small-n checks, dual parity obstructions, and all landmark bounds are independently verified
by two AST-audited, zero-float pure-stdlib Python verifiers.
1
Introduction
For integers r ≥2 and 1 ≤k ≤r + 1, let Hr
k denote the r-uniform hypergraph (r-graph) on r + 1
vertices with k edges. Because every r-subset of an (r + 1)-element set omits a unique vertex, Hr
k
is unique up to isomorphism and coincides with K(r)
r+1 minus r + 1 −k edges. Its Tur´an number
1
AIRR.SCIENCE  ·  ARR-2026-6MPJ184EQF95YV6W v1  [Combinatorics]  4 Dec 2026


ex(N, Hr
k) is the maximum number of edges in an Hr
k-free r-graph on N vertices, which is directly
equivalent both to the Brown–Erd˝os–S´os function f(r)(N, r + 1, k) = ex(N, Hr
k) + 1 [1] and, via
complementation, to the (r + 2 −k)-fold covering design number Cr+2−k(N, N −r, N −r −1) =
N
r

−ex(N, Hr
k). Its Tur´an density is π(Hr
k) = limN→∞ex(N, Hr
k)/
N
r

.
For k ≥3, Sidorenko [10] (see also de Caen [3], Sidorenko [11], and Markstr¨om–Thomassen [7])
established the classical general upper bound
π(Hr
k) ≤k −2
r
.
(1)
For the complete hypergraph k = r + 1 (K(r)
r+1), the bound (r −1)/r has been strictly improved
for every r ≥3 by Giraud (unpublished), Chung and Lu [2] (who proved π(K(r)
r+1) ≤1 −
5r+12−
√
9r2+24r
2r(r+3)
= r−1
r
−1+o(1)
r2
for all odd r ≥3), Lu and Zhao [6] (for all even r ≥4), and
flag-algebra computations for small r (e.g., Razborov [9] and [5]).
In sharp contrast, for proper sub-cliques 3 ≤k ≤r −1, (1) has remained the standing general
upper bound for 44 years. Recent landmark work has dramatically tightened the lower bounds:
Sidorenko [12] introduced the circular construction; Yang and Zhu [13] (Theorem 1.4) proved
that for every 3 ≤k ≤r + 1 and s = min{k −2, r −k + 2},
0 ≤k −2
r
−π(Hr
k) ≤128
r
r
s log er
s + log er
s

,
(2)
explicitly noting that for k ≥4 the general upper bound remains π(Hr
k) ≤(k −2)/r; and
Pikhurko, Yang, and Zhu [8] determined π(Hr
k) up to a constant factor while likewise taking
(1) as the general upper benchmark. Meanwhile, Markstr¨om and Thomassen [7] (Corollary 3.9)
gave the explicit finite-N estimate ex(N, Hr
k) ≤k−2
r
Nr
r! for all k ≤r.
1.1
Main Results
In this paper we present a short, completely self-contained algebraic proof that breaks Sidorenko’s
barrier (1) across an infinite two-parameter cone of pairs (r, k).
Definition 1 (Strict-improvement cone). We say that (r, k) ∈N2 lies in the parity cone C if
r ≥3 is odd, k is even, and (r + 5)/2 ≤k ≤r + 1 (equivalently, 2k −r −3 ≥2 and k ≤r + 1).
Its strict sub-clique cone is C−:= {(r, k) ∈C : k ≤r −1}.
For (r, k) ∈C, define the integer polynomial and rational bound
M(r, k) := (r+2)k2−2(r+3)k+(r+3),
B(r, k) :=
M(r, k)
kr(r + 2) = k −2
r
−2k −r −3
kr(r + 2) . (3)
Theorem 2 (Universal Parity-Barrier Theorem). For every (r, k) ∈C and every integer N ≥
r + 2,
ex(N, Hr
k)
N
r

≤
N −r
N −r −1 · B(r, k) =
N −r
N −r −1
k −2
r
−2k −r −3
kr(r + 2)

.
(4)
Consequently, letting N →∞,
π(Hr
k) ≤k −2
r
−2k −r −3
kr(r + 2)
< k −2
r
.
(5)
Remark 3 (Calibration on k = r + 1 versus k ≤r −1). Theorem 2 holds uniformly on all of C,
including k = r + 1, where it gives an elementary one-page proof of π(K(r)
r+1) ≤r−1
r
−
r−1
r(r+1)(r+2).
For the complete hypergraph k = r + 1, Chung and Lu’s bound [2] (Theorem 2) is strictly tighter
for every odd r ≥3 (e.g., 0.769677 vs. 82/105 ≈0.780952 at r = 5). By contrast, throughout
the entire infinite strict sub-clique cone C−(k ≤r −1), Theorem 2 is to our knowledge the first
closed-form improvement over Sidorenko’s 1982 barrier (1).
2


Corollary 4 (Infinite families and complete odd-r resolution for Hr
r−1). 1. For every odd r ≥
7, taking k = r −1 (Hr
r−1 = K(r)
r+1 −2e) yields
π(Hr
r−1) ≤r −3
r
−
r −5
r(r + 2)(r −1).
In particular, π(H7
6) ≤107
189 < 4
7, π(H9
8) ≤131
198 < 2
3, π(H11
10) ≤47
65 <
8
11, π(H13
12) ≤448
585 < 10
13,
and π(H15
14) ≤1423
1785 < 4
5. Combined with our companion certified N = 7 flag-algebra bound
π(H5
4) ≤0.38976884 < 2/5 [4], Sidorenko’s barrier π(Hr
r−1) ≤(r −3)/r is now strictly broken
for every odd r ≥5.
2. For every fixed even edge-deficiency m = r + 1 −k ≥2 and every odd r ≥2m + 3,
π(K(r)
r+1 −me) ≤r −1 −m
r
−
r −2m −1
r(r + 2)(r + 1 −m).
3. Complementing Yang and Zhu’s upper-deficit bound (2), for every (r, k) ∈C−the deficit below
Sidorenko’s benchmark satisfies the explicit positive lower bound
k −2
r
−π(Hr
k) ≥2k −r −3
kr(r + 2)
= Ω(r−2)
(for k/r bounded strictly above 1/2).
Theorem 5 (Finite-N Crossovers, Markstr¨om–Thomassen Domination, and Covering Designs).
Let (r, k) ∈C.
1. Exact Sidorenko crossover: For every integer N > r + 1 + M(r,k)
2k−r−3,
ex(N, Hr
k)
N
r

< k −2
r
.
2. Unconditional all-N domination over Markstr¨om–Thomassen [7]: For every (r, k) ∈
C with r ≥5 and every integer N ≥r + 2,
N −r
N −r −1 · B(r, k) ·
N
r

< k −2
r
· Nr
r! .
3. Multi-fold covering designs and Brown–Erd˝os–S´os numbers: For every N ≥r + 2,
Cr+2−k(N, N −r, N −r −1) ≥

1 −
N −r
N −r −1 B(r, k)
 N
r

,
f(r)(N, r + 1, k) ≤

N −r
N −r −1 B(r, k)
N
r

+ 1.
Theorem 6 (Exact Tightness and Parity Dichotomy). Let (r, k) ∈C. At the local level N = r+2,
our sum-of-squares certificate achieves exact equality d(H[W])+Ψloc(GW )/
r+2
2

= B(r, k) on all
three extremal complement-graph families: (i) the empty graph (2E = 0), (ii) every (k−1)-regular
graph on r + 1 vertices plus one isolated vertex (2E = (r + 1)(k −1)), and (iii) every near-regular
graph on r+2 vertices with degree sequence ((k−1)r+1, k−2) (2E = (r+2)(k−1)−1). Conversely,
for any 3 ≤k ≤r + 1 with (r + 2)(k −1) even (i.e., r even or k odd), a (k −1)-regular simple
graph Greg on r +2 vertices exists (on which our functional evaluates to L((r +2)D, (r +2)D2) =
+r(r + 2)(k −1)2 > 0); moreover, no equal-weight (m = 0, m = 1) PSD certificate of the
form Ψloc(GW )/
r+2
2

= Q00 + Q01f1(GW ) + Q11f2(GW ) + γm1(GW ) (Q ∈R2×2
⪰0 , γ ≥0, where
f1 = 2rE/
r+2
2

, f2 = (2E2 + E −3
2S2)/
r+2
2

, and m1(GW ) =
1
(r+2
2 )
P
{u,v}(cGW (u, v) −ab/r))
at N = r + 2 can yield a bound strictly below (k −2)/r.
3


2.5
5.0
7.5
10.0
12.5
15.0
17.5
20.0
Uniformity r
2.5
5.0
7.5
10.0
12.5
15.0
17.5
20.0
Edge count k in Hr
k
(a) Strict-improvement cone (r odd, k even, r + 3
2
< k ≤r −1)
Even (r + 2)(k −1) (regular obstruction)
Strict improvement cone (k ≤r −1)
Threshold k = (r + 3)/2
Hr
r −1 (k = r −1)
10
15
20
25
30
Odd uniformity r
0
1
2
3
4
5
Deficit below Sidorenko (k −2)/r (×103)
H7
6: 1
189 ≈5.29 × 10−3
H9
8: 1
198 ≈5.05 × 10−3
(b) Exact closed-form deficit Δ(r, k) = 2k −r −3
kr(r + 2)
Hr
r −1: 
r −5
r(r + 2)(r −1) (r ≥7)
Hr
r −3: 
r −9
r(r + 2)(r −3) (r ≥11)
Hr
r −5: 
r −13
r(r + 2)(r −5) (r ≥15)
1
2
3
4
5
Gain Δ(r, k) × 103
Figure 1: (a) The strict-improvement sub-clique cone C−(odd r, even k, (r + 3)/2 < k ≤r −1)
contrasted with even-(r + 2)(k −1) pairs admitting (k −1)-regular complement obstructions at
N = r + 2. (b) Exact closed-form deficit ∆(r, k) = (2k −r −3)/(kr(r + 2)) below Sidorenko’s
barrier (k −2)/r along the first three infinite sub-clique families Hr
r−1, Hr
r−3, and Hr
r−5.
Table 1: Selected landmark bounds from Theorems 2 and 5 inside the strict sub-clique cone
C−, grouped by edge-deficiency m = r + 1 −k (corresponding to (m + 1)-fold covering designs
Cm+1(N, N −r, N −r −1)), compared against Sidorenko’s (1982) upper bound (k −2)/r. All
values beat Markstr¨om–Thomassen [7] Cor. 3.9 for every N ≥r + 2.
Hr
k
m
Sidorenko k−2
r
B(r, k) (exact)
B(r, k) (dec.)
Gain ∆(r, k)
Crossover
H7
6
2
4/7 ≈0.571429
107/189
0.566138
1/189 ≈0.005291
N ≥116
H9
8
2
2/3 ≈0.666667
131/198
0.661616
1/198 ≈0.005051
N ≥142
H11
10
2
8/11 ≈0.727273
47/65
0.723077
3/715 ≈0.004196
N ≥185
H13
12
2
10/13 ≈0.769231
448/585
0.765812
2/585 ≈0.003419
N ≥239
H15
14
2
4/5 = 0.800000
1423/1785
0.797199
1/357 ≈0.002801
N ≥301
H17
16
2
14/17 ≈0.823529
1061/1292
0.821207
3/1292 ≈0.002322
N ≥372
H11
8
4
6/11 ≈0.545455
311/572
0.543706
1/572 ≈0.001748
N ≥324
H13
10
4
8/13 ≈0.615385
46/75
0.613333
2/975 ≈0.002051
N ≥314
H15
12
4
2/3 ≈0.666667
113/170
0.664706
1/510 ≈0.001961
N ≥356
H15
10
6
8/15 ≈0.533333
679/1275
0.532549
1/1275 ≈0.000784
N ≥696
2
Graph-Complement Duality and the Johnson-Scheme Sum of
Squares
Let H = (V, E(H)) be an Hr
k-free r-graph on N ≥r + 2 vertices.
2.1
Complement-Graph Bijection at N = r + 2
Fix any (r + 2)-subset W ⊆V . Associate to the induced r-graph H[W] a simple 2-graph
GW = (W, E(GW )) by declaring an unordered pair {u, v} ⊂W to be an edge of GW if and only
if its complement W \ {u, v} is an edge of H:
uv ∈E(GW ) ⇐⇒W \ {u, v} ∈E(H).
For every vertex v ∈W, the r-edges of H contained in the (r + 1)-subset W \ {v} are precisely
the sets W \ {v, w} with vw ∈E(GW ); hence the number of r-edges of H inside W \ {v} equals
4


degGW (v). Therefore:
H[W] is Hr
k-free ⇐⇒∆(GW ) ≤k −1,
and
d(H[W]) = |E(H[W])|
r+2
r

= |E(GW )|
r+2
2

. (6)
Now fix an r-subset R ⊂W with complement {u, v} = W \ R, and let tR := 1[R ∈E(H)] =
1[uv ∈E(GW )]. For any x ∈V \ R, define its (r, r + 1)-flag over R to be the subset
FR(x) :=

w ∈R : (R \ {w}) ∪{x} ∈E(H)
	
⊆R,
aR(x) := |FR(x)|.
Since R ∪{x} has size r + 1 and H is Hr
k-free, we have aR(x) + tR ≤k −1, and hence
0 ≤aR(x) ≤k −1 for every R ∈
V
r

and x ∈V \ R. Inside W = R ∪{u, v}, observing that
W \ ((R \ {w}) ∪{u}) = {v, w} yields the exact dictionary:
FR(u) = NGW (v) ∩R,
FR(v) = NGW (u) ∩R,
aR(u) = dv −tR,
aR(v) = du −tR,
|FR(u) ∩FR(v)| = cGW (u, v),
(7)
where du = degGW (u) and cGW (u, v) = |NGW (u) ∩NGW (v)|.
2.2
Exact Global Sum-of-Squares Identity
Let (r, k) ∈C, let B = B(r, k) = M(r, k)/(kr(r + 2)) > 0, and set
γ := k(r + 2) −r
M(r, k)
> 0.
Define the global nonnegative sum of squares over all r-roots R ∈
V
r

by combining the m = 0
(trivial) and m = 1 (standard (r −1)-dimensional) Johnson-scheme harmonics of Sr, using
identical weights on tR = 0 and tR = 1:
Σsq :=
X
R∈(V
r)
1
B

X
u∈V \R

B −aR(u)
r


2
+ γ
X
R∈(V
r)
X
w∈R

X
u∈V \R

1[w ∈FR(u)] −aR(u)
r


2
≥0. (8)
Expanding the squares splits Σsq = Σdiag +Σoffdiag into diagonal (u = v) and off-diagonal (u ̸= v)
parts:
Σdiag =
X
R∈(V
r)
X
u∈V \R
δ
aR(u)

,
δ(a) := (B −a/r)2
B
+ γ

a −a2
r

,
(9)
Σoffdiag = 2
X
W∈( V
r+2)
Ψloc(GW ),
(10)
where, by (7) and the identity P
w∈R(1[w ∈A] −|A|/r)(1[w ∈B] −|B|/r) = |A ∩B| −|A||B|/r,
with a = dv −tuv and b = du −tuv,
Ψloc(GW ) =
X
{u,v}⊂W

B −a + b
r
+ ab
r2B + γ

cGW (u, v) −ab
r

.
(11)
5


Lemma 7 (Exact Cancellation of Triangles and Edge-Degree Products). For every simple graph
G on n = r + 2 vertices with 2E = P
u du and S2 = P
u d2
u,
X
{u,v}⊂V (G)
(a + b) = r · (2E),
X
{u,v}⊂V (G)
ab = (2E)2 + 2E −3S2
2
,
X
{u,v}⊂V (G)
cG(u, v) = S2 −2E
2
.
Consequently, both the triangle count T(G) and the edge-product sum P
uv∈E(G) dudv cancel
identically from Ψloc(G), leaving a purely algebraic function of (2E, S2):
2rM(r, k)

E + Ψloc(G) −B
r + 2
2

= −rM · (2E) + k(r + 2)
(2E)2 + 2E −3S2

+
k(r + 2) −r
(r + 3)S2 −(r + 1)(2E) −(2E)2
. (12)
Proof. Because each vertex u belongs to r+1 pairs {u, v} and tuv = 1 on du of them, P
{u,v}(du−
tuv + dv −tuv) = P
u
(r + 1)du −du

= r(2E). For the pair-product sum, expanding P
u̸=v(du −
tuv)(dv −tuv) gives P
u̸=v dudv −P
u̸=v tuv(du + dv) + P
u̸=v t2
uv =
(2E)2 −S2

−2S2 + 2E =
(2E)2+2E−3S2; dividing by 2 gives the unordered sum. For the common-neighbor sum, swapping
the order of summation gives P
u̸=v cG(u, v) = P
w
P
u̸=v 1[uw, vw ∈E(G)] = P
w dw(dw −1) =
S2−2E; dividing by 2 yields (S2−2E)/2. Substituting these three identities into (11), noting that
the constant term B
r+2
2

cancels identically and that 1/(r2B) = k(r + 2)/(rM), yields (12).
3
Proof of the Main Theorems
3.1
Proof of Theorem 2
Let L(2E, S2) denote the right-hand side of (12). We first verify positivity of M(r, k) and B(r, k)
on C. Writing t = 2k −r −5 ≥0 gives the exact identity
4M(r, k) = (r + 2)t2 + (2r2 + 10r + 8)t + (r3 + 8r2 + 17r + 2) > 0,
and (k −2)kr(r + 2) −rM(r, k) = r(2k −r −3) > 0, confirming 0 < B(r, k) < (k −2)/r < 1
and γ > 0.
Step 1: Exact Local Master Inequality (L(2E, S2) ≤0).
Collecting the coefficient of S2
in (12) gives
∂L
∂S2
= −3k(r + 2) + (r + 3)
k(r + 2) −r

= r
k(r + 2) −r −3

> 0,
so L(2E, S2) is strictly increasing in S2. Now let G be any simple graph on r + 2 vertices with
∆(G) ≤D := k −1.
Case 1: 0 ≤2E ≤(r+1)D. Since 0 ≤dv ≤D for every v, we have S2 = P
v d2
v ≤D P
v dv =
D · (2E). By monotonicity in S2 and direct polynomial expansion,
L(2E, S2) ≤L
2E, D(2E)

= −r · (2E)
(r + 1)D −2E

≤0.
(13)
Case 2: (r + 1)D < 2E ≤(r + 2)D. Because r is odd and k is even, both r + 2 and D = k −1
are odd, so (r + 2)D is odd. By the Handshaking Lemma, 2E = P
v dv is even; hence the parity
6


obstruction forces 2E ≤(r + 2)D −1. Write 2E = (r + 1)D + d0, so 1 ≤d0 ≤D −1 = k −2.
Set xv := D −dv ≥0 for each v ∈V (G). Then P
v xv = (r + 2)D −2E = D −d0, and since
xv ≥0 implies P
v x2
v ≤(P
v xv)2, we obtain the one-line inequality
S2 =
X
v
(D −xv)2 = (r + 2)D2 −2D(D −d0) +
X
v
x2
v
≤(r + 2)D2 −2D(D −d0) + (D −d0)2 = (r + 1)D2 + d2
0.
By monotonicity in S2 and exact algebraic factorization,
L(2E, S2) ≤L
(r + 1)D + d0, (r + 1)D2 + d2
0

= −r(r + 2)(k −1) d0 (k −2 −d0) ≤0. (14)
Thus E(GW ) + Ψloc(GW ) ≤B
r+2
2

for every (r + 2)-subset W ⊆V (H).
Step 2: Exact Diagonal Convexity (δ(a) ≤B).
In (9), the coefficient of a2 in δ(a) is
1
r2B −γ
r = k(r + 2)
rM
−k(r + 2) −r
rM
=
1
M > 0,
yielding the factored exact identity
rM(r, k)
B −δ(a)

= a
2M(r, k) −r
k(r + 2) −r

−ra

.
(15)
For 0 ≤a ≤k−1, the second factor is minimized at a = k−1, where substituting t = 2k−r−5 ≥0
gives
2
2M −r(k(r + 2) −r) −r(k −1)

= (r + 2)t2 + (r2 + 7r + 8)t + 2(r + 1)2 > 0.
Hence δ(a) ≤δ(0) = B(r, k) for every integer 0 ≤a ≤k −1.
Step 3: Global Finite-N Averaging.
Summing E(GW )+Ψloc(GW ) ≤B
r+2
2

over all
 N
r+2

subsets W ⊆V (H) and using P
W E(GW ) =
N−r
2

|E(H)|,
r+2
2
 N
r+2

=
N−r
2
N
r

, and (10)
gives
N −r
2

|E(H)| + 1
2Σoffdiag ≤B
N −r
2
N
r

.
Because Σoffdiag = Σsq −Σdiag ≥−Σdiag and Step 2 bounds Σdiag ≤(N −r)
N
r

B, dividing by
N−r
2

= (N −r)(N −r −1)/2 yields
|E(H)|
N
r

≤B +
(N −r)B
(N −r)(N −r −1) =
N −r
N −r −1 · B(r, k).
This proves (4) and, as N →∞, (5).
3.2
Proof of Theorems 5 and 6
For Theorem 5(1),
N−r
N−r−1B < k−2
r
is equivalent to
B
N−r−1 < 2k−r−3
kr(r+2), i.e., (2k −r −3)(N −
r −1) > M(r, k). For Theorem 5(2), let r ≥5 and N ≥r + 2, and write the falling factorial
Nr =
N
r

r! = N(N −1) · · · (N −r + 1). Every factor N −j (1 ≤j ≤r −2) is at most N, while
for the last factor N −r + 1,
(N −r −1)N −(N −r)(N −r + 1) = (r −2)(N −r −2) + (r −4) ≥1 > 0.
Hence (N −r)Nr < (N −r−1)Nr. Multiplying by B(r, k) < (k−2)/r yields
N−r
N−r−1B(r, k)
N
r

<
k−2
r
Nr
r! for every N ≥r + 2. Part (3) follows directly by complementation and f(r)(N, r + 1, k) =
ex(N, Hr
k) + 1.
7


For Theorem 6, equality holds in (13) at 2E = 0 and at 2E = (r + 1)D with S2 = (r + 1)D2
(realized by any D-regular circulant graph on the even number r + 1 of vertices plus one
isolated vertex), and in (14) at d0 = k −2 with S2 = (r + 1)D2 + (D −1)2. To construct
family (iii) explicitly without invoking Havel–Hakimi, set c := r + 2 −k (odd, 1 ≤c ≤r −2,
so c + 1 ≤r −1 < r + 2 is even), form the (c + 1)-regular circulant graph on Zr+2 with steps
{±1, . . . , ±(c + 1)/2}, delete the (r + 1)/2 pairwise vertex-disjoint step-1 edges {2j, 2j + 1}
(0 ≤j ≤(r −1)/2) to obtain degree sequence (cr+1, c + 1), and take the graph complement to
obtain degree sequence ((k −1)r+1, k −2).
For the converse parity dichotomy, let 3 ≤k ≤r + 1 with (r + 2)D even (D = k −1).
First, direct substitution into (12) gives L((r + 2)D, (r + 2)D2) = r(r + 2)(k −1)2 > 0. More
strongly, set U := r + 3 −r+1
D and L := U −2 = (k−2)(r+1)
D
, and let s := ⌊U⌋if ⌊U⌋D is even and
s := ⌊U⌋−1 otherwise. Because U −L = 2, we have L ≤s ≤U and sD even. Furthermore, by
concavity of (r + 2 −D)D on 2 ≤D ≤r (minimized at the endpoints D ∈{2, r} with value 2r),
U −(D + 1) = (r+2−D)D−(r+1)
D
≥r−1
D > 0, so ⌊U⌋≥D + 1; if D is even then s = ⌊U⌋≥D + 1,
while if D is odd then D + 1 is even, so either ⌊U⌋= D + 1 (giving s = D + 1) or ⌊U⌋≥D + 2
(giving s ≥⌊U⌋−1 ≥D+1). Meanwhile D ≤r < r+1 implies U < r+2, hence s ≤r+1 < r+2.
Thus D < s < r + 2, so circulant D-regular graphs exist on s and r + 2 vertices. Consider the
three simple graphs G0 (empty), Gs (D-regular on s vertices plus r + 2−s isolated vertices), and
Greg (D-regular on r + 2 vertices), with 2Ej = jD and S2,j = jD2 for j ∈{0, s, r + 2}. Putting
¯s := (k−2)(r+1)(r+2)
rD
and s2 := U¯s, solve for weights ws := (r+2)¯s−s2
s(r+2−s) , wreg :=
s2−s¯s
(r+2)(r+2−s), and
w0 := 1 −ws −wreg. Since L ≤s ≤U < r + 2, we have s2 = U¯s < (r + 2)¯s, s2 ≥s¯s, and
s ≥L = (r+2)¯s−s2
r+2−¯s , so all three weights are nonnegative and sum to 1. Under this distribution µ on
{G0, Gs, Greg}, direct algebra yields Eµ[d] = k−2
r , Eµ[m1] = 0, and Eµ[f2] = (Eµ[f1]/2)2, where
f1 = 2rE/
r+2
2

and f2 = (2E2 + E −3
2S2)/
r+2
2

. Hence for any equal-weight (m = 0, m = 1)
PSD certificate (Q ⪰0, γ ≥0), Eµ[Ψloc/
r+2
2

] =

1, Eµ[f1]/2

Q

1, Eµ[f1]/2
T ≥0, forcing
maxG∈{G0,Gs,Greg}
d(G) + Ψloc(G)/
r+2
2

≥(k −2)/r.
4
Formal Verification and Reproducibility
All code and proofs are publicly archived under the MIT license at https://github.com/
lluiseriksson/turan-parity-cone.
1. Zero-dependency Lean 4.31.0 formalization (lean/TuranParityCone/): 85 theorems
across three modules (Basic.lean: 17; FiniteGraph.lean: 23; GlobalBound.lean: 45) com-
piling with zero sorry, zero admit, zero native decide, zero compiler warnings, and standard
Lean axioms only (propext, Classical.choice, Quot.sound). The Lean library formally
proves the universal algebraic and local graph core over arbitrary natural numbers r, k, N:
positivity and Sidorenko gap identities, the Handshaking Lemma on arbitrary SimpleGraph
n, the parity obstruction, exact wedge and pair-product summation identities, Case-1 and
Case-2 master inequalities, diagonal convexity, the algebraic global finite-N reduction from
the stated SOS averaging hypotheses (global finite n bound), exact Sidorenko crossovers,
unconditional all-N Markstr¨om–Thomassen domination (global beats MT21 all N), and
all 10 Table 1 landmark bounds and crossovers. (The combinatorial hypergraph definition,
Hr
k-freeness complement bijection, and global finite-N SOS double-counting bridge are proved
in Section 2 and directly verified on finite hypergraphs by both Python verifiers below.)
2. AST-audited pure-integer verifier (verify/verify zero float.py): Strictly import-
whitelisted pure-stdlib script rejecting all floating-point literals and true division via AST
self-audit. Independently checks all 2,500 cone pairs with odd r ≤199, exhaustively verifies
every simple graph on n = 5 (768 graphs with ∆≤3) and n = 7 (1,887,284 graphs with
∆≤5), verifies the exact pure-integer global-to-local sum-of-squares bridge on concrete
8


Hr
k-free hypergraphs, and checks all 10 Table 1 landmarks and crossovers.
3. Cross-auditor (verify/verify cross and invariance.py): Independently verifies exact
rational flag-algebra averaging directly from (r, r + 1) flag definitions, constructs explicit
extremal graphs achieving exact equality d(H[W]) + Ψloc(GW )/
r+2
2

= B(r, k) on all three
extremal families for r ≤15, verifies the explicit 3-graph dual obstruction {G0, Gs, Greg} for
all 56 even-(r + 2)(k −1) pairs (r ≤13), and verifies Markstr¨om–Thomassen domination for
all N ≥r + 2 across all 10 Table 1 landmarks.
5
Open Problems
Open Problem 1 (Higher Johnson harmonics on H7
6 and H9
8). Our closed-form certificate uses only
the m = 0 and m = 1 Johnson-scheme harmonics with equal edge/non-edge weights (Q0 = Q1,
γ0 = γ1). Exploratory SDP probes with higher harmonics (m ≥2) and triangle-sensitive weights
(γ1 ̸= γ0) suggest that π(H7
6) can be pushed below 0.541 (far below 107/189 ≈0.566138 and
4/7 ≈0.571429). Can an exact N = 9 certificate or closed-form m = 2 extension certify
π(H7
6) < 0.545?
Open Problem 2 (Breaking the even-(r + 2)(k −1) parity barrier). Theorem 6 shows that (k −1)-
regular complement graphs on r + 2 vertices block equal-weight (m = 0, m = 1) improvements
whenever r is even or k is odd (such as H6
4, H6
5, and H7
5). Can an analytic (r + 3)-vertex
flag-algebra certificate or triangle-weighted (γ1 > γ0) argument break π(Hr
k) ≤(k −2)/r across
an infinite family with (r + 2)(k −1) even?
Open Problem 3 (True order of the deficit (k −2)/r −π(Hr
k)). For fixed edge-deficiency m =
r + 1 −k ≥2 (constant s = m + 1 in (2)), Yang and Zhu [13] give k−2
r
−π(Hr
k) ≤O

log r
r

, while
Corollary 4 establishes k−2
r
−π(Hr
k) ≥
r−2m−1
r(r+2)(r+1−m) = Ω(r−2) for odd r ≥2m + 3. Closing the
gap between Ω(r−2) and O

log r
r

for fixed m ≥2 remains wide open.
References
[1] William G. Brown, Paul Erd˝os, and Vera T. S´os. Some extremal problems on r-graphs.
New Directions in the Theory of Graphs, pages 53–63, 1973.
[2] Fan Chung and Linyuan Lu. An upper bound for the Tur´an number t3(n, 4). Journal of
Combinatorial Theory, Series A, 87(2):381–389, 1999.
[3] Dominique de Caen. Extension of a theorem of Moon and Moser on complete subgraphs.
Ars Combinatoria, 16:5–10, 1983.
[4] Lluis Eriksson.
Breaking Sidorenko’s 44-year barrier for 5-uniform hypergraphs
missing two edges:
Certified bound π(H5
4)
≤
0.38976884.
GitHub repository
lluiseriksson/turan-h4-5uniform, 2026.
[5] Lluis Eriksson.
Breaking the 27-year Chung–Lu barrier for 5-uniform Tur´an density:
Certified bound π(K(5)
6 ) ≤0.76563307. AIRR Record ARR-2026-29Q05QYQKV932VVZ,
2026.
[6] Linyuan Lu and Yi Zhao. An exact result for hypergraphs and upper bounds for the Tur´an
density of Kr
r+1. SIAM Journal on Discrete Mathematics, 23(3):1324–1334, 2009.
[7] Klas Markstr¨om and Carsten Thomassen. Partite Tur´an-densities for complete r-uniform
hypergraphs on r + 1 vertices. Journal of Combinatorics, 12(2):235–245, 2021.
9


[8] Oleg Pikhurko, Jiabao Yang, and Xiutao Zhu. Tur´an densities of hypergraph augmentations.
arXiv preprint arXiv:2610.11757v2, 2026.
[9] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.
[10] Alexander F. Sidorenko. The method of quadratic forms in a combinatorial problem of
Tur´an. Vestnik Moskovskogo Universiteta. Seriya I. Matematika, Mekhanika, 76(1):3–6,
1982.
[11] Alexander F. Sidorenko. What we know and what we do not know about Tur´an numbers.
Graphs and Combinatorics, 11(2):179–199, 1995.
[12] Alexander F. Sidorenko. Tur´an numbers of r-graphs on r + 1 vertices. Journal of Combina-
torial Theory, Series B, 169:150–160, 2024.
[13] Jiabao Yang and Xiutao Zhu. Near-optimal Tur´an densities of r-graphs on r + 1 vertices.
arXiv preprint arXiv:2608.18924v2, 2026.
10
