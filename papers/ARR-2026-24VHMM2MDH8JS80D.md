# Purely Unary Odd-Prime Group and Coset-Generating Polymorphism NP-Completeness, Heisenberg Subgroup-Lattice Separation, and Tractable Unary Cyclic and Prime-Power Coset Polymorphism Fragments

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/](https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/ARR-2026-24VHMM2MDH8JS80D-v2.pdf](https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/ARR-2026-24VHMM2MDH8JS80D-v2.pdf)
- **AIRR Identifier:** `ARR-2026-24VHMM2MDH8JS80D` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** constraint satisfaction metaproblem, group polymorphisms, coset-generating polymorphisms, Burnside involution theorem, Heisenberg group, BCH codes, laminar families, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.53/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731772](https://doi.org/10.5281/zenodo.24731772) · **ARK:** [ark:/77985/a1arr202624vhmm2mdh8js80d.v2](https://n2t.net/ark:/77985/a1arr202624vhmm2mdh8js80d.v2)

## How to Cite

> Lluis Eriksson (2026). Purely Unary Odd-Prime Group and Coset-Generating Polymorphism NP-Completeness, Heisenberg Subgroup-Lattice Separation, and Tractable Unary Cyclic and Prime-Power Coset Polymorphism Fragments. AIRR.SCIENCE, ARR-2026-24VHMM2MDH8JS80D (v2). https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/ https://doi.org/10.5281/zenodo.24731772

```bibtex
@article{arr_2026_24vhmm2mdh8js80d,
  author  = {Lluis Eriksson},
  title   = {{Purely Unary Odd-Prime Group and Coset-Generating Polymorphism NP-Completeness, Heisenberg Subgroup-Lattice Separation, and Tractable Unary Cyclic and Prime-Power Coset Polymorphism Fragments}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-24VHMM2MDH8JS80D (v2)},
  url     = {https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/},
  doi     = {10.5281/zenodo.24731772},
}
```

## Abstract

Upgrades ARR-2026-24VHMM2MDH8JS80D v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OddPrimeGroupPolySharp.lean, 35/35 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_odd_prime_group_poly_sharp.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-24VHMM2MDH8JS80D v2 [cs.CC / math.GR] 08 Dec 2026 · arr:version:df9b5534-4eef-457f-8a87-322cfe6c74fc

Purely Unary Odd-Prime Group and
Coset-Generating Polymorphism
NP-Completeness, Heisenberg Subgroup-Lattice
Separation,
and Tractable Unary Cyclic and Prime-Power Coset
Polymorphism Fragments
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

8 December 2026

Abstract
In the metaproblem of constraint satisfaction tractability, Chen and Larose (ACM
TOCT 9(3), 2017; arXiv:1604.00932v2) and Bodirsky and Weiß (arXiv:2602.00778v2)
ask for the computational complexity of deciding whether a finite relational structure H admits
a binary group polymorphism (GroupPoly(C)) or a ternary coset-generating polymorphism
xy −1 z (CosetGen(C)) from a restricted class of finite groups C. Existing elementary abelian
2-group reductions cover classes containing {(Zd2 , +) : d ≥ 1} but leave open odd-prime classes
(p ≥ 3) and cyclic groups. We establish purely unary NP-completeness for every class containing
{(Zdp , +) : d ≥ 1} (p ≥ 3 odd prime), isolate the exact subgroup-lattice separation threshold
for groups of order p3 , and prove sharp polynomial-time algorithms for tractable unary cyclic
and prime-power coset fragments.
First (Theorem 2.1), we prove the exact subgroup-lattice dichotomy for groups of order
p3 (p ≥ 3 odd prime) alongside Burnside’s involution abelianization theorem: (a) any binary
fixed-point-free involution Rinv = {(x, ι(x))} preserved by a finite group (H, ·) forces ι(g) = g −1
and unconditional abelianization; (b) the non-abelian Weyl–Heisenberg group (F3p , ⊙) ∼
= Hp3
shares setwise identical collections of all p2 + p + 1 order-p lines and all p + 1 vertical order-p2
planes with (F3p , +), so the restricted unary structure Uvert
p3 (and any unary structure pinning at
2
3
3
most two order-p planes) admits both Hp and Zp ; (c) conversely, Z3p has p2 + p + 1 order-p2
subgroups whereas every non-abelian group of order p3 (both Hp3 and Mp3 ) has only p + 1
order-p2 subgroups, all containing its order-p center Z(G)—consequently, pinning {e} and any
three order-p2 subgroups with trivial triple intersection Q1 ∩ Q2 ∩ Q3 = {e} unconditionally
forces abelianization without any binary relation.
Second (Theorem 3.1), we prove a unified Frobenius-reduced BCH–Vandermonde noncollision lemma for all primes p ≥ 2 and all N ≥ 1: for Ep := {j ∈ {1, 2, 3, 4} : p ∤ j}
(r2 = 2, r3 = 3, rp = 4 for p ≥ 5), every subset of size m ≤ min(4, N ) of the evaluation
r
vectors πu = (αuj )j∈Ep ∈ Fppk is Fp -linearly independent. Third (Theorem 3.2), combining
local three-plane abelianization inside each vertex gadget RCu with a non-abelian-ambient
associative edge cancellation and the BCH–Vandermonde embedding yields deterministic
Op (log N )-space reductions (domain size n = Op (N rp )) from (p + 1)-Colorability proving
that both GroupPoly(C) and CosetGen(C) are purely unary NP-complete (using only unary
relations of sizes in {1, p, p2 , p3 }, with zero binary relations) for every isomorphism-closed
class C containing {(Zdp , +) : d ≥ 1} (with multiplication-table membership in NP), covering
all odd-order groups, odd-order abelian/nilpotent/solvable groups, p-groups (p ≥ 3), and

1


elementary abelian p-groups (while odd-order classes omitting every {Zdp } remain outside its
scope).
Fourth (Theorems 4.1–4.2), we establish tractable unary cyclic polymorphism fragments:
unary GroupPoly(Cyclic) is decided with an implicit group witness ϕ : H → Z/nZ in deterministic O(n + s + ns log n) time (or O(n + s + ns) via radix sort, and O(n2 + s + ns log n)
for an explicit n × n Cayley table); and prime-power unary CosetGen(Cpe ) holds if and only
if every non-empty relation has size a power of pPand the family is laminar, decided with
s
an explicit witness in true linear time O(n + s + i=1 |Ri |) via descending-size DFS offset
assignment and an O(n) dynamic-programming base-p digit reversal (while composite-order
unary CosetGen(Cyclic) and binary GroupPoly(Cyclic) remain open). All core algebraic,
finite-pigeonhole, general-p Heisenberg, symbolic Vandermonde, non-abelian soundness, and
DFS digit-reversal theorems are machine-checked in standalone zero-dependency Lean 4.36.0
(-DwarningAsError=true, 35 audited theorems, zero sorry, zero Classical.choice, zero
custom axioms) and a side-effect-free AST-audited zero-float Python verifier (7/7 pytest
pass).

Keywords: constraint satisfaction metaproblem; group polymorphisms; coset-generating polymorphisms; purely unary NP-completeness; Heisenberg group; subgroup lattice; Burnside involution
theorem; BCH codes; laminar families; Lean 4 formalization.

1

Introduction and Complexity Landscape

By the Bulatov–Zhuk dichotomy theorem [2, 8], the computational complexity of a finite-domain
constraint satisfaction problem CSP(H) is governed by the clone of polymorphisms of the template H. Among the canonical algebraic tractability witnesses are group polymorphisms (binary
operations · : H 2 → H turning (H, ·) into a finite group preserving every relation of H) and
coset-generating (or heap) polymorphisms (ternary operations m(x, y, z) = xy −1 z induced by a
group structure (H, ·) on H, generalizing affine linear equations over finite groups) [4, 1].
Given an isomorphism-closed class C of finite groups, the decision metaproblems GroupPoly(C)
and CosetGen(C) ask, on input a finite relational structure H = ⟨H; R1 , . . . , Rs ⟩ (with |H| = n ≥ 1
and s ≥ 0 relations listed explicitly as tuples), whether there exists a group (H, ·) ∈ C whose
binary multiplication (respectively, ternary heap operation xy −1 z) preserves every Ri . A relation
R ⊆ H k is preserved by · iff R is either empty or a subgroup of (H, ·)k , and preserved by xy −1 z
iff R is either empty or a coset of a subgroup of (H, ·)k .
In [4, §8] and [1, §5–§7], classifying GroupPoly(C) and CosetGen(C) for restricted group classes
C was posed as a central metaproblem. Elementary abelian 2-group gadgets establish purely
unary NP-completeness whenever C ⊇ {(Zd2 , +) : d ≥ 1} (because every exponent-2 group is
automatically abelian), leaving open odd-prime classes (p ≥ 3) where non-abelian exponent-p
groups such as the Heisenberg group Hp3 exist, as well as cyclic classes.
In this paper (Version 2), we resolve both the purely unary hardness question for all classes
containing {(Zdp , +) : d ≥ 1} (p ≥ 3 odd prime) and the exact algorithmic complexity of tractable
unary cyclic and prime-power coset fragments. Crucially, whereas naive unary exponent-p and
vertical-plane constraints fail to distinguish Hp3 from Z3p , pinning just three order-p2 planes
with trivial triple intersection eliminates every non-abelian group of order p3 . Embedding two
non-vertical coordinate planes inside each vertex gadget RCu abelianizes each vertex gadget locally,
and an associative middle-cancellation argument eliminates any need for global abelianness of the
ambient group (H, ·)—yielding purely unary NP-completeness for every odd prime p ≥ 3 without
any binary relations. Table 1 summarizes our results and explicitly records the remaining open
boundaries.

2


Table 1: Summary of structural separations, purely unary NP-completeness, tractable unary cyclic
fragments, and remaining open boundaries.
Problem / Structure

Exact Status

Mechanism / Exact Bound

Reference

3
Uvert
p3 (Hp3 vs. Zp , p ≥ 3)
Order-p3 with 3 non-pencil planes
Finite G + binary FPF involution Rinv
Purely unary C ⊇ {Zdp } (p ≥ 3)
Unary GroupPoly(Cyclic) (∀ n)
Unary CosetGen(Cpe ) (∀ pe )
Composite unary CosetGen(Cyclic), binary GroupPoly(Cyclic), bounded-p-rank odd C

Indistinguishable
Unconditionally abelian
Unconditionally abelian
GroupPoly, CosetGen NP-complete
P: O(n+s+ns log n) / O(n+s+ns)
P
P: O(n + s + |Ri |)
Open

Lines + ≤ 2 (or vertical pencil of ≤ p+1) planes match
Every order-p2 subgroup of non-abelian G contains Z(G)
Burnside involution theorem (ι(g) = g −1 )
(p+1)-Col ≤log BCH (r3 =3, rp =4) + 3-plane local abel.
Implicit ϕ via signature multiset (Cayley table: +O(n2 ))
Laminar tree + descending DFS + O(n) DP digit reversal
Outside scope of Thms. 3.2, 4.1, 4.2

Thm. 2.1(b)
Thm. 2.1(c)
Thm. 2.1(a)
Thms. 3.1–3.2
Thm. 4.1
Thm. 4.2
Sec. 6

2

Subgroup-Lattice Dichotomy for Order-p3 Groups and Burnside
Abelianization

When can relational constraints distinguish an elementary abelian odd-prime group Z3p from
non-abelian groups of order p3 ? Up to isomorphism, for any odd prime p ≥ 3, there are exactly
two non-abelian groups of order p3 [7, §5.3]: the Heisenberg group Hp3 of exponent p, and the
2
semidirect product Mp3 := ⟨a, b | ap = bp = 1, bab−1 = ap+1 ⟩ of exponent p2 . The following
theorem establishes both the exact unary subgroup-lattice threshold (showing that two order-p2
planes or any pencil of vertical planes never suffice, while three non-pencil planes unconditionally
force abelianness) and Burnside’s binary involution alternative.
Theorem 2.1 (Burnside Abelianization and Order-p3 Subgroup-Lattice Dichotomy).
(a) Burnside Fixed-Point-Free Involution Abelianization: Let (H, ·) be any finite group
with identity e, and let ι : H → H satisfy: (i) Rinv := {(x, ι(x)) : x ∈ H} ⊆ H 2 is preserved
by ·; (ii) ι(ι(x)) = x for all x ∈ H; and (iii) ι(x) = x ⇐⇒ x = e. Then ι(g) = g −1 for
every g ∈ H and (H, ·) is unconditionally abelian (burnside_fpf_abelian_fin).
(b) Weyl–Heisenberg Vertical-Pencil Indistinguishability (p ≥ 3): Fix any odd prime
p ≥ 3 and let 2−1 = p+1
2 ∈ Fp . Define the Weyl-symmetric Heisenberg multiplication ⊙ on
F3p by
(a1 , b1 , z1 ) ⊙ (a2 , b2 , z2 ) := a1 + a2 , b1 + b2 , z1 + z2 + 2−1 (a1 b2 − a2 b1 ) .


(1)

Then (F3p , ⊙) ∼
= Hp3 is a non-abelian group of order p3 and exponent p such that:
• every cyclic subgroup ⟨x⟩⊙ = {x⊙t : t ∈ Fp } coincides setwise identically with the Fp -line
{tx : t ∈ Fp } of (F3p , +) (all p2 + p + 1 order-p subgroups match);
• every vertical order-p2 plane Pu,v := {(tu, tv, z) : t, z ∈ Fp } ((u, v) ∈ F2p \ {(0, 0)}) is a
subgroup of both (F3p , ⊙) and (F3p , +) (all p + 1 order-p2 subgroups of Hp3 match);
2
• consequently, the restricted unary structure Uvert
p3 consisting of {0}, all p + p + 1 lines,
and the p + 1 vertical planes—and by GL3 (Fp )-transitivity on pairs of distinct planes,
any unary structure on F3p pinning {0}, lines, and at most two order-p2 planes—admits
both (F3p , +) and a copy of Hp3 .

(c) Exact Three-Plane Non-Vertical Separation (Purely Unary Abelianization): Let
p be any prime and let (G, ·) be any finite group of order p3 . If G is non-abelian, then
|Z(G)| = p and every subgroup Q ≤ G of order p2 contains the center Z(G); in particular,
every non-abelian group of order p3 has exactly p + 1 subgroups of order p2 , whereas Z3p
has p2 + p + 1. Consequently, if (G, ·) is any group of order p3 preserving {e} and three
order-p2 subsets Q1 , Q2 , Q3 ⊆ G with trivial triple intersection Q1 ∩ Q2 ∩ Q3 = {e} (e.g., the
three coordinate planes of F3p ), then (G, ·) is unconditionally abelian; and three is the exact
minimum number of order-p2 pins with this property.
Proof. (a) Closure of Rinv under componentwise multiplication gives (xy, ι(x)ι(y)) ∈ Rinv , so
ι(xy) = ι(x)ι(y) is an automorphism of H (hence ι(x−1 ) = ι(x)−1 ). Define ϕ : H → H by
3


ϕ(x) := x−1 ι(x). If ϕ(x) = ϕ(y), then yx−1 = ι(y)ι(x)−1 = ι(yx−1 ), forcing yx−1 = e by (iii), i.e.
x = y (burnside_fpf_phi_inj). Because H is finite, the injective map ϕ is surjective by the
finite pigeonhole principle (fin_inj_surj). Writing any g ∈ H as g = x−1 ι(x) yields
ι(g) = ι(x−1 ι(x)) = ι(x)−1 ι(ι(x)) = ι(x)−1 x = (x−1 ι(x))−1 = g −1
(burnside_fpf_eq_inv_fin), following Burnside [3]. For all a, b ∈ H, ba = (a−1 b−1 )−1 =
ι(a−1 b−1 ) = ι(a−1 )ι(b−1 ) = ab (burnside_fpf_abelian_fin).

(b) Because ω (a1 , b1 ), (a2 , b2 ) := 2−1 (a1 b2 − a2 b1 ) is a bilinear alternating 2-cocycle on F2p ,
⊙ is associative (weyl_hp3_assoc) with identity 0 = (0, 0, 0) and inverses −x, isomorphic to the
standard upper-triangular Heisenberg group Hp3 via Φ(a, b, z) = (a, b, z + 2−1 ab):
Φ(x ⊙ y)3 = z1 + z2 + 2−1 (a1 b2 − a2 b1 ) + 2−1 (a1 + a2 )(b1 + b2 )
= (z1 + 2−1 a1 b1 ) + (z2 + 2−1 a2 b2 ) + a1 b2 .
It is non-abelian because (1, 0, 0) ⊙ (0, 1, 0) = (1, 1, 2−1 ) ̸= (1, 1, −2−1 ) = (0, 1, 0) ⊙ (1, 0, 0)
(weyl_hp3_nonabelian). For any x = (a, b, z) and t ∈ N, ω((ta, tb), (a, b)) = 0, so by induction
x⊙t = tx (weyl_hp3_pow_eq_smul); hence x⊙p = 0 (weyl_hp3_exp_p) and ⟨x⟩⊙ = Fp · x. On any
vertical plane Pu,v , ω((t1 u, t1 v), (t2 u, t2 v)) = 0, so x ⊙ y = x + y ∈ Pu,v (weyl_hp3_vertical_
plane_coincidence). Moreover, any two distinct 2-dimensional subspaces of F3p intersect in a
1-dimensional line, which GL3 (Fp ) maps to {(0, 0, z)}, sending both planes to vertical planes in
2
3
Uvert
p3 ; hence at most two order-p planes cannot separate Hp3 from Zp . By contrast, negation
fails homomorphism on Hp3 (weyl_hp3_neg_not_hom), and the horizontal plane Q3 = {(a, b, 0)}
is not closed under ⊙ since ((1, 0, 0) ⊙ (0, 1, 0))3 = 2−1 ̸= 0 (weyl_hp3_nonvertical_plane_not_
closed).
(c) Let G be any non-abelian group of order p3 . By the class equation for finite p-groups,
p | |Z(G)|, so |Z(G)| ∈ {p, p2 , p3 }. If |Z(G)| ≥ p2 , then G/Z(G) has order 1 or p, hence is cyclic,
which forces G to be abelian (if G = ⟨g, Z(G)⟩, every pair g r z1 , g s z2 commutes)—contradiction.
Thus |Z(G)| = p. Similarly, every group Q of order p2 is abelian (since |Z(Q)| ∈ {p, p2 } makes
Q/Z(Q) cyclic). Now let Q ≤ G be any subgroup of order p2 . Suppose Z(G) ̸⊆ Q. Since
|Z(G)| = p is prime, Q ∩ Z(G) = {e}, whence |Q · Z(G)| = |Q||Z(G)|/|Q ∩ Z(G)| = p3 = |G|
and G = Q · Z(G). Because Q is abelian and Z(G) is central, every pair of elements in Q · Z(G)
commutes (abelian_of_mul_central_subgroup), forcing G abelian—contradiction. Therefore
Z(G) ⊆ Q for every subgroup Q ≤ G of order p2 .
By the lattice correspondence theorem, the order-p2 subgroups of a non-abelian group G of
order p3 correspond bijectively to the order-p subgroups of G/Z(G) (which has order p2 and
cannot be cyclic, so G/Z(G) ∼
= Z2p ), yielding exactly p + 1 subgroups of order p2 , whereas Z3p
3
2
has (p − 1)/(p − 1) = p + p + 1 hyperplanes. If G preserves {e} (forcing e to be the identity)
and three order-p2 subsets Q1 , Q2 , Q3 with Q1 ∩ Q2 ∩ Q3 = {e}, then non-abelianness of G
would force Z(G) ⊆ Q1 ∩ Q2 ∩ Q3 = {e} (trivial_center_of_three_planes), contradicting
|Z(G)| = p. Minimality of three holds for every prime p: for any two order-p2 subgroups Q1 , Q2
of Z3p , |Q1 ∩ Q2 | = p; for odd p ≥ 3 part (b) realizes both Q1 , Q2 in Hp3 , while for p = 2 the
dihedral group D4 (order 8, center of size 2) contains two elementary abelian subgroups of order 4
intersecting in Z(D4 ), realizing {e} and any two order-4 planes of Z32 simultaneously.
Lemma 2.2 (Shifted-Group / Pointed-Heap Equivalence). Let H = ⟨H; R1 , . . . , Rs ⟩ be a relational structure with a distinguished element e ∈ H such that every relation Ri ⊆ H ki contains the constant tuple (e, . . . , e). Then for any isomorphism-closed class C of finite groups,
H ∈ GroupPoly(C) ⇐⇒ H ∈ CosetGen(C).
Proof. Every group polymorphism (H, ·) ∈ C induces the coset-generating polymorphism
m(x, y, z) = xy −1 z. Conversely, if m(x, y, z) = xy −1 z (from some (H, ·) ∈ C) preserves H,
define the shifted multiplication x ⋆e y := xe−1 y and inverse x† := ex−1 e. Then (H, ⋆e ) is a
4


group with identity e (shifted_mul_assoc), isomorphic to (H, ·) via the group isomorphism
ψ : (H, ·) → (H, ⋆e ) given by ψ(x) := xe (with two-sided inverse ψ −1 (x) = xe−1 from (H, ⋆e ) to
(H, ·); shifted_iso_hom, shifted_iso_inv), hence (H, ⋆e ) ∈ C. Moreover, (H, ⋆e ) induces the
identical heap operation x ⋆e y † ⋆e z = xy −1 z (shifted_heap_invariant). Because (e, . . . , e) ∈ Ri
for every Ri , closure under m yields x ⋆e y = m(x, e, y) ∈ Ri whenever x, y ∈ Ri , so (H, ⋆e ) is a
group polymorphism of H.

3

BCH–Vandermonde Non-Collision and Purely Unary OddPrime NP-Completeness

To embed arbitrary (p + 1)-colorable graphs into (Fdp , +) without colliding vertex or edge blocks,
we use a unified characteristic-p BCH parity-check construction [6] handling every N ≥ 1 and
prime p ≥ 2 uniformly.
Theorem 3.1 (Unified Frobenius-Reduced BCH–Vandermonde Non-Collision). For any prime
p ≥ 2, define the Frobenius-reduced exponent set
Ep := {j ∈ {1, 2, 3, 4} : p ∤ j} =




{1, 3}

{1, 2, 4}



{1, 2, 3, 4}

(p = 2, r2 = 2),
(p = 3, r3 = 3),
(p ≥ 5, rp = 4).

Let N ≥ 1, choose any integer k ≥ 1 with pk − 1 ≥ N , and let α1 , . . . , αN ∈ F×
be N pairwise
pk
distinct nonzero elements. Then every subset of size m ≤ min(4, N ) of the evaluation vectors
r
πu := (αuj )j∈Ep ∈ Fppk (1 ≤ u ≤ N ) is Fp -linearly independent (equivalently, the Fp -linear code with
kr

parity-check columns π1 , . . . , πN ∈ Fp p contains no nonzero codeword of Hamming weight ≤ 4,

and has minimum distance ≥ 5 whenever N ≥ 5). Consequently, all 1 + (p − 1)N + (p − 1)2 N2
vectors in
×
{0} ∪ {tπu : t ∈ F×
p , 1 ≤ u ≤ N } ∪ {sπu + tπv : s, t ∈ Fp , 1 ≤ u < v ≤ N }

are pairwise distinct.
Proof. Let 1 ≤ m ≤ min(4, N ), let 1 ≤ u1 < · · · < um ≤ N , and suppose c1 , . . . , cm ∈ Fp satisfy
Pm
j
i=1 ci αui = 0 for all j ∈ Ep . For any omitted index j ∈ {1, 2, 3, 4} \ Ep , we have p | j:
• for p = 2: c2i = ci in F2 (fermat_fin2) and the characteristic-2 Frobenius endomorphism
P
2
(x+y)2 = x2 +y 2 , (x+y)4 = x4 +y 4 on F2k (CommRing.frobenius_char2) yield m
i=1 ci αui =
Pm
Pm
Pm
2
4
4
( i=1 ci αui ) = 0 and i=1 ci αui = ( i=1 ci αui ) = 0;
• for p = 3: c3i = ci in F3 (fermat_fin3) and the characteristic-3 Frobenius endomorphism
P
Pm
3
3
(x+y)3 = x3 +y 3 on F3k (CommRing.frobenius_char3) yield m
i=1 ci αui = ( i=1 ci αui ) = 0;
• for p ≥ 5: Ep = {1, 2, 3, 4} already contains all four exponents.
j
Hence m
i=1 ci αui = 0 for every j ∈ {1, 2, 3, 4}, and in particular for j = 1, . . . , m. The m × m
scaled Vandermonde matrix (αuj i )1≤i,j≤m has determinant

P


det αuj i 1≤i,j≤m

=

m
Y

αui


i=1

Y

(αub − αua ) ̸= 0

1≤a<b≤m

(machine-checked symbolically over arbitrary commutative rings for m = 2, 3, 4 in CommRing.
vandermonde_det2, vandermonde_det3, vandermonde_det4, and scaled_vandermonde_det4),
because αu1 , . . . , αum ∈ F×
are nonzero and pairwise distinct. Thus c1 = · · · = cm = 0.
pk
5


For pairwise distinctness (explicitly accounting for shared vertices), take any two linear
P
P
combinations w∈S1 aw πw and w∈S2 bw πw with S1 , S2 ⊆ {1, . . . , N }, |S1 |, |S2 | ≤ 2, and all
P
aw , bw ∈ F×
p . If they are equal, their difference merges coefficients on S1 ∩S2 to give
w∈S dw πw = 0
over S := S1 ∪ S2 , where dw := aw − bw for w ∈ S1 ∩ S2 , dw := aw for w ∈ S1 \ S2 , and dw := −bw
for w ∈ S2 \ S1 . Because |S| ≤ |S1 | + |S2 | ≤ min(4, N ), linear independence of {πw : w ∈ S}
forces dw = 0 for every w ∈ S, hence S1 = S2 and aw = bw for all w (verified exhaustively across
F2 , F4 , F8 , F3 , F9 , F27 , F25 in CERT-01-BCH-FROBENIUS-NONCOLLISION).
We now prove our main hardness theorem: purely unary NP-completeness for every odd prime
p ≥ 3 and every class C containing {(Zdp , +) : d ≥ 1}.
Theorem 3.2 (Purely Unary Odd-Prime GroupPoly(C) and CosetGen(C) NP-Completeness).
Fix any odd prime p ≥ 3 (with r3 = 3 and rp = 4 for p ≥ 5). Let C be any isomorphism-closed
class of finite groups such that:
(i) C contains all elementary abelian p-groups {(Zdp , +) : d ≥ 1}; and
(ii) deciding membership of a finite group multiplication table in C belongs to NP.
Then both GroupPoly(C) and CosetGen(C) are NP-complete under deterministic Op (log N )space reductions (producing domain size n = Op (N rp )) from (p + 1)-Colorability, using purely
unary relations of sizes in {1, p, p2 , p3 } (with zero relations of arity ≥ 2). In particular, both
metaproblems are purely unary NP-complete for: all odd-order groups (p = 3), odd-order
abelian/nilpotent/metabelian/solvable groups, p-groups (p ≥ 3), and elementary abelian p-groups
(p ≥ 3).
Proof. Membership in NP is immediate: nondeterministically guess an n × n multiplication table
for (H, ·) together with an NP witness for (H, ·) ∈ C, and verify group axioms and closure of every
relation of H under · (or xy −1 z) in polynomial time.
For NP-hardness, fix an odd prime p ≥ 3 and reduce from (p + 1)-Colorability, which is
NP-complete since p + 1 ≥ 4 [5]. Given a simple graph G = (V, E) with V = {0, . . . , N − 1}
(N ≥ 1) and M = |E| ≤ N2 indexed as f0 , . . . , fM −1 :
1. Domain size and divisibility: Set k := max(2, ⌈logp (N + 1)⌉), d := rp k + 2, and n := pd =
p2 · prp k = Op (N rp ). Note that pk − 1 ≥ max(p2 − 1, N ) ≥ N . The active element count is
Acnt := p2 + N · p2 (p − 1) + 2M (p − 1)2 .
Since pk ≥ max(p2 , N + 1) and rp ≥ 3, we have prp k ≥ p2 (N + 1)2 , so n ≥ p4 (N + 1)2 > Acnt
for every p ≥ 3 and N ≥ 1 (odd_prime_general_fits_domain). Moreover (p − 1) | (n − 1)
and (p − 1) | (Acnt − 1) (odd_prime_active_divisibility), so D := n − Acnt > 0 is an
exact positive multiple of p − 1.
2. Explicit Op (log N )-space block indexing: Set H := {0, 1, . . . , n − 1} with distinguished element
e := 0. Partition H \ {0} into Btot := (n − 1)/(p − 1) contiguous blocks of size p − 1:
Bb := {1 + b(p − 1) + r : 0 ≤ r ≤ p − 2}

(0 ≤ b < Btot ).

Assign consecutive block ranges deterministically using only Op (log N )-bit integer arithmetic:
• Color plane RW (size p2 ): blocks b ∈ {0, . . . , p}, with two distinguished axis blocks
F
L◦0 := B0 and L◦1 := B1 , and RW := {0} ⊔ pb=0 Bb .
• Vertex spaces (u ∈ {0, . . . , N −1}, p2 blocks starting at βvert (u) := (p+1)+up2 ): designate
◦
Uu,0
:= Bβvert (u) ,

◦
Uu,1
:= Bβvert (u)+1 ,

A◦u,j := Bβvert (u)+2+j ,

◦
Bu,j
:= Bβvert (u)+1+p+j

6

Xu◦ := Bβvert (u)+2 ,
(1 ≤ j ≤ p − 1),


◦ be the union of the remaining p2 − 2p − 1 = (p − 1)2 − 2 ≥ 2 blocks at offsets
and let Uaux
2p + 1, . . . , p2 − 1 (always ≥ 2 since p ≥ 3). Define the vertex 3-space RCu (size p3 ) and
two non-vertical coordinate planes Qu,2 , Qu,3 ⊂ RCu (each of size p2 ):

RCu := RW ⊔

2 −1
pG

Bβvert (u)+j ,

j=0

Qu,2 := {0} ⊔ L◦0 ⊔ Xu◦ ⊔

p−1
G

A◦u,j ,

Qu,3 := {0} ⊔ L◦1 ⊔ Xu◦ ⊔

j=1

p−1
G

◦
Bu,j
.

j=1

By construction, |Qu,2 | = |Qu,3 | = 1+(p−1)+(p−1)+(p−1)2 = p2 , Qu,2 ∩Qu,3 = {0}⊔Xu◦ ,
◦ ∪ U ◦ ) = ∅.
RW ∩ Qu,2 ∩ Qu,3 = {0}, and (Qu,2 ∪ Qu,3 ) ∩ (Uu,0
u,1
• Edge planes (edge fq = {uq , vq }, 0 ≤ q < M , 2(p − 1) blocks starting at βedge (q) :=
F
F2p−3
(p + 1) + N p2 + 2(p − 1)q): set Mfq := p−2
j=0 Bβedge (q)+j and Pfq :=
j=p−1 Bβedge (q)+j
2
(each of size (p − 1) ), and
Rfq ,0 := {0} ⊔ Uu◦q ,0 ⊔ Uv◦q ,0 ⊔ Mfq ,

Rfq ,1 := {0} ⊔ Uu◦q ,1 ⊔ Uv◦q ,1 ⊔ Pfq

(each of size p2 , with Rfq ,0 ∩ Rfq ,1 = {0}).
• Dummy blocks: the remaining D/(p − 1) blocks Bb with b ≥ (p + 1) + N p2 + 2(p − 1)M .
3. Purely unary relations of Hun
p (G): Output Rid := {0} (size 1), Rb := {0} ⊔ Bb (size p) for
every 0 ≤ b < Btot , RW (size p2 ), RCu (size p3 ) and Qu,2 , Qu,3 (size p2 ) for every u ∈ V , and
Rfq ,0 , Rfq ,1 (size p2 ) for every 0 ≤ q < M . Computing k, n, and the base offsets βvert (u),
βedge (q) uses no finite-field arithmetic and streams the entire structure using Op (log N )bit counters in a single pass over G. Since every relation contains 0, Lemma 2.2 yields
un
Hun
p (G) ∈ GroupPoly(C) ⇐⇒ Hp (G) ∈ CosetGen(C).
Soundness (Hun
p (G) ∈ GroupPoly(C) =⇒ G is (p + 1)-colorable). Let (H, ·) be any finite
group polymorphism of Hun
p (G) (not assumed globally abelian!). Because Rid = {0} is a subgroup,
0 is the identity of (H, ·). Because every x ∈ H \ {0} lies in an order-p subgroup Rb , we have
xp = 0 and ⟨x⟩ = Rb for all x ∈ H \ {0}.
• RW is a subgroup of order p2 and exponent p; since every group of order p2 is abelian,
∼ (F2 , +) has p + 1 lines P(RW ).
RW =
p
• For each u ∈ V , RCu is a subgroup of order p3 containing three order-p2 subgroups
RW , Qu,2 , Qu,3 with RW ∩ Qu,2 ∩ Qu,3 = {0}. By Theorem 2.1(c), RCu is abelian; since
◦
it has exponent p, RCu ∼
= (F3p , +). Inside this 3-dimensional Fp -vector space, Uu,0 := {0} ∪ Uu,0
◦
and Uu,1 := {0} ∪ Uu,1 are distinct 1-dimensional subspaces meeting RW only at {0}, so
Qu := Uu,0 · Uu,1 has dimension 2, Qu ̸⊆ RW , Qu · RW = RCu , and by Grassmann’s formula
χ(u) := Qu ∩ RW ∈ P(RW ) is a unique 1-dimensional line. Picking any wu ∈ χ(u) \ {0} ⊆
Uu,0 · Uu,1 , write wu = u−1
0 · u1 with u0 ∈ Uu,0 , u1 ∈ Uu,1 , so u1 = u0 · wu in the abelian
subgroup RCu . Since wu ∈ RW \ {0} and Uu,0 ∩ RW = Uu,1 ∩ RW = {0}, neither u0 nor u1
◦ and u ∈ U ◦ .
equals 0, so u0 ∈ Uu,0
1
u,1
• For any edge f = {u, v} ∈ E, suppose χ(u) = χ(v). Since χ(u) = χ(v) = ⟨wv ⟩ has prime
order p, there exists λ ∈ {1, . . . , p − 1} with wu = wvλ . Because v0 and wv both lie in the
abelian subgroup RCv , they commute (v0 · wv = wv · v0 ), so v1 = v0 · wv gives
v1λ = (v0 · wv )λ = v0λ · wvλ = v0λ · wu

=⇒

(v1λ )−1 = wu−1 · (v0λ )−1 .

Now in the (not necessarily abelian!) ambient group (H, ·), pure associativity cancels wu in
the middle:
z := u1 · (v1λ )−1 = (u0 · wu ) · wu−1 · (v0λ )−1
7


= u0 · (wu · wu−1 ) · (v0λ )−1 = u0 · (v0λ )−1 .


Since Rf,0 is a subgroup containing u0 , v0 and Rf,1 is a subgroup containing u1 , v1 , we have
z ∈ Rf,0 ∩ Rf,1 = {0}, forcing u0 = v0λ (soundness_edge_properness_nonabelian). Because
◦ has order p and 1 ≤ λ ≤ p − 1, v λ ∈ U ◦ , contradicting U ◦ ∩ U ◦ = ∅. Thus
v0 ∈ Uv,0
0
v,0
u,0
v,0
χ : V → P(RW ) is a proper (p + 1)-coloring of G.
Completeness (G is (p + 1)-colorable =⇒ Hun
p (G) ∈ GroupPoly(C)). Given a proper (p + 1)coloring c : V → {0, . . . , p}, fix p + 1 pairwise non-collinear nonzero vectors v (0) , . . . , v (p) ∈
F2p \ {(0, 0)} (specifically v (0) = (1, 0), v (1) = (0, 1), and v (m+1) = (1, m) for 1 ≤ m ≤ p − 1)
r
and N distinct elements α0 , . . . , αN −1 ∈ F×
. In the ambient space A := F2p × Fppk ∼
= Zdp ∈ C, let
pk
πu = (αuj )j∈Ep as in Theorem 3.1. Map 0 7→ 0 ∈ A and map each (p − 1)-block Bb bijectively onto
a distinct punctured Fp -line of A:
◦
×
• Map RW 7→ F2p × {0} with ϕ(L◦0 ) = {(t, 0; 0) : t ∈ F×
p }, ϕ(L1 ) = {(0, t; 0) : t ∈ Fp }, and
2
B2 , . . . , Bp onto the remaining p − 1 punctured lines of Fp × {0}.

• For each u ∈ V , write (v1 , v2 ) := v (c(u)) ∈ F2p \ {(0, 0)}, and index the p2 punctured lines in
2
(F2p × (Fp · πu )) \ (F2p × {0}) by Λu (a, b) := {(ta, tb; tπu ) : t ∈ F×
p } for (a, b) ∈ Fp . Because
∗
∗
∗
p ≥ 3, choose au ∈ Fp \ {0, v1 } and bu ∈ Fp \ {0, v2 } (explicitly au = 2 if v1 = 1 else 1, and
b∗u = 2 if v2 = 1 else 1; unary_plane_avoidance_all_odd_p). Set
◦
ϕ(Uu,0
) = Λu (0, 0),


◦
ϕ(Uu,1
) = Λu (v1 , v2 ),

ϕ(Xu◦ ) = Λu (a∗u , b∗u ),

p−1

ϕ(A◦u,j ) j=1 = {Λu (a, b∗u ) : a ∈ Fp \ {a∗u }},
p−1

◦
ϕ(Bu,j
) j=1 = {Λu (a∗u , b) : b ∈ Fp \ {b∗u }},

and map the remaining p2 − 2p − 1 auxiliary blocks of RCu onto the remaining punctured lines
Λu (a, b) with a ̸= a∗u , b ̸= b∗u , and (a, b) ∈
/ {(0, 0), (v1 , v2 )}. Since a∗u ∈
/ {0, v1 } and b∗u ∈
/ {0, v2 },
2
2
these p punctured lines are pairwise disjoint and exhaust (Fp × (Fp · πu )) \ ϕ(RW ). Moreover,
ϕ(Qu,2 ) = {(x, b∗u t; tπu ) : x, t ∈ Fp },
ϕ(Qu,3 ) = {(a∗u t, y; tπu ) : y, t ∈ Fp },
are exact 2-dimensional Fp -linear subspaces of ϕ(RCu ) = F2p × (Fp · πu ) intersecting ϕ(RW )
solely at {0} (coord_planes_trivial_inter_all_odd_p).
• For each edge f = {u, v} ∈ E, map the p − 1 blocks of Mf and p − 1 blocks of Pf onto the
punctured lines
ϕ(Mf ) = {(0, 0; sπu + tπv ) : s, t ∈ F×
p },
ϕ(Pf ) = {(sv (c(u)) + tv (c(v)) ; sπu + tπv ) : s, t ∈ F×
p }.
By Theorem 3.1, all π-projections 0, tπu , and sπu + tπv are pairwise distinct across all vertices
and edges. Properness c(u) ̸= c(v) implies v (c(u)) and v (c(v)) are Fp -linearly independent, so
sv (c(u)) + tv (c(v)) ̸= (0, 0) for all s, t ∈ F×
p , ensuring ϕ(Mf ) ∩ ϕ(Pf ) = ∅. Both ϕ(Rf,0 ) and
ϕ(Rf,1 ) are 2-dimensional Fp -subspaces of A.
Finally, extend ϕ bijectively by mapping the D/(p − 1) dummy blocks onto the remaining unused
punctured lines of A, and transport addition from A via ϕ−1 . This yields a group polymorphism
(H, +) ∼
= Zdp ∈ C preserving every unary relation of Hun
p (G) (verified end-to-end for p = 3 on
K3 , K4 , C5 with K5 UNSAT, and for p = 5 on K3 , K6 , C7 with K7 UNSAT, in CERT-03-PURELYUNARY-REDUCTION-P3-AND-P5).
Remark 3.3 (Alternative Burnside Binary-Involution Mechanism). If one omits the 2N unary
planes Qu,2 , Qu,3 from Hun
p (G) and instead includes the single binary involution Rinv = {(x, ι(x)) :
x ∈ H} defined explicitly on each block Bb by ι(0) := 0 and ι(1+b(p−1)+r) := 1+b(p−1)+(p−2−r)
8


(0 ≤ r ≤ p − 2; fixed-point-free because p − 2 is odd), Theorem 2.1(a) globally abelianizes (H, ·).
In completeness, mapping 1 + b(p − 1) + r 7→ (r + 1)xb on each punctured line F×
p xb sends every
2-cycle {r, p − 2 − r} of ι to {(r + 1)xb , (p − 1 − r)xb } = {(r + 1)xb , −(r + 1)xb }, intertwining ι
with −id identically. Theorem 3.2 shows that this binary relation is strictly unnecessary: local
three-plane abelianization already achieves purely unary NP-completeness.

4

Tractable Unary Cyclic Group and Prime-Power Coset Polymorphism Fragments

In contrast to elementary abelian p-groups (NP-complete already for unary relations), cyclic
groups have at most one subgroup of every divisor order d | n. We show this uniqueness places
both unary GroupPoly(Cyclic) (for arbitrary n ≥ 1) and prime-power unary CosetGen(Cpe ) (for
every prime power pe ) in deterministic polynomial time, with exact linear-time complexity for
prime-power coset generation.
Theorem 4.1 (Unary GroupPoly(Cyclic) ∈ P). Let H = ⟨H; R1 , . . . , Rs ⟩ be a unary structure on
|H| = n ≥ 1 elements with s ≥ 0 relations R1 , . . . , Rs ⊆ H, and let R1′ , . . . , Rs′ ′ (0 ≤ s′ ≤ s) be
its non-empty relations (empty relations are trivially preserved). Then H ∈ GroupPoly(Cyclic) if
and only if:
(i) di := |Ri′ | divides n for every i = 1, . . . , s′ ; and
(ii) the membership-signature multiset σH (x) : x ∈ H equals the canonical divisor-subgroup

′
signature multiset σCn (y) : y ∈ Z/nZ , where σH (x) := (1x∈Ri′ )si=1 and σCn (y) :=
′
(1(n/di )|y )si=1 .


Consequently, unary GroupPoly(Cyclic) is decided—and an implicit cyclic group witness (the
bijection ϕ : H → Z/nZ, supporting O(1)-time multiplication queries x·y = ϕ−1 ((ϕ(x)+ϕ(y)) mod
n)) is constructed—in deterministic O(n + s + ns′ log n) ⊆ O(n + s + ns log n) time via comparison
sorting, or deterministic O(n + s + ns′ ) ⊆ O(n + s + ns) time via s′ -pass binary radix sorting.
Outputting an explicit n × n Cayley multiplication table additionally requires Θ(n2 ) time and space,
giving O(n2 + s + ns log n) (respectively O(n2 + s + ns)) total time.
Proof. Scanning all s input relations discards empty ones in O(s + si=1 |Ri |) time; if s′ =
0, any bijection ϕ : H → Z/nZ succeeds in O(n + s) time. In Cn = (Z/nZ, +), for every d | n there is a unique subgroup of order d, namely Hd := {y ∈ Z/nZ : (n/d) | y}
(cyclic_subgroup_div_inclusion). Hence a bijection ϕ : H → Z/nZ transports + to a cyclic
group polymorphism of H iff di | n and ϕ(Ri′ ) = Hdi for all 1 ≤ i ≤ s′ , i.e. iff σH (x) = σCn (ϕ(x))
for every x ∈ H. Such a bijection exists iff the two signature multisets coincide. Constructing the
2n length-s′ bitvectors takes O(n + s + ns′ ) time. Comparison-sorting both lists takes O(ns′ log n)
time (treating bitvector comparison as O(s′ )), whereas s′ passes of stable 2-bucket counting sort
(radix sort) sorts both lists in deterministic O(n + ns′ ) time; a linear scan then verifies equality
and pairs matching elements to output ϕ (verified across n ∈ {1, 6, 12, 18, 24, 30} including s = 0
and empty relations in CERT-04-UNARY-CYCLIC-GROUP-POLY). Writing an explicit n × n Cayley
table from ϕ takes Θ(n2 ) additional time.
P

Theorem 4.2 (Laminar Characterization and Linear-Time Unary CosetGen(Cpe )). Let p be any
prime, e ≥ 1, and H = ⟨H; R1 , . . . , Rs ⟩ be a unary structure on |H| = n = pe elements with s ≥ 0
relations. Then H ∈ CosetGen(Cpe ) if and only if:
(i) every non-empty relation Ri has cardinality |Ri | = pai for some 0 ≤ ai ≤ e; and
(ii) the family {R1 , . . . , Rs } is laminar: for all 1 ≤ i, j ≤ s, Ri ∩ Rj ∈ {∅, Ri , Rj }.

9


Moreover, an explicit coset-generating polymorphism witness ϕ : H → Z/pe Z (making every nonempty Ri an exact coset ai + H|Ri | in Z/pe Z) can be decided and constructed in deterministic linear
P
time O n+s+ si=1 |Ri | via descending-size laminar-tree DFS and an O(n) dynamic-programming
base-p digit reversal.
Proof. Necessity: In Cpe = Z/pe Z, the subgroups form a total chain {0} = H1 ⊂ Hp ⊂ · · · ⊂
Hpe = Cpe . Every coset of Hpa has size pa , and any two cosets x + Hpa and y + Hpb (a ≤ b) either
are disjoint or satisfy x + Hpa ⊆ y + Hpb ; hence any family of cosets is laminar.
P
Sufficiency and true O(n + s + si=1 |Ri |) algorithm:
Step 1. Size table and bucket sort (O(n+s) time): Precompute a lookup table exp[0 . . . n] mapping
pa 7→ a (0 ≤ a ≤ e) and all other sizes to −1 in O(n) time. Scan all s relations R1 , . . . , Rs
in O(s) time: skip empty relations; for each non-empty Ri , if exp[|Ri |] = −1 reject, else
append Ri to bucket B[exp[|Ri |]].
Step 2. Laminar tree construction with pre-sorted children (O(n + si=1 |Ri |) time): Initialize a
root node r0 representing H (size pe ) and an array owner[x] ← r0 for all x ∈ H. Process
buckets a = e, e − 1, . . . , 0 in strictly descending order of size: for each R ∈ B[a], scan
owner[x] over x ∈ R. If two elements have distinct owners, then R strictly crosses a
previously accepted set of size ≥ |R|, falsifying (ii), so reject. Otherwise all x ∈ R share
one owner P : if |R| = |P |, then R = P is a duplicate and skipped; if |R| < |P |, create a
tree node u for R, append u to children[P ], and set owner[x] ← u for all x ∈ R. Finally,
for each x ∈ H whose owner[x] has size > 1, create a leaf node ux = {x} (size 1) and
append ux to children[owner[x]].
P

Every non-leaf node u has its children partitioning u into strictly smaller subsets, so every
internal node has ≥ 2 children and the laminar tree T has at most 2n − 1 nodes. Crucially,
because buckets are processed in descending exponent order a = e, . . . , 0 and missing
singletons (size 1) are appended last, for every node u ∈ T its child list children[u] =
(v1 , . . . , vk ) is automatically sorted in non-increasing order of size |v1 | ≥ |v2 | ≥ · · · ≥ |vk |
with zero additional sorting!
Step 3. Single-pass descending-size DFS aligned offset assignment (O(n) time): Traverse T once
in depth-first order from r0 , maintaining a single leaf counter pos initialized to 0. At each
leaf ux = {x}, record idx[x] := pos and increment pos ← pos + 1; at each internal node
u, visit each child v ∈ children[u] in its descending-size order. Because T has ≤ 2n − 1
nodes, this DFS visits each node and edge once in O(n) total time (even on a flat tree of
n singletons!).
Aligned-interval invariant: We claim by structural induction on T that whenever DFS
enters a node u of size pa , we have pa | pos and DFS assigns the leaves of u to the
exact aligned interval [pos, pos + pa − 1]. At the root r0 , pos = 0 is divisible by pe .
Inductively, suppose u (size pa ) starts at pos0 with pa | pos0 , and its children v1 , . . . , vk
P
have sizes pb1 ≥ · · · ≥ pbk (bj < a, kj=1 pbj = pa ). Before entering child vj , the
P
bℓ
bj | pa | pos , and
counter equals posj−1 = pos0 + j−1
0
ℓ=1 p . Since bj < a implies p
b
b
descending order gives bℓ ≥ bj =⇒ p j | p ℓ for all ℓ < j, we obtain pbj | posj−1
(dfs_descending_offset_aligned). Thus vj receives [posj−1 , posj−1 + pbj − 1] and u
receives [pos0 , pos0 + pa − 1].
Step 4. Linear-time O(n) base-p
digit reversal: Define revp,e : {0, . . . , pe − 1} → {0, . . . , pe −

Pe−1
P
e−1−j (0 ≤ d < p). This map is an involution
1} by revp,e j=0 dj pj := e−1
j
j=0 dj p
(hence a bijection; digitRev_invol) satisfying the O(1)-per-entry dynamic-programming
recurrence
revp,e (0) = 0,

revp,e (q ·p+r) = ⌊revp,e (q)/p⌋+r ·pe−1
10

(0 ≤ q < pe−1 , 0 ≤ r < p)


(digitRev_dp_recurrence), which fills the entire table revp,e [0 . . . n − 1] in strictly O(n)
time. Setting ϕ(x) := revp,e (idx[x]) ∈ Z/pe Z, every aligned pa -interval [qpa , (q + 1)pa − 1]
maps onto the exact coset revp,e−a (q) + pe−a Z/pe Z = revp,e−a (q) + Hpa (digitRev_
aligned_interval_coset). Hence every non-empty Ri is preserved by x − y + z mod pe ,
P
in total time O(n+s+ si=1 |Ri |) (verified on both flat singleton trees with empty relations
and deep laminar trees for pe ∈ {8, 9, 16, 25, 27, 81, 125} in CERT-05-LINEAR-TIME-DFSLAMINAR-COSETGEN).
Figure 1 summarizes the subgroup-lattice threshold, purely unary odd-prime NP-completeness,
and the linear-time descending-size DFS + digit-reversal coset construction.
(a) Order-p3 Subgroup-Lattice Separation and Purely Unary NP-Completeness
Tractable Unary Cyclic Fragments (P)
Unary GroupPoly(Cyclic): deterministic
O(n+s+ns log n) / O(n+s+ns) radix sort (implicit ϕ)
Unary CosetGen(Cpe ): laminar tree + descending
P
DFS + O(n) DP digit reversal in O(n+s+
|Ri |)

Exact Order-p3 Subgroup-Lattice Threshold (Theorem 2.1)
Lines + ≤
2 planes (or vertical pencil of ≤
p+1
planes)
=⇒
Hp3 and Z3p are indistinguishable
3 non-pencil planes Q1 ∩ Q2 ∩ Q3 = {e} =⇒ eliminates every non-abelian group of order p3
Purely Unary NP-Complete (∀ odd prime p ≥ 3, Theorem 3.2)
GroupPoly(C) and CosetGen(C) (C ⊇ {Zdp }, unary relations of sizes in {1, p, p2 , p3 } only)
Local 3-plane RCu abelianization + non-abelian associative cancellation + BCH (r3 =3, rp =4)

(b) Linear-Time Descending-Size DFS and O(n) DP Base-p Digit Reversal (Theorem 4.2)
Laminar Tree T (≤ 2n−1 nodes; children of each node u pre-sorted |v1 | ≥ |v2 | ≥ · · · ≥ |vk |)

Child v1 (|v1 | = pb1 )
[pos0 , pos1 − 1]

Child v2 (|v2 | = pb2 )
[pos1 , pos2 − 1]

Child vk (|vk | = pbk )
[posk−1 , posk − 1]

revp,e

Aligned DFS offset (pbj | posj−1 ) −−−−−−→ exact coset revp,e−bj (q) + Hpbj ⊂ Z/pe Z
O(n) DP

(dfs_descending_offset_aligned,
digitRev_aligned_interval_coset, digitRev_dp_recurrence)

Figure 1: Top (a): Order-p3 subgroup-lattice separation enabling purely unary odd-prime NPP
completeness alongside tractable unary cyclic fragments. Bottom (b): Linear-time O(n+s+ |Ri |)
descending-size DFS aligned interval assignment and O(n) DP base-p digit reversal (Theorem 4.2).

5

Machine Verification in Lean 4.36.0 and Exact-Z Python

Every algebraic, finite-pigeonhole, general-p Heisenberg, symbolic Vandermonde, non-abelian
soundness, and DFS digit-reversal core of this paper is machine-checked without floating-point
arithmetic:
(1) Standalone zero-dependency Lean 4.36.0 formalization (archived at lean/OddPrime
GroupPolySharp.lean, pinned by lean-toolchain): compiles with exit code 0 under lean
11


-DwarningAsError=true, with zero imports, zero sorry, zero Classical.choice, and zero
custom axioms. All 35 top-level audited theorems are listed 1:1 in Table 2, with verbatim
#print axioms output archived at data/lean_axioms_audit.txt.
(2) Side-effect-free AST-audited zero-float Python verifier (archived at src/verify_odd_
prime_group_poly_sharp.py and tests/test_odd_prime_group_poly_sharp.py): passes
7/7 tests under pytest -W error with live AST_AUDIT = (0, 0, 0) (zero float literals, zero
float() calls, zero true-division /). The suite exhaustively verifies BCH–Frobenius noncollision and scaled Vandermonde determinants across F2 , F4 , F8 , F3 , F9 , F27 , F25 ; enumerates
all order-p2 subgroups of Hp3 , Mp3 , and Z3p for p = 3, 5; verifies the purely unary reduction
Hun
p (G) end-to-end for p = 3 (K3 , K4 , C5 , K5 UNSAT) and p = 5 (K3 , K6 , C7 , K7 UNSAT);
verifies unary GroupPoly(Cyclic) for n ∈ {1, 6, 12, 18, 24, 30} (including s = 0 and empty
relations); and runs the linear-time descending-size DFS and O(n) DP digit-reversal algorithm on both flat singleton trees and deep laminar trees for pe ∈ {8, 9, 16, 25, 27, 81, 125},
writing strict-LF data/verification_report.json (SHA-256 007bfe30ceb6a907c4837113
cfe02de8476cb425d9af3cefd4c6c0da19fc1ce3).

Table 2: Exact 1:1 correspondence between paper results and all 35 audited standalone Lean 4.36.0
theorems in lean/OddPrimeGroupPolySharp.lean (zero sorry, zero Classical.choice, zero
custom axioms).
Paper Result

Audited Lean 4.36.0 Theorems (35 total)

Exact Mathematical Core
Verified

Thm. 2.1(a)

fin_inj_surj, burnside_fpf_phi_inj, burnside_fpf_
eq_inv_fin, burnside_fpf_abelian_fin (4)

Thm. 2.1(b)–
(c)

weyl_hp3_assoc, weyl_hp3_nonabelian, weyl_hp3_
pow_eq_smul, weyl_hp3_exp_p, weyl_hp3_vertical_
plane_coincidence, weyl_hp3_nonvertical_plane_
not_closed, weyl_hp3_neg_not_hom, abelian_of_mul_
central_subgroup, trivial_center_of_three_planes,
coord_planes_trivial_inter_all_odd_p (10)
shifted_mul_assoc, shifted_iso_hom, shifted_iso_
inv, shifted_heap_invariant (4)

Constructive finite pigeonhole
& complete Burnside FPF
abelianization (no surjectivity
axiom)
General odd p ≥ 3 Heisenberg
Hp3 line/vertical-plane
coincidence, non-vertical plane
failure, and 3-plane order-p3
abelianization lemmas

Lem. 2.2

Thm. 3.1

Thm. 3.2

Thms. 4.1–4.2

6

CommRing.frobenius_char2, CommRing.frobenius_
char3, CommRing.vandermonde_det2, CommRing.
vandermonde_det3, CommRing.vandermonde_det4,
CommRing.scaled_vandermonde_det4, fermat_fin2,
fermat_fin3 (8)
soundness_edge_properness_nonabelian, unary_
plane_avoidance_all_odd_p, odd_prime_general_
fits_domain, odd_prime_active_divisibility (4)
cyclic_subgroup_div_inclusion, dfs_descending_
offset_aligned, digitRev_aligned_interval_coset,
digitRev_invol, digitRev_dp_recurrence (5)

Shifted group (H, ⋆e ), exact
isomorphism x 7→ xe, and heap
invariance
Char-2/3 Frobenius over
arbitrary rings (F2k , F3k ) and
symbolic 2×2, 3×3, 4×4 scaled
Vandermonde identities
Non-abelian-ambient middle
cancellation, all-odd-p plane
avoidance, universal Acnt < n &
(p − 1)-divisibility
Cyclic divisor inclusion,
descending-size DFS
pa -alignment, digit-reversal
bijection, coset map, and O(n)
DP

Concluding Remarks and Open Problems

We have established purely unary NP-completeness of GroupPoly(C) and CosetGen(C) for every
odd prime p ≥ 3 and every isomorphism-closed class C containing {(Zdp , +) : d ≥ 1} (with
12


multiplication-table membership in NP), isolated the exact three-plane subgroup-lattice separation
threshold distinguishing Z3p from all non-abelian groups of order p3 , and provided deterministic polynomial-time (and linear-time prime-power coset) algorithms for tractable unary cyclic
polymorphism fragments. Three crisp open problems remain:
(1) Composite-order unary CosetGen(Cyclic): classifying unary structures on n elements with
at least two distinct prime factors, where subgroup chains branch into a distributive divisor
lattice rather than a laminar tree.
(2) Binary GroupPoly(Cyclic): determining whether adding binary relations makes deciding
existence of a cyclic group polymorphism NP-complete or keeps it in P.
(3) Bounded-p-rank odd-order classes: determining the complexity of GroupPoly(C) and
CosetGen(C) for odd-order classes C omitting {(Zdp , +) : d ≥ 1} for every odd prime p (such
as squarefree odd-order groups or abelian groups of uniformly bounded rank).
Data and Code Availability. All source code, exact verification reports, and standalone
Lean 4.36.0 proofs are archived in Version 2 of AIRR record ARR-2026-24VHMM2MDH8JS80D.

References
[1] Manuel Bodirsky and Armin Weiß. The complexity of finding coset-generating polymorphisms
and the promise metaproblem. arXiv preprint arXiv:2602.00778v2, 2026.
[2] Andrei A. Bulatov. A dichotomy theorem for nonuniform CSPs. In Proceedings of the 58th
IEEE Annual Symposium on Foundations of Computer Science (FOCS), pages 319–330, 2017.
[3] William Burnside. Theory of Groups of Finite Order. Cambridge University Press, Cambridge,
2nd edition, 1911.
[4] Hubie Chen and Benoît Larose. Asking the metaquestions in constraint tractability. ACM
Transactions on Computation Theory, 9(3):11:1–11:27, 2017. arXiv:1604.00932v2.
[5] Richard M. Karp. Reducibility among combinatorial problems. In Complexity of Computer
Computations, pages 85–103. Plenum Press, New York, 1972.
[6] Florence Jessie MacWilliams and Neil J. A. Sloane. The Theory of Error-Correcting Codes.
North-Holland, Amsterdam, 1977.
[7] Derek J. S. Robinson. A Course in the Theory of Groups, volume 80 of Graduate Texts in
Mathematics. Springer-Verlag, New York, 2nd edition, 1996.
[8] Dmitriy Zhuk. A proof of the CSP dichotomy conjecture. Journal of the ACM, 67(5):30:1–30:78,
2020.

13
