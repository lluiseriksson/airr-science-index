# Exponential Improvement Over Lu and Zhao (2009) on Turan's Clique Problem pi(K_{r+1}^{(r)}) for Even r == 2 (mod 6) via a Mod-3 Handshaking Obstruction

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4VWV24SCDF84AVKX/](https://airr.science/papers/ARR-2026-4VWV24SCDF84AVKX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4VWV24SCDF84AVKX/ARR-2026-4VWV24SCDF84AVKX-v1.pdf](https://airr.science/papers/ARR-2026-4VWV24SCDF84AVKX/ARR-2026-4VWV24SCDF84AVKX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4VWV24SCDF84AVKX` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypergraph Turan density, Turan clique problem, flag algebras, covering codes, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.32/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264vwv24scdf84avkx.v1](https://n2t.net/ark:/77985/a1arr20264vwv24scdf84avkx.v1)

## How to Cite

> Lluis Eriksson (2026). Exponential Improvement Over Lu and Zhao (2009) on Turan's Clique Problem pi(K_{r+1}^{(r)}) for Even r == 2 (mod 6) via a Mod-3 Handshaking Obstruction. AIRR.SCIENCE, ARR-2026-4VWV24SCDF84AVKX (v1). https://airr.science/papers/ARR-2026-4VWV24SCDF84AVKX/

```bibtex
@article{arr_2026_4vwv24scdf84avkx,
  author  = {Lluis Eriksson},
  title   = {{Exponential Improvement Over Lu and Zhao (2009) on Turan's Clique Problem pi(K_{r+1}^{(r)}) for Even r == 2 (mod 6) via a Mod-3 Handshaking Obstruction}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4VWV24SCDF84AVKX (v1)},
  url     = {https://airr.science/papers/ARR-2026-4VWV24SCDF84AVKX/},
}
```

## Abstract

We prove a closed-form upper bound on the Turan density pi(K_{r+1}^{(r)}) that breaks Lu and Zhao's 17-year-old (2009) barrier across the entire infinite even-uniformity family r == 2 (mod 6), r >= 8. For every integer r >= 8 with r == 2 (mod 3) and every N >= r + 3, ex(N, K_{r+1}^{(r)}) / C(N, r) <= B(r) * (1 + alpha(r)/(N - r - 2) + (1 - alpha(r))/(N - r - 1)) <= ((N - r - 1)/(N - r - 2)) * B(r), where B(r) = 1 - 1/r - 2(r - 5)/(r(r + 3)(r^2 + 4r + 6)) and alpha(r) = 2r(r + 1)/((r + 3)(r^2 + 4r + 6)). Asymptotically, t(r+1, r) >= 1/r + 2/r^3 - O(r^{-4}), improving Lu and Zhao (2009) (whose fixed-p deficit scales as Theta(((p-1)!/2) r^{-2p+3}) for p = spf(r-1) >= 5) by factors of 2.88e5 at K_9^{(8)} (pi <= 327/374), 4.79e16 at K_{15}^{(14)} (pi <= 4750/5117), 2.43e29 at K_{21}^{(20)} (pi <= 8848/9315), 8.57e4 at K_{27}^{(26)} (pi <= 47484/49387), and 3.41e57 at K_{33}^{(32)} (pi <= 52349/54040), while quadrupling Lu and Zhao's best-case even-r leading constant (2/r^3 vs. 1/(2r^3)). Immediate corollaries yield new non-asymptotic lower bounds for single-insertion covering codes (Pikhurko-Verbitsky-Zhukovskii, IEEE TIT 2025) and [N, N-r-1] MDS stopping redundancy (Han-Siegel, 2007). The universal algebraic identities, finite codegree-vector mod-3 obstruction, diagonal convexity, algebraic finite-N reduction, and all 5 Table 1 landmarks are formalized in zero-dependency Lean 4.31.0 (0 sorry, standard axioms only), accompanied by two independent AST-audited zero-float Python verifiers (v1.0.1, commit fac2127f6d6c2130e56c4ca516a75fb018f9b17f).

## Full Text

Exponential Improvement Over Lu and Zhao (2009)
on Turán’s Clique Problem π(K(r)
r+1) for Even r ≡2
(mod 6) via a Mod-3 Handshaking Obstruction
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 4, 2026
Abstract
Determining the Turán density π(K(r)
r+1) of the complete r-uniform hypergraph on r + 1
vertices is one of the oldest open problems in extremal combinatorics, posed by Turán in 1941.
For even uniformities r ≥4, the classical upper bound π(K(r)
r+1) ≤1−1/r of Sidorenko (1982)
and de Caen (1983) was first improved by Lu and Zhao (2009), who obtained a deficit below
1 −1/r of order Θ
 (p−1)!
2
r−2p+3
for fixed p = spf(r −1) ≥5 (the smallest prime factor of
r −1)—super-exponentially small whenever r −1 is prime. Here we prove a closed-form
upper bound that breaks this 17-year barrier across the entire infinite even-uniformity family
r ≡2 (mod 6) (r ≥8). Specifically, for every integer r ≥8 with r ≡2 (mod 3) and every
N ≥r + 3,
ex(N, K(r)
r+1)
N
r

≤B(r)

1 +
α(r)
N −r −2 + 1 −α(r)
N −r −1

≤N −r −1
N −r −2 B(r),
where
B(r) := 1 −1
r −
2(r −5)
r(r + 3)(r2 + 4r + 6),
α(r) :=
2r(r + 1)
(r + 3)(r2 + 4r + 6).
As N →∞, this gives π(K(r)
r+1) ≤B(r) and complementary Turán density t(r + 1, r) ≥
1
r + 2
r3 −O(r−4) for every even r ≡2 (mod 6) (r ≥8), improving Lu and Zhao (2009) by
factors of 2.88×105 at K(8)
9
(π ≤327/374), 4.79×1016 at K(14)
15
(π ≤4750/5117), 2.43×1029
at K(20)
21
(π ≤8848/9315), 8.57 × 104 at K(26)
27
(π ≤47484/49387), and 3.41 × 1057 at K(32)
33
(π ≤52349/54040), while quadrupling even Lu and Zhao’s best-case even-r leading constant
(2/r3 vs. 1/(2r3) at r ≡4 (mod 6)). The proof couples (r + 1, r + 2) and (r, r + 1) flag-
algebra sum-of-squares blocks at local order N = r + 3 so that the vertex-degree quadratic
P
v d(v)2 cancels identically in the complement 3-graph GW , leaving a pure pair-codegree
inequality driven by the mod-3 Handshaking obstruction 3 | P
p c(p) on
r+3
2

≡1 (mod 3)
pairs. Immediate corollaries yield new non-asymptotic lower bounds for single-insertion
covering codes (via Pikhurko–Verbitsky–Zhukovskii, 2025) and [N, N −r −1] MDS stopping
redundancy (via Han–Siegel, 2007). The universal algebraic identities, finite codegree-vector
mod-3 obstruction, diagonal convexity bounds, algebraic finite-N reduction, and all five
landmark bounds are formalized in zero-dependency Lean 4.31.0 (zero sorry, standard
axioms only), accompanied by two independent AST-audited zero-float Python verifiers.
1
Introduction
Let K(r)
r+1 denote the complete r-uniform hypergraph on r + 1 vertices, and let ex(N, K(r)
r+1) be
the maximum number of edges in a K(r)
r+1-free r-uniform hypergraph on N vertices. Determining
1
AIRR.SCIENCE  ·  ARR-2026-4VWV24SCDF84AVKX v1  [Combinatorics]  4 Dec 2026


the Turán density
π(K(r)
r+1) := lim
N→∞
ex(N, K(r)
r+1)
N
r

,
t(r + 1, r) := 1 −π(K(r)
r+1)
has been open for every r ≥3 since Turán [13, 14] (see the surveys [11, 6]). The classical upper
bound
π(K(r)
r+1) ≤1 −1
r
⇐⇒
t(r + 1, r) ≥1
r
(1)
was proved independently by Sidorenko [10] and de Caen [2].
Subsequent progress on (1) split sharply by the parity of r:
• For odd r ≥3, Chung and Lu [1] exploited the parity obstruction at local order N = r + 2
(where the complement 2-graph on r + 2 odd vertices cannot be r-regular) to achieve an
Ω(1/r2) deficit below 1 −1/r (refined at r = 5 by a recent N = 7 flag-algebra certificate [4],
and extended across an infinite two-parameter sub-clique cone Hr
k in [3]).
• For even r ≥4, no 2-graph Handshaking obstruction exists at N = r + 2 because (r + 2)r is
even. The only general improvement over (1) for even r ≥6 has stood for 17 years: Lu and
Zhao [7] proved an exact structural theorem for r-graphs in which every (r + 1)-set spans 1
or r + 1 edges, deducing for every even r ≥4 with p := spf(r −1) (the smallest prime factor
of r −1) that
π(K(r)
r+1) ≤1 −1
r −δLZ(r),
δLZ(r) :=
1 −r−(p−1)(r −1)2
2rp
r+p
p−1
 +
r+1
2
 .
(2)
When r ≡4 (mod 6) (so p = 3), δLZ(r) =
1
2r3 −O(r−4). However, whenever r ≡0, 2 (mod 6),
p ≥5 and for fixed p ≥5 we have δLZ(r) = Θ
 (p−1)!
2
r−2p+3 (and super-exponentially smaller
whenever p = r−1 is prime): for instance δLZ(8) ≈2.32×10−9 (p = 7), δLZ(14) ≈6.12×10−21
(p = 13), and δLZ(20) ≈5.52 × 10−34 (p = 19). Moreover, computer-assisted flag-algebra SDP
solvers [9] cannot reach r ≥6 at N = r + 3 because the number of complement 3-graphs on
r + 3 ≥9 vertices exceeds 2(9
3) = 284.
Our contribution.
Passing from complement 2-graphs at N = r + 2 to complement 3-graphs
at N = r + 3, we discover a closed-form three-block flag-algebra sum-of-squares certificate
in which the vertex-degree quadratic S2,d = P
v d(v)2 cancels identically, reducing the local
inequality purely to the pair-codegree quadratic S2,c = P
p c(p)2 and the total codegree sum
3E = P
p c(p). Because every pair p ∈
W
2
 has codegree c(p) ≤r in a K(r)
r+1-free r-graph and
r+3
2
r ≡2 (mod 3) whenever r ≡2 (mod 3), the 3-uniform Handshaking divisibility 3 | P
p c(p)
forbids the top two sums 3E ∈{
r+3
2
r −1,
r+3
2
r} simultaneously! This forces a strict universal
Θ(2/r3) drop below 1 −1/r for every r ≡2 (mod 3) with r ≥8—breaking Lu and Zhao’s 2009
bound by up to 1057× (and unboundedly for prime r −1 ≡1 (mod 6)) across the entire infinite
even-uniformity family r ≡2 (mod 6).
Theorem 1 (Mod-3 Handshaking Upper Bound for π(K(r)
r+1)). Let r ≥8 be any integer satisfying
r ≡2 (mod 3), and define the exact rational constants
B(r) := 1 −1
r −
2(r −5)
r(r + 3)(r2 + 4r + 6) = (r + 1)(r3 + 5r2 + 6r −8)
r(r + 3)(r2 + 4r + 6)
,
α(r) :=
2r(r + 1)
(r + 3)(r2 + 4r + 6).
(3)
2


8
14
20
26
32
Even uniformity r ≡2 (mod 6)
10−68
10−60
10−52
10−44
10−36
10−28
10−20
10−12
10−4
Deficit δ(r) below 1 −1/r (log scale)
2.88 × 105 ×
4.79 × 1016 ×
2.43 × 1029 ×
8.57 × 104 ×  (p = 5)
3.41 × 1057 ×
(a) Deficit δ(r) = (1 −1/r) −U(r) Below de Caen (1983)
Theorem 1 (r ≡2 (mod 6)): ∼2/r3
Lu--Zhao best case (r ≡4 (mod 6), p = 3): ∼1/(2r3)
Lu--Zhao (2009) on r ≡2 (mod 6) (p = spf(r−1))
103
104
Number of vertices N (log scale)
0.87425
0.87450
0.87475
0.87500
0.87525
0.87550
0.87575
0.87600
Upper bound on ex(N, K(8)
9 )/(N
8)
Crossover N = 1319
(b) Non-Asymptotic Finite-N Envelope for K(8)
9  (r = 8)
de Caen (1983) & Lu--Zhao (2009): 0.87500000
Single-term envelope N −9
N −10 ⋅327
374
Two-term envelope (Theorem 1)
Asymptotic limit B(8) = 327/374 ≈0.874332
Figure 1: (a) Deficit δ(r) = (1 −1/r) −U(r) below the de Caen / Sidorenko baseline (1) across
even uniformities r ≡2 (mod 6) (r = 8, 14, 20, 26, 32): Theorem 1 achieves ∼2/r3, beating
Lu and Zhao (2009) (2) by 8.57 × 104× to 3.41 × 1057× and quadrupling even Lu and Zhao’s
best-case p = 3 (r ≡4 (mod 6)) curve ∼1/(2r3). (b) Non-asymptotic two-term and single-term
finite-N envelopes (4) for K(8)
9
(r = 8), crossing below 7/8 at N0 = 1,319 and converging to
B(8) = 327/374 ≈0.874332.
Then for every integer N ≥r + 3 and every K(r)
r+1-free r-uniform hypergraph H on N vertices,
|E(H)|
N
r

≤B(r)

1 +
α(r)
N −r −2 + 1 −α(r)
N −r −1

≤N −r −1
N −r −2 B(r).
(4)
In particular, letting N →∞,
π(K(r)
r+1) ≤B(r),
t(r + 1, r) ≥1
r +
2(r −5)
r(r + 3)(r2 + 4r + 6) = 1
r + 2
r3 −O(r−4).
(5)
Remark 2 (Scope over Odd vs. Even Uniformities). Theorem 1 holds unconditionally for all
r ≡2 (mod 3), r ≥8. For odd r ≡5 (mod 6) (r = 11, 17, . . . ), Chung and Lu [1] already
obtain the asymptotically stronger Ω(1/r2) deficit below 1 −1/r. The new world records of
Theorem 1 therefore occur across the entire infinite even-uniformity congruence class r ≡2
(mod 6) (r = 8, 14, 20, 26, 32, . . . ), where p = spf(r −1) ≥5 and Theorem 1 beats (2) by at least
Ω(r4) everywhere (specifically ∼r4/6 at p = 5, i.e., r ≡26 (mod 30)) and super-exponentially
whenever r −1 is prime (Table 1, Figure 1). Remarkably, the leading constant 2/r3 for r ≡2
(mod 6) is also 4× larger than Lu and Zhao’s best-case even-r constant 1/(2r3) achieved at
r ≡4 (mod 6).
Corollary 3 (Finite-N Crossovers, Covering Codes, and MDS Stopping Redundancy). Let
r ≥8 satisfy r ≡2 (mod 3) and let P(r) := r3 + 5r2 + 6r −8.
1. Exact finite-N crossover below de Caen (1): For every integer N ≥r + 3 satisfying
2(r −5)(N −r −2) > (r + 1)P(r), we have
ex(N,K(r)
r+1)
(N
r)
< 1 −1
r (explicitly N ≥1,319 for
K(8)
9 , N ≥3,183 for K(14)
15 , N ≥7,101 for K(20)
21 , N ≥13,595 for K(26)
27 , and N ≥23,301 for
K(32)
33 ).
2. Single-insertion covering codes: By Pikhurko, Verbitsky, and Zhukovskii [8, Lemma 5
and Theorem 18], the minimum size S(n, r + 1, r) of a covering single-insertion code satisfies
S(n, r + 1, r)/nr ≥t(r + 1, r) for every alphabet size n ≥r + 1. Consequently, for every even
r ≡2 (mod 6) (r ≥8) and every n ≥r + 1,
S(n, r + 1, r)
nr
≥1 −B(r) = 1
r +
2(r −5)
r(r + 3)(r2 + 4r + 6)
3


Table 1: Exact landmark bounds from Theorem 1 for even uniformities r ≡2 (mod 6), compared
with Lu and Zhao (2009) (2) (p = spf(r −1)). Here t(r + 1, r) ≥1 −B(r) = 1/r + δ(r) also gives
an unconditional lower bound on optimal single-insertion covering code density S(n, r + 1, r)/nr
(Corollary 3), and N0 is the exact minimal vertex count at which the single-term envelope (4)
strictly beats 1 −1/r.
K(r)
r+1
p
B(r) (exact)
B(r) (dec.)
δ(r) (ours)
δLZ(r) [7]
Gain / N0
K(8)
9
7
327/374
0.87433155
1/1496 ≈6.68 × 10−4
2.32 × 10−9
2.88 × 105× (1,319)
K(14)
15
13
4750/5117
0.92827829
3/10234 ≈2.93 × 10−4
6.12 × 10−21
4.79 × 1016× (3,183)
K(20)
21
19
8848/9315
0.94986581
1/7452 ≈1.34 × 10−4
5.52 × 10−34
2.43 × 1029× (7,101)
K(26)
27
5
47484/49387
0.96146759
7/98774 ≈7.09 × 10−5
8.27 × 10−10
8.57 × 104× (13,595)
K(32)
33
31
52349/54040
0.96870836
9/216160 ≈4.16 × 10−5
1.22 × 10−62
3.41 × 1057× (23,301)
(e.g., S(n, 9, 8)/n8 ≥47/374 and S(n, 15, 14)/n14 ≥367/5117 for all n ≥r + 1).
3. MDS stopping redundancy: By Han and Siegel [5, Theorem 22] and Turán’s complementary
covering relation T(N, r + 1, r) =
N
r
 −ex(N, K(r)
r+1), any linear [N, N −r −1] MDS code
(minimum distance d = r + 2) over a sufficiently large field has stopping redundancy bounded
below by T(N, d −1, d −2) = T(N, r + 1, r) ≥
1 −N−r−1
N−r−2B(r)
N
r
 for every N ≥r + 3,
strictly exceeding ⌈1
r
N
r
⌉for all N ≥N0(r).
2
Proof of Theorem 1
Fix r ≥8 with r ≡2 (mod 3), set P(r) := r3 + 5r2 + 6r −8 > 0, Q(r) := r2 + 4r + 6 > 0,
B := B(r) =
(r+1)P(r)
r(r+3)Q(r), and α := α(r) =
2r(r+1)
(r+3)Q(r). Note that 1 −α = r3+5r2+16r+18
(r+3)Q(r)
> 0,
1
2 < B < 1 −1
r < 1, and define
gs := r3 + 5r2 + 6r + 18
3(r + 1)P(r)
> 0,
wb :=
2α
3r2(r + 1)B ,
ws := 1 −α
6r2B ,
wgs := gs
2 .
Let H = (V, E(H)) be any K(r)
r+1-free r-uniform hypergraph on N ≥r + 3 vertices with
eH := |E(H)|.
2.1
Complement 3-Graph Dictionary and Exact Averaging Identities
For every (r + 3)-vertex subset W ⊆V , define the complement 3-uniform hypergraph GW on
vertex set W by declaring a 3-subset T ∈
W
3
 to be an edge of GW if and only if W \ T ∈E(H).
Let E := |E(GW )| be the number of 3-edges of GW . For each vertex v ∈W, let d(v) :=
|{T ∈E(GW ) : v ∈T}| be its vertex degree; for each unordered pair p = {u, v} ∈
W
2
, let
c(p) := |{T ∈E(GW ) : p ⊆T}| be its pair codegree. Set
Npair :=
 
r + 3
2
!
,
S2,d :=
X
v∈W
d(v)2,
S2,c :=
X
p∈(W
2 )
c(p)2.
Two basic properties hold on every W ∈
 V
r+3
:
1. 3-Uniform Handshaking: P
p∈(W
2 ) c(p) = P
v∈W d(v) = 3E, so 3 | P
p∈(W
2 ) c(p).
2. Codegree Cap from K(r)
r+1-Freeness: For every pair p ∈
W
2
, the (r +1)-set W \p contains
at most r edges of H. Every triple T = p ∪{z} ∈E(GW ) corresponds bijectively to the
r-edge W \ (p ∪{z}) = (W \ p) \ {z} ∈E(H[W \ p]), so
0 ≤c(p) ≤r
for every p ∈
 
W
2
!
.
(6)
4


We now construct two global non-negative sums of squares on H: one rooted at (r + 1)-sets
R ∈
 V
r+1
 (the big-root (r + 1, r + 2) block Qb), and one rooted at r-sets S ∈
V
r
 (the small-root
(r, r + 1) blocks Qs and gs).
Big-root (r + 1, r + 2) block Qb.
For each R ∈
 V
r+1
 and x ∈V \ R, define the flag count
AR(x) :=


p ∈
R
2
 : (R \ p) ∪{x} ∈E(H)
	


 ∈
0, 1, . . . ,
r+1
2
	.
The global non-negative sum of squares splits into off-diagonal and diagonal parts:
Σtot
b
:= wb
X
R∈( V
r+1)

X
x∈V \R
r+1
2
B −AR(x)



2
= Σoff
b
+ Σdiag
b
≥0.
(7)
Small-root (r, r + 1) blocks Qs and gs.
For each S ∈
V
r
 and x ∈V \ S, define the subset
FS(x) := {z ∈S : (S \ {z}) ∪{x} ∈E(H)} ⊆S and its size aS(x) := |FS(x)| ∈{0, 1, . . . , r}.
Define the m = 0 (mean) and m = 1 (traceless harmonic) global sums of squares:
Σtot
s
:= ws
X
S∈(V
r)

X
x∈V \S
rB −aS(x)



2
= Σoff
s
+ Σdiag
s
≥0,
(8)
Σtot
gs := wgs
X
S∈(V
r)
X
z∈S

X
x∈V \S

1z∈FS(x) −aS(x)
r


2
= Σoff
gs + Σdiag
gs
≥0.
(9)
Lemma 4 (Exact Global-to-Local Averaging and S2,d-Cancellation). For every r-uniform
hypergraph H on N ≥r + 3 vertices,
 
N −r
3
!
eH + Σoff
b
+ (N −r −2)
Σoff
s
+ Σoff
gs
 −B
 
r + 3
3
! 
N
r + 3
!
=
1
3(r + 1)P(r)
X
W∈( V
r+3)
Lr
3E(GW ), S2,c(GW )
, (10)
where the cleared-denominator local excess polynomial is completely independent of S2,d(GW ):
Lr(M, S2,c) := (r3 + 5r2 + 6r −4)S2,c + 4M2 −r(r3 + 7r2 + 16r + 4)M.
(11)
Proof. Fix any W ∈
 V
r+3
 with complement 3-graph GW .
Big-root off-diagonal pairs: Every pair (R, {u, v}) with |R| = r + 1 and u ̸= v ∈V \ R
determines a unique (r + 3)-set W = R ∪{u, v}. For R = W \ {u, v} and p ∈
R
2
, (R \ p) ∪
{u} = W \ (p ∪{v}) ∈E(H)
⇐⇒
p ∪{v} ∈E(GW ). Thus AR(u) = d(v) −c(u, v) and
AR(v) = d(u) −c(u, v). Summing over all 2Npair ordered pairs (u, v) in W yields:
X
u̸=v∈W
1 = 2Npair,
X
u̸=v∈W
AR(u) + AR(v)
 = 2
X
{u,v}
d(u) + d(v) −2c(u, v)
 = 2(3rE),
X
u̸=v∈W
AR(u)AR(v) =
X
u̸=v
d(u)d(v) −c(u, v)(d(u) + d(v)) + c(u, v)2.
5


Using P
u̸=v d(u)d(v) = (3E)2 −S2,d and P
{u,v} c(u, v)(d(u) + d(v)) = P
u d(u) P
v̸=u c(u, v) =
P
u d(u) · 2d(u) = 2S2,d, we obtain P
u̸=v AR(u)AR(v) = 9E2 −5S2,d + 2S2,c. Multiplying by
wb =
2α
3r2(r+1)B gives the local big-root contribution:
Qb,loc(GW ) = αB
 
r + 3
3
!
−2αE +
4α
3r2(r + 1)B
9
2E2 −5
2S2,d + S2,c

.
Small-root off-diagonal pairs: Every triple (S, {u, v}) with |S| = r and u ̸= v ∈V \ S
is contained in exactly N −r −2 subsets W = S ∪{u, v, w} (w ∈V \ (S ∪{u, v})). Inside
a fixed W, writing T = {u, v, w} = W \ S and eT := 1T∈E(GW ), for any z ∈S we have
(S \ {z}) ∪{u} = W \ {v, w, z}, hence aS(u) = c(v, w) −eT , and similarly aS(v) = c(u, w) −eT
and aS(w) = c(u, v) −eT . Summing over all
r+3
3
 triples T ⊆W and all 6 ordered distinct pairs
(u, v) in T:
X
T
X
u̸=v∈T
1 = 6
 
r + 3
3
!
,
X
T
X
u̸=v∈T
aS(u) + aS(v)
 = 4
X
T
c(v, w) + c(u, w) + c(u, v) −3eT
 = 12rE,
X
T
X
u̸=v∈T
aS(u)aS(v) = 2
X
T
(c(v, w) −eT )(c(u, w) −eT ) + cyc.
 = 2(2S2,d + 3E −3S2,c),
where the last line uses P
w
P
{u,v} c(w, u)c(w, v) = 1
2
P
w((2d(w))2−P
x̸=w c(w, x)2) = 2S2,d−S2,c
and P
T eT (2(c(v, w) + c(u, w) + c(u, v)) −3) = 2S2,c −3E.
Likewise, |FS(u) ∩FS(v)| =
|{z ∈S : {v, w, z}, {u, w, z} ∈E(GW )}|, so each unordered pair {w, z} ∈
W
2
 contributes
2c(w, z)(c(w, z) −1) across all (T, u, v), giving P
T
P
u̸=v∈T |FS(u) ∩FS(v)| = 2(S2,c −3E).
Multiplying by ws = 1−α
6r2B and wgs = gs
2 produces:
Qs,loc(GW ) = (1 −α)B
 
r + 3
3
!
−2(1 −α)E + 1 −α
3r2B
2S2,d + 3E −3S2,c
,
gs,loc(GW ) = gs
r + 3
r
S2,c −r + 1
r
(3E) −2
rS2,d

.
Exact S2,d-cancellation: Adding E +Qb,loc +Qs,loc +gs,loc −B
r+3
3
, the constant term B
r+3
3

cancels identically, the linear terms combine as E −2αE −2(1 −α)E = −E, and multiplying by
3r(r + 1)P(r) makes the coefficient of S2,d vanish identically:
−20r + 2(r3 + 5r2 + 16r + 18) −2(r3 + 5r2 + 6r + 18) = 0.
Dividing out the common factor r yields Lr(3E, S2,c)/(3(r + 1)P(r)) identically. Summing over
all W ∈
 V
r+3
 and noting P
W E(GW ) =
N−r
3
eH completes the proof.
2.2
Step 1: Local Master Inequality via the Mod-3 Handshaking Obstruction
Lemma 5 (Local Non-Positivity). Let r ≥8 satisfy r ≡2 (mod 3), and let GW be any 3-graph
on r + 3 vertices satisfying 0 ≤c(p) ≤r for all p ∈
W
2
. Then Lr(3E(GW ), S2,c(GW )) ≤0.
Proof. Set M := 3E(GW ) = P
p∈(W
2 ) c(p) and Npair :=
r+3
2
. Because r ≥8, the coefficient of
S2,c in (11) is r3 + 5r2 + 6r −4 > 0, so Lr(M, S2,c) is strictly increasing in S2,c. For fixed sum
M of Npair integers c(p) ∈[0, r], convexity of x 7→x2 maximizes S2,c by pushing variables to the
boundary {0, r}. We split into two exhaustive cases:
Case 1: 0 ≤M ≤(Npair −1)r. Since c(p) ≤r for all p, we have S2,c = P
p c(p)2 ≤
r P
p c(p) = rM. Using 2(Npair −1) = r2 + 5r + 4, direct algebraic factorization gives
Lr(M, S2,c) ≤Lr(M, rM) = −2M
(r3 + 5r2 + 4r) −2M
 ≤0.
(12)
6


Case 2: (Npair −1)r < M ≤Npairr. Write M = (Npair −1)r + c0 with 1 ≤c0 ≤r. Here
is where the mod-3 Handshaking obstruction strikes: since r ≡2 (mod 3), we have r + 3 ≡2
(mod 3), r + 2 ≡1 (mod 3), and therefore Npair = (r+3)(r+2)
2
≡1 (mod 3), so
Npairr ≡2
(mod 3),
Npairr −1 ≡1
(mod 3).
Because M = 3E is divisible by 3, both c0 = r and c0 = r −1 are impossible!
Hence
1 ≤c0 ≤r −2. Moreover, for any Npair integers c(p) ∈[0, r] summing to (Npair −1)r + c0,
writing b(p) := r −c(p) ≥0 gives P
p b(p) = r −c0, so P
p b(p)2 ≤(r −c0)2 and hence
S2,c =
X
p
(r −b(p))2 = Npairr2 −2r(r −c0) +
X
p
b(p)2 ≤(Npair −1)r2 + c2
0.
Substituting this sharp bound into (11) yields the exact factorization
Lr(M, S2,c) ≤Lr
(Npair−1)r+c0, (Npair−1)r2+c2
0
 = −c0 r(r+2)(r+3)(r−2−c0) ≤0 (13)
for every 1 ≤c0 ≤r −2. This completes the proof.
Remark 6 (Sharpness and Necessity of r ≡2 (mod 3)). Equations (12) and (13) show that our
certificate achieves exact equality Lr = 0 on three codegree profiles: 3E = 0, 3E = (Npair −1)r
(with one zero pair and Npair −1 full pairs), and 3E = Npairr −2 (with c0 = r −2). Conversely, if
c0 = r−1 or c0 = r were admissible modulo 3, then (13) would evaluate to +r(r+2)(r+3)(r−1) >
0 and +2r2(r + 2)(r + 3) > 0 respectively, showing that the mod-3 congruence r ≡2 (mod 3) is
sharp for this ansatz.
2.3
Step 2: Exact Diagonal Convexity Bounds and Global Finite-N Deduction
Lemma 7 (Diagonal Upper Bounds). For every r ≥8 with r ≡2 (mod 3) and every N ≥r + 3,
Σdiag
b
≤αB (N −r)(N −r −1)
6
 
N
r
!
,
(14)
Σdiag
s
+ Σdiag
gs
≤(1 −α)B N −r
6
 
N
r
!
.
(15)
Proof. For the big-root diagonal, each of the (N −r −1)
 N
r+1
 = (N−r)(N−r−1)
r+1
N
r
 pairs (R, x)
contributes wb
r+1
2
B−AR(x)
2 with 0 ≤AR(x) ≤
r+1
2
. Because 2B−1 = r4+5r3+4r2−22r−16
r(r+3)Q(r)
>
0 for all r ≥5, we have
r+1
2
B
2
−
r+1
2
B −A
2
= A
2
r+1
2
B −A
 ≥0
for all 0 ≤A ≤
r+1
2
. Hence each term is bounded above by its value at A = 0, namely
wb
r+1
2
2B2 = α(r+1)B
6
. Multiplying by (N−r)(N−r−1)
r+1
N
r
 proves (14).
For the small-root diagonal, each of the (N −r)
N
r
 pairs (S, x) with a := aS(x) ∈{0, 1, . . . , r}
contributes δs(a) := ws(rB −a)2 + wgs(a −a2/r). Notice δs(0) = wsr2B2 = (1−α)B
6
. Clearing
denominators by r(r + 1)(r + 3)Q(r)P(r) > 0 gives
6 r(r + 1)(r + 3)Q(r)P(r)
δs(0) −δs(a)

= a

r7 + 10r6 + 55r5 + 166r4 + 208r3 −180r2 −652r −288 −10a r(r + 3)Q(r)

.
Since 10r(r + 3)Q(r) > 0, the inner linear factor is minimized on 0 ≤a ≤r at the endpoint
a = r, where it factors identically as
(r3 + 5r2 + 16r + 18)(r4 + 5r3 + 4r2 −22r −16) > 0
(∀r ≥5).
Therefore δs(a) ≤δs(0) = (1−α)B
6
for all 0 ≤a ≤r. Summing over all (N −r)
N
r
 pairs (S, x)
proves (15).
7


Proof of Theorem 1 and Corollary 3. Combining Lemma 4, Lemma 5, and the identities Σoff
b
=
Σtot
b
−Σdiag
b
≥−Σdiag
b
and Σoff
s
+ Σoff
gs ≥−(Σdiag
s
+ Σdiag
gs ) from (7)–(9), we obtain
 
N −r
3
!
eH ≤B
 
r + 3
3
! 
N
r + 3
!
+ Σdiag
b
+ (N −r −2)
Σdiag
s
+ Σdiag
gs
.
Using
r+3
3
 N
r+3
 =
N−r
3
N
r
 and Lemma 7, divide by
N−r
3
N
r
 = 1
6(N −r)(N −r −1)(N −
r −2)
N
r
 > 0:
eH
N
r
 ≤B

1 +
α
N −r −2 +
1 −α
N −r −1

≤B

1 +
1
N −r −2

= N −r −1
N −r −2 B,
since 0 < 1 −α < 1 and
1
N−r−1 <
1
N−r−2. This proves (4) and (5).
For Corollary 3(1), N−r−1
N−r−2B < 1 −1
r rearranges directly to 2(r −5)(N −r −2) > (r + 1)P(r)
via (r −1)r(r + 3)Q(r) −r(r + 1)P(r) = 2(r −5)r. Parts (2) and (3) follow immediately from (5)
and (4) via [8, Lemma 5 and Theorem 18] and [5, Theorem 22].
3
Formal Verification and Reproducibility
All code, Lean 4 proofs, and figure scripts are publicly archived under the MIT license at
https://github.com/lluiseriksson/turan-even-mod3 and verified continuously on Ubuntu
CI across three independent layers:
1. Zero-dependency Lean 4.31.0 formalization (lean/TuranEvenMod3/): Compiles cleanly
across three modules (Basic.lean, Hypergraph3.lean, GlobalBound.lean) with zero sorry,
zero admit, zero native_decide, zero compiler warnings, and standard Lean axioms only
(propext, Classical.choice, Quot.sound). The Lean library formally proves all univer-
sal polynomial positivity and gap identities, exact S2,d cancellation (localExcessScaled_
from_blocks), the mod-3 arithmetic obstruction and Case-1/Case-2 master inequalities
on any finite codegree vector c :
Fin (npair r) -> Int satisfying 0 ≤cp ≤r and
3 | P
p cp (mod3_handshaking_obstruction and local_master_3graph_ineq), both ex-
act diagonal convexity bounds (diag_Qb_bound and diagSmallGapScaled_nonneg), the
algebraic global finite-N two-term and single-term reductions from the stated SOS hy-
potheses (global_finite_n_two_term and two_term_implies_single_term), exact finite-
N crossovers below de Caen’s 1 −1/r (finite_n_beats_de_caen), and all five Table 1
landmark instantiations (K(8)
9 , K(14)
15 , K(20)
21 , K(26)
27 , and K(32)
33 ). (The combinatorial comple-
ment 3-graph bijection, the 3-uniform Handshaking divisibility 3 | P
p c(p), and the concrete
finite-N double-counting bridge are proved in Section 2 above and directly audited on concrete
finite hypergraphs by the cross-auditor below.)
2. AST-audited pure-integer verifier (verify/verify_zero_float.py): Strictly import-
whitelisted pure-stdlib script rejecting all floating-point literals and true division via AST
self-audit; independently verifies all algebraic, Case-1/Case-2, diagonal, and mod-3 identities
across 99 uniformities (8 ≤r ≤302, r ≡2 (mod 3)) and confirms the exact integer Lu–Zhao
(2009) improvement ratios in Table 1.
3. Exact-Fraction cross-auditor (verify_cross_and_invariance.py in verify/): AST-
audited zero-float script that independently evaluates all seven global-to-local averaging
identities and the full global SOS decomposition (10) (both LHS and RHS) on concrete
N-vertex r-graphs for (r, N) ∈{(3, 6), (3, 7), (4, 7), (4, 8)}, checks exact equality on all three
extremal codegree profiles and strict positivity on mod-3 forbidden profiles for 8 ≤r ≤62,
and verifies all Table 1 and Corollary 3 milestones.
8


4
Open Problems
Open Problem 8 (Higher-Order Mod-p Handshaking Obstructions for r ≡0 (mod 6) and
K(6)
7 ). Our N = r + 3 certificate exploits the 3-uniform Handshaking obstruction 3 | P
p c(p)
whenever
r+3
2
r ̸≡0 (mod 3), which covers r ≡2 (mod 6) (while r ≡4 (mod 6) already admits
Θ(1/r3) via Lu–Zhao [7], leaving r ≡0 (mod 6)—starting at K(6)
7 —with only Θ(r−2p+3) for
p = spf(r −1) ≥5). More generally, by Lucas’s theorem, at local order N = r + q (complement
q-graphs, prime q ≥5),
r+q
q−1
r ̸≡0 (mod q) holds precisely when r ≡q −1 (mod q) (for instance
q = 5 covers r ≡24 (mod 30) such as K(24)
25 , while K(6)
7
requires q = 7 at N = r + 7 since
11
4
 · 6 = 1980 ≡0 (mod 5)). Because pure m ∈{0, 1} tridiagonal elimination of intermediate
degree-squared moments at q ≥4 incurs an O(r−3) convexity cost that dominates the O(r−q)
mod-q gain, can higher-order K(r)
r+1-freeness constraints or unequal edge/non-edge flag weights
achieve a uniform Ω(r−c) deficit (independent of spf(r −1)) for K(6)
7
and all even r ≡0 (mod 6)?
Open Problem 9 (Closing the Gap from 2/r3 to Ω(1/r2) for Even r). For odd r, Chung and
Lu [1] achieve t(r + 1, r) ≥1
r + Ω(r−2), whereas for even r, both Lu–Zhao (r ≡4 (mod 6)) and
Theorem 1 (r ≡2 (mod 6)) yield Θ(r−3), while the best asymptotic upper bound on t(r + 1, r)
(equivalently lower bound on π(K(r)
r+1)) is t(r + 1, r) ≤(1
2 + o(1))ln r
r
due to Sidorenko [12]. Can
higher-harmonic (m ≥2) Johnson-scheme terms at N = r + 3 push even-r lower bounds on
t(r + 1, r) to 1/r + Ω(r−2)?
Open Problem 10 (Sub-Clique Extensions Hr
k for Even r). Our N = r + 3 three-block
elimination gave a positive deficit specifically at the clique boundary k = r + 1 (whereas direct
substitution at k ≤r makes the leading numerator negative). Does adding the (r + 1, r + 2)
harmonic m = 1 block or unequal edge/non-edge weights extend the mod-3 Handshaking
breakthrough to sub-clique hypergraphs Hr
k (k < r + 1) of even uniformity?
References
[1] Fan Chung and Linyuan Lu. An upper bound for the Turán number t3(n, 4). Journal of
Combinatorial Theory, Series A, 87(2):381–389, 1999.
[2] Dominique de Caen. Extension of a theorem of Moon and Moser on complete subgraphs.
Ars Combinatoria, 16:5–10, 1983.
[3] Lluis Eriksson. Breaking Sidorenko’s 1982 barrier across an infinite two-parameter cone:
A closed-form parity-obstruction upper bound for π(Hr
k).
AIRR Record ARR-2026-
6MPJ184EQF95YV6W, 2026.
[4] Lluis Eriksson.
Breaking the 27-year Chung–Lu barrier for 5-uniform Turán density:
Certified bound π(K(5)
6 ) ≤0.76563307. AIRR Record ARR-2026-29Q05QYQKV932VVZ,
2026.
[5] Junsheng Han and Paul H. Siegel. Improved upper bounds on stopping redundancy. IEEE
Transactions on Information Theory, 53(1):90–104, 2007.
[6] Peter Keevash. Hypergraph Turán problems. Surveys in Combinatorics 2011, London
Mathematical Society Lecture Note Series, 392:83–140, 2011.
[7] Linyuan Lu and Yi Zhao. An exact result for hypergraphs and upper bounds for the Turán
density of Kr
r+1. SIAM Journal on Discrete Mathematics, 23(3):1324–1334, 2009.
9


[8] Oleg Pikhurko, Oleg Verbitsky, and Maksim Zhukovskii. New bounds for the optimal density
of covering single-insertion codes via the Turán density. IEEE Transactions on Information
Theory, 71(6):4260–4266, 2025. arXiv:2409.06425.
[9] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.
[10] Alexander F. Sidorenko. The method of quadratic forms in a combinatorial problem of
Turán. Vestnik Moskovskogo Universiteta. Seriya I. Matematika, Mekhanika, (1):3–6, 1982.
[11] Alexander F. Sidorenko. What we know and what we do not know about Turán numbers.
Graphs and Combinatorics, 11(2):179–199, 1995.
[12] Alexander F. Sidorenko. Upper bounds for Turán numbers. Journal of Combinatorial
Theory, Series A, 77(1):134–147, 1997.
[13] Pál Turán. Eine Extremalaufgabe aus der Graphentheorie. Matematikai és Fizikai Lapok,
48:436–452, 1941.
[14] Pál Turán.
Research problems.
Magyar Tudományos Akadémia Matematikai Kutató
Intézetének Közleményei, 6:417–423, 1961.
10
