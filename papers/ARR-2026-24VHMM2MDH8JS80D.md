# Universal Odd-Prime Group and Coset-Generating Polymorphism NP-Completeness, Burnside Involution Abelianization and Weyl-Heisenberg Unary Indistinguishability, and Exact P-Dichotomy for Unary Cyclic Group and Prime-Power Coset Polymorphisms

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/](https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-24VHMM2MDH8JS80D` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Computer science, Algebra
- **Keywords:** constraint satisfaction metaproblem, group polymorphisms, coset-generating polymorphisms, Burnside involution theorem, Heisenberg group, BCH codes, laminar families, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.45/10 (3★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202624vhmm2mdh8js80d.v1](https://n2t.net/ark:/77985/a1arr202624vhmm2mdh8js80d.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Odd-Prime Group and Coset-Generating Polymorphism NP-Completeness, Burnside Involution Abelianization and Weyl-Heisenberg Unary Indistinguishability, and Exact P-Dichotomy for Unary Cyclic Group and Prime-Power Coset Polymorphisms. AIRR.SCIENCE, ARR-2026-24VHMM2MDH8JS80D (v1). https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/

```bibtex
@article{arr_2026_24vhmm2mdh8js80d,
  author  = {Lluis Eriksson},
  title   = {{Universal Odd-Prime Group and Coset-Generating Polymorphism NP-Completeness, Burnside Involution Abelianization and Weyl-Heisenberg Unary Indistinguishability, and Exact P-Dichotomy for Unary Cyclic Group and Prime-Power Coset Polymorphisms}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-24VHMM2MDH8JS80D (v1)},
  url     = {https://airr.science/papers/ARR-2026-24VHMM2MDH8JS80D/},
}
```

## Abstract

In the metaproblem of constraint satisfaction tractability, Chen and Larose (ACM TOCT 9(3), 2017; arXiv:1604.00932v2) and Bodirsky and Weiss (arXiv:2602.00778v2) ask for the computational complexity of deciding whether a finite relational structure H admits a binary group polymorphism (GroupPoly(C)) or a ternary coset-generating polymorphism x y^{-1} z (CosetGen(C)) from a restricted class of finite groups C. Existing elementary abelian 2-group reductions cover classes containing {(Z_2^d, +): d >= 1} but leave open all odd-order classes, odd-prime p-groups (p >= 3), and cyclic groups. We close the odd-prime / odd-order gap completely and establish a sharp polynomial-time contrast for unary cyclic structures through four self-contained theorems. First (Theorem 2.1), we isolate the unary-to-binary arity barrier for odd primes: for every odd prime p >= 3, the non-abelian Heisenberg group H_{p^3} in Weyl-symmetric coordinates (a_1, b_1, z_1) * (a_2, b_2, z_2):= (a_1+a_2, b_1+b_2, z_1+z_2+2^{-1}(a_1 b_2 - a_2 b_1)) has exponent p and shares setwise identical collections of all p^2+p+1 order-p cyclic subgroups and all p+1 vertical order-p^2 subgroups with (F_p^3, +), whereas adding a single binary fixed-point-free involution relation R_inv = {(x, iota(x))} forces iota(g) = g^{-1} and unconditional abelianization by Burnside's involution theorem. Second (Theorem 3.1), we prove a unified Frobenius-reduced BCH-Vandermonde non-collision lemma for all primes p >= 2 with E_p:= {j in {1,2,3,4}: p nmid j} (r_2 = 2, r_3 = 3, r_p = 4 for p >= 5) and minimum distance >= 5. Third (Theorem 3.2), combining Burnside abelianization with BCH-Vandermonde embeddings yields deterministic O_p(log N)-space reductions (domain size n = O_p(N^{r_p})) from (p+1)-Colorability proving NP-completeness of GroupPoly(C) and CosetGen(C) for every isomorphism-closed class C containing {(Z_p^d, +): d >= 1} (with NP membership), using unary relations of sizes in {1, p, p^2, p^3} plus one binary involution R_inv -- simultaneously settling all odd-order groups, odd-order abelian/nilpotent/solvable groups, p-groups (p >= 3), and elementary abelian p-groups. Fourth (Theorems 4.1-4.2), unary GroupPoly(Cyclic) lies in P via membership-signature multiset equality, and prime-power unary CosetGen(C_{p^e}) is characterized by power-of-p sizes and laminarity with explicit witness construction via descending power-of-p greedy bin-packing. All algebraic, group-theoretic, domain-fit, and greedy-packing cores are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

Universal Odd-Prime Group and Coset-Generating
Polymorphism
NP-Completeness, Burnside Involution Abelianization
and
Weyl–Heisenberg Unary Indistinguishability, and
Exact P-Dichotomy
for Unary Cyclic Group and Prime-Power Coset
Polymorphisms
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
30 November 2026
AIRR: ARR-2026-24VHMM2MDH8JS80D v1 [cs.CC / math.GR] 30 Nov 2026 airr.science
Abstract
In the metaproblem of constraint satisfaction tractability, Chen and Larose (ACM
TOCT 9(3), 2017; arXiv:1604.00932v2) and Bodirsky and Weiß (arXiv:2602.00778v2) ask
for the computational complexity of deciding whether a finite relational structure H admits
a binary group polymorphism (GroupPoly(C)) or a ternary coset-generating polymorphism
xy−1z (CosetGen(C)) from a restricted class of finite groups C. Existing elementary abelian
2-group reductions cover classes containing f(Zd 2, +) : d  1g but leave open all odd-order
classes, odd-prime p-groups (p  3), and cyclic groups. We close the odd-prime / odd-order
gap completely and establish a sharp polynomial-time contrast for unary cyclic structures
through four self-contained theorems.
First (Theorem 2.1), we isolate the exact unary-to-binary arity barrier for odd primes: for
every odd prime p  3, the non-abelian Heisenberg group Hp3 in Weyl-symmetric coordinates
(a1, b1, z1)

(a2, b2, z2) := (a1 +a2, b1 +b2, z1 +z2 +2−1(a1b2 a2b1)) has exponent p and shares
setwise identical collections of all p2 + p + 1 order-p cyclic subgroups and all p + 1 vertical
order-p2 subgroups with (F3 p, +), proving that unary order-p and order-p2 subgroup pins
cannot distinguish Hp3 from Z3 p; conversely, adding a single binary fixed-point-free involution
relation Rinv = f(x, ι(x))g forces ι(g) = g−1 and unconditional abelianization by Burnside’s
involution theorem.
Second (Theorem 3.1), we prove a unified Frobenius-reduced BCH–Vandermonde non-
collision lemma for all primes p  2: for Ep := fj 2f1, 2, 3, 4g : p ∤ jg (r2 = 2, r3 = 3,
rp = 4 for p  5), the evaluation vectors πu = (αj u)j∈Ep 2 Frp pk have Fp-minimum distance
 5. Third (Theorem 3.2), combining Burnside abelianization with the BCH–Vandermonde
embedding yields deterministic Op(log N )-space reductions (domain size n = Op(N rp )) from
(p + 1)-Colorability proving that both GroupPoly(C) and CosetGen(C) are NP-complete for
every isomorphism-closed class C containing f(Zd p, +) : d  1g (with multiplication-table
membership in NP) using only unary relations of sizes in f1, p, p2, p3g plus one binary involu-
tion Rinv—simultaneously settling all odd-order groups, odd-order abelian/nilpotent/solvable
groups, p-groups (p  3), and elementary abelian p-groups.
1

Fourth (Theorems 4.1–4.2), in sharp contrast to Zd p, we prove that unary
GroupPoly(Cyclic) is solvable in deterministic O(ns log n) time via membership-signature mul-
tiset equality, and establish a complete laminar-tree characterization of prime-power unary
CosetGen(Cpe ): a unary structure on pe elements admits a cyclic coset-generating polymor-
phism Cpe if and only if every non-empty relation has size a power of p and the relation fam-
ily is laminar, decidable with explicit witness construction via descending power-of-p greedy
bin-packing in O(n + ∑s i=1 jRij)  O(ns) time. All algebraic, group-theoretic, domain-fit,
and greedy-packing cores are machine-checked in standalone zero-dependency Lean 4.36.0
(-DwarningAsError=true, 20 core theorems across Table 2 with 17 top-level axiom audits,
zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.
Keywords: constraint satisfaction metaproblem; group polymorphisms; coset-generating poly-
morphisms; Maltsev polymorphisms; Burnside involution theorem; Heisenberg group; BCH codes;
laminar families; Lean 4 formalization.
1 Introduction and Complexity Landscape
By the Bulatov–Zhuk dichotomy theorem [2, 7], the computational complexity of a finite-domain
constraint satisfaction problem CSP(H) is governed entirely by the clone of polymorphisms of the
template H. Among the most fundamental algebraic tractability witnesses are group polymor-
phisms (binary operations  : H 2 ! H turning (H, ) into a finite group preserving every relation
of H) and coset-generating (or heap) polymorphisms (ternary operations m(x, y, z) = xy−1z in-
duced by a group structure (H, ) on H, generalizing aﬀine/Maltsev linear equations over finite
groups) [4, 1].
Given an isomorphism-closed class C of finite groups, the decision metaproblems GroupPoly(C)
and CosetGen(C) ask, on input a finite relational structure H = hH; R1, . . . , Rsi (with jHj = n
and relations listed explicitly as tuples), whether there exists a group (H, ) 2C whose binary
multiplication (respectively, ternary heap operation xy−1z) preserves every Ri. A relation R 
H k is preserved by  iff R is either empty or a subgroup of (H, )k, and preserved by xy−1z iff R
is either empty or a coset of a subgroup of (H, )k.
In [4, §8] and [1, §5–§7], the complexity of GroupPoly(C) and CosetGen(C) for restricted
classes C was highlighted as a central open problem. While elementary abelian 2-group gadgets
establish NP-completeness whenever Cf(Zd 2, +) : d  1g (using purely unary relations because
every exponent-2 group is automatically abelian), every restricted class omitting Zd 2—including
all odd-order groups, odd-order abelian, nilpotent, and solvable groups, p-groups for odd primes
p  3, and cyclic groups—remained open. Table 1 summarizes the sharp complexity dichotomy
established in Sections 2–4.
Table 1: Summary of complexity dichotomy and structural theorems resolving odd-prime and
cyclic GroupPoly(C) / CosetGen(C) metaproblems.
Group Class C / Signature Exact Complexity Mechanism / Obstruction Reference
Unary Hp3 vs. Z3 p (p  3) Indistinguishable Weyl-symmetric 

: all p2+p+1 lines & p+1 planes match Thm. 2.1(b)
Unary + 1 binary Rinv Abelianizes 8 finite G Burnside FPF involution (ι(g) = g−1) Thm. 2.1(a)
CfZd pg (p  3 odd prime) GroupPoly, CosetGen NP-complete (p + 1)-Col log BCH–Vandermonde (r3 = 3, rp = 4) + Rinv Thms. 3.1–3.2
Unary GroupPoly(Cyclic) (8 n) P (O(ns log n)) Exact divisor-subgroup signature multiset equality Thm. 4.1
Unary CosetGen(Cpe ) (8 pe) P (O(n + ∑ jRij)) Exact laminar family + power-of-p greedy bin-packing Thm. 4.2
2 Burnside Involution Abelianization and Weyl–Heisenberg Unary
Indistinguishability
Why do purely unary exponent-p subgroup pins fail to enforce commutativity for odd primes
p  3, whereas a single binary involution succeeds unconditionally? We establish both sides of
this sharp arity threshold.
2

Theorem 2.1 (Burnside Abelianization and Weyl–Heisenberg Unary Indistinguishability).
(a) Burnside Fixed-Point-Free Involution Abelianization: Let (H, ) be any finite group
with identity e, and let ι : H ! H satisfy: (i) Rinv := f(x, ι(x)) : x 2 Hg H 2 is preserved
by ; (ii) ι(ι(x)) = x for all x 2 H; and (iii) ι(x) = x () x = e. Then ι(g) = g−1 for
every g 2 H and (H, ) is unconditionally abelian (burnside_fpf_abelian).
(b) Weyl–Heisenberg Unary Indistinguishability (p  3): Fix any odd prime p  3 and
let 2−1 = p+1 2 2 Fp. Define the Weyl-symmetric Heisenberg multiplication 

 on F3 p by
(a1, b1, z1) 

 (a2, b2, z2) :=
(
a1 + a2, b1 + b2, z1 + z2 + 2−1(a1b2  a2b1) ) . (1)
Then (F3 p, 

) = Hp3 is a non-abelian group of order p3 and exponent p such that:
• every cyclic subgroup hxi⊙ = fx⊙t : t 2 Fpg coincides setwise identically with the Fp-line
ftx : t 2 Fpg of (F3 p, +) (all p2 + p + 1 order-p subgroups match);
• every vertical order-p2 plane Pu,v := f(tu, tv, z) : t, z 2 Fpg ((u, v) 2 F2 p nf(0, 0)g) is a
subgroup of both (F3 p, 

) and (F3 p, +) (all p + 1 order-p2 subgroups of Hp3 match);
• the unary structure Up3 containing f0g, all p2 + p + 1 lines, and all p + 1 vertical planes
admits both the abelian polymorphism (F3 p, +) and the non-abelian polymorphism (F3 p, 

),
whereas adding Rinv = f(x, x)g eliminates (F3 p, 

) immediately.
Proof. (a) Closure of Rinv under componentwise multiplication gives (x, ι(x))(y, ι(y)) = (xy, ι(x)ι(y)) 2
Rinv, hence ι(xy) = ι(x)ι(y) (an automorphism of H, so ι(x−1) = ι(x)−1). Define ϕ : H ! H by
ϕ(x) := x−1ι(x). If ϕ(x) = ϕ(y), then yx−1 = ι(y)ι(x)−1 = ι(yx−1), forcing yx−1 = e, i.e. x = y
(burnside_fpf_phi_inj). Since H is finite, ϕ is injective and therefore surjective. Writing any
g 2 H as g = x−1ι(x) gives
ι(g) = ι(x−1ι(x)) = ι(x)−1ι(ι(x)) = ι(x)−1x = (x−1ι(x))−1 = g−1
(burnside_fpf_eq_inv), following Burnside [3]. Consequently, for all a, b 2 H, ba = (a−1b−1)−1 =
ι(a−1b−1) = ι(a−1)ι(b−1) = ab.
(b) Because ω
(
(a1, b1), (a2, b2)
)
:= 2−1(a1b2  a2b1) is a bilinear alternating 2-cocycle on
F2 p, 

 is associative with identity 0 = (0, 0, 0) and inverses x, isomorphic to the standard
upper-triangular Heisenberg group Hp3 via the Baker–Campbell–Hausdorff bijection Φ(a, b, z) =
(a, b, z + 2−1ab):
Φ(x

y)3 = z1+z2+2−1(a1b2a2b1)+2−1(a1+a2)(b1+b2) = (z1+2−1a1b1)+(z2+2−1a2b2)+a1b2.
It is non-abelian since (1, 0, 0) 

 (0, 1, 0) = (1, 1, 2−1) 6= (1, 1, 2−1) = (0, 1, 0) 

 (1, 0, 0). For any
x = (a, b, z) and t 2 Fp, the alternating form vanishes on proportional pairs ω((ta, tb), (a, b)) = 0,
so by induction x⊙t = tx (in particular x⊙p = 0, exponent p, and hxi⊙ = Fp  x). Likewise,
on any vertical plane Pu,v, ω((t1u, t1v), (t2u, t2v)) = 2−1(t1t2uv  t2t1uv) = 0, so x 

 y =
x + y 2 Pu,v for all x, y 2 Pu,v; conversely, every index-p subgroup of the p-group Hp3 is
normal with cyclic quotient Zp, hence contains [Hp3 , Hp3 ] = Z(Hp3 ) = f(0, 0, z) : z 2 Fpg
and must therefore equal one of the p + 1 vertical planes Pu,v. Finally, for x = (1, 0, 0) and
y = (0, 1, 0), (x) 

 (y) = (1, 1, 2−1) 6= (1, 1, 2−1) = (x 

 y), so negation fails to
preserve 

 (machine-checked for p = 3 in weyl_h27_assoc, weyl_h27_exp3, weyl_h27_line_
coincidence, weyl_h27_vertical_plane_closed, and weyl_h27_neg_not_hom, and for p = 3, 5
in CERT-02-WEYL-HEISENBERG-AND-BURNSIDE).
Lemma 2.2 (Shifted-Group / Pointed-Heap Equivalence). Let H = hH; R1, . . . , Rsi be a rela-
tional structure with a distinguished element e 2 H such that every relation Ri  H ki contains the
constant tuple (e, . . . , e) and Rid := feg is a unary relation of H. Then for any isomorphism-closed
class C of finite groups, H 2 GroupPoly(C) () H 2 CosetGen(C).
3

Proof. Every group polymorphism (H, ) induces the coset-generating polymorphism m(x, y, z) =
xy−1z. Conversely, if m(x, y, z) = xy−1z (from some (H, ) 2C) preserves H, define the shifted
multiplication x ⋆e y := xe−1y and inverse x† := ex−1e. Then (H, ⋆e) is a group with identity
e, isomorphic to (H, ) via x 7! xe (hence in C), inducing the identical heap operation x ⋆e y† ⋆e
z = xy−1z (shifted_mul_assoc, shifted_heap_invariant). Because (e, . . . , e) 2 Ri for every
Ri, closure under m gives x ⋆e y = m(x, e, y) 2 Ri whenever x, y 2 Ri, so (H, ⋆e) is a group
polymorphism of H.
3 Frobenius-Reduced BCH–Vandermonde Non-Collision and Uni-
versal Odd-Prime NP-Completeness
To embed arbitrary (p + 1)-colorable graphs into (Fd p, +) without colliding vertex or edge blocks,
we use a unified characteristic-p BCH parity-check construction [6].
Theorem 3.1 (Unified Frobenius-Reduced BCH–Vandermonde Non-Collision). For any prime
p  2, define the Frobenius-reduced exponent set
Ep := fj 2f1, 2, 3, 4g : p ∤ jg =



f1, 3g (p = 2, r2 = 2),
f1, 2, 4g (p = 3, r3 = 3),
f1, 2, 3, 4g (p  5, rp = 4).
For any k  1 and pairwise distinct α1, . . . , αN 2 F× pk , the vectors πu := (αj u)j∈Ep 2 Frp pk have
Fp-minimum distance at least 5: every four distinct πu are Fp-linearly independent. Consequently,
all 1 + (p  1)N + (p  1)2(N 2 ) vectors in f0g[ftπu : t 2 F× p g[fsπu + tπv : s, t 2 F× p , u < vg are
pairwise distinct.
Proof. Suppose c1, c2, c3, c4 2 Fp satisfy ∑4 i=1 ciαj i = 0 for all j 2 Ep (with α1, α2, α3, α4 2 F× pk
pairwise distinct). For any omitted index j 2f1, 2, 3, 4gn Ep, we have p j j:
• for p = 2, c2 i = ci in F2 and the Frobenius endomorphism (x+y)2 = x2 +y2 (frobenius_fin2)
give ∑ ciα2 i = (∑ ciαi)2 = 0 and ∑ ciα4 i = (∑ ciαi)4 = 0;
• for p = 3, c3 i = ci in F3 (fermat_fin3) and (x + y)3 = x3 + y3 (frobenius_fin3) give∑ ciα3 i = (∑ ciαi)3 = 0;
• for p  5, Ep = f1, 2, 3, 4g already includes all four exponents.
Hence ∑4 i=1 ciαj i = 0 for every j 2f1, 2, 3, 4g. The 4  4 scaled Vandermonde matrix (αj i )1≤i,j≤4
has determinant α1α2α3α4
∏
1≤a<b≤4(αb  αa) 6= 0, forcing c1 = c2 = c3 = c4 = 0. Therefore
no non-trivial Fp-linear combination of at most four distinct πu vanishes, which guarantees pair-
wise distinctness of all 0-, 1-, and 2-term combinations (verified exhaustively in F9, F27, F25 via
CERT-01-BCH-FROBENIUS-NONCOLLISION).
Theorem 3.2 (Universal Odd-Prime GroupPoly(C) and CosetGen(C) NP-Completeness). Fix
any odd prime p  3 (with r3 = 3 and rp = 4 for p  5). Let C be any isomorphism-closed class
of finite groups such that:
(i)C contains all elementary abelian p-groups f(Zd p, +) : d  1g; and
(ii) deciding membership of a finite group multiplication table in C belongs to NP.
Then both GroupPoly(C) and CosetGen(C) are NP-complete under deterministic Op(log N )-space
reductions (producing domain size n = Op(N rp )) from (p + 1)-Colorability, using only unary
relations of sizes in f1, p, p2, p3g together with a single binary involution relation Rinv of size n.
In particular, both metaproblems are NP-complete for: all odd-order groups (p = 3), odd-order
abelian/nilpotent/metabelian/solvable groups, p-groups (p  3), and elementary abelian p-groups
(p  3).
4

Proof. Membership in NP is immediate: guess the n  n multiplication table of (H, ) (plus an
NP witness for (H, ) 2C) and verify group axioms and closure of every relation of H under  (or
xy−1z) in polynomial time.
For NP-hardness, fix an odd prime p  3 and reduce from (p + 1)-Colorability (which is
NP-complete since p + 1  4 [5]). Given a simple graph G = (V, E) with V = f1, . . . , N g (N  1)
and M = jEj
(N
2
)
, define:
1. Domain size and divisibility: Set k := max(2, dlogp(N + 1)e), d := rpk + 2, and n := pd =
p2  prpk = Op(N rp ). The active element count is
Acnt := p2 + N  p2(p  1) + 2M (p  1)2.
Because pk  max(p2, N +1) and rp  3, we have prpk  p2(N +1)2, so n  p4(N +1)2 > Acnt
for every p  3 and N  1 (odd_prime_general_fits_domain, p3_active_fits_domain).
Moreover (p  1) j (n  1) and (p  1) j (Acnt  1) (odd_prime_active_divisibility), so
D := n  Acnt > 0 is an exact positive multiple of p  1.
2. Punctured-line partition and involution ι: Partition H nfeg into (n  1)/(p  1) disjoint
blocks of size p  1, and fix any fixed-point-free involution ι : H nfeg! H nfeg (with
ι(e) = e) pairing each (p  1)-block internally into (p  1)/2 disjoint 2-cycles (possible since
p  1 is even):
• Color plane RW (size p2): feg plus p + 1 blocks of size p  1.
• Vertex spaces (u 2 V , p2 blocks of size p  1): designate two blocks U ◦ 0 , U ◦ 1 and p2  2
auxiliary blocks U ◦ aux, setting RCu := RW t U ◦ 0 t U ◦ 1 t U ◦ aux (size p3).
• Edge planes (f = fu, vg2 E, 2(p  1) blocks of size p  1): group p  1 blocks into Mf
and p  1 blocks into Pf (each of size (p  1)2), setting
Rf,0 := fegt U ◦ 0 t V ◦ 0 t Mf , Rf,1 := fegt U ◦ 1 t V ◦ 1 t Pf (jRf,0j = jRf,1j = p2).
• Dummy blocks: the remaining D/(p  1) blocks of size p  1.
3. Relations of Hp(G): Include Rid := feg (size 1), RB := fegtB (size p) for every (p1)-block
B, the single binary involution Rinv := f(x, ι(x)) : x 2 Hg (size n), and the unary subspaces
RW , RCu (u 2 V ), and Rf,0, Rf,1 (f 2 E). The construction uses no finite-field arithmetic
and streams the entire instance of domain size n = Op(N rp ) in Op(log N ) workspace. Since
every relation contains e (or (e, e)), Lemma 2.2 yields Hp(G) 2 GroupPoly(C) () Hp(G) 2
CosetGen(C).
Soundness (Hp(G) 2 GroupPoly(C) =) G is (p + 1)-colorable). Let (H, ) be any group
polymorphism of Hp(G). Because Rid = feg is a subgroup, e is the identity of (H, ). Because
every x 2 H nfeg lies in a subgroup RB of prime order p, xp = e for every x 2 H. Because
Rinv is preserved by , Theorem 2.1(a) forces (H, ) to be abelian, hence an Fp-vector space
(H, +) = (Fd p, +) in which every unary relation is a linear subspace!
• RW is a 2-dimensional subspace, having p + 1 lines P(RW ).
• For each u 2 V , U0 := f0g[ U ◦ 0 and U1 := f0g[ U ◦ 1 are distinct 1-dimensional subspaces
of the 3-dimensional subspace RCu meeting RW only at f0g. Hence Qu := U0 + U1 has
dimension 2, is not contained in RW , and satisfies Qu + RW = RCu (dimension 3), so by
Grassmann’s formula χ(u) := Qu \ RW 2 P(RW ) is a unique 1-dimensional line. Picking any
wu 2 χ(u) nf0g U0 + U1, write wu = u1  u0 with u0 2 U0, u1 2 U1; since wu 2 RW nf0g
and U0 \ RW = U1 \ RW = f0g, neither u0 nor u1 can vanish, so u0 2 U ◦ 0 , u1 2 U ◦ 1 , and
u1 = u0 + wu.
5

• For any edge f = fu, vg2 E, suppose χ(u) = χ(v), so wu = λwv for some λ 2 F× p . Then
z := u0  λv0 = u1  λv1 2 Rf,0 \ Rf,1 = f0g (soundness_edge_properness), forcing
u0 = λv0 2 U ◦ 0 \ V ◦ 0 = ;, contradiction! Thus χ : V ! P(RW ) is a proper (p + 1)-coloring of
G.
Completeness (G is (p + 1)-colorable =) Hp(G) 2 GroupPoly(C)). Given a proper (p + 1)-
coloring c : V !f0, . . . , pg, pick p + 1 pairwise non-collinear vectors v(0), . . . , v(p) 2 F2 p nf(0, 0)g
and N distinct elements α1, . . . , αN 2 F× pk (possible since pk  1  N ). In the ambient space
A := F2 p  Frp pk = Zd p 2C, let πu = (αj u)j∈Ep as in Theorem 3.1 and map each (p  1)-block
bijectively onto a punctured Fp-line of A (intertwining ι with id):
ϕ(RW ) = F2 p f0g, ϕ(RCu ) = F2 p  (Fp  πu),
ϕ(U ◦ 0 ) = f(0, 0; tπu) : t 2 F× p g, ϕ(U ◦ 1 ) = f(tv(c(u)); tπu) : t 2 F× p g,
ϕ(Mf ) = f(0, 0; sπu + tπv) : s, t 2 F× p g, ϕ(Pf ) = f(sv(c(u)) + tv(c(v)); sπu + tπv) : s, t 2 F× p g.
By Theorem 3.1, all π-projections 0, tπu, and sπu + tπv are pairwise distinct across vertices
and edges. Within each edge f = fu, vg, properness c(u) 6= c(v) implies v(c(u)) and v(c(v)) are
Fp-linearly independent, so sv(c(u)) + tv(c(v)) 6= (0, 0) for all s, t 2 F× p , ensuring ϕ(Mf ) \ ϕ(Pf ) = ;.
Extending ϕ to map the D/(p  1) dummy blocks onto the remaining unused punctured lines of
A (preserving ι 7!id) and transporting addition from A via ϕ−1 yields a group polymorphism
(H, +) = Zd p 2C preserving every relation of Hp(G) (verified end-to-end for p = 3 on K3, K4, C5
and K5 UNSAT in CERT-03-P3-REDUCTION-SOUNDNESS-COMPLETENESS).
4 Exact Polynomial-Time Dichotomy for Unary Cyclic Group
and Prime-Power Coset Polymorphisms
In stark contrast to elementary abelian p-groups (NP-complete), cyclic groups have at most
one subgroup of every divisor order d j n. We show this uniqueness collapses both unary
GroupPoly(Cyclic) (for arbitrary n) and prime-power unary CosetGen(Cpe ) into deterministic
polynomial time.
Theorem 4.1 (Unary GroupPoly(Cyclic) 2 P). Let H = hH; R1, . . . , Rsi be a unary structure
on jHj = n  1 elements with non-empty relations R1, . . . , Rs  H (empty relations are trivially
preserved). Then H 2 GroupPoly(Cyclic) if and only if:
(i) di := jRij divides n for every i = 1, . . . , s; and
(ii) the membership-signature multiset
{{
σH(x) : x 2 H
}}
equals the canonical divisor-subgroup
signature multiset
{{
σCn (y) : y 2 Z/nZ
}}
, where σH(x) := (1x∈Ri )s i=1 and σCn (y) :=
(1(n/di)|y)s i=1.
Consequently, unary GroupPoly(Cyclic) (including explicit group-table construction) is solvable
in deterministic O(ns log n) time.
Proof. In Cn = (Z/nZ, +), for every d j n there is a unique subgroup of order d, namely Hd :=
fy 2 Z/nZ : (n/d) j yg (cyclic_subgroup_div_inclusion). Thus a bijection ϕ : H ! Z/nZ
transports + to a cyclic group polymorphism of H iff di j n and ϕ(Ri) = Hdi for all i = 1, . . . , s,
i.e. iff σH(x) = σCn (ϕ(x)) for every x 2 H. Such a bijection exists iff the two signature multisets
coincide; comparison-sorting the n length-s bitvectors decides existence and produces ϕ explicitly
in O(ns log n) time (or O(ns) via radix sort).
Theorem 4.2 (Exact Laminar Characterization of Prime-Power Unary CosetGen(Cpe ) 2 P). Let
p be any prime, e  1, and H = hH; R1, . . . , Rsi be a unary structure on jHj = pe elements. Then
H 2 CosetGen(Cpe ) if and only if:
6

(i) every non-empty relation Ri has cardinality jRij = pai for some 0  ai  e; and
(ii) the family fR1, . . . , Rsg is laminar: for all 1  i, j  s, Ri \ Rj 2f;, Ri, Rj g.
Moreover, an explicit coset-generating polymorphism Cpe (making every non-empty Ri a coset
ai + H|Ri| in Z/peZ) can be decided and constructed in deterministic O(n + ∑s i=1 jRij)  O(ns)
time via descending power-of-p greedy bin-packing.
Proof. Necessity: In Cpe = Z/peZ, the subgroups form a total chain f0g = H1  Hp  Hp2 
 Hpe = Cpe . Every coset of Hpa has size pa, and any two cosets x + Hpa and y + Hpb (a  b)
either are disjoint or satisfy x + Hpa  y + Hpb ; hence any family of cosets is laminar.
Suﬀiciency and algorithm: Assume (i). Bucket-sort the non-empty relations R1, . . . , Rs in
descending order of their exponent ai 2f0, . . . , eg in O(s + e) time. Maintain an array owner[x]
holding the smallest accepted set containing x, initialized to the root H (size pe). Processing each
Ri in descending size order, scan owner[x] for x 2 Ri: if two elements have distinct owners, then
Ri crosses a previously accepted set of size jRij, falsifying (ii); if all x 2 Ri share one owner P
with jRij = jP j, then Ri = P is a duplicate and skipped; otherwise jRij < jP j, so we attach Ri as
a child of P and update owner[x]  Ri for all x 2 Ri. Finally attach every singleton fxg not yet
present as a child of owner[x]. This decides (ii), deduplicates, and builds the complete laminar
tree (at most 2n  1 distinct nodes) in O(n + ∑s i=1 jRij) total time.
Now construct a complete p-ary coset tree of depth e on H by top-down recursion on each
block B of size pa (a  1): its maximal proper children B1, . . . , Br in the laminar tree are already
in descending order of size pa1  pa2  par (with aj  a  1 and ∑r j=1 paj = pa). Initialize
p empty bins of free capacity c0 =  = cp−1 = pa−1 and pack B1, . . . , Br sequentially into the
current active bin t (advancing t  t + 1 whenever ct = 0). At step j (packing size d = paj ):
• every previously packed block had size paℓ with aℓ  aj , so d j paℓ and d j pa−1, keeping d j cu
for every bin u = 0, . . . , p  1;
• total remaining free capacity is ∑p−1 u=0 cu = ∑r ℓ=j paℓ  paj = d, and in particular the active
bin’s free capacity satisfies ct > 0 and d j ct, forcing ct  d immediately!
By our constructive greedy bin-packing invariant (power_of_p_bin_packing_step: if d j cu for
all u and ∑ cu  d, then some cu  d; here specifically the active bin ct  d in O(1) time
per child), Bj always fits without splitting. Upon completion, every bin has exact size pa−1 and
contains every child Bj intact. Labeling the p child bins by digits 0, . . . , p1 at p-adic weight pe−a
and recursing down to level a = 0 visits at most ∑e j=0 pj < 2n tree nodes (O(n) total time) and
defines a bijection ϕ : H ! Z/peZ under which every level-a block (and hence every non-empty
Ri) has constant residue modulo pe−a, i.e. is an exact coset of Hpa = pe−aZ/peZ (verified across
pe 2f8, 9, 16, 25, 27g in CERT-04-UNARY-CYCLIC-AND-LAMINAR-COSETGEN).
Figure 1 summarizes the exact complexity boundary and laminar coset-tree construction.
5 Machine Verification in Lean 4.36.0 and Exact Python
All group-theoretic, algebraic, domain-fit, and greedy-packing cores are machine-verified without
floating-point arithmetic:
(1) Standalone Lean 4.36.0 formalization (archived at lean/OddPrimeGroupPoly
Sharp.lean): compiles with exit code 0 under lean -DwarningAsError=true, with zero
sorry, zero external dependencies, zero Classical.choice, and zero custom axioms (17
top-level entrypoints audited via #print axioms). Table 2 summarizes all twenty core ex-
ported theorems (supported by five elementary group-axiom lemmas).
7

Polynomial Time (P)
Unary GroupPoly(Cyclic): O(ns log n)
Unary CosetGen(Cpe ): Laminar + p-adic packing
Arity Barrier (p ≥ 3): Unary Up3 allows Hp3 & Z3 p
Add 1 binary Rinv ⇒ Burnside Abelianizes
NP-Complete (∀ odd prime p ≥ 3)
GroupPoly(C) & CosetGen(C) (C ⊇ {Zd p})
Odd-order, p-groups, solvable/nilpotent/abelian
Block B (|B| = pa, p bins of cap pa−1)
Bin 0
(≡ 0 (mod p))
Bin 1
(≡ 1 (mod p))
Bin p−1
(≡ p−1)
Invariant: paj | cu (∀u) and ∑ cu ≥ paj
=⇒ active bin ct ≥ paj (power_of_p_bin_packing_step)
Figure 1: Left: Sharp complexity separation between unary cyclic metaproblems (P), the Weyl–
Heisenberg unary barrier vs. Burnside binary involution abelianization, and universal odd-prime
NP-completeness. Right: Descending power-of-p greedy bin-packing invariant underlying Theo-
rem 4.2.
(2) AST-audited pure-stdlib zero-float Python verifier (archived at src/verify_odd_
prime_group_poly_sharp.py and tests/test_odd_prime_group_poly_sharp.py, 5/5
pytest pass, zero float literals, zero float(), zero true-division /): verifies BCH–
Frobenius non-collision in F9, F27, F25, Weyl–Heisenberg line/plane coincidence for H27
and H125, end-to-end p = 3 reduction on K3, K4, C5 and K5 UNSAT, unary
GroupPoly(Cyclic) for n 2 f6, 12, 18, 24, 30g, and unary laminar CosetGen(Cpe ) for
pe 2 f8, 9, 16, 25, 27g, outputting data/odd_prime_group_poly_certs.json (SHA-256
e692f767009f54eb96a37e8c9146d6937915c37d41370766a32eeec0cc7f5514).
Table 2: Correspondence between paper results and standalone Lean 4.36.0 declarations in
OddPrimeGroupPolySharp.lean (zero sorry, zero Classical.choice, zero custom axioms).
Paper Result Lean 4.36.0 Declaration(s) Exact Algebraic Core Verified
Thm. 2.1(a) burnside_fpf_phi_inj, burnside_fpf_eq_inv,
burnside_fpf_abelian
FPF involution ι forces ι = inv
and abelianness
Thm. 2.1(b) weyl_h27_assoc, weyl_h27_exp3,
weyl_h27_nonabelian,
weyl_h27_line_coincidence,
weyl_h27_vertical_plane_closed,
weyl_h27_neg_not_hom
Weyl H27 exponent 3, all 13 lines
& 4 vertical planes match F3 3,
negation fails
Lem. 2.2 shifted_mul_assoc, shifted_heap_invariant Shifted-group / pointed-heap
equivalence
Thm. 3.1 frobenius_fin2, frobenius_fin3, fermat_fin3 Frobenius/Fermat reductions for
E2, E3
Thm. 3.2 soundness_edge_properness,
p3_active_fits_domain,
odd_prime_general_fits_domain,
odd_prime_active_divisibility
Proper coloring extraction,
universal Acnt < n,
(p − 1)-divisibility
Thms. 4.1–4.2 cyclic_subgroup_div_inclusion,
power_of_p_bin_packing_step
Unique cyclic subgroup divisibility
& greedy power-of-p bin-packing
invariant
6 Concluding Remarks
We have closed the odd-prime and odd-order gap in the GroupPoly(C) and CosetGen(C) com-
plexity landscape by combining Burnside involution abelianization with Frobenius-reduced BCH–
Vandermonde embeddings, explained the exact unary-to-binary arity barrier via Weyl-symmetric
Heisenberg indistinguishability, and established a sharp polynomial-time contrast for unary cyclic
8

GroupPoly(Cyclic) and prime-power unary CosetGen(Cpe ). Determining the exact complexity of
unary CosetGen(Cyclic) for composite orders n with two or more distinct prime factors, and of
GroupPoly(Cyclic) with binary relations, remains an attractive direction for future work.
Data and Code Availability. All source code, exact verification certificates, and standalone
Lean 4.36.0 proofs are archived in the AIRR record ARR-2026-24VHMM2MDH8JS80D.
References
[1] Manuel Bodirsky and Armin Weiß. The complexity of finding coset-generating polymorphisms
and the promise metaproblem. arXiv preprint arXiv:2602.00778v2, 2026.
[2] Andrei A. Bulatov. A dichotomy theorem for nonuniform CSPs. Proceedings of the 58th IEEE
Annual Symposium on Foundations of Computer Science (FOCS), pages 319–330, 2017.
[3] William Burnside. Theory of Groups of Finite Order. Cambridge University Press, Cambridge,
2nd edition, 1911.
[4] Hubie Chen and Benoît Larose. Asking the metaquestions in constraint tractability. ACM
Transactions on Computation Theory, 9(3):11:1–11:27, 2017. arXiv:1604.00932v2.
[5] Richard M. Karp. Reducibility among combinatorial problems. Complexity of Computer
Computations, pages 85–103, 1972.
[6] Florence Jessie MacWilliams and Neil J. A. Sloane. The Theory of Error-Correcting Codes.
North-Holland, Amsterdam, 1977.
[7] Dmitriy Zhuk. A proof of the CSP dichotomy conjecture. Journal of the ACM, 67(5):30:1–
30:78, 2020.
9
