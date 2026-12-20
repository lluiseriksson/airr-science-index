# Complete Classification of the Johnston-Russo-Sikora Antidistinguishability Bound (n >= 6), Shattering of the 1/sqrt(2) Asymptotic Barrier, and Exact Circulant Upper Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-114NRFWAHG9A49HZ/](https://airr.science/papers/ARR-2026-114NRFWAHG9A49HZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-114NRFWAHG9A49HZ/ARR-2026-114NRFWAHG9A49HZ-v1.pdf](https://airr.science/papers/ARR-2026-114NRFWAHG9A49HZ/ARR-2026-114NRFWAHG9A49HZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-114NRFWAHG9A49HZ` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** General Research
- **Keywords:** quantum antidistinguishability, conclusive state exclusion, Johnston-Russo-Sikora bound, semidefinite programming duality, Bloch representation, Courant-Fischer, qutrit circulant states, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026114nrfwahg9a49hz.v1](https://n2t.net/ark:/77985/a1arr2026114nrfwahg9a49hz.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Classification of the Johnston-Russo-Sikora Antidistinguishability Bound (n >= 6), Shattering of the 1/sqrt(2) Asymptotic Barrier, and Exact Circulant Upper Bounds. AIRR.SCIENCE, ARR-2026-114NRFWAHG9A49HZ (v1). https://airr.science/papers/ARR-2026-114NRFWAHG9A49HZ/

```bibtex
@article{arr_2026_114nrfwahg9a49hz,
  author  = {Lluis Eriksson},
  title   = {{Complete Classification of the Johnston-Russo-Sikora Antidistinguishability Bound (n >= 6), Shattering of the 1/sqrt(2) Asymptotic Barrier, and Exact Circulant Upper Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-114NRFWAHG9A49HZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-114NRFWAHG9A49HZ/},
}
```

## Abstract

Johnston, Russo, and Sikora (Quantum 9, 1622, 2025) proved that any n >= 2 pure quantum states with pairwise overlaps |<psi_i|psi_j>| <= c_JRS(n):= sqrt((n-2)/(2n-2)) are antidistinguishable and asked whether this threshold is tight for n >= 5. Prior work (ARR-2026-3MMY4DT0Q88FJRNP) proved tightness at n = 5 and strict non-tightness for n >= 10 (with O(10^-4) gains decaying to 0 as n -> inf), leaving n in {6, 7, 8, 9} and the asymptotic 1/sqrt(2) barrier open. Working in the eigenbasis of the exact all-d SDP dual witness Z = mu_0 diag(1, -t_1,..., -t_{d-1}) <= |psi_i><psi_i|, we prove: (1) a purely algebraic classification showing c_JRS(n) is tight iff n in {2, 3, 4, 5}, closing all n >= 6 via two simultaneous PSD Bloch-Courant-Fischer trace bounds separated at the single rational point t* = 1/3 (ub_Rd(1/3) = 27/196 < 1/5 and ub_W(1/3) = 143/1960 < 1/10); (2) a dimension-free quantitative pincer using a zero-trace complement lemma and exact-Q interval branch-and-bound over the full continuous 5D domain D certifying c_opt(6) >= 6327/10000, c_opt(7) >= 1297/2000, c_opt(8) >= 331/500, c_opt(9) >= 84/125, c_opt(10) >= 17/25 (59x prior gain), shattering 1/sqrt(2) for all n >= 17 (c_opt(17) >= 442/625 = 0.7072), and achieving liminf c_opt(n) >= 741/1000 = 0.7410 > 1/sqrt(2) + 0.03389; and (3) explicit Z_6 (1,4) and Z_8 (1,3) qutrit circulant upper bounds proving c_opt(6) <= 2/3 and c_opt(7) <= c_opt(8) <= 1/sqrt(2), confining the exact 1/sqrt(2) crossing integer n_* to {9,..., 17}. Backed by 32 zero-import constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure zero-float exact-Q certificates (C01-C16), and 69 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-114NRFWAHG9A49HZ v1 [replace-me] 7 Dec 2026

Complete Classification of the Johnston–Russo–Sikora
Antidistinguishability
Bound (n ≥ 6), Shattering of the
√
1/ 2 Asymptotic Barrier, and Exact Circulant Upper
Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
Johnston, Russo, and Sikora (Quantum 9, 1622, 2025) proved that any
p n ≥ 2 pure quantum
states {|ψ0 ⟩, . . . , |ψn−1 ⟩} with pairwise overlaps |⟨ψi |ψj ⟩| ≤ cJRS (n) := (n − 2)/(2n − 2) are
antidistinguishable, and asked whether this threshold is tight for n ≥ 5. Prior work (Eriksson,
2026) established tightness at n = 5 and strict non-tightness for all n ≥ 10 (with O(10−4 ) gains
decaying
to 0 as n → ∞), leaving the intermediate window n ∈ {6, 7, 8, 9} and the asymptotic
√
√
1/ 2 barrier open. We completely resolve the classification for every n ≥ 2 and shatter the 1/ 2
asymptotic barrier across all Hilbert-space dimensions d:
1. Complete Classification (Purely Algebraic Proof, All n ≥ 6): From
P the exact all-d
semidefinite dual witness Z = µ0 diag(1, −t1 , . . . , −td−1 ) ⪯ |ψi ⟩⟨ψi | ( tr < 1) and two
simultaneous low-rank positive semidefinite (PSD) Bloch decompositions of the entrywisesquared Gram matrix Mij = |⟨ψi |ψj ⟩|2 , we derive two exact rational trace bounds ubRd (t)
(strictly increasing on (0, 1/2]) and ubW (t) (strictly decreasing on (0, 1/2]) separated at the
single rational point t∗ = 1/3: ubRd (1/3) = 27/196 < 1/5 and ubW (1/3) = 143/1960 < 1/10.
Thus cJRS (n) is tight if and only if n ∈ {2, 3, 4, 5}, closing n ∈ {6, 7, 8, 9} without computer
assistance.
√
2. Quantitative All-d Pincer & Shattering
of 1/
complement
p
√ 2: Introducing a zero-trace
√
lemma | Tr(ΠDΠ)| = | Tr(QD)| ≤
rank(Q) c ∆ (eliminating the n barrier), a onet2
line fourth-moment elliptic envelope (a2i − L)(a2i − U ) ≤ (1 − L) 1+t
ηi , and singularity-free
2
coordinates w = u/t2 , our exact-Q interval branch-and-bound certifies strict gains over cJRS (n)
for every n ≥ 6 across all dimensions d: cproved (6) ≥ 6327/10000, cproved (7) ≥ 1297/2000,
cproved (8) ≥ 331/500, cproved (9)√≥ 84/125, cproved (10) ≥ 17/25 = 0.6800 (59× the prior gain),
breaks the asymptotic barrier 1/ 2 ≈ 0.707107 for all
√ n ≥ 17 (cproved (17) ≥ 442/625 = 0.7072),
and reaches cproved (∞) ≥ 741/1000 = 0.7410 > 1/ 2 + 0.03389.
3. Exact Qutrit Circulant Upper Bounds & Crossing Window: Explicit Z6 (1,
√4)
and Z8 (1, 3) qutrit circulant families prove copt (6) ≤ 2/3 and copt (7) ≤ copt (8) ≤ 1/ 2,
verified via quantized Q[i]3 witnesses with strict 6 × 6 rational LDL⊤ certificates. Combining
√
lower and upper bounds confines the exact crossing integer n∗ where copt (n∗ ) > 1/ 2 to
n∗ ∈ {9, . . . , 17}.
All core algebraic identities, derivative sign certificates, t∗ = 1/3 evaluations, n-monotonicity
laws, and circulant moduli are mechanized in 32 zero-import constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), paired with an AST-audited zero-float exact-Q verifier (C01--C16) and 69 adversarial pytest checks at https://github.com/lluiseriksson/
jrs-antidistinguishability-all-n.

1

Introduction and Main Results

A collection of n ≥ 2 pure quantum states {|ψ0 ⟩, . . . , |ψn−1 ⟩} ⊂ Cd (∥ψi ∥ = 1) is antidistinguishable
(or admits conclusive state exclusion) if there exists a positive operator-valued measure (POVM)
1


P
{E0 , . . . , En−1 } on Cd satisfying Ei ⪰ 0, n−1
i=0 Ei = Id , and ⟨ψi |Ei |ψi ⟩ = 0 for every i ∈ {0, . . . , n−1}
[2, 7, 1, 4]. Let copt (n) denote the exact pairwise-overlap antidistinguishability threshold across all
Hilbert-space dimensions d ≥ 1:
n
o
d
copt (n) := sup c ∈ [0, 1] : ∀d ≥ 1, ∀{|ψi ⟩}n−1
i=0 ⊂ C , max |⟨ψi |ψj ⟩| ≤ c =⇒ {|ψi ⟩} antidist. . (1)
i̸=j

Johnston, Russo, and Sikora [5, Corollary 5.4] established the clean universal lower bound
s
n−2
copt (n) ≥ cJRS (n) :=
(n ≥ 2),
(2)
2(n − 1)
√
which converges from below to 1/ 2 ≈ 0.707107
as n → ∞. Equality
copt (n) = cJRS (n) was known
p
√
for n = 2 (0), n = 3 (1/2, [2]), n = 4 (1/ 3, [5]), and n = 5 ( 3/8, [3]). Using Gerzon’s ceiling
rank(M3 ) ≤ dimR H3 (C) = 9 on entrywise-squared rank-3 Gram matrices, [3] also proved strict
non-tightness copt (n) > cJRS (n) for all n ≥ 10, with certified gains ∆c(n) = O(10−4 ) that peak at
+6.85 × 10−4 (n = 20) and decay to 0 as n → ∞. Two central questions remained completely open:
1. The 6 ≤√n ≤ 9 window: Is copt (n) = cJRS (n) or copt (n) > cJRS (n) for n ∈ √
{6, 7, 8, 9}?
2. The 1/ 2 asymptotic barrier: Does limn→∞ copt (n) strictly exceed 1/ 2 across arbitrary
Hilbert-space dimensions d?
The obstacle in [3] was treating the 9-dimensional real Hermitian space H3 (C) monolithically:
at n ≤ 9, the rank ceiling 9 imposes no linear dependence on n × n matrices, and at large n the
√
error from non-equimodularity grows with n if bounded crudely against all n eigenvalues.
In this paper we bypass both barriers simultaneously by working directly in the eigenbasis of the
exact semidefinite dual witness Z ⪯ |ψi ⟩⟨ψi | (Tr(Z) > 0) for arbitrary dimension d ≥ 1. Splitting
the entrywise-squared Gram matrix Mij = |⟨ψi |ψj ⟩|2 into two distinct rank-≤ 4 and rank-≤ 5 PSD
Bloch decompositions creates a two-sided trace pincer (R≥2 vs. Wgen ) whose two inequalities pull
the dual weights in opposite directions. Pairing this pincer with a three-line zero-trace
√ complement
√
lemma replaces the n perturbation factor by the dimension-free constants 2 and 5.
Theorem 1 (Complete All-n Classification of JRS Corollary 5.4 — Purely Algebraic Proof). For
every n ≥ 2, the Johnston–Russo–Sikora bound (2) is tight (copt (n) = cJRS (n)) if and only if
n ∈ {2, 3, 4, 5}. Specifically, for every n ≥ 6 there exists δ(n) > 0 such that copt (n) ≥ cJRS (n) + δ(n).
On the exact boundary maxi̸=j |⟨ψi |ψj ⟩| = cJRS (n), any limiting non-antidistinguishable Gram matrix
G of any dimension d ≥ 1 collapses to rank 3 with dual weight t = t2 ∈ (0, 1/2], forcing simultaneously
t2 (3t2 − 4t + 4)
n−4
≥
,
2
2
4(t − t + 1)
2(n − 1)
(1 + 2t − 2t2 )(2t4 − 4t3 + 9t2 − 7t + 2)
n−5
ubW (t) :=
≥
.
2
2
8(2 − t)(1 + t)(t − t + 1)
2(n − 1)

ubRd (t) :=

(3)

Since ubRd is strictly increasing and ubW is strictly decreasing on (0, 1/2], and at the single rational
point t∗ = 1/3,
 
 
27
1
n−4
1
143
1
n−5
1
ubRd
=
< ≤
and
ubW
=
<
≤
(∀n ≥ 6),
3
196
5
2(n − 1)
3
1960
10
2(n − 1)
(4)
no t ∈ (0, 1/2] can satisfy (3) for any n ≥ 6.
Theorem 2 (All-d Bloch–Courant–Fischer Pincer & n-Monotonicity). Let {|ψ0 ⟩, . . . , |ψn−1 ⟩} ⊂ Cd
(n ≥ 6, d ≥ 1) be non-antidistinguishable unit vectors with maxi̸=j |⟨ψi |ψj ⟩| ≤ c < 1. In the eigenbasis
P
of an SDP dual witness Z = µ0 diag(1, −t1 , . . . , −td−1 ) (µ0 > 0, t1 ≥ · · · ≥ td−1 > 0, d−1
r=1 tr < 1,
discarding coordinates with tr = 0 and setting t2 = 0 if d = 2), write |ψi ⟩ = (ai , bi , di , wi ) with ai ≥ 0,
wi ∈ Cd−3 , set
n−1

s0 =

1X 2
ai ,
n
i=0

n−1

s1 =

1X 2
|bi | ,
n
i=0

n−1

s2 =

1X
|di |2 ,
n
i=0

2

n−1

τ=

1X
∥wi ∥2 ,
n
i=0

u = s2 + τ,


and define η := s0 − s1 /t1 − u/t2 ≥ 0 and w := u/t2 ∈ [0, 1] (w := 0 at t2 = 0). Then (t1 , t2 , w, η, τ )
lies in the compact domain
n
D := (t1 , t2 , w, η, τ ) : 0 ≤ t2 ≤ t1 ≤ 1, t1 + t2 ≤ 1, (1 + t2 )w + η ≤ 1,
o
(5)
0 ≤ τ ≤ min(t2 w, t3,max ), (t1 + 2t2 − 1)+ τ ≤ t2 (1 − t1 − t2 )η ,
where t3,max := min(t2 , 1 − t1 − t2 , 1/3) and x+ := max(x, 0), with exact singularity-free formulas

t1 1 − (1 + t2 )w − η
1 + (t1 − t2 )w + t1 η
s0 =
,
s1 =
,
s2 = t2 w − τ,
(6)
1 + t1
1 + t1
2

and satisfies simultaneously ∆norm := 1+(n−1)c
− (s20 + s21 + s22 ) ≥ 0 and the two dimension-free
n
inequalities
p
n−4
(1 − c2 ) − 2c ∆norm ,
n
√ p

n−5
1 2
(1 − c2 ) − 5 c ∆norm ,
min gA , gB + (3 − s0 )τ − 2 τ ≥
n
2u − u2 ≥

(7)
(8)

t2
where L := (1 + t1 )−1 , U := (1 + t2 )−1 , gA := − 32 s20 + (2L + 2U − 1)s0 − 2LU + 12 + 2(1 − L) 1+t
η,
2
3 2
1
and gB := − 2 s0 + (2L + 1)s0 − 2L + 2 . Moreover, the feasible set of (7)–(8) on D is monotonically
shrinking in n: if (7)–(8) has no solution on D at (n0 , c), then copt (n) ≥ c for every n ≥ n0 .
√
Theorem 3 (Certified Thresholds for Every n ≥ 6 & Shattering of 1/ 2). Applying exact-Q interval
branch-and-bound (zero floating-point operations) to Theorem 2 over the entire continuous domain
D proves unconditionally across all Hilbert-space dimensions d ≥ 1:
6327
= 0.6327 (+2.44 × 10−4
1. Complete resolution of the 6 ≤ n ≤ 9 window: copt (6) ≥ 10000
331
−3
−3
above cJRS (6)), copt (7) ≥ 1297
2000 = 0.6485 (+3.00 × 10 ), copt (8) ≥ 500 = 0.6620 (+7.35 × 10 ),
84
−2
and copt (9) ≥ 125 = 0.6720 (+1.06 × 10 ).
2. 59× gain at n = 10: copt (10) ≥ 17
25 = 0.6800 (+0.013333 above cJRS (10) = 2/3, versus +0.000226
in [3]).
√
√1
3. Shattering of the 1/ 2 asymptotic barrier for all n ≥ 17: copt (n) ≥ 442
625 = 0.7072 > 2 ≈
92
= 0.7360 for every n ≥ 100, and
0.707107 for every n ≥ 17, rising to copt (n) ≥ 125

lim inf copt (n) ≥
n→∞

741
1
= 0.7410 > √ + 0.03389.
1000
2

(9)

Theorem 4 (Exact Qutrit Circulant Upper Bounds for n ∈ {6, 7, 8} & Crossing Window). For any
0 < ε < 1/3, define the uniform-polar qutrit circulant ensemble (k = 0, . . . , n − 1, ωn = e2πi/n )
r
r
r
2
1 ε ak
1 ε bk
(n;a,b)
|ψk
(ε)⟩ :=
+ ε |0⟩ +
− ωn |1⟩ +
− ω |2⟩ ∈ C3 .
(10)
3
6 2
6 2 n
Then:
1. For every (n, a, b) and 0 < ε < 1/3, the ensemble
(10) is strictly non-antidistinguishable,

1−3ε
1−3ε
witnessed explicitly by Zε = ε diag 1, − 2 , − 2
(Tr(Zε ) = 3ε2 > 0, Schur margin identically
ε > 0).
2. Taking (n; a, b) = (6; 1, 4) yields limε→0+ maxj̸=k |⟨ψj |ψk ⟩| = 23 , proving copt (6) ≤ 32 ≈ 0.666667
(strictly below the real symmetric cone bound 4/5 = 0.800).
3. Taking (n; a, b) = (8; 1, 3) yields limε→0+ maxj̸=k |⟨ψj |ψk ⟩| = √12 , proving by subset monotonicity
of non-antidistinguishability that copt (7) ≤ copt (8) ≤ √12 ≈ 0.707107 (strictly below the real
symmetric cone bounds 5/6 and 6/7).
4. Exact Crossing Window: Combining
Theorem 3(3) and part (3) above, the minimal integer
√
n∗ := min{n ≥ 2 : copt (n) > 1/ 2} satisfies n∗ ∈ {9, 10, . . . , 17}.
3


2

Exact All-d SDP Dual Witness and Proof of Theorem 1

We begin with the exact dual characterization of non-antidistinguishability in arbitrary Hilbert-space
dimension d ≥ 1.
Lemma 5 (All-d Elliptic SDP Dual Witness). A set of unit vectors {|ψ0 ⟩, . . . , |ψn−1 ⟩} ⊂ Cd is not
antidistinguishable if and only if there exist aP
unitary basis of Cd , a scalar µ0 > 0, and weights
′ −1
tr < 1 such that, in this basis, every |ψi ⟩ is
t1 ≥ t2 ≥ · · · ≥ td′ −1 > 0 (1 ≤ d′ ≤ d) with dr=1
supported on the first d′ coordinates (vi,r = 0 for all r ≥ d′ ) and satisfies
2

|ai | ≥ µ0 +

′ −1
dX

r=1

|vi,r |2
tr

(i = 0, . . . , n − 1),

(11)

where ai := ⟨e0 |ψi ⟩ and vi,r := ⟨er |ψi ⟩.
P
Pn−1
Proof. Consider the primal semidefinite program perr := min{ n−1
i=0 ⟨ψi |Ei |ψi ⟩ : Ei ⪰ 0,
i=0 Ei =
Id }. The feasible point Ei = n1 Id ≻ 0 satisfies Slater’s condition strictly, so strong SDP duality holds
[1, 5]:
n
o
perr = max Tr(Z) : Z ∈ Hd (C), Z ⪯ |ψi ⟩⟨ψi | ∀i .
Hence {|ψi ⟩} is non-antidistinguishable (perr > 0) if and only if there exists Z ∈ Hd (C) with
Tr(Z) > 0 and Z ⪯ |ψi ⟩⟨ψi | for all i. Since each |ψi ⟩⟨ψi | has rank 1, Cauchy interlacing implies Z
has at most one positive eigenvalue; because Tr(Z) > 0, Z has exact signature (1, d′ − 1, d − d′ )
with unique positive eigenvalue µ0 > 0 and remaining eigenvalues −µ1 , . . . , −µd−1 ≤ 0 ordered so
P ′ −1
tr := µr /µ0 satisfies t1 ≥ · · · ≥ td′ −1 > 0 = td′ = · · · = td−1 and dr=1
tr = 1 − Tr(Z)/µ0 < 1.
In the eigenbasis of Z, for any coordinate r ≥ d′ (tr = 0), the (0, r) principal 2 × 2 minor of
|ψi ⟩⟨ψi | − Z ⪰ 0 reads
 2

|ai | − µ0 ai v̄i,r
det
= −µ0 |vi,r |2 ≥ 0 =⇒ vi,r = 0.
āi vi,r
|vi,r |2
′

Thus we restrict to Cd , writing vi = (vi,1 , . . . , vi,d′ −1 )⊤ and D+ := µ0 diag(t1 , . . . , td′ −1 ) ≻ 0. The
lower (d′ − 1) × (d′ − 1) block of |ψi ⟩⟨ψi | − Z is A22 = D+ + vi vi∗ ≻ 0. By the Sherman–Morrison
v ∗ D−1 vi

i +
formula, vi∗ A−1
22 vi = 1+v ∗ D−1 v , so the Schur complement of A22 is nonnegative if and only if
i

+

i

′

|ai | −µ0 −|ai |2 vi∗ A−1
22 vi =
2

dX
−1

|vi,r |2
|ai |2
2
∗ −1
−µ
≥
0
⇐⇒
|a
|
≥
µ
1+v
D
v
=
µ
+
.
0
i
0
i
0
i
+
−1
tr
1 + vi∗ D+
vi
r=1

Lemma 6 (Generalized
Heron–Schur Quartic Identity). For any d ≥ 2 and reals x1 , . . . , xd−1 ≥ 0
P
with x0 ≥ S := d−1
x
,
j=1 j
2

d−1
X
j=0


2
d−1
X
x4j − 
x2j  ≥ 8
j=0

X

xi xj xk (xi + xj + xk ) + 24

1≤i<j<k≤d−1

X

xi xj xk xl ≥ 0, (12)

1≤i<j<k<l≤d−1

with equality at x0 = S if and only if at most two of x1 , . . . , xd−1 are strictly positive.
P
P
2
2
2
Proof. Set Q := d−1
j=1 xj and e2 :=
1≤i<j≤d−1 xi xj , so S = Q + 2e2 ≥ Q. Since t 7→ t − 2Qt is
strictly increasing for t ≥ Q and x20 ≥ S 2 ,
2

d−1
X
j=0

d−1
d−1

2


X
X
X
x4j − x20 + Q = x40 − 2x20 Q + 2
x4j − Q2 ≥ (S 2 − Q)2 − 2 Q2 −
x4j = 4e22 − 4
x2i x2j .
j=1

j=1

1≤i<j

P
P
P
2 2
Expanding e22 =
i<j xi xj + 2
i<j<k xi xj xk (xi + xj + xk ) + 6
i<j<k<l xi xj xk xl yields (12)
immediately (mechanized for d = 3, 4 in Lean Theorems 1–3).
4


Proof of Theorem 1. Tightness for n ∈ {2, 3, 4, 5} is proved in [2, 5, 3]. Suppose for contradiction that
copt (n) = cJRS (n) for some n ≥ 6. Then there exists a sequence of non-antidistinguishable n-state
(m)
(m) (m)
n
(m) ) ≤ n) with max
sets {|ψi ⟩}n−1
|ψj ⟩| ≤
i̸=j |⟨ψi
i=0 (which we may embed in C since rank(G
(m)
cJRS (n) + 1/m. By Lemma 5, each m admits a dual witness basis U
∈ U(n) and weights
P (m)
(m)
(m)
(m)
tr ≤ 1) satisfying (11). By compactness of the unit
t
∈ ∆n−1 (t1 ≥ · · · ≥ tn−1 ≥ 0,
n
2n−1
sphere (S
) × U(n) × ∆n−1 , pass to a convergent
P subsequence with limit Gram matrix G
(maxi̸=j |Gij | ≤ cJRS (n)), limit frame operator S = n−1
i=0 |ψi ⟩⟨ψi | with eigenvalues λ0 ≥ · · · ≥
λn−1 ≥ 0, and diagonal entries Srr = nsr in the limiting Z-basis.
Step 1 (Five-inequality Schur–Horn collapseq
and rank-3 rigidity). For each m, summing (11)
P
P
(m)
(m) (m)
(m)
over i gives S00 ≥
≥ ( r≥1 Srr )2 by Cauchy–Schwarz. By Schur–Horn
r≥1 Srr /tr
√
(m)
(m)
(m)
(m)
(m)
(m)
majorization (S00 , . . . , Sn−1,n−1 ) ≺ (λ0 , . . . , λn−1 ) and concavity of ·, we have λ0 ≥ S00 and
q
q
√
P
Pn−1 p
P
(m)
(m)
S
≥
λj . Passing to the limit m → ∞ gives λ0 ≥ j=1
λj . On the other
rr
j≥1
r≥1
hand, |Gij | ≤ cJRS (n) implies

2
n−1
n−1
2
X
X
X
n−2
n
1
|Gij |2 ≤ n + n(n − 1)
λ2j = ∥G∥2F = n +
=
= 
λj 
(13)
2(n − 1)
2
2
j=0

j=0

i̸=j

(Lean Theorem 4). By Lemma 6, equality must hold throughout
and (12): every off-diagonal
√
P(13) p
entry is equimodular (|Gij | = cJRS (n) for all i ̸= j), λ0 =
λj , and rank(G) ≤ 3. If
j≥1
rank(G) ≤ 2, then λ0 = λ1 = n/2, so G = n2 P gives n equiangular lines in C2 , impossible for n ≥ 5
by Gerzon’s bound n ≤ 22 = 4 (Lean Theorem 5). Hence rank(G) = 3, with λ0 = (x1 + x2 )2 ,
λ1 = x21 , λ2 = x22 (x1 ≥ x2 > 0).
P
(m)
(m)
(m)
Moreover, in the limit m → ∞, we cannot have t2 → 0: if t2 → 0, then r≥2 Srr ≤
P
(m)
(m) (m)
(m) (m)
t2
≤ t2 S00 → 0, forcing Srr = 0 for all r ≥ 2 and hence rank(S) ≤ 2,
r≥2 Srr /tr
contradiction. Similarly Srr = 0 for all r ≥ 3 (else rank(S) ≥ 4 or S00 < λ0 ), and the five-step chain
√
√
p
p
p
p
S11 S22
( S11 + S22 )2
λ0 ≥ S00 ≥
+
≥
≥ ( S11 + S22 )2 ≥ ( λ1 + λ2 )2 = λ0
t1
t2
t1 + t2
collapses to simultaneous equalities: t1 + t2 = 1, t2 = t ∈ (0, 1/2], t1 = 1 − t, s0 = (1 + t21 + t22 )−1 =
1
, s1 = t21 s0 , s2 = t22 s0 , and since |ai |2 − |bi |2 /t1 − |di |2 /t2 ≥ 0 holds pointwise with zero sum,
2(t2 −t+1)
|ai |2 =

|di |2
|bi |2
+
1−t
t

for every i ∈ {0, . . . , n − 1}.

(14)

Step 2 (Simultaneous PSD Bloch–Courant–Fischer pincer). Choosing local phases ai ≥ 0,
n
the entrywise-squared Gram matrix is exactly M := (|Gij |2 ) = (1−c2 )In +c2 Jn , with 1−c2 = 2(n−1)
.
We split M in two ways:
1. Decomposition 1 (Rd ): Let A0 := (|ai aj + b̄i bj |2 )i,j and Rd := M − A0 . Each entry of A0 is
Tr(Xi Xj ) for Xi ∈ H2 (C), so rank(A0 ) ≤ dimR H2 (C) = 4. Expanding Mij = |(ai aj +b̄i bj )+d¯i dj |2
gives


Rd = 2 Re (ai d¯i )(aj d¯j )∗ + 2 Re (bi d¯i )(bj d¯j )∗ + (|di |2 )(|dj |2 )⊤ ⪰ 0.
Projecting onto ker(A0 ) (dimension ≥ n−4) where M ⪰ (1−c2 )In yields
) ≥ (n−4)(1−c2 ).
dP
P Tr(R
2
2
2
4
On the other hand, using |ai | +|bi | = 1−|di | and Cauchy–Schwarz |di | ≥ ( |di |2 )2 /n = ns22
(Lean Theorem 17),
n−1

Tr(Rd )
1X
t2 (3t2 − 4t + 4)
=
|di |2 (2 − |di |2 ) ≤ 2s2 − s22 =
= ubRd (t),
n
n
4(t2 − t + 1)2
i=0

giving the first inequality in (3).
5


2. Decomposition 2 (W in 1⊥ ): Write vi = (bi , di )⊤ ∈ C2 (∥vi ∥2 = 1 − a2i ). By the exact
Bloch identity on C2 , |vi ⟩⟨vi | = 12 ((1 − a2i )I2 + ⃗ri · ⃗σ ) with ∥⃗ri ∥ = 1 − a2i , so |⟨vi |vj ⟩|2 =
1
1
2
2
ri · ⃗rj . Thus
2 (1 − ai )(1 − aj ) + 2 ⃗
M = C2 + a◦2 (a◦2 )⊤ + 12 (1 − a◦2 )(1 − a◦2 )⊤ + 21 B ⊤ B ,
|
{z
}
=:W0

where C2 := (2ai aj Re⟨vi |vj ⟩) is the real part of a rank-≤ 2 complex Gram matrix and hence
has rank(C2 ) ≤ 4. Let Π2 be the orthogonal projector onto (span{1} + range(C2 ))⊥ , which has
rank(Π2 ) ≥ n − 5. Since Π2 1 = 0 and Π2 C2 Π2 = 0, we have Tr(Π2 M Π2 ) = Tr(Π2 W0 Π2 ) ≥
(n − 5)(1 − c2 ), while
Tr(Π2 W0 Π2 )
3
1
3
1
≤ Var(a2 ) + E[(1 − a2 )2 ] = 2E[a4 ] − s20 − s0 +
n
2
2
2
2
1
1
1
1
(Lean Theorem 18). By (14), every a2i lies in [L, U ] where L := 1+t
= 2−t
and U := 1+t
= 1+t
,
1
2
so (a2i − L)(a2i − U ) ≤ 0 implies E[a4 ] ≤ (L + U )s0 − LU . Substituting L, U, s0 gives

 3
1
(1 + 2t − 2t2 )(2t4 − 4t3 + 9t2 − 7t + 2)
= ubW (t),
2 (L + U )s0 − LU − s20 − s0 + =
2
2
8(2 − t)(1 + t)(t2 − t + 1)2
yielding the second inequality in (3).
Step 3 (Monotonicity and the single rational separator t∗ = 1/3). Direct differentiation
gives, for every t ∈ (0, 1/2],

t(2 − t) (t − 1)2 + 1
′
> 0,
ubRd (t) =
2(t2 − t + 1)3

3t(1 − t)(1 − 2t) 2t2 (t − 1)2 + t2 + (1 − t) + 7
′
ubW (t) = −
≤0
4(2 − t)2 (1 + t)2 (t2 − t + 1)3
(with strict inequality on (0, 1/2), mechanized in Lean Theorems 6–8). Hence for every n ≥ 6:
27
n−4
 If t ∈ (0, 1/3], then ubRd (t) ≤ ubRd (1/3) = 196
< 15 ≤ 2(n−1)
(Lean Theorems 9, 11, 13).
1
n−5
143
 If t ∈ [1/3, 1/2], then ubW (t) ≤ ubW (1/3) = 1960 < 10 ≤ 2(n−1) (Lean Theorems 10, 12, 13).
This contradiction completes the proof of Theorem 1 (see Figure 1).

3

Quantitative All-d Pincer and Proof of Theorems 2–3

To convert Theorem 1 into constructive quantitative thresholds valid for all dimensions d ≥ 1 and
√
surviving n → ∞ without a n penalty, we prove three elementary lemmas.
Lemma 7 (Zero-Trace Complement Lemma). Let M ∈ Mn (R) satisfy MiiP
= 1 and 0 ≤ Mij ≤ c2
for all i ̸= j, and set Meq := (1 − c2 )In + c2 Jn , D := Meq − M , and ∆ := i̸=j Dij = n + n(n −
P
1)c2 − i,j Mij ≥ 0. Then for any orthogonal projector Π = In − Q of rank n − r (rank(Q) = r),
Tr(ΠM Π) ≥ (n − r)(1 − c2 ) −

√

√
r c ∆.

(15)

Proof. Since Dii = 0 for all i, we have Tr(D) = 0. Because Π = In − Q and Q is symmetric with
∥Q∥2F = Tr(Q2 ) = Tr(Q) = r,
Tr(ΠDΠ) = Tr(ΠD) = Tr(D) − Tr(QD) = − Tr(QD).
P
P
2
2
2
Moreover, Dij ∈ [0, c2 ] gives ∥D∥2F =
i̸=√
j Dij ≤ c
i̸=j Dij = c ∆. By Cauchy–Schwarz,
√
| Tr(ΠDΠ)| = |⟨Q, D⟩F | ≤ ∥Q∥F ∥D∥F ≤ r c ∆. Finally, Tr(ΠMeq Π) = (n−r)(1−c2 )+c2 ∥Π1∥2 ≥
(n − r)(1 − c2 ), yielding (15).
6


Figure 1: Purely algebraic proof of Theorem 1. (a) The monotone PSD trace upper bounds ubRd (t)
and ubW (t) are simultaneously below the n = 6 floors 1/5 and 1/10 at the single rational
p separator
t∗ = 1/3. (b) Feasible t-intervals for Rd and W overlap at n = 5 (where cJRS (5) = 3/8 is tight)
and become disjoint for every n ≥ 6.
t2
Lemma 8 (One-Line Fourth-Moment Elliptic Envelope). Suppose a2i ∈ [L, 1] and a2i ≤ U + 1+t
ηi
2
with ηi ≥ 0 for each i = 0, . . . , n − 1. Then


t2
E[η], (1 + L)s0 − L .
(16)
E[a4 ] ≤ min (L + U )s0 − LU + (1 − L)
1 + t2
t2
Proof. If a2i ≤ U , then (a2i − L)(a2i − U ) ≤ 0 ≤ (1 − L) 1+t
ηi . If a2i ∈ (U, 1], then 0 ≤ a2i − L ≤ 1 − L
2
t2
t2
ηi , so multiplying yields (a2i − L)(a2i − U ) ≤ (1 − L) 1+t
ηi (Lean Theorem 15).
and 0 < a2i − U ≤ 1+t
2
2
2
2
Averaging over i gives the first bound; (ai − L)(ai − 1) ≤ 0 gives the second.

Proof of Theorem 2. Apply Lemma 5 to obtain Z = µ0 diag(1, −t1 , . . . , −td′ −1 ) with t1 ≥ t2 ≥ · · · ≥
P ′ −1
td′ −1 > 0, dr=1
tr < 1 (setting t2 = 0, di = 0, wi = 0 if d′ ≤ 2; if d′ = 1, then |Gij | = 1 > c,
′
(2)
impossible). Choose phases ai ≥ 0, write ui := (di , wi ) ∈ Cd −2 and vi := (bi , di ) ∈ C2 , and set
s0 , s1 , s2 , τ, u = s2 + τ .
P
Domain D and singularity-free formulas (6). Since t1 ≥ t2 ≥ tr and
tk < 1, every r ≥ 3
satisfies tr ≤ t3,max := min(t2 , 1 − t1 − t2 , 1/3). Summing (11) gives


s1
u
1
1
s1 s2 X sr
s0 ≥
+
+
≥
+ +τ
−
.
t1
t2
tr
t1
t2
t3,max t2
r≥3

Hence η := s0 − s1 /t1 − u/t2 ≥ 0 (at t2 = 0, u = 0 and η := s0 − s1 /t1 ≥ 0) satisfies (t1 +2t2 − 1)+ τ ≤
t2 (1 − t1 − t2 )η, and τ ≤ min(u, t3,max s0 ) ≤ min(t2 w, t3,max ). Defining w := u/t2 (with w := 0
when t2 = 0), the linear system s0 + s1 = 1 − t2 w and s0 − s1 /t1 = w + η solves uniquely to (6)
without dividing P
by t1 or t2 (Lean Theorem 19); s1 ≥ 0 is equivalent to (1 + t2 )w + η ≤ 1. Since
2 ≥ n2 (s2 + s2 + s2 ), the normalized defect ∆/n2 satisfies ∆/n2 ≤ ∆
2
2
∥G∥F = ∥S∥F ≥ a Saa
norm :=
0
1
2
2
1+(n−1)c
2
2
2
− (s0 + s1 + s2 ).
n
All-d PSD inequality (7). Split M = A0 + R≥2 where A0 = (|ai aj + b̄i bj |2 ) has rank(A0 ) ≤ 4 and


R≥2 = 2 Re ⟨ai ūi |aj ūj ⟩ + 2 Re ⟨bi ūi |bj ūj ⟩ + |⟨ui |uj ⟩|2 ⪰ 0.
P
Its exact trace is Tr(R≥2 ) = i ∥ui ∥2 (2 − ∥ui ∥2 ) ≤ n(2u − u2 ) (Lean Theorem 17). Applying
Lemma 7 to the projector Π1 = In − Q1 onto ker(A0 ) (rank(Q1 ) ≤ 4) and dividing by n gives (7).

7


(2)

All-d PSD inequality (8). Write qi := ∥vi ∥2 = 1 − a2i − ∥wi ∥2 . Using the C2 Bloch identity
(2) (2)
|⟨vi |vj ⟩|2 = 12 (qi qj + ⃗ri · ⃗rj ) (∥⃗ri ∥ = qi ), we have the exact all-d decomposition
M = C2 + a◦2 (a◦2 )⊤ + 21 qq ⊤ + 12 B2⊤ B2 + Etail + Ftail ,
(2)

(2)

where C2 := (2ai aj Re⟨vi |vj ⟩) has rank(C2 ) ≤ 4, Etail := (2ai aj Re⟨wi |wj ⟩) ⪰ 0, and Ftail :=
(2)

(2)

(2)

(2)

(2 Re(⟨vi |vj ⟩⟨wi |wj ⟩) + |⟨wi |wj ⟩|2 ) ⪰ 0 (the first term is 2 Re⟨vi ⊗ w̄i |vj ⊗ w̄j ⟩ ⪰ 0). By Lean
P
Theorem 16, the diagonal of Etail + Ftail sums to i ∥wi ∥2 (2 − ∥wi ∥2 ) ≤ 2nτ . Projecting with
Π2 = In − Q2 onto (span{1} + range(C2 ))⊥ (rank(Q2 ) ≤ 5), Lemma 7 gives n1 Tr(Π2 M Π2 ) ≥
√ √
n−5
2
2
2
n (1 − c ) − 5 c ∆norm . Setting yi := ai + ∥wi ∥ = 1 − qi , Π2 1 = 0 yields
Tr(Π2 M Π2 )
≤ Var(a2 ) + 12 Var(y) + 12 E[(1 − y)2 ] + 2τ
n
= E[a4 ] − s20 + E[y 2 ] − 21 (s0 + τ )2 − (s0 + τ ) + 12 + 2τ.
Since yi2 = a4i + ∥wi ∥2 (2a2i + ∥wi ∥2 ) ≤ a4i + 2∥wi ∥2 , we obtain E[y 2 ] ≤ E[a4 ] + 2τ . Pointwise, (11)
gives a2i ≥ (1 − a2i )/t1 =⇒ a2i ≥ L = (1 + t1 )−1 , and setting ηi := a2i − |bi |2 /t1 − ∥ui ∥2 /t2 ≥ 0 (so
t2
ηi . Substituting Lemma 8 yields (8).
E[η] = η) gives a2i − ηi ≤ (1 − a2i )/t2 =⇒ a2i ≤ U + 1+t
2
2

2

Exact n-monotonicity. For fixed c ∈ (0, 1) and n ≥ n0 ≥ 6: 1+(n−1)c
≤ 1+(nn00−1)c (Lean
n
n0 −4
n0 −5
n−5
Theorem 22), while n−4
n ≥ n0 and n ≥ n0 (Lean Theorem 23). Thus the left-hand sides
of (7)–(8) are n-independent while both right-hand sides increase with n.
Proof of Theorem 3. On any rational sub-box B = [t1L , t1U ] × [t2L , t2U ] × [wL , wU ] × [ηL , ηU ] ×
[τL , τU ] ⊂ D (after tightening t1L ← max(t1L , t2L ) and t2U ← min(t2U , t1U , 1 − t1L )):
1. Exact box bounds on s0 : From (6), ∂s0 /∂t1 = ((1 + t2 )w + η − 1)/(1 + t1 )2 ≤ 0 (Lean Theorem 20),
∂s0 /∂t2 = −w/(1 + t1 ) ≤ 0, and ∂s0 /∂w = (t1 − t2 )/(1 + t1 ) ≥ 0, ∂s0 /∂η = t1 /(1 + t1 ) ≥ 0. Hence
s0 ∈ [s0L , s0U ] with exact rational endpoints attained at (t1U , t2U , wL , ηL ) and (t1L , t2L , wU , ηU ).
2. Coupled Frobenius lower bound: Since s0L ≥ (1+t1U )−1 ≥ 1/2, s20 +(1−u−s0 )2 is increasing in s0
(Lean Theorem 21), so s20 + s21 + s22 ≥ s20L + minu∈[uL ,uU ] max(0, 1 − s0L − u)2 + max(0, u − τU )2 ,
evaluated exactly over u ∈ [uL , uU ] via its piecewise-quadratic minimizer, yielding an exact
rational upper bound ∆U ≥ ∆norm on B.
2
3. Square-root-free pruning: Inequality (7) is refuted on B whenever gapRd := n−4
n (1 − c ) −
(2uU − u2U ) > 0 and gap2Rd > 4c2 ∆U . For (8), gA is increasing in U (since s0 ≥ L), linear in
L ∈ [Lmin , Lmax ], and a concave quadratic in s0 ∈ [s0L , s0U ] whose exact rational maximum is
evaluated at its vertex or endpoints; similarly for gB , while (3 − s0 )τ − 21 τ 2 ≤ (3 − s0L )τU − 21 τU2
2
(derivative 3 − s0L − τ ≥ 1 > 0). Thus (8) is refuted whenever gapW := n−5
n (1 − c ) − ubW,B > 0
2
2
and gapW > 5c ∆U .
Executing this zero-float exact-Q branch-and-bound in verify jrs all n.py√
(C03--C11) exhausts
D completely for every row in Table 1; strict beating of cJRS (n) and of 1/ 2 at n = 17 is also
proved in Lean Theorem 24. Figure 2 visualizes the resulting thresholds and gains.

4

Exact Qutrit Circulant Upper Bounds and Two-Sided Phase
Map

Proof of Theorem 4. For any (n; a, b) and 0 < ε < 1/3, every vector (10) has unit norm |ak |2 +
|bk |2 + |dk |2 = ( 23 + ε) + 2( 16 − 2ε ) = 1. Setting t1 = t2 = 1−3ε
2 ∈ (0, 1/2) gives t1 + t2 = 1 − 3ε < 1
and exact elliptic margin

 

|bk |2 |dk |2
2
1
2
2
|ak | −
−
=
+ε −
−ε
=ε>0
t1
t2
3
3
1 − 3ε

8


Table 1: Certified exact-Q antidistinguishability thresholds cproved (n) ≤ copt (n) valid across all
dimensions d ≥ 1 (certificates C03--C11). By Theorem 2, every row holds for all n′ ≥ n.
n

cJRS (n)

Exact cproved (n) ∈ Q

Decimal

Gain ∆c(n)

Prior [3]

Exact-Q Boxes

6
7
8
9
10
12
15
17
20
50
100
∞

0.632456
0.645497
0.654654
0.661438
0.666667
0.674200
0.681385
0.684653
0.688247
0.699854
0.703526
0.707107

6327/10000
1297/2000
331/500
84/125
17/25
691/1000
351/500
442/625
713/1000
73/100
92/125
741/1000

0.632700
0.648500
0.662000
0.672000
0.680000
0.691000
0.702000
0.707200
0.713000
0.730000
0.736000
0.741000

+0.000244
+0.003003
+0.007346
+0.010562
+0.013333
+0.016800
+0.020615
+0.022547
+0.024753
+0.030146
+0.032474
+0.033893

open
open
open
open
+0.000226
+0.000452
+0.000622
+0.000660
+0.000685
+0.000570
+0.000432
0

56,897
10,873
16,117
13,131
13,495
7,861
7,525
8,429
10,941
8,075
12,359
10,309

Figure 2: Quantitative√all-d thresholds from Theorem 3. (a) Exact-Q certified cproved (n) crosses
the JRS asymptote 1/ 2 at n = 17 (442/625 = 0.7072) and reaches 0.7410 as n → ∞. (b) Log-log
comparison of ∆c(n) = cproved (n) − cJRS (n) against the prior Gerzon bound [3], illustrating a 59×
gain at n = 10 and an Ω(1) asymptotic separation (+0.03389).
(Lean Theorem 30). By Lemma 5, Zε = ε diag(1, −t1 , −t2 ) certifies strict non-antidistinguishability
for every 0 < ε < 1/3.
At ε = 0, the pairwise inner products depend only on d = (k − j) mod n ∈ {1, . . . , n − 1}:
(n;a,b)

gd := ⟨ψ0

(n;a,b)

(0)|ψd

(0)⟩ =


2 1 ad
+ ωn + ωnbd .
3 6

 Case (6; 1, 4): For d ∈ {1, 3, 5}, ω6d +ω64d = ω6d (1+ω63d ) = ω6d (1−1) = 0, giving |gd |2 = 49 = ( 23 )2 . For
√
√
1
4
d ∈ {2, 4}, ω62 +ω68 = 2ω62 = −1+i 3 (and its conjugate), giving g2 = 3+i6 3 and |g2 |2 = 12
36 = 3 < 9
2
+
(Lean Theorem 26). Continuity as ε → 0 proves copt (6) ≤ 3 .
√
2
1
 Case (8; 1, 3): For d ∈ {1, 3, 5, 7}, ω8d + ω83d = ±i 2, giving |gd |2 = 49 + 36
= 18
36 = 2 . For
1
4
2
6
2
4
12
d ∈ {2, 6}, ω8 + ω8 = i − i = 0, giving |gd | = 9 < 2 . For d = 4, ω8 + ω8 = −2, giving
|g4 |2 = ( 23 − 13 )2 = 19 < 21 (Lean Theorem 28). Continuity as ε → 0+ proves copt (8) ≤ √12 .
 Subset monotonicity for n = 7: If any 7-element subset of a non-antidistinguishable 8-element
ensemble admitted an antidistinguishing POVM {E0 , . . . , E6 }, then {E0 , . . . , E6 , 0} would antidistinguish all 8 states, contradiction. Hence copt (7) ≤ copt (8) ≤ √12 .
√1
Combining copt (8) ≤ √12 with Theorem 3(3) (copt (n) ≥ 442
625 > 2 for all n ≥ 17) confines the crossing
integer n∗ strictly to {9, . . . , 17} (Lean Theorem 31; see Figure 3).

9


Figure 3: Two-sided phase map of quantum antidistinguishability. (a) Certified lower bounds
cproved (n) versus best explicit non-antidistinguishable upper bounds (Z6 at n = √
6, Z8 and its
7-subset at n = 7, 8, real symmetric cone (n − 2)/(n − 1) for n ≥ 9), trapping the 1/ 2 crossing in
n∗ ∈ {9, . . . , 17}. (b) Exact complex overlap orbits gd = 23 + 16 (ωnad + ωnbd ) of the Z6 (1, 4) and Z8
(1, 3) qutrit circulants.
Remark 9 (Exact Quantized Q[i]3 Witnesses). Using the exact Diophantine parameterization
2 −2k 2
2
2
a= m
, r = m2mk
2 +2k 2 (a + 2r = 1 with m = 10000, k = 2247) and Pythagorean unit-circle points
m2 +2k2
(459, 265) for ω6 and (985, 408) for ω8 , certificates C12--C14 construct explicit finite-precision Q[i]3
unit-vector ensembles whose 6×6 real-embedded dual matrices |ψk ⟩⟨ψk |−Z pass exact rational strict
LDL⊤ positivity for every state, achieving maxj̸=k |⟨ψj |ψk ⟩|2 = 0.444625 (n = 6, vs. 4/9 = 0.444444)
and 0.500110 (n = 7, 8, vs. 1/2 = 0.500000).

5

Honest Scope, Verification Architecture, and Open Problems

All artifacts are publicly archived under the MIT license at https://github.com/lluiseriksson/
jrs-antidistinguishability-all-n. To maintain a transparent separation between analytic,
mechanized, and certified-computational proof layers:
1. Purely Analytic (Zero-Computer) Theorems: Lemma 5, Lemma 6, Theorem 1 (complete
all-n classification of JRS Corollary 5.4 via t∗ = 1/3), Theorem 2 (all-d PSD pincer, zero-trace
complement lemma, and n-monotonicity), and Theorem 4 (Z6 and Z8 circulant upper bounds)
are proved completely in prose.
2. Standalone Lean 4.36.0 (lean/JRSAntidistinguishabilityAllN.lean): 32 zero-import constructive theorems compiled with lean -DwarningAsError=true (0 sorry, 0 Classical.choice,
0 Lean.ofReduceBool; 11 axiom-free and 21 using only [propext, Quot.sound]). Lean mechanizes all algebraic, derivative-positivity, single-point separator, fourth-moment, monotonicity,
and circulant-modulus lemmas; analytic steps (SDP strong duality, compactness in Theorem 1,
Schur–Horn majorization, and finite-dimensional matrix rank counts) are proved in Sections 2–3.
3. AST-Pure Zero-Float Exact-Q Verifier (verify jrs all n.py) & Pytest: Passes a selfreferential AST audit (C16: 0 float literals, 0 float() calls, 0 / divisions, 0 ** powers, 0
limit denominator calls) and verifies 16 SHA-256-sealed certificates (C01--C16), backed by 69
adversarial pytest checks (tests/test adversarial.py, including
negative non-refutation tests
√
at n = 5 and at the exact upper bounds 2/3 for n = 6 and 1/ 2 for n = 8).
Open Problems. Three concrete questions remain open for future work:
1. Exact Crossing
√ Integer n∗ ∈ {9, . . . , 17}: Determine the exact smallest integer n∗ at3 which4
copt (n∗ ) > 1/ 2. In particular,
√ does any 9-state non-antidistinguishable ensemble in C or C
achieve maxj̸=k |⟨ψj |ψk ⟩| ≤ 1/ 2?
10


2. Exact Values of copt
√ (6), copt (7), copt (8): Tighten
√ the two-sided brackets copt (6) ∈ [0.6327, 2/3],
copt (7) ∈ [0.6485, 1/ 2], and copt (8) ∈ [0.6620, 1/ 2]. Is the Z6 (1, 4) qutrit circulant value 2/3
optimal for n = 6?
3. True Asymptotic Limit limn→∞ copt (n): Theorem 3 establishes lim inf n→∞ copt (n) ≥ 0.7410,
whereas the real symmetric cone yields copt (n) ≤ n−2
n−1 → 1. Does limn→∞ copt (n) = 1, or does a
dimension-growing sequence of non-antidistinguishable ensembles exist with pairwise overlaps
bounded strictly below 1?

References
[1] S. Bandyopadhyay, R. Jain, J. Oppenheim, and C. Perry, Conclusive exclusion of quantum states,
Phys. Rev. A 89, 022336 (2014).
[2] C. M. Caves, C. A. Fuchs, and R. Schack, Conditions for compatibility of quantum-state
assignments, Phys. Rev. A 66, 062111 (2002).
[3] L. Eriksson, Tightness at n = 5 and breakdown for n ≥ 10 of pairwise overlap bounds for
quantum antidistinguishability, AIRR Record ARR-2026-3MMY4DT0Q88FJRNP (2026), https://
airr.science/papers/ARR-2026-3MMY4DT0Q88FJRNP/.
[4] T. Heinosaari and O. Kerppo, Antidistinguishability of pure quantum states, J. Phys. A: Math.
Theor. 51, 365303 (2018).
[5] N. Johnston, V. Russo, and J. Sikora, Tight bounds for antidistinguishability and circulant sets
of pure quantum states, Quantum 9, 1622 (2025), arXiv:2311.17047.
[6] P. W. H. Lemmens and J. J. Seidel, Equiangular lines, J. Algebra 24, 494–512 (1973).
[7] M. F. Pusey, J. Barrett, and T. Rudolph, On the reality of the quantum state, Nature Physics 8,
475–478 (2012).

11
