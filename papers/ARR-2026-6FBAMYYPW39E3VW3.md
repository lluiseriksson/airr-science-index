# Non-Abelian Sidon Sets in Finite Groups: Involution Obstructions, Generalized Dihedral Collapse, Dicyclic Separation, and Complete Classification of Strict Product-Sidon-Trivial Groups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6FBAMYYPW39E3VW3/](https://airr.science/papers/ARR-2026-6FBAMYYPW39E3VW3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6FBAMYYPW39E3VW3/ARR-2026-6FBAMYYPW39E3VW3-v2.pdf](https://airr.science/papers/ARR-2026-6FBAMYYPW39E3VW3/ARR-2026-6FBAMYYPW39E3VW3-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6FBAMYYPW39E3VW3` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.63/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266fbamyypw39e3vw3.v2](https://n2t.net/ark:/77985/a1arr20266fbamyypw39e3vw3.v2)

## How to Cite

> Lluis Eriksson (2026). Non-Abelian Sidon Sets in Finite Groups: Involution Obstructions, Generalized Dihedral Collapse, Dicyclic Separation, and Complete Classification of Strict Product-Sidon-Trivial Groups. AIRR.SCIENCE, ARR-2026-6FBAMYYPW39E3VW3 (v2). https://airr.science/papers/ARR-2026-6FBAMYYPW39E3VW3/

```bibtex
@article{arr_2026_6fbamyypw39e3vw3,
  author  = {Lluis Eriksson},
  title   = {{Non-Abelian Sidon Sets in Finite Groups: Involution Obstructions, Generalized Dihedral Collapse, Dicyclic Separation, and Complete Classification of Strict Product-Sidon-Trivial Groups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6FBAMYYPW39E3VW3 (v2)},
  url     = {https://airr.science/papers/ARR-2026-6FBAMYYPW39E3VW3/},
}
```

## Abstract

Upgrades ARR-2026-6FBAMYYPW39E3VW3 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/NonAbelianSidonDichotomy.lean, 25/25 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_nonabelian_sidon_dichotomy.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-6FBAMYYPW39E3VW3 v2 [Combinatorics] · 2026-12-05

Non-Abelian Sidon Sets in Finite Groups: Involution
Obstructions, Generalized Dihedral Collapse, Dicyclic
Separation, and Complete Classification of Strict
Product-Sidon-Trivial Groups
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 5, 2026

Abstract
In an abelian group, a subset A has pairwise distinct non-diagonal differences if and
only if it has pairwise distinct unordered sums. In a non-abelian group G, these notions
split into three genuinely distinct invariants: the quotient-Sidon number σQ (G) (maximum
|A| with |AA−1 | = |A|(|A| − 1) + 1), the product-Sidon number σP (G) (maximum |A| such
that ab = cd =⇒ {a, b} = {c, d}), and the strict ordered-product Sidon number σSP (G)
(maximum |A| with |A · A| = |A|2 ).
We establish five self-contained structural and classification theorems, backed by a
standalone zero-import, zero-sorry, zero-custom-axiom Lean 4.36.0 formalization of 25
public theorems (covering not only abstract Sidon predicates, but also the finite-cardinality
engine on Fin n, the full odd-order dihedral separation theorem, the generalized dicyclic
Dic(H, z) reduction and universal dominance, and the complete constructive isomorphism
G∼
= Q8 × E2 for strict product-Sidon-trivial groups) together with a 100%-live zero-float
Python verification suite (AST (0,0,0), 8/8 live pytest checks):
1. Universal Quotient Equivalence and Exact Finite-Cardinality Obstructions:
In every group G, left-quotient Sidon is equivalent to right-quotient Sidon and is
two-sided translation invariant. Every quotient-Sidon set avoids all involutions in
AA−1 , forcing σQ (G)(σQ (G) − 1) + 1 ≤ |G| − i2 (G) (attained with equality on Zr2 ,
Q8 , and Q8 × Z2 ), while squaring is injective on every product-Sidon set, forcing
σP (G) ≤ | Sq(G)|.
2. Generalized Dihedral Collapse and Odd-Order Separation: For every finite
abelian group H, every quotient-Sidon subset of Dih(H) = H ⋊ Z2 (order 2|H|) lies
in a single coset of H, forcing σQ (Dih(H)) = σQ (H) identically, whereas σP (H) ≤
σP (Dih(H)) ≤ σP (H) + 1 with equality iff H admits a maximum Sidon set B satisfying
1 ∈
/ B · B. In particular, for every finite abelian group H of odd order |H| ≥ 5,
σP (Dih(H)) = σQ (Dih(H)) + 1 (S3 = Dih(Z3 ) is the unique nontrivial odd-order
exception, with σP (S3 ) = σQ (S3 ) = 2).
3. Generalized Dicyclic Reduction and Opposite-Direction Separation: For
every abelian group H with involution z, we reduce quotient-Sidon sets in Dic(H, z)
(and in particular Dicn = Dic(Z2n , n) of order 4n) to exact pairs (U, V ) in H, proving
universally that σQ (Dicn ) ≥ σQ (Dih(Z2n )) + 1 for every n ≥ 2 (widening to +2 via
|V | = 2 double-coset splits at n = 6 and n = 10; characterizing +2 splits beyond n ≤ 10
remains open), while σP (Z2n ) ≤ σP (Dicn ) ≤ σP (Z2n ) + 1. This reverses the dihedral
ordering: σQ > σP on Q8 , Dic4 , Dic6 versus σP > σQ on Dih(Z6 ), Dih(Z10 ), Dih(Z12 ).
4. Complete Classification of Strict Product-Sidon-Trivial Groups: We prove
completely from first principles (and mechanize all Steps (a)–(f) through the constructive
finite-group isomorphism in Lean 4.36.0) that a finite group G satisfies σSP (G) = 1 if

1


and only if either G is abelian or G ∼
= Q8 × Zm
2 (m ≥ 0), isolating precisely the 2-group
subfamily of Dedekind’s Hamiltonian groups. Moreover, σSP (Dih(H)) = 2 whenever
exp(H) > 2 and σSP (Dicn ) = 2 for all n ≥ 3, whereas exact computation certifies
σSP (A4 ) = 3 and σSP (S4 ) = 4.
5. Complete Live Finite-Group Census: We compute and verify exact (σQ , σP , σSP )
triples across all 26 nontrivial groups of order |G| ≤ 14, a 10-group non-abelian
comparison suite up to |G| = 28, and Dic2 –Dic10 (|G| ≤ 40) via the (U, V ) reduction,
all recomputed live and verified against the pinned JSON report in pytest.

1

Introduction

Sidon sets (B2 -sets) in abelian groups—subsets with no nontrivial solutions to a + b = c + d—
originated in Sidon’s work on Fourier series and the classical Erdős–Turán, Singer, and Bose
bounds [11, 6, 2, 10, 8], with modern combinatorial and C4 -free graph extensions in finite fields
and abelian groups developed by Cilleruelo [4] and Tait and Timmons
p [12]. In any finite abelian
group G, the maximum size of a Sidon set is bounded
above
by
|G| + O(1), and Singer’s
p
projective-plane construction [11] shows that (1 − o(1)) |G| is attained on cyclic groups of order
q 2 + q + 1.
Extending Sidon sets to non-abelian groups G was initiated by Babai and Sós [1] in connection
with induced subgraphs of Cayley graphs—establishing general Ω(|G|1/3 ) lower bounds (and
Θ(|G|1/2 ) in structured families)—and has recently been advanced in the asymptotic regime
by Byrne and Tait [3], who study non-abelian Sk -sets (coinciding at k = 2 with our strict
ordered-product Sidon sets) and Sk′ -sets (coinciding at k = 2 with our quotient-Sidon sets) in
symmetric/alternating groups and groups containing bounded-index normal abelian subgroups.
In a non-abelian group, the classical formulations ab−1 = cd−1 , a−1 b = c−1 d, and ab = cd no
longer coincide and bifurcate into three distinct combinatorial invariants.
Notation convention. To eliminate the classical Dn versus D2n ambiguity in finite group
theory, we write Dih(H) := H ⋊ Z2 of order 2|H| for the generalized dihedral group of an abelian
group H, so Dih(Zn ) always denotes the dihedral group of order 2n (e.g., Dih(Z3 ) ∼
= S3 of order
6, Dih(Z4 ) of order 8, and Dih(Z8 ) of order 16). Likewise, Dicn always denotes the dicyclic
group of order 4n (Dic2 ∼
= Q8 of order 8, Dic3 of order 12, and Dicn and Dih(Z2n ) always have
the same order 4n).
Definition 1.1 (Non-abelian Sidon invariants). Let G be a group with identity 1, and let A ⊆ G
be a finite nonempty subset of cardinality k = |A|.
1. A is left-quotient Sidon (L-Sidon) if ab−1 = cd−1 with a, b, c, d ∈ A, a ̸= b, c ̸= d implies
(a, b) = (c, d) (equivalently |AA−1 | = k(k − 1) + 1).
2. A is right-quotient Sidon (R-Sidon) if a−1 b = c−1 d with a, b, c, d ∈ A, a ̸= b, c ̸= d implies
(a, b) = (c, d) (equivalently |A−1 A| = k(k − 1) + 1).
3. A is product Sidon (P-Sidon, Babai–Sós [1]) if ab = cd with a, b, c, d ∈ A implies {a, b} =
{c, d} (allowing commuting pairs ab = ba when a ̸= b).
4. A is strict ordered-product Sidon (SP-Sidon) if ab = cd with a, b, c, d ∈ A implies (a, b) =
(c, d) (equivalently |A · A| = k 2 , so A is P-Sidon and pairwise non-commuting).
For a finite group G, write σQ (G) for the maximum size of an L-Sidon (equivalently R-Sidon, by
Theorem 2.1) subset of G, σP (G) for the maximum size of a P-Sidon subset, and σSP (G) for
the maximum size of an SP-Sidon subset.

2


When G is abelian, ab = cd ⇐⇒ ac−1 = db−1 , so σQ (G) = σP (G) while σSP (G) = 1. In
non-abelian groups, all three invariants separate sharply even at small orders: at order 8, Dih(Z4 )
has (σQ , σP , σSP ) = (2, 2, 2) whereas Q8 has (3, 2, 1); at order 16, Q8 × Z2 attains (4, 2, 1); and
at order 24, Dih(Z12 ) has (3, 4, 2), Dic6 has (5, 4, 2), and S4 has (4, 4, 4).
Our exact structural results also explain a concrete asymptotic divergence hidden inside the
Θ(|G|1/2 ) benchmark of [1, 3]. Because every quotient-Sidon
set
set I2 (G)
p
p avoids the involution
1
1
(Theorem 2.1(2)), the counting ceiling drops from |G| + 2 to |G| − i2 (G) + 2 . For generalized
dihedral groups Dih(H) of order 2|H|,
involution density exceeds
p
√ 1/2 (i2 (Dih(H)) ≥ |H|),
collapsing
σ
(Dih(H))
=
σ
(H)
≤
|G|/2
+
O(1)—a
permanent
2 asymptotic deficit relative
Q
Q
p
to |G|—whereas dicyclic groups Dicn of the same order 4n have only i2 (Dicn ) = 1 and escape
this collapse, strictly dominating Dih(Z2n ) for every n ≥ 2 (Theorem 4.1).
Meanwhile, our classification of strict product-Sidon-trivial groups (σSP (G) = 1, Theorem 5.1)
connects directly to Dedekind’s 1897 classification of Hamiltonian groups [5, 7, 9]: every finite
non-abelian Dedekind group has the form Q8 × Zm
2 × O with O abelian of odd order, and
Theorem 5.1(2) proves from first principles that σSP (G) = 1 cuts out precisely the 2-group
2
subfamily O = 1 (Q8 × Zm
2 ), since any nontrivial odd-order central element z ∈ O has z ̸= 1
2
2
2
and produces the 2-element SP-Sidon set {iz, j} with (iz) = −z ̸= −1 = j .
Paper organization and verification scope. Section 2 proves universal quotient equivalence
and the exact involution and square-fiber bounds. Section 3 establishes the generalized dihedral
collapse and odd-order separation on Dih(H). Section 4 develops the generalized dicyclic
Dic(H, z) and Dicn (U, V ) reduction and proves universal dominance over Dih(Z2n ). Section 5
proves the complete classification of finite groups with σSP (G) = 1. Section 6 presents the
complete 36-group census and Dic2 –Dic10 comparison, clearly distinguishing universal theorems
(all formally proved in Lean 4.36.0) from computationally certified small-group exact maxima
(σSP (A4 ) = 3, σSP (S4 ) = 4, σQ (Dic8 ) = σQ (Dic9 ) = 5, and the full census upper bounds).
Section 7 maps every theorem 1:1 to our 25-theorem Lean 4.36.0 formalization and 8-test
zero-float Python suite.

2

Universal Quotient Equivalence and Involution/Square Obstructions

Let I2 (G) := {t ∈ G \ {1} : t2 = 1} denote the set of involutions of G (i2 (G) := |I2 (G)|), and let
Sq(G) := {g 2 : g ∈ G} denote the set of squares in G.
Theorem 2.1 (Universal Sidon equivalence and exact finite-cardinality obstructions). Let G be
any group (finite or infinite) and A ⊆ G a finite nonempty subset of size k = |A|.
1. (Left-right quotient equivalence and translation invariance.) A is L-Sidon if and only if A
is R-Sidon (henceforth called Q-Sidon). Moreover, Q-Sidon is invariant under both left
and right translations A 7→ gA, Ag and under Aut(G).
2. (Exact involution obstruction.) If A is Q-Sidon, then AA−1 ∩ I2 (G) = ∅. Consequently,
for every finite group G,

σQ (G) σQ (G) − 1 + 1 ≤ |G| − i2 (G).
In particular, σQ (Zr2 ) = 1 for every r ≥ 1, and exact equality holds on Q8 (3 · 2 + 1 = 8 − 1)
and Q8 × Z2 (4 · 3 + 1 = 16 − 3).
3. (Exact square-fiber injectivity.) If A is P-Sidon, then the squaring map x 7→ x2 is injective
on A: for every z ∈ G, |A ∩ {g ∈ G : g 2 = z}| ≤ 1. Consequently, for every finite group G,
σP (G) ≤ | Sq(G)|.
3


Proof. (1) Suppose A is L-Sidon and a−1 b = c−1 d with a, b, c, d ∈ A, a ̸= b, c ̸= d. If
c = a then left cancellation gives b = d; if d = b then right cancellation and inversion give
a = c. Otherwise c ̸= a and d =
̸ b, and multiplying a−1 b = c−1 d on the left by c and on
−1
−1
the right by b yields ca = db−1 ; L-Sidon forces c = d, contradicting c ̸= d. The converse
is completely symmetric (Lean theorem lsidon iff rsidon). Right translation preserves AA−1
verbatim ((ag)(bg)−1 = ab−1 ), left translation preserves A−1 A verbatim ((ga)−1 (gb) = a−1 b),
and every automorphism φ ∈ Aut(G) preserves quotients injectively, so Q-Sidon is two-sided
translation and Aut(G)-invariant (Lean theorem qsidon two sided translate).
(2) Suppose a, b ∈ A (a ̸= b) satisfy (ab−1 )2 = 1. Then ab−1 = (ab−1 )−1 = ba−1 with
(a, b) ̸= (b, a), contradicting L-Sidon (Lean theorem qsidon forbids involution quotient). Since
the k(k − 1) non-diagonal quotients ab−1 (a ̸= b) are pairwise distinct and lie in G \ ({1} ∪ I2 (G)),
adding 1 ∈ AA−1 gives k(k − 1) + 1 ≤ |G| − i2 (G) (mechanized over arbitrary finite GroupOps
(Fin n) in Lean theorem qsidon involution card bound). On Q8 , {1, i, j} achieves 7 = 8 − 1
(Lean theorem q8 sidon dichotomy certified). On Q8 × Z2 (which has i2 = 3, namely (−1, 0),
(1, 1), and (−1, 1)), take A = {(1, 0), (i, 0), (j, 0), (k, 1)}: the six non-diagonal quotients among
{(1, 0), (i, 0), (j, 0)} are (±i, 0), (±j, 0), (±k, 0), while the six cross-quotients involving (k, 1) are
(k, 1)(1, 0)−1 = (k, 1), (1, 0)(k, 1)−1 = (−k, 1), (k, 1)(i, 0)−1 = (−j, 1), (i, 0)(k, 1)−1 = (j, 1),
(k, 1)(j, 0)−1 = (i, 1), and (j, 0)(k, 1)−1 = (−i, 1). Thus all 12 non-diagonal quotients are pairwise
distinct and avoid {1} ∪ I2 (Q8 × Z2 ), attaining 4 · 3 + 1 = 13 = 16 − 3 (certified in Lean theorem
q8 z2 equality certified).
(3) If a, b ∈ A satisfy a2 = b2 , applying the P-Sidon condition to aa = bb forces {a, a} = {b, b},
hence a = b (Lean theorem psidon square injective). Thus x 7→ x2 maps A injectively into
Sq(G), yielding σP (G) ≤ | Sq(G)| (mechanized over finite GroupOps (Fin n) in Lean theorem
psidon sq card bound).

3

Generalized Dihedral Collapse and Odd-Order Separation

For any finite abelian group (H, ·) written multiplicatively, let Dih(H) := H ⋊ Z2 = H ∪ sH be
its generalized dihedral group of order 2|H|, where s2 = 1 and shs−1 = h−1 for all h ∈ H.
Theorem 3.1 (Generalized dihedral collapse and exact odd-order separation). Let H be any
finite abelian group and Dih(H) = H ∪ sH.
1. (Exact Q-Sidon single-coset collapse.) Every Q-Sidon subset A ⊆ Dih(H) is contained
entirely in a single coset (A ⊆ H or A ⊆ sH). Consequently,

σQ Dih(H) = σQ (H).
2. (Exact P-Sidon sandwich and biconditional.) Every P-Sidon subset A ⊆ Dih(H) satisfies
|A ∩ sH| ≤ 1, so

σP (H) ≤ σP Dih(H) ≤ σP (H) + 1.
Equality σP (Dih(H)) = σP (H) + 1 holds if and only if H admits a maximum-size Sidon
subset B ⊆ H (|B| = σP (H)) such that 1 ∈
/ B · B.
3. (Exact closed-form separation for odd-order H.) For every finite abelian group H of odd
order |H| ≥ 5,


σP Dih(H) = σP (H) + 1 = σQ Dih(H) + 1.
At |H| = 3, S3 = Dih(Z3 ) is the unique nontrivial odd-order exception (|H| ≥ 3): σP (S3 ) =
σQ (S3 ) = 2 (for the trivial group |H| = 1, Dih(1) ∼
= Z2 has σP = σQ = 1).

4


Proof. (1) Every element t = sh ∈ sH satisfies t2 = shsh = h−1 h = 1, so sH ⊆ I2 (Dih(H)). If
a Q-Sidon set A ⊆ Dih(H) contained both a ∈ H and b ∈ sH, then ab−1 ∈ sH ⊆ I2 (Dih(H)),
contradicting Theorem 2.1(2) (Lean theorem dih qsidon single coset). Hence A ⊆ H or A ⊆ sH.
Since right translation by s maps sH bijectively onto H while preserving Q-Sidon (Theorem 2.1(1)
and Lean theorem dih qsidon translate to H), we obtain σQ (Dih(H)) = σQ (H).
(2) Because t2 = 1 for every t ∈ sH, Theorem 2.1(3) forces |A ∩ sH| ≤ 1 for every P-Sidon
subset A ⊆ Dih(H) (Lean theorem dih psidon at most one reflection). Since A ∩ H is P-Sidon in
H, we obtain σP (H) ≤ σP (Dih(H)) ≤ σP (H) + 1.
For the equality characterization, let B ⊆ H and t ∈ sH, and set A = B ∪ {t}. Since t2 = 1
and tb = b−1 t for all b ∈ H, the ordered products of A · A partition by coset as follows:
 Products in H: These are B · B together with t2 = 1. Hence no collision occurs between
B · B and {t2 } if and only if 1 ∈
/ B · B.
 Products in sH: These are B · {t} = {bt : b ∈ B} and {t} · B = {b−1 t : b ∈ B}. By group
cancellation, all elements within B · {t} are pairwise distinct, and likewise within {t} · B.
A cross-equation bt = tb′ = (b′ )−1 t holds if and only if bb′ = 1. If b ̸= b′ , this produces a
forbidden P-Sidon collision between distinct unordered pairs {b, t} =
̸ {b′ , t}; if b = b′ , it
2
implies b = 1 ∈ B · B, which is already ruled out whenever 1 ∈
/ B · B. Conversely, when
1∈
/ B · B, no b, b′ ∈ B satisfy bb′ = 1, so the two sets B · {t} and {t} · B are completely
disjoint and no collisions occur in sH.

Therefore B ∪ {t} is P-Sidon in Dih(H) if and only if B is P-Sidon in H and 1 ∈
/ B · B (formalized
over arbitrary abstract AbGroupOps H in Lean theorem dih psidon extension iff).
(3) Let H be a finite abelian group of odd order |H| ≥ 5, and let B ⊆ H be any maximum
Sidon set of size k = σP (H) = σQ (H) ≥ 2. Since |H| is odd, i2 (H) = 0 (no element of order 2
can exist, mechanized in odd order no involution),so Theorem 2.1(2) gives k(k − 1) + 1 ≤ |H|,
while the product set B · B has size at most k+1
= k(k + 1)/2. Comparing the two gives
2
|H| − |B · B| ≥ k(k − 1) + 1 −

k(k + 1)
(k − 1)(k − 2)
=
≥ 0,
2
2

with strict inequality |B · B| < |H| whenever k ≥ 3; for k ≤ 2, |B · B| ≤ 3 < 5 ≤ |H|
directly. Hence in all cases there exists z ∈ H \ (B · B). Because |H| is odd, the squaring
map h 7→ h2 is injective and therefore bijective on H (mechanized in odd order sq surjective);
choose h ∈ H with h2 = z and set B ′ := h−1 B. Then B ′ is still a Sidon set of size k in H, and
B ′ · B ′ = h−2 (B · B) = z −1 (B · B) ̸∋ 1. By (2), B ′ ∪ {s} is P-Sidon of size k + 1 in Dih(H),
proving σP (Dih(H)) = σP (H) + 1 = σQ (Dih(H)) + 1 (completely mechanized in Lean theorem
dih odd order psidon separation). At |H| = 3 (S3 = Dih(Z3 )), every 2-element subset B ⊆ Z3
satisfies |B · B| = 3 = |Z3 | and thus contains 1, so σP (S3 ) = 2.

4

Generalized Dicyclic Dic(H, z) Reduction and Reversal Against
Dih(Z2n )

Given an abelian group H and an involution z ∈ H (z 2 = 1, z ̸= 1), define the generalized
dicyclic group Dic(H, z) = H ∪ Hx of order 2|H| with relations x2 = z and xhx−1 = h−1 for all
h ∈ H. Specializing to H = Z2n and z = n (n ≥ 2) recovers the standard dicyclic group
Dicn := ⟨a, x | a2n = 1, x2 = an , xax−1 = a−1 ⟩
of order 4n (Dic2 ∼
= Q8 ). Notice that Dicn and Dih(Z2n ) have the exact same order 4n, yet
i2 (Dicn ) = 1 (only an ) whereas i2 (Dih(Z2n )) = 2n + 1. This causes a sharp opposite-direction
reversal between σQ and σP .
5


Theorem 4.1 (Dicyclic (U, V ) reduction, universal strict dominance, and reversal). Let H be
an abelian group with involution z ∈ H (z 2 = 1, z ̸= 1), and write any subset A ⊆ Dic(H, z)
uniquely as A = U ∪ V x with U, V ⊆ H. For n ≥ 2, specialize to H = Z2n (written additively)
and z = n, so Dicn = Dic(Z2n , n).
1. (Exact (U, V ) Q-Sidon criterion.) A = U ∪ V x is Q-Sidon in Dic(H, z) if and only if (U, V )
satisfies in H:
(i) U and V are both Q-Sidon sets in H with disjoint non-identity quotient sets (U U −1 \
{1}) ∩ (V V −1 \ {1}) = ∅ (which in Z2n automatically forbids n ∈ (U − U ) ∪ (V − V )
by Theorem 2.1(2));
(ii) all |U | |V | products uv (u ∈ U, v ∈ V ) are pairwise distinct in H;
(iii) the product set U V is disjoint from its translate U V z.
In Dicn (additive Z2n ), these conditions are invariant under independent shifts (U, V ) 7→
(U + c1 , V + c2 ).
2. (Universal strict Q-Sidon dominance over Dih(Z2n ).) For every finite abelian group H
with involution z, σQ (Dic(H, z)) ≥ σQ (H) + 1 = σQ (Dih(H)) + 1. In particular, for every
n ≥ 2,

σQ (Dicn ) ≥ σQ (Z2n ) + 1 = σQ Dih(Z2n ) + 1.
Moreover, double-coset splits (|V | = 2) strictly widen the gap to +2 at n = 6 (σQ (Dic6 ) = 5
vs. σQ (Dih(Z12 )) = 3, via U = {0, 1, 5}, V = {0, 3}) and n = 10 (σQ (Dic10 ) = 6 vs.
σQ (Dih(Z20 )) = 4, via U = {0, 1, 3, 7}, V = {0, 5}).
3. (Exact P-Sidon trapping and reversal.) Every P-Sidon subset A ⊆ Dic(H, z) satisfies
|A ∩ Hx| ≤ 1, whence for Dicn ,
σP (Z2n ) ≤ σP (Dicn ) ≤ σP (Z2n ) + 1,
with equality σP (Dicn ) = σP (Z2n ) + 1 iff Z2n admits a maximum-size Sidon set U (|U | =
b := {u + u′ : u, u′ ∈ U, u ̸= u′ }. In particular,
σP (Z2n )) satisfying n ∈
/ U + U and 0 ∈
/ U +U
σQ > σP on Q8 (3 > 2), Dic4 (4 > 3), and Dic6 (5 > 4), reversing the dihedral direction
σP > σQ on Dih(Z6 ) (3 > 2), Dih(Z10 ) (4 > 3), and Dih(Z12 ) (4 > 3).
Proof. (1) In Dic(H, z), (vx)−1 = x−1 v −1 = (zx)v −1 = vzx, so the four blocks of left quotients
AA−1 are:
u(u′ )−1 = uu′−1 ∈ H,

(vx)(v ′ x)−1 = vxx−1 v ′−1 = vv ′−1 ∈ H,

(vx)u−1 = (uv)x ∈ Hx,

u(vx)−1 = u(vzx) = (uvz)x ∈ Hx.

The first two blocks lie in H, so distinctness of non-diagonal quotients in H is equivalent
to condition (i). The last two blocks lie in Hx: distinctness within (vx)u−1 (equivalently
within u(vx)−1 ) is condition (ii), and disjointness between the two blocks is precisely U V ∩
U V z = ∅, i.e., condition (iii) (mechanized universally over abstract AbGroupOps H in Lean theorem
dic gen qsidon uv iff). In Z2n , independent shifts (U, V ) 7→ (U + c1 , V + c2 ) leave U − U and
V − V unchanged and translate U + V uniformly by c1 + c2 , preserving (i)–(iii).
(2) Let U ⊆ H be any Q-Sidon set of size σQ (H) and set V = {1}. By Theorem 2.1(2)
applied to H, z ∈
/ U U −1 automatically. Then V V −1 \{1} = ∅, U V = U has |U | distinct elements,
and U ∩ U z = ∅ ⇐⇒ z ∈
/ U U −1 . Hence (U, {1}) satisfies (i)–(iii) (mechanized in Lean theorem
dic universal qsidon dominance), giving σQ (Dic(H, z)) ≥ |U | + 1 = σQ (H) + 1 = σQ (Dih(H)) + 1
by Theorem 3.1(1). At n = 6 (2n = 12) and n = 10 (2n = 20), the explicit +2 witnesses
(U, V ) = ({0, 1, 5}, {0, 3}) (size 5) and ({0, 1, 3, 7}, {0, 5}) (size 6) are certified directly in Lean
6


theorem dic6 dic10 gap2 certified; matching exact upper bounds are verified by exhaustive
exact-integer (U, V ) search in Section 6.
(3) Every y = vx ∈ Hx satisfies y 2 = vxvx = vv −1 x2 = z. By Theorem 2.1(3), any P-Sidon
set A ⊆ Dic(H, z) satisfies |A ∩ Hx| ≤ 1 (Lean theorem dic psidon at most one noncyclic), yielding
σP (Z2n ) ≤ σP (Dicn ) ≤ σP (Z2n ) + 1. Writing A = U ∪ {vx}, the H-coset products are U · U and
{(vx)2 } = {z}, which are disjoint iff z ∈
/ U · U . In the coset Hx, the products are u(vx) = (vu)x
′
′−1
and (vx)u = (vu )x: within each family all products are distinct by cancellation, and a crossequation u(vx) = (vx)u′ occurs iff uu′ = 1. When u = u′ (so u2 = 1, i.e., u ∈ {0, n} in Z2n ), u
commutes with vx, so u(vx) = (vx)u represents the same unordered pair {u, vx} and is allowed
in a P-Sidon set; when u ̸= u′ , {u, vx} =
̸ {u′ , vx}, so uu′ = 1 is forbidden (mechanized in Lean
theorem dic psidon extension iff). On Q8 = Dic2 , | Sq(Q8 )| = 2 gives σP (Q8 ) = 2 < 3 = σQ (Q8 );
the Dic4 , Dic6 and Dih(Z6 ), Dih(Z10 ), Dih(Z12 ) reversals are certified in Table 1.
Remark 4.2 (Scope boundary on +2 dicyclic separation). Theorem 4.1(2) proves σQ (Dicn ) −
σQ (Dih(Z2n )) ≥ 1 universally for all n ≥ 2, and Table 3 certifies exact values through n ≤ 10
(showing +2 jumps at n = 6, 10 and +1 at n = 8, 9 where σQ (Dic8 ) = σQ (Dic9 ) = 5). Determining
whether the separation σQ (Dicn ) − σQ (Dih(Z2n )) grows unboundedly with n, or characterizing
all n > 10 achieving a ≥ +2 double-coset split, remains an open problem.

5

Classification of Strict Product-Sidon-Trivial Groups

Every abelian group trivially satisfies σSP (G) = 1, because any two distinct elements commute
(xy = yx). Remarkably, certain non-abelian groups—specifically Q8 and its direct products with
elementary abelian 2-groups Q8 × Zm
2 —also satisfy σSP (G) = 1. We prove completely from first
principles (and mechanize all Steps (a)–(f) including the constructive finite-group isomorphism
in Lean 4.36.0) that these are the only finite groups with σSP (G) = 1.
Theorem 5.1 (Complete classification of finite groups with σSP (G) = 1). Let G be a finite
group.
1. (Exact pair criterion.) A 2-element subset {x, y} ⊆ G (x ̸= y) is SP-Sidon (that is,
|{x2 , y 2 , xy, yx}| = 4) if and only if xy ̸= yx and x2 ̸= y 2 .
2. (Complete classification.) σSP (G) = 1 if and only if either G is abelian, or
G ∼
= Q8 × Zm
2

for some integer m ≥ 0.

3. (Dihedral, dicyclic, and symmetric/alternating values.) For every finite abelian group H
of exponent > 2, σSP (Dih(H)) = 2; for every n ≥ 3, σSP (Dicn ) = 2 (versus σSP (Q8 ) = 1).
By contrast, exact computation certifies σSP (A4 ) = 3 and σSP (S4 ) = 4 (with lower-bound
witnesses certified in Lean).
Proof. (1) For x ̸= y, cancellation immediately gives xy ̸= x2 , xy ̸= y 2 , yx ̸= x2 , and yx ̸= y 2 .
Hence the four products x2 , y 2 , xy, yx are pairwise distinct iff xy =
̸ yx and x2 =
̸ y 2 (Lean
theorem spsidon pair iff noncomm and distinct squares).
(2) Sufficiency (⇐): If G is abelian then xy = yx for all x, y, so σSP (G) = 1. If G = Q8 × E
where E ∼
= Zm
2 is abelian of exponent 2, then any two non-commuting elements x = (q1 , e1 ) and
y = (q2 , e2 ) satisfy q1 q2 ̸= q2 q1 , so q1 , q2 ∈ {±i, ±j, ±k} and x2 = (−1, 1) = y 2 (Lean theorem
sp1 q8 prod elem2 trivial); by (1), σSP (G) = 1.
Necessity (⇒): Suppose G is a finite non-abelian group with σSP (G) = 1. By (1), every noncommuting pair x, y ∈ G satisfies x2 = y 2 . We establish the isomorphism G ∼
= Q8 × Zm
2 in six selfcontained steps, all six of which are formally mechanized in Lean theorems sp1 structure theorems
(Steps (a)–(c)) and sp1 steps d to f and q8 iso (Steps (d)–(f)):
7


(a) Constant square on G \ Z(G): Let x, y ∈ G \ Z(G) with non-commuting witnesses xw ̸= wx
and yu =
̸ uy. If xy =
̸ yx, then x2 = y 2 directly. Otherwise xy = yx: if wy ̸= yw then
2
2
2
x = w = y ; if xu ̸= ux then x2 = u2 = y 2 ; and if both wy = yw and xu = ux, then
uw commutes with neither x (since (uw)x = x(uw) =⇒ u(wx) = (xu)w = u(xw) =⇒
wx = xw) nor y (since (uw)y = y(uw) =⇒ u(wy) = (yu)w =⇒ uy = yu), whence
x2 = (uw)2 = y 2 . Thus a single element c ∈ G satisfies x2 = c for every x ∈ G \ Z(G).
(b) Centrality of c and exponent-2 center: For any g ∈ G, if cg ̸= gc then g is non-central
(witnessed by c), so (a) yields g 2 = c, giving cg = g 3 = gc, contradiction; hence c ∈ Z(G).
For any z ∈ Z(G) and any non-commuting x, w ∈ G, (xz)w ̸= w(xz), whence x2 z 2 =
(xz)2 = w2 = x2 and therefore z 2 = 1. Thus Z(G) is an elementary abelian 2-group
(Z(G) ∼
= Zr2 for some r ≥ 0), and in particular c2 = 1.
(c) Nontriviality of c and uniform commutator: For any non-commuting x, y ∈ G, (xy)x ̸=
x(xy) (by left cancellation of x), so (xy)2 = x2 = c. If c = 1, then x2 = y 2 = (xy)2 = 1,
whence xy = x(xy)2 y = x2 (yx)y 2 = yx, contradiction. Hence c =
̸ 1 (so r ≥ 1). Multiplying
(xy)2 = c on the left by x and on the right by y gives c(yx)c = xcy =⇒ c2 (yx) = xyc =⇒
yx = xyc (using c ∈ Z(G) and c2 = 1).
(d) Centralizer index [CG (x) : Z(G)] = 2: Fix any x ∈ G \ Z(G). For any y ∈ CG (x) \ Z(G),
(xy)2 = x2 y 2 = c2 = 1 ̸= c, so xy ∈
/ G \ Z(G), i.e., xy ∈ Z(G). Since x−1 = xc ∈ xZ(G),
we have y ∈ xZ(G). Thus CG (x) = Z(G) ∪ xZ(G).
(e) Conjugacy class size [G : CG (x)] = 2: For every g ∈ G, either gx = xg (gxg −1 = x) or
gx ̸= xg, in which case (c) gives gxg −1 = xgg −1 c = xc. Hence the conjugacy class of x is
{x, xc} of size 2.
(f) Constructive direct-product splitting G ∼
= Q8 × Zr−1
2 : Pick any non-commuting pair
2
i, j ∈ G and set k := ij. Then i = j 2 = k 2 = c ̸= 1, c2 = 1, ji = kc, ik = jc,
ki = j, jk = i, and kj = ic, defining an injective group homomorphism Q8 ,→ G onto
Q = {1, c, i, ic, j, jc, k, kc} with Q ∩ Z(G) = {1, c}. For any g ∈ G, partitioning by whether
g commutes with i and j and applying (c)–(d) shows that one of g, ig, jg, or kg lies in
Z(G) (if g commutes with both i and j, non-centrality of g would force ig ∈ Z(G) by (d),
contradicting ij ̸= ji; if g commutes with neither, (c) forces kg = gk, so kg ∈ Z(G)).
Finally, because Z(G) ∼
= Fr2 has exponent 2 and c ̸= 1, greedy F2 -basis extension yields
a complementary subgroup E ≤ Z(G) with Z(G) = {1, c} × E (E ∼
= Zr−1
2 ; implemented
constructively as buildCenterComplement in Lean). The map (q, e) 7→ qe is then a bijective
∼
group isomorphism Q8 × E −−→ G.
(3) In Dih(H) = H ∪ sH, any SP-Sidon set A satisfies |A ∩ H| ≤ 1 (since H is abelian)
and |A ∩ sH| ≤ 1 (since (sh)2 = 1), so σSP (Dih(H)) ≤ 2; if exp(H) > 2, pick h ∈ H with
h2 =
̸ 1, then hs ̸= sh and h2 ̸= 1 = s2 , so {h, s} is SP-Sidon of size 2 (Lean theorem
dih spsidon bound and witness). Similarly, in Dicn = ⟨a⟩ ∪ ⟨a⟩x, |A ∩ ⟨a⟩| ≤ 1 and |A ∩ ⟨a⟩x| ≤ 1,
so σSP (Dicn ) ≤ 2; for n ≥ 3, a2 =
̸ 1 and a2 ̸= an = x2 , so {a, x} is SP-Sidon of size 2
(Lean theorem dic spsidon bound and witness), whereas σSP (Q8 ) = 1 by (2). For A4 and S4 ,
the explicit SP-Sidon sets {(1 2 3), (0 1)(2 3), (0 1 3)} ⊂ A4 (size 3, 9 distinct products) and
{(2 3), (1 2 3), (0 1 2), (0 1 3 2)} ⊂ S4 (size 4, 16 distinct products) are certified in Lean theorem
a4 s4 spsidon certified, while exhaustive exact-integer search in Section 6 certifies the matching
upper bounds σSP (A4 ) = 3 and σSP (S4 ) = 4.

8


Table 1: Exact Sidon invariants (σQ , σP , σSP ), involution count i2 (G), and square count | Sq(G)|
across all 18 non-abelian groups in the census: all 8 non-abelian groups of order |G| ≤ 14 (left) and
the 10-group comparison suite of order 16 ≤ |G| ≤ 28 (right). Note | Sq(Dicn )| = n + (n mod 2).
Group G

|G| i2 | Sq | σQ σP

Dih(Z3 ) ∼
= S3
Dih(Z4 )
Q8 = Dic2
Dih(Z5 )
A4
Dih(Z6 )
Dic3
Dih(Z7 )

6
8
8
10
12
12
12
14

3
5
1
5
3
7
1
7

3
2
2
5
9
3
4
7

2
2
3
2
3
2
3
3

σSP

2
2
2
3
3
3
3
4

2
2
1
2
3
2
2
2

Group G |G|
Dih(Z8 )
Dic4
Q 8 × Z2
Dih(Z10 )
Dic5
Dih(Z12 )
Dic6
S4
Dih(Z14 )
Dic7

i2 | Sq | σQ σP

16 9
16 1
16 3
20 11
20 1
24 13
24 1
24 9
28 15
28 1

4
4
2
5
6
6
6
12
7
8

3
4
4
3
4
3
5
4
4
5

3
3
2
4
4
4
4
4
4
5

σSP
2
2
1
2
2
2
2
4
2
2

Table 2: Complete exact census of all 18 nontrivial abelian groups of order 2 ≤ |G| ≤ 14 (matching
OEIS A000001 together with the 8 non-abelian groups of Table 1). Every abelian group satisfies
σQ = σP and σSP = 1, and elementary abelian 2-groups Zr2 attain 1 · 0 + 1 = |G| − i2 (G).
Group G |G| i2
Z2
Z3
Z4
V4 = Z22
Z5
Z6
Z7
Z8

6

2
3
4
4
5
6
7
8

1
0
1
3
0
1
0
1

| Sq | σQ

σP

σSP

1
3
2
1
5
3
7
4

1
2
2
1
2
2
3
3

1
1
1
1
1
1
1
1

1
2
2
1
2
2
3
3

Group G |G| i2
Z4 × Z2
Z32
Z9
Z23
Z10
Z11
Z12
Z6 × Z2
Z13
Z14

8
8
9
9
10
11
12
12
13
14

3
7
0
0
1
0
1
3
0
1

| Sq | σQ

σP

σSP

2
1
9
9
5
11
6
3
13
7

2
1
3
3
3
3
3
3
4
4

1
1
1
1
1
1
1
1
1
1

2
1
3
3
3
3
3
3
4
4

Complete 100%-Live Finite-Group Census and Family Comparison

Theorem 6.1 (Complete exact (σQ , σP , σSP ) census). Across all 26 nontrivial finite groups of
order 2 ≤ |G| ≤ 14 (18 abelian and 8 non-abelian, matching OEIS A000001 and certified pairwise
non-isomorphic via exact order/center/commutator/conjugacy-class spectra) plus the 10-group
non-abelian comparison suite Dih(Z8 ), Dih(Z10 ), Dih(Z12 ), Dih(Z14 ), Dic4 –Dic7 , Q8 × Z2 , and
S4 (36 groups in total, all recomputed live by pytest), the exact triples (σQ , σP , σSP ) are given
in Tables 1–2, and the exact Dicn (U, V ) Q-Sidon maxima for 2 ≤ n ≤ 10 (8 ≤ |G| ≤ 40) are
given in Table 3.

7

Formal Verification and Reproducibility

Our results are supported by two bundled, independently executable verification artifacts with
a transparent 1:1 boundary between universal formal proofs in Lean 4.36.0 and finite-group
exact-integer search in Python:
1. Standalone Lean 4.36.0 formalization (lean/NonAbelianSidonDichotomy.lean, toolchain
leanprover/lean4:v4.36.0, axiom log data/lean axioms audit.txt): compiles cleanly under lean
-DwarningAsError=true with 0 imports, 0 sorry, 0 warnings, and 0 custom axioms (25 public
theorems using only standard Lean kernel axioms: 5 strictly zero-axiom, 10 using only

9


Table 3: Exact dicyclic Q-Sidon maxima σQ (Dicn ) versus dihedral σQ (Dih(Z2n )) = σQ (Z2n )
for 2 ≤ n ≤ 10 (8 ≤ |G| ≤ 40) via Theorem 4.1(1), showing exact optimal (U, V ) pairs and
+2 double-coset splits at n = 6, 10 (certified computationally across n ≤ 10; +2 witnesses at
n = 6, 10 also certified in Lean).
n | Dicn | = | Dih(Z2n )| σQ (Dicn ) σQ (Dih(Z2n ))

Gap

Optimal U ⊆ Z2n

Optimal V ⊆ Z2n

2
3
4
5
6
7
8
9
10

+1
+1
+1
+1
+2
+1
+1
+1
+2

{0, 1}
{0, 1}
{0, 1, 3}
{0, 1, 3}
{0, 1, 5}
{0, 1, 4, 6}
{0, 1, 3, 7}
{0, 1, 3, 7}
{0, 1, 3, 7}

{0}
{0}
{0}
{0}
{0, 3}
{0}
{0}
{0}
{0, 5}

8
12
16
20
24
28
32
36
40

3
3
4
4
5
5
5
5
6

2
2
3
3
3
4
4
4
4

(a) Three-way (σQ , σP , σSP ) separation
σP

σSP (1 on Q8 , Q8 ×Z2 ; 4 on S4 )

5

Quotient-Sidon σQ

Maximum Sidon size

σQ

(b) σQ (Dicn ) vs. σQ (Dih(Z2n )) (|G| = 4n)

4
3
2
1
0

σQ (Dicn ) (solid)
σQ (Dih(Z2n )) = σQ (Z2n ) (dashed)

6
5

+2

4

+2

3
2
1
0

Q8

Dih(Z6 )

A4

Q8 ×Z2 Dih(Z12 )

Dic6

2

S4

3

4

5

6

7

8

9

10

Parameter n (group order 4n)

Figure 1: (a) Exact three-way separation of (σQ , σP , σSP ) across seven flagship non-abelian
groups: Q8 and Q8 × Z2 attain σSP = 1 (Theorem 5.1) while maximizing σQ > σP , Dih(Z6 )
and Dih(Z12 ) reverse the inequality (σP > σQ ; Theorem 3.1), Dic6 flips it back (σQ = 5 >
4 = σP ; Theorem 4.1), and A4 , S4 attain σSP = 3, 4. (b) Exact comparison of σQ (Dicn ) versus
σQ (Dih(Z2n )) = σQ (Z2n ) for n = 2, . . . , 10 (|G| = 4n), illustrating the universal ≥ +1 gap and
+2 double-coset jumps at n = 6 and n = 10.
[propext], 5 using [propext, Quot.sound], and 5 finite-cardinality/constructive-complement

theorems using standard [propext, Classical.choice, Quot.sound]):
 Theorem

2.1

(6

theorems):

lsidon iff rsidon,

qsidon two sided translate,

qsidon forbids involution quotient, qsidon involution card bound (|A|(|A| − 1) + 1

≤
|G| − i2 (G) over arbitrary finite GroupOps (Fin n)), psidon square injective, and
psidon sq card bound (|A| ≤ | Sq(G)|).
 Theorem

3.1

&

 Theorem

4.1

&

Dih(H) SP-Sidon (6 theorems):
dih qsidon single coset,
dih qsidon translate to H, dih psidon at most one reflection, dih psidon extension iff,
dih odd order psidon separation (full odd-order separation for every finite abelian H of
odd order |H| ≥ 5, via mechanized order-2 Cauchy lemma odd order no involution and
squaring surjectivity odd order sq surjective), and dih spsidon bound and witness.
SP-Sidon (5 theorems):
dic gen qsidon uv iff,
dic universal qsidon dominance (σQ (Dic(H, z))
≥
σQ (Dih(H)) + 1, hence
σQ (Dicn ) ≥ σQ (Dih(Z2n )) + 1 for all n ≥ 2), dic psidon at most one noncyclic,
dic psidon extension iff, and dic spsidon bound and witness.

 Theorem

5.1

Dic(H, z)

complete

classification

spsidon pair iff noncomm and distinct squares,

10

(4

sp1 structure theorems

theorems):
(Steps (a)–


(c) with proved centrality of c, c2 = 1, and c ̸= 1), sp1 steps d to f and q8 iso
(Steps (d)–(f): centralizer index 2, conjugacy class {i, ic}, injective Q8 ,→ G,
4-coset decomposition, and constructive F2 -complement E ≤ Z(G) of exponent 2
yielding the bijective group isomorphism Q8 × E ∼
= G over arbitrary finite GroupOps
(Fin n), with the standard F2 -vector-space identification E ∼
= Zm
2 in prose), and
sp1 q8 prod elem2 trivial (sufficiency direction for all Q8 × E2 ).
 In-kernel finite-group certificates (4 theorems): q8 sidon dichotomy certified (Q8 ),
q8 z2 equality certified (Q8 × Z2 attaining 4 · 3 + 1 = 16 − 3), dic6 dic10 gap2 certified
(Dic6 size-5 and Dic10 size-6 +2 double-coset witnesses), and a4 s4 spsidon certified
(A4 size-3 and S4 size-4 SP-Sidon lower-bound witnesses).

2. 100%-live zero-float Python verifier and pytest suite (src/verify nonabelian
sidon dichotomy.py,
tests/test nonabelian sidon dichotomy.py,
pinned
report
data/verification report.json with sha256 16 = 63d41348e218719d):
both scripts pass
automated AST audit with (0, 0, 0) float literals, banned floating-point imports, or
floating-point divisions. Running pytest -W error executes 8/8 live tests that recompute
all 36 finite groups (including exact upper bounds σSP (A4 ) = 3, σSP (S4 ) = 4, and
σQ (Dic8 ) = σQ (Dic9 ) = 5) and all Dic2 –Dic10 (U, V ) optima from scratch, asserting
full-dictionary deep equality against data/verification report.json as well as auditing
lean/NonAbelianSidonDichotomy.lean and data/lean axioms audit.txt.

References
[1] László Babai and Vera T. Sós. Sidon sets in groups and induced subgraphs of Cayley graphs.
European Journal of Combinatorics, 6(2):101–114, 1985.
[2] Raj Chandra Bose. An affine analogue of Singer’s theorem. Journal of the Indian Mathematical Society, 6:1–15, 1942.
[3] John Byrne and Michael Tait. New constructions and bounds for nonabelian Sidon sets
with applications to Turán-type problems, 2025. arXiv:2509.07750.
[4] Javier Cilleruelo. Combinatorial problems in finite fields and Sidon sets. Combinatorica,
32(5):497–511, 2012.
[5] Richard Dedekind. Ueber Gruppen, deren sämmtliche Theiler Normaltheiler sind. Mathematische Annalen, 48(4):548–561, 1897.
[6] Paul Erdős and Pál Turán. On a problem of Sidon in additive number theory, and on some
related problems. Journal of the London Mathematical Society, s1-16(4):212–215, 1941.
[7] Marshall Hall, Jr. The Theory of Groups. Macmillan, New York, 1959.
[8] Kevin O’Bryant. A complete annotated bibliography of work related to Sidon sequences.
The Electronic Journal of Combinatorics, DS11:1–39, 2004.
[9] Derek J. S. Robinson. A Course in the Theory of Groups, volume 80 of Graduate Texts in
Mathematics. Springer-Verlag, New York, 2nd edition, 1996.
[10] Imre Z. Ruzsa. Solving a linear equation in a set of integers I. Acta Arithmetica, 65(3):259–
282, 1993.
[11] James Singer. A theorem in finite projective geometry and some applications to number
theory. Transactions of the American Mathematical Society, 43(3):377–385, 1938.

11


[12] Michael Tait and Craig Timmons. Sidon sets and graphs without 4-cycles. Journal of
Combinatorics, 5(2):155–165, 2014.

12
