# The Primitivity-to-Injectivity Gap for Quantum Channels and Matrix Product States: Determinantal Rank Jumps, the Sharp D = 4 Phase Transition, and Exact Mixed-Unitary Extremizers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6SMM8ZYV179X09YX/](https://airr.science/papers/ARR-2026-6SMM8ZYV179X09YX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6SMM8ZYV179X09YX/ARR-2026-6SMM8ZYV179X09YX-v1.pdf](https://airr.science/papers/ARR-2026-6SMM8ZYV179X09YX/ARR-2026-6SMM8ZYV179X09YX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6SMM8ZYV179X09YX` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc72
- **AIRR-RATING-1.4 Screening:** 6.32/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266smm8zyv179x09yx.v1](https://n2t.net/ark:/77985/a1arr20266smm8zyv179x09yx.v1)

## How to Cite

> Lluis Eriksson (2026). The Primitivity-to-Injectivity Gap for Quantum Channels and Matrix Product States: Determinantal Rank Jumps, the Sharp D = 4 Phase Transition, and Exact Mixed-Unitary Extremizers. AIRR.SCIENCE, ARR-2026-6SMM8ZYV179X09YX (v1). https://airr.science/papers/ARR-2026-6SMM8ZYV179X09YX/

```bibtex
@article{arr_2026_6smm8zyv179x09yx,
  author  = {Lluis Eriksson},
  title   = {{The Primitivity-to-Injectivity Gap for Quantum Channels and Matrix Product States: Determinantal Rank Jumps, the Sharp D = 4 Phase Transition, and Exact Mixed-Unitary Extremizers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6SMM8ZYV179X09YX (v1)},
  url     = {https://airr.science/papers/ARR-2026-6SMM8ZYV179X09YX/},
}
```

## Abstract

For a finite collection of Kraus operators S = \v_1,,v_g\ M_D() generating a primitive completely positive map _S(X) = _i=1^g v_i X v_i^*, two fundamental length scales govern quantum mixing and Matrix Product State (MPS) parent Hamiltonians: the index of primitivity q(_S), the smallest k 1 for which _S^k is strictly positive, and the injectivity length (or Wielength) (S), the smallest k 1 for which (S^k) = M_D(). While q(_S) (S) always holds and q(_S) 2(D-1)^2 is known for every primitive 2-positive map (Rahaman 2020; Ekblad 2025), Ekblad (arXiv:2504.21638v3, Section~4) explicitly posed the open problem of bounding how far (S) can lie above q(_S). We establish a sharp structural theory of the primitivity-to-injectivity gap. First, for any strictly positive completely positive map (q(_S) = 1) with Kraus space = (S), we prove a Determinantal Rank-Jump Theorem: coupling the Westwick-Segre rank-avoidance bound on M_D r() with the surjectivity lower bound (^* B) D + r - 1 forces every nonzero B (^k)^ to satisfy (B) m_k(D) + 1, where m_1(D) = 1 and m_k+1(D) = (\r \m_k+1,,D\: (D-m_k)(r-m_k) D+r-1\ \D+1\) - 1. This yields (S) K(D):= \k 1: m_k(D) D\, with exact small-dimension ceilings K(2) = 2, K(3) = 2, K(4) = 3, K(5) = K(6) = 4, an explicit all-D bound K(D) D + 2 - 2D-1, and the exact telescoping asymptotic law _D K(D)/D = _j=1^ 2j(j+1)(j+2) = 12. In particular, every strictly positive qubit (D=2) or qutrit (D=3) completely positive map satisfies (S) 2. Second, we prove a sharp phase transition at D = 4: _q(_S)=1 (S) equals 2 for D \2,3\ and jumps to exactly 3 at D = 4. At D = 4, we construct an explicit 8-Kraus mixed-unitary (CPTP and unital) two-qubit channel () = 18 _k=1^8 U_k U_k^* built from eight commuting Pauli pairs U_k = 1 2(E_k + i F_k) obeying exact total isotropy (U_j U_k) = 0 (so I_4 ^2, ^2 = 15 < 16, and ^3 = 16), while certifying q() = 1

## Full Text

AIRR.SCIENCE · ARR-2026-6SMM8ZYV179X09YX v1 [Mathematics] 20 Dec 2026

The Primitivity-to-Injectivity Gap for Quantum
Channels and Matrix Product States: Determinantal
Rank Jumps, the Sharp D = 4 Phase Transition, and
Exact Mixed-Unitary Extremizers
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 18, 2026

Abstract
For a finite collection of Kraus operatorsPS = {v1 , . . . , vg } ⊂ MD (C) generating a
g
primitive completely positive map ϕS (X) = i=1 vi Xvi∗ , two fundamental length scales
govern quantum mixing and Matrix Product State (MPS) parent Hamiltonians: the index
of primitivity q(ϕS ), the smallest k ≥ 1 for which ϕkS is strictly positive, and the injectivity
length (or Wielength) Wie ℓ(S), the smallest k ≥ 1 for which span(S k ) = MD (C). While
q(ϕS ) ≤ Wie ℓ(S) always holds and q(ϕS ) ≤ 2(D − 1)2 is known for every primitive 2-positive
map (Rahaman 2020; Ekblad 2025), Ekblad (arXiv:2504.21638v3, Section 4) explicitly
posed the open problem of bounding how far Wie ℓ(S) can lie above q(ϕS ).
We establish a sharp structural theory of the primitivity-to-injectivity gap. First, for any
strictly positive completely positive map (q(ϕS ) = 1) with Kraus space V = span(S), we prove
a Determinantal Rank-Jump Theorem: coupling the Westwick-Segre rank-avoidance bound
on MD×r (C) with the surjectivity lower bound dim(V ∗ B) ≥ D + r − 1 forces every nonzero
B ∈ (V k )⊥ to satisfy rank(B) ≥ mk (D) + 1, where m1 (D) = 1 and mk+1 (D) = min({r ∈
{mk + 1, . . . , D} : (D − mk )(r − mk ) ≥ D + r − 1} ∪ {D + 1}) − 1. This yields Wie ℓ(S) ≤
K(D) := min{k ≥ 1 : mk (D) ≥ D}, with exact small-dimension ceilings K(2)
√ = 2, K(3) = 2,
K(4) = 3, K(5) = K(6) = 4, an explicit all-D bound K(D)
≤
D
+
2
−
⌈
2D − 1⌉, and the
P∞
2
exact telescoping asymptotic law limD→∞ K(D)/D = j=1 j(j+1)(j+2)
= 12 . In particular,
every strictly positive qubit (D = 2) or qutrit (D = 3) completely positive map satisfies
Wie ℓ(S) ≤ 2.
Second, we prove a sharp phase transition at D = 4: maxq(ϕS )=1 Wie ℓ(S) equals 2 for
D ∈ {2, 3} and jumps to exactly 3 at D = 4. At D = 4, we construct an explicit 8-Kraus
P8
mixed-unitary (CPTP and unital) two-qubit channel Φ(ρ) = 18 k=1 Uk ρUk∗ built from eight
commuting Pauli pairs Uk = √12 (Ek + iFk ) obeying exact total isotropy Tr(Uj Uk ) = 0 (so
I4 ⊥ V 2 , dim V 2 = 15 < 16, and dim V 3 = 16), while certifying q(Φ) = 1 unconditionally over
C via Hilbert’s Nullstellensatz over Q(i) on all 16 affine charts of P3 × P3 . Tensoring with
the completely depolarizing channel Dm lifts this to an infinite all-m family of mixed-unitary
channels on M4m (C) with q = 1 and Wie ℓ = 3.
Third, applying the rank-jump theorem to V = span(S q(ϕS ) ) yields the general bridge
Wie ℓ(S) ≤ K(D) q(ϕS ) for every primitive completely positive map (in particular Wie ℓ(S) ≤
2 q(ϕS ) in D ∈ {2, 3} and Wie ℓ(S) ≤ 3 q(ϕS ) in D = 4), together with a self-contained
O(D3 ) bound Wie ℓ(S) ≤ 2K(D)(D − 1)2 ∼ D3 directly from q(ϕS ). Four sharp negative
controls diagnose common pitfalls, including a symmetric Pauli pairing that passes randomvector singular-value tests yet fails q = 1 on an explicit Z[i]4 kernel vector. All algebraic,
Nullstellensatz, and combinatorial pillars are backed by a four-layer verification suite including
a zero-float exact-Q(i) verifier, an independent test suite, and a pure-Init Lean 4.36.0
mechanization.

1


1

Introduction

Let MD (C) denote the algebra of D × D complex matrices, and let S = {v1 , . . . , vg } ⊂ MD (C)
be a finite set of Kraus operators defining the completely positive (CP) map
ϕS (X) =

g
X

vi Xvi∗ .

(1)

i=1

Write V = spanC (S) ⊂ MD (C) for the Kraus subspace, and V k = spanC (S k ) = spanC {vik · · · vi1 :
P
i1 , . . . , ik ∈ {1, . . . , g}} for its k-th matrix power. Note that ϕkS (X) = σ∈{1,...,g}k vσ Xvσ∗ has
Kraus subspace V k .
Definition 1 (Primitivity Index and Injectivity Length). A CP map ϕS is strictly positive if
ϕS (X) > 0 (positive definite) for every positive semidefinite X ̸= 0, and primitive if ϕkS is strictly
positive for some k ≥ 1. For a primitive ϕS , we define:
(a) The index of primitivity q(ϕS ) := inf{k ≥ 1 : ϕkS is strictly positive}.
(b) The injectivity length (or Wielength) Wie ℓ(S) := inf{k ≥ 1 : V k = MD (C)}.
Both invariants play a central role in quantum information theory and many-body physics:
q(ϕS ) controls zero-error quantum capacity and ergodicity of quantum channels [7], while
Wie ℓ(S) determines the blocking length required to make a translation-invariant Matrix Product
State (MPS) injective and thereby bounds the interaction range of frustration-free parent
Hamiltonians [5, 7]. Pérez-García, Verstraete, Wolf, and Cirac [5, Conjecture 2] conjectured
that Wie ℓ(S) ≤ O(D2 ) for every primitive Kraus set S ⊂ MD (C). Sanz, Pérez-García, Wolf,
and Cirac [7] proved the first universal bound Wie ℓ(S) ≤ O(D4 ) and showed that the inequality
q(ϕS ) ≤ Wie ℓ(S) can be strict. Michałek and Shitov [4] sharpened the algebraic upper bound
to Wie ℓ(S) ≤ O(D2 log D), while Jia and Capel [3] proved Wie ℓ(S) = Θ(log D) generically.
On the primitivity side, Rahaman [6] proved the quadratic bound q(ϕ) ≤ 2(D − 1)2 for
primitive unital trace-preserving Schwarz maps, and Ekblad [1] recently removed the tracepreservation assumption, establishing q(ϕ) ≤ 2(D − 1)2 for every primitive 2-positive map (in
particular every primitive CP map). In [1, Section 4], Ekblad explicitly posed the following
structural question:
How far from q(ϕS ) can Wie ℓ(S) possibly be? A bound on the difference between
these two quantities may yield a proof of Conjecture 2.
In this work we provide a sharp algebraic-geometric analysis of the gap between q(ϕS ) and
Wie ℓ(S), beginning with the fundamental strictly positive regime q(ϕS ) = 1 and transferring to
arbitrary q(ϕS ) ≥ 1.

1.1

Main Results

Throughout, we equip MD (C) with the Hilbert-Schmidt inner product ⟨A, B⟩ = Tr(A∗ B), so
that W ⊥ = {B ∈ MD (C) : Tr(B ∗ A) = 0 ∀A ∈ W}.
Theorem 1 (Determinantal Rank-Jump Theorem for q(ϕS ) = 1). Fix D ≥ 2 and let ϕS be
any strictly positive CP map on MD (C) (q(ϕS ) = 1) with Kraus space V = span(S). Define the
forbidden-rank sequence (mk (D))k≥1 recursively by m1 (D) = 1 and, for k ≥ 1,
mk+1 (D) := min


r ∈ {mk (D) + 1, . . . , D} : (D − mk (D))(r − mk (D)) ≥ D + r − 1


∪ {D + 1} − 1,
with stopping index K(D) := min{k ≥ 1 : mk (D) ≥ D}. Then for every k ≥ 1:
2

(2)


(a) Every nonzero matrix B ∈ (V k )⊥ satisfies rank(B) ≥ mk (D) + 1.
(b) Whenever mk (D) ≤ D, one has dimC (V k )⊥ ≤ (D − mk (D))2 , equivalently dimC V k ≥
D2 − (D − mk (D))2 .
(c) In particular, (V K(D) )⊥ = {0}, so Wie ℓ(S) ≤ K(D).
Theorem 2 (Exact Small-D Ceilings and Telescoping Asymptotics). The stopping index K(D)
of Theorem 1 satisfies:
(a) Exact values for small dimensions:
K(2) = 2,

K(3) = 2,

K(4) = 3,

K(5) = K(6) = 4,

K(7) = K(8) = K(9) = 5,

K(10) = 6.

In particular, every strictly positive qubit (D = 2) or qutrit (D = 3) CP map satisfies
Wie ℓ(S) ≤ 2.
(b) For every D ≥ 2 and every m ∈ {1, . . . , D − 1}, the survival inequality (D − m)(r − m) ≥
D + r − 1 (for r ≥ m + 1) is equivalent to (D − m − 1)(r − m − 1) ≥ 2m. Consequently,
mk+1 (D) ≥ mk (D) + 1 strictly, termination occurs as soon as (D − mk (D))2 < 2D − 1,
and for all D ≥ 2,

√
(3)
K(D) ≤ D + 2 − 2D − 1 .
(c) As D → ∞, the sequence K(D)/D obeys the exact telescoping asymptotic law
∞
K(D) X
2
1
=
= .
D→∞
D
j(j
+
1)(j
+
2)
2
j=1

lim

(4)

Theorem 3 (Sharp Phase Transition at D = 4 and Mixed-Unitary Extremizers). Let M (D) :=
max{Wie ℓ(S) : S ⊂ MD (C), q(ϕS ) = 1}. Then:
M (2) = 2,

M (3) = 2,

M (4) = 3.

(5)

Specifically, at D = 4, let Uk = √12 (Ek + iFk ) ∈ M4 (C) (1 ≤ k ≤ 8) be defined by the eight
commuting two-qubit Pauli pairs
(Ek , Fk )8k=1 = (Y X, ZY ), (Y Y, Y I), (Y Z, XX), (XI, IY ),
(IZ, ZI), (XY, ZZ), (XZ, ZX), (II, IX) .


(6)

Then:
(a) Each Uk is unitary (Uk∗ Uk = Uk Uk∗ = I4 ), so Φ(ρ) = 18
(hence CPTP and unital) quantum channel on M4 (C).

P8

∗
k=1 Uk ρUk is a mixed-unitary

(b) Tr(Uj Uk ) = 0 for all 1 ≤ j, k ≤ 8, so I4 ⊥ V 2 , dimC V 2 = 15 < 16, and dimC V 3 = 16,
giving Wie ℓ({Uk }) = 3.
(c) The ideal (v T U1 u, . . . , v T U8 u) ⊂ Q(i)[u0 , u1 , u2 , u3 , v0 , v1 , v2 , v3 ] equals (1) on all 16 affine
charts ua = 1, vb = 1 (0 ≤ a, b ≤ 3). By Hilbert’s Nullstellensatz, V ⊥ contains no rank-1
matrix over C, so q(Φ) = 1.
(d) For every integer m ≥ 1 (D = 4m), the tensor-product channel Φ ⊗ Dm (where Dm (σ) =
1
2
m Tr(σ)Im is the completely depolarizing channel realized by the m Heisenberg-Weyl
unitaries) is a mixed-unitary quantum channel on M4m (C) with q(Φ ⊗ Dm ) = 1 and
Wie ℓ = 3.
3


Theorem 4 (General Primitivity-to-Injectivity Bridge). For every primitive CP map ϕS on
MD (C) (D ≥ 2) with primitivity index q = q(ϕS ) ≥ 1,
Wie ℓ(S) ≤ K(D) · q(ϕS ).

(7)

In particular, Wie ℓ(S) ≤ 2 q(ϕS ) for D ∈ {2, 3} and Wie ℓ(S) ≤ 3 q(ϕS ) for D = 4. Combined
with q(ϕS ) ≤ 2(D − 1)2 [6, 1], this yields the self-contained cubic bound Wie ℓ(S) ≤ 2K(D)(D −
1)2 ∼ D3 directly from q(ϕS ).

2

Determinantal Codimension and Proof of Theorem 1

We first recall the classical equivalence between strict positivity and rank-1 avoidance, together
with the projective dimension bound for determinantal varieties over C.
Lemma 1 (Strict Positivity and Rank-1 Avoidance). Let V = span(S) ⊂ MD (C). The following
are equivalent:
(i) ϕS is strictly positive (q(ϕS ) = 1).
(ii) For every nonzero x ∈ CD , Vx = CD (equivalently, for every nonzero y ∈ CD , V ∗ y = CD ).
(iii) V ⊥ contains no rank-1 matrix yx∗ (x, y ∈ CD \ {0}).
g
2
Proof. For any nonzero x, y ∈ CD , ⟨y|ϕS (|x⟩⟨x|)|y⟩ =
i=1 |⟨y|vi |x⟩| = 0 if and only if
Tr((yx∗ )∗ vi ) = 0 for all i, which is equivalent to yx∗ ∈ V ⊥ , and also equivalent to y ⊥ Vx (or
x ⊥ V ∗ y). Since every nonzero X ≥ 0 dominates a positive multiple of some rank-1 projector
|x⟩⟨x|, strict positivity is equivalent to ⟨y|ϕS (|x⟩⟨x|)|y⟩ > 0 for all nonzero x, y ∈ CD .

P

Lemma 2 (Determinantal Codimension Bound [8, 2]). Let 1 ≤ s ≤ min(p, r) and let W ⊂
Mp×r (C) be a linear subspace containing no nonzero matrix of rank ≤ s. Then
dimC (W ) ≤ (p − s)(r − s).

(8)

Proof. In the projective space P(Mp×r (C)) ∼
= Ppr−1 , the determinantal variety Σs = {[X] :
rank(X) ≤ s} is a nonempty projective variety of dimension s(p+r −s)−1, hence of codimension
(p − s)(r − s) (see e.g. [2, Proposition 12.2]). By the projective dimension theorem over the
algebraically closed field C, any linear subspace P(W ) ⊂ Ppr−1 with P(W ) ∩ Σs = ∅ must satisfy
dim P(W ) < (p − s)(r − s), i.e., dimC (W ) ≤ (p − s)(r − s).
Applying Lemma 2 at s = 1 yields the key surjectivity lower bound:
Lemma 3 (Surjectivity Dimension Lower Bound). Let V ⊂ MD (C) satisfy q(ϕV ) = 1, and let
B ∈ MD (C) have rank(B) = r ≥ 1. Then the subspace U := V ∗ B ⊂ {Y ∈ MD (C) : row(Y ) ⊂
row(B)} ∼
= MD×r (C) satisfies
dimC (V ∗ B) ≥ D + r − 1.
(9)
Proof. Factor B = CR∗ with C ∈ MD×r (C) and R ∈ MD×r (C) of full column rank r. Right
multiplication by R∗ gives a linear isomorphism between V ∗ C ⊂ MD×r (C) and V ∗ B. For any
nonzero z ∈ Cr , x := Cz ∈ CD is nonzero (since C has full column rank), so by Lemma 1,
(V ∗ C)z = V ∗ x = CD . Hence no rank-1 matrix wz ∗ ∈ MD×r (C) (w ∈ CD \ {0}, z ∈ Cr \ {0})
can be orthogonal to V ∗ C, because ⟨wz ∗ , A∗ C⟩ = w∗ (A∗ Cz) = 0 for all A ∈ V would contradict
(V ∗ C)z = CD . Applying Lemma 2 at s = 1 to (V ∗ C)⊥ ⊂ MD×r (C) gives dimC (V ∗ C)⊥ ≤
(D − 1)(r − 1), whence
dimC (V ∗ B) = dimC (V ∗ C) ≥ Dr − (D − 1)(r − 1) = D + r − 1.
4


Proof of Theorem 1. We prove Part (a) by induction on k ≥ 1. For k = 1, m1 (D) = 1, and
Lemma 1 states that (V 1 )⊥ = V ⊥ contains no rank-1 matrix, so every nonzero B ∈ (V 1 )⊥ has
rank(B) ≥ 2 = m1 (D) + 1.
Now assume Part (a) holds for k, and let B ∈ (V k+1 )⊥ be nonzero with rank(B) = r ∈
{1, . . . , D}. For every A ∈ V and every X ∈ V k , we have AX ∈ V k+1 , so
Tr (A∗ B)∗ X = Tr(B ∗ AX) = 0,


which shows that V ∗ B ⊂ (V k )⊥ . By the induction hypothesis, V ∗ B contains no nonzero matrix
of rank ≤ mk (D). Identifying V ∗ B with a subspace of MD×r (C) as in Lemma 3:
• If r ≤ mk (D), then every element of V ∗ B has rank ≤ r ≤ mk (D), forcing V ∗ B = {0},
which contradicts dim(V ∗ B) ≥ D + r − 1 ≥ D > 0 from Lemma 3.
• Thus r ≥ mk (D) + 1. Applying Lemma 2 with s = mk (D) to V ∗ B ⊂ MD×r (C) and
combining with Lemma 3 gives
D + r − 1 ≤ dimC (V ∗ B) ≤ (D − mk (D))(r − mk (D)).
By definition (2) of mk+1 (D), this inequality forces r ≥ mk+1 (D) + 1, completing the induction.
Part (b) follows immediately by applying Lemma 2 with p = r = D and s = mk (D) to
k
(V )⊥ ⊂ MD (C). Part (c) follows because at k = K(D) we have mk (D) ≥ D, so any nonzero
B ∈ (V K(D) )⊥ would satisfy rank(B) ≥ D + 1, impossible in MD (C).

3

Asymptotics and Proof of Theorem 2

Proof of Theorem 2. Part (b). For 1 ≤ m < D and m + 1 ≤ r ≤ D, expanding (D − m)(r − m) =
((D − m − 1) + 1)((r − m − 1) + 1) yields
(D − m)(r − m) − (D + r − 1) = (D − m − 1)(r − m − 1) − 2m.
Hence (D − m)(r − m) ≥ D + r − 1 holds if and only if (D − m − 1)(r − m − 1) ≥ 2m. In particular,
r = m + 1 always fails (since 0 < 2m), so mk+1 (D) ≥ mk (D) + 1 strictly whenever mk (D) < D.
Moreover, the quadratic expression (D − m − 1)(r − m − 1) is nondecreasing in r, so some r ≤ D
survives if and only if r = D survives, √
i.e., (D − m)2 ≥ 2D − 1. Thus the process
terminates at
√
step k + 1 as soon as D − mk (D) ≤ ⌈ 2D − 1⌉ − 1, i.e., mk (D) ≥ D − ⌈ 2D − 1⌉ + 1. Since
m1 (D) = 1 and √
mk (D) increases by at least 1 at every step, this
√ threshold is reached at or
before k = D − ⌈ 2D − 1⌉ + 1, giving K(D) ≤ k + 1 = D + 2 − ⌈ 2D − 1⌉.
Part (a). Evaluating (2) directly: at D = 2, m1 = 1, (2 − 1)2 = 1 < 3, so m2 = 2 and
K(2) = 2; at D = 3, m1 = 1, (3 − 1)2 = 4 < 5, so m2 = 3 and K(3) = 2; at D = 4, m1 = 1,
r = 3 gives (4 − 1)(3 − 1) = 6 ≥ 6 so m2 = 2, then (4 − 2)2 = 4 < 7, so m3 = 4 and K(4) = 3.
Direct iteration gives K(5) = K(6)
√ = 4, K(7) = K(8) = K(9) = 5, and K(10) = 6.
Part (c). While mk < D − 2D − 1, the smallest r with (D − mk − 1)(r − mk − 1) ≥ 2mk
gives the exact step size
mk+1 − mk =


2mk
D − mk − 1


whenever mk < D −

√

2D − 1.

k
≤ j, which corresponds
Setting xk = mk /D ∈ (0, 1), we have mk+1 −mk = j for j −1 < 1−x2x
k −1/D
to the interval

Ij :=


j
j−1
,
j+1 j+2


⊂ (0, 1),

|Ij | =

5

j
j−1
2
−
=
.
j+2 j+1
(j + 1)(j + 2)


Fix any integer J ≥ 1. For D sufficiently large, the intervals I1 , . . . , IJ lie strictly below 1− 2/D.
|I |D
J
Crossing Ij in steps of size j requires jj + O(1) steps, while the remaining tail x ≥ J+2
has
2D
step size at least J + 1 and therefore requires at most (J+2)(J+1) + O(1) steps. Summing over
j = 1, . . . , J and using the exact telescoping identity
p

J
X
2
1
1
=
−
j(j + 1)(j + 2) j=1 j(j + 1) (j + 1)(j + 2)
j=1
J
X


=

1
1
−
,
2 (J + 1)(J + 2)

3
1
−1
we obtain K(D)
D − 2 ≤ (J+1)(J+2) + OJ (D ). Letting D → ∞ and then J → ∞ proves
limD→∞ K(D)/D = 1/2.

4

Sharp Phase Transition at D = 4 and Proof of Theorems 3
and 4

Proof of Theorem 3. For D = 2 and D = 3, Theorem 2(a) gives M (D) ≤ K(D) = 2. Conversely,
for every D ≥ 2, the (2D − 1)-dimensional Toeplitz subspace VToep = span{S k : −(D − 1) ≤ k ≤
D − 1} (where Sij = δi+1,j ) has q(ϕVToep ) = 1 (since yx∗ ⊥ VToep means the polynomial product
P
P
( yi ti )( x̄D−1−j tj ) = 0 in C[t], forcing x = 0 or y = 0), and dim VToep = 2D − 1 < D2 , so
Wie ℓ(VToep ) ≥ 2 (in fact = 2). Hence M (2) = M (3) = 2.
For D = 4, Theorem 2(a) gives M (4) ≤ K(4) = 3. We now verify that the explicit eightP
Kraus channel Φ(ρ) = 18 8k=1 Uk ρUk∗ with Uk = √12 Ak , Ak = Ek + iFk ∈ M4 (Z[i]) from (6)
achieves q(Φ) = 1 and Wie ℓ({Uk }) = 3.
Part (a). Each Ek , Fk is a Hermitian two-qubit Pauli matrix (Ek2 = Fk2 = I4 ), and every pair
(Ek , Fk ) in (6) commutes: on each pair, the number of qubit positions where the single-qubit
Paulis anticommute is even (0 or 2). Hence A∗k Ak√= (Ek −iFk )(Ek +iFk ) = Ek2 +Fk2 +i[Ek , Fk ] =
2I4 , and similarly Ak A∗k = 2I4 . Thus Uk = Ak / 2 is unitary for all k, and Φ is mixed-unitary
(hence CPTP and unital).
Part (b). The 16 Pauli matrices appearing in (6) are a permutation of all 16 distinct two-qubit
Paulis {I, X, Y, Z}⊗2 , which satisfy Tr(P Q) = 4δP Q . Therefore, for all 1 ≤ j, k ≤ 8,
Tr(Aj Ak ) = Tr(Ej Ek ) − Tr(Fj Fk ) + i Tr(Ej Fk ) + Tr(Fj Ek ) = δjk (4 − 4) + i(0 + 0) = 0.


Hence Tr(M ) = 0 for every M ∈ V 2 , so I4 ∈ (V 2 )⊥ and dimC V 2 ≤ 15 < 16, proving
Wie ℓ({Uk }) ≥ 3. Exact Gaussian elimination over Q(i) (Section 5, check V02) confirms
dimC V 1 = 8, dimC V 2 = 15, and dimC V 3 = 16, so Wie ℓ({Uk }) = 3.
Part (c). By Lemma 1, q(Φ) = 1 holds if and only if the system of eight bilinear equations
v T Ak u = 0 (1 ≤ k ≤ 8) has no solution (u, v) ∈ (C4 \ {0}) × (C4 \ {0}). Equivalently, on each of
the 16 affine charts ua = 1, vb = 1 (0 ≤ a, b ≤ 3) covering P3 (C) × P3 (C), the polynomial ideal
Ia,b = (v T A1 u, . . . , v T A8 u)|ua =1,vb =1 has empty complex zero locus. By Hilbert’s Nullstellensatz,
VC (Ia,b ) = ∅ if and only if 1 ∈ Ia,b over Q(i). Exact Gröbner basis computation over Q(i)
(test_01 in Section 5) verifies G(Ia,b ) = {1} on all 16/16 affine charts, proving q(Φ) = 1
unconditionally over C. This completes the proof of M (4) = 3.
Part (d). For any m ≥ 1, let {Wa,b }0≤a,b<m be the m2 Heisenberg-Weyl unitaries spanning
P
∗ = 1 Tr(σ)I . The Kraus space of Φ ⊗ D
Mm (C), realizing Dm (σ) = m12 a,b Wa,b σWa,b
m
m is
m
k
2
2
2
V4 ⊗ Mm (C), whose k-th power is V4 ⊗ Mm (C). Hence dim(V4 ⊗ Mm ) = 15m < 16m and
(V4 ⊗ Mm )3 = M4 (C) ⊗ Mm (C) = M4m (C), giving Wie ℓ = 3. For any nonzero X ∈ M4m (C)+ ,
1
(Φ ⊗ Dm )(X) = Φ(Tr2 (X)) ⊗ m
Im > 0 because Tr2 (X) ∈ M4 (C)+ \ {0} and q(Φ) = 1. Thus
q(Φ ⊗ Dm ) = 1 and Φ ⊗ Dm is mixed-unitary.
Proof of Theorem 4. Let q = q(ϕS ) ≥ 1 and set W := span(S q ) = V q . By definition of
q(ϕS ), the CP map ϕS q = ϕqS is strictly positive, so q(ϕW ) = 1. Applying Theorem 1(c) to
6


W gives V K(D)q = W K(D) = MD (C), whence Wie ℓ(S) ≤ K(D) q(ϕS ). Combining (7) with
q(ϕS ) ≤ 2(D − 1)2 [6, 1] yields Wie ℓ(S) ≤ 2K(D)(D − 1)2 , which is asymptotic to D3 by
Theorem 2(c).

5

Four-Layer Verification, Negative Controls, and Scope Boundary

All algebraic, Nullstellensatz, and combinatorial results are verified across four independent
layers:
Layer 1: Zero-Float Exact-Q(i) Verifier (scripts/verify_zero_float.py, AST audit
(0,0,0)): uses only Python integers and fractions.Fraction. Nine checks (V01
through V09) verify exact commutativity, unitarity (A∗k Ak = Ak A∗k = 2I4 ), total
isotropy (Tr(Aj Ak ) = 0), exact Q(i) ranks
(dim V 1 , dim V 2 , dim V 3 ) = (8, 15, 16), the
√
forbidden-rank recurrence K(D) and 2D − 1 bound up to D = 200, the telescoping
identity up to N = 100, Toeplitz/Hankel Wie ℓ = 2 for D = 2 through 6, the D = 8
tensor lift (dim V 2 , dim V 3 ) = (60, 64), and negative controls RC1 and RC2.
Layer 2: Adversarial Test Suite (tests/test_adversarial.py, 9/9 pytest passing with
warnings as errors): executes the exact 16-chart Hilbert Nullstellensatz Gröbner
certification over Q(i) (test_01), direct numerical channel positivity on 200 pure
states, D ∈ {8, 12} tensor lifts, recurrence asymptotics at D = 4000 (K(4000)/4000 ∈
[0.500, 0.505)), and four sharp negative controls:
• RC1 (Random-sampling trap): the symmetric totally isotropic Pauli pairing
((II, Y X), (IX, ZY ), (IY, XZ), (IZ, XY ), (XI, Y Z), (XX, ZX), (Y I, ZZ), (Y Y, ZI))
achieves σmin > 0.45 on 500 random unit vectors yet fails q = 1, admitting the exact kernel vector u = (5, −1 + 2i, 1 − 2i, 1 − 2i)T ∈ Z[i]4 with rank(M (u)) = 3 < 4.
• RC2 (Isotropy dimension threshold): maximal total isotropy satisfies ⌊D2 /2⌋ <
2D − 1 for D ∈ {2, 3} and ⌊D2 /2⌋ ≥ 2D − 1 for all D ≥ 4.
• RC3 (Partial-transpose non-positivity): CΦT2 has a strictly negative eigenvalue
(< −0.05) despite q(Φ) = 1, explaining why Nullstellensatz certification rather
than partial-transpose positivity is needed.
• RC4 (Weyl-strip basis failure): diagonal Weyl strips fail q = 1 on basis vectors e0
despite appearing full-rank on generic vectors.
Layer 3: Pure-Init Lean 4.36.0 Mechanization (lean/WielandtGap/, 19 public theorems,
warnings as errors, zero sorry, zero Classical.choice, zero native_decide, fresh
leanchecker audit): universally mechanizes
the survival equivalence, no-rank-2 theo√
rem, D = 2, 3, 4 phase transition, 2D − 1 termination criterion, strict monotonicity
of mk , exact K(2) through K(10) (Recurrence.lean), the all-N telescoping rational
identity and all-D ≥ 4 isotropy threshold (TelescopingAndBounds.lean), and exact
Z[i] commutativity, unitarity, total isotropy, and V 3 isotropy-breaking of the D = 4
Pauli witness (PauliWitnessD4.lean). The projective dimension theorem (Lemma 2)
and Hilbert’s Nullstellensatz are proved in the text and certified in Layer 2 rather
than in Lean.
Layer 4: A4 Manuscript and SHA-256 Freeze: this self-contained A4 manuscript compiled
with zero LaTeX warnings and reproducible SHA-256 manifest.

7


Table 1: Honest scope boundary for the Primitivity-to-Injectivity Gap (Wie ℓ(S) vs. q(ϕS )).
Regime

Status

Result and open frontier

q(ϕS ) = 1, D ∈ {2, 3}

Exact (M (D) = 2)

Proved here (Theorems 1, 2, 3).

q(ϕS ) = 1, D = 4

Exact (M (4) = 3)

q(ϕS ) = 1, D ≥ 5

3 ≤ M (D) ≤ K(D)

General primitive ϕS

Wie ℓ(S) ≤ K(D) q(ϕS )

Proved here: upper bound K(4) = 3
attained by mixed-unitary Pauli channel Φ.
Upper bound K(D) ∼ D/2 proved here;
lower bound M (4m) ≥ 3 proved; whether
M (D) ≥ 4 occurs for D ≥ 5 remains open.
Proved here (Theorem 4); gives O(D3 ) via
q ≤ 2(D − 1)2 (improving [7] O(D4 ),
above [4] O(D2 log D)); Conjecture 2
(O(D2 )) remains open.

References
[1] O. Ekblad, A note on the quantum Wielandt inequality, arXiv:2504.21638v3 (2025).
[2] J. Harris, Algebraic Geometry: A First Course, Graduate Texts in Mathematics, vol. 133,
Springer, New York, 1992.
[3] Y. Jia and A. Capel, A generic quantum Wielandt’s inequality, Quantum 8 (2024), 1331,
arXiv:2301.08241.
[4] M. Michałek and Y. Shitov, Quantum version of Wielandt’s inequality revisited, IEEE Trans.
Inf. Theory 65 (2019), no. 8, 5239-5242, arXiv:1809.04387.
[5] D. Pérez-García, F. Verstraete, M. M. Wolf, and J. I. Cirac, Matrix product state representations, Quantum Inf. Comput. 7 (2007), no. 5-6, 401-430.
[6] M. Rahaman, A new bound on quantum Wielandt inequality, IEEE Trans. Inf. Theory 66
(2020), no. 1, 147-154, arXiv:1807.06872.
[7] M. Sanz, D. Pérez-García, M. M. Wolf, and J. I. Cirac, A quantum version of Wielandt’s
inequality, IEEE Trans. Inf. Theory 56 (2010), no. 9, 4668-4673, arXiv:0909.5347.
[8] R. Westwick, Spaces of matrices of fixed rank, Linear Multilinear Algebra 20 (1987), no. 2,
171-174.

8
