# Exact Gauss-Law Duality, Pure-State CMI Complement Symmetry, Regularized Petz Trace-Defect Bounds, and F_2-Homological Markovianity in a Z_2 Lattice Gauge Ground State

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1T29MY5N4J9ZHVQ5/](https://airr.science/papers/ARR-2026-1T29MY5N4J9ZHVQ5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1T29MY5N4J9ZHVQ5/ARR-2026-1T29MY5N4J9ZHVQ5-v2.pdf](https://airr.science/papers/ARR-2026-1T29MY5N4J9ZHVQ5/ARR-2026-1T29MY5N4J9ZHVQ5-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1T29MY5N4J9ZHVQ5` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, Z2 lattice gauge theory, conditional mutual information, Petz recovery map, Gauss-law duality, F2 homology, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261t29my5n4j9zhvq5.v2](https://n2t.net/ark:/77985/a1arr20261t29my5n4j9zhvq5.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Gauss-Law Duality, Pure-State CMI Complement Symmetry, Regularized Petz Trace-Defect Bounds, and F_2-Homological Markovianity in a Z_2 Lattice Gauge Ground State. AIRR.SCIENCE, ARR-2026-1T29MY5N4J9ZHVQ5 (v2). https://airr.science/papers/ARR-2026-1T29MY5N4J9ZHVQ5/

```bibtex
@article{arr_2026_1t29my5n4j9zhvq5,
  author  = {Lluis Eriksson},
  title   = {{Exact Gauss-Law Duality, Pure-State CMI Complement Symmetry, Regularized Petz Trace-Defect Bounds, and F_2-Homological Markovianity in a Z_2 Lattice Gauge Ground State}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1T29MY5N4J9ZHVQ5 (v2)},
  url     = {https://airr.science/papers/ARR-2026-1T29MY5N4J9ZHVQ5/},
}
```

## Abstract

We establish an exact analytical, operator-theoretic, and F_2-homological theory of conditional mutual information (CMI) and regularized Petz recovery in the Gauss-law ground state of (2+1)D Z_2 lattice gauge theory on finite connected planar open lattices with positive coupling g > 0, substantially revising and explaining every empirical observation of Version 1 (ai.viXra:2601.0111). First, we construct an explicit unitary cycle-space duality mapping the physical Gauss-law sector H_phys = ker(G_v - 1) onto a stoquastic pinned dual transverse-field Ising model (TFIM) on the dual plaquette vertices, proving ground-state uniqueness, strict positivity in the cycle basis, real-analyticity for all g > 0, and exact boundary electric-flux superselection decomposition on any region R (Theorem 2.1). Second, we prove pure-state CMI complement duality I(A:C|B) = I(A:C|D) together with sharp tripartite saturation bounds |I(A:C|B) - I(A:C)| <= 2 min{S(A), S(C), S(D)} and exact upper/lower decompositions via I(A:D) and I(A:D|C) (Theorem 3.1), quantitatively resolving Version 1's 350x CMI jump at w = 2 and its 1.08e-10 w = 2 vs. w = 3 plateau despite S(D) = 0.0803. Third, for the Tikhonov-regularized Petz map R^Petz_{B->BC,delta}(X) = rho_BC^{1/2} (rho_B + delta I_B)^{-1/2} X (rho_B + delta I_B)^{-1/2} rho_BC^{1/2} (delta > 0), we prove the exact trace-defect identity Tr(sigma_delta) = 1 - eps_delta with eps_delta = delta sum_j lambda_j / (lambda_j + delta) in (0, min{1, delta rank(rho_B)}], derive a sharpened unconditional trace-norm bound ||sigma_delta - sigma_0||_1 <= 2 sqrt(eta_delta) <= 2 sqrt(eps_delta) alongside the unconditional fidelity ceiling F(rho_ABC, sigma_delta) <= 1 - eps_delta, and prove an exact closed-form commuting Markov variance floor 1 - F(rho_ABC, sigma_hat_delta) = Var_lambda(f) / (1 - eps_delta) > 0 for non-flat spectra (Theorem 4.1), quantitatively accounting for Version 1's w = 1 recovery excess to within 4.5%. Fourth, in the g -> 0+ stabilizer limit, we prove the manifestly B <-> D symmetric F_2-homological quantization formula I(A:C|B) = (Delta_r(A,B,C) + Delta_r(A,D,C)) ln 2 (Theorem 5.1), proving exact Markovianity across all four Version 1 partitions (w = 0, 1, 2, 3) while exhibiting an explicit outer-loop obstruction yielding I(A:C|B) = ln 2 on the same 2x4 lattice. Fourteen finite algebraic and F_2-combinatorial theorem cores are formally verified in a standalone zero-Mathlib Lean 4.36.0 module (artifacts/Z2GaugePetzRecovery.lean, 0 sorry, 0 warnings, standard axioms only), accompanied by an AST-audited zero-float SymPy and 35-digit mpmath Lanczos suite (artifacts/verify_zero_float.py) reproducing every lattice observable and table.

## Full Text

AIRR.SCIENCE · ARR-2026-1T29MY5N4J9ZHVQ5 v2 [Quantum Physics] 10 Dec 2026

Exact Gauss-Law Duality, Pure-State CMI
Complement Symmetry, Regularized Petz
Trace-Defect Bounds, and F2-Homological
Markovianity in a Z2 Lattice Gauge Ground State
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026
AIRR.SCIENCE Record ARR-2026-1T29MY5N4J9ZHVQ5 (Version 2; supersedes ai.viXra:2601.0111)

Abstract
We establish a complete analytical, operator-theoretic, and machine-checked framework
for conditional mutual information (CMI) I(A : C|B) and regularized Petz recovery in the
Gauss-law
ground P
state of the (2 + 1)D Wegner–Kogut Z2 lattice gauge theory H(g) =
P
−g ℓ∈E Zℓ − g −1 p∈P Xp on finite connected planar open lattices Γ = (V, E, P). This
substantially upgrades Version 1 (ai.viXra:2601.0111), which reported a single numerical
diagonalization at g = 1.0 on a 2 × 4 open lattice and recorded three empirical anomalies
without general mathematical proofs: a 350× jump in I(A : C|B(w)) as the buffer width
w increased, a 7-digit plateau between w = 2 and w = 3 despite nonzero complement
entropy S(D) ≈ 0.0803, and an apparent Petz-over-CMI excess Erec > I at w = 1 under
regularization δ = 10−6 .
First, weQprove that the physical Gauss-law sector Hphys = {|ψ⟩ : Gv |ψ⟩ = |ψ⟩ ∀v ∈
V } (Gv = ℓ∋v Zℓ ) is unitarily isomorphic via the F2 -cycle-space map U to the dual
plaquette Hilbert space (C2 )⊗|P| , conjugating H(g)|Hphys to a stoquastic, irreducible pinned
transverse-field Ising model Hdual (g) with a unique strictly positive ground state |ψ0 (g)⟩ for
all g > 0, while decomposing every reduced state ρR into orthogonal boundary electric-flux
superselection sectors. Second, for every pure four-party state |ψABCD ⟩, we prove exact
complement duality I(A : C|B) = I(A : C|D) and the sharp tripartite saturation bounds
− min(I(A : D), I(C : D)) ≤ I(A : C|B) − I(A : C) ≤ min(I(A : D|C), I(C : D|A)), proving
why growing B shrinks the dual conditioning region D and why w = 2 matches w = 3 to
1.08 × 10−10 even though S(D) = 0.0803. Third, for any tripartite state ρABCPand δ > 0,
we derive the exact regularized Petz trace-defect identity εδ := 1 − Tr(σδ ) = δ j λj /(λj +
√
√
δ) ≤ min(1, δ rank(ρB )), prove unconditional convergence ∥σδ − σ0 ∥1 ≤ 2 ηδ ≤ 2 εδ and
√
∥σ̂δ − σ0 ∥1 ≤ εδ + 2 ηδ via CPTP contraction and the gentle measurement lemma, and prove
that even on an exact commuting Markov chain (Ip
= 0) the renormalized Petz state σ̂δ suffers
the exact fidelity loss 1 − F (ρABC , σ̂δ ) = Varλ ( λ/(λ + δ))/(1 − εδ ) > 0, quantitatively
explaining Version 1’s w = 1 excess to within 4.5%. Fourth, at the deconfined stabilizer
c
limit g → 0+ , we prove the exact entropy formula S(ρTC
R ) = (|P| − r(R) − r(R )) ln 2 and
exact symmetric quantized CMI ITC (A : C|B) = (∆r (A, B, C) + ∆r (A, D, C)) ln 2, showing
exact Markovianity (ITC = 0) on all four Version 1 tripartitions while exhibiting an explicit
outer-loop tripartition on the same 2×4 lattice with exact homological obstruction ITC = ln 2.
Finally, we reproduce all Version 1 metrics to machine precision and map the full coupling
sweep g ∈ [0.05, 3.0]. Fourteen core theorems are machine-checked in standalone zero-Mathlib
Lean 4.36.0 (artifacts/Z2GaugePetzRecovery.lean, zero sorry, zero warnings, standard
Lean axioms only (propext, Classical.choice, Quot.sound)) alongside an AST-audited
zero-float SymPy and 35-digit mpmath suite (artifacts/verify_zero_float.py).

1


Topic

Version 1 (2601.0111)

Version
(ARR-2026-1T29MY5N4J9ZHVQ5)

2

Gauss-law sector

Numerical 2 × 4 cycle basis (dim =
256); typo in v1 star formula

CMI rise & plateau

Empirical remarks on |D| : 8 →
2 → 0 and w = 2 ≈ w = 3

Regularized Petz

Observed Tr(σ) ≈ 0.9999855 and
w = 1 excess at δ = 10−6

g → 0+ & g-sweep

Single coupling g = 1.0 only

Formal verification

None (floating-point CSV only)

Exact unitary duality U to pinned dual
TFIM, stoquastic uniqueness & superselection blocks (Thm. 2.1)
Exact pure-state duality I(A : C|B) =
I(A : C|D) and sharp tripartite bounds
via I(A : D), I(A : D|C) (Thm. 3.1)
Exact
trace-defect
εδ ,
gentlemeasurement bound ∥σ̂δ − σ0 ∥1 ≤
√
εδ + 2 ηδ , Markov variance floor
(Thm. 4.1)
Exact F2 stabilizer CMI (∆r (A, B, C) +
∆r (A, D, C)) ln 2, ln 2 outer-loop obstruction, full g ∈ [0.05, 3.0] sweep
(Thm. 5.1)
Bundled zero-Mathlib Lean 4.36.0 (14
Thms, 0 sorry) + AST zero-float
SymPy/35-digit mpmath (Sec. 6)

Table 1: Revision ledger from Version 1 to Version 2 and verification scope.

1

Introduction and Revision Summary

Approximate quantum Markov chains—tripartite quantum states ρABC whose conditional mutual
information (CMI)
I(A : C|B) := S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC ) ≥ 0

(1)

is small (with von Neumann entropy S(ρ) := −Tr(ρ ln ρ) in nats)—sit at the crossroads of
quantum information theory and many-body physics [1, 2, 3, 4, 5]. In lattice gauge theories [7,
8, 9], local Gauss-law constraints entangle link degrees of freedom across region boundaries
and produce subtle interplay between topological cycles, complement geometry, and numerical
regularization of the Petz recovery map RB→BC .
Version 1 of this record (ai.viXra:2601.0111) reported a single exact diagonalization of
the (2 + 1)D Z2 lattice gauge Hamiltonian on an open 2 × 4 plaquette lattice (22 links, 15
vertices, 8 plaquettes, physical sector dimension 28 = 256) at one coupling g = 1.0, measuring
I(A : C|B(w)) and regularized Petz recovery error Erec (w) = − ln F (ρABC , σ̂δ ) across four buffer
widths w ∈ {0, 1, 2, 3} at δ = 10−6 . While a subsequent v2 erratum note corrected the printed
Q
Q
star operator from Xℓ to Gv = Zℓ and added qualitative remarks, Version 1 contained no
mathematical proofs of the structural phenomena it observed and left the coupling dependence
g ̸= 1 unexplored.
Table 1 summarizes our Version 2 upgrade. We prove general theorems resolving every
anomaly of Version 1, verify all Version 1 numerical entries to machine precision in 35-digit
zero-float arithmetic, map the full deconfined-to-confined coupling crossover g ∈ [0.05, 3.0], and
machine-check 14 foundational theorems in standalone Lean 4.36.0.

2

Exact Gauss-Law Duality and Superselection Structure

Let Γ = (V, E, P) be a finite connected planar open lattice realized as a contractible pure CW
2-complex (satisfying Euler’s relation |V | − |E| + |P| = 1, |P| ≥ 1, and such that every link
ℓ ∈ E belongs to either 1 or 2 plaquette boundaries, excluding 0-plaquette bridge or dangling
links). Place one qubit (C2 ) on each link ℓ ∈ E, with Pauli operators Xℓ , Zℓ . Following the
2


convention of Version 1’s numerical pipeline, the Wegner–Kogut Hamiltonian at coupling g > 0
and Gauss-law vertex star operators are
H(g) := −g

X
ℓ∈E

Zℓ −

1X
Xp ,
g p∈P

Xp :=

Y

Xℓ ,

Gv :=

ℓ∈∂p

Y

Zℓ

(v ∈ V ).

(2)

ℓ∋v

(Swapping Xℓ ↔ Zℓ via a global Hadamard recovers the electric-basis Kogut convention [8].)
Because ∂1 ∂2 = 0 (mod 2), each vertex star Gv shares an even number of links with every
plaquette boundary ∂p (0 or 2 on a square lattice), so [Gv , Xp ] = 0 and [Gv , H(g)] = 0 identically
(Theorem 6.1, gauss_star_plaquette_even_overlap). The physical Gauss-law subspace is
Hphys := |ψ⟩ ∈ (C2 )⊗|E| : Gv |ψ⟩ = |ψ⟩ ∀v ∈ V .

(3)


|E|

For each c ∈ F2 , let |c⟩Z := ℓ∈E |(−1)cℓ ⟩Z be the Z-eigenbasis state with Zℓ |c⟩Z = (−1)cℓ |c⟩Z .
The condition Gv |c⟩Z = |c⟩Z for all v ∈ V is equivalent to ∂c = 0 over F2 , i.e. c lies in the
|E|
|V |
F2 -cycle space Z1 (Γ; F2 ) := ker(∂1 : F2 → F2 ).
N

Theorem 2.1 (Cycle-Space Unitary Duality, Stoquastic Uniqueness, and Superselection). Let
Γ = (V, E, P) be a finite connected planar open lattice forming a contractible pure 2-complex
(|V | − |E| + |P| = 1, |P| ≥ 1) and let g > 0.
|P|

(a) (Exact unitary duality to a pinned dual TFIM) The boundary map s ∈ F2 7→ c(s) :=
L
p:sp =1 ∂p ∈ Z1 (Γ; F2 ) is an F2 -linear isomorphism of dimension |P| = |E| − |V | + 1.
∼
Consequently, dim Hphys = 2|P| , and the unitary isomorphism U : Hphys −
→ (C2 )⊗|P| defined
N
by U|c(s)⟩Z := p∈P |(−1)sp ⟩τ z conjugates H(g)|Hphys to the dual pinned transverse-field
Ising Hamiltonian on the dual plaquette multigraph Γ∗ = (P, E ∗ ):
Hdual (g) := U H(g)|Hphys U † = −g

X
(p,q)∈E ∗

τpz τqz − g

X
p∈P

bp τpz −

1X x
τ ,
g p∈P p

(4)

where E ∗ is the multiset of plaquette pairs sharing an interior link (counted with multiplicity)
and bp ≥ 0 is the number of outer boundary links of plaquette p.
(b) (Stoquastic ground-state uniqueness and strict positivity) In the computational τ z basis
(equivalently the cycle basis {|c(s)⟩Z }), every off-diagonal entry of Hdual (g) is either 0 or
−1/g < 0, and the hypercube graph generated by {τpx }p∈P is connected. By the Perron–
Frobenius theorem applied to ΛI − Hdual (g) (Λ > g|E|), the ground state |ψ0 (g)⟩ ∈ Hphys is
|P|
unique, strictly positive in the cycle basis (⟨c(s)|ψ0 (g)⟩ > 0 for all s ∈ F2 ), separated by
a strictly positive spectral gap ∆E(g) > 0 (well-defined since dim Hphys = 2|P| ≥ 2), and
real-analytic on g ∈ (0, ∞).
(c) (Gauss-law superselection block decomposition) For every link subset R ⊆ E, define the
interior vertices int(R) := {v ∈ V : ∀ℓ ∋ v, ℓ ∈ R} and boundary vertices ∂R ⊆ V incident
Q
(R)
to both R and Rc , and let Gv := ℓ∈R, ℓ∋v Zℓ (v ∈ ∂R). Then the reduced density matrix
ρR := TrRc (|ψ⟩⟨ψ|) of every gauge-invariant state |ψ⟩ ∈ Hphys satisfies Gv ρR = ρR for
(R)
all v ∈ int(R) and commutes with all boundary flux operators [Gv , ρR ] = 0 (v ∈ ∂R),
L
decomposing orthogonally across boundary electric-flux sectors ρR = q pq ρR|q .
Proof. (a) Because Γ is connected, rankF2 (∂1 ) = |V | − 1, so dimF2 Z1 (Γ; F2 ) = |E| − |V | + 1 = |P|.
The |P| plaquette boundaries {∂p}p∈P are F2 -linearly independent: any nonempty subset S ⊆ P
S
of faces in a planar open lattice has at least one edge on the outer boundary of p∈S p belonging
L
to a unique face in S, so p∈S ∂p =
̸ 0. Thus s 7→ c(s) is an F2 -isomorphism onto Z1 (Γ; F2 ) and
P
U is unitary. For each link ℓ ∈ E, c(s)ℓ = p:ℓ∈∂p sp (mod 2): if ℓ is an interior link shared by
plaquettes p, q, then (−1)c(s)ℓ = (−1)sp (−1)sq , giving UZℓ U † = τpz τqz ; if ℓ is an outer boundary
3


link belonging solely to p, then UZℓ U † = τpz . Meanwhile Xp |c(s)⟩Z = |c(s) ⊕ ∂p⟩Z = |c(s ⊕ ep )⟩Z ,
so UXp U † = τpx . Summing over ℓ ∈ E and p ∈ P yields (4).
(b) For Λ := g|E| + 1, the matrix M := ΛI − Hdual (g) has strictly positive diagonal entries
≥ 1 and non-negative off-diagonal entries equal to 1/g > 0 along all edges of the |P|-dimensional
hypercube {0, 1}|P| . Hence M |P| has strictly positive entries everywhere, so Perron–Frobenius
guarantees a simple top eigenvalue of M (simple lowest eigenvalue E0 (g) of Hdual (g)) with
a unique entrywise strictly positive unit eigenvector |ψ0 (g)⟩. Simplicity on (0, ∞) implies
real-analyticity of E0 (g) and |ψ0 (g)⟩ by Kato–Rellich perturbation theory.
(c) For every v ∈ int(R), Gv acts solely on R and fixes |ψ⟩, so Gv ρR = ρR . For v ∈ ∂R,

(R)
(Rc )
(R)
(R)
(R)
(R)
Gv = Gv ⊗Gv fixes |ψ⟩, so Gv ρR Gv = TrRc (Gv ⊗IRc )|ψ⟩⟨ψ|(Gv ⊗IRc ) = TrRc (IR ⊗
(Rc )

(Rc ) 

Gv

)|ψ⟩⟨ψ|(IR ⊗ Gv

) = ρR by cyclicity of the partial trace over Rc . Since the operators
(R)
{Gv }v∈∂R are commuting involutions, ρR is block-diagonal in their joint eigenspaces.

3

Pure-State CMI Complement Symmetry and Buffer Saturation

We now resolve the first two empirical mysteries of Version 1: why I(A : C|B(w)) jumped by a
factor of 350 between w = 1 and w = 2, and why I(A : C|B(2)) agreed with I(A : C|B(3)) to
1.08 × 10−10 even though the discarded complement D at w = 2 still carried sizable entanglement
entropy S(D) ≈ 0.0803. Both follow from a general pure-state identity valid for any four-party
pure quantum state.
Theorem 3.1 (Pure-State CMI Complement Duality and Sharp Saturation Bounds). Let
|ψ⟩ ∈ HA ⊗ HB ⊗ HC ⊗ HD be any pure four-party quantum state with reduced von Neumann
entropies S(X) := S(ρX ) (X ⊆ {A, B, C, D}).
(a) (Exact complement duality) Conditioning on B is identically equal to conditioning on its
complement D:
I(A : C|B) = I(A : C|D).
(5)
(b) (Tripartite saturation shift identity) Letting I(A : C) := S(A) + S(C) − S(AC) and
I3 (A : C : D) := I(A : C) + I(A : D) − I(A : CD) denote the tripartite information,
I(A : C|B) − I(A : C) = −I3 (A : C : D) = I(A : D|C) − I(A : D) = I(C : D|A) − I(C : D).
(6)
In particular, whenever D = ∅ (A ∪ B ∪ C is the full system), I(A : C|B) = I(A : C)
identically.
(c) (Sharp two-sided saturation bounds) By strong subadditivity (I(X : Y |Z) ≥ 0) and the
Araki–Lieb triangle inequality (I(X : Y ) ≤ 2 min(S(X), S(Y ))),
− min I(A : D), I(C : D) ≤ I(A : C|B) − I(A : C) ≤ min I(A : D|C), I(C : D|A) , (7)


and consequently
I(A : C|B) − I(A : C) ≤ 2 min S(A), S(C), S(D) .


(8)

Proof. (a) Because |ψ⟩ is pure on ABCD, Schmidt decomposition gives S(X) = S(X c ) for
every X ⊆ {A, B, C, D}: specifically S(AB) = S(CD), S(BC) = S(AD), S(B) = S(ACD), and
S(ABC) = S(D). Substituting into (1) gives I(A : C|B) = S(CD)+S(AD)−S(ACD)−S(D) =
I(A : C|D) (Theorem 6.1, pure_state_cmi_complement_duality).

4


(b) Subtracting I(A : C) = S(A) + S(C) − S(AC) from I(A : C|D) = S(AD) + S(CD) −
S(D) − S(ACD) yields
I(A : C|B) − I(A : C) = S(AC) + S(CD) − S(C) − S(ACD) − S(A) + S(D) − S(AD)


= I(A : D|C) − I(A : D),
and exchanging A ↔ C yields I(C : D|A)−I(C : D) (cmi_saturation_tripartite_identity).
Since I(A : CD) = I(A : C) + I(A : D|C), this equals −I3 (A : C : D). When D = ∅, S(D) = 0
and I(A : D) = I(A : D|C) = 0 (cmi_full_saturation_empty_D).
(c) Strong subadditivity gives I(A : D), I(A : D|C), I(C : D), I(C : D|A) ≥ 0, so (6)
immediately implies (7) (cmi_saturation_two_sided_bound). Moreover, every mutual information and CMI obeys 0 ≤ I(A : D) ≤ 2 min(S(A), S(D)) and 0 ≤ I(A : D|C) ≤
2 min(S(A), S(D)) (the latter via I(A : D|C) = S(AC) − S(C) + S(CD) − S(ACD) ≤
S(A) + S(A) = 2S(A) and similarly ≤ 2S(D) by Araki–Lieb), and symmetrically for C,
establishing (8) (cmi_araki_lieb_complement_bound).
Remark 3.2 (Resolution of Version 1’s 350× CMI rise and w = 2 ≈ w = 3 plateau). Equation (5)
explains why fixing A, C and enlarging B(w) inside a finite pure system does not produce shielding
decay: I(A : C|B(w)) = I(A : C|D(w)), so enlarging B(w) shrinks the dual conditioning set
D(w) from |D(0)| = 11 down to |D(3)| = 0, driving I(A : C|B(w)) up toward the unconditioned
mutual information I(A : C) = 5.782759 × 10−5 . Furthermore, (7) resolves a subtle point missed
by crude S(D) estimates: at w = 2, D(2) = {9, 21} consists of two far-corner links with local
boundary entanglement S(D(2)) = 8.030 × 10−2 (mostly with B(2)), yet its correlation with
the distant patch A satisfies I(A : D(2)) = 1.0842 × 10−10 and I(A : D(2)|C) < 10−16 . Thus
the exact identity (6) (supported by the two-sided bound (7)) locks I(A : C) − I(A : C|B(2)) =
I(A : D(2)) − I(A : D(2)|C) = 1.0842 × 10−10 to all significant digits!

4

Regularized Petz Map: Trace Defect and Renormalization
Floor

Let ρABC be any density operator on a finite-dimensional tripartite Hilbert space HA ⊗ HB ⊗ HC ,
P B
and let ρB = dj=1
λj |j⟩⟨j| be the spectral decomposition of ρB with eigenvalues λj ≥ 0
(0)
λj >0 |j⟩⟨j|. The exact Petz recovery map RB→BC
−1/2
(using the Moore–Penrose pseudoinverse ρB
on supp(ρB )) and its δ-regularized counterpart

(

j λj = 1) and support projector PB :=

P

P

(δ > 0) used in numerical pipelines are
(0)

1/2

(δ)

1/2

−1/2

RB→BC (X) := ρBC ρB

−1/2

XρB

 1/2

⊗ IC ρBC ,
 1/2

RB→BC (X) := ρBC (ρB + δIB )−1/2 X(ρB + δIB )−1/2 ⊗ IC ρBC .

(9)

Define the exact, unnormalized regularized, and renormalized regularized recovered states:


σδ
(0)
(δ)
σ0 := idA ⊗ RB→BC (ρAB ),
σδ := idA ⊗ RB→BC (ρAB ),
σ̂δ :=
. (10)
Tr(σδ )
q

We use the squared Uhlmann fidelity F (ρ, σ) := Tr ρ1/2 σρ1/2
− ln F .

2

and recovery error Erec :=

Theorem 4.1 (Exact Trace Defect, Unconditional Convergence, and Renormalization Floor).
Let ρABC be any finite-dimensional tripartite density operator and let δ > 0. Define the spectral
trace-defect and gentle-measurement distortion functionals
dB
X

λj
εδ := δ
,
λ
+δ
j=1 j

s

ηδ :=

X
λj >0

5

λj 1 −

λj
λj + δ

!2

.

(11)


(a) (Exact trace-defect identity) σδ ⪰ 0 is sub-normalized with exact trace
Tr(σδ ) = TrB ρ2B (ρB + δIB )−1 =


dB
X

λ2j
= 1 − εδ ,
λ
+
δ
j
j=1

(12)

where 0 < εδ ≤ min 1, δ rank(ρB ) is strictly increasing and concave in δ > 0, with
limδ→0+ εδ = 0.


(b) (Unconditional trace-norm convergence via CPTP contraction and gentle measurement)
1/2
(0)
Defining Sδ := ρB (ρB + δIB )−1/2 (0 ⪯ Sδ ⪯ PB ), σδ factors as σδ = (idA ⊗ RB→BC ) (IA ⊗
Sδ )ρAB (IA ⊗ Sδ ) , and for every state ρABC (without any spectral-gap assumption on ρB ),
√
√
√
0 ≤ η δ ≤ εδ ,
∥σδ − σ0 ∥1 ≤ 2 ηδ ≤ 2 εδ ,
∥σ̂δ − σ0 ∥1 ≤ εδ + 2 ηδ .
(13)
Furthermore, the unnormalized regularized state obeys the irreducible fidelity ceiling F (ρABC , σδ ) ≤
Tr(σδ ) = 1 − εδ , hence − ln F (ρABC , σδ ) ≥ − ln(1 − εδ ) ≥ εδ .
(c) (Exact renormalization fidelity floor on commuting Markov chains) Suppose ρABC is an exact
quantum Markov chain (I(A : C|B) = 0, so σ0 = ρABC ) that
q commutes with IA ⊗ ρB ⊗ IC
(in particular any classical Markov chain). Letting fj := λj /(λj + δ), the renormalized
state σ̂δ still incurs the exact fidelity loss
d

1 − F (ρABC , σ̂δ ) =

B
X
Varλ (f )
1
=
λj λk (fj − fk )2 ,
1 − εδ
2(1 − εδ ) j,k=1

(14)

which is strictly positive whenever ρB has at least two distinct positive eigenvalues, driving
Erec (δ) = − ln F (ρABC , σ̂δ ) > 0 = I(A : C|B).
(δ)

Proof. (a) Positivity of σδ follows because RB→BC is completely positive. Taking the trace over
A and C (using TrA (ρAB ) = ρB , TrC (ρBC ) = ρB , and cyclicity of trace) gives


Tr(σδ ) = TrBC ρBC (ρB +δIB )
λ2

−1/2

−1/2

ρB (ρB +δIB )

⊗IC


= TrB ρ2B (ρB +δIB )−1 =

dB
X

λ2j
.
λ +δ
j=1 j

δλ

j
j
Since λj − λj +δ
= λj +δ
(Theorem 6.1, petz_trace_defect_identity), summing over j gives

δλ

j
Tr(σδ ) = 1 − εδ . For each λj > 0, λj +δ
≤ min(δ, λj ) (petz_trace_defect_rank_bound),

giving εδ ≤ min(1, δ rank(ρB )). Differentiating in δ > 0 gives ε′δ =

λ2j
j (λj +δ)2

P

> 0 and

λ2j

ε′′δ = −2 j (λj +δ)3 < 0.
(b) Because supp(ρAB ) ⊆ HA ⊗ supp(ρB ), (IA ⊗ PB )ρAB (IA ⊗ PB ) = ρAB , and on supp(ρB )

−1/2
−1/2
(0)
we have (ρB + δIB )−1/2 = ρB Sδ = Sδ ρB . Therefore σδ = (idA ⊗ RB→BC ) ΛρAB Λ where
P

(0)

Λ := IA ⊗ Sδ satisfies 0 ⪯ Λ ⪯ IA ⊗ PB ⪯ IAB . Note that RB→BC is trace-preserving on
operators supported inside supp(ρB ) (and extends to a CPTP map on B(HB ) by appending any
state on supp(ρB )⊥ , leaving σ0 and σδ unchanged). By trace-norm contractivity of CPTP maps,
∥σδ − σ0 ∥1 ≤ ∥ΛρAB Λ − ρAB ∥1 .
Writing ρAB − ΛρAB Λ = (PAB − Λ)ρAB + ΛρAB (PAB − Λ) with PAB := IA ⊗ PB and applying
Cauchy–Schwarz for Schatten norms (∥XY ∥1 ≤ ∥X∥2 ∥Y ∥2 ) together with ∥Λ∥∞ ≤ 1,
1/2

1/2

1/2

1/2

∥ΛρAB Λ − ρAB ∥1 ≤ ∥(PAB − Λ)ρAB ∥2 ∥ρAB ∥2 + ∥ΛρAB ∥2 ∥ρAB (PAB − Λ)∥2
q
q


√
≤ 2 Tr (PAB − Λ)2 ρAB = 2 TrB (PB − Sδ )2 ρB = 2 ηδ .
6


q

Since every sj := λj /(λj + δ) ∈ [0, 1] satisfies (1 − sj )2 ≤ 1 − s2j = λjδ+δ (Theorem 6.1,
Item 13), we obtain ηδ ≤ εδ . For the renormalized state σ̂δ = σδ /(1 − εδ ), the triangle inequality
√
yields ∥σ̂δ − σ0 ∥1 ≤ ∥σ̂δ − σδ ∥1 + ∥σδ − σ0 ∥1 = εδ + ∥σδ − σ0 ∥1 ≤ εδ + 2 ηδ , proving (13).
q

1/2

1/2

1/2

1/2

Finally, because F (ρABC , σδ ) = Tr ρABC σδ ρABC = ∥ρABC σδ ∥1 , applying the Schattennorm Cauchy–Schwarz inequality ∥XY ∥1 ≤ ∥X∥2 ∥Y ∥2 (valid for arbitrary non-commuting
operators) yields
p

q

1/2

1/2

1/2

1/2

F (ρABC , σδ ) = ∥ρABC σδ ∥1 ≤ ∥ρABC ∥2 ∥σδ ∥2 =

q

Tr(ρABC ) Tr(σδ ) =

√

1 − εδ .

(c) If [IA ⊗ ρB ⊗ IC , ρABC ] = 0 and σ0 = ρABC , then taking partial traces over A and C gives
1/2
[ρB ⊗ IC , ρBC ] = 0 and [IA ⊗ ρB , ρAB ] = 0. Since Sδ = ρB (ρB + δIB )−1/2 is a function of ρB , it
1/2
−1/2
(0)
follows that [Sδ ⊗ IC , ρBC ] = 0 and [Sδ , ρB ] = 0; pulling IA ⊗ Sδ ⊗ IC outside idA ⊗ RB→BC
gives σδ = (IA ⊗ Sδ ⊗ IC ) σ0 (IA ⊗ Sδ ⊗ IC ) = (IA ⊗ Sδ2 ⊗ IC )ρABC , which commutes with ρABC .
Consequently,
Tr (IA ⊗ Sδ ⊗ IC )ρABC
F (ρABC , σ̂δ ) =
Tr(σδ )

2

=

P

2

j λj fj
P
2
j λj fj

.

Subtracting from 1 and using j λj = 1 together with the Cauchy–Schwarz variance identity
(Theorem 6.1, Item 14) gives (14).
P

Remark 4.2 (Quantitative explanation of Version 1’s w = 1 excess). On Version 1’s 2 × 4
lattice at g = 1.0, equation (12) reproduces all four reported CSV traces Tr(σδ ) to all 14+ digits
(Table 2). At w = 1, ρB has 32 positive eigenvalues spanning several decades, so δ = 10−6 sits
inside its spectral tail: the exact unregularized Petz recovery error is 1 − F0 = 2.264 × 10−8 ≪
I(A : C|B(1)) = 1.660 × 10−7 (strictly obeying Erec ≤ I by a factor of 7.3), whereas at δ = 10−6
the regularization distortion adds (1 − Fδ=10−6 ) − (1 − F0 ) = 2.196 × 10−7 , matching our spectral
distortion functional η10−6 = 2.301 × 10−7 to within 4.5%! Note also that Fawzi–Renner [3]
and Junge et al. [5] guarantee I(A : C|B) ≥ − ln F (ρABC , Runiv (ρAB )) for the universal rotated
Petz map (not for the unrotated Petz map on arbitrary non-commuting states); here, however,
even the unrotated exact map σ0 satisfies Erec (0) ≤ I(A : C|B) across all four buffer widths at
g = 1.0.

5

F2 -Homological Stabilizer Markovianity and Full Coupling
Sweep

We now characterize the deconfined limit g → 0+ analytically on arbitrary planar open lattices
Γ = (V, E, P) and map the full coupling sweep g ∈ (0, ∞) on Version 1’s 2 × 4 lattice.
P
At g → 0+ , gH(g) → − p∈P Xp , whose unique ground state in Hphys is the equal-amplitude
stabilizer superposition of all 2|P| closed F2 -cycles:
|ψTC ⟩ :=

1

X

2|P|/2 c∈Z (Γ;F )
1

|c⟩Z .

(15)

2

For any link subset X ⊆ E, define the subspace of cycles supported strictly inside X and its
F2 -dimension:
Z1 (X) := c ∈ Z1 (Γ; F2 ) : supp(c) ⊆ X ,


r(X) := dimF2 Z1 (X).

(16)

Theorem 5.1 (F2 -Homological Stabilizer Entropy and Quantized CMI Criterion). Let Γ =
(V, E, P) be any finite connected planar open lattice and let |ψTC ⟩ be the g → 0+ stabilizer ground
state (15).
7


(a) (Exact stabilizer entanglement entropy) For every link subset R ⊆ E, the reduced state
c
ρTC
= TrRc (|ψTC ⟩⟨ψTC |) has flat nonzero spectrum consisting of 2|P|−r(R)−r(R ) equal
R
eigenvalues, yielding
c 
S(ρTC
(17)
R ) = |P| − r(R) − r(R ) ln 2.
(b) (Exact symmetric quantized CMI and necessary/sufficient Markovianity criterion) For every
partition E = A ⊔ B ⊔ C ⊔ D and any pairwise disjoint triple (X, Y, Z) (in particular
(A, B, C) and (A, D, C)), define the non-negative F2 -quotient dimension
∆r (X, Y, Z) := r(Y )+r(XY Z)−r(XY )−r(Y Z) = dimF2


Z1 (XY Z)
Z1 (XY ) + Z1 (Y Z)


≥ 0. (18)

Then the stabilizer conditional mutual information is quantized in integer multiples of ln 2
and manifestly symmetric under B ↔ D:


ITC (A : C|B) = ∆r (A, B, C) + ∆r (A, D, C) ln 2.

(19)
(0)

In particular, |ψTC ⟩ is an exact quantum Markov chain on (A, B, C) (so RB→BC (ρTC
AB ) =
ρTC
with
fidelity
F
=
1)
if
and
only
if
every
cycle
in
ABC
splits
into
cycles
in
AB
and
ABC
BC and every cycle in ACD splits into cycles in AD and CD:
ITC (A : C|B) = 0 ⇐⇒ Z1 (ABC) = Z1 (AB)+Z1 (BC) and Z1 (ACD) = Z1 (AD)+Z1 (CD).
(20)
(c) (Application to the 2 × 4 open lattice: exact Markovianity vs. ln 2 outer-loop obstruction)
On Version 1’s 2 × 4 open lattice (|P| = 8, vertices (x, y) ∈ {0, 1, 2} × {0, . . . , 4}), indexing
horizontal links ((x, y), (x+1, y)) as 2y+x ∈ {0, . . . , 9} and vertical links ((x, y), (x, y+1)) as
10 + 3y + x ∈ {10, . . . , 21}, the Version 1 terminal plaquettes and wall are A = {0, 2, 10, 11},
C = {6, 8, 19, 20}, and W = {13, 14, 15}, with plaquette-adjacency buffers B(0) = W ,
B(1) = {3, 4, 5, 13, 14, 15}, B(2) = {1, 3, 4, 5, 7, 12, 13, 14, 15, 16, 17, 18}, and B(3) = E \
(A ∪ C) (so D(2) = {9, 21} and D(3) = ∅). All four Version 1 tripartitions (A, B(w), C)
(w ∈ {0, 1, 2, 3}) satisfy ∆r (A, B(w), C) = ∆r (A, D(w), C) = 0, hence ITC (A : C|B(w)) = 0
identically. By contrast, splitting the outer boundary loop into Aloop = {0, 1}, Cloop = {8, 9},
and Bloop = {10, 12, 13, 15, 16, 18, 19, 21} gives r(Bloop ) = r(Aloop Bloop ) = r(Bloop Cloop ) = 0
and r(Aloop Bloop Cloop ) = 1 (with ∆r (Aloop , Dloop , Cloop ) = 0), yielding the exact quantized
obstruction
ITC (Aloop : Cloop |Bloop ) = ln 2 ≈ 0.693147180559945.
(21)
|E|

|R|

|Rc |

Proof. (a) Write each cycle c ∈ Z1 as (cR , cRc ) under F2 = F2 ⊕ F2 . Then ρTC
=
R
P
2−|P| c,c′ ∈Z1 δcRc ,c′Rc |cR ⟩⟨c′R |. Two cycles c, c′ share the same restriction cRc = c′Rc if and only

if c ⊕ c′ ∈ Z1 (R). Partitioning Z1 into the 2|P|−r(R) cosets of Z1 (R) (indexed by the distinct Rc P
restrictions), each fiber contributes 2r(R)−|P| |ϕ(c)⟩⟨ϕ(c)| where |ϕ(c)⟩ := 2−r(R)/2 u∈Z1 (R) |cR ⊕
uR ⟩. Two fibers |ϕ(c)⟩ and |ϕ(c′ )⟩ coincide if and only if (c ⊕ c′ )R ∈ πR (Z1 (R)), i.e. c ⊕ c′ ∈
Z1 (R) ⊕ Z1 (Rc ) (a direct sum because Z1 (R) ∩ Z1 (Rc ) = {0}), and are orthogonal otherwise.
c
Since each coset of Z1 (R) ⊕ Z1 (Rc ) contains exactly 2r(R ) distinct Rc -fibers, ρTC
R is the uniform
c
mixture of 2|P|−r(R)−r(R ) mutually orthogonal rank-1 projectors, proving (17).
(b) Because A, B, C are pairwise disjoint, Z1 (AB) ∩ Z1 (BC) = Z1 (B) (Theorem 6.1, Item 7),
and Z1 (AB) + Z1 (BC) ⊆ Z1 (ABC). By the Grassmann dimension identity dim(U + V ) =
dim U + dim V − dim(U ∩ V ), ∆r (A, B, C) = dimF2 (Z1 (ABC)/(Z1 (AB) + Z1 (BC))) ≥ 0, and
identically for (A, D, C). Substituting (17) into (1) yields (19) (Item 8), and since both summands
are non-negative integers, their sum vanishes if and only if both vanish (Item 9), giving (20)
(with exact Petz recoverability following from Petz’s sufficiency theorem [1]).
8


w
0
1
2
3

|B|
3
6
12
14

|D|

rank(ρB )

I(A : C|B)

I(A : C) − I

4
32
49
49

1.627985 × 10−7

5.7665 × 10−5

1.659900 × 10−7
5.782748 × 10−5
5.782759 × 10−5

5.7662 × 10−5
1.0842 × 10−10
0

11
8
2
0

Tr(σ10−6 )

1 − F10−6

1 − F0

2.1327 × 10−8

2.0766 × 10−8
2.2642 × 10−8
2.6332 × 10−5
2.6332 × 10−5

0.999996002403
0.999985332416 2.4223 × 10−7
0.999985531549 2.5891 × 10−5
0.999985531549 2.5889 × 10−5

Table 2: Exact reconstruction of Version 1’s 2 × 4 lattice at g = 1.0 (E0 = −22.997180401986142,
∆E = 7.62838205, I(A : C) = 5.78275890 × 10−5 ). Here rank(ρB ) reports the numerical rank
above eigenvalue threshold 10−15 (within the exact superselection-sector bound ≤ 64 at w = 2, 3);
adding D(2) = {9, 21} to B(2) alters ρB only at spectral weight ≪ 10−12 , so Tr(σ10−6 ) matches
to 12 digits between w = 2 and w = 3. At w = 1, 1 − F10−6 > I(A : C|B) solely due to
η10−6 = 2.301 × 10−7 , whereas the exact Petz error 1 − F0 = 2.264 × 10−8 ≪ I(A : C|B).
g
0.05
0.20
0.40
0.60
0.80
1.00
1.50
2.00
3.00

E0 (g)
−160.001569
−40.106780
−21.050053
−17.681396
−19.538225
−22.997180
−33.296141
−44.124980
−66.037036

∆E(g)

I(A : C|B(0))

I(A : C|B(1))

I(A : C|B(2))

39.8693
9.4930
4.2759
4.0382
5.7894
7.6284
11.8773
15.9472
23.9842

−12

−12

−7

4.656 × 10
1.916 × 10−7
2.329 × 10−5
2.302 × 10−5
1.810 × 10−6
1.628 × 10−7
1.637 × 10−9
5.904 × 10−11
5.283 × 10−13

5.038 × 10
2.172 × 10−7
2.797 × 10−5
2.660 × 10−5
1.913 × 10−6
1.660 × 10−7
1.642 × 10−9
5.908 × 10−11
5.289 × 10−13

7.813 × 10
1.997 × 10−4
2.680 × 10−3
2.108 × 10−3
3.222 × 10−4
5.783 × 10−5
2.321 × 10−6
2.333 × 10−7
9.117 × 10−9

I(A : C|B(3)) = I(A : C)
7.813 × 10−7
1.997 × 10−4
2.684 × 10−3
2.111 × 10−3
3.222 × 10−4
5.783 × 10−5
2.321 × 10−6
2.333 × 10−7
9.117 × 10−9

Table 3: Full coupling sweep across g ∈ [0.05, 3.0] on the 2 × 4 open lattice, showing nonmonotonic crossover from the deconfined stabilizer limit (g → 0+ , ∆E ∼ 2/g, I → 0) through
the gap minimum (g ≈ 0.55, ∆E ≈ 4.04) to the confined product limit (g → ∞, ∆E ∼ 8g,
I → 0).
(c) Direct F2 Gaussian elimination on the 8 × 22 plaquette-incidence matrix (verified in
verify_zero_float.py) gives (r(B), r(AB), r(BC), r(ABC)) = (0, 1, 1, 2), (1, 3, 2, 4), (2, 5, 4, 7),
and (2, 5, 5, 8) for w = 0, 1, 2, 3 (all with ∆r (A, B, C) = ∆r (A, D, C) = 0). For the outer loop,
(r(Bloop ), r(Aloop Bloop ), r(Bloop Cloop ), r(Aloop Bloop Cloop )) = (0, 0, 0, 1) and ∆r (Aloop , Dloop , Cloop ) =
0, proving (21).
Full Coupling Sweep (g ∈ [0.05, 3.0]). Tables 2 and 3 present the exact g = 1.0 reconstruction
and the full coupling sweep on the 2 × 4 open lattice. Two asymptotic regimes emerge cleanly
from the dual pinned TFIM (4):
• Deconfined limit (g → 0+ ): ∆E(g) = 2/g + O(g) (single-plaquette excitation of −g −1 p τpx ),
while I(A : C|B(w)) → 0 for all w ∈ {0, 1, 2, 3} in agreement with Theorem 5.1(c) (with
I(A : C) ≈ 18 g 4 at g = 0.05).
P

• Crossover (g ≈ 0.4–0.6): electric and magnetic terms compete maximally, minimizing the
spectral gap (∆E ≈ 4.04 near g ≈ 0.55) and maximizing CMI (I(A : C|B(3)) ≈ 2.68 × 10−3
near g = 0.40).
• Confined limit (g → ∞): every square plaquette has total degree 4 (interior plus boundary
links), so flipping a single dual spin τpz costs 2g ×4 = 8g (∆E(3.0) = 23.984 ≈ 24). Connected
correlations decay perturbatively in g −2 , driving I(A : C) = O(g −8 ) and I(A : C|B(0)) =
⊗|E|
O(g −12 ) toward the unentangled Zℓ = +1 product state |0⟩Z .

9


6

Formal Verification and Zero-Float Computational Audit

All finite algebraic, combinatorial, and information-theoretic cores of Theorems 2.1–5.1 are formally checked in a standalone zero-Mathlib Lean 4.36.0 module (artifacts/Z2GaugePetzRecovery.lean),
compiled via lean -DwarningAsError=true with zero sorry, zero warnings, and standard Lean
axioms only (propext, Classical.choice, Quot.sound).
Theorem 6.1 (Formal Verification Inventory). The bundled Lean 4.36.0 module verifies the
following 14 public theorems inside the kernel:
1. pure_state_cmi_complement_duality: exact pure-state symmetry I(A : C|B) = I(A :
C|D);
2. cmi_saturation_tripartite_identity: I(A : C|B) − I(A : C) = I(A : D|C) − I(A :
D) = I(C : D|A) − I(C : D);
3. cmi_saturation_two_sided_bound: sharp SSA bounds − min(I(A : D), I(C : D)) ≤ I(A :
C|B) − I(A : C) ≤ min(I(A : D|C), I(C : D|A));
4. cmi_full_saturation_empty_D: exact saturation I(A : C|B) = I(A : C) at D = ∅;
5. cmi_araki_lieb_complement_bound: universal bound |I(A : C|B) − I(A : C)| ≤ 2S(D);
6. gauss_star_plaquette_even_overlap: even F2 -overlap of star Gv and plaquette Xp
([Gv , Xp ] = 0);
7. f2_cycle_subspace_xor_closed: XOR closure of Z1 (R) and Z1 (AB) ∩ Z1 (BC) = Z1 (B);
8. stabilizer_cmi_symmetric_rank_formula: ITC (A : C|B)/ ln 2 = ∆r (A, B, C)+∆r (A, D, C);
9. stabilizer_cmi_zero_iff_both_zero: ITC = 0 ⇐⇒ ∆r (A, B, C) = 0 ∧ ∆r (A, D, C) =
0;
10. stabilizer_entropy_pure_symmetry: exact complement symmetry of STC (R);
11. petz_trace_defect_identity: cleared-denominator identity λ(λ + δ) − λ2 = δλ;
δλ
12. petz_trace_defect_rank_bound: termwise bound 0 ≤ λ+δ
≤ min(δ, λ);

13. gentle_measurement_contraction_ineq: (q − p)2 ≤ q 2 − p2 for 0 ≤ p ≤ q (ηδ ≤ εδ );
14. renormalized_markov_variance_nonneg: exact Cauchy–Schwarz variance identity for
1 − F (ρABC , σ̂δ ).
Zero-Float Symbolic and 35-Digit Audit. The bundled script verify_zero_float.py
(in artifacts/) enforces an AST zero-float audit (zero IEEE-754 float literals or float() calls)
and verifies: (i) exact Gauss-law commutation on all 15 stars and 8 plaquettes of the 2 × 4
lattice, Euler characteristic |V | − |E| + |P| = 1, dual TFIM degree counts (10 interior + 12
boundary links), exact F2 cycle ranks for w = 0, 1, 2, 3 (∆r = 0) and the outer-loop obstruction
(∆r = 1), plus symbolic SymPy verification of (12) and (14); (ii) 35-digit mpmath Lanczos
diagonalization reproducing E0 = −22.997180401986128 to < 10−13 , verifying strict ground-state
positivity, matching all four Version 1 CMI rows to < 10−12 and all four Tr(σ10−6 ) values to
< 10−14 via (12), checking pure-state duality and saturation bounds to < 10−28 , and verifying
ITC (Aloop : Cloop |Bloop ) = ln 2 to < 10−30 .
Transparent Scope and Open Problems. Theorem 6.1 machine-checks the finite algebraic,
F2 -combinatorial, and entropy-linear cores over Z and F2 , whereas infinite-precision linearalgebraic and operator-theoretic steps (Perron–Frobenius, strong subadditivity, CPTP trace-norm
contractivity, and numerical Lanczos diagonalization) rest on the paper proofs in Sections 2–5
and the 35-digit zero-float audit. Extending the exact Petz distortion analysis to rotated Petz
10


channels [5] and non-abelian SU(2) lattice gauge theories with non-abelian superselection sectors
remains open.

References
[1] D. Petz, Sufficient subalgebras and the relative entropy of states of a von Neumann algebra,
Commun. Math. Phys. 105 (1986), 123–131.
[2] P. Hayden, R. Jozsa, D. Petz, and A. Winter, Structure of states which satisfy strong
subadditivity of quantum entropy with equality, Commun. Math. Phys. 246 (2004), 359–374.
[3] O. Fawzi and R. Renner, Quantum conditional mutual information and approximate Markov
chains, Commun. Math. Phys. 340 (2015), 575–611.
[4] D. Sutter, M. Berta, and M. Tomamichel, Multivariate trace inequalities, Commun. Math.
Phys. 352 (2017), 37–58.
[5] M. Junge, R. Renner, D. Sutter, M. M. Wilde, and A. Winter, Universal recovery maps
and approximate sufficiency of quantum relative entropy, Ann. Henri Poincaré 19 (2018),
2955–2978.
[6] A. Winter, Coding theorem and strong converse for quantum channels, IEEE Trans. Inf.
Theory 45 (1999), 2481–2485.
[7] F. J. Wegner, Duality in generalized Ising models and phase transitions without local order
parameters, J. Math. Phys. 12 (1971), 2259–2272.
[8] J. B. Kogut, An introduction to lattice gauge theory and spin systems, Rev. Mod. Phys. 51
(1979), 659–713.
[9] A. Y. Kitaev, Fault-tolerant quantum computation by anyons, Ann. Phys. 303 (2003), 2–30.
[10] L. Eriksson, Conditional Mutual Information and Petz Recovery in a Z2 Lattice Gauge Ground State, Version 1/v2 archival import, ai.viXra:2601.0111 /
ARR-2026-1T29MY5N4J9ZHVQ5, 2026.

11
