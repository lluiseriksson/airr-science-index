# Exact Rank Transitions through p=32 and Existence of a Half-Integral Optimum at p=53 for Self-Commutator Trace Minimization

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-12W84G9BVC8BQAEQ/](https://airr.science/papers/ARR-2026-12W84G9BVC8BQAEQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-12W84G9BVC8BQAEQ/ARR-2026-12W84G9BVC8BQAEQ-v2.pdf](https://airr.science/papers/ARR-2026-12W84G9BVC8BQAEQ/ARR-2026-12W84G9BVC8BQAEQ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-12W84G9BVC8BQAEQ` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Linear Algebra and Optimization
- **Keywords:** inverse self-commutator, Hilbert--Schmidt norm, minimum rank, Horn inequalities, hive polytope, rank transition, Farkas certificate, half-integral optimum
- **AIRR-RATING-1.4 Screening:** 5.37/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24652427](https://doi.org/10.5281/zenodo.24652427) · **ARK:** [ark:/77985/a1arr202612w84g9bvc8bqaeq.v2](https://n2t.net/ark:/77985/a1arr202612w84g9bvc8bqaeq.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Rank Transitions through p=32 and Existence of a Half-Integral Optimum at p=53 for Self-Commutator Trace Minimization. AIRR.SCIENCE, ARR-2026-12W84G9BVC8BQAEQ (v2). https://airr.science/papers/ARR-2026-12W84G9BVC8BQAEQ/ https://doi.org/10.5281/zenodo.24652427

```bibtex
@article{arr_2026_12w84g9bvc8bqaeq,
  author  = {Lluis Eriksson},
  title   = {{Exact Rank Transitions through p=32 and Existence of a Half-Integral Optimum at p=53 for Self-Commutator Trace Minimization}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-12W84G9BVC8BQAEQ (v2)},
  url     = {https://airr.science/papers/ARR-2026-12W84G9BVC8BQAEQ/},
  doi     = {10.5281/zenodo.24652427},
}
```

## Abstract

Upgrades ARR-2026-12W84G9BVC8BQAEQ v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/HornSelfCommutatorCore.lean, 77/77 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_horn_frontier_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-12W84G9BVC8BQAEQ v2 [Linear Algebra and Optimization] · 2026-12-06

Exact Rank Transitions through p = 32 and Existence
of a Half-Integral Optimum at p = 53 for
Self-Commutator Trace Minimization
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

6 December 2026

(Version 2)

Abstract
For a traceless Hermitian matrix F ∈ Cn×n , let κ(F ) := 12 min{∥C∥2HS : CC ∗ − C ∗ C =
2F } and let r∗ (F ) be the least rank attained among all minimizers C. We first give a
self-contained proof that κ(F ) and r∗ (F ) are always attained, derive the exact spectral
reduction to positive isospectral pairs (P, Q) with P − Q = F and the +pI spectral shift
to partition content (np , 0q ), establish the universal Weyl/inertia rank floor r∗ (F(p,q) ) ≥ q
both spectrally and directly from hive rhombus inequalities, and write out the complete
triangular hive linear program and its dual stationarity system.
Specializing to the ray F(p,q) = diag(q p , −pq ) with q = 2p + 1, we archive and verify in
exact rational arithmetic (with zero floating-point operations and zero stationarity residuals)
complete primal hives, unrestricted duals, and predecessor-rank certificates for every integer
4 ≤ p ≤ 32, together with 18 independent Littlewood–Richardson tableaux (p = 4, . . . , 20
and p = 28). This establishes the exact finite rank-excess phase diagram: r∗ − q = 0
on 4 ≤ p ≤ 7 (where rank ≤ q − 1 is unconditionally infeasible), 1 on 8 ≤ p ≤ 14, 2 on
15 ≤ p ≤ 26, 3 at p = 27, and 4 on 28 ≤ p ≤ 32. Thus p = 27 and p = 28 are consecutive,
rigorously separated rank transitions. Subtracting the quadratic baseline 3p2 + 2p, the exact
cost correction Mp = κ(F(p,2p+1) ) − (3p2 + 2p) satisfies Mp = 6p − 30 on 15 ≤ p ≤ 28 and
Mp = 7p − 58 on 29 ≤ p ≤ 32, proving that the cost slope changes at p = 29 rather than at
the rank jumps.
Separately, at the chamber-endpoint parameter p = 53 (q = 107, n = 160), we prove
κ(F(53,107) ) = 8847 and r∗ (F(53,107) ) = 115 via an explicit denominator-2 primal hive, a
matching unrestricted half-integral dual, and a rank ≤ 114 dual lower bound of 8848. This
establishes the existence of a half-integral optimum at p = 53 while refuting the extrapolated
trace-8843 integer candidate spectrum through a 636-row integral Farkas certificate (0 ≥ 1
across all 13,041 hive nodes); no claim is made that every co-optimizer on the trace-8847 face
is non-integral. Universal weak LP duality, Farkas soundness, boundary conservation, the
+pI shift, both spectral and hive Weyl rank floors, and in-kernel exact rational certificates
for p = 4 and p = 8 are mechanized in a zero-import Lean 4.36.0 kernel (77 public theorems,
zero sorry, zero custom axioms).

1

Introduction, Analytic Reduction, and Universal Rank Floor

The characterization of traceless matrices as commutators goes back to Shoda [10] and Albert–
Muckenhoupt [1], while self-commutators CC ∗ − C ∗ C play a central role in operator theory
and Putnam’s inequality [9, 2]. Here we study the quantitative inverse problem of minimizing
the Hilbert–Schmidt energy of a factor C ∈ Cn×n realizing a prescribed traceless Hermitian
self-commutator 2F , and determining the minimum rank among energy-optimal factors.

1


Definition 1.1 (Minimal self-commutator energy and optimal rank). Let F ∈ Cn×n be
Hermitian with tr(F ) = 0. Define
κ(F ) :=


1
min ∥C∥2HS : C ∈ Cn×n , CC ∗ − C ∗ C = 2F ,
2

(1)

r∗ (F ) := min rank(C) : C ∈ Cn×n , CC ∗ − C ∗ C = 2F, 12 ∥C∥2HS = κ(F ) .

(2)


Because both κ(F ) and r∗ (F ) are invariant under unitary conjugation F 7→ U F U ∗ , they
depend only on the ordered spectrum γ = (γ1 ≥ · · · ≥ γn ) of F . Our primary focus is the
two-level traceless family
F(p,q) := diag(q, . . . , q , −p, . . . , −p),
| {z } |
p times

{z

q times

n := p + q,

(3)

}

especially along the odd ray q = 2p + 1 (so n = 3p + 1).
Proposition 1.2 (Nonemptiness, coercivity, attainment, and isospectral reduction). For every
P
traceless Hermitian matrix F ∈ Cn×n with ordered eigenvalues γ1 ≥ · · · ≥ γn ( ni=1 γi = 0):
(a) Feasibility and attainment. The feasible set F(F ) := {C ∈ Cn×n : CC ∗ − C ∗ C = 2F }
is nonempty and closed, so both the minimum κ(F ) in (1) and the integer minimum r∗ (F )
in (2) are attained.
(b) Isospectral reformulation. There exists C ∈ F(F ) with 12 ∥C∥2HS = t and rank(C) = r
if and only if there exist positive semidefinite isospectral Hermitian matrices P, Q ⪰ 0 such
that P − Q = F , tr(P ) = t, and rank(P ) = r.
(c) Vanishing bottom eigenvalue at optimality. Every optimal isospectral pair (P, Q) has
common least eigenvalue sn = 0.
(d) Spectral shift to partition content. For F = F(p,q) , adding pI yields (P + pI) − Q =
F(p,q) + pI = diag(np , 0q ). When the common spectrum s = (s1 ≥ · · · ≥ sn = 0) is
integral, feasibility is equivalent by the Horn–Klyachko–Knutson–Tao theorem [6, 7, 8, 5]
s+(pn )
to nonvanishing of the Littlewood–Richardson coefficient cs, (np ,0q ) > 0.
Proof. (a) By unitary invariance, assume F = diag(γ1 , . . . , γn ) with γ1 ≥ · · · ≥ γn and ni=1 γi =
P
0. The partial sums Sk := ki=1 γi satisfy S0 = Sn = 0 and Sk ≥ 0 for every 1 ≤ k ≤ n − 1
(since γ1 ≥ · · · ≥ γn forces the average of the first k terms to be at least the overall average
√ 0).
Define the strictly upper-triangular matrix C0 with superdiagonal entries (C0 )k,k+1 = 2Sk
(1 ≤ k ≤ n − 1) and all other entries 0. Then C0 C0∗ = diag(2S1 , . . . , 2Sn−1 , 0) and C0∗ C0 =
diag(0, 2S1 , . . . , 2Sn−1 ), so C0 C0∗ − C0∗ C0 = 2 diag(S1 , S2 − S1 , . . . , −Sn−1 ) = 2F , proving
F(F ) ̸= ∅. Since C 7→ CC ∗ − C ∗ C is continuous, F(F ) is closed; intersecting F(F ) with the
compact Hilbert–Schmidt ball {C : ∥C∥2HS ≤ ∥C0 ∥2HS } yields a nonempty compact set on which
the continuous functional 12 ∥C∥2HS attains its minimum κ(F ). The optimal set Fopt (F ) ⊂ F(F )
is therefore nonempty, and the discrete set {rank(C) : C ∈ Fopt (F )} ⊆ {0, . . . , n} attains its
minimum r∗ (F ).
(b) Given C ∈ F(F ), set P := 12 CC ∗ and Q := 12 C ∗ C. Then P, Q ⪰ 0 are unitarily
similar (hence isospectral), P − Q = F , tr(P ) = 12 ∥C∥2HS , and rank(P ) = rank(C). Conversely,
if P, Q ⪰ 0 are isospectral with spectral
decompositions P = U ΛU ∗ and Q = V ΛV ∗ (Λ =
√
diag(s1 , . . . , sn ) ⪰ 0), setting C := 2 U Λ1/2 V ∗ gives 12 CC ∗ = P , 12 C ∗ C = Q, CC ∗ − C ∗ C =
2(P − Q) = 2F , 12 ∥C∥2HS = tr(P ), and rank(C) = rank(P ).
(c) If (P, Q) is feasible with common least eigenvalue sn > 0, then (P − sn I, Q − sn I) remains
positive semidefinite and isospectral with (P − sn I) − (Q − sn I) = F , while tr(P − sn I) =
tr(P ) − nsn < tr(P ), contradicting minimality.
(d) Adding pI to P − Q = F(p,q) gives (P + pI) − Q = diag((q + p)p , (−p + p)q ) = diag(np , 0q ).
Thus P + pI = Q + (F(p,q) + pI), where P + pI has spectrum s + (pn ), Q has spectrum s, and
P

2


F(p,q) +pI has spectrum (np , 0q ). By [7, 8, 5] (and the saturation theorem for integral partitions),
s+(pn )

such Hermitian matrices exist for an integral partition s if and only if cs, (np ,0q ) > 0, equivalently
if and only if there exists a Littlewood–Richardson skew tableau of shape (s + (pn ))/s (having
n rows of width p each, total np cells) and content (np ).
A crucial boundary fact—misstated in Version 1 when describing the 4 ≤ p ≤ 7 regime—is
that ranks strictly below q are unconditionally infeasible for every (p, q).
Proposition 1.3 (Universal Weyl/inertia rank floor). Let p, q ≥ 1 and F = F(p,q) . Every
feasible positive isospectral pair (P, Q) with P − Q = F satisfies
sq ≥ p > 0,

rank(P ) = rank(Q) ≥ q.

and hence

(4)

In particular, r∗ (F(p,q) ) ≥ q, and the rank-capped face rank ≤ q − 1 (sq = 0) is empty for every
p, q ≥ 1.
Proof. Let V− := ker(F + pI) ⊂ Cn be the q-dimensional (−p)-eigenspace of F . For every
nonzero v ∈ V− , positivity of P gives
⟨Qv, v⟩ = ⟨P v, v⟩ − ⟨F v, v⟩ = ⟨P v, v⟩ + p∥v∥2 ≥ p∥v∥2 > 0.
By the Courant–Fischer min-max theorem [2],
⟨Qv, v⟩
⟨Qv, v⟩
≥ min
≥ p > 0.
2
dim W =q v∈W \{0} ∥v∥
v∈V− \{0} ∥v∥2

sq = λq (Q) = max

min

Since s1 ≥ · · · ≥ sq ≥ p > 0, at least q eigenvalues of Q are strictly positive, so rank(Q) ≥ q
and no feasible point satisfies sq = 0.

2

Explicit Triangular Hive Linear Program and Dual System

By the Horn–Klyachko theorem and the Knutson–Tao hive model [7, 8, 3, 5], three weakly
decreasing real vectors α, β, γ ∈ Rn arise as eigenvalues of Hermitian matrices satisfying
A + B = C if and only if they form the boundary increments of a real triangular hive. Applying
this to A = P (spectrum α = s), B = −Q (spectrum β = −reverse(s) = (−sn , . . . , −s1 )), and
C = P − Q = F(p,q) (spectrum γ = (q p , −pq )) with sn = 0 transforms Definition 1.1 into an
explicit linear program over exact rational coordinates.

2.1

Variables, boundary equalities, and rhombus inequalities

Fix p, q ≥ 1 and n = p + q. The triangular hive lattice consists of the

n+2
= (n+1)(n+2)
nodes
2
2

Tn := {(i, ℓ) ∈ Z2 : 0 ≤ i ≤ ℓ ≤ n},
indexed linearly by node(i, ℓ) := ℓ(ℓ+1)
+ i ∈ {0, . . . , n+2
2
2 − 1}. Of these, 3n lie on the boundary

(n−1)(n−2)
n−1
and 2 =
are strictly interior nodes (0 < i < ℓ < n). Adjoining the n − 1
2
nonnegative spectralvariables s1 , . . . , sn−1 (with sn := 0 eliminated by Proposition 1.2(c)) at
indices pv(j) := n+2
+ j − 1 (1 ≤ j ≤ n − 1) gives the total variable vector x = (h, s) ∈ RV (n)
2
of dimension
!
n+2
V (n) =
+ (n − 1).
2


3


Boundary equalities (Aeq x = beq , 3n + 1 rows). We fix the additive gauge at the apex
and prescribe the three sides:
origin: h(0, 0) = 0,

(5)

alpha(j) (1 ≤ j ≤ n) : h(0, j) − h(0, j − 1) − sj = 0

(sn := 0),

beta(j) (1 ≤ j ≤ n) : h(j, n) − h(j − 1, n) + sn−j+1 = 0

(sn := 0),
(

gamma(j) (1 ≤ j ≤ n) : h(j, j) − h(j − 1, j − 1) = γj ,

(6)

γj :=

q
−p

(7)

(1 ≤ j ≤ p),
(p < j ≤ n).

(8)

Telescoping along the three boundary edges gives the exact conservation identity
n
X
j=1

αj +

n
X

βj = (h(0, n) − h(0, 0)) + (h(n, n) − h(0, n)) = h(n, n) − h(0, 0) =

j=1

n
X

γj = 0, (9)

j=1

consistent with

P

α=

j=1 sj ,

Pn−1

P

β=−

j=1 sj , and

Pn−1

P

γ = pq − qp = 0.

Hive rhombus, ordering, and nonnegativity inequalities (Aub x ≤ 0). For every
1 ≤ ℓ ≤ n − 1 and 1 ≤ i ≤ ℓ, the three Knutson–Tao unit-rhombus concavity inequalities [8, 3]
read:
rhombus(1, ℓ, i) : h(i, ℓ + 1) + h(i − 1, ℓ) − h(i − 1, ℓ + 1) − h(i, ℓ) ≥ 0,

(10)

rhombus(2, ℓ, i) : h(i, ℓ + 1) + h(i, ℓ) − h(i + 1, ℓ + 1) − h(i − 1, ℓ) ≥ 0,

(11)

rhombus(3, ℓ, i) : h(i, ℓ) + h(i − 1, ℓ) − h(i, ℓ + 1) − h(i − 1, ℓ − 1) ≥ 0.

(12)

In addition, we impose monotonicity and nonnegativity of the spectrum:
order(j) (1 ≤ j ≤ n − 2) : sj − sj+1 ≥ 0,
nonnegative : sn−1 ≥ 0.

(13)
(14)

There are 3n(n−1)
rhombus rows and n − 1 spectral order/nonnegativity rows, giving 3n(n−1)
+
2
2
(n − 1) inequality rows in total. In matrix form, every inequality ℓk (x) ≥ 0 is stored as
−ℓk (x) ≤ 0, forming the homogeneous upper-bound system Aub x ≤ 0.
Rank-capped faces and half-normalization convention. For any integer r ∈ {0, . . . , n −
1}, restricting to rank(C) ≤ r appends the fixed-tail equalities
Er x = 0

⇐⇒

sj = 0

(r + 1 ≤ j ≤ n − 1).

(15)

To match the archived dual certificates (which were originally normalized for the equation
P
V (n) is defined by
CC ∗ − C ∗ C = F with objective 12 n−1
j=1 sj ), the linear objective vector c ∈ Q
(

cv :=

1
2

0

if v = pv(j) (1 ≤ j ≤ n − 1),
otherwise,

so

c⊤ x =

X
1 n−1
1
sj = tr(P ).
2 j=1
2

(16)

Consequently, for the CC ∗ − C ∗ C = 2F scaling in Definition 1.1, the reported energy is the
P
doubled objective κ = 2 c⊤ x = n−1
j=1 sj . Every dual certificate in the archive satisfies exact
stationarity against c (so its dual value equals κ/2), and multiplying by 2 recovers the integer
or half-integral bound on κ(F(p,q) ).

4


2.2

Exact weak duality, Farkas soundness, and combinatorial Weyl ray

Lemma 2.1 (Exact weak duality and Farkas infeasibility). Let r ∈ {0, . . . , n − 1} ∪ {∞} (with
E∞ empty for the unrestricted LP).
(a) Dual lower bound. If rational vectors yeq , yub ≤ 0, and yfix satisfy exact stationarity
⊤
⊤
A⊤
eq yeq + Aub yub + Er yfix = c,

then every feasible point x on the face rank ≤ r satisfies c⊤ x ≥ b⊤
eq yeq , and hence
⊤
2 beq yeq .

(17)
Pn−1

j=1 sj ≥

⊤
(b) Farkas infeasibility. If rational vectors yeq , yub ≤ 0, and yfix satisfy A⊤
eq yeq + Aub yub +
Er⊤ yfix = 0 and b⊤
eq yeq > 0, then the LP on the face rank ≤ r is infeasible (giving the
contradiction 0 ≥ b⊤
eq yeq > 0).

Proof. For any feasible x (Aeq x = beq , Aub x ≤ 0, Er x = 0), multiplying Aub x ≤ 0 by
⊤ A x ≥ 0. In (a), taking the inner product of (17) with x gives c⊤ x =
yub ≤ 0 yields yub
ub
⊤
⊤
⊤
yeq beq + yub Aub x + 0 ≥ b⊤
eq yeq . In (b), the same inner product gives 0 ≥ beq yeq > 0, a
contradiction.
Proposition 2.2 (Combinatorial hive proof of the Weyl rank floor). For every p, q ≥ 1
(n = p + q), the hive LP (5)–(14) implies sq ≥ p directly via an explicit integral combination
of p + q + 3 rows: summing rhombus(1, n − 1, i) for i = 1, . . . , p and rhombus(3, ℓ, p + 1) for
ℓ = p + 1, . . . , n − 1 with alpha(n), beta(p + 1), and −gamma(p + 1) gives sq ≥ p. Consequently,
adjoining sq = 0 yields an explicit integral Farkas ray of support p + q + 3 proving 0 ≥ p > 0.
Proof. Telescoping (10) at level ℓ = n − 1 over i = 1, . . . , p and using alpha(n) (h(0, n) −
h(0, n − 1) = sn = 0) gives
h(p, n) − h(p, n − 1) ≥ h(0, n) − h(0, n − 1) = 0.
Telescoping (12) at column i = p + 1 over ℓ = p + 1, . . . , n − 1 and using gamma(p + 1)
(h(p + 1, p + 1) − h(p, p) = γp+1 = −p) gives
h(p + 1, n) − h(p, n − 1) ≤ h(p + 1, p + 1) − h(p, p) = −p.
Subtracting the first inequality from the second and invoking beta(p + 1) (h(p + 1, n) − h(p, n) =
−sn−(p+1)+1 = −sq ) yields −sq = h(p + 1, n) − h(p, n) ≤ −p, i.e. sq ≥ p. Setting sq = 0 converts
this exact integral combination into a Farkas ray with RHS p > 0.
Both Lemma 2.1 and Propositions 1.3 and 2.2 are formally verified over exact rationals in
lean/HornSelfCommutatorCore.lean (Section 5).

3

Complete Exact Finite Frontier for 4 ≤ p ≤ 32 and Endpoint
Blocks

In Version 1 of this record, the 4 ≤ p ≤ 20 subrange relied on an external archive [4], its extracted
duals left nonzero tail residuals, and no predecessor-rank dual certificates were bundled for
8 ≤ p ≤ 20. In Version 2, every single parameter 4 ≤ p ≤ 32 on q = 2p + 1 is independently
certified inside this bundle with:
(i) an exact pure-integer primal hive attaining κ(F(p,2p+1) ) at rank r∗ (F(p,2p+1) ) (cross-checked
against 18 exact Littlewood–Richardson tableaux for p = 4, . . . , 20 and p = 28, totaling
11,152 cells);
5


Table 1: Complete exact cost-and-rank frontier on the ray q = 2p + 1 for 4 ≤ p ≤ 32. Here
Mp := κ − (3p2 + 2p). Every primal hive has denominator 1 and every dual has denominator at
most 2 with zero stationarity residuals across all V (3p + 1) variables. The last column gives
the certified dual lower bound on the rank ≤ r∗ − 1 face (or unconditional infeasibility by
Proposition 2.2 when r∗ = q). All 29 optimal spectra are listed explicitly in Appendix A.
rank ≤ r∗ − 1 dual lower bound

p

q

κ

Mp

r∗

r∗ − q

4
5
6
7

9
11
13
15

65
98
137
182

9
13
17
21

9
11
13
15

0
0
0
0

infeasible (rank ≥ q, 0 ≥ 4)
infeasible (rank ≥ q, 0 ≥ 5)
infeasible (rank ≥ q, 0 ≥ 6)
infeasible (rank ≥ q, 0 ≥ 7)

8
9
10
11
12
13
14

17
19
21
23
25
27
29

233
291
355
425
501
583
671

25
30
35
40
45
50
55

18
20
22
24
26
28
30

1
1
1
1
1
1
1

≥ 234
≥ 292
≥ 356
≥ 426
≥ 502
≥ 585
≥ 674

15
16
17
18
19
20
21
22
23
24
25
26

31
33
35
37
39
41
43
45
47
49
51
53

765
866
973
1086
1205
1330
1461
1598
1741
1890
2045
2206

60
66
72
78
84
90
96
102
108
114
120
126

33
35
37
39
41
43
45
47
49
51
53
55

2
2
2
2
2
2
2
2
2
2
2
2

≥ 766 (transition: excess 1 → 2)
≥ 867
≥ 974
≥ 1087
≥ 1206
≥ 1331
≥ 1462
≥ 1599
≥ 1742
≥ 1891
≥ 2047
≥ 2209

27
28

55
57

2373
2546

132
138

58
61

3
4

≥ 2374
≥ 2547

(transition: excess 2 → 3)
(transition: excess 3 → 4)

29
30
31
32

59
61
63
65

2726
2912
3104
3302

145
152
159
166

63
65
67
69

4
4
4
4

≥ 2727
≥ 2913
≥ 3105
≥ 3303

(cost-slope kink: 6 → 7)

(transition: excess 0 → 1)

(ii) an exact half-integral unrestricted hive dual satisfying (17) with zero residuals on every
coordinate and matching objective κ/2;
(iii) for 4 ≤ p ≤ 7, the explicit integral Weyl–Farkas ray of Proposition 2.2 certifying unconditional infeasibility of rank ≤ q − 1; and for 8 ≤ p ≤ 32, an exact half-integral dual on the
face rank ≤ r∗ − 1 whose certified dual lower bound strictly exceeds κ.
Note that the final column of Table 1 reports certified dual lower bounds on the rank ≤ r∗ − 1
face; because these bounds already exceed κ, no matching primal on the rank ≤ r∗ − 1 face is
needed to establish r∗ , and we do not claim that every entry in that column equals the exact
minimum of the restricted face.
Theorem 3.1 (Complete finite phase diagram for 4 ≤ p ≤ 32). On the ray q = 2p + 1, for
every integer 4 ≤ p ≤ 32, κ(F(p,2p+1) ) and r∗ (F(p,2p+1) ) equal the exact values in Table 1. In
particular:
(a) The minimum-rank excess r∗ (F(p,2p+1) ) − q equals 0 on 4 ≤ p ≤ 7, 1 on 8 ≤ p ≤ 14, 2 on
15 ≤ p ≤ 26, 3 at p = 27, and 4 on 28 ≤ p ≤ 32. Hence the exact rank transitions in [4, 32]
6


are p = 8, 15, 27, 28, with p = 27 and p = 28 forming two consecutive, rigorously separated
jumps.
(b) Writing Mp := κ(F(p,2p+1) ) − (3p2 + 2p), exact subtraction gives the piecewise linear law

Mp =



4p − 7




5p − 15

6p − 30






7p − 58

(4 ≤ p ≤ 8),
(8 ≤ p ≤ 15),
(15 ≤ p ≤ 28),
(28 ≤ p ≤ 32).

(18)

Thus the cost slope changes from 6 to 7 at p = 29, strictly after the consecutive rank
transitions at p = 27 and p = 28.
Proof. For each p ∈ {4, . . . , 32}, the archived primal hive certificate in data/certs/ satisfies
all 3n + 1 equalities (5)–(8) and all 3n(n−1)
+ (n − 1) inequalities (10)–(14) in exact rational
2
arithmetic, establishing κ(F(p,2p+1) ) ≤ κp and r∗ (F(p,2p+1) ) ≤ rp whenever κp is optimal.
The archived unrestricted dual certificate satisfies yub < 0, exact stationarity (17) with zero
residuals, and 2b⊤
eq yeq = κp ; by Lemma 2.1(a), κ(F(p,2p+1) ) ≥ κp , so κ(F(p,2p+1) ) = κp . For
4 ≤ p ≤ 7, Proposition 1.3 (and the verified integral Farkas ray of Proposition 2.2) gives
r∗ (F(p,2p+1) ) ≥ q = rp . For 8 ≤ p ≤ 32, the archived dual certificate on the face rank ≤ rp − 1
satisfies (17) with 2b⊤
eq yeq > κp ; by Lemma 2.1(a) and nesting of rank faces, no feasible point
with rank ≤ rp − 1 attains κp , proving r∗ (F(p,2p+1) ) = rp . Finally, (18) is checked identically for
all 29 rows (also proved in Lean 4 as frontier_cost_correction_kinks).

3.1

Explicit chamber-endpoint block recursion (Am , Bm , Cm )

To make the candidate family behind the p = 28 prediction and the p = 53 falsification
completely explicit and self-contained, we record the exact integer-partition formulas at the
chamber-endpoint sequence
Em := 3 · 2m + m + 1

(m ≥ 0),

(19)

giving E0 = 4, E1 = 8, E2 = 15, E3 = 28, E4 = 53. Using run-length notation ab for b
consecutive copies of a, define three partitions Am , Bm , and Cm at p = Em :
• Self-conjugate top block Am (length Em ): values (Em , Em−1 , . . . , E0 , 2, 1) paired in
order with multiplicities (1, 1, E0 −2, E1 −E0 , E2 −E1 , . . . , Em −Em−1 ) (where E0 −2 = 2).
Thus A0 = (4, 2, 12 ), A1 = (8, 4, 22 , 14 ), and for every m ≥ 2,
E

E1 −E0
1
1
2
Am = Em
, Em−1
, Em−2
, Em−3
, . . . , E0 m−2

−Em−3

, 2Em−1 −Em−2 , 1Em −Em−1 .


Direct conjugation confirms A′m = Am for every m ≥ 0.
• Middle block Bm (padded with zeros to length Em ): B0 = (1, 03 ), and for m ≥ 1
the nonzero part is
m−2

+
Bm
= (2m )1 , (2m−1 )2 , (2m−2 )3 , (2m−3 )6 , . . . , 13·2


,

having multiplicity 1 at index 0, 2 at index 1, and 3 · 2k−2 at index k ≥ 2 (value 2m−k ),
+ | zeros.
padded with Em − |Bm
• Tail block Cm (length 2m−1 for m ≥ 1, empty for m = 0): C0 = (), and for m ≥ 1,
m−2

Cm = (2m−1 )1 , (2m−2 )1 , (2m−3 )2 , . . . , 12

with multiplicity 1 at 2m−1 and 2k−1 at 2m−1−k (1 ≤ k ≤ m − 1).
7


,


Table 2: Evaluation of the explicit (Am , Bm , Cm ) candidate spectrum (20) at p = Em =
3 · 2m + m + 1 against exact hive certificates.
m

p = Em

q

κcand (m)

κ(F(p,q) )

r∗ (F(p,q) )

0
1
2
3
4

4
8
15
28
53

9
17
31
57
107

65
233
765
2546
8843

65
233
765
2546
8847

9
18
33
61
115

Certified status of s(m)
exact optimal match (hive + LR + Lean 4)
exact optimal match (hive + LR + Lean 4)
exact optimal match (hive + LR)
exact optimal match (hive + LR)
refuted: infeasible (636-row Farkas 0 ≥ 1)

Assembling the blocks produces the length-(3p + 1) integer candidate spectrum
s(m) := 2p + Am , 2p, p + Bm , Cm , 0 p−|Cm | ,


p = Em ,

(20)

whose trace is κcand (m) = 3p2 + 2p + |Am | + |Bm | + |Cm | and whose positive-entry count is
q + |Cm | = 2p + 1 + |Cm |. We emphasize that (20) is an explicit finite ansatz, not a proved
recursive theorem: as summarized in Table 2, it matches the certified optimal integer spectra
identically at m = 0, 1, 2, 3 (p = 4, 8, 15, 28) and fails at m = 4 (p = 53).

3.2

Featured transition benchmark at p = 28

At m = 3 (p = 28, q = 57, n = 85), (20) produces the exact optimal spectrum
s(3) = 84, 71, 642 , 604 , 587 , 5713 , 56, 36, 322 , 303 , 296 , 2816 , 4, 2, 12 , 024 ,


of trace 2546 and rank 61 = q + 4. Feasibility is doubly verified by both the archived integer hive
(primal_p28_rank61.json) and the independent 85-row, 2,380-cell Littlewood–Richardson
tableau (lr_tableau_endpoint_p28.json) of content (8528 ). Matching lower bounds are
supplied by the half-integral unrestricted dual (basis_dual_l1_p28.json, support 3,126, value
2546/2) and the rank ≤ 60 dual (basis_dual_l1_p28_rank60.json, support 3,210, value
2547/2). Combined with the p = 27 certificates (κ = 2373, r∗ = 58 = q + 3, rank ≤ 57 dual
bound 2374), this proves that p = 27 and p = 28 are consecutive rank transitions.

4

Exact Cost, Rank, Farkas Refutation, and Existence of a
Half-Integral Optimum at p = 53

At m = 4 (p = 53, q = 107, n = 160), the hive LP has V (160) = 162
2 + 159 = 13,041 + 159 =
13,200 total variables, 3n + 1 = 481 boundary equality rows, and 3·160·159
+ 159 = 38,319
2
inequality rows (38,800 rows total).


Theorem 4.1 (Exact energy, minimum rank, and existence of a half-integral optimum at
p = 53). For F(53,107) = diag(10753 , −53107 ):
(a) Exact value and minimum rank. κ(F(53,107) ) = 8847 and r∗ (F(53,107) ) = 115 = q + 8.
(b) Existence of a half-integral optimum. There exists an optimal common spectrum s∗ of
trace 8847 and rank 115 having genuine denominator-2 entries, attained by a denominator-2
rational hive:
3
5 217
12 215
24
229
221 2
s∗ = 159, 134, 243
2 , 121, 2 , 114 , ( 2 ) , 110 , 2 , 108 , 2 , 107 , 106,
2
6 109
10 107
29 17
2
4
45 
137 123
115
.
2 , 2 , 61, 2 , 57 , 55 , 2 , 54 , 2 , 53 , 2 , 4, 2 , 1 , 0

8

(21)


(c) Exact refutation of the extrapolated integer candidate. The block-recursion integer
candidate (20) at m = 4, explicitly
s(4) = 159, 134, 1212 , 1144 , 1107 , 10813 , 10725 , 106,
69, 612 , 573 , 556 , 5412 , 5329 , 8, 4, 22 , 14 , 045 ,


(22)

which has trace 8843 and rank 115, admits no feasible real hive (hence no Hermitian
realization).
Proof. (a)–(b) The archived primal certificate p53_rank115_primal_certificate.json specifies all 13,200 rational coordinates (maximum denominator 2), whose spectral projection
P
is (21) with trace s∗ = 8847 and rank 115. Exact rational replay verifies all 481 boundary
equalities and all 38,319 inequalities (34,589 tight), yielding κ(F(53,107) ) ≤ 8847 at rank 115.
The unrestricted dual p53_unrestricted_dual_certificate.json (support 10,837, maximum
denominator 2) satisfies yub < 0, exact stationarity (17) on all 13,200 coordinates, and dual
objective 8847/2; by Lemma 2.1(a), κ(F(53,107) ) ≥ 8847, proving κ(F(53,107) ) = 8847 and optimality of s∗ . The rank-capped dual p53_rank114_dual_certificate.json (support 10,949,
maximum denominator 2) satisfies exact stationarity on the face rank ≤ 114 with dual objective 8848/2 = 4424 > 8847/2, excluding every factor of rank ≤ 114 at energy 8847 and
proving r∗ (F(53,107) ) = 115. All three certificates are additionally checked by an independent
row-by-name reconstructor sharing no code with the primary builder.
(c) Substituting the fixed integer spectrum (22) eliminates the 159 spectral variables
s1 , . . . , s159 from the 13,200-variable hive LP while keeping the 481 boundary equalities (5)–(8)
as explicit
LP rows rather than algebraically eliminating boundary nodes. Consequently,
all
162
159
=
13,041
triangular
lattice
nodes
remain
as
LP
variables
(consisting
of
=
12,561
2
2
strictly interior nodes plus 3n = 480 boundary nodes) subject to 38,800 rows. The archived
Farkas certificate endpoint_p53_farkas_nogo.json assigns nonzero integer multipliers (maximum denominator 1, negative on every upper-bound row) to 636 of these rows. Exact integer
arithmetic confirms that the combined coefficient vanishes identically on all 13,041 hive nodes
while the right-hand side equals 1, yielding 0 ≥ 1 by Lemma 2.1(b).
Remark 4.2 (Scope of half-integrality at p = 53). The Knutson–Tao saturation theorem [8]
guarantees that integral boundary triples admitting a rational hive admit an integral hive, but
it does not force every extreme point obtained when the shared spectrum s itself varies freely
to be integral: projecting the hive cone onto the shared boundary α = s, β = −reverse(s) and
minimizing tr(P ) produces a rational polyhedron whose exposed vertices can be fractional.
Theorem 4.1(b) proves that a genuine denominator-2 vertex s∗ exists on the optimal trace-8847
face at p = 53, while Theorem 4.1(c) refutes the specific trace-8843 integer extrapolation s(4) .
We do not prove that the trace-8847 optimal face contains no integral spectrum, nor do we
classify all minimizers at p = 53; determining whether the trace-8847 face contains an integral
co-optimizer remains open.

5

Lean 4.36.0 Formalization and Exact Rational Reproducibility

Discovery and verification are strictly separated. Floating-point simplex solvers (HiGHS/SciPy)
were used exclusively offline to discover candidate hives, sparse L1 -minimum dual bases, and
the 636-row Farkas ray. Final verification uses zero floating-point arithmetic and rests on two
independent formal layers bundled directly inside this archive:

Layer 1: Standalone Zero-Import Lean 4.36.0 Kernel
The standalone file lean/HornSelfCommutatorCore.lean compiles cleanly under lean with
-DwarningAsError=true, zero imports, zero sorry, zero native_decide, and zero custom
9


Table 3: Principal public theorems mechanized in the zero-import Lean 4.36.0 kernel
lean/HornSelfCommutatorCore.lean (77 public theorems total, zero sorry, zero custom
axioms).
Lean 4.36.0 theorem(s)

Formalized mathematical statement

RatQ laws, transpose_identity

Exact rational field/order laws and sparse matrix
transpose identity over Q.
Universal weak LP duality, matching primal-dual
optimality, and strict rank-face exclusion over RatQ.
Universal Farkas infeasibility soundness
(0 < b⊤ y =⇒ infeasible).
P
P
P
Exact boundary conservation
α+
β=
γ, +pI
shift to (np , 0q ), and factor-of-2 trace scaling.

weak_lp_duality, primal_dual_optimality,
strict_rank_face_exclusion
farkas_infeasibility_sound
hive_boundary_sum_conservation,
spectral_shift_to_partition,
half_normalization_trace_identity
weyl_inertia_quadratic_form_pos,
weyl_inertia_rank_floor
hive_weyl_lower_bound,
hive_rank_below_q_infeasible
checkIntPrimal_sound, checkScaledDual_sound
p4_exact_optimum_and_min_rank
p8_exact_first_rank_transition
frontier_cost_correction_kinks,
p53_candidate_vs_half_integral_identities

Spectral quadratic-form positivity on V− = ker(F + pI)
and rank floor rank ≥ q.
Combinatorial hive proof of sq ≥ p and unconditional
rank ≤ q − 1 infeasibility (Prop. 2.2).
Verified O(log V ) binary-trie reflective soundness bridges
for primal and half-integral dual certificates.
In-kernel certification at p = 4: κ = 65, r∗ = 9, zero tail
residuals, rank ≤ 8 infeasible.
In-kernel certification at p = 8: κ = 233, r∗ = 18 = q + 1,
rank ≤ 17 dual bound ≥ 234.
Exact verification of (18) across 4 ≤ p ≤ 32 and the
p = 53 trace-8843 vs. half-integral trace-8847 spectra.

axioms. All 77 public theorems are audited in data/lean_axioms_audit.txt and depend
only on subsets of Lean’s standard core axioms (propext, Classical.choice, Quot.sound).
The kernel mechanizes the universal LP/hive theory and two complete in-kernel benchmarks
summarized in Table 3.

Layer 2: Unified Exact-Rational Python Verifier and Live Test Suite
The standalone script src/verify_horn_frontier_v2.py uses only the Python standard library and exact int/Fraction arithmetic (verified float-free via AST inspection and refusing
python -O). Running it over all 92 frozen JSON certificates in data/certs/ checks every
primal hive, unrestricted dual (zero stationarity residuals), Weyl–Farkas ray (4 ≤ p ≤ 7),
predecessor-rank dual (8 ≤ p ≤ 32), all 18 Littlewood–Richardson tableaux (11,152 cells),
the (Am , Bm , Cm ) recursion (m = 0, . . . , 4), and the complete p = 53 primal, dual, and
636-row integral Farkas certificates (cross-checked by an independent row-by-name reconstructor), outputting the structured report data/verification_report.json. The live test
suite tests/test_horn_frontier_v2.py executes 8 end-to-end tests passing under pytest -W
error.

6

Claim Boundary and Open Questions

What is rigorously proved. Conditional only on the classical Horn–Klyachko–Knutson–Tao
equivalence between Hermitian sum spectra and real triangular hives [7, 8, 5] (and the analytic
reduction of Proposition 1.2), this work proves: (1) the universal rank floor r∗ (F(p,q) ) ≥ q for
all p, q ≥ 1; (2) the complete exact cost-and-rank frontier for all 4 ≤ p ≤ 32 on q = 2p + 1,
establishing consecutive rank transitions at p = 27, 28 and a distinct cost-slope kink at p = 29;
(3) κ(F(53,107) ) = 8847 and r∗ (F(53,107) ) = 115 with an explicit half-integral optimum s∗ ; and
(4) infeasibility of the extrapolated trace-8843 integer candidate s(4) .

10


Table 4: Canonical certificate SHA-256 identifiers for key benchmark objects archived
in data/certs/.
All 92 certificate digests are recorded in MANIFEST.sha256 and
data/verification_report.json.
Certificate file (data/certs/)

Canonical certificate_sha256

primal_p4_rank9.json
2a0420a80243f761355803167abf2d0ce062e9cb918de2087419da07460d2c2a
dual_p4_full.json
2654ba0d2473a9e8e499bcbef0ed4142b89f3dcfa5acc656c687a7866fd5594d
dual_p8_rank17.json
336891729885c5bebc350dca595e8c6d933138f57fd5d1f98fdd13c0fe7a6199
basis_dual_l1_p28.json
72357c66fb80a75b5a28f221b2bc172b62dcefbbaccdc7131d5fdb257860646b
basis_dual_l1_p28_rank60.json
f1333e9fd9bb73c6faf05cf763c07800d93da1b8d5e6f55b28ac0fad0ef7e0ae
p53_rank115_primal_certificate.json
1a85bbed330ac8115c3a817ee25b0d95a6314363c1ab79c0e11dd61617ad7dfd
p53_unrestricted_dual_certificate.json a32442334b45bf11fdb00cd7e826399e19dca0fdaeb3ab95319f899f7cbb9d66
p53_rank114_dual_certificate.json
4a1b24dffdf8a7a394a2c9395155887af75e86a82f192d86309c1bcda88d54de
endpoint_p53_farkas_nogo.json
2968b7c01103fb70bc3d0c57138b098f7995584a9b13b40f684df7627204367d

What remains open. No all-p formula or asymptotic law for κ(F(p,2p+1) ) or r∗ (F(p,2p+1) ) is
proved. Intermediate parameters 33 ≤ p ≤ 52 and p > 53 remain open, as does determining
whether the trace-8847 optimal Horn face at p = 53 contains any integral co-optimizer.

References
[1] A. Adrian Albert and Benjamin Muckenhoupt. On matrices of trace zeros. Michigan
Mathematical Journal, 4:1–3, 1957.
[2] Rajendra Bhatia. Matrix Analysis, volume 169 of Graduate Texts in Mathematics. SpringerVerlag, New York, 1997.
[3] Anders Skovsted Buch. The saturation conjecture (after A. Knutson and T. Tao).
L’Enseignement Mathématique, 46:43–60, 2000.
[4] Lluis Eriksson. Optimal-rank onset for inverse self-commutators. AIRR.SCIENCE Archive
Record ARR-2026-5QQF95VHTC9GABH8, 2026.
[5] William Fulton. Eigenvalues, invariant factors, highest weights, and Schubert calculus.
Bulletin of the American Mathematical Society, 37:209–249, 2000.
[6] Alfred Horn. Eigenvalues of sums of Hermitian matrices. Pacific Journal of Mathematics,
12:225–241, 1962.
[7] Alexander A. Klyachko. Stable bundles, representation theory and Hermitian operators.
Selecta Mathematica, 4:419–445, 1998.
[8] Allen Knutson and Terence Tao. The honeycomb model of GLn (C) tensor products I: Proof
of the saturation conjecture. Journal of the American Mathematical Society, 12:1055–1090,
1999.
[9] Calvin R. Putnam. Commutation Properties of Hilbert Space Operators and Related Topics.
Springer-Verlag, Berlin, 1967.
[10] Kenjiro Shoda. Einige Sätze über Matrizen. Japanese Journal of Mathematics, 13:361–365,
1937.

A

Certified Optimal Spectra for All 4 ≤ p ≤ 32

For direct inspection without external tools, Table 5 records the exact run-length spectrum
s = (s1 ≥ · · · ≥ s3p+1 = 0) attained by the certified integral primal hive for every 4 ≤ p ≤ 32 in
Theorem 3.1.
11


Table 5: Certified optimal integer spectra sp for 4 ≤ p ≤ 32
(q = 2p + 1, n = 3p + 1) in run-length notation.
p

Certified optimal spectrum sp (trace κ, rank r∗ )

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
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32

(12, 10, 92 , 8, 5, 43 , 04 )
(15, 13, 113 , 10, 62 , 53 , 05 )
(18, 15, 142 , 132 , 12, 8, 65 , 06 )
(21, 18, 162 , 153 , 14, 9, 8, 75 , 07 )
(24, 20, 182 , 174 , 16, 10, 92 , 85 , 1, 07 )
(27, 23, 21, 202 , 194 , 18, 11, 102 , 96 , 1, 08 )
(30, 25, 232 , 222 , 214 , 20, 13, 112 , 107 , 1, 09 )
(33, 28, 252 , 242 , 235 , 22, 14, 13, 122 , 117 , 1, 010 )
(36, 31, 28, 27, 263 , 255 , 24, 15, 14, 132 , 128 , 1, 011 )
(39, 32, 30, 29, 284 , 275 , 26, 17, 152 , 14, 139 , 2, 012 )
(42, 35, 322 , 304 , 296 , 28, 18, 162 , 152 , 149 , 2, 013 )
(45, 38, 342 , 324 , 317 , 30, 19, 172 , 163 , 159 , 2, 1, 013 )
(48, 40, 362 , 35, 344 , 337 , 32, 20, 19, 18, 173 , 1610 , 3, 1, 014 )
(51, 43, 382 , 37, 365 , 357 , 34, 21, 20, 192 , 182 , 1711 , 3, 2, 015 )
(54, 45, 403 , 385 , 378 , 36, 222 , 202 , 193 , 1811 , 4, 2, 016 )
(57, 48, 423 , 41, 404 , 399 , 38, 232 , 22, 21, 204 , 1911 , 4, 2, 017 )
(60, 50, 45, 442 , 432 , 423 , 4110 , 40, 25, 24, 23, 22, 215 , 2011 , 4, 2, 018 )
(63, 53, 472 , 46, 453 , 442 , 4311 , 42, 26, 25, 24, 23, 226 , 2111 , 4, 2, 019 )
(66, 55, 50, 49, 48, 473 , 463 , 4511 , 44, 28, 26, 25, 242 , 235 , 2212 , 4, 2, 020 )
(69, 58, 522 , 50, 493 , 484 , 4711 , 46, 29, 27, 26, 253 , 244 , 2313 , 4, 2, 021 )
(72, 61, 542 , 522 , 512 , 505 , 4911 , 48, 30, 282 , 263 , 254 , 2414 , 4, 2, 022 )
(75, 63, 57, 56, 543 , 53, 526 , 5111 , 50, 32, 292 , 273 , 264 , 2515 , 4, 2, 023 )
(78, 66, 592 , 564 , 547 , 5311 , 52, 33, 302 , 283 , 274 , 2616 , 4, 2, 024 )
(81, 68, 62, 61, 584 , 567 , 5512 , 54, 35, 312 , 293 , 285 , 2716 , 4, 2, 1, 024 )
(84, 71, 642 , 604 , 587 , 5713 , 56, 36, 322 , 303 , 296 , 2816 , 4, 2, 12 , 024 )
(87, 74, 662 , 624 , 61, 606 , 5914 , 58, 37, 332 , 32, 312 , 307 , 2916 , 4, 3, 12 , 025 )
(90, 76, 682 , 65, 643 , 632 , 625 , 6115 , 60, 38, 35, 34, 33, 322 , 318 , 3016 , 5, 3, 12 , 026 )
(93, 78, 702 , 68, 663 , 652 , 646 , 6315 , 62, 39, 37, 35, 34, 333 , 327 , 3117 , 6, 3, 12 , 027 )
(96, 80, 73, 72, 70, 683 , 672 , 667 , 6515 , 64, 41, 38, 36, 35, 344 , 336 , 3218 , 6, 3, 2, 1, 028 )

12
