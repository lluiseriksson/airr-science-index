# Complete Resolution of Shirokov's Bounded-Energy and Relative-Entropy Conjectures for Continuity of the Von Neumann Entropy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1CBE2NEZWP85QBK5/](https://airr.science/papers/ARR-2026-1CBE2NEZWP85QBK5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1CBE2NEZWP85QBK5/ARR-2026-1CBE2NEZWP85QBK5-v1.pdf](https://airr.science/papers/ARR-2026-1CBE2NEZWP85QBK5/ARR-2026-1CBE2NEZWP85QBK5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1CBE2NEZWP85QBK5` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem118
- **AIRR-RATING-1.4 Screening:** 7.90/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261cbe2nezwp85qbk5.v1](https://n2t.net/ark:/77985/a1arr20261cbe2nezwp85qbk5.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Shirokov's Bounded-Energy and Relative-Entropy Conjectures for Continuity of the Von Neumann Entropy. AIRR.SCIENCE, ARR-2026-1CBE2NEZWP85QBK5 (v1). https://airr.science/papers/ARR-2026-1CBE2NEZWP85QBK5/

```bibtex
@article{arr_2026_1cbe2nezwp85qbk5,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Shirokov's Bounded-Energy and Relative-Entropy Conjectures for Continuity of the Von Neumann Entropy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1CBE2NEZWP85QBK5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1CBE2NEZWP85QBK5/},
}
```

## Abstract

Let be a separable Hilbert space and () be the set of quantum states equipped with the trace-norm topology. For a positive self-adjoint operator H on, let g(H):= \ > 0: e^- H < + \ and _H,h:= \ (): (H) h\. It is classical that the von Neumann entropy S() = - () is continuous on _H,h whenever g(H) = 0. In 2012, M.~E.~Shirokov (arXiv:1201.1093) proved the converse in the commutative (Shannon) setting and formulated two equivalent open conjectures for general non-commuting subsets of quantum states: Conjecture~1 asks whether every nonempty closed convex subset () on which S is continuous is contained in _H,h for some positive self-adjoint Hamiltonian H with g(H) = 0 and h > 0; Conjecture~2 asks for a state () such that D(\|) is continuous and bounded on; and an equivalent formulation asks for an orthonormal basis in which the diagonal Shannon entropy is continuous on. Following Shirokov's convention, continuity of an entropy or relative-entropy functional on a subset of states means finite-valued continuity into R. We prove both conjectures unconditionally for every separable Hilbert space, and strengthen them by constructing a positive self-adjoint Hamiltonian H' with g(H') = 0 whose mean-energy functional (H') is itself continuous and bounded on. Building on standard foundations of functional analysis and quantum information theory without invoking infinite-dimensional modular operator theory, the proof combines four steps to bridge the non-commutative obstruction: (i) a quantitative infinite-dimensional Araki-Lieb block-pinching bound (A) (PAP) + (QAQ) (A) + (A)\,h_2((QA)/ (A)); (ii) uniform tail-entropy convergence _ (P_n^ P_n^) 0 in any prescribed orthonormal basis; (iii) a dyadic block-pinching amplifier () = _k=1^ 2^k Q_k Q_k that eliminates inter-block coherences while preserving intra-block coherences, whose normalized image () = \ ()/ (

## Full Text

AIRR.SCIENCE · ARR-2026-1CBE2NEZWP85QBK5 v1 [Mathematics] 19 Dec 2026

Complete Resolution of Shirokov’s Bounded-Energy and
Relative-Entropy Conjectures for Continuity of the Von Neumann
Entropy
Lluis Eriksson
December 2026
Abstract
Let H be a separable Hilbert space and S(H) be the set of quantum states equipped with
the trace-norm topology. For a positive self-adjoint operator H on H, let g(H) := inf{λ >
0 : Tr e−λH < +∞} and KH,h := {ρ ∈ S(H) : Tr(Hρ) ≤ h}. It is classical that the von
Neumann entropy S(ρ) = − Tr(ρ ln ρ) is continuous on KH,h whenever g(H) = 0. In 2012,
M. E. Shirokov (arXiv:1201.1093) proved the converse in the commutative (Shannon) setting
and formulated two equivalent open conjectures for general non-commuting subsets of quantum
states: Conjecture 1 asks whether every nonempty closed convex subset A ⊆ S(H) on which S
is continuous is contained in KH,h for some positive self-adjoint Hamiltonian H with g(H) = 0
and h > 0; Conjecture 2 asks for a state σ ∈ S(H) such that ρ 7→ D(ρ∥σ) is continuous and
bounded on A; and an equivalent formulation asks for an orthonormal basis in which the
diagonal Shannon entropy is continuous on A.
Following Shirokov’s convention, continuity of an entropy or relative-entropy functional
on a subset of states means finite-valued continuity into R. We prove both conjectures
unconditionally for every separable Hilbert space H, and strengthen them by constructing a
positive self-adjoint Hamiltonian H ′ with g(H ′ ) = 0 whose mean-energy functional ρ 7→ Tr(H ′ ρ)
is itself continuous and bounded on A. Building on standard foundations of functional analysis
and quantum information theory without invoking infinite-dimensional modular operator theory,
the proof combines four steps to bridge the non-commutative obstruction: (i) a quantitative
infinite-dimensional Araki-Lieb block-pinching bound η(A) ≤ η(P AP ) + η(QAQ) ≤ η(A) +
Tr(A) h2 (Tr(QA)/ Tr(A)); (ii) uniform tail-entropy convergence supρ∈A η(Pn⊥ ρPn⊥ ) → 0 in any
P∞
prescribed orthonormal basis; (iii) a dyadic block-pinching amplifier Ψ(ρ) = k=1 2k Qk ρQk
that eliminates inter-block coherences while preserving intra-block coherences, whose normalized
b
image Ψ(A)
= {Ψ(ρ)/ Tr(Ψ(ρ)) : ρ ∈ A} =: Bb is a compact convex set of block-diagonal states
with uniform entropy bound S∗ (n1 ) = ln n1 + e−1 + 1 + 5 ln 2; and (iv) finite-dimensional
b from which
hyperplane separation producing a block-diagonal Gibbs reference state γ∗ ∈ B,
H and its rational sublinear mollification H ′ are explicitly built with closed-form energy and
partition-function bounds. Notably, the eigenbasis of H differs from any prescribed orthonormal
basis solely by unitary rotations inside finite-dimensional blocks Qk . We also construct an
explicit dyadic-shell pure-state witness showing that leaving a prescribed basis unrotated can
fail even on a singleton pure state, establish necessity of the key structural hypotheses and
sharpness of the pinching coefficient, and accompany the analytic proof with exact zero-float
rational interval enclosures, 60-digit working-precision numerical checks, adversarial tests, and
a pure Init-only Lean 4.36.0 mechanization of 17 finite-sum, algebraic, and witness-recurrence
identities.

1

Introduction and Main Results

Let H be a separable complex Hilbert space, let T (H) denote the Banach space of trace-class
operators on H equipped with the trace norm ∥X∥1 = Tr |X|, let T+ (H) be its positive cone, and
let S(H) := {ρ ∈ T+ (H) : Tr ρ = 1} be the set of quantum states (density operators). Throughout
this paper, ln denotes the natural logarithm, h2 (q) := −q ln q − (1 − q) ln(1 − q) for q ∈ [0, 1] (with
1


0 ln 0 := 0) denotes the binary entropy, and for any positive trace-class operator A ∈ T+ (H) with
spectral eigenvalues {λi }i≥1 we define the unnormalized entropy
η(A) := − Tr(A ln A) = −

X

λi ln λi .

(1)

i≥1

When Tr A ≤ 1, every eigenvalue satisfies λi ∈ [0, 1], so every summand −λi ln λi is nonnegative
and η(A) ∈ [0, +∞] is unconditionally well defined. For a state ρ ∈ S(H), S(ρ) := η(ρ) is the von
Neumann entropy. (We use S(ρ) for von Neumann entropy and H, H ′ for positive self-adjoint
Hamiltonians to avoid any symbol collision between entropy and Hamiltonian.) Throughout
this paper, following Shirokov [10, Section 2, p. 7], continuity of an extended-real entropy or
relative-entropy functional on a subset A ⊆ S(H) always means finite-valued continuity, that
is, the functional takes finite values on A and is continuous into R. For any positive trace-class
operator X, we write supp(X) consistently for its orthogonal support projection onto
(ker X)⊥ .
R
For a positive self-adjoint operator H on H with spectral decomposition H = [0,∞) t dEH (t)
P
and a positive trace-class operator A ∈ T+ (H) with spectral decomposition A = a sa |ϕa ⟩⟨ϕa |
(sa > 0), the generalized expectation Tr(HA) ∈ [0, +∞] is defined via the quadratic form of H 1/2 :
Tr(HA) :=

X
a

Z

sa
[0,∞)

t d⟨ϕa |EH (t)|ϕa ⟩.

(2)

When H = ∞
with hj ≥ 0 and orthonormal eigenbasis
j=1 hj |fj ⟩⟨fj | has purely discrete spectrum
P∞
{|fj ⟩}∞
,
Tonelli’s
theorem
yields
Tr(HA)
=
h
⟨f
j
j |A|fj ⟩ ∈ [0, +∞]. Define the Gibbs
j=1
j=1
threshold parameter
P

g(H) := inf λ > 0 : Tr(e−λH ) < +∞ ∈ [0, +∞],


(3)

and for h > 0, the bounded-energy slice
KH,h := ρ ∈ S(H) : Tr(Hρ) ≤ h .

(4)


Note that whenever g(H) < +∞, the operator e−λH is trace-class for some λ > 0, so H
automatically has purely discrete spectrum accumulating only at +∞ (if dim H = ∞).
Following Lindblad [6, 7], for two states ρ, σ ∈ S(H) with complete orthonormal eigenbases
{|ϕa ⟩} (eigenvalues sa ≥ 0, including sa = 0 on ker ρ) and {|ψb ⟩} (eigenvalues σb ≥ 0), the
quantum relative entropy is
D(ρ∥σ) :=

X

|⟨ϕa |ψb ⟩|2 sa (ln sa − ln σb ) − (sa − σb ) ∈ [0, +∞],


(5)

a,b

where each term is nonnegative by Klein’s scalar inequality x(ln x−ln y)−(x−y) ≥ 0 for x ≥ 0 and
y > 0 (with the conventions x ln(x/0) = +∞ for x > 0, 0 ln(0/0) = 0, and |⟨ϕa |ψb ⟩|2 · (+∞) := 0
whenever ⟨ϕa |ψb ⟩ = 0).
In infinite-dimensional quantum information theory, the von Neumann entropy S is concave,
nonnegative, and lower semicontinuous on S(H), but takes the value +∞ on a dense subset of
S(H) [13, 3]. For any positive self-adjoint operator H with purely discrete spectrum of finite
multiplicity (an H-operator) and minimum eigenvalue hm (H), it has been shown by Wehrl [13]
and Shirokov [9, Proposition 1a, pp. 7 to 8] that for every h > hm (H):
S is finite on KH,h ⇐⇒ g(H) < +∞,
S is finite and continuous on KH,h ⇐⇒ g(H) = 0,
while the sufficient implications (g(H) < +∞ ⇒ S is finite on KH,h , and g(H) = 0 ⇒ S is
finite and continuous on KH,h ) hold for every positive self-adjoint H and every h > 0. Moreover,
Shirokov [9, Corollary 5; published Part I, Corollary 7] established that finiteness of S on a closed
2


convex set A ⊆ S(H) is equivalent to the existence of H with g(H) < +∞ and h > 0 such that
A ⊆ KH,h . To complete this fundamental characterization, Shirokov [12] proved the corresponding
continuity equivalence in the commutative (classical Shannon entropy) case ([12, Proposition 1]),
verified special non-commuting cases ([12, Proposition 2(i) to (iii)]), and formulated two equivalent
conjectures for general subsets of quantum states:
• Shirokov Conjecture 1 ([12, Section 3, p. 4]): Every closed convex set A ⊆ S(H)
on which the von Neumann entropy is continuous is contained in KH,h for some positive
self-adjoint operator H with g(H) = 0 and h > 0.
• Shirokov Conjecture 2 ([12, Section 3, p. 5]): For every closed convex set A ⊆ S(H)
on which the von Neumann entropy is continuous, there exists a state σ ∈ S(H) such that
the relative entropy ρ 7→ D(ρ∥σ) is continuous and bounded on A.
• Basis-Diagonal Continuity Formulation ([12, Section 3, p. 5]): Conjecture 1 holds
if and only if, for every closed convex set A ⊆ S(H) on which S is continuous, there
exists an orthonormal basis {|fj ⟩} of H such that the diagonal Shannon entropy ρ 7→
P
− j ⟨fj |ρ|fj ⟩ ln⟨fj |ρ|fj ⟩ is continuous on A.
The main theorem of this paper resolves all three formulations unconditionally in full generality
and establishes a strengthened continuous-energy characterization.
Theorem 1 (Complete Resolution of Shirokov’s Conjectures 1 and 2). Let H be a separable
Hilbert space and let A ⊆ S(H) be a nonempty closed convex subset of quantum states (with
respect to the trace-norm topology). The following five conditions are equivalent:
(1) The von Neumann entropy ρ 7→ S(ρ) is finite and continuous on A.
(2) There exist a positive self-adjoint operator H on H with g(H) = 0 and a constant h > 0
such that A ⊆ KH,h (Shirokov Conjecture 1).
(3) There exists a positive self-adjoint operator H ′ on H with g(H ′ ) = 0 such that the mean-energy
functional ρ 7→ Tr(H ′ ρ) is continuous and bounded on A.
(4) The von Neumann entropy S is finite and continuous on A, and there exists a full-rank state
σ ∈ S(H) with S(σ) < +∞ such that the quantum relative entropy ρ 7→ D(ρ∥σ) is finite,
continuous, and bounded on A (Shirokov Conjecture 2).
(5) There exists an orthonormal basis {|fj ⟩} of H such that the diagonal Shannon entropy
P
ρ 7→ − j ⟨fj |ρ|fj ⟩ ln⟨fj |ρ|fj ⟩ is finite and continuous on A.
Moreover, when dim H = ∞ and (1) holds, for any prescribed orthonormal basis {|ei ⟩}∞
i=1 of
P
H with partial projections Pn = ni=1 |ei ⟩⟨ei |, there exists a strictly increasing cutoff sequence
0 = n0 < n1 < n2 < . . . such that the operators H, H ′ , the state σ, and the basis {|fj ⟩} in (2) to
(5) can be chosen block-diagonal with respect to the finite-dimensional blocks Qk := Pnk − Pnk−1
(k ≥ 1), with the explicit quantitative bounds
sup Tr(H ′ ρ) ≤ sup Tr(Hρ) ≤ 8S∗ (n1 ),

ρ∈A

ρ∈A

S∗ (n1 ) := ln n1 + e−1 + 1 + 5 ln 2,

(6)

and, for every λ > 0, setting K(λ) := max(1, ⌈log2 (1/λ)⌉) and K1 (λ) := ⌈1/λ⌉,
Tr(e−λH ) ≤ nK(λ)−1 + 1 + nK1 (λ)−1 +

e−λ
< +∞.
1 − e−λ

(7)

As an immediate application, Theorem 1 removes the finite-dimensionality restriction dim K <
+∞ from Shirokov’s output-entropy result [12, Proposition 2(iii)].
3


Corollary 2 (Continuous Output Entropy of Positive Linear Maps). Let K and H be separable
Hilbert spaces, let C ⊆ S(K) be a nonempty compact convex subset of states, and let Φ : T (K) →
T (H) be a bounded positive linear map satisfying Φ(C) ⊆ S(H) (in particular, any quantum
channel). Then the output entropy ρ 7→ S(Φ(ρ)) is finite and continuous on C if and only if
there exists a positive self-adjoint operator H ′ on H with g(H ′ ) = 0 such that ρ 7→ Tr(H ′ Φ(ρ)) is
continuous and bounded on C.
Remark 3 (Bridging the Non-Commutative Obstruction). In the commutative proof ([12,
Proposition 1]), all states share a fixed diagonalizing basis {|ei ⟩}, so coordinatewise amplification
{xi } 7→ {yi xi } preserves diagonal form and yields a bounded-entropy image to which [11, Lemma 2;
published version, Lemma 3, p. 1546] applies. For non-commuting states, coordinatewise pinching
in a fixed basis {|ei ⟩} can yield +∞ Shannon entropy even on a singleton pure state (Proposition 10),
while unpinched conjugation Y 1/2 ρY 1/2 mixes eigenvalues across energy scales and breaks entropy
P
k
additivity. Our dyadic block-pinching amplifier Ψ(ρ) = ∞
k=1 2 Qk ρQk resolves this tension by
destroying only inter-block coherences (restoring exact entropy additivity across k) while preserving
all intra-block coherences inside the finite-dimensional subspaces ran(Qk ). Moreover, because
Bb consists exclusively of block-diagonal states with finite-dimensional blocks, all properties of
relative entropy on Bb reduce to sums of finite-dimensional matrix blocks, eliminating any reliance
on infinite-dimensional modular operator theory.

2

Compactness, Infinite-Dimensional Block Pinching, and Uniform Tail Convergence

When dim H = d < ∞, Theorem 1 holds trivially: every state has S(ρ) ≤ ln d continuously on
S(H), and choosing H = H ′ = 0, h = 1, σ = IH /d, and any orthonormal basis gives g(0) = 0,
Tr(e−λ·0 ) = d, and D(ρ∥σ) = ln d − S(ρ). Throughout Sections 2 to 4 we therefore assume that
H is separable and infinite-dimensional.

2.1

Boundedness and Compactness from Finite Entropy

For completeness, we give a direct proof that finiteness of S on a closed convex set A ⊆ S(H)
forces both uniform boundedness of S and trace-norm compactness of A (cf. [9, Corollary 5;
published Part I, Corollary 7]).
Lemma 4 (Boundedness and Compactness). Let A ⊆ S(H) be a nonempty closed convex set on
which S(ρ) < +∞ for every ρ ∈ A. Then:
(a) S0 := supρ∈A S(ρ) < +∞;
(b) A is compact in the trace-norm topology.
Proof. Part (a). Suppose for contradiction that for each n ≥ 1 there exists ρn ∈ A with S(ρn ) ≥ 2n .
P
The trace-norm convergent series ρ̄ := ∞
2−n ρn lies in A because A is closed and convex. For
PN n=1
P
−n
N −n ρ ∈ S(H),
every integer N ≥ 1, writing ρ̄ = n=1 2 ρn + 2−N τN with τN := ∞
n
n=N +1 2
concavity and nonnegativity of S yield
S(ρ̄) ≥

N
X

2−n S(ρn ) + 2−N S(τN ) ≥

n=1

N
X

2−n · 2n = N.

n=1

Letting N → ∞ gives S(ρ̄) = +∞, contradicting finiteness of S on A.
Part (b). By the trace-norm compactness criterion for subsets of S(H) [4, p. 2] (see also [10,
Proposition 6]), a closed subset A ⊆ S(H) is compact in trace norm if and only if for every ε > 0
there exists a finite-rank orthogonal projection P such that supρ∈A Tr(P ⊥ ρ) ≤ ε. Suppose for
4


contradiction that A is not compact; then there exists ε ∈ (0, 1) such that supρ∈A Tr(P ⊥ ρ) > ε
for every finite-rank projection P .
We construct inductively states ρ1 , ρ2 , · · · ∈ A and pairwise orthogonal finite-rank projections
E1 , E2 , . . . satisfying Tr(Ej ρj ) ≥ ε/2 for all j ≥ 1. Pick any ρ1 ∈ A; since Tr ρ1 = 1, choose
a finite-rank projection E1 with Tr(E1 ρ1 ) ≥ ε/2, and set F1 := E1 . Given ρ1 , . . . , ρk−1 and
⊥ ρ ) > ε. Because
finite-rank Fk−1 := E1 + · · · + Ek−1 , our assumption yields ρk ∈ A with Tr(Fk−1
k
⊥ ρ F ⊥ is positive trace-class, we may choose a finite-rank subprojection E ≤ F ⊥ with
Fk−1
k k−1
k
k−1
Tr(Ek ρk ) ≥ ε/2, and set Fk := Fk−1 + Ek .
P
Fix any integer N ≥ max(4, ⌈2 exp(2 ln 2/ε)⌉) and let ρ̄N := N1 N
j=1 ρj ∈ A. Set q̄j :=
P
Tr(Ej ρ̄N ) ≥ 0 for 1 ≤ j ≤ N . Since E1 , . . . , EN are pairwise orthogonal, N
j=1 q̄j ≤ Tr(ρ̄N ) = 1.
Consider G := {j ∈ {1, . . . , N } : q̄j ≤ 2/N } and B := {1, . . . , N } \ G. If B = ∅, then |G| =
P
N ≥ N/2; if B =
̸ ∅, then 1 ≥ j∈B q̄j > |B| · (2/N ), so |B| < N/2 and |G| = N − |B| ≥ N/2
(a natural-number version of this counting lemma is mechanized as pigeonhole_half_small in
Lean 4).
For each j ∈ {1, . . . , N }, consider the binary measurement channel Mj (ω) := Tr(Ej ω)|1⟩⟨1| +
P
Tr(Ej⊥ ω)|0⟩⟨0|. Since S(ρ̄N ) ≤ S0 < +∞, every S(ρj ) ≤ S0 < +∞, and N1 N
j=1 Tr(ρj (− ln ρ̄N )) =
S(ρ̄N ) < +∞ (nonnegative summands), Donald’s identity [2] (see [9, eqs. (2) to (3)]) and
monotonicity of quantum relative entropy under completely positive trace-preserving channels [8]
yield
N
N

1 X
1 X
1 X
d2 Tr(Ej ρj ) ∥ q̄j ,
(8)
S(ρj ) =
D(ρj ∥ρ̄N ) ≥
S(ρ̄N ) ≥ S(ρ̄N ) −
N j=1
N j=1
N j∈G
where d2 (a∥b) := a ln(a/b) + (1 − a) ln((1 − a)/(1 − b)) for a, b ∈ (0, 1) (and d2 (1∥b) = ln(1/b)).
Notice that for all a ∈ (0, 1] and b ∈ (0, 1), since (1 − a) ln(1/(1 − b)) ≥ 0 and h2 (a) ≤ ln 2,
d2 (a∥b) = a ln

1
1
1
+ (1 − a) ln
− h2 (a) ≥ a ln − ln 2.
b
1−b
b

For every j ∈ G, we have aj := Tr(Ej ρj ) ≥ ε/2 and 0 < q̄j ≤ 2/N < 1 (since q̄j ≥ N1 Tr(Ej ρj ) ≥
ε
ε
N
2N > 0). Because N ≥ 2 exp(2 ln 2/ε), we have 2 ln 2 − ln 2 ≥ 0, so |G|/N ≥ 1/2 validly yields
|G|
S0 ≥ S(ρ̄N ) ≥
N


ε N
1
ln
− ln 2 ≥
2
2
2


ε N
ln
− ln 2 .
2
2


As N → ∞, the right-hand side diverges to +∞, contradicting S0 < +∞. Thus A is compact in
trace norm.

2.2

Quantitative Infinite-Dimensional Block-Pinching Inequality

We now record the quantitative Araki-Lieb block-pinching bound on T+ (H) in infinite dimensions,
deriving the subadditivity step directly from Schmidt decomposition, Tonelli’s theorem, and
Klein’s scalar inequality.
Lemma 5 (Infinite-Dimensional Quantitative Block Pinching). Let A ∈ T+ (H) satisfy 0 <
Tr(A) ≤ 1, and let P, Q be orthogonal projections on H with P + Q = IH . Setting t := Tr(A) and
q := Tr(QA)/t ∈ [0, 1], we have
η(A) ≤ η(P AP ) + η(QAQ) ≤ η(A) + t h2 (q),

(9)

with the convention that both inequalities hold in [0, +∞] (so η(A) < +∞ if and only if η(P AP ) +
η(QAQ) < +∞). For A = 0, both sides vanish.
Proof. First consider the normalized case t = 1, i.e., ρ = A ∈ S(H). Define the self-adjoint
unitary U := P − Q (U 2 = IH ). Then P ρP + QρQ = 12 (ρ + U ρU ). By concavity and unitary
invariance of the von Neumann entropy on S(H),
1
1
η(P ρP ) + η(QρQ) = S(P ρP + QρQ) = S ρ + U ρU
2
2


5


1
1
≥ S(ρ) + S(U ρU ) = S(ρ) = η(ρ),
2
2


proving the left inequality of (9).
For the right inequality in the normalized case t = 1, we may assume S(ρ) < +∞ (otherwise
the right-hand side is +∞ and the bound is trivial). Define the isometry V : H → H ⊗ C2
by V |ϕ⟩ := P |ϕ⟩ ⊗ |0⟩ + Q|ϕ⟩ ⊗ |1⟩, and set ωAB := V ρV ∗ ∈ S(HA ⊗ HB ), where HA = H
and HB = C2 . Because V is an isometry, ωAB has the same nonzero eigenvalues as ρ, so
S(ωAB ) = S(ρ) < +∞. Its marginals are
ωA = TrB (ωAB ) = P ρP + QρQ,

ωB = TrA (ωAB ) = (1 − q)|0⟩⟨0| + q|1⟩⟨1|,

so S(ωB ) = h2 (q) ≤ ln 2 < +∞. Let |Ψ⟩ABE ∈ HA ⊗ HB ⊗ HE be a purification of ωAB on a
P
P √
separable Hilbert space HE (explicitly, if ωAB = a sa |χa ⟩⟨χa |, take |Ψ⟩ABE = a sa |χa ⟩AB ⊗
|ea ⟩E ). By Schmidt decomposition across the bipartitions (AB)|E and A|(BE), the reduced states
satisfy S(ωE ) = S(ωAB ) = S(ρ) < +∞ and S(ωBE ) = S(ωA ) = S(P ρP + QρQ).
We verify subadditivity S(ωBE ) ≤ S(ωB ) + S(ωE ) directly via Tonelli’s theorem (cf. [1, 5]). Let
P
τ := ωB ⊗ ωE ∈ S(HB ⊗ HE ), with spectral decomposition τ = j µj |uj ⟩⟨uj | on ran(supp(τ )) =
P
ran(supp(ωB )) ⊗ ran(supp(ωE )) where µj > 0 and j µj = 1. Since ker ωB ⊗ HE + HB ⊗ ker ωE ⊆
ker ωBE , we have supp(ωBE ) ≤ supp(τ ). Let {|ϕa ⟩} be an orthonormal basis of ran(supp(τ ))
P
consisting of eigenvectors of ωBE with eigenvalues ra ≥ 0 ( a ra = 1), and set pa,j := |⟨ϕa |uj ⟩|2 .
Rewriting Klein’s scalar inequality in explicitly nonnegative form gives
0 ≤ ra (− ln ra ) + ra ≤ ra (− ln µj ) + µj

(∀a, j).

Multiplying by pa,j ≥ 0 and summing over all a, j by Tonelli’s theorem (with a,j pa,j ra = 1,
P
P
P
a,j pa,j µj = 1, and
a,j pa,j ra (− ln µj ) =
j ⟨uj |ωBE |uj ⟩(− ln µj ) = S(ωB ) + S(ωE ) < +∞,
since ωBE has marginals ωB , ωE ) directly establishes finiteness of the left-hand sum and yields
P

S(P ρP + QρQ) + 1 = S(ωBE ) + 1 ≤ S(ωB ) + S(ωE ) + 1 = h2 (q) + S(ρ) + 1,
whence S(P ρP + QρQ) ≤ S(ρ) + h2 (q).
Finally, for general A ∈ T+ (H) with 0 < t = Tr(A) ≤ 1, apply the normalized inequalities
to ρ := A/t, multiply by t, and add −t ln t to all three members. Using the identity η(X) =
Tr(X)S(X/ Tr X) − Tr(X) ln Tr(X) together with orthogonality of P AP and QAQ yields
P AP + QAQ
tS
t


− t ln t = η(P AP + QAQ) = η(P AP ) + η(QAQ),

establishing (9).

2.3

Uniform Tail-Entropy Convergence in Any Orthonormal Basis

We next show that continuity of S on a compact set A ⊆ S(H) forces the unnormalized tail
entropy η(Pn⊥ ρPn⊥ ) to vanish uniformly on A in every orthonormal basis.
Lemma 6 (Uniform Tail-Entropy Convergence). Let A ⊆ S(H) be a nonempty compact set on
which S is finite and continuous, and let {|ei ⟩}∞
i=1 be any orthonormal basis of H with finite-rank
P
partial projections Pn := ni=1 |ei ⟩⟨ei | and Pn⊥ := IH − Pn . Then
lim sup Tr(Pn⊥ ρ) = 0

n→∞ ρ∈A

and

lim sup η(Pn⊥ ρPn⊥ ) = 0.

n→∞ ρ∈A

(10)

Proof. Set qn (ρ) := Tr(Pn⊥ ρ). Each qn is continuous on A and decreases pointwise to 0 as n → ∞;
hence by Dini’s theorem on the compact set A, supρ∈A qn (ρ) → 0.
We first show pointwise convergence η(Pn⊥ ρPn⊥ ) → 0 for every fixed ρ ∈ A. By the CauchySchwarz
inequality for Hilbert-Schmidt operators, ∥Pn ρPn − ρ∥1 ≤ ∥Pn⊥ ρ∥1 + ∥Pn ρPn⊥ ∥1 ≤
p
2 qn (ρ) → 0. Since S is lower semicontinuous on S(H) and Tr(Pn ρPn ) = 1 − qn (ρ) → 1, the
6


unnormalized functional η(A) = Tr(A)S(A/ Tr A) − Tr(A) ln Tr(A) is lower semicontinuous at ρ,
giving lim inf n→∞ η(Pn ρPn ) ≥ S(ρ). Applying Lemma 5 to ρ with Pn and Pn⊥ yields
0 ≤ η(Pn⊥ ρPn⊥ ) ≤ S(ρ) + h2 (qn (ρ)) − η(Pn ρPn ).
Taking lim supn→∞ yields limn→∞ η(Pn⊥ ρPn⊥ ) = 0.
Now fix ε > 0. Since supρ∈A qn (ρ) → 0, choose N0 ≥ 1 such that for all n ≥ N0 and all ρ ∈ A,
ε
ε
and
qn (ρ) ln 2 < .
4
4
For each n ≥ 1, define ϕn (ρ) := S(ρ)−η(Pn ρPn ) on A. Because S is continuous on A by hypothesis
and ρ 7→ Pn ρPn is continuous into the finite-dimensional matrix algebra Pn B(H)Pn ∼
= Mn (C) on
which η is continuous, each ϕn is continuous on A. Moreover, Lemma 5 gives
h2 (qn (ρ)) <

η(Pn⊥ ρPn⊥ ) − h2 (qn (ρ)) ≤ ϕn (ρ) ≤ η(Pn⊥ ρPn⊥ )

(∀ρ ∈ A, n ≥ 1).

(11)

⊥
⊥
For each ρ0 ∈ A, pointwise convergence yields an integer n(ρ0 ) ≥ N0 with η(Pn(ρ
ρ0 Pn(ρ
) < ε/4,
0)
0)
hence ϕn(ρ0 ) (ρ0 ) < ε/4. By continuity of ϕn(ρ0 ) , there is a relatively open neighborhood Uρ0 of ρ0
in A on which ϕn(ρ0 ) (ρ) < ε/4. By (11) and the choice of N0 , every ρ ∈ Uρ0 satisfies

ε ε
ε
+ = .
4 4
2
By compactness of A, finitely many neighborhoods Uρ1 , . . . , Uρr cover A; set kj := n(ρj ) and
N := max1≤j≤r kj . For any ρ ∈ A, choose j such that ρ ∈ Uρj . For every m ≥ N ≥ kj , splitting
⊥ and applying Lemma 5 to A := P ⊥ ρP ⊥ (with Tr(A) = q (ρ) ≤ 1) gives
Pk⊥j = (Pm − Pkj ) + Pm
kj
kj
kj
⊥
⊥
η(Pn(ρ
ρPn(ρ
) ≤ ϕn(ρ0 ) (ρ) + h2 (qn(ρ0 ) (ρ)) <
0)
0)

⊥
⊥
⊥
⊥
η(Pm
ρPm
) ≤ η (Pm − Pkj )ρ(Pm − Pkj ) + η(Pm
ρPm
)
ε ε
≤ η(Pk⊥j ρPk⊥j ) + qkj (ρ) ln 2 < + < ε,
2 4


⊥ ρP ⊥ ) < ε for all m ≥ N .
using η((Pm − Pkj )ρ(Pm − Pkj )) ≥ 0 and h2 (·) ≤ ln 2. Hence supρ∈A η(Pm
m
(Note that (10) can also be deduced from Shirokov’s generalized Simon convergence theorem [10,
Corollary 4] applied to ρ1/2 Pn⊥ ρ1/2 ≤ ρ, which shares the nonzero spectrum of Pn⊥ ρPn⊥ .)

3

Dyadic Block-Pinching Amplifier and Block-Diagonal Reference
State

Let A ⊆ S(H) be nonempty, closed, and convex, and assume that S is continuous on A.
By Lemma 4, A is compact in trace norm. Fix any orthonormal basis {|ei ⟩}∞
i=1 of H with
P
Pn := ni=1 |ei ⟩⟨ei |. By Lemma 6, we may select a strictly increasing sequence of positive integers
0 = n0 < n1 < n2 < . . . such that for every k ≥ 1,
sup Tr(Pn⊥k ρ) ≤ 4−k

ρ∈A

and

sup η(Pn⊥k ρPn⊥k ) ≤ 4−k .

ρ∈A

(12)

Define the pairwise orthogonal finite-dimensional block projections
Qk := Pnk − Pnk−1
so that H =

L∞

k=1 Hk and

(k ≥ 1),

Hk := ran(Qk ),

dk := rank(Qk ) = nk − nk−1 ,

(13)

P∞

k=1 Qk = IH strongly.

Proposition 7 (Dyadic Block-Pinching Amplifier). Define the affine map Ψ : A → T+ (H) (the
P
k
restriction to A of the positive linear operator ω 7→ ∞
k=1 2 Qk ωQk on its domain {ω ∈ T (H) :
P∞ k
k=1 2 ∥Qk ωQk ∥1 < +∞}) by
Ψ(ρ) :=

∞
X

2k Qk ρQk

k=1

Then:
7

(ρ ∈ A).

(14)


(a) The series (14) converges uniformly in trace norm on A, and every ρ ∈ A satisfies
2 ≤ Tr(Ψ(ρ)) ≤ 4.

(15)

(b) The map Ψ : A → T+ (H) is trace-norm continuous, and the normalized image
Bb :=


Ψ(ρ)
: ρ ∈ A ⊆ S(H)
Tr(Ψ(ρ))


(16)

is a nonempty, compact, convex subset of block-diagonal states (each σ ∈ Bb satisfies σ =
P∞
k=1 Qk σQk ).
(c) The von Neumann entropy is uniformly bounded on Bb by the explicit constant
sup S(σ) ≤ S∗ (n1 ) := ln n1 + e−1 + 1 + 5 ln 2.

(17)

b
σ∈B

Proof. Part (a). For every ρ ∈ A and k ≥ 2, since Qk ≤ Pn⊥k−1 , we have Tr(Qk ρ) ≤ Tr(Pn⊥k−1 ρ) ≤
4−(k−1) . Hence for any M ≥ 1,
sup

∞
X

ρ∈A k=M +1

2k Qk ρQk

= sup
1

∞
X

ρ∈A k=M +1

Thus the finite partial sums ΨM (ρ) =
Furthermore,
2=

∞
X

2k Tr(Qk ρ) ≤

∞
X

2k · 4−(k−1) = 4 · 2−M → 0.

k=M +1

k
k=1 2 Qk ρQk converge uniformly in trace norm on A.

PM

∞
X

2 Tr(Qk ρ) ≤ Tr(Ψ(ρ)) = 2 Tr(Q1 ρ) +

k=1

2k Tr(Qk ρ) ≤ 2 +

k=2

∞
X

2k · 4−(k−1) = 2 + 2 = 4.

k=2

m
k+1 q ≤ 4D unNatural-number finite-sum counterparts of both bounds (2 m
k
k=0 qk ≤
k=0 2
k
der q0 ≤ D and 4 qk ≤ D) are mechanized as dyadic_amplifier_trace_lower and dyadic_
amplifier_trace_upper in Lean 4.
Part (b). Because each ΨM is trace-norm continuous and ΨM → Ψ uniformly on A, Ψ is
trace-norm continuous on the compact set A. Since Tr(Ψ(ρ)) ≥ 2 > 0, the normalization map
ρ 7→ Ψ(ρ)/ Tr(Ψ(ρ)) is also trace-norm continuous on A, so Bb is compact and nonempty. Clearly
every σ ∈ Bb is block-diagonal with respect to {Qk }.
b let σ1 = B1 /t1 and σ2 = B2 /t2 belong to Bb with Bi = Ψ(ρi ),
To verify convexity of B,
ti = Tr(Bi ) ∈ [2, 4], and let θ ∈ [0, 1]. Set

P

α :=

θt2
∈ [0, 1],
θt2 + (1 − θ)t1

P

ρα := αρ1 + (1 − α)ρ2 ∈ A.

By affinity of Ψ on A, Bα := Ψ(ρα ) = αB1 + (1 − α)B2 has trace Tr(Bα ) = αt1 + (1 − α)t2 =
t1 t2 /(θt2 + (1 − θ)t1 ), and therefore (whose cleared-denominator integer polynomial identity is
mechanized as projective_convexity_identity in Lean 4)
θt2 B1 + (1 − θ)t1 B2
B1
B2
Bα
b
=
=θ
+ (1 − θ)
= θσ1 + (1 − θ)σ2 ∈ B.
Tr(Bα )
t1 t2
t1
t2
b Because the
Part (c). Fix ρ ∈ A, set B := Ψ(ρ), t := Tr(B) ∈ [2, 4], and σ := B/t ∈ B.
L∞ k
e
blocks Qk are pairwise orthogonal, B = k=1 2 Qk ρQk , so the extended entropy S(B) := tS(σ) =
− Tr(B ln B) + t ln t decomposes additively across blocks:
e
S(B)
=

∞
X

η(2k Qk ρQk ) + t ln t.

k=1

8


For every k ≥ 1 and Ak := Qk ρQk , spectral scaling gives the exact identity
η(2k Ak ) = − Tr 2k Ak (ln(2k ) + ln Ak ) = 2k η(Ak ) − (k ln 2)2k Tr(Ak ) ≤ 2k η(Ak ).


For k = 1, A1 = Pn1 ρPn1 has rank at most n1 and trace t1 ∈ [0, 1], so since −x ln x ≤ e−1 on [0, 1],
η(A1 ) = t1 S(A1 /t1 ) − t1 ln t1 ≤ t1 ln n1 + e−1 ≤ ln n1 + e−1 .
For k ≥ 2, decomposing Pn⊥k−1 = Qk + Pn⊥k and applying Lemma 5 to Pn⊥k−1 ρPn⊥k−1 gives
η(Ak ) ≤ η(Ak ) + η(Pn⊥k ρPn⊥k ) ≤ η(Pn⊥k−1 ρPn⊥k−1 ) + Tr(Pn⊥k−1 ρ) ln 2 ≤ (1 + ln 2)4−(k−1) .
Summing over k ≥ 1 and using t ∈ [2, 4] yields
e
S(B)
≤ 2(ln n1 + e−1 ) +

∞
X

2k (1 + ln 2)4−(k−1) + 4 ln 4 = 2(ln n1 + e−1 ) + 2(1 + ln 2) + 8 ln 2.

k=2

e
Dividing by t ≥ 2 gives S(σ) = S(B)/t
≤ ln n1 + e−1 + 1 + 5 ln 2 = S∗ (n1 ).

We next obtain a block-diagonal Gibbs reference state γ∗ ∈ Bb via finite-dimensional hyperplane
separation. (A stronger minimax center theorem in full generality is established in [9, Theorem 1,
p. 24]; the simpler upper bound (18) proved below suffices for Theorem 1.)
Proposition 8 (Block-Diagonal Gibbs Reference State). Let Bb ⊆ S(H) be a nonempty compact convex set of states block-diagonal with respect to finite-dimensional projections {Qk }∞
k=1
P
( ∞
k=1 Qk = IH ), and suppose supσ∈B
b S(σ) ≤ S∗ < +∞. Then there exists a block-diagonal state
γ∗ =

L∞

k=1 γ∗,k ∈ B such that

b

sup D(σ∥γ∗ ) ≤ S∗

and

supp(σk ) ≤ supp(γ∗,k )

b ∀k ≥ 1),
(∀σ ∈ B,

(18)

b
σ∈B

where σk := Qk σQk . Moreover, setting Rk := supp(γ∗,k ) ≤ Qk and Ak := − ln(γ∗,k |ran(Rk ) ) ≥ 0
on ran(Rk ), every σ ∈ Bb satisfies
∞
X

Trran(Rk ) (Ak σk ) = D(σ∥γ∗ ) + S(σ) ≤ 2S∗ .

(19)

k=1

Proof. Because every σ, γ ∈ Bb is block-diagonal with finite-dimensional blocks σk = Qk σQk ,
γk = Qk γQk on Hk = ran(Qk ), Lindblad’s formula (5) reduces directly to the sum of nonnegative
finite-dimensional matrix relative entropies:
D(σ∥γ) =

∞
X

Dk (σk ∥γk ),

Dk (σk ∥γk ) := TrHk σk (ln σk − ln γk ) − σk + γk ≥ 0.


(20)

k=1

Each term Dk (σk ∥·) is convex and lower semicontinuous on T+ (Hk ). By Fatou’s lemma, γ 7→
b
D(σ∥γ) is convex and lower semicontinuous on B.
b
For each σ ∈ B, define the closed subset Cσ := {γ ∈ Bb : D(σ∥γ) ≤ S∗ }. Since Bb is compact,
T
to show σ∈Bb Cσ ̸= ∅ it suffices to verify the finite intersection property.

b let Km := conv{σ (1) , . . . , σ (m) } ⊆ B,
b and set
Fix any finite collection σ (1) , . . . , σ (m) ∈ B,
1 Pm
(r)
σ̄0 := m r=1 σ ∈ Km . For any ε ∈ (0, 1), let Km,ε := {(1 − ε)ω + εσ̄0 : ω ∈ Km } ⊆ Km .
(r)

ε
Every γ ∈ Km,ε satisfies γk ≥ m
σk

for every k ≥ 1 and 1 ≤ r ≤ m. By finite-dimensional
(r)

ε
operator monotonicity of ln on (0, ∞) applied to γk + δIHk ≥ m
σk + δIHk as δ ↓ 0, we obtain
(r)

(r)

(r)

Dk (σk ∥γk ) ≤ Tr(σk ) ln(m/ε) + Tr(γk ) − Tr(σk ), and summing over k yields D(σ (r) ∥γ) ≤
ln(m/ε) < +∞ for all γ ∈ Km,ε and all r.
9


Define the epigraph subset of Rm :
Vε := v ∈ Rm : ∃γ ∈ Km,ε such that D(σ (r) ∥γ) ≤ vr for all r = 1, . . . , m .


Because Km,ε is compact and convex and each γ 7→ D(σ (r) ∥γ) is finite, convex, and lower
1
semicontinuous on Km,ε , the set Vε is closed and convex in Rm . Set cε := S∗ + ln 1−ε
and
m
u := (cε , . . . , cε ) ∈ R . We claim that u ∈ Vε .
Suppose for contradiction that u ∈
/ Vε . By the hyperplane separation theorem in Rm , there
m
exist p = (p1 , . . . , pm ) ∈ R \ {0} and β ∈ R such that
m
X
r=1

pr cε < β ≤

m
X

p r vr

(∀v ∈ Vε ).

r=1

m
Since Vε +Rm
+ ⊆ Vε , we must have pr ≥ 0 for all r; scaling p we may assume
r=1 pr = 1. Set σ̄p :=
Pm
(r)
p
σ
∈
K
and
γ
:=
(1
−
ε)σ̄
+
εσ̄
∈
K
.
For
each
block
k
≥
1
and
each r with pr > 0,
m
ε
p
0
m,ε
r=1 r
(r)
we have supp(σk ) ≤ supp(σ̄p,k ) ≤ supp(γε,k ) and (1 − ε)σ̄p,k ≤ γε,k . On the finite-dimensional
subspace ran(supp(γε,k )), operator monotonicity of ln applied to (1 − ε)σ̄p,k + δI ≤ γε,k + δI and
letting δ ↓ 0 yields

P

(r)

(r)

(r)

− TrHk (σk ln γε,k ) ≤ − TrHk (σk ln σ̄p,k ) + Tr(σk ) ln
(r)

1
.
1−ε

(r)

Adding −η(σk ) − Tr(σk ) + Tr(γε,k ) and summing over k ≥ 1 gives
D(σ (r) ∥γε ) ≤ D(σ (r) ∥σ̄p ) + ln

1
.
1−ε

Multiplying by pr and summing over the active indices I+ := {r ∈ {1, . . . , m} : pr > 0}, blockwise
P
P
(r)
(r)
finite-dimensional Donald’s identity r∈I+ pr Dk (σk ∥σ̄p,k ) = η(σ̄p,k ) − r∈I+ pr η(σk ) summed
over k ≥ 1 (both
m
X

k η(σ̄p,k ) = S(σ̄p ) ≤ S∗ and

P

pr D(σ (r) ∥γε ) =

r=1

X

(r)
(r)
k η(σk ) = S(σ ) ≤ S∗ are finite) yields

P

pr D(σ (r) ∥γε ) ≤ S(σ̄p ) −

r∈I+

X
r∈I+

pr S(σ (r) ) + ln

1
≤ cε ,
1−ε

(r)
contradicting cε < β ≤ m
r=1 pr D(σ ∥γε ). Hence u ∈ Vε .
n
Thus for every n ≥ 2 there exists γ (n) ∈ Km,1/n ⊆ Km such that D(σ (r) ∥γ (n) ) ≤ S∗ + ln n−1
for all 1 ≤ r ≤ m. Passing to a convergent subsequence in the compact set Km and using lower
semicontinuity of D(σ (r) ∥·), the limit γ ∈ Km satisfies D(σ (r) ∥γ) ≤ S∗ for all r = 1, . . . , m, so
T
γ∈ m
r=1 Cσ (r) .
b there exists γ∗ ∈ T
b
By compactness of B,
b Cσ ⊆ B. Because D(σ∥γ∗ ) ≤ S∗ < +∞, every
σ∈B
term Dk (σk ∥γ∗,k ) is finite, which implies supp(σk ) ≤ supp(γ∗,k ) = ran(Rk ) for all k ≥ 1. Since
all eigenvalues of γ∗,k |ran(Rk ) lie in (0, 1], Ak := − ln(γ∗,k |ran(Rk ) ) ≥ 0 is a finite-dimensional
positive operator on ran(Rk ), and summing the finite-dimensional identity Trran(Rk ) (Ak σk ) =
Dk (σk ∥γ∗,k ) + η(σk ) + Tr(σk ) − Tr(γ∗,k ) over k ≥ 1 yields (19).

P

4

Construction of the Hamiltonian, Sublinear Mollification, and
Proof of Theorem 1

We now construct the block-diagonal Hamiltonian H with g(H) = 0 and its rational sublinear
mollification H ′ , completing the proofs of Theorem 1 and Corollary 2.
Proposition 9 (Rational Sublinear Energy Mollification). Let A ⊆ S(H) be a nonempty set
P
of states and let H = ∞
j=1 hj |fj ⟩⟨fj | be a positive self-adjoint operator on H with hj ≥ 0,
g(H) = 0, and supρ∈A Tr(Hρ) ≤ h < +∞. Then there exists a positive self-adjoint operator
P
′
∞
H′ = ∞
j=1 hj |fj ⟩⟨fj | diagonal in the same orthonormal basis {|fj ⟩}j=1 such that:
10


(a) 0 ≤ h′j ≤ hj for all j ≥ 1, and g(H ′ ) = 0;
(b) the mean-energy functional ρ 7→ Tr(H ′ ρ) is continuous and bounded (by h) on A;
′

′

(c) the full-rank Gibbs state σ := e−H / Tr(e−H ) ∈ S(H) satisfies S(σ) < +∞, and ρ 7→ D(ρ∥σ)
is continuous and bounded on A whenever S is continuous on A.
2

−hj /m < +∞ for every integer m ≥ 1. Choose strictly
Proof. Because g(H) = 0, we have ∞
j=1 e
increasing indices 1 = J1 < J2 < J3 < . . . such that for every integer m ≥ 2,

P

∞
X

2

e−hj /m ≤ 2−m .

(21)

j=Jm

h′j |fj ⟩⟨fj | as a positive
Define h′j := hj /m for Jm ≤ j < Jm+1 (m ≥ 1), and define H ′ := ∞
Pj=1
∞
′
self-adjoint operator on its maximal domain D(H ) := {x ∈ H : j=1 (h′j )2 |⟨fj |x⟩|2 < +∞}.
(Compare the eigenvalue-rescaling construction in [9, Proposition 4, pp. 18 to 19]; using m2
thresholds in (21) preserves the property g(H ′ ) = 0.)
Part (a). Clearly 0 ≤ h′j ≤ hj . Fix any λ > 0 and let M := max(2, ⌈1/λ⌉). For every m ≥ M
and every j ∈ [Jm , Jm+1 ), we have λm ≥ 1, so λh′j = (λm/m2 )hj ≥ hj /m2 (mechanized as
P

′

mollification_exponent_dominance in Lean 4), whence e−λhj ≤ e−hj /m . Summing over j ≥ 1
gives
Tr(e

−λH ′

)=

JX
M −1

e

−λh′j

∞ Jm+1
X
X−1 −λh′

+

j=1

e

j

≤ (JM − 1) +

m=M j=Jm

∞
X

2

2−m = JM − 1 + 21−M < +∞.

m=M

As λ > 0 is arbitrary, g(H ′ ) = 0.
Part (b). For every ρ ∈ A, Tr(H ′ ρ) ≤ Tr(Hρ) ≤ h. Furthermore, for every integer M ≥ 1
and every ρ ∈ A, since h′j ≤ hj /M for all j ≥ JM (mechanized as mollification_tail_energy_
bound in Lean 4),
∞
X

h′j ⟨fj |ρ|fj ⟩ ≤

j=JM

∞
h M →∞
1 X
hj ⟨fj |ρ|fj ⟩ ≤
−−−−→ 0
M j=J
M
M

M −1 ′
uniformly on A. Because each finite partial sum ρ 7→ Jj=1
hj ⟨fj |ρ|fj ⟩ is continuous on S(H),
′
the uniform limit ρ 7→ Tr(H ρ) is continuous and bounded by h on A.
′
Part (c). Setting λ = 1 in Part (a) gives Z := Tr(e−H ) ≤ J2 − 1 + 12 < +∞, so σ :=
P
′
−h′j
e−H /Z = ∞
/Z)|fj ⟩⟨fj | is a full-rank state in S(H). Because g(H ′ ) = 0, we also have
j=1 (e

P

′

′

′

−hj /2
∞
′ −hj ≤ 2e−1
Tr(H ′ e−H ) = ∞
< +∞ (using xe−x/2 ≤ 2e−1 for x ≥ 0), so
j=1 e
j=1 hj e
′
S(σ) = Tr(H σ) + ln Z < +∞. For any ρ ∈ A with complete orthonormal eigenbasis {|ϕa ⟩}
(eigenvalues sa ≥ 0), all four double sums in (5) converge absolutely whenever S(ρ) < +∞ and
Tr(H ′ ρ) ≤ h < +∞, yielding

P

P

D(ρ∥σ) = Tr(H ′ ρ) + ln Z − S(ρ)

(∀ρ ∈ A).

When S is continuous (and bounded by h + ln Z) on A, Part (b) implies that ρ 7→ D(ρ∥σ) is
continuous and bounded on A.
Proof of Theorem 1. The finite-dimensional case was settled at the start of Section 2; assume
dim H = ∞.
(1) ⇒ (2) with explicit bounds (6) and (7). Assume S is continuous on the nonempty closed
convex set A ⊆ S(H). By Lemma 4, A is compact. Fix any orthonormal basis {|ei ⟩}∞
i=1 ,
choose cutoffs 0 = n0 < n1 < n2 < . . . satisfying (12) via Lemma 6, and form the dyadic
block-pinching amplifier Ψ and compact convex block-diagonal image Bb of Proposition 7, with
11


∞
b
supσ∈Bb S(σ) ≤ S∗ (n1 ). Apply Proposition 8 to Bb to obtain γ∗ =
k=1 γ∗,k ∈ B, support
projections Rk := supp(γ∗,k ) ≤ Qk , kernel projections Sk := Qk − Rk , and finite-dimensional
positive operators Ak := − ln(γ∗,k |ran(Rk ) ) ≥ 0 on ran(Rk ) (with Ak = 0 if Rk = 0).
Set bk := k ln(nk + 2) + k 2 for k ≥ 1, write Hk := 2k Ak ⊕ bk Sk on Hk , and define the positive
self-adjoint block-diagonal operator

L

H :=

∞
M

Hk =

k=1

∞
M

2k Ak ⊕ bk Sk

(22)


k=1

∞
2
on its maximal domain D(H) := {x = ∞
k=1 xk ∈ H :
k=1 ∥Hk xk ∥ < +∞}. For every ρ ∈ A,
b
set t(ρ) := Tr(Ψ(ρ)) ∈ [2, 4] and σ(ρ) := Ψ(ρ)/t(ρ) ∈ B. By Proposition 8, supp(Qk ρQk ) =
supp(σ(ρ)k ) ≤ Rk , so Sk ρSk = 0 for all k ≥ 1. Consequently, (19) yields

L

Tr(Hρ) =

∞
X

P

2k Trran(Rk ) (Ak Rk ρRk ) =

k=1

= t(ρ)

∞
X

Trran(Rk ) Ak (Qk Ψ(ρ)Qk )


k=1
∞
X

Trran(Rk ) (Ak σ(ρ)k ) ≤ 4 · 2S∗ (n1 ) = 8S∗ (n1 ),

k=1

establishing A ⊆ KH,h with h := 8S∗ (n1 ) and (6).
To prove g(H) = 0 and (7), fix any λ > 0, and set K := K(λ) = max(1, ⌈log2 (1/λ)⌉) and
K1 := K1 (λ) = ⌈1/λ⌉. By block-diagonality of H,
Tr(e−λH ) =

∞
X

k

Trran(Rk ) (e−λ2 Ak ) +

k=1

∞
X

rank(Sk )e−λbk .

k=1
k

For 1 ≤ k ≤ K − 1, since Ak ≥ 0, Trran(Rk ) (e−λ2 Ak ) ≤ rank(Rk ) ≤ dk , summing to at most
PK−1
k
k
k=1 dk = nK−1 (with n0 = 0). For every k ≥ K, λ2 ≥ 1, so λ2 Ak ≥ Ak ≥ 0 and therefore
k
e−λ2 Ak ≤ e−Ak = γ∗,k |ran(Rk ) , giving
∞
X

k

Trran(Rk ) (e−λ2 Ak ) ≤

∞
X

Tr(γ∗,k ) ≤ Tr(γ∗ ) = 1.

k=K

k=K

K1 −1
−λbk is at most
1 −1
For the kernel sector Sk , the initial sum K
k=1 rank(Sk )e
k=1 dk = nK1 −1 .
λk
For every k ≥ K1 , we have λk ≥ 1, so rank(Sk ) ≤ dk ≤ nk < (nk + 2) (the integer version is
mechanized as partition_block_dominance in Lean 4), hence

P

P

2

2

rank(Sk )e−λbk ≤ nk (nk + 2)−λk e−λk ≤ e−λk ≤ e−λk .
−λ

∞
−λk ≤
−λk = e
Summing over k ≥ K1 ≥ 1 yields ∞
. Combining the four bounds
k=K1 e
k=1 e
1−e−λ
proves (7) and g(H) = 0. Clearly H is block-diagonal with respect to {Qk }.
(2) ⇒ (1) (direct converse). Suppose A ⊆ KH,h with g(H) = 0 and h > 0. Then H =
P∞
j=1 hj |fj ⟩⟨fj | with 0 ≤ h1 ≤ h2 ≤ · · · → +∞. Choose n0 ≥ 0 such that hn+1 > 0 for every
P
n ≥ n0 (including any finite-dimensional zero eigenspace in Pen0 ), where Pen := nj=1 |fj ⟩⟨fj | and
Pen⊥ := IH − Pen . For every ρ ∈ KH,h and every n ≥ n0 , Markov’s inequality gives Tr(Pen⊥ ρ) ≤
h/hn+1 → 0 uniformly on KH,h . Moreover, for any λ > 0, apply Klein’s scalar inequality in
explicitly nonnegative form −x ln x + x ≤ −x ln y + y (x ∈ [0, 1], y ∈ (0, 1]) to the spectral
P
overlaps of A := Pen⊥ ρPen⊥ and B := Pen⊥ e−λH Pen⊥ = j>n e−λhj |fj ⟩⟨fj | on ran(Pen⊥ ) (summing over
a complete orthonormal eigenbasis of A in ran(Pen⊥ ) and {|fj ⟩}j>n by Tonelli’s theorem):

P

η(Pen⊥ ρPen⊥ ) + Tr(A) ≤

P

X

⟨fj |ρ|fj ⟩(λhj ) + Tr(B) ≤ λh +

j>n

X
j>n

12

e−λhj .


In particular, η(Pen⊥ ρPen⊥ ) is finite and bounded by λh+ j>n e−λhj . Given ε > 0, set λ := ε/(2h) >
P
−λhj < +∞, so choosing n ≥ n large enough gives P
−λhj < ε/2,
0; since g(H) = 0, ∞
0
j=1 e
j>n e
and hence supρ∈KH,h η(Pen⊥ ρPen⊥ ) < ε. By Lemma 5, S(ρ) is finite on KH,h and
P

n→∞

S(ρ) − η(Pen ρPen ) ≤ η(Pen⊥ ρPen⊥ ) + h2 (Tr(Pen⊥ ρ)) −−−→ 0
uniformly on KH,h . Since each ρ 7→ η(Pen ρPen ) is continuous on S(H), S is finite and continuous
on KH,h , hence on A.
(2) ⇒ (3) ⇒ (4) ⇒ (1). If (2) holds, Proposition 9(a,b) yields H ′ with g(H ′ ) = 0 and
continuous bounded ρ 7→ Tr(H ′ ρ) on A (giving (3)), diagonal in the block-local eigenbasis {|fj ⟩}
of H. If (3) holds, setting h′ := 1 + supρ∈A Tr(H ′ ρ) > 0 gives A ⊆ KH ′ ,h′ (so (2) holds for H ′ , h′ ),
whence (2) ⇒ (1) shows S is finite and continuous on A, and Proposition 9(c) produces the
′
full-rank finite-entropy Gibbs state σ = e−H /Z with continuous bounded D(ρ∥σ) on A (giving
(4)). Finally, (4) ⇒ (1) holds directly by the statement of (4).
P∞
(2) ⇒ (5) ⇒ (1). If (2) holds with H =
j=1 hj |fj ⟩⟨fj | and g(H) = 0, let Π(ρ) :=
P∞
⟨f
|ρ|f
⟩|f
⟩⟨f
|
be
the
diagonal
pinching
in
{|f
j
j
j
j
j ⟩}. Then Tr(HΠ(ρ)) = Tr(Hρ) ≤ h for
j=1
every ρ ∈ A, so Π(A) ⊆ KH,h . Since Π : S(H) → S(H) is trace-norm continuous and S is
continuous on KH,h by (2) ⇒ (1), the diagonal Shannon entropy ρ 7→ S(Π(ρ)) is continuous on A,
proving (5) with the block-local eigenbasis {|fj ⟩}.
Conversely, assume (5) holds for some orthonormal basis {|fj ⟩}∞
j=1 with diagonal pinching Π.
For any positive trace-class A with Tr(A) ≤ 1, concavity of x 7→ −x ln x on [0, 1] and Jensen’s inP
P
equality on the spectral decomposition A = a sa |ϕa ⟩⟨ϕa | yield η(⟨fj |A|fj ⟩) ≥ a |⟨fj |ϕa ⟩|2 η(sa );
P
summing over j by Tonelli’s theorem gives η(A) ≤ j η(⟨fj |A|fj ⟩). In particular, S(ρ) ≤
S(Π(ρ)) < +∞ on A, so Lemma 4 implies A is compact. Because the continuous partial sums
P
sn (ρ) := nj=1 η(⟨fj |ρ|fj ⟩) increase pointwise to the continuous function S(Π(ρ)) on the comP
pact set A, Dini’s theorem yields supρ∈A j>n η(⟨fj |ρ|fj ⟩) → 0. Applying the Jensen bound on
ran(Pen⊥ ) gives
X
n→∞
sup η(Pen⊥ ρPen⊥ ) ≤ sup
η(⟨fj |ρ|fj ⟩) −−−→ 0.
ρ∈A

ρ∈A j>n

Since also supρ∈A Tr(Pen⊥ ρ) → 0 by compactness, Lemma 5 implies that η(Pen ρPen ) → S(ρ) uniformly
on A, so S is continuous on A.
Proof of Corollary 2. Because Φ : T (K) → T (H) is bounded and linear and C ⊆ S(K) is
nonempty, compact, and convex, its image A := Φ(C) ⊆ S(H) is nonempty, compact (hence
closed), and convex. If ρ 7→ S(Φ(ρ)) is continuous on C, then S is continuous on A: for any
convergent sequence ωn = Φ(ρn ) → ω in A, every subsequence of {ρn } has a further subsequence
ρnk → ρ∗ ∈ C by compactness, whence Φ(ρ∗ ) = ω and S(ωnk ) = S(Φ(ρnk )) → S(Φ(ρ∗ )) = S(ω).
Applying (1) ⇔ (3) of Theorem 1 to A = Φ(C) yields the equivalence immediately.

5

Necessity of Basis Change, Structural Hypotheses, and Pinching Constant

In this section we exhibit explicit witnesses showing that keeping an arbitrary prescribed basis
fixed can fail, that the main structural hypotheses of Theorem 1 are necessary, and that the
binary-entropy coefficient 1 in Lemma 5 is sharp.
Proposition 10 (Dyadic-Shell Pure-State Witness: Necessity of Changing a Prescribed Basis). Fix
2m
an orthonormal basis {|ei ⟩}∞
i=1 of H, partitioned into consecutive shells of cardinalities Lm := 2
(m ≥ 1) labeled {|em,r ⟩ : 1 ≤ r ≤ Lm }. Define the unit vector
|ψ⟩ :=

Lm
∞ r
X
wm X
m=1

Lm r=1

|em,r ⟩,
13

wm :=

1
,
m(m + 1)

(23)


and the singleton closed convex set A := {|ψ⟩⟨ψ|}. Then:
(a) S(|ψ⟩⟨ψ|) = 0 is trivially continuous on A, yet the diagonal Shannon entropy in the unrotated
2m
basis {|ei ⟩} diverges to +∞, with shell-m contribution bounded below by m(m+1)
ln 2 ≥ ln 2
for every m ≥ 5.
m

2
k
(b) Choosing block cutoffs at Mk := 16k − 1 shells (so nk = M
m=1 2 ), the tail thresholds (12)
−k
hold identically for all k ≥ 1 with tail mass tk = 16 and block weights qk = 15 · 16−k . The
dyadic block-pinching amplifier Ψ satisfies the exact closed forms

P

Tr(Ψ(|ψ⟩⟨ψ|)) =

15
∈ [2, 4],
7

γ∗,k =

7
|fk,1 ⟩⟨fk,1 |,
8k

(24)

where |fk,1 ⟩ := Qk |ψ⟩/∥Qk ψ∥. In the resulting block-rotated eigenbasis {|fj ⟩} of H, the
diagonal Shannon entropy and Hamiltonian energy are finite and exact:
64
ln 2 − ln 15 ∈ [0.2493777692, 0.2493777693],
15
360
15
Tr(H|ψ⟩⟨ψ|) =
ln 2 −
ln 7 ∈ [0.9227024357, 0.9227024358].
49
7
Sdiag ({qk }) =

(25)
(26)

Proof. Part (a). By telescoping (dyadic_shell_telescoping in Lean 4), M
m=1 wm = 1 − (M +
−1
1) → 1, so ∥ψ∥ = 1 and S(|ψ⟩⟨ψ|) = 0. Each basis vector |em,r ⟩ in shell m carries diagonal
m
weight pm,r = wm /Lm = (m(m + 1)22 )−1 , so shell m contributes
P

Lm ·

2m ln 2 + ln(m(m + 1))
2m
wm L m
ln
=
≥
ln 2.
Lm wm
m(m + 1)
m(m + 1)

For every m ≥ 5, 2m ≥ m(m + 1) (mechanized as dyadic_shell_divergence_growth), so every
shell m ≥ 5 contributes at least ln 2 > 0, proving divergence of the unrotated diagonal Shannon
entropy.
Part (b). Write ρ := |ψ⟩⟨ψ|. After Mk = 16k − 1 shells, the tail mass is tk = (Mk + 1)−1 =
−k
16 ≤ 4−k . Since Pn⊥k ρPn⊥k has rank 1 with nonzero eigenvalue tk , its unnormalized entropy is
η(Pn⊥k ρPn⊥k ) = −tk ln tk = 4k(ln 2)16−k . Because 4k ≤ 4k for all k ≥ 1 (dyadic_shell_tail_
threshold) and ln 2 < 1, we have 4k(ln 2)16−k < 4−k , confirming (12). The block weights are
−k for all k ≥ 2 (hence q = 15 · 16−k for every
q1 = 1 − 16−1 = 15
k
16 and qk = tk−1 − tk = 15 · 16
k ≥ 1).
P
15
15
k
Summing K
k=1 2 qk = 7 − 56·8K−1 (mechanized in dyadic_shell_amplifier_trace_exact)
7
gives Tr(Ψ(ρ)) = 15/7. Because A = {ρ} is a singleton, γ∗ = 15
Ψ(ρ) has unique nonzero block
component
7
15
7
γ∗,k =
· 2k · k |fk,1 ⟩⟨fk,1 | = k |fk,1 ⟩⟨fk,1 |,
15
16
8
with normalization mechanized in dyadic_shell_gamma_norm_exact. Thus Ak = − ln(7/8k ) =
P
−k = 16/15 and P∞ k ·
3k ln 2 − ln 7 on C|fk,1 ⟩. Evaluating the geometric series ∞
k=1 k · 15 · 16
k=1
7 · 8−k = 8/7 (dyadic_shell_gamma_weighted_exact) yields
Sdiag ({qk }) =
∞
X
15

∞
X
15

16k
k=1

(4k ln 2 − ln 15) =

64
ln 2 − ln 15,
15

15
8
360
15
Tr(H|ψ⟩⟨ψ|) =
· 2 (3k ln 2 − ln 7) =
3 ln 2 · − ln 7 =
ln 2 −
ln 7.
k
16
7
7
49
7
k=1


k


The decimal enclosures (25) and (26) are certified by exact rational interval arithmetic in verify_
zero_float.py. Note that this witness shows leaving a prescribed basis unchanged can fail even
for a singleton pure state; our block-local rotation provides one sufficient mechanism to align the
basis.
14


Proposition 11 (Necessity of Structural Hypotheses and Pinching Sharpness). The following
obstructions demonstrate the necessity of the structural hypotheses in Theorem 1 and sharpness of
the binary-entropy coefficient in Lemma 5:
(a) Convexity is necessary: Let {|n⟩}∞
n=1 be an orthonormal basis, λn := 1/ ln(n + 2) (n ≥ 2),
and Anc := {(1 − λn )|1⟩⟨1| + λn |n⟩⟨n| : n ≥ 2} ∪ {|1⟩⟨1|}. Then Anc is compact (hence
closed) and S(ρn ) = h2 (λn ) → 0 = S(|1⟩⟨1|) is finite and continuous on Anc . Yet for any
positive self-adjoint operator H (not necessarily diagonal) and h > 0 with Anc ⊆ KH,h , one
has g(H) ≥ 1/h > 0.
(b) Closedness is necessary: Importing the non-closed convex set A0 ⊆ S(H) of Shirokov [10,
Remark 5] (cited in [12, Section 1]) on which S is finite and continuous while discontinuous
on A0 , no positive self-adjoint H with g(H) = 0 can satisfy A0 ⊆ KH,h , since KH,h is closed
and S is continuous on KH,h .
(c) g(H) = 0 cannot be relaxed to g(H) > 0: For H0 := ∞
n=1 (ln n)|n⟩⟨n| (which satisfies
P
−λ , so g(H ) = 1) and any h > 0, the states ρ := (1 − ε )|1⟩⟨1| +
n
Tr(e−λH0 ) = ∞
0
N
N
P +1 n=1
h
εN N −1 N
j=2 |j⟩⟨j| with εN := h/ ln(N + 1) → 0 (for N ≥ ⌈e ⌉) satisfy Tr(H0 ρN ) ≤
εN ln(N + 1) = h and converge in trace norm to |1⟩⟨1|, yet S(ρN ) ≥ εN ln N → h > 0 =
S(|1⟩⟨1|).
P

(d) Continuity of D(·∥σ) alone does not imply continuity of S on a closed convex set: Let
P
P∞
3
σ := ∞
j=1 σj |j⟩⟨j| with σj := c/(j(ln(j + 2)) ) (c > 0 normalizing
j=1 σj = 1), so σ
is a faithful state with S(σ) < +∞. For every integer N ≥ 3, set εN := 1/ ln N ∈ (0, 1),
P
τN := N −1 2N
j=N +1 |j⟩⟨j|, and ρN := (1 − εN )|1⟩⟨1| + εN τN ∈ S(H), and define the compact
convex set Ad := conv(F ) where F := {ρN : N ≥ 3} ∪ {|1⟩⟨1|}. Then ρ 7→ D(ρ∥σ) is finite,
continuous, and bounded on the closed convex set Ad , whereas S is discontinuous on Ad
(since ρN → |1⟩⟨1| with S(ρN ) → 1 ̸= 0 = S(|1⟩⟨1|)).
(e) Sharpness of the pinching coefficient 1 in Lemma 5: For every q ∈ (0, 1), the pure coherent
√
√
state |ϕq ⟩ = 1 − q|0⟩ + q|1⟩ with P = |0⟩⟨0|, Q = |1⟩⟨1| attains exact equality η(P ρP ) +
η(QρQ) − S(ρ) = h2 (q). By contrast, the mixed state ρ = 12 |ϕ1/5 ⟩⟨ϕ1/5 | + 14 I2 has q = 7/20
and strict interior gap h2 (7/20) − h2 (1/4) ∈ [0.0851114944, 0.0851114945] < h2 (7/20) ∈
[0.6474466390, 0.6474466391].
(By contrast, the sufficient upper constants 4 in (15) and 8 in (6) are not sharp: summation by
P
parts on Tk = Tr(Pn⊥k ρ) immediately improves Tr(Ψ(ρ)) = 2 + k≥1 2k Tk ≤ 3 and hence replaces
8 by 6. Likewise, the hypothesis Tr(A) ≤ 1 in Lemma 5 serves only to ensure η(A) ≥ 0; scaling
extends (9) to every nonzero A ∈ T+ (H).)
Proof. We verify Part (a) in full generality without assuming H is diagonal in {|n⟩}. If Anc ⊆ KH,h ,
then for every n ≥ 2, λn ⟨n|H|n⟩ ≤ Tr(Hρn ) ≤ h, so |n⟩ ∈ D(H 1/2 ) and ⟨n|H|n⟩ ≤ h ln(n + 2).
Applying Jensen’s inequality (Peierls-Bogoliubov) to the convex function t 7→ e−λt with respect to
the spectral probability measure d⟨n|EH (t)|n⟩ gives, for any λ > 0,
⟨n|e−λH |n⟩ =

Z
[0,∞)

e−λt d⟨n|EH (t)|n⟩ ≥ e−λ⟨n|H|n⟩ ≥ (n + 2)−λh .

−1 = +∞, whence g(H) ≥ 1/h > 0.
Setting λ = 1/h yields Tr(e−(1/h)H ) ≥ ∞
n=2 (n + 2)
Parts (b) and (e) follow directly from lower semicontinuity of Tr(H·) (which makes KH,h
closed) and elementary eigenvalue evaluation. For Part (c), ⟨1|H0 |1⟩ = ln 1 = 0, so for every
P +1
N ≥ ⌈eh ⌉ we have εN ∈ (0, 1] and Tr(H0 ρN ) = εN N −1 N
j=2 ln j ≤ εN ln(N + 1) = h, while
S(ρN ) = h2 (εN ) + εN ln N → h > 0.
For Part (d), σ is faithful and has finite entropy because σj (− ln σj ) = O(j −1 (ln(j + 2))−2 )
is summable. For every N ≥ 3, εN = 1/ ln N ∈ (0, 1) makes ρN a genuine diagonal state, and

P

15


ρN → |1⟩⟨1| in trace norm, so F is compact. Direct evaluation gives Tr(τN (− ln σ)) − S(τN ) =
P
N −1 2N
j=N +1 (ln j + 3 ln ln(j + 2) − ln c) − ln N = 3 ln ln N + O(1), so
N →∞

D(ρN ∥σ) = (1 − εN ) ln(1/σ1 ) − h2 (εN ) + εN (3 ln ln N + O(1)) −−−−→ ln(1/σ1 ) = D(|1⟩⟨1|∥σ),
showing that D(·∥σ) is finite and continuous on the compact set F . Every state p ∈ Ad = conv(F )
is diagonal in {|j⟩} with entries pj = ⟨j|p|j⟩. Define dj (x) := x ln(x/σj ) − x + σj ≥ 0 for x ∈ [0, 1];
P
each dj is continuous and convex, and D(p∥σ) = ∞
j=1 dj (pj ). Because the continuous partial
Pm
sums j=1 dj (pj ) increase pointwise to the continuous function D(p∥σ) on the compact set F ,
P
Dini’s theorem yields δm := supp∈F j>m dj (pj ) → 0. For any integers L > m ≥ 1, convexity
P
of the finite sum p 7→ L
F to conv(F ), continuity
j=m+1 dj (pj ) extends the bound ≤ δm from
P
extends it to Ad = conv(F ), and letting L → ∞ gives supp∈Ad j>m dj (pj ) ≤ δm → 0. Thus
D(·∥σ) is a uniform limit of continuous finite sums on Ad , hence finite, continuous, and bounded
on the closed convex set Ad , whereas S(ρN ) = h2 (εN ) + εN ln N → 1 ̸= 0 = S(|1⟩⟨1|).

6

Machine Verification, Scope Transparency, and Reproducibility

The companion MIT-licensed repository (https://github.com/lluiseriksson/shirokov-ent
ropy-continuity-conjecture, with pinned dependencies in requirements.txt) separates the
analytic paper proofs in Sections 2 to 5 from four supporting computational and formal verification
layers:
1. Exact zero-float rational interval verification (verify/verify_zero_float.py): ASTaudited with tuple (0, 0, 0) (zero float literals, zero float() calls, zero floating-point numeric
imports). Computes outward rational enclosures via fractions.Fraction (with verified
series guards |y| < 1 and rigorous tail remainders) for all 18 rows of Table 2, performs
finite-index spot checks of geometric partial sums and tetrahedral Bloch-vector orthogonality,
and asserts verbatim digit-for-digit presence of all 36 lower and upper decimal endpoints in
paper/main.tex (failing if paper/main.tex is absent).
2. High-precision numerical checks (verify/hp_check.py): Runs mpmath at 60-digit
working precision (HP_ALL_PASS) to cross-check all 18 table quantities, evaluate the activeP
k λ2k for λ ∈ {1, 1/2, 1/4, 1/10} with
sector witness partition function Zactive (λ) = ∞
k=1 (7/8 )
an explicit tail bound for k ≥ 9 (≤ (7/89 )51 /(1 − 8−51 ) < 10−300 ), and test an assembled 4block non-commuting convex family (direct sum of four 2×2 rotated qubit blocks) confirming
2 ≤ Tr Ψ(ρ) ≤ 3 ≤ 4, S(σ) ≤ S∗ (2), and D(σ∥γ∗ ) ≤ S∗ (2).
3. Adversarial test suite (tests/test_shirokov_conjecture.py): Runs cleanly under
pytest -W error (9 tests), checking AST hygiene, all 36 manuscript endpoints, cross-parity
with hp_check.py, finite-index numerical controls for unrotated basis divergence, pinching
sharpness, non-convexity, g(H0 ) = 1 energy and entropy behavior, Proposition 11(d) (N ≥ 3),
and invalid-domain guards.
4. Pure Init-only Lean 4.36.0 mechanization (lean/ShirokovEntropy/Basic.lean,
lean/AuditAxioms.lean): Compiles cleanly with -DwarningAsError=true and complete
kernel-checked proofs. All 17 audited theorems depend only on standard axioms contained
in {propext, Quot.sound}.
Table 1 gives an explicit mapping of all 17 audited Lean 4 declarations. The Lean module
contains no formalization of Hilbert-space operators, trace-class spaces, von Neumann entropy,
trace-norm compactness, infinite-dimensional separation, or limiting operations; those analytic
arguments are proved on paper in Sections 2 to 5 (building on standard results cited there),
while the Lean 4 module machine-checks the underlying universally quantified finite-sum, cleareddenominator integer, and natural-number recurrence identities.
16


Table 1: Explicit scope mapping of all 17 audited pure Init-only Lean 4.36.0 declarations in
lean/ShirokovEntropy/Basic.lean (all axioms ⊆ {propext, Quot.sound}). Analytic limits
and operator-theoretic steps are paper proofs.

A

Paper Step

Lean 4 Declaration(s) (17 audited)

Exact Scope Mechanized

Lemma 4(b)

countLe_complement, sumNat_ge_large_
count, pigeonhole_half_small

Proposition 7(a)

dyadic_geom_sum_exact, dyadic_
amplifier_trace_lower, dyadic_
amplifier_trace_upper_scaled, dyadic_
amplifier_trace_upper

Proposition 7(b)

projective_convexity_identity

Proposition 9(a,b)

mollification_exponent_dominance,
mollification_tail_energy_bound

Theorem 1, eq. (7)

partition_block_dominance

Proposition 10(a,b)

dyadic_shell_telescoping, dyadic_shell_
tail_threshold, dyadic_shell_
divergence_growth, dyadic_shell_
amplifier_trace_exact, dyadic_shell_
gamma_norm_exact, dyadic_shell_gamma_
weighted_exact

Natural-number counting
complement, threshold sum, and
pigeonhole bound
N ≤ 2 · |{i : N fi ≤ 2S}|
Natural-number
Pm
Pmfinite sums:
2 k=0 qk ≤ k=0 2k+1 qk
(weighted partial sum dominates
twice
mass) and
Pm retained
2k+1 qk ≤ 4D under q0 ≤ D,
k=0
4k q k ≤ D
Cleared-denominator integer
polynomial identity for projective
reweighting
Cross-multiplied natural-number
inequalities (q ≤ pm ⇒ qh ≤ pmh
and M ≤ m ⇒ M h ≤ mh)
Natural-number integer-exponent
bound nk < (nk + 2)r (r ≥ 1)
Finite-sum cleared-denominator
identities for telescoping, 4k ≤ 4k ,
m(m + 1) ≤ 2m (m ≥ 5), and
witness partial sums (series limits
taken on paper)

Certified Exact Constants and Witness Parameters

Table 2 lists the exact closed-form constants and certified rational decimal enclosures produced by
verify/verify_zero_float.py (AST (0, 0, 0)) and cross-checked at 60-digit working precision
by verify/hp_check.py. All decimal intervals are outward enclosures (floor for lower bound,
ceiling for upper bound) of width at most 10−10 (at most 10−12 for ln 2 and e−1 ).
For the tetrahedral non-commuting witness in verify_zero_float.py,
the four pure
√
√ qubit
states σ1 , . . . ,√σ4 have Bloch vectors v1 √
= (+1, +1, +1)/ 3, v2 = (+1, −1, −1)/ 3, v3 =
P
(−1, +1, −1)/ 3, and v4 = (−1, −1, +1)/ 3. Integer vector checks confirm 4r=1 vr = 0 (so
P
4
1
r=1 σr = I2 /2) and pairwise Euclidean inner products vr · vs = −1/3 (r ̸= s), giving Hilbert4
Schmidt inner products Tr(σr σs ) = (1 + vr · vs )/2 = 1/3. For any qubit state γ, Donald’s identity
gives
max D(σr ∥γ) ≥

1≤r≤4

4
1X
D(σr ∥γ) = S(I2 /2) + D(I2 /2∥γ) = ln 2 + D(I2 /2∥γ) ≥ ln 2,
4 r=1

with equality attained at γ = I2 /2, confirming minγ max1≤r≤4 D(σr ∥γ) = ln 2.

References
[1] H. Araki and E. H. Lieb, Entropy inequalities, Commun. Math. Phys. 18 (1970), pp. 160 to
170.
[2] M. J. Donald, Further results on the relative entropy, Math. Proc. Cambridge Philos. Soc.
101(2) (1987), pp. 363 to 373.

17


Table 2: Certified exact formulas and 10-digit rational enclosures verified by exact rational interval
arithmetic and 60-digit checks.
Quantity

Exact Formula

Lower Bound

Upper Bound

ln 2
e−1
S∗ (1)
8S∗ (1)
S∗ (2)
8S∗ (2)
S∗ (4)
8S∗ (4)
S∗ (8)
8S∗ (8)
S∗ (16)
8S∗ (16)
Zbound (1) in (7)
Witness Sdiag ({qk })
Witness Tr(H|ψ⟩⟨ψ|)
Mixed pinching gap
Mixed pinching upper bound
Tetrahedral minimax D(σr ∥γ∗ )

ln 2
e−1
e−1 + 1 + 5 ln 2
8(e−1 + 1 + 5 ln 2)
e−1 + 1 + 6 ln 2
8(e−1 + 1 + 6 ln 2)
e−1 + 1 + 7 ln 2
8(e−1 + 1 + 7 ln 2)
e−1 + 1 + 8 ln 2
8(e−1 + 1 + 8 ln 2)
e−1 + 1 + 9 ln 2
8(e−1 + 1 + 9 ln 2)
1 + e−1 /(1 − e−1 )
64
15 ln 2 − ln 15
360
15
49 ln 2 − 7 ln 7
h2 (7/20) − h2 (1/4)
h2 (7/20)
ln 2

0.693147180559
0.367879441171
4.8336153439
38.6689227517
5.5267625245
44.2141001962
6.2199097050
49.7592776407
6.9130568856
55.3044550852
7.6062040662
60.8496325296
1.5819767068
0.2493777692
0.9227024357
0.0851114944
0.6474466390
0.6931471805

0.693147180560
0.367879441172
4.8336153440
38.6689227518
5.5267625246
44.2141001963
6.2199097051
49.7592776408
6.9130568857
55.3044550853
7.6062040663
60.8496325297
1.5819767069
0.2493777693
0.9227024358
0.0851114945
0.6474466391
0.6931471806

[3] A. S. Holevo, Statistical Structure of Quantum Theory, Lecture Notes in Physics, Vol. m67,
Springer, Berlin, 2001.
[4] A. S. Holevo and M. E. Shirokov, Continuous ensembles and the χ-capacity of
infinite-dimensional channels, Theory Probab. Appl. 50(1) (2005), pp. 86 to 98,
arXiv:quant-ph/0408176.
[5] E. H. Lieb and M. B. Ruskai, Proof of the strong subadditivity of quantum mechanical
entropy (with an appendix by B. Simon), J. Math. Phys. 14 (1973), pp. 1938 to 1941.
[6] G. Lindblad, Entropy, information and quantum measurements, Commun. Math. Phys. 33
(1973), pp. 305 to 322.
[7] G. Lindblad, Expectations and entropy inequalities for finite quantum systems, Commun.
Math. Phys. 39 (1974), pp. 111 to 119.
[8] G. Lindblad, Completely positive maps and entropy inequalities, Commun. Math. Phys. 40
(1975), pp. 147 to 151.
[9] M. E. Shirokov, Entropic characteristics of subsets of states, preprint
arXiv:quant-ph/0510073 (2005); published in two parts as Entropy characteristics of
subsets of states. I, II, Izvestiya: Mathematics 70(6) (2006), pp. 1265 to 1292, and 71(1)
(2007), pp. 185 to 214.
[10] M. E. Shirokov, Continuity of the von Neumann entropy, Commun. Math. Phys. 296(3)
(2010), pp. 625 to 654, arXiv:0904.1963.
[11] M. E. Shirokov, The output entropy of quantum channels and operations, preprint
arXiv:1002.0230 (2010); published as The continuity of the output entropy of positive
maps, Sbornik: Mathematics 202(10) (2011), pp. 1537 to 1564.
[12] M. E. Shirokov, On a conjectured property of the von Neumann entropy valid in the
commutative case, preprint, arXiv:1201.1093 (2012).
18


[13] A. Wehrl, General properties of entropy, Rev. Mod. Phys. 50 (1978), pp. 221 to 260.

19
