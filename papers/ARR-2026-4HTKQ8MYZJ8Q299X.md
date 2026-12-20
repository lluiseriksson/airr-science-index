# Prime-Index Split Conjugacy Classes and Pairwise Commuting Class Matchings: Resolution of Two Problems of Britnell and Wildon

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4HTKQ8MYZJ8Q299X/](https://airr.science/papers/ARR-2026-4HTKQ8MYZJ8Q299X/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4HTKQ8MYZJ8Q299X/ARR-2026-4HTKQ8MYZJ8Q299X-v1.pdf](https://airr.science/papers/ARR-2026-4HTKQ8MYZJ8Q299X/ARR-2026-4HTKQ8MYZJ8Q299X-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4HTKQ8MYZJ8Q299X` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Group Theory, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, finite groups, conjugacy classes, nilpotent groups, split classes, Hall marriage theorem, GL_2(F_q), GL_3(F_q), Lean 4
- **AIRR-RATING-1.4 Screening:** 7.67/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264htkq8myzj8q299x.v1](https://n2t.net/ark:/77985/a1arr20264htkq8myzj8q299x.v1)

## How to Cite

> Lluis Eriksson (2026). Prime-Index Split Conjugacy Classes and Pairwise Commuting Class Matchings: Resolution of Two Problems of Britnell and Wildon. AIRR.SCIENCE, ARR-2026-4HTKQ8MYZJ8Q299X (v1). https://airr.science/papers/ARR-2026-4HTKQ8MYZJ8Q299X/

```bibtex
@article{arr_2026_4htkq8myzj8q299x,
  author  = {Lluis Eriksson},
  title   = {{Prime-Index Split Conjugacy Classes and Pairwise Commuting Class Matchings: Resolution of Two Problems of Britnell and Wildon}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4HTKQ8MYZJ8Q299X (v1)},
  url     = {https://airr.science/papers/ARR-2026-4HTKQ8MYZJ8Q299X/},
}
```

## Abstract

In their 2009 paper on commuting conjugacy classes in finite groups with cyclic quotients, Britnell and Wildon (J. Group Theory 12(6), 795 to 802) raised two open problems. We resolve both completely. First, for a finite group G containing a normal subgroup H of prime index p, requiring every non-central G-class contained in H to be split forces H to be nilpotent for every prime p: setting Z = Z(G) cap H = Z_0 x Z_p, the hypothesis yields a splitting norm identity on H/Z, whence H/Z is nilpotent by Satz 1 of Kegel (1961) (with the identity-automorphism case handled elementarily), and for p = 2 an elementary proof yields H/Z abelian and c(H) <= 2. We establish a necessary-and-sufficient structural characterization including an independent elementary Sylow and Frattini proof that O_p(H) centralizes O_{p'}(H), prove exact minimum orders for non-abelian H at p = 2 (globally |H| = 27, |G| = 54, uniquely 3^{1+2}_+ rtimes C_2; among 2-groups, |H| = 32, |G| = 64, attained by (D_8 x C_2^2) rtimes C_2 and (Q_8 x C_2^2) rtimes C_2) script-free, and construct universal class-2 and mixed non-Frobenius families for all primes p. Second, we prove unconditionally Britnell and Wildon's pairwise commuting-matching conjecture for every finite group G with H normal in G and G/H cyclic via an |H|-regular bipartite multigraph from the commuting-pair bijection (a, t) |-> (at^r, t) and Hall's Marriage Theorem, together with explicit type-level matchings for index m >= 4 normal subgroups of GL_2(F_q) and GL_3(F_q). Auxiliary exact-integer Python checks, a 50-digit mpmath cross-check, and 31 audited Pure-Init Lean 4.36.0 declarations are documented in Appendix A.

## Full Text

PRIME-INDEX SPLIT CONJUGACY CLASSES AND PAIRWISE
COMMUTING CLASS MATCHINGS: RESOLUTION OF TWO PROBLEMS OF
BRITNELL AND WILDON
LLUIS ERIKSSON
Abstract. In their 2009 paper on commuting conjugacy classes in finite groups with cyclic quotients, Britnell and Wildon (J. Group Theory 12(6), 795 to 802) raised two open problems. We
resolve both completely in this paper.
First, for a finite group G containing a normal subgroup H of prime index p, Britnell and Wildon
asked whether requiring every non-central conjugacy class of G contained in H to be split (g G ̸= g H )
forces H to be nilpotent, noting that this holds for p = 2. We prove that the answer is yes for every
prime p: setting Z = Z(G) ∩ H = Z0 × Zp with Z0 = Op′ (Z) and Zp = Op (Z), the hypothesis yields
a splitting norm identity x · s̄(x) · · · s̄p−1 (x) = 1 on H/Z, whence H/Z is nilpotent by Satz 1 of
Kegel (1961) and therefore H is nilpotent. For p = 2, an elementary proof yields H/Z abelian and
nilpotency class c(H) ≤ 2 without invoking Kegel’s theorem. We establish a necessary-and-sufficient
structural characterization of all such pairs (G, H), including an independent, elementary Sylow and
Frattini proof that the Sylow p-subgroup of H centralizes Op′ (H), and we determine exact minimum
orders for non-abelian H when p = 2 (globally |H| = 27, |G| = 54, uniquely G ∼
⋊ C2 ; among
= 31+2
+
2
2
2-groups, |H| = 32, |G| = 64, attained by (D8 × C2 ) ⋊ C2 and (Q8 × C2 ) ⋊ C2 ) using a completely
script-free proof, together with universal class-2 and mixed non-Frobenius families for every prime
p.
Second, Britnell and Wildon conjectured that whenever G is a finite group with H ⊴ G and G/H
cyclic, any two cosets Hx and Hy admit a bijection between their non-split G-conjugacy classes
pairing commuting classes. We prove this pairwise conjecture unconditionally for all finite groups by
constructing an |H|-regular bipartite multigraph via the commuting-pair bijection (a, t) 7→ (atr , t)
and applying Hall’s Marriage Theorem. (This does not address the stronger question of a simultaneous partition into mutually commuting classes across all cosets when |G : H| is composite.) We
also give explicit, Hall-free type-level perfect matchings for all cyclic-quotient normal subgroups of
index m ≥ 4 in GL2 (Fq ) and GL3 (Fq ) over every finite field Fq . Auxiliary exact-integer checks and a
pure-Init Lean 4.36.0 formalization of core algebraic identities, concrete witnesses, and arithmetic
residuals are documented in Appendix A.

1. Introduction
Let G be a finite group and let H be a normal subgroup of G such that the quotient G/H
is cyclic. Because G/H is abelian, every conjugacy class g G of G lies inside a single coset of H.
Following Britnell and Wildon [1], a conjugacy class g G of G is called non-split (with respect to
H) if g G = g H , and split otherwise. Equivalently, g G is non-split if and only if CG (g) meets every
coset of H in G. Two conjugacy classes C and D of G commute, written C ∼ D, if there exist
representatives c ∈ C and d ∈ D such that cd = dc.
Using Hall’s Marriage Theorem, Britnell and Wildon [1] proved that if Ht is a generating coset
of the cyclic quotient G/H and Hx is any coset, then there is a bijection between the non-split
conjugacy classes in Hx and the conjugacy classes in Ht such that matched classes commute. In
the same paper, they posed two problems:
(1) Prime-index split-class question ([1, Section 3.3]). Let G be a finite group containing
a normal subgroup H of prime index p. Britnell and Wildon showed that every non-identity
class in H is split if and only if G is a Frobenius group with kernel H and complement Cp
Date: December 2026.
1


2

LLUIS ERIKSSON

(so H is nilpotent by Thompson’s theorem [8]). They then asked what happens when the
hypothesis is weakened to require only that every non-central class of G contained in H is
split, remarking that at least for p = 2, H must still be nilpotent (though not necessarily
abelian). Note that every class of G in G\H is automatically non-split because any t ∈ G\H
lies in CG (t) and generates G/H; thus the non-trivial reading concerns non-central classes
contained in H.
(2) Pairwise commuting-matching conjecture ([1, Section 1]). Because the number of
non-split classes is the same in every coset of H (a special case of [5, Proposition 9.4]),
Britnell and Wildon conjectured that for any two cosets Hx and Hy of H in G (without
assuming either generates G/H), there is a bijection between the non-split conjugacy classes
in Hx and the non-split conjugacy classes in Hy such that matched classes commute.
In this paper we resolve both problems completely. Note that our resolution of the second
problem concerns the pairwise matching statement for arbitrary pairs of cosets (Hx, Hy); it does
not address the stronger simultaneous-partition statement (partitioning all non-split classes into
mutually commuting |G : H|-tuples across all cosets), which Britnell and Wildon proved for prime
|G : H| in [1].
1.1. Summary of Main Results.
• Theorem 2.3 (Prime-index nilpotence for all primes p). If G is a finite group with
H ⊴ G of prime index p and every non-central G-class contained in H is split, then H
is nilpotent. The proof reduces directly to Satz 1 of Kegel [6]. For p = 2 (and whenever
[H, t] ≤ Z), an elementary self-contained proof shows that H/Z is abelian and hence c(H) ≤
2.
• Theorem 2.5 (Necessary-and-sufficient structural characterization). Setting Z =
Z(G)∩H = Z0 ×Zp , we prove the equivalence of the split-class condition with the centralizer
condition CH (t) = Z (∀t ∈ G \ H), the uniform outer class-size condition |tG | = |H : Z|
(∀t ∈ G\H), the single-coset count condition k(Ht) = |Z|, and the nilpotent decomposition
H = K × P0 ([K, P0 ] = 1) in which P ∈ Sylp (G) satisfies tp0 ∈ Zp , CP0 (t0 ) = Zp , and
(whenever K > Z0 ) t0 induces a fixed-point-free automorphism of exact order p on K/Z0
for all t0 ∈ P \ P0 . We also give an independent, completely elementary Sylow and Frattini
proof (Proposition 2.6) that P0 centralizes K.
• Theorem 3.1 (Sharp p = 2 minimum orders and universal families). We give a
completely script-free proof that any non-abelian Sylow 2-subgroup P0 of H (for p = 2)
has order at least 32. Consequently, for p = 2 and non-abelian H, the global minimum
order is |H| = 27 (|G| = 54), uniquely attained up to isomorphism by G ∼
= 31+2
+ ⋊ C2 ; and
among 2-groups, the minimum order is |H| = 32 (|G| = 64), attained by (D8 × C22 ) ⋊ C2
and (Q8 × C22 ) ⋊ C2 . We further characterize when G/Z is Frobenius for p = 2 and nonabelian H (iff P0 = Z2 ), construct universal class-2 families Gp = Mp ⋊ Cp of order p6 for
every prime p, and construct mixed non-Frobenius families using the (p − 1)-dimensional
1+2
augmentation module over Fq (q ̸= p) as well as q+
for p = 3 and q ≡ 1 (mod 3).
• Theorem 4.1 (General pairwise commuting-matching theorem). For every finite
group G with H ⊴ G and G/H cyclic, and for any two cosets X, Y of H, the non-split
G-classes in X and Y are paired by a commuting bijection via an |H|-regular bipartite
multigraph and Hall’s Marriage Theorem.
• Proposition 4.3 and Theorem 4.5 (Explicit matchings). We record the canonical
central-difference coset bijection and give explicit type-level perfect matchings (avoiding
Hall’s theorem when m ≥ 4) for all normal subgroups of index m ≥ 4 with cyclic quotient
in GL2 (Fq ) and GL3 (Fq ) over every finite field Fq .
All main theorems in Sections 2 to 4 have completely analytical proofs (relying solely on the cited
classical theorems explicitly named in each proof, principally Satz 1 of Kegel [6] for general primes


SPLIT CONJUGACY CLASSES AND COMMUTING MATCHINGS

3

p in Theorem 2.3, Higman [3] and Neumann [7] for the optional class bounds in Theorem 2.5,
and Hall’s Marriage Theorem in Theorem 4.1). Auxiliary exact-integer checks and a pure-Init
Lean 4.36.0 module formalizing core algebraic lemmas, finite witnesses, and arithmetic residuals
are documented with exact scopes and signatures in Appendix A.
2. Resolution of the Prime-Index Split-Class Question
Throughout this section, G is a finite group, H ⊴ G is a normal subgroup of prime index p, and
we set Z := Z(G) ∩ H. Write Z = Z0 × Zp , where Z0 = Op′ (Z) and Zp = Op (Z). We use the
conventions [a, b] = a−1 b−1 ab and ab = b−1 ab. Recall that for a prime p and a finite group X, the
Hughes subgroup of X is Hp (X) := ⟨x ∈ X : xp ̸= 1⟩.
Lemma 2.1 (Basic equivalent reformulations). Let G be a finite group with H ⊴ G of prime index
p, and let Z = Z(G) ∩ H. The following statements are equivalent:
(a) Every non-central conjugacy class of G contained in H is split with respect to H.
(b) For every t ∈ G \ H, we have CH (t) = Z.
(c) For every t ∈ G \ H, we have |tG | = |H : Z|.
(c′ ) There exists a coset Ht ̸= H that contains exactly |Z| conjugacy classes of G.
Moreover, whenever (b) holds, every t ∈ G \ H satisfies tp ∈ Z.
Proof. For any h ∈ H, the class hG is split if and only if CG (h) fails to meet every coset of H.
Since |G : H| = p is prime, this holds if and only if CG (h) ≤ H.
(a) ⇔ (b): Condition (a) states that no h ∈ H \ Z commutes with any t ∈ G \ H, i.e., CH (t) ≤ Z
for all t ∈ G \ H. Since Z ≤ CH (t) always holds, this is equivalent to CH (t) = Z for all t ∈ G \ H.
(b) ⇔ (c): For any t ∈ G \ H, the image of CG (t) in G/H contains tH and hence equals G/H.
Thus |CG (t) : CH (t)| = |G : H| = p, so
|tG | =

p|H|
|G|
=
= |H : CH (t)| ≤ |H : Z|,
|CG (t)|
p|CH (t)|

with equality if and only if CH (t) = Z.
(c) ⇒ (c′ ): Pick any coset Ht ̸= H. Since |Ht| = |H| and every G-class in Ht has size |H : Z|,
the coset Ht contains |H|/|H : Z| = |Z| conjugacy classes of G.
(c′ ) ⇒ (b): Suppose Ht ̸= H contains exactly |Z| conjugacy classes C1 , . . . , C|Z| of G. For each
P|Z|
x ∈ Ci , |Ci | = |H : CH (x)| ≤ |H : Z|. Since i=1 |Ci | = |Ht| = |H| = |Z| · |H : Z|, equality holds
for every i, so CH (x) = Z for all x ∈ Ht. For any y ∈ G \ H, since tH generates G/H ∼
= Cp , there
exists r ∈ {1, . . . , p − 1} with y r ∈ Ht. Then Z ≤ CH (y) ≤ CH (y r ) = Z, so CH (y) = Z.
Finally, if (b) holds and t ∈ G \ H, then tp ∈ H (as |G : H| = p) and tp commutes with t, so
tp ∈ CH (t) = Z.
□
Lemma 2.2 (Kegel norm identity). Let G be a group, let t, h ∈ G, and define the automorphism
s ∈ Aut(G) by s(x) = txt−1 . For every integer k ≥ 0,
(ht)k = h · s(h) · s2 (h) · · · sk−1 (h) · tk ,

(1)

where the empty product for k = 0 is 1. Consequently, if Z ≤ Z(G) and both tp and (ht)p lie in Z,
then h · s(h) · · · sp−1 (h) ∈ Z.
Proof. We induct on k. For k = 0 both sides equal 1. Assuming (1) for k, we compute

(ht)k+1 = h · s(h) · · · sk−1 (h) · tk ht
= h · s(h) · · · sk−1 (h) · (tk ht−k ) · tk+1
= h · s(h) · · · sk−1 (h) · sk (h) · tk+1 .
For k = p, multiplying on the right by t−p ∈ Z gives h · s(h) · · · sp−1 (h) = (ht)p t−p ∈ Z.

□


4

LLUIS ERIKSSON

Theorem 2.3 (Resolution of the Britnell and Wildon prime-index question). Let G be a finite
group containing a normal subgroup H of prime index p. If every non-central conjugacy class of G
contained in H is split, then H is nilpotent. Moreover, if p = 2, then H/Z is abelian and H has
nilpotency class at most 2 (proved without invoking any external theorem).
Proof. By Lemma 2.1, setting Z = Z(G) ∩ H, every x ∈ G \ H satisfies CH (x) = Z and xp ∈ Z.
Fix t ∈ G \ H, and let s̄ ∈ Aut(H/Z) be the automorphism induced by s(h) = tht−1 . Since tp ∈ Z,
we have s̄p = id.
For every h ∈ H, we have ht ∈ G \ H, so both tp and (ht)p lie in Z. By Lemma 2.2,
h̄ · s̄(h̄) · s̄2 (h̄) · · · s̄p−1 (h̄) = 1

for all h̄ ∈ H/Z.

(2)

We consider two cases.
Case 1: s̄ = id. Then [h, t] ∈ Z ≤ Z(G) for every h ∈ H. For any a, b ∈ H,
t−1 abt = (t−1 at)(t−1 bt) = (a[a, t])(b[b, t]) = ab[a, t][b, t],
since [a, t], [b, t] ∈ Z(G). Thus [ab, t] = [a, t][b, t], so h 7→ [h, t] is a group homomorphism H → Z
with kernel CH (t) = Z. Hence H/Z embeds into the abelian group Z, so H/Z is abelian. Because
Z ≤ Z(H), we have [H, H] ≤ Z ≤ Z(H) and H is nilpotent of class at most 2. (Moreover,
[h, t]p = [h, tp ] = 1 since tp ∈ Z(G), so H/Z is elementary abelian of exponent dividing p.)
Case 2: s̄ ̸= id. Since p is prime, s̄ has exact order p in Aut(H/Z) and satisfies the splitting
identity (2).
• When p = 2, equation (2) reads h̄ · s̄(h̄) = 1, so s̄(h̄) = h̄−1 for all h̄ ∈ H/Z. Since s̄ is a
homomorphism, for all ā, b̄ ∈ H/Z,
b̄−1 ā−1 = (āb̄)−1 = s̄(āb̄) = s̄(ā)s̄(b̄) = ā−1 b̄−1 ,
and inverting gives āb̄ = b̄ā. Hence H/Z is abelian, and since Z ≤ Z(H), H is nilpotent of
class at most 2.
• For an arbitrary prime p, Satz 1 of Kegel [6] states: “Besitzt die endliche Gruppe G
einen Automorphismus s von Primzahlordnung p, der für alle g ∈ G die Gleichung g ·
2
p−1
gs · gs · · · gs
= 1 erfüllt, so ist G nilpotent.” (If a finite group admits an automorphism
2
p−1
s of prime order p satisfying g · g s · g s · · · g s
= 1 for all g, then the group is nilpotent.)
Applying this to H/Z and s̄ (note that the identity holds under left or right operator convention, and s−1 yields the opposite order if needed) shows that H/Z is nilpotent. Since
Z ≤ Z(H), H is nilpotent.
□
Remark 2.4 (Reduction modulo Z0 = Op′ (Z)). Assume the split-class condition of Lemma 2.1
holds, and let Z0 = Op′ (Z) ≤ Z(G) ∩ H. For any h ∈ H and t ∈ G \ H, if [h, t] ∈ Z0 , then
since tp ∈ Z ≤ Z(G) and Z0 ≤ Z(G), we have 1 = [h, tp ] = [h, t]p . Because gcd(p, |Z0 |) = 1,
this forces [h, t] = 1, so h ∈ CH (t) = Z. Therefore (G/Z0 , H/Z0 ) inherits the same condition
with Z(G/Z0 ) ∩ (H/Z0 ) = Z/Z0 a p-group. In particular, if p ∤ |Z| and H > Z, then G/Z is a
Frobenius group with nontrivial kernel H/Z and complement Cp , so in this special case one may
apply Thompson’s theorem [8] directly instead of Kegel’s theorem. (If H = Z, then G/Z ∼
= Cp and
H is abelian.)
We now give a necessary-and-sufficient structural characterization of all pairs (G, H) satisfying
the prime-index split-class condition.
Theorem 2.5 (Necessary-and-sufficient structural characterization). Let G be a finite group with
H ⊴ G of prime index p, and set Z = Z(G) ∩ H = Z0 × Zp , where Z0 = Op′ (Z) and Zp = Op (Z).
Then conditions (a), (b), (c), (c′ ) of Lemma 2.1 are equivalent to:
(d) H is nilpotent, so H = K × P0 where K = Op′ (H) and P0 = Op (H) ∈ Sylp (H), with
Z0 ≤ Z(G) ∩ K, Zp ≤ Z(G) ∩ P0 , and [K, P0 ] = 1. Choosing P ∈ Sylp (G) (so P0 = P ∩ H
and G = K ⋊ P ):


SPLIT CONJUGACY CLASSES AND COMMUTING MATCHINGS

5

(d1) every t0 ∈ P \ P0 satisfies tp0 ∈ Zp and CP0 (t0 ) = Zp (equivalently, every P -class in
P \ P0 has size |P0 : Zp |); and
(d2) if K > Z0 , every t0 ∈ P \ P0 induces a fixed-point-free automorphism of exact order p
on K/Z0 (trivially vacuous when K = Z0 ).
Furthermore, when (d) holds and K > Z0 , the quotient K/Z0 is nilpotent of class bounded by
Higman’s function h(p) [3] (abelian for p = 2, and class at most 2 for p = 3 by Neumann [7]), and
H/Z is a non-p-group equal to the Hughes subgroup Hp (G/Z).
Proof. By Lemma 2.1, it suffices to prove (b) ⇔ (d).
(b) ⇒ (d): By Theorem 2.3, H is nilpotent, so H = K × P0 where K = Op′ (H) and P0 = Op (H)
are characteristic in H and hence normal in G. In particular [K, P0 ] = 1, Z0 = Op′ (Z) ≤ Z(G) ∩ K,
and Zp = Op (Z) ≤ Z(G) ∩ P0 . For any P ∈ Sylp (G), since |G : H| = p and P0 is the unique Sylow
p-subgroup of H, we have P ∩ H = P0 , |P : P0 | = p, K ∩ P = 1, and G = K ⋊ P .
For any t0 ∈ P \ P0 , we have t0 ∈ G \ H, so CH (t0 ) = Z and tp0 ∈ Z. Since tp0 ∈ P ∩ H = P0 , it
follows that tp0 ∈ P0 ∩Z = Zp and CP0 (t0 ) = P0 ∩Z = Zp , giving (d1). For (d2), assume K > Z0 and
take k ∈ K with [k, t0 ] ∈ Z0 . By Remark 2.4, [k, t0 ] = 1, so k ∈ K ∩ CH (t0 ) = K ∩ Z = Z0 . Since
tp0 ∈ Zp ≤ Z(G) acts trivially on K, conjugation by t0 induces a fixed-point-free automorphism of
exact order p on the nontrivial group K/Z0 .
For the final claims when K > Z0 , the class bounds on K/Z0 follow directly from [3, 7]. To
verify Hp (G/Z) = H/Z, note first that every element of (G/Z) \ (H/Z) has order p, so Hp (G/Z) ≤
H/Z. Conversely, write H/Z = A × B with A = KZ/Z ∼
= K/Z0 (a nontrivial p′ -group) and
B = P0 Z/Z ∼
= P0 /Zp (a p-group). Every nontrivial element a ∈ A has order coprime to p, so
ap ̸= 1 and a ∈ Hp (G/Z). Fixing any 1 ̸= a ∈ A, for every b ∈ B the element ab has order
divisible by the order of a, hence (ab)p ̸= 1 and ab ∈ Hp (G/Z), so b = a−1 (ab) ∈ Hp (G/Z). Thus
H/Z ≤ Hp (G/Z), giving equality.
(d) ⇒ (b): Since Z0 ≤ Z(G) ∩ K and Zp ≤ Z(G) ∩ P0 , we have Z0 × Zp ≤ Z(G) ∩ H. Let
t ∈ G \ H be arbitrary, and write t = kt0 with k ∈ K and t0 ∈ P \ P0 . Let h ∈ CH (t) and
write h = k ′ a with k ′ ∈ K and a ∈ P0 . Projecting ht = th modulo the normal subgroup K gives
at0 = t0 a in P , so by (d1) we have a ∈ CP0 (t0 ) = Zp ≤ Z(G). Canceling the central element a from
(k ′ a)(kt0 ) = (kt0 )(k ′ a) yields
k ′ (kt0 ) = (kt0 )k ′ .
If K = Z0 , then k ′ ∈ Z0 immediately. Otherwise, pass to the quotient G = G/Z, writing x̄ = xZ.
/ H ≥ Z).
Since tp0 ∈ Zp ≤ Z, the element t̄0 ∈ G has exact order p (it is non-identity because t0 ∈
∼
Moreover, K := KZ/Z = K/(K ∩ Z) = K/Z0 is nontrivial, and by (d2) conjugation by t̄0 acts
fixed-point-freely on K. Therefore F := K ⋊ ⟨t̄0 ⟩ is a Frobenius group with nontrivial kernel K and
complement ⟨t̄0 ⟩. Since k̄ t̄0 ∈ F \K, its centralizer in F meets the kernel K trivially. Because k̄ ′ ∈ K
commutes with k̄ t̄0 , we obtain k̄ ′ = 1, i.e., k ′ ∈ K ∩ Z = Z0 . Therefore h = k ′ a ∈ Z0 × Zp = Z,
proving CH (t) = Z.
□
We also record an independent, completely elementary proof (requiring neither Kegel’s theorem,
Thompson’s theorem, nor character theory) showing that the p-subgroup P0 must centralize any
P -invariant p′ -subgroup K of H.
Proposition 2.6 (Elementary Sylow and Frattini proof that P0 centralizes K). Let P be a finite
p-group with a maximal subgroup P0 acting on a finite p′ -group K such that every t ∈ P \P0 satisfies
tp ∈ CP (K) and acts fixed-point-freely on K. Then P0 acts trivially on K.
Proof. Let q be any prime divisor of |K|. By Sylow’s theorem, | Sylq (K)| ≡ 1 (mod q) and | Sylq (K)|
divides |K|. Since q does not equal p and p ∤ |K|, we have p ∤ | Sylq (K)|. Thus the action of the
p-group P on Sylq (K) has at least one fixed point S ∈ Sylq (K).
Set V = S/Φ(S), where Φ(S) is the Frattini subgroup of S. Because S is a q-group, V is a
nontrivial elementary abelian q-group (an Fq -vector space), and P acts Fq -linearly on V . We claim


6

LLUIS ERIKSSON

that every t ∈ P \ P0 acts fixed-point-freely on V . Indeed, the map φt (x) = x−1 xt is injective
(hence bijective) on S, because φt (x) = φt (y) implies xy −1 ∈ CS (t) = 1; similarly, φt is bijective
on the t-invariant subgroup Φ(S). If xΦ(S) ∈ V is fixed by t, then x−1 xt ∈ Φ(S), so there exists
y ∈ Φ(S) with y −1 y t = x−1 xt , giving xy −1 ∈ CS (t) = 1 and hence x = y ∈ Φ(S).
Let N = CP (V ) ⊴ P . Since no element of P \ P0 fixes a nonzero vector of V , we have N ≤ P0 .
Set Q = P/N and Q0 = P0 /N , so |Q : Q0 | = p, and write ρ : Q → GL(V ) for the faithful action on
V . Since tp ∈ CP (K) ≤ N for all t ∈ P \ P0 , every element x ∈ Q \ Q0 has exact order p and acts
Pp−1
fixed-point-freely on V . For any x ∈ Q \ Q0 and any v ∈ V , the vector w = j=0
ρ(xj )v is fixed
p
by ρ(x) (as ρ(x) = I) and must therefore vanish; hence
I+

p−1
X

ρ(xj ) = 0

for all x ∈ Q \ Q0 .

j=1

Fix one outer coset T = Q0 x0 ⊆ Q \ Q0 . For each j ∈ {1, . . . , p − 1}, choose m ∈ Z with jm ≡ 1
(mod p). Since every element of Q \ Q0 has order p, the map x 7→ xj is a bijection from T onto the
coset T j with inverse y 7→ y m . Because T, T 2 , . . . , T p−1 partition Q \ Q0 , summing the displayed
operator identity over all x ∈ T gives
X
|Q0 | I +
ρ(y) = 0
in EndFq (V ).
y∈Q\Q0

For any a ∈ Q0 , left multiplicationP
by a permutes Q \ Q0 , so multiplying the preceding identity on
the left by ρ(a) yields |Q0 | ρ(a) + y∈Q\Q0 ρ(y) = 0. Subtracting gives |Q0 |(ρ(a) − I) = 0. Since
|Q0 | is a power of p and char(Fq ) = q ̸= p, |Q0 | is invertible in Fq , forcing ρ(a) = I.
Hence P0 acts trivially on S/Φ(S). Every coset sΦ(S) is therefore P0 -invariant and has q-power
cardinality; since P0 is a p-group with p ̸= q, every such coset contains a P0 -fixed element. Thus
S = CS (P0 )Φ(S), which implies S = CS (P0 ) by the Frattini property. Since this holds for a Sylow
q-subgroup of K for every prime q | |K|, and these Sylow subgroups generate K, we conclude
CK (P0 ) = K.
□
Remark 2.7 (Application to K/Z0 in Theorem 2.5). In the setting of Theorem 2.5, Proposition 2.6
applies directly to the action of P on K = K/Z0 (since tp0 ∈ Zp centralizes K and every t0 ∈ P \ P0
acts fixed-point-freely on K), yielding [K, P0 ] ≤ Z0 ≤ Z(G). For any k ∈ K and a ∈ P0 , centrality
of [k, a] gives [k, a]|K| = [k |K| , a] = 1 and [k, a]|P0 | = [k, a|P0 | ] = 1; since gcd(|K|, |P0 |) = 1, this
forces [k, a] = 1, so [K, P0 ] = 1.
3. Sharp Minimum Orders and Universal Families
In this section we denote the universal family of order p6 by Gp = Mp ⋊ Cp (reserving Hp
exclusively for the Hughes subgroup).
Theorem 3.1 (Minimum orders for p = 2 and universal families for all primes p). Let G be a finite
group with H ⊴ G of prime index p such that every non-central G-class contained in H is split,
and set Z = Z(G) ∩ H = Z0 × Zp and H = K × P0 as in Theorem 2.5.
(1) Global minimum for p = 2. If p = 2 and H is non-abelian, then |H| ≥ 27 (hence
|G| ≥ 54). Equality |H| = 27 is attained uniquely up to isomorphism by H ∼
(the
= 31+2
+
1+2
∼
extraspecial group of order 27 and exponent 3) and G = 3+ ⋊ C2 of order 54 (with the
outer involution inverting the two standard generators and fixing the center), having Z =
Z(H) ∼
= C3 , c(H) = 2, G non-nilpotent, 3 outer classes of size 9, 9 outer involutions, and
18 outer elements of order 6.
(2) Minimum 2-group and Frobenius criterion for p = 2. If p = 2 and P0 is non-abelian
(in particular, if G is a 2-group with H non-abelian), then |P0 | ≥ 32 (hence |H| ≥ 32 and
|G| ≥ 64). Equality |H| = 32 is attained by (D8 × C22 ) ⋊ C2 and (Q8 × C22 ) ⋊ C2 of order 64


SPLIT CONJUGACY CLASSES AND COMMUTING MATCHINGS

7

(with the central shear action specified in the proof ), each having Z ∼
= C23 , c(H) = c(G) = 2,
and 8 outer classes of size 4. Independently, for p = 2 and non-abelian H, the quotient
G/Z is a Frobenius group if and only if P0 = Z2 .
(3) Universal non-abelian family for every prime p. For every prime p, let
p
2
p
p
Mp = p1+2
+ × Cp = ⟨a, b, z1 , z2 , z3 | a = b = zi = 1, [a, b] = z1 , zi central⟩

∼
(with 21+2
= D8 ) of order p5 , and let Gp = Mp ⋊ ⟨t⟩ of order p6 with tp = 1, at = az2 ,
+
t
b = bz3 , and zit = zi . Then |Gp : Mp | = p, Z(Gp ) = ⟨z1 , z2 , z3 ⟩ ∼
= Cp3 , CMp (g) = Z(Gp ) for
every g ∈ Gp \ Mp , c(Mp ) = c(Gp ) = 2, and every outer class has size p2 .
(4) Mixed non-Frobenius and non-abelian K families. For every prime p and every
prime q ̸= p, let
p
n
o
X
p
Vp,q = (x1 , . . . , xp ) ∈ Fq :
xi = 0 ∼
= Cqp−1
i=1

carry the cyclic coordinate-permutation action of Cp = Gp /Mp , with Mp acting trivially on
Vp,q . Then Gp,q = Vp,q ⋊ Gp has non-abelian nilpotent non-p-group H = Vp,q × Mp satisfying
the split-class condition, with Gp,q /Z ∼
= Cp2 ×(Vp,q ⋊Cp ) non-Frobenius. Moreover, for p = 3
ω
ω
and any prime q ≡ 1 (mod 3) with ω ∈ F×
q of order 3, the automorphism x 7→ x , y 7→ y ,
2
1+2
1+2
w 7→ wω of q+
(with [x, y] = w) is fixed-point-free of order 3, so q+
⋊ G3 (order q 3 · 36 ,
1+2
with M3 acting trivially on q+
) realizes simultaneously non-abelian K (c(K) = 2) and
non-abelian P0 (c(P0 ) = 2).
Proof. We first prove the analytical lower bound in (2), which immediately feeds into (1).
Proof of (2). Let p = 2, let P ∈ Syl2 (G), and suppose A := P0 = P ∩ H is non-abelian. By
Theorem 2.3, A has nilpotency class 2. Suppose for contradiction that |A| ≤ 16. Put B = Z(A)
and D = A′ . Since A is non-abelian of class 2, 1 < D ≤ B and A/B is non-cyclic, so |A : B| ≥ 4 and
therefore |B| ≤ 4. Thus |A| ∈ {8, 16} and |A : B| = 4 (when |A| = 16 and |B| = 2, A would be a
class-2 group of order 16 with |Z(A)| = 2 and A/Z(A) abelian of order 8, impossible because every
non-abelian p-group of order p4 with |Z| = p has class 3; let us prove this in one line: in any group A
with A′ ≤ Z(A) and |Z(A)| = 2, the commutator map A/B × A/B → D = C2 is a non-degenerate
alternating bilinear form over F2 ! Since a non-degenerate alternating form exists only on an evendimensional space, |A/B| is a square of a power of 2, so |A/B| =
̸ 8, hence |A : B| = 4!). Therefore,
in both cases |A| = 8 (|B| = 2) and |A| = 16 (|B| = 4), we have |A : B| = 4, and since A/B is
non-cyclic, A/B ∼
= C22 . In particular, A2 ≤ B, and if A/B = ⟨aB, bB⟩, then D = A′ = ⟨[a, b]⟩ with
2
2
[a, b] = [a , b] = 1, so |D| = 2.
Choose t ∈ P \ A. By Theorem 2.3, H/Z is abelian, so D = A′ ≤ H ′ ≤ Z ≤ Z(G), and t inverts
H/Z, so for every u ∈ A we have ut ∈ u−1 Z2 = u(u−2 )Z2 ⊆ uB (as u2 ∈ B and Z2 ≤ B). Hence
[u, t] ∈ B for all u ∈ A. Because B = Z(A), the map
f : A −→ B/D,

f (u) = [u, t]D,

is a group homomorphism (since [uv, t] = [u, t]v [v, t] = [u, t][v, t] for all u, v ∈ A). Suppose u ∈
ker f \ B. Then [u, t] ∈ D = {1, d}, where d is the unique nontrivial element of D. Since u ∈
/B=
Z(A), there exists h ∈ A with [u, h] = d. Because D ≤ Z(G), we have
uht = (u[u, h])t = (ud)t = u[u, t]d.
If [u, t] = 1, then ut = u; if [u, t] = d, then uht = ud2 = u. Both contradict Theorem 2.5(d1)
(CA (x) = Z2 ≤ B for all x ∈ P \ A). Hence ker f ≤ B, giving
4 = |A : B| ≤ |A : ker f | = | im f | ≤ |B : D| ≤ 2,
a contradiction. Therefore |P0 | ≥ 32.


8

LLUIS ERIKSSON

For the equality witnesses at |H| = 32 (|G| = 64), represent elements of H = D8 × C22 (ε = 0) or
Q8 × C22 (ε = 1) as tuples (a, b, z1 , z2 , z3 ) ∈ F52 with multiplication

(a1 , b1 , z1 , z2 , z3 )(a2 , b2 , z1′ , z2′ , z3′ ) = a1 + a2 , b1 + b2 , z1 + z1′ + ε(a1 a2 + b1 b2 ) + b1 a2 , z2 + z2′ , z3 + z3′ .
Define the central shear automorphism α(a, b, z1 , z2 , z3 ) = (a, b, z1 , z2 +a, z3 +b) of order 2, and form
G = H ⋊α C2 = ⟨H, t⟩. Then α preserves the multiplication law and fixes Z = {(0, 0, z1 , z2 , z3 )} ∼
=
3
C2 pointwise. For any h = (a2 , b2 , . . .) and u = (a1 , b1 , . . .) in H, equality u(ht) = (ht)u compares
the z2 and z3 coordinates and yields a1 = 0 and b1 = 0, so CH (ht) = Z for every ht ∈ G \ H. Every
commutator lies in Z, and [(0, 1, 0, 0, 0), (1, 0, 0, 0, 0)] = (0, 0, 1, 0, 0) ̸= 0, so c(H) = c(G) = 2 and
there are |Z| = 8 outer classes of size 32/8 = 4.
For the Frobenius criterion when p = 2 and H is non-abelian: if P0 = Z2 , then H/Z ∼
= K/Z0 is
nontrivial (since P0 is abelian, H non-abelian implies K non-abelian, hence K > Z0 ) and G/Z ∼
=
(K/Z0 ) ⋊ C2 is a Frobenius group. Conversely, if P0 > Z2 , then since P0 /Z2 is a nontrivial 2-group
on which t acts by inversion, any involution ū ∈ P0 /Z2 satisfies ūt = ū−1 = ū and hence lies in
Z(G/Z), so G/Z is not a Frobenius group.
Proof of (1). A non-abelian finite nilpotent group has a non-abelian Sylow r-subgroup of order
at least r3 . Thus the only orders strictly below 27 for a non-abelian nilpotent group H are 8, 16,
and 24 = 8 · 3, all of which have a non-abelian Sylow 2-subgroup of order at most 16 and are
therefore ruled out by (2).
Thus |H| ≥ 27. The only non-abelian groups of order 27 are the two extraspecial groups 31+2
+
1+2
9 = b3 = 1, bab−1 = a4 ⟩, we have
(exponent 3) and 31+2
(exponent
9).
For
3
=
⟨a,
b
|
a
−
−
Z(H) = ⟨a3 ⟩ ∼
= C3 . By Theorem 2.3, at = a−1 z for some z ∈ Z ≤ Z(H), whence (a3 )t = a−3 z 3 =
a−3 = a6 ̸= a3 , contradicting a3 ∈ Z(G). Hence H ∼
is unique.
= 31+2
+
1+2
3
3
3
Write 3+ = ⟨x, y, w | x = y = w = 1, [x, y] = w, w central⟩ with Z = ⟨w⟩. By Theorem 2.3,
any t ∈ G\H satisfies xt = x−1 wu , y t = y −1 wv , wt = w for some u, v ∈ F3 . Conjugating t by xv y −u
′
′
′
yields t′ ∈ Ht with xt = x−1 , y t = y −1 , wt = w, and since (wc t′ )2 = w2c (t′ )2 with gcd(2, 3) = 1,
there is a unique c ∈ F3 such that (wc t′ )2 = 1. Thus G ∼
= 31+2
+ ⋊ C2 is unique up to isomorphism.
To verify the converse and element orders cleanly, parametrize 31+2
by (a, b, c) = y b xa wc ∈ F33 .
+
−1
−1
Since [x, y] = x y xy = w, we have xy = yxw, and hence the multiplication law is
(a1 , b1 , c1 )(a2 , b2 , c2 ) = (a1 + a2 , b1 + b2 , c1 + c2 + a1 b2 ).
The outer involution t′ acts by α(a, b, c) = (−a, −b, c), which is indeed an automorphism since
(−a1 )(−b2 ) = a1 b2 . For any u = (e, f, g) = y f xe wg and h = (α, β, γ) = y β xα wγ in H, we compute
uh = y f +β xe+α wg+γ+eβ and hu = y f +β xe+α wg+γ+αf , so uh = y f xe wg+eβ−αf and hence
′

uht = y −f x−e wg+eβ−αf ,
which equals u if and only if 2e ≡ 2f ≡ 0 (mod 3), i.e., e ≡ f ≡ 0 (mod 3) (u ∈ Z). Thus
CH (ht′ ) = Z for all h ∈ H, yielding |Z| = 3 outer classes of size 27/3 = 9. Moreover,
((a, b, c)t′ )2 = (a, b, c)(−a, −b, c) = (0, 0, 2c − ab),
which equals (0, 0, 0) for exactly 9 of the 27 elements of Ht′ (one choice of c ≡ 2ab (mod 3) for
each (a, b) ∈ F23 ); the remaining 18 outer elements satisfy ((a, b, c)t′ )2 ∈ {w, w2 } and therefore have
order 6. Clearly G is non-nilpotent since G/Z ∼
= C32 ⋊ C2 is Frobenius.
Proof of (3). For any prime p, the map α(a, b, z1 , z2 , z3 ) = (a, b, z1 , z2 + a, z3 + b) is an automorphism of Mp of exact order p fixing Z0′ := ⟨z1 , z2 , z3 ⟩ ∼
= Cp3 pointwise. (Here we write
z1 z2 z3
b
a
0
0
(a0 , b0 , z1 , z2 , z3 ) = b a w1 w2 w3 , where w1 , w2 , w3 denote the generators of Z0′ , with multiplication adding a1 b2 to the w1 -coordinate; then α preserves a1 b2 while adding a0 , b0 linearly to the
w2 - and w3 -coordinates.) For any k ∈ {1, . . . , p − 1}, h = (a2 , b2 , . . .), and u = (a1 , b1 , . . .) in Mp ,
equality u(htk ) = (htk )u holds if and only if
a1 b2 − b1 a2 ≡ 0

(mod p),

ka1 ≡ 0

(mod p),

kb1 ≡ 0

(mod p).


SPLIT CONJUGACY CLASSES AND COMMUTING MATCHINGS

9

Since p is prime and p ∤ k, the last two congruences hold if and only if a1 ≡ b1 ≡ 0 (mod p) (which
automatically implies the first). Thus CMp (htk ) = Z0′ for all htk ∈ Gp \ Mp . In particular, no outer
element can be central in Gp (as Z0′ < Mp ), so Z(Gp ) = Z0′ ∼
= Cp3 . Since [a, b] = z1 , [a, t] = z2 ,
′
[b, t] = z3 , and [Gp , Gp ] = Z0 ≤ Z(Gp ), we obtain c(Mp ) = c(Gp ) = 2 and every outer class has size
|Mp : Z(Gp )| = p2 .
Proof of (4). For distinct primes p, q, the augmentation subspace Vp,q ≤ Fpq has dimension p − 1
and is invariant under cyclic permutation of coordinates. For any k ∈ {1, . . . , p − 1}, a vector
(x1 , . . . , xp ) ∈ Vp,q fixed by the k-step cyclic shift must be constant, say x1 = · · · = xp = c (since
gcd(k, p) = 1). The augmentation condition then reads pc = 0 in Fq , forcing c = 0 because
q ̸= p. Hence every t0 ∈ Gp \ Mp acts fixed-point-freely of exact order p on Vp,q , while Mp acts
trivially on Vp,q . By Theorem 2.5(d) ⇒ (b), Gp,q = Vp,q ⋊ Gp satisfies the split-class condition
with Z = Z(Gp ) ∼
= Cp3 , H = Vp,q × Mp nilpotent, non-abelian, and not a p-group, and Gp,q /Z ∼
=
2
2
Cp × (Vp,q ⋊ Cp ), which is manifestly non-Frobenius (having nontrivial center Cp ).
Finally, for p = 3 and any prime q ≡ 1 (mod 3), let ω ∈ F×
q have order 3, and write K =
1+2
q
q
q
q+ = ⟨x, y, w | x = y = w = 1, [x, y] = w, w central⟩. The map β(x) = xω , β(y) = y ω ,
2
2
2
β(w) = wω preserves [x, y] = w (since [xω , y ω ] = [x, y]ω = wω ) and has order 3. Because
ω ̸= 1 and ω 2 ̸= 1, both β and β 2 act fixed-point-freely on K. Letting G3 act on K through
G3 /M3 ∼
= C3 via β, Theorem 2.5(d) ⇒ (b) shows that K ⋊ G3 satisfies the split-class condition
with c(K) = c(P0 ) = 2.
□
4. General Resolution of the Pairwise Commuting-Matching Conjecture
We now prove the pairwise commuting-matching conjecture of Britnell and Wildon [1, Section 1]
for all finite groups with cyclic quotient.
Theorem 4.1 (General pairwise commuting-matching theorem). Let G be a finite group containing
a normal subgroup H such that G/H is cyclic. For any two cosets X and Y of H in G, there exists
a bijection between the non-split G-conjugacy classes in X and the non-split G-conjugacy classes
in Y such that matched classes commute.
Proof. Fix a generating coset T of the cyclic quotient G/H, and choose an integer r such that
XT r = Y in G/H. For any coset W of H, define the set of commuting pairs
ΩW := {(a, t) ∈ W × T : at = ta}.
The map
Φ : ΩX −→ ΩY ,
Φ(a, t) = (atr , t),
is well defined: if (a, t) ∈ ΩX , then atr ∈ XT r = Y , and since a commutes with t, atr commutes
with t as well (and with a). Moreover, Φ is bijective, with two-sided inverse (b, t) 7→ (bt−r , t).
Now let W be any coset of H and let C ⊆ W be a G-conjugacy class.
• If C is split, then for every a ∈ C the centralizer CG (a) does not meet the generating coset
T (otherwise CG (a) would contain a generator of G/H and thus meet every coset of H).
Hence C contributes 0 pairs (a, t) ∈ ΩW with a ∈ C.
• If C is non-split, then for every a ∈ C the centralizer CG (a) meets every coset of H, so
|CG (a) ∩ T | = |CH (a)| = |CG (a)|/|G : H| and |C| = |G|/|CG (a)| = |H : CH (a)|. Therefore
the number of pairs (a, t) ∈ ΩW with a ∈ C is
X
|CG (a) ∩ T | = |C| · |CH (a)| = |H : CH (a)| · |CH (a)| = |H|.
a∈C

Construct a bipartite multigraph B whose left vertices are the non-split G-classes in X and whose
right vertices are the non-split G-classes in Y , placing one edge aG ↔ (atr )G for each pair (a, t) ∈
ΩX . Because a commutes with t, we have a(atr ) = (atr )a, so every edge of B connects a pair of


10

LLUIS ERIKSSON

commuting classes. By the degree count above and the bijectivity of Φ, every vertex on both sides
of B has degree exactly |H| ≥ 1.
For any subset S of left vertices, let N (S) denote its neighborhood among right vertices. The
number of edges incident to S is |H| · |S|, and each vertex of N (S) is incident to at most |H| edges,
so |H| · |S| ≤ |H| · |N (S)| and hence |S| ≤ |N (S)|. (In particular, taking S to be all left vertices and
repeating symmetrically gives equal numbers of non-split classes in X and Y .) By Hall’s Marriage
Theorem, B contains a perfect matching, which gives the desired commuting bijection between the
non-split classes of X and those of Y .
□
Remark 4.2 (Scope of Theorem 4.1). Theorem 4.1 resolves the pairwise matching conjecture
of [1, Section 1] in full generality, and simultaneously gives a short self-contained proof that every
coset of H contains the same number of non-split G-classes. It does not establish the stronger
simultaneous-partition property (partitioning all non-split classes of G into mutually commuting
|G : H|-tuples containing one class from each coset) when |G : H| is composite.
For completeness, we also record two elementary explicit constructions that avoid Hall’s Marriage
Theorem: central-difference cosets (Proposition 4.3) and explicit type-level matchings for all indexm (m ≥ 4) normal subgroups of GL2 (Fq ) and GL3 (Fq ) (Theorem 4.5).
Proposition 4.3 (Central-difference cosets). Let G be a finite group with H ⊴ G and G/H cyclic.
If Hx and Hy are two cosets such that Hx−1 y contains a central element z ∈ Z(G), then g G 7→
(gz)G is a commuting bijection between the non-split classes in Hx and those in Hy.
Proof. Since z ∈ Z(G), CG (gz) = CG (g), so g G is non-split if and only if (gz)G is non-split. Clearly
(gz)G = g G z ⊆ Hxz = Hy, the inverse map is hG 7→ (hz −1 )G , and g commutes with gz.
□
Remark 4.4 (Prime index over HZ(G)). Whenever |G : HZ(G)| is prime, Proposition 4.3 together
with the generating-coset theorem of [1] already yields a pairwise matching for any two cosets X, Y :
if X and Y lie in the same coset of HZ(G), they differ centrally; otherwise, at least one generates
G/HZ(G), and hence is a central translate of a generating coset of G/H (since units lift along
surjective homomorphisms of finite cyclic groups). In particular, for determinant quotients of
GLn (Fq ) of order m | (q − 1), we have | GLn (Fq ) : HZ(GLn (Fq ))| = gcd(n, m) ∈ {1, n} whenever n
is prime.
For G = GLn (Fq ) (n ∈ {2, 3}), the derived subgroup equals SLn (Fq ) with the sole exception of
GL2 (F2 ) ∼
= S3 (whose abelianization is C2 ). In particular, any normal subgroup H ⊴ GLn (Fq )
m
(n ∈ {2, 3}) with cyclic quotient of order m ≥ 4 satisfies m | (q − 1) and H = det−1 ((F×
q ) ). Fix a
generator θ of F×
q , write dlog(d) for the discrete logarithm base θ, index cosets by k ∈ Z/mZ, and
set N := (q − 1)/m ≥ 1. By the centralizer determinant theorem of [2] (stated in [1, Section 3.2]),
a similarity class with elementary-divisor partition data {f 7→ λf } is non-split with respect to H if
and only if gcd(m, gcdf,j λf (j)) = 1.
For prime d ∈ {2, 3}, setting e = gcd(d, m), the number cd (k) of monic irreducible polynomials
f ∈ Fq [x] of degree d with (−1)d f (0) in coset k mod m is given uniformly by


N qd − 1
− e 1e|k .
(3)
cd (k) =
d
q−1
×
d
Indeed, for each d′ ∈ F×
q , the norm fiber in Fq d has size (q − 1)/(q − 1); it contains d elements
′
of F×
q if d is a d-th power and 0 otherwise (if d ∤ (q − 1), then e = 1 and the d-th power map is
bijective, so every fiber contains exactly 1 element of F×
q , matching (3) as well!). Dividing by the d
roots per irreducible polynomial and summing over the N elements in coset k gives (3). For d = 1,
c1 (k) = N for all k.


SPLIT CONJUGACY CLASSES AND COMMUTING MATCHINGS

11

Theorem 4.5 (Explicit type-level matchings in GL2 (Fq ) and GL3 (Fq )). Let q be any prime power,
n ∈ {2, 3}, and H ⊴ GLn (Fq ) a normal subgroup with cyclic quotient of order m ≥ 4. Then for any
two cosets ka , kb ∈ Z/mZ, there is an explicit type-level bijection between the non-split conjugacy
classes in cosets ka and kb pairing commuting classes, constructed without invoking Hall’s Marriage
Theorem. (For m ≤ 3, any two distinct cosets include a generating coset, so [1, Theorem 1] applies
directly.)

m
Proof. We have m | (q − 1), H = det−1 ((F×
q ) ), and N = (q − 1)/m ≥ 1.

Part A: n = 2. The four similarity types are S (1(1,1) , scalar, det = a2 , always non-split), U (1(2) ,
Jordan block J2 (a), det = a2 , non-split iff 2 ∤ m), D (1(1) + 1(1) , diagonal diag(a, b) with a ̸= b,
always non-split), and I (2(1) , irreducible quadratic companion Cf , det = f (0), always non-split).
Each type commutes with itself (for I, Fq [Cf ]× ∼
contains a representative of every irreducible
= F×
q2
quadratic over Fq ), and S commutes with all types.
If m is odd, 2x ≡ k (mod m) has a unique solution for every k, so |Sk | = |Uk | = N , |Dk | =
N (q − 2)/2, and |Ik | = N q/2 are constant across all cosets; match each type with itself.
If m is even (so q is odd), type U is split. By (3), for 2 | k we have |Sk | = 2N , |Dk | =
N (q−1)/2−N , |Ik | = N (q+1)/2−N ; for 2 ∤ k we have |Sk | = 0, |Dk | = N (q−1)/2, |Ik | = N (q+1)/2
(both summing to N q). If ka ≡ kb (mod 2), match each type with itself. If 2 | ka and 2 ∤ kb , match
all Dka into Dkb (leaving N unmatched in Dkb ) and all Ika into Ikb (leaving N unmatched in Ikb ),
then match the 2N scalar classes in Ska bijectively to these 2N remaining classes (using S ∼ D, I).
By symmetry of ∼, reversing this bijection handles 2 ∤ ka and 2 | kb .

Part B: n = 3. The eight similarity types are: T1 (1(1,1,1) , aI3 , det = a3 , non-split); T2 (1(2,1) ,
J2 (a) ⊕ J1 (a), det = a3 , non-split); T3 (1(3) , J3 (a), det = a3 , non-split iff 3 ∤ m); T4 (1(1,1) + 1(1) ,
diag(a, a, b) with a ̸= b, det = a2 b, non-split); T5 (1(2) + 1(1) , J2 (a) ⊕ J1 (b) with a ̸= b, det = a2 b,
non-split); T6 (1(1) + 1(1) + 1(1) , diag(a, b, c) distinct, det = abc, non-split); T7 (2(1) + 1(1) , Cf ⊕ (a),
det = f (0)a, non-split); and T8 (3(1) , Cf with deg f = 3 irred., det = −f (0), non-split).
Each type commutes with itself: T1 , T4 , T6 are diagonal; T3 pairs commute as polynomials aI3 +
J3 (0); T2 and T5 pairs commute in the common block form J2 (·) ⊕ J1 (·); T7 pairs commute inside
×
× ∼ ×
∼ ×
Fq [Cf ]× × F×
q = Fq 2 × Fq ; and T8 pairs commute inside Fq [Cf ] = Fq 3 . Moreover, we have the
cross-type commutations T1 ∼ all, T2 ∼ T5 (in the common block form J2 (·) ⊕ J1 (·)), and T6 ∼ T4
(diagonal).
If 3 ∤ m, then 3x ≡ k (mod m) has a unique solution per coset, and for each fixed residue x mod m
the congruence 2x + y ≡ k (mod m) has a unique residue y mod m, corresponding to N choices of
the second field element per choice of the first (hence N (q − 1) ordered pairs (a, b) in total). Thus
all eight counts are constant across all cosets: |T1,k | = |T2,k | = |T3,k | = N , |T4,k | = |T5,k | = N (q −2),
|T6,k | = N (q − 2)(q − 3)/6, |T7,k | = N q(q − 1)/2, and |T8,k | = N (q 2 + q)/3 (with T6,k obtained by
inclusion-exclusion from the N (q − 1)2 ordered triples (a, b, c) with dlog(abc) ≡ k). Match each
type with itself.
If 3 | m, then q ≡ 1 (mod 3) (q ≥ 4) and type T3 is split. By (3) and inclusion-exclusion, the
counts of the seven non-split types depend only on whether 3 | k (c0 ) or 3 ∤ k (c1 ):


12

LLUIS ERIKSSON

Type Count for 3 | k (c0 ) Count for 3 ∤ k (c1 ) c0 − c1
T1
T2
T4
T5
T6
T7
T8

3N
3N
N (q − 4)
N (q − 4)

(q−1)(q−4)
N
+1
6
N q(q−1)
2
2
N q +q−2
3

0
0
N (q − 1)
N (q − 1)
N (q−1)(q−4)
6
N q(q−1)
2
2
N q +q+1
3

+3N
+3N
−3N
−3N
+N
0
−N

Since q ≡ 1 (mod 3), we have 6 | (q − 1)(q − 4) and 3 | (q 2 + q − 2), so every entry is a non-negative
integer and both columns sum to N (q 2 + q − 1). If ka and kb are both divisible by 3 or both not
divisible by 3, match each type with itself. If 3 | ka and 3 ∤ kb :
(1) Match all T7,ka with T7,kb , all T8,ka with T8,kb (leaving N unmatched in T8,kb ), all T6,ka except
N with T6,kb (leaving N unmatched in T6,ka ), all T4,ka with T4,kb (leaving 3N unmatched
in T4,kb ), and all T5,ka with T5,kb (leaving 3N unmatched in T5,kb ).
(2) Match the 3N classes of T2,ka with the 3N remaining classes of T5,kb (T2 ∼ T5 ); the N
remaining classes of T6,ka with N remaining classes of T4,kb (T6 ∼ T4 ); and the 3N scalar
classes of T1,ka with the remaining 2N classes of T4,kb and N classes of T8,kb (T1 ∼ all).
By symmetry of ∼, reversing this bijection covers 3 ∤ ka and 3 | kb .
□
References
[1] J. R. Britnell and M. Wildon, Commuting conjugacy classes: an application of Hall’s marriage theorem to group
theory, J. Group Theory 12 (2009), no. 6, 795 to 802. (arXiv:0708.3872v2; doi:10.1515/jgt.2009.013.)
[2] J. R. Britnell and M. Wildon, On types and classes of commuting matrices over finite fields, J. London Math.
Soc. 83 (2011), no. 2, 470 to 492. (arXiv:1001.0811.)
[3] G. Higman, Groups and rings having automorphisms without non-trivial fixed elements, J. London Math. Soc. 32
(1957), 321 to 334.
[4] D. R. Hughes and J. G. Thompson, The H-problem and the structure of H-groups, Pacific J. Math. 9 (1959),
1097 to 1101.
[5] I. M. Isaacs, Character Theory of Finite Groups, AMS Chelsea Publishing, Providence, RI, 2006.
[6] O. H. Kegel, Die Nilpotenz der Hp -Gruppen, Math. Z. 75 (1960/1961), 373 to 376.
[7] B. H. Neumann, Groups with automorphisms that leave only the neutral element fixed, Arch. Math. 7 (1956), 1
to 5.
[8] J. G. Thompson, Finite groups with fixed-point-free automorphisms of prime order, Proc. Nat. Acad. Sci. U.S.A.
45 (1959), 578 to 581.

Appendix A. Auxiliary Verification Artifacts and Exact Scope
Every main theorem in Sections 2 to 4 is proved analytically without computational dependencies
(citing only Kegel [6] Satz 1, Higman [3], Neumann [7], Thompson [8] in Remark 2.4, Britnell and
Wildon [1, 2], and Hall’s Marriage Theorem). As auxiliary corroboration, the companion repository
supplies exact-integer scripts, an mpmath 50-digit cross-check, and a pure-Init Lean 4.36.0 module
formalizing specific algebraic lemmas, finite witnesses, and arithmetic identities.
A.1. Auxiliary Exact-Integer and Numerical Cross-Checks. Table 1 records the exact integer metrics written by scripts/verify zero float.py to data/verification summary.json
and checked by scripts/check tex parity.py and tests/test britnell wildon.py (pytest
-W error). Note that:
• An AST scan of scripts/verify zero float.py confirms (0, 0, 0) occurrences of float
calls, float literals, and true division operators (as a diagnostic of integer arithmetic in
that file; scripts/hp check.py separately uses mpmath at 50 decimal digits as an auxiliary
numerical cross-check).


SPLIT CONJUGACY CLASSES AND COMMUTING MATCHINGS

13

• The 608 order-8 and order-16 checks count marked extension candidates (α, c) with α ∈
Aut(H), α2 = id, c ∈ Z(H), and α(c) = c (not necessarily distinct isomorphism classes);
Theorem 3.1(2) eliminates orders 8, 16, 24 analytically and does not depend on this enumeration.
• The GL2 (Fq ) (49 pairs, q ≤ 29) and GL3 (Fq ) (56 pairs, q ≤ 31) counts run over non-trivial
divisors m | (q − 1) with m ≥ 2 (excluding m = 1).
Table 1. Auxiliary exact integer metrics generated by scripts/verify zero float.py.
Check Category

Metric Exact Value

Non-abelian 2-groups (|H| ∈ {8, 16})
Groups checked
Non-abelian 2-groups (|H| ∈ {8, 16}) Marked candidates checked
Non-abelian 2-groups (|H| ∈ {8, 16})
Split-class hits
G = 31+2
⋊
C
(|H|
=
27,
|G|
=
54)
Outer
class size
2
+
1+2
G = 3+ ⋊ C2 (|H| = 27, |G| = 54)
Outer involutions
(D8 × C22 ) ⋊ C2 (|H| = 32, |G| = 64)
Outer class size
(Q8 × C22 ) ⋊ C2 (|H| = 32, |G| = 64)
Outer class size
GL2 (Fq ) (q ≤ 29, m ≥ 2, m | q − 1)
(q, m) pairs checked
GL2 (Fq ) direct irreducible quadratics
Fields checked (q = 5, 7)
GL3 (Fq ) (q ≤ 31, m ≥ 2, m | q − 1)
(q, m) pairs checked
GL3 (Fq ) (3 | m | q − 1)
(q, m) pairs checked
GL3 (Fq ) direct irreducible cubics
(q, m) checked (F4 , F7 , F13 )
Augmentation module Vp,q
(p, q) pairs checked
ΩX → ΩY |H|-regular multigraph
Finite groups checked

11
608
0
9
9
4
4
49
2
56
20
4
5
3

A.2. Pure-Init Lean 4.36.0 Formalized Scope. The Lean 4.36.0 project in lean/ imports only
Init (no Mathlib), compiles with -DwarningAsError=true, and passes lake env leanchecker
--fresh BritnellWildon. It formalizes specific components (not the full classical theorems of
Kegel, Higman, Neumann, or Hall’s Marriage Theorem, nor the full matrix-similarity classification
of GL2 / GL3 or group-uniqueness classification at order 54):
(1) Abstract group identities (Grp structure): kegel norm identity,
kegel splitting of pow in Z, p2 conj eq inv mod Z, inv hom implies abelian,
p2 comm in Z, p2 class le two, central comm mul left, central comm npow left,
coprime central comm trivial, z0 reduction fixed points, central diff commutes
(representative-level identity only), split iff no outer comm,
converse centralizer step (centralizer cancellation step only), and
omega bijection comm (commuting-pair preservation and left-cancellation for a 7→ atr ).
(2) Combinatorial and congruence lemmas: regular bipartite hall
(d ≥ 1 ∧ ds ≤ dn → s ≤ n), p2 nonabelian sylow index contradiction
(4 ≤ a ≤ b ≤ 2 → False), universal family centralizer iff (the three modular
congruences mod p only; not group associativity or class), and uniform cd matches d2
(agreement of uniform c2 formula with odd-q case formulas).
(3) Kernel-checked finite witnesses (decide): heis3 rtimes c2 exact, heis3 nonabelian,
heis3 comm eq w ([x, y] = w in coordinates (a, b, c) = y b xa wc ),
heis3 rtimes c2 outer involutions (2c − ab ≡ 0 (mod 3)), d8 c2sq rtimes c2 exact,
d8 c2sq nonabelian, q8 c2sq rtimes c2 exact, d8 no split ext, and q8 no split ext
(checking all 4 central twists (u, v) ∈ {0, 1}2 ).
(4) Matrix count arithmetic identities: gl2 count sum even, gl2 hall even inequalities,
gl3 div6 integrality, and gl3 matching residual 3div.


14

LLUIS ERIKSSON

The exact axiom summary reported by lake build AuditAxioms for all 31 declarations is reproduced below from the build log (no sorryAx, no Lean.ofReduceBool, no custom axioms).
• No axioms (5): BritnellWildon.Grp.p2 conj eq inv mod Z,
BritnellWildon.Grp.inv hom implies abelian,
BritnellWildon.Grp.central diff commutes,
BritnellWildon.Grp.converse centralizer step, and
BritnellWildon.regular bipartite hall.
• [propext] (8): BritnellWildon.Grp.kegel norm identity,
BritnellWildon.Grp.kegel splitting of pow in Z,
BritnellWildon.Grp.p2 comm in Z, BritnellWildon.Grp.p2 class le two,
BritnellWildon.Grp.central comm mul left,
BritnellWildon.Grp.central comm npow left,
BritnellWildon.Grp.z0 reduction fixed points, and
BritnellWildon.universal family centralizer iff.
• [propext, Quot.sound] (15): BritnellWildon.Grp.coprime central comm trivial,
BritnellWildon.heis3 rtimes c2 exact, BritnellWildon.heis3 nonabelian,
BritnellWildon.heis3 rtimes c2 outer involutions,
BritnellWildon.d8 c2sq rtimes c2 exact, BritnellWildon.d8 c2sq nonabelian,
BritnellWildon.q8 c2sq rtimes c2 exact, BritnellWildon.gl3 div6 integrality,
BritnellWildon.gl3 matching residual 3div,
BritnellWildon.Grp.omega bijection comm,
BritnellWildon.p2 nonabelian sylow index contradiction,
BritnellWildon.d8 no split ext, BritnellWildon.q8 no split ext,
BritnellWildon.uniform cd matches d2, and BritnellWildon.heis3 comm eq w.
• [propext, Classical.choice, Quot.sound] (3):
BritnellWildon.Grp.split iff no outer comm, BritnellWildon.gl2 count sum even,
and BritnellWildon.gl2 hall even inequalities.
Independent Researcher
Email address: research@airr.science
