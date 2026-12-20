# Exact Real-Cone Entrywise Power Critical Exponents for Cycles and Bipartite Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4KDADTXXQZ9YBS2J/](https://airr.science/papers/ARR-2026-4KDADTXXQZ9YBS2J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4KDADTXXQZ9YBS2J/ARR-2026-4KDADTXXQZ9YBS2J-v1.pdf](https://airr.science/papers/ARR-2026-4KDADTXXQZ9YBS2J/ARR-2026-4KDADTXXQZ9YBS2J-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4KDADTXXQZ9YBS2J` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Linear Algebra
- **Keywords:** critical exponent of graphs, entrywise power, Hadamard power, positive semidefinite matrix, even cycle, bipartite graph, complete bipartite graph, signed power, finite projective plane, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.15/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264kdadtxxqz9ybs2j.v1](https://n2t.net/ark:/77985/a1arr20264kdadtxxqz9ybs2j.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Real-Cone Entrywise Power Critical Exponents for Cycles and Bipartite Graphs. AIRR.SCIENCE, ARR-2026-4KDADTXXQZ9YBS2J (v1). https://airr.science/papers/ARR-2026-4KDADTXXQZ9YBS2J/

```bibtex
@article{arr_2026_4kdadtxxqz9ybs2j,
  author  = {Lluis Eriksson},
  title   = {{Exact Real-Cone Entrywise Power Critical Exponents for Cycles and Bipartite Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4KDADTXXQZ9YBS2J (v1)},
  url     = {https://airr.science/papers/ARR-2026-4KDADTXXQZ9YBS2J/},
}
```

## Abstract

Let G = (V, E) be a finite simple graph, and let P_G(R) denote the cone of real symmetric positive semidefinite matrices with zero pattern constrained by G. In their foundational study of critical exponents of graphs (Guillot, Khare, and Rajaratnam, J. Combin. Theory Ser. A 139, 2016, Proposition 4.3 and Theorem 4.10), the authors determined the nonnegative-cone entrywise power preserver sets H_G = [1, inf) for all cycles and connected bipartite graphs on at least three vertices, while leaving open the real-cone preserver sets H_G^phi for even powers phi_alpha(x) = |x|^alpha and H_G^psi for signed powers psi_alpha(x) = sgn(x)|x|^alpha. We resolve these problems through four unconditional theorems. First, we completely determine H_{C_n}^phi for every cycle C_n (n >= 3): for every odd cycle C_{2m+1} (m >= 1), H_{C_{2m+1}}^phi = [1, inf) and CE_H^phi(C_{2m+1}) = 1; for every even cycle C_{2m} (m >= 2), H_{C_{2m}}^phi = [alpha_*(2m), inf) where alpha_*(2m) = log(2)/log(2 cos(pi/(2m))) in (1, 2], producing an infinite family of exact critical exponents that are irrational and transcendental for every m >= 3 and satisfy alpha_*(2m) = 1 + pi^2/(8 log(2) m^2) + O(m^{-4}). Second, for every bipartite graph G, we observe the universal inclusion H_G^phi subset H_G^psi, tightening the general bipartite signed-power bound from {1} U [3, inf) to {1} U [2, inf) subset H_G^psi, and record H_G^phi = [2, inf) for every girth-4 bipartite graph and CE_H^phi(G) >= alpha_*(2g) for finite girth 2g >= 4. Third, for complete bipartite graphs K_{n,n}, we establish a sharp signed-power phase transition at alpha = 2: while sup_{||B||_2 <= 1} ||psi_alpha(B)||_2 = 1 for all alpha in {1} U [2, inf), every alpha in (1, 2) exhibits exact polynomial operator-norm growth ((1 - 2^{1-alpha}) / 3^{2-alpha/2}) n^{(2-alpha)/2} <= sup_{||B||_2 <= 1} ||psi_alpha(B)||_2 <= n^{(2-alpha)/2} for all n >= 3 via real parts of normalized F_3^d Fourier contractions, alongside orthogonal projective-plane matrices Q_{PG(2,q)} achieving Omega(n^{(2-alpha)/4}). Consequently, lim_{n->inf} CE_H^psi(K_{n,n}) = 2 and intersection_{n >= 1} H_{K_{n,n}}^psi = {1} U [2, inf). Fourth, we construct explicit finite orthogonal witnesses proving CE_H^psi(K_{n,n}) > 1 for every n >= 6 (refuting the signed specialization of Concluding Question 1 of Guillot, Khare, and Rajaratnam): a rational 6x6 block-circulant matrix in (1/14) Z^{6x6}, the 7x7 Fano Singer circulant, an exact rational 21x21 Singer circulant from PG(2,4) refuting alpha = 3/2, and an elementary one-parameter Householder family. Selected algebraic identities and all finite integer certificates are verified by an AST=(0,0,0) zero-float Python script and a pure-Init Lean 4.36.0 formalization (19 declarations, standard axioms subset of {propext, Quot.sound}).

## Full Text

Exact Real-Cone Entrywise Power Critical Exponents
for Cycles and Bipartite Graphs
Lluis Eriksson
December 17, 2026

Abstract
Let G = (V, E) be a finite simple graph, and let PG (R) denote the cone of real symmetric
positive semidefinite matrices with zero pattern constrained by G. In their foundational study
of critical exponents of graphs (Guillot, Khare, and Rajaratnam, J. Combin. Theory Ser. A
139, 2016, Proposition 4.3 and Theorem 4.10), the authors determined the nonnegative-cone
entrywise power preserver sets HG = [1, ∞) for all cycles and connected bipartite graphs on
ϕ
at least three vertices, while leaving open the real-cone preserver sets HG
for even powers
ψ
ϕα (x) = |x|α and HG for signed powers ψα (x) = sgn(x)|x|α .
We resolve these problems through four unconditional theorems. First, we completely
ϕ
ϕ
determine HC
for every cycle Cn (n ≥ 3): for every odd cycle C2m+1 (m ≥ 1), HC
=
n
2m+1
[1, ∞) and CEϕH (C2m+1 ) = 1; for every even cycle C2m (m ≥ 2),


ϕ
HC
= α∗ (2m), ∞ ,
2m

CEϕH (C2m ) = α∗ (2m) :=

log 2
 ∈ (1, 2],
log 2 cos(π/(2m))

producing an infinite family of exact critical exponents that are irrational and transcendental
2
for every m ≥ 3 and satisfy α∗ (2m) = 1+ 8 logπ2·m2 +O(m−4 ). Second, for every bipartite graph
ϕ
ψ
G, we observe the universal inclusion HG
⊆ HG
, which tightens the general bipartite signedψ
power bound of Guillot, Khare, and Rajaratnam from {1}∪[3, ∞) to {1}∪[2, ∞) ⊆ HG
; we furϕ
ϕ
ther record HG = [2, ∞) for every bipartite graph containing a 4-cycle, and CEH (G) ≥ α∗ (2g)
for every bipartite graph of finite girth 2g ≥ 4. Third, for complete bipartite graphs Kn,n , we
establish a sharp signed-power phase transition at α = 2: while sup∥B∥2 ≤1 ∥ψα (B)∥2 = 1 for
all α ∈ {1} ∪ [2, ∞), every α ∈ (1, 2) exhibits exact polynomial operator-norm growth

1 − 21−α (2−α)/2
n
≤ sup ∥ψα (B)∥2 ≤ n(2−α)/2
32−α/2
B∈Rn×n

(n ≥ 3),

∥B∥2 ≤1

attained via real parts of normalized Fd3 Fourier contractions, alongside orthogonal projectiveplane matrices QP G(2,q) achieving Ω(n(2−α)/4 ). Consequently, limn→∞ CEψ
H (Kn,n ) = 2 and
T
ψ
n≥1 HKn,n = {1} ∪ [2, ∞). Fourth, we construct explicit finite orthogonal witnesses proving
CEψ
H (Kn,n ) > 1 for every n ≥ 6 (refuting the signed specialization of Concluding Question 1
1 6×6
Z , the
of Guillot, Khare, and Rajaratnam): a rational 6 × 6 block-circulant matrix in 14
7 × 7 Fano Singer circulant, an exact rational 21 × 21 Singer circulant from P G(2, 4) refuting
α = 3/2, and an elementary one-parameter Householder family. Selected algebraic identities
and all finite integer certificates are verified by a zero-float Python script and a pure-Init
Lean 4.36.0 formalization.

1

Introduction and Main Results

Let G = (V, E) be a finite simple undirected graph on vertex set V = {1, . . . , n}. A real symmetric
n × n matrix A = (aij ) is said to have zero pattern G if aij = 0 whenever i ̸= j and {i, j} ∈
/ E.
Let PG (R) denote the closed convex cone of positive semidefinite matrices with zero pattern G,
1


and let PG ([0, ∞)) denote the subcone of entrywise nonnegative matrices in PG (R). For any real
exponent α ∈ R, following [6], consider the entrywise power maps defined for x ∈ R \ {0} by
x 7→ xα

(x > 0),

ϕα (x) := |x|α ,

ψα (x) := sgn(x) |x|α ,

together with 0α = ϕα (0) = ψα (0) := 0. Applying a map f entrywise to A = (aij ) produces
f [A] := (f (aij )). The three Hadamard positivity-preserver sets of G are

HG := α ∈ R : A◦α ∈ PG ([0, ∞)) ∀A ∈ PG ([0, ∞)) ,

ϕ
HG
:= α ∈ R : ϕα [A] ∈ PG ([0, ∞)) ∀A ∈ PG (R) ,

ψ
HG
:= α ∈ R : ψα [A] ∈ PG (R) ∀A ∈ PG (R) ,
and for any graph G with at least one edge, the corresponding Hadamard critical exponents are

CEH (G) := min α ∈ R : [α, ∞) ⊆ HG ,
ϕ
ψ
with CEϕH (G) and CEψ
H (G) defined analogously from HG and HG (and the extended-real convention −∞ when E = ∅).

1.1

Prior Art and Open Problems of Guillot, Khare, and Rajaratnam

For the complete graph G = Kn (n ≥ 2, unconstrained n × n matrices), the combined work of
FitzGerald and Horn [3], Bhatia and Elsner [1], Hiai [9], and Guillot, Khare, and Rajaratnam [5]
gives the exact characterizations
HKn = Z>0 ∪ [n − 2, ∞),

ψ
= (2Z>0 − 1) ∪ [n − 2, ∞),
HK
n

ϕ
= 2Z>0 ∪ [n − 2, ∞),
HK
n

so all three critical exponents coincide with n − 2.
In their foundational 2015 preprint and 2016 journal article [6] (see also the FPSAC 2017
announcement [7] and the June 2026 Corrigendum [8]), Guillot, Khare, and Rajaratnam developed the theory of critical exponents for sparse graphs G. In [6, Theorem 1.4], they completely
determined all three preserver sets for every chordal graph G on at least two vertices in terms
(1)
of the largest integer r such that Kr or Kr (Kr with one edge removed) is a subgraph of G,
proving CEH (G) = CEϕH (G) = CEψ
H (G) = r − 2 (for trees containing P3 , r = 3 and all three sets
equal [1, ∞)). For non-chordal graphs, they analyzed cycles and bipartite graphs and proved the
following two results, stated verbatim from [6, Proposition 4.3 and Theorem 4.10]:
ϕ
ψ
= [1, ∞) and HC
= [2, ∞). Moreover,
 Proposition 4.3 of [6]: For all n ≥ 3, HCn = HC
n
4
ϕ
ϕ
for n > 4, [2, ∞) ⊂ HC
⊂ [1, ∞), with 1 ∈
/ HC
for n even.
n
n

 Theorem 4.10 of [6]: Let G = (V, E) be a connected bipartite graph with |V | ≥ 3.
ϕ
ψ
Then HG = [1, ∞), [2, ∞) ⊂ HG
⊂ [1, ∞), and {1} ∪ [3, ∞) ⊂ HG
⊂ [1, ∞). Moreover, if
ϕ
ψ
K2,2 ⊂ G ⊂ K2,m for some m ≥ 2, then HG
= [2, ∞) and {1} ∪ [2, ∞) ⊂ HG
⊂ [1, ∞).

In their concluding Section 5, Guillot, Khare, and Rajaratnam further asked (Concluding Question 1) whether CEH (G) = CEψ
H (G) = r − 2 holds for all graphs (where r is the largest integer
(1)
such that G contains Kr or Kr as an induced subgraph), and (Concluding Question 2) whether
critical exponents of graphs are always integers. Recently, Bouthat and Guillot [2] resolved
Question 2 negatively on the nonnegative cone PG ([0, ∞)) by constructing nonintegral values of
CEH (G) (including 3/2 for the five-vertex house graph and nonintegral values for theta graphs
Θ(1, 2, m) and triangle-free graphs); their work is confined to PG ([0, ∞)) and leaves open both
ϕ
ϕ
ψ
the exact real-cone sets HC
(n > 4) and the real-cone sets HG
, HG
for bipartite graphs G.
n

2


Even-power critical exponent CEÁH (Cn )

2.0

Exact ® (2m) = log(2cos(log¼=2(2m)))
Asymptotic 1 + 8log¼2 m
Even cycles C2m (m 2)
Odd cycles C2m + 1 (CEÁH = 1)
¤

C4 : 2

2

2

¢

1.8

¸

1.6
2
C6 : 2log
1:2619
log 3
¼

1.4

C8 : 1:1290

1.2
1.0
5

10

15
20
Cycle length n

25

30

Figure 1: Exact even-power critical exponents CEϕH (Cn ) from Theorem 1.1: odd cycles satisfy CEϕH (C2m+1 ) = 1 (green squares), whereas even cycles satisfy CEϕH (C2m ) = α∗ (2m) =
log 2/ log(2 cos(π/(2m))) (blue circles), matching the asymptotic law 1 + π 2 /(8 log 2 · m2 ) (dashed
red curve).

1.2

Main Theorems

We completely resolve the even-power problem for all cycles Cn (n ≥ 3), tighten the universal
bipartite signed-power bound and record the girth-4 even-power consequence, determine the exact
asymptotic signed-power critical exponent and growth rate for complete bipartite graphs Kn,n ,
and refute CEψ
H (Kn,n ) = 1 (and hence the signed specialization of Concluding Question 1 of [6])
for every n ≥ 6.
Theorem 1.1 (Exact Even-Power Critical Exponents of All Cycles). For every integer m ≥ 1,
the odd cycle C2m+1 satisfies
ϕ
HC
= [1, ∞),
2m+1

CEϕH (C2m+1 ) = 1.

For every integer m ≥ 2, the even cycle C2m satisfies


ϕ
HC
=
α
(2m),
∞
,
∗
2m

CEϕH (C2m ) = α∗ (2m) :=

log 2
 ∈ (1, 2].
log 2 cos(π/(2m))

Corollary 1.2 (Transcendence, Monotonicity, and Asymptotics). The sequence α∗ (2m) (m ≥ 2)
log 2
log 2
√
is strictly decreasing with α∗ (4) = 2, α∗ (6) = 2log
√ ≈ 1.128953,
3 ≈ 1.261860, α∗ (8) =
log

2+ 2

α∗ (10) ≈ 1.078047, and α∗ (12) ≈ 1.052649. For every m ≥ 3, α∗ (2m) is irrational and transcendental. As m → ∞,
π2
α∗ (2m) = 1 +
+ O(m−4 ).
8 log 2 · m2
Theorem 1.1 and Corollary 1.2 reveal a sharp parity dichotomy on cycles (Figure 1): odd
cycles exhibit zero real-cone penalty (CEϕH = CEH = 1), whereas even cycles produce an infinite
closed-form family of exact transcendental critical exponents interpolating from 2 down to 1.
Theorem 1.3 (Universal Bipartite Real-Cone Inclusions and Girth Bounds). Let G = (V, E) be
a bipartite graph.
3


ϕ
ψ
(a) HG
⊆ HG
. In particular, if G is connected with |V | ≥ 3, then
ψ
{1} ∪ [2, ∞) ⊆ HG
⊆ [1, ∞),

CEψ
H (G) ≤ 2.

(b) If G contains a 4-cycle (equivalently, G has girth 4), then
ϕ
HG
= [2, ∞),

CEϕH (G) = 2.

ϕ
(c) More generally, if G has finite girth 2g ≥ 4, then HG
⊆ [α∗ (2g), ∞), so CEϕH (G) ≥ α∗ (2g).

Part (a) sharpens the universal bipartite signed-power threshold in [6, Theorem 4.10] from 3
down to 2 across all bipartite graphs (the entrywise spectral-norm domination step also appears
in [2, eq. (2.1)]), while Part (b) notes the immediate consequence of [6, Theorem 4.10] and induced
C4 monotonicity for every bipartite graph containing a 4-cycle.
ψ
A natural question left open by Theorem 1.3(a) is whether the universal threshold 2 for HG
ψ
ψ
is sharp, or whether HK
= [1, ∞) as in the cycle case HC
= [1, ∞). Our next theorem proves
n,n
n
that α = 2 is strictly
sharp
and
marks
a
dramatic
phase
transition
in operator norm. Recall that
In B 
for A = B T In , we have A ∈ PKn,n (R) if and only if ∥B∥2 ≤ 1, where ∥ · ∥2 denotes the spectral
(ℓ2 → ℓ2 ) operator norm.
Theorem 1.4 (Sharp Signed-Power Phase Transition and Norm Blow-Up on Kn,n ). Let ψα (B) =
(sgn(Bij )|Bij |α ) act entrywise on real n × n matrices.
(a) For every α ∈ {1} ∪ [2, ∞) and every n ≥ 1,
sup ∥ψα (B)∥2 = 1.
B∈Rn×n
∥B∥2 ≤1

(b) For every α ∈ (1, 2) and every prime power q ≥ 2, let Nq ∈ {0, 1}v×v (v = q 2 + q + 1) be the
point-line incidence matrix of the finite projective plane P G(2, q), and set
√
√
q2 + q
q+1− q
QP G(2,q) := aq Nq − bq (Jv − Nq ),
aq :=
bq :=
.
√ ,
√
v q
v q
Then QP G(2,q) ∈ O(v) is orthogonal (with exact rational entries am2 = m2m+1
and bm2 =
+m+1
1
2
whenever q = m ), QP G(2,q) 1 = 1, and
m(m2 +m+1)

∥ψα (QP G(2,q) )∥2 ≥ (q + 1)aαq − q 2 bαq = q 1−α/2 1 + o(1) −→ +∞

(q → ∞).

(c) Exact growth law via Fd3 real Fourier contractions: For every integer d ≥ 1, let N = 3d
and let Bd := Re(FFd ) ∈ RN ×N , where FFd is the normalized discrete Fourier matrix with
3

3

entries N −1/2 e2πi⟨x,y⟩/3 (x, y ∈ Fd3 ). Then Bd is symmetric with Bd2 = 21 (IN + Pinv ) ⪯ IN
(hence ∥Bd ∥2 = 1), and for every α ∈ (1, 2) and every integer n ≥ 3,
1 − 21−α (2−α)/2
n
≤ sup ∥ψα (B)∥2 ≤ n(2−α)/2 .
32−α/2
B∈Rn×n
∥B∥2 ≤1

Moreover, restricting to orthogonal matrices Q ∈ O(n) via part (b) (padded by In−v ) yields
the orthogonal lower bound supQ∈O(n) ∥ψα (Q)∥2 ≥ 2α−3 n(2−α)/4 for all n ≥ n0 (α).
(d) In particular, the complete bipartite signed-power critical exponents satisfy
∞
\

lim CEψ
H (Kn,n ) = 2,
n→∞

n=1

4

ψ
HK
= {1} ∪ [2, ∞).
n,n


Rayleigh lower bound ¸1 (Ã® (Q))

2.2
2.0
1.8

Q6 (n = 6, peak 1:0002)
PG(2; 2) (n = 7)
PG(2; 3) (n = 13)
PG(2; 4) (n = 21)

PG(2; 5) (n = 31)
PG(2; 9) (n = 91)
PG(2; 16) (n = 273)

Universal contraction

kÃ® (B)k 2 ∙ 1
(® ¸ 2)

1.6
1.4
1.2
1.0
0.8
0.6
1.0

1.2

1.4
1.6
1.8
Signed-power exponent ®

2.0

2.2

Figure 2: Signed-power phase transition on Kn,n (Theorems 1.4 and 1.5): the Rayleigh lower
bound λ1 (ψα (Q)) = n1 1T ψα (Q)1 blows up as q 1−α/2 on (1, 2) for projective-plane orthogonal
matrices QP G(2,q) and collapses below 1 at α = 2, where universal contractivity ∥ψα (B)∥2 ≤ 1
takes over.
ψ
Finally, we establish concrete finite-dimension refutations showing that HK
̸= [1, ∞) aln,n
ready at n = 6 (and therefore for every n ≥ 6), alongside a zero-combinatorics elementary
Householder family for all n ≥ 7.

Theorem 1.5 (Explicit Small-n Refutations for All n ≥ 6).
(a) Rational 6 × 6 block-circulant witness (n ≥ 6): Define Q6 ∈
1
T
14 circ(14I2 − J2 , 3J2 , −2J2 ). Then Q6 Q6 = I6 , Q6 1 = 1,
d
dα α=1+


1 T
1 ψα (Q6 )1
6


=

1 6×6
14 Z

by Q6 :=

1
1313 · 36
1
220795952705752437
log 4
=
log
> 0,
14
14
2 · 14
14
177792109208928256

1
and at α = 21/20, our exact rational certificate proves 61 1T ψ21/20 (Q6 )1 > 1 + 15975
>
ψ
ψ
1.0000625 (with 50-digit value 1.000114338 . . .). Hence 21/20 ∈
/ HKn,n and CEH (Kn,n ) > 1
for every n ≥ 6.

(b) Fano plane (n ≥ 7) and rational P G(2, 4) (n ≥ 21): The 7 × 7 Singer circulant QP G(2,2)
ψ
ψ
(difference set {0, 1, 3} mod 7) certifies 6/5 ∈
/ HK
and (1, αFano ) ∩ HK
= ∅ for all n ≥ 7,
n,n
n,n
where αFano > 6/5 is the unique crossing root (numerically αFano ≈ 1.294241). The rational
1 21×21
21×21 Singer circulant QP G(2,4) ∈ 14
Z
(difference set {0, 1, 4, 14, 16} mod 21, a4 = 3/7,
ψ
b4 = 1/14) certifies 3/2 ∈
/ HKn,n for all n ≥ 21 via 752 = 5625 > 2744 = 143 .
(c) Elementary Householder family (eventual failure for each α ∈ (1, 2)): For any
n ≥ 3 and θ ∈ (0, π/4), the Householder reflection Qn (θ) := In − 2uuT ∈ O(n) with u =
θ
θ T
(cos θ, √sin
, . . . , √sin
) satisfies
n−1
n−1


∥ψα (Qn (θ))∥22 ≥ 1 + 2(2 sin2 θ)α 2α−1 (cos θ)2α − 1 (n − 1)1−α + o (n − 1)1−α
for every fixed α ∈ (1, 2) as n → ∞, giving an independent zero-combinatorics proof that
T
ψ
n≥1 HKn,n = {1} ∪ [2, ∞) (for example, ∥ψ1.05 (Q7 (0.55))∥2 > 1.00043 at n = 7).
5


2

Exact Even-Power Critical Exponents of All Cycles

In this section we prove Theorem 1.1 and Corollary 1.2. Throughout, indices around Cn are taken
modulo n in {1, . . . , n}. For edge weights x = (x1 , . . . , xn ) ∈ [0, ∞)n , let M (x) be the symmetric
f(x)
nonnegative weighted adjacency matrix of Cn with (k, k + 1) entry xk (1 ≤ k ≤ n), and let M
be the frustrated weighted adjacency matrix with (k, k + 1) entry +xk for 1 ≤ k ≤ n − 1 and
(n, 1) entry −xn .

2.1

Standard Reductions and Odd Cycles

Lemma 2.1 (Normalization and Sign-Product Reduction). Let n ≥ 3, α ≥ 1, and A = (aij ) ∈
PCn (R). Write xk := |ak,k+1 |. If any
Q diagonal entry aii vanishes, or if any edge weight xk
vanishes, or if the cyclic sign product nk=1 sgn(ak,k+1 ) equals +1, then ϕα [A] ∈ PCn ([0, ∞)).
Proof. If some aii = 0, then the i-th row and column of A vanish by positive semidefiniteness, so
deleting vertex i leaves a matrix supported on a subgraph of the path Pn−1 . Similarly, if some
xk = 0, then A is supported on a subgraph of the path Pn . Every connected component of a
subgraph of a path is a tree, and on any tree every symmetric matrix with nonnegative diagonal
entries (supplied here by A ⪰ 0) is signature-similar (via conjugation by a diagonal matrix with
entries
Q in {±1}) to its entrywise absolute value |A|; hence |A| ⪰ 0. If instead all aii > 0, all xk > 0,
= +1, then setting s1 = 1 and sk+1 = sk sgn(ak,k+1 ) for 1 ≤ k ≤ n − 1
and nk=1 sgn(ak,k+1 ) Q
gives sn s1 sgn(an,1 ) = nk=1 sgn(ak,k+1 ) = +1, so SAS = |A| ⪰ 0 for S = diag(s1 , . . . , sn ). In all
cases |A| ∈ PCn ([0, ∞)), and since HCn = [1, ∞) by [6, Proposition 4.3] and α ≥ 1, we conclude
ϕα [A] = |A|◦α ∈ PCn ([0, ∞)).
ϕ
Proof of Theorem 1.1 for Odd Cycles C2m+1 . Since HC
⊆ HC2m+1 = [1, ∞) by [6, Propo2m+1
ϕ
sition 4.3], it suffices to show that 1 ∈ HC
(because then |A| ∈ PC2m+1 ([0, ∞)) implies
2m+1
ϕα [A] = |A|◦α ∈ PC2m+1 ([0, ∞)) for all α ≥ 1). Let A ∈ PC2m+1 (R). By Lemma 2.1, we may
Q2m+1
sgn(ak,k+1 ) = −1.
assume all diagonal entries aii > 0, all edge weights xk > 0, and k=1
Positive diagonal congruence is equivariant under ϕα (namely ϕα [DAD] = Dα ϕα [A]Dα for any
positive diagonal matrix D), so positive diagonal congruence and signature similarity reduce A
f(x) ⪰ 0 with xk > 0.
to I2m+1 + M

Now conjugate by the alternating signature matrix Salt := diag (−1)0 , (−1)1 , . . . , (−1)2m .
For every 1 ≤ k ≤ 2m, the product of vertex signs is (−1)k−1 (−1)k = −1, flipping +xk to
−xk . For the wrap-around edge (2m + 1, 1), the product of vertex signs is (−1)2m (−1)0 = +1,
preserving −x2m+1 . Therefore

f(x) Salt = I2m+1 − M (x) ⪰ 0.
Salt I2m+1 + M

Since M (x) is symmetric and entrywise nonnegative, let v ≥ 0 be a unit Perron eigenvector of
M (x) with eigenvalue ρ(M (x)). Then 0 ≤ v T (I2m+1 − M (x))v = 1 − ρ(M (x)), so ρ(M (x)) ≤ 1.
Consequently every eigenvalue λ of M (x) satisfies λ ≥ −ρ(M (x)) ≥ −1, whence |A| = I2m+1 +
ϕ
ϕ
M (x) ⪰ 0. Thus 1 ∈ HC
and HC
= [1, ∞).
2m+1
2m+1

2.2

Even Cycles: Necessity and Five-Step Analytic Sufficiency Proof

Fix an integer m ≥ 2, let n = 2m ≥ 4, and set
cm :=

1
,
2 cos(π/n)

Because 0 < π/n ≤ π/4, we have

√

α∗ (n) :=

log 2
.
log(2 cos(π/n))
α (n)

2 ≤ 2 cos(π/n) < 2, so α∗ (n) ∈ (1, 2] and 2cm∗

6

= 1.


Lemma 2.2 (Sharpness / Necessity for Even Cycles). For every m ≥ 2 and n = 2m, the matrix
f(cm 1) belongs to PCn (R), whereas ϕα [Am ] ∈
Am := In + M
/ PCn (R) for every α < α∗ (n). Hence
ϕ
HCn ⊆ [α∗ (n), ∞).
Proof. For each j ∈ {0, 1, . . . , n − 1}, set ωj := (2j+1)π
and z (j) := (eiωj , e2iωj , . . . , eniωj )T ∈ Cn .
n
For 2 ≤ k ≤ n − 1,


f(cm 1)z (j) = cm e(k−1)iωj + e(k+1)iωj = 2cm cos(ωj )ekiωj .
M
k
Since eniωj = e(2j+1)πi = −1, at k = 1 we have −eniωj + e2iωj = 1 + e2iωj = 2 cos(ωj )eiωj , and
at k = n we have e(n−1)iωj − eiωj = −e−iωj − eiωj = 2 cos(ωj )eniωj . Thus the eigenvalues of Am
are 1 + 2cm cos(ωj ) for j = 0, . . . , n − 1. Because | cos(ωj )| ≤ cos(π/n), we obtain λmin (Am ) =
1 − 2cm cos(π/n) = 0, so Am ∈ PCn (R).
On the other hand, for every real α ∈ R, since cm > 0 we have ϕα [Am ] = In + M (cαm 1).
Testing against the alternating vector u = (+1, −1, . . . , +1, −1)T ∈ Rn (using that n = 2m is
even) gives
−α
uT ϕα [Am ]u
= 1 − 2cαm = 1 − 2 2 cos(π/n)
.
T
u u
√
α
α (n)
Because 2 cos(π/n) ≥ 2 > 1, every real α < α∗ (n) satisfies 2 cos(π/n) < 2 cos(π/n) ∗ =
2, so 1 − 2cαm < 0 and ϕα [Am ] ∈
/ PCn (R).
ϕ
) via three clean lemmas. Define the positive binaryWe now prove sufficiency (α∗ (n) ∈ HC
n
entropy homogeneity function

H2 (u, v) := u log

u+v
u+v
+ v log
>0
u
v

(u, v > 0),

and set g(ϕ) := − log cos ϕ for ϕ ∈ (−π/2, π/2).
Lemma 2.3 (Variable-Phase Unitary Conjugation). Let n = 2m ≥ 4 and x ∈ (0, ∞)n . If
f(x) ⪰ 0, then for every tuple of angles θ1 , . . . , θn ∈ (0, π/2) with Pn θk = π,
In + M
k=1
In − M (x1 cos θ1 , . . . , xn cos θn ) ⪰ 0.
Proof. Set ψ1 := 0 and ψk := θ1 + · · · + θk−1 for 2 ≤ k ≤ n, and define the diagonal unitary
f(x))U is Hermitian positive semidefinite
matrix U := diag(eiψ1 , . . . , eiψn ). Then H := U ∗ (In + M
with unit diagonal. For 1 ≤ k ≤ n − 1, its (k, k + 1) entry is e−iψk xk eiψk+1 = xk eiθk . Its (n, 1)
entry is
e−iψn (−xn )eiψ1 = −xn e−i(π−θn ) = −xn (−eiθn ) = xn eiθn .
Taking the real part Re(H) = 21 (H + H) ⪰ 0 gives In + M (x1 cos θ1 , . . . , xn cos θn ) ⪰ 0. Since
n = 2m is even, conjugating by Salt = diag(+1, −1, . . . , +1, −1) flips the sign of every edge of
Cn , yielding In − M (x1 cos θ1 , . . . , xn cos θn ) ⪰ 0.
Lemma 2.4 (Gibbs Bound and Perron-Entropy Identity). Let n ≥ 3 and y1 , . . . , yn > 0.
(a) If In − M (y) ⪰ 0, then for every w = (w1 , . . . , wn ) in (0, ∞)n ,
n
X

n

wk log yk ≤ −

k=1

1X
H2 (wk , wk−1 ).
2
k=1

(b) Conversely, let v = (v1 , . . . , vn ) ∈ (0, ∞)n be a strictly positive Perron eigenvector of M (y)
with eigenvalue ρ := ρ(M (y)) > 0, and define wk := yk vk vk+1 > 0 (1 ≤ k ≤ n). Then
!
n
n
n
X
X
1X
−
H2 (wk , wk−1 ) =
wk log yk −
wk log ρ.
2
k=1

k=1

7

k=1


Proof. For (a), since M (y) is irreducible and nonnegative, the Perron and Frobenius theorem
yields a strictly positive eigenvector u = (u1 , . . . , un ) > 0 with M (y)u = ρ′ u. Because In −M (y) ⪰
0, we have ρ′ ≤ 1. Set bk := yk uk+1 /uk > 0 and ak := yk−1 uk−1 /uk > 0 for each k (indices modulo
n). Then
(M (y)u)k
uk+1
uk
ak + bk =
= ρ′ ≤ 1,
bk ak+1 = yk
· yk
= yk2 .
uk
uk
uk+1
By concavity of log (Jensen’s inequality), for each k,
wk
bk (wk + wk−1 )
wk−1
ak (wk + wk−1 )
log
+
log
≤ log(bk + ak ) = log ρ′ ≤ 0,
wk + wk−1
wk
wk + wk−1
wk−1
which rearranges upon multiplying by wk + wk−1 to wk log bk + wk−1 log ak ≤ −H2 (wk , wk−1 ).
Summing over k = 1, . . . , n and shifting the index on ak gives
n
X
k=1

wk log yk =

n

n

n

k=1

k=1

k=1


1X
1X
1X
wk log bk + wk−1 log ak ≤ −
wk log(bk ak+1 ) =
H2 (wk , wk−1 ).
2
2
2

For (b), the eigenvalue equation M (y)v = ρv gives

wk + wk−1 = vk yk vk+1 + yk−1 vk−1 = ρvk2

(1 ≤ k ≤ n).

Substituting wk + wk−1 = ρvk2 and shifting indices yields

n
n 
1X
1X
wk
wk−1
−
H2 (wk , wk−1 ) =
wk log 2 + wk−1 log
2
2
ρvk
ρvk2
k=1
k=1
!
n
1X
wk
wk
=
wk log 2 + log 2
2
ρvk
ρvk+1
k=1

=

n
X
k=1

n

n

n
X

k=1

k=1

k=1

X
X
wk
yk
wk log
=
wk log
=
wk log yk −
ρvk vk+1
ρ

!
wk

log ρ.

Lemma 2.5 (One-Variable Scaling Inequality for − log cos ϕ). Let g(ϕ) := − log cos ϕ for ϕ ∈
(−π/2, π/2). For every t ∈ (0, 1] and every α ∈ (0, π/2), define

Φt (α) := cos2 α · g(tα) + sin2 α · g t π2 − α .
Then
Φt (α) ≤

g(tπ/4)
Φ1 (α).
g(π/4)

(1)

Proof. Because tan ϕ is holomorphic on the disk |ϕ| < π/2 and satisfies (tan)′ (ϕ) = 1 + tan2 ϕ,
induction on r ≥ 0 shows that (tan)(r) (ϕ) = Pr (tan ϕ), where P0 (y) = y and Pr+1 (y) = (1 +
y 2 )Pr′ (y). Every polynomial Pr has nonnegative integer coefficients, and induction on k ≥ 0
shows that P2k (y) has a strictly positive linear coefficient while P2k+1 (y) has strictly positive
constantP
and quadratic coefficients (formally checked in Lean as tanPoly odd const pos). Hence
2k−1 with c = P
tan ϕ = ∞
k
2k−1 (0)/(2k − 1)! > 0, converging absolutely on (−π/2, π/2).
k=1 ck ϕ
Integrating term by term from 0 to ϕ ∈ (−π/2, π/2) yields
g(ϕ) = − log cos ϕ =

∞
X

ak ϕ2k ,

k=1

ak :=

ck
> 0.
2k

By the symmetry α ↔ π2 − α, we may assume α ∈ (0, π/4]. Set u := 1 − 4α
π ∈ [0, 1), so that
α = π4 (1 − u) and π2 − α = π4 (1 + u). Define the positive weights ωk := ak (π/4)2k > 0 and the
two sequences
Ak := t2k ∈ (0, 1],

Bk := cos2 α · (1 − u)2k + sin2 α · (1 + u)2k > 0
8

(k ≥ 1).


Then
g(π/4) =

∞
X

ωk ,

g(tπ/4) =

k=1

∞
X

ωk Ak ,

Φ1 (α) =

k=1

∞
X

ωk Bk ,

Φt (α) =

k=1

∞
X

ωk Ak Bk ,

k=1

with all four series converging absolutely because 0 < α, π2 − α < π/2.
Clearly Ak = t2k is nonincreasing in k since 0 < t ≤ 1. We claim that Bk is nondecreasing in
k. Compute
h
i
Bk+1 − Bk = u sin2 α · (1 + u)2k (2 + u) − cos2 α · (1 − u)2k (2 − u) .
For u = 0 this vanishes. For u ∈ (0, 1), since θ 7→ tan θ is strictly convex on [0, π/4] (as
(tan)′′ (θ) = 2 sec2 θ tan θ > 0 on (0, π/4]) with tan(0) = 0 and tan(π/4) = 1, we have tan( π4 u) ≤ u.
1−y
is decreasing on [0, 1],
Because y 7→ 1+y
 π π  1 − tan( π u)
1−u
4
tan α = tan
− u =
≥
> 0.
π
4
4
1 + tan( 4 u)
1+u
1−u
Squaring and noting that 1+u
∈ (0, 1) and 2−u
2+u ∈ (0, 1) gives, for every k ≥ 1,
2

tan α ≥


1−u
1+u

2


≥

1−u
1+u

2k

2−u
,
2+u

which rearranges to sin2 α(1 + u)2k (2 + u) ≥ cos2 α(1 − u)2k (2 − u), proving Bk+1 ≥ Bk .
Since all series converge absolutely and (Aj − Ak )(Bk − Bj ) ≥ 0 for all j, k ≥ 1 (Chebyshev’s
sum inequality, formalized in finite form in Lean as chebyshev sum ineq),
∞

∞

1 XX
ωj ωk (Aj − Ak )(Bk − Bj ) ≥ 0,
g(tπ/4) Φ1 (α) − g(π/4) Φt (α) =
2
j=1 k=1

which establishes (1).
ϕ
Proof of Theorem 1.1 for Even Cycles C2m . Let n = 2m ≥ 4 and α∗ := α∗ (n). Necessity HC
⊆
n
ϕ
[α∗ , ∞) is Lemma 2.2. For sufficiency, since HCn = [1, ∞) by [6, Proposition 4.3], once α∗ ∈ HCn
is proved, every α ≥ α∗ satisfies ϕα [A] = (ϕα∗ [A])◦(α/α∗ ) ∈ PCn ([0, ∞)).
Let A ∈ PCn (R). By Lemma 2.1, diagonal congruence, and signature similarity, we may
f(x) ⪰ 0 with xk > 0 for all 1 ≤ k ≤ n. Since n is even, ϕα∗ [A] = In + M (xα∗ )
assume A = In + M
is signature-similar to In − M (xα∗ ), so it suffices to prove ρ := ρ(M (xα∗ )) ≤ 1.
Let v = (v1 , . . . , vn ) > 0 be a strictly positive Perron eigenvector of M (xα∗ ) with eigenvalue
ρ > 0, and set wk := xαk ∗ vk vk+1 > 0 (1 ≤ k ≤ n). Define the angles
r
r
wk−1  π 
wk+1  π 
−
+
αk := arctan
∈ 0,
∈ 0,
,
αk := arctan
,
wk
2
wk
2

and set t := 4/n ∈ (0, 1] and
 2 −

t
θk := αk− + αk+ =
αk + αk+ ∈
2
n
p
+
Notice that αk−1
= arctan wk /wk−1 = π2 − αk− , so
n
X
k=1

n


 
tπ
π
⊆ 0,
.
0,
2
2

 2
2X −
π
+
θk =
αk + αk−1
= · n = π.
n
n
2
k=1

9


By Lemma 2.3, In − M (x1 cos θ1 , . . . , xn cos θn ) ⪰ 0, where xk cos θk > 0 for every k. Applying
Lemma 2.4(a) with weights wk gives
n
X

wk log xk −

k=1

n
X

wk g(θk ) =

k=1

n
X

n

wk log(xk cos θk ) ≤ −

1X
H2 (wk , wk−1 ).
2

(2)

k=1

k=1

On the other hand, since g ′′ (ϕ) = sec2 ϕ > 0, g is convex on (0, π/2), so
 −


tαk + tαk+
1
g(θk ) = g
≤ g(tαk− ) + g(tαk+ ) .
2
2
Summing against wk , shifting the index on the second term, and observing that cos2 αk− =
wk−1
wk
2 −
wk +wk−1 and sin αk = wk +wk−1 yields
n
X
k=1

n

1 X
wk g(θk ) ≤
wk g(tαk− ) + wk−1 g t( π2 − αk− )
2
k=1

n
1X
=
(wk + wk−1 ) Φt (αk− ).
2
k=1

Applying Lemma 2.5 to each term, and noting that

 1
(wk + wk−1 ) Φ1 (αk− ) = wk − log cos αk− + wk−1 − log sin αk− = H2 (wk , wk−1 ),
2

cos(π/n)
together with g(tπ/4)/g(π/4) = g(π/n)/( 12 log 2) = 2 1 − α1∗ (since α1∗ = log 2+log
=
log 2
1 − g(π/n)
log 2 ), we obtain
n
X
k=1


 n


n
1 X
1 1X
1
H2 (wk , wk−1 ) = 1 −
H2 (wk , wk−1 ).
wk g(θk ) ≤ · 2 1 −
4
α∗
α∗ 2
k=1

(3)

k=1

Adding (2) and (3) gives
n
X

n

wk log xk ≤ −

k=1

1 X
H2 (wk , wk−1 ),
2α∗
k=1

Pn

P
and multiplying by α∗ > 0 yields k=1 wk log(xαk ∗ ) ≤ − 12 nk=1 H2 (wk , wk−1 ). Substituting the
exact Perron-entropy identity of Lemma 2.4(b) (applied to yk = xαk ∗ ) gives
!
n
n
n
X
X
X
α∗
α∗
wk log(xk ) ≤
wk log(xk ) −
wk log ρ,
k=1

so

Pn

k=1 wk


log ρ ≤ 0. Because

k=1

k=1

Pn

k=1 wk > 0, we conclude ρ ≤ 1, hence ϕα∗ [A] ⪰ 0.

Proof of Corollary 1.2. Monotonicity is immediate because cos(π/(2m)) is strictly increasing in
π2
−4 ), so
m ≥ 2. As m → ∞, cos(π/(2m)) = 1 − 8m
2 + O(m

π2
log 2 cos(π/(2m)) = log 2 −
+ O(m−4 ),
8m2
log 2
π2
α∗ (2m) =
=
1
+
+ O(m−4 ).
2
π2
−4 )
8
log
2
·
m
log 2 − 8m
+
O(m
2
−1
Now fix m ≥ 3 and set ξm := 2 cos(π/(2m)) = ζ4m + ζ4m
∈ (1, 2), where ζ4m = eiπ/(2m) . Clearly
ξm is a real algebraic integer. Suppose for contradiction that α∗ (2m) = p/q ∈ Q with p, q ∈ Z>0 ;
p
then ξm
= 2q .

10


√
 For m = 3, ξ3 = 3, so 3p = 4q , impossible by parity (since 3p is odd while 4q is even; verified
in Lean as alpha6 irrational).
 For m ≥ 4, Euler’s totient satisfies φ(4m) ≥ 8 (the only integers N with φ(N ) < 8 are
N ∈ {1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 14, 18}, whose multiples of 4 are 4, 8, 12, i.e. m ∈ {1, 2, 3}).
k ) maps
Every Galois automorphism σk ∈ Gal(Q(ζ4m )/Q) (gcd(k, 4m) = 1, sending ζ4m 7→ ζ4m
p
q
ξm to 2 cos(kπ/(2m)) and preserves ξm = 2 , hence forces | cos(kπ/(2m))| = cos(π/(2m)). Yet
| cos(kπ/(2m))| = cos(π/(2m)) has at most four residue solutions k ≡ ±1, 2m ± 1 (mod 4m),
contradicting φ(4m) ≥ 8.

Therefore α∗ (2m) ∈
/ Q for all m ≥ 3. Since ξm ∈
/ {0, 1} is algebraic, α∗ (2m) is irrational,
α∗ (2m)
and ξm
= 2 is algebraic, the Gelfond and Schneider theorem [4, 10] implies that α∗ (2m) is
transcendental for every m ≥ 3.

3

Universal Bipartite Inclusions and Girth Bounds

Proof of Theorem 1.3. Let G = (V1 ⊔ V2 , E) be a bipartite graph.
ϕ
Proof of (a). Let α ∈ HG
and A ∈ PG (R). Deleting any zero rows and columns (corresponding
to zero diagonal entries) reduces A to a matrix in PG′ (R) on an induced bipartite subgraph G′
with strictly positive diagonal entries. Positive diagonal congruence is equivariant under both
ϕα and ψα (for any positive diagonal matrix D and any α ∈ R, ϕα [DAD] = Dα ϕα [A]Dα and
ψα [DAD] = Dα ψα [A]Dα ) and reduces A to


Ip B
e
A=
∈ PG′ (R) ⊆ PKp,q (R),
B T Iq
e ⪰ 0 ⇐⇒ ∥B∥2 ≤ 1. (If p = 0 or q = 0, the matrix is
where Bij = 0 for {i, j} ∈
/ E(G′ ) and A
Ip
ϕα [B] 
ϕ
ϕ
e
⪰ 0,
⊆ HG
diagonal and the claim is trivial.) Because α ∈ HG
′ , we have ϕα [A] =
ϕα [B]T Iq
which is equivalent to ∥ϕα [B]∥2 ≤ 1. Since |ψα (B)ij | = ϕα (Bij ) entrywise for every α ∈ R
(including α = 0), for any unit vectors u ∈ Rp and v ∈ Rq ,
T

u ψα (B)v ≤

p X
q
X

|ui | |vj | ϕα (Bij ) = |u|T ϕα [B]|v| ≤ ∥ϕα [B]∥2 ∥|u|∥2 ∥|v|∥2 ≤ 1.

i=1 j=1

e ⪰ 0 and thus ψα [A] ∈ PG (R). This proves Hϕ ⊆ Hψ .
Hence ∥ψα (B)∥2 ≤ 1, so ψα [A]
G
G
ψ
If G is connected with |V | ≥ 3, then P3 is an induced subgraph of G, so HG
⊆ HG = [1, ∞)
ϕ
by [6, Theorem 4.10]. Moreover, [2, ∞) ⊆ HG
(indeed, for ∥B∥2 ≤ 1 and α ≥ 2, every entry
α
2
satisfies |Bij | ≤ 1, hence |Bij | ≤ Bij , and B ◦ B is a principal submatrix of B ⊗ B, giving
ϕ
ψ
ψ
∥|B|◦α ∥2 ≤ ∥B ◦ B∥2 ≤ ∥B ⊗ B∥2 = ∥B∥22 ≤ 1). Combined with HG
⊆ HG
and 1 ∈ HG
, we
ψ
obtain {1} ∪ [2, ∞) ⊆ HG
⊆ [1, ∞).
Proof of (b) and (c). Because G is bipartite, every cycle in G has even length. If G has finite
girth 2g ≥ 4, then any cycle C2g of shortest length in G cannot have a chord (a chord would
create a strictly shorter cycle), so C2g is an induced subgraph of G. By monotonicity of preserver
sets under induced subgraphs (padding a matrix in PC2g (R) with zeros yields a matrix in PG (R)),
Theorem 1.1 yields


ϕ
ϕ
HG
⊆ HC
= α∗ (2g), ∞ ,
2g

proving (c). When G contains a 4-cycle, its girth is 2g = 4 (as bipartite graphs are triangle-free),
ϕ
ϕ
ϕ
ϕ
so HG
⊆ HC
= [2, ∞). Combining this with [2, ∞) ⊆ HG
establishes HG
= [2, ∞), proving
4
(b).

11


4

Signed-Power Phase Transition and Norm Blow-Up on Kn,n

We now prove Theorems 1.4 and 1.5, establishing the exact transition at α = 2 and constructing
both the asymptotic projective-plane family and the explicit small-n witnesses.
Proof of Theorem 1.4. Proof of (a). For α = 1, ψ1 (B) = B. For α ≥ 2 and any B ∈ Rn×n with
2 . As in the proof of
∥B∥2 ≤ 1, we have |Bij | ≤ 1 for all i, j, hence |ψα (B)ij | = |Bij |α ≤ Bij
n
Theorem 1.3(a), for any unit vectors u, v ∈ R ,
|uT ψα (B)v| ≤ |u|T (B ◦ B)|v| ≤ ∥B ◦ B∥2 ≤ ∥B ⊗ B∥2 = ∥B∥22 ≤ 1.
Equality is attained at B = In (or B = E11 ), where ∥ψα (B)∥2 = 1.
Proof of (b). Fix any prime power q ≥ 2, and let Nq ∈ {0, 1}v×v (v = q 2 + q + 1) be the pointline incidence matrix of the Desarguesian projective plane P G(2, q) = P2 (Fq ). Every line contains
k = q + 1 points, every point lies on q + 1 lines, and every pair of distinct points determines a
unique line (λ = 1); equivalently,
Nq NqT = qIv + Jv ,

Nq Jv = Jv Nq = (q + 1)Jv ,
√
q2 + q

√
q+1− q

where Jv = 11T . Set Q := QP G(2,q) = (aq + bq )Nq − bq Jv , with aq = v√q and bq = v√q .
2
√
T
√
√1
Note that aq > 0, bq > 0 (since q + 1 > q), and aq + bq = q v+q+1
q = q . Using Nq Nq = qIv + Jv
and Jv2 = vJv , we compute
QQT = (aq + bq )2 (qIv + Jv ) − 2bq (aq + bq )(q + 1)Jv + vb2q Jv


1 2(q + 1)
2
= Iv +
− √
bq + vbq Jv .
q
q
Expanding the coefficient of Jv with bq =
2

v q


1 2(q + 1)
− √
bq + vb2q
q
q


√
q+1− q
√
gives
v q

√
√
= v 2 − 2v(q + 1)(q + 1 − q) + v(q + 1 − q)2
h
√
√ i
= v (q 2 + q + 1) − (q + 1 − q)(q + 1 + q)
h
i
= v (q 2 + q + 1) − (q + 1)2 − q = 0.

Hence QQT = Iv , so Q ∈ O(v). Furthermore, every row of Q contains q + 1 entries equal to +aq
and v − (q + 1) = q 2 entries equal to −bq , so its row sum is
2

(q + 1)aq − q bq =

(q + 1)(q 2 +

√

q) − q 2 (q + 1 −
√
v q

√

q)

√
(q 2 + q + 1) q
=
= 1,
√
v q

√
proving Q1 = 1. When q = m2 is a square prime power, q = m and v = m4 + m2 + 1 =
(m2 + m + 1)(m2 − m + 1), so m2 − m + 1 cancels identically in both fractions:
am2 =

m4 + m
m+1
= 2
,
4
2
m(m + m + 1)
m +m+1

bm2 =

m2 − m + 1
1
=
4
2
2
m(m + m + 1)
m(m + m + 1)

(all-integer parametric identities verified in Lean as pg2 square diag id, pg2 square off id,
and pg2 square rowsum id).
Testing ψα (Q) against the unit vector √1v 1 yields
∥ψα (Q)∥2 ≥

1 T
1 ψα (Q)1 = (q + 1)aαq − q 2 bαq .
v
12


For every q ≥ 2, since q 2 + q + 1 ≤ q(q + 2) and q + 1 −
inequalities
q2
q
aq > 2
√ ≥
√ ,
(q + q + 1) q
(q + 2) q

√

q < q (as
bq <

√

q > 1), we have the explicit

q
√ = q −3/2 .
q2 q

Consequently, for every α ∈ (1, 2) and every prime power q ≥ 2,

α

α

q
q
α
2 α
2
−3α/2
1−α/2
1−α
(q + 1)aq − q bq > q
.
−q ·q
=q
−q
√
(q + 2) q
q+2

(4)

(5)

As q → ∞ with α ∈ (1, 2) fixed, (q/(q + 2))α → 1 and q 1−α → 0, so (q + 1)aαq − q 2 bαq =
q 1−α/2 (1 + o(1)) → +∞.
Proof of (c). Fix α ∈ (1, 2). For the upper bound, let B ∈ Rn×n with ∥B∥2 ≤ 1, and let
2 )α−1 and applying Hölder’s inequality
u, v ∈ Rn be unit vectors. Writing |Bij |α = |Bij |2−α (Bij
1
1
with conjugate exponents 2−α
and α−1
gives
|uT ψα (B)v| ≤

n
X

|ui | |vj | |Bij |

2−α

2
|ui | |vj | Bij

α−1

i,j=1


≤

n
X

2−α 
|ui | |vj | |Bij |

i,j=1

n
X



α−1
2
|ui | |vj | Bij

i,j=1

.
∥B ◦ B∥α−1
≤ ∥|B|∥2−α
2
2
√
√
Since ∥|B|∥2 ≤ ∥|B|∥F = ∥B∥F ≤ n ∥B∥2 ≤ n and ∥B ◦ B∥2 ≤ ∥B∥22 ≤ 1, we obtain
√ 2−α
∥ψα (B)∥2 ≤ ( n)
= n(2−α)/2 .
For the sharp lower bound of order n(2−α)/2 , let d ≥ 1 and N = 3d . The discrete Fourier matrix
FFd on Fd3 is symmetric and unitary with FF2d = Pinv (the negation involution (Pinv f )(x) = f (−x))
3

3

1
and FFd = FF∗d = FF−1
d . Hence Bd = Re(FFd ) = 2 (FFd + FFd ) is real symmetric and satisfies
3

3

3

3

Bd2 =

3

3

1 2
1
2
FFd + FFd FFd + FFd FFd + FFd = (IN + Pinv ) ⪯ IN ,
3
3
3
3
3
3
4
2

so ∥Bd ∥2 = 1 (with equality on the constant vector 1). Row 0 of Bd has N entries equal to
+N −1/2 ; every nonzero row x ∈ Fd3 \ {0} has N/3 entries equal to +N −1/2 (where ⟨x, y⟩ = 0) and
2N/3 entries equal to − 21 N −1/2 (where ⟨x, y⟩ = ±1, as Re(e±2πi/3 ) = −1/2). Testing ψα (Bd )
against √1N 1 yields
∥ψα (Bd )∥2 ≥


1 T
1
1 − 21−α 1−α/2
1 − 21−α 1−α/2
1 ψα (Bd )1 =
N 1−α/2 + (N − 1)
N
>
N
N
N
3
3
1−α

because 1 > 1−23
> 0 for α ∈ (1, 2). For any integer n ≥ 3, let d := ⌊log3 n⌋ ≥ 1 so that
n/3 < N = 3d ≤ n, and pad Bd with zeros to n × n to obtain
sup ∥ψα (B)∥2 ≥
B∈Rn×n
∥B∥2 ≤1

1 − 21−α  n 1−α/2 1 − 21−α (2−α)/2
= 2−α/2 n
.
3
3
3

To obtain the orthogonal-matrix lower bound from part (b), choose q0(α) ≥ 2 such that (q/(q +
2))α − q 1−α ≥ 1/2 for all q ≥ q0 (α). Set n0 (α) := max 16, (4q0 (α))2 , and let n ≥ n0 (α). Set
√
N := ⌊ n − 1⌋ ≥ 3 and k := ⌊N/2⌋ ≥ 1. By Bertrand’s postulate, there exists a prime q with
k < q ≤ 2k ≤ N , whence q ≥ k + 1 > N/2. Since n ≥ 16, we have
√
√
N
n−2
n
q>
>
≥
≥ q0 (α),
2
2
4
13


√
√
√
and since q ≤ n−1, the projective plane order satisfies v = q 2 +q+1 ≤ ( n−1)2 +( n−1)+1 =
√
n − n + 1 < n. Padding QP G(2,q) with In−v produces an orthogonal matrix Q ∈ O(n), and (5)
yields
 √ 1−α/2
1 1−α/2 1
n
∥ψα (Q)∥2 ≥ ∥ψα (QP G(2,q) )∥2 ≥ q
≥
= 2α−3 n(2−α)/4 .
2
2
4
ψ
Proof of (d). By Theorem 1.3(a), {1} ∪ [2, ∞) ⊆ HK
⊆ [1, ∞) and CEψ
H (Kn,n ) ≤ 2 for
n,n
all n ≥ 2. Conversely, for every α ∈ (1, 2), part (c) guarantees ∥ψα (B)∥2 > 1 for a contraction
ψ
and CEψ
B ∈ Rn×n whenever n is large enough that 2α−3 n(2−α)/4 > 1; hence α ∈
/ HK
H (Kn,n ) >
n,n
T∞
ψ
ψ
=
α for all sufficiently large n. Letting α ↑ 2 proves limn→∞ CEH (Kn,n ) = 2 and n=1 HK
n,n
{1} ∪ [2, ∞).

Proof of Theorem 1.5. Proof of (a). Write M14 := 14Q6 = circ(A, B, C) with 2 × 2 blocks A =
T is
14I2 − J2 , B = 3J2 , and C = −2J2 . Using J22 = 2J2 , the diagonal block of M14 M14
A2 + B 2 + C 2 = (196I2 − 28J2 + 2J2 ) + 18J2 + 8J2 = 196I2 ,
and the off-diagonal block is
AB + BC + CA = (42 − 6)J2 − 12J2 + (−28 + 4)J2 = 0,
so Q6 QT6 = I6 . Each row of M14 is a permutation of (13, 3, 3, −2, −2, −1), whose sum is 14; hence
Q6 1 = 1 and
1
13α + 2 · 3α − 2 · 2α − 1
λ1 (α) := 1T ψα (Q6 )1 =
.
6
14α
Differentiating at α = 1 yields
λ′1 (1) =

1
1313 · 36
13 log 13 + 6 log 3 − 4 log 2 − 14 log 14
=
log 4
.
14
14
2 · 1414

Exact integer arithmetic gives 1313 · 36 = 220795952705752437 > 177792109208928256 = 24 · 1414
(verified in Lean as q6 deriv pos int), so λ′1 (1) > 0. Moreover, at α = 21/20, the exact 20-th
power integer inequalities (Appendix A, Lean theorem q6 alpha 21 20 cert)
L13 =

5542
< 1321/20 ,
375

L3 =

2377
< 321/20 ,
750

U2 =

1553
> 221/20 ,
750

U14 =

639
> 1421/20
40

1
1
1
give L13 + 2L3 − 2U2 − 1 − U14 = 1000
> 0, certifying λ1 (21/20) ≥ 1 + 1000U
= 1 + 15975
>
14
1.0000625 > 1 (with 50-digit value 1.000114338 . . . verified in verify/hp check.py). Padding Q6
ψ
with zeros proves 21/20 ∈
/ HK
and CEψ
H (Kn,n ) > 1 for all n ≥ 6.
n,n
Proof of (b). By Singer’s theorem [11], P G(2, 2) and P G(2, 4) admit cyclic incidence matrices
N7 (difference set {0, 1, 3} mod 7) and N21 (difference set {0, 1, 4, 14, 16} mod 21), whose BIBD
T = 4I +J are verified directly (and in Lean as fano bibd
identities N7 N7T = 2I7 +J7 and N21 N21
21
21
and pg24 bibd). For any prime power q ≥ 2, the rescaled function hq (α) := (q + 1) − q 2 (bq /aq )α −
α
′′
2
2
α
a−α
q satisfies aq hq (α) = λ1 (ψα (QP G(2,q) )) − 1, hq (1) = 0, and hq (α) = −q (log(bq /aq )) (bq /aq ) −
(log aq )2 a−α
< 0 for all α ∈ R; hence hq is strictly concave, so whenever hq (α0 ) > 0 for some
q
α0 > 1, there is a unique crossing root αq > α0 and λ1 (ψα (QP G(2,q) )) > 1 for every α ∈ (1, αq ).
√
√
√
2−2
3771
For P G(2, 2), a2 = 2 72+1 and b2 = 3 14
; using 1393
2 < 577
985 <
408 gives a2 > 6895 and b2 <
305
121
3771 6/5
305 6/5
14
and Ub = 125
> ( 1904
)
yield
1904 , and the exact 5-th power bounds La = 250 < ( 6895 )
ψ
1
3La − 4Ub − 1 = 250 > 0 (Lean theorem fano alpha 6 5 cert), certifying 6/5 ∈
/ HKn,n and
ψ
(1, αFano ) ∩ HK
= ∅ (αFano = 1.294241 . . .) for all n ≥ 7.
n,n
For P G(2, 4), Theorem 1.4(b) with m = 2 gives a4 = 3/7 = 6/14 and b4 = 1/14. At α = 3/2,
√
 3/2
 3/2
6
1
30 6 − 16
1 T
√
1 ψ3/2 (QP G(2,4) )1 = 5
− 16
=
.
21
14
14
14 14

14


√
√
√
√
√
Now
√ 30 6 − 16 > 14 14 ⇐⇒ 15 6 > 8 + 7 14 ⇐⇒ 1350 > 750 + 112 14 ⇐⇒ 75 >
14 14 ⇐⇒ 5625 > 2744, which holds strictly (Lean theorem pg24 alpha 3 2 cert). Thus
ψ
for all n ≥ 21.
3/2 ∈
/ HK
n,n
θ
θ T
Proof of (c). Let u = (cos θ, √sin
, . . . , √sin
) ∈ Rn with θ ∈ (0, π/4), so ∥u∥2 = 1 and
n−1
n−1
√
Qn (θ) = In − 2uuT ∈ O(n). Its entries are (Qn )11 = − cos(2θ), (Qn )1j = (Qn )j1 = − sin(2θ)
n−1
2

2

sin θ
sin θ
(j ≥ 2), (Qn )jj = 1 − 2 n−1
(j ≥ 2), and (Qn )jk = − 2 n−1
(2 ≤ j ̸= k ≤ n). Apply ψα (Qn (θ))
1
1
T
to the unit vector v := (0, √n−1 , . . . , √n−1 ) :


ψα (Qn (θ))v 1 = −(sin 2θ)α (n − 1)(1−α)/2 ,

α

α 

2 sin2 θ
2 sin2 θ
1
1−
− (n − 2)
(j ≥ 2).
ψα (Qn (θ))v j = √
n−1
n−1
n−1

For fixed α ∈ (1, 2), we have 1 − α ∈ (−1, 0), so (n − 1)−1 = o (n − 1)1−α and (n − 1)2(1−α) =
o (n − 1)1−α . Computing ∥ψα (Qn (θ))v∥22 gives
h
i2
∥ψα (Qn (θ))v∥22 = (sin 2θ)2α (n − 1)1−α + 1 − (2 sin2 θ)α (n − 1)1−α + o (n − 1)1−α
h
i

= 1 + (sin 2θ)2α − 2(2 sin2 θ)α (n − 1)1−α + o (n − 1)1−α


= 1 + 2(2 sin2 θ)α 2α−1 (cos θ)2α − 1 (n − 1)1−α + o (n − 1)1−α .
Since 2α−1 > 1, choosing θ ∈ (0, π/4) small enough so that 2α−1 (cos θ)2α > 1 guarantees
∥ψα (Qn (θ))∥2 > 1 for all sufficiently large n. At n = 7, α = 1.05, and θ = 0.55, the 2 × 2
quotient norm on span{e1 , v} already exceeds 1.00043.

5

Formal Verification and Reproducibility Architecture

To guarantee full auditability, our companion repository provides four independent verification
layers: (i) a zero-float pure-stdlib Python verifier (verify/verify zero float.py, audited to
AST counts (0, 0, 0) for float literals, float() calls, and floating-point module imports) certifying selected algebraic identities, all finite rational/integer certificates, rigorous rational interval
enclosures for α∗ (2m) (2 ≤ m ≤ 6), and parity of those certified constants with this paper; (ii) a
50-digit mpmath check (verify/hp check.py) covering all printed numerical values and crossing
roots; (iii) a pytest suite with adversarial negative controls; and (iv) a pure-Init Lean 4.36.0 formalization (built with warnings treated as errors, zero sorry, zero admit, zero native decide).
Table 1 maps each theorem in this paper to its machine-checked Lean 4.36.0 declarations and
states honestly which analytic steps are proved on paper rather than formalized in Lean. Every
public declaration in GkrRealCone/AuditAxioms.lean depends only on standard Lean axioms
⊆ {propext, Quot.sound} (with zero Classical.choice and zero Lean.ofReduceBool).

6

Open Questions

Two natural questions remain open in the real-cone theory of bipartite graphs. First, for theta
graphs Θ(3, 3, 3) (girth 6), Theorem 1.3(c) yields CEϕH (Θ(3, 3, 3)) ≥ α∗ (6); does equality hold
for Θ(3, 3, 3)? (For general girth-6 bipartite graphs, equality fails: on the bipartite point-line
incidence graph of P G(2, 3), the signed circulant biadjacency
matrix S = I − P − P 3 − P 9
p
√
modulo 13 satisfies (SS T − 4I)2 = 13I − J, so ∥S∥2 = 4 + 13 and normalizing B := S/∥S∥2
√
√
yields ∥|B|◦α ∥2 = 4(4 + 13)−α/2 , forcing CEϕH ≥ 2 log 4/ log(4 + 13) > 4/3 > α∗ (6).) Second,
for signed powers on small complete bipartite graphs Kp,q (p ≤ 5), numerical exploration finds no
ψ
ψ
counterexample to HK
= [1, ∞) or HK
= [1, ∞); determining the exact smallest pair (p, q)
2,m
5,5
with CEψ
H (Kp,q ) > 1 (now bounded above by (6, 6)) remains an appealing open problem.
15


Paper Result

Lean 4.36.0 Declarations
(GkrRealCone)

Scope Note (Paper vs. Lean)

Theorem 1.1 (odd
cycles)

odd cycle alt sign edge,
odd cycle alt sign wrap

Exact all-m alternating-signature sign
identities checked in Lean; Perron and
spectral-radius step proved on paper.

Theorem 1.1 (even
cycles)

chebyshev sum ineq,
tanPoly odd const pos

General finite Chebyshev sum
inequality over Z and all-order
tangent-polynomial positivity checked
in Lean; unitary conjugation,
Perron-entropy identity, and Taylor
convergence proved on paper.

Corollary 1.2

alpha6 irrational

Irrationality of α∗ (6) (3p ̸= 4q ) checked
in Lean; Galois argument (m ≥ 4),
Gelfond and Schneider transcendence,
and asymptotics proved on paper.

Theorem 1.4
(P G(2, m2 ))

pg2 square diag id,
pg2 square off id,
pg2 square rowsum id

All-m parametric orthogonality and
row-sum identities for QP G(2,m2 )
checked in Lean; general P G(2, q)
existence, Bertrand’s postulate, and
Hölder upper bound proved on paper.

Theorem 1.5(a)
(n = 6)

q6 orthogonal, q6 row sum,
q6 col sum, q6 deriv pos int,
q6 alpha 21 20 cert

Full 6 × 6 integer orthogonality,
row/column sums, derivative integer
bound, and 20-th power certificate for
α = 21/20 checked in Lean.

Theorem 1.5(b)
(n = 7, 21)

fano bibd, fano alpha 6 5 cert,
pg24 bibd, pg24 orthogonal,
pg24 row sum,
pg24 alpha 3 2 cert

Full Singer circulant BIBD identities,
P G(2, 4) orthogonality/row sums, and
exact integer certificates for α = 6/5
(n = 7) and α = 3/2 (n = 21) checked
in Lean.

Table 1: Explicit correspondence between theorems in the paper and machine-checked pure-Init
Lean 4.36.0 declarations (standard axioms ⊆ {propext, Quot.sound}).

A

Exact Certificate Parameters and Certified Enclosures

For complete self-containment, we record every numerical constant and exact rational certificate
verified by verify/verify zero float.py and lean/GkrRealCone/Certificates.lean.

A.1

Certified Even-Cycle Critical Exponents

Table 2 lists the exact algebraic forms and 12-digit certified rational enclosures of α∗ (2m) =
log 2/ log(2 cos(π/(2m))) computed in exact rational interval arithmetic.

A.2

Explicit 6 × 6 Block-Circulant Orthogonal Witness Q6

The integer matrix 14Q6 = circ(14I2 − J2 , 3J2 , −2J2 ) is

13 −1 3
3 −2 −2
−1 13 3
3 −2 −2


−2 −2 13 −1 3
3
.

14Q6 = 
3
−2 −2 −1 13 3

3
3 −2 −2 13 −1
3
3 −2 −2 −1 13


16


2m

Exact formula for α∗ (2m)

Certified enclosure (10−12 grid)

Decimal value

4
6
8

2

[2, 2]
[1.261859507142, 1.261859507143]
[1.128952765027, 1.128952765028]

2
1.261859507143
1.128952765027

[1.078047420051, 1.078047420052]

1.078047420051

[1.052648960423, 1.052648960424]

1.052648960424

2 log 2
log 3
log 2
√

√
2+ 2
log
√ 2√
log (5+ 5)/2
log 2
√
√
log 2+ 3
log

10
12

Table 2: Certified even-cycle critical exponents α∗ (2m) from Theorem 1.1.
Its exact integer derivative certificate at α = 1+ is
1313 · 36 = 220795952705752437 > 177792109208928256 = 24 · 1414 .
2377
Its exact 20-th power certificate at α = 21/20 uses the rational bounds L13 = 5542
375 , L3 = 750 ,
1553
639
U2 = 750 , U14 = 40 , satisfying

554220 < 1321 · 37520 ,

237720 < 321 · 75020 ,

221 · 75020 < 155320 ,

1421 · 4020 < 63920 ,

1
and L13 + 2L3 − 2U2 − 1 − U14 = 1000
> 0.

A.3

Explicit Singer Circulants for P G(2, 2) and P G(2, 4)

 Fano plane P G(2, 2) (n
N7 has (i, j) entry 1 iff (j − i) mod 7 ∈ {0, 1, 3}, and 0
√ = 7):
577
3771
305
otherwise. With 1393
2
<
<
,
985
408 we have a2 > 6895 and b2 < 1904 . At α = 6/5, the 5-th
3771 6/5
305 6/5
14
1
and Ub = 125
> ( 1904
) satisfy 3La − 4Ub − 1 = 250
> 0.
power bounds La = 121
250 < ( 6895 )
The exact crossing root is αFano = 1.294241135881 . . ..
 Rational projective plane P G(2, 4) (n = 21): N21 has (i, j) entry 1 iff (j − i) mod 21 ∈
{0, 1, 4, 14, 16}, and 0 otherwise; 14QP G(2,4) has entry +6 on N21 and −1 elsewhere. At α =
√

3/2, λ1 (3/2) = 3014√6−16
= 1.097387875046 . . . > 1 is certified by 752 = 5625 > 2744 = 143 .
14
The exact crossing root is αP G(2,4) = 1.707517544568 . . ..

References
[1] R. Bhatia and L. Elsner, Positivity preserving Hadamard matrix functions, Positivity 11
(2007), 583 to 588.
[2] L. Bouthat and D. Guillot, Nonintegral critical exponents of graphs: five vertices, theta
graphs, and triangle-free counterexamples, arXiv:2612.09089, December 2026.
[3] C. H. FitzGerald and R. A. Horn, On fractional Hadamard powers of positive definite matrices, J. Math. Anal. Appl. 61 (1977), 633 to 642.
[4] A. O. Gelfond, Sur le septième problème de Hilbert, Bull. Acad. Sci. URSS 7 (1934), 623 to
634.
[5] D. Guillot, A. Khare, and B. Rajaratnam, Complete characterization of Hadamard powers
preserving Loewner positivity, monotonicity, and convexity, J. Math. Anal. Appl. 425 (2015),
489 to 507.
[6] D. Guillot, A. Khare, and B. Rajaratnam, Critical exponents of graphs, J. Combin. Theory
Ser. A 139 (2016), 30 to 58 (arXiv:1504.04069, April 2015).

17


[7] D. Guillot, A. Khare, and B. Rajaratnam, The critical exponent: a novel graph invariant,
Sém. Lothar. Combin. 78B (2017), Art. 62, 12 pp. (FPSAC 2017; arXiv:1802.06976).
[8] D. Guillot, A. Khare, and B. Rajaratnam, Corrigendum: Critical exponents of graphs, J.
Combin. Theory Ser. A 223 (2026), 106222 (June 2026).
[9] F. Hiai, Monotonicity for entrywise functions of matrices, Linear Algebra Appl. 431 (2009),
1125 to 1146.
[10] T. Schneider, Transzendenzuntersuchungen periodischer Funktionen I. Transzendenz von
Potenzen, J. Reine Angew. Math. 172 (1935), 65 to 69.
[11] J. Singer, A theorem in finite projective geometry and some applications to number theory,
Trans. Amer. Math. Soc. 43 (1938), 377 to 385.

18
