# Tamari Interval Diagrams and Chapoton's Valence Polynomial: Direct Proofs of Degree Minimality, Motzkin Bijection, and the Antichain Property

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FZ23QZYQC9SJ8E1/](https://airr.science/papers/ARR-2026-4FZ23QZYQC9SJ8E1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FZ23QZYQC9SJ8E1/ARR-2026-4FZ23QZYQC9SJ8E1-v1.pdf](https://airr.science/papers/ARR-2026-4FZ23QZYQC9SJ8E1/ARR-2026-4FZ23QZYQC9SJ8E1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FZ23QZYQC9SJ8E1` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, combinatorics, Tamari lattice, Tamari intervals, valence polynomial, Motzkin numbers, non-crossing partial matchings, antichain, Lean 4, exact integer verification
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264fz23qzyqc9sj8e1.v1](https://n2t.net/ark:/77985/a1arr20264fz23qzyqc9sj8e1.v1)

## How to Cite

> Lluis Eriksson (2026). Tamari Interval Diagrams and Chapoton's Valence Polynomial: Direct Proofs of Degree Minimality, Motzkin Bijection, and the Antichain Property. AIRR.SCIENCE, ARR-2026-4FZ23QZYQC9SJ8E1 (v1). https://airr.science/papers/ARR-2026-4FZ23QZYQC9SJ8E1/

```bibtex
@article{arr_2026_4fz23qzyqc9sj8e1,
  author  = {Lluis Eriksson},
  title   = {{Tamari Interval Diagrams and Chapoton's Valence Polynomial: Direct Proofs of Degree Minimality, Motzkin Bijection, and the Antichain Property}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FZ23QZYQC9SJ8E1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FZ23QZYQC9SJ8E1/},
}
```

## Abstract

In 2017, F. Chapoton introduced a four-variable valence polynomial D_n(x,y,ybar,xbar) enumerating intervals in the Tamari lattice Tam_n according to the four edge types incident to an interval (S,T) in the Hasse diagram of Int(Tam_n) (arXiv:1711.05027v1; Ann. Math. Blaise Pascal 25 (2018), no. 2, pp. 299 to 314). Building on the interval-diagram encoding of Tamari intervals due to Combe (arXiv:1904.05841, arXiv:1904.00658) and the interval-poset framework of Chatel and Pons (arXiv:1311.3922; J. Combin. Theory Ser. A 134 (2015), pp. 58 to 97), written here in inorder endpoint coordinates (f,g) on {0,...,n-1}, we obtain elementary expressions for all four valence exponents (deg_x, deg_y, deg_ybar, deg_xbar) and analyze three claims from Section 4.1 of Chapoton (arXiv:1711.05027v1) for all n >= 1 without assuming Conjecture 2.2: (1) Conjecture 4.6 (degree minimality): direct combinatorial proof via singleton blocking witnesses that deg_x+deg_y+deg_ybar >= n-1 and deg_xbar+deg_y+deg_ybar >= n-1, hence deg_x+deg_y+deg_ybar+deg_xbar >= n-1 with equality iff S=T, with sharp minimum n for S<T (n >= 2); we also note this follows from Chapoton's Proposition 4.4 and Lemma 4.1. (2) Conjecture 4.7 (Motzkin enumeration): C_n = F^full_n (which also follows from Chapoton's Lemma 4.3), plus an explicit bijection C_n ~= NCM(n-1) with non-crossing partial matchings on {0,...,n-2}, yielding sum_{k=0}^{floor((n-1)/2)} binom(n-1, 2k) C_k (x xbar)^{n-1-k} (y ybar)^k and |C_n| = M_{n-1} (OEIS A001006). (3) The antichain remark following Conjecture 4.7: C_n is an antichain in Int(Tam_n). Conjecture 2.2 is not proved here; extending Chapoton's global symmetry check through n=8, we report an eight-invariant fiber symmetry holding across all 138,647 intervals of Tam_1,...,Tam_8 (0 asymmetries). Accompanied by exact zero-float Python verification for 1 <= n <= 8 and matching converse for n=9,10, a 50-digit mpmath 1.3.0 numerical cross-check (not a proof of exactness), and 32 audited Pure-Init Lean 4.36.0 model-level declarations over FG_n using only standard axioms within {propext, Classical.choice, Quot.sound}.

## Full Text

AIRR.SCIENCE · ARR-2026-4FZ23QZYQC9SJ8E1 v1 [Mathematics] 19 Dec 2026

Tamari Interval Diagrams and Chapoton’s Valence Polynomial:
Direct Proofs of Degree Minimality, Motzkin Bijection,
and the Antichain Property
Lluis Eriksson
December 19, 2026

Abstract
In 2017, F. Chapoton introduced a four-variable valence polynomial Dn (x, y, ȳ, x̄) enumerating intervals in the Tamari lattice Tamn according to the four edge types incident to an interval
(S, T ) in the Hasse diagram of Int(Tamn ) (arXiv:1711.05027v1; Ann. Math. Blaise Pascal 25
(2018), no. 2, pp. 299 to 314). Building on the interval-diagram encoding of Tamari intervals due
to Combe (arXiv:1904.05841, arXiv:1904.00658) and the interval-poset framework of Châtel and
Pons (arXiv:1311.3922; J. Combin. Theory Ser. A 134 (2015), pp. 58 to 97), written here in inorder endpoint coordinates (f, g) on {0, . . . , n−1}, we obtain elementary expressions for all four
valence exponents (degx , degy , degȳ , degx̄ ) and analyze three claims from Section 4.1 of Chapoton (arXiv:1711.05027v1) for all n ≥ 1 without assuming Conjecture 2.2: (1) Conjecture 4.6
(degree minimality): we give a direct combinatorial proof via singleton blocking witnesses that
degx + degy + degȳ ≥ n − 1 and degx̄ + degy + degȳ ≥ n − 1, hence degx + degy + degȳ + degx̄ ≥
n − 1 with equality if and only if S = T , and we exhibit a construction showing that the minimum over non-trivial intervals S < T is n for every n ≥ 2 (we also note that Conjecture 4.6
follows directly from Chapoton’s Proposition 4.4 and Lemma 4.1). (2) Conjecture 4.7 (Motzkin
enumeration): we prove that Cn = {I ∈ Int(Tamn ) : degx + degy = degx̄ + degȳ = n − 1}
coincides with the class Fnfull = {(S, T ) ∈ Int(Tamn ) : degx = out(S) and degx̄ = in(T )}
of Proposition 4.8 (which also follows from Chapoton’s Lemma 4.3), and we establish an
explicit bijection Cn ∼
= NCM(n − 1) with non-crossing partial matchings on {0, . . . , n − 2}.
P⌊(n−1)/2⌋ n−1
n−1−k
This yields the four-variable refinement k=0
(y ȳ)k and |Cn | = Mn−1
2k Ck (xx̄)
(OEIS A001006). (3) The antichain remark following Conjecture 4.7: we prove that Cn is
an antichain in Int(Tamn ). Conjecture 2.2 (x̄ ↔ x symmetry of Dn ) is not proved here;
extending Chapoton’s experimental check of the global symmetry through n = 8, we report that the symmetry holds inside every fiber of an eight-invariant refinement across all
138,647 intervals of Tam1 , . . . , Tam8 (0 asymmetries). The analytical proofs are accompanied by author-reported computational and formal artifacts: a Python script checked syntactically for floating-point constructs that reproduces the Hasse-diagram assertions for 1 ≤ n ≤ 8
and the matching converse for n = 9, 10; a 50-digit mpmath 1.3.0 numerical cross-check (not
a proof of exactness); and a pure-Init Lean 4.36.0 library containing 32 audited declarations proving the stated model-level theorems over FG n using only standard axioms within
{propext, Classical.choice, Quot.sound}.

1

Introduction, Prior Work, and Summary of Results

Let n ≥ 1, and let Tamn be the
 Tamari lattice on the set of planar binary trees with n internal
2n
1
nodes (| Tamn | = Cn = n+1
n ). We orient covering relations S ⋖ T by right rotation:
((A, B), C) ⋖ (A, (B, C)).
Every planar binary tree with n internal nodes has n − 1 internal edges, each admitting a unique
rotation (either a right rotation if it is a left-child edge, or a left rotation if it is a right-child edge);
hence the undirected Hasse graph of Tamn is (n − 1)-regular (it is also the 1-skeleton of the simple
1


(n − 1)-dimensional associahedron). Let Int(Tamn ) = {(S, T ) ∈ Tamn × Tamn : S ≤ T } carry
the componentwise partial order (S, T ) ≤ (S ′ , T ′ ) ⇐⇒ S ≤ S ′ and T ≤ T ′ .
Conventions relative to Chapoton. We follow the theorem and conjecture numbering of
Chapoton’s preprint arXiv:1711.05027v1 [1] (published in Ann. Math. Blaise Pascal 25 (2018),
no. 2, pp. 299 to 314, DOI 10.5802/ambp.378). Note two minor convention differences: Chapoton
orients rotations in the opposite direction (so the right comb is minimal and the left comb maximal),
and records the full canopy of length n + 1 including the two forced extremal leaves. Horizontally
reflecting both trees gives an order-preserving identification between the two rotation conventions
that preserves all four edge-count exponents below, and dropping the two forced extremal letters
gives the reduced canopy of length n − 1 used in Section 5.
The four-variable valence polynomial is
X
Dn (x, y, ȳ, x̄) =
xdegx (S,T ) y degy (S,T ) ȳ degȳ (S,T ) x̄degx̄ (S,T ) ,
(S,T )∈Int(Tamn )

where the exponents count edges incident to (S, T ) in the Hasse diagram of Int(Tamn ):
degx (S, T ) = #{S ′ ∈ Tamn : S ⋖ S ′ ≤ T },
degy (S, T ) = #{T ′ ∈ Tamn : T ⋖ T ′ } = out(T ),
degȳ (S, T ) = #{S ′ ∈ Tamn : S ′ ⋖ S} = in(S),
degx̄ (S, T ) = #{T ′ ∈ Tamn : S ≤ T ′ ⋖ T }.
In arXiv:1711.05027v1, Chapoton proved a ternary symmetry of Dn (x, y, ȳ, 1) (Theorem 2.1),
conjectured the global symmetry Dn (x, y, ȳ, x̄) = Dn (x̄, y, ȳ, x) (Conjecture 2.2, equivalently
Dn (x, y, ȳ, x̄) = Dn (x, ȳ, y, x̄) by self-duality of Tamn , and checked it experimentally through
n = 8), characterized synchronous intervals as those with degy + degȳ = n − 1 (Theorem 2.3),
established the general finite-poset fact that degx = 0 ⇐⇒ degx̄ = 0 ⇐⇒ S = T (Lemma 4.1),
noted the upper bounds degx + degȳ , degx̄ + degy , degx + degy , degx̄ + degȳ , degy + degȳ ≤ n − 1
(Lemma 4.3), and proved degx + degy + degȳ ≥ n − 1 via functional equations (Proposition 4.4).
In Section 4.1 he recorded three statements:
 Conjecture 4.6: The only intervals of degree n − 1 in (x, y, ȳ, x̄) are the simple intervals
(S, S).
 Conjecture 4.7: The number of intervals of degree n − 1 in (x, y) and degree n − 1 in (x̄, ȳ)
is the Motzkin number Mn−1 (OEIS A001006, with M0 = 1, M1 = 1, M2 = 2, M3 = 4,
M4 = 9, . . . ).
 Antichain remark (after Conjecture 4.7): The subset Cn in Conjecture 4.7 appears to
induce an antichain in Int(Tamn ).

Immediately after Conjecture 4.7, Proposition 4.8 states that the number of intervals of degree n−1
in (x, ȳ) and degree n − 1 in (x̄, y) is a Motzkin number, noting its equivalence to Conjecture 4.7
modulo Conjecture 2.2.
Relation to prior encodings and to Chapoton’s lemmas. The pair encoding FG n defined
in Section 2 is not claimed as a new characterization of Tamari intervals: under the elementary
shift
ui+1 = f (i) − i,
vj+1 = j − g(j),
the conditions (R1), (R2), (L1), (L2), and (C) coincide with the compatible Tamari and dual
Tamari interval diagrams introduced by Combe [3] (see also the subtree-size interpretation and
recursive reconstruction in Combe [4]), building on the interval-poset characterization of Châtel
and Pons [2].
2


We also note explicitly which parts of Conjectures 4.6 and 4.7 already follow from results inside
Chapoton [1]:
 Combining Chapoton’s Proposition 4.4 (degx + degy + degȳ ≥ n−1) with Lemma 4.1 (degx̄ ≥
1 whenever S < T ) already implies degx + degy + degȳ + degx̄ ≥ n for S < T , and hence Conjecture 4.6. Our contribution in Section 3 is a direct combinatorial derivation via singleton
blocking witnesses (bypassing generating functions) together with a sharpness construction
attaining total degree n for every n ≥ 2.
 Combining Chapoton’s four upper bounds in Lemma 4.3 (degx + degy ≤ n − 1,
degx̄ + degȳ ≤ n − 1, degx + degȳ ≤ n − 1, and degx̄ + degy ≤ n − 1) already shows that
both simultaneous equality systems in Conjecture 4.7 and Proposition 4.8 are equivalent to
degx + degy + degȳ + degx̄ = 2(n − 1), giving Cn = Fnfull independently of Conjecture 2.2.
Our main new contributions in Section 4 are the explicit bijection Cn ∼
= NCM(n − 1)
with non-crossing partial matchings on {0, . . . , n − 2}, the resulting refined four-variable
polynomial, and the structural proof of the antichain property.

(We also note that recent poster announcements on symmetries of Dn exist in the combinatorics
literature; the results proved here rely only on elementary arguments presented in full below.)
Overview of results.
1. Theorem 2.3: Valence formulas for all four exponents (degx , degy , degȳ , degx̄ ) in the endpoint coordinates (f, g) ∈ F G n , including the direct proof of degy + degȳ ≤ n − 1 from
compatibility.
2. Theorem 3.2 (Conjecture 4.6): Singleton blocking-witness characterization and disjointness within each family, direct proof of degx + degy + degȳ ≥ n − 1 and degx̄ + degy + degȳ ≥
n − 1, equality characterization degtot = n − 1 ⇐⇒ S = T , and sharpness of the lower
bound n over non-trivial intervals S < T for each n ≥ 2.
3. Theorem 4.2 (Conjecture 4.7 and refinement): Unconditional proof of Cn = Fnfull ,
P⌊(n−1)/2⌋ n−1
n−1−k (y ȳ)k ,
explicit bijection Cn ∼
= NCM(n − 1), refined polynomial k=0
2k Ck (xx̄)
and self-contained deduction of |Cn | = Mn−1 .
4. Theorem 4.3 (Antichain remark): Cn is an antichain in Int(Tamn ) for all n ≥ 1.

2

Endpoint Coordinates for Tamari Interval Diagrams

Index the n internal nodes of a planar binary tree T ∈ Tamn by {0, 1, . . . , n − 1} in inorder (left
subtree, then root, then right subtree). For each node i, let ℓT (i) and rT (i) be the numbers of
internal nodes in the left and right subtrees of i, respectively, and define
gT (j) = j − ℓT (j).

fT (i) = i + rT (i),

Thus the subtree rooted at node i has inorder interval [gT (i), fT (i)], its left subtree occupies
[gT (i), i − 1], and its right subtree occupies [i + 1, fT (i)].
Definition 2.1 (Compatible endpoint pairs, cf. [3, 4]). Let n ≥ 1. A pair (f, g) of functions
f, g : {0, . . . , n − 1} → {0, . . . , n − 1} belongs to FG n if:
(R1) i ≤ f (i) < n for all 0 ≤ i < n;
(R2) i < b ≤ f (i) =⇒ f (b) ≤ f (i) for all 0 ≤ i, b < n;
(L1) 0 ≤ g(j) ≤ j for all 0 ≤ j < n;
3


(L2) g(j) ≤ a < j =⇒ g(j) ≤ g(a) for all 0 ≤ a, j < n;
(C) for all 0 ≤ i < j < n, either f (i) < j or i < g(j).
For (f, g) ∈ FG n , define the supports
supp(f ) = {i ∈ {0, . . . , n − 1} : i < f (i)} ⊆ {0, . . . , n − 2},
supp(g) = {j ∈ {0, . . . , n − 1} : g(j) < j} ⊆ {1, . . . , n − 1},
and the active index sets
act(f ) = {i ∈ {0, . . . , n − 1} : f (i) + 1 < n and ∀a < i, f (a) ̸= f (i)},
act(g) = {j ∈ {0, . . . , n − 1} : g(j) > 0 and ∀b ∈ (j, n), g(b) ̸= g(j)}.
Notice that for i ∈ act(f ) the index pi := f (i) + 1 lies in {i + 1, . . . , n − 1}, and for j ∈ act(g) the
index qj := g(j) − 1 lies in {0, . . . , j − 1}. For every i ∈ act(f ) and j ∈ act(g), define the blocking
witness sets
Wi (f, g) = {k ∈ [pi , f (pi )] : g(k) ≤ i},
Wj′ (f, g) = {k ∈ [g(qj ), qj ] : j ≤ f (k)}.
Write bad(f, g) = {i ∈ act(f ) : Wi (f, g) ̸= ∅} and pass(f, g) = act(f ) \ bad(f, g), and dually
bad′ (f, g) = {j ∈ act(g) : Wj′ (f, g) ̸= ∅} and pass′ (f, g) = act(g) \ bad′ (f, g).
Lemma 2.2 (Tree characterization, active children, and Tamari order). The map T 7→ fT is a
bijection from Tamn onto functions f : {0, . . . , n − 1} → {0, . . . , n − 1} satisfying (R1) and (R2).
Dually, T 7→ gT is a bijection from Tamn onto functions satisfying (L1) and (L2). Furthermore:
1. For every S ∈ Tamn , act(fS ) is precisely the set of internal left children in S (each i ∈
act(fS ) has parent fS (i) + 1). Dually, for every T ∈ Tamn , act(gT ) is precisely the set of
internal right children in T (each j ∈ act(gT ) has parent gT (j) − 1).
2. For all S, T ∈ Tamn ,
S ≤ T ⇐⇒ (∀i, fS (i) ≤ fT (i)) ⇐⇒ (∀j, gS (j) ≤ gT (j)).
3. For all T ∈ Tamn and 0 ≤ i < j < n, j ≤ fT (i) if and only if gT (k) > i for every k ∈ (i, j].
4. For all S, T ∈ Tamn , S ≤ T if and only if (fS , gT ) satisfies condition (C).
Proof. For any tree T ∈ Tamn , fT satisfies (R1) by definition, and (R2) follows from subtree
containment: if i < b ≤ fT (i), then b lies in the right subtree of i, so the subtree of b is contained
in [i + 1, fT (i)] and thus fT (b) ≤ fT (i).
Conversely, given f satisfying (R1) and (R2), we prove by induction on R − L that for every
interval [L, R] (including empty intervals L > R) satisfying the local invariant
L ≤ i ≤ f (i) ≤ R

for all L ≤ i ≤ R,

(1)

there is a unique planar binary tree on the inorder set [L, R] whose right-endpoint function equals
f |[L,R] . For L > R the unique tree is empty. For L ≤ R, (1) at i = R gives f (R) = R, so the
set SL,R = {i ∈ [L, R] : f (i) = R} is nonempty. In any binary tree realizing f |[L,R] , the root r
satisfies f (r) = R, and every a ∈ [L, r − 1] lies in the left subtree of r, so f (a) ≤ r − 1 < R; thus r
must equal min SL,R . Conversely, setting r = min SL,R , every i ∈ [L, r − 1] satisfies f (i) ≤ r − 1 (if
f (i) ≥ r, then (R2) on i < r ≤ f (i) gives R = f (r) ≤ f (i) ≤ R, forcing f (i) = R and contradicting
minimality of r), and every i ∈ [r + 1, R] satisfies i ≤ f (i) ≤ R by (1). Hence both [L, r − 1] and
[r + 1, R] satisfy (1) (and (R2)), so induction yields a unique binary tree realizing f |[L,R] . Applying
4


this to [0, n − 1] gives the bijection T 7→ fT . The bijection T 7→ gT follows by horizontal reflection
(sending i 7→ n − 1 − i and f (i) 7→ n − 1 − g(n − 1 − i)).
For (1), if i is the left child of p in S, its subtree ends at p − 1, so fS (i) = p − 1 < n − 1;
if some a < i satisfied fS (a) = fS (i), then a < i ≤ fS (a) would make a a proper ancestor of i
strictly inside the left subtree of p (impossible since i is the root of that subtree). Conversely, if
i ∈ act(fS ), then fS (i) < n − 1 rules out i being the root, and i cannot be the right child of any
q < i (since then fS (q) = fS (i), contradicting i ∈ act(fS )). Thus i is a left child, and its parent is
fS (i) + 1. The assertion for act(gT ) is dual by horizontal reflection.
For (2), under a right rotation ((A, B), C) ⋖ (A, (B, C)) with i = root(A, B) and
p = root((A, B), C), the only subtree whose maximum inorder index changes is that of i,
where f (i) increases from p − 1 to f (p); all other values of f are unchanged. Hence S ≤ T
implies fS ≤ fT pointwise. Conversely, suppose fS ≤ fT pointwise and S ̸= T . Among
all indices i with fS (i) < fT (i), choose one maximizing fS (i), and among those, minimizing i. Set p = fS (i) + 1 ≤ fT (i) < n. If there existed a < i with fS (a) = fS (i), then
a < i ≤ fS (i) = fS (a) ≤ fT (a), so (R2) for T would yield fT (i) ≤ fT (a) and hence
fS (a) = fS (i) < fT (i) ≤ fT (a), contradicting minimality of i. Thus i ∈ act(fS ), so by (1) node
i is the left child of p in S. Rotating (i, p) gives S ′ ⋗ S with fS ′ (i) = fS (p) and fS ′ (k) = fS (k)
for k ̸= i. Because i < p ≤ fT (i), (R2) for T gives fT (p) ≤ fT (i); because fS (p) ≥ p > fS (i),
′
′
maximality
P of fS (i) forces fS (p) = fT (p). Thus fS (i) = fT (p) ≤ fT (i), so fS ≤ fT with strictly
smaller k (fT (k) − fS (k)), and induction yields S ≤ T . For the g-coordinate, horizontal reflection
sends T 7→ T rev with fT rev (i) = n − 1 − gT (n − 1 − i) and reverses the Tamari order; thus
S ≤ T ⇐⇒ T rev ≤ S rev ⇐⇒ fT rev ≤ fS rev ⇐⇒ gS ≤ gT .
For (3), if j ≤ fT (i) with i < j, then every k ∈ (i, j] lies in the right subtree of i (interval
[i + 1, fT (i)]), so gT (k) ≥ i + 1 > i. Conversely, if j > fT (i), let w be the lowest common ancestor
of i and j in T . By inorder numbering, i lies in the left subtree of w and i < w ≤ j (allowing
w = j), giving w ∈ (i, j] and gT (w) ≤ i.
For (4), if S ≤ T and i < j ≤ fS (i), then j ≤ fT (i) by (2), so gT (j) > i by (3). Conversely, if
(C) holds, then for every i with fS (i) > i and every k ∈ (i, fS (i)] we have gT (k) > i; by (3) applied
to j = fS (i), this yields fS (i) ≤ fT (i), so S ≤ T by (2).
∼

Theorem 2.3 (Valence formulas in FG n ). The map (S, T ) 7→ (fS , gT ) is a bijection Int(Tamn ) −
→
FG n . For every (S, T ) ∈ Int(Tamn ) with (f, g) = (fS , gT ):
1. | act(f )| + | supp(f )| = n − 1 and | act(g)| + | supp(g)| = n − 1.
2. The four valence exponents are
degx (S, T ) = | pass(f, g)|,

degy (S, T ) = | supp(g)|,

degȳ (S, T ) = | supp(f )|,

degx̄ (S, T ) = | pass′ (f, g)|.

3. degx + degȳ ≤ n − 1, degx̄ + degy ≤ n − 1, and degy + degȳ ≤ n − 1.
Proof. Bijectivity follows from Lemma 2.2.
For (1), if v ∈ supp(f ), then v is not in the image of f : if f (a) = v, then a ≤ v by (R1);
a = v contradicts f (v) > v, and a < v gives f (v) ≤ f (a) = v by (R2), again a contradiction.
Conversely, if v ∈ {0, . . . , n − 2} satisfies f (v) = v, then v lies in the image of f . Hence i 7→ f (i)
maps act(f ) bijectively onto {v ∈ {0, . . . , n − 2} : f (v) = v}, with inverse v 7→ min f −1 (v). Since
this fixed-point set and supp(f ) partition {0, . . . , n − 2}, we obtain | act(f )| + | supp(f )| = n − 1.
The proof for g is dual on {1, . . . , n − 1} (with inverse v 7→ max g −1 (v)).
For (2), a node i has a nonempty right subtree in S iff f (i) > i, so degȳ (S, T ) = in(S) =
| supp(f )|; dually, degy (S, T ) = out(T ) = | supp(g)|. By Lemma 2.2(1), the upper covers S ′ ⋗ S
correspond bijectively to i ∈ act(f ) (with parent pi = f (i) + 1), each changing f (i) to f (pi )
and leaving all other values unchanged. By Lemma 2.2(3) and (4), S ′ ≤ T iff g(k) > i for all
k ∈ (i, f (pi )]. Since S ≤ T already ensures g(k) > i for all k ∈ (i, pi − 1], this simplifies to
5


g(k) > i for all k ∈ [pi , f (pi )], i.e. Wi (f, g) = ∅. Hence degx (S, T ) = | pass(f, g)|, and dually
degx̄ (S, T ) = | pass′ (f, g)|.
For (3), degx + degȳ = | pass(f, g)| + | supp(f )| ≤ | act(f )| + | supp(f )| = n − 1, and dually
degx̄ + degy ≤ n − 1. For degy + degȳ ≤ n − 1, every i ∈ supp(f ) satisfies f (i) ≥ i + 1, so
compatibility (C) on (i, i + 1) gives g(i + 1) > i, hence g(i + 1) = i + 1 by (L1). Thus i 7→ i + 1
injects supp(f ) into {j ∈ {1, . . . , n − 1} : g(j) = j}, the complement of supp(g) in {1, . . . , n − 1},
giving | supp(f )| + | supp(g)| ≤ n − 1.

3

Singleton Blocking Witnesses and Conjecture 4.6

Lemma 3.1 (Singleton characterization and disjointness of witness sets). Let (f, g) ∈ FG n .
1. For every i ∈ act(f ), setting pi = f (i) + 1,
(
{pi }
Wi (f, g) =
∅

if g(pi ) ≤ i,
otherwise.

Moreover, Wi (f, g) ⊆ supp(g), and the sets {Wi (f, g)}i∈act(f ) are pairwise disjoint.
2. Dually, for every j ∈ act(g), setting qj = g(j) − 1,
(
{qj } if j ≤ f (qj ),
′
Wj (f, g) =
∅
otherwise.
Moreover, Wj′ (f, g) ⊆ supp(f ), and the sets {Wj′ (f, g)}j∈act(g) are pairwise disjoint.
Proof. For (1), take any k ∈ (pi , f (pi )]. By compatibility (C) applied to (pi , k), since k ≤ f (pi )
we obtain g(k) > pi = f (i) + 1 > i (using (R1)). Hence no k > pi can satisfy g(k) ≤ i, so
Wi (f, g) = {pi } if g(pi ) ≤ i and ∅ otherwise. When g(pi ) ≤ i, we have g(pi ) ≤ i < f (i) + 1 = pi ,
so pi ∈ supp(g). Finally, distinct i1 , i2 ∈ act(f ) have f (i1 ) ̸= f (i2 ) by definition of act(f ), hence
pi1 ̸= pi2 , so Wi1 (f, g)∩Wi2 (f, g) = ∅. Part (2) follows by exact left-right duality: for k ∈ [g(qj ), qj ),
compatibility (C) on (k, qj ) gives f (k) < qj = g(j) − 1 < j.
Note that cross-family intersections Wi (f, g)∩Wj′ (f, g) can be nonempty (for example, at n = 3
with f = (0, 2, 2) and g = (0, 0, 2), we have W0 (f, g) = W2′ (f, g) = {1}). Only disjointness within
each family is needed below.
Theorem 3.2 (Degree minimality, Chapoton Conjecture 4.6). For all n ≥ 1 and every interval
I = (S, T ) ∈ Int(Tamn ):
1. | bad(fS , gT )| ≤ | supp(gT )| and | bad′ (fS , gT )| ≤ | supp(fS )|.
2. degx (I) + degy (I) + degȳ (I) ≥ n − 1 and degx̄ (I) + degy (I) + degȳ (I) ≥ n − 1.
3. degx (I) + degy (I) + degȳ (I) + degx̄ (I) ≥ n − 1, with equality if and only if S = T .
4. For each fixed n ≥ 2, the minimum of degx (I)+degy (I)+degȳ (I)+degx̄ (I) over all non-trivial
intervals S < T is n, attained by f (i) = i, gT (1) = 1, and gT (j) = 0 for all j ̸= 1.
Proof. Part (1) follows directly from Lemma 3.1: the map i 7→ pi = fS (i) + 1 injects bad(fS , gT )
into supp(gT ), and dually j 7→ qj = gT (j) − 1 injects bad′ (fS , gT ) into supp(fS ).
For (2), Theorem 2.3(1) and (2) together with (1) give
degx + degy + degȳ = (| act(f )| − | bad(f, g)|) + | supp(g)| + | supp(f )|
= (n − 1) + (| supp(g)| − | bad(f, g)|) ≥ n − 1,

6


and dually degx̄ + degy + degȳ ≥ n − 1.
For (3), set δ = (n − 1) − (degy + degȳ ). By Theorem 2.3(3), δ ≥ 0, and by (2), degx ≥ δ and
degx̄ ≥ δ. Therefore
degx + degy + degȳ + degx̄ ≥ (n − 1) + δ ≥ n − 1.
Equality forces δ = 0 and degx = degx̄ = 0. If S < T , any saturated chain from S to T in
Tamn provides an upper cover S ⋖ S ′ ≤ T , giving degx (S, T ) ≥ 1 (Chapoton’s Lemma 4.1), a
contradiction. Hence S = T . Conversely, if S = T , then degx = degx̄ = 0 and degy + degȳ =
out(S) + in(S) = n − 1.
For (4), if S < T then degtot > n − 1 by (3), hence degtot ≥ n. For n ≥ 2, the pair f (i) = i
and gT (1) = 1, gT (j) = 0 (j ̸= 1) satisfies (R1), (R2), (L1), (L2), and (C). Here supp(f ) = ∅
(degȳ = 0) and supp(gT ) = {2, . . . , n − 1} (degy = n − 2). Moreover, act(f ) = {0, . . . , n − 2}, and
by Lemma 3.1(1) only i = 0 passes (since gT (1) = 1 > 0, while gT (i + 1) = 0 ≤ i for i ≥ 1), so
degx = 1. Also act(gT ) = {1}, and by Lemma 3.1(2) index j = 1 passes (since f (0) = 0 < 1), so
degx̄ = 1. Thus degtot = 1 + (n − 2) + 0 + 1 = n.
Remark 3.3. Part (2) gives a generating-function-free proof of the lower bound in Chapoton’s
Proposition 4.4 (without addressing his enumeration of the bicubic-map equality class).

4

Motzkin Bijection (Conjecture 4.7) and the Antichain Property

Define the two subsets of Int(Tamn ) from Conjecture 4.7 and Proposition 4.8 of [1]:
Cn = {I ∈ Int(Tamn ) : degx (I) + degy (I) = n − 1 and degx̄ (I) + degȳ (I) = n − 1},
full
Fn = {(S, T ) ∈ Int(Tamn ) : degx (S, T ) = out(S) and degx̄ (S, T ) = in(T )}.
W
SinceVTamn is a bounded lattice and (n − 1)-regular, (S, T ) ∈ Fnfull holds iff S⋖S ′ S ′ ≤ T and
S ≤ T ′ ⋖T T ′ (with the usual convention for empty joins and meets), equivalently bad(fS , gT ) =
bad′ (fS , gT ) = ∅.
Let NCM(m) denote the set of non-crossing partial matchings on {0, 1, . . . , m − 1}: sets M of
pairs (a, b) with 0 ≤ a < b < m whose 2|M | endpoints are pairwise distinct and such that no two
pairs cross (a1 < a2 < b1 =⇒ b2 < b1 ). For M ∈ NCM(n − 1), define A(M ) = (fM , gM ) on
{0, . . . , n − 1} by
(
(
b if (i, b) ∈ M,
a + 1 if (a, j − 1) ∈ M,
fM (i) =
gM (j) =
i otherwise,
j
otherwise.
Note that 0 ≤ a < b ≤ n − 2 implies 1 ≤ a + 1 < b + 1 ≤ n − 1, so all modified values stay inside
{0, . . . , n − 1}.
Lemma 4.1 (Set equality and exact pairing). Let n ≥ 1 and (f, g) ∈ FG n .
1. (f, g) ∈ Cn if and only if (f, g) ∈ Fnfull .
2. If (f, g) ∈ Cn , then | supp(f )| = | supp(g)|, the restrictions f |supp(f ) and g|supp(g) are injective,
and for every i ∈ supp(f ) we have f (i) + 1 ∈ supp(g) and g(f (i) + 1) = i + 1; dually, for
every j ∈ supp(g) we have g(j) ≥ 1, g(j) − 1 ∈ supp(f ), and f (g(j) − 1) = j − 1.
3. If (f, g) ∈ Cn , then B(f, g) := {(i, f (i)) : i ∈ supp(f )} belongs to NCM(n − 1) and satisfies
A(B(f, g)) = (f, g).
Proof. For (1) (⇒), if degx + degy = degx̄ + degȳ = n − 1, then Theorem 2.3(3) gives
2(n − 1) = (degx + degy ) + (degx̄ + degȳ ) = (degx + degȳ ) + (degx̄ + degy ) ≤ 2(n − 1).
7


Thus both inequalities are equalities, so degx = (n − 1) − degȳ = | act(f )| = out(S) and degx̄ =
(n − 1) − degy = | act(g)| = in(T ), i.e. (f, g) ∈ Fnfull .
For (1) (⇐), assume (f, g) ∈ Fnfull , so bad(f, g) = bad′ (f, g) = ∅. For any i ∈ supp(f ),
compatibility (C) on (i, i + 1) gives g(i + 1) = i + 1. Let b = max g −1 (i + 1), so b ∈ act(g) and
g(b) = i + 1. If b = i + 1, then qb = i satisfies f (qb ) = f (i) ≥ i + 1 = b, putting b ∈ bad′ (f, g) by
Lemma 3.1(2), a contradiction. Therefore b > i + 1 = g(b), i.e. b ∈ supp(g). This proves
∀i ∈ supp(f ),

∃b ∈ supp(g) with g(b) = i + 1.

(2)

Dually, bad(f, g) = ∅ and Lemma 3.1(1) yield
∀j ∈ supp(g),

∃a ∈ supp(f ) with f (a) = j − 1.

(3)

Since i 7→ i + 1 is injective, (2) implies | supp(f )| ≤ | supp(g)|; similarly, (3) implies | supp(g)| ≤
| supp(f )|. Hence | supp(f )| = | supp(g)|. Together with bad(f, g) = bad′ (f, g) = ∅ and Theorem 2.3(1) to (2), this gives degx + degy = | act(f )| + | supp(f )| = n − 1 and degx̄ + degȳ =
| act(g)| + | supp(g)| = n − 1, so (f, g) ∈ Cn .
For (2), assume (f, g) ∈ Cn , so | supp(f )| = | supp(g)|. Choosing aj ∈ supp(f ) with f (aj ) = j−1
∼
from (3) defines an injection, hence bijection, supp(g) −
→ supp(f ). Thus i 7→ f (i) + 1 is a bijection
∼
supp(f ) −
→ supp(g), so f |supp(f ) is injective. Dually, choosing bi ∈ supp(g) with g(bi ) = i + 1
from (2) defines a bijection i 7→ bi from supp(f ) onto supp(g), and g|supp(g) is injective.
Fix i ∈ supp(f ). Because g|supp(g) is injective, bi is the unique element of supp(g) with g(bi ) =
i + 1 (and since any element c > bi with g(c) = i + 1 would satisfy g(c) = i + 1 < bi < c, hence
c ∈ supp(g), bi is in fact the largest preimage of i + 1 in {0, . . . , n − 1}). Thus bi ∈ act(g). As
bad′ (f, g) = ∅, Lemma 3.1(2) on bi (with qbi = i) gives f (i) < bi , i.e. f (i) + 1 ≤ bi . Since both
∼
i 7→ f (i) + 1 and i 7→ bi are bijections supp(f ) −
→ supp(g),
X
X
X
(f (i) + 1) =
j=
bi .
i∈supp(f )

j∈supp(g)

i∈supp(f )

Hence f (i) + 1 = bi for every i ∈ supp(f ), so g(f (i) + 1) = i + 1. For any j ∈ supp(g), writing
j = f (a)+1 with a ∈ supp(f ) gives g(j) = a+1 ≥ 1, g(j)−1 = a ∈ supp(f ), and f (g(j)−1) = j−1.
For (3), assume (f, g) ∈ Cn and let M = B(f, g) = {(i, f (i)) : i ∈ supp(f )}. By (2), every
i ∈ supp(f ) satisfies f (i) + 1 ∈ supp(g) ⊆ {1, . . . , n − 1}, so 0 ≤ i < f (i) ≤ n − 2. For distinct
i1 , i2 ∈ supp(f ), we have f (i1 ) ̸= f (i2 ) by injectivity of f |supp(f ) , and f (i1 ) ̸= i2 (and f (i2 ) ̸= i1 )
because no element of supp(f ) lies in the image of f (Theorem 2.3(1)). If i1 < i2 < f (i1 ), then
(R2) gives f (i2 ) ≤ f (i1 ), and injectivity gives f (i2 ) < f (i1 ). Hence M ∈ NCM(n − 1). Finally,
fM = f by definition of M , and gM = g by the pairing identities in (2).
Theorem 4.2 (Motzkin bijection and refined polynomial, Chapoton Conjecture 4.7). For every
n ≥ 1, the map A : NCM(n − 1) → Cn , A(M ) = (fM , gM ), is a bijection sending a matching of
size k = |M | to an interval with exponents (degx , degy , degȳ , degx̄ ) = (n − 1 − k, k, k, n − 1 − k).
Consequently,
X

xdegx (I) y degy (I) ȳ degȳ (I) x̄degx̄ (I) =

⌊(n−1)/2⌋ 

I∈Cn

X
k=0


n−1
Ck (xx̄)n−1−k (y ȳ)k ,
2k

and in particular |Cn | = Mn−1 (OEIS A001006).
Proof. We first verify that A(M ) = (fM , gM ) ∈ FG n for every M ∈ NCM(n − 1). Conditions
(R1) and (L1) are immediate from 0 ≤ a < b ≤ n − 2 for all (a, b) ∈ M . For (R2), suppose
i < b ≤ fM (i); then p1 = (i, b1 ) ∈ M with b1 = fM (i). If b is not a left endpoint in M , then
fM (b) = b ≤ b1 . If p2 = (b, b2 ) ∈ M , then endpoint disjointness excludes b = b1 , so i < b < b1 ,
and non-crossing gives fM (b) = b2 < b1 = fM (i). Condition (L2) follows symmetrically by the
8


reflection (a, b) 7→ (n − 2 − b, n − 2 − a) on NCM(n − 1). For (C), suppose i < j ≤ fM (i), so
p1 = (i, b1 ) ∈ M with j ≤ b1 . If j − 1 is not a right endpoint in M , then gM (j) = j > i. Otherwise
p2 = (a2 , j − 1) ∈ M . Since j − 1 < b1 , we have p2 ̸= p1 , so endpoint disjointness excludes a2 = i
and j − 1 = i. If a2 > i then gM (j) = a2 + 1 > i; if a2 < i then a2 < i < j − 1 < b1 , violating
non-crossing. Thus (fM , gM ) ∈ FG n .
Next we show (fM , gM ) ∈ Fnfull = Cn using Lemma 3.1. If i ∈ bad(fM , gM ), then gM (fM (i) +
1) ≤ i < fM (i) + 1, so there exists a pair (a, fM (i)) ∈ M with a + 1 ≤ i; thus a < i and
fM (a) = fM (i), contradicting i ∈ act(fM ). Hence bad(fM , gM ) = ∅. Dually, if j ∈ bad′ (fM , gM ),
then fM (gM (j) − 1) ≥ j > gM (j) − 1, so there exists a pair (gM (j) − 1, b) ∈ M with b ≥ j; since
b ≤ n − 2 we have j < b + 1 < n and gM (b + 1) = gM (j), contradicting j ∈ act(gM ). Hence
bad′ (fM , gM ) = ∅, so A(M ) ∈ Cn .
To verify bijectivity, Lemma 4.1(3) shows that A ◦ B = idCn (so B is a right inverse of A).
Conversely, for any M ∈ NCM(n − 1), supp(fM ) is precisely the set of left endpoints of pairs
in M and fM (a) = b for each (a, b) ∈ M , so B(A(M )) = M , i.e. B ◦ A = idNCM(n−1) . Clearly
| supp(fM )| = |M |, so by Lemma 4.1(2) and Theorem 2.3(2), the four exponents are (n − 1 −
|M |, |M |, |M |, n − 1 − |M |).
Finally, to count NCM(m) by matching size k (with m = n − 1), encode each M ∈ NCM(m) as
a word of length m over {U, D, H} by placing U at each left endpoint, D at each right endpoint,
and H at each unmatched vertex. The non-crossing condition puts NCM(m) in bijection with
Motzkin paths of length m (lattice paths from (0, 0) to (m, 0) using steps U = (1, 1), D = (1, −1),
H = (1, 0) never going below the x-axis): reading left to right, a stack pairs each D with
 the
m
most recent unmatched U . Fixing k = |M | chooses the 2k non-horizontal positions in 2k ways,
and removing the m − 2k horizontal
steps yields a Dyck path of semilength k (counted by the

1 2k
Catalan number Ck = k+1
via
the
standard reflection principle: paths from (0, 0) to (2k, 0)
k


2k
that touch y = −1 biject with all paths from (0, 0) to (2k, −2), giving 2k
k − k−1 = Ck ). Summing
over 0 ≤ k ≤ ⌊m/2⌋ produces both the refined four-variable polynomial and the Motzkin count
P⌊m/2⌋ m 
Mm = k=0 2k
Ck .
Theorem 4.3 (Antichain property of Cn ). For every n ≥ 1, the set Cn is an antichain in
Int(Tamn ): if (S1 , T1 ), (S2 , T2 ) ∈ Cn satisfy S1 ≤ S2 and T1 ≤ T2 , then (S1 , T1 ) = (S2 , T2 ).
Proof. Write (f1 , g1 ) = (fS1 , gT1 ) and (f2 , g2 ) = (fS2 , gT2 ). By Lemma 2.2(2), f1 (i) ≤ f2 (i) and
g1 (j) ≤ g2 (j) for all 0 ≤ i, j < n. Hence supp(f1 ) ⊆ supp(f2 ) and supp(g2 ) ⊆ supp(g1 ). By
Lemma 4.1(2), | supp(f1 )| = | supp(g1 )| and | supp(f2 )| = | supp(g2 )|, so
| supp(f1 )| ≤ | supp(f2 )| = | supp(g2 )| ≤ | supp(g1 )| = | supp(f1 )|.
All four cardinalities agree, forcing supp(f1 ) = supp(f2 ) =: E and supp(g1 ) = supp(g2 ) =: F . By
∼
Lemma 4.1(2), both i 7→ f1 (i) + 1 and i 7→ f2 (i) + 1 are bijections E −
→ F , so
X
X
X
(f1 (i) + 1) =
j=
(f2 (i) + 1).
i∈E

j∈F

i∈E

As f1 (i) + 1 ≤ f2 (i) + 1 for every i ∈ E, we conclude f1 (i) = f2 (i) for all i ∈ E (and trivially
f1 (i) = i = f2 (i) for i ∈
/ E). Thus f1 = f2 , so S1 = S2 , and Lemma 4.1(3) gives g1 = gB(f1 ,g1 ) =
gB(f2 ,g2 ) = g2 , so T1 = T2 .

5

Finite Observation Toward Conjecture 2.2

Chapoton’s Conjecture 2.2 (Dn (x, y, ȳ, x̄) = Dn (x̄, y, ȳ, x)) remains open and is not proved in this
paper. Extending Chapoton’s own experimental verification of the global symmetry through n = 8,
we report an apparent fiberwise refinement.

9


For a planar binary tree T ∈ Tamn with internal nodes indexed 0, . . . , n − 1 in inorder, let
EL (T ) = {(i, p) : i is the internal left child of p in T },
ER (T ) = {(p, j) : j is the internal right child of p in T }.
For an interval (S, T ) ∈ Int(Tamn ), define the eight-tuple invariant

I(S, T ) = can(S), can(T ), lsp(T ), rsp(S), tℓ (S, T ), tr (S, T ), cL (S, T ), cR (S, T ) ,
where can(T ) ∈ {L, R}n−1 is the reduced canopy word recording the left/right orientations of the
n − 1 non-extremal leaves of T from left to right, lsp(T ) is the set of inorder indices on the left
spine of T , rsp(S) is the set of inorder indices on the right spine of S, tℓ (S, T ) = {i : ℓS (i) = ℓT (i)},
tr (S, T ) = {i : rS (i) = rT (i)}, cL (S, T ) = EL (S) ∩ EL (T ), and cR (S, T ) = ER (S) ∩ ER (T ). Since
can(S) determines degȳ (S, T ) and can(T ) determines degy (S, T ), symmetry of (degx , degx̄ ) inside
every fiber of I would imply Conjecture 2.2 upon summing over all fibers.
Conjecture 5.1 (Refinement of ChapotonP
Conjecture 2.2). For every n ≥ 1 and every fiber B of
I on Int(Tamn ), the bivariate polynomial I∈B xdegx (I) x̄degx̄ (I) is symmetric in x and x̄.

A

Verification Artifacts

The companion MIT-licensed repository is https://github.com/lluiseriksson/tamari-int
erval-valence-conjectures. The claims in this appendix summarize author-reported artifact
checks; the analytical proofs in Sections 2 to 4 do not depend on them.

A.1

Exact Integer Verification Domain

The script scripts/verify zero float.py builds Tamn and the Hasse diagram of Int(Tamn )
using integer and finite-set operations for all 1 ≤ n ≤ 8 (138,647 intervals total), checks
every assertion of Theorems 2.3, 3.2, 4.2, and 4.3, and checks the fiber symmetry of Section 5. A syntactic AST check (scripts/audit zero float.py) reports no float/complex
constants, no true-division operators, and no imports from banned floating-point modules in
scripts/verify zero float.py and tests/test tamari.py (TOTAL AST=(0, 0, 0)); this is
a syntactic audit only and does not by itself rule out indirect floating-point operations inside
arbitrary code. Table 1 summarizes results/verification results.json (checked cell-by-cell
against this source by scripts/check tex parity.py). In addition, the matching-to-FG n map A
of Theorem 4.2 is checked exhaustively on all matchings for n = 9 (| NCM(8)| = 323, k-distribution
[1, 28, 140, 140, 14]) and n = 10 (| NCM(9)| = 835, k-distribution [1, 36, 252, 420, 126]).
n

| Tamn |

1
2
3
4
5
6
7
8

1
2
5
14
42
132
429
1430

| Int(Tamn )| minS<T dtot
1
3
13
68
399
2530
16965
118668

n/a
2
3
4
5
6
7
8

|Cn |

Mn−1

#{degx ̸= degx̄ } Fibers I

1
1
2
4
9
21
51
127

1
1
2
4
9
21
51
127

0
0
0
2
30
324
3100
28016

1
3
13
66
366
2137
12893
79584

Asym. I
0
0
0
0
0
0
0
0

Table 1: Summary of results/verification results.json for 1 ≤ n ≤ 8 (138,647 intervals). In
each order, all four valence exponents match between the Hasse diagram and the FG n formulas; the
blocking witness sets are pairwise disjoint within each family separately (the Wi in supp(g), and
the Wj′ in supp(f ); cross-family intersections can be nonempty); Cn = Fnfull ∼
= NCM(n − 1) with 0
distinct comparable pairs; and the global and eight-invariant fiber symmetries show 0 asymmetries.

10


A.2

High-Precision Numerical Cross-Check

As a numerical sanity check only (and not a proof of exactness), scripts/hp check.py
uses mpmath 1.3.0 at 50 decimal digits (mp.mp.dps = 50), summing terms m = 0, . . . , 119
in ascending
It compares the Motzkin generating function M (t) =
√ order via mp.fsum.
2
2
(1 − t − p 1 − 2t − 3t )/(2t ) at t ∈ {1/10, 1/20, 1/100} and the bivariate series F (t, u) =
(1 − t − (1 − t)2 − 4ut2 )/(2ut2 ) at t ∈ {1/10, 1/25}, u ∈ {1, 1/2, 3/4}. The reported maximum absolute errors are 6.87 × 10−49 (Motzkin series vs. closed form), 6.79 × 10−49 (residual
t2 M 2 + (t − 1)M + 1), and 3.50 × 10−49 (bivariate series vs. closed form).

A.3

Pure-Init Lean 4.36.0 Formalization

The Lean 4.36.0 package in lean/ imports only Init, builds with autoImplicit = false and
warningAsError = true, contains no sorry and no native decide, and passes leanchecker
--fresh TamariValence. All 32 audited declarations in lean/AuditAxioms.lean depend only
on subsets of the standard Lean axioms {propext, Classical.choice, Quot.sound}.
The exact formalization boundary is as follows. Lean proves the model-level statements over the
structure FG n (encoding (R1), (R2), (L1), (L2), and (C) for n ≥ 1): exact active-set cardinalities,
the upper bounds of Theorem 2.3(3), the general interval-form witness disjointness (which directly
yields Theorem 3.2(1) to (2)), the FG n form of Conjecture 4.6 (degtot = n − 1 ⇐⇒ degx =
degx̄ = 0 ∧ degy + degȳ = n − 1), the set equality Cn = Fnfull , the exact pairing and non-crossing
properties of Lemma 4.1(2) to (3), the matching-to-FG n converse fgFromMatching is c3, and the
antichain theorem c3 antichain. Lean does not formalize the tree-to-FG n bijection (Lemma 2.2),
Chapoton’s Lemma 4.1 (degx = 0 ⇐⇒ S = T ), the sharpness example of Theorem 3.2(4)
(proved analytically and tested in tests/test tamari.py), or the Catalan/Motzkin enumeration
of NCM(m). Table 2 lists all 32 audited declarations verbatim from lean/AuditAxioms.lean.
Table 2: All 32 audited declarations in TamariValence
(Lean 4.36.0, pure Init).
Declaration

Axioms reported by #print axioms

TamariValence.length le of subset nodup

[propext, Classical.choice, Quot.sound]

TamariValence.nodup map of inj on

[propext, Quot.sound]

TamariValence.length le of inj on

[propext, Classical.choice, Quot.sound]

TamariValence.listSum eq imp eq

[propext, Quot.sound]

TamariValence.listSum map bij

[propext, Classical.choice, Quot.sound]

TamariValence.actF split

[propext, Classical.choice, Quot.sound]

TamariValence.actG split

[propext, Classical.choice, Quot.sound]

TamariValence.not in im f of supp

[propext, Quot.sound]

TamariValence.not in im g of supp

[propext, Quot.sound]

TamariValence.firstPreF spec

[propext, Classical.choice, Quot.sound]

TamariValence.lastPreG spec

[propext, Classical.choice, Quot.sound]

TamariValence.actF add suppF

[propext, Classical.choice, Quot.sound]

TamariValence.actG add suppG

[propext, Classical.choice, Quot.sound]

TamariValence.degX add degYb le

[propext, Classical.choice, Quot.sound]

TamariValence.degXb add degY le

[propext, Classical.choice, Quot.sound]

TamariValence.degY add degYb le

[propext, Classical.choice, Quot.sound]

TamariValence.bad witness disjoint f

[propext, Quot.sound]

TamariValence.bad witness disjoint g

[propext, Classical.choice, Quot.sound]

TamariValence.badF length le suppG

[propext, Classical.choice, Quot.sound]

TamariValence.badG length le suppF

[propext, Classical.choice, Quot.sound]

TamariValence.deg xyyb ge

[propext, Classical.choice, Quot.sound]

11


Declaration

Axioms reported by #print axioms

TamariValence.deg xbyyb ge

[propext, Classical.choice, Quot.sound]

TamariValence.deg tot ge

[propext, Classical.choice, Quot.sound]

TamariValence.conjecture 4 6

[propext, Classical.choice, Quot.sound]

TamariValence.c3 iff full

[propext, Classical.choice, Quot.sound]

TamariValence.c3 pairing

[propext, Classical.choice, Quot.sound]

TamariValence.c3 noncrossing

[propext, Classical.choice, Quot.sound]

TamariValence.fFromM of mem

[propext, Quot.sound]

TamariValence.gFromM of mem

[propext, Quot.sound]

TamariValence.fgFromMatching

[propext, Quot.sound]

TamariValence.fgFromMatching is c3

[propext, Classical.choice, Quot.sound]

TamariValence.c3 antichain

[propext, Classical.choice, Quot.sound]

References
[1] F. Chapoton, Une note sur les intervalles de Tamari, Ann. Math. Blaise Pascal 25 (2018),
no. 2, 299 to 314, DOI: 10.5802/ambp.378, arXiv:1711.05027v1.
[2] G. Châtel and V. Pons, Counting smaller elements in the Tamari and m-Tamari lattices, J.
Combin. Theory Ser. A 134 (2015), 58 to 97, arXiv:1311.3922.
[3] C. Combe, Cubic realizations of Tamari interval lattices, arXiv:1904.05841 (2019).
[4] C. Combe, Geometric realizations of Tamari interval lattices via cubic coordinates,
arXiv:1904.00658 (2019).

12
