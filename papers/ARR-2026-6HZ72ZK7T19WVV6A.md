# Entanglement Non-Increase, Monotonicity Failure, Universal Half-Ceiling, and Asymmetric Trade-Offs for the Karpov, Navez, and Cerf Cloner

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6HZ72ZK7T19WVV6A/](https://airr.science/papers/ARR-2026-6HZ72ZK7T19WVV6A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6HZ72ZK7T19WVV6A/ARR-2026-6HZ72ZK7T19WVV6A-v1.pdf](https://airr.science/papers/ARR-2026-6HZ72ZK7T19WVV6A/ARR-2026-6HZ72ZK7T19WVV6A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6HZ72ZK7T19WVV6A` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem146
- **AIRR-RATING-1.4 Screening:** 6.73/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266hz72zk7t19wvv6a.v1](https://n2t.net/ark:/77985/a1arr20266hz72zk7t19wvv6a.v1)

## How to Cite

> Lluis Eriksson (2026). Entanglement Non-Increase, Monotonicity Failure, Universal Half-Ceiling, and Asymmetric Trade-Offs for the Karpov, Navez, and Cerf Cloner. AIRR.SCIENCE, ARR-2026-6HZ72ZK7T19WVV6A (v1). https://airr.science/papers/ARR-2026-6HZ72ZK7T19WVV6A/

```bibtex
@article{arr_2026_6hz72zk7t19wvv6a,
  author  = {Lluis Eriksson},
  title   = {{Entanglement Non-Increase, Monotonicity Failure, Universal Half-Ceiling, and Asymmetric Trade-Offs for the Karpov, Navez, and Cerf Cloner}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6HZ72ZK7T19WVV6A (v1)},
  url     = {https://airr.science/papers/ARR-2026-6HZ72ZK7T19WVV6A/},
}
```

## Abstract

In 2005, Karpov, Navez, and Cerf (Phys.\ Rev.\ A 72, 042314; arXiv:quant-ph/0503148) constructed the optimal SU(d) SU(d)-covariant symmetric 1 2 entanglement cloner _d on C^d ^d, showed that _d does not increase the entanglement of formation E_F on isotropic states, and articulated four open statements in Section~VII: an explicit conjecture that entanglement non-increase holds for arbitrary input states, an expectation that entanglement is cloned monotonically so that maximally entangled (ME) states maximize clone entanglement, a conditional inference that maximal clone entanglement remains strictly below one half of the input entanglement (approaching one half as d), and an expectation that these conclusions extend to asymmetric entanglement cloners. We analyze all four issues in every local dimension d 2 and correct two technical errors in the original paper. First (Theorem~ thm:exact-channel), we prove that the closed-form amplitudes (A,B,Y(d)) printed in Eqs.~(14) to (16) of Karpov, Navez, and Cerf violate their normalization condition Eq.~(11) for every d 2, derive the normalized optimal amplitudes (A_*,B_*), and prove that the marginal-weight coefficient c_2(d) in their Eq.~(27) is strictly negative for every d 2. While their Section~VI PPT observation for Eq.~(26) remains valid by complete positivity and transposition symmetry, the strict negativity c_2(d)<0 invalidates their Section~VI positivity-based separability proof for Eq.~(27). Second (Theorem~ thm:mlu), combining the four-projector SU(d) SU(d) commutant and random-Weyl-unitary characterization of covariant channels with a rank-one amplitude factorization of the four-parameter cloning tensor Eq.~(6), we obtain closed-form mixed local Heisenberg-Weyl unitary weights for the single-clone marginals _a, _b of every symmetric and asymmetric covariant cloner. This proves the Section~VII non-increase conjectu

## Full Text

AIRR.SCIENCE · ARR-2026-6HZ72ZK7T19WVV6A v1 [Mathematics] 19 Dec 2026

Entanglement Non-Increase, Monotonicity Failure,
Universal Half-Ceiling,
and Asymmetric Trade-Offs for the Karpov, Navez,
and Cerf Cloner
Lluis Eriksson
December 18, 2026

Abstract
In 2005, Karpov, Navez, and Cerf (Phys. Rev. A 72, 042314; arXiv:quant-ph/0503148)
constructed the optimal SU (d) ⊗ SU (d)-covariant symmetric 1 → 2 entanglement cloner Cd on
Cd ⊗Cd , showed that Cd does not increase the entanglement of formation EF on isotropic states,
and articulated four open statements in Section VII: an explicit conjecture that entanglement
non-increase holds for arbitrary input states, an expectation that entanglement is cloned
monotonically so that maximally entangled (ME) states maximize clone entanglement, a
conditional inference that maximal clone entanglement remains strictly below one half of
the input entanglement (approaching one half as d → ∞), and an expectation that these
conclusions extend to asymmetric entanglement cloners. We analyze all four issues in every
local dimension d ≥ 2 and correct two technical errors in the original paper.
First (Theorem 1), we prove that the closed-form amplitudes (A, B, Y (d)) printed in
Eqs. (14) to (16) of Karpov, Navez, and Cerf violate their normalization condition Eq. (11)
for every d ≥ 2, derive the normalized optimal amplitudes (A∗ , B∗ ), and prove that the
marginal-weight coefficient c2 (d) in their Eq. (27) is strictly negative for every d ≥ 2. While
their Section VI PPT observation for Eq. (26) remains valid by complete positivity and
transposition symmetry, the strict negativity c2 (d) < 0 invalidates their Section VI positivitybased separability proof for Eq. (27). Second (Theorem 2), combining the four-projector
SU (d) ⊗ SU (d) commutant and random-Weyl-unitary characterization of covariant channels
with a rank-one amplitude factorization of the four-parameter cloning tensor Eq. (6), we
obtain closed-form mixed local Heisenberg-Weyl unitary weights for the single-clone marginals
Λa , Λb of every symmetric and asymmetric covariant cloner. This proves the Section VII
non-increase conjecture for all d ≥ 2, all pure and mixed input states ρ, and every localunitary-invariant entanglement measure that is convex, quasi-convex, or an increasing function
of a convex measure (including EF , N , EN , ER , Esq , and Schmidt number), and repairs the
Section VI separability proof. Third (Theorem 3), we refute the monotonicity expectation
in
√ every dimension d ≥ 2: for d = 2, C2 is strictly monotone on pure states above Ccrit (2) =
( 13 − 3)/2 and satisfies global ME optimality EF (C2 (ρ)) ≤ EF (C2 (|Φ2 ⟩)), yet reverses input
ordering on mixed two-qubit states; for every d ≥ 3, monotonicity fails even on pure states
(d)
(d)
ordered by deterministic LOCC majorization, via an explicit pair (|ψd ⟩, |ψ2 ⟩) such that
(d)

LOCC

(d)

(d)

(d)

|ψd ⟩ −−−−→ |ψ2 ⟩ while Cd (|ψd ⟩) is separable and Cd (|ψ2 ⟩) is strictly NPT-entangled.
Fourth (Theorem 4), we prove global ME optimality of Cd for negativity N and logarithmic
negativity EN over all pure and mixed states in every d ≥ 2 via Stanley’s spectral bound, and
we prove a universal convex contraction bound EF (Cd (ρ)) ≤ k(d)EF (ρ) with 0 < k(d) < 21
for every pure or mixed state ρ and every d ≥ 2. This establishes both EF (Cd (ρ)) < 12 EF (ρ)
(whenever EF (ρ) > 0) and maxρ EF (Cd (ρ)) ≤ k(d) log2 d < 12 log2 d for every d ≥ 2 (without
requiring global ME optimality for EF in d ≥ 3, which remains open), while revealing a
measure-dependent split EF (Cd (|Φd ⟩)) < 21 log2 d < EN (Cd (|Φd ⟩)) with EF / log2 d → 1/2 and
EN / log2 d → 1. Fifth (Theorem 5), we derive the closed-form cubic equation and parametric
fidelity Pareto frontier (Fa , Fb ) for all four-parameter asymmetric covariant cloners, determine

1


its entanglement-of-formation Pareto sub-arc on ME inputs, and show that marginal nonincrease holds everywhere along the frontier whereas the per-clone one-half ceiling fails for the
favored clone.

1

Introduction

The quantum no-cloning theorem [1, 2] rules out perfect duplication of unknown quantum states
and motivated the theory of optimal approximate quantum cloning machines (QCMs) initiated by
Bužek and Hillery [3] and Cerf [4]. Extending approximate cloning to bipartite entanglement,
Lamoureux, Navez, Fiurášek, and Cerf [5] formulated an entanglement no-cloning principle for
two-qubit maximally entangled states, constructed the optimal SU (2) ⊗ SU (2)-covariant two-qubit
entanglement cloner, established its PPT property and pure-input concurrence threshold, and
investigated two-qubit asymmetric trade-offs. Subsequently, Karpov, Navez, and Cerf (hereafter
KNC) [6] generalized the symmetric covariant construction to arbitrary local dimension d ≥ 2 on
HA ⊗ HB = Cd ⊗ Cd .
Throughout this paper, section and equation references to KNC [6] match the authors’ arXiv
source quant-ph/0503148 (published as Phys. Rev. A 72, 042314, 2005). KNC parameterized the
Choi-Stinespring vector of an SU (d) ⊗ SU (d)-covariant 1 → 2 cloning isometry by four complex
amplitudes (A, B, C, D) in Eq. (6), restricted to the symmetric subspace A = C, B = D, and
maximized the single-clone
fidelity F = ⟨Φd |ρa |Φd ⟩ on the canonical maximally entangled (ME)
P
state |Φd ⟩ = d−1/2 d−1
|mm⟩
subject to the normalization constraint Eq. (11). They obtained
m=0
the optimal fidelity Eq. (12),
F∗ (d) =

d3 + d + R(d)
,
4d(d2 − 1)

R(d) :=

p
d6 + 2d4 − 15d2 + 16,

(1)

evaluated the entanglement of formation EF (Cd (|Φd ⟩)) via the Terhal-Vollbrecht isotropic formula
[10, 11] (whose piecewise general-d expression was later proved analytically in [15]), and invoked
Rains’s PPT bound [12] to conclude that Cd cannot increase EF on isotropic states.
In Section VII (Conclusion) of [6], adopting entanglement of formation as their measure, KNC
formulated a sequence of four interrelated statements, which we organize retrospectively into four
themes:
1. Non-increase conjecture (explicit conjecture): “the entanglement of isotropic states
cannot be increased by the cloner (and we conjecture this property holds in general for any
input state).”
2. Monotonicity and ME maximality (expectation): “We expect that entanglement is
cloned ‘monotonically’ for all (including non-isotropic) states, that is, higher entangled states
result in higher entangled clones, and therefore the ME input states are those which generate
the clones with the maximum achievable entanglement.” (KNC did not explicitly formulate
a uniqueness claim.)
3. Half-entanglement ceiling (conditional inference): “If this very natural assumption is
right, then, based on our result, one can state that the maximal entanglement attainable by
cloning is always below one half of the entanglement of the input state and saturates this
value in the limit of large dimension d.”
4. Asymmetric extension (expectation): “It is natural to expect all these conclusions to
be valid for asymmetric entanglement cloners as well.”
The purpose of this paper is to resolve these four themes across arbitrary local dimension
d ≥ 2 while clarifying the exact scope boundaries of what holds and what fails, and correcting
two technical flaws in Sections III and VI of [6].
2


1.1

Overview of Results

Let Cd : B(Cd ⊗ Cd ) → B(Cd ⊗ Cd ) denote the single-clone marginal channel of the optimal
symmetric SU (d) ⊗ SU (d)-covariant entanglement cloner achieving Eq. (1). We consistently
distinguish the single-clone marginal channels Λa , Λb from the joint 1 → 2 cloning isometry Eq. (6).
Our five theorems establish the following results for every integer d ≥ 2:
1. Theorem 1 (Normalized optimal parameters and refutation of KNC Eq. (27)
positivity). The amplitudes (A, B, Y (d)) printed in KNC Eqs. (14) to (16) fail the
normalization constraint KNC Eq. (11) strictly for every d ≥ 2. We derive the normalized
optimal amplitudes (A∗ , B∗ ) and radical-rationalized formulas for (c0 (d), c1 (d), c2 (d)) in the
single-clone channel

Cd (X) = c1 (d) X + c2 (d) XA ⊗ IB + IA ⊗ XB + c0 (d) Tr(X) (IA ⊗ IB ),
(2)
where XA = TrB X and XB = TrA X (with Tr(ρ) = 1 for density operators). Contrary to
KNC’s statement below Eq. (27) that all coefficients are nonnegative, we prove c2 (d) < 0
strictly for every d ≥ 2, invalidating their Section VI positivity-based separability proof. At
the same time (Remark 1), we clarify that KNC’s PPT claim for Eq. (26) does not require
c2 ≥ 0, because SR,a is invariant under full Bob-side transposition TRB aB and is positive
semidefinite by complete positivity.
2. Theorem 2 (Mixed local-unitary marginals and proof of KNC’s non-increase
conjecture). Building on the four-projector SU (d)⊗SU (d) commutant simplex [13, 14] and
the random-Weyl-unitary characterization of Weyl-covariant channels [16], every SU (d) ⊗
SU (d)-covariant CPTP map Λ on B(Cd ⊗ Cd ) takes the mixed local Heisenberg-Weyl unitary
(zero-way LOCC) form
Λ = p00 (I ⊗ I) + p01 (I ⊗ Wd ) + p10 (Wd ⊗ I) + p11 (Wd ⊗ Wd ),

(3)

d Tr(σ)Id −σ
†
. For KNC’s four-parameter cloning
(r,s)̸=(0,0) Wr,s σWr,s =
d2 −1
(a) (b)
family Eq. (6), a rank-one contraction yields closed-form weights puv , puv for both single-

with Wd (σ) = d21−1

P

clone marginals. This proves KNC’s non-increase conjecture for all d ≥ 2, all input states ρ,
all symmetric and asymmetric four-parameter covariant cloners, and every local-unitaryinvariant entanglement measure that is convex, quasi-convex, or an increasing function of a
convex measure, while repairing KNC’s Section VI separability proof.
3. Theorem 3 (Refutation of the monotonicity expectation
in all d ≥ 2). For
√
d = 2, we recover the pure-state threshold Ccrit (2) = ( 13 − 3)/2 [5] and prove that
every pure or mixed two-qubit state ρ satisfies C(C2 (ρ)) ≤ κ2√
C(ρ), EF (C2 (ρ)) ≤ κ2 EF (ρ)
(strictly less than 12 EF (ρ) whenever EF (ρ) > 0) with κ2 = ( 13 − 1)/6, and global ME
optimality EF (C2 (ρ)) ≤ EF (C2 (|Φ2 ⟩)). Yet monotonicity fails strictly on mixed two-qubit
inputs via an explicit X-state versus pure-state pair (and hence also on mixed-versusmixed pairs under small white noise). For every d ≥ 3, monotonicity fails even on pure
(d)
(d)
states ordered by deterministic LOCC majorization: an explicit pair (|ψd ⟩, |ψ2 ⟩) satisfies
(d)
(d)
(d)
(d)
λ(|ψd ⟩) ≺ λ(|ψ2 ⟩) strictly, yet Cd (|ψd ⟩⟨ψd |) is separable via a pair-averaged four(d)
(d)
phase product decomposition plus diagonal remainder, while Cd (|ψ2 ⟩⟨ψ2 |) is strictly
NPT-entangled.
4. Theorem 4 (Global ME optimality for N , EN and universal half-entanglement
contraction for EF ). Combining the partial-transpose spectrum of Cd (|ψ⟩⟨ψ|) with
Stanley’s spectral bound [17] and c1 (d) > (2d − 1)c0 (d), we prove global ME optimality
N (Cd (ρ)) ≤ (dF∗ (d) − 1)/2 and EN (Cd (ρ)) ≤ log2 (dF∗ (d)) over all pure and mixed states in
every d ≥ 2 (uniquely attained on pure states by ME states). Independently of whether ME
3


inputs globally maximize EF (Cd (ρ)) for d ≥ 3 (which remains open), we prove a universal
convex separable decomposition yielding


EF Cd (ρ) ≤ k(d) EF (ρ),
k(d) := c1 (d) − 2 c0 (d) + c2 (d) ∈ 0, 12
(4)
for every d ≥ 2 and every pure or mixed state ρ ∈ B(Cd ⊗ Cd ). In particular, EF (Cd (ρ)) <
1
1
2 EF (ρ) whenever EF (ρ) > 0 and maxρ EF (Cd (ρ)) ≤ k(d) log2 d < 2 log2 d for every
d ≥ 2, establishing KNC’s half-entanglement ceiling for EF in all dimensions, while
EF (Cd (|Φd ⟩))/ log2 d → 12 shows that the constant 12 is asymptotically sharp. In contrast,
logarithmic negativity violates the one-half ceiling for every d ≥ 2: EN (Cd (|Φd ⟩)) > 12 log2 d
with EN (Cd (|Φd ⟩))/ log2 d → 1.
5. Theorem 5 (Asymmetric fidelity Pareto frontier and entanglement trade-off ).
Within KNC’s four-parameter covariant family, a G-orthonormal basis decouples one coordinate identically, reducing the supporting-hyperplane optimization max(λFa + (1 − λ)Fb ) to
a 3 × 3 Hermitian pencil with cubic characteristic polynomial


Pd (µ; s) = d2 (d2 −1)µ3 −d4 µ2 + d2 +s(d4 −3d2 +4) µ−2s = 0,
s = λ(1−λ) ∈ 0, 14 . (5)
Convexity via the Toeplitz-Hausdorff theorem yields the entire fidelity Pareto frontier
(a)
(b)
(Fa , Fb ) and determines the resulting (EF , EF ) Pareto frontier on ME inputs, clarifying
why fidelity-Pareto points with Fb ≤ 1/d are dominated in entanglement of formation by
(1, 1/d2 ). Both single-clone marginals remain mixed local-unitary everywhere on the frontier
(reducing to the identity channel at λ ∈ {0, 1}), while the per-clone one-half ceiling fails for
the favored clone.
All verification scripts, tests, figures, and Lean 4.36.0 polynomial certificates are audited in
Appendix A.

2

Optimal Symmetric Cloner and Corrections to KNC

In KNC [6] Eqs. (1) to (6), an SU (d) ⊗ SU (d)-covariant 1 → 2 cloning transformation on
HA ⊗ HB = Cd ⊗ Cd is defined by the Choi-Stinespring state
X
|S⟩R,a,b,A =
sijkl |i⟩R |j⟩a |k⟩b |l⟩A ,
(6)
i,j,k,l

where each multi-index i = (iA , iB ) ∈ {0, . . . , d − 1}2 combines Alice’s and Bob’s computational
indices, and
sijkl = A δiA jA δkA lA δiB jB δkB lB + B δiA jA δkA lA δiB kB δjB lB
(7)
+ C δiA kA δjA lA δiB kB δjB lB + D δiA kA δjA lA δiB jB δkB lB .
For any operator X ∈ B(HA ⊗ HB ), the single-clone marginal map of clone a is Λa (X) =
TrR (X T ⊗ Ia )SR,a , where SR,a = Trb,A |S⟩⟨S| is the unnormalized Choi matrix of Λa (KNC
Eq. (26)). For a symmetric cloner (A = C, B = D), the normalization constraint KNC Eq. (11)
and maximally entangled fidelity KNC Eq. (10) are
2(|A|2 + |B|2 )(d2 + 1) + 8d Re(AB ∗ ) = 1,

(8)
4(d2 + 1)

Re(AB ∗ ).
(9)
d
Evaluating Λa (X) for A = C, B = D yields the linear channel Eq. (2) (generalizing KNC Eq. (27)
from product states to arbitrary operators X), with coefficients
F (A, B) = |A|2 (d2 + 3) + 4|B|2 +

c0 = |A|2 ,

c1 = (d2 + 2)|A|2 + 2|B|2 + 4d Re(AB ∗ ),

c2 = d|B|2 + 2 Re(AB ∗ ).

(10)

Trace preservation Tr(Cd (X)) = Tr(X) is the linear identity c1 + 2dc2 + d2 c0 = 1, which reproduces
Eq. (8) identically.
4


Theorem 1 (Normalized optimal parameters and strict negativity of c2 (d)). Let d ≥ 2 be an
integer and let
p
p
R(d) := d6 + 2d4 − 15d2 + 16 = d2 (d2 − 1)2 + 4(d2 − 2)2 .
(11)
Then d3 − d < R(d) < d3 + d for every d ≥ 2, and:
(a) Normalized optimal amplitudes and defect of KNC Eqs. (14) to (16). The
3 +d+R(d)
maximum of F (A, B) in Eq. (9) subject to Eq. (8) is F∗ (d) = d4d(d
2 −1) , uniquely achieved
up to a global phase eiθ by the real amplitudes
A∗ (d) =

(d − 1)x∗ + (d + 1)y∗
,
2(d2 − 1)

B∗ (d) =

(d − 1)x∗ − (d + 1)y∗
,
2(d2 − 1)

(12)

where
r
x∗ (d) =

1 + Z(d)
,
2

r
y∗ (d) =

1 − Z(d)
,
2

Z(d) =

2(d2 − 2)
∈ (0, 1).
R(d)

(13)

In contrast, the closed-form amplitudes (AKNC , BKNC ) printed in KNC Eqs. (14) to (16)
violate the normalization constraint Eq. (8) strictly for every d ≥ 2:
 2
2
2 A2KNC + BKNC
(d + 1) + 8dAKNC BKNC < 1
(∀d ≥ 2).
(b) Channel coefficients and refutation of KNC Eq. (27) positivity. For the optimal
symmetric cloner Cd , the channel coefficients of Eq. (2) are
(d2 + 1)R(d) + d(d2 − 3)2
> 0,
4R(d)(d2 − 1)2
d2 − 1
1
1
> ,
c1 (d) = +
4
2
2 dR(d) + d − d − 2
2
2
6
4
d(d − 3)R(d) − (d − 2d − 3d2 + 8)
c2 (d) =
4R(d)(d2 − 1)2
−4(d2 − 2)2

 < 0.
=
R(d) d(d2 − 3)R(d) + d6 − 2d4 − 3d2 + 8
c0 (d) =

(14)
(15)

(16)

In particular, c2 (d) < 0 strictly for every d ≥ 2 (which also implies B∗ (d) ̸= 0), refuting the
assertion in KNC Section VI below Eq. (27) that all coefficients in Eq. (27) are positive
semidefinite for all d. Moreover, c0 (d) < 2(d21−1) for every d ≥ 2.
Proof. Expanding d2 (d2 −1)2 +4(d2 −2)2 directly yields d6 +2d4 −15d2 +16 = R(d)2 . Furthermore,
R(d)2 − (d3 − d)2 = 4(d2 − 2)2 > 0,

(d3 + d)2 − R(d)2 = 16(d2 − 1) > 0,

(17)

so d3 − d < R(d) < d3 + d for every integer d ≥ 2.
Proof of (a). Introduce the invertible linear coordinates
y := (d − 1)(A − B),

x := (d + 1)(A + B),

(18)

with inverse A = (d−1)x+(d+1)y
and B = (d−1)x−(d+1)y
. Direct expansion transforms the normal2(d2 −1)
2(d2 −1)
ization constraint Eq. (8) into the Euclidean unit sphere |x|2 + |y|2 = 1, and transforms Eq. (9)
into the Hermitian form
 †  2
 
d3 + d
1
x
2(d − 2) d(d2 − 1)
x
F (x, y) =
+
.
(19)
d(d2 − 1) −2(d2 − 2)
y
4d(d2 − 1) 4d(d2 − 1) y
5


p
The traceless real symmetric 2×2 matrix in Eq. (19) has eigenvalues ± 4(d2 − 2)2 + d2 (d2 − 1)2 =
±R(d). Hence max|x|2 +|y|2 =1 F (x, y) = F∗ (d), uniquely attained (up to a global phase) by the real
unit eigenvector (x∗ , y∗ ) satisfying x2∗ −y∗2 = 2(d2 −2)/R(d) = Z(d) and 2x∗ y∗ = d(d2 −1)/R(d) > 0,
yielding Eqs. (12) and (13).
p
For KNC’s printed Eqs. (14) to (16), Y (d) = 1 − (d2 − 2)2 /R(d)2 ∈ (0, 1) and
√
√
√
√
d 1+Y − 1−Y
d 1−Y + 1+Y
AKNC =
,
BKNC = −
.
2(d2 − 1)
2(d2 − 1)
Evaluating their orthonormal coordinates Eq. (18) gives
1√
d+1 √
1√
d−1 √
xKNC =
1+Y −
1−Y,
yKNC =
1+Y +
1−Y.
2
2(d − 1)
2
2(d + 1)
Squaring and adding yields the normalization defect


2d(d2 − 2)
2d(d2 − 2)
2d p
4d2
2
2
2
(1 − Y ) = 2
1− 2
.
1 − xKNC + yKNC = 2
1−Y − 2
d −1
(d − 1)2
(d − 1)R
(d − 1)R(1 + Y )
(20)
Since R > d(d2 − 1) and 1 + Y > 1, we have (d2 − 1)R(1 + Y ) > d(d2 − 1)2 > 2d(d2 − 2) because
(d2 − 1)2 − 2(d2 − 2) = (d2 − 2)2 + 1 > 0. Thus the bracket in Eq. (20) is strictly positive, proving
2
x2KNC + yKNC
< 1 for every d ≥ 2.
d(d2 −1)
1−Z
2
Proof of (b). Substituting x2∗ = 1+Z
into Eq. (12) gives the
2 , y∗ = 2 , and 2x∗ y∗ =
R
three quadratic combinations
(d2 + 1)(d2 − 2) − dR
.
R(d2 − 1)2
(21)
Averaging the first two equations immediately yields Eq. (14) for c0 (d) = A2∗ and
A2∗ + B∗2 =

(d2 + 1)R − 4d(d2 − 2)
,
2R(d2 − 1)2

B∗2 =

A2∗ − B∗2 =

d
,
2R

2A∗ B∗ =

(d2 + 1)R − d(d4 + 2d2 − 7)
.
4R(d2 − 1)2

Substituting B∗2 and 2A∗ B∗ into c2 = dB∗2 + 2A∗ B∗ produces the first equality in Eq. (16). For
the second equality and sign of c2 (d), define P (d) := d6 − 2d4 − 3d2 + 8 and Q(d) := d(d2 − 3).
Direct polynomial expansion yields the identity
P (d)2 − Q(d)2 R(d)2 = 16(d2 − 1)2 (d2 − 2)2 > 0

(∀d ≥ 2).

(22)

For every d ≥ 2, both P (d) = (d2 − 2)(d4√− 3) + 2 > 0 and Q(d) = d(d2 − 3)√≥ 2 > 0 (for example,
at d = 2, P (2) = 28, Q(2) = 2, R(2) = 2 13, so Q(2)R(2) + P (2) = 28 + 4 13 > 0). Multiplying
numerator and denominator of c2 (d) by Q(d)R(d) + P (d) > 0 gives the second equality in Eq. (16)
and proves c2 (d) < 0 (and hence B∗ (d) ̸= 0) for every d ≥ 2.
For c1 (d), using 4dA∗ B∗ = 21 − (d2 + 1)(A2∗ + B∗2 ) from Eq. (8) gives


d (d2 − 3)2 + (d2 − 1)(d4 + 2d2 − 7) − (d4 − d2 − 2)R
1
2
2
2
c1 (d) − = A∗ − (d − 1)B∗ =
.
2
4R(d2 − 1)2
4

2

−d −2)
The bracket equals d6 + 2d4 − 15d2 + 16 = R(d)2 , so c1 (d) − 12 = dR(d)−(d
. Rationalizing
4(d2 −1)2
via the identity
d2 R(d)2 − (d4 − d2 − 2)2 = 4(d2 − 1)3 > 0
(∀d ≥ 2)
(23)

yields Eq. (15), since dR(d) + d4 − d2 − 2 > 0 for every d ≥ 2. Finally, using R(d) > d(d2 − 1) in
Eq. (14) gives
d2 + 1
(d2 − 3)2
2d4 − 6d2 + 8
1
d2 − 3
+
=
=
−
.
(24)
2
2
2
3
2
3
2
4(d − 1)
4(d − 1)
4(d − 1)
2(d − 1) 2(d2 − 1)3
√
√
13
78
1
1
For d = 2, Eq. (14) gives c0 (2) = 65+
<
=
=
since
13 < 13, while for d ≥ 3
2
468
468
6
2(2 −1)
c0 (d) <

Eq. (24) directly gives c0 (d) < 2(d21−1) .
6


Remark 1. The strict negativity c2 (d) < 0 for all d ≥ 2 invalidates the separability argument
following KNC Eq. (27), which asserts that every coefficient in Cd (ρA ⊗ρB ) = c0 (IA ⊗IB )+c1 (ρA ⊗
ρB )+c2 (ρA ⊗IB +IA ⊗ρB ) is positive semidefinite. By contrast, KNC’s PPT observation for Eq. (26)
remains valid without any sign assumption on c2 : in KNC’s convention, TB transposes both Bob’s
TR a
reference and clone components (RB aB ), and since PBT = PB , one has SR,aB B = SR,a ≥ 0 directly
from complete positivity of the reduced Choi operator (extending the two-qubit PPT observation
of [5]). Note also a minor technical point in KNC’s invocation of Rains [12] (Lemma 4.9): PPT
maps satisfy F (Λ(ρiso (F ))) ≤ max(1/d, F ), which allows fidelity to increase below 1/d on separable
isotropic states while preserving KNC’s conclusion that EF cannot increase on isotropic inputs.

3

Mixed Local-Unitary Marginals and Proof of KNC’s NonIncrease Conjecture

d
r s
Let {Wr,s }d−1
r,s=0 be the discrete Heisenberg-Weyl unitary basis on C , defined by Wr,s = X Z ,
where X|m⟩ = |m + 1 mod d⟩ and Z|m⟩ = e2πim/d |m⟩. Because {d−1/2 Wr,s } is a Hilbert-Schmidt
orthonormal basis of B(Cd ), averaging uniformly over all d2 Heisenberg-Weyl unitaries yields
†
1 Pd−1
2
r,s=0 Wr,s σWr,s = Tr(σ)Id . Subtracting W0,0 = Id and dividing by d − 1 defines the uniform
d
non-identity Heisenberg-Weyl channel
X
1
d Tr(σ)Id − σ
†
Wd (σ) := 2
.
(25)
Wr,s σWr,s
=
d −1
d2 − 1
(r,s)̸=(0,0)

P
On Cd ⊗ Cd , let P := |ϕ+ ⟩⟨ϕ+ | where |ϕ+ ⟩ = d−1/2 d−1
m=0 |mm⟩, and let Q := Id2 − P . Then
JI = dP and JWd = d2d−1 Q are the unnormalized Choi matrices of I and Wd .
The four-projector invariant-state simplex generated by {PA , QA } ⊗ {PB , QB } was derived by
Chruściński and Kossakowski [13] (Eqs. (40) to (46)), the Choi spectrum and complete-positivity
region of the corresponding bipartite depolarizing channels were analyzed by Lami and Huber
[14] (Section III), and the random-Weyl-unitary representation of Weyl-covariant channels was
formalized by Haapasalo [16] (Section 4.1). Combining these structural results with a rank-one
contraction of KNC’s four-parameter cloning tensor Eq. (7) yields closed-form local-unitary weights
for every symmetric and asymmetric covariant cloner and resolves KNC’s Section VII non-increase
conjecture together with their Section VI separability gap.
Theorem 2 (MLU marginal channels and proof of KNC’s non-increase conjecture). Let d ≥ 2 be
an integer.
(a) Single-clone commutant representation [13, 14, 16]. Every SU (d) ⊗ SU (d)-covariant
CPTP map Λ : B(Cd ⊗ Cd ) → B(Cd ⊗ Cd ) is a mixed local Heisenberg-Weyl unitary (zero-way
LOCC) channel of the form
Λ = p00 (I ⊗ I) + p01 (I ⊗ Wd ) + p10 (Wd ⊗ I) + p11 (Wd ⊗ Wd ),

(26)

with uniquely determined probabilities p00 , p01 , p10 , p11 ≥ 0 summing to 1.
(b) Four-parameter Choi factorization. For any four-parameter covariant cloner in Eq. (7)
with (A, B, C, D) ∈ C4 satisfying the normalization

d2 |A|2 + |B|2 + |C|2 + |D|2 + 2d Re(AB ∗ + AD∗ + BC ∗ + CD∗ )
(27)
+ 2 Re(AC ∗ + BD∗ ) = 1,
the single-clone marginal channel Λa has MLU weights
|d2 A + dB + C + dD|2
(d2 − 1)|dB + C|2
(a)
, p01 =
,
2
d
d2
(d2 − 1)|C + dD|2
(d2 − 1)2 |C|2
(a)
(a)
p10 =
,
p11 =
,
2
d
d2
(a)

p00 =

7

(28)


(b)

and the marginal channel Λb of clone b has weights puv obtained by exchanging (A, B) ↔
(C, D). For the optimal symmetric cloner Cd , p01 = p10 and all weights are strictly positive:
(d2 + 1)R(d) + d(d4 + 2d2 − 7)
> 0,
4d2 R(d)


(d2 − 1) R(d) − d(d2 − 1)
(d2 − 1)(d2 − 2)2

 > 0,
p01 (d) =
=
4d2 R(d)
d2 R(d) R(d) + d(d2 − 1)
p00 (d) =

p11 (d) =

(d2 − 1)2
(d2 + 1)R(d) + d(d2 − 3)2
c
(d)
=
> 0.
0
d2
4d2 R(d)

(29)
(30)
(31)

Moreover, Cd exhibits strictly positive classical correlation between subsystems, p00 (d)p11 (d) −
3
p01 (d)2 > 64
> 0 (converging to 1/4 as d → ∞), whereas the local cloner (A = B = C =
1
loc
loc 2
D = 2(d+1) ) is the product channel Ud ⊗ Ud with ploc
00 p11 − (p01 ) = 0.
(c) Proof of KNC’s non-increase conjecture and separability preservation. For every
d ≥ 2, every symmetric or asymmetric SU (d) ⊗ SU (d)-covariant marginal CPTP channel
Λ, and every bipartite density operator ρ ∈ B(Cd ⊗ Cd ):
(i) E(Λ(ρ)) ≤ E(ρ) holds for every entanglement measure E that is local-unitary-invariant
and convex (including EF , concurrence C, negativity N , relative entropy of entanglement ER , squashed entanglement Esq , and robustness of entanglement), every localunitary-invariant quasi-convex measure (including Schmidt number), and every increasing function of a convex local-unitary-invariant measure (including logarithmic
negativity EN (ρ) = log2 (1 + 2N (ρ))).
(ii) Λ(SEP(d, d)) ⊆ SEP(d, d) and Λ(PPT(d, d)) ⊆ PPT(d, d).
P
Proof. Proof of (a). Let JΛ = i,j |i⟩⟨j|R ⊗ Λ(|i⟩⟨j|)a be the unnormalized Choi matrix of Λ,
ordered on (RA ⊗ aA ) ⊗ (RB ⊗ aB ). Covariance Λ((UA ⊗ UB )ρ(UA ⊗ UB )† ) = (UA ⊗ UB )Λ(ρ)(UA ⊗
UB )† for all UA , UB ∈ SU (d) means that JΛ commutes with (UA∗ ⊗ UA ) ⊗ (UB∗ ⊗ UB ). Under
U 7→ U ∗ ⊗ U , Cd ⊗ Cd decomposes into two inequivalent irreducible representations of SU (d):
Im(P ) = C|ϕ+ ⟩ (dimension 1) and Im(Q) = |ϕ+ ⟩⊥ (dimension d2 −1). Hence (RA ⊗aA )⊗(RB ⊗aB )
decomposes under SU (d) × SU (d) into four pairwise non-isomorphic irreps with orthogonal
projections PA ⊗ PB , PA ⊗ QB , QA ⊗ PB , and QA ⊗ QB . By Schur’s lemma,
JΛ = α00 PA ⊗ PB + α01 PA ⊗ QB + α10 QA ⊗ PB + α11 QA ⊗ QB

(32)

for unique scalars αuv . Complete positivity (JΛ ≥ 0) is equivalent to αuv ≥ 0. Using Tra P = d1 IR
2
and Tra Q = d d−1 IR , trace preservation TraA aB JΛ = IRA RB gives p00 + p01 + p10 + p11 = 1 where
2

2

2

2

(d −1)α01
α11
10
p00 = αd00
, p10 = (d −1)α
, and p11 = (d −1)
. Substituting JI = dP and
2 , p01 =
d2
d2
d2
d
JWd = d2 −1 Q into Eq. (32) yields Eq. (26).
(1)

Proof of (b). Write the single-subsystem index tensors in Eq. (7) as Tijkl := δij δkl and
(2)

(1)

(1)

(1)

(2)

(2)

(2)

(2)

(1)

Tijkl := δik δjl , so that s = A TA TB + B TA TB + C TA TB + D TA TB . Contracting over
(k, l) on a single subsystem yields
X (1) (1)
X (1) (2)
X (2) (2)
Tijkl Ti′ j ′ kl = d2 P(ij),(i′ j ′ ) ,
Tijkl Ti′ j ′ kl = dP(ij),(i′ j ′ ) ,
Tijkl Ti′ j ′ kl = (P + Q)(ij),(i′ j ′ ) .
k,l

k,l

k,l

 2   

d d
d
d 1
Because the single-subsystem contractions have rank-one Gram matrices
=
d 1
1


0 0
on P and
on Q, taking the tensor product over A and B gives SR,a = Trb,A |S⟩⟨S| in the
0 1
form Eq. (32) with
(a)

α00 = |d2 A + dB + C + dD|2 ,

(a)

α01 = |dB + C|2 ,
8

(a)

α10 = |C + dD|2 ,

(a)

α11 = |C|2 .


(a) Strict Negativity of c2(d) and KNC Eq. (14)-(16) Norm
Normalization value (Eq. 11)

Magnitude |c2(d)| = −c2(d)

1.00
10−2

0.95
0.90

10−3

0.85

10−4

0.80

10−5

0.75
−c2(d) > 0 (strictly negative c2)

0.70

Norm of KNC printed (A, B)
Required norm = 1

10−6
2.5

5.0

7.5

10.0

12.5

Local dimension d

15.0

17.5

20.0

Weyl-Pauli probability / correlation

(b) Exact MLU Weights and Correlation Determinant
0.6
0.5
0.4

p00(d) (

0.3

p01(d) = p10(d)

⊗ )
⊗ d )

p11(d) (d
p00p11

2
− p01
(opt.)

0.2
0.1
0.0

0.65

2.5

5.0

7.5

10.0

12.5

Local dimension d

15.0

17.5

20.0

Figure 1: Structural properties of the optimal symmetric KNC marginal channel Cd across local
dimension d ≥ 2 (from 55-digit mpmath evaluation in verify/make figures.py). Left: magnitude
−c2 (d) > 0 of the strictly negative marginal coefficient (left axis, log scale) and normalization defect
of KNC’s printed Eqs. (14) to (16) (right axis; Theorem 1). Right: strictly positive HeisenbergWeyl MLU weights p00 (d), p01 (d), p11 (d) and positive correlation determinant p00 p11 − p201 → 1/4
(Theorem 2(b)).
(a)

(a)

(a)

(a)

(a)

(a)

Converting αuv to puv yields Eq. (28), and summing p00 + p01 + p10 + p11 = 1 yields Eq. (27).
Swapping clones a ↔ b swaps j ↔ k in Eq. (7), exchanging T (1) ↔ T (2) simultaneously on A and
B and hence (A, B) ↔ (C, D).
For the symmetric optimal cloner (A = C = A∗ , B = D = B∗ ), comparing Eq. (2) with
Eq. (26) yields
p00 =

c0 + d2 c1 + 2dc2
,
d2

p01 = p10 =

(d2 − 1)(c0 + dc2 )
,
d2

p11 =

(d2 − 1)2 c0
,
d2

(33)

which simplifies to Eqs. (29) to (31). Positivity of p00 and p11 follows from d4 + 2d2 − 7 > 0 and
2
1
(d2 −3)2 ≥ 0; positivity of p01 follows from R(d) > d(d2 −1) and Eq. (17). Since p00 (d) > d4d+1
2 > 4
2
1
2
2
2
2 2
2
and p11 (d) > d4d+1
2 > 4 , while R(d) > d(d − 1) and (d − 2) < d (d − 1) (as 3d > 4) imply
p01 (d) <

(d2 − 1)(d2 − 2)2
d2 · d(d2 − 1) · 2d(d2 − 1)

=

(d2 − 2)2
1
1
< 2 ≤ ,
2d4 (d2 − 1)
2d
8

1
1
3
we obtain p00 (d)p11 (d) − p01 (d)2 > 16
= 64
− 64
> 0 uniformly for every d ≥ 2, with p00 , p11 → 21
1
and p01 → 0 as d → ∞, so p00 p11 − p201 → 14 . For the local cloner A = B = C = D = 2(d+1)
,
2

2

2

(d+1)
(d−1)
d −1
loc
loc
loc
loc loc
loc 2
Eq. (28) yields ploc
00 = 4d2 , p01 = p10 = 4d2 , and p11 = 4d2 , whence p00 p11 − (p01 ) = 0
d−1
identically and Λloc = Ud ⊗ Ud with Ud = d+1
2d I + 2d Wd .
P
Proof of (c). By Eq. (26) and Eq. (25), the single-clone marginal output Λ(ρ) = αP
qα (Uα ⊗
†
Vα )ρ(Uα ⊗ Vα ) is a finite convex combination of local unitary conjugates of ρ (qα ≥ 0, α qα =
1). Note that this describes the single-clone marginal channel Λ rather than a local-unitary
implementation P
of the joint 1 → 2 cloning isometry. If E is convex and local-unitary-invariant,
then E(Λ(ρ)) ≤ α qα E((Uα ⊗ Vα )ρ(Uα ⊗ Vα )† ) = E(ρ). If E is quasi-convex and local-unitaryinvariant, then E(Λ(ρ)) ≤ maxα E((Uα ⊗ Vα )ρ(Uα ⊗ Vα )† ) = E(ρ). For logarithmic negativity,
monotonicity of x 7→ log2 (1 + 2x) together with N (Λ(ρ)) ≤ N (ρ) yields EN (Λ(ρ)) ≤ EN (ρ).
Finally, SEP(d, d) and PPT(d, d) are convex and invariant under local unitaries, proving (ii).

9


4

Refutation of the Monotonicity Expectation Across All Dimensions

We next show that KNC’s Section VII monotonicity expectation displays a sharp structural split
between d = 2 and d ≥ 3, and fails on general states in every dimension d ≥ 2.
Theorem 3 (Dichotomy and failure of monotonicity in all d ≥ 2). Let Cd be the optimal symmetric
SU (d) ⊗ SU (d)-covariant marginal channel of Theorem 1.
(a) Two-qubit dichotomy (d = 2).
(i) For every pure two-qubit state |ψ⟩ with concurrence C = C(|ψ⟩) ∈ [0, 1], the output
concurrence is [5]
√
n 2 + √13

7 − 13 o
C−
.
(34)
C C2 (|ψ⟩⟨ψ|) = max 0,
9
18
In
particular, C2 is strictly monotone on pure two-qubit states with C > Ccrit (2) :=
√
13−3
≈ 0.302776, and maps every pure state with C ≤ Ccrit (2) to a separable state.
2
√

(ii) For every pure or mixed two-qubit state ρ, letting κ2 := 13−1
≈ 0.434259 < 12 ,
6


C C2 (ρ) ≤ κ2 C(ρ),
EF C2 (ρ) ≤ κ2 EF (ρ)

(35)

(with strict inequality EF (C2 (ρ)) < 12 EF (ρ) whenever EF (ρ) > 0), and global ME
optimality holds: EF (C2 (ρ)) ≤ EF (C2 (|Φ2 ⟩)).
(iii) Monotonicity fails strictly on mixed two-qubit inputs. Specifically, let
s
s
√
√
1
1
5 + 21
5 − 21
ρX := |Φ2 ⟩⟨Φ2 | + |01⟩⟨01|,
|ψ2/5 ⟩ :=
|00⟩ +
|11⟩.
2
2
10
10

(36)

Then C(ρX ) = 12 > 25 = C(|ψ2/5 ⟩) and EF (ρX ) > EF (|ψ2/5 ⟩), whereas C2 (ρX ) is
separable (C = EF = 0) while C2 (|ψ2/5 ⟩⟨ψ2/5 |) is strictly entangled with C(C2 (|ψ2/5 ⟩)) =
√

13−3
10

> 0. By continuity of concurrence and EF , replacing |ψ2/5 ⟩⟨ψ2/5 | by (1 −
ε)|ψ2/5 ⟩⟨ψ2/5 | + ε I44 for sufficiently small ε > 0 yields a mixed-versus-mixed reversal as
well.
(b) Pure-versus-pure LOCC-majorized collapse for all d ≥ 3. For every integer d ≥ 3,
2 (d)
define r(d) := c0 (d)+c
, q(d) := 65 r(d)2 , and δ(d) := 34 (d − 1)r(d)2 . Then 0 < q(d) <
c1 (d)
δ(d) < 21 , and the two pure states
√
(d)
|ψd ⟩ := 1 − δ|00⟩ +

p
√
(d)
|ψ2 ⟩ := 1 − q|00⟩ + q|11⟩,

d−1
X

r

k=1

δ
|kk⟩
d−1

(37)

satisfy:
(d)

(d)

(d)

LOCC

(d)

(i) Strict Nielsen majorization λ(|ψd ⟩) ≺ λ(|ψ2 ⟩), hence |ψd ⟩ −−−−→ |ψ2 ⟩ determinis(d)
(d)
tically and E(|ψd ⟩) > E(|ψ2 ⟩) for every entanglement monotone that is faithful on
pure states and strictly Schur-concave on pure-state Schmidt vectors (including EF , Iconcurrence, negativity N , logarithmic negativity EN , relative entropy of entanglement
ER , and squashed entanglement Esq ; recall that N and EN are faithful on pure states
though not on general higher-dimensional mixed states due to PPT entanglement [7]).
In addition, the Schmidt rank drops strictly from d to 2.
10


(d)

(d)

(d)

(d)

(ii) Cd (|ψd ⟩⟨ψd |) is separable, admitting an explicit pair-averaged four-phase product
decomposition plus diagonal remainder.
(iii) Cd (|ψ2 ⟩⟨ψ2 |) is strictly NPT-entangled (N > 0, EN > 0, EF > 0).
√
Proof. Proof of (a). At d = 2, R(2) = 2 13, and Theorem 1(b) simplifies to
√
√
√
√
65 + 13
2 + 13
13 − 7 13
7 − 13
c0 (2) =
,
c1 (2) =
,
c2 (2) =
,
c0 (2) + c2 (2) =
.
468
9
234
36
(38)
Recall Wootters’s concurrence [8] for any two-qubit X-state σ with computational-basis diagonal
entries (a11 , a22 , a33 , a44 ), off-diagonal entry ⟨00|σ|11⟩ = z14 ≥ 0, and ⟨01|σ|10⟩ = 0. Its spinflipped product σ(σy ⊗σy )σ ∗ (σy ⊗σy ) block-diagonalizes into the {|00⟩, |11⟩} block with square-root
√
2 ) and the {|01⟩, |10⟩} block with doubly
eigenvalues a11 a44 ± z14 (nonnegative since a11 a44 ≥ z14
√
√
√
degenerate square-root eigenvalue a22 a33 . If a22 a33 ≥ a11 a44 + z14 , the two largest square√
root eigenvalues coincide, so λ1 − λ2 − λ3 − λ4 ≤ 0; otherwise λ1 − λ2 − λ3 − λ4 = 2(z14 − a22 a33 ).
√
Hence C(σ) = 2 max{0, z14 − a22 a33 }.
√
For any pure two-qubit
state |ψ⟩, by SU (2)⊗SU (2) covariance we may take |ψ⟩ = 1 − q|00⟩+
p
√
q|11⟩ with C = 2 q(1 − q). Then C2 (|ψ⟩⟨ψ|) is an X-state with a22 = a33 = c0 (2) + c2 (2) and
2 (2))
z14 = 12 c1 (2)C, giving Eq. (34) upon inserting Eq. (38). The threshold is Ccrit (2) = 2(c0 (2)+c
=
c1 (2)
√

13−3
, proving (a)(i).
2

√

√

√

For (a)(ii), define the affine function g(C) := 2+9 13 C − 7−18 13 on [0, 1]. Since g(0) = − 7−18 13 <
√

0 and g(1) = 13−1
= κ2 , every C ∈ [0, 1] satisfies g(C) = (1 − C)g(0) + Cg(1) ≤ κ2 C, whence
6
C(C2P
(|ψ⟩⟨ψ|)) ≤ κ2 C(|ψ⟩) for every pure |ψ⟩. For an arbitrary mixed two-qubit
state ρ, let
P
ρ = i pi |ψi ⟩⟨ψi | be an optimal Wootters decomposition satisfying C(ρ) = i pi C(|ψi ⟩). By
convexity of concurrence,
X
 X

C C2 (ρ) ≤
pi C C2 (|ψi ⟩⟨ψi |) ≤ κ2
pi C(|ψi ⟩) = κ2 C(ρ) ≤ κ2 .
i

i

√
2
Let E(C) := h2 1+ 21−C where h2 (p) = −p log2 p − (1 − p) log2 (1 − p). Since E is strictly
increasing and convex on [0, 1] with E(0) = 0 and EF (σ) = E(C(σ)) for every two-qubit state σ

[8], we obtain E(κ2 x) = E((1 − κ2 ) · 0 + κ2 x) ≤ κ2 E(x) for all x ∈ [0, 1]. Therefore


EF C2 (ρ) = E C(C2 (ρ)) ≤ E κ2 C(ρ) ≤ κ2 E C(ρ) = κ2 EF (ρ)
√
and EF (C2 (ρ)) ≤ E(κ2 ) = EF (C2 (|Φ2 ⟩)). Because 13 < 4, we have κ2 < 12 , proving (a)(ii).
For (a)(iii), ρX in Eq. (36) is an X-state with a22 = 12 , a33 = 0, and z14 = 14 , so C(ρX ) =
2
1
2 > 5 = C(|ψ2/5 ⟩) and EF (ρX ) = E(1/2) > E(2/5) = EF (|ψ2/5 ⟩). Applying C2 to ρX (with
ρX,A = diag(3/4, 1/4) and ρX,B = diag(1/4, 3/4)) yields an X-state with
√
1
3
26 + 13
out
a22 = c1 (2) + c2 (2) + c0 (2) =
,
2
2
78
√
√
1
13 − 13
1
2 + 13
out
out
a33 = c2 (2) + c0 (2) =
,
z14 = c1 (2) =
.
2
78
4
36
Direct rational arithmetic gives
out
aout
22 a33 −

25 −
out 2
z14
=

√


468

13

√
√
17 + 4 13
679 − 88 13
−
=
> 0,
1296
16848

(39)

since 6792 = 461041 > 100672 =
13 · 882 . Hence C(C2 (ρX )) = 0 and C2 (ρX ) is separable, whereas
√
Eq. (34) gives C(C2 (|ψ2/5 ⟩)) = 13−3
> 0. Continuity of C and EF yields the mixed-versus-mixed
10
statement for sufficiently small ε > 0, proving (a)(iii).
11


Proof of (b). Fix any integer d ≥ 3. First we establish
0 < r(d) :=

c0 (d) + c2 (d)
1
1
< 2
≤ .
c1 (d)
d −1
8

(40)

Evaluating the (01, 01) matrix
entry of Cd (|00⟩⟨00|) via Eq. (2) and via Theorem 2(b) gives
p11 
d
c0 + c2 = d2 −1 p01 + d+1 > 0. For the upper bound in Eq. (40), Theorem 1(b) gives c2 (d) < 0,
0 (d)
c1 (d) > 12 , and c0 (d) < 2(d21−1) , whence r(d) < c1/2
< d21−1 ≤ 18 .
Next we verify (b)(i). Since d ≥ 3,

δ−q =

 3(d − 1)
4

−

6  2 15d − 39 2
6 2
r =
r ≥
r > 0,
5
20
20

3(d−1)
3
δ
3 2
3
1
and δ = 34 (d − 1)r2 < 4(d
2 −1)2 = 4(d−1)(d+1)2 ≤ 128 < 2 . Moreover d−1 = 4 r < q < δ < 1 − δ,
(d)

(d)

so the non-increasing Schmidt vectors are λ(|ψ2 ⟩) = (1 − q, q, 0, . . . , 0) and λ(|ψd ⟩) = (1 −
δ
δ
δ, d−1
). Comparing partial sums: for k = 1, 1 − δ < 1 − q; for 2 ≤ k ≤ d − 1,
, . . . , d−1
δ
(1 − δ) + (k − 1) d−1
= 1 − d−k
d−1 δ < 1 = (1 − q) + q; and for k = d, both equal 1. Hence
(d)

(d)

(d)

LOCC

(d)

λ(|ψd ⟩) ≺ λ(|ψ2 ⟩) strictly. By Nielsen’s theorem [9], |ψd ⟩ −−−−→ |ψ2 ⟩ deterministically,
(d)
(d)
and E(|ψd ⟩) > E(|ψ2 ⟩) for every entanglement monotone strictly Schur-concave on pure-state
Schmidt vectors.
p


c0 + c2
c1 q(1 − q)
(d)
(d) TB
p
For (b)(iii), the {|01⟩, |10⟩} block of Cd (|ψ2 ⟩⟨ψ2 |) is
, whose
c1 q(1 − q)
c0 + c2
p

smaller eigenvalue is c1 r − q(1 − q) . Because r < 18 ,
q(1 − q) − r2 = r2

1
5

−

1
36 2 
36 
71 2
r > r2
−
=
r > 0,
25
5 1600
400
(d)

(d)

so this eigenvalue is strictly negative and Cd (|ψ2 ⟩⟨ψ2 |) is strictly NPT-entangled.
(d)
(d)
δ
For (b)(ii), let σ := Cd (|ψd ⟩⟨ψd |), with Schmidt weights λ0 = 1 − δ and λk = d−1
for
1 ≤ k ≤ d − 1. Expanding Eq. (2) yields
σ=

d−1
X

αj |jj⟩⟨jj| +

j=0

X

βjk |jk⟩⟨jk| +

j̸=k

X

sjk |jj⟩⟨kk|,

(41)

j̸=k

p
where αj = c0 + (c1 + 2c2 )λj , βjk = c0 + c2 (λj + λk ), and sjk = c1 λj λk > 0. For each unordered
pair 0 ≤ j < k ≤ d − 1 and weight w > 0, define the separable four-phase product average
Mjk (w) :=

3


wX
|j⟩ + iν |k⟩ ⟨j| + (−i)ν ⟨k| ⊗ |j⟩ + (−i)ν |k⟩ ⟨j| + iν ⟨k| .
4

(42)

ν=0

Using 41

P3

mν = 1
m≡0 (mod 4) , direct expansion gives
ν=0 i


Mjk (w) = w |jj⟩⟨jj| + |kk⟩⟨kk| + |jk⟩⟨jk| + |kj⟩⟨kj| + |jj⟩⟨kk| + |kk⟩⟨jj| .
(43)
P
Subtracting 0≤j<k≤d−1 Mjk (sjk ) from σ cancels every off-diagonal term and leaves a purely
computational-basis diagonal remainder:
σ−

X
0≤j<k≤d−1

Mjk (sjk ) =

d−1 
X
j=0

αj −

X
k̸=j


X

sjk |jj⟩⟨jj| +
βjk − sjk |jk⟩⟨jk|.
j̸=k

Thus σ is separable once the four inequalities below hold for all d ≥ 3:

12


δ
(S1) β0k ≥ s0k (1 ≤ k ≤ d − 1): since c2 < 0 and λ0 + λk = 1 − δ + d−1
< 1, we have
q
√
β0k > c0 + c2 = c1 r, whereas s0k = c1 (1 − δ) 34 r2 < 23 c1 r < c1 r < β0k .

(S2) βjk ≥ sjk (1 ≤ j < k ≤ d − 1): since λj + λk = 32 r2 < 1 and c2 < 0, βjk > c0 + c2 = c1 r,
whereas sjk = 34 c1 r2 < c1 r < βjk .
√ √
P
1
s0k : from Eq. (40), (d − 1)r < d+1
s0k = (d − 1)c1 23 1 − δ r <
≤ 14 , so d−1
k=1
k=1
√
c1
c1
3
1
1
8 c1 < 4 c1 . Meanwhile, since c0 + c2 > 0 implies |c2 | < c0 < d2 −1 ≤ 8 and δ < 4 , we have
P
9
α0 > (c1 + 2c2 )(1 − δ) > 1 − 28 34 c1 = 16
c1 > 14 c1 > d−1
k=1 s0k .

(S3) α0 ≥

Pd−1

P
(S4) αk ≥ s0k + j≥1,j̸=k sjk (1 ≤ k ≤ d − 1): since c2 < 0 and 2λk = 32 r2 < 1, we have
αk = c0 + c1 λk + 2c2 λk > c0 + c2 + c1 λk = c1 r + 34 c1 r2 . For the right-hand side, note that
2d2 − 15d + 28 = (2d − 7)(d − 4) ≥ 0 for every integer d ≥ 3 (yielding +1 at d = 3 and ≥ 0
2
2
for d ≥ 4), so dd−2
2 −1 ≤ 15 and hence (d − 2)r < 15 . Therefore
s0k + (d − 2)sjk = c1 r

 √3 √
2


 √3
3
1
1 − δ + (d − 2)r < c1 r
+
< c1 r < αk ,
4
2
10

√

because

3
9
2 < 10
(d)

⇐⇒ 75 < 81.
(d)

Hence σ = Cd (|ψd ⟩⟨ψd |) is separable for every d ≥ 3.

5

Global ME Optimality for Negativity and Universal HalfCeiling for EF

Although input-order monotonicity fails in every dimension d ≥ 2 (Theorem 3), maximally
entangled states still globally maximize negativity N and logarithmic negativity EN over all pure
and mixed inputs in every dimension d ≥ 2. Moreover, KNC’s one-half ceiling for entanglement of
formation holds for every pure or mixed input state ρ in every dimension d ≥ 2 via a universal
convex separable decomposition, even without knowing whether ME inputs globally maximize
EF (Cd (ρ)) for d ≥ 3. In sharp contrast, logarithmic negativity exceeds 12 log2 d in every dimension
d ≥ 2.
Lemma 1 (Stanley’s spectral bound [17]). Let G = (V, E) be a simple undirected graph with
m = |E| edges and symmetric adjacency matrix AE . Then the largest eigenvalue λmax (AE )
satisfies
√
1 + 8m − 1
λmax (AE ) ≤
.
(44)
2

If G = Kd is the complete graph (m = d2 ), then λmax (AE ) = d − 1, with unique unit eigenvector
(up to sign) v = d−1/2 (1, . . . , 1)T .
Proof. If m = 0 then λmax (AE ) = 0. Assume m ≥ 1 and let v ∈ R|V | be
eigenvector
P a unit
2
2
for λ := λmax (AE ) > 0. Let di = degG (i). Since G has no self-loops,
j∼i vj ≤ 1 − vi , so

P
P
2
Cauchy-Schwarz gives λ2 vi2 =
≤ di j∼i vj2 ≤ di (1 − vi2 ). Summing over i ∈ V yields
j∼i vj
P
P
P
P
λ2 ≤ i di − i di vi2 = 2m − i di vi2 . On the other hand, λ = v T AE v = {i,j}∈E 2vi vj ≤
P
P
2
2
2
2
{i,j}∈E (vi + vj ) =
i di vi . Combining the two inequalities yields λ + λ ≤ 2m, which is
Eq. (44). For G = Kd , equality in 2vi vj ≤ vi2 + vj2 for all i < j forces v1 = · · · = vd = ±d−1/2 .
Theorem 4 (Global ME optimality for N , EN and universal half-ceiling for EF ). Let d ≥ 2 be
an integer and let Cd be the optimal symmetric marginal channel.

13


(a) Partial-transpose negativity formula. For every pure state |ψ⟩ =
P
∥σ TB ∥1 −1
of Cd (|ψ⟩⟨ψ|) is
j λj = 1), the negativity N (σ) :=
2

N Cd (|ψ⟩⟨ψ|) =

X

Pd−1 p
λj |jj⟩ (λj ≥ 0,
j=0

p

max 0, c1 (d) λj λk + |c2 (d)|(λj + λk ) − c0 (d) .

(45)

0≤j<k≤d−1

(b) Global ME optimality for N and EN . For every integer d ≥ 2 and every bipartite
density operator ρ ∈ B(Cd ⊗ Cd ),

 dF∗ (d) − 1
N Cd (ρ) ≤ N Cd (|Φd ⟩⟨Φd |) =
,
2


EN Cd (ρ) ≤ EN Cd (|Φd ⟩⟨Φd |) = log2 dF∗ (d) .

(46)

On pure input states, equality holds if and only if the input state is maximally entangled.
(c) Universal EF contraction and half-entanglement ceiling. Define

t(d) := 2 c0 (d) + c2 (d) ,
k(d) := c1 (d) − t(d) = c1 (d) − 2c0 (d) − 2c2 (d).

(47)

√

Then 0 < k(d) < 21 for every d ≥ 2 (with k(2) = κ2 = 13−1
and limd→∞ k(d) = 12 ), and
6
every pure state |ψ⟩ admits a separable state σsep (ψ) ∈ SEP(d, d) such that


Cd |ψ⟩⟨ψ| = k(d) |ψ⟩⟨ψ| + 1 − k(d) σsep (ψ).
(48)
Consequently, for every d ≥ 2 and every pure or mixed state ρ ∈ B(Cd ⊗ Cd ),

EF Cd (ρ) ≤ k(d) EF (ρ)

and


1
max EF Cd (ρ) ≤ k(d) log2 d < log2 d,
ρ
2

(49)

with strict inequality EF (Cd (ρ)) < 21 EF (ρ) whenever EF (ρ) > 0.
(d) Measure-dependent split between EF and EN . For every integer d ≥ 2,

 1
EF Cd (|Φd ⟩⟨Φd |) < log2 d < EN Cd (|Φd ⟩⟨Φd |) ,
2

(50)

with asymptotic limits

EF Cd (|Φd ⟩⟨Φd |)
1
lim
= ,
d→∞
log2 d
2


EN Cd (|Φd ⟩⟨Φd |)
lim
= 1.
d→∞
log2 d

(51)

p
P
Proof. Proof of (a). For |ψ⟩ = d−1
λj |jj⟩, the partial transpose Cd (|ψ⟩⟨ψ|)TB in the comj=0

putational basis block-diagonalizes into d scalar entries αj = c0 + (c1 + 2c2 )λj on |jj⟩ and d2


βjk sjk
decoupled 2 × 2 blocks Bjk =
on span{|jk⟩, |kj⟩} (0 ≤ j < k ≤ d − 1), where
sjk βjk
p
βjk = c0 + c2 (λj + λk ) and sjk = c1 λj λk ≥ 0. Since c0 + c2 > 0 (Theorem 3(b)) and c2 < 0,
we have c2 > −c0 , so c1 + 2c2 > c1 − 2c0 > 12 − d21−1 > 0 for all d ≥ 2; hence αj > 0. Likewise
βjk ≥ c0 + c2 > 0, so the larger eigenvalue βjk + sjk of each 2 × 2 block is strictly positive. The
negative eigenvalues of Cd (|ψ⟩⟨ψ|)TB are therefore the negative values among βjk − sjk , yielding
Eq. (45).
Proof of (b). For |Φd ⟩, every Schmidt weight is λj = 1/d and Cd (|Φd ⟩⟨Φd |) = c1 |Φd ⟩⟨Φd | +
2c2
( d + c0 )Id2 , so F∗ (d) = c1 + 2cd2 + c0 . Subtracting trace preservation 1 = c1 + 2dc2 + d2 c0 from
dF∗ (d) gives
 
 d−1
dF∗ (d) − 1
d−1
d
=
c1 − 2c2 − dc0 =
c1 + (d − 1)|c2 | −
c0 =: Kd .
(52)
2
2
2
2
14


2

Since R(d) > d3 − d, we have F∗ (d) > 2(dd2 −1) > 21 ≥ d1 , so Kd > 0 and every term in Eq. (45) at

λj = 1/d equals Kd / d2 > 0, confirming N (Cd (|Φd ⟩⟨Φd |)) = Kd .
p
p
√
P
Now let |ψ⟩ = d−1
λj |jj⟩ be an arbitrary pure state, let u = ( λ0 , . . . , λd−1 )T (∥u∥2 = 1),
j=0

p
and let E := {j, k} : 0 ≤ j < k ≤ d − 1, c1 λj λk + |c2 |(λj + λk ) > c0 be the active edge set,

with m := |E| ∈ {0, . . . , d2 }, degree sequence dj ≤ d − 1, and adjacency matrix AE . By Eq. (45)
and Lemma 1,

Notice that f

d−1
X
 c1 T
N Cd (|ψ⟩⟨ψ|) =
u AE u + |c2 |
dj λj − mc0
2
j=0

c1 √
1 + 8m − 1 + (d − 1)|c2 | − mc0 =: f (m).
≤
4

d
= Kd . We claim that c1 (d) > (2d − 1)c0 (d) for every d ≥ 2:
2

(53)

2d−1
 For d ≥ 3: Theorem 1(b) gives c1 (d) > 21 and c0 (d) < 2(d21−1) , so (2d − 1)c0 (d) < 2(d
2 −1) <
1
2
2 < c1 (d) because (d − 1) − (2d − 1) = d(d − 2) > 0.
√
13−13)
√
= 98−7R(2)
 For d = 2: Eq. (38) gives c1 (2) − 3c0 (2) = 7(7 468
> 0, since 49 · 13 = 637 >
72 13
2
2
169 = 13 (equivalently 98 > 49 · 52).

p


√
Consequently, for all x ∈ 0, d2 , since 1 + 8x ≤ 1 + 4d(d − 1) = 2d − 1,
c1 (d)
c1 (d)
f ′ (x) = √
− c0 (d) ≥
− c0 (d) > 0.
2d − 1
1 + 8x


Hence f (m) ≤ f d2 = Kd , with strict inequality whenever m < d2 . When m = d2 (G = Kd ),
equality in Eq. (53) requires equality in Lemma 1, which holds if and only if u = d−1/2 (1, . . . , 1)T ,
i.e., |ψ⟩ is maximally entangled.
P
For an arbitrary mixed state ρ = α pα |ψα ⟩⟨ψα |, convexity of N gives
 X

dF∗ (d) − 1
N Cd (ρ) ≤
pα N Cd (|ψα ⟩⟨ψα |) ≤ Kd =
,
2
α
and strict monotonicity of x 7→ log2 (1 + 2x) gives EN (Cd (ρ)) ≤ log2 (1 + 2Kd ) = log2 (dF∗ (d)),
proving (b).
Proof of (c). Using Eq. (10) and the normalization identity 12 = (d2 + 1)(A2∗ + B∗2 ) + 4dA∗ B∗
from Eq. (8), direct expansion yields two polynomial sum-of-squares identities valid for every
integer d ≥ 2:
1
− k(d) = (A∗ + 2B∗ )2 + (d2 + 2d − 5)B∗2 > 0,
2
c0 (d) + 2c2 (d) = (A∗ + 2B∗ )2 + 2(d − 2)B∗2 ≥ 0.

(54)
(55)

Strict positivity in Eq. (54) holds because d2 + 2d − 5 ≥ 3 > 0 for all d ≥ 2 and B∗ (d) ̸= 0 by
Theorem 1(b). Moreover, k(d) = c1 (d) − 2(c0 (d) + c2 (d)) > 12 − 2c0 (d) > 12 − d21−1 ≥ 16 > 0, while
c1 (d) → 21 and c0 (d), c2 (d) → 0 give limd→∞ k(d) = 21 .
p
P
P
Now let |ψ⟩ = d−1
λj |jj⟩ (λj ≥ 0, j λj = 1) be any pure state in its Schmidt basis (by
j=0
d
SU (d) ⊗ SU (d) covariance). For each phase vector θ = (θ0 , . . . , θd−1 ) ∈ {0, π2 , π, 3π
2 } , define the
Pd−1 1/4 iθj
Pd−1 1/4 −iθj
unnormalized vectors |uθ ⟩ := j=0 λj e |j⟩ and |ūθ ⟩ := j=0 λj e
|j⟩, and consider the
separable positive semidefinite average
Γψ :=

1
4d

X

|uθ ⟩⟨uθ | ⊗ |ūθ ⟩⟨ūθ |.

}d
θ∈{0, π2 ,π, 3π
2

15

(56)


The (jl, j ′ l′ ) matrix entry of Γψ is (λj λl λj ′ λl′ )1/4 Eθ ei(θj −θj ′ −θl +θl′ ) . Because the phases θm
are independent uniform fourth roots of unity, E[einθm ] = 1n≡0 (mod 4) . Since the exponent
θj − θj ′ − θl + θl′ has two positive and two negative signs, no single index can have net multiplicity
±4; in particular, the swap configuration j = l′ ̸= j ′ = l produces 2θj − 2θl whose expectation
vanishes because E[e2iθj ] = 0. Thus the expectation equals 1 if and only if either (j = l and
j ′ = l′ ) or (j = j ′ and l = l′ ), and vanishes otherwise. This yields the exact identity
Xp
Γψ = |ψ⟩⟨ψ| +
λj λl |jl⟩⟨jl|.
j̸=l

Because k(d) + t(d) = c1 (d), subtracting k(d)|ψ⟩⟨ψ| + t(d)Γψ from Cd (|ψ⟩⟨ψ|) cancels every
off-diagonal term and leaves the computational-basis diagonal operator
∆ψ := Cd (|ψ⟩⟨ψ|) − k(d)|ψ⟩⟨ψ| − t(d)Γψ
=

d−1
X

X
p


c0 + 2c2 λj |jj⟩⟨jj| +
c0 + c2 (λj + λl ) − t λj λl |jl⟩⟨jl|.

j=0

j̸=l

Every diagonal entry of ∆ψ is nonnegative: on |jj⟩, since c2 <
p0 and λj ≤ 1, Eq. (55) gives
c0 + 2c2 λj ≥ c0 + 2c2 ≥ 0; on |jl⟩p(j ̸= l), since c2 < 0 and 2 λj λl ≤ λj + λl ≤ 1, we have
c0 + c2 (λj + λl ) ≥ c0 + c2 = 2t ≥ t λj λl . Therefore Σψ := t(d)Γψ + ∆ψ is a separable positive
semidefinite operator of trace 1 − k(d) > 0, and setting σsep (ψ) := Σψ /(1 − k(d)) ∈ SEP(d, d)
proves Eq. (48).
Since EF is convex and vanishes on SEP(d, d), Eq. (48) yields EF (Cd (|ψ⟩⟨ψ|)) ≤ k(d)EF (|ψ⟩⟨ψ|)
for
ensemble ρ =
P every pure state |ψ⟩. For an arbitrary
P
P mixed state ρ and any pure-state
i pi |ψi ⟩⟨ψi |, convexity gives EF (Cd (ρ)) ≤
i pi EF (|ψi ⟩⟨ψi |). Taki pi EF (Cd (|ψi ⟩⟨ψi |)) ≤ k(d)
ing the infimum over all pure-state decompositions of ρ yields EF (Cd (ρ)) ≤ k(d)EF (ρ), and since
EF (ρ) ≤ log2 d and k(d) < 12 , Eq. (49) follows immediately.
Proof of (d). The left inequality of Eq. (50) is an immediate special case of Eq. (49) at
ρ = |Φd ⟩⟨Φd |. For the right inequality, 12 log2 d < EN (Cd (|Φd ⟩⟨Φd |)) = log2 (dF∗ (d)) is equivalent
√

to F∗ (d) > d−1/2 . For all d ≥ 4, F∗ (d) > 12 ≥ d−1/2 . For d = 2, F∗ (2) = 5+12 13 > √12 ⇐⇒
√
√
√
2(5 + 13)2 > 144 ⇐⇒ 5 13 > 17 ⇐⇒ 325 > 289. For d = 3, F∗ (3) = 15+48 193 >
√
√
√1
⇐⇒ 3(15 + 193)2 > 2304 ⇐⇒ 3 193 > 35 ⇐⇒ 1737 > 1225. Since F∗ (d) → 21 ,
3
d (|Φd ⟩))
2 F∗ (d)
we obtain EN (C
= 1 + loglog
→ 1. Finally, for all d ≥ 7, d2 − 8d + 8 ≥ 1 > 0 gives
log d
d
2

2

4(d−1)
< 12 < F∗ (d), placing Cd (|Φd ⟩⟨Φd |) inside the linear branch of the isotropic EF
d2

formula

[10, 11, 15]:


EF Cd (|Φd ⟩⟨Φd |)
d log2 (d − 1)
1
1
=1−
1 − F∗ (d) −→ 1 − 1 · =
log2 d
(d − 2) log2 d
2
2

(d → ∞),

proving Eq. (51).

6

Asymmetric Covariant Fidelity Frontier and Entanglement
Trade-Offs

We now analyze the four-parameter SU (d) ⊗ SU (d)-covariant asymmetric cloning family Eq. (7)
in arbitrary dimension d ≥ 2, generalizing the two-qubit asymmetric analysis of [5] and evaluating
KNC’s Section VII expectation for asymmetric cloners. Let w = (A, B, C, D)T ∈ C4 satisfy the
normalization w† Gw = 1 of Eq. (27), where
 2

d
d 1 d
 d d2 d 1 

G=
(57)
 1 d d2 d  .
d 1 d d2
16


Table 1: High-precision constants of the optimal symmetric KNC marginal channel Cd across
d ∈ {2, 3, 4, 5, 6, 7, 8, 10, 20, 100} (rounded to 6 decimal places from 55-digit mpmath evaluation
in verify/hp check.py; strict signs and brackets certified by zero-float interval arithmetic in
verify/verify zero float.py). Here NormKNC denotes KNC Eq. (11) evaluated on KNC’s
printed Eqs. (14) to (16).
EN
log2 d

NormKNC

2 0.717129 0.146593 0.622839
−0.052303 0.607184 0.031491 0.329834 0.284720 0.520305
3 0.601926 0.054246 0.552167
−0.006730 0.553707 0.030271 0.385750 0.282367 0.537944
4 0.559216 0.030233 0.529830
−0.001695 0.530872 0.021988 0.425151 0.312896 0.580738
5 0.538572 0.019458 0.519346
−0.000579 0.519893 0.015901 0.448305 0.340392 0.615497
6 0.527066 0.013592 0.513553
−0.000239 0.513851 0.011821 0.462508 0.362989 0.642569
7 0.520016 0.010032 0.510016
−0.000113 0.510189 0.009055 0.471700 0.381255 0.663964
8 0.515392 0.007707 0.507700
−0.000058 0.507805 0.007126 0.477942 0.395348 0.681247
10 0.509903 0.004954 0.504952
−0.000019 0.504998 0.004712 0.485577 0.415411 0.707487
20 0.502494 0.001247 0.501247
−0.000001 0.501250 0.001231 0.496287 0.456680 0.770283
100 0.500100 0.000050 0.500050 −2.0 × 10−10 0.500050 0.000050 0.499850 0.491011 0.849528

0.699944
0.829192
0.893662
0.928233
0.948592
0.961485
0.970124
0.980576
0.995037
0.999800

d

F∗ (d)

c0 (d)

c1 (d)

c2 (d)

p00 (d)

p01 (d)

p11 (d)

EF
log2 d

From Theorem 2(b), evaluating ⟨Φd |Λa (|Φd ⟩⟨Φd |)|Φd ⟩ using ⟨Φd |(I ⊗ Wd )(|Φd ⟩⟨Φd |)|Φd ⟩ = 0 and
⟨Φd |(Wd ⊗ Wd )(|Φd ⟩⟨Φd |)|Φd ⟩ = d21−1 gives the clone fidelities
(a)

(a)

Fa (w) = p00 +

|d2 A + d(B + D) + C|2 + (d2 − 1)|C|2
p11
=
,
d2 − 1
d2

(58)

(b)

p11
|d2 C + d(B + D) + A|2 + (d2 − 1)|A|2
=
.
(59)
d2 − 1
d2

Define the achievable fidelity region Fd := (Fa (w), Fb (w)) : w ∈ C4 , w† Gw = 1 ⊂ [0, 1]2 .
(b)

Fb (w) = p00 +

Theorem 5 (Asymmetric covariant fidelity frontier and entanglement trade-offs). Let d ≥ 2 be
an integer.
(a) 3 × 3 reduction and convexity of Fd . Define the G-orthonormal basis of C4 :
v1 =

(1, 1, 1, 1)T
,
2(d + 1)

v2 =

(1, −1, 1, −1)T
,
2(d − 1)

(1, 0, −1, 0)T
v3 = p
,
2(d2 − 1)

(0, 1, 0, −1)T
v4 = p
. (60)
2(d2 − 1)

Then v4 decouples identically from both Fa and Fb . On span{v1 , v2 , v3 }, the fidelity forms
are represented by the real symmetric 3 × 3 matrices Ha and Hb = SHa S (where S =
diag(1, 1, −1)), with


p
(d + 2) 2(d2 − 1)
d2 + 3d + 4
1


4d(d + 1)
4
4d(d + 1)


p


2

(d − 2) 2(d2 − 1) 
1
d − 3d + 4

.
Ha = 
(61)

4
4d(d
−
1)
4d(d
−
1)


p
p


 (d + 2) 2(d2 − 1) (d − 2) 2(d2 − 1)

1
4d(d + 1)

4d(d − 1)

2

The achievable region Fd = {(z † Ha z, z † Hb z) : z ∈ C3 , ∥z∥2 ≤ 1} is compact and convex
in R2 . By convex separation, every upper-right fidelity-Pareto-optimal pair (Fa , Fb ) ∈ ∂Fd
maximizes λFa + (1 − λ)Fb for some λ ∈ [0, 1] and is realized by a real amplitude vector with
B = D.
(b) Characteristic cubic and parametric fidelity frontier. For every weight λ ∈ [0, 1]
with s := λ(1 − λ) ∈ [0, 41 ], the pencil Hλ := λHa + (1 − λ)Hb has characteristic polynomial
det(µI3 −Hλ ) =

Pd (µ; s)
,
d2 (d2 − 1)


Pd (µ; s) := d2 (d2 −1)µ3 −d4 µ2 + d2 +s(d4 −3d2 +4) µ−2s.
(62)
17


For every s ∈ (0, 41 ), the three eigenvalues of Hλ are strictly separated in the disjoint intervals
(0, d21−1 ), ( d21−1 , F∗ (d)), and (F∗ (d), 1). In particular, the largest eigenvalue µmax (λ) ∈
[F∗ (d), 1] is simple for every λ ∈ [0, 1] (excluding nontrivial flat maximizing faces for
λ ∈ (0, 1)) and real-analytic on λ ∈ (0, 1). On the strictly asymmetric arc λ ∈ ( 12 , 1),
µmax ∈ (F∗ (d), 1) satisfies s = s(µmax ) where

d2 µ(1 − µ) (d2 − 1)µ − 1
s(µ) =
(63)
(d4 − 3d2 + 4)µ − 2
with s′ (µ) < 0 on (F∗ (d), 1), and parameterizes the upper-right fidelity Pareto arc via the
Hellmann-Feynman envelope equations
1 − 2λ(µ)
,
Fa (µ) = µ + (1 − λ(µ))
s′ (µ)
p
1 + 1 − 4s(µ)
λ(µ) =
,
2

Fb (µ) = µ − λ(µ)

1 − 2λ(µ)
,
s′ (µ)

(64)

extending continuously to (F∗ (d), F∗ (d)) as µ ↓ F∗ (d) (with square-root behavior in µ − F∗ (d)
since s′ (F∗ (d)) < 0, while smooth in λ) and to (1, d12 ) as µ ↑ 1, and symmetrically for
λ ∈ [0, 12 ).
(c) Entanglement consequences for asymmetric covariant cloners.
(i) At every point of the frontier, both single-clone marginals Λa and Λb are mixed local
(a)
Heisenberg-Weyl unitary channels (reducing to the identity channel with p00 = 1 at
λ = 1 and symmetrically at λ = 0). Hence entanglement non-increase, separability
preservation, and PPT preservation (Theorem 2(c)) hold for both clones.
(ii) The literal per-clone one-half ceiling fails for the favored clone as Fa → 1 (since
EF (Λa (|Φd ⟩)) → log2 d), while the symmetric sum satisfies Fa + Fb ≤ 2F∗ (d) with
equality uniquely at λ = 12 .
(iii) On ME inputs |Φd ⟩, both clone outputs Λa (|Φd ⟩⟨Φd |) and Λb (|Φd ⟩⟨Φd |) are isotropic
states with fidelities Fa , Fb . Because isotropic EF (F ) vanishes identically for F ≤ 1/d
and is strictly increasing on [1/d, 1] [10, 11, 15], any fidelity-Pareto point with Fb ≤ 1/d
(b)
(such as d = 2, λ = 35 , where (Fa , Fb ) ≈ (0.900945, 0.496154) gives EF = 0) is strictly
(a)

(b)

dominated in (EF , EF ) by the endpoint (1, d12 ) yielding (log2 d, 0). Consequently, the
(a)

(b)

(EF , EF ) Pareto frontier on ME inputs within the four-parameter covariant family
consists of the image of the sub-arc {(Fa , Fb ) ∈ ∂Fd : Fa > 1/d, Fb > 1/d} together
with the two extreme points (log2 d, 0) and (0, log2 d).
Proof. Proof of (a). Direct multiplication confirms Gv1 = (d + 1)2 v1 , Gv2 = (d − 1)2 v2 , Gv3 =
(d2 − 1)v3 , Gv4 = (d2 − 1)v4 , and vjT Gvk = δjk . Both Fa and Fb in Eqs. (58) and (59) depend
P
on B, D solely through B + D; since v4 has A = C = 0 and B + D = 0, writing w = 4k=1 zk vk
eliminates z4 identically from (Fa , Fb ), leaving ∥(z1 , z2 , z3 )∥22 = 1 − |z4 |2 ≤ 1. Evaluating Eqs. (58)
and (59) on z1 v1 + z2 v2 + z3 v3 yields the real symmetric 3 × 3 matrix Ha in Eq. (61), and
swapping (A, B) ↔ (C, D) maps (z1 , z2 , z3 ) 7→ (z1 , z2 , −z3 ), giving Hb = SHa S. By the ToeplitzHausdorff theorem applied to Ha + iHb , the numerical range W (Ha + iHb ) = {(z † Ha z, z † Hb z) :
z ∈ C3 , ∥z∥2 = 1} is compact and convex; since (0, 0) is attained via w = v4 and scaling z 7→ tz
(t ∈ [0, 1]) forms the convex hull with (0, 0), Fd = conv(W (Ha + iHb ) ∪ {(0, 0)}) is compact
and convex. By the supporting hyperplane theorem, every upper-right Pareto-optimal point
(Fa∗ , Fb∗ ) ∈ ∂Fd (meaning no (Fa , Fb ) ∈ Fd \{(Fa∗ , Fb∗ )} satisfies Fa ≥ Fa∗ and Fb ≥ Fb∗ ) is separated
from the open positive orthant (Fa∗ , Fb∗ ) + R2>0 by a nonzero normal (λ, 1 − λ) with λ ∈ [0, 1], hence
maximizes λFa + (1 − λ)Fb over Fd . Because Hλ is real symmetric, this maximum is attained by
a real unit eigenvector z ∈ R3 (with z4 = 0, hence B = D and real amplitudes).
18


Proof of (b). Expanding det(µI3 − Hλ ) using Hλ = 12 (Ha + Hb ) + (λ − 21 )(Ha − Hb ) and
(2λ − 1)2 = 1 − 4s yields Eq. (62). At s = 0, Pd (µ; 0) = d2 µ(µ − 1)((d2 − 1)µ − 1) has simple roots
0 < d21−1 < 1. At s = 14 ,


16Pd µ; 14 = (2µ − 1) 2d2 (d2 − 1)(2µ)2 − 2d2 (d2 + 1)(2µ) + 8 ,
3

+d±R(d)
1
whose simple roots are µ = 12 and d4d(d
2 −1) , with largest root F∗ (d) > 2 . Write Pd (µ; s) =

Pd (µ; 0) + sQd (µ) with Qd (µ) := (d4 − 3d2 + 4)µ − 2. For every d ≥ 2 and µ ≥ 21 , Qd (µ) ≥
d2 (d2 −3)
≥ 2 > 0. Evaluating Pd (µ; s) at four test points for any s ∈ (0, 14 ) gives
2

Pd (0; s) = −2s < 0,
 

1
Pd F∗ (d); s = s −
Qd F∗ (d) < 0,
4

Pd


(d2 − 2)(d2 − 3)
1
;
s
=
s
> 0,
d2 − 1
d2 − 1
Pd (1; s) = s(d2 − 1)(d2 − 2) > 0.

By the Intermediate Value Theorem on a cubic polynomial, the three roots are strictly separated
in (0, d21−1 ), ( d21−1 , F∗ (d)), and (F∗ (d), 1). Hence µmax (λ) is simple for every λ ∈ [0, 1] and realanalytic on (0, 1). Simplicity implies that for each λ ∈ (0, 1) the maximizing unit eigenvector
z(λ) is unique up to sign, excluding nontrivial flat maximizing faces on ∂Fd . Solving Pd (µ; s) = 0
′
d
linearly for s gives Eq. (63). Differentiating Pd (µ; s(µ)) = 0 yields ∂P
∂µ + Qd (µ)s (µ) = 0; at
d
the largest simple root µ ∈ [F∗ (d), 1) of a cubic with positive leading coefficient, ∂P
∂µ > 0 and
Qd (µ) > 0, proving s′ (µ) < 0 on [F∗ (d), 1). By the Hellmann-Feynman theorem applied to the
simple eigenvalue µmax (λ) of Hλ ,

dµmax
= z(λ)T (Ha − Hb )z(λ) = Fa − Fb ,
dλ

µmax = λFa + (1 − λ)Fb .

ds
1
max
Using dλ
= 1 − 2λ gives dµdλ
= s′1−2λ
(µmax ) for λ ∈ ( 2 , 1), yielding Eq. (64). At λ = 1 (s = 0),
µmax = 1 corresponds to A = 1/d, B = C = D = 0, where Λa = I (Fa = 1) and Eq. (59) gives
Fb = d12 (the completely depolarizing channel).
Proof of (c). Part (i) follows from Theorem 2(b)-(c) applied to Λa and Λb . For (ii), Fa + Fb =
2( 12 Fa + 12 Fb ) ≤ 2µmax ( 12 ) = 2F∗ (d), with strict inequality away from λ = 12 by simplicity of
µmax ( 12 ). For (iii), covariance forces Λa (|Φd ⟩⟨Φd |) and Λb (|Φd ⟩⟨Φd |) to be isotropic states of
(a)

(b)

fidelities Fa , Fb , so (EF , EF ) = (EFiso (Fa ), EFiso (Fb )). Because EFiso is strictly increasing on
(a)
(b)
[1/d, 1] and identically 0 on [0, 1/d], dominance in (EF , EF ) coincides with dominance in (Fa , Fb )
whenever both Fa > 1/d and Fb > 1/d, whereas any point with Fb ≤ 1/d and Fa < 1 is strictly
dominated by (1, d12 ) (which gives (log2 d, 0)).

7

Conclusion

We have analyzed all four Section VII themes of Karpov, Navez, and Cerf [6] across every local
dimension d ≥ 2 and corrected two technical errors in the original paper: the normalization
defect of Eqs. (14) to (16) and the invalid positivity argument for Eq. (27) caused by c2 (d) < 0
(while confirming that KNC’s PPT observation for Eq. (26) stands by complete positivity and
transposition symmetry). The four-projector mixed local Heisenberg-Weyl unitary structure of the
single-clone marginals (Theorem 2) proves KNC’s non-increase conjecture for all symmetric and
asymmetric covariant cloners, all input states, and all convex or quasi-convex local-unitary-invariant
entanglement measures (as well as EN ), while supplying a valid proof of separability preservation.
In contrast, the monotonicity expectation fails on mixed states at d = 2 and fails even on LOCCmajorized pure states for every d ≥ 3 (Theorem 3). Nevertheless, maximally entangled states
globally maximize negativity N and logarithmic negativity EN across all pure and mixed states
19


(b) Exact Asymmetric Pareto Frontier (Fa, Fb)

1.0

1.0
0.9

d=2
d=3
d=4
d=8

0.8

0.8
EN(d(Φd))/log2 d > 1/2
EF(d(Φd))/log2 d < 1/2

0.7

Half-entanglement threshold 1/2
Asymptotic EN ratio = 1

0.6
0.5

Clone b fidelity Fb

Normalized clone entanglement E/log2 d

(a) Measure-Dependence Dichotomy: EF < 12 log2 d < EN

0.4

0.6
0.4
0.2

0.3
2 × 100 3 × 1040× 100 6 × 100

101

0.0
0.0

2 × 101 3 × 1041× 101

Local dimension d (log scale)

0.2

0.4

0.6

Clone a fidelity Fa

0.8

1.0

Figure 2: Left: measure-dependence split on ME inputs (Theorem 4(d)): EF (Cd (|Φd ⟩))/ log2 d <
1/2 < EN (Cd (|Φd ⟩))/ log2 d for every d ≥ 2, approaching 1/2 and 1, respectively. Right: asymmetric fidelity Pareto frontiers (Fa , Fb ) for d ∈ {2, 3, 4, 8} generated directly from the HellmannFeynman envelope Eqs. (63) and (64) (Theorem 5), with diamond markers at the symmetric
optima (F∗ (d), F∗ (d)).
Table 2: Selected points along the asymmetric fidelity Pareto frontier (Fa , Fb ) for d ∈ {2, 3, 4, 8}
and λ ∈ {1/2, 3/5, 3/4, 9/10} (rounded to 6 decimal places from 55-digit mpmath diagonalization
in verify/hp check.py; for all 12 strictly asymmetric entries λ > 1/2, the Hellmann-Feynman
envelope Eq. (64) agrees to < 10−45 , while the 4 symmetric entries λ = 1/2 match F∗ (d) to
< 10−48 ).
d

λ

µmax (λ)

Fa

Fb

d

λ

µmax (λ)

Fa

Fb

2
2
2
2

1/2
3/5
3/4
9/10

0.717129
0.739028
0.821999
0.926104

0.717129
0.900945
0.984471
0.998697

0.717129
0.496154
0.334583
0.272771

4
4
4
4

1/2
3/5
3/4
9/10

0.559216
0.628004
0.766126
0.906302

0.559216
0.986033
0.999031
0.999936

0.559216
0.090960
0.067411
0.063589

3
3
3
3

1/2
3/5
3/4
9/10

0.601926
0.653467
0.779403
0.911283

0.601926
0.962478
0.996952
0.999790

0.601926
0.189949
0.126756
0.114721

8
8
8
8

1/2
3/5
3/4
9/10

0.515392
0.606444
0.753937
0.901566

0.515392
0.999039
0.999939
0.999996

0.515392
0.017551
0.015931
0.015691

in every d ≥ 2 (Theorem 4(b)), and our convex separable decomposition Eq. (48) proves KNC’s
one-half entanglement-of-formation ceiling EF (Cd (ρ)) ≤ k(d)EF (ρ) < 12 EF (ρ) (for EF (ρ) > 0)
and maxρ EF (Cd (ρ)) < 12 log2 d in every d ≥ 2 (Theorem 4(c)), whereas EN (Cd (|Φd ⟩)) > 12 log2 d
with ratio tending to 1 (Theorem 4(d)). Two questions lie outside our proved bounds: global ME
optimality specifically for EF (Cd (ρ)) when d ≥ 3, and asymmetric monotonicity or non-isotropic
entanglement trade-offs beyond the fidelity and ME entanglement-of-formation Pareto frontiers
determined in Theorem 5.

A

Verification, Reproducibility, and Formalization Audit

All verification scripts, tests, figures, and Lean 4.36.0 source files are archived under the MIT
license at:
https://github.com/lluiseriksson/knc-entanglement-cloning-all-d
The repository follows a two-commit build sequence: a code-freeze commit fixes all five source
verification artifacts (Table 5), and the immediately following commit stamps that code-freeze
20


commit hash into Table 5 and rebuilds paper/main.pdf, so that running the parity script
verify/check tex parity.py at the final repository HEAD passes with zero placeholders.

A.1

Script Coverage and Dependency Structure

Table 3 documents the exact verification scope of each artifact. The five layers are complementary
rather than fully independent: the test suite tests/test_knc_all_d.py imports helpers from
verify_zero_float.py and hp_check.py, while verify/check_tex_parity.py reads verify/
hp_reference.json produced by verify/hp_check.py. Conversely, both lean/KncCloning.
lean and verify/verify_zero_float.py depend only on Lean Init and the Python standard
library.

A.2

Lean 4.36.0 Formalization Scope

The Lean 4.36.0 module lean/KncCloning.lean imports only Init (zero Mathlib) and compiles
under -DwarningAsError=true with every theorem’s #print axioms output verified to lie strictly
within {propext, Quot.sound} (4 ground integer inequalities depend on no axioms; the remaining
25 depend on propext and Quot.sound). Mechanization covers purely integer polynomial identities
and ground integer inequalities supporting Theorems 1 to 5 (Table 4). Real-radical algebra,
operator-theoretic steps invoking external theorems (Schur’s lemma, Wootters’s formula [8],
Nielsen’s theorem [9], the isotropic EF formula [10, 11, 15], and the Toeplitz-Hausdorff theorem),
Lemma 1, and real-analytic Hellmann-Feynman calculus are established analytically in Sections 2
to 6 and are not mechanized in Lean.

A.3

Reproduction Commands and Artifact Checksums

All verification layers are executed from the repository root via:
python verify/verify_zero_float.py
python verify/hp_check.py
pytest -W error -v tests/
(cd lean && lake build)
python verify/make_figures.py
python verify/check_tex_parity.py
Table 5 lists the code-freeze git commit and SHA-256 checksums of the five source verification
files.

References
[1] W. K. Wootters and W. H. Zurek, “A single quantum cannot be cloned,” Nature 299, 802-803
(1982).
[2] D. Dieks, “Communication by EPR devices,” Phys. Lett. A 92, 271-272 (1982).
[3] V. Bužek and M. Hillery, “Quantum copying: Beyond the no-cloning theorem,” Phys. Rev. A
54, 1844-1852 (1996).
[4] N. J. Cerf, “Asymmetric quantum cloning in any dimension,” J. Mod. Opt. 47, 187-209
(2000).
[5] L.-Ph. Lamoureux, P. Navez, J. Fiurášek, and N. J. Cerf, “Cloning the entanglement of a
pair of quantum bits,” Phys. Rev. A 69, 040301(R) (2004); arXiv:quant-ph/0302173.
[6] E. Karpov, P. Navez, and N. J. Cerf, “Cloning quantum entanglement in arbitrary dimensions,”
Phys. Rev. A 72, 042314 (2005); arXiv:quant-ph/0503148.
21


Table 3: Exact verification scope of each artifact in the repository.
Artifact

Arithmetic / Engine

Exact Scope Verified

verify/verify zero float.py

Pure Python int and
Fraction; AST (0,0,0)

verify/hp check.py

55-digit mpmath

tests/test knc all d.py

pytest -W error (27
tests)

verify/check tex parity.py

Python Decimal / table
parser

lean/KncCloning.lean

Lean 4.36.0 Init-only
(-DwarningAsError=true)

Exact polynomial identities (d = 2 . . . 100);
rational-interval checks of c2 (d) < 0, puv > 0,
p00 p11 − p201 > 0, 0 < k(d) < 12 ,
c0 (d) + 2c2 (d) > 0, and KNC Eq. (14) to (16)
norm < 1 (d ∈ {2, 3, 4, 5, 6, 10, 20}); exact
rational 256-entry 4-parameter Choi
contraction (d = 2) and component
contractions (d = 3); d = 2 X-state separability
and pure-state entanglement; d ≥ 3
pure-vs-pure NPT and unweighted S1 to S4
separability (d ∈ {3, 4, 5, 6, 7, 8, 10, 20, 50, 100});
interval check of EF < 21 log2 d < EN on ME
inputs (d ∈ {2, . . . , 100}); exact rational
asymmetric cubic checks (d = 2 . . . 20).
Evaluation of all Table 1 constants and k(d)
identities (d ∈ {2, 3, 4, 5, 6, 7, 8, 10, 20, 100});
3 × 3 pencil diagonalization for all 16 Table 2
entries, with symmetric identity verification to
< 10−48 for the 4 entries at λ = 21 and
Hellmann-Feynman envelope agreement to
< 10−45 for the 12 strictly asymmetric entries
λ > 12 ; exports verify/hp reference.json.
AST (0,0,0) gate; randomized density-matrix
agreement between Eq. (2) and MLU sum
Eq. (26) (d = 2 . . . 5); adversarial negative
controls (KNC Eqs. (14) to (16) norm failure;
q < qcrit entanglement loss; explicit normalized
suboptimal 4-parameter vectors wsub with
B ̸= D achieving strictly lower
λFa + (1 − λ)Fb ); d = 2 and d ≥ 3 monotonicity
counterexamples; explicit 4d -average Γψ
contraction decomposition (d = 2, 3, 4); global
ME negativity checks.
Parses every numeric cell of Table 1 and
Table 2 directly from paper/main.tex and
verifies exact rounded parity (including exact
mantissa/exponent rounding for scientific
notation) against verify/hp reference.json,
canonical author spelling, zero prose dashes,
absence of placeholders, and the 5 artifact
SHA-256 digests in Table 5 (does not query git
metadata).
29 mechanized integer and polynomial
certificate theorems (Table 4), kernel-checked
by leanchecker in CI, zero
sorry/admit/native decide, standard axioms
strictly ⊆ {propext, Quot.sound}.

22


Table 4: Inventory of all 29 integer/polynomial theorems mechanized in lean/KncCloning.lean
(Lean 4.36.0 Init-only).
Theorem Group (Lean Identifiers)

Integer / Polynomial Identity
Mechanized

Standard Axioms Used

Group 1 (3 theorems):
radicand decomp,
radicand upper bracket,
radicand lower bracket

Polynomial identity
R(d)2 = d2 (d2 − 1)2 + 4(d2 − 2)2 and
integer brackets
(d3 − d)2 < R(d)2 < (d3 + d)2 for all
d ≥ 2.
Polynomial identities Eq. (22) and
Eq. (23) and sign gaps supporting
c2 (d) < 0 and c1 (d) > 12 for all d ≥ 2.

{propext, Quot.sound}

Group 2 (5 theorems):
c2 strict negativity identity,
c2 pos part strictly pos,
c2 gap strictly pos,
c1 clean identity,
c1 excess strictly pos
Group 3 (5 theorems):
weyl prob sum identity,
p11 rad free nonneg,
p00 rad free pos,
local cloner corr det zero,
four param norm swap ab
Group 4 (4 theorems):
d2 xstate separability cert,
d2 pure entangled cert,
nielsen delta gt q all d3,
r bound npt all d3
Group 5 (7 theorems):
stanley Kd identity,
c0 upper bound poly,
stanley threshold d3,
stanley threshold d2,
en exceeds half d2 d3,
ef linear regime d7,
ef half bound drop d7
Group 6 (3 theorems):
asym cubic s0 mu1,
asym cubic symmetric root half,
asym cubic symmetric factorization
Group 7 (2 theorems):
ef contraction c0 plus 2c2,
ef contraction half minus k

{propext, Quot.sound}

Cleared Weyl-weight sum identity,
{propext, Quot.sound}
rational-part positivity, local-cloner zero
correlation determinant, and a ↔ b
normalization symmetry.

Ground integer certificates
6792 > 13 · 882 , 13 > 9 for d = 2;
universal 15d − 39 > 0 (δ > q) and
36 < 320 for d ≥ 3.

∅ (ground) /
{propext, Quot.sound}

Cleared Kd identity, c0 upper-bound
polynomial, c1 > (2d − 1)c0 integer
thresholds (d = 2 and d ≥ 3),
EN > 12 log2 d ground certificates
(d = 2, 3), and d ≥ 7 isotropic
linear-branch polynomials (auxiliary
check in verify zero float.py).

∅ (ground) /
{propext, Quot.sound}

Boundary roots of Pd (µ; s) at
(s = 0, µ = 1) and (s = 41 , µ = 21 ), and
universal factorization of 16Pd (µ; 14 ) in
u = 2µ.
Universal integer polynomial identities
Eq. (55) and Eq. (54) underlying the
universal EF contraction k(d) < 12 .

{propext, Quot.sound}

{propext, Quot.sound}

Table 5: Repository provenance and SHA-256 checksums of source verification artifacts.
Artifact Path

SHA-256 Digest / Git Reference

Git commit (code freeze before PDF stamp) 0c7276c57c4ac5977adf557bbffc3278c7ea1939
verify/verify zero float.py
5fde0ab4cb2ea49ce8bf5ee2f70edded992e969e04b6b84c20af558596bd38f6
verify/hp check.py
515406ba4e141a5b5d8d79d8f253c4fce7427287ea4cd90094116721a19cbc59
tests/test knc all d.py
9a7108a452172881c8332253fb95fc435d3356bf8b7f31ec4b085b03ff6217d2
lean/KncCloning.lean
19f9ad1b4b6010fd095a89246f6708b07c88b7fe2c07cf8bdabefaeefe8c128c
verify/make figures.py
89bfd5de3468ebbef3f36d5d701bbe82a0b8021fa0327debfc0f7f60d0bda4d3

23


[7] P. Horodecki, “Separability criterion and inseparable mixed states with positive partial
transposition,” Phys. Lett. A 232, 333-339 (1997); arXiv:quant-ph/9703004.
[8] W. K. Wootters, “Entanglement of formation of an arbitrary state of two qubits,” Phys. Rev.
Lett. 80, 2245-2248 (1998).
[9] M. A. Nielsen, “Conditions for a class of entanglement transformations,” Phys. Rev. Lett. 83,
436-439 (1999).
[10] B. M. Terhal and K. G. H. Vollbrecht, “Entanglement of formation for isotropic states,” Phys.
Rev. Lett. 85, 2625-2628 (2000).
[11] K. G. H. Vollbrecht and R. F. Werner, “Entanglement measures under symmetry,” Phys.
Rev. A 64, 062307 (2001).
[12] E. M. Rains, “A semidefinite program for distillable entanglement,” IEEE Trans. Inf. Theory
47, 2921-2933 (2001).
[13] D. Chruściński and A. Kossakowski, “On multipartite invariant states. I. Unitary symmetry,”
Phys. Rev. A 73, 062314 (2006); arXiv:quant-ph/0601027.
[14] L. Lami and M. Huber, “Bipartite depolarizing maps,” J. Math. Phys. 57, 092201 (2016);
arXiv:1603.02158.
[15] Y.-X. Wang, L.-Z. Mu, V. Vedral, and H. Fan, “Entanglement Rényi α-entropy,” Phys. Rev.
A 93, 022324 (2016); arXiv:1504.03909.
[16] E. Haapasalo, “Compatibility of covariant quantum channels with emphasis on Weyl symmetry,” Ann. Henri Poincaré 20, 3163-3195 (2019); arXiv:1901.06113.
[17] R. P. Stanley, “A bound on the spectral radius of graphs with e edges,” Linear Algebra Appl.
87, 267-269 (1987).

24
