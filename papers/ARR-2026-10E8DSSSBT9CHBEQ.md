# Explicit Two-Sided Stanley Decompositions of Powers of Bipartite Edge Ideals

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-10E8DSSSBT9CHBEQ/](https://airr.science/papers/ARR-2026-10E8DSSSBT9CHBEQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-10E8DSSSBT9CHBEQ/ARR-2026-10E8DSSSBT9CHBEQ-v1.pdf](https://airr.science/papers/ARR-2026-10E8DSSSBT9CHBEQ/ARR-2026-10E8DSSSBT9CHBEQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-10E8DSSSBT9CHBEQ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, commutative algebra, monomial ideals, edge ideals, bipartite graphs, Stanley depth, Stanley decomposition, Konig-Egervary theorem, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.78/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202610e8dsssbt9chbeq.v1](https://n2t.net/ark:/77985/a1arr202610e8dsssbt9chbeq.v1)

## How to Cite

> Lluis Eriksson (2026). Explicit Two-Sided Stanley Decompositions of Powers of Bipartite Edge Ideals. AIRR.SCIENCE, ARR-2026-10E8DSSSBT9CHBEQ (v1). https://airr.science/papers/ARR-2026-10E8DSSSBT9CHBEQ/

```bibtex
@article{arr_2026_10e8dsssbt9chbeq,
  author  = {Lluis Eriksson},
  title   = {{Explicit Two-Sided Stanley Decompositions of Powers of Bipartite Edge Ideals}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-10E8DSSSBT9CHBEQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-10E8DSSSBT9CHBEQ/},
}
```

## Abstract

We give a direct, elementary, characteristic-free proof that for every field K, every finite simple bipartite graph G = (A U B, E) with |E| >= 1, and every integer k >= 1, the k-th power I(G)^k in S = K[X_A, X_B] admits a finite Stanley decomposition I(G)^k = direct_sum_{q=1}^Q u_q K[Z_q] in which every Stanley space satisfies |Z_q cap X_A| >= 1 and |Z_q cap X_B| >= 1. In particular, sdepth_S(I(G)^k) >= 2, giving an unconditional affirmative answer to Question 3.3 of S. A. Seyed Fakhari (J. Algebra 489, 2017, 463-474; arXiv:1509.04988). We clarify the relation to Lyubeznik's size invariant (size_S(I(G)^k) = 1 for connected nontrivial bipartite G, Herzog-Popescu-Vladoiu 2012 having a non-squarefree gap noted by Y.-H. Shen and Popescu pursuing the general bound in arXiv:1602.06760v10), showing that our proof is independent of both and yields the strictly stronger two-sided variable condition. Our construction partitions A-exponents into capped coordinate cells along a chosen variable x_1 and reduces to slice differences J_{alpha+e_1} \ J_alpha via the weighted Konig-Egervary barrier, submodularity, unique maximum minimizer T*(beta), upward closure, coordinate capping at k, and ray partitioning. We isolate the general irreducible-intersection principle (Proposition 1) and deduce corollaries on component bounds (sdepth_S(I(G)^k) >= p + 1), Stanley's inequality for k >= |V(G)| - 1, and Conjecture 2.6 of Seyed Fakhari (Collect. Math. 64, 2013) for powers of bipartite edge ideals. Verification layers are strictly separated: analytical proofs, an author-reported Pure-Init Lean 4.36.0 module (discrete core plus partial checks of three finite candidate families, without coverage), exact integer/Fraction Python checks on 13 finite witness pairs, and an auxiliary 50-digit mpmath check.

## Full Text

EXPLICIT TWO-SIDED STANLEY DECOMPOSITIONS OF POWERS OF
BIPARTITE EDGE IDEALS
LLUIS ERIKSSON
Abstract. We give a direct, elementary, characteristic-free proof that for every field K, every finite
simple bipartite graph G = (A ⊔ B, E) with at least one edge (|E| ≥ 1), and every integer k ≥ 1,
the k-th power I(G)k in S = K[XA , XB ] (with XA = {xa : a ∈ A} and XB = {yb : b ∈ B}) admits
LQ
a finite Stanley decomposition I(G)k =
u K[Zq ] in which every Stanley space satisfies
q=1 q
|Zq ∩ XA | ≥ 1

and

|Zq ∩ XB | ≥ 1.

k

In particular, sdepthS (I(G) ) ≥ 2, giving an unconditional affirmative answer to Question 3.3 of
S. A. Seyed Fakhari (J. Algebra 489, 2017, 463-474; arXiv:1509.04988).
We also clarify the relationship with Lyubeznik’s size invariant: for every connected nontrivial
bipartite graph, sizeS (I(G)k ) = 1, so any valid unconditional proof of sdepthS (J) ≥ 1 + sizeS (J) for
general (non-squarefree) monomial ideals would imply the numerical inequality sdepthS (I(G)k ) ≥ 2.
However, the published proof of Herzog, Popescu, and Vladoiu (Proc. Amer. Math. Soc. 140,
2012, 493-504) has a documented gap for non-squarefree ideals (leaving only the squarefree case
proved there), and the follow-up polarization/bigsize argument of Popescu remains an arXiv preprint
(arXiv:1602.06760v10). Our proof is completely self-contained and independent of both, and moreover
establishes the strictly stronger two-sided variable condition above, which does not follow from a
size bound alone.
Our construction partitions the A-exponents into finitely many capped coordinate cells forming
families of rays parallel to a chosen variable x1 , reducing to decomposing the slice differences
Jα+e1 \ Jα in SB = K[XB ] into finitely many Stanley spaces of dimension at least 1. By the
weighted König-Egerváry theorem and barrier submodularity, each exponent vector β acquires a
unique maximum minimizer T ∗ (β) ⊆ B, necessarily nonempty because it touches a1 ; for fixed
nonempty T and outside exponents δ = β|B\T , the fiber on T is upward-closed and invariant under
capping T -coordinates at k, yielding a finite ray-partition decomposition of dimension at least 1.
We further isolate the underlying irreducible-decomposition principle as Proposition 1, and deduce
three standard corollaries on component bounds, Stanley’s inequality for k ≥ |V (G)| − 1, and
Conjecture 2.6 of Seyed Fakhari (2013) for powers of bipartite edge ideals.
Verification layers are strictly separated: Theorem 1, Proposition 1, and Corollaries 1, 2, and 3
are proved analytically; an author-reported Pure-Init Lean 4.36.0 module formalizes the discrete
barrier core plus partial checks (disjointness, dimension, generator membership, without coverage) of
three finite candidate families; and an exact integer/rational Python script (plus a separate 50-digit
mpmath floating-point check) tests 13 finite witness pairs.

1. Introduction
Let K be an arbitrary field and let S = K[x1 , . . . , xn ] be the polynomial ring in n variables over
K with the standard Zn -grading. Let M be a finitely generated Zn -graded S-module. A Stanley
space of dimension |Z| is a K-subspace of the form uK[Z] where u ∈ M is a nonzero homogeneous
element, Z ⊆ {x1 , . . . , xn }, and uK[Z] is free as a K[Z]-module. A Stanley decomposition D of M is
L
a finite direct sum decomposition M = Q
q=1 uq K[Zq ] of K-vector spaces into Stanley spaces. Its
Stanley depth is sdepth(D) = min1≤q≤Q |Zq |, and the Stanley depth of M is
sdepthS (M ) := max{sdepth(D) : D is a Stanley decomposition of M }.
Date: December 19, 2026.
1


2

LLUIS ERIKSSON

(When M = I ⊆ S is a nonzero monomial ideal, every nonzero homogeneous element is a scalar
multiple of a monomial and every nonzero monomial subspace uK[Z] ⊆ I is automatically free over
K[Z] because S is a domain; thus a Stanley decomposition of I is simply a finite partition of the
exponent set of monomials in I into cones uq + NZq .)
Stanley [10] conjectured that sdepthS (M ) ≥ depthS (M ) for every finitely generated Zn -graded
S-module M . Although Duval, Goeckner, Klivans, and Martin [1] disproved this conjecture in
general (within the class of squarefree monomial quotients), establishing Stanley’s inequality and
explicit lower bounds for powers of edge ideals remains an active area.
For a finite simple graph G on vertex set V (G), its edge ideal I(G) ⊆ K[xv : v ∈ V (G)] is the
squarefree monomial ideal generated by {xu xv : {u, v} ∈ E(G)}. In [5], Seyed Fakhari proved
that for every graph G with p bipartite connected components (counting isolated vertices as
bipartite connected components) and every integer k ≥ 1, one has sdepthS (I(G)k /I(G)k+1 ) ≥ p and
sdepthS (S/I(G)k ) ≥ p, and that if G is non-bipartite or has a connected component that is a tree
with at least one edge, then sdepthS (I(G)k ) ≥ p + 1. He reduced the remaining case to Question 3.3
of [5]:
Let G be a connected bipartite graph (with at least one edge) and suppose k ≥ 1 is
an integer. Is it true that sdepth(I(G)k ) ≥ 2?
Within the edge-ideal literature, Question 3.3 was previously established for k = 1 (from [3,
Corollary 3.4] and [12, p. 50]), for all trees and all k ≥ 1 ([5, Proposition 3.4]), and for connected
bipartite graphs satisfying k ≤ girth(G)/2 + 1 ([6]).
1.1. Relationship to Lyubeznik’s size
invariant. p
For a proper monomial ideal J ⊆ S with
T
irredundant primary decomposition J = sj=1 Qj (Pj = Qj ), Lyubeznik’s invariant is sizeS (J) :=
P
v + (n − h) − 1, where h = ht( sj=1 Pj ) and v is the smallest integer t for which there exist j1 , . . . , jt
Pt
Ps
with l=1 Pjl = j=1 Pj . Lyubeznik proved depthS (J) ≥ 1 + sizeS (J).
For any connected bipartite graph G = (A ⊔ B, E) with |E| ≥ 1 and any k ≥ 1, Lemma 1(a)
T
below gives I(G)k = C∈Cmin (G) PCk , where Cmin (G) is the family of minimal vertex covers and
PC = (xv : v ∈ C). Since both A and B are minimal vertex covers satisfying PA + PB = m, while
no single minimal vertex cover equals V (G), we have h = n and v = 2, so
sizeS (I(G)k ) = 1.
Consequently, an unrestricted valid proof of the inequality sdepthS (J) ≥ 1 + sizeS (J) for all (not
necessarily squarefree) monomial ideals J ⊆ S would immediately imply the numerical bound
sdepthS (I(G)k ) ≥ 2 of Question 3.3.
The exact status of that general inequality in the literature is nuanced:
• Herzog, Popescu, and Vladoiu [7] proved sdepthS (J) ≥ 1 + sizeS (J) for squarefree monomial
ideals and claimed it in full generality. However, as subsequently noted by Y.-H. Shen and
acknowledged by Popescu [8], the second statement of [7, Lemma 3.2] is false when J is not
squarefree, leaving only the squarefree case proved in [7].
• Seyed Fakhari [4] studied the companion quotient-side inequality sdepthS (S/J) ≥ sizeS (J)
for a restricted class of monomial ideals, not the ideal-side inequality for I(G)k .
• Popescu [8] (an arXiv preprint, v10, with no journal reference recorded on arXiv, whose
comments note that an earlier simplified version was erroneous and that the cyclic-module
inequality remains open) pursues the general non-squarefree inequality sdepthS (J) ≥ 1 +
sizeS (J) using LCM-lattice polarization and the recursive bigsize invariant.
Indeed, Seyed Fakhari continued to treat Question 3.3 as open for k > girth(G)/2 + 1 in [6].
Accordingly, we make our contribution claim precise: (1) if [8] establishes sdepthS (J) ≥ 1+sizeS (J)
for all non-squarefree monomial ideals, then the numerical bound sdepthS (I(G)k ) ≥ 2 follows from
sizeS (I(G)k ) = 1; (2) our Theorem 1 proves the strictly stronger two-sided decomposition property


STANLEY DEPTH OF POWERS OF BIPARTITE EDGE IDEALS

3

|Zq ∩ XA | ≥ 1 and |Zq ∩ XB | ≥ 1 for every Stanley space (which does not follow from a size bound
alone), unconditionally and for disconnected bipartite graphs as well; and (3) our proof is completely
direct, elementary, non-recursive, and independent of [7], LCM-lattice polarization, and [8].
1.2. Main results and verification scope. Throughout, a bipartite graph G = (A ⊔ B, E) means
a finite simple graph whose vertex set is partitioned into two disjoint independent sets A and B,
with E ⊆ {{a, b} : a ∈ A, b ∈ B}. We denote the corresponding variable sets by
XA := {xa : a ∈ A},

XB := {yb : b ∈ B},

and set SA := K[XA ], SB := K[XB ], and S := K[XA ∪ XB ]. For T ⊆ B, its neighborhood is
NG (T ) := {a ∈ A : ∃ b ∈ T with {a, b} ∈ E}. We write N = {0, 1, 2, . . . } and [m] = {1, . . . , m}
(with [0] = ∅).
Theorem 1. Let K be a field, let G = (A ⊔ B, E) be a finite simple bipartite graph with |E| ≥ 1,
and let k ≥ 1 be an integer. Then I(G)k ⊆ S admits a finite Stanley decomposition
k

I(G) =

Q
M

uq K[Zq ]

q=1

such that |Zq ∩ XA | ≥ 1 and |Zq ∩ XB | ≥ 1 for every q ∈ {1, . . . , Q}. In particular,
sdepthS (I(G)k ) ≥ 2.
Theorem 1 holds without any connectedness or girth assumption, and allows isolated vertices in A
or B as long as |E| ≥ 1. For comparison, the unrestricted two-sided statement (and even the weaker
numerical bound sdepthS (M ) ≥ 2) is false for arbitrary nonzero monomial ideals M ⊆ (XA )(XB );
see Remark 1.
The underlying combinatorial principle generalizes directly from bipartite edge ideal powers to
irreducible decompositions (Proposition 1 in Section 3). Combining Theorem 1 with [5], [11], [9],
and [12] also gives three immediate corollaries:
Corollary 1. Let K be a field, let G be a finite simple graph with at least one edge, and let p be the
number of bipartite connected components of G (counting isolated vertices as bipartite connected
components). Then for every integer k ≥ 1,
sdepthS (I(G)k ) ≥ p + 1.
Corollary 2. Let K be a field, let G be a finite simple graph on n = |V (G)| vertices with at least
one edge, and let p be the number of bipartite connected components of G (counting isolated vertices).
Then for every integer k ≥ n − 1,
sdepthS (I(G)k ) ≥ depthS (I(G)k ) = p + 1,
so I(G)k satisfies Stanley’s inequality.
Corollary 3. Let K be a field, let G be a finite simple bipartite graph on n = |V (G)| vertices with
at least one edge, and let k ≥ 1 be an integer. Then I(G)k is integrally closed and satisfies both
inequalities of Conjecture 2.6 of Seyed Fakhari [2]:
sdepthS (I(G)k ) ≥ n − ℓ(I(G)k ) + 1

and

sdepthS (S/I(G)k ) ≥ n − ℓ(I(G)k ),

where ℓ(I(G)k ) denotes the analytic spread of I(G)k . (The second inequality holds already for all
graphs by [5, Theorem 2.3].)
Verification layers. Theorem 1, Proposition 1, and Corollaries 1, 2, and 3 are proved analytically
(with the corollaries invoking the cited literature theorems). Separately, Section 5 documents
author-reported auxiliary artifacts: a Pure-Init Lean 4.36.0 module formalizing the discrete barrier
core together with partial checks (disjointness, dimension, and generator membership, without


4

LLUIS ERIKSSON

coverage) of three finite candidate families; an exact integer/Fraction Python script (zero floatingpoint arithmetic) certifying 13 finite witness pairs; and a separate 50-digit mpmath floating-point
consistency check.
2. Combinatorial and Monomial Preliminaries
Fix a field K, a finite simple bipartite graph G = (A ⊔ B, E) with |E| ≥ 1, and an integer
k ≥ 1. Write A = {a1 , . . . , ar } and B = {b1 , . . . , bs }, with r ≥ 1 and s ≥ 1. Write xi = xai and
P
yj = ybj . For α ∈ NA and U ⊆ A, write α(U ) := ai ∈U αi ; similarly, for β ∈ NB and V ⊆ B, write
P
β(V ) := bj ∈V βj (empty sums equal 0).
For each α ∈ NA , define the slice ideal
Jα := {f ∈ SB : xα f ∈ I(G)k } = (I(G)k : xα ) ∩ SB ⊆ SB ,
which is a monomial ideal of SB (possibly zero).
Lemma 1 (Weighted König-Egerváry barrier and capping). For any α ∈ NA , β ∈ NB , and T ⊆ B,
define the barrier function
fα,β (T ) := β(B \ T ) + α(NG (T )).
Let e1 ∈ NA be the first standard basis vector (corresponding to a1 ). Then:
(a) y β ∈ Jα if and only if minT ⊆B fα,β (T ) ≥ k.
(b) If α ≤ α′ coordinatewise, then Jα ⊆ Jα′ . Moreover, defining ᾱ ∈ {0, . . . , k}A by ᾱi :=
min(αi , k), we have Jα = Jᾱ .
(c) Submodularity: for all T1 , T2 ⊆ B,
fα,β (T1 ∪ T2 ) + fα,β (T1 ∩ T2 ) ≤ fα,β (T1 ) + fα,β (T2 ).
(d) Unit bump: for every T ⊆ B,
fα+e1 ,β (T ) = fα,β (T ) + 1a1 ∈NG (T ) .
(e) Coordinate capping on T : for any T ⊆ B and β ∈ NB , define capT,k (β) ∈ NB by
(


capT,k (β) j :=

min(βj , k)
βj

if bj ∈ T,
if bj ∈ B \ T.

Then for every S ⊆ B:
(i) fα,capT,k (β) (S) ≤ fα,β (S), and either fα,capT,k (β) (S) = fα,β (S) or fα,capT,k (β) (S) ≥ k;
(ii) fα,β (S) ≥ k ⇐⇒ fα,capT,k (β) (S) ≥ k;
(iii) if minS ′ ⊆B fα,β (S ′ ) = k − 1, then minS ′ ⊆B fα,capT,k (β) (S ′ ) = k − 1, and for every S ⊆ B,
fα,capT,k (β) (S) = k − 1 ⇐⇒ fα,β (S) = k − 1.
Proof. (a) Construct the finite simple twin-expanded bipartite graph H(α, β) on disjoint vertex sets
VA (α) :=

r
G
i=1


{ai } × [αi ] ,

VB (β) :=

s
G


{bj } × [βj ] ,

j=1

where (ai , p) is adjacent to (bj , q) whenever {ai , bj } ∈ E. A monomial xα y β belongs to I(G)k
if and only if it is divisible by a product of k (not necessarily
distinct)Pedge monomials xi yj
P
({ai , P
bj } ∈ E), i.e., there exist integers me ≥ 0 (e ∈ E) with e∈E me = k, e∋ai me ≤ αi for all i,
and e∋bj me ≤ βj for all j. Such multiplicities exist if and only if H(α, β) contains a matching of
size k (allocate me disjoint pairs of copies of the endpoints of each edge e, and conversely count how
many matching edges join copies of ai to copies of bj ). Thus y β ∈ Jα ⇐⇒ ν(H(α, β)) ≥ k.


STANLEY DEPTH OF POWERS OF BIPARTITE EDGE IDEALS

5

By König’s theorem on the finite bipartite graph H(α, β) (valid also when either side is empty),
ν(H(α, β)) = τ (H(α, β)), the minimum size of a vertex cover. For any T ⊆ B, the set
C(T ) :=

 [


{bj } × [βj ]

∪


bj ∈B\T

[


{ai } × [αi ]

ai ∈NG (T )

is a vertex cover of H(α, β) of size fα,β (T ), because every edge {(ai , p), (bj , q)} has either bj ∈
/T
(covered on the B-side) or bj ∈ T and hence ai ∈ NG (T ) (covered on the A-side). Thus τ (H(α, β)) ≤
minT ⊆B fα,β (T ).
Conversely, let C = CA ⊔ CB be a minimum vertex cover of H(α, β) with CA ⊆ VA (α) and
CB ⊆ VB (β), and set


T := bj ∈ B : βj ≥ 1 and {bj } × [βj ] ̸⊆ CB .
For every bj ∈ B \ T , either βj = 0 (so {bj } × [βj ] = ∅ ⊆ CB ) or {bj } × [βj ] ⊆ CB . For
every bj ∈ T , pick qj ∈ [βj ] with (bj , qj ) ∈
/ CB ; then for every ai ∈ NG (bj ) and every p ∈ [αi ],
the edge {(ai , p), (bj , qj )} forces (ai , p) ∈ CA , so {ai } × [αi ] ⊆ CA . Thus C(T ) ⊆ C, giving
fα,β (T ) = |C(T )| ≤ |C| = τ (H(α, β)). This proves (a).
(b) Monotonicity follows from (a). For capping, Jᾱ ⊆ Jα by monotonicity; conversely, if xα y β ∈
I(G)k , it is divisible by a product of k edge monomials whose degree in every variable is at most k,
so its A-exponent vector is coordinatewise at most ᾱ, giving xᾱ y β ∈ I(G)k .
(c) The map T 7→ β(B \ T ) is modular:


β B \ (T1 ∪ T2 ) + β B \ (T1 ∩ T2 ) = β(B \ T1 ) + β(B \ T2 ).
Since NG (T1 ∪ T2 ) = NG (T1 ) ∪ NG (T2 ), NG (T1 ∩ T2 ) ⊆ NG (T1 ) ∩ NG (T2 ), and αi ≥ 0 for all i,


α NG (T1 ∪ T2 ) + α NG (T1 ∩ T2 )


≤ α NG (T1 ) ∪ NG (T2 ) + α NG (T1 ) ∩ NG (T2 ) = α(NG (T1 )) + α(NG (T2 )).
Adding the two relations yields (c).
(d) Immediate from the definition of fα,β (T ).
(e) Let β̃ := capT,k (β). Since β̃j ≤ βj , we have fα,β̃ (S) ≤ fα,β (S). If no bj ∈ T \ S satisfies βj > k,
then fα,β̃ (S) = fα,β (S); otherwise, picking such a bj gives fα,β̃ (S) ≥ β̃j = k. This proves (i), and
(ii) follows directly from (i). For (iii), assume minS ′ ⊆B fα,β (S ′ ) = k − 1, so fα,β (S) ≥ k − 1 for all S
and equality holds for at least one S0 ⊆ B. By (i), for every S either fα,β̃ (S) = fα,β (S) ≥ k − 1 or
fα,β̃ (S) ≥ k > k − 1. Hence fα,β̃ (S) ≥ k − 1 for all S, with equality forcing fα,β (S) = fα,β̃ (S) = k − 1;
conversely, fα,β (S) = k − 1 implies k − 1 ≤ fα,β̃ (S) ≤ fα,β (S) = k − 1. In particular, fα,β̃ (S0 ) = k − 1,
so the minimum value remains k − 1 and the set of minimizers is unchanged.
□
Lemma 2 (Coordinatewise ray partition). Let R = K[z1 , . . . , zm ] with m ≥ 1, and let M ⊆ R
be a nonzero monomial ideal whose minimal monomial generators have degree at most dj in each
variable zj for 2 ≤ j ≤ m (for some integers dj ≥ 0). Then M admits a finite Stanley decomposition
L
M= Q
q=1 vq K[Wq ] with Wq ⊆ {z1 , . . . , zm } and |Wq | ≥ 1 for every q.
Proof. Let Γ :=
set

Qm

j=2 {0, . . . , dj } (a single empty tuple when m = 1). For each γ = (γ2 , . . . , γm ) ∈ Γ,

W (γ) := {z1 } ∪ {zj : 2 ≤ j ≤ m and γj = dj },
so |W (γ)| ≥ 1. Every monomial z β ∈ R determines a unique γ ∈ Γ via γj := min(βj , dj ) (2 ≤ j ≤ m),
and satisfies βj ≥ γj with strict inequality possible only when zj ∈ W (γ). Because every minimal
γm ∈ M .
generator of M has degree at most dj in each zj (j ≥ 2), we have z β ∈ M ⇐⇒ z1β1 z2γ2 · · · zm


6

LLUIS ERIKSSON

γm ∈ M } is nonempty, let c be its least element.
For each γ ∈ Γ such that {c ∈ N : z1c z2γ2 · · · zm
γ
β1 γ2
γ
m
Since M is an ideal, z1 z2 · · · zm ∈ M ⇐⇒ β1 ≥ cγ . Therefore

M=

M cγ γ
2

γm
z1 z2 · · · zm
K[W (γ)],

γ

summed over the nonempty cells (at least one since M ̸= 0, and at most |Γ| in total). Each summand
is free over K[W (γ)] and has dimension |W (γ)| ≥ 1.
□
3. Proof of Theorem 1 and Generalization
Proof of Theorem 1. Write A = {a1 , . . . , ar } and B = {b1 , . . . , bs }. Since |E| ≥ 1, both r ≥ 1 and
s ≥ 1, and I(G)k ̸= 0 (as xki yjk ∈ I(G)k for any edge {ai , bj } ∈ E).
Step 1: Capped-cell ray decomposition in XA . For each tuple α′ = (α2′ , . . . , αr′ ) ∈ {0, . . . , k}r−1
(a single empty tuple when r = 1), define
ZA (α′ ) := {x1 } ∪ {xi : 2 ≤ i ≤ r and αi′ = k}.
Every exponent vector γ = (γ1 , γ ′ ) ∈ NA uniquely determines α′ ∈ {0, . . . , k}r−1 via αi′ = min(γi , k)
(2 ≤ i ≤ r), and satisfies γi − αi′ > 0 =⇒ xi ∈ ZA (α′ ). For fixed α′ , set
J−1 (α′ ) := 0,

Jt (α′ ) := J(t,α′ ) ⊆ SB

By Lemma 1(b), we have J(γ1 ,γ ′ ) = Jmin(γ1 ,k)

(0 ≤ t ≤ k).

(α′ ) and the monotone chain

0 = J−1 (α′ ) ⊆ J0 (α′ ) ⊆ J1 (α′ ) ⊆ · · · ⊆ Jk (α′ ).
Hence a monomial xγ y β (assigned to α′ ) lies in I(G)k if and only if there exists a (necessarily
unique) index t ∈ {0, . . . , k} such that y β ∈ Jt (α′ ) \ Jt−1 (α′ ) and t ≤ min(γ1 , k); since t ≤ k, the
latter condition is equivalent to t ≤ γ1 . Setting Dt (α′ ) := {β ∈ NB : y β ∈ Jt (α′ ) \ Jt−1 (α′ )}, and
identifying SA ⊗K SB ∼
= S via canonical multiplication, we obtain the K-vector space direct sum
decomposition
I(G)k =

M

k 
M

′


xt1 xα K[ZA (α′ )] ⊗K Vt (α′ ) ,

Vt (α′ ) :=

M

K · y β ⊆ SB .

(1)

β∈Dt (α′ )

α′ ∈{0,...,k}r−1 t=0

Since |ZA (α′ )| ≥ 1 for every α′ , it suffices to show that for every α′ and every t ∈ {0, . . . , k} with
Dt (α′ ) ̸= ∅, the subspace Vt (α′ ) admits a finite direct sum decomposition into Stanley spaces y ν K[W ]
with W ⊆ XB and |W | ≥ 1.
Step 2: The case t = 0. Here V0 (α′ ) = J0 (α′ ) is a nonzero monomial ideal of SB . By
Lemma 1(e)(ii) applied with T = B, every minimal monomial generator of J0 (α′ ) has degree at most
k in every variable of XB . Applying Lemma 2 with dj = k yields a finite Stanley decomposition
L 0 βq
V0 (α′ ) = Q
q=1 y K[Wq ] with Wq ⊆ XB and |Wq | ≥ 1.
Step 3: The case 1 ≤ t ≤ k via the unique maximum barrier minimizer. Fix α′ ∈
{0, . . . , k}r−1 and t ∈ {1, . . . , k} with D := Dt (α′ ) ̸= ∅. Set α := (t − 1, α′ ) ∈ NA , so (t, α′ ) = α + e1 ,
Jt−1 (α′ ) = Jα , and Jt (α′ ) = Jα+e1 .
For every β ∈ D, Lemma 1(a) gives minS fα,β (S) ≤ k − 1 and minS fα+e1 ,β (S) ≥ k. Since
Lemma 1(d) gives fα+e1 ,β (S) ≤ fα,β (S) + 1 for all S ⊆ B, integrality forces
min fα,β (S) = k − 1

S⊆B

and

min fα+e1 ,β (S) = k.

S⊆B

(2)

Let M(β) := {S ⊆ B : fα,β (S) = k − 1} =
̸ ∅. Then:
(P1) Nonemptiness: For every S ∈ M(β), Lemma 1(d) and (2) give k ≤ fα+e1 ,β (S) = (k − 1) +
1a1 ∈NG (S) , so a1 ∈ NG (S) and in particular S ̸= ∅.


STANLEY DEPTH OF POWERS OF BIPARTITE EDGE IDEALS

7

(P2) Unique maximum minimizer: For any S1 , S2 ∈ M(β), submodularity (Lemma 1(c)) yields
fα,β (S1 ∪ S2 ) + fα,β (S1 ∩ S2 ) ≤ fα,β (S1 ) + fα,β (S2 ) = 2(k − 1).
Since both terms on the left are at least k − 1, both
equal k − 1, so S1 ∪ S2 ∈ M(β). Because
S
B is finite and M(β) ̸= ∅, the union T ∗ (β) := S∈M(β) S lies in M(β) and is the unique
maximum minimizer of fα,β . By (P1), T ∗ (β) ̸= ∅.
F
Partition D = ∅̸=T ⊆B ST , where ST := {β ∈ D : T ∗ (β) = T }. For each nonempty T ⊆ B, set
dT := k − 1 − α(NG (T )), and define
(

∆T :=

δ ∈ NB\T :

P

bj ∈B\T δj = dT

∅

if dT ≥ 0 (and dB = 0 when T = B),
otherwise.

(When T = B and dB = 0, ∆B is a singleton containing the empty tuple.) Whenever β ∈ ST , the
equality fα,β (T ) = k − 1 gives β(B \ T ) = dT , so δ := β|B\T ∈ ∆T (and ST = ∅ whenever ∆T = ∅).
For each nonempty T ⊆ B and each δ ∈ ∆T , write (δ, γ) ∈ NB for the vector agreeing with δ on
B \ T and γ ∈ NT on T , and define the fiber
UT,δ := {γ ∈ NT : (δ, γ) ∈ ST }.
Suppose UT,δ ̸= ∅. Then:
(C1) Upward closure: If γ ∈ UT,δ and η ∈ NT , set β := (δ, γ) and β ′ := (δ, γ + η). For every
S ⊆ B, fα,β ′ (S) = fα,β (S) + η(T \ S) ≥ fα,β (S) ≥ k − 1, with equality at S = T . Any
S with fα,β ′ (S) = k − 1 must satisfy fα,β (S) = k − 1 and hence S ⊆ T ∗ (β) = T . Thus
minS fα,β ′ (S) = k − 1 and T ∗ (β ′ ) = T . Likewise fα+e1 ,β ′ (S) ≥ fα+e1 ,β (S) ≥ k for all S ⊆ B.
By Lemma 1(a), γ + η ∈ UT,δ .
(C2) Coordinate capping at k: If γ ∈ UT,δ , define γ̄ ∈ {0, . . . , k}T by γ̄j := min(γj , k). Then
(δ, γ̄) = capT,k (δ, γ). By Lemma 1(e)(iii), fα,(δ,γ̄) has minimum value k − 1 and the exact
same minimizers as fα,(δ,γ) , so T ∗ (δ, γ̄) = T . By Lemma 1(e)(ii), fα+e1 ,(δ,γ̄) (S) ≥ k for all
S ⊆ B. Hence γ̄ ∈ UT,δ .
L
By (C1), MT,δ := γ∈UT,δ K · y γ is a nonzero monomial ideal of RT := K[yb : b ∈ T ]. By (C2),
every minimal monomial generator of MT,δ has degree at most k in every variable of RT . Since
LQT,δ γq
T ̸= ∅, Lemma 2 (with dj = k) yields a finite Stanley decomposition MT,δ = q=1
y K[Wq ] with
Wq ⊆ {yb : b ∈ T } and |Wq | ≥ 1. Hence
Vt (α′ ) =

M

T,δ
M Q
M

y δ y γq K[Wq ].

∅̸=T ⊆B δ∈∆T q=1
ST ̸=∅ UT,δ ̸=∅

Substituting Steps 2 and 3 into (1) yields a finite Stanley decomposition of I(G)k whose spaces
′
′
are of the form xα y βq K[ZA (α′ ) ∪ Wq ] (for t = 0) and xt1 xα y δ y γq K[ZA (α′ ) ∪ Wq ] (for 1 ≤ t ≤ k). In
every summand, |(ZA (α′ ) ∪ Wq ) ∩ XA | = |ZA (α′ )| ≥ 1 and |(ZA (α′ ) ∪ Wq ) ∩ XB | = |Wq | ≥ 1, so
sdepthS (I(G)k ) ≥ 2.
□
Remark 1 (Counterexample to the unrestricted ideal statement). For r = s = 2, let M =
(XA )3 (XB )2 + (XA )2 (XB )3 ⊆ K[x1 , x2 , y1 , y2 ]. Then M ⊆ (XA )(XB ), its minimal generators are the
4·3+3·4 = 24 monomials of degree 5 with bidegree (3, 2) or (2, 3), and dimK M6 = 5·3+4·4+3·5 = 46.
If M admitted a Stanley decomposition of depth at least 2, each of the 24 degree-5 minimal generators would initiate a distinct Stanley space of dimension at least 2, contributing at least 48
linearly independent monomials to M6 , a contradiction. By Lemma 2, sdepthS (M ) = 1. Thus the
unrestricted numerical bound sdepthS (M ) ≥ 2 (and hence also the stronger two-sided condition)
fails in general. In Theorem 1, the barrier structure ensures that the selected maximum minimizer


8

LLUIS ERIKSSON

T ∗ (β) is nonempty and that each fiber UT,δ obtained by fixing T and the outside exponents δ is
upward-closed.
Remark 2 (First-violated-barrier alternative). As noted in refereeing, Step 3 can also be executed
without submodularity by fixing any total order on the subsets of B and assigning each β ∈ D to
the first subset T with fα,β (T ) < k. Increasing coordinates on T preserves that equality (= k − 1),
preserves all earlier satisfied barriers (≥ k), and preserves all bumped inequalities (≥ k). We retain
the canonical maximum-minimizer selection T ∗ (β) in Theorem 1 because it is order-independent
and matches the Lean formalization in Section 5.
The same first-violation idea yields a broader irreducible-decomposition theorem that recovers
Theorem 1 (since each PTk is an intersection of irreducible ideals with radical PT , and a1 ∈ NG (T )
implies T ̸= ∅, so B \ T ⊊ B):
Proposition 1. Let T
K be a field, let A and B be finite nonempty disjoint sets with variables XA
and XB , and let J = m
λ=1 Qλ ⊆ S = K[XA ∪ XB ] be a nonzero proper monomial ideal written as a
finite intersection of proper irreducible monomial ideals
p

q

Qλ = xaλ,a : a ∈ Aλ , yb λ,b : b ∈ Bλ


(pλ,a , qλ,b ≥ 1).

Suppose there exists a distinguished element a1 ∈ A such that every λ with a1 ∈ Aλ satisfies
L
Bλ ⊊ B. Then J admits a finite Stanley decomposition J = Q
q=1 uq K[Zq ] with |Zq ∩ XA | ≥ 1 and
|Zq ∩ XB | ≥ 1 for every q.
Proof. Set k := max({1} ∪ {pλ,a , qλ,b }). For every coordinate v, capping its exponent at k preserves
membership in every Qλ , and hence in J. Define Jα := (J : xα ) ∩ SB , and apply the exact same
capped-cell decomposition (1) in XA (Step 1) and Lemma 2 for t = 0 (Step 2). For 1 ≤ t ≤ k and
′
′
β ∈ Dt (α′ ), we have x(t−1,α ) y β ∈
/ J and x(t,α ) y β ∈ J. Let λ∗ (β) ∈ [m] be the least index such that
′
x(t−1,α ) y β ∈
/ Qλ∗ (β) . Since bumping x1 from t − 1 to t places the monomial inside Qλ∗ (β) , we must
have a1 ∈ Aλ∗ (β) and t = pλ∗ (β),a1 . By hypothesis, Tλ := B \ Bλ is nonempty for every selectable
λ. For fixed selectable λ, each coordinate b ∈ Bλ satisfies 0 ≤ βb ≤ qλ,b − 1, leaving finitely many
choices for δ := β|Bλ . Increasing coordinates in Tλ leaves membership in Qλ unchanged (as Qλ
does not involve Tλ ), preserves membership in every Qµ with µ < λ, and preserves membership
′
of x(t,α ) y β in J. Capping Tλ -coordinates at k preserves membership in every Qµ , hence preserves
λ∗ (β) = λ and membership in J after bumping. Thus each nonempty fiber on Tλ spans a nonzero
monomial ideal in K[yb : b ∈ Tλ ] with minimal generators capped at k, and Lemma 2 yields a finite
decomposition with |Wq | ≥ 1.
□
4. Corollaries
Proof of Corollary 1. If G is non-bipartite, sdepthS (I(G)k ) ≥ p + 1 is Corollary 3.2 of [5]. Assume
G is bipartite. Since |E| ≥ 1, choose a connected component H of G with |E(H)| ≥ 1; then G \ V (H)
has h = p−1 bipartite connected components (counting isolated vertices). Let S ′ = K[xv : v ∈ V (H)].
By Theorem 3.1 of [5] and Theorem 1 applied to H for every 1 ≤ l ≤ k,
sdepthS (I(G)k ) ≥ min sdepthS ′ (I(H)l ) + (p − 1) ≥ 2 + (p − 1) = p + 1.


1≤l≤k

□

Proof of Corollary 2. By Trung [11, Theorems 4.4 and 4.6] (stated as Theorem 2.4 in [5]), we have
depthS (S/I(G)k ) = p for every integer k ≥ n − 1. Because G has at least one edge, I(G)k is a
nonzero proper ideal and any bipartite component containing an edge has at least two vertices, so
p ≤ n − 1 < n = depthS (S). The depth lemma applied to the short exact sequence 0 → I(G)k →
S → S/I(G)k → 0 yields depthS (I(G)k ) = p + 1, and Corollary 1 gives sdepthS (I(G)k ) ≥ p + 1 =
depthS (I(G)k ).
□


STANLEY DEPTH OF POWERS OF BIPARTITE EDGE IDEALS

9

Proof of Corollary 3. Let p be the number of bipartite connected components of G (counting
isolated vertices). By Simis, Vasconcelos, and Villarreal [9], I(G) is normal, so I(G)k is integrally
T
closed for all k ≥ 1. (Alternatively, Lemma 1(a) writes I(G)k = T ⊆B PTk as an intersection
of powers of variable-generated prime ideals, each integrally closed.) The fiber cone of I(G)k
is the k-th Veronese subring of the fiber cone of I(G), so ℓ(I(G)k ) = ℓ(I(G)) = n − p by [12,
p. 50]. Corollary 1 gives sdepthS (I(G)k ) ≥ p + 1 = n − ℓ(I(G)k ) + 1, while [5, Theorem 2.3] gives
sdepthS (S/I(G)k ) ≥ p = n − ℓ(I(G)k ).
□
5. Formalization and Exact Computational Verification
Theorem 1 and Proposition 1 are proved analytically in Section 3 and do not depend on computer
verification. The companion repository provides author-reported auxiliary artifacts documented
below.
5.1. Pure-Init Lean 4.36.0 formalization. The file lean/BipartiteSdepth.lean compiles
cleanly under Lean 4.36.0 (warningAsError enabled, zero Mathlib, zero sorry, zero axiom, zero
native_decide) and passes lake env leanchecker –fresh BipartiteSdepth. The 20 declarations audited in lean/AuditAxioms.lean cover:
• Modularity and submodularity (betaOut_modular, alphaIn_submodular,
barrier_submodular) for all finite bipartite adjacency predicates adj : Nat -> Nat ->
Bool and nonnegative integer weight functions alpha beta : Nat -> Nat.
• Unit bump and minimizer nonemptiness (barrier_bump_eq, barrier_bump_le,
minimizer_touches_a0, minimizer_nonempty).
• Existence and uniqueness of the maximum minimizer T ∗ (maxMin_exists,
maxMin_unique).
• Upward closure and T ∗ -invariance (upward_closure_preserves_maxMin,
upward_closure_preserves_bump_ge).
• Coordinate capping at k (cap_preserves_maxMin).
• Uniqueness and existence of the first index t ≤ k in a stabilized monotone filtration
(firstTrue_unique, ray_filtration_unique).
• Partial checks of three finite candidate families for K2 at k = 1 (1 space), P4 at k = 2 (12
spaces), and C4 at k = 2 (15 spaces): certK2k1_valid, certK2k1_in_power,
certP4k2_valid, certP4k2_in_power, certC4k2_valid, certC4k2_in_power.
Of these 20 declarations, 19 depend only on axioms in {propext, Quot.sound} (including the 6
finite candidate checks, which depend only on propext), and maxMin_exists depends on {propext,
Classical.choice, Quot.sound}. None uses sorryAx, custom axioms, or Lean.ofReduceBool.
Honest scope limit: The Lean module does not formalize König’s theorem, completeness/covering
of the three finite candidate families (it checks pairwise disjointness, |Zq ∩ XA | ≥ 1, |Zq ∩ XB | ≥ 1,
and barrier membership ≥ k of every generator), Proposition 1, or the commutative-algebraic
bridges in Corollaries 1, 2, and 3.
5.2. Exact Python verification and auxiliary numerical check. The script verify/verify_zero_float.py
uses pure integer and Fraction arithmetic (zero floating-point constants, float names, or floatingpoint imports). It implements a two-part specialization of (1):
(1) On the saturated region U = {α ∈ NA : ∃ i ≥ 2 with αi ≥ k}, it caps every A-coordinate
slice (a) = {x : a = k} (nonempty in U), applying Lemma 2
(including α1 ) at k and uses ZA
i
i
directly to each nonzero slice ideal Ja .
(2) On the complementary region U c = {α ∈ NA : αi < k for all i ≥ 2}, it retains Step 2
explicitly whenever J0 (α′ ) ̸= 0 and applies Step 3 for 1 ≤ t ≤ k.


10

LLUIS ERIKSSON

Throughout, Lemma 2 is invoked with the tighter coordinatewise cutoffs dj = max{degzj u : u ∈
G(M )}, which accounts for the exact Q counts in Table 1 (for example, Q = 12 for (P4 , 2) rather
than 15 under uniform d = 2, and min |Zq | = 3 for (C6 , 1)).
For each of the 13 witness pairs in Table 1, verify_zero_float.py verifies:
(1) |Zq ∩ XA | ≥ 1 and |Zq ∩ XB | ≥ 1 (hence |Zq | ≥ 2) for every space;
(2) algebraic pairwise disjointness of all distinct spaces;
(3) membership uq ∈ I(G)k for every apex via Kuhn’s augmenting-path matching on H(α, β),
plus matching-barrier equality on the lexicographically first König vectors in {0, . . . , c}n ,
where c = k + 1 for n < 6 and c = min(k + 1, 2) for n ≥ 6;
P
uq Q
(4) exact equality of the multivariate rational Hilbert series HI(G)k (t) and Q
c∈Zq (1 −
q=1 t
tc )−1 at the interior rational point ti = 2/(5 + i) ∈ (0, 1) (0 ≤ i < n). Because every cone
is contained in I(G)k and the cones are pairwise disjoint, the difference power series has
nonnegative coefficients; vanishing at one strictly positive interior point therefore proves
global coverage;
(5) agreement between the number of ideal monomials and the number of cone-covered monomials
inside the full box {0, . . . , k + 1}n (reported in column In box). Since all apex coordinates
satisfy uq,c ≤ k, membership in I(G)k is invariant under capping at k and membership in
every cone is invariant under capping at k + 1, so equality on {0, . . . , k + 1}n likewise implies
global equality.
Separately, verify/hp_check.py performs an auxiliary 50-digit floating-point consistency check
(using mpmath, not claimed as zero-float) of all 13 rational Hilbert-series identities at both rational
and transcendental points. Regression checks live in tests/test_suite.py (pytest -W error),
and verify/check_tex_parity.py parses Table 1 directly from this source file and asserts exact
equality with verify/results.json.
Table 1. Exact integer/rational witness verification across 13 finite pairs (G, k).
Columns report vertex count n, edge count |E|, power k, minimal generator
count µ(I(G)k ), Stanley-space count Q (using coordinatewise cutoffs dj ), minimum dimension minq |Zq | (all spaces satisfy |Zq ∩ XA | ≥ 1 and |Zq ∩ XB | ≥ 1),
number of ideal monomials inside the full box {0, . . . , k + 1}n (sizes (k + 2)n :
9, 25, 125, 256, 625, 256, 625, 64, 256, 1024, 729, 4096, 4096), and number of sampled
(α, β) pairs verified for matching-barrier equality.
Graph G n |E| k µ(I(G)k )
K2
K2
P3
P4
P4
C4
C4
K2 ⊔ v
K2 ⊔ K2
K2,3
C6
C6
C6 + e

2
2
3
4
4
4
4
3
4
5
6
6
6

1
1
2
3
3
4
4
1
2
6
6
6
7

1
3
3
2
3
2
3
2
2
2
1
2
2

Q min |Zq | In box König

1
1
1
1
4
4
6 12
10 22
9 15
16 28
1
3
3
9
18 45
6 23
21 139
26 150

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
3
2
2

4
4
38
153
320
169
361
16
137
780
664
3516
3544

9
25
40
81
120
81
120
27
81
120
100
150
150


STANLEY DEPTH OF POWERS OF BIPARTITE EDGE IDEALS

11

On K2 ⊔ v (k = 2), placing the isolated vertex v inside B yields a valid three-space decomposition
of dimension 2 directly from Theorem 1. To obtain sdepth(I(K2 ⊔ v)2 ) = 3 = p + 1 as in Corollary 1,
one does not adjoin xv to the three spaces (which would create overlaps), but instead starts from the
one-space decomposition I(K2 )2 = x2 y 2 K[x, y] and adjoins xv to obtain I(K2 ⊔ v)2 = x2 y 2 K[x, y, xv ]
(equivalently, consolidates the three cells first). Figure 1 plots µ(I(G)k ) and Q across all 13 cases.
(a) Partition ℕ A =  ⊔ c (r = 2, k = 3)

(b) Constructed decompositions (all |ZA|, |ZB| ≥ 1)
μ(I(G)k)

140

Stanley spaces

120

4

100

3

Count

Exponent α2 (variable x2)

: |ZA(γ)| ≥ 1 (box cells Cγ)

2

80
60
40

1

c: k r − 1 rays along x1

0
0

1

2

3

20
0

4

Exponent α1 (variable x1)

P4
P4
K2, 3
C4
C4
C6
C6
C6+e
(k = 2) (k = 3) (k = 2) (k = 3) (k = 2) (k = 1) (k = 2) (k = 2)

Figure 1. Summary of the 13 exact integer/rational witness decompositions in
Table 1: minimal generator count µ(I(G)k ) versus Stanley-space count Q under
coordinatewise ray cutoffs, all satisfying |Zq ∩ XA | ≥ 1 and |Zq ∩ XB | ≥ 1.

6. Conclusion
For every field K, every finite simple bipartite graph G = (A ⊔ B, E) with |E| ≥ 1, and every
integer k ≥ 1, the ideal I(G)k admits an explicit finite Stanley decomposition in which every space
satisfies |Zq ∩ XA | ≥ 1 and |Zq ∩ XB | ≥ 1, hence sdepthS (I(G)k ) ≥ 2. This resolves Question 3.3
of Seyed Fakhari [5] affirmatively via a direct, elementary, characteristic-free proof independent
of the size-bound literature [7, 8] (while noting that sizeS (I(G)k ) = 1 ties the purely numerical
bound to the general status of sdepthS (J) ≥ 1 + sizeS (J) for non-squarefree ideals). The underlying
irreducible-decomposition mechanism extends directly to Proposition 1, and combining Theorem 1
with published results yields sdepthS (I(G)k ) ≥ p + 1, Stanley’s inequality for k ≥ |V (G)| − 1, and
both clauses of Conjecture 2.6 of [2] for all powers of bipartite edge ideals.
Appendix A. Self-Contained Referee Appendix
A.1. Worked example: P4 with k = 2. Let G = P4 with A = {a1 , a2 }, B = {b1 , b2 }, variables
(x1 , x2 , y1 , y2 ), and edges {a1 , b1 }, {a2 , b1 }, {a2 , b2 }. Then I(G)2 has µ = 6 minimal generators:
x22 y22 ,

x22 y1 y2 ,

x22 y12 ,

x1 x2 y1 y2 ,

x1 x2 y12 ,

x21 y12 .

Under the two-part construction with coordinatewise cutoffs dj in Lemma 2:
• On U (α2 ≥ 2), Ja = (y12 , y1 y2 , y22 ) for each capped vector a ∈ {(0, 2), (1, 2), (2, 2)}. With
d2 = 2 along y1 , Lemma 2 splits Ja into y12 K[y1 ], y1 y2 K[y1 ], and y22 K[y1 , y2 ], yielding 3×3 = 9
spaces:
(0, 2, 2, 0) Z={x2 , y1 },

(0, 2, 1, 1) Z={x2 , y1 },

(0, 2, 0, 2) Z={x2 , y1 , y2 },

(1, 2, 2, 0) Z={x2 , y1 },

(1, 2, 1, 1) Z={x2 , y1 },

(1, 2, 0, 2) Z={x2 , y1 , y2 },

(2, 2, 2, 0) Z={x1 , x2 , y1 },

(2, 2, 1, 1) Z={x1 , x2 , y1 },

(2, 2, 0, 2) Z={x1 , x2 , y1 , y2 }.


12

LLUIS ERIKSSON

(The unified partition (1) consolidates these into 3 spaces by keeping x1 free for α2′ = 2.)
• On U c with α2′ = 0: J0 (0) = J1 (0) = 0 and J2 (0) = (y12 ). At t = 2, α = (1, 0) and every β
with β1 ≥ 2 has unique maximum minimizer T ∗ (β) = B (with fα,β (B) = 1, dB = 0, and
fα+e1 ,β (S) ≥ 2 for all S). Thus MB,∅ = (y12 ); Lemma 2 with coordinatewise cutoff d2 = 0
gives the single space (2, 0, 2, 0) Z = {x1 , y1 , y2 } (uniform d = 2 splits it into three spaces
that consolidate to the same cone).
• On U c with α2′ = 1: J0 (1) = 0 and J1 (1) = J2 (1) = (y12 , y1 y2 ). At t = 1, α = (0, 1), and
both minimal generators β = (2, 0), (1, 1) (and all their multiples) have T ∗ (β) = B with
fα,β (B) = 1 and fα+e1 ,β (S) ≥ 2. Thus MB,∅ = (y12 , y1 y2 ); Lemma 2 with coordinatewise
cutoff d2 = 1 gives the two spaces (1, 1, 2, 0) Z = {x1 , y1 } and (1, 1, 1, 1) Z = {x1 , y1 , y2 }
(uniform d = 2 would give three spaces whose last two consolidate into y1 y2 K[y1 , y2 ]).
In total, 9 + 1 + 2 = 12 spaces, matching certP4k2 in Lean and row (P4 , 2) of Table 1. (Using
uniform d = 2 throughout yields 15 spaces in the two-part construction, or 6 spaces in the unified
partition (1).)
A.2. Complete dependency map.
• Theorem 1: Lemma 1 (König’s theorem on finite bipartite graphs, modularity, submodularity, unit bump, coordinate capping), Lemma 2 (coordinatewise ray partition), and (1).
Characteristic-free.
• Proposition 1: Lemma 2 and (1) applied to a finite irreducible intersection. Characteristicfree.
• Corollary 1: Theorem 1 + Theorem 3.1 and Corollary 3.2 of [5].
• Corollary 2: Corollary 1 + Theorems 4.4 and 4.6 of [11] (depth lemma).
• Corollary 3: Corollary 1 + normality of bipartite edge ideals [9] + Veronese invariance of
analytic spread + ℓ(I(G)) = n − p [12, p. 50] + quotient bound [5, Theorem 2.3].
A.3. Artifact manifest and reproduction commands.
• lean/BipartiteSdepth.lean, lean/AuditAxioms.lean, lean/lakefile.toml,
lean/lean-toolchain (Lean 4.36.0, Pure-Init);
• verify/verify_zero_float.py, verify/hp_check.py, verify/check_tex_parity.py,
verify/results.json, verify/full_certs.json;
• tests/test_suite.py;
• figures/make_figure.py, figures/ray_partition_summary.pdf;
• paper/main.tex, paper/main.pdf;
• SHA256SUMS (LF line endings) and .github/workflows/ci.yml.
Reproduction commands from the repository root:
python3 verify/verify_zero_float.py
python3 verify/hp_check.py
python3 verify/check_tex_parity.py
pytest -W error -q
(cd lean && lake build && lake env lean AuditAxioms.lean \
&& lake env leanchecker --fresh BipartiteSdepth)
python3 figures/make_figure.py
(cd paper && pdflatex main.tex && pdflatex main.tex && pdflatex main.tex)
sha256sum -c SHA256SUMS
References
[1] A. M. Duval, B. Goeckner, C. J. Klivans, and J. L. Martin, A non-partitionable Cohen-Macaulay simplicial
complex, Adv. Math. 299 (2016), 381-395.
[2] S. A. Seyed Fakhari, Stanley depth of the integral closure of monomial ideals, Collect. Math. 64 (2013), 351-362.


STANLEY DEPTH OF POWERS OF BIPARTITE EDGE IDEALS

13

[3] S. A. Seyed Fakhari, Stanley depth of weakly polymatroidal ideals and squarefree monomial ideals, Illinois J. Math.
57 (2013), no. 3, 871-881.
[4] S. A. Seyed Fakhari, On the Stanley depth and size of monomial ideals, preprint, arXiv:1503.03736 (2015).
[5] S. A. Seyed Fakhari, On the Stanley depth of powers of edge ideals, J. Algebra 489 (2017), 463-474
(arXiv:1509.04988).
[6] S. A. Seyed Fakhari, Stanley depth of powers of edge ideals of bipartite graphs, Collect. Math. 70 (2019), 447-459
(arXiv:1808.03189).
[7] J. Herzog, D. Popescu, and M. Vladoiu, Stanley depth and size of a monomial ideal, Proc. Amer. Math. Soc. 140
(2012), no. 2, 493-504 (arXiv:1011.6462).
[8] D. Popescu, Size and Stanley depth of monomial ideals, preprint, arXiv:1602.06760v10 (2016).
[9] A. Simis, W. V. Vasconcelos, and R. H. Villarreal, On the ideal theory of graphs, J. Algebra 167 (1994), no. 2,
389-416.
[10] R. P. Stanley, Linear Diophantine equations and local cohomology, Invent. Math. 68 (1982), no. 2, 175-193.
[11] T. N. Trung, Stability of depths of powers of edge ideals, J. Algebra 452 (2016), 157-187.
[12] W. Vasconcelos, Integral Closure, Rees Algebras, Multiplicities, Algorithms, Springer Monographs in Mathematics,
Springer, Berlin, 2005.
Independent Researcher
