# Complete Resolution of Goldwasser and Hansen's Conjecture on the Hypercube Inducibility of Two-Parity Configurations E(d,i)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FE2QCMEJY9JV9VJ/](https://airr.science/papers/ARR-2026-4FE2QCMEJY9JV9VJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FE2QCMEJY9JV9VJ/ARR-2026-4FE2QCMEJY9JV9VJ-v1.pdf](https://airr.science/papers/ARR-2026-4FE2QCMEJY9JV9VJ/ARR-2026-4FE2QCMEJY9JV9VJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FE2QCMEJY9JV9VJ` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypercube inducibility, Goldwasser-Hansen Conjecture 9.4, two-parity configurations E(d,i), join-graph local injection, Brown-Sidorenko extremality, irrational inducibility, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.05/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264fe2qcmejy9jv9vj.v1](https://n2t.net/ark:/77985/a1arr20264fe2qcmejy9jv9vj.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Goldwasser and Hansen's Conjecture on the Hypercube Inducibility of Two-Parity Configurations E(d,i). AIRR.SCIENCE, ARR-2026-4FE2QCMEJY9JV9VJ (v1). https://airr.science/papers/ARR-2026-4FE2QCMEJY9JV9VJ/

```bibtex
@article{arr_2026_4fe2qcmejy9jv9vj,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Goldwasser and Hansen's Conjecture on the Hypercube Inducibility of Two-Parity Configurations E(d,i)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FE2QCMEJY9JV9VJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FE2QCMEJY9JV9VJ/},
}
```

## Abstract

For integers 1 <= i < d, Goldwasser and Hansen (J. Graph Theory 105(4):501-522, 2024) introduced the infinite family of two-parity hypercube configurations E(d, i) = {(x_1,...,x_d) in {0,1}^d: sum_{j=1}^i x_j = 0 mod 2 and sum_{j=i+1}^d x_j = 0 mod 2}, determined the exact hypercube inducibility lambda(E(d,i), d) in three small cases (E(3,1), E(4,1), E(4,2)) via ad hoc case analyses, proved the lower bound lambda(E(d,i), d) >= i(K_{i,d-i}) by reducing to complete bipartite graphs, and conjectured that equality holds for all 1 <= i < d (Conjecture 9.4). We resolve this conjecture completely and unconditionally, proving in fact the exact finite-dimension formula Lambda(E(d, i), n) = 2^{n-d} I(K_{i, d-i}, n) = 2^{n-d} max_{0 <= m <= n} [C(m, i) C(n-m, d-i) + 1_{i != d-i} C(m, d-i) C(n-m, i)] for every n >= d >= 3 and every 1 <= i < d, and hence lambda(E(d,i), d) = i(K_{i,d-i}) for the entire infinite family. The proof rests on an elementary half-page join-graph local injection: at every vertex v in {0,1}^n of a coloring S subset {0,1}^n, we construct a simple graph H_{S,v} on [n]--the complement of weight-2 pairs in S xor v when v in S, and the graph join Kbar_{A_v} + G_{B_v} when v not in S--such that every d-subcube containing v that induces E(d,i) maps pointwise to an induced copy of K_{i,d-i} in H_{S,v}. We pair this with a self-contained finite proof of Brown-Sidorenko's complete-bipartite extremality theorem via neighborhood-class Zykov symmetrization and a two-line Vandermonde part-merge inequality. As immediate corollaries, we determine infinitely many new exact hypercube inducibilities--including lambda(E(5,2)) = 5/8 (saturating Goldwasser-Hansen's Conjecture 9.2 threshold), lambda(E(5,1)) = 5/12 (attained at the irrational split x* = (3-sqrt(3))/6), and the first proven irrational hypercube inducibility constant lambda(E(6,1)) = (10*sqrt(10)-28)/9 not in Q--establish global extremal rigidity, and characterize the exact boundary obstructions at d = 2 and for r >= 3 parity blocks. The core local and algebraic building blocks--including the universal pointwise join-graph injection over all n, d, i, S, the exact local-graph and lower-bound identities for S_P, the binomial Zykov and Vandermonde inequalities, local rigidity forcing, and the irrationality of lambda(E(6,1)) and of the cubic E(8,1) root--are formally proved in zero-dependency constructive Lean 4.31.0 (0 warnings, 0 sorry, 0 Classical.choice), backed by dual AST-audited zero-float stdlib Python verifiers; the global double-counting, graph-level iteration, and asymptotic steps are given in full in Sections 2-4.

## Full Text

AIRR.SCIENCE · ARR-2026-4FE2QCMEJY9JV9VJ v1 [Combinatorics] 6 Dec 2026

Complete Resolution of Goldwasser and Hansen’s
Conjecture on the Hypercube Inducibility of
Two-Parity Configurations E(d, i)
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
For integers 1 ≤ i < d, Goldwasser and Hansen (J. Graph Theory 105(4):501–522, 2024)
introduced the infinite family of two-parity hypercube configurations
i
n
X
E(d, i) := (x1 , . . . , xd ) ∈ {0, 1}d :
xj ≡ 0
j=1

(mod 2) and

d
X

xj ≡ 0

o
(mod 2) ,

j=i+1

determined the exact hypercube inducibility λ(E(d, i), d) in three small cases (E(3, 1),
E(4, 1), E(4, 2)) via ad hoc case analyses, proved the lower bound λ(E(d, i), d) ≥ i(Ki,d−i )
by reducing to complete bipartite graphs, and conjectured that equality holds for all 1 ≤ i < d
(Conjecture 9.4). We resolve this conjecture completely and unconditionally, proving in fact
the exact finite-dimension formula
Λ(E(d, i), n) = 2n−d I(Ki,d−i , n)


hmn − m
m
n−m i
n−d
=2
max
+ 1i̸=d−i
0≤m≤n
i
d−i
d−i
i
for every n ≥ d ≥ 3 and every 1 ≤ i < d, and hence λ(E(d, i), d) = i(Ki,d−i ) for the entire
infinite family. The proof rests on an elementary half-page join-graph local injection: at every
vertex v ∈ {0, 1}n of a coloring S ⊆ {0, 1}n , we construct a simple graph HS,v on [n]—the
complement of weight-2 pairs in S⊕v when v ∈ S, and the graph join KAv +GBv when v ∈
/ S—
such that every d-subcube containing v that induces E(d, i) maps pointwise to an induced
copy of Ki,d−i in HS,v . We pair this with a self-contained finite proof of Brown–Sidorenko’s
complete-bipartite extremality theorem via neighborhood-class Zykov symmetrization and
a two-line Vandermonde part-merge inequality. As immediate corollaries, we determine
infinitely many new exact hypercube inducibilities—including λ(E(5, 2)) = 5/8 (saturating
Goldwasser–Hansen’s
√ Conjecture 9.2 threshold), λ(E(5, 1)) = 5/12 (attained at the irrational
split x∗ = (3 − √ 3)/6), and the first proven irrational hypercube inducibility constant
λ(E(6, 1)) = (10 10 − 28)/9 ∈
/ Q—establish global extremal rigidity, and characterize the
exact boundary obstructions at d = 2 and for r ≥ 3 parity blocks. The core local and
algebraic building blocks—including the universal pointwise join-graph injection over all
n, d, i, S, the exact local-graph and lower-bound identities for SP , the binomial Zykov and
Vandermonde inequalities, local rigidity forcing, and the irrationality of λ(E(6, 1)) and of
the cubic E(8, 1) root—are formally proved in zero-dependency constructive Lean 4.31.0
(0 warnings, 0 sorry, 0 Classical.choice), backed by dual AST-audited zero-float stdlib
Python verifiers; the global double-counting, graph-level iteration, and asymptotic steps are
given in full in Sections 2–4.

1


1

Introduction

Let Qn denote the n-dimensional hypercube graph on vertex set {0, 1}n , where two binary vectors
are adjacent if they differ in exactly one coordinate. A d-dimensional subcube (d-subcube) of Qn
is specified by fixing n − d coordinates and
allowing the remaining d coordinates (the flip bits) to

vary arbitrarily; Qn contains exactly nd 2n−d distinct d-subcubes. Given a target configuration
H ⊆ {0, 1}d and a host vertex coloring S ⊆ {0, 1}n , a d-subcube C ⊆ {0, 1}n induces a copy of
H in S if there exists a hypercube automorphism φ ∈ Bd (coordinate permutation combined
with coordinate bit-flips) mapping C ∩ S onto H. Let Λ(H, S) denote the number of d-subcubes
inducing H in S, let Λloc (H, S, v) denote the number of d-subcubes containing a given vertex
v ∈ {0, 1}n that induce H in S, let Λ(H, n) := maxS⊆{0,1}n Λ(H, S), and define the finite-n
density and asymptotic hypercube inducibility constant by
ρ(H, n) :=

Λ(H, n)
n n−d ,
d 2

λ(H, d) := lim ρ(H, n),
n→∞

where the limit exists because ρ(H, n) is non-increasing in n ≥ d by averaging over (n − 1)subcubes [8].
Following Pippenger and Golumbic’s classical graph inducibility problem [9], Goldwasser and
Hansen [7, 8] initiated the systematic study of hypercube inducibility, later expanded through
flag-algebra SDP methods by Bodnár and Pikhurko [2], Alon, Axenovich, and Goldwasser [1],
and recent Q5 -lifted exact certificates [5, 6]. Beyond isolated small configurations in Q2 , Q3 , Q4 ,
Goldwasser and Hansen [8, Section 9.2] introduced the doubly-indexed infinite family of two-parity
configurations: for integers 1 ≤ i < d,
n

E(d, i) := (x1 , . . . , xd ) ∈ {0, 1} :
d

i
X

xj ≡ 0

(mod 2) and

j=1

d
X

xj ≡ 0

o

(mod 2) .

(1)

j=i+1

Notice that E(d, d − i) ∼
= E(d, i), E(3, 1) is the 3-cube configuration W2 (two antipodal vertices
in Q3 ), and E(4, 1) and E(4, 2) are the 4-cube configurations Z and Y of [8, Section 8].
For any simple graph F on d vertices and any integer n ≥ d, let ind(F, G) denote the
number of d-subsets D ⊆ V (G) whose induced subgraph G[D]
is isomorphic to F , let I(F, n) :=

max|V (G)|=n ind(F, G), and let i(F ) := limn→∞ I(F, n)/ nd be the graph inducibility of F . By a
foundational theorem of Brown and Sidorenko [4] (extending Bollobás, Nara, and Tachibana [3]),
for every complete bipartite graph Ki,d−i with d ≥ 3 and 1 ≤ i < d,
!

i(Ki,d−i ) =

max fd,i (x),

x∈[0,1/2]

fd,i (x) :=

d
i

xi (1 − x)d−i + 1i̸=d−i xd−i (1 − x)i .


(2)

n
Using the two-part even-parity coloring Sm := {x ∈ {0, 1}n : m
j=1 xj ≡
j=m+1 xj ≡ 0
(mod 2)}, Goldwasser and Hansen [8, Proposition 9.3] observed that λ(E(d, i), d) ≥ i(Ki,d−i )
for all 1 ≤ i < d, proved equality in the three cases E(3, 1) (3/4), E(4, 1) (1/2), and E(4, 2)
(3/8) via lengthy case-by-case arguments [8, Theorems 7.2, 8.1, 8.4], and posed the following
conjecture:

P

P

Conjecture 9.4 of Goldwasser and Hansen [8]. For all integers 1 ≤ i < d (with d ≥ 3),
λ(E(d, i), d) = i(Ki,d−i ).

1.1

Main Results

We resolve Conjecture 9.4 completely and unconditionally, establishing not merely the asymptotic
limit λ(E(d, i), d) = i(Ki,d−i ), but the exact finite-dimension extremal number Λ(E(d, i), n) for
every n ≥ d ≥ 3, together with a self-contained finite proof of complete-bipartite extremality,
global extremal rigidity, and the first exact irrational hypercube inducibility constants.
2


Theorem 1.1 (Universal Join-Graph Injection and Finite Global Bound). Let n ≥ d ≥ 2 and
1 ≤ i < d be integers, and let S ⊆ {0, 1}n be any vertex coloring. For each base vertex v ∈ {0, 1}n ,
define a simple graph HS,v on vertex set [n] = {1, . . . , n} as follows:
• If v ∈ S, put {u, w} ∈ E(HS,v ) if and only if v ⊕ eu ⊕ ew ∈
/ S.
• If v ∈
/ S, partition [n] = Av ⊔ Bv with Av := {u ∈ [n] : v ⊕ eu ∈ S} and Bv := [n] \ Av , and
let HS,v := KAv + GBv be the graph
join of an empty graph on Av with the graph GBv on
Bv 
Bv whose edges are {u, w} ∈ 2 with v ⊕ eu ⊕ ew ∈ S.
Then for every d-subset D ∈ [n]
d , if the d-subcube C(v, D) containing v with flip bits D induces
a copy of E(d, i) in S, the induced subgraph HS,v [D] is isomorphic to Ki,d−i . Consequently, for
every v ∈ {0, 1}n ,


Λloc (E(d, i), S, v) ≤ ind(Ki,d−i , HS,v ) ≤ I(Ki,d−i , n),

(3)

and globally over Qn ,
Λ(E(d, i), n) ≤ 2n−d I(Ki,d−i , n),

ρ(E(d, i), n) ≤

I(Ki,d−i , n)
n
d

(4)

.

Theorem 1.2 (Self-Contained Finite Complete-Bipartite Extremality). For all integers n ≥
d ≥ 3 and 1 ≤ i < d,
h m

I(Ki,d−i , n) = Ibip (Ki,d−i , n) := max

!

i

0≤m≤n

!

!

n−m
m
+ 1i̸=d−i
d−i
d−i

!

n−m i
. (5)
i

Moreover, any complete t-partite graph Kn1 ,...,nt with t ≥ 3 and n1 ≥ · · · ≥ nt ≥ 1 has strictly
fewer induced copies of Ki,d−i than the (t − 1)-partite graph obtained by merging (nt−1 , nt )
whenever the merged pair contributes at least one copy (and always at most as many).
Theorem 1.3 (Exact Finite Formula and Resolution of Conjecture 9.4). For all integers
n ≥ d ≥ 3 and 1 ≤ i < d:
1. For every bipartition [n] = P ⊔ P c with |P | = m, the two-parity coloring SP := {x ∈
{0, 1}n : |x ∩ P | ≡ |x ∩ P c | ≡ 0 (mod 2)} satisfies HSP ,v = KP,P c identically at every
vertex v ∈ {0, 1}n and attains the exact count Λ(E(d, i), SP ) = 2n−d ind(Ki,d−i , Km,n−m ).
2. The exact finite-n extremal number is
Λ(E(d, i), n) = 2n−d Ibip (Ki,d−i , n)
=2

n−d

max

h m

0≤m≤n

!

i

!

!

n−m
m
+ 1i̸=d−i
d−i
d−i

(6)

!

n−m i
.
i

3. Taking n → ∞ resolves Conjecture 9.4 of Goldwasser and Hansen [8] in full:
!

d
i

λ(E(d, i), d) = i(Ki,d−i ) = max

x∈[0,1/2]

xi (1 − x)d−i + 1i̸=d−i xd−i (1 − x)i .


(7)

Corollary 1.4 (New Exact Values, Conjecture 9.2 Saturation, and First Irrational Inducibility).
From Theorem 1.3, we obtain infinitely many new exact hypercube inducibilities (Table 1):
√

d  −d
2 for
• Balanced threshold (i ≥ (d − d)/2): λ(E(d, i), d) = di 21−d for i ̸= d − i and d/2
5
i = d − i. In particular, λ(E(5, 2)) = 8 (exact saturation of Goldwasser–Hansen’s Conjec5
35
7
ture 9.2 threshold 5/8), λ(E(6, 2)) = 15
32 , λ(E(6, 3)) = 16 , λ(E(7, 3)) = 64 , λ(E(8, 3)) = 16 ,
35
and λ(E(8, 4)) = 128 .
3


(a) Exact finite-n hypercube densities ½(E(d; i); n) = ¤(E(d; i); n)=(( nd )2n ¡ d )
E(5; 2) ! 58 (balanced, x ¤ = 12 )
¤
1
E(6; 2) ! 15
32 (balanced, x = 2 )

0.8

E(5; 1) ! 125

(asymmetric,

p

p

x ¤ = 3 ¡6 3

)

0.6
0.5
0.4
0.3

(b) Symmetry breaking & first irrational optimum in fd; i (x)
5
8

0.6

E(6; 1) ! 10 109 ¡ 28 ∉ ℚ (1st irrational)
¤
1
E(7; 2) ! 28
81 (asymmetric, x = 3 )

0.7

0.7

Asymptotic density fd; i (x)

Exact finite density ½(E(d; i); n)

0.9

p

10 10 ¡ 28 ∉
9

0.5

(Conj. 9.2 threshold)

ℚ
5
12

(asymmetric)

0.4
0.3
0.2

E(5; 2): max = 58 at x ¤ = 12
¤
1
E(6; 2): max = 15
32 at x = 2
E(5; 1): max = 125 at x ¤ ¼ 0:2113
E(6; 1): max ¼ 0:40253 ∉ ℚ at x ¤ ¼ 0:1678

0.1
5

10

15

20

25

Hypercube dimension n

30

35

0.0

40

0.0

0.1

0.2

0.3

0.4

Bipartition weight x = jP1 j=n 2 (0; 1=2]

0.5

Figure 1: (a) Exact finite-n hypercube densities ρ(E(d, i), n) = Ibip (Ki,d−i , n)/ nd from Theorem 1.3 converging to their exact limits λ(E(d, i), d) (dotted lines) for five newly resolved configurations in Q5 , Q6 , Q7 . (b) Asymptotic density curves fd,i (x) illustrating symmetry breaking
away from x = 1/2 at E(5, 1) (5/12), exact saturation of the Conjecture 9.2 √
threshold at E(5, 2)
(5/8), and the first exact irrational hypercube inducibility λ(E(6, 1)) = (10 10 − 28)/9 ∈
/ Q.


5
• Asymmetric rational optima: λ(E(5, 1)) = 12
(attained uniquely at the irrational partition
√

1
∗
ratio x∗ = 3−6 3 ) and λ(E(7, 2)) = 28
81 (attained at x = 3 ).

• First irrational hypercube inducibilities:
√
10 10 − 28
λ(E(6, 1)) =
∈
/ Q,
√ 9
35 5 − 77
∈
/ Q,
λ(E(8, 2)) =
4

√
28 10 − 35
λ(E(7, 1)) =
∈
/ Q,
135

and λ(E(8, 1)) ≈ 0.3926992422 is a cubic algebraic irrational (exact algebraic degree 3,
minimal polynomial 256λ3 − 62,523λ2 + 6,912λ + 6,912 = 0, attained at the degree-6 optimal
split x∗ ≈ 0.12500638).
Theorem 1.5 (Global Extremal Rigidity). Let n ≥ d ≥ 3 and 1 ≤ i < d. Suppose S ⊆ {0, 1}n is
a coloring with Λ(E(d, i), S) = Λ(E(d, i), n) such that every n-vertex graph achieving I(Ki,d−i , n)
is complete bipartite (verified exhaustively for all 17 pairs with 3 ≤ d ≤ n ≤ 6). Then S is
isomorphic under Bn to Sm for an optimal split m ∈ {1, . . . , n − 1}; equivalently, there exist a
bipartition [n] = P ⊔ P c (|P | = m) and (p1 , p2 ) ∈ {0, 1}2 such that x ∈ S ⇐⇒ |x ∩ P | ≡ p1
(mod 2) and |x ∩ P c | ≡ p2 (mod 2).

2

Proof of Theorem 1.1: The Join-Graph Local Injection

We first record the exact parity characterization of Bd -copies of E(d, i) containing a base vertex
v ∈ {0, 1}n .
Lemma 2.1 (Parity-Signature Characterization). Let v ∈ {0, 1}n and D ∈ [n]
d . The d-subcube
C(v, D) := {v ⊕ 1X : X ⊆ D} induces a copy of E(d, i) in S ⊆ {0, 1}n if and only if there exist
a bipartition D = I ⊔ J with |I| = i, |J| = d − i, and a parity pair (pI , pJ ) ∈ {0, 1}2 such that
for every X ⊆ D,


v ⊕ 1X ∈ S ⇐⇒ |X ∩ I| ≡ pI

(mod 2) and |X ∩ J| ≡ pJ
4

(mod 2).

(8)


Proof. Every hypercube automorphism φ ∈ Bd permutes the d coordinates of D (mapping
{1, . . . , i} to some i-subset I ⊆ D and {i + 1, . . . , d} to J = D \ I) and XORs with a fixed vector
P
c ∈ {0, 1}d . Translating by c shifts the mod-2 sum on I by pI := u∈I cu (mod 2) and on J
P
by pJ := w∈J cw (mod 2). Conversely, any (I, J, pI , pJ ) is realized by choosing c with the
corresponding block parities (possible because |I| = i ≥ 1 and |J| = d − i ≥ 1).
Proof of Theorem 1.1. Fix v ∈ {0, 1}n and let D ∈ [n]
d be any flip-bit set such that C(v, D)
induces a copy of E(d, i) in S. By Lemma 2.1, there exist a partition D = I ⊔J (|I| = i, |J| = d−i)
and (pI , pJ ) ∈ {0, 1}2 satisfying (8). We verify directly that for all distinct u, w ∈ D,


{u, w} ∈ E(HS,v ) ⇐⇒ (u ∈ I, w ∈ J) or (u ∈ J, w ∈ I),
so HS,v [D] ∼
= Ki,d−i . By (8) applied to X = ∅, v ∈ S holds if and only if (pI , pJ ) = (0, 0).
Case 1: v ∈ S, so (pI , pJ ) = (0, 0). For any distinct u, w ∈ D, applying (8) to X = {u, w} gives
v ⊕ eu ⊕ ew ∈ S if and only if (|{u, w} ∩ I|, |{u, w} ∩ J|) ∈ {(2, 0), (0, 2)}, i.e., u and w lie in the
same part of I ⊔ J. By definition of HS,v when v ∈ S, {u, w} ∈ E(HS,v ) ⇐⇒ v ⊕ eu ⊕ ew ∈
/ S,
∼
which holds precisely when one of u, w lies in I and the other lies in J. Thus HS,v [D] = Ki,d−i .
Case 2: v ∈
/ S, so (pI , pJ ) ∈ {(1, 0), (0, 1), (1, 1)}. Recall that Av = {u ∈ [n] : v ⊕ eu ∈ S},
Bv = [n] \ Av , and HS,v = KAv + GBv .
• Subcase 2a: (pI , pJ ) = (1, 0). Applying (8) to X = {u} (u ∈ D) yields v ⊕ eu ∈ S ⇐⇒ u ∈
I, hence I ⊆ Av and J ⊆ Bv . For any distinct u, w ∈ J ⊆ Bv , (|{u, w} ∩ I|, |{u, w} ∩ J|) =
(0, 2) ≡ (0, 0) ̸= (1, 0), so v ⊕ eu ⊕ ew ∈
/ S; thus J is an independent set in GBv . Since Av is
independent in HS,v and all edges between Av and Bv are present in the join KAv + GBv ,
we obtain HS,v [D] ∼
= Ki,d−i .
• Subcase 2b: (pI , pJ ) = (0, 1). By identical symmetry with I and J swapped, J ⊆ Av ,
I ⊆ Bv , and I is independent in GBv , whence HS,v [D] ∼
= Ki,d−i .
• Subcase 2c: (pI , pJ ) = (1, 1). For every u ∈ D, (|{u}∩I|, |{u}∩J|) ∈ {(1, 0), (0, 1)} =
̸ (1, 1),
so v ⊕ eu ∈
/ S, whence D ⊆ Bv . For any distinct u, w ∈ D, applying (8) to X = {u, w}
gives v ⊕ eu ⊕ ew ∈ S ⇐⇒ (|{u, w} ∩ I|, |{u, w} ∩ J|) = (1, 1), i.e., one of u, w lies in I
and the other lies in J. By definition of GBv , HS,v [D] = GBv [D] ∼
= Ki,d−i .
In all four cases, the map C(v, D) 7→ D is an injection from the set of d-subcubes containing v
that induce E(d, i) into the set of induced copies of Ki,d−i in HS,v , proving (3). Finally, every
d-subcube of Qn contains exactly 2d vertices, so double counting pairs (v, C) with v ∈ C and C
inducing E(d, i) gives
2d Λ(E(d, i), S) =

X

Λloc (E(d, i), S, v) ≤ 2n I(Ki,d−i , n).

v∈{0,1}n

Dividing by 2d (and by

n n−d
) yields (4).
d 2

Remark 2.2 (Why the Join Graph Unifies Ten Pages of Case Analysis). In [8, Theorems 7.2,
8.1, 8.4], the case v ∈
/ S was analyzed by separately counting Subcases 2a–2b (Type I) and
Subcase 2c (Type II) in terms of the edge count of GBv and bounding their sum via ad hoc graph
inequalities such as Turán’s theorem on auxiliary triangle-free graphs. Viewing the sum instead
as induced copies of Ki,d−i inside the single join graph KAv + GBv eliminates all edge-count
trade-offs in one stroke and applies uniformly to every (d, i).

5


3

Self-Contained Finite Complete-Bipartite Extremality and
Proof of Theorem 1.3

To make our resolution of Conjecture 9.4 and the finite-n identity (6) completely self-contained—
and directly formalizable without external dependencies in Lean 4—we give a short, purely
elementary finite proof of Theorem 1.2 (originally due to Brown and Sidorenko [4], building on
Zykov [10]).
Lemma 3.1 (Neighborhood-Class Zykov Symmetrization). Let r, s ≥ 1 and let G be any simple
graph on n vertices. Partition V (G) into neighborhood-equivalence classes (u ≡ v ⇐⇒ NG (u) =
NG (v)). If there exist two distinct equivalence classes C1 , C2 (of sizes k1 , k2 ≥ 1) with no edges
between them, let G1→2 (resp. G2→1 ) be the graph obtained by replacing every vertex in C2 by a
non-adjacent clone of C1 (resp. replacing C1 by clones of C2 ). Then
k1 ind(Kr,s , G1→2 ) + k2 ind(Kr,s , G2→1 ) ≥ (k1 + k2 ) ind(Kr,s , G).

(9)

Consequently, max ind(Kr,s , G1→2 ), ind(Kr,s , G2→1 ) ≥ ind(Kr,s , G) with strictly fewer equivalence classes. Iterating at most n times yields a complete multipartite graph Kn1 ,...,nt with
ind(Kr,s , Kn1 ,...,nt ) ≥ ind(Kr,s , G).


Proof. Because C1 ∪ C2 is an independent set in G, any induced copy D of Kr,s in G meeting
C1 ∪ C2 must place all vertices of T := D ∩ (C1 ∪ C2 ) inside a single bipartition class of
Kr,s , while the remaining vertices of that class (if any) and the entire opposite class lie in
W := D \ (C1 ∪ C2 ) ⊆ V \ (C1 ∪ C2 ). Hence t := |T | ranges over 1 ≤ t ≤ max(r, s).
Fix any integer 1 ≤ t ≤ max(r, s) and let u1 ∈ C1 , u2 ∈ C2 be representatives. For
j ∈ {1, 2}, define at (Cj ) to be the number of (r + s − t)-subsets W ⊆ V \ (C1 ∪ C2 ) that
form an induced copy of Kr,s together with t pairwise non-adjacent clones of uj (even if
kj < t): explicitly, W admits a bipartition W = Wadj ⊔ Wsame into independent sets with
all edges between them, (|Wadj |, |Wsame |) ∈ {(r, s − t), (s, r − t)} (with non-negative entries),
Wadj ⊆ NG (Cj ), and Wsame ⊆ V \(C1 ∪C2 ∪NG (Cj )). Define at (C1 , C2 ) to be the number of such
W that satisfy this condition simultaneously for C1 and C2 (i.e., Wadj ⊆ NG (C1 ) ∩ NG (C2 ) and
Wsame ⊆ V \ (C1 ∪ C2 ∪ NG (C1 ) ∪ NG (C2 ))). For every mixed t-subset T ⊆ C1 ∪ C2 (|T ∩ C1 | ≥ 1
and |T ∩ C2 | ≥ 1), T ∪ W induces Kr,s in G if and only if W belongs to the family counted
by at (C1 , C2 )—independently of the split (|T ∩ C1 |, |T ∩ C2 |)—and direct set inclusion yields
at (C1 , C2 ) ≤ min(at (C1 ), at (C2 )).
Copies disjoint from C1 ∪ C2 are identical in G, G1→2 , G2→1 . For each 1 ≤ t ≤ max(r, s), the
exact contribution of copies with |D ∩ (C1 ∪ C2 )| = t is (with the convention kt = 0 whenever
k < t)
 k +k
k1
k2
k1
k2 
1
2
at (C1 ) +
at (C2 ) +
−
−
at (C1 , C2 ),
t
t
t
t
t
!

TG (t) =

!

!

!

!

2
2
whereas T1→2 (t) = k1 +k
at (C1 ) and T2→1 (t) = k1 +k
at (C2 ). For every t ≥ 1, the elementary
t
t
m
m−1
absorption identity t t = m t−1 yields


k1

k1 + k2
t

!


k1 (k1 + k2 ) k1 + k2 − 1
=
t
t−1

!

k1 (k1 + k2 ) k1 − 1
≥
t
t−1

!

!

k1
= (k1 + k2 )
,
t

(10)

2
and symmetrically k2 k1 +k
≥ (k1 + k2 ) kt2 . Writing at (Cj ) = at (C1 , C2 ) + δj with δj ≥ 0 gives
t


k1 + k2
k1 
− (k1 + k2 )
δ1
t
t
!


k1 T1→2 (t) + k2 T2→1 (t) − (k1 + k2 )TG (t) = k1


+ k2

6

!

k1 + k2
k2 
− (k1 + k2 )
δ2 ≥ 0.
t
t
!

!


Summing over all 1 ≤ t ≤ max(r, s) proves (9). Merging C1 and C2 into a single neighborhood
class strictly reduces the number of classes, so the iteration terminates in at most n steps at a
graph whose classes are pairwise completely adjacent, i.e., a complete multipartite graph.
Lemma 3.2 (Two-Line Vandermonde Part-Merge). Let 1 ≤ r ≤ s with r + s ≥ 3 (so s ≥ 2),
and let Kn1 ,...,nt be a complete t-partite graph with t ≥ 3 and n1 ≥ n2 ≥ · · · ≥ nt ≥ 1. Merging
the two smallest parts a := nt−1 and b := nt into a single part of size a + b increases ind(Kr,s , ·)
by Ga,b − La,b ≥ 0, with strict inequality whenever La,b > 0 (and always strictly for r = 1, s = 2).
Proof. Set c := n1 , so c ≥ a ≥ b ≥ 1. Merging parts a and b loses La,b = ar sb + 1r̸=s as rb
copies between those two parts and gains at least the new copies paired with the largest part c:
 

!

Ga,b ≥

!

a+b
a
b
−
−
.
k
k
k
!

c
c
∆s (a, b) + 1r̸=s
∆r (a, b),
r
s

∆k (a, b) :=

By Vandermonde’s identity, for every k ≥ 2, ∆k (a, b) =

Pk−1 a
j=1 j

 

!

!

b 
b 
b 
b
k−j ≥ a k−1 ≥ b k−1 ≥ k k ,

b
b
where the last step is k kb = (b − k + 1) k−1
≤ b k−1
. We check all four regimes:


• r = s ≥ 2: Ga,b ≥ rc ∆r (a, b) ≥ ar · r rb = r La,b ≥ 2 La,b .


b
a
• r = 1, s = 2: ∆2 (a, b) = ab and ∆1 (a, b) = 0, so Ga,b ≥ c·ab > a+b−2
2 ab = a 2 +b 2 = La,b
strictly since 2c ≥ a + b > a + b − 2.


• r = 1, s ≥ 3: Keeping
both end terms j = 1 and j = s − 1 of Vandermonde gives
b 
a 
∆s (a, b) ≥ a s−1
+ b s−1
, so
!

!

!

!


b
a
b
a
Ga,b ≥ c a
+b
≥a·s
+b·s
s−1
s−1
s
s

= s La,b ≥ 3 La,b .

• 2 ≤ r < s (s ≥ 3): Ga,b ≥ ar · s sb + as · r rb ≥ 2 La,b .


In every case Ga,b ≥ La,b , with strict inequality whenever La,b > 0 (and always for K1,2 ).
Proof of Theorems 1.2 and 1.3. Theorem 1.2 follows immediately by combining Lemma 3.1 with
repeated application of Lemma 3.2 down to t = 2 parts.
For Theorem 1.3(1), let [n] = P ⊔ P c with |P | = m, and let SP = {x ∈ {0, 1}n : |x ∩ P | ≡
|x ∩ P c | ≡ 0 (mod 2)}. For any v ∈ {0, 1}n , set p1 := |v ∩ P | (mod 2) and p2 := |v ∩ P c | (mod 2).
A direct check of the four cases of (p1 , p2 ) ∈ {0, 1}2 shows:
• (0, 0) (v ∈ SP ): v ⊕ eu ⊕ ew ∈
/ SP
HSP ,v = KP,P c .

⇐⇒

u, w lie in opposite blocks of P ⊔ P c , so

• (1, 0) (v ∈
/ SP ): Av = P , Bv = P c , and E(GBv ) = ∅, so HSP ,v = KP + KP c = KP,P c .
• (0, 1) (v ∈
/ SP ): symmetrically Av = P c , Bv = P , E(GBv ) = ∅, so HSP ,v = KP,P c .
• (1, 1) (v ∈
/ SP ): Av = ∅, Bv = [n], and v ⊕ eu ⊕ ew ∈ SP ⇐⇒ u, w lie in opposite blocks
c
of P ⊔ P , so HSP ,v = GBv = KP,P c .
Hence HSP ,v = KP,P c at every vertex v ∈ {0, 1}n , so Theorem 1.1 yields the upper bound
Λloc (E(d, i), SP , v) ≤ ind(Ki,d−i , KP,P c ). Conversely, every d-subset D = I ⊔ J inducing Ki,d−i
in KP,P c has I ⊆ P and J ⊆ P c (or vice versa), so C(v, D) satisfies (8) with (pI , pJ ) = (p1 , p2 )
(or (p2 , p1 )) and thus induces E(d, i) in SP . Therefore Λloc (E(d, i), SP , v) = ind(Ki,d−i , Km,n−m )
at every vertex v; summing over all 2n vertices and dividing by 2d gives Λ(E(d, i), SP ) =
2n−d ind(Ki,d−i , Km,n−m ).
Combining this exact lower bound maximized
over m ∈ {0, . . . , n} with Theorem 1.1 (4)
n n−d
and Theorem 1.2 yields (6). Dividing (6) by d 2
and letting n → ∞ (writing m = ⌊xn⌋,
m n−m n
d i
d−i
x ∈ [0, 1/2], so i d−i / d → i x (1 − x)
uniformly on [0, 1/2]) proves (7) and settles
Conjecture 9.4 of [8].
7


Table 1: Exact hypercube inducibility constants λ(E(d, i), d) = i(Ki,d−i ) for 3 ≤ d ≤ 8 from
Theorem 1.3. Entries marked † were proved earlier in [8]; all 12 entries with d ≥ 5 are newly
established here, including the first exact irrational hypercube inducibilities.
E(d, i)

Graph

Optimal split x∗

Exact λ(E(d, i), d)

Decimal

Type

†

E(3, 1)
E(4, 1)†
E(4, 2)†

K1,2
K1,3
K2,2

1/2
1/2
1/2

3/4
1/2
3/8

0.7500000000
0.5000000000
0.3750000000

Balanced rational
Balanced rational
Balanced rational

E(5, 1)
E(5, 2)

K1,4
K2,3

5/12
5/8

0.4166666667
0.6250000000

Asym. rational
Balanced (Conj. 9.2!)

E(6, 1)
E(6, 2)
E(6, 3)

K1,5
K2,4
K3,3

15/32
5/16

0.4025307335
0.4687500000
0.3125000000

1st irrational
Balanced rational
Balanced rational

E(7, 1)
E(7, 2)
E(7, 3)
E(8, 1)

K1,6
K2,5
K3,4
K1,7

28/81
35/64
deg-3 algebraic

0.3966205517
0.3456790123
0.5468750000
0.3926992422

Irrational
Asym. rational
Balanced rational
Cubic irrational

E(8, 2)
E(8, 3)
E(8, 4)

K2,6
K3,5
K4,4

7/16
35/128

0.3155948031
0.4375000000
0.2734375000

Irrational
Balanced rational
Balanced rational

√
(3 − 3)/6
1/2 √
1
2 −

√
6 10−15
6

1
2 −

√
60 10−75
30

1/2
1/2 √

√
10 10−28
9

1/3
1/2
deg-6√(x∗ ≈ 0.1250)
√

1
2 −

1/2
1/2

5−2
2

√
28 10−35
135

√
35 5−77
4

4

Exact Values, First Irrational Inducibility, and Extremal Rigidity

4.1

Symmetry Breaking and Irrationality of λ(E(6, 1))

Expanding fd,i ( 12 + t) around t = 0 yields the second-order coefficient proportional to 2 2i +

d−i
− i) = (d − 2i)2 − d, giving the exact local concavity condition (d − 2i)2 ≤ d, i.e.,
2 − i(d
√
i ≥ (d − d)/2 (which Brown and Sidorenko [4] proved is also globally sufficient for x∗ = 12
to maximize fd,i (x) on [0, 1/2]). Table 1 compiles the exact inducibility constants for all 15
configurations with 3 ≤ d ≤ 8 and 1 ≤ i ≤ ⌊d/2⌋, of which 12 are newly proved exact by
Theorem 1.3.


Proof of Corollary 1.4 for E(5, 1) and E(6, 1). Set u := x(1 − x) ∈ [0, 1/4]. For E(5, 1), x3 +
5
5
(1 − x)3 = 1 − 3u, so f5,1 (x) = 5u(1 − 3u) satisfies 12
− f5,1 (x) = 12
(6u − 1)2 ≥ 0, with unique
√

5
maximum 12
at u = 61 , i.e., x∗ = 3−6 3 .
For E(6, 1), x4 + (1 − x)4 = (1 − 2u)2 − 2u2 = 1 − 4u + 2u2 , so f6,1 (x) = 6u(1 − 4u + 2u2 ) on
u ∈ [0, 1/4]. Differentiating
with respect to u gives 6(1 − 8u + 6u2 ) = 0, whose unique root in
√
∗
[0, 1/4] is u = (4 − 10)/6 ≈ 0.139620, attaining the strict global maximum
√
10 10 − 28
∗
∗
∗ 2
λ(E(6, 1)) = 6u (1 − 4u + 2(u ) ) =
≈ 0.4025307335.
9
√
Its minimal polynomial is 9λ2 + 56λ − 24 = 0, i.e., (9λ + 28)2 = 1000 = 10 · 102 ; since √10 ∈
/ Q,
2 ) peaks at u∗ = (5 − 10)/15
λ(E(6, 1)) is strictly
irrational.
Similarly,
f
(x)
=
7u(1
−
5u
+
5u
7,1
√
√
2 (1 − 4u + 2u2 ) peaks at u∗ = (3 − 5)/4 with
with value
(28
10
−
35)/135,
and
f
(x)
=
28u
8,2
√
value (35 5 − 77)/4. Finally, for E(8, 1), x6 + (1 − x)6 = (1 − 3u)2 − 2u3 = 1 − 6u + 9u2 − 2u3
gives f8,1 (x) = 8u(1 − 6u + 9u2 − 2u3 ) with derivative −8(8u3 − 27u2 + 12u − 1). The cubic
8u3 − 27u2 + 12u − 1 has no rational root (Lean theorem E81_cubic_no_rational_root)
∗
and is therefore irreducible
q over Q, with unique root u ≈ 0.10937978 ∈ (0, 1/4) (giving the

degree-6 split x∗ = 12 −

1
∗
4 − u ≈ 0.12500638).

8

Reducing f8,1 (u∗ ) modulo the cubic yields


9
∗ 2
∗
∗
λ(E(8, 1)) = 147
4 (u ) − 21u + 4 ∈ Q(u ) \ Q, a cubic algebraic irrational (exact degree 3) with
minimal polynomial 256λ3 − 62,523λ2 + 6,912λ + 6,912 = 0.

4.2

Proof of Theorem 1.5: Global Extremal Rigidity

Proof of Theorem 1.5. Suppose S ⊆ {0, 1}n achieves Λ(E(d, i), S) = 2n−d I(Ki,d−i , n) > 0. Then
equality must hold in (3) at every vertex v ∈ {0, 1}n : HS,v is an extremal graph for I(Ki,d−i , n)—
hence complete bipartite KP1 (v),P2 (v) with non-empty parts P1 (v), P2 (v) by hypothesis—and
every induced copy D of Ki,d−i in HS,v must arise from a good d-subcube C(v, D) inducing
E(d, i) in S. In particular, whenever v ∈ S, every coordinate u ∈ [n] lies in at least one induced
copy D of Ki,d−i in HS,v (since I(Ki,d−i , n) > 0 implies |P1 (v)|, |P2 (v)| ≥ min(i, d − i) ≥ 1 and
max(|P1 (v)|, |P2 (v)|) ≥ max(i, d − i)), forcing v ⊕ eu ∈
/ S for every u ∈ [n].
Note first an elementary structural fact (Lean theorem complete_bipartite_determined_
by_one_vertex): if a complete bipartite graph H = KQ,Qc on [n] satisfies NH (u1 ) = P c for a
single vertex u1 ∈ P , then H = KP,P c identically.
Since Λ(E(d, i), S) > 0 and E(d, i) ̸= ∅, choose a base vertex v0 ∈ S and set P := P1 (v0 ),
P c := P2 (v0 ) (both non-empty). For any vertex x ∈ {0, 1}n , write its relative parity as
π(x) := (|(x⊕v0 )∩P | mod 2, |(x⊕v0 )∩P c | mod 2) ∈ {0, 1}2 , and denote by dH (x, v0 ) := |x⊕v0 |
its Hamming distance from v0 . We prove by strong induction on k = 0, 1, . . . , n that every vertex
y with dH (y, v0 ) ≤ k satisfies the four properties:
(i) y ∈ S ⇐⇒ π(y) = (0, 0);
(ii) HS,y = KP,P c ;
(iii) if π(y) = (1, 0) then Ay = P , By = P c , E(GBy ) = ∅; if π(y) = (0, 1) then Ay = P c ,
By = P , E(GBy ) = ∅;
(iv) if π(y) = (1, 1) then Ay = ∅, By = [n], and GBy = KP,P c .
Base case k = 0 (y = v0 ). Properties (i)–(iv) hold immediately since v0 ∈ S, π(v0 ) = (0, 0),
and HS,v0 = KP,P c .
Inductive step k → k + 1 (0 ≤ k < n). Assume (i)–(iv) hold for all vertices at Hamming
distance ≤ k from v0 , and let y ∈ {0, 1}n have dH (y, v0 ) = k + 1 ≥ 1.
Step A (Verification of (i) for y):
• If π(y) = (1, 0) (resp. (0, 1)), then (y ⊕ v0 ) ∩ P ̸= ∅ (resp. (y ⊕ v0 ) ∩ P c ̸= ∅). Picking u1
in that non-empty set gives x := y ⊕ eu1 with dH (x, v0 ) = k and π(x) = (0, 0). By (i) at
distance k, x ∈ S, so every weight-1 neighbor of x lies outside S; hence y = x ⊕ eu1 ∈
/ S.
• If π(y) = (0, 0), then dH (y, v0 ) = k + 1 ≥ 2 and |(y ⊕ v0 ) ∩ P | and |(y ⊕ v0 ) ∩ P c | are both
even, so at least one of them is ≥ 2. Pick distinct u1 , u2 in the same block of (y ⊕ v0 )
(either both in P or both in P c ), and set z := y ⊕ eu1 ⊕ eu2 . Then dH (z, v0 ) = k − 1 ≤ k
and π(z) = (0, 0), so by (i)–(ii) we have z ∈ S and HS,z = KP,P c . Since u1 , u2 lie in the
same part of P ⊔ P c , {u1 , u2 } ∈
/ E(HS,z ), whence y = z ⊕ eu1 ⊕ eu2 ∈ S.
• If π(y) = (1, 1), then dH (y, v0 ) ≥ 2 and there exist u1 ∈ (y ⊕ v0 ) ∩ P and w1 ∈ (y ⊕ v0 ) ∩ P c .
Setting z := y ⊕ eu1 ⊕ ew1 gives dH (z, v0 ) = k − 1 ≤ k and π(z) = (0, 0), so z ∈ S and
HS,z = KP,P c . Since {u1 , w1 } ∈ E(HS,z ), we obtain y = z ⊕ eu1 ⊕ ew1 ∈
/ S.
Step B (Verification of (ii)–(iv) for y):
• Case π(y) = (1, 0) (and symmetrically (0, 1)): Pick u1 ∈ (y ⊕ v0 ) ∩ P and let x := y ⊕ eu1 ,
so dH (x, v0 ) = k, x ∈ S, and HS,x = KP,P c . For u = u1 , y ⊕ eu1 = x ∈ S. For u ̸= u1 ,
y ⊕ eu = x ⊕ eu1 ⊕ eu ∈ S ⇐⇒ {u1 , u} ∈
/ E(HS,x ) ⇐⇒ u ∈ P . Hence Ay = P and
9


By = P c . Since HS,y = KP + GP c is complete bipartite and already contains all edges
between the non-empty set P and P c , GP c cannot have any edge (which would create a
triangle with u1 ∈ P ); therefore E(GP c ) = ∅ and HS,y = KP,P c .
• Case π(y) = (0, 0): Here y ∈ S and k + 1 ≥ 2. Pick any u1 ∈ y ⊕ v0 ; without loss of
generality u1 ∈ P (the case u1 ∈ P c is identical). Then x := y ⊕ eu1 has dH (x, v0 ) = k and
π(x) = (1, 0), so by (iii) at distance k we have Ax = P . Because y ∈ S, for every w ̸= u1
we have {u1 , w} ∈ E(HS,y ) ⇐⇒ y ⊕ eu1 ⊕ ew ∈
/ S ⇐⇒ x ⊕ ew ∈
/ S ⇐⇒ w ∈
/ Ax =
P ⇐⇒ w ∈ P c . Thus NHS,y (u1 ) = P c . Since HS,y is complete bipartite, our single-vertex
determination lemma forces HS,y = KP,P c .
• Case π(y) = (1, 1): Here y ∈
/ S and there exist u1 ∈ (y ⊕ v0 ) ∩ P and w1 ∈ (y ⊕ v0 ) ∩ P c .
Let x1 := y ⊕ eu1 (distance k, π(x1 ) = (0, 1)) and x2 := y ⊕ ew1 (distance k, π(x2 ) = (1, 0)).
By (iii) at distance k, Ax1 = P c , Bx1 = P , E(GBx1 ) = ∅, and Ax2 = P , Bx2 = P c ,
E(GBx2 ) = ∅. For u = u1 , y ⊕ eu1 = x1 ∈
/ S; for any u ∈ P \ {u1 }, both u1 , u ∈ Bx1 and
E(GBx1 ) = ∅ imply y ⊕ eu = x1 ⊕ eu1 ⊕ eu ∈
/ S. Symmetrically, using x2 and E(GBx2 ) = ∅,
y ⊕ ew ∈
/ S for every w ∈ P c . Hence Ay = ∅, By = [n], and HS,y = GBy . Finally, for every
w ̸= u1 , {u1 , w} ∈ E(HS,y ) ⇐⇒ y ⊕ eu1 ⊕ ew ∈ S ⇐⇒ x1 ⊕ ew ∈ S ⇐⇒ w ∈ Ax1 = P c ,
so NHS,y (u1 ) = P c . Since HS,y is complete bipartite, HS,y = KP,P c .
This closes the induction for all k = 0, . . . , n, proving that S is the exact translated two-parity
coloring on P ⊔ P c .

4.3

Exact Boundary Phenomena: d = 2 and r ≥ 3 Parity Blocks

Theorem
1.1 holds for d = 2, i = 1 (E(2, 1) = {(0, 0)}), yielding Λ(E(2, 1), n) ≤ 2n−2 I(K1,1 , n) =

2n−2 n2 , which is strictly loose because K1,1 = K2 is maximized by Kn rather than a bipartite
graph (indeed λ(E(2, 1), 2) = λ(2, 1) ≤ 0.67763544 < 1 [5]).
P
Likewise, consider the r-part generalization E(d; i1 , . . . , ir ) := {x ∈ {0, 1}d : j∈It xj ≡ 0
(mod 2) ∀t = 1, . . . , r} (r ≥ 3). At any vertex v ∈ S, weight-2 non-members still produce an
exact injection into induced copies of Ki1 ,...,ir . However, at v ∈
/ S with exactly one odd block
parity (1, 0, . . . , 0), we have Av = I1 and Bv = I2 ⊔ · · · ⊔ Ir , while every weight-2 flip inside
Bv preserves parity (1, 0, . . . , 0) and hence lies outside S. Consequently GBv is empty and
weight-2 graph edges cannot separate I2 , . . . , Ir (verified explicitly for E(3; 1, 1, 1) = {(0, 0, 0)}
in verify_zero_float.py).
Open Problem 4.1 (Multi-Parity Hypercube Inducibility for r ≥ 3). Does λ(E(d; i1 , . . . , ir ), d) =
i(Ki1 ,...,ir ) hold for r ≥ 3 parity blocks when d ≥ r + 1, perhaps via a weight-3 hypergraph
extension of the join-graph injection at vertices v ∈
/ S?

5

Universal Formal Verification in Lean 4 and Independent
Audits

The companion MIT-licensed repository
https://github.com/lluiseriksson/hypercube-two-parity-conjecture
provides three independent verification layers run continuously in Ubuntu GitHub Actions CI:
1. Zero-dependency constructive Lean 4.31.0 formalization (under lean/): compiles with -DwarningAsError=true, zero warnings, zero sorry/admit/native_decide,
and zero use of Classical.choice (only propext and Quot.sound, audited across all
15 #print axioms statements in Main.lean). Lean universally proves the core local
and algebraic building blocks for all n, d, i, S: the pointwise injection of Theorem 1.1
10


(join_graph_injection), exact local-graph and lower-bound identities for SP , the binomial convexity and weighted sum inequality underlying Lemma 3.1 (for all t ≥ 1),
all four regimes of Lemma 3.2, the local constancy and single-vertex complete-bipartite
determination lemmas supporting Theorem
√ 1.5, the universal E(5, 1) completed-square
proof, the irrationality of λ(E(6, 1)) = (10 10 − 28)/9, and the irreducibility of the E(8, 1)
cubic 8u3 − 27u2 + 12u − 1 = 0. The finite-set double-counting step (4), graph-level
class-merging iteration, full Hamming-distance induction, and asymptotic limit n → ∞ (7)
are given in full in Sections 2–4.
2. Primary AST-audited zero-float stdlib verifier (verify/verify_zero_float.py,
6/6 PASS): scans all 216 = 65,536 colorings of Q4 for E(3, 1), E(4, 1), E(4, 2) (confirming
exact Λ, 0 injection violations across 100% of all 65,536 colorings, and 100% global
uniqueness of Sm ); scans all 33,864 graphs on n ∈ {3, 4, 5, 6} across all 17 pairs (n, Ki,d−i ) (0
non-bipartite extremizers); checks all 28,452 multipartite integer partitions for d ≤ 7, n ≤ 20;
checks
√ HSm ,v√= Km,n−m and exact counts on Q5 , Q6 , Q7 ; and verifies Table 1 in exact Q,
Q( 10), Q( 5), and cubic-field arithmetic modulo 8u3 − 27u2 + 12u − 1.
3. Independent cross-verifier (verify/verify_cross_and_algebra.py, 5/5 PASS): verifies Bd -orbit equivalence verbatim for d ≤ 5, checks Lemma 3.1 on 200 explicit nonmultipartite graphs, stress-tests single-vertex rigidity across all 32 vertices of Q5 , and
verifies the Brown–Sidorenko curvature law (d − 2i)2 − d and finite-n optima.

References
[1] Noga Alon, Maria Axenovich, and John Goldwasser.
arXiv:2410.20498, 2024.

On hypercube statistics.

[2] Levente Bodnár and Oleg Pikhurko. Some exact values of the inducibility and statistics
constants for hypercubes. arXiv:2503.03408, 2025.
[3] Béla Bollobás, Chie Nara, and Shun ichi Tachibana. The maximal number of induced
complete bipartite graphs. Discrete Mathematics, 62(3):271–275, 1986.
[4] Jason I. Brown and Alexander Sidorenko. The inducibility of complete bipartite graphs.
Journal of Graph Theory, 18(6):629–645, 1994.
[5] Lluis Eriksson. Breaking Baber’s 24/35 barrier for λ(2, 1) and all seven open hypercube
statistics bounds in dimensions ≤ 4 via exact Q5 -lifted flag algebras. AIRR.SCIENCE,
Record ARR-2026-3Q7A5NDYMH9SFR8D, 2026.
[6] Lluis Eriksson. Exact resolution of the 3-cube cherry inducibility λ(w5 ) = 1/3 via a
zero-gap rational Q5 -lifted flag-algebra certificate. AIRR.SCIENCE, Record ARR-202611QVZC45VD9VWBW5, 2026.
[7] John Goldwasser and Ryan Hansen. Maximum density of vertex-induced perfect cycles and paths in the hypercube. Discrete Mathematics, 344(11):112573, 2021. Preprint
arXiv:2009.09037.
[8] John Goldwasser and Ryan Hansen. Inducibility in the hypercube. Journal of Graph Theory,
105(4):501–522, 2024. Preprint arXiv:2209.04740.
[9] Nicholas Pippenger and Martin C. Golumbic. The inducibility of graphs. Journal of
Combinatorial Theory, Series B, 19(3):189–203, 1975.
[10] Alexander A. Zykov. On some properties of linear complexes. Matematicheskii Sbornik,
24(66)(2):163–188, 1949.
11
