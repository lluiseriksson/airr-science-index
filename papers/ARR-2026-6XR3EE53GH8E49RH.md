# Exact Closed-Loop Dual Verification of Conditional Mutual Information, Pure-State Saturation, and Quantum Markov Recovery in Finite-Lattice Z2 Gauge Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6XR3EE53GH8E49RH/](https://airr.science/papers/ARR-2026-6XR3EE53GH8E49RH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6XR3EE53GH8E49RH/ARR-2026-6XR3EE53GH8E49RH-v2.pdf](https://airr.science/papers/ARR-2026-6XR3EE53GH8E49RH/ARR-2026-6XR3EE53GH8E49RH-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6XR3EE53GH8E49RH` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Z2 lattice gauge theory, conditional mutual information, Fawzi-Renner recovery, Closed-Loop Hadamard Duality, pure-state saturation, electric center, zero-float rational verification, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266xr3ee53gh8e49rh.v2](https://n2t.net/ark:/77985/a1arr20266xr3ee53gh8e49rh.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Closed-Loop Dual Verification of Conditional Mutual Information, Pure-State Saturation, and Quantum Markov Recovery in Finite-Lattice Z2 Gauge Theory. AIRR.SCIENCE, ARR-2026-6XR3EE53GH8E49RH (v2). https://airr.science/papers/ARR-2026-6XR3EE53GH8E49RH/

```bibtex
@article{arr_2026_6xr3ee53gh8e49rh,
  author  = {Lluis Eriksson},
  title   = {{Exact Closed-Loop Dual Verification of Conditional Mutual Information, Pure-State Saturation, and Quantum Markov Recovery in Finite-Lattice Z2 Gauge Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6XR3EE53GH8E49RH (v2)},
  url     = {https://airr.science/papers/ARR-2026-6XR3EE53GH8E49RH/},
}
```

## Abstract

We present a self-contained analytical, formally assisted (Lean 4.36.0), and zero-float rational computational study of quantum conditional mutual information (CMI) I(A:C|B) and Fawzi-Renner quantum Markov recoverability in the ground state of finite open-boundary (2+1)D Kogut-Susskind Z2 lattice gauge theory (LGT) on 2x2 (12 links), 3x2 (17 links), and 5x2 (27 links) lattices (major v2 rescue of ARR-2026-6XR3EE53GH8E49RH). First, using the Euler-Betti identity |E|-|V|+1=|P| on open rectangular lattices, we prove an exact Closed-Loop Hadamard Duality theorem mapping the gauge-invariant ground state of the 2^|P|-dimensional plaquette-flux dual Hamiltonian to exact electric-basis (X-basis) closed-loop amplitudes with rational normalization 2^(-|P|/2) for even |P|. Combined with Schmidt duality, this collapses the smaller reduced density factor into connected blocks of size <= 2 on 2x2 and <= 4 on 3x2 (and reduces 5x2 from 2^27 link states to 1024 closed loops). Second, we prove pure-state saturation I(A:C|(AC)^c)=I(A:C), complement symmetry I(A:C|B)=I(A:C|(ABC)^c), and exact r=0 stabilizer projector entropies on 3x2 ([0,0,2,0,0] ln 2 for AL/CR and [2,1,1,2] ln 2 for col0/col2), isolating the electric-center star-cutting mechanism behind non-monotonic CMI jumps; a standalone Mathlib-free Lean 4.36.0 module (15/15 declarations, zero sorryAx) certifies the universal lattice-topology theorems alongside integer algebraic skeletons and finite decide checks. Third, an AST-audited zero-float rational verifier (ZERO_FLOAT_AST_CLEAN, 24/24 red-team mutations) with exact Cayley orthogonalization certifies on 2x2 (n=8, g in [1/2,5/2]) strict monotonicity of I_BFS against sigma_eff with exact one-sided permutation p = 1/8! = 1/40320 while proving that the spectral gap Delta(g) is non-monotonic across the crossover. Fourth, exact rational certification on 3x2 and companion 5x2 exact diagonalization separate 20.2x CMI screening by centered plaquette walls from upward star-cutting jumps (up to 1069x on 5x2 and 4.06e6x on 3x2). Finally, we establish -2 ln F_root = -ln F_sq, exhibit an arithmetic obstruction blocking unscaled division by Sigma_B > 1, and audit the unconstrained 2^12 link Hamiltonian (zero exact Gauss leakage for pure H_KS at all Lambda_G >= 0, static-charge excitation lifting +2*Lambda_G, and O(eps_Z^2 / Lambda_G^2) noise suppression). All claims are strictly scoped to finite open lattices.

## Full Text

AIRR.SCIENCE · ARR-2026-6XR3EE53GH8E49RH v2 [Quantum Physics] 6 Dec 2026

Exact Closed-Loop Dual Verification of Conditional
Mutual Information, Pure-State Saturation, and
Quantum Markov Recovery in Finite-Lattice Z2 Gauge
Theory
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

(ARR-2026-6XR3EE53GH8E49RH, Version 2)
Abstract

We present a self-contained analytical, formally assisted (Lean 4.36.0), and zero-float rational
computational study of quantum conditional mutual information (CMI) I(A:C|B) and Fawzi–
Renner quantum Markov recoverability in the ground state of finite open-boundary (2 + 1)D
Kogut–Susskind Z2 lattice gauge theory (LGT) on 2 × 2 (12 links), 3 × 2 (17 links), and 5 × 2
(27 links) lattices. First, using the Euler–Betti identity |E| − |V | + 1 = |P | on open rectangular
lattices, we prove an exact Closed-Loop Hadamard Duality theorem mapping the gauge-invariant
ground state ψ0 of the 2|P | -dimensional plaquette-flux dual Hamiltonian to exact electric-basis
(X-basis) closed-loop amplitudes with rational normalization 2−|P |/2 for even |P |. Combined
with Schmidt duality between MR MR⊤ and MR⊤ MR , this collapses the smaller reduced density
factor into connected blocks of size ≤ 2 on 2 × 2 and ≤ 4 on 3 × 2 (and reduces the 5 × 2
physical space from 227 link states to 1024 closed loops). Second, we prove pure-state saturation
I(A:C|(AC)c ) = I(A:C), two-sided complement symmetry I(A:C|B) = I(A:C|(ABC)c ), and
the exact r = 0 stabilizer projector entropies on 3×2 ([0, 0, 2, 0, 0] ln 2 for AL/CR and [2, 1, 1, 2] ln 2
for col0/col2), isolating the electric-center star-cutting mechanism behind non-monotonic CMI
jumps; a standalone Mathlib-free Lean 4.36.0 module (15/15 declarations, zero sorryAx) certifies
the universal lattice-topology theorems alongside integer algebraic skeletons and finite decide
checks. Third, using an AST-audited zero-float rational verifier (ZERO_FLOAT_AST_CLEAN, 24/24
red-team mutations caught) with exact Cayley orthogonalization (Q⊤ Q = I over Q), we certify
on 2 × 2 (n = 8, g ∈ [1/2, 5/2]) strict monotonicity of IBFS (0.6569 → 6.63 × 10−10 nats)
against the effective string tension σeff (0.0094 → 4.8852) with exact one-sided permutation
probability p = 1/8! = 1/40320 ≈ 2.48 × 10−5 , while proving that the spectral gap ∆(g) is
non-monotonic across the crossover (7.5885 → 4.7298 → 9.0388 → · · · → 49.9990). Fourth,
exact rational interval certification on 3 × 2 and companion 5 × 2 (27-link) exact diagonalization
separate 20.2× CMI screening by centered plaquette walls from upward star-cutting jumps
(33.1×–1069× on 5 × 2 v1 ; 50.0×–1.61 × 104 × on 3 × 2 v1 and 7613×–4.06 × 106 × on 3 × 2 h1.5 ).
Finally, we establish the Fawzi–Renner fidelity equivalence −2 ln Froot = − ln Fsq , construct an
arithmetic obstruction blocking unscaled division by a boundary factor ΣB > 1, and audit the
unconstrained 212 link Hamiltonian: because [HKS , Gv ] = 0 and HKS is stoquastic, the exact
ground state has zero Gauss leakage for all ΛG ≥ 0 (whilePΛG > 0 lifts static-charge excitations
above the physical gap and suppresses gauge-breaking ϵZ ℓ Zℓ noise as O(ϵ2Z /Λ2G )). All claims
are strictly scoped to finite open lattices; no continuum or four-dimensional Yang–Mills mass-gap
claim is made.

1

Introduction and Audit of Version 1

Quantum conditional mutual information (CMI),
I(A:C|B) = S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC ),
1

(1)


where S(ρ) = − Tr(ρ ln ρ) is the von Neumann entropy in nats, governs approximate quantum
Markov structure through the Fawzi–Renner recovery theorem [4, 5]. In lattice gauge theories
(LGTs) formulated in the Kogut–Susskind link Hilbert space [1], however, subsystem bipartitions
interact nontrivially with local Gauss-law constraints: the algebra on a spatial subset of links
acquires a nontrivial electric center whenever the entangling boundary bisects vertex star operators [6, 7, 8]. Consequently, naive spatial intuition derived from unconstrained spin systems—such
as monotonic decay of I(A:C|B) with buffer size |B|—can fail sharply on finite gauge lattices, both
because of electric-center flux correlations at star-cutting boundaries and because of pure-state
saturation when B approaches (AC)c .
Transparent audit of Version 1. Version 1 of this record (ARR-2026-6XR3EE53GH8E49RH v1)
reported preliminary 2 × 2 and 3 × 2 numerical observations motivated by a broader recoverability
hypothesis, but contained five substantive deficiencies that Version 2 resolves completely:
1. Self-contained definitions: Version 1 relied on undefined external companion notation for lattice
coordinates, bipartitions, and hypotheses (H1)–(H4_QI). Section 2 defines every vertex, link,
star, plaquette, Hamiltonian, and partition explicitly.
2. Exact gauge-invariant dual reduction and Gauss-penalty audit: Version 1 enforced Gauss’s
law solely via an unconstrained penalty ΛG = 50 without exact dual cross-checks or leakage
bounds. Here we prove exact Closed-Loop Hadamard Duality (Theorem 2.2), certify 2 × 2 and
3 × 2 directly inside Hphys using AST-audited zero-float rational arithmetic, and perform a full
212 = 4096-dimensional audit clarifying the exact role of ΛG with and without gauge-breaking
noise (Proposition 2.4 and Section 4.3).
3. Analytic mechanism for non-monotonicity and saturation: Version 1 observed non-monotone
3 × 2 CMI empirically without proving why it occurs. Lemma 2.5 proves pure-state saturation
I(A:C|(AC)c ) = I(A:C) and complement symmetry I(A:C|B) = I(A:C|(ABC)c ), and Theorem 2.6 derives the exact r = 0 stabilizer projector entropies explaining the 2 ln 2 jump at
star-cutting boundaries.
4. Exact statistical accounting, crossover gap separation, and larger-lattice scaling: Version 1
reported an imprecise p-value (10−4 ) for n = 8 strict monotone ordering; the exact one-sided
permutation probability is 1/8! = 1/40320 ≈ 2.4802 × 10−5 (Lean-verified). Moreover, we prove
that the 2 × 2 spectral gap ∆(g) is non-monotonic across the crossover (7.5885 → 4.7298 →
9.0388 → · · · ), separating CMI monotonicity with σeff from spectral-gap monotonicity, and we
extend the benchmark to 5 × 2 (27 links, 227 → 1024 closed loops).
5. Fawzi–Renner fidelity conventions and ΣB scaling guardrail: Version 1 conflated root fidelity
with squared fidelity and loosely divided CMI bounds by a boundary-area factor ΣB . Proposition 2.7 establishes −2 ln Froot = − ln Fsq (checked on real intervals in Python Suite D alongside
an integer rewrite check in Lean) and exhibits an explicit arithmetic obstruction proving that
dividing by ΣB > 1 invalidates an unscaled fidelity-decay bound.
Finite-lattice hypothesis audit (H1–H4_QI). To keep scope boundaries unambiguous, we audit
four structural properties on our finite open lattices Λ(nx , ny ):
• (H1) Exact local gauge invariance: [HKS , Gv ] = 0 for all v ∈ V , with dim Hphys = 2|P | .
Status: Proved unconditionally on every open rectangular lattice (Section 2).
• (H2) Unique gapped Perron–Frobenius ground state: For all JB ≥ 0, hE > 0, Hdual
has a unique, strictly positive ground state with ∆ > 0. Status: Proved analytically for every
finite lattice and certified rigorously with interval gaps on 2 × 2 and 3 × 2 (Sections 4.1–4.2);
thermodynamic uniform-gap behavior across the (2 + 1)D Z2 transition [2, 3] is not claimed
here.
2


• (H3) Monotone finite-size confinement vs. CMI coupling trend: On 2 × 2 (n = 8,
g ∈ [1/2, 5/2]), IBFS decreases strictly as σeff increases. Status: Certified with zero-float
intervals on 2 × 2; finite-lattice crossover behavior only (not an asymptotic continuum area-law
proof).
• (H4_QI) Monotone spatial buffer screening and unscaled Markov recovery: Naively
asserting that I(A:C|B) decreases monotonically with |B| and yields an unscaled fidelity
decay independent of ΣB . Status: Refuted in general on finite pure states by Lemma 2.5
(pure-state saturation), Theorem 2.6 (star-cutting electric-center jumps), and Proposition 2.7
(ΣB obstruction); recovered conditionally only for interior, plaquette-aligned buffers away from
saturation (verified on 5 × 2, Section 4.3), consistent with general gapped quantum Markov
analyses [9].

2

Lattice Setup, Closed-Loop Hadamard Duality, and Analytic
Theorems

Definition 2.1 (Open rectangular Z2 lattice and Kogut–Susskind Hamiltonian). For integers
nx , ny ≥ 1, the open rectangular lattice Λ(nx , ny ) = (V, E, P ) has vertices V = {(x, y) : 0 ≤ x ≤
nx , 0 ≤ y ≤ ny }, horizontal links ((x, y), (x + 1, y)) and vertical links ((x, y), (x, y + 1)) forming
E, and elementary plaquettes ppx ,py (0 ≤ px < nx , 0 ≤ py < ny ) bounded by four links ∂p ⊂ E.
Counting gives
|V | = (nx + 1)(ny + 1),

|E| = 2nx ny + nx + ny ,

|P | = nx ny ,

(2)

which satisfy the planar open-lattice Euler–Betti identity |E| − |V | + 1 = |P | (formalized as
open_rect_euler_betti_identity). On the link Hilbert space HE = (C2 )⊗|E| with Pauli matrices
Q
Q
Xℓ , Zℓ , the Gauss-law star operators Gv = ℓ∋v Xℓ (v ∈ V ) and plaquette operators Bp = ℓ∈∂p Zℓ
(p ∈ P ) satisfy [Gv , Gv′ ] = 0, [Bp , Bp′ ] = 0, and [Gv , Bp ] = 0 because every vertex shares 0 or 2 links
Q
with every plaquette (star_plaq_shared_zero_or_two). The global product obeys v∈V Gv = I
(global_edge_incidence_h_even, global_edge_incidence_v_even), leaving |V |−1 independent
constraints. The pure-gauge Kogut–Susskind Hamiltonian is
HKS (JB , hE ) = −JB

X

B p − hE

p∈P

X

JB ≥ 0, hE ≥ 0,

Xℓ ,

(3)

ℓ∈E

and the physical gauge-invariant subspace is Hphys = { |ψ⟩ ∈ HE : Gv |ψ⟩ = |ψ⟩ ∀v ∈ V }, of
dimension 2|E|−(|V |−1) = 2|P | .
Theorem 2.2 (Closed-Loop Hadamard Duality). On any open rectangular lattice Λ(nx , ny ), the
plaquette operators {Bp }p∈P form a complete commuting set of observables on Hphys , inducing a
∼
|P |
unitary isomorphism U : Hphys −
→ (C2 )⊗|P | with computational flux basis |f ⟩ (f ∈ F2 , Bp |f ⟩ =
(1 − 2fp )|f ⟩) under which HKS |Hphys equals the dual transverse-field spin Hamiltonian
Hdual (JB , hE ) = JB

X

(2fp − 1) − hE

p∈P

X Y

(4)

τpx ,

ℓ∈E p: ℓ∈∂p

where τpx flips bit fp . Moreover, for any physical state |Ψ⟩ =

P

ψ(f ) |f ⟩

∈H

with

phys
phys
f ∈F2
P
−(|V
|−1)/2
gauge-orbit basis vectors |f ⟩phys = 2
g∈G g |zrep (f )⟩Z , its expansion in the link electric
|E|
(X-) basis |x⟩X (x ∈ F2 ) is supported strictly on the 2|P | closed-loop configurations xE (y) =
L
|P |
p: yp =1 ∂p (y ∈ F2 ), with exact amplitudes given by the Walsh–Hadamard transform

|Ψ⟩ =

X

x̂(y) |xE (y)⟩X ,

x̂(y) = 2−|P |/2

|P |
y∈F2

|P |

X
|P |
f ∈F2

3

(−1)f ·y ψ(f ).

(5)


|P |

Proof. Since Λ(nx , ny ) is simply connected with |E| − |V | + 1 = |P |, every flux assignment f ∈ F2
admits a unique gauge-equivalence class of Z-basis representatives modulo the star-flip group
G = ⟨Gv : v ∈ V ⟩ (|G| = 2|V |−1 ), and flipping link ℓ via Xℓ flips exactly those plaquette parities
fp with ℓ ∈ ∂p. Hence U HKS |Hphys U † = Hdual . In the X-basis, each gauge projector Pphys =
P
2−(|V |−1) g∈G g projects onto states |x⟩X with even vertex degree at every v ∈ V , i.e., F2 -cycles. On
|E|

a simply connected open rectangle, the cycle space ker ∂1 ⊂ F2 has dimension |E| − |V | + 1 = |P |
and is generated freely by the plaquette boundaries {∂p}p∈P , so the 2|P | closed-loop states
Q
|P |
{|xE (y)⟩X : y ∈ F2 } form an orthonormal basis of Hphys . Because Bp = ℓ∈∂p Zℓ satisfies
L
Bp |zrep (f )⟩Z = (−1)fp |zrep (f )⟩Z , each closed loop xE (y) = p: yp =1 ∂p obeys the binary innerP
product identity xE (y) · zrep (f ) ≡ p yp fp = f · y (mod 2). Moreover, every gauge transformation
g ∈ G flips zrep (f ) by a star coboundary orthogonal mod 2 to every cycle xE (y) ∈ ker ∂1 , leaving
xE (y)·(g zrep (f )) ≡ f ·y (mod 2) invariant. Since ⟨xE (y)|z⟩Z = 2−|E|/2 (−1)xE (y)·z and |G| = 2|V |−1 ,
summing over g ∈ G yields ⟨xE (y)|f ⟩phys = 2(|V |−1−|E|)/2 (−1)f ·y = 2−|P |/2 (−1)f ·y . Summing over
f gives (5).
Corollary 2.3 (Rational Exactness and Schmidt-Dual Block Reduction). Whenever |P | is even—
in particular on 2 × 2 (|P | = 4, 2−|P |/2 = 1/4), 3 × 2 (|P | = 6, 2−|P |/2 = 1/8), and 5 × 2
(|P | = 10, 2−|P |/2 = 1/32)—the Hadamard transform (5) acts purely over Q. For any link
subset R ⊂ E, partitioning each closed-loop bitmask xE (y) = (uR (y), vRc (y)) defines the matrix
P
|P |
(MR )u,v = y: (uR (y),vRc (y))=(u,v) x̂(y) with ρR = MR MR⊤ and ρRc = MR⊤ MR . Because C ∼
= F2 is a
dim(CR ) (cycles supported
linear subspace, each connected component of MR MR⊤ has size |C ∩ FR
2|=2
c)
⊤
dim(C
R
inside R), and each connected component of MR MR has size 2
. Invoking Schmidt duality
to diagonalize the smaller factor minside (MR MR⊤ , MR⊤ MR ) bounds every connected block size by
2min(dim CR ,dim CRc ) . On a planar girth-4 grid, two independent cycles require at least 7 > ⌊12/2⌋
edges and three require at least 10 > ⌊17/2⌋ edges; hence for every subset R ⊂ E, the smaller
Schmidt factor has connected block size ≤ 2 on 2 × 2 (size 1 for every region evaluated in Suite B)
and ≤ 4 on 3 × 2, enabling exact rational von Neumann entropy certification without ever forming
a 2|E| × 2|E| matrix.
Proposition 2.4 (Perron–Frobenius Ground State and Unconstrained Gauss-Penalty Behavior).
P
Let VG = v∈V (I − Gv )/2 ≥ 0 denote the Gauss-violation counter, and consider HKS (ΛG ) =
HKS (JB , hE ) + ΛG VG on the full 2|E| -dimensional link space for hE > 0.
1. Exact zero ground-state leakage for pure HKS : Because [HKS , Gv ] = 0 and every off-diagonal
matrix element of HKS in the Z-basis is −hE ≤ 0 on a connected hypercube graph, the Perron–
Frobenius theorem implies that the unique global ground state of HKS (ΛG ) is strictly positive in
the Z-basis and therefore satisfies Gv |ψ0 ⟩ = +|ψ0 ⟩ for every ΛG ≥ 0. However, at ΛG = 0, the
first excited state of HKS (0) can lie in a static-charge sector (VG = 2), giving an unconstrained
gap ∆full (0) ≪ ∆phys ; raising ΛG shifts each m-charge-pair sector upward by +2mΛG until
∆full (ΛG ) = ∆phys .
2. Brillouin–Wigner suppression under gauge-breaking Z-noise: If a gauge-breaking longitudinal
P
field δH = ϵZ ℓ∈E Zℓ is added, each Zℓ anticommutes with its two endpoint stars Gv , coupling
Hphys to VG = 2 states at energy cost ≥ 2ΛG . To leading order in Brillouin–Wigner perturbation
theory (ΛG ≫ ∥HKS ∥), the orthogonal leakage obeys
∥(I − Pphys )|ψ0 (ΛG )⟩∥2 ≤

p

|E| |ϵZ |
+ O(Λ−2
G ),
2ΛG

⟨VG ⟩ ≈ 2 ∥(I − Pphys )|ψ0 ⟩∥22 .

(6)

Lemma 2.5 (Pure-State Saturation and Two-Sided Complement Symmetry). Let |Ψ⟩ABCD be
any pure state on a finite-dimensional four-party Hilbert space with D = (ABC)c . Then:
I(A:C|B) = I(A:C|D),
I(A:C|(AC) ) = I(A:C) = S(ρA ) + S(ρC ) − S(ρAC ).
c

4

(7)
(8)


Proof. By Schmidt duality on the pure state |Ψ⟩ABCD , S(ρAB ) = S(ρCD ), S(ρBC ) = S(ρAD ),
S(ρB ) = S(ρACD ), and S(ρABC ) = S(ρD ). Substituting into (1) gives I(A:C|B) = S(ρCD ) +
S(ρAD )−S(ρACD )−S(ρD ) = I(A:C|D). Setting B = (AC)c makes D = ∅ with S(ρD ) = 0, yielding
I(A:C|(AC)c ) = S(ρC ) + S(ρA ) − S(ρAC ) = I(A:C). The corresponding integer linear-arithmetic
skeletons (taking the Schmidt equalities as hypotheses) are checked in Lean 4.36.0 as pure_state_
two_sided_complement_symmetry and pure_state_cmi_saturation_identity.
Explicit 2 × 2, 3 × 2, and 5 × 2 link partitions. For 2 × 2 (9V, 12E, 4P ), we define the opposite
corner pairs A2 = {((0, 0), (1, 0)), ((0, 0), (0, 1))}, C2 = {((1, 2), (2, 2)), ((2, 1), (2, 2))}, the interior
star buffer B2,BFS = {ℓ ∋ (1, 1)} (4 links), and the saturation complement B2,sat = E \ (A2 ∪ C2 )
(8 links). For 3 × 2 (12V, 17E, 6P ), letting xmid (ℓ) = (x1 + x2 )/2 be the horizontal link midpoint,
we study two families:
• AL/CR boundary-strip family: AL = {ℓ : xmid ≤ 1/2} (5 links), CR = {ℓ : xmid ≥ 5/2} (5
links), with middle layers Bv1 = {ℓ vertical at x = 1} (2 links), Bh1.5 = {ℓ horizontal at xmid =
3/2} (3 links), and Bv2 = {ℓ vertical at x = 2} (2 links). We test B ∈ {∅ (w0 ), Bv1 (v1 ),
Bh1.5 (h1.5 ), Bv1 ∪ Bh1.5 (w2 ), Bv1 ∪ Bh1.5 ∪ Bv2 (sat)}.
• col0/col2 plaquette-column family: Defining the column link set Pc := ∂pc,0 ∪ ∂pc,1
(7 links), we take Ac0 = P0 and Cc2 = P2 , with intermediate horizontal rungs Bh1.5 =
{((1, y), (2, y)) : y ∈ {0, 1, 2}} added from bottom to top: b0 = ∅, b1 = {y = 0}, b2 = {y = 0, 1},
and sat = Bh1.5 . Note that bc2 ∩ Bh1.5 = {y = 2} is the vertical reflection (y 7→ 2 − y) of b1 , so
combining Lemma 2.5 with vertical lattice reflection symmetry forces I(b1 ) = I(b2 ) identically
at all r ≥ 0.
For 5×2 (18V, 27E, 10P ), using the same column link-set notation Pc := ∂pc,0 ∪∂pc,1 , we compare the
col0/col4 plaquette-wall family (Ac0 = P0 , Cc4 = P4 , with interior walls w0 = ∅, w1 = P1 \ Ac0 ,
w2 = (P1 ∪ P2 ) \ Ac0 , centered wall ctr = P2 , and sat = (Ac0 Cc4 )c ) against the AL/CR strip family
(xmid ≤ 1/2 and xmid ≥ 9/2, with v1 at x = 1, c1 on xmid ∈ [1, 3/2], c2 on xmid ∈ [1, 5/2], centered
rungs ctrh2.5 at xmid = 5/2, interior column bfscol2 on xmid ∈ [2, 3], and sat).
Theorem 2.6 (Exact r = 0 Stabilizer Projectors and Electric-Center Jump on 3 × 2). At the
magnetic stabilizer point r = hE /JB = 0 on 3 × 2 (|P | = 6), the unique dual ground state is
ψ0 (f ) = δf,0 , giving uniform closed-loop amplitudes x̂(y) = 1/8 for all y ∈ F62 . For every subset
R ⊂ E, the reduced density matrix ρR is an exact scaled projector 2k(R) ρ2R = ρR of rank 2k(R) , so
S(ρR ) = k(R) ln 2 with k(R) ∈ Z≥0 . Evaluating all four entropies in (1) yields the exact rational
multiples of ln 2:
IAL/CR (r = 0) = 0, 0, 2, 0, 0 ln 2


Icol0/col2 (r = 0) = 2, 1, 1, 2 ln 2

for B ∈ (w0 , v1 , h1.5 , w2 , sat),

for B ∈ (b0 , b1 , b2 , sat).


(9)
(10)

Proof. At r = 0, Bp = +1 for all p forces ψ0 (f ) = δf,0 ; Theorem 2.2 yields x̂(y) = 2−3 = 1/8 on the
c
64 closed loops forming a linear subspace C ∼
= F62 ⊂ F17
2 . Restricting C to R and R gives a linear subspace quotient whose uniform superposition has flat Schmidt spectrum of multiplicity 2k(R) , where
Rc
k(R) = dim(C)−dim(C∩FR
2 )−dim(C∩F2 ) equals the number of independent closed-loop parity constraints crossing ∂R. Direct linear-algebraic evaluation of the reduced density matrices over Q (verified entry-by-entry via 2k ρ2R = ρR in Suite A of verify_z2_lgt_cmi_v2.py, with the resulting exponent arithmetic and 3×2 incidences cross-checked by decide in cert_rect3x2_gauge_lattice_
and_stabilizer_exponents) yields (kAB , kBC , kB , kABC ) equal to (2, 2, 0, 4), (2, 4, 2, 4), (4, 4, 2, 4),
(2, 4, 4, 2), (2, 2, 4, 0) for AL/CR and (2, 2, 0, 2), (2, 2, 1, 2), (2, 2, 2, 1), (2, 2, 2, 0) for col0/col2, giving (9)–(10). Physically, inserting B = h1.5 severs all three horizontal rungs connecting the left
and right halves while leaving the two boundary columns v1 , v2 outside B, exposing 2 independent
electric-flux parity bits shared between AL B and BCR across the star-cutting interface, consistent
with the electric-center Shannon entropy decomposition [6, 7] (whose non-negativity split skeleton
is checked over Z in electric_center_shannon_decomposition).
5


Proposition 2.7 (Fawzi–RennerqFidelity Convention and ΣB Scaling Guardrail). For density
√ √
matrices ρ, σ, let Froot (ρ, σ) = Tr
ρσ ρ ∈ [0, 1] and Fsq (ρ, σ) = Froot (ρ, σ)2 . Then:
1. Exact convention equivalence: Whenever Froot (ρ, σ) > 0 (which holds for the Fawzi–Renner
recovery state whenever I(A:C|B) < ∞), −2 ln Froot (ρ, σ) = − ln Fsq (ρ, σ) (verified on real
intervals in Python Suite D; the corresponding integer bound rewrite is checked in Lean
fidelity_root_vs_squared_equiv). Thus the Fawzi–Renner theorem [4] yields a recovery
channel RB→BC such that ρ̃ABC := (IA ⊗ RB→BC )(ρAB ) satisfies
− ln Fsq ρABC , ρ̃ABC


= −2 ln Froot ρABC , ρ̃ABC


≤ I(A:C|B).

(11)

2. Arithmetic boundary-area scaling obstruction: Suppose an upper bound I(A:C|B) ≤ ΣB Kdecay
holds with boundary factor ΣB > 1. Purely arithmetically, one cannot deduce − ln Fsq ≤
Kdecay by dividing out ΣB unless ΣB is retained as a prefactor: for I = 5/2, ΣB =
3 ln 2 ∈ [2.079441, 2.079442], and Kdecay = 5/4 (checked in Python Suite D; an integer witness (3, 2, 5, 5) is checked in Lean fawzi_renner_boundary_scaling_obstruction), we have
I < ΣB Kdecay ∈ [2.599301, 2.599302] and − ln Fsq = I ≤ I, yet − ln Fsq = 5/2 > 5/4 = Kdecay .

3

Formal and Zero-Float Verification Methodology

To eliminate floating-point rounding ambiguity and unverified assumptions across every theorem
and finite-lattice table, we combine three complementary layers with explicit scope boundaries:
1. Lean 4.36.0 Module (lean/Z2LgtCmiV2.lean, lean/AuditAxioms.lean): Fifteen standalone Mathlib-free declarations compiled with -DwarningAsError=true and audited with
#print axioms, confirming zero sorryAx and zero custom axioms (Table 1). Because the
module is Mathlib-free (no real numbers, logarithms, or Hilbert spaces), Table 1 separates (a)
genuine universal combinatorial and geometric lattice proofs and finite kernel certificates from
(b) integer-level algebraic skeletons taking Schmidt, log-convention, or gap-ordering relations
as hypotheses.
2. AST-Audited Zero-Float Rational Verifier (scripts/verify_z2_lgt_cmi_v2.py): Pure
Python standard-library (fractions.Fraction) verifier whose self-audit parses its own AST
and forbids every float literal, float cast, or floating-point module (AST_AUDIT=ZERO_FLOAT_
√
AST_CLEAN). Outward-rounded 88-bit dyadic rational intervals enclose ·, ln(·) (with binary
scaling x = m · 2e performed prior to 96-bit truncation so every x > 0 terminates), and h(x) =
−x ln x via integer square roots and artanh remainders. For 2 × 2 (16 × 16 Hdual ), exact Cayley
orthogonalization constructs Qex = (I + S)−1 (I − S) over Q verifying Q⊤
ex Qex = I identically,
certifying eigenvalues via Weyl’s inequality and ground-state accuracy via Davis–Kahan [10]
with exact post-quantization unit-norm residual division (∥r∥2 /∥ψ0 ∥lo plus | ∥ψ0 ∥2 − 1 |). For
3 × 2 (64 × 64 Hdual ), r = 1/4 is certified by rational Jacobi sweeps plus an exact Ostrowski
polar-orthogonality residual bound on ∥Q⊤ Q − I∥F , while the other six couplings use sparse
diagonally-preconditioned rational CG together with quantized LDL⊤ + exact Weyl/Ostrowski
back-error certification of Sylvester inertia proving λ0 < rq + 1 < λ1 . Suite E runs 24 direct
adversarial red-team assertions (24/24 caught), producing canonical digest MASTER_SHA256
= fd9511f3...fc2819e (full 64-hex digest in results/z2_lgt_cmi_v2_verification.json
and pytest 4/4 PASS).
3. Companion Large-Lattice and Unconstrained ED (scripts/ed_5x2_scaling_and_
penalty.py): Standard IEEE-754 double-precision NumPy/SciPy exact diagonalization
(clearly labeled as non-interval companion numerics) applying Theorem 2.2 to the 5 × 2
lattice (27 links, 227 = 134,217,728 link states reduced to 1024 closed loops; eigenvector
residuals ∥Hψ0 − E0 ψ0 ∥2 ≤ 3.95 × 10−14 ) and sparse Lanczos diagonalization of the full
4096-dimensional 2 × 2 link Hamiltonian across ΛG ∈ {0, 1, 5, 20, 50, 200}.
6


Table 1: Exact Lean 4.36.0 formalization scope and verbatim #print axioms audit (lean/
Z2LgtCmiV2.lean, AuditAxioms.lean; -DwarningAsError=true, zero sorryAx). Abbreviations:
P=propext, C=Classical.choice, Q=Quot.sound.
Lean 4.36.0 Declaration

Category

Exact Formalized
Statement

Axioms

open_rect_euler_betti_identity
star_plaq_shared_zero_or_two
star_plaq_shared_even
global_edge_incidence_h_even
global_edge_incidence_v_even
exact_n8_factorial_denominator
cert_rect2x2_gauge_lattice_topology
cert_rect3x2_gauge_lattice_
and_stabilizer_exponents
cert_dual2x2_hamiltonian_
and_spearman_denominator
pure_state_cmi_saturation_identity

Univ. geom.
Univ. geom.
Univ. geom.
Univ. geom.
Univ. geom.
Finite cert.
Finite cert.
Finite cert.

P, Q
P, C, Q
P, C, Q
P, C, Q
P, C, Q
none
none
none

pure_state_two_sided_complement_symmetry

Int skeleton

fidelity_root_vs_squared_equiv
fawzi_renner_boundary_scaling_obstruction
electric_center_shannon_decomposition
nonmonotone_crossover_witness

Int skeleton
Int skeleton
Int skeleton
Int skeleton

|E| − |V | + 1 = |P | (∀nx , ny )
|∂p ∩ sv | ∈ {0, 2} (∀nx , ny )
|∂p ∩ sv | even ([Gv , Bp ] = 0)
Horiz. link incidence = 2
Vert. link incidence = 2
8! = 40320 ̸= 104 (decide)
2 × 2 (9V, 12E, 4P ) incidences
3 × 2 incidences & hardcoded
tuple sums
4Hdual (1) symm., Gershgorin
≥ −64, 8!
Saturation sum given Schmidt
hyps.
Complement symm. given
Schmidt hyps.
Bound rewrite given a = 2b
Integer witness (3, 2, 5, 5)
s = c + q, c, q ≥ 0 ⇒ s ≥ c, q
Integer ∆0 > ∆1 < ∆2
ordering

Finite cert.
Int skeleton

P, C, Q
P, Q
P, Q
none
P, Q
P, C, Q
P, C, Q

4

Certified Numerical Results

4.1

Exact 2 × 2 Crossover Audit: Monotone CMI vs. Non-Monotone Spectral
Gap

On the 2 × 2 lattice (9V, 12E, 4P ), we evaluate the standard Kogut–Susskind coupling parameterization JB = g −2 , hE = g 2 across the exact rational n = 8 grid gk = (7 + 4k)/14 (k = 0, . . . , 7,
spanning g = 1/2 to g = 5/2). For each gk , we certify the exact ground energy E0 , spectral gap
Q
∆(g), single- and full-plaquette Wilson loops W1×1 = ⟨Bp0 ⟩ and W2×2 = ⟨ 3p=0 Bp ⟩, effective string
tension σeff (g) = − 14 ln W2×2 , interior-star CMI IBFS (A2 :C2 |B2,BFS ), and empty-buffer mutual
information Iw0 (A2 :C2 ) = Isat (A2 :C2 |B2,sat ).
Table 2 and Fig. 1(a) display the zero-float certified values (every Cayley orthogonality residual
−12 , and every
Q⊤
ex Qex − I is identically 0 over Q, off-diagonal Frobenius residuals are ≤ 1.2 × 10
reduced density matrix in the closed-loop X-basis for the BFS partitions is completely diagonal,
max block size = 1). Interval comparisons prove rigorously:
hi (g ) < σ lo (g
lo
hi
1. Strict monotone confinement–CMI pairing: σeff
k
eff k+1 ) and IBFS (gk ) > IBFS (gk+1 )
−1
for all k = 0, . . . , 6, yielding Spearman rank correlation ρ = +1.00 between IBFS and σeff
with exact one-sided permutation probability p = 1/8! = 1/40320 ∈ [2.48015, 2.48016] × 10−5
(correcting Version 1’s 10−4 ).

2. Non-monotonicity of the spectral gap across the crossover: intervals certify ∆lo (1/2) >
∆hi (11/14) and ∆hi (11/14) < ∆lo (15/14) (7.5885 > 4.7298 < 9.0388). Thus the finitesize crossover minimum of ∆(g) near g ≈ 0.79 does not induce a non-monotonic bump in IBFS ,
cleanly decoupling CMI monotonicity with σeff from spectral-gap monotonicity.
lo
3. Positive Fawzi–Renner recovery floor: Throughout g ∈ [1/2, 5/2], IBFS
> 0 (decaying by nine
−10
orders of magnitude from 0.6569 to 6.63 × 10
nats), giving explicit certified upper bounds
on − ln Fsq via (11).

7


Table 2: Zero-float exact Cayley-certified 2 × 2 (12-link, 16 × 16 dual) coupling sweep (n = 8,
JB = g −2 , hE = g 2 ) from Suite B of verify_z2_lgt_cmi_v2.py. Certified interval half-widths
are ≤ 10−8 for E0 and ∆(g), ≤ 2 × 10−11 for IBFS , and ≤ 2.6 × 10−6 for σeff (amplified at g = 5/2
where W2×2 ≈ 3.3 × 10−9 ; parentheses indicate last-digit uncertainty bounds).
g

E0

1/2 (0.5000)
11/14 (0.7857)
15/14 (1.0714)
19/14 (1.3571)
23/14 (1.6429)
27/14 (1.9286)
31/14 (2.2143)
5/2 (2.5000)

W1×1

∆(g)

−16.156935
−9.440444
−14.105009
−22.182028
−32.413184
−44.642370
−58.840977
−75.002048

7.588522
4.729840
9.038810
14.695500
21.579178
29.750249
39.222370
49.998976

0.989145
0.595415
0.188529
0.073628
0.034313
0.018071
0.010399
0.006400

W2×2

σeff

0.9632271116
0.009367
0.1797346169
0.429068
0.0023725829
1.510944
0.0000568377
2.443828
0.0000026922
3.206286
0.0000002073 3.847304(1)
0.0000000227 4.399815(1)
0.0000000033 4.885230(3)

50

8 σeff (g) (rescaled)

10−2
40

10−4

30

10−6

20

Gap Δ(g) and 8 σeff (g)

Conditional mutual information IBFS (nats)

Spectral gap Δ(g)

10

10−8
Gap min: Δ(11/14) = 4.73

0
0.50

0.75

1.00

1.25

1.50

1.75

2.00

2.25

Iw0 (nats)

−1

6.569103 × 10
3.8410 × 10−6
7.561657 × 10−2 3.5085 × 10−5
5.697155 × 10−4 1.06 × 10−8
1.198064 × 10−5
< 10−10
−7
5.52097 × 10
< 10−10
4.2214 × 10−8
< 10−10
−9
4.621 × 10
< 10−10
−10
6.63 × 10
< 10−10

(b) 3 × 2 lattice (17 links): star-cutting jumps & Lemma 2.5 return

IBFS (A : C|B) (nats)

Conditional mutual information I(A : C|B) (nats)

(a) 2 × 2 lattice (12 links): monotone IBFS vs. non-monotone gap
100

IBFS (nats)

10

0

10−1
10−2
10−3
10−4
10−5
10−6
10−7

Gauge coupling g (JB = g −2 , hE = g 2 )

AL/CR, r = 1.00

AL/CR, r = 0.25

r = 0 stabilizer 2ln 2

AL/CR, r = 0.50

w0
(∅)

2.50

AL/CR, r = 0.05

v1
(cut)

col0/2 (r = 0.25, b0 → sat)

h1.5
(center)

w2
(sym)

sat
((AC)c )

Figure 1: (a) Exact Cayley-certified 2 × 2 coupling sweep (n = 8, 12 links): IBFS (A:C|B) decreases
strictly monotonically with σeff (g) even as the spectral gap ∆(g) dips non-monotonically to
∆(11/14) = 4.7298 at the crossover. (b) Zero-float certified 3 × 2 (17-link) CMI across buffer
topologies: AL/CR exhibits dramatic star-cutting jumps at v1 and h1.5 (converging to the exact
r = 0 stabilizer peak 2 ln 2, black star), exact complement symmetry w2 = v1 , and Lemma 2.5
saturation return sat = w0 ; the 4-point col0/col2 profile at r = 0.25 (b0 , b1 , b2 , sat) is aligned at
endpoints w0 , sat with intermediate rungs placed at x = 1.33, 2.67 for direct contrast.

4.2

Exact 3 × 2 Non-Monotonicity, Star-Cutting Jumps, and Pure-State Saturation

On 3 × 2 (12V, 17E, 6P , 64 × 64 dual Hamiltonian with JB = 1, hE = r), Suite A certifies the exact
r = 0 stabilizer limit and Suite C certifies seven couplings r ∈ {0.05, 0.15, 0.25, 0.35, 0.50, 1.00, 2.00}
via zero-float rational arithmetic. At r = 1/4, full 64 × 64 Jacobi+Ostrowski diagonalization
certifies ∆(1/4) ∈ [1.96019216, 1.96019217] with residual ≤ 5.8 × 10−13 ; at the other six couplings,
certified LDL⊤ Sylvester inertia proves ∆ > 1 − 10−14 and PCG ground-state residuals are ≤ 10−15
(max smaller-side Schmidt block size 4 across all subsets).
Table 3 and Fig. 1(b) establish three exact structural behaviors across all couplings:
• Exact Lemma 2.5 identities: Across every r, interval differences I(sat)−I(w0 ) (and I(sat)−I(b0 )
for col0/col2) and I(w2 ) − I(v1 ) rigorously contain 0.
• Upward star-cutting jumps (exact unrounded interval ratios): In AL/CR, adding the star-cutting
vertical column B = v1 increases CMI strictly above w0 at every r > 0—by 50.0× at r = 0.25,
713× at r = 0.05, 1161× at r = 1.00, and 1.61 × 104 × at r = 2.00—while conditioning on the
central rungs B = h1.5 boosts CMI by 7613× at r = 0.25, 2.28 × 105 × at r = 1.00, 1.59 × 106 ×
8


Table 3: Zero-float certified 3 × 2 (17-link, 64 × 64 dual) CMI (nats) across r = hE /JB for AL/CR
and col0/col2 (Suites A and C). At every r, I(w2 ) = I(v1 ), I(sat) = I(w0 ), I(b2 ) = I(b1 ), and
I(satcol ) = I(b0 ) hold identically within certified rational intervals.
AL/CR (w2 =v1 , sat=w0 )
r

E0

w0

v1

0 (exact) −6.000000
0
0.05
−6.029148 8.5262×10−7
0.15
−6.309226 4.3940×10−5
∗
0.25
−6.973723 8.3195×10−5
0.35
−8.005387 3.7713×10−5
0.50
−9.974193 5.9595×10−6
1.00
−17.747232 4.5278×10−8
2.00
−34.374669 2.0828×10−10
∗

col0/col2 (b2 =b1 , sat=b0 )
h1.5

0
6.0757×10−4
3.8407×10−3
4.1618×10−3
2.2488×10−3
7.3512×10−4
5.2573×10−5
3.3510×10−6

b0

b1

2 ln 2 (1.38629) 2 ln 2 (1.38629) ln 2 (0.69315)
1.35902
1.38195
0.69082
1.08980
1.30503
0.65136
0.63334
1.06650
0.53165
0.30663
0.77775
0.38785
0.10862
0.48367
0.24146
0.01033
0.16335
0.08165
0.00085
0.05134
0.02567

At r = 1/4, full 64 × 64 Jacobi+Ostrowski certifies ∆(1/4) ∈ [1.96019216, 1.96019217].

Table 4: Companion 5 × 2 (27-link, 1024-loop) ED results from z2_lgt_5x2_and_penalty.json
(residual ∥Hψ0 − E0 ψ0 ∥2 ≤ 3.95 × 10−14 ; I(sat) = I(w0 ) verified to < 10−15 ).
col0/col4 plaquette walls (nats)
r
0.15
0.25
0.50
1.00

∆5×2

w0 (=sat)

1.6811
1.7850
3.4240
7.6024

−5

6.35×10
1.59×10−4
9.08×10−6
5.32×10−8

w1 (P1 )
−5

4.05×10
1.01×10−4
1.27×10−5
2.98×10−7

w2 (P1 P2 )
−6

4.59×10
1.11×10−5
5.82×10−7
2.94×10−9

AL/CR strips (nats)

ctr(P2 )
−6

3.76×10
7.89×10−6
4.37×10−7
2.44×10−9

w0 (=sat)
−8

1.21×10
6.60×10−8
2.43×10−10
1.06×10−14

v1 (cut)
−7

7.08×10
2.19×10−6
2.50×10−8
1.13×10−11

ctrh2.5
2.84×10−9
1.81×10−8
2.01×10−10
3.57×10−14

at r = 0.05, and 4.06 × 106 × at r = 2.00, approaching the exact Theorem 2.6 electric-center
plateau 2 ln 2 = 1.38629436.
• Contrast with plaquette-aligned col0/col2: Adding one or two central rungs (b1 , b2 ) halves
CMI relative to b0 (e.g., 1.0665 → 0.5316 at r = 0.25, mirroring 2 ln 2 → ln 2 at r = 0) before
returning identically to b0 at full saturation b3 = sat.

4.3

Scaling to 5 × 2 (27 Links) and Unconstrained 212 Gauss-Law Penalty Audit

To test whether spatial buffer screening emerges once A and C are separated by multiple interior
plaquette columns, we apply Theorem 2.2 to the 5 × 2 lattice (18V, 27E, 10P , reducing 227 ≈
1.34 × 108 link states to 1024 closed loops; eigenvector residuals ≤ 3.95 × 10−14 ). Table 4 and
Fig. 2(a) reveal a sharp geometric dichotomy:
• Plaquette-wall screening (col0/col4): In the magnetic/crossover regime (r = 0.15, 0.25),
widening the buffer from w0 through full plaquette columns w1 (P1 ) → w2 (P1 P2 ) to the
centered column ctr(P2 ) screens CMI monotonically by 16.9× (r = 0.15) and 20.2× (r = 0.25:
1.5926 × 10−4 → 1.0079 × 10−4 → 1.1127 × 10−5 → 7.8942 × 10−6 nats) before Lemma 2.5
returns I(sat) identically to I(w0 ). In the electric-dominated regime (r = 0.50, 1.00), attaching
a single adjacent column w1 (P1 ) initially raises CMI slightly (cutting column-1 stars adjacent
to Ac0 ), after which w2 and ctr(P2 ) again suppress CMI by 20.8× (r = 0.50) and 21.8×
(r = 1.00).
• Boundary star-cutting amplification (AL/CR): At r = 0.25, inserting the star-cutting line
v1 jumps CMI upward by 33.1× (6.597 × 10−8 → 2.186 × 10−6 ), and at r = 1.00 by 1069×
(1.06 × 10−14 → 1.13 × 10−11 ), whereas the centered horizontal cut ctrh2.5 at r = 0.25 reduces
CMI by 3.64× below w0 (1.814 × 10−8 ).

9


(b) 2 × 2 full 212 link space: exact HKS vs. εZ ∑Zℓ noise

(a) 5 × 2 lattice (27 links, 1024 loops): wall screening vs. star cuts
10−4

Leakage / infidelity / CMI deviation

Conditional mutual information I(A : C|B) (nats)

100

33.1 × star-cut jump (v1 )

10−5

20.2 × screening

10−6

10−7

10−8

col0/4, r = 0.15
col0/4, r = 0.25
col0/4, r = 0.50

10−9

10−2
10−4
10−6
10−8

BW envelope |E|(εZ /2ΛG )2
⟨VG ⟩ = ⟨∑(1 − Gv )/2⟩ (εZ = 0.25)
v

10−10

State infidelity 1 − |⟨ψ|ψ0 ⟩|2
exact
|IBFS (ΛG ) − IBFS
|

10−12

Pure HKS (εZ = 0): exact ( ∼ 10−14 )

10−14

col0/4, r = 1.00
AL/CR, r = 0.25 (w0 , v1 , c2 , ctr, sat)

w0
(∅)

w1
(p1 )

w2
(p1 p2 )

ctr
(p2 )

10−16

sat
((AC)c )

100

101

102

Gauss-law penalty strength ΛG

Figure 2: (a) Companion 5 × 2 (27-link, 1024-loop) benchmark: centered plaquette walls
(col0/col4) screen CMI by 20.2× at r = 0.25 before Lemma 2.5 saturation return, whereas
boundary star cuts (v1 in AL/CR) jump upward by 33.1×. (b) Full 4096-dimensional 2 × 2 Gausslaw penalty audit (g = 0.5; ΛG = 0 is omitted from the log axis and tabulated in Table 5): pure HKS
(ϵZ = 0) has zero ground-state leakage across all ΛG (∼ 10−14 machine precision), while explicit
P
gauge-breaking ϵZ ℓ Zℓ noise (ϵZ = 0.25) decays strictly as Λ−2
G matching the Brillouin–Wigner
envelope |E|(ϵZ /2ΛG )2 .
Table 5: Full 212 = 4096-dimensional 2 × 2 Gauss-law penalty audit (g = 1/2, JB = 4, hE = 1/4).
Pure HKS (ϵZ = 0) exhibits exact ground-state invariance for all ΛG ≥ 0 while ΛG lifts staticcharge excitations; explicit gauge-breaking noise (ϵZ = 0.25) obeys the O(Λ−2
G ) Brillouin–Wigner
scaling (6).
Pure HKS + ΛG VG (ϵZ = 0)

With noise ϵZ

ℓ Zℓ (ϵZ = 0.25)

P

ΛG

∆full

|∆E0 |

|∆IBFS |

⟨VG ⟩

1 − |⟨ψ|ψ0 ⟩|2

|∆IBFS |

0
1
5
20
50
200

0.008782
2.008782
7.588522
7.588522
7.588522
7.588522

7.1 × 10−15
7.1 × 10−15
7.1 × 10−15
2.1 × 10−14
0.0
9.9 × 10−14

8.9 × 10−16
4.4 × 10−16
1.3 × 10−15
8.9 × 10−16
4.4 × 10−16
1.8 × 10−15

—
6.008 × 10−1
1.515 × 10−2
9.363 × 10−4
1.499 × 10−4
9.373 × 10−6

—
2.713 × 10−1
7.552 × 10−3
4.681 × 10−4
7.493 × 10−5
4.686 × 10−6

—
9.354 × 10−2
2.569 × 10−5
5.705 × 10−6
9.463 × 10−7
5.947 × 10−8

Finally, Table 5 and Fig. 2(b) verify both parts of Proposition 2.4 directly in the unconstrained
212 = 4096-dimensional 2 × 2 link space at g = 1/2 (JB = 4, hE = 1/4, exact E0 = −16.1569347142,
∆dual = 7.5885217339, IBFS = 0.6569102931). For pure HKS (ϵZ = 0), the ground state matches
the exact dual lift to 1.7 × 10−14 infidelity even at ΛG = 0, whereas the unconstrained spectral
gap jumps from 0.008782 (ΛG = 0) to 2.008782 (ΛG = 1, exact +2ΛG shift of a 2-charge static
P
pair) and locks onto ∆dual = 7.588522 for ΛG ≥ 5. When explicit gauge-breaking noise ϵZ ℓ Zℓ
(ϵZ = 0.25) is added, state infidelity at ΛG = 50 equals 7.493 × 10−5 , agreeing to three significant
digits with the Brillouin–Wigner prediction |E|(ϵZ /2ΛG )2 = 12(0.25/100)2 = 7.500 × 10−5 (and
⟨VG ⟩ = 1.499 × 10−4 ≈ 2 × 7.493 × 10−5 ), while |∆IBFS | drops from 9.35 × 10−2 (ΛG = 1) to
5.95 × 10−8 (ΛG = 200).

5

Discussion, Limitations, and Open Problems

Our verified results establish a clean geometric and algebraic picture of conditional mutual
information in finite open-boundary Z2 lattice gauge theory. Three practical lessons stand out for

10


quantum-information studies of gauge theories:
1. Buffer topology must respect Gauss-law stars: Simply enlarging a link buffer B in a gauge
theory does not guarantee monotonic CMI suppression. Cuts that bisect vertex stars activate
electric-center parity correlations (Theorem 2.6, reaching 2 ln 2 at r = 0 and boosting CMI by
up to 4.06 × 106 × on 3 × 2 h1.5 and 1069× on 5 × 2 v1 ), while approaching B = (AC)c on a
pure state necessarily returns I(A:C|B) to I(A:C) (Lemma 2.5). Reliable spatial screening
requires interior, plaquette-aligned buffers strictly separated from saturation, as demonstrated
by the 20.2× suppression on 5 × 2.
2. Confinement trends and spectral-gap behavior decouple across finite crossovers: On 2 × 2, IBFS
−1
tracks σeff
strictly monotonically across g ∈ [1/2, 5/2] even though ∆(g) exhibits a sharp
crossover minimum at g = 11/14. Hence finite-size CMI monotonicity with σeff should not be
conflated with monotonic gap opening.
3. Exact dual reduction beats ad-hoc penalties, and ΣB cannot be divided out of Fawzi–Renner:
Closed-Loop Hadamard Duality (Theorem 2.2) eliminates gauge-leakage questions entirely
while reducing the Hilbert space exponentially (227 → 210 on 5 × 2), and Proposition 2.7
enforces exact bookkeeping between CMI, root/squared fidelity, and boundary area prefactors.
Explicit limitations. All theorems and certified intervals reported here apply strictly to finite
open rectangular lattices in (2 + 1)D Abelian Z2 LGT (2 × 2, 3 × 2, and 5 × 2). We do not extract
thermodynamic-limit correlation lengths or exponential CMI decay rates in the infinite-volume limit,
nor do we make any claim concerning (3 + 1)D non-Abelian Yang–Mills mass gaps or continuum
quantum field theory. Extending the Closed-Loop Hadamard reduction to larger Lx × Ly strips via
sparse Lanczos/MPS solvers, and formulating analogous center-aware buffer criteria for non-Abelian
discrete gauge groups, remain open problems for future work.
Reproducibility. All Lean 4.36.0 proofs (lean/Z2LgtCmiV2.lean, lean/AuditAxioms.lean),
the zero-float AST-audited verifier (scripts/verify_z2_lgt_cmi_v2.py), the 5 × 2/212 companion benchmark (scripts/ed_5x2_scaling_and_penalty.py), figure generator, pytest suite,
and verified JSON digests are archived in the public MIT repository https://github.com/
lluiseriksson/z2-lgt-cmi-recoverability-v2.

References
[1] J. Kogut and L. Susskind, “Hamiltonian formulation of Wilson’s lattice gauge theories,” Phys.
Rev. D 11, 395–408 (1975).
[2] F. J. Wegner, “Duality in generalized Ising models and phase transitions without local order
parameters,” J. Math. Phys. 12, 2259–2272 (1971).
[3] E. Fradkin and S. H. Shenker, “Phase diagrams of lattice gauge theories with Higgs fields,”
Phys. Rev. D 19, 3682–3697 (1979).
[4] O. Fawzi and R. Renner, “Quantum conditional mutual information and approximate Markov
chains,” Commun. Math. Phys. 340, 575–611 (2015).
[5] D. Sutter, O. Fawzi, and R. Renner, “Universal recovery map for approximate Markov chains,”
Proc. R. Soc. A 472, 20150623 (2016).
[6] W. Donnelly, “Decomposition of entanglement entropy in lattice gauge theory,” Phys. Rev. D
85, 085004 (2012).
[7] H. Casini, M. Huerta, and J. A. Rosabal, “Remarks on entanglement entropy for gauge fields,”
Phys. Rev. D 89, 085012 (2014).
11


[8] S. Ghosh, R. M. Soni, and S. P. Trivedi, “On the entanglement entropy for gauge theories,”
JHEP 09, 069 (2015).
[9] K. Kato and F. G. S. L. Brandão, “Quantum approximate Markov chains are thermal,”
Commun. Math. Phys. 370, 117–149 (2019).
[10] C. Davis and W. M. Kahan, “The rotation of eigenvectors by a perturbation. III,” SIAM J.
Numer. Anal. 7, 1–46 (1970).

12
