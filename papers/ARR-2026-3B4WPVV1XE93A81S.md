# Exact Determination of lambda*_5(2, 1) = 96/125 via K-Coset Transverse Pair-Hit & Cantelli-H(v) Stability at eta_0 = 328/1000, Hesse Non-Embeddability, Projective Tangent-Collision Slices, 2-Parallel-Plane (t, z)-Duals, Breaking 2/(3 q^2) for All q >= 5, and Universal 1/(6 q^2) Breaking Across All q >= 3, d >= 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3B4WPVV1XE93A81S/](https://airr.science/papers/ARR-2026-3B4WPVV1XE93A81S/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3B4WPVV1XE93A81S/ARR-2026-3B4WPVV1XE93A81S-v1.pdf](https://airr.science/papers/ARR-2026-3B4WPVV1XE93A81S/ARR-2026-3B4WPVV1XE93A81S-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3B4WPVV1XE93A81S` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, exact determination, K-coset transverse pair-hit, Hesse configuration non-embeddability, projective tangent-collision slice, 2-parallel-plane dichotomy, Bose-Burton theorem, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.58/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263b4wpvv1xe93a81s.v1](https://n2t.net/ark:/77985/a1arr20263b4wpvv1xe93a81s.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Determination of lambda*_5(2, 1) = 96/125 via K-Coset Transverse Pair-Hit & Cantelli-H(v) Stability at eta_0 = 328/1000, Hesse Non-Embeddability, Projective Tangent-Collision Slices, 2-Parallel-Plane (t, z)-Duals, Breaking 2/(3 q^2) for All q >= 5, and Universal 1/(6 q^2) Breaking Across All q >= 3, d >= 2. AIRR.SCIENCE, ARR-2026-3B4WPVV1XE93A81S (v1). https://airr.science/papers/ARR-2026-3B4WPVV1XE93A81S/

```bibtex
@article{arr_2026_3b4wpvv1xe93a81s,
  author  = {Lluis Eriksson},
  title   = {{Exact Determination of lambda*_5(2, 1) = 96/125 via K-Coset Transverse Pair-Hit & Cantelli-H(v) Stability at eta_0 = 328/1000, Hesse Non-Embeddability, Projective Tangent-Collision Slices, 2-Parallel-Plane (t, z)-Duals, Breaking 2/(3 q^2) for All q >= 5, and Universal 1/(6 q^2) Breaking Across All q >= 3, d >= 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3B4WPVV1XE93A81S (v1)},
  url     = {https://airr.science/papers/ARR-2026-3B4WPVV1XE93A81S/},
}
```

## Abstract

For a prime power q = p^e >= 3 and integers n >= d >= 1, let lambda*_q(d, 1) be the asymptotic maximum fraction of d-dimensional affine subspaces in F_q^n intersecting a subset A in a single point, with codimension-d subspace benchmark c_q(d, 0) = prod_{i=1}^d (1 - q^{-i}). Prior work established exactness for all prime powers q >= 7, leaving only {3, 4, 5} open. We settle (q, d) = (5, 2) completely and exactly and advance every remaining {4, 5} regime via four elementary mechanisms: (1) Combining the exact sharp constant C_5 = 5/8 with a K = 4 transverse pair-hit indicator identity plus non-transverse H(v) bound on a 25-step rational grid (eliminating c = d + 1) and a 1D-mu Cantelli + H(v) bound on a 20-step rational grid (eliminating s > 568/1000 at c = d) lifts global finite-n stability on F_5^n across all d >= 2 to eta_0 = 328/1000 with zero 5^{-n} error. (2) A Projective Tangent-Collision Slice Theorem cuts s0_slice(5, 5, 4, r=3, d0=2) from 72/155 to 51/155 (-29.2%) and lifts drop_free(5, 8, 2) to 34/155 (+21.4%). (3) The universal commutative-ring identity 4 Q(a,x,y) = (2ay + (a+1)x - 2a)^2 + 3((a-1)x)^2 forbids incidence-preserving AG(2, 3) embeddings in AG(2, K) whenever char(K) != 2 and -3 not in K^2 (in particular AG(2, 5)), and pigeonhole rules out (n_0, n_4) = (0, 1), forcing N_1(S) <= 16 for every line-free 9-set in AG(2, 5) (+11.8% lift at (5, 9, 2)). (4) A 2-Parallel-Plane Dichotomy in AG(3, q) combines boosted Greedy-Matching JBS with exhaustive 1-line linear (t, z)-duals across all 5 + 4 = 9 splits, proving N_1 <= 80 at (5, 10) (+29.4% lift) and N_1 <= 40 < 122/3 at (4, 8) (+42.6% lift). (5) Multi-piece PZ-weighted concave quadratic duals establish lambda*_5(2, 1) = c_5(2, 0) = 96/125 (EXACT, settling d = 2 for ALL prime powers q >= 5, 46/48 in [3, 151] leaving only {3, 4} open at d = 2), sup_{d>=3} lambda*_5(d, 1) <= 4/5 - 2/(3*25) = 58/75 (breaking 2/(3 q^2) for ALL q >= 5, d >= 2), lambda*_4(2, 1) <= 3/4 - 1/(6*16) = 71/96 (upgrading the zero-exception universal bound across ALL q >= 3, d >= 2 to 1/(6 q^2)), and sup_{d>=3} lambda*_4(d, 1) <= 3/4 - 19/(80*16) = 941/1280. Verified by 20 zero-dependency Lean 4.31.0 theorems (8 zero-axiom + 12 [propext, Quot.sound], 0 sorry, 0 Classical.choice, 0 hardcoded tables) and dual AST-audited zero-float stdlib Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-3B4WPVV1XE93A81S v1 [Combinatorics] 7 Dec 2026

96
Exact Determination of λ∗5 (2, 1) = 125
via K-Coset
Transverse Pair-Hit & Cantelli–H(v) Stability at
328
η0 = 1000
, Hesse Non-Embeddability, Projective
Tangent-Collision Slices, 2-Parallel-Plane (t, z)-Duals,
Breaking 3q22 for All q ≥ 5, and Universal 6q12 Breaking
Across All q ≥ 3, d ≥ 2
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
For a prime power q = pe ≥ 3 and integers n ≥ d ≥ 1, let λ∗q (n, d, 1, A) denote the
fraction of affine d-flats F ⊆ Fnq with |F ∩ A| = 1, with asymptotic maximum λ∗q (d, 1) :=
Qd
limn→∞ maxA⊆Fnq λ∗q (n, d, 1, A) and codimension-d subspace benchmark cq (d, 0) := i=1 (1 −
q −i ). Prior work [12, 13] established exactness λ∗q (d, 1) = cq (d, 0) for all prime powers q ≥ 7
and all d ≥ 2, while on the remaining frontier q ∈ {4, 5} the sharpest bounds stood at 7q42
13
1
(q = 5, d = 2), 24q
2 (q = 5, d ≥ 3), 7q 2 (q = 4, d = 2, the prior universal bound across all
3
q ≥ 3, d ≥ 2), and 13q2 (q = 4, d ≥ 3). In this paper we settle (q, d) = (5, 2) completely and
exactly and advance every remaining {4, 5} regime through four elementary mechanisms:
328
(all d ≥ 2, zero 5−n error): Combining
(1) Global finite-n stability on Fn5 lifted to η0 = 1000
5
the sharp spectral constant C5 = 8 [13] with (a) a K-coset transverse pair-hit identity
P
1
5d −1
1[X = 1] ≤ X − K−1
i̸=j Xi Xj (K = 4, exact transverse pair probability 5(5d+1 −1) >
r− M
24
625 ) paired with a non-transverse H(v) union bound (≤
5 ) on a 25-step rational grid

to eliminate c = d + 1, and (b) a 1-dimensional µ-parameterized Cantelli + H(v) bound
on a 20-step rational grid to eliminate the upper 3-bucket branch at c = d, lifts global
3
328
finite-n stability on Fn5 from η0 = 10
to η0 = 1000
.
(2) Projective Tangent-Collision Slice Theorem (∀q, d ≥ 2): Second-order Bonferroni over r′
off-plane points using the exact tangent-multiplicity cap Mtan = min(q+1, max(mℓ , q−1))
51
72
to 155
(−29.2%) and
cuts the planar slice contribution at (5, 5, 4, r = 3, d0 = 2) from 155
34
28
lifts dropfree (5, 8, 2) from 155 to 155 (+21.4%).
(3) Hesse non-embeddability (AG(2, 3) ̸,→ AG(2, K) when char(K) ̸= 2 and −3 ∈
/ K 2 ) and
pigeonhole n4 = 1 obstruction: The universal ring identity 4Q(a, x, y) = (2ay + (a + 1)x −
2a)2 + 3((a − 1)x)2 rules out any incidence-preserving embedding AG(2, 3) ,→ AG(2, 5)
(−3 ≡ 2 ∈
/ F25 ), while pigeonhole eliminates n0 = 0, n4 = 1, forcing N1 (S) ≤ 16 for every
34
38
line-free 9-set in AG(2, 5) and lifting dropfree (5, 9, 2) from 155
to 155
(+11.8%).
(4) 2-Parallel-Plane Dichotomy and exhaustive linear (t, z)-duals in AG(3, q): Non-2-plane
sets satisfy ≤ q − 3 empty planes per parallel class (lifting Greedy-Matching JBS to
61
N0 ≥ 5, p1 ≤ 16
31 at (5, 10) and N0 ≥ 3, p1 ≤ 126 at (4, 8)), while 2-parallel-plane sets are
bounded across all 5+4 = 9 splits by 1-line linear (t, z)-duals using only n1 +3n0 ≤ B(q, k),
proving N1 ≤ 80 at (5, 10) and N1 ≤ 40 < 122
3 at (4, 8) and lifting dropfree (5, 10, 2) by
34
44
47
67
+29.4% ( 155
→ 155
) and dropfree (4, 8, 2) by +42.6% ( 252
→ 252
).

1


(5) Exact determination of (q, d) = (5, 2), breaking 3q22 for all q ≥ 5, and universal 6q12 across
all q ≥ 3, d ≥ 2: Multi-piece PZ-weighted concave quadratic duals prove
96
,
125
71
1
3
=
λ∗4 (2, 1) ≤ −
,
4 6 · 42
96

58
4
2
=
−
,
2
5
3
·
5
75
d≥3
941
19
3
=
sup λ∗4 (d, 1) ≤ −
.
2
4
80
·
4
1280
d≥3

λ∗5 (2, 1) = c5 (2, 0) =

sup λ∗5 (d, 1) ≤

Consequently, exactness at d = 2 is now settled for all prime powers q ≥ 5 (46 of 48 prime
powers in [3, 151], leaving only {3, 4} open at d = 2), the 3q22 barrier is broken across all
q ≥ 5, d ≥ 2, and the zero-exception universal bound across all q ≥ 3, d ≥ 2 rises from 7q12
to 6q12 .
All 20 formally audited theorems in Table 3—covering all algebraic ring identities, the 25-step
and 20-step rational stability grids, the polymorphic Hesse cyclotomic identity, all 9 linear
(t, z)-duals, the kernel-computed dropC53 engine (0 hardcoded tables), all four multi-piece
dual certificates, and the 46/48 d = 2 census—are verified in zero-dependency Lean 4.31.0
(0 sorry, 0 warnings, 0 Classical.choice), while the finite-geometry and probabilistic
reductions of Theorems 1–3 are proved in the text; all computations are cross-checked by dual
AST-audited zero-float stdlib Python verifiers.

1

Introduction and Main Results

For a prime power q = pe ≥ 3 and integers n ≥ d ≥ 1, let Aff q (n, d) denote the family of
d-dimensional affine subspaces (d-flats) of Fnq . For A ⊆ Fnq , define
λ∗q (n, d, 1, A) :=

{F ∈ Aff q (n, d) : |F ∩ A| = 1}
,
|Aff q (n, d)|

λ∗q (d, 1) := lim maxn λ∗q (n, d, 1, A).
n→∞ A⊆Fq

A codimension-d affine subspace V ⊆ Fnq achieves λ∗q (n, d, 1, V ) = p1 (n, d), where
d
Y

cq (d, 0)
1 − q −i
−→ cq (d, 0) :=
−(n−j)
)
j=0 (1 − q
i=1

p1 (n, d) := Qd−1

(n → ∞).

The Bose–Burton theorem [1] yields λ∗q (d, 1) ≤ 1 − 1q , while cq (2, 0) = 1 − 1q − q−1
sits q−1
below
q3
q3
1
4
4
96
1 − q (in particular, c5 (2, 0) = 5 − 125 = 125 ).
A series of recent papers [4, 5, 6, 7, 8, 9, 10, 11, 12, 13] established exactness λ∗q (d, 1) = cq (d, 0)
for all prime powers q ≥ 7 and all d ≥ 2 (45 of the 48 prime powers in [3, 151]), leaving only
809
q ∈ {3, 4, 5} open. For q = 3, the ternary bound λ∗3 (d, 1) ≤ 1250
= 0.6472 [3] already lies more
1
5
3
222
2
than 6·32 below 3 . In [13], the exact sharp constant C5 = 8 , η0 = 10
stability on Fn5 , η0 = 1000
n
stability on F4 , Fano non-embeddability at (5, 7), and non-planar Greedy-Matching JBS pushed
13
q = 5, d = 2 to 71.4% of the exact gap ( 7q42 ), broke the 2q12 half-barrier for all q ≥ 5, d ≥ 2 ( 24q
2 ),
1
and lifted the zero-exception universal bound for all q ≥ 3, d ≥ 2 to 7q2 .
In this paper we close the remaining 28.6% gap at (q, d) = (5, 2) completely—obtaining
96
the exact value λ∗5 (2, 1) = c5 (2, 0) = 125
—and simultaneously break the 3q22 barrier across all
q ≥ 5, d ≥ 2 and lift the zero-exception universal bound across all q ≥ 3, d ≥ 2 to 6q12 .

1.1

Statements of the Main Theorems

For nonempty A ⊆ Fnq of density α := |A|/q n , define the ordered non-full pair set B := {(x, y) ∈
A2 : x ̸= y, ℓ(x, y) ̸⊆ A} (where ℓ(x, y) := {(1 − t)x + ty : t ∈ Fq }), the line measure µline (A) :=
|{L ∈ Aff q (n, 1) : L ⊆ A}|/|Aff q (n, 1)|, and for v ∈ Fnq the translation overlap
ptr (v) :=

|G(v)|
,
|A|

G(v) := {x ∈ A : x + v ∈ A},
2

H(v) := A \ G(v).


By [6, Lemma 1(i)], µline (A) ≥ (1−η0 )α2 implies |B| ≤ η0 |A|2 with zero q −n error. For 0 < η̃ < 14 ,
√

set r± (η̃) := 1± 21−4η̃ .
328
Theorem 1 (Global Finite-n Stability on Fn5 at η0 = 1000
for All d ≥ 2). Let n ≥ d ≥ 2 and let
328
672 2
n
∗
A ⊆ F5 be nonempty with λ5 (n, d, 1, A) ≥ p1 (n, d) and µline (A) ≥ 1000
α (i.e., η0 = 1000
). Set
5
41
2
n
η̃ := 8 η0 = 200 < 9 and W := {v ∈ F5 : ptr (v) ≥ r+ (η̃)}. Then:

(i) W is an exact F5 -vector subspace of codimension c = d (wrong codimensions c < d, c = d+1,
and c ≥ d + 2 are ruled out with zero 5−n error via Markov on F ∩ V , K = 4 transverse
1
respectively).
pair-hit + non-transverse H(v) on a 25-step rational grid, and 25σ
0
232
(ii) Its dominant coset V = x1 + W satisfies s := |A \ V |/|A| < 1000
(the upper 3-bucket
568
branch s > 1000 is eliminated on a 20-step 1D-µ rational grid combining pairwise-independent
7603
transverse Cantelli with the non-transverse H(v) bound and ptrans (n, d) ≥ c5 (d, 0) > 10000
).
504
7809
(iii) Consequently ∆1 (A, V ) := |A△V |/|V | < 1000
< 10000
<
∗
codimension-d affine subspace with λ5 (n, d, 1, A) = p1 (n, d).

3
2 (2c5 (∞, 0) − 1),

so A is a

Theorem 2 (Projective Tangent-Collision Slices, Hesse Non-Embeddability, and 2-Parallel-Plane
(t, z)-Duals).
(i) (Projective Tangent-Collision Slice Theorem) Let q ≥ 3, d0 ≥ 2, and let S ⊆ AG(d0 + 1, q)
be a non-planar k-subset with maximum collinearity m ≤ q − 1, meeting a 2-plane Π0 in
S0 := S ∩ Π0 of size mℓ ≥ m + 1, with R := S \ Π0 of size r := k − mℓ ≥ 1. Let T1 be the
set of N1 (S0 ) tangent lines of S0 in Π0 , and set Mtan := min(q + 1, max(mℓ , q − 1)). Then
every point of the projective closure Π0 lies on at most Mtan closures T (T ∈ T1 ), and the
fraction s0_slice of d0 -flats H ⊆ AG(d0 + 1, q) with H ̸⊇ Π0 , |H ∩ S0 | = 1, and H ∩ R = ∅
satisfies, for every r′ ∈ {1, . . . , min(r, q)},


′

N1 (S0 )(q − r′ ) + r2 Mtan (q − 1)





q(q 3 − 1)


h


q−1
s0_slice ≤
d0 −1 − r ′ q d0 −2 + r′ q d0 −3
N
(S
)
q

1
0

2
d
+1

q(q 0 − 1)

i

′



+ r Mtan (q d0 −2 − q d0 −3 )
2

(d0 = 2),
(1)
(d0 ≥ 3).

72
51
In particular, at (q, mℓ , m, r, d0 ) = (5, 5, 4, 3, 2) this cuts s0_slice from 155
to 155
(−29.2%)
28
34
and lifts dropfree (5, 8, 2) from 155 to 155 (+21.4%).

(ii) (Hesse non-embeddability and pigeonhole n4 = 1 obstruction) Let K be any field with
char(K) ̸= 2 and −3 ∈
/ K 2 (equivalently char(K) ∈
/ {2, 3} and −3 ∈
/ (K ∗ )2 ; in partic2
ular K = F5 , where −3 ≡ 2 ∈
/ F5 , or K = R). Then AG(2, 3) does not embed as an
incidence-preserving (non-degenerate, collinearity- and non-collinearity-preserving) 9-subset
of AG(2, K): any affine-frame realization forces Q(a, x, y) = 0 with (a − 1)x ̸= 0, contradicting the universal commutative-ring identity
4 Q(a, x, y) = 2ay + (a + 1)x − 2a

2

2

+ 3 (a − 1)x .

(2)

Combined with the incidence identity n1 + 3n0 + n4 = 18 and a pigeonhole obstruction
forbidding (n0 , n4 ) = (0, 1), every line-free 9-subset S ⊆ AG(2, 5) satisfies N1 (S) ≤ 16,
34
38
lifting dropfree (5, 9, 2) from 155
to 155
(+11.8%).
(iii) (2-Parallel-Plane Dichotomy and exhaustive linear (t, z)-duals in AG(3, q)) Let S ⊆ AG(3, q)
be a non-planar line-free 2q-subset for q ∈ {4, 5}. Either S is not contained in any union
of two parallel 2-planes—in which case every parallel class contains at most q − 3 empty
61
planes, forcing N0 ≥ 5, p1 ≤ 16
31 at (5, 10) and N0 ≥ 3, p1 ≤ 126 at (4, 8) via Greedy-Matching
3


Cycle 53: Exact Determination ¸5¤ (2; 1) = 96=125, Universal©1=(6qª 2 ) Bound, and 2=(3q 2 ) for All q ¸ 5

(a) n5 stability at ´0 = 328=1000 (d ¸ 2)

(b) Exact (5; 2) settlement & 4; 5 surges

1.2

cq (d0 ; 0) exact gap

Cycle 52 (prior)

Cycle 53 (EXACT)
Cycle 53 (new bound)

0.200

´

0.8

0.8

0.3
0.2
0.1

2=3

2=3

0.6

0.4

0.075

2.0

2.5

19=80

0.2

3.0

3.5

4.0

Coset mass ratio ¹ = jAj=jWj or M = jAj=jWj

0.125

1=6

q=4
d=2

1=19

0.050

0.000
q=5
d¸3

1=12

0.025

0.0
q=5
d=2

1=6

1=7

1=9

0.100

0.4

c5lb = 0:7603
c = d: Cantelli + H(v)
c = d + 1: K = 4 pair-hit
c = d + 1: non-trans H(v)

0.175
0.150

EXACT!

³

0.5

2

Upper bound on Pr[jF \ Aj = 1]

0.6

4=5

Universal constant c in q ¡q 1 ¡ qc

Normalized gap q 2 q ¡q 1 ¡ ¸q¤ (d; 1)

1.0

0.7

(c) Zero-exception universal bound (8q ¸ 3)

d = 2 Exactness Census [3; 151]:
² Settled: 46=48 (©8q ¸ª5)
² Open at d = 2: 3; 4 only
² 8q ¸ 5; d ¸ 2: 2=(3q 2 )

q=4
d¸3

C48

C49

C50

C52

Verified AIRR release cycle

C53

328
Figure 1: Summary of Cycle 53 breakthroughs: (a) global finite-n stability on Fn5 at η0 = 1000
(d ≥ 2), showing the c = d Cantelli+H(v) bound, c = d + 1 K = 4 pair-hit bound, and
c = d + 1 non-transverse H(v) bound all strictly below clb
5 = 0.7603; (b) Cycle 52 to Cycle 53
frontier surge, with (q, d) = (5, 2) reaching 100% exactness ( 45 normalized gap); (c) zero-exception
1
1
universal constant progression 19
→ 12
→ 19 → 17 → 16 across all q ≥ 3, d ≥ 2, alongside the 46/48
d = 2 exactness census in [3, 151].

JBS—or S = S1 ∪ S2 ⊆ Π1 ∪ Π2 for two parallel 2-planes Π1 ∥ Π2 , in which case explicit
80
1-line linear (t, z)-duals across all splits (k1 , k2 ) prove N1 (S) ≤ 80 at (5, 10) (p1 ≤ 155
= 16
31 )
122
40
61
and N1 (S) ≤ 40 < 3 at (4, 8) (p1 ≤ 84 < 126 ). Consequently dropfree (5, 10, 2) rises from
34
44
47
67
155 to 155 (+29.4%) and dropfree (4, 8, 2) rises from 252 to 252 (+42.6%).
Theorem 3 (Exactness for (q, d) = (5, 2), Universal 6q12 Across All q ≥ 3, d ≥ 2, and 3q22 for All
328
222
q ≥ 5). Combining Theorem 1 (η0 = 1000
on Fn5 , all d ≥ 2), the η0 = 1000
stability theorem on
n
F4 [13], and Theorem 2 with multi-piece PZ-weighted concave quadratic duals establishes:
4
4
96
−
=
2
5 5·5
125
4
2
58
∗
sup λ5 (d, 1) ≤ −
=
,
5 3 · 52
75
d≥3
1
71
3
=
,
λ∗4 (2, 1) ≤ −
2
4 6·4
96
3
19
941
sup λ∗4 (d, 1) ≤ −
=
.
2
4 80 · 4
1280
d≥3
λ∗5 (2, 1) = c5 (2, 0) =

(EXACT!),

(3)
(4)
(5)
(6)

Consequently:
(a) (Exactness at d = 2 for all q ≥ 5) λ∗q (2, 1) = cq (2, 0) = (1 − q −1 )(1 − q −2 ) holds for every
prime power q ≥ 5 (46 of the 48 prime powers in [3, 151], leaving only q ∈ {3, 4} open at
d = 2).
(b) ( 3q22 barrier broken for all q ≥ 5, d ≥ 2) Every prime power q ≥ 5 and every d ≥ 2 obeys
λ∗q (d, 1) ≤ 1 − 1q − 3q22 .
(c) (Zero-exception universal 6q12 bound) Every prime power q ≥ 3 and every d ≥ 2 obeys
λ∗q (d, 1) ≤ 1 −

1
1
−
,
q 6q 2

19
and every prime power q ≥ 4 and d ≥ 3 obeys λ∗q (d, 1) ≤ 1 − 1q − 80q
2.

4


328
Proof of Theorem 1: Global Finite-n Stability on Fn5 at η0 = 1000

2

672 2
Let n ≥ d ≥ 2 and let A ⊆ Fn5 satisfy λ∗5 (n, d, 1, A) ≥ p1 (n, d) and µline (A) ≥ 1000
α . By [6,
328
2
Lemma 1(i)], |B| ≤ η0 |A| with η0 = 1000 . Applying the exact sharp constant C5 = 58 [13,
Theorem 1(A)], every v ∈ Fn5 \ {0} obeys

41
2
5 328
·
=
< .
8 1000
200
9
√
1± 9/50
Hence every v ∈ Fn5 lies in [0, r− ] ∪ [r+ , 1] where r± := r± (η̃) =
. Using the exact rational
2
9
4242
discriminant lower bound disclb := 10000
(disc2lb = 0.17994564 < 0.18 = 50
), we obtain
ptr (v) 1 − ptr (v) ≤ η̃ :=


lb
r+ > r+
:=

7121
,
10000

ub
r− < r−
:=

2879
,
10000

ub
lb
2r−
< r+
.

Because ptr (v1 + v2 ) ≥ ptr (v1 ) + ptr (v2 ) − 1 and 2r+ − 1 = 9/50 > r− , the set W := {v ∈ Fn5 :
ptr (v) ≥ r+ } is closed under addition and inversion, hence is an exact F5 -vector subspace of Fn5
(since 5 is prime).
p

2.1

Additive Energy, Dominant Coset Density, and Wrong-Codimension Elimination

Let C1 , C2 , . . . , Cm be the W -cosets meeting A, and set Ai := A ∩ Ci , ordered by a1 ≥ a2 ≥ · · · ≥
am > 0 where ai := |Ai |, with coset weights wi := ai /|A|, densities ρi := ai /|W | ∈ (0, 1], and total
P
coset mass M := |A|/|W | = m
i=1 ρi . By the standard additive-energy lower bound [12, Eq. (3)],
m
X

a2i = |A|

i=1

ptr (v) ≥ σ0 |A|2 ,

σ0 ≥ σ0lb :=

v∈W

ub
(1 − η0 )2 − r−
2298
>
,
ub
10000
1 − r−

Since i ρ2i ≤ i ρi = M , we immediately have M ≤ 1/σ0lb < Mmax :=
109
1 P
v∈W ptr (v) ≥
25 = 4.36. Moreover, averaging ptr (v) over v ∈ W yields maxi ρi = ρ1 ≥ |W |
7603
lb
lb
r+ > r+ (see [13, Section 2.2]). Also p1 (n, d) > c5 (∞, 0) > c5 := 10000 for all n ≥ d ≥ 1.
Let c := codim(W ) (|W | = 5n−c ). We rule out every c ̸= d with zero 5−n error:
so

2
lb
2
i=1 ρi ≥ σ0 M .

X

Pm

P

P

lb ) and V
• Case c < d: Let V = C1 = x1 + W be the dominant coset (ρ1 > r+
out := V \ A
ub
(|Vout |/|V | = 1 − ρ1 < r− ). For a uniform d-flat F ∈ Aff 5 (n, d): if F ∩ V ̸= ∅ then
dim(F ∩ V ) ≥ d − c ≥ 1, so |F ∩ V | ≥ 5, and |F ∩ A| = 1 forces |F ∩ Vout | ≥ 45 |F ∩ V |; by
ub .
Markov on F ∩V (uniform on V conditioned on F ∩V ̸= ∅), P[|F ∩A| = 1 | F ∩V ̸= ∅] ≤ 54 r−
Meanwhile, if c = 0 then F ∩ V ̸= ∅ always; if 1 ≤ c < d, then F ∩ V = ∅ forces π(dir(F )) to
c
lie inside one of the 5 4−1 hyperplanes H ⊂ Fc5 , i.e., dir(F ) ⊆ π −1 (H), which has exact finite-n
Q
5n−1 −5i
−d per hyperplane. By the union bound,
probability d−1
i=0 5n −5i < 5

P[F ∩ V = ∅] <

5c − 1
5d−1
1
<
=
.
4 · 5d
4 · 5d
20

1
ub = 3279 < clb (Lean 4 Theorem 6).
Hence P[|F ∩ A| = 1] ≤ 20
+ 54 r−
5
8000
M
M
1
• Case c ≥ d + 2: By Markov on X = |F ∩ A|, P[X = 1] ≤ E[X] = 5|A|
n−d = 5c−d ≤ 25 ≤ 25σ lb <
0

0.175 < clb
5 .

• Case c = d + 1 (K = 4 Transverse Pair-Hit + Non-Transverse H(v)): Partition Aff 5 (n, d)
into transverse d-flats (dir(F ) ∩ W = {0}) and non-transverse d-flats (dir(F ) ∩ W ̸= {0}).

5


(a) Non-transverse d-flats: Fix any d-subspace U with U ∩W ̸= {0}, and pick v ∈ U ∩W \{0}.
If a translate F = x+U satisfies |F ∩A| = 1 with unique point a ∈ F ∩A, then a+v ∈ F \A,
so a ∈ H(v). Because each point a ∈ Fn5 lies in exactly 1 of the 5n−d parallel translates of
U,
P |F ∩ A| = 1 | dir(F ) = U


≤

ub M
r−
|A|
|H(v)|
max
=
(1
−
p
(v))
≤
< 0.2511 < clb
tr
5 .
5n−d
5|W |
5

(b) Transverse d-flats: For every transverse d-flat F , the quotient map π : Fn5 → Fn5 /W ∼
= F5d+1
maps F bijectively onto an affine hyperplane π(F ) ⊂ Fd+1
every coset intersection
5 . Hence
P
Xi := |F ∩ Ai | takes values strictly in {0, 1}. Set K := 4, S := K
i=1 Xi ∈ {0, . . . , K}, and
P
R := i>K Xi ≥ 0 (so X = S + R). We have the exact deterministic indicator inequality
(Lean 4 Theorem 5):
1[X = 1] ≤ X −

X
1
S(S − 1)
= X−
Xi Xj .
K −1
K − 1 1≤i̸=j≤K

(7)

(Indeed, if S ∈ {0, 1} then S(S − 1) = 0 and 1[X = 1] ≤ X; if 2 ≤ S ≤ K then 1[X =
K−S
1] = 0 and X − S(S−1)
K−1 ≥ S K−1 ≥ 0.) Over a uniformly random transverse d-flat F , π(F )
1
is a uniform affine hyperplane of Fd+1
5 : it contains a fixed coset yi with probability 5 and
d
5 −1
. Conditioned on π(F ) = H ∋ yi , yj ,
two distinct cosets yi ̸= yj with probability 51 · 5d+1
−1
n
a transverse lift φ : H → F5 with π ◦ φ = idH assigns (φ(yi ), φ(yj )) uniformly and
independently across Ci × Cj (extending {yj − yi } to a basis of dir(H)). Therefore, with
d −1
24
zero 5−n error for all n ≥ d + 1 and d ≥ 2 (using 5d+1 ≥ 125 > 101 ⇐⇒ 5(55d+1
> 625
,
−1)
Lean 4 Theorem 5):
E[X | trans] =

M
,
5

E[Xi Xj | trans] =

5d − 1
24
ρi ρj >
ρi ρj
d+1
5(5
− 1)
625

(i ̸= j).

19
19 109
lb
≤ M
If M ≤ Mlo := 19
5 = 3.80, then P[X = 1 | trans]P
5 ≤ 25 = 0.76 < c5 . If M ∈ [ 5 , 25 ],
4
then M > 3 and ρi ≤ 1 force m ≥ 4; set S4 := i=1 ρi ∈ (0, min(4, M )]. Since ρi ≤ 1 for
i ≤ 4 and ρi ≤ ρ4 ≤ S44 for i > 4, additive energy gives

σ0lb M 2 ≤

X
i≥1

while

ρ2i ≤ S4 +


S4
M − S4 
(M − S4 ) = S4 1 +
,
4
4

P4
2
2
i=1 ρi ≥ S4 (S4 − 1). Taking expectation of (7) yields
1≤i̸=j≤4 ρi ρj = S4 −

P

P[X = 1 | trans] ≤

M
8
−
S4 (S4 − 1).
5
625

109
Partitioning [ 19
5 , 25 ] into 25 uniform rational subintervals [mA , mB ], on each subinterval
the function gmB (S) := S(1 + mB4−S ) is strictly increasing on [0, min(4, mB )] (since 2 +
mB
lb 2
2 ≥ min(4, mB )), so any rational slb ∈ (1, min(4, mB )] with gmB (slb ) < σ0 mA (note
lb
2
that when mB ≤ 4, σ0 mA < mB = gmB (mB ) automatically enforces slb < mB ) forces
8
S4 > slb and m5B − 625
slb (slb − 1) < clb
5 . All 25 steps are certified in exact rational
arithmetic (Lean 4 Theorem 6). Taking the convex combination over transverse and nontransverse d-flats gives λ∗5 (n, d, 1, A) ≤ max(trans, non-trans) < clb
5 , eliminating c = d + 1.

2.2

Exact Codimension c = d: 1D-µ Cantelli–H(v) Elimination and L1 Stability

Now codim(W ) = d, so |W | = 5n−d and µ := |A|/|W | = M ∈ [ρ1 , 1/σ0lb ]. Let s := |A \ V |/|A| =
1−w1 . By the 3-bucket coset balance inequality on Fn5 [13, Section 2.2], q5 (s) := 52 s2 −2s+η0 ≥ 0.
232
568
232
568
Since q5 ( 1000
) < 0 and q5 ( 1000
) < 0 (Lean 4 Theorem 7), either s < 1000
or s > 1000
.
568
432
lb
Suppose for contradiction that s > shi := 1000 , so w1 = 1 − s < 1000 and hence µ = wρ11 >
rlb

+
µmin := 432/1000
> 1.648. Partition Aff 5 (n, d) into transverse and non-transverse d-flats:

6


(1) Exact transverse fraction: Counting ordered bases (u1 , . . . , ud ) of dir(F ) transverse to W
(codim(W ) = d) gives, for every finite n ≥ d,
ptrans (n, d) =

d−1
Y

d
d−1
Y
Y 1 − 5−(d−i)
5n − 5n−d+i
≥
(1 − 5−k ) = c5 (d, 0) > clb
=
5 .
n − 5i
−(n−i)
5
1
−
5
i=0
i=0
k=1

(2) Transverse 1D-µ Cantelli bound: Every transverse d-flat meets every W -coset Ci in exactly
1 point, with pairwise independent uniform intersections across Ci × Cj (i ̸= j). Therefore
P
P
X = i Xi satisfies E[X | trans] = i ρi = µ > 1 and
Var(X | trans) =

X

ρi (1 − ρi ) = µ −

i

X

ρ2i ≤ µ − σ0lb µ2 .

i

By Cantelli’s inequality applied to Y := µ − X,
v(µ)
,
v(µ) + (µ − 1)2

P[X = 1 | trans] ≤ P[X ≤ 1 | trans] ≤

v(µ) := µ − σ0lb µ2 ≥ 0.

(3) Non-transverse H(v) bound: Exactly as in c = d + 1, for every direction U with U ∩ W ̸= {0}

ub µ).
picking v ∈ U ∩ W \ {0} yields P[X = 1 | dir(F ) = U ] ≤ min 1, |H(v)|
≤ min(1, r−
5n−d
Since ptrans (n, d) > clb
· cant(µ) + (1 − ptrans ) · nt(µ) is bounded
5 , the convex combination ptrans

lb
lb
above by max cant(µ), c5 cant(µ) + (1 − c5 )nt(µ) . Partitioning [µmin , Mmax ] into 20 uniform
rational subintervals [uA , uB ] and bounding v(µ) by the exact concave maximum over [uA , uB ]
lb
(endpoints plus vertex 2σ1lb when interior), both cant and clb
5 cant + (1 − c5 )nt are strictly below
0

∗
lb
clb
5 on all 20 subintervals (Lean 4 Theorem 7), contradicting λ5 (n, d, 1, A) ≥ p1 (n, d) > c5 .
232
ub
Thus s < slo := 1000 , giving

1 − 2s
|V \ A| + |A \ V |
= 1 − ρ1
|V |
1−s
7121 536
482893
504
3
<1−
·
=
<
< (2clb
− 1).
10000 768
960000
1000
2 5

∆1 (A, V ) =

By the local L1 stability theorem [4, Theorem 2], A must be a codimension-d affine subspace with
λ∗5 (n, d, 1, A) = p1 (n, d).

3

Proof of Theorem 2: Three Pure-Algebraic Non-Line Cliff Engines

3.1

Proof of Theorem 2(i): Projective Tangent-Collision Slice Theorem

Let S0 = S ∩ Π0 (|S0 | = mℓ ≥ m + 1) have tangent line family T1 (|T1 | = N1 (S0 )) inside the
2-plane Π0 , and let R = S \ Π0 (|R| = r ≥ 1). We first bound the number of projective tangent
closures T (T ∈ T1 ) passing through any point p ∈ Π0 :
• If p ∈ S0 : each line in Π0 through p contains at most m − 1 points of S0 \ {p}. Since
|S0 \ {p}| = mℓ − 1 ≥ m > m − 1, at least 2 lines through p in Π0 are secants of S0 , leaving
at most (q + 1) − 2 = q − 1 tangents of T1 through p.
• If p ∈ Π0 \ S0 : distinct tangents T, T ′ ∈ T1 through p meet S0 in disjoint singletons, so at
most min(q + 1, |S0 |) = min(q + 1, mℓ ) tangents of T1 pass through p.
In all cases, every p ∈ Π0 lies on at most Mtan := min(q + 1, max(mℓ , q − 1)) closures T .
Fix any r′ ∈ {1, . . . , min(r, q)} and pick R′ ⊆ R with |R′ | = r′ . For each T ∈ T1 , let H(T ) be
the family of affine d0 -flats H ⊆ AG(d0 + 1, q) satisfying H ∩ Π0 = T :
7


• When d0 = 2: |H(T )| = q (the q planes through T other than Π0 ). Each x ∈ R′ lies in a
unique Hx = span(T, x) ∈ H(T ), and Hx = Hy (x ̸= y ∈ R′ ) if and only if the projective
intersection point pxy := xy ∩ Π0 lies on T . By second-order Bonferroni on {Hx : x ∈ R′ },
P
the number of planes in H(T ) avoiding R′ is at most q − r′ + {x,y}⊆R′ 1[pxy ∈ T ]. Summing
′

over T ∈ T1 and applying the cap Mtan to each pxy yields at most N1 (S0 )(q − r′ ) + r2 Mtan


3

−1)
surviving 2-flats out of q(qq−1
.
d0 −1

d0

−1
• When d0 ≥ 3: Quotienting by dir(T ), |H(T )| = q q−1
− q q−1−1 = q d0 −1 . Each x ∈ R′
lies in exactly q d0 −2 hyperplanes of H(T ). For each pair {x, y} ⊆ R′ , if xy ∩ T ̸= ∅ then
span(T, x, y) = span(T, x) lies in q d0 −2 hyperplanes of H(T ); if xy ∩ Π0 is a point of Π0 \ T
then span(T, x, y) ⊇ Π0 lies in 0 hyperplanes of H(T ); and if xy is skew to Π0 then span(T, x, y)
has dimension 3 and meets Π0 in T , hence lies in q d0 −3 hyperplanes of H(T ). Thus every pair
{x, y} lies in at most q d0 −3 + (q d0 −2 − q d0 −3 )1[xy ∩ T ̸= ∅] hyperplanes of H(T ). Second-order
Bonferroni and summing over T ∈ T1 yield (1).

3.2

Proof of Theorem 2(ii): Hesse Non-Embeddability and n4 = 1 Obstruction

Let S ⊆ AG(2, 5) be a line-free 9-subset (m(S) ≤ 4), with ni denoting the number of affine lines
P
of AG(2, 5) meeting S in i points (0 ≤ i ≤ 4). The three incidence equations 4i=0 ni = 30,
P4
P4
i=1 i ni = 54, and
i=2 i(i − 1)ni = 72 satisfy the exact linear combination
4
1X
(i − 2)(i − 3) ni = 18
n1 + 3n0 + n4 =
2 i=0

(Lean 4 Theorem 9). If n0 ≥ 1 or n4 ≥ 2, then n1 = 18 − 3n0 − n4 ≤ 16 immediately. Only two
cases remain:
• Case (n0 , n4 ) = (0, 1): Solving the incidence equations forces n1 = 17, n2 = 3, and n3 = 9.
Let L0 be the unique 4-line (|S ∩ L0 | = 4) and let R := S \ L0 (|R| = 5). Each of the 9
trisecants is either contained in R (absorbing 3 of the 52 = 10 pairs in R; let there be a such
lines) or meets S ∩ L0 in 1 point and R in 2 points (absorbing 1 pair in R; let there be b such
lines). Then a + b = 9 and 3a + b ≤ 10, forcing a = 0 and b = 9 (Lean 4 Theorem 9). By the
pigeonhole principle, some x ∈ S ∩ L0 lies on at least ⌈9/4⌉ = 3 of these 9 trisecants. Since
3 · 2 = 6 > 5 = |R|, two of these trisecants through x would share a second point in R, making
them identical—contradiction!
• Case (n0 , n4 ) = (0, 0): Now m(S) = 3, n1 = 18, n2 = 0, and n3 = 12: every pair of points of
S lies on a unique trisecant, forming a Steiner triple system STS(9) (which is unique up to
isomorphism and coincides with the Hesse affine plane AG(2, 3)), so S with its 12 trisecants is
an incidence-preserving realization of AG(2, 3) inside AG(2, K) (K = F5 ). Label the 9 points
as Pij (i, j ∈ F3 ). Applying an affine transformation of AG(2, K), place the non-collinear
basis P00 = (0, 0), P10 = (1, 0), P01 = (0, 1), so P20 = (a, 0) (a ∈
/ {0, 1}), P02 = (0, b)
(b ∈
/ {0, 1}), and P11 = (x, y) with x ̸= 0, y ̸= 0, x + y ̸= 1. Collinearity of {P20 , P02 , P11 } gives
ay
ab − ay − bx = 0; since a ̸= 0 and y ̸= 0, a − x ̸= 0 and b = a−x
. The three remaining points
are uniquely forced as affine intersections:
b(x + y − 1) 
,
bx + y − 1 bx + y − 1
 a(x + y − 1)
y(a − 1) 
P12 = P10 P11 ∩ P20 P01 =
,
,
ay + x − 1 ay + x − 1
P21 = P01 P11 ∩ P10 P02 =

 x(b − 1)

,

ay
with bx + y − 1 ̸= 0 and ay + x − 1 ̸= 0 because P21 , P12 are affine points. Substituting b = a−x
into the collinearity determinant det(P00 , P12 , P21 ) = 0 yields

y Q(a, x, y)
= 0,
(ay + x − 1)(axy + ay − a − xy + x)
8


where axy + ay − a − xy + x = (a − x)(bx + y − 1) ̸= 0 and
Q(a, x, y) := a2 y 2 + a(a + 1)xy − 2a2 y + (a2 − a + 1)x2 − a(a + 1)x + a2 .
Since y ̸= 0, we obtain Q(a, x, y) = 0. By the universal commutative-ring identity (2) (Lean 4
Theorem 8),
2

0 = 4Q(a, x, y) = 2ay + (a + 1)x − 2a

2

+ 3 (a − 1)x .

Since char(K) ̸= 2 and (a − 1)x ̸= 0, dividing by ((a − 1)x)2 forces −3 ∈ K 2 , impossible
whenever −3 ∈
/ K 2 (in particular in F5 , where −3 ≡ 2 ∈
/ {0, 1, 4} = F25 , and in R).
Hence N1 (S) ≤ 16 for every line-free 9-subset S ⊆ AG(2, 5), immediately lifting dropfree (5, 9, 2)
34
38
from 155
to 155
.

3.3

Proof of Theorem 2(iii): 2-Parallel-Plane Dichotomy and Linear (t, z)Duals

Let S ⊆ AG(3, q) be a non-planar line-free 2q-subset (q ∈ {4, 5}).
(1) Branch 1 (S is not contained in two parallel 2-planes): Every parallel class of q planes
in AG(3, q) has at least 3 non-empty planes, hence at most q − 3 empty planes. Applying Greedy-Matching JBS [13, Theorem 2(ii)] with parallel-class cap M = q − 3 forces
max(⌈N0 /2⌉, min(N0 , q − 3)) ≥ 3q − 2 − 2q = q − 2: at q = 5 this boosts N0 ≥ 5 and
16
80
61
p1 ≤ 31
= 155
; at q = 4 this boosts N0 ≥ 3 and p1 ≤ 126
= 122
252 (Lean 4 Theorems 10–11).
(2) Branch 2 (S = S1 ∪S2 ⊆ Π1 ∪Π2 for two parallel 2-planes Π1 ∥ Π2 , |S1 | = k1 ≥ |S2 | = k2 ≥ 1,
k1 + k2 = 2q): Because S is line-free, each Sj ⊆ Πj ∼
= AG(2, q) is line-free (1 ≤ kj ≤ 2q − 1).
Every 2-plane H ̸= Π1 , Π2 meets Π1 and Π2 in a pair of parallel lines (L1 , L2 ) sharing one
of the q + 1 line directions d ∈ {0, . . . , q} of Π1 ∥ Π2 . In direction d, let tj (d) and zj (d)
be the numbers of 1-point (tangent) and 0-point (empty) lines of Sj in Πj . Because every
pair (L1 , L2 ) of parallel lines in direction d spans a unique 2-plane H ∦ Π1 , and |H ∩ S| =
|L1 ∩ S1 | + |L2 ∩ S2 | = 1 iff either (|L1 ∩ S1 |, |L2 ∩ S2 |) = (1, 0) or (0, 1), we have the exact
formula
q
N1 (S) = 1[k2 = 1] +

X

t1 (d)z2 (d) + z1 (d)t2 (d) .

(8)


d=0

For any line-free k-set in AG(2, q), every direction d satisfies t(d), z(d) ≥ 0, t(d) + z(d) ≤ q,
t(d) ≤ k, t(d)+2z(d) ≥ 2q−k (from k ≥ t+2(q−t−z)), and (q−2)t(d)+(q−1)z(d) ≤ q(q−1)−k
(from k ≤ t + (q − 1)(q − t − z)), plus (t, z) = (1, q − 1) if k = 1. Globally across all q + 1
P
P
directions, d t(d) = n1 and d z(d) = n0 obey the exact incidence bound
q
X

t(d) + 3z(d) = n1 + 3n0 ≤ B(q, k) := 3q(q + 1) − 2(q + 1)k +


d=0

k(k − 1)
2

(with slack i≥4 i−2
2 ni ≥ 0). Therefore, any rational triple (c, a1 , a2 ) with a1 , a2 ≥ 0
satisfying t1 z2 + z1 t2 ≤ c + a1 (t1 + 3z1 ) + a2 (t2 + 3z2 ) for all valid pairs (t1 , z1 ) ∈ V (q, k1 )
and (t2 , z2 ) ∈ V (q, k2 ) yields N1 (S) ≤ 1[k2 = 1] + (q + 1)c + a1 B(q, k1 ) + a2 B(q, k2 ). Table 1
lists all 5 + 4 = 9 exact linear duals, every one verified exhaustively inside the Lean 4 kernel
(Theorems 10–11).
P


9


Table 1: Exhaustive 1-line linear (t, z)-duals certifying N1 (S) ≤ 80 in AG(3, 5) (k = 10) and
N1 (S) ≤ 40 < 122
3 in AG(3, 4) (k = 8) for every 2-parallel-plane line-free 2q-subset (Lean 4
Theorems 10–11).

4

q

Split (k1 , k2 )

(B1 , B2 )

c

a1

a2

Certified N1 (S) Upper Bound

5
5
5
5
5

(5, 5)
(6, 4)
(7, 3)
(8, 2)
(9, 1)

(40, 40)
(33, 48)
(27, 57)
(22, 67)
(18, 78)

−20
−70/3
−30
−44
12

5/2
4/3
1/2
3
0

5/2
10/3
4
4
0

80 ≤ 80
64 ≤ 80
123/2 = 61.5 ≤ 80
70 ≤ 80
73 ≤ 80

4
4
4
4

(4, 4)
(5, 3)
(6, 2)
(7, 1)

(26, 26)
(20, 33)
(15, 41)
(11, 50)

8
−18
−18
6

0
1
0
0

0
3
3
0

40 < 122/3
29 < 122/3
33 < 122/3
31 < 122/3

Proof of Theorem 3: Multi-Piece Dual Certificates and Exactness for (q, d) = (5, 2)

Let q ∈ {4, 5}, d0 ∈ {2, 3} (with d0 = 2 for d = 2 and d0 = 3 representing all d ≥ 3 by downward
monotonicity in d, [13, Section 4]; note that factoring q d0 −3 out of the new d0 ≥ 3 bound (1)


q−1
r′ 
r′ 
2
′
gives q(q4 −q
3−d0 ) N1 (S0 )(q − r q + 2 ) + 2 Mtan (q − 1) , which is likewise strictly decreasing in
d0 ≥ 3), and let λ := q d+1 α be the mean intersection size of A with a uniform (d + 1)-flat (so the
328
mean d-flat intersection is λ/q). For any target gap τ > 0 and stability threshold η0 (η0 = 1000
222
for q = 5 by Theorem 1; η0 = 1000 for q = 4 by [13, Theorem 1(C)]):
• Low density (λ ≤ λmin := q − 1 − qτ ): Markov on d-flats yields λ∗q (n, d, 1, A) ≤ λq ≤ 1 − 1q − τ .
• High density (λ ≥ q+t): The Subcase 2b quadratic lower bound F2b −exc > τ [13, Section 4.1]
(built from the minimum slope afull
q = min1≤u≤q min(dropfree (q+u), drophas (q+u))/u scaled by
sN /sD ∈ (0, 1] with integer cutoff ucut = ⌊dropjp (2q)/aq ⌋ ≥ q) forces λ∗q (n, d, 1, A) < 1 − 1q − τ .
• Intermediate density (λ ∈ [λmin , q + t]): Partition [λmin , q + t] into contiguous subintervals
[λA , λB ] (three pieces for q = 5, four pieces for q = 4). On each piece, if µline (A) ≥ (1 − η0 )α2 ,
then either trivially λ∗q (n, d, 1, A) < p1 (n, d), or λ∗q (n, d, 1, A) ≥ p1 (n, d) and Theorem 1 (for
q = 5) or [13, Theorem 1(C)] (for q = 4) forces A to be a codimension-d affine subspace with
λ∗q (n, d, 1, A) = p1 (n, d); in both subcases lim supn→∞ λ∗q (n, d, 1, A) ≤ cq (d, 0) ≤ 1 − 1q − τ
96
4
(attaining exact equality at q = 5, d = 2, where c5 (2, 0) = 125
= 45 − 125
!). Otherwise
2
µline (A) < (1 − η0 )α , and the PZ-weighted concave quadratic dual [13, Section 4.2] (using the
Paley–Zygmund line-measure bound [2], the zero-error finite-n bound on E[Lfull ], the parabola
peak bound above K0 , and strict concavity of L(λ) on [λA , λB ], Lean 4 Theorems 13–17) forces
λ∗q (n, d, 1, A) < 1 − 1q − τ whenever both endpoints satisfy L(λA ), L(λB ) > τ .
Table 2 records all four exact rational certificates, every inequality of which is verified directly
inside the Lean 4 kernel with zero hardcoded drop tables (Lean 4 Theorems 18–19).
Finally, parts (a)–(c) of Theorem 3 follow directly from the exact rational hierarchy (Lean 4
Theorem 20):
1
≤ 1 − 1q − 7q62 [12], and 67 > 45 > 23 > 19
• For q ≥ 7, λ∗q (d, 1) = cq (d, 0) ≤ 1 − 1q − q−1
80 > 6 .
q3
96
• For q = 5, (3) settles d = 2 exactly at c5 (2, 0) = 125
(completing 46/48 prime powers in
[3, 151] at d = 2, leaving only {3, 4} open), and (4) certifies 3q22 for all d ≥ 3, establishing 3q22
across all q ≥ 5, d ≥ 2.
809
1
• For q = 3, λ∗3 (d, 1) ≤ 1250
< 32 − 6·9
[3]; combined with (5)–(6), this yields λ∗q (d, 1) ≤ 1− 1q − 6q12
for every prime power q ≥ 3 and every d ≥ 2.

10


Table 2: Exact rational multi-piece dual certificates for Theorem 3 (verified in Lean 4 Theorems 18–19 and verify_zero_float.py). All four regimes satisfy strict margins > 1.0007× at
every endpoint and > 1.05× in Subcase 2b.
Regime (τ , η0 , sN /sD )

Piece

[λA , λB ]

c0

c1

c−
2

γ

Endpoint Ratio

q = 5, d = 2 EXACT
τ = 4/125, η0 = 328/1000
t = 8/5, s = 3/5, 2b 1.052×

P1
P2
P3

[96/25, 53/10]
[53/10, 59/10]
[59/10, 33/5]

869/10000
−621/10000
−191/500

867/50000
19/500
103/1250

3/25000
1/2000
19/10000

8887/50000
311/2500
0

2.44 × /1.34×
1.016 × /1.011×
1.20 × /2.49×

q = 5, d ≥ 3 ( 3q22 )
τ = 2/75, η0 = 328/1000
t = 13/10, s = 4/5, 2b 1.096×

P1
P2
P3

[58/15, 27/5]
[27/5, 59/10]
[59/10, 63/10]

q = 4, d = 2 ( 6q12 )
τ = 1/96, η0 = 222/1000
t = 11/10, s = 9/20, 2b 1.429×

P1
P2
P3
P4

[71/24, 21/5]
357/2000
0
1/1000000
381/2000
8.84 × /1.63×
[21/5, 43/10]
469/10000
229/10000
1/5000
1481/10000
1.35 × /1.05×
[43/10, 443/100] −38997/500000 2319/50000 181/250000 13843/125000 1.002 × /1.002×
[443/100, 51/10] −3591/20000 1301/20000 27/20000
191/2500
1.10 × /2.59×

19
q = 4, d ≥ 3 ( 80q
2)
τ = 19/1280, η0 = 222/1000
t = 9/10, s = 11/20, 2b 1.199×

P1
P2
P3
P4

[941/320, 21/5]
[21/5, 217/50]
[217/50, 223/50]
[223/50, 49/10]

327/2500
71/10000
1/50000
209/1250
3.28 × /1.48×
−18793/500000 6439/250000 111/500000 44019/500000 1.012 × /1.012×
−597/2500
101/2000
3/4000
0
1.24 × /1.86×

463/2500
14/125
−43/800
−51/200

0
63/5000
361/10000
42/625

1/1000000
1/10000
47/100000
7/5000

941/5000
821/5000
2199/25000
0

6.75 × /1.69×
1.58 × /1.14×
1.001 × /1.001×
1.14 × /2.74×

Table 3: Axiom audit (#print axioms) of all 20 constructive theorems in MainTheorems.lean:
8 zero-axiom and 12 using only propext and Quot.sound (zero Classical.choice, sorryAx, or
ofReduceBool).
#

Lean 4 Theorem Identifier

Audited Axioms

1–4 BExpr.norm_eval, bexpr_nonneg_of_norm, norm_evalR, bexpr_nonneg_of_normR
5
6
7
8
9
10
11
12
13–17
18
19
20

5

[propext, Quot.sound]

d

−1
24
thm1_k_coset_pairhit_identity (K-coset indicator + 5(55d+1
> 625
, ∀d ≥ 2)
−1)

[propext, Quot.sound]

328
)
thm1_p5_eta_328_c_d1_25step_grid_verified (c ̸= d, 25-step grid at η0 = 1000
thm1_p5_eta_328_c_d_cantelli_hv_20step_and_l1_verified (20-step grid + ∆1 )
thm2_hesse_cyclotomic_ring_identity (4Q = L2 + 3M 2 over any OrderedCommRing R)
thm2_ag25_k9_pigeonhole_and_hesse_n1_le_16_verified (n1 + 3n0 + n4 = 18, n4 ̸= 1)
thm2_2plane_dichotomy_ag35_k10_all_splits_verified (all 5 splits ≤ 80 + JBS)
thm2_2plane_dichotomy_ag34_k8_all_splits_verified (all 4 splits ≤ 40 + JBS)
thm2_projective_collision_slice_and_dropC53_lifts_verified (kernel dropC53 lifts)
PZ quadratic, finite-n Lfull , parabola peak, midpoint concavity, drop_jp monotone
thm3_q5_d2_exact_and_d3_two_thirds_verified (EXACT (5, 2) + q = 5, d ≥ 3)
thm3_q4_d2_one_sixth_and_d3_nineteen_eightieths_verified (q = 4, d = 2 & d ≥ 3)
thm3_d2_46_of_48_settled_and_universal_one_sixth_verified (46/48 census + 6q12 )

None (zero axioms)
None (zero axioms)
[propext, Quot.sound]
[propext, Quot.sound]
None (zero axioms)
None (zero axioms)
None (zero axioms)
[propext, Quot.sound]
None (zero axioms)
None (zero axioms)
None (zero axioms)

Formal Verification in Lean 4.31.0 and Dual Zero-Float Audit

Every algebraic identity, finite rational stability grid, linear (t, z)-dual, kernel drop computation, multi-piece dual certificate, and universal hierarchy check is formalized in zero-dependency
Lean 4.31.0 (library FiniteFieldAffineStatsQ5D2, with 0 Mathlib, 0 sorry, 0 warnings,
0 Classical.choice, 0 Lean.ofReduceBool, and 0 hardcoded tables) and cross-checked by
two AST-audited zero-float stdlib Python scripts (verify_zero_float.py with 5/5 checks and
verify_independent.py with 4/4 checks). Table 3 lists the complete axiom audit of all 20
formally verified theorems.
Remark 1 (Remaining Frontier). With (q, d) = (5, 2) settled completely and exactly, the entire
exact determination problem λ∗q (d, 1) = cq (d, 0) for d = 2 now reduces to the two smallest prime
powers q ∈ {3, 4}, while for d ≥ 3 only q ∈ {3, 4, 5} remain open (with q = 5, d ≥ 3 already
4
n
closing 69.9% of the c5 (3, 0) normalized gap 596
625 and 83.3% of the c5 (2, 0) gap 5 ). Pushing F4
2
stability beyond the 9 dilation-chain ceiling and resolving q = 5, d ≥ 3 via higher-codimension
non-line cliffs are natural next targets.

11


References
[1] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.
[2] R. E. A. C. Paley and A. Zygmund, A note on analytic functions in the unit circle, Proc.
Cambridge Philos. Soc. 28 (1932), 266–272.
[3] L. Eriksson, The Coprime Affine-Subspace 1-Hitting Barrier in Fnq , Sharp Ternary
Asymptotics λ∗3 (d, 1) ≤ 809/1250, and Exact Uniqueness in F2q , AIRR.SCIENCE
ARR-2026-681SBF3WQX9MTSW6 (2026).
[4] L. Eriksson, Exact Determination of the Affine-Subspace 1-Hitting Threshold
Q
λ∗q (d, 1) = di=1 (1 − q −i ) for Large Finite Fields and Universal Θ(q −2 ) Breaking of the
Bose–Burton Ceiling, AIRR.SCIENCE ARR-2026-12NAJK3WHW9HJVBS (2026).
[5] L. Eriksson, Sharp Quantitative L1 Stability of the Affine-Subspace 1-Hitting Problem, 65×
Reduction of the Exact Threshold q0 , and Unconditional Θ(q −2 ) Breaking of the
Bose–Burton Ceiling Across All Prime Powers q ≥ 3, AIRR.SCIENCE
ARR-2026-77AHEGFZCG81ZB5M (2026).
[6] L. Eriksson, Elementary Affine-Line Closure Rigidity in Fnq , Exact Determination
λ∗q (d, 1) = cq (d, 0) Down to q ≥ 157, O(1)-Constant Universal Θ(q −2 ) Breaking, and Conic
Freiman–Kneser Structure, AIRR.SCIENCE ARR-2026-6XG0C8JXNX9C18EY (2026).
[7] L. Eriksson, Ω(q) Conic Doubling in F3q , Symmetric Ternary Affine-Line Closure Rigidity,
Non-Square Hyperplane-Cliff Amplification, and Exact Determination λ∗q (d, 1) = cq (d, 0)
Across 20 New Prime Powers Down to q = 37, AIRR.SCIENCE
ARR-2026-27NJFP2FZX8MTAGP (2026).
[8] L. Eriksson, Sharp Factor-1 Affine-Line Spectral Gaps Across All Prime Powers q ≥ 3,
3
∗
16 -Closure Rigidity, Exact Determination λq (d, 1) = cq (d, 0) Across 15 New Prime Powers
Down to q = 17, and Sharpened Universal O(1)-Constant Θ(q −2 ) Breaking,
AIRR.SCIENCE ARR-2026-1NTM6KM2NK81S8VE (2026).
√
[9] L. Eriksson, Anchor Hamming-Metric Closure Rigidity up to 3 3 − 5, Planar–Nonplanar
Jamison–Brouwer–Schrijver and Max-2-Plane Non-Line Cliffs, and Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 13, AIRR.SCIENCE
ARR-2026-60ET47YATR841AN6 (2026).
[10] L. Eriksson, Translation Midpoint Spectral Gaps, Companion-Subgroup 29 -Closure Rigidity
Across All Odd Prime Powers, and Exact Determination λ∗q (d, 1) = cq (d, 0) for All Prime
Powers q ≥ 9, AIRR.SCIENCE ARR-2026-6D008BRN068VKAK4 (2026).
[11] L. Eriksson, Cyclic Dilation-Chain 92 -Closure Rigidity Across All Prime Powers q ≥ 3,
Integer d-Flat Moment and Projected Jamison–Brouwer–Schrijver Cliffs, and Exact
Determination λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 8, AIRR.SCIENCE
ARR-2026-24QCX4CTBC8YFR2Z (2026).
[12] L. Eriksson, Sub-Unit Translation Spectral Gaps via 2D Column-Profile Cauchy–Schwarz,
Additive-Energy and 3-Bucket Coset Stability Beyond 14 , and Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 7, AIRR.SCIENCE
ARR-2026-15RDBS4NMR8XE9M1 (2026).
[13] L. Eriksson, Exact Sharp Translation Spectral Constant C5 = 5/8 on Fn5 , Zero-Square-Root
η0 = 3/10 Stability, Full 2/9-Ceiling Fn4 Stability, Fano & Greedy-Matching JBS Cliffs,
12


Breaking 1/(2q 2 ) for All q ≥ 5, and Universal 1/(7q 2 ) Across All q ≥ 3, d ≥ 2,
AIRR.SCIENCE ARR-2026-0WQC52FR208JB90S (2026).

13
