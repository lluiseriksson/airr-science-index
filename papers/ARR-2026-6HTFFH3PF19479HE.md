# Asymptotic Resolution of the Bajnok-Shahriari Uniform Cutset Conjectures and Taller-Range Minimum-Width Conjectures in the Truncated Boolean Lattice

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6HTFFH3PF19479HE/](https://airr.science/papers/ARR-2026-6HTFFH3PF19479HE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6HTFFH3PF19479HE/ARR-2026-6HTFFH3PF19479HE-v1.pdf](https://airr.science/papers/ARR-2026-6HTFFH3PF19479HE/ARR-2026-6HTFFH3PF19479HE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6HTFFH3PF19479HE` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** mathematics, combinatorics, Boolean lattice, truncated Boolean lattice, cutsets, uniform f-vectors, Kruskal-Katona theorem, LYM inequality, symmetric chain decomposition, Hamilton numbers, Lean 4, exact integer verification
- **AIRR-RATING-1.4 Screening:** 8.03/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266htffh3pf19479he.v1](https://n2t.net/ark:/77985/a1arr20266htffh3pf19479he.v1)

## How to Cite

> Lluis Eriksson (2026). Asymptotic Resolution of the Bajnok-Shahriari Uniform Cutset Conjectures and Taller-Range Minimum-Width Conjectures in the Truncated Boolean Lattice. AIRR.SCIENCE, ARR-2026-6HTFFH3PF19479HE (v1). https://airr.science/papers/ARR-2026-6HTFFH3PF19479HE/

```bibtex
@article{arr_2026_6htffh3pf19479he,
  author  = {Lluis Eriksson},
  title   = {{Asymptotic Resolution of the Bajnok-Shahriari Uniform Cutset Conjectures and Taller-Range Minimum-Width Conjectures in the Truncated Boolean Lattice}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6HTFFH3PF19479HE (v1)},
  url     = {https://airr.science/papers/ARR-2026-6HTFFH3PF19479HE/},
}
```

## Abstract

Let B_n(m, l) = {A subset [n]: m <= |A| <= l} denote the truncated Boolean lattice for integers 0 <= m <= l <= n - m, and set Delta_n(k) = C(n, k) - C(n, k - 1). Write g_n(m, l) for the minimum k such that B_n(m, l) admits a cutset with at most k sets at each level, and h_n(m, l) for the minimum width of a cutset in B_n(m, l). We prove analytically and unconditionally that for every integer m >= 0, there exists an explicit computable threshold N_0(m) such that for all n >= N_0(m): (1) g_n(m, l) = Delta_n(m) for all 2m <= l <= n - m - 1; (2) g_n(m, n - m) = Delta_{n-1}(m); and (3) h_n(m, l) = g_n(m, l) = Delta_n(m) for all 2m <= l <= n - m - 1, while Delta_{n-1}(m) <= h_n(m, n - m) <= Delta_n(m). This resolves Conjecture 11 (both parts) of Bajnok and Shahriari (Combinatorica 20(1), 2000; arXiv:1512.02973) and the taller range 2m <= l <= n - m - 1 of Conjectures 1 and 3 (plus g_n(m, n - m)) of Bajnok (Congr. Numer. 130, 1998; arXiv:1512.02978). We also supply a self-contained replacement proof of the width upper bound h_n(m, l) <= Delta_n(m) via a grid decomposition of the product of two unrestricted de Bruijn symmetric chain partitions, bypassing a defective monotonicity step in the published proof of Theorem 5 of Bajnok (1998) (counterexample at m = 4). The lower bound uses an exact recursive pairing decomposition of C(n, m - 1) (whose run lengths equal first differences of the Hamilton numbers for s = 0), Kruskal-Katona concatenation, a polynomial shift-up residual bound with exact R_0 = 0, a pure-integer shadow-drop estimate across a finite staircase induction from level m to 2m, and a uniform LYM survival argument for levels 2m + 1 to n - m - 1. Accompanied by exact zero-float Python verification (AST (0,0,0,0)), a 50-digit mpmath numerical cross-check (not a proof of exactness), and 43 audited Pure-Init Lean 4.36.0 theorems using only subsets of {propext, Quot.sound} (zero Classical.choice, zero sorry, leanchecker --fresh).

## Full Text

AIRR.SCIENCE · ARR-2026-6HTFFH3PF19479HE v1 [Mathematics] 19 Dec 2026

Asymptotic Resolution of the Bajnok-Shahriari Uniform Cutset
Conjectures and Taller-Range Minimum-Width Conjectures in the
Truncated Boolean Lattice
Lluis Eriksson
December 2026

Abstract
Let Bn (m, l) = {A ⊆ [n] : m ≤ |A| ≤ l} denote
the truncated Boolean

 lattice for integers
n
0 ≤ m ≤ l ≤ n − m, and set ∆n (k) = nk − k−1
with the convention nk = 0 for non-negative
integers n when k < 0 or k > n. Write gn (m, l) for the minimum k such that Bn (m, l) admits
a cutset with at most k sets at each level, and hn (m, l) for the minimum width of a cutset
in Bn (m, l) (equivalently, by Dilworth’s theorem, the minimum number of chains covering a
cutset). We prove analytically and unconditionally that for every integer m ≥ 0, there exists
an explicit computable threshold N0 (m) such that for all n ≥ N0 (m): (1) gn (m, l) = ∆n (m) for
all 2m ≤ l ≤ n − m − 1; (2) gn (m, n − m) = ∆n−1 (m); and (3) hn (m, l) = gn (m, l) = ∆n (m)
for all 2m ≤ l ≤ n − m − 1, while ∆n−1 (m) ≤ hn (m, n − m) ≤ ∆n (m) for l = n − m. This
completely resolves Conjecture 11 (both parts) of Bajnok and Shahriari (Combinatorica 20(1),
2000, pp. 1-14; arXiv:1512.02973) and the taller range 2m ≤ l ≤ n − m − 1 of Conjectures 1
and 3 (together with the exact formula for gn (m, n − m)) of Bajnok (Congressus Numerantium
130, 1998, pp. 77-81; arXiv:1512.02978).
To establish the minimum-width upper bound hn (m, l) ≤ ∆n (m) without relying on a defective monotonicity step in the published proof of Theorem 5 of Bajnok (1998) (for which we
note an explicit counterexample at m = 4), we supply a self-contained replacement construction
using a grid decomposition of the product of two unrestricted de Bruijn symmetric chain partitions on 2U and 2V (identified with
2[2m] ). For the lower bound, we introduce an exact recursive

n
pairing decomposition of m−1 with doubly exponential run lengths, combine Kruskal-Katona
concatenation with a polynomial shift-up residual bound, apply an elementary pure-integer
shadow-drop estimate across a finite staircase induction from level m to 2m, and launch a uniform LYM survival argument for all levels from 2m + 1 to n − m − 1. Part (2) then follows from
Part (1) via Propositions 7 and 10 of Bajnok and Shahriari (2000). Alongside the analytical
proof (which relies only on four cited results of Bajnok and Shahriari [3] and our self-contained
Proposition 3), we report separate finite verifications in the public MIT companion repository:
(a) an exact zero-float Python verifier (scripts/verify zero float.py) checking benchmark
tables, the replacement upper-bound construction for 1 ≤ m ≤ 4, polynomial identities on finite
ranges, the m = 2 final-step identity, and finite phase-transition thresholds for 1 ≤ m ≤ 5 (plus
endpoint brackets for 6 ≤ m ≤ 10); (b) a 50-digit mpmath high-precision numerical cross-check
of conservative lower-bound ratios in Lemma 10 (explicitly not a proof of exactness); and (c)
a Pure-Init Lean 4.36.0 formalization of 43 core combinatorial theorems (binomial identities,
Kruskal-Katona uniqueness and concatenation, hockey-stick run shadows, the LYM inequality,
pairing recursion, offset telescoping, the shift correspondence underlying R0 ≡ 0, and the abstract Part (2) reduction), built with zero sorry, zero warnings, leanchecker --fresh, and
axioms restricted to subsets of {propext, Quot.sound}.

1


1

Introduction and Main Result

A cutset in a finite graded poset P is a subset C ⊆ P that intersects every maximal chain of P .
For integers 0 ≤ m ≤ l ≤ n − m, let Bn (m, l) = {A ⊆ [n] : m ≤ |A| ≤ l} be the truncated
Boolean lattice, where [n] = {1, 2, . . . , n}. The profile (or f -vector) of a subset C ⊆ 2[n] is the
vector f = (f0 , f1 , . . . , fn ) with fi = |{A ∈ C : |A| = i}|. Bajnok [2] and Bajnok and Shahriari [3]
studied two fundamental extremal parameters of cutsets in Bn (m, l):
 gn (m, l), the smallest integer k ≥ 0 for which there exists a cutset in Bn (m, l) having at most
k elements on each level i ∈ {m, m + 1, . . . , l};
 hn (m, l), the minimum width (maximum antichain size, or equivalently minimum size of a
chain cover by Dilworth’s theorem) of a cutset in Bn (m, l).

Clearly gn (m, l) ≤ hn (m, l), because any cutset of width w contains at most w sets on every level.
For
integer k and any indeterminate
or number
x, define the generalized binomial coefficient
 any1 Q


k−1
x
x
x
i=0 (x − i) for
k = k!
 k ≥ 1, 0 = 1, and k = 0 for k < 0; note that for non-negative integers
n ≥ 0, this satisfies nk = 0 whenever k > n. Define the first backward difference by
  

n
n
∆n (k) :=
−
.
k
k−1
In [3] (Conjecture 11), Bajnok and Shahriari conjectured that for n ≫ m:


n
n
for every 2m ≤ l ≤ n − m − 1, and
− m−1
1. gn (m, l) = m


n−1
2. gn (m, n − m) = n−1
m − m−1 .


n
n
for all 0 ≤ 2m ≤ l ≤ P
n−m (Theorem 5
− m−1
In [2], Bajnok stated the upper bound hn (m, l) ≤ m
of [2]) and conjectured that for n ≫ m, writing c = l − m + 1, one has hn (m, l) = j≥0 ∆n (m − jc)
(Conjecture
1),

 as well as gn (m, l) = hn (m, l) for 0 ≤ m ≤ l ≤ n − m − 1 and gn (m, n − m) =
n−1
n−1
3). When 2m ≤ l ≤ n − m − 1, we have c = l − m + 1 ≥ m + 1, so the
m − m−1 (Conjecture
P
conjectured sum j≥0 ∆n (m − jc) reduces to the single term ∆n (m).
Prior work resolved m = 0 (immediate), m = 1 (Corollary 3 of [3] for gn (1, l) with n ≥ 5,
together with the earlier result hn (1, n − 1) = n − 1 cited in [2, p. 2]), and the short-band cases
c ∈ {1, 2, 3} (i.e., l ∈ {m, m + 1, m + 2}, proved in Theorem 4 of [2] and Theorem 1 and Section 3
of [3]; all theorem and page locators refer to the cited arXiv preprints). The taller regime 2m ≤
l ≤ n − m for general m ≥ 2 remained open.
Theorem 1 (Main Theorem). For every integer m ≥ 0, there exists an explicit computable integer
N0 (m) such that for every integer n ≥ N0 (m):


n
n
1. gn (m, l) = ∆n (m) = m
− m−1
for all 2m ≤ l ≤ n − m − 1;


n−1
2. gn (m, n − m) = ∆n−1 (m) = n−1
m − m−1 ;
3. hn (m, l) = gn (m, l) = ∆n (m) for all 2m ≤ l ≤ n − m − 1, and
∆n−1 (m) = gn (m, n − m) ≤ hn (m, n − m) ≤ ∆n (m).
Remark 2. We deliberately do not claim hn (m, n − m) = ∆n (m): for m ≥ 1 and n ≥ 2m, we have
∆n (m) − ∆n−1 (m) = ∆n−1 (m − 1) > 0, so for n ≥ N0 (m) the equality gn (m, n − m) = ∆n−1 (m) <
∆n (m) does not supply a lower bound of ∆n (m) on hn (m, n−m) (for m = 0, ∆n−1 (0) = ∆n (0) = 1).
Notice that for 2m ≤ l ≤ n − m − 1, the lower bound gn (m, l) ≥ ∆n (m) combined with gn (m, l) ≤
hn (m, l) and our self-contained upper bound hn (m, l) ≤ ∆n (m) (Proposition 3) immediately forces
equality in both (1) and (3).
2


2

Preliminaries from Bajnok and Shahriari (2000)

For every integer r ≥ 1 and every non-negative integer x, recall the unique r-binomial (KruskalKatona) representation


  
ap
a2
a1
(1)
+ ··· +
+
x=
r−p+1
r−1
r
with a1 > a2 > · · · > ap ≥ r − p + 1 ≥ 1 (with the empty sum p = 0 representing x = 0). The
Kruskal-Katona lower shadow operator is defined by


 

a1
ap
a2
,
+ ··· +
+
∂r (x) :=
r−p
r−2
r−1
with ∂r (0) = 0. Throughout, we also adopt the boundary conventions ∂0 (0) = 0 and ∂r (x) = 0 for
all x ≤ 0 and r ≥ 0. Note that ∂r is weakly increasing on Z for every fixed r ≥ 1 (as recalled in [3,
pp. 5-6]).
We use three results from [3]:

 Theorem 6 of [3]. For a profile f = (f0 , . . . , fn ) of non-negative integers with fi ≤ ni , define
u0 = 1, ui+1 = ∂n−i (ui − fi ) for 0 ≤ i ≤ n − 1, and vn = 1, vi−1 = ∂i (vi − fi ) for 1 ≤ i ≤ n.
Then the following are equivalent: (i) f is the profile of a cutset in 2[n] ; (ii) ui + vi − fi ≤ ni
for some 0 ≤ i ≤ n; (iii) ui + vi − fi ≤ ni for every 0 ≤ i ≤ n.
 Proposition 7 of [3]. For m ≤ l < n/2, we have gn (m, n − m) ≤ gn−1 (m, l).
 Proposition 10 of [3]. For n/2 − 1 < l ≤ n − m − 2, we have gn (m, n − m) ≥ gn−1 (m, l).

Observe two elementary equivalences linking our definition of gn (m, l) to Theorem 6 of [3].
First, by restriction and extension of maximal chains, cutsets of Bn (m, l) coincide with
cutsets of

n
,
unimodality
2[n] supported on the levels {m,
.
.
.
,
l}.
Second,
for
0
≤
m
≤
l
≤
n
−
m
and
k
≤
m

n
≥ k for all m ≤ i ≤ l, so any cutset with at most k elements per level
and symmetry give ni ≥ m
can be enlarged to one with exactly k elements on every level i ∈ {m, . . . , l}; thus the “at most k”
definition here agrees with the “exactly k” definition in [3].


n
For the constant profile fi = k on [m, l] and fi = 0 elsewhere, we have um = m
and vl = nl .
Evaluating Theorem 6 at i = l shows that f is the profile of a cutset in 2[n] if and only if ul ≤ k.
Note that if ui ≤ k for some m ≤ i ≤ l − 1, then uj = 0 for all i < j ≤ l, so ul = 0 ≤ k. Therefore,
to prove gn (m, l) ≥ k + 1, it suffices to show that ui (k) > k for every m ≤ i ≤ l.

3

Self-Contained Proof of the Minimum-Width Upper Bound

In [2, Theorem 5], Bajnok states hn (m, l) ≤ ∆n (m) for 0 ≤ 2m ≤ l ≤ n−m. However, the published
proof modifies the de Bruijn symmetric chain recursion on 2[2m] by stopping chain extension at size
m + 1 and asserts monotonicity of chain positions under inclusion (Ai ⊂ Bj =⇒ i ≤ j). That
assertion fails at m = 4 (where the truncated recursion produces A : 25 ⊂ 235 ⊂ 2356 ⊂ 23567 ⊂
235678 and B : 5678 ⊂ 15678 ⊂ 125678 ⊂ 1235678 ⊂ 12345678, with 235678 ⊂ 1235678 at
positions 5 > 4), and the resulting lifted family misses maximal chains in Bn (4, 8) for n ≥ 12, such
as 3567 ⊂ 35678 ⊂ 235678 ⊂ 2356789 ⊂ 12356789. We therefore give a complete, self-contained
proof of the upper bound.

3


Proposition 3 (Minimum-Width Upper Bound). For all integers n, m, l satisfying 0 ≤ 2m ≤ l ≤
n − m,
  

n
n
hn (m, l) ≤ ∆n (m) =
−
.
m
m−1
Proof. Since any cutset of Bn (m, 2m) is also a cutset of Bn (m, l) with the same width for l ≥ 2m,
it suffices to treat l = 2m. For m = 0, {∅} is a cutset of width 1 = ∆n (0). Assume now m ≥ 1.
Partition [2m] into two disjoint m-element sets U and V . Apply the standard, unrestricted de
Bruijn symmetric chain decomposition separately to 2U and 2V . For each element X in one of
these decompositions, let u(X) ≥ 0 be its zero-based position in its chain and let v(X) ≥ 0 be its
distance from the upper endpoint of its chain (so the chain has edge-length p = u(X) + v(X)).
Adjoining a new coordinate e splits each old chain C0 ⊂ · · · ⊂ Cp into C0 ⊂ · · · ⊂ Cp ⊂ Cp ∪ {e}
and (if p ≥ 1) C0 ∪ {e} ⊂ · · · ⊂ Cp−1 ∪ {e}, which updates (u, v) by
(
(u, v + 1),
e∈
/ X,
′ ′
(u , v ) =
(u + 1v=0 , max(v − 1, 0)), e ∈ X.
By induction on the number of coordinates (checking the three cases e ∈
/ X, Y ; e ∈ X, Y ; and
e∈
/ X, e ∈ Y ), these parameters satisfy
X ⊆ Y =⇒ u(X) ≤ u(Y )

and v(X) ≥ v(Y ).

(2)

For every pair of symmetric chains (CU , CV ) in 2U ×2V of edge-lengths p, q ∈ {0, . . . , m}, identify
CU × CV with the grid {(u, w) : 0 ≤ u ≤ p, 0 ≤ w ≤ q}, writing v = p − u and rank t = u + w.
Since CU and CV are symmetric in 2U and 2V , the set corresponding to (u, w) has cardinality
m−p
m−q
p+q
+u+
+w =m−
+ t.
2
2
2
Note that p ≡ q ≡ m (mod 2), so (p + q)/2 ∈ Z, and global middle level m corresponds precisely
to the grid diagonal t = (p + q)/2. Define the position function

F (u, w) := u + min max(t − p, 0), m − p .
Since t − p = w − v and u + m − p = m − v, we have the equivalent form

F (u, w) = min m − v, u + max(0, w − v) .
For any S ⊆ S ′ in 2[2m] , applying (2) to both S ∩ U ⊆ S ′ ∩ U and S ∩ V ⊆ S ′ ∩ V shows that u and w
are non-decreasing while v is non-increasing, so F (S) ≤ F (S ′ ). Clearly also 0 ≤ F (S) ≤ m−v ≤ m.
Partition each grid into chains via the predecessor rule
(
(u − 1, w), if (t ≤ p or t > m) and u > 0,
P (u, w) :=
(u, w − 1), if p < t ≤ m.
If p < t ≤ m, then w = t − u > p − p = 0, so (u, w − 1) lies in the grid; if t > m, then since
w ≤ q ≤ m, we have u = t − w > 0, so (u − 1, w) lies in the grid. Thus P is well-defined, and the
vertices with no predecessor are precisely (0, w) for 0 ≤ w ≤ min(p, q). All outgoing edges from a
fixed rank t′ to rank t′ + 1 share the same direction (horizontal if t′ + 1 ≤ p or t′ + 1 > m, vertical if
p < t′ + 1 ≤ m), so no two vertices share a predecessor. Therefore the components form a partition
of the grid into min(p, q) + 1 saturated chains (each edge increases cardinality by 1).
At every starting vertex (0, w) with w ≤ min(p, q) ≤ p, we have F (0, w) = 0. Checking the
three edge cases directly shows that F increases by exactly 1 along every edge:
4


 if (u − 1, w) → (u, w) with t ≤ p, then max(t − 1 − p, 0) = max(t − p, 0) = 0 and u increases
by 1;
 if (u − 1, w) → (u, w) with t > m, then t − 1 ≥ m ≥ p, so the minimum equals m − p at both
endpoints and u increases by 1;
 if (u, w − 1) → (u, w) with p < t ≤ m, then u is fixed and 0 ≤ t − 1 − p < t − p ≤ m − p, so
the minimum increases by 1.

Hence F (S) is the exact zero-based position of S within its chain of 2[2m] , and because 0 ≤ F ≤ m,
every chain has at most m + 1 vertices (edge-length at most m).
Every chain starts at rank t = w ≤ min(p, q) ≤ (p + q)/2. Consider any terminal vertex (u, w)
(no successor at rank t + 1): if t + 1 ≤ p or t + 1 > m, then u = p (which rules out t + 1 ≤ p), so
t ≥ m ≥ (p + q)/2; if p < t + 1 ≤ m, then w = q and t = u + q ≥ p, whence 2t ≥ p + q and again
t ≥ (p + q)/2. Thus every chain intersects the diagonal t = (p + q)/2, i.e., global level m of 2[2m] .
(For completeness, the diagonal t = (p + q)/2 contains max(0, (p − q)/2) ≤ u ≤ min(p, (p + q)/2),
which has exactly min(p, q) + 1 vertices, matching the number of chains.)
Taking the union over all pairs (CU , CV ) partitions 2[2m] into chains, each of edge-length at most
m, each meeting level m and starting at some level j ≤ m. Because no chain skips a level, the
number of chains passing through level i is 2m
for every 0 ≤ i ≤ m, and therefore the number of
i


2m
chains starting at level j (0 ≤ j ≤ m) is exactly 2m
j − j−1 .
Now construct a family of lifted chains in Bn (m, 2m): for each color chain Cj ⊂ Cj+1 ⊂ · · · ⊂ Ck
of 2[2m] (with |Ci | = i, 0 ≤ j ≤ m ≤ k, and k − j ≤ m) and every subset Z ⊆ [n] \ [2m] with
|Z| = m − j, include the lifted chain
Cj ∪ Z ⊂ Cj+1 ∪ Z ⊂ · · · ⊂ Ck ∪ Z.
Its minimum element has size j + (m − j) = m and its maximum element has size m + (k − j) ≤ 2m,
so its union C lies inside Bn (m, 2m). By Vandermonde’s identity, the total number of lifted chains
is

m 
X
2m
j=0

j

 
 X

 m−1
m 
X 2m n − 2m 
2m
n − 2m
2m n − 2m
−
=
−
j−1
m−j
j
m−j
j′
m − 1 − j′
j=0
j ′ =0
  

n
n
=
−
= ∆n (m).
m
m−1


Finally, let Dm ⊂ Dm+1 ⊂ · · · ⊂ D2m be any maximal chain in Bn (m, 2m), and define g(t) :=
F (Dm+t ∩ [2m]) − t for 0 ≤ t ≤ m. Then g(0) = F (Dm ∩ [2m]) ≥ 0 and g(m) = F (D2m ∩ [2m]) −
m ≤ 0. Because Dm+t ∩ [2m] ⊆ Dm+t+1 ∩ [2m] and F is monotone under inclusion, we have
g(t + 1) − g(t) ≥ −1 for every 0 ≤ t < m. Since g is integer-valued, there exists t∗ ∈ {0, . . . , m}
with g(t∗ ) = 0, i.e., F (C) = t∗ where C := Dm+t∗ ∩ [2m]. Letting Cj ⊂ · · · ⊂ Ck be the color
chain containing C and setting Z := Dm+t∗ \ [2m], we have |C| = j + F (C) = j + t∗ and hence
|Z| = |Dm+t∗ | − |C| = m − j. Thus Dm+t∗ = C ∪ Z ∈ C. Therefore C is a cutset in Bn (m, 2m)
covered by ∆n (m) chains, proving hn (m, 2m) ≤ ∆n (m).

4

Analytical Proof of Theorem 1

The cases m = 0 and m = 1 are immediate or already established:

5


 For m = 0, every maximal chain of Bn (0, l) contains ∅, so {∅} is a cutset of width 1. Thus
gn (0, l) = hn (0, l) = 1 = ∆n (0) = ∆n−1 (0) for all n ≥ 1, and we take N0 (0) = 1.
 For m = 1, Corollary 3 of [3] gives gn (1, l) = n − 1 = ∆n (1) for 2 ≤ l ≤ n − 2 and
gn (1, n − 1) = n − 2 = ∆n−1 (1) for all n ≥ 5. Together with Proposition 3 (giving hn (1, l) ≤
n − 1 for 2 ≤ l ≤ n − 1), this establishes all three parts for m = 1 with N0 (1) = 5.

Assume now that m ≥ 2. Set
  

n
n
k := ∆n (m) − 1 =
−
− 1,
m
m−1

n
and define the common sequence um (k) = m
, ui+1 (k) = ∂n−i (ui (k) − k) for m ≤ i ≤ n − m − 2
(which agrees with the u-sequence of the constant profile k on [m, l] at every i ≤ l), and ys :=
um+s (k)−k for 0 ≤ s ≤ n−2m−1. Our proof of Part (1) establishes ys > 0 for all 0 ≤ s ≤ n−2m−1
whenever n ≥ N1 (m) (where N1 (m) ≥ 100m2 is the explicit threshold constructed in Lemma 8).
For 0 ≤ s ≤ m − 1, we track ys via a canonical
binomial decomposition (Lemmas 4 to 8); at

1 n
s = m we achieve the launch bound ym ≥ 2 m ; and, provided this launch bound holds, Lemma 10
preserves ys > 0 for all m ≤ s ≤ n − 2m − 1 whenever n ≥ 100m2 .

4.1

Exact Pairing Decomposition and KKR Building Blocks

Lemma 4 (Exact Pairing Decomposition of

n
m−1 ). Fix an integer s ≥ 0.


Define a sequence of

(s)
multisets Mj of non-negative integers and positive integers Ds,j , Ts,j recursively as follows:
(s)

 Set M0

= {0} and Ds,0 = s + 1.
(s)

(s)

(s)

 Given Mj , let Ts,j = |Mj |, list the elements of Mj

(with multiplicity) in non-decreasing

(s)
order as u0 ≤ u1 ≤ · · · ≤ uTs,j −1 , define Mj+1 as the multiset union of the intervals {uq +
1, uq + 2, . . . , Ds,j + q} over 0 ≤ q ≤ Ts,j − 1, and set Ds,j+1 = Ds,j + Ts,j + 1.
(s)

Notice that Mj , Ds,j , Ts,j do not depend on m or n. For any m ≥ 1, define the run polynomials
in Q[n] by
Ts,j −1 

Bs,j (n, m) :=

X
q=0

n − Ds,j − q
m−1−j


 

n − Ds,j + 1
n − Ds,j − Ts,j + 1
=
−
.
m−j
m−j

Then:
(s)

1. For every j ≥ 0, every u ∈ Mj

satisfies 0 ≤ u ≤ Ds,j − 1.

2. For every j ≥ 0, we have Ts,j ≥ 1 and
Ts,j −1

Ts,j+1 ≥

X


(q + 1) =

q=0


Ts,j + 1
;
2

moreover Ts,3 ≥ 6 for all s ≥ 0, yielding the doubly exponential lower bound Ts,3+t ≥ 2 · 32
for all t ≥ 0.

6

t


3. For every m ≥ 1, the exact polynomial identity


n
m−1


=

m−1
X

Bs,j (n, m)

j=0

holds in Q[n] (with zero remainder).
(0)

(1)

4. For every j ≥ 0, Mj+1 = {u + 1 : u ∈ Mj }, D0,j+1 = D1,j + 1, and T0,j+1 = T1,j .
5. For every j ≥ 0, Ds,j = s + 1 + j +

Pj−1

i=0 Ts,i .

(s)

Proof. (1) Base case j = 0: M0 = {0} and Ds,0 = s + 1 ≥ 1. For the inductive step, every
(s)
v ∈ Mj+1 satisfies 1 ≤ v ≤ Ds,j + q ≤ Ds,j + Ts,j − 1 = Ds,j+1 − 2 < Ds,j+1 .
(2) By (1), uq ≤ Ds,j − 1, so the interval {uq + 1, . . . , Ds,j + q} has length Ds,j + q − uq ≥ q + 1.

Summing over 0 ≤ q ≤ Ts,j − 1 yields Ts,j+1 ≥ Ts,j2+1 , and Ts,0 = 1 gives Ts,j ≥ 1 for all j ≥ 0 by
(s)

induction. Direct evaluation gives Ts,0 = 1, Ts,1 = s+1, and M1 = {1, . . . , s+1} with Ds,1 = s+3.
At step j = 1, each uq = q + 1 (0 ≤ q ≤ s) generates {q + 2, . . . , s + 3 + q} of length s + 2, so
(0)
Ts,2 = (s + 1)(s + 2). For s = 0, M2 = {2, 3} and D0,2 = 5, generating {3, 4, 5} and {4, 5, 6}, so
T0,3 = 6. For s ≥ 1, Ts,2 = (s + 1)(s + 2) ≥ 6, so Ts,3 ≥ 72 = 21 > 6. Thus Ts,3 ≥ 6 for every
t
s ≥ 0. Since Ts,j+1 /2 ≥ Ts,j (Ts,j + 1)/4 ≥ (Ts,j /2)2 , induction on t ≥ 0 gives Ts,3+t /2 ≥ 32 , i.e.,
t
Ts,3+t ≥ 2 · 32 .
(3) For any integers n ≥ Ds,j + Ts,j − 1 and r ≥ 0, the hockey-stick identity gives

 
 DX

s,j +q 
n − uq
n − Ds,j − q
n−v
−
=
.
r+1
r+1
r
v=uq +1

Summing over 0 ≤ q ≤ Ts,j − 1 yields the step conservation identity
X n − v 
X n − u
= Bs,j (n, m) +
r
r+1
(s)
(s)
v∈Mj+1

u∈Mj

with r =P
m − 2 − j. Applying
j = 0, 1, . . . , m− 2 (empty range when
m = 1) reduces
P this forn−u
m−2
n−Ds,m−1 −q 
n−u
n
=1=
, the final sum equals
(s)
j=0 Bs,j (n, m)+
0 . Since
0
m−1 to
0
u∈M
m−1

Ts,m−1 = Bs,m−1 (n, m). As the identity holds for all sufficiently
large

 integers
 n, it holds in Q[n].
n−D+1−q
n−D−q
n−D−q
The telescoping identity for Bs,j follows from
− r+1 =
.
r+1
r
(0)

(0)

(1)

(4) At j = 0, M0 = {0} and D0,0 = 1, so M1 = {1} = {u + 1 : u ∈ M0 } and D0,1 = 3 =
D1,0 + 1. Shifting every offset and D by +1 preserves ordering, multiplicities, and interval lengths,
yielding (4) by induction on j.
(5) Immediate by telescoping Ds,i+1 − Ds,i = Ts,i + 1 from i = 0 to j − 1.
Lemma 5 (KKR Concatenation, Hockey-Stick Runs, and Offset Telescoping).
1. (Concatenation.)
Let r ≥ 1, 1 ≤ p ≤ r, and δ ∈ Z≥0 . Suppose x has a valid r-binomial representation of length
ap
p ending at upper parameter ap , and suppose either (a) p < r and 0 ≤ δ < r−p
, or (b)
p = r and δ = 0. Then x + δ has a valid r-binomial representation formed by concatenating
that of x with the (r − p)-binomial representation of δ (empty when δ = 0), and hence
∂r (x + δ) = ∂r (x) + ∂r−p (δ).
7


2. (Hockey-stick run.) For integers b > L ≥ s ≥ 1, the sum
    b−L−1
X b − 1 − q  b−L−1
X b − 1 − q 
b
L
−
=
=
s
s
s−1
b−s−q
q=0

q=0


b


L

is the unique (b − s)-binomial representation of s − s , and its exact lower shadow is
    
 

b
L
b
L
∂b−s
−
=
−
.
s
s
s+1
s+1
3. (Truncated pairing sum and offset identity.) For integers m ≥ 2 and 0 ≤ s ≤ m − 1, define
Ss (n, m) :=

m−1−s
X
j=0

Bs,j (n, m),

ps :=

m−1−s
X

boff
s := m + ps ,

Ts,j ,

bs := n − boff
s .

j=0


s,j −q
For every integer n ≥ m + s + ps + 1, writing each term n−D
in complement form
m−1−j

n−Ds,j −q
with rt = n − m − s − t (0 ≤ t < ps ) produces the unique (n − m − s)-binomial
rt
representation of Ss (n, m) of length ps ≥ 1. Its final upper parameter is aps −1 = n − (m +
ps − 1) = bs + 1, its remaining lower parameter is rs′ := n − m − s − ps = bs − s identically,
and its exact lower shadow is

s,j −1 
m−1−s
X TX
n − Ds,j − q
poly
∂n−m−s (Ss (n, m)) = ∂
(Ss (n, m)) :=
.
m−j
j=0

q=0

Proof. (1) If δ = 0, the suffix is empty and the identity holds trivially (using ∂0 (0) = 0 when
p = r). If p < r and δ > 0, then the (r − p)-binomial representation of δ is non-empty, its first
 lower
ap
parameter is r − p, and its head upper parameter is strictly less than ap because δ < r−p
. Thus
concatenating the two lists preserves strict decrease of upper parameters and consecutive decrease
of lower parameters, giving the unique r-binomial representation of x + δ. The shadow formula
follows by additivity. (Formalized in Lean as kkr concat, evalKKR append, shadowKKR append,
and kkr unique.)
(2) Since b > L ≥ s ≥ 1, the length len = b − L satisfies 1 ≤ len ≤ b − s. The upper parameters
b − 1 − q strictly decrease, the lower parameters b − s − q decrease by 1 starting at b − s and
 ending
b−1−q
at L − s + 1 ≥ 1, and (b − 1 − q) − (b − s − q) = s − 1 ≥ 0. By symmetry b−1−q
=
b−s−q
s−1 , and the
hockey-stick identity evaluates both the sum and its shadow. (Formalized in Lean as runKKR valid,
runKKR eval, and runKKR shadow.)
(3) Index all ps terms of Ss (n, m) consecutively by t = 0, . . . , ps − 1, where term t lies in
run j at position q ∈ {0, . . . , Ts,j − 1}. Set at = n − Ds,j − q and rt = n − m − s − t. Since
Ds,j+1 = Ds,j + Ts,j + 1 > Ds,j + Ts,j − 1, the upper parameters at strictly decrease. Moreover,
a0 − r0 = (n − (s + 1)) − (n − m − s) = m − 1. Advancing within a run increments both Ds,j + q
and t by 1, leaving at − rt unchanged; advancing from run j to run j + 1 increases Ds,j + q by 2
and t by 1, decreasing at − rt by 1. Hence at − rt = m −
s≥ 0 for every
 1 − j a≥
 term.
 Because
at
at
at
t
n ≥ m + s + ps + 1, every rt ≥ 2 ≥ 1. Symmetry yields rt = m−1−j and rt −1 = m−j . Finally,
by Lemma 4(5) at j = m − 1 − s,
Ds,m−1−s + Ts,m−1−s − 1 = (s + 1) + (m − 1 − s) +

m−1−s
X

Ts,i − 1 = m + ps − 1,

i=0

so aps −1 = n − m − ps + 1 = bs + 1 and rs′ = (n − m − s) − ps = bs − s. Note also that ps ≥ Ts,0 = 1.
(Offset telescoping formalized in Lean as iterPair D telescope and offset identity.)
8


4.2

Polynomial Residual Bound and Pure-Integer Shadow Drop

Lemma 6 (Residual Degree Bound and R0 ≡ 0). For integers m ≥ 2 and 0 ≤ s ≤ m − 2, define
the polynomial residual in Q[n] by
Rs (n, m) := ∂ poly (Ss (n, m)) − ∆n (m) − Ss+1 (n, m).
Then degn Rs (n, m) ≤ s (with the convention deg 0 = −∞), Rs (n, m) has integer coefficients in
the binomial basis { ni }si=0 , and R0 (n, m) ≡ 0 identically for every m ≥ 2.
Proof.
 shift-up operator S : Q[n] → Q[n] defined on the binomial basis
 Q-linear
 Consider the
n
. For any integers a ≥ 1 and k ≥ 0, generalized Vandermonde’s identity
{ nk }k≥0 by S( nk ) = k+1
 Pk
 


n−a
−a n
gives k = i=0 k−i i (with integer coefficients −a
= (−1)j a+j−1
∈ Z), hence
j
j

S

n−a
k


 X
  
 

k 
k+1 
X
−a
n
−a
n
n−a
−a
=
=
=
−
.
k−i i+1
k+1−j
j
k+1
k+1
i=0

j=1


P
−a
∈ Z is independent of n, writing Es (n, m) := m−1
= (−1)k+1 a+k
Since k+1
j=m−s Bs,j (n, m) so
k+1

n
that Ss (n, m) = m−1 − Es (n, m) (by Lemma 4(3)), linearity yields
∂

poly

 
n
(Ss (n, m)) = S(Ss (n, m)) + Cs,m =
− S(Es (n, m)) + Cs,m ,
m


Pm−1−s PTs,j −1
m−j Ds,j +q+m−1−j ∈ Z is independent of n. Subtracting
where Cs,m =
(−1)
q=0
j=0
m−j

n
n
n
− Es+1 (n, m) gives
and Ss+1 (n, m) = m−1
− m−1
∆n (m) = m
Rs (n, m) = Es+1 (n, m) − S(Es (n, m)) + Cs,m .
Every binomial term in Es has lower index m−1−j ≤ s−1, so degn Es ≤ s−1 and degn S(Es ) ≤ s;
similarly degn Es+1 ≤ s. Thus degn Rs ≤ s. Moreover,
since Es and Es+1 are integer linear

n−a
combinations of generalized binomial polynomials
(a ≥ 1, k ≥ 0), each of which expands in
k

∈
Z,
and
S preserves integrality in the binomial
the binomial basis with integer coefficients −a
j
basis while Cs,m ∈ Z, every binomial-basis coefficient of Rs (n, m) is an integer.
n−1
For s = 0, we have B0,0 (n, m) = m−1
, so
∂ poly (S0 (n, m)) =


 m−2
X−1 n − D0,j+1 − q 
X T0,j+1
n−1
+
.
m
m−1−j
j=0

q=0

By Lemma 4(4), T0,j+1 = T1,j and D0,j+1 = D1,j + 1 for all j ≥ 0. Pascal’s identity gives


n−D0,j+1 −q 
1,j −q
0,j+1 −q
− n−D
= − n−D
. Summing over 0 ≤ j ≤ m − 2 and 0 ≤ q ≤ T0,j+1 − 1
m−1−j
m−1−j
m−2−j
yields
∂

poly


 m−1

 
 

X
n−1
n−1
n
n−1
(S0 (n, m)) − S1 (n, m) =
−
B0,j ′ (n, m) =
−
−
.
m
m
m−1
m−1
′
j =1

Because
0.

n
m−1


n−1
− m−1
=

n−1
m−2


and

n−1
m


n−1
− m−2
=

9

n
m


n
− m−1
= ∆n (m), we obtain R0 (n, m) ≡


Lemma 7 (Pure-Integer Shadow-Drop Bound). Let s ≥ 2, A ≥ 1, and boff ≥ 0 be integers, and set


2s
off
2
off
s2 +2s
s+1
N4 (s, A, b ) := max 2s , 2b , 2s +
, 2
(sA)
.
s+1

n
Suppose n ≥ N4 (s, A, boff ) and 1 ≤ D ≤ A s−1
, and let L be the least integer ≥ s such that


n
L
L
off
D ≤ s . Then L < b := n − b and s+1 ≤ s .


Proof. Since s ≥ 2, we have Ls → ∞ as L → ∞, so a least integer L ≥ s with D ≤ Ls exists.
2
s+1 ≥ 24s s (for s ≥ 2, A ≥ 1), we have 2s < n/2 ≤
Case 1: L ≤ 2s. Since n ≥ 2s +2s (sA)

L
2s
n
off
n − b = b. Also s+1 ≤ s+1 ≤ n ≤ s (since s ≤ n − 1).


n
Case 2: L ≥ 2s + 1. By minimality of L, L−1
< D ≤ A s−1
. For each 0 ≤ i ≤ s − 1, we have
s
L − 1 − i ≥ L − s ≥ L/2, hence


 s s−1
s−2
Y
Y
L−1
n
L
≤
(L − 1 − i) = s!
< s!A
= sA
(n − i) ≤ sA ns−1 ,
s
s−1
2
i=0

i=0

so Ls < 2s sA ns−1 . Since s ≥ 2, we have s2 + 2s ≥ 2s + 4 > 2s, so n ≥ 22s sA, giving Ls < (n/2)s
and hence L < n/2 ≤ n − boff = b. Raising Ls < 2s sA ns−1 to the (s + 1)-th power yields
 s s
n
s+1 s
s s+1
s
s+1 s2 −1
−s s2
(L ) = (L )
< (2 sA) n
≤2 n =
2
2

by n ≥ 2s +2s (sA)s+1 . Taking positive s-th roots gives Ls+1 < ns /2. On the other hand, since
n ≥ 2s2 , Bernoulli’s inequality (1 − x)s ≥ 1 − sx gives
s!

  s−1


Y
s s
n
s2
ns
=
(n − i) ≥ (n − s)s = ns 1 −
≥ ns 1 −
≥
.
s
n
n
2
i=0


L


Therefore (s + 1)! s+1 ≤ Ls+1 < ns /2 ≤ s! ns , and hence

4.3

L
s+1


<

n
s .


Staircase Induction and LYM Survival

Lemma 8 (Staircase Induction from Level m to Level 2m). For every integer m ≥ 2, there exist
explicit computable integers c0 , c1 , . . . , cm−1 with cs ≥ boff
s (and c1 ≤ c2 ≤ · · · ≤ cm−1 ) and an
2
explicit threshold N1 (m) ≥ 100m such that for every n ≥ N1 (m):

s
1. For all 0 ≤ s ≤ m − 1, ys ≥ Ss (n, m) + n−c
(in particular, ys > 0).
s

n
2. At level 2m (i.e., s = m), ym ≥ 21 m
.
off
Proof. We construct cs and lower bounds on N1 (m) recursively. Write boff
s = m+ps and bs = n−bs
as in Lemma 5(3).


n
n
n
n
Base step s = 0. We have y0 = um (k)−k = m
−( m
− m−1
−1) = m−1
+1 = S0 (n, m)+ b00 ,

n
since S0 (n, m) = m−1
by Lemma 4(3). Thus c0 := boff
0 satisfies (1) with equality.
′
Step s = 0 →
+
 1. For
 n ≥b0m
 p0 + 1, Lemma 5(1,3) applies with r =b0n − m, bp0 = p0 , r0 = b0 ≥ 1,
b0
b0
+1
and δ = 1 = b0 = 0 < b0 (since b0 ≥ 1). Its lower shadow is b0 −1 = 1 = b0 , so

um+1 (k) = ∂n−m (y0 ) = ∂ poly (S0 (n, m)) + b0 .
10


Subtracting k = ∆n (m) − 1 and using R0 (n, m) ≡ 0 (Lemma 6) yields
y1 = S1 (n, m) + b0 + 1.

P
b1
By Lemma 4(4), p0 = T0,0 + j=1 T0,j = 1+ m−2
j=0 T1,j = 1+p1 , so b0 +1 = n−m−p1 = b1 = 1 .
Thus c1 := boff
1 satisfies (1) with equality.

s
Step s → s + 1 for 1 ≤ s ≤ m − 2 (when m ≥ 3). Suppose ys ≥ Ss (n, m) + n−c
with cs ≥ boff
s .
s


bs
n−cs
Set Ds := s − s .


s
= bss . Since n ≥
 If cs = boff
0 and n−c
s (which always holds at s = 1), then Ds =
s


s
is a valid single< bbss +1
m + s + ps + 1, we have bs ≥ s + 1, so bs − s ≥ 1 and bss = bsb−s
 −s

bs
bs
term (bs − s)-binomial representation whose shadow is bs −s−1 = s+1 . Lemma 5(1,3) then


Ls
bs
= 0).
with zero shadow drop (put Ls := 0, so s+1
gives um+s+1 (k) ≥ ∂ poly (Ss (n, m)) + s+1
Pm−1

 If cs > boff
s (which can only occur for s ≥ 2), telescoping gives
cs −boff
s 

Ds =

X
q=1

bs − q
s−1


≤ As


n
,
s−1

As := cs − boff
s ≥ 1.

off
Ensuring n ≥ cs + s gives n − cs ≥ s, so Ds ≥ 1. For n ≥ N4 (s,
 As , bns ), Lemma 7
Ls
Ls
yields an integer Ls with s ≤ Ls < bs such that Ds ≤ s and s+1 ≤ s . Then ys ≥


Ss (n, m) + bss − Lss . Because Ls ≥ s and bs > s, the concatenation threshold at rank
rs′ = bs − s holds:
      
 

bs
Ls
bs
bs + 1
bs + 1
−
<
<
=
.
s
s
s
s+1
bs − s

Monotonicity of ∂n−m−s and Lemma 5(1,2,3) therefore give

 

bs
Ls
poly
um+s+1 (k) ≥ ∂
(Ss (n, m)) +
−
.
s+1
s+1
In both cases (with

Ls
s+1


≤

n
s ), subtracting k = ∆n (m) − 1 yields


 

bs
Ls
ys+1 ≥ Ss+1 (n, m) +
−
+ Rs (n, m) + 1.
s+1
s+1

Ps
n
By
with
integer
coefficients αs,i ∈ Z. Setting Ms :=
i=0 αs,i i


Ps Lemma 6, Rs (n, m) =
n
n
|α
|
∈
Z
,
for
all
n
≥
2s
we
have
≤
for
0
≤ i ≤ s, hence |Rs (n, m)| ≤ Ms ns and
s,i
≥0
i=0
i
s
therefore


 
Ls
n
− Rs (n, m) ≤ (Ms + 1)
.
s+1
s
off
Define cs+1 := max(boff
s+1 , cs , bs + Ms + 2). By telescoping,

 
 cs+1


−boff
s 
X
bs
n − cs+1
bs − q
n − cs+1
−
=
≥ (Ms + 2)
.
s+1
s+1
s
s


q=1

For any integers c ≥ 0, s ≥ 1, and n > s + c, Bernoulli’s inequality yields
 s−1 
 
s
n−c
Y
c
c
sc
s
≥1−
.
=
1−
≥ 1−
n
n−i
n−s
n−s
s
i=0

11

(3)


Hence for n ≥ s + scs+1 (Ms + 2), we obtain (Ms + 2) n−css+1 ≥ (Ms + 1) ns , and consequently


n − cs+1
n − cs+1
.
+ 1 > Ss+1 (n, m) +
ys+1 ≥ Ss+1 (n, m) +
s+1
s+1

off
Final step s = m−1 → m. Here Sm−1 (n, m) = Bm−1,0 (n, m) = n−m
m−1 , pm−1 = 1, bm−1 = m+1,
and bm−1 = n − m − 1.


n−2
n−2
 If m = 2, then s = 1, c1 = boff
+ n−3
+ n−3
1 = 3, and y1 =
1
1 . Thus u4 (k) =
2
2 , and
expanding directly gives

 
    
n−2
n−3
n
n
n2 − 9n + 20
y2 =
+
−
+
+1=
.
2
2
2
1
2
√


2
17+ 129
1 n
Since y2 − 12 n2 = n −17n+40
has
larger
root
<
15,
we
have
y
≥
2
4
2
2 2 for all n ≥ 15,
and in particular for all n ≥ 100m2 = 400.

 If m ≥ 3, then s = m − 1 ≥ 2. Applying the same shadow-drop

 step (using Lemma 7 if
n
cm−1 > m + 1, or zero drop if cm−1 = m + 1) gives Lm−1
≤
m
m−1 and


 
 


 

n−m
n−m−1
Lm−1
n−m−1
n
u2m (k) ≥
+
−
≥2
−
.
m
m
m
m
m−1


n
n
Subtracting k = m
− m−1
− 1 yields

  
n−m−1
n
ym ≥ 2
−
+ 1.
m
m
For n ≥ 100m2 , inequality (3) with s = m and c = m + 1 > 0 gives

n−m−1
m(m + 1)
2m2
3
m
≥
1
−
≥
1
−
> ,
n
2
n−m
99m
4
m

 1 n
n
so 2 n−m−1
−
m
m ≥ 2 m , proving (2).
Taking N1 (m) to be the maximum of 100m2 , m + s + ps + 1 and cs + s for 0 ≤ s ≤ m − 1,
off
off
N4 (s, As , boff
s ) for every s ∈ [2, m − 1] with cs > bs (where As := cs − bs ), and s + scs+1 (Ms + 2)
for 1 ≤ s ≤ m − 2 gives an explicit, finite, computable threshold (with N1 (2) = 400).
Remark 9. In Lemma 8, we have c0 = c1 + 1 (since p0 = p1 + 1), while c1 ≤ c2 ≤ · · · ≤ cm−1 holds
by definition.
Lemma10 (Universal Launch and LYM Survival). Let m ≥ 2 and n ≥ 100m2 . If ym = u2m (k) −
n
, then ul (k) > k for every integer l with 2m ≤ l ≤ n − m − 1.
k ≥ 12 m
n
Proof. Set a := n − m and K := ⌊n/(4m)⌋. Since n ≥ 100m2 and m ≥ 2, we have 20m
≥ 5m ≥
10 > 1, so
 n

n
n
n
K≥
−1=
+
−1 ≥
.
4m
5m
20m
5m
Also K ≤ n/(4m) < n − 2m = a − m.

12


Step 1: Launch from level
2m to level
2m + 1. By
and
 a−K
 Lemma 5(2) with b = a = n − m,a s = m,

PK−1
a
a−1−q
a−K
L = a − K, the integer m − m = q=0 m−1 has (n − 2m)-binomial shadow m+1 − m+1 .
Moreover,


n
a−K
a
K m−1
Km
n/4
1
m − m
 =
≤
≤
= ,
n
n
n
−
m
+
1
n/2
2
m
m


a
so ym ≥ m
− a−K
m . By monotonicity of ∂n−2m ,

 

a
a−K
u2m+1 (k) = ∂n−2m (ym ) ≥
−
.
m+1
m+1
Step 2: Density bound at level 2m + 1. For every 2m + 1 ≤ i ≤ n − m − 1, define
!
ui (k) − k

βi := min 1,
.
a
n−i
a
n−i

At i = 2m + 1, we have n − i = a − m − 1, so
u2m+1 (k) − k

>1−
a
m+1


=

a
m+1 . Using k <

a−K
m+1
 − ρ1 ,
a
m+1


n
m ,


n
m 
.
a
m+1


ρ1 :=

1
For the first subtracted term, since K/a ≥ n/(5m)
= 5m
and 1 − x ≤ e−x for all x ∈ R,
n


a−K
m
Y
a−K −j
K m+1
1 m+1
m+1
 =
≤ 1−
≤ 1−
≤ e−(m+1)/(5m) ≤ e−1/5 .
a
a
−
j
a
5m
m+1
j=0


Because e1/5 > 1 + 15 = 65 , we have 1 − e−1/5 > 61 .
n
a
To bound ρ1 and ρ2 := m
/ m+2
, observe that for m ≥ 2 and n ≥ 100m2 :
 By (3) with s = c = m > 0,

(ma )
(n)
m2
1
98
≥ 1 − n−m
≥ 1 − 99
= 99
> 56 , so ma < 56 .
n
(m)
( m)

1
1
 Since 2m + 1 ≤ 52 m ≤ 45 m2 ≤ 80
n < 10
n, both a − m = n − 2m and a − m − 1 = n − 2m − 1
9
exceed 10 n.

 Since m ≥ 2, we have m + 1 ≤ 32 m and m + 2 ≤ 2m.

Therefore
m+1
ρ1 =
·
a−m
and
nρ2 = n ·

n
(3/2)m 6
2m
2
1
m
· =
≤
≤
,
a ≤
(9/10)n 5
n
100m
100
m


m+2
2m
2m
40 m2
40
2
· ρ1 ≤ n ·
·
=
·
≤
= .
a−m−1
(9/10)n n
9
n
900
45

1
47
Consequently u2m+1a(k)−k > 61 − 100
= 300
> 18 , and thus β2m+1 ≥ 18 .
(m+1)
Step 3: LYM survival up to level n − m − 1. Recall the LYM shadow inequality: for any integers
1 ≤ r ≤ a and 0 ≤ x ≤ ar ,
∂r (x)
x
 ≥ a
a
r−1

r

13


(equivalently, rx ≤ (a−r+1)∂r (x), proved by direct induction on the Kruskal-Katona representation


a
in Lean as kkr lym). For any 2m+1 ≤ i ≤ n−m−2, write
r
=
n−i
and
set
x
:=
min
,
u
(k)−k
.
i
i
r

Assuming inductively that βi > 0, we have xi = βi ar ≤ ui (k) − k, so by monotonicity and LYM,


a
.
ui+1 (k) = ∂r (ui (k) − k) ≥ ∂r (xi ) ≥ βi
r−1
≥ βi − ka , and since βi ≤ 1, we deduce
Hence ui+1 (k)−k
a
(r−1
)
(r−1)
βi+1 ≥ βi −

k
a
n−i−1

.

Summing from i = 2m + 1 to l − 1 (for any 2m + 1 ≤ l ≤ n − m − 1), the index t = n − i − 1 runs
over a subset of {m + 1, m + 2, . . . , a − m − 2}. There are exactly a − 2m − 2 < n terms in the full
a
index set; the single boundary term t = m + 1 is bounded by k/ m+1
< ρ1 , while every remaining


a
a
term satisfies m + 2 ≤ t ≤ a − m − 2 and therefore t ≥ m+2 by unimodality and symmetry of
binomial coefficients. Thus


a−m−2
X k
1
1
2
1
49
127
1

βl ≥ β2m+1 −
− (ρ1 + nρ2 ) ≥ −
+
= −
=
> 0.
a >
8
8
100 45
8 900
1800
t
t=m+1

(Checking inductively for l = 2m + 1, . . . , n − m − 1 confirms βl > 0 at every step, since each
partial sum is at most the full sum.) Hence ul (k) > k for all 2m + 1 ≤ l ≤ n − m − 1, and
u2m (k) − k = ym > 0 by hypothesis.

4.4

Completion of the Proof of Theorem 1

Proof of Theorem 1. For m = 0, take N0 (0) = 1; for m = 1, take N0 (1) = 5 (by [3, Corollary 3]
and Proposition 3). For m ≥ 2, let N1 (m) be the explicit threshold from Lemma 8, and define
N0 (m) := max(N1 (m) + 1, 4m + 4).
(Note that N1 (m) ≥ 100m2 > 4m + 4 already for m ≥ 2, so N0 (m) = N1 (m) + 1.)
Proof of (1) and (3). Let n ≥ N1 (m) and 2m ≤ l ≤ n − m − 1. Lemmas 8 and 10 give
ui (k) > k for all m ≤ i ≤ n − m − 1, where k = ∆n (m) − 1. In particular ul (k) > k, so by [3,
Theorem 6], gn (m, l) ≥ ∆n (m). On the other hand, Proposition 3 proves hn (m, l) ≤ ∆n (m) for all
2m ≤ l ≤ n − m. Since gn (m, l) ≤ hn (m, l), we conclude gn (m, l) = hn (m, l) = ∆n (m).
Proof of (2). Let n ≥ N0 (m), so n − 1 ≥ N1 (m) and n ≥ 4m + 4. By Part (1) applied to n − 1,
we have gn−1 (m, l) = ∆n−1 (m) for all 2m ≤ l ≤ n − m − 2.
 If n = 2t + 1 is odd, take l = t. Since n ≥ 4m + 4, we have 2m ≤ t ≤ n − m − 2, m ≤ t < n/2,
and n/2 − 1 < t ≤ n − m − 2. Propositions 7 and 10 of [3] give gn−1 (m, t) ≤ gn (m, n − m) ≤
gn−1 (m, t), hence gn (m, n − m) = ∆n−1 (m).
 If n = 2t is even, take l1 = t − 1 and l2 = t. Since n ≥ 4m + 4, both l1 and l2 lie in
[2m, n − m − 2], with m ≤ l1 < n/2 and n/2 − 1 < l2 ≤ n − m − 2. Propositions 7 and 10
of [3] give gn−1 (m, l2 ) ≤ gn (m, n − m) ≤ gn−1 (m, l1 ), hence gn (m, n − m) = ∆n−1 (m).

(This exact parity argument is formalized in Lean as part2 from part1.) Finally, ∆n−1 (m) =
gn (m, n − m) ≤ hn (m, n − m) ≤ ∆n (m) follows from gn ≤ hn and Proposition 3.
14


5

Finite Exact Computations and Pairing Data

Theorem 1 is proved purely analytically for all m ≥ 0 and all n ≥ N0 (m). Separately, we ran an
exact zero-float Python verifier (scripts/verify zero float.py, using only integer arithmetic,
//, math.comb, fractions.Fraction, and sympy) to check benchmark tables, the replacement
upper-bound construction for 1 ≤ m ≤ 4, pairing sequences, polynomial identities on finite ranges,
and finite phase-transition thresholds for small m.

5.1

Benchmark Table of Bajnok and Shahriari (2000)

Table 1 reproduces the exact values of g100 (4, l) reported in [3, p. 10] via Theorem 6 (where the
original table combines 8 ≤ l ≤ 95 into a single entry 3759525; we list its first representative l = 8).
Note that n = 100 lies four above the observed finite transition n = 96 for l = n − m − 1 (Table 3).
Table 1: Exact values of g100 (4, l) computed by scripts/verify zero float.py via [3, Theorem 6].

5.2

l

g100 (4, l)

4
5
6
7
8
96

3921225
3764376
3759624
3759526
3759525
3607527

Initial Pairing Constants

Table 2 lists the first six values of (D0,j , T0,j ) from Lemma 4. By Lemma 4(4), the s = 1 sequence
satisfies D1,j = D0,j+1 −1 and T1,j = T0,j+1 , giving (D1,j , T1,j ) for 0 ≤ j ≤ 4. Note that the sequence
T0,j = 1, 1, 2, 6, 36, 876, . . . coincides with the first differences of the Hamilton numbers Hj :=
P
P
Hj 
m−j+1
1 + i<j T0,i (specializing Lemma 4(3) to n = m − 1 yields Hm = 2 + m−1
j=1 (−1)
m−j+1 ,
matching Proposition 4.2(c) of Ananyan and Hochster [1]); the present work introduces their pairing
realization and application to truncated Boolean cutsets.
Table 2:
Exact pairing parameters (D0,j , T0,j ) for 0
scripts/verify zero float.py.
j

D0,j

T0,j

0
1
2
3
4
5

1
3
5
8
15
52

1
1
2
6
36
876

15

≤

j

≤

5 computed by


5.3

Finite Phase-Transition Thresholds

Table 3 records the computed finite thresholds at which gn (m, l) = ∆n (m) begins to hold on the
checked finite ranges within the admissible domain 2m ≤ l ≤ n − m − 1 (so n ≥ 3m + 1 for
l = 2m; outside this domain, note that g3 (1, 2) = 2 = ∆3 (1) and at the symmetric endpoint
l = n − m we have g6 (2, 4) = 9 = ∆6 (2)). For m = 2, the full-range equality gn (2, n − 3) = ∆n (2)
holds at n = 7, fails on the finite window n ∈ {8, 9, 10, 11, 12}, and holds for every checked
13 ≤ n ≤ 60; for l = 2m = 4 within the admissible range n ≥ 7, gn (2, 4) = ∆n (2) holds for
every checked 7 ≤ n ≤ 60 (and g6 (2, 4) = 9 = ∆6 (2) also holds at n = 6; under the extended
definition l = n − m + 1, complement symmetry gives g5 (2, 4) = g5 (1, 3) = 4 < 5 = ∆5 (2)). The
reported numbers for m = 1 through 5 are exact within the finite search windows explicitly tested
by scripts/verify zero float.py (starting at n = 4, 6, 15, 88 for m = 1, 2, 3, 4, and checking
transition endpoints 1838, 1839, 1840 plus 1841 ≤ n ≤ 1845 for m = 5); they do not by themselves
prove global stabilization beyond those ranges, which is proved analytically by Theorem 1 for all
n ≥ N0 (m).
Table 3: Computed finite phase-transition thresholds (within 2m ≤ l ≤ n − m − 1) for gn (m, 2m) =
∆n (m) and gn (m, n − m − 1) = ∆n (m) (top), and exact certified endpoint pairs [nlo , nhi ] for
gn (m, 2m) where nlo fails and nhi succeeds (bottom).
m

l = 2m

l =n−m−1

1
2
3
4
5

4
7
20
93
1839

4
13
25
96
1841

m

nlo (fails)

nhi (succeeds)

6
7
8
9
10

105
1010
1015
1015
1015

106
1012
1025
1050
10100

A

Finite range / note
Admissible n ≥ 4; gn (1, n − 1) = ∆n−1 (1) from n = 5 [3]
Checked 7 ≤ n ≤ 60 (g6 (2, 4) = ∆6 (2) at l = n − 2); 8..12 fail for n − 3
Checked to n = 40; gn (3, n − 3) = ∆n−1 (3) first at n = 26
Checked to n = 105; gn (4, n − 4) = ∆n−1 (4) first at n = 97
Checked full range 1841 ≤ n ≤ 1845
Test level
l = 2m = 12
l = 2m = 14
l = 2m = 16
l = 2m = 18
l = 2m = 20

Verification Architecture and Honest Scope Labeling

All companion code, verification scripts, tests, CI workflows, and Lean 4.36.0 source files are publicly
archived under the MIT license at
https://github.com/lluiseriksson/bajnok-shahriari-cutset-resolution.
Every claim in this manuscript is separated into four distinct verification layers:
1. Analytical proofs (this manuscript): Theorem 1 (all three parts, for all m ≥ 0 and all
n ≥ N0 (m)) is proved analytically via Proposition 3 and Lemmas 4 through 10, together with
Theorem 6, Corollary 3, and Propositions 7 and 10 of [3].
2. Exact zero-float computation (scripts/verify zero float.py): Audited syntactically
by tests/test all.py to have AST counts (0, 0, 0, 0) for float literals, float() calls, imports from the blacklist {numpy, scipy, mpmath}, and true-division operators (/). Checks
16


shadow fast against element-by-element shadow naive for 1 ≤ r ≤ 10 and 0 ≤ x ≤
min(400, 12
r ); reproduces Table 1; checks full (u, v) equivalence of [3, Theorem 6] against
ul ≤ k for (m, n) ∈ {2} × [5, 15] ∪ {3} × [8, 14], 2m ≤ l < n − m, and k ∈ {∆n (m) −
2, ∆n (m) − 1, ∆n (m)} ∩ Z≥0 ; verifies Lemma 4 polynomial identities for 0 ≤ s ≤ 3 and
s + 1 ≤ m ≤ 5 and Lemma 6 degree bounds (including R0 ≡ 0) for 2 ≤ m ≤ 5 and
0 ≤ s ≤ m − 2 via sympy; verifies exact Fraction inequalities of Lemma 10 at n = 100m2
for m ∈ {2, 3, 4, 5, 6, 8, 10, 12, 16}; verifies Proposition 3’s coordinate monotonicity, chain positions, chain lengths, start counts, and lifted chain counts at n = 3m for 1 ≤ m ≤ 4; checks
the m = 2 identity y2 = (n2 − 9n + 20)/2 and n ≥ 15 threshold for 10 ≤ n ≤ 39; and verifies
Table 3 over the stated finite search windows.
3. High-precision numerical cross-check (scripts/hp
 check.py):

Evaluates
 conservative

a
a−K
n
n
a
lower-bound ratios of Lemma 10 (specifically, ( m+1 − m+1 − m + m−1 )/ m+1
and
ρ1 + nρ2 ) at n = 100m2 for m ∈ {2, 3, 4, 5, 10, 20, 50, 100} using 50-digit mpmath arithmetic.
This is strictly a high-precision numerical cross-check and is not a proof of exactness.
4. Lean 4.36.0 Pure-Init formalization (lean/BajnokShahriari/Basic.lean): Built with
autoImplicit := false and warningAsError := true, zero sorry, zero custom axioms,
and re-checked by lake env leanchecker --fresh BajnokShahriari. Table 4 gives the
complete verbatim list of all 43 audited theorem identifiers from lean/AuditAxioms.lean
together with informal role descriptions (full Lean theorem statements reside in the companion
repository). Every audited theorem depends only on a subset of {propext, Quot.sound} (zero
uses of Classical.choice). Note honestly that the Lean project formalizes the core discrete
combinatorial lemmas (binomial identities, KKR uniqueness/concatenation, hockey-stick run
shadows, the LYM inequality, pairing recursion, offset telescoping, the shift correspondence
underlying R0 ≡ 0, and the abstract Part (2) reduction), rather than formalizing Proposition 3
or Lemmas 6 through 10 end-to-end.

References
[1] T. Ananyan and M. Hochster, Universal lex ideal approximations of extended Hilbert functions
and Hamilton numbers, arXiv:2003.00589 (2020).
[2] B. Bajnok, On the minimum width of a cutset in the truncated Boolean lattice, Congressus
Numerantium 130 (1998), 77-81, arXiv:1512.02978.
[3] B. Bajnok and S. Shahriari, On uniform f -vectors of cutsets in the truncated Boolean lattice,
Combinatorica 20(1) (2000), 1-14, arXiv:1512.02973.

17


Table 4: Complete verbatim list of the 43 audited theorem identifiers (with informal role descriptions) in lean/BajnokShahriari/Basic.lean (Lean 4.36.0, Pure-Init, axioms subset of
{propext, Quot.sound}).
Theorem identifier
binom zero right
binom zero left succ
binom succ succ
binom eq zero of lt
binom self
binom one right
binom mono left succ
binom mono left
binom pos
binom symm
binom absorb step
binom ratio
delta pascal
sumRange congr
binom diff telescope
binom diff eq sum
evalKKR append
shadowKKR append
evalKKR lt binom
kkr unique
kkr concat
runKKR valid
runKKR eval
runKKR shadow
kkr lym
expandOne length
expandList length ge
pairStep length doubly exp
expandOne mem lt
expandList mem lt
pairStep offsets lt D
sumOffsets append
sumOffsets expandOne
pairStep sum conservation
iterPair D telescope
offset identity
expandOne shift
expandList shift
pairStep shiftState
pairing s0 eq shift s1
pairing s0 T eq s1 T
pairing s0 D eq s1 D succ
part2 from part1

Informal role in proof

Base identity n
=1
0
0 
Base identity k+1
=0
Pascal recurrence

Vanishing n
= 0 for n < k
k
Identity n
=1
n
Identity n
=n
1
One-step monotonicity in n
Monotonicity in upper index
Positivity for k ≤
n 
n 
Symmetry n−k
= n
k 

Absorption (k + 1) n+1
= (n + 1) n
k+1
k

n
n
Ratio (k + 1) k+1 = (n − k) k
n 
n
∆n+1 (m + 2) = m+2
− m
(for R0 ≡ 0)
Congruence for finite sums
Hockey-stick expansion for pairing step
Subtractive form of hockey-stick expansion
Additivity of KKR evaluation
Additivity of KKR shadow
Strict upper bound for valid KKR lists
Uniqueness of r-binomial representation
Lemma 5(1) concatenation validity
Lemma 5(2) validity of hockey-stick run
Lemma 5(2) evaluation of hockey-stick run
Lemma 5(2) exact shadow of hockey-stick run
Exact LYM inequality for KKR shadows (Lemma 10)
Length of single pairing expansion
Cumulative lower bound on expanded length
Lemma 4(2) 2Ts,j+1 ≥ Ts,j (Ts,j + 1)
Upper bound on expanded offsets (single term)
Upper bound on expanded offsets (full level)
Lemma 4(1) invariant u < Ds,j
Additivity of offset sums
Single-term offset sum equals hockey-stick sum
Lemma 4(3) per-step conservation identity
Lemma 4(5) offset telescoping
Lemma 5(3) identity bs − rs′ = s
Shift covariance of single pairing expansion
Shift covariance of full level expansion
Shift covariance of pairStep
Lemma 4(4) state shift (s = 0 vs s = 1)
Lemma 4(4) T0,j+1 = T1,j
Lemma 4(4) D0,j+1 = D1,j + 1
Theorem 1(2) reduction from Part (1)

18
