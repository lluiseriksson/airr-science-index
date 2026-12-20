# Maintenance Is Not Restoration: Endpoint No-Go Theorems, Bounded-Latency Horizons, Exact Dual-Rail SSH Closure, and Quantum Rapid-Replacement Equality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-77MR0BB1E487CAYR/](https://airr.science/papers/ARR-2026-77MR0BB1E487CAYR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-77MR0BB1E487CAYR/ARR-2026-77MR0BB1E487CAYR-v2.pdf](https://airr.science/papers/ARR-2026-77MR0BB1E487CAYR/ARR-2026-77MR0BB1E487CAYR-v2.pdf)
- **AIRR Identifier:** `ARR-2026-77MR0BB1E487CAYR` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, quantum thermodynamics, endpoint restoration, bounded-latency maintenance, continuous holding, trajectory relative entropy, dual-rail SSH chain, Davies generator, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.55/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202677mr0bb1e487cayr.v2](https://n2t.net/ark:/77985/a1arr202677mr0bb1e487cayr.v2)

## How to Cite

> Lluis Eriksson (2026). Maintenance Is Not Restoration: Endpoint No-Go Theorems, Bounded-Latency Horizons, Exact Dual-Rail SSH Closure, and Quantum Rapid-Replacement Equality. AIRR.SCIENCE, ARR-2026-77MR0BB1E487CAYR (v2). https://airr.science/papers/ARR-2026-77MR0BB1E487CAYR/

```bibtex
@article{arr_2026_77mr0bb1e487cayr,
  author  = {Lluis Eriksson},
  title   = {{Maintenance Is Not Restoration: Endpoint No-Go Theorems, Bounded-Latency Horizons, Exact Dual-Rail SSH Closure, and Quantum Rapid-Replacement Equality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-77MR0BB1E487CAYR (v2)},
  url     = {https://airr.science/papers/ARR-2026-77MR0BB1E487CAYR/},
}
```

## Abstract

Lower bounds built from the instantaneous free-energy loss rate of a target state are frequently interpreted as lower bounds on the thermodynamic power required to maintain that state. We demonstrate that this interpretation depends decisively on the operational control task. Whenever maintenance requires only exact restoration at periodically sampled endpoints and the intervention period tau > 0 is unrestricted, any resetting family with uniformly bounded cycle work achieves zero infimal average power even when the target has strictly positive instantaneous entropy production. A degenerate dephasing qubit supplies an exact energy-conserving SWAP counterexample. We repair the hierarchy by separating endpoint restoration, bounded-latency maintenance (tau <= tau_max), and continuous holding, and prove that whenever t -> F(T_t rho_*) is convex and nonincreasing (as established rigorously for pure dephasing via d^2 D/dt^2 > 0), the bounded-latency optimum equals the exact boundary value [F(rho_*) - F(T_{tau_max} rho_*)]/tau_max, interpolating monotonically between the rapid-control limit and zero. For continuous-time finite Markov chains under the trajectory-relative-entropy holding cost K_mu(P||Q), we replace informal Lagrange-multiplier arguments with a Lagrange-free exact Pythagorean identity K_mu(P||Q) = K_mu(P||P*) + E_Q(h), yielding direct uniqueness, excess-cost stability, and universal subadditivity C_{aQ_1+gQ_2}(mu) <= a C_{Q_1}(mu) + g C_{Q_2}(mu) for arbitrary (non-reversible) generators. Under a shared detailed-balance reference pi, this becomes an exact geometric additivity law; for two-state chains we derive the exact Cauchy-Schwarz additivity defect showing equality holds if and only if us = vr, together with the exact rational cancellation locus a* = 38/125 where incompatible equilibria annihilate the holding cost at finite membrane width. On the microscopic side, a fixed-parity dual-rail pair of odd fermionic Su-Schrieffer-Heeger (SSH) chains yields exact chiral edge modes, an explicit ell x ell Toeplitz sine eigenbasis with Sylvester principal-minor gap certificate det(M_k^T M_k - (t_2-t_1)^2 I) = (k+1)(t_1 t_2)^k > 0, and a repaired uniform Bohr-frequency non-resonance condition 2 delta not in [t_2-t_1, t_2+t_1] that closes a hidden cross-frequency resonance present in v1 while sharpening imperfect-filter Duhamel leakage to the global non-asymptotic bound 2 nu_tail t. Finally, under an explicit resource-cell ledger, energy-conserving graded fermionic SWAPs saturate the fixed-period free-energy bound, yield an exact closed-form coherent qubit entropy-production formula, and obey a universal factor-of-4 separation P*_fast(rho, G_ell) >= 4 k_B T C_ell(p) against continuous Doob holding on all diagonal targets. Every algebraic and discrete proof layer is machine-checked in standalone zero-Mathlib Lean 4.36.0 (36 audited theorems, -DwarningAsError=true, zero sorry, zero native_decide) and paired with an AST-audited zero-float exact rational Python/SymPy verification suite (5 suites, 8/8 pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-77MR0BB1E487CAYR v2 [Quantum Physics] 8 Dec 2026

Maintenance Is Not Restoration: Endpoint No-Go
Theorems, Bounded-Latency Horizons, Exact
Dual-Rail SSH Closure, and Quantum
Rapid-Replacement Equality
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
AIRR.SCIENCE Record ARR-2026-77MR0BB1E487CAYR (v2) · 8 December 2026
Companion archive: https://github.com/lluiseriksson/maintenance-not-restoration-ssh-v2

Abstract
Lower bounds built from the instantaneous free-energy loss rate of a target state are
frequently interpreted as lower bounds on the thermodynamic power required to maintain
that state. We demonstrate that this interpretation depends decisively on the operational
control task. Whenever maintenance requires only exact restoration at periodically sampled
endpoints and the intervention period τ > 0 is unrestricted, any resetting family with
uniformly bounded cycle work achieves zero infimal average power even when the target has
strictly positive instantaneous entropy production. A degenerate dephasing qubit supplies
an exact energy-conserving SWAP counterexample. We repair the hierarchy by separating
endpoint restoration, bounded-latency maintenance (τ ≤ τmax ), and continuous holding, and
prove that whenever t 7→ F (Tt ρ∗ ) is convex and nonincreasing (as we establish rigorously for
pure dephasing via d2 D/dt2 > 0), the bounded-latency optimum equals the exact boundary
value [F (ρ∗ ) − F (Tτmax ρ∗ )]/τmax , interpolating monotonically between the rapid-control limit
and zero.
For continuous-time finite Markov chains under the trajectory-relative-entropy holding
cost Kµ (P ∥Q), we replace informal Lagrange-multiplier arguments with a Lagrange-free
exact Pythagorean identity Kµ (P ∥Q) = Kµ (P ∥P ∗ ) + EQ (h), yielding direct uniqueness,
excess-cost stability, and universal subadditivity CaQ1 +gQ2 (µ) ≤ aCQ1 (µ) + gCQ2 (µ) for
arbitrary (non-reversible) generators. Under a shared detailed-balance reference π, this
becomes an exact geometric additivity law; for two-state chains we derive the exact Cauchy–
Schwarz additivity defect showing equality holds if and only if us = vr, together with the
exact rational cancellation locus a∗ = 38/125 where incompatible equilibria annihilate the
holding cost at finite membrane width. On the microscopic side, a fixed-parity dual-rail
pair of odd fermionic Su–Schrieffer–Heeger (SSH) chains yields exact chiral edge modes,
an explicit ℓ × ℓ Toeplitz sine eigenbasis with Sylvester principal-minor gap certificate
det(Mk⊤ Mk − (t2 − t1 )2 I) = (k + 1)(t1 t2 )k > 0, and a repaired uniform Bohr-frequency
non-resonance condition 2δ ∈
/ [t2 − t1 , t2 + t1 ] that closes a hidden cross-frequency resonance
present in v1 while sharpening imperfect-filter Duhamel leakage to the global non-asymptotic
bound 2νtail t. Finally, under an explicit resource-cell ledger, energy-conserving graded
fermionic SWAPs saturate the fixed-period free-energy bound, yield an exact closed-form
coherent qubit entropy-production formula, and obey a universal factor-of-4 separation
∗
Pfast
(ρ, Gℓ ) ≥ 4kB T Cℓ (p) against continuous Doob holding on all diagonal targets. Every
algebraic and discrete proof layer is machine-checked in standalone zero-Mathlib Lean 4.36.0
(36 audited theorems, -DwarningAsError=true, zero sorry, zero native_decide) and
paired with an AST-audited zero-float exact rational Python/SymPy verification suite (5
suites, 8/8 pytest -W error).

1


1

Three Inequivalent Control Tasks and Scope of v2

Let (Tt )t≥0 be an uncontrolled Markov semigroup (classical or completely positive trace-preserving
quantum) with stationary Gibbs reference γ, and let ρ∗ be a faithful target state. Three distinct
operational tasks must be separated before asserting any power lower bound:
1. Endpoint restoration with unrestricted period: choose τ > 0 and an admissible reset
Rτ restoring ρ∗ at times nτ (n ∈ N), with no constraint on the trajectory for t ∈ (nτ, (n + 1)τ ).
2. Bounded-latency maintenance: endpoint restoration subject to a maximum waiting time
τ ≤ τmax .
3. Continuous holding: the controlled dynamics keeps ρ∗ strictly invariant at all times t ≥ 0
(or confines the trajectory to a prescribed corridor shrinking to {ρ∗ }).
Only the third task holds the target continuously; the first can spend arbitrarily large fractions
of each cycle near equilibrium. Moreover, sustained power must be recorded by an additive cycle
ledger AN or a stream of fresh resource cells: any fixed finite-dimensional battery has uniformly
bounded free-energy drop FW (0) − FW (t) ≤ B, forcing lim supt→∞ [FW (0) − FW (t)]/t = 0.

1.1

Relation to prior work and explicit v2 upgrades

The trajectory-relative-entropy holding cost Kµ (P ∥Q), its large-deviation interpretation, and
explicit reversible Doob optimizers are established results [12, 16, 11, 2, 1]; Theorem 4.1 below
is included in self-contained Lagrange-free form for composition rather than as a priority claim
for the classical Dirichlet formula. Collision-model restoration using target copies and SWAPs
likewise precedes this work: Vacanti, Elouard, and Auffèves [17] distinguish restoring from
stabilizing maps, prove that stationary resources with energy-conserving interactions cannot
stabilize energy-basis coherence, and price the external work needed when energy conservation
is relaxed (see also [3, 10, 9]). In our companion AIRR.SCIENCE studies [5, 8, 6], we developed
energy-pinching maintenance bounds, operational hierarchies, and finite-dimensional Davies
interface lemmas; the present manuscript is the formally verified v2 revision of [7].
Relative to v1 [7], this v2 revision introduces six substantive mathematical and verification
upgrades:
1. Bounded-latency horizon theorem (Theorem 2.4, Proposition 3.1): upgrades the
∗
prose definition of bounded-latency maintenance into an exact sharp minimum P≤τ
=
max
[F (ρ∗ ) − F (Tτmax ρ∗ )]/τmax under convexity of t 7→ F (Tt ρ∗ ), proved strictly for pure dephasing
via d2 D/dt2 > 0.
2. Lagrange-free exact Pythagorean identity (Theorem 4.1): replaces the informal
KKT argument of v1 with Kµ (P ∥Q) = Kµ (P ∥P ∗ ) + EQ (h), handling boundary zeros pij = 0
cleanly, yielding direct uniqueness and exact suboptimal excess cost.
3. Universal subadditivity and exact two-state defect (Theorems 4.2, 5.3): proves
CaQ1 +gQ2 (µ) ≤ aCQ1 (µ) + gCQ2 (µ) for arbitrary non-reversible generators from log-sum
subadditivity, and derives the exact Cauchy–Schwarz defect showing additivity holds if and
only if us = vr.
4. Full chiral SSH spectral proof and non-resonance repair (Theorems 6.1, 7.1,
Proposition 7.3): proves the ℓ × ℓ Toeplitz sine eigenbasis and exact Sylvester principal
minors det(Mk⊤ Mk − (t2 − t1 )2 I) = (k + 1)(t1 t2 )k > 0; repairs a hidden Bohr-frequency
resonance in v1 (δ − sk = −δ when 2δ = sk ) via the uniform non-resonance gap 2δ ∈
/
[t2 − t1 , t2 + t1 ]; and removes the O((νtail t)2 ) remainder from v1’s imperfect-filter Duhamel
bound.

2


5. Closed-form coherent entropy production and universal factor-of-4 separation
(Theorems 9.4, 9.5): derives the exact Bloch-vector formula for σD0 (ρ) and proves
∗ (ρ, G ) ≥ 4k T C (p) universally on all diagonal logical targets (sharp with ratio 4
Pfast
B
ℓ
ℓ
as p → peq ).
6. Standalone zero-Mathlib Lean 4.36.0 formalization and AST zero-float exact
Python/SymPy suite (Section 10): 36 axiom-audited theorems, 5 exact rational verification suites, 8/8 pytest -W error tests, and an explicit formalization-boundary table.

2

Endpoint No-Go Theorem and Bounded-Latency Horizons

Theorem 2.1 (Infrequent-restoration zero-power degeneracy). Let ρt = Tt (ρ∗ ). Suppose that
for every τ > 0 there exists an admissible exact reset Rτ : ρτ 7→ ρ∗ whose cycle work W (τ )
satisfies supτ >0 W (τ ) ≤ M < ∞ for some M ≥ 0. If endpoint restoration allows unrestricted
periods τ > 0, then its infimal average power vanishes:
∗
0 ≤ Pendpoint
≤ inf

τ >0

W (τ )
= 0.
τ

Proof. For any ε > 0, choose τ = M/ε + 1 > 0. Applying Rτ once every period τ yields average
power W (τ )/τ ≤ M/(M/ε + 1) < ε. Since ε > 0 is arbitrary, inf τ >0 W (τ )/τ = 0.
Proposition 2.2 (Finite-battery asymptotic power vanishing). If a single fixed battery has
uniformly bounded free-energy drop ∆FW (t) = FW (0) − FW (t) ≤ B for all t > 0 (B ≥ 0), then
for every ε > 0 there exists T = B/ε + 1 > 0 such that ∆FW (t)/t < ε for all t ≥ T . Hence
lim supt→∞ ∆FW (t)/t ≤ 0.
Proof. For every t ≥ T = B/ε + 1, ∆FW (t) ≤ B < B + ε = εT ≤ εt, so ∆FW (t)/t < ε.
Corollary 2.3 (What the fixed-period free-energy inequality proves). If every admissible reset
over period τ > 0 obeys W (τ ) ≥ F (ρ∗ ) − F (Tτ ρ∗ ), then the fixed-period optimal power obeys
Pτ∗ ≥ [F (ρ∗ ) − F (Tτ ρ∗ )]/τ , and therefore
lim inf Pτ∗ ≥ −
τ ↓0

d
F (Tt ρ∗ )
.
dt
t=0

The instantaneous entropy-production rate is therefore a rapid-control bound, not a lower bound
on unrestricted-period endpoint restoration.
Theorem 2.4 (Exact bounded-latency maintenance horizon under convexity). Suppose f (t) :=
F (Tt ρ∗ ) is convex on [0, ∞) (so f (τ1 ) ≤ (1−τ1 /τ2 )f (0)+(τ1 /τ2 )f (τ2 ) for 0 < τ1 ≤ τ2 ). Then the
average free-energy drop rate R(τ ) := [f (0) − f (τ )]/τ is nonincreasing on (0, ∞). Consequently,
whenever fixed-period protocols saturate Pτ∗ = R(τ ) (as established in Theorem 9.2), the optimal
bounded-latency power over 0 < τ ≤ τmax is attained at the boundary τ = τmax :
∗
P≤τ
(ρ∗ ) =
max

inf

0<τ ≤τmax

Pτ∗ (ρ∗ ) =

F (ρ∗ ) − F (Tτmax ρ∗ )
.
τmax

Proof. Rearranging the convexity inequality f (τ1 ) ≤ (1 − τ1 /τ2 )f (0) + (τ1 /τ2 )f (τ2 ) gives
(τ1 /τ2 )(f (0)−f (τ2 )) ≤ f (0)−f (τ1 ). Dividing by τ1 > 0 yields [f (0)−f (τ2 )]/τ2 ≤ [f (0)−f (τ1 )]/τ1 .
Applying this to τ1 = τ and τ2 = τmax establishes the boundary minimum.

3


Table 1: Certified zero-float outward-safe rational enclosures for the dephasing-qubit bounded∗
latency horizon P≤τ
/(kB T σ(ρc )) at c = 3/10, Γ = 1 (Suite 1 of src/exact_verify.py).
max

3

Maximum latency τmax

Exact fraction

∗
Certified ratio P≤τ
/(kB T σ(ρc ))
max

0.1
1
10
100

1/10
1
10
100

[0.892413, 0.892414]
[0.404393, 0.404394]
[0.046345, 0.046346]
[0.004634, 0.004635]

Exact Dephasing-Qubit Counterexample and Strict Convexity

Consider a degenerate qubit (H = 0) at temperature T with faithful target ρc = 12 I + cσx
(0 < c < 12 ) evolving under pure dephasing c(t) = ce−Γt (Γ > 0), with Gibbs state γ = I/2.
Since the eigenvalues of ρc are 12 (1 ± 2c),
D(ρc(t) ∥I/2) =

 1 − 2c(t)

1 + 2c(t)
ln 1 + 2c(t) +
ln 1 − 2c(t) .
2
2

Proposition 3.1 (Strict convexity and exact bounded-latency horizon of pure dephasing). For
every 0 < c < 12 and Γ > 0, the relative entropy D(t) := D(ρc(t) ∥I/2) satisfies
d
1 + 2c(t)
D(t) = Γ c(t) ln
> 0,
dt
1 − 2c(t)


d2
4c(t)
1 + 2c(t)
2
D(t)
=
Γ
c(t)
+
ln
> 0
dt2
1 − 4c(t)2
1 − 2c(t)

−

(1)
∀t ≥ 0.

(2)

Hence t 7→ F (ρc(t) ) is strictly convex and strictly decreasing. Swapping the qubit after period
τ with a fresh identical cell in ρc conserves total energy (HS = HW = 0), restores ρc exactly,
consumes W (τ ) = kB T [D(0) − D(τ )] ≤ kB T D(0) < ∞, and achieves
Pswap (τ ) =

kB T [D(0) − D(τ )]
,
τ

which decreases strictly from limτ ↓0 Pswap (τ ) = kB T σ(ρc ) = kB T Γc ln 1+2c
1−2c > 0 down to
limτ →∞ Pswap (τ ) = 0, while obeying Theorem 2.4 for every finite latency ceiling τmax > 0.
1+2c
1−2c
′
′′
Proof. Differentiating D(c) = 1+2c
2 ln(1 + 2c) + 2 ln(1 − 2c) gives D (c) = ln 1−2c and D (c) =
4
. Since c′ (t) = −Γc(t) and c′′ (t) = Γ2 c(t), the chain rule yields (1)–(2). Because 0 <
1−4c2
2c(t) < 1, both summands inside the brackets of (2) are strictly positive. Energy conservation
of SWAP follows from HS + HW = 0, and W (τ ) ≤ kB T D(0) triggers Theorem 2.1.

For the benchmark c = 3/10 and Γ = 1, exact arithmetic gives σ(ρc ) = 35 ln 2 ∈
[0.415888, 0.415889] and D(ρc ∥I/2) = 13
5 ln 2 − ln 5 ∈ [0.192744, 0.192745]. Table 1 reports
zero-float outward-safe rational enclosures across four latency scales, illustrated in Figure 1(a).

4

Continuous Markov Holding: Lagrange-Free Pythagorean
Identity and Universal Subadditivity

Let Q = (qij )i,j∈[n] be a continuous-time Markov generator on a finite state space [n] = {1, . . . , n}
with positive off-diagonal rates qij > 0 (i =
̸ j), and let µ = (µ1 , . . . , µn ) be a faithful target
distribution (µi > 0). A controlled generator P = (pij ) with pij ≥ 0 (i =
̸ j) holds µ if µP = 0,

4


P

i.e., i̸=j µi pij =
cost [12, 16] is

P

i̸=j µj pji for every j. The continuous-time trajectory-relative-entropy holding

Kµ (P ∥Q) =

n
X
i=1

(

µi

X

ϕ(pij , qij ),

ϕ(p, q) :=

j̸=i

q,
p = 0,
p ln(p/q) − p + q, p > 0,

and the optimal continuous holding cost is CQ (µ) := inf{Kµ (P ∥Q) : µP = 0, pij ≥ 0}.
Theorem 4.1 (Lagrange-free exact Pythagorean identity and reversible optimizer). Suppose
Q is p
reversible with respect to a faithful distribution π: πi qij = πj qji for all i ̸= j. Set
hi := µi /πi > 0 and define the Doob-transformed controlled rates p∗ij := qij hj /hi > 0 (i ̸= j).
Then:
1. P ∗ satisfies detailed balance µi p∗ij = µj p∗ji and therefore holds µ (µP ∗ = 0).
2. For every feasible stationary generator P holding µ (including boundary controllers with some
pij = 0),
Kµ (P ∥Q) = Kµ (P ∥P ∗ ) + EQ (h),

EQ (h) :=

1X
πi qij (hi − hj )2 .
2 i̸=j

(3)

3. Consequently, CQ (µ) = EQ (h), attained uniquely at P = P ∗ , with exact suboptimal excess cost
Kµ (P ∥P ∗ ) ≥ 0. Moreover, CQ (µ) = 0 if and only if hi = hj on every active edge (qij > 0).
Proof. (1) µi p∗ij = πi h2i qij hj /hi = πi qij hi hj = πj qji hj hi = µj p∗ji , which sums over i ̸= j to
µP ∗ = 0.
(2) Subtracting ϕ(pij , p∗ij ) from ϕ(pij , qij ) termwise—observing that when pij = 0 the difference equals qij − p∗ij , and when pij > 0 it equals pij ln(p∗ij /qij ) + (qij − p∗ij ) = pij (ln hj − ln hi ) +
(qij − p∗ij )—gives
Kµ (P ∥Q) − Kµ (P ∥P ∗ ) =

X

µi pij (ln hj − ln hi ) +

i̸=j

X

µi (qij − p∗ij ).

i̸=j

The first sum vanishes identically for any
stationary P : exchanging indices in the first term

P
P
P
yields j (ln hj ) i̸=j µi pij − i̸=j µj pji = 0. For the second sum, substituting µi = πi h2i and
symmetrizing via πi qij = πj qji yields
X
i̸=j

πi qij (h2i − hi hj ) =

1X
πi qij (h2i + h2j − 2hi hj ) = EQ (h).
2 i̸=j

(3) By the elementary Gibbs inequality ϕ(p, q) ≥ 0 with equality iff p = q, we have
Kµ (P ∥P ∗ ) ≥ 0 with equality iff pij = p∗ij for all i ̸= j, while Kµ (P ∗ ∥P ∗ ) = 0. Thus
CQ (µ) = EQ (h) with unique minimizer P ∗ , and the sum-of-squares form yields the zero-cost
characterization immediately.
Theorem 4.2 (Universal subadditivity of continuous holding cost). Let Q1 , Q2 be arbitrary
finite-state Markov generators with positive off-diagonal rates (neither reversibility nor a shared
equilibrium is assumed), and let a, g > 0. Then for every faithful target µ,
CaQ1 +gQ2 (µ) ≤ a CQ1 (µ) + g CQ2 (µ).

(4)

Proof. For any positive p1 , p2 , q1 , q2 > 0, define yk := qk (p1 + p2 )/(q1 + q2 ) > 0 (k = 1, 2), noting
y1 + y2 = p1 + p2 . Applying Gibbs’s inequality ϕ(pk , yk ) ≥ 0 and summing k = 1, 2 yields
0 ≤ ϕ(p1 , y1 ) + ϕ(p2 , y2 ) = p1 ln

p2
p1 + p2
p1
+ p2 ln
− (p1 + p2 ) ln
,
q1
q2
q1 + q2
5


so ϕ(p1 + p2 , q1 + q2 ) ≤ ϕ(p1 , q1 ) + ϕ(p2 , q2 ) (by continuity this extends to pk ≥ 0). If P1 , P2 hold
µ, then P = aP1 + gP2 also holds µ by linearity, and positive homogeneity ϕ(cp, cq) = cϕ(p, q)
gives
CaQ1 +gQ2 (µ) ≤ Kµ (aP1 + gP2 ∥aQ1 + gQ2 ) ≤ aKµ (P1 ∥Q1 ) + gKµ (P2 ∥Q2 ).
Taking the infimum over feasible P1 , P2 yields (4).

5

Exact Geometric Additivity, Two-State Defect, and Cancellation

Now consider a composite generator Lℓ = aℓ Q+gR (aℓ , g ≥ 0) combining a membrane-suppressed
channel Q and a persistent channel R.
Theorem 5.1 (Exact common-reference additivity and achievability). If Q and R are both
reversible with respect to the same faithful reference π, then Lℓ = aℓ Q + gR is reversible with
respect to π, and for every faithful target µ,
CLℓ (µ) = aℓ CQ (µ) + gCR (µ),
attained uniquely by p∗ij (ℓ) = [aℓ qij + grij ]hj /hi .
Proof. Detailed balance is linear in the generator, so Theorem 4.1 applies to Lℓ , and the Dirichlet
form ELℓ (h) is linear in Lℓ .
Corollary 5.2 (Bidirectional membrane scaling dichotomy). Under Theorem 5.1, if c− e−mℓ ≤
aℓ ≤ c+ e−mℓ , then
gCR (µ) + c− CQ (µ)e−mℓ ≤ CLℓ (µ) ≤ gCR (µ) + c+ CQ (µ)e−mℓ .
Thus: (i) if g = 0, optimal holding cost decays exponentially Θ(e−mℓ ); (ii) if g > 0 and CR (µ) > 0,
there is a uniform persistent resource floor gCR (µ); (iii) if CR (µ) = 0, the persistent channel
lies in the target’s fixed-point sector and creates no floor.
When Q and R do not share an equilibrium, Theorem 4.2 becomes a strict inequality, and
two individually dissipative channels can even annihilate each other at finite width.
Theorem 5.3 (Exact two-state Cauchy–Schwarz additivity defect and equality criterion).
For a two-state chain with target µ = (α, 1 − α) (α ∈ (0, 1)), Q with rates (u, v) > 0, R
with
> 0, and a, g > 0, the exact holding cost of L = aQ + gR is CL (µ) =
p rates (r, s) p
( α(au + gr) − (1 − α)(av + gs))2 , and the additivity defect obeys the exact identity
q

q

aCQ (µ)+gCR (µ)−CaQ+gR (µ) = 2 α(1 − α)

√
√ 
(au + gr)(av + gs)−a uv−g rs ≥ 0, (5)

with equality (exact additivity) if and only if us = vr (i.e., Q and R share the exact same
equilibrium π1 /π2 = v/u = s/r).
Proof. Since every two-state generator with positive rates (q12 , q21 ) is reversible
p with respect to
π = (q21 , qp
12 )/(q12 + q21 ), Theorem 4.1 gives CL (µ) = αq12 + (1 − α)q21 − 2 α(1 − α)q12 q21 =
√
( αq12 − (1 − α)q21 )2 . Expanding aCQ + gCR − CL cancels the linear terms and yields (5).
Squaring the bracketed comparison gives
√
√ 2
√
√ 2
(au + gr)(av + gs) − a uv + g rs = ag us − vr ≥ 0,
with equality if and only if us = vr.

6


(b) Incompatible-equilibrium cancellation

Continuous KL holding cost C` (¹)

Exact C` (¹)
Subadditive upper bound a` CQ + gCR
Asymptotic floor CR ¼ 0:3301

Normalized horizon P ∙¤ ¿max =(kB T¾)

(a) Dephasing-qubit bounded-latency horizon (c = 3=10)
1.0

P ∙¤ ¿max =(kB T¾)

Rapid-control limit = 1
Certified benchmarks

0.8
0.6
0.4
0.2

¿ = 100 : 0:00463

0.0
10−2

10−1

100

Maximum latency ¿max

101

102
¡
1
(units of ¡ )

1.2
1.0
0.8
0.6

38
Exact zero: ` = 6; a ¤ = 125

0.4
0.2
0.0

0

2

4

6

8

10

Membrane width `

12

14

∗
Figure 1: (a) Dephasing-qubit bounded-latency horizon P≤τ
/(kB T σ(ρc )) for c = 3/10, Γ = 1
max
(Proposition 3.1), showing strict monotone decay from 1 (τmax ↓ 0) through certified benchmarks
to 0 (τmax → ∞). (b) Incompatible-equilibrium cancellation for α = 7/10, (u, v) = (4, 1),
(r, s) = (1/5, 3), g = 1, aℓ = e−mℓ with m = − ln(38/125)/6: the exact cost Cℓ (µ) lies strictly
below the subadditive envelope aℓ CQ + gCR and
vanishes identically at ℓ = 6 (a∗ = 38/125)
√
35
despite the nonzero asymptotic floor CR = 26−3
.
25

Proposition 5.4 (Exact cancellation locus and rational witness a∗ = 38/125). Define the signed
drifts DQ (α) := αu − (1 − α)v and DR (α) := αr − (1 − α)s. Whenever DQ (α) and DR (α) have
strictly opposite signs, CaQ+gR (µ) = 0 at the unique positive weight
a∗ = −g

DR (α)
(1 − α)s − αr
= g
> 0.
DQ (α)
αu − (1 − α)v

For the concrete witness α = 7/10, (u, v) = (4, 1), (r, s) = (1/5, 3), g = 1, we have DQ = 5/2 > 0,
DR = −19/25 < 0, us = 12 ̸= 1/5 = vr, exact cancellation at a∗ = 38/125 = 0.304 (where
√
35
both stationary fluxes equal 1239/1250), and asymptotic persistent cost CR (µ) = 26−3
∈
25
[0.330070426, 0.330070427] (Figure 1(b)).

6

Microscopic Closure: Fixed-Parity Dual-Rail Odd SSH Membrane

To derive geometric attenuation microscopically without invoking unphysical even–odd fermionparity coherences [15, 18], take two identical odd Su–Schrieffer–Heeger (SSH) chains [14, 19]
labeled by rail r ∈ {0, 1}, each with ℓ + 1 sites Ar,0 , . . . , Ar,ℓ and ℓ sites Br,0 , . . . , Br,ℓ−1 obeying
canonical anticommutation relations {ar,j , a†r′ ,j ′ } = δrr′ δjj ′ , {br,j , b†r′ ,j ′ } = δrr′ δjj ′ , with all other
anticommutators vanishing. The bare Hamiltonian is
Hℓ =


X 

ℓ−1
X

r=0,1

j=0

∆ N +
 r r




t1 a†r,j br,j + t2 a†r,j+1 br,j + h.c. ,


where 0 < t1 < t2 , ζ := t1 /t2 ∈ (0, 1), ∆r > t1 + t2 (ensuring all single-particle energies are
strictly positive), and δ := ∆1 − ∆0 > 0. The logical code is the one-particle, no-bulk subspace
Hlog := span{|0L ⟩, |1L ⟩},

†
|0L ⟩ := f0,0
|vac⟩,

7

†
|1L ⟩ := f0,1
|vac⟩.


Both codewords have total particle number N = N0 + N1 = 1 and odd total fermion parity
(−1)N = −1, so every density matrix on Hlog —including arbitrary coherence between |0L ⟩ and
|1L ⟩—commutes with total parity and is physically admissible under fermionic superselection.
Theorem 6.1 (Exact odd-SSH spectrum, sine eigenbasis, and uniform bulk gap). For every
membrane width ℓ ≥ 1, the (2ℓ + 1)-dimensional single-particle Hamiltonian on rail r has exact
orthonormal eigenenergies {∆r } ∪ {∆r ± sk : k = 1, . . . , ℓ}, where:
1. The exact zero-mode operator at energy ∆r is supported solely on the A-sublattice:
†
f0,r
=

ℓ
X

ψj a†r,j ,

ψj = Nℓ (−ζ)j ,

Nℓ2 =

j=0

1 − ζ2
.
1 − ζ 2ℓ+2

2. The bulk singular values sk > 0 (k = 1, . . . , ℓ) are given explicitly by
s2k = t21 + t22 + 2t1 t2 cos

kπ
kπ
= (t2 − t1 )2 + 4t1 t2 cos2
,
ℓ+1
2(ℓ + 1)

(6)

satisfying the width-uniform two-sided enclosure t2 − t1 < sk < t2 + t1 for all k ∈ {1, . . . , ℓ}
and all ℓ ≥ 1.
Proof. Shift the energy origin on rail r by ∆r . In the (A, B) block decomposition, the single0 M
particle hopping matrix is hch = M ⊤ 0ℓ , where Mℓ ∈ R(ℓ+1)×ℓ has (Mℓ )j,j = t1 and
ℓ

(Mℓ )j+1,j = t2 (0 ≤ j ≤ ℓ − 1). The kernel equation Mℓ⊤ ψ = 0 reads t1 ψj + t2 ψj+1 = 0
P
(0 ≤ j ≤ ℓ − 1), giving ψj = Nℓ (−ζ)j ; summing the finite geometric series (1 − ζ 2 ) ℓj=0 ζ 2j =
1 − ζ 2ℓ+2 fixes Nℓ2 .
For the bulk spectrum, direct multiplication gives the ℓ × ℓ symmetric tridiagonal Toeplitz
Gram matrix Gℓ := Mℓ⊤ Mℓ with diagonal entries (Gℓ )j,j = t21 + t22 and adjacent off-diagonal

(k)
entries (Gℓ )j,j±1 = t1 t2 . Define the ℓ vectors v (k) ∈ Rℓ (k = 1, . . . , ℓ) by vj := sin k(j+1)π
ℓ+1
(j = 0, . . . , ℓ − 1). Using the boundary values sin(0) = 0 and sin(kπ) = 0 together with the sumkπ
to-product identity sin(θj − α) + sin(θj + α) = 2 cos(α) sin(θj ) (with α = ℓ+1
), every component
(k)

satisfies (Gℓ v (k) )j = s2k vj with s2k as in (6). Since s21 > · · · > s2ℓ > (t2 −t1 )2 are ℓ strictly distinct
(k) , the 2ℓ chiral pairs √1 (u(k) , ±v (k) )
eigenvalues, {v (k) }ℓk=1 spans Rℓ . Putting u(k) := s−1
k Mℓ v
2
together with (ψ, 0) form a complete orthonormal eigenbasis of hch with eigenvalues {±sk } ∪ {0}.
kπ
Finally, since −1 < cos ℓ+1
< 1 for 1 ≤ k ≤ ℓ, (6) implies (t2 − t1 )2 < s2k < (t2 + t1 )2 .
Proposition 6.2 (Purely rational Sylvester principal-minor gap certificate). For every ℓ ≥ 1
and k ∈ {1, . . . , ℓ}, the k-th leading principal minor of Gℓ − (t2 − t1 )2 Iℓ equals
dk = det Gk − (t2 − t1 )2 Ik


= (k + 1) (t1 t2 )k > 0,

providing a purely rational (zero-trigonometry) Sylvester proof that Gℓ ≻ (t2 − t1 )2 Iℓ for every
ℓ ≥ 1.
Proof. Because (t21 + t22 ) − (t2 − t1 )2 = 2t1 t2 , the tridiagonal minors satisfy d0 = 1, d1 = 2t1 t2 ,
and dk = (2t1 t2 )dk−1 − (t1 t2 )2 dk−2 for k ≥ 2. Substituting dk = (k + 1)(t1 t2 )k satisfies both
base cases and 2k − (k − 1) = k + 1.
Corollary 6.3 (Exact dual-rail boundary transfer weights). The single-rail near (x = 0) and
far (x = ℓ) edge-mode weights are
wnear (ℓ) = ψ02 =

1 − ζ2
,
1 − ζ 2ℓ+2

wfar (ℓ) = ψℓ2 =

(1 − ζ 2 )ζ 2ℓ
,
1 − ζ 2ℓ+2

obeying 1 − ζ 2 ≤ wnear (ℓ) ≤ 1 and (1 − ζ 2 )ζ 2ℓ ≤ wfar (ℓ) ≤ ζ 2ℓ . Because a local inter-rail
transfer Sx = a†1,x a0,x has logical matrix element ψx ψx = wx (ℓ), its Davies transition weight is
vx (ℓ) := wx (ℓ)2 , obeying the exact width-uniform two-sided bounds
(1 − ζ 2 )2 ≤ vnear (ℓ) ≤ 1,

(1 − ζ 2 )2 ζ 4ℓ ≤ vfar (ℓ) ≤ ζ 4ℓ .
8

(7)


7

Number-Conserving Davies Reduction and Non-Resonance
Repair

At boundary site x ∈ {0, ℓ}, define the parity-even, number-conserving inter-rail transfer
Sx := a†1,x a0,x , satisfying [Sx , N0 + N1 ] = 0 and [Sx , (−1)N0 +N1 ] = 0, coupled to an independent
thermal bosonic reservoir via Vx = λ(Sx ⊗ Bx† + Sx† ⊗ Bx ) (or Hermitian (Sx + Sx† ) ⊗ Bx ). On
the code subspace, Plog Sx Plog = wx (ℓ)|1L ⟩⟨0L | and Plog Sx† Plog = wx (ℓ)|0L ⟩⟨1L |.
Theorem 7.1 (Non-resonant filtered Davies reduction to the logical code). Assume the bare
logical splitting δ = ∆1 − ∆0 > 0 obeys the uniform non-resonance spectral gap condition


2δ ∈
/ [t2 − t1 , t2 + t1 ]

for instance, 0 < 2δ < t2 − t1 or 2δ > t2 + t1 .

(8)

Define the width-uniform frequency separation margin
(

∆sep :=

(t2 − t1 ) − 2δ,

min t2 − t1 , 2δ − (t2 + t1 ) ,

0 < 2δ < t2 − t1 ,
2δ > t2 + t1 ,

which satisfies ∆sep > 0 independently of ℓ. Then every zero-mode-to-bulk Bohr frequency
ω ∈ {δ ± sk , −δ ± sk } of Sx and Sx† is separated from both retained logical Bohr frequencies
{+δ, −δ} by strictly more than ∆sep .
Consequently, choosing any spectral filter half-width 0 < δf < ∆sep /2 such that the bath
spectral density vanishes at all unwanted zero-to-bulk Bohr frequencies while remaining positive
at ±δ with KMS ratio γ+ /γ− = e−βδ (independent of chemical potential µ, since both codewords
carry N = 1), every retained Bohr eigenoperator A(ω) satisfies (I − Plog )A(ω)Plog = 0 and
(I − Plog )A(ω)† Plog = 0. Thus Hlog is an exact reducing subspace of the weak-coupling Davies
generator [4], on which a bath at site x induces the primitive logical dissipator


Dx (ρ) = vx (ℓ) γ+ D |1L ⟩⟨0L | (ρ) + γ− D |0L ⟩⟨1L | (ρ) ,
diagonal Lamb shift HLS,x ∝ vx (ℓ)σzlog , and classical population transition rates q0→1 = vx (ℓ)γ+ ,
q1→0 = vx (ℓ)γ− .
Proof. Acting on |0L ⟩ (energy ∆0 ), Sx produces |1L ⟩ (Bohr frequency +δ) and rail-1 bulk modes
|ϕ1,k,± ⟩ (Bohr frequencies δ ± sk ), while Sx† |0L ⟩ = 0. Acting on |1L ⟩ (energy ∆1 ), Sx† produces
|0L ⟩ (Bohr frequency −δ) and rail-0 bulk modes |ϕ0,k,± ⟩ (Bohr frequencies −δ ± sk ), while
Sx |1L ⟩ = 0. In v1 [7], only |δ − (δ ± sk )| = sk > t2 − t1 was checked; however, the cross-frequency
distance |(δ − sk ) − (−δ)| = |(−δ + sk ) − δ| = |sk − 2δ| can vanish if 2δ ∈ (t2 − t1 , t2 + t1 )!
Under (8), Theorem 6.1 gives t2 − t1 < sk < t2 + t1 , whence all eight distances between {±δ ± sk }
and {±δ} strictly exceed ∆sep > 0 uniformly in ℓ. Bulk-to-bulk terms annihilate the no-bulk
code Hlog . Hence at ω = ±δ, A(+δ)Plog = wx (ℓ)|1L ⟩⟨0L | and A(−δ)Plog = wx (ℓ)|0L ⟩⟨1L | leave
Hlog invariant, yielding squared modulus wx (ℓ)2 = vx (ℓ) in the Davies rates.
Remark 7.2 (Order of limits). Fix t1 , t2 , ∆0 , ∆1 obeying (8), bath spectra, and a finite ℓ ≥ 1.
The Davies limit λ → 0 with rescaled time t/λ2 is taken at fixed ℓ; we do not claim uniform-in-ℓ
pre-limit weak-coupling convergence or interchange ℓ → ∞ with λ → 0.
Proposition 7.3 (Exact global Duhamel bound for imperfect spectral filters). Suppose imperfect
P
filtering adds a GKLS tail Etail = j γj D[Lj ] (γj ≥ 0) to an ideal Davies generator Lideal , with
P
total tail strength νtail := j γj ∥Lj ∥2∞ . Then for all t ≥ 0 (with no O((νtail t)2 ) remainder),
et(Lideal +Etail ) − etLideal 1→1 ≤ min 2, 2νtail t .


9

(9)


Proof. For every trace-class operator X, ∥D[Lj ](X)∥1
†
1
2
2 ∥XLj Lj ∥1 ≤ 2∥Lj ∥∞ ∥X∥1 , so ∥Etail ∥1→1 ≤ 2νtail .

≤ ∥Lj XL†j ∥1 + 12 ∥L†j Lj X∥1 +

Because both esLideal and e(t−s)(Lideal +Etail )
are completely positive trace-preserving
(hence trace-norm contractions of norm 1), Duhamel’s
R t (t−s)(L
t(L
+E
)
tL
sLideal ds yields norm at most
ideal
tail
ideal
ideal +Etail ) E
identity
e
− e
= 0e
tail e
Rt
0 1 · 2νtail · 1 ds = 2νtail t; the cap 2 is the triangle inequality for two CPTP maps. Note
that KMS-symmetric logical perturbations ϵℓ R add ϵℓ CR linearly by Theorem 5.1, whereas
bulk-leaking tails require faithful bulk regularization before bounding entropy production via
|σtail (ρ)| ≤ 2νtail ∥ ln ρ − ln γ∥∞ .

8

End-to-End Classical SSH Maintenance-Horizon Theorem

Combine far and near baths at identical temperature (and chemical potential, if present) with
nonnegative strengths ηfar , ηnear ≥ 0. By Theorem 7.1, the logical population generator factorizes
as Qℓ = sℓ Q0 , where sℓ := ηfar vfar (ℓ) + ηnear vnear (ℓ) and Q0 has rates (γ+ , γ− ). For target
p
2
√
population α = ⟨1L |ρ|1L ⟩ ∈ (0, 1), define c(α) :=
(1 − α)γ+ − αγ− .
Theorem 8.1 (Microscopic geometry-to-holding-cost equality). For the non-resonant filtered
fixed-parity dual-rail SSH code, the minimum continuous KL holding cost for logical populations
(1 − α, α) is Cℓ (α) = sℓ c(α), uniquely attained by the explicit Doob controller
p∗0→1 = sℓ

r

α γ + γ−
,
1−α

s

p∗1→0 = sℓ

(1 − α) γ+ γ−
,
α

and obeys the exact width-uniform two-sided bounds
c(α) ηnear (1 − ζ 2 )2 + ηfar (1 − ζ 2 )2 ζ 4ℓ ≤ Cℓ (α) ≤ c(α) ηnear + ηfar ζ 4ℓ .


(10)

Proof. Immediate from Theorems 4.1, 5.1, 7.1, and Corollary 6.3.
Consequently, when ηnear = 0 the optimal holding cost exhibits matching upper and lower
exponential decay Θ(ζ 4ℓ ); when ηnear > 0 and c(α) > 0 it hits a rigorous positive horizon
Cℓ (α) ≥ ηnear (1 − ζ 2 )2 c(α) > 0 for all ℓ ≥ 1 (Figure 2(a)).

9

Quantum Rapid-Replacement Equality and Universal Factorof-4 Separation

Fix a faithful quantum target ρ, system Hamiltonian H, and uncontrolled thermal semigroup
Tt = etL with Gibbs state γ = e−βH /Z. Write Fi (ω) = Tr(Hi ω) − kB T S(ω) and excess free
energy Fiex (ω) = Fi (ω) − Fi (γi ) = kB T D(ω∥γi ). We adopt five operational axioms for a period-τ
resource-cell protocol:
1. Fresh product inputs: each cycle starts from ρτ ⊗ γB ⊗j ωj with uncorrelated fresh bath and
resource cells.
P

2. Energy-conserving unitary: evolution is a unitary U commuting with HS + HB + j HRj
(and total particle number when µ ̸= 0), followed by tracing out bath and outgoing cells.
3. Exact endpoint restoration: TrBR (Ωf ) = ρ.
4. Scalar resource ledger: cycle cost is ∆FR :=
final correlations are uncredited waste.

P

j [F (ωj ) − F (Ωf,Rj )]; bath athermality and

5. Asymptotic power: Pτ = lim supN →∞ AN /(N τ ), with optimum Pτ∗ (ρ, L) = inf Pτ .

10


Nonstationary coherent cells are explicitly permitted; their time-translation asymmetry is
consumed alongside free energy, so optimality is relative to this declared scalar ledger rather
than work-only control [17].
Lemma 9.1 (Multipartite free-energy ledger). For Γtot = γS ⊗ γB ⊗j γRj and any final state
Ωf = U (ρτ ⊗ γB ⊗j ωj )U † obeying the axioms above,
X

F (ωj ) − F (Ωf,Rj ) = FS (ρ) − FS (ρτ ) + FBex (Ωf,B ) + kB T Itot (Ωf ) ≥ FS (ρ) − FS (ρτ ),


j

where Itot (Ωf ) =

ex
i S(Ωf,i ) − S(Ωf ) ≥ 0 and FB (Ωf,B ) = kB T D(Ωf,B ∥γB ) ≥ 0.

P

Proof. Expanding D(Ωf ∥Γtot ) = i D(Ωf,i ∥γi ) + Itot (Ωf ), noting that U commutes with Γtot
P
so D(Ωf ∥Γtot ) = D(ρτ ∥γS ) + j D(ωj ∥γRj ), and multiplying by kB T gives the exact identity;
nonnegativity of D and Itot yields the inequality.
P

Theorem 9.2 (Fixed-period SWAP saturation and graded fermionic parity). Allowing a fresh
cell with HW = H prepared in ρ and system–cell SWAP gives the exact fixed-period optimum
Pτ∗ (ρ, L) =


F (ρ) − F (Tτ ρ)
kB T 
=
D(ρ∥γ) − D(Tτ ρ∥γ) .
τ
τ

For the dual-rail fermionic code Hlog , the canonical graded second-quantized mode permutation
SWAPgr is an even, number-conserving fermionic unitary; on Hlog ⊗ Hlog , every basis pair
†
†
|aL ⟩S |bL ⟩W = fa,S
fb,W
|vac⟩ (a, b ∈ {0, 1}) has NS = NW = 1, so SWAPgr differs from ordinary
tensor-factor SWAP solely by the constant global sign (−1)1·1 = −1 with zero relative phase.
Proof. Lemma 9.1 gives the lower bound; swapping with a fresh copy in ρ commutes with
HS + HW (since HW = HS ), leaves FBex = 0 and Itot = 0, restores ρ exactly, and shifts the
†
†
cell from ρ to ρτ , attaining [F (ρ) − F (ρτ )]/τ . For graded fermionic modes, fa,S
fb,W
|vac⟩ 7→
†
†
†
†
fa,W
fb,S
|vac⟩ = −fb,S
fa,W
|vac⟩ for all a, b ∈ {0, 1}.

Corollary 9.3 (Exact rapid-maintenance equality). Taking the fixed-period optimum before the
rapid-control limit yields
∗
Pfast
(ρ, L) := lim Pτ∗ (ρ, L) = kB T σL (ρ),
τ ↓0

σL (ρ) := −

d
D(etL ρ∥γ)
≥ 0.
dt
t=0

Theorem 9.4 (Closed-form coherent qubit entropy production and quantum SSH horizon).
bare +
On the non-resonant filtered dual-rail code Hlog with Schrödinger generator Gℓ (ρ) = −i[Hlog
sℓ HLS , ρ] + sℓ D0 (ρ) (Theorem 7.1), let ρ = 12 (I + rx σx + ry σy + rz σz ) be any faithful coherent
q

2 ∈ (0, 1), r =
logical state (r = rz2 + r⊥
⊥
peq := γ+ /Γtot , req := 2peq − 1. Then

q

rx2 + ry2 , rz = 2p − 1), and let Γtot := γ+ + γ− ,

"

Γtot
rz 1 + r
1 + req
σD0 (ρ) =
(rz − req )
ln
− ln
2
r
1−r
1 − req

!

#

r2
1+r
+ ⊥ ln
,
2r 1 − r

(11)

∗ (ρ, G ) = k T s σ (ρ), with two-sided bounds
and the rapid-maintenance power obeys Pfast
B
ℓ
ℓ D0
∗
kB T σD0 (ρ) ηnear (1 − ζ 2 )2 + ηfar (1 − ζ 2 )2 ζ 4ℓ ≤ Pfast
(ρ, Gℓ ) ≤ kB T σD0 (ρ) ηnear + ηfar ζ 4ℓ .


bare and H
Proof. Because both Hlog
LS are diagonal in the logical eigenbasis, they commute with

1
γlog = 2 (I + req σz ). By trace cyclicity and [ρ, ln ρ] = 0, − Tr −i[K, ρ](ln ρ − ln γlog ) = 0 for
any K commuting with γlog , so σGℓ (ρ) = sℓ σD0 (ρ) [13]. Writing D0 (ρ) = − Γtot
2 [(rz − req )σz +
1+req
1
11
1+r
1
r · ⃗σ ) − 2 ln 1−req σz , using Tr(σa σb ) = 2δab
2 (rx σx + ry σy )] and ln ρ − ln γlog = c0 I + 2 r ln 1−r (⃗
yields (11). Corollary 9.3 and Corollary 6.3 conclude the proof.

11


Table 2: Certified zero-float outward-safe rational enclosures for the universal factor-of-4
separation ratio σD0 (diag(p, 1 − p))/c(p) at γ+ = 2/5, γ− = 6/5 (peq = 1/4, Suite 5 of
src/exact_verify.py).
Population p

Continuous Doob c(p)

Rapid replacement σD0

Ratio σD0 /c(p)

1/10
1/5
6/25
13/50
1/2
13/20
4/5
9/10

[0.064307, 0.064308]
[0.005743, 0.005744]
[0.000216, 0.000217]
[0.000210, 0.000211]
[0.107179, 0.107180]
[0.259091, 0.259092]
[0.485743, 0.485744]
[0.704307, 0.704308]

[0.263666, 0.263667]
[0.023014, 0.023015]
[0.000865, 0.000866]
[0.000842, 0.000843]
[0.439444, 0.439445]
[1.099296, 1.099297]
[2.186717, 2.186718]
[3.427670, 3.427671]

[4.100076, 4.100077]
[4.006894, 4.006895]
[4.000243, 4.000244]
[4.000230, 4.000231]
[4.100076, 4.100077]
[4.242890, 4.242891]
[4.501793, 4.501794]
[4.866722, 4.866723]

For the coherent benchmark γ+ = 2/5, γ− = 6/5 (peq = 1/4) with target state
!

ρ=

13/20
9/50 + (7/100)i
,
9/50 − (7/100)i
7/20

r2 =

299
,
1250

exact rational enclosures certify σD0 (ρ) ∈ [1.253578, 1.253579], exceeding its dephased diagonal
counterpart σD0 (diag(13/20, 7/20)) ∈ [1.099296, 1.099297] by the exact coherence surcharge
≈ 0.154282.
Theorem 9.5 (Universal factor-of-4 separation between rapid replacement and continuous
Doob holding). For every diagonal faithful logical state ρdiag = diag(p, 1 − p) (p ∈ (0, 1)) on the
√
√
dual-rail SSH code, σD0 (ρdiag ) = (x − y) ln(x/y) and c(p) = ( x − y)2 with x = γ− p > 0 and
y = γ+ (1 − p) > 0. Moreover, for all x, y > 0,
(x − y) ln

√
x
√ 2
≥ 4 x− y ,
y

(12)

with equality if and only if x = y. Consequently,
∗
Pfast
(ρdiag , Gℓ ) ≥ 4 kB T Cℓ (p)

∀p ∈ (0, 1), ∀ℓ ≥ 1,

∗ /(k T C ) approaches the sharp universal floor 4 as p → p
and the ratio Pfast
eq while diverging
B
ℓ
logarithmically as p → 0+ or p → 1− .
p(1−p )

Proof. Setting r⊥ = 0 in (11) yields σD0 (ρdiag ) = Γtot (p − peq ) ln (1−p)peqeq = (x − y) ln(x/y).
p

For (12), by symmetry in (x, y) assume x ≥ y > 0 and set t := x/y ≥ 1. Then (x−y) ln(x/y) =
√
√
2y(t2 − 1) ln t and 4( x − y)2 = 4y(t − 1)2 . Since g(t) := (t + 1) ln t − 2(t − 1) satisfies g(1) = 0,
g ′ (t) = ln t + 1t − 1 with g ′ (1) = 0, and g ′′ (t) = t−1
> 0 for all t > 1, we have g(t) > 0 for all
t2
t > 1, i.e., (t + 1) ln t ≥ 2(t − 1) with equality if and only if t = 1. Multiplying by 2y(t − 1) ≥ 0
ln t
gives 2y(t2 − 1) ln t ≥ 4y(t − 1)2 , proving (12). As t → 1, 2(t+1)
→ 4.
t−1
Table 2 and Figure 2(b) display exact zero-float rational enclosures confirming Theorem 9.5
across eight logical populations.

10

Formal Verification, Exact Boundary Table, and Open Frontiers

To make every claim independently auditable without floating-point drift or external proof-library
lock-in, the companion MIT repository
12


(a) Dual-rail SSH scaling (³ = 18=25, vx = wx2 ) (b) Factor-of-4 paradigm separation (° + = 0:4; ° ¡ = 1:2)
9

¤ =(k TC )
Power ratio Pfast
B
`

Attenuation factor s` = C` =c(®)

100
10−2
10−4
10−6

Isolation (´far = 1; ´near = 0)
Two-sided £(³ 4` ) envelope
Persistent near (´far = 0:77; ´near = 0:23)
Rigorous floor 0:23(1 ¡ ³ 2 )2 ¼ 0:0533

10−8
10−10

2

4

6

8

10

12

Dual-rail SSH membrane width `

¾D0 (diag(p; 1 ¡ p))=c(p)

Universal lower bound = 4
Thermal equilibrium peq = 1=4
Certified rational points

8
7
6
5
4

14

0.0

0.2

0.4

0.6

­

0.8 ®

Logical rail population p = 1L j½j1L

1.0

Figure 2: (a) Dual-rail odd SSH attenuation factor sℓ = Cℓ /c(α) at ζ = 18/25 = 0.72 (vx = wx2 ):
pure far coupling (ηfar = 1, ηnear = 0) tracks the exact Θ(ζ 4ℓ ) envelope, while a persistent
near channel (ηfar = 0.77, ηnear = 0.23) saturates above the rigorous floor 0.23(1 − ζ 2 )2 =
2083823/39062500 ≈ 0.05335. (b) Universal factor-of-4 paradigm separation σD0 (diag(p, 1 −
p))/c(p) ≥ 4 (Theorem 9.5) for γ+ = 0.4, γ− = 1.2, approaching 4 at peq = 1/4.
https://github.com/lluiseriksson/maintenance-not-restoration-ssh-v2

provides two complementary verification layers built cleanly in continuous integration:
1. Standalone zero-Mathlib Lean 4.36.0 formalization: modules lean/MaintenanceNotRestoration.lean and lean/AuditAxioms.lean contain 36 audited theorems importing only
Init.Grind.Ring and Init.Grind.Ordered, compiled with lean -DwarningAsError=true,
zero sorry, zero warnings, and zero native_decide. Four theorems depend on zero axioms;
one depends solely on [propext]; all remaining theorems lie strictly within [propext,
Classical.choice, Quot.sound].
2. AST zero-float exact Python/SymPy suite: src/ast_zero_float_audit.py,
src/exact_verify.py, and tests/test_maintenance_exact.py strictly enforce zero
float/complex literals, zero float/evalf/N calls, and zero floating-point math imports across
all verification files, running 5 exact symbolic/rational suites and 8/8 pytest -W error
tests.
Reproducibility commands. From the repository root:
cd lean
lean -DwarningAsError=true -o MaintenanceNotRestoration.olean \
MaintenanceNotRestoration.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
cd ..
python src/ast_zero_float_audit.py && python src/exact_verify.py
pytest -W error -v

Honest scope and open frontiers. The following remain explicitly open and are not claimed
here: (1) autonomous continuous-time coherent maintenance using only stationary batteries and
ordinary mechanical work without preloaded coherent target cells; (2) uniform-in-ℓ error bounds
for the pre-limit microscopic weak-coupling Davies approximation; (3) conversion of trajectoryKL rates into hardware work outside the stochastic-control realization; and (4) volume-uniform
holding-cost lower bounds for genuinely interacting many-body quantum target families.
13


Table 3: Explicit formalization-boundary table separating Lean 4.36.0 machine-checked proofs,
zero-float SymPy/rational checks, and analytic/physical prose bridges.
Result / Layer

Machine-checked
Lean 4.36.0

in

Zero-float Python/SymPy

Analytic / Prose Bridge

Endpoint no-go &
bounded latency
(Sec. 2–3)

5 theorems: zero-power degeneracy, battery vanishing, fixedperiod bound, convex secant
antitone, boundary minimum

Symbolic
dD/dt,
d2 D/dt2 > 0; exact
rational Table 1 enclosures

Real calculus chain rule
linking d2 D/dt2 > 0 to
ordered-field convexity

Reversible KL holding & subadditivity
(Sec. 4)

10 theorems: Doob balance, potential cancellation, Dirichlet
identity, Pythagorean identity,
optimality, uniqueness, zerocost, log-sum subadditivity

Exact rational verification
(n = 2..6) + symbolic 3state cycle perturbation

Instantiation of LogModel
by real ln and Gibbs inequality

Additivity, defect
&
cancellation
(Sec. 5)

6 theorems:
common-ref
DB, exact additivity, scaling
bounds,
Cauchy–Schwarz
defect (= 0 ⇐⇒ us = vr),
locus a∗ , witness 38/125

Symbolic defect identity;
exact a∗ = 38/125, flux
1239/1250, CR bracket

Square-root existence on
R≥0

Dual-rail
SSH
& non-resonance
(Sec. 6–8)

9 theorems: zero-mode recurrence, geometric norm, wx and
vx = wx2 bounds, bulk gap,
low/high non-resonance separation, SSH holding bounds

Exact (2ℓ + 1) zero mode
(ℓ ≤ 20), Sylvester minors,
algebraic sine basis (ℓ ≤ 8),
JW CAR/parity

Davies
weak-coupling
limit λ → 0 [4]; Duhamel
integral (9)

Quantum ledger &
factor-of-4 (Sec. 9)

6 theorems:
multipartite
ledger, SWAP saturation,
dual-rail N = 1 parity &
(−1)1·1 sign, factor-of-4 separation, Duhamel monotonicity,
benchmark certs

Symbolic
Bloch
formula (11), zero commutator, coherent σD0 , Table 2

Quantum relative-entropy
invariance; g ′′ (t) = (t −
1)/t2 > 0 giving (t +
1) ln t ≥ 2(t − 1)

A

Verbatim Inventory of the 36 Audited Lean 4.36.0 Theorems

Every theorem below is audited by lean/AuditAxioms.lean under -DwarningAsError=true
in namespace MaintenanceNotRestoration (zero sorryAx, zero Lean.ofReduceBool, zero
Lean.trustCompiler).

References
[1] Eric A. Carlen and Jan Maas. Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance. Journal of Functional Analysis, 273:1810–1869, 2017.
[2] Federico Carollo, Juan P. Garrahan, Igor Lesanovsky, and Carlos Pérez-Espigares. Making
rare events typical in Markovian open quantum systems. Physical Review A, 98:010103(R),
2018.
[3] Stefano Cusumano and Gabriele De Chiara. Structured quantum collision models: generating
coherence with thermal resources. New Journal of Physics, 26:023001, 2024.
[4] E. B. Davies. Markovian master equations. Communications in Mathematical Physics,
39:91–110, 1974.
[5] Lluis Eriksson. The conditional maintenance work theorem: Operational power
lower bounds from energy pinching and a split-inclusion blueprint for type III
AQFT.
AIRR.SCIENCE Record ARR-2025-76C3S3SSMP8HJ8NF, https://airr.
science/papers/ARR-2025-76C3S3SSMP8HJ8NF/, 2025.
14


Axiom Class

Audited Theorem Identifiers (MaintenanceNotRestoration.*)

Zero axioms (4)

two_state_cancellation_witness_38_125, swap_saturation_equality,
fermionic_dual_rail_parity_and_swap_sign,
ssh_benchmark_rational_certificates.

[propext] (1)

doob_stationarity.

Standard 3 axioms (31)

endpoint_zero_power_degeneracy, fixed_period_power_lower_bound,
convex_secant_drop_antitone, bounded_latency_horizon_min,
finite_battery_power_vanishes, doob_detailed_balance,
stationary_potential_cancellation, reversible_dirichlet_identity,
reversible_pythagorean_identity, reversible_doob_optimality,
reversible_doob_uniqueness, reversible_zero_cost_iff_constant,
edgeKL_subadditive, universal_kl_subadditivity,
common_reference_detailed_balance, common_reference_exact_additivity,
bidirectional_membrane_scaling, two_state_additivity_defect_criterion,
two_state_cancellation_locus, ssh_zero_mode_recurrence,
ssh_geometric_sum_identity, ssh_zero_mode_normalized,
ssh_near_far_weight_bounds, ssh_dual_rail_davies_bounds,
ssh_tridiagonal_bulk_gap_bounds, ssh_nonresonance_bohr_separation_low,
ssh_nonresonance_bohr_separation_high, ssh_dual_rail_holding_cost_bounds,
multipartite_ledger_identity, universal_factor_four_separation,
duhamel_global_envelope_monotonicity.

[6] Lluis Eriksson. Finite-dimensional Davies interface lemmas and TFIM witness tests for
separation-dependent decoherence rate envelopes. AIRR.SCIENCE Record ARR-202679JR2RMHHP93RVAD, https://airr.science/papers/ARR-2026-79JR2RMHHP93RVAD/,
2026.
[7] Lluis Eriksson. Maintenance is not restoration: Endpoint no-go theorems, exact SSH resource
horizons, and quantum rapid-replacement equality (v1). AIRR.SCIENCE Record ARR-202677MR0BB1E487CAYR, https://airr.science/papers/ARR-2026-77MR0BB1E487CAYR/,
2026.
[8] Lluis Eriksson. Operational hierarchy of coherence-maintenance power, rate inheritance,
and zero-frequency floors in open quantum systems. AIRR.SCIENCE Record ARR-2025199995HEM58RZAPN, https://airr.science/papers/ARR-2025-199995HEM58RZAPN/,
2026.
[9] J. Fuchs, S. Goldt, and U. Seifert. Stochastic thermodynamics of resetting. EPL (Europhysics
Letters), 113:60009, 2016.
[10] Jordan M. Horowitz and Kurt Jacobs. Energy cost of controlling mesoscopic quantum
systems. Physical Review Letters, 115:130501, 2015.
[11] Jordan M. Horowitz, Kevin Zhou, and Jeremy L. England. Minimum energetic cost to
maintain a target nonequilibrium state. Physical Review E, 95:042102, 2017.
[12] Dmitri S. Pavlichin, Yihui Quek, and Tsachy Weissman. Minimum power to maintain a
nonequilibrium distribution of a Markov chain. arXiv preprint arXiv:1907.01582, 2019.
[13] Herbert Spohn. Entropy production for quantum dynamical semigroups. Journal of
Mathematical Physics, 19:1227–1230, 1978.
[14] W. P. Su, J. R. Schrieffer, and A. J. Heeger. Solitons in polyacetylene. Physical Review
Letters, 42:1698–1701, 1979.
[15] Szilárd Szalay, Zoltán Zimborás, Mihály Máté, Gergely Barcza, Christian Schilling, and
Örs Legeza. Fermionic systems for quantum information people. Journal of Physics A:
Mathematical and Theoretical, 54:393001, 2021.
15


[16] Emanuel Todorov. Linearly-solvable Markov decision problems. In Advances in Neural
Information Processing Systems, volume 19, pages 1369–1376, 2007.
[17] Gabriel Vacanti, Cyril Elouard, and Alexia Auffèves. The work cost of keeping states with
coherences out of thermal equilibrium. arXiv preprint arXiv:1503.01974, 2015.
[18] N. T. Vidal, M. L. Bera, A. Riera, M. Lewenstein, and M. N. Bera. Quantum operations in
an information theory for fermions. Physical Review A, 104:032411, 2021.
[19] M. Zaimi, C. Boudreault, N. Baspin, P. Delplace, H. Eleuch, M. Hilke, and R. MacKenzie.
Detecting topological edge states with the dynamics of a qubit. Physics Letters A, 388:127035,
2021.

16
