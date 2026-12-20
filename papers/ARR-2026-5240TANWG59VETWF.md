# Resolution of Zusmanovich's PBW Conjecture for Mock-Lie Algebras, Minimality of the 44-Dimensional Glennie Algebra, and Degree-6 Universal Speciality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5240TANWG59VETWF/](https://airr.science/papers/ARR-2026-5240TANWG59VETWF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5240TANWG59VETWF/ARR-2026-5240TANWG59VETWF-v1.pdf](https://airr.science/papers/ARR-2026-5240TANWG59VETWF/ARR-2026-5240TANWG59VETWF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5240TANWG59VETWF` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, mock-Lie algebras, Jacobi-Jordan algebras, Poincare-Birkhoff-Witt theorem, Jordan enveloping algebras, Glennie identity, special and exceptional algebras, Lean 4, exact integer verification
- **AIRR-RATING-1.4 Screening:** 7.09/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265240tanwg59vetwf.v1](https://n2t.net/ark:/77985/a1arr20265240tanwg59vetwf.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of Zusmanovich's PBW Conjecture for Mock-Lie Algebras, Minimality of the 44-Dimensional Glennie Algebra, and Degree-6 Universal Speciality. AIRR.SCIENCE, ARR-2026-5240TANWG59VETWF (v1). https://airr.science/papers/ARR-2026-5240TANWG59VETWF/

```bibtex
@article{arr_2026_5240tanwg59vetwf,
  author  = {Lluis Eriksson},
  title   = {{Resolution of Zusmanovich's PBW Conjecture for Mock-Lie Algebras, Minimality of the 44-Dimensional Glennie Algebra, and Degree-6 Universal Speciality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5240TANWG59VETWF (v1)},
  url     = {https://airr.science/papers/ARR-2026-5240TANWG59VETWF/},
}
```

## Abstract

We investigate three open statements from Pasha Zusmanovich's paper Special and exceptional mock-Lie algebras (Linear Algebra Appl. 518 (2017), 79-96; arXiv:1608.05861v3) concerning commutative algebras satisfying the Jacobi identity (mock-Lie, or Jacobi-Jordan, algebras) and their universal Jordan enveloping algebras U(L) = T(L)/<u tensor v + v tensor u - 2(u o v), u tensor u - u o u> (for char K != 2). First, we give a complete, purely analytical proof of Zusmanovich's Poincare-Birkhoff-Witt (PBW) conjecture in all dimensions (finite and infinite) and for every totally ordered basis over every field K with char K != 2, 3: a mock-Lie algebra L satisfies the PBW theorem if and only if L is abelian. The obstruction is universal and occurs in degree 2: every non-abelian L contains linearly independent a and b = a^{o 2} satisfying iota(a)iota(b) = 0 in U(L), producing a nonzero 2x2 minor coefficient in every ordered basis expansion. We also give the complete characteristic-3 classification in all dimensions (under both standard and unhalved enveloping conventions): PBW holds if and only if L is abelian or isomorphic to the one-dimensional idempotent algebra Ke with e^{o 2} = e. Second, addressing the minimal-dimension question for exceptional mock-Lie algebras, we prove (with no nilpotency-index hypothesis, no grading hypothesis, no 3-generator hypothesis, and no algebraic closure assumption) that over every field K with char K != 2, 3, every mock-Lie algebra L on which Glennie's degree-8 identity G_8 does not vanish identically satisfies dim_K L >= 44; when dim_K L = 44, we necessarily have L^9 = 0, L = <x,y,z> for any witnessing triple x,y,z in L, and gr(L) iso M, the 44-dimensional Hentzel-Jacobs-Sverchkov algebra (with L iso M when L is Z-graded with x,y,z homogeneous of degree 1). The proof combines an Engel-type finite-dimensional nilpotence lemma, a descending-filtration reduction, and an SL_3(K)-transitivity argument with exact Z[1/2]/Q and Z[1/2][t] computations on A = F_3/F_3^9 (dim_K A = 52). Third, addressing the minimal-nilpotency-index question, we establish via exact integer dual certificates (with all Jacobi pivot primes and pairing determinant primes contained in {2, 3}) that no nonzero mock-Lie s-identity of total degree at most 6 exists over any field K with char K != 2, 3: the canonical map MLie_lambda -> U(MLie)_lambda is injective over every such field for all 29 partitions lambda of d with 1 <= d <= 6 (including all 11 partitions of 6, up to (1^6) with |T_{(1^6)}| = 720, dim MLie_{(1^6)} = 50, and characteristic-0 rank rank_Q J_{(1^6)} = 545). Consequently, every free nilpotent mock-Lie algebra of nilpotency index at most 7 is special over every field with char K != 2, 3. We separate analytical proofs, exact finite computations (verify_zero_float.py and pytest), and machine-checked Lean 4.36.0 pure-Init proofs (58 audited declarations in lean/MockLiePBW.lean, all within {propext, Classical.choice, Quot.sound}, covering the abstract PBW obstruction, core characteristic-3 lemmas, and structural bridge theorems; Lean does not re-verify the finite matrix tables).

## Full Text

AIRR.SCIENCE · ARR-2026-5240TANWG59VETWF v1 [Mathematics] 19 Dec 2026


                                                                         RESOLUTION OF ZUSMANOVICH’S PBW CONJECTURE FOR MOCK-LIE
                                                                                                 ALGEBRAS,
                                                                             MINIMALITY OF THE 44-DIMENSIONAL GLENNIE ALGEBRA,
                                                                                     AND DEGREE-6 UNIVERSAL SPECIALITY

                                                                                                                         LLUIS ERIKSSON


                                                                               Abstract. We investigate three open statements from Pasha Zusmanovich’s paper Special and
                                                                               exceptional mock-Lie algebras (Linear Algebra Appl. 518 (2017), 79–96; arXiv:1608.05861v3) con-
                                                                               cerning commutative algebras satisfying the Jacobi identity (mock-Lie, or Jacobi–Jordan, algebras)
                                                                               and their universal Jordan enveloping algebras U (L) = T (L)/⟨u ⊗ v + v ⊗ u − 2(u ◦ v), u ⊗ u − u ◦ u⟩
                                                                               (for char K ̸= 2).
                                                                                   First, we give a complete, purely analytical proof of Zusmanovich’s Poincaré–Birkhoff–Witt
                                                                               (PBW) conjecture in all dimensions (finite and infinite) and for every totally ordered basis over
                                                                               every field K with char K =    ̸ 2, 3: a mock-Lie algebra L satisfies the PBW theorem if and only if L is
                                                                               abelian. The obstruction is universal and occurs in degree 2: every non-abelian L contains linearly
                                                                               independent a and b = a◦2 satisfying ι(a)ι(b) = 0 in U (L), which produces a nonzero 2 × 2 minor
                                                                               coefficient in every ordered basis expansion. We also give the complete characteristic-3 classification
                                                                               in all dimensions (under both the standard and unhalved enveloping conventions): PBW holds if
                                                                               and only if L is abelian or isomorphic to the one-dimensional idempotent algebra Ke with e◦2 = e.
                                                                                   Second, addressing the minimal-dimension question for exceptional mock-Lie algebras, we prove
                                                                               (with no nilpotency-index hypothesis, no grading hypothesis, no 3-generator hypothesis, and no
                                                                               algebraic closure assumption) that over every field K with char K ̸= 2, 3, every mock-Lie algebra L
                                                                               on which Glennie’s degree-8 identity G8 does not vanish identically satisfies dimK L ≥ 44; when
                                                                               dimK L = 44, we necessarily have L9 = 0, L = ⟨x, y, z⟩ for any witnessing triple x, y, z ∈ L,
                                                                               and gr(L) ∼   = M, the 44-dimensional Hentzel–Jacobs–Sverchkov algebra (with L ∼       = M when L is
                                                                               Z-graded with x, y, z homogeneous of degree 1). The proof combines an Engel-type finite-dimensional
                                                                               nilpotence lemma, a descending-filtration reduction, and an SL3 (K)-transitivity argument with
                                                                               exact Z[ 12 ]/Q and Z[ 21 ][t] computations on A = F3 /F39 (dimK A = 52).
                                                                                   Third, addressing the minimal-nilpotency-index question, we establish via exact integer dual
                                                                               certificates (with all Jacobi pivot primes and pairing determinant primes contained in {2, 3}) that
                                                                               no nonzero mock-Lie s-identity of total degree at most 6 exists over any field K with char K =    ̸ 2, 3:
                                                                               the canonical map MLieλ → U (MLie)λ is injective over every such field for all 29 partitions λ ⊢ d
                                                                               with 1 ≤ d ≤ 6 (including all 11 partitions of 6, up to (16 ) with |T(16 ) | = 720, dim MLie(16 ) = 50,
                                                                               and characteristic-0 rank rankQ J(16 ) = 545). Consequently, every free nilpotent mock-Lie algebra of
                                                                               nilpotency index at most 7 is special over every field with char K ̸= 2, 3.
                                                                                   We separate analytical proofs, exact finite computations (verify zero float.py and pytest), and
                                                                               machine-checked Lean 4.36.0 pure-Init proofs (58 audited declarations in lean/MockLiePBW.lean,
                                                                               all within {propext, Classical.choice, Quot.sound}, covering the abstract PBW obstruction, core
                                                                               characteristic-3 lemmas, and structural bridge theorems; Lean does not re-verify the finite matrix
                                                                               tables).


                                                                                                                       1. Introduction
                                                                           A mock-Lie algebra (also known as a Jacobi–Jordan algebra) over a field K is a vector space L
                                                                        equipped with a K-bilinear multiplication ◦ : L × L → L satisfying commutativity and the Jacobi
                                                                        identity:
                                                                                    x ◦ y = y ◦ x,        (x ◦ y) ◦ z + (y ◦ z) ◦ x + (z ◦ x) ◦ y = 0            (∀x, y, z ∈ L).           (1)

                                                                          Date: December 2026.
                                                                                                                                  1


2                                             LLUIS ERIKSSON


Writing Lx (y) := x ◦ y for left multiplication, the Jacobi identity reads Lx◦y = −(Lx Ly + Ly Lx ). In
particular, when char K ̸= 2, we have Lx◦x = −2L2x , which commutes with Lx ; thus every mock-Lie
algebra over a field of characteristic different from 2 is a Jordan algebra. When char K = ̸ 2, 3, setting
x = y = z in (1) gives 3(x ◦ x) ◦ x = 0, hence (x ◦ x) ◦ x = 0; conversely, complete polarization of
(x ◦ x) ◦ x = 0 yields twice the Jacobi identity over any field of characteristic different from 2 and 3.
   For any commutative algebra L over a field K with char K ̸= 2, the universal Jordan enveloping
algebra U (L) is the quotient of the unital tensor algebra T (L) by the two-sided ideal generated by
                       u ⊗ v + v ⊗ u − 2(u ◦ v),        u⊗u−u◦u            (u, v ∈ L),                     (2)
together with the canonical linear map ι : L → U (L). (When char K ̸= 2, setting u = v in the
first family yields twice the second, so the two families are redundant.) By [3, 4], U (L) is universal
among unital associative K-algebras B equipped with a homomorphism of commutative algebras
φ : L → B (+) , where B (+) carries the symmetrized product x • y = 12 (xy + yx). A mock-Lie algebra
L is called special if it embeds into B (+) for some associative algebra B (equivalently, after unitizing
B if needed, if ι : L → U (L) is injective), and exceptional otherwise.
   In [4], Zusmanovich verified the failure of Ado’s theorem for mock-Lie algebras by reconstructing
the 44-dimensional Hentzel–Jacobs–Sverchkov algebra M [2], and formulated one conjecture and
two open questions:
       • Conjecture 2.1 of [4] (PBW): The mock-Lie algebras for which the Poincaré–Birkhoff–
         Witt theorem holds are exactly the abelian algebras. (Theorem 2.2 of [4], attributed to
         I. Shestakov, established the finite-dimensional case via dim U (L) ≤ 3 · 2n−2 < 2n , leaving
         the infinite-dimensional case and the characteristic-3 boundary open.)
       • Question 4.1 of [4] (Minimal dimension): What is the minimal possible dimension of
         an exceptional mock-Lie algebra? Known bounds in [4] are 7 ≤ dim L ≤ 44, with 44 achieved
         by M on which Glennie’s identity G8 [1] does not vanish.
       • Question 4.2 of [4] (Minimal nilpotency index): What is the minimal nilpotency index
         of an exceptional mock-Lie algebra? Citing Slin’ko’s theorem for Jordan algebras, [4] records
         the bounds 6 ≤ c ≤ 9, with 9 achieved by M (M9 = 0).

1.1. Main results. We adopt the standard non-associative power filtration defined inductively by
L1 := L and Lk := k−1       i    k−i for k ≥ 2 (so Lk = 0 means every parenthesized product of at
                     P
                       i=1 L ◦ L
least k elements of L vanishes, and the nilpotency index of a nilpotent algebra is the least c ≥ 1 with
Lc = 0). The center of a commutative algebra L means its annihilator Z(L) := {z ∈ L : z ◦ L = 0}
(not the associative center). All vector spaces and algebras are over an arbitrary field K unless
stated otherwise.
Theorem 1.1 (Complete resolution of the PBW conjecture). Let K be any field with char K ̸= 2, 3,
and let L be any mock-Lie algebra over K (finite- or infinite-dimensional). The following conditions
are equivalent:
    (a) L is abelian (x ◦ y = 0 for all x, y ∈ L).
    (b) For every totally ordered K-basis {xi }i∈I of L, the ordered exterior monomials {ι(xi1 ) · · · ι(xik ) :
        k ≥ 0, i1 < · · · < ik } form a K-basis of U (L).
    (c) For some totally ordered K-basis {xi }i∈I of L, the ordered exterior monomials are K-linearly
        independent in U (L).               V
    (d) The canonical graded surjection (L) ↠ gr U (L) (with respect to the canonical filtration
        induced by the degree of generators in T (L)) is an isomorphism.
Moreover, if L is non-abelian, then there exist K-linearly independent elements a ∈ L and b =
a ◦ a ∈ L such that ι(a)ι(b) = 0 in U (L); expanding a and b in any totally ordered basis yields a
                  linear dependence among ordered monomials of degree at most 2, and a ∧ b =
nontrivial finite V                                                                               ̸ 0 lies
                    2
in the kernel of      (L) ↠ gr2 U (L).


          PBW, MINIMALITY OF DIM 44, AND DEGREE-6 SPECIALITY FOR MOCK-LIE ALGEBRAS                       3


Theorem 1.2 (Complete characteristic-3 classification). Let K be any field with char K = 3, and
let L be any mock-Lie algebra over K (finite- or infinite-dimensional). Under either the standard
enveloping presentation (2) or the unhalved presentation u ⊗ v + v ⊗ u − (u ◦ v) and u ⊗ u − 2−1 (u ◦ u)
(where 2−1 = −1 in K), the PBW theorem holds for L (in any of the equivalent senses (b), (c), (d)
of Theorem 1.1) if and only if either L is abelian or L ∼= Ke with multiplication e ◦ e = e. In the
latter case, U (Ke) ∼
                    = K[e]/(e2 − e) (respectively, K[e]/(e2 + e)) has K-basis {1, ι(e)}.
  To state our minimality theorem for Glennie’s identity G8 [1], recall the Jordan triple product
{X, Y, Z} := X ◦ (Y ◦ Z) − Y ◦ (Z ◦ X) + Z ◦ (X ◦ Y ) and the polynomial
                                                        
         H(X, Y, Z) := 2 {Z, {X, Y, X}, Z}, Y, Z ◦ X − Z, {X, {Y, X ◦ Z, Y }, X}, Z ,         (3)
which satisfies H(X, Y, Z) − H(Z, Y, X) = 0 identically in every special Jordan algebra. In a
mock-Lie algebra, the Jacobi identity simplifies the triple product to {X, Y, Z} = −2 Y ◦ (Z ◦ X).
We set
                               G8 (a, b, c) := H(a, c, b) − H(b, c, a),                        (4)
which is multihomogeneous of multidegree (3, 3, 2) in (a, b, c) and skew-symmetric in its first two
arguments (G8 (b, a, c) = −G8 (a, b, c)).
Theorem 1.3 (Minimality of dim 44 for all G8 -violating mock-Lie algebras). Let K be any field
with char K ̸= 2, 3, and let F3 be the free 3-generated mock-Lie algebra over K on generators g1 = a,
g2 = b, g3 = c. Put A := F3 /F39 , graded by total degree 1 ≤ d ≤ 8.
    (a) (Structure of A.) Over every field K with char K ̸= 2, 3, we have dimK A = 52 with palin-
        dromic Hilbert vector (3, 6, 8, 9, 9, 8, 6, 3). The reduced basis constructed by exact elimination
        has structure constants in Z[ 12 ] (denominators in {1, 2, 4}), and all Jacobi elimination pivots
        (numerators and denominators) over Q have prime factors contained in {2, 3}.
    (b) (GL3 (K)-module structure of A8 .) The top component A8 is 3-dimensional, supported
        strictly in multidegrees (2, 3, 3), (3, 2, 3), (3, 3, 2) (each of dimension 1), and spanned by the
        ordered triple
                    w1 = G8 (b, c, a),     w2 = −G8 (a, c, b),      w3 = G8 (a, b, c),
        which equal −96, +96, and −96 times the respective canonical basis elements (all nonzero
        since 96 = 25 · 3). As a GL3 (K)-module on V = Ka ⊕ Kb ⊕ Kc, we have A8 ∼       = (det V )3 ⊗ V ∗ ;
        consequently A∗8 ∼= (det V )−3 ⊗ V , and SL3 (K) acts transitively on A∗8 \ {0} over every field
        K with char K ̸= 2, 3.
    (c) (Maximal graded ideals avoiding a top functional.) For every nonzero functional ϕ ∈ A∗8 ,
        the unique largest Z-graded ideal Imax (ϕ) ⊂ A with Imax (ϕ)8 ⊆ ker(ϕ) has exact dimension
        8, and A/Imax (ϕ) ∼  = M as K-algebras, where M is the 44-dimensional Hentzel–Jacobs–
        Sverchkov algebra (with Hilbert vector (3, 6, 8, 9, 8, 6, 3, 1) and 1-dimensional annihilator
        center Z(M) = Ke(3,3,2) ). For the coordinate functional ϕ3 dual to e(3,3,2) , the ideal Imax (ϕ3 )
        is precisely the 8-dimensional span of all basis elements of c-degree 3.
    (d) (Minimality with no nilpotency-index hypothesis.) Let L be any mock-Lie algebra over K
        (char K ̸= 2, 3) on which G8 does not vanish identically (with no nilpotency-index hypothesis,
        no grading hypothesis, no 3-generator hypothesis, and no algebraic closure assumption).
        Then dimK L ≥ 44. Moreover, if dimK L = 44, then L9 = 0, and for any triple x, y, z ∈ L
        with G8 (x, y, z) ̸= 0, we have L = ⟨x, y, z⟩ and the associated graded algebra gr(L) with
        respect to the descending power filtration {Ld }9d=1 is isomorphic to M over K (in particular,
        if L is Z-graded with x, y, z homogeneous of degree 1, then L ∼  = M).
Theorem 1.4 (Degree-6 universal speciality). Let K be any field with char K ̸= 2, 3, let n ≥ 1,
and let MLie = MLie(x1 , . . . , xn ) be the free mock-Lie algebra on n generators over K. For every


4                                            LLUIS ERIKSSON


partition λ ⊢ d with 1 ≤ d ≤ 6 and ℓ(λ) ≤ n (covering all 29 partitions of 1, . . . , 6, including all 11
partitions of 6), the canonical multidegree-λ map
                                          MLieλ −→ U (MLie)λ
is injective over K. Consequently, there is no nonzero mock-Lie s-identity of total degree at
most 6 over any field K with char K =     ̸ 2, 3, and every free nilpotent mock-Lie algebra Nn,c =
MLie(x1 , . . . , xn )/MLiec with c ≤ 7 embeds faithfully into U (Nn,c ) (i.e., is special) over every field
K with char K ̸= 2, 3.
1.2. Attribution of verification layers. To keep every claim precisely scoped:
    (1) Analytical proofs: Theorem 1.1 (Section 2), Theorem 1.2 (Section 3), the analyti-
        cal transvection proof, annihilator-center deduction, finite-dimensional nilpotence lemma,
        descending-filtration reduction, and equality-case claim in Theorem 1.3 (Section 4), the
        canonical enveloping presentation (Lemma 5.1), dual-certificate soundness (Lemma 5.2),
        and free-nilpotent corollary in Theorem 1.4 (Section 5).
    (2) Exact finite computations (verify zero float.py and pytest -W error): the Z[ 12 ]/Q
        construction of A = F3 /F39 and its Jacobi pivot primes {2, 3}; the free-associative check
        H(X, Y, Z) − H(Z, Y, X) = 0; the basis evaluations w1 = −96e(2,3,3) , w2 = 96e(3,2,3) ,
        w3 = −96e(3,3,2) ; the signed permutation covariance of (w1 , w2 , w3 ) and the Z[ 12 ][t] identities
        for all 6 elementary transvections Eij (t); the backward-propagation computation for Imax (ϕ3 )
        (pivot primes {2}) and Z(M) = Qe(3,3,2) ; the 29 exact integer dual-certificate verifications
        for 1 ≤ d ≤ 6 (checking Rλ Ψλ = 0 over Z, det(MλT Ψλ ) ̸= 0 over Z, and all Jacobi and
        determinant primes ⊆ {2, 3}); the rank-560 check for U (M)(3,3,2) = 0 over Q and primes
        {5, 7, 11, 13, 17, 19, 23, 109 + 7, 109 + 9}; and the finite F3 associativity tables for K[e]/(e2 ∓ e).
        (A separate script hp check.py performs numerical sanity checks of dimension ratios using
        50-digit mpmath, and is not part of any exact proof.)
    (3) Lean 4.36.0 pure-Init formalization (lean/MockLiePBW.lean): 58 audited declarations
        (listed with principal signatures in Appendix A), compiled with -DwarningAsError=true and
        re-checked via leanchecker --fresh, using only standard axioms contained in {propext, Classical.choic
        Lean formalizes the abstract-field PBW obstruction theorems, the core characteristic-3 lem-
        mas, and the structural bridge theorems; it does not re-verify the finite matrix tables,
        the polarization-to-linearity step of Lemma 3.1, the nilpotence lemma of Section 4, or the
        induction of Lemma 5.1.

                      2. Complete Resolution of the PBW Conjecture
  Let L be any mock-Lie algebra over a field K with char K ̸= 2, 3, and let ι : L → U (L) be the
canonical map into its universal Jordan enveloping algebra defined by (2).
Lemma 2.1 (Universal degree-2 obstruction). Let K be any field with char K ̸= 2, let L be any
mock-Lie algebra over K, and let (B, φ) be any unital associative K-algebra with a K-linear map
φ : L → B satisfying φ(x)φ(y) + φ(y)φ(x) = 2φ(x ◦ y) and φ(x)2 = φ(x ◦ x) for all x, y ∈ L. Then
for every a ∈ L,
                                   φ(a) φ(a ◦ a) = φ(a ◦ (a ◦ a)).                            (5)
If moreover char K ̸= 3, then a ◦ (a ◦ a) = 0 in L and hence φ(a) φ(a ◦ a) = 0 in B.
Proof. By associativity of B and φ(a)2 = φ(a ◦ a),
                       φ(a) φ(a ◦ a) = φ(a) φ(a)2 = φ(a)2 φ(a) = φ(a ◦ a) φ(a).
Applying the anticommutator relation to x = a and y = a ◦ a gives
                   2 φ(a) φ(a ◦ a) = φ(a) φ(a ◦ a) + φ(a ◦ a) φ(a) = 2 φ(a ◦ (a ◦ a)).


           PBW, MINIMALITY OF DIM 44, AND DEGREE-6 SPECIALITY FOR MOCK-LIE ALGEBRAS                                       5


Since char K ̸= 2, cancelling 2 yields (5). When char K ̸= 3, setting x = y = z = a in (1) gives
3 ((a ◦ a) ◦ a) = 0, hence a ◦ (a ◦ a) = 0 by commutativity, so (5) reduces to φ(a) φ(a ◦ a) = 0. □
Proof of Theorem
            V       1.1. If L is abelian, the defining relations (2) are u ⊗ v + v ⊗ u = 0 and u ⊗ u = 0,
so U (L) = (L) canonically as a graded algebra, and (b), V      (c), and (d) hold. Clearly (b)⇒(c). For
(d)⇒(b), the ordered exterior monomials form a basis of (L) ∼         = gr U (L); induction on filtration
degree shows they span U (L), and taking the highest nonzero degree term of any finite linear relation
shows they are linearly independent.
   It remains to show that if L is non-abelian, then both (c) and (d) fail. Choose x, y ∈ L with
x ◦ y ̸= 0. By bilinearity and commutativity,
                                 (x + y) ◦ (x + y) = x ◦ x + 2(x ◦ y) + y ◦ y.
Since char K =   ̸ 2, at least one element a ∈ {x, y, x + y} satisfies b := a ◦ a ̸= 0. By the Jacobi
identity with (a, a, a) and char K ̸= 3, we have a ◦ b = 0.
    If ca + db = 0 for c, d ∈ K, multiplying on the left by a yields c(a ◦ a) + d(a ◦ b) = cb = 0. Since
b ̸= 0, this forces c = 0, and then db = 0 forces d = 0. Thus a and b are K-linearly independent.
    By Lemma 2.1 applied to (U (L), ι), we have ι(a)ι(b) = 0 in U (L). In the canonical filtration
F0 U (L) ⊆ F1 U (L) ⊆ F2 U (L) ⊆ · · · (where F0 U (L) = K · 1 and F1 U (L) = K · 1 + ι(L)), the image
of a ∧ b ∈ 2 (L) in gr2 U (L) = F2 U (L)/F1 U (L) is the coset of ι(a)ι(b) = 0, whereas a ∧ b ̸= 0
              V

because a and b are linearly independent. Hence 2 (L) ↠ gr2 U (L)P
                                                          V
                                                                               is not injective, so (d) Pmfails.
    Finally, let {xi }i∈I be any totally ordered K-basis of L. Write a = m       s=1 α  s x i s and b =  s=1 βs xis
with m ≥ 2, i1 < · · · < im , and αs , βs ∈ K. Expanding 0 = ι(a)ι(b) and straightening via
ι(xit )ι(xis ) = −ι(xis )ι(xit ) + 2ι(xis ◦ xit ) for s < t and ι(xis )2 = ι(xis ◦ xis ) yields
              X                                            X                                m
                                                                                            X
      0=             (αs βt − αt βs ) ι(xis )ι(xit ) +             2αt βs ι(xis ◦ xit ) +         αs βs ι(xis ◦ xis ).   (6)
           1≤s<t≤m                                       1≤s<t≤m                            s=1

The last two sums lie in ι(L) = spanK {ι(xi ) : i ∈ I}, so expanding them in the basis {xi }i∈I
expresses (6) as a finite linear relation among ordered monomials of degree at most 2. Because a and
b are linearly independent, pick s0 with αs0 ̸= 0; if αs0 βt −αt βs0 = 0 for all t, then (−βs0 )a+αs0 b = 0,
a contradiction. Thus some pair s < t satisfies αs βt − αt βs ̸= 0, and (c) fails for every totally
ordered basis of L.                                                                                      □
Remark 2.2 (Infinite dimension and Shestakov’s theorem). In Theorem 2.2 of [4], Shestakov
proved the finite-dimensional case by choosing a basis starting with x1 = x◦22 , x2 and bounding
dim U (L) ≤ 3 · 2n−2 < 2n , which already rules out any ordered basis of cardinality 2n when
dim L = n < ∞. The additional content of Theorem 1.1 is the extension to arbitrary infinite-
dimensional mock-Lie algebras and the explicit universal degree-2 relation ι(a)ι(a◦2 ) = 0 valid in
every ordered basis.

                           3. Complete Characteristic-3 Classification
   In characteristic 3, the identity 3((a◦a)◦a) = 0 vanishes trivially, so every commutative associative
algebra satisfies the Jacobi identity. In particular, the one-dimensional idempotent algebra Ke with
e ◦ e = e is a non-abelian mock-Lie algebra over every field K with char K = 3. We show that it is
the unique exception to PBW in characteristic 3, in all dimensions (including over F3 ).
Lemma 3.1 (Quadratic commutative algebras over arbitrary fields with char K ̸= 2). Let K be
any field with char K ̸= 2 (possibly finite), and let L be any commutative K-algebra such that x and
x ◦ x are K-linearly dependent for every x ∈ L. Then there exists a K-linear functional α : L → K
such that
                               x ◦ y = α(y) x + α(x) y       (∀x, y ∈ L).                         (7)


6                                          LLUIS ERIKSSON


Proof. Set λ(0) := 0, and for each x ∈ L \ {0} let λ(x) ∈ K be the unique scalar with x ◦ x = λ(x) x.
For any c ∈ K × and x ̸= 0, (cx) ◦ (cx) = c2 λ(x) x = cλ(x) (cx), so λ(cx) = cλ(x); this also holds
when c = 0 or x = 0.
  Now let x, y ∈ L be K-linearly independent. Expanding (x + y) ◦ (x + y) = λ(x + y)(x + y) gives
                        2(x ◦ y) = (λ(x + y) − λ(x)) x + (λ(x + y) − λ(y)) y.                      (8)
Since char K ̸= 2, x and 2y are also linearly independent. Replacing y by 2y in (8) and using
λ(2y) = 2λ(y) gives
                     4(x ◦ y) = (λ(x + 2y) − λ(x)) x + 2(λ(x + 2y) − 2λ(y)) y.
Comparing with twice (8) along the linearly independent pair x, y yields
      λ(x + 2y) − λ(x) = 2(λ(x + y) − λ(x)),        2(λ(x + 2y) − 2λ(y)) = 2(λ(x + y) − λ(y)).
Dividing the second equation by 2 gives λ(x + 2y) = λ(x + y) + λ(y), while the first gives λ(x + 2y) =
2λ(x + y) − λ(x). Subtracting yields λ(x + y) = λ(x) + λ(y). If x, y are linearly dependent, additivity
follows immediately from homogeneity. Thus λ : L → K is K-linear. Setting α := 2−1 λ, equation (8)
becomes (7) for linearly independent x, y, and for y = cx both sides equal cλ(x) x.                  □
Proof of Theorem 1.2. Let char K = 3, so 2 = −1 and 4 = 1 in K. We first treat the standard
enveloping convention (2): ι(x)ι(y) + ι(y)ι(x) = 2ι(x ◦ y) and ι(x)2 = ι(x ◦ x).
   If L is abelian, PBW holds as in Theorem 1.1. If L = Ke with e ◦ e = e, then J(e, e, e) = 3e = 0,
so L is a non-abelian mock-Lie algebra. Its universal enveloping algebra is U (Ke) = K[e]/(e2 − e):
for any x = ce, y = de ∈ Ke, we have xy + yx = 2cd e2 = 2cd e = 2(x ◦ y) and x2 = c2 e = x ◦ x. The
ordered monomials {1, ι(e)} form a K-basis of K[e]/(e2 − e), so PBW holds in all senses (b), (c),
(d).
   Conversely, suppose L is non-abelian and not isomorphic to (Ke, e ◦ e = e). Case 1: There exists
a ∈ L such that a and b := a ◦ a are K-linearly independent. By Lemma 2.1 (which requires only
char K ̸= 2), we have
                                   ι(a)ι(b) − ι(a ◦ b) = 0 in U (L).
Since ι(a ◦ b) ∈ ι(L) ⊆ F1 U (L), the image of a ∧ b ̸= 0 in gr2 U (L) vanishes, and expanding a, b in
any totally ordered basis gives the degree-2 relation (6) with the extra term −ι(a ◦ b) ∈ ι(L) and a
nonzero 2 × 2 minor αs βt − αt βs ̸= 0. Hence (c) and (d) fail.
   Case 2: For every x ∈ L, the elements x and x ◦ x are K-linearly dependent. By Lemma 3.1,
there exists a K-linear functional α : L → K satisfying (7). Since L is non-abelian, α ̸= 0; pick
a ∈ L with α(a) = 1, so that a ◦ a = 2a and a ◦ v = v for all v ∈ ker α. For any v ∈ ker α, the Jacobi
identity on (a, a, v) yields
            0 = (a ◦ a) ◦ v + (a ◦ v) ◦ a + (v ◦ a) ◦ a = (2a) ◦ v + v ◦ a + v ◦ a = 4v = v,
because 4 = 1 in characteristic 3. Thus ker α = 0, so L = Ka. Setting e := 2a = −a, we have
e ◦ e = 4(a ◦ a) = 8a = 2a = e, so L ∼
                                     = Ke, contradicting our hypothesis.
   Finally, under the unhalved convention ι(x)ι(y) + ι(y)ι(x) = ι(x ◦ y) and ι(x)2 = 2−1 ι(x ◦ x) =
−ι(x ◦ x), the two enveloping algebras are filtered-isomorphic via rescaling the generators by 2 (a
unit in characteristic 3): for L = Ke we get Uunh (Ke) = K[e]/(e2 + e) with basis {1, ι(e)}, and
in Case 1 we get ι(a)ι(b) + ι(a ◦ b) = 0 with the same degree-2 obstruction. Case 2 uses only the
mock-Lie axioms and is unchanged.                                                                 □
Remark 3.2 (Characteristic 2). Characteristic 2 lies outside the standing assumption char K ̸= 2, 3
of [4], and the different ways of specializing the enveloping relations behave very differently:
       • Retaining both relations in (2), the first reduces to u⊗v+v⊗u = 0 (enforcing commutativity),
                                                                                             P
         while the second remains u ⊗ u = u ◦ u. For any basis {xi }i∈I with xi ◦ xi = j cij xj ,
         this yields the commutative quotient K[Xi : i ∈ I]/⟨Xi2 − j cij Xj ⟩. Because the leading
                                                                      P


          PBW, MINIMALITY OF DIM 44, AND DEGREE-6 SPECIALITY FOR MOCK-LIE ALGEBRAS                             7

        Table 1. Total-degree Hilbert vectors of A = F3 /F39 (dim 52), M = A/Imax (ϕ3 )
        (dim 44), and the 8-dimensional kernel Imax (ϕ3 ) over every field K with char K ̸= 2, 3
        (computed in verify zero float.py; Jacobi pivot primes contained in {2, 3} for A
        and backward-propagation pivot primes contained in {2} for Imax (ϕ3 )).

      Space                    d = 1 d = 2 d = 3 d = 4 d = 5 d = 6 d = 7 d = 8 Total
      A = F3 /F39                3      6        8        9       9          8       6       3       52
      M = A/Imax (ϕ3 )           3      6        8        9       8          6       3       1       44
      Imax (ϕ3 ) (degc = 3)      0      0        0        0       1          2       3       2        8


        monomials Xi2 in a degree-compatible order are pairwise coprime, reduction terminates with
        the squarefree monomials as a K-basis (so the squarefree PBW statement holds for every
        algebra).
      • By contrast, imposing the unhalved relation u ⊗ v + v ⊗ u = u ◦ v together with u ⊗ u = 0
        forces (by polarization) ι(u)ι(v) + ι(v)ι(u) = 0, and hence ι(u ◦ v) = 0 for all u, v ∈ L; thus
        only abelian algebras embed into such an enveloping algebra.

                         4. Minimality of dim 44 for Glennie’s Identity
   Throughout this section, let K be any field with char K ̸= 2, 3. Let F3 be the free 3-generated
mock-Lie algebra over K on generators g1 = a, g2 = b, g3 = c, and set A := F3 /F39 . Because
the mock-Lie axioms are multihomogeneous, A carries both a (Z3≥0 \ {(0, 0, 0)})-grading and a
total-degree Z-grading A = 8d=1 Ad .
                           L

4.1. Exact structure of A = F3 /F39 and GL3 (K)-action on A8 . We construct A inductively by
total degree d = 1, . . . , 8 (and by multidegree within each total degree): in degree 1 we take the free
generators a, b, c; in degree d ≥ 2 we start with the unordered pairs of previously constructed basis
elements whose multidegrees sum to the target multidegree (imposing commutativity), evaluate all
homogeneous Jacobi triples of total degree d using the reduced lower-degree multiplication tables,
and reduce via exact rational RREF. In verify zero float.py:
      • dimQ A = 52, with palindromic total-degree Hilbert vector (3, 6, 8, 9, 9, 8, 6, 3);
      • every structure constant in the resulting basis lies in Z[ 12 ], with denominators in {1, 2, 4};
      • both the numerator and denominator of every Jacobi elimination pivot encountered over Q
        have prime factors contained in {2, 3}.
Because every elimination step uses only units of Z[ 16 ] as pivots, the entire reduced multiplication table
and RREF basis specialize without rank change modulo every prime p ≥ 5, proving dimK A = 52
with Hilbert vector (3, 6, 8, 9, 9, 8, 6, 3) over every field K with char K ̸= 2, 3. This establishes
Theorem 1.3(a).
   In degree 8, the only nonzero multidegrees of A are (2, 3, 3), (3, 2, 3), and (3, 3, 2), each of
dimension 1 (Table 1). First, verify zero float.py verifies directly in the free associative algebra
(under X • Y = 12 (XY + Y X)) that H(X, Y, Z) − H(Z, Y, X) = 0 identically; indeed, substituting
{X, Y, Z} = 12 (XY Z + ZY X) into (3) yields H(X, Y, Z) = 12 (ZXY XZY ZX + XZY ZXY XZ),
which is manifestly symmetric under swapping X and Z. Evaluating G8 from (4) in A via
{X, Y, Z} = −2 Y ◦ (Z ◦ X) yields
w1 := G8 (b, c, a) = −96 e(2,3,3) ,    w2 := −G8 (a, c, b) = 96 e(3,2,3) ,       w3 := G8 (a, b, c) = −96 e(3,3,2) ,
where e(2,3,3) , e(3,2,3) , e(3,3,2) denote the canonical basis elements produced by the degree-by-degree
elimination of verify zero float.py. Since 96 = 25 · 3 is invertible in every field K with char K ̸=
2, 3, (w1 , w2 , w3 ) is a K-basis of A8 .


8                                                  LLUIS ERIKSSON


  We now determine the GL3 (K)-representation on A8 over every field K with char K ̸= 2, 3 (with
no infinite-field or Zariski-density hypothesis). Notice that wi = (−1)i−1 G8 (g1 , . . . , gbi , . . . , g3 , gi ),
where the two retained arguments appear in their original order:
    (1) Signed permutation covariance under S3 : Because G8 (x, y, z) = H(x, z, y) − H(y, z, x) is
        skew-symmetric in its first two arguments, every transposition π ∈ S3 acts on the ordered
        triple (w1 , w2 , w3 ) via cof(π) = −π: it exchanges the two corresponding entries with a minus
        sign and negates the fixed entry (e.g., swapping a and b sends w1 7→ −w2 , w2 7→ −w1 , and
        w3 = G8 (a, b, c) 7→ G8 (b, a, c) = −w3 ; for (a, c) and (b, c), reordering the retained arguments
        uses skew-symmetry of G8 in its first two slots). Since det(π) = −1 and (π −1 )T = π, every
        π ∈ S3 ⊂ GL3 (K) acts as cof(π) = (det π)3 (π −1 )T . (All 6 permutation identities are also
        cross-checked in verify zero float.py.)
    (2) Diagonal torus: By multihomogeneity (2, 3, 3), (3, 2, 3), (3, 3, 2), any diagonal matrix D =
        diag(λ1 , λ2 , λ3 ) acts on (w1 , w2 , w3 ) as diag(λ21 λ32 λ33 , λ31 λ22 λ33 , λ31 λ32 λ23 ) = (det D)3 (D−1 )T .
    (3) Elementary transvections (analytical proof ): Let T12 (t) = I + tE12 send b 7→ b + ta while
        fixing a and c. Because A8 is supported strictly in multidegrees (2, 3, 3), (3, 2, 3), (3, 3, 2),
        expanding T12 (t)wi by multidegree shows that w2 and w3 are fixed and
                                               T12 (t)w1 = w1 + γtw2
         for some scalar γ ∈ K (all higher powers of t lie in multidegrees absent from A8 ). Conjugating
         by the transposition swapping a and b (using signed permutation covariance) gives T21 (t)w2 =
         w2 + γtw1 while fixing w1 and w3 . Setting N := T12 (1)T21 (−1)T12 (1), direct action on the
         generators gives N (a) = −b, N (b) = a, N (c) = c, so by definition N w2 = −G8 (−b, c, a) =
         G8 (b, c, a) = w1 (since G8 has degree 3 in its first argument and (−1)3 = −1). On the other
         hand, computing with γ gives
                  N w2 = T12 (1)T21 (−1)w2 = T12 (1)(w2 − γw1 ) = −γw1 + (1 − γ 2 )w2 .
        Comparing coefficients yields γ = −1. Thus T12 (t) acts on (w1 , w2 , w3 ) as I − tE21 =
        (det T12 (t))3 (T12 (t)−1 )T . Conjugating by S3 establishes the exact same formula for all 6
        elementary transvections Tij (t) = I + tEij (i ̸= j, t ∈ K). (All 6 identities are independently
        verified over Z[ 12 ][t] in verify zero float.py.)
Because SL3 (K) is generated over every field K by the elementary transvections I + tEij (i ̸= j,
t ∈ K) and GL3 (K) = SL3 (K) · {diag(1, 1, λ) : λ ∈ K × }, the exact action of GL3 (K) on A8 is
g 7→ (det g)3 (g −1 )T , i.e., A8 ∼
                                  = (det V )3 ⊗ V ∗ over every field K with char K ̸= 2, 3. Dualizing gives
A∗8 ∼
    = (det V )−3 ⊗ V ; restricting to SL3 (K) gives the standard 3-dimensional representation V , which
is transitive on V \{0} over every field K (formalized explicitly in Lean as sl3 transitive nonzero).
This proves Theorem 1.3(b).

4.2. Maximal ideal Imax (ϕ), annihilator center, and dimension bound dim L ≥ 44. Let
pr8 : A → A8 denote the homogeneous projection onto degree 8. For any nonzero functional ϕ ∈ A∗8 ,
set ϕb := ϕ ◦ pr8 ∈ A∗ , write Ry (x) := x ◦ y for multiplication by y ∈ A, and define
                                                \                         
                                Imax (ϕ) :=           ker ϕb Ryr · · · Ry1 .                 (9)
                                                       r≥0
                                                  y1 ,...,yr ∈A

As an intersection of linear subspaces, Imax (ϕ) is a linear subspace of A. Appending any multiplication
operator Ry shows that Imax (ϕ) is an ideal of A (since A is commutative). Because the operators
Ryj may be restricted to homogeneous elements and pr8 selects a single total-degree component,
Imax (ϕ) is Z-graded, with degree-8 component Imax (ϕ)8 = ker(ϕ) and recursive characterization
                                           
      Imax (ϕ)8 = ker(ϕ),      Imax (ϕ)d = x ∈ Ad : x ◦ Aj ⊆ Imax (ϕ)d+j for all 1 ≤ j ≤ 8 − d .


          PBW, MINIMALITY OF DIM 44, AND DEGREE-6 SPECIALITY FOR MOCK-LIE ALGEBRAS                         9


Moreover, every Z-graded ideal I ⊂ A with I8 ⊆ ker(ϕ) is contained in Imax (ϕ) (formalized for
iterated multiplication in Lean as imax mul closed, imax top in ker, and ideal subset imax).
   Consider the coordinate functional ϕ3 ∈ A∗8 defined by ϕ3 (e(3,3,2) ) = 1 and ϕ3 (e(2,3,3) ) =
ϕ3 (e(3,2,3) ) = 0. In the exact computation of verify zero float.py:
      • The 8 nonzero basis elements of A whose multidegrees are not bounded above by (3, 3, 2)
        are precisely the 8 one-dimensional multidegrees
               (1, 1, 3), (1, 2, 3), (2, 1, 3), (1, 3, 3), (2, 2, 3), (3, 1, 3), (2, 3, 3), (3, 2, 3),
          all of which have c-degree 3. By additivity of c-degree, no iterated product of such an element
          with elements of A can land in A(3,3,2) ; hence all 8 lie in Imax (ϕ3 ), giving dimK Imax (ϕ3 ) ≥ 8
          and dimK (A/Imax (ϕ3 )) ≤ 44 over every field K.
        • Conversely, backward propagation of ϕ3 from degree (3, 3, 2) via the recursive characterization
          produces 44 linearly independent functionals in Imax (ϕ3 )⊥ whose elimination pivots (numera-
          tors and denominators) have prime factors contained in {2}. Hence dimK (A/Imax (ϕ3 )) ≥ 44
          over every field K with char K ̸= 2, 3.
Combining both bounds yields dimK Imax (ϕ3 ) = 8 and dimK (A/Imax (ϕ3 )) = 44 over every field K
with char K ̸= 2, 3, with Imax (ϕ3 ) equal to the 8-dimensional span of all c-degree-3 basis elements.
Therefore A/Imax (ϕ3 ) is precisely the quotient of F3 by all words of multidegree not bounded by
(3, 3, 2), i.e., the 44-dimensional Hentzel–Jacobs–Sverchkov algebra M [2, 4], with Hilbert vector
(3, 6, 8, 9, 8, 6, 3, 1).
    Note on M over arbitrary K: Throughout, we define M over every field K with char K =           ̸ 2, 3 as
the base change of the Z[ 12 ]-form A/Imax (ϕ3 ) (the quotient of F3 by all words of multidegree not
bounded by (3, 3, 2)), which over Q coincides with the 44-dimensional Hentzel–Jacobs–Sverchkov
algebra [2, 4].
    Its annihilator center Z(M) = {z ∈ M : z ◦ M = 0} is a Z-graded subspace (since M is Z-graded),
and equals Ke(3,3,2) over every field K with char K ̸= 2, 3: the degree-8 component M8 = Ke(3,3,2)
annihilates M because M9 = 0, while any nonzero homogeneous element z̄ ∈ Md (d ≤ 7) with
z̄ ◦ M = 0 would have a homogeneous lift z ∈ Ad satisfying z ◦ Aj ⊆ Imax (ϕ3 )d+j for all j, forcing
z ∈ Imax (ϕ3 )d and hence z̄ = 0, a contradiction. (This was also independently checked over Q in
verify zero float.py.)
    For any nonzero ϕ ∈ A∗8 , SL3 (K)-transitivity on A∗8 \ {0} gives g ∈ SL3 (K) such that the pullback
g ∗ ϕ (defined by (g ∗ ϕ)(w) = ϕ(g · w)) is a nonzero scalar multiple of ϕ3 . The induced algebra
automorphism g of A satisfies g(Imax (ϕ3 )) = Imax (ϕ), so dimK Imax (ϕ) = 8 and A/Imax (ϕ) ∼        = M as
K-algebras. This proves Theorem 1.3(c).

4.3. Removal of the nilpotency-index hypothesis. To prove Theorem 1.3(d) without assuming
L9 = 0, we use two short, self-contained lemmas.
Lemma 4.1 (Left-normed powers). For any mock-Lie algebra L over any field K and every k ≥ 2,
Lk = L ◦ Lk−1 .
Proof. We show Li ◦ Lj ⊆ L ◦ Li+j−1 for all i, j ≥ 1 by induction on i. The base case i = 1 is
immediate. For i ≥ 2, any element of Li is a sum of products u ◦ v with u ∈ Lp , v ∈ Lq , p + q = i,
and 1 ≤ p, q < i. For any w ∈ Lj , the Jacobi identity gives
                   (u ◦ v) ◦ w = −(v ◦ w) ◦ u − (w ◦ u) ◦ v ∈ Lp ◦ Lq+j + Lq ◦ Lp+j .
Since p, q < i, both summands lie in L ◦ Li+j−1 by the induction hypothesis.                              □
Lemma 4.2 (Nilpotence of finite-dimensional mock-Lie algebras). Let K be any field with char K ̸=
2, 3, and let D be any finite-dimensional mock-Lie algebra over K. Then D is nilpotent (Dc = 0 for
some c ≥ 1).


10                                            LLUIS ERIKSSON


Proof. Call a linear map ρ : D → End(W ) on a finite-dimensional K-vector space W a mock-Lie
representation if ρ(x ◦ y) = −ρ(x)ρ(y) − ρ(y)ρ(x) for all x, y ∈ D. Then ρ(x ◦ x) = −2ρ(x)2 , and
since x ◦ (x ◦ x) = 0 (for char K ̸= 2, 3), we have 0 = ρ(x ◦ (x ◦ x)) = 4ρ(x)3 , hence ρ(x)3 = 0 (so
every ρ(x) is nilpotent).
   We prove by induction on dimK D that for every nonzero finite-dimensional representation W ,
the common annihilator W D := {w ∈ W : ρ(d)w = 0 ∀d ∈ D} is nonzero. The case dimK D = 0
is trivial. For dimK D ≥ 1, choose a maximal proper subalgebra H ⊊ D. By the Jacobi identity,
the induced action L̄h (y + H) := h ◦ y + H makes D/H =   ̸ 0 a mock-Lie representation of H. Since
dimK H < dimK D, induction yields x ∈ D \ H with H ◦ x ⊆ H; by maximality, D = ⟨H, x⟩.
Applying induction to ρ|H on W shows W0 := W H ̸= 0. For any h ∈ H and w ∈ W0 ,
                             ρ(h)ρ(x)w = −ρ(x)ρ(h)w − ρ(h ◦ x)w = 0,
since h ◦ x ∈ H. Thus W0 is ρ(x)-invariant. Because ρ(x) is nilpotent on W0 ̸= 0, there exists
0 ̸= w0 ∈ W0 with ρ(x)w0 = 0. Since {d ∈ D : ρ(d)w0 = 0} is a subalgebra of D containing H and
x, it equals D, so w0 ∈ W D \ {0}.
   Taking the regular representation ρ(x) = Lx on W = D (valid by the Jacobi identity) and
inducting on quotient representations yields a flag of ideals 0 = U0 ⊊ U1 ⊊ · · · ⊊ Um = D with
D ◦ Ur ⊆ Ur−1 for all r. By Lemma 4.1, Dm+1 = 0.                                             □
Proof of Theorem 1.3(d). Let L be any mock-Lie algebra over K (char K ̸= 2, 3) on which G8 does
not vanish identically. If dimK L = ∞, the bound dimK L ≥ 44 holds trivially. Assume dimK L < ∞.
Choose x, y, z ∈ L with G8 (x, y, z) ̸= 0, and let B := ⟨x, y, z⟩ ⊆ L be the subalgebra they generate.
By Lemma 4.2, B is nilpotent (B c = 0 for some c ≥ 1). Because G8 (x, y, z) ∈ B 8 \ {0}, we have
B8 =  ̸ 0. If B 8 = B 9 , then Lemma 4.1 would give B 8 = B 9 = B 10 = · · · = B c = 0, a contradiction.
Therefore B 8 /B 9 ̸= 0.
     Put C := B/B 9 . Then C 9 = 0, so the universal property of A = F3 /F39 yields a surjective
algebra homomorphism π : A ↠ C sending (a, b, c) to the images of (x, y, z) in C. Because
π(A8 ) = B 8 /B 9 ̸= 0 and A8 is spanned by (w1 , w2 , w3 ) (Theorem 1.3(b)), at least one element
wi ∈ A8 satisfies π(wi ) ̸= 0. Let I := ker(π) ⊂ A; then wi ∈ / I.
     Note that I need not be homogeneous.     Consider  the  descending  filtration A = A≥1 ⊃ A≥2 ⊃
                                           8
· · · ⊃ A≥8 ⊃ A≥9 = 0, where A≥d := j=d Aj , and set
                                       L

                                      8
                                      M
                                            (I ∩ A≥d ) + A≥d+1 /A≥d+1 ⊆ A.
                                                              
                           in(I) :=
                                      d=1

Then in(I) is a Z-graded ideal of A with dimK (A/I) = dimK (A/ in(I)). Since A≥9 = 0, we have
                        / in(I)8 . Hence there exists ϕ ∈ A∗8 with ϕ(wi ) = 1 and in(I)8 ⊆ ker(ϕ). By
in(I)8 = I ∩ A8 , so wi ∈
maximality of Imax (ϕ), we have in(I) ⊆ Imax (ϕ), and by Theorem 1.3(c),
     dimK L ≥ dimK B ≥ dimK C = dimK (A/I) = dimK (A/ in(I)) ≥ dimK (A/Imax (ϕ)) = 44.
(The final arithmetic step is formalized in Lean as dim ge 44 bridge.)
  If dimK L = 44, every inequality is an equality: L = B = ⟨x, y, z⟩, B 9 = 0 (so L9 = 0 and C = L),
and in(I) = Imax (ϕ). Since π : A ↠ L maps A≥d onto Ld , the associated graded algebra gr(L)
with respect to {Ld }9d=1 is canonically isomorphic to A/ in(I) = A/Imax (ϕ) ∼= M. If L is Z-graded
with x, y, z homogeneous of degree 1, then I is already homogeneous, so I = in(I) = Imax (ϕ) and
L∼= M.                                                                                            □
Remark 4.3 (Independent confirmation of U (M)(3,3,2) = 0). As a cross-check of Section 4 of [4],
verify zero float.py constructs the 3966 distinct integer generators of the enveloping relation
ideal J(3,3,2) inside the 560-dimensional word space T(3,3,2) and verifies full rank 560 over every
prime in {5, 7, 11, 13, 17, 19, 23, 109 + 7, 109 + 9}. Thus a 560 × 560 integer submatrix has nonzero
determinant in Z, confirming U (M)(3,3,2) = 0 over Q (and over those listed primes).


           PBW, MINIMALITY OF DIM 44, AND DEGREE-6 SPECIALITY FOR MOCK-LIE ALGEBRAS                                11


                                   5. Degree-6 Universal Speciality
5.1. Exact presentation of U (MLie) in any multidegree. Let Fe be the free commutative
                                                                                   ̸ 2, and let ιT : Fe →
(non-associative) algebra on generators x1 , . . . , xn over a field K with char K =
T (x1 , . . . , xn ) (+) be the unique homomorphism extending xi 7→ xi , where T carries the symmetrized
product u • v = 12 (uv + vu). For any U, V, W ∈ T , let S3 (U, V, W ) := U (V W + W V ) + V (W U +
U W ) + W (U V + V U ) be the full sum over all 6 permutations of (U, V, W ). Setting U = ιT (u),
V = ιT (v), W = ιT (w), we have
                                ιT u(vw) = 14 U V W + U W V + V W U + W V U .
                                                                              

Summing cyclically over (u, v, w) makes each of the 6 permutations appear exactly twice, yielding
                    ιT u(vw) + v(wu) + w(uv) = 12 S3 ιT (u), ιT (v), ιT (w) .
                                                                          
                                                                                             (10)
Lemma 5.1 (Canonical enveloping presentation). Let K be any field with char K ̸= 2, and let MLie =
Fe/J be the free mock-Lie algebra on x1 , . . . , xn , where J is the ideal generated by all Jacobi elements
j(u, v, w) = u(vw) + v(wu) + w(uv) (u, v, w ∈ Fe). Choose a multihomogeneous set of representatives
{ũi } in Fe for a multihomogeneous K-basis of MLie (each ũi having the exact same multidegree
as its image in MLie). Let J ⊂ T (x1 , . . . , xn ) be the two-sided associative ideal generated by
S3 (ιT (ũi ), ιT (ũj ), ιT (ũk )) over all triples of these representatives. Then U (MLie) ∼
                                                                                              = T (x1 , . . . , xn )/J
canonically as multihomogeneous associative algebras. In particular, in any multidegree λ, the
component Jλ is spanned by all context products p S3 (ιT (ũi ), ιT (ũj ), ιT (ũk )) q of total multidegree λ,
where p, q range over all words in {x1 , . . . , xn } (including the empty word).
Proof. Write B := T /J and q : T ↠ B for the projection. We prove by induction on total degree
d that q(ιT (Jd )) = 0. For d ≤ 2, Jd = 0. Assume q(ιT (J<d )) = 0. Every element of Jd is a
linear combination of elements obtained from a homogeneous Jacobi generator j(u, v, w) of degree
d′ ≤ d by repeated multiplication in Fe. Because ιT (xy) = 12 (ιT (x)ιT (y) + ιT (y)ιT (x)) and J is a
two-sided associative ideal, it suffices to show q(ιT (j(u, v, w))) = 0 for homogeneous u, v, w ∈ Fe with
deg u+deg v+deg w = d′ ≤ d. Each of u, v, w has total degree strictly less than d′ ≤ d, so modulo J<d
it equals a linear combination of the chosen multihomogeneous representatives ũi of the same degree.
By the induction hypothesis, q(ιT (u)) equals that linear combination of q(ιT (ũi )), and similarly for
v, w. By (10) and the definition of J, q(ιT (j(u, v, w))) = 12 q(S3 (ιT (u), ιT (v), ιT (w))) = 0.
   Therefore q ◦ ιT : Fe → B (+) factors through a homomorphism φ : MLie → B (+) , inducing
a unique associative homomorphism ψ : U (MLie) → B sending ι(xi ) 7→ q(xi ). Conversely, the
universal map θ : T → U (MLie) extending xi 7→ ι(xi ) satisfies θ(S3 (ιT (ũi ), ιT (ũj ), ιT (ũk ))) =
2 θ(ιT (j(ũi , ũj , ũk ))) = 0, so θ factors through θ̄ : B → U (MLie). The maps ψ and θ̄ are inverses on
the generating sets {ι(xi )} and {q(xi )}, hence are mutually inverse isomorphisms.                        □
  Note that replacing u • v = 12 (uv + vu) by the unscaled product u ∗ v = uv + vu multiplies each
homogeneous degree-d representative ιT (ũ) by 2d−1 (a unit whenever char K ̸= 2), leaving the ideal
J unchanged and scaling the matrix of MLieλ → Tλ by the unit 2|λ|−1 .
5.2. Exact integer dual certificates for all 29 partitions of 1 ≤ d ≤Q6. For a multidegree
λ ⊢ d with r = dimK MLieλ > 0 and word-space dimension N = |Tλ | = d!/ i λi !, let Mλ ∈ ZN ×r
represent the unscaled basis images of MLieλ in Tλ , and let Rλ ∈ Zm×N be the integer matrix whose
rows are the distinct context generators of Jλ produced by Lemma 5.1.
Lemma 5.2 (Dual-certificate injectivity soundness). Suppose there exists an integer matrix Ψλ ∈
ZN ×r such that:
    (i) Rλ Ψλ = 0 identically over Z; and
   (ii) Dλ := det(MλT Ψλ ) ∈ Z is nonzero.


12                                                LLUIS ERIKSSON

         Table 2. Exact integer dual certificates for all 18 partitions λ ⊢ d (1 ≤
         d ≤ 6) with dim MLieλ > 0, verified in verify zero float.py. Injectivity
         of MLieλ → U (MLie)λ holds uniformly over every field K with char K ̸= 2, 3
         (all Jacobi pivot primes and det(MλT Ψλ ) primes lie in {2, 3}). The columns
         rkQ Jλ and dimQ Uλ record characteristic-0 values (uniform rank across all primes
         p ≥ 5 is not separately certified by Ψλ ).                        The remaining 11 partitions
         ((3), (4), (3, 1), (5), (4, 1), (3, 2), (6), (5, 1), (4, 2), (4, 1, 1), (3, 3)) have dim MLieλ = 0
         with all Jacobi pivot primes contained in {2, 3}.

  d Partition λ |Tλ | rkQ Jλ dimQ Uλ dim MLieλ |Jgen | max |ψ| Jac. primes det primes
  1   (1)               1         0           1              1       0           1        ∅               ∅
  2   (2)               1         0           1              1       0           1        ∅              {2}
  2   (1, 1)            2         0           2              1       0           1        ∅               ∅
  3   (2, 1)            3         1           2              1       1           1        ∅               ∅
  3   (1, 1, 1)         6         1           5              2       1           1        ∅               ∅
  4   (2, 2)            6         4           2              1       7           1       {2}             {2}
  4   (2, 1, 1)        12         6           6              2      10           1       {2}              ∅
  4   (14 )            24         9          15              5      14           1       {2}              ∅
  5   (3, 1, 1)        20        16           4              1      45           1      {2, 3}           {2}
  5   (2, 2, 1)        30        23           7              2      58           2       {2}             {2}
  5   (2, 13 )         60        40          20              6      95           2       {2}             {2}
  5   (15 )           120        70          50             15     155           2       {2}              ∅
  6   (3, 2, 1)        60        55           5              1     218           2      {2, 3}           {2}
  6   (3, 13 )        120       105          15              4     388           4      {2, 3}           {2}
  6   (23 )            90        82           8              2     299           2       {2}             {2}
  6   (22 , 12 )      180       154          26              7     528           4       {2}             {2}
  6   (2, 14 )        360       290          70             20     934          14       {2}             {2}
  6   (16 )           720       545         175             50    1650          69       {2}            {2, 3}


Then over every field K whose characteristic does not divide 2, Dλ , or any Jacobi elimination
pivot prime (numerator or denominator) used to construct the basis of MLie≤λ , the canonical map
MLieλ → U (MLie)λ is injective.
Proof. Suppose Mλ c (c ∈ K r ) lies in the K-rowspan of Rλ , say Mλ c = RλT u. By (i), (MλT Ψλ )T c =
ΨTλ Mλ c = (Rλ Ψλ )T u = 0. By (ii), MλT Ψλ is invertible over K, hence c = 0. Since the unscaled
images differ from ιT by the unit 2d−1 ∈ K × , the map MLieλ → U (MLie)λ is injective. (The final
left-inverse argument in this proof is formalized in Lean as dual certificate injective.)           □

Proof of Theorem 1.4. Running verify zero float.py constructs Ψλ (via modular RREF modulo
109 + 7 followed by rational reconstruction and denominator clearing) and verifies conditions (i) and
(ii) of Lemma 5.2 strictly over Z and Q for all 18 nonzero partitions λ ⊢ d (1 ≤ d ≤ 6), summarized in
Table 2. For every partition, both the Jacobi pivot primes and the prime factors of Dλ = det(MλT Ψλ )
are contained in {2, 3}. For the remaining 11 partitions, exact Q-RREF confirms MLieλ = 0 with
all Jacobi pivot primes contained in {2, 3}. Therefore MLieλ → U (MLie)λ is injective over every
field K with char K ̸= 2, 3 whenever ℓ(λ) ≤ n (up to permutation and padding by zero coordinates).
    To connect this to s-identities: the image ι(MLie) ⊆ U (MLie)(+) is itself a special mock-Lie
algebra, so any polynomial identity vanishing in every special mock-Lie algebra must belong to
ker(ι : MLie → U (MLie)); conversely, every element of ker(ι) vanishes under every speciality
representation by the universal property of U (MLie). Because ker(ι) is multigraded (over every field,


           PBW, MINIMALITY OF DIM 44, AND DEGREE-6 SPECIALITY FOR MOCK-LIE ALGEBRAS                                    13


finite or infinite), injectivity in all multidegrees of total degree at most 6 implies that no nonzero
mock-Lie s-identity of total degree at most 6 exists over any field K with char K ̸= 2, 3.
   Finally, for any free nilpotent mock-Lie algebra Nn,c = MLie(x1 , . . . , xn )/MLiec with c ≤ 7, the
universal property of U (−) gives
                                               ∼ U (MLie)/⟨ι(MLiec )⟩.
                                     U (Nn,c ) =
Because the quotient ideal MLiec is concentrated strictly in total degree ≥ c, the two-sided ideal
⟨ι(MLiec )⟩ is also concentrated strictly in total degree ≥ c. Hence in every total degree d ≤ c − 1 ≤ 6,
we have (Nn,c )d = MLied and U (Nn,c )d = U (MLie)d , so Nn,c → U (Nn,c ) is injective in every degree
d < c (and trivially injective in degree d ≥ c, where (Nn,c )d = 0). Therefore Nn,c is special over
every field K with char K ̸= 2, 3.                                                                    □

                                   6. Conclusion and Remaining Scope
   We have resolved Conjecture 2.1 of Zusmanovich [4] in all dimensions (finite and infinite) and for
every totally ordered basis over every field K with char K ̸= 2, 3 (Theorem 1.1), and classified the
characteristic-3 boundary completely under both the standard and unhalved enveloping conventions
(Theorem 1.2). For Question 4.1 of [4], we proved (with no nilpotency-index, grading, 3-generator,
or algebraic-closure assumption) that over every field K with char K ≠ 2, 3, every mock-Lie algebra
on which Glennie’s identity G8 does not vanish identically satisfies dimK L ≥ 44, with equality
forcing L9 = 0 and gr(L) ∼ = M (Theorem 1.3). For Question 4.2 of [4], we certified over every field
K with char K ̸= 2, 3 that no nonzero mock-Lie s-identity of total degree at most 6 exists, so every
free nilpotent mock-Lie algebra of nilpotency index at most 7 is special (Theorem 1.4).
   Five sub-questions remain outside the results proved here:
    (1) Whether an exceptional mock-Lie algebra of dimension strictly less than 44 exists that
         satisfies G8 = 0.
    (2) Whether a non-free quotient mock-Lie algebra of nilpotency index 6 can be exceptional.
    (3) Whether a non-free quotient mock-Lie algebra of nilpotency index 7 or 8 can be exceptional.
    (4) Whether free nilpotent mock-Lie algebras of nilpotency index 8 (i.e., MLie/MLie8 ) are
         special.
    (5) Whether a nonzero mock-Lie s-identity of total degree 7 exists (fixing the minimal s-identity
         degree between 7 and 8).

                                                    References
[1] C. M. Glennie, Some identities valid in special Jordan algebras but not valid in all Jordan algebras, Pacific J. Math.
    16 (1966), 47–59.
[2] I. R. Hentzel, D. P. Jacobs, and S. R. Sverchkov, An exceptional Jordan nilalgebra of index 3, preprint, Novosibirsk
    (1997).
[3] N. Jacobson, Structure and Representations of Jordan Algebras, Amer. Math. Soc. Colloq. Publ. 39, Providence,
    RI (1968).
[4] P. Zusmanovich, Special and exceptional mock-Lie algebras, Linear Algebra Appl. 518 (2017), 79–96;
    arXiv:1608.05861v3.

                       Appendix A. Reproducibility and Lean 4.36.0 Audit
  This appendix provides reproduction steps and the exact scope of the Lean formalization in the
accompanying MIT-licensed repository.
A.1. Verification commands.
   (1) Exact rational/integer verifier: python verify zero float.py (pure integer and
       Fraction arithmetic; AST hygiene check for float literals and numpy/scipy) regenerates
       results/verification summary.json.


14                                                                                   LLUIS ERIKSSON

                                           (a) Hilbert profiles of A and 𝔐                                                 (b) Degree-6 multidegrees: MLieλ ↪ U(MLie)λ
                                                                   A = F3/F39 (dim 52)                                                                                          175
                         10
                                                           +1
                                                                   𝔐 = A/Imax (ϕ3) (dim 44)   (1,1,1,1,1,1)                          50

                                                                  +2                                                                       70
 Homogeneous dimension


                          8                                                                     (2,1,1,1,1)                20
                                                                                                                               26
                                                                           +3                     (2,2,1,1)       7
                          6
                                                                                                                          15
                                                                                                  (3,1,1,1)       4
                          4
                                                                                   +2                                 8
                                                                                                    (2,2,2) 2
                          2
                                                                                                                  5                                          dim U(MLie)λ
                                                                                                    (3,2,1) 1
                                                                                                                                                             dim MLieλ (100% injective)
                          0
                                  1    2       3      4      5    6          7       8                        0            25       50    75      100      125      150      175      200
                                                   Total degree d                                                     Dimension (dim Uλ over ℚ; injectivity uniform for char K ≠ 2, 3)


                               Figure 1. (a) Palindromic Hilbert profile of A = F3 /F39 (dim 52) versus the minimal
                               quotient M = A/Imax (ϕ3 ) (dim 44), showing the exact 8-dimensional degc = 3 kernel.
                               (b) Dimensions of MLieλ and U (MLie)λ (characteristic-0 values for dim Uλ ) for all 6
                               nonzero partitions of degree 6; injectivity MLieλ ,→ U (MLie)λ is certified uniformly
                               over every field K with char K ̸= 2, 3.


                         (2) Numerical sanity check (not part of exact proofs): python hp check.py cross-checks
                             key dimension ratios at 50-digit mpmath precision.
                         (3) Automated test suite: python -m pytest -W error -v runs 8 tests covering Hilbert
                             vectors, pivot primes, signed permutation covariance and Z[ 12 ][t] transvections, Imax (ϕ3 ),
                             Z(M), all 29 degree-≤ 6 certificates, U (M)(3,3,2) = 0, the characteristic-3 tables, and AST
                             hygiene.
                         (4) Lean 4.36.0 pure-Init proof: From lean/, run:
                                lake build
                                lake env lean -DwarningAsError=true MockLiePBW.lean
                                lake env leanchecker --fresh MockLiePBW
                                lake env lean -DwarningAsError=true AuditAxioms.lean
                         (5) Integrity check: All tracked text files use LF line endings (enforced by .gitattributes)
                             and are covered by SHA256SUMS (sha256sum -c SHA256SUMS).

A.2. Principal Lean 4.36.0 theorem signatures. The file lean/MockLiePBW.lean defines
minimal pure-Init structures KField, KVec, MockLieAlg, AssocEnvAlg, and EnvelopingHom
(encoding ι(x)ι(y) + ι(y)ι(x) = 2ι(x ◦ y) and ι(x)2 = ι(x ◦ x)). Summaries of the principal theorem
statements are:
                              • pbw conjecture resolution: given h2 : two != zero, h3 : three != zero, phi : EnvelopingHom K
                                L A, and hnonab : not IsAbelian L, produces a b : L with b = bmul a a, linear independence of a, b
                                over K, and amul (phi.iota a) (phi.iota b) = vzero.
                              • env expand pair straightened: proves the exact straightened expansion of amul (phi.iota (a1*x1 +
                                a2*x2)) (phi.iota (b1*x1 + b2*x2)) with ordered degree-2 coefficient a1*b2 - a2*b1.
                              • exists nonzero minor fin: for any linearly independent alpha, beta : Fin n -> K, yields i < j with
                                alpha i * beta j - alpha j * beta i != zero.
                              • char3 quad jacobi forces zero: given h3 : three = zero, bmul x y = alpha(y)*x + alpha(x)*y,
                                alpha a = one, and alpha v = zero, proves v = vzero.
                              • sl3 transitive nonzero: for any field K and any nonzero (v0, v1, v2) : K^3, constructs M : Fin 3 ->
                                Fin 3 -> K with det3 M = one and third column (v0, v1, v2).
                              • ideal subset imax: for any ideal predicate inI whose degree-8 elements satisfy phi zero, proves inI x ->
                                InImax bmul deg phi zero x.


          PBW, MINIMALITY OF DIM 44, AND DEGREE-6 SPECIALITY FOR MOCK-LIE ALGEBRAS                         15


      • dim ge 44 bridge: proves dimL >= 44 from dimL >= dimL’, dimL’ + dimI = dimA, dimI = dimInI,
        dimInI <= dimImax, dimA = 52, and dimImax = 8.
      • dual certificate injective: given a pairing matrix pair with left inverse winv, proves (forall k, dot
        (pair k) c = zero) -> forall i, c i = zero.

A.3. Verbatim list of all 58 audited Lean 4.36.0 declarations. Every declaration below
in MockLiePBW.lean was checked with #print axioms in AuditAxioms.lean and depends only
on a subset of {propext, Classical.choice, Quot.sound} (zero sorry, zero native decide, zero
Mathlib dependencies).
      • Section 1 (field, vector space, and mock-Lie core, 29 declarations): KField.add zero,
        KField.add neg cancel, KField.mul one, KField.right distrib, KField.mul zero, KField.zero mul,
        KField.neg mul, KField.mul neg, KField.neg zero, KField.inv mul cancel,
        KField.eq zero of mul eq zero, KField.mul ne zero, KField.sub self, KField.sub eq zero iff,
        KField.add left cancel, KField.neg neg, KField.neg add, KField.mul two, KField.mul three,
        KField.mul four, KField.char3 four eq one, KField.char3 two eq neg one, KField.char3 two ne zero,
        KField.ninety six ne zero, KVec.eq zero of smul eq zero, MockLieAlg.bmul add right,
        MockLieAlg.bmul smul right, MockLieAlg.bmul zero left, MockLieAlg.bmul zero right.
      • Section 2 (Theorem 1.1 core obstruction, 10 declarations): exists sq ne zero, self mul sq eq zero,
        lin indep self sq, env mul comm sq, env mul sq eq triple, env mul sq eq zero, env straighten swap,
        env expand pair straightened, exists nonzero minor fin, pbw conjecture resolution.
      • Section 3 (Theorem 1.2 core lemmas, 9 declarations): char3 idempotent jacobi, idempMul one left,
        idempMul one right, idempMul e sq, idempMul anticomm, char3 idemp pbw indep,
        unhalvedMul anticomm char3, char3 quad jacobi forces zero, char3 nonquad pbw obstruction.
      • Section 4 (structural bridge theorems, 10 declarations): sl3 transitive nonzero, hilbert dim 52,
        hilbert dim 44, hilbert kernel 8, glennie factorization 96, dim ge 44 bridge, imax mul closed,
        imax top in ker, ideal subset imax, dual certificate injective.
Explicit Lean scope boundary:V         Lean does not construct the universal tensor-algebra quotient
U (L) or the exterior algebra (L), does not formalize the polarization-to-linearity step of Lemma 3.1,
the nilpotence lemma (Lemma 4.2), or the induction of Lemma 5.1, and does not re-verify the finite
matrix tables (A = F3 /F39 , Imax (ϕ3 ), G8 , the six Z[ 12 ][t] transvections, U (M)(3,3,2) = 0, and the 29
integer dual certificates).
  Independent Researcher
  Email address: research@airr.science
