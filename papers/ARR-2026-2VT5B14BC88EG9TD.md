# Operational Signatures of Criticality from Petz Recovery: Exact Collar-Length Calculus, Direction Asymmetry, and Fixed-Target TFIM Scaling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2VT5B14BC88EG9TD/](https://airr.science/papers/ARR-2026-2VT5B14BC88EG9TD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2VT5B14BC88EG9TD/ARR-2026-2VT5B14BC88EG9TD-v2.pdf](https://airr.science/papers/ARR-2026-2VT5B14BC88EG9TD/ARR-2026-2VT5B14BC88EG9TD-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2VT5B14BC88EG9TD` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, Petz recovery map, rotated Petz recovery, conditional mutual information, transverse-field Ising model, quantum criticality, fermionic Gaussian states, exact diagonalization, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 5.62/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262vt5b14bc88eg9td.v2](https://n2t.net/ark:/77985/a1arr20262vt5b14bc88eg9td.v2)

## How to Cite

> Lluis Eriksson (2026). Operational Signatures of Criticality from Petz Recovery: Exact Collar-Length Calculus, Direction Asymmetry, and Fixed-Target TFIM Scaling. AIRR.SCIENCE, ARR-2026-2VT5B14BC88EG9TD (v2). https://airr.science/papers/ARR-2026-2VT5B14BC88EG9TD/

```bibtex
@article{arr_2026_2vt5b14bc88eg9td,
  author  = {Lluis Eriksson},
  title   = {{Operational Signatures of Criticality from Petz Recovery: Exact Collar-Length Calculus, Direction Asymmetry, and Fixed-Target TFIM Scaling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2VT5B14BC88EG9TD (v2)},
  url     = {https://airr.science/papers/ARR-2026-2VT5B14BC88EG9TD/},
}
```

## Abstract

We present a self-contained analytical, formally verified, and multi-scale numerical investigation of operational recovery distances across the quantum critical region of the one-dimensional transverse-field Ising model (TFIM), upgrading ARR-2026-2VT5B14BC88EG9TD (v1) by resolving all definitional, methodological, and reproducibility gaps of the preliminary study. For a contiguous tripartition A | B | C of a finite open chain with collar width w = |B|, we specify completely the standard Petz maps P_{B->BC} and P_{B->AB}, the rotated family P^[t]_{B->BC}, natural-logarithm recovery error E_Petz(w) = -ln F_sq(rho_ABC, rho_tilde_ABC), the conditional mutual information (CMI) I_rho(A:C|B), the monotone envelope E_best(w), and both discrete and log-linear interpolated effective collar lengths d_disc(eps) and d_eff(eps) with explicit edge-case and censoring rules. Over an arbitrary linearly ordered field OrdField F (instantiated constructively by QField) in standalone zero-Mathlib Lean 4.36.0 (49 audited declarations, -DwarningAsError=true, zero sorry, zero native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), together with an AST-audited zero-float exact Python/SymPy suite (6 suites, 7/7 pytest -W error) in public MIT repository lluiseriksson/tfim-petz-recovery-criticality-v2 (tag v1.0.1), we prove: (1) envelope idempotence, exact zero-error geometric-decay calibration, and the Target-Shrinkage Downward-Bias Theorem (d_eff^shrink(eps) <= d_eff^fixed(eps)), explicitly correcting the sign inversion in Version 1's Remark 2.1; (2) exact Markov recovery (E_Petz(w) = 0, I_rho = 0) for all w >= 1 in the classical Ising limit h_x = 0 and for all w >= 0 in the paramagnetic limit J = 0; (3) reflection symmetry E_Petz^{B->BC} = E_Petz^{B->AB} when |A| = |C|, contrasted with a constructive full-rank all-rational 3-qubit classical-quantum-classical witness rho^asym_ABC proving strict direction asymmetry F_sq(rho, P_{B->AB}(rho_BC)) > F_sq(rho, P_{B->BC}(rho_AB)) square-root-free via a uniform positive trace gap +931,392/11,156,640,625 on all four blocks; and (4) exact TFIM Bogoliubov dispersion bounds, gap closure iff h_x = J, Kramers-Wannier duality, and exact bulk-gap / critical-shift formulas for Z_2-symmetric dimerized chains. Furthermore, we prove that for contiguous tripartitions at h_z = 0, standard and rotated Petz maps preserve fermionic Gaussianity exactly via the Spin(2N,C) -> SO(2N,C) homomorphism, cross-validated to 10^-11-10^-17 against 2^N exact diagonalization at N in {7, 9, 11}. Using Z_2-parity-blocked ED and arbitrary-precision Gaussian benchmarks up to N = 14 (Petz) and N = 28 (CMI), we implement true fixed-|A|=|C|=2 scaling, quantify the -0.51 to -0.58 site fixed-N downward |C|-shrinkage bias at N = 11, beta = 12, contrast h_z = 0 against both symmetry-breaking (h_z = 0.5) and Z_2-symmetric dimerized (delta = 0.85, 0.25) controls, measure the phase-dependent decay-rate ratio mu_Petz/mu_CMI in [1.265, 1.750], and confirm zero physical monotonicity violations across all 119 sweeps. All claims remain strictly scoped to finite-size, finite-temperature 1D chains; no thermodynamic-limit divergence is claimed.

## Full Text

AIRR.SCIENCE · ARR-2026-2VT5B14BC88EG9TD v2 [Quantum Physics] 9 Dec 2026

Operational Signatures of Criticality from Petz
Recovery:
Exact Collar-Length Calculus, Direction Asymmetry,
and Fixed-Target TFIM Scaling
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026 (Version 2; AIRR Record ARR-2026-2VT5B14BC88EG9TD)
Abstract
We present a self-contained analytical, formally verified, and multi-scale numerical investigation of operational recovery distances across the quantum critical region of the one-dimensional
transverse-field Ising model (TFIM), upgrading ARR-2026-2VT5B14BC88EG9TD (v1) by resolving
all definitional, methodological, and reproducibility gaps of the preliminary study. For a contiguous tripartition A | B | C of a finite open chain with collar width w = |B|, we specify completely
[t]
the standard Petz maps PB→BC and PB→AB , the rotated family PB→BC , natural-logarithm
recovery error EPetz (w) = − ln Fsq (ρABC , ρ̃ABC ), the conditional mutual information (CMI)
Iρ (A : C|B), the monotone envelope Ebest (w), and both discrete and log-linear interpolated
effective collar lengths ddisc (ε) and deff (ε) with explicit edge-case and censoring rules. Over an
arbitrary linearly ordered field OrdField F (instantiated constructively by QField) in standalone
zero-Mathlib Lean 4.36.0 (49 audited declarations, -DwarningAsError=true, zero sorry, zero
native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), together
with an AST-audited zero-float exact Python/SymPy suite (6 suites, 7/7 pytest -W error),
we prove: (1) envelope idempotence, exact zero-error geometric-decay calibration, and the
Target-Shrinkage Downward-Bias Theorem (dshrink
(ε) ≤ dfixed
eff
eff (ε)), explicitly correcting the sign
inversion in Version 1’s Remark 2.1; (2) exact Markov recovery (EPetz (w) = 0, Iρ = 0) for all
w ≥ 1 in the classical Ising limit hx = 0 and for all w ≥ 0 in the paramagnetic limit J = 0;
B→BC
B→AB
(3) reflection symmetry EPetz
= EPetz
when |A| = |C|, contrasted with a constructive
full-rank all-rational 3-qubit classical–quantum–classical witness ρasym
ABC proving strict direction
asymmetry Fsq (ρ, PB→AB (ρBC )) > Fsq (ρ, PB→BC (ρAB )) square-root-free via a uniform positive trace gap +931,392/11,156,640,625 on all four blocks; and (4) exact TFIM Bogoliubov
dispersion bounds, gap closure iff hx = J, Kramers–Wannier duality, and exact bulk-gap /
critical-shift formulas for Z2 -symmetric dimerized chains. Furthermore, we prove that for
contiguous tripartitions at hz = 0, standard and rotated Petz maps preserve fermionic Gaussianity exactly via the Spin(2N, C) → SO(2N, C) homomorphism, cross-validated to 10−12 –10−17
against 2N exact diagonalization at N ∈ {7, 9, 11}. Using Z2 -parity-blocked ED and arbitraryprecision Gaussian benchmarks up to N = 14 (Petz) and N = 28 (CMI), we implement true
fixed-|A| = |C| = 2 scaling, quantify the −0.51 to −0.58 site fixed-N downward |C|-shrinkage
bias at N = 11, β = 12, contrast hz = 0 against both symmetry-breaking (hz = 0.5) and
Z2 -symmetric dimerized (δ = 0.85, 0.25) controls, measure the phase-dependent decay-rate
ratio µPetz /µCMI ∈ [1.265, 1.750], and confirm zero physical monotonicity violations across all
119 sweeps. All claims remain strictly scoped to finite-size, finite-temperature 1D chains; no
thermodynamic-limit divergence is claimed.

Keywords: Petz recovery map, conditional mutual information, transverse-field Ising model,
quantum Markov chains, fermionic Gaussian states, direction asymmetry, formal verification, Lean
4.
Artifact Repository (MIT, tag v1.0.1):
https://github.com/lluiseriksson/tfim-petz-recovery-criticality-v2
1


1

Introduction and Revision Summary

Quantum Markov recovery links the locality of correlations in many-body thermal states to
the operational reconstructibility of a region from a finite buffer (or collar) separating it from
the remainder of the system. Following Petz’s exact sufficiency characterization [14] and the
universal recovery inequalities of Fawzi–Renner [8] and Junge–Renner–Sutter–Wilde–Winter [9], the
conditional mutual information (CMI) Iρ (A : C|B) controls the best achievable recovery error via
rotated (twirled) Petz channels. In one-dimensional quantum Gibbs states of local Hamiltonians,
Kato and Brandão [10] established that approximate Markovianity characterizes thermal locality,
while Kuwahara–Kato–Brandão [11] and Bluhm–Capel–Pérez-Hernández [2] proved exponential
clustering of mutual and conditional mutual information above threshold temperatures (and at all
positive temperatures in 1D). Near a zero-temperature quantum critical point [16], however, the
correlation length diverges as β → ∞, raising the concrete finite-size, finite-temperature question:
do Petz-recovery collar widths deff (ε) and matched CMI distances exhibit a clean, reproducible
crossover peak at criticality once geometry, recovery direction, thresholds, and controls are rigorously
specified?

1.1

Context and Item-by-Item Resolution of Version 1 Gaps

Version 1 of ARR-2026-2VT5B14BC88EG9TD (an exploratory 4-page note within the author’s
clustering-recovery series [4, 3, 5, 6]) reported exact diagonalization (ED) sweeps at N = 11
and N = 9 showing enhanced collar-length requirements and censoring near hx = 1 at hz = 0
relative to a longitudinal control hz = 0.5. Independent screening of Version 1 identified six
material deficiencies. Version 2 replaces Version 1 with a complete, self-contained mathematical
and computational reconstruction resolving every objection:
1. Complete specification of observables and conventions (Section 2): We explicitly
[t]
define both Petz directions PB→BC and PB→AB , the rotated family PB→BC , the twirled map
RJRSWW , strict full-rank positivity of finite-β Gibbs states (plus the explicit tol = 10−13
spectral cutoff in float64 ED), natural logarithms (ln) throughout, and every edge case of
discrete ddisc (ε) and log-linear interpolated deff (ε).
2. Sign correction of the |C|-shrinkage caveat (Theorem 2.4): Version 1’s Remark 2.1
correctly observed that shrinking |C| = N − |A| − w at fixed N makes recovery easier, yet
erroneously termed the resulting deff ≈ 8 “upper-bound-flavored.” We prove formally in Lean 4
that pointwise smaller error yields dshrink
(ε) ≤ dfixed
eff
eff (ε): target shrinkage produces a downward
bias (lower-bound-flavored), confirmed empirically at N = 11, β = 12 where fixed-N gives 7.630
at hx = 1.00 versus 8.143 under fixed-|C| = 2.
3. Resolution of Petz direction ambiguity (Section 3): We prove exact direction symmetry
B→BC = E B→AB for reflection-symmetric partitions (|A| = |C|) and construct a full-rank allEPetz
Petz
rational 3-qubit witness proving strict direction asymmetry when symmetry fails, complemented
by direct TFIM asymmetry measurements showing machine-precision zeros precisely at |C| =
|A| = 2 (w = 5 for N = 9, w = 7 for N = 11).
4. True fixed-|C| scaling and exact Gaussian Petz reduction (Sections 4–5): We prove
that standard and rotated Petz maps on contiguous hz = 0 TFIM tripartitions preserve
fermionic Gaussianity exactly, enabling arbitrary-precision fixed-|A| = |C| = 2 scaling up to
N = 14 (Petz) and N = 28 (CMI), alongside matched CMI comparisons on the exact same
N = 11 and fixed-|C| sweeps (eliminating Version 1’s misaligned N = 9 post-hoc CMI tuning).
5. Multiple physical controls and decay-rate testing (Section 5): Alongside the symmetrybreaking control hz = 0.5, we introduce a Z2 -symmetric strictly gapped dimerized control
(δ = 0.85, hx,c = 0.527 < 0.6) and a weak-dimerization critical-shift control (δ = 0.25,
hx,c = 0.9682), proving that the signature tracks bulk gap closure rather than Z2 symmetry
2


breaking. We also measure µPetz /µCMI ∈ [1.265, 1.750], refuting a naive universal factor of 2,
audit monotonicity violations across all 119 sweeps, and diagnose Version 1’s missing Figure 1
threshold (ε ≈ 3 × 10−3 ) and 6-vs-7-point N = 9 grid discrepancy.
6. Full formal verification and public reproducibility (Section 6): All algebraic theorems
are formalized in standalone zero-Mathlib Lean 4.36.0 (49 audited declarations) and an ASTaudited zero-float Python/SymPy suite, published with full numerical data and CI in a public
MIT repository.

2

Exact Operational Recovery-Distance Calculus

Let HABC = HA ⊗ HB ⊗ HC be a finite-dimensional tripartite Hilbert space and let ρABC > 0
be a strictly positive-definite density operator (Tr ρABC = 1, full rank, as holds for every finitetemperature Gibbs state ρβ = e−βH /Z with 0 < β < ∞). Write ρAB = TrC ρABC , ρBC = TrA ρABC ,
−1/2
and ρB = TrAC ρABC ; each marginal is strictly positive definite, so ρB is uniquely defined without
spectral regularization in exact arithmetic.
Definition 2.1 (Petz, Rotated Petz, and CMI Recovery Observables). Using natural logarithms
(ln, units of nats) throughout, define:
1. The forward (B → BC) and reverse (B → AB) standard Petz recovery channels [14]:
−1/2

1/2

PB→BC (XAB ) := (IA ⊗ ρBC ) ((IA ⊗ ρB

−1/2

)XAB (IA ⊗ ρB

)) ⊗ IC


1/2

× (IA ⊗ ρBC ),

(1)


1/2
−1/2
−1/2
PB→AB (YBC ) := (ρAB ⊗ IC ) IA ⊗ ((ρB ⊗ IC )YBC (ρB ⊗ IC ))
1/2
× (ρAB ⊗ IC ).

(2)

Both are completely positive, trace-preserving (CPTP) maps, with reconstructed states
ρ̃B→BC
:= PB→BC (ρAB ) and ρ̃B→AB
:= PB→AB (ρBC ).
ABC
ABC
2. The rotated Petz family for t ∈ R [9]:
[t]

(1+it)/2

PB→BC (ρAB ) := (IA ⊗ ρBC

−(1+it)/2


) (IA ⊗ ρB

−(1−it)/2

× (IA ⊗ ρB
and the universal twirled map RJRSWW
B→BC :=

)ρAB


(1−it)/2

) ⊗ IC (IA ⊗ ρBC

),

(3)

[t]
π
−1
R β0 (t) PB→BC dt with β0 (t) = 2 (cosh(πt) + 1) .

R

3. Squared and root Uhlmann fidelity [17], Froot (ρ, σ) := Tr

q√

ρσ

√

√ √
ρ = ∥ ρ σ∥1 and

Fsq (ρ, σ) := Froot (ρ, σ)2 ∈ (0, 1], with Petz recovery errors
B→BC
EPetz
(w) := − ln Fsq ρABC , ρ̃B→BC
ABC (w) ,

B→AB
B→AB
EPetz
(w) := − ln Fsq ρABC , ρ̃ABC
(w) ,
(4)
[t]
[t]
and similarly EPetz (w) := − ln Fsq (ρABC , PB→BC (ρAB )).


4. Conditional mutual information (CMI) in nats:
Iρ (A : C|B) := S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC ),

S(σ) := − Tr(σ ln σ).

(5)

By the universal recovery theorem of Fawzi–Renner [8] and Junge et al. [9], in natural logarithms
(with factor 1 for squared fidelity, since −2 ln Froot = − ln Fsq ):
− ln Fsq ρABC , RJRSWW
B→BC (ρAB ) ≤ Iρ (A : C|B).


(6)

We emphasize that (6) holds universally for the twirled/rotated map RJRSWW and does not hold
universally with constant 1 for the unrotated map PB→BC on arbitrary non-commuting states;
B→BC (w) ≤ I (A : C|B) holds in the 1D TFIM is therefore tested explicitly in Section 5.
whether EPetz
ρ
3


Definition 2.2 (Monotone Envelope, Discrete Distance, and Log-Linear Interpolated Distance).
Let F be a linearly ordered field (OrdField F ) and let E : N → F be an error profile evaluated at
integer collar widths w ∈ {1, . . . , wmax } (wmax ≥ 1).
1. The monotone envelope is Ebest (w) := min1≤w′ ≤w E(w′ ) (anchored at Ebest (0) := E(0)).
2. For a threshold ε ∈ F , the right-censored discrete collar length ddisc (E, wmax , ε) ∈ Option N is
some w∗ , w∗ = min{w ∈ {1, . . . , wmax } : Ebest (w) ≤ ε} (if nonempty),
none,
otherwise (right-censored: ddisc > wmax ).
(7)

(

ddisc (E, wmax , ε) :=

3. In log-error coordinates y(w) := ln E(w) and yε := ln ε (when E(w) > 0, ε > 0), let ybest (w) :=
min1≤w′ ≤w y(w′ ). The log-linear interpolated collar length deff (y, wmax , yε ) ∈ Option F is
defined with all edge cases fixed:
• Right-censored: if ddisc (y, wmax , yε ) = none, return none (reported as deff > wmax ).
• Left-clamped: if w∗ = 1 (i.e., ybest (1) ≤ yε ), return some 1.
• Zero-error endpoint: in real arithmetic, if Ebest (w∗ ) = 0 < ε < Ebest (w∗ − 1), clamp to w∗ .
• Interior crossing (w∗ ≥ 2, ybest (w∗ ) ≤ yε < ybest (w∗ − 1)): return
deff (y, wmax , yε ) := (w∗ − 1) +

ybest (w∗ − 1) − yε
∈ (w∗ − 1, w∗ ].
ybest (w∗ − 1) − ybest (w∗ )

(8)

Theorem 2.3 (Envelope, Discrete Distance, and Calibration Laws — Lean 4 Verified). Over any
linearly ordered field OrdField F and any profile E : N → F :
1. Envelope properties: Ebest (w) ≤ E(w), Ebest (w2 ) ≤ Ebest (w1 ) for 1 ≤ w1 ≤ w2 ,
Ebest (Ebest (E))(w) = Ebest (E)(w) for w ≥ 1, and E1 ≤ E2 pointwise implies Ebest (E1 ) ≤
Ebest (E2 ) pointwise.
2. Discrete distance properties: ddisc (E, wmax , ε) = some w∗ implies 1 ≤ w∗ ≤ wmax ,
Ebest (w∗ ) ≤ ε, and Ebest (u) > ε for all 1 ≤ u < w∗ . Moreover, ddisc (E, wmax , ε) =
none ⇐⇒ Ebest (wmax ) > ε (for wmax ≥ 1), and ε1 ≤ ε2 with ddisc (ε1 ) = some w1 implies
ddisc (ε2 ) = some w2 with w2 ≤ w1 .
3. Zero-error geometric calibration: On any exact geometric error profile E(w) = Ae−µw (µ > 0,
i.e., y(w) = a − µw), every interior crossing satisfies
(w∗ − 1) +

y(w∗ − 1) − yε
a − yε
ln(A/ε)
=
=
y(w∗ − 1) − y(w∗ )
µ
µ

(9)

identically with zero interpolation error.
Proof. Parts (1) and (2) follow directly by induction on w and the search fuel of ddisc , using
minimality of the first crossing and antitonicity of Ebest . For part (3), substituting y(w∗ − 1) = a −
ε
µ(w∗ −1) and y(w∗ ) = a−µw∗ gives y(w∗ −1)−y(w∗ ) = µ > 0, hence (w∗ −1)+ a−µ(w∗µ−1)−yε = a−y
µ .
All statements are machine-checked in lean/PetzDistanceCore.lean.
Theorem 2.4 (CMI Contraction and Target-Shrinkage Downward-Bias Theorem (Part (2) Lean 4
Verified)). Let (A, B, C) be a tripartition with C = C1 ∪ C2 .
1. CMI monotonicity under absorption or target discarding: By the CMI chain rule
Iρ (A : C1 C2 |B) = Iρ (A : C1 |B) + Iρ (A : C2 |BC1 ) = Iρ (A : C2 |B) + Iρ (A : C1 |BC2 )
and strong subadditivity (Iρ ≥ 0), both absorbing C1 into B and discarding C1 from C weakly
decrease CMI:
Iρ (A : C2 |BC1 ) ≤ Iρ (A : C1 C2 |B),
4

Iρ (A : C2 |B) ≤ Iρ (A : C1 C2 |B).


Similarly, for the optimal recovery error
Eopt (A; B; C) :=

inf

− ln Fsq (ρABC , R(ρAB )) ,


RB→BC

data processing of Uhlmann fidelity under TrC1 yields Eopt (A; B; C2 ) ≤ Eopt (A; B; C1 C2 ).
2. Downward bias on ddisc and deff (correcting Version 1 Remark 2.1): Over any OrdField F , if
two log-error profiles satisfy yshrink (w) ≤ yfixed (w) for all w ∈ N, then every uncensored fixedtarget crossing deff (yfixed , wmax , yε ) = some dfix implies an uncensored shrunk-target crossing
deff (yshrink , wmax , yε ) = some dshr satisfying
dshr ≤ dfix ,

ddisc (yshrink , wmax , yε ) ≤ ddisc (yfixed , wmax , yε ).

(10)

Proof. Part (1) is immediate from Iρ ≥ 0. For part (2), let wshr ≤ wfix be the discrete crossings
(guaranteed by Ebest (yshrink ) ≤ Ebest (yfixed )). If wshr = 1, left-clamping gives dshr = 1 ≤ dfix . If
1 < wshr < wfix , then dshr ≤ wshr ≤ wfix − 1 < dfix because the interpolation fraction lies in (0, 1].
Finally, if wshr = wfix ≥ 2, write a1 ≤ a2 for ybest at wshr − 1 and b1 ≤ b2 ≤ yε < a1 ≤ a2 at wshr ;
then
a 1 − yε
a1 − yε
yε − b2
yε − b2
a2 − yε
≤
=1−
≤1−
=
.
a1 − b1
a1 − b2
a1 − b2
a2 − b2
a2 − b2
Machine-checked as discDist_mono_profile and
interpDist_mono_profile in PetzDistanceCore.lean.
Remark 2.5 (Correction of Version 1 Remark 2.1). Version 1’s Remark 2.1 noted that shrinking
|C| = N −|A|−w makes reconstruction easier, yet concluded that deff ≈ 8 is “upper-bound-flavored.”
Theorem 2.4 proves the exact opposite sign: easier recovery lowers E(w), producing earlier threshold
crossing and hence a downward-biased (lower-bound-flavored) collar distance relative to a fixed-|C|
reference on the same state. Section 5 confirms this directly at N = 11, β = 12 (dfixed−N
= 7.630
eff
fixed−|C|=2
vs. deff
= 8.143 at hx = 1.00).
Proposition 2.6 (Algebraic Fidelity Chain and Local Classical Factor-2 Ratio — Lean 4 Verified).
Over any OrdField F :
1. For r ∈ (0, 1] (Fsq = r2 , Froot = r), 0 ≤ 1 − r ≤ 1 − r2 ≤ 2(1 − r), and for Fval ∈ (0, 1],
0 ≤ 1 − Fval ≤

2(1 − Fval )
−1
≤ Fval
− 1,
1 + Fval

providing an exact rational sandwich around − ln Fval (since 1 − F ≤ − ln F ≤ F −1 − 1 in R).
2. For commuting perturbations σi = pi (1 + δi ) (pi ≥ 0, i pi δi = 0), the second-order KL/relativeP
entropy coefficient 12 i pi δi2 equals exactly twice the second-order − ln Fsq (ρ, σ) coefficient
P
1
2
i pi δ i .
4
P

Notice the distinction between Proposition 2.6(2) and Version 1’s rate heuristic: the local
Fisher factor 2 relates the amplitudes of D(ρ∥σ) and − ln Fsq (ρ, σ) near exact recovery, whereas
the exponential spatial decay-rate ratio µPetz /µCMI is model- and phase-dependent (measured in
Section 5 to lie in [1.265, 1.750] across hx ∈ [0.6, 1.4]).

3

Classical Markov Exactness, Reflection Symmetry, and FullRank Rational Petz Direction Asymmetry

Before studying quantum fluctuations at hx > 0, we pin down the exact solvable endpoints (hx = 0
and J = 0) and resolve Version 1’s ambiguity between PB→BC and PB→AB .

5


Theorem 3.1 (Classical Ising and Paramagnetic Exact Markov Recovery — Lean 4 Verified). Let
F be an OrdField F .
1. Classical 1D Ising limit (hx = 0, arbitrary N, J, hz , β): For any contiguous tripartition A | B | C
with collar width w = |B| ≥ 1, the Boltzmann weight factors across B as pABC (a, b, c) =
Z −1 f (a, b) g(b, c). Then for all configurations (a, b, c),
pABC (a, b, c) pB (b) = pAB (a, b) pBC (b, c).

(11)

Consequently, PB→BC (ρAB ) = PB→AB (ρBC ) = ρABC , EPetz (w) = 0, and Iρ (A : C|B) = 0
identically for every w ≥ 1.
2. Paramagnetic product limit (J = 0, arbitrary N, hx , hz , β): Since ρABC = ρA ⊗ ρB ⊗ ρC , exact
factorization (11) holds identically for every w ≥ 0, giving EPetz (w) = 0 and Iρ (A : C|B) = 0.
Proof. Direct summation over c and a gives pAB (a, b) = Z −1 f (a, b) c′ g(b, c′ ), pBC (b, c) =
P
P
P
Z −1 g(b, c) a′ f (a′ , b), and pB (b) = Z −1 ( a′ f (a′ , b))( c′ g(b, c′ )); multiplying yields (11). Since all
marginals commute in the computational basis (for hx = 0) or the local rotated spin basis (for J = 0),
the Petz map reduces to ρAB ρ−1
B ρBC = ρABC . Machine-checked as classical_markov_petz_exact
and paramagnetic_product_exact_markov.
P

Theorem 3.2 (Reflection Symmetry of Petz Recovery). Let R : HA ⊗ HB ⊗ HC → HA ⊗ HB ⊗ HC
be a unitary reflection (R† R = I) mapping A ↔ C (requiring |A| = |C|) and B → B such
that RρABC R† = ρABC . Then R PB→BC (ρAB ) R† = PB→AB (ρBC ), and by unitary invariance of
Uhlmann fidelity,
B→BC
B→AB
EPetz
(w) = EPetz
(w).
(12)
†
= ρCB
Proof. Because RρABC R† = ρABC swaps A ↔ C while preserving B, we have RAB ρAB RAB
†
†
(under canonical swap), RBC ρBC RBC = ρBA , and RB ρB RB = ρB . Conjugating (1) by R and using
functional calculus Rσ α R† = (RσR† )α transforms PB→BC (ρAB ) identically into PB→AB (ρBC ).
Unitary invariance Fsq (RρR† , RσR† ) = Fsq (ρ, σ) concludes the proof. The 2 × 2 block C-Q-C
specialization is formalized in PetzAsymmetryWitness.lean (cqc_reflection_symmetry).

When |A| ̸= |C| (as occurs along fixed-N sweeps where |C| = N − |A| − w varies with w)
or when the state breaks A ↔ C symmetry, the two recovery directions need not agree. Note
that for any commuting (classical) state, PB→BC (ρAB ) = PB→AB (ρBC ) = ρAB ρ−1
B ρBC always;
direction asymmetry is therefore a strictly non-commuting (quantum) phenomenon. We now exhibit
a minimal, strictly positive-definite (full-rank), 100% rational 3-qubit witness whose direction
asymmetry is proved without a single floating-point or square-root evaluation.
Theorem 3.3 (Full-Rank All-Rational Petz Direction-Asymmetry Witness — Lean 4 Verified).
Consider a 3-qubit classical–quantum–classical (C-Q-C) state on C2A ⊗ C2B ⊗ C2C of the form
P
1 3 4
ρasym
a,c∈{0,1} |a⟩⟨a|A ⊗ ρac ⊗ |c⟩⟨c|C , constructed from the Pythagorean reflection U = 5 4 −3
ABC =
(U T U = I2 ) and the exact rational square-root pairs:
Sω,0 = diag 35 , 45 ,

Sω,1 = diag 45 , 53 ,


2
ωa := Sω,a
,


1
237 −84
,
325 −84 188
!

5 12
Sτ,0 = U diag 13
, 13 U T =


 T
1
5
Sτ,1 = U diag 12
13 , 13 U =

!

188 84
,
325 84 237

1
with τ0 = 4225


2529 −1428
−1428 1696


2
τc := Sτ,c
,

1
1428
, τ1 = 4225
( 1696
1428 2529 ), and four symmetric 2 × 2 blocks

1
ρ00 = 41 ω0 + τ0 − 21 I2 = 33800


3875 −2856
−2856 4575


,

1
2856
ρ01 = 14 ω0 − τ0 + 12 I2 = 33800
( 2209
2856 6241 ),

1
ρ10 = 41 τ0 − ω0 + 21 I2 = 33800


6241 −2856
−2856 2209


,

1
2856
ρ11 = 14 ω1 + τ1 − 21 I2 = 33800
( 4575
2856 3875 ).


Then:
6


1. Valid full-rank state with exact marginals: All four blocks are strictly positive definite (Tr ρac =
9,571,389
5,629,633
1
4 > 0, det ρ00 = det ρ11 = 1,142,440,000 > 0, det ρ01 = det ρ10 = 1,142,440,000 > 0), with
P
P
P
1
1
1
c ρac = 2 ωa ,
a ρac = 2 τc , and ρB =
a,c ρac = 2 I2 .
2. Exact rational Petz blocks and matching determinants: The reconstructed blocks ρ̃B→BC
=
ac
1
1
B→AB
= 2 Sω,a τc Sω,a have exact rational entries and identical determinants
2 Sτ,c ωa Sτ,c and ρ̃ac
det ρ̃B→AB
= det ρ̃B→BC
=
ac
ac


5,184
>0
714,025

∀(a, c) ∈ {0, 1}2 .

3. Strict square-root-free direction asymmetry: On every block (a, c) ∈ {0, 1}2 ,
Tr ρac ρ̃B→AB
− Tr ρac ρ̃B→BC
=+
ac
ac


931,392
> 0.
11,156,640,625

(13)

Since
for any 2 × 2 positive-definite matrices P, Q one has Froot (P, Q)2 = Tr(P Q) +
p
2 det(P ) det(Q), the irrational determinant term cancels identically on every block, proving
strictly larger squared Uhlmann fidelity in the B → AB direction:
asym
asym
asym
Fsq ρasym
ABC , PB→AB (ρBC ) > Fsq ρABC , PB→BC (ρAB )


(14)


(≈ 0.997734 vs. 0.996397), and strictly smaller Hilbert–Schmidt squared recovery error
∥ρ − ρ̃B→AB ∥2F =

3,242,869
20,353,277
<
= ∥ρ − ρ̃B→BC ∥2F .
6,865,625,000
17,850,625,000

Proof. All matrix-square-root, marginal, determinant, trace-gap, and Hilbert–Schmidt identities
are exact rational polynomial identities over QField, formally verified without floating-point or
square-root approximations in lean/PetzAsymmetryWitness.lean (asym_sqrt_omega_sq through
asym_petz_strict_direction_asymmetry)
and independently checked in src/exact_verify.py
q
√
(Suite 3). Because Froot (P, Q) = Tr(P Q) + 2 det P det Q is strictly increasing in Tr(P Q) at
fixed det P det Q, summing over all four blocks (a, c) ∈ {0, 1}2 and squaring establishes Fsq (B →
AB) > Fsq (B → BC).

4

Exact 1D TFIM Spectral Structure and Gaussian Petz Recovery

We study the open-boundary 1D transverse-field Ising model (with optional longitudinal field hz
and bond dimerization δ ∈ [0, 1)):
HN (J, hx , hz , δ) = −

N
−1
X
i=1

Ji Zi Zi+1 − hx

N
X

Xi − hz

i=1

N
X

Zi ,

Ji := J 1 + (−1)i−1 δ ,


(15)

i=1

with J = 1 in all numerical benchmarks. For hz = 0, HN commutes with the global Z2 spin-flip
Q
parity Ptot = N
a quadratic
i=1 Xi and maps via the Jordan–Wigner transformation [12, 15] to Q

Majorana fermion Hamiltonian. Defining 2N Hermitian Majorana operators a2j−1 :=
Xk Zj
k<j

Q
and a2j := − k<j Xk Yj (j = 1, . . . , N ) satisfying {ap , aq } = 2δpq , we have Xj = −ia2j−1 a2j and
Zj Zj+1 = −ia2j a2j+1 , so
i
(16)
HN (J, hx , 0, δ) = aT AN a,
2
where AN ∈ R2N ×2N is real skew-symmetric with superdiagonal entries A2j−1,2j = hx and A2j,2j+1 =
Jj .
Theorem 4.1 (TFIM Bogoliubov Dispersion, Gap Closure, and Dimerized Control — Lean 4
Verified). Over any OrdField F with J, hx > 0 and c = cos k ∈ [−1, 1]:
7


1. Uniform TFIM (δ = 0): The squared Bogoliubov dispersion ω 2 (J, hx , c) := 4(J 2 + h2x − 2Jhx c)
satisfies
4(J − hx )2 ≤ ω 2 (J, hx , c) ≤ 4(J + hx )2 ,
(17)
with gap closure ω 2 (J, hx , 1) = 0 ⇐⇒ hx = J, strict bulk positivity ω 2 (J, hx , c) > 0 for all hx ̸=
J, Kramers–Wannier symmetry ω 2 (J, hx , c) = ω 2 (hx , J, c), and dual rescaling ω 2 (1, g −1 , c) =
g −2 ω 2 (1, g, c).
2. Z2 -symmetric dimerized TFIM
(δ ∈ (0, 1)): In the 2-site unit-cell Bloch basis, the chiral

−ik
h
x
off-diagonal matrix M (k) = −J1 −J2hex
(J1 = J(1 + δ), J2 = J(1 − δ)) satisfies Tr(M M † ) =
2h2x + 2J 2 (1 + δ 2 ) and
det M (k)M (k)† = h2x − J 2 (1 − δ 2 )


2

+ 2h2x J 2 (1 − δ 2 )(1 − cos k).

(18)

Hence the bulk gap closes at k = 0 if and only if h2x = J 2√(1 − δ 2 ), shifting the critical point
√
strictly below J to hx,c (δ) = J 1 − δ 2 (e.g., hx,c (0.25) = 415 ≈ 0.9682, hx,c (0.85) ≈ 0.5268),
while guaranteeing a strict Z2 -symmetric bulk gap at hx = J for every δ ∈ (0, 1).
3. Finite-chain N = 2 exact splitting: H2 (J, hx , 0, 0) has characteristic polynomial (λ2 − J 2 )(λ2 −
(J 2 + 4h2x )), strict parity gap J 2 + 4h2x > J 2 for all hx ̸= 0, and rational Pythagorean ground
states (J, hx ) = (3, 2) ⇒ E0 = −5 and (4, 23 ) ⇒ E0 = −5.
Proof. All algebraic identities, inequalities, 2 × 2 Bogoliubov diagonalization, and finite-chain
witnesses are proved in lean/TFIMSpectralCore.lean and cross-checked symbolically in
src/exact_verify.py (Suites 4–5).
We now establish the key structural theorem enabling arbitrary-precision Petz recovery beyond
small-chain 2N ED at hz = 0.
Theorem 4.2 (Exact Fermionic Gaussianity of Standard and Rotated Petz Recovery on Contiguous
TFIM Tripartitions). Let ρβ = e−βHN (J,hx ,0,δ) /Z (β > 0) be the open-boundary Gibbs state of (15)
at hz = 0, and let A = {1, . . . , nA }, B = {nA + 1, . . . , nA + w}, C = {nA + w + 1, . . . , N } be
any contiguous tripartition. Define the Hermitian 2N × 2N matrix K := iAN , covariance matrix
iΓ := − tanh(βK) (Γpq = 2i Tr(ρβ [ap , aq ])), and spinor group matrix M (Γ) := (I +iΓ)(I −iΓ)−1 > 0
(so MABC = exp(−2βK)). For any contiguous block S ⊆ {1, . . . , N }, let MS := M (Γ|S ) and let
ES (X) ∈ GL(2N, C) denote the embedding of X on the Majorana indices of S and I on S c . Then:
1. Every contiguous marginal ρABC , ρAB , ρBC , ρB is an exact Z2 -even fermionic Gaussian state
with Majorana covariance Γ|S and von Neumann entropy
S(ρS ) = −

|S|
X

pk ln pk + (1 − pk ) ln(1 − pk ) ,

k
pk = 1+ν
2 ,


k=1

where ±νk ∈ (−1, 1) are the eigenvalues of iΓ|S .
[t]

[t]

2. For every rotation parameter t ∈ R, the rotated Petz state ρ̃ABC := PB→BC (ρAB ) (including
standard Petz at t = 0) is exactly a fermionic Gaussian state with Hermitian positive-definite
2N × 2N spinor matrix
(1+it)/2

[t]
Mrec
= EBC (MBC

−(1+it)/2

) EB (MB

−(1−it)/2

) EAB (MAB ) EB (MB

(1−it)/2

) EBC (MBC

),

(19)

and exact squared Uhlmann fidelity


[t]

[t] 1/4

det M3

[t] −1/4

+ M3


Fsq ρABC , ρ̃ABC = r

,
1/2
−1/2 
[t] 1/2
[t] −1/2
det MABC + MABC det Mrec
+ Mrec
[t]

1/2

[t]


1/2

[t]

(20)

where M3 := MABC Mrec MABC > 0 (and symmetrically for PB→AB swapping AB ↔ BC).
8


−1/2

Table 1: Cross-validation of 2N exact diagonalization (tol = 10−13 on ρB ) against the 2N × 2N
Majorana-Spinor Gaussian formula (Theorem 4.2, arbitrary precision mpmath). At reflectionB→BC = E B→AB holds to machine precision (Theorem 3.2).
symmetric partitions (|A| = |C| = 2), EPetz
Petz
N
7
7
7
9
9
11

(|A|, w, |C|)
(2, 2, 3)
(2, 3, 2)
(2, 4, 1)
(2, 4, 3)
(2, 5, 2)
(2, 4, 5)

hx
0.7
1.0
1.3
1.0
1.0
1.0

β

Iρ (A : C|B)

|∆Iρ |

B→BC
EPetz

|∆EBC |

B→AB
EPetz

|∆EAB |

4
8
8
8
12
8

1.7693 × 10−2

1.1 × 10−13

1.6947 × 10−3

4.9 × 10−17

1.5625 × 10−3

2.2 × 10−15
8.3 × 10−16
3.7 × 10−12
1.6 × 10−13
8.0 × 10−12
—

5.0269 × 10−2
6.1490 × 10−3
3.1919 × 10−2
3.2826 × 10−2
3.2857 × 10−2

6.9 × 10−15
4.5 × 10−14
6.8 × 10−14
2.3 × 10−14
1.1 × 10−13

8.3616 × 10−3
1.4763 × 10−3
3.8839 × 10−3
5.7688 × 10−3
4.0385 × 10−3

6.0 × 10−15
4.6 × 10−12
6.2 × 10−14
7.9 × 10−12
3.3 × 10−13

8.3616 × 10−3
1.7254 × 10−3
3.0812 × 10−3
5.7688 × 10−3
—

Proof. (1) For any contiguous interval S = {l, . . . ,r}, every spin operator on S is generated by
Q
Q
Xj = −ia2j−1 a2j (j ∈ S) and Zj = P<l l≤k<j Xk a2j−1 , where P<l := l−1
k=1 Xk commutes with
2 = I. Because H
all am (m ≥ 2l − 1) and satisfies P<l
commutes
with
Ptot , any expectation
N
value of an odd product of {Zj , Yj }j∈S vanishes identically, while any even product carries an even
power of P<l , which equals I. Hence the local spin algebra on S restricted to Z2 -even operators is
isomorphic to the even Majorana subalgebra on {a2l−1 , . . . , a2r }, and ρS = exp( 14 aTS WS aS )/Z(MS )
with WS = ln MS [13, 7]. (2) On quadratic Majorana generators hW := 14 aT W a (W T = −W ), direct
Clifford anticommutation gives [hW , ar ] = −(W a)r and exact Lie-bracket closure [hW1 , hW2 ] =
h[W1 ,W2 ] with zero scalar identity term (verified symbolically in src/exact_verify.py, Suite 6).
Thus the map exp(hW ) 7→ exp(W ) ∈ SO(2N, C) is a faithful Lie-group homomorphism
on Z2 q
even Gaussian operators, with exact trace Z(M ) := Tr(exp(hln M )) = det(M 1/2 + M −1/2 ).
Since ρAB , ρBC , ρB are all Z2 -even Gaussian operators supported on contiguous intervals and
IC = exp(0) embeds as the identity matrix on C, the product (3) is an exact Gaussian operator
[t]
[t]
with spinor matrix (19). Moreover, Tr(ρ̃ABC ) = 1 fixes the normalization uniquely to Z(Mrec )−1 ,
√
√
[t]
and applying the homomorphism once more to ρABC ρ̃ABC ρABC yields exp(hln M [t] )/(Z1 Z2 ),
3
√
[t]
whose square root has trace Z((M3 )1/2 )/ Z1 Z2 , giving (20) (cf. [1]). The algebraic Cayley
inversion (m − 1)/(m + 1) = ν and partition-factor identity m + m−1 + 2 = 4/(1 − ν 2 ) are
machine-checked in TFIMSpectralCore.lean.
Table 1 cross-validates Theorem 4.2 directly against full 2N Hilbert-space ED across N ∈
{7, 9, 11} and β ∈ {4, 8, 12}, confirming agreement to 10−11 –10−17 everywhere (once arbitraryprecision arithmetic with dps ≥ 175 at β = 12 is used to resolve the condition number ∼ e4β(J+hx )
[t]
−1/2
of M3 , and tol = 10−13 is applied to ρB
in float64 ED).

5

Numerical Benchmarks, Controls, and Diagnosis of Version 1

All numerical benchmarks are generated deterministically by scripts/run_tfim_benchmarks.py
(saved in data/tfim_benchmarks.json) and plotted by scripts/generate_figures.py. For
hz = 0 and δ ≥ 0 at N ≤ 11, we exploit Z2 parity block-diagonalization via the local Hadamard
basis H ⊗N (which preserves every tripartition entropy and fidelity identically while halving matrix
−1/2
dimension to 2N −1 × 2N −1 ) with explicit spectral cutoff tol = 10−13 on ρB ; for hz = 0.5 we run
full 2N ED; for true fixed-|A| = |C| = 2 scaling at N ∈ {12, 13, 14} (w ∈ {8, 9, 10}) and rotated Petz
checks we use the arbitrary-precision Gaussian engine (Theorem 4.2); and for extended fixed-|C| = 2
CMI scaling up to w = 24 (N = 28) we evaluate the 2N × 2N Majorana covariance spectrum
directly.

5.1

Fixed-N vs. Fixed-|C| Collar Scaling and Quantitative Shrinkage Bias

Figure 1 and Table 2 compare fixed-N = 11 sweeps directly against the true fixed-|A| = |C| = 2
protocol (N = w + 4) on identical grids and explicit thresholds (ε = 10−3 for Petz, εI = 10−2 for
9


(a) Petz recovery distance (B → BC, open markers = censored)
Petz
Petz collar length deff
(ε = 10−3)

8
6
4
2
0.6

0.7

0.8

0.9

1.0

1.1

Transverse field hx/J

1.2

1.3

(b) CMI companion distance on matched sweeps
Fixed-|C| = 2, β = 12 (hz = 0)
Fixed-N = 11, β = 12 (hz = 0)
Fixed-|C| = 2, β = 8 (hz = 0)
Fixed-N = 11, β = 8 (hz = 0)
ℤ2-sym dimer δ = 0.85, β = 8
Longitudinal hz = 0.5, β = 8

10
CMI
CMI collar length deff
(εI = 10−2)

Fixed-|C| = 2, β = 12 (hz = 0)
Fixed-N = 11, β = 12 (hz = 0)
Fixed-|C| = 2, β = 8 (hz = 0)
Fixed-N = 11, β = 8 (hz = 0)
ℤ2-sym dimer δ = 0.85, β = 8
Longitudinal hz = 0.5, β = 8

10

8
6
4
2

1.4

0.6

0.7

0.8

0.9

1.0

1.1

Transverse field hx/J

1.2

1.3

1.4

Figure 1: Effective collar lengths across hx /J ∈ [0.6, 1.4] comparing fixed-N = 11 (|A| = 2,
shrinking |C| = 9 − w, dashed) against true fixed-|A| = |C| = 2 (N = w + 4, solid) at β ∈ {8, 12},
together with two gapped controls: symmetry-breaking longitudinal field hz = 0.5 (gray dotted)
and Z2 -symmetric dimerized chain δ = 0.85 (hx,c = 0.527, teal dash-dot). (a) Standard Petz
−3
−2
CMI
recovery distance dPetz
eff (ε = 10 ) (B → BC); (b) CMI companion distance deff (εI = 10 ) on
the exact same sweeps. Open markers plot right-censored points (deff > wmax , formally none in
Definition 2.2) at their vertical ceiling wmax (wmax = 8 for fixed-N = 11 at β = 12, wmax = 9 for
fixed-|C| = 2 at β = 12, and wmax = 10 for fixed-|C| = 2 at β = 8); vertical dashed line marks
hx = J.
CMI). Four decisive quantitative conclusions emerge:
1. Sharp criticality peak at hx ≈ 1 in both protocols and both metrics: At β = 8,
−3
dPetz
eff (10 ) peaks squarely at hx = 1.00 (5.778 at fixed-N = 11; 5.597 at fixed-|C| = 2),
dropping to 3.001/3.245 at hx = 0.60 and 4.352/4.259 at hx = 1.40. The matched CMI distance
−2
dCMI
eff (10 ) exhibits an even sharper peak (6.579 at hx = 0.96 and 6.459 at hx = 1.00 for
fixed-N = 11; 6.329 at hx = 1.00 for fixed-|C| = 2).
2. Direct confirmation of the downward |C|-shrinkage bias at β = 12: At N =
11, β = 12, our fixed-N ED reproduces Version 1’s extended-collar spot-checks to 0.003
sites: dfixed−N
(10−3 ) = 7.713 at hx = 0.96 (v1: 7.710) and 7.630 at hx = 1.00 (v1: 7.627).
eff
Removing target shrinkage via fixed-|C| = 2 (N = w + 4) raises these values by +0.576 and
+0.513 sites to 8.289 (hx = 0.96) and 8.143 (hx = 1.00), directly verifying Theorem 2.4’s
downward-bias sign when |C| shrinks below 2.
3. Competing total-chain finite-size effect at small w: At β = 8 and hx ∈ [0.9, 1.4], the
crossing occurs at w ∈ [4.3, 5.8], where fixed-N = 11 has |C| = 9 − w ∈ [3.2, 4.7] > 2; hence
fixed-N = 11 has a larger target |C| than fixed-|C| = 2, yielding slightly larger deff (5.778
vs. 5.597 at hx = 1.00). Conversely, deep in the ferromagnetic phase (hx = 0.6, 0.7) where
w ≈ 3–4, the fixed-|C| = 2 chain has shorter total length N = w + 4 ∈ {7, 8} < 11, amplifying
fixed−|C|
finite-chain Z2 parity splitting ∆split ∼ (hx /J)N and slightly raising deff
(4.143 vs. 3.769
at hx = 0.70).
4. Flat controls and critical-shift verification (Table 3): Both the symmetry-breaking
CMI
control (hz = 0.5: dPetz
eff ∈ [1.000, 1.292], deff = 1.000) and the Z2 -symmetric gapped dimerized
control (δ = 0.85, hx,c = 0.527: dPetz
∈ [1.933, 2.110], dCMI
∈ [1.152, 2.008]) are featureless
eff
eff
across [0.7, 1.3]. Crucially, under weak Z2 -symmetric dimerization (δ = 0.25, exact critical
point hx,c = 0.9682 by Theorem 4.1), the Petz peak shifts cleanly left from hx = 1.00 (5.374) to
hx = 0.96 (5.390), proving that deff tracks bulk gap closure rather than Z2 symmetry breaking.
10


Table 2: Fixed-N = 11 (|A| = 2, |C| = 9 − w) vs. true fixed-|A| = |C| = 2 (N = w + 4) effective
−3
CMI
−2
collar widths dPetz
eff (ε = 10 ) (B → BC) and deff (εI = 10 ) at hz = 0. Dashes indicate off-grid
points omitted from the β = 12 fixed-|C| sweep.
β = 8, Petz (ε = 10−3 )

β = 12, Petz (ε = 10−3 )

β = 8, CMI (εI = 10−2 )

hx /J

Fixed-N = 11

Fixed-|C| = 2

Fixed-N = 11

Fixed-|C| = 2

Fixed-N = 11

Fixed-|C| = 2

0.60
0.70
0.80
0.90
0.96
1.00
1.10
1.20
1.30
1.40

3.001
3.769
4.805
5.608
5.771
5.778
5.576
5.202
4.774
4.352

3.245
4.143
4.999
5.519
—
5.597
5.368
4.999
4.628
4.259

3.466
4.963
7.059
7.678
7.713
7.630
7.200
6.524
5.711
4.906

—
5.501
7.080
8.159
8.289
8.143
7.341
6.442
5.568
—

2.436
3.442
5.052
6.421
6.579
6.459
5.685
4.698
3.860
3.225

2.844
4.047
5.395
6.390
—
6.329
5.409
4.452
3.690
3.111

Table 3: Multi-control comparison at fixed-N = 11, β = 8 (|A| = 2, collar grid w ∈ {1, . . . , 6},
hence wmax = 6): symmetry-breaking longitudinal control (hz = 0.5), Z2 -symmetric strictly gapped
dimerized control (δ = 0.85, hx,c = 0.527), and Z2 -symmetric weak-dimerization critical-shift test
(δ = 0.25, hx,c = 0.9682).

hz = 0.5, δ = 0

hz = 0, δ = 0.85 (gapped)

hz = 0, δ = 0.25 (hx,c = 0.968)

hx /J

−3
dPetz
eff (10 )

−2
dCMI
eff (10 )

−3
dPetz
eff (10 )

−2
dCMI
eff (10 )

−3
dPetz
eff (10 )

−2
dCMI
eff (10 )

0.70
0.90
0.96
1.00
1.10
1.30

1.000
1.000
—
1.000
1.097
1.292

1.000
1.000
—
1.000
1.000
1.000

2.097
2.110
—
2.081
2.047
1.933

2.008
1.731
—
1.583
1.436
1.152

3.770
5.298
5.390
5.374
5.153
4.427

3.626
>6
>6
5.998
5.176
3.527

5.2

Exponential Decay Rates µPetz vs. µCMI and Extended CMI Scaling

B→BC (w) (w = 1 . . . 10) and I (A : C|B)
Figure 2 and Table 4 quantify the exponential decay of EPetz
ρ
(w = 1 . . . 24) under fixed-|A| = |C| = 2 at β = 8. Both fitted decay rates reach crisp minima right
at hx = 1.00 (µPetz = 0.7505 site−1 , µCMI = 0.4288 site−1 ). Critically, their ratio µPetz /µCMI is not
a constant 2.0 as informally cited in Version 1: it varies systematically across the phase diagram
from 1.265 (hx = 1.40) and 1.305 (hx = 0.60) to a peak of 1.750 at hx = 1.00. In every tested
B→BC (w) < I (A : C|B), by a
TFIM point, standard Petz error remains strictly below CMI (EPetz
ρ
factor 1.5–622× across all 744 nonzero benchmark points, 1.75–113× on fixed-|C| = 2 at β = 8,
and 4.19–20.4× across the six Table 4 rotated-Petz points), and scanning the modular rotation
parameter t ∈ [0, 2] (Table 4, right, and Figure 3b) shows that the unrotated map (t = 0) strictly
[t]
minimizes EPetz (w) over t ∈ [0, 2] in this model family.

5.3

Direction Asymmetry, Monotonicity Audit, and Diagnosis of Version 1
Sweeps

1. Finite-chain direction asymmetry (Figure 3a): At fixed N = 9 and N = 11 (|A| = 2,
B→BC and E B→AB reaches 10%–35%
|C| = N − 2 − w), the relative discrepancy between EPetz
Petz
whenever |C| =
̸ 2, and collapses to machine precision (≤ 10−14 ) exclusively at the reflectionsymmetric collar widths w = 5 (N = 9) and w = 7 (N = 11) where |C| = |A| = 2, confirming
Theorems 3.2 and 3.3.
11


(b) Decay rates and ratio μPetz/μCMI (β = 8)

10−1

10−3
10−4
10−5
10−6

10−8
10−9

hx = 0.7 (ferro) (EPetz)

hx = 1.3 (para) (EPetz)

hx = 1.0 (critical) (EPetz)

hx = 1.0 (critical) (CMI)

Dimer δ = 0.85 (EPetz)
hz = 0.5 (EPetz)

2.5

10.0

hx = 0.7 (ferro) (CMI)

5.0

7.5

2.2

Naive factor 2

2.0

Rate ratio μPetz/μCMI

10−2

10−7

μPetz (w ∈ [4, 10])
μCMI (w ∈ [4, 10])
Ratio μPetz/μCMI

1.2

Fitted decay rate μ (site−1)

Error EPetz(w) / CMI Iρ(A : C|B) (nats)

(a) Fixed-|C| decay profiles at β = 8

1.8

1.0

1.6
0.8

1.4
1.2

0.6

hx = 1.3 (para) (CMI)

12.5

15.0

1.0
17.5

Collar width w (fixed |A| = |C| = 2, N = w + 4)

0.4

20.0

0.6

0.7

0.8

0.9

1.0

1.1

Transverse field hx/J

1.2

1.3

1.4

0.8

Figure 2: (a) Semilog decay profiles under true fixed-|A| = |C| = 2 (N = w + 4) at β = 8 for
B→BC (w) (w ≤ 10) and CMI I (A : C|B) (w ≤ 20) at h ∈ {0.7, 1.0, 1.3},
standard Petz error EPetz
ρ
x
plus gapped controls (δ = 0.85 and hz = 0.5 at hx = 1.0). (b) Log-linear least-squares decay rates
µPetz and µCMI fitted on w ∈ [4, 10] at β = 8 (left axis) and their ratio µPetz /µCMI (right axis, teal
dashed), refuting a phase-independent factor of 2.
Table 4: Fixed-|A| = |C| = 2 log-linear decay rates (site−1 ) fitted over w ∈ [4, 10] at β = 8 (left)
[t]
and rotated Petz recovery errors EPetz (w) vs. CMI Iρ (A : C|B) at β = 8 (right).
hx /J
0.60
0.70
0.80
0.90
1.00
1.10
1.20
1.30
1.40

µPetz
1.2717
1.1958
0.9855
0.8079
0.7505
0.7568
0.8115
0.9021
1.0046

µCMI
0.9743
0.7524
0.5776
0.4635
0.4288
0.4713
0.5627
0.6757
0.7943

µPetz /µCMI
1.305
1.589
1.706
1.743
1.750
1.606
1.442
1.335
1.265

(hx , w)

Iρ (A : C|B)

t=0

t = 0.5

t = 1.0

t = 2.0

(0.7, 4)
(0.7, 6)
(1.0, 4)
(1.0, 6)
(1.3, 4)
(1.3, 6)

1.037 × 10−2

1.178 × 10−3

2.595 × 10−3

1.079 × 10−2

4.362 × 10−2
1.477 × 10−2
9.169 × 10−2
6.836 × 10−2
1.309 × 10−2
4.637 × 10−3

2.283 × 10−3
2.957 × 10−2
1.152 × 10−2
7.874 × 10−3
1.836 × 10−3

1.117 × 10−4
3.520 × 10−3
7.358 × 10−4
1.878 × 10−3
2.609 × 10−4

2.994 × 10−4
7.772 × 10−3
2.047 × 10−3
2.945 × 10−3
5.820 × 10−4

2.110 × 10−3
2.561 × 10−2
1.076 × 10−2
5.652 × 10−3
1.599 × 10−3

2. Monotonicity violation audit: Across all 119 sweeps (> 700 collar-width transitions), zero
B→BC , E B→AB , or I occur above the numerical noise
physical monotonicity violations of EPetz
ρ
Petz
floor. The only three transitions exceeding 10−12 occur in the strongly gapped N = 9, hz =
0.5, hx = 0.70 control between w = 5 and w = 6 where EPetz ≤ 4.9 × 10−12 has already
saturated to floating-point roundoff. Thus Ebest (w) acts solely as a numerical stabilizer near
machine zero and masks no physical oscillations.
3. Diagnosis of Version 1 Figure 1 and N = 9 sequences: Re-evaluating fixed-N = 11, β = 8
with wmax = 5 across candidate thresholds shows that ε = 10−3 censors [0.9, 1.2] (> 5),
whereas ε = 3 × 10−3 yields uncensored values (2.85, 3.59, 4.22, 4.38, 4.23, 3.95, 3.62) across
hx ∈ {0.7, . . . , 1.3}—matching Version 1 Figure 1’s uncensored 4.2–4.4 plateau (whose threshold ε was omitted in Version 1). Similarly, on the explicit 7-point N = 9, β = 12 grid
−2
hx ∈ {0.7, 0.8, 0.9, 1.0, 1.1, 1.2, 1.3}, we obtain discrete dPetz
disc (10 ) = (3, 4, 5, 5, 4, 4, 3) (interpoCMI
lated: 2.398, 3.570, 4.216, 4.220, 3.863, 3.303, 2.753) and ddisc (3×10−2 ) = (3, 5, 6, 6, 5, 4, 3) (interpolated: 2.649, 4.969, 5.511, 5.126, 4.182, 3.210, 2.509, with the central two points hx ∈ {0.9, 1.0}
(ddisc = 6) censoring at wmax = 5), resolving Version 1’s 6-vs-7-point grid and integer-vsinterpolated discrepancies.

12


(a) Direction asymmetry & reflection-symmetry zeros (β = 8)

10−4
10−6

10−10
10−12

N = 9, hx = 0.7

N = 11, hx = 1.0

N = 9, hx = 1.0

N = 11, hx = 1.3

N = 11, hx = 0.7

10−14
1

2

N = 9, hx = 1.3

3

4

|C| = |A| = 2 (N = 11)

10−8

5

6

7

Collar width w (fixed N, |A| = 2, |C| = N − 2 − w)

(b) Rotated Petz vs. standard Petz (t = 0) & CMI dotted (β = 8)

10−1
[t]
Recovery error EPetz
(w) (nats)

10−2

|C| = |A| = 2 (N = 9)

B → BC
B → BC
B → AB
Relative asymmetry |EPetz
− EPetz
|/EPetz

100

10−2

10−3
hx = 1.0, w = 6 (EPetz)

hx = 0.7, w = 6 (EPetz)

hx = 1.3, w = 4 (EPetz)

hx = 1.0, w = 4 (EPetz)

hx = 1.3, w = 6 (EPetz)

[t]

[t]

[t]

10−4
8

hx = 0.7, w = 4 (EPetz)

[t]

[t]

0.00

0.25

0.50

0.75

1.00

1.25

[t]

1.50

1.75

Modular rotation parameter t in B[t]→ BC

2.00

B→BC − E B→AB |/E B→BC vs. collar width w
Figure 3: (a) Relative Petz direction asymmetry |EPetz
Petz
Petz
at fixed N = 9 (solid) and N = 11 (dashed), β = 8. Asymmetry reaches 10%–35% on asymmetric
partitions (|A| ̸= |C|) and drops to machine-precision zero (∼ 10−15 ) precisely at the reflectionsymmetric points w = 5 (N = 9) and w = 7 (N = 11) where |C| = |A| = 2 (Theorem 3.2).
[t]
(b) Rotated Petz recovery error EPetz (w) vs. t ∈ [0, 2] at fixed-|C| = 2, β = 8, compared against
CMI (dotted horizontal lines for w = 4).

6

Formal Verification Architecture and Reproducibility

To maintain a sharp boundary between machine-checked mathematical theorems and floating-point
/ arbitrary-precision numerical benchmarks, the public MIT repository (https://github.com/llu
iseriksson/tfim-petz-recovery-criticality-v2, tag v1.0.0) separates its verification into
three independent layers:
1. Standalone zero-Mathlib Lean 4.36.0 (lean/): The modules PetzDistanceCore.lean,
PetzAsymmetryWitness.lean, TFIMSpectralCore.lean, and AuditAxioms.lean build under -DwarningAsError=true with zero sorry, zero warnings, and zero native_decide; all
49 audited headline declarations depend strictly on propext, Classical.choice, and
Quot.sound (Table 5).
2. AST-audited zero-float exact Python/SymPy (src/, tests/): The auditor
src/ast_zero_float_audit.py parses every AST in src/ and tests/ to enforce zero
float/complex literals, zero float() casts, and zero numerical-library imports. Exact rational
and symbolic verification in src/exact_verify.py passes all 6 suites using Python integers,
fractions.Fraction, and SymPy Rational/Matrix; pytest -W error passes 7/7 tests.
3. Numerical benchmark and plotting layer (scripts/, data/): Explicitly segregated outside the zero-float audited core, scripts/run_tfim_benchmarks.py regenerates
data/tfim_benchmarks.json and scripts/generate_figures.py regenerates Figures 1–3
and all summary tables.
Explicit formalization boundary: Lean 4.36.0 proves all ordered-field distance calculus,
downward-bias theorems, classical Ising and product Markov exactness, 2 × 2 orthogonal invariance, the full-rank rational Petz direction-asymmetry witness, TFIM dispersion / gap closure /
Kramers–Wannier / dimerized control identities, N = 2 finite-chain exact spectral witnesses, and
Majorana-Spinor Cayley/partition algebraic identities. General von Neumann entropy strong subadditivity, the universal rotated-Petz inequality (6) [8, 9], and the continuous Lie-group exponential
Spin(2N, C) → SO(2N, C) in Theorem 4.2 rely on established mathematical physics results and
are verified in finite dimensions via exact SymPy Lie-bracket closure (Suite 6) and 10−12 –10−17 ED
cross-validation (Table 1).
Exact reproduction commands:
13


Table 5: Cross-reference of paper theorems to standalone zero-Mathlib Lean 4.36.0 modules (49
audited declarations in lean/AuditAxioms.lean) and zero-float exact Python/SymPy suites.
Paper Result

Lean Module

Headline Audited Declarations (Count)

Exact Python

OrdField/QField base PetzDistanceCore
Theorem 2.3
PetzDistanceCore
Theorem 2.4
PetzDistanceCore

AST audit
Suite 1
Suite 1

Proposition 2.6

instOrdFieldQField (1)
bestEnv_*, discDist_*, interpFrac_* (12)
discDist_mono_profile, interpDist_mono_profile, cmi_*
(4)
PetzDistanceCore
bures_fidelity_chain, fidelity_log_*,
classical_quadratic_* (3)
PetzDistanceCore
classical_markov_petz_exact, paramagnetic_product_*
(2)
PetzAsymmetryWitness tr_mul_comm, det_mul, petz_det_equal, orth_invar_*,
cqc_reflection_* (6)
PetzAsymmetryWitness asym_sqrt_*, asym_marginals_*, asym_all_blocks_posDef,
asym_petz_* (6)
TFIMSpectralCore
tfim_dispSq_*, tfim_gap_closure_iff, tfim_kramers_*,
bogoliubov_*, dimerized_* (9)
TFIMSpectralCore
n2_tfim_charpoly_factor, n2_tfim_parity_*,
n2_tfim_ground_*, n2_tfim_rational_* (4)
TFIMSpectralCore
majorana_cayley_inv_identity,
majorana_spinor_z_factor (2)

Suite 1

3 modules

6 suites, 7/7

Theorem 3.1
Theorem 3.2
Theorem 3.3
Theorem 4.1(1–2)
Theorem 4.1(3)
Theorem 4.2 (alg.)
Total

49 audited declarations (0 sorry, 0 native_decide)

Suite 2
Suite 3
Suite 3
Suite 4
Suite 5
Suite 6

lake build && lake env lean -DwarningAsError=true lean/AuditAxioms.lean
python src/ast_zero_float_audit.py && python src/exact_verify.py
pytest -W error -v
python scripts/run_tfim_benchmarks.py && python scripts/generate_figures.py

7

Scope, Limitations, and Outlook

All analytical and numerical results in this study are explicitly scoped to finite-size, finitetemperature 1D quantum spin chains:
• No thermodynamic divergence claimed: At any fixed finite β > 0, the 1D TFIM has a finite
thermal correlation length and exponential CMI decay [11, 2]. The observed peak in deff (ε) and
minimum in µPetz , µCMI near hx = J represent a finite-temperature quantum-critical crossover
diagnostic, not an infinite-volume divergence.
• Open-boundary parity effects: On finite open chains with hz = 0, the exponentially small
Z2 parity splitting in the ferromagnetic phase (hx < J) interacts with total chain length N ,
creating a subtle difference between fixed-N and growing-N = w + 4 sweeps at small w in the
ordered phase. Embedding a fixed (|A|, |C|) tripartition inside a large periodic or open bulk
(Nbulk ≫ w) is a natural next step.
• Non-Gaussian interacting scaling: Theorem 4.2 reduces Petz recovery to O(N 3 ) matrix algebra
strictly on the free-fermion line hz = 0 (for arbitrary bond dimerization δ). Extending fixed-|C|
1/2
Petz recovery at hz ̸= 0 beyond N ≈ 12 requires tensor-network (MPO) approximations of ρBC
−1/2
and ρB .

References
[1] Leonardo Banchi, Paolo Giorda, and Paolo Zanardi. Quantum information-geometry of
dissipative quantum phase transitions. Physical Review E, 89(2):022102, 2014.
[2] Andreas Bluhm, Ángela Capel, and Antonio Pérez-Hernández. Exponential decay of mutual
information for Gibbs states of local Hamiltonians. Quantum, 6:650, 2022.

14


[3] Lluis Eriksson. Beyond Gaussianity: Extending the clustering-recovery bridge. AIRR.SCIENCE
record ARR-2025-6NR077ZRZ19NJ8RG, 2025.
[4] Lluis Eriksson. Clustering, recovery, and locality in algebraic quantum field theory: Quantitative bounds via split inclusions and modular theory. AIRR.SCIENCE record ARR-20257GXFT1VQV98JNA6Q, 2025.
[5] Lluis Eriksson. Modular recovery from split inclusions: A B-minimal bridge from QFT
collar geometry to approximate state reconstruction. AIRR.SCIENCE record ARR-20265BJDY6QKSH9QBTQS, 2026.
[6] Lluis Eriksson. A non-Gaussian clustering-recovery bridge via conditional mutual information:
Interacting Gibbs states, explicit Petz benchmarks, and a conditional link to entanglement
wedge reconstruction. AIRR.SCIENCE record ARR-2026-7RASMSMHWW8PM9S8, 2026.
[7] Maurizio Fagotti and Pasquale Calabrese. Entanglement entropy of two disjoint blocks in XY
chains. Journal of Statistical Mechanics: Theory and Experiment, 2010(04):P04016, 2010.
[8] Omar Fawzi and Renato Renner. Quantum conditional mutual information and approximate
Markov chains. Communications in Mathematical Physics, 340(2):575–611, 2015.
[9] Marius Junge, Renato Renner, David Sutter, Mark M. Wilde, and Andreas Winter. Universal
recovery maps and approximate sufficiency of quantum relative entropy. Annales Henri
Poincaré, 19(10):2955–2978, 2018.
[10] Kohtaro Kato and Fernando G. S. L. Brandão. Quantum approximate Markov chains are
thermal. Communications in Mathematical Physics, 370(1):117–149, 2019.
[11] Tomotaka Kuwahara, Kohtaro Kato, and Fernando G. S. L. Brandão. Clustering of conditional
mutual information for quantum Gibbs states above a threshold temperature. Physical Review
Letters, 124(22):220601, 2020.
[12] Elliott Lieb, Theodore Schultz, and Daniel Mattis. Two soluble models of an antiferromagnetic
chain. Annals of Physics, 16(3):407–466, 1961.
[13] Ingo Peschel. Calculation of reduced density matrices from correlation functions. Journal of
Physics A: Mathematical and General, 36(14):L205–L208, 2003.
[14] Dénes Petz. Sufficient subalgebras and the relative entropy of states of a von Neumann algebra.
Communications in Mathematical Physics, 105(1):123–131, 1986.
[15] Pierre Pfeuty. The one-dimensional Ising model with a transverse field. Annals of Physics,
57(1):79–90, 1970.
[16] Subir Sachdev. Quantum Phase Transitions. Cambridge University Press, 2nd edition, 2011.
[17] Armin Uhlmann. The “transition probability” in the state space of a ∗-algebra. Reports on
Mathematical Physics, 9(2):273–279, 1976.

15
