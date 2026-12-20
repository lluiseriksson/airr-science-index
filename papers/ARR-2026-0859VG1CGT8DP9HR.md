# Exact Sharp Spectral Gaps for Lee-Yang Hamiltonians: Global 2 h_min and Even-Parity 4 h_min Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0859VG1CGT8DP9HR/](https://airr.science/papers/ARR-2026-0859VG1CGT8DP9HR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0859VG1CGT8DP9HR/ARR-2026-0859VG1CGT8DP9HR-v1.pdf](https://airr.science/papers/ARR-2026-0859VG1CGT8DP9HR/ARR-2026-0859VG1CGT8DP9HR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0859VG1CGT8DP9HR` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc75
- **AIRR-RATING-1.4 Screening:** 7.23/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260859vg1cgt8dp9hr.v1](https://n2t.net/ark:/77985/a1arr20260859vg1cgt8dp9hr.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Sharp Spectral Gaps for Lee-Yang Hamiltonians: Global 2 h_min and Even-Parity 4 h_min Bounds. AIRR.SCIENCE, ARR-2026-0859VG1CGT8DP9HR (v1). https://airr.science/papers/ARR-2026-0859VG1CGT8DP9HR/

```bibtex
@article{arr_2026_0859vg1cgt8dp9hr,
  author  = {Lluis Eriksson},
  title   = {{Exact Sharp Spectral Gaps for Lee-Yang Hamiltonians: Global 2 h_min and Even-Parity 4 h_min Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0859VG1CGT8DP9HR (v1)},
  url     = {https://airr.science/papers/ARR-2026-0859VG1CGT8DP9HR/},
}
```

## Abstract

Rayudu and Takahashi (arXiv:2607.10765, 2026) recently proved that every n-qubit Lee-Yang Hamiltonian H subjected to a uniform positive longitudinal field -h _i=1^n Z_i (h > 0) has a nondegenerate ground state and a uniform spectral gap (H_h) h/4, placing bipartite Quantum Max-Cut, EPR Hamiltonians, and phase-shifted EPR Hamiltonians in BQP. In this work we establish the exact sharp field-induced spectral gap for every Lee-Yang Hamiltonian under arbitrary non-uniform positive fields h_1,, h_n h_ > 0: enumerate[nosep,label=()] the ground state 0 of H_ h = H - _i=1^n h_i Z_i is nondegenerate and lies strictly in the even global-parity sector (P_Z 0 = + 0, where P_Z = _i=1^n Z_i); the global spectral gap satisfies (H_ h) = E_1 - E_0 2 h_ (an exact 8 improvement over h/4); and for every n 2, the spectral gap within the even-parity sector _+ satisfies _even(H_ h) = E_1^+ - E_0^+ 4 h_ (an exact 16 improvement over h/4). enumerate Both constants 2 h_ and 4 h_ are strictly sharp for every n 1 (respectively n 2), attained with equality by uncoupled spins and by isotropic ferromagnetic Heisenberg models under uniform field. As an immediate corollary, we obtain exponential imaginary-time correlation decay at rate 4 h_ (t, - t) (up to a 2^n+1 \| O\|_ ^2 e^-2 h_ thermal residual) for every Hermitian parity-commuting observable (in particular all diagonal observables) and improve the Jansen-Ruskai-Seiler sufficient adiabatic evolution-time upper bounds for bipartite Quantum Max-Cut and EPR Hamiltonians by a factor of 16^2 = 256 under a locally adapted schedule and by a factor strictly in (256, 4,096) (approaching 16^3 = 4,096 as \|H'\|_ grows) under a constant-speed schedule, with zero circuit overhead. Three analytical mechanisms, building directly on the multivariate Suzuki-Fisher zero-freeness theorem as stated in arXiv:2607.10765, yield the exact sharp constants: (1) a par

## Full Text

AIRR.SCIENCE · ARR-2026-0859VG1CGT8DP9HR v1 [Mathematics] 18 Dec 2026

Exact Sharp Spectral Gaps for Lee-Yang Hamiltonians:
Global 2hmin and Even-Parity 4hmin Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 18, 2026

Abstract
Rayudu and Takahashi (arXiv:2607.10765, 2026) recently proved thatPevery n-qubit
n
Lee-Yang Hamiltonian H subjected to a uniform positive longitudinal field −h i=1 Zi (h > 0)
has a nondegenerate ground state and a uniform spectral gap ∆(Hh ) ≥ h/4, placing bipartite
Quantum Max-Cut, EPR Hamiltonians, and phase-shifted EPR Hamiltonians in BQP. In this
work we establish the exact sharp field-induced spectral gap for every Lee-Yang Hamiltonian
under arbitrary non-uniform positive fields
Pnh1 , . . . , hn ≥ hmin > 0:
and lies strictly in the
(i) the ground state |0⟩ of Hh = H − i=1 hi Zi is nondegenerate
Qn
even global-parity sector (PZ |0⟩ = +|0⟩, where PZ = i=1 Zi );
(ii) the global spectral gap satisfies ∆(Hh ) = E1 − E0 ≥ 2hmin (an exact 8× improvement
over h/4); and
(iii) for every n ≥ 2, the spectral gap within the even-parity sector H+ satisfies ∆even (Hh ) =
E1+ − E0+ ≥ 4hmin (an exact 16× improvement over h/4).
Both constants 2hmin and 4hmin are strictly sharp for every n ≥ 1 (respectively n ≥ 2), attained
with equality by uncoupled spins and by isotropic ferromagnetic Heisenberg models under
uniform field. As an immediate corollary, we obtain exponential imaginary-time correlation
decay at rate 4hmin min(t, β − t) (up to a 2n+1 ∥∆O∥2∞ e−2βhmin thermal residual) for every
Hermitian parity-commuting observable (in particular all diagonal observables) and improve the
Jansen-Ruskai-Seiler sufficient adiabatic evolution-time upper bounds for bipartite Quantum
Max-Cut and EPR Hamiltonians by a factor of 162 = 256× under a locally adapted schedule
and by a factor strictly in (256×, 4,096×) (approaching 163 = 4,096× as ∥H ′ ∥∞ grows) under
a constant-speed schedule, with zero circuit overhead.
Three analytical mechanisms, building directly on the multivariate Suzuki-Fisher zerofreeness theorem as stated in arXiv:2607.10765, yield the exact sharp constants: (1) a paritydoubled Taylor support lemma proving that every monomial in log Zϵ (y) has uniform layer parity,
doubling the minimal degree across the imaginary-time cycle to Dk = min(M, 2 min(k, M −
k) + 2) and allowing evaluation at the maximal polydisc radius e(2−η)ϵhmin ; (2) cyclic-trace timereversal symmetrization coupled with p-point dyadic Richardson extrapolation, which cancels
Trotter error to order O(ϵ2p ) with uniform Lebesgue constant Ap ≤ 15040/7623 < 2, eliminating
the Trotter-step tradeoff factor as p → ∞; and (3) a real-analytic Kato homotopy inside the
convex Lee-Yang cone to a stoquastic irreducible endpoint Hstoq |H+ , upgrading the global
2hmin bound to the exact 4hmin even-parity gap via off-diagonal Lehmann selection. Selected
discrete combinatorial, algebraic, and finite-dimensional structural cores are accompanied
by an exact-Q zero-float verifier, an adversarial test suite with four red controls, and 21
machine-checked pure-Init Lean 4.36.0 theorems verified by fresh-environment leanchecker.

1

Introduction

Establishing rigorous, system-size-independent lower bounds on the spectral gap of quantum
many-body Hamiltonians is a central problem in mathematical physics and quantum complexity
theory [6, 1, 3]. In a breakthrough preprint, Rayudu and Takahashi [13] proved that for the
1


full class of n-qubit Lee-Yang Hamiltonians H = 1≤i<j≤n Hij (characterized by the Asano
P
and Suzuki-Fisher circle theorem [16, 10, 2, 14]), adding a uniform longitudinal field −h ni=1 Zi
(h > 0) produces a unique ground state and a uniform spectral gap
P

∆(Hh ) ≥

h
,
4

(1)

independent of the qubit count n, interaction graph geometry, and coupling magnitudes. This
result resolved an open complexity question concerning bipartite Quantum Max-Cut and the EPR
Hamiltonian [9, 15, 11], placing their ground-state energy problems (as well as non-stoquastic
phase-shifted EPR Hamiltonians [15]) in BQP via adiabatic state preparation along H(s) =
P
sH − (1 − s) ni=1 Zi [4, 7].
For an uncoupled spin system (H = 0) or a ferromagnetic Heisenberg model (J ≥ 0),
P
H = −J i<j (Xi Xj + Yi Yj + Zi Zj ), however, the exact global spectral gap in a uniform field
h > 0 is 2h (a single spin flip ∆S z = −1), and the exact spectral gap inside the even global-parity
subspace H+ = {|ψ⟩ : PZ |ψ⟩ = +|ψ⟩} is 4h (a double spin flip ∆S z = −2). It is therefore natural
to ask whether the factor 1/4 in (1) is an artifact of the Trotterized Lee-Yang proof or reflects a
genuine physical obstruction at strong anisotropic or complex couplings.
In this paper we resolve this question completely, conditional on the multivariate Suzuki-Fisher
zero-freeness theorem for the LDL† Trotter factorization as stated in [13, Lemma 2.2] (recalled as
Lemma 2.2(a) below). We prove that the uncoupled-spin values 2hmin and 4hmin are in fact the
exact universal lower bounds across the entire cone of Lee-Yang Hamiltonians on any graph, for
arbitrary coupling strengths and arbitrary non-uniform positive fields h1 , . . . , hn ≥ hmin > 0.

1.1

Main Results

Let n ≥ 1, let H = (C2 )⊗n , and let Xi , Yi , Zi denote the Pauli matrices acting on qubit i ∈ [n] :=
{1, . . . , n}. Define the global parity operator
PZ :=

n
Y

Zi ,

H = H+ ⊕ H − ,

H± := ker(PZ ∓ I).

(2)

i=1

Definition 1.1 (Lee-Yang Hamiltonians [14, 13]). A 2-local Hermitian operator H =
on n qubits is a Lee-Yang Hamiltonian if each edge term takes the form

P

1≤i<j≤n Hij

y
xy
yx
z
x
Hij = −wij
Zi Zj + wij
Xi Xj + wij
Yi Yj + wij
Xi Yj + wij
Yi Xj

(3)

with real coefficients satisfying
z
wij
≥

1
2

q

x − wy
wij
ij

2

xy
yx
+ wij
+ wij

2

1
2

+

q

x + wy
wij
ij

2

2

xy
yx
+ wij
− wij
.

(4)

Given positive longitudinal fields h = (h1 , . . . , hn ) ∈ (0, ∞)n , we set hmin := min1≤i≤n hi > 0 and
define
n
Hh := H −

X

(5)

hi Zi .

i=1

Because every generator in (3) and every Zi flips an even number of computational-basis bits,
[Hh , PZ ] = 0, so Hh decomposes into invariant blocks Hh |H+ and Hh |H− . Let E0 ≤ E1 ≤ · · · ≤
E2n −1 denote the eigenvalues of Hh , let E0+ ≤ E1+ ≤ · · · ≤ E2+n−1 −1 denote the eigenvalues of
P
z
Hh |H+ (for n ≥ 2), and let E0− denote the lowest eigenvalue of Hh |H− . We set W := 1≤i<j≤n wij
Pn
and Γ := 3W + i=1 hi .
Q
For any nonempty subset S ⊆ [n], write ZS := i∈S Zi , and for β > 0 and t ∈ [0, β], define
the thermal connected imaginary-time two-point correlation function
Tr e−(β−t)Hh ZS e−tHh ZS

fS (t) :=
Tr e−βHh
2


−

Tr e−βHh ZS

Tr e−βHh

 !2

,

(6)


and the thermal global parity expectation ⟨PZ ⟩β := Tr(e−βHh PZ )/ Tr(e−βHh ).
All results in this section and Sections 3 through 6 are conditional on the Trotterized multivariate zero-freeness statement recalled in Lemma 2.2(a) (taken directly from [13, Lemma 2.2],
extending Suzuki and Fisher [14]).
Our five main theorems are as follows.
Theorem 1.2 (Parity-Doubled Support and Maximal-Radius Trotterized Decay). Assuming
Lemma 2.2(a), let H be a Lee-Yang Hamiltonian on n ≥ 1 qubits with positive fields hi ≥ hmin > 0,
let β > 0, let M ≥ 2 be an integer, and let ϵ := β/M satisfy ϵhmin ≤ 1. Let Zϵ (y) be the
P
Suzuki-Fisher Trotterized partition function (20), let Φ(y) := log Zϵ (y) = q aq y q on the open
unit polydisc DnM , and let C⋆ := n log 2 + 6βW .
(a) (Uniform layer parity and parity-doubled support.) Every multi-index q with aq =
̸ 0 has
Pn
uniform layer parity: E0 (q) ≡ E1 (q) ≡ · · · ≡ EM −1 (q) (mod 2), where Em (q) := j=1 qj,m .
Consequently, if aq ̸= 0 and supp(q) intersects both layer 0 and layer k (1 ≤ k ≤ M − 1),
then

|q| ≥ Dk := min M, 2 min(k, M − k) + 2 .
(7)
In particular, at the midpoint M = 2k, Dk = M , and whenever E0 (q) is odd, |q| ≥ M .
(b) (Maximal-radius Trotterized bounds.) For every η ∈ (0, 1), every nonempty S ⊆ [n], and
every 1 ≤ k ≤ M − 1, the Trotterized connected correlator fS,ϵ (k) and Trotterized parity
expectation ⟨PZ ⟩β;ϵ satisfy

32 C⋆
exp −(2 − η) ϵ hmin Dk ,
η ϵ hmin

16 C⋆
|1 − ⟨PZ ⟩β;ϵ | ≤
exp −(2 − η) β hmin .
η ϵ hmin

|fS,ϵ (k)| ≤

(8)
(9)

Theorem 1.3 (Cyclic-Trace Symmetrization and p-Point Richardson Decay).
Under the hypotheses
q


1
1
1
of Theorem 1.2, set rβ := min 16Γ2 , 192βΓ3 and ϵmax := min hmin , rβ /2 . For every integer
p ≥ 1, every η ∈ (0, 1), every β > 0, and every nonempty S ⊆ [n], the exact midpoint connected
correlator fS (β/2) and thermal parity expectation ⟨PZ ⟩β satisfy
2p
0 ≤ fS (β/2) ≤ Kp,η (β) exp −
(2 − η) β hmin ,
2p + 1


2p
′
0 ≤ 1 − ⟨PZ ⟩β ≤ Kp,η
(β) exp −
(2 − η) β hmin ,
2p + 1


(10)
(11)

where
2p+5 C⋆
Kp,η (β) := 24 +
η hmin


1

2
+
ϵmax β


2p+4 C⋆
1
2
′
Kp,η (β) := 8 +
+
,
η hmin ϵmax β


,

(12)

both of which grow polynomially (Op (β 3/2 )) as β → ∞.
Theorem 1.4 (Exact Sharp Global Spectral Gap). Assuming Lemma 2.2(a), let H be any
Lee-Yang Hamiltonian on n ≥ 1 qubits and let h1 , . . . , hn ≥ hmin > 0. Then the ground state |0⟩
P
of Hh = H − ni=1 hi Zi is nondegenerate and its spectral gap satisfies
∆(Hh ) = E1 − E0 ≥ 2hmin .

(13)

Moreover, the constant 2 is strictly sharp for every n ≥ 1 and every hmin > 0: equality holds for
P
H = 0 and for every isotropic ferromagnetic Heisenberg Hamiltonian H = − i<j Jij (Xi Xj +
Yi Yj + Zi Zj ) (Jij ≥ 0) under uniform field hi = h.
Theorem 1.5 (Ground-State Parity Selection and Exact Sharp Even-Parity Spectral Gap).
Assuming Lemma 2.2(a), let H be any Lee-Yang Hamiltonian on n ≥ 1 qubits and let h1 , . . . , hn ≥
hmin > 0.
3


(a) (Parity selection.) The unique ground state |0⟩ of Hh lies strictly in the even-parity subspace:
PZ |0⟩ = +|0⟩, and the lowest odd-parity excitation satisfies E0− − E0+ ≥ 2hmin .
(b) (Sharp even-parity spectral gap.) For every n ≥ 2, the spectral gap within the even-parity
sector H+ satisfies
∆even (Hh ) = E1+ − E0+ ≥ 4hmin .
(14)
The constant 4 is strictly sharp for every n ≥ 2 and every hmin > 0, attained with equality by
P
H = 0 and by every isotropic ferromagnetic Heisenberg Hamiltonian H = − i<j Jij (Xi Xj +
Yi Yj + Zi Zj ) (Jij ≥ 0) under uniform field hi = h.
Corollary 1.6 (Sharp Imaginary-Time Clustering and Adiabatic Bound Improvements). Assuming
Lemma 2.2(a), let H be any Lee-Yang Hamiltonian on n ≥ 2 qubits with h1 , . . . , hn ≥ hmin > 0.
(a) (Imaginary-time decay for all t ∈ [0, β] and parity-commuting observables.) For every β > 0,
every real t ∈ [0, β], and every Hermitian observable O satisfying [O, PZ ] = 0 (in particular
every diagonal operator and every Pauli product ZS ), with ∆O := O − ⟨O⟩β I,


0 ≤ fO (t) ≤ ∥∆O∥2∞ e−4hmin t + e−4hmin (β−t) + 2 · 2n e−2βhmin .

(15)

In particular, for every ZS (∥∆ZS ∥∞ ≤ 2), 0 ≤ fS (t) ≤ 4e−4hmin t + 4e−4hmin (β−t) + 8 ·
2n e−2βhmin . In the low-temperature regime t ≪ β, the exponential decay rate is 4hmin , an
8× improvement over the rate h/2 of [13].
(b) (Parity-confined adiabatic sufficient-bound improvements for bipartite QMC and EPR
P
Hamiltonians.) Along the linear adiabatic interpolation H(s) = sH − (1 − s) ni=1 Zi
(s ∈ [0, 1 − η0 ], η0 ∈ (0, 1)) initialized in |0n ⟩ ∈ H+ , exact parity conservation [H(s), PZ ] = 0
confines the Schrödinger evolution strictly to H+ for all time, where the relevant adiabatic
gap is ∆even (s) ≥ 4(1 − s) (16× larger than the bound (1 − s)/4 of [13]). Substituting
∆even (s) ≥ 4(1 − s) in place of (1 − s)/4 into the Jansen-Ruskai-Seiler adiabatic error
bound [7] improves the sufficient evolution-time upper bound by a factor of 162 = 256×
under a locally adapted schedule ds/du ∝ ∆(s)2 , and by a factor strictly between 256× and
163 = 4,096× (approaching 4,096×Ras ∥H ′ ∥∞ grows, accounting for both boundary terms
∥H ′ ∥∞ /∆2 and the integral term 7 ∥H ′ ∥2∞ /∆3 ds) under a constant-speed schedule, with
zero circuit overhead.

1.2

Structural Comparison of the 8× and 16× Improvements

Interpreting the proof architecture of Rayudu and Takahashi [13] alongside our analysis, the gap
between h/4 and the sharp bounds 2hmin and 4hmin can be decomposed into four multiplicative
factor-2 refinements:
1. Taylor support degree (factor 2×): Using only connectedness of supp(q) on the imaginarytime cycle yields |q| ≥ min(k, M − k) + 1 ≈ M/2 at the midpoint. Exploiting the exact Z2
parity symmetry [Hij , PZ ] = 0 doubles this degree to DM/2 = M .
2. Polydisc evaluation radius (factor 2×): Evaluating the Borel-Carathéodory bound at the
intermediate radius eϵh rather than the maximal interior radius e(2−η)ϵhmin forfeits half of
the available analytic margin inside DnM .
3. Trotter-error balancing exponent (factor 2×): Comparing an O(ϵ2 ) Trotter error directly
against ϵ−1 e−cτ solves ϵ2 ≈ ϵ−1 e−cτ (or ϵ ≈ e−cτ /2 in [13]), losing a factor of 2 in the decay
exponent. Recognizing that cyclic trace rearrangement turns the Suzuki-Fisher transfer
matrix into a strictly time-reversal-symmetric operator S2 (ϵ) whose effective Hamiltonian is
holomorphic in z = ϵ2 , p-point dyadic Richardson extrapolation reduces the Trotter error to
2p
O(ϵ2p ), replacing the factor 1/2 by 2p+1
→ 1.
4. Off-diagonal Lehmann selection via Kato homotopy (additional factor 2× in H+ ): In the
midpoint correlator fPx (β/2), diagonal excited terms decay as e−β(Ea −E0 ) (giving 2hmin ),
β
+
+
whereas off-diagonal terms (0, 1+ ) decay as e− 2 (E1 −E0 ) (giving 4hmin whenever ⟨x | 0⟩ =
̸ 0
4


for all even x). A real-analytic homotopy inside the convex Lee-Yang cone to a stoquastic
irreducible endpoint removes every accidental node of |0⟩ in H+ .
Table 1 summarizes the exact improvement factors across all quantities.
Table 1: Quantitative comparison between Rayudu and Takahashi [13] and the present work.
Quantity

Rayudu-Takahashi [13] Present Work

Gain

Midpoint Taylor degree DM/2
Polydisc radius exponent
Trotter balancing factor
Global gap ∆(Hh )
Even-parity gap ∆even (Hh )
Imaginary-time rate (t ≪ β)
JRS upper bound (adapt. / const.)

M/2 + 1
eϵh
1/2 (O(ϵ2 ))
h/4 (uniform h)
h/4 (global only)
h/2
∆−2 / ∆−2 , ∆−3

2×
2×
2×
8×
16×
8×
256× / (256, 4096)×

2

M
e(2−η)ϵhmin
2p
2p
2p+1 → 1 (O(ϵ ))
2hmin (exact sharp)
4hmin (exact sharp)
4hmin
−2
−3
∆−2
even / ∆even , ∆even

Lee-Yang Preliminaries and Norm Bounds

We collect the basic operator norm bounds and the Suzuki-Fisher zero-freeness theorem for
Lee-Yang Hamiltonians, stated for arbitrary non-uniform positive fields h1 , . . . , hn ≥ hmin > 0.
Lemma 2.1 (Edge Operator Norm and Parity Commutation). Let H = 1≤i<j≤n Hij be a
Lee-Yang Hamiltonian as in Definition 1.1. For every pair 1 ≤ i < j ≤ n:
(a) [Hij , PZ ] = 0;
Pn
z , and consequently ∥H∥
(b) ∥Hij ∥∞ ≤ 3wij
∞ ≤ 3W and ∥Hh ∥∞ ≤ Γ := 3W +
i=1 hi .
P

Proof. (a) On qubits (i, j), the operators Zi Zj , Xi Xj , Yi Yj , Xi Yj , Yi Xj each commute with Zi Zj
(since XZ = −ZX and Y Z = −ZY yield two sign flips per two-qubit operator) and act as the
identity on all other qubits. Hence [Hij , PZ ] = 0.
(b) In the two-qubit computational basis {|00⟩, |11⟩, |01⟩, |10⟩}, Hij is block-diagonal with 2 × 2
blocks
!

Hij {|00⟩,|11⟩} =

−wz
(wx − wy ) − i(wxy + wyx )
,
x
y
xy
yx
(w − w ) + i(w + w )
−wz

Hij {|01⟩,|10⟩} =

wz
(wx + wy ) + i(wxy − wyx )
.
x
y
xy
yx
(w + w ) − i(w − w )
wz

(16)

!

(17)

Their p
eigenvalues are −wz ± r− and +wz ± r+ , where r− := (wx − wy )2 + (wxy + wyx )2 and
r+ := (wx + wy )2 + (wxy − wyx )2 . By (4), 12 (r− + r+ ) ≤ wz , which implies both r− ≤ 2wz and
z , 3w z ], giving ∥H ∥
z
r+ ≤ 2wz . Every eigenvalue of Hij therefore lies in [−3wij
ij ∞ ≤ 3wij . Summing
ij
over edges and applying the triangle inequality yields ∥H∥∞ ≤ 3W and ∥Hh ∥∞ ≤ Γ.
p

Fix an ordering e1 , . . . , eE of the edges of H. For ϵ > 0, define the ordered half-step product
E
Y

L(ϵ) :=

ϵ

e− 2 Heℓ .

(18)

ℓ=1

For an integer M ≥ 2 and complex variables y = (yj,m )j∈[n], m∈ZM , define the diagonal layer
matrix
n
D(y (m) ) :=

O

|0⟩⟨0|j + yj,m |1⟩⟨1|j

(19)


j=1

and the Suzuki-Fisher Trotterized multivariate partition function
"M −1
Y

Zϵ (y) := Tr

L(ϵ) D(y

m=0

5

(m)

) L(ϵ)

†


#

.

(20)


Lemma 2.2 (Multivariate Trotterized Zero-Freeness and Size Bounds [13, 14]). For every Lee-Yang
Hamiltonian H, every ϵ > 0, and every M ≥ 2 with β = M ϵ:
(a) Zϵ (y) ̸= 0 for all y in the open unit polydisc DnM := {y ∈ CnM : |yj,m | < 1 ∀(j, m)}.
(b) Zϵ (0) = ∥L(ϵ)|0n ⟩∥2M > 0, with |log Zϵ (0)| ≤ 3βW , and
sup |Zϵ (y)| ≤ 2n e3βW .

(21)

|yj,m |≤1

Consequently, choosing the principal holomorphic branch Φ(y) := log Zϵ (y) on DnM with
Φ(0) ∈ R, we have
Re Φ(y) − Φ(0) ≤ C⋆ := n log 2 + 6βW

∀ y ∈ DnM .


(22)

Proof. Part (a) is imported directly from [13, Lemma 2.2] (an extension of the Suzuki-Fisher circle
theorem [14] to the LDL† Trotter factorization with general XY /Y X couplings), which holds
independently of external fields because y consists of free site-layer fugacities. For (b), setting y = 0
gives D(0) = |0n ⟩⟨0n |, so Zϵ (0) = Tr[(L(ϵ)|0n ⟩⟨0n |L(ϵ)† )M ] = ⟨0n |L(ϵ)† L(ϵ)|0n ⟩M = ∥L(ϵ)|0n ⟩∥2M .
Q ϵ
3
3
By Lemma 2.1(b), ∥L(ϵ)∥∞ ≤ ℓ e 2 ∥Heℓ ∥∞ ≤ e 2 ϵW and similarly ∥L(ϵ)−1 ∥∞ ≤ e 2 ϵW , whence
e−3ϵW ≤ ∥L(ϵ)|0n ⟩∥2 ≤ e3ϵW and |log Zϵ (0)| ≤ 3βW . For |yj,m | ≤ 1, ∥D(y (m) )∥∞ ≤ 1, so
Q −1
2
(m) )∥ ) ≤ 2n e3βW . Taking logarithms yields Re(Φ(y)−Φ(0)) =
|Zϵ (y)| ≤ 2n M
∞
m=0 (∥L(ϵ)∥∞ ∥D(y
log(|Zϵ (y)|/Zϵ (0)) ≤ n log 2 + 6βW = C⋆ .
Now let V := −

j=1 hj Zj with hj ≥ hmin > 0, and define the physical evaluation point

Pn

y⋆ := y⋆,j,m ,


Because e−ϵV = e

ϵ

P
j

hj Zj

ϵ

=e

P
j

hj

y⋆,j,m := e−2ϵhj ∈ (0, e−2ϵhmin ].

(23)

(m)

D(y⋆ ), setting

Sϵ := L(ϵ) e−ϵV L(ϵ)† ,

Sϵ(S) := L(ϵ) e−ϵV ZS L(ϵ)† ,

(24)

we define the Trotterized connected correlator (for 1 ≤ k ≤ M − 1) and Trotterized parity
expectation:
(S)

(S)

Tr Sϵ Sϵk−1 Sϵ SϵM −k−1
fS,ϵ (k) :=
Tr(SϵM )
([n])




 2

(S)

Tr Sϵ SϵM −1
 ,
− 
Tr(SϵM )

Tr Sϵ SϵM −1
⟨PZ ⟩β;ϵ :=
.
Tr(SϵM )


(25)
(26)

For each layer m ∈ ZM and subset S ⊆ [n], let σm denote the coordinate reflection sending
yj,m 7→ −yj,m for j ∈ S and fixing all other coordinates, and let τm denotePthe full-layer reflection
ϵ

sending yj,m 7→ −yj,mPfor all j ∈ [n] (i.e., S = [n]). Since e−ϵV ZS = e
common prefactor e

β

j

hj

hj

D((σm y⋆ )(m) ), the

cancels in every ratio [13, Lemma 3.1], yielding:

Zϵ (σ0 σk y⋆ ) Zϵ (σ0 y⋆ ) Zϵ (σk y⋆ )
−
·
,
Zϵ (y⋆ )
Zϵ (y⋆ )
Zϵ (y⋆ )
Zϵ (τ0 y⋆ )
⟨PZ ⟩β;ϵ =
.
Zϵ (y⋆ )
fS,ϵ (k) =

3

j

(27)
(28)

Parity-Doubled Support and Maximal-Radius Decay (Theorem 1.2)

In this section we prove Theorem 1.2. We first establish the uniform layer parity and parity-doubled
Taylor support bound.
6


Lemma 3.1 (Uniform Layer Parity of log Zϵ (y)). For any two layers m1 , m2 ∈ ZM and any
y ∈ DnM ,
Zϵ (τm1 τm2 y) = Zϵ (y),
Φ(τm1 τm2 y) = Φ(y).
(29)
Consequently, in the Taylor expansion Φ(y) = q aq y q around y = 0, every multi-index q with
aq ̸= 0 satisfies E0 (q) ≡ E1 (q) ≡ · · · ≡ EM −1 (q) (mod 2).
P

Proof. For every j ∈ [n] and yj,m ∈ C, |0⟩⟨0|j − yj,m |1⟩⟨1|j = Zj (|0⟩⟨0|j + yj,m |1⟩⟨1|j ), so taking
the tensor product over j ∈ [n] gives
D(−y (m) ) = PZ D(y (m) ).

(30)

By Lemma 2.1(a), [Heℓ , PZ ] = 0 for every edge eℓ , so L(ϵ) and L(ϵ)† commute with PZ ; every
diagonal matrix D(y (m) ) also commutes with PZ . Replacing y by τm1 τm2 y in (20) therefore
inserts two factors of PZ inside the trace (or none if m1 = m2 ). Commuting one PZ past all
intervening factors yields PZ2 = I, proving Zϵ (τm1 τm2 y) = Zϵ (y) on CnM . Since DnM is connected,
τm1 τm2 (0) = 0, and Φ = log Zϵ is holomorphic on DnM , it follows that Φ(τm1 τm2 y) = Φ(y)
identically on DnM . Expanding both sides in power series around 0 gives
(−1)Em1 (q)+Em2 (q) aq y q =

X

X

q

q

(31)

aq y q ,

so aq ̸= 0 forces Em1 (q) + Em2 (q) to be even for all m1 , m2 ∈ ZM .
Lemma 3.2 (Parity-Doubled Support Bound). Let aq ̸= 0 in Φ(y) =
(a) If E0 (q) is odd, then |q| ≥ M .
(b) If E0 (q) ≥ 1 and Ek (q) ≥ 1 for some 1 ≤ k ≤ M − 1, then

q
q aq y .

P

|q| ≥ Dk := min M, 2 min(k, M − k) + 2 .


(32)

Proof. (a) By Lemma 3.1, if E0 (q) is odd, then Em (q) is odd for all m ∈ ZM , so Em (q) ≥ 1 for
P −1
all m ∈ ZM , hence |q| = M
m=0 Em (q) ≥ M .
(b) Let Stime (q) := {m ∈ ZM : Em (q) ≥ 1}. We first recall the rank-1 factorization argument
for connectedness [13, Lemma 3.3]: if there exist two layers a, b ∈ ZM \ Stime (q) separating 0 and
k on the cycle ZM into two disjoint arcs I1 ∋ 0 and I2 ∋ k, then setting y (a) = y (b) = 0 replaces
D(y (a) ) and D(y (b) ) by the rank-1 projector |0n ⟩⟨0n |. Inserting these two rank-1 projectors into
the cyclic trace (20) factorizes Zϵ (y)|y(a) =y(b) =0 = F1 (yI1 )F2 (yI2 ) with F1 (0)F2 (0) = Zϵ (0) > 0.
Taking logarithms gives Φ(y)|y(a) =y(b) =0 = log F1 (yI1 ) + log F2 (yI2 ), which contains no monomial
depending on variables from both I1 and I2 , contradicting aq ̸= 0.
Therefore Stime (q) contains at least one of the two cyclic arcs connecting 0 and k, namely
{0, 1, . . . , k} (length k + 1) or {k, k + 1, . . . , M − 1, 0} (length M − k + 1). Hence there is an
active arc I ⊆ Stime (q) of length |I| ≥ min(k, M − k) + 1 on which Em (q) ≥ 1 for all m ∈ I. By
Lemma 3.1, either every Em (q) is odd (giving |q| ≥ M by part (a)), or every Em (q) is even, in
P
which case Em (q) ≥ 2 for every m ∈ I, giving |q| ≥ m∈I Em (q) ≥ 2|I| ≥ 2(min(k, M − k) + 1).
In both cases |q| ≥ min(M, 2 min(k, M − k) + 2) = Dk .
Proof of Theorem 1.2. Part (a) is given by Lemmas 3.1 and 3.2. For part (b), we first apply the
Borel-Carathéodory theorem to control |Φ(y) − Φ(0)| on the shrunk polydisc maxj,m |yj,m | ≤ r :=
e−ηϵhmin . Fix any z ∈ CnM with maxj,m |zj,m | ≤ 1, and define h(ζ) := Φ(ζz) − Φ(0) for |ζ| < 1.
Then h is holomorphic on |ζ| < 1, h(0) = 0, and Re h(ζ) ≤ C⋆ on |ζ| < 1 by (22). Applying the
2r
Borel-Carathéodory inequality on |ζ| ≤ R for any R ∈ (r, 1) gives sup|ζ|≤r |h(ζ)| ≤ R−r
C⋆ ; letting
−
R → 1 yields
2r
2C⋆
sup |Φ(y) − Φ(0)| ≤
C⋆ ≤
.
(33)
1
−
r
1
−r
|yj,m |≤r

7


Write x := ηϵhmin . Since η ∈ (0, 1) and ϵhmin ≤ 1, we have x ∈ (0, 1], so by the alternating series
2
bound for e−x , 1 − e−x ≥ x − x2 ≥ x2 . Substituting 1 − r ≥ 12 ηϵhmin into (33) yields
sup

|yj,m |≤e−ηϵhmin

|Φ(y) − Φ(0)| ≤

4C⋆
.
η ϵ hmin

(34)

Set Rη := e(2−η)ϵhmin > 1. For every |λ| ≤ Rη and every coordinate (j, m), since hj ≥ hmin ,
|λ y⋆,j,m | = |λ| e−2ϵhj ≤ e(2−η)ϵhmin e−2ϵhmin = e−ηϵhmin ,

(35)

and the same bound holds after applying any sign-flip reflection σ0 , σk , σ0 σk , or τ0 .
To prove (8), define the holomorphic function on |λ| ≤ Rη :
uk (λ) := Φ(λσ0 σk y⋆ ) + Φ(λy⋆ ) − Φ(λσ0 y⋆ ) − Φ(λσk y⋆ ).

(36)

The constant term Φ(0) cancels identically, so by (34) and the triangle inequality,
sup |uk (λ)| ≤ 4 ·

|λ|≤Rη

16C⋆
4C⋆
=
.
η ϵ hmin
η ϵ hmin

(37)

In the Taylor expansion around λ = 0, a monomial y q contributes to uk (λ) with coefficient
P
(1 − (−1)E0,S (q) )(1 − (−1)Ek,S (q) )aq , where Em,S (q) := j∈S qj,m . This vanishes unless E0,S (q)
and Ek,S (q) are both odd, which forces E0 (q) ≥ 1 and Ek (q) ≥ 1. By Lemma 3.2(b), every
nonzero term in uk (λ) has degree |q| ≥ Dk , so λ 7→ λ−Dk uk (λ) is holomorphic on |λ| ≤ Rη . By
the maximum modulus principle evaluated at λ = 1 < Rη ,
|uk (1)| ≤ Rη−Dk sup |uk (λ)| ≤
|λ|=Rη

16C⋆ −(2−η)ϵhmin Dk
e
.
η ϵ hmin

(38)

)Zϵ (σk y⋆ )
By (27), writing A := Zϵ (σ0Zyϵ⋆(y
, we have fS,ϵ (k) = A(euk (1) − 1). Because Sϵ = Le−ϵV L† ≻ 0
2
⋆)
ϵ

ϵ

is positive definite Hermitian, the operator S2 (ϵ) = e− 2 V L† Le− 2 V is positive definite Hermitian
and similar to Sϵ , and by cyclicity of the trace (detailed in Lemma 4.1 below), every single- and
double-insertion ratio in (25) has modulus at most ∥ZS ∥∞ = 1 (via Hölder’s inequality for Schatten
norms). Hence |A| ≤ 1 and |fS,ϵ (k)| ≤ 2. If |uk (1)| ≤ 1, then |euk (1) −1| ≤ (e−1)|uk (1)| ≤ 2|uk (1)|,
so |fS,ϵ (k)| ≤ 2|uk (1)|; if |uk (1)| > 1, then |fS,ϵ (k)| ≤ 2 < 2|uk (1)|. Combining this with (38)
establishes (8).
To prove (9), define on |λ| ≤ Rη :
gP (λ) := Φ(λτ0 y⋆ ) − Φ(λy⋆ ) = −2

X

aq y⋆q λ|q| .

(39)

q: E0 (q) odd
8C⋆
By Lemma 3.2(a), every nonzero term has |q| ≥ M , and by (34), sup|λ|≤Rη |gP (λ)| ≤ ηϵh
. The
min
−M
maximum modulus principle applied to λ gP (λ) at λ = 1 gives

|gP (1)| ≤

8C⋆
8C⋆
Rη−M =
e−(2−η)βhmin .
η ϵ hmin
η ϵ hmin

(40)

By (28) and Lemma 4.1, ⟨PZ ⟩β;ϵ = egP (1) = Tr(S2 (ϵ)M PZ )/ Tr(S2 (ϵ)M ) ∈ [−1, 1] (since S2 (ϵ) ≻ 0
and ∥PZ ∥∞ = 1). Thus |1 − ⟨PZ ⟩β;ϵ | = |1 − egP (1) | ≤ 2|gP (1)| (valid for both |gP (1)| ≤ 1 and
|gP (1)| > 1 since |1 − ⟨PZ ⟩β;ϵ | ≤ 2), proving (9).

8


4

Cyclic-Trace Symmetrization and Richardson Extrapolation
(Theorem 1.3)

To remove the Trotter-step loss without degrading the decay exponent, we show that every Trotterized moment in (25) and (26) equals a thermal moment of a strictly time-reversal-symmetric
effective Hamiltonian holomorphic in z = ϵ2 , and then apply p-point dyadic Richardson extrapolation.
ϵ

Lemma 4.1 (Cyclic-Trace Time-Reversal Symmetrization). For real ϵ > 0, set U (ϵ) := L(ϵ)e− 2 V
ϵ
ϵ
and S2 (ϵ) := U (ϵ)† U (ϵ) = e− 2 V L(ϵ)† L(ϵ)e− 2 V . Then S2 (ϵ) is positive definite Hermitian, and for
every M ≥ 2, every 1 ≤ k ≤ M − 1, and every S ⊆ [n]:
Tr SϵM


Tr Sϵ(S) SϵM −1

Tr Sϵ(S) Sϵk−1 Sϵ(S) SϵM −k−1

= Tr S2 (ϵ)M ,

(41)


= Tr S2 (ϵ) ZS ,
M

(42)


= Tr S2 (ϵ)M −k ZS S2 (ϵ)k ZS .

(43)


(S)

Proof. Because V = − j hj Zj and ZS are diagonal, they commute, so Sϵ = U U † and Sϵ
U ZS U † . Cycling the rightmost factor U † to the left inside the trace gives
P

=

Tr (U U † )M = Tr (U † U )M = Tr(S2M ),


Tr (U ZS U † )(U U † )M −1 = Tr ZS (U † U )M = Tr(S2M ZS ),


Tr (U ZS U † )(U U † )k−1 (U ZS U † )(U U † )M −k−1 = Tr ZS (U † U )k ZS (U † U )M −k


= Tr(S2M −k ZS S2k ZS ).
Crucially, to continue S2 (ϵ) holomorphically into the complex ϵ-plane, we replace the conjugate
transpose L(ϵ)† (which is anti-holomorphic in ϵ) by the reversed-order entire product
Lrev (ϵ) :=

1
Y

ϵ

e− 2 Heℓ ,

ϵ

ϵ

Se2 (ϵ) := e− 2 V Lrev (ϵ) L(ϵ) e− 2 V ,

ϵ ∈ C.

(44)

ℓ=E

Since each Heℓ and V is Hermitian, Se2 (ϵ) = S2 (ϵ) for all real ϵ ∈ R.
1
Lemma 4.2 (Holomorphic Effective Hamiltonian in z = ϵ2 ). On the disc |ϵ| ≤ r0 := 4Γ
, the
m−1

(−1)
matrix logarithm log Se2 (ϵ) := ∞
(Se2 (ϵ) − I)m converges absolutely, is holomorphic, and
m=1
m
satisfies log Se2 (−ϵ) = − log Se2 (ϵ). Consequently, there exists a holomorphic matrix-valued function
1
e
R(z)
on |z| ≤ 16Γ
2 such that

P

1
e 2 ),
Heff (ϵ) := − log Se2 (ϵ) = Hh + ϵ2 R(ϵ
ϵ

sup

|z|≤ 1 2
16Γ

e
R(z)

∞

≤ 48Γ3 .

(45)

Proof. For every ϵ ∈ C, expanding the exponentials in Se2 (ϵ) = I + E(ϵ) and applying submulP
tiplicativity of the operator norm together with E
ℓ=1 ∥Heℓ ∥∞ + ∥V ∥∞ ≤ Γ (Lemma 2.1(b))
gives
∥E(ϵ)∥∞ ≤ e|ϵ|Γ − 1.
(46)
1
On |ϵ| ≤ r0 = 4Γ
, we have ∥E(ϵ)∥∞ ≤ e1/4 − 1 < 1/3, so the power series for log Se2 (ϵ) converges
absolutely in operator norm with

log Se2 (ϵ)

∞

≤

∞
X
∥E(ϵ)∥m

∞

m=1

m

9

≤

∥E(ϵ)∥∞
1
< .
1 − ∥E(ϵ)∥∞
2

(47)


Moreover, for all ϵ ∈ C, L(ϵ)Lrev (−ϵ) = I and Lrev (ϵ)L(−ϵ) = I, which gives the exact algebraic
time-reversal identity
ϵ

ϵ

ϵ

ϵ

Se2 (ϵ) Se2 (−ϵ) = e− 2 V Lrev (ϵ)L(ϵ)e− 2 V e 2 V Lrev (−ϵ)L(−ϵ)e 2 V = I.

(48)

Thus Se2 (−ϵ) = Se2 (ϵ)−1 on |ϵ| ≤ r0 . Since both Se2 (ϵ) and Se2 (ϵ)−1 satisfy ∥X − I∥∞ < 1/3, their
spectra lie inside {w ∈ C : |w − 1| < 1/3} where log(w) + log(w−1 ) = 0 as a convergent power
series in w − 1; hence log Se2 (ϵ) + log Se2 (−ϵ) = 0 identically on |ϵ| ≤ r0 .
Because log Se2 (ϵ) = −ϵHh + O(ϵ3 ) near ϵ = 0 and is odd in ϵ, the quotient Heff (ϵ) =
−1
−ϵ log Se2 (ϵ) extends to an even holomorphic matrix-valued function on |ϵ| ≤ r0 , so Heff (ϵ) =
1
e 2 ) for a unique holomorphic matrix-valued function R(z)
e
Hh + ϵ2 R(ϵ
on |z| ≤ r02 = 16Γ
2 . On the
boundary circle |ϵ| = r0 , we have
∥Heff (ϵ) − Hh ∥∞ ≤

1
1
+ ∥Hh ∥∞ < 4Γ · + Γ = 3Γ.
log Se2 (ϵ)
∞
r0
2

(49)

e
Therefore, for every pair of unit vectors u, v ∈ H, the scalar holomorphic function z 7→ ⟨u | R(z)v⟩
2
3
2
2
has modulus at most 3Γ/r0 = 48Γ on |z| = r0 , hence on the entire disc |z| ≤ r0 by the maximum
modulus principle. Taking the supremum over ∥u∥ = ∥v∥ = 1 gives (45).

Next, we need a uniform bound on the holomorphic continuations of fS (t; z) and pZ (β; z) for
√
complex z, where Heff ( z) is non-Hermitian. The following elementary Schatten-norm bound
handles arbitrary complex perturbations B.
Lemma 4.3 (Complex-Perturbation Schatten-q and Trace-Norm Bounds). Let A be a finitedimensional Hermitian matrix and B an arbitrary complex matrix of the same size. For every
q ∈ [1, ∞]:
eA+B
eA+B − eA

q

≤ e∥B∥∞ eA

q

(50)

,

≤ e∥B∥∞ − 1 Tr(eA ).

(51)


1

Proof. By the Lie-Trotter product formula, eA+B = limm→∞ (eA/m eB/m )m . For every integer
m ≥ 1, the non-commutative Hölder inequality for Schatten norms gives
(eA/m eB/m )m

q

≤

m
Y

eA/m eB/m

j=1

qm

≤

m 
Y

eA/m

j=1

qm

eB/m


∞

.

(52)
1/m

Because A is Hermitian, eA/m is positive definite, so ∥eA/m ∥qm = (Tr(eqA ))1/(qm) = ∥eA ∥q
1/m
(and trivially ∥eA/m ∥∞ = ∥eA ∥∞ when q = ∞), while ∥eB/m ∥∞ ≤ e∥B∥∞ /m . Multiplying over
j = 1, . . . , m and letting m → ∞ proves (50).
R
For (51), Duhamel’s identity eA+B − eA = 01 e(1−s)A B es(A+B) ds together with Hölder’s
inequality (dual exponents 1/(1 − s) and 1/s) and (50) applied to sA, sB at q = 1/s yields, for
every s ∈ (0, 1),
e(1−s)A Bes(A+B)

1

≤
≤

∥B∥∞ es(A+B)
1/(1−s)
1/s
A 1−s
s∥B∥∞
A s
Tr e
∥B∥∞ e
Tr e
=
e(1−s)A

∥B∥∞ es∥B∥∞ Tr(eA ).

Integrating over s ∈ [0, 1] gives (51).
Proposition 4.4 (Uniform Analytic Continuation of fS(t; z) and pZ (β; z)). Fix β > 0, t ∈ (0, β),
1
1
e
and nonempty S ⊆ [n], and set rβ := min 16Γ
2 , 192βΓ3 . With H(z) := Hh + z R(z) on |z| ≤ rβ ,

10


define
Tr e−(β−t)H(z) ZS e−tH(z) ZS

fS (t; z) :=
Tr e−βH(z)

Tr e−βH(z) ZS

Tr e−βH(z)


−

 !2

,

Tr e−βH(z) PZ
 .
pZ (β; z) :=
Tr e−βH(z)


(53)
(54)

Then fS (t; z) and pZ (β; z) are holomorphic on |z| ≤ rβ and satisfy
sup |fS (t; z)| < 6,

sup |pZ (β; z)| < 2.

|z|≤rβ

(55)

|z|≤rβ

Moreover, at z = 0 they equal fS (t) and ⟨PZ ⟩β , and for any even integer M ≥ 2 with ϵ = β/M ≤
√
rβ , fS (β/2; ϵ2 ) = fS,ϵ (M/2) and pZ (β; ϵ2 ) = ⟨PZ ⟩β;ϵ .
e
Proof. Set A := −βHh (Hermitian) and B(z) := −βz R(z).
By Lemma 4.2, on |z| ≤ rβ we have

1
.
4

∥B(z)∥∞ ≤ β rβ · 48Γ3 ≤

(56)

By (51), Tr(eA+B(z) ) − Tr(eA ) ≤ ∥eA+B(z) − eA ∥1 ≤ (e1/4 − 1) Tr(eA ) < 13 Tr(eA ), so
Tr e−βH(z)


>

2
Tr(eA ) > 0
3

(57)

∀ |z| ≤ rβ .

Hence fS (t; z) and pZ (β; z) are holomorphic on |z| ≤ rβ . For any unitary U ∈ {ZS , PZ }, (50)
at q = 1 gives Tr(eA+B(z) U ) ≤ ∥eA+B(z) ∥1 ≤ e1/4 Tr(eA ) < 34 Tr(eA ), so dividing by (57) yields
Tr(e−βH(z) U )/ Tr(e−βH(z) ) < 2, which proves |pZ (β; z)| < 2. Similarly, writing s := t/β ∈ (0, 1)
and applying Hölder’s inequality with exponents 1/(1 − s), 1/s and (50),
Tr e(1−s)(A+B) ZS es(A+B) ZS


≤

e(1−s)(A+B)

≤ e

(1−s)∥B∥∞

1/(1−s)
A 1−s

(Tr e )

= e∥B∥∞ Tr(eA ) <

es(A+B)
·e

s∥B∥∞

1/s

(Tr eA )s

4
Tr(eA ).
3

Dividing by (57) gives |fS (t; z)| < 2 + 22 = 6. Finally, when ϵ = β/M is real with ϵ2 ≤ rβ , we
2

β

2

2

have e−ϵH(ϵ ) = Se2 (ϵ) = S2 (ϵ), so e−βH(ϵ ) = S2 (ϵ)M and e− 2 H(ϵ ) = S2 (ϵ)M/2 (for even M ). By
Lemma 4.1, fS (β/2; ϵ2 ) = fS,ϵ (M/2) and pZ (β; ϵ2 ) = ⟨PZ ⟩β;ϵ .
We now construct the p-point dyadic Richardson extrapolation weights and prove that their
Lebesgue constant Ap is uniformly bounded strictly below 2 for all p ≥ 1.
Lemma 4.5 (Dyadic Richardson Weights and Uniform Lebesgue Bound Ap < 2). For every
integer p ≥ 1, define the p-point Lagrange weights at x = 0 for the dyadic nodes xj := 4−j
(j = 0, 1, . . . , p − 1):
Y
−4−ℓ
αp,j :=
.
(58)
4−j − 4−ℓ
0≤ℓ≤p−1
ℓ̸=j

Then:
P
Pp−1
−jr = 0 for every integer 1 ≤ r ≤ p − 1.
(a) p−1
j=0 αp,j = 1, and
j=0 αp,j 4
(b) The Lebesgue constant satisfies the uniform bound
Ap :=

p−1
X

|αp,j | ≤

j=0

11

15040
< 2
7623

∀ p ≥ 1.

(59)


(c) For any scalar function g(z) holomorphic on |z| ≤ rβ with sup|z|≤rβ |g(z)| ≤ B0 , and any
z ∈ (0, rβ /2],
p−1
X

−j

αp,j g(4

z
rβ

z) − g(0) ≤ 2B0 Ap

j=0

!p

z
rβ

< 4B0

!p

(60)

.

r
r
Proof. (a) By Lagrange interpolation, the polynomial p−1
j=0 αp,j xj equals 0 for every integer
r
0 ≤ r ≤ p − 1 (since x 7→ x has degree at most p − 1).
Q
(b) Set q := 1/4 and (q; q)k := kr=1 (1 − q r ) (with (q; q)0 := 1). Splitting the product in (58)
into ℓ < j and ℓ > j yields

P

p−j
p−1
Y
q ℓ−j
q( 2 )
1
·
=
.
|αp,j | =
1 − q j−ℓ ℓ=j+1 1 − q ℓ−j
(q; q)j (q; q)p−1−j
ℓ=0

j−1
Y

Using the elementary inequality
k ≥ 0,

r=2 (1 − ar ) ≥ 1 −

(61)

r=2 ar for ar ∈ [0, 1], we have for every

QN

PN

∞
∞
X
3Y
3
(q; q)k ≥ (q; q)∞ =
(1 − 4−r ) ≥
1−
4−r
4 r=2
4
r=2

!

=

1
3
1−
4
12


=

11
.
16

(62)

Re-indexing by m := p − 1 − j ∈ {0, 1, . . . , p − 1}:
• for m = 0: |αp,p−1 | = 1/(q; q)p−1 ≤ 16/11;
1/4
≤ 16/33;
• for m = 1 (when p ≥ 2): |αp,p−2 | = (3/4)(q;q)
p−2
• for m ≥ 2: since m+1
− 3(m − 1) = 12 (m − 2)(m − 3) ≥ 0 for all integers m, we have
2
m+1
4−( 2 ) ≤ 64−(m−1) , so


p−1
X

∞
X
1
256 1
256
|αp,p−1−m | ≤
64−(m−1) =
·
=
.
2
(11/16)
121
63
7623
m=2
m=2

(63)

16
256
11088+3696+256
Summing all terms gives Ap ≤ 16
= 15040
11 + 33 + 7623 =
7623
7623 < 2.
P∞
r
(c) Expand g(z) = r=0 cr z on |z| ≤ rβ . By Cauchy’s coefficient estimate, |cr | ≤ B0 rβ−r . By
part (a),
p−1
X

−j

αp,j g(4

z) − g(0) =

j αp,j 4

P

p−1
X

−jr

cr z

r

r=p

j=0

Since

∞
X

p−1
X

αp,j 4−jr .

(64)

j=0

≤ Ap and z/rβ ≤ 1/2, taking moduli yields
−j

αp,j g(4

z) − g(0) ≤ B0 Ap

∞
X

z
rβ

r=p

j=0

!r

≤ 2B0 Ap

z
rβ

!p

< 4B0

z
rβ

!p

.

(65)

Proof of Theorem 1.3. Fix p ≥ 1, η ∈q(0, 1), β > 0, and nonempty S ⊆ [n]. Recall rβ =
1
1
1
min 16Γ
and ϵmax = min hmin
,
2 , 192βΓ3


rβ /2 . Define the target step size


ϵ⋆ := ϵmax exp −

2−η
βhmin
2p + 1


∈ (0, ϵmax ],

(66)

choose the even integer M := 2⌈β/(2ϵ⋆ )⌉ ≥ 2, and set ϵ := β/M . Then ϵ ≤ ϵ⋆ ≤ ϵmax , so ϵhmin ≤ 1
and ϵ2 ≤ rβ /2. Conversely, using ⌈x⌉ ≤ x + 1,
1
M
2
=
≤
ϵ
β
β


β
+1
2ϵ⋆
12


=

1
2
+ .
ϵ⋆ β

(67)


For each j ∈ {0, 1, . . . , p − 1}, set Mj := 2j M (an even integer) and ϵj := 2−j ϵ = β/Mj , so
(j)
ϵ2j = 4−j ϵ2 and ϵj hmin ≤ 1. At the exact midpoint kj := Mj /2, Theorem 1.2(a) gives Dkj = Mj ,
(j)

hence ϵj Dkj = β identically across all j.
Applying Proposition 4.4 (B0 = 6), Lemma 4.5(c), and Theorem 1.2(b) to fS (β/2; z), the
triangle inequality yields
|fS (β/2)| ≤ fS (β/2; 0) −

p−1
X

αp,j fS (β/2; 4−j ϵ2 ) +

j=0

ϵ2
≤ 24
rβ

!p

+

p−1
X

p−1
X

|αp,j | fS,ϵj (Mj /2)

j=0

|αp,j |

j=0

32C⋆
e−(2−η)βhmin .
−j
η (2 ϵ) hmin

For the first term, we have
ϵ2
ϵ2
1
2(2 − η)
≤ ⋆ ≤
exp −
βhmin ,
rβ
rβ
2
2p + 1


(68)

2p
so its p-th power is at most 2−p exp − 2p+1
(2 − η)βhmin . For the second term, using 2j ≤ 2p−1 ,
P
2−η
2p
j |αp,j | = Ap < 2, (67), and the exact exponent identity (2 − η) − 2p+1 = 2p+1 (2 − η) (together


with e−(2−η)βhmin ≤ e

2p
− 2p+1
(2−η)βhmin

), we obtain

p−1
X

32C⋆
2p+5 C⋆
−(2−η)βhmin
e
|αp,j |
≤
η (2−j ϵ) hmin
η hmin
j=0
β

β


1

2
+
ϵmax β


2p
(2 − η) βhmin . (69)
exp −
2p + 1


Finally, fS (β/2) = Z1 Tr (e− 4 Hh ∆ZS e− 4 Hh )2 ≥ 0 (where ∆ZS := ZS − ⟨ZS ⟩β I), establishing
(10).
P
For (11), using p−1
j=0 αp,j = 1, we write
|1 − ⟨PZ ⟩β | ≤ pZ (β; 0) −

p−1
X


αp,j pZ (β; 4−j ϵ2 ) +

j=0

p−1
X

|αp,j | 1 − ⟨PZ ⟩β;ϵj .

(70)

j=0

Applying Lemma 4.5(c) directly to pZ (β; z) with B0 = 2 (Proposition 4.4) bounds the first term
by 8(ϵ2 /rβ )p , while (9) bounds the second term identically
to fS (β/2) with half the constant,

2p
′
yielding |1 − ⟨PZ ⟩β | ≤ Kp,η (β) exp − 2p+1 (2 − η)βhmin . Moreover 1 − ⟨PZ ⟩β ≥ 0 since ∥PZ ∥∞ = 1.
1/2 ), both K (β) and K ′ (β) grow as O (β 3/2 ) as β → ∞.
Since C⋆ = O(β) and ϵ−1
p,η
p
max = O(β
p,η

5

Exact Sharp Global and Even-Parity Spectral Gaps (Theorems 1.4 and 1.5)

We first transfer the decay bound (10) from Pauli products ZS to computational-basis projectors
Px := |x⟩⟨x| (x ∈ {0, 1}n ).
Lemma 5.1 (Midpoint Decay for Computational-Basis Projectors). For any Hermitian operator
β
β
O on H, let ∆O := O − ⟨O⟩β I and define fO (β/2) := Tr(e− 2 Hh ∆O e− 2 Hh ∆O)/ Tr(e−βHh ). Then
for every x ∈ {0, 1}n , every p ≥ 1, every η ∈ (0, 1), and every β > 0:


0 ≤ fPx (β/2) ≤ Kp,η (β) exp −

2p
(2 − η) β hmin .
2p + 1


(71)

Proof. On the real vector space of Hermitian operators, the bilinear form
⟨A, B⟩β/2 :=

1
Tr(e−βHh )


β

β

β

β

Tr e− 4 Hh ∆A e− 4 Hh e− 4 Hh ∆B e− 4 Hh
13


(72)


is positive semidefinite (being a scaled Hilbert-Schmidt inner product), so ∥A∥β/2 :=
fA (β/2) satisfies the triangle inequality and ∥I∥β/2 = 0. Expanding Px = 2
P
where S · x := i∈S xi , we have
p

q

fPx (β/2) = ∥Px ∥β/2 ≤ 2−n

X

∥ZS ∥β/2 ≤

∅̸=S⊆[n]

q

max

∅̸=S⊆[n]

q

⟨A, A⟩β/2 =

S·x Z ,
S
S⊆[n] (−1)

−n P

fS (β/2).

(73)

Squaring both sides and applying (10) gives (71).

5.1

Proof of Theorem 1.4 (Exact Sharp Global Gap 2hmin )

Proof of Theorem 1.4. Let E0 ≤ E1 ≤ · · · ≤ E2n −1 be the eigenvalues of Hh with an orthonormal
P n −1 −βEa
n −1
e
≤ 2n e−βE0 . For every x ∈ {0, 1}n ,
eigenbasis {|a⟩}2a=0
, and write Z := Tr(e−βHh ) = 2a=0
P
the thermal expectation ⟨Px ⟩β = Z1 a e−β(Ea −E0 ) |⟨x | a⟩|2 converges as β → ∞ to the groundP
space average µ(x) := d10 a:Ea =E0 |⟨x | a⟩|2 , where d0 := dim ker(Hh − E0 I) ≥ 1.
Suppose for contradiction that E1 − E0 < 2hmin (which covers both ground-state degeneracy
E1 = E0 and any gap strictly below 2hmin ). Choose p ≥ 1 and η ∈ (0, 1) such that
γ :=

2p
(2 − η) hmin > E1 − E0 .
2p + 1

(74)

In the Lehmann expansion of fPx (β/2), every term is nonnegative:
n

fPx (β/2) =

−1
β
1 2X
e− 2 (Ea +Eb ) |⟨a|∆Px |b⟩|2 .
Z a,b=0

(75)

Retaining individually the terms (a, b) = (0, 0), (1, 1), and (0, 1) (noting ⟨0|∆Px |1⟩ = ⟨0 | x⟩⟨x | 1⟩
since ⟨0 | 1⟩ = 0) and applying Lemma 5.1 with Z ≤ 2n e−βE0 gives, for every x ∈ {0, 1}n and
every β > 0:
2−n |⟨x | 0⟩|2 − ⟨Px ⟩β

2

≤ Kp,η (β) e−γβ ,

(76)

2−n e−β(E1 −E0 ) |⟨x | 1⟩|2 − ⟨Px ⟩β

2

≤ Kp,η (β) e−γβ ,

(77)

2−n e− 2 (E1 −E0 ) |⟨0 | x⟩|2 |⟨x | 1⟩|2 ≤ Kp,η (β) e−γβ .

(78)

β

Because γ > E1 − E0 ≥ 12 (E1 − E0 ) ≥ 0 and Kp,η (β) = Op (β 3/2 ), multiplying each inequality by
the inverse of its left-hand prefactor and letting β → ∞ forces, for every x ∈ {0, 1}n :
|⟨x | 0⟩|2 = µ(x),

|⟨x | 1⟩|2 = µ(x),

|⟨0 | x⟩|2 |⟨x | 1⟩|2 = 0.

(79)

Hence |⟨x | 0⟩|4 = 0 for all x ∈ {0, 1}n , contradicting x |⟨x | 0⟩|2 = ∥|0⟩∥2 = 1. Thus
E1 − E0 ≥ 2hmin , which simultaneously proves nondegeneracy (E1 > E0 ) and (13).
For sharpness, consider the isotropic ferromagnetic Heisenberg Hamiltonian
P

HHeis = −

X

Jij (Xi Xj + Yi Yj + Zi Zj ) − h

n
X

Zi ,

Jij ≥ 0, h > 0.

(80)

i=1

1≤i<j≤n

Each edge term has wz = Jij , wx = wy = −Jij , wxy = wyx = 0, which satisfies (4) with equality
P
( 12 |0| + 12 | − 2Jij | = Jij ). Moreover, [HHeis , S z ] = 0 and [HHeis , S − ] = 2hS − , where S z := 12 i Zi
P
i
and S − := i Xi −iY
is the total spin lowering operator (since the isotropic Heisenberg exchange
2
commutes with the total spin SU(2) generators). Since |0n ⟩ is an eigenstate of HHeis with energy
P
E0 = − i<j Jij − nh (and in fact the unique ground state because each −Jij (Xi Xj + Yi Yj + Zi Zj )
has minimum eigenvalue −Jij attained on the symmetric triplet subspace containing |0n ⟩), the
state |W ⟩ := √1n S − |0n ⟩ ∈ H− is an exact eigenstate with energy E0 + 2h. By (13), no eigenvalue
can lie strictly between E0 and E0 + 2h, so ∆(HHeis ) = 2h identically for every n ≥ 1 and every
Jij ≥ 0 (including Jij = 0, i.e., H = 0).
14


5.2

Proof of Theorem 1.5 (Parity Selection and Exact Sharp Even-Parity Gap
4hmin )

We first isolate the off-diagonal Lehmann criterion and the convex homotopy inside the Lee-Yang
cone.
Lemma 5.2 (Strict-Support Criterion for the 4hmin Even-Parity Gap). Let H be a Lee-Yang
Hamiltonian on n ≥ 2 qubits with h1 , . . . , hn ≥ hmin > 0. Suppose the unique ground state |0⟩ ∈ H+
of Hh satisfies ⟨x | 0⟩ =
̸ 0 for every even-weight bitstring x ∈ {0, 1}neven . Then E1+ − E0+ ≥ 4hmin .
Proof. Suppose for contradiction that E1+ − E0+ < 4hmin , and let |1+ ⟩ ∈ H+ be a unit eigenvector
of Hh with eigenvalue E1+ orthogonal to |0⟩. Since 12 (E1+ − E0+ ) < 2hmin , choose p ≥ 1 and
η ∈ (0, 1) such that
2p
1
γ :=
(2 − η) hmin > (E1+ − E0+ ).
(81)
2p + 1
2
Retaining only the single off-diagonal term (a, b) = (0, 1+ ) in (75) and applying Lemma 5.1 yields,
for every x ∈ {0, 1}neven and every β > 0:
β

+

+

2−n e− 2 (E1 −E0 ) |⟨0 | x⟩|2 ⟨x | 1+ ⟩
β

+

2

≤ fPx (β/2) ≤ Kp,η (β) e−γβ .

(82)

+

Multiplying by 2n e 2 (E1 −E0 ) and letting β → ∞ gives |⟨0 | x⟩|2 |⟨x | 1+ ⟩|2 = 0 for every x ∈
{0, 1}neven . Since ⟨x | 0⟩ =
̸ 0 for all x ∈ {0, 1}neven , it follows that ⟨x | 1+ ⟩ = 0 for all x ∈ {0, 1}neven .
+
Because |1 ⟩ ∈ H+ also satisfies ⟨x | 1+ ⟩ = 0 for all odd-weight x, we obtain |1+ ⟩ = 0, a
contradiction.
Lemma 5.3 (Convexity of the Lee-Yang Cone and Stoquastic Irreducible Endpoint). For every
n ≥ 2:
(a) The set of Lee-Yang Hamiltonians (Definition 1.1) is a closed convex cone: if H (0) , H (1) are
Lee-Yang Hamiltonians and s ∈ [0, 1], then (1 − s)H (0) + sH (1) is a Lee-Yang Hamiltonian.
P
(b) The operator Hstoq := − 1≤i<j≤n (Zi Zj + Xi Xj ) is a Lee-Yang Hamiltonian, and for any
P
positive fields h ∈ (0, ∞)n , the restricted operator (Hstoq − ni=1 hi Zi )|H+ has all off-diagonal
matrix entries in the computational basis {0, 1}neven nonpositive and its interaction graph on
{0, 1}neven is connected.
Proof. (a) On each edge (i, j), the right-hand side of (4) is the sum of two Euclidean norms on
x , w y , w xy , w yx ). By the two-dimensional triangle inequality
R2 applied to linear functions of (wij
ij
ij
ij
(Cauchy-Schwarz), this right-hand side is convex and positively homogeneous, while the left-hand
z is linear. Hence the inequality (4) is preserved under nonnegative linear combinations.
side wij
(b) Each edge term −(Zi Zj + Xi Xj ) has wz = 1, wx = −1, wy = wxy = wyx = 0, satisfying (4)
with equality ( 12 · 1 + 12 · 1 = 1). In the computational basis {0, 1}neven of H+ , the diagonal terms
−Zi Zj and −hi Zi contribute only to the diagonal, whereas each −Xi Xj (i < j) contributes −1
between bitstrings x and x ⊕ ei ⊕ ej differing in exactly the two bits {i, j}. Since distinct pairs
P
{i, j} produce distinct neighbors of x, every off-diagonal matrix entry of (Hstoq − i hi Zi )|H+ is
either 0 or −1. Every even-weight bitstring x ∈ {0, 1}neven of Hamming weight 2m is connected
to 0n by m two-bit flips (flipping pairs of 1-bits to 0), so the off-diagonal graph on {0, 1}neven is
connected.
Proof of Theorem 1.5. (a) By Theorem 1.4, the ground state |0⟩ of Hh is nondegenerate. Since
[Hh , PZ ] = 0, |0⟩ is an eigenstate of PZ with eigenvalue σ ∈ {+1, −1}, and limβ→∞ ⟨PZ ⟩β =
⟨0|PZ |0⟩ = σ. By Theorem 1.3 (11), limβ→∞ ⟨PZ ⟩β = 1, whence σ = +1, i.e., PZ |0⟩ = +|0⟩ and
E0+ = E0 . Since E0− ≥ E1 , Theorem 1.4 immediately implies E0− − E0+ ≥ 2hmin (which also follows
−
−
directly from 1 − ⟨PZ ⟩β = Z+2Z+Z
≥ 21−n e−β(E0 −E0 ) and (11)).
−

15


(b) Let n ≥ 2, and consider the affine homotopy
Hh (s) := (1 − s)H + sHstoq −

n
X

hi Z i ,

s ∈ [0, 1].

(83)

i=1

By Lemma 5.3(a), for every s ∈ [0, 1], (1 − s)H + sHstoq is a Lee-Yang Hamiltonian with the
same positive fields hi ≥ hmin > 0. By Theorem 1.4 and part (a), for every s ∈ [0, 1], Hh (s)
has a simple ground-state eigenvalue E0 (s) = E0+ (s) separated from the rest of its spectrum by
∆(Hh (s)) ≥ 2hmin > 0, with ground state |0(s)⟩ ∈ H+ .
At the endpoint s = 1, choose c > ∥Hh (1)∥∞ . By Lemma 5.3(b), the matrix M+ :=
cI − Hh (1)|H+ in the basis {0, 1}neven has nonnegative entries and is irreducible. By the PerronFrobenius theorem, its dominant eigenvector (which is the unique ground state |0(1)⟩ of Hh (1)|H+ )
has strictly positive coordinates: ⟨x | 0(1)⟩ > 0 for all x ∈ {0, 1}neven .
Because s 7→ Hh (s) is an affine (hence real-analytic) family of finite-dimensional Hermitian
operators and E0 (s) remains simple and isolated by at least 2hmin > 0 on the compact interval [0, 1],
around any point s0 ∈ [0, 1] we may fix the constant circle Γs0 := {ζ ∈ C : |ζ − E0 (s0 )| = hmin };
by eigenvalue continuity, for all s in a sufficiently small open neighborhood Us0 of s0 , E0 (s)
lies strictly Hinside Γs0 while all other eigenvalues lie strictly outside Γs0 , so the Riesz projector
1
−1 dζ is real-analytic on U
P0 (s) = 2πi
s0 [8], and hence on an open neighborhood
Γs0 (ζI − Hh (s))
n
of [0, 1]. Therefore, for each x ∈ {0, 1}even , the scalar function
ax (s) := ⟨x|P0 (s)|x⟩ = |⟨x | 0(s)⟩|2

(84)

is real-analytic on an open neighborhood of [0, 1] and satisfies ax (1) > 0. By the identity theorem
for real-analytic functions applied on the connected component containing [0, 1] of the open
real-analyticity neighborhood of P0 (s), ax is not identically zero and therefore has only finitely
many zeros in [0, 1]. Taking the union over the finite set {0, 1}neven , there exists δ0 ∈ (0, 1] such
that ax (s) > 0 for every x ∈ {0, 1}neven and every s ∈ (0, δ0 ).
Applying Lemma 5.2 at every s ∈ (0, δ0 ) yields
E1+ (s) − E0+ (s) ≥ 4hmin

∀ s ∈ (0, δ0 ).

(85)

Finally, by Weyl’s eigenvalue perturbation inequality applied to Hh (s)|H+ ,
Ek+ (s) − Ek+ (0) ≤ s ∥Hstoq − H∥∞

(k = 0, 1).

(86)

Letting s → 0+ establishes E1+ (0) − E0+ (0) ≥ 4hmin .
For sharpness when n ≥ 2, return to the isotropic ferromagnetic Heisenberg Hamiltonian (80)
(Jij ≥ 0, uniform h > 0). Applying the lowering operator twice yields the nonzero
symmetric Dicke

state |D2 ⟩ := √ 1
(S − )2 |0n ⟩ ∈ H+ (the uniform superposition of all n2 weight-2 bitstrings).
2n(n−1)

Since [HHeis , S − ] = 2hS − , |D2 ⟩ is an exact eigenstate of HHeis |H+ with energy E0 + 4h. Combined
with (14), this gives ∆even (HHeis ) = 4h identically for every n ≥ 2 and every Jij ≥ 0 (including
H = 0).

6

Imaginary-Time Clustering and Adiabatic Speedup (Corollary 1.6)

Proof of Corollary 1.6. (a) Let n ≥ 2, β > 0, t ∈ [0, β], and let O be any Hermitian observable
n −1
with [O, PZ ] = 0. Using an orthonormal eigenbasis {|a⟩}2a=0
of Hh respecting H = H+ ⊕ H−
with |0⟩ ∈ H+ (Theorem 1.5(a)) and ∆O := O − ⟨O⟩β I, we expand
n

−1
1 2X
0 ≤ fO (t) =
e−(β−t)Ea −tEb |⟨a|∆O|b⟩|2 .
Z a,b=0

Note that Z ≥ e−βE0 , and split the sum into four parts:
16

(87)


1. Term (a, b) = (0, 0): Because Tr(e−βHh ∆O) = 0, expanding the trace in the eigenbasis yields
e−βE0 ⟨0|∆O|0⟩ = −

X

e−βEa ⟨a|∆O|a⟩,

(88)

a≥1

and therefore, by Theorem 1.4 (Ea − E0 ≥ 2hmin for a ≥ 1),
|⟨0|∆O|0⟩| =

X

e−β(Ea −E0 ) ⟨a|∆O|a⟩ ≤ (2n − 1) ∥∆O∥∞ e−2βhmin .

(89)

a≥1

Multiplying by |⟨0|∆O|0⟩| ≤ ∥∆O∥∞ (and noting e−βE0 /Z ≤ 1) gives a contribution at
most 2n ∥∆O∥2∞ e−2βhmin .
2. Terms a = 0, b ≥ 1: Because [O, PZ ] = 0 and |0⟩ ∈ H+ , the matrix element ⟨0|∆O|b⟩ =
⟨0|O|b⟩ vanishes for every odd-parity eigenstate |b⟩ ∈ H− . For every even-parity excited
state |b⟩ ∈ H+ (b ≥ 1), Theorem 1.5(b) gives Eb − E0 ≥ 4hmin . Hence
1 X −βE0 −t(Eb −E0 )
e
|⟨0|∆O|b⟩|2 ≤ e−4hmin t ∥∆O|0⟩∥2 ≤ ∥∆O∥2∞ e−4hmin t .
Z b≥1

(90)

3. Terms a ≥ 1, b = 0: By the same parity selection, Ea − E0 ≥ 4hmin on all surviving terms,
yielding at most ∥∆O∥2∞ e−4hmin (β−t) .
4. Terms a ≥ 1, b ≥ 1: By Theorem 1.4, (β − t)(Ea − E0 ) + t(Eb − E0 ) ≥ 2βhmin , so
X
1 X −(β−t)Ea −tEb
e
|⟨a|∆O|b⟩|2 ≤ e−2βhmin
∥∆O|a⟩∥2 ≤ 2n ∥∆O∥2∞ e−2βhmin . (91)
Z a,b≥1
a≥1

Summing all four bounds yields (15).
P
(b) Along the linear adiabatic path H(s) = sH − (1 − s) ni=1 Zi (s ∈ [0, 1 − η0 ], η0 ∈ (0, 1)),
P
Lemma 2.1(a) gives [H(s), PZ ] = 0 for all s. The initial ground state |0n ⟩ of H(0) = − ni=1 Zi
satisfies PZ |0n ⟩ = +|0n ⟩, so the exact time-dependent Schrödinger evolution remains strictly
inside the invariant subspace H+ . By Theorem 1.5(a), the unique ground state |0(s)⟩ of H(s) also
lies in H+ for every s ∈ [0, 1), so the adiabatic evolution takes place entirely within the block
H(s)|H+ . By Theorem 1.5(b), its spectral gap satisfies ∆even (s) ≥ 4(1 − s), which is 16× larger
than the global lower bound (1 − s)/4 of [13]. For a linear path (H ′′ = 0) with gap lower bound
∆(s) ≥ c(1 − s) on [0, 1 − η0 ], the Jansen-Ruskai-Seiler constant-speed adiabatic error bound [7]
reads
#
"
Z 1−η0
∥H ′ ∥∞
∥H ′ ∥2∞
1 ∥H ′ ∥∞
ϵad ≤
+
+7
ds .
(92)
T ∆(0)2
∆(1 − η0 )2
∆(s)3
0
Replacing c = 1/4 by c = 4 reduces the boundary terms by 162 = 256× and the integral term by
163 = 4,096×; since both scale as η0−2 , the total constant-speed sufficient evolution-time upper
bound improves by a factor strictly between 256× and 4,096× (approaching 4,096× as ∥H ′ ∥∞
grows). Under a locally adapted schedule ds/du ∝ ∆(s)2 [7, Section 3], every term in the sufficient
upper bound scales as c−2 , yielding a 162 = 256× improvement in the sufficient evolution-time
upper bound without altering the Hamiltonian or quantum circuit.
Remark 6.1 (Bipartite Quantum Max-Cut, EPR, and Phase-Shifted EPR Hamiltonians). As shown
in [13, 15], bipartite Quantum Max-Cut (antiferromagnetic Heisenberg on any bipartite graph
(A⊔B, E)) becomes a Lee-Yang Hamiltonian upon conjugating every qubit in B by Y (which sends
Xj 7→ −Xj , Zj 7→ −Zj , Yj 7→ Yj , turning Xi Xj + Yi Yj + Zi Zj into −Zi Zj − Xi Xj + Yi Yj , satisfying
(4) with equality). For EPR Hamiltonians −(|Φ+ ⟩⟨Φ+ |)ij = − 14 (I + Xi Xj − Yi Yj + Zi Zj ) and
phase-shifted EPR Hamiltonians [15], the constant identity term − 14 I lies outside Definition 1.1
as a harmless scalar energy shift that leaves all eigenstates and spectral gaps invariant, while the
traceless two-body part satisfies Definition 1.1 with equality. Corollary 1.6(b) therefore applies
verbatim to all three classes.
17


7

Multi-Layer Verification and Formalization Architecture

To ensure full transparency between our analytical proofs and our machine-checked computational
artifacts, we separate the verification stack into three independent layers alongside the analytical
proofs of Sections 2 through 6:
1. Analytical proofs (Sections 2 to 6): Complete self-contained proofs of Theorems 1.2
to 1.5 and Corollary 1.6, relying on the Suzuki-Fisher zero-freeness theorem [14, 13] as the sole
external many-body input, together with standard complex analysis (Borel-Carathéodory,
maximum modulus principle), non-commutative Hölder inequality, Perron-Frobenius, Kato
perturbation theory, and Weyl’s inequality.
2. Layer 1: Exact-Q zero-float verifier (scripts/verify_zero_float.py): Executes
seven exact rational checks (C1 to C7) with zero floating-point operations (AST-audited
tuple (0, 0, 0)) and emits the frozen certificate certs/leeyang_gap_cert.json:
P
• C1: exact dyadic Richardson weights αp,j ∈ Q, moment annihilation j αp,j 4−jr = 0,
and Ap < 2 for p = 1, . . . , 8;
• C2: exact Q[i] Pauli commutation [Hij , PZ ] = 0 for all five generators, D(−y) =
PZ D(y), and exact cyclic-trace symmetrization across 12 pairs;
• C3: exact multivariate Taylor expansion of log Zϵ (y) ∈ Q[[y]] built from the exact
rational transfer matrix K = L† L = e−H12 of the strictly-interior Lee-Yang edge
Hamiltonian H12 = (−4Z1 Z2 − 2X1 X2 ) log 2 at ϵ = 1, verified both at n = 2, M = 4
(108 nonzero monomials up to degree 6: D1 = D2 = DP = 4) and at n = 2, M = 6
up to degree 4 (where D1 = 4 < 6 = M and no k = 2 monomial appears at degree
≤ 4, directly discriminating the even-arc bound 2 min(k, M − k) + 2 from both M and
min(k, M − k) + 1);
• C4: exact-Q eigenvector sharpness on ferromagnetic Heisenberg (n = 2, 3, 4) attaining
eigenvalues E0 + 2h and E0 + 4h;
• C5: exact two-bit-flip graph connectivity on {0, 1}neven (n = 2, . . . , 6), exact −1 offdiagonals of Hstoq |H+ (n = 3), and exact-Q Lee-Yang cone convexity verification on
Pythagorean-norm boundary edges;
2p
• C6: exact rational exponent schedule 2p+1
(2 − η) → 2 and exact rational Jansen-RuskaiSeiler constant-speed upper-bound ratios (including boundary terms) lying strictly in
(256, 4,096) and approaching 4,096 as ∥H ′ ∥∞ grows;
• C7: AST static check confirming zero float literals, calls, or imports.
3. Layer 2: Adversarial numerical suite (tests/test_adversarial.py): Nine pytest
-v -W error tests covering random complex and asymmetric Lee-Yang Hamiltonians (n =
2, 3, 4, 5) with non-uniform positive fields, bipartite Quantum Max-Cut and EPR Hamiltonians, O(ϵ2p ) Richardson convergence (p = 1, 2, 3) and Heff (ϵ) = Heff (−ϵ) evenness on two
non-commuting complex edges, Kato homotopy amplitude positivity (starting from both
classical Ising and complex anisotropic Lee-Yang Hamiltonians), and four non-vacuous red
controls illustrating failure modes when key structural assumptions are dropped:
• RC1: violating the Lee-Yang cone (4) breaks ∆ ≥ 2hmin (e.g., antiferromagnetic Ising
+2Z1 Z2 −(Z1 +Z2 ) gives ∆ = 0, and XY-dominated −Z1 Z2 + 52 (X1 X2 +Y1 Y2 )−(Z1 +Z2 )
gives ∆ = 1 < 2);
• RC2: parity-breaking and zero-field failure modes (leaving Definition 1.1): adding
+0.3X1 to ferromagnetic Heisenberg destroys [H, PZ ] = 0, breaks parity selection
(|⟨0|PZ |0⟩| < 0.99), and couples |00⟩ to the first excited state at gap ≈ 2.03 < 4hmin ;
adding 2(X1 − X1 Z2 ) breaks ∆ ≥ 2hmin (< 1.5); and setting h = 0 yields a three-fold
degenerate ground state (∆ = 0);
• RC3: neither 2hmin nor 4hmin can be tightened by any δ > 0 (isotropic Heisenberg
sharpness);
• RC4: asymmetric first-order Lie-Trotter Sasym (ϵ) = e−ϵH1 e−ϵH2 e−ϵV breaks time-reversal
symmetry (Heff (ϵ) ̸= Heff (−ϵ) at O(ϵ)) and fails O(ϵ4 ) convergence under dyadic even18


order Richardson extrapolation.
4. Layer 3: Pure-Init Lean 4.36.0 (lean/LeeYangGap/): Twenty-one exported public theorems across three modules (ParityDegree, RichardsonWeights, and LeeYangCone), built
with -DwarningAsError=true enforced in lakefile.lean, audited via AuditAxioms.lean
with zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool (depending
at most on propext and Quot.sound), and independently kernel-checked via a fresh
leanchecker pass on LeeYangGap whose command, Lean version, and exit status 0 are
recorded in certs/leanchecker.log. Table 2 lists all 21 formalized theorems and states literally what each theorem proves: the discrete combinatorial, algebraic, and finite-dimensional
matrix cores are formally proved in Lean (covering Ap < 2 explicitly for p = 2, 3, 4, 5; the
general all-p bound Ap ≤ 15040/7623 < 2, complex-analytic, Schatten-norm, Kato-analytic,
and Perron-Frobenius arguments are proved analytically in Sections 2 through 6).
Table 2: Literal inventory of the 21 pure-Init Lean 4.36.0 theorems in lean/LeeYangGap/ (all
passing -DwarningAsError=true in lakefile.lean, AuditAxioms.lean with 0 sorryAx / 0
Classical.choice, and fresh leanchecker).

8

Module

Exported Public Theorem

Literal Statement Formalized

ParityDegree
ParityDegree
ParityDegree
ParityDegree
ParityDegree
ParityDegree
ParityDegree
ParityDegree

sumNat_ge_mul_len
parity_odd_degree_ge_M
parity_even_arc_degree_ge_2d
parity_doubled_degree_bound
sumNat_slice_le
parity_doubled_degree_bound_slice
midpoint_degree_eq_M
parity_doubled_strictly_exceeds_RT

Uniform entry lower bound =⇒
P em ≥ c · len
All-odd list of length M =⇒
em ≥ M
P
Positive all-even list =⇒
em ≥ 2 · len P
Uniform-parity list + P
active sublist
em ≥ Dk
P =⇒
Contiguous slice sum
arc ≤
(pre + +arc + +suf)
Contiguous slice pre + +arc + +suf version of Dk bound
Exact identity Dk = 2k at M = 2k
Strict Dk > min(k, M − k) + 1 (∀M ≥ 4)

RichardsonWeights
RichardsonWeights
RichardsonWeights
RichardsonWeights
RichardsonWeights
RichardsonWeights

richardson_p2_exact
richardson_p3_exact
richardson_p4_exact
richardson_p5_exact
richardson_rate_exceeds_any_sub2
unit_interval_quad_le_linear

Exact p = 2 integer weights, moment 0, A2 < 2
Exact p = 3 integer weights, moments 0, A3 < 2
Exact p = 4 integer weights, moments 0, A4 < 2
Exact p = 5 integer weights, moments 0, A5 < 2
Cleared-denom. rate > a/b at p = 2b, η = 1/(2p + 1)
Integer inequality p2 ≤ pq (0 ≤ p ≤ q)

LeeYangCone
LeeYangCone
LeeYangCone
LeeYangCone
LeeYangCone
LeeYangCone
LeeYangCone

pauli_ly_generators_commute_parity
parity_flips_field_diagonal
leeyang_2d_cauchy_schwarz_identity
leeyang_2d_cauchy_schwarz_nonneg
heisenberg_n2_sharp_gaps_exact
heisenberg_n3_sharp_gaps_exact
even_bitstrings_two_flip_connected

Exact 4 × 4 Z[i] [G, Z ⊗ Z] = 0 (5 Pauli gens)
Exact 4 × 4 Z[i] (Z ⊗ Z)D(y1 , y2 ) = D(−y1 , −y2 )
Exact 2D Lagrange identity over Z
2D Cauchy-Schwarz inequality over Z
(2)
4 × 4 Pauli HHeis full 4-state gap = 2h, 4h (J ≥ 0, h > 0)
(3)
8 × 8 Pauli HHeis eigenvectors E0 , E0 + 2h, E0 + 4h
All-n inductive 2-bit-flip connectivity of {0, 1}n
even

P

Discussion and Open Questions

We have established the exact sharp global spectral gap ∆(Hh ) ≥ 2hmin and exact sharp evenparity spectral gap ∆even (Hh ) ≥ 4hmin for all Lee-Yang Hamiltonians under arbitrary positive
longitudinal fields hi ≥ hmin > 0, closing the 8× and 16× constant gaps left open by [13]. Two
natural directions remain open for future study:
1. Higher-spin Lee-Yang Hamiltonians: Suzuki and Fisher [14] proved zero-freeness for higherP
spin S ≥ 1 ferromagnetic Heisenberg models as well. For spin-S systems under −h i Siz ,
the uncoupled-spin gap isP
h (unit step ∆S z = −1) while the parity-preserving gap is 2h
z
(when spin-flip parity (−1) i (S−Si ) is conserved); extending our parity-doubled support and
cyclic Richardson extrapolation to spin-S Lee-Yang Hamiltonians is a direct next target.
2. Optimal temperature-independent prefactors in (15): While Corollary 1.6(a) yields an nindependent leading bound 4e−4hmin t + 4e−4hmin (β−t) for the ground-to-excited transitions,
the residual excited-to-excited term carries the Hilbert-space dimension factor 8 · 2n e−2βhmin .
Combining Theorem 1.2 directly with multi-step non-uniform Trotter splittings to achieve an
19


O(poly(n, β)) prefactor for all real t ∈ (0, β) at rate 4hmin min(t, β − t) remains an attractive
technical refinement.

References
[1] I. Affleck, T. Kennedy, E. H. Lieb, and H. Tasaki, Valence bond ground states in isotropic
quantum antiferromagnets, Commun. Math. Phys. 115 (1988), no. 3, 477-528.
[2] T. Asano, Theorems on the partition functions of the Heisenberg ferromagnets, J. Phys. Soc.
Jpn. 29 (1970), no. 2, 350-359.
[3] T. S. Cubitt, D. Perez-Garcia, and M. M. Wolf, Undecidability of the spectral gap, Nature
528 (2015), no. 7581, 207-211.
[4] E. Farhi, J. Goldstone, S. Gutmann, and M. Sipser, Quantum computation by adiabatic
evolution, arXiv:quant-ph/0001106 (2000).
[5] J. Fröhlich and P.-F. Rodriguez, Some applications of the Lee-Yang theorem, J. Math. Phys.
53 (2012), no. 9, 095218.
[6] M. B. Hastings and T. Koma, Spectral gap and exponential decay of correlations, Commun.
Math. Phys. 265 (2006), no. 3, 781-804.
[7] S. Jansen, M.-B. Ruskai, and R. Seiler, Bounds for the adiabatic approximation with applications to quantum computation, J. Math. Phys. 48 (2007), no. 10, 102111.
[8] T. Kato, Perturbation Theory for Linear Operators, Classics in Mathematics, Springer-Verlag,
Berlin, 1995.
[9] R. King, An improved approximation algorithm for quantum max-cut on triangle-free graphs,
Quantum 7 (2023), 1180.
[10] T.-D. Lee and C.-N. Yang, Statistical theory of equations of state and phase transitions. II.
Lattice gas and Ising model, Phys. Rev. 87 (1952), no. 3, 410-419.
[11] K. Marwaha and J. Sud, A complexity phase transition at the EPR Hamiltonian,
arXiv:2604.13026 (2026).
[12] O. Penrose and J. L. Lebowitz, On the exponential decay of correlation functions, Commun.
Math. Phys. 39 (1974), no. 3, 165-184.
[13] C. Rayudu and J. Takahashi, Spectral gap of Lee-Yang Hamiltonians, arXiv:2607.10765
(2026).
[14] M. Suzuki and M. E. Fisher, Zeros of the partition function for the Heisenberg, ferroelectric,
and general Ising models, J. Math. Phys. 12 (1971), no. 2, 235-246.
[15] B. Wong, S. Bravyi, D. Gosset, and Y. Liu, Lee-Yang tensors and Hamiltonian complexity,
arXiv:2602.03605 (2026).
[16] C.-N. Yang and T.-D. Lee, Statistical theory of equations of state and phase transitions. I.
Theory of condensation, Phys. Rev. 87 (1952), no. 3, 404-409.

20
