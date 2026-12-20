# Exact Controlled-Gate Clifford Hierarchy Bounds, Universal Dyadic Commutator Collapse, and Exponential Divided-Power Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-62BMRFK72V98AAQG/](https://airr.science/papers/ARR-2026-62BMRFK72V98AAQG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-62BMRFK72V98AAQG/ARR-2026-62BMRFK72V98AAQG-v1.pdf](https://airr.science/papers/ARR-2026-62BMRFK72V98AAQG/ARR-2026-62BMRFK72V98AAQG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-62BMRFK72V98AAQG` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, polymathc114
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202662bmrfk72v98aaqg.v1](https://n2t.net/ark:/77985/a1arr202662bmrfk72v98aaqg.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Controlled-Gate Clifford Hierarchy Bounds, Universal Dyadic Commutator Collapse, and Exponential Divided-Power Separation. AIRR.SCIENCE, ARR-2026-62BMRFK72V98AAQG (v1). https://airr.science/papers/ARR-2026-62BMRFK72V98AAQG/

```bibtex
@article{arr_2026_62bmrfk72v98aaqg,
  author  = {Lluis Eriksson},
  title   = {{Exact Controlled-Gate Clifford Hierarchy Bounds, Universal Dyadic Commutator Collapse, and Exponential Divided-Power Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-62BMRFK72V98AAQG (v1)},
  url     = {https://airr.science/papers/ARR-2026-62BMRFK72V98AAQG/},
}
```

## Abstract

We establish four unconditional structural results addressing the controlled-gate problem in the qubit Clifford hierarchy (Open Problem~1 of Xu and Wang, 2026): given an n-qubit unitary U _k(n) of exact Pauli periodicity m(U):= \t 0: U^2^t _n\, what is the supremum Clifford-hierarchy level L(n,k,m) attainable by the controlled unitary CU = |0 0| I + |1 1| U when CU _ (n+1)? First, we prove a universal dyadic commutator collapse theorem: for every n 1, every k 2, every U _k(n), and every Pauli P _n, the commutator V_P:= P^-1 U P U^ _k-1(n) satisfies V_P^2^k-2 _n (that is, m(V_P) k - 2 independently of n and m(U)), and this bound is sharp for every k 2 already on n = 1 qubit. Second, combining commutator collapse with an exact block-monomial wreath-product analysis of U(2^n) _2 U(2^n+1) and Pauli-surjective subgroup invariance, we prove that for every n 1 and every U _3(n) with U^2 _n (m(U) 1), the controlled gate unconditionally satisfies CU _4(n+1) with no semi-Clifford or permutation restriction; moreover, every strict level-3 gate U _3(n) _2(n) with U^2 _n achieves exact level _n+1(CU) = 4. Thus L(n,3,1) = 4 for every n 1 (alongside L(n,k,0) = 2), providing an exact all-n evaluation of L(n,k,m) at the smallest nontrivial higher-level case (k,m) = (3,1) and settling hierarchy-membership sufficiency there. Third, we prove by well-founded induction that every strictly triangular Boolean permutation V _N lies in _(N^2 + 3N - 2)/2(N) _ (N). This unconditionally places the controlled He-Robitaille-Tan gates CU_k (up to a qubit permutation) inside _2^k _ (2^k) for all k 3 and implies _2^k(CU_k) k + 2. Fourth, we develop an exact _2 divided-power calculus for monomial descending commutative associative alternating _2-algebras (V,). Defining the _3(N) staircase permutation _ (a):= _d 1 _d(a) (He, Robitaille, and Tan, Theorem~4.2), we prove that its inverse is the quadra

## Full Text

AIRR.SCIENCE · ARR-2026-62BMRFK72V98AAQG v1 [Mathematics] 19 Dec 2026

Exact Controlled-Gate Clifford Hierarchy Bounds, Universal Dyadic
Commutator Collapse, and Exponential Divided-Power Separation
Lluis Eriksson
December 2026
Abstract
We establish four unconditional structural results addressing the controlled-gate problem
in the qubit Clifford hierarchy (Open Problem 1 of Xu and Wang, 2026): given an n-qubit
t
unitary U ∈ Ck (n) of exact Pauli periodicity m(U ) := min{t ≥ 0 : U 2 ∈ Pn }, what is
the supremum Clifford-hierarchy level L(n, k, m) attainable by the controlled unitary CU =
|0⟩⟨0| ⊗ I + |1⟩⟨1| ⊗ U when CU ∈ C∞ (n + 1)?
First, we prove a universal dyadic commutator collapse theorem: for every n ≥ 1, every
k ≥ 2, every U ∈ Ck (n), and every Pauli P ∈ Pn , the commutator VP := P −1 U P U † ∈ Ck−1 (n)
k−2
satisfies VP2
∈ Pn (that is, m(VP ) ≤ k − 2 independently of n and m(U )), and this bound is
sharp for every k ≥ 2 already on n = 1 qubit.
Second, combining commutator collapse with an exact block-monomial wreath-product
analysis of U (2n ) ≀ Z2 ⊂ U (2n+1 ) and Pauli-surjective subgroup invariance, we prove that for
every n ≥ 1 and every U ∈ C3 (n) with U 2 ∈ Pn (m(U ) ≤ 1), the controlled gate unconditionally
satisfies CU ∈ C4 (n + 1) with no semi-Clifford or permutation restriction; moreover, every
strict level-3 gate U ∈ C3 (n) \ C2 (n) with U 2 ∈ Pn achieves exact level ℓn+1 (CU ) = 4. Thus
L(n, 3, 1) = 4 for every n ≥ 1 (alongside L(n, k, 0) = 2), providing an exact all-n evaluation of
L(n, k, m) at the smallest nontrivial higher-level case (k, m) = (3, 1) and settling hierarchymembership sufficiency there.
Third, we prove by well-founded induction that every strictly triangular Boolean permutation
V ∈ TN lies in C(N 2 +3N −2)/2 (N ) ⊂ C∞ (N ). This unconditionally places the controlled HeRobitaille-Tan gates CUk (up to a qubit permutation) inside T2k ⊂ C∞ (2k ) for all k ≥ 3 and
implies ℓ2k (CUk ) ≥ k + 2.
Fourth, we develop an exact F2 divided-power calculus for monomial descending commutative associative
alternating F2 -algebras (V, ⋆). Defining the C3 (N ) staircase permutation
P
π⋆ (a) := d≥1 γd (a) (He, Robitaille, and Tan, Theorem 4.2), we prove that its inverse is the
quadratic map ϕ(a) = a + γ2 (a) (extending their Lemma 5.7 P
for the high-degree family Uk
to all monomial descending algebras), and that ϕr (a) = a + d≥2 cr,d γd (a) with universal
Lucas-Kummer coefficients cr,d ∈ F2 . We prove unconditionally that cr,2r = 1 and cr,d = 0
for all d > 2r , so every order threshold Dt := min{d ≥ 2 : c2t ,d = 1} is finite and satisfies
t
2t + 1 ≤ Dt ≤ 22 , alongside the doubling recurrence Dt+1 ≥ 2Dt − 1 (and Dt+1 ≥ 2Dt
when Dt is not a power of 2). These thresholds sharply cap the algebraic degree of every
monomial descending C3 permutation of periodicity ≤ t at Dt − 1 and evaluate exactly to
D0 = 2, D1 = 3, D2 = 6, D3 = 14, D4 = 59, D5 = 507, and D6 = 8174. Consequently,
supn≥1 L(n, 3, m) ≥ Dm + 1 ≥ 2m + 2 unconditionally for every m ≥ 1 (and ≥ 8173 · 2m−6 + 2
for every m ≥ 6), establishing an exponential separation in the periodicity parameter m over
controlled Clifford targets (supn L(n, 2, m) = m + 2) for all m ≥ 2, while our lower bound
k + 2 = log2 (n + 1) + 2 scales logarithmically in qubit count n (with the true level ℓ2k (CUk )
currently bounded between k + 2 and (4k + 3 · 2k − 2)/2); finiteness of L(n, 3, m) for m ≥ 2
and the value of L(n, k, 1) for k ≥ 4 remain open.
In pure-Init Lean 4.36.0 (zero Mathlib, zero classical choice), we formalize the abstract
Pauli-group-system framework, a concrete 256-element subgroup G256 ⊂ U (2) instantiating
Theorem 2 at U = e−iπ/8 XT , Pauli-surjective subgroup invariance, the upper-bound half of
Theorem 1, the full upper bound and constructive rigidity lower bound of Theorem 2, the
top-degree finiteness theorem cr,2r = 1 for the Lucas-Kummer recurrence, direct minimum
verification at D1 = 3 and D2 = 6 plus sparse-recurrence equivalence up to r ≤ 4, the arithmetic

1


recurrence and degree-shift inequalities, the triangular sum formula, and kernel evaluation
of the sparse recurrence at r ∈ {2, 4, 8, 16}. The general complex-matrix instantiation to
U (2n ), Theorem 1 sharpness, Theorem 3’s Boolean-polynomial induction, and the F2 -algebra
derivation connecting ϕr and m(Uk ) to the recurrence are proved analytically in the text and
cross-checked by a zero-float cyclotomic and F2 certificate suite.

1

Introduction and Main Results

The qubit Clifford hierarchy, introduced by Gottesman and Chuang [5], organizes fault-tolerant
quantum gates into a nested sequence Pn = C1 (n) ⊂ C2 (n) ⊂ C3 (n) ⊂ · · · ⊂ U (2n ) defined
inductively from the exact-phase n-qubit Pauli group Pn := {±1, ±i} · {I, X, Y, Z}⊗n by
Ck+1 (n) := U ∈ U (2n ) : ∀P ∈ Pn , U P U † ∈ Ck (n)

C1 (n) := Pn ,


(k ≥ 1),

(1)

with C∞ (n) := k≥1 Ck (n). For U ∈ C∞ (n), its exact hierarchy level is ℓn (U ) := min{k ≥ 1 :
U ∈ Ck (n)}. While C1 (n) and C2 (n) (the Clifford group) are groups, the sets Ck (n) for k ≥ 3
fail to be groups [9], and structural properties of C3 (n) have been clarified through diagonal
classifications [3], semi-Clifford structure [9, 2, 4], and permutation-gate constructions whose
inverses escape arbitrarily high hierarchy levels [6].
Coherent control maps any U ∈ U (2n ) to the (n + 1)-qubit unitary
S

CU := |0⟩⟨0| ⊗ In + |1⟩⟨1| ⊗ U ∈ U (2n+1 ).

(2)

Two fundamental questions govern controlled unitaries in the hierarchy: when does CU belong
to C∞ (n + 1), and when it does, what is its exact level ℓn+1 (CU )? Anderson and Weippert [1,
Corollary 2.4.1] (restated as [8, Theorem 1]) proved the necessary condition that if CU ∈ C∞ (n+1),
m
then U ∈ C∞ (n) and U 2 ∈ Pn for some finite m ≥ 0. For Clifford targets (k = 2), Surti,
Daguerre, and Kim [7, Lemma 1] (restated as [8, Theorem 2]) established the level-3 equivalence
CU ∈ C3 (n + 1) ⇐⇒ U 2 ∈ Pn , and Xu and Wang [8, Theorem 3] refined the necessary condition
and generalized this equivalence to a sharp controlled-jump criterion: every Pauli-periodic Clifford
U ∈ C2 (n) of periodicity m ≥ 1 satisfies ℓn+1 (CU ) = m + 2, with m bounded logarithmically in
n [8, Theorem 4].
In Section 5 of [8], Xu and Wang formulated Open Problem 1: among all U ∈ Ck (n) with Pauli
m
periodicity m (U 2 ∈ Pn ), what is the highest level of the Clifford hierarchy that CU can reach?
To make this extremal quantity precise, define the exact Pauli periodicity
t

m(U ) := min t ∈ N : U 2 ∈ Pn ∈ N ∪ {∞},


(3)

where Pn = {±1, ±i} · {I, X, Y, Z}⊗n , and set
L(n, k, m) := sup ℓn+1 (CU ) : U ∈ Ck (n), m(U ) = m, CU ∈ C∞ (n + 1) ∈ N ∪ {∞}


(4)

whenever the feasible set is nonempty.
Remark 1 (Exact-phase versus projective periodicity). At k = 1, every U ∈ C1 (n) = Pn already
carries a phase in {±1, ±i}, so exact and projective Pauli periodicity coincide (m(U ) = 0). Starting
m
at k = 2, however, requiring exact-phase membership U 2 ∈ Pn in (3) (rather than projective
m
membership U 2 ∈ eiθ Pn with arbitrary dyadic eiθ ) is essential for L(n, k, m) to be finite even
s
at projective periodicity mproj = 0. Indeed, for every s ≥ 2, the scalar gate Us := eiπ/2 In lies in
s
C2 (n) and satisfies Us ∈ eiθ Pn , yet CUs = diag(1, eiπ/2 ) ⊗ In has exact hierarchy level s + 1, which
m
m
is unbounded in s. Whenever U 2 = eiϕ Q0 with Q0 ∈ Pn , the rephased gate Ũ := e−iϕ/2 U
m
m
normalizes Ũ 2 = Q0 ∈ Pn while factoring CU = (diag(1, eiϕ/2 ) ⊗ In ) C Ũ . Throughout this
m
paper we use exact-phase membership U 2 ∈ Pn , matching Open Problem 1 of [8].

2


Prior to this work, Xu and Wang’s Theorem 3 gave L(n, 2, m) = m + 2 (for sufficiently large n
per Theorem 4 of [8]), while controlled diagonal gate levels follow from [3] and the discussion of
Open Problem 1 in [8] noted the single-qubit diagonal lower bound L(n, k, k − 1) ≥ k + 1 witnessed
k−1
by Z 1/2
∈ Ck (1) (in particular L(n, 3, 2) ≥ 4 via CT ∈ C4 (2)); however, no upper bound and
no exact evaluation of the supremum L(n, k, m) over general unitaries were known for any k ≥ 3
and m ≥ 1. Moreover, for the He-Robitaille-Tan permutation family Uk ∈ C3 (2k − 1) satisfying
Uk† ∈
/ Ck (2k − 1) [6], neither [6] nor [8] determines whether the controlled gate CUk belongs to
C∞ (2k ) or what exact Pauli periodicity m(Uk ) it possesses.
We make four unconditional contributions to this program, while leaving finiteness and upper
bounds for L(n, 3, m) at m ≥ 2 and the value of L(n, k, 1) for k ≥ 4 open.
Theorem 1 (Universal Dyadic Commutator Collapse). For every n ≥ 1, every k ≥ 2, every
U ∈ Ck (n), and every P ∈ Pn , the commutator
VP := P −1 U P U † ∈ Ck−1 (n)
k−2

satisfies VP2
∈ Pn (exact Pauli phase ∈ {±1, ±i}), i.e., m(VP ) ≤ k − 2 universally, independent
of n and of m(U ). Furthermore, this bound is sharp for every k ≥ 2 on n = 1 qubit: the unitary
k
k−1
(1)
(1)
Uk := e−iπ/2 XZ 1/2
∈ Ck (1) \ Ck−1 (1) has (Uk )2 = I and m(VX ) = k − 2.
Theorem 2 (Exact Determination and Rigidity at (k, m) = (3, 1)). For every n ≥ 1 and every
U ∈ C3 (n) with U 2 ∈ Pn (exact Pauli phase, so m(U ) ≤ 1), the controlled gate unconditionally
satisfies CU ∈ C4 (n + 1). Moreover, for every strict level-3 unitary U ∈ C3 (n) \ C2 (n) with U 2 ∈ Pn ,
its controlled gate has exact level ℓn+1 (CU ) = 4. Consequently,
L(n, 3, 1) = 4

and

L(n, k, 0) = 2

for all n ≥ 1, k ≥ 1,

with L(n, 3, 1) = 4 attained already at n = 1 by U = e−iπ/8 XT .
Theorem 2 requires no semi-Clifford, diagonal, or permutation hypothesis on U ; it also settles
the sufficiency question associated with Anderson and Weippert [1] affirmatively at (k, m) = (3, 1)
(every U ∈ C3 (n) with U 2 ∈ Pn yields CU ∈ C∞ (n + 1)).
Theorem 3 (Strictly Triangular Membership and Controlled HRT Gates). Let TN ⊂ U (2N ) be
the group of strictly triangular computational-basis permutations V |x⟩ = |f (x)⟩ on FN
2 , defined by
f1 (x) = x1 and fi (x) = xi ⊕ gi (x1 , . . . , xi−1 ) for 2 ≤ i ≤ N . Every V ∈ TN satisfies
V ∈ C(N 2 +3N −2)/2 (N ) ⊂ C∞ (N ).
In particular, for every k ≥ 3, up to a qubit permutation placing the control qubit first and
ordering target qubits by subset cardinality, the controlled He-Robitaille-Tan gate CUk belongs to
T2k ⊂ C∞ (2k ) unconditionally and satisfies ℓ2k (CUk ) ≥ k + 2.
Theorem 4 (Exact F2 Divided-Power Periodicity, Monomial Extremality, and Periodicity Separation). Let (V, ⋆) be a finite-dimensional commutative, associative, alternating (x⋆x = 0) F2 -algebra
equipped with a descending monomial basis {e1 , . . . , eN } (meaning ei ⋆ ej ∈ {0, e1 , . . . , eN } and
every nonzero ei ⋆ ej = er satisfies r > max(i, j)). Define the divided-power operators γd : V → V
for d ≥ 1 by γ1 (a) := a and
γd (a) :=

X

ai1 · · · aid (ei1 ⋆ · · · ⋆ eid )

(d ≥ 2),

1≤i1 <···<id ≤N

and let π⋆ (a) := N
d=1 γd (a) be the associated staircase permutation (which lies in C3 (N ) by [6,
Theorem 4.2]) and ϕ(a) := a + γ2 (a). Then:
P

3


(i) Inverse identity and universal Lucas-Kummer expansion. We have ϕ = π⋆−1 (extending [6, Lemma 5.7] from Ak to every monomial descending algebra), and for every r ≥ 1 and
every a ∈ V ,
X
ϕr (a) = a +
cr,d γd (a),
d≥2

where the universal coefficients cr,d ∈ F2 depend only on (r, d) (independent of (V, ⋆) and a)
and satisfy cr,1 = 1 for all r ≥ 0, c1,d = 1[d = 2] for d ≥ 2, and
cr+1,d ≡ cr,d +

cr,i cr,j + 1 d = 2s+1 for some s ≥ 0 cr,d/2

X


(mod 2),

(5)

1≤i<j
i+j=d, (i&j)=0

where (i & j) denotes bitwise conjunction.
(ii) Finiteness, doubling recurrence, and monomial extremality. For every r ≥ 0,
cr,2r = 1 and cr,d = 0 for all d > 2r . In particular, for every t ≥ 0, the threshold Dt :=
t
min{d ≥ 2 : c2t ,d = 1} is finite and satisfies 2t + 1 ≤ Dt ≤ 22 , with D0 = 2 and
Dt+1 ≥ 2Dt − 1,

with Dt+1 ≥ 2Dt whenever Dt is not a power of 2.

(6)

Every monomial descending staircase permutation π⋆ with m(π⋆ ) ≤ t satisfies deg(π⋆ ) ≤ Dt −1,
and the Ak staircase gate UDt −1 (which is the He-Robitaille-Tan gate for t ≥ 2, and the
same Ak construction at k = 1, 2 for t = 0, 1) attains equality with exact Pauli periodicity
m(UDt −1 ) = t.
(iii) Certified thresholds and all-m exponential separation. The exact initial thresholds are
D0 = 2,

D1 = 3,

D2 = 6,

D3 = 14,

D4 = 59,

D5 = 507,

D6 = 8174.

Consequently, unconditionally for every m ≥ 1,
sup L(n, 3, m) ≥ Dm + 1 ≥ 2m + 2,
n≥1

with explicit finite-qubit witnesses L(31, 3, 2) ≥ 7 (U5 ), L(8191, 3, 3) ≥ 15 (U13 ), L(258 −
1, 3, 4) ≥ 60 (U58 ), L(2506 − 1, 3, 5) ≥ 508 (U506 ), L(28173 − 1, 3, 6) ≥ 8175 (U8173 ), and
supn≥1 L(n, 3, m) ≥ 8173 · 2m−6 + 2 for every m ≥ 6. Thus, as a function of the periodicity
parameter m, controlled C3 targets separate exponentially from controlled Clifford targets
(supn≥1 L(n, 2, m) = m + 2) at every m ≥ 2.
The monomial-basis hypothesis in Theorem 4(i) cannot be dropped: in Section 5 (Example 1)
we construct an explicit 7-dimensional associative, commutative, alternating, strictly descending
F2 -subalgebra W7 ⊂ A4 in a non-monomial basis where γ2 (e1 ⋆ e2 ) = e7 ̸= 0, breaking the squaring
law (13) and the universal expansion of Theorem 4(i).

2

Abstract Pauli Group Systems and Theorem 1

Because the proofs of Theorems 1 and 2 rely only on group-theoretic properties of the Pauli group
inside U (2n ) and never depend on the ambient dimension 2n , we formulate them over an abstract
Pauli group system, matching our Lean 4 formalization directly.
Definition 1 (Pauli group system). A Pauli group system (G, P, −1) consists of a group G, a
central element −1 ∈ G satisfying (−1)2 = 1, and a subgroup P ≤ G containing −1 such that for
all p, q ∈ P:
(a) p2 ∈ {1, −1}, and
4


(b) pq ∈ {qp, (−1)qp}.
Write S := {1, −1} ≤ Z(G) ∩ P for the sign subgroup and conju (g) := ugu−1 . Define C1 (G) := P
and Ck+1 (G) := {u ∈ G : ∀p ∈ P, conju (p) ∈ Ck (G)} for k ≥ 1.
For every n ≥ 1, the triple (U (2n ), Pn , −In ) is a Pauli group system. Elementary induction
yields the standard closure facts (formalized in CliffordJump.Hierarchy): Ck (G) ⊆ Ck+1 (G)
for k ≥ 1; C2 (G) is closed under multiplication; and for every k ≥ 1, Ck (G) is closed under left
and right multiplication by P (more generally, for k ≥ 2, under right multiplication by C2 (G),
and under left multiplication by any c ∈ C2 (G) with c−1 ∈ C2 (G)). We also record the exact
subgroup-transfer property needed to pass between U (2n ) ≀ Z2 and U (2n+1 ).
Lemma 1 (Pauli-surjective subgroup invariance). Let (G, PG , −1G ) and (H, PH , −1H ) be Pauli
group systems, and let ι : G → H be a group homomorphism that preserves and reflects Paulis
(ι(g) ∈ PH ⇐⇒ g ∈ PG ) and surjects onto PH (ι(PG ) = PH ). Then for every k ≥ 1 and every
u ∈ G,
u ∈ Ck (G) ⇐⇒ ι(u) ∈ Ck (H).
Proof. We induct on k ≥ 1. The base case k = 1 is the assumption ι(u) ∈ PH ⇐⇒ u ∈ PG . For
k → k + 1, because ι is a homomorphism, ι(conju (p)) = conjι(u) (ι(p)). If u ∈ Ck+1 (G) and q ∈ PH ,
surjectivity gives p ∈ PG with ι(p) = q, so conju (p) ∈ Ck (G) and the inductive hypothesis gives
conjι(u) (q) = ι(conju (p)) ∈ Ck (H). Conversely, if ι(u) ∈ Ck+1 (H) and p ∈ PG , then ι(p) ∈ PH , so
ι(conju (p)) = conjι(u) (ι(p)) ∈ Ck (H) and the inductive hypothesis gives conju (p) ∈ Ck (G).
Proof of Theorem 1. We first prove by induction on j ≥ 0 that for any Pauli group system
j
(G, P, −1), whenever p ∈ P, w ∈ Cj+1 (G), and w2 ∈ S, we have (pw)2 ∈ P.
For j = 0, w ∈ C1 (G) = P, so (pw)1 = pw ∈ P since P is a subgroup.
For the inductive step j → j + 1, suppose p ∈ P, w ∈ Cj+2 (G), and w2 = s ∈ S. Since s ∈ S
is central with s2 = 1, multiplying w2 = s by sw−1 yields w = sw−1 . Therefore
(pw)2 = pwpw = pwp(sw−1 ) = (sp)(wpw−1 ) = p′ w′ ,
where p′ := sp ∈ P (since s ∈ S ⊂ P) and w′ := conjw (p) ∈ Cj+1 (G) (since w ∈ Cj+2 (G) and
p ∈ P). Moreover, (w′ )2 = conjw (p2 ) = p2 ∈ S because p2 ∈ S ≤ Z(G). By the inductive
hypothesis applied to (p′ , w′ ),
j+1

(pw)2

= (pw)2

2 j

j

= (p′ w′ )2 ∈ P.

Now let k ≥ 2, u ∈ Ck (G), and p ∈ P. Set w := conju (p) ∈ Ck−1 (G). Then w
p2 ∈ S. Applying the inductive claim with j = k − 2 to the pair (p−1 , w) gives
k−2

Vp2

k−2

= (p−1 w)2

2 = conj (p2 ) =
u

∈ P,

proving m(Vp ) ≤ k − 2 for every n ≥ 1 and every k ≥ 2.
k−1
k−1
For sharpness on n = 1 for every k ≥ 2, let ω := eiπ/2 , Z 1/2
:= diag(1, ω), and
k
k−1
(1)
−iπ/2
1/2
Uk := e
XZ
. Direct multiplication gives
k−1

(1)

(Uk )2 = e−iπ/2
(1)

k−1

(Xdiag(1, ω)X)diag(1, ω) = ω −1 diag(ω, ω) = I1 ,
k−1

k−1

k−1

k−1

k−2

so m(Uk ) = 1. Since Z 1/2 ZZ −1/2
= Z and Z 1/2 XZ −1/2
= e−iπ/2 Z 1/2 X (with
Y = iXZ handled by right Pauli closure), induction on k ≥ 2 from Z 1/2 = S ∈ C2 (1) \ P1 gives
k−1
Z 1/2
∈ Ck (1) \ Ck−1 (1) (cf. [3, 4]); because left multiplication by the Pauli X preserves Cr (1)
(1)
for every r ≥ 1, we have Uk ∈ Ck (1) \ Ck−1 (1). Computing the X-commutator gives
(1)

(1)

Uk X(Uk )† = Xdiag(1, ω)Xdiag(1, ω −1 )X = diag(ω, ω −1 )X,
5


and hence

(1)

(1)

k−1

VX = X Uk X(Uk )† = diag(ω −1 , ω) = e−iπ/2


k−2

Z 1/2

.

2k−2

Raising to the 2k−2 -th power gives VX
= diag(e−iπ/2 , eiπ/2 ) = −iZ ∈ P1 . For k = 2, VX =
k−3
−iZ ∈ P1 so m(VX ) = 0 = k − 2; for k ≥ 3, VX2
= diag(e−iπ/4 , eiπ/4 ), whose diagonal entries
k−3
have ratio i ∈
/ {1, −1}, so VX2
∈
/ P1 and therefore m(VX ) = k − 2 exactly.

3

The Wreath Product G ≀ Z2 and Exact Rigidity at (k, m) = (3, 1)

To prove Theorem 2 uniformly for all n ≥ 1, observe that the controlled unitary CU and the entire
(n + 1)-qubit Pauli group Pn+1 live inside the block-monomial wreath product G ≀ Z2 ⊂ U (2n+1 )
of elements
(f ; b0 , b1 ) ←→ |0⟩⟨0| ⊗ b0 + |1⟩⟨1| ⊗ b1 (X f ⊗ In ),


f ∈ {0, 1}, b0 , b1 ∈ G.

Multiplication and inversion in G ≀ Z2 are given by
(0; a0 , a1 )(g; b0 , b1 ) = (g; a0 b0 , a1 b1 ),

(1; a0 , a1 )(g; b0 , b1 ) = (1 − g; a0 b1 , a1 b0 ),

−1
(0; a0 , a1 )−1 = (0; a−1
0 , a1 ),

−1
(1; a0 , a1 )−1 = (1; a−1
1 , a0 ).

The (n + 1)-qubit Pauli subgroup Pctrl ≤ G ≀ Z2 consists precisely of elements (f ; p, sp) with
f ∈ {0, 1}, p ∈ P, and s ∈ S = {1, −1}, and (G ≀ Z2 , Pctrl , (0; −1, −1)) is itself a Pauli group
system. The controlled gate is ctrl(u) := (0; 1, u).
For G = U (2n ), the natural inclusion ι : U (2n ) ≀ Z2 ,→ U (2n+1 ) is an injective group homomorphism mapping Pctrl bijectively onto Pn+1 (since every (n + 1)-qubit Pauli has the block-monomial
form (Z a X f ) ⊗ P = (f ; P, (−1)a P )). By Lemma 1, for every k ≥ 1,
Ck (U (2n ) ≀ Z2 ) = Ck (n + 1) ∩ U (2n ) ≀ Z2 ,


(7)

so proving ctrl(u) ∈ C4 (G ≀ Z2 ) and ctrl(u) ∈
/ C3 (G ≀ Z2 ) inside G ≀ Z2 transfers identically to
CU ∈ C4 (n + 1) and CU ∈
/ C3 (n + 1) inside U (2n+1 ).
Lemma 2 (Block-monomial Clifford criterion). Let (G, P, −1) be a Pauli group system and
c0 , c1 ∈ C2 (G) satisfy d := c0 c−1
1 ∈ P. Then for both f ∈ {0, 1}, (f ; c0 , c1 ) ∈ C2 (G ≀ Z2 ).
Proof. Since (1; c0 , c1 ) = (0; c0 , c1 )(1; 1, 1) and (1; 1, 1) ∈ Pctrl , right Pauli closure reduces f = 1 to
f = 0. Fix any Pauli q = (fq ; q0 , sq q0 ) ∈ Pctrl with q0 ∈ P and sq ∈ S, and set w := conjc1 (q0 ) ∈ P.
• If fq = 0, then conj(0;c0 ,c1 ) (q) = (0; conjc0 (q0 ), sq w). Since c0 = dc1 , we have conjc0 (q0 ) =
conjd (w) = sc w for some sc ∈ S (as d, w ∈ P commute up to S). Thus the two blocks are
sc w ∈ P and (sq sc )(sc w), placing the conjugate in Pctrl .
−1
−1
• If fq = 1, then conj(0;c0 ,c1 ) (q) = (1; c0 q0 c−1
=
1 , sq c1 q0 c0 ). Here the top block is c0 q0 c1
−1
−1
−1
−1
(c0 c1 )(c1 q0 c1 ) = dw ∈ P, while the bottom block is sq c1 q0 c0 = sq wd . Since d ∈ P,
d−1 = sd d for sd ∈ S, and wd = sc dw for sc ∈ S; hence sq wd−1 = (sq sd sc )(dw), again in
Pctrl .

Applying Lemma 2 recovers both the m = 0 bound L(n, k, 0) ≤ 2 (for u ∈ P, ctrl(u) = (0; 1, u)
has 1, u ∈ C2 (G) and 1 · u−1 ∈ P, so ctrl(u) ∈ C2 (G ≀ Z2 )) and the k = 2, m = 1 criterion of [7, 8]
as our next lemma.
Lemma 3 (Controlled Clifford involutions). If u ∈ C2 (G) satisfies q0 := u2 ∈ P, then ctrl(u) ∈
C3 (G ≀ Z2 ).

6


Proof. Because u commutes with q0 = u2 , it commutes with q0−1 , so u−1 = q0−1 u = uq0−1 . Since
q0−1 ∈ P and u ∈ C2 (G), left Pauli closure gives u−1 ∈ C2 (G). Now conjugate an arbitrary Pauli
q = (fq ; p, sq p) ∈ Pctrl (p ∈ P, sq ∈ S) by ctrl(u) = (0; 1, u):
• If fq = 0, conjctrl(u) (q) = (0; p, sq conju (p)). Both blocks lie in P ⊂ C2 (G), so their ratio lies in
P, and Lemma 2 gives membership in C2 (G ≀ Z2 ).
• If fq = 1, conjctrl(u) (q) = (1; pu−1 , sq up). Both blocks lie in C2 (G) by Pauli closure, and their
ratio is
(pu−1 )(sq up)−1 = sq pu−1 p−1 u−1 = sq p(q0−1 u)p−1 u−1 = (sq pq0−1 ) conju (p−1 ) ∈ P,
so Lemma 2 places the conjugate in C2 (G ≀ Z2 ).
Proof of Theorem 2. Let u ∈ C3 (G) satisfy q0 := u2 ∈ P. As in Lemma 3, u−1 = q0−1 u = uq0−1
and therefore conju−1 (r) = conjq−1 (conju (r)) for every r ∈ G. We prove conjctrl(u) (q) ∈ C3 (G ≀ Z2 )
0
for every q = (fq ; p, sq p) ∈ Pctrl (p ∈ P, sq ∈ S).
Case 1: Diagonal sector (fq = 0). Direct block multiplication gives
conjctrl(u) (0; p, sq p) = (0; p, sq conju (p)) = (0; p, sq p) · ctrl(Vp ),
where Vp := p−1 conju (p). Since u ∈ C3 (G), we have conju (p) ∈ C2 (G), so Vp ∈ C2 (G) by left Pauli
closure. By Theorem 1 at k = 3, Vp2 ∈ P. Hence Lemma 3 gives ctrl(Vp ) ∈ C3 (G ≀ Z2 ), and left
multiplication by the Pauli (0; p, sq p) ∈ Pctrl keeps the product in C3 (G ≀ Z2 ).
Case 2: Off-diagonal sector (fq = 1). Factoring out the Pauli (0; 1, sq ) ∈ Pctrl gives
conjctrl(u) (1; p, sq p) = (0; 1, sq ) · (1; pu−1 , up).
By left Pauli closure of C3 (G ≀ Z2 ), it suffices to show Gp := (1; pu−1 , up) ∈ C3 (G ≀ Z2 ), i.e.,
conjGp (r) ∈ C2 (G ≀ Z2 ) for every Pauli r = (fr ; r0 , sr r0 ) ∈ Pctrl (r0 ∈ P, sr ∈ S).
• Subcase 2a (fr = 0). We compute
conjGp (0; r0 , sr r0 ) = 0; conjpu−1 (sr r0 ), conjup (r0 ) .


Set W := conju (r0 ) ∈ C2 (G) and t := pq0−1 ∈ P. Using conju−1 (r0 ) = conjq−1 (W ), the top
0
block equals c0 := sr conjt (W ) ∈ C2 (G). Since p, r0 ∈ P, conjp (r0 ) = sp r0 for some sp ∈ S, so
the bottom block equals c1 := conju (sp r0 ) = sp W ∈ C2 (G). Their ratio is
−1
−1
c0 c−1
sp ) = (sr sp t) conjW (t−1 ) ∈ P,
1 = sr (tW t )(W

because W ∈ C2 (G) and t−1 ∈ P. By Lemma 2, conjGp (r) ∈ C2 (G ≀ Z2 ).
• Subcase 2b (fr = 1). We compute
conjGp (1; r0 , sr r0 ) = 1; (pu−1 )(sr r0 )(up)−1 , (up)r0 (pu−1 )−1 .


Substituting u−1 = q0−1 u once on the left of the top block gives
c0 := sr pu−1 r0 p−1 u−1 = sr p(q0−1 u)(r0 p−1 )u−1 = t0 W,
where t0 := sr pq0−1 ∈ P and W := conju (r0 p−1 ) ∈ C2 (G). In the bottom block, substituting
u = u−1 q0 on the right gives
c1 := upr0 up−1 = u(pr0 )(u−1 q0 )p−1 = conju (pr0 ) t1 ,
where t1 := q0 p−1 ∈ P. Because p, r0 ∈ P, we have p = s1 p−1 and pr0 = s2 r0 p for
s1 , s2 ∈ S, whence pr0 = srel (r0 p−1 ) with srel := s1 s2 ∈ S. Thus c1 = srel W t1 ∈ C2 (G) while
c0 = t0 W ∈ C2 (G), and their ratio is
−1
−1
c0 c−1
srel ) = (srel t0 ) conjW (t−1
1 = (t0 W )(t1 W
1 ) ∈ P,

since W ∈ C2 (G) and t−1
1 ∈ P. By Lemma 2, conjGp (r) ∈ C2 (G ≀ Z2 ).
7


This proves ctrl(u) ∈ C4 (G ≀ Z2 ) unconditionally.
Exact rigidity (ℓn+1 (CU ) = 4 for every strict level-3 gate). Suppose conversely that
ctrl(u) ∈ C3 (G ≀ Z2 ) for an arbitrary u ∈ G. Conjugating (1; 1, 1) ∈ Pctrl yields (1; u−1 , u) ∈
C2 (G ≀ Z2 ). Conjugating (0; p, p) ∈ Pctrl by (1; u−1 , u) then gives
conj(1;u−1 ,u) (0; p, p) = 0; conju−1 (p), conju (p) ∈ Pctrl ,


whose second block conju (p) lies in P for every p ∈ P. Hence u ∈ C2 (G). Contrapositively, every
u ∈ C3 (G) \ C2 (G) satisfies ctrl(u) ∈
/ C3 (G ≀ Z2 ). Applying the subgroup transfer (7) (Lemma 1)
n
to G = U (2 ) yields CU ∈ C4 (n + 1) \ C3 (n + 1), i.e., exact level ℓn+1 (CU ) = 4, for every
U ∈ C3 (n) \ C2 (n) with U 2 ∈ Pn .
Finally, U = e−iπ/8 XT ∈ C3 (1) \ C2 (1) satisfies U 2 = I1 , U ZU † = −Z, and
†

U XU =

0
e−iπ/4

eiπ/4
0

!

= e−iπ/4 XS = eiπ/4 S † X ∈ C2 (1) \ P1

(verified in exact Z[ζ16 ] arithmetic in Certificate C01), witnessing attainment at n = 1 (and
U ⊗ In−1 at every n ≥ 1), giving L(n, 3, 1) = 4 for all n ≥ 1. Likewise, U = X ⊗ In−1 ∈ Pn has
m(U ) = 0 and ℓn+1 (CU ) = ℓn+1 (CNOT1→2 ) = 2, yielding L(n, k, 0) = 2 for all n, k ≥ 1.
Remark 2 (Finite evidence at k = 4, m = 1). Exact cyclotomic checks (tests/test_suite.py)
(1)
(1)
confirm that U4 = e−iπ/16 XZ 1/8 ∈ C4 (1) (m = 1) satisfies ℓ2 (CU4 ) = 5 (over Z[ζ32 ]), and that
the 2-qubit gate W = C(e−iπ/8 XT ) ∈ C4 (2) (m = 1) satisfies both CW ∈
/ C4 (3) and CW ∈ C5 (3)
(checked exhaustively across all 64 three-qubit Paulis over Z[ζ16 ]), hence ℓ3 (CW ) = 5. Whether
L(n, k, 1) = k + 1 holds for all k ≥ 4 and all n ≥ 1 remains open.

4

Strictly Triangular Permutations and Controlled HRT Gates

We now prove Theorem 3, placing every strictly triangular Boolean permutation into an explicit
finite level of the Clifford hierarchy.
Proof of Theorem 3. Let D1 (N ) ⊂ U (2N ) be the abelian group of {±1}-valued diagonal unitaries
†
a †
D|x⟩ = (−1)h(x) |x⟩ (h : FN
2 → F2 ). Induction on deg(h) (using DZj D = Zj and DX D =
a
h(x⊕a)⊕h(x)
X diag((−1)
) where deg(h(x ⊕ a) ⊕ h(x)) ≤ deg(h) − 1, with deg(h) ≤ 1 corresponding
b
to ±Z ∈ PN ) shows that every D ∈ D1 (N ) lies in CN (N ) (cf. [3]).
(r)
For 1 ≤ r ≤ N , define the subgroup TN ≤ TN of strictly triangular permutations V |x⟩ = |f (x)⟩
that fix the first r coordinates (fi (x) = xi for 1 ≤ i ≤ r, and fi (x) = xi ⊕ gi (x1 , . . . , xi−1 ) for
(1)
(N )
r < i ≤ N ). Note that TN = TN , TN = {IN }, and TN is closed under composition and inversion
−1
(explicitly, fi−1 (y) = yi ⊕ gi (f1−1 (y), . . . , fi−1
(y))).
For V ∈ TN , define the nonnegative integer potential Φ(V ) as follows: set Φ(IN ) := 0, and for
(r)
V ̸= IN , let r ∈ {1, . . . , N − 1} be maximal such that V ∈ TN (so gr+1 ̸≡ 0 is a nonzero Boolean
polynomial in x1 , . . . , xr of algebraic normal form degree d(V ) := deg(gr+1 ) ∈ {0, 1, . . . , r}), and
set
Φ(V ) :=

N
−1
X

(j + 1) + d(V ) + 1.

(8)

j=r+1

We prove by induction on Φ(V ) that for every D ∈ D1 (N ) and every V ∈ TN ,
DV ∈ CN +Φ(V ) (N ).

(9)

When Φ(V ) = 0, we have V = IN and DV = D ∈ D1 (N ) ⊂ CN (N ).
(r)
(r+1)
Now assume Φ(V ) > 0, so V ∈ TN \ TN
with 1 ≤ r ≤ N − 1 and 0 ≤ d(V ) ≤ r. Take an
a
a †
arbitrary Pauli P = ηX a Z b ∈ PN (η ∈ {±1, ±i}, a, b ∈ FN
2 ). Setting Wa := X V X V , so that
8


−1

V X a V † = X a Wa , and noting that Db := V Z b V † ∈ D1 (N ) has diagonal entry (−1)b·f (y) , we
commute D past X a (writing DX a = X a D̃ with D̃ := X a DX a ∈ D1 (N )) and commute Wa past
Db D† (writing D′′ := Wa Db D† Wa† ∈ D1 (N ) since conjugation by any basis permutation preserves
D1 (N )):
(DV )P (DV )† = η D(V X a V † )(V Z b V † )D† = η X a · (D̃D′′ ) · Wa .
Since D̃D′′ ∈ D1 (N ) and CL (N ) is closed under left multiplication by the Pauli ηX a , it suffices by
the inductive hypothesis to verify that Wa ∈ TN and Φ(Wa ) ≤ Φ(V ) − 1.
On computational basis states, Wa |y⟩ = |f (f −1 (y) ⊕ a) ⊕ a⟩. For 1 ≤ i ≤ r, fi and fi−1 are
the identity on coordinate i, so (Wa )i (y) = (yi ⊕ ai ) ⊕ ai = yi . For i > r,
−1
−1
−1
(Wa )i (y) = fi−1 (y) ⊕ gi f<i
(y) ⊕ a<i = yi ⊕ gi f<i
(y) ⊕ gi f<i
(y) ⊕ a<i ,


(r)

which depends only on y1 , . . . , yi−1 ; hence Wa ∈ TN . At coordinate r + 1, because fj−1 (y) = yj
for all 1 ≤ j ≤ r,
(Wa )r+1 (y) = yr+1 ⊕ ∆a≤r gr+1 (y1 , . . . , yr ),
where ∆a≤r gr+1 (y) := gr+1 (y1 , . . . , yr ) ⊕ gr+1 (y1 ⊕ a1 , . . . , yr ⊕ ar ).
(r+1)

• If ∆a≤r gr+1 ≡ 0 (which holds in particular whenever a≤r = 0 or d(V ) = 0), then Wa ∈ TN
(r′ )

If Wa = IN , then Φ(Wa ) = 0 ≤ Φ(V ) − 1. Otherwise Wa ∈ TN
with d(Wa ) ≤ r′ , so
Φ(Wa ) =

N
−1
X

(j + 1) + d(Wa ) + 1 ≤

j=r′ +1

(r′ +1)

\ TN

N
−1
X

N
−1
X

j=r′

j=r+1

(j + 1) ≤

.

for some r′ ≥ r + 1

(j + 1) ≤ Φ(V ) − 1.

• If ∆a≤r gr+1 ̸≡ 0, then necessarily d(V ) ≥ 1, and every top-degree monomial of gr+1 cancels
under the shift y 7→ y ⊕ a≤r , yielding d(Wa ) = deg(∆a≤r gr+1 ) ≤ d(V ) − 1. Hence Φ(Wa ) ≤
Φ(V ) − 1.
(1)

This completes the induction for (9). Setting D = IN and maximizing Φ(V ) over V ∈ TN (r = 1,
d(V ) ≤ 1) gives
N
−1
X
N 2 + 3N − 2
N + Φ(V ) ≤ N +
(j + 1) =
.
2
j=1
Finally, consider the He-Robitaille-Tan permutation gate Uk ∈ C3 (2k − 1) for k ≥ 3 [6]. Its
k
inverse Uk† acts on F22 −1 (indexed by nonempty subsets S ⊆ {1, . . . , k} ordered by nondecreasing
cardinality |S|) via
X
ϕk (a)S = aS ⊕
aA aB ,
{A,B}: A⊔B=S
A,B̸=∅

where the sum runs over unordered pairs {A, B} of nonempty disjoint subsets partitioning S.
Because every summand depends only on strictly smaller subsets |A|, |B| < |S|, ϕk ∈ T2k −1 .
Since T2k −1 is a group, Uk = ϕ−1
∈ T2k −1 . Reordering qubits to place the control bit c at
k
index 0 and the target qubits in nondecreasing subset-cardinality order (which is conjugation
by a qubit permutation, a Clifford operation preserving every level Cr (2k )) yields CUk (c, x) =
(c, x ⊕ c · (πk (x) ⊕ x)) ∈ T2k , so CUk ∈ C(4k +3·2k −2)/2 (2k ) ⊂ C∞ (2k ).
To obtain the lower bound ℓ2k (CUk ) ≥ k+2, we recall the block-diagonal projection property [8,
Lemma 2]: for every r ≥ 1, if D = |0⟩⟨0| ⊗ A + |1⟩⟨1| ⊗ B ∈ Cr (n + 1) then A, B ∈ Cr (n) (proved
immediately by induction on r: for r = 1, D ∈ Pn+1 implies B = ±A and A ∈ Pn ; for r ≥ 2,
conjugating I1 ⊗ P for any P ∈ Pn yields |0⟩⟨0| ⊗ (AP A† ) + |1⟩⟨1| ⊗ (BP B † ) ∈ Cr−1 (n + 1),
so AP A† , BP B † ∈ Cr−1 (n) by the inductive hypothesis). Let L := ℓ2k (CUk ). First note that
L ≥ 3: if CUk ∈ C2 (2k ), then block-diagonal projection would imply Uk ∈ C2 (2k − 1) and hence
9


Uk† ∈ C2 (2k − 1) ⊂ Ck (2k − 1) (since C2 is a group), contradicting Theorem 5.4 of [6]. Because
L ≥ 3, conjugating X ⊗ I2k −1 by CUk gives G := (|0⟩⟨0| ⊗ Uk† + |1⟩⟨1| ⊗ Uk )(X ⊗ I) ∈ CL−1 (2k ),
and conjugating I1 ⊗ P by G for any P ∈ P2k −1 yields |0⟩⟨0| ⊗ (Uk† P Uk ) + |1⟩⟨1| ⊗ (Uk P Uk† ) ∈
CL−2 (2k ). Applying block-diagonal projection gives Uk† P Uk ∈ CL−2 (2k − 1) for all P ∈ P2k −1 ,
so Uk† ∈ CL−1 (2k − 1). By Theorem 5.4 of He, Robitaille, and Tan [6], Uk† ∈
/ Ck (2k − 1); hence
L − 1 ≥ k + 1, i.e., ℓ2k (CUk ) ≥ k + 2.

5

Exact F2 Divided-Power Calculus and Periodicity Separation

We now prove Theorem 4, determining the exact Pauli periodicity of Uk and of every monomial
descending C3 staircase permutation.
Proof of Theorem 4. Let (V, ⋆) be a commutative, associative, alternating (x ⋆ x = 0) F2 -algebra
with a descending monomial basis {e1 , . . . , eN }. By the descending property, any product of more
than N basis elements vanishes, so γd ≡ 0 for d > N .
Step 1: Divided-power multiplication, addition, and squaring laws. For any a =
PN
i=1 ai ei ∈ V (ai ∈ F2 ) and integers i, j ≥ 1, expanding γi (a) ⋆ γj (a) gives
γi (a) ⋆ γj (a) =

aI aJ (eI ⋆ eJ ),

X X
|I|=i |J|=j

where eI := ⋆r∈I er . Whenever I ∩ J =
̸ ∅, the alternating law er ⋆ er = 0 kills eI ⋆ eJ . For disjoint
I, J, their union K = I ⊔ J has size i + j and appears once for each of the i+j
splits of K into
i
i+j 
an i-subset and a j-subset. By Lucas’s theorem modulo 2, i ≡ 1[(i & j) = 0] (mod 2), whence
Q

i+j
γi+j (a) = 1[(i & j) = 0] γi+j (a).
i
!

γi (a) ⋆ γj (a) =

(10)

Next, for any u, v ∈ V and d ≥ 2, expanding γd (u + v) over d-tuples {i1 < · · · < id } by
distributing (ui1 + vi1 ) · · · (uid + vid ) and grouping by the number r of factors chosen from v gives
the divided-power addition identity
γd (u + v) = γd (u) + γd (v) +

d−1
X

γd−r (u) ⋆ γr (v)

(d ≥ 2).

(11)

r=1

In particular, γ2 (u + v) = γ2 (u) + γ2 (v) + u ⋆ v, and by induction on the number of summands,
γ2

M
X
m=1


w(m) =

M
X

γ2 (w(m) ) +

X

′

(12)

w(m) ⋆ w(m ) .

1≤m<m′ ≤M

m=1

We now evaluate γ2 (γh (a)) for any h ≥ 1 using the monomial-basis property. Write γh (a) =
P
|I|=h aI eI . Because the basis is monomial, every nonzero eI is a single basis vector eν(I) (so
γ2 (eI ) = 0). Applying (12) to the individual terms w(I) := aI eI therefore leaves only unordered
pairs {I, J} of distinct h-subsets:
γ2 (γh (a)) =

X

aI aJ (eI ⋆ eJ ).

{I,J}, |I|=|J|=h, I̸=J

Again eI ⋆ eJ = 0 unless I ∩ J = ∅. Each 2h-subset K = I ⊔ J arises from exactly 12 2h
h unordered
2h
partitions into two h-subsets. By Kummer’s theorem, the 2-adic valuation of h equals the

binary Hamming weight s2 (h) of h, so v2 21 2h
= s2 (h) − 1, which is 0 if and only if s2 (h) = 1,
h
i.e., h = 2s for some s ≥ 0. Hence


γ2 (γh (a)) = 1[h = 2s for some s ≥ 0] γ2h (a).
10

(13)


Step 2: Proof of (i) (universal expansion and exact inverse ϕ = π⋆−1 ). We first induct
on r ≥ 1 for the expansion of ϕr . For r = 1, ϕ(a) = a + γ2 (a) corresponds to c1,1 = 1, c1,2 = 1,
P
and c1,d = 0 for d ≥ 3. Assume ϕr (a) = i≥1 cr,i γi (a) with cr,1 = 1. Applying ϕ(w) = w + γ2 (w)
via (12), (10), and (13) yields
ϕr+1 (a) =

X

cr,d γd (a) +

X

cr,i cr,j 1[(i & j) = 0] γi+j (a) +

cr,2s γ2s+1 (a),

s≥0

1≤i<j

d≥1

X

which preserves cr+1,1 = 1 and matches (5) identically.
P
Next we verify that ϕ = π⋆−1 for π⋆ (a) := N
d=1 γd (a) in every monomial descending algebra
(V, ⋆) (extending [6, Lemma 5.7] from their high-degree family Uk to all monomial descending
algebras). Applying ϕ(w) = w + γ2 (w) to π⋆ (a) via (5) with all bd = 1 (1 ≤ d ≤ N ), the coefficient
of γd (a) (2 ≤ d ≤ N ) in ϕ(π⋆ (a)) is
1 + # {i, j} : 1 ≤ i < j, i + j = d, (i & j) = 0 + 1[d = 2s for some s ≥ 1]


(mod 2).

Let w := s2 (d) ≥ 1 be the binary Hamming weight of d. The nonzero proper binary submasks of
d partition into 2w−1 − 1 complementary unordered pairs {i, d − i} with (i & (d − i)) = 0. If w = 1
(d = 2s ), there are 20 − 1 = 0 pairs and the Kummer term is 1, giving 1 + 0 + 1 ≡ 0 (mod 2); if
w ≥ 2, there are 2w−1 − 1 ≡ 1 (mod 2) pairs and the Kummer term is 0, giving 1 + 1 + 0 ≡ 0
(mod 2). Hence ϕ(π⋆ (a)) = a identically, so ϕ = π⋆−1 .
Step 3: Proof of (ii) (finiteness, doubling, and monomial extremality). We first prove
by induction on r ≥ 0 that cr,2r = 1 and cr,d = 0 for every d > 2r (formalized in lkCoeff_top
and lkCoeff_above_top). For r = 0, c0,1 = 1 and c0,d = 0 for all d > 1. Assuming the claim at r,
consider (5) for any d ≥ 2r+1 : the first term cr,d vanishes because d > 2r ; in the pair sum, any
1 ≤ i < j with i + j = d ≥ 2r+1 forces j > 2r , so cr,j = 0 and the entire pair sum vanishes. Only
the Kummer term 1[d = 2s+1 ] cr,d/2 remains: for d > 2r+1 , either d is not a power of 2 or d/2 > 2r ,
giving cr+1,d = 0; for d = 2r+1 , d is a power of 2 with d/2 = 2r , giving cr+1,2r+1 = cr,2r = 1.
t
Setting r = 2t shows c2t ,22t = 1, proving unconditionally that Dt ≤ 22 < ∞ for every t ≥ 0
(lkCoeff_dyadic_finite).
P
t
t
Now write ψ := ϕ2 and ∆(a) := ψ(a) + a = m≥D c2t ,m γm (a) where D := Dt ∈ [2, 22 ] and
c2t ,D = 1. Then
t+1

ϕ2

(a) + a = ψ(ψ(a)) + a = ∆(a) + ∆(a + ∆(a)) =

X

c2t ,d γd (a) + γd (a + ∆(a)) .


(14)

d≥D

By the divided-power addition law (11), γd (a) cancels identically in characteristic 2, leaving
ϕ

2t+1

(a) + a =

X


c2t ,d γd (∆(a)) +

d−1
X


γd−r (a) ⋆ γr (∆(a)) .

(15)

r=1

d≥D

We compute γr (∆(a)) directly for every r ≥ 1. Because the basis {e1 , . . . , eN } is monomial, the
P
j-th coordinate of ∆(a) is ∆(a)j = I∈Ij aI , where Ij is the collection of subsets I ⊆ {1, . . . , N }
with |I| ≥ D, c2t ,|I| = 1, and eI = ej . Expanding
γr (∆(a)) =

X

∆(a)j1 · · · ∆(a)jr (ej1 ⋆ · · · ⋆ ejr )

1≤j1 <···<jr ≤N

yields a sum of terms aI1 · · · aIr (eI1 ⋆ · · · ⋆ eIr ) over unordered r-sets {I1 , . . . , Ir } of subsets with
|Is | ≥ D, c2t ,|Is | = 1, and distinct values eI1 , . . . , eIr . Observe that if eIs = eIs′ for s ̸= s′ , then
eIs ⋆ eIs′ = 0 by the alternating law x ⋆ x = 0; likewise, if Is ∩ Is′ ̸= ∅, then eI1 ⋆ · · · ⋆ eIr = 0.
Therefore every surviving term has pairwise disjoint subsets I1 , . . . , Ir whose union K := I1 ⊔· · ·⊔Ir

11


has cardinality M := |K| = |I1 | + · · · + |Ir | ≥ rD, with aI1 · · · aIr = aK and eI1 ⋆ · · · ⋆ eIr = eK .
Grouping by K gives the exact identity
γr (∆(a)) =

X

µr,M γM (a),

(16)

M ≥rD

where µr,M ∈ F2 is the parity of the number of unordered partitions of {1, . . . , M } into r blocks
of sizes m1 , . . . , mr ≥ D satisfying c2t ,ms = 1 (independent of K and (V, ⋆)). In particular,
µ1,M = c2t ,M .
Substituting (16) and (10) into (15), every resulting γL (a) term has degree L = M ≥ dD ≥
D2 ≥ 2D (from γd (∆(a))) or L = (d − r) + M with d ≥ D, 1 ≤ r ≤ d − 1, and M ≥ rD, giving
L = (d − r) + M ≥ (d − r) + rD = d + r(D − 1) ≥ D + (D − 1) = 2D − 1
(checked in dp_compose_deg_lb), with equality L = 2D − 1 if and only if d = D, r = 1, and
M = D (checked in dp_compose_deg_strict). The unique contributing term at degree 2D − 1 is
therefore
2D − 1
γ2D−1 (a)
D
!

c2t ,D γD−1 (a) ⋆ c2t ,D γD (a) = γD−1 (a) ⋆ γD (a) =


(mod 2).

To read off the universal coefficients c2t+1 ,L , fix K ≥ 2D and specialize (15) to the free algebra
P
AK := F2 [x1 , . . . , xK ]/(x2i ) at a = x1 + · · · + xK . In AK , each γL (a) = |S|=L xS is homogeneous
of degree L with nonempty support disjoint from γL′ (a) for L′ =
̸ L, so {γ1 (a), . . . , γK (a)} is
linearly independent over F2 . Comparing coefficients of γL (a) with Theorem 4(i) yields c2t+1 ,L = 0
for all 2 ≤ L < 2D − 1, proving Dt+1 ≥ 2Dt − 1, and
c2t+1 ,2Dt −1 ≡

2Dt − 1
Dt

!

≡ 1 ((Dt − 1) & Dt ) = 0


(mod 2)

by Lucas’s theorem. Whenever Dt is not a power of 2, c2t+1 ,2Dt −1 = 0, so Dt+1 ≥ 2Dt .
Now let π⋆ = ϕ−1 be the C3 (N ) staircase permutation of any monomial descending algebra
(V, ⋆) [6, Theorem 4.2]. Since ϕ(0) = 0, every iterate ϕr fixes |0⟩. A computational-basis
permutation fixing |0⟩ belongs to PN if and only if it is the identity (any X a Z b with a ̸= 0 moves
|0⟩, while Z b with b ̸= 0 introduces −1 phases absent from a permutation matrix). Thus
t

t

m(π⋆ ) ≤ t ⇐⇒ π⋆2 ∈ PN ⇐⇒ ϕ2 = idV .
Because π⋆ (a) = a + N
d=2 γd (a) (established above), every nonzero degree-d monomial in π⋆ (a)
arises from γd (a) and therefore requires a nonzero d-fold product ei1 ⋆ · · · ⋆ eid ̸= 0 in (V, ⋆).
Consequently, if k := deg(π⋆ ) ≥ Dt , then there exist d := Dt distinct indices i1 < · · · < id
t
with ei1 ⋆ · · · ⋆ eid =
̸ 0. Evaluating ϕ2 at a := ei1 + · · · + eid gives γj (a) = 0 for all j > d and
γd (a) = ei1 ⋆ · · · ⋆ eid ̸= 0, whence
P

t

ϕ2 (a) = a + c2t ,d γd (a) = a + ei1 ⋆ · · · ⋆ eid ̸= a,
t

contradicting ϕ2 = idV . Thus m(π⋆ ) ≤ t =⇒ deg(π⋆ ) ≤ Dt − 1.
Conversely, for the He-Robitaille-Tan algebra Ak = F2 [x1 , . . . , xk ]/(x2i ) on the monomial basis
P
{xS : ∅ ̸= S ⊆ [k]}, πk (a) = kd=1 γd (a) has top-coordinate monomial a{1} · · · a{k} x{1,...,k} from
γk (a), so deg(Uk ) = k exactly; meanwhile γd ≡ 0 for all d > k while γk (x1 +· · ·+xk ) = x1 · · · xk ̸= 0.
t
Hence ϕ2k = id if and only if c2t ,d = 0 for all 2 ≤ d ≤ k, which holds if and only if k < Dt . Because
Dt < ∞ for every t ≥ 0, we obtain m(Uk ) = min{t ≥ 0 : Dt > k}, and in particular UDt −1 satisfies
deg(UDt −1 ) = Dt − 1 and m(UDt −1 ) = t (since Dt−1 ≤ Dt − 1 < Dt ).
Step 4: Proof of (iii). Evaluating the exact transition rule (5) for r = 1, 2, 4, 8, 16, 32, 64
yields the exact thresholds D0 = 2, D1 = 3, D2 = 6, D3 = 14, D4 = 59, D5 = 507, and
12


Table 1: Exact values and certified lower bounds on controlled-gate hierarchy levels for Clifford
targets (k = 2, where L(n, 2, m) = m + 2 for sufficiently large n [8]) versus third-level targets
(k = 3, Theorems 2, 3, and 4).
m supn L(n, 2, m)
0
1
2
3
4
5
6
m≥6

Dm

Witness Uk supn L(n, 3, m)

2
2
X ∈ P1
3
3
e−iπ/8 XT ∈ C3 (1)
4
6
U5 ∈ C3 (31)
5
14
U13 ∈ C3 (8191)
6
59
U58 ∈ C3 (258 − 1)
7
507
U506 ∈ C3 (2506 − 1)
8
8174 U8173 ∈ C3 (28173 − 1)
m−6
m + 2 ≥ 8173 · 2
+1
UDm −1

=2
=4
≥7
≥ 15
≥ 60
≥ 508
≥ 8175
≥ 8173 · 2m−6 + 2

Status
Exact, all n ≥ 1 (Thm. 2)
Exact, all n ≥ 1 (Thm. 2)
C05 + [6, Thm. 5.4]
C05 + [6, Thm. 5.4]
C05 + [6, Thm. 5.4]
C05 + [6, Thm. 5.4]
C05 + [6, Thm. 5.4]
m
All m ≥ 6 (Dm ≤ 22 )

D6 = 8174. In Lean 4, direct minimum verification on lkCoeff establishes D1 = 3 and D2 = 6
(lkCoeff_D1_min, lkCoeff_D2_min), the sparse list recurrence phiListIter is kernel-evaluated
at r ∈ {2, 4, 8, 16} (hrt_D1_eq_3 to hrt_D4_eq_59, with formal agreement to lkCoeff up to
r ≤ 4, d ≤ 16 in lkCoeff_matches_phiList_r4), and all thresholds D0 to D6 are certified in
zero-float Certificate C05.
By induction from (6), D0 = 2 gives Dt ≥ 2t + 1 for all t ≥ 0 (doubling_exp_lb); anchoring
at D5 = 507 gives Dt ≥ 506 · 2t−5 + 1 for all t ≥ 5 (doubling_from_D5_lb); and anchoring
at D6 = 8174 gives Dt ≥ 8173 · 2t−6 + 1 for all t ≥ 6 (doubling_from_D6_lb). Finally, for
m
every m ≥ 2, because Dm ≤ 22 < ∞ by Step 3, we may set k := Dm − 1 ≥ 5. Then
Uk ∈ C3 (2k − 1) has exact Pauli periodicity m(Uk ) = m, and by Theorem 3, CUk ∈ C∞ (2k ) with
ℓ2k (CUk ) ≥ k + 2 = Dm + 1. For m = 1, Theorem 2 gives L(n, 3, 1) = 4 = D1 + 1 = 21 + 2. Hence
supn≥1 L(n, 3, m) ≥ Dm + 1 ≥ 2m + 2 unconditionally for every m ≥ 1 (and ≥ 8173 · 2m−6 + 2 for
every m ≥ 6), separating exponentially in m from supn≥1 L(n, 2, m) = m + 2 at every m ≥ 2.
Remark 3 (Periodicity scaling versus qubit-count scaling). The exponential separation in Theorem 4(iii) is strictly in the Pauli periodicity parameter m, not in the target qubit count n.
Because the He-Robitaille-Tan gate Uk acts on n = 2k − 1 target qubits, our lower bound gives
ℓn+1 (CUk ) ≥ k + 2 = log2 (n + 1) + 2, which scales logarithmically in n just like controlled
Clifford gates (Theorem 4 of [8]), while the true level ℓ2k (CUk ) is currently bounded only within
[k + 2, (4k + 3 · 2k − 2)/2] (Theorem 3). Thus, while third-level targets break the Clifford
controlled-jump law m + 2 exponentially as a function of m, Xu and Wang’s motivating question
of whether higher-level targets can achieve super-logarithmic hierarchy level as a function of n (in
particular, whether ℓ2k (CUk ) itself grows super-linearly in k) remains open.
Example 1 (Necessity of the monomial-basis hypothesis for Theorem 4(i)). Consider the 7dimensional subalgebra W7 ⊂ A4 = F2 [x1 , x2 , x3 , x4 ]/(x2i ) with descending non-monomial basis
e1 = x1 ,

e2 = x2 ,

e 5 = x1 x3 x4 ,

e3 = x1 x2 + x3 x4 ,
e6 = x2 x3 x4 ,

e4 = x3 x4 ,

e7 = x1 x2 x3 x4 .

Because W7 is a subalgebra of A4 ordered by polynomial degree, (W7 , ⋆) is associative, commutative,
alternating, and strictly descending. Direct verification across all 128 states in Certificate C07
confirms that ϕ−1 is a genuine C3 (7) permutation gate: every Xj -conjugate ϕ−1 Xj ϕ is affine (hence
in C2 (7)) and every coordinate ϕj has algebraic degree ≤ 2, so every Zj -conjugate ϕ−1 Zj ϕ =
P
diag((−1)ϕj (y) ) also lies in C2 (7), while ϕ−1 differs from the staircase map π⋆ = d≥1 γd of [6,
Theorem 4.2] on 32 of the 128 inputs. Specifically, e1 ⋆ e2 = x1 x2 = e3 + e4 is non-monomial, and
γ2 (e1 ⋆ e2 ) = γ2 (e3 + e4 ) = e3 ⋆ e4 = e7 ̸= 0. Consequently, on a = e1 + e2 (for which γd (a) = 0
for every d ≥ 3), we obtain ϕ(a) = e1 + e2 + e3 + e4 and ϕ2 (a) = e1 + e2 + e7 ̸= a, violating the
monomial divided-power formula ϕ2 (a) = a + γ3 (a) + γ4 (a). Thus the monomial-basis hypothesis is
13


necessary for the squaring law (13), the inverse identity ϕ = π⋆−1 , and the universal Lucas-Kummer
expansion of Theorem 4(i).

6

Formal Verification and Exact Certificate Scope

Every theorem and finite witness is backed by an independent multi-layer verification package
whose exact formalization boundaries are documented below.
Layer 1: Exact zero-float certificates (scripts/verify_zero_float.py). A standalone pureinteger verifier audited by AST to have zero floating-point literals, zero floating-point references, zero scientific-computing imports, and zero true-division operators (AST=(0,0,0),
true_divs=0). Using exact dyadic cyclotomic arithmetic over Z[ 12 , ζ16 ] and Z[ζ64 ] together with exact F2 algebra, it generates and SHA-256-seals eight certificates (C01
to C08): exact attainment L(1, 3, 1) = 4 and U XU † = e−iπ/4 XS via U = e−iπ/8 XT
(C01); Theorem 1 sharpness on n = 1 for k = 2, 3, 4, 5 (C02); multi-qubit validation
of Theorem 2 including entangling gates, controlled-Hadamard, and nontrivial Pauli
squares Q0 = Z ⊗ Z (C03); brute-force state-space certification of U3 (128 states) and
U4 (32,768 states) (C04); exact verification of Kummer’s criterion (h ≤ 256), Lucas’s
criterion (i, j ≤ 64), direct A5 divided-power composition, and exact thresholds D0 to D6
(D6 = 8174) (C05); strictly triangular quadratic-bound verification and exhaustive CU3
lexicographic drop across all 255 nonzero shifts (C06); the 7-dimensional non-monomial
associative counterexample W7 (C07); and Table 1 (C08).
Layer 2: Automated test suite (tests/test_suite.py). Verifies manifest integrity, Theorem 1
on m = 2 gates (T and CS), nontrivial Pauli squares (Q0 ∈ {±I, X ⊗ X, i(Z ⊗ Z)}),
sampled state-space checks on U5 (31 qubits, confirming ϕ45 = id on 67 sampled states
and ϕ25 ̸= id) and U6 (63 qubits, directly witnessing ϕ46 (x1 + · · · + x6 ) = x1 + · · · + x6 +
(1)
x1 x2 x3 x4 x5 x6 , hence m(U6 ) ≥ 3), exact Z[ζ16 ] and Z[ζ32 ] certification of ℓ2 (CU4 ) = 5
and ℓ3 (CW ) = 5 (including all 64 three-qubit Paulis for CW ∈ C5 (3)), and small
monomial extremality checks.
Layer 3: Pure-Init Lean 4.36.0 formalization (lean/CliffordJump/). Compiles cleanly under lake build --wfail and passes leanchecker --fresh CliffordJump with zero
Mathlib dependencies, zero sorry, zero native_decide, and zero classical choice (all 38
audited theorems in AuditAxioms.lean use at most {propext, Quot.sound}). Specifically, Lean formally verifies:
• Hierarchy.lean: abstract PauliGroupSystem, Clifford hierarchy nesting and
closure laws, Lemma 1 (inLevel_iff_of_pauli_surj), and the upper-bound half
of Theorem 1 (dyadic_commutator_collapse) for every abstract Pauli group
system and all k ≥ 2;
• Controlled.lean: exact wreath product CtrlG as a PauliGroupSystem, Lemma 2
(diag_in_C2, flip_in_C2), Lemma 3 (ctrl_clifford_m1_in_C3), Theorem 2
upper bound (ctrl_C3_m1_in_C4), constructive rigidity lower bound
(inLevel2_of_ctrl_inLevel3, ctrl_not_in_C3_of_not_C2), and a concrete
256-element subgroup Qubit1Octal ⊂ U (2) instantiating PauliGroupSystem with
U = e−iπ/8 XT (uWitness_sq_one, uWitness_in_C3, uWitness_not_in_C2,
ctrl_uWitness_exact_level4);
• DividedPower.lean: the top-degree finiteness theorem for the exact Lucas-Kummer
recurrence lkCoeff (lkCoeff_above_top, lkCoeff_top, lkCoeff_dyadic_finite,
t
proving cr,2r = 1 and Dt ≤ 22 < ∞ for all t ≥ 0), direct minimum verification on
lkCoeff at D1 = 3 and D2 = 6 (lkCoeff_D1_min, lkCoeff_D2_min) and
14


equivalence with phiListIter for r ≤ 4, d ≤ 16 (lkCoeff_matches_phiList_r4),
the arithmetic recurrence implications (doubling_exp_lb, doubling_from_D5_lb,
doubling_from_D6_lb, exp_beats_clifford_all), the natural-number
degree-shift inequalities (dp_compose_deg_lb, dp_compose_deg_strict), the
triangular sum identity (triSteps_formula), exactness of the 6-bit structural
helpers on [0, 63] (isPow2_matches_land_lt64,
bitsDisjoint_matches_land_lt64), and kernel-checked evaluation of the sparse
Lucas-Kummer list iteration at r ∈ {2, 4, 8, 16} (hrt_D1_eq_3 to hrt_D4_eq_59).
For clarity of scope, the following components are proved analytically in Sections 2 to 5 and
cross-checked computationally in Certificates C01 to C07, rather than formalized in Lean: the
general complex-matrix instantiation of PauliGroupSystem to U (2n ) for arbitrary n ≥ 1 (and
the corresponding concrete embedding U (2n ) ≀ Z2 ,→ U (2n+1 )), the n = 1 sharpness calculation
in Theorem 1, the Boolean-polynomial degree-drop induction of Theorem 3, and the F2 -algebra
derivation of Theorem 4(i) and (ii) linking the recurrence (5) to ϕr and m(Uk ).

7

Open Questions

Our results sharply delineate three remaining frontiers around Open Problem 1 of [8]:
1. Fixed periodicity m = 1 at levels k ≥ 4. Does L(n, k, 1) = k + 1 hold for all n ≥ 1 and
k ≥ 4, or can a level-k involution (U 2 ∈ Pn ) jump by more than one level under coherent
control?
2. Boundedness in n at (k, m) = (3, 2). Theorem 4 shows that within monomial descending
C3 permutations of periodicity m = 2, the algebraic degree is strictly capped at D2 − 1 = 5
regardless of n, yielding L(31, 3, 2) ≥ 7. Is supn≥1 L(n, 3, 2) finite across all (not necessarily
monomial or permutation) U ∈ C3 (n) with U 4 ∈ Pn , or can non-monomial or non-permutation
C3 unitaries of periodicity 2 achieve unbounded controlled level as n → ∞?
3. Qubit-overhead scaling in n. Can controlled unitaries with target U ∈ C3 (n) surpass the
O(log n) hierarchy-level scaling of controlled Cliffords [8], and in particular, does the true
level ℓ2k (CUk ) of the controlled He-Robitaille-Tan family grow faster than O(k) (Remark 3)?

References
[1] J. T. Anderson and M. Weippert, Controlled Gates in the Clifford Hierarchy,
arXiv:2410.04711, 2024.
[2] S. Beigi and P. W. Shor, C3 , semi-Clifford and generalized semi-Clifford operations,
arXiv:0810.5108, 2008.
[3] S. X. Cui, D. Gottesman, and A. Krishna, Diagonal gates in the Clifford hierarchy, Phys. Rev.
A 95 (2017), 012329.
[4] N. de Silva and O. Lautsch, The Clifford hierarchy for one qubit or qudit, arXiv:2501.07939,
2025.
[5] D. Gottesman and I. L. Chuang, Demonstrating the viability of universal quantum
computation using teleportation and single-qubit operations, Nature 402 (1999), 390-393.
[6] Z. He, L. Robitaille, and X. Tan, Characterization of permutation gates in the third level of
the Clifford hierarchy, arXiv:2510.04993, 2025.

15


[7] S. Surti, L. Daguerre, and I. H. Kim, Efficient simulation of logical magic state preparation
protocols, PRX Quantum 7 (2026), 020329 (arXiv:2512.23799).
[8] Y. Xu and X. Wang, Controlled jump in the Clifford hierarchy, arXiv:2602.22201, 2026.
[9] B. Zeng, X. Chen, and I. L. Chuang, Semi-Clifford operations, structure of Ck hierarchy, and
gate complexity for fault-tolerant quantum computation, Phys. Rev. A 77 (2008), 042313.

16
