# Finite tests of modular clock and recovery bounds: Three orthogonal epochs, a gapped chain and the limits of gravitational inference

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4BTWDXVHQF8P2T54/](https://airr.science/papers/ARR-2026-4BTWDXVHQF8P2T54/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4BTWDXVHQF8P2T54/ARR-2026-4BTWDXVHQF8P2T54-v1.pdf](https://airr.science/papers/ARR-2026-4BTWDXVHQF8P2T54/ARR-2026-4BTWDXVHQF8P2T54-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4BTWDXVHQF8P2T54` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, astrau2tests
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264btwdxvhqf8p2t54.v1](https://n2t.net/ark:/77985/a1arr20264btwdxvhqf8p2t54.v1)

## How to Cite

> Lluis Eriksson (2026). Finite tests of modular clock and recovery bounds: Three orthogonal epochs, a gapped chain and the limits of gravitational inference. AIRR.SCIENCE, ARR-2026-4BTWDXVHQF8P2T54 (v1). https://airr.science/papers/ARR-2026-4BTWDXVHQF8P2T54/

```bibtex
@article{arr_2026_4btwdxvhqf8p2t54,
  author  = {Lluis Eriksson},
  title   = {{Finite tests of modular clock and recovery bounds: Three orthogonal epochs, a gapped chain and the limits of gravitational inference}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4BTWDXVHQF8P2T54 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4BTWDXVHQF8P2T54/},
}
```

## Abstract

For a four-level equally spaced pure history clock with three orthogonal epochs, we determine the maximum temporal quantum Fisher information to be 5W^2/9. This resolves a strict relaxation gap of 4W^2/27. We give a uniform error bound for arbitrary epoch times. A second construction realizes success 1/(1+4^d) for a fixed remote shift of 1/2 on an explicitly gapped chain with diagonal maximal correlation 2^-d. A thermal two-qubit experiment separates three Petz thresholds by finite margins. All three are tests of quantum state, measurement and dynamics models. None distinguishes an emergent spacetime from ordinary quantum mechanics. We derive conditional gravitational exclusions and show why the supplied theorems alone fix neither a gravitational coupling nor a detector noise spectrum.

## Full Text

AIRR.SCIENCE · ARR-2026-4BTWDXVHQF8P2T54 v1 [Mathematics] 19 Dec 2026

QUANTUM INFORMATION

/

MATHEMATICAL PHYSICS

FRONT U2

/

Lluis Eriksson

RESEARCH MANUSCRIPT

/

16 DECEMBER 2026

Finite tests of modular clock and recovery bounds
Three orthogonal epochs, a gapped chain and the limits of gravitational inference
Lluis Eriksson
Abstract
For a four-level equally spaced pure history clock with three orthogonal epochs, we determine
the maximum temporal quantum Fisher information to be 5W 2 /9. This resolves a strict
relaxation gap of 4W 2 /27. We give a uniform error bound for arbitrary epoch times. A second
construction realizes success 1/(1 + 4d ) for a fixed remote shift of 1/2 on an explicitly gapped
chain with diagonal maximal correlation 2−d . A thermal two-qubit experiment separates
three Petz thresholds by finite margins. All three are tests of quantum state, measurement
and dynamics models. None distinguishes an emergent spacetime from ordinary quantum
mechanics. We derive conditional gravitational exclusions and show why the supplied theorems
alone fix neither a gravitational coupling nor a detector noise spectrum.

1

What can be falsified?

A universal numerical prediction would have to survive all physical realizations of the premises.
Our finite protocols fix the Hilbert space, operators and measurement rule. Their dimensionless
bounds require no fitted coupling. A statistically significant contradiction rejects the conjunction
of these premises, calibration, sampling assumptions and quantum predictions. A mathematical
implication can be refuted by a counterexample satisfying its hypotheses. Finite data alone cannot
establish those hypotheses exactly.
An identifiability obstruction. Hold fixed every algebra, state, inclusion and transfer operator
in F1 through F4B and M4. Enlarge the experimental description by an independent classical
process Z of unit variance and a readout D = D0 + gZ. All six inputs retain their original values,
while the independent extra variance is g 2 for arbitrary g ≥ 0. The same product construction
permits an independent gravitational action. Even a stipulated identification with a dimensionless
information variable needs a conversion scale and a response function. A universal positive floor
or finite ceiling for this additional noise therefore does not follow. This argument concerns the
specified hypotheses and does not preclude a future dynamical bridge.
Evidence levels. We take the cited inputs conditionally, derive the finite cases used here and
give reproducible ideal simulations. We report no new experimental data. A noise or gravity
rejection below always names the extra model. Error bars on published estimates retain their
original statistical meaning.

1


QUANTUM INFORMATION

2

/

FRONT U2

Lluis Eriksson

Master Experimental Falsifiability Table

Experiment /
platform

Observable

Exact theoretical
bound

Current lab
precision or
reference

Status

Ion or transmon
clock
Optical Sr
comparison

FQ /W 2

Two-ion gate 99.9(1)%
[7]. CZ 99.93% [8]
2.9 × 10−19 at 20 000 s
[11]

Testable Today

Digital mass shell

Flab /Frest

Ising variables on
a gate array

p at unit
remote
population

≤ (5 + 32v)/9 for four
levels, three epochs
√
≥ (2πνT V nM )−1
under independent
Ramsey sampling
√
( 160 − 12)2 /16 or
1/4
p ≤ 1/(1 + 4d ),
attained

Thermal Bell pair

G2 (κ∗ )

Eöt-Wash

Yukawa range

LVK

A4

Planck and ACT

ns

Holometer

shared shear

Livingston

walk ASD

GEO600

same walk

Bare jitter

σL

σy

1, 21/13,
(40/(21 log 81) +
1/42)−1
√
λ = b at α = −1

−(1/12 + c1 )(a/ℏc)2
at leading order
1 − 2/Ne at leading
order
βL = CtP , β2L = 0
√

2CtP | sinc(πf L/c)|

same formula,
L = 600 m
√

C ℓP by assumption

Single-qubit gate
99.98% [8]
51-site Rydberg Ising
precedent [9]. No
measured error for this
filter
Two-qubit readout
above 99.94% [8], see
calibration below
λ < 38.6 µm, 95% [12]

[−620, 190] eV−2 ,
central 90% [13]
0.9649(42), 0.9743(34)
with different data
[14, 15]
|βL | < 0.10tP at 2σ
[18]
√
4.899 × 10−24 / Hz
near 100 Hz [19]
historical peak better
√
than 3 × 10−22 / Hz
[20]
L1 comparison below

Testable Today,
conditional
Testable Today
Testable Today,
small d

Testable Today

Ruled Out
above limit in
model
Testable Today,
conditional
Testable Today,
model
dependent
Ruled Out in
template
Ruled Out
under direct
floor cap
Unresolved by
this summary
Sub-Planckian
RMS

2 . Platform numbers are published benchmarks, not certified
Reading the table. C = IW
end-to-end accuracies or necessarily the latest records. Testable Today means a specified observable
is accessible with demonstrated operations. It does not certify the tightest proposed systematics
budget. Ruled Out applies only to the stated part of parameter space with the indicated response
or confidence convention. We retain an unresolved category where the evidence cannot decide.

2


QUANTUM INFORMATION

3

/

FRONT U2

Lluis Eriksson

Regime A. A sharp three-epoch clock inequality

Use angular frequencies and ℏ = 1 until units are restored. In the pure Page–Wootters sector of
F3, Theorem 6.1 [3], prepare
|Ψ⟩ =

d−1
X

√

wk |−Ek ⟩C |Ek ⟩S ,

Ek = E0 + kW/(d − 1),

X

k=0

wk = 1.

k

√

The relational state has coefficients wk exp(−iEk t). Its temporal SLD information is 4 Varw (E)
by differentiating the pure state. The history entanglement is H(w) in nats. The unconditioned
system is stationary. F3 gives FQ /W 2 ≤ H(w)/ log 2. For N epochs with pair overlaps at most v,
the Gram matrix has norm at most 1 + (N − 1)v by the row sum bound. The matrix of epoch
columns times its adjoint has the same norm and diagonal N wk . Hence
S∞ = − log max wk ≥ log N − log(1 + (N − 1)v).
At zero overlap this gives the exact log N floor. It does not give a positive universal QFI floor at
prescribed entropy independently of the spectrum.
Theorem 1 (Four levels, arbitrary times). Let d = 4, P (z) =
maxi<j |P (eiW (ti −tj )/3 )| for three epochs. Then

P3

k=0 wk z

k

and v =

F := FQ /W 2 ≤ min{1, (5 + 32v)/9}.
At v = 0 the maximum is 5/9. The gap to the capped-simplex optimum 19/27 is 4/27.
Proof. Put s = w0 + w3 , t = 2s − 1, µ = kwk . Expanding around 3/2 gives 9F = 1 + 8s − 4(µ −
3/2)2 . It suffices to show t ≤ 8v. Suppose 0 < t ≤ 1 and v < t/8. Write h = arcsin[t/(2(1 + t))],
so 0 < h < π/8. For each shorter angular separation x ∈ [0, π], the real part after centering gives
P

|P (eix )| ≥ cos(x/2) |(1 + t) cos x − t|.
√
√
For x ≤ π/4 this is at least ( 2/2)( 2 − 1) > 1/8. On [π/2 − h, 2π/3] it is at least t/4. On
[2π/3, π − h] the factors are at least sin(h/2) ≥ t/[4(1 + t)] and (1 + 3t)/2, respectively. Thus
every distance lies in (π/4, π/2 − h) or (π − h, π].
Three shorter distances either sum to 2π or one is the sum of the others, by considering the
three cyclic gaps. Neither is possible. With no long distance, the two smallest sum to more than
the largest and the total is too small. With one long, the two short sum to less than π − 2h. With
two long, their difference is below h and the total exceeds 2π since 2h < π/4. Three long also fail
both tests. This proves the inequality, including the trivial t ≤ 0 case. Uniform weights at phases
0, π/2, π attain it at v = 0. The relaxation wk ≤ 1/3 gives s ≤ 2/3, attained with mean 3/2 by
(2, 1, 1, 2)/6.

3


QUANTUM INFORMATION

4

/

FRONT U2

Lluis Eriksson

Clock implementation and decision rules

Register protocol. Use r binary qubits per register, d = 2r . Prepare r Bell pairs with
Hadamards and pairwise CNOTs. Assign opposite clock and system phases, with system phases
2j θ on bit j, θ = W t/(d − 1). Transforming the clock in the conjugate Fourier basis and recording
its outcome gives uniform time states separated by 2π/d in phase, up to a sign convention. An
alternative for the overlap alone is the controlled system phase on the unconditioned history.
Measure a |+⟩ ancilla in X, Y to recover the real and imaginary parts of P (eiθ ). For four levels
use the three differences π/2, π, 3π/2 (any three distinct quarter phases). Use fresh energy
measurements for s, µ.
History qubits
d = N for full Fourier clock
max wk
F = (d + 1)/(3(d − 1))

4
4
1/4
5/9

6
8
1/8
3/7

8
16
1/16
17/45

10
32
1/32
11/31

12
64
1/64
65/189

14
128
1/128
43/127

16
256
1/256
257/765

The full-clock row follows by summing k, k 2 . The Hadamard overlap test needs one extra ancilla.
As a control, the relaxed weights give P (i) = (1 − i)/6, P (−1) = 0 and P (−i) = (1 + i)/6.
Without it, reverse preparation after the phase and measure the all-zero probability |P |2 . For an
independent check, the return probability has curvature −FQ /2 in time at the origin. A finite-step
lower bound follows from 1 − cos x ≤ x2 /2, namely 4(1 − |P |2 )/(W ∆t)2 ≤ F.
Entanglement and preparation. Measure agreement of both full strings in Z and independently in X. Their projectors commute since matched Pauli pairs commute. Their intersection
is the target Bell product. Thus FBell ≥ pZ + pX − 1. A state of Schmidt number k has fidelity
at most k/d by Cauchy–Schwarz on its Schmidt coefficients and convexity. For d = 4, a lower
bound above 3/4 certifies rank four. It does not establish exact purity. For model-specific tests
independently bound leakage, level nonlinearity, phase error and drift. A trace distance D shifts
any event by at most D, and any bounded unitary expectation by at most 2D. A worst eigenphase
error u adds at most u to the overlap by |eiu − 1| ≤ |u|. Abort the ideal interpretation if these
checks fail. For mixed histories the population calculation is a variance proxy.
Finite statistics used throughout. For at most 64 preregistered means of independent [0, 1]
2
samples with M trials each, a union bound gives failure probability at most 128e−2M ϵ (Hoeffding).
Both (M, ϵ) = (500000, 0.0032) and (32000000, 0.0004) give less than 0.005 per family. Add
certified absolute biases 0.0008 or 0.0001, respectively, to get 0.004 or 0.0005. Use the first budget
on (1 + X)/2 for signed observations X, doubling the error on conversion. The next example gives
the tighter signed budget. Include calibration uncertainty separately and never treat fitted error
mitigation as independent trials.

4


QUANTUM INFORMATION

5

/

FRONT U2

Lluis Eriksson

Rejection thresholds and two other clock experiments

Visibility test. To obtain signed error 0.004, use 2 000 000 trials per quadrature
√ with probability
error 0.0016 and bias 0.0004. If all six estimates vanish, then v ≤ 0.004 2 + 0.004 ≤ 1/100
allowing 0.004 further modulus error. Reject the clock model if a simultaneous lower bound on F
exceeds 133/225. In general use the measured v upper limit. For population errors e on s, µ/3,
take
F− = max{0, [1 + 8(ŝ − e) − 4(|µ̂ − 3/2| + 3e)2 ]/9}.
This tests consistency across preparations. A diagonal phase controlled by construction and
the populations used to program it cannot constitute independent evidence for an exotic time
dynamics.
The continuous Fisher identity. F3, Eq. (9) and Theorem 4.1,R use a different experiment.
√
For energy density pC on a half-line with g = pC ∈ H01 , IC = |g ′ |2 = IF (pC )/4 ≤ σT2 in
angular frequency units. Outside this domain the intrinsic quantity is infinite by convention. The
covariance time POVM is the Fourier measurement on the zero extension. After removing the
mean phase slope, Plancherel and |∂q ∥ξ∥| ≤ ∥∂q ξ∥ prove the bound for vector amplitudes ξ. In
energy units multiply the Fisher term by ℏ2 .
Shape a positive-frequency wave packet g(q) = 2b3/2 qe−bq for q ≥ 0, with b > 0. Integration of
the exponential moments gives unit norm and IC = b2 . A balanced frequency-shear interferometer
measures
Z
V (u) =
g(q)g(q + u) dq = (1 + b|u|)e−b|u| .
At u = 1/b, require 0.73575 < V < 0.73576 before adding independent shape and readout
tolerances. More generally the same overlap for ξ is the modulus of the characteristic function
of time. Centering and bounding the cosine gives 2(1 − V (u))/u2 ≤ σT2 . Compare with an
independent calibrated arrival-time histogram including a certified tail bound. A limited time
gate alone cannot upper-bound the variance. Optical synthesis here probes the Fourier reduction,
without realizing a type II1 factor.
p

Mass shell. For Hlab = p2 + (m + Hint )2 , 0 ≤ Hint ≤ Ω and p > 0, increasing derivative
bounds all secants. Pairwise variance and the convex roof of SLD information give F3, Theorem
5.1,
(m + Ω)2
m2
F
≤
F
≤
Frest .
rest
lab
p2 + m2
p2 + (m + Ω)2
Ramsey-prepare the endpoint superposition. For p = 12, Ω = 4, measure both fringe quadratures
versus dimensionless duration, compare
fitted slopes to the independently calibrated rest slope
√
4. The squared slope ratios are ( 160 − 12)2 /16 ∈ (0.02633, 0.02634) at m = 0 and 1/4 ∈
[25/169, 9/25] at m = 5. The former must be at most 1/36 by rationalizing the energy difference.
A disjoint confidence interval rejects that implementation. A zero base mass allows massive
excitations. These programmed rotations simulate a dispersion relation.

5


QUANTUM INFORMATION

6

/

FRONT U2

Lluis Eriksson

Optical stability and the spin-chain barrier

A conditional Allan bound. Lock a Ramsey experiment at quadrature. A binary event
has probability [1 + V sin(2πνT y)]/2, for carrier ν, interrogation T , contrast V and fractional
offset y. Its Fisher information at zero is (2πνT V )2 . With n independent atoms per cycle and M
independent cycles per block, locally unbiased estimates satisfy
σy2 (τ ) = 12 E[(ŷj+1 − ŷj )2 ] = Var(ŷj ) ≥ (2πνT V )−2 /(nM ).
This uses independent identically distributed block estimates of a common offset and τ = M Tcycle .
Taking ν = 429 THz, T = Tcycle = 1 s, V = 4/5, n = 1000, M = 3600 gives a floor in
(2.444, 2.445)10−19 . A calibrated population Allan deviation below it would reject this sampling
and estimator model. A single small
empirical deviation requires a sampling analysis. An Sr
p
comparison reported 4.8 × 10−17 / τ /s [10], giving 8 × 10−19 at one hour. A later zero-dead-time
implementation reached 2.9 × 10−19 at 20 000 s [11]. Neither run implements the specified clock
history. Shared oscillators, adaptive bias, squeezing and dead time require their own analysis. F3
alone supplies no Allan or visibility law for an optical servo.
What doubles. Let K be a local contraction, E = K ∗ K, P a commuting remote effect,
p = ⟨E⟩ > 0, q = ⟨P ⟩ ∈ (0, 1),
shift j/p − q ≥ η > 0. For a target
√ j = ⟨EP ⟩. Demand a measured
p
shift δ and vector error ϵ ≤ 2 one may take η = δ − ϵ 1 − ϵ2 /4 when positive, by the pure-state
trace distance. Suppose
q

| Cov(E, P )| ≤ ρ Var(E) Var(P ),

ρ = e−mad .

Since E 2 ≤ E and P 2 ≤ P , F4A, Theorem 1.4 [4], gives
p2 η 2 ≤ p(1 − p)q(1 − q)ρ2 ,

p≤

q(1 − q)ρ2
.
η 2 + q(1 − q)ρ2

In contrast, an operator-norm clustering estimate | Cov | ≤ Be−mad alone yields p ≤ Be−mad /η.
These are upper bounds. The doubled rate requires fixed nonvanishing contrast and controlled
prefactors. A gap does not supply the variance-normalized contraction on a general quantum
algebra. F4A Remark 5.2 explicitly tests this loophole for spin flips.
A homogeneous control. The open zero-field classical Ising chain with tanh J = 1/2 has
probability 3/4 to copy each preceding spin. Prepare its square-root amplitudes by controlled
rotations. At distance d, the centered binary transfer eigenvalue is 2−d , with no end correction.
Selecting a positive spin succeeds half the time and raises the remote probability by 2−d /2. This
saturates the bound with a shrinking signal. No diagonal filter on that single site can exceed this
shift, by convexity of the two conditional laws.

6


QUANTUM INFORMATION

7

/

FRONT U2

Lluis Eriksson

A gapped fixed-contrast equality experiment

Theorem 2 (Nested spin events). For every d ≥ 1 a nearest-neighbor preparation on d + 1 qubits
has a uniformly gapped finite-range parent Hamiltonian. For the diagonal endpoint algebras its
maximal correlation is 2−d , and the maximum probability of raising Pr(X0 = 1) from 1/2 to one
by a diagonal filter at d is exactly 1/(1 + 4d ).
Proof. Put pi = 1/(1 + 4i ). Start spin 0 in |+⟩
p and subsequent spins in zero. Conditioned on
Xi = 1, rotate the next spin through 2 arcsin pi+1 /pi around Y . Measuring gives nested events
Xi+1 ≤ Xi and Pr(Xi = 1) = pi . A binary centered diagonal space has dimension one. Its sole
squared correlation between i < j is
[pj (1 − pi )]2
pj /(1 − pj )
=
= 4i−j .
pi (1 − pi )pj (1 − pj )
pi /(1 − pi )
Selecting Xd = 1 makes X0 = 1 with certainty and attains the preceding bound. The target
vector can be fixed to the all-ones string for each length. Here ma = log 2 is a diagonal inverse
correlation length in lattice units.
P
√
Write n = d + 1, |k⟩ = |1k 0n−k ⟩. The prepared state is nk=0 wk |k⟩ with w0 = 1 − p0 ,
wi = pi−1 − pi for 1 ≤ i < n, wn = pn−1 . Each ratio wk+1 /wk ≤ 2/3 by substitution. Penalize
every adjacent 01 by its unit projector, an Ising interaction with boundary fields. Add for each
site k = 0, . . . , n − 1 the projector onto
p
√
√
( wk+1 |0⟩ − wk |1⟩)/ wk + wk+1

conditioned on left neighbor 1 and right neighbor 0, with virtual boundary bits 1 and 0. The legal
subspace is invariant. Its complement costs at least one. On the legal basis these rows form a
bidiagonal n × (n + 1) matrix B with parent B ∗ B. They
p annihilate just the desired ray. For
p every
y, the two shifted parts of B ∗ y have norms at least 3/5∥y∥ (larger part) and at most 2/5∥y∥
(smaller
part),
respectively. The reverse triangle inequality on B ∗ y bounds the gap below by
p
p
2
( 3/5 − 2/5) > 0.0202 in projector units.
This inhomogeneous constrained spin model uses three-site terms. It is not the uniform transversefield Ising or XY ground state. Its exact finite-size prediction, with no thermodynamic extrapolation, is
Separation d

1

2

3

4

5

6

Diagonal correlation

1/2

1/4

1/8

1/16

1/32

1/64

Success

1/5

1/17

1/65

1/257

1/1025

1/4097

7


QUANTUM INFORMATION

8

/

FRONT U2

Lluis Eriksson

Spin readout, finite boundaries and dual costs

Device sequence. On an ion or transmon line use the controlled rotations above (two CNOTs
per bond), then simultaneous Z readout. A Rydberg implementation needs individually addressed
controlled rotations and calibrated blockade leakage. Reverse the circuit on a held-out sample for
a coherent return check. Record every shot, including failure and loss. Verify that accepted shots
are the all-ones string, or measure the conditional remote shift directly. The diagonal tests alone
also work on the dephased distribution. They certify no uniquely quantum advantage. Randomize
filter settings and measurement order. Exclude communication from the selector to the remote
preparation. In particular do not reprepare the far endpoint after selection.
Two-dimensional Ising comparison. F4A, Theorem 1.4(c), gives ρ = (3/10)d for the
disordered infinite square lattice at J = log(3/2)/2 on the diagonal algebra. For q = η = 1/2 the
ceiling at d = 2 is 81/10081. For an actual finite open strip of width w, enumerate column spins s
P
and put U (s) = i<w si si+1 with indices starting at one. Use the positive transfer weights
T (s, t) = exp{J[s · t + U (t)]},

l(s) = eJU (s) .

At columns i, i + d (starting at zero, final column D) the exact joint table is proportional to
(l⊤ T i )s (T d )st (T D−i−d 1)t . Normalize and aggregate to the two measured bits. At this J, common
factors cancel and weights are rational since exponent differences are even multiples of J. Prepare
the positive square roots sequentially using normalized suffix weights. For single bits use their
actual Pearson modulus. For unrestricted diagonal column filters use the second singular value of
the joint table normalized on both sides by inverse square-root marginals, by centered Cauchy–
Schwarz. For the top corner bits of a 2 × 3 open strip the exact correlation is 175/3919, giving
p ≤ 30625/15389186 for unit remote population. Full support actually prevents unit population
for nonzero diagonal selection here. Substituting an infinite-volume exponent in a short open
array without a transfer check is unjustified.
Noise budget at d = 3. Use independent calibration and test records. Suppose the calibration
intervals for selector, remote and joint probabilities have centers (1/65, 1/2, 1/65) and radius
e = 1/2000. With u = 1/65,
u + e − (u − e)(1/2 − e)
ρ+ ≤ p
< 0.140.
(u − e)(1 − u − e)(1/4 − e2 )
For the same test centers η− = (u − e)/(u + e) − 1/2 − e > 0.4365. With the unrounded bounds,
pmax < 0.025. Reject if the independent success lower limit exceeds the ceiling for its measured
shift. For other centers recompute all limits. Agreement at equality is not a detection of a
discrepancy. On the same record the binary covariance test can become an identity. The separate
records test stability and locality. A 10−4 bias allowance is demanding. Use wider propagated
intervals if it cannot be certified.
√
√
A separate commutant test. Prepare Ω = q|11⟩ + 1 − q|00⟩, 0 < q < 1, target |11⟩
and left norm cap R > 0. The left algebra is cyclic and separating here. Project on 1 with
√
amplitude min(R, 1/ q), scaling by R for a physical contraction. The best squared vector error is
√ 2
(1 − R q)+ by the 11 component. F4A Theorem 1.1 gives the matching right witness H ′ = s|1⟩⟨1|,
√
s = (1/(R q) − 1)+ , with value s/(1 + s) − R2 qs. For q = 1/4, R = 1, both give 1/4. Measure q,
success and overlap, retaining phase by a controlled reference arm. No cyclicity assumption on a
one-site algebra of the longer chain is needed.

8


QUANTUM INFORMATION

9

/

FRONT U2

Lluis Eriksson

Thermal Petz thresholds and a saturation witness

For a faithful state ω diagonal in basis i, set mf (a, b) = bf (a/b), Jf (A)ij = mf (λi , λj )Aij and
Q(X) = Tr XJf−1 (X) on traceless Hermitian tangents. Use the restricted states and tangents at
each algebra. Test Qj − Qj+1 ≥ κ(Qj+1 − Qj+2 ) for all tangents at each step. For a strict final
inclusion and unital nested algebras F4B, Theorem 1.2 [5], requires
GN (κ) =

N
−1
X

κj ≤ [2f (0+ )]−1

j=0

when f (0+ ) > 0. The arithmetic, squared mean of square roots, and logarithmic means give
respectively SLD (Bures normalization), Wigner–Yanase (WY), and Kubo–Mori (KM). The
ceilings are 1, 2 and vacuous. GN is computed from a certified κ, not an independently measured
observable. At κ = 1 it equals N for every metric. Even KM can give κ∗ = 0 on all tracial chains,
by choosing a tangent retained at one restriction and lost completely at the next.
A solvable thermal triple. Use full two-qubit observables, the second qubit alone, and scalars.
With Φ = |Φ+ ⟩⟨Φ+ |, set ω = aΦ + b(I − Φ), a + 3b = 1. This is Gibbs for −∆Φ at β∆ = log(a/b).
For any traceless qubit Pauli direction A of unit length, D = I ⊗ A has squared matrix weight 1
in each of the two off-diagonal blocks of Φ, zero in the first diagonal block and 2 in the remaining
block. Thus Tr DJf (D) = ηf = 2mf (a, b) + 2b. Polarization gives the same scalar form in every
direction.
For any X, Q1 = ∥x∥2 with xi = Tr[(I ⊗ σi )X] because the marginal is I/2. Dual Cauchy–
Schwarz gives Q1 ≤ ηf Q0 . Equality holds at Xf = Jf (D) with Q0 = ηf , Q1 = ηf2 , Q2 = 0.
Consequently
G2 (κ∗ ) = 1 + κ∗ = 1/ηf ,

Q0 − (1 + κ)Q1 = ηf [1 − (1 + κ)ηf ].

At (a, b) = (81, 1)/84 the three values are 1, 21/13 and [40/(21 log 81) + 1/42]−1 ∈ (2.18, 2.20).
For κ = 1 only KM passes. In particular the SLD and WY witness slacks are −1 and −65/441
respectively. For the depolarizing mixture weight p = 4b, F4B Theorem 1.4 also identifies the exact
qubit relative-entropy threshold pc = 4/(e4 + 3) ∈ (0.06944, 0.06945) at κ = 1. This extension
beyond quadratic tangents is specific to the stated family.
Where a logarithm does appear. As b ↓ 0, 1/ηKM ∼ log(a/b)/2 at fixed N = 2. This is a
spectral limit. F4B Theorem 1.3 adds a finite exp Dmax (ωL ⊗ ωR ∥ω) ceiling under its bipartite
penultimate-algebra hypothesis. Neither result predicts divergent detector noise.

9


QUANTUM INFORMATION

10

/

FRONT U2

Lluis Eriksson

Tomography, independent channels and negative controls

State certification. Randomly select one of the four Bell preparations with probabilities
(81, 1, 1, 1)/84. Apply an independently calibrated bilateral U ∗ ⊗ U twirl over the single-qubit
Clifford group. Pauli averaging removes off-diagonal Bell entries and the remaining permutations equalize the three orthogonal populations. Forget the key. Undo Bell preparation before
measurement to estimate a from the zero string. Randomize a separate set of XX, XY, . . . , ZZ
measurements and include their one-body marginals. Compare all 15 Pauli coefficients to the
twirled model. A finite goodness-of-fit check alone cannot certify exact symmetry. The analytic
one-parameter intervals require an ideal twirl or a validated implementation model. With general
state uncertainty use the full tangent test below.
If the simultaneous interval lies in 0.958 ≤ a ≤ 0.970, outward evaluation with b = (1 − a)/3
gives
GSLD
= 1,
1.57 < GWY
< 1.67,
2.07 < GKM
< 2.32.
2
2
2
These ranges separate well before the spectral singularity. Testing κ = 1/3 separates SLD from
WY, and κ = 1 separates WY from KM.
Finite physical probes. In Bell order Φ+ , Φ− , Ψ+ , Ψ− , D = I ⊗ Z swaps the first pair and
minus-swaps the second. Prepare ω ± hXf with h = 1/5. The two diagonal blocks have entries
(a, b) and (b, b) with respective off-diagonal elements ±hmf and ∓hb. Positivity follows from
h2 m2f < ab and h < 1 at the nominal setting, using mf ≤ (a + b)/2. Diagonalize each real
block, randomly prepare its eigenvectors according to their eigenvalues and measure ZB . The
half difference divided by h equals ηf exactly by linearity. With absolute signed mean errors
0.004, the propagated error is at most 0.020. Reject the specified preparation-response law if the
independently measured interval misses the prediction. Reconstruct the full tangent by the same
differences in the 15 Pauli observables to check the quadratic slack. The exported lotteries use the
nominal input, so adjust or bound mismatch when using a different reference state.
Limits of discrimination. These are distinct state functionals. Reconstructing them from one
density matrix cannot reveal which metric nature selects. Programming the three probes checks
three controls. For an independent physical channel hypothesized to realize one of these tangents,
measure its response blind to the label. An equilibrium field tilt exp(log ω + hD)/Z(h) has KM
derivative by differentiating the exponential. Its finite differences have truncation error and must
not be identified with the exact linear mixtures.
General finite N . Tomograph the full state and propagate restrictions by partial traces. In a
common traceless Hermitian basis form Gram matrices Hj of each restricted quadratic form. For
Aj = Hj − Hj+1 , the largest common weight is the infimum of x⊤ Aj x/(x⊤ Aj+1 x) over steps and
positive denominators. Zero denominators impose no extra constraint by monotonicity. Check
positive semidefiniteness of every Aj − κAj+1 throughout the state confidence region to certify a
lower bound. One strictly negative witness throughout certifies failure. Unresolved signs or loss of
faithfulness require reporting an inconclusive result.

10


QUANTUM INFORMATION

11

/

FRONT U2

Lluis Eriksson

Regime B. Reflection positivity and conditional windows

What is fixed. M4 paper 10, Theorem 3.2(c) [6], fixes a scalar temporal symbol. Write M 2 > 0,
u = cos p, x = 2 − 2u. Then
A = M 2 + (1 − 4c1 )x + c1 (2 − 2 cos 2p) = M 2 + x − c1 x2 .
On 0 ≤ x ≤ 4, positivity requires and suffices that c1 < 1/4 + M 2 /16, by monotonicity or concavity.
The discriminant in u is 4(1 + 4M 2 c1 ). The roots and signs give the following classifications for
the stable simple-pole cases.
Range

Roots in u

Spectral implication

I. 0 < c1 < 1/4 + M 2 /16

one > 1, one < −1

II. −1/(4M 2 ) < c1 < 0

both > 1

III. c1 < −1/(4M 2 )

conjugate nonreal

Positive weights, negative transfer eigenvalue,
site positivity but link failure.
Opposite residues, negative spectral weight,
site and link failure.
No positive real transfer spectral
representation.

√
For example, the Fourier coefficients of 1/(r −cos p) for r > 1 are e−|n| arcosh r / r2 − 1 by geometric
summation. A negative root gives alternating sign after shifting by π. Partial fractions give the
weight signs in the table. At zero coupling there is one positive pole. The discriminant boundary
has a double pole. The stability boundary has a zero mode at p = π. There are no three generic
ghost-free phases.
A static dictionary, explicitly added. In the zero-mass limit replace the temporal lattice
variable x by a continuum spatial a2 k 2 and assume the resulting scalar kernel couples to nonrelativistic masses with Newtonian normalization. This is a separate model, not an exact lattice
Fourier transform. For b = −c1 a2 > 0 take the kernel as exact at the pole scale. Then
1
1
1
= 2− 2
,
2
2
k (1 + bk )
k
k + 1/b

V (r) = −

√
Gm1 m2
(1 − e−r/ b ).
r

The transform follows from the decaying Green function of −∇2 + 1/b. This gives one unit
repulsive Yukawa correction. Lee et al. [12] give a 95% gravitational-strength range limit 38.6 µm.
Thus the excluded window in this dictionary is −c1 a2 ≥ (38.6 µm)2 , equivalently the exchange
rest energy must exceed ℏc/(38.6 µm) ∈ (5.112, 5.113) meV. The input is a rounded experimental
limit. Neither a generic multi-pole force nor a weakly coupled scalar inherits this cut. Keeping
only an effective Taylor coefficient does not justify resummation at its extra pole.

11


QUANTUM INFORMATION

12

/

FRONT U2

Lluis Eriksson

Propagation, inflation and geometric nonuniqueness

Tensor-wave dictionary. Postulate the same time symbol for a transverse tensor mode with
continuum spatial term M 2 = (ak)2 . Continue p = iaE/(ℏc), set P = ℏck and expand A = 0 on
the light branch. Since A = M 2 + p2 − (1/12 + c1 )p4 + O(p6 ),
E 2 = P 2 + A4 P 4 + O((a/ℏc)4 P 6 ),

A4 = −(1/12 + c1 )(a/ℏc)2 .

This expansion requires small ak and controlled higher coefficients. A spatial lattice correction
would change the coefficient. At c1 = −1/12 the leading term vanishes even though the heavy pole
remains. Assume precisely the single-power propagation, source, redshift and prior conventions of
LVK, GWTC-4.0, Table 5 [13]. Its central 90% credible interval [−0.62, 0.19]103 eV−2 pulls back
to
−190(ℏc)2 eV−2 ≤ (1/12 + c1 )a2 ≤ 620(ℏc)2 eV−2 .
p

Thus a |1/12 + c1 | has upper endpoints between 2.719 and 2.720 µm for negative coefficient
1/12 + c1 , and 4.913 and 4.914 µm for positive. These are transformed posterior quantiles, not
a new likelihood or a hard logical exclusion. The distinct mass parameter has 90% upper limit
mg c2 ≤ 1.92 × 10−23 eV, corresponding to reduced wavelength above 1.027 × 1016 m. Do not
equate this with the heavy pole of a two-mode propagator.
Inflation dictionary. For a separately assumed metric action f (R) = R + R2 /(6Ms2 ), Ms2 > 0,
the trace equation 3□fR + RfR − 2f = 0 gives (□ − Ms2 )R = 0. The scalaron is a separate scalar
mode. This is no derivation of a negative tensor residue. Use only the leading slow-roll template
ns = 1 − 2/Ne , r = 12/Ne2 [16]. For a quoted ns = n̄ ± s, the illustrative two-error band is exactly
2/(1 − n̄ + 2s) ≤ Ne ≤ 2/(1 − n̄ − 2s).
Data convention
Planck 2018 temperature, polarization and lensing [14]
ACT DR6 P-ACT [15]
ACT DR6 P-ACT-LB [15]

ns

Integer Ne in band

0.9649 ± 0.0042
0.9709 ± 0.0038
0.9743 ± 0.0034

46 to 74
55 to 93
62 to 105

The last band misses 50 to 60 in this approximation. Corrections, reheating and dataset dependence
matter. These are overlapping data combinations, not independent votes against R2 .
Why F1 and F2 do not fix the maps. F1 Theorem 1 [1] permits sharp normalized graph
errors 1/7 with a bulk vertex and 1/5 with none at fixed singleton entropies. F2 Theorem 5.1
[2] permits a transport curvature interval [1 − W (U )/r, 1 − W (L)/r] even at fixed endpoint rows,
with quantum realizations under its chart conditions. No term there fixes a, tensor couplings, a
spacetime signature or an inflationary clock.

12


QUANTUM INFORMATION

13

/

FRONT U2

Lluis Eriksson

The observer constant and three explicit noise hypotheses

In F3, Theorem 4.1, the normalized-trace
√ entropy deficit is bounded below by a nonincreasing
variational envelope E(κ), with κ = IC /β or the larger σT /β in natural units. Its sharp
asymptotic statement is
lim κ2 E(κ) = C =

κ→∞

Z 1 q

2

1 − s2 + s2 log s2 ds

∈ (0.3523650502096786, 0.3523650502096787).

0

This is neither a finite-κ equality nor a length variance. F4B bounds a dimensionless chain weight.
It supplies no rule relating a nesting count to independent spatial modes.
√
Independent certificate. On 0 ≤ s ≤ 1/2 expand 1 − z at z = s2 (1 − 2 log s) ≤ (1 +
2 log 2)/4 =: z0 < 1. After order n the integrated error lies in [−z0n+1 /2, 0], since all nonconstant
coefficients are negative with absolute sum one. For each power k, integrate s2k (1 − 2 log s)j
by parts for j = 0, . . . , k. On the right put t = 1 − s. Dividing the radicand by 2t2 gives
P
1 − k≥1 2tk /[k(k + 1)(k + 2)]. Its square root again has nonpositive nonconstant coefficients
with absolute sum at most one by the binomial series
√ and monotone convergence at√1. Determine
coefficients by squaring. Integrating with weight 2t bounds the right tail by 2/2n+4 . The
verifier uses n = 100.
Stipulated models. Let L be the baseline, T = L/c, tP = ℓP /c. Postulate independent centered
contributions of variance Cℓ2P , summed with unit gain. Set N = 1 for bare jitter, N = L/ℓP for a
path random walk (effective variance count), or free N for a mesoscopic model. The predictions
conditional on this normalization are
√
√
√
σL = ℓP CN , σt = tP CN , σh = ℓP CN /L.
√
Perfect coherence instead gives N in place of N for an integer number of terms. CODATA
2022 [17] gives ℓP = 1.616255(18)10−35 m. Propagating the quoted one-standard-uncertainty
input range yields bare (9.594, 9.595)10−36 m and (3.200, 3.201)10−44 s. These enclosures describe
variation over the chosen input interval. They are not hard bounds on the physical constant.
L (m)

Bare σh

Walk σL (m)

Walk σt (s)

Walk σh

40
600
4000

2.40 10−37
1.60 10−38
2.40 10−39

1.51 10−17
5.85 10−17
1.51 10−16

5.03 10−26
1.95 10−25
5.03 10−25

3.77 10−19
9.74 10−20
3.77 10−20

Entries are rounded reference scales. A dimensionless strain RMS is not an amplitude spectral
density (ASD). Even equal RMS values can occupy disjoint frequency bands.

13


QUANTUM INFORMATION

14

/

FRONT U2

Lluis Eriksson

Which noise models actually fail?

A fully specified temporal law. To obtain a spectrum impose stationary covariance Rh (u) =
σh2 (1 − |u|/T )+ , realized by a moving box average of white noise. Fourier transformation of the
box autocorrelation
gives two-sided PSD S2 = σh2 T sinc2 (πf T ), sinc x = sin x/x. Use one-sided
√
ASD 2S2 at positive frequencies. With ξ = N ℓP /L, the two-sided amplitude coefficient is CξtP .
The path walk has ξ = 1. It is a walk in path length, not Brownian growth in laboratory time.
Shared shear. For two equally responding, fully correlated straight Michelsons assume precisely
Holometer Eq. (2) [18], in its two-sided Fourier convention,
S12 = βL sinc2 (πf T ) + β2L sinc2 (2πf T ).
The published 2σ regions imply |βL | < 0.10tP , |β2L | < 0.25tP . Hence even |βL + β2L /2| <
9tP /40 < CtP . This rejects the stipulated shared path walk as well as a shared unit-Planck
normalization under this template. For the first term alone and constant real correlation rc , a
necessary condition is |rc |ξ < 0.10/C. Zero cross correlation evades this particular test. Other
symmetries and transfer functions need their own analyses.
Direct strain coupling. Assume the same auto-spectrum, unit calibrated strain response,
independence from instrumental noise, and that the observed ASD at a frequency bounds the
true signal ASD there. The last condition is an explicit empirical cap, since a finite PSD estimate
fluctuates. Then
Acap (f )2
ξ≤
.
2CtP sinc2 (πf T )
√
The GWTC-2 representative Livingston data [19] give 4.8985492
× 10−24 / Hz at 100 Hz. The
√
walk ASD at zero-frequency limit lies in (1.949, 1.950)10−22 / Hz. At L = 4000 m the ratio at 100
Hz lies in (39.79, 39.80), giving ξmax ∈ (0.000631, 0.000632). All 17 available bins from 99 through
101 Hz exceed a factor 36 in predicted-to-observed ASD. Even a factor 30 upward allowance
on amplitude leaves this direct model incompatible. This comparison is not a published LVK
confidence limit on holographic noise. A claimed significance requires spectral estimator statistics,
calibration and an instrument
√ response model. For bare jitter the corresponding low-frequency
−41
ASD is below 1.240 × 10 / Hz.
What remains
open. The historical GEO600 average peak sensitivity reported as better than
√
3 × 10−22 / Hz [20] is only an upper summary. It cannot alone order the actual floor against
the proposed walk. A weakly coupled model with ξ = 10−6 and the stated temporal law passes
the displayed L1 and shared-shear cuts. This establishes compatibility with these comparisons
only. Scaling in L by itself cannot be excluded. To see the degeneracy, move a fixed variance to a
narrow spectral band outside the observation band, or set the relevant detector response to zero.
This also explains why no timing constraint on a de Sitter observer follows directly.

14


QUANTUM INFORMATION

15

/

FRONT U2

Lluis Eriksson

Verification and scope

Reproduction. Run ./check.sh for the offline certificates, rejection tests, Lean build, fresh
kernel replay, declaration audit and typesetting. The Python core uses Fraction and mpmath.iv
with 80 decimal digits. The syntax check rejects floating literals, explicit float conversions and
selected unsafe operations. It supplements code review. Interval comparisons use separated
endpoints. Published numbers are decimal inputs, not measurements repeated here. The finitestrip calculation uses rational transfer weights, cross-checked by summing all 64 configurations.
Circuit tests. The optional hardware.py program exports and reimports 91 OpenQASM 2
circuits for ideal statevector tests. They cover history readout, four-level phase quadratures,
endpoint Ramsey scans, the wall chains, a six-spin strip and Bell probes. The simulation uses
conventional floating point and is entirely outside the proof. Pulse compilation, randomized
shot selection and calibration remain platform-specific. reduce_counts.py uses exact rational
decisions for the included synthetic count format. No data in that example came from quantum
hardware.

Lean formalization scope
Domain

Checked in Lean 4.36.0, Init only

Mathematical or experimental input
outside Lean

Clock (6)

Circular distance case split, two
product estimates, centered variance
bound, quarter-phase equations and
gap subtraction
Covariance cancellation, equality
identity, odds recurrence, wall
coefficient comparison and scalar
resolvent equality
Slack sign equivalence, rational WY
value and three-step obstruction

Trigonometric estimates, phase
representation, quantum Fisher identity,
noise model and Ramsey analysis

Remote preparation
(5)

Metric (3)

Gravity and noise (4)

Symbol identity, discriminant square
completion, partial fraction after
clearing factors, shear combination

Commutation, covariance assumption,
Hamiltonian spectrum, actual transfer
weights and conditional probabilities
Operator means, tangent optimization,
restrictions, symmetry and
measurement reconstruction
Fourier transforms, spectral
interpretation, data, statistical models
and physical dictionaries

Audit boundary. The 18 named local theorems use only standard Lean foundations. The
axiom report is generated for every declaration. The proofs do not import the six upstream proofs
or establish their review status. Neither the laboratory results nor the gravitational comparisons
are end-to-end kernel proofs.
Conclusion. The most direct tests are the three-epoch inequality and the fixed-contrast remote
filter. Both have dimensionless, saturable predictions in finite quantum mechanics. Rejection would
be scientifically informative only with independent calibration of the model inputs. Identifying
either test as evidence for emergent gravity would require a prediction that differs from ordinary
quantum mechanics. The six inputs do not supply one.

15


QUANTUM INFORMATION

/

FRONT U2

Lluis Eriksson

References
[1] L. Eriksson. Sharp graph approximation of six-region entropy vectors with fixed singletons. Front F1,
internal manuscript, Theorem 1 (2026).
[2] L. Eriksson. Exact geometry and curvature ambiguity of quantum mutual information. Front F2,
internal manuscript, Theorems 2.1 and 5.1 (2026).
[3] L. Eriksson. Exact non-asymptotic entropy sandwich for type II1 crossed products, de Sitter Bogomol’nyi constant, relativistic clock dispersion bounds, and Page–Wootters multi-tick rigidity. ARR2026-0N2TAJ6E0X876A57, v1, pp. 7–14.
[4] L. Eriksson. Quantitative Reeh–Schlieder theory in general von Neumann algebras. ARR-20260JYMFSK3WE9D19RX, v1, Theorems 1.1 and 1.4.
[5] L. Eriksson. Universal Petz-metric obstructions, exact spectral duality, and entanglement thresholds
for the discrete quantum null energy condition. ARR-2026-3A2VCAF4VJ9X99K2, v1, Theorems
1.1–1.4.
[6] L. Eriksson. Polymer reblocking phase transitions, reflection-positivity obstructions, perturbed spectral
ceilings, and quantitative OS-to-Wightman continuation. ARR-2026-7FRNZM9HPF8R1R27, v1,
Theorem 3.2.
[7] C. J. Ballance et al. High-fidelity quantum logic gates using trapped-ion hyperfine qubits.
arXiv:1406.5473.
[8] F. Marxer et al. Single-qubit gates, two-qubit gates and readout in a single superconducting device.
arXiv:2508.16437.
[9] H. Bernien et al. Probing many-body dynamics on a 51-atom quantum simulator. arXiv:1707.04344.
[10] E. Oelker et al. Optical clock intercomparison with 6 × 10−19 precision in one hour. arXiv:1902.02741.
[11] X.-Y. Liu et al. A zero-dead-time strontium lattice clock with a stability at 10−19 level.
arXiv:2509.15100.
[12] J. G. Lee et al. New test of the gravitational inverse-square law at separations down to 52 micrometers.
arXiv:2002.11761, Fig. 5 and concluding range limit.
[13] LVK. GWTC-4.0 tests of general relativity, II, parameterized tests. arXiv:2603.19020, Table 5, p. 21.
[14] Planck Collaboration. Planck 2018 results X, constraints on inflation. arXiv:1807.06211.
[15] ACT Collaboration. DR6 power spectra, likelihoods and ΛCDM parameters. arXiv:2503.14452, parameter table, p. 31.
[16] T. Miranda, J. C. Fabris and O. F. Piattella. Reconstructing an f (R) theory from the α-attractors.
arXiv:1707.06457, leading slow-roll relations.
[17] NIST. CODATA recommended values of the fundamental physical constants, 2022. Rev. Mod. Phys.
97, 025002 (2025).
[18] A. Chou et al. Interferometric constraints on quantum geometrical shear noise correlations.
arXiv:1703.08503, Eqs. (1)–(2) and Fig. 3.
[19] LIGO Scientific Collaboration. GWTC-2 Fig. 2, Livingston O3 sensitivity ASD, LIGO-P2000251-v1,
GPS 1240573680.
[20] H. Grote. The status of GEO 600, LIGO-P070124-00-Z, S5 summary.

16
