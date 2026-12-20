# Resolution of the Puthenpurakal, Watanabe, and Yoshida Conjecture on the Strong Rees Property

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4TZE0GSBPF9Q1SRV/](https://airr.science/papers/ARR-2026-4TZE0GSBPF9Q1SRV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4TZE0GSBPF9Q1SRV/ARR-2026-4TZE0GSBPF9Q1SRV-v1.pdf](https://airr.science/papers/ARR-2026-4TZE0GSBPF9Q1SRV/ARR-2026-4TZE0GSBPF9Q1SRV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4TZE0GSBPF9Q1SRV` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem168
- **AIRR-RATING-1.4 Screening:** 7.80/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264tze0gsbpf9q1srv.v1](https://n2t.net/ark:/77985/a1arr20264tze0gsbpf9q1srv.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the Puthenpurakal, Watanabe, and Yoshida Conjecture on the Strong Rees Property. AIRR.SCIENCE, ARR-2026-4TZE0GSBPF9Q1SRV (v1). https://airr.science/papers/ARR-2026-4TZE0GSBPF9Q1SRV/

```bibtex
@article{arr_2026_4tze0gsbpf9q1srv,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the Puthenpurakal, Watanabe, and Yoshida Conjecture on the Strong Rees Property}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4TZE0GSBPF9Q1SRV (v1)},
  url     = {https://airr.science/papers/ARR-2026-4TZE0GSBPF9Q1SRV/},
}
```

## Abstract

Let (A,) be a Noetherian local ring of Krull dimension d 2 with residue field k = A/ and associated graded ring G() = _n 0 ^n/ ^n+1. An -primary ideal I A satisfies the strong Rees property (SRP) if (J) < (I) for every ideal J I, where () denotes the minimal number of generators. Puthenpurakal, Watanabe, and Yoshida (J. Algebra 571 (2021), 297-315; arXiv:1708.06090, Conjecture~6.2) conjectured that if the powers ^n (n 1) are the only -primary ideals of A with SRP (a condition we show is equivalent to the exact equality () that \SRP ideals\ = \ ^n: n 1\), then A = 2 and either A is regular or A k[[X^r, X^r-1Y,, Y^r]] for some r 1. We resolve this conjecture completely. Unconditionally (with no Cohen-Macaulay, normality, characteristic, or residue-field assumptions), Theorem~ thm:unconditional proves that () forces A = 2, analytic irreducibility (A and A are domains), G() 1, and _k (G()/P)_1 e(A) + 1 for every P (G()). Theorem~ thm:sufficient shows conversely that any 2-dimensional Noetherian local ring (over any residue field, in equal or mixed characteristic) whose associated graded ring G() is a 2-dimensional Cohen-Macaulay integral domain of maximal embedding dimension () = e(A) + 1 satisfies (). For any Noetherian local ring (A,) of dimension d 2 with algebraically closed residue field k = k (with no Cohen-Macaulay or normality assumption), Theorem~ thm:main-algclosed proves that () holds if and only if A = 2 and G() k[X^r, X^r-1Y,, Y^r] for r = e(A) 1 (forcing Cohen-Macaulayness and normality automatically), and under equicharacteristic if and only if A = 2 and A k[[X^r, X^r-1Y,, Y^r]] for some r 1, via an elementary characteristic-free formal rigidity proof (Theorem~ thm:rigidity). Finally, Theorem~ thm:counterexamples disproves the unqualified conjecture and shows that neither the algebraically closed residue-field hypothesis nor the equicharac

## Full Text

AIRR.SCIENCE · ARR-2026-4TZE0GSBPF9Q1SRV v1 [Mathematics] 20 Dec 2026

RESOLUTION OF THE PUTHENPURAKAL, WATANABE, AND YOSHIDA
CONJECTURE ON THE STRONG REES PROPERTY
LLUIS ERIKSSON
dimension d ≥ 2 with residue field
Abstract. Let (A, m) be a Noetherian local ring
L of Krull
n
n+1
k = A/m and associated graded ring G(m) =
. An m-primary ideal I ⊆ A
n≥0 m /m
satisfies the strong Rees property (SRP) if µ(J) < µ(I) for every ideal J ⊋ I, where µ(·) denotes
the minimal number of generators. Puthenpurakal, Watanabe, and Yoshida (J. Algebra 571
(2021), 297-315; arXiv:1708.06090, Conjecture 6.2) conjectured that if the powers mn (n ≥ 1)
are the only m-primary ideals of A with SRP (a condition we show is equivalent to the exact
equality (⋆) that {SRP ideals} = {mn : n ≥ 1}), then dim A = 2 and either A is regular or
Â ∼
= k[[X r , X r−1 Y, . . . , Y r ]] for some r ≥ 1.
We resolve this conjecture completely. Unconditionally (with no Cohen-Macaulay, normality,
characteristic, or residue-field assumptions), Theorem 1.1 proves that (⋆) forces dim A = 2,
analytic irreducibility (A and Â are domains), depth G(m) ≥ 1, and dimk (G(m)/P )1 ≥ e(A) + 1
for every P ∈ Ass(G(m)). Theorem 1.2 shows conversely that any 2-dimensional Noetherian
local ring (over any residue field, in equal or mixed characteristic) whose associated graded ring
G(m) is a 2-dimensional Cohen-Macaulay integral domain of maximal embedding dimension
µ(m) = e(A) + 1 satisfies (⋆). For any Noetherian local ring (A, m) of dimension d ≥ 2 with
algebraically closed residue field k = k (with no Cohen-Macaulay or normality assumption),
Theorem 1.3 proves that (⋆) holds if and only if dim A = 2 and G(m) ∼
= k[X r , X r−1 Y, . . . , Y r ]
for r = e(A) ≥ 1 (forcing Cohen-Macaulayness and normality automatically), and under
equicharacteristic if and only if dim A = 2 and Â ∼
= k[[X r , X r−1 Y, . . . , Y r ]] for some r ≥ 1, via
an elementary characteristic-free formal rigidity proof (Theorem 1.4). Finally, Theorem 1.5
disproves the unqualified conjecture and shows that neither the algebraically closed residue-field
hypothesis nor the equicharacteristic hypothesis can be omitted in the universal classification,
via three infinite families of counterexamples satisfying (⋆): (I) non-Cohen-Macaulay pullback
domains A = π −1 (k) ⊂ S of depth 1 over every non-algebraically-closed field k; (II) normal
Cohen-Macaulay Brauer-Severi cones over pointless conics (such as k[[x, y, z]]/(x2 + y 2 + z 2 )
over R or Q); and (III) mixed-characteristic normal Cohen-Macaulay Veronese domains Ap,r of
characteristic 0 with k = Fp for every prime p and every r ≥ 2.

1. Introduction
Let (A, m) be a Noetherian local ring of Krull dimension
d = dim A ≥ 1 with residue field
L
k = A/m and associated graded ring G = G(m) = n≥0 Gn , where Gn = mn /mn+1 . For any
m-primary ideal I ⊆ A, let µ(I) = ℓA (I/mI) denote its minimal number of generators, let e(A) =
e(m; A) denote the Hilbert-Samuel multiplicity of A, and let ord(I) := max{n ∈ Z≥0 : I ⊆ mn }
denote the m-adic order of I (for I ⊆ m, ord(I) ≥ 1 by Krull’s Intersection Theorem).
Motivated by Rees and J. Watanabe’s theory of m-full ideals [6] and by Takahashi and Dao’s
question relating µ(I), e(I), and Loewy length [1], Puthenpurakal, Watanabe, and Yoshida [4]
introduced the strong Rees property (SRP): an m-primary ideal I ⊆ A has SRP if
µ(J) < µ(I)

for every ideal J ⊋ I.

Puthenpurakal, Watanabe, and Yoshida proved that mℓ has SRP for all ℓ ≥ 1 whenever
depth G(m) ≥ 2 [4, Corollary 3.5], showed that mℓ having the (weak) Rees property for all
ℓ ≥ 1 implies depth G(m) ≥ 1 [4, Proposition 3.9], and verified in [4, Example 2.9] that in
a 2-dimensional regular local ring, the m-primary ideals with SRP are precisely the powers
{mn : n ≥ 1}. In Section 6 of [4], they obtained partial results for 2-dimensional rational
singularities over an algebraically closed field ([4, Proposition 6.1]) and posed the following
conjecture.
Date: December 2026.
1


2

LLUIS ERIKSSON

Conjecture 6.2 of [4]. Let (A, m) be a Noetherian local ring of dimension
d ≥ 2. If the powers mn (n ≥ 1) are the only m-primary ideals of A satisfying
the strong Rees property, then dim A = 2 and either A is a regular local ring or
Â ∼
= k[[X r , X r−1 Y, . . . , Y r ]] for some integer r ≥ 1.
Throughout this paper, we formulate the defining hypothesis of Conjecture 6.2 for a Noetherian
local ring (A, m) of dimension d ≥ 2 as condition (⋆):
(⋆) :

{I ⊆ A an m-primary ideal with SRP} = {mn : n ≥ 1}.

In Lemma 2.2 we verify that for every Noetherian local ring of dimension d ≥ 2, the seemingly
weaker one-way implication (every m-primary ideal with SRP equals mn for some n ≥ 1) is
equivalent to the exact equality (⋆). Thus there is no ambiguity between the two readings of
Conjecture 6.2.
1.1. Main Results. We settle Conjecture 6.2 of [4], establishing an affirmative classification
under the algebraically closed and equicharacteristic hypotheses (without any prior CohenMacaulay or normality assumption) together with three sharp infinite counterexample families
showing that neither of those two hypotheses can be omitted in the universal classification (we
do not classify all rings satisfying (⋆) over arbitrary non-algebraically-closed fields).
Theorem 1.1 (Unconditional Structural Consequences of (⋆)). Let (A, m) be any Noetherian
local ring of dimension d ≥ 2 satisfying (⋆), with residue field k = A/m and associated graded ring
G = G(m) (with no Cohen-Macaulay, normality, characteristic, or residue-field assumptions).
Then:
(a) dim A = 2;
(b) both A and its m-adic completion Â are 2-dimensional integral domains (that is, A is
analytically irreducible);
(c) depth G ≥ 1 and depth A ≥ 1;
(d) every associated prime P ∈ Ass(G) satisfies dimk (G/P )1 ≥ e(A) + 1.
Theorem 1.2 (Sufficient Criterion via Maximal Embedding Dimension Graded Domains). Let
(A, m) be any 2-dimensional Noetherian local ring (over an arbitrary residue field k, in equal or
mixed characteristic) whose associated graded ring G = G(m) is a 2-dimensional Cohen-Macaulay
integral domain of maximal embedding dimension µ(m) = e(A) + 1. Then:
(a) for every m-primary ideal I ⊆ m with n = ord(I) ≥ 1, one has µ(I) ≤ n e(A)+1 = µ(mn );
(b) (A, m) satisfies (⋆).
Theorem 1.3 (Complete Classification over Algebraically Closed Residue Fields). Let (A, m)
be a Noetherian local ring of dimension d ≥ 2 with algebraically closed residue field k = A/m
(with no Cohen-Macaulay or normality hypothesis).
(a) (Graded classification, equal or mixed characteristic). The ring (A, m) satisfies (⋆) if
and only if dim A = 2 and
G(m) ∼
= k[X r , X r−1 Y, . . . , Y r ]
as graded k-algebras, where r = e(A) ≥ 1. In particular, (⋆) automatically forces G(m),
A, and Â to be Cohen-Macaulay normal integral domains.
(b) (Equicharacteristic complete classification; affirmative proof of [4, Conjecture 6.2]). If,
in addition, A is equicharacteristic (equivalently, Â contains its residue field k), then
(A, m) satisfies (⋆) if and only if dim A = 2 and
Â ∼
= k[[X r , X r−1 Y, . . . , Y r ]]
as complete local k-algebras for some integer r ≥ 1 (within this classified family, r = 1
holds if and only if A is a 2-dimensional regular local ring).
The passage from the associated graded ring in Theorem 1.3(a) to the complete local ring in
Theorem 1.3(b) is provided by an elementary formal rigidity theorem valid over every field and
in every characteristic (including characteristic 2 and characteristic dividing r), requiring no
deformation cohomology.


RESOLUTION OF THE PWY CONJECTURE ON THE STRONG REES PROPERTY

3

Theorem 1.4 (Characteristic-Free Formal Rigidity of Veronese Cones). Let k be an arbitrary
field (of any characteristic), let r ≥ 1 be an integer, and let (A, m) be a complete Noetherian local
k-algebra with A/m = k such that G(m) ∼
= k[X r , X r−1 Y, . . . , Y r ] as graded k-algebras. Then
A∼
= k[[X r , X r−1 Y, . . . , Y r ]] as complete local k-algebras.
Finally, we show that the literal unqualified statement of [4, Conjecture 6.2] fails whenever
either the algebraically closed residue-field assumption or the equicharacteristic assumption is
dropped, in three structurally distinct ways.
Theorem 1.5 (Disproof of the Unqualified Conjecture: Three Sharp Counterexample Families).
Condition (⋆) admits three infinite families of 2-dimensional Noetherian local integral domains
(including complete domains in every family) that are neither regular nor isomorphic (even after
completion) to k[[X s , X s−1 Y, . . . , Y s ]] for any s ≥ 1:
(a) (Family I: non-Cohen-Macaulay pullback domains over every non-algebraically-closed
field k). √
Let L/k be any finite field extension of degree m = [L : k] ≥ 2 (for example,
C/R, Q( 2)/Q, or Fqm /Fq ), and let (S, n) be any 2-dimensional Noetherian local ring
with canonical residue map π : S ↠ S/n = L satisfying (⋆) and depth S = 2 (for example,
the complete subfamily S = L[[X r , X r−1 Y, . . . , Y r ]] for any r ≥ 1, or, when L is a
perfect field of characteristic p > 0, a mixed-characteristic complete regular local ring
such as S = W (L)[[T ]]). Then the pullback subring A := π −1 (k) ⊂ S (which equals
k + n whenever S contains a coefficient field L) is a 2-dimensional Noetherian local
integral domain, complete whenever S is complete, with maximal ideal m = n, residue
field A/m = k, depth A = depth G(m) = 1, e(A) = m e(S), and µA (mn ) = m µS (nn ) for
all n ≥ 1. Moreover, (A, m) satisfies (⋆), yet A is neither Cohen-Macaulay nor normal,
and Â ∼
̸ k[[X s , . . . , Y s ]] for all s ≥ 1.
=
(b) (Family II: normal Cohen-Macaulay Brauer-Severi cones over fields admitting a pointless
conic). Let k be any field admitting a smooth projective conic C = Proj(k[x, y, z]/(q)) ⊂
P2k with C(k) = ∅ (for example, q = x2 + y 2 + z 2 over k = R or k = Q), and let
r ≥ 1 be any integer. Let R(r) := (k[x, y, z]/(q))(r) be the r-th Veronese subring of
k[x, y, z]/(q), and let A(r) be its completion at the homogeneous maximal ideal. Then A(r)
is a 2-dimensional complete normal Cohen-Macaulay local domain with residue field k,
e(A(r) ) = 2r, and µ(mA(r) ) = 2r + 1 (and for r = 1, A(1) = k[[x, y, z]]/(q) is Gorenstein).
Moreover, A(r) satisfies (⋆), yet A(r) ∼
̸ k[[X s , . . . , Y s ]] (as abstract rings) for all s ≥ 1.
=
(c) (Family III: mixed-characteristic normal Cohen-Macaulay Veronese domains with algebraically closed residue field). Let k be any algebraically closed field of characteristic
p > 0, let (V, (p)) be any complete unramified discrete valuation ring with residue field k
(for example, V = W (k)), and let r ≥ 2 be any integer. Let

. 
p y1 · · · yr−1
Ap,r := V [[y1 , . . . , yr ]] I2
.
y1 y2 · · · yr
Then Ap,r is a 2-dimensional complete normal Cohen-Macaulay local domain of characteristic 0 with algebraically closed residue field k, G(mAp,r ) ∼
= k[X r , X r−1 Y, . . . , Y r ], and
e(Ap,r ) = r ≥ 2. Moreover, Ap,r satisfies (⋆), yet Ap,r is neither regular nor isomorphic
to k[[X s , . . . , Y s ]] for any s ≥ 1.
1.2. Outline of the Paper. Section 2 establishes the equivalence of the implication and equality
readings of Conjecture 6.2 and proves Theorem 1.1. Section 3 proves the general sufficient
criterion (Theorem 1.2). Section 4 proves Theorem 1.3(a) via an elementary characteristic-free
curve-of-minimal-degree argument and the associativity formula. Section 5 proves Theorem 1.4
(and hence Theorem 1.3(b)) by an explicit UFD syzygy-lifting algorithm in k[X, Y ]. Section 6
constructs and verifies the three counterexample families of Theorem 1.5, together with concrete
numerical tables comparing rings that satisfy and fail (⋆). Section 7 summarizes the resolution,
and Appendix A documents the accompanying supplementary computational checks, adversarial
test suite, and pure-Init Lean 4.36.0 formalization.


4

LLUIS ERIKSSON

2. Unconditional Structural Consequences of (⋆)
We begin by recalling the SRP-maximality lemma of [4], proving the equivalence of the
implication and equality formulations of Conjecture 6.2, and deriving exact generator-count
formulas for ideals of the form (x) + mN .
Lemma 2.1 (SRP-Maximality and Order Bound; cf. [4, Lemma 2.8]). Let (A, m) be a Noetherian
local ring of dimension d ≥ 2.
(a) For every m-primary ideal K ⊆ m, there exists an m-primary ideal I with K ⊆ I ⊆ m
such that I has SRP and µ(I) ≥ µ(K).
(b) If (A, m) satisfies (⋆), then µ(m1 ) < µ(m2 ) < µ(m3 ) < · · · , and for every m-primary
ideal K ⊆ m,
µ(K) ≤ µ(mord(K) ).
Proof. (a) Let F := {J : K ⊆ J ⊆ m}. Because K is m-primary, the ideal mK is also m-primary,
so ℓA (m/mK) < ∞. Every J ∈ F satisfies mK ⊆ mJ ⊆ J ⊆ m, whence µ(J) = ℓA (J/mJ) ≤
ℓA (m/mK) < ∞. Therefore {µ(J) : J ∈ F} is a nonempty bounded set of positive integers,
attaining a maximum M := maxJ∈F µ(J) ≥ µ(K). Since A is Noetherian, the nonempty family
{J ∈ F : µ(J) = M } possesses a maximal element I with respect to inclusion. Now let J ⊋ I be
any ideal of A. If J ⊆ m, then J ∈ F and maximality of I gives µ(J) < M = µ(I). If J = A,
then µ(J) = 1 < 2 ≤ d ≤ µ(m) ≤ M = µ(I) because m ∈ F and d ≥ 2. Hence I has SRP and
µ(I) = M ≥ µ(K).
(b) For every n ≥ 1, the containment mn ⊋ mn+1 is strict by Nakayama’s Lemma (since
dim A ≥ 2), so SRP of mn+1 yields µ(mn ) < µ(mn+1 ). Now let K ⊆ m be an m-primary ideal
with n = ord(K) ≥ 1. By part (a) and condition (⋆), there exists r ≥ 1 such that K ⊆ mr and
µ(K) ≤ µ(mr ). Since K ̸⊆ mn+1 , we must have r ≤ n. By strict monotonicity of j 7→ µ(mj ), we
conclude µ(K) ≤ µ(mr ) ≤ µ(mn ).
□
Lemma 2.2 (Equivalence of Implication and Equality Formulations). Let (A, m) be a Noetherian
local ring of dimension d ≥ 2. If every m-primary ideal of A satisfying SRP is of the form mn
for some integer n ≥ 1, then every power mn (n ≥ 1) satisfies SRP, so (A, m) satisfies (⋆).
Proof. Write H(n) := dimk Gn = µ(mn ) and M (n) := max1≤j≤n H(j) for n ≥ 1. Under
the implication hypothesis, Lemma 2.1(a) ensures that every m-primary ideal K ⊆ m with
r
ord(K) = n ≥ 1 is contained
L in some SRP ideal m with 1 ≤ r ≤ n and µ(K) ≤ H(r) ≤ M (n).
0
Set T := HG+ (G) = n≥0 Tn and B := G/T . Since T has finite length and dim G = d ≥ 2,
we have T0 = 0 (else G+ would be nilpotent, contradicting dim G ≥ 2), dim B = d ≥ 2, and
depth B ≥ 1. Extending scalars to k(t) and choosing a (B ⊗k k(t))-regular linear form y yields a
standard graded quotient (B ⊗k k(t))/(y) of dimension d − 1 ≥ 1, which is therefore nonzero in
every degree n ≥ 0. Hence HB (n + 1) − HB (n) ≥ 1, so HB (n + 1) > HB (n) for all n ≥ 0.
We prove by induction on n ≥ 1 that Tn = 0 and H(n) = HB (n). Fix n ≥ 1 and assume Tj = 0
(hence H(j) = HB (j)) for all 1 ≤ j < n. Since HB is strictly increasing, for every 1 ≤ j < n
we have H(j) = HB (j) < HB (n) ≤ HB (n) + dimk Tn = H(n), so H(n) = M (n). Suppose for
contradiction that Tn ̸= 0, and let K ⊆ mn be the preimage of Tn under mn ↠ Gn . Then
mn+1 ⊊ K ⊆ mn , so K is m-primary with ord(K) = n. Moreover mn+2 = m·mn+1 ⊆ mK ⊆ mn+1 ,
and mK/mn+2 = G1 Tn ⊆ Tn+1 . Therefore
µ(K) = ℓA (K/mn+1 ) + ℓA (mn+1 /mK)
= dimk Tn + H(n + 1) − dimk (G1 Tn )

≥ dimk Tn + H(n + 1) − dimk Tn+1
= dimk Tn + HB (n + 1) > dimk Tn + HB (n) = H(n) = M (n),
contradicting µ(K) ≤ M (n). Thus Tn = 0 and H(n) = HB (n) for all n ≥ 1, so H(n) is strictly
increasing and M (n) = H(n).
Finally, for any n ≥ 1 and any ideal J ⊋ mn : if J = A, then µ(J) = 1 < 2 ≤ d ≤ H(1) ≤ H(n);
if J ⊆ m, then r := ord(J) ≤ n − 1, whence µ(J) ≤ M (r) = H(r) < H(n) = µ(mn ). Hence
every mn (n ≥ 1) has SRP.
□


RESOLUTION OF THE PWY CONJECTURE ON THE STRONG REES PROPERTY

5

Lemma 2.3 (Exact Generator Counts for (x) + mN ). Let (A, m) be a Noetherian local ring of
dimension d ≥ 1, let n ≥ 1, and let x ∈ mn \ mn+1 with initial form x∗ = x + mn+1 ∈ Gn \ {0}.
Set Ā := A/(x) and m̄ := m/(x). Then:
(a) for every integer N ≥ n + 1,

µ (x) + mN = 1 + µ(m̄N );
(b) for N = n + 1,

µ (x) + mn+1 = 1 + dimk Gn+1 − dimk (x∗ G1 ).
Proof. (a) Put KN := (x) + mN . Since N ≥ n + 1, we have mKN = xm + mN +1 ⊆ (x) + mN +1 ⊆
KN . Consider the short exact sequence of k-vector spaces:
0 −→

(x) + mN
KN
(x) + mN +1
−→
−→
−→ 0.
xm + mN +1
mKN
(x) + mN +1

The right-hand term is canonically isomorphic to m̄N /m̄N +1 , whose length over A is µ(m̄N ).
The left-hand term is canonically isomorphic to (x)/((x) ∩ (xm + mN +1 )), which is a quotient of
(x)/(xm) ∼
= k, so its length is 0 or 1. If this length were 0, then x ∈ xm+mN +1 , so x(1−a) ∈ mN +1
for some a ∈ m; since 1 − a ∈ A× , this yields x ∈ mN +1 ⊆ mn+1 , contradicting x ∈
/ mn+1 .
Therefore the left-hand term has length 1, and additivity of length gives µ(KN ) = 1 + µ(m̄N ).
(b) For N = n + 1, since x ∈ mn , we have mKn+1 = xm + mn+2 ⊆ mn+1 ⊆ Kn+1 . Consider
the short exact sequence
mn+1
Kn+1
(x) + mn+1
−→
−→
−→ 0.
xm + mn+2
mKn+1
mn+1
The right-hand term is k · x∗ ⊂ Gn , which has dimension 1. The left-hand term is canonically
isomorphic to Gn+1 /(x∗ G1 ), which has dimension dimk Gn+1 − dimk (x∗ G1 ). Hence µ(Kn+1 ) =
1 + dimk Gn+1 − dimk (x∗ G1 ).
□
0 −→

Lemma 2.4 (Preservation of (⋆) under Completion). Let (A, m) be a Noetherian local ring of
dimension d ≥ 1 and let (Â, m̂) be its m-adic completion. Then (A, m) satisfies (⋆) if and only if
(Â, m̂) satisfies (⋆).
Proof. The maps I 7→ I Â and J 7→ J ∩ A define an inclusion-preserving bijection between the set
of m-primary ideals of A and the set of m̂-primary ideals of Â (because A/I ∼
= Â/I Â for every
m-primary ideal I, and every m̂-primary ideal J contains m̂N for some N , so J = (J ∩ A)Â).
Under this bijection, mn corresponds to m̂n for every n ≥ 1, and faithful flatness preserves
minimal generator counts: µÂ (I Â) = ℓÂ (I Â/m̂I Â) = ℓA (I/mI) = µA (I). Since SRP depends
solely on inclusions and minimal generator counts among m-primary ideals (together with the
unit ideal, which has µ(A) = 1 = µ(Â)), (⋆) holds in A if and only if it holds in Â.
□
We can now prove Theorem 1.1.
Proof of Theorem 1.1. Assume (A, m) is a Noetherian local ring of dimension d ≥ 2 satisfying
(⋆).
Proof of (a). Pick any element x ∈ m \ m2 , and set Ā = A/(x) and m̄ = m/(x). For
every integer N ≥ 2, the ideal KN := (x) + mN is m-primary with ord(KN ) = 1. Combining
Lemma 2.1(b) and Lemma 2.3(a) gives
(1)

1 + µ(m̄N ) = µ(KN ) ≤ µ(m)

for all N ≥ 2.

By the Hilbert-Samuel theorem applied to (Ā, m̄), the function N 7→ µ(m̄N ) = ℓĀ (m̄N /m̄N +1 )
agrees for all N ≫ 0 with a polynomial in N of degree dim Ā − 1 with positive leading coefficient
(whenever dim Ā ≥ 1). Since dim Ā ≥ d − 1 ≥ 1 by Krull’s principal ideal theorem, the uniform
upper bound (1) forces dim Ā − 1 = 0, i.e., dim Ā = 1. Hence d − 1 ≤ dim Ā = 1, so d ≤ 2.
Combined with d ≥ 2, this proves dim A = 2.
Proof of (b). By Lemma 2.4, it suffices to prove that any Noetherian local ring (A, m) of
dimension 2 satisfying (⋆) is an integral domain (applying the same argument to Â yields


6

LLUIS ERIKSSON

that Â is a 2-dimensional integral domain). Choose a minimal prime ideal p ∈ Min(A) with
dim(A/p) = dim A = 2.TSuppose for contradiction that p =
̸ (0), and pick a nonzero element
k
x ∈ p. Since p ⊆ m and k≥1 m = (0) by Krull’s Intersection Theorem, there exists an integer
n ≥ 1 with x ∈ mn \ mn+1 . Set Ā = A/(x) and m̄ = m/(x). For every N ≥ n + 1, the ideal
KN = (x) + mN is m-primary with ord(KN ) = n, so Lemma 2.1(b) and Lemma 2.3(a) yield
1 + µ(m̄N ) = µ(KN ) ≤ µ(mn )

for all N ≥ n + 1.

On the other hand, since x ∈ p, the surjection Ā = A/(x) ↠ A/p implies dim Ā ≥ dim(A/p) = 2.
Hence µ(m̄N ) grows asymptotically as a polynomial of degree dim Ā − 1 ≥ 1 with positive leading
coefficient, contradicting its boundedness by µ(mn ) − 1. Therefore p = (0), so (0) is a prime
ideal and A is an integral domain.
Proof of (c). Since A is a 2-dimensional integral domain by (a) and (b), depth A ≥ 1. For
depth G ≥ 1, this follows from [4, Proposition 3.9] (and also from Lemma 2.2, which shows
0 (G) = 0); we include the direct four-line proof for completeness. Suppose depth G = 0.
HG
+
L
Since G = n≥0 Gn is a standard graded Noetherian k-algebra with homogeneous maximal ideal
L
G+ = n≥1 Gn , there exists a nonzero homogeneous element z ∗ ∈ Gm (m ≥ 0) with G1 · z ∗ = 0.
If m = 0, then G1 = 0, so m = m2 and m = 0 by Nakayama’s Lemma, contradicting dim A = 2.
Thus m ≥ 1. Lifting z ∗ to z ∈ mm \ mm+1 , the condition G1 · z ∗ = 0 means zm ⊆ mm+2 . Setting
J := (z) + mm+1 ⊋ mm+1 , we have mJ = zm + mm+2 = mm+2 , so
µ(J) = ℓA (J/mm+2 ) = ℓA (J/mm+1 ) + ℓA (mm+1 /mm+2 ) = 1 + µ(mm+1 ) > µ(mm+1 ),
contradicting SRP of mm+1 . Hence depth G ≥ 1.
Proof of (d). Let P ∈ Ass(G) be any associated prime of G. Since G is Z≥0 -graded and
Noetherian, P is homogeneous and P = (0 :G z ∗ ) for some nonzero homogeneous element
z ∗ ∈ Gn0 (n0 ≥ 0). Because depth G ≥ 1 by (c), P ̸= G+ , so (G/P )1 ̸= 0. As G/P is a
standard graded integral domain, (G/P )m ̸= 0 for every m ≥ 0, whence the graded submodule
Gz ∗ ∼
= (G/P )(−n0 ) is nonzero in every degree n ≥ n0 . Since dim G = dim A = 2, the Hilbert
function HG (n) := dimk Gn = µ(mn ) agrees for all n ≫ 0 with a linear polynomial e(A) n + c
(where e(A) = e(G) ≥ 1). Choose an integer n ≥ max(n0 , 1) large enough that
HG (n + 1) − HG (n) = e(A).
∗
Pick any nonzero element x ∈ (Gz ∗ )n ⊆ Gn , and lift x∗ to x ∈ mn \mn+1 . Applying Lemma 2.1(b)
and Lemma 2.3(b) to the m-primary ideal K = (x) + mn+1 (which has ord(K) = n) yields
1 + HG (n + 1) − dimk (x∗ G1 ) = µ(K) ≤ µ(mn ) = HG (n),
and therefore
dimk (x∗ G1 ) ≥ HG (n + 1) − HG (n) + 1 = e(A) + 1.
·x∗

Finally, since x∗ ∈ Gz ∗ and P · z ∗ = 0, we have P1 ⊆ ker(G1 −−→ Gn+1 ), so the multiplication
map factors through G1 /P1 = (G/P )1 . Consequently,
dimk (G/P )1 ≥ dimk (x∗ G1 ) ≥ e(A) + 1.

□

3. General Sufficient Criterion for (⋆)
The argument in [4, Example 2.9] for 2-dimensional regular local rings extends directly to
every 2-dimensional local ring whose associated graded ring is a Cohen-Macaulay domain of
maximal embedding dimension, without any hypothesis on the residue field or characteristic.
Proof of Theorem 1.2. Let (A, m) be a 2-dimensional Noetherian local ring whose associated
graded ring G = G(m) is a 2-dimensional Cohen-Macaulay integral domain of maximal embedding
dimension µ(m) = e + 1, where e = e(A) = e(G) ≥ 1.
First, we compute the Hilbert function of G. Replacing G by G′ := G ⊗k k(T ) (which preserves
graded dimensions, Cohen-Macaulayness, dimension, and multiplicity while ensuring an infinite
residue field), we may choose a G′ -regular linear form y ∈ G′1 . Then G′ := G′ /(y) is a 1dimensional Cohen-Macaulay standard graded k(T )-algebra of multiplicity e with dimk(T ) G′ 1 =
(e + 1) − 1 = e. Choosing a second regular linear form w ∈ G′ 1 , the Artinian standard graded


RESOLUTION OF THE PWY CONJECTURE ON THE STRONG REES PROPERTY

7

quotient G′ /(w) has total length e, with degree-0 piece of dimension 1 and degree-1 piece of
dimension e − 1, forcing all higher degrees of G′ /(w) to vanish. Hence dimk(T ) G′ m = e for all
m ≥ 1. Summing dimk Gm − dimk Gm−1 = dimk(T ) G′ m = e from 1 to n yields
(2)

µ(mn ) = dimk Gn = e n + 1

for all n ≥ 0.

Proof of (a). Let I ⊆ m be an m-primary ideal with n = ord(I) ≥ 1, and pick f ∈ I \ mn+1 .
Then f ∗ = f + mn+1 ∈ Gn is nonzero. Since G is an integral domain, f ∗ is G-regular. By
the Valabrega-Valla criterion [5, Proposition 2.1] (which holds over any residue field), we have
(f ) ∩ mm = f mm−n for all m ≥ n and G(Ā) ∼
= G/(f ∗ ), where Ā := A/(f ) and m̄ := m/(f ). In
∗
particular, G(Ā) ∼
= G/(f ) is a 1-dimensional Cohen-Macaulay graded ring with Hilbert function
dimk G(Ā)m = dimk Gm − dimk Gm−n = (em + 1) − (e(m − n) + 1) = n e

for all m ≥ n.

Hence Ā is a 1-dimensional Cohen-Macaulay local ring of multiplicity e(Ā) = n e.
¯ ≤ e(Ā). Indeed, passing to
We claim that every m̄-primary ideal I¯ ⊆ Ā satisfies µ(I)
′
the faithfully flat extension Ā := Ā[T ]m̄[T ] (which preserves dimension, Cohen-Macaulayness,
minimal generator counts, and multiplicity, and has infinite residue field k(T )), the maximal
ideal m̄′ admits a principal minimal reduction (y) with y a non-zerodivisor on Ā′ . Writing
I¯′ := I¯Ā′ , both Ā′ /I¯′ and Ā′ /y Ā′ have finite length, and additivity of length on the chains
y I¯′ ⊆ I¯′ ⊆ Ā′ and y I¯′ ⊆ y Ā′ ⊆ Ā′ gives
ℓĀ′ (Ā′ /y I¯′ ) = ℓĀ′ (Ā′ /I¯′ ) + ℓĀ′ (I¯′ /y I¯′ ),
ℓ ′ (Ā′ /y I¯′ ) = ℓ ′ (Ā′ /y Ā′ ) + ℓ ′ (y Ā′ /y I¯′ ).
Ā

Ā

Ā

Because multiplication by the non-zerodivisor y induces an isomorphism Ā′ /I¯′ ∼
= y Ā′ /y I¯′ ,
′
′
′
′
cancelling ℓĀ′ (Ā /I¯ ) = ℓĀ′ (y Ā /y I¯ ) yields
ℓĀ′ (I¯′ /y I¯′ ) = ℓĀ′ (Ā′ /y Ā′ ) = e((y); Ā′ ) = e(Ā′ ) = e(Ā).
¯ = µ(I¯′ ) = ℓ ′ (I¯′ /m̄′ I¯′ ) ≤ ℓ ′ (I¯′ /y I¯′ ) = e(Ā) = n e.
Since y I¯′ ⊆ m̄′ I¯′ , it follows that µ(I)
Ā
Ā
¯
Applying this bound to I = I/(f ) and using the exact sequence 0 → (f ) → I → I¯ → 0, we
obtain
¯ ≤ 1 + n e = µ(mn ).
µ(I) ≤ 1 + µ(I)
Proof of (b). First, fix n ≥ 1 and let J ⊋ mn be any ideal strictly containing mn . If J = A,
then µ(J) = 1 < n e + 1 = µ(mn ) since n ≥ 1 and e ≥ 1. Otherwise J ⊆ m is m-primary with
r := ord(J) ≤ n − 1 (since J ̸⊆ mn ). By part (a),
µ(J) ≤ r e + 1 ≤ (n − 1)e + 1 < n e + 1 = µ(mn ).
Hence mn has SRP for every n ≥ 1. Conversely, let I ⊆ m be an m-primary ideal with I ̸= mn
for all n ≥ 1. Putting r = ord(I) ≥ 1, we have I ⊊ mr and, by part (a), µ(mr ) = r e + 1 ≥ µ(I).
Thus the strict containment mr ⊋ I violates SRP for I. Therefore (A, m) satisfies (⋆).
□
4. Complete Graded Classification over Algebraically Closed Fields
To prove Theorem 1.3(a), we combine Theorem 1.1 with an elementary characteristic-free
proof of the Del Pezzo-Bertini degree-codimension bound and classification of curves of minimal
degree [2] (using only basic facts on normalization, line bundles on curves, and the associativity
formula).
Proposition 4.1 (Minimal-Degree Curve Classification in Arbitrary
LCharacteristic). Let k = k
be an algebraically closed field of arbitrary characteristic, and let R = n≥0 Rn be a 2-dimensional
standard graded integral domain over R0 = k with w := dimk R1 and multiplicity e := e(R).
Then:
(a) e ≥ w − 1;
(b) equality e = w − 1 holds if and only if R ∼
= k[X e , X e−1 Y, . . . , Y e ] as graded k-algebras.


8

LLUIS ERIKSSON

Proof. Since R is a 2-dimensional standard graded integral domain over k = k, the projective
curve C := Proj(R) ⊂ Pw−1
is integral (reduced and irreducible) and nondegenerate (not
k
contained in any hyperplane of Pw−1
), of degree deg(C) = e(R) = e. Because k = k is perfect,
k
the integral curve C is geometrically reduced and hence generically smooth: its smooth locus
Csm ⊆ C is a nonempty Zariski-open, hence dense, subset of C. In particular, Csm (k) is not
contained in any proper linear subspace of Pw−1
.
k
Proof of (a). Since Csm (k) is nondegenerate in Pw−1
, we may choose w −1 linearly independent
k
smooth k-rational points p1 , . . . , pw−1 ∈ Csm (k) inductively: for each 1 ≤ j ≤ w − 1, the
linear span span(p1 , . . . , pj−1 ) has projective dimension j − 2 < w − 1, so there exists pj ∈
Csm (k) \ span(p1 , . . . , pj−1 ). Let H := span(p1 , . . . , pw−1 ) = V (x) be the unique hyperplane
through p1 , . . . , pw−1 , cut out by a nonzero linear form x ∈ R1 . Because R is a domain, x is
R-regular, so the 1-dimensional graded quotient R/(x) satisfies e(R/(x)) = e(R) = e. Each point
pi corresponds to a distinct homogeneous minimal prime qi ∈ Min(R/(x)) with R/qi ∼
= k[T ]
(so e(R/qi ) = 1) and ℓ(R/(x))qi ((R/(x))qi ) ≥ 1. By the associativity formula for multiplicity [3,
Theorem 14.7],
(3)

e = e(R/(x)) =

X


ℓ(R/(x))q (R/(x))q e(R/q) ≥

q∈Min(R/(x))

w−1
X

1 · 1 = w − 1.

i=1

Proof of (b). If R ∼
= k[X e , X e−1 Y, . . . , Y e ], then w = e + 1, so e = w − 1. Conversely, assume
e = w − 1. If e = 1, then w = 2 and R is a 2-dimensional standard graded domain generated by
two linear forms, so R ∼
= k[X, Y ]. Assume now that e ≥ 2, so C ⊂ Pek is an integral nondegenerate
curve of degree e. Choose e − 1 linearly independent smooth points p1 , . . . , pe−1 ∈ Csm (k), and
set Λ := span(p1 , . . . , pe−1 ) ∼
= Pke−2 .
First, we claim that C(k) ∩ Λ = {p1 , . . . , pe−1 }. Indeed, if there existed another point
pe ∈ (C(k) ∩ Λ) \ {p1 , . . . , pe−1 }, then picking any q ∈ C(k) \ Λ would give a hyperplane
H = span(Λ, q) containing the e + 1 distinct points p1 , . . . , pe , q ∈ C(k), whence (3) would yield
e ≥ e + 1, a contradiction.
Next, pick any smooth point q ∈ Csm (k) \ Λ, and let Hq := span(Λ, q) = V (xq ) (0 ̸= xq ∈ R1 ).
Because Hq contains the e distinct points p1 , . . . , pe−1 , q ∈ Csm (k), the associativity formula (3)
becomes
X

e=
ℓ(R/(xq ))q (R/(xq ))q e(R/q) ≥ e,
q∈Min(R/(xq ))

forcing equality term by term: the set-theoretic intersection is C(k) ∩ Hq = {p1 , . . . , pe−1 , q},
and the intersection multiplicity is ℓ(R/(xq ))qp ((R/(xq ))qp ) = 1 at every p ∈ {p1 , . . . , pe−1 , q}.
Now let ν : C̃ → C be the normalization of C, so C̃ is a smooth projective curve over k = k
and L := ν ∗ OC (1) is a line bundle on C̃ of degree deg(L) = deg(C) = e. Because ν is an
isomorphism over Csm and C(k) ∩ Hq ⊂ Csm (k), the divisor of zeros of ν ∗ (xq ) ∈ H 0 (C̃, L) is
precisely the reduced effective divisor
div0 (ν ∗ xq ) = p̃1 + · · · + p̃e−1 + q̃,
where p̃i = ν −1 (pi ) and q̃ = ν −1 (q). Let x, y ∈ R1 be a k-basis of the 2-dimensional space I(Λ)1
of linear forms vanishing on Λ. Every xq lies in ⟨x, y⟩, and ν ∗ (x), ν ∗ (y) vanish to order at least 1
at each p̃1 , . . . , p̃e−1 (with exact order 1 for xq ). Thus L(−p̃1 − · · · − p̃e−1 ) is a line bundle of
degree e − (e − 1) = 1 on C̃ carrying a 2-dimensional base-point-free subspace of global sections
spanned by ν ∗ (x), ν ∗ (y) (as varying q ∈ Csm (k) \ Λ moves the residual point q̃). This defines
a degree-1 morphism C̃ → P1k of smooth projective curves, which is therefore an isomorphism
C̃ ∼
= P1k .
Consequently, L ∼
an integral domain and ν : C̃ → C is dominant,
= OP1 (e). Because R is L
the graded k-algebra homomorphism R → n≥0 H 0 (P1k , OP1 (ne)) = k[X e , X e−1 Y, . . . , Y e ] is
injective in every degree n ≥ 0. In degree 1, this gives an injection R1 ,→ k[X, Y ]e between
k-vector spaces of equal dimension e + 1, hence an isomorphism. Since R is generated in degree
1, its image is the subalgebra generated by k[X, Y ]e , namely k[X e , X e−1 Y, . . . , Y e ].
□


RESOLUTION OF THE PWY CONJECTURE ON THE STRONG REES PROPERTY

9

We also record the elementary normality inheritance lemma needed for the final sentence of
Theorem 1.3(a).
Lemma 4.2 (Normality Inheritance from G(m)). Let (A, m) be a Noetherian local ring such
that G(m) is a normal integral domain. Then both A and Â are normal integral domains.
domain. Assume now that
Proof. If m = (0), then A = Â = G(m) is a field, hence a normal
T
m =
̸ (0). Since G(m) = G(m̂) is an integral domain and n≥1 mn = (0), the m-adic order
v(a) := ord(a) satisfies v(ab) = v(a) + v(b) on Â \ {0}, so Â (and hence A ⊆ Â) is an integral
domain and v extends to a discrete valuation on Frac(Â). Let x ∈ Frac(Â) be integral over
Â. If x = 0, then x ∈ Â trivially. Otherwise write x = a/b with a, b ∈ Â \ {0}, satisfying a
monic equation xm + c1 xm−1 + · · · + cm = 0 with ci ∈ Â. Setting d := bm−1 ̸= 0, we have
dxn ∈ Â for all n ≥ 0. Also v(x) ≥ 0 (else m v(x) < min1≤i≤m (v(ci ) + (m − i)v(x)), impossible).
In particular v(a) ≥ v(b), and in Frac(G(m)) the nonzero homogeneous fraction ξ := a∗ /b∗ of
degree v(a) − v(b) ≥ 0 satisfies d∗ (a∗ )n = (dxn )∗ (b∗ )n (by taking initial forms in the identity
dan = (dxn )bn in Â, since G(m) is an integral domain), hence d∗ ξ n = (dxn )∗ ∈ G(m) for all
n ≥ 0. Because G(m) is Noetherian, the subalgebra G(m)[ξ] ⊆ (d∗ )−1 G(m) is a finitely generated
G(m)-module, so ξ is integral over G(m). Since G(m) is normal, ξ ∈ G(m), whence a∗ = u∗0 b∗ for
some u0 ∈ Â of order v(a) − v(b). Setting a1 := a − u0 b: if a1 = 0, then x = u0 ∈ Â and we stop;
otherwise v(a1 ) > v(a) while a1 /b = x − u0 remains nonzero and integral over Â. Iterating either
P −1
terminates at some aN = 0 (giving x = N
k=0 uk ∈ Â) or produces a sequence uk ∈ Â with
PN
v(a)+N
+1 for all N . In the latter case, completeness
v(uk ) → ∞ such that a − ( k=0 uk )b ∈ m̂
P∞
of Â gives u := k=0 uk ∈ Â with a = ub, so x = u ∈ Â. Thus Â is normal, and by faithful
flatness of A → Â, A = Frac(A) ∩ Â is normal as well.
□
Proof of Theorem 1.3(a). The “if” direction follows immediately from Theorem 1.2, because
G(m) ∼
= k[X r , X r−1 Y, . . . , Y r ] is a 2-dimensional Cohen-Macaulay integral domain of multiplicity
e(A) = r and embedding dimension µ(m) = r + 1 = e(A) + 1.
For the “only if” direction, assume (A, m) is a Noetherian local ring of dimension d ≥ 2 with
algebraically closed residue field k = k satisfying (⋆). By Theorem 1.1, we have dim A = 2, A
and Â are integral domains, depth G ≥ 1, and every P ∈ Ass(G) satisfies
(4)

dimk (G/P )1 ≥ e + 1,

e := e(A) = e(G) ≥ 1.

Let P ∈ Ass(G) be any associated prime of G. Since depth G ≥ 1, P =
̸ G+ , so dim(G/P ) ∈ {1, 2}.
If dim(G/P ) = 1, then G/P is a 1-dimensional standard graded integral domain over k = k,
so Proj(G/P ) is a single k-rational point and G/P ∼
= k[T ], giving dimk (G/P )1 = 1 < e + 1,
contradicting (4). Therefore G has no associated primes of dimension 1; every P ∈ Ass(G) is a
minimal prime of dimension 2 (i.e., Ass(G) = Min(G)).
For each P ∈ Min(G), the quotient G/P is a 2-dimensional standard graded integral domain
over k = k, so Proposition 4.1(a) combined with (4) yields
e(G/P ) ≥ dimk (G/P )1 − 1 ≥ (e + 1) − 1 = e.
Applying the associativity formula for multiplicity to the 2-dimensional graded ring G,
X
X
e = e(G) =
ℓGP (GP ) e(G/P ) ≥
ℓGP (GP ) e.
P ∈Min(G)

P ∈Min(G)

Since e ≥ 1 and every term has ℓGP (GP ) ≥ 1 and e(G/P ) ≥ e, dividing by e forces:
(i) Min(G) = Ass(G) = {P } consists of a single prime ideal P ;
(ii) ℓGP (GP ) = 1, so GP is a field; because Ass(G) = {P }, every element outside P is a
non-zerodivisor on G, so the localization map G → GP is injective, forcing P = (0) and
hence G is an integral domain;
(iii) e(G) = dimk G1 − 1 = e.


10

LLUIS ERIKSSON

Proposition 4.1(b) therefore yields a graded k-algebra isomorphism G ∼
= k[X e , X e−1 Y, . . . , Y e ].
e
e−1
e
Since k[X , X Y, . . . , Y ] is a 2-dimensional Cohen-Macaulay normal domain in every characteristic (it is a free k[X e , Y e ]-module of rank e, and its exponent semigroup {(a, b) ∈ Z2≥0 : e | (a+b)}
is saturated), it follows that G(m) is Cohen-Macaulay (hence A and Â are Cohen-Macaulay)
and that A and Â are normal domains by Lemma 4.2.
□
5. Characteristic-Free Formal Rigidity of Veronese Cones
We now prove Theorem 1.4, which immediately yields Theorem 1.3(b).
Proof of Theorem 1.4. If r = 1, then G(m) ∼
= k[X, Y ] so µ(m) = 2. Choosing a0 , a1 ∈ m
lifting X, Y ∈ G(m)1 defines a continuous k-algebra homomorphism k[[X, Y ]] → A inducing an
isomorphism on associated graded rings, which is therefore an isomorphism since both rings are
complete and separated [3, Theorem 8.4].
Assume now that r ≥ 2. Let Vr := k[X r , X r−1 Y, . . . , Y r ], let ps := X r−s Y s ∈ (Vr )1 for
0 ≤ s ≤ r, and identify G(m) = Vr via the given graded k-algebra isomorphism, so G(m)m =
k[X, Y ]rm for every m ≥ 0. Recall that Vr ∼
= k[z0 , . . . , zr ]/I0 , where I0 is the homogeneous ideal
generated by the 2 × 2 Hankel minors
Mi,j := zi zj+1 − zi+1 zj

(0 ≤ i < j ≤ r − 1),

and therefore its completion at the homogeneous maximal ideal is k[[z0 , . . . , zr ]]/I0 k[[z0 , . . . , zr ]] ∼
=
k[[X r , X r−1 Y, . . . , Y r ]].
(N )
(N )
We construct recursively, for each integer N ≥ 2, elements a0 , . . . , ar ∈ m satisfying:
(2)

(i) (as )∗ = ps in G(m)1 for all 0 ≤ s ≤ r;
(N +1)
(N )
(ii) as
≡ as (mod mN ) for all N ≥ 2 and 0 ≤ s ≤ r;
(N )
(N ) (N )
(N ) (N )
(iii) ri,j := ai aj+1 − ai+1 aj ∈ mN +1 for all 0 ≤ i < j ≤ r − 1.
(2)

(2)

Base case N = 2. Choose any lifts a0 , . . . , ar ∈ m of p0 , . . . , pr ∈ G(m)1 . Since pi pj+1 −
(2)
pi+1 pj = 0 in G(m)2 = m2 /m3 , we have ri,j ∈ m3 for all 0 ≤ i < j ≤ r − 1.
(N )

Inductive step N → N + 1 (N ≥ 2). Drop the superscript (N ) and write as = as and
ri,j = ai aj+1 − ai+1 aj ∈ mN +1 (extending antisymmetrically to all 0 ≤ i, j ≤ r − 1 by rj,i = −ri,j
and ri,i = 0). Let hi,j ∈ G(m)N +1 = k[X, Y ]r(N +1) denote the class of ri,j modulo mN +2 .
We seek perturbations b0 , . . . , br ∈ mN , with classes u0 , . . . , ur ∈ G(m)N = k[X, Y ]rN , such
that a′s := as + bs satisfies a′i a′j+1 − a′i+1 a′j ∈ mN +2 for all 0 ≤ i < j ≤ r − 1. Because N ≥ 2
implies 2N ≥ N + 2, every product bs bt lies in m2N ⊆ mN +2 , so modulo mN +2 :
a′i a′j+1 − a′i+1 a′j ≡ ri,j + (ai bj+1 + aj+1 bi − ai+1 bj − aj bi+1 )

(mod mN +2 ).

Thus it suffices to find homogeneous polynomials u0 , . . . , ur ∈ k[X, Y ]rN satisfying
(5)

pi uj+1 + pj+1 ui − pi+1 uj − pj ui+1 = −hi,j

in k[X, Y ]r(N +1)

for all 0 ≤ i < j ≤ r − 1.
Case r = 2. Here (i, j) = (0, 1) is the unique pair, and (5) reads X 2 u2 +Y 2 u0 −2XY u1 = −h0,1
in k[X, Y ]2N +2 . Set u1 := 0. Every monomial X a Y b of degree 2N + 2 ≥ 6 has either a ≥ 2 or
b ≥ 2 (if a ≤ 1, then b = 2N + 2 − a ≥ 5 ≥ 2). Grouping all terms of −h0,1 with a ≥ 2 into X 2 u2
and the remaining terms into Y 2 u0 solves (5) in every characteristic (including char k = 2).
Case r ≥ 3. For any 0 ≤ i, j, ℓ ≤ r − 1, expanding the 3 × 3 determinant with two identical
rows yields the exact Plücker syzygy in A:
aℓ ri,j − aj ri,ℓ + ai rj,ℓ = 0.
Reducing modulo mN +3 gives the exact polynomial identity in k[X, Y ]r(N +2) :
(6)

pℓ hi,j − pj hi,ℓ + pi hj,ℓ = 0

(0 ≤ i, j, ℓ ≤ r − 1).


RESOLUTION OF THE PWY CONJECTURE ON THE STRONG REES PROPERTY

11

Observe next that because Xps+1 = Y ps for every 0 ≤ s ≤ r − 1, multiplying the left-hand side
of (5) by X yields the exact identity

(7)
X pi uj+1 + pj+1 ui − pi+1 uj − pj ui+1 = pj (Y ui − Xui+1 ) − pi (Y uj − Xuj+1 ).
Hence (5) is solved by a two-step UFD construction in k[X, Y ]:
Step A (Solving Xhi,j = pi vj − pj vi ). Consider h0,r−1 ∈ k[X, Y ]r(N +1) . Every monomial
X a Y b of degree r(N + 1) ≥ 3r satisfies either a ≥ r − 1 or b ≥ r − 1 (if a ≤ r − 2, then
b ≥ r(N + 1) − (r − 2) = rN + 2 ≥ 2r + 2 > r − 1). Thus we can choose v0 , vr−1 ∈ k[X, Y ]rN +1
such that
h0,r−1 = X r−1 vr−1 − Y r−1 v0 .
For every 1 ≤ m ≤ r − 2, applying (6) to (i, j, ℓ) = (0, m, r − 1) and cancelling X gives
Y r−1 h0,m − X r−m−1 Y m h0,r−1 + X r−1 hm,r−1 = 0.
Substituting h0,r−1 = X r−1 vr−1 − Y r−1 v0 and rearranging yields


Y r−1 h0,m + X r−m−1 Y m v0 = X r−1 X r−m−1 Y m vr−1 − hm,r−1 .
Since k[X, Y ] is a UFD and gcd(X r−1 , Y r−1 ) = 1, we have X r−1 | (h0,m + X r−m−1 Y m v0 ), so
h0,m + X r−m−1 Y m v0
∈ k[X, Y ]rN +1
(1 ≤ m ≤ r − 2)
X r−1
is a well-defined homogeneous polynomial satisfying Xh0,m = X r vm −X r−m Y m v0 = p0 vm −pm v0
(which also holds for m = r − 1 and trivially for m = 0). Now for any 0 ≤ i < j ≤ r − 1, applying
(6) with ℓ = 0 gives p0 hi,j = pi h0,j − pj h0,i , whence
vm :=

p0 (Xhi,j ) = pi (p0 vj − pj v0 ) − pj (p0 vi − pi v0 ) = p0 (pi vj − pj vi ).
Cancelling p0 = X r ̸= 0 in the integral domain k[X, Y ] establishes
Xhi,j = pi vj − pj vi

(8)

for all 0 ≤ i < j ≤ r − 1.

Pr−1 i r−1−i
Step B (Solving Y ui − Xui+1 = vi ). Form the weighted sum W :=
vi ∈
i=0 X Y
a
b
k[X, Y ]rN +r . Because every monomial X Y of degree rN + r ≥ 3r satisfies either a ≥ r or
b ≥ r, there exist u0 , ur ∈ k[X, Y ]rN such that
r

r

Y u0 − X ur =

(9)

r−1
X

X i Y r−1−i vi .

i=0

We construct u1 , . . . , ur−1 ∈ k[X, Y ]rN inductively so that Y ui − Xui+1 = vi for 0 ≤ i ≤ r − 1.
Suppose u0 , . . . , uk (0 ≤ k ≤ r − 1) satisfy Y ui − Xui+1 = vi for all 0 ≤ i < k. By the telescoping
identity
k−1
k−1
X
X
X i Y r−1−i vi =
X i Y r−1−i (Y ui − Xui+1 ) = Y r u0 − X k Y r−k uk ,
i=0

i=0

subtracting this partial sum from (9) and dividing by X k in the integral domain k[X, Y ] gives
Y r−k uk − X r−k ur =

r−1
X

X i−k Y r−1−i vi .

i=k

For k < r − 1, reducing modulo X yields Y r−k uk ≡ Y r−1−k vk (mod X), so X | (Y uk − vk ) and
we define uk+1 := (Y uk − vk )/X ∈ k[X, Y ]rN . For the final index k = r − 1, the equation reads
directly Y ur−1 − Xur = vr−1 , matching the pre-chosen ur .
Combining (7), (8), and Y ui − Xui+1 = vi gives

X pi uj+1 + pj+1 ui − pi+1 uj − pj ui+1 = pj vi − pi vj = −Xhi,j ,
and cancelling X ̸= 0 yields (5) for all 0 ≤ i < j ≤ r − 1. Lifting u0 , . . . , ur to b0 , . . . , br ∈ mN
completes the inductive step N → N + 1.
(N +1)
(N )
Passage to the limit. Since A is m-adically complete and as
− as ∈ mN , the limits
(N )
(2)
ãs := limN →∞ as ∈ m exist for all 0 ≤ s ≤ r. They satisfy ãs ≡ as (mod m2 ) (hence ã∗s = ps


12

LLUIS ERIKSSON

T
in G(m)1 ) and ãi ãj+1 − ãi+1 ãj ∈ N ≥2 mN +1 = (0) for all 0 ≤ i < j ≤ r − 1. Thus there is a
well-defined continuous local k-algebra homomorphism
Φ : k[[z0 , . . . , zr ]]/I0 k[[z0 , . . . , zr ]] −→ A,

zs 7−→ ãs ,

∼

inducing the identity isomorphism Vr −
→ G(m) on associated graded rings. Since both rings are
complete and separated, Φ is an isomorphism [3, Theorem 8.4], giving A ∼
= k[[X r , X r−1 Y, . . . , Y r ]].
□
Proof of Theorem 1.3(b). Assume (A, m) is an equicharacteristic Noetherian local ring of dimension d ≥ 2 with algebraically closed residue field k = A/m. By Cohen’s structure theorem,
the m-adic completion Â is a complete Noetherian local k-algebra with Â/m̂ = k. If (A, m)
satisfies (⋆), then Theorem 1.3(a) gives dim A = 2 and G(m̂) = G(m) ∼
= k[X r , X r−1 Y, . . . , Y r ] for
r
r−1
r
∼
r = e(A) ≥ 1, whence Theorem 1.4 yields Â = k[[X , X Y, . . . , Y ]]. Conversely, if dim A = 2
and Â ∼
= k[X r , X r−1 Y, . . . , Y r ], so
= k[[X r , X r−1 Y, . . . , Y r ]] for some r ≥ 1, then G(m) = G(m̂) ∼
(A, m) satisfies (⋆) by Theorem 1.3(a). Within this classified family Â ∼
= k[[X r , . . . , Y r ]], A is
regular if and only if µ(m) = r + 1 = 2, i.e., r = 1.
□
6. Disproof of the Unqualified Conjecture: Three Sharp Counterexample
Families
We now prove Theorem 1.5, verifying each of the three infinite counterexample families
independently.
Proof of Theorem 1.5. (a) Family I: Non-Cohen-Macaulay pullback domains over any nonalgebraically-closed field k. Let L/k be a finite field extension of degree m = [L : k] ≥ 2, and let
(S, n) be a 2-dimensional Noetherian local ring with canonical residue map π : S ↠ S/n = L
satisfying (⋆) and depth S = 2 (for instance, the complete subfamily S = L[[X r , X r−1 Y, . . . , Y r ]]
for any r ≥ 1, which satisfies (⋆) by Theorem 1.2 and has depth S = 2, or, when L is a perfect field
of characteristic p > 0, a mixed-characteristic complete regular local ring such as S = W (L)[[T ]]).
By Theorem 1.1(b), S is an integral domain. Define the pullback subring
A := π −1 (k) ⊂ S,
without assuming any coefficient-field embedding L ,→ S (when S contains a coefficient field L,
one has A = k + n).
First, choose lifts α1 = 1, α2 , . . . , αm ∈ S of a k-basis of L. For any s ∈ S, writing
Pm
Pm π(s) =
−1 (k) of c , we have s −
c
π(α
)
with
c
∈
k
and
choosing
lifts
a
∈
A
=
π
i
i
i
i
i
i=1
i=1 ai αi ∈
P
ker(π) = n ⊆ A, so S = m
Aα
is
a
finitely
generated
A-module.
Since
S
is
Noetherian
i
i=1
and finite over A, the Eakin-Nagata theorem [3, Theorem 3.7] implies that A is Noetherian,
and integrality gives dim A = dim S = 2; as a subring of the domain S, A is an integral
domain. Moreover, m := n = ker(π) ⊂ A is the unique maximal ideal of A: if a ∈ A \ m, then
π(a) ∈ k × ⊂ L× , so a ∈ S × and π(a−1 ) = π(a)−1 ∈ k × , whence a−1 ∈ π −1 (k) = A. Thus (A, m)
is a 2-dimensional Noetherian local integral domain with A/m = k. Because m = n as subsets
of S and n is an S-ideal, we have mS = nS = n = m and mn = nn for all n ≥ 1. When S is
complete, A is closed in S (being a union of cosets of the open ideal n), so Â = lim A/mn = A is
←−
complete.
For every n ≥ 1, mn /mn+1 = nn /nn+1 is an L-vector space of dimension µS (nn ), hence a
k-vector space of dimension µA (mn ) = m µS (nn ). Summing over 1 ≤ j < n gives ℓA (A/mn ) =
1 + m(ℓS (S/nn ) − 1), whence e(A) = m e(S). From the short exact sequence of finite A-modules
0 → A → S → L/k → 0, where depthA S = depthS S = 2 and L/k ∼
= k m−1 has nonzero finite
length (m ≥ 2), the long exact sequence of local cohomology gives Hm1 (A) ∼
= L/k ̸= 0, so
depth A = 1. Because depth Â = depth A = 1 while every Veronese ring k[[X s , . . . , Y s ]] has
depth 2, Â ̸∼
= k[[X s , . . . , Y s ]] for every s ≥ 1, and A is neither Cohen-Macaulay nor normal
(since 2-dimensional normal local domains are Cohen-Macaulay by Serre’s criterion).
We now prove that (A, m) satisfies (⋆). Let I ⊆ m be any m-primary ideal of A, and set
I ′ := IS ⊆ n = m (so I ′ is both an S-ideal and an A-ideal containing I). Using the coefficient-free


RESOLUTION OF THE PWY CONJECTURE ON THE STRONG REES PROPERTY

13

identity mS = n = m, we have
mI ′ = m(IS) = (mS)I = nI = mI.
Consequently, mI = mI ′ ⊆ I ⊆ I ′ , so
(10)

µA (I ′ ) − µA (I) = ℓA (I ′ /mI) − ℓA (I/mI) = ℓA (I ′ /I) ≥ 0,

with strict inequality µA (I ′ ) > µA (I) whenever I ⊊ I ′ . Moreover, for every S-ideal J ⊆ n,
J/mJ = J/nJ is an L-vector space, so µA (J) = m µS (J).
• If I has SRP in A, then (10) forces I = I ′ = IS (else I ′ ⊋ I has µA (I ′ ) > µA (I),
contradicting SRP of I). For any proper S-ideal J with I ⊊ J ⊆ n, we have J ⊆ n =
m ⊂ A, so J is also an A-ideal strictly containing I, whence m µS (J) = µA (J) < µA (I) =
m µS (I) and thus µS (J) < µS (I). For the unit ideal J = S, one has µS (S) = 1 < 2 ≤
µS (I) because I is n-primary in the 2-dimensional local ring S (by Krull’s principal ideal
theorem). Thus I has SRP in S; since S satisfies (⋆), I = nn = mn for some n ≥ 1.
• Conversely, fix n ≥ 1 and let J ⊋ mn be any ideal of A. If J = A, then µA (J) = 1 <
m µS (nn ) = µA (mn ). Otherwise J ⊆ m, and J ′ = JS ⊇ J ⊋ mn = nn is an S-ideal
strictly containing nn . Because nn has SRP in S, (10) gives
µA (J) ≤ µA (J ′ ) = m µS (J ′ ) < m µS (nn ) = µA (mn ).
Hence every mn (n ≥ 1) has SRP in A.
Therefore (A, m) satisfies (⋆), and since 1 ≤ depth G(m) ≤ depth A = 1 (by Theorem 1.1(c) and
lifting of G(m)-regular sequences to A), we also obtain depth G(m) = 1.
(b) Family II: Normal Cohen-Macaulay Brauer-Severi cones over pointless conics. Let k be
a field admitting a smooth projective conic C = Proj(k[x, y, z]/(q)) ⊂ P2k with C(k) = ∅ (for
instance, q = x2 + y 2 + z 2 over k = R or k = Q, where x2 + y 2 + z 2 = L
0 has only the trivial
solution over Q and R). Fix r ≥ 1, let R := k[x, y, z]/(q), let R(r) := n≥0 Rrn be its r-th
Veronese subring, and let A(r) be the completion of R(r) at its homogeneous maximal ideal.
Since R(r) is a standard graded k-algebra, G(mA(r) ) ∼
= R(r) .
Over an algebraic closure k, the smooth conic Ck ⊂ P2k is isomorphic to P1k embedded by
|OP1 (2)|, so R ⊗k k ∼
= k[X 2 , XY, Y 2 ] and hence
R(r) ⊗k k ∼
= k[X 2r , X 2r−1 Y, . . . , Y 2r ].
Because the base-change R(r) ⊗k k is a 2-dimensional Cohen-Macaulay normal integral domain of
multiplicity 2r and embedding dimension 2r + 1, faithfully flat descent along k ,→ k implies that
G(mA(r) ) ∼
= R(r) is itself a 2-dimensional Cohen-Macaulay normal integral domain of multiplicity
e(A(r) ) = 2r and maximal embedding dimension µ(mA(r) ) = 2r + 1. Consequently, A(r) is
a 2-dimensional complete Cohen-Macaulay normal local domain (by Lemma 4.2; for r = 1,
A(1) = k[[x, y, z]]/(q) is a hypersurface and hence Gorenstein), and Theorem 1.2 implies that
A(r) satisfies (⋆).
However, A(r) ̸∼
= k[[X s , X s−1 Y, . . . , Y s ]] as abstract rings for every s ≥ 1. Indeed, any local∼
∼
ring isomorphism φ : A(r) −
→ k[[X s , . . . , Y s ]] induces a field automorphism σ : k −
→ k on residue
∼
fields and a σ-semilinear graded ring isomorphism R(r) ∼
→ k[X s , . . . , Y s ]. Composing
= G(mA(r) ) −
with the coefficientwise automorphism σ −1 on k[X s , . . . , Y s ] yields a k-linear graded algebra
∼
isomorphism R(r) −
→ k[X s , . . . , Y s ], and hence a k-scheme isomorphism C ∼
= Proj(R(r) ) ∼
=
s
s
1
Proj(k[X , . . . , Y ]) ∼
= Pk , contradicting C(k) = ∅.
(c) Family III: Mixed-characteristic normal Cohen-Macaulay Veronese domains with algebraically closed residue field of characteristic p > 0. Let k be an algebraically closed field of
characteristic p > 0, let (V, (p)) be a complete unramified discrete valuation ring with residue field
k, and let r ≥ 2. Set R := V [[y1 , . . . , yr ]], a complete regular local ring of dimension r + 1 with
maximal ideal mR = (p, y1 , . . . , yr ) and associated graded ring G(mR ) ∼
= k[z0 , z1 , . . . , zr ] (where
∗
∗
z0 = p and zj = yj ). Let J ⊂ R be the ideal generated by the 2×2 minors gi,j := yi yj+1 −yi+1 yj
(0 ≤ i < j ≤ r − 1, where y0 := p), and set Ap,r := R/J.


14

LLUIS ERIKSSON

To determine dim Ap,r and G(mAp,r ), let V ′ := V [u]/(ur − p) be the Eisenstein extension of
V adjoining an r-th root u = p1/r of p (a complete discrete valuation ring with uniformizer u
and residue field k), and consider the continuous local V -algebra homomorphism
ψ : R = V [[y1 , . . . , yr ]] −→ V ′ [[T ]],
Setting y0

yj 7−→ ur−j T j

(1 ≤ j ≤ r).

= p = ur = ur−0 T 0 , every 2 × 2 minor satisfies identically
ψ(yi yj+1 − yi+1 yj ) = ur−i T i · ur−j−1 T j+1 − ur−i−1 T i+1 · ur−j T j = 0

for all 0 ≤ i < j ≤ r − 1. Thus ψ factors through a homomorphism ψ̄ : Ap,r → V ′ [[T ]]. The
image im(ψ) contains the 2-dimensional complete local subring V [[T r ]] (since ψ(yr ) = T r ),
and V ′ [[T ]] is finite (generated by {ua T b : 0 ≤ a, b ≤ r − 1}) over V [[T r ]]; by going-up,
dim(im(ψ)) = dim V [[T r ]] = 2, whence dim Ap,r ≥ 2.
On the other hand, each minor gi,j ∈ J lies in m2R and has initial form zi zj+1 −zi+1 zj ∈ G(mR )2 .
Thus the Veronese ideal IVer = (zi zj+1 − zi+1 zj : 0 ≤ i < j ≤ r − 1) is contained in the initial
ideal J ∗ ⊆ G(mR ), giving a graded surjection
k[X r , X r−1 Y, . . . , Y r ] ∼
= G(mR )/IVer ↠ G(mR )/J ∗ = G(mA ).
p,r

Because the left-hand side is a 2-dimensional integral domain and dim G(mAp,r ) = dim Ap,r ≥ 2,
the kernel of this surjection must be (0) (any nonzero ideal of a 2-dimensional domain has
quotient of dimension ≤ 1). Therefore dim Ap,r = 2 and
G(mA ) ∼
= k[X r , X r−1 Y, . . . , Y r ].
p,r

In particular, G(mAp,r ) is a 2-dimensional Cohen-Macaulay normal integral domain of multiplicity
e(Ap,r ) = r ≥ 2 and maximal embedding dimension r +1. Hence Ap,r is a 2-dimensional complete
Cohen-Macaulay normal local domain (by Lemma 4.2), and Theorem 1.2 implies that Ap,r
satisfies (⋆). Moreover, p∗ = z0 ̸= 0 in G(mAp,r )1 implies p ̸= 0 in the integral domain Ap,r ,
so pn ̸= 0 for all n ≥ 1 and char(Ap,r ) = 0 ̸= p = char(k). Thus Ap,r is neither regular (as
e(Ap,r ) = r ≥ 2) nor isomorphic to k[[X s , . . . , Y s ]] (which has characteristic p > 0) for any
s ≥ 1.
□
Remark 6.1 (Depth-1 Associated Graded Rings with Every mn Having SRP). Puthenpurakal,
Watanabe, and Yoshida proved in [4, Corollary 3.5] that depth G(m) ≥ 2 implies every power
mℓ (ℓ ≥ 1) has SRP. Family I of Theorem 1.5(a) shows that depth G(m) ≥ 2 is not necessary
even for the much stronger condition (⋆): for S = L[[X r , . . . , Y r ]] and [L : k] = m ≥ 2, the ring
1 (G(m)) ∼ L/k concentrated in degree 0),
A = k + n has depth A = depth G(m) = 1 (with HG
=
+
n
yet every m has SRP and indeed (⋆) holds.
6.1. Concrete Examples, Rank Formula, and Exact Witnesses. To illustrate Theorems 1.1, 1.4, and 1.5, Tables 1, 2, and 3 record explicit witnesses and invariants.
In Table 1, Rows 1, 3, 4, and 6 are 2-dimensional non-Cohen-Macaulay monomial domains
(in each case, taking (u, v; h) to be (s2 , t; s), (s3 , t; s), (s4 , t4 ; s2 t2 ), and (s2 , t2 ; s) respectively,
one has h ∈
/ A while uh, vh ∈ A, so v(uh) = u(vh) ∈ uA with uh ∈
/ uA, certifying depth A = 1).
Rows 2 and 5 are 2-dimensional Cohen-Macaulay non-MED domains: Row 2 is a free module
of rank 4 over k[[s2 , t2 ]] with basis {1, st, s3 , s4 t}, and Row 5 is the Gorenstein hypersurface
k[[U, V, W ]]/(V 3 − U 2 W ). Rows 7 and 8 illustrate higher dimension (3D regular) and a 2D
normal Gorenstein rational double point (A2 ) whose associated graded ring k[x, y, z]/(xy) is not
a domain.
For Table 2, let S = k[X, Y ], r ≥ 2, N ≥ 2, and t := rN . Define the linearized minor map

(r2)
Dr,N : Str+1 −→ St+r
,
Dr,N (u)i,j := − pi uj+1 + pj+1 ui − pi+1 uj − pj ui+1
(r2)
(0 ≤ i < j ≤ r − 1), and define Syzr,N ⊆ St+r
to be the k-subspace of tuples (hi,j )0≤i<j≤r−1
satisfying the compatibility equations (6) (all of St+2 when r = 2). Theorem 1.4 proves
im(Dr,N ) = Syzr,N in every characteristic. Furthermore, the exact rank is given uniformly by
rank(Dr,N ) = dimk Syzr,N = (r − 1)(rN + 3).


RESOLUTION OF THE PWY CONJECTURE ON THE STRONG REES PROPERTY

15

Table 1. Explicit failure witnesses K = (x) + m2 with µ(K) > µ(m) in rings
violating (⋆). Each witness guarantees, by Lemma 2.1(a), a non-power SRP ideal
I ⊇ K.
Local ring (A, m)

dim A, CM? µ(m) Witness x ∈ m \ m2 µ((x) + m2 )

k[[s2 , s3 , st, t]]
k[[s2 , st, t2 , s3 ]]
k[[s3 , s4 , s5 , st, s2 t, t]]
k[[s4 , s3 t, st3 , t4 ]] (Macaulay)
k[[s3 , s2 t, t3 ]]
k[[s2 , s3 , s2 t, t2 , t3 , st2 ]]
k[[x, y, z]] (regular 3D)
k[[x, y, z]]/(xy − z 3 ) (A2 )

2, non-CM
2, CM
2, non-CM
2, non-CM
2, CM
2, non-CM
3, CM
2, CM

4
4
6
4
3
6
3
3

st
s3
s2 t
t4
t3
t3
x
x

5
6
8
6
4
9
4
4

Indeed, for r = 2 one has dimk S2N +2 = 2N + 3 = (2 − 1)(2N + 3). For r ≥ 3, setting
r , B(u) = Y u −Xu
qi := X r−1−i Y i ∈ Sr−1 , (7) factors Dr,N = C◦B through B : Str+1 → St+1
i
i
i+1 ,
r
and C : St+1 → Syzr,N , C(v)i,j = qi vj − qj vi . Step B shows that B is surjective, and Step A
shows im(C) = Syzr,N . An element v ∈ ker(C) satisfies q0 vj = qj v0 for all j, in particular
X r−1 vr−1 = Y r−1 v0 ; coprimality in S yields v0 = X r−1 c for a unique c ∈ St−r+2 , forcing
vj = qj c for all 0 ≤ j ≤ r − 1. Thus dimk ker(C) = dimk St−r+2 = t − r + 3, and therefore
r ) − dim ker(C) = r(t + 2) − (t − r + 3) = (r − 1)(t + 3) = (r − 1)(rN + 3).
rank(Dr,N ) = dimk (St+1
k
r+1
Table 2. Exact rank verification of Dr,N : SrN
→ Syzr,N across 52 triples
(r, N, char k) with char k ∈ {0, 2, 3, 5}. In every case, rank(Dr,N ) = dimk Syzr,N =
(r − 1)(rN + 3), and the constructive UFD algorithm (Steps A and B of Theorem 1.4) solves (5) identically on every basis vector of Syzr,N .

r N
2
2
2
3
3
3
4
4
4
5
5
6
6

2
3
4
2
3
4
2
3
4
2
3
2
3

dim Syzr,N
7
9
11
18
24
30
33
45
57
52
72
75
105

rank(Dr,N ) over Q over F2 over F3 over F5
7
9
11
18
24
30
33
45
57
52
72
75
105

7
9
11
18
24
30
33
45
57
52
72
75
105

7
9
11
18
24
30
33
45
57
52
72
75
105

7
9
11
18
24
30
33
45
57
52
72
75
105

7. Conclusion
We have resolved Conjecture 6.2 of Puthenpurakal, Watanabe, and Yoshida [4]. First,
Lemma 2.2 shows that for every Noetherian local ring (A, m) of dimension d ≥ 2, the one-way
implication (every SRP ideal is a power mn ) is equivalent to the exact equality (⋆). Unconditionally (Theorem 1.1), condition (⋆) forces dim A = 2, analytic irreducibility (A and Â are
domains), depth G(m) ≥ 1, and dimk (G(m)/P )1 ≥ e(A) + 1 for every P ∈ Ass(G(m)). Over an
algebraically closed residue field k = k (with no Cohen-Macaulay or normality assumption),
Theorem 1.3(a) proves that (⋆) holds if and only if dim A = 2 and G(m) ∼
= k[X r , X r−1 Y, . . . , Y r ]
for r = e(A) ≥ 1, and under equicharacteristic Theorem 1.3(b) and Theorem 1.4 prove that


16

LLUIS ERIKSSON

Table 3. Exact invariants of representative complete counterexamples from
Families I, II, and III (Theorem 1.5), all satisfying (⋆) yet failing the unqualified
conclusion of [4, Conjecture 6.2].
Counterexample ring

Family

π −1 (k) ⊂ L[[X, Y ]] ([L : k] = 2)
I
π −1 (k) ⊂ L[[X 2 , XY, Y 2 ]] ([L : k] = 2)
I
π −1 (k) ⊂ L[[X, Y ]] ([L : k] = 3)
I
Q[[x, y, z]]/(x2 + y 2 + z 2 )
II (r = 1)
2 + y 2 + z 2 ))(2)
(Q[x, y, z]/(x\
II (r = 2)
W (Fp )[[y1 , y2 ]]/(py2 − y12 )
III (r = 2)
Ap,3 over W (Fp )
III (r = 3)

depth A e(A) µ(m) (HG (1), . . . , HG (5))

Obstruction

1
1
1
2

2
4
3
2

4
6
6
3

(4, 6, 8, 10, 12)
(6, 10, 14, 18, 22)
(6, 9, 12, 15, 18)
(3, 5, 7, 9, 11)

Non-CM (depth = 1)
Non-CM (depth = 1)
Non-CM (depth = 1)
C(Q) = ∅

2
2
2

4
2
3

5
3
4

(5, 9, 13, 17, 21)
(3, 5, 7, 9, 11)
(4, 7, 10, 13, 16)

C(Q) = ∅
Mixed char (0 ̸= p)
Mixed char (0 ̸= p)

(⋆) holds if and only if dim A = 2 and Â ∼
= k[[X r , X r−1 Y, . . . , Y r ]] for some r ≥ 1. Conversely,
Theorem 1.5 disproves the unqualified conjecture and demonstrates that neither the algebraically
closed residue-field hypothesis nor the equicharacteristic hypothesis can be omitted in this universal classification, via three infinite families of counterexamples: non-Cohen-Macaulay pullback
domains A = π −1 (k) ⊂ S over every non-algebraically-closed field (Family I), normal CohenMacaulay Brauer-Severi cones over pointless conics (Family II), and mixed-characteristic normal
Cohen-Macaulay Veronese domains with algebraically closed residue field k = Fp (Family III).
Appendix A. Supplementary Computational Verification and Lean 4 Audit
All mathematical proofs in Sections 2 through 6 are complete conventional proofs requiring no
computer assistance or external files. As a supplementary audit layer, the public MIT repository
accompanying this paper,
https://github.com/lluiseriksson/puthenpurakal-watanabe-yoshida-strong-rees,
provides finite computational cross-checks (run under Python 3.12 with sympy, mpmath, and
pytest) and a partial Lean 4.36.0 Init-only formalization of nine core algebraic and ordertheoretic lemmas. All text files use Linux LF line endings enforced by .gitattributes, and
file integrity is checked by sha256sum --check SHA256SUMS in GitHub Actions continuous
integration.
A.1. Artifact Inventory, Exact Commands, and Finite Verified Ranges. Table 4 documents each script, its command line, and its exact finite scope. In verify/verify zero float.py,
the AST zero-float triple (0, 0, 0) counts float literals, float/evalf calls, and floating-point
imports in the script’s abstract syntax tree. The 2,080 checked Veronese monomial ideals
I (satisfying mn+1 ⊆ I ⊆ mn for r ∈ {1, 2, 3, 4} and n ∈ {1, 2, 3}, with degree-n layer size
L = rn + 1) consist of all 2L − 1 nonempty subsets of the degree-n layer whenever L ≤ 12 (r = 1:
3 + 7 + 15 = 25; r = 2: 7 + 31 + 127 = 165; r = 3: 15 + 127 + 1023 = 1165; r = 4, n ∈ {1, 2}:
31 + 511 = 542), together with all subsets of sizes {1, 2, 11, 12, 13} at (r, n) = (4, 3) where L = 13:
         
13
13
13
13
13
+
+
+
+
= 183,
25 + 165 + 1165 + 542 + 183 = 2,080.
1
2
11
12
13
A.2. Exact Scope of the Lean 4.36.0 Formalization. The Lean 4.36.0 development
(StrongRees.lean and AuditAxioms.lean inside lean/) depends only on the Lean 4 Init
prelude (zero Mathlib or external libraries, zero sorry, admit, or native decide, and zero
Classical.choice). This development machine-checks nine core order-theoretic, ring-theoretic,
and arithmetic lemmas underlying our proofs (Table 5). In contrast, the surrounding commutativealgebra and algebraic-geometry infrastructure in the manuscript (completion, faithful flatness,
Hilbert-Samuel polynomials, associated primes, normality inheritance, curve normalization and
degree-1 morphisms, polynomial divisibility in k[X, Y ], and going-up or Eisenstein integrality in
Family III) is proved in Sections 2 through 6 and is outside the Lean 4 formalization scope.


RESOLUTION OF THE PWY CONJECTURE ON THE STRONG REES PROPERTY

17

Table 4. Supplementary verification artifacts, exact execution commands, and
exact finite verified scope.
Artifact

Exact Command

verify/verify zero float.py python
verify/verify zero float.py

verify/hp check.py

python verify/hp check.py

verify/check tex parity.py

python
verify/check tex parity.py

tests/test adversarial.py

pytest -W error -v tests/

lean/check audit.py

python lean/check audit.py

Exact Verified Scope
AST (0, 0, 0) zero-float; Tables 1, 2, and 3
(including CM/non-CM certificates for
Table 1); 2,080 Veronese monomial ideals
(r = 1, . . . , 4, n = 1, 2, 3); 52 rigidity triples
(r, N, char k)
60-digit mpmath Hilbert series (e = 1, . . . , 8,
Family I (m, r) ∈ {2, 3} × {1, 2, 3}) and
multiplicity asymptotics (HP ALL PASS)
Transcription parity: parses real cells of
Tables 1 (including CM labels), 2, and 3 in
paper/main.tex against
verify/results.json
6 unit and adversarial negative controls
(AST check, syzygy perturbation,
CM/non-CM monomial witnesses, Fp conic
isotropy, 3D regular/A2 , char-2 lifting)
Lean 4.36.0 Init-only
(-DwarningAsError=true), 9 theorems in
Table 5, axioms ⊆ {propext, Quot.sound}

References
[1] H. Dao and I. Smirnov, The multiplicity and the number of generators of an integrally closed ideal,
arXiv:1703.09427 (2017).
[2] D. Eisenbud and J. Harris, On varieties of minimal degree (a centennial account), in Algebraic Geometry,
Bowdoin 1985, Proc. Sympos. Pure Math., vol. 46, Part 1, Amer. Math. Soc., Providence, RI, 1987, pp. 3-13.
[3] H. Matsumura, Commutative Ring Theory, Cambridge Studies in Advanced Mathematics, vol. 8, Cambridge
University Press, Cambridge, 1986.
[4] T. J. Puthenpurakal, K.-i. Watanabe, and K.-i. Yoshida, The strong Rees property of powers of the maximal
ideal and Takahashi-Dao’s question, J. Algebra 571 (2021), 297-315 (arXiv:1708.06090, 2017).
[5] P. Valabrega and G. Valla, Form rings and regular sequences, Nagoya Math. J. 72 (1978), 93-101.
[6] J. Watanabe, m-full ideals, Nagoya Math. J. 106 (1987), 101-111.


18

LLUIS ERIKSSON

Table 5. Exact inventory of all nine Lean 4.36.0 theorems in StrongRees.lean
and audited in AuditAxioms.lean, with full hypotheses and audited axiom sets
(all ⊆ {propext, Quot.sound}, zero Classical.choice).
Theorem Name (StrongRees.*)

Exact Formalized Statement (Hypotheses and Audited Axioms
Conclusion)

On any poset (α, ≤, µ) with strictly nested
chain pow(n + 1) < pow(n) (n ≥ 1) where
every pow(n) has SRP:
1 ≤ a < b =⇒ µ(pow(a)) < µ(pow(b)).
sufficient criterion star
On (α, ≤, µ) with decidable equality, e ≥ 1,
µ(pow(n)) = en + 1 (n ≥ 1), I ≤ pow(ord I)
and µ(I) ≤ e ord(I) + 1 (for all I with
1 ≤ ord I), and every J > pow(n) (n ≥ 1)
having µ(J) = 1 or 1 ≤ ord(J) < n: for every
I with 1 ≤ ord I,
HasSRP(I) ⇐⇒ ∃n ≥ 1, I = pow(n).
pullback srp iff
For an antisymmetric poset (α, ≤) with
decidable equality, monotone idempotent
closure I ≤ ext(I), strict jump
I ̸= ext(I) ⇒ µA (I) < µA (ext(I)),
µA (I) ≤ µA (ext(I)), and scaling
µA (J) = m µS (J) (m ≥ 1) on fixed points
ext(J) = J: for all I,
HasSRPA (I) ⇐⇒ (ext(I) = I ∧ ∀J, ext(J) =
J ⇒ I < J ⇒ µS (J) < µS (I)).
veronese plucker syzygy S1
Over any commutative ring R (custom
CommRing class): aℓ (ai bj − bi aj ) − aj (ai bℓ −
bi aℓ ) + ai (aj bℓ − bj aℓ ) = 0.
veronese lifting identity
Over any commutative ring R, assuming
Xp′i = Y pi and Xp′j = Y pj :
X(pi u′j + p′j ui − p′i uj − pj u′i ) =
pj (Y ui − Xu′i ) − pi (Y uj − Xu′j ).
Over any commutative ring R, for all r ≥ 1
veronese telescoping sum
and
any u : N → R:
Pr−1
i r−1−i
(Y ui −Xui+1 ) = Y r u0 −X r ur
i=0 X Y
(via recursive telescopeSum).
mixed char hankel minor vanishes Over any commutative ring R, for r ≥ 1 and
i, j < r: (ur−i T i )(ur−j−1 T j+1 ) −
(ur−i−1 T i+1 )(ur−j T j ) = 0.
anisotropic ternary sum squares For all x, y, z ∈ Z:
x2 + y 2 + z 2 = 0 =⇒ x = 0 ∧ y = 0 ∧ z = 0.
For e ≥ 1 and a list L of pairs (mi , di ) ∈ N2
hilbert associativity collapse
with
P mi ≥ 1 and di ≥ e for all (mi , di ) ∈ L:
(mi ,di )∈L mi di = e =⇒ L = [(1, e)].
srp powers strict mono

[propext, Quot.sound]

[propext, Quot.sound]

[] (none)

[propext]

[propext]

[propext]

[propext, Quot.sound]

[propext, Quot.sound]
[propext, Quot.sound]
