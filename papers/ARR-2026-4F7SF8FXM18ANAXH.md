# Architecture-Dependent Decoherence Suppression in Passive Quantum Networks: Irreducible Channel Mixing, Squared Rate Gaps, and the Price in Dwell Time

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4F7SF8FXM18ANAXH/](https://airr.science/papers/ARR-2026-4F7SF8FXM18ANAXH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4F7SF8FXM18ANAXH/ARR-2026-4F7SF8FXM18ANAXH-v2.pdf](https://airr.science/papers/ARR-2026-4F7SF8FXM18ANAXH/ARR-2026-4F7SF8FXM18ANAXH-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4F7SF8FXM18ANAXH` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, passive quantum networks, decoherence suppression, Blaschke products, Schur transfer functions, Kossakowski matrix, Ramsey dephasing, group delay, full-spark tangential interpolation, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.35/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264f7sf8fxm18anaxh.v2](https://n2t.net/ark:/77985/a1arr20264f7sf8fxm18anaxh.v2)

## How to Cite

> Lluis Eriksson (2026). Architecture-Dependent Decoherence Suppression in Passive Quantum Networks: Irreducible Channel Mixing, Squared Rate Gaps, and the Price in Dwell Time. AIRR.SCIENCE, ARR-2026-4F7SF8FXM18ANAXH (v2). https://airr.science/papers/ARR-2026-4F7SF8FXM18ANAXH/

```bibtex
@article{arr_2026_4f7sf8fxm18anaxh,
  author  = {Lluis Eriksson},
  title   = {{Architecture-Dependent Decoherence Suppression in Passive Quantum Networks: Irreducible Channel Mixing, Squared Rate Gaps, and the Price in Dwell Time}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4F7SF8FXM18ANAXH (v2)},
  url     = {https://airr.science/papers/ARR-2026-4F7SF8FXM18ANAXH/},
}
```

## Abstract

Can passive reservoir filtering suppress decoherence more strongly when its channel mixing is irreducible, even after passband responses and rational common-denominator complexity are fixed? We give an explicit affirmative separation, together with the physical resources that pay for it. For every integer S >= 5, we construct a causal three-signal/three-loss-port inner transfer S_S(z) whose signal block G_S(z) is a rational Schur function with numerator degree at most S + 4 and common denominator degree S. It obeys M = 3(S - 1) exact delayed tangential calibrations at pairwise distinct passband nodes in I_p = [-pi/6, pi/6] whose signatures are full spark (every three span C^3). On the two stop arcs I_s = [-pi, -5pi/6] U [5pi/6, pi], sup_{theta in I_s} ||G_S(e^{i theta})||_op <= eps_S:= (pi S/6 + 1/2) e^{-9S/20}. In contrast, every rational transfer of the same bidegree possessing a constant nontrivial reducing channel and obeying the same calibrations retains stopband operator norm at least one, via a scalar root-count obstruction exposed by the full-spark signatures. We strengthen this exact separation with a quantitative finite-error theorem: for calibration defect Delta(Q) and sampled left-reduction defect beta_u(Q), comparator leakage is at least [1 - C_S(Delta(Q) + beta_u(Q))]_+ for an explicit finite-matrix constant C_S, while a scalar Schur competitor proves that every valid constant must grow at least as 2 e^{9S/20}(1 + o(1)); uniform robustness is impossible for these clustered calibrations. The lossless six-port completion uses only three repeated scalar Blaschke all-pass elements, balanced Hadamard interferometers, and paraunitary discrete Fourier transform (DFT) delays, verifying physical passivity directly. For a uniformly nondegenerate bath spectral density j_- I <= J(omega) <= j_+ I in the stopband, the filtered excess Kossakowski matrix obeys ||Gamma_{G_S}(omega)||_op <= j_+ eps_S^2, whereas every calibrated reducing comparator retains a directional rate at least j_-. Formulated cleanly in the bosonic sideband-mode representation with harmonically modulated quadrature coupling at a stopband frequency theta(Omega_s) in I_s, all three auxiliary vacuum ports close into the architecture-independent baseline kappa_0 I_3, yielding a certified total Ramsey-rate advantage at least (kappa_0 + j_-)/(kappa_0 + j_+ eps_S^2). Finally, we prove a sharpened delay-price theorem: if any degree-S (S >= 1) Blaschke interferometer arm p = (1 + B)/2 achieves leakage at most eps in (0, 1) on a connected arc of length L > 0, its peak group delay is at least LS/(4 arcsin eps), tightening the peak-delay frontier to 1/delta <= csc^2(LS/(4D)) ~ (4D/(LS))^2. Irreducible passive mixing therefore moves a coherence-maintenance boundary by transferring the resource into passive dwell time, vacuum noise, and conditioning rather than erasing it. All 19 machine-checked algebraic cores (standalone zero-Mathlib Lean 4.36.0), AST-audited zero-float SymPy verifications, 65-digit multiprecision ledgers, and figures are publicly reproducible at https://github.com/lluiseriksson/passive-quantum-decoherence-architecture-v2 (tag v1.0.0).

## Full Text

--- Page 1 ---
Architecture-Dependent Decoherence Suppression in
Passive Quantum Networks:
Irreducible Channel Mixing, Squared Rate Gaps, and
the Price in Dwell Time
Lluis Eriksson
Independent Researcher, Östersund, Sweden
lluiseriksson@gmail.com · editor@airr.science
AIRR.SCIENCE Record ARR-2026-4F7SF8FXM18ANAXH (v2)
6 December 2026
Abstract
Can passive reservoir filtering suppress decoherence more strongly when its channel
mixing is irreducible, even after passband responses and rational common-denominator
complexity are fixed? We give an explicit affirmative separation, together with the physical
resources that pay for it. For every integer S ≥ 5, we construct a causal three-signal/three-
loss-port inner transfer SS(z) whose signal block GS(z) is a rational Schur function
with numerator degree at most S + 4 and common denominator degree S. It obeys
M = 3(S− 1) exact delayed tangential calibrations at pairwise distinct passband nodes in
Ip = [−π/6,π/6] whose signatures are full spark (every three span C3). On the two stop
arcs Is = [−π,−5π/6] ∪ [5π/6,π],
sup
θ∈Is
∥GS(eiθ)∥op ≤εS :=
(πS
6 + 1 2 ) e−9S/20.
In contrast, every rational transfer of the same bidegree possessing a constant nontrivial
reducing channel and obeying the same calibrations retains stopband operator norm at least
one, via a scalar root-count obstruction exposed by the full-spark signatures. We strengthen
this exact separation with a quantitative finite-error theorem: for calibration defect ∆(Q)
and sampled left-reduction defect βu(Q), comparator leakage is at least [1 −CS(∆(Q) +
βu(Q))]+ for an explicit finite-matrix constant CS, while a scalar Schur competitor proves
that every valid constant must grow at least as 2e9S/20(1 + o(1)); uniform robustness
is impossible for these clustered calibrations. The lossless six-port completion uses only
three repeated scalar Blaschke all-pass elements, balanced Hadamard interferometers,
and paraunitary discrete Fourier transform (DFT) delays, verifying physical passivity
directly. For a uniformly nondegenerate bath spectral density j−I ⪯J(ω) ⪯j+I in the
stopband, the filtered excess Kossakowski matrix obeys ∥ΓGS (ω)∥op ≤j+ε2 S, whereas every
calibrated reducing comparator retains a directional rate at least j−. Formulated cleanly
in the bosonic sideband-mode representation with harmonically modulated quadrature
coupling at a stopband frequency θ(Ωs) ∈ Is, all three auxiliary vacuum ports close
into the architecture-independent baseline κ0I3, yielding a certified total Ramsey-rate
advantage at least (κ0 + j−)/(κ0 + j+ε2 S) for every complex contrast vector c ∈ C3.
Finally, we prove a sharpened delay-price theorem: if any degree-S (S ≥ 1) Blaschke
interferometer arm p = (1 + B)/2 achieves leakage at most ε∈ (0, 1) on a connected arc of
length L > 0, its peak group delay is at least LS/(4 arcsin ε), tightening the peak-delay
frontier to 1/δ ≤ csc2(LS/(4D)) ∼ (4D/(LS))2. Irreducible passive mixing therefore
moves a coherence-maintenance boundary by transferring the resource into passive dwell
time, vacuum noise, and conditioning rather than erasing it. All 19 machine-checked
1
AIRR.SCIENCE  ·  ARR-2026-4F7SF8FXM18ANAXH v2  [Quantum Physics]  6 Dec 2026

--- Page 2 ---
algebraic cores (standalone zero-Mathlib Lean 4.36.0), AST-audited zero-float SymPy
verifications, 60-digit multiprecision ledgers, and figures are publicly reproducible at https:
//github.com/lluiseriksson/passive-quantum-decoherence-architecture-v2 (tag
v1.0.0).
1 Question, result, and non-claims
Quantum filter functions translate control protocols into frequency-resolved noise response
[11, 1], and passive linear quantum systems admit network and realization theories preserving
the canonical commutation relations [6, 7, 8]. Tangential interpolation can itself be made
physical-realizability- and passivity-preserving [14], and Blaschke–Potapov factors have been
used to identify trapped modes in delayed passive quantum networks [13]. None of those
established ingredients is claimed as new.
The narrower question studied here is architectural. Suppose that a multichannel passive
linear filter must match many directional responses exactly, obeys a fixed rational common-
denominator bidegree ceiling, and admits a lossless passive realization. Is a device whose
channels split after one frequency-independent reciprocal rotation necessarily as capable as one
whose channel geometry varies irreducibly with frequency? We prove that the answer is no:
there is an exponential signal-level separation between an explicit irreducible passive signal
block and every constant-channel reducing comparator. Passing that gap through a uniformly
nondegenerate bath spectral density squares the excess-rate suppression exponent. Pairing this
with a closed vacuum-port accounting and a sharpened group-delay lower bound ensures that
the architecture theorem cannot be misread as a free thermodynamic advantage.
This work develops the operational resource-boundary viewpoint of [3] in a direction
orthogonal to spatial buffer thickness. The protected object is a frequency-resolved coupling
channel: architecture can displace the rate boundary, while poles near the unit circle store
the paying resource as dwell time. The paper makes no claim to derive the Born rule,
solve an interacting many-body buffer, prove a Yang–Mills mass gap, or show that a small
thermodynamic power lower bound is achievable.
The contributions of this version (v2) are:
1. an explicit six-port causal inner completion (Proposition 4.1) requiring no appeal to
black-box synthesis theorems;
2. a fixed-bidegree irreducible/reducing separation under M = 3(S− 1) exact full-spark de-
layed tangential calibrations at provably distinct boundary nodes (Lemma 4.2, Lemma 4.3,
Theorem 5.1);
3. a quantitative finite-error obstruction with an explicit computable conditioning constant
CS on an explicitly defined stopband midpoint grid (Theorem 5.3), paired with a matching
exponential impossibility bound for S-uniform robustness (Theorem 5.4);
4. a squared Kossakowski-rate separation (Corollary 6.1) and a physically consistent, bosonic
sideband-mode closed Ramsey model with strictly Hermitian modulated quadrature
coupling at a stopband frequency θ(Ωs) ∈ Is that accommodates arbitrary complex
contrast vectors c∈ C3 and accounts for all three vacuum ports exactly (Proposition 6.2,
Appendix B);
5. a 4×-sharpened delay-price theorem supθτB(θ) ≥LS/(4 arcsin ε) for any scalar Blaschke
interferometer arm (S ≥ 1) and its 16×-tightened delay-budget rate frontier (Theorem 7.1,
Corollary 7.2), together with an explicit pure-zero FIR contrast explaining the scope of
the ansatz (Remark 7.3);
2

--- Page 3 ---
6. an exact rational passivity no-go explaining why the earlier real-symmetric quadratic
witness of [4] cannot be rescaled to passivity (Proposition 3.1); and
7. a complete machine-checked and reproducible verification package [5] (tag v1.0.0)
comprising 19 zero-Mathlib Lean 4.36.0 theorems (zero sorry, zero warnings, standard
core axioms only), an AST-audited zero-float SymPy verifier, deterministic dense and
60-digit multiprecision audits, a seeded Monte Carlo stress test, and vector PDF figures.
2 Passive transfer model and comparison class
We use the unit-disc causal convention (D = {z ∈ C : |z| < 1}, T = {z ∈ C : |z| = 1}),
in which z represents a one-sample causal delay. A matrix transfer function S(z) is inner
when it is analytic on D and unitary almost everywhere on T. A principal block G(z) of
an inner transfer is Schur: ∥G(z)∥op ≤ 1 on D and at all regular boundary points. In the
passive quantum-optical interpretation, S(eiθ) acts on complex bosonic annihilation operators
in a traveling-wave sideband; the omitted ports carry vacuum inputs and loss outputs, and
boundary unitarity of S(eiθ) preserves the canonical bosonic commutation relations identically.
Delays and stable all-pass factors are included, so the model represents a discrete-time or
sampled traveling-field network rather than an instantaneous scattering matrix.
Define the pass and stop angular sets
Ip =
[
−π 6 , π 6 ] , Is = [ −π, −5π 6 ] ∪ [5π 6 , π ] .
Given boundary nodes zj = eiθj ∈ T and unit signatures vj ∈ C3, the prescribed tangential
calibration is the two-sample delay
Q(zj)vj = z2 jvj. (1)
This common causal delay makes the calibrations compatible with both analyticity on D and a
lossless unit-norm pass response.
Definition 2.1 (Rational common-denominator bidegree class). For S ≥ 1, let RS be the
set of 3 × 3 rational matrix transfers Q(z) = A(z)/d(z), regular on T, whose scalar common
denominator d has no zeros on T (after removing common cancellations) and satisfies deg d≤S,
and whose numerator entries satisfy deg Aab ≤S + 4.
Using upper bounds rather than exact degrees allows pole-zero cancellations and only
strengthens the comparator class. Note that fixing the scalar common-denominator degree
deg d ≤ S is distinct from fixing the Smith–McMillan degree of Q (see Remark 5.2 and
Limitation 10.4).
Definition 2.2 (Constant-channel reducibility). A transfer Q∈RS is reducing if a nonzero
proper subspace E ⊂ C3, independent of z, reduces Q(z) at every regular point: both E and
E⊥ are Q(z)-invariant. In dimension three, either E or E⊥ has dimension one, yielding a
constant unit vector u∈ C3 (a reducing line Cu) and a scalar rational branch q such that
Q(z)u = q(z)u, Q(z)∗u =q(z) u (z∈ T).
This comparator class is strictly larger than simultaneously diagonalizable or commuting
channel transfers: the complementary 2 × 2 block may be fully noncommutative and frequency
dependent.
3

--- Page 4 ---
Proposition 2.3 (Static-split characterization). A transfer Q∈RS has a constant reducing
subspace if and only if there exists a frequency-independent unitary R∈U(3) such that
R∗Q(z)R =
(
Q1(z) 0
0 Q2(z)
)
at every regular point, with both diagonal blocks nonempty. This property is invariant under
constant unitary changes of channel coordinates.
Proof. Choose orthonormal bases of E and E⊥ and concatenate them as the columns of R.
Simultaneous invariance of E and E⊥ forces both off-diagonal blocks of R∗Q(z)R to vanish
identically. Conversely, the span of the columns corresponding to either block reduces Q(z)
for all regular z. Conjugating by another constant unitary simply transports the reducing
subspace.
Thus the comparator is precisely a network that decouples into parallel channel groups
after a static reciprocal basis change. A frequency-dependent diagonalizer is itself a dynamical
filter with poles, delay, and rational degree, so granting it for free would alter the resource
accounting. Distinct constant input and output rotations R∗ 1Q(z)R2 define a broader two-sided
factorization and lie outside the present comparison (Limitation 10.4).
3 Why the earlier zero-phase witness cannot simply be made
passive
The earlier matrix-polynomial construction [4] employed four real-symmetric quadratic tan-
gential constraints. One might ask whether rescaling that witness could render it globally
contractive. The following exact rational calculation shows that this fails prior to any quantum
modeling.
Let
x =
(
1
2 , 1, 3 2 , 7 2
)
, v =
(
(1, 2)⊤, (0, 1)⊤, (−1, 2)⊤, (−1, 1)⊤) ,
and impose P (xj)vj = vj on a real-symmetric 2 × 2 quadratic P (x) = P0 + xP1 + x2P2. Define
R(x) = R0 + xR1 + x2R2 with
R0 =
(
5/6 −1/3
−1/3 5/6
)
, R1 =
(
−2/3 −1/3
−1/3 −11/6
)
, R2 =
(
2/3 2/3
2/3 1
)
.
Proposition 3.1 (Exact Hermitian passivity no-go). Every feasible real-symmetric quadratic
satisfying P (xj)vj = vj for j = 1, 2, 3, 4 has the form Pτ(x) = I + τR(x) for a unique τ ∈ R.
If ∥Pτ(x)∥op ≤ 1 for every real x, then τ = 0.
Proof. In the nine symmetric-entry coordinates (ak,bk,ck)2 k=0, the eight scalar calibration
equations form an 8 × 9 rational linear system of exact rank 8. Direct substitution gives
R(xj)vj = 0 for j = 1, 2, 3, 4, so the affine solution space is precisely Pτ = I + τR. At x = 0,
R(0) = R0 has (1, 1) entry 5/6 > 0 and determinant 7/12 > 0, so e⊤ 1 Pτ(0)e1 = 1 + 5 6 τ > 1
whenever τ > 0. At x = 5/2,
R
(
5
2
)
=
(
10/3 3
3 5/2
)
, det R
(
5
2
)
= −2 3 < 0,
and the explicit vector w = (−9, 10)⊤ satisfies w⊤R(5/2)w = −20 with ∥w∥2 2 = 181, giving
the Rayleigh quotient w⊤Pτ(5/2)w/∥w∥2 2 = 1 − 20 181 τ > 1 whenever τ < 0. Hence only τ = 0
survives.
4

--- Page 5 ---
Both the exact rank-8 affine uniqueness and the complete passivity no-go via the witnesses
e1 and w = (−9, 10)⊤ are machine-checked in Lean 4.36.0 (prop31_affine_uniqueness
and prop31_complete_passivity_nogo) and zero-float SymPy. This obstruction motivates
replacing zero-phase real-symmetric polynomials by causal boundary-phase rational transfers
built inside an explicit lossless six-port completion.
4 Explicit Blaschke–interferometer construction
Fix α = 9/20 and an integer S ≥ 5. Put
rS = 1 −e−αS, br(z) = z−r 1 −rz, BS(z) = ηSbrS (z)S, (2)
where ηS = 1 for odd S and ηS = −1 for even S, so BS(−1) = −1 for all S. Set δS = 1 −rS =
e−9S/20 and
ϕg = (g− 1)δS, Bg(z) = eiϕg BS(z), pg(z) = 1 + Bg(z) 2 , g∈{0, 1, 2}. (3)
Let Fab = 3−1/2ωab (a,b ∈{0, 1, 2}) with ω = e2πi/3 be the unitary 3 × 3 DFT matrix, and
define the causal paraunitary mixers
U(z) = F diag(1,z,z2)F∗, Urev(z) = F diag(z2,z, 1)F∗. (4)
On T, Urev(z) = z2U(z)∗. Define the 3 × 3 signal transfer
GS(z) = U(z) diag
(
p0(z), p1(z), p2(z)
)
Urev(z). (5)
4.1 Direct six-port lossless completion
For each g∈{0, 1, 2}, define the balanced Mach–Zehnder 2 × 2 block
Wg(z) = 1 2
(
1 + Bg(z) 1 −Bg(z)
1 −Bg(z) 1 + Bg(z)
)
= H diag
(
1, Bg(z)
)
H, H = 1√ 2
(
1 1
1 −1
)
. (6)
Each Wg is causal inner and has upper-left signal entry pg(z) and loss coupling entry ℓg(z) =
(1 −Bg(z))/2. Let W (z) be the 6 × 6 permutation-block matrix placing Wg(z) on signal/loss
port pair (g,g + 3) for g = 0, 1, 2, and set
SS(z) = diag
(
U(z), I3
)
W (z) diag
(
Urev(z), I3
)
. (7)
Its upper-left 3 × 3 block is GS(z) and its upper-right 3 × 3 loss block is LS(z) =
U(z) diag(ℓ0(z),ℓ1(z),ℓ2(z)).
Proposition 4.1 (Physical passivity by construction). For every S ≥ 5, SS(z) is a causal
rational inner six-port transfer with det SS(z) = z6B0(z)B1(z)B2(z), and its signal block GS(z)
is a rational Schur transfer in RS.
Proof. Since rS ∈ (0, 1), brS (z) is analytic on D and unimodular on T. Hence every Bg, Wg, W,
U, andUrev iscausalinner; productsandblockdiagonalspreserveinnerness, so SS iscausalinner.
Boundary unitarity of SS implies GS(z)GS(z)∗ + LS(z)LS(z)∗ = I3 on T, hence ∥GS(z)∥op ≤ 1
on T and on D by the maximum modulus principle. The common denominator of GS is
(1−rSz)S, which has degree S and no zeros on T. Each scalar numerator of pg has degree at most
S, while U(z) and Urev(z) are quadratic matrix polynomials contributing at most 2 + 2 = 4 to
the numerator degree, so deg Aab ≤S + 4. Thus GS ∈RS. Finally, det Wg = (det H)2Bg = Bg
and det U = det Urev = z3, giving det SS(z) = z6B0(z)B1(z)B2(z).
5

--- Page 6 ---
Explicit causal inner six-port completion SS(z) (3 signal + 3 vacuum/loss ports)
Urev(z)
DFT + delays
U(z)
DFT + delays
W0(z) = H diag(1, B0(z)) H
W1(z) = H diag(1, B1(z)) H
W2(z) = H diag(1, B2(z)) H
Dotted amber lines: 3 auxiliary vacuum-input / loss-output ports (unitarity closes vacuum covariance exactly)
3 bath
signals
3 filtered
signals
Figure 1: Component-level realization of the causal inner six-port network SS(z). The three
bath signal inputs pass through the reverse paraunitary mixer Urev(z), three parallel lossless
Mach–Zehnder/Blaschke blocks Wg(z), and the forward mixer U(z). Dotted amber lines denote
the three auxiliary vacuum-input/loss-output ports.
The factorization (7) is also an explicit component prescription (Figure 1): three repeated
scalar all-pass elements, three balanced interferometers, two three-mode DFT networks, and inte-
ger sample delays. General cascade realization theorems [8, 10] provide broader context but are
not needed for passivity here. All matrix-algebraic unitarity and signal-row completeness identi-
ties of Proposition 4.1 are machine-checked in Lean 4.36.0 (mz_block_unitary, dft3_unitary,
paraunitary_mixer_identities, and six_port_signal_row_and_vacuum_covariance).
4.2 Pass nodes, distinctness across groups, and full-spark signatures
At any boundary point z∈ T where Bg(z) = 1, define the unit signature
vg,z = U(z)eg. (8)
Then pg(z) = 1, and Urev(z) = z2U(z)∗ yields the exact calibration
GS(z)vg,z = U(z) diag(p0,p1,p2)
(
z2U(z)∗U(z)eg ) = z2U(z)eg = z2vg,z. (9)
Lemma 4.2 (Interior node count and pairwise distinctness). For every S ≥ 5 and each
g ∈ {0, 1, 2}, the open pass arc (−π/6,π/6) contains at least S − 1 distinct solutions of
Bg(eiθ) = 1. Moreover, the solution sets for g = 0, 1, 2 are pairwise disjoint on T. Selecting any
S− 1 interior roots from each group therefore yields M = 3(S− 1) pairwise distinct boundary
nodes zj = eiθj ∈Ip.
Proof. Writebr(eiθ) = eiβr (θ) with continuous unwrapped phase βr on (−π,π) obeyingβr(0) = 0
and
β′ r(θ) = 1 −r2 1 − 2r cos θ + r2 > 0.
Using the tangent half-angle identity tan(βr(θ)/2) = 1+r 1−r tan(θ/2) (verified symbolically in
zero-float SymPy), set r = rS and β0 = βrS (π/6). Since (1 + rS)/(1 −rS) = 2e9S/20 − 1,
β0 = 2 arctan
((
2e9S/20 − 1 ) tan π 12 ) .
6

--- Page 7 ---
We claim β0 > π(1 − 1/S) for every S ≥ 5, equivalently tan(β0/2) > cot(π/(2S)). Since
cot x < 1/x on (0,π/2), it suffices to verify f(S) := (2e9S/20 − 1) tan(π/12) − 2S/π > 0 for
S ≥ 5. At S = 5, (2e9/4 − 1)(2 − √ 3) ≈ 4.8165 > 10/π≈ 3.1831, and for all S ≥ 5,
f′(S) = 9 10e9S/20(2 − √ 3) − 2 π ≥ 9 10e9/4(2 − √ 3) − 2 π ≈ 1.651 > 0.
As θ sweeps (−π/6,π/6), β = βrS (θ) sweeps (−β0,β0) strictly monotonically, with explicit
inverse
θ(β) = 2 arctan
(1 −rS
1 + rS
tan β 2 ) .
Solutions of Bg(eiθ) = 1 correspond to integers k in the open interval for (Sβ +arg ηS +ϕg)/(2π)
as β ∈ (−β0,β0), whose length is Sβ0/π >S− 1. Every open real interval of length strictly
greater than S − 1 contains at least S − 1 integers (machine-checked in Lean 4.36.0 as
open_interval_contains_k_integers).
To verify pairwise distinctness across groups g ∈{0, 1, 2}, observe that Bg(z) = 1 ⇐⇒
BS(z) = e−iϕg . For every S ≥ 5, 0 < δS = e−9S/20 ≤ e−9/4 < 0.11 < π/2. Hence the three
phase offsets ϕ0 = −δS, ϕ1 = 0, ϕ2 = +δS satisfy 0 < |ϕg −ϕg′|≤ 2δS < π for g ̸= g′, so
e−iϕ0 ,e−iϕ1 ,e−iϕ2 are pairwise distinct on T. Therefore no point z∈ T can satisfy Bg(z) = 1
and Bg′(z) = 1 simultaneously for g̸= g′.
For deterministic numerical certification (Section 8), we fix the canonical theorem node
set ZS of size M = 3(S− 1) by selecting, for each g∈{0, 1, 2}, the S− 1 interior roots with
smallest |β| (breaking ties by increasing θ).
Lemma 4.3 (Full spark). Every three distinct signatures in {vg,z : (g,z) ∈ZS} are linearly
independent in C3.
Proof. Left multiplication by the unitary matrix F∗ preserves linear independence, and
F∗vg,z = diag(1,z,z2)F∗eg = 3−1/2(1, t, t2)⊤, t = ω−gz.
As z ranges over the pass arc θ ∈ (−π/6,π/6), the rotated parameters t = ω−gz lie in
three pairwise disjoint open arcs of length π/3 centered at 0, −2π/3, and −4π/3. Thus
distinct pairs (g,z) ∈ ZS produce pairwise distinct values of t. The determinant of any
three columns of F∗[vg1,z1 ,vg2,z2 ,vg3,z3 ] is the nonzero Vandermonde product 3−3/2(t2 −
t1)(t3 − t1)(t3 − t2) ̸= 0 (machine-checked in Lean 4.36.0 as vandermonde_3x3_det and
vandermonde_full_spark_nonzero).
4.3 Stopband leakage
Lemma 4.4 (Analytic stopband envelope). For every S ≥ 5 and every θ∈Is,
∥GS(eiθ)∥op ≤εS :=
(πS
6 + 1 2 ) e−9S/20 < 1. (10)
Proof. Because U(eiθ) and Urev(eiθ) are unitary on T, ∥GS(eiθ)∥op = maxg∈{0,1,2}|pg(eiθ)|. On
either stop arc of Is, cos θ≤−
√
3/2 < 0, so 1 − 2rS cos θ + r2 S ≥ 1 + √ 3 rS + r2 S > 1, whence
the Poisson kernel satisfies
β′ rS (θ) = 1 −r2 S 1 − 2rS cos θ + r2 S ≤ 1 −r2 S.
7

--- Page 8 ---
Starting from BS(−1) = −1 (phase π), integrating Sβ′ rS (θ) across either stop arc of length π/6
bounds the phase deviation of BS(eiθ) from π by at most S(1 −r2 S)π/6. Including |ϕg|≤ 1 −rS
and applying |(1 + ei(π+x))/2| = | sin(x/2)|≤|x|/2 yields
|pg(eiθ)|≤ πS 12 (1 −r2 S) + 1 2(1 −rS) ≤ (πS 6 + 1 2 ) (1 −rS) = εS,
since 1 −r2 S = (1 + rS)(1 −rS) ≤ 2(1 −rS) and 1 −rS = e−9S/20. Finally, at S = 5,
ε5 = ( 5π 6 + 1 2 )e−9/4 ≈ 0.3286 < 1, and for all S ≥ 5,
εS+1
εS
= π(S + 1)/6 + 1/2 πS/6 + 1/2 e−9/20 ≤ 6π/6 + 1/2 5π/6 + 1/2 e−9/20 ≈ 0.745 < 1,
so εS ≤ε5 < 1 for every S ≥ 5.
5 The architecture-separation theorem
Theorem 5.1 (Passive irreducible/reducing separation). Fix S ≥ 5 and α = 9/20. There exist
M = 3(S− 1) pairwise distinct pass nodes zj ∈Ip and full-spark unit signatures vj ∈ C3 such
that:
1. the signal block GS ∈RS admits the explicit six-port causal inner completion (7), obeys
all M calibrations (1), and has stopband leakage supIs ∥GS∥op ≤εS < 1;
2. every reducing transfer Q∈RS obeying the same M calibrations satisfies
∥Q(z)∥op ≥ 1 for all z∈Is; (11)
3. if such a reducing comparator Q is Schur, equality holds in (11) throughout Is;
4. GS is irreducible (has no constant nontrivial reducing subspace) for every S ≥ 5.
Hence the signal-level architectural suppression ratio is at least 1/εS, growing exponentially
with S up to the displayed polynomial prefactor.
Proof. Claim 1 follows directly from Proposition 4.1, equation (9), Lemma 4.2, Lemma 4.3,
and Lemma 4.4. For Claim 2, let Cu (∥u∥2 = 1) be a reducing line of Q∈RS and q(z) its
scalar rational branch (Q(z)∗u =q(z) u on T). Left-projecting (1) with u∗ gives
(
q(zj) −z2 j ) ⟨u,vj⟩ = 0 (j = 1,...,M). (12)
By Lemma 4.3 (full spark), at most two signatures vj can lie in the two-dimensional subspace
u⊥; otherwise three distinct signatures would be linearly dependent. Consequently, q(z) −z2
vanishes at at least M − 2 = 3S− 5 pairwise distinct boundary points zj ∈ T (distinctness
guaranteed by Lemma 4.2). Write Q = A/d∈RS so q = a/d with a = u∗Au, deg a≤S + 4,
deg d ≤ S, and d ̸= 0 on T. The numerator polynomial h(z) := a(z) −z2d(z) has degree
at most max(S + 4,S + 2) = S + 4 and vanishes at at least 3S− 5 distinct points. Since
3S− 5 >S + 4 ⇐⇒ S ≥ 5 (machine-checked in Lean 4.36.0 as root_count_threshold), the
polynomial root-count obstruction (poly_identically_zero_of_roots) forces h≡ 0, hence
q(z) = z2 identically on T. Therefore ∥Q(z)∥op ≥∥Q(z)u∥2 = |z2| = 1 for all z ∈ T, and in
particular on Is. A Schur comparator supplies the reverse inequality ∥Q(z)∥op ≤ 1, proving
Claim 3. Finally, if GS were reducing, Claim 2 would force supIs ∥GS∥op ≥ 1, contradicting
εS < 1 from Lemma 4.4.
8

--- Page 9 ---
Remark 5.2 (What is held fixed: bidegree versus McMillan degree). Both sides have three
signal channels, identical delayed directional calibrations (1), and the same rational common-
denominator bidegree ceiling (deg d≤S, deg Aab ≤S + 4). The irreducible side is additionally
required to possess an explicit passive six-port completion, whereas Claim 2 holds for the
larger class RS without imposing passivity. Note, however, that because GS places the shared
pole (1 −rSz)S in all three diagonal interferometer arms, the full six-port completion SS(z)
has McMillan degree deg(det SS) = 3S + 6 (Proposition 4.1). The comparison therefore holds
fixed the scalar common-denominator degree S rather than the total McMillan degree; see
Limitation 10.4.
5.1 Approximate calibration and approximate reduction
The exact obstruction has a finite-error counterpart. Fix the canonical node set ZS of size
M = 3(S− 1), set N = S + 4 and K = M− 2 = 3S− 5 (noting K ≥N + 1 for all S ≥ 5), and
define the full-spark singular margin
γS = min |J|=3 σmin
(
[vj]j∈J
)
> 0. (13)
For any erasure set E ⊂{1,...,M} of size |E| = 2, let VE = (zk j )j/∈E, 0≤k≤N ∈ CK×(N+1) and
set
χS = min |E|=2 σmin(VE) > 0. (14)
Every VE has full column rank N + 1 because it has K ≥N + 1 rows evaluated at pairwise
distinct nodes zj (Lemma 4.2). Finally, fix R = 8(S + 1) explicit stopband midpoint samples
ξℓ = eiϑℓ ∈Is (ℓ = 1,...,R), split equally across the two stop arcs:
ϑℓ = −π + ℓ− 1 2 4(S + 1) π 6 , 1 ≤ℓ≤ 4(S + 1),
ϑ4(S+1)+m = 5π 6 + m− 1 2 4(S + 1) π 6 , 1 ≤m≤ 4(S + 1). (15)
Form the R× (S + 1) Vandermonde matrix WS = (ξk ℓ )1≤ℓ≤R, 0≤k≤S, which has full column
rank S + 1 because R = 8(S + 1) >S + 1 and the ξℓ are pairwise distinct, and set
νS = σmin(WS)√ R(S + 1) > 0. (16)
For Q ∈RS and any unit vector u ∈ C3, define the calibration and sampled left-reduction
defects
∆(Q) = max
1≤j≤M
∥Q(zj)vj −z2 jvj∥2, βu(Q) = max 1≤j≤M ∥(I−uu∗)Q(zj)∗u∥2. (17)
Notice that βu(Q) = 0 whenever Cu is a reducing line as in Theorem 5.1.
Theorem 5.3 (Quantitative approximate obstruction). For every S ≥ 5, every Q∈RS, and
every unit vector u∈ C3,
sup
θ∈Is
∥Q(eiθ)∥op ≥ [ 1 −CS ( ∆(Q) + βu(Q) )] + , CS = √ 3K(N + 1) γSχSνS , (18)
where [x]+ = max{x, 0}. In particular, taking βu(Q) = 0 gives a finite-error obstruction for
every exactly reducing comparator.
9

--- Page 10 ---
Proof. Let q(z) = u∗Q(z)u. Order the overlaps |⟨u,vj⟩| (j = 1,...,M) and let E be the index
set of the two smallest; let j3 be the index of the third-smallest overlap, and set J = E∪{j3}.
By (13), ∥[vj]∗ j∈Ju∥2 ≥γS, so 3|⟨u,vj3 ⟩|2 ≥∑ j∈J |⟨u,vj⟩|2 ≥γ2 S, giving |⟨u,vj⟩|≥γS/ √ 3 for
every retained node j /∈ E. Writing Q(zj)∗u = q(zj) u + wj with wj = (I −uu∗)Q(zj)∗u
(∥wj∥2 ≤βu(Q)) yields
⏐⏐(q(zj) −z2 j )⟨u,vj⟩ ⏐⏐ = ⏐⏐⟨u, Q(zj)vj −z2 jvj⟩−⟨wj,vj⟩ ⏐⏐≤ ∆(Q) + βu(Q).
Normalize Q = A/d ∈RS so that supT |d| = 1 (valid since d is regular and nonzero on T),
write q = a/d with a = u∗Au, and set h(z) = a(z) −z2d(z) (deg h≤N). On every retained
node j /∈E, |d(zj)|≤ 1, so
|h(zj)| = |d(zj)||q(zj) −z2 j|≤
√
3
γS
(
∆(Q) + βu(Q)
)
.
Let ch ∈ CN+1 be the coefficient vector of h. Then ∥VEch∥2 ≤ √ K maxj/∈E |h(zj)|, so (14)
gives ∥ch∥2 ≤
√
3K[∆(Q) + βu(Q)]/(γSχS), and Cauchy–Schwarz on T gives supT |h| ≤√
N + 1 ∥ch∥2.
Similarly, let cd ∈ CS+1 be the padded coefficient vector of d. Then 1 = supT |d| ≤√
S + 1 ∥cd∥2, so ∥WScd∥2 ≥σmin(WS)/
√
S + 1. Hence at least one stopband midpoint ξℓ∗ ∈Is
satisfies |d(ξℓ∗)|≥σmin(WS)/
√
R(S + 1) = νS. At ξℓ∗,
|q(ξℓ∗) −ξ2 ℓ∗| = |h(ξℓ∗)| |d(ξℓ∗)|≤
√
3K(N + 1)
γSχSνS
(
∆(Q) + βu(Q)
)
= CS
(
∆(Q) + βu(Q)
)
.
Therefore ∥Q(ξℓ∗)∥op ≥|u∗Q(ξℓ∗)u| = |q(ξℓ∗)|≥ 1 −CS[∆(Q) + βu(Q)]. Taking the positive
part completes the proof.
Theorem 5.4 (No S-uniform robustness for these clustered calibrations). For S ≥ 5, let
C′ S > 0 be any constant such that supIs ∥Q∥op ≥ [1 −C′ S∆(Q)]+ holds for all reducing Schur
transfers Q∈RS. Then
C′ S ≥ 1 −εS sin(e−9S/20/2) = 2e9S/20( 1 + o(1) ) (S →∞). (19)
Proof. Consider the scalar-multiple transfer Qc(z) = z2p1(z)I3 = z2 1+BS (z) 2 I3. It is Schur,
reducing (every line reduces Qc), and belongs to RS (common denominator (1 − rSz)S,
numerator degree S + 2 ≤ S + 4). At any calibration node zj from group g ∈ {0, 1, 2},
BS(zj) = e−iϕg , so
∥Qc(zj)vj −z2 jvj∥2 =
⏐⏐⏐⏐⏐ 1 + e−iϕg 2 − 1 ⏐⏐⏐⏐⏐ = ⏐⏐⏐⏐⏐ 1 −e−iϕg 2 ⏐⏐⏐⏐⏐ = sin (|ϕg| 2 ) ≤ sin (δS 2 ) ,
with equality achieved on groups g = 0, 2; thus ∆(Qc) = sin(e−9S/20/2). Because p1 is one
of the three arms of GS, Lemma 4.4 gives supIs ∥Qc∥op ≤ εS < 1. Substituting Qc into
supIs ∥Qc∥op ≥ [1 −C′ S∆(Qc)]+ yields (19), and the asymptotic follows from εS → 0 and
sin x∼x.
Together, Theorems 5.3 and 5.4 replace a qualitative fragility caveat by a sharp structural
statement: finite defects are controlled at every fixed S, but the present increasingly clustered
calibration family cannot support an S-uniform absolute-tolerance theorem.
10

--- Page 11 ---
6 Transfer to bath spectra and decoherence rates
Let J(ω) be the 3 × 3 Hermitian positive-definite excess bath spectral-density matrix in a
protected stopband frequency range θ(ω) ∈Is, obeying the uniform nondegeneracy condition
j−I3 ⪯J(ω) ⪯j+I3, 0 <j−≤j+ <∞. (20)
For a linear passive bosonic prefilter with complex annihilation-amplitude signal block T (eiθ(ω)),
the filtered excess output noise spectrum is the Hermitian congruence
ΓT (ω) = T (eiθ(ω))J(ω)T (eiθ(ω))∗. (21)
In a weak-coupling secular Davies construction at a stopband Bohr frequency ω with θ(ω) ∈Is
[2], ΓT (ω) is the excess Kossakowski rate matrix; in modulated sideband Gaussian pure
dephasing (Section 6.1 and Appendix B), it is directly the excess quadratic dephasing matrix.
Corollary 6.1 (Squared Kossakowski gap). For every S ≥ 5 and every stopband frequency ω
with θ(ω) ∈Is:
1. the constructed signal block GS obeys
∥ΓGS (ω)∥op ≤j+ε2 S; (22)
2. every reducing calibrated comparator Q∈RS admits a fixed unit direction u∈ C3 such
that
u∗ΓQ(ω)u≥j−. (23)
Hence the worst retained directional excess rate of any calibrated reducing comparator divided
by the worst-case excess rate of GS is at least j−/(j+ε2 S).
Proof. Inequality (22) follows from ∥TJT∗∥op ≤∥T∥2 op∥J∥op and Lemma 4.4. For any reducing
calibrated Q∈RS, the proof of Theorem 5.1 gives a unit vector u with Q(z)∗u = ¯z2u on T, so
u∗QJQ∗u = (Q∗u)∗J(Q∗u) ≥j−∥Q∗u∥2 2 = j−.
Applying a coherence-maintenance inequality of the form Pextra ≥kBT ˙Closs, as delimited
in [3], transfers Corollary 6.1 to the rate input of the lower bound; a smaller lower bound does
not by itself construct a low-power maintenance protocol, and we do not use it that way.
6.1 A closed bosonic sideband Ramsey model with all vacuum ports included
The excess-noise congruence (21) does not by itself specify the quantum fluctuations entering
the three auxiliary ports of SS. Because GS(eiθ) lacks conjugate symmetry (GS(e−iθ) ̸=GS(eiθ)
due to the DFT phases and ϕg), one cannot naively apply T to Hermitian baseband bath
fields Ba = B∗ a, nor evaluate pure dephasing at zero frequency Ω = 0 where z = 1 ∈Ip sits in
the passband (indeed ∥GS(1)∥op = 1 for odd S). Here we formulate the closed model cleanly
in the standard quantum-optical complex bosonic sideband representation (full derivation in
Appendix B).
Let bin(Ω) = (bin,sig(Ω), bin,aux(Ω))⊤ denote the six traveling-wave bosonic annihilation
modes around a carrier frequency, with detuning Ω mapped to θ(Ω) = Ω∆t∈ (−π,π]. Writing
the signal output row of any passive six-port inner transfer as [T L], we have
bout,sig(Ω) = T (eiθ(Ω)) bin,sig(Ω) + L(eiθ(Ω)) bin,aux(Ω),
11

--- Page 12 ---
preserving canonical bosonic commutation relations identically by TT∗ + LL∗ = I3. Assume
stationary, phase-insensitive (circularly symmetric Gaussian) inputs with ⟨bin,a(Ω)bin,b(Ω′)⟩ = 0
and symmetrized six-port covariance
Vin(Ω) = 1 2I6 +
(
J(Ω) 0
0 0
)
. (24)
Thus all six ports carry quantum vacuum fluctuations 1 2 I6, while the three signal inputs carry
the excess bath spectrum J(Ω). To probe a stopband frequency Ωs with θ(Ωs) ∈ Is and
arbitrary complex contrast c∈ C3 via a strictly Hermitian pure-dephasing interaction, couple
the pointer observable σz to the harmonically modulated quadrature operator
HI(t) = 1 2σz ⊗ξc(t), ξc(t) = c∗eiΩstbout,sig(t) + b† out,sig(t)ce−iΩst. (25)
Equivalently, ξc(t) =
√
2
(
ℜ(ce−iΩst)⊤qout(t) + ℑ(ce−iΩst)⊤pout(t) ) is a real linear combination
of both canonical output quadratures qout, pout for every complex c ∈ C3, so any complex
reducing direction u∈ C3 is directly physically realizable. Absorbing the common coupling-
strength prefactor into rate units so that vacuum contributes κ0 per unit ∥c∥2 2, we obtain:
Proposition 6.2 (Vacuum-complete stopband Ramsey rate). Fix a stopband modulation
frequency Ωs with θ(Ωs) ∈Is and suppose (20) holds at Ωs. For every passive six-port inner
completion [T L] under (24)–(25), the output signal covariance and Markov pure-dephasing
Ramsey rate are
Vout,sig(Ωs) = 1 2I3 + T (eiθ(Ωs))J(Ωs)T (eiθ(Ωs))∗, κT (c) = κ0∥c∥2 2 + c∗ΓT (Ωs)c, (26)
for every complex contrast c∈ C3, where κ0 > 0 is the architecture-independent vacuum Ramsey
rate. Consequently, for every S ≥ 5, the constructed network GS and every reducing calibrated
comparator Q∈RS admitting a passive six-port inner completion satisfy (with u∈ C3 the unit
reducing vector of Q)
sup
∥c∥2=1
κGS (c) ≤κ0 + j+ε2 S, κQ(u) ≥κ0 + j−, (27)
and their certified total-rate advantage is at least
κQ(u)
sup∥c∥2=1 κGS (c) ≥ κ0 + j− κ0 + j+ε2 S . (28)
Proof. Boundary unitarity of the signal output row gives TT∗ + LL∗ = I3. Applying [T L] by
congruence to (24) yields 1 2 (TT∗ +LL∗)+TJT∗ = 1 2 I3 +TJT∗ (machine-checked in Lean 4.36.0
as six_port_signal_row_and_vacuum_covariance). As shown in Appendix B, because bin
is phase-insensitive, both cross terms in the symmetrized autocorrelation 1 2 ⟨{ξc(t1),ξc(t2)}⟩
peak at the single positive stopband frequency +Ωs (with zero contamination from −Ωs or
baseband Ω = 0), giving the Markov Ramsey rate κT (c) = κ0∥c∥2 2 + c∗ΓT (Ωs)c. Adding the
common κ0 term to Corollary 6.1 establishes (27) and (28).
Switching off the excess bath (J = 0) measures κ0 directly; switching it on measures
the excess rate κ−κ0, which retains the squared exponential architectural gap, while the
total Ramsey lifetime gain saturates at 1 + j−/κ0 as S → ∞ (for j− = j+). Vacuum
fluctuations therefore cap the observable total gain without introducing any architecture-
dependent ambiguity.
12

--- Page 13 ---
7 The hidden resource: a sharpened delay-price theorem
Exponential stopband suppression in Theorem 5.1 arises by placing rS = 1 −e−9S/20 exponen-
tially close to the unit circle, creating long-lived internal modes. We now prove a sharpened
delay-price bound showing that this cost is intrinsic to the scalar Blaschke-interferometer
mechanism.
For any integer S ≥ 1, let
B(z) = ξ
S∏
k=1
z−ak
1 − ¯akz, |ξ| = 1, |ak|< 1,
be an arbitrary finite Blaschke product of degree S, and set p(z) = (1 + B(z))/2. On T, the
unwrapped phase derivative (group delay in sample units) of B is the sum of Poisson kernels
τB(θ) =
S∑
k=1
1 −|ak|2
|eiθ −ak|2 > 0. (29)
Theorem 7.1 (Sharpened stop-suppression dwell-time bound). Let S ≥ 1, let I ⊂ T be a
connected arc of angular length L> 0, and suppose supθ∈I |p(eiθ)|≤ε with 0 <ε< 1. Then
sup
θ∈[−π,π]
τB(θ) ≥ LS 4 arcsin ε. (30)
Proof. Note first that ε = 0 is impossible for S ≥ 1 because p≡ 0 on an arc of positive length
would force B ≡−1 by the identity theorem. Write B(eiθ) = eiϕ(θ) with continuous unwrapped
phase ϕ on I obeying ϕ′(θ) = τB(θ) > 0. Since |p(eiθ)| = | sin((ϕ(θ) −π)/2)|≤ε< 1 and I is
connected, (ϕ(θ) −π)/2 stays inside a single connected interval [mπ− arcsin ε, mπ + arcsin ε]
for some m∈ Z. Thus ϕ varies by at most 4 arcsin ε across I, giving
∫
I
τB(θ) dθ≤ 4 arcsin ε.
Put rk = |ak|∈ [0, 1) and xk = (1 −rk)/(1 + rk) ∈ (0, 1]. For every θ∈ [−π,π], the triangle
inequality |eiθ −ak|≤ 1 + rk implies
1 −r2 k
|eiθ −ak|2 ≥ 1 −r2 k (1 + rk)2 = 1 −rk 1 + rk = xk.
Integrating over I yields L∑S k=1 xk ≤ ∫ I τB(θ) dθ ≤ 4 arcsin ε. Since S ≥ 1, the pigeonhole
minimum satisfies xk∗ ≤ 4 arcsin ε LS for some k∗∈{1,...,S} (machine-checked in Lean 4.36.0;
see Section 8). Evaluating τB at θ∗ = arg ak∗ (or any angle if ak∗ = 0), all S terms in (29) are
positive and the k∗-th term alone satisfies
τB(θ∗) ≥ 1 −r2 k∗
(1 −rk∗)2 = 1 + rk∗ 1 −rk∗ = 1 xk∗ ≥ LS 4 arcsin ε.
Compared with the bound LS/(16 arcsin ε) in v1, retaining the exact factor (1 + rk) instead
of relaxing to 2 sharpens the delay lower bound by a factor of 4 (and the resulting squared-rate
frontier by a factor of 16) with an even cleaner proof.
Corollary 7.2 (Delay-budget frontier). Under the hypotheses of Theorem 7.1, let D =
supθτB(θ). Then 0 < LS 4D < π 2 and
ε≥ sin
(LS
4D
)
. (31)
Consequently, for the squared rate envelope δ = ε2, the excess rate-improvement factor obeys
1
δ ≤ csc2
(LS
4D
)
∼
(4D
LS
)2
(D/S →∞). (32)
13

--- Page 14 ---
Proof. Since ε< 1, arcsin ε<π/2, so (30) gives 0 <LS/(4D) ≤ arcsin ε<π/2. Monotonicity
of sin on [0,π/2] gives (31); squaring and inverting yields (32).
For the repeated real zero rS = 1 −e−αS in (2), the exact peak arm delay is
τ max BS = S 1 + rS 1 −rS = S ( 2eαS − 1 ) , (33)
and the total Wigner–Smith group delay
τSS (θ) = −i Tr
(
SS(eiθ)∗∂θSS(eiθ) ) = ∂θ arg det SS(eiθ)
of the full six-port network (7) obeys
τSS (θ) = 6 +
2∑
g=0
τBg (θ) = 6 + 3τBS (θ) ≥ maxg τBg (θ). (34)
Remark 7.3 (Scope of Theorem 7.1: pure-zero FIR contrast). Theorem 7.1 and Corollary 7.2
apply specifically to scalar Blaschke-interferometer arms p = (1+B)/2 (and multi-arm cascades
thereof via (34)), not to arbitrary rational Schur transfers of McMillan degree S. Indeed, the
pure-zero FIR scalar transfer g(z) = ((1 + z)/2)S is Schur, has zero finite poles, constant group
delay S/2 (linear rather than exponential in S), and achieves supIs |g| = (cos(5π/12))S =
((2 −
√
3)/4)S/2 ≈ (0.2588)S on Is. However, |g(eiθ)|< 1 for every θ ̸= 0, so g can match at
most one unit-modulus passband calibration, whereas the Blaschke-interferometer arms supply
3(S− 1) exact unit-modulus pass calibrations in Ip at the price of exponential dwell time.
8 Exact, multiprecision, and numerical verification
All theorems above are proved analytically; the public repository [5] (tag v1.0.0) provides
three independent machine-verification layers:
1. Standalone Lean 4.36.0 formalization (lean/PassiveQuantumFilter.lean, audited
via lean/AuditAxioms.lean under lean -DwarningAsError=true): 19 theorems with
zero Mathlib dependencies, zero sorry, zero warnings, zero native_decide, and zero
custom axioms, machine-checking Proposition 3.1 completely, the exact six-port unitarity,
signal-row completeness, and delayed calibration identities of Proposition 4.1 and (9),
the open-interval integer-counting step of Lemma 4.2, the Vandermonde full-spark
determinant of Lemma 4.3, the root-count threshold and polynomial zero-uniqueness
theorem of Theorem 5.1, the vacuum covariance congruence of Proposition 6.2, and the
Poisson-kernel bounds and finite-sum pigeonhole core of Theorem 7.1. Continuous-time
calculus, unwrapped phase monotonicity, and Markov limits remain analytic.
2. AST-audited zero-float SymPy verifier (src/verify_zero_float.py, tested by
pytest -W error): an abstract-syntax-tree gate forbids all float/complex literals,
float(), evalf/N, and numeric library imports, while verifying exact rational rank-
8 elimination (Proposition 3.1), symbolic 6 × 6 unitarity and det SS = z6B0B1B2
(Proposition 4.1), the tangent half-angle identity (Lemma 4.2), the Vandermonde factor-
ization (Lemma 4.3), the exact scalar competitor defect (Theorem 5.4), the sharpened
Poisson-kernel identities (Theorem 7.1), and the FIR stopband norm (Remark 7.3).
3. Deterministic dense, 60-digit multiprecision, and seeded Monte Carlo audits
(src/run_audits.py, src/generate_figures.py): auditing implementation identities,
finite-precision conditioning, and visual diagnostics without any optimizer.
14

--- Page 15 ---
Table 1: Dense-grid audit at α = 9/20 (data/table1_dense_audit.json). Across all orders,
maximum calibration residuals (over both canonical M = 3(S− 1) and all 3S interior roots)
are below 6.22 × 10−12, maximum 1001-point 6 × 6 unitarity errors are below 3.63 × 10−13,
and global signal norms stay below 1 + 10−14.
S M (int.) ρS ρ2 S 1/ρ2 S τmax τlb (Thm. 7.1) min | det V3|
5 12 (15) 1.269 × 10−1 1.610 × 10−2 6.21 × 101 8.99 × 101 5.14 × 100 2.03 × 10−4
7 18 (21) 6.245 × 10−2 3.900 × 10−3 2.56 × 102 3.20 × 102 1.47 × 101 3.61 × 10−6
9 24 (27) 2.990 × 10−2 8.939 × 10−4 1.12 × 103 1.02 × 103 3.94 × 101 1.01 × 10−7
11 30 (33) 1.402 × 10−2 1.965 × 10−4 5.09 × 103 3.09 × 103 1.03 × 102 3.50 × 10−9
15 42 (45) 2.940 × 10−3 8.643 × 10−6 1.16 × 105 2.56 × 104 6.68 × 102 5.94 × 10−12
19 54 (57) 5.895 × 10−4 3.475 × 10−7 2.88 × 106 1.96 × 105 4.22 × 103 1.30 × 10−14
5 7 9 11 15 19
Blaschke order S
10−6
10−5
10−4
10−3
10−2
10−1
Stopband leakage / squared rate ratio
Observed signal leakage ρS
Analytic envelope εS
Squared rate ratio ρ2 S
Exact peak group delay τmax
Theorem 7.1 bound LS/(4arcsin ρS)
101
102
103
104
105
Peak all-pass group delay (samples)
Figure 2: Observed stopband leakage ρS, analytic envelope εS, and squared rate ratio ρ2 S
fall exponentially with S, while both the exact peak group delay τmax and the sharpened
Theorem 7.1 lower bound LS/(4 arcsin ρS) rise exponentially. Lines connect audited orders
and are not statistical fits.
Table 1 reports the dense-grid audit at α = 9/20 for S ∈{5, 7, 9, 11, 15, 19}, including
both the canonical theorem node count M = 3(S − 1) and the total number of interior
roots found (3S for all audited orders), the observed stopband norm ρS, its square ρ2 S, the
reciprocal rate factor 1/ρ2 S, the exact peak delay τmax, the sharpened Theorem 7.1 lower bound
τlb = (πS/6)/(4 arcsin ρS), and the minimum canonical Vandermonde minor. The smallest
minor remains strictly positive throughout but reaches 1.30×10−14 by S = 19, where numerical
audits appropriately terminate.
8.1 Passive-preserving tolerance stress test
To separate algebraic existence from component tolerance, we execute a frozen Monte
Carlo stress test at S = 11 with 2000 trials and fixed deterministic seed 20260810
(data/mc_tolerance_s11.json). Each trial independently perturbs log(1 −rg) by a Gaussian
standard deviation of 1%, each arm phase ϕg by 1% of δ11, and each Mach–Zehnder interfer-
ometer angle from π/4 by 10−3 rad. Because every perturbed block remains unimodular and
orthogonal, every sample remains a causal passive lossless six-port network (sampled unitarity
residual < 10−12), losing only nominal passband calibration.
15

--- Page 16 ---
0.0144 0.0152 0.0160
Stopband signal norm
0
50
100
150
200
250
300
350
400Passive trials
95th pct (0.0147)
Nominal (0.0140)
0.00 0.05 0.10 0.15
Max residual at nominal pass nodes
0.0144
0.0152
0.0160Stopband signal norm
Figure 3: Passive-preserving tolerance audit at S = 11 (2000 frozen trials, seed 20260810).
Stopband leakage varies mildly around the nominal 0.01402, whereas residuals at the nominal
pass nodes reveal high-Q phase sensitivity.
Table 2: Multiprecision (65-digit working precision) conditioning audit for Theo-
rems 5.3 and 5.4 on the canonical M = 3(S − 1) node set and stopband grid (15)
(data/table2_multiprecision.json).
S γS χS νS log10 CS (Thm. 5.3) nec. log10 C′ S (Thm. 5.4)
5 1.257 × 10−3 4.676 × 10−16 3.948 × 10−5 23.873 1.105
7 8.558 × 10−5 6.528 × 10−21 6.431 × 10−7 31.825 1.584
9 7.875 × 10−6 2.124 × 10−28 1.058 × 10−8 42.235 2.019
Across the 2000 trials, the stopband norm has median 0.01421 (nominal 0.01402), 95th
percentile 0.01474, and maximum 0.01610, whereas the maximum calibration residual over
the nominal canonical pass nodes has median 0.0700 and 95th percentile 0.1293 (Figure 3).
Thus stopband suppression is locally insensitive to these perturbations, while fixed-frequency
passband calibration exposes the high-Q pole sensitivity predicted by Theorem 5.4.
8.2 Multiprecision robustness certificate
Theorem 5.3 guarantees finite CS for every S ≥ 5, but its scale is scientifically crucial. Table 2
evaluates γS, χS, νS, log10 CS, and the Theorem 5.4 necessary lower bound log10 C′ S with
65 working decimal digits (mpmath) on the canonical M = 3(S − 1) node set and explicit
stopband grid (15). The wide gap confirms that CS is conservative, while exponential growth
on both sides proves without Monte Carlo sampling that fixed absolute tolerance is impossible
asymptotically for these clustered nodes.
8.3 Observable rate gap above a vacuum floor
The six-port covariance identity in Proposition 6.2 is audited on a 257-point full-circle grid
across every order in Table 1, yielding a maximum operator-norm residual of 1.37 × 10−14
(data/vacuum_ramsey_audit.json). Figure 4 plots the certified total-rate advantage (28) for
j− = j+ = j = 1 using the observed ρS. At S = 9 and κ0/j = 10−3, the certified total-rate
factor is 528.5, compared with the zero-baseline excess-rate factor 1118.7.
16

--- Page 17 ---
5 7 9 11 15 19
Blaschke order S
102
103
104
105
106
Certified comparator / constructed total rate
κ0/j = 0 (excess bath only)
κ0/j = 10−4
κ0/j = 10−3
κ0/j = 10−2
Figure 4: Certified total Ramsey-rate advantage (28) after all three vacuum ports are closed
exactly (Proposition 6.2). Auxiliary vacuum inputs establish an architecture-independent
measurable floor.
9 Relation to prior work and novelty boundary
Filter-function theory supplies frequency-domain error descriptions [11, 1], and experimental
noise filtering is established [12]. Passive quantum feedback networks, lossless bounded-real
transfers, and cascade realizations are established [6, 7, 8, 10], as is pole placement for coherent
passive reservoir engineering [9]. Most directly, Techakesari and Nurdin preserve tangential
responses and passivity in model reduction [14], and Tabak and Mabuchi link Blaschke–Potapov
factorizations to trapped modes in delayed passive quantum networks [13]. Consequently,
neither tangential quantum interpolation nor Blaschke trapped-mode memory is claimed as
new here.
The mathematical contribution is the conjunction proved in Proposition 4.1, Theorems 5.1,
5.3, 5.4, Corollary 6.1, Proposition 6.2, Theorem 7.1, and Corollary 7.2: for a single explicit
full-spark delayed calibration family and fixed rational common-denominator bidegree, an
explicit passive six-port irreducible network achieves exponential stopband suppression while
every static-split reducing comparator retains unit stopband norm; finite defects obey an
explicit conditioning bound proved necessarily nonuniform; a uniformly nondegenerate bath
squares the excess-noise gap while bosonic sideband vacuum closure yields a measurable total
Ramsey floor for all complex contrasts c∈ C3; and any scalar Blaschke-interferometer arm
pays an explicit peak group-delay cost ≥LS/(4 arcsin ε). The earlier matrix-polynomial study
[4] supplied the algebraic root-count mechanism; passivity, causal boundary phase, explicit
lossless six-port completion, bosonic sideband bath transfer, and the sharpened delay-price
theorem establish the passive quantum-network formulation.
10 Limitations and falsification routes
Limitation 10.1 (Conditioned rather than S-uniform robustness). Theorem 5.3 propagates
finite calibration and sampled reduction errors at every fixed S, but CS is conservative
(log10 C9 = 42.235), and Theorem 5.4 proves that exponential deterioration is unavoidable
for the present clustered calibration nodes. A fabrication-oriented design must choose well-
separated nodes rather than trying to sharpen away nonuniformity for ZS.
17

--- Page 18 ---
Limitation 10.2 (Linear, phase-insensitive Gaussian Markov bath interface). Equations (21)
and (26) assume a linear passive filter and a stationary, phase-insensitive Gaussian Markov
bath probed at a stopband sideband frequency θ(Ωs) ∈Is. Non-Gaussian, squeezed, nonlinear,
or non-Markovian baths lie outside the stated congruence.
Limitation 10.3 (No many-body mass-gap theorem). The construction is a finite-degree
rational passive network, not an interacting quantum field theory; it neither proves a Yang–Mills
mass gap nor settles the interacting-buffer conjecture of [3].
Limitation 10.4 (Restricted comparator and ansatz scope). Theorem 5.1 compares against
static reciprocal channel splits R∗Q(z)R (Proposition 2.3) at fixed common-denominator
degree deg d≤S and deg Aab ≤S + 4. Comparators with higher denominator degree, equal
McMillan degree 3S + 6 distributed across distinct branch denominators, frequency-dependent
diagonalizers, two-sided static rotations R∗ 1Q(z)R2, external feedback, or active gain lie outside
the theorem. Likewise, Theorem 7.1 governs scalar Blaschke-interferometer arms p = (1 + B)/2
rather than arbitrary Schur transfers (Remark 7.3).
The most direct falsification would be a three-channel transfer Q∈RS (S ≥ 5) satisfying
all 3(S − 1) calibrations (1), possessing a verified constant reducing line, and exhibiting
supIs ∥Q∥op < 1; such a device would contradict Theorem 5.1. Failure of the squared excess-
rate scaling under verified linear, phase-insensitive Gaussian Markov conditions would instead
falsify the bath-transfer model of Section 6.
11 Conclusion
Irreducible channel mixing is not a mere coordinate choice when directional calibrations vary
with frequency. An explicit passive six-port family achieves exponentially small stopband
leakage at a rational common-denominator complexity where every constant-channel reducing
comparator retains a unit branch. The obstruction persists under finite errors with an explicit
conditioning constant, while a scalar competitor proves that S-uniform tolerance is impossible
for these clustered nodes. A uniformly nondegenerate bath squares the excess-rate separation,
and exact bosonic sideband vacuum closure yields a measurable architecture-independent
Ramsey floor for every complex pointer contrast. Finally, our sharpened Poisson-kernel delay
bound proves that strong scalar Blaschke suppression enforces at least LS/(4 arcsin ε) peak
dwell time. Operationally, architecture can displace the coherence-maintenance boundary,
while the paying resource reappears as passive dwell time, vacuum noise, and conditioning.
Code and data availability
All source code, the standalone zero-Mathlib Lean 4.36.0 formalization, the AST-audited
zero-float SymPy verifier, dense and 65-digit multiprecision audit scripts, JSON ledgers, and
vector figure generators are publicly available under the MIT license (code) and CC0-1.0
(data/ledgers) at
https://github.com/lluiseriksson/passive-quantum-decoherence-architecture-v2
(release tag v1.0.0).
The principal verification commands are:
lean -DwarningAsError=true -o lean/PassiveQuantumFilter.olean \
lean/PassiveQuantumFilter.lean
LEAN_PATH=lean lean -DwarningAsError=true lean/AuditAxioms.lean
python src/verify_zero_float.py
18

--- Page 19 ---
python src/run_audits.py
python src/generate_figures.py
pytest -W error -v
No private data or external service is required. All exact-arithmetic, Lean 4, dense-grid,
multiprecision, and vacuum-covariance audits are fully deterministic and require no random
seed; the frozen Monte Carlo tolerance stress test in Section 8.1 uses the fixed deterministic
seed 20260810.
A A sharper view of the root-count obstruction
Suppose a reducing comparator Q∈RS has a reducing subspace E of dimension two rather
than a declared reducing line. Because both E and E⊥ are invariant by Definition 2.2, E⊥ is
itself a reducing line Cu. Therefore Theorem 5.1 loses at most two calibrations regardless of
whether the supplied reducing subspace has dimension one or two. Furthermore, the numerator
ceiling S + 4 is conservative: any pole-zero cancellation reducing the scalar branch numerator
degree strictly strengthens the root-count contradiction. Boundary roots on T are valid because
d is regular and nonvanishing on T, and the comparator obstruction requires neither stability,
causality, passivity, nor quantum realizability.
B Bosonic sideband bath congruence and modulated pure de-
phasing
Let bin(t) = (bin,sig(t), bin,aux(t))⊤ be six stationary traveling-wave bosonic annihilation
field operators satisfying [bin,a(t),b† in,b(t′)] = δabδ(t−t′), with Fourier convention bin(t) =∫ dΩ
2πe−iΩtbin(Ω). Assume a zero-mean, stationary, phase-insensitive (gauge-invariant) Gaussian
state with ⟨bin,a(Ω)bin,b(Ω′)⟩ = 0 and symmetrized correlation
1
2
⟨{
bin,a(Ω), b† in,b(Ω′) }⟩ = 2πδ(Ω − Ω′) [ Vin(Ω) ] ab,
where Vin(Ω) = 1 2 I6 + diag(J(Ω), 03) as in (24). Passing bin through a causal passive six-port
network S(eiθ(Ω)) with signal row [T (eiθ(Ω)) L(eiθ(Ω))] produces bout,sig(Ω) = T bin,sig(Ω) +
Lbin,aux(Ω). Unitarity TT∗ + LL∗ = I3 preserves canonical commutation relations and yields
the symmetrized signal-output spectral covariance
Vout,sig(Ω) = [T L] Vin(Ω) [T L]∗ = 1 2(TT∗ +LL∗)+TJ(Ω)T∗ = 1 2I3 +T (eiθ(Ω))J(Ω)T (eiθ(Ω))∗.
(A thermally populated auxiliary port with excess spectrum Jaux would add LJauxL∗, which is
architecture dependent.)
Now couple a qubit pointer observable σz via the strictly Hermitian modulated interaction
(25), HI(t) = 1 2 σz ⊗ξc(t), where ξc(t) = Ac(t) + A† c(t) and Ac(t) = eiΩstc∗bout,sig(t) for an
arbitrary complex contrast c ∈ C3 and stopband modulation frequency Ωs with θ(Ωs) ∈ Is.
Because HI(t) commutes with σz at all times, Gaussian pure dephasing decays the off-diagonal
coherence as |⟨0|ρ(t)|1⟩| = e−χc(t)|⟨0|ρ(0)|1⟩| with
χc(t) = 1 2 ∫ t 0 dt1 ∫ t 0 dt2 1 2 ⟨ {ξc(t1), ξc(t2)} ⟩ .
By phase insensitivity, ⟨Ac(t1)Ac(t2)⟩ = ⟨A† c(t1)A† c(t2)⟩ = 0. The two surviving terms evaluate
19

--- Page 20 ---
to
1
2
⟨
{Ac(t1),A† c(t2)} ⟩ = ∫ dΩ 2π ei(Ωs−Ω)(t1−t2) c∗Vout,sig(Ω)c,
1
2
⟨
{A† c(t1),Ac(t2)} ⟩ = ∫ dΩ 2π e−i(Ωs−Ω)(t1−t2) c∗Vout,sig(Ω)c.
Crucially, both terms resonate at the same positive stopband frequency Ω = +Ωs (not −Ωs
and not baseband Ω = 0), giving
χc(t) =
∫ dΩ
2π
(
sin
(
(Ωs − Ω)t/2
)
(Ωs − Ω)/2
)2
c∗Vout,sig(Ω)c.
In the Markov long-time limit (Vout,sig(Ω) continuous at Ωs), the Fejér kernel
1
2πt
(
sin
(
(Ωs − Ω)t/2
)
(Ωs − Ω)/2
)2
−→δ(Ω − Ωs) (t→∞)
yields the exact asymptotic Ramsey rate
κT (c) = lim t→∞
χc(t)
t = c∗Vout,sig(Ωs)c = 1 2∥c∥2 2 + c∗ΓT (Ωs)c,
which after scaling by the common coupling-strength unit gives (26) with κ0 = 1/2 (in unit
coupling) for every complex c∈ C3.
C Reproducibility ledger and acceptance gates
The JSON ledgers stored in data/ record:
• table1_dense_audit.json: for each S ∈{5, 7, 9, 11, 15, 19}, rS, canonical node count
M = 3(S− 1), total interior count 3S, minimum angular node separation, root-count
margin 2S− 9, minimum Vandermonde determinant magnitude, maximum calibration
residual, global and stopband norms, squared rate envelope and reciprocal factor, exact
peak delay τmax, sharpened Theorem 7.1 lower bound τlb, and 1001-point 6 × 6 unitarity
error;
• table2_multiprecision.json: 65-digit evaluations of γS,χS,νS, log10 CS, and neces-
sary log10 C′ S;
• mc_tolerance_s11.json: all 2000 trials for seed 20260810;
• vacuum_ramsey_audit.json: the 257-point covariance residual and total-rate frontiers.
Acceptance gates in tests/test_audits.py enforce calibration residual < 10−9, unitarity
error < 10−10, global norm < 1 + 2 × 10−12, strictly positive minors, ρS < εS < 1, and
τmax ≥τlb.
References
[1] Pascal Cerfontaine, Tobias Hangleiter, and Hendrik Bluhm. Filter functions for quantum
processes under correlated noise. Physical Review Letters, 127:170403, 2021.
[2] E. B. Davies. Markovian master equations. Communications in Mathematical Physics,
39:91–110, 1974.
20

--- Page 21 ---
[3] Lluis Eriksson. The Heisenberg cut as a resource boundary: An operational outlook from
coherence maintenance costs. AIRR.SCIENCE Record ARR-2025-1Q29S482V08T1VV0,
2025.
[4] Lluis Eriksson. Irreducible channel mixing and exponential calibration laws for matrix-
polynomial and linear-phase MIMO FIR filters. AIRR.SCIENCE Record ARR-2026-
26MRFNJPNM82XVWG, 2026.
[5] Lluis Eriksson. Passive quantum decoherence architecture v2: Lean 4 formalization, exact
zero-float certificates, and reproducible audits. GitHub repository, MIT License, release
tag v1.0.0, 2026.
[6] John Gough and Matthew R. James. The series product and its application to quantum
feedforwardandfeedbacknetworks. IEEE Transactions on Automatic Control, 54(11):2530–
2544, 2009.
[7] John E. Gough, Rolf Gohm, and Masahiro Yanagisawa. Linear quantum feedback networks.
Physical Review A, 80:062104, 2009.
[8] John E. Gough and Guofeng Zhang. On realization theory of quantum linear systems.
Automatica, 59:139–151, 2015.
[9] T. Nguyen, Z. Miao, Y. Pan, N. H. Amini, V. Ugrinovskii, and M. R. James. Pole placement
approach to coherent passive reservoir engineering for storing quantum information. IEEE
Transactions on Automatic Control, 63(9):2979–2993, 2018.
[10] Hendra I. Nurdin, Stefanos Grivopoulos, and Ian R. Petersen. The transfer function of
generic linear quantum stochastic systems has a pure cascade realization. Automatica,
69:324–333, 2016.
[11] Gerardo A. Paz-Silva and Lorenza Viola. General transfer-function approach to noise
filtering in open-loop quantum control. Physical Review Letters, 113:250501, 2014.
[12] A. Soare, H. Ball, D. Hayes, J. Sastrawan, M. C. Jarratt, J. J. McLoughlin, X. Zhen,
T. J. Green, and M. J. Biercuk. Experimental noise filtering by quantum control. Nature
Physics, 10:825–829, 2014.
[13] Gil Tabak and Hideo Mabuchi. Trapped modes in linear quantum stochastic networks
with delays. EPJ Quantum Technology, 3:3, 2016.
[14] Onvaree Techakesari and Hendra I. Nurdin. Tangential interpolatory projection for model
reduction of linear quantum stochastic systems. IEEE Transactions on Automatic Control,
62(1):5–17, 2017.
21
