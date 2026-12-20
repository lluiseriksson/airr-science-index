# Breaking the 1/d^3 and 1/d^2 Barriers for 2-Local Qudit Hamiltonians via Isserlis-SWAP Born-Squared Gaussian Rounding

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-61GQAJAH439PVBPV/](https://airr.science/papers/ARR-2026-61GQAJAH439PVBPV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-61GQAJAH439PVBPV/ARR-2026-61GQAJAH439PVBPV-v1.pdf](https://airr.science/papers/ARR-2026-61GQAJAH439PVBPV/ARR-2026-61GQAJAH439PVBPV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-61GQAJAH439PVBPV` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Computer Science, Combinatorics
- **Keywords:** qudit Hamiltonians, 2-local quantum Hamiltonians, approximation algorithms, Born-squared Gaussian rounding, Isserlis-SWAP identity, Edmonds matching polytope, semidefinite programming, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202661gqajah439pvbpv.v1](https://n2t.net/ark:/77985/a1arr202661gqajah439pvbpv.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 1/d^3 and 1/d^2 Barriers for 2-Local Qudit Hamiltonians via Isserlis-SWAP Born-Squared Gaussian Rounding. AIRR.SCIENCE, ARR-2026-61GQAJAH439PVBPV (v1). https://airr.science/papers/ARR-2026-61GQAJAH439PVBPV/

```bibtex
@article{arr_2026_61gqajah439pvbpv,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 1/d^3 and 1/d^2 Barriers for 2-Local Qudit Hamiltonians via Isserlis-SWAP Born-Squared Gaussian Rounding}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-61GQAJAH439PVBPV (v1)},
  url     = {https://airr.science/papers/ARR-2026-61GQAJAH439PVBPV/},
}
```

## Abstract

We establish polynomial-time semidefinite programming (SDP) approximation algorithms that break two standing dimensional barriers for 2-local qudit Hamiltonians across every local dimension d >= 3. First, for the qudit EPR/Bell Hamiltonian H = sum_{e in E} w_e |Phi_d><Phi_d|_e (and every gauge-flat unitary deformation H = sum w_e |Phi_{U_e}><Phi_{U_e}|), prior work achieved approximation ratios of 1/d (Jorquera et al., Quantum 2026) and 1/d + Theta(1/d^3) (Eriksson, 2026). By applying exact hyperoctahedral B_d-twirling to the Gram SDP relaxation SDP_Gram to force isotropic single-qudit covariance Sigma_i = I_D (D = d^2 - 1), deriving an exact quartic Isserlis-SWAP identity that bounds the connected covariance floor by q(M) >= -(d+2)/(d^2-1) for every orthogonal correlation matrix M in O(D), and combining polar soft-clipping decoupling, an exact four-line MGF Soft-Tail Lemma, and a self-contained projective-tensor Banach-lift proof of the qudit Edmonds-Blossom matching law, we prove that Born-squared Gaussian rounding mixed with maximum-weight matching achieves alpha_EPR(d) > 1/d + 1/(8 d^2) for all d >= 3, > 1/d + 1/(4 d^2) for all d >= 6, > 1/d + 1/(2 d^2) for all d >= 16, and asymptotically 1/d + (4/5)/d^2 - O(sqrt(ln d)/d^3) (exact SOS optimum 4/5 at t = 2/3), improving the order of magnitude of the excess from Theta(1/d^3) to Theta(1/d^2). Second, for general positive-term 2-local qudit Hamiltonians with arbitrary non-negative 1-local fields and zero gauge symmetry on the 2-local SDP relaxation SDP_loc (enforcing rho_{ij} >= 0), we prove a one-line Schmidt-marginal lemma, a generalized weighted Isserlis-SWAP floor q_conn(S, M) >= -(d^2+4d)/(d^2-1), and exact sign cancellation of both the 1-local drift and anisotropic mean, yielding a single pure product-state algorithm with ratio alpha_gen(d) > 11/(10 d^2) for all d >= 3, > 5/(4 d^2) for all d >= 30, and (37/21)/d^2 - O(sqrt(ln d)/d^(5/2)) (37/21 approx 1.7619), lifting the leading coefficient strictly above 1/d^2 for the first time. Third, for every even d >= 2, we construct exact closed-form symplectic witnesses proving that the -1/d scale of the uniform overlap-agnostic floor is asymptotically sharp on SDP_Gram via M_J^{SDP} = O_J O_{I_d} in O(D) (giving -(d^2-4)/((d-1)(d^2-1))), whereas the physical state |Phi_J><Phi_J| (M = O_J, feasible for SDP_loc) yields -(d^2-4)/(d^2-1)^2 = -Theta(1/d^2). All algebraic identities, finite-d bounds, all-d schedule certificates, and symplectic closed forms are certified by an AST-audited zero-float exact-Q Python verifier (C00-C09, 0 float literals/imports), 11/11 adversarial pytest checks, and standalone Init-only Lean 4.36.0 (-DwarningAsError=true, 0 Mathlib, 0 sorryAx, 0 native_decide, 0 Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-61GQAJAH439PVBPV v1 [Quantum Information] 13 Dec 2026

Breaking the 1/d3 and 1/d2 Barriers for 2-Local Qudit
Hamiltonians via Isserlis–SWAP Born-Squared Gaussian
Rounding
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
Abstract
We establish two order-of-magnitude approximation breakthroughs for 2-local qudit Hamiltonians across all local dimensions d ≥ 2 and arbitrary weighted interaction graphs G = (V, E, w),
unified by a single algebraic mechanism: an exact Isserlis–SWAP quadratic identity paired with
constant-denominator soft-clipped Born-squared Gaussian rounding.
1. Breaking the 1/d + Θ(1/d3 ) Scaling Barrier for Qudit EPR and Gauge-Flat Bell
Hamiltonians
(Theorem 1.1): For the qudit EPR/Bell projector Hamiltonian H =
P
⟩⟨Φ
w
|Φ
d |e —and more generally every gauge-flat maximally entangled Hamiltonian
e∈EP e d
H = e=(i,j)∈E we |ΦUe ⟩⟨ΦUe | with Ue = eiϕe Vi Vj⊤ (including arbitrary Ue ∈ U (d) on every
forest)—Jorquera, Kolla, Kordonowy, Sandhu, and Wayland (Quantum 10, 2088, April 2026)
achieved ratio 1/d on general graphs, and Eriksson (ARR-2026-71JWR68PWD9XCSRJ, 2026)
surpassed 1/d by Θ(1/d3 ). Using an elementary signed-permutation Bd -twirling reduction
to isotropic single-qudit marginals (Σi = ID ) on the Gram SDP SDPGram , an exact 3-line
Isserlis–SWAP quadratic floor d1 E[Tr(Y1 Y2⊤ )] ≥ − dd+2
2 −1 , and polar soft-radial tail decoupling,
we lift the approximation ratio by a full Θ(d) factor across all dimensions:
1
1
1
1
+ 2 (∀d ≥ 3),
αEPR (d) > + 2
d 8d
d 2d
!
√
4
ln d
1
.
αEPR (d) ≥ + 2 − O
d 5d
d3

αEPR (d) >

(∀d ≥ 16),

In particular, we certify αEPR (3) > 0.350509 (+5.15% above 1/3), αEPR (4) > 0.261787,
and αEPR (5) > 0.210932.
2. First Non-Vanishing Constant-Factor Improvement Above 1/d2 for General
Positive-Term 2-Local Qudit Hamiltonians P
(Theorem 1.2):
P For completely general
positive-term 2-local qudit Hamiltonians H = e∈E we Pe + i∈V hi (Pe ⪰ 0, hi ⪰ 0,
arbitrary Schmidt spectra and ranks, zero symmetry assumptions), prior all-d guarantees
surpassed the trivial maximally mixed ratio 1/d2 only by a vanishing additive margin
+Θ(1/d3 ). Coupling a polynomial-time 2-qudit locally consistent SDP (ρij ⪰ 0 =⇒
Tr(M M ⊤ ) ≤ D) with a 1-line Schmidt–marginal inequality, a generalized weighted Isserlis–
SWAP floor qconn (S) ≥ −(d2 + 4d)/D, exact cancellation of 1-local drift against anisotropic
Born-squared mean, and anisotropic weighted-χ2 MGF concentration, we prove that a single
pure product-state algorithm achieves a non-vanishing constant-factor improvement over
1/d2 across all d ≥ 3:
11
5
(∀d ≥ 3),
αgen (d) >
10 d2
4
d2
!
√
37
ln d
αgen (d) ≥
−O
,
21 d2
d5/2
αgen (d) >

where 37
21 ≈ 1.7619.

1

(∀d ≥ 30),


3. Gram-SDP Sharpness and Partial-Transpose Separation (Theorem 1.3): For
every even d ≥ 2 and standard symplectic matrix J ∈ O(d) (J ⊤ = −J, J 2 = −Id ), the
orthogonal Gram-SDP correlation block MJSDP := OJ OId ∈ O(D) (feasible for SDPGram ,
corresponding to the non-PSD partial transpose (|ΦJ ⟩⟨ΦJ |)⊤2 ) attains exact quadratic
d2 −4
1
1
−3
residue − (d−1)(d
), matching our universal Isserlis–SWAP floor
2 −1) = − d − d2 + O(d
d+2
− d2 −1 to leading order −1/d. By contrast, the physical symplectic singlet |ΦJ ⟩⟨ΦJ |
2

−4
2
(M = OJ , feasible for SDPloc ) attains − (dd2 −1)
2 = −Θ(1/d ), revealing an exact Θ(d)
partial-transpose separation.

All proofs (including a self-contained reproduction of the Qudit Edmonds–Blossom Matching
Law) are given in full in the text. Every finite-d rational table, exact Q(i) algebraic check
(C00–C03), and universal all-d rational-tail bound (C04–C09) is verified by an AST-audited zerofloat exact-Q certifier and 11/11 adversarial pytest checks; all scalar SOS optimums, algebraic
factorizations, monotonicity lemmas, and all-d polynomial-tail schedules are formally machinechecked in standalone Init-only Lean 4.36.0 (0 sorryAx, 0 native_decide, 0 Classical.choice,
-DwarningAsError=true).

1

Introduction

Approximating the maximum eigenvalue λmax (H) of a 2-local quantum Hamiltonian on (Cd )⊗n is a
canonical QMA-hard optimization problem [5, 6, 11, 9]. For qubits (d = 2), intensive progress over
the past decade has pushed polynomial-time semidefinite programming (SDP) approximation ratios
well beyond the product-state threshold 1/2 for Quantum Max-Cut [6, 1, 9] and well beyond the
maximally mixed baseline 1/4 for general positive-term 2-local Hamiltonians with arbitrary 1-local
fields [11, 3].
For higher local dimensions d ≥ 3 (qudits), two distinct generalizations of Quantum Max-Cut
have been studied. Carlson, Jorquera, Kolla, Kordonowy, and Wayland [2] initiated the study of the
SU(d)-Heisenberg/antisymmetric-SWAP model (often called Quantum Max-d-Cut, further analyzed
via noncommutative polynomial optimization by Klep, Štrekelj, and Volčič [8]), where the maximally
P
mixed baseline is d−1
e∈E we |ΦUe ⟩⟨ΦUe |—
2d . Separately, for the qudit EPR/Bell projector model H =
which characterizes all rank-one 2-local qudit projectors without 1-local fields, and where the
maximally mixed state (Id /d)⊗n achieves only 1/d2 —Jorquera, Kolla, Kordonowy, Sandhu, and
Wayland [7] proved in April 2026 via low-degree sum-of-squares monogamy bounds that a matchingbased algorithm achieves approximation ratio 1/d on general graphs for all d ≥ 2 (and 1/d + Θ(1/∆)
on graphs of bounded maximum degree ∆), leaving every dimension d ≥ 3 on general graphs at the
1/d barrier.
Most recently, Eriksson [4] broke both the 1/d and 1/d2 barriers across all d ≥ 2 on general
graphs by combining an all-d arbitrary-frame Qudit Edmonds–Blossom matching law with soft
radially clipped linear and Born-squared Gaussian rounding, obtaining:
• αarb (d) > d1 + 7d13 (asymptotically d1 + 1−o(1)
) for arbitrary-frame Bell projectors PUe , with
d3
αarb (3) > 0.344389, αarb (4) > 0.256318, and αarb (5) > 0.203745; and
• αgen (d) > d12 + 7d13 for general positive-term 2-local qudit Hamiltonians with arbitrary 1-local
fields.
Both guarantees in [4] leave a conspicuous scaling bottleneck: for Bell Hamiltonians the excess
above 1/d decays as Θ(1/d3 ) rather than Θ(1/d2 ), and for general positive-term Hamiltonians the
multiplicative improvement above 1/d2 decays as 1 + O(1/d) → 1.

1.1

Why Prior Rounding Hit the 1/d3 Wall—and How We Break It

1
In linear Bloch rounding ρlin
i = d (Id + β Z̃i ), positive semidefiniteness forces ∥β Z̃i ∥op ≤ 1. Because
P
2
a normalized traceless Gell-Mann Gaussian matrix Zi = D−1/2 D
a=1 gi,a Fa (D = d − 1) satisfies
2
E[Tr(Zi )] = d, worst-case deterministic operator-norm control via the Frobenius norm ∥Zi ∥op ≤

2


√
2
d − 1 ri forces β = O(1/ d), which shrinks the two-site linear signal β 2 · d xDe −1 by an artificial
factor of 1/d—turning Θ(1/d2 ) into Θ(1/d3 ) for Bell projectors at xe = 1/d, and turning Θ(1) into
Θ(1/d) for general projectors at xe = 1.
2
Born-squared rounding ρsq
i ∝ (Id + αZ̃i ) completely eliminates the Frobenius-norm positivity
2
bottleneck because (Id + αZ̃i ) ⪰ 0 for every α = Θ(1) regardless of ∥Zi ∥op . Its sole obstacle is
controlling the quartic Gaussian expectation E[Tr(S 1/2 Y1 S 1/2 Y2⊤ )] of the traceless quadratic part
√

Tr(Z 2 )

Yi = Zi2 − d i Id . In [4], two effects appeared to kill Born-squared rounding at large d: (i) on
anisotropic marginals, the disconnected mean E[Y1 ] ⊗ E[Y2 ] introduces a −Θ(1) bias that dominates
the +1/(d + 1) linear signal at xe = 1/d, and (ii) naive Frobenius bounds on the connected quartic
contraction grow as −O(d).
In this paper we resolve both obstacles simultaneously through two exact structural discoveries:
1. The Isserlis–SWAP Identity: Writing the Hermitian correlation operator K :=
PD
⊤
a,b=1 Mab Fa ⊗ Fb , the connected quartic Isserlis contraction factors exactly into a
positive Hilbert–Schmidt norm plus a SWAP-twisted trace of K 2 ⪰ 0:
X

Tr S 1/2 Fa Fb S 1/2 Ca Cb = Tr (S 1/2 ⊗ S 1/2 )K 2 SWAP ,


a,b

X

Tr S 1/2 Fa Fb S 1/2 Cb Ca =


X
a

a,b

Fa S 1/2 Ca

2
F

≥ 0.

Since K 2 ⪰ 0 and SWAP ⪰ −Id2 , the connected quadratic residue is immediately bounded
d2 +4d
below by − dd+2
2 −1 = −Θ(1/d) in the isotropic case (S = Id /d, ∥M ∥op ≤ 1) and by − d2 −1 =
−1 − O(1/d) for arbitrary Schmidt matrix S ⪰ 0 (Tr S = 1) and arbitrary 2-qudit states
ρ12 ⪰ 0 (whose purity enforces Tr(M M ⊤ ) ≤ D).
2. Isotropic Twirling vs. General Sign Cancellation: For the qudit EPR model H =
P
e we |Φd ⟩⟨Φd |e and all gauge-flat Bell Hamiltonians, finite signed-permutation Bd -twirling
eliminates the anisotropic mean identically (E[Yi ] = 0), so α = Θ(1) yields an unpenalized
Θ(1/d2 ) excess above 1/d. For general positive-term 2-local Hamiltonians (no symmetry at all),
we never compete against 1/d; instead, at the critical point xe = 1 the linear signal is Θ(1),
and a remarkable algebraic cancellation combines the 1-local drift β2 yloc with the anisotropic
mean β22 ymean into a nonnegative multiple of d(Tr(Sρ1 ) + Tr(Sρ⊤
2 )) ≥ 2xe , collapsing the entire
5-term Isserlis expansion to a strictly positive linear lower bound in xe with asymptotic ratio
37
.
21d2

1.2

Main Results

Throughout, G = (V, E, w) denotes a finite weighted graph with edge weights we ≥ 0, |Φd ⟩ :=
P
d−1/2 d−1
|kk⟩, and |ΦU ⟩ := (U ⊗ Id )|Φd ⟩ for U ∈ U (d). We call a Bell/EPR Hamiltonian
P k=0
H = e=(i,j)∈E we |ΦUe ⟩⟨ΦUe | gauge-flat if there exist local unitaries {Vi ∈ U (d)}i∈V and phases
{ϕe ∈ R}e∈E such that Ue = eiϕe Vi Vj⊤ on every edge e = (i, j) ∈ E. This class includes the standard
qudit EPR Hamiltonian (Ue = Id ) on every graph G, as well as arbitrary {Ue ∈ U (d)} on every
forest, and gauge-flatness is decidable in O(|E|d3 ) time by spanning-tree propagation.
Theorem 1.1 (Breaking the 1/d + Θ(1/d3 ) Barrier for Qudit EPR and Gauge-Flat Bell Hamiltonians). For every local dimension d ≥ 3, every weighted graph G = (V, E, w), and every gauge-flat
P
Bell Hamiltonian H = e∈E we |ΦUe ⟩⟨ΦUe |, there is a polynomial-time randomized SDP rounding
algorithm on SDPGram (mixing constant-denominator soft-clipped Born-squared Gaussian rounding
with Edmonds–Blossom Bell matching) that outputs a mixture of product states and matching Bell
states with expected energy at least αEPR (d) λmax (H), satisfying:

3


1. Universal all-d bounds:

1
1
+ 2
d 8d
1
1
αEPR (d) > + 2
d 2d

(∀d ≥ 3),

αEPR (d) >

αEPR (d) >

1
1
+ 2
d 4d

(∀d ≥ 6),

(∀d ≥ 16).

2. Sharp asymptotic law:
1
4
αEPR (d) ≥ + 2 − O
d 5d

√

ln d
d3

!

(d → ∞).

3. Certified finite-d benchmarks: αEPR (3) > 0.350509 (+5.15% above 1/3, via exact χ28 soft tail;
> 0.347347 via the elementary MGF bound), αEPR (4) > 0.261787, αEPR (5) > 0.210932 (exact
χ224 ; > 0.209706 via MGF), αEPR (10) > 0.104176, and αEPR (100) > 0.010073 (Table 2).
Theorem 1.2 (Constant-Factor Breakthrough Above 1/d2 for General Positive-Term 2-Local
Qudit Hamiltonians). For every local dimension d ≥ 3, every weighted graph G = (V, E, w), every
assignment of arbitrary positive semidefinite 2-local terms Pe ⪰ 0 on (Cd )⊗2 , and arbitrary positive
semidefinite 1-local fields hi ⪰ 0 on Cd , the polynomial-time pure product-state algorithm applying
constant-denominator soft-clipped Born-squared Gaussian rounding to the 2-qudit locally consistent
N
P
P
degree-2 SDP outputs a product state i∈V ρsq
e∈E we Pe +
i∈V hi
i whose expected energy on H =
is at least αgen (d) λmax (H), where:
1. Universal constant-factor bounds across all d ≥ 3:
11
5
αgen (d) >
(∀d ≥ 3),
αgen (d) >
(∀d ≥ 30).
10 d2
4 d2
(For qubits d = 2, ratios strictly exceeding 1/4 are already known: Parekh–Thompson [11]
achieved 0.328 without 1-local fields, and [3, 4] surpass 1/4 with arbitrary 1-local fields.)
2. Asymptotic constant factor:
37
αgen (d) ≥
−O
21 d2

√

ln d
d5/2

!


37
≈ 1.761905,
21


d→∞ .

3. Certified finite-d benchmarks: d2 αgen (3) > 1.10860 (αgen (3) > 0.123178), d2 αgen (4) > 1.12949
(αgen (4) > 0.070593), d2 αgen (5) > 1.14513, d2 αgen (10) > 1.19582, and d2 αgen (100) > 1.40041
(Table 3).
Theorem 1.3 (Gram-SDP Sharpness and Partial-Transpose Separation). For every even integer
d ≥ 2, let J ∈ O(d) be the standard block-diagonal symplectic matrix (J ⊤ = −J, J 2 = −Id ),
let OJ ∈ O(D) be the correlation matrix of the physical maximally entangled symplectic singlet
|ΦJ ⟩ = (J ⊗ Id )|Φd ⟩, and let MJSDP := OJ OId ∈ O(D) be the orthogonal correlation matrix of its
non-PSD partial transpose
(|ΦJ ⟩⟨Φ
|)⊤2 = d1 (J ⊗ Id ) SWAP (J ⊤ ⊗ Id ). Note that MJSDP is a valid

J
feasible edge block

ID
MJSDP
(MJSDP )⊤ ID

⪰ 0 of the Gram-only isotropic relaxation SDPGram (which does

not enforce ρij ⪰ 0), whereas OJ is feasible for the locally consistent relaxation SDPloc . Then:
(a) Degree-2 SDP Sharpness: For M = MJSDP = OJ OId ,
qconn Id /d, OJ OId


d2 − 4
1
1
1
=− − 2 +O 3 ,
=−
2
(d − 1)(d − 1)
d d
d


1
2
−3 ) to leading order
matching the universal Isserlis–SWAP lower bound − dd+2
2 −1 = − d − d2 + O(d
d+2
−1/d, with exact second-order gap (d−1)(d
2 −1) > 0.

(b) Physical Symplectic Singlet Separation: For the physical state |ΦJ ⟩⟨ΦJ | itself (M = OJ ),
qconn Id /d, OJ = −


d2 − 4
1
1
=− 2 +O 4 .
(d2 − 1)2
d
d


4


Table 1: Comparison with prior polynomial-time approximation guarantees on general graphs across
all d ≥ 3.
Problem class

Prior baseline [7]

Prior all-d [4]

This work

Qudit EPR (Ue = Id )
Gauge-flat Bell PUe
General Pe ⪰ 0, hi ⪰ 0

1/d
1/d
1/d2

1/d + 1−o(1)
(> d1 + 7d13 )
d3
1−o(1)
1/d + d3
1/d2 + 7d13 (c(d) → 1)

1
+ 4/5−o(1)
(> d1 + 8d12 ∀d ≥ 3)
d
d2
4/5−o(1)
1
+
(> d1 + 2d12 ∀d ≥ 16)
d
d2
37/21−o(1)
11
5
(> 10d
2 ∀d ≥ 3, > 4d2 ∀d ≥ 30)
d2

2

Preliminaries: Gell-Mann Algebra, SDP Relaxations, and Matching

2.1

Generalized Gell-Mann Basis and Completeness Identities

Fix d ≥ 2 and set D := d2 − 1. Let {Fa }D
a=1 be an orthonormal basis of traceless Hermitian d × d
matrices scaled so that
Tr(Fa ) = 0,

Tr(Fa Fb ) = d δab

(1 ≤ a, b ≤ D).

√
p
(Concretely,
standard generalized Gell-Mann matrices scaled by d/2.) Since {Id / d} together
√ the
with {Fa / d}D
a=1 forms an orthonormal basis of Md (C) under the Hilbert–Schmidt inner product
⟨A, B⟩ = Tr(A† B), the completeness tensor is exact:
D
X

(Fa )ij (Fa )kl = d δil δjk − δij δkl ,

D
X

equivalently

a=1

Fa ⊗ Fa = d SWAP − Id ⊗ Id ,

(1)

a=1

where SWAP|ij⟩ = |ji⟩. Contracting (1) against any X ∈ Md (C) yields the two identities
D
X

Fa2 = D Id ,

a=1

D
X

Fa XFa = d Tr(X) Id − X.

(2)

a=1

In particular, D
a=1 Fa Fb Fa = −Fb for every b ∈ {1, . . . , D} because Tr(Fb ) = 0.
For any U ∈ U (d) and A, B ∈ Md (C), direct expansion of PU := |ΦU ⟩⟨ΦU | gives
P





D
X
1
PU = 2 Id ⊗ Id +
(OU )ab Fa ⊗ Fb  ,
d
a,b=1


1
Tr PU (A ⊗ B) = Tr U † AU B ⊤ ,
d


(3)

where (OU )ab := d1 Tr(U † Fa U Fb⊤ ) is a real orthogonal matrix (OU ∈ O(D)).

2.2

Polynomial-Time Degree-2 Locally Consistent SDP and Structural Bounds

Given an n-qudit Hamiltonian H = e=(i,j)∈E we Pe + i∈V hi (we ≥ 0, Pe ⪰ 0, hi ⪰ 0), any
n-qudit density matrix ρ ⪰ 0 (Tr ρ = 1) induces single-site marginals ρi = TrV \{i} (ρ), two-site edge
P

P

(i)

marginals ρij = TrV \{i,j} (ρ), local moment blocks Σab := Re Tr(ρi Fa Fb ) = 12 Tr(ρi (Fa Fb + Fb Fa )),
(ij)

and two-site correlation blocks Mab := Tr(ρij (Fa ⊗ Fb )) for i ̸= j. The global real moment matrix
G ∈ RnD×nD with diagonal blocks Gii = Σ(i) and off-diagonal blocks Gij = M (ij) satisfies G ⪰ 0
because G(i,a),(j,b) = Re Tr(ρFi,a Fj,b ) is the real part of the Gram matrix of {Fi,a ρ1/2 }.
We use two distinct polynomial-time degree-2 SDP relaxations, tailored to Theorems 1.1 and 1.2
respectively:
• Isotropic Gram SDP (SDPGram , used in Theorem 1.1): After transforming a gaugeP
flat Bell Hamiltonian to Ue = Id and applying Lemma 3.1, maximize e=(i,j)∈E we xe over
G ∈ RnD×nD and z ∈ RE subject to
G ⪰ 0,

Gii = ID (∀i ∈ V ),


ze ≥ max 0,

dxe − 1
,
d−1

xe =


z ∈ M(G),
5

1 + Tr(Gij OI⊤d )
,
d2
(4)


where M(G) is the Edmonds matching polytope (valid by Corollary 2.3 and separated in exact
polynomial time via Padberg–Rao [10]). Crucially, SDPGram enforces ∥Gij ∥op ≤ 1 via G ⪰ 0
and Gii = ID , without imposing 2-qudit positivity ρij ⪰ 0.
• Locally Consistent Degree-2 SDP (SDPloc , used in Theorem 1.2): For general positiveP
P
P
P
term H =
e∈E we Pe +
i∈V hi , maximize
e=(i,j)∈E we Tr(Pe ρij ) +
i∈V Tr(hi ρi ) over
(G, {ρi }, {ρij }) subject to
G ⪰ 0,

ρi ⪰ 0 (Tr ρi = 1),

ρij ⪰ 0 (Trj ρij = ρi , Tri ρij = ρj ),

(5)

coupled by the linear constraints Gii = Σ(ρi ) and Gij = M (ρij ) for every edge e =
(i, j) ∈ E. Both relaxations have O(n2 d4 ) variables and are solvable to precision ϵ in time
poly(n, d, log(1/ϵ)).
We collect three elementary structural bounds that drive our main proofs.
Lemma 2.1 (Local Covariance Norm, 2-Qudit Purity, and Schmidt–Marginal Bound). For every
d ≥ 2, every single-qudit density matrix ρ1 ⪰ 0 (Tr ρ1 = 1), every 2-qudit density matrix ρ12 ⪰ 0
(Tr ρ12 = 1) with marginals ρ1 , ρ2 and correlation block Mab = Tr(ρ12 (Fa ⊗ Fb )), and every rank-one
P
√
projector Pψ = |ψ⟩⟨ψ| with Schmidt decomposition |ψ⟩ = d−1
k=0 sk |kk⟩ (S = diag(s0 , . . . , sd−1 ) ⪰ 0,
Tr S = 1):
(a) Σ(ρ1 ) ⪰ 0, Tr(Σ(ρ1 )) = D, and ∥Σ(ρ1 )∥op ≤ d − 1 < d.
(b) Tr(M M ⊤ ) ≤ D = d2 − 1.
(c) Writing x
:= Tr(Pψ ρ12 ), we have d Tr(Sρ1 ) ≥ xe and d Tr(Sρ⊤
2 ) ≥ xe , hence d Tr(Sρ1 ) +
e
⊤
Tr(Sρ2 ) ≥ 2xe .
with Tr(A2u ) =
Proof. (a) For any unit vector u ∈ RD , Au := D
a=1 ua Fa is traceless Hermitian P
2
d∥u∥2 = d. If λ1 is the eigenvalue of Au of largest magnitude, Cauchy–Schwarz on dk=2 λk = −λ1
P
1
d
gives d = dk=1 λ2k ≥ λ21 (1 + d−1
) = d−1
λ21 , so ∥Au ∥2op ≤ d − 1 and u⊤ Σ(ρ1 )u = Tr(ρ1 A2u ) ≤
P
(d − 1) Tr(ρ1 ) = d − 1. By (2), Tr(Σ(ρ1 )) = Tr(ρ1 a Fa2 ) = D.

P
P
P
(b) Expanding ρ12 = d12 I ⊗ I + a r1,a Fa ⊗ I + b r2,b I ⊗ Fb + a,b Mab Fa ⊗ Fb in the orthogonal
basis {I ⊗ I, Fa ⊗ I, I ⊗ Fb , Fa ⊗ Fb } (each element having squared Frobenius norm d2 ) gives
P

1 ≥ Tr(ρ212 ) =

1
2
2
⊤ 
1
+
∥r
∥
+
∥r
∥
+
Tr(M
M
) ,
1
2
2
2
d2

whence Tr(M M ⊤ ) ≤ d2 − 1 = D.
P
(c) By convexity it suffices to prove the bound for a pure state ρ12 = |ϕ⟩⟨ϕ| with |ϕ⟩ = d−1
i,j=0 cij |ij⟩.
Pd−1 √
Applying Cauchy–Schwarz across the d terms of ⟨ψ|ϕ⟩ = k=0 sk ckk yields
|⟨ψ|ϕ⟩| =
2

d−1
X
k=0

√

2

sk ckk

≤d

d−1
X

sk |ckk |2 ≤ d

k=0

d−1
X
k=0

sk

d−1
X

|ckj |2 = d Tr(Sρ1 ).

j=0

By symmetry of the two registers (noting (S)kk = sk is diagonal and real, so Tr(Sρ⊤
2)=
⊤
we also have xe ≤ d Tr(Sρ2 ).

2.3

k sk (ρ2 )kk ),

P

Self-Contained Qudit Edmonds–Blossom Law and Two-Point Matching Reduction

For completeness and to avoid any unrefereed external dependency, we include a self-contained proof
of the all-d Qudit Edmonds–Blossom Matching Law (established in [4, Theorem 3.1], strengthening
the star-monogamy bound of [7]) together with its Edmonds-polytope corollary.

6


Theorem 2.2 (All-d Qudit Edmonds–Blossom Matching Law [4, Theorem 3.1]). For every d ≥ 2,
every weighted graph G = (V, E, w) with we ≥ 0, and every assignment of per-edge unitaries
{Ue ∈ U (d)}e∈E ,
!
X
W (G) + (d − 1)νw (G)
λmax
w e P Ue ≤
,
(6)
d
e∈E
where W (G) :=
in G.

e∈E we and νw (G) := maxM ∈M(G)

P

P

e∈M we is the maximum weight of a matching

Proof. Set Te := dPUe = d|ΦUe ⟩⟨ΦUe |, so dH = e∈E we Te . Let Mtot be the finite set of all
matchings on the complete graph KV (including ∅). For each M ∈ Mtot , let V (M ) ⊆ V denote
N
d
its matched vertices and HV \V (M ) := (Cd )⊗(V \V (M )) with its ℓ2 norm. Equip BM :=
p∈M (C ⊗

Cd )p ⊗ HV \V (M ) with the finite-dimensional projective norm ∥ · ∥BM whose closed unit ball is the
closed convex hull of the compact set of elementary maximally entangled matching tensors
P




 O

EM := 
|ΦVp ⟩p  ⊗ ψ : Vp ∈ U (d) ∀p ∈ M, ψ ∈ HV \V (M ) , ∥ψ∥2 = 1 .


p∈M

(Note span(EM ) = BM because {|ΦV ⟩ : V ∈ U (d)} spans Cd ⊗ Cd .) For any ϵ > 0, define
L
L
the finite-dimensional Banach space B := M ∈Mtot BM with weighted ℓ1 norm
M xM ϵ :=
P
L
P
d
|M
|
⊗V
send M xM 7→ M xM (identifying each BM with
∥xM ∥BM , and let Π : B → (C )
Mϵ
d
⊗V
(C )
by reordering tensor factors). Since B∅ = (Cd )⊗V maps identically, Π is surjective.
For each edge e = (u, v) ∈ E, define a linear lift Le : B → B satisfying Π ◦ Le = Te ◦ Π on every
N
elementary tensor x = ( p∈M |ΦVp ⟩p ) ⊗ ψ ∈ EM :
(i) e ∈ M (matched edge carrying Ve ∈ U (d)): Since ⟨ΦUe |ΦVe ⟩ = d1 Tr(Ue† Ve ), we have Te |ΦVe ⟩e =
Tr(Ue† Ve )|ΦUe ⟩e , placed in the same summand BM . Since | Tr(Ue† Ve )| ≤ d, ∥Le (x)∥ϵ ≤ d∥x∥ϵ .
(ii) u, v ∈
/ V (M ) (both unmatched): Let M ′ := M ∪ {e} (|M ′ | = |M | + 1) and ϕ := ⟨ΦUe |uv ψ ∈
HV \V (M ′ ) , so ∥ϕ∥2 ≤ ∥ψ∥2 = 1 and Te ψ = d|ΦUe ⟩e ⊗ ϕ. Placing Le (x) ∈ BM ′ incurs factor ϵ,
giving ∥Le (x)∥ϵ ≤ dϵ∥x∥ϵ .
(iii) Exactly one endpoint in V (M ), say f = (u, w) ∈ M , v ∈
/ V (M ): Direct contraction on
(u, v, w) gives Te (|ΦVf ⟩uw ⊗ |α⟩v ) = |ΦUe ⟩uv ⊗ (Vf⊤ Ue∗ |α⟩)w (the factor d in Te cancels the 1/d
normalization of ⟨ΦUe |ΦVf ⟩). Because Vf⊤ Ue∗ ∈ U (d) is unitary, setting M ′ := (M \ {f }) ∪ {e}
preserves |M ′ | = |M | and ℓ2 -norm, giving ∥Le (x)∥ϵ = ∥x∥ϵ .
(iv) Both endpoints in distinct pairs f1 = (u, w1 ), f2 = (v, w2 ) ∈ M : Direct contraction yields
Te (|ΦVf1 ⟩uw1 ⊗ |ΦVf2 ⟩vw2 ) = |ΦUe ⟩uv ⊗ |ΦW ⟩w1 w2 with W := Vf⊤1 Ue∗ Vf2 ∈ U (d). Setting
M ′ := (M \ {f1 , f2 }) ∪ {e, (w1 , w2 )} ∈ Mtot preserves |M ′ | = |M | and gives a single elementary
tensor in EM ′ , so ∥Le (x)∥ϵ = ∥x∥ϵ .
Set LH := e∈E we Le . For every x ∈ EM , Case (i) occurs exclusively on e ∈ M ∩ E, which is a valid
P
matching of G satisfying e∈M ∩E we ≤ νw (G). By convexity of ∥ · ∥ϵ on extreme points,
P



∥LH ∥B→B,ϵ ≤ max 
M ∈Mtot


X

e∈M ∩E

dwe +

X

max(1, dϵ)we  ≤ max(1, dϵ) W (G) + (d − 1)νw (G).

e∈E\M

Since Π ◦ LH = (dH) ◦ Π and Π is a finite-dimensional surjection, every eigenvalue λ of dH is an
eigenvalue of LH (via adjoints L∗H Π∗ y = λ̄Π∗ y with Π∗ y ̸= 0). Hence dλmax (H) ≤ ∥LH ∥B→B,ϵ for
all ϵ > 0; letting ϵ → 0+ and dividing by d yields (6).
Corollary 2.3 (Edmonds Matching Polytope Membership). For every n-qudit state ρ, the excess
d Tr(PUe ρ)−1 
vector ze (ρ) := max 0,
belongs to the Edmonds matching polytope M(G).
d−1
7


Proof. For any w ∈ RE
≥0 , let S := {e ∈ E : d Tr(PUe ρ) > 1} and apply Theorem 2.2 to HS =
P
w
P
:
e∈S e Ue
X
e∈E

we ze (ρ) =

d Tr(HS ρ) − W (S)
dλmax (HS ) − W (S)
≤
≤ νw (S) ≤ νw (G).
d−1
d−1

Since z(ρ) ≥ 0 and ⟨w, z(ρ)⟩ ≤ νw (G) for all w ≥ 0, LP duality over the matching polytope gives
z(ρ) ∈ M(G).
Lemma 2.4 (Two-Point Matching Reduction). Let (xe , ze )e∈E be a feasible SDP solution with
e −1
z ∈ M(G) and ze ≥ max 0, dxd−1
. Suppose a randomized rounding algorithm Rrnd produces
states satisfying an edgewise affine energy bound E[Tr(PUe ρrnd )] ≥ c0 + c1 xe with c0 > 0, c1 > 0,
∗
E0 := c0 + c1 /d = d12 + ∆
d (∆ > 0), and E1 := c0 + c1 < 1. Let ρM be the Bell-matching state
∗
placing |ΦUe ⟩⟨ΦUe | on a maximum-weight matching M and Id /d on unmatched vertices. Mixing
1−1/d
ρM ∗ with probability p = 1 − 1−E
∈ (0, 1) and Rrnd with probability 1 − p achieves approximation
1 +∆
ratio
1 (1 − 1/d) ∆
.
(7)
α= +
d 1 − E1 + ∆
Proof. Since z ∈ M(G), w(M ∗ ) ≥ e∈E we ze . On each matched edge e ∈ M ∗ , ρM ∗ achieves energy
1; on each unmatched edge e ∈
/ M ∗ , both endpoints have maximally mixed 1-qudit marginals and
are uncorrelated, so ρM ∗ achieves energy 1/d2 . Hence
P

X
1
1
Tr(HρM ∗ ) = 2 W (G) + 1 − 2 w(M ∗ ) ≥
we EBell (xe ),
d
d
e∈E


1
where EBell (x) := d12 + (1 − d12 ) max 0, dx−1
d−1 . Observe that EBell (x) = d2 on [0, 1/d], while on [1/d, 1]
1
2
it is the affine function d+1
d x − d with EBell (1/d) = 1/d and EBell (1) = 1. Now consider the mixture
pEBell (x)+(1−p)(c0 +c1 x)
ratio r(x) :=
on (0, 1]:
x


• On (0, 1/d], the numerator is affine with strictly positive intercept dp2 + (1 − p)c0 > 0, so r(x)
is strictly decreasing and minimized at x = 1/d.
• On [1/d, 1], the numerator is affine (A + Bx), so r(x) = A/x + B is monotone and minimized
at an endpoint {1/d, 1}.
At x = 1/d, r(1/d) = dp + (1 − p) d1 + ∆ = d1 + (1 − p)∆; at x = 1, r(1) = p + (1 − p)E1 .
1−1/d
Choosing 1 − p = 1−E
equalizes both endpoints at (7). (Formalized as an exact integer identity
1 +∆
in two_point_matching_endpoints_equal in Lean 4.36.0.)


3

The Unified Mechanism: Bd -Twirling, Isserlis–SWAP, and MGF
Concentration

3.1

Elementary Bd -Twirling for Gauge-Flat Bell Hamiltonians

Lemma 3.1 (Signed-Permutation Bd -Twirling). Let H = e=(i,j)∈E we |ΦUe ⟩⟨ΦUe | be gauge-flat
with Ue = eiϕe Vi Vj⊤ (Vi ∈ U (d)). Then H admits an optimal ground/maximum-energy state ρ̄ whose
every single-qudit marginal is ρ̄i = Id /d, and therefore the degree-2 SDP (5) retains exact relaxation
value ≥ λmax (H) when constrained to Σ(i) = ID for all i ∈ V .
P

Proof. Since |ΦUe ⟩ = (Ue ⊗ Id )|Φd ⟩ = eiϕe (Vi Vj⊤ ⊗ Id )|Φd ⟩ = eiϕe (Vi ⊗ Vj )|Φd ⟩, conjugating H by
N
e := V † HV = P
the local unitary V := i∈V Vi gives H
e∈E we |Φd ⟩⟨Φd |e , preserving product states,
matching states, and λmax . Let Bd ⊂ O(d) be the finite group of 2d d! signed permutation matrices
O = Pπ Dε (π ∈ Sd , ε ∈ {±1}d ). Since O is real orthogonal, (O ⊗ O)|Φd ⟩ = (OO⊤ ⊗ Id )|Φd ⟩ = |Φd ⟩,
e Let ρ∗ achieve Tr(Hρ
e ∗ ) = λmax (H),
e and define the twirled state
so O⊗n commutes with H.
8


e ρ̄) = λmax (H),
e and every single-qudit marginal
ρ̄ := |Bd |−1 O∈Bd O⊗n ρ∗ (O⊤ )⊗n . Then Tr(H
P
is ρ̄i = |Bd |−1 O∈Bd Oρ∗i O⊤ . Averaging over sign flips Dε annihilates every off-diagonal entry
P
(2−d ε εa εb = δab ), and averaging over permutations Pπ equalizes all diagonal entries, forcing
Tr(ρ∗ )
ρ̄i = d i Id = Idd and Σ(ρ̄i ) = ID .
P

3.2

Constant-Denominator Soft-Clipped Born-Squared Rounding

Given an SDP solution (G, {ρi }, {ρij }), draw a single joint centered Gaussian vector g = (g1 , . . . , gn ) ∼
N (0, G) with gi ∈ RD , so E[gi gi⊤ ] = Σ(i) and E[gi gj⊤ ] = M (ij) . For each vertex i ∈ V , define the
normalized Gell-Mann Gaussian matrix and its traceless square:
D
1 X
Zi := √
gi,a Fa ,
D a=1

∥gi ∥2
ri := √ ,
D

Yi := Zi2 −

Tr(Zi2 )
Id = Zi2 − ri2 Id ,
d

1
2
where Tr(Zi2 ) = D
a,b gi,a gi,b Tr(Fa Fb ) = dri identically. Fix parameters α > 0 and R > 1,
define the soft radial contraction factor ψR (r) := min(1, R/r) ∈ (0, 1], and set g̃i := ψR (ri )gi ,
r̃i := ψR (ri )ri = min(ri , R), Z̃i := ψR (ri )Zi , and Ỹi := ψR (ri )2 Yi .

P

Definition 3.2 (Constant-Denominator Soft-Clipped Born-Squared State). For each vertex i ∈ V ,
output the local d × d density matrix
ρsq
i (α, R) :=


(Id + αZ̃i )2 + α2 (R2 − r̃i2 )Id
1
=
I
+
β
Z̃
+
β
Ỹ
,
1
i
2
i
d
d(1 + α2 R2 )
d

(8)

2

α
2α
where β1 := 1+α
2 R2 and β2 := 1+α2 R2 .

Because (Id + αZ̃i )2 ⪰ 0, R2 − r̃i2 ≥ 0, and Tr((Id + αZ̃i )2 ) = d(1 + α2 r̃i2 ), the matrix ρsq
i (α, R)
nD
is deterministically positive semidefinite with unit trace on every realization g ∈ R , while its
expansion coefficients β1 , β2 are deterministic constants.

3.3

Exact First- and Second-Order Gell-Mann Gaussian Moments and the
Isserlis–SWAP Identity

Lemma 3.3 (Exact Anisotropic Mean of Yi and Isotropic GUE Fourth Moment). Let gi ∼ N (0, Σ(i) )
where Σ(i) = Σ(ρi ) for a density matrix ρi ⪰ 0 (Tr ρi = 1). Then:
(a) For every density matrix ρi (and every d ≥ 2),
E[Yi ] = κd


Id
ρi −
,
d


κd :=

d(d2 − 4)
.
2D

(9)

In particular, when ρi = Id /d (Σ(i) = ID ), E[Yi ] = 0 identically.
(b) When Σ(i) = ID (traceless GUE),
Tr(Zi4 )
1
E
=2− ,
d
D
"

#

Tr(Yi2 )
d2 − 4
E
= 2
.
d
d −1
"

#

(10)
(i)

1
1
Proof. (a) Since E[ri2 ] = D
Tr(Σ(i) ) = 1, we have E[Yi ] = E[Zi2 ] − Id = D
a,b Σab Fa Fb − Id . By
PD
the completeness tensor (1), for every X ∈ Md (C) we have a=1 Tr(XFa ) Fa = dX − Tr(X)Id .

P

9


(i)

Evaluating the two orderings in Σab = 21 Tr(ρi Fa Fb ) + 12 Tr(ρi Fb Fa ) via (2):
D
X

Tr(ρi Fa Fb ) Fa Fb =

a,b=1

D
X


b=1

=d
D
X

dFb ρi − Tr(Fb ρi )Id Fb

Tr(ρi Fb Fa ) Fa Fb =

a,b=1

D
X

Fb ρi Fb −

b=1
D
X

D
X

Tr(ρi Fb )Fb = (d2 + 1)Id − 2dρi ,

b=1

dρi Fb − Tr(ρi Fb )Id Fb


b=1

= dρi

D
X

Fb2 −

b=1

D
X

Tr(ρi Fb )Fb = d(d2 − 2)ρi + Id .

b=1

Averaging the two identities yields
D
X

(i)

Σab Fa Fb =

a,b=1

Id
d(d2 − 4)
d(d2 − 4)
d2 + 2
ρi −
.
Id +
ρi = DId +
2
2
2
d


Dividing by D and subtracting Id establishes (9).
P
(b) When Σ(i) = ID , Isserlis’ theorem applied to Zi = D−1/2 a gi,a Fa gives
E[Tr(Zi4 )] =

D 

1 X
2 2
2
Tr(F
F
)
+
Tr(F
F
F
F
)
+
Tr(F
F
F
)
a b a .
a b a b
a b
D2 a,b=1

2 2
2
2
2
By (2),
a,b Tr(Fa Fb ) =
a,b Tr(Fa Fb Fa ) = Tr((DId ) ) = dD , while
a,b Tr(Fa Fb Fa Fb ) =
P
4
2
2
2
b Tr((−Fb )Fb ) = −dD. Thus E[Tr(Zi )/d] = (2dD − dD)/(dD ) = 2 − 1/D. Since Tr(Yi ) =
1
4
2
2
4
4
2
2
4
2
Tr(Zi )− d (Tr(Zi )) = Tr(Zi )−dri and Dri ∼ χD satisfies E[ri ] = 1+2/D, we obtain E[Tr(Yi )/d] =
(2 − 1/D) − (1 + 2/D) = (d2 − 4)/D.

P

P

P

We now prove our centerpiece algebraic identity.
Theorem 3.4 (Generalized Weighted Isserlis–SWAP Identity and Quadratic Floors). Let (g1 , g2 )
be jointly centered Gaussian with E[g1 g1⊤ ] = Σ(1) , E[g2 g2⊤ ] = Σ(2) , and E[g1 g2⊤ ] = M ∈ RD×D . For
any diagonal positive semidefinite matrix S = diag(s0 , . . . , sd−1 ) ⪰ 0 with Tr(S) = 1, define Ca :=
PD
PD
PD
⊤
⊤
c=1 Mac (Fc ) and the Hermitian correlation operator K :=
a=1 Fa ⊗ Ca =
a,b=1 Mab Fa ⊗ (Fb ) .
Then the unclipped quadratic expectation splits into its disconnected mean plus connected residue:
E Tr(S 1/2 Y1 S 1/2 Y2⊤ ) = Tr S 1/2 E[Y1 ]S 1/2 E[Y2 ]⊤ + qconn (S, M ),


(11)


where the connected residue satisfies the exact Isserlis–SWAP identity
qconn (S, M ) =


D
X
2

1
1/2
1/2
2
1/2
Tr
(S
⊗
S
)
K
SWAP
+
F
S
C
a
a
D2
F
a=1

−2

D
X

Tr(SCa2 ) − 2

a=1

D
X

⊤

⊤


(M M )ab Tr(SFa Fb ) + 2 Tr(M M ) . (12)

a,b=1

Consequently:
(a) Isotropic Bell floor (S = Id /d, ∥M ∥op ≤ 1):
qconn (Id /d, M ) =

Tr(K 2 SWAP) + ∥

2
⊤
d+2
a Fa Ca ∥F − 2d Tr(M M )
≥− 2
.
2
dD
d −1

P

10

(13)


(b) General weighted 2-qudit floor (arbitrary S ⪰ 0 with Tr S = 1, any M from a 2-qudit state
ρ12 ⪰ 0):
d2 + 4d
qconn (S, M ) ≥ − 2
.
(14)
d −1
Proof. Write Sab := 12 (Fa Fb + Fb Fa ) − δab Id , so that Y1 =
1 P
⊤
c,e g2,c g2,e Sce . By Isserlis’ theorem,
D

and Y2⊤ =

1 P
a,b g1,a g1,b Sab
D

(1)

E[g1,a g1,b g2,c g2,e ] = Σab Σ(2)
ce + Mac Mbe + Mae Mbc .
The first term produces the disconnected mean Tr(S 1/2 E[Y1 ]S 1/2 E[Y2 ]⊤ ). By symmetry of Sab in
⊤ in (c, e), the two cross pairings are equal, giving
(a, b) and Sce
qconn (S, M ) =

D

2 X
Tr S 1/2 Sab S 1/2 Ceab ,
2
D a,b=1

⊤ = 1 (C C + C C ) − (M M ⊤ ) I . Expanding the product of S
where Ceab := c,e Mac Mbe Sce
a b
ab d
b a
ab and
2
e
Cab (using cyclicity of trace and symmetry under a ↔ b) produces five terms:

P

2

X

Tr(S 1/2 Sab S 1/2 Ceab ) =

X

Tr(S 1/2 Fa Fb S 1/2 Ca Cb ) +

a,b

a,b

Tr(S 1/2 Fa Fb S 1/2 Cb Ca )

a,b

|

−2

X

{z

}

T2 (S)

X

Tr(SCa2 ) − 2

X

a

|

{z

}

T3 (S)

(M M ⊤ )ab Tr(SFa Fb ) + 2 Tr(M M ⊤ ) Tr(S).

a,b

Let us rewrite T3 (S) and T2 (S). Since Fa , S 1/2 , Ca are Hermitian, (Fa S 1/2 Ca )† = Ca S 1/2 Fa , so
T3 (S) =

X

Tr (Ca S 1/2 Fa )(Fb S 1/2 Cb ) = Tr U † U = ∥U ∥2F ≥ 0,


U :=


D
X

Fa S 1/2 Ca .

a=1

a,b

For T2 (S), write out matrix entries using K(i,k),(j,l) =

P

d−1
X

X
√ √
si sk
(Fa )ij (Ca )kl

!

i,j,k,l=0

a

T2 (S) =
=

d−1
X

√

a (Fa )ij (Ca )kl and diagonal S

1/2 :

!
X

(Fb )jk (Cb )li

b

si sk K(i,k),(j,l) K(j,l),(k,i) = Tr (S 1/2 ⊗ S 1/2 )K 2 SWAP .


i,j,k,l=0

This establishes (12).
Now observe that K = K † , S 1/4 ⊗ S 1/4 commutes with SWAP, and A := (S 1/4 ⊗ S 1/4 )K satisfies
AA† ⪰ 0. Since SWAP is Hermitian with eigenvalues ±1,
T2 (S) = Tr(AA† SWAP) ≥ − Tr(AA† ) = − Tr (S 1/2 ⊗ S 1/2 )K 2 .


(15)

For (a), substitute S = Id /d: then S 1/2 ⊗ S 1/2 = d1 Id2 , Tr(SCa2 ) = d1 Tr(Ca2 ) = (M M ⊤ )aa , and
P
1
⊤
⊤
⊤
a,b (M M )ab Tr( d Fa Fb ) = Tr(M M ), so the three subtraction terms collapse to −2 Tr(M M ) =
P
⊤
2
−2d Tr(M M )/d, giving the equality in (13). Moreover, Tr(K ) = a,b Tr(Fa Fb ) Tr(Ca Cb ) =
d2 Tr(M M ⊤ ), and ∥M ∥op ≤ 1 implies Tr(M M ⊤ ) ≤ D. Dropping T3 ≥ 0 and applying (15) yields
qconn (Id /d, M ) ≥

−d2 Tr(M M ⊤ ) − 2d Tr(M M ⊤ )
(d + 2) Tr(M M ⊤ )
d+2
=
−
≥−
.
2
2
dD
D
D

For (b), 0 ⪯ S ⪯ Id implies S 1/2 ⊗ S 1/2 ⪯ Id2 , hence T2 (S) ≥ − Tr(K 2 ) = −d2 Tr(M M ⊤ ). Next,
P
P
2
2
⊤
a Tr(SCa ) ≤
a Tr(Ca ) = d Tr(M M ). For the fourth term, since S ⪰ 0 and Tr S = 1, S is itself a
11


(S)

valid density matrix, so by Lemma 2.1(a) the symmetric matrix Hab := 12 Tr(S(Fa Fb +Fb Fa )) satisfies
P
0 ⪯ H (S) ⪯ dID ; because M M ⊤ ⪰ 0, we obtain a,b (M M ⊤ )ab Tr(SFa Fb ) = Tr(M M ⊤ H (S) ) ≤
d Tr(M M ⊤ ). Finally, dropping T3 (S) ≥ 0 and +2 Tr(M M ⊤ ) ≥ 0, and applying Lemma 2.1(b)
(Tr(M M ⊤ ) ≤ D), we conclude
qconn (S, M ) ≥

3.4

d2 + 4d
−(d2 + 2d + 2d) Tr(M M ⊤ )
≥
−
.
D2
D

Elementary MGF Soft-Tail Concentration Lemma

To make every finite-d and all-d tail estimate 100% self-contained and exact-Q verifiable without
black-box special functions, we prove a 4-line weighted-χ2 soft-tail lemma directly from the Gaussian
moment generating function.
Lemma 3.5 (Elementary Weighted-χ2 MGF Soft-Tail Lemma). Let g ∼ N (0, Σ) in RD with Σ ⪰ 0,
Tr(Σ) = D, and ∥Σ∥op ≤ L. Set r2 := ∥g∥22 /D. Then for every threshold R2 = 1 + u (u > 0) and


1
θ2 L
every θ ∈ 0, 2L
, writing Λ(θ) := D θu − 1−2θL
, we have:
E (r2 − R2 )+ ≤


e−Λ(θ)
,
e Dθ

E (r2 − R2 )2+ ≤


In particular, choosing θ =
√
2
D
1 + 2u − 1 .
4L

√


1+2u−1
√
2L 1+2u

4 e−Λ(θ)
,
e2 D 2 θ 2

E (r − R)2+ ≤


E[(r2 − R2 )2+ ]
. (16)
4R2

achieves the exact Laurent–Massart exponent Λ(θ) =

2
Proof. Diagonalizing Σ gives X := Dr2 = D
a=1 λa za with i.i.d. za ∼ N (0, 1),
a λa = D, and
P∞
2 P
k
j
0 ≤ λa ≤ L. For every x ∈ [0, 1), the convergent series − ln(1 − x) = k=1 x /k ≤ x + x2 ∞
j=0 x =
2
2
x
x
x + 2(1−x)
gives − 12 ln(1 − x) ≤ x2 + 4(1−x)
. Applying this to x = 2θλa ∈ [0, 2θL] ⊂ [0, 1) and
summing over a yields

P

ln E e

 θ(X−D) 

=

D 
X
1
a=1

2

P

− ln(1 − 2θλa ) − θλa
2


D
X

θ2 λ2a
θ2 L a λa
θ2 LD
≤
≤
=
,
1 − 2θλa
1 − 2θL
1 − 2θL
a=1
P

so E eθ(X−DR ) ≤ e−Λ(θ) . Next, for every y ∈ R and θ > 0, the elementary scalar maxima
1 θy
2 ≤
maxv≥0 ve−v = e−1 and maxv≥0 v 2 e−v = 4e−2 give the pointwise bounds y+ ≤ eθ
e and y+
4
θy
2
2
2
e . Setting y = X − DR = D(r − R ) and taking expectations proves the first two inequalities
e2 θ2
in (16). The third follows pointwise from (r − R)+ = (r2 − R2 )+ /(r + R) ≤ (r2 − R2 )+ /(2R).


4


Proof of Theorem 1.1: Qudit EPR and Gauge-Flat Bell Hamiltonians

By Lemma 3.1, after the O(|E|d3 ) local unitary gauge transformation V = i Vi we may assume
e −1
Ue = Id on every edge and solve SDPGram (4) (Σ(i) = ID and ze = max(0, dxd−1
) ∈ M(G)). Notice
(ij)
that Gii =!ID implies ∥M ∥op ≤ 1 on every edge e = (i, j) (from the 2 × 2 block PSD condition
ID M
⪰ 0).
M ⊤ ID
N

4.1

Polar Soft-Tail Decoupling and Edgewise Energy Lower Bound

1
Fix α > 0 and R > 1, and sample ρsq
i (α, R) = d (Id +β1 Z̃i +β2 Ỹi ). By (3) and sign symmetry g 7→ −g
(which eliminates linear–quadratic cross expectations), the expected energy on edge e = (1, 2) is
sq 
E Tr PId (ρsq
1 ⊗ ρ2 ) =


1
1
1
1 + β12 E[Tr(Z̃1 Z̃2⊤ )] + β22 E[Tr(Ỹ1 Ỹ2⊤ )] .
d2
d
d


12

(17)


2

1
Tr(M OI⊤d ) = d xDe −1 , while Lemma 3.3(a)
For the unclipped Gaussian matrices, d1 E[Tr(Z1 Z2⊤ )] = D
(E[Yi ] = 0) and Theorem 3.4(a) yield d1 E[Tr(Y1 Y2⊤ )] ≥ − d+2
D .
To bound the soft-clipping errors cleanly without introducing any dimension factor d, we exploit
√
the exact polar independence of an isotropic Gaussian gi ∼ N (0, ID ): the radius ri = ∥gi ∥2 / D
is independent of the unit direction ui = gi /∥gi ∥2 ∈ S D−1 , and Zi = ri Ẑi , Yi = ri2 Ŷi where Ẑi , Ŷi
depend only on ui .

Lemma 4.1 (Polar Soft-Clipping Tail Bound). Let (g1 , g2 ) be jointly centered Gaussian with
Σ(1) = Σ(2) = ID , and set τ2 (D, R2 ) := E[(r12 − R2 )2+ ]. Then:
1
E[Tr(Z1 Z2⊤ − Z̃1 Z̃2⊤ )] ≤
d

τ2 (D, R2 )
,
R

1
2 τ2 (D, R2 ) d2 − 4
· 2
E[Tr(Y1 Y2⊤ − Ỹ1 Ỹ2⊤ )] ≤ p
.
d
d −1
1 + 2/D

p

p

Proof. Write ψi := ψR (ri ) ∈ (0, 1], so 0 ≤ 1 − ψ1 ψ2 ≤ (1 − ψ1 ) + (1 − ψ2 ) and 0 ≤ 1 − ψ12 ψ22 ≤
(1 − ψ12 ) + (1 − ψ22 ). For the linear term, | Tr(Z1 Z2⊤ )| ≤ ∥Z1 ∥F ∥Z2 ∥F = dr1 r2 , so Cauchy–Schwarz
and (1 − ψ1 )r1 = (r1 − R)+ give
q
q
1
E[(1 − ψ1 ψ2 ) Tr(Z1 Z2⊤ )] ≤ 2 E[(r1 − R)+ r2 ] ≤ 2 E[(r1 − R)2+ ] E[r22 ] ≤
d

using
E[r22 ] q
= 1 and Lemma 3.5.
q

p

τ2 (D, R2 )
,
R

For the quadratic term, | Tr(Y1 Y2⊤ )| ≤ ∥Y1 ∥F ∥Y2 ∥F =

d Tr(Y12 )/d Tr(Y22 )/d. Applying Cauchy–Schwarz and polar independence (r1 ⊥ Ŷ1 , with
(1 − ψ12 )r12 = (r12 − R2 )+ and E[r24 ] = 1 + 2/D):

 Tr(Y 2 ) 
1
Tr(Y 2 ) 
E[(1 − ψ12 ψ22 ) Tr(Y1 Y2⊤ )] ≤ 2 E (1 − ψ12 )2 d 1
E d2
d
r

r

r

r
 Tr(Ŷ12 ) 

 Tr(Ŷ22 ) 

d

d

= 2 E[(r12 − R2 )2+ ] E
s

=2

τ2 (D, R2 )
1 + 2/D

E[r24 ] E

 Tr(Y12 ) 

E

d

.

Substituting E[Tr(Y12 )/d] = (d2 − 4)/(d2 − 1) from Lemma 3.3(b) completes the proof.
Combining (17), Theorem 3.4(a), and Lemma 4.1, every edge e ∈ E satisfies the affine lower
sq
bound E[Tr(PId (ρsq
1 ⊗ ρ2 ))] ≥ c0 + c1 xe with
√
τ2
τ2
d2 − 4
2p
+ 2β2
.
R
1 + 2/D D
(18)
2

1 β1
d+2
2
2
At xe = 1/d, the excess above 1/d is ∆ = d(c0 + c1 /d) − 1/d = d d+1 − β2 · D − Tiso , and at
xe = 1, E1 = d12 (1 + β12 − β22 · d+2
D − Tiso ). Applying Lemma 2.4 (noting c0 > 0 is verified explicitly
for every schedule and finite d) yields (7).
1
c0 = 2
d

4.2

β2
d+2
1 − 1 − β22 ·
− Tiso ,
D
D
!

β2
c1 = 1 ,
D

√

Tiso := β12

Universal All-d Schedules, Exact χ2D Odd-d Refinements, and Limit 4/5

Observe first that whenever β12 < 1 (which holds for all
β12
α > 0, R > 1), ∆ ≤ d(d+1) < d12 ≤ E1 (assuming E1 ≥ 1/d2 ), so 1 − E1 + ∆ < 1 and Lemma 2.4
Proof of universal all-d bounds.
implies the simplified bound


d2 αEPR (d) −

1 d − 1
d+2
>
β12 − β22 ·
− (d + 1)Tiso .
d
d+1
d−1


(19)

To certify (19) simultaneously for all d ≥ d0 in pure rational arithmetic (and standalone Init-only
6!
720
x > x6 /6!) and e > 27
Lean 4.36.0), we bound e−Λ(θ) ≤ Λ(θ)
6 = Λ(θ)6 (valid for all Λ > 0 from e
10
inside Lemma 3.5 (L = 1):
13


2
• Schedule A (d ≥ 7): Fix R2 = 2, θ = 1/5, α = 3/5. Then Λ(θ) = 15
D, β1 = 30/43,
√
6
√
3
4·720·100·25·15
2
4
≤ 41927 . For all d ≥ 7, d+2
β2 = 9/43, and τ2 ≤ KA /D with KA =
729·64
d−1 ≤ 2 ,
d−1
6
d+1
2
d+1 ≥ 8 , and D4 is strictly decreasing, giving d (αEPR (d) − 1/d) > 0.28856 > 1/4 > 1/8 for
every d ≥ 7 (verified in Lean 4.36.0: thm1_schedA_universal_margin_gt_quarter).
1
• Schedule B (d ≥ 17): Fix R2 = 4/3, θ = 1/8, α = 7/10. Then Λ(θ) = 48
D, β1 = 105/124,
√
6
√
4·720·100·64·48
2
4
β2 = 147/496, and τ2 ≤ KB /D with KB =
≤ 17585155 . Monotonicity for
729
d ≥ 17 (D ≥ 288) yields d2 (αEPR (d) − 1/d) > 0.50813 > 1/2 for every d ≥ 17 (Lean 4.36.0:
thm1_schedB_universal_margin_gt_half).

Combined with our exact-Q finite-d certificates for d ∈ {3, 4, 5, 6} and d = 16 (Table 2, where e−Λ is
P
j
upper-bounded in Q by 1/ 45
j=0 Λ /j!), this proves Part 1 of Theorem 1.1.
Exact χ2D finite-polynomial refinement at odd d. When d ≥ 3 is odd, D = d2 − 1 is even
P
j
2
(k = D/2 ∈ N), so the χ2D survival probability Q(m, x) = e−x m−1
j=0 x /j! (x = DR /2) is a finite
−x
rational polynomial times e , yielding the exact identity




k
k−1
X xj
X
X xj
D + 2 k+1
xj
.
τ2 (D, R2 ) = e−x 
− 2R2
+ R4
D j=0 j!
j!
j!
j=0
j=0

Certifying this exact formula in Q sharpens the low-dimensional benchmarks to αEPR (3) > 0.350509
(C3 > 0.1545), αEPR (5) > 0.210932 (C5 > 0.2733), and αEPR (7) > 0.150129 (C7 > 0.3563).
q
√
√
d
36 ln d
Proof of asymptotic law d1 + 5d42 − O( ln d/d3 ). Choose u := R2 − 1 = 6 ln
=
,
d
d2
√

1+2u−1
d
√
so u2 = 36dln
in Lemma 3.5 (L = 1). Using the elementary bound
2 , and set θ =
2 1+2u
√
2u
u
1 + 2u − 1 = √1+2u+1 ≥ √1+2u , we obtain

2
D √
(d2 − 1)u2
9(1 − d−2 )
1 + 2u − 1 ≥
=
ln d ≥ 8 ln d
4
4(1 + 2u)
1 + 2u
√
for all sufficiently large d. Moreover, Dθ = Ω(Du) = Ω(d ln d), so Lemma 3.5 yields τ2 (D, R2 ) =
O e−8 ln d /(d2 ln d) = O(d−10 ) and (d + 1)Tiso = O(d · d−5 ) = O(d−4 ) ≪ u. Setting t = α2 = 2/3
4t
t2
2
gives β12 = (1+t)
2 − O(u) and β2 = (1+t)2 − O(u), so (19) becomes

Λ(θ) =

1
4t − t2
d αEPR (d) −
≥
−O
d
(1 + t)2
2


!
!
√
√
ln d
4
ln d
= −O
,
d
5
d

where optimality of t = 2/3 is certified by the exact SOS identity
4
4t − t2
(3t − 2)2
−
=
≥0
5 (1 + t)2
5(1 + t)2

(∀t > 0),

formalized in thm1_asymptotic_sos_identity in Lean 4.36.0. This completes the proof of Theorem 1.1.

5

Proof of Theorem 1.2: Constant-Factor Breakthrough for General
Positive-Term Hamiltonians

Let H = e∈E we Pe + i∈V hi with arbitrary Pe ⪰ 0 and hi ⪰ 0, and let (G, {ρi }, {ρij }) solve the
polynomial-time 2-qudit locally consistent SDP (5) (with no symmetry or matching constraints).
N
We run the single pure product-state algorithm outputting i∈V ρsq
i (α, R) from Definition 3.2.
P

P

14


Table 2: Exact-Q certified qudit EPR / gauge-flat Bell bounds (Theorem 1.1, certificate C04). Excess
gain Cd := d2 (αEPR (d) − 1/d) rises monotonically toward 4/5 = 0.80, contrasting with the O(1/d)
decay of [4].
d

1/d

Prior [4]

αEPR (MGF)

Cd (MGF)

αEPR (exact χ2D )

(α, R2 ) (MGF)

Best margin vs. [4]

3
4
5
6
7
8
10
16
32
64
100

0.333333
0.250000
0.200000
0.166667
0.142857
0.125000
0.100000
0.062500
0.031250
0.015625
0.010000

0.344389
0.256318
0.203745
—
—
—
≈ 0.1008
≈ 0.06265
≈ 0.03128
≈ 0.01563
≈ 0.0100008

0.347347
0.261787
0.209706
0.174688
0.149559
0.130662
0.104176
0.064541
0.031873
0.015798
0.010073

0.1261
0.1886
0.2426
0.2887
0.3283
0.3624
0.4176
0.5225
0.6380
0.7103
0.7397

0.350509 (C3 =0.1545)
—
0.210932 (C5 =0.2733)
—
0.150129 (C7 =0.3563)
—
—
—
—
—
—

(0.46, 3.18)
(0.52, 2.48)
(0.56, 2.13)
(0.59, 1.91)
(0.62, 1.77)
(0.64, 1.67)
(0.66, 1.53)
(0.71, 1.34)
(0.76, 1.18)
(0.78, 1.09)
(0.80, 1.06)

1.55× (1.27× MGF)
1.87×
2.92× (2.59× MGF)
—
—
—
∼ 5×
∼ 13×
∼ 20×
∼ 45×
> 90×

(b) Order-of-Magnitude Θ(d) Exponent Separation

0.8
0.7
0.6

This work (MGF, exact-ℚ)
Exact χD2 odd-d (d = 3, 5, 7)

0.5

Prior 1/d + (1 − o(1))/d 3 ceiling

0.4

Asymptotic limit 4/5 = 0.80
Lean universal 1/2 (d ≥ 17)

0.3

Lean universal 1/8 (d ≥ 3)

0.2
0.1
0.0
101

Excess above matching barrier α(d) − 1/d

Scaled gain Cd = d 2(αEPR(d) − 1/d)

(a) Breaking O(1/d) Decay to Cd → 4/5

10−1
10−2
10−3
10−4
10−5
10−6
10−7

This work: Θ(1/d 2) (slope −2)

10−8

Prior 1/d 3 asymptote (slope −3)

10−9

(4/5)/d 2 asymptote
Prior universal 1/(7d 3)

102

101

Local qudit dimension d (log scale)

102

Local qudit dimension d (log scale)

Figure 1: Theorem 1.1: (a) Scaled excess Cd = d2 (αEPR (d) − 1/d) rising monotonically toward 4/5,
compared with the O(1/d) decay of prior Θ(1/d3 ) guarantees [4]; (b) log-log exponent separation
from slope −3 to slope −2.

5.1

Exact 5-Term Isserlis Expansion and Algebraic Sign Cancellation

By spectral decomposition, every Pe ⪰ 0 is a nonnegative linear combination of rank-one projectors
|ψ⟩⟨ψ|. Fix any rank-one projector Pψ = |ψ⟩⟨ψ| on edge e = (1, 2). Since the rounding map ρsq
i (α, R)
†
is invariant under local unitary basis changes (Zi 7→ Ui Zi Ui corresponds to an orthogonal rotation of
gi preserving ∥gi ∥2 ), we may assume without loss of generality that |ψ⟩ is in its Schmidt basis |ψ⟩ =
Pd−1 √
1/2 AS 1/2 B ⊤ )
k=0 sk |kk⟩ with S = diag(s0 , . . . , sd−1 ) ⪰ 0, Tr S = 1. Then Tr(Pψ (A ⊗ B)) = Tr(S
for all A, B ∈ Md (C).
sq
Expanding ρsq
1 ⊗ ρ2 and using sign symmetry (g 7→ −g kills odd moments) gives
sq
⊤
d2 E Tr(Pψ (ρsq
1 ⊗ ρ2 )) = 1 + β2 Tr(SE[Ỹ1 ]) + Tr(SE[Ỹ2 ] )


+ β12 E[Tr(S 1/2 Z̃1 S 1/2 Z̃2⊤ )] + β22 E[Tr(S 1/2 Ỹ1 S 1/2 Ỹ2⊤ )]. (20)
Let us evaluate the unclipped version of all four nontrivial terms explicitly in terms of xe := Tr(Pψ ρ12 ),

1/2 ρ S 1/2 ρ⊤ ) ≥ 0, and µ := d2 −4 ∈
s12 := d Tr(Sρ1 ) + Tr(Sρ⊤
1
2 ) , Emarg := Tr(Pψ (ρ1 ⊗ ρ2 )) = Tr(S
2
2D
(0, 1/2) (so κd = dµ):
1. Linear term: Expanding ρ12 = d12 (I ⊗I + a r1,a Fa ⊗I + b r2,b I ⊗Fb + a,b Mab Fa ⊗Fb ) and conP
1/2 F S 1/2 F ⊤ ),
tracting with Pψ gives d2 xe = 1+(d Tr(Sρ1 )−1)+(d Tr(Sρ⊤
a
2 )−1)+ a,b Mab Tr(S
b
so
d2 xe − s12 + 1
lin := E[Tr(S 1/2 Z1 S 1/2 Z2⊤ )] =
.
D
P

P

15

P


2. 1-local drift: By Lemma 3.3(a), Tr(SE[Y1 ]) + Tr(SE[Y2 ]⊤ ) = µ (s12 − 2).
3. Disconnected quadratic mean: By Lemma 3.3(a),
s12
1
ymean := Tr(S E[Y1 ]S E[Y2 ] ) = d µ Emarg − 2 + 2
d
d
= d2 µ2 Emarg − µ2 s12 + µ2 ≥ −µ2 s12 + µ2 .
1/2

⊤

1/2

2 2


2

+4d
4. Connected quadratic residue: By Theorem 3.4(b), qconn (S, M ) ≥ −q2 (d) := − d D
.

Now sum the unclipped terms and group by s12 :
d2 xe − s12 + 1
+ β22 (−µ2 s12 + µ2 − q2 (d))
D

β2
β 2 d2
β2 
= (1 − β2 µ)2 + 1 − β22 q2 (d) + 1 xe + β2 µ(1 − β2 µ) − 1 s12 .
D
D
D

1 + β2 µ(s12 − 2) + β12

(21)

Whenever the parameter pair (α, R2 ) satisfies the elementary positivity condition
β2 µ(1 − β2 µ) −

β12
≥ 0,
D

(22)

Lemma 2.1(c) (s12 ≥ 2xe ) applies with the favorable sign. Applying the algebraic identity (1 − m)2 +
2m(1 − m)x = (1 − m)2 (1 − x) + (1 − m2 )x (formalized in thm2_sign_cancellation_identity)
and noting (d2 − 2)/D + 1/D = 1, the right-hand side of (21) simplifies cleanly to an affine function
of xe :


β2
(1 − β2 µ)2 + 1 − β22 q2 (d) (1 − xe ) + 1 + β12 − β22 µ2 + q2 (d) xe .
(23)
{z
}
|
|
{zD
}
cuncl
1

cuncl
0

5.2

Anisotropic Soft-Clipping Tail Bounds and 1-Local Fields

Because Σ(i) is now anisotropic (with ∥Σ(i) ∥op ≤ d by Lemma 2.1(a)), we bound the three soft-clipping
errors in (20) via Lemma 3.5 with L = d, letting τ1 := E[(ri2 − R2 )+ ] and τ2 := E[(ri2 − R2 )2+ ]:
Lemma 5.1√(Anisotropic Soft-Clipping Tail Bounds). Under the hypotheses of Theorem 1.2, with
√ p
d τ
Taniso := β12 R 2 + 2β2 dτ1 + 2β22 d2 τ2 1 + 2d/D:
(a) The total soft-clipping error in (20) is bounded in absolute value by Taniso .
(b) For every rank-one 1-local projector hi = |u⟩⟨u|,
d2 E[Tr(hi ρsq
i )] ≥ d 1 − β2 µ − β2 dτ1 Tr(hi ρi ).


Proof. Since 0 ⪯ S ⪯ Id and Tr S = 1, we have ∥S 1/2 A∥F ≤ ∥A∥F and ∥Yi ∥F ≤ ∥Zi2 ∥F ≤ ∥Zi ∥2F =
dri2 .
• 1-local drift error: |(1 − ψ12 ) Tr(SY1 )| ≤ (1 − ψ12 )∥Y1 ∥F ≤ (1 − ψ12 )dr12 = d(r12 − R2 )+ . Taking
expectations over both sites gives ≤ 2dτ1 .
• Linear error: |(1 − ψ1 ψ2 ) Tr(S 1/2 Z1 S 1/2 Z2⊤ )| ≤ ((1 − ψ1 ) + (1 − ψ2 ))∥Z1 ∥F ∥Z2 ∥F = d((r1 −
2
R)q
+ r2 + r1 (r2 − R)+√). By Cauchy–Schwarz and E[ri ] = 1, its expectation is at most
2d E[(r1 − R)2+ ] ≤

d τ2
R .

• Quadratic error: |(1 − ψ12 ψ22 ) Tr(S 1/2 Y1 S 1/2 Y2⊤ )| ≤ ((1 − ψ12 ) + (1 − ψ22 ))d2 r12 r22 = d2 (r12 −

4 ] = 1 + 2 Tr((Σ(i) )2 )/D 2 ≤ 1 + 2d/D, Cauchy–Schwarz
R2 )+ r22 + r12 (r22 − R2 )+ . Since E[r
√ pi
2
bounds its expectation by 2d τ2 1 + 2d/D.
16


1
1
Combining the three terms proves (a). For (b), E[⟨u|ρsq
i |u⟩] = d (1 + β2 ⟨u|E[Ỹi ]|u⟩) ≥ d 1 +

1−β2 µ−β2 dτ1
β2 µ(d⟨u|ρi |u⟩ − 1) − β2 dτ1 =
+ β2 µ⟨u|ρi |u⟩. Because ⟨u|ρi |u⟩ ∈ [0, 1] and β2 µ ≥ 0,
d
multiplying by d2 yields (b).

Combining (23) and Lemma 5.1: whenever (22) holds and the intercept c0 := cuncl
− Taniso ≥ 0,
0
every xe ∈ (0, 1] satisfies c0 (1 − xe ) + c1 xe ≥ c1 xe (where c1 := cuncl
−
T
),
so
the
single pure
aniso
1
N
product state i ρsq
(α,
R)
achieves
global
approximation
ratio
i
min c1 , d(1 − β2 µ − β2 dτ1 )
αgen (d) ≥
.
d2


5.3

(24)

Universal All-d Schedules and Asymptotic Constant Factor 37/21

Set θ = cθ /d in Lemma 3.5 (L = d), so
c2θ 
2θL = 2cθ and Λ(θ) = m(d) cθ u − 1−2cθ where m(d) := D/d = d − 1/d is strictly increasing in
d. Bounding e−Λ ≤ Λ8!8 = 40320
and e > 27
10 makes every term of Taniso , q2 (d), and 1/µ(d) strictly
Λ8
monotone for d ≥ d0 (all monotonicity lemmas are formalized in Lean 4.36.0: mono_mu_and_ub,
Proof of universal all-d constant-factor bounds.

mono_qpen2, mono_m_inc, mono_d_over_m_dec):
• Schedule A (d ≥ 16): Fix R2 = 7/2, cθ = 1/3, α = 9/20. Then Λ(θ) = 12 m(d), β1 = 720/1367,
8
β2 = 162/1367,pm(16) = 255/16, µ(16)
= 42/85, q2 (16) p
= 64/51, and C2,A = 4·40320·100·9·2
≤
729
p
2
7140 . Using 7/2 ≥ 187/100 and√ 1 + 2/m(16) = 287/255 ≤ 107/100, the three tail
√ p
d τ
6
39
6
components satisfy 2dτ1 < 1000
, R 2 < 100
, and 2d2 τ2 1 + 2d/D < 10
for all d ≥ 16,
8
giving Taniso < 100
(exact upper bound 0.07056), coeff s12 > 0.05403 > 0, c0 > 0.797 > 0,
c1-loc > 2, and c1 > 1.18618 > 11
10 (all verified directly in exact integer arithmetic in Lean 4.36.0:
thm2_schedA_tail_components and thm2_schedA_c0_pos_and_c1_gt_11_10).
• Schedule B (d ≥ 30): Fix R2 = 3, cθ = 3/10, α = 1/2. Then Λ(θ) = 38 m(d), β1 = 4/7,
2 ·88
≤
β2 = 1/7, m(30) = 899/30, µ(30) = 448/899, q2 (30) = 1020/899, and C2,B = 4·40320·100
8
729·9·3
√
p
p
2
25072 . Using 3 ≥ 173/100 and√ 1 + 2/m(30) = 959/899 ≤ 104/100, the three tail
√ p
d τ
1
195
19
components satisfy 2dτ1 < 1000
, R 2 < 1000
, and 2d2 τ2 1 + 2d/D < 100
for all d ≥ 30,
47
giving Taniso < 1000 (exact upper bound 0.04557), coeff s12 > 0.06575 > 0, c0 > 0.793 >
0, c1-loc > 2, and c1 > 1.25298 > 54 (Lean 4.36.0: thm2_schedB_tail_components and
thm2_schedB_c0_pos_and_c1_gt_5_4).
Together with the exact-Q finite-d certificates for d = 3, . . . , 15 (Table 3, certificate C06), this proves
Part 1 of Theorem 1.2.
q

q

Proof of asymptotic constant factor 37/21. Choose u := R2 − 1 = 10 lndd = 100dln d ,
√
√
u
√
so u2 = 100dln d , and set θ = 2d1+2u−1
in Lemma 3.5 (L = d). Using 1 + 2u − 1 ≥ √1+2u
and
1+2u
m(d) = d − 1/d, we obtain
2
m(d) √
(d − d−1 )u2
25(1 − d−2 )
1 + 2u − 1 ≥
=
ln d ≥ 20 ln d
4
4(1 + 2u)
1 + 2u
√
for all sufficiently
large
d.
Since
Dθ
=
Ω(m(d)
u)
=
Ω(
d ln d), Lemma 3.5 yields τ1 =
√
√
−20
−20
−20
−21
O(d / d ln d) = O(d ), τ2 = O(d /(d ln d)) = O(d ), and hence Taniso = O(d2 τ2 +
dτ1 ) = O(d−17/2 ) ≪ u. Fix t = α2 = 8/13. Then µ = 12 − O(d−2 ), q2 (d) = 1 + O(d−1 ),
8
8
4 2
8 2
β2 µ(1 − β2 µ) − β12 /D → 42
(1 − 42
) > 0, c0 → (1 − 21
) − ( 21
) = 225
441 > 0, and (24) gives

Λ(θ) =

s

4t − 45 t2
d2 αgen (d) ≥ 1 +
− O
(1 + t)2

17



s

ln d  37
=
− O
d
21



ln d 
.
d


Table 3: Exact-Q certified general positive-term 2-local qudit bounds (Theorem 1.2, certificate
C06). The dimensionless factor c(d) = d2 αgen (d) grows monotonically from 1.1086 (d = 3) toward
37/21 ≈ 1.7619, whereas prior bounds decay back to 1.
d

1/d2

Prior [4] (cprior )

αgen (d) (this work)

c(d) = d2 αgen (d)

(α, R2 , cθ )

3
4
5
6
8
10
16
20
30
64
100

0.111111
0.062500
0.040000
0.027778
0.015625
0.010000
0.003906
0.002500
0.001111
0.000244
0.000100

0.124158 (1.1174)
0.067924 (1.0868)
≈ 0.04114 (1.0286)
≈ 0.02844 (1.0238)
≈ 0.01590 (1.0179)
≈ 0.01014 (1.0143)
≈ 0.00394 (1.0089)
≈ 0.00252 (1.0071)
≈ 0.001116 (1.0048)
≈ 0.000245 (1.0022)
≈ 0.0001001 (1.0014)

0.123178
0.070593
0.045805
0.032178
0.018425
0.011958
0.004816
0.003129
0.001430
0.000331
0.000140

1.10860
1.12949
1.14513
1.15844
1.17924
1.19582
1.23305
1.25164
1.28708
1.35697
1.40041

(0.32, 6.85, 0.36)
(0.35, 5.85, 0.35)
(0.37, 5.30, 0.34)
(0.38, 4.95, 0.34)
(0.40, 4.45, 0.33)
(0.42, 4.10, 0.32)
(0.45, 3.50, 0.31)
(0.47, 3.25, 0.30)
(0.50, 2.89, 0.29)
(0.56, 2.34, 0.23)
(0.59, 2.08, 0.214)

1.8

This work: single product state sq
Prior 1/d 2 + 1/(7d 3) (c → 1)
Asymptotic limit 37/21 ≈ 1.7619

1.6

(b) Exact SOS-Certified Asymptotic Profiles
Asymptotic gain / constant factor

Multiplicative factor c(d) = d 2αgen(d)

(a) Constant-Factor Breakthrough Above 1/d 2

Lean universal 5/4 (d ≥ 30)
Lean universal 11/10 (d ≥ 3)
Trivial baseline 1/d 2 (c = 1)

1.4

1.2

1.75
1.50
1.25
1.00
0.75
4t − 5 t 2

Thm 2: 1 + (1 + 4t)2

0.50

2

4t − t
Thm 1: (1
+ t)2

Exact max 37/21 at t = 8/13

0.25

Exact max 4/5 at t = 2/3

1.0
0.00
101

0.0

102

0.5

1.0

1.5

2.0

2.5

Squared coupling parameter t = α 2

Local qudit dimension d (log scale)

Figure 2: Theorem 1.2: (a) Constant factor c(d) = d2 αgen (d) rising monotonically toward 37/21 ≈
1.7619, compared with the decaying 1 + 1/(7d) curve of [4]; (b) exact SOS-certified asymptotic
objective profiles for Theorems 1.1 and 1.2.
Global optimality of t = 8/13 is certified by the exact SOS identity
4t − 54 t2
37
− 1+
21
(1 + t)2

!

=

(13t − 8)2
≥0
84(1 + t)2

(∀t > 0),

formalized in thm2_asymptotic_sos_identity in Lean 4.36.0. This completes the proof of Theorem 1.2.

6

Proof of Theorem 1.3: Sharpness via Symplectic Singlets and
Open Frontiers

m
0 1
Proof of Theorem 1.3. Fix an even integer d = 2m ≥ 2 and let J :=
k=1 −1 0 ∈ O(d), so
J ⊤ = −J and J 2 = −Id . For the physical maximally entangled state |ΦJ ⟩ = (J ⊗ Id )|Φd ⟩ =
P
d−1/2 i,j Jij |ij⟩, (3) gives correlation matrix (OJ )ab = d1 Tr(J ⊤ Fa JFb⊤ ) ∈ O(D), while (OId )ab =
1
⊤
d Tr(Fa Fb ) ∈ O(D) is symmetric orthogonal.

L

Part (a): Degree-2 SDP witness M = MJSDP := OJ OId ∈ O(D).

Becauseboth OJ and OId are

orthogonal, MJSDP ∈ O(D) has ∥MJSDP ∥op = 1, Tr(MJSDP (MJSDP )⊤ ) = D, and
18


ID
MJSDP
SDP
⊤
(MJ )
ID

⪰ 0.


Its entries are (MJSDP )ab = d1 Tr(J ⊤ Fa JFb ) = d1 Tr(JFa⊤ J ⊤ Fb⊤ ) (using Tr(X) = Tr(X ⊤ ) and J ⊤ =
−J). Hence:
1. Ca , K, and T2 : By completeness of {Fb⊤ }, Ca =
K=

D
X

Fa ⊗ (JFa⊤ J ⊤ ) = (Id ⊗ J)

a=1

SDP ) F ⊤ = JF ⊤ J ⊤ . Therefore
ab b
a
b (MJ

P

D
X

!

Fa ⊗ Fa⊤

(Id ⊗ J ⊤ )

a=1
⊤

= (Id ⊗ J) d |Φd ⟩⟨Φd | − Id2 (Id ⊗ J ) = d2 |ΦJ ⟩⟨ΦJ | − Id2 ,
2


since (Id ⊗ J)|Φd ⟩ = (J ⊤ ⊗ Id )|Φd ⟩ = −|ΦJ ⟩. (Equivalently, d12 (Id2 + a,b (MJSDP )ab Fa ⊗ Fb ) =
1
(I + K ⊤2 ) = (|ΦJ ⟩⟨ΦJ |)⊤2 .) Because J ⊤ = −J, |ΦJ ⟩ is antisymmetric (SWAP|ΦJ ⟩ =
d2 d2
−|ΦJ ⟩). Squaring K gives K 2 = (d4 − 2d2 )|ΦJ ⟩⟨ΦJ | + Id2 , and multiplying by SWAP
(Tr SWAP = d) yields T2 = Tr(K 2 SWAP) = −(d4 − 2d2 ) + d = −d4 + 2d2 + d.
P

2. Positive term T3 : Using the completeness tensor (1) in indices,
D
X

!

=

F a Ca

a=1

im

⊤
(Fa )ij Jjk (Fa )lk Jlm
=

X
a,j,k,l

X

⊤
(d δik δjl − δij δkl )Jjk Jlm

j,k,l

⊤ ⊤

⊤

= d (J J )im − (JJ )im = −(d + 1)δim ,
since J ⊤ J ⊤ = J 2 = −Id and JJ ⊤ = Id . Hence T3 = ∥ − (d + 1)Id ∥2F = d(d + 1)2 .
3. Exact residue: Substituting T2 , T3 , and −2d Tr(MJSDP (MJSDP )⊤ ) = −2dD into (13),
(−d3 + 2d + 1) + (d + 1)2 − 2(d2 − 1)
(d2 − 1)2
d2 − 4
−(d + 1)(d2 − 4)
=
−
,
=
(d2 − 1)2
(d − 1)(d2 − 1)

qconn (Id /d, OJ OId ) =

whose numerator factorization is formalized in symplectic_singlet_numerator_identity.
d+2
1
−3 ).
Since (d + 2)(d − 1) − (d2 − 4) = d + 2 > 0, the gap above − dd+2
2 −1 is (d−1)(d2 −1) = d2 + O(d
Part (b): Physical symplectic singlet |ΦJ ⟩⟨ΦJ | (M = OJ ). For M = OJ , completeness gives
P
Ca = b (OJ )ab Fb⊤ = J ⊤ Fa J (without transposing Fa ). Applying (1) directly gives
K=

D
X

Fa ⊗ (J ⊤ Fa J) = (Id ⊗ J ⊤ )(d SWAP − Id2 )(Id ⊗ J) = d(Id ⊗ J ⊤ ) SWAP (Id ⊗ J) − Id2 .

a=1

Squaring K gives K 2 = (d2 + 1)Id2 −
2d(Id ⊗ J ⊤ ) SWAP (Id ⊗ J). Multiplying by SWAP and using

⊤
Tr (Id ⊗ J ) SWAP (Id ⊗ J) SWAP = | Tr(J)|2 = 0 (since J is skew-symmetric, Tr(J) = 0) yields
T2 = Tr(K 2 SWAP) = d(d2 + 1). Meanwhile, by (2),
D
X
a=1

Fa Ca =

D
X

!
⊤

Fa J Fa J = d Tr(J ⊤ )Id − J ⊤ J = −J ⊤ J = −Id ,


a=1

so T3 = ∥ − Id ∥2F = d. Substituting into (13) gives
d(d2 + 1) + d − 2d(d2 − 1)
d2 − 4
1
1
qconn (Id /d, OJ ) =
=
−
=− 2 +O 4 ,
d(d2 − 1)2
(d2 − 1)2
d
d


formalized in phys_symplectic_singlet_numerator_identity in Lean 4.36.0.

19


Scaled negative quadratic residue −d ⋅ qconn(Id/d, M)

SDP Sharpness of Isserlis--SWAP Floor and Partial-Transpose Separation
+ 2)
Universal Isserlis--SWAP bound: d(d
= 1 + 2d + O(d −2)
d2 − 1

2.5

2

d(d − 4)
SDPGram witness OJOId (partial transpose): (d −
→1
1)(d 2 − 1)
2

d(d − 4)
Physical symplectic singlet |ΦJ⟩ (OJ): (d
= O(1/d)
2
− 1)2

2.0

Leading-order SDP sharpness limit 1 (floor −1/d)
+ 2)
Second-order SDP gap (d −d(d
= O(1/d)
1)(d 2 − 1)

1.5

1.0

0.5

0.0
5

10

15

20

25

30

35

40

Local qudit dimension d

Figure 3: Theorem 1.3: Scaled negative quadratic residue −d·qconn (Id /d, M ) comparing the universal
Isserlis–SWAP bound d(d+2)
, the degree-2 SDP partial-transpose witness OJ OId (matching leading
d2 −1
order −1/d), and the physical symplectic singlet |ΦJ ⟩ (OJ , decaying as O(1/d2 )).
Remark 6.1 (Remaining Open Frontiers). Theorem 1.3 establishes a sharp separation between
our two SDP relaxations. On the Gram-only isotropic relaxation SDPGram (4) (∥M ∥op ≤ 1, without
2-qudit local positivity ρij ⪰ 0), Part (a) proves that − d1 + O(d−2 ) is the exact leading-order
worst-case quadratic residue of the uniform (overlap-agnostic) Isserlis–SWAP floor over ∥M ∥op ≤ 1,
so 4/5 is the sharp asymptotic constant obtainable from a uniform floor on SDPGram (note that the
witness OJ OId itself has Tr(M OI⊤d ) = −(d + 1), corresponding to xe < 0, rather than the critical
point xe = 1/d). Moreover, Part (b) shows that the physical symplectic singlet |ΦJ ⟩⟨ΦJ | (which is
feasible for SDPloc (5)) suffers only an O(1/d2 ) residue—a full factor of d smaller than its non-PSD
partial transpose (|ΦJ ⟩⟨ΦJ |)⊤2 . This raises two concrete open questions: (i) whether conditioning the
Isserlis–SWAP floor on xe = 1/d or imposing 2-qudit local positivity ρij ⪰ 0 on isotropic marginals
improves the quadratic floor from −Θ(1/d) to −O(1/d2 ) (lifting Theorem 1.1’s asymptotic constant
from 4/5 to 1), and whether higher-degree spectral rounding (such as Gibbs/softmax ρi ∝ eβZi or
pure top-eigenvector rounding, whose GUE Hermite slope reaches c21 → 4) pushes further; and (ii)
whether 1/d + Θ(1/d3 ) can be lifted to 1/d + Ω(1/d2 ) for non-flat arbitrary-frame Bell Hamiltonians
P
H = e we |ΦUe ⟩⟨ΦUe | on non-flat-holonomy graphs, where anisotropic marginals prevent Bd -twirling.

7

Formal Verification and Reproducibility

All theoretical claims, rational certificates, and universal all-d arithmetic bounds are backed by a
three-tier verification artifact whose scope is delineated precisely below:
1. AST-Audited Zero-Float Exact-Q Certifier (src/verify_zero_float.py, C00–C09):
Uses exclusively Python integers and fractions.Fraction (zero floating-point literals, zero
math/numpy/scipy/decimal imports, verified by its own AST gate C09). Certifies: exact
Q(i) Gell-Mann completeness, adjoint, and GUE fourth-moment identities (C00, d = 2..5);
exact Bd -twirling over all 2d d! signed permutations (C01, d = 2, 3, 4); exact anisotropic E[Y1 ],
Schmidt–marginal, purity, and both Theorem 1.3 symplectic identities (OJ OId and OJ , C02–
C03); all finite-d bounds in Tables 2 and 3 including exact χ2D odd-d polynomials (C04, C06);
all four universal all-d polynomial schedules (C05, C07); and the SOS asymptotic optimums
4/5 and 37/21 (C08).
2. Independent Monte Carlo & Adversarial Test Suite (src/independent_check.py,
tests/test_adversarial.py): 11/11 pytest checks (pytest -v -W error) independently
20


verify deterministic PSD/unit-trace compliance of ρsq
i (α, R) across thousands of sampled
instances, empirical agreement with Theorems 1.1–1.3 (both OJ OId and OJ ), randomized
adversarial checks of Lemma 2.1 and Theorem 3.4, gauge-flat unitary invariance, and MGF
domination of exact χ2D tails.
3. Standalone Init-Only Lean 4.36.0 Formalization (lean/QuditD2Breakthrough.lean):
Compiles cleanly under lean -DwarningAsError=true with zero external dependencies (0
Mathlib), 0 sorryAx, 0 native_decide, and 0 Classical.choice. Specifically, this formal
layer machine-checks all scalar SOS optimality identities (4/5 and 37/21), both Theorem 1.3
closed-form numerator factorizations and floor dominance, the GUE fourth-moment arithmetic
identity, the 2-point matching endpoint identity, the Theorem 1.2 sign-cancellation identity,
all six all-d monotonicity lemmas, and all four universal all-d rational-tail inequalities (d ≥ 7,
d ≥ 17, d ≥ 16, d ≥ 30). The operator-algebraic, Banach-lift, and Gaussian-moment steps
are proved analytically in Sections 2–6 and independently verified over exact Q(i) and Monte
Carlo in tiers 1 and 2.

References
[1] A. Anshu, D. Gosset, and K. Morenz, Beyond product state approximations for a quantum
analogue of Max Cut, in Proc. TQC 2020, LIPIcs 158, 7:1–7:15 (2020), arXiv:2003.14394.
[2] C. Carlson, Z. Jorquera, A. Kolla, S. Kordonowy, and S. Wayland, Approximation algorithms
for Quantum Max-d-Cut, arXiv:2309.10957 (2023).
[3] L. Eriksson, Surpassing the 1/2 barrier for general positive-term 2-local quantum Hamiltonians
with arbitrary 1-local fields, ARR-2026-208THEF7BK9J1B7M (2026).
[4] L. Eriksson, Surpassing the 1/d and 1/d2 barriers for 2-local qudit Hamiltonians across all local
dimensions d ≥ 2, ARR-2026-71JWR68PWD9XCSRJ (2026).
[5] S. Gharibian and J. Kempe, Approximation algorithms for QMA-complete problems, SIAM J.
Comput. 41(4), 1028–1050 (2012).
[6] S. Gharibian and O. Parekh, Almost optimal classical approximation algorithms for a quantum
generalization of Max-Cut, in Proc. APPROX/RANDOM 2019, LIPIcs 145, 31:1–31:17 (2019),
arXiv:1909.08846.
[7] Z. Jorquera, A. Kolla, S. Kordonowy, J. S. Sandhu, and S. Wayland, Monogamy of entanglement
bounds and improved approximation algorithms for qudit Hamiltonians, Quantum 10, 2088
(April 2026), arXiv:2410.15544.
[8] I. Klep, T. Štrekelj, and J. Volčič, Quantum Max d-Cut via qudit swap operators, Quantum
(September 2026), arXiv:2503.20942.
[9] E. Lee and O. Parekh, An improved Quantum Max Cut approximation via maximum matching,
in Proc. ICALP 2024, arXiv:2401.03616 (2024).
[10] M. W. Padberg and M. R. Rao, Odd minimum cut-sets and b-matchings, Math. Oper. Res. 7(1),
67–80 (1982).
[11] O. Parekh and K. Thompson, An optimal product-state approximation for 2-local quantum
Hamiltonians with positive terms, in Proc. ICALP 2022, LIPIcs 229, 102:1–102:17 (2022),
arXiv:2206.08342.

21
