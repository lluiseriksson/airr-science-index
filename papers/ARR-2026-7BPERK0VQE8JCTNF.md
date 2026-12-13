# Exact 21.65x Window Compression, Infinite-Support Farkas Rigidity and Mode-Gap Blowup, and Complete Normalized-Matching Dichotomy for the Face Lattice of the Permutohedron

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7BPERK0VQE8JCTNF/](https://airr.science/papers/ARR-2026-7BPERK0VQE8JCTNF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7BPERK0VQE8JCTNF/ARR-2026-7BPERK0VQE8JCTNF-v1.pdf](https://airr.science/papers/ARR-2026-7BPERK0VQE8JCTNF/ARR-2026-7BPERK0VQE8JCTNF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7BPERK0VQE8JCTNF` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** permutohedron face lattice, ordered set partitions, Hall's marriage theorem, Farkas duality, normalized matching property, LYM posets, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.88/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731785](https://doi.org/10.5281/zenodo.24731785) · **ARK:** [ark:/77985/a1arr20267bperk0vqe8jctnf.v1](https://n2t.net/ark:/77985/a1arr20267bperk0vqe8jctnf.v1)

## How to Cite

> Lluis Eriksson (2026). Exact 21.65x Window Compression, Infinite-Support Farkas Rigidity and Mode-Gap Blowup, and Complete Normalized-Matching Dichotomy for the Face Lattice of the Permutohedron. AIRR.SCIENCE, ARR-2026-7BPERK0VQE8JCTNF (v1). https://airr.science/papers/ARR-2026-7BPERK0VQE8JCTNF/ https://doi.org/10.5281/zenodo.24731785

```bibtex
@article{arr_2026_7bperk0vqe8jctnf,
  author  = {Lluis Eriksson},
  title   = {{Exact 21.65x Window Compression, Infinite-Support Farkas Rigidity and Mode-Gap Blowup, and Complete Normalized-Matching Dichotomy for the Face Lattice of the Permutohedron}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7BPERK0VQE8JCTNF (v1)},
  url     = {https://airr.science/papers/ARR-2026-7BPERK0VQE8JCTNF/},
  doi     = {10.5281/zenodo.24731785},
}
```

## Abstract

In Hall's condition between adjacent levels of the face lattice of the permutohedron (arXiv:2611.34537v1), Rossi proves via local symmetric edge weightings that the Hasse bipartite graph G_j between levels L_j and L_{j+1} of the ordered set-partition poset OP_n (the face lattice of the permutohedron Pi_{n-1}, whose level sizes N_j = j! S(n,j) peak near n/(2 ln 2) approx 0.7213475 n) admits a level-saturating matching outside the asymptotic window (28/39 n, 13/18 n) of width n/234, reports uncertified floating-point LP limits near 75/104 and 0.72135, and poses two open questions: closing or explaining the window around the mode (Open Question 1), and characterizing the failure of the normalized matching property (Open Question 2). We resolve both questions through five self-contained, exact-arithmetic theorems. First (Theorem 2.1), giving a self-contained telescoping-flow derivation of both local weighting frameworks, we construct an exact integer-scaled S_0 = 6 lower rule achieving 104j <= 75n - 104 (17.55x closer to the mode than 28/39) and exact rational upper rules at S = 8 (384j >= 277n + 107) and S = 10 (119211j >= 85993n + 33218, 236.6x closer to the mode than 13/18), compressing Rossi's window from 1/234 to 1/4992 (exact 64/3 = 21.33x at S = 8) and 2447/12397944 (21.65x at S = 10). Second (Theorem 3.1), a five-pair Farkas dual certificate on {(1,1),(1,2),(1,3),(2,2),(4,4)} with strictly positive multipliers (36,24,8,6,1) proves that every nonnegative Case (a) rule of arbitrary (possibly infinite) support S <= infinity obeys lambda <= 75/104, with strict complementary-slackness rigidity uniquely pinning kappa(4,4) = 0, kappa(1,1), kappa(1,2), kappa(1,3), kappa(2,2), and Omega(2), Omega(3), Omega(4). Third (Theorem 3.2), we establish the exact three-stage Case (b) phase transition strictly above the mode (lambda_b^{cond(i)} = 51485/71373 > lambda_{8,8} = 515945/715248 > lambda_{16,1} = 6640212152/9205241777) and prove by induction that for every lambda <= lambda_0:= 721351194/10^9 > 1/(2 ln 2) + 3.673e-6, the monotone lower-bound operator blows up super-exponentially (ubar(s) >= 86 * s!/(17! 2^{s-17})), unconditionally ruling out all bounded-g and finite-support Case (b) rules of any support S <= infinity. Fourth and fifth (Theorems 4.1-4.2), we establish a sharp normalized-matching dichotomy: NMP holds unconditionally at the three extreme levels j = 1, j = n - 1, and j = n - 2 (n >= 4, via an explicit closed-form S_n-invariant flow with shift delta = 1/(12(n-1))), whereas for every fixed j >= 2 NMP fails at the balanced singleton for all n >= ceil(10 j ln(3j)) with exact asymptotic threshold n_0^{sing}(j) = j ln j/(1 - ln 2) + O(j), alongside exact finite witnesses matching Rossi's table and resolving (n = 20, j = 3). All exact rational/integer cores are verified in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero Classical.choice, zero custom axioms) and a zero-float exact-Q/Z Python verifier.

## Full Text

Exact 21.65 Window Compression, Infinite-Support
Farkas Rigidity
and Mode-Gap Blowup, and Complete
Normalized-Matching Dichotomy
for the Face Lattice of the Permutohedron
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
30 November 2026
AIRR: ARR-2026-7BPERK0VQE8JCTNF v1 [math.CO] 30 Nov 2026 airr.science
Abstract
In Hall’s condition between adjacent levels of the face lattice of the permutohedron (arXiv:
2611.34537v1), Rossi proves via local symmetric edge weightings that the Hasse bipartite
graph Gj between levels Lj and Lj+1 of the ordered set-partition poset OPn (the face lattice of
the permutohedron Πn−1, whose level sizes Nj = j! S(n, j) peak near n/(2 ln 2)  0.7213475 n)
admits a level-saturating matching outside the asymptotic window (28/39 n, 13/18 n) of width
n/234, reports uncertified floating-point LP limits near 75/104 and 0.72135, and poses two
open questions: closing or explaining the window around the mode (Open Question 1), and
characterizing the failure of the normalized matching property (Open Question 2). We resolve
both questions completely through five self-contained, exact-arithmetic theorems.
First (Theorem 2.1), giving a self-contained telescoping-flow derivation of both local weight-
ing frameworks, we construct an exact integer-scaled S0 = 6 lower rule achieving 104j 
75n  104 (17.55 closer to the mode than 28/39) and exact rational upper rules at S = 8
(384j  277n + 107) and S = 10 (119211j  85993n + 33218, 236.6 closer to the mode
than 13/18). Together these compress Rossi’s window from 1 234 to 1 4992 (exact 64 3 = 21.33
compression at S = 8) and 2447 12397944 (21.65 compression at S = 10).
Second (Theorem 3.1), a five-pair Farkas dual certificate on f(1, 1), (1, 2), (1, 3), (2, 2), (4, 4)g
with strictly positive multipliers (36, 24, 8, 6, 1) proves that every nonnegative Case (a) rule
of arbitrary (possibly infinite) support S  1 obeys λ  75/104, with strict complementary-
slackness rigidity uniquely pinning κ(4, 4) = 0, κ(1, 1), κ(1, 2), κ(1, 3), κ(2, 2), and Ω(2), Ω(3), Ω(4).
Third (Theorem 3.2), we establish the exact three-stage Case (b) phase transition strictly
above the mode (λcond (i) b = 51485 71373 > λ8,8 = 515945 715248 > λ16,1 = 6640212152 9205241777 ) and prove by induc-
tion that for every λ  λ0 := 721351194 109 > 1 2 ln 2 + 3.673  10−6, the monotone lower-bound
operator blows up super-exponentially (¯u(s)  86  s!/(17! 2s−17)), unconditionally ruling out
all bounded-g and finite-support Case (b) rules of any support S  1 and proving an irre-
ducible barrier on both sides of the mode.
Fourth and fifth (Theorems 4.1–4.2), we establish a sharp normalized-matching dichotomy:
NMP holds unconditionally at the three extreme levels j = 1, j = n  1, and j = n  2 (n  4,
via an explicit closed-form Sn-invariant flow with shift δ = 1 12(n−1) ), whereas for every fixed
j  2 NMP fails at the balanced singleton for all n  d10j ln(3j)e with exact asymptotic
threshold nsing 0 (j) = j ln j 1−ln 2 + O(j), alongside exact finite witnesses matching Rossi’s table
and resolving (n = 20, j = 3). All exact rational/integer cores are verified in standalone zero-
dependency Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero Classical.choice, zero
custom axioms) and a zero-float exact-Q/Z Python verifier.
1

Keywords: permutohedron face lattice; ordered set partitions; Hall’s marriage theorem; Farkas
duality; normalized matching property; LYM posets; Lean 4 formalization.
1 Introduction and Self-Contained Local-Flow Framework
Let OPn denote the poset of ordered set partitions (equivalently, nonempty faces of the (n  1)-
dimensional permutohedron Πn−1 [7]) of [n] := f1, . . . , ng, ranked by the number of blocks
j 2 f1, . . . , ng. The j-th level Lj consists of all j-tuples a = (A1, . . . , Aj ) of pairwise disjoint
nonempty subsets of [n] whose union is [n], and has cardinality Nj = N (n, j) := j! S(n, j), where
S(n, j) is the Stirling number of the second kind. The sequence j 7! N (n, j) is log-concave and
unimodal, attaining its mode near λ∗n where
λ∗ := 1 2 ln 2 2 [ 0.721347520, 0.721347521 ] (1)
(cf. [1, 6]). Between adjacent levels Lj and Lj+1 (1  j  n  1), the Hasse bipartite graph
Gj = (Lj [ Lj+1, Ej ) joins a = (A1, . . . , Aj ) 2 Lj to b = (B1, . . . , Bj+1) 2 Lj+1 (written a  b)
whenever b is obtained from a by splitting a single block Ap of size sp = jApj  2 into an
ordered pair of nonempty subsets (Bp, Bp+1) of sizes (x, y) with x + y = sp. Every b 2 Lj+1 has
constant in-degree deg−(b) = j (merging any adjacent pair (Bt, Bt+1) for 1  t  j), whereas the
out-degree deg+(a) = ∑j p=1(2|Ap|  2) varies dramatically across Lj .
A classical problem in Sperner theory [3, 5] asks whether adjacent levels of a ranked poset ad-
mit a matching saturating the smaller level (Hall’s condition [4], equivalent to the Sperner/Peck
chain-decomposition problem on OPn; cf. Canfield’s disproof of Rota’s conjecture for the un-
ordered partition lattice [2]) and whether the stronger normalized matching property (NMP)
holds:
j∂Sj
Nj+1
 jSj Nj for every S  Lj , (2)
where ∂S := fb 2 Lj+1 : 9 a 2 S, a  bg. By standard max-flow/min-cut duality, Gj has
a matching saturating Lj (resp. Lj+1) if and only if there exists a nonnegative fractional flow
f : Ej ! R≥0 with ∑ b≻a f (a, b) = 1 for all a 2 Lj and ∑ a≺b f (a, b)  1 for all b 2 Lj+1
(resp. ∑ a≺b f (a, b) = 1 and ∑ b≻a f (a, b)  1), while NMP (2) holds if and only if there exists a
nonnegative flow f : Ej ! R≥0 with uniform vertex marginals ∑ b≻a f (a, b) = 1 for all a 2 Lj
and ∑ a≺b f (a, b) = Nj /Nj+1 for all b 2 Lj+1.
In [6], Rossi introduced symmetric local edge-weighting schemes (Cases (a) and (b)) depending
only on the sizes (x, y) of the split pair, proved Hall’s condition outside the asymptotic window
( 28 39 n, 13 18 n) of width 1 234 n  4.2735  10−3n, observed empirical floating-point LP limits near
75/104 (checked up to support S = 16) and 0.72135, and posed two open questions: (1) closing
or explaining the unresolved window around λ∗n, and (2) characterizing when NMP fails on
Gj . We first give a self-contained telescoping derivation of both local-flow frameworks so every
subsequent theorem is completely self-contained.
Lemma 1.1 (Self-Contained Local-Flow Criteria for Cases (a) and (b)). Let 1  j  n  1 and
λ 2 (0, 1).
(a) Case (a) (saturating Lj ). Let κ : N2 ≥1 ! R≥0 be symmetric (κ(x, y) = κ(y, x)) with block
potential Ω(1) := 0 and Ω(s) := ∑s−1 i=1 (s i ) κ(i, s  i) (s  2). Suppose Ω(s) > 0 for all s  2,
Ω is superadditive (Ω(x + y)  Ω(x) + Ω(y) for all x, y  1), the pair inequality
κ(x, y)  Ω(x) + Ω(y) 2 + 1  λ 2 (x + y) (8 x, y  1) (3)
holds, and hmax := sups≥1
( λ
2 s  1 2 Ω(s) ) < 1. Then whenever j  λn  2hmax, the graph Gj
admits a matching saturating Lj .
2

(b) Case (b) (saturating Lj+1). Let K : N2 ≥1 ! R≥0 be symmetric with block potential
¯u(1) := 0 and ¯u(s) := ∑s−1 i=1 (s i ) K(i, s  i) (s  2). Suppose the reversed pair inequality
K(x, y)  ¯u(x) + ¯u(y) 2 + 1  λ 2 (x + y) (8 x, y  1) (4)
holds, gmin := inf s≥1
( λ
2 s  1 2 ¯u(s) ) > 1, Condition (i) holds:
K(i, s  i) + inf
c≥0
(
K(c, i)  K(c, s)
)
+ inf
d≥0
(
K(s  i, d)  K(s, d)
)
 0 (5)
for all s  2 and 1  i  s  1 with K(i, s  i) > 0 (using the convention K(0, ) =
K(, 0) = 0), and Y (b) := ∑j t=1 K(jBtj, jBt+1j) > 0 for all b 2 Lj+1. Then whenever
j  λn + (1  2gmin), the graph Gj admits a matching saturating Lj+1.
Proof. (a) For any a = (A1, . . . , Aj ) 2 Lj with block sizes (s1, . . . , sj ), define W +(a) := ∑j p=1 Ω(sp).
Since j  n1, some block has size  2, so W +(a) > 0. Assign flow f (a, b) := κ(x, y)/W +(a)  0
to each edge (a, b) 2 Ej splitting a block into sizes (x, y). Clearly ∑ b≻a f (a, b) = W +(a)/W +(a) =
1. For any b = (B1, . . . , Bj+1) 2 Lj+1 with block sizes (b1, . . . , bj+1), its j neighbors at  b
(1  t  j) merge (Bt, Bt+1), so superadditivity gives W +(at) = W +(b) + Ω(bt + bt+1)  Ω(bt) 
Ω(bt+1)  W +(b). Since h(1) = λ 2  hmax, j  λn  2hmax  λ(n  1) < n  1 forces j + 1 < n,
so W +(b) > 0. Summing (3) over t = 1, . . . , j telescopes:
j∑
t=1
κ(bt, bt+1) 
j∑
t=1
( Ω(bt) + Ω(bt+1)
2 + 1  λ 2 (bt + bt+1) )
= W +(b) + j  λn + h(b1) + h(bj+1)  W +(b) + j  λn + 2hmax  W +(b),
where h(s) := λ 2 s  1 2 Ω(s). Dividing by W +(b) gives ∑j t=1 f (at, b)  ∑j t=1 κ(bt, bt+1)/W +(b)  1.
(b) For b 2 Lj+1, set f (at, b) := K(bt, bt+1)/Y (b)  0, so ∑ a≺b f (a, b) = 1. For any a =
(A1, . . . , Aj ) 2 Lj with block sizes (a1, . . . , aj ), set Y (a) := ∑j−1 p=1 K(ap, ap+1). When b = bp,i
splits block Ap (size s = ap) into (i, s  i), the difference Y (bp,i)  Y (a) equals K(i, s  i) +
(K(c, i)  K(c, s)) + (K(s  i, d)  K(s, d)) with c = ap−1 (or 0 if p = 1) and d = ap+1 (or 0
if p = j), which is  0 by Condition (i) (5) whenever K(i, s  i) > 0. If ∑j p=1 ¯u(ap) = 0, then
K(i, ap  i) = 0 on all splits of a and ∑ b≻a f (a, b) = 0  1. Otherwise ∑j p=1 ¯u(ap) > 0; noting
g(1) = λ/2  gmin forces j  λn + 1  2gmin  λn + 1  λ > 1 (since n  2), we have j  2, and
summing (4) over p = 1, . . . , j  1 telescopes:
Y (a) 
j∑
p=1
¯u(ap)+(j1)λn+g(a1)+g(aj ) 
j∑
p=1
¯u(ap)+jλn(12gmin) 
j∑
p=1
¯u(ap) > 0,
where g(s) := λ 2 s  1 2 ¯u(s). Thus ∑ b≻a f (a, b)  1 Y (a) ∑j p=1 ¯u(ap)  1.
Table 1 summarizes the quantitative improvements, infinite-support barriers, and NMP di-
chotomy established across Sections 2–4.
2 Exact 21.65 Compression of Rossi’s Matching Window
Theorem 2.1 (Exact Optimal Case (a) Rule and S = 8, 10 Case (b) Rules). Let n  2 and
1  j  n  1.
(a) Exact S0 = 6 Case (a) rule: Whenever 104j  75n  104, Gj has a matching saturating
Lj .
3

Table 1: Summary of exact matching thresholds, infinite-support barriers around the mode λ∗ =
1
2 ln 2  0.72134752, and normalized-matching dichotomy for OPn.
Result / Regime Exact Rational / Formula Decimal / Size Comparison vs. [6] Reference
Case (a) optimal S0 = 6 rule 104j  75n  104 λa = 75/104  0.72115385 17.55 closer to λ∗ than 28/39 Thm. 2.1(a)
Case (b) clean S = 8 rule 384j  277n + 107 λb = 277/384  0.72135417 Width 1/4992: exact 64/3 = 21.33 tighter Thm. 2.1(b)
Case (b) ultra-sharp S = 10 rule 119211j  85993n + 33218 λb  0.72135122 Width 2447/12397944: 21.65 tighter (236.6 to λ∗) Thm. 2.1(b)
Case (a) Farkas wall (S  1) λ  75/104 (+ rigid s  4) Exact 5-pair dual (36, 24, 8, 6, 1) Proves empirical LP wall for ALL S  1 Thm. 3.1
Case (b) Condition (i) wall λcond (i) b = 51485/71373  0.72135121124 Exact root of 2K(3, 5)  K(3, 8) = 0 Thm. 3.2(a)
Case (b) (8, 8) ! (16, 1) blowup λ0 = 721351194/109 λ0  λ∗ > 3.673  10−6 Super-exp. blowup rules out ALL S  1 Thm. 3.2(b)
NMP positive boundary j 2 f1, n  2, n  1g Exact Sn-flow (δ = 1 12(n−1) ) New universal positive theorem for j = n  2 Thm. 4.1
NMP negative regime (j  2) n  d10j ln(3j)e nsing 0 (j) = j ln j 1−ln 2 + O(j) Universal failure + (n = 20, j = 3) orbit M = 7 Thm. 4.2
(b) Exact S = 8 and S = 10 Case (b) rules: Whenever 384j  277n + 107 (and more
sharply whenever 119211j  85993n + 33218), Gj has a matching saturating Lj+1.
Consequently, the unresolved asymptotic window collapses from Rossi’s ( 28 39 n, 13 18 n) of width 1 234 n to
( 75 104 n, 277 384 n) of width 1 4992 n (exact compression factor 64 3 = 21.33) and further to ( 75 104 n, 85993 119211 n)
of width 2447 12397944 n  1.9737  10−4n (21.65 narrower). For n = 1000, the unresolved set shrinks
from five levels f718, . . . , 722g to a single level f721g out of 999.
Proof. (a) Multiply (3) by 208 at λ = 75/104, and define the exact integer-scaled block potential
Ω208(s) := 208 Ω(s) by
Ω208(1) = 0, Ω208(2) = 116, Ω208(3) = 246, Ω208(4) = 392, Ω208(5) = 570,
Ω208(s) = 150(s  1) (s  6). (6)
Clearly Ω208(s) > 0 for all s  2 and Ω208(s)  150(s1) for all s  1 (since 0, 116, 246, 392, 570 
0, 150, 300, 450, 600). Define the scaled integer split weights w(i, s  i) := 208
(s
i
)
κ(i, s  i) sym-
metrically by:
• s = 2: w(1, 1) = 116; s = 3: w(1, 2) = w(2, 1) = 123;
• s = 4: w(1, 3) = w(3, 1) = 124, w(2, 2) = 144; s = 5: w(1, 4) = w(4, 1) = 145, w(2, 3) =
w(3, 2) = 140;
• s = 6: w(1, 5) = w(5, 1) = 240, w(2, 4) = w(4, 2) = 120, w(3, 3) = 30;
• s  7: w(2, s  2) = w(s  2, 2) = 75(s  1), and w(i, s  i) = 0 for all i /2 f2, s  2g.
One checks immediately that ∑s−1 i=1 w(i, s  i) = Ω208(s) for every s  2 (for s  7, 75(s  1) +
75(s  1) = 150(s  1)). We verify all three remaining hypotheses of Lemma 1.1(a):
(i) Defect floor and boundary cap: Writing d(s) := Ω208(s)  150s, we have d(1) = 150,
d(2) = 184, d(3) = 204, d(4) = 208, d(5) = 180, and d(s) = 150 for all s  6. Hence
d(s)  208 for all s  1 (attained uniquely at s = 4). Consequently, the scaled pair RHS
RHS208(x, y) := Ω208(x) + Ω208(y) + 416  150(x + y) 2 = d(x) + d(y) + 416 2  0
is nonnegative for all x, y  1, and the unscaled boundary term obeys h(s) = 1 208  −d(s) 2  104
208 = 1 2 for all s  1, giving 2hmax = 1.
(ii) Pair inequality for all x, y  1: For x + y  6, direct integer arithmetic verifies w(i, s  i) (s
i
)
RHS208(i, s  i) (with exact equality for s  5). For s = x + y  7, every pair with
i /2 f2, s  2g has κ = 0  RHS, while at i = 2 (and symmetrically i = s  2),
κ208(2, s  2) = 75(s  1)(s
2
) = 150 s  150 7 < 26 = RHS208(2, 5),
and for every s  8, RHS208(2, s  2) = 116+150(s−3)+416−150s 2 = 41 > 150 8  150 s .
4

(iii) Universal superadditivity Ω208(x + y)  Ω208(x) + Ω208(y): If x = 1 or y = 1, this reduces
to monotonicity Ω208(s)  Ω208(s + 1) (immediate from (6)). If x, y  2 and x + y  6,
then Ω208(x + y) = 150(x + y  1) > 150(x  1) + 150(y  1)  Ω208(x) + Ω208(y). The only
remaining cases (x, y) 2 f(2, 2), (2, 3), (3, 2)g check directly: 392  232 and 570  362.
Applying Lemma 1.1(a) with λ = 75/104 and 2hmax = 1 yields j  75 104 n  1 () 104j 
75n  104.
(b) For any λ 2 (0, 1), define the minimal Case (b) sequence recursively by ¯umin(1) := 0 and,
for s  2,
Kmin(i, s  i) := max
(
0, ¯umin(i) + ¯umin(s  i) 2 + 1  λ 2 s ) ,
¯umin(s) :=
s−1∑
i=1
(s
i
)
Kmin(i, s  i). (7)
At λ = 277/384 (scale 768), recursion (7) produces exact integers 768K(x, y) supported on
x + y  S = 8:
768K(1, 1..7) = (214, 151, 113, 99, 101, 95, 15),
768K(2, 2..6) = (88, 50, 36, 38, 32), 768K(3, 3) = 12,
and K(x, y) = 0 for all other x  y, yielding 768¯u(1..8) = (0, 428, 906, 1432, 1990, 2532, 2926, 2032)
and ¯u(s) = 0 for all s  9. Since M := maxs≥1 ¯u(s) = ¯u(7) = 2926 768 < 3.81, for any pair (x, y) with
x+y  25 we have ¯u(x)+¯u(y) 2 +1 λ 2 (x+y)  M 2 +1 25·277 768 < 0, while all pairs x+y  24 satisfy (4)
with exact equality when positive and  0 when zero. Exact rational evaluation over all s  8,
1  i  s  1 with K(i, s  i) > 0, and c, d 2 f0, 1, . . . , 9g (covering all c, d  0 since K vanishes
above sum 8) verifies Condition (i) (5) with strict positive minimum margin 12/768 = 1/64.
Moreover, 768  2g(s) = 554s  768¯u(s)  554 for all s  1 (attained at s = 1), so gmin = λ/2
and 1  2gmin = 1  λ = 107/384. Finally, since K(x, y) > 0 for all x + y  6, any b 2 Lj+1
with Y (b) = 0 would satisfy bt + bt+1  7 for every 1  t  j; summing over t = 1, . . . , j gives
7j  ∑j t=1(bt + bt+1) = 2n  b1  bj+1  2n  2, so j < 2 7 n < 277 384 n, contradiction. Lemma 1.1(b)
therefore gives 384j  277n + 107.
The exact same verification at λ = 85993/119211 yields finite support S = 10 (¯u(s) = 0
for all s  11), nonnegative Condition (i) margins across all s  10 and c, d  11, gmin = λ/2,
K(x, y) > 0 on x + y  6, and condition 119211j  85993n + 33218 (certified over exact Q in
verify_permutohedron_hall.py).
3 Infinite-Support Barriers on Both Sides of the Mode
Theorem 2.1 leaves a residual window of width 1.974  10−4 n around λ∗n. We now prove
that neither Rossi’s Case (a) framework nor his Case (b) framework can narrow this window
appreciably further, even when allowing rules of arbitrary infinite support S = 1.
Theorem 3.1 (Infinite-Support Case (a) Farkas Ceiling and Complementary-Slackness Rigid-
ity). Let κ : N2 ≥1 ! R≥0 be any nonnegative symmetric weight function (of arbitrary, pos-
sibly infinite support S  1, without assuming superadditivity or boundedness) with Ω(1) =
0, Ω(s) = ∑s−1 i=1 (s i ) κ(i, s  i), satisfying the Case (a) pair inequality (3) at the five pairs
f(1, 1), (1, 2), (1, 3), (2, 2), (4, 4)g. Then:
(a) Unconditionally, κ(4, 4)  75  104λ, and hence λ  75 104 .
(b) Exact complementary-slackness rigidity: If λ = 75 104 , then necessarily κ(4, 4) = 0 and
the values on all pairs with x + y  4 are uniquely pinned:
κ(1, 1) = 29 104 , κ(1, 2) = 41 208 , κ(1, 3) = 31 208 , κ(2, 2) = 3 26 ,
5

Ω(2) = 116 208 , Ω(3) = 246 208 , Ω(4) = 392 208 .
Proof. By symmetry, Ω(2) = 2κ(1, 1), Ω(3) = 6κ(1, 2), and Ω(4) = 8κ(1, 3) + 6κ(2, 2). Define
the five nonnegative slack variables rxy := Ω(x)+Ω(y) 2 + 1  λ 2 (x + y)  κ(x, y)  0 for (x, y) 2
f(1, 1), (1, 2), (1, 3), (2, 2), (4, 4)g. Forming the exact positive integer linear combination with
Farkas multipliers (36, 24, 8, 6, 1) cancels κ(1, 1), κ(1, 2), κ(1, 3), κ(2, 2) identically:
36r11 + 24r12 + 8r13 + 6r22 + r44 = (36 + 24 + 8 + 6 + 1) 
(
36 + 24  3 2 + 8  2 + 6  2 + 4 ) λ  κ(4, 4)
= 75  104λ  κ(4, 4). (8)
Since every rxy  0 and κ(4, 4)  0, we obtain 0  κ(4, 4)  75104λ, proving (a). If λ = 75/104,
then (8) forces 36r11 + 24r12 + 8r13 + 6r22 + r44 + κ(4, 4) = 0. Because every multiplier is strictly
positive, r11 = r12 = r13 = r22 = r44 = κ(4, 4) = 0, which recursively and uniquely determines
κ(1, 1) = 1  75 104 = 29 104 , Ω(2) = 116 208 , κ(1, 2) = 41 208 , Ω(3) = 246 208 , κ(1, 3) = 31 208 , κ(2, 2) = 24 208 = 3 26 ,
and Ω(4) = 392 208 .
Thus Rossi’s empirical LP wall at 75/104 (tested numerically up to S = 16 in [6]) is an
unconditional infinite-support theorem, and Theorem 2.1(a) already attains this exact ceiling at
support S0 = 6.
Theorem 3.2 (Case (b) Three-Stage Phase Transition and Irreducible Mode-Gap Blowup). Let
K : N2 ≥1 ! R≥0 be any symmetric rule of arbitrary support S  1 satisfying the Case (b) pair
inequality (4) at slope λ 2 (0, 1), and let ¯u(λ) min(s) be the minimal recursion (7).
(a) Monotonicity and exact phase-transition thresholds: For every s  1, ¯u(s)  ¯u(λ) min(s),
and λ 7! ¯u(λ) min(s) is nonincreasing. Along the minimal recursion (7), three exact rational
phase transitions occur strictly above the mode λ∗ = 1 2 ln 2  0.7213475204:
λcond (i) b = 51485 71373  0.72135121124 (exact root of 2Kmin(3, 5)  Kmin(3, 8) = 0),
λ8,8 = 515945 715248  0.72135119567 (exact (8, 8) re-ignition of ¯umin(16) > 0),
λ16,1 = 6640212152 9205241777  0.72135119455 (exact (16, 1) ignition of ¯umin(17) > 0).
(b) Unconditional super-exponential blowup and irreducible mode gap: Set λ0 :=
721351194
109 . Then λ0 > λ∗ + 3.67310−6, and for every λ  λ0 and every rule K satisfying (4)
(of any support S  1, even without Condition (i)),
¯u(s)  86  s! 17! 2s−17 for all s  17. (9)
In particular, g(s) = λ 2 s  1 2 ¯u(s) ! 1 super-exponentially, unconditionally ruling out
every bounded-g (and every finite-support) Case (b) rule for all λ  λ0.
Proof. (a) Induction on s using nonnegativity of K and (4) immediately yields ¯u(s)  ¯u(λ) min(s)
(since ¯u(1) = 0 = ¯umin(1) and the operator Tλ(u)s := ∑s−1 i=1 (s i ) max(0, ui+us−i 2 + 1  λ 2 s) is
monotone nondecreasing in u and nonincreasing in λ). Tracing (7) symbolically as exact aﬀine
functions As + Bsλ on the active sign pattern near 0.7213512 gives:
• At s = 8, i = 3, the minimal-rule Condition (i) expression K(3, 5) + (K(3, 5)  K(3, 8))
vanishes identically at the unique rational root λcond (i) b = 51485/71373.
6

• Although ¯umin(12) = ¯umin(13) = ¯umin(14) = ¯umin(15) = 0 near 0.7213512, the diagonal pair
(8, 8) obeys ¯umin(8) + 1  8λ = 0 at λ8,8 = 515945/715248, re-igniting ¯umin(16) > 0 for all
λ < λ8,8.
• Below λ8,8, the pair (16, 1) obeys 1 2 ¯umin(16) + 1  17 2 λ = 0 at λ16,1 = 6640212152/9205241777,
igniting ¯umin(17) > 0 for all λ < λ16,1.
(b) Exact zero-float rational evaluation of (7) at λ0 = 721351194/109 yields ¯u(λ0) min (12) =    =
¯u(λ0) min (15) = 0, ¯u(λ0) min (16) > 15, and ¯u(λ0) min (17) > 86 > 34 = 2  17, while exact rational bracketing of
ln 2 = 2 ∑17 k=0 1 (2k+1)32k+1 +R18 certifies λ0 λ∗ > 3.67310−6. For any λ  λ0 < 1, monotonicity
gives ¯u(17)  ¯u(λ0) min (17) > 86  2  17. Suppose by induction that s  17 and ¯u(s)  2s. Keeping
only the two symmetric terms (s, 1) and (1, s) in ¯u(s + 1) via (4) (with ¯u(1) = 0 and λ  1) yields
¯u(s + 1)  2
(s + 1
1
) ( ¯u(s)
2 + 1  λ 2 (s + 1) ) = (s + 1) ( ¯u(s) + 2  λ(s + 1) )
 (s + 1)
(
¯u(s)  s + 1
)
 s + 1 2 ¯u(s)  2(s + 1),
since ¯u(s)  2s implies ¯u(s)  s + 1 > 1 2 ¯u(s) and s+1 2  9  2. Inducting from s = 17 proves (9)
(formalized in Lean 4 via case_b_superexponential_blowup_step).
Figure 1 illustrates the exact 21.65 window compression together with the irreducible infinite-
support barriers flanking the asymptotic mode λ∗ = 1 2 ln 2 .
28
39 (Rossi) 13 18 (Rossi)
Rossi proved window: width 1 234 ≈ 4.27 × 10−3
Our window: 1 4992 (21.33× narrower)
λBlowup gap > 3.67 × 10−6
λ∗ = 1 2 ln 2 λ0 (blowup) S = 10 ( 85993 119211 ) S = 8 ( 277 384 )
Super-exponential blowup for ALL S ≤ ∞ (Thm. 3.2) Case (b) feasible
Figure 1: Top: 21.33–21.65 compression of Rossi’s proved matching window ( 28 39 , 13 18 ) to
( 75 104 , 277 384 ) (S = 8) and ( 75 104 , 85993 119211 ) (S = 10), bounded below by the infinite-support Farkas
wall 75/104. Bottom: micro-zoom near the mode λ∗ = 1 2 ln 2 , showing the irreducible Case (b)
super-exponential blowup gap λ0  λ∗ > 3.673  10−6 above λ∗.
4 Complete Normalized-Matching Dichotomy (Open Question 2)
We now settle Rossi’s Open Question 2 by proving both a sharp positive boundary theorem
(j 2 f1, n  2, n  1g) and a universal non-asymptotic/asymptotic failure theorem for every fixed
j  2.
Theorem 4.1 (Positive Boundary Regime of NMP on OPn). For every n  2, the Hasse bipartite
graph Gj of OPn satisfies the normalized matching property (2) unconditionally at all three extreme
levels:
(a) j = 1 (for all n  2);
(b) j = n  1 (for all n  2); and
7

(c) j = n  2 (for all n  4).
Proof. (a) For j = 1, jL1j = 1, so the only nonempty subset is S = L1 with ∂S = L2, giving
j∂Sj/N2 = 1 = jSj/N1.
(b) For j = n  1, every a 2 Ln−1 has block-size multiset f2, 1, . . . , 1g, so deg+(a) = 22  2 = 2
for every a 2 Ln−1, while deg−(b) = n  1 for every b 2 Ln. Assigning constant flow f (a, b) = 1/2
to every edge yields outflow 1 at every a 2 Ln−1 and uniform inflow (n  1)/2 = Nn−1/Nn at
every b 2 Ln.
(c) Let n  4 and j = n  2. Then Nn−1 = (n  1)!
(n
2
)
= n−1 2 n! and Nn−2 = (n  2)! ((n 3 ) +
3
(n
4
))
= (n−2)(3n−5) 24 n!, so the target uniform inflow ratio is
Rn := Nn−2 Nn−1 = (n  2)(3n  5) 12(n  1) .
Every b 2 Ln−1 has a unique block of size 2 at some position t(b) 2 f1, . . . , n  1g; call b an
endpoint if t(b) 2 f1, n  1g and interior if 2  t(b)  n  2. Every a 2 Ln−2 falls into one of two
block-size types:
• Type A (one block of size 3 at position p 2 f1, . . . , n  2g, deg+(a) = 6): call a 2 Aend if
p 2 f1, n2g (3 splits go to an endpoint b and 3 to an interior b) and a 2 Aint if 2  p  n3
(all 6 splits go to interior b).
• Type B (two blocks of size 2 at positions 1  p < q  n  2, deg+(a) = 4): partition
B = B0 [ B1 [ B2 according to jfp, qg \ f1, n  2gj 2 f0, 1, 2g. Every a 2 B0 sends all 4 splits
to interior b; every a 2 B2 sends all 4 splits to endpoint b; and every a 2 B1 sends exactly 2
splits to endpoint b (splitting its interior size-2 block) and 2 splits to interior b (splitting its
endpoint size-2 block).
Set δ := 1 12(n−1) and assign explicit strictly positive weights f (a, b) to every edge (a, b) 2 En−2
by:
f (a, b) :=



1
6  δ if a 2 Aend and b is endpoint,
1
6 + δ if a 2 Aend and b is interior,
1
6 if a 2 Aint,
1
4  δ if a 2 B1 and b is endpoint,
1
4 + δ if a 2 B1 and b is interior,
1
4 if a 2 B0 [ B2.
Since n  4, δ  1 36 < 1 6 < 1 4 , so every edge weight is strictly positive, and by balanced split
counts ∑ b≻a f (a, b) = 1 for every a 2 Ln−2. Now compute ∑ a≺b f (a, b) at every b 2 Ln−1 by its
block position t = t(b):
• Endpoint (t 2 f1, n  1g): Merging the endpoint size-2 block with its adjacent singleton gives
1 neighbor in Aend; merging the opposite extreme pair gives 1 neighbor in B2; and merging
the remaining n4 adjacent singleton pairs gives n4 neighbors in B1 (for n = 4, n4 = 0).
Total inflow:
(
1
6  δ
)
+ (n  4)
(
1
4  δ
)
+ 1 4 = 3n  7 12  (n  3)δ
= (3n  7)(n  1)  (n  3) 12(n  1) = (n  2)(3n  5) 12(n  1) = Rn.
• Interior (2  t  n  2): Merging (t  1, t) and (t, t + 1) gives 2 neighbors in A, and the
remaining n  4 merges give n  4 neighbors in B. Specifically, how many of these lie in
Aend [ B1?
8

– For n = 4 (t = 2): both A-neighbors lie in Aend and 0 in B1 (total 2).
– For n  5, t = 2 (or t = n  2): 1 neighbor in Aend (merging (1, 2)) and 1 in B1 (merging
(n  2, n  1)) (total 2).
– For n  6, 3  t  n  3: 0 in Aend and 2 in B1 (merging (1, 2) and (n  2, n  1)) (total
2).
In every interior case, exactly two incoming edges carry +δ and the rest carry unshifted
weights, so total inflow is
2
6 + n  4 4 + 2δ = 3n  8 12 + 2 12(n  1) = (3n  8)(n  1) + 2 12(n  1) = (n  2)(3n  5) 12(n  1) = Rn.
Thus f is a strictly positive uniform-marginal fractional flow on Gn−2, establishing NMP for
every n  4.
Theorem 4.2 (Universal Non-Asymptotic Failure, Exact Asymptotic Scaling, and Finite Wit-
nesses of NMP). Fix any integer j  2, and let nsing 0 (j) := minfn > j : dmin(n, j)N (n, j) <
N (n, j + 1)g be the first-failure threshold for a balanced singleton S = faming  Lj (whose
out-degree is dmin(n, j) = (j + r)2q  2j for n = qj + r, 0  r < j). Then:
(a) Explicit non-asymptotic failure for all j  2: For every j  2 and every n 
d10j ln(3j)e, Gj violates NMP at the balanced singleton S = faming.
(b) Exact asymptotic scaling law: As j ! 1,
nsing 0 (j) = j ln j 1  ln 2 + O(j), 1 1  ln 2 2 [3.258891, 3.258892]. (10)
(c) Exact finite thresholds and (n = 20, j = 3) orbit witness: For j = 2, . . . , 12, the exact
singleton thresholds are
nsing 0 (2..12) = (12, 21, 28, 38, 48, 58, 69, 79, 90, 103, 115),
and singleton violation persists for all n 2 [nsing 0 (j), 120]. Moreover, at (n = 20, j = 3)
(below nsing 0 (3) = 21), the balanced-orbit family S := fa 2 L3 : maxp jApj  7g satisfies
jSj = 399,072,960, j∂Sj = 123,446,568,960, and j∂Sj N (20, 3) < jSj N (20, 4) (0.113716 <
0.114556), resolving Rossi’s (20, 3) case explicitly.
Proof. Because s 7! 2s  2 is strictly convex on N≥1, any a 2 Lj minimizing deg+(a) =∑j
p=1(2|Ap|  2) subject to ∑j p=1 jApj = n has block sizes differing by at most 1, giving minimum
out-degree dmin(n, j) = r(2q+1  2) + (j  r)(2q  2) = (j + r)2q  2j where n = qj + r (0  r < j).
Writing α := r/j 2 [0, 1), convexity of t 7! 2t on [0, 1] gives 1  (1 + α)2−α  2 e ln 2 < 2, hence
j  2n/j  2j  dmin(n, j) < 2 e ln 2 j  2n/j < 2j  2n/j . (11)
For the level ratio N (n, j+1)/N (n, j), N (n, k) counts surjections [n] ! [k]. Trivially N (n, j)  jn,
and by Bonferroni’s first-order inclusion–exclusion lower bound N (n, j + 1)  (j + 1)n  (j + 1)jn,
giving
N (n, j + 1)
N (n, j) 
(
1 + 1 j )n  (j + 1). (12)
Conversely, we prove the exact universal upper bound N (n,j+1) N (n,j) < ( 1+ 1 j )n by a three-line coupling:
let X1, . . . , Xn be i.i.d. uniform on [j+1], and define Yi := Xi if Xi 2 [j] and Yi := Ui (independent
uniform on [j]) if Xi = j + 1. Then Y1, . . . , Yn are i.i.d. uniform on [j], and fX1, . . . , Xng = [j + 1]
9

strictly implies fY1, . . . , Yng = [j] (with strict inclusion since n  j + 1 allows Y to hit [j] without
X hitting j + 1). Hence
N (n, j + 1)
(j + 1)n = P
(
fX1, . . . , Xng = [j + 1]
)
< P
(
fY1, . . . , Yng = [j]
)
= N (n, j) jn ,
=) N (n, j + 1) N (n, j) < ( 1 + 1 j )n . (13)
(a) By binomial expansion (proved constructively in Lean 4 via nmp_base_dominance_nine_
fourths), for every j  2,
(j + 1)j  jj + j  jj−1 +
(j
2
)
jj−2 =
(
2 + j  1 2j ) jj  9 4 jj ,
so (1+1/j)j 2  9 8 for all j  2. Since 910 = 3,486,784,401 > 3,221,225,472 = 3  810, we have
(9/8)10 > 3 > e. For every j  2 and every n  10j ln(3j) (note n > j, so 2n/j > 2 and
j + 1  3 2 j < j  2n/j ), combining (11) and (12) yields
(
1 + 1 j )n = 2n/j ( (1 + 1/j)j 2 )n/j  2n/j ( 9 8 )10 ln(3j) > 3j  2n/j > dmin(n, j) + (j + 1),
whence dmin(n, j) < N (n, j + 1)/N (n, j), proving NMP failure at S = faming.
(b) For the asymptotic upper bound as j ! 1, use ln(1 + 1/j)  1 j  1 2j2 : taking n =
d j ln(3j) 1−ln 2−1/(2j) e = j ln j 1−ln 2 + O(j) gives n j (j ln(1 + 1/j)  ln 2)  ln(3j), so (1 + 1/j)n  3j  2n/j >
dmin(n, j) + (j + 1) and thus nsing 0 (j)  j ln j 1−ln 2 + O(j). For the matching lower bound, take any
j  8. If 2j  n  j ln(j/2) 1−ln 2 , then 2n/j  4, so (11) and (13) give
dmin(n, j)  j(2n/j 2)  j 2 2n/j = exp ( ln j 2 + n j ln 2 )  en/j > ( 1 + 1 j )n > N (n, j + 1) N (n, j) .
If j + 4  n < 2j, then dmin(n, j) = 2(n  j)  8 > e2 > (1 + 1/j)n > N (n, j + 1)/N (n, j).
Finally, for n = j + k with k 2 f1, 2, 3g, every a 2 Lj satisfies ∑j p=1(jApj  1) = k, so convexity
of s 7! 2s  2 implies deg+(a)  2k+1  2; by double counting in Gj (deg−(b) = j),
N (j + k, j + 1)
N (j + k, j) = 1 j Ea∈Lj [deg+(a)]  2k+1  2 j < 2k = dmin(j + k, j)
for all j  8 and k 2 f1, 2, 3g (indeed 2 8 < 2, 6 8 < 4, 14 8 < 6). Thus nsing 0 (j)  j ln(j/2) 1−ln 2 =
j ln j
1−ln 2  O(j), establishing (10).
(c) All values nsing 0 (2..12), persistence through n = 120, and the exact multinomial counts
jSj = ∑ (a,b,c)≤7 20! a!b!c! = 399,072,960 and j∂Sj = 123,446,568,960 at (n = 20, j = 3) are verified by
exact integer cross-multiplication in verify_permutohedron_hall.py and PermutohedronHall
Sharp.lean.
5 Machine Verification in Lean 4.36.0 and Exact Python
All exact integer/rational potential identities, Farkas dual ceilings and rigidity pins, Case (b)
tables and blowup induction steps, j = n  2 uniform-flow identities, exponential base domi-
nance, and finite NMP witnesses are machine-verified without floating-point arithmetic (while
the bipartite flow-reduction lemmas and continuous asymptotic calculus are proved analytically
in Sections 1–4):
10

j
Threshold n
2 4 6 8 10 12
20
40
60
80
100
120
(20, 3) orbit M = 7
NMP holds: n = j + 1, j + 2
Exact singleton threshold nsing 0 (j) (j = 2..12)
Asymptotic law j ln j 1−ln 2 ≈ 3.2589 j ln j
· · · · · · Positive boundary j ∈ {n − 2, n − 1} (Thm. 4.1)
Figure 2: Normalized-matching phase diagram in (j, n): exact singleton first-failure thresholds
nsing 0 (j) for j = 2, . . . , 12, the (n = 20, j = 3) balanced-orbit witness, the leading asymptotic law
j ln j
1−ln 2 , and the unconditional positive boundary j 2 fn  2, n  1g.
(1) Standalone Lean 4.36.0 formalization (archived in lean/ as PermutohedronHall
Sharp.lean): compiles with exit code 0 under lean -DwarningAsError=true, with zero
sorry, zero external dependencies, zero Classical.choice, and zero custom axioms (every
theorem depends solely on Lean 4’s standard foundational axioms [propext, Quot.sound]
or no axioms at all, audited via #print axioms). Table 2 summarizes all fifteen verified
declarations.
(2) Pure-stdlib zero-float exact-Q/Z Python verifier (archived at src/verify_
permutohedron_hall.py and tests/test_permutohedron_hall.py, 5/5 pytest pass):
verifies zero-float rational enclosures of 1 2 ln 2 and 1 1−ln 2 , Case (a) S0 = 6 and Farkas rigidity,
Case (b) S = 8 and S = 10 rules, the three-stage cascade λcond (i) b > λ8,8 > λ16,1 > λ0, direct
vertex-by-vertex graph flows on Gn−2 for n = 4, 5, and all singleton/orbit NMP witnesses,
outputting the SHA-256-sealed ledger data/permutohedron_hall_certs.json (SHA-256
321367b2f2f51a1d9c48e3e676f4b5853492c9fdfd1117784bffc0a8c69c3557).
Table 2: Correspondence between paper results and standalone Lean 4.36.0 declarations in
PermutohedronHallSharp.lean (zero sorry, zero Classical.choice, zero custom axioms).
Paper Result Lean 4.36.0 Declaration(s) Exact Algebraic Core Verified
Thm. 2.1(a) (S0 = 6) omegaA_defect_floor, omegaA_superadditive, tail_split_ineq_all_s_ge_7, small_s_weights_exact Defect  208, superadditivity, all s  7 tail
Thm. 2.1(b) (S = 8, 10) window_compression_and_cascade_order, case_b_s8_ubar_and_boundary_exact Exact 1 4992 (64/3) width & S = 8 table
Thm. 3.1 (Farkas) case_a_unconditional_farkas_ceiling, case_a_farkas_rigidity_unique λ  75/104 & unique s  4 rigidity (S  1)
Thm. 3.2 (Blowup) case_b_superexponential_blowup_step Universal factorial induction for all s  17
Thm. 4.1 (j = n  2) nmp_j_eq_n_minus_2_flow_exact Closed-form Sn-invariant flow for all n  4
Thm. 4.2 (NMP fail) nmp_base_dominance_nine_fourths, nmp_exact_constants_and_witnesses 4(j + 1)j  9jj , (9/8)10 > 3, finite witnesses
6 Concluding Remarks
We have completely resolved both open questions of [6]. For Open Question 1, we compressed
Rossi’s proved matching window by 21.65 (from 1/234 to 2447/12397944) and proved uncon-
ditional infinite-support obstructions on both sides of the asymptotic mode λ∗ = 1 2 ln 2 : the rigid
five-pair Farkas ceiling λ  75/104 below λ∗, and the (8, 8) ! (16, 1) super-exponential blowup
wall λ0 > λ∗ + 3.673  10−6 above λ∗. Closing the remaining 1.974  10−4 n band around the
mode therefore requires moving strictly beyond pair-additive local edge weightings (for instance,
block-triple or global composition-orbit flows). For Open Question 2, we established the exact
positive boundary j 2 f1, n  2, n  1g alongside universal non-asymptotic NMP failure for every
11

fixed j  2 with sharp asymptotic threshold nsing 0 (j) = j ln j 1−ln 2 + O(j). Determining the largest k
such that Gn−k satisfies NMP for all suﬀiciently large n remains an attractive open direction.
Data and Code Availability. All source code, exact verification certificates, and standalone
Lean 4.36.0 proofs are archived in the AIRR record ARR-2026-7BPERK0VQE8JCTNF.
References
[1] Jean-Pierre Barthélemy. An asymptotic equivalent for the number of total preorders on a
finite set. Discrete Mathematics, 29(3):311–313, 1980.
[2] E. Rodney Canfield. On a problem of Rota. Advances in Mathematics, 29(1):1–10, 1978.
[3] Konrad Engel. Sperner Theory, volume 65 of Encyclopedia of Mathematics and its Applications.
Cambridge University Press, Cambridge, 1997.
[4] Philip Hall. On representatives of subsets. Journal of the London Mathematical Society,
s1-10(1):26–30, 1935.
[5] Daniel J. Kleitman. On an extremal property of antichains in partial orders. The LYM
property and some of its implications and applications. Mathematical Centre Tracts, 55:77–
90, 1974.
[6] Giovanni Rossi. Hall’s condition between adjacent levels of the face lattice of the permutohe-
dron. arXiv preprint arXiv:2611.34537, 2026.
[7] Günter M. Ziegler. Lectures on Polytopes, volume 152 of Graduate Texts in Mathematics.
Springer-Verlag, New York, 1995.
12
