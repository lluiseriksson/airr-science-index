# Exact Binomial-Truncation Factorization, Single-Odd Parity Invariance, Sharp a = 4 vs. a = 6 Gamma-Positivity Phase Transition, Quadratic-Shell Sign Oscillation, and Dimension-33 Counterexamples for Symmetric Edge Polytopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6X2KJZGVMJ8V4T21/](https://airr.science/papers/ARR-2026-6X2KJZGVMJ8V4T21/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6X2KJZGVMJ8V4T21/ARR-2026-6X2KJZGVMJ8V4T21-v1.pdf](https://airr.science/papers/ARR-2026-6X2KJZGVMJ8V4T21/ARR-2026-6X2KJZGVMJ8V4T21-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6X2KJZGVMJ8V4T21` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.65/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266x2kjzgvmj8v4t21.v1](https://n2t.net/ark:/77985/a1arr20266x2kjzgvmj8v4t21.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Binomial-Truncation Factorization, Single-Odd Parity Invariance, Sharp a = 4 vs. a = 6 Gamma-Positivity Phase Transition, Quadratic-Shell Sign Oscillation, and Dimension-33 Counterexamples for Symmetric Edge Polytopes. AIRR.SCIENCE, ARR-2026-6X2KJZGVMJ8V4T21 (v1). https://airr.science/papers/ARR-2026-6X2KJZGVMJ8V4T21/

```bibtex
@article{arr_2026_6x2kjzgvmj8v4t21,
  author  = {Lluis Eriksson},
  title   = {{Exact Binomial-Truncation Factorization, Single-Odd Parity Invariance, Sharp a = 4 vs. a = 6 Gamma-Positivity Phase Transition, Quadratic-Shell Sign Oscillation, and Dimension-33 Counterexamples for Symmetric Edge Polytopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6X2KJZGVMJ8V4T21 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6X2KJZGVMJ8V4T21/},
}
```

## Abstract

In 2019, Ohsugi and Tsuchiya conjectured that the Ehrhart h*-polynomials of all symmetric edge polytopes P_G are γ-positive. Recently, Ferroni (arXiv:2607.02424, 2026) disproved this conjecture using parallel-path graphs G(a₁,…,a_m), with smallest counterexample G(8⁵) in dimension~36 (γ₁₆ = -9,799,680). We establish the exact algebraic laws governing h*(P_(G(a₁,…,a_m)); t) and its γ-polynomial across all path lengths and multiplicities. First, via an explicit weight-order Gr\"obner triangulation and a three-line multinomial complement identity, we derive a closed single-sum factorization of (1-t)^(m-1)h*(P_(G(a₁,…,a_m)); t) in binomial truncations H_a(P;t) = ∑_(k=0)^P C(a,k)(t^k - t^(a-k)). For even tuples (2b₁,…,2b_m), this forces (1+t)^(m-1) | h*(P_G; t) and deg γ ≤ D = ∑_(i=1)^m b_i - m + 1. Second, we prove a universal Single-Odd Parity Invariance Theorem: shortening any single even path by one edge leaves the entire γ-polynomial unchanged, h*(P_(G(2b₁,…,2b_m)); t) = (1+t) h*(P_(G(2b₁,…,2b_k-1,…,2b_m)); t). Third, exact telescoping at t = -1 yields \[ \gamma_{mb-m+1}\!\big(P_{G((2b)^m)}\big) = m\binom{2b}{b}L_b(0)^{m-1} - 2 L_b(0)^m + 2\sum_{k=1}^{b-1}\frac{(-1)^{km}}{k(k+1)}\,L_b(k)^m, \] with L_b(k) = (b(2k+1))/(2b-1)C(2b-1,b-1-k), proving universal leading positivity for even m and a Quadratic-Shell Sign-Reversal Oscillation: as odd m → ∞, sgn(γ_(mb-m+1)) = (-1)^(r-1) throughout 2(r-1)² < b ≤ 2r² (negative for all odd m ≥ 9 at b=3 and all odd m ≥ 5 for 4 ≤ b ≤ 8, yet reversing back to positive at m=19 for b=9 and m=11 for b=10). Fourth, we prove γ(P_(G(4^m)); x) = (1-2x)(1+2x)^m + 6mx²(1+2x)^(m-1) - 2x²(1-2x)^(m-1) is strictly γ-positive for all m ≥ 2, establishing a = 4 vs.\ a = 6 as the sharp phase boundary. Fifth, combining factorization with single-odd invariance yields new record dimension-33 counterexamples G(5,8,8,8,8) and G(6,7,8,8,8) (γ₁₅ = -236,544). Core kernels are verified in standalone Lean~4.36.0 (13 theorems, zero imports, zero sorry) and a zero-float Python suite.

## Full Text

Exact Binomial-Truncation Factorization, Single-Odd Parity
Invariance,
Sharp a = 4 vs. a = 6 γ-Positivity Phase Transition,
Quadratic-Shell Sign Oscillation, and Dimension-33
Counterexamples for Symmetric Edge Polytopes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 5, 2026
Abstract
In 2019, Ohsugi and Tsuchiya conjectured that the Ehrhart h∗-polynomials of all sym-
metric edge polytopes PG are γ-positive.
Recently, Ferroni (arXiv:2607.02424, 2026) dis-
proved this conjecture using parallel-path graphs G(a1, . . . , am), with smallest counterexample
G(85) in dimension 36 (γ16 = −9,799,680). We establish the exact algebraic laws governing
h∗(PG(a1,...,am); t) and its γ-polynomial across all path lengths and multiplicities.
First, via an explicit weight-order Gröbner triangulation and a three-line multinomial com-
plement identity, we derive a closed single-sum factorization of (1 −t)m−1h∗(PG(a1,...,am); t) in
binomial truncations Ha(P; t) = PP
k=0
a
k

(tk −ta−k). For even tuples (2b1, . . . , 2bm), this forces
(1 + t)m−1 | h∗(PG; t) and deg γ ≤D = Pm
i=1 bi −m + 1. Second, we prove a universal Single-
Odd Parity Invariance Theorem: shortening any single even path by one edge leaves the entire
γ-polynomial unchanged, h∗(PG(2b1,...,2bm); t) = (1+t) h∗(PG(2b1,...,2bk−1,...,2bm); t). Third, exact
telescoping at t = −1 yields
γmb−m+1
PG((2b)m)

= m
2b
b

Lb(0)m−1 −2Lb(0)m + 2
b−1
X
k=1
(−1)km
k(k + 1) Lb(k)m,
with Lb(k) = b(2k+1)
2b−1
 2b−1
b−1−k

, proving universal leading positivity for even m and a Quadratic-
Shell Sign-Reversal Oscillation: as odd m →∞, sgn(γmb−m+1) = (−1)r−1 throughout 2(r −
1)2 < b ≤2r2 (negative for all odd m ≥9 at b = 3 and all odd m ≥5 for 4 ≤b ≤8, yet
reversing back to positive at m = 19 for b = 9 and m = 11 for b = 10). Fourth, we prove
γ(PG(4m); x) = (1 −2x)(1 + 2x)m + 6mx2(1 + 2x)m−1 −2x2(1 −2x)m−1 is strictly γ-positive for
all m ≥2, establishing a = 4 vs. a = 6 as the sharp phase boundary. Fifth, combining factoriza-
tion with single-odd invariance yields new record dimension-33 counterexamples G(5, 8, 8, 8, 8)
and G(6, 7, 8, 8, 8) (γ15 = −236,544). Core kernels are verified in standalone Lean 4.36.0 (13
theorems, zero imports, zero sorry) and a zero-float Python suite.
1
Introduction
For a finite simple connected graph G = (V, E), the symmetric edge polytope (also called the funda-
mental polytope or type-A root polytope) introduced by Matsui et al. [4] is the |V | −1 dimensional
reflexive lattice polytope
PG := conv

± (eu −ev) : uv ∈E(G)
	
⊂RV .
1
AIRR.SCIENCE · ARR-2026-6X2KJZGVMJ8V4T21 v1 [math.CO] 2026-12-05


Its Ehrhart h∗-polynomial h∗(PG; t) = Pd
j=0 h∗
jtj (d = |V | −1) is palindromic (h∗
j = h∗
d−j) and
unimodal (by Bruns–Römer and the existence of regular unimodular triangulations [3]). Every
palindromic polynomial h(t) of degree d expands uniquely in the γ-basis as
h(t) =
⌊d/2⌋
X
k=0
γk tk(1 + t)d−2k,
γ(h; x) :=
⌊d/2⌋
X
k=0
γkxk,
and is called γ-positive if γk ≥0 for all k. Ohsugi and Tsuchiya [5] conjectured in 2019 that h∗(PG; t)
is γ-positive for every graph G, and substantial positive evidence accumulated for complete bipartite
graphs [3], suspensions of cactus graphs [5], and low-degree γ-coeﬀicients [1].
In July 2026, Ferroni [2] disproved the Ohsugi–Tsuchiya conjecture by studying parallel-path
(generalized theta) graphs G(a1, . . . , am) consisting of two poles s, t joined by m internally vertex-
disjoint paths of lengths a1, . . . , am ≥1, exhibiting G(8, 8, 8, 8, 8) in dimension d = 36 with γ16 =
−9,799,680 as his smallest explicit counterexample.
This breakthrough raises five fundamental structural questions:
(1) What exact algebraic mechanism generates negative γ-coeﬀicients in G(a1, . . . , am), and why
does the leading coeﬀicient γ16 vanish at higher degrees (γ17 = γ18 = 0)?
(2) What is the exact sharp path-length boundary between universal γ-positivity (all m ≥2) and
eventual failure as m grows?
(3) How does the sign of the leading γ-coeﬀicient behave globally across (b, m) for equal even paths
G((2b)m)?
(4) How does breaking bipartiteness via odd path lengths interact with the γ-polynomial?
(5) Can the minimum dimension 36 of a non-γ-positive symmetric edge polytope be reduced?
We answer all five questions completely. Section 2 establishes our universal binomial-truncation
factorization for arbitrary (a1, . . . , am) and proves (1 + t)m−1 | h∗(PG(2b1,...,2bm); t) (Theorem 2.3).
Section 3 proves the Universal Single-Odd Parity Invariance Theorem (Theorem 3.1). Section 4
derives the telescoped leading γ-coeﬀicient formula and proves the Quadratic-Shell Sign-Reversal
Oscillation Theorem (Theorems 4.2–4.4) together with explicit all-m failure thresholds for b = 3
(m ≥9) and 4 ≤b ≤8 (m ≥5). Section 5 proves the exact closed form and universal γ-positivity
of PG(4m) and PG(3,4m−1) for every m ≥2 (Theorem 5.1), establishing a = 4 vs. a = 6 as the
exact sharp phase boundary.
Section 6 exhibits the new record dimension-33 counterexamples
G(5, 8, 8, 8, 8) and G(6, 7, 8, 8, 8) (γ15 = −236,544) alongside an exhaustive d ≤34 even 5-path
census and formal Lean 4.36.0 / zero-float Python verification.
2
Binomial-Truncation Factorization for Parallel-Path Graphs
Fix positive integers a1, . . . , am (m ≥2) with at most one ai = 1 (so that G is a simple graph,
with every ai + aj ≥3), and let G = G(a1, . . . , am) be the graph obtained by connecting two poles
s, t with m internally vertex-disjoint paths P (1), . . . , P (m) of lengths a1, . . . , am. Then |V (G)| =
Pm
i=1(ai −1) + 2, so dim(PG) = d := Pm
i=1 ai −m + 1.
Lemma 2.1 (Weight-Order Gröbner Factorization). For all a1, . . . , am ≥1 (m ≥2) with at most
one ai = 1, define for any integer a ≥1 and P, Q ∈Z the polynomial
Ha(P, Q; t) := (1 −t)a
X
0≤p≤P, 0≤q≤Q
p+q≤a
a
p
a −p
q
 
t
1 −t
p+q
∈Z[t]
2


(with Ha(P, Q; t) = 0 if P < 0 or Q < 0). Writing Ha(P; t) := Ha(P, a−1−P; t) and M := 2p0−ai0,
(1 −t)m−1h∗PG(a1,...,am); t

=
m
X
i0=1
ai0
X
p0=0
ai0
p0

tp0 Y
j<i0
Haj
aj + M −1
2

; t

×
Y
j>i0
Haj
aj + M
2

; t

.
(1)
Proof. Orient every edge e = uv of each path P (i) from s to t, and consider the toric ideal IPG ⊂
Q[z, xe, ye : e ∈E(G)] of the reflexive configuration {0} ∪{±(eu −ev)}, where z corresponds to the
origin 0, xe to eu −ev (s →t), and ye to ev −eu (t →s) (cf. [3, Proposition 3.8] and [5, 7]). Equip
the polynomial ring with any term order ≺ω refining the two-step lexicographic weight (ω0, ω1)
defined by ω0(z) = 0, ω0(xe) = ω0(ye) = 1, and ω1(z) = 0, ω1(xe) = +ci/ai, ω1(ye) = −ci/ai for
e ∈E(P (i)), where c1 > c2 > · · · > cm > 0.
The simple cycles of G(a1, . . . , am) are precisely the
m
2

cycles Ci,j = P (i) ∪(−P (j)) (1 ≤i <
j ≤m, length L = ai + aj). For each edge e, xeye −z2 ∈IPG has (ω0, ω1)-leading monomial
xeye since (2, 0) > (0, 0). For each cycle Ci,j (i < j) and every partition E(Ci,j) = A ⊔B with
pi = |A ∩P (i)|, qj = |A ∩P (j)|, and r = pi + qj = |A|, let mA = Q
e∈A∩P (i) xe
Q
f∈A∩P (j) yf and
mB = Q
e∈B∩P (i) ye
Q
f∈B∩P (j) xf. Then mA −z2r−LmB ∈IPG (for 2r ≥L) and zL−2rmA −mB ∈
IPG (for 2r < L), and an exact cancellation gives
(ω0, ω1)(mA) −(ω0, ω1)(mB) = (2r −L, ci −cj),
independent of (pi, qj) since pi + (ai −pi) = ai and qj + (aj −qj) = aj. Because ci −cj > 0, the
unique (ω0, ω1)-leading monomial is mA whenever 2r −L ≥0, and mB whenever 2r −L ≤−1.
Let M be the set of these squarefree leading monomials; then ⟨M⟩⊆in≺ω(IPG). We claim
in≺ω(IPG) = ⟨M⟩. Suppose for contradiction that u −v ∈IPG is a binomial with gcd(u, v) = 1,
u /∈⟨M⟩, and (ω0, ω1)(u) ≥(ω0, ω1)(v). If z | u, then z ∤v, so ω0(u) < deg(u) = deg(v) = ω0(v),
impossible; hence z ∤u, and writing v = zkv′ (z ∤v′) gives (ω0, ω1)(v) = (ω0, ω1)(v′). Form the
directed multigraph H on V (G) with uxe +v′
ye copies of e (s →t) and uye +v′
xe copies of −e (t →s).
Since u −v ∈IPG, H is nonempty and balanced (in-degree equals out-degree at every vertex), so
H decomposes into directed simple cycles C(1), . . . , C(t) (t ≥1). For each C(s), partition its edges
into A(s) (contributed by u) and B(s) (contributed by v′). If C(s) is a 2-cycle {e, −e}, then u /∈⟨M⟩
forbids xeye | u and gcd(u, v) = 1 forbids sharing an oriented edge between u and v′, so A(s) = ∅
and |B(s)| = 2, yielding (ω0, ω1)(mA(s)) = (0, 0) < (2, 0) = (ω0, ω1)(mB(s)). Otherwise C(s) is a
simple cycle Ci,j or −Ci,j of G; since C(s) is simple, mA(s) is squarefree and divides u /∈⟨M⟩, so
mA(s) /∈M, forcing (ω0, ω1)(mA(s)) < (ω0, ω1)(mB(s)) strictly. Summing over s = 1, . . . , t yields
(ω0, ω1)(u) < (ω0, ω1)(v′) = (ω0, ω1)(v), contradiction.
Thus in≺ω(IPG) = ⟨M⟩is squarefree, so by Sturmfels [6, Theorem 8.3 and Corollary 8.9] it is the
Stanley–Reisner ideal of a regular unimodular triangulation ∆G of PG (coned from the origin z, as z
divides no generator in M). The boundary faces of ∆G correspond bijectively to signed edge subsets
S = S+ ⊔S−(S+ ∩S−= ∅) avoiding all cycle monomials in M. Writing pi = |S+ ∩E(P (i))| and
qi = |S−∩E(P (i))| (pi + qi ≤ai), a tuple ((pi, qi))m
i=1 defines valid simplices (with Qm
i=1
ai
pi
ai−pi
qi

edge choices) if and only if for all i̸ = j,
(2pi −ai) + (2qj −aj) ≤−1[i < j]
(2)
(note that when ai + aj is odd, the left-hand side is odd, so ≤0 and ≤−1 coincide). Partition all
valid tuples by M := max1≤i≤m(2pi −ai) and the smallest index i0 ∈{1, . . . , m} attaining M. We
3


claim that (2) holds if and only if, for all j̸ = i0,
(
2pj −aj ≤M −1 and 2qj −aj ≤−M
(j < i0),
2pj −aj ≤M and 2qj −aj ≤−M −1
(j > i0).
(3)
Indeed, (3) is necessary by the definition of (M, i0) and (2) with i = i0. Conversely, assume (3)
holds together with p0 + q0 ≤ai0 on path i0:
• If i̸ = i0 and j > i0: (2pi −ai) + (2qj −aj) ≤M + (−M −1) = −1 ≤−1[i < j].
• If i̸ = i0, j < i0, and i < j: then i < i0, so (2pi −ai) + (2qj −aj) ≤(M −1) + (−M) = −1 =
−1[i < j].
• If i̸ = i0, j < i0, and i > j: (2pi −ai) + (2qj −aj) ≤M + (−M) = 0 = −1[i < j].
• If j = i0 and i̸ = i0: since p0 + q0 ≤ai0, we have 2q0 −ai0 ≤ai0 −2p0 = −M. Thus for i < i0
the sum is ≤(M −1) −M = −1, and for i > i0 the sum is ≤M −M = 0.
Because (3) imposes no constraint on q0 beyond 0 ≤q0 ≤ai0 −p0, summing over q0 on path i0
gives Pai0−p0
q0=0
ai0
p0
ai0−p0
q0

up0+q0 =
ai0
p0

up0(1 + u)ai0−p0. Moreover, for every integer pair (aj, M),
the floor identity ⌊(aj + M −1)/2⌋+ ⌊(aj −M)/2⌋= aj −1 holds identically (for both parities of
aj + M), and likewise ⌊(aj + M)/2⌋+ ⌊(aj −M −1)/2⌋= aj −1.
Because ∆G is a unimodular triangulation of the boundary ∂PG coned from the interior lattice
point 0, its f-polynomial F∆G(u) := Pd
k=0 fk−1(∆G)uk satisfies h∗(PG; t) = (1 −t)dF∆G
t
1−t

.
Multiplying by (1 −t)m−1 yields (1 −t)
∑aiF∆G
t
1−t

; distributing (1 −t)aj to each path j turns
path i0’s factor into
ai0
p0

tp0 and each path j̸ = i0’s factor into Haj(Pj; t), giving (1).
Lemma 2.2 (Three-Line Multinomial-Complement Identity). For every integer a ≥1 and every
0 ≤P ≤a −1,
Ha(P; t) =
P
X
k=0
a
k
tk −ta−k
.
(4)
Furthermore, Ha(a−1−P; t) = Ha(P; t) for all P ∈Z, and Ha(P; t)−Ha(P −1; t) =
a
P

(tP −ta−P )
for all P ∈Z (with standard convention
a
P

= 0 outside 0 ≤P ≤a).
Proof. Expanding (1 + t)a =
t + t + (1 −t)
a = P
p+q≤a
a
p
a−p
q

tp+q(1 −t)a−p−q, a pair (p, q)
with p + q ≤a violates the condition “p ≤P and q ≤a −1 −P” if and only if either p ≥P + 1
or q ≥a −P. These two violation events are disjoint because (P + 1) + (a −P) = a + 1 > a.
Subtracting both disjoint tails and using Pa−p
q=0
a−p
q

tq(1 −t)a−p−q = (t + 1 −t)a−p = 1,
Ha(P; t) = (1 + t)a −
a
X
p=P+1
a
p

tp · 1 −
a
X
q=a−P
a
q

tq · 1
=
P
X
k=0
a
k

tk −
P
X
k=0

a
a −k

ta−k =
P
X
k=0
a
k
tk −ta−k
.
Symmetry Ha(a −1 −P; t) = Ha(P; t) follows from substituting k 7→a −k in Pa−1−P
k=P+1
a
k

(tk −
ta−k) = 0, and the finite-difference identity holds at all P ∈Z by direct inspection at P = 0
(Ha(0; t) = 1 −ta) and P = a (Ha(a −1; t) = 1 −ta, Ha(a; t) = 0).
4


Theorem 2.3 (Even-Path (1 + t)m−1-Divisibility and Exact γ-Degree Bound). For every b ≥1
and 0 ≤P ≤2b −1, H2b(P; t) is divisible by 1 −t2, and
Qb(P; t) := H2b(P; t)
1 −t2
∈Z[t]
is a palindromic polynomial of degree 2b−2 satisfying Qb(2b−1−P; t) = Qb(P; t) (with Qb(P; t) = 0
for P < 0 or P ≥2b). Consequently, for every even tuple (2b1, . . . , 2bm) ∈(2Z≥1)m, (1 + t)m−1
divides h∗(PG(2b1,...,2bm); t) in Z[t], with
h∗PG(2b1,...,2bm); t

(1 + t)m−1
=
m
X
i0=1
bi0
X
r=−bi0
 2bi0
bi0 + r

tbi0+r Y
j<i0
Qbj(bj + r −1; t)
Y
j>i0
Qbj(bj + r; t),
(5)
and the γ-polynomial satisfies deg γ
PG(2b1,...,2bm); x

≤D := Pm
i=1 bi −m + 1.
Proof. For every k ∈{0, . . . , 2b}, tk −t2b−k vanishes at t = ±1 since 2b −2k is even, so (1 −t2) |
H2b(P; t). Because t2bH2b(P; t−1) = −H2b(P; t) and t2(1 −t−2) = −(1 −t2), the quotient Qb(P; t)
is palindromic of degree 2b −2. In (1) with aj = 2bj and M = 2r (p0 = bi0 + r), each of the m −1
factors H2bj equals (1−t)(1+t)Qbj. Dividing both sides by (1−t)m−1 cancels (1−t)m−1 and leaves
an explicit (1 + t)m−1 factor on every summand, yielding (5). Since d = P 2bi −m + 1, divisibility
by (1 + t)m−1 forces γk = 0 for all k > (d −(m −1))/2 = P bi −m + 1 = D.
3
Universal Single-Odd Parity Invariance
Theorem 3.1 (Universal Single-Odd Parity Invariance). For all m ≥2, (b1, . . . , bm) ∈Zm
≥1, and
k ∈{1, . . . , m},
h∗PG(2b1,...,2bm); t

= (1 + t) h∗PG(2b1,...,2bk−1,...,2bm); t

.
Equivalently, shortening any single even path by one edge leaves the entire γ-polynomial identically
unchanged:
γ
PG(2b1,...,2bm); x

= γ
PG(2b1,...,2bk−1,...,2bm); x

.
Proof. By symmetry of G(a1, . . . , am) under permuting paths, we may assume k = 1.
Write
Gev = G(2b1, 2b2, . . . , 2bm) and Go1 = G(2b1 −1, 2b2, . . . , 2bm). For each r ∈Z, define
F(r) :=
m
Y
j=2
H2bj(bj + r; t),
B(r) :=
m
X
i0=2
 2bi0
bi0 + r

tbi0+r
Y
2≤j<i0
H2bj(bj + r −1; t)
Y
j>i0
H2bj(bj + r; t).
We compare (1 −t)m−1
(1 + t)h∗(PGo1; t) −h∗(PGev; t)

via (1), splitting into i0 = 1 and i0 ≥2.
Contribution from i0 = 1. On Go1, p0 = b1 + r yields M = 2p0 −(2b1 −1) = 2r + 1, so for every
j ≥2, ⌊(2bj + 2r + 1)/2⌋= bj + r—identical to Gev at M = 2r! Using
 2b1
b1+r

=
2b1−1
b1+r

+
 2b1−1
b1+r−1

5


(valid for all r ∈Z) and shifting r 7→r −1 in the first term, the i0 = 1 difference is
∆1 =
X
r∈Z
h
(1 + t)
2b1 −1
b1 + r

−
 2b1
b1 + r
i
tb1+rF(r)
=
X
r∈Z
2b1 −1
b1 + r

tb1+r+1F(r) −
X
r∈Z
 2b1 −1
b1 + r −1

tb1+rF(r)
=
X
r∈Z
 2b1 −1
b1 + r −1

tb1+rF(r −1) −F(r)

.
(6)
Contribution from i0 ≥2. Here M = 2r is even, so path 1 enters as H2b1(b1 + r −1; t) in
Gev and as H2b1−1
⌊(2b1 −1 + 2r −1)/2⌋; t

= H2b1−1(b1 + r −1; t) in Go1. For every integer
P = b1 + r −1 ∈Z, Pascal’s identity applied to Lemma 2.2 gives
(1 + t)H2b1−1(P; t) −H2b1(P; t) =
2b1 −1
P
tP+1 −t2b1−1−P 
=
 2b1 −1
b1 + r −1
tb1+r −tb1−r
(verified also at the boundaries P < 0, P = 2b1 −1 where 0 −(1 −t2b1) = t2b1 −1, and P ≥2b1).
Thus the i0 ≥2 difference is
∆2 =
X
r∈Z
 2b1 −1
b1 + r −1
tb1+r −tb1−r
B(r).
(7)
Term-by-term polynomial cancellation. For every r with
 2b1−1
b1+r−1
̸
= 0, we have 1 −b1 ≤r ≤b1,
so both b1 + r ≥1 and b1 −r ≥0.
Applying the telescoping product difference identity to
F(r) −F(r −1) and Lemma 2.2 (H2bi0(bi0 + r; t) −H2bi0(bi0 + r −1; t) =
 2bi0
bi0+r

(tbi0+r −tbi0−r)),
together with the pure exponent identity (b1 + r) + (bi0 −r) = (b1 −r) + (bi0 + r), yields
tb1+rF(r −1) −F(r)

=
tb1−r −tb1+r
B(r)
in Z[t].
Substituting into (6) shows ∆1 + ∆2 = 0 term-by-term for every r ∈Z. Dividing by (1 −t)m−1
completes the proof.
4
Telescoped Leading γ-Coeﬀicient and Quadratic-Shell Sign Os-
cillation
By Theorem 2.3, for any even tuple (2b1, . . . , 2bm) with D = Pm
i=1 bi −m + 1,
h∗PG(2b1,...,2bm); t

(1 + t)m−1
=
D
X
k=0
γk tk(1 + t)2(D−k).
Evaluating at t = −1 annihilates every term with k < D, isolating the exact leading γ-coeﬀicient:
γD
PG(2b1,...,2bm)

= (−1)D h∗PG(2b1,...,2bm); t

(1 + t)m−1


t=−1
.
(8)
Lemma 4.1 (Exact t = −1 Evaluation and Binomial Cancellation). For every integer b ≥1 and
every 0 ≤P ≤2b −1, let Λb(P) := Qb(P; −1) (with Λb(P) = 0 for P < 0 or P ≥2b). Then:
6


(a) Λb(P) = PP
k=0(−1)k(b −k)
2b
k

= (−1)P b
h2b−2
P

−
2b−2
P−1
i
and Λb(2b −1 −P) = Λb(P).
(b) For all 0 ≤P ≤2b, Λb(P) −Λb(P −1) = (−1)P (b −P)
2b
P

.
(c) For 0 ≤k ≤b −1, writing Lb(k) := |Λb(b −1 −k)|, we have Λb(b −1 −k) = (−1)b−1−kLb(k)
and
Lb(k) = b
 2b −2
b −1 −k

−
 2b −2
b −2 −k

= b(2k + 1)
2b −1
 2b −1
b −1 −k

> 0.
Proof. (a) Since
tk−t2b−k
1−t2


t=−1 =
tk(1−t2(b−k))
1−t2


t=−1 = (−1)k(b −k), Lemma 2.2 gives the first
sum.
Combining the standard alternating-sum identities PP
k=0(−1)k2b
k

= (−1)P 2b−1
P

and
PP
k=0(−1)kk
2b
k

= 2b(−1)P 2b−2
P−1

(for P ≥1, and trivially at P = 0) with
2b−1
P

=
2b−2
P

+
2b−2
P−1

gives
Λb(P) = (−1)P b
h2b −1
P

−2
2b −2
P −1
i
= (−1)P b
h2b −2
P

−
2b −2
P −1
i
.
Symmetry follows from Qb(2b −1 −P; t) = Qb(P; t).
(b) Immediate from Λb(P) = PP
k=0(−1)k(b −k)
2b
k

for 0 ≤P ≤2b −1, and at P = 2b from
Λb(2b −1) = Λb(0) = b = −(−1)2b(b −2b)
2b
2b

(also formally verified directly from the binomial
expression in Lean 4 as lambda_telescoping_diff).
(c) For 0 ≤k ≤b −1, P = b −1 −k ≤b −1, so
2b−2
P

>
2b−2
P−1

by strict unimodality of the
(2b −2)-nd binomial row, and
2b−2
P

−
2b−2
P−1

= 2b−1−2P
2b−1
2b−1
P

= 2k+1
2b−1
 2b−1
b−1−k

.
Theorem 4.2 (Telescoped Leading γ-Coeﬀicient Formula for G((2b)m)). For every b ≥1 and
m ≥2, setting D = mb −m + 1,
γmb−m+1
PG((2b)m)

= m
2b
b

Lb(0)m−1 −2Lb(0)m + 2
b−1
X
k=1
(−1)km
k(k + 1) Lb(k)m.
(9)
Proof. Evaluating (5) at t = −1 for b1 = · · · = bm = b and multiplying by (−1)D via (8):
γD = (−1)D
b
X
r=−b
(−1)b+r
 2b
b + r

m
X
i0=1
Λb(b + r −1)i0−1Λb(b + r)m−i0.
For r = 0, Λb(b −1) = Λb(b), so the inner sum equals mΛb(b −1)m−1. For each k ∈{1, . . . , b}, the
r = −k and r = +k summands are equal by Λb(2b −1 −P) = Λb(P); using the geometric sum
Pm
i0=1 ui0−1vm−i0 = (vm −um)/(v −u) and Lemma 4.1(b) at P = b−k (Λb(b−k)−Λb(b−k −1) =
(−1)b−kk
 2b
b−k

), the binomial coeﬀicient
 2b
b−k

cancels identically:
(−1)b−k
 2b
b −k
 Λb(b −k)m −Λb(b −k −1)m
Λb(b −k) −Λb(b −k −1)
= Λb(b −k)m −Λb(b −k −1)m
k
.
Summing 2 Pb
k=1
Λb(b−k)m−Λb(b−k−1)m
k
(with Λb(−1) = 0) and applying summation by parts yields
2Λb(b −1)m −2
b−1
X
k=1
1
k −
1
k + 1

Λb(b −1 −k)m = 2Λb(b −1)m −2
b−1
X
k=1
Λb(b −1 −k)m
k(k + 1)
.
Substituting Λb(b −1 −k) = (−1)b−1−kLb(k) and simplifying the signs with D = (b −1)m + 1
produces (9).
7


Corollary 4.3 (Universal Even-m Leading Positivity). For every b ≥1 and every even m ≥2,
γmb−m+1
PG((2b)m)

> 0.
Proof. When m is even, (−1)km = +1 for all k ≥1. Moreover, Lb(0) =
2b−2
b−1

=
b
2(2b−1)
2b
b

≤1
2
2b
b

,
so m
2b
b

Lb(0)m−1 −2Lb(0)m ≥(2m −2)Lb(0)m > 0 for all m ≥2.
Theorem 4.4 (Quadratic-Shell Sign-Reversal Oscillation). For every integer b ≥1 and every
0 ≤k ≤b −2,
Lb(k + 1)
Lb(k)
= (b −1 −k)(2k + 3)
(b + 1 + k)(2k + 1),
(b−1−k)(2k+3)−(b+1+k)(2k+1) = 2
b−2(k+1)2
. (10)
Consequently, Lb(k) is unimodal on {0, . . . , b −1} and for every integer r ≥1 and every b in the
r-th quadratic shell 2(r −1)2 < b ≤2r2:
(a) Lb(k) attains its unique maximum at k = r −1 if 2(r −1)2 < b < 2r2, and its joint maximum
at k ∈{r −1, r} if b = 2r2.
(b) As odd m →∞, the asymptotic sign of the leading γ-coeﬀicient oscillates with shell parity:
lim
m→∞
m odd
sgn

γmb−m+1
PG((2b)m)

= (−1)r−1.
Proof. Equation (10) follows directly from Lemma 4.1(c) and elementary expansion. Hence Lb(k +
1) > Lb(k) iff b > 2(k + 1)2, Lb(k + 1) = Lb(k) iff b = 2(k + 1)2, and Lb(k + 1) < Lb(k) iff
b < 2(k + 1)2, giving (a).
For (b) with odd m: if r = 1 (b ∈{1, 2}), Lb(0) ≥Lb(k) for all k and the m
2b
b

Lb(0)m−1
linear growth term dominates, giving sign +1 = (−1)0.
If r ≥2 and 2(r −1)2 < b < 2r2,
the single k = r −1 term in (9) has strictly largest base Lb(r −1) and coeﬀicient 2(−1)r−1
(r−1)r , so
γmb−m+1 ∼
2(−1)r−1
(r−1)r Lb(r −1)m has sign (−1)r−1 for all suﬀiciently large odd m.
At the shell
boundary b = 2r2 (r ≥2), the two maximal bases Lb(r −1) = Lb(r) combine with net coeﬀicient
(−1)r−1 · 2

1
(r −1)r −
1
r(r + 1)

=
4(−1)r−1
(r −1)r(r + 1),
whose sign is again (−1)r−1 since (r −1)r < r(r + 1).
Theorem 4.5 (Explicit All-m Thresholds in Shells r = 2 and r = 3).
(a) Exact b = 3 (a = 6) classification. For every m ≥2,
γ2m+1
PG(6m)

= 10m −6
3
6m + (−1)m9m + 1
3 3m,
which is strictly negative if and only if m is odd and m ≥9 (first failing at G(69), dimension
46, γ19 = −105,238,440).
(b) Uniform b ∈{4, 5, 6, 7, 8} failure.
For every b ∈{4, 5, 6, 7, 8} and every odd m ≥5,
γmb−m+1
PG((2b)m)

< 0, so both PG((2b)m) and PG(2b−1,(2b)m−1) fail γ-positivity.
(c) Exact all-m shell r = 3 reversals (b ∈{9, 10, 11, 12}). For b = 9, 10, 11, 12, the exact set
of all odd integers m ≥3 with γmb−m+1
PG((2b)m)

< 0 is finite: {5, 7, . . . , 17} (b = 9), {5, 7, 9}
(b = 10), {5, 7} (b = 11), and {5} (b = 12); for every larger odd m (all odd m ≥19, 11, 9, 7
respectively), γmb−m+1 > 0.
8


Proof. (a) At b = 3, L3(0) = 6, L3(1) = 9, L3(2) = 3, and
6
3

= 20; substituting into (9) yields
10m−6
3
6m + (−1)m9m + 1
33m. For even m it is positive; for odd m ∈{3, 5, 7}, direct evaluation
gives 1,008, 55,080, 1,189,728 > 0. For odd m ≥9, γ2m+1 = 3m−1(10m −6)2m + 1 −3 · 3m
,
which is strictly negative because (10m −6)2m + 1 < 3 · 3m for all m ≥9 by induction from
m = 9 (84 · 29 + 1 = 43,009 < 59,049 = 3 · 39, and at the inductive step 2(10m + 4) ≤3(10m −6)
so (10(m + 1) −6)2m+1 + 1 < 3
(10m −6)2m + 1

< 3 · 3m+1, formally proved in Lean 4 as
b3_negative_threshold).
(b) For b ∈{4, 5, 6, 7, 8} and odd m, Theorem 4.4(a) gives Lb(1) ≥Lb(2) > Lb(3) > · · · >
Lb(b −1) > 0. Thus the alternating tail 2 Pb−1
k=3
(−1)k
k(k+1)Lb(k)m starts with a negative term and has
strictly decreasing magnitudes, hence is ≤0. Since Lb(2) ≤Lb(1), we have −Lb(1)m + 1
3Lb(2)m ≤
−2
3Lb(1)m, so (9) implies
γmb−m+1 < m
2b
b

Lb(0)m−1 −2
3Lb(1)m.
Using
2b
b

= 2(2b−1)
b
Lb(0) < 4Lb(0) and Lb(1)
Lb(0) = 3(b−1)
b+1
≥9
5 (for b ≥4), we obtain γmb−m+1 <
2
3Lb(1)m6m(5/9)m −1

< 0 for all odd m ≥7 (since 6m · 5m < 9m for all m ≥7, formally proved
in Lean 4 as shell_r2_analytic_bound). At m = 5, direct exact evaluation gives negative values
for all five b ∈{4, 5, 6, 7, 8} (Table 2).
(c) For b ∈{9, 10, 11, 12} (shell r = 3, b < 18) and any odd m ≥3, Theorem 4.4(a) gives
Lb(2) > max{Lb(0), Lb(1), Lb(3)} and Lb(3) > Lb(4) > · · · > Lb(b −1) > 0. Thus the alternating
tail 2 Pb−1
k=3
(−1)k
k(k+1)Lb(k)m has strictly decreasing magnitudes starting at −1
6Lb(3)m, hence is ≥
−1
6Lb(3)m. Dropping m
2b
b

Lb(0)m−1 > 0 from (9) gives
γmb−m+1 > 1
6Lb(2)m

2 −6
Lb(1)
Lb(2)
m
−12
Lb(0)
Lb(2)
m
−
Lb(3)
Lb(2)
m
.
Since each ratio inside the bracket is strictly less than 1, the bracket is strictly increasing in m.
Exact integer evaluation confirms 2Lb(2)m∗> 6Lb(1)m∗+ 12Lb(0)m∗+ Lb(3)m∗at m∗= 19, 11, 9, 9
for b = 9, 10, 11, 12 respectively (proving γmb−m+1 > 0 for all odd m ≥m∗), and direct evaluation
of (9) for all odd 3 ≤m < m∗(including b = 12, m = 7, where γ78 > 0) yields the exact finite
negative sets in Table 2.
5
Exact Closed Form and Universal γ-Positivity for G(4m)
Theorem 5.1 (Sharp a = 4 Universal γ-Positivity). For every integer m ≥2,
γ
PG(4m); x

= γ
PG(3,4m−1); x

= (1 −2x)(1 + 2x)m + 6m x2(1 + 2x)m−1 −2x2(1 −2x)m−1. (11)
Every coeﬀicient γk
PG(4m)

(0 ≤k ≤m+1) is strictly positive for all m ≥2, with leading coeﬀicient
γm+1 =
3m −2 + (−1)m
2m. In particular, a = 4 vs. a = 6 is the exact sharp path-length phase
boundary for universal γ-positivity of equal even-length parallel-path symmetric edge polytopes.
Proof. The first equality in (11) is Theorem 3.1. For b = 2 (a = 4), we have Q2(0; t) = Q2(3; t) =
1 + t2 = (1 + t)2(1 −2x) and Q2(1; t) = Q2(2; t) = 1 + 4t + t2 = (1 + t)2(1 + 2x) where x =
t
(1+t)2 . Dividing (5) by (1 + t)2m+2 groups the r ∈{−2, −1, 0, 1, 2} terms into three palindromic
contributions:
• r = 0: m
4
2

t2
(1+t)4 (1 + 2x)m−1 = 6mx2(1 + 2x)m−1.
9


b (a = 2b)
Odd m
r=1
b ≤2
Shell r=2
3 ≤b ≤8
Shell r=3
9 ≤b ≤18
1
2
3
4
6
8
9
10
12
3
5
9
13
17
21
Shell r=3
reversal
to +!
s
t
a1 = 5 (odd, 4 internal)
a2 = 8
a3 = 8
a4 = 8
a5 = 8
Record counterexample G(5, 8, 8, 8, 8):
|V | = 34, |E| = 37, dim = 33, γ15 = −236,544
(identical γ to G(6, 8, 8, 8, 8) and G(6, 7, 8, 8, 8))
Figure 1: Left: Exact sign diagram of the leading γ-coeﬀicient γmb−m+1(PG((2b)m)) for odd m ∈
{3, 5, . . . , 21} and 1 ≤b ≤12 (green circles = +, red squares = −), illustrating the sharp b = 2 →3
boundary, uniform shell r = 2 negativity, and shell r = 3 sign reversal back to positive. Right:
Structure of the new record dimension-33 counterexample G(5, 8, 8, 8, 8).
• r = ±1:
4t+4t3
(1+t)4
Pm
i0=1(1 + 2x)i0−1(1 −2x)m−i0 = 4x(1 −2x) · (1+2x)m−(1−2x)m
4x
= (1 −2x)
(1 +
2x)m −(1 −2x)m
.
• r = ±2: only i0 = 1 (r = −2) and i0 = m (r = +2) survive, contributing
1+t4
(1+t)4 (1 −2x)m−1 =
(1 −2x)2 −2x2
(1 −2x)m−1.
Summing the three contributions cancels (1 −2x)2(1 −2x)m−1 and yields (11).
To prove strict positivity of every coeﬀicient for m ≥2: γ0 = 1 > 0, γ1 = 2(m −1) > 0, and
γm+1 = (3m −2 + (−1)m)2m ≥(3m −3)2m > 0. For 2 ≤k ≤m, extracting [xk] from (11) gives
γk = 2k−2

4
m
k

−4
 m
k −1

+
6m −2(−1)km −1
k −2

.
At k = 2, the bracket equals 4
m
2

−4m + (6m −2) = 2m2 −2 > 0. For 3 ≤k ≤m,
 m
k−1

=
m
k−1
m−1
k−2

≤m
2
m−1
k−2

, so
6m −2(−1)km −1
k −2

−4
 m
k −1

≥(6m −2 −2m)
m −1
k −2

= (4m −2)
m −1
k −2

> 0
(formally verified in Lean 4 as g4m_gamma_pos_interior and g4m_gamma_pos_boundary). Com-
bined with Theorem 4.5(a) at a = 6 (G(69) fails), a = 4 vs. a = 6 is exact.
6
Record Dimension-33 Counterexamples and Verification
Theorem 6.1 (Dimension-33 Non-γ-Positive Symmetric Edge Polytopes).
(a) The symmetric edge polytope of G(6, 8, 8, 8, 8) (dimension 34, |V | = 35, |E| = 38) has deg γ =
15 and fails γ-positivity with γ15 = −236,544.
10


Table 1:
Selected non-γ-positive parallel-path symmetric edge polytopes, including the new
dimension-33 records, Ferroni’s dimension-36 benchmark, and shell r = 2 / r = 3 transitions.
Graph G(a1, . . . , am)
|V |
|E|
dim(PG)
Negative γk
Mechanism / Status
G(5, 8, 8, 8, 8)
34
37
33
γ15 = −236,544
New record (Thm. 3.1 + 6.1)
G(6, 7, 8, 8, 8)
34
37
33
γ15 = −236,544
New record (Thm. 3.1 + 6.1)
G(6, 8, 8, 8, 8)
35
38
34
γ15 = −236,544
Unique even 5-path at d ≤34
G(5, 8, 8, 8, 10)
36
39
35
γ16 = −6,130,560
Single-odd from (6, 8, 8, 8, 10)
G(7, 8, 8, 8, 8)
36
39
35
γ16 = −9,799,680
Single-odd from G(85)
G(8, 8, 8, 8, 8)
37
40
36
γ16 = −9,799,680
Ferroni [2] benchmark
G(69)
47
54
46
γ19 = −105,238,440
Sharp a = 6 threshold (Thm. 4.5)
Table 2: Shell r = 2 values at m = 5 and shell r = 3 sign-reversal transitions of γmb−m+1(PG((2b)m)).
b r
Exact γ4b+1(PG((2b)5))
Exact set of all negative odd m
Asymptotic odd-m sign
2 1
+384
none
+ (all m ≥2, Thm. 5.1)
3 2
+55,080
all odd m ≥9
−(Thm. 4.5(a))
4 2
−9,799,680
all odd m ≥5
−(Thm. 4.5(b))
5 2
−23,566,620,000
all odd m ≥5
−(Thm. 4.5(b))
6 2
−23,234,755,340,160
all odd m ≥5
−(Thm. 4.5(b))
7 2
−19,108,676,057,412,480
all odd m ≥5
−(Thm. 4.5(b))
8 2
−14,547,229,465,725,665,280
all odd m ≥5
−(boundary tie b = 2 · 22)
9 3
−10,612,963,788,222,437,413,200
{5, 7, 9, 11, 13, 15, 17}
+ (reverses at m = 19)
10 3
−7,536,092,724,217,242,831,360,000
{5, 7, 9}
+ (reverses at m = 11)
11 3
−5,251,622,254,930,912,120,188,374,160
{5, 7}
+ (reverses at m = 9)
12 3
−3,609,187,432,948,373,246,609,838,151,680
{5}
+ (reverses at m = 7)
(b) By Theorem 3.1, the two non-isomorphic non-bipartite graphs G(5, 8, 8, 8, 8) and G(6, 7, 8, 8, 8)
both yield 33-dimensional symmetric edge polytopes (|V | = 34, |E| = 37) sharing the identical
γ-vector
γ =
1, 8, 48, 256, 1,280, 6,144, 28,672, 117,344, 379,536, 1,019,456,
2,433,408, 5,081,472, 10,692,480, 19,652,864, 23,686,656, −236,544, 0

,
reducing the minimum known counterexample dimension from 36 [2] to 33.
(c) Among all 324 nondecreasing even 5-tuples (2b1, . . . , 2b5) with dim(PG) ≤34 (equivalently
P5
i=1 bi ≤19, with path lengths up to 2b5 ≤30), G(6, 8, 8, 8, 8) is the unique non-γ-positive
instance; hence G(5, 8, 8, 8, 8) and G(6, 7, 8, 8, 8) achieve the exact minimum dimension 33
among all all-even and single-odd 5-path graphs.
Remark 6.2 (Non-Monotonicity in m and Additional Low-Dimensional Counterexamples). Our
factorization also produces G(7, 8, 8, 8, 8) (dimension 35, γ16 = −9,799,680, matching Ferroni’s
G(85) by Theorem 3.1) and G(5, 8, 8, 8, 10) (dimension 35, γ16 = −6,130,560).
Strikingly, γ-
positivity is non-monotone in m: while G(85) and G(87) fail at their leading coeﬀicients, G(86)
(dimension 43) is γ-positive (γ19 = 3,414,116,352, consistent with Corollary 4.3).
6.1
Formal Lean 4.36.0 and Zero-Float Python Verification
All algebraic, inductive, and computational claims were independently verified:
1. Standalone Lean 4.36.0 (lean/OV85SymmetricEdgePolytopes.lean): Thirteen theorems
compiled with -DwarningAsError=true -j 1, zero external imports, and zero sorry (axiom
11


audit in data/lean_axioms_audit.txt confirming only core axioms propext, Quot.sound,
Classical.choice, and zero axioms for the kernel witness theorem):
• Factorization bounds (Lemma 2.1): floor_sum_universal, max_bound_collapse.
• Telescoping identity (Lemma 4.1): binom_absorption, lambda_telescoping_diff.
• Quadratic shells (Thm. 4.4): quadratic_shell_monotonicity, quadratic_shell_tie_dominance.
• All-m thresholds (Thm. 4.5): b3_negative_threshold, shell_r2_analytic_bound.
• Sharp a = 4 positivity (Thm. 5.1): g4m_gamma_pos_interior, g4m_gamma_pos_boundary.
• Single-odd invariance (Thm. 3.1): single_odd_exponent_match, single_odd_pascal_step.
• Exact kernel witnesses (Thm. 6.1): verified_negative_gamma_witnesses (−9,799,680, −236,544,
−105,238,440).
The Gröbner triangulation argument in Lemma 2.1 and polynomial derivations in Lemma 2.2
and Theorem 3.1 are proved analytically in Sections 2–3 and cross-checked computationally
below.
2. Zero-float pure-stdlib Python (src/verify_ov85.py, tests/test_ov85.py): Audited by
an AST check confirming zero floating-point literals, zero float() calls, and zero true-division /
operators (AST=(0,0,0)). The suite passes all 4/4 pytest -W error checks with deterministic
digest 42fdee7352a3f9e9, verifying: (i) direct double-sum agreement with Ha(P; t) for 1 ≤a ≤8
and independent first-principles total-unimodularity ℓ1-flow BFS Ehrhart cross-checks on seven
small graphs; (ii) exact single-odd invariance across 17 pairs; (iii) all shell r = 1, 2, 3 max-
imizers (1 ≤b ≤25) and exact all-m monotone reversal certificates (m∗= 19, 11, 9, 9 for
b = 9, 10, 11, 12); (iv) exact closed-form γ(PG(4m); x) agreement for m ≤10; (v) exact 19-entry
reproduction of Ferroni’s G(85), G(86) positivity, the record dimension-33 graphs G(5, 8, 8, 8, 8)
and G(6, 7, 8, 8, 8), and the complete 324-tuple even 5-path census at d ≤34; and (vi) exact
γ-positivity of all 800 simple m = 3 generalized theta graphs with 1 ≤a1 ≤a2 ≤a3 ≤16.
7
Open Directions
Two crisp open problems emerge from our structural analysis. First, our exact computation over
all 800 simple m = 3 generalized theta graphs G(a1, a2, a3) with 1 ≤a1 ≤a2 ≤a3 ≤16 (at
most one ai = 1, verified in src/verify_ov85.py) shows complete γ-positivity; proving universal
γ-positivity for m = 3 via the three-factor specialization of (5) remains an attractive challenge.
Second, while G(5, 8, 8, 8, 8) and G(6, 7, 8, 8, 8) achieve dimension 33 among parallel-path graphs,
determining the absolute minimum dimension of a non-γ-positive symmetric edge polytope over all
simple graphs remains open.
References
[1] A. D’Alì, E. Delucchi, and M. Michałek, Many faces of symmetric edge polytopes, Electron. J.
Combin. 29 (2022), no. 3, Paper No. P3.24, arXiv:1910.05193.
[2] L. Ferroni, Symmetric edge polytopes are not gamma-positive, arXiv:2607.02424 [math.CO]
(2026).
[3] A. Higashitani, K. Jochemko, and M. Michałek, Arithmetic aspects of symmetric edge polytopes,
Mathematika 65 (2019), no. 3, 763–784.
12


[4] T. Matsui, A. Higashitani, Y. Nagazawa, H. Ohsugi, and T. Hibi, Roots of Ehrhart polynomials
arising from graphs, J. Algebraic Combin. 34 (2011), no. 4, 721–736.
[5] H. Ohsugi and A. Tsuchiya, Symmetric edge polytopes and matching generating polynomials,
Combinatorial Theory 1 (2021), Paper No. 9, arXiv:2008.08621.
[6] B. Sturmfels, Gröbner Bases and Convex Polytopes, University Lecture Series, vol. 8, American
Mathematical Society, Providence, RI, 1996.
[7] L. Tóthmérész, h∗-vectors of graph polytopes using activities of dissecting spanning trees,
arXiv:2203.17127 [math.CO] (2022).
13
