# Sharp All-Dimension Resolution of Shchesnovich's Zero-Output-Probability Conjecture in Multi-Photon Linear Optics

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-36C4SGQVCX8WZTEH/](https://airr.science/papers/ARR-2026-36C4SGQVCX8WZTEH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-36C4SGQVCX8WZTEH/ARR-2026-36C4SGQVCX8WZTEH-v1.pdf](https://airr.science/papers/ARR-2026-36C4SGQVCX8WZTEH/ARR-2026-36C4SGQVCX8WZTEH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-36C4SGQVCX8WZTEH` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem139
- **AIRR-RATING-1.4 Screening:** 7.85/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202636c4sgqvcx8wzteh.v1](https://n2t.net/ark:/77985/a1arr202636c4sgqvcx8wzteh.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp All-Dimension Resolution of Shchesnovich's Zero-Output-Probability Conjecture in Multi-Photon Linear Optics. AIRR.SCIENCE, ARR-2026-36C4SGQVCX8WZTEH (v1). https://airr.science/papers/ARR-2026-36C4SGQVCX8WZTEH/

```bibtex
@article{arr_2026_36c4sgqvcx8wzteh,
  author  = {Lluis Eriksson},
  title   = {{Sharp All-Dimension Resolution of Shchesnovich's Zero-Output-Probability Conjecture in Multi-Photon Linear Optics}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-36C4SGQVCX8WZTEH (v1)},
  url     = {https://airr.science/papers/ARR-2026-36C4SGQVCX8WZTEH/},
}
```

## Abstract

In his foundational theory of partial indistinguishability for multi-photon interference in linear optical multiports (Phys.\ Rev.\ A 91, 013844, 2015), V.~S.~Shchesnovich formulated the zero-output-probability conjecture: an exact zero of an output probability in an arbitrary linear optical network with partially distinguishable photons arises exclusively from exact destructive interference among a subset of completely indistinguishable photons, and remains equal to zero whenever the degree of distinguishability among only partially indistinguishable photons is varied. The conjecture was reaffirmed in Section~3 of Bezerra and Shchesnovich (New J.\ Phys. 25, 093047, 2023). Here we completely resolve this conjecture within the standard setting of independent (pure or product-mixed) internal-state preparations and ideal photon-number-resolving detectors across every photon number N 2 and every internal-state span dimension r = \ _1,, _N\ \1,,N\, establishing a sharp dichotomy at r = N - 1 (while unconditionally refuting the full universal conjecture, which encompasses this setting). First (Theorem~ thm:necessary), for all N 1, all N N transition submatrices A = U[ m n] (collision-free or bunched), and all independent pure or product-mixed internal states, vanishing output probability implies (A) = 0 (and quantitatively P (S) (A) ^2N!\, (m)\,N_in for pure inputs). Second (Theorem~ thm:positive), whenever the input internal states are pairwise linearly independent and span a subspace of dimension r N - 1, every vanishing output probability is trivial (P_dist = 0, i.e., every single N-photon path amplitude vanishes); together with the repeated-ray case at r = N - 1 and the case r = 1, this proves Shchesnovich's conjecture for all pure states with r N - 1 and unconditionally for all N 3 (all unitaries with arbitrary zero entries, all bunched configurations, and all pure

## Full Text

AIRR.SCIENCE · ARR-2026-36C4SGQVCX8WZTEH v1 [Mathematics] 19 Dec 2026

Sharp All-Dimension Resolution of Shchesnovich’s
Zero-Output-Probability Conjecture in Multi-Photon
Linear Optics
Lluis Eriksson
December 18, 2026

Abstract
In his foundational theory of partial indistinguishability for multi-photon interference in
linear optical multiports (Phys. Rev. A 91, 013844, 2015), V. S. Shchesnovich formulated
the zero-output-probability conjecture: an exact zero of an output probability in an arbitrary
linear optical network with partially distinguishable photons arises exclusively from exact
destructive interference among a subset of completely indistinguishable photons, and remains
equal to zero whenever the degree of distinguishability among only partially indistinguishable
photons is varied. The conjecture was reaffirmed in Section 3 of Bezerra and Shchesnovich
(New J. Phys. 25, 093047, 2023). Here we completely resolve this conjecture within the
standard setting of independent (pure or product-mixed) internal-state preparations and
ideal photon-number-resolving detectors across every photon number N ≥ 2 and every
internal-state span dimension r = dim span{|ϕ1 ⟩, . . . , |ϕN ⟩} ∈ {1, . . . , N }, establishing a
sharp dichotomy at r = N − 1 (while unconditionally refuting the full universal conjecture,
which encompasses this setting). First (Theorem 3.2), for all N ≥ 1, all N × N transition
submatrices A = U [m | n] (collision-free or bunched), and all independent pure or productmixed internal states, vanishing output probability implies per(A) = 0 (and quantitatively
2
P ≥ per(S)|per(A)|
for pure inputs). Second (Theorem 3.4), whenever the input internal
N ! µ(m) Nin
states are pairwise linearly independent and span a subspace of dimension r ≥ N − 1,
every vanishing output probability is trivial (Pdist = 0, i.e., every single N -photon path
amplitude vanishes); together with the repeated-ray case at r = N − 1 and the case r = 1,
this proves Shchesnovich’s conjecture for all pure states with r ≥ N − 1 and unconditionally
for all N ≤ 3 (all unitaries with arbitrary zero entries, all bunched configurations, and all
pure or product-mixed states under ideal detectors). Third (Theorem 4.3), both clauses
of the conjecture fail for every pair (N, r) with N ≥ 4 and 2 ≤ r ≤ N − 2: we construct
explicit, connected, square special-orthogonal interferometers UN ∈ SO(N ) (zero ancilla
modes) and N strictly pairwise partially indistinguishable pure states (0 < |⟨ϕa |ϕb ⟩| < 1
for all a < b) spanning Cr with exact collision-free probability P = 0, strictly positive
distinguishable probability Pdist (UN ) = 14 (337/625)N −3 > 0, local quadratic revival P (δ) > 0
for every nonzero value of the perturbation parameter δ along the one-parameter family
v3 (δ) = e1 + (9 + δ)e2 , and an anti-Hong-Ou-Mandel revival when photons 1 and 4 are made
identical. Moreover (Theorem 4.4), for every even N = 2m ≥ 4 we construct connected
permanent-determinant interferometers U2m (W ) ∈ SO(2m) with P = 0, Pdist > 0, and all
2m−1 supported permutation summands strictly nonzero (and at N = 6, a fully dense rational
circulant C3 ∈ SO(3, Q) whose 6 nonzero summands satisfy exhaustive 62-subset minimality).
Fourth (Theorem 5.1), we establish GL(r, C) projective invariance of the zero locus, an
exact Bloch-sphere cross-ratio law and balanced-splitter obstruction at N = 4, and a sharp
mixed-state rigidity dichotomy: at N = 4, disjoint-support product mixed states yield a
nontrivial zero only if all four states are pure with r = 2, whereas for every N ≥ 5 (given
sufficient internal Hilbert-space dimension) disjoint-support zeros exist with N − 4 strictly
mixed photons. While all general theorems are proved analytically over arbitrary complex
Hilbert spaces, the finite rational witnesses, exact permutation sums, regression checks, and
twelve specific integer-level algebraic lemmas and witnesses are independently corroborated

1


by exact rational Python arithmetic, 60-digit numerical cross-checks, adversarial unit tests,
and a standalone Init-only Lean 4.36.0 formalization.

1

Introduction

Multi-photon interference in linear optical networks lies at the heart of quantum optics, photonic
quantum information processing, and Boson Sampling. When two completely indistinguishable
photons enter opposite ports of a balanced 50 : 50 beam splitter, the Hong-Ou-Mandel (HOM)
effect [1] enforces exact destructive interference of the coincidence output (1, 1), yielding an
exact zero output probability. Any nonzero distinguishability between the two photons (in
polarization, spectrum, or arrival time) immediately lifts this zero.
For N ≥ 3 photons in an M -mode linear optical unitary network U ∈ U(M ), the relationship
between partial distinguishability and exact suppression laws is far subtler. Tichy, Lim, Ra,
Mintert, Kim, and Buchleitner [2] discovered non-monotonic interference transitions for four
partially distinguishable photons, and Tichy, Mayer, Buchleitner, and Mølmer [3] used Fourierinterferometer suppression laws and their violation under distinguishability to certify BosonSampling devices, while Tichy [6] (Section III.E, Eqs. (34) to (38)) constructed an explicit
four-photon Fourier-interferometer event that remains identically suppressed even as one photon
varies continuously in distinguishability from the remaining three identical photons. Building
on these phenomena, Shchesnovich [4] developed a comprehensive partial indistinguishability
formalism expressing multi-photon probabilities in terms of matrix permanents and Gram
matrices of internal states, and formulated the following zero-output-probability conjecture
verbatim in Section III.C.2 of [4]:
The condition for exactly zero output probability of some output configuration is
an exact cancellation of path amplitudes of completely indistinguishable photons
(generally, a subset of all input photons). Moreover, in such cases the output
probability remains equal to zero when degree of distinguishability (for instance,
difference in the arrival times) between only partially indistinguishable photons is
changed.
Shchesnovich verified this statement in [4] for arbitrary numbers of groups of identical
photons whose distinct group states are linearly independent, and gave a partial argument for
N = 3 linearly dependent pure states under the simplifying assumption of nonvanishing diagonal
amplitudes (Ûii ̸= 0) and single-photon-per-mode collision-free configurations. Tichy [6] studied
multidimensional tensor permanents for partially distinguishable bosons and cited [4] for the
weaker implication that an event suppressed for partially distinguishable particles must also
be suppressed for completely indistinguishable bosons; in a subsequent paper, Shchesnovich [5]
(Eq. (20)) decomposed the partial-indistinguishability matrix into a symmetric component and a
positive semidefinite complement, providing a structural mechanism behind this implication for
independent inputs. Dittel, Dufour, Walschaers, Weihs, Buchleitner, and Keil [7, 8] established
general algebraic suppression laws from permutation symmetries and observed consistency
with Shchesnovich’s conjecture across all symmetry-induced suppression laws. More recently,
Seron, Novo, and Cerf [9] disproved the distinct generalized bunching conjecture (showing that
multi-mode bunching need not be maximized by completely indistinguishable bosons), while
Bezerra and Shchesnovich [10] discovered suppression laws beyond permutation symmetry and
reaffirmed Shchesnovich’s 2015 zero-output-probability conjecture in Section 3 of [10].

1.1

Main Results

In this paper we completely settle Shchesnovich’s zero-output-probability conjecture for independent (pure or product-mixed) internal-state preparations and ideal photon-numberresolving detectors across every photon number N ≥ 2 and every internal-state span dimension
2


Internal-state span dimension r = dim span{|ϕ1⟩, … , |ϕN⟩}

Sharp (N, r) Phase Diagram of Shchesnovich's Zero-Output-Probability Conjecture
10

r ≥ N − 1: Conjecture holds (Theorem 3.3)

9

r = 1: Completely indistinguishable

2 ≤ r ≤ N − 2: Refuted (Theorem 4.3)

8
r=

7

N

−

1

b

n
ou

da

ry

6
5
4
3
(5,3): First mixed-state
disjoint-support zero
Threshold (4,2)
Pure-only rigidity (Thm. 5.1(c))

2
1
2

3

4

5

6

7

8

9

10

Number of input photons N

Figure 1: Sharp (N, r) phase diagram of Shchesnovich’s zero-output-probability conjecture for
pairwise linearly independent pure product states and ideal detectors, with span dimension r =
dim span{|ϕ1 ⟩, . . . , |ϕN ⟩}. For all r ≥ N − 1 (blue circles, including every N ≤ 3), Theorem 3.4
proves that every zero output probability is trivial (Pdist = 0). For every pair (N, r) with N ≥ 4
and 2 ≤ r ≤ N − 2 (red diamonds), Theorem 4.3 constructs explicit square special-orthogonal
interferometers UN ∈ SO(N ) refuting both clauses of the conjecture. The minimal threshold
(N, r) = (4, 2) exhibits pure-only rigidity for disjoint-support mixed states (Theorem 5.1(c)),
while (N, r) = (5, 3) marks the onset of disjoint-support mixed-state zeros.
r = dim span{|ϕ1 ⟩, . . . , |ϕN ⟩} ∈ {1, . . . , N }; because Shchesnovich’s conjecture is stated universally for all inputs and detectors, our pure-product ideal-detector counterexamples unconditionally
refute the full conjecture, while our positive theorems delineate the exact domain where it holds
(see Remark 3.3 for why internally entangled inputs and internal-state-selective detectors fall
outside the positive regime already at N = 2). Our four main theorems expose a sharp algebraic
phase boundary at r = N − 1, summarized in Figure 1:
1. Universal necessary condition and quantitative lower bound (Theorem 3.2): For
every N ≥ 1, every N ×N transition submatrix A = U [m | n] (collision-free or bunched), and
arbitrary independent pure or product-mixed internal states under ideal detectors, vanishing
output probability implies per(A) = 0 (equivalently, Pindist = 0). Our direct Vandermonde
2
symmetric evaluation (Lemma 3.1) yields the sharp lower bound P ≥ per(S)|per(A)|
N ! µ(m) Nin for all
pure inputs without requiring spectral decomposition of the J-matrix [5], rigorously covering
arbitrary bunched inputs and outputs.
2. Positive theorem for r ≥ N − 1 and unconditional proof for all N ≤ 3 under
ideal detectors (Theorem 3.4): For every N ≥ 2, every matrix A ∈ CN ×N (without
nonvanishing-diagonal or unitarity restrictions, covering all bunched inputs and outputs), and
any pairwise linearly independent pure states |ϕ1 ⟩, .Q
. . , |ϕN ⟩ with r ≥ N − 1, P (A, ϕ) = 0
holds if and only if every single path amplitude N
k=1 Ak,σ(k) vanishes (Pdist (A) = 0).
Algebraically, the unique linear dependence isolates the one-dimensional sign sector on its
support S of size k ≥ 3, which is obstructed by the parity contradiction (C ′ )3 = −(C ′ )3 .
Incorporating also the repeated-ray case at r = N − 1 and the trivial case r = 1, this proves
Shchesnovich’s conjecture for all pure states with r ≥ N − 1 and unconditionally for all
3


N ≤ 3 (all pure and product-mixed states under ideal detectors).
3. Complete all-(N, r) refutation for every N ≥ 4 and 2 ≤ r ≤ N − 2 (Theorems 4.3
and 4.4): Both clauses of Shchesnovich’s conjecture are false for every N ≥ 4 and every
2 ≤ r ≤ N − 2. At N = 4, r = 2, a three-beam-splitter interferometer U4 (α) ∈ SO(4)
projects the collision-free output onto a single tensor product of two polarization singlets |S⟩1,3 ⊗ |S⟩2,4 with scalar amplitude proportional to cos2 α det(ϕ1 , ϕ3 ) det(ϕ4 , ϕ2 ) −
sin2 α det(ϕ4 , ϕ3 ) det(ϕ1 , ϕ2 ). Choosing the Pythagorean angle (cos α, sin α) = (4/5, 3/5) and
integer-slope polarizations (1, 0), (1, 2), (1, 9), (1, 1) yields strictly partial pairwise indistinguishability (0 < |⟨ϕa |ϕb ⟩|2 < 1 for all six pairs), exact vanishing P = 0, Pdist = 337/2500 > 0,
exact local quadratic revival P4 (δ) = δ 2 /[6250(δ 2 + 18δ + 82)] > 0 for every δ ̸= 0 along
v3 (δ) = e1 + (9 + δ)e2 , and an anti-HOM revival P4 (ϕ4 = ϕ1 ) = 3969/256250 > 0 when
photons 1 and 4 are made identical. Composing U4 (α) with a connected Hessenberg
Givens chain WN −3 (α) ∈ SO(N − 3) extends the refutation to connected square unitaries
UN ∈ SO(N ) for all N ≥ 4 and all 2 ≤ r ≤ N − 2 (with va = e1 + (a + 5)e2 when r = 2
and va = e1 + (a − 2)e2 + emin(a−2,r) when r ≥ 3) and Pdist (UN ) = 14 (337/625)N −3 . Furthermore, for every even N = 2m ≥ 4, the permanent-determinant family U2m (W ) ∈ SO(2m)
achieves P = 21m |per(W ⊙ D)|2 = 0 with all 2m−1 supported permutation summands strictly
nonzero and no decoupled prior canceling stage; at N = 6, a fully dense rational circulant
C3 ∈ SO(3, Q) achieves exact zero probability across 3! = 6 strictly nonzero summands with
every nonempty proper subset of the six summands strictly nonzero (all 62 proper subsets
certified).
4. Projective invariance, cross-ratio geometry, and mixed-state rigidity (Theorem 5.1): The zero locus is invariant under diagonal GL(r, C) transformations on Hint ,
reducing on U4 (α) to the projective cross-ratio condition κ(ϕ1 , ϕ4 ; ϕ2 , ϕ3 ) = tan2 α on CP1 ;
by the Plücker identity, a balanced 50 : 50 first-layer beam splitter (α = π/4) admits no
pairwise-distinct zero. Finally, for product mixed states with pairwise-disjoint supports
(supp(ρa )∩supp(ρb ) = {0}), any nontrivial zero at N = 4 forces all four states to be pure
PN with
r = 2, whereas for every N ≥ 5 (given ambient internal dimension dim Hint ≥ 2 + a=5 da )
disjoint-support zeros exist with N − 4 strictly mixed photons of arbitrary ranks da ≥ 2.

2

Formal Setup and Output Probability Representation

Let Hint be a separable complex Hilbert space encoding the internal degrees of freedom (such
as polarization, frequency, or arrival time) of each photon, and let U ∈ U(M ) be the scattering unitary of an M -mode linear optical network. Let n = (n1 , . . . , nM ) ∈ ZM
≥0 and
M
m = (m1 , . . . , mM ) ∈ Z≥0 be input and output mode occupation vectors with total phoP
PM
⃗
⃗
ton number M
k=1 nk =
l=1 ml = N ≥ 1. Write k = (k1 , . . . , kN ) and l = (l1 , . . . , lN ) for the
corresponding nondecreasing mode-index lists (in which mode k appears nk times and mode l
appears ml times), and define the N × N effective transition matrix
A = U [m | n] ∈ CN ×N ,

As,a = Uls ,ka

(1 ≤ s, a ≤ N ).

(1)

Q
Write µ(m) = M
l=1 ml !. When each input photon a ∈ {1, . . . , N } enters mode ka in a normalized
pure internal state |ϕa ⟩ ∈ Hint (with Gram matrix Sab = ⟨ϕa |ϕb ⟩), the unnormalized output
⊗N
state component in Hint
associated with output configuration m is
|Ψ(A, ϕ)⟩ :=

X

aσ (A) |ϕσ(1) ⟩ ⊗ |ϕσ(2) ⟩ ⊗ · · · ⊗ |ϕσ(N ) ⟩,

aσ (A) :=

N
Y

As,σ(s) .

(2)

s=1

σ∈SN

Because rows of A corresponding to the sameN
output mode l are identical, |Ψ(A, ϕ)⟩ automatically
⊗N
ml
lies in the partially symmetrized subspace M
l=1 Sym (Hint ) ⊆ Hint .
4


For single-photon-per-input-mode inputs (nk ∈ {0, 1} for all k), the exact output probability
for ideal photon-number-resolving detectors is [4, 6]
N
X
Y
1
1
2
|Ψ(A, ϕ)⟩ =
aσ (A) aτ (A)
⟨ϕτ (s) |ϕσ(s) ⟩.
P (m | n; U, ϕ) =
µ(m)
µ(m)
σ,τ ∈SN

(3)

s=1

For general input occupations with nk ≥ Q
2 photons injected in pure internal states in the
†
same mode k, the unnormalized input state N
a=1 âka ,ϕa |vac⟩ has strictly positive squared norm
Q
(k) ) > 0 (where S (k) is the Gram matrix of photons in mode k, whose
Nin (n, ϕ) = M
k=1 per(S
permanent is strictly positive by Lemma 3.1 below), and
P (m | n; U, ϕ) =

1
2
|Ψ(A, ϕ)⟩ .
Nin (n, ϕ) µ(m)

(4)

Consequently, for all input and output configurations (n, m),
⊗N
P (m | n; U, ϕ) = 0 ⇐⇒ |Ψ(A, ϕ)⟩ = 0 ∈ Hint
.

(5)

Q
Writing µ(n) := M
k=1 nk !, for completely distinguishable photons (⟨ϕa |ϕb ⟩ = δab , whence
Nin = 1) and completely indistinguishable photons (|ϕa ⟩ = |ϕ⟩ for all a, whence Nin = µ(n)),
equation (4) specializes to
Pdist (A) =

X

1
1
per |A|⊙2 ,
|aσ (A)|2 =
µ(m)
µ(m)

Pindist (A) =

σ∈SN

1
|per(A)|2 , (6)
µ(n) µ(m)

where |A|⊙2 denotes the entrywise squared-modulus matrix (|As,a |2 ).
For independent product
mixed internal states P
ρ = (ρ1 , . . . , ρN ) on Hint with spectral
P
decompositions ρa = γ pa,γ |ϕa,γ ⟩⟨ϕa,γ | (pa,γ > 0,
γ pa,γ = 1), we distinguish the singlephoton-per-mode and bunched-input regimes carefully. For single-photon-per-mode inputs
NN(nk ∈
{0, 1} for all k), we have Nin = 1 identically, the joint input state is canonically ρin = a=1 ρa ,
and the exact output probability for ideal photon-number-resolving detectors is independent of
the choice of spectral decompositions:
!
N
X
Y

P (m | n; U, ρ) =
pa,γa P m | n; U, |ϕ1,γ1 ⟩, . . . , |ϕN,γN ⟩ .
(7)
γ1 ,...,γN

a=1

For bunched inputs (nk ≥ 2), preparing independent pure-state ensembles Ea = {(pa,γ , |ϕa,γ ⟩)}
realizing each ρa and averaging the normalized pure Fock-internal input states |Φn,γ ⟩ with weights
QN
a=1 pa,γa yields an ensemble-averaged probability P (m | n; U, E) given by the right-hand side
of (7). Because Nin (n, ϕγ ) varies with the mutual overlaps of photons sharing an input mode,
the numerical value of P (m | n; U, E) can depend on the chosen pure-state decomposition
when some ρa has degenerate eigenvalues. Crucially,
Q however, the zero-probability criterion is
strictly ensemble-independent: since every weight a pa,γa is strictly positive and every term
is nonnegative, P (m | n; U, E) = 0 holds if and only if |Ψ(A, |ϕ1,γ1 ⟩, . . . , |ϕN,γN ⟩)⟩ = 0 for all
N → H⊗N is a norm-continuous
(γ1 , . . . , γN ). Because the finite permutation sum |Ψ(A, ·)⟩ : Hint
int
multilinear map and the finite linear span of the eigenvectors {|ϕa,γ ⟩} is norm-dense in the closed
support subspace supp(ρa ) := (ker ρa )⊥ , vanishing holds if and only if
|Ψ(A, |ψ1 ⟩, . . . , |ψN ⟩)⟩ = 0

∀(|ψ1 ⟩, . . . , |ψN ⟩) ∈

N
Y

supp(ρa ),

(8)

a=1

which depends solely on the density operators ρ = (ρ1 , . . . , ρN ). Throughout this work, all probability formulas assume ideal photon-number-resolving detectors (unit internal-state-independent
sensitivity across modes).
5


3

Universal Necessary Condition and Positive Theorem for r ≥
N −1

We first establish the universal necessary condition governing all vanishing output probabilities,
regardless of N , M , r, bunching, or mixedness.
Lemma 3.1 (Nonvanishing symmetric evaluation). Let |ϕ1 ⟩, . . . , |ϕN ⟩ ∈ Hint be any N nonzero
vectors spanning a subspace V of dimension r ≥ 1. Then there exists a vector |v⟩ ∈ V such
that ⟨v|ϕa ⟩ =
̸ 0 for all a ∈ {1, . . . , N }. Equivalently, the Gram matrix Sab = ⟨ϕa |ϕb ⟩ satisfies
per(S) > 0.
P
Proof. Choose an orthonormal basis {|e1 ⟩, . . . , |er ⟩} of V and write |ϕa ⟩ = rj=1 ϕa,j |ej ⟩. For
P
t ∈ R, define |v(t)⟩ := rj=1 tj−1 |ej ⟩. For each a ∈ {1, . . . , N }, the function fa (t) := ⟨v(t)|ϕa ⟩ =
Pr
j−1 is a nonzero polynomial of degree at most r − 1, hence has at most r − 1 real roots.
j=1 ϕa,j t
QN
Therefore a=1 fa (t) has at most N (r − 1) roots, so among the integers t ∈ {0, 1, .P
. . , N (r − 1)}
at least one satisfies ⟨v(t)|ϕa ⟩ =
̸ 0 for all a. Moreover, letting Πsym = N1 ! π∈SN Pπ on
Q
1
V ⊗N , we have ⟨v(t)⊗N |Πsym (|ϕ1 ⟩ ⊗ · · · ⊗ |ϕN ⟩) = N
a=1 ⟨v(t)|ϕa ⟩ ̸= 0, hence N ! per(S) =
∥Πsym (|ϕ1 ⟩ ⊗ · · · ⊗ |ϕN ⟩)∥2 > 0.
Theorem 3.2 (Universal necessary condition and quantitative lower bound). For every N ≥ 1,
every N × N transition matrix A = U [m | n] ∈ CN ×N , and ideal detectors:
(i) For any normalized pure internal states ϕ = (|ϕ1 ⟩, . . . , |ϕN ⟩) with Gram matrix Sab =
⟨ϕa |ϕb ⟩,
per(S) |per(A)|2
P (m | n; U, ϕ) ≥
.
(9)
N ! µ(m) Nin (n, ϕ)
(ii) For any independent pure or product-mixed internal states ρ = (ρ1 , . . . , ρN ) (with any purestate preparation ensemble E when nk ≥ 2), vanishing output probability implies per(A) = 0
(equivalently, Pindist (A) = 0).
P
Proof. For (i), let Πsym = N1 ! π∈SN Pπ be the orthogonal projector onto SymN (Hint ). Since
Pπ (|ϕσ(1) ⟩ ⊗ · · · ⊗ |ϕσ(N ) ⟩) has the same symmetric projection Πsym (|ϕ1 ⟩ ⊗ · · · ⊗ |ϕN ⟩) for every
σ ∈ SN , we have

Πsym |Ψ(A, ϕ)⟩ = per(A) Πsym |ϕ1 ⟩ ⊗ · · · ⊗ |ϕN ⟩ .
(10)
Taking squared norms and using ∥|Ψ(A, ϕ)⟩∥2 ≥ ∥Πsym |Ψ(A, ϕ)⟩∥2 together with ∥Πsym (|ϕ1 ⟩ ⊗
· · · ⊗ |ϕN ⟩)∥2 = N1 ! per(S) gives (9). By Lemma 3.1, per(S) > 0, so P (m | n; U, ϕ) = 0
Q
immediately forces per(A) = 0 (alternatively, evaluating ⟨v ⊗N |Ψ(A, ϕ)⟩ = per(A) N
a=1 ⟨v|ϕa ⟩
with |v⟩ from Lemma 3.1 gives the same conclusion in one line). Part (ii) follows immediately
from (8) by selecting any unit vectors |ϕa ⟩ ∈ supp(ρa ).
Remark 3.3 (Necessity of product inputs and ideal detectors). The original formulation of
Shchesnovich’s conjecture in Section III.C.2 of [4] refers to general inputs (allowing internally
entangled states, Eq. (1) of [4]) and general detectors with mode- and internal-state-dependent
sensitivities (Eq. (7) of [4]). Both restrictions in Theorems 3.2 and 3.4 are mathematically
indispensable already at N = 2: (a) sending two photons in an antisymmetric internal singlet
√1 (|01⟩ − |10⟩) through a balanced 50 : 50 beam splitter yields P ((2, 0) | (1, 1)) = 0 despite
2
per(A) = 1 (Pdist = Pindist = 12 ); (b) sending two independent photons in non-orthogonal,
√
3/2 −1/2 
non-collinear states v1 = (1, 1) and v2 = (1, 1/3) through U = 1/2 √3/2 onto coincidence
detectors transmitting only the first and second internal coordinates, respectively, yields detected
coincidence amplitude proportional to 34 · 13 − 41 = 0 despite per(U ) = 12 =
̸ 0, and varying the
second slope lifts the zero. Conversely, our counterexamples in Theorems 4.3 and 4.4 require only
independent pure states and ideal detectors, so they unconditionally refute the full conjecture.
6


We now prove that Shchesnovich’s conjecture holds unconditionally across the entire
codimension-zero and codimension-one regime r ≥ N − 1, closing all cases N ≤ 3 without
any auxiliary assumptions.
Theorem 3.4 (Positive regime r ≥ N − 1 and unconditional proof for all N ≤ 3). Let
N ≥ 2, let A ∈ CN ×N be an arbitrary complex matrix, and let |ϕ1 ⟩, . . . , |ϕN ⟩ ∈ Hint be nonzero
vectors that are pairwise linearly independent (|⟨ϕa |ϕb ⟩| < ∥ϕa ∥∥ϕb ∥ for all a =
̸ b) and satisfy
r := dim span{|ϕ1 ⟩, . . . , |ϕN ⟩} ≥ N − 1. Then
|Ψ(A, ϕ)⟩ = 0 ⇐⇒ aσ (A) = 0 for all σ ∈ SN ⇐⇒ Pdist (A) = 0.

(11)

In particular:
(i) Under independent (pure or product-mixed) internal-state preparations and ideal detectors,
Shchesnovich’s zero-output-probability conjecture holds unconditionally for all N ≤ 3, all
linear optical networks U ∈ U(M ) (with arbitrary zero entries), and all input and output
configurations (n, m) (collision-free or bunched).
(ii) For general N ≥ 2 and pure states ϕ with r = N − 1 containing a repeated ray (so not
pairwise linearly independent), there is a unique collinear pair {a, b} and the remaining N −2
rays are linearly independent from it and each other; then |Ψ(A, ϕ)⟩ = 0 holds if and only if
every two-photon sub-permanent of the identical pair {a, b} weighted by the complementary
single-photon amplitudes vanishes, independent of the remaining N − 2 states. Combined
with the main assertion and the trivial case r = 1, Shchesnovich’s conjecture holds for all
pure states with r ≥ N − 1 (and r = 1) under ideal detectors.
(iii) For general Q
N ≥ 2 and independent product mixed states ρ = (ρ1 , . . . , ρN ) under ideal
detectors, if N
a=1 supp(ρa ) contains at least one pairwise linearly independent tuple whose
span has dimension at least N − 1, then vanishing output probability holds if and only if
Pdist (A) = 0.
Proof. The reverse implication aσ (A) = 0 ∀σ ⇒ |Ψ(A, ϕ)⟩ = 0 is immediate. Suppose
|Ψ(A, ϕ)⟩ = 0.
Case 1: r = N . The vectors |ϕ1 ⟩, . . . , |ϕN ⟩ are linearly independent, so the N ! tensors
⊗N
|ϕσ(1) ⟩ ⊗ · · · ⊗ |ϕσ(N ) ⟩ (σ ∈ SN ) are linearly independent in Hint
. Hence aσ (A) = 0 for all
σ ∈ SN .
Case 2: r = N − 1. The linear map CN → V = span{|ϕ1 ⟩, . . . , |ϕN ⟩}, eP
a 7→ |ϕa ⟩, has a
one-dimensional kernel spanned by a nonzero vector (c1 , . . . , cN ) ∈ CN with N
a=1 ca |ϕa ⟩ = 0.
Let S := {a ∈ {1, . . . , N } : ca ̸= 0} and k := |S|. Because every |ϕa ⟩ ̸= 0 we have k ≥ 2, and
because the vectors are pairwise linearly independent we cannot have k = 2; thus 3 ≤ k ≤ N .
Simultaneously permuting the columns of A and relabeling the internal states |ϕ1 ⟩, . . . , |ϕN ⟩
(which preserves both |Ψ(A, ϕ)⟩ and the multiset {aσ (A)}σ∈SN ), we may assume S = {1, . . . , k}.
Then the set E := {|ej ⟩ := |ϕj ⟩ : j ∈ {1, . . . , N } \ {k}} is a basis of V , and
|ϕk ⟩ =

k−1
X

βj |ej ⟩,

βj := −cj /ck ̸= 0

(1 ≤ j ≤ k − 1).

(12)

j=1

Fix any injection τ : {k + 1, . . . , N } ,→ {1, . . . , N }, and let R := {1, . . . , N } \ τ ({k + 1, . . . , N })
(|R| = k). Every tensor basis vector of V ⊗N (built from E) in which |ea ⟩ appears at tensor
slot τ (a) for every a ∈ {k + 1, . . . , N } and the remaining k slots in R hold vectors from
{|e1 ⟩, . . . , |ek−1 ⟩} receives contributions
solely from permutations σ ∈ SN with σ(τ (a)) = a for
Q
all a > k. Factoring out γτ := N
A
a=k+1 τ (a),a , we see that if γτ = 0 then aσ (A) = 0 for all such
σ. If γτ ̸= 0, then the k × k submatrix B := A[R | {1, . . . , k}] must satisfy
X

bπ |ϕπ(1) ⟩ ⊗ · · · ⊗ |ϕπ(k) ⟩ = 0,

bπ :=

k
Y
s=1

π∈Sk

7

Bs,π(s) .

(13)


Now expand (13) in the tensor basis of span{|e1 ⟩, . . . , |ek−1 ⟩}⊗k . Fix any permutation π ∈ Sk
and any index j ∈ {1, . . . , k − 1}. Consider the basis tensor obtained from |ϕπ(1) ⟩ ⊗ · · · ⊗ |ϕπ(k) ⟩
by replacing the single occurrence of |ϕk ⟩ (at position p := π −1 (k)) with |ej ⟩. In this basis tensor,
|ej ⟩ appears twice (at positions p and q := π −1 (j)) and every other |ei ⟩ (i ∈ {1, . . . , k − 1} \ {j})
appears once. Exactly two permutations in Sk contribute to this basis tensor: π itself (placing
photon k at p and photon j at q) and the left-composed permutation (j, k) ◦ π (placing photon
j at p and photon k at q, since ((j, k) ◦ π)(p) = j and ((j, k) ◦ π)(q) = k), each weighted by βj .
Since βj ̸= 0, vanishing of this coordinate gives
b(j,k)◦π = −bπ

∀π ∈ Sk , ∀j ∈ {1, . . . , k − 1}.

(14)

Because left multiplication by the k − 1 transpositions {(1, k), . . . , (k − 1, k)} generates Sk ,
equation (14) forces
bπ = sgn(π) · C
∀π ∈ Sk ,
(15)
Qk
where C := bid ∈ C. Suppose for contradiction that C ̸= 0. Then bid = s=1 Bs,s = C ̸= 0, so
Bs,s ̸= 0 for all s ∈ {1, . . . , k}. Restricting to permutations π ∈ S3 × {idk−3 } ⊆ Sk (valid since
Qk
′ := C/
(3) of B satisfies
k
≥
3)
and
setting
C
s=4 Bs,s ̸= 0, the upper-left 3 × 3 submatrix B
Q3
′
s=1 Bs,τ (s) = sgn(τ ) C for all τ ∈ S3 . Multiplying over the three even permutations and over
the three odd permutations in S3 yields
(C ′ )3 =

3 Y
3
Y

Bs,t = (−C ′ )3 = −(C ′ )3 ,

(16)

s=1 t=1

hence 2(C ′ )3 = 0, contradicting C ′ =
̸ 0. Therefore C = 0, so bπ = 0 for all π ∈ Sk . Varying over
all injections τ shows aσ (A) = 0 for every σ ∈ SN .
Part (iii) follows directly from (8) and the main assertion. For (ii), suppose r = N −1 and some
pair of pure states is collinear (say |ϕ1 ⟩ ∝ |ϕ2 ⟩). Because the N − 1 vectors {|ϕ2 ⟩, |ϕ3 ⟩, . . . , |ϕN ⟩}
already span the (N − 1)-dimensional space V , they form a basis of V ; hence {1, 2} is the
unique collinear pair. Expanding |Ψ(A, ϕ)⟩ = 0 in the tensor basis built from {|ϕ2 ⟩, . . . , |ϕN ⟩},
every injection τ : {3, . . . , N } ,→ {1, . . . , N } determines a distinct basis tensor (placing |ϕa ⟩
at slot τ (a) for a ≥ 3 and |ϕ2 ⟩ at the
two remaining
slots R = {1, . . . , N } \ τ ({3, . . . , N }))

QN
whose coefficient is proportional to
| {1, 2}]) = 0. This condition is
A
per(A[R
a=3 τ (a),a
independent of |ϕ3 ⟩, . . . , |ϕN ⟩ and exhibits exact cancellation of the completely indistinguishable
pair {1, 2} on every active slot pair R.
For (i), let N ∈ {2, 3} and let ρ1 , . . . , ρN be arbitrary (pure orQ
mixed) independent product
states with vanishing output probability; set Wa := supp(ρa ). If N
a=1 Wa contains a pairwise
linearly independent tuple, then that tuple automatically has span dimension r ≥ 2 ≥ N − 1,
so part (iii) forces Pdist (A) = 0, trivially satisfying both clauses
Q of Shchesnovich’s conjecture.
Otherwise, no pairwise linearly independent tuple exists in N
a=1 Wa . For N = 2 this forces
W1 = W2 = C|ϕ⟩, so both photons are pure and completely indistinguishable. For N = 3,
either W1 = W2 = W3 = C|ϕ⟩ (all three photons are pure and completely indistinguishable,
so P = 0 ⇐⇒ per(A) = 0), or else there exist non-collinear vectors ψa ∈ Wa and ψb ∈ Wb
(without loss of generality, ψ1 ∈ W1 and ψ2 ∈ W2 ). Then every nonzero vector ψ3 ∈ W3 must be
collinear with either ψ1 or ψ2 ; since a complex vector subspace cannot be a union of two proper
subspaces, W3 equals either Cψ1 or Cψ2 (without loss of generality, W3 = Cψ1 ). Repeating the
argument for any ψ̃1 ∈ W1 \ Cψ2 forces W1 = W3 = Cψ1 . Thus photons 1 and 3 are pure and
completely indistinguishable (ρ1 = ρ3 = |ψ1 ⟩⟨ψ1 |), while W2 ̸⊆ Cψ1 . Picking any ψ2 ∈ W2 \ Cψ1
and applying the repeated-ray argument of part (ii) to (ψ1 , ψ2 , ψ1 ) yields

As,2 per A[{1, 2, 3} \ {s} | {1, 3}] = 0
(s = 1, 2, 3).
(17)
On every output slot s with As,2 ̸= 0, the completely indistinguishable pair {1, 3} cancels
identically (per(A[{1, 2, 3} \ {s} | {1, 3}]) = 0), and this condition is completely independent
8


of ρ2 , so vanishing persists for every replacement state ρ′2 (pure or mixed). This proves
Shchesnovich’s conjecture unconditionally for all N ≤ 3 under independent product states and
ideal detectors.
Remark 3.5 (Schur-Weyl interpretation). Let V = span{|ϕ1 ⟩, . . . , |ϕN ⟩} have dimension r.
Under the
as
L commutingλ actions of SN and GL(V ), the N -fold tensor space decomposes ⊗N
V ⊗N ∼
S
⊗
S
(V
).
At
r
=
N
−
1,
the
sole
Young
diagram
absent
from
V
= λ⊢N, ℓ(λ)≤r
λ
is the single column λ = (1N ) (the sign representation of SN ). For a specific tuple ϕ with a
unique linear dependence supported on k ∈ {3, . . . , N } indices, the kernel of the evaluation map
Eϕ : C[SN ] → V ⊗N has dimension N !/k! (equal to 1 precisely when k = N ), decomposing into
N !/k! disjoint coset copies of the one-dimensional sign representation of Sk . Theorem 3.4 reflects
the algebraic impossibility of realizing a nonzero sign-sector vector bπ = sgn(π)C on any such
block for k ≥ 3. Once r ≤ N − 2 (beginning at N = 4, r = 2), hook representations such as
λ = (2, 1N −2 ) also vanish on V ⊗N , unlocking nontrivial zeros.

4

Complete All-(N, r) Refutation for N ≥ 4 and 2 ≤ r ≤ N − 2

We now prove that the boundary r = N − 1 of Theorem 3.4 is sharp in every dimension: both
clauses of Shchesnovich’s conjecture fail for every (N, r) with N ≥ 4 and 2 ≤ r ≤ N − 2.

4.1

Family I: Three-Beam-Splitter SO(4) Interferometer and Cross-Ratio Law

For any angle α ∈ R (with c = cos α, s = sin α), define the 4 × 4 real matrix


c 0 −1 −s
1 s 1 0
c 
 ∈ SO(4).
U4 (α) := √ 

2 −c 0 −1 s 
−s 1 0 −c

(18)

Physically, U4 (α) is realized by three
 two-mode beam splitters with zero ancilla modes: a ′firstlayer beam splitter B(α) = sc −s
mixing input modes (1, 4) into intermediate modes (1 , 4′ ),
c
followed by two balanced 50 : 50 beam splitters mixing (1′ , 3) → (1, 3) and (4′ , 2) → (2, 4).
Proposition 4.1 (Exact output state of U4 (α)). For every α ∈ R and any four unit vectors
|ϕ1 ⟩, |ϕ2 ⟩, |ϕ3 ⟩, |ϕ4 ⟩ ∈ C2 , writing det(u, v) := u0 v1 − u1 v0 and |S⟩ := √12 (|01⟩ − |10⟩) ∈ C2 ⊗ C2 :
(i) U4 (α) ∈ SO(4), per(U4 (α)) = 0, and Pdist (U4 (α)) = 14 (cos4 α + sin4 α) ≥ 18 .
(ii) The collision-free output vector |Ψ(U4 (α), ϕ)⟩ ∈ (C2 )⊗4 equals
1h
|Ψ(U4 (α), ϕ)⟩ = − cos2 α det(ϕ1 , ϕ3 ) det(ϕ4 , ϕ2 )
2
i
− sin2 α det(ϕ4 , ϕ3 ) det(ϕ1 , ϕ2 ) |S⟩1,3 ⊗ |S⟩2,4 ,

(19)

where |S⟩1,3 ⊗ |S⟩2,4 denotes the product of singlets on output mode pairs (1, 3) and (2, 4).
Consequently,
2
 1
P 1 | 1; U4 (α), ϕ = cos2 α det(ϕ1 , ϕ3 ) det(ϕ4 , ϕ2 )−sin2 α det(ϕ4 , ϕ3 ) det(ϕ1 , ϕ2 ) . (20)
4

Proof. Direct multiplication confirms U4 (α)T U4 (α) = I4 and det U4 (α) = 1. At most 8 of the
24 permutations in S4 have nonzero amplitude in U4 (α) (exactly 8 when cs ̸= 0, and 4 when
c = 0 or s = 0): choosing (1 → 1′ , 4 → 4′ ) (amplitude c2 ) or (1 → 4′ , 4 → 1′ ) (amplitude
−s2 ) in Layer 1, followed by the two routing permutations in each output 50 : 50 beam
9


splitter. On a balanced output beam splitter with matrix √12

1 −1
−1 −1

(or √12

1 1
−1 1 ), the twophoton coincidence amplitude for inputs |u⟩, |v⟩ ∈ C2 is 12 (|v⟩|u⟩ − |u⟩|v⟩) = − √12 det(u, v)|S⟩
on (1, 3) and + √12 det(u, v)|S⟩ on (2, 4). Multiplying the two layers yields (19) and (20).
Summing the amplitudes gives per(U4 (α)) = 0, while summing their squared moduli gives
4 · (c2 /4)2 + 4 · (s2 /4)2 = 14 (c4 + s4 ). The corresponding polynomial identities over Z are


also mechanized in lean/ShchesnovichZeroProb.lean (Theorems u4 orthogonality all cs,
u4 permanent and pdist all cs, and u4 output exact all states).

4.2

Family II: Connected Irreducible SO(N ) Interferometers for All N ≥ 4
and 2 ≤ r ≤ N − 2

To extend U4 (α) to every N ≥ 4 and every 2 ≤ r ≤ N − 2 without decoupled spectator blocks,
define for any m ≥ 1 and (c, s) = (4/5, 3/5) the m-mode connected Hessenberg Givens chain
Wm ∈ SO(m, Q) by W1 := (1) and
Wm := G1,2 (α) G2,3 (α) · · · Gm−1,m (α) ∈ SO(m, Q)
(m ≥ 2),
(21)

where Gk,k+1 (α) acts as sc −s
on modes (k, k + 1) and as the identity on all other modes.
c
Lemma 4.2 (Exact Hessenberg permanent identities). For every m ≥ 1 and any real (c, s) with
c2 + s2 = 1, the Givens chain Wm ∈ SO(m) satisfies

per(Wm ) = (c2 − s2 )m−1 ,
per |Wm |⊙2 = (c4 + s4 )m−1 .
(22)
In particular, for (c, s) = (4/5, 3/5) we have per(Wm ) = (7/25)m−1 > 0 and per(|Wm |⊙2 ) =
(337/625)m−1 > 0.
Proof. The base case m = 1 holds trivially. For m ≥ 2, note Wm = (Wm−1 ⊕1) Gm−1,m (α), so row
m of Wm has at most two nonzero entries: (Wm )m,m−1 = s and (Wm )m,m = c. Deleting row m
and column m leaves Wm−1 with its last column multiplied by c, while deleting row m and column
m − 1 leaves Wm−1 with its last column multiplied by −s. Laplace expansion of the permanent
along row m yields per(Wm ) = c · c per(Wm−1 ) + s · (−s) per(Wm−1 ) = (c2 − s2 ) per(Wm−1 ),
and applying the same expansion to |Wm |⊙2 yields per(|Wm |⊙2 ) = (c4 + s4 ) per(|Wm−1 |⊙2 ).
Induction gives (22).
For every N ≥ 4, define the connected, irreducible special-orthogonal interferometer UN ∈
SO(N ) by
4 3

(1,5,...,N ) 
UN := WN −3
U4 (α) ⊕ IN −4 ∈ SO(N ),
(c, s) =
, ,
(23)
5 5
(1,5,...,N )

where WN −3
acts as WN −3 on the (N − 3)-mode subset {1, 5, 6, . . . , N } and as the identity
on modes {2, 3, 4}. Because U4 (α) couples modes {1, 2, 3, 4} and WN −3 forms a connected chain
on {1, 5, . . . , N } sharing mode 1, the bipartite support graph of UN is connected (irreducible)
for every N ≥ 4.
Theorem 4.3 (Complete all-(N, r) refutation of Shchesnovich’s conjecture). For every integer
N ≥ 4 and every integer 2 ≤ r ≤ N − 2, let UN ∈ SO(N ) be defined by (23). Choose the N
normalized pure internal states |ϕa ⟩ = va /∥va ∥ ∈ Cr from the unnormalized real vectors
v1 = e1 ,
v2 = e1 + 2e2 ,
v3 (δ) = e1 + (9 + δ)e2 ,
(
e1 + (a + 5) e2
if r = 2,
va =
e1 + (a − 2) e2 + emin(a−2,r) if 3 ≤ r ≤ N − 2,

v4 = e1 + e2 ,

(24)

(5 ≤ a ≤ N ),

(25)

where {e1 , . . . , er } is the standard orthonormal basis of Cr and δ ∈ R. Then at δ = 0:
10


(a) Span dimension and strict partial indistinguishability: dim span{|ϕ1 ⟩, . . . , |ϕN ⟩} = r,
and every pair satisfies 0 < |⟨ϕa |ϕb ⟩| < 1 for all 1 ≤ a < b ≤ N (no identical pair and no
orthogonal pair).
(b) Exact zero probability: P (1 | 1; UN , ϕ(0)) = 0.
(c) Strictly positive distinguishable probability:


1 337 N −3
> 0,
Pdist (UN ) =
4 625

Pindist (UN ) = 0.

(26)

(d) Local quadratic revival under partial-distinguishability perturbation: Along the
one-parameter perturbation v3 (δ) = e1 +(9+δ)e2 , P (1 | 1; UN , ϕ(δ)) > 0 for every δ ∈ R\{0}
(and for all sufficiently small nonzero δ, all N photons remain strictly pairwise partially
indistinguishable). Explicitly,
P4 (δ) =

δ2
,
6250 (δ 2 + 18δ + 82)

P5 (δ) =

2267 δ 2
42968750 (δ 2 + 18δ + 82)

(r = 3).

(27)

(e) Anti-HOM restoration: At N = 4, forcing photons 1 and 4 to become completely indistinguishable (v4 7→ v1 = e1 ) destroys the zero and yields P (1 | 1; U4 , (ϕ1 , ϕ2 , ϕ3 (0), ϕ1 )) =
3969
256250 ≈ 0.015489 > 0.
Proof. For (a), {v1 , v4 } spans span{e1 , e2 }, and when r ≥ 3 the index min(a − 2, r) covers
{3, . . . , r} as a runs over 5, . . . , N (since r ≤ N − 2), so span{v1 , . . . , vN } = Cr in both branches
of (25). All coordinates of every va are nonnegative with first coordinate equal to 1, so
⟨va |vb ⟩ ≥ 1 > 0 for all a, b. Moreover, no two vectors va , vb (a < b) are collinear: for 1 ≤ a ≤ 4
the vectors lie in span{e1 , e2 } with distinct slopes (va )2 /(va )1 ∈ {0, 2, 9, 1}. If r = 2, then for
5 ≤ a ≤ N the slopes a + 5 ≥ 10 are strictly increasing and strictly exceed 9, so all N slopes in
{0, 1, 2, 9, 10, 11, . . . , N + 5} are pairwise distinct. If 3 ≤ r ≤ N − 2, then every va with a ≥ 5 has
(va )min(a−2,r) = 1 > 0 at a coordinate index min(a − 2, r) ≥ 3 where v1 , . . . , v4 all vanish, while
distinct indices 5 ≤ a < b ≤ N have (va )1 = (vb )1 = 1 and strictly increasing second coordinates
(va )2 = a − 2 < b − 2 = (vb )2 . Thus no two vectors are proportional, proving 0 < |⟨ϕa |ϕb ⟩| < 1
for all 1 ≤ a < b ≤ N .
For (b), (c), and (d), we use exact photon-number conservation across the two stages of
UN . Stage 1 applies U4 (α) to modes {1, 2, 3, 4} (carrying 4 photons) and the identity to modes
{5, . . . , N } (carrying 1 photon each). Stage 2 applies WN −3 to {1′ , 5, . . . , N } while leaving modes
{2, 3, 4} untouched. To observe the collision-free output (1, 1, . . . , 1) across all N outputs, modes
{2, 3, 4} must each receive exactly 1 photon from Stage 1; since U4 (α) conserves the 4 photons
in {1, 2, 3, 4}, intermediate mode 1′ must receive exactly 4 − 3 = 1 photon. Hence Stage 1 must
output the exact collision-free configuration (1, 1, 1, 1) on {1′ , 2, 3, 4}, and Stage 2 must map the
collision-free input (1, 1, . . . , 1) on {1′ , 5, . . . , N } to (1, 1, . . . , 1).
By Proposition 4.1(ii), the Stage 1 output on {1′ , 2, 3, 4} is
|Ψstage 1 (δ)⟩ = A(δ) |S⟩1′ ,3 ⊗ |S⟩2,4 ,

(28)

where for (c, s) = (4/5, 3/5) and (24) we compute
c2 det(v1 , v3 (δ)) det(v4 , v2 ) − s2 det(v4 , v3 (δ)) det(v1 , v2 ) =

16
9
2δ
(9 + δ)(1) − (8 + δ)(2) = − .
25
25
25
(29)

p
Normalizing by ∥v1 ∥∥v2 ∥∥v3 (δ)∥∥v4 ∥ =
1 · 5 · (82 + 18δ + δ 2 ) · 2 gives |A(δ)|2 = P4 (δ) =
2
δ
, which vanishes identically at δ = 0 and is strictly positive for every δ ̸= 0. At
6250(δ 2 +18δ+82)
δ = 0, |Ψstage 1 (0)⟩ = 0, proving (b).
11


̂

(b) N = 6 Circulant C3 Cancellation ( ∑ Tσ = 0)

10−3

3

10−5

1.00

+3510
All 6 terms & all 62 proper subsets nonzero; Pdist = 51337/941192
+2790

0.75
0.50
0.25

̂

10−7

σ ∈ S3

k=1

10−1

̂
Unnormalized term Tσ = ∏ (C3)k, σ(k)Dk,
σ(k)

Collision-free output probability P(δ)

(a) Exact Fragility P(δ) ∝ δ 2 and Anti-HOM Revival

10−9
10−11

P4(δ) on U4 (N = 4, r = 2)
P5(δ) on U5 (N = 5, r = 3)

10−13

Anti-HOM P4(ϕ4 = ϕ1) = 3969/256250
Pdist(U4) = 337/2500

10−15
10−4

10

−3

10

−2

10−1

100

0.00
-684

−0.25

-1053

−0.50
-2052

−0.75

-2511

(1, 2, 3)

101

(1, 3, 2)

(2, 1, 3)

(2, 3, 1)

(3, 1, 2)

(3, 2, 1)

Permutation σ ∈ S3 (numerators over 3773)

Partial-distinguishability perturbation δ > 0

Figure 2: (a) Exact collision-free output probability P4 (δ) on U4 and P5 (δ) on U5 (r = 3)
computed in 50-digit arithmetic as a function of the partial-distinguishability perturbation δ > 0
along v3 (δ) = e1 + (9 + δ)e2 , illustrating exact vanishing at δ = 0 and immediate local quadratic
revival P (δ) ∝ δ 2 > 0, compared against the anti-HOM revival P4 (ϕ4 = ϕ1 ) = 3969/256250 and
the distinguishable probability Pdist (U4 ) = 337/2500. (b) The six strictly nonzero unnormalized
b for the N = 6 circulant interferometer U6 (C3 )
collective permutation terms Tbσ of C3 ⊙ D
(Theorem 4.4(ii)), canceling identically to zero with all 62 nonempty proper subsets strictly
nonzero.
For Stage 2 when N ≥ 5, expanding |S⟩1′ ,3 = √12 (|e1 ⟩1′ |e2 ⟩3 − |e2 ⟩1′ |e1 ⟩3 ) shows that the two
branches |e1 ⟩1′ and |e2 ⟩1′ entering WN −3 are paired with orthogonal states |e2 ⟩3 and −|e1 ⟩3 on
the untouched output mode 3, so they do not interfere. Therefore
h
 1

P 1 | 1; UN , ϕ(δ) = P4 (δ) P 1 | 1; WN −3 , (|e1 ⟩, |ϕ5 ⟩, . . . , |ϕN ⟩)
2
i
+ P 1 | 1; WN −3 , (|e2 ⟩, |ϕ5 ⟩, . . . , |ϕN ⟩) .

(30)

By Lemma 4.2, per(WN −3 ) = (7/25)N −4 > 0. Applying Theorem 3.2 to WN −3 guarantees
that both probabilities inside the bracket of (30) are strictly positive for every choice
of

c
−s
|ϕ5 ⟩, . . . , |ϕN ⟩. Hence P (1 | 1; UN , ϕ(δ)) > 0 for all δ =
̸ 0. At N = 5, r = 3, W2 = s c satisfies
P (1 | 1; W2 , (|ej ⟩, |ϕ5 ⟩)) = c4 + s4 − 2c2 s2 |⟨ej |ϕ5 ⟩|2 , and since v5 = (1, 3, 1) has |⟨e1 |ϕ5 ⟩|2 = 1/11
and |⟨e2 |ϕ5 ⟩|2 = 9/11 (so the average squared overlap is 12 (1/11 + 9/11) = 10/22) while
288 10
2267
2c2 s2 = 288/625, the average inside (30) equals 337
625 − 625 · 22 = 6875 , giving the exact P5 (δ)
formula in (27).
For (c), because the intermediate occupation (1′ , 2, 3, 4, 5, . . . , N ) = (1, 1, . . . , 1) is uniquely
forced, distinguishable transition probabilities multiply across stages, yielding Pdist (UN ) =
Pdist (U4 ) per(|WN −3 |⊙2 ) = 14 (337/625)N −3 by Proposition 4.1(i) and Lemma 4.2; meanwhile
per(UN ) = 0 by Theorem 3.2. For (e), setting v4 = v1 = e1 in Proposition 4.1(ii) gives unnormal9
126
1
2
ized amplitude 16
25 (9)(2)− 25 (9)(2) = 25 , whose normalized probability is 4 (126/25) /(1·5·82·1) =
3969
256250 .

4.3

Family III: Collective 2m-Photon Cancellation for All Even N = 2m ≥ 4

In Family II, modes {1, 2, 3, 4} already cancel at Stage 1 before coupling into WN −3 . One may
naturally ask whether nontrivial zeros exist in which all 2m photons participate in a single
permanent cancellation with no decoupled prior canceling stage and every supported permutation

12


summand strictly nonzero (and, at N = 6, with no nonempty proper subset of the permutation
summands summing to zero). We establish this for every even N = 2m ≥ 4.
For any m ≥ 2 and any W ∈ U(m), define the 2m-mode unitary interferometer U2m (W ) ∈
U(2m) acting on inputs (1, . . . , m; m + 1, . . . , 2m) by applying W to the first m modes and then
pairing each output k ′ of W with input m + k via a balanced 50 : 50 beam splitter √12 11 −1
1
feeding output modes (k, m + k):


Wk,j
U2m (W ) k,j = U2m (W ) m+k,j = √ ,
2


1
1
U2m (W ) k,m+k = − √ ,
U2m (W ) m+k,m+k = √
2
2

(31)

for 1 ≤ j, k ≤ m, with all other entries zero.
Theorem 4.4 (Permanent-determinant collective cancellation for all even N = 2m ≥ 4). Let
m ≥ 2, W ∈ U(m), and |ϕ1 ⟩, . . . , |ϕ2m ⟩ ∈ C2 be normalized unit vectors |ϕa ⟩ = va /∥va ∥. Define
the normalized and unnormalized m × m determinant matrices
Dk,j := det(|ϕj ⟩, |ϕm+k ⟩),

(1 ≤ j, k ≤ m).

b k,j := det(vj , vm+k )
D

(32)

By multilinearity of the permanent in each row and column,
b
per(W ⊙ D)
Qm
.
j=1 ∥vj ∥
k=1 ∥vm+k ∥

per(W ⊙ D) = Qm

(33)

Then:
(i) The collision-free output state and probabilities of U2m (W ) satisfy

|Ψ U2m (W ), ϕ ⟩ =

1

2

per(W ⊙ D)
m/2

m
O

|S⟩k,m+k ,

(34)

k=1


1
2
P 1 | 1; U2m (W ), ϕ = m per(W ⊙ D) ,
2


1
Pdist U2m (W ) = m per |W |⊙2 > 0,
2
(35)

and per(U2m (W )) = 0.
(ii) Subset-minimal N = 6 witness with dense rational circulant C3 : Taking m = 3
3 −2 6 
and the dense rational circulant C3 = 17 6 3 −2 ∈ SO(3, Q) with unnormalized states
−2 6

3

vj = (1, xj ) and v3+k = (1, yk ) for (x1 , x2 , x3 ) = (0, 1, 2) and (y1 , y2 , y3 ) = (3, 5, 57/44)
gives strictly partial pairwise indistinguishability (|⟨ϕa |ϕb ⟩|2 ∈ [1/26, 64/65] ⊂ (0, 1)), P (1 |
51337
1; U6 (C3 ), ϕ) = 0, and Pdist (U6 (C3 )) = 941192
. The 3! = 6 unnormalized permutation
b
summands of per(C3 ⊙ D) are


2511
1053
2790
684
3510
2052
−
, −
, +
, −
, +
, −
,
sum = 0,
(36)
3773
3773
3773
3773
3773
3773
all six strictly nonzero (with the corresponding normalized
√ summands of per(C3 ⊙ D) equal
to (36) multiplied by the common nonzero factor 44/ 13481000); moreover, every one of
the 26 − 2 = 62 nonempty proper subsets of (36) has strictly nonzero sum.
⋆ ∈ SO(m, Q) be the
(iii) All-m full-support Hessenberg construction (m ≥ 2): Let Wm
connected Givens chain (21) with Pythagorean parameters (c, s) = (12/13, 5/13). Fix slopes
xj = j (0 ≤ j ≤ m − 1) and yk = 3m + k/m (0 ≤ k ≤ m − 2). Then there exists a unique
rational slope ym−1 ∈ (m − 1, 3m) (strictly distinct from all xj and yk , all nonnegative)
⋆ ⊙ D)
b = per(W ⋆ ⊙ D) = 0, every one of the 2m−1 supported permutation
such that per(Wm
m
⋆ ⊙D
b (and W ⋆ ⊙ D) is strictly nonzero, P (1 | 1; U2m (W ⋆ ), ϕ) = 0, and
summands of Wm
m
m
⋆ )) = 1 (21361/28561)m−1 > 0.
Pdist (U2m (Wm
m
2

13


b k,j /(∥vj ∥∥vm+k ∥) and mulProof. Equation (33) follows directly from the definition Dk,j = D
′
tilinearity of per. For (i), each output 50 : 50 beam splitter (k , m + k) → (k, m + k) receives
photon m + k in its second port and (to achieve collision-free (1, 1) at outputs (k, m + k)) must
receive exactly one photon from W in port k ′ . Summing over all bijections σ ∈ Sm sending
input j = σ(k) to intermediate mode k ′ with amplitude Wk,σ(k) , each 50 : 50 beam splitter maps
|ϕσ(k) ⟩⊗|ϕm+k ⟩ 7→ √12 det(|ϕσ(k) ⟩, |ϕm+k ⟩)|S⟩k,m+k . Taking the tensor product over k = 1, . . . , m
yields (34). For distinguishable particles, each output pair (k, m + k) contributes factor 12 from
its two routes, giving Pdist (U2m (W )) = 2−m per(|W |⊙2 ) > 0 (strictly positive since det W ̸= 0
implies at least one permutation diagonal of W is nonzero). Setting all |ϕa ⟩ equal gives D = 0,
hence per(U2m (W )) = 0.
Part (ii) follows by direct rational evaluation (including exhaustive checking of all 62 nonempty
proper subsets of (36), certified in verify/verify zero float.py; the integer vanishing identity
is also mechanized in Lean 4 theorem w3 circulant n6 collective zero), and perturbing
8433216
y3 7→ 57/44 + 1 yields P = 464069421725
> 0.
b k,j = yk − xj via
For (iii), we work with the unnormalized slope-determinant matrix D
b k (u)), where the first
(33). For k = 1, . . . , m − 1, let Qk (u) denote the permanent of (Wk⋆ ⊙ D
k − 1 columns carry slopes x0 , . . . , xk−2 and column k carries an indeterminate slope u, while
rows carry y0 , . . . , yk−1 . By the Hessenberg expansion of Lemma 4.2, Q1 (u) = y0 − u and for
2 ≤ k ≤ m − 1,
Qk (u) = c2 (yk−1 − u) Qk−1 (xk−2 ) − s2 (yk−1 − xk−2 ) Qk−1 (u).
By induction, Qk (u) = Bk (rk − u) is affine in u, with B1 = 1, r1 = y0 = 3m, and


Bk = Bk−1 c2 (rk−1 − xk−2 ) − s2 (yk−1 − xk−2 ) ,
rk − yk−1 =

−s2 (y

k−1 − xk−2 )(rk−1 − yk−1 )
.
2
c (rk−1 − xk−2 ) − s2 (yk−1 − xk−2 )

(37)

(38)
(39)

We prove by induction on k ∈ {1, . . . , m − 1} that Bk > 0 and rk ∈ [3m − 1, 3m + 2]. For
k = 1, B1 = 1 > 0 and r1 = 3m ∈ [3m − 1, 3m + 2]. For 2 ≤ k ≤ m − 1, we have
xk−2 ∈ [0, m − 2], yk−1 ∈ [3m, 3m + 1], and rk−1 ∈ [3m − 1, 3m + 2]. Hence rk−1 − xk−2 ≥ 2m + 1,
yk−1 −xk−2 ≤ 3m+1, so 2(yk−1 −xk−2 ) ≤ 6m+2 < 6m+3 ≤ 3(rk−1 −xk−2 ), and |rk−1 −yk−1 | ≤ 2.
Substituting (c2 , s2 ) = (144/169, 25/169) gives
c2 (rk−1 − xk−2 ) − s2 (yk−1 − xk−2 ) ≥

144 − 32 · 25
213
(rk−1 − xk−2 ) =
(rk−1 − xk−2 ) > 0, (40)
169
338

25 3
so Bk > 0, while the numerator of (39) has magnitude at most 169
· 2 (rk−1 −xk−2 )·2 = 150
338 (rk−1 −
150
xk−2 ). Thus |rk −yk−1 | ≤ 213 < 1, whence rk ∈ (yk−1 −1, yk−1 +1) ⊂ [3m−1, 3m+2] (the singlestep integer inequality is also mechanized in Lean 4 theorem mobius contraction step all m).
⋆ ⊙ D)
b = fm (ym−1 ) := c2 (ym−1 − xm−1 )Qm−1 (xm−2 ) −
At the final step k = m, per(Wm
s2 (ym−1 − xm−2 )Qm−1 (xm−1 ). Since Bm−1 > 0 and rm−1 ≥ 3m − 1 > m − 1 = xm−1 > xm−2 ,
we have Qm−1 (xm−2 ) > Qm−1 (xm−1 ) > 0. Evaluating at the endpoints of (m − 1, 3m) gives
fm (m − 1) = −s2 Qm−1 (m − 1) < 0 and

fm (3m) = c2 (2m + 1)Qm−1 (m − 2) − s2 (2m + 2)Qm−1 (m − 1)

 Qm−1 (m − 1)
> 144(2m + 1) − 25(2m + 2)
> 0.
169

(41)

Since fm is linear in ym−1 with rational coefficients, it has a unique rational root ym−1 ∈
(m − 1, 3m), strictly separated from all xj ∈ {0, . . . , m − 1} and all yk ∈ [3m, 3m + 1). Every
⋆ yield strictly
entry yk − xj is therefore nonzero, so all 2m−1 permutations supported on Wm
⋆ ⊙ D)
b = 0, and hence per(W ⋆ ⊙ D) = 0 by (33). Finally,
nonzero summands in per(Wm
m
⋆
−m
4
4
m−1
Pdist (U2m (Wm )) = 2 (c + s )
= 2−m (21361/28561)m−1 > 0 by Lemma 4.2.
14


Remark 4.5 (Distinction between full-support cancellation and subset-minimality). In Theorem 4.4(ii), exhaustive verification over all 62 nonempty proper subsets confirms that the 6-term
cancellation in U6 (C3 ) is strictly subset-minimal (no nonempty proper subset of summands sums
⋆ of Theorem 4.4(iii), having all
to zero). In contrast, for the fixed-slope Hessenberg family Wm
2m−1 supported permutation summands strictly nonzero and summing to zero does not preclude
accidental zero-sum subsets at large m: indeed, at m = 11 (N = 22), among the 210 = 1024
strictly nonzero summands there exists a 57-element proper subset whose contributions sum
identically to zero (recorded as a regression check in tests/test suite.py). Theorem 4.4(iii)
⋆ and no
therefore proves full-support all-nonzero-term collective cancellation (with connected Wm
prior canceling stage) for all even N = 2m ≥ 4, while subset-minimality is established specifically
for the N = 6 circulant witness of part (ii).

5

Projective Invariance, Cross-Ratio Geometry, and MixedState Rigidity

We conclude our structural classification by characterizing the symmetries of the zero-outputprobability locus and establishing a sharp mixed-state rigidity threshold between N = 4 and
N ≥ 5.
Theorem 5.1 (Projective invariance, balanced obstruction, and mixed-state dichotomy). Let
A ∈ CN ×N be a transition matrix and Hint an internal Hilbert space.
(a) GL(r, C) projective invariance: Let V = span{|ϕ1 ⟩, . . . , |ϕN ⟩} have dimension r, and let
L ∈ GL(V ) be any invertible linear operator. Setting |ϕ̃a ⟩ := L|ϕa ⟩/∥L|ϕa ⟩∥, we have
P (m | n; U, ϕ̃) = 0 ⇐⇒ P (m | n; U, ϕ) = 0.

(42)

Hence the zero locus depends only on the PGL(r, C)-orbit of the ray tuple ([|ϕ1 ⟩], . . . , [|ϕN ⟩]) ∈
(CPr−1 )N .
(b) Cross-ratio law and balanced-splitter obstruction at N = 4: For U4 (α) in (18) with
cos α ̸= 0 and pairwise linearly independent states |ϕ1 ⟩, . . . , |ϕ4 ⟩ ∈ C2 (representing pairwise
distinct projective rays in CP1 ),
P (1 | 1; U4 (α), ϕ) = 0 ⇐⇒ κ(ϕ1 , ϕ4 ; ϕ2 , ϕ3 ) :=

det(ϕ1 , ϕ3 ) det(ϕ4 , ϕ2 )
= tan2 α.
det(ϕ4 , ϕ3 ) det(ϕ1 , ϕ2 )

(43)

In particular, when α ∈ π4 + π2 Z (so all three beam splitters of U4 (α) are balanced 50 : 50),
no pairwise linearly independent four-photon zero exists: P (1 | 1; U4 (π/4), ϕ) = 0 ⇐⇒
det(ϕ1 , ϕ4 ) = 0 or det(ϕ2 , ϕ3 ) = 0.
(c) Mixed-state rigidity dichotomy (N = 4 versus N ≥ 5): Let ρ1 , . . . , ρ4 ∈ D(Hint ) be
independent product mixed states with pairwise-disjoint supports (supp(ρa ) ∩ supp(ρb ) = {0}
for all 1 ≤ a < b ≤ 4, i.e., no common pure ray lies in the intersection of any two supports).
Under ideal detectors, if the output probability vanishes with Pdist (A)P> 0, then all four
states must be pure (rank(ρa ) = 1 for all a = 1, 2, 3, 4) and satisfy dim( 4a=1 supp(ρa )) = 2.
Conversely,
for every N ≥ 5 and any target ranks d5 , . . . , dN ≥ 2, whenever dim Hint ≥
PN
2 + a=5 da , the interferometer UN ∈ SO(N ) of (23) admits independent product states
(ρ1 , . . . , ρN ) with pairwise-disjoint supports, P (1 | 1; UN , ρ) = 0, Pdist (UN ) > 0, and N − 4
strictly mixed photons (rank(ρa ) = da ≥ 2 for 5 ≤ a ≤ N ).
Proof. For (a), because L⊗N : V ⊗N → V ⊗N is invertible and commutes with every slot
permutation Pσ ,
!
N
Y
|Ψ(A, ϕ̃)⟩ =
∥L|ϕa ⟩∥−1 L⊗N |Ψ(A, ϕ)⟩,
(44)
a=1

15


which vanishes if and only if |Ψ(A, ϕ)⟩ = 0.
For (b), the cross-ratio equivalence follows immediately from Proposition 4.1(ii) (pairwise
linear independence guarantees det(ϕ4 , ϕ3 ) det(ϕ1 , ϕ2 ) ̸= 0). When cos2 α = sin2 α = 1/2, the
Plücker identity
det(ϕ1 , ϕ3 ) det(ϕ4 , ϕ2 ) − det(ϕ4 , ϕ3 ) det(ϕ1 , ϕ2 ) = − det(ϕ1 , ϕ4 ) det(ϕ2 , ϕ3 )

(45)

1
reduces (20) to P = 16
|det(ϕ1 , ϕ4 ) det(ϕ2 , ϕ3 )|2 , which vanishes if and only if det(ϕ1 , ϕ4 ) = 0
or det(ϕ2 , ϕ3 ) = 0 (the pre-normalization polynomial version over Z is mechanized in Lean 4
theorem u4 balanced forces indistinguishable).
For (c), let Wa := supp(ρa ) at N = 4 with Wa ∩ Wb = {0} for a ̸= b, and suppose the output
probability vanishes while Pdist (A) > 0. Assume for contradiction that some support, say W1 ,
has dim W1 ≥ 2. Pick any nonzero vectors v2 ∈ W2 , v3 ∈ W3 , v4 ∈ W4 ; since the supports
are pairwise disjoint, v2 , v3 , v4 are pairwise linearly independent, so dim span{v2 , v3 , v4 } ∈
{2, 3}. If dim span{v2 , v3 , v4 } = 3, pick any nonzero v1 ∈ W1 ; then (v1 , v2 , v3 , v4 ) is pairwise
linearly independent with span dimension at least 3 = N − 1, contradicting Theorem 3.4. If
dim span{v2 , v3 , v4 } = 2, set V2 := span{v2 , v3 , v4 }. We cannot have W1 ⊆ V2 , because dim W1 ≥
2 = dim V2 would force W1 = V2 and hence v2 ∈ W1 ∩ W2 , contradicting W1 ∩ W2 = {0}.
Q Thus
there exists v1 ∈ W1 \ V2 , giving a pairwise linearly independent tuple (v1 , v2 , v3 , v4 ) ∈ 4a=1 Wa
of span dimension 3 = N − 1, again contradicting Theorem P
3.4. Hence dim Wa = 1 for all
a = 1, 2, 3, 4, and applying Theorem 3.4 once more forces dim( 4a=1 Wa ) = 2.
P
Conversely, for any N ≥ 5 and any d5 , . . . , dN ≥ 2, whenever dim Hint ≥ 2 + N
a=5 da we
can place photons 1, 2, 3, 4 in the pure states (24) at δ = 0 inside a two-dimensional subspace
span{e1 , e2 } and place each photon a ∈ {5, . . . , N } in a strictly mixed state ρa supported
on a dedicated mutually orthogonal subspace Wa ⊂ span{e1 , e2 }⊥ of dimension da ≥ 2 (for
instance, at N = 5 in C4 , ρ5 = 12 |e3 ⟩⟨e3 | + 12 |e4 ⟩⟨e4 |). All supports are pairwise disjoint, every
Q
pure realization in N
a=1 supp(ρa ) satisfies P (1 | 1; UN , ψ) = 0 by the Stage 1 cancellation in
Theorem 4.3, and Pdist (UN ) = 14 (337/625)N −3 > 0. (We establish existence with N − 4 strictly
mixed photons; we do not claim N − 4 is a universal upper bound over all interferometers.)

Remark 5.2 (Harmonic MUB witness at N = 4). An algebraically minimal companion to the
Pythagorean (3, 4, 5) witness of Theorem 4.3 is the harmonic mutually unbiased
basis quadruple
p
√
|ϕ1 ⟩ = |0⟩, |ϕ2 ⟩ = |1⟩, |ϕ3 ⟩ = |+⟩, |ϕ4 ⟩ = |−⟩ on U4 (α) with cos α = 2/3, sin α = 1/ 3
(tan2 α = 1/2). It satisfies P = 0 and Pdist = 5/36, although it contains orthogonal pairs
(⟨ϕ1 |ϕ2 ⟩ = ⟨ϕ3 |ϕ4 ⟩ = 0). Applying any generic L ∈ GL(2, C) maps this harmonic quadruple via
Theorem 5.1(a) into strictly non-orthogonal quadruples with P = 0 unchanged.

6

Exact Numerical Certificates and Multi-Layer Verification

All general theorems (Theorems 3.2 through 5.1) are proved analytically over arbitrary complex
Hilbert spaces in Sections 2 through 5. To corroborate every finite rational witness, exact
probability, perturbation, regression check, and core integer algebraic identity independently,
the companion public repository (Appendix A) provides four complementary computational and
formal artifacts with explicitly bounded scope.
Table 1 collects the finite rational witnesses √
certified by verify/verify zero float.py
(using only Python exact Fraction and exact Q( 2) arithmetic, passing an automated AST
audit with zero float literals, zero float/complex coercions, and zero floating-point library
imports). The exact scope split across computational and formal layers is as follows:
 verify/verify zero float.py (exact rational finite checks): certifies all nine rows of
Table 1, full 4! = 24, 5! = 120, and 6! = 720 permutation state sums, the five-photon Stage 2
288 10
2267
averaging identity 337
625 − 625 · 22 = 6875 , strict partial indistinguishability across all 30 pairs

16


Table 1: Exact rational certificates verified by verify/verify zero float.py (pure exact
Fraction/QSqrt2, AST audit (0, 0, 0)) and independently cross-checked at 60-digit precision by
verify/hp check.py (HP ALL PASS).
Family

Parameters

P (1 | 1)

Pdist

Key exact witness / perturbation

Family I (N = 4, r = 2)
Family I Anti-HOM
Family I Harmonic
Family II (N = 5, r = 3)
Family II (N = 6)
Family II (N = 7)
Family III (N = 6, r = 2)
Family III (N = 8, r = 2)
Family III (N = 10, r = 2)

c = 4/5, s = 3/5
v4 = v1 = (1, 0)
c2 = 2/3, s2 = 1/3
U5 ∈ SO(5)
U6 ∈ SO(6)
U7 ∈ SO(7)
C3 ∈ SO(3, Q)
W4⋆ (5, 12, 13)
W5⋆ (5, 12, 13)

0
3969/256250
0
0
0
0
0
0
0

337/2500
337/2500
5/36
113569/1562500
38272753/976562500

κ = 9/16; P4 (1) = 1/631250
Identical pair revives P > 0
MUB quadruple, κ = 1/2
P5 (1) = 2267/4339843750
per(W3 ) = 49/625 > 0
per(W4 ) = 343/15625 > 0
y3 = 57/44; 6 terms, 62 subsets
y3 = 60049398/18845291
16/16 nonzero supported terms

12897917761
610351562500

51337/941192
9746860268881
372769361959696
208202682203567041
21293331493861754912

(N, r) with 4 ≤ N ≤ 12 (r = 2) and 5 ≤ N ≤ 10 (3 ≤ r ≤ N − 2), exhaustive 62-subset
minimality of C3 at N = 6, the N = 22 (m = 11) 57-term subset regression identity of
Remark 4.5, Hessenberg recurrences for m ≤ 6, Möbius contraction steps for m = 2, . . . , 7,
and GL(2, Q) invariance.
 verify/hp check.py (numerical corroboration, not a universal proof): independently crosschecks all Table 1 rational values plus irrational-angle cross-ratio zeros and 10−12 perturbations at 60-digit mpmath precision.
 tests/test suite.py (finite regression tests): runs 11 adversarial pytest -W error checks
covering negative controls for Theorems 3.2, 3.4 (collision-free and bunched (2, 1) outputs),
and 5.1(b), strict partial indistinguishability through N = 12 (r = 2), exhaustive 62-subset
minimality at N = 6, the N = 22 proper-subset regression check, and the two-photon
scope-boundary examples of Remark 3.3.

Table 2: Exact scope of the 12 integer-level lemmas and witnesses mechanized in the standalone Init-only Lean 4.36.0 formalization, compiled with strict warnings-as-errors and audited
for axiom dependencies. All 12 statements depend only on standard constructive axioms
⊆ {propext, Quot.sound}.
Lean Theorem
plucker identity int
gl2 det covariance
sign sector obstruction 3x3
n3 codim1 zero implies all paths zero
u4 orthogonality all cs
u4 permanent and pdist all cs
u4 output exact all states
u4 zero iff cross ratio
u4 balanced forces indistinguishable
u4 pythagorean witness and fragility
w3 circulant n6 collective zero
mobius contraction step all m

Formalized Scope (over Z)
∈ Z2 (poly. id.)

∀v1 ..v4
∀L ∈ M2 (Z), u, v ∈ Z2 (poly.)
∀B ∈ M3 (Z), C (bπ = sgn(π)C)
∀B ∈ M3 (Z), c1 , c2 ̸= 0
∀c2 + s2 = r2 (M4T M4 = 2r2 I4 )
∀c, s, r ∈ Z (per(M4 ) = 0, Pdist )
∀c, s, r, v1 ..v4 , b ∈ {0, 1}4
∀r ̸= 0, v1 ..v4 ∈ Z2 (16 amps.)
∀c2 = s2 ̸= 0, r ̸= 0 (pre-norm.)
∀δ ∈ Z (c = 4, s = 3, r = 5)
b
Concrete witness (7C3 , 44D)
∀m ≥ 2, q > 0, R, Y, X (local step)

Paper Result

Axioms

Thm. 5.1(b)
Thm. 5.1(a)
Thm. 3.4 core
Thm. 3.4 (N = 3)
Prop. 4.1(i)
Prop. 4.1(i)
Prop. 4.1(ii)
Thm. 5.1(b)
Thm. 5.1(b)
Thm. 4.3 (N = 4)
Thm. 4.4(ii)
Thm. 4.4(iii)

propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext
propext, Quot.sound

Table 2 explicitly delineates the boundary between mechanized Lean 4 lemmas and analytic
proofs in this manuscript. The standalone Lean file mechanizes twelve integer-domain algebraic
identities, implications, local contraction inequalities, and one concrete witness (note that
u4 balanced forces indistinguishable states the polynomial balanced obstruction prior to
unit-circle normalization, since c2 = s2 =
̸ 0 has no nonzero integer solution to c2 + s2 = r2 , while
universal integer polynomial identities extend to C by standard polynomial identity transfer). By
contrast, all complex Hilbert-space arguments, arbitrary-N inductions, the complete codimensionone tensor expansion for general N , the full Möbius recurrence and root-existence proof for all
17


m, mixed-state support continuity, and pairwise-distinctness proofs are established analytically
in Sections 2 through 5 and are not mechanized in Lean.

7

Conclusion

We have completely resolved Shchesnovich’s 2015 zero-output-probability conjecture within the
standard regime of independent (pure or product-mixed) internal-state preparations and ideal
photon-number-resolving detectors across all photon numbers N ≥ 2 and all internal-state span
dimensions r ∈ {1, . . . , N }, thereby also unconditionally refuting the unrestricted conjecture.
While the weaker necessary implication P = 0 ⇒ Pindist = 0 holds throughout this regime
(Theorem 3.2) and the full conjecture holds for all pure states with r ≥ N − 1 (or r = 1)
and unconditionally for all N ≤ 3 (Theorem 3.4), both clauses of the conjecture fail for every
(N, r) with N ≥ 4 and 2 ≤ r ≤ N − 2 (Theorems 4.3 and 4.4). The mechanism behind this
sharp phase transition is purely algebraic: at r = N − 1, the evaluation kernel for a tuple
with unique dependence support of size k ∈ {3, . . . , N } decomposes into N !/k! coset copies
of the one-dimensional sign sector of Sk , each obstructed by the 3 × 3 parity contradiction
(C ′ )3 = −(C ′ )3 ; once r ≤ N − 2, multi-dimensional hook sectors open up in the kernel of V ⊗N ,
allowing three elementary beam splitters to enforce exact destructive interference between strictly
partially distinguishable photons governed by the projective cross-ratio on the Bloch sphere.

A

Reproducibility and Verification Artifacts

The complete, self-contained verification suite, Lean 4.36.0 formalization, figure generation
scripts, and LaTeX source are publicly archived under the MIT License (release tag v1.1) at:
https://github.com/lluiseriksson/shchesnovich-zero-probability-resolution
Every computational and formal check summarized in Section 6 can be reproduced deterministically from the repository root via the following commands:
1. Exact zero-float rational verification and AST audit:
python verify/ast_audit.py verify/verify_zero_float.py
python verify/verify_zero_float.py
Expected output: (0, 0, 0) from the AST audit, followed by VERIFY ZERO FLOAT ALL PASS,
writing verify/manifest.json.
2. 60-digit high-precision numerical cross-check:
python verify/hp_check.py
Expected output: HP ALL PASS.
3. Adversarial unit and regression tests (strict warnings-as-errors):
pytest -W error -v tests/test_suite.py
Expected output: 11 passed in under 1 second.
4. Standalone Init-only Lean 4.36.0 formalization and axiom audit:

18


cd lean
lean -DwarningAsError=true -o ShchesnovichZeroProb.olean \
ShchesnovichZeroProb.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean

Expected output: zero warnings, zero errors, and all 12 theorems depending strictly on
axioms ⊆ {propext, Quot.sound}.
5. Manuscript figures, TeX parity audit, and multi-pass PDF build:
python verify/make_figures.py
python verify/check_tex_parity.py
cd paper && pdflatex -interaction=nonstopmode main.tex \
&& pdflatex -interaction=nonstopmode main.tex \
&& pdflatex -interaction=nonstopmode main.tex

References
[1] C. K. Hong, Z. Y. Ou, and L. Mandel, “Measurement of subpicosecond time intervals
between two photons by interference,” Phys. Rev. Lett. 59, 2044 (1987).
[2] M. C. Tichy, H.-T. Lim, Y.-S. Ra, F. Mintert, Y.-H. Kim, and A. Buchleitner, “Four-photon
indistinguishability transition,” Phys. Rev. A 83, 062111 (2011).
[3] M. C. Tichy, K. Mayer, A. Buchleitner, and K. Mølmer, “Stringent and efficient assessment
of Boson-Sampling devices,” Phys. Rev. Lett. 113, 020502 (2014).
[4] V. S. Shchesnovich, “Partial indistinguishability theory for multiphoton experiments in
multiport devices,” Phys. Rev. A 91, 013844 (2015); arXiv:1410.1506.
[5] V. S. Shchesnovich, “Tight bound on the trace distance between a realistic device with
partially indistinguishable bosons and the ideal BosonSampling,” Phys. Rev. A 91, 063842
(2015); arXiv:1501.00850.
[6] M. C. Tichy, “Sampling of partially distinguishable bosons and the relation to the multidimensional permanent,” Phys. Rev. A 91, 022316 (2015); arXiv:1410.7687.
[7] C. Dittel, G. Dufour, M. Walschaers, G. Weihs, A. Buchleitner, and R. Keil, “Totally destructive many-particle interference,” Phys. Rev. Lett. 120, 240404 (2018); arXiv:1801.07014.
[8] C. Dittel, G. Dufour, M. Walschaers, G. Weihs, A. Buchleitner, and R. Keil, “Totally
destructive interference for permutation-symmetric many-particle states,” Phys. Rev. A 97,
062116 (2018).
[9] B. Seron, L. Novo, and N. J. Cerf, “Boson bunching is not maximized by indistinguishable
particles,” Nature Photonics 17, 702 (2023).
[10] M. E. O. Bezerra and V. S. Shchesnovich, “Families of bosonic suppression laws beyond the
permutation symmetry principle,” New J. Phys. 25, 093047 (2023); arXiv:2301.02192.

19
