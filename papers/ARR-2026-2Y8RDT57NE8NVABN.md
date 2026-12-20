# On Two-Nilpotent Decompositions of Characteristic-Two Zassenhaus Algebras and Their 2-Envelopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2Y8RDT57NE8NVABN/](https://airr.science/papers/ARR-2026-2Y8RDT57NE8NVABN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2Y8RDT57NE8NVABN/ARR-2026-2Y8RDT57NE8NVABN-v1.pdf](https://airr.science/papers/ARR-2026-2Y8RDT57NE8NVABN/ARR-2026-2Y8RDT57NE8NVABN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2Y8RDT57NE8NVABN` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem184
- **AIRR-RATING-1.4 Screening:** 7.05/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262y8rdt57ne8nvabn.v1](https://n2t.net/ark:/77985/a1arr20262y8rdt57ne8nvabn.v1)

## How to Cite

> Lluis Eriksson (2026). On Two-Nilpotent Decompositions of Characteristic-Two Zassenhaus Algebras and Their 2-Envelopes. AIRR.SCIENCE, ARR-2026-2Y8RDT57NE8NVABN (v1). https://airr.science/papers/ARR-2026-2Y8RDT57NE8NVABN/

```bibtex
@article{arr_2026_2y8rdt57ne8nvabn,
  author  = {Lluis Eriksson},
  title   = {{On Two-Nilpotent Decompositions of Characteristic-Two Zassenhaus Algebras and Their 2-Envelopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2Y8RDT57NE8NVABN (v1)},
  url     = {https://airr.science/papers/ARR-2026-2Y8RDT57NE8NVABN/},
}
```

## Abstract

Every finite-dimensional Lie algebra expressible as the vector-space sum L = N + M of two nilpotent subalgebras is solvable over fields of characteristic p > 2 (Panyukov 1990 for p > 2; Zusmanovich 1991 for p > 5). In characteristic 2, Petravchuk (1988) constructed a 5-dimensional non-solvable counterexample using the 2-envelope W_1'(2)^[2] = s^[2] of the 3-dimensional simple Lie algebra W_1'(2). In 2016, Zusmanovich asked (Mat.\ Zh.\ (Almaty) 16(2), 231-245; arXiv:1608.05863, Section~2, Question~3) whether W_1'(n)^[2] admits a decomposition into the sum of two nilpotent subalgebras for general n 2. We answer this question negatively at the very first case beyond Petravchuk's example, proving purely analytically over every field of characteristic 2 that W_1'(3)^[2] (_ = 10) admits no decomposition N + M into the sum of two nilpotent subalgebras. We organize our results and independent checks across explicitly separated layers: enumerate All n 2, arbitrary field of characteristic 2 (purely analytical): We record the faithful coordinate realization of L = W_1'(n)^[2] (_ L = 2^n + n - 1) inside (O(1; n)), its derived subalgebra [L, L] = W_1'(n) (codimension n), exact [2]-map, and restricted scaling automorphisms _a (consistent with Lancellotti and Weigel 2015), clarify a minor upper-index typographical slip in Zusmanovich (2016), and prove via a valuation lemma on W_1(n) that W_1'(n) itself never decomposes as N + M. All n 3 (and n 2 for L_+), arbitrary field of characteristic 2 (purely analytical): Using the alternating bilinear form _n(x, y):= ([x, y])_e_2^n - 4 of exact rank 2^n-1 + 2, we establish the universal isotropic bound _ _V_n(B) 2^n-2 + 1 for abelian complements (sharp at n = 2), construct the Cartan family K_ = C_L(e_0 + e_2^n - 3) L_0 (dimension 2^n-1 + n - 1, class 2^n-1), compute _ _V_n(K_) (2 if = 0, n + 1 if 0), and prove via the adapted alternating

## Full Text

AIRR.SCIENCE · ARR-2026-2Y8RDT57NE8NVABN v1 [Mathematics] 19 Dec 2026

ON TWO-NILPOTENT DECOMPOSITIONS OF CHARACTERISTIC-TWO
ZASSENHAUS ALGEBRAS AND THEIR 2-ENVELOPES
LLUIS ERIKSSON
Abstract. Every finite-dimensional Lie algebra expressible as the vector-space sum L = N + M
of two nilpotent subalgebras is solvable over fields of characteristic p > 2 (Panyukov 1990 for
p > 2; Zusmanovich 1991 for p > 5). In characteristic 2, Petravchuk (1988) constructed a 5dimensional non-solvable counterexample using the 2-envelope W1′ (2)[2] = s[2] of the 3-dimensional
simple Lie algebra W1′ (2). In 2016, Zusmanovich asked (Mat. Zh. (Almaty) 16(2), 231-245;
arXiv:1608.05863, Section 2, Question 3) whether W1′ (n)[2] admits a decomposition into the sum
of two nilpotent subalgebras for general n ≥ 2.
We answer this question negatively at the very first case beyond Petravchuk’s example, proving
purely analytically over every field K of characteristic 2 that W1′ (3)[2] (dimK = 10) admits no
decomposition N + M into the sum of two nilpotent subalgebras. We organize our results and
independent checks across explicitly separated layers:
(1) All n ≥ 2, arbitrary field K of characteristic 2 (purely analytical): We record the faithful
coordinate realization of L = W1′ (n)[2] (dimK L = 2n + n − 1) inside Der(O(1; n)), its
derived subalgebra [L, L] = W1′ (n) (codimension n), exact [2]-map, and restricted scaling
automorphisms σa (consistent with Lancellotti and Weigel 2015), clarify a minor upper-index
typographical slip in Zusmanovich (2016), and prove via a valuation lemma on W1 (n) that
W1′ (n) itself never decomposes as N + M .
(2) All n ≥ 3 (and n ≥ 2 for L+ ), arbitrary field K of characteristic 2 (purely analytical): Using
the alternating bilinear form ωn (x, y) := ([x, y])e2n −4 of exact rank 2n−1 + 2, we establish
the universal isotropic bound dimK πVn (B) ≥ 2n−2 + 1 for abelian complements (sharp at
n = 2), construct the Cartan family Kλ = CL (e0 + λe2n −3 ) ∼
= L0 (dimension 2n−1 + n − 1,
class 2n−1 ), compute dimK πVn (Kλ ) (2 if λ = 0, n + 1 if λ ̸= 0), and prove via the adapted
alternating form ω
eλ (x, y) := (e∗2n −4 + λe∗−1 )([x, y]) that W1′ (n)[2] =
̸ Kλ + A for every λ ∈ K
and every abelian subalgebra A. We also prove via an adjoint-eigenvalue argument that
L+ = spanK {e1 , . . . , e2n −2 } admits no direct nilpotent complement for any n ≥ 2.
(3) n = 3, arbitrary field K of characteristic 2 (purely analytical): We give an explicit coordinate
exhaustion of all nonzero toral elements of W1′ (3)[2] (recovering the specialization of Krutov
and Lebedev 2018, Theorem 6.2) and prove that CL (t) is nilpotent if and only if t = e0 + λe5
(λ ∈ K). Using restricted closures of nilpotent subalgebras, an associative 8th-power toral
lift, and the preceding centralizer classification, we prove that every nilpotent subalgebra of
W1′ (3)[2] has dimension at most 6, every 6-dimensional one is either L+ or Kλ (λ ∈ K), none
of dimension 5 or 6 contains an element with nonzero e−1 -coordinate, and W1′ (3)[2] =
̸ N +M
for any two nilpotent subalgebras N, M over K.
(4) Independent computer-assisted verifications and Lean 4.36.0 certificates: Exact zero-float
Python/SymPy/Z3 scripts provide an exhaustive F2 census for n = 2 and n = 3 (via
complete normalizer-extension enumeration and canonical RREF), direct-complement Z3
checks over F2 and F4 for n = 3, and finite-range symbolic checks; a separate 50-digit mpmath
script checks numerical consistency of arithmetic invariants; and Pure-Init Lean 4.36.0
certificates verify selected bitwise binomial parity identities, arithmetic bounds, Char2Ring
identities, and concrete F2 cases.
The general question of whether W1′ (n)[2] ̸= N + M holds for all n ≥ 4 remains open.

1. Introduction
In 1963, O. H. Kegel asked whether a Lie ring expressible as the sum of two nilpotent subrings is
solvable; the finite-dimensional modular analogue was promoted by A. I. Kostrikin. Around 1990,
Panyukov [3] proved that over any field of characteristic p > 2, every finite-dimensional Lie algebra
Date: December 19, 2026.
2020 Mathematics Subject Classification. 17B50, 17B30, 17B45, 17B20.
Key words and phrases. Zassenhaus algebra, characteristic 2, 2-envelope, nilpotent subalgebra, Kegel-Kostrikin
problem, restricted Lie algebra, toral elements.
1


2

LLUIS ERIKSSON

of the form L = N +M with N, M nilpotent subalgebras is solvable; independently, Zusmanovich [6]
established the same conclusion for characteristic p > 5 (and later noted Panyukov’s coverage
of p = 3, 5 in the revised exposition [6]). In characteristic 2, however, Petravchuk [4] found a
5-dimensional non-solvable counterexample: taking the 3-dimensional simple Lie algebra s = W1′ (2)
with basis {e−1 , e0 , e1 } and brackets [e−1 , e0 ] = e−1 , [e−1 , e1 ] = e0 , [e0 , e1 ] = e1 , its 2-envelope
s[2] = W1′ (2)[2] decomposes as the direct sum N ⊕ M of the 2-dimensional abelian subalgebra
[2]
[2]
N = span{e0 + e−1 + e−1 , e0 + e1 + e1 } and the 3-dimensional class-2 nilpotent subalgebra
[2]

[2]

M = span{e−1 , e0 , e1 }.
In a survey of open problems, Zusmanovich [7, Section 2, Question 3] asked whether this
construction extends to higher Zassenhaus algebras in characteristic 2:
Is it true that W1′ (n)[2] admits a decomposition into the sum of two nilpotent
subalgebras?
Here W1′ (n) is the simple derived subalgebra of the characteristic-2 Zassenhaus algebra W1 (n)
(dimension 2n − 1), and W1′ (n)[2] is its minimal 2-envelope (dimension 2n + n − 1), which coincides
with Der(W1′ (n)) [5, Vol. I, §7.6]; an explicit restricted realization of W1′ (n)[2] as the minimal
2-envelope of W1′ (n) is also proved in Lancellotti and Weigel [2, Proposition 3.1, §§3.1-3.2]. For
the classification of modulo-2 gradings (equivalently, idempotent derivations) of simple derived
Zassenhaus algebras in characteristic 2, see Krutov and Lebedev [1, §6, Theorem 6.2].
1.1. Statement of Main Results and Verification Scope. To maintain complete precision
regarding what is proved analytically, what is verified by exact finite computation, what is checked
numerically, and what is checked by the Lean 4.36.0 kernel, we separate all results explicitly:
• Purely analytical proofs (valid for every field K of characteristic 2):
– Theorem 2.2 (all n ≥ 2): faithful coordinate realization of L = W1′ (n)[2] inside
Der(O(1; n)), derived subalgebra [L, L] = W1′ (n) of codimension n, exact [2]-map and
its semilinear projection onto L/[L, L] ∼
= Kn , and restricted scaling automorphisms
σa (self-contained exposition aligned with [2, 7]).
– Theorem 3.1 (all n ≥ 2): valuation lemma showing every nilpotent subalgebra of the
full Witt-type algebra W1 (n) containing an element with nonzero e−1 -coordinate is
1-dimensional; hence W1′ (n) ̸= N + M for any two nilpotent subalgebras N, M .
– Theorem 4.1: part (a) (all n ≥ 2) computes the exact alternating form ωn (x, y) :=
([x, y])e2n −4 of rank 2n−1 + 2, its radical spanK {e0 , e2 , . . . , e2n −4 , d2 , . . . , dn−1 }, and
the universal isotropic lower bound dimK πVn (B) ≥ 2n−2 + 1 for abelian complements;
part (b) (all n ≥ 3) constructs the Cartan family Kλ = CL (e0 + λe2n −3 ) ∼
= L0
(dimension 2n−1 + n − 1, class 2n−1 ), computes dimK πVn (Kλ ) = 2 for λ = 0 and n + 1
e λ (x, y) := (e∗2n −4 + λe∗−1 )([x, y]) that L =
for λ ̸= 0, and proves via ω
̸ Kλ + A for any
abelian subalgebra A; part (c) (all n ≥ 2) proves via an adjoint-eigenvalue argument
that L+ = spanK {e1 , . . . , e2n −2 } admits no direct nilpotent complement.
– Theorem 5.2 (n = 3): explicit coordinate exhaustion of all nonzero toral elements
of W1′ (3)[2] (recovering the specialization of [1, Theorem 6.2]), together with the
nilpotent-centralizer criterion: CL (t) is nilpotent if and only if t = e0 + λe5 (λ ∈ K).
– Theorem 6.3 (n = 3, main result): using restricted closures (Lemma 6.1) and an
associative 8th-power toral lift (Lemma 6.2), we prove that every nilpotent subalgebra
of W1′ (3)[2] has dimension at most 6, every 6-dimensional one is either L+ or Kλ
(λ ∈ K), none of dimension 5 or 6 contains an element with nonzero e−1 -coordinate,
and W1′ (3)[2] ̸= N + M for any two nilpotent subalgebras N, M over K.
• Exact zero-float computer-assisted verifications and finite-field censuses:
– Proposition 4.3 (n = 2, K = F2 , exhaustive): exact enumeration showing 15 twodimensional nilpotent subalgebras (all abelian), a unique three-dimensional nilpotent
subalgebra L0 = spanF2 {e0 , e2 , d1 }, no four-dimensional nilpotent subalgebras, 6
direct (3, 2) decompositions, and 0 decompositions of type (3, 3).
– Theorem 7.1 (n = 3, independent computational cross-check and census over F2 and
complement checks over F4 ): exact normalizer-extension enumeration with canonical


TWO-NILPOTENT DECOMPOSITIONS OF ZASSENHAUS 2-ENVELOPES

3

RREF classifies all nilpotent subalgebras of W1′ (3)[2] over F2 across every dimension
1 ≤ k ≤ 7, canonical RREF enumeration classifies all closed 6-dimensional subalgebras
avoiding e−1 over F2 , and Z3 SMT confirms that none of {K0 , K1 , L+ } admits a 4dimensional nilpotent complement over F2 or F4 .
– Finite-range algebraic and symbolic checks in scripts/verify zero float.py (an
AST scan checks for three specific floating-point constructs: float() calls, float
literals, and listed math attributes; it does not formally certify third-party libraries
such as SymPy or Z3) and tests/test zassenhaus.py.
• Numerical consistency check (separate from exact computation): scripts/
hp check.py evaluates dimension, rank, and isotropic-ceiling arithmetic identities at 50
decimal digits in mpmath against data/verification results.json.
• Pure-Init Lean 4.36.0 kernel certificates: lean/ZassenhausChar2.lean verifies 60
declarations (detailed with exact axiom sets in Appendix A.3) covering bitwise binomMod2
parity identities, dimension/rank arithmetic, abstract Char2Ring identities for Theorem 5.2,
and concrete F2 kernel-reduced (decide) certificates for W1′ (2)[2] and W1′ (3)[2] . Lean does
not formalize the equivalence of binomMod2 with ordinary Nat.choose n k % 2, the
general-n Lie algebra axioms of Theorem 2.2, the analytical proofs of Theorems 3.1 and 6.3,
or the Z3 SMT computations of Theorem 7.1.
Open Scope. This paper does not resolve whether W1′ (n)[2] ̸= N + M holds for general n ≥ 4.
2. Structure and 2-Map of W1′ (n)[2]
Let K be an arbitrary field of characteristic 2 and let n ≥ 2 be an integer. Set N := 2n . Recall
the divided-power algebra O(1; n) = spanK {x(a) : 0 ≤ a ≤ N − 1} with multiplication
(

x

(a) (b)

x

=

a+b (a+b)
a x

0

if a + b < N,
otherwise,

and the special derivation ∂ defined by ∂(x(a) ) = x(a−1) for a ≥ 1 and ∂(x(0) ) = 0. The Witt-type
(Zassenhaus) algebra W1 (n) = O(1; n)∂ has basis {ei : −1 ≤ i ≤ N − 2} where ei := x(i+1) ∂, and
multiplication
(

(1)

[ei , ej ] =

i+j+2
i+1 ei+j

0

if − 1 ≤ i + j ≤ N − 2,
otherwise,

with binomial coefficients taken modulo 2. By Lucas’s theorem, for a, b ∈ N, ab ≡ 1 (mod 2) if
and only if every binary 1-bit of b is also a 1-bit of a (written b ⪯2 a).
k
k
For 1 ≤ k ≤ n − 1, let dk := ∂ 2 ∈ Der(O(1; n)), which acts by dk (x(m) ) = x(m−2 ) for m ≥ 2k
and 0 otherwise. Since 2k is a power of 2, dk is a derivation of O(1; n) in characteristic 2, and
satisfies


(

(2)

[dk , ej ] =

ej−2k
0

if j − 2k ≥ −1,
otherwise,

[dk , dℓ ] = 0.

Remark 2.1 (Upper-index clarification). In [7, Section 2], the derived algebra W1′ (n) is stated to
have basis {ei : −1 ≤ i ≤ 2n − 3} while the displayed bracket condition writes −1 ≤ i + j ≤ 2n − 2.
2n 
By Lucas’s theorem, i+1
≡ 0 (mod 2) for every 0 < i + 1 < 2n , so e2n −2 never occurs as a
commutator [ei , ej ]. Thus W1′ (n) = [W1 (n), W1 (n)] = spanK {e−1 , . . . , e2n −3 } indeed has dimension
[2]
2n − 1, whereas e2n −2 = e2n−1 −1 enters via the [2]-map in W1′ (n)[2] .
The realization of W1′ (n)[2] as the minimal 2-envelope of W1′ (n) is standard; see Lancellotti and
Weigel [2, Proposition 3.1, §§3.1-3.2] and Strade [5, Vol. I, §7.6]. For completeness and to fix exact
coordinates and notation for subsequent sections, we record its proof below.
Theorem 2.2 (Structure, derived subalgebra, and 2-map). For every integer n ≥ 2 and every
field K of characteristic 2, let L := W1′ (n)[2] ⊆ Der(O(1; n)) be the 2-envelope of W1′ (n) inside
Der(O(1; n)). Then:


4

LLUIS ERIKSSON

(a) L = W1 (n) ⊕ D, where D = spanK {d1 , . . . , dn−1 }, so {e−1 , e0 , . . . , eN −2 , d1 , . . . , dn−1 } is
a K-basis of L and dimK L = 2n + n − 1.
(b) The derived subalgebra is [L, L] = W1′ (n) = spanK {e−1 , . . . , eN −3 } of codimension n in L,
with abelian quotient L/[L, L] ∼
= spanK {ēN −2 , d¯1 , . . . , d¯n−1 } ∼
= Kn .
[2]
2
(c) The associative square ([2]-map) x 7→ x = x on L acts on the basis by
[2]

[2]

e−1 = d1 ,

[2]

dk = dk+1 (1 ≤ k ≤ n − 2),

[2]

dn−1 = 0,

[2]

e0 = e0 ,

e2k −1 = e2k+1 −2 (1 ≤ k ≤ n − 1),

[2]

and ei = 0 for all remaining i ∈ {1, . . . , N − 2}.
P −2
Pn−1
(d) Writing an arbitrary element as x = N
i=−1 ci ei +
k=1 δk dk , the induced map x 7→
x[2] mod [L, L] is purely semilinear:
(3)

(x[2] )d1 = c2−1 ,

2
(x[2] )dk = δk−1
(2 ≤ k ≤ n − 1),

(x[2] )eN −2 = c22n−1 −1 .

(e) For every a ∈ K× , the linear map σa : L → L given by σa (ei ) = a−i ei (−1 ≤ i ≤ N − 2)
k
and σa (dk ) = a2 dk (1 ≤ k ≤ n − 1) is a restricted Lie algebra automorphism of L.
k

Proof. (a) In Der(O(1; n)), the elements ei = x(i+1) ∂ (−1 ≤ i ≤ N −2) and dk = ∂ 2 (1 ≤ k ≤ n−1)
are linearly independent: evaluating on x(1) gives ei (x(1) ) = x(i+1) and dk (x(1) ) = 0, while
P
(2r ) gives δ x(0) plus terms of positive degree.
evaluating a linear combination n−1
r
k=1 δk dk on x
The span L′ := W1 (n) ⊕ D is closed under brackets by (1) and (2), and closed under the
[2]
[2]
associative square by (c) below. Conversely, W1′ (n)[2] contains d1 = e−1 , inductively dk = dk−1 for
[2]

2 ≤ k ≤ n − 1, and eN −2 = e2n−1 −1 . Hence W1′ (n)[2] = L′ of dimension N + (n − 1) = 2n + n − 1.
(b) For any i, j ∈ {−1, . . . , N − 2} with i + j = N − 2, we have (i + 1) + (j + 1) = N = 2n with
0 ≤ i + 1 ≤ N − 1. If i + 1 = 0 then j + 1 = N , contradicting j ≤ N − 2; thus 0 < i + 1 < 2n ,
2n
so i+1
≡ 0 (mod 2). Brackets [dk , ej ] have index j − 2k ≤ N − 4. Therefore [L, L] ⊆ W1′ (n).

′
Conversely, for every i ∈ {−1, . . . , N − 3}, [e−1 , ei+1 ] = i+2
0 ei = ei , so W1 (n) ⊆ [L, L].
k
k+1
n−1
n
(c) Directly on O(1; n), ∂ 2 = d1 , (∂ 2 )2 = ∂ 2
= dk+1 for k ≤ n − 2, and (∂ 2 )2 = ∂ 2 = 0
since m < 2n for all basis elements x(m) . For ei = x(i+1) ∂ (i ≥ 0), write a := i + 1 ∈ {1, . . . , N − 1}.
Since e2i is a derivation of O(1; n) in characteristic 2, it is determined by its values on the algebra
s
generators x(2 ) (0 ≤ s ≤ n − 1). For a = 1 (i = 0), e0 (x(m) ) = mx(m) , so e20 (x(m) ) = m2 x(m) =
[2]
mx(m) = e0 (x(m) ) in characteristic 2, giving e0 = e0 .
Now assume a ≥ 2 and let r := v2 (a) be the 2-adic valuation of a (so bit r of a is 1, and bits
0, . . . , r − 1 of a are all 0). For any 0 ≤ s ≤ n − 1,
s
e2i (x(2 ) ) =

a + (2s − 1)
a

!

a + (a − 1) + (2s − 1) (2s +2a−2)
x
a
!

(interpreted as 0 if 2s + 2a − 2 ≥ N ). By Lucas’s theorem ( u+v
≡ 1 (mod 2) iff u & v = 0), the
u
first factor is nonzero modulo 2 iff a & (2s − 1) = 0, forcing s ≤ r. We split into two cases:
• If 1 ≤ s ≤ r: bits 0, . . . , r − 1 of a − 1 are all 1 and bit r is 0. Since s ≥ 1, bit 0 of 2s − 1
is 1. Adding 2s − 1 to a − 1 sends a carry through bits 0, . . . , r − 1 into bit r, making bit
r of (a − 1) + (2s − 1) equal to 1. Since bit r of a is also 1, a & ((a − 1) + (2s − 1)) ̸= 0, so
the second binomial factor vanishes modulo
2.


• If s = 0 (x(1) ): the first factor is aa = 1, and the second is 2a−1
, which is odd iff
a
a & (a − 1) = 0, i.e., iff a is a power of 2.


[2]

Thus if a is not a power of 2, ei = 0. If a = 2k (1 ≤ k ≤ n − 1, so i = 2k − 1), then
s
k+1
k+1
e22k −1 (x(2 ) ) = 0 for s ≥ 1 and e22k −1 (x(1) ) = x(2 −1) . Since e2k+1 −2 = x(2 −1) ∂ agrees with
s

[2]

e22k −1 on all generators x(2 ) (as (2k+1 − 1) & (2s − 1) ̸= 0 for s ≥ 1), we conclude e2k −1 = e2k+1 −2 .
(d) In characteristic 2, (u + v)[2] = u[2] + v [2] + [u, v]. By (b), every bracket lies in [L, L] = W1′ (n),
whose d1 , . . . , dn−1 , eN −2 coordinates are all zero. Projecting x[2] onto L/[L, L] and applying (c)
yields (3).


TWO-NILPOTENT DECOMPOSITIONS OF ZASSENHAUS 2-ENVELOPES

5

(e) Every nonzero bracket [ei , ej ] = ei+j satisfies (−i) + (−j) = −(i + j), every [dk , ej ] = ej−2k
satisfies 2k +(−j) = −(j−2k ), and every nonzero basis square satisfies 2·(−(−1)) = 21 , 2·2k = 2k+1 ,
2 · 0 = 0, and 2 · (−(2k − 1)) = −(2k+1 − 2). Thus σa is a restricted Lie algebra automorphism. □
3. Valuation Lemma on W1 (n) and Non-Decomposability of W1′ (n)
−2
For x = N
i=−1 ci ei ∈ W1 (n), define the valuation v(x) := min{i : ci ̸= 0} for x ̸= 0 and
v(0) := +∞. Let W1 (n)(m) := {x ∈ W1 (n) : v(x) ≥ m} = spanK {em , . . . , eN −2 } for m ≥ −1, and
write W1′ (n)(m) := W1′ (n) ∩ W1 (n)(m) . Note that W1 (n)(0) is a codimension-1 subalgebra of W1 (n)
and W1 (n)(1) is an ideal of W1 (n)(0) .

P

Theorem 3.1 (Valuation lemma on W1 (n) and non-decomposability of W1′ (n)). Let n ≥ 2 and
let K be any field of characteristic 2.
(a) Every nilpotent subalgebra A ⊆ W1 (n) containing an element with nonzero e−1 -coordinate
is 1-dimensional.
(b) The simple Lie algebra W1′ (n) does not admit a decomposition W1′ (n) = N + M into the
sum of two nilpotent subalgebras.
Proof. (a) Suppose
A ⊆ W1 (n) is a nilpotent subalgebra containing a with v(a) = −1; scaling,
P
write a = e−1 + i≥0 ai ei . First, A cannot contain any h with v(h) = 0: otherwise, scaling so
h = e0 + w with w ∈ W1 (n)(1) , we compute
[h, a] = [e0 + w, e−1 + a0 e0 + u] ≡ [e0 , e−1 ] = e−1 ≡ a

(mod W1 (n)(0) ),

because [e0 , W1 (n)(0) ] ⊆ W1 (n)(0) and [w, W1 (n)] ⊆ W1 (n)(0) (since [ei , e−1 ] = i+1
i+1 ei−1 = ei−1 ∈
W1 (n)(0) for all 1 ≤ i ≤ N − 2). Thus ad(h) preserves A ∩ W1 (n)(0) and acts as the identity on the
1-dimensional quotient A/(A ∩ W1 (n)(0) ), so (ad h)m (a) ∈
/ W1 (n)(0) for all m ≥ 1, contradicting
nilpotency of A.
Now suppose dimK A ≥ 2. Pick y ∈ A \ Ka; subtracting a scalar multiple of a,P
we may assume
v(y) ≥ 0. For any z ∈ W1 (n) with v(z) = r ≥ 0, the bracket [a, z] = [e−1 + i≥0 ai ei , zr er +
P
j>r zj ej ] has lowest-degree term zr [e−1 , er ] = zr er−1 ̸= 0, so v([a, z]) = r − 1. Iterating ad(a)
exactly v(y) times yields an element h = (ad a)v(y) (y) ∈ A with v(h) = 0, contradicting the
previous paragraph. Hence dimK A = 1.
(b) Suppose W1′ (n) = N + M with N, M nilpotent subalgebras. Since e−1 ∈ N + M , without
loss of generality N contains an element with nonzero e−1 -coordinate. By (a) (as W1′ (n) ⊆ W1 (n)),
dimK N = 1. Consequently, dimK M ≥ dimK W1′ (n) − 1 = 2n − 2. Since n ≥ 2, we have
2n − 2 ≥ 2, so by (a) again, every element of M has zero e−1 -coordinate. Thus M ⊆ W1′ (n)(0) .
As dimK W1′ (n)(0) = 2n − 2, we are forced to have M = W1′ (n)(0) . This is impossible because
e0 , e1 ∈ M and [e0 , e1 ] = e1 , so M is not nilpotent.
□


4. Alternating-Form Obstruction and Direct Complements in W1′ (n)[2]
Let L = W1′ (n)[2] (n ≥ 2, N = 2n ) over any field K of characteristic 2. Note that L = L0 ⊕ L1
is a Z/2Z-grading given by parity of degree:
L0 := spanK {e0 , e2 , . . . , eN −2 , d1 , . . . , dn−1 },

L1 := spanK {e−1 , e1 , . . . , eN −3 }.

Define the alternating bilinear form ωn : L × L → K by extracting the eN −4 -coordinate of the
bracket:

ωn (x, y) := [x, y] e
.
N −4

Theorem 4.1 (Universal rank obstruction and Cartan/positive families). Let K be any field of
characteristic 2 and L = W1′ (n)[2] (N = 2n ).
(a) For every n ≥ 2, ωn takes the explicit form
(4)

ωn (x, y) = δ1 (x)cN −2 (y) + cN −2 (x)δ1 (y) +


2n−1
X−1
i=0

c2i−1 (x)cN −3−2i (y).


6

LLUIS ERIKSSON

In particular, ωn has exact rank 2n−1 + 2 on L, radical
ker(ωn ) = spanK {e0 , e2 , . . . , eN −4 , d2 , . . . , dn−1 },
and is nondegenerate on the (2n−1 + 2)-dimensional subspace Vn := L1 ⊕ spanK {d1 , eN −2 }.
Consequently, if L = B + A for two subspaces with A an abelian subalgebra, then
(5)

dimK πVn (B) ≥ 2n−2 + 1,
where πVn : L → Vn is the projection along ker(ωn ).
[2]
(b) For every n ≥ 3 and every λ ∈ K, the element tλ := e0 + λeN −3 is toral (tλ = tλ ). Its
centralizer Kλ := CL (tλ ) is a Cartan subalgebra of dimension 2n−1 + n − 1, explicitly
spanned by
tλ , e2 , e4 , . . . , eN −2 , Dk (1 ≤ k ≤ n − 1),
where Dk := dk +λeN −3−2k (except that when n = 3 and k = 2, we set D2′ := d2 +λe1 +λ2 e6 ),
and is isomorphic to L0 = K0 via tλ 7→ e0 , e2j 7→ e2j , Dk 7→ dk . In particular, Kλ is
nilpotent of exact class 2n−1 , satisfies rank(ωn |Kλ ) = 2 and
2,
n + 1,

(

dimK πVn (Kλ ) =

λ = 0,
λ ̸= 0,

while its 1-eigenspace L1 (tλ ) = spanK {e−1 + λeN −4 , e1 , e3 , . . . , eN −3 } satisfies
e λ (x, y) :=
rank(ωn |L1 (tλ ) ) = 2n−1 . Moreover, putting fλ := e∗N −4 + λe∗−1 ∈ L∗ and ω
e λ (Kλ , L1 (tλ )) = 0, rank(ω
e λ |Kλ ) = 2, and rank(ω
e λ |L1 (tλ ) ) = 2n−1 .
fλ ([x, y]), we have ω
Therefore, for all n ≥ 3 and λ ∈ K, L ̸= Kλ + A for any abelian subalgebra A of L.
(c) For every n ≥ 2, the positive subalgebra L+ := spanK {e1 , . . . , eN −2 } has dimension 2n − 2,
is nilpotent (verified to have class 2n − 3 for n = 2, . . . , 6), and admits no direct nilpotent
complement A (i.e., L ̸= L+ ⊕ A for any nilpotent subalgebra A).
Proof. (a) For basis elements ea , eb with a + b = N − 4, the coefficient of eN −4 in [ea , eb ] is
N −2
n−1 − 1) has binary 1-bits in positions 1, . . . , n − 1 and 0
a+1 (mod 2). Since N − 2 = 2(2
−2
in position 0, Lucas’s theorem gives Na+1
≡ 1 (mod 2) iff a + 1 is even, i.e., a is odd. As
a ranges over {−1, 1, . . . , N − 3}, so does b = N − 4 − a, yielding the anti-diagonal pairing
P2n−1 −1
c2i−1 (x)cN −3−2i (y) (the indices 2i − 1 and N − 3 − 2i are distinct because (N − 4)/2 =
i=0
2n−1 − 2 is even for n ≥ 2, so each unordered pair occurs twice, matching the symmetric sum in
characteristic 2). For brackets [dk , ej ] = ej−2k , we have j −2k = N −4 with j ≤ N −2 iff 2k ≤ 2, i.e.,
k = 1 and j = N −2. This proves (4). Since Vn is spanned by the 2n−1 +2 coordinates appearing in
(4) and the matrix of ωn |Vn is a permutation matrix, rank(ωn ) = dimK Vn = 2n−1 +2 and ker(ωn ) =
spanK {e0 , e2 , . . . , eN −4 , d2 , . . . , dn−1 } (of dimension (2n−1 − 1) + (n − 2) = dimK L − (2n−1 + 2)).
If A is abelian, then πVn (A) is totally isotropic for the nondegenerate alternating form ωn |Vn ,
so dimK πVn (A) ≤ 12 dimK Vn = 2n−2 + 1. If L = B + A, then Vn = πVn (B) + πVn (A), forcing
dimK πVn (B) ≥ (2n−1 + 2) − (2n−2 + 1) = 2n−2 + 1.
(b) Assume n ≥ 3. Since N − 3 = 2n − 3 is not of the form 2k − 1 for n ≥ 3, Theorem 2.2(c) gives
[2]
[2]
[2]
[2]
eN −3 = 0. Moreover, eN −3 is odd, so [e0 , eN −3 ] = eN −3 , whence tλ = e0 +λ2 eN −3 +λ[e0 , eN −3 ] =
e0 + λeN −3 = tλ .
Writing D2 for D2′ when n = 3, direct bracket evaluation gives:
• [tλ , e2j ] = 0 for 1 ≤ j ≤ 2n−1 − 1: [e0 , e2j ] = 0 and (N − 3) + 2j ≥ N − 1 > N − 2.
• [tλ , Dk ] = λ[e0 , eN −3−2k ]+λ[eN −3 , dk ]+λ2 [eN −3 , eN −3−2k ] = λeN −3−2k +λeN −3−2k +0 = 0,
since N − 3 − 2k is odd and 2N −6 − 2k ≥ 3 · 2n−1 − 6 > N − 2 for n ≥ 4 (at n = 3, k = 1
gives 8 > 6, k = 2 gives 6 with 86 ≡ 0 (mod 2), and [tλ , e6 ] = 0).

• [e2i , e2j ] = 0 since 2i+2j+2
≡ 0 (mod 2) (even choose odd).
2i+1

• [Dk , e2j ] = [dk , e2j ] + λ[eN −3−2k , e2j ]. If 2j = 2k , the coefficient of eN −3 is 2Nk−1
+1 ≡ 1
(mod 2), giving e0 + λeN −3 = tλ . If 2j > 2k , the index sum exceeds N − 2, giving e2j−2k .
If 0 < 2j < 2k , write t = v2 (2j) ≥ 1; subtracting 2k from N − 1 clears bit k and adding 2j
carries through bit k, leaving the lowest k bits of N − 1 − 2k + 2j equal to 2j − 1 (whose


TWO-NILPOTENT DECOMPOSITIONS OF ZASSENHAUS 2-ENVELOPES
k

7

+2j
bit t is 0), whereas bit t of 2j + 1 is 1. By Lucas’s theorem, N −1−2
≡ 0 (mod 2), so
2j+1
[Dk , e2j ] = 0. (At n = 3, [e6 , e2j ] = 0 for all j ≥ 1.)
• For 1 ≤ k < ℓ ≤ n − 1, the linear terms in [Dk , Dℓ ] are both λeN −3−2k −2ℓ (N − 3 − 2k −
2ℓ ≥ 2n−2 − 3 ≥ −1 for n ≥ 3) and cancel in characteristic 2. The quadratic term is
λ2 [eN −3−2k , eN −3−2ℓ ], with index sum S = 2N − 6 − 2k − 2ℓ . For n ≥ 5, S ≥ 5 · 2n−2 − 6 >

N − 2. For n = 4, S ≤ 14 holds only for (k, ℓ) = (2, 3), where S = 14 and 16
10 ≡ 0
(mod 2). For n = 3, only (k, ℓ) = (1, 2) occurs, giving λ2 [e3 , e1 ] = λ2 e4 , cancelled by
λ2 [d1 + λe3 , e6 ] = λ2 e4 from D2′ . Hence [Dk , Dℓ ] = 0.
Similarly, ad(tλ ) acts as the identity on the 2n−1 linearly independent vectors e−1 +
λeN −4 , e1 , e3 , . . . , eN −3 . As (2n−1 +n−1)+2n−1 = dimK L, we have the Z/2Z-graded eigenspace decomposition L = Kλ ⊕ E where E := L1 (tλ ), and Kλ = CL (tλ ). The bracket relations match those
of L0 = K0 identically, giving an isomorphism Kλ ∼
= L0 . In L0 = D ⊕ spanK {e0 , e2 , . . . , eN −2 },
both summands are abelian and each dk lowers even index 2j by 2k ≥ 2 (with d1 lowering it by
2), so γr (L0 ) = spanK {e2j : 0 ≤ j ≤ 2n−1 − r} for 2 ≤ r ≤ 2n−1 and γ2n−1 +1 (L0 ) = 0; hence
cl(Kλ ) = cl(L0 ) = 2n−1 . Moreover, Kλ is self-normalizing (hence Cartan): if [x, Kλ ] ⊆ Kλ , then
[x, tλ ] ∈ Kλ ∩ E = 0, since [Kλ , tλ ] = 0 and ad(tλ ) maps L into E; thus x ∈ CL (tλ ) = Kλ .
From the bracket relations above, the only nonzero pair for ωn |Kλ is ωn (D1 , eN −2 ) = 1, so
rank(ωn |Kλ ) = 2. On E, adding λeN −4 (even index) to e−1 leaves ωn unchanged, so ωn |E is the
anti-diagonal matrix J2n−1 of rank 2n−1 . For the projection onto Vn : when λ = 0, πVn (K0 ) =
spanK {d1 , eN −2 } has dimension 2. When λ ̸= 0, we have πVn (e2j ) = 0 for 1 ≤ j ≤ 2n−1 − 2,
πVn (eN −2 ) = eN −2 , πVn (tλ ) = λeN −3 , πVn (D1 ) = d1 + λeN −5 , and πVn (Dk ) = λeN −3−2k for
2 ≤ k ≤ n − 1 (plus λ2 e6 when n = 3, k = 2). The odd indices N − 3, N − 5, N − 3 − 2k
(k ≥ 2) are strictly decreasing and ≥ 1, so these n + 1 projections are linearly independent and
dimK πVn (Kλ ) = n + 1.
Note that (5) alone excludes K0 for all n ≥ 3 and Kλ (λ ̸= 0) for n ≥ 5, but not for n = 3, 4
(since n + 1 ≥ 2n−2 + 1 there). To exclude abelian complements uniformly for all n ≥ 3 and all
e λ (x, y) = fλ ([x, y]). Since L = Kλ ⊕ E is a Z/2Z-grading,
λ ∈ K, consider fλ = e∗N −4 + λe∗−1 and ω
[Kλ , Kλ ] ⊆ Kλ , [Kλ , E] ⊆ E, and [E, E] ⊆ Kλ . On E, we have fλ (e−1 + λeN −4 ) = λ + λ = 0 and
e λ (Kλ , E) = fλ ([Kλ , E]) = 0. On Kλ , every vector
fλ (e2i−1 ) = 0 for i ≥ 1, so fλ |E = 0, giving ω
e λ |Kλ = ωn |Kλ (rank 2) and ω
e λ |E = ωn |E
has zero e−1 -coordinate, so fλ |Kλ = e∗N −4 |Kλ . Hence ω
n−1
(rank 2
).
Now suppose L = Kλ + A for an abelian subalgebra A. Then the projection A → E along Kλ
is surjective; choose a K-linear section s : E → A and write s(x) = x + g(x) for a linear map
e λ (Kλ , E) = 0, for all x, y ∈ E,
g : E → Kλ . Since A is abelian and ω


e λ (x + g(x), y + g(y)) = ω
e λ (x, y) + ω
e λ (g(x), g(y)).
0=ω
e λ |E = ω
e λ (g(·), g(·)), forcing
Thus ω
e λ |E ) ≤ rank(ω
e λ |Kλ ) = 2,
2n−1 = rank(ω

which is impossible for n ≥ 3.
(c) Clearly L+ is closed under brackets and nilpotent because [ei , ej ] ∈ spanK {ei+j } strictly
increases degree and em = 0 for m > N − 2. Suppose L = L+ ⊕ A for a subalgebra A. Then A
contains unique elements a0 = e−1 + u0 and a1 = e0 + u1 with u0 , u1 ∈ L+ , and unique elements
ak+1 = dk +uk+1 (1 ≤ k ≤ n−1) with uk+1 ∈ L+ . By Theorem 2.2(b), [a0 , a1 ] ∈ [L, L] has zero dk coordinates for all k. Moreover, since u0 , u1 ∈ L+ , the e−1 -coordinate of [a0 , a1 ] = [e−1 +u0 , e0 +u1 ]
is 1 (coming solely from [e−1 , e0 ] = e−1 ). Letting β := ([a0 , a1 ])e0 = (u1 )e1 , the unique element of
A matching these coordinates on spanK {e−1 , e0 , d1 , . . . , dn−1 } is a0 + βa1 . Thus [a0 , a1 ] = a0 + βa1 ,
and consequently
ad(a1 )(a0 + βa1 ) = [a1 , a0 ] = a0 + βa1 ̸= 0.
Therefore ad(a1 )|A has eigenvalue 1, so A is not nilpotent.
□
Remark 4.2 (Sharpness at n = 2). At n = 2, 2n−2 + 1 = 2 = dimK πV2 (L0 ) and 2n−1 = 2 =
rank(ω2 |L0 ), so the rank obstruction in Theorem 4.1(b) vanishes precisely at n = 2. Indeed,
Petravchuk’s decomposition W1′ (2)[2] = N ⊕ M succeeds with M = L0 .


8

LLUIS ERIKSSON

Proposition 4.3 (Complete F2 decomposition census for W1′ (2)[2] ). (Computer-assisted exact verification over F2 .) Over F2 , the 5-dimensional Lie algebra W1′ (2)[2] has exactly 15 twodimensional nilpotent subalgebras (all abelian), a unique three-dimensional nilpotent subalgebra
M = L0 = spanF2 {e0 , e2 , d1 } (class 2), and no four-dimensional nilpotent subalgebra. It admits 0
decompositions of type (3, 3) and exactly 6 direct decompositions of type (3, 2), namely L0 ⊕ Nr
where Nr is spanned by:
r Basis of Nr (abelian, dim = 2)

Basis elements toral?

e−1 + e2 , e1 + d1
e−1 + e0 + e2 , e1 + e2 + d1
e−1 + e1 + e2 , e0 + e1 + e2 + d1
e−1 + e1 + d1 , e0 + e1 + e2
e−1 + e2 + d1 , e0 + e1 + d1
e−1 + e1 + e2 + d1 , e0 + e1 + e2

(no, no)
(no, no)
(no, no)
(no, yes)
(no, no)
(yes, yes; Petravchuk)

1
2
3
4
5
6

5. Complete Classification of Nilpotent Toral Centralizers in W1′ (3)[2]
In this section n = 3 (N = 8, dimK L = 10), and K is an arbitrary field of characteristic 2. We
write an element t ∈ L = W1′ (3)[2] as
t = c−1 e−1 + c0 e0 + c1 e1 + c2 e2 + c3 e3 + c4 e4 + c5 e5 + c6 e6 + δ1 d1 + δ2 d2 .
By Theorem 2.2(c), (1), and (2), the condition t[2] = t is equivalent to the ten polynomial equations
over K:
(6)

c−1 c0 + c1 δ1 + c3 δ2 = c−1 ,

(7)

c−1 c1 + c20 + c2 δ1 + c4 δ2 = c0 ,

(8)

c−1 c2 + c0 c1 + c3 δ1 + c5 δ2 = c1 ,

(9)

c−1 c3 + c21 + c4 δ1 + c6 δ2 = c2 ,

(10)

c−1 c4 + c0 c3 + c5 δ1 = c3 ,

(11)

c−1 c5 + c1 c3 + c6 δ1 = c4 ,

(12)

c−1 c6 + c0 c5 + c1 c4 + c2 c3 = c5 ,

(13)

c23 = c6 ,

(14)

c2−1 = δ1 ,

(15)

δ12 = δ2 .

Remark 5.1 (Relation to Krutov and Lebedev [1]). In [1, §6, Theorem 6.2], Krutov and
Lebedev construct a general family of idempotent derivations of W1′ (n) over an algebraically
closed field of characteristic 2 parameterized by even divided-power polynomials u. At n = 3,
specializing their construction to u = a + c1 x(2) + c3 x(4) + c5 x(6) recovers the exact coordinate
parameterization of Theorem 5.2(a) (including Branch 1 at a = 0). Furthermore, in [1, §6.2,
eq. (6.14) and Conjecture 6.8], they analyze the characteristic polynomial whose n = 3 specialization
equals x4 + c41 x2 + c23 x = x(x3 + c41 x + c23 ), closely related to the cubic polynomial appearing in
Theorem 5.2(b). Our contribution here is the explicit coordinate-level exhaustion over arbitrary
(not necessarily algebraically closed) fields and the nilpotent-centralizer criterion in part (b).
Theorem 5.2 (Toral elements and nilpotent centralizers in W1′ (3)[2] ). Let K be any field of
characteristic 2 and L = W1′ (3)[2] .
(a) The nonzero solutions of t[2] = t partition into two disjoint families:
• Branch 1 (c−1 = 0): parameterized freely by (c1 , c3 , c5 ) ∈ K3 via
t(c1 , c3 , c5 ) = e0 + c1 e1 + c21 e2 + c3 e3 + c1 c3 e4 + c5 e5 + c23 e6 .
• Branch 2 (c−1 = a ∈ K× ): parameterized freely by (a, c1 , c3 , c5 ) ∈ K× × K3 via
δ1 = a2 , δ2 = a4 , c6 = c23 , c0 = 1 + ac1 + a3 c3 , c4 = ac5 + c1 c3 + a2 c23 , and
c2 = c21 + ac3 + a2 c1 c3 + a3 c5 .


TWO-NILPOTENT DECOMPOSITIONS OF ZASSENHAUS 2-ENVELOPES

9

(b) A nonzero toral element t ∈ L has nilpotent centralizer CL (t) if and only if t = e0 + λe5
for some λ ∈ K.
Proof. (a) Assume first that c−1 = 0. Equations (14) and (15) give δ1 = δ2 = 0. Equation (7) gives
c20 = c0 , so c0 ∈ {0, 1}. If c0 = 0, then (8) through (13) force c1 = c2 = c3 = c4 = c5 = c6 = 0,
yielding t = 0. If c0 = 1, then (9), (11), (13) give c2 = c21 , c4 = c1 c3 , c6 = c23 , and the remaining
equations hold identically (in particular (12) becomes c5 + c21 c3 + c21 c3 = c5 ).
Now assume c−1 = a ̸= 0. Equations (14), (15), and (13) give δ1 = a2 , δ2 = a4 , c6 = c23 .
Dividing (6) by a yields c0 = 1 + ac1 + a3 c3 . Equation (11) gives c4 = ac5 + c1 c3 + a2 c23 , and
substituting into (9) gives c2 = ac3 + c21 + a2 c4 + a4 c23 = c21 + ac3 + a2 c1 c3 + a3 c5 (the a4 c23
terms cancel). Direct expansion in characteristic 2 verifies that (7), (8), (10), and (12) then hold
identically in F2 [a, c1 , c3 , c5 ]:
LHS(10) + c3 = ac4 + (c0 + 1)c3 + a2 c5 = 0,
LHS(8) + c1 = ac2 + (c0 + 1)c1 + a2 c3 + a4 c5 = a3 (c4 + ac5 + c1 c3 + a2 c23 ) = 0,
LHS(7) + c0 = ac1 + (c20 + c0 ) + a2 c2 + a4 c4 = 0,
LHS(12) + c5 = (ac1 + a3 c3 )c5 + c21 c3 + a4 c33 + (c1 + a2 c3 )(ac5 + c1 c3 + a2 c23 ) = 0.
(b) For any toral element t ∈ L, the operator Pt (x) := x + [t, x] satisfies [t, Pt (x)] = [t, x] +
(ad t)2 (x) = [t, x] + [t, x] = 0, so Pt (x) ∈ CL (t) for all x ∈ L.
Branch 1 (t = t(c1 , c3 , c5 )). Computing Pt on e2 , e4 , e6 , d1 gives
Pt (e2 ) = e2 + c3 e5 ,

Pt (e4 ) = e4 + c1 e5 ,

Pt (e6 ) = e6 ,

Pt (d1 ) = d1 + c1 e−1 + c21 e0 + c3 e1 + c1 c3 e2 + c5 e3 + c23 e4 .
The four vectors t, Pt (e4 ), Pt (e2 ), Pt (e6 ) are linearly independent over K (upper unitriangular on
(e0 , e4 , e2 , e6 )). Direct bracket evaluation in characteristic 2 gives
[Pt (d1 ), Pt (e4 )] = Pt (e2 ) + c21 Pt (e4 ),

[Pt (d1 ), Pt (e6 )] = Pt (e4 ),

[Pt (d1 ), Pt (e2 )] = t + c21 Pt (e2 ) + c23 Pt (e6 ).
Hence the 3-dimensional quotient spanK {t, Pt (e4 ), Pt (e2 ), Pt (e6 )}/Kt is ad(Pt (d1 ))-invariant, with
matrix (in the coset basis (Pt (e4 ), Pt (e2 ), Pt (e6 )))
c1 0 1
A3 =  1 c21 0 ,
0 c23 0
 2

(16)



det(xI + A3 ) = x(x + c21 )2 + c23 = x3 + c41 x + c23 .

If CL (t) is nilpotent, then ad(Pt (d1 )) is nilpotent on this quotient, forcing det(xI + A3 ) = x3 ,
hence c41 = c23 = 0, so c1 = c3 = 0 and t = e0 + c5 e5 . Conversely, Theorem 4.1(b) proves that
CL (e0 + λe5 ) is nilpotent of class 4 for every λ ∈ K.
Branch 2 (c−1 = a ∈ K× ). Applying the restricted scaling automorphism σa−1 of Theorem 2.2(e)
maps t to a toral element with c−1 = 1 (since σa−1 (ae−1 ) = e−1 ), preserving nilpotency of the
centralizer. Thus without loss of generality a = 1, and t1 = t(1, c1 , c3 , c5 ) has δ1 = δ2 = 1, c6 = c23 ,
c0 = 1 + c1 + c3 , c4 = c5 + c1 c3 + c23 , c2 = c21 + c3 + c1 c3 + c5 .
The four vectors [t1 , e3 ], [t1 , e4 ], [t1 , e5 ], [t1 , e6 ] have distinct minimal indices −1, 0, 1, 2 respectively (owing to the d2 -term of t1 , since [d2 , ej ] = ej−4 strictly lowers degree more than d1 or
any ei ), so rank(ad t1 ) ≥ 4 and dimK CL (t1 ) ≤ 10 − 4 = 6. Let B0 := Pt1 (e0 ), B1 := Pt1 (e2 ),
B2 := Pt1 (e4 ), B3 := Pt1 (e6 ), B4 := Pt1 (d1 ), B5 := Pt1 (d2 ). The 6 × 6 coordinate matrix S of
(B0 , . . . , B5 ) on rows (e0 , e2 , e4 , e6 , d1 , d2 ) is
1
0


0
S=
0

0
0


1
1
0
0
0
0

1
1
1
0
0
0

0 c21 + c1 c3 + c3 + c5 c1 c3 + c23 + c5

1
c1 c3 + c23 + c5
c23


2
1
c3
0

,

1
0
0


0
1
0
0
0
1



10

LLUIS ERIKSSON

which is upper unitriangular (det S = 1). Hence (B0 , . . . , B5 ) is a basis of CL (t1 ). Set u06 :=
B0 + B3 ∈ CL (t1 ), explicitly
u06 = e−1 + e0 + c1 e1 + e2 + c3 e3 + e4 + (c5 + 1)e5 + e6 .
In the basis (B0 , . . . , B5 ), the action of ad(u06 ) is given by
0
1


1
M =
0

0
0


1
0
0
0
0
0

1
1
0
0
0
0

whose upper-left 3 × 3 block M3 =

0 c21 + c1 c3 + c3 + c5 c1 c3 + c23 + c5
1 c1 c3 + c1 + c23 + c5
c23 + c3 + 1 


2
1
c1 + c3 + 1
c3

,

0
0
0


0
0
0
0
0
0


0 1 1
1 0 1 is independent of (c1 , c3 , c5 ). Setting
100

w := B0 + B2 = e−1 + c1 e1 + e2 + (c3 + 1)e3 + e4 + (c1 + c5 )e5 ∈ CL (t1 ),
we have w ̸= 0 (its e4 -coordinate is 1) and M3 (1, 0, 1)T = (1, 0, 1)T , hence [u06 , w] = w ̸= 0
identically over F2 [c1 , c3 , c5 ] (in particular, det(xI + M ) = x6 + x3 and tr(M 3 ) = 1 ̸= 0). Thus
ad(u06 ) is never nilpotent on CL (t1 ), so CL (t) is never nilpotent in Branch 2.
□
6. Non-Decomposability of W1′ (3)[2] Over Every Field of Characteristic 2
We now combine Theorems 2.2, 3.1, 4.1, and 5.2 to give a purely analytical negative resolution
of Zusmanovich’s Question 3 at n = 3 over every field K of characteristic 2. We begin with two
elementary lemmas.
Lemma 6.1 (Restricted closure of nilpotent subalgebras). Let L be a restricted Lie algebra over
b be the restricted
a field K of characteristic 2, and let H ⊆ L be a nilpotent subalgebra. Let H
b = γi (H) for all i ≥ 2; in particular, H
b is nilpotent of the
subalgebra generated by H. Then γi (H)
same class as H.
m

b For any x ∈ H, m ≥ 0, and y ∈ γi (H)
Proof. Set V := spanK {x[2 ] : x ∈ H, m ≥ 0} ⊆ H.
m
m]
[2
(i ≥ 1), the restricted adjoint identity gives [x
, y] = (ad x)2 (y) ∈ γi+2m (H) ⊆ γi+1 (H)
m
k
m
k
since 2m ≥ 1. For any x, y ∈ H and m, k ≥ 0, we have [x[2 ] , y [2 ] ] = (ad x)2 (y [2 ] ). If
k
m = 0, this equals (ad y)2 (x) ∈ γ2k +1 (H) ⊆ [H, H]; if m ≥ 1, the first application gives
k
k
[x, y [2 ] ] = (ad y)2 (x) ∈ γ2k +1 (H) ⊆ [H, H], and the remaining 2m − 1 applications of ad x
preserve [H, H]. Hence [V, V ] ⊆ [H, H] ⊆ H ⊆ V , so V is a Lie subalgebra containing H.
P
[2mj ]
For any v = tj=1 λj xj
∈ V , applying (u + w)[2] = u[2] + w[2] + [u, w] repeatedly yields
[2mj +1 ]

v [2] = tj=1 λ2j xj
+ w, where w is a sum of brackets of elements of V and therefore lies in
b = V . Finally, γ2 (H)
b = [H,
b H]
b = [H, H] =
[V, V ] ⊆ H ⊆ V . Thus V is closed under (·)[2] , so H
b = [H,
b γi (H)] ⊆ γi+1 (H) ⊆ γi+1 (H)
b for all i ≥ 2.
γ2 (H), and inductively γi+1 (H)
□
P

Lemma 6.2 (Associative 8th-power toral lift). In L = W1′ (3)[2] ⊆ Der(O(1; 3)), let U ∈ L satisfy
w := U [2] + U ∈ L+ = spanK {e1 , . . . , e6 }. Then t := U [8] = ((U [2] )[2] )[2] ∈ L is toral (t[2] = t) and
satisfies t ≡ U (mod L+ ).
Proof. Identify L inside the associative algebra EndK (O(1; 3)), where x[2] = x2 . Then w =
U 2 + U ∈ L+ . By induction in characteristic 2,
m

m−1

U 2 = U + w + w2 + w4 + · · · + w2
2m+1

(m ≥ 1).
m

m

Indeed, U 2 = U +w, and squaring gives U
= U 2 +w2 +w4 +· · ·+w2 = U +w +w2 +· · ·+w2
2
since U commutes with w (as w = U +U ). Every element of L+ strictly raises divided-power degree
(ei (x(a) ) ∈ Kx(a+i) with i ≥ 1), and O(1; 3) has maximum degree 7, so w8 = 0 in EndK (O(1; 3)).
[2]
[2]
Therefore t[2] = U 16 = U 8 + w8 = U 8 = t. Since L+ is a restricted subalgebra (e1 = e2 , e3 = e6 ,
remaining basis squares 0), we have w, w[2] , w[4] ∈ L+ , whence t = U + w + w[2] + w[4] ≡ U
(mod L+ ).
□


TWO-NILPOTENT DECOMPOSITIONS OF ZASSENHAUS 2-ENVELOPES

11

Theorem 6.3 (Unconditional non-decomposability of W1′ (3)[2] ). (Purely analytical proof.) Let K
be an arbitrary field of characteristic 2 and let L = W1′ (3)[2] (dimK L = 10). Then:
(i) Every nilpotent subalgebra of L has dimension at most 6.
(ii) Every 6-dimensional nilpotent subalgebra of L is either L+ = spanK {e1 , . . . , e6 } (class 3)
or Kλ = CL (e0 + λe5 ) for some λ ∈ K (class 4).
(iii) No nilpotent subalgebra of L of dimension 5 or 6 contains an element with nonzero
e−1 -coordinate.
(iv) L does not admit a decomposition L = N + M as the sum of two nilpotent subalgebras
over K.
Proof. We first note that it suffices to prove (i) through (iv) over an algebraic closure K of K. For
any subalgebras H, N, M ⊆ LK , passing to K preserves dimensions, nilpotency (γi (H ⊗K K) =
γi (H) ⊗K K), non-vanishing of the e−1 -coordinate, and decompositions L = N + M . For (ii), every
element x ∈ Kλ satisfies c−1 (x) = 0 and c3 (x) = λδ1 (x) (and d1 + λe3 ∈ Kλ has δ1 = 1, c3 = λ).
Thus if H ⊆ LK satisfies H ⊗K K = Kλ , choosing any x ∈ H with δ1 (x) ̸= 0 (which exists since δ1
does not vanish on H ⊗K K = Kλ ) gives λ = c3 (x)/δ1 (x) ∈ K, and hence H = Kλ . (Similarly, L+
is defined over F2 .)
Assume henceforth that K is algebraically closed of characteristic 2. By Lemma 6.1, if H ⊆ L is
b is a restricted nilpotent subalgebra containing H.
a nilpotent subalgebra, its restricted closure H
Hence it suffices to analyze restricted nilpotent subalgebras H ⊆ L with dimK H ≥ 4 (note that if
b ≤ 6 forces H = H;
b if dimK H ≥ 5 and c−1 (H) ̸= 0, then
(i) holds and dimK H = 6, then dimK H
b ≥ 5 and c−1 (H)
b ̸= 0; and if L = N + M , then L = N
b +M
c).
dimK H
Let H ⊆ L be a restricted nilpotent subalgebra with dimK H ≥ 4. Write W := W1 (3) =
spanK {e−1 , e0 , . . . , e6 }, B := H ∩ W , and r := dimK πD (H) ∈ {0, 1, 2}, where πD : L → D =
spanK {d1 , d2 } is the projection along W . Then dimK H = dimK B + r, so dimK B ≥ 2. By the
valuation lemma (Theorem 3.1(a)) applied to B ⊆ W1 (3), we must have
B ⊆ W(0) = spanK {e0 , . . . , e6 }.
For any subspace B ⊆ W(0) , Gaussian elimination shows that dimK B equals the number of
distinct valuations (leading indices) {v(b) : b ∈ B \ {0}} ⊆ {0, 1, . . . , 6}. Observe
also the
P
following eigenvalue fact: if B contains an element h with v(h) = 0 (scale so h = e0 + i≥1 hi ei ),
then for every m ≥ 1 and every z ∈ B ∩ W(m) we have [h, z] ≡ mzm em (mod W(m+1) ) (since
[e0 , em ] = (m mod 2)em and [ei , ej ] ∈ W(j+1) for i ≥ 1). Hence ad(h) preserves B ∩ W(m) and
B ∩ W(m+1) and acts on the quotient (B ∩ W(m) )/(B ∩ W(m+1) ) as multiplication by m mod 2. If
m is an odd leading index of B, this quotient is 1-dimensional with eigenvalue 1, contradicting
nilpotency of B. Therefore:
(17)

if 0 is a leading index of B, then all leading indices of B lie in {0, 2, 4, 6}.

We analyze the three cases r = 0, 1, 2.
Case r = 0. Here H = B ⊆ W(0) (so c−1 (H) = 0). If 0 is a leading index of B, then (17) gives
dimK H = dimK B ≤ 4. Otherwise B ⊆ W(1) = L+ , so dimK H ≤ 6, with equality if and only if
H = L+ .
Case r = 1. Here dimK B = dimK H − 1 ≥ 3. Write πD (H) = K(αd1 + βd2 ) and choose X ∈ H
with πD (X) = αd1 + βd2 . Since H is restricted, X [2] ∈ H, and by Theorem 2.2(d),
πD (X [2] ) = c−1 (X)2 d1 + α2 d2 ∈ K(αd1 + βd2 ).
If α ̸= 0, then β must also be nonzero (else α2 d2 ∈ Kd1 fails). Rescaling so β = 1, we have in all
cases πD (H) = K(zd1 + d2 ) for a unique z ∈ K, and choosing X ∈ H with πD (X) = zd1 + d2
forces c−1 (X)2 = z 3 .
• Subcase z = 0. Here πD (H) = Kd2 and c−1 (X) = 0, so c−1 (H) = 0 (since B ⊆ W(0) ). For
any b ∈ B with v(b) = m ≥ 3, comparing degrees in [X, b] shows that [d2 , b] has lowest
term bm em−4 while [ei , b] (i ≥ 0) has degree ≥ m > m − 4; thus v([X, b]) = m − 4. In
particular, 3 cannot be a leading index of B (else v([X, b]) = −1, contradicting B ⊆ W(0) ).
If 0 is a leading index of B, then (17) gives dimK B ≤ 4. If 0 is not a leading index of B,


12

LLUIS ERIKSSON

then 4 cannot be a leading index either (since v([X, b]) = 0), so the leading indices of B lie
in {1, 2, 5, 6} and again dimK B ≤ 4. Hence dimK H = dimK B + 1 ≤ 5, with c−1 (H) = 0.
• Subcase z ̸= 0. Set Y := z −2 X ∈ H. Then πD (Y ) = z −1 d1 + z −2 d2 and c−1 (Y )2 =
z −4 z 3 = z −1 , so Theorem 2.2(d) gives πD (Y [2] ) = πD (Y ), hence Y [2] + Y ∈ B ⊆ W(0) . If
B has no valuation-0 element, then Y [2] + Y ∈ L+ already and we set U := Y . Otherwise,
pick h ∈ B with h = e0 + w (w ∈ L+ ) and put U := Y + αh ∈ H for α ∈ K. Since
h[2] + h ∈ B ⊆ W(0) and c0 (h[2] ) = c0 (h) = 1, we have U [2] + U ∈ B ⊆ W(0) and
c0 (U [2] + U ) = c0 (Y [2] + Y ) + α2 + α 1 + c0 ([Y, h]) .


Because K is algebraically closed, we may choose α ∈ K making this vanish, so U [2] +U ∈ L+ .
By Lemma 6.2, t := U [8] ∈ H is toral and satisfies t ≡ U (mod L+ ), so δ2 (t) = δ2 (U ) =
z −2 ̸= 0. Because t ∈ H is toral and H is nilpotent, ad(t)|H is both idempotent and
nilpotent, hence ad(t)|H = 0. For any b ∈ B with v(b) = m ≥ 3, the bracket [t, b] has
unique lowest-degree term z −2 bm em−4 ̸= 0 (as d1 , e−1 , ei shift degree by at least −2, −1, 0
respectively), contradicting [t, b] = 0. Thus all leading indices of B lie in {0, 1, 2}. By
(17), B cannot contain both 0 and 1, so dimK B ≤ 2 and dimK H = dimK B + 1 ≤ 3,
contradicting dimK H ≥ 4.
Case r = 2. Here πD (H) = D, so we may pick X ∈ H with πD (X) = d1 (thus δ1 (X) = 1,
δ2 (X) = 0). For any b ∈ B with v(b) = m ≥ 1, the term [d1 , b] has lowest term bm em−2 while
[e−1 , b] and [ei , b] (i ≥ 0) have degree ≥ m − 1 > m − 2, so v([X, b]) = m − 2. Consequently, no
odd index m ∈ {1, 3, 5} can be a leading index of B (else (ad X)(m+1)/2 (b) ∈ B has valuation −1,
contradicting B ⊆ W(0) ). Hence all leading indices of B lie in {0, 2, 4, 6}, giving dimK B ≤ 4 and
dimK H = dimK B + 2 ≤ 6.
Since dimK B ≥ 2, B contains an element b with positive even leading index m ∈ {2, 4, 6}.
Then h := (ad X)m/2 (b) ∈ B has v(h) = 0; scaling, write h = e0 + w with w ∈ L+ . Then
h[2] = e0 + w[2] + [e0 , w] ≡ e0 (mod L+ ), so h[2] + h ∈ L+ . By Lemma 6.2, t := h[8] ∈ H is toral
and satisfies t ≡ h ≡ e0 (mod L+ ). In particular, t ∈ B has c−1 (t) = 0 and c0 (t) = 1, so by
Theorem 5.2(a), t belongs to Branch 1: t = t(p, q, s) for unique (p, q, s) ∈ K3 .
Since t ∈ H is toral and H is nilpotent, ad(t)|H = 0, so H ⊆ CL (t) and B ⊆ CW (t) :=
CL (t) ∩ W . Because t ≡ e0 (mod L+ ), we have [t, e2i−1 ] ≡ e2i−1 (mod W(2i) ) for i = 0, 1, 2, 3,
so rank(ad(t)|W ) ≥ 4 and dimK CW (t) ≤ 4. Thus CW (t) = spanK {t, Pt (e4 ), Pt (e2 ), Pt (e6 )},
where Pt (e4 ) = e4 + pe5 , Pt (e2 ) = e2 + qe5 , and Pt (e6 ) = e6 . Direct bracket inspection shows
[Pt (e2 ), Pt (e4 )] = [Pt (e2 ), Pt (e6 )] = [Pt (e4 ), Pt (e6 )] = 0, so CW (t) is abelian.
Since both X and Pt (d1 ) lie in CL (t) and have πD -projection d1 , their difference lies in CW (t).
As CW (t) is abelian, ad(X) and ad(Pt (d1 )) induce the same operator on CW (t)/Kt, represented
by the matrix A3 of (16) (with c1 = p, c3 = q) of characteristic polynomial x3 + p4 x + q 2 . Because
H is nilpotent, B/Kt is an ad(X)-invariant subspace of CW (t)/Kt on which A3 acts nilpotently,
so B/Kt ⊆ ker(A33 ):
• If q ̸= 0, then det(A3 ) = q 2 ̸= 0, so ker(A33 ) = 0 and dimK B = 1, contradicting dimK B ≥ 2.
• If q = 0 and p ̸= 0, then det(xI + A3 ) = x(x + p2 )2 has root 0 with algebraic multiplicity 1,
so dimK ker(A33 ) = 1, giving dimK B ≤ 2 and dimK H ≤ 4. Moreover, H ⊆ CL (t(p, 0, s)).
• If q = 0 and p = 0, then t = e0 + se5 , so H ⊆ CL (e0 + se5 ) = Ks (which satisfies
c−1 (Ks ) = 0). In particular, if dimK H = 6, then H = Ks .
Deduction of (i), (ii), (iii), and (iv). Statements (i), (ii), and (iii) follow immediately by combining
Cases r = 0, 1, 2 above (every restricted nilpotent subalgebra of dimension ≥ 5 either lies in L+ ,
or has r = 1, z = 0, or lies in some Ks , all of which satisfy c−1 = 0).
For (iv), suppose L = N + M with N, M nilpotent subalgebras over the algebraically closed field
K. Passing to restricted closures, assume N and M are restricted. Since e−1 ∈ N + M , without
loss of generality N contains an element with nonzero e−1 -coordinate. By (iii), dimK N ≤ 4. By (i)
and dimK L = 10, we must have dimK N = 4 and dimK M = 6, so L = N ⊕ M . By (ii), either
M = L+ or M = Kλ for some λ ∈ K. The case M = L+ is excluded by Theorem 4.1(c).


TWO-NILPOTENT DECOMPOSITIONS OF ZASSENHAUS 2-ENVELOPES

13

Finally, assume M = Kλ . Since N is restricted, dimK N = 4, and c−1 (N ) ̸= 0, Cases r = 0, 1, 2
force r(N ) = 2 and N ⊆ CL (t(p, 0, s)) for some p ∈ K× and s ∈ K (the subcase p = q = 0
is excluded since c−1 (Ks ) = 0). For t = t(p, 0, s) = e0 + pe1 + p2 e2 + se5 and any x ∈ CL (t),
extracting the e−1 - and e3 -coordinates of [t, x] = 0 gives (noting [e1 , e2 ] = 52 e3 = 0)
c−1 (x) = pδ1 (x),

c3 (x) = sδ1 (x).

On the other hand, every x ∈ Kλ = spanK {e0 + λe5 , e2 , e4 , e6 , d1 + λe3 , d2 + λe1 + λ2 e6 } satisfies
c−1 (x) = 0,

c3 (x) = λδ1 (x).

Define the nonzero linear functional ϕ : L → K (ϕ(e3 ) = 1) by
ϕ(x) := c3 (x) + λδ1 (x) +

s+λ
c−1 (x).
p

Then ϕ|Kλ = 0 and, for every x ∈ N ⊆ CL (t(p, 0, s)),

s+λ
pδ1 (x) = 0.
p
Hence N + Kλ ⊆ ker ϕ ⊊ L, contradicting L = N + Kλ .

ϕ(x) = sδ1 (x) + λδ1 (x) +

□

7. Independent Computer-Assisted Verification and Finite-Field Censuses
Although Theorem 6.3 already establishes non-decomposability of W1′ (3)[2] analytically over
every field of characteristic 2, we also perform exact zero-float computer-assisted checks and
finite-field censuses over F2 and F4 in scripts/verify zero float.py.
Completeness of Normalizer-Extension Enumeration. Every finite-dimensional nilpotent
Lie algebra H of dimension k+1 ≥ 2 possesses a k-dimensional ideal I ⊂ H (refine the lower central
series of H to a codimension-1 subspace containing [H, H]). Since I is a nilpotent subalgebra of
dimension k and H ⊆ NL (I) is spanned by I together with any vector representing the particular
1-dimensional subspace H/I ⊆ NL (I)/I, iterating over all k-dimensional nilpotent subalgebras
I ⊆ L, computing the exact normalizer NL (I) via Gaussian elimination over F2 , testing I + F2 v
for nilpotency across all nonzero cosets v̄ ∈ NL (I)/I, and deduplicating by canonical RREF
enumerates every (k + 1)-dimensional nilpotent subalgebra of L over F2 without heuristics or SAT
pivoting assumptions. In particular, finding zero nilpotent subalgebras of dimension 7 rules out
all dimensions k ≥ 7.
Direct-Complement Z3 Encoding. For a fixed 6-dimensional subalgebra B ⊆ L = W1′ (3)[2]
(in the ordered basis (e−1 , e0 , . . . , e6 , d1 , d2 )), we select 4 standard basis indices C = (c0 , c1 , c2 , c3 )
such that B ⊕ span{vc0 , . . . , vc3 } = L, and parameterize every direct complement A uniquely as
At = vct +

5
X

xt,m Bm

(0 ≤ t < 4).

m=0

This automatically guarantees dim A = 4 and A ∩ B = 0. Let ℓ0 , ℓ1 , ℓ2 , ℓ3 ∈ L∗ be the unique
linear functionals satisfying ℓt (B) = 0 and ℓt (vcs ) = δts (computed over F2 by inverting the 10 × 10
change-of-basis matrix [vc0 , vc1 , vc2 , vc3 , B0 , . . . , B5 ]; since B and vcs are defined over F2 , the same
functionals apply verbatim over F4 ). Over F2 , each xt,m is a Z3 Boolean (addition is XOR,
multiplication is AND). Over F4 = F2 [ω]/(ω 2 + ω + 1), each scalar is a pair (x0 , x1 ) of Z3 Booleans
encoding x0 + x1 ω, with multiplication (x0 , x1 )(y0 , y1 ) = (x0 y0 ⊕ x1 y1 , x0 y1 ⊕ x1 y0 ⊕ x1 y1 ). We
P
assert closure [Ai , Aj ] = 3t=0 ℓt ([Ai , Aj ])At for all 0 ≤ i < j < 4, and nilpotency γ4 (A) = 0
(vanishing of all length-4 brackets [Ai , [Aj , [Ak , Aℓ ]]] = 0, which is necessary and sufficient for any
4-dimensional Lie algebra since every 4-dimensional nilpotent Lie algebra has class at most 3). All
Z3 queries assert exact termination status in {sat, unsat} (zero unknown results), and the exact
Z3 version string and per-query statuses are recorded in data/verification results.json.
Theorem 7.1 (Computer-assisted F2 census and F4 complement checks for W1′ (3)[2] ). (Exact
zero-float normalizer-extension, canonical RREF, and Z3 SMT verification.) Let L = W1′ (3)[2]
(dim L = 10).
(a) Exhaustive census over F2 :


14

LLUIS ERIKSSON

(i) The exact counts of nilpotent subalgebras of L over F2 (computed by successive normalizer extensions and canonical RREF) are:
dim
1
2
3
4 5 6 7
all
1023 1835 691 135 33 3 0
with c−1 ̸= 0 512 1056 224
8 0 0 0
Hence there are no nilpotent subalgebras of dimension ≥ 7, and none of dimension 5
or 6 with nonzero e−1 -coordinate.
enumeration (with model completion=True in every blocking clause)
(ii) Canonical RREF
9
over all 6 pivot patterns in spanF2 {e0 , . . . , e6 , d1 , d2 } finds exactly 21 closed 6dimensional subalgebras avoiding e−1 , of which exactly 3 are nilpotent:
K0 = CL (e0 ) (cl = 4),

K1 = CL (e0 + e5 ) (cl = 4),

L+ = spanF2 {e1 , . . . , e6 } (cl = 3).

(iii) Z3 returns unsat for the existence of a 4-dimensional nilpotent direct complement to
each of K0 , K1 , L+ over F2 .
(b) Complement checks over F4 = F2 [ω]/(ω 2 + ω + 1): Z3 returns unsat for the existence of a
4-dimensional nilpotent direct complement to each of {K0 , K1 , L+ } over F4 .
Remark 7.2 (Consistency with Theorem 5.2 over F2 and F4 ). In pure Python (without Z3),
enumerating all 1023 nonzero vectors of W1′ (3)[2] over F2 yields exactly 16 = 24 toral elements and
exactly 2 (e0 and e0 + e5 ) with nilpotent centralizers, matching Theorem 5.2. By Theorem 5.2(a),
over F4 there are exactly 43 + 3 · 43 = 44 = 256 nonzero toral elements, of which exactly 4 (e0 + λe5 ,
λ ∈ F4 ) have nilpotent centralizers.
Table 1. Exact structural invariants of W1′ (n)[2] : all-n analytical formulas are given
by Theorems 2.2 and 4.1 (except cl(L+ ) = 2n − 3, which is verified computationally
here for n = 2, . . . , 6).
n dim W1′ (n) dim L dim L0 cl(L0 ) dim L+ cl(L+ ) rank ωn
2
3
4
5
6

3
7
15
31
63

5
10
19
36
69

3
6
11
20
37

2
4
8
16
32

2
6
14
30
62

1
3
5
7
9

4
6
10
18
34

8. Conclusion
We have resolved Zusmanovich’s 2016 question (Section 2, Question 3 of [7]) negatively at the first
case beyond Petravchuk’s 5-dimensional n = 2 counterexample, proving purely analytically over
every field K of characteristic 2 that W1′ (3)[2] (dimK = 10) admits no decomposition N +M into the
sum of two nilpotent subalgebras (Theorem 6.3). In addition, over every field K of characteristic 2,
we recorded the coordinate realization and [2]-map of W1′ (n)[2] for all n ≥ 2 (Theorem 2.2), proved
that W1′ (n) itself never decomposes as N + M for any n ≥ 2 (Theorem 3.1), proved via the adapted
e λ that every Cartan subalgebra Kλ = CL (e0 + λe2n −3 ) ∼
alternating form ω
= L0 admits no abelian
complement for all n ≥ 3 (Theorem 4.1(b)), proved via an adjoint-eigenvalue argument that
L+ admits no direct nilpotent complement for all n ≥ 2 (Theorem 4.1(c)), and gave an explicit
coordinate exhaustion of toral elements and nilpotent toral centralizers of W1′ (3)[2] (Theorem 5.2).
Our exact normalizer-extension census, canonical RREF enumeration, and Z3 complement checks
independently confirm the n = 3 bounds over F2 and the complement exclusions over F4 . The
general question of whether W1′ (n)[2] ̸= N + M holds for all n ≥ 4 remains open.


TWO-NILPOTENT DECOMPOSITIONS OF ZASSENHAUS 2-ENVELOPES

15

Appendix A. Verification Architecture and Lean 4.36.0 Audit
All computational artifacts are archived in the accompanying MIT repository with LF line
endings and SHA-256 checksums in SHA256SUMS (which verify artifact integrity relative to the
reference digest).
A.1. Exact Zero-Float Python, SymPy, and Z3 Verification.
• scripts/verify zero float.py and src/zassenhaus char2.py: both pass an AST
check returning (0, 0, 0) for float() calls, float literals, and listed math floating-point
attributes (this check does not formally certify third-party dependencies). The script
verifies Theorem 2.2 against operator commutators and squares on O(1; n) (n = 2, . . . , 5)
and Jacobi on all basis triples (n = 2, 3, 4); Theorem 3.1 shift relations (n = 2, . . . , 5) and
the F2 census of W1′ (2)[2] (Proposition 4.3); Theorem 4.1 ranks, corrected radical ker(ωn ),
e λ , and symbolic Kλ ∼
dim πVn (Kλ ), ω
= L0 over F2 [λ] (n = 3, 4, 5); Theorem 5.2 symbolically over F2 [a, c1 , c3 , c5 ]; the key symbolic identities of Theorem 6.3 (CW (t) abelian,
[t(p, 0, s), x]e−1 ,e3 , Kλ equations, and c−1 (h[2] ) = 0, c0 (h[2] ) = 1); and the normalizerextension census, canonical RREF enumeration, and Z3 direct-complement checks of Theorem 7.1 (writing exact Z3 version and statuses to data/verification results.json).
• tests/test zassenhaus.py: pytest -W error -v unit tests covering bitwise binomial
identities, [2]-map axioms, Petravchuk’s n = 2 decomposition, the three 6-dimensional
nilpotent subalgebras at n = 3, and JSON certificate consistency.
• scripts/check tex parity.py: parses Table 1 and Proposition 4.3 directly from
paper/main.tex and verifies parity with data/verification results.json, plus checks
formatting constraints.
A.2. Numerical Consistency Check (Separate Category). The script scripts/hp check.py
evaluates dimension, rank, and isotropic-ceiling arithmetic identities at 50 decimal digits of precision
using mpmath against data/verification results.json. It is purely a numerical consistency
check and is separate from the exact algebraic computations above.
A.3. Pure-Init Lean 4.36.0 Formalization and Axiom Summary. The directory lean/
contains a Pure-Init Lean 4.36.0 project (zero Mathlib, zero sorry, zero native decide, built with
warningAsError = true and re-checked via lake env leanchecker --fresh ZassenhausChar2).
Precisely:
• Formalized in Lean: All-n parity lemmas for the bitwise function binomMod2 (defined
directly as if Nat.ble k n && (n &&& k == k) then 1 else 0; equivalence with ordinary Nat.choose n k % 2 is not formalized in Lean), dimension/rank/isotropic inequalities, abstract Char2Ring identities (Branch 1 torality, x3 + c41 x + c23 and domain
nilpotency criterion, Branch 2 x3 + 1 and tr(M33 ) = 1), and concrete F2 kernel-reduced
(decide) certificates for W1′ (2)[2] and W1′ (3)[2] (including K0 , K1 ∼
= K0 , L+ brackets, ω3 ,
and Branch 2 F2 eigenvector checks).
• Not formalized in Lean: Equivalence of binomMod2 with ordinary binomial coefficients,
the general-n realization and Jacobi identity (Theorem 2.2), Theorems 3.1, 4.1(b)-(c) in
general n, 6.3, the symbolic Branch 2 eigenvector identity over an arbitrary Char2Ring,
and the Z3 SMT runs of Theorem 7.1.
All 60 declarations audited in lean/AuditAxioms.lean are free of sorryAx,
Lean.ofReduceBool, and Lean.trustCompiler:
• No axioms (15): rank gap sharp n2, iso ceiling sharp n2, Char2Ring.zero add,
Char2Ring.zero mul, Char2Ring.one mul, Char2Ring.right distrib, Char2Ring.sq add,
Char2Ring.add eq zero iff, Char2Ring.branch1 charpoly eq,
Char2Ring.branch2 charpoly eq, branch2 eig x5 eq one, branch2 a1 all F2 toral,
branch2 t1 centralizes u06 F2, branch2 t1 centralizes eig F2, branch2 eigenvector F2.
• Axioms {propext} (30): binom mod2 gt, two pow split,
Char2Ring.branch1 nilp iff domain, Char2Ring.branch2 tr M3 eq one, w1p2 env jacobi,
petravchuk n abelian, petravchuk n1 toral, petravchuk n2 toral, petravchuk m br12,
petravchuk m br23, petravchuk m br13, petravchuk m class2, petravchuk spans e m1,


16

LLUIS ERIKSSON

petravchuk spans e 1, w1p3 env antisym, w1p3 env diag zero, w1p3 e0 toral,
w1p3 e0 plus e5 toral, w1p3 e6 not in derived, w1p3 d1 not in derived,
w1p3 d2 not in derived, w1p3 omega formula, w1p3 K0 centralizes e0,
w1p3 K0 exact class4, w1p3 K1 centralizes t, w1p3 K1 iso K0 brackets,
w1p3 Lp exact brackets, v10 ext, branch1 is toral, v10 eq f2 iff.
• Axioms {propext, Quot.sound} (12): binom mod2 zero right, binom mod2 self,
exists testBit true, two pow le of testBit true, testBit two pow sub one pure,
binom pow2 sub2 even, dim env eq, dim L0 eq, dim Lp eq, rank gap gt two,
iso ceiling gt two, omega rank even.
• Axioms {propext, Classical.choice, Quot.sound} (3): binom even odd eq zero,
binom pow2 eq zero, binom pow2 sub2 odd.

References
[1] A. Krutov and A. Lebedev, On gradings modulo 2 of simple Lie algebras in characteristic 2, SIGMA Symmetry
Integrability Geom. Methods Appl. 14 (2018), Paper 130, 27 pp.; arXiv:1711.00638.
[2] B. Lancellotti and T. Weigel, The projective indecomposable modules for the restricted Zassenhaus algebras in
characteristic 2, Arch. Math. (Basel) 104 (2015), no. 4, 333-340; arXiv:1409.4310.
[3] V. V. Panyukov, On the solubility of Lie algebras of positive characteristic, Uspekhi Mat. Nauk 45 (1990), no. 4,
163-164 (Russian); English transl. Russian Math. Surveys 45 (1990), no. 4, 181-182.
[4] A. P. Petravchuk, Lie algebras which can be decomposed into the sum of an abelian subalgebra and a nilpotent
subalgebra, Ukrain. Mat. Zh. 40 (1988), 385-388 (Russian); English transl. Ukrainian Math. J. 40 (1988),
331-334.
[5] H. Strade, Simple Lie Algebras over Fields of Positive Characteristic. Vol. I. Structure Theory, De Gruyter
Expositions in Mathematics 38, Berlin, 2004.
[6] P. Zusmanovich, A Lie algebra that can be written as a sum of two nilpotent subalgebras, is solvable, Mat.
Zametki 50 (1991), no. 3, 38-43 (Russian); revised English version arXiv:0911.5418v2 (2015).
[7] P. Zusmanovich, Lie algebras and around: selected questions, Mat. Zh. (Almaty) 16 (2016), no. 2, 231-245;
arXiv:1608.05863.
