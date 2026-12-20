# Turán Optimality Threshold, Exact K_4-Free Extremals, and Asymptotic Bounds for Ky Fan r-Norms of r-Chromatic and K_{r+1}-Free Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0T7FES5MX39H1T9M/](https://airr.science/papers/ARR-2026-0T7FES5MX39H1T9M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0T7FES5MX39H1T9M/ARR-2026-0T7FES5MX39H1T9M-v1.pdf](https://airr.science/papers/ARR-2026-0T7FES5MX39H1T9M/ARR-2026-0T7FES5MX39H1T9M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0T7FES5MX39H1T9M` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Spectral Graph Theory, Formal verification
- **Keywords:** Ky Fan norms, Nikiforov conjecture, spectral graph theory, extremal combinatorics, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.70/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260t7fes5mx39h1t9m.v1](https://n2t.net/ark:/77985/a1arr20260t7fes5mx39h1t9m.v1)

## How to Cite

> Lluis Eriksson (2026). Turán Optimality Threshold, Exact K_4-Free Extremals, and Asymptotic Bounds for Ky Fan r-Norms of r-Chromatic and K_{r+1}-Free Graphs. AIRR.SCIENCE, ARR-2026-0T7FES5MX39H1T9M (v1). https://airr.science/papers/ARR-2026-0T7FES5MX39H1T9M/

```bibtex
@article{arr_2026_0t7fes5mx39h1t9m,
  author  = {Lluis Eriksson},
  title   = {{Turán Optimality Threshold, Exact K_4-Free Extremals, and Asymptotic Bounds for Ky Fan r-Norms of r-Chromatic and K_{r+1}-Free Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0T7FES5MX39H1T9M (v1)},
  url     = {https://airr.science/papers/ARR-2026-0T7FES5MX39H1T9M/},
}
```

## Abstract

In Section~3.5 of his 2016 survey Beyond graph energy: norms of graphs and matrices (Linear Algebra Appl.\ 506), Vladimir Nikiforov posed Problems~3.28, 3.32, and~3.33 on the maximum Ky Fan r-norm Gr = _i=1^r _i(G) of r-chromatic and K_r+1-free graphs, remarking that extending the triangle-free Tur\'an bound G2 2 n^2/4 to r 3 was ``nowhere in sight.'' We determine the exact asymptotic threshold for Tur\'an optimality across all r 2 and establish exact determinations, asymptotic laws, and extremal bounds for all three problems. First, for r = 3, a one-line concavity bound G3 n + m/n combined with a purely algebraic bridge proves G3 T(n,3)3 for every K_4-free graph G of order n 1, with equality if and only if G T(n,3), together with an explicit edge-deficit stability gap (while for r = 4, Nikiforov's unrestricted ceiling settles the exact K_5-free maximum whenever 4 n). Second, asymptotic Tur\'an optimality first fails at r = 5. For every r 8, balanced blowups of hyperenergetic graphs of order r already give counterexamples. For r \5,6,7\, no balanced blowup H J_b of a graph H on p r vertices can exceed the Ky Fan r-norm of T(pb,r). Weighted blowups G_r(A,B,C) of the (2r - 1)-vertex complement of the spider with r - 1 legs of length~2 satisfy = = r, exhibit a first-order surplus coefficient (r^2 - 6r + 6)/r changing sign precisely between r = 4 and r = 5, and at (A,B,C) = (20r, 1, 20r-1) yield an exact all-positive polynomial cubic-sign certificate proving Gr > 2(1 - 1/r)n uniformly for all r 5, accompanied by an explicit 82-vertex 5-chromatic witness G_5(14,1,16) at r = 5. Third, we prove that the asymptotic extremal ratios _r^chrom = _r^part _r^Tur exist for all r 2, note how blowups of the Koolen, Moulton, and Haemers maximal-energy graphs attain the unrestricted ceiling (1 + r)/2 at every regular symmetric Hadamard order (including r = 4^k and r = 36), and establish

## Full Text

AIRR.SCIENCE · ARR-2026-0T7FES5MX39H1T9M v1 [Mathematics] 16 Dec 2026

Turán Optimality Threshold, Exact K4-Free Extremals, and
Asymptotic Bounds for Ky Fan r-Norms of r-Chromatic and
Kr+1-Free Graphs
Lluis Eriksson
December 2026
Abstract
In Section 3.5 of his 2016 survey Beyond graph energy: norms of graphs and matrices
(Linear Algebra Appl. 506), Vladimir Nikiforov
posed Problems 3.28, 3.32, and 3.33 on
Pr
the maximum Ky Fan r-norm ∥G∥[r] = i=1 σi (G) of r-chromatic and Kr+1 -free graphs,
p
remarking that extending the triangle-free Turán bound ∥G∥[2] ≤ 2 ⌊n2 /4⌋ to r ≥ 3 was
“nowhere in sight.” We determine the exact asymptotic threshold for Turán optimality
across all r ≥ 2 and establish exact determinations, asymptotic laws, and extremal bounds
for all three problems. First, for r = 3, a one-line concavity bound ∥G∥[3] ≤ n + m/n
combined with a purely algebraic bridge proves ∥G∥[3] ≤ ∥T (n, 3)∥[3] for every K4 -free
graph G of order n ≥ 1, with equality if and only if G ∼
= T (n, 3), together with an explicit
edge-deficit stability gap (while for r = 4, Nikiforov’s unrestricted ceiling settles the exact
K5 -free maximum whenever 4 | n). Second, asymptotic Turán optimality first fails at
r = 5. For every r ≥ 8, balanced blowups of hyperenergetic graphs of order r already give
counterexamples. For r ∈ {5, 6, 7}, no balanced blowup H ⊗ Jb of a graph H on p ≤ r
vertices can exceed the Ky Fan r-norm of T (pb, r). Weighted blowups Gr (A, B, C) of the
(2r − 1)-vertex complement of the spider with r − 1 legs of length 2 satisfy χ = ω = r,
exhibit a first-order surplus coefficient (r2 − 6r + 6)/r changing sign precisely between r = 4
and r = 5, and at (A, B, C) = (20r, 1, 20r − 1) yield an exact all-positive polynomial cubicsign certificate proving ∥G∥[r] > 2(1 − 1/r)n uniformly for all r ≥ 5, accompanied by an
explicit 82-vertex 5-chromatic witness G5 (14, 1, 16) at r = 5. Third, we prove that the
asymptotic extremal ratios αrchrom = αrpart ≤ αrTur exist for all r ≥ 2, note how blowups of
the Koolen,
Moulton, and Haemers maximal-energy graphs attain the unrestricted ceiling
√
k
(1 + r)/2 at every regular symmetric
Hadamard
√
√ order (including r = 4 and r = 36),
chrom
Tur
and establish limr→∞ αr
/ r = limr→∞ αr / r = 1/2 via Paley blowups. Fourth,
√for
√
Problem 3.32 (size m), we show that even under connectivity, limm→∞ frconn (m)/ m = 2r
for
for odd r = 2k + 1 ≥ 5, connected r-partite constructions achieve
p every even√r ≥ 2, while
2r − 2/r = 2r − O(r−3/2 ); at r = 3, blowups√of an explicit 8-vertex
√ 15-edge K4 -free graph
√
H8 yield lim inf m→∞ f3conn (m)/ m ≥ ∥H8 ∥[3] / 15 > 2.34829 > 4/ 3, and spectral-moment
√
obstructions rule out approaching 6m under eigenvalue signatures (+, −, −) and (+, +, +).

1

Introduction, Verbatim Problems, and Main Results

Let G = (V, E) be a simple undirected graph of order n = |V | and size m = |E| with adjacency
matrix A = A(G). Write λ1 (G) ≥ λ2 (G) ≥ · · · ≥ λn (G) for the eigenvalues of A(G), and let
σ1 (G) ≥ σ2 (G) ≥ · · · ≥ σn (G) ≥ 0 denote its singular values, i.e., the absolute values |λi (G)|
ordered nonincreasingly (with σi (G) = 0 for i > n). For an integer k ≥ 1, the Ky Fan k-norm of
G is
∥G∥[k] :=

k
X

σi (G).

i=1

This norm interpolates between the spectral radius ∥G∥[1] = λ1 (G) and the graph energy (trace
P
norm) ∥G∥[n] = ∥G∥∗ = ni=1 |λi (G)|.
1


1.1

Verbatim problem statements and literature context

In his 2016 survey Beyond graph energy: norms of graphs and matrices [15] (Section 3.5; pp. 32
and 33 of the arXiv preprint arXiv:1510.02850),
Vladimir Nikiforov observed that for bipartite
p
2
graphs one has ∥G∥[2] = 2λ1 (G) ≤ 2 ⌊n /4⌋ and wrote verbatim (arXiv p. 32):
“A similar inequality for r-partite graphs seems unknown, so we raise the following
problem:
Problem 3.28 What is the maximum of ∥G∥[χ] of an χ-chromatic graph of order n.”
√
√
Immediately following Theorem 3.29 (which cites [5] for the bound ∥G∥[2] ≤ λ+ 2m − λ2 ≤ 2 m,
proved in [5] for the spread λ1 − λn and valid for σ1 + σ2 by Cauchy-Schwarz) and Corollary 3.31
(arXiv p. 33):
“Corollary 3.31 If G is a triangle-free graph of order n, then ∥G∥[2] < 2 ⌊n2 /4⌋,
unless G = K⌊n/2⌋,⌈n/2⌉ .
The extension of this statement to Kr+1 -free graphs (graphs without a complete
subgraph of order r + 1) for r ≥ 3 is nowhere in sight. We state two versions of such
a problem:
Problem 3.32 If r ≥ 3 and G is a Kr+1 -free graph with m edges, how large can
∥G∥[r] be?
Problem 3.33 If r ≥ 3 and G is a Kr+1 -free graph of order n, how large can ∥G∥[r]
be?”
p

To situate our contributions precisely within the 1999 to 2026 literature, we recall what is
already known for unrestricted graphs, hyperenergetic graphs, and related norms:
• For unrestricted graphs of order n, Nikiforov [14] (see also Theorem 3.6 of [15], generalizing
√
Koolen and Moulton [9, 10]; compare Mohar [13] for the algebraic sum λ1 +· · ·+λr ≤ 1+2 r n)
established the universal second-moment upper bound
√
1+ r
∥G∥[r] ≤
n
(n ≥ r ≥ 1),
(1)
2
and observed that equality at r = 4 is attained for 4 | n by the balanced complete 4-partite
Turán graph T (n, 4) (which achieves 2(1 − 1/4)n = 32 n).
• For r = 2 without triangle-freeness, Breen, Riasanovsky, Tait, and Urschel [1] proved √
that
1+ 2
2
√
the maximum spectral spread λ1 − λn of an n-vertex graph is asymptotic to 3 n < 2 n;
combined with the upper bound λ1 + λ2 < √23 n of Ebrahimi, Mohar, Nikiforov, and Sheikh
Ahmady [2] (see also [14]), this also gives the asymptotic maximum Ky Fan 2-norm of
unrestricted graphs.

• For the full√trace norm (graph energy E(H) = ∥H∥∗ ), Koolen and Moulton [9] proved
1+ p
E(H) ≤ 2 p for every p-vertex graph H (with bipartite counterpart in [10]), attaining
√
√
equality precisely on strongly regular graphs with parameters (p, (p+ p)/2, (p+2 p)/4, (p+
√
2 p)/4), and Haemers [7] characterized these maximal-energy graphs via regular symmetric
Hadamard matrices with constant diagonal (RSHCDs). Nikiforov [14, 15] (Theorems 3.16
to 3.18 of [15]) likewise analyzed equality in (1) via Hadamard-type constructions.
• Let H have order p ≤ r and energy E(H). Its balanced blowup G = H ⊗ Jb replaces each
vertex by b independent vertices, so n = pb. The graph G is r-partite, and its nonzero
eigenvalues are those of H multiplied by b. Thus ∥G∥[r] /n = E(H)/p. This ratio exceeds
the Turán density 2(1 − 1/r) exactly when E(H) > 2p(1 − 1/r). For p = r this is precisely
the definition of a hyperenergetic graph, E(H) > E(Kp ) = 2(p − 1). For p < r the required
2


energy threshold is strictly higher. By the classical theory of hyperenergetic graphs due
to Gutman [6], Walikar, Ramane, and Hampiholi [17], Hou and Gutman [8], and Li, Shi,
and Gutman [11], hyperenergetic graphs exist for every order p ≥ 8 and for no order
p ≤ 7. Concrete classical witnesses include L(K5 ) = srg(10, 6, 3, 4) (spectrum 61 , 14 , (−2)5 ,
energy E =√20 > 18), whose balanced blowups beat T (10b, 10), the Paley graph P13
1+ 13
(giving 12
≈ 2.1256 > 2 > 2(1 − 1/r) for all r ≥ 13), and RSHCD graphs starting at
13
2
r = 16 [9, 7, 14]. For each r ≥ 8, choosing a hyperenergetic graph of order r therefore gives
balanced blowups exceeding the Turán density. For r ∈ {5, 6, 7} and p ≤ r, every balanced
blowup G = H ⊗ Jb satisfies
∥T (n, r)∥[r]
∥G∥[r]
4e(T (n, r))
E(H)
4e(T (n, p))
≤
≤
=
≤ 2(1 − 1/p) =
.
2
2
n
p
n
n
n
Here p | n, and Turán’s theorem gives the edge comparison. The last inequality follows
because T (n, r) has rank at most r and trace zero, so ∥T (n, r)∥[r] ≥ 2λ1 (T (n, r)). The
Rayleigh quotient of the all-ones vector gives λ1 (T (n, r)) ≥ 2e(T (n, r))/n. Thus a balanced
blowup beating T (n, r) in these three cases must have base order greater than r. This
argument gives no such restriction for unequal class sizes.
• Recent papers have addressed distinct problems from Nikiforov’s survey: Tang, Liu, and
Wang [16] studied minimal Schatten p-energy of connected graphs (Problems 4.51 and 4.52),
and an unrefereed 2026 preprint by Lin [12] studied unrestricted Ky Fan (p, k)-norms
(including unrestricted r = 4 for sufficiently large n). None of our theorems or bounds rely
on [12].
Within this landscape, for Problems 3.28, 3.32, and 3.33 under the r-chromatic and Kr+1 -free
hypotheses, the exact all-n extremal graph for K4 -free graphs (r = 3), the failure of asymptotic
Turán optimality for r ∈ {5, 6, 7} (together with a uniform algebraic certificate valid across all
r ≥ 5), the asymptotic growth rate in r of the r-chromatic and Kr+1 -free maxima, and the odd-r
edge-count behavior in Problem 3.32 had not been determined.

1.2

Notation and main results

Let T (n, r) denote the balanced complete r-partite Turán graph of order n (with T (n, r) = Kn
when n ≤ r). Whenever r | n, T (n, r) has eigenvalues (1 − 1/r)n (multiplicity 1), −n/r
(multiplicity r − 1), and 0 (multiplicity n − r), so ∥T (n, r)∥[r] = 2(1 − 1/r)n. For r ≥ 2, n ≥ r,
and m ≥ 1, define
Mrchrom (n) := max{∥G∥[r] : |V (G)| = n, χ(G) = r},
Mrpart (n) := max{∥G∥[r] : |V (G)| = n, χ(G) ≤ r},
MrTur (n) := max{∥G∥[r] : |V (G)| = n, Kr+1 ̸⊆ G},
fr (m) := max{∥G∥[r] : |E(G)| = m, Kr+1 ̸⊆ G},
conn
fr (m) := max{∥G∥[r] : |E(G)| = m, G connected, Kr+1 ̸⊆ G}.
Clearly Mrchrom (n) ≤ Mrpart (n) ≤ MrTur (n) and frconn (m) ≤ fr (m). Our main new contributions
are Theorems 1.1(a), 1.2, 1.4(a),(c), and 1.5(b),(c) (together with the connected extensions in
Theorem 1.5(a),(b)), while Theorems 1.1(b), 1.4(b), and the disconnected upper bound in 1.5(a)
are stated with full attribution to clarify the complete picture.
Theorem 1.1 (Exact K4 -Free Turán Optimality for All n ≥ 1, Stability, and r = 4).
(a) Every graph G of order n ≥ 1 and size m satisfies the universal linear bound
∥G∥[3] ≤ n +
3

m
.
n

(2)


Consequently, for every integer n ≥ 1 and every K4 -free graph G of order n (in particular,
every 3-chromatic graph of order n),
∥G∥[3] ≤ ∥T (n, 3)∥[3] ,
with equality if and only if G ∼
= T (n, 3). Moreover, if G is K4 -free with edge deficit ∆ :=
4n2 −1−3∆
e(T (n, 3))−m ≥ 1, then ∥G∥[3] ≤ 43 n− ∆
< ∥T (n, 3)∥[3]
n when 3 | n, and ∥G∥[3] ≤
3n
when 3 ∤ n (n ≥ 4). Explicitly, ∥T (1, 3)∥[3] = 0, ∥T (2, 3)∥[3] = 2, and for every n ≥ 3,

∥T (n, 3)∥[3] =


4


n,



3


 n − 1 + √9n2 + 6n − 15

,




√ 3



n
+
1
+
9n2 − 6n − 15


,

3

n≡0

(mod 3),

n≡1

(mod 3),

n≡2

(mod 3).

(b) By Nikiforov’s unrestricted bound (1), every graph G of order n ≥ 1 satisfies ∥G∥[4] ≤ 32 n;
restricting to K5 -free graphs, equality holds if and only if 4 | n and G ∼
= T (n, 4).
The key new content of Theorem 1.1(a) relative to Nikiforov’s envelope (which immediately
handles r ∈ {3, 4} when r | n) is the global perfect-square bound (2) together with the exact
algebraic bridge resolving every non-divisible order n ̸≡ 0 (mod 3) for all n ≥ 1, with zero
asymptotic threshold.
To treat r ∈ {5, 6, 7} and give a uniform certificate for every r ≥ 5, we use weighted blowups
of a graph on 2r − 1 vertices. For any integer r ≥ 3, let S(2r−1 ) denote the spider with r − 1
legs of length 2, i.e., the tree obtained by subdividing each edge of the star K1,r−1 once (having
center v0 , middle vertices u1 , . . . , ur−1 adjacent to v0 , and leaves w1 , . . . , wr−1 with wi adjacent
to ui ). For positive integers A, B, C, let Gr (A, B, C) be the weighted blowup of the complement
S(2r−1 ) in which v0 is replaced by an independent set of size A, each ui by an independent set of
size B, and each wi by an independent set of size C, giving total order N = A + (r − 1)(B + C).
Theorem 1.2 (Weighted blowups and the failure of Turán optimality for r ≥ 5). For every
integer r ≥ 3 and all positive integers A, B, C:
(a) The graph Gr (A, B, C) satisfies χ(Gr (A, B, C)) = ω(Gr (A, B, C)) = r; in particular, it is
both r-chromatic and Kr+1 -free.
B
(b) For A = B + C and ε := r(B+C)
→ 0+ , the normalized Ky Fan r-norm of Gr (A, B, C)
obeys the exact first-order expansion

∥Gr (A, B, C)∥[r]
1
=2 1−
N
r


+

r2 − 6r + 6
ε + Or (ε2 ),
r

(3)

whose linear coefficient (r2 − 6r + 6)/r is negative for r ∈ {3, 4} and strictly positive for
every r ≥ 5.
(c) For every integer r ≥ 5, setting (A, B, C) = (20r, 1, 20r − 1) (order Nr = 20r2 ), for every
integer q ≥ 1 the blowup G = Gr (20r, 1, 20r − 1) ⊗ Jq of order n = 20r2 q is r-chromatic,
Kr+1 -free, and satisfies
1
2 1−
r


∥G∥[r] >


r2 − 6r + 6
1
+
n>2 1−
n = ∥T (n, r)∥[r] .
80r3
r
!


(4)

(d) At r = 5, the explicit 82-vertex 5-chromatic, K6 -free graph G5 (14, 1, 16) satisfies
∥G5 (14, 1, 16)∥[5] >

√
1312013
8
= 131.2013 > 131.2 = · 82 > 49 + 6753 = ∥T (82, 5)∥[5] .
10000
5
4


Consequently, by Theorem 1.4(a) (which passes from the subsequence n = 20r2 q to all n → ∞),
asymptotic Turán optimality limn→∞ Mrchrom (n)/n = limn→∞ MrTur (n)/n = 2(1 − 1/r) holds if
and only if r ∈ {2, 3, 4}, and fails strictly for every r ≥ 5.
Remark 1.3 (Balanced and weighted blowups). For r ≥ 8, balanced blowups of a hyperenergetic
graph of order r give αrchrom > 2(1 − 1/r) by Theorem 1.4(a). For r ∈ {5, 6, 7}, Section 1.1 rules
out beating T (pb, r) by a balanced blowup H ⊗ Jb with p = |V (H)| ≤ r. A weighted blowup G of
the same H still has rank at most p, so ∥G∥[r] = E(G), but E(G)/|V (G)| can differ from E(H)/p
when the class sizes are unequal. For r = 5, 6, 7, Theorem 1.2(c) uses spider complements of
orders 9, 11, 13, respectively, without asserting minimality.
Next we analyze the asymptotic extremal constants αrchrom , αrpart , and αrTur for general r ≥ 2.
√
Theorem 1.4 (Existence of Limits, RSHCD Global Attainment, and 21 r Asymptotics).
(a) For every integer r ≥ 2, the three limits
Mrchrom (n)
,
n→∞
n

Mrpart (n)
,
n→∞
n

αrchrom := lim

MrTur (n)
n→∞
n

αrpart := lim

αrTur := lim

√

exist and satisfy αrchrom = αrpart ≤ αrTur ≤ 1+2 r .
(b) RSHCD global attainment (consequence of Koolen, Moulton [9] and Haemers [7]): Whenever
an integer r = 4s2 admits a regular symmetric Hadamard matrix Mr with diagonal +Ir
√
and constant row sum − r, the associated order-r maximal-energy graph Ar = 12 (Jr − Mr )
is trivially r-partite and Kr+1 -free, so for every n divisible by r its blowup G = Ar ⊗ Jn/r
√

attains the unrestricted ceiling ∥G∥[r] = 1+2 r n. Consequently,
1+
αrchrom = αrpart = αrTur =

√

r

2

for every such RSHCD order r (in particular for all r = 4k , k ≥ 1, constructed explicitly below from H4 and the complement of the Clebsch graph, as well as r = 36 via
srg(36, 21, 12, 12) and all further Haemers orders [7]).
(c) Combining part (b) at the RSHCD order p = 4⌊log4 r⌋ ≤ r with monotonicity αrchrom ≥ αpchrom
√

(since every graph of order p ≤ r is r-partite) gives αrchrom > 12 + 4r elementarily for all
r ≥ 4. Moreover, for every prime power q ≡ 1 (mod 4) with q ≤ r, blowups of the Paley
graph Pq yield
√


1 1+ q
αrchrom ≥ 1 −
,
q
2
and by the Prime Number Theorem for arithmetic progressions,
αrchrom
αTur
1
√
= lim √r = .
r→∞
r→∞
r
r
2
lim

Theorem 1.4(c) demonstrates that the Turán ratio 2(1 − 1/r) < 2 underestimates both αrchrom
√
and αrTur by an unbounded Θ( r) factor as r → ∞.
Finally, we address Problem 3.32 (prescribed size m), including both general and connected
Kr+1 -free graphs.
Theorem 1.5 (Edge-Count Bounds and Obstructions for Problem 3.32 across All r ≥ 2).

5


(a) Even r = 2k ≥ 2: Every graph G with√m ≥ 1 edges (irrespective of Kr+1 -freeness) satisfies
the Cauchy-Schwarz bound ∥G∥[r] ≤ 2rm, with exact equality attained by the bipartite
√
2
(Kr+1 -free)
√ graph kKt,t whenever m = kt . Moreover, for every m ≥ 1, 2rm − r <
fr (m) ≤ 2rm, and even under connectivity,
frconn (m)
fr (m) √
√
= lim √
= 2r.
m→∞
m→∞
m
m
lim

(b) Odd r = 2k + 1 ≥ 3:
• For every odd r = 2k + 1 ≥ 5, joining k copies of Kt,t and a Turán graph T (rq, r) by
bridge edges (plus a pendant star for edge-count padding) yields connected r-partite
(Kr+1 -free) graphs satisfying
f conn (m)
lim inf r √
≥
m→∞
m

r

2r −

2 √
1
= 2r − √ 3/2 + O(r−7/2 ),
r
2r

(5)

which strictlypexceeds both the single Turán√benchmark 2 2(1 − 1/r) and r disjoint
Turán copies 2(r − 1), while approaching 2r to within O(r−3/2 ).
√
4/ 3 ≈ 2.30940, connected
• At r = 3, where (5) reduces to the single-Turán value
√
√
√
blowups of C5 give lim inf m→∞ f3conn (m)/ m ≥ (3+ 5)/ 5 ≈ 2.34164, and connected
blowups of an explicit 8-vertex 15-edge K4 -free graph H8 further improve this to
√
∥H8 ∥[3]
f3conn (m)
3+ 5
4
lim inf √
≥ √
> 2.34829 > √
>√ .
(6)
m→∞
m
15
5
3
p

(c) Spectral-moment obstructions at r = 3: Let G be any graph with m ≥ 1 edges, and let
µ1 , µ2 , µ3 be eigenvalues attaining σ1 (G), σ2 (G), σ3 (G) with√µ1 = λ1 (G) > 0. If µ2 , µ3 < 0
√
√
(signature (+, −, −)), then ∥G∥[3] ≤ 61
6m (for every graph, without
25 m = 2.44 m <
assuming K4 -freeness). If G is K4 -free and µ2 , µ3 > 0 (signature (+, +, +)), then ∥G∥[3] <
√ √
√
√
21
m ≈ 2.29129 m < 6m.
2
Table 1 clearly distinguishes exact determinations from upper and lower bounds across all
regimes of r ≥ 2.
Table 1: Summary of determined values versus bounds for Nikiforov’s Problems 3.28, 3.33 (order
n) and Problem 3.32 (size m).
Regime

Order-n (αrchrom , αrTur )

Turán?

√
Size-m (fr (m)/ m)

r=2
r=3
r=4
r ≥ 5, non-RSHCD
r RSHCD (4k , 36, . . . )
r→∞

Exact α2 = 1 (∀n, [15])
Exact α3 = 4/3 (∀n ≥ 1, Thm. 1.1)
Exact α4 = 3/2 (4 | n,√[14])
Bound (2(1
− 1/r), 1+2 r ] (Thm. 1.2)
√
1+ r
Exact 2 ([9, 7], Thm. 1.4)
1√
r(1 + o(1)) (Thm. 1.4(c))
2

Yes
Yes
Yes
No
No (r ≥ 16)
√
Off Θ( r)

Exact 2 (Kt,t ) √
Bound√
[2.34829, 6] (Thm. 1.5)
Exact 8 (2Kt,t )p
√
√
Even 2r; Odd [ 2r − 2/r, 2r]
√
Exact√ 2r ((r/2)K
√ t,t )
Even 2r; Odd 2r − O(r−3/2 )

2

Proof of Theorem 1.1: Exact K4 -Free Turán Optimality

We first record the edge-density form of the truncated second-moment envelope underlying
Theorem 3.6 of [15] (and Koolen and Moulton [9] at r = n; see also [14]) in the form that
highlights the critical threshold r = 4, and then derive the one-line linear bound (2) at r = 3.
Lemma 2.1 (Truncated Second-Moment Envelope [9, 14, 15]). Fix an integer r ≥ 2, and let G
be a graph of order n ≥ 1 and size m with edge density x := 2m/n2 ∈ [0, 1).
6


(a) If x ≤ 1/r, then ∥G∥[r] ≤

√

rx n ≤ n.

(b) If x > 1/r, then
∥G∥[r] ≤ n hr (x),

where hr (x) := x +

q

(r − 1)x(1 − x).
√

√

r
(c) On (0, 1), the function hr attains its unique global maximum 1+2 r at x∗r := 1+1/
, is
2
1
∗
∗
strictly increasing on (0, xr ], and is strictly decreasing on [xr , 1). Moreover, 1 − r ≤ x∗r
holds if and only if r ∈ {2, 3, 4}, with equality at r = 4.

Proof. Since

i=1 σi (G)

Pn

2 = Tr(A(G)2 ) = 2m = xn2 , the Cauchy-Schwarz inequality yields

∥G∥[r]

v
u r
u X
√
≤ tr
σi (G)2 ≤ rx n,
i=1

proving (a).
For (b), write y := σ1 (G)/n = λ1 (G)/n. By the Rayleigh quotient on 1, we have y ≥
P
T
1 A(G)1/n2 = 2m/n2 = x. Also ri=2 σi (G)2 ≤ 2m − σ1 (G)2 = n2 (x − y 2 ), so Cauchy-Schwarz
gives
q
∥G∥[r]
≤ y + (r − 1)(x − y 2 ) =: gr (x, y).
n
r
√ (r−1)y
For fixed x ∈ (1/r, 1), ∂g
∂y (x, y) = 1 −

(r−1)(x−y 2 )

< 0 whenever y >

x/r. Since x > 1/r, we

p

have y ≥ x > x/r, so gr√(x, y) ≤ gr (x, x) = hr (x), proving (b).
√
For (c), h′r (x) = 1 + r−1(1−2x)
is positive for x ≤ 1/2, and for 1/2 < x < 1 is positive if
p

2

x(1−x)

√

√

r
and only if 4rx(1 − x) > r − 1, i.e., x < x∗r = 1+1/
, with hr (x∗r ) = 1+2 r . Finally, 1 − 1r ≤ x∗r
2
√
rearranges to r − 2 ≤ r, which for r ≥ 2 is equivalent to (r − 2)2 ≤ r, i.e., (r − 1)(r − 4) ≤ 0.
Thus 1 − 1r ≤ x∗r holds precisely for r ∈ {2, 3, 4}, with equality at r = 4.

Lemma 2.2 (Exact Spectrum and Ky Fan 3-Norm of T (n, 3)). For every n ≥ 3, ∥T (n, 3)∥[3] is
given by the three-case formula in Theorem 1.1(a).
Proof. Let T (n, 3) have part sizes n1 , n2 , n3 summing to n. Vectors orthogonal to the three
part indicators lie in ker A(T (n, 3)), and the remaining three eigenvalues are those of the 3 × 3
quotient matrix with zero diagonal and entries nj in column j ̸= i.
• If n = 3q, then n1 = n2 = n3 = q, giving nonzero eigenvalues 2q, −q, −q and ∥T (3q, 3)∥[3] =
4q = 43 n.
• If n = 3q + 1 (q ≥ 1), then (n1 , n2 , n3 ) = (q + 1, q, q). The difference between the two size-q
2
parts gives the eigenvalue −q;
√ the remaining two eigenvalues satisfy λ − qλ − 2q(q + 1) = 0,
with opposite-sign roots

q±

9q 2 +8q
, so
2

∥T (3q + 1, 3)∥[3] = q +

q

9q 2 + 8q =

n−1+

√

9n2 + 6n − 15
.
3

• If n = 3q +2 (q ≥ 1), then (n1 , n2 , n3 ) = (q +1, q +1, q). The difference between the two size(q +1) parts gives −(q +1); the√
remaining two eigenvalues satisfy λ2 −(q +1)λ−2q(q +1) = 0,
with opposite-sign roots

q+1±

9q 2 +10q+1
, so
2

∥T (3q + 2, 3)∥[3] = (q + 1) +

q

9q 2 + 10q + 1 =
7

n+1+

√

9n2 − 6n − 15
.
3


Proof of Theorem 1.1. We first prove the universal linear bound (2). Let G be any graph of order
n ≥ 1 and size m with x = 2m/n2 ∈ [0, 1). If x ≤ 1/3, Lemma 2.1(a) gives ∥G∥[3] ≤ n ≤ n + m/n.
If x > 1/3, observe that for every x ∈ [0, 1],
x
1−
2


2

9
− 2x(1 − x) = 1 − 3x + x2 =
4


2
3
x − 1 ≥ 0,
2


withpequality if and only if x = 2/3. Taking square roots (since 1 − x/2 > 0) gives h3 (x) =
x + 2x(1 − x) ≤ 1 + x2 , with strict inequality whenever x ̸= 2/3. Multiplying by n and applying
Lemma 2.1(b) yields ∥G∥[3] ≤ n(1 + x/2) = n + m/n, establishing (2) for all graphs.
Now let G be any K4 -free graph of order n ≥ 1 and size m. For n = 1, T (1, 3) = K1 is the
unique graph; for n = 2, ∥K2 ∥[3] = 2 > 0 = ∥K2 ∥[3] ; for n = 3, ∥K3 ∥[3] = 4 while every proper
√
√
subgraph has m ≤ 2 and ∥G∥[3] ≤ 6m ≤ 12 < 4.
Assume n ≥ 4. By Turán’s theorem, m ≤ e(T (n, 3)) = ⌊n2 /3⌋, with equality if and only
if G ∼
= T (n, 3). Let ∆ := e(T (n, 3)) − m ≥ 0. If ∆ = 0, then G ∼
= T (n, 3) and equality holds.
Assume therefore ∆ ≥ 1.
• If 3 | n, then e(T (n, 3)) = n2 /3, so (2) immediately gives
∥G∥[3] ≤ n +

n2 /3 − ∆
4
∆
4
= n−
< n = ∥T (n, 3)∥[3] .
n
3
n
3

• If 3 ∤ n, then e(T (n, 3)) = (n2 − 1)/3, so m = (n2 − 1)/3 − ∆ ≤ (n2 − 4)/3 and (2) gives
∥G∥[3] ≤ n +

(n2 − 1)/3 − ∆
4n2 − 1 − 3∆
4n2 − 4
=
≤
.
n
3n
3n

2

We now verify 4n3n−4 < ∥T (n, 3)∥[3] via Lemma 2.2:
2

◦ When n ≡ 1 (mod 3) (n ≥ 4), ∥T (n, 3)∥[3] > 4n3n−4 rearranges to
p

n 9n2 + 6n − 15 > 3n2 + n − 4 > 0;
squaring yields the exact polynomial identity
n2 (9n2 + 6n − 15) − (3n2 + n − 4)2 = 8n2 + 8n − 16 = 8(n − 1)(n + 2) > 0.
2

◦ When n ≡ 2 (mod 3) (n ≥ 5), ∥T (n, 3)∥[3] > 4n3n−4 rearranges to
p

n 9n2 − 6n − 15 > 3n2 − n − 4 > 0;
squaring yields
n2 (9n2 − 6n − 15) − (3n2 − n − 4)2 = 8n2 − 8n − 16 = 8(n + 1)(n − 2) > 0.
Hence ∥G∥[3] < ∥T (n, 3)∥[3] whenever ∆ ≥ 1, completing the proof of part (a).
For part (b), Lemma 2.1 gives ∥G∥[4] ≤ 32 n for every graph G of order n ≥ 1 [14, 15], with
equality only if x = x∗4 = 3/4. When G is K5 -free, Turán’s theorem implies x ≤ 3/4 with equality
if and only if 4 | n and G ∼
= T (n, 4), and T (n, 4) attains 32 n for 4 | n.

8


3

Proof of Theorem 1.2: Sharp Asymptotic Threshold Between
r = 4 and r = 5

Fix an integer r ≥ 3, set k := r−1 ≥ 2, and let A, B, C be positive integers with N := A+k(B+C).
Recall that Gr (A, B, C) is the blowup of S(2k ) with vertex classes V0 (size A), U1 , . . . , Uk (each
size B), and W1 , . . . , Wk (each size C). Two distinct classes are completely joined in Gr (A, B, C)
except for the pairs (V0 , Ui ) and (Ui , Wi ) (1 ≤ i ≤ k), which have no edges between them.
Lemma 3.1 (Chromatic Number, Clique Number, and Exact Spectrum of Gr (A, B, C)). For
every integer r ≥ 3 and all positive integers A, B, C with N = A + (r − 1)(B + C):
(a) χ(Gr (A, B, C)) = ω(Gr (A, B, C)) = r.
(b) The nonzero eigenvalues of A(Gr (A, B, C)) consist of −(B + C) with multiplicity r − 2,
together with the three simple real eigenvalues µ̃1 > µ̃2 > 0 > µ̃3 of the symmetric 3 × 3
matrix


p
0
0
(r − √
1)AC

e r (A, B, C) := 
Q
0
(r − 2)B
(r − 2) BC  ,
p
√
(r − 1)AC (r − 2) BC
(r − 2)C
whose characteristic polynomial is
Pe (x) = x3 − (r − 2)(B + C)x2 − (r − 1)AC x + (r − 1)(r − 2)ABC.

(7)

(c) Consequently,
∥Gr (A, B, C)∥[r] ≥ µ̃1 + |µ̃3 | + (r − 2)(B + C) = 2µ̃1 + µ̃2 ,

(8)

with equality whenever µ̃2 ≤ min(B + C, |µ̃3 |).
Proof. For (a), the r sets V0 and Ui ∪ Wi (1 ≤ i ≤ r − 1) partition V (Gr (A, B, C)) into r
independent sets, so χ ≤ r. Conversely, selecting one vertex from V0 and one from each
W1 , . . . , Wr−1 yields a clique Kr , so r ≤ ω ≤ χ ≤ r, proving χ = ω = r.
For (b), let U ⊂ RN be the (2r − 1)-dimensional subspace of vectors constant on each
class V0 , U1 , . . . , Uk , W1 , . . . , Wk . Every vector in U ⊥ lies in ker A(Gr (A, B, C)), contributing
N − (2r − 1) zero eigenvalues. Equip U with the orthonormal basis {e0 , u1 , . . . , uk , w1 , . . . , wk }
of normalized class indicators. On the 2k-dimensional leg subspace span{ui , wi } ∼
= Rk ⊗ R2 , the
induced block of A(Gr (A, B, C)) is
!
√
B
BC
(Jk − Ik ) ⊗ MB,C ,
where MB,C := √
.
BC
C
Decompose Rk = span{1k } ⊕ 1⊥
k:
2
• On 1⊥
k ⊗ R (dimension 2(k − 1)), every vector is orthogonal to A(Gr (A, B, C))e0 because e0
couples identically to all w1 , . . . , wk and has zero coupling to u1 , . . . , uk . Since Jk − Ik acts
⊥
2
on 1⊥
k as −I, the restriction of A(Gr (A, B, C)) to 1k ⊗ R is −Ik−1 ⊗ MB,C . Because MB,C
2
has rank 1 and trace B + C, its eigenvalues are B + C and 0. Thus 1⊥
k ⊗ R contributes
−(B + C) with multiplicity k − 1 = r − 2 and 0 with multiplicity r − 2.

• On the remaining 3-dimensional invariant subspace spanned by e0 , k −1/2 ki=1 ui , and
P
e (A, B, C) (since Jk − Ik acts
k −1/2 ki=1 wi , the matrix of A(Gr (A, B, C)) is precisely Q
√
√
√
Pkr
−1/2
on 1k as k − 1 = r − 2, and the coupling of e0 with k
kAC).
i=1 wi is k AC/ k =
P

9


e r ) = (r − 2)(B + C), sum of 2 × 2 principal
e r (A, B, C)) gives Tr(Q
Expanding det(xI3 − Q
2
e r ) = −k(r − 2)ABC =
minors equal to −kAC + (r − 2) (BC − BC) = −(r − 1)AC, and det(Q
e
−(r − 1)(r − 2)ABC, yielding (7). Evaluating P at x = 0 and x = (r − 2)(B + C) > 0 gives

Pe (0) = (r − 1)(r − 2)ABC > 0,

Pe ((r − 2)(B + C)) = −(r − 1)(r − 2)AC 2 < 0.

Since Pe (−∞) = −∞ and Pe (+∞) = +∞, the Intermediate Value Theorem locates all three roots
strictly as µ̃3 < 0 < µ̃2 < (r − 2)(B + C) < µ̃1 .
For (c), the Ky Fan r-norm is the maximum sum of r singular values with distinct indices.
Selecting µ̃1 , |µ̃3 | = −µ̃3 , and the r−2 copies of B+C gives ∥Gr (A, B, C)∥[r] ≥ µ̃1 −µ̃3 +(r−2)(B+
C), with equality precisely when the omitted nonzero singular value µ̃2 is at most min(B +C, |µ̃3 |).
Substituting (r − 2)(B + C) − µ̃3 = µ̃1 + µ̃2 from the trace identity µ̃1 + µ̃2 + µ̃3 = (r − 2)(B + C)
yields (8).
Proof of Theorem 1.2. Part (a) is Lemma 3.1(a). For part (b), fix r ≥ 3 and set A = B + C, so
N = r(B + C) and ε := B/N ∈ (0, 1/r). Normalizing µi (ε) := µ̃i /N divides (7) by N 3 , yielding
the smooth family of monic cubics
r−2 2
r−1 r−1
(r − 1)(r − 2)
Pε (λ) := λ −
ε(1 − rε).
λ + − 2 +
ε λ+
r
r
r
r2


3


At ε = 0, P0 (λ) = λ λ − r−1
r


λ + 1r


(9)

has three simple roots µ1 (0) = r−1
r , µ2 (0) = 0, and

µ3 (0) = − 1r . Since µ2 (ε) → 0 while |µ3 (ε)| → 1/r = (B + C)/N , for all sufficiently small ε > 0 we
have µ2 (ε) < min(1/r, |µ3 (ε)|), so equality holds in Lemma 3.1(c): ∥Gr (A, B, C)∥[r] /N = 2µ1 (ε)+
µ2 (ε). Implicit differentiation of Pε (µi (ε)) = 0 at ε = 0 gives µ′i (0) = −(∂ε P0 )(µi (0))/P0′ (µi (0)),
where
(∂ε P0 )(λ) =

(r − 1)(r − 2)
r−1
λ+
,
r
r2

P0′ (λ) = 3λ2 −

2(r − 2)
r−1
λ− 2 .
r
r

(r−1)(2r−3)
r−1
r−1
′ r−1
Evaluating at λ = r−1
, hence µ′1 (0) = − 2r−3
r yields P0 ( r ) = r and (∂ε P0 )( r ) =
r .
r2
(r−1)(r−2)
r−1
′
′
Evaluating at λ = 0 yields P0 (0) = − r2 and (∂ε P0 )(0) =
, hence µ2 (0) = r − 2.
r2
Combining both derivatives gives


d
2(2r − 3)
r2 − 6r + 6
2µ1 (ε) + µ2 (ε) = −
+ (r − 2) =
,
dε ε=0
r
r

which proves (3). Notice that r2 −6r+6 equals −3 at r = 3, −2 at r = 4, and (r−5)2 +4(r−5)+1 ≥
1 for every r ≥ 5.
For part (c), fix any r ≥ 5 and choose (A, B, C) = (20r, 1, 20r −1), so B +C = 20r, Nr = 20r2 ,
1
and ε = 20r
2 in (9). Write P (λ) := P1/(20r 2 ) (λ) and define the two rational test points
λ∗1 (r) :=

160r3 − 161r2 − 10r + 18
,
160r3

λ∗2 (r) :=

r2 + 2r − 6
.
40r3

Direct expansion gives the exact identity
160r
2λ∗1 (r) + λ∗2 (r) =

3 − 159r 2 − 6r + 6

80r3

1
=2 1−
r


+

r2 − 6r + 6
.
80r3

(10)

Set t := r − 5 ≥ 0. We verify four exact polynomial identities whose shifted coefficients in t are
all strictly positive integers:
1. r2 + 2r − 6 = t2 + 12t + 29 > 0, whence λ∗2 (r) > 0.
2. 160r3 (λ∗1 (r) − λ∗2 (r)) = 160r3 − 165r2 − 18r + 42 = 160t3 + 2235t2 + 10332t + 15827 > 0,
whence λ∗2 (r) < λ∗1 (r).
10


3. Clearing denominators by 4096000r9 = (160r3 )3 gives
−4096000r9 P (λ∗1 (r)) = 25600r8 − 179520r7 + 312481r6 − 190050r5 + 110326r4
− 138320r3 + 47412r2 + 9720r − 5832
= 25600t8 + 844480t7 + 11949281t6 + 94136380t5 + 447139451t4
+ 1288758200t3 + 2125468387t2 + 1675385340t + 316501193 > 0,
whence P (λ∗1 (r)) < 0.
4. Clearing denominators by 64000r9 = (40r3 )3 gives
64000r9 P (λ∗2 (r)) = 1560r7 − 11359r6 + 20406r5 − 10246r4
− 2944r3 + 2916r2 + 216r − 216
= 1560t7 + 43241t6 + 498636t5 + 3065279t4 + 10621136t3
+ 19813731t2 + 16098076t + 1461389 > 0,
whence P (λ∗2 (r)) > 0.
Since P is a monic cubic with P (−∞) = −∞, P (0) > 0, P (λ∗2 (r)) > 0, P (λ∗1 (r)) < 0, and
P (+∞) = +∞, the Intermediate Value Theorem locates all three roots strictly as
µ3 < 0 < λ∗2 (r) < µ2 < λ∗1 (r) < µ1 .
By Lemma 3.1(c) and (10),
∥Gr (20r, 1, 20r − 1)∥[r]
1
≥ 2µ1 + µ2 > 2λ∗1 (r) + λ∗2 (r) = 2 1 −
Nr
r


+

r2 − 6r + 6
.
80r3

For every q ≥ 1, the blowup G = Gr (20r, 1, 20r − 1) ⊗ Jq of order n = 20r2 q preserves χ = ω = r
and scales the Ky Fan r-norm by q, proving (4).
For part (d), take r = 5 and (A, B, C) = (14, 1, 16), so N = 82 and (7) gives Pe82 (x) =
3
x −51x2 −896x+2688. Exact rational evaluation gives Pe82 (0) = 2688 > 0, Pe82 (26273/10000) > 0,
and Pe82 (64287/1000) < 0, whence µ̃2 > 26273/10000 and µ̃1 > 64287/1000. By Lemma 3.1(c),
∥G5 (14, 1, 16)∥[5] ≥ 2µ̃1 + µ̃2 > 2 ·

64287 26273
1312013
8
+
=
= 131.2013 > 131.2 = · 82.
1000
10000
10000
5

For T (82, 5) (two parts of size 17 and three of size 16), the nonzero
eigenvalues are −17
√
49± 6753
(multiplicity 1), −16 (multiplicity 2), and the two opposite-sign roots
of λ2 −49λ−1088 =
2
√
0, giving ∥T (82, 5)∥[5] = 49 + 6753 < 131.2 since 6753 < 6756.84 = (82.2)2 . Together with
Theorem 1.1 and Corollary 3.31 of [15], this establishes the exact asymptotic threshold between
r = 4 and r = 5.

4

√
Proof of Theorem 1.4: RSHCD Attainment and 12 r Asymptotics

Proof of Theorem 1.4. Part (a). Let F be any nonempty graph class closed under balanced
blowups H 7→ H ⊗ Jb (b ≥ 1) and adding isolated vertices H 7→ H ∪ Ks (s ≥ 0). Both
Fpart = {G : χ(G) ≤ r} and FTur = {G : Kr+1 ̸⊆ G} have these closure properties. Set
√
MF (n) := max{∥G∥[r] : G ∈ F, |V (G)| = n} and LF := supH∈F ∥H∥[r] /|V (H)| ≤ 1+2 r .
Clearly lim supn→∞ MF (n)/n ≤ LF . Conversely, given δ > 0, choose H ∈ F of order p with

11


∥H∥[r] /p > LF − δ. For any n ≥ p, write n = bp + s (0 ≤ s < p) and set Gn := (H ⊗ Jb ) ∪ Ks ∈ F.
Since A(H ⊗ Jb ) = A(H) ⊗ Jb scales all nonzero eigenvalues by b, ∥Gn ∥[r] = b∥H∥[r] , whence
b∥H∥[r]
∥H∥[r]
MF (n)
s
1−
≥
=
n
n
p
n


p
> (LF − δ) 1 −
.
n


Letting n → ∞ and δ → 0+ proves limn→∞ MF (n)/n = LF , establishing the existence of αrpart
and αrTur .
For αrchrom , note Mrchrom (n) ≤ Mrpart (n). Given H ∈ Fpart of order p and any n ≥ p + r, write
n − r = bp + s (0 ≤ s < p) and set G∗n := (H ⊗ Jb ) ∪ Kr ∪ Ks . Then |V (G∗n )| = n, χ(G∗n ) =
chrom
∥H∥
max(χ(H), χ(Kr )) = r, and ∥G∗n ∥[r] ≥ ∥H ⊗ Jb ∥[r] = b∥H∥[r] , giving Mr n (n) ≥ p [r] (1 − p+r
n ).
√

Thus αrchrom = αrpart ≤ αrTur ≤ 1+2 r .
Part (b). Suppose r = 4s2 admits a regular symmetric Hadamard matrix Mr with diagonal
√
+Ir , constant row sum − r, and Mr2 = rIr (the RSHCD characterization of Koolen and
Moulton [9] and Haemers [7]). Then Ar := 12 (Jr − Mr ) is the adjacency matrix of a simple
√

√

regular graph of order r and degree r+2 r . On 1, Ar 1 = r+2 r 1; on 1⊥ , Ar = − 12 Mr has all r − 1
eigenvalues of magnitude

√

r
2 . Thus

√
√
√
r
r+ r
1+ r
∥Ar ∥[r] = ∥Ar ∥∗ =
+ (r − 1)
=
r.
2
2
2
Because Ar has order r, it is trivially r-partite and Kr+1 -free (assigning a distinct color to each
vertex). Hence for every n divisible by r, the blowup G = Ar ⊗ Jn/r is r-partite, Kr+1 -free, and
√

√

attains ∥G∥[r] = 1+2 r n. Part (a) then implies αrchrom = αrpart = αrTur = 1+2 r .
For completeness, we recall two classical sources of such RSHCD orders [7]. First, r = 36
is realized by the strongly regular graph srg(36, 21, 12, 12) (complement of srg(36, 14, 4, 6)),
k
with spectrum 211 , (±3)35 and energy 126 = 1+6
2 · 36. Second, every r = 4 (k ≥ 1) is
constructed self-containedly by taking H4 := 2I4 − J4 (diagonal +1, row sum −2, H42 = 4I4 ) and
M16 := 2A(Cl) + 2I16 − J16 , where Cl is the 16-vertex Clebsch Cayley graph on F42 generated
by S = {e1 , e2 , e3 , e4 , 1}. On characters χa (x) = (−1)a·x of Hamming weight w = wt(a),
λa (Cl) = (4−2w)+(−1)w ∈ {51 , 110 , (−3)5 }, so M16 has diagonal +1, row sum −4, and eigenvalues
⊗k
2 = 16I ). Setting M
±4 (whence M16
for odd k and M4k := M16 ⊗ (−H4 )⊗(k−2)
16
4k := H4
for even k yields an RSHCD of the required type for every k ≥ 1 (and by [7], negative-type
RSHCDs exist for many additional orders 4s2 , including infinite families derived from graphical
and Bush-type Hadamard constructions).
Part (c). First, for any r ≥ 4, setting k := ⌊log4 r⌋ ≥ 1 yields an RSHCD order p :=
k
4 ≤ r < 4k+1 ; since the order-p graph
Ap of part (b) satisfies χ(Ap ) ≤ p ≤ r, part (a) gives
√
k

√

αrchrom ≥ ∥Ap ∥[r] /p = ∥Ap ∥[p] /p = 1+ 2 4 > 12 + 4r . Next, let q ≡ 1 (mod 4) be a prime power

with q ≤ r, and let Pq be the Paley graph on Fq . Its eigenvalues are q−1
2 (multiplicity 1),
(multiplicity q−1
2 ), and −

√

q+1
(multiplicity q−1
2
2 ), so

q−1 q−1
∥Pq ∥[r] = ∥Pq ∥[q] =
+
2
2

√

q−1
+
2

√

q+1
2


=

√

q−1
2

q−1
√
(1 + q).
2
√
1+ q

Because |V (Pq )| = q ≤ r, we have χ(Pq ) ≤ r, so part (a) gives αrchrom ≥ (1 − 1/q) 2 . For the
x
asymptotic limit, the Prime Number Theorem for arithmetic progressions (π(x; 4, 1) ∼ 2 log
x)
guarantees that for every δ ∈ (0, 1) and all sufficiently large r, there exists a prime q ≡ 1 (mod 4)
in [(1 − δ)r, r], whence
√
αrchrom
1−δ
lim inf √
≥
.
r→∞
r
2
√
√
√
Letting δ → 0+ and combining with αrTur ≤ 1+2 r gives limr→∞ αrchrom / r = limr→∞ αrTur / r =
1
2.
12


5

Proof of Theorem 1.5: Edge-Count Bounds and Obstructions
(Problem 3.32)

To handle connected Kr+1 -free graphs uniformly across all edge counts m, we record a short
perturbation lemma.
Lemma 5.1 (Bridge and Pendant-Star Connectivity Padding). Let G0 be a graph with c ≥ 1
connected components and m0 edges, and let m ≥ m0 + c − 1. Form a connected graph G of size
m by adding c − 1 bridge edges linking the c components into a tree of components, together with
s := m − m0 − (c − 1) ≥ 0 pendant edges incident to a single vertex. Then:
(a) Adding bridges and pendant edges creates no new cycles, so ω(G) = max(ω(G0 ), 2) and
χ(G) = max(χ(G0 ), 2).
p
√
(b) For every integer r ≥ 1, ∥G∥[r] ≥ ∥G0 ∥[r] − 2r(c − 1) − 2 s.
Proof. Part (a) is immediate because bridges and pendant edges lie in no cycle. For (b), write
A(G) = A(G0 ) + A(B) + A(S), where B consists of the c − 1 bridge edges and S ∼
= K1,s is the
pendant star (padded with isolated vertices to the same vertex set). Since ∥ · ∥[r] is a norm,
the reverse triangle inequality gives ∥G∥[r] ≥ ∥G0 ∥[r] − ∥B∥[r] − ∥S∥[r] . By Cauchy-Schwarz,
p
√ √
√
∥B∥[r] ≤ 2r(c − 1), while K1,s has nonzero singular values s, s and hence ∥S∥[r] ≤ 2 s.
Proof of Theorem 1.5. Part (a). For
graph G of√size m (without assuming Kr+1 -freeness),
p every
P
Cauchy-Schwarz yields ∥G∥[r] ≤ r ri=1 σi (G)2 ≤ 2rm. Now let r = 2k ≥ 2 be even and
p
m ≥ 1. Set t := ⌊ m/k⌋ ≥ 0 and s := m − kt2 ≥ 0, and form the bipartite (Kr+1 -free) graph
G := kKt,t ∪ sK2 of size m.
• If m = kt2 (s √
= 0), then kKt,t has 2k = r nonzero singular values equal to t, giving
∥G∥[r] = 2kt = 2rm.
√
p
• If t ≥ 1, then t > m/k − 1 and ∥G∥[r] ≥ 2kt > 2rm − r.
√
√
• If t = 0, then 1 ≤ m ≤ k − 1, so 2rm − r = 4km − 2k < 0 < 2m = ∥mK2 ∥[r] .
For connected bipartite graphs with m ≥ 2k − 1, set tc := ⌊ (m − k + 1)/k⌋ ≥ 1 (so m0 = kt2c ≤
√
m − k + 1), apply Lemma 5.1 to G0 = kKtc ,tc (c = k, s = m − m0 − (k − 1)√= O( m)), and
obtain a connected bipartite graph G of size m with ∥G∥[r] ≥ 2ktc − O(m1/4 ) = 2rm − O(m1/4 ).
√
√
√
Dividing by m yields limm→∞ frconn (m)/ m = 2r.
2
Part (b). First fix an odd integer r = 2k + 1 ≥ 5, so 2k = r − 1, and set Γ := r(r 2−1) . For any
integer q ≥ 1, set t := rq and form G0 := kKt,t ∪ T (rq, r), which is r-partite (hence Kr+1 -free)
with c = k + 1 components and exact edge count
p

m0 = kt2 +

r(r − 1) 2
q =
2


r − 1 2 r(r − 1) 2 r(r2 − 1) 2
r +
q =
q = Γq 2 .
2
2
2


Selecting the 2k singular values equal to t = rq from kKt,t together with the principal eigenvalue
λ1 (T (rq, r)) = (r − 1)q gives
s

∥G0 ∥[r] ≥ 2k(rq) + (r − 1)q = (r − 1)(r + 1)q = (r − 1)q =
2

2(r2 − 1) √
m0 =
r

r

2r −

2√
m0 .
r

Now for any integer m ≥ Γ + k, set q := ⌊ (m − k)/Γ⌋ ≥ 1 and t := rq. Then m0 = Γq 2 ≤ m − k
√
with s := m − m0 − k = O( m). Applying Lemma 5.1 to G0 = kKrq,rq ∪ T (rq, r) produces a
connected r-partite (Kr+1 -free) graph G of size m satisfying
p

∥G∥[r] ≥ (r − 1)q −
2

√

√
2rk − 2 s =
13

r

2r −

2√
m − O(m1/4 ),
r


proving (5). For every odd r ≥ 5, 2r − 2/r > 2(r − 1) > 8(1 − 1/r), strictly beating both r
disjoint Turán copies and a single Turán graph.
At r = 3, let H8 be the 8-vertex, 15-edge graph on {0, 1, . . . , 7} with edge set
E(H8 ) = {02, 03, 06, 07, 12, 13, 14, 25, 26, 35, 36, 46, 47, 56, 57}.
Direct inspection of all 84 = 70 vertex 4-tuples confirms that H8 is K4 -free (with ω(H8 ) = 3)
and connected. Its characteristic polynomial factors over Z[x] as


det(xI8 − A(H8 )) = x2 (x2 + 2x − 2)(x4 − 2x3 − 9x2 + 6x + 2).
√
Its three largest singular values
are σ1 ≈ 3.88497430, σ2 = 1 + 3 ≈ 2.73205081,
√
p and σ3 ≈
2.47788478, giving ∥H8 ∥[3] / 15 ≈ 2.34829564 > 2.34829. For any m ≥ 15, set u := ⌊ m/15⌋ ≥ 1.
The blowup G0 := H8 ⊗ Ju is connected and K4 -free with m0 = 15u2 ≤ m edges, s := m − 15u2 =
√
O( m), and ∥G0 ∥[3] = u∥H8 ∥[3] . Applying Lemma 5.1 with c = 1 (attaching s pendant edges to
a single vertex of G0 ) yields a connected K4 -free graph G of size m with
√
∥H8 ∥[3] √
∥G∥[3] ≥ u∥H8 ∥[3] − 2 s = √
m − O(m1/4 ),
15
proving
(6). The
identical
blowup-and-pendant-star argument applied to C5 (eigenvalues
√
√
√
√
√
5−1
5+1
5+1
,
,
−
,
−
2, 5−1
,
∥C5 ∥[3] = 3 + 5, 5 edges) gives the triangle-free connected
2
2
2
2
√ √
√
√
lower bound (3 + 5)/ 5 ≈ 2.34164 > 4/ 3 (since (18 5)2 = 1620 > 1444 = 382 ).
√
Part (c). Let G be any graph with m ≥ 1 edges, and normalize αi := λi (G)/ m so
Pn
that i=1 αi2 = 2. Let S ⊂ {1, . . . , n} be the 3 indices attaining σ1 , σ2 , σ3 , write (a, b, c) =
√
P
2
2
2
2
(|αi1 |, |αi2 |, |αi3 |) with a = λ1 (G)/ m > 0, and let d := j ∈S
/ αj ∈ [0, 2], so a + b + c = 2 − d.
By the ℓ3 to ℓ2 norm comparison,
3/2


X
j ∈S
/

αj3 ≤

X

|αj |3 ≤ 

j ∈S
/

X

αj2 

= d3/2 .

(11)

j ∈S
/

Signature (+, −, −): Suppose the three selected eigenvalues are +a, −b, −c. Let t(G) denote
P
the number of triangles in G. Since ni=1 λi (G)3 = Tr(A(G)3 ) = 6t(G) ≥ 0 (valid for every
graph, without assuming K4 -freeness), (11) gives
(12)

a3 − b3 − c3 ≥ −d3/2 .
If d ≥ 1/20, then Cauchy-Schwarz yields
a+b+c≤

s 

1
3 2−
20


=

r

117
61
< ,
20
25

as 117 · 625 = 73125 < 74420 = 3721 · 20. Assume therefore 0 ≤ d < 1/20, and suppose for
contradiction that s := a + b + c > 61/25. By Cauchy-Schwarz, a2 + (s − a)2 /2 ≤ a2 + b2 + c2 =
2 − d ≤ 2, which simplifies to 3a2 − 2sa + (s2 − 4) ≤ 0. Hence
√
s + 12 − 2s2
a≤
.
3
√
√
√ √
2
Define f (u) := (u + 12 − 2u2 )/3 on [ 2,√ 6]. Since f ′ (u) = (1 − 2u/ 12√− 2u
√ )/3 is negative
2
2
precisely when 4u > 12 − 2up (i.e., u > √
2), f is strictly decreasing
on√[ √
2, 6]. By Cauchy√
Schwarz, s = a + b + c ≤ 3(2 − d) ≤ 6, so s ∈ (61/25, 6] ⊂ [ 2, 6] lies inside the
domain of f and we obtain a ≤ f (61/25). Since 12 − 2(61/25)2 = 58/625 < (61/200)2 (as
58 · 40000 = 2320000 < 2325625 = 3721 · 625), we get
a<

61/25 + 61/200
183
=
,
3
200

b+c=s−a>
14

61 183
61
−
= .
25 200
40


By convexity of u 7→ u3 on [0, ∞), b3 + c3 ≥ 14 (b + c)3 > 41 (61/40)3 = 28372625
32000000 , whereas
a3 < (183/200)3 = 24513948
.
Thus
32000000
b3 + c3 − a3 >


3858677
,
32000000

2

1
3858677
> 8000
and squaring confirms 32000000
= (1/20)3 > d3 , contradicting (12). Hence ∥G∥[3] ≤
√
61
25 m.
Signature (+, +, +): Suppose now that G is K4 -free and the three selected eigenvalues are
+a, +b, +c. By Eckhoff’s sharp triangle bound for K4 -free graphs [3] (generalized to all
√ Kr+1 -free
P
flag complexes by Frohmader [4]), t(G) ≤ (m/3)3/2 , so ni=1 αi3 = 6t(G)/m3/2 ≤ 2/ 3. By (11)
and the ℓ3 to ℓ2 power-mean inequality on three variables,

(a2 + b2 + c2 )3/2
2
(2 − d)3/2
√
√
=
≤ a3 + b3 + c3 ≤ √ + d3/2 ,
3
3
3
√
equivalently (2 − d)√3/2√− 3 d3/2 ≤ 2. The left-hand side is strictly decreasing on [0, 2], and at
√
√
√
3
d = 1/4 it equals 7 7−
> 2 because (7 7)2 = 343 > 259 + 32 3 = (16 + 3)2 (equivalent to
8
322 · 3 = 3072 < 7056 = 842 ). Therefore d > 1/4, and Cauchy-Schwarz yields
∥G∥[3] ≤

q

3(2 − d)m <

s 

1
3 2−
m=
4


√

21 √
m.
2

Open Problem 5.2. Determine whether sup{∥G∥[3] / |E(G)| : G is K4 -free, |E(G)| ≥ 1} is
√
√
strictly less than 6, and whether α5chrom < 1+2 5 . By Theorem 1.5(c), any sequence of K4 -free
√
graphs approaching 6m must eventually have top-three eigenvalue signature (+, +, −) with
vanishing spectral tail d → 0.
p

6

Computational and Formal Verification Summary

All exact algebraic identities, rational root brackets, finite matrix identities, and graph witnesses in this paper are independently verified in the public MIT repository https://github.
com/lluiseriksson/nikiforov-kyfan-turan-transition (baseline verified commit dc3fe75;
toolchain pins: Lean 4.36.0, Python 3.12, python-flint 0.9.0, sympy 1.14.0, mpmath
1.3.0, pytest 9.2.0):
1. Zero-float exact Q and FLINT-Arb verifier (verify/verify_zero_float.py): a
script checked by Python’s abstract syntax tree (ast) to contain zero floating-point literals,
zero float() calls, and zero floating-point library imports. It verifies every polynomial
identity in Theorems 1.1 and 1.2, certified 60-digit FLINT-Arb root enclosures for T (n, 3)
(n = 4, . . . , 12), G5 (14, 1, 16) (131.201491588 . . . > 131.2), and H8 (2.348295636 . . . >
2.341640786 . . .), exact integer matrix squares M42k = 4k I (k = 1, 2, 3) and Paley identities
(q ∈ {5, 13, 17, 29, 37}), and all rational inequalities of Theorem 1.5.
2. Independent 60-digit mpmath check (verify/hp_check.py): independently confirms
all root brackets, asymptotic gaps, and edge-count bounds at 60-digit precision.
3. Adversarial pytest -W error suite (tests/test_all.py): exhaustively verifies all K4 free and K5 -free graphs of order n ≤ 7, builds the full 82 × 82 adjacency matrix of
G5 (14, 1, 16) and connected Kr+1 -free graphs for Theorem 1.5, and executes adversarial
negative controls (confirming r ∈ {2, 3, 4} fails the breakdown sign test, entry mutation
√
2 = 16I , and unrestricted K
breaks M16
16
120 ∪ K119,119 exceeds 2.44 m).
15


4. Lean 4.36.0 Init-only formalization (lean/NikiforovKyFan.lean): compiled with
-DwarningAsError=true and axioms strictly contained in {propext, Quot.sound}. Its
scope is explicitly the exact discrete and polynomial core: the universal ∀n algebraic
identities of Theorem 1.1, the universal ∀r ≥ 5 shifted-polynomial positivity certificates
of Theorem 1.2, the N = 82 rational cubic bracket, the finite Hadamard matrix identities
for H4 and M16 , and the rational inequalities of Theorem 1.5. The analytic and spectralgraph-theoretic steps (Rayleigh quotient, Turán’s theorem, Cauchy-Schwarz, Intermediate
Value Theorem, Eckhoff’s triangle bound, and the Prime Number Theorem for arithmetic
progressions) are proved in Sections 2 through 5.

References
[1] J. Breen, A. W. N. Riasanovsky, M. Tait, and J. Urschel, Maximum spread of graphs and
bipartite graphs, Commun. Amer. Math. Soc. 2 (2022), pp. 417 to 480.
[2] J. Ebrahimi B., B. Mohar, V. Nikiforov, and A. Sheikh Ahmady, On the sum of two largest
eigenvalues of a symmetric matrix, Linear Algebra Appl. 429 (2008), pp. 2781 to 2787.
[3] J. Eckhoff, The maximum number of triangles in a K4 -free graph, Discrete Math. 194 (1999),
pp. 95 to 106.
[4] A. Frohmader, Face vectors of flag complexes, Israel J. Math. 164 (2008), pp. 153 to 164.
[5] D. A. Gregory, D. Hershkowitz, and S. J. Kirkland, The spread of the spectrum of a graph,
Linear Algebra Appl. 332/334 (2001), pp. 23 to 35.
[6] I. Gutman, Hyperenergetic molecular graphs, J. Serb. Chem. Soc. 64 (1999), pp. 199 to 205.
[7] W. H. Haemers, Strongly regular graphs with maximal energy, Linear Algebra Appl. 429
(2008), pp. 2719 to 2723.
[8] Y. Hou and I. Gutman, Hyperenergetic line graphs, MATCH Commun. Math. Comput.
Chem. 43 (2001), pp. 29 to 39.
[9] J. H. Koolen and V. Moulton, Maximal energy graphs, Adv. Appl. Math. 26 (2001), pp. 47
to 52.
[10] J. H. Koolen and V. Moulton, Maximal energy bipartite graphs, Graphs Combin. 19 (2003),
pp. 131 to 135.
[11] X. Li, Y. Shi, and I. Gutman, Graph Energy, Springer, New York, 2012.
[12] Z. Lin, Extremal Ky Fan p-k norms of graphs, arXiv:2611.26648 (2026).
[13] B. Mohar, On the sum of k largest eigenvalues of graphs and symmetric matrices, J. Combin.
Theory Ser. B 99 (2009), pp. 306 to 313.
[14] V. Nikiforov, Extrema of graph eigenvalues, Linear Algebra Appl. 482 (2015), pp. 158 to 190.
[15] V. Nikiforov, Beyond graph energy: norms of graphs and matrices, Linear Algebra Appl.
506 (2016), pp. 82 to 138 (arXiv:1510.02850).
[16] Q. Tang, Y. Liu, and W. Wang, On a conjecture of Nikiforov concerning the minimal
p-energy of connected graphs, Linear Algebra Appl. 751 (2026), pp. 258 to 269.
[17] H. B. Walikar, H. S. Ramane, and P. R. Hampiholi, On the energy of a graph, in Graph
Connections (R. Balakrishnan, H. M. Mulder, and A. Vijayakumar, eds.), Allied Publishers,
New Delhi, 1999, pp. 120 to 123.
16
