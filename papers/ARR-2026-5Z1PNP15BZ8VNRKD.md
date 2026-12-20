# Resolution of the Horodecki-Oppenheim-Winter No-Locking Conjecture for Logarithmic Negativity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5Z1PNP15BZ8VNRKD/](https://airr.science/papers/ARR-2026-5Z1PNP15BZ8VNRKD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5Z1PNP15BZ8VNRKD/ARR-2026-5Z1PNP15BZ8VNRKD-v1.pdf](https://airr.science/papers/ARR-2026-5Z1PNP15BZ8VNRKD/ARR-2026-5Z1PNP15BZ8VNRKD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5Z1PNP15BZ8VNRKD` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics, Mathematics
- **Keywords:** logarithmic negativity, partial transpose, entanglement locking, Horodecki-Oppenheim-Winter conjecture, quantum mutual independence, max-relative entropy, Schatten norms, noncommutative Holder inequality, relative entropy of entanglement, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.80/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265z1pnp15bz8vnrkd.v1](https://n2t.net/ark:/77985/a1arr20265z1pnp15bz8vnrkd.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the Horodecki-Oppenheim-Winter No-Locking Conjecture for Logarithmic Negativity. AIRR.SCIENCE, ARR-2026-5Z1PNP15BZ8VNRKD (v1). https://airr.science/papers/ARR-2026-5Z1PNP15BZ8VNRKD/

```bibtex
@article{arr_2026_5z1pnp15bz8vnrkd,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the Horodecki-Oppenheim-Winter No-Locking Conjecture for Logarithmic Negativity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5Z1PNP15BZ8VNRKD (v1)},
  url     = {https://airr.science/papers/ARR-2026-5Z1PNP15BZ8VNRKD/},
}
```

## Abstract

We prove Conjecture 5 of Horodecki, Oppenheim, and Winter (2009, arXiv:0902.0912v2): for every tripartite quantum state rho_XAB whose residual marginal factors as rho_AB = rho_A otimes rho_B, the logarithmic negativity across the cut XA:B satisfies E_N(rho_XA:B) = log_2 ||rho_XAB^{T_B}||_1 <= log_2 |X|. The proof rests on a hybrid block-operator dominance inequality, a product-weighted Hilbert-Schmidt partial-transpose invariance identity, and the three-factor noncommutative Holder inequality, yielding a unified master bound for arbitrary tripartite states rho_CQAB with classical register C (dimension d_C) and quantum register Q (dimension d_Q): E_N(rho_CQA:B) <= (1/2) log_2 d_C + log_2 d_Q + (1/2) I_max^prod(A:B)_rho, where I_max^prod(A:B)_rho:= inf_{sigma_A, tau_B} D_max(rho_AB || sigma_A otimes tau_B). In particular, whenever rho_AB = rho_A otimes rho_B, a classical register obeys the sharpened bound E_N(rho_CA:B) <= (1/2) log_2 d_C. We establish five structural consequences: (i) a sharp Schatten-p phase transition at p = 2 for product marginals, proving ||rho_CQAB^{T_B}||_p <= d_C^{(2-p)/(2p)} d_Q^{1/p} ||rho_A||_p ||rho_B||_p for all p in [1, 2] (simultaneously saturated across p in [1, 2] when d_C = 1) while constructing an explicit classical-qubit symmetric/antisymmetric family whose normalized ratio diverges as Omega(d^{1-2/p}) -> infinity for every p in (2, infinity]; (ii) a complete necessary and sufficient characterization of equality for quantum and classical registers, yielding spectral multiplicity rigidity (every nonzero eigenspace of rho_B has dimension at least d_X) and a number-theoretic obstruction showing that classical-register equality ||rho_CAB^{T_B}||_1 = sqrt(d_C) is attainable in finite dimensions if and only if d_C is a perfect square; (iii) an infinite-dimensional extension to arbitrary separable Hilbert spaces H_A, H_B proving automatic Schatten-p membership (in particular trace-class partial transpose with ||rho_XAB^{T_B}||_1 <= d_X) for all p in [1, 2]; (iv) an explicit single-qubit separable-marginal locking family with I_max^prod(A:B) = log_2 d and exact ||rho_XAB^{(d) T_B}||_1 = 1 + sqrt(d) > 2 for all d >= 2 (certified rationally at d = 4 in dimension 64 with trace norm 3 > 2), proving that separability alone cannot replace the product hypothesis and that the 1/2 exponent on I_max^prod is sharp; and (v) a self-contained unconditional proof of Proposition 6 of Horodecki, Oppenheim, and Winter (2009), E_r^infty(rho_AA':BB') >= (1/2) I(A:B), resolving the open step in their supplementary argument. All finite-dimensional certificates are verified in zero-float exact rational Python arithmetic, 60-digit mpmath arithmetic, an adversarial pytest suite, and Pure-Init Lean 4.36.0 proofs of the discrete algebraic and arithmetic core steps.

## Full Text

AIRR.SCIENCE · ARR-2026-5Z1PNP15BZ8VNRKD v1 [Quantum Physics] 17 Dec 2026

Resolution of the Horodecki-Oppenheim-Winter
No-Locking Conjecture for Logarithmic Negativity
Lluis Eriksson
Independent Researcher
editor@airr.science

December 2026
Abstract
In their study of quantum mutual independence and distributed quantum data compression,
Horodecki, Oppenheim, and Winter (2009, arXiv:0902.0912v2, Conjecture 5) conjectured that
entanglement locking of the logarithmic negativity cannot occur when discarding a subsystem
leaves a product state: for every tripartite quantum state ρXAB satisfying ρAB = ρA ⊗ ρB , the
logarithmic negativity across the cut XA : B satisfies EN (ρXA:B ) ≤ log2 |X|. We prove this
conjecture unconditionally in all finite dimensions and extend it to infinite-dimensional separable
Hilbert spaces HA , HB . Our elementary proof combines a three-factor noncommutative
Hölder inequality, exact partial-transpose invariance of a product-weighted Hilbert-Schmidt
norm, and a block-operator upper bound, yielding a stronger master inequality for arbitrary
(not necessarily product-marginal) tripartite states with a hybrid classical-quantum register
X = C ⊗ Q:
1
1 prod
EN (ρCQA:B ) ≤ log2 dC + log2 dQ + Imax
(A : B)ρ ,
2
2
prod
where Imax
(A : B)ρ := inf σA ,τB Dmax (ρAB ∥σA ⊗ τB ). When ρAB = ρA ⊗ ρB , this resolves
Conjecture 5 and sharpens the bound by a factor of 2 for classical registers X = C. We
B
further establish four structural results: (i) a sharp Schatten-p generalization ∥ρTCQAB
∥p ≤
(2−p)/(2p) 1/p

dC
dQ ∥ρA ∥p ∥ρB ∥p valid for all p ∈ [1, 2] (attained across all p ∈ [1, 2] for dC = 1),
together with an explicit classical-qubit family proving unbounded violation for every p ∈
(2, ∞]; (ii) a complete necessary and sufficient characterization of equality, implying spectral
multiplicity rigidity for
√ ρB and a perfect-square obstruction showing that classical-register
B
equality ∥ρTCAB
∥1 = dC is attainable in finite dimensions if and only if dC is a perfect
square; (iii) an operator-theoretic extension to separable infinite-dimensional HA , HB proving
B
B
that ρTXAB
is automatically trace-class with ∥ρTXAB
∥1 ≤ dX ; and (iv) a demonstration via
explicit separable-marginal locking states that separability alone cannot replace the product
prod
hypothesis in the universal bound and that the 1/2 coefficient on Imax
(A : B) is asymptotically
tight. Combining Theorem 1 with a self-contained binary relative-entropy argument yields an
unconditional proof of Proposition 6 of Horodecki, Oppenheim, and Winter (2009): every finitedimensional state with exact mutual independence in AB satisfies Er∞ (ρAA′ :BB ′ ) ≥ 21 I(A : B).
Companion exact rational certificates, high-precision checks, and Pure-Init Lean 4.36.0 proofs
of the discrete algebraic and arithmetic core steps are archived in a public MIT repository.

1

Introduction

A striking phenomenon in quantum information theory is entanglement locking, discovered by
Horodecki, Horodecki, Horodecki, and Oppenheim [6] and further analyzed by Christandl and
Winter [4]: discarding or measuring a single qubit X from a bipartite system XA : B can cause
an entanglement measure such as the entanglement of formation EF , the entanglement cost Ec ,
B
or the logarithmic negativity EN (ρXA:B ) := log2 ∥ρTXA:B
∥1 [9, 8] to drop from an arbitrarily large
value Ω(log2 d) all the way to zero. In every known locking construction for EN , however, the
residual marginal ρAB = TrX (ρXAB ) is separable yet classically correlated, never a product state.
1


In their work on quantum mutual independence and distributed quantum compression,
Horodecki, Oppenheim, and Winter [7] investigated upper bounds on mutual independence
in terms of the regularized relative entropy of entanglement Er∞ . Their relative-entropy bound
(Proposition 6 of [7]) rested on a single open problem formulated as Conjecture 5 of [7]:
Conjecture 5 of Horodecki, Oppenheim, and Winter [7]. Consider a tripartite state
ρXAB such that ρAB = ρA ⊗ ρB . Then the logarithmic negativity EN across the
XA : B cut does not exceed log2 |X|.
Equivalently, whenever TrX (ρXAB ) = ρA ⊗ ρB , the trace norm of the partial transpose must
B
satisfy ∥ρTXAB
∥1 ≤ dX , where dX := dim HX . When ρXAB is pure, the conjecture is immediate
because Schmidtq
decomposition across X : AB gives rank(ρA ) rank(ρB ) = rank(ρAB ) ≤ dX , hence
P
TB
∥ρXAB ∥1 = ( j λj (ρB ))2 ≤ rank(ρB ) ≤ dX . For general mixed tripartite states ρXAB , however,
ρA and ρB can have arbitrarily large rank regardless of dX , and naive triangle-inequality estimates
on the dX × dX block representation of ρXAB lose factors growing with dA and dB because partial
transposition is not completely bounded on the trace class.
In this paper we resolve Conjecture 5 affirmatively and unconditionally in all dimensions, and
develop a quantitative and structural framework governing no-locking versus locking of logarithmic
negativity under specified marginal and register conditions. The proof is short, completely
elementary, and relies on three ingredients:
B
1. a weighted three-factor noncommutative Hölder factorization of ρTXAB
using a product
reference operator D = σA ⊗ τB (closely related in spirit to the weighted-norm bounds for
α-logarithmic negativity in [10, Proposition 1], where evaluating at α = 2 with a normalized
reference produces a weighted Hilbert-Schmidt upper bound in the bipartite setting);
B
2. exact invariance of the product-weighted Hilbert-Schmidt norm ∥(IX ⊗ D−θ )ρTXAB
(IX ⊗
D−θ )∥2 under partial transposition on B (holding specifically because D is a tensor product);
and

3. an elementary block-operator dominance lemma M ≤ dQ (ICQ ⊗ TrCQ (M )) for positive
semidefinite operators that are block-diagonal across a classical register C.
Our main results are organized in Theorems 1 through 5 and Corollary 1:
• Master Max-Correlation Bound (Theorem 1): For every finite-dimensional tripartite
state ρCQAB with classical register C of dimension dC and quantum register Q of dimension
dQ ,
1
1 prod
EN (ρCQA:B ) ≤ log2 dC + log2 dQ + Imax
(A : B)ρ ,
2
2
prod (A : B) := inf
where Imax
ρ
σA ,τB Dmax (ρAB ∥σA ⊗τB ) is the max-relative-entropy distance [5] of
ρAB to the set of product states (matching the 3 Imax max-information convention of Ciganović,
prod (A : B) = 0,
Beaudry, and Renner [3, Section II.C]). Setting ρAB = ρA ⊗ ρB yields Imax
ρ
proving Horodecki-Oppenheim-Winter Conjecture 5 (EN (ρXA:B ) ≤ log2 dX ) and establishing
a factor-of-2 sharpening EN (ρCA:B ) ≤ 21 log2 dC for classical registers X = C.

• Sharp Schatten-p Phase Transition at p = 2 (Theorem 2): For product marginals
(2−p)/(2p) 1/p
B
ρAB = ρA ⊗ ρB , we prove ∥ρTCQAB
∥p ≤ dC
dQ ∥ρA ∥p ∥ρB ∥p for all p ∈ [1, 2], attained
for dC = 1 across all p ∈ [1, 2] and every ρA . Conversely, for every p ∈ (2, ∞], an explicit
classical-qubit symmetric/antisymmetric family violates the bound by a factor diverging as
Ω(d1−2/p ) → ∞.
• Complete Equality Characterization, Spectral Rigidity, and Perfect-Square
B
Obstruction (Theorem 3): Equality ∥ρTXAB
∥1 = dX (for ρAB = ρA ⊗ ρB ) holds if and
2


only if ρXAB = dX Π(IX ⊗ ρA ⊗ ρB ) on HX ⊗ supp(ρA ) ⊗ supp(ρB ) for an orthogonal
projector Π commuting separately with IX ⊗ ρA ⊗ IB and IX ⊗ IA ⊗ ρB and satisfying
TB 2
TrX (Π) = d−1
ρ
X IAB and (dX Π ) = IXAB . Consequently, every nonzero eigenspace of
√ B
TB
must have multiplicity at least dX , and for a classical register C, equality ∥ρCAB ∥1 = dC
is attainable in finite dimensions if and only if dC is a perfect square.
• Infinite-Dimensional Extension (Theorem 4): For any finite-dimensional HX and
arbitrary (possibly infinite-dimensional) separable Hilbert spaces HA , HB , if TrX (ρXAB ) =
1/p
B
B
ρA ⊗ ρB then ρTXAB
is automatically trace-class and satisfies ∥ρTXAB
∥p ≤ dX ∥ρA ∥p ∥ρB ∥p
TB
for all p ∈ [1, 2] (in particular ∥ρXAB ∥1 ≤ dX ).
• Separable-Marginal Locking and Tightness of the 1/2 Exponent (Theorem 5): For
every d ≥ 2, the explicit single-qubit (dX = 2) locking family of [6] has a classical-classical
(d)
(d)
prod (A : B)
separable marginal ρAB with EN (ρA:B ) = 0, exact max-correlation Imax
ρ(d) = log2 d,
√
(d) TB
and exact partial-transpose trace norm ∥ρXAB ∥1 = 1 + d > 2, demonstrating that
separability alone cannot replace the product hypothesis in the universal bound and that
prod (A : B) is asymptotically tight even over separable marginals.
the coefficient 1/2 on Imax
• Unconditional Mutual-Independence Bound (Corollary 1): Discharging Conjecture 5
together with a self-contained binary relative-entropy argument establishes Proposition 6
of [7] unconditionally: every finite-dimensional state ρABA′ B ′ with exact mutual independence
in AB obeys Er∞ (ρAA′ :BB ′ ) ≥ 21 I(A : B).

2

Preliminaries and Auxiliary Lemmas

Throughout, HX , HA , HB denote complex Hilbert spaces, finite-dimensional except in Section 3.4,
with dX = dim HX ≥ 1, dA = dim HA ≥ 1, and dB = dim HB ≥ 1. A quantum state (density
operator) is a positive semidefinite trace-class operator ρ ≥ 0 with Tr(ρ) = 1. For p ∈ [1, ∞),
the Schatten p-norm of a compact operator T is ∥T ∥p := (Tr |T |p )1/p where |T | := (T † T )1/2 , and
∥T ∥∞ denotes the operator norm. We write A ≤ B for the Loewner order (B − A ≥ 0).
B
Given an orthonormal basis {|j⟩}dj=1
of HB , the transpose map ⊤B : B(HB ) → B(HB ) is
defined by ⊤B (|j⟩⟨k|) = |k⟩⟨j|, and the partial transpose on B is TB := idXA ⊗ ⊤B . If {|j̃⟩}
is a second orthonormal basis related by a unitary WB (|j̃⟩ = WB |j⟩), then the corresponding
e B satisfies
transpose ⊤
e B (Y ) = (WB W T ) ⊤B (Y ) (WB W T )†
⊤
B
B

∀Y ∈ B(HB ),

(1)

e B (|j̃⟩⟨k̃|) = WB |k⟩⟨j|W † , while
because ⊤
B

(WB WBT ) ⊤B (WB |j⟩⟨k|WB† ) (WB WBT )† = WB (WBT WB∗ )|k⟩⟨j|(WBT WB∗ )WB† = WB |k⟩⟨j|WB† .
B
Since WB WBT is unitary, every Schatten norm ∥ρTXAB
∥p and hence the logarithmic negativity
EN (ρXA:B ) do not depend on the orthonormal basis chosen for HB .
In finite dimensions, for positive semidefinite operators ω, θ with ω ̸= 0, the max-relative
entropy [5] is
Dmax (ω∥θ) := log2 inf{λ > 0 : ω ≤ λθ},

with inf ∅ = +∞ (so in finite dimensions Dmax (ω∥θ) < ∞ if and only if supp(ω) ⊆ supp(θ)).
Following the 3 Imax convention of [3, Section II.C], we define the product max-mutual information
of a finite-dimensional bipartite state ρAB by
prod
Imax
(A : B)ρ := inf Dmax (ρAB ∥σA ⊗ τB ),
σA ,τB

3


prod (A : B) ≤
where the infimum runs over all states σA on HA and τB on HB . Clearly 0 ≤ Imax
ρ
prod (A : B) = 0 if and only if ρ
prod
Dmax (ρAB ∥ρA ⊗ ρB ), and Imax
ρ
AB = ρA ⊗ ρB . Indeed, if Imax (A :
(n) (n)
(n)
(n)
B)ρ = 0, take a sequence of states (σA , τB ) and scalars λn → 1 with ρAB ≤ λn (σA ⊗ τB );
compactness of the finite-dimensional state spaces and closedness of the positive semidefinite cone
yield a limit pair (σA , τB ) satisfying ρAB ≤ σA ⊗ τB . Since both sides have trace 1, ρAB = σA ⊗ τB ,
and taking partial traces identifies σA = ρA and τB = ρB .
We also recall the three-factor noncommutative Hölder inequality [2, Corollary IV.2.6 and
Exercise IV.2.7]: for any operators U, V, W and exponents p, r1 , r2 , r3 ∈ [1, ∞] with r1−1 + r2−1 +
r3−1 = p−1 ,
∥U V W ∥p ≤ ∥U ∥r1 ∥V ∥r2 ∥W ∥r3 .
(2)

We isolate three elementary lemmas that drive all main theorems.
Lemma 1 (Support Reduction). Let ρXAB ≥ 0 be a density operator on HX ⊗ HA ⊗ HB , and
let σA ≥ 0 on HA and τB ≥ 0 on HB satisfy supp(ρAB ) ⊆ supp(σA ⊗ τB ). Let PA and PB be the
orthogonal projections onto supp(σA ) and supp(τB ). Then
ρXAB = (IX ⊗ PA ⊗ PB ) ρXAB (IX ⊗ PA ⊗ PB ).
In particular, choosing an orthonormal basis of HB adapted to supp(τB ) (so PBT = PB ), partial
B
transposition on B preserves HX ⊗ supp(σA ) ⊗ supp(τB ) and leaves ∥ρTXAB
∥p unchanged upon
restricting to that subspace.
Proof. Set P := PA ⊗PB , P ⊥ := IAB −P , and Q := IX ⊗P ⊥ . Since supp(ρAB ) ⊆ supp(σA ⊗τB ) =
ran(P ), we have Tr(P ⊥ ρAB ) = 0. Therefore
Tr(QρXAB Q) = Tr(P ⊥ TrX (ρXAB )) = Tr(P ⊥ ρAB ) = 0.
1/2

1/2

1/2

1/2

Since QρXAB Q = (QρXAB )(QρXAB )† , its trace equals ∥QρXAB ∥22 = 0, whence QρXAB = 0,
and therefore QρXAB = 0 and ρXAB Q = 0. Writing IXAB = (IX ⊗ P ) + Q yields ρXAB =
(IX ⊗ P )ρXAB (IX ⊗ P ). If the transpose basis of HB extends an eigenbasis of τB , then PBT = PB ,
B
so ((IX ⊗ P )ρXAB (IX ⊗ P ))TB = (IX ⊗ P )ρTXAB
(IX ⊗ P ).
Lemma 2 (Hybrid Block-Operator Dominance). Let HX = HC ⊗ HQ with dC = dim HC ≥ 1 and
dQ = dim HQ ≥ 1, and let HE be a finite-dimensional Hilbert space. Suppose M ≥ 0 on HC ⊗
P C
(c)
C
of HC , i.e., M = dc=1
|c⟩⟨c|C ⊗ MQE
HQ ⊗ HE is block-diagonal in an orthonormal basis {|c⟩}dc=1
(c)

with MQE ≥ 0. Then

M ≤ dQ IC ⊗ IQ ⊗ TrCQ (M ) .

(3)


Proof. We first prove the single-block case dC = 1, where M ≥ 0 acts on HQ ⊗ HE . Write a
P
PdQ
spectral decomposition M = α |ϕα ⟩⟨ϕα | with unnormalized vectors |ϕα ⟩ = q=1
|q⟩Q ⊗ |wα,q ⟩E ,
P Pd

Q
so that TrQ (M ) = α q=1
|wα,q ⟩⟨wα,q |. For any vector |ψ⟩ =
Cauchy-Schwarz on the dQ -term sum gives

⟨ψ|M |ψ⟩ =

dQ
X X
α

2

⟨vq |wα,q ⟩

≤ dQ

dQ
XX

q=1 |q⟩Q ⊗ |vq ⟩E ∈ HQ ⊗ HE ,

|⟨vq |wα,q ⟩|2

α q=1

q=1
dQ dQ

≤ dQ

PdQ

XX X
α q=1 q ′ =1

|⟨vq |wα,q′ ⟩| = dQ
2

dQ
X

⟨vq | TrQ (M )|vq ⟩ = dQ ⟨ψ|(IQ ⊗ TrQ (M ))|ψ⟩.

q=1
(c)

Hence M ≤ dQ (IQ ⊗ TrQ (M )). For general dC ≥ 1, applying this to each block MQE and using
(c)

TrQ (MQE ) ≤

(c′ )
(c′ )
c′ =1 TrQ (MQE ) = TrCQ (M ) (as every MQE ≥ 0) gives

PdC

(c)

(c)

MQE ≤ dQ IQ ⊗ TrQ (MQE ) ≤ dQ IQ ⊗ TrCQ (M )


for every c ∈ {1, . . . , dC }. Taking the direct sum over c yields (3).
4


Lemma 3 (Product-Weighted Hilbert-Schmidt Partial-Transpose Invariance). Let D = σA ⊗ τB >
0 be a strictly positive product operator on HA ⊗HB , and let TB be partial transposition with respect
B
to an eigenbasis {|j⟩}dj=1
of τB (so DTB = D). Then for every operator Y on HX ⊗ HA ⊗ HB
and every real exponent θ ∈ R,
(IX ⊗ D−θ ) Y TB (IX ⊗ D−θ ) 2 = (IX ⊗ D−θ ) Y (IX ⊗ D−θ ) 2 .

(4)

A
B
Proof. Choose an eigenbasis {|i⟩}di=1
of σA with eigenvalues pi > 0, the eigenbasis {|j⟩}dj=1
of
dX
τB with eigenvalues qj > 0, and any orthonormal basis {|x⟩}x=1 of HX . In the product basis
{|x⟩|i⟩|j⟩}, the matrix elements of W := (IX ⊗ D−θ )Y TB (IX ⊗ D−θ ) are

W(x,i,j),(x′ ,i′ ,j ′ ) = (pi qj pi′ qj ′ )−θ Y(x,i,j ′ ),(x′ ,i′ ,j) .
Because the scalar weight (pi qj pi′ qj ′ )−2θ is symmetric under swapping the indices j ↔ j ′ , relabeling
(j, j ′ ) 7→ (j ′ , j) in the squared Frobenius norm yields
∥W ∥22 =

(pi qj pi′ qj ′ )−2θ |Y(x,i,j ′ ),(x′ ,i′ ,j) |2

X
x,x′ ,i,i′ ,j,j ′

=

2

X
x,x′ ,i,i′ ,j,j ′

(pi qj pi′ qj ′ )−2θ |Y(x,i,j),(x′ ,i′ ,j ′ ) |2 = (IX ⊗ D−θ ) Y (IX ⊗ D−θ ) 2 .

3

Main Theorems

3.1

Master Max-Divergence Bound and Resolution of Conjecture 5

Theorem 1 (Master Max-Correlation and Hybrid No-Locking Bound). Let HX = HC ⊗ HQ with
dC , dQ ≥ 1, and let ρCQAB be a density operator on HC ⊗ HQ ⊗ HA ⊗ HB that is block-diagonal
in an orthonormal basis of HC . Let ρAB = TrCQ (ρCQAB ).
1. (Arbitrary tripartite states) For every pair of density operators σA on HA and τB on HB
with supp(ρAB ) ⊆ supp(σA ⊗ τB ),
B
∥ρTCQAB
∥1 ≤

1

dC dQ 2 2 Dmax (ρAB ∥σA ⊗τB ) .

p

(5)

Taking the infimum over all product states σA ⊗ τB yields
EN (ρCQA:B ) ≤

1
1 prod
log2 dC + log2 dQ + Imax
(A : B)ρ .
2
2

(6)

2. (Resolution of Horodecki-Oppenheim-Winter Conjecture 5) Whenever ρAB = ρA ⊗ ρB is a
product state, setting dC = 1 and dQ = dX yields
B
∥ρTXAB
∥1 ≤ dX ,

3. (Classical-register sharpening) If ρCAB =
and ρAB = ρA ⊗ ρB , then
B
∥ρTCAB
∥1 ≤

p

EN (ρXA:B ) ≤ log2 dX .

(7)

(c)
c=1 pc |c⟩⟨c|C ⊗ ρAB is classical on C (dQ = 1)

PdC

EN (ρCA:B ) ≤

dC ,

1
log2 dC .
2

(8)

Proof. Let λ := 2Dmax (ρAB ∥σA ⊗τB ) ∈ [1, ∞), so that ρAB ≤ λ(σA ⊗ τB ). By Lemma 1 and (1), we
B
may restrict HA to supp(σA ) and HB to supp(τB ) without changing ∥ρTCQAB
∥1 , and choose the
transpose basis of HB to be an eigenbasis of τB . On this restricted space, D := σA ⊗ τB > 0 is
strictly positive definite, Tr(D) = 1, and DTB = D.
5


B
B
Factor ρTCQAB
= (ICQ ⊗ D1/4 )B(ICQ ⊗ D1/4 ), where B := (ICQ ⊗ D−1/4 )ρTCQAB
(ICQ ⊗ D−1/4 ).
Applying the three-factor Hölder inequality (2) with (p, r1 , r2 , r3 ) = (1, 4, 2, 4) gives
B
∥ρTCQAB
∥1 ≤ ∥ICQ ⊗ D1/4 ∥4 ∥B∥2 ∥ICQ ⊗ D1/4 ∥4 = ∥ICQ ⊗ D1/4 ∥24 ∥B∥2 .

(9)

Since ∥ICQ ⊗ D1/4 ∥44 = Tr(ICQ ⊗ D) = dC dQ Tr(D) = dC dQ , we obtain
∥ICQ ⊗ D1/4 ∥24 =

q

(10)

dC dQ .

By Lemma 3 with θ = 1/4, we have ∥B∥2 = ∥Z∥2 , where Z := (ICQ ⊗ D−1/4 )ρCQAB (ICQ ⊗
D−1/4 ) ≥ 0. Now define
M := (ICQ ⊗ D−1/2 ) ρCQAB (ICQ ⊗ D−1/2 ) ≥ 0,
which inherits the block-diagonal structure of ρCQAB across HC . Its partial trace satisfies
TrCQ (M ) = D−1/2 TrCQ (ρCQAB )D−1/2 = D−1/2 ρAB D−1/2 ≤ λIAB .
Applying Lemma 2 gives 0 ≤ M ≤ dQ (ICQ ⊗ TrCQ (M )) ≤ λdQ ICQAB . Since Z = (ICQ ⊗
D1/4 )M (ICQ ⊗ D1/4 ), setting P := ICQ ⊗ D1/2 > 0 yields P M P ≤ λdQ P 2 , and conjugating by
M 1/2 preserves the Loewner order:
∥Z∥22 = Tr(Z 2 ) = Tr(M P M P ) = Tr(M 1/2 P M P M 1/2 )
≤ λdQ Tr(M 1/2 P 2 M 1/2 ) = λdQ Tr M (ICQ ⊗ D) = λdQ Tr(ρCQAB ) = λdQ .


(11)

Combining (9), (10), ∥B∥2 = ∥Z∥2 , and (11) gives
B
∥ρTCQAB
∥1 ≤

q

q

dC dQ ·

λdQ =

√
dC dQ λ,

p

which is (5). Taking logarithms and the infimum over σA , τB gives (6). Parts (2) and (3) follow
prod (A : B) = 0.
immediately upon setting σA = ρA and τB = ρB so that λ = 1 and Imax
ρ
Remark 1 (Boundary cases dC = dQ = 1). When X is trivial (dC = dQ = 1), Theorem 1(1) reduces
prod (A : B) . This bound is exact for the d-dimensional
to the bipartite bound EN (ρA:B ) ≤ 12 Imax
ρ
+
−1/2 Pd
⟩
maximally entangled state |Φ+
=
d
|jj⟩:
EN (|Φ+
j=1
d
d ⟩⟨Φd |) = log2 d, the domination
+
2
prod
|Φ+
d ⟩⟨Φd | ≤ d (Id /d ⊗ Id /d) yields Imax (A : B) ≤ 2 log2 d, and Theorem 1(1) supplies the reverse
+
prod
prod
inequality Imax (A : B) ≥ 2EN (|Φd ⟩⟨Φ+
d |) = 2 log2 d, giving Imax (A : B) = 2 log2 d.

3.2

Sharp Schatten-p Phase Transition at p = 2

Theorem 2 (Sharp Schatten-p Generalization and Phase Transition). Let ρCQAB be a density
operator on HC ⊗ HQ ⊗ HA ⊗ HB , block-diagonal in an orthonormal basis of HC , with product
marginal ρAB = ρA ⊗ ρB .
1. (Universal bound for p ∈ [1, 2]) For every p ∈ [1, 2],
2−p

1

p
B
∥ρTCQAB
∥p ≤ dC2p dQ
∥ρA ∥p ∥ρB ∥p .

(12)

For dC = 1 and any dQ ≥ 1, equality holds identically across all p ∈ [1, 2] and every state
+
ρA on ρQAB = ρA ⊗ |Φ+
dQ ⟩⟨ΦdQ |QB .
2. (Unbounded violation for every p > 2) For every d ≥ 2, let Psym = 12 (Id2 + F ) and
Pasym = 12 (Id2 − F ) be the symmetric and antisymmetric projectors on Cd ⊗ Cd (where
F |jk⟩ = |kj⟩ is the swap operator), and define the classical-qubit state (dC = 2, dQ = 1)
(d)

ρCAB :=


1
|0⟩⟨0|
⊗
P
+
|1⟩⟨1|
⊗
P
.
asym
sym
C
C
d2

6

(13)


√

(d) T

(d)

Then TrC (ρCAB ) = Idd ⊗ Idd is a product state, ∥ρCABB ∥1 = 1 + d−1
≤ 54 <
d2
finite p ∈ (2, ∞),
(d) T

∥ρCABB ∥p
=
21/p ∥ρA ∥p ∥ρB ∥p

(2d2 − 2) + (d − 1)p + (d + 1)p
2d2 · 2p

!1/p

d+1

≥

2, yet for every

−−−→ +∞,

21+1/p d2/p d→∞

(14)

and at the limit p = ∞,
(d) T

∥ρCABB ∥∞
d+1
=
−−−→ +∞.
∥ρA ∥∞ ∥ρB ∥∞
2 d→∞
1/p

In particular, (12) fails (even with dC

(2−p)/(2p)

in place of dC

(15)

) for every p ∈ (2, ∞].

Proof. Part (1). Restricting to supp(ρA ) ⊗ supp(ρB ) via Lemma 1 and working in an eigenbasis
of ρB , set D := ρA ⊗ ρB > 0 (so DTB = D) and M := (ICQ ⊗ D−1/2 )ρCQAB (ICQ ⊗ D−1/2 ) ≥ 0.
Since TrCQ (M ) = IAB , Lemma 2 gives 0 ≤ M ≤ dQ ICQAB .
At the endpoint p = 2, partial transposition is a Hilbert-Schmidt isometry, so
B
∥ρTCQAB
∥22 = ∥ρCQAB ∥22 = Tr M 1/2 (ICQ ⊗ D)M (ICQ ⊗ D)M 1/2


≤ dQ Tr M (ICQ ⊗ D2 ) = dQ Tr(D2 ),


1/2

B
giving ∥ρTCQAB
∥2 ≤ dQ ∥ρA ∥2 ∥ρB ∥2 , which is (12) at p = 2.
For p ∈ [1, 2), set θ := (2−p)/4 ∈ (0, 1/4] and q1 := 4p/(2−p) ∈ [4, ∞), so that q1−1 +2−1 +q1−1 =
−1
B
B
p and q1 θ = p. Factor ρTCQAB
= (ICQ ⊗ Dθ )Bθ (ICQ ⊗ Dθ ) with Bθ := (ICQ ⊗ D−θ )ρTCQAB
(ICQ ⊗
−θ
D ). By (2),

 2−p

B
∥ρTCQAB
∥p ≤ ∥ICQ ⊗ Dθ ∥2q1 ∥Bθ ∥2 = dC dQ Tr(Dp )

2p

∥Bθ ∥2 .

By Lemma 3, ∥Bθ ∥2 = ∥Zθ ∥2 where Zθ := (ICQ ⊗D−θ )ρCQAB (ICQ ⊗D−θ ) = (ICQ ⊗Dp/4 )M (ICQ ⊗
Dp/4 ) (since 21 − θ = p4 ). Using M ≤ dQ ICQAB and TrCQ (M ) = IAB ,
∥Zθ ∥22 = Tr M 1/2 (ICQ ⊗ Dp/2 )M (ICQ ⊗ Dp/2 )M 1/2 ≤ dQ Tr M (ICQ ⊗ Dp ) = dQ Tr(Dp ).


1
1
p
p
p
Multiplying the two factors gives exponent 2−p
2p + 2 = p on both dQ and Tr(D ) = ∥ρA ∥p ∥ρB ∥p ,
+
+
+ TB
yielding (12). For ρQAB = ρA ⊗|Φ+
= d−1
Q FQB
dQ ⟩⟨ΦdQ |QB , we have ρB = IdQ /dQ and |ΦdQ ⟩⟨ΦdQ |
2/p−1

TB
(whose d2Q eigenvalues are ±d−1
Q ), so ∥ρQAB ∥p = ∥ρA ∥p dQ

1/p

= dQ ∥ρA ∥p ∥IdQ /dQ ∥p .

(d)

(d)

Part (2). Because Pasym + Psym = Id2 , ρCAB is a valid classical-qubit state with TrC (ρCAB ) =
+
d−2 Id2 = (Id /d) ⊗ (Id /d). Since F TB = d|Φ+
d ⟩⟨Φd |, the partial transpose of each block is
1 TB
1
+ 
Pasym = 2 Id2 − d|Φ+
d ⟩⟨Φd | ,
2
d
2d

1 TB
1
+ 
Psym = 2 Id2 + d|Φ+
d ⟩⟨Φd | .
2
d
2d

(d)

Hence the exact eigenvalues of (ρCAB )TB are d+1
(multiplicity 1), 1−d
(multiplicity 1), and 2d12
2d2
2d2
2

(multiplicity 2d2 − 2). Summing absolute values gives ∥ρCABB ∥1 = (2d −2)+(d−1)+(d+1)
= 1 + d−1
≤
2d2
d2
√
5
2/p−2
2 (with maximum 5/4 at d = 2). For any finite p ∈ (2, ∞), ∥ρA ∥p ∥ρB ∥p = d
, and
4 <
summing the p-th powers of the singular values yields the identity in (14); dropping all terms
except (d + 1)p yields the lower bound (d + 1)/(21+1/p d2/p ), which diverges as d → ∞ whenever
(d) T
1 − 2/p > 0. At p = ∞, ∥ρCABB ∥∞ /(∥ρA ∥∞ ∥ρB ∥∞ ) = d+1
/ 1 = d+1
2 → ∞, establishing (15).
2d2 d2
(d) T

7


3.3

Complete Equality Characterization, Spectral Rigidity, and Perfect-Square
Obstruction

Theorem 3 (Equality Characterization and Spectral Rigidity). Let ρXAB be a density operator
on HX ⊗ HA ⊗ HB with ρAB = ρA ⊗ ρB . Restrict to HX ⊗ supp(ρA ) ⊗ supp(ρB ) via Lemma 1, set
P
D := ρA ⊗ ρB > 0, and let TB be partial transposition in an eigenbasis of ρB . Let ρA = r αr Pr
P
and ρB = s βs Qs be the spectral decompositions into distinct nonzero eigenspaces of dimensions
mr = Tr(Pr ) and ns = Tr(Qs ).
B
1. (Quantum register) Equality ∥ρTXAB
∥1 = dX holds if and only if there exists an orthogonal
projector Π on HX ⊗ supp(ρA ) ⊗ supp(ρB ) such that

ρXAB = dX Π(IX ⊗ D),

[Π, IX ⊗ ρA ⊗ IB ] = 0,
[Π, IX ⊗ IA ⊗ ρB ] = 0,
1
TrX (Π) =
IAB ,
(dX ΠTB )2 = IXAB .
dX

(16)

In particular, whenever equality holds, every pair (r, s) satisfies ns ≥ dX and dX | mr ns .
Hence if dX ≥ 2 and ρB has a simple nonzero eigenvalue (ns = 1), then EN (ρXA:B ) < log2 dX
strictly.
2. (Classical register and perfect-square obstruction) Suppose X = C is classical,
√ ρCAB =
PdC
PdC
TB
|c⟩⟨c|
⊗
R
with
R
≥
0
and
R
=
D.
Then
equality
∥ρ
∥
=
dC holds if
c
c
C
c=1
c=1 c
CAB 1
dC
and only if there exists a projective-valued measurement {Πc }c=1 on supp(ρA ) ⊗ supp(ρB )
P
(Π2c = Πc = Π†c , c Πc = IAB ) such that for every c,
Rc = Πc D,

[Πc , ρA ⊗ IB ] = 0, [Πc , IA ⊗ ρB ] = 0, ( dC ΠTc B )2 = IAB .
(17)
√
B
Moreover, equality ∥ρTCAB
∥1 = dC is attainable in finite dimensions (for suitable finitedimensional local spaces HA , HB ) if and only if dC is a perfect square (dC = m2 √
for some
m ∈ N), and whenever equality holds, every pair (r, s) satisfies min(mr , ns ) ≥ dC and
dC | mr ns .
p

Proof. Part (1). Sufficiency: If (16) holds, then Π commutes with IX ⊗ D, so ρXAB = dX Π(IX ⊗
D) ≥ 0 has TrX (ρXAB ) = dX TrX (Π)D = D. Because [Π, IX ⊗ IA ⊗ ρB ] = 0 and ρB is
B
diagonal in the transpose basis, ρTXAB
= dX ΠTB (IX ⊗ D) = U (IX ⊗ D) where U := dX ΠTB
B
is Hermitian unitary (U 2 = IXAB ) and commutes with IX ⊗ D. Thus |ρTXAB
| = IX ⊗ D and
TB
∥ρXAB ∥1 = Tr(IX ⊗ D) = dX .
B
Necessity: Suppose ∥ρTXAB
∥1 = dX . Tracing the proof of Theorem 1 with dC = 1, dQ = dX ,
1/4
B
λ = 1, A := IX ⊗ D
> 0, P := A2 = IX ⊗ D1/2 > 0, and B := A−1 ρTXAB
A−1 , equality must
hold simultaneously in (11) and (9).

From equality in (11), Tr M 1/2 P (dX IXAB −M )P M 1/2 = 0. Since M ≥ 0 and dX IXAB −M ≥
0, we obtain (dX IXAB − M )1/2 P M 1/2 = 0, hence P (ran(M )) ⊆ ker(dX IXAB − M ). Because
dX > 0, every eigenvector of M with eigenvalue dX lies in ran(M ), so ker(dX IXAB − M ) ⊆
ran(M ). As P > 0 is invertible on a finite-dimensional space, dim P (ran(M )) = dim ran(M ),
forcing P (ran(M )) = ker(dX IXAB − M ) = ran(M ). Consequently, M = dX Π for an orthogonal
−1
projector Π satisfying [Π, P ] = 0 (hence [Π, IX ⊗ D] = 0), TrX (Π) = d−1
X TrX (M ) = dX IAB , and
ρXAB = dX Π(IX ⊗ D).
Next, from equality in (9), let P+ , P− , and P0 be the spectral projections of the Hermitian
B
operator ABA = ρTXAB
onto its positive, negative, and zero eigenspaces, and set U := P+ −P− +P0 .
Then U is a Hermitian unitary (U † = U , U 2 = IXAB ) satisfying U (ABA) = |ABA| (even before
B
invertibility of ρTXAB
is known). Thus
∥ABA∥1 = Tr(U ABA) = Tr (AU A)B ≤ ∥AU A∥2 ∥B∥2 ,


8


and by Cauchy-Schwarz on the Hilbert-Schmidt inner product,
∥AU A∥22 = Tr(A2 (U A2 U )) ≤ ∥A2 ∥2 ∥U A2 U ∥2 = ∥A2 ∥22 = ∥A∥44 = dX .
√
Since ∥B∥2 = dX and ∥ABA∥1 = dX , equality holds in both Cauchy-Schwarz steps. The second
forces U A2 U = αA2 with α > 0; taking traces gives α = 1, so [U, A2 ] = 0 and therefore [U, A] = 0
2 . The first then forces B = c U A2 for some c > 0; comparing Hilbert-Schmidt
and AU A = U A√
norms (∥B∥2 = dX = ∥U A2 ∥2 ) yields c = 1. Multiplying on both sides by A gives
B
ρTXAB
= ABA = U A4 = U (IX ⊗ D),
B
so [ρTXAB
, IX ⊗ D] = 0.
Now work in the product eigenbasis {|x⟩|i⟩|j⟩} of IX ⊗ ρA ⊗ ρB with eigenvalues pi , qj > 0.
Whenever a matrix entry Π(x,i,j ′ ),(x′ ,i′ ,j) is nonzero, two equations must hold simultaneously:

(a) [Π, IX ⊗ D] = 0 implies pi qj ′ = pi′ qj ;
B
B
(b) (ρTXAB
̸ 0 together with [ρTXAB
)(x,i,j),(x′ ,i′ ,j ′ ) = dX Π(x,i,j ′ ),(x′ ,i′ ,j) pi′ qj =
, IX ⊗ D] = 0 implies
pi qj = pi′ qj ′ .

Multiplying (a) and (b) gives p2i qj qj ′ = p2i′ qj qj ′ , whence pi = pi′ (as pi , pi′ , qj , qj ′ > 0), and
substituting back into (a) gives qj = qj ′ . Thus Π commutes separately with IX ⊗ ρA ⊗ IB and
IX ⊗ IA ⊗ ρB . It follows that (Π(IX ⊗ D))TB = ΠTB (IX ⊗ D), so dX ΠTB (IX ⊗ D) = U (IX ⊗ D);
canceling the invertible factor IX ⊗ D yields dX ΠTB = U , hence (dX ΠTB )2 = IXAB .
L
Finally, because Π commutes with every IX ⊗ Pr ⊗ Qs , it decomposes as Π = r,s Πr,s
on HX ⊗ Pr HA ⊗ Qs HB . On each (r, s) block, Tr(Πr,s ) = Tr(TrX (Πr,s )) = mdrXns ∈ Z>0 , so
dX | mr ns . √
Moreover, for any bipartite state ω on H√
⊗ HR , a pure-state Schmidt decomposition
P
P L
|ψ⟩ = k λk |uk ⟩|vk ⟩ obeys ∥|ψ⟩⟨ψ|TR ∥1 = ( k λk )2 ≤ min(dim HL , dim HR ) by CauchySchwarz, and convexity of the trace norm over a pure-state decomposition yields ∥ω TR ∥1 ≤
min(dim HL , dim HR ). Applying this to the normalized block state ωr,s := mdrXns Πr,s on (HX ⊗
TB ∥ = dX Tr(|d−1 U |) = d , forces d ≤ n .
Pr HA ) ⊗ Qs HB , which satisfies ∥ωr,s
1
s
X
X
X r,s
mr ns
dC
Part (2). Setting dQ = 1 and repeating the exact same steps for M =
c=1 Mc with
M
=
I
and
0
≤
M
≤
I
shows
that
equality
in
(11)
forces
M
=
Π
(orthogonal
projectors
c
c
c
c
AB
AB
c
P
P
′
commuting with D with c Πc = IAB , hence pairwise orthogonal since Πc ( c′ ̸=c Πc )Πc = 0), while
L
equality in (9) (using a block-diagonal Hermitian unitary polar sign U = c Uc , with ∥B∥2 = 1
√
−1/2
−1/2
and ∥U (IC ⊗ D1/2 )∥2 = dC , giving proportionality scalar c = dC ) yields RcTB = dC Uc D
for Hermitian unitaries Uc commuting
D. The same eigenspace-separation step forces
√ with
T
B
[Πc , ρA ⊗ IB ] = [Πc , IA ⊗ ρB ] = 0 and dC Πc = Uc , establishing (17) (and conversely (17) gives
√
P
P −1/2
TB
Tr(D) = dC ).
c ∥Rc ∥1 =
c dC
L
For the perfect-square obstruction, decompose Πc = r,s Πc,rs on Pr HA ⊗ Qs HB . On any
√
2
TB 2
B )2 = I
block (r, s) and any c, ( dC ΠTc,rs
mr ns implies rank(Πc,rs ) = Tr(Πc,rs ) = Tr((Πc,rs ) ) =
mr ns
dC ∈ Z>0 , so dC | mr ns . Letting k+ − k− = Tr(Uc,rs ) ∈ Z be the signature of the Hermitian

L

P

−1/2

B = d
unitary Uc,rs , taking traces of ΠTc,rs
C

Uc,rs gives

B
rank(Πc,rs ) = Tr(Πc,rs ) = Tr(ΠTc,rs
)=

k+ − k−
√
,
dC

whence k+ − k− > 0 and dC · (rank(Πc,rs ))2 = (k+ − k− )2 with rank(Πc,rs ) ≥ 1. Write g =
gcd(k+ − k− , rank(Πc,rs )), k+ − k− = gk0 , rank(Πc,rs ) = gr0 with gcd(k0 , r0 ) = 1; then dC r02 = k02 ,
so r0 | k02 and coprimality forces√r0 = 1, hence dC = k02 . Furthermore, the normalized state
TB ∥ =
ωc,rs = mdrCns Πc,rs has ∥ωc,rs
dC ≤ min(mr , ns ).
1
2
Conversely, whenever dC = m (m ≥ 1), let {Wab }m−1
a,b=0 be the discrete Weyl unitary basis
†
†
+
on Cm (satisfying Tr(Wab
Wa′ b′ ) = mδaa′ δbb′ ), and let Πa,b := (Wab ⊗ Im )|Φ+
m ⟩⟨Φm |(Wab ⊗ Im ).

9


Then {Πa,b } is an orthonormal rank-1 PVM on Cm ⊗ Cm , ρCAB := m12 a,b |a, b⟩⟨a, b|C ⊗ Πa,b
†
B 2
has product marginal Imm ⊗ Imm , and each (mΠTa,b
) = ((Wab ⊗ Im )F (Wab
⊗ Im ))2 = Im2 , so
√
B
∥ρTCAB
∥1 = m = dC .
P

3.4

Extension to Infinite-Dimensional Separable Hilbert Spaces

Theorem 4 (Infinite-Dimensional No-Locking Theorem). Let HX = HC ⊗HQ be finite-dimensional
(dC , dQ ≥ 1), and let HA , HB be arbitrary (possibly infinite-dimensional) separable Hilbert spaces.
Let ρCQAB ∈ S1 (HC ⊗ HQ ⊗ HA ⊗ HB ) be a density operator, block-diagonal in an orthonormal
B
basis of HC , such that TrCQ (ρCQAB ) = ρA ⊗ ρB . Define the partial transpose ρTCQAB
in an
B
orthonormal eigenbasis of ρB as a bounded Hilbert-Schmidt operator. Then ρTCQAB
belongs to
every Schatten class Sp for p ∈ [1, 2] (in particular, it is trace-class), and
2−p

1

p
B
∥ρTCQAB
∥p ≤ dC2p dQ
∥ρA ∥p ∥ρB ∥p

∀p ∈ [1, 2].

(18)

B
In particular, ∥ρTXAB
∥1 ≤ dX and EN (ρXA:B ) ≤ log2 dX .

Proof. Since ρCQAB ∈ S1 ⊂ S2 , partial transposition in an orthonormal eigenbasis {|j⟩}j∈J of the
B
compact positive operator ρB defines a self-adjoint Hilbert-Schmidt operator T := ρTCQAB
∈ S2
with ∥T ∥2 = ∥ρCQAB ∥2 ≤ 1. Let {|i⟩}i∈I be an orthonormal eigenbasis of ρA . For each N ≥ 1, let
PN and QN be the orthogonal projections onto the span of the first min(N, |I|) vectors of {|i⟩}
and the first min(N, |J|) vectors of {|j⟩}, respectively, and set RN := ICQ ⊗ PN ⊗ QN .
Because QN is diagonal in the transpose basis {|j⟩}, we have QTN = QN , hence RN T RN =
(RN ρCQAB RN )TB . Moreover, TrCQ (RN ρCQAB RN ) equals the finite-dimensional product positive
operator (PN ρA PN ) ⊗ (QN ρB QN ) with trace αN := Tr(PN ρA ) Tr(QN ρB ). If αN = 0, positivity
forces RN ρCQAB RN = 0 and hence RN T RN = 0; if αN > 0, applying Theorem 2(1) to the
−1
normalized finite-dimensional state αN
RN ρCQAB RN and multiplying by αN yields
2−p

2−p

1

1

p
p
∥RN T RN ∥p ≤ dC2p dQ
∥PN ρA PN ∥p ∥QN ρB QN ∥p ≤ dC2p dQ
∥ρA ∥p ∥ρB ∥p =: Cp

(19)

uniformly for every N ≥ 1 and every p ∈ [1, 2].
Fix p ∈ [1, 2] and let q ∈ [2, ∞] be its Hölder conjugate (p−1 + q −1 = 1). For any finite-rank
operator K on HCQAB with ∥K∥q ≤ 1, strong convergence RN → I gives ∥RN KRN − K∥2 → 0.
Since T ∈ S2 and ∥RN KRN ∥q ≤ ∥K∥q ≤ 1, Hölder’s inequality and (19) give
| Tr(KT )| = lim | Tr((RN KRN )T )| = lim | Tr((RN KRN )(RN T RN ))|
N →∞

N →∞

≤ lim sup ∥RN KRN ∥q ∥RN T RN ∥p ≤ Cp .
N →∞

Because T ∈ S2 is compact and self-adjoint, it admits a spectral decomposition T = j≥1 tj |ej ⟩⟨ej |.
P
For p = 1, testing with the finite-rank contractions Kn := nj=1 sgn(tj )|ej ⟩⟨ej | (∥Kn ∥∞ ≤ 1) gives
Pn
Pn
p
j=1 |tj | = Tr(Kn T ) ≤ C1 for all n ≥ 1. For p ∈ (1, 2], whenever
j=1 |tj | > 0, testing with the
finite-rank operator
P

Kn :=

n
X

|tj |p

j=1

n
−1/q X

sgn(tj )|tj |p−1 |ej ⟩⟨ej |

j=1

(which satisfies ∥Kn ∥q = 1) gives ( j=1 |tj |p )1/p = Tr(Kn T ) ≤ Cp for all n ≥ 1. Letting n → ∞
proves T ∈ Sp with ∥T ∥p ≤ Cp , which is (18). Setting p = 1, dC = 1, and dQ = dX gives
B
∥ρTXAB
∥1 ≤ dX .
Pn

10


Separable-Marginal Locking and Tightness of the 1/2 Exponent

3.5

Theorem 5 (Separable-Marginal Locking and Tightness of the 1/2 Exponent). For every integer
†
−1/2
d ≥ 2, let U = [ujk ]d−1
j,k=0 be any d × d complex Hadamard unitary (so U U = Id and |ujk | = d
for all j, k, such as the discrete Fourier matrix ujk = d−1/2 e2πijk/d or, when d = 2m , the real
Sylvester-Hadamard matrix). Let HX = C2 , HA = Cd , and HB = HB0 ⊗ HB1 = C2 ⊗ Cd , and
define the single-qubit locking state of [6]:
(d)

ρXAB :=


X
1 d−1
|0⟩⟨0|X ⊗ |0⟩⟨0|B0 ⊗ |j⟩⟨j|A ⊗ |j⟩⟨j|B1 + |1⟩⟨1|X ⊗ |1⟩⟨1|B0 ⊗ |j⟩⟨j|A ⊗ |j⟩⟨j|B1
2d j=0

+


X
1 d−1
ujk |0⟩⟨1|X ⊗ |0⟩⟨1|B0 ⊗ |j⟩⟨k|A ⊗ |j⟩⟨k|B1 + h.c. .
2d j,k=0

(20)

Then:
(d)

1. ρXAB is a valid rank-d density operator whose marginal after discarding the single qubit X
is classical-classical separable:




X
I2
1 d−1
(d)
(d)
ρAB = TrX (ρXAB ) =
⊗
|j⟩⟨j|A ⊗ |j⟩⟨j|B1  ,
2 B0
d j=0
(d)

so EN (ρA:B ) = 0.
(d)

2. The product max-mutual information of ρAB is exact:
prod
Imax
(A : B)ρ(d) = log2 d.

3. The partial transpose across XA : B satisfies
√
√
(d)
(d) T
EN (ρXA:B ) = log2 (1 + d).
∥ρXABB ∥1 = 1 + d,

(21)

(d)

In particular, for every d ≥ 2, EN (ρXA:B ) > 1 = log2 dX (breaching the product no-locking
√
(4) T
ceiling already at d = 2 with 1 + 2 > 2, and reaching the exact rational value ∥ρXABB ∥1 =
3 > 2 at d = 4). Thus separability of ρAB alone cannot replace the product hypothesis
(d)
in Theorem 1(2). Moreover, comparing EN (ρXA:B ) = 12 log2 d + log2 (1 + d−1/2 ) against
1
prod (A : B)
Theorem 1(1)’s upper bound 1 + 2 log2 d proves that the coefficient 1/2 on Imax
ρ
cannot be reduced, even when restricted to states with separable marginals ρAB .
b
Proof. (1) Let S := span{|jj⟩AB1 }d−1
j=0 ⊂ HA ⊗ HB1 and define the unitary U :=

Pd−1

j,k=0 ujk |jj⟩⟨kk|

b
(d)
1 Id U
on S. On span{|00⟩XB0 , |11⟩XB0 } ⊗ S, ρXAB takes the block form 2d
, which is positive
†
b
U Id
b †U
b = Id . Tracing out X annihilates the off-diagonal
semidefinite of rank d with trace 1 because U
(d)
I2
1 Pd−1

blocks |0⟩⟨1|X and |1⟩⟨0|X , yielding ρAB = 2 ⊗ d j=0 |j⟩⟨j|A ⊗ |j⟩⟨j|B1 , which is manifestly
separable.
(d)
prod (A : B)
(2) Setting σA = Id /d and τB = I2 /2⊗Id /d gives ρAB ≤ d(σA ⊗τB ), so Imax
ρ(d) ≤ log2 d.
(d)

Conversely, suppose ρAB ≤ λ(σA ⊗ τB ) for some states σA , τB and λ > 0. Tracing out B0 gives
1 Pd−1
j=0 |jj⟩⟨jj|AB1 ≤ λ(σA ⊗τB1 ), where τB1 = TrB0 (τB ). Taking the expectation value in |j⟩A |j⟩B1
d
yields d1 ≤ λ⟨j|σA |j⟩⟨j|τB1 |j⟩ for every j. Taking square roots, summing over j = 0, . . . , d − 1, and
applying Cauchy-Schwarz gives
√

d−1
X

q
q
√ d−1
√ q
√
Xq
1
√ ≤ λ
d=
⟨j|σA |j⟩ ⟨j|τB1 |j⟩ ≤ λ Tr(σA ) Tr(τB1 ) = λ,
d
j=0
j=0

11


prod (A : B)
so λ ≥ d and hence Imax
ρ(d) = log2 d.
(3) Partial transposition TB = TB0 ⊗ TB1 leaves the diagonal block span{|00⟩XB0 , |11⟩XB0 } ⊗ S
1
invariant (contributing trace norm 2d · 2d
= 1), while mapping the off-diagonal blocks into the
orthogonal subspace span{|01⟩XB0 , |10⟩XB0 } ⊗ (HA ⊗ HB1 ):

 1

2d

b
|0⟩⟨1|X ⊗ |0⟩⟨1|B0 ⊗ U

TB

=

1
b TB1 ,
|0⟩⟨1|X ⊗ |1⟩⟨0|B0 ⊗ U
2d

b TB1 = d−1 ujk |j⟩⟨k|A ⊗ |k⟩⟨j|B . For each pair (j, k) ∈ {0, . . . , d − 1}2 , U
b TB1 maps
where U
1
j,k=0
b TB1 equal
the orthonormal basis vector |k⟩A |j⟩B1 to ujk |j⟩A |k⟩
, so all d2 singular values of U
√ B1
1
1 b TB1
|ujk | = d−1/2 . Thus ∥ 2d
U
∥1 = 2d
· d2 · d−1/2 = 2d . Adding the two orthogonal off-diagonal
√
√
√
(d) T
blocks and the diagonal block gives ∥ρXABB ∥1 = 1 + 2d + 2d = 1 + d.
P

3.6

Unconditional Consequence for Quantum Mutual Independence

Corollary 1 (Unconditional Relative-Entropy Bound [7]). Let ρABA′ B ′ be a finite-dimensional
quantum state with exact mutual independence in systems AB (Definition 2 of [7]). Then its
regularized relative entropy of entanglement satisfies unconditionally
1
Er∞ (ρAA′ :BB ′ ) ≥ I(A : B).
2

(22)

Proof. We first prove the single-copy bound Er (ρAA′ :BB ′ ) ≥ 12 I(A : B) by combining Theorem 1(2)
with the protocol of [7, Proposition 6] and a direct binary relative-entropy lower bound (which
also avoids the typographical factor-2 slip in eq. (32) of [7] and closes the non-uniform continuity
step following their eq. (36)).
P
(i)
(i)
Let σAA′ BB ′ =
i pi ξAA′ ⊗ ηBB ′ be a closest separable state achieving Er (ρAA′ :BB ′ ) =
S(ρABA′ B ′ ∥σAA′ BB ′ ). By [7, Proposition 3], exact mutual independence yields an isometry
U : A′ B ′ → CD such that (idAB ⊗ U )ρABA′ B ′ (idAB ⊗ U )† = |ψ⟩⟨ψ|ABC ⊗ ρD . Data processing of
quantum relative entropy under U and partial trace over D gives
′
Er (ρAA′ :BB ′ ) ≥ S(|ψ⟩⟨ψ|ABC ∥σABC
),


(i)
(i)
(i)
(i)
†
i pi σABC and each component σABC := TrD (idAB ⊗U )(ξAA′ ⊗ηBB ′ )(idAB ⊗U )
(i)
(i)
(i)
has product marginal σAB = σA ⊗ σB .

′
where σABC
=

P

For each block length k ≥ 1, apply to k copies the fully quantum Slepian-Wolf merging
1
protocol [1] sending a quantum register Xk of dimension |Xk | ≤ 2k( 2 I(C:B)+δk ) (δk → 0) from
C k to Ak , followed by local decoding at Ak and entanglement concentration on k copies into a
+
k(S(B)−δk′ )
maximally entangled target Φdk := |Φ+
(δk′ → 0), so
dk ⟩⟨Φdk | of local dimension dk ≥ 2
⊗k
′′
′′
that the output state ρk produced from |ψ⟩⟨ψ|ABC has fidelity Fk := Tr(Φdk ρk ) → 1 as k → ∞.
P
(i1 )
(ik )
′
Apply the same trace-preserving protocol to (σABC
)⊗k = i1 ,...,ik pi1 · · · pik σABC
⊗ · · · ⊗ σABC
,
k
k
obtaining ηk . Immediately after the encoder on C sends Xk to A and discards the remainder of
C k , each component state on Xk Ak B k still has product marginal on Ak B k (because the encoder
acts solely on C k ). Theorem 1(2) therefore guarantees ∥(·)TBk ∥1 ≤ |Xk | for every component.
Convexity of the trace norm and monotonicity of ∥ ·TB ∥1 under LOCC [8] (comprising local
decoding and concentration) then yield
1

∥ηkTB ∥1 ≤ |Xk | ≤ 2k( 2 I(C:B)+δk ) .
TB
−1
Let Fk′ := Tr(Φdk ηk ). Since ΦTdkB = d−1
k Fdk satisfies ∥Φdk ∥∞ = dk , partial-transpose selfadjointness gives

Fk′ = Tr(ΦTdkB ηkTB ) ≤ ∥ΦTdkB ∥∞ ∥ηkTB ∥1 ≤
12

1
|Xk |
′
≤ 2−k(S(B)− 2 I(C:B)−δk −δk ) .
dk


Because |ψ⟩ABC is pure, S(B) − 12 I(C : B) = 12 (S(A) + S(B) − S(AB)) = 12 I(A : B), whence
− log2 Fk′ ≥ k 21 I(A : B) − δk − δk′ .


Applying data processing of quantum relative entropy under the binary measurement {Φdk , I −Φdk }
yields
kEr (ρAA′ :BB ′ ) ≥ S(ρ′′k ∥ηk ) ≥ Dbin (Fk ∥Fk′ )
= −h2 (Fk ) − Fk log2 Fk′ − (1 − Fk ) log2 (1 − Fk′ ) ≥ −h2 (Fk ) − Fk log2 Fk′ ,
where h2 (x) := −x log2 x − (1 − x) log2 (1 − x) ∈ [0, 1] and −(1 − Fk ) log2 (1 − Fk′ ) ≥ 0. Dividing by
k and letting k → ∞ (with Fk → 1, h2 (Fk )/k → 0, δk , δk′ → 0) gives Er (ρAA′ :BB ′ ) ≥ 12 I(A : B).
Finally, for every integer n ≥ 1, the tensor power ρ⊗n
ABA′ B ′ retains exact mutual independence
n
n
⊗n
in A B (with Uhlmann isometry U ). Applying the single-copy bound to ρ⊗n
ABA′ B ′ yields
1
n : B n ) = n I(A : B), and dividing by n and taking n → ∞ gives (22).
Er (ρ⊗n
)
≥
I(A
′
′
AA :BB
2
2

4

Visual Verification and Structural Comparison

Figure 1 contrasts our product no-locking ceilings (Theorem 1(2) and (3)) against the separablemarginal locking family of Theorem 5 and the master
√ max-correlation bound of Theorem 1(1) for
a single qubit (dX = 2). The locking curve log2 (1 + d) breaches the 1-bit product ceiling already
at d = 2; its gap below the master bound 1 + 12 log2 d equals 1 − log2 (1 + d−1/2 ), approaching 1
bit asymptotically as d → ∞ and illustrating the tightness of the 1/2 slope in Panel (b).
prod
(b) Tightness of the 12 Coefficient on Imax

3.5
3.0
2.5

prod
Master bound 1 + 12 Imax
= 1 + 12 log2 d
Separable locking state log2 (1 + √ d )
Product ceiling log2 dX = 1 (Thm 1(2))
Classical ceiling 12 log2 dC = 12 (Thm 1(3))
Product sym/asym log2 (1 + dd−21 )

2.0
1.5

Exact ℚ cert (d = 4): log2 3

1.0
0.5
0.0

5

10

15

20

Local dimension d

2d
Master upper rate 1 +log2log
2d
1

prod
Normalized rate EN(ρXA : B)/Imax
( A : B)

Logarithmic negativity EN(ρXA : B) (bits)

(a) Product No-Locking vs. Separable Locking (dX = 2)

25

30

Locking rate log2log(12+d√ d )
Sharp asymptotic slope 12

1.4
1.2
1.0
0.8
0.6
101

102

Local dimension d (log scale)

103

Figure 1: Comparison for a single qubit register (dX = 2): (a) product-marginal no-locking
ceilings (Theorem 1(2),(3)), the classical-qubit √
symmetric/antisymmetric family (Theorem 2(2)),
the separable-marginal locking family log2 (1 + d) (Theorem 5), and the master max-correlation
(d)
prod (A : B)
upper bound 1 + 12 log2 d (Theorem 1(1)); (b) convergence of EN (ρXA:B )/Imax
ρ(d) to the
sharp slope 1/2.
(d)

Figure 2 plots the normalized Schatten-p ratio (14) for ρCAB across p ∈ [1, 6] and d ∈
{2, 4, 8, 16, 64}, using the weaker denominator 21/p ∥ρA ∥p ∥ρB ∥p (already violated at fixed p > 2 as
d → ∞). It highlights the universal validity region p ∈ [1, 2] (Theorem 2(1)), the sharp threshold
at p = 2, and the exact rational violation certificates at (d, p) ∈ {(8, 3), (4, 4), (2, 6)}.

5

Multi-Layer Verification and Honest Lean 4 Scope

To support auditability and reproducibility, the companion MIT repository provides four verification components covering concrete rational certificates, high-precision numerical consistency
13


2.5

Proved universal regime p ∈ [1, 2] (Thm 2)

d=8

d=2

d = 16

d=4

d = 64

2.0

B

(d) T
Normalized ratio ‖ρCAB
‖p / (21/p‖ρA‖p‖ρB‖p)

Sharp Schatten-p Phase Transition at p = 2 (Symmetric/Antisymmetric Family)

1.5
(d = 4, p = 4)

1.0

(d = 2, p = 6)

(d = 8, p = 3)

1

2

3

4

Schatten exponent p

5

6

Figure 2: Sharp Schatten-p phase transition at p = 2 for the symmetric/antisymmetric family
(d)
ρCAB (Theorem 2), normalized against the weaker denominator 21/p ∥ρA ∥p ∥ρB ∥p . Curves stay at
or below 1 on p ∈ [1, 2] and diverge as Ω(d1−2/p ) as d → ∞ for every fixed p > 2; markers show
exact rational certificates verified over Q and in Lean 4.36.0.
checks, regression/adversarial tests, and Pure-Init Lean 4.36.0 proofs of the discrete algebraic
and arithmetic core steps:
1. Exact rational certificates: The script verify_zero_float.py (in verify/) uses purePython fractions.Fraction arithmetic with a syntactic check AST_AUDIT=(0,0,0) (zero
float/complex literals, calls, or numerical library imports) and an exact symmetric Schurcomplement PSD/rank verifier, confirming concrete rational instances of Theorem 1, sat(4)
uration examples, p > 2 violations, and the 64 × 64 rational locking modulus |(ρXAB )TB |.
Running with -W error in check mode verifies exact byte parity against CERTIFICATES.json.
2. High-precision numerical consistency checks: The script hp_check.py (in verify/)
performs independent mpmath computations at 60-digit working precision (tolerance 10−45 ,
reporting 50 significant digits, HP_ALL_PASS) reconstructing all five Appendix A certificates,
DFT locking states for d ∈ {2, 3, 4, 5}, asymptotic Schatten-p violations down to p = 2.05,
and concrete finite-rank truncated matrices (K = 1, 2, 3) illustrating Theorem 4.
3. Integrated regression and adversarial suite: Executed with pytest -v -W error on
tests/test_suite.py, verifying exact regeneration of CERTIFICATES.json, 3 × 3 and 4 × 4
adversarial PSD regressions (including indefinite matrices with positive diagonal), block-PSD
factor sharpness, non-product weighted-HS failure, a non-commuting projector perturbation
of Theorem 3(1), and equation-level constant parity against this manuscript.
4. Pure-Init Lean 4.36.0 formalization: The module HorodeckiOppenheimWinter.lean
(in lean/) contains 26 theorems and 2 definitions built under warning-as-error enforcement
(-DwarningAsError=true) with zero sorry, zero admit, zero native_decide, and no Mathlib dependency. Auditing 17 principal theorem declarations via AuditAxioms.lean under a
strict CI whitelist parser confirms that every audited declaration uses only standard axioms
within {propext, Quot.sound} (zero Classical.choice).
Table 1 states the exact, honest scope of the Lean 4 formalization: all continuous real/complex
operator-analytic steps (Schatten norms, three-factor noncommutative Hölder inequality, spectral
decomposition on Cn , partial-transpose operator calculus, and infinite-dimensional Sp duality)
14


are proved analytically in Sections 2 and 3; the Lean 4 module formally verifies the underlying
discrete N/Z algebraic, combinatorial, number-theoretic, and integer-certificate core steps listed
in Table 1.
Table 1: Honest mapping between manuscript steps and the 17 audited Pure-Init Lean 4.36.0
declarations in lean/HorodeckiOppenheimWinter.lean (out of 26 theorems and 2 definitions).
Every audited declaration uses only standard axioms within {propext, Quot.sound} (zero
Classical.choice).
Manuscript Step

Lean 4.36.0 Declaration(s)

Exact Formalized Statement and Domain

Lemma 2 (Step 4
factor)

cauchy_schwarz_fin

Lemma 3 (TB swap)

weighted_hs_pt_invariance_B,
weighted_hs_pt_invariance_full

Theorem 1 (Combining
step)

master_holder_combinator

Theorem 3 (Rigidity
step)

eigenspace_separation

Theorem 3(2)
(Obstruction)

classical_equality_perfect_square,
classical_non_square_2, _3

Theorem 2(2) (p = 1)

sym_asym_trace_norm_le_five_quarters,
sym_asym_trace_norm_lt_sqrt2

Theorem 2(2) (p > 2)

schatten_p_violation_d2_p6, _d4_p4,
_d8_p3
had4_orthogonal,
locking_d4_beats_product_bound,
locking_master_bound_universal,
locking_beats_product_universal

Over
N → Z,
P Z: ∀n ∈ N, f :P
( k<n f (k))2 ≤ n k<n f (k)2 (integer model of
the dQ factor)
Over Z: finite-sum index-swap identities for integer
weight and entry arrays (algebraic model of
Lemma 3)
Over N:
L2 ≤ AB ∧ A ≤ dC dQ ∧ B ≤ λdQ ⇒ L2 ≤ λdC d2Q
(assumes scalar inequalities; no operator Hölder)
Over N>0 : pq ′ = p′ q ∧ pq = p′ q ′ ⇒ p = p′ ∧ q = q ′
(discrete arithmetic model of the positive-real
eigenvalue step)
Over N: ∀dC , r > 0, k : dC r2 = k2 ⇒ ∃m, dC = m2 ,
plus 2, 3 non-squares (operator reduction proved
analytically)
Over N: cleared-denominator inequalities
4(d2 + d − 1) ≤ 5d2 and (d2 + d − 1)2 < 2d4 for all
d≥2
Exact integer numerator inequalities for
(d, p) ∈ {(2, 6), (4, 4), (8, 3)}
Over Z/N: unnormalized 4 × 4 Hadamard
orthogonality H2 H2T = 4I4 , multiplicity arithmetic
8 · 2 + 32 · 1 = 3 · 16, and reductions 1 + s ≤ 2s
(s ≥ 1), 1 < d (d ≥ 2)

Theorem 5 (d = 4 and
d ≥ 2)

A

Self-Contained Exact Rational Certificates

All exact rational constants below are recorded verbatim in verify/CERTIFICATES.json (verified
by verify/verify_zero_float.py with AST_AUDIT=(0,0,0)), and all decimal expansions are
independently computed at 60-digit working precision by verify/hp_check.py.
Certificate 1 (Non-flat, non-commuting rational tripartite state, dX = dA = dB = 2).
1/2
Let ρA = diag(16/25, 9/25) (so ρA = diag(4/5, 3/5)) and ρB = diag(144/169, 25/169) (so
1/2
2
ρB = diag(12/13, 5/13)), with D = ρA ⊗ ρB . Let U = I4 − 25
uuT be the rational Householder

I
U
reflection for u = (2, 1, 2, 4)T (U T U = I4 ), and set M = 12 U4T I4 (an orthogonal rank-4 projector)
and ρXAB = (I2 ⊗ D1/2 )M (I2 ⊗ D1/2 ). Exact rational verification confirms ρXAB ≥ 0 of rank 4,
Tr(ρXAB ) = 1, TrX (ρXAB ) = D, 2I8 − M > 0, and exact weighted Hilbert-Schmidt invariance
2431057
∥B∥22 = ∥Z∥22 =
< 2 = dX
2640625


2850193
gap
.
2640625


Diagonalizing X in the {|+⟩, |−⟩} basis decomposes ρXAB = |+⟩⟨+|X ⊗ (D − vv T ) + |−⟩⟨−|X ⊗ vv T
1
with v = 15 D1/2 u = 325
(96, 20, 72, 60)T , which shows that ρXAB is separable across X : AB while
entangled across XA : B. Exact rational verification shows (D − vvT )TB > 0 (PPT), while the
864
1 96 20
two-qubit rank-1 block vv T has coefficient determinant det 325
72 60 = 21125 , yielding the exact

15


rational partial-transpose trace norm
1728
22853
=
21125
21125
= 1.0817988165680473372781065088757396449704142011834 . . . ∈ (1, 2),

B
∥ρTXAB
∥1 = 1 +

consistent with Theorem 3(1) because ρB has simple eigenvalues.
Certificate 2 (Exact saturation for quantum and classical registers).
+
• Quantum dX = 2, dA = dB = 2: ρXAB = diag(3/4, 1/4)A ⊗ |Φ+
2 ⟩⟨Φ2 |XB satisfies (16) with
TB
TB
TB
|ρXAB | = I2 ⊗ ρA ⊗ (I2 /2), ∥ρXAB ∥1 = 2, and ∥ρXAB ∥22 = 5/8 = 2 · (10/16) · (1/2) (saturating
Theorem 2(1) at p = 1 and p = 2, and confirmed at p = 3/2 in hp_check.py).
+
TB 2
• Quantum dX = 3, dA = 1, dB = 3: ρXAB = |Φ+
3 ⟩⟨Φ3 |XB satisfies (3Π ) = I9 and
B
∥ρTXAB
∥1 = 3.

• Classical perfect square dC = 4, dA = dB = 2: The uniform mixture of the four rational
Bell projectors |Φ± ⟩⟨Φ± |, |Ψ± ⟩⟨Ψ± | (associated with √12 (|00⟩ ± |11⟩) and √12 (|01⟩ ± |10⟩))
√
P
B
satisfies (17) with 4c=1 Πc = I4 , (2ΠTc B )2 = I4 , and ∥ρTCAB
∥1 = 2 = 4.
(d)

Certificate 3 (Schatten-p phase transition for ρCAB ). Table 2 lists the exact rational partial(d) T
transpose trace norms at p = 1 and exact integer strict violations of ∥ρCABB ∥pp ≤ 2∥ρA ∥pp ∥ρB ∥pp for
p > 2 (with p-th roots evaluated by verify/hp_check.py).
Table 2: Exact rational values (from verify/CERTIFICATES.json) and high-precision p-th roots
(d)
(from verify/hp_check.py) for the classical-qubit symmetric/antisymmetric family ρCAB of
Theorem 2(2).
d

∥ρCABB ∥1

(d) T

Tested p > 2

Numerator LHSp

Numerator RHSp

Exact ratio

Ratio1/p (60-digit check)

2
3
4
8

5/4
11/9
19/16
71/64

6
N/A
4
3

736
N/A
736
1198

512
N/A
512
1024

23/16
N/A
23/16
599/512

1.062350864295 . . . > 1
N/A
1.094969351547 . . . > 1
1.053704788798 . . . > 1

Certificate 4 (Explicit 64 × 64 purely rational separable-marginal locking state at
d = 4). Using the rational 4 × 4 Sylvester-Hadamard matrix
1 1
1
1

1 1 −1 1 −1

H2 = 

2 1 1 −1 −1
1 −1 −1 1




(4)

in (20) yields a 64 × 64 rational rank-4 density operator ρXAB (dX = 2, dA = 4, dB = 8) whose
P
(4)
marginal ρAB = I22 ⊗ 14 3j=0 |j⟩⟨j|A ⊗ |j⟩⟨j|B1 is diagonal separable. Exact rational verification
(4)

checks feasibility of λ = 4 (ρAB ≤ 4(I4 /4 ⊗ I8 /8)), while Theorem 5(2) establishes optimality
(4)
prod (A : B)
TB
64×64 is diagonal in the
Imax
ρ(4) = log2 4 = 2. The exact modulus S = |(ρXAB ) | ∈ Q
computational basis with 8 entries equal to 1/8 (at x = b0 , j = b1 ), 32 entries equal to 1/16
(at x ̸= b0 ), and 24 zero entries; exact rational multiplication confirms S ≥ 0, rank(S) = 40,
(4)
S 2 = ((ρXAB )TB )2 , and
1
1
+ 32 ·
= 3 > 2 = dX ,
8
16
√
while obeying Theorem 1(1)’s master bound 3 ≤ 2 4 = 4.
(4) T

∥ρXABB ∥1 = Tr(S) = 8 ·

16


Certificate 5 (Non-product correlated GHZ3 state, dX = dA = dB = 2). For ρXAB =
|GHZ3 ⟩⟨GHZ3 | with |GHZ3 ⟩ = √12 (|000⟩ + |111⟩), ρAB = 12 (|00⟩⟨00| + |11⟩⟨11|) ≤ 2(I2 /2 ⊗ I2 /2)
TB
2
(λ = 2),
√ giving ∥Z∥2 = 4 = λdX (tight in (11)) and exact partial-transpose trace norm ∥ρXAB ∥1 =
2 ≤ 2 2.

References
[1] A. Abeyesinghe, I. Devetak, P. Hayden, and A. Winter, The mother of all protocols: restructuring quantum information’s family tree, Proc. R. Soc. A 465 (2009), 2537-2563.
[2] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, vol. 169, Springer, New York,
1997.
[3] N. Ciganović, N. J. Beaudry, and R. Renner, Smooth max-information as one-shot generalization for mutual information, IEEE Trans. Inf. Theory 60 (2014), 1573-1581.
[4] M. Christandl and A. Winter, Uncertainty, monogamy, and locking of quantum correlations,
IEEE Trans. Inf. Theory 51 (2005), 3159-3165.
[5] N. Datta, Min- and max-relative entropies and a new entanglement monotone, IEEE Trans.
Inf. Theory 55 (2009), 2816-2826.
[6] K. Horodecki, M. Horodecki, P. Horodecki, and J. Oppenheim, Locking entanglement with a
single qubit, Phys. Rev. Lett. 94 (2005), 200501.
[7] M. Horodecki, J. Oppenheim, and A. Winter, Quantum mutual independence, preprint
arXiv:0902.0912v2 (2009).
[8] M. B. Plenio, Logarithmic negativity: A full entanglement monotone that is not convex, Phys.
Rev. Lett. 95 (2005), 090503.
[9] G. Vidal and R. F. Werner, Computable measure of entanglement, Phys. Rev. A 65 (2002),
032314.
[10] X. Wang and M. M. Wilde, α-logarithmic negativity, Phys. Rev. A 102 (2020), 032416.

17
