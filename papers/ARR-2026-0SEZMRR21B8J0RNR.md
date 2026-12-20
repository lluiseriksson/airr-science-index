# Absorption in Finite and Locally Finite n-ary Semigroups, Locally Solvable Covering Kernels, and Idempotent Ternary and Quaternary Semigroups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0SEZMRR21B8J0RNR/](https://airr.science/papers/ARR-2026-0SEZMRR21B8J0RNR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0SEZMRR21B8J0RNR/ARR-2026-0SEZMRR21B8J0RNR-v1.pdf](https://airr.science/papers/ARR-2026-0SEZMRR21B8J0RNR/ARR-2026-0SEZMRR21B8J0RNR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0SEZMRR21B8J0RNR` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem192
- **AIRR-RATING-1.4 Screening:** 7.18/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260sezmrr21b8j0rnr.v1](https://n2t.net/ark:/77985/a1arr20260sezmrr21b8j0rnr.v1)

## How to Cite

> Lluis Eriksson (2026). Absorption in Finite and Locally Finite n-ary Semigroups, Locally Solvable Covering Kernels, and Idempotent Ternary and Quaternary Semigroups. AIRR.SCIENCE, ARR-2026-0SEZMRR21B8J0RNR (v1). https://airr.science/papers/ARR-2026-0SEZMRR21B8J0RNR/

```bibtex
@article{arr_2026_0sezmrr21b8j0rnr,
  author  = {Lluis Eriksson},
  title   = {{Absorption in Finite and Locally Finite n-ary Semigroups, Locally Solvable Covering Kernels, and Idempotent Ternary and Quaternary Semigroups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0SEZMRR21B8J0RNR (v1)},
  url     = {https://airr.science/papers/ARR-2026-0SEZMRR21B8J0RNR/},
}
```

## Abstract

In 2015, Bojan Ba si\'c (Logical Methods in Computer Science 11(2:15), 2015, arXiv:1504.02899, Conjecture~3.1) conjectured that for an n-ary semigroup A=(A,f) and a nonempty subalgebra B A, the absorption relation B A holds if and only if ab^n-1,b^n-1a B for all a A,b B and there exists an integer k>1 such that a^k a on A. First, we observe that the literal statement fails for every n 2 when B= A, witnessed by (Z_>0,+_n) via the unary term t(x_1)=x_1 (this example is binary when n=2 and commutative for all n 2). Restricting to proper nonempty subalgebras B< A forces k>1 and validates Ba si\'c's idempotent reduction (Basic2015). Second, for a periodic n-ary semigroup satisfying a^d+1 a (d=rm, m=n-1), we analyze the Z/mZ-graded covering monoid S= _i=0^m-1 S_i and prove a Clifford-type semilattice decomposition into simple n-ary semigroups whose -classes are n-ary groups (with covering quotient C_m in the original cover). When we pass to an idempotent k-ary reduct (k>1, k 1 m, a^k a) and rebuild the cover modulo d:=k-1, each -class meeting B yields a covering group G=H_0 b with G/H_0 C_d and z^d=1 on H_0b, and absorption (by a term of any admissible length L=1+hd, h 1) yields a subgroup M G containing b B H_0b with property~(): every solvable subgroup S_* G meeting M H_0b lies in M. Third, we give an elementary, self-contained proof (using only Sylow's theorem and the Frattini argument) that in every finite group G with H G and cyclic quotient G/H= bH, the only subgroup M G containing b with property~() is M=G. Consequently, Ba si\'c's Conjecture~3.1 holds unconditionally for all proper nonempty subalgebras B< A whenever: (i) A is finite (all n 2); (ii) A is locally finite (all n 2); (iii) in some admissible idempotent k-ary reduct (k>1, k 1 m, a^k a), every -class meeting B has covering kernel H_0 that is either locally finite or locally solvable; (iv) A is an idemp

## Full Text

AIRR.SCIENCE · ARR-2026-0SEZMRR21B8J0RNR v1 [Mathematics] 19 Dec 2026

ABSORPTION IN FINITE AND LOCALLY FINITE N -ARY SEMIGROUPS,
LOCALLY SOLVABLE COVERING KERNELS, AND IDEMPOTENT
TERNARY AND QUATERNARY SEMIGROUPS
LLUIS ERIKSSON
Abstract. In 2015, Bojan Bašić (Logical Methods in Computer Science 11(2:15), 2015,
arXiv:1504.02899, Conjecture 3.1) conjectured that for an n-ary semigroup A = (A, f ) and a
nonempty subalgebra B ⩽ A, the absorption relation B ⊴ A holds if and only if abn−1 , bn−1 a ∈ B
for all a ∈ A, b ∈ B and there exists an integer k > 1 such that ak ≈ a on A.
First, we observe that the literal statement fails for every n ≥ 2 when B = A, witnessed by
(Z>0 , +n ) via the unary term t(x1 ) = x1 (this example is binary when n = 2 and commutative for
all n ≥ 2). Restricting to proper nonempty subalgebras ∅ ̸= B < A forces k > 1 and validates
Bašić’s idempotent reduction ([1, Proposition 3.5]).
Second, for a periodic n-ary semigroup satisfying ad+1 ≈ a (d = rm, m = n − 1), we analyze the
Fm−1
Z/mZ-graded covering monoid S = i=0 Si and prove a Clifford-type semilattice decomposition
into simple n-ary semigroups whose H-classes are n-ary groups (with covering quotient Cm in the
original cover). When we pass to an idempotent k-ary reduct (k > 1, k ≡ 1 (mod m), ak ≈ a) and
rebuild the cover modulo d := k −1, each H-class meeting B yields a covering group G = H0 ⟨b⟩ with
G/H0 ∼
= Cd and z d = 1 on H0 b, and absorption (by a term of any admissible length L = 1 + hd,
h ≥ 1) yields a subgroup M ⩽ G containing b ∈ B∩H0 b with property (♡): every solvable subgroup
S∗ ⩽ G meeting M ∩ H0 b lies in M .
Third, we give an elementary, self-contained proof (using only Sylow’s theorem and the Frattini
argument) that in every finite group G with H ⊴ G and cyclic quotient G/H = ⟨bH⟩, the only
subgroup M ⩽ G containing b with property (♡) is M = G. Consequently, Bašić’s Conjecture 3.1
holds unconditionally for all proper nonempty subalgebras ∅ =
̸ B < A whenever: (i) A is finite
(all n ≥ 2); (ii) A is locally finite (all n ≥ 2); (iii) in some admissible idempotent k-ary reduct
(k > 1, k ≡ 1 (mod m), ak ≈ a), every H-class meeting B has covering kernel H0 that is either
locally finite or locally solvable; (iv) A is an idempotent ternary semigroup (n = 3, a3 ≈ a, finite
or infinite); or (v) A is an idempotent quaternary semigroup (n = 4, a4 ≈ a, finite or infinite).
The only remaining open case is infinite n-ary semigroups where, for every admissible k > 1 with
ak ≈ a (necessarily k ≥ 5), some H-class meeting B has a covering kernel that is neither locally
finite nor locally solvable.
Appendix A documents the supporting Lean 4.36.0 formalization of core abstract kernels (40 audited declarations in AuditAxioms.lean, all within {propext, Classical.choice, Quot.sound}; 15
with no axioms), integer/tuple Python checks, and separate 50-digit mpmath numerical consistency
checks. None of the proofs rely on scripts or Lean.

1. Introduction and Main Results
Throughout this paper, all subalgebras are assumed nonempty by standard algebraic convention:
we write ∅ =
̸ B ⩽ A for a nonempty subalgebra and ∅ =
̸ B < A for a proper nonempty subalgebra.
Let A = (A, f ) be an n-ary semigroup (n ≥ 2), meaning that f : An → A satisfies the n-ary
associativity law. A nonempty word a1 a2 · · · aq over A evaluates unambiguously in A if and only if
q ≡ 1 (mod n − 1). A nonempty subalgebra B ⩽ A absorbs A, written B ⊴ A, if there exists an
idempotent term t(x1 , . . . , xs ) of A (so t(a, . . . , a) = a for all a ∈ A) such that for all b1 , . . . , bs ∈ B
Date: December 2026.
2020 Mathematics Subject Classification. Primary 08A70, 20M99; Secondary 20N15, 20D20, 03B25.
Key words and phrases. absorption, n-ary semigroups, semilattice decomposition, covering group, Sylow theory,
Frattini argument, Lean 4.
1


2

LLUIS ERIKSSON

and a ∈ A,
t(b1 , . . . , bi−1 , a, bi+1 , . . . , bs ) ∈ B

(1 ≤ i ≤ s).

In an n-ary semigroup, every term t has a well-defined word length ℓ ≡ 1 (mod n − 1), and
idempotence of t is equivalent to the identity aℓ ≈ a on A. We call an n-ary semigroup D simple
if it has no proper nonempty two-sided ideal, equivalently, if for all a, b ∈ D there exists a valid
n-ary product in D containing a that evaluates to b.
Bašić’s Conjecture ([1, Conjecture 3.1]). Let A = (A, f ) be an n-ary semigroup and B ⩽ A.
Then the following are equivalent:
(1) B ⊴ A;
(2) abn−1 ∈ B and bn−1 a ∈ B for all a ∈ A, b ∈ B, and there exists an integer k > 1 such that
ak ≈ a for all a ∈ A;
(3) a1 a2 · · · an ∈ B whenever at least one of a1 , . . . , an lies in B, and there exists an integer
k > 1 such that ak ≈ a for all a ∈ A.
In [1], Bašić proved that (2) ⇒ (3) and (3) ⇒ (1) hold unconditionally for all n-ary semigroups
([1, proof of Theorem 3.2, p. 5]), resolved the conjecture for binary semigroups (n = 2, [1, Theorem 2.1]), commutative n-ary semigroups ([1, Theorem 3.2]), the codimension-one case |A \ B| = 1
([1, Theorem 3.3]), and idempotent ternary semigroups (n = 3, a3 ≈ a, [1, Theorem 3.4]), and established an idempotent reduction ([1, Proposition 3.5, p. 12]). (In [1], Theorems 2.1 and 3.2
tacitly exclude the degenerate equality B = A with the unary projection term t(x1 ) = x1 ;
see Proposition 2.1.) In the proof of (2) ⇒ (3) in [1], the factorization a1 · · · ai2k−1 · · · an =
(aii · · · an ) holds for every k > 1 with k ≡ 1 (mod n − 1), because k ≥ n
)a2k−n−2
(a1 · · · an−i+1
i
i
gives 2k − n − 2 ≥ n − 2 ≥ 0 (with the empty-word convention when n = k = 2) and produces
2k − n ≡ 1 (mod n − 1) elements of B.
Theorem 1.1 (Main Theorem). Let A = (A, f ) be an n-ary semigroup (n ≥ 2) and let B be a
nonempty subalgebra of A.
(a) (Degenerate boundary.) Without the hypothesis B < A, Conjecture 3.1 fails for every n ≥ 2
on (Z>0 , +n ) with B = A via the unary idempotent term t(x1 ) = x1 (this example is binary
when n = 2 and commutative for all n ≥ 2). Conversely, if ∅ =
̸ B < A and B ⊴ A, any
absorbing term has length ℓ > 1, and for any integer k > 1 with k ≡ 1 (mod n − 1) and
ak ≈ a on A, there exists an absorbing term of B ⊴ A of length L ≡ 1 (mod k − 1), which
defines an absorbing term in the idempotent k-ary reduct Ak = (A, fk ) (Proposition 2.1).
(b) (Proper subalgebras: finite, locally finite, locally solvable, idempotent ternary, and idempotent quaternary resolution.) For every proper nonempty subalgebra ∅ =
̸ B < A, conditions (1), (2), and (3) of Bašić’s Conjecture 3.1 are equivalent whenever any of the following
holds:
(i) n = 2 (all binary semigroups, [1, Theorem 2.1]);
(ii) A is finite (for all n ≥ 2);
(iii) A is locally finite (for all n ≥ 2);
(iv) n ≥ 3 and, for some admissible integer k > 1 with k ≡ 1 (mod n − 1) and ak ≈ a on
A, every H-class meeting B in the idempotent k-ary reduct Ak has grade-0 covering
kernel H0 (Section 4) that is either locally finite or locally solvable (different H-classes
may satisfy different alternatives);
(v) A is an idempotent ternary semigroup (n = 3 and a3 ≈ a, finite or infinite; recovering [1, Theorem 3.4]);
(vi) A is an idempotent quaternary semigroup (n = 4 and a4 ≈ a, finite or infinite).
The new structural and group-theoretic arguments establishing Theorem 1.1(b)(ii) through (vi)
(beyond the cited implications (2) ⇒ (3), (3) ⇒ (1) of [1, proof of Theorem 3.2] and the binary


ABSORPTION IN n-ARY SEMIGROUPS

3

case [1, Theorem 2.1]) are elementary and self-contained, using only basic semigroup theory, group
theory, Sylow’s theorem, and the Frattini argument. No classification of finite simple groups,
Feit-Thompson theorem, Frobenius theorem, Kegel theorem, or algebraic-group theory is used.
2. Degenerate Boundary, Idempotent Reduction, and Graded Cover
Proposition 2.1 (Degenerate boundary and witness-length adjustment). Let n ≥ 2.
(1) On the n-ary semigroup A = (Z>0 , +n ) with f (a1 , . . . , an ) = a1 +· · ·+an , take B = A. Then
B ⊴ A holds via the unary idempotent term t(x1 ) = x1 (length 1), whereas conditions (2)
and (3) of Conjecture 3.1 fail because k · 1 = k ̸= 1 for every integer k > 1.
(2) Suppose ∅ =
̸ B < A and B ⊴ A via an idempotent term t(x1 , . . . , xs ) of length ℓ. Then
ℓ > 1, hence ℓ ≥ n ≥ 2 and aℓ ≈ a on A.
(3) Let k > 1 be any integer with k ≡ 1 (mod n − 1) such that ak ≈ a on A (for example, k = ℓ,
or k = n if A is already idempotent). Define the idempotent k-ary reduct Ak = (A, fk ) by
fk (x1 , . . . , xk ) = x1 · · · xk . Then:
(a) B is absorbed by Ak via an idempotent term t′ of Ak of admissible length L ≡ 1
(mod k − 1) (specifically, if k = n take t′ := t with L = ℓ; for general k > 1, replace
a single variable occurrence x in t by xℓ and repeat k − 2 times, giving L = ℓ + (k −
2)(ℓ − 1) = 1 + (k − 1)(ℓ − 1) ≡ 1 (mod k − 1));
(b) if abk−1 ∈ B and bk−1 a ∈ B for all a ∈ A, b ∈ B, then abn−1 ∈ B and bn−1 a ∈ B for
all a ∈ A, b ∈ B (because bk = b and n ≥ 2 yield abn−1 ≈ abk+n−2 = (abk−1 )bn−1 ∈ B
and bn−1 a ≈ bk+n−2 a = bn−1 (bk−1 a) ∈ B, matching [1, Proposition 3.5]).
Proof. (1) The unary term t(x1 ) = x1 satisfies t(a) = a ∈ A = B for all a ∈ A, giving B ⊴ A. In
(Z>0 , +n ), any valid n-ary power ak equals ka, so k · 1 = k ̸= 1 for every k > 1.
(2) Pick a ∈ A \ B. If ℓ = 1, then t(x1 ) = x1 forces a = t(a) ∈ B, a contradiction. Thus ℓ > 1,
and since ℓ ≡ 1 (mod n − 1), ℓ ≥ n ≥ 2. Idempotence of t yields aℓ ≈ a.
(3) Associativity and idempotence of fk follow from n-ary associativity and ak ≈ a. For (a),
replacing a single letter occurrence x in t by xℓ defines the exact same term operation on As (since
aℓ ≈ a on A), hence preserves absorption while increasing the word length by ℓ − 1. Repeating
k − 2 ≥ 0 times yields an equivalent term t′ of length L = ℓ + (k − 2)(ℓ − 1) = 1 + (k − 1)(ℓ − 1) ≡ 1
(mod k − 1), which is therefore a valid absorbing term of Ak . Part (b) follows directly from the
displayed equalities.
□
Fix an n-ary semigroup A = (A, f ) (n ≥ 2) and set m := n − 1 ≥ 1. Generalizing Post’s covering
group construction for polyadic groups [4] (see also the free covering semigroup construction of
Dudek and Mukhin [3]), let F + (A) be the free semigroup on A, graded over Z/mZ by word length
modulo m, and let ∼ be the congruence on F + (A) generated by all relations
a1 a2 · · · an ∼ f (a1 , . . . , an )

(a1 , . . . , an ∈ A).

F
+
+ +
Since n ≡ 1 (mod m), ∼ preserves the grading, so S + := F + (A)/∼ = m−1
i=0 Si satisfies Si Sj ⊆
+
Si+j
. Adjoining a fresh formal identity 1 of grade 0 produces a Z/mZ-graded monoid S =
Fm−1mod m
+
+
i=0 Si with S0 = S0 ⊔ {1} and Si = Si for i ∈ {1, . . . , m − 1}.

Lemma 2.2 (Graded cover embedding). The canonical map ι : A → S1+ sending a to its ∼-class
is a bijection satisfying ι(f (a1 , . . . , an )) = ι(a1 ) · · · ι(an ) in S. In particular, if ad+1 ≈ a holds in
A with d = rm (r ≥ 1), then ι(a)d+1 = ι(a) in S for all a ∈ A. When n ≥ 3 (so m ≥ 2), S1 = S1+
and ι identifies A with (S1 , f ).
Proof. Every word in F + (A) of length ≡ 1 (mod m) reduces under the defining relations to a single
generator in A, so ι is surjective onto S1+ . For injectivity, let eval denote evaluation in A on words
of length ≡ 1 (mod m); by n-ary associativity, eval is invariant under replacing any contiguous


4

LLUIS ERIKSSON

subword a1 · · · an by f (a1 , . . . , an ). For u, v ∈ F + (A), write u ≈0 v if grade(u) = grade(v) and
eval(xuy) = eval(xvy) for all x, y ∈ F + (A)∪{ε} with grade(x)+ grade(u)+ grade(y) ≡ 1 (mod m).
Then ≈0 is a congruence on F + (A) containing ∼. If ι(a) = ι(b), then a ≈0 b, and taking x = y = ε
yields a = eval(a) = eval(b) = b. (When n = 2, m = 1 gives S1 = S0 = S1+ ⊔ {1} =
̸ S1+ ; keeping S1+
avoids any confusion.)
□
We identify A with S1+ . Throughout Section 3, we work with the graded cover S = m−1
i=0 Si
of an n-ary semigroup A satisfying ad+1 ≈ a for all a ∈ A, where m = n − 1 ≥ 1, r ≥ 1, and
d = rm ≥ m ≥ 1. We do not assume ud+1 = u for u ∈ S0 . For x ∈ S1+ , write ex := xd ∈ S0+ , and
for z ∈ ex Sex adopt the local-power convention z 0 := ex inside the corner monoid ex Sex .
F

3. Graded-Cover Clifford Semilattice Decomposition
Define Green’s preorders on S by: x ≤J y iff x = uyv for some u, v ∈ S; x ≤R y iff x = yv
for some v ∈ S; and x ≤L y iff x = uy for some u ∈ S. Write J , R, L for the associated
equivalence relations, and H := R ∩ L. Since 1 ∈ S, these are reflexive and transitive. Note that
for a, b ∈ S1+ , ad ∈ S0+ and abd ∈ S1+ . (For related semilattice decompositions of simple and regular
n-ary semigroups, see [2].)
Theorem 3.1 (Graded-Cover Clifford Semilattice Decomposition). Let S = m−1
i=0 Si be the graded
+
+
d+1
cover of an n-ary semigroup A = (S1 , f ) satisfying a
= a for all a ∈ S1 , with m = n − 1 ≥ 1,
r ≥ 1, and d = rm (finite or infinite). Then:
F

(1) For every a ∈ S1+ , (ad )2 = ad (idempotent in S0+ ) and ad a = aad = a.
(2) (Swap equation.) For every g ∈ S0 and a ∈ S1+ , ga = (ga)d+1 = g(ag)d a, ag = (ag)d+1 =
a(ga)d g, and ga J ag.
(3) (Sandwiching.) For all a, b ∈ S1+ and u ∈ S0 , ad ubd ≤J abd .
(4) (Greatest lower bound.) For all a, b, c ∈ S1+ , if c ≤J a and c ≤J b, then c ≤J abd .
(5) (Semilattice congruence on S1+ .) The quotient S1+ /J is a meet-semilattice with meet [a] ∧
[b] = [abd ] = [abm ], and for all a, b ∈ S1+ we have ba ≤J abd . Moreover, for all q ≥ 1 and
a1 , . . . , aq ∈ S1+ :
(a) if c ∈ S1+ satisfies c ≤J ai for all 1 ≤ i ≤ q, then c ≤J a1 · · · aq (in particular, for
q = n, [a1 · · · an ] = [a1 ] ∧ · · · ∧ [an ], so J is a semilattice congruence on (S1+ , f ));
(b) if c ∈ S1+ satisfies c ≤J ai for all 1 ≤ i ≤ q, then c ≤R ca1 · · · aq and c ≤L a1 · · · aq c.
(6) (Simple J -classes.) Every J -class D of S1+ is closed under f and is a simple n-ary semigroup.
(7) (Bicyclic exclusion and n-ary group H-classes.) For every x ∈ S1+ with ex := xd ∈ S0+ ,
define Hx := {z ∈ S1+ : ex z = z = zex and z J x}. Then Hx equals the Green’s H-class of
x inside S1+ , satisfies z d = ex for every z ∈ Hx , consists of units of the corner monoid ex Sex
(with local inverse z −1 := ex z d−1 ), is closed under f , and forms an n-ary group under f .
Proof. (1) Since a ∈ S1+ , ad+1 = a, giving ad a = aad = a, and hence (ad )2 = (ad a)ad−1 = aad−1 =
ad (with a0 := 1 when d = 1).
(2) Since g ∈ S0 and a ∈ S1+ , both ga and ag lie in S1+ . Thus ga = (ga)d+1 = g(ag)d a ≤J ag (as
d ≥ 1), and symmetrically ag = (ag)d+1 = a(ga)d g ≤J ga.
(3) Using d ≥ 1, au ∈ S1+ , and (2) applied twice (first to bd ∈ S0 and au ∈ S1+ , then to bd ∈ S0
and a ∈ S1+ ),
ad ubd = ad−1 ((au)bd ) ≤J (au)bd J bd (au) = (bd a)u ≤J bd a J abd .
(4) Write c = xad+1 y = xad y ′ (y ′ = ay) and c = zbd+1 w = z ′ bd w (z ′ = zb). Because grade(c) ≡ 1
(mod m), as t runs over {0, 1, . . . , m − 1} the residue grade(y ′ ) + t + grade(z ′ ) (mod m) hits every


ABSORPTION IN n-ARY SEMIGROUPS

5

class. Choose t ∈ {0, . . . , m − 1} so that u := y ′ ct z ′ ∈ S0 . Since d = rm ≥ m, d − 1 − t ≥ 0. Then
c = cd+1 = (xad y ′ )ct (z ′ bd w)cd−1−t = x(ad ubd )(wcd−1−t ) ≤J ad ubd ≤J abd
by (3).
(5) Since d ≥ 1, abd ≤J a and abd ≤J b; together with (4), [a] ∧ [b] := [abd ] is the greatest lower
bound in (S1+ /J , ≤J ), hence commutative, idempotent, and associative. Similarly abm ≤J a, b
yields abm ≤J abd by (4), while abd = (abm )bd−m ≤J abm since d ≥ m; hence abm J abd . Also
ba = b(bd a) ≤J bd a J abd .
For (5a), we induct on q ≥ 1. The case q = 1 is the hypothesis. For q ≥ 2, set b′ := aq−1 adq ∈ S1+ .
By (4), c ≤J b′ . Applying the induction hypothesis to a1 , . . . , aq−2 , b′ ∈ S1+ gives
c ≤J a1 · · · aq−2 b′ = (a1 · · · aq−1 aq )ad−1
≤J a1 · · · aq .
q
For q = n, let w ∈ S1+ represent [a1 ]∧· · ·∧[an ]. Then w ≤J ai for all i, so (5a) gives w ≤J a1 · · · an .
Conversely, a1 · · · an ∈ S1+ satisfies a1 · · · an ≤J ai for all i, so by the greatest-lower-bound property
of the meet, a1 · · · an ≤J w. Thus [a1 · · · an ] = [a1 ] ∧ · · · ∧ [an ].
For (5b), we first establish bicyclic exclusion inside ex Sex : for any x ∈ S1+ and any p′ , q ′ ∈ ex Sex
with p′ q ′ = ex , we have q ′ p′ = ex . Indeed, choose t ∈ {0, . . . , m − 1} such that p′′ := xt p′ ∈ S1+
(when m = 1, corner membership ensures p′ is represented by a positive word, so p′ ∈ S1+ even if
t = 0), and set q ′′ := q ′ xd−t (note d − t ≥ rm − (m − 1) = (r − 1)m + 1 ≥ 1). Since ex x = x,
ex p′ = p′ = p′ ex , and ex q ′ = q ′ = q ′ ex , we have ex p′′ = p′′ ex = p′′ , ex q ′′ = q ′′ ex = q ′′ , and
p′′ q ′′ = xt (p′ q ′ )xd−t = xt ex xd−t = xd = ex .
Because p′′ ∈ S1+ , (p′′ )d+1 = p′′ ; multiplying on the right by q ′′ gives (p′′ )d = (p′′ )d+1 q ′′ = p′′ q ′′ =
ex . With the local-power convention (p′′ )0 := ex when d = 1, we have q ′′ = ex q ′′ = (p′′ )d q ′′ =
(p′′ )d−1 (p′′ q ′′ ) = (p′′ )d−1 ex = (p′′ )d−1 , so q ′′ p′′ = (p′′ )d = ex . On the other hand, q ′′ p′′ = q ′ xd p′ =
q ′ ex p′ = q ′ p′ , giving q ′ p′ = ex .
We now prove c ≤R ca1 · · · aq by induction on q ≥ 1 (the L-assertion is dual). For q = 1,
set z := cad1 ∈ S1+ . Then ec z = z, and by (4), z J c. By (2) applied to ec ∈ S0 and z ∈ S1+ ,
zec J ec z = z J c. Since c ≤J zec , write c = u0 (zec )v0 (u0 , v0 ∈ S), and set u := ec u0 , v := v0 ec ,
so c = u(zec )v. Define
p′ := ec cd−1 uzec
and
q ′ := (zec )d v.
Then ec p′ = p′ = p′ ec and ec q ′ = q ′ = q ′ ec (using ec (zec ) = zec and vec = v), so p′ , q ′ ∈ ec Sec .
Because zec ∈ S1+ , (zec )d+1 = zec and ((zec )d )2 = (zec )d by (1), giving p′ (zec )d = p′ and (zec )d q ′ =
q ′ . Therefore
p′ q ′ = p′ (zec )d v = ec cd−1 u(zec )v = ec cd−1 c = cd = ec .
By bicyclic exclusion, q ′ p′ = ec , whence (zec )d = (zec )d ec = (zec )d q ′ p′ = q ′ p′ = ec . Thus ec =
(zec )d = z · ec (zec )d−1 ∈ zS, so c = ec c ∈ zS = cad1 S = (ca1 )ad−1
1 S ⊆ ca1 S, proving c ≤R ca1 . For
q ≥ 2, set b′ := aq−1 adq ∈ S1+ ; by (4), c ≤J b′ , so the induction hypothesis on (a1 , . . . , aq−2 , b′ ) gives
c ≤R ca1 · · · aq−2 b′ = (ca1 · · · aq )ad−1
≤R ca1 · · · aq .
q
(6) By (5a), D is closed under f . Given a, b ∈ D, write b = uav (u, v ∈ S), and replace
u, v by eb u, veb so that b = eb uaveb . Choose s, t′ ∈ {0, . . . , m − 1} such that p := eb uas ∈ S1+ and
′
q := at veb ∈ S1+ . Pick ℓ ≥ 2 large enough that c := ℓd+1−s−t′ ≥ 1. Then b = eb uaℓd+1 veb = pac q.
Since b ≤J p ≤J eb J b and b ≤J q ≤J eb J b, we have p, q ∈ D. Moreover, grade(u)+grade(v) ≡ 0
(mod m) implies s + t′ ≡ 2 (mod m), so c ≡ −1 (mod m) and 1 + c + 1 ≡ 1 (mod m). Thus pac q
is a valid n-ary product in D containing a, so D is simple.
(7) Let z ∈ Hx . Since ex z = z = zex and x ≤J z, write x = u0 zv0 (u0 , v0 ∈ S), and set
u := ex u0 , v := v0 ex , so x = uzv. Put p1 := ex xd−1 uz and q1 := z d v. Then p1 , q1 ∈ ex Sex ,
z d q1 = q1 (by (1)), and p1 q1 = ex xd−1 uz d+1 v = ex xd−1 x = ex . By bicyclic exclusion, q1 p1 = ex , so


6

LLUIS ERIKSSON

z d = z d ex = z d q1 p1 = q1 p1 = ex . Setting z −1 := ex z d−1 ∈ ex Sex (with z 0 := ex when d = 1), we
have zz −1 = z −1 z = ex z d = ex , so z is a unit of ex Sex . In particular ex = z d ∈ zS ∩ Sz, giving
x = ex x ∈ zS ∩ Sz, while z = ex z = zex ∈ xS ∩ Sx, so z H x. Conversely, if z ∈ S1+ satisfies z H x,
then z = xu = vx for some u, v ∈ S, giving ex z = z = zex and z J x, so z ∈ Hx .
Closure of Hx under f follows from (5b). Given 1 ≤ i ≤ n and a1 , . . . , ai−1 , ai+1 , . . . , an , y ∈ Hx ,
the equation a1 · · · ai−1 zai+1 · · · an = y has the unique solution in ex Sex given by
−1
−1
−1
z := a−1
i−1 · · · a1 y an · · · ai+1

(empty products equal ex ). Since grade(a−1
j ) ≡ d − 1 ≡ −1 (mod m), z has grade 1 − (n − 1) ≡ 1
+
(mod m) and contains y ∈ S1 as a factor (so z ∈ S1+ even when m = 1), lies in ex Sex , and satisfies
y ≤J z ≤J y J x, so z ∈ Hx . Hence (Hx , f ) is an n-ary group.
□
4. Reduction to H-Classes and Solvable-Subgroup Absorption
To avoid any degeneracy with n = 2 (settled by [1, Theorem 2.1]), assume n ≥ 3 and fix an
integer k ≥ 3 with k ≡ 1 (mod n − 1) such that ak ≈ a on A. Pass via Proposition 2.1(3) to the
F
idempotent k-ary reduct Ak = (A, fk ), and put d := k − 1 ≥ 2. In the graded cover S = d−1
i=0 Si
of Ak (grading modulo d, so r = 1 in Theorem 3.1), we have S1 = S1+ ∼
= Ak and ad+1 = a for all
a ∈ S1 .
A k-ary group H is algebraically absorption-free if the only nonempty subalgebra C ⩽ H satisfying C ⊴ H (via an idempotent term of any admissible length L = 1 + hd, h ≥ 1) is C = H.
Theorem 4.1 (Reduction to H-Classes). Let Ak = (A, fk ) be an idempotent k-ary semigroup
(k = d + 1 ≥ 3, ad+1 ≈ a), and let ∅ ̸= B < Ak with B ⊴ Ak . Suppose every H-class Hx of
S1 ∼
= Ak that meets B is algebraically absorption-free. Then abd ∈ B and bd a ∈ B for all a ∈ A
and b ∈ B.
Proof. Let t(x1 , . . . , xs ) be an absorbing term for B ⊴ Ak of any admissible length L = 1 + hd
(h ≥ 1). Given a ∈ A and b ∈ B, set c := abd ∈ S1 and write Dc for the J -class of c. Let x1 be the
leftmost variable of t and xj the rightmost variable of t (possibly x1 = xj ). Define
wL := t(c, b, . . . , b)

and

wR := t(b, . . . , b, c, b, . . . , b),

with c in the x1 -slot for wL and in the xj -slot for wR . Since b ∈ B and t absorbs B, both wL and
wR lie in B. Since c ≤J b and all letters of wL and wR belong to {c, b}, Theorem 3.1(5a) gives
wL , wR ∈ B ∩ Dc , and Theorem 3.1(5b) (and its dual) gives wL R c and wR L c.
d ∈ S . Then u is a single k-ary product in B, u ∈ D by Theorem 3.1(5a),
Set u := wL wR
1
c
u R wL R c by Theorem 3.1(5b) applied to wL and d copies of wR , and u L wR L c by the dual
of Theorem 3.1(5b) applied to wR and (wL , wR , . . . , wR ). Hence u ∈ B ∩ Hc , so Hc meets B. By
Theorem 3.1(7), B ∩ Hc is a nonempty subalgebra of Hc absorbed by the restriction of t to Hc (of
length L). By hypothesis, B ∩ Hc = Hc , so c = abd ∈ Hc ⊆ B. Dually, setting c′ := bd a produces
′ )d w ′ ∈ B ∩ H ′ , forcing H ′ ⊆ B and bd a ∈ B.
u′ := (wL
□
c
c
R
Fix an H-class H = Hx of S1 (d ≥ 2) meeting B, and let C ⩽ H be a nonempty subalgebra
with C ⊴ H via an idempotent term t(x1 , . . . , xs ) of length L = 1 + hd (h ≥ 1). Pick b ∈ C.
By Theorem 3.1(7), every z ∈ H satisfies z d = ex and has two-sided inverse z −1 = z d−1 ∈ ex Sex
(as d ≥ 2). Hence the subsemigroup G := ⟨H⟩ ⩽ ex Sex generated by H is a group with identity
1G := ex , the covering group of H. Setting H0 := G ∩ S0 , the Z/dZ-grading of S yields H0 ⊴ G,
G/H0 = ⟨bH0 ⟩ ∼
= Cd , H = G ∩ S1 = H0 b, and z d = 1G for all z ∈ H0 b. Define
K := {g ∈ H0 : gb ∈ C}

and

M := K⟨b⟩ ⩽ G.

For g1 , g2 ∈ K, g1 g2 b = (g1 b)bd−1 (g2 b) ∈ C and g1−1 b = b(g1 b)d−1 b ∈ C (valid k-ary products using
bd = 1G and (g1 b)d = 1G ), so K ⩽ H0 . Also (bg1 b−1 )b = b(g1 b)bd−1 ∈ C, so conjugation by b (of


ABSORPTION IN n-ARY SEMIGROUPS

7

finite order dividing d) maps K into K and hence normalizes K. Because ⟨b⟩ ∩ H0 = {1G }, we have
M = K ⋊ ⟨b⟩, M ∩ H0 = K, and M ∩ H0 b = Kb = C. Thus C = H iff M = G.
Lemma 4.2 (Solvable-Subgroup Absorption Lemma (♡)). Let G = H0 ⟨b⟩ be a group (finite or
infinite) with normal subgroup H0 ⊴ G, cyclic quotient G/H0 = ⟨bH0 ⟩ ∼
= Cd (d ≥ 1), and z d = 1
for all z ∈ H0 b. Let M ⩽ G be a subgroup containing b such that CH := M ∩ H0 b is absorbed in
the k-ary group H := H0 b (k = d + 1) by an idempotent term t(x1 , . . . , xs ) of admissible length
L = 1 + hd (h ≥ 1). Then M satisfies property (♡):
(♡) Every solvable subgroup S∗ ⩽ G meeting M ∩ H0 b satisfies S∗ ⩽ M .
In particular, every abelian subgroup A ⩽ G normalized by some x ∈ M ∩ H0 b satisfies A ⩽ M .
Proof. Every word in H0 b of length L = 1 + hd evaluates in G to an element of H0 b and defines a
valid k-ary term evaluation in H. First assume A ⩽ H0 is abelian and normalized by x ∈ M ∩ H0 b.
Let a ∈ A. For each 1 ≤ i ≤ s, set
yi := t(x, . . . , x, ax, x, . . . , x) ∈ CH ⊆ M,
with ax in the i-th slot and x elsewhere. Since x normalizes the abelian group A, all conjugates
xj ax−j (0 ≤ j ≤ L − 1) lie in A and pairwise commute. Pushing all copies of x to the right gives
yi =

L−1
Y


(xj ax−j )ci,j xL =

L−1
Y


(xj ax−j )ci,j x,

j=0

j=0

where ci,j ∈ Z≥0 counts the occurrences of xi in t(x1 , . . . , xs ) preceded by exactly j letter occurrences, and xL = x1+hd = x. Because yi , x ∈ M , each wi := yi x−1 lies in MP∩ A. As i runs
over {1, . . . , s}, each position j ∈ {0, . . . , L − 1} of t holds a unique variable, so si=1 ci,j = 1. By
commutativity of A,
s
Y

wi =

L−1
Y

(xj ax−j ) = (ax)L x−L = (ax)x−1 = a,

j=0

i=1

L−1 j
x , (ax)d = 1, and xd = 1. Hence a ∈ M , so A ⩽ M .
using (ax)L =
j=0 x ax
We now prove (♡) by induction on the derived length ℓ of S0 := S∗ ∩H0 . Pick x ∈ S∗ ∩(M ∩H0 b).
Since xH0 = bH0 generates G/H0 , S∗ = S0 ⟨x⟩. If ℓ = 0, then S0 = {1} ⩽ M and S∗ = ⟨x⟩ ⩽ M .
(ℓ−1)
For ℓ ≥ 1, let A := S0
be the last nontrivial derived subgroup of S0 . Then A ⩽ H0 is
characteristic in S0 (hence normalized by x) and abelian, so A ⩽ M . Pass to S ∗ := S∗ /A with
S 0 := S0 /A (derived length ℓ − 1), x := xA, and M := (M ∩ S∗ )/A (well-defined since A ⩽ M ∩ S∗ ).
Then S 0 ⊴ S ∗ , S ∗ /S 0 = ⟨xS 0 ⟩ ∼
= Cd (if xj ∈ A ⩽ H0 then d | j), (ḡx̄)d = 1, and t absorbs M ∩ S 0 x̄
in S 0 x̄. By induction, S 0 ⩽ M , whence S0 ⩽ M and S∗ = S0 ⟨x⟩ ⩽ M .
Finally, if A ⩽ G is any abelian subgroup normalized by x ∈ M ∩ H0 b, then S∗ := ⟨A, x⟩ is
solvable (abelian-by-cyclic) and contains x ∈ M ∩ H0 b, so A ⩽ S∗ ⩽ M .
□

Q


−j L

5. Resolution of Finite, Locally Finite, Locally Solvable, Idempotent Ternary,
and Idempotent Quaternary Classes
Theorem 5.1 (Finite Solvable-Subgroup Absorption Theorem). Let G be a finite group, let H ⊴ G
be a normal subgroup with cyclic quotient G/H = ⟨bH⟩, and let M ⩽ G be a subgroup containing
b. Assume property (♡):
∀S∗ ⩽ G,
Then M = G.


S∗ solvable ∧ S∗ ∩ M ∩ Hb ̸= ∅ =⇒ S∗ ⩽ M.


8

LLUIS ERIKSSON

Proof. Suppose to the contrary that M < G, and choose a counterexample (G, H, b, M ) of minimum
order |G|. Note H ̸= 1 (else G = ⟨b⟩ ⩽ M ). Put X := Hb and K := M ∩ H. Since b ∈ M and
G/H = ⟨bH⟩, we have M H = G, so |M |/|K| = |G|/|H|, and M ∩ X = Kb has size |K|.
Step 1: Every proper subgroup meeting M ∩ X lies in M . Let Q < G and pick x ∈ Q ∩ M ∩ X.
Set HQ := Q ∩ H ⊴ Q and MQ := Q ∩ M ⩽ Q. Because xH = bH generates G/H, the injection
Q/HQ ,→ G/H is surjective, so Q/HQ = ⟨xHQ ⟩. Also HQ x = Q ∩ X (if y ∈ Q ∩ X then
yx−1 ∈ Q ∩ H = HQ ). Since x ∈ MQ , (Q, HQ , x, MQ ) inherits (♡). By minimality of |G|, MQ = Q,
i.e., Q ⩽ M . In particular, since b ∈ M ∩ X, M is maximal in G.
Step 2: G has no nontrivial normal p-subgroup contained in H. Suppose 1 ̸= P ⊴ G is a p-subgroup
with P ⩽ H. Then P ⟨b⟩ is solvable and contains b ∈ M ∩ X, so P ⩽ M by (♡). Form G := G/P ,
H := H/P ⊴ G, b := bP , and M := M/P . Then G/H = ⟨bH⟩ and b ∈ M < G. Since P ⩽ H ∩ M ,
we have M ∩ Hb = (M ∩ Hb)/P , and the full preimage in G of any solvable subgroup of G meeting
M ∩ Hb is solvable (extension of the p-group P by a solvable group) and meets M ∩ Hb, hence lies
in M . Thus (G, H, b, M ) is a strictly smaller counterexample, contradicting minimality.
Step 3: NG (M ) = M . Because M is maximal in G, either NG (M ) = M or M ⊴ G. Suppose
M ⊴ G; then K = M ∩ H ⊴ G.
• If K ̸= 1, pick a prime p | |K| and P ∈ Sylp (K). By the Frattini argument, G = KNG (P ).
By Step 2, NG (P ) < G. Writing b = kx (k ∈ K, x ∈ NG (P )), we get x = k −1 b ∈
NG (P ) ∩ M ∩ X. By Step 1, NG (P ) ⩽ M , so G = KNG (P ) ⩽ M , contradiction.
• If K = 1, then [M, H] ⩽ M ∩ H = 1. Thus b ∈ M centralizes every h ∈ H, so ⟨b, h⟩
is abelian (solvable) and contains b ∈ M ∩ X. By (♡), H ⩽ M , so G = H⟨b⟩ ⩽ M ,
contradiction.
Hence NG (M ) = M .
Step 4: The conjugates of M partition X. Since G/H is abelian, X = Hb is invariant under
conjugation by G. For every g ∈ G, (G, H, bg , M g ) satisfies (♡) with Hbg = X, so Step 1 holds
relative to M g . If two conjugates M g1 , M g2 share an element of X, then M g2 < G meets M g1 ∩
X, giving M g2 ⩽ M g1 and hence M g1 = M g2 . Thus distinct conjugates have pairwise disjoint
intersections with X. By Step 3 there are [G : M ] distinct conjugates, each meeting X in |K|
elements, so
[
|G|
|K| = |H| = |X|,
(M g ∩ X) = [G : M ] · |K| =
|M
|
g∈G
whence X =

S

g∈G (M

g ∩ X).

Step 5: Contradiction via Sylow subgroups of H. For any prime p | |H|, choose P ∈ Sylp (H). By
the Frattini argument, G = HNG (P ). Writing b = hx (h ∈ H, x ∈ NG (P )), we get x = h−1 b ∈
NG (P ) ∩ X. By Step 4, x ∈ M g ∩ X for some g ∈ G. By Step 2, NG (P ) < G. Applying Step 1
relative to M g gives NG (P ) ⩽ M g , hence P ⩽ M g ∩ H = K g , so |H|p = |P | | |K|. Since this holds
for every prime divisor p of |H|, we obtain |H| | |K|, hence K = H, H ⩽ M , and G = H⟨b⟩ ⩽ M ,
contradicting M < G.
□
Proof of Theorem 1.1. Part (a) is Proposition 2.1. For part (b), (2) ⇒ (3) and (3) ⇒ (1) hold
by [1, proof of Theorem 3.2]. Case (i) (n = 2) is [1, Theorem 2.1].
Assume now that n ≥ 3 and ∅ ̸= B < A with B ⊴ A (via an absorbing term of length ℓ > 1).
Choose an admissible integer k ≥ 3 with k ≡ 1 (mod n − 1) and ak ≈ a on A (taking k = ℓ in
cases (ii), (iii); the specified k in (iv); k = 3 in (v); and k = 4 in (vi)). By Proposition 2.1(3), pass
to the idempotent k-ary reduct Ak = (A, fk ) (d := k − 1 ≥ 2), with an absorbing term of admissible
length L ≡ 1 (mod d). By Theorem 4.1 and Lemma 4.2, it suffices to show that for every H-class
H = H0 b meeting B, every subgroup M ⩽ G = ⟨H⟩ containing b and satisfying (♡) equals G.


ABSORPTION IN n-ARY SEMIGROUPS

9

(ii) A finite. Since H0 bijects with H0 b ⊆ A and |G/H0 | = d < ∞, G is finite. Theorem 5.1
gives M = G.
(iii) A locally finite. Under the bijection H0 → H0 b, g 7→ gb, kernel multiplication and inversion
are given by (u, v) 7→ ubd−1 v and u 7→ bud−1 b (both valid k-ary term operations). Hence any
finitely generated subgroup F ⩽ H0 lies inside the image of a finitely generated subalgebra of Ak
containing b, which is finite because A is locally finite. Thus H0 is locally finite, so case (iv) applies.
(iv) Each H-class meeting B has H0 locally finite or locally solvable. Fix an H-class H = H0 b
meeting B and any g ∈ H0 . Put F := ⟨bj gb−j : 0 ≤ j < d⟩ ⩽ H0 . Since bd = 1, b normalizes F ,
and GF := F ⟨b⟩ satisfies F ⊴ GF , GF /F = ⟨bF ⟩, and GF ∩ H0 = F (as ⟨b⟩ ∩ H0 = {1}).
• If H0 is locally finite, then F is finite, hence GF is finite. Since (GF , F, b, M ∩ GF ) inherits (♡), Theorem 5.1 yields M ∩ GF = GF , so g ∈ M .
• If H0 is locally solvable, then F is solvable (being finitely generated inside H0 ), so GF is
solvable (extension of F by a cyclic group) and contains b ∈ M ∩ H0 b. By (♡), GF ⩽ M ,
so g ∈ M .
Since g ∈ H0 was arbitrary, G = H0 ⟨b⟩ ⩽ M .
(v) Idempotent ternary semigroups (n = 3, a3 ≈ a). With k = 3, we have d = 2, b2 = 1, and
(gb)2 = 1 for all g ∈ H0 . Let σ := Int(b)|H0 ∈ Aut(H0 ), so σ(g) = bgb−1 ∈ H0 . Then gσ(g) =
(gb)2 b−2 = 1, so σ(g) = g −1 for all g ∈ H0 . Because σ is a homomorphism, (g1 g2 )−1 = g1−1 g2−1
while also (g1 g2 )−1 = g2−1 g1−1 . Hence H0 is abelian (thus locally solvable), and (iv) gives M = G.
(vi) Idempotent quaternary semigroups (n = 4, a4 ≈ a). With k = 4, we have d = 3, b3 = 1, and
(gb)3 = 1 for all g ∈ H0 . Let σ := Int(b)|H0 ∈ Aut(H0 ), so σ(g) = bgb−1 ∈ H0 , σ 3 = id, and
gσ(g)σ 2 (g) = (gb)3 b−3 = 1

(∀g ∈ H0 ).

Replacing g by g −1 yields g −1 σ(g)−1 σ 2 (g)−1 = 1, and taking inverses gives σ 2 (g)σ(g)g = 1. Comparing the two expressions for σ 2 (g) yields (gσ(g))−1 = σ 2 (g) = (σ(g)g)−1 , so [g, σ(g)] = 1. Applying σ cyclically shows that g, σ(g), and σ 2 (g) pairwise commute. Hence Ag := ⟨g, σ(g), σ 2 (g)⟩ ⩽ H0
is abelian and normalized by b, so Ag ⟨b⟩ is solvable (abelian-by-cyclic) and contains b ∈ M ∩ H0 b.
By (♡), g ∈ Ag ⩽ M . Since g ∈ H0 was arbitrary, M = G.
□
Remark 5.2 (Remaining open case). By Theorem 1.1, the only remaining open case of Bašić’s
Conjecture 3.1 (for ∅ ̸= B < A) is that of an infinite n-ary semigroup where, for every admissible
k > 1 with k ≡ 1 (mod n − 1) and ak ≈ a (necessarily k ≥ 5), some H-class meeting B in Ak has
a covering kernel H0 that is neither locally finite nor locally solvable. In particular, when k = 5
(d = 4), every x ∈ H0 b induces αx := Int(x)|H0 ∈ Aut(H0 ) with αx4 = id and gαx (g)αx2 (g)αx3 (g) = 1
for all g ∈ H0 . At least one αx must have exact order 4: otherwise αx2 = id for all x ∈ H0 b, so
(gb)2 and b2 centralize H0 , giving gσ(g) = (gb)2 b−2 ∈ Z(H0 ); then σ = Int(b)|H0 induces inversion
on H0 /Z(H0 ), forcing H0 /Z(H0 ) abelian and hence H0 nilpotent of class at most 2 (solvable), a
contradiction.
Acknowledgments
The author is grateful to an anonymous referee whose thorough audits identified errors in earlier
drafts, contributed the elementary Sylow-Frattini proof of Theorem 5.1, the commuting-orbit argument for idempotent quaternary semigroups, the witness-length adjustment in Proposition 2.1(3a),
and the exact-order-four observation in the final remark. No external funding is declared.
Appendix A. Supporting Verification Artifacts and Lean 4 Audit Table
No theorem in Sections 2 through 5 relies on computer verification or Lean for its proof. The
companion repository provides three supporting verification layers:


10

LLUIS ERIKSSON

(a) Integer and tuple Python checks (src/verify_zero_float.py): Written using only integer,
tuple, set, and permutation arithmetic (standard library imports only). Syntactic AST
verification records float_calls = 0, float_consts = 0, and true_divs = 0 (certifying
only the script’s own syntax). It verifies:
• the degenerate counterexample on (Z>0 , +n ) for n ∈ {2, 3, 4, 5, 6};
• the positive graded parity cover of S3 (n = k = 3, |S0+ | = |S1+ | = 3, a3 = a; adjoining
the fresh identity gives |S0 | = 4);
• a 16-element positive graded rectangular-band semilattice cover on {0, 1}4 , with
multiplication (l1 , x1 , y1 , g1 )(l2 , x2 , y2 , g2 ) = (min(l1 , l2 ), lx , ry , (g1 + g2 ) mod 2) where
(lx , ry ) = (x1 , y1 ) if l1 < l2 , (x2 , y2 ) if l2 < l1 , and (x1 , y2 ) if l1 = l2 (|S0+ | = |S1+ | = 8,
a3 = a on S1+ , meet GLB verified; adjoining the fresh identity gives |S0 | = 9);
• the Heisenberg group over F3 (order 27, nilpotency class 2, derived subgroup order 3)
for (n, k) = (4, 4);
• bounded solvable-subgroup absorption closures reaching the full group G in S5 (outer
orders 2, 4, 6, |G| = 120), S6 (outer order 2, |G| = 720), PGL(2, 7) (outer orders 2, 6, 8,
|G| = 336), PGL(2, 9) (outer order 2, |G| = 720), PGL(2, 11) (66 outer involutions,
|G| = 1320), M10 (outer-coset counts: 180 elements of order 4 and 180 elements of
order 8, |G| = 720), and P ΓL(2, 8) (opposite Borels of order 56 in the linear subgroup
PSL(2, 8), |G| = 1512).
The test suite tests/test_basic.py executes under pytest -W error (4 tests).
(b) High-precision numerical consistency check (src/hp_check.py): Evaluates 8 rational
group-index identities at 50-digit precision using mpmath (arbitrary-precision floating
point), checking that each absolute difference vanishes at that precision. This is a
numerical consistency check, not an exact rational proof.
(c) Pure-Init Lean 4.36.0 formalization (lean/BasicConjecture.lean, 755 lines): Built
without Mathlib under -DwarningAsError=true, with zero sorry and zero custom axioms;
audited by AuditAxioms.lean (40 declarations) and checked via lake env leanchecker
–fresh BasicConjecture. Lean formalizes the abstract graded periodic cover kernel
(GradedCover, PeriodicCover), the abstract group-theoretic kernels (Grp, including
ternary_idempotent_abelian), the arithmetic witness degenerate_full_subsemigroup
(stated on Nat, with witness a = 1 ∈ Z>0 ), and three concrete model instances
(trivialCover, boolSemilatticeCover, z2TernaryCover). Lean does not formalize
the graded cover construction, bicyclic exclusion, Theorem 4.1, Lemma 4.2, Theorem 5.1,
or the (n, k) = (4, 4) theorem.
Lean 4.36.0 audited declarations and statement summaries. Table 1 lists all 40 declarations audited in lean/AuditAxioms.lean, their exact standard axiom dependencies reported by
Lean 4.36.0, and accurate summaries of their formalized statements (including required hypotheses). All 40 depend only on subsets of {propext, Classical.choice, Quot.sound}: 15 declarations
depend on no axioms, 14 on propext only, 1 on {propext, Quot.sound}, and 10 on all three.
Table 1: All 40 audited declarations in lean/AuditAxioms.lean (Lean 4.36.0,
Pure-Init, -DwarningAsError=true).
Declaration

Axioms

Statement summary

BasicConjecture.GradedCover.d_ge_m
BasicConjecture.GradedCover.d_pos
BasicConjecture.GradedCover.d_mod_m
BasicConjecture.GradedCover.pow_add
BasicConjecture.GradedCover.pow_comm
BasicConjecture.GradedCover.grade_pow
BasicConjecture.GradedCover.grade_pow_d

none
none
propext
propext
propext
propext
propext

d = rm ≥ m
d≥1
d mod m = 0
xj+k = xj xk
xj xk = xk xj
gr(xk ) = kgr(x) mod m
gr(xd ) = 0


ABSORPTION IN n-ARY SEMIGROUPS

11

Declaration

Axioms

Statement summary

BasicConjecture.PeriodicCover.JLeq_refl
BasicConjecture.PeriodicCover.JLeq_trans
BasicConjecture.PeriodicCover.JEquiv_refl
BasicConjecture.PeriodicCover.JEquiv_symm
BasicConjecture.PeriodicCover.JEquiv_trans
BasicConjecture.PeriodicCover.idem_pow_d

x ≤J x
x ≤J y ≤J z ⇒ x ≤J z
xJ x
xJ y⇒yJ x
xJ yJ z⇒xJ z
(ad )2 = ad (a ∈ S1 )

BasicConjecture.PeriodicCover.h_class_sandwich

none
propext
none
none
propext
propext,
Classical.choice,
Quot.sound
propext
none
propext,
Classical.choice,
Quot.sound
propext,
Classical.choice,
Quot.sound
propext,
Classical.choice,
Quot.sound
propext,
Classical.choice,
Quot.sound
propext,
Classical.choice,
Quot.sound
none
propext,
Classical.choice,
Quot.sound
propext,
Classical.choice,
Quot.sound
propext,
Classical.choice,
Quot.sound
none

BasicConjecture.PeriodicCover.j_downward_closed_implies_cond3

none

BasicConjecture.PeriodicCover.h_class_closure

propext

BasicConjecture.PeriodicCover.meet_in_j_downward_closed

BasicConjecture.PeriodicCover.split_around_b
BasicConjecture.PeriodicCover.cond2_implies_cond3_grade0

propext,
Classical.choice,
Quot.sound
propext
propext

BasicConjecture.Grp.inv_unique
BasicConjecture.Grp.inv_mul_rev
BasicConjecture.Grp.inv_inv
BasicConjecture.Grp.ternary_idempotent_abelian

none
propext
none
propext

BasicConjecture.Grp.orbit_product_closure

none

BasicConjecture.Grp.coset_absorption_to_subgroup

none

BasicConjecture.Grp.involution_kill

propext

BasicConjecture.Grp.bezout_closure

none

BasicConjecture.PeriodicCover.pow_d_mul_self
BasicConjecture.PeriodicCover.self_mul_pow_d
BasicConjecture.PeriodicCover.louvre_swap

BasicConjecture.PeriodicCover.louvre_equation

BasicConjecture.PeriodicCover.sandwiched_leq_meet

BasicConjecture.PeriodicCover.louvre_meet_glb

BasicConjecture.PeriodicCover.meet_comm

BasicConjecture.PeriodicCover.meet_idem
BasicConjecture.PeriodicCover.meet_assoc

BasicConjecture.PeriodicCover.meet_eq_nm1

BasicConjecture.PeriodicCover.ba_leq_meet

ad a = a (a ∈ S1 )
aad = a (a ∈ S1 )
ga J ag (g ∈ S0 , a ∈ S1 )

e2 = e, eg ′ = e, αy = e, g ′ ∈
S0 , α ∈ S1 ⇒ e ≤J αg ′
ad ubd ≤J abd (a, b ∈ S1 , u ∈ S0 )

a, b, c ∈ S1 , c ≤J a, b ⇒ c ≤J
abd
a, b ∈ S1 ⇒ abd J bad

a ∈ S1 ⇒ aad J a
a, b, c ∈ S1 ⇒ (abd )cd J a(bcd )d

a, b ∈ S1 ⇒ abm J abd

a, b ∈ S1 ⇒ ba ≤J abd

ez y = y, y ′ ez = y ′ , w :=
ybd−1 y ′ ⇒ ez w = w = wez
J -downward B on S1 , B(b),
gr(ubv) = 1 mod m ⇒ B(ubv)
x ∈ S1 , ex z1 = z1 , z2 ex =
z2 , p := z1 xd−1 z2 ⇒ ex x = x =
xex ∧ ex p = p = pex
J -downward B on S1 , a, b ∈ S1 ,
B(b) ⇒ B(abd ) ∧ B(bd a)
b ∈ S1 ⇒ b = bd bbd
pred. B on S w. B(b), b ∈
S1 , u, v ∈ S0 , left/right bd -abs. &
3-join ⇒ B(ubv)
ab = 1 ⇒ b = a−1
(ab)−1 = b−1 a−1
(a−1 )−1 = a
σ hom., ∀a, aσ(a) = 1 ⇒ H
abelian
K submonoid, ∀x ∈ ws, K(x) ⇒
K(prod(ws))
M subgrp., (s ∈ H0 , x ∈ M ∩
H0 b ⇒ sx ∈ M ) ⇒ s ∈ M
x ∈ M ∩ T b, x2 = 1, dihedral abs.
on T b ⇒ gxg −1 ∈ M
K pow-closed, g u , g v ∈ K, ua +
vb = 1 ⇒ g ∈ K


12

LLUIS ERIKSSON

Declaration

Axioms

Statement summary

BasicConjecture.Grp.any_borel_kill

none

BasicConjecture.degenerate_full_subsemigroup

propext,
Quot.sound

M subgrp., B0 ⊆ M, x ∈ M, u ∈
B0 , (u−1 x ∈ M ⇒ B0− ⊆ M ) ⇒
B0 , B0− ⊆ M
on N: a = a and ∀k > 1, k · 1 ̸= 1

Reproducibility. All companion files are stored with LF line endings and verified against
SHA256SUMS in the public repository:
https://github.com/lluiseriksson/basic-nary-absorption-2026
sha256sum -c SHA256SUMS
(
cd lean &&
lake build &&
lake env lean AuditAxioms.lean &&
lake env leanchecker --fresh BasicConjecture
)
python3 src/verify_zero_float.py
python3 src/hp_check.py
pytest -W error -v
python3 check_tex_parity.py
References
[1] B. Bašić, On absorption in semigroups and n-ary semigroups, Logical Methods in Computer Science 11(2:15)
(2015), 1-13, arXiv:1504.02899.
[2] J. Daengsaen and S. Leeratanavalee, Semilattices of simple and regular n-ary semigroups, Semigroup Forum 107
(2023), 294-314.
[3] W. A. Dudek and V. V. Mukhin, Free covering semigroups of topological n-ary semigroups, Quasigroups and
Related Systems 22 (2014), 67-70.
[4] E. L. Post, Polyadic groups, Trans. Amer. Math. Soc. 48 (1940), 208-350.
Independent Researcher
Email address: contact@airr.science
