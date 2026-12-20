# Rigidity of Symmetric Rees Quotients and Exact Decidability of Numerical Semigroup Quotients

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7HWGK60J479MYTW3/](https://airr.science/papers/ARR-2026-7HWGK60J479MYTW3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7HWGK60J479MYTW3/ARR-2026-7HWGK60J479MYTW3-v1.pdf](https://airr.science/papers/ARR-2026-7HWGK60J479MYTW3/ARR-2026-7HWGK60J479MYTW3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7HWGK60J479MYTW3` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem185
- **AIRR-RATING-1.4 Screening:** 7.29/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267hwgk60j479mytw3.v1](https://n2t.net/ark:/77985/a1arr20267hwgk60j479mytw3.v1)

## How to Cite

> Lluis Eriksson (2026). Rigidity of Symmetric Rees Quotients and Exact Decidability of Numerical Semigroup Quotients. AIRR.SCIENCE, ARR-2026-7HWGK60J479MYTW3 (v1). https://airr.science/papers/ARR-2026-7HWGK60J479MYTW3/

```bibtex
@article{arr_2026_7hwgk60j479mytw3,
  author  = {Lluis Eriksson},
  title   = {{Rigidity of Symmetric Rees Quotients and Exact Decidability of Numerical Semigroup Quotients}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7HWGK60J479MYTW3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7HWGK60J479MYTW3/},
}
```

## Abstract

We resolve Conjecture~6.2 (for proper symmetric numerical semigroups, and for all symmetric numerical monoids under the monoid convention) and Questions~6.4 and~6.5 of Delgado and Fernandes (Portugaliae Mathematica 70 (2013), pp.\ 93 to 112; arXiv:1210.2910) on Rees quotients of numerical semigroups. Following the authors' semigroup convention S (without 0), write S^0 = S \0\, F(S) for the Frobenius number, c(S) = F(S)+1 for the conductor, and Q(S) = (S [1, F(S)]) \ \ for the conductor Rees quotient (S, I_c(S)). First, we prove that for all proper symmetric numerical semigroups S_1, S_2, Q(S_1) Q(S_2) implies S_1 = S_2, via the intrinsic non-annihilating count d_Q(x) = |\y Q \ \: x y \| and the exact inversion formula s_i = n + i - 1 - d_Q(s_i) (n = |Q(S)| = (F(S)+1)/2). If the improper semigroup is included, Q() = Q(2, 3) = \ \ is the sole collision; in the monoid convention Q^0(S), even is separated. Second, we prove the analogous rigidity theorem for all proper pseudo-symmetric numerical semigroups (F(T) = 2n even), yielding t_i = n + i - 1 - d_Q(t_i) + 1_d_Q(t_i) < i. Thus every isomorphism class of conductor Rees quotients of proper irreducible numerical semigroups contains at most one symmetric and at most one pseudo-symmetric semigroup. We exhibit an infinite family of symmetric and pseudo-symmetric collisions (m 3) and a non-isomorphic pair sharing the same d-sequence at n = 10, shown minimal by exhaustive census. Third, we prove that every automorphism of Q(S) for symmetric S (F(S) 3) preserves each d-level set, each a contiguous block of integers. Fourth, we answer Questions~6.4 and~6.5 affirmatively by characterizing the class (proper ideals I_S S; the trivial ideal I_S = S yields the unique singleton quotient \ \) via three linear-algebraic conditions (C1), (C2), and (C3) (proving also that (C3) implies (C1)), giving a deterministic moment-curve const

## Full Text

AIRR.SCIENCE · ARR-2026-7HWGK60J479MYTW3 v1 [Mathematics] 19 Dec 2026

RIGIDITY OF SYMMETRIC REES QUOTIENTS AND EXACT
DECIDABILITY OF NUMERICAL SEMIGROUP QUOTIENTS
LLUIS ERIKSSON
Abstract. We resolve Conjecture 6.2 (for proper symmetric numerical semigroups, and for
all symmetric numerical monoids under the monoid convention) and Questions 6.4 and 6.5 of
Delgado and Fernandes (Portugaliae Mathematica 70 (2013), pp. 93 to 112; arXiv:1210.2910) on
Rees quotients of numerical semigroups. Following the authors’ semigroup convention S ⊆ N
(without 0), write S 0 = S ∪ {0}, F (S) for the Frobenius number, c(S) = F (S) + 1 for the
conductor, and Q(S) = (S ∩ [1, F (S)]) ∪ {∞} for the conductor Rees quotient rqns(S, Ic(S) ).
First, we prove that for all proper symmetric numerical semigroups S1 , S2 ⊊ N, Q(S1 ) ∼
= Q(S2 )
implies S1 = S2 , via the intrinsic non-annihilating count dQ (x) = |{y ∈ Q \ {∞} : x ⊕ y ̸= ∞}|
and the exact inversion formula si = n + i − 1 − dQ (si ) (n = |Q(S)| = (F (S) + 1)/2). If
the improper semigroup N is included, Q(N) = Q(⟨2, 3⟩) = {∞} is the sole collision; in the
monoid convention Q0 (S), even N is separated. Second, we prove the analogous rigidity
theorem for all proper pseudo-symmetric numerical semigroups (F (T ) = 2n even), yielding
ti = n + i − 1 − dQ (ti ) + 1dQ (ti )<i . Thus every isomorphism class of conductor Rees quotients
of proper irreducible numerical semigroups contains at most one symmetric and at most one
pseudo-symmetric semigroup. We exhibit an infinite family of symmetric and pseudo-symmetric
collisions (m ≥ 3) and a non-isomorphic pair sharing the same d-sequence at n = 10, shown
minimal by exhaustive census. Third, we prove that every automorphism of Q(S) for symmetric
S ⊊ N (F (S) ≥ 3) preserves each d-level set, each a contiguous block of integers. Fourth, we
answer Questions 6.4 and 6.5 affirmatively by characterizing the class RQNS (proper ideals IS ⊊ S;
the trivial ideal IS = S yields the unique singleton quotient {∞}) via three linear-algebraic
conditions (C1), (C2), and (C3) (proving also that (C3) implies (C1)), giving a deterministic
moment-curve construction of (S, IS ), and proving RQNS ∈ coNP. We demonstrate the nonredundancy of (C3) with explicit cancellative class-3 and class-4 obstructions. Finally, we prove
that the cutting-point subclass CQNS lies in P and prove that a 4-element witness is minimal
separating CQNS ⊊ RQNS.
Verification layers (analytical proofs, exact zero-float Python checks, and a Pure-Init
Lean 4.36.0 formalization of core rigidity theorems and certificates) are explicitly separated in
Section 1.2 and Appendix A.

1. Introduction and Exact Conventions
In their study of finite semigroups arising from numerical semigroups, Delgado and Fernandes [1] introduced the class RQNS of Rees quotient numerical semigroups, the cutting-point
subclass CQNS ⊆ RQNS, and the conductor quotients S/Ic(S) . On the basis of exhaustive
computations for Frobenius numbers up to 10, they formulated the following conjecture and two
decidability questions in Section 6 of [1]:
• Conjecture 6.2. Distinct symmetric numerical semigroups yield non-isomorphic quotient numerical semigroups.
• Question 6.4. Given a finite commutative nilpotent semigroup Q, construct effectively
a numerical semigroup S and an ideal IS such that Q ∼
= S/IS , if such a pair exists.
• Question 6.5. Is RQNS decidable?
This paper resolves Conjecture 6.2 for all proper symmetric numerical semigroups S ⊊ N (as
well as all symmetric numerical monoids including N0 under the monoid convention, and identifies
the exact edge collision Q(N) = Q(⟨2, 3⟩) = {∞} if N is retained in the non-monoid convention)
Date: December 2026.
2020 Mathematics Subject Classification. 20M14, 20M05, 03D40, 11D07.
Key words and phrases. numerical semigroup, Rees quotient, symmetric numerical semigroup, pseudo-symmetric
numerical semigroup, decidability, linear programming.
1


2

LLUIS ERIKSSON

and answers Questions 6.4 and 6.5 affirmatively. We also establish pseudo-symmetric rigidity,
prove an invariant d-level-set embedding for automorphism groups of symmetric conductor
quotients, and prove that CQNS ∈ P.
Literature status. Based on our December 2026 search of arXiv, EMS Press citations of [1]
(doi:10.4171/PM/1927), and standard open-problem registries, we found no intervening proof
of Conjecture 6.2 or complete algorithmic resolution of Questions 6.4 and 6.5 prior to this
manuscript.
1.1. Conventions and Definitions. Following [1], a numerical semigroup is a co-finite subsemigroup S ⊆ N = {1, 2, 3, . . . } under addition. We write S 0 = S ∪ {0} ⊆ N0 for the
associated numerical monoid, and for any integer a ≥ 1 we use the shorthand {a1 , . . . , at , a> } =
{a1 , . . . , at } ∪ {m ∈ N : m ≥ a}. A numerical semigroup S is proper if S ⊊ N. Its Frobenius
number is F (S) = max(N0 \ S 0 ) (with F (N) = −1), and its conductor is c(S) = F (S) + 1 (with
c(N) = 0). Note that every proper numerical semigroup satisfies F (S) ≥ 1 and c(S) ≥ 2.
A numerical semigroup S is irreducible if it cannot be written as the intersection of two
numerical semigroups properly containing it. Following [2], for proper S ⊊ N:
(1) S is symmetric if F (S) ≥ 1 is odd and, for every x ∈ [0, F (S)], x ∈ S 0 ⇐⇒ F (S)−x ∈
/ S0.
0
In particular, |S ∩ [0, F (S)]| = (F (S) + 1)/2. (If one extends this condition to N via
F (N) = −1, it holds vacuously with c(N) = 0; we track this edge case explicitly wherever
it arises.)
/ S 0 , and for every x ∈ [0, F (S)] \
(2) S is pseudo-symmetric if F (S) ≥ 2 is even, F (S)/2 ∈
0
0
{F (S)/2}, x ∈ S ⇐⇒ F (S) − x ∈
/ S . In particular, |S 0 ∩ [0, F (S)]| = F (S)/2.
A (proper) ideal of S is a nonempty (proper) subset IS ⊆ S such that IS + S 0 ⊆ IS . Given
an ideal IS , the Rees quotient rqns(S, IS ) = S/IS has underlying set (S \ IS ) ∪ {∞}, where ∞ is
a distinguished absorbing zero (∞ ⊕ q = q ⊕ ∞ = ∞), and for a, b ∈ S \ IS ,
(

a⊕b=

a + b if a + b ∈ S \ IS ,
∞
if a + b ∈ IS .

We say that a finite semigroup Q with zero ∞ is cancellative on surviving products if a ⊕ b =
a⊕c=
̸ ∞ implies b = c for all a, b, c ∈ Q \ {∞} (this is the property proved in Proposition 3.3
of [1]). A finite semigroup Q with zero ∞ is nilpotent if |Qm | = 1 (i.e., Qm = {∞}) for some
integer m ≥ 1; the least such m is its nilpotency class.
For k ∈ N, the ideal determined by the cutting point k is Ik (S) = {x ∈ S : x ≥ k}. Following
the convention of Section 3.3 of [1] that Rees quotients are formed from proper ideals IS ⊊ S
(so |Q| ≥ 2), we define
RQNS = {Q : Q ∼
= S/IS for some numerical semigroup S and proper ideal IS ⊊ S},
CQNS = {Q : Q ∼
= S/Ik (S) for some numerical semigroup S and k ∈ N with Ik (S) ⊊ S}.
(If the trivial ideal IS = S is permitted, it adds exactly one semigroup to both classes, namely
the singleton zero semigroup {∞} = S/S.)
For a proper numerical semigroup S ⊊ N, we have c(S) ≥ 2 and the conductor Rees quotient
is
Q(S) = rqns(S, Ic(S) ) = (S ∩ [1, F (S)]) ∪ {∞}.
(If extended to S = N, since c(N) = 0 we adopt the convention I0 (N) = N and I0 (N0 ) = N0 ,
giving Q(N) = {∞} and Q0 (N) = {∞} of size 1.) For comparison with the monoid convention
(where 0 is included), we write
Q0 (S) = rqns(S 0 , Ic(S) (S 0 )) = (S 0 ∩ [0, F (S)]) ∪ {∞}

(S ⊊ N).

Notice that for S ⊊ N, Ic(S)+1 (S) = {x ∈ S : x > c(S)} is strictly contained in Ic(S) (S)
(since c(S) ∈ Ic(S) (S) \ Ic(S)+1 (S)); we denote the resulting larger quotient by Q≤c (S) =
(S ∩ [1, c(S)]) ∪ {∞} in Section 4. As noted in Section 6.3 of [1], the finite part of Q(S) for
S ⊊ N is S ∩ [1, F (S)]; for instance, the pseudo-symmetric semigroup {3, 6, 8, 9, 11> } (which has
F = 10 and c = 11) gives the conductor quotient {3, 6, 8, 9, ∞}.


RIGIDITY AND DECIDABILITY OF NUMERICAL SEMIGROUP REES QUOTIENTS

3

1.2. Scope of Verification. We separate our evidence into three distinct layers:
(1) Analytical proofs (all parameters). Theorems 2.1, 3.1, 5.2, and 6.1, Propositions 4.1,
3.3, and 5.1, and Corollary 3.2 are proved analytically for all parameters (with the sole
exception that the minimality and uniqueness of the n = 10 pair in Proposition 3.3(b) is
established by exhaustive finite census rather than analytically).
(2) Exact finite computations. The repository scripts verify_zero_float.py (in src/,
AST audit (0, 0, 0)), hp_check.py (50-digit mpmath check), check_tex_parity.py, and
test_rqns.py (in tests/, pytest -W error) verify the finite censuses, Table 1, and
explicit witnesses summarized in Appendix A. No analytical proof relies on floating-point
arithmetic or finite censuses.
(3) Lean 4.36.0 formalization. The repository module RqnsResolution.lean (Pure-Init,
zero Mathlib, -DwarningAsError=true, verified by leanchecker –fresh) machinechecks 40 declarations audited in AuditAxioms.lean. Table 2 in Appendix A lists
every declaration, its exact mathematical scope (explicitly distinguishing general alln theorems from specific witnesses), and its exact axiom dependencies (all within
{propext, Classical.choice, Quot.sound}). Note that general proofs of Theorem 5.2 (conditions (C1) to (C3), moment curve, coNP) and Theorem 6.1(a)-(b) (CQNS ∈ P) are
analytical only and are not formalized in Lean.
2. Symmetric Rigidity (Conjecture 6.2)
Let Q be a finite semigroup with a zero element ∞. Write Q∗ = Q \ {∞}. For every x ∈ Q∗ ,
define the intrinsic non-annihilating count
(1)

dQ (x) = |{y ∈ Q∗ : x ⊕ y ̸= ∞}|.

Any zero element of a semigroup is unique: if z and z ′ are both absorbing, then z = z ⊕ z ′ = z ′ .
∼
Hence any semigroup isomorphism φ : Q1 −
→ Q2 maps the zero of Q1 to the zero of Q2 and
∗
∗
restricts to a bijection Q1 → Q2 satisfying
(2)

dQ1 (x) = dQ2 (φ(x))

(∀x ∈ Q∗1 ).

In particular, the multiset {dQ (x) : x ∈ Q∗ } is an isomorphism invariant of Q.
For a proper numerical semigroup S ⊊ N and Q = Q(S) = (S ∩ [1, F (S)]) ∪ {∞}, we have
∗
Q = S ∩ [1, F (S)] and
dQ(S) (s) = |{t ∈ S ∩ [1, F (S)] : s + t ≤ F (S)}| = |S ∩ [1, F (S) − s]|.
For the monoid quotient Q0 (S) = (S 0 ∩[0, F (S)])∪{∞}, writing d0Q0 (S) (s) = |{t ∈ S 0 ∩[0, F (S)] :
s + t ≤ F (S)}| = |S 0 ∩ [0, F (S) − s]|, we have d0Q0 (S) (s) = dQ(S) (s) + 1 for every s ∈ S ∩ [1, F (S)].
Theorem 2.1 (Delgado and Fernandes, Conjecture 6.2). Let S1 , S2 ⊊ N be proper symmetric
numerical semigroups, and let Q(Sj ) = rqns(Sj , Ic(Sj ) ) = (Sj ∩ [1, F (Sj )]) ∪ {∞} for j ∈ {1, 2}.
(a) (Exact inversion formula.) Let S ⊊ N be symmetric with odd Frobenius number F =
F (S) ≥ 1, and set n = (F + 1)/2. Then |Q(S)| = n. Listing S ∩ [1, F ] in strictly
increasing order as s1 < s2 < · · · < sn−1 , we have
(3)

si = n + i − 1 − dQ(S) (si )

(1 ≤ i ≤ n − 1),

and the sequence i 7→ dQ(S) (si ) is weakly decreasing: dQ(S) (s1 ) ≥ · · · ≥ dQ(S) (sn−1 ).
(b) (Rigidity for proper symmetric semigroups.) If Q(S1 ) ∼
= Q(S2 ), then S1 = S2 .
(c) (Edge case N vs. monoid convention.) If the improper semigroup N is included with
I0 (N) = N, then Q(N) = Q(⟨2, 3⟩) = {∞} is the sole collision among all symmetric
numerical semigroups. In the monoid convention Q0 (S) = (S 0 ∩ [0, F (S)]) ∪ {∞} (with
Q0 (N) = {∞} of size 1 via I0 (N0 ) = N0 ), for every proper symmetric S ⊊ N with
S 0 ∩ [0, F (S)] = {s0 < · · · < sn−1 } (s0 = 0) we have si = n + i − d0Q0 (S) (si ) for
0 ≤ i ≤ n − 1, and Q0 (S1 ) ∼
= Q0 (S2 ) =⇒ S1 = S2 holds for all symmetric numerical
semigroups including N.


4

LLUIS ERIKSSON

Proof. (a) Since S ⊊ N is symmetric, F = F (S) ≥ 1 is odd and |S 0 ∩ [0, F ]| = (F + 1)/2 = n ≥ 1.
Because 0 ∈ S 0 , we have |S ∩ [1, F ]| = n − 1, so |Q(S)| = (n − 1) + 1 = n.
Fix i ∈ {1, . . . , n − 1}. Since si ≤ F , 0 ∈ S 0 ∩ [0, F − si ], so
|S 0 ∩ [0, F − si ]| = |S ∩ [1, F − si ]| + 1 = dQ(S) (si ) + 1.
Partitioning [0, F − si ] (cardinality F − si + 1) into S 0 ∩ [0, F − si ] and (N0 \ S 0 ) ∩ [0, F − si ]
gives
F − si + 1 = |S 0 ∩ [0, F − si ]| + |(N0 \ S 0 ) ∩ [0, F − si ]|.
By symmetry of S, for every x ∈ [0, F ] we have x ∈
/ S 0 ⇐⇒ F − x ∈ S 0 . Thus the involution
0
x 7→ F − x maps (N0 \ S ) ∩ [0, F − si ] bijectively onto S 0 ∩ [si , F ] = {si , si+1 , . . . , sn−1 }, which
has cardinality n − i. Substituting F + 1 = 2n yields


2n − si = dQ(S) (si ) + 1 + (n − i),
which rearranges to (3). If 1 ≤ i < j ≤ n − 1, then si < sj , so F − si > F − sj and hence
S ∩ [1, F − sj ] ⊆ S ∩ [1, F − si ], proving dQ(S) (sj ) ≤ dQ(S) (si ).
(b) Assume Q(S1 ) ∼
= Q(S2 ). By (a), n1 = |Q(S1 )| = |Q(S2 )| = n2 ; denote this common
value by n ≥ 1. Then F (S1 ) = F (S2 ) = 2n − 1. If n = 1, then S1 ∩ [1, 1] = S2 ∩ [1, 1] = ∅, so
S1 = S2 = [2, ∞) = ⟨2, 3⟩. If n ≥ 2, then both Q(S1 ) and Q(S2 ) have unique zero element ∞, so
∼
any isomorphism φ : Q(S1 ) −
→ Q(S2 ) satisfies (2). Hence the multisets {dQ(S1 ) (x) : x ∈ Q(S1 )∗ }
and {dQ(S2 ) (y) : y ∈ Q(S2 )∗ } agree. Sorting this common multiset in weakly decreasing order
produces the unique sequence (d1 , . . . , dn−1 ). By part (a), for both j = 1 and j = 2, the i-th
element of Sj ∩ [1, 2n − 1] equals n + i − 1 − di . Hence S1 ∩ [1, 2n − 1] = S2 ∩ [1, 2n − 1]. Since
both semigroups contain all integers ≥ 2n, we conclude S1 = S2 .
(c) For S = N, I0 (N) = N gives Q(N) = {∞} of size 1. For proper symmetric S ⊊ N, part (a)
gives |Q(S)| = (F (S) + 1)/2 = 1 ⇐⇒ F (S) = 1 ⇐⇒ S = ⟨2, 3⟩, so Q(N) = Q(⟨2, 3⟩) = {∞}
is the sole collision.
In the monoid convention, Q0 (N) = {∞} has size 1, whereas every proper symmetric S ⊊ N
has |Q0 (S)| = n + 1 ≥ 2 and unique zero ∞. For 0 ≤ i ≤ n − 1 (with s0 = 0), the involution
x 7→ F − x maps (N0 \ S 0 ) ∩ [0, F − si ] bijectively onto S 0 ∩ [si , F ] = {si , . . . , sn−1 } of size n − i,
giving 2n − si = d0Q0 (S) (si ) + (n − i), i.e., si = n + i − d0Q0 (S) (si ). Weak monotonicity again
recovers S 0 ∩ [0, 2n − 1] and hence S uniquely.
□
Example 2.2. For S = ⟨3, 5⟩ = {3, 5, 6, 8> }, we have F = 7, n = 4, and Q(S)∗ = {3, 5, 6}. The
counts are d(3) = |S ∩ [1, 4]| = 1, d(5) = |S ∩ [1, 2]| = 0, and d(6) = |S ∩ [1, 1]| = 0. From the
sorted sequence (1, 0, 0), (3) recovers s1 = 3, s2 = 5, and s3 = 6.
Remark 2.3 (Lean 4.36.0 scope for Theorem 2.1). In RqnsResolution.lean, the declarations
sym_inversion_add, sym_inversion_formula, sym_monoid_inversion_add, sym_recover_exact,
and delgado_fernandes_conjecture_6_2 formally prove the inversion formulas and uniqueness
for all n ≥ 1 and Boolean predicates satisfying IsSym p n, given mutually inverse maps φ, ψ
between the finite-part lists elemsFrom p_1 1 (2*n_1-1) and elemsFrom p_2 1 (2*n_2-1)
preserving x + y ≤ Fj . The Lean hypothesis abstracts the zero-preservation step of an arbitrary
semigroup isomorphism (proved analytically in Section 2) into an explicit non-annihilationpreserving bijection on finite parts.
3. Pseudo-Symmetric Rigidity and Irreducible Collisions
The same non-annihilating-count method applies to every proper pseudo-symmetric numerical
semigroup, giving a sharp description of all isomorphism classes of conductor Rees quotients of
proper irreducible numerical semigroups.
Theorem 3.1 (Pseudo-symmetric rigidity). Let T ⊊ N be a proper pseudo-symmetric numerical
semigroup with even Frobenius number F = F (T ) ≥ 2, and set n = F/2.
(a) We have |Q(T )| = n. Listing T ∩[1, F ] as t1 < t2 < · · · < tn−1 , for every i ∈ {1, . . . , n−1}:
• ti < n ⇐⇒ dQ(T ) (ti ) ≥ i, in which case ti = n + i − 1 − dQ(T ) (ti );
• ti > n ⇐⇒ dQ(T ) (ti ) < i, in which case ti = n + i − dQ(T ) (ti ).


RIGIDITY AND DECIDABILITY OF NUMERICAL SEMIGROUP REES QUOTIENTS

5

Equivalently, in unified form,
(4)

ti = n + i − 1 − dQ(T ) (ti ) + 1dQ(T ) (ti )<i

(1 ≤ i ≤ n − 1),

and the sequence i 7→ dQ(T ) (ti ) is weakly decreasing.
(b) If T1 , T2 ⊊ N are proper pseudo-symmetric numerical semigroups and Q(T1 ) ∼
= Q(T2 ),
then T1 = T2 .
/ T 0 , and |T 0 ∩ [0, 2n]| = n. Hence
Proof. (a) By pseudo-symmetry, F = 2n ≥ 2 is even, n ∈
|T ∩ [1, 2n]| = n − 1 and |Q(T )| = n. Weak monotonicity of i 7→ dQ(T ) (ti ) holds exactly as in
Theorem 2.1(a) since ti < tj =⇒ [1, F − tj ] ⊆ [1, F − ti ].
Fix i ∈ {1, . . . , n − 1}. Because ti ̸= n, either ti < n or ti > n. Partition [0, 2n − ti ] into
0
T ∩ [0, 2n − ti ] (size dQ(T ) (ti ) + 1) and (N0 \ T 0 ) ∩ [0, 2n − ti ]. The involution x 7→ 2n − x sends
T 0 ∩ [ti , 2n] = {ti , . . . , tn−1 } (size n − i) bijectively onto (N0 \ T 0 ) ∩ [0, 2n − ti ] \ {n}. Since
n ∈ [0, 2n − ti ] ⇐⇒ ti ≤ n ⇐⇒ ti < n and n ∈
/ T 0 , we obtain
|(N0 \ T 0 ) ∩ [0, 2n − ti ]| = (n − i) + 1ti <n .
Thus 2n − ti + 1 = (dQ(T ) (ti ) + 1) + (n − i) + 1ti <n , giving ti = n + i − dQ(T ) (ti ) − 1ti <n . If ti < n,
then n + i − 1 − dQ(T ) (ti ) ≤ n − 1, so dQ(T ) (ti ) ≥ i; if ti > n, then n + i − dQ(T ) (ti ) ≥ n + 1, so
dQ(T ) (ti ) ≤ i − 1 < i. This proves both equivalences and (4).
(b) Isomorphism Q(T1 ) ∼
= Q(T2 ) forces n1 = |Q(T1 )| = |Q(T2 )| = n2 = n, hence F (T1 ) =
F (T2 ) = 2n. For n = 1, T1 = T2 = [3, ∞) = ⟨3, 4, 5⟩. For n ≥ 2, the unique zero ∞ is
preserved, so the weakly decreasing sorted sequences (d1 , . . . , dn−1 ) match, and (4) recovers
T1 ∩ [1, 2n] = T2 ∩ [1, 2n], hence T1 = T2 .
□
Corollary 3.2 (Irreducible isomorphism classes). Every isomorphism class of conductor Rees
quotients Q(S) of proper irreducible numerical semigroups S ⊊ N contains at most one symmetric
semigroup and at most one pseudo-symmetric semigroup (hence has cardinality at most 2).
Moreover, if a proper symmetric S and a proper pseudo-symmetric T satisfy Q(S) ∼
= Q(T ),
then |Q(S)| = |Q(T )| = n, F (S) = 2n − 1, F (T ) = 2n, and S and T share the same sorted
non-annihilating count sequence (d1 , . . . , dn−1 ). (If the improper semigroup N is included,
{N, [2, ∞), [3, ∞)} gives a class of size 3 at the singleton quotient {∞}.)
In contrast to Theorems 2.1 and 3.1, symmetric and pseudo-symmetric semigroups do collide
infinitely often, and sharing the same d-sequence is necessary but not sufficient for isomorphism.
Proposition 3.3 (Infinite collision family and minimal non-isomorphic shared-d pair).
(a) For every integer m ≥ 3, let Sm = [m, 2m − 2] ∪ [2m, ∞) and Tm = [m + 1, 2m − 1] ∪
[2m + 1, ∞). Then Sm is symmetric with F (Sm ) = 2m − 1, Tm is pseudo-symmetric with
F (Tm ) = 2m, and both Q(Sm ) and Q(Tm ) are null semigroups of cardinality m (every
product of two finite elements equals ∞). In particular, Q(Sm ) ∼
= Q(Tm ) for all m ≥ 3
(e.g., via x 7→ x + 1).
(b) For n = 10, let
S = {7, 9, 11, 13, 14, 15, 16, 17, 18, 20> } (F = 19),
T = {7, 9, 12, 14, 15, 16, 17, 18, 19, 21> } (F = 20).
Then S is symmetric, T is pseudo-symmetric, both share the sorted d-sequence (3, 2, 1, 0, 0, 0, 0, 0, 0),
and yet Q(S) ∼
̸ Q(T ).
=
Proof. (a) For m ≥ 3, every sum of two elements of Sm is at least 2m > 2m − 1, and every
sum of two elements of Tm is at least 2m + 2 > 2m + 1, giving closure. For x ∈ [0, 2m − 1],
x = 0 ⇐⇒ 2m − 1 − x = 2m − 1, and for 1 ≤ x ≤ 2m − 2, x ∈ [m, 2m − 2] ⇐⇒ 2m − 1 − x ∈
0 , x = 0 ⇐⇒ 2m − x = 2m, and for
[1, m − 1], so Sm is symmetric. For x ∈ [0, 2m] \ {m}, m ∈
/ Tm
x ∈ [1, 2m − 1] \ {m}, x ∈ [m + 1, 2m − 1] ⇐⇒ 2m − x ∈ [1, m − 1], so Tm is pseudo-symmetric.
Both finite parts have cardinality m − 1 with all pairwise sums exceeding the Frobenius number,
so Q(Sm ) ∼
= Q(Tm ).


6

LLUIS ERIKSSON

(b) In S, the sums below 20 are 7 + 7 = 14, 7 + 9 = 16, 7 + 11 = 18, 9 + 9 = 18; in T , the sums
below 21 are 7 + 7 = 14, 7 + 9 = 16, 7 + 12 = 19, 9 + 9 = 18, confirming closure. The reflection
conditions are verified directly: S ∩ [1, 19] has size 9 with complements {1, 2, 3, 4, 5, 6, 8, 10, 12};
T ∩ [1, 20] has size 9 with midpoint 10 ∈
/ T and remaining complements {1, 2, 3, 4, 5, 6, 8, 11, 13}.
The counts are dQ(S) (7) = dQ(T ) (7) = 3, dQ(S) (9) = dQ(T ) (9) = 2, dQ(S) (11) = dQ(T ) (12) = 1,
∼
and 0 on the remaining six elements. Any isomorphism φ : Q(S) −
→ Q(T ) must preserve d,
forcing φ(7) = 7, φ(9) = 9, and φ(11) = 12. Then
φ(7 ⊕ 11) = 7 ⊕ 12 = 19,

φ(9 ⊕ 9) = 9 ⊕ 9 = 18,

contradicting 7 ⊕ 11 = 18 = 9 ⊕ 9 in Q(S).

□

By exhaustive zero-float census (verify_zero_float.py, Table 1), across all n ∈ [2, 16]
there are 193 shared d-sequences between proper symmetric and pseudo-symmetric numerical
semigroups (143 isomorphic, 50 non-isomorphic), and n = 10 in Proposition 3.3(b) is the unique
minimum. This minimality claim is computational rather than analytical.
Table 1. Exact counts of proper symmetric (F = 2n − 1) and pseudo-symmetric
(F = 2n) numerical semigroups and shared d-sequences for n ∈ [2, 16], computed
by src/verify_zero_float.py.
n Sym. (F = 2n − 1) Psym. (F = 2n) Shared d Isomorphic Non-isomorphic
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16

1
2
3
3
6
8
7
15
20
18
36
44
45
83
109

1
1
2
3
2
6
7
7
11
20
14
35
37
36
70

1
1
2
2
2
6
4
6
11
12
12
28
21
28
57

1
1
2
2
2
6
4
6
10
10
11
21
17
19
31

0
0
0
0
0
0
0
0
1
2
1
7
4
9
26

Total

400

252

193

143

50

4. Automorphism Level-Set Embedding and the Cutoff Q≤c (S)
Proposition 4.1 (Level-set embedding for Aut(Q(S))). Let S ⊊ N be a proper symmetric
numerical semigroup with Frobenius number F = 2n − 1 ≥ 3, and for each v ≥ 0 let
Dv (S) = {s ∈ S ∩ [1, F ] : dQ(S) (s) = v}.
Then:
(a) Every nonempty level set Dv (S) is a contiguous block of integers: if si , sj ∈ Dv (S) with
i < j, then sk = si + (k − i) for every i ≤ k ≤ j.
(b) Every automorphism φ ∈ Aut(Q(S)) fixes ∞ and maps each level set Dv (S) bijectively
onto itself. Hence restriction to Q(S)∗ defines an injective homomorphism
Aut(Q(S)) ,→

Y
v:Dv (S)̸=∅

Sym(Dv (S)).


RIGIDITY AND DECIDABILITY OF NUMERICAL SEMIGROUP REES QUOTIENTS

7

This embedding can be proper: for S = ⟨3, 5⟩ (F = 7), we have D1 = {3} and D0 = {5, 6},
yet every automorphism fixes 3, hence fixes 6 = 3 ⊕ 3 and 5, so Aut(Q(⟨3, 5⟩)) = {1} while
| Sym(D1 ) × Sym(D0 )| = 2.
Proof. (a) If si , sj ∈ Dv (S) with i < j, weak monotonicity of dQ(S) yields dQ(S) (sk ) = v for all
i ≤ k ≤ j, and (3) gives sk = n + k − 1 − v = si + (k − i).
(b) Uniqueness of ∞ ensures φ(∞) = ∞, and (2) gives φ(Dv (S)) = Dv (S) for all v.
□
Remark 4.2 (Contrast with the enlarged cutoff Q≤c (S)). Let S ⊊ N be a proper symmetric
numerical semigroup with F = 2n − 1 ≥ 1 and conductor c = 2n ≥ 2. Replacing Ic (S) by the
strictly smaller ideal Ic+1 (S) = {x ∈ S : x > c} yields Q≤c (S) = (S ∩ [1, c]) ∪ {∞}, which retains
c as a finite element. One has dQ≤c (S) (c) = 0 and, for every s ∈ S ∩ [1, F ],
dQ≤c (S) (s) = dQ(S) (s) + 1s−1∈S
/ 0,
since c − s = F + 1 − s ∈ S ⇐⇒ s − 1 = F − (c − s) ∈
/ S 0 by symmetry. Unlike Q(S), the
sorted d-sequence alone no longer separates distinct proper symmetric numerical semigroups
in Q≤c (S): by exhaustive census, the earliest collision occurs at F = 11 (c = 12) between
S1 = {4, 5, 8, 9, 10, 12> } and S2 = {4, 6, 8, 9, 10, 12> }. Both share the sorted degree sequence
(3, 2, 1, 0, 0, 0) (since dQ≤12 takes values (3, 2, 1, 0, 0, 0) on (4, 5, 8, 9, 10, 12) and on (4, 6, 8, 9, 10, 12),
respectively), yet Q≤12 (S1 ) ̸∼
= Q≤12 (S2 ): the set of distinct surviving product values in Q≤12 (S1 )
is {4 + 4, 4 + 5, 5 + 5, 4 + 8} = {8, 9, 10, 12} (cardinality 4), whereas in Q≤12 (S2 ) it is {4 + 4, 4 +
6, 4 + 8, 6 + 6} = {8, 10, 12} (cardinality 3).
5. Exact Characterization, Construction, and Decidability of RQNS
(Questions 6.4 and 6.5)
We now answer Questions 6.4 and 6.5 of [1]. Let Q be a finite semigroup with |Q| = r + 1 ≥ 2
(under our proper-ideal convention; if r = 0, Q = {∞} = S/S trivially).
Suppose Q is commutative, associative, and nilpotent, with unique zero element ∞. To
avoid clashing with the Frobenius number F (S), write E = Q \ {∞} (so |E| = r ≥ 1) and
E 2 = {a ⊕ b : a, b ∈ E} ∩ E. First observe that every surviving word a1 ⊕ · · · ⊕ aℓ ∈ E (ai ∈ E)
has length ℓ ≤ r: if ℓ > r, then by the pigeonhole principle two surviving prefix products
coincide, say pi = pj with 1 ≤ i < j ≤ ℓ; writing pj = pi ⊕ w (with w ∈ E), induction gives
pi ⊕ wk = pi ∈ E for all k ≥ 1, contradicting nilpotency. Moreover, E 2 ⊊ E (otherwise E k = E
for all k ≥ 1, contradicting nilpotency), and taking a maximal-length factorization of any a ∈ E
into elements of E shows that
X = E \ E 2 = {x1 , . . . , xe }

(1 ≤ e ≤ r)

is the unique minimal generating set of Q (every a ∈ E is a product of at most r elements of X).
P
α
α
For each a ∈ E, fix a factorization a = x1 a,1 · · · xe a,e with αa ∈ Ne0 \ {0} and ek=1 αa,k ≤ r,
choosing αxi = ei (the i-th standard basis vector) for each xi ∈ X. Define:
• the integer relation matrix Req whose rows are αa + αb − αa⊕b ∈ Ze , indexed by all
unordered pairs {a, b} ⊆ E (allowing a = b) with a ⊕ b ∈ E (thus Req has at most
r(r + 1)/2 rows, e ≤ r columns, and every entry lies in [−r, 2r]);
• the rational subspace W = spanQ (rows of Req ) ⊆ Qe , its real span WR = spanR (rows of Req ) ⊆
Re , and the real orthogonal complement W ⊥ = {t ∈ Re : ⟨t, w⟩ = 0 for all w ∈ W } (note
that (W ⊥ )⊥ = WR and WR ∩ Qe = W );
• the finite set of zero-product vectors P = {αa + αb : a, b ∈ E, a ⊕ b = ∞} ⊂ Ne0 \ {0}.
For every a ∈ E and
every word
β ∈ Ne0 \ {0} whose product in Q equals a, we have β − αa ∈ W
P
P
(by induction on i βi : for i βi = 1, β = ei = αxi ; for β = β ′ + ei , the product of β ′ is some
u ∈ E because ∞ is absorbing, so β ′ − αu ∈ W by induction and αu + ei − αa ∈ W is a row of
Req ). Consequently, W and the conditions below are independent of the chosen factorizations
αa .
Consider the three conditions:
(C1) Strict positivity: W ⊥ ∩ Re>0 ̸= ∅.


8

LLUIS ERIKSSON

(C2) Distinctness: For all distinct a, b ∈ E, αa − αb ∈
/ W.
(C3) Ideal disjointness: For all γ ∈ P , all a ∈ E, and all c ∈ Ne0 , γ + c − αa ∈
/ W.
Proposition 5.1 (Logical redundancy of (C1)). For any finite commutative associative nilpotent
semigroup Q with |Q| ≥ 2, condition (C3) implies condition (C1).
Proof. Suppose (C1) fails. By Stiemke’s/Gordan’s theorem of the alternative (since W is defined
over Q), there exists a nonzero vector w ∈ W ∩ Ne0 (after clearing denominators). Fix any a ∈ E.
Because Q is nilpotent, for sufficiently large integer k ≥ 1 the word β = αa + kw ∈ Ne0 \ {0}
evaluates to ∞ in Q. Choose the shortest prefix of a word with exponent vector β that evaluates
to ∞; writing this prefix as a product of a surviving prefix u ∈ E and a single generator
xi ∈ X, and collecting the remaining suffix exponents into c′ ∈ Ne0 , we obtain γ = αu + ei ∈ P
and γ + c′ − β ∈ W (by factorization independence applied to the surviving prefix). Since
β − αa = kw ∈ W , adding yields γ + c′ − αa ∈ W , contradicting (C3).
□
Although (C1) is logically implied by (C3), retaining (C1) explicitly yields both the deterministic construction and the simple coNP proof below.
Theorem 5.2 (Exact characterization, constructive recovery, and decidability of RQNS). Let Q
be a finite semigroup with |Q| = r + 1 ≥ 2.
(a) (Exact characterization.) Q ∈ RQNS if and only if Q is commutative, associative,
nilpotent, and satisfies (C1), (C2), and (C3). (By Proposition 5.1, (C2) and (C3) alone
already suffice.)
(b) (Deterministic construction for Question 6.4.) Whenever (C1), (C2), and (C3) hold,
there is a deterministic finite exact-rational algorithm (via the moment curve t(τ ) = t0 +
Pd
j
⊥
e
j=1 τ uj in W ) that outputs an integer vector s ∈ Z>0 such that, setting s(a) = ⟨s, αa ⟩,
E ′ = {s(a) : a ∈ E}, K = max(E ′ ), and P ′ = {s(a) + s(b) : a, b ∈ E, a ⊕ b = ∞}, the
pair
S = ⟨E ′ ⟩ ∪ {m ∈ N : m > K},

IS = (P ′ + ⟨E ′ ⟩0 ) ∪ {m ∈ N : m > K}

consists of a numerical semigroup S and a proper ideal IS ⊊ S satisfying S/IS ∼
= Q.
(c) (Decidability and complexity for Question 6.5.) The class RQNS is decidable; more
precisely, RQNS ∈ coNP.
∼

Proof. (a) Necessity. Suppose φ : Q −
→ S/IS for a numerical semigroup S and a proper ideal
IS ⊊ S. Then Q is commutative, associative, and nilpotent (Remark 2.2 of [1]), and φ maps ∞
to the zero IS and E bijectively onto S \ IS ⊂ N. Set ti = φ(xi ) ∈ S \ IS ⊂ Z>0 for 1 ≤ i ≤ e,
so t = (t1 , . . . , te ) ∈ Re>0 . For every a ∈ E, φ(a) = ⟨t, αa ⟩. Every row αa + αb − αa⊕b of Req
satisfies ⟨t, αa + αb − αa⊕b ⟩ = φ(a) + φ(b) − φ(a ⊕ b) = 0, so t ∈ W ⊥ ∩ Re>0 , proving (C1). For
distinct a, b ∈ E, injectivity gives ⟨t, αa − αb ⟩ = φ(a) − φ(b) ̸= 0, so αa − αb ∈
/ W , proving (C2).
e
For any γ = αa + αb ∈ P (a ⊕ b = ∞), any c ∈ N0 , and any d ∈ E, we have φ(a) + φ(b) ∈ IS and
⟨t, c⟩ ∈ S 0 , so ⟨t, γ + c⟩ ∈ IS while ⟨t, αd ⟩ = φ(d) ∈ S \ IS ; thus ⟨t, γ + c − αd ⟩ =
̸ 0, proving (C3).
Sufficiency and (b). Assume Q is commutative, associative, nilpotent, and satisfies (C1),
(C2), and (C3). Because Req is integral, W ⊥ admits an integer basis u1 , . . . , ud ∈ Ze (taking the
standard basis e1 , . . . , ee if rank Req = 0), with d = dimR W ⊥ ≥ 1 by (C1). By positive scale
invariance, the relatively open nonempty cone W ⊥ ∩Re>0 contains a rational point t0 ∈ W ⊥ ∩Qe>0 ,
obtained deterministically by solving the exact rational linear program Req y = −Req 1, y ≥ 0
and setting t0 = y + 1 (so (t0 )k ≥ 1 for all k).
Set δ = 12 min1≤k≤e (t0 )k > 0 and M = 2 maxa∈E ⟨t0 , αa ⟩ > 0. For τ ∈ Q>0 , define t(τ ) =
P
t0 + dj=1 τ j uj ∈ W ⊥ ∩ Qe . Choose an integer Q0 ≥ 1 such that
d
1 X
(t0 )k
|uj,k | ≤
Q0 j=1
2

(∀k)

and

d
1 X
M
|⟨uj , αa ⟩| ≤
Q0 j=1
2

(∀a ∈ E).

Then every τ ∈ (0, 1/Q0 ] satisfies τ j ≤ τ ≤ 1/Q0 (1 ≤ j ≤ d), hence t(τ )k ≥ δ > 0 for all k and
⟨t(τ ), αa ⟩ ≤ M for all a ∈ E.


RIGIDITY AND DECIDABILITY OF NUMERICAL SEMIGROUP REES QUOTIENTS

9

e \W be the finite set consisting of α −α (a ̸= b ∈ E) and γ +c−α (γ ∈ P , a ∈ E,
Let B ⊂ ZP
a
a
b
e
c ∈ N0 with ek=1 ck ≤ ⌊M/δ⌋). Because every v ∈ B lies in Ze \ W = Ze \ (WR ∩ Qe ), we have
v∈
/ WR = (W ⊥ )⊥ , so at least one coefficient ⟨uj , v⟩ is nonzero. Thus pv (τ ) = ⟨t(τ ), v⟩ ∈ Q[τ ] is
a nonzero polynomial of degree at most d, having at most d roots. Evaluating at the d|B| + 1
explicit rational points τm = 1/(Q0 + m) (0 ≤ m ≤ d|B|) is therefore guaranteed to find some τ ∗
with ⟨t(τ ∗ ), v⟩ =
̸ 0 for all v ∈ B.
Let D ∈ Z>0 be the least common multiple of the denominators of t(τ ∗ ), and set s = Dt(τ ∗ ) ∈
W ⊥ ∩ Ze>0 and s(a) = ⟨s, αa ⟩ ∈ Z>0 . Then:
(i) s(a) + s(b) = s(a ⊕ b) whenever a ⊕ b ∈ E, and by induction ⟨s, β⟩ = s(a) for every word
β ∈ Ne0 \ {0} evaluating to a ∈ E.
(ii) s(a) ̸= s(b) for all distinct a, b ∈ E (since αa − αb ∈ B).
(iii) (P ′ + ⟨E ′ ⟩0 ) ∩ E ′ = ∅: note ⟨E ′ ⟩0 = {⟨s, c⟩ : c ∈ Ne0 } because every generator weight sk =
s(xk ) lies in E ′Pand every element of E ′ is a sum of generator weights. For
γ ∈ P , a ∈ E,
P
and c ∈ Ne0 : if k ck ≤ ⌊M/δ⌋ then γ + c − αa ∈ B so ⟨s, γ + c⟩ =
̸ s(a);
if
k ck > ⌊M/δ⌋
P
then since sk ≥ Dδ and ⟨s, γ⟩ > 0, we have ⟨s, γ + c⟩ > ⟨s, c⟩ ≥ Dδ k ck > DM ≥ s(a).
With K = max(E ′ ), S = ⟨E ′ ⟩ ∪ {m ∈ N : m > K}, and IS = (P ′ + ⟨E ′ ⟩0 ) ∪ {m ∈ N : m > K},
S is a co-finite subsemigroup of N, IS ⊆ S is an ideal of S, and IS ∩ E ′ = ∅ by (iii). Conversely,
if x ∈ S \ E ′ and x ≤ K, then x = s(a1 ) + · · · + s(aℓ ) ∈ ⟨E ′ ⟩ with a1 , . . . , aℓ ∈ E; we cannot
have a1 ⊕ · · · ⊕ aℓ ∈ E by (i), so choosing the least j ≥ 2 with a1 ⊕ · · · ⊕ aj = ∞ and setting
u = a1 ⊕ · · · ⊕ aj−1 ∈ E, v = aj ∈ E gives s(u) + s(v) = s(a1 ) + · · · + s(aj ) ∈ P ′ and hence
x ∈ P ′ + ⟨E ′ ⟩0 ⊆ IS . Therefore S \ IS = E ′ , IS ⊊ S is proper (since |E ′ | = r ≥ 1), and a 7→ s(a),
∼
∞ 7→ IS is an isomorphism Q −
→ S/IS .
(c) Decidability and coNP. To certify Q ∈
/ RQNS in polynomial time:
• Failure of commutativity or associativity is certified by 2 or 3 elements of Q.
• Assuming Q is commutative and associative, failure of nilpotency is certified either by
the absence of a zero element (for each candidate z ∈ Q, an element az with z ⊕ az ̸= z,
or simply checking all r + 1 candidates in polynomial time), or, given the unique zero ∞,
by a single non-zero idempotent e ∈ E with e ⊕ e = e. (Proof: in any finite commutative
semigroup with zero ∞, every element x has an idempotent power xω ; if every idempotent
equals ∞, then any product of r(r + 1) elements repeats some factor at least r + 1 times,
so contains an idempotent factor ∞ and equals ∞, proving nilpotency. Conversely,
e ⊕ e = e ̸= ∞ implies ek = e ̸= ∞ for all k ≥ 1.)
• Failure of (C1) is equivalent, by Stiemke’s/Gordan’s theorem of the alternative, to the
existence of w ∈ W ∩ Re≥0 \ {0}, certified by a polynomial-bit rational vector y with
T y ≥ 0 and RT y =
Req
eq ̸ 0 (as Req has at most r(r + 1)/2 rows, e ≤ r columns, and entries
in [−r, 2r]).
• Failure of (C2) is certified by distinct a, b ∈ E and a polynomial-bit rational solution to
T y =α −α .
Req
a
b
• Assuming (C1) holds, fix a basic feasible rational solution t0 ∈ W ⊥ ∩ Qe>0 to the
closed linear system Req t0 = 0, t0 ≥ 1. Since Req has at most r(r + 1)/2 rows, e ≤ r
columns, and entries in [−r, 2r], standard rational LP vertex bounds (Cramer’s rule and
Hadamard’s inequality) guarantee a feasible t0 whose entries have bit-length polynomial
in r (in particular, log ∥t0 ∥∞ = O(r log r)). Any triple (γ, a, c) violating (C3) satisfies
γ + c − αa ∈ W , hence ⟨t0 , γ + c⟩ = ⟨t0 , αa ⟩. Because (t0 )k ≥ 1 for all k and ⟨t0 , γ⟩ > 0,
we obtain
e

X

ck ≤ ⟨t0 , c⟩ < ⟨t0 , αa ⟩ ≤ r∥t0 ∥∞ .

k=1

Hence every violating vector c ∈ Ne0 has log(1+∥c∥∞ ) = O(r log r) (polynomial bit-length
in the input size Θ(r2 log r) of the multiplication table), and membership γ + c − αa ∈ W
is checked in polynomial time by rational Gaussian elimination.
All certificates are verified in polynomial time over Q, so RQNS ∈ coNP (and in particular RQNS
is decidable).
□


10

LLUIS ERIKSSON

Example 5.3 (Non-redundancy of (C3): pure-(C3) obstructions cancellative on surviving
products). Two explicit semigroups show that (C3) cannot be dropped even for commutative,
associative, nilpotent semigroups that are cancellative on surviving products and satisfy (C1)
and (C2):
(1) Class-3 obstruction (10 elements, cvec = 0). Let E = {a, b, c, d, u, w, p1 , p2 , p3 } with
nonzero products
a ⊕ u = b ⊕ w = p1 ,

c ⊕ w = d ⊕ u = p2 ,

b ⊕ d = p3 ,

and all other products ∞. Every triple product is ∞ (giving associativity and nilpotency class 3), and the surviving entries in each row of the multiplication table are
distinct (giving cancellation on surviving products). The assignment (a, b, c, d, u, w) =
(10, 12, 15, 13, 4, 2) yields 9 distinct positive values {2, 4, 10, 12, 13, 14, 15, 17, 25}, verifying
(C1) and (C2). Yet (C3) fails with γ = αa + αc ∈ P , cvec = 0, and target p3 , because
with αp1 = αa + αu , αp2 = αc + αw , and αp3 = αb + αd , the two defining relations are
r1 = αa + αu − αb − αw and r2 = αc + αw − αd − αu , and
(αa + αc ) − αp3 = (αa + αc ) − (αb + αd ) = r1 + r2 ∈ W.
(2) Class-4 obstruction (17 elements, cvec ̸= 0). Let E have 9 generators {a, b, c, d, e, u, v, w, z}
and 7 products {p1 , p2 , p3 , p4 , p6 , p7 , p5 } defined by
a ⊕ u = d ⊕ v = p1 ,

b ⊕ v = e ⊕ w = p2 ,

c ⊕ w = u ⊕ z = p3 ,

together with p4 = d ⊕ e, p6 = d ⊕ z, p7 = e ⊕ z, and p4 ⊕ z = p6 ⊕ e = p7 ⊕ d = p5 , and
all other products ∞. The only surviving triple products are the permutations of d, e, z
(all yielding p5 ), every fourfold product vanishes (nilpotency class 4), and cancellation
on surviving products holds. The explicit 16-weight assignment
(a, b, c, d, e, u, v, w, z) = (28, 12, 51, 34, 36, 31, 25, 1, 21)
gives (p1 , p2 , p3 , p4 , p6 , p7 , p5 ) = (59, 37, 52, 70, 55, 57, 91), all 16 positive and pairwise
distinct, verifying (C1) and (C2); moreover, no binary zero-product weight equals any
surviving weight under this assignment (so no cvec = 0 obstruction exists in W ). Yet
(C3) fails with γ = αb + αc ∈ P , nonzero vector cvec = αa , and target p5 , because
(αa + αb + αc ) − (αd + αe + αz ) ∈ W .
Remark 5.4 (Reproducing Example 3.4 of [1]). The quotient S/θ = {{4}, {5}, {8}, {9, 10}, ∞}
from Example 3.4 of [1] is not cancellative on surviving products ({4} ⊕ {5} = {5} ⊕ {5}),
producing α4 − α5 ∈ W . Our procedure rejects it at condition (C2).
6. Polynomial-Time Recognition of CQNS and Minimal Separation CQNS ⊊ RQNS
Theorem 6.1 (Polynomial-time recognition of CQNS and minimal separator). Let Q be a finite
semigroup with |Q| = r + 1 ≥ 2 and surviving set E = Q \ {∞}.
(a) (Exact LP characterization without ordering.) Q ∈ CQNS if and only if Q is commutative,
associative, nilpotent, the closed rational linear system in r variables {qa : a ∈ E}
(5)

qa ≥ 1

(6)

qa + qb = qa⊕b

(7)

qa + qb − qz ≥ 1

(a ∈ E),
(a, b ∈ E, a ⊕ b ∈ E),
(a, b ∈ E, a ⊕ b = ∞, z ∈ E)

is feasible, and no distinct pair a, b ∈ E satisfies qa = qb identically on the homogeneous
subspace V = {u ∈ RE : ua + ub = ua⊕b for all a, b ∈ E with a ⊕ b ∈ E}.
(b) (Complexity.) CQNS ∈ P.
(c) (Minimal separation.) The 4-element commutative nilpotent semigroup Qsep = {x, y, xy, ∞}
with x ⊕ y = xy and all other products ∞ satisfies Qsep ∈ RQNS \ CQNS. Moreover, every
commutative nilpotent semigroup with |Q| ≤ 3 belongs to CQNS (including {∞} = N/I1
if trivial ideals are allowed), so Qsep is a minimal-size witness separating CQNS ⊊ RQNS.


RIGIDITY AND DECIDABILITY OF NUMERICAL SEMIGROUP REES QUOTIENTS

11

∼

→ S/Ik (S), set qa = φ(a) ∈ Z>0 (a ∈ E). Then qa ≥ 1,
Proof. (a) Necessity. If φ : Q −
qa + qb = qa⊕b for a ⊕ b ∈ E, and for a ⊕ b = ∞ and any z ∈ E we have qa + qb ≥ k > φ(z) = qz ,
so qa + qb − qz ≥ 1. Since φ is injective, qa ̸= qb for all distinct a, b ∈ E, so qa − qb cannot vanish
identically on V (which contains q).
Sufficiency. Suppose q (0) ∈ QE is a feasible rational solution to (5) to (7) and no ua − ub
(a ̸= b) vanishes identically on V . Let u1 , . . . , ud ∈ ZE be a basis of V (with d ≥ 1 since
q (0) ∈ V is nonzero). Consider the doubled vector 2q (0) ∈ V ∩ QE : every inequality in (5)
(0)
(0)
(0)
(0)
and (7) now holds with slack at least 1 (i.e., 2qa ≥ 2 and 2qa + 2qb − 2qz ≥ 2). Along
P
the moment curve q(τ ) = 2q (0) + dj=1 τ j uj ∈ V ∩ QE , choose Q0 ≥ 1 so large that for all
τ ∈ (0, 1/Q0 ] every coordinate changes by at most 1/3. Then every τ ∈ (0, 1/Q0 ] preserves all
strict inequalities q(τ )a ≥ 5/3 > 0 and q(τ )a +q(τ )b −q(τ )z ≥ 1 > 0 as well as all equalities in (6).
For each pair a =
̸ b ∈ E, the polynomial pa,b (τ ) = q(τ )a − q(τ )b ∈ Q[τ ] is nonzero of degree at
most d (since
u
a − ub does not vanish identically on V ). Hence testing τm = 1/(Q0 + m) for
r
0 ≤ m ≤ d 2 yields a rational vector q ∗ ∈ V ∩ QE
>0 with pairwise distinct coordinates satisfying
∗
qa∗ + qb∗ = qa⊕b
(a ⊕ b ∈ E) and qa∗ + qb∗ > maxz∈E qz∗ (a ⊕ b = ∞). Clearing denominators by
the least common multiple D ∈ Z>0 produces pairwise distinct positive integers s(a) = Dqa∗ .
Setting E ′ = {s(a) : a ∈ E}, k = max(E ′ ) + 1, and S = E ′ ∪ {m ∈ N : m ≥ k} yields a numerical
semigroup S with Ik (S) ⊊ S and Q ∼
= S/Ik (S).
(b) Commutativity, associativity, and nilpotency (checking all zero candidates and checking
for a nonzero idempotent, as in Theorem 5.2(c)) are decided in polynomial time. The linear
system (5) to (7) has r variables, at most r + r(r + 1)/2 + r2 (r + 1)/2 = O(r3 ) constraints, and
entries in {−2, −1, 0, 1, 2} (the entry ±2 occurs when a = b in (6) or (7)). Thus rational LP
feasibility is decided in polynomial time (e.g., via the ellipsoid or interior-point
method). Finally,

testing whether ua = ub holds identically on V for any distinct a, b ∈ E is 2r Gaussian-elimination
checks on the homogeneous system (6). Therefore CQNS ∈ P.
(c) In RQNS, Qsep is realized by S = {2, 3, 4, 5, 6> } and the proper ideal IS = {4, 6> }: indeed
S \ IS = {2, 3, 5}, 2 + 3 = 5 ∈ S \ IS , 2 + 2 = 4 ∈ IS , 3 + 3 = 6 ∈ IS , and every remaining
product involving 5 is at least 7 ∈ IS . On the other hand, if Qsep ∈ CQNS with realizing integers
sx , sy , sxy ≥ 1 and cutoff k > M = max(sx , sy , sxy ), then sx + sy = sxy while 2sx > M ≥ sxy
and 2sy > M ≥ sxy . Adding yields 2(sx + sy ) > 2sxy , contradicting sx + sy = sxy .
For minimality, classify all commutative nilpotent semigroups with |Q| ≤ 3:
• |Q| = 1: {∞} = N/I1 (if trivial ideals are allowed).
• |Q| = 2: the unique null semigroup {x, ∞} ∼
= N/I2 ∈ CQNS.
• |Q| = 3: let E = {x, y}. A surviving product x ⊕ y cannot equal x or y (else repeating
the other factor contradicts nilpotency), and x ⊕ x cannot equal x. Thus either all
products vanish (realized by [2, ∞)/I4 ∈ CQNS), or up to relabeling x ⊕ x = y and all
other products vanish (realized by N/I3 ∈ CQNS).
Hence no semigroup with |Q| ≤ 3 separates CQNS from RQNS, so Qsep is minimal.
□
7. Conclusion
We have resolved Conjecture 6.2 (for all proper symmetric numerical semigroups S ⊊ N,
with the exact monoid-convention extension including N0 and the sole edge collision Q(N) =
Q(⟨2, 3⟩) = {∞} if N is retained) and Questions 6.4 and 6.5 of Delgado and Fernandes [1]:
• Every proper symmetric numerical semigroup S ⊊ N is uniquely determined by Q(S) via
si = n + i − 1 − dQ(S) (si ); every proper pseudo-symmetric T ⊊ N is uniquely determined
by Q(T ) via ti = n + i − 1 − dQ(T ) (ti ) + 1dQ(T ) (ti )<i . Every isomorphism class of conductor
Rees quotients of proper irreducible numerical semigroups has cardinality at most 2,
with an infinite family of symmetric and pseudo-symmetric collisions (m ≥ 3) and a
non-isomorphic shared-d pair at n = 10 (minimal by exhaustive census).
• Every automorphism of Q(S) for proper symmetric S ⊊ N (F ≥ 3) preserves
each contiguQ
ous d-level set, yielding an embedding (proper already for ⟨3, 5⟩) into v Sym(Dv (S)).


12

LLUIS ERIKSSON

• Membership in RQNS is characterized by commutativity, associativity, nilpotency, and
conditions (C1), (C2), and (C3) (with (C3) implying (C1)), yielding a deterministic
finite moment-curve algorithm constructing (S, IS ) and proving RQNS ∈ coNP, with
cancellative class-3 and class-4 pure-(C3) obstructions.
• Membership in CQNS is decidable in polynomial time (CQNS ∈ P), strictly contained in
RQNS via the minimal 4-element separator Qsep .
Appendix A. Verification, Reproducibility, and Lean 4.36.0 Audit Summary
All verification artifacts reside in the accompanying MIT-licensed repository with LF line
endings (.gitattributes) and SHA-256 digests recorded in SHA256SUMS. Note that in a readonly manuscript audit, the software and formalization claims below correspond to repository
artifacts executed in continuous integration and are not independently re-run from the manuscript
text alone.
A.1. Exact Finite Verification Summary. The scripts src/check_zero_float_ast.py,
src/verify_zero_float.py, src/hp_check.py, tests/test_rqns.py, and src/check_tex_parity.py
run with AST audit (0, 0, 0) and strict pytest -W error (11/11 tests). Exact deterministic
P
selection rules in verify_zero_float.py use SymPy’s exact rational linprog (minimizing yk
subject to Req y = −Req 1, y ≥ 0), SymPy’s Matrix.nullspace() cleared to primitive integers,
and the smallest integer q ≥ 2 making t(1/q) strictly positive and separating.
Enumeration and isomorphism algorithm. For each Frobenius number F , irreducible numerical
semigroups are enumerated by assigning multiplicity m ∈ [2, F − 1] (m ∤ F , and m ∤ F/2 for
even F ) and backtracking on Apéry-set complementary pairs {wr , F + m − wr } satisfying
wa + wb ≥ w(a+b) mod m , then filtering directly by the symmetry/pseudo-symmetry definition.
Isomorphism testing compares sorted d-sequences, factors out isolated d = 0 minimal generators,
and backtracks over permutations of active minimal generators within equal-d classes, verifying
full multiplication-table preservation.
Summary results in data/verification_summary.json:
• Proper symmetric numerical semigroups (F ∈ [1, 51], n ∈ [1, 26]): 5,842 checked, 0
collisions, 100% exact recovery by (3) and monoid formula.
• Proper pseudo-symmetric numerical semigroups (F ∈ [2, 36], n ∈ [1, 18]): 436 checked, 0
collisions, 100% exact recovery by (4).
• Shared d-sequences (n ∈ [2, 16]): 193 total (143 isomorphic, 50 non-isomorphic; unique
minimum non-isomorphic pair at n = 10); 143/193 rounded to 50 decimal places is
0.74093264248704663212435233160621761658031088082902.
• Infinite family Sm vs. Tm : verified for m ∈ [3, 40] (sum identities in 50-digit mpmath for
m ∈ [3, 200]).
• Automorphism level-set invariance (proper symmetric F ∈ [3, 19]): 65 semigroups, max
| Aut(Q(S))| = 362,880 = 9!.
• Q≤c (S) contrast (F ∈ [3, 19]): 65 semigroups verified; F = 11 collision shares (3, 2, 1, 0, 0, 0)
with product-set cardinalities 4 vs. 3, confirmed non-isomorphic.
• RQNS/CQNS witnesses: Example 3.4 rejected at (C2); Qsep accepted in RQNS (τ = 1/3,
E ′ = {10, 12, 22}) and rejected in CQNS by both ordering LP and polynomial-time LP;
class-3 pure-(C3) obstruction rejected at (C3) with cvec = 0; class-4 pure-(C3) obstruction
verified with its explicit 16-weight certificate and rejected at (C3) with cvec = ea ; ex_mc
({x, y, x2 , y 2 , ∞}) realized at τ = 1/3 (E ′ = {10, 12, 20, 24}); q35 ({x, y, x2 , ∞}) realized
in CQNS (E ′ = {2, 3, 4}, k = 5) and RQNS (τ = 1/3, E ′ = {10, 12, 24}).
A.2. Pure-Init Lean 4.36.0 Audited Declarations. Module RqnsResolution.lean compiles cleanly under Lean 4.36.0 (warningAsError = true, zero Mathlib, zero sorry, zero custom
axioms, zero native_decide) and passes lake env leanchecker –fresh RqnsResolution.
The main formalized statements are:
• sym_inversion_formula: ∀p, n, s, IsSym p n ∧ 1 ≤ s < 2n ∧ p(s) =⇒ s = n +
rankPos(p, s) − 1 − nonAnnih(p, 2n − 1, s).


RIGIDITY AND DECIDABILITY OF NUMERICAL SEMIGROUP REES QUOTIENTS

13

• delgado_fernandes_conjecture_6_2: ∀p1 , p2 , n1 , n2 , φ, ψ, IsSym p_1 n_1 ∧ IsSym
p_2 n_2 ∧ (φ, ψ mutually inverse on finite parts preserving x + y ≤ 2nj − 1) =⇒
n1 = n2 ∧ ∀x < 2n1 , p1 (x) = p2 (x).
• psym_inversion_add and psym_rigidity_full: exact pseudo-symmetric analogues for
IsPsym p n (F = 2n).
• symNull_psymNull_iso_all_m: ∀m ≥ 3, Sm is symmetric, Tm is pseudo-symmetric,
and all pairwise finite sums exceed 2m − 1 (resp. 2m).
• cqns_ne_rqns_no_cut and cert_ex_xy_rqns: no positive integers sx , sy , sxy satisfy
sx + sy = sxy with 2sx , 2sy > max(sx , sy , sxy ), while S = {2, 3, 4, 5, 6> } and I = {4, 6> }
realize Qsep .
• pure_c3_obstruction_unsat and pure_c3_c1_c2_witness: linear identity forcing a +
c = p3 from the class-3 relations, plus the distinct positive 9-weight assignment.
Table 2 lists all 40 declarations in AuditAxioms.lean verbatim with their exact axiom sets.
Table 2. Verbatim list of all 40 audited declarations in AuditAxioms.lean
(Lean 4.36.0 Pure-Init, namespace RqnsResolution). Legend: ∅ = none; PQ =
{propext, Quot.sound}; PCQ = {propext, Classical.choice, Quot.sound}.
Declaration (exact name in RqnsResolution)

Axioms

countLt_mono
countLt_add_neg
countLt_rev
sym_card_eq
sym_inversion_add
sym_inversion_formula
sym_monoid_inversion_add
nonAnnih_antitone
elemsFrom_length
elemsFrom_mem
recoverSym_elemsFrom
sym_recover_exact
sym_unique_of_dList_eq
sortDesc_isDesc
count_sortDesc
desc_eq_of_count_eq
elemsFrom_dList_isDesc
count_map_eq_of_bij
nonAnnih_eq_of_iso
delgado_fernandes_conjecture_6_2
psym_card_eq
psym_inversion_add
recoverPsym_elemsFrom
psym_unique_of_dList_eq
psym_rigidity_full
sym_monoid_rigidity_separates_N
symNull_isSym
psymNull_isPsym
symNull_psymNull_iso_all_m
cqns_ne_rqns_no_cut
cqns_ne_rqns_witness
pure_c3_obstruction_unsat
pure_c3_c1_c2_witness
cert_sym_3_5_isSym
cert_sym_3_5_recover
cert_psym_3_6_7_isPsym
cert_psym_3_6_7_recover
cert_sym_psym_n4_iso
cert_edge_N_vs_23
cert_ex_xy_rqns

PQ
PQ
PQ
PQ
PQ
PQ
PQ
PQ
PQ
PQ
PQ
PQ
PCQ
PQ
PCQ
PCQ
PQ
PCQ
PCQ
PCQ
PQ
PCQ
PCQ
PCQ
PCQ
PQ
PCQ
PCQ
PCQ
PQ
PCQ
PQ
∅
PQ
∅
PQ
∅
PCQ
∅
PCQ


14

LLUIS ERIKSSON

References
[1] M. Delgado and V. H. Fernandes, Rees quotients of numerical semigroups, Portugaliae Mathematica 70 (2013),
fasc. 2, pp. 93 to 112 (arXiv:1210.2910; doi:10.4171/PM/1927).
[2] J. C. Rosales and P. A. García-Sánchez, Numerical Semigroups, Developments in Mathematics, Vol. 20,
Springer, New York, 2009.
