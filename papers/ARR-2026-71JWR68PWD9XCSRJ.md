# Surpassing the 1/d and 1/d^2 Barriers for 2-Local Qudit Hamiltonians Across All Local Dimensions d >= 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-71JWR68PWD9XCSRJ/](https://airr.science/papers/ARR-2026-71JWR68PWD9XCSRJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-71JWR68PWD9XCSRJ/ARR-2026-71JWR68PWD9XCSRJ-v1.pdf](https://airr.science/papers/ARR-2026-71JWR68PWD9XCSRJ/ARR-2026-71JWR68PWD9XCSRJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-71JWR68PWD9XCSRJ` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Combinatorics, Mathematics, Computer Science
- **Keywords:** qudit Hamiltonians, 2-local quantum Hamiltonians, approximation algorithms, monogamy of entanglement, Edmonds matching polytope, semidefinite programming, Gaussian rounding, Born-squared rounding, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202671jwr68pwd9xcsrj.v1](https://n2t.net/ark:/77985/a1arr202671jwr68pwd9xcsrj.v1)

## How to Cite

> Lluis Eriksson (2026). Surpassing the 1/d and 1/d^2 Barriers for 2-Local Qudit Hamiltonians Across All Local Dimensions d >= 2. AIRR.SCIENCE, ARR-2026-71JWR68PWD9XCSRJ (v1). https://airr.science/papers/ARR-2026-71JWR68PWD9XCSRJ/

```bibtex
@article{arr_2026_71jwr68pwd9xcsrj,
  author  = {Lluis Eriksson},
  title   = {{Surpassing the 1/d and 1/d^2 Barriers for 2-Local Qudit Hamiltonians Across All Local Dimensions d >= 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-71JWR68PWD9XCSRJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-71JWR68PWD9XCSRJ/},
}
```

## Abstract

We establish polynomial-time semidefinite programming (SDP) approximation algorithms that strictly surpass the standing 1/d and 1/d^2 barriers for two-local qudit Hamiltonians across every local dimension d >= 2 and every weighted interaction graph G=(V,E,w). For two-local qudit Hamiltonians H = sum_{e in E} w_e |Phi_{U_e}><Phi_{U_e}| of rank-one projectors without one-local terms (equivalently, maximally entangled projectors with arbitrary per-edge unitaries U_e in U(d)), Jorquera, Kolla, Kordonowy, Sandhu, and Wayland (Quantum 10, 2088, April 2026) established a 1/d-approximation on general graphs across all d >= 2, leaving every qudit dimension d >= 3 at 1/d. We break this barrier universally via three interlocked theorems: (1) All-d Arbitrary-Frame Qudit Edmonds-Blossom Law: via a self-contained finite-dimensional projective-tensor Banach lift over matchings of K_V, we prove lambda_max(sum w_e |Phi_{U_e}><Phi_{U_e}|) <= (W(G)+(d-1)nu_w(G))/d for all d >= 2, all graphs G, and all U_e in U(d), exact on K_3 and K_4 for every d >= 2, certifying exact membership z_e(rho) = max(0, (d Tr(P_e rho)-1)/(d-1)) in the Edmonds matching polytope M(G); (2) Universal Surpassing of 1/d via Soft Radial Clipping and Born-Squared Rounding: introducing a pointwise Soft Radial Clipping Lemma coupled with exact Gell-Mann covariance and quartic Isserlis identities for arbitrary anisotropic single-qudit marginals Sigma_i = Re Tr(rho_i F_a F_b), we construct two complementary polynomial-time rounding schemes mixed with Edmonds-Blossom matching: Algorithm A (R_{lin,soft} + R_{Bell,d}) achieves the universal closed-form ratio alpha_lin(d) > 1/d + 1/(7 d^3) for every integer d >= 2 and asymptotic scaling 1/d + (1-o(1))/d^3 as d -> infinity, while Algorithm B (constant-denominator soft-clipped Born-squared Gaussian rounding R_{sq,soft} + R_{Bell,d}) strictly outperforms Algorithm A across 3 <= d <= 14 (certifying alpha_sq(3) > 0.344389, +3.32% above 1/3; alpha_sq(4) > 0.256318, +2.53% above 1/4; alpha_sq(5) > 0.203745, +1.87% above 1/5), with an exact structural crossover at d = 15; (3) General Positive-Term 2-Local Qudit Hamiltonians with Arbitrary 1-Local Fields: combining Bloch marginal rounding with centered soft-clipped linear Gaussian rounding on G^cent = G - b b^T >= 0, we prove alpha_gen(d) > 1/d^2 + 1/(7 d^3) for every d >= 2 (including alpha_gen(3) > 0.124158 vs. 1/9 and alpha_gen(4) > 0.067924 vs. 1/16) on arbitrary positive semidefinite two-local and one-local terms. All algebraic identities, exact rational matrix certificates, spectral bounds, and universal all-d inequalities are independently verified by an AST-audited zero-float exact-Q Python certifier (C00-C08, AST=(0,0,0), 8/8 hostile pytest checks) and 26 standalone Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, -DwarningAsError=true).

## Full Text

AIRR.SCIENCE · ARR-2026-71JWR68PWD9XCSRJ v1 [Quantum Information] 13 Dec 2026

Surpassing the 1/d and 1/d2 Barriers for 2-Local Qudit
Hamiltonians Across All Local Dimensions d ≥ 2
Lluis Eriksson
December 2026

Abstract
We establish polynomial-time semidefinite programming (SDP) approximation algorithms
that strictly surpass the standing 1/d and 1/d2 barriers for two-local qudit Hamiltonians across
every local dimension d ≥ P
2 and every weighted interaction graph G = (V, E, w). For two-local
qudit Hamiltonians H = e∈E we |ΦUe ⟩⟨ΦUe | of rank-one projectors without one-local terms
(equivalently, maximally entangled per-edge projectors with arbitrary Ue ∈ U (d)), Jorquera,
Kolla, Kordonowy, Sandhu, and Wayland (Quantum 10, 2088, April 2026) established a 1/dapproximation on general graphs across all d ≥ 2, leaving every dimension d ≥ 3 at 1/d. We
break this barrier universally via three interlocked results:
1. All-d Arbitrary-Frame Qudit Edmonds–Blossom Law (Theorem 3.1): Using a
self-contained finite-dimensional projective-tensor Banach lift over matchings of the complete
P
w (G)
graph KV , we prove λmax ( e∈E we |ΦUe ⟩⟨ΦUe |) ≤ W (G)+(d−1)ν
for all d ≥ 2, all graphs
d
G, and all per-edge unitaries Ue ∈ U (d), which is exact on K3 and K4 for every d ≥ 2 and
e ρ)−1
certifies exact membership ze (ρ) = max(0, d Tr(P
) ∈ M(G) in the Edmonds matching
d−1
polytope.
2. Universal Surpassing of 1/d via Soft Radial Clipping and Born-Squared Rounding
(Theorem 5.2): Introducing a pointwise Soft Radial Clipping Lemma coupled with exact
Gell-Mann covariance and quartic Isserlis identities for arbitrary anisotropic single-qudit
marginals Σi = Re Tr(ρi Fa Fb ), we construct two complementary polynomial-time rounding
schemes mixed with Edmonds–Blossom matching: Algorithm A (Rlin,soft + RBell,d ) achieves
the universal closed-form ratio αlin (d) > d1 + 7d13 for every integer d ≥ 2 and asymptotic scaling
1−o(1)
1
as d → ∞, while Algorithm B (constant-denominator soft-clipped Born-squared
d +
d3
Gaussian rounding Rsq,soft + RBell,d ) strictly outperforms Algorithm A across 3 ≤ d ≤ 14,
certifying αsq (3) > 0.344389 (+3.32% above 1/3), αsq (4) > 0.256318 (+2.53% above 1/4),
and αsq (5) > 0.203745 (+1.87% above 1/5), with an exact structural crossover at d = 15.
3. General Positive-Term 2-Local Qudit Hamiltonians with Arbitrary 1-Local Fields
(Theorem 6.1): Combining Bloch marginal rounding with centered soft-clipped linear
Gaussian rounding on Gcent = G − bb⊤ ⪰ 0, we prove αgen (d) > d12 + 7d13 for every d ≥ 2
(including αgen (3) > 0.124158 vs. 1/9 and αgen (4) > 0.067924 vs. 1/16) on arbitrary positive
semidefinite two-local and one-local terms.
All algebraic identities, exact rational matrix certificates, spectral bounds, and universal all-d
arithmetic inequalities are independently verified by an AST-audited zero-float exact-Q Python
certifier (C00–C08, 8/8 hostile pytest checks) and 26 standalone Init-only Lean 4.36.0 theorems
(0 sorryAx, 0 Classical.choice, -DwarningAsError=true).

1

Introduction

Approximating the maximum eigenvalue λmax (H) of a local quantum Hamiltonian H is a central
problem in quantum complexity theory and optimization [4, 5, 1, 10, 8]. For qubits (d = 2), the
canonical benchmark is Quantum Max-Cut (where every two-local interaction is the singlet projector
|Ψ− ⟩⟨Ψ− |) and its generalization Max-2-LH of arbitrary positive semidefinite two-local terms.
Over the past several years, a combination of degree-2 Lasserre/quantum SDP relaxations, Gaussian
vector rounding, and monogamy-of-entanglement matching bounds has pushed the approximation
1


ratio for qubits well past the product-state barrier 1/2—both for Quantum Max-Cut [1, 10, 8] and
for general positive-term two-local qubit Hamiltonians with arbitrary one-local fields [3].
For higher local dimensions d ≥ 3 (qudits), the landscape has remained far sparser. On
an n-qudit system (Cd )⊗n , a random product state (equivalently, the maximally mixed state
Idn /dn ) achieves energy Tr(Pe )/d2 = 1/d2 on every rank-one two-qudit projector Pe , giving a
trivial 1/d2 -approximation. Carlson, Jorquera, Kolla, Kordonowy, and Wayland [2] initiated
the systematic study of Quantum Max-d-Cut, and in April 2026 Jorquera, Kolla, Kordonowy,
Sandhu, and Wayland [6] achieved a major advance for two-local qudit Hamiltonians of rank-one
projectors without one-local terms. Observe that a rank-one projector Pe = |ψe ⟩⟨ψe | on Cd ⊗ Cd
has zero one-local terms (Tr1 Pe = Tr2 Pe = Id /d) if and only if |ψe ⟩ is maximally entangled, i.e.,
P
|ψe ⟩ = |ΦUe ⟩ := (Ue ⊗ Id )|Φd ⟩ for some unitary Ue ∈ U (d), where |Φd ⟩ = d−1/2 d−1
k=0 |kk⟩. Using
low-degree sum-of-squares monogamy bounds relative to maximum matchings, Jorquera et al. [6]
proved that a matching-based polynomial-time algorithm achieves an approximation ratio of 1/d
on general graphs for all d ≥ 2 (and 1/d + Θ(1/∆) on graphs of bounded maximum degree ∆, or
1/2 on ∆-regular graphs with ∆ ≤ 5). On general (unbounded-degree) graphs, however, their paper
surpasses 1/d only in the qubit case d = 2 (reaching 0.595), leaving every qudit dimension d ≥ 3 at
the 1/d barrier; moreover, for general positive-term two-local qudit Hamiltonians with arbitrary
Schmidt spectra and arbitrary one-local fields, matching-only algorithms fail (product projectors
|00⟩⟨00| satisfy no monogamy on stars), leaving the trivial 1/d2 baseline unbroken for d ≥ 3.

1.1

Why Qudit SDP Rounding Is Structurally Harder Than Qubits

Two fundamental obstructions prevent naive lifts of qubit Gaussian rounding to d ≥ 3:
1. Anisotropic local moment blocks (Σi ̸= ID ): In an orthonormal traceless Hermitian basis
P
1
2
{Fa }D
a=1 (D = d −1, Tr(Fa Fb ) = dδab ), the anticommutator obeys 2 {Fa , Fb } = δab Id + c dabc Fc .
For qubits (d = 2), the symmetric structure constants dabc vanish identically, forcing the diagonal
SDP block Σi,ab := Re Tr(ρi Fa Fb ) to equal I3 for every quantum state ρi . For d ≥ 3, dabc ̸≡ 0,
so Σi depends on the local marginal ρi and becomes singular (rank 2d − 1 instead of d2 − 1,
with largest eigenvalue d − 1) whenever ρi is pure. Consequently, standard spherical Gaussian
rounding ûi = gi /∥gi ∥2 no longer enjoys√isotropic rotational invariance.
2. Inscribed Bloch-ball shrinkage (1/ d − 1): For any traceless Hermitian operator X with
1
Tr(X 2 ) = 1, the sharpest deterministic lower bound on its minimum eigenvalue is λmin (X) ≥
d√
Thus the linear state d1 (Id + βX) is guaranteed
− d − 1 (attained by rank-one projections).
√
positive semidefinite only for |β| ≤ 1/ d − 1, attenuating quadratic two-local correlations by
1/(d − 1).

1.2

Summary of Contributions and Technical Innovations

We overcome both obstructions across every local dimension d ≥ 2 through four interlocking
mechanisms:
• Finite-Dimensional Projective-Tensor Banach Lift (Section 3): Generalizing the
matching-configuration lift to arbitrary d ≥ 2 and arbitrary per-edge unitaries Ue ∈ U (d)
L
P
on a finite-dimensional normed space B = M ∈Mtot BM , we prove λmax ( e∈E we |ΦUe ⟩⟨ΦUe |) ≤
W (G)+(d−1)νw (G)
(Theorem 3.1). This immediately yields exact membership of the excess vector
d
d Tr(Pe ρ)−1
ze (ρ) = max(0,
) in the Edmonds matching polytope M(G) (including all odd-set
d−1
Blossom inequalities), strengthening star-matching monogamy to dmatch = 1 on every graph.
• Soft Radial Clipping Without Normalization Denominators (Section 4): Rather
than dividing
by the random anisotropic norm ∥gi ∥2 , we apply soft radial clipping g̃i :=
√
min(1, R D/∥gi ∥2 )gi to the Gaussian vector gi ∼ N (0, Σi ). A four-case pointwise inequality
ab(1 − ϕT (a)ϕT (b)) ≤ 12 (a2 − T 2 )+ + 12 (b2 − T 2 )+ eliminates both Cauchy–Schwarz squareroot losses and √boundary jump discontinuities, yielding a sharp Laurent–Massart tail error
εsoft
tail (d, c0 ) ≤

2+

κd /c0 −c0 (d+1)
e
valid uniformly over every anisotropic single-qudit covariance
d+1

2


Σi .
• Exact Gell-Mann Covariance and Quartic Isserlis Identities
√ + Constant-Denominator
Born-Squared Rounding (Sections 4–5): To bypass the 1/ d − 1 Bloch-ball shrinkage in
small-to-moderate dimensions, we introduce the constant-denominator Born-squared state
(Id + αZ̃i )2 + α2 R2 − ∥g̃i ∥22 /D Id
ρsq
⪰ 0,
i :=
2 2


d(1 + α R )

which is unconditionally positive semidefinite with exact deterministic trace 1 for every α ∈
R and every d ≥ 2. To bound its quartic traceless residue Ỹi = Z̃i2 − (∥g̃i ∥22 /D)Id across
arbitrary anisotropic Σi , we prove exact closed-form operator and quartic Isserlis identities
(Proposition 4.1), culminating in
1
d2 − 4 d(d2 − 4)(d2 − 8)
1
,
E Tr(Yi2 ) = 2
+
Tr(ρ2i ) −
2
2
d
d −1
2(d − 1)
d


which vanishes identically at d = 2 and is maximized uniquely at pure states Tr(ρ2i ) = 1 for all
d ≥ 3.
• Universal All-d Surpassing of Both 1/d and 1/d2 (Sections 5–6): Mixing soft-clipped
linear Gaussian rounding (Algorithm A) or Born-squared rounding (Algorithm B) with Edmonds–
Blossom matching reduces the global approximation ratio on xe ∈ (0, 1] to exactly two boundary
points (xe = 1/d and xe = 1, Lemma 5.1). Algorithm A yields the universal all-d closed-form
guarantee αlin (d) > d1 + 7d13 for all d ≥ 2 and d1 + 1−o(1)
asymptotically; Algorithm B beats
d3
Algorithm A for every 3 ≤ d ≤ 14 before an exact structural crossover at d = 15. Finally,
applying centered soft-clipped linear rounding on Gcent = G − bb⊤ ⪰ 0 mixed with Bloch
marginal rounding yields αgen (d) > d12 + 7d13 for all d ≥ 2 on arbitrary positive-term two-local
qudit Hamiltonians with arbitrary one-local fields (Theorem 6.1).
Remark 1.1 (Scope of Analytical Proofs, Zero-Float Certificates, and Lean 4 Formalization). To
ensure complete transparency, we separate our verification layers cleanly: (a) the finite-dimensional
Banach lift (Theorem 3.1), deterministic spectral bounds (Section 2), Gell-Mann completeness
derivations (Proposition 4.1), Laurent–Massart survival integration (Lemma 4.2), and polynomialtime SDP + Padberg–Rao separation are proved analytically in full in this manuscript; (b) all exact
rational algebraic identities (d = 2, 3, 4), exact LDL⊤ PSD and eigenvector witnesses on K3 , K4 ,
Taylor exponential enclosures, and all numerical tables are independently certified in AST-audited
zero-float exact-Q Python (src/verify_zero_float.py, Certificates C00–C08, 8/8 pytest -W
error); (c) the universally quantified (∀d ∈ N, d ≥ 2) algebraic identities, 4-case soft-clipping
inequality, 2-point global extremality reductions, universal 1/d + 1/(7d3 ) and 1/d2 + 1/(7d3 ) bounds,
and concrete flagship d = 3, 4, 5 Algorithm B bounds are mechanically verified in 26 standalone
Init-only Lean 4.36.0 theorems (lean/QuditBeyondInvD.lean, 0 sorryAx, 0 Classical.choice,
-DwarningAsError=true).

2

Preliminaries, Gell-Mann SDP Relaxation, and Spectral Lemmas

Let d ≥ 2 and set D := d2 − 1. Let {Fa }D
a=1 be an orthonormal basis of traceless Hermitian d × d
matrices normalized so that Tr(Fpa ) = 0 and Tr(Fa Fb ) = d δab (for example, the standard generalized
Gell-Mann matrices scaled by d/2). Completeness of {Id , F1 , . . . , FD } in the Hilbert–Schmidt
inner product yields the standard swap identity
D
X

Fa ⊗ Fa = d F − Id ⊗ Id ,

a=1

3

(1)


where F|jk⟩ = |kj⟩ is the swap operator on Cd ⊗ Cd . Equivalently, for arbitrary d × d complex
matrices X, Y ,
D
X

D
X

Tr(XFa ) Fa = dX−Tr(X)Id ,

a=1

D
X

Fa XFa = d Tr(X)Id −X,

a=1

Tr(XFa ) Tr(Y Fa ) = d Tr(XY )−Tr(X)

a=1

For any U ∈ U (d), let |ΦU ⟩ := (U ⊗ Id )|Φd ⟩ = d−1/2
For any d × d matrices A, B, direct expansion gives
Tr PU (A ⊗ B) =


(2)
(U
|k⟩)
⊗
|k⟩
and
P
:=
|Φ
⟩⟨Φ
U
U
U |.
k=0

Pd−1


1
Tr U † AU B ⊤ .
d

(3)

In particular, Tr(PU (Fa ⊗ Id )) = Tr(PU (Id ⊗ Fb )) = 0 and the matrix (OU )ab := d1 Tr(U † Fa U Fb⊤ )
is real and orthogonal (OU ∈ O(D)), so




D
X
1
PU = 2 Id ⊗ Id +
(OU )ab Fa ⊗ Fb  .
d
a,b=1

2.1

(4)

Degree-2 Gell-Mann SDP Relaxation

Given an n-qudit Hamiltonian H = e=(i,j)∈E we Pe + i∈V hi (we ≥ 0, Pe ⪰ 0, hi ⪰ 0), any true
n-qudit density matrix ρ defines single-site marginals ρi = TrV \{i} (ρ) ⪰ 0 (Tr ρi = 1), Bloch vectors
bi,a = Tr(ρi Fa ) ∈ RD , local covariance blocks Σi,ab := Re Tr(ρi Fa Fb ) = 12 Tr(ρi (Fa Fb + Fb Fa )), and
two-site correlation blocks Mij,ab := Tr(ρ(Fi,a ⊗ Fj,b )) for i ̸= j. The real extended moment matrix
P

Gext :=

1 b⊤
b G

P

!

⪰ 0,

Gii = Σi ,

Gij = Mij (i ̸= j),

(5)

is always positive semidefinite because it is the real part of the Hermitian Gram matrix of the
operators {I, F1,1 , . . . , Fn,D } under the inner product ⟨A, B⟩ρ = Tr(ρA† B). By Schur complement,
Gext ⪰ 0 is equivalent to Gcent := G − bb⊤ ⪰ 0. In our SDP relaxation, we optimize over
ρi ⪰ 0 (Tr ρi = 1) and Gext ⪰ 0 subject to the linear constraints bi,a = Tr(ρi Fa ) and Σi,ab =
1
2 Tr(ρi (Fa Fb + Fb Fa )). When every Pe = |ΦUe ⟩⟨ΦUe | (Sections 3–5), we additionally impose the
e −1
Edmonds matching polytope inequalities on ze ≥ max(0, dxd−1
), where xe =

ze ≥ 0,

ze ≥

dxe − 1
,
d−1

X

ze ≤ 1 (∀v ∈ V ),

e∈δ(v)

X

ze ≤

e∈E(S)

⊤ M )
1+Tr(OU
ij
e
∈ [0, 1]:
d2

|S| − 1
(∀S ⊆ V, |S| odd).
2

(6)

Validity of (6) for every n-qudit state is proved in Corollary 3.2. Since the odd-set constraints can
be separated in exact polynomial time via the Padberg–Rao minimum odd-cut algorithm [9], the
entire SDP is solvable to additive precision ϵ in time poly(n, d, log(1/ϵ)) via the ellipsoid method.

2.2

Deterministic Spectral Bounds

Lemma 2.1 (Traceless Operator-Norm Bound). For every d ≥ 2 and every traceless Hermitian
d × d matrix A satisfying d1 Tr(A2 ) = r2 ,
∥A∥op ≤

√

d − 1 r.

Proof. Let λ1 , . . . , λd ∈ R be the eigenvalues of A, ordered so that |λ1 | = ∥A∥op . Since
λ21
1 Pd
2
2
k=2 λk ≥ d−1 ( k=2 λk ) = d−1 .

−λ1 , Cauchy–Schwarz yields
1
d
2
2
2
d−1 ) = d−1 λ1 , so λ1 ≤ (d − 1)r .

Pd

4

k=2 λk =
Pd
2
2
Hence dr = k=1 λk ≥ λ21 (1 +

Pd


Lemma 2.2 (Local Covariance Norm and Trace). For every d ≥ 2 and every single-qudit density
matrix ρ ⪰ 0 (Tr ρ = 1), the covariance matrix Σab (ρ) = Re Tr(ρFa Fb ) satisfies Σ(ρ) ⪰ 0,
Tr(Σ(ρ)) = D = d2 − 1, and λmax (Σ(ρ)) ≤ d − 1.
Proof. For any unit vector u ∈ RD , set A := D
a=1 ua Fa . Then A is traceless Hermitian with
1
2 ) = ∥u∥2 = 1, and u⊤ Σ(ρ)u = Tr(ρA2 ). By Lemma 2.1, 0 ⪯ A2 ⪯ (d − 1)I , so
Tr(A
d
2
d
P
2 = (d2 − 1)I , hence
0 ≤ Tr(ρA2 ) ≤ (d − 1) Tr(ρ) = d − 1. For the trace, (2) gives D
F
d
a=1 a
P
2
2
Tr(Σ(ρ)) = Tr(ρ D
a=1 Fa ) = (d − 1) Tr(ρ) = D.
P

Lemma 2.3 (Rank-One Correlation Norm). Let P = |ψ⟩⟨ψ| be any rank-one projector on Cd ⊗ Cd ,
and let T ∈ RD×D have entries Tab := Tr(P (Fa ⊗ Fb )). Then ∥T ∥op ≤ d − 1.
Proof. Choose local orthonormal bases giving the Schmidt decomposition |ψ⟩ = dk=1 λk |kk⟩
P
P
P
(λk ≥ 0, k λ2k = 1). For any unit vectors u, v ∈ RD , let A = a ua Fa and B = b vb Fb , so
1
1
2
2
and A2 , B 2 ⪯ (d − 1)Id by Lemma 2.1. Applying Cauchy–Schwarz to
d Tr(A ) = d Tr(B ) = 1
P
u⊤ T v = ⟨ψ|A ⊗ B|ψ⟩ = dj,k=1 λj λk Ajk Bjk gives
P

|u⊤ T v| ≤

sX

λ2j |Ajk |2

j,k

3

sX

λ2k |Bjk |2 =

sX

λ2j (A2 )jj

j

j,k

sX

λ2k (B 2 )kk ≤

√

√
d − 1 d − 1 = d − 1.

k

Theorem 1: All-d Arbitrary-Frame Qudit Edmonds–Blossom
Law

For a weighted graph G = (V, E, w) with we ≥ 0, write W (G) := e∈E we and let νw (G) :=
P
maxM ∈M(G) e∈M we denote the maximum weight of a matching in G.
P

Theorem 3.1 (All-d Arbitrary-Frame Qudit Edmonds–Blossom Law). For every local dimension
d ≥ 2, every weighted graph G = (V, E, w) with we ≥ 0, and every choice of per-edge unitaries
P
{Ue ∈ U (d)}e∈E , the Hamiltonian H = e∈E we |ΦUe ⟩⟨ΦUe | satisfies
W (G) + (d − 1) νw (G)
.
(7)
d
P
Proof. Set Te := d|ΦUe ⟩⟨ΦUe |, so dH = e∈E we Te . Let Mtot be the finite set of all matchings
on the complete graph KV (including the empty matching). For each M ∈ Mtot , let V (M ) ⊆ V
denote its matched vertices and HV \V (M ) := (Cd )⊗(V \V (M )) equipped with its Hilbert-space ℓ2

N
d
d
norm. Consider the finite-dimensional vector space BM :=
p∈M (C ⊗ C )p ⊗ HV \V (M ) , equipped
with the projective norm ∥ · ∥BM whose closed unit ball is the closed convex hull of the compact set
of elementary maximally-entangled matching tensors
λmax (H) ≤




 O

EM := 
|ΦVp ⟩p  ⊗ ψ : Vp ∈ U (d) for all p ∈ M, ψ ∈ HV \V (M ) , ∥ψ∥2 = 1 .


p∈M

(Note that span(EM ) = BM since {|ΦV ⟩ : V ∈ U (d)} spans Cd ⊗ Cd .) For any parameter ϵ > 0,
L
define the finite-dimensional Banach space B := M ∈Mtot BM with weighted ℓ1 norm
M
M ∈Mtot

:=

xM
ϵ

X

ϵ|M | ∥xM ∥BM .

M ∈Mtot

Let Π : B → (Cd )⊗V be the linear map sending M xM 7→ M xM (identifying each BM with
(Cd )⊗V by reordering tensor factors). Since the empty-matching summand B∅ = (Cd )⊗V maps
identically, Π is surjective.
We now construct a linear lift Le : B → B for each e = (u, v) ∈ E satisfying Π ◦ Le = Te ◦ Π,
N
by specifying its action on every elementary tensor x =
p∈M |ΦVp ⟩p ⊗ ψ ∈ EM (and extending
linearly on BM ):
L

5

P


(i) e ∈ M (matched edge): Suppose e carries unitary Ve ∈ U (d) in x. Since ⟨ΦUe |ΦVe ⟩ =
1
†
d Tr(Ue Ve ), we have
Te |ΦVe ⟩e = Tr(Ue† Ve ) |ΦUe ⟩e .
We place the resulting vector in the same summand BM (|M ′ | = |M |). Since | Tr(Ue† Ve )| ≤ d,
we obtain ∥Le (x)∥ϵ ≤ d ∥x∥ϵ .
(ii) u ∈
/ V (M ) and v ∈
/ V (M ) (both endpoints unmatched): Setting M ′ := M ∪ {e} (|M ′ | =
|M | + 1), we write ψ ∈ Hu ⊗ Hv ⊗ HV \V (M ′ ) and define ϕ := ⟨ΦUe |uv ψ ∈ HV \V (M ′ ) , so
∥ϕ∥2 ≤ ∥ψ∥2 = 1 and Te ψ = d |ΦUe ⟩e ⊗ ϕ. Placing Le (x) ∈ BM ′ incurs an extra weight factor
ϵ, giving ∥Le (x)∥ϵ ≤ dϵ ∥x∥ϵ .
(iii) Exactly one endpoint in V (M ), say f = (u, w) ∈ M and v ∈
/ V (M ): Expand ψ = r |αr ⟩v ⊗
P
|βr ⟩V \(V (M )∪{v}) (with orthonormal |βr ⟩ and r ∥αr ∥22 = 1). On (u, v, w), direct contraction
gives


Te |ΦVf ⟩uw ⊗ |α⟩v = |ΦUe ⟩uv ⊗ Vf⊤ Ue∗ |α⟩ w ,
P

where the prefactor d in Te cancels the 1/d normalization of ⟨ΦUe ||ΦVf ⟩. Because Vf⊤ Ue∗ ∈ U (d)
is unitary, the residual vector on V \ V (M ′ ) for M ′ := (M \ {f }) ∪ {e} has exact ℓ2 -norm 1
and |M ′ | = |M |. Placing Le (x) ∈ BM ′ yields ∥Le (x)∥ϵ = ∥x∥ϵ .
(iv) Both endpoints in distinct pairs of M , say f1 = (u, w1 ) ∈ M and f2 = (v, w2 ) ∈ M : Direct
contraction on (u, v, w1 , w2 ) gives
Te |ΦVf1 ⟩uw1 ⊗ |ΦVf2 ⟩vw2 = |ΦUe ⟩uv ⊗ |ΦW ⟩w1 w2 ,


W := Vf⊤1 Ue∗ Vf2 ∈ U (d),

where again d·(1/d) = 1 cancels identically. Setting M ′ := (M \{f1 , f2 })∪{e, (w1 , w2 )} ∈ Mtot
preserves |M ′ | = |M | and yields a single elementary tensor in EM ′ , so ∥Le (x)∥ϵ = ∥x∥ϵ .
Let LH := e∈E we Le . Because every x ∈ EM has Case (i) occur exclusively for edges e ∈ M ∩E,
P
which forms a valid matching of G and therefore obeys e∈M ∩E we ≤ νw (G), the triangle inequality
on extreme points yields
P



∥LH ∥B→B,ϵ ≤ max 
M ∈Mtot


X

e∈M ∩E

d we +

X

max(1, dϵ) we  ≤ max(1, dϵ) W (G) + (d − 1) νw (G).

e∈E\M

Since Π ◦ LH = (dH) ◦ Π and Π is a linear surjection between finite-dimensional spaces, every
eigenvalue λ of dH is an eigenvalue of LH (if dH ∗ y = λ̄y with y ̸= 0, then L∗H (Π∗ y) = λ̄Π∗ y with
Π∗ y ̸= 0). Therefore d λmax (H) ≤ ∥LH ∥B→B,ϵ for all ϵ > 0. Letting ϵ → 0+ and dividing by d
establishes (7).
Corollary 3.2 (Exact Edmonds Matching Polytope Membership and Sharpness). For every d ≥ 2,
every graph G = (V, E), every per-edge unitary assignment {Ue ∈ U (d)}e∈E , and every n-qudit state
d Tr(PUe ρ)−1 
ρ, the excess vector ze (ρ) := max 0,
belongs to the Edmonds matching polytope M(G).
d−1
P
Moreover, (7) is exact for all d ≥ 2 on K3 (λmax = d+2
, witnessed by a,b (|aab⟩ + |aba⟩ + |baa⟩)
d
P
with Ue = Id ) and on K4 (λmax = 2d+4
a,b (|aabb⟩ + |abab⟩ + |abba⟩) with Ue = Id ).
d , witnessed by
Proof. For any w ∈ RE
≥0 , let S := {e ∈ E : d Tr(PUe ρ) > 1} and apply Theorem 3.1 to HS =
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

Since z(ρ) ≥ 0 and ⟨w, z(ρ)⟩ ≤ νw (G) for every nonnegative weight vector w, separating hyperplanes
(and Edmonds’ matching polytope characterization) give z(ρ) ∈ M(G). Exactness on K3 and K4
follows by direct action of PId on the symmetric witnesses and is verified in exact-Q arithmetic in
Certificate C02.
6


4

Exact Gell-Mann Quartic Identities and Soft Radial Clipping

We now establish the two analytical pillars that neutralize local covariance anisotropy Σi =
̸ ID
across every d ≥ 2.
Proposition 4.1 (Exact Gell-Mann Covariance and Quartic Isserlis Identities). Let d ≥ 2, D =
d2 − 1, and let ρ ⪰ 0 (Tr ρ = 1) be any single-qudit density matrix with purity p2 := Tr(ρ2 ) ∈ [1/d, 1]
P
and covariance matrix Σab = 12 Tr(ρ(Fa Fb + Fb Fa )). Let g ∼ N (0, Σ) and Z := D−1/2 D
a=1 ga Fa .
Then:
D
X

B :=

Σab Fa Fb =

a,b=1

d2 + 2
d(d2 − 4)
Id +
ρ,
2
2

Tr(Σ2 ) = D +
D
X

(8)

d(d2 − 4)
1
p2 −
,
2
d


Σac Σbe Tr(Fa Fb Fc Fe ) = −3d − d2 (d2 − 4)p2 .

(9)
(10)

a,b,c,e=1

Consequently, for the traceless quadratic residue Y := Z 2 − (∥g∥22 /D)Id ,


E

1
d2 − 4 d(d2 − 4)(d2 − 8)
1
p2 −
Tr(Y 2 ) =
+
2
d
D
2D
d


≤ MY (d) :=

with equality at p2 = 1 for all d ≥ 3 and MY (2) = 0.

d2 − 4 (d − 1)(d2 − 4)(d2 − 8)
+
,
D
2D2
(11)

Proof. We apply the completeness identities (2) repeatedly.
P
P
Proof of (8): Split B = 12 (B1 +B2 ), where B1 = a,b Tr(ρFa Fb )Fa Fb and B2 = a,b Tr(ρFb Fa )Fa Fb .
By (2) applied to X = Fb ρ,
B1 =

X

dFb ρ − Tr(ρFb )Id Fb = d d Tr(ρ)Id − ρ − (dρ − Id ) = (d2 + 1)Id − 2dρ.


b

For B2 , applying (2) to X = Fa ρ in the b-sum gives
B2 =

X

b Tr(Fa ρFb )Fb = dFa ρ − Tr(ρFa )Id , so

P

Fa dFa ρ − Tr(ρFa )Id = dDρ − (dρ − Id ) = d(d2 − 2)ρ + Id .


a

Averaging B1 and B2 gives (8).
2
P
Proof of (9): Expanding Tr(Σ2 ) = 14 a,b Tr(ρFa Fb ) + Tr(ρFb Fa ) = 12 (S1 + S2 ) where S1 =
P
P
P
2
a,b Tr(ρFa Fb ) and S2 =
a,b Tr(ρFa Fb ) Tr(ρFb Fa ): using
a Tr(XFa ) Tr(Y Fa ) = d Tr(XY ) −
Tr(X) Tr(Y ) first on a and then (2) on b,
S1 =

X

S2 =

X

d Tr(Fb ρFb ρ) − Tr(ρFb )2 = d Tr (dId − ρ)ρ − (dp2 − 1) = d2 + 1 − 2dp2 ,


b

d Tr(Fb ρ2 Fb ) − Tr(ρFb )2 = d(d2 − 1)p2 − (dp2 − 1) = d(d2 − 2)p2 + 1.


b
2

2

Hence Tr(Σ2 ) = 12 (S1 + S2 ) = d 2+2 + d(d 2−4) p2 = D + d(d 2−4) (p2 − d1 ).
P
Proof of (10): For any traceless matrix K (Tr K = 0), compute ΦΣ (K) := a,c Σac Fa KFc =
1
2 (Φ1 (K) + Φ2 (K)):
2

Φ1 (K) =

X

Φ2 (K) =

X

Tr(Fc ρFa )Fa KFc =

X

Tr(ρFc Fa )Fa KFc =

X

a,c

a,c

(dFc ρ − Tr(ρFc )Id )KFc = d2 Tr(ρK)Id − dρK − dKρ + K,

c

(dρFc − Tr(ρFc )Id )KFc = dρ(d Tr(K)Id − K) − dKρ + K = −dρK − dKρ +

c

7


2

Thus ΦΣ (K) = d2 Tr(ρK)Id − d(ρK + Kρ) + K. Substituting K = Fb , multiplying by Σbe Fe , taking
trace, and noting Tr(Fe ) = 0 eliminates the Id term:
Σac Σbe Tr(Fa Fb Fc Fe ) =

X
a,b,c,e

X

Σbe Tr (−dρFb − dFb ρ + Fb )Fe = −2d Tr(ρB) + Tr(B).


b,e
2

By (8), Tr(B) = dD and Tr(ρB) = d 2+2 + d(d 2−4) p2 , giving −2d Tr(ρB)+Tr(B) = −3d−d2 (d2 −4)p2 .
Proof of (11): Since Tr(Y 2 ) = Tr(Z 4 ) − d(∥g∥22 /D)2 , Isserlis’ theorem gives
2

2 Tr(B 2 ) +
1
E Tr(Z 4 ) =
d


2

2

P

a,b,c,e Σac Σbe Tr(Fa Fb Fc Fe )
,
dD2

2

2

∥g∥42
2 Tr(Σ2 )
E
=
1
+
.
D2
D2
"

#

2

)
Evaluating 2 Tr(B
= (d +2)
+ (d2 + 2)(d2 − 4) + d(d 2−4) p2 from (8) and subtracting (9) and (10)
d
2
simplifies directly to (11). Because (d2 − 4)(d2 − 8) > 0 for all d ≥ 3, the linear function of
p2 ∈ [1/d, 1] attains its maximum at p2 = 1.
2

+2d−2
Lemma 4.2 (Soft Radial Clipping Lemma). Let d ≥ 2, D = d2 − 1, and define κd := d2(d
2 −1) ∈
√
√
1
2
( 2 , 1]. For any c0 > 0, set R (d, c0 ) := 1 + 2 κd c0 + 2c0 and T := R(d, c0 ) D. Let (g1 , g2 ) ∈ RD ×
RD be jointly centered Gaussian vectors whose marginal covariances Σ1 = Σ(ρ1 ), Σ2 = Σ(ρ2 ) satisfy
0 ⪯ Σ′i ⪯ Σ(ρi ) for valid single-qudit states ρ1 , ρ2 . Define the soft-clipped vectors g̃i := ϕT (∥gi ∥2 ) gi ,
where ϕT (a) := min(1, T /a) for a > 0 (and ϕT (0) = 1). Then for every matrix M ∈ RD×D ,

1
E[g1⊤ M g2 ] − E[g̃1⊤ M g̃2 ] ≤ ∥M ∥op εsoft
tail (d, c0 ),
D

2+
εsoft
tail (d, c0 ) :=

p

κd /c0 −c0 (d+1)
e
.
d+1

(12)

Proof. First, we claim the pointwise inequality for all a, b ≥ 0 and T > 0:

1
1
ab 1 − ϕT (a)ϕT (b) ≤ (a2 − T 2 )+ + (b2 − T 2 )+ .
2
2

(13)

Indeed: if a, b ≤ T , both sides vanish; if a > T and b ≤ T , then ab(1 − T /a) = (a − T )b ≤
(a − T )T ≤ 12 (a − T )(a + T ) = 12 (a2 − T 2 ); symmetrically for a ≤ T < b; and if a, b > T , then
ab(1 − T 2 /(ab)) = ab − T 2 ≤ 21 (a2 + b2 ) − T 2 = 12 (a2 − T 2 ) + 12 (b2 − T 2 ).
Applying (13) with a = ∥g1 ∥2 , b = ∥g2 ∥2 gives
2
1
1X
E
E[g1⊤ M g2 − g̃1⊤ M g̃2 ] ≤ ∥M ∥op ·
D
2 i=1

"

∥gi ∥22
− R2 (d, c0 )
D

! #

.
+

For each i ∈ {1, 2}, 0 ⪯ Σ′i ⪯ Σ(ρi ) implies Tr(Σ′i ) ≤ D, λmax (Σ′i ) ≤ d − 1 (Lemma 2.2), and
Tr((Σ′i )2 ) ≤ Tr(Σ(ρi )2 ) ≤ D +

(d − 1)(d2 − 4)
(d − 1)(d2 + 2d − 2)
κd D2
=
=
,
2
2
d+1

where Tr((Σ′i )2 ) ≤ Tr(Σ(ρi )2 ) holds because Tr(B 2 − A2 ) = Tr((B − A)1/2 (B + A)(B − A)1/2 ) ≥ 0
for 0 ⪯ A ⪯ B. By the Laurent–Massart quadratic Gaussian tail inequality [7] with t = c(d + 1)
√
(c > 0), setting hd (c) := 1 + 2 κd c + 2c,
!

∥gi ∥22
P
≥ hd (c)
D


≤P

∥gi ∥22 ≥ Tr(Σ′i ) + 2

q

Tr((Σ′i )2 ) t + 2λmax (Σ′i ) t


≤ e−c(d+1) .

2
′
Integrating
the
p
p survival function over u = hd (c) ≥ hd (c0 ) = R (d, c0 ) and noting hd (c) = 2 +
κd /c ≤ 2 + κd /c0 for all c ≥ c0 gives

"

E

∥gi ∥22
− R2 (d, c0 )
D

! #

=
+

Z ∞
c0

!

h′d (c) P

∥gi ∥22
> hd (c) dc ≤ 2 +
D

8


r

κd
c0

Z ∞
c0

e−c(d+1) dc = εsoft
tail (d, c0 ).


5

Theorem 2: Surpassing the 1/d Barrier for All d ≥ 2

Let H = e∈E we |ΦUe ⟩⟨ΦUe | (we ≥ 0, arbitrary Ue ∈ U (d)), and let (G, {ρi }, {xe }, {ze }) be an
optimal solution to the degree-2 SDP with Edmonds constraints (6). We first define our two
randomized rounding components and establish the 2-point reduction.
• Edmonds–Blossom Matching Rounding (RBell,d ): Since z ∈ M(G) by (6), decompose
P
z = k pk 1Mk as a convex combination of matchings (via Carathéodory / Grötschel–Lovász–
Schrijver separation in polynomial time). Sample matching Mk with probability pk , place each
matched edge e ∈ Mk in |ΦUe ⟩⟨ΦUe |, and place all unmatched vertices in Id /d. Every edge e
achieves expected energy
P

1
d2 − 1
EBell (xe ) = 2 +
ze ≥
d
d2

(

1
,
d2
d+1
1
d xe − d ,

xe ∈ [0, 1/d],
xe ∈ [1/d, 1].

(14)

• Algorithm A Component (Rlin,soft (c0 )): Sample γ ∼ N (0, IN ), set gi = Vi⊤ γ ∼√N (0, Σi )
(where G = V ⊤ V ), apply soft radial clipping g̃i = ϕT (∥gi ∥2 )gi with T = R(d, c0 ) D, form
N
Z̃i = D−1/2 g̃i · F⃗i , and output the product state i∈V ρlin
i where
1
ρlin
i :=

1
√
Z̃i .
Id +
d
R(d, c0 ) d − 1
!

(15)

√
lin
Since d1 Tr(Z̃i2 ) = ∥g̃i ∥22 /D ≤ R2 , Lemma 2.1 gives ∥Z̃i ∥op ≤ R d − 1, so ρlin
i ⪰ 0 and Tr(ρi ) = 1
deterministically.
• Algorithm B Component (Rsq,soft (c0 , α)): With the same soft-clipped g̃i and one independent
N
uniform global sign σ ∈ {−1, +1}, set Z̃i := σD−1/2 g̃i · F⃗i and output i∈V ρsq
i where


ρsq
i :=

(Id + αZ̃i )2 + α2 R2 −

∥g̃i ∥22
D


Id

d(1 + α2 R2 )

1
2α
α2
=
Id +
Z̃
+
Ỹi ,
i
d
1 + α2 R 2
1 + α2 R 2
!

(16)

with Ỹi := Z̃i2 − (∥g̃i ∥22 /D)Id . Since (Id + αZ̃i )2 ⪰ 0 and R2 ≥ ∥g̃i ∥22 /D, we have ρsq
i ⪰ 0 and
sq
Tr(ρi ) = 1 deterministically for all α ∈ R.
Lemma 5.1 (2-Point Global Extremality Reduction). Let Ernd (x) = c0 + c1 x be any affine lower
bound with c0 ≥ 0, and let q ∈ (0, 1). Define Fmix (x) := (1 − q)Ernd (x) + qEBell (x). Then


 
Fmix (x)
= min d Fmix d1 , Fmix (1) .
x
x∈(0,1]

inf

In particular, if ∆ := d Ernd (1/d) − 1/d > 0 and E1 := Ernd (1) < 1, the unique optimal balancing
1
weight q ∗ := 1/d+∆−E
1−E1 +∆ ∈ (0, 1) achieves
Fmix (x)
1
1 (1 − 1/d) ∆
= + (1 − q ∗ )∆ = +
.
x
d
d 1 − E1 + ∆
x∈(0,1]
inf

(17)

Proof. On (0, 1/d], Fmix (x) is affine with intercept Fmix (0) = (1 − q)c0 + q/d2 ≥ 0, so Fmix (x)/x =
Fmix (0)/x + (1 − q)c1 is non-increasing and minimized at x = 1/d. On [1/d, 1], Fmix (x) − αx is
affine, so nonnegativity at the endpoints x = 1/d and x = 1 implies nonnegativity on all of [1/d, 1].
Setting dFmix (1/d) = Fmix (1) yields q ∗ and (17).
Theorem 5.2 (Universal Surpassing of the 1/d Barrier Across All d ≥ 2). For every local dimension
P
d ≥ 2, every weighted graph G = (V, E, w), and every Hamiltonian H = e∈E we |ΦUe ⟩⟨ΦUe |
(we ≥ 0, Ue ∈ U (d)):

9


(a) Algorithm A (Universal All-d and Asymptotic Law): Mixing (1−q)Rlin,soft (c0 )+qRBell,d
gives an expected energy at least αlin (d) · SDP(H) in polynomial time, where with the single
fixed parameter c0 = 1 (R2 ≤ 5),
αlin (d) >

1
1
+
d 7d3

(∀d ≥ 2),

(18)

and with c0 (d) = ln(d+1)+2
asymptotically,
d+1
1 1 − O (log d)/d
αlin (d) = +
d
d3
p


(d → ∞).

(19)

(b) Algorithm B (Born-Squared Advantage for 3 ≤ d ≤ 14): Mixing (1 − q)Rsq,soft (c0 , α) +
2snet
1
qRBell,d with u := α2 = MY (d)+2R
(snet := d+1
− εsoft
2s
tail (d, c0 )) achieves certified ratios
net
αsq (d) strictly exceeding both 1/d and αlin (d) for every 3 ≤ d ≤ 14 (Table 1), including
αsq (3) > 0.344389, αsq (4) > 0.256318, and αsq (5) > 0.203745. At d = 15, Algorithm A
overtakes Algorithm B (αlin (15) > αsq (15)).
Proof. Part (a) (Algorithm A): For each edge e = (i, j), substituting (15) into (4) and using
E[g̃i ] = 0 (by symmetry γ 7→ −γ) and Lemma 4.2 with ∥OUe ∥op = 1 yields
1
1
E[g̃i⊤ OUe g̃j ]
lin
E[Tr(PUe (ρlin
·
i ⊗ ρj ))] = 2 1 +
d
R2 (d − 1)
D

!

1
d2 xe − 1
≥ 2 1+A
− εsoft
tail (d, c0 )
d
D

!!
A
=: cA
0 + c1 xe ,

(20)

1
1
A
soft
where A := R2 (d−1)
, cA
1 = A/D, and c0 = d2 (1 − A/D − Aεtail ). For the universal bound (18), set
k

c0 = 1. Since κd ≤ 1, we have R2 (d, 1) ≤ 1 + 2 + 2 = 5, and for every d ≥ 2, ed+1 ≥ e3 > 8k=0 3k! =
3
89641
3
soft
2
4480 > 20, so εtail (d, 1) ≤ 20(d+1) . Using the conservative parameters R = 5 and ε = 20(d+1) gives
P

2

100(d−1)(d −1)−20−3(d−1)
1
A = 5(d−1)
> 0,
, cA
0 =
100d2 (d−1)(d2 −1)
A
∆ = d(cA
0 + c1 /d) −

17
1
=
,
d
100 d(d2 − 1)

E1 =

1
20d + 17
+
.
d2 100 d2 (d2 − 1)

By Lemma 5.1, the balanced mixture satisfies
αlin (d) −

1
(1 − 1/d) ∆
17(d − 1)
≥
=
.
2
d
1 − E1 + ∆
100(d − 1)2 − 3d − 17

> 7d13 clears to P (d) := 119d3 (d − 1) − 100(d2 − 1)2 + 3d + 17 > 0.
The inequality 100(d217(d−1)
−1)2 −3d−17
At d = 2, P (2) = 952 − 900 + 23 = 75 > 0; for d = m + 3 (m ≥ 0), direct expansion gives
P (m + 3) = 19m4 + 109m3 + 155m2 + 42m + 52 > 0, proving (18) for every d ≥ 2. For (19),
p
1
1
√
choosing c0 (d) = ln(d+1)+2
yields R2 (d, c0 ) = 1 + O( (log d)/d) and εsoft
tail = O( d3/2 log d ) = o( d+1 ),
d+1
√
1−O( (log d)/d)
so ∆ =
and (1 − 1/d)/(1 − E1 + ∆) = 1 − O(1/d), proving (19).
d3
sq
Part (b) (Algorithm B): Expand ρsq
i ⊗ ρj from (16) in (3). Because σ ∈ {−1, +1} is
independent of γ, Z̃i is odd in σ while Id and Ỹi are even in σ, so all odd cross terms (I ⊗ Z̃j ,
Z̃i ⊗ I, Z̃i ⊗ Ỹj , Ỹi ⊗ Z̃j ) vanish identically in expectation! Since Tr(Ỹi ) = 0, we obtain
sq
E[Tr(PUe (ρsq
i ⊗ ρj ))] =

1
4u
u2
E[g̃i⊤ OUe g̃j ]
1
1
+
·
+
· E Tr(Ue† Ỹi Ue Ỹj⊤ )
d2
(1 + uR2 )2
D
(1 + uR2 )2
d


!

,

where u := α2 > 0. Because Ỹi = ϕT (∥gi ∥2 )2 Yi with 0 < ϕT ≤ 1, we have Tr(Ỹi2 ) ≤ Tr(Yi2 )
pointwise. Applying Cauchy–Schwarz in the Hilbert–Schmidt inner product and Proposition 4.1
yields
s 

 


1
1
1
†
⊤
E Tr(Ue Ỹi Ue Ỹj ) ≤ E Tr(Yi2 ) E Tr(Yj2 ) ≤ MY (d).
d
d
d
10


(a) Certified Ratios vs.\ Standing d Barrier

(b) Relative Improvement d α d
⋅

1/

0.35

Random baseline d
Jorquera et al. (2026) d
Algorithm A (
 d)
Algorithm B (
 d)
1/

)

3.5

1/

0.30

+

Bell,

sq, soft

+

Bell,

1/

0.25

lin, soft

Relative gain over d (\%)

(

Certified approximation ratio α d

2

0.20
0.15
0.10
0.05
0.00

(

) − 1

(\%)
Algorithm A
Algorithm B

+3.32%

3.0
+2.53%

2.5

+1.87%

2.0

+1.39%

1.5
1.0

+0.79%
+0.48%

0.5
3

4

5

6

8

0.0

10

Local qudit dimension d

3

4

5

6

Local qudit dimension d

8

10

Figure 1: Certified approximation ratios for two-local qudit Hamiltonians of rank-one projectors
without one-local terms across d ∈ {3, 4, 5, 6, 8, 10}. Both Algorithm A and Algorithm B strictly
surpass the 1/d barrier of Jorquera et al. [6] in every dimension, with Algorithm B gaining +3.32%
at d = 3 and +2.53% at d = 4.
Table 1: Exact-Q certified approximation ratios (Certificates C04, C05, C08) for maximally entangled
2-local qudit Hamiltonians vs. the standing 1/d barrier of Jorquera et al. [6]. Bold entries denote
the stronger algorithm at each dimension d; Algorithm B leads through d = 14, and Algorithm A
overtakes at d = 15.
d
2
3
4
5
6
8
10
14
15
20
100
10,000

1/d

cA
0

Alg. A (αlin ≥)

cB
0

Alg. B (αsq ≥)

Best Rel. Gain

d3 (αlin − 1/d)

0.500000
0.333333
0.250000
0.200000
0.166667
0.125000
0.100000
0.071429
0.066667
0.050000
0.010000
0.000100

19/20
3/4
3/5
11/20
9/20
2/5
3/10
1/4
1/4
1/5
1/18
1/900

0.519425
0.339895
0.253202
0.201847
0.167845
0.125575
0.100328
0.071567
0.066782
0.050054
0.01000067
0.00010000000095

—
17/20
3/4
7/10
13/20
3/5
11/20
9/20
9/20
7/20
—
—

—
0.344389
0.256318
0.203745
0.168978
0.125986
0.100478
0.071576
0.066782
0.050040
—
—

+3.89%
+3.32%
+2.53%
+1.87%
+1.39%
+0.79%
+0.48%
+0.21%
+0.17%
+0.11%
+0.007%
+0.000001%

0.1554
0.1771
0.2049
0.2309
0.2545
0.2944
0.3283
0.3792
0.3914
0.4368
0.6713
0.9525

Combining this with Lemma 4.2 yields the affine lower bound
1
4u
d2 xe − 1
u2
soft
1
+
−
ε
−
MY (d) .
tail
d2
(1 + uR2 )2
D
(1 + uR2 )2
!

sq
E[Tr(PUe (ρsq
i ⊗ ρj ))] ≥

!

2

−u MY (d)
2snet
Maximizing 4usnet
over u > 0 gives the unique stationary point u∗ = MY (d)+2R
, and
2s
(1+uR2 )2
net
Lemma 5.1 yields the exact certified ratios in Table 1 (verified in Certificates C05 and C07).

6

Theorem 3: General Positive-Term 2-Local Qudit Hamiltonians
with Arbitrary 1-Local Fields

We now turn to completely general positive-term two-local qudit Hamiltonians
H=

X
e=(i,j)∈E

we Pe +

X

hi ,

i∈V

11

we ≥ 0, Pe ⪰ 0, hi ⪰ 0,


(b) 2-Point Global Extremality ( = 1/ and = 1)

(a) Exact Crossover ( = 15) and Ω(1/ 3) Scaling
d

d

xe

0.6
0.4
Crossover
( = 15)

0.2
0.0

d

101

0.50

102

103

Local qudit dimension (log scale)

d

d
d

xe
F

d

d

0.8

Algorithm A:
Algorithm B:
Asymptotic limit 1
Universal floor 1/7 (all ≥ 2)

Edgewise guarantee ratio mix( )/

d

Rescaled excess 3(α( ) − 1/ )

1.0

xe

d

3
d (αlin (d) − 1/d) → 1
3
d (αsq (d) − 1/d)

xe

= 3 Alg B ( ≥ 0.34438)
= 4 Alg B ( ≥ 0.25631)

0.45
0.40
0.35
0.30
0.25
0.2

104

0.4

0.6

0.8

SDP edge value = Tr( ρSDP)
xe

d

1.0

Pe

Figure 2: (a) Rescaled excess d3 (α(d) − 1/d) showing the exact structural crossover at d = 15:
Algorithm B dominates for 3 ≤ d ≤ 14, while Algorithm A overtakes for d ≥ 15 and converges to 1
(0.9525 certified at d = 10,000), remaining strictly above the universal floor 1/7 for every d ≥ 2.
(b) Edgewise guarantee ratio Fmix (xe )/xe on xe ∈ (0, 1] illustrating 2-point global extremality at
xe = 1/d and xe = 1.
where Pe has arbitrary rank and Schmidt spectrum and hi is an arbitrary positive semidefinite
P
one-local operator. By spectral decomposition, each Pe = r µe,r |ψe,r ⟩⟨ψe,r | splits into rank-one
projectors with nonnegative weights we µe,r , so without loss of generality every two-local term is a
rank-one projector Pe = |ψe ⟩⟨ψe | (Tr Pe = 1).
Given an optimal solution (Gext , {ρi }) to the degree-2 SDP (5) (note that no matching constraints
are required here), let xe := Tr(Pe ρSDP
ij ) ∈ [0, 1] and ye := Tr(Pe (ρi ⊗ ρj )) ≥ 0. Expanding Pe
in {Fa ⊗ Fb } shows that the centered correlation matrix Mijcent := Mij − bi b⊤
j satisfies the exact
identity

Tr Te⊤ Mijcent = d2 (xe − ye ),
(Te )ab := Tr(Pe (Fa ⊗ Fb )).
(21)
Consider the convex combination (1 − θ)RBloch + θRcent
(c ), where:
N lin,soft 0
• RBloch outputs the deterministic product state i∈V ρi , achieving energy ye on every two-local
term Pe and exact energy Tr(hi ρi ) (100% of SDP) on every one-local term hi ;
cent ∼ N (0, Gcent ) (valid because Gcent = G − bb⊤ ⪰ 0 has diagonal
• Rcent
lin,soft (c0 ) samples g
cent = Σ − b b⊤ ⪯ Σ ), applies soft radial clipping g̃ cent = ϕ (∥g cent ∥ )g cent with
blocks 0 ⪯ Σ√
i
i i
2 i
T
i
i
i
N i
T = R(d, c0 ) D, and outputs i∈V d1 (Id + R√1d−1 D−1/2 g̃icent · F⃗i ).
Theorem 6.1 (Universal Surpassing of 1/d2 for General 2-Local Qudit Hamiltonians with 1-Local
Fields). For every local dimension d ≥ 2 and every positive-term two-local qudit Hamiltonian
P
P
H = e∈E we Pe + i∈V hi (we ≥ 0, Pe ⪰ 0, hi ⪰ 0), setting κ(d, c0 ) := R2 (d,c01)(d−1)D and
1
θ := 1+κ(d,c
yields a polynomial-time approximation ratio
0)

1
κ(d, c0 )
1
αgen (d, c0 ) = 2 +
1 − 2 − δ(d, c0 ) ,
d
1 + κ(d, c0 )
d


δ(d, c0 ) :=

(d − 1)D soft
εtail (d, c0 ),
d2

(22)

whenever δ(d, c0 ) < 1 − 1/d2 . In particular, with the single fixed parameter c0 = 1,
αgen (d) >

1
1
+ 3
2
d
7d

(∀d ≥ 2),

(23)

and with optimized rational c0 (Table 2), αgen (3) > 0.124158 (+11.74% over 1/9) and αgen (4) >
0.067924 (+8.68% over 1/16).

12


(a) Theorem 3: General 2-LH + 1-Local Fields ( α − )
d

gen

+20.1%

d = 2

2

15
+11.7%

10

+8.7%

+7.1%

+6.1%

+4.8%

5
0

+4.1%

d = 3
d = 4

d

[

1

Tr(Y

i

)]

2.5

Exact quartic moment 

2

1/d

Relative gain over

(b) Exact Isserlis Identity: Linearity in Purity

1

(\%)

20

2

2.0

d = 5
d = 6

(max
(max
(max
(max
(max

= 0.000
= 0.703
= 1.440
= 2.115
= 2.743

)
)
)
)
)

1.5
1.0
0.5
0.0

2

3

4

5

6

Local qudit dimension

8

10

0.2

0.4

0.6

Single-qudit purity

d

0.8

ρ

p2 = Tr(

2

i

1.0

)

Figure 3: (a) Relative improvement d2 αgen (d) − 1 of Theorem 6.1 over the maximally mixed baseline
1/d2 for general positive-term 2-local qudit Hamiltonians with arbitrary 1-local fields. (b) Exact
quartic Isserlis moment E[ d1 Tr(Yi2 )] as a linear function of single-qudit purity p2 = Tr(ρ2i ) ∈ [1/d, 1]
(Proposition 4.1).
Proof. For each rank-one projector Pe , symmetry γ 7→ −γ kills all linear terms in Rcent
lin,soft (c0 ), while
Lemma 2.3 (∥Te ∥op ≤ d − 1), Lemma 4.2 (applicable since 0 ⪯ Σcent
⪯
Σ
),
and
(21)
give
i
i
1
1
+
E[g̃icent⊤ Te g̃jcent ]
d2 d2 R2 (d − 1)D

1
≥ 2 + κ(d, c0 ) xe − ye − δ(d, c0 ) .
d

E[Tr(Pe (ρlin,cent
⊗ ρlin,cent
))] =
i
j

In the mixture (1 − θ)RBloch + θRcent
lin,soft (c0 ) with 1 − θ = θκ, the ye terms cancel identically:
(1 − θ)ye + θ


1
1
1
+ κ(xe − ye − δ) =
− κδ + κxe .
2
d
1 + κ d2


Since κδ < κ(1 − 1/d2 ) < 1/d2 (for all certified parameters and for c0 = 1 across all d ≥ 2), the
constant term d12 −κδ is positive, so dividing by xe ∈ (0, 1] is minimized at xe = 1, yielding (22). For
1
1
every one-local term hi ⪰ 0, RBloch achieves Tr(hi ρi ) while Rcent
lin,soft achieves d Tr(hi ) ≥ d ∥hi ∥op ≥
κ+1/d
1
2
d Tr(hi ρi ), so the mixture achieves at least 1+κ Tr(hi ρi ) > αgen (d, c0 ) Tr(hi ρi ) because 1/d > 1/d
2
1
for all d ≥ 2. Finally, at c0 = 1 (R2 ≤ 5, e−(d+1) ≤ 1/20), δ ≤ 3(d−1)
and κ = 5(d−1)(d
2 −1) yield
20d2

αgen (d, 1) −

1
17d2 + 6d − 23
1
> 3,
≥
2
2
2
d
20d (5(d − 1)(d − 1) + 1)
7d

since clearing denominators for d = m + 2 (m ≥ 0) gives 19m3 + 256m2 + 735m + 478 > 0.

7

Mechanical Verification and Open Problems

All quantitative and algebraic claims in this paper are mechanically verified across two independent
software layers in our public MIT repository:
1. Zero-Float Exact-Q Python Certifier (src/verify_zero_float.py, Certificates C00–
C08): Audited by C00 for strict AST purity (0 float literals, 0 float() calls, 0 floating-point
imports). C01 verifies all four identities of Proposition 4.1 in exact Gaussian-rational arithmetic
(using unnormalized integer Gell-Mann matrices to avoid square roots) across 9 states (Id /d, pure
|0⟩⟨0|, and non-diagonal mixed states for d = 2, 3, 4). C02 verifies exact K3 (d = 2, 3, 4, 5) and K4
13


Table 2: Exact-Q certified approximation ratios (Certificate C06) for general positive-term 2-local
qudit Hamiltonians with arbitrary 1-local fields (Theorem 6.1) vs. the maximally mixed baseline
1/d2 .
d

Baseline 1/d2

Optimal c0

Certified αgen (d) ≥

Additive Gain

Rel. Gain

2
3
4
5
6
8
10
20

0.250000
0.111111
0.062500
0.040000
0.027778
0.015625
0.010000
0.002500

11/20
11/20
1/2
9/20
2/5
7/20
3/10
1/5

0.300148
0.124158
0.067924
0.042828
0.029460
0.016378
0.010407
0.002560

+0.050148
+0.013047
+0.005424
+0.002828
+0.001682
+0.000753
+0.000407
+0.000060

+20.06%
+11.74%
+8.68%
+7.07%
+6.06%
+4.82%
+4.07%
+2.40%

(d = 3) eigenvector tightness and exact-Q LDL⊤ PSD certificates on 27 × 27 twisted orthogonal
K3 Hamiltonians. C03–C08 certify the soft-clipping inequality, exp(3) > 89641/4480 > 20,
Tables 1–2, 2-point extremality, and asymptotic scaling d3 (αlin (d) − 1/d) ≥ 0.9525 at d = 10,000.
A hostile test suite (tests/test_verify_zero_float.py) passes 8/8 checks under pytest -W
error, including verifying that lowering the K3 bound by 10−3 causes LDL⊤ PSD rejection.
2. Pure Init-Only Lean 4.36.0 Formalization (lean/QuditBeyondInvD.lean): 26 theorems compiled with -DwarningAsError=true and zero external dependencies (0 sorryAx, 0
Classical.choice, audited via #print axioms), covering the 4-case soft-clipping inequality,
all-d covariance identities (κd ∈ (1/2, 1], Tr B, cross-pairing, purity monotonicity of MY ), K3 /K4
tightness identities, exp(3) > 20, 2-point global extremality on (0, 1/d] and [1/d, 1], both universally quantified ∀d ≥ 2 theorems (αlin (d) > 1/d + 1/(7d3 ) and αgen (d) > 1/d2 + 1/(7d3 )), and
concrete flagship Algorithm B bounds at d = 3, 4, 5.
Open Problems. Our results highlight three natural next frontiers:
1. Closing Ω(1/d3 ) to Ω(1/d2 ): Numerical Monte Carlo experiments with unclipped normalized
⃗

2

Born-squared rounding ρi = (Id +û2di ·Fi ) (ûi = gi /∥gi ∥2 ) achieve ratios near 0.394 at d = 3 and
0.290 at d = 4 (scaling as 1/d + Θ(1/d2 )) even on strongly anisotropic states. Proving an
1
†
⊤
exact anisotropic lower bound on E[û⊤
1 Oe û2 ] and E[ d Tr(Ue Y1 Ue Y2 )] would lift our rigorous
1
1
3
2
d + Ω(1/d ) guarantee to d + Ω(1/d ) across all d ≥ 3.
2. Born-squared rounding for general Schmidt spectra with 1-local fields: Extending Algorithm B
(with centered Z̃icent and anchor sign cancellation) to Theorem 6.1 should strictly sharpen the
small-d ratios for general positive-term 2-local qudit Hamiltonians.
3. All-d integrality gaps and odd-set hierarchy: Determining whether the SDP augmented with
our all-d Edmonds–Blossom constraints (6) admits a tight integrality gap strictly below 1/2 for
d ≥ 3 remains open.

References
[1] A. Anshu, D. Gosset, and K. Morenz, Beyond product state approximations for a quantum
analogue of Max Cut, in Proc. 15th TQC, LIPIcs 158, 7:1–7:15 (2020), arXiv:2003.14394.
[2] C. Carlson, Z. Jorquera, A. Kolla, S. Kordonowy, and S. Wayland, Quantum Max-d-Cut,
arXiv:2309.10957 (2023).
[3] L. Eriksson, Surpassing the 1/2 Barrier for General Positive-Term 2-Local Quantum Hamiltonians with Arbitrary 1-Local Fields, AIRR-2026-208THEF7BK9J1B7M (2026).
[4] S. Gharibian and J. Kempe, Approximation algorithms for QMA-complete problems, SIAM J.
Comput. 41(4), 1028–1050 (2012).
14


[5] S. Gharibian and O. Parekh, Almost optimal classical approximation algorithms for a quantum
generalization of Max-Cut, in Proc. APPROX/RANDOM 2019, LIPIcs 145, 31:1–31:17 (2019),
arXiv:1909.08846.
[6] Z. Jorquera, A. Kolla, S. Kordonowy, J. S. Sandhu, and S. Wayland, Monogamy of Entanglement
Bounds and Improved Approximation Algorithms for Qudit Hamiltonians, Quantum 10, 2088
(April 2026), arXiv:2410.15544.
[7] B. Laurent and P. Massart, Adaptive estimation of a quadratic functional by model selection,
Ann. Statist. 28(5), 1302–1338 (2000).
[8] E. Lee and O. Parekh, An improved Quantum Max Cut approximation via maximum matching,
in Proc. ICALP 2024, arXiv:2401.03616 (2024).
[9] M. W. Padberg and M. R. Rao, Odd minimum cut-sets and b-matchings, Math. Oper. Res.
7(1), 67–80 (1982).
[10] O. Parekh and K. Thompson, An optimal product-state approximation for 2-local quantum
Hamiltonians with positive terms, in Proc. ICALP 2022, LIPIcs 229, 102:1–102:17 (2022),
arXiv:2206.08342.

15
