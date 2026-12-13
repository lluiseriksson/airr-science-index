# Exponential Log-Concavity Collapse, Kruskal-Katona Split Rigidity, Blowup-Corona Healing Dichotomies, and Formal Independence-Polynomial Certificates

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-093EPVZSJ89NX98X/](https://airr.science/papers/ARR-2026-093EPVZSJ89NX98X/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-093EPVZSJ89NX98X/ARR-2026-093EPVZSJ89NX98X-v1.pdf](https://airr.science/papers/ARR-2026-093EPVZSJ89NX98X/ARR-2026-093EPVZSJ89NX98X-v1.pdf)
- **AIRR Identifier:** `ARR-2026-093EPVZSJ89NX98X` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** independence polynomial, log-concavity, unimodality, Galvin tree, Kruskal-Katona theorem, split graph, blowup operator, leaf corona, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.60/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026093epvzsj89nx98x.v1](https://n2t.net/ark:/77985/a1arr2026093epvzsj89nx98x.v1)

## How to Cite

> Lluis Eriksson (2026). Exponential Log-Concavity Collapse, Kruskal-Katona Split Rigidity, Blowup-Corona Healing Dichotomies, and Formal Independence-Polynomial Certificates. AIRR.SCIENCE, ARR-2026-093EPVZSJ89NX98X (v1). https://airr.science/papers/ARR-2026-093EPVZSJ89NX98X/

```bibtex
@article{arr_2026_093epvzsj89nx98x,
  author  = {Lluis Eriksson},
  title   = {{Exponential Log-Concavity Collapse, Kruskal-Katona Split Rigidity, Blowup-Corona Healing Dichotomies, and Formal Independence-Polynomial Certificates}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-093EPVZSJ89NX98X (v1)},
  url     = {https://airr.science/papers/ARR-2026-093EPVZSJ89NX98X/},
}
```

## Abstract

For a finite simple graph G with independence polynomial I(G;x) = sum_{k=0}^{alpha(G)} i_k(G) x^k, log-concavity (Delta_k:= i_k^2 - i_{k-1} i_{k+1} >= 0) and unimodality exhibit sharp structural bifurcations across graph classes and vertex-substitution operators. We establish five machine-verified theorems unifying these phenomena: (1) on Galvin's star-trees T_{k,m}, exact closed form I(T_{k,m};x) = ((1+2x)^m + x(1+x)^m)^k + x(1+2x)^{km}, unconditional all-m >= 4 Lean 4 proof of Delta_{alpha-1}(T_{3,m}) < 0, uniform asymptotic law i_{km+1}i_{km+3}/i_{km+2}^2 = (2(k-2)/(3k(k-1)))2^m(1 + O(k^2 m 2^{-m})) alongside Bessel-saddle crossover m_0(k) = 2 log_2 k - log_2 log_2 k + O(1), and certified adjacent interior-tail defects in 3-level trees T^{(3)}_{s,2,m}; (2) Kruskal-Katona n = 15 drop-rise rigidity i_1 > i_2 < i_3 => i_2 >= 14, |V| >= 15, achieved sharply by the connected split graph S_{15} = K_9 v (K_2 u Kbar_4) (smaller than textbook n = 16 K_{10} v Kbar_6) and checked over all 32,752 split tuples on n <= 14; (3) exact clique-blowup unimodality failure condition r in (i_k/i_{k+1}, i_{k-1}/i_k) yielding connected chordal windows in T_{k,m}[K_r]; (4) dual coclique-blowup T_{3,m}[Kbar_r] healing threshold r_c(m) (r_c(5)/5 = 0.40, r_c(m)/m in [0.50, 0.60] across 6 <= m <= 22) and all-m >= 10 mod-2 parity-splitting identity c_{2 alpha - 1}^2 - c_{2 alpha - 2} c_{2 alpha} = 3(2(m+1)(3m+4) - 2^m - m) < 0; and (5) exact certification of the minimal n = 205 Bhattacharyya-Kahn-Schwenk bipartite witness B(79,47,1) and log-concavity restoration under Kbar_2-blowup and very-well-covered coronas G o K_1 up to 812 vertices.

## Full Text

AIRR.SCIENCE · ARR-2026-093EPVZSJ89NX98X v1 [Mathematics] 8 Dec 2026

Exponential Log-Concavity Collapse, Kruskal–Katona Split Rigidity,
Blowup–Corona Healing Dichotomies, and Formal Independence-Polynomial
Certificates
Lluis Eriksson∗
December 8, 2026

Abstract

general independence sequences are unconstrained and conjectured unimodality for trees (Erdős Problem #993), Chudnovsky and Seymour [4] proved that every claw-free graph
has exclusively real negative roots (hence ultra-log-concave
coefficients). Conversely, Kadrawi and Levit [6] showed logconcavity fails for trees starting at order 26, Galvin [5] proved
failure arbitrarily deep below α(T ), Bhattacharyya and Kahn
[2] refuted Levit–Mandrescu’s unimodality conjecture for bipartite (König–Egerváry) graphs [10] (with Schwenk lowering
the construction to n = 205), and unimodality for very-wellcovered graphs remains open [3, 11].
We unify and extend these breakthroughs through five
formally verified theorems governing three vertex-level operators:

For a finite simple graph G with independence polynoPα(G)
mial I(G; x) = k=0 ik (G)xk , log-concavity (∆k := i2k −
ik−1 ik+1 ≥ 0) and unimodality exhibit sharp structural bifurcations across graph classes and vertex-substitution operators.
We establish five machine-verified theorems unifying these
phenomena. First, analyzing the symmetric tree family Tk,m
introduced by Galvin (n = 1 + k(2m + 1), α = k(m + 1)), we
prove I(Tk,m ; x) = ((1 + 2x)m + x(1 + x)m )k + x(1 + 2x)km ,
verify unconditionally in Lean 4 that ∆α−1 (T3,m ) < 0 for
all m ≥ 4 (n ≥ 28) with defect ratio ∼ 19 2m , establish the
uniform regime k 2 m2−m = o(1) where ikm+1 ikm+3 /i2km+2 =
2(k−2) m
−m
2
)) alongside the true saddle onset
3k(k−1) 2 (1 + O(k m2
m0 (k) = 2 log2 k−log2 log2 k+O(1) driven by higher binomial
sectors, and certify adjacent interior-tail defects in 3-level
(3)
extensions Ts,2,m . Second, Kruskal–Katona shadow bounds
show that any first-step drop-rise i1 (G) > i2 (G) < i3 (G)
forces i2 (G) ≥ 14 and |V (G)| ≥ 15; equality holds for the
connected split graph S15 = K9 ∨ (K2 ⊔ K 4 ) (I(S15 ; x) =
(1 + x)4 (1 + 2x) + 9x), strictly smaller than the textbook
16-vertex K10 ∨ K 6 , and exhaustive checks over all 32,752
split tuples on n ≤ 14 prove 15 is the exact split minimum. Third, clique blowup G[Kr ] breaks unimodality at
k iff r ∈ (ik /ik+1 , ik−1 /ik ), generating exact chordal windows in Tk,m [Kr ]. Fourth, dual coclique blowups T3,m [K r ]
obey a verified healing threshold rc (m) (rc (5)/5 = 0.40,
rc (m)/m ∈ [0.50, 0.60] across 6 ≤ m ≤ 22), punctuated
for all m ≥ 10 by an exact mod-2 parity-splitting identity
c22α−1 − c2α−2 c2α = 3(2(m + 1)(3m + 4) − 2m − m) < 0.
Fifth, we certify the minimal n = 205 Bhattacharyya–Kahn–
Schwenk bipartite witness B(79, 47, 1) and prove complete
log-concavity restoration under both K 2 -blowup and verywell-covered leaf coronas G ◦ K1 up to 812 vertices.

1

1. Clique blowup G[Kr ]: I(G[Kr ]; x) = I(G; rx), scaling
roots by 1/r yet converting any log-concavity gap into a
non-unimodal chordal graph.
2. Coclique blowup G[K r ]: I(G[K r ]; x) = I(G; (1 + x)r − 1),
mapping any root yj radially to the r branches xj,s =
−1 + |1 + yj |1/r ei(arg(1+yj )+2πs)/r (0 ≤ s < r, taking
arg(1 + yj ) = π when yj < −1) while smoothing tail
log-concavity defects beyond rc (m).
x
3. Leaf corona G◦K1 : I(G◦K1 ; x) = (1+x)|V | I(G; 1+x
), a
yj
Möbius contraction xj = 1−yj ∈ (−1, 0) preserving negative real roots and smoothing bipartite/tree valleys into
log-concave very-well-covered graphs on N◦ = 2|V (G)|
vertices.

2

Tree Log-Concavity Collapse and
Saddle Onset
(3)

Definition 1 (Galvin Star-Tree Tk,m and 3-Level Ts,2,m ).
Following Galvin [5] (denoted Tm,t there with mGalvin =
k, tGalvin = m), for k, m ≥ 1 let Hm be the rooted tree on
2m + 1 vertices whose root w has m children u1 , . . . , um , each
with one leaf vj . Let Tk,m be the tree on n = 1 + k(2m + 1)
vertices joining a global root r to the roots w1 , . . . , wk of k
copies of Hm (diameter 6 for k ≥ 2; diameter 3 if k = m = 1
(3)
and 4 if k = 1, m ≥ 2). For s ≥ 2, let Ts,2,m (n = 1+s(3+4m))
join root r to the roots r1 , . . . , rs of s copies of T2,m .

Introduction

For a finite simple graph G = (V, E), the independence
Pα(G)
polynomial I(G; x) = k=0 ik (G)xk satisfies the deletion–
inclusion identity I(G; x) = I(G − v; x) + xI(G − N [v]; x)
[9]. While Alavi, Malde, Schwenk, and Erdős [1] proved that
∗ Independent
Researcher,
Östersund,
Sweden
(editor@airr.science);
ARR-2026-093EPVZSJ89NX98X. Core
unconditional inequalities, Kruskal–Katona thresholds, and polynomial identities are formalized in Init-only Lean 4.36.0 (0 sorry, 0
Classical.choice, -DwarningAsError=true), and exact tree/graph
enumerations are audited in zero-float, zero-division integer Python
(33,300 checks, ast_floats=0, ast_divs=0).

Theorem 2 (Closed Form, All-m T3,m Defect, 2 log2 k Saddle Onset, and 3-Level Multi-Defects). For all k, m ≥ 1,
α(Tk,m ) = k(m + 1) and
I(Tk,m ; x) = (1 + 2x)m + x(1 + x)m
1

k

+ x(1 + 2x)km . (1)


Furthermore:

Table 1: Exact onset m0 (k), failure index j = km + 2, defect
(i) For k = 3 and every m ≥ 4 (n = 6m + 4 ≥ 28), log- ratio ij−1 ij+1 /i2j , and non-unimodal chordal blowup windows
concavity fails strictly at j = α − 1 = 3m + 2:
Tk,m [Kr ].
iα = 1,

iα−1 = 3(2m + m),

(k, m) m0

(2)

(3, 4)
(3, 5)
(3, 6)
(3, 8)
(3, 10)
(4, 4)
(5, 4)
(6, 5)
(9, 6)


, (3)
iα−2 = 23m + 3(2m + m)2 + 3 m2m−1 + m(m−1)
2
with 6(2m + m)2 < 23m unconditionally for all m ≥ 4,
yielding i2α−1 < iα−2 iα and defect ratio iα−2 iα /i2α−1 ∼
1 m
9 2 → ∞.

n

α

Bad j

Ratio

4 28 15 14 (α − 1) 1.5028
4 34 18 17 (α − 1) 3.0148
4 40 21 20 (α − 1) 6.2917
4 52 27 26 (α − 1) 27.0850
4 64 33 32 (α − 1) 111.9226
4 37 20 18 (α − 2) 1.3115
4 46 25 22 (α − 3) 1.0742
5 67 36 32 (α − 4) 1.5607
6 118 63 56 (α − 7) 1.6704

Chordal [rmin , rmax ]
[61, 90]
[112, 334]
[211, 1321]
[793, 21451]
[3103, 347184]
[32, 41]
[23, 24]
[33, 50]
[38, 62]

(ii) For k ≥ 3 in the regime k 2 m2−m = o(1), log-concavity
fails at j = km + 2 = α − (k − 2) with

i.e., m0 (k) = 2 log2 k − log2 log2 k + O(1) (for instance, at
k = 64, m = 6, summing all r-sectors with peak r∗ = 15 gives
total i385 (T64,6 ) = 5.38×10125 ≫ 3.94×10115 = 2km , whereas
2(k − 2) m
ikm+1 ikm+3
=
2
at m0 (64) = 11, r∗ = 3 allows 2km = 8.42 × 10211 to drive
i2km+2
3k(k − 1)
the defect; see Table 1 and Figure 1A). Part (iii) follows from

× 1 + O(k 2 m2−m ) , (4)
(3)
deletion–inclusion at the root of Ts,2,m (I(T2,m − r1 ; x) =
m
m 2
whereas for m = c√
log2 k (c < 2), higher binomial sectors ((1 + 2x) + x(1 + x) ) ), with each listed (s, m) audited
peaking at r∗ ≈ k m 2−m/2 dominate 2km , shifting the exactly in Lean 4 / integer Python.
true onset threshold to m0 (k) = 2 log2 k − log2 log2 k +
O(1) (e.g. m0 (16) = 7, m0 (32) = 9, m0 (64) = 11,
m0 (128) = 13).
3 Kruskal–Katona Split Rigidity
(3)

(3)

and Chordal Windows

(iii) For the 3-level family Ts,2,m with I(Ts,2,m ; x) =
I(T2,m ; x)s + x I(T2,m − r1 ; x)s , all certified instances
with (s, m) ∈ {(3, 4), (4, 4), (6, 4)} ∪ ({3, 4, 5, 6} × {5, 6})
remain unimodal while breaking log-concavity at an adjacent pair of interior-tail indices (e.g. [28, 29] at (3, 4),
n = 58; [82, 83] at (6, 6), n = 163; whereas (s, m) =
(2, 4), (2, 5), (2, 6), and (5, 4) yield single-index defects
[19], [23], [27], and [48]).

Every split graph has a vertex partition V (G) = Ka ⊔ Ib
into a clique Ka and an independent set Ib (with
Pa arbitrary
cross-edges), yielding I(G; x) = (1 + x)b + x j=1 (1 + x)rj
where 0 ≤ rj ≤ b counts non-neighbors of vj ∈ Ka in Ib .
Alavi–Malde–Schwenk–Erdős [1] noted the 16-vertex example
K10 ∨ K 6 ([1, 16, 15, 20, 15, 6, 1]). We prove that n = 15 is an
absolute Kruskal–Katona lower bound for first-step drop-rise
Proof. In Hm , excluding w decouples the m edges uj vj into
violations in all graphs and the exact minimum order of any
m
m
(1 + 2x) , while including w frees the m leaves into x(1 + x) ;
non-unimodal split graph.
deletion–inclusion at root r yields (1), with degree α = k(m +
1) and second summand degree km + 1 = α − (k − 1).
Theorem 3 (Kruskal–Katona n = 15 Drop-Rise Rigidity).
For k = 3, collecting the r = 3, 2, 1 sectors of ((1 + 2x)m + Let G be any finite simple graph.
x(1 + x)m )3 at x3m+3 , x3m+2 , x3m+1 together with 23m from
x(1 + 2x)3m yields (2)–(3). For m = 4, 6(20)2 = 2400 < (i) If i1 (G) > i2 (G) < i3 (G), then necessarily i2 (G) ≥ 14
and |V (G)| = i1 (G) ≥ 15.
4096 = 212 ; for m ≥ 4, 2m+1 + (m + 1) ≤ 2(2m + m) gives
6(2m+1 + m + 1)2 ≤ 4 · 6(2m + m)2 < 4 · 23m < 23(m+1) . (ii) Equality |V (G)| = 15 is sharp and realized by the conAdding 3(2m + m)2 to both sides of 6(2m + m)2 < 23m yields
nected split graph S15 = K9 ∨ (K2 ⊔ K 4 ), whose exact
9(2m + m)2 < 23m + 3(2m + m)2 < iα−2 iα .
independence polynomial is
For general k ≥ 3, expanding ((1 + 2x)m + x(1 + x)m )k =

Pk
k r
mr
(1 + 2x)m(k−r) gives the exact r-sector
r=0 r x (1 + x)
I(S15 ; x) = (1 + x)4 (1 + 2x) + 9x
 r−s
k
km+s
contribution to x
(s ∈ {1, 2, 3}, r ≥ s) as r [z ](1 +
= 1 + 15x + 14x2 + 16x3 + 9x4 + 2x5 . (5)
z)mr (2 + z)m(k−r) . Each step r 7→ r + 1 multiplies this
−1 −m
term by Θ(k 2 m(r − s + 1)−1 r√
2 ), so successive terms
∗
balance at the saddle r ≈ k m 2−m/2 . Specifically, the (iii) Over all 32,752 non-decreasing degree tuples 0 ≤ r1 ≤
· · · ≤ ra ≤ b with 1 ≤ b ≤ n ≤ 14 (a = n − b, covering
r = s+1 sector yields relative correction (k−s)(k+s+1)
m2−m =
2(s+1)
all
split graphs on n ≤ 14 vertices, including Kn via
Θ(k 2 m2−m ) to ikm+2 and ikm+3 (giving net relative corb
=
1, rj = 0), zero are non-unimodal; thus n = 15 is the
2
rection − 5k +5k−12
m2−m = −Θ(k 2 m2−m ) in (4)), while
exact minimum order of any non-unimodal split graph.
24
r = 1, 2 contribute Θ(k2−m + k 3 m2−2m ) relative to 2km
in ikm+1 , which are absorbed into O(k 2 m2−m ) whenever Proof. Because I(G) is a downward-closed simplicial complex,
when i2 < i3 ). For
k 2 m2−m = o(1). When k 2 m2−m = o(1), r∗ → 0 and the if i2 (G) = 0 then i3 (G) = 0(impossible

a2
a1
km
i
(G)
≥
1,
write
i
(G)
=
+
in
canonical
2-Macaulay
leading r = 3, r = 2, and injected 2 √ terms govern (4); 2
2
2
1
∗
1−c/2
cascade
form
(a
>
a
≥
0).
By
the
Kruskal–Katona
theorem
when m = c log2 k (c < 2), r ∼ k√
m → ∞ produces
2
1
 a1 
a2
1−c/2
km
[7,
8],
i
(G)
≤
kk
(i
)
:=
+
.
Checking
1
≤
m ≤ 13
an exponential sum exp(Θ(k
log k))2
that swamps
3
2→3 2
3
2

5
km
m
2
2
2
until the Bessel–saddle crossover 2 ≍ k m/(ln k) , confirms kk2→3 (m) ≤ m (hitting equality at 10 = 2 7→ 10
2


Figure 1: (A) Log-concavity defect ratios ikm+1 ikm+3 /i2km+2 for Galvin’s star-tree Tk,m (k ∈ {3, . . . , 7}), showing logarithmic
threshold shift and 2m scaling. (B) Exact chordal non-unimodality windows [rmin , rmax ] for T3,m [Kr ], with lower threshold
iα−1 + 1 ∼ 3 · 2m and upper ceiling ⌊(iα−2 − 1)/iα−1 ⌋ ∼ 13 4m .


and 13 = 52 + 31 7→ 13), whereas m = 14 = 52 + 41 4
Coclique-Blowup Healing, Parity
first permits kk2→3 (14) = 16 > 14. Hence i3 > i2 forces
Splitting, and Bipartite Corona
i2 ≥ 14 and |V (G)| = i1 > 14. For S15 , the 9 universal clique
4
vertices add 9x while K2 ⊔ K 4 contributes (1 + x) (1 + 2x),
Smoothing
giving (5) (15 > 14 < 16). Part (iii) is certified by exhaustive
enumeration of all 32,752 tuples on n ≤ 14 (plus exact bitmask Dual to G[Kr ], coclique blowups G[K r ] yield

cross-checks on S15 and small Tk,m ).
I(G[K r ]; x) = I G; (1 + x)r − 1 ,
(8)
Theorem 4 (Clique-Blowup Transfer and Exact Chordal shattering real-rootedness via r-cycles of roots yet progresWindows). Let G be any graph and r ≥ 1 an integer, so sively healing tail log-concavity defects.
Pα(G)
I(G[Kr ]; x) = I(G; rx) = k=0 ik (G)rk xk .
Theorem 5 (Mod-2 Parity Splitting and Certified Coclique-Healing Boundary). For the bipartite tree family T3,m
(i) For any 1 ≤ k ≤ α(G) − 1, I(G[Kr ]; x) exhibits a drop- (m ≥ 4, α = 3m + 3), the coclique blowup T [K ] satisfies:
3,m
r
rise ck−1 > ck < ck+1 if and only if
(i) Mod-2 Parity Splitting (r = 2): Writing P (x) :=
P2α
ik (G)
ik−1 (G)
I(T3,m [K 2 ]; x) = j=0 cj xj , the top defect at j = 2α −
<r<
,
(6)
ik+1 (G)
ik (G)
1 = 6m + 5 satisfies


c22α−1 − c2α−2 c2α = 3 2(m + 1)(3m + 4) − 2m − m , (9)
which requires ∆k (G) < 0.
which is positive for 4 ≤ m ≤ 9 and strictly negative for
all m ≥ 10. Moreover, iα−2 ∼ 23m enters only at degree
2α−4, so c22α−2 −c2α−3 c2α−1 = 9·4m (1+O(m2 2−m )) > 0
passes while c22α−3 − c2α−4 c2α−2 ∼ −3 · 16m < 0 fails
at 2α − 3, splitting the r = 2 failure set across the nonadjacent parity pair {2α − 3, 2α − 1} (verified across
10 ≤ m ≤ 22).

(ii) Since G[Kr ] remains chordal whenever G is chordal,
every T3,m [Kr ] (m ≥ 4) is a connected chordal nonunimodal graph for every integer r in


iα−2 (T3,m ) − 1
iα−1 (T3,m ) + 1 ≤ r ≤
,
iα−1 (T3,m )

(7)

with lower threshold ∼ 3 · 2m and upper ceiling ∼ 13 4m
(Table 1 and Figure 1B).

(ii) Certified Healing Boundary (m ≤ 22): Exhaustive
exact computation across 4 ≤ m ≤ 22 establishes a monotonic healing threshold rc (m) with rc (4) = 2, rc (5) = 2
(rc (5)/5 = 0.40), and rc (m)/m ∈ [0.50, 0.60] for all
6 ≤ m ≤ 22 (Table 2 and Figure 2A).

Proof. Since cj = ij rj > 0 for j ≤ α(G) and r > 0, dividing
ik−1 rk−1 > ik rk < ik+1 rk+1 by rk−1 yields ik r < ik−1 and
ik < ik+1 r, equivalent to (6). Specializing to G = T3,m at
k = α − 1 gives (7). Any induced cycle Cℓ (ℓ ≥ 4) in T3,m [Kr ]
can contain at most one vertex per clique fiber Kr (v) (two
vertices in Kr (v) together with a neighbor in an adjacent
fiber Kr (u) would span a K3 chord because Kr (u) ∪ Kr (v)
induces K2r ), forcing an injective cycle projection into the
tree T3,m , contradiction.

Proof. Substituting y = 2x + x2 into I(T3,m ; y), the leading
terms y α + iα−1 y α−1 + iα−2 y α−2 expand at x2α , x2α−1 , x2α−2
as c2α = 1, c2α−1 = 2α, and c2α−2 = 4 α2 + iα−1 (T3,m ) =
2α(α − 1) + 3(2m + m), directly giving (9). Finite evaluation
confirms positivity for 4 ≤ m ≤ 9; for m ≥ 10, induction
proves 2(m + 1)(3m + 4) < 2m + m unconditionally from base
3


Figure 2: (A) Certified log-concavity phase diagram of T3,m [K r ] across m ∈ [4, 22] and r ∈ [1, 14], displaying the linear
step boundary rc (m) (rc (5)/5 = 0.40; rc (m)/m ∈ [0.50, 0.60] for 6 ≤ m ≤ 22) and the r = 2, m ≥ 10 parity-split zone. (B)
Logarithmic profile of the minimal Bhattacharyya–Kahn–Schwenk bipartite witness B(79, 47, 1) (n = 205, valley k = 58),
with zoomed relative inset showing i57 > i58 < i59 .
within the B(a, b, 1) = G(a, a + b) family at (a, b) =
(79, 47), exhibiting an interior valley at k = 58 (i57 >
i58 < i59 ).

Table 2: Exact healing threshold rc (m) for T3,m [K r ] (m =
4, . . . , 22) and r = 2 log-concavity failure indices.
m r = 2 Bad rc (m) m r = 2 Bad rc (m)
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

∅
∅
{39}
{45}
{51}
{57}
{63, 65}
{69, 71}
{75, 77}
{81, 83}

2
2
3
4
4
5
6
6
7
7

14 {87, 89}
15 {93, 95}
16 {99, 101}
17 {105, 107}
18 {111, 113}
19 {117, 119}
20 {123, 125}
21 {129, 131}
22 {135, 137}

(ii) Both B(79, 47, 1)[K 2 ] and the very-well-covered corona
B(79, 47, 1) ◦ K1 (N◦ = 410 vertices) are strictly logconcave and unimodal, and likewise Tk,m ◦ K1 is strictly
log-concave across all k ∈ {3, 4, 5}, 4 ≤ m ≤ 40 (N◦ ≤
812 vertices, minimum log-concavity ratio ≈ 1.010646 at
(5, 40)).

8
9
9
10
10
11
11
12
13

Proof. Splitting independent sets S of B(a, b, 1) by S ∩ A = ∅
vs. S ∩ A ̸= ∅ yields (1 + x)a+b + ((1 + 2x)a − (1 + x)a ), proving (10) and its closed-form coefficients. Along the equal-mass
2(11)(34) = 748 < 1034 = 210 + 10 and (m + 2)(3m + 7) = ridge 2a+b ≈ 3a (b/a ≈ log (3/2)), the two Gaussian sectors
2
3m2 + 13m + 14 ≤ 6m2 + 14m + 8 = 2(m + 1)(3m + 4) (since (1 + 2x)a (peak 2 a) and (1 + x)a+b (peak a+b ) separate once
3
2
3m2 ≥ 300 > m+6). Crucially, since y α−2 = (2x+x2 )α−2 has gap ≫ √a, certified exhaustively across all 2a + b ≤ 205 to
3m
degree 2α − 4, the 2 term in iα−2
 contributes zero to c2α−3 cross first at (79, 47) (n = 205, valley k = 58, Figure 2B). Apand c2α−1 ; instead c2α−3 = 8 α3 + 2(α − 1)iα−1 = O(m2m ), plying I(G◦K1 ; x) = Pα ik (G)xk (1+x)|V |−k convolves (10)
k=0
so c22α−2 = 9 · 4m (1 + O(m2 2−m )) ≫ c2α−3 c2α−1 = O(m2 2m ), and (1) with binomial kernels of variance (|V | − k)/4 ∼ |V |/4
3m
m
2
whereas c2α−4 ≥ 2 forces c2α−4 c2α−2 ∼ 3 · 16 ≫ c2α−3 = (k ≪ |V |), whereas (8) at r = 2 substitutes y = x(2 + x)
O(m2 4m ) (explicitly verified in Python for 10 ≤ m ≤ 22). (per-term kernel variance 2 k), erasing both the O(√a) val9
Part (ii) is certified identically via (8) over 4 ≤ m ≤ 22.
ley and Tk,m ’s tail spike across all verified instances up to
N◦ = 812.
Finally, we connect the classical bipartite counterexample
family B(a, b, 1) (n = 2a + b) introduced by Bhattacharyya
and Kahn [2] (denoted G(a, a + b) there: Ka,b with one pen- 5
Formal Verification and Open
dant leaf attached to each vertex of part A, having diameter
Questions
4 for a ≥ 2 and diameter 2 for a = 1) to exact formal verification and corona smoothing.
Lean
4.36.0
(lean/IndepPolyCollapseCore.lean,
Theorem 6 (Bhattacharyya–Kahn–Schwenk Bimodality and compiled with -DwarningAsError=true,
0 sorry,
Corona Smoothing). For all a, b ≥ 1,
0 Classical.choice, 11 exported theorems audited

via #print axioms) formally certifies all uncondiI(B(a, b, 1); x) = (1 + x)a (1 + x)b − 1 + (1 + 2x)a , (10) tional algebraic inequalities (6(2m + m)2 < 23m for

 k
m ≥ 4, 2(m + 1)(3m + 4) < 2m + m for m ≥ 10),
a
with exact k-th coefficient ik (B(a, b, 1)) = a+b
+
(2
−
1).
k
k
Kruskal–Katona bounds (kk2→3 (m) ≤ m for m ≤ 13,
Moreover:
kk2→3 (14) = 16), blowup equivalence (6), and polynomial
(3)
(i) Exhaustive evaluation over all a, b ≥ 1 with 2a + b ≤ 205 identities for S15 , T3,m , T3,2,4 , and B(79, 47, 1). Exhaustive
certifies Schwenk’s minimal non-unimodal order n = 205 graph/tuple enumerations, Table 1–2 windows (m ≤ 22),
4


2a + b ≤ 205 checks, and corona smoothing (N◦ ≤ 812)
pass 33,300 checks in AST-audited exact-integer Python
(src/python/verify_f199_indep.py,
ast_floats=0,
ast_divs=0).
Two sharp open questions remain: (1) What is the exact
asymptotic limit ρ∞ = limm→∞ rc (m)/m for T3,m [K r ]? (2)
Can any graph G yield a non-log-concave corona G ◦ K1 ?

References
[1] Y. Alavi, P. J. Malde, A. J. Schwenk, and P. Erdős, The vertex
independence sequence of a graph is not constrained, Congr. Numer.
58 (1987), 15–23.
[2] A. Bhattacharyya and J. Kahn, A bipartite graph with nonunimodal independent set sequence, Electron. J. Combin. 20(4)
(2013), #P11.
[3] J. I. Brown, K. Dilcher, and R. J. Nowakowski, Roots of independence polynomials of well-covered graphs, J. Algebraic Combin. 11
(2000), 197–210.
[4] M. Chudnovsky and P. Seymour, The roots of the independence
polynomial of a clawfree graph, J. Combin. Theory Ser. B 97
(2007), 350–357.
[5] D. Galvin, Trees with non log-concave independent set sequences,
arXiv:2502.10654 (2025).
[6] O. Kadrawi and V. E. Levit, The independence polynomial of trees
is not always log-concave starting from order 26, arXiv:2305.01784
(2023).
[7] G. O. H. Katona, A theorem of finite sets, in Theory of Graphs
(Proc. Colloq. Tihany, 1966), Academic Press, 1968, pp. 187–207.
[8] J. B. Kruskal, The number of simplices in a complex, in Mathematical Optimization Techniques, Univ. California Press, 1963,
pp. 251–278.
[9] V. E. Levit and E. Mandrescu, The independence polynomial of
a graph—a survey, in Proc. 1st Int. Conf. Algebraic Informatics,
2005, pp. 233–254.
[10] V. E. Levit and E. Mandrescu, Partial unimodality for independence
polynomials of König–Egerváry graphs, Congr. Numer. 179 (2006),
109–119.
[11] T. S. Michael and W. N. Traves, Independence sequences of wellcovered graphs: non-unimodality and the roller-coaster conjecture,
Graphs Combin. 19 (2003), 403–411.

5
