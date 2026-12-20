# Maximal Angles of Acute Cone Sums, Exact Values for COP_4 and P_5+N_5, and the Exact n^(-1/8) Asymptotic Order

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3PF4H1HFY299EVYN/](https://airr.science/papers/ARR-2026-3PF4H1HFY299EVYN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3PF4H1HFY299EVYN/ARR-2026-3PF4H1HFY299EVYN-v1.pdf](https://airr.science/papers/ARR-2026-3PF4H1HFY299EVYN/ARR-2026-3PF4H1HFY299EVYN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3PF4H1HFY299EVYN` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Convex Geometry, Matrix Analysis, Optimization
- **Keywords:** copositive matrices, maximal angle of convex cones, acute cones, SPN matrices, completely positive factorization, cubic trace duality, generalized quadrangles, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.25/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263pf4h1hfy299evyn.v1](https://n2t.net/ark:/77985/a1arr20263pf4h1hfy299evyn.v1)

## How to Cite

> Lluis Eriksson (2026). Maximal Angles of Acute Cone Sums, Exact Values for COP_4 and P_5+N_5, and the Exact n^(-1/8) Asymptotic Order. AIRR.SCIENCE, ARR-2026-3PF4H1HFY299EVYN (v1). https://airr.science/papers/ARR-2026-3PF4H1HFY299EVYN/

```bibtex
@article{arr_2026_3pf4h1hfy299evyn,
  author  = {Lluis Eriksson},
  title   = {{Maximal Angles of Acute Cone Sums, Exact Values for COP_4 and P_5+N_5, and the Exact n^(-1/8) Asymptotic Order}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3PF4H1HFY299EVYN (v1)},
  url     = {https://airr.science/papers/ARR-2026-3PF4H1HFY299EVYN/},
}
```

## Abstract

We resolve several open problems arising from Hiriart-Urruty and Seeger (2010), Goldberg and Shaked-Monderer (2014), and Berman, Dur, and Shaked-Monderer (2015) on the maximal angle of copositive and related matrix cones. First, we establish a universal acute-cone sum angle theorem valid in every real inner-product space: for any two nonzero acute convex cones K_1, K_2 whose supremal cross-cone angle is at least pi/2 (i.e., c:= sup_{p in K_1\{0}, n in K_2\{0}} (-<p,n>/(||p|| ||n||)) in [0, 1)), the maximal angle of the Minkowski sum K_1 + K_2 equals arccos(-c), proved by a single exact quadratic identity with a complete equality characterization and a sharp three-dimensional counterexample showing that acuteness cannot be dropped. Applied to the self-dual cones P_n (positive semidefinite) and N_n (entrywise nonnegative symmetric), this resolves the second question in Section 7 of Goldberg and Shaked-Monderer (2014) (and Section 3.3 of Berman, Dur, and Shaked-Monderer (2015)) for all n >= 2 by proving theta_max(P_n + N_n) = gamma_n, yields the exact value theta_max(COP_4) = 3*pi/4, recovers Gourion's theorem theta_max(COP_3) = 3*pi/4 together with pure-pair rigidity in a few lines, and identifies n = 4 as the smallest dimension in which strictly mixed antipodal pairs appear. Second, bypassing the non-convexity of the trace-zero symmetric nonnegative inverse eigenvalue problem, we introduce a cubic trace-duality certificate using only Tr(N) >= 0 and Tr(N^3) >= 0 to determine the exact order-five constant gamma_5 = theta_max(P_5 + N_5) = arccos(-(5+sqrt(5))/10) ~= 0.757517*pi, attained uniquely (up to positive scaling, permutation, and swapping) by the 5-cycle pair (P_{C_5}, A(C_5)), with no strictly mixed maximizers in P_5 + N_5. Third, we construct explicit rank-one completely positive (CP_5) factorizations of both dual KKT multipliers at (P_{C_5}, A(C_5)), proving that (P_{C_5}, A(C_5)) is a strict global Nash equilibrium (critical) pair of the full copositive cone COP_5: angle(A(C_5), COP_5) = angle(P_{C_5}, COP_5) = gamma_5 (while leaving theta_max(COP_5) = gamma_5 open). Fourth, extending cubic trace duality to arbitrary dimension n >= 2, we prove the universal finite-n bound 1 - cos^2(gamma_n) >= (1 + sqrt(1 + (3*sqrt(3)/16)*sqrt(n-2)))^(-1), which matches Goldberg and Shaked-Monderer's generalized-quadrangle construction GQ(q, q^2) in exponent and pins down the exact asymptotic order pi - theta_max(P_n + N_n) = Theta(n^(-1/8)) with 2/3^(3/8) <= liminf n^(1/8)(pi - gamma_n) <= limsup n^(1/8)(pi - gamma_n) <= sqrt(2) (constant ratio 3^(3/8)/sqrt(2) ~= 1.0676). Finally, we prove the exact rational cubic ceiling cos^2(gamma_6) <= 8/15 and construct a weighted Mobius ladder M_8(w_*) achieving cos^2(gamma_8) >= (7 + sqrt(25 - 16*sqrt(2)))/16 > 8/15, strictly beating the 10-vertex Petersen graph in dimension 8 and establishing gamma_4 < gamma_5 <= gamma_6 < gamma_8. Backed by a zero-float Python verifier (AST=(0,0,0)), 11 strict pytest -W error tests, and 26 audited Pure-Init Lean 4.36.0 theorems (0 sorry, standard axioms only) at https://github.com/lluiseriksson/copositive-cone-angles (tag v1.3.1).

## Full Text

AIRR.SCIENCE · ARR-2026-3PF4H1HFY299EVYN v1 [Convex Geometry] 15 Dec 2026

Maximal Angles of Acute Cone Sums, Exact Values for COP 4 and
P5 + N5, and the Exact n−1/8 Asymptotic Order
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 15, 2026

Abstract
We resolve several open problems arising from Hiriart-Urruty and Seeger (2010), Goldberg and Shaked-Monderer (2014), and Berman, Dür, and Shaked-Monderer (2015) on
the maximal angle of copositive and related matrix cones. First, we establish a universal acute-cone sum angle theorem valid in every real inner-product space: for any two
nonzero acute convex cones K1 , K2 whose supremal cross-cone angle is at least π2 (i.e.,
c := supp∈K1 \{0}, n∈K2 \{0} (−⟨p, n⟩/(∥p∥∥n∥)) ∈ [0, 1)), the maximal angle of the Minkowski
sum K1 + K2 equals arccos(−c), proved by a single exact quadratic identity with a complete
equality characterization and a sharp three-dimensional counterexample showing that acuteness cannot be dropped. Applied to the self-dual cones Pn (positive semidefinite) and Nn
(entrywise nonnegative symmetric), this resolves the second question in Section 7 of Goldberg
and Shaked-Monderer (2014) (and Section 3.3 of Berman, Dür, and Shaked-Monderer (2015))
for all n ≥ 2 by proving θmax (Pn + Nn ) = γn , yields the exact value θmax (COP 4 ) = 3π
4 ,
recovers Gourion’s theorem θmax (COP 3 ) = 3π
together
with
pure-pair
rigidity
in
a
few
lines,
4
and identifies n = 4 as the smallest dimension in which strictly mixed antipodal pairs appear.
Second, bypassing the non-convexity of the trace-zero symmetric nonnegative inverse
eigenvalue problem, we introduce a cubic trace-duality certificate using only Tr(N ) ≥ 0 and
Tr(N 3 ) ≥ 0 to determine the exact order-five constant
√ 

5+ 5
γ5 = θmax (P5 + N5 ) = arccos −
≈ 0.757517 π,
10
attained uniquely (up to positive scaling, permutation, and swapping) by the 5-cycle pair
(PC5 , A(C5 )), with no strictly mixed maximizers in P5 +N5 . Third, we construct explicit rankone completely positive (CP 5 ) factorizations of both dual KKT multipliers at (PC5 , A(C5 )),
proving that (PC5 , A(C5 )) is a strict global Nash equilibrium (critical) pair of the full
copositive cone COP 5 , meaning each matrix is the unique best response to the other over
all of COP 5 : ∠(A(C5 ), COP 5 ) = ∠(PC5 , COP 5 ) = γ5 (while leaving θmax (COP 5 ) = γ5
open). Fourth, extending cubic trace duality
dimension n ≥ 2, we prove the
q to arbitrary
√ √
−1
3 3
2
universal finite-n bound 1 − cos γn ≥ 1 + 1 + 16 n − 2
, which matches Goldberg
and Shaked-Monderer’s generalized-quadrangle construction GQ(q, q 2 ) in exponent and pins
−1/8
down the exact asymptotic order π − θ√
) with the ratio of lim sup
max (Pn + Nn ) = Θ(n
3/8
and lim inf constants bounded by 3 / 2 ≈ 1.0676:
2
33/8


 √
≤ lim inf n1/8 π − θmax (Pn + Nn ) ≤ lim sup n1/8 π − θmax (Pn + Nn ) ≤ 2.
n→∞

n→∞

2
Finally, we prove the exact rational cubic ceiling
p cos γ6√≤ 8/15 and construct a weighted
Möbius ladder M8 (w∗ ) achieving cos2 γ8 ≥ (7 + 25 − 16 2)/16 > 8/15, strictly beating the
10-vertex Petersen graph in dimension 8 and establishing γ4 < γ5 ≤ γ6 < γ8 . All algebraic,
inner-product, cubic-duality, CP 5 -factorization, copositive-duality, and finite-list polynomial
cores of the main theorems are verified by a zero-float Python certificate suite and formally

1


proved in standalone Pure-Init Lean 4.36.0 (26 audited theorems, zero sorry, standard
axioms only), while standard analytic and graph-theoretic bridge ingredients are proved in
the manuscript text.

Keywords: copositive matrices, maximal angle of convex cones, acute cones, completely positive
factorization, cubic trace duality, generalized quadrangles, Lean 4 formalization.
MSC 2020: 15B48, 52A40, 15A42, 05C50, 90C25.

1

Introduction

Let H be a real inner-product space with inner product ⟨·, ·⟩ and norm ∥x∥ = ⟨x, x⟩. Following
the angular theory of convex cones developed by Iusem and Seeger [7] and Seeger and Sossa [8],
for any convex cone K ⊂ H containing nonzero elements (not necessarily closed), the maximal
angle of K is defined by the supremum
p

θmax (K) :=


sup

arccos

x,y∈K\{0}

⟨x, y⟩
∥x∥∥y∥


∈ [0, π].

When K is closed, finite-dimensional, and pointed (K ∩ (−K) = {0}), the supremum is attained
by at least one antipodal pair (x, y) ∈ (K \ {0})2 , and θmax (K) < π. A cone K is called acute if
θmax (K) ≤ π2 , i.e., ⟨x, y⟩ ≥ 0 for all x, y ∈ K.
Let Sn denote the Euclidean space of n × n real symmetric
matrices equipped with the
p
Frobenius inner product ⟨A, B⟩ = Tr(AB) and norm ∥A∥ = Tr(A2 ). Inside Sn , we study four
fundamental closed pointed convex cones:
• Pn := {A ∈ Sn : xT Ax ≥ 0 for all x ∈ Rn } (positive semidefinite matrices),
• Nn := {A ∈ Sn : Aij ≥ 0 for all i, j} (entrywise nonnegative symmetric matrices),
• SPN n := Pn + Nn (the cone of SPN matrices),
• COP n := {A ∈ Sn : xT Ax ≥ 0 for all x ∈ Rn+ } (copositive matrices).
Both Pn and Nn are self-dual (Pn∗ = Pn , Nn∗ = Nn ) and therefore acute. The dual cone of COP n
is the cone of completely positive matrices
CP n :=

(m
X

)

vr vrT : m ≥ 1, vr ∈ Rn+

= COP ∗n .

r=1

By a classical theorem of Diananda [2], COP n = SPN n for n ≤ 4, whereas SPN n ⊊ COP n
for all n ≥ 5, with the Horn matrix providing the standard separating example at n = 5 and
Hildebrand [5] classifying all extreme rays of COP 5 \ SPN 5 .
In their foundational variational study of copositive matrices, Hiriart-Urruty and Seeger [6]
proved that θmax (COP 2 ) = 3π
4 (attained uniquely up to positive scaling by the equal-norm

√ 
2
e2 ∥ = 2) and tentatively conjectured [6,
√0
, with ∥P2 ∥ = ∥N
2 0
Remark 6.18] that θmax (COP n ) = 3π
4 for all n ≥ 2. Goldberg and Shaked-Monderer [3] disproved

pair P2 =

1 −1 
e2 =
and N
−1 1

this conjecture by introducing the maximal cross-cone angle
γn :=

max

P ∈Pn \{0}, N ∈Nn \{0}

∠(P, N ),

noting the chain of inequalities
γn ≤ θmax (Pn + Nn ) ≤ θmax (COP n ) < π.

(1)

Using adjacency matrices of collinearity graphs of classical generalized quadrangles GQ(q, q 2 )
of order nq = (q + 1)(q 3 + 1), they proved limn→∞ γn = limn→∞ θmax (COP n ) = π. They also
2


established γ2 = γ3 = γ4 = 3π
4 via the trace-zero symmetric nonnegative inverse eigenvalue
problem (SNIEP) for n ≤ 4, and highlighted three major open problems (echoed in Berman,
Dür, and Shaked-Monderer [1, Section 3.3]):
1. Second unnumbered question of [3, Section 7, Remark 2] (and [1, Section 3.3,
p. 52]): Does θmax (Pn + Nn ) = γn hold for all n ≥ 2?
2. Exact low-dimensional values: Compute γn for n ≥ 5 (noting in [3, Section 4] that
P
Spector’s [9] cubic condition 5i=1 λ3i ≥ 0 makes the n = 5 trace-zero SNIEP feasible set
non-convex, requiring a new approach) and determine θmax (COP n ) for n = 3, 4, . . . .
3. Criticality in COP n and quantitative asymptotics: Determine whether natural
extremal pairs (P, N ) are critical pairs of COP n itself [3, Section 7, Remark 2], and quantify
the convergence rate of π − γn as n → ∞.
Recently, Gourion [4] proved θmax (COP 3 ) = 3π
4 and classified its antipodal pairs via an explicit
case analysis, and Yu and Zhang [10] studied the angular spectrum of COP 3 . However, the
question θmax (Pn + Nn ) = γn for n ≥ 4, the exact value of θmax (COP 4 ), the exact value of γ5 ,
criticality in COP 5 , and the convergence rate of π − γn have all remained open.

1.1

Summary of Main Results

This paper resolves problem (1) in full, resolves problems (2) and (3) through order n = 5
(except θmax (COP 5 ) itself, which remains open), and determines the exact asymptotic exponent
of π − γn as n → ∞, via two unified mechanisms: a single inner-product-space quadratic identity
for acute cone sums, and a cubic trace-duality method over symmetric nonnegative spectra that
bypasses SNIEP realizability altogether.
1. Universal Acute-Cone Sum Angle Theorem (Theorem 2.1, Corollary 2.3). For
any two nonzero acute convex cones K1 , K2 in any real inner-product space H with maximal
−⟨p,n⟩
cross-cone cosine c := supp∈K1 \{0}, n∈K2 \{0} ∥p∥∥n∥
∈ [0, 1) (i.e., cross-cone supremal angle
in [ π2 , π)), we prove θmax (K1 + K2 ) = arccos(−c) via an exact one-line quadratic identity,
characterize all maximizing pairs, and construct an explicit pointed three-dimensional
counterexample showing that acuteness is essential. As immediate consequences:
• θmax (Pn +Nn ) = γn for all n ≥ 2, settling the second question in [3, Section 7, Remark 2]
and [1, Section 3.3];
• θmax (COP 2 ) = θmax (COP 3 ) = θmax (COP 4 ) = 3π
4 ;
• every antipodal pair in COP 3 is pure (giving a short conceptual proof of Gourion’s [4]
classification), whereas n = 4 is the smallest dimension in which strictly mixed antipodal
e2 , N
e2 ⊕ P2 ) ∈ (COP 4 \ (P4 ∪ N4 ))2 arise (with ∥P2 ∥ = ∥N
e2 ∥ = 2).
pairs (P2 ⊕ N
2. Exact Resolution and Rigidity at n = 5 (Theorem 3.3, Corollary 3.4). After
proving a short small-inertia lemma showing that ∠(N, Pn ) ≤ 3π
or
4 whenever n+ (N ) ≤ 2
√
3π
n− (N ) ≤ 1 (recovering γ2 = γ3 = γ4 = 4 without SNIEP), we establish an exact Q[ 5]
cubic duality identity using only Tr(N ) ≥ 0 and Tr(N 3 ) ≥ 0 to prove
√ !
5+ 5
γ5 = θmax (P5 + N5 ) = arccos −
≈ 0.75751707 π.
10
Moreover, we prove complete matrix-level uniqueness: every antipodal pair of P5 + N5 is
of the form (λΠPC5 ΠT , µΠA(C5 )ΠT ) up to swapping, positive scaling, and permutation Π,
with no strictly mixed maximizers in P5 + N5 .

3


3. CP 5 -Certified Global Nash Equilibrium in √
COP 5 (Theorem 4.1). Setting
X0 =
√
2
PC5 /∥PC5 ∥, Y0 = A(C5 )/∥A(C5 )∥, and c5 = (5 + 5)/10 (so ρ5 := c5 = (3 + 5)/10), we
exhibit explicit algebraic nonnegative rank-one decompositions proving X0 + c5 Y0 ∈ CP 5
and Y0 + c5 X0 ∈ CP 5 with complementary slackness. This implies that (X0 , Y0 ) is not
only a critical pair of COP 5 in the sense of [6, Definition 6.11], but a strict global Nash
equilibrium pair:
∠(A(C5 ), COP 5 ) = ∠(PC5 , COP 5 ) = γ5 ,
attained uniquely in COP 5 by PC5 and A(C5 ), respectively.
4. Exact n−1/8 Asymptotic Order (Theorem 5.1). Using only Tr(N ) ≥ 0, Tr(N 3 ) ≥ 0,
Cauchy-Schwarz, and the polynomial weighted AM-GM identity 27(u + v)4 − 256u3 v =
(u − 3v)2 (27u2 + 14uv + 3v 2 ) ≥ 0, we prove for every n ≥ 2 and every N ∈ Nn \ {0} that
∥N− ∥2
≤
∥N+ ∥2

√
3 3√
1+
n − 2,
16

s

1 − cos2 γn ≥

1

1+

q

.
√ √
1 + 3163 n − 2

Combined with the generalized-quadrangle family GQ(q, q 2 ) and prime-gap density, this
pins down the exact asymptotic order π − θmax (Pn + Nn ) = π − γn = Θ(n−1/8 ) with tight
asymptotic constants:
2

3
whose ratio

√

≤ lim inf n1/8 (π − γn ) ≤ lim sup n1/8 (π − γn ) ≤
3/8
n→∞

n→∞

√

2,

√
2/(2 · 3−3/8 ) = 33/8 / 2 ≈ 1.06759 is within 6.8% of exact closure.

5. Exact n = 6 Ceiling and Weighted Möbius Ladder M8 Separating γ6 < γ8
(Theorem 6.1). We prove p
via a single case-free rational cubic duality identity that
2
cos γ6 ≤ 8/15 (γ6 ≤ arccos(− 8/15) ≈ 0.760618 π), matching the 10-vertex Petersen graph
value. In dimension 8, the weighted Möbius ladder M8 (w) = A(C8 ) +qwR8 (where R8 is the
√
√
antipodal rung matching matrix) at exact optimal weight w∗ = (−1+ 25 − 16 2)/(2( 2−
1)) ≈ 0.652223 (and already at the rational witness w = 13/20) achieves
cos γ8 ≥
2

7+

√
25 − 16 2
8
≈ 0.533770 > ,
16
15

q

showing that weighted graphs strictly outperform the Petersen graph already at n = 8 and
proving the strict separation γ4 < γ5 ≤ γ6 < γ8 .

2

The Universal Acute-Cone Sum Angle Theorem

We begin in complete generality over any real inner-product space H (completeness is not needed).
While Iusem and Seeger [7] and Seeger and Sossa [8] developed variational characterizations of
maximal and critical angles for individual cones and pairs of cones, the following exact quadratic
identity shows that the maximal angle of the Minkowski sum of two acute cones is controlled
completely by their cross-cone angle whenever the latter is at least π2 .
Theorem 2.1 (Universal Acute-Cone Sum Angle Theorem). Let H be a real inner-product
space and let K1 , K2 ⊂ H be nonzero acute convex cones (not necessarily closed), meaning that
Ki ̸= {0}, Ki + Ki ⊆ Ki , R+ Ki ⊆ Ki , and ⟨u, v⟩ ≥ 0 for all u, v ∈ Ki (i = 1, 2). Define
c :=

−⟨p, n⟩
.
p∈K1 \{0} ∥p∥∥n∥
sup

n∈K2 \{0}

4


If c ∈ [0, 1) (i.e., the supremal cross-cone angle sup ∠(K1 , K2 ) = arccos(−c) lies in [ π2 , π)), then
for all X = p1 + n1 and Y = p2 + n2 in K1 + K2 (with p1 , p2 ∈ K1 and n1 , n2 ∈ K2 ),
c ∥X∥2 + ∥Y ∥2 + 2⟨X, Y ⟩ ≥ 0,

(2)


and consequently (using the supremum definition of θmax , without asserting attainment in general)
θmax (K1 + K2 ) =

sup

p∈K1 \{0}
n∈K2 \{0}

∠(p, n) = arccos(−c).

(3)

(In particular, for any two nonzero acute cones
without restriction on the sign of c, if c < 1

then θmax (K1 + K2 ) ≤ max π2 , sup ∠(K1 , K2 ) by applying (2) with c+ = max(c, 0) ∈ [0, 1),
while if c = 1 the bound θmax (K1 + K2 ) ≤ π holds trivially.) Moreover, when c ∈ (0, 1) and
X, Y ∈ K1 + K2 satisfy ∥X∥ = ∥Y ∥ = 1, equality ⟨X, Y ⟩ = −c holds if and only if for every
(equivalently, some) decomposition X = p1 +n1 and Y = p2 +n2 with p1 , p2 ∈ K1 and n1 , n2 ∈ K2 ,
all of the following conditions are satisfied simultaneously:
(i) ⟨p1 , p2 ⟩ = 0 and ⟨n1 , n2 ⟩ = 0;
(ii) ∥p1 ∥ = ∥n2 ∥ and ⟨p1 , n2 ⟩ = −c∥p1 ∥∥n2 ∥;
(iii) ∥p2 ∥ = ∥n1 ∥ and ⟨p2 , n1 ⟩ = −c∥p2 ∥∥n1 ∥;
(iv) ⟨p1 , n1 ⟩ + ⟨p2 , n2 ⟩ = 0 (which, under (i)–(iii), is equivalent to Qc (p1 + p2 , n1 + n2 ) :=
c(∥p1 + p2 ∥2 + ∥n1 + n2 ∥2 ) + 2⟨p1 + p2 , n1 + n2 ⟩ = 0).
Proof. For every p ∈ K1 and n ∈ K2 , the definition of c and AM-GM give
2

Qc (p, n) := c ∥p∥2 + ∥n∥2 + 2⟨p, n⟩ ≥ c ∥p∥2 + ∥n∥2 − 2c∥p∥∥n∥ = c ∥p∥ − ∥n∥


≥ 0. (4)

Now let X = p1 + n1 and Y = p2 + n2 with p1 , p2 ∈ K1 and n1 , n2 ∈ K2 . Expanding
norms and inner products by bilinearity yields the exact algebraic identity (valid for all vectors
p1 , p2 , n1 , n2 ∈ H and every scalar c ∈ R):
c ∥X∥2 + ∥Y ∥2 + 2⟨X, Y ⟩ = (1 − c) Qc (p1 , n2 ) + (1 − c) Qc (p2 , n1 )


+ c Qc (p1 + p2 , n1 + n2 ) + 2(1 − c2 ) ⟨p1 , p2 ⟩ + ⟨n1 , n2 ⟩ . (5)


To verify (5) directly, compare coefficients of each quadratic term:
• ∥p1 ∥2 , ∥n2 ∥2 , ∥p2 ∥2 , ∥n1 ∥2 : each has coefficient (1 − c)c + c2 = c on the right, matching
c(∥X∥2 + ∥Y ∥2 );
• ⟨p1 , n2 ⟩ and ⟨p2 , n1 ⟩: each has coefficient 2(1 − c) + 2c = 2, matching 2⟨X, Y ⟩;
• ⟨p1 , n1 ⟩ and ⟨p2 , n2 ⟩: each has coefficient 2c, matching c(2⟨p1 , n1 ⟩+2⟨p2 , n2 ⟩) inside c(∥X∥2 +
∥Y ∥2 );
• ⟨p1 , p2 ⟩ and ⟨n1 , n2 ⟩: each has coefficient 2c2 + 2(1 − c2 ) = 2, matching 2⟨X, Y ⟩.
Since K1 , K2 are convex cones, p1 + p2 ∈ K1 and n1 + n2 ∈ K2 . By (4), Qc (p1 , n2 ) ≥ 0,
Qc (p2 , n1 ) ≥ 0, and Qc (p1 + p2 , n1 + n2 ) ≥ 0. By acuteness, ⟨p1 , p2 ⟩ ≥ 0 and ⟨n1 , n2 ⟩ ≥ 0. Since
c ∈ [0, 1), we have 1 − c > 0, c ≥ 0, and 1 − c2 > 0, so every term on the right-hand side of (5)
is nonnegative. This proves (2).
For any nonzero X, Y ∈ K1 + K2 , applying (2) to the unit vectors X/∥X∥ and Y /∥Y ∥ gives
2c + 2⟨X, Y ⟩/(∥X∥∥Y ∥) ≥ 0, i.e., ⟨X, Y ⟩/(∥X∥∥Y ∥) ≥ −c, hence θmax (K1 + K2 ) ≤ arccos(−c).
(Equivalently, without square roots, substituting tX for X with t = −⟨X, Y ⟩/(c∥X∥2 ) >
0 whenever c > 0 and ⟨X, Y ⟩ < 0 yields ⟨X, Y ⟩2 ≤ c2 ∥X∥2 ∥Y ∥2 .) The reverse inequality
θmax (K1 + K2 ) ≥ supp∈K1 \{0}, n∈K2 \{0} ∠(p, n) is immediate because K1 , K2 ⊆ K1 + K2 .
5


Finally, suppose c ∈ (0, 1) and ∥X∥ = ∥Y ∥ = 1. Then ⟨X, Y ⟩ = −c if and only if the left-hand
side of (5) vanishes. Because 1 − c > 0, c > 0, and 1 − c2 > 0, the right-hand side vanishes
if and only if ⟨p1 , p2 ⟩ = ⟨n1 , n2 ⟩ = 0 and Qc (p1 , n2 ) = Qc (p2 , n1 ) = Qc (p1 + p2 , n1 + n2 ) = 0.
By (4), Qc (p, n) = 0 holds if and only if ∥p∥ = ∥n∥ and ⟨p, n⟩ = −c∥p∥∥n∥, giving (ii) and (iii).
Expanding Qc (p1 + p2 , n1 + n2 ) using (i)–(iii) gives
Qc (p1 + p2 , n1 + n2 ) = Qc (p1 , n2 ) + Qc (p2 , n1 ) + 2c ⟨p1 , p2 ⟩ + ⟨n1 , n2 ⟩ + 2 ⟨p1 , n1 ⟩ + ⟨p2 , n2 ⟩ ,


so under (i)–(iii), Qc (p1 + p2 , n1 + n2 ) = 0 is equivalent to ⟨p1 , n1 ⟩ + ⟨p2 , n2 ⟩ = 0.
Remark 2.2 (Sharpness of the acuteness hypothesis). The acuteness hypothesis in Theorem 2.1
cannot be relaxed, even when K1 + K2 remains pointed and K2 is a single ray. Indeed, in R3
take K1 = cone{u1 , u2 } with u1 = (2, 0, 1), u2 = (−2, 0, 1), and K2 = R+ v with v = (0, 1, −1).
Then K1 + K2 is pointed: au1 + bu2 + tv = (2(a − b), t, a + b − t) = 0 with a, b, t ≥ 0 forces t = 0
and a = b = 0. Note that K1 fails acuteness since ⟨u1 , u2 ⟩ = −3 < 0, with maximal self-angle
satisfying −⟨u1 , u2 ⟩/(∥u1 ∥∥u2 ∥) = 3/5 = 0.6, while the maximal cross-cone cosine is
−⟨au1 + bu2 , v⟩
a+b
1
= sup q
= √ ≈ 0.7071,

2
a,b≥0 ∥au1 + bu2 ∥∥v∥
a,b≥0
2 4(a − b)2 + (a + b)2
sup

attained at a = b. Yet X = 2u1 + v = (4, 1, 1) and Y = 2u2 + v = (−4, 1, 1) belong to K1 + K2
and satisfy


−⟨X, Y ⟩
3 1
14
7
√
=
= ≈ 0.7778 > max ,
.
∥X∥∥Y ∥
18
9
5 2
Thus θmax (K1 + K2 ) strictly exceeds both θmax (K1 ) and sup ∠(K1 , K2 ).

2.1

Immediate Consequences for SPN n , COP 3 , and COP 4

Corollary 2.3 (Question 2 of [3], θmax (COP 4 ), and Rigidity Threshold). (a) For every integer n ≥ 2, θmax (Pn + Nn ) = γn .
(b) θmax (COP 2 ) = θmax (COP 3 ) = θmax (COP 4 ) = 3π
4 .
(c) Every antipodal pair (X, Y ) of COP 3 is pure, i.e., (X, Y ) ∈ (P3 × N3 ) ∪ (N3 × P3 ).
(d) In dimension n = 4, strictly mixed antipodal pairs exist: with P2 =
√ 
2
√0
, for every t ∈ (0, 1) the matrices
2 0

Xt :=

√

t P2 ⊕

√

e2 ,
1 − tN

Yt :=

√

e2 ⊕
tN

1 −1 
e2 =
and N
−1 1

√
1 − t P2

belong to COP 4 \ (P4 ∪ N4 ) and satisfy ∠(Xt , Yt ) = 3π
4 .
Proof. (a) In (Sn , ⟨·, ·⟩), both Pn and Nn are self-dual nonzero closed convex cones, hence acute.
For every n ≥ 2, the coordinate matrices E11 ∈ Pn \{0} and E22 ∈ Nn \{0} satisfy ⟨E11 , E22 ⟩ = 0,
e
so γn ≥ π2 (indeed γn ≥ 3π
4 via (P2 ⊕ 0n−2 , N2 ⊕ 0n−2 )). Since Pn + Nn ⊆ COP n is pointed,
γn < π, so c = − cos γn ∈ [0, 1). Theorem 2.1 directly yields θmax (Pn + Nn ) = γn .
(b) By Diananda’s theorem [2], COP n = Pn + Nn for n ∈ {2, 3, 4}, and by Lemma 3.2 below
3π
(or [3, Theorem 3]), γ2 = γ3 = γ4 = 3π
4 . Combining these with (a) gives θmax (COP n ) = 4 for
n ∈ {2, 3, 4}.
(c) Suppose X = p1 √
+ n1 and Y = p2 + n2 are unit matrices in COP 3 = P3 + N3 attaining
3π
∠(X, Y ) = 4 (c = 1/ 2 ∈ (0, 1)) with both n1 ̸= 0 and n2 ̸= 0. By Theorem 2.1(i)–(iv),
⟨p1 , p2 ⟩ = 0, ⟨n1 , n2 ⟩ = 0 (entrywise disjoint supports), ∥p1 ∥ = ∥n2 ∥ > 0, ∥p2 ∥ = ∥n1 ∥ > 0,
and Qc (p1 , n2 ) = Qc (p2 , n1 ) = Qc (p1 + p2 , n1 + n2 ) = 0. Since n1 , n2 ∈ N3 \ {0} are entrywise
nonnegative and p1 , p2 ∈ P3 \ {0} are nonzero PSD, both sums n1 + n2 and p1 + p2 are
6


nonzero; hence each of n1 , n2 , and n1 + n2 attains ∠(·, P3 ) = 3π
4 . Any N ∈ N3 \ {0} attaining
3π
∠(N, P3 ) = 4 lies in N3 \ P3 and must have zero diagonal and bipartite support graph:
indeed, with Perron eigenvalue λ1 = 1, the possible nonzero inertia signatures (n+ , n− ) with
n+ + n− ≤ 3 and n− ≥ 1 are (1, 2), (2, 1), and (1, 1). For (1, 2), y1 + y2 ≤ 1 with y1 , y2 > 0 gives
y12 + y22 < (y1 + y2 )2 ≤ 1, so cos2 < 21 ; for (2, 1), y1 ≤ 1 and x2 > 0 give y12 < 1 + x22 , so again
cos2 < 21 . Thus (n+ , n− ) = (1, 1) with y1 = 1, giving eigenvalues (1, 0, −1), whence Tr(N ) = 0
(so diag(N ) = 0) and Tr(N 3 ) = 0 (so supp(N ) is triangle-free, i.e., bipartite on 3 vertices).
A bipartite graph on 3 vertices has at most 2 edges. Since n1 , n2 ̸= 0 have disjoint supports
and supp(n1 + n2 ) = supp(n1 ) ∪ supp(n2 ) is bipartite on 3 vertices, n1 and n2 must each be
supported on a single edge sharing a common vertex, say {1, 2} and {1, 3}. By [3, Proposition 2],
3π
the unique PSD matrices attaining ∠(·, n2 ) = 3π
4 and ∠(·, n1 ) = 4 are positive multiples of
(−n2 )+ ∝ (e1 − e3 )(e1 − e3 )T and (−n1 )+ ∝ (e1 − e2 )(e1 − e2 )T . Hence p1 = µ1 (e1 − e3 )(e1 − e3 )T
and p2 = µ2 (e1 − e2 )(e1 − e2 )T with µ1 , µ2 > 0 (since ∥p1 ∥ = ∥n2 ∥ > 0 and ∥p2 ∥ = ∥n1 ∥ > 0).
This gives ⟨p1 , p2 ⟩ = µ1 µ2 ⟨e1 − e3 , e1 − e2 ⟩2 = µ1 µ2 > 0, contradicting ⟨p1 , p2 ⟩ = 0. Thus at
least one of n1 , n2 vanishes; by Theorem 2.1(ii)–(iii), n1 = 0 =⇒ p2 = 0 (so X ∈ P3 , Y ∈ N3 )
and n2 = 0 =⇒ p1 = 0 (so X ∈ N3 , Y ∈ P3 ).
√
2 = ∥N
e2 ∥2 = 4, ⟨P2 , N
e2 ⟩ = −2 2, hence ∥Xt ∥2 = ∥Yt ∥2 = 4,
(d) Direct calculation
gives
∥P
∥
2
√
√
⟨Xt , Yt ⟩ = −2 2, and ⟨Xt , Yt√
⟩/(∥Xt ∥∥Y
√ a
p Xt and Yt have
√ t ∥) = −1/ 2. For t ∈ (0, 1), both
negative off-diagonal entry (− t or − 1 − t) and a negative eigenvalue (− 2(1 − t) or − 2t),
so neither belongs to P4 or N4 .

3

Exact Resolution and Rigidity of γ5 via Cubic Trace Duality

For self-containedness, we first recall the exact characterization of the furthest positive semidefinite matrix from a given symmetric matrix [3, Proposition 2].
Proposition 3.1 ([3, Proposition 2]). Let A ∈ Sn \ Pn have spectral decomposition A =
A+ − A− with A+ , A− ∈ Pn , ⟨A+ , A− ⟩ = 0, and A− ̸= 0. Then ∠(A, Pn ) = ∠(A, A− ) =
arccos(−∥A− ∥/∥A∥) ∈ ( π2 , π] (with ∠(A, Pn ) < π whenever A+ ̸= 0, in particular for all
A ∈ Nn \ Pn ), so
∥A− ∥2
∥A− ∥2
cos2 ∠(A, Pn ) =
=
.
(6)
∥A∥2
∥A+ ∥2 + ∥A− ∥2
Moreover, A− is the unique matrix in Pn (up to positive scaling) forming this maximal angle
with A.
Proof. For every X ∈ Pn \ {0}, acuteness of Pn gives ⟨A+ , X⟩ ≥ 0, whence Cauchy-Schwarz
yields
⟨A+ , X⟩ − ⟨A− , X⟩
⟨A− , X⟩
∥A− ∥
⟨A, A− ⟩
⟨A, X⟩
=
≥−
≥−
=
,
∥A∥∥X∥
∥A∥∥X∥
∥A∥∥X∥
∥A∥
∥A∥∥A− ∥
with equality if and only if X is a positive scalar multiple of A− (and then ⟨A+ , A− ⟩ = 0 holds
automatically).
By contrast, if N ∈ Nn ∩ Pn , then acuteness of Pn immediately gives ∠(N, Pn ) ≤ π2 < 3π
4 .
For N ∈ Nn \ Pn , by the Perron-Frobenius theorem its largest eigenvalue λ1 (N ) is strictly
positive and satisfies |λi (N )| ≤ λ1 (N ) for all i = 1, . . . , n. Normalizing by λ1 (N ) = 1, write
the positive eigenvalues of N as 1 = x1 ≥ x2 ≥ · · · ≥ xn+ > 0 and the negative eigenvalues as
−y1 ≤ −y2 ≤ · · · ≤ −yn− < 0 (so 1 ≥ y1 ≥ · · · ≥ yn− > 0, n− ≥ 1, and n+ + n− ≤ n). Because
every entry of N is nonnegative, every odd power N 2k+1 has nonnegative diagonal, giving in
particular the two fundamental trace constraints
Tr(N ) = 1 +

n+
X
i=2

xi −

n−
X

yj ≥ 0,

Tr(N ) = 1 +
3

j=1

n+
X
i=2

7

x3i −

n−
X
j=1

yj3 ≥ 0.

(7)


We next record a universal small-inertia lemma showing that n+ ≤ 2 or n− ≤ 1 can never
exceed 3π
4 .
Lemma 3.2 (Small-Inertia Lemma). Let N ∈ Nn \ Pn have normalized eigenvalues 1 ≥ x2 ≥
· · · ≥ xn+ > 0 and −1 ≤ −y1 ≤ · · · ≤ −yn− < 0. If either n− ≤ 1 or n+ ≤ 2, then
n−
X

yj2 ≤ 1 +

j=1

n+
X

x2i ,

i=2

3π
and hence cos2 ∠(N, Pn ) ≤ 21 (i.e., ∠(N, Pn ) ≤ 3π
4 ). In particular, γ2 = γ3 = γ4 = 4 .

Pn

+
x2i . Now
Proof. If n− = 0, the claim is trivial; if n− = 1, then y1 ∈ (0, 1] gives y12 ≤ 1 ≤ 1 + i=2
Pn−
suppose n+ ≤ 2 (setting x2 = 0 if n+ = 1), so x2 ∈ [0, 1] and j=1 yj ≤ 1 + x2 by Tr(N ) ≥ 0.

• If y1 ≤ x2 , then every yj ≤ x2 , so
• If x2 ≤ y1 ≤ 1, set S :=
whence
(1 + x22 ) −

n−
X

Pn−

Pn−
2
2
j=1 yj ≤ x2
j=1 yj ≤ x2 (1 + x2 ) ≤ 1 + x2 .

Pn−

j=2 yj ≥ 0. Then S ≤ 1+x2 −y1 and

Pn−

2
2
2
j=2 yj ≤ S ≤ (1+x2 −y1 ) ,

yj2 ≥ (1 + x22 ) − y12 − (1 + x2 − y1 )2 = 2(1 − y1 )(y1 − x2 ) ≥ 0.

j=1

For n ≤ 4, every signature (n+ , n− ) with n+ + n− ≤ 4 has either n+ ≤ 2 or n− ≤ 1, so γn ≤ 3π
4 ;
e
equality is attained by the pair (P2 ⊕ 0n−2 , N2 ⊕ 0n−2 ).
At n = 5, the unique inertia signature not covered by Lemma 3.2 is (n+ , n− ) = (3, 2).
Goldberg and Shaked-Monderer [3, Section 4] noted that optimizing over Spector’s [9] trace-zero
P
SNIEP region is non-convex because of λ3i ≥ 0. Our
√ key observation is that a linear Lagrangian
3
combination of Tr(N ) ≥ 0 and Tr(N ) ≥ 0 over Q[ 5] yields a sharp sum-of-nonnegative-factors
certificate without ever needing SNIEP sufficiency.
√

Theorem 3.3 (Exact Value of γ5 and Complete Matrix Rigidity). Let c5 := 5+10 5 = √φ5 (where
√

√

φ = 1+2 5 ) and ρ5 := c25 = 3+10 5 . Then
√ !
5+ 5
γ5 = θmax (P5 + N5 ) = arccos(−c5 ) = arccos −
≈ 0.75751707 π ≈ 136.3531◦ .
10

(8)

Moreover, equality ∠(N, P ) = γ5 for (N, P ) ∈ (N5 \ {0}) × (P5 \ {0}) holds if and only if there
exist scalars λ, µ > 0 and a permutation matrix Π such that
N = λ ΠA(C5 )ΠT ,

P = µ ΠPC5 ΠT ,

where A(C5 ) is the adjacency matrix of the 5-cycle and
√
√
1+ 5
3+ 5
1
PC5 := (−A(C5 ))+ =
I5 −
A(C5 ) + B5 ,
5
10
5

B5 := J5 − I5 − A(C5 ).

(9)

Proof. Step 1: Lower bound (attainment).
The adjacency matrix A(C
5 ) of the 5-cycle is circulant
√
√
5−1
5+1
with eigenvalues 2 (multiplicity 1), 2 (multiplicity 2), and − 2 (multiplicity 2). Dividing
by λ1 = 2 gives normalized eigenvalues (1, x∗ , x∗ , −y∗ , −y∗ ) with x∗ :=
Direct computation gives ∥A(C5 )∥2 = 10 and ∥PC5 ∥2 = 2

√


5+1 2
2

=3+

√
3+ 5
cos ∠(A(C5 ), PC5 ) =
= ρ5 = c25 ,
10
2

8

√

5−1
and y∗ :=
√4

5, so (6) yields

√

5+1
4 .


proving γ5 ≥ arccos(−c5 ).
√
Step 2: Upper bound via Q[ 5] cubic trace duality. Let N ∈ N5 \ {0}. If N ∈ P5 , then
∠(N, P5 ) ≤ π2 < arccos(−c5 ). Otherwise N ∈ N5 \ P5 ; normalize λ1 (N ) = 1. If n+ ≤ 2 or
n− ≤ 1, Lemma 3.2 gives cos2 ∠(N, P5 ) ≤ 12 < ρ5 . Thus we may assume (n+ , n− ) = (3, 2), with
1 ≥ x2 ≥ x3 > 0, 1 ≥ y1 ≥ y2 > 0, and
T1 := 1 + x2 + x3 − y1 − y2 ≥ 0,

T3 := 1 + x32 + x33 − y13 − y23 ≥ 0.
√
We must prove (1 − ρ5 )(y12 + y22 ) ≤ ρ5 (1 + x22 + x23 ). Define the Q[ 5] constants
√
√
√
4
13 − 5
17 − 7 5
5−1
α :=
> 0,
β :=
> 0,
r+ :=
> 1,
r− :=
∈ (0, 1).
5
15
8
8
We split into two exhaustive subcases according to y2 :
2 . Exact
• Subcase 2a (y2 ≤√r− ). Since y1 ≤ 1 and 0 < y2 ≤ r− , we have y12 + y22 ≤ 1 + r−
calculation in Q[ 5] yields
√
2328 5 − 5184
2
ρ5 − (1 − ρ5 )(1 + r− ) =
> 0,
640

since 23282 · 5 = 27,097,920 > 26,873,856 = 51842 . Hence
2
(1 − ρ5 )(y12 + y22 ) ≤ (1 − ρ5 )(1 + r−
) < ρ5 ≤ ρ5 (1 + x22 + x23 ),

with strict inequality.

√
• Subcase 2b (r− < y2 ≤ y1 ≤ 1). Direct polynomial expansion in Q[ 5] establishes the exact
identity
ρ5 (1 + x22 + x23 ) − (1 − ρ5 )(y12 + y22 ) = α T1 + β T3 + β

3
X

(r+ − xi )(xi − x∗ )2

i=2

+β

2
X

(yj − r− )(yj − y∗ )2 .

(10)

j=1

Because xi ≤ 1 < r+ and yj > r− , every term on the right-hand side of (10) is nonnegative.
Therefore (1 − ρ5 )(y12 + y22 ) ≤ ρ5 (1 + x22 + x23 ).
This proves cos2 ∠(N, P5 ) ≤ ρ5 , hence γ5 = arccos(−c5 ), and Corollary 2.3(a) gives θmax (P5 +
N5 ) = γ 5 .
Step 3: Spectral and matrix-level uniqueness. Suppose N ∈ N5 \ {0} attains ∠(N, P5 ) = γ5 .
Then N ∈
/ P5 ; normalizing λ1 (N ) = 1, we must have (n+ , n− ) = (3, 2) and Subcase 2a is
impossible because it yields strict inequality, so r− < y2 ≤ y1 ≤ 1. Vanishing of the right-hand
side of (10) forces all six nonnegative terms to vanish: T1 = 0, T3 = 0, x2 = x3 = x∗ , and
y1 = y2 = y∗ .
Since N is entrywise nonnegative, Tr(N ) = T1 = 0 implies Nii = 0 for all i, and Tr(N 3 ) =
P
i,j,k Nij Njk Nki = T3 = 0 implies that the support graph G := supp(N ) on 5 vertices is
triangle-free. If G were bipartite, then N would be similar to −N via a diagonal sign matrix,
making its spectrum symmetric about 0 and forcing cos2 ∠(N, P5 ) = 12 < ρ5 , a contradiction.
Every non-bipartite triangle-free graph on 5 vertices contains an odd cycle of length at least 5,
hence contains C5 , and adding any chord to C5 creates a triangle; therefore G ∼
= C5 .
Relabeling vertices via a permutation matrix Π and setting M := 2ΠT N Π, the matrix√ M is√ a positively
weighted
5-cycle with edge weights w1 , . . . , w5 > 0 and eigenvalues
√
√
5−1
5+1
5+1
(2, 5−1
,
,
−
,
−
).
Thus
2
2
2
2
2

5
X

wi2 = Tr(M 2 ) = 10 =⇒

i=1

5
X
i=1

9

wi2 = 5,


and since a 5-cycle has exactly two cycle covers (its two orientations as even 5-cycles, and no
2 + 3 covers because it is triangle-free),
2

5
Y

√
wi = det(M ) = 2

i=1

5−1
2

√

!2

5+1
−
2

!2

= 2 =⇒

5
Y

wi2 = 1.

i=1

By the AM-GM inequality on the five positive numbers ai := wi2 , 5i=1 ai = 5 and 5i=1 ai = 1
force a1 = · · · = a5 = 1, hence w1 = · · · = w5 = 1 and M = A(C5 ). Uniqueness of P = µΠPC5 ΠT
follows from [3, Proposition 2], and formula (9) is verified directly from the C5 eigenvalues.
P

Q

Corollary 3.4 (No Strictly Mixed Maximizers in P5 + N5 ). Every antipodal pair (X, Y ) of
P5 + N5 is pure: up to swapping X and Y , positive scaling, and simultaneous permutation,
(X, Y ) = (PC5 , A(C5 )).
Proof. Suppose X = p1 +n1 and Y = p2 +n2 are unit matrices in P5 +N5 attaining ∠(X, Y ) = γ5
with both n1 ̸= 0 and n2 ̸= 0. By Theorem 2.1(i)–(iv), ⟨n1 , n2 ⟩ = 0, ⟨p1 , p2 ⟩ = 0, (p1 , n2 ) and
(p2 , n1 ) both attain γ5 , and ⟨p1 , n1 ⟩ + ⟨p2 , n2 ⟩ = 0. By Theorem 3.3, after relabeling vertices,
n1 = λ1 A(C5 ) and n2 = λ2 A(C5′ ) for two edge-disjoint 5-cycles on 5 vertices with λ1 , λ2 > 0.
Since K5 has 10 edges, C5′ must be the complement
C5 , so A(C5′ ) √= B5 . Then p2 = µ2 PC5 and
√
p1 = µ1 PC5 with µ1 , µ2 > 0, where PC5 = 1+5 5 I5 + 15 A(C5 ) − 3+10 5 B5 . Although ⟨p1 , p2 ⟩ = 0
actually holds (because the negative eigenspace of C5 is orthogonal to that of C5 ), direct
evaluation gives
⟨PC5 , A(C5 )⟩ =

1
· 10 = 2 > 0,
5

⟨PC5 , B5 ⟩ =

1
· 10 = 2 > 0,
5

so ⟨p1 , n1 ⟩ + ⟨p2 , n2 ⟩ = 2(µ1 λ1 + µ2 λ2 ) > 0, contradicting Theorem 2.1(iv). Hence n1 = 0 or
n2 = 0, and Theorem 2.1(ii)–(iii) with Theorem 3.3 completes the proof.

4

CP 5 -Certified Global Nash Equilibrium in COP 5

In [3, Section 7, Remark 2], Goldberg and Shaked-Monderer observed that while any maximizing
pair (P, N ) of γn is a critical pair of Pn + Nn , it is not obvious whether it remains a critical pair
of the larger cone COP n for n ≥ 5. Recall from [6, Definition 6.11] that a pair of unit matrices
(X0 , Y0 ) ∈ (COP n )2 with ⟨X0 , Y0 ⟩ = −c ∈ (−1, 0) is a critical pair of COP n if both KKT dual
multipliers Y0 + cX0 and X0 + cY0 belong to the dual cone COP ∗n = CP n .
Theorem 4.1 (Explicit CP 5 Certificates and Strict Global Nash Property
in COP 5 ). Let A5 √:=
√
A(C5 ), P5 := PC5 as in (9), X0 := P5 /∥P5 ∥, Y0 := A5 /∥A5 ∥, c5 := 5+10 5 , and ρ5 := c25 = 3+10 5 ,
so that ⟨X0 , Y0 ⟩ = −c5 . Then the scaled KKT multipliers
M1 := 5∥P5 ∥(X0 + c5 Y0 ) = 5(P5 + ρ5 A5 ),

M2 := 10∥A5 ∥(Y0 + c5 X0 ) = 10(A5 + P5 )

admit the exact completely positive (CP 5 ) factorizations
M1 = (1 +

√

4
X
√
5)I5 + B5 = ( 5 − 1)I5 +
(ek + ek+2 )(ek + ek+2 )T ∈ CP 5 ,
k=0

√

M2 = (2 + 2 5)I5 + (7 −

√

5)A5 + 2B5 =

√

4
√
5−1 X
u(k) (u(k) )T + (3 − 5)J5 ∈ CP 5 ,
4
k=0

(11)
(12)

√
(k)
(0)
where indices are taken modulo 5, u(0) := (1 + 5, 2, 0, 0, 2)T ∈ R5+ , and ui := ui−k mod 5 are
its five cyclic shifts, with complementary slackness ⟨A5 , M1 ⟩ = ⟨P5 , M2 ⟩ = 0.
10


Consequently, (X0 , Y0 ) is a critical pair and a strict global Nash equilibrium pair of COP 5 :
∠(A5 , COP 5 ) = ∠(P5 , COP 5 ) = ∠(P5 , A5 ) = γ5 ,

(13)

with P5 and A5 being the unique matrices in COP 5 (up to positive scaling) forming the maximal
angle with A5 and P5 , respectively.
√
Proof. Since ∥P5 ∥2 = 3 + 5, ∥A5 ∥2 = 10, and c5 = ∥P5 ∥/∥A5 ∥, we have
∥P5 ∥(X0 + c5 Y0 ) = P5 +

∥P5 ∥2
A5 = P5 + ρ5 A5 ,
∥A5 ∥2

∥A5 ∥(Y0 + c5 X0 ) = A5 + P5 .

√

For M1 : substituting (9) and ρ5 = 3+10 5 cancels the A5 term identically, giving M1 = (1 +
√
√
P
5)I5 + B5 . Since 4k=0 (ek + ek+2 )(ek + ek+2 )T = 2I5 + B5 and 5 − 1 > 0, (11) holds and
M1 ∈ CP 5 . Moreover, ⟨A5 , M1 ⟩ = 0 because A5 has √
support disjoint
√ from I5 and B5 .
For M2 : substituting (9) gives M2 = (2 + 2 5)I5 + (7 − 5)A5 + 2B5 .√ Let Mu :=
P4
(k) (k) T
(0) = (1 + 5, 2, 0, 0, 2)T
k=0 u (u ) . Computing the three circulant entries of Mu from u
gives
√
√
(Mu )0,0 = (1 + 5)2 + 22 + 22 = 14 + 2 5,
√
√
√
(Mu )0,1 = 2(1 + 5) + 2(1 + 5) = 4 + 4 5,
(Mu )0,2 = 2 · 2 = 4.
Multiplying by

√

5−1
> 0 and adding (3 −
4

√
√
5)J5 (with 3 − 5 > 0) gives

√

diagonal:
dist-1 (A5 ):
dist-2 (B5 ):

√
√
√
√
√
5−1
(14 + 2 5) + (3 − 5) = (−1 + 3 5) + (3 − 5) = 2 + 2 5,
√ 4
√
√
√
√
5−1
(4 + 4 5) + (3 − 5) = 4 + (3 − 5) = 7 − 5,
√ 4
√
√
√
5−1
· 4 + (3 − 5) = ( 5 − 1) + (3 − 5) = 2.
4

Thus (12) holds identically and M2 ∈ CP 5 . Furthermore, M2 = 10(A5 )+ is the positive
semidefinite part of A5 , which is orthogonal to P5 = (−A5 )+ , so ⟨P5 , M2 ⟩ = 0.
1
Now let H ∈ COP 5 be any unit matrix (∥H∥ = 1). Because Y0 + c5 X0 = 10∥A
M2 ∈
5∥
∗
CP 5 = COP 5 , we have ⟨H, Y0 + c5 X0 ⟩ ≥ 0. Combining this with Cauchy-Schwarz ⟨H, X0 ⟩ ≤
∥H∥∥X0 ∥ = 1 yields
⟨H, Y0 ⟩ = ⟨H, Y0 + c5 X0 ⟩ − c5 ⟨H, X0 ⟩ ≥ −c5 ,
with equality if and only if ⟨H, X0 ⟩ = 1 (and ⟨H, M2 ⟩ = 0), i.e., H = X0 . Symmetrically,
X0 + c5 Y0 = 5∥P1 5 ∥ M1 ∈ CP 5 yields ⟨H, X0 ⟩ ≥ −c5 with equality if and only if H = Y0 . This
proves (13) and global uniqueness of each best response in COP 5 .

5

The Exact n−1/8 Asymptotic Order

Goldberg and Shaked-Monderer [3] proved limn→∞ γn = π via collinearity graphs of generalized
quadrangles GQ(q, q 2 ), without establishing a matching lower bound on π − γn . We now show
that cubic trace duality yields an elementary universal finite-n bound matching GQ(q, q 2 ) in
exponent and pinning down the leading asymptotic constant to within 6.8%.
Theorem 5.1 (Finite-n Cubic Bound and Exact n−1/8 Asymptotic Order).

11


(a) Universal finite-n bound. For every n ≥ 2 and every N ∈ Nn \ {0},
√
3 3√
1+
n − 2,
16

s

∥N− ∥2
≤
∥N+ ∥2

(14)

and consequently
√ √
3 3
1
+
n−2
q 16 √ √
,
cos2 γn ≤
1 + 1 + 3163 n − 2

q

1 − cos2 γn ≥

1

1+

q

.
√ √
1 + 3163 n − 2

(15)

(b) Exact asymptotic order. As n → ∞, π − θmax (Pn + Nn ) = π − γn = Θ(n−1/8 ), with
2

√
1/8
1/8
≤
lim
inf
n
(π
−
γ
)
≤
lim
sup
n
(π
−
γ
)
≤
2,
(16)
n
n
n→∞
33/8
n→∞
√
where√2/33/8 ≈ 1.324676, 2 ≈ 1.414214, and the ratio of upper to lower constant is
33/8 / 2 ≈ 1.06759. Moreover, for every n ≥ 27, Bertrand’s postulate yields a prime
q̃n ≥ 12 (n − 1)1/4 − 1 with (q̃n + 1)(q̃n3 + 1) ≤ n, giving the explicit non-asymptotic upper
√
bound π − γn ≤ arcsin 2 q̃n /(q̃n + 1) .
Proof. (a) If N ∈ Pn , the left-hand side of (14) is 0. Otherwise normalize λ1 (N ) = 1 with
positive eigenvalues 1, x2 , . . . , xn+ ∈ (0, 1] (p := n+ − 1 ≤ n − 2 since n− ≥ 1) and negative
eigenvalues −y1 , . . . , −yn− ∈ [−1, 0). Define
Sr :=

n+
X

Qr :=

xri ,

i=2

n−
X

yjr

(r = 1, 2, 3),

B := Q2 .

A := 1 + S2 ,

j=1

q
√ √
If B ≤ A, then B/A ≤ 1 ≤ 1 + 3163 n − 2 immediately. Assume therefore that B > A. We
prove the square-root-free polynomial inequality

256 B 2 − A2

2

≤ 27 p A4 .

(17)

Pn

+
Let U := 1 + S3 ≥ 1 and R := S2 − S3 = i=2
x2i (1 − xi ) ≥ 0, so that U + R = 1 + S2 = A.
First, by Cauchy-Schwarz on yj ≥ 0 and the trace bounds (7),

2
n−
X
1/2 3/2 



B2 =

yj yj

≤ Q1 Q3 ≤ (1 + S1 )(1 + S3 ) = (1 + S1 )U.

j=1

Writing 1 + S1 = A + (S1 − S2 ) and using U ≤ A gives
0 < B 2 − A2 ≤ A(U − A) + (S1 − S2 )U ≤ (S1 − S2 )U.
Squaring both sides yields

B 2 − A2

2

≤ (S1 − S2 )2 U 2 .

(18)

Second, for every x ∈ [0, 1], we have x2 (1−x)−(x−x2 )2 = x3 (1−x) ≥ 0, i.e., (x−x2 )2 ≤ x2 (1−x).
Applying Cauchy-Schwarz to the p numbers xi − x2i yields
(S1 − S2 ) =
2

n+
X

(xi − x2i )

i=2

!2

≤p

n+
X
i=2

(xi − x2i )2 ≤ p

n+
X

x2i (1 − xi ) = pR.

(19)

i=2

Third, since U ≥ 1, we have U 2 ≤ U 3 . Combining (18) and (19) with the exact polynomial
weighted AM-GM identity
27(U + R)4 − 256 U 3 R = (U − 3R)2 27U 2 + 14U R + 3R2 ≥ 0


12

(20)


yields

256 B 2 − A2

2

≤ 256 p U 3 R ≤ 27 p (U + R)4 = 27 p A4 ,

√ √
proving (17). Taking square roots and using p ≤ n − 2 gives B 2 − A2 ≤ 3163 n − 2 A2 , which
B/A
rearranges to (14). Since cos2 ∠(N, Pn ) = 1+B/A
is increasing in B/A, (15) follows.
(b) For the lower bound on π − γn , since γn ∈ [ 3π
4 , π), we have π − γn ≥ sin(π − γn ) =
p
2
1 − cos γn . By (15),

n1/4 (1 − cos2 γn ) ≥

4

n1/4

1+

−−−→ 3/4 .
√ √
n→∞ 3
1 + 3163 n − 2

q

q

Taking square roots gives lim inf n→∞ n1/8 (π − γn ) ≥ 4/33/4 = 2/33/8 .
For the upper bound on π − γn , recall from [3, Section 6] that for every prime power q, the
collinearity graph of the classical generalized quadrangle GQ(q, q 2 ) has nq = (q+1)(q 3 +1) vertices,
degree k = q(q 2 + 1), negative eigenvalue τ = −(q 2 + 1) of multiplicity mτ = q 2 (q 3 + 1)/(q + q 2 ),
and achieves
2q
mτ τ 2
q2 + 1
=1−
.
cos2 γnq ≥
=
2
nq k
(q + 1)
(q + 1)2
√

2q
2q
Thus 1 − cos2 γnq ≤ (q+1)
2 , so π − γnq ≤ arcsin q+1 . For any n ≥ 27, let qn be the largest
prime satisfying (qn + 1)(qn3 + 1) ≤ n. Note that the sequence {γn } is non-decreasing in n
because zero-padding (N, P ) 7→ (N ⊕ √
0, P ⊕ 0) embeds Nn × Pn isometrically into Nn+1 × Pn+1 .

n
Therefore π − γn ≤ π − γnqn ≤ arcsin qn2q
+1 . By the Prime Number Theorem, consecutive primes
satisfy pk+1 /pk → 1, whence qn /n1/4 → 1 as n → ∞ and therefore
!
√
√
2qn
1/8
1/8
lim sup n (π − γn ) ≤ lim n arcsin
= 2.
n→∞
qn + 1
n→∞


For an explicit non-asymptotic bound valid for all n ≥ 27: when 27 ≤ n ≤ 81, taking q̃n = 2
1/4
1/4
gives (2 + 1)(23 + 1) = 27 ≤ n and q̃n = 2 > 80 2 −1 ≥ (n−1)2 −1 . When n ≥ 82, let
M := ⌊(n − 1)1/4 − 1⌋ ≥ 2; then (M + 1)(M 3 + 1) ≤ (M + 1)4 ≤ n − 1 < n. Setting
k := ⌊M/2⌋ ≥ 1, Bertrand’s postulate yields a prime q̃n with k < q̃n ≤ 2k ≤ M , so q̃n ≥

1/4
√
⌊M/2⌋ + 1 ≥ M2+1 > (n−1)2 −1 and nq̃n ≤ n, whence π − γn ≤ π − γnq̃n ≤ arcsin 2 q̃n /(q̃n + 1)
(giving in particular the explicit bound π − γn ≤ (2 + o(1))n−1/8 , and note that since qn ≥ q̃n ≥ 2
√
and 2q/(q + 1) is strictly decreasing for q ≥ 1, the bound holds a fortiori with qn ).

6

Small-Dimension Landscape: n = 6 Ceiling and Weighted
Möbius Ladder M8

In dimension n = 6, the universal bound (15) gives cos2 γ6 ≤ 0.5623 (specifically 0.562236 . . . ).
Applying the finite-dimensional cubic trace-duality method directly to n = 6 sharpens this to
an exact rational ceiling 8/15 with zero case splits. Remarkably, 8/15 is also the exact value
of cos2 ∠(A(GPet ), P10 ) for the 10-vertex Petersen graph GPet (whose spectrum is 31 , 15 , (−2)4 ,
so 4 · 4/30 = 8/15). We show that a weighted 8-vertex Möbius ladder strictly surpasses 8/15,
proving γ6 < γ8 .
Theorem 6.1 (Exact n = 6 Cubic Ceiling and Strict Separation γ6 < γ8 ). (a) Exact ratio8
nal ceiling at n = 6. Every N ∈ N6 \ P6 satisfies cos2 ∠(N, P6 ) ≤ 15
, so
r

γ6 = θmax (P6 + N6 ) ≤ arccos −
13

8
15

!

≈ 0.76061820 π.


(b) Weighted Möbius ladder M8 (w). For w > 0, let R8 ∈ N8 be the antipodal rung
matching matrix with entries (R8 )ij = 1 if i − j ≡ 4 (mod 8) and 0 otherwise, and let
M8 (w) := A(C8 ) + wR8 ∈ N8 be the circulant adjacency matrix of the 8-vertex
√ Möbius
ladder (Wagner graph) with cycle edge weight 1 and rung weight w. For w ∈ (0, 2),
√

(2 − w)2 + 2( 2 + w)2
2
cos ∠ M8 (w), (−M8 (w))+ =
.
8(2 + w2 )
√
√
√
2
≈ 0.652223, yielding
Its unique maximum on (0, 2) occurs at w∗ := −1+2(√25−16
2−1)
cos γ8 ≥
2

7+

q

√
25 − 16 2
8
≈ 0.53376995 >
= 0.53333333 . . .
16
15
√

130 2
13
889
2
In particular, even the rational witness w = 13
20 yields cos ∠(M8 ( 20 ), P8 ) = 2584 + 969 ≈
8
, establishing the strict separation
0.53376962 > 15

3π
= γ4 < γ5 ≤ γ6 < γ8 .
4
Proof. (a) Let N ∈ N6 \ P6 , normalized with λ1 (N ) = 1. By Lemma 3.2, any signature with
8
n+ ≤ 2 or n− ≤ 1 has cos2 ∠(N, P6 ) ≤ 21 < 15
. The remaining signatures at n = 6 (with n+ ≥ 3,
n− ≥ 2, and n+ + n− ≤ 6) are (4, 2), (3, 3), and the degenerate signature (3, 2) (with one zero
eigenvalue), which is covered immediately
by setting x4 = 0 in the (4, 2) identity below (or
√
3+ 5
8
8
8
directly by Theorem 3.3, since ρ5 = 10 < 15
). In both cases, set ρ6 = 15
, α6 = 45
, and
8
β6 = 27 , and observe the exact rational univariate identities
8 2
8
8
56
8
x − x − x3 = −
+
(7 − 5x)(5x − 1)2 ,
15
45
27
3375 3375
7
8
8
16
1
− y2 + y + y3 = −
+
(40y + 1)(5y − 4)2 .
15
45
27
3375 3375
Note that 7 − 5x ≥ 2 > 0 for all x ∈ [0, 1], and 40y + 1 > 0 for all y ≥ 0 (with zero
subcase split!). For signature (4, 2), summing over x2 , x3 , x4 ∈ [0, 1] and y1 , y2 ≥ 0 and using
8
8
8
56
16
8
200
15 − 45 − 27 + 3(− 3375 ) + 2(− 3375 ) = 135 − 3375 = 0 yields
4
2
4
X
8
8
7 X
8
8 X
1+
x2i −
yj2 =
T1 +
T3 +
(7 − 5xi )(5xi − 1)2
15
15
45
27
3375
i=2
j=1
i=2

!

+

2
1 X
(40yj + 1)(5yj − 4)2 ≥ 0.
3375 j=1

56
16
8
8
For signature (3, 3), the same identity has constant offset 135
+ 2(− 3375
) + 3(− 3375
) = 675
> 0,
yielding
!
3
3
X
8
7 X
8
2
1+
xi −
yj2 ≥
> 0.
15
15
675
i=2
j=1
8
Thus cos2 ∠(N, P6 ) ≤ 15
unconditionally.
k
(b) The circulant matrix M8 (w) has eigenvalues λk = 2 cos( 2πk
8 ) + (−1) w for k = 0, . . . , 7,
√
√
namely 2 + w
√ (mult. 1), 2 − w (mult. 2), w (mult. 2), − √2 − w (mult. 2), and −2 + w (mult. 1).
For w ∈ (0,√ 2), the
are precisely
+ w) (with
eigenvectors
√ negative
√ eigenvalues
√
√ −( 2 √
√ orthogonal
√
v3c = (2, − 2, 0, 2, −2, 2, 0, − 2)T and v3s = (0, 2, −2, 2, 0, − 2, 2, − 2)T ) and −(2−w)
(with eigenvector v4 = (1, −1, 1, −1, 1, −1, 1, −1)T ). Since ∥M8 (w)∥2 = 8(2 + w2 ), (6) gives
√
√

(2 − w)2 + 2( 2 + w)2
8 + 4( 2 − 1)w + 3w2
2
f (w) := cos ∠ M8 (w), (−M8 (w))+ =
=
.
8(2 + w2 )
8(2 + w2 )

14


Table 1: Summary of exact values and sharp bounds for γn = θmax (Pn + Nn ) and θmax (COP n ).
n

γn = θmax (Pn + Nn )

θmax (COP n )

Witness / Source

2
3
4
5
6

3π
= 0.75π
4
3π
(pure pairs only)
4
3π
(mixed pairs
exist)
4
√
arccos − 5+10 5 ≈ 0.757517π

3π
4
3π
4
3π
4

K2 [6]
Cor. 2.3 (cf. [4])
e2
Cor. 2.3, P2 ⊕ N
Thms. 3.3, 4.1, C5
Thm. 6.1(a)


≥ γ5 (strict Nash pair)
p
[γ5 , arccos(−
8/15)]
⊆
[0.7575π,
0.7607π]
≥ γ6
q √
√ 
7+ 25−16 2
≈ 0.760757π
≥ arccos −
16 √
 −1/8 > γ6 ≥ γ8
√
2

8
∞ π − γn ∈

33/8

− o(1),

2 + o(1) n

Thm. 6.1(b), M8 (w∗ )
π − θmax ≤ ( 2 + o(1))n−1/8 Thm. 5.1, GQ(q, q 2 )

√
√
′
2
Differentiating
2−1) = 0, whose unique positive root
√ gives√f (w) =√0 ⇐⇒ 2( 2−1)w +2w−4(
√
√
√
−1+ √25−16 2
7+ 25−16 2
130 2
13
13
889
is w∗ =
∈
(0,
2),
giving
f
(w
)
=
.
At
w
=
,
f
(
)
=
+
;
∗
16
20
20
2584
969
2( 2−1)
√
8
multiplying f ( 13
20 ) − 15 by 38760 = 40 · 969 = 15 · 2584 gives 5200 2 − 7337 > 0 since
2
2 · 5200 = 54,080,000 > 53,831,569 = 73372 .
Table 1 summarizes the resulting low-dimensional and asymptotic landscape of γn = θmax (Pn +
Nn ) and θmax (COP n ).

7

Formal Verification and Reproducibility

To maximize auditability while maintaining strict honesty regarding formalization scope, our
results are backed by a three-layer public MIT-licensed artifact repository (https://github.
com/lluiseriksson/copositive-cone-angles, tag v1.3.1):
1. Layer 1 (Zero-Float Exact Algebraic Verifier, python/verify_zero_float.py).
Runs with AST=(0,0,0) (zero floating-point literals,
√ zero float()
√ calls, zero floating-point
module imports) using exact arithmetic over Q, Q[ 5], and Q[ 2], generating deterministic
certificate bundle artifacts/certificates.json (SHA-256 verified) covering certificates
C01–C05 across Theorems 2.1–6.1.
2. Layer 2 (Adversarial Tests, tests/test_copositive_angles.py). Eleven pytest -W
error suites combining 60- to 80-digit mpmath checks, over 2,000 randomized SPN n and
symmetric nonnegative stress tests, 200 asymmetric scaled Hildebrand extreme rays of
COP 5 \ SPN 5 , and negative controls (the non-acute counterexample of Remark 2.2, C5
beating 3π/4, and the C5 + C5 mixed-pair rejection).
3. Layer 3 (Pure-Init Lean 4.36.0 Formalization, lean/CopositiveAngles/). Built
with -DwarningAsError=true, zero external dependencies (no Mathlib), zero sorry, zero
native_decide, and audited via AuditAxioms.lean to depend exclusively on Lean’s standard axioms [propext, Classical.choice, Quot.sound]. Table 2 maps the 26 audited
main theorems directly to the paper.
Remark 7.1 (Transparent Scope of Machine Verification). The Lean 4.36.0 library formally proves
(over an arbitrary ordered field α, arbitrary abstract inner-product space V , arbitrary finite
eigenvalue lists xs, ys : List α, and arbitrary 5 × 5 copositive matrices IsCopositive5 H)
every algebraic, inner-product, cubic-duality, CP 5 -factorization, global Nash copositive-duality
inequality (cp5_global_nash_bounds), and finite-list polynomial core of Theorems 2.1–6.1. In
particular, acute_cone_sum_quadratic_bound and acute_cone_sum_cosine_sq_bound take
the cross-cone quadratic inequality Qc (p, n) ≥ 0 directly as hypothesis hcross rather than
formalizing a real supremum, and cop4_mixed_maximizer formally verifies the parametric
e2 , aN
e2 ⊕ bP2 ) while non-membership in
Frobenius norm and inner-product algebra for (aP2 ⊕ bN
15


Table 2: Audited Lean 4.36.0 theorems in CopositiveAngles (26 theorems, 0 sorry, standard
axioms only).
Paper Result

Lean Module

Audited Theorems

Thm. 2.1, Rem. 2.2, Cor. 2.3 Theorem1AcuteConeSum

Lem. 3.2, Thm. 3.3

Theorem2Gamma5

Thm. 4.1

Theorem3
CP5Criticality

Thm. 5.1 (AM-GM)
Thm. 5.1

OrdFieldCore
Theorem4And5
AsymptoticSmallDim

Thm. 6.1

Theorem4And5
AsymptoticSmallDim

acute_cone_sum_identity,
acute_cone_sum_quadratic_bound,
acute_cone_sum_cosine_sq_bound,
acute_cone_sum_equality_iff,
non_acute_counterexample,
cop4_mixed_maximizer
small_inertia_n_minus_one,
small_inertia_n_plus_two,
gamma5_cubic_duality_identity,
gamma5_subcase1_strict_gap,
gamma5_exact_upper_bound,
gamma5_equality_rigidity,
c5_attainment_exact,
am_gm_5_unit_rigidity
c5_spectral_projector_identities,
cp5_multiplier_Y_factorization,
cp5_multiplier_X_factorization,
cp5_kkt_criticality_in_cop5,
cp5_global_nash_bounds
weighted_am_gm_3_1
list_S1_minus_S2_sq_bound,
universal_finite_n_cubic_bound,
gq_q_q2_identity
gamma6_exact_8_15_sig_4_2,
gamma6_exact_8_15_sig_3_3,
mobius_ladder_m8_
eigenvectors_and_separation

P4 ∪ N4 is proved in the text. Standard analytic and matrix-theoretic bridge ingredients used in
the paper prose, specifically the spectral theorem for real symmetric matrices, Perron-Frobenius
spectral radius bounds |λi | ≤ λ1 , Diananda’s n ≤ 4 decomposition COP n = SPN n , monotonicity
of arccos and arcsin, Cauchy-Schwarz equality uniqueness in Theorem 4.1, the Prime Number
Theorem and Bertrand’s postulate in Theorem 5.1(b), the classification of triangle-free 5-vertex
graphs in Theorem 3.3, and the C5 + C5 exclusion of Corollary 3.4, are proved in the manuscript
text and are not re-formalized from first principles in Pure-Init Lean 4.

8

Open Problems

Our results narrow the remaining landscape of copositive cone maximal angles to three concrete
questions:
√ 

1. Question 1 of [3] at n = 5: Does θmax (COP 5 ) = γ5 = arccos − 5+10 5 ? Theorem 4.1
establishes that (PC5 , A(C5 )) is a strict global Nash pair of COP 5 (ruling out any unilateral
deviation into COP 5 \ SPN 5 ), and numerical optimization over pairs of Hildebrand extreme
rays never exceeds γ5 . Proving or disproving θmax (COP 5 ) = γ5 requires bounding ∠(H1 , H2 )
whenever at least one of H1 , H2 lies in COP 5 \ SPN 5 (outside unilateral deviations from
(PC5 , A(C5 ))).
2. Exact values of γ6 and γ7 : Exhaustive testing over all 32,768 unweighted 6-vertex graphs
and randomized weighted searches in orders 6 and 7 never exceed γ5 . We conjecture that
γ6 = γ5 (and ask whether γ7 = γ5 as well, whereas Theorem 6.1 proves γ8 > γ6 ).

16


3. Exact asymptotic
constant: Determine the exact limit L := limn→∞ n1/8 (π − γn ) ∈
√
[2/33/8 , 2] ≈ [1.3247, 1.4142]. In particular, does incorporating higher odd trace inequalities
5 ) ≥ 0 or entrywise nonnegativity constraints raise the lower bound from 2/33/8 to
Tr(N
√
2, or do weighted non-regular graphs beat GQ(q, q 2 ) asymptotically?

References
[1] A. Berman, M. Dür, and N. Shaked-Monderer, Open problems in the theory of completely
positive and copositive matrices, Electronic Journal of Linear Algebra 29 (2015), 46–58.
[2] P. H. Diananda, On non-negative forms in real variables some or all of which are
non-negative, Mathematical Proceedings of the Cambridge Philosophical Society 58 (1962),
17–25.
[3] F. Goldberg and N. Shaked-Monderer, On the maximal angle between copositive matrices,
Electronic Journal of Linear Algebra 27 (2014), 837–850, arXiv:1307.7519.
[4] D. Gourion, The maximal angle between 3 × 3 copositive matrices, Optimization Letters 20
(2026), no. 3, 595–609, doi:10.1007/s11590-025-02254-w, arXiv:2501.03773.
[5] R. Hildebrand, The extreme rays of the 5 × 5 copositive cone, Linear Algebra and its
Applications 437 (2012), 1538–1547.
[6] J.-B. Hiriart-Urruty and A. Seeger, A variational approach to copositive matrices, SIAM
Review 52 (2010), no. 4, 593–629.
[7] A. N. Iusem and A. Seeger, On pairs of vectors achieving the maximal angle of a convex
cone, Mathematical Programming 104 (2005), 501–523.
[8] A. Seeger and D. Sossa, Critical angles between two convex cones I. General theory, TOP
24 (2016), 44–65.
[9] O. Spector, A characterization of trace zero symmetric nonnegative 5 × 5 matrices, Linear
Algebra and its Applications 434 (2011), 1000–1017.
[10] G. Yu and Q. Zhang, The angular spectrum of the 3 × 3 copositive cone, Electronic Journal
of Linear Algebra 41 (2025), 122–141, doi:10.13001/ela.2025.8551.

17
