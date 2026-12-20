# Non-Commutative Quantum Allostery and Ultrasensitive Biosensing: Breaking the Classical Matrix-Tree Hill Ceiling via Coherent Zeno Transitions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-03G9K9YB7G9F1APW/](https://airr.science/papers/ARR-2026-03G9K9YB7G9F1APW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-03G9K9YB7G9F1APW/ARR-2026-03G9K9YB7G9F1APW-v1.pdf](https://airr.science/papers/ARR-2026-03G9K9YB7G9F1APW/ARR-2026-03G9K9YB7G9F1APW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-03G9K9YB7G9F1APW` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Non-commutative quantum biology, Quantum biology, Biophysics, Mathematical physics
- **Keywords:** Non-commutative quantum biology, Quantum allostery, Hill coefficient, Matrix-Tree theorem, Quantum Zeno effect, Dephasing-assisted ultrasensitivity, GKSL master equation, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202603g9k9yb7g9f1apw.v1](https://n2t.net/ark:/77985/a1arr202603g9k9yb7g9f1apw.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Allostery and Ultrasensitive Biosensing: Breaking the Classical Matrix-Tree Hill Ceiling via Coherent Zeno Transitions. AIRR.SCIENCE, ARR-2026-03G9K9YB7G9F1APW (v1). https://airr.science/papers/ARR-2026-03G9K9YB7G9F1APW/

```bibtex
@article{arr_2026_03g9k9yb7g9f1apw,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Allostery and Ultrasensitive Biosensing: Breaking the Classical Matrix-Tree Hill Ceiling via Coherent Zeno Transitions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-03G9K9YB7G9F1APW (v1)},
  url     = {https://airr.science/papers/ARR-2026-03G9K9YB7G9F1APW/},
}
```

## Abstract

In classical equilibrium and nonequilibrium Markov allostery with M_c ligand-dependent binding transitions, the Matrix-Tree theorem enforces |n_H| <= M_c on every state occupancy; in particular, any single-site receptor (M_c = 1) is monotonic in ligand concentration c and bounded by |n_H| <= 1 regardless of ATP dissipation. Conversely, at thermal equilibrium, Bogoliubov-Kubo-Mori (BKM) covariance proves that non-commuting quantum conformational tunneling strictly suppresses ultrasensitivity below classical ceilings (exact N=1 law tanh(beta*Delta)/(beta*Delta) < 1). We prove that combining nonequilibrium GKSL dissipation with coherent conformational tunneling shatters both barriers via Quantum Zeno Allostery: (1) on a 3-state M_c=1 GKSL receptor, bound occupancy strictly violates n_H(p_1) > 1 for all cooperativity R > 0 with exact AM-GM global maximum n_H^max(p_1; R) = 1 + R/(sqrt(1+R)+sqrt(1+2R))^2 -> 4 - 2*sqrt(2) (matching midpoint slope n_{H,1/2}(p_1)), while conformer occupancy reaches |n_H(p_2)| -> 2 and normalized midpoint ceiling 3 - sqrt(3); (2) coupling coherently to K conformers under uniform site dephasing yields exact bright-dark reduction (K_eff, R_eff) with Ramanujan ceiling 2*sqrt(K+1)/(sqrt(K+1)+1) -> 2 and a dephasing-enhanced Goldilocks peak centered at gamma_phi*(K) = sqrt(2*(K-1))*Omega; (3) adding catalytic reset breaks M_c=1 monotonicity above the exact threshold R_notch(alpha) = (-1+sqrt(1+4*alpha^2))/(2*alpha) (inverse golden ratio at alpha=1) with up to 100%-contrast notch/band-pass filtering destroyed at exact critical dephasing gamma_phi^crit; and (4) sequential N-site chains (M_c=N) break the classical Matrix-Tree ceiling N on both conformer (|n_H| -> N+1) and fully bound (n_H(p_N) > N) occupancies for all N >= 1. Backed by 36 zero-import Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-audited zero-float exact-Q SHA-256 certificates, and 86 full-density-matrix GKSL tests. Founder-authored under AIRR-FOUNDER-1.0; physical scope is explicitly delimited to idealized Markovian GKSL motifs and engineered quantum-biosensing regimes.

## Full Text

AIRR.SCIENCE · ARR-2026-03G9K9YB7G9F1APW v1 [Non-commutative qua...] 13 Dec 2026

Non-Commutative Quantum Allostery and
Ultrasensitive Biosensing:
Breaking the Classical Matrix-Tree Hill Ceiling via
Coherent Zeno Transitions
Lluis Eriksson
Independent Research, Non-Commutative Quantum Biology Program (airr.science)

December 7, 2026

Abstract
In classical equilibrium and nonequilibrium Markov allostery with Mc ligand-dependent
binding transitions, the Matrix-Tree theorem imposes an unbreakable structural bound |nH | ≤
Mc on the log-odds Hill coefficient of every state occupancy. In particular, any singlesite receptor (Mc = 1) is strictly monotonic in ligand concentration c and obeys |nH | ≤ 1
regardless of ATP dissipation. Conversely, at thermal equilibrium, Bogoliubov–Kubo–Mori
(BKM) covariance implies that non-commuting quantum conformational tunneling strictly
suppresses ultrasensitivity below the classical ceiling (neq
H,1/2 < N ; exact single-site law
tanh(β∆)/(β∆) < 1).
Here we prove that combining nonequilibrium Lindbladian (GKSL) dissipation with coherent
conformational tunneling shatters both classical and equilibrium-quantum ceilings through
Quantum Zeno Allostery:
1. Single-site Mc = 1 ceiling breaking (Theorem 2): On a minimal 3-state GKSL receptor, the bound occupancy strictly violates nH (p1 ) > 1 for all cooperativity
R
√
√ > 0, achievmax
ing the
exact
AM–GM
global
maximum
n
(p
;
R)
=
1
+
R/(
1
+
R
+
1 + 2R)2 →
1
H
√
4 − 2 2 ≈ 1.17157 (identical to the midpoint Hill slope nH,1/2 (p1 )), while the conformer
√
occupancy reaches |nH (p2 )| → 2 and normalized midpoint ceiling 3 − 3 ≈ 1.26795.
2. All-K Ramanujan ceiling and dephasing-enhanced Goldilocks peak (Theorem 3): Coupling coherently to K conformers under uniform√site dephasing
√ γϕ yields an
exact bright–dark reduction (Keff (γϕ ), Reff (γϕ )) with ceiling 2 K +√1/( K + 1 + 1) → 2.
At γϕ = 0, K − 1 dark states decouple and lock nmax
≤ 4 − 2 2; finite dephasing
H
activates the dark manifold to create an exact Goldilocks peak centered at γϕ∗ (K) =
p
2(K − 1) Ω(1 + O(γrel /Ω)) before large-γϕ Zeno damping restores nH → 1+ .
3. Single-site Mc = 1 Quantum Zeno notch and band-pass filter (Theorem 4):
Adding a catalytic reset
√ breaks classical Mc = 1 monotonicity above
√ the exact threshold
Rnotch (α) = (−1 + 1 + 4α2 )/(2α) (the inverse golden ratio ( 5 − 1)/2 at α = 1),
generating up to 100%-contrast concentration notch/band-pass filtering destroyed at
exact critical dephasing γϕcrit .
4. All-N multi-site breaking (Theorem 5): A sequential N -site chain (Mc = N )
breaks the classical Matrix-Tree ceiling nH ≤ N on both the conformer occupancy
(|nH (pconf )| → N + 1) and the fully bound occupancy (nmax
H (pN ) > N ) for every N ≥ 1.
Every algebraic identity and witness is machine-checked via a triple-layer stack: 36 constructive
zero-import Lean 4.36.0 theorems (0 sorry, BAD_AXIOMS=[]), 16 AST-audited zero-float exactQ SHA-256 certificates, and 86 adversarial full-density-matrix GKSL tests. We explicitly
delimit physical scope to idealized Markovian GKSL motifs and engineered quantum-biosensing
regimes rather than claiming room-temperature coherence in native proteins.

1


Contents
1 Introduction and Scientific Positioning

2

2 Preliminaries and Definitions

3

3 Theorem 1: Classical Matrix-Tree Ceiling and Equilibrium Quantum BKM
Suppression
4
4 Theorem 2: Single-Site (Mc = 1) Quantum Zeno Allostery

5

5 Theorem 3: All-K Ramanujan Ceiling and Dephasing-Enhanced Goldilocks
Ultrasensitivity
7
6 Theorem 4: Single-Site (Mc = 1) Quantum Zeno Notch and Band-Pass Filter

9

7 Theorem 5: All-N Multi-Site (Mc = N ) Quantum Zeno Allostery

11

8 Theorem 6: Dephasing Fragility and Restoration of Classical Limits

12

9 Triple-Layer Formal and Adversarial Verification

13

10 Discussion, Scope Boundaries, and Open Problems

14

A Explicit Generators, Lean Theorem Inventory, and Exact-Q Certificates
A.1 Explicit Reduced Steady-State Matrix for Model 1A and Model 2 . . . . . . . . . .
A.2 Inventory of All 36 Constructive Lean 4.36.0 Theorems (BAD_AXIOMS=[]) . . . . .
A.3 Inventory of All 16 Exact-Q SHA-256 Certificates (verify_zero_float.py) . . . .

15
15
15
15

1

Introduction and Scientific Positioning

Ultrasensitive switch-like responses to small changes in ligand concentration c > 0 lie at the
heart of biochemical signaling, oxygen transport, enzymatic regulation, and synthetic biosensing.
Since Hill’s empirical cooperative binding curve [1], Adair’s sequential binding polynomial [2], and
the landmark conformational models of Monod–Wyman–Changeux (MWC) [3] and Koshland–
Némethy–Filmer (KNF) [4], classical biophysics has sought sharp universal ceilings connecting
molecular architecture to maximal response sharpness.
At thermodynamic equilibrium, an N -site receptor cannot exceed a Hill coefficient of N
(the equilibrium Hopfield barrier [5, 6]). Far from equilibrium, free-energy dissipation (e.g. ATP
hydrolysis) allows multi-edge networks to surpass equilibrium bounds [5,7,8]; however, the classical
Matrix-Tree theorem [9, 10] still imposes a rigid topological bound governed by the number Mc of
ligand-dependent binding transitions: every steady-state occupancy pi (c) is a ratio of nonnegative
polynomials of degree at most Mc in c. Consequently, for any classical Markov receptor with
Mc = 1 ligand-dependent transition—no matter how many conformational states or how much
chemical free energy is dissipated—every steady-state occupancy is a linear-fractional function of
c, strictly monotonic in c, and universally bounded by |nH (pi ; c)| ≤ 1.
A natural question arises within the emerging program of Non-Commutative Quantum Biology—following our studies of non-commutative evolutionary dynamics [11], quantum kinetic
proofreading [12], and quantum chemical reaction network theory (Q-CRNT) [13]: can coherent non-commuting conformational dynamics in an open quantum receptor break the classical
Matrix-Tree Hill ceiling |nH | ≤ Mc , and even break classical monotonicity at Mc = 1?
One might naively expect quantum tunneling to help already at thermal equilibrium. We
prove the exact opposite first (Theorem 1): in any Gibbs state ρβ (µ) = e−β(H0 −µN̂ ) /Z, the exact
Bogoliubov–Kubo–Mori (BKM) covariance [14] is strictly smaller than the classical variance
2


whenever [H0 , N̂ ] ̸= 0, so equilibrium quantum coherence strictly suppresses ultrasensitivity. Thus,
breaking the classical ceiling requires the synergy of both non-commuting Hamiltonian coherence and nonequilibrium open-system dissipation modeled by a Gorini–Kossakowski–Sudarshan–
Lindblad (GKSL) master equation [15, 16].
√
In such a driven GKSL receptor, ligand binding Jon = c|1⟩⟨0| acts simultaneously as a
population transition and as a continuous projective measurement on |0⟩ that decoheres coherent
conformational tunneling Ω(|0⟩⟨2| + |2⟩⟨0|) at rate c/2. This ligand-induced Quantum Zeno
effect [17] injects an extra factor of (1 + R + c/γτ )−1 into the steady-state conformer occupancy
without adding a second binding step (Mc = 1 remains strictly unity). Strikingly, when coupled
to K ≥ 2 symmetric conformer states under uniform site dephasing, the mechanism exhibits a
direct allosteric analogue of environment-assisted quantum transport (ENAQT) [18–20]: moderate
dephasing unlocks K − 1 decoupled dark conformers to drive a dramatic
Goldilocks
peak in the
√
√
Hill coefficient approaching the closed-form Ramanujan ceiling 2 K + 1/( K + 1 + 1) → 2.
Honest physical scope and disclosure. Following the AIRR-FOUNDER-1.0 transparency
protocol, this manuscript is founder-authored with automated formal verification and exact
symbolic auditing. All six theorems are exact mathematical results for finite-dimensional Markovian
GKSL receptor models. We do not claim sustained room-temperature conformational coherence
in native wet proteins; rather, our exact bounds establish the fundamental theoretical ceiling of
non-commutative allostery and identify quantitative target regimes (such as cryogenic molecular
switches, photochemical/radical-pair conformational sensors, NV-center or superconducting-qubit
synthetic biosensors) together with exact dephasing fragility laws (Theorem 6) dictating when
classical limits are restored.

2

Preliminaries and Definitions

Definition 2.1 (Log-odds and midpoint Hill coefficients). Let f : (0, ∞) → (0, 1) be a smooth
dose–response curve. Its log-odds Hill slope (local Hill coefficient) at concentration c > 0 is
nH (f ; c) :=

d
f (c)
ln
d ln c
1 − f (c)


=

c f ′ (c)
.
f (c) 1 − f (c)

(1)

If f (c1/2 ) = 1/2 at a half-maximal concentration c1/2 > 0, the midpoint Hill coefficient is
nH,1/2 (f ) := 4

df
= nH (f ; c1/2 ),
d ln c c=c1/2

(2)

since f (1 − f ) = 1/4 at f = 1/2. For a decreasing response f (c) with f (0) > 0 and f (∞) = 0,
the normalized response is f˜(c) := f (c)/f (0) ∈ (0, 1) and its midpoint sharpness is |nH,1/2 (f˜)| =
−4 c1/2 f˜′ (c1/2 ).
Definition 2.2 (GKSL open-quantum receptor and Mc ). A finite-dimensional open-quantum
receptor with Hilbert space H ∼
= Cd evolves under the trace-preserving completely positive (CPTP)
GKSL master equation
ρ̇ = Lc (ρ) := −i[H, ρ] +

X

D[Jα (c)](ρ),

D[A](ρ) := AρA† − 21 {A† A, ρ},

(3)

α

√
where H = H † is ligand-independent, and exactly Mc jump operators scale as Jm (c) = km c Em
(rate linear in c) while all remaining jump operators are independent of c. Uniform site-local pure
dephasing of rate γϕ ≥ 0 is modeled by the canonical ENAQT dissipator [18, 19]
Ldeph (ρ) := γϕ

d−1
X

D[|j⟩⟨j|](ρ),

(4)

j=0

which leaves diagonal populations invariant and damps every off-diagonal coherence ρab (a ̸= b) at
rate −γϕ .
3


3

Theorem 1: Classical Matrix-Tree Ceiling and Equilibrium
Quantum BKM Suppression

Theorem 1 (Classical nonequilibrium ceiling and equilibrium quantum BKM suppression).
(a) Classical nonequilibrium Matrix-Tree ceiling: Consider any ergodic continuous-time
classical Markov network on d ≥ 2 states whose generator Q(c) has exactly Mc directed edges
with rates linear in c > 0 and all other rates independent of c. Then every steady-state
occupancy pi (c) is a rational function of degree at most Mc with nonnegative coefficients,
obeying
sup |nH (pi ; c)| ≤ Mc .
(5)
c>0

In particular, whenever Mc = 1, every occupancy has the linear-fractional form pi (c) =
(a0 + a1 c)/(b0 + b1 c) with 0 ≤ a0 ≤ b0 and 0 ≤ a1 ≤ b1 , is either strictly increasing, strictly
decreasing, or constant in c (forbidding interior extrema, notches, or band-pass filters), and
satisfies |nH (pi ; c)| ≤ 1 for all c > 0.
(b) Equilibrium quantum BKM suppression: Let β > 0 and let ρβ (µ) = e−β(H0 −µN̂ ) /Z(µ)
be the grand-canonical Gibbs state of an N -site quantum receptor with Hermitian Hamiltonian
H0 , occupancy operator N̂ having spectrum in {0, 1, . . . , N } with min spec(N̂ ) < N/2 <
max spec(N̂ ), and chemical potential µ = β −1 ln(c/c0 ). Then there exists a unique µ1/2 ∈ R
at which θ(µ) := N −1 Tr(N̂ ρβ (µ)) = 1/2. Defining the Bogoliubov–Kubo–Mori (BKM)
covariance
Z
CovBKM (N̂ , N̂ ) :=

1

s
Tr ρ1−s
β (N̂ − ⟨N̂ ⟩)ρβ (N̂ − ⟨N̂ ⟩) ds,


0

(6)

the equilibrium midpoint Hill coefficient satisfies
neq
H,1/2 =

4
4
4 ∂⟨N̂ ⟩
=
CovBKM (N̂ , N̂ ) ≤
Varρβ (N̂ ) ≤ N,
N ∂(βµ) θ=1/2 N
N

(7)

with strict inequality CovBKM (N̂ , N̂ ) < Varρβ (N̂ ) whenever [H0 , N̂ ] ̸= 0. For a single-site
quantum receptor (N = 1) with H0 = ∆σx (∆ > 0) and N̂ = |1⟩⟨1|,
neq
H,1/2 (N = 1; β∆) =

tanh(β∆)
< 1.
β∆

(8)

Proof. Part (a). By the Kirchhoff–Tutte Matrix-Tree theorem [9, 10], the unnormalized steadystate weight of state i equals the sum of edge-rate products over all spanning trees rooted at
P
Q
i: p̃i (c) = T ∈Ti e∈T we (c). Because the chain is ergodic at c > 0 on d ≥ 2 states, at least
one positive-weight spanning tree is rooted at every state, ensuring p̃i (c) > 0 and q̃i (c) :=
P
j̸=i p̃j (c) > 0. Since at most Mc edges depend linearly on c and all weights are nonnegative,
P c
PMc
k
k
p̃i (c) = M
k=0 ak c and q̃i (c) =
k=0 dk c have nonnegative coefficients ak , dk ≥ 0 (not all zero).
The odds Oi (c) = p̃i (c)/q̃i (c) satisfy
Mc
Mc
k
k ak ck
cp̃′ (c) cq̃i′ (c)
k=0 k dk c
nH (pi ; c) = i
−
= Pk=0
−
.
P
Mc
Mc
k
k
p̃i (c)
q̃i (c)
k=0 ak c
k=0 dk c

P

P

Each ratio is a convex combination of {0, 1, . . . , Mc }, hence lies in [0, Mc ], so their difference
lies in [−Mc , Mc ]. For Mc = 1, pi (c) = (a0 + a1 c)/(b0 + b1 c) with bk = ak + dk , giving p′i (c) =
(a1 b0 − a0 b1 )/(b0 + b1 c)2 whose sign is independent of c (Lean T01–T03).
∂ A
Part (b). Differentiating ⟨N̂ ⟩ = Tr(N̂ e−β(H0 −µN̂ ) )/Z(µ) via Duhamel’s identity ∂λ
e =
R 1 (1−s)A
sA ds yields ∂⟨N̂ ⟩/∂(βµ) = Cov
e
(∂
A)e
(
N̂
,
N̂
)
>
0
[14].
Because
θ(µ)
is
strictly
BKM
λ
0
increasing with limµ→−∞ θ(µ) = N1 min spec(N̂ ) < 1/2 < N1 max spec(N̂ ) = limµ→+∞ θ(µ), a
4


Figure 1: Equilibrium BKM suppression vs. nonequilibrium single-site (Mc = 1) Quantum Zeno breaking. (a) At thermal equilibrium (Theorem 1b), non-commuting tunneling β∆
strictly suppresses the midpoint Hill coefficient below the classical ceilings N = 1 and N = 2.
(b) Out of equilibrium (Theorem 2, Model 1A), a single ligand-binding step√(Mc = 1) breaks
the classical ceiling nH ≤ 1 for all R > 0: nmax
H (p1 ; R) = nH,1/2 (p1 ) → 4 − 2 2 ≈ 1.1716 (blue
curve with full 9 × 9√GKSL verification dots), while the normalized conformer midpoint reaches
˜
nmax
H,1/2 (f2 ; R) → 3 − 3 ≈ 1.2679 (green).
unique µ1/2 with θ(µ1/2 ) = 1/2 exists. In the eigenbasis {|Ea ⟩} of H0 − µN̂ with Boltzmann
weights wa = e−βEa /Z and matrix elements Nab = ⟨Ea |(N̂ − ⟨N̂ ⟩)|Eb ⟩,
CovBKM (N̂ , N̂ ) =

X

≤

X

wa |Naa |2 +

a

wa |Naa |2 +

a

wa − wb
|Nab |2
ln
w
−
ln
w
a
b
a̸=b
X

X wa + wb
a̸=b

2

|Nab |2 = Varρβ (N̂ ),

using the strict logarithmic–arithmetic mean inequality (u − v)/(ln u − ln v) < (u + v)/2 for u ̸= v
(since β > 0, [H0 , N̂ ] ̸= 0 guarantees a pair (a, b) with Ea ̸= Eb , hence wa ̸= wb , and Nab =
̸ 0,
making the inequality strict). Since N̂ has spectrum in [0, N ], Var(N̂ ) ≤ ⟨N̂ ⟩(N − ⟨N̂ ⟩) ≤ N 2 /4
1
(Lean T04), giving neq
H,1/2 ≤ N . For N = 1, H0 = ∆σx and N̂ = 2 (I − σz ) give
 q

1
µ/2
2 + (µ/2)2
⟨N̂ ⟩(µ) =
1+ p 2
tanh
β
∆
,
2
∆ + (µ/2)2
!

whose derivative with respect to βµ at µ = 0 (θ = 1/2) is 14 tanh(β∆)
, proving (8).
β∆
Figure 1(a) confirms Theorem 1(b) for both N = 1 and a cooperative N = 2 transverse-field
(1)
(2)
quantum MWC model H0 = −J(N̂ − 1)2 + ∆(σx + σx ), where increasing β∆ monotonically
depresses neq
H,1/2 strictly below the classical ceiling.

4

Theorem 2: Single-Site (Mc = 1) Quantum Zeno Allostery

Consider the minimal 3-state GKSL receptor (Model 1A) on H = span{|0⟩, |1⟩, |2⟩} representing
the free receptive state |0⟩, ligand-bound state |1⟩, and inactive conformer |2⟩, with Hamiltonian
and jump operators (Mc = 1):
√

√
√
H = Ω |0⟩⟨2| + |2⟩⟨0| ,
Jon (c) = c|1⟩⟨0|, Joff = γoff |0⟩⟨1|, J20 = γ20 |0⟩⟨2|, (9)
5


plus uniform site dephasing (4) of rate γϕ ≥ 0. Define the total coherence decay rate γτ := γ20 +2γϕ ,
the dimensionless concentration x := c/γτ , and the quantum cooperativity parameter
R :=

4Ω2
4Ω2
=
> 0.
γ20 γτ
γ20 (γ20 + 2γϕ )

(10)

Theorem 2 (Single-site Mc = 1 Quantum Zeno allostery). For every c, γoff , γ20 , Ω > 0 and γϕ ≥ 0,
Model 1A has a unique full-rank steady-state density matrix ρss (c) with unnormalized weights
p̃0 = 1,

p̃1 (c) =

c
,
γoff

p̃2 (c) =

R
,
1+R+x

Im(ρ02 ) =

2Ω(p̃0 − p̃2 )
,
(c + γτ )Z

(11)

where Z = p̃0 + p̃1 + p̃2 and Re(ρ02 ) = ρ01 = ρ12 = 0. Consequently:
(a) Bound occupancy breaks nH ≤ 1 universally: For all R > 0 and x > 0,
nH (p1 ; x, R) = 1 +

Rx
> 1,
(1 + R + x)(1 + 2R + x)

independent of γoff . Its unique global maximum over x > 0 occurs at x∗ =
with exact value
nmax
H (p1 ; R) = 1 + √

(12)
p

(1 + R)(1 + 2R)

√
R
−−−→ 4 − 2 2 ≈ 1.171573.
√
2 −
1 + R + 1 + 2R R→∞

(13)

∗ := c∗ / 1+R/(1+R+x∗ ) places the half-maximal point at p (c∗ ) = 1/2,
Moreover, tuning γoff
1
so the midpoint Hill coefficient attains the exact same bound: nH,1/2 (p1 ) = nmax
H (p1 ; R) →
√
4 − 2 2.


(b) Conformer occupancy log-odds doubling and midpoint ceiling: The conformer
log-odds slope satisfies
|nH (p2 ; c)| =

x
c
+
−−−→ 2,
1 + R + x γoff + c c→∞

(14)

strictly below 2 for all finite c > 0. Maximizing the normalized midpoint slope of f˜2 (c) :=
p2 (c)/p2 (0) over γoff > 0 yields the exact closed-form midpoint ceiling
2 3R + 2 −
˜
nmax
H,1/2 (f2 ; R) =

√
√ 
(R + 1)(3R + 2)
∈ 4 − 2 2, 3 − 3 ≈ (1.17157, 1.26795),
2R + 1
(15)
√
strictly increasing in R and approaching 3 − 3 as R → ∞.
p


Proof. In the GKSL equations (3)–(9), coherences ρ01 , ρ12 and Re(ρ02 ) decouple and decay strictly
to zero; the remaining four real variables (p0 , p1 , p2 , v := Im ρ02 ) satisfy
ṗ1 = cp0 − γoff p1 = 0 =⇒ p̃1 = c/γoff ,
ṗ2 = −γ20 p2 + 2Ωv = 0,

v̇ = Ω(p0 − p2 ) − 21 (c + γτ )v = 0.
2

2

4Ω
4Ω
Eliminating v = 2Ω(p0 − p2 )/(c + γτ ) gives γ20 p2 = c+γ
(p0 − p2 ), i.e. p̃2 /p̃0 = γ20 (c+γ
2 =
τ
τ )+4Ω
R
1+R+x (Lean T05; verified over Q in C03).

c
1+R+x
1
Part (a). The odds of state |1⟩ are O1 (c) = p̃0p̃+p̃
= γoff
· 1+2R+x
. Taking the logarithmic
2
derivative in c (noting d ln x = d ln c):

nH (p1 ; x, R) = 1 +

x
x
Rx
−
=1+
> 1.
1 + R + x 1 + 2R + x
(1 + R + x)(1 + 2R + x)
6


√ 
√
Writing a = 1+R, b = 1+2R, the denominator satisfies (a+x)(b+x) = x a+b+2 ab +(x− ab)2
√
p
(Lean T07–T08), uniquely minimized in ratio
+ x)/x at x∗ = ab
= (1 + R)(1 + 2R),
√ 2(a + x)(b √
√
yielding (13). As R → ∞, 1 + 1/(1 + 2) = 1 + ( 2 − 1)2 = 4 − 2 2 (Lean T09). Since
∗ = c∗ /(1 + p̃ (c∗ )) enforces p̃ (c∗ ) = 1 + p̃ (c∗ ), i.e.
nH (p1 ; x, R) is independent of γoff , choosing γoff
2
1
2
∗
∗
p1 (c ) = 1/2, so nH,1/2 (p1 ) = nH (p1 ; x , R) = nmax
(p
;
R).
1
H
R
2
Part (b). The conformer odds are O2 (c) = p̃0p̃+p̃
= (1+R+x)(1+c/γ
, whose negative log1
off )
˜
derivative is (14) (Lean T10). For the normalized curve f2 (x) := p2 (x)/p2 (0) = (1 + 2R)/D(x)
with D(x) = 1 + 2R + x + ax(1 + R + x) and a := γτ /γoff > 0, the half-maximal point f˜2 (xh ) = 1/2

satisfies D(xh ) = 2(1 + 2R), hence axh = (1 + 2R − xh )/(1 + R + xh ) with xh ∈ (0, 1 + 2R).
Evaluating −4xh f˜2′ (xh ) = xh D′ (xh )/(1 + 2R) and substituting axh gives
nH,1/2 (f˜2 ; xh ) = 1 +

xh (1 + 2R − xh )
.
(1 + 2R)(1 + R + xh )

Setting
u = 1 + R + xh , the derivative vanishes uniquely at u∗ = (1 + R)(3R + 2), giving x∗h =
p
2 −1
˜
(1 + R)(3R
p = (1 + qũ
p + ũ )
p + 2) − (1 + R) ∈ (0, 1 + 2R) and (15).
p Equivalently, rescaling f2 (x)
with ũ := x a/(1 + 2R) and q := (1 + a(1 + R))/ a(1 + 2R) gives nH,1/2 = 2 q 2 + 4/( q 2 + 4 +
2 (R) = 4(1 + R)/(1 + 2R) ∈ (2, 4)
q), which is uniquely maximized at a∗ = 1/(1 + R) where qmin
√
(Lean T11–T13, √
certificate C06), yielding (15) and increasing monotonically from 4 − 2 2 (as
R → 0+ ) to 3 − 3 (as R → ∞).
p

5

Theorem 3: All-K Ramanujan Ceiling and Dephasing-Enhanced
Goldilocks Ultrasensitivity

To investigate whether multi-conformer symmetry amplifies single-site (Mc = 1) ultrasensitivity
toward the natural quadratic ceiling nH → 2, consider the (K + 2)-state K-conformer star
receptor (Model 1B) with Hilbert space span{|0⟩, |1⟩, |2⟩, . . . , |K + 1⟩} (K ≥ 1), Hamiltonian
and jump operators (Mc = 1):
H=Ω

K+1
X

|0⟩⟨m| + |m⟩⟨0| ,


Jon (c) =

√

c|1⟩⟨0|,

Joff =

√

γoff |0⟩⟨1|,

J0m =

√

γrel |0⟩⟨m|,

m=2

together with uniform site-local pure dephasing (4) of rate γϕ ≥ 0.

(16)

Theorem 3 (All-K Ramanujan ceiling and Goldilocks dephasing enhancement). Define the bright
P
K−1
conformer state |B⟩ := √1K K+1
m=2 |m⟩ and any orthonormal basis {|Da ⟩}a=1 of its orthogonal
dark complement. Let γτ := γrel + 2γϕ and x := c/γτ . For every K ≥ 1, γrel , γoff , Ω, c > 0, and
γϕ ≥ 0:
(a) Exact bright–dark steady state: The unique GKSL steady state satisfies p̃0 = 1, p̃1 =
P
c/γoff , and total conformer occupancy p̃conf := K+1
m=2 p̃m = p̃B + p̃D,tot given identically by
p̃conf (x) =

Keff (γϕ ) Reff (γϕ )
,
1 + Reff (γϕ ) + x

(17)

where
Keff (γϕ ) :=

K(γrel + γϕ )
∈ [1, K),
Kγrel + γϕ

Reff (γϕ ) :=
2

4Ω2 (Kγrel + γϕ )
,
γrel (γrel + γϕ )(γrel + 2γϕ )

with exact invariant product Keff (γϕ )Reff (γϕ ) = γrel (γ4KΩ
.
rel +2γϕ )

7

(18)


(b) Universal peak Hill slope and Ramanujan ceiling: The global maximum over c > 0 of
nH (p1 ; c) (identical to the tuned midpoint slope nH,1/2 (p1 )) is
√
2 K +1
Keff Reff
max
nH (p1 ; K, γϕ ) = 1 + √
< 2.
(19)
2 < √
p
K
+
1
+
1
1 + Reff + 1 + (Keff + 1)Reff
√
√
√
K+1
evaluates to 4 − 2 2 ≈ 1.17157, 3 − 3 ≈
For K = 1, 2, 3, the Ramanujan ceiling √2K+1+1
1.26795, and 4/3 ≈ 1.33333, respectively, approaching 2 as K → ∞.

(c) Dephasing-enhanced Goldilocks ultrasensitivity: For every K ≥ 2:
• At zero dephasing (γϕ = 0), K√
eff (0) = 1 and all K − 1 dark states decouple (p̃D,tot = 0),
locking nmax
(p
;
K,
0)
<
4
−
2
2 regardless of K.
1
H
• Turning on finite local dephasing γϕ > 0 populates the dark manifold (p̃
√D,tot /p̃B = (K −
1)γϕ /(Kγrel + γϕ )) and drives a strict Goldilocks peak surpassing 4 − 2 2 for sufficiently
large Ω/γrel . In the coherent window Kγrel ≪ γϕ ≪ Ω2 /γrel (with Ω ≫ Kγrel ), the
leading deficit below the Ramanujan ceiling obeys the exact AM–GM law
!
√
γϕ
2 K +1
Kγrel
K −1
max
√
√
− nH (p1 ; K, γϕ ) = √
+
γϕ
2Ω2
K +1+1
K + 1( K + 1 + 1)2
!
(20)
2 γ2
2
2
γrel
γrel
γrel
ϕ
+O
+ 2 +
.
Ω
Ω4
γϕ2
Outside this window (γϕ ≲ Kγrel or γϕ ≳ Ω2 /γrel ) the deficit is Ω(1), so the global
optimum over γϕ ≥ 0 lies on the Goldilocks scale γϕ = Θ(Ω) (where the remainder
2 /Ω2 )) and is attained at the exact Goldilocks dephasing rate
simplifies to O(γrel
γϕ∗ (K) =

q

2(K − 1) Ω 1 + O(γrel /Ω) ,


(21)

achieving the Ramanujan ceiling up to an O(γrel /Ω) gap before large-γϕ Zeno damping
restores nmax
→ 1+ .
H
√
Proof. Part (a). In the bright–dark basis, H = KΩ(|0⟩⟨B| + |B⟩⟨0|) couples |0⟩ exclusively to
P
|B⟩, while isotropic relaxation γrel K+1
m=2 D[|0⟩⟨m|] acts diagonally on the conformer subspace with
uniform decay rate −γrel . Note that even at γϕ = 0 (K ≥ 2), γrel > 0 damps all dark-subspace
populations and coherences to zero, so the steady state ρss remains unique (supported with rank 3
P
on span{|0⟩, |1⟩, |B⟩}). Letting PD := K−1
a=1 |Da ⟩⟨Da | denote the dark-manifold projector, direct

1
evaluation of the site-dephasing dissipator (4) yields Tr(PD Ldeph (ρ)) = γϕ K−1
K pB − K pD,tot
identically for every density matrix ρ, without assuming permutation symmetry of ρ. Hence the
dark-manifold steady-state balance is exact:
ṗD,tot = −γrel pD,tot + γϕ

(K − 1)γϕ
K −1
1
pB − γϕ pD,tot = 0 =⇒ pD,tot =
pB
K
K
Kγrel + γϕ

(Lean T17). Therefore pconf = pB + pD,tot = Keff (γϕ )pB with Keff
ϕ )/(Kγrel + γϕ )
√(γϕ ) = K(γrel + γc+γ
d
(Lean T18–T19). Meanwhile, coherence ρ0B obeys dt Im ρ0B = KΩ(p0 − pB ) − 2 τ Im ρ0B = 0,
yielding coherent pumping flux WB (c)(p0 − pB ) with WB (c) = 4KΩ2 /(c + γτ ). Total conformer
balance γrel pconf = γrel Keff pB = WB (c)(p0 − pB ) yields
p̃conf
Keff WB (c)
Keff Reff
=
,
=
p̃0
WB (c) + γrel Keff
1 + Reff + x
2

4Ω2 (Kγ

+γ )

rel
ϕ
2
with Reff = γrel4KΩ
Keff γτ = γrel (γrel +γϕ )γτ (Lean T20; verified over Q in C07 and against full (K + 2) ×

(K + 2)2 GKSL matrices to < 10−12 for K = 1, . . . , 5).
8


Figure 2: All-K Ramanujan ceiling and Dephasing-Enhanced Goldilocks Ultrasensitivity
(Theorem 3). (a) Peak single-site Hill coefficient nmax
H (p1 ) vs. local dephasing ratio γϕ /Ω at
Ω/γrel = 500. Whereas
K = 1 decays monotonically (gray), every K ≥ 2 rises from
√
p the γϕ = 0 darkstate lock 4 − 2 2 to a pronounced Goldilocks plateau centered at γϕ∗ (K) = 2(K − 1) Ω before
√
√
strong dephasing restores nH → 1+ . (b) The Ramanujan ceiling 2 K + 1/( K + 1 + 1) → 2 vs.
K, overlaid with full (K + 2)2 × (K + 2)2 GKSL verification points for K = 1, . . . , 5.
c
eff +x
· 1+(K1+R
Part (b). The bound-state odds are O1 (c) = γoff
, giving
eff +1)Reff +x

nH (p1 ; x) = 1 +

Keff Reff x
.
(1 + Reff + x)(1 + (Keff + 1)Reff + x)

Applying the AM–GM identity of Theorem
2 with a = 1 + Reff and b = 1 + (Keff + 1)Reff yields
√
the unique maximum (19) at x∗ = ab. Dividing numerator and denominator by Reff and using
−1
Keff < K, Reff
> 0:
√
√
K
K +1−1
2 K +1
max
√
nH (p1 ; K, γϕ ) < 1 +
=1+ √
=√
<2
(1 + K + 1)2
K +1+1
K +1+1
(Lean T14–T16).
√
Part (c). Setting γϕ = 0 gives Keff√
(0) = 1, reducing (19) strictly below
4 − 2√ 2. For K ≥ 2
√
and γrel ≪ γϕ ≪ Ω2 /γrel , define s := K + 1 and E(Keff , r) := Keff /( 1 + r + Keff + 1 + r)2
−1
with r := Reff
. At (K, 0), E(K, 0) = (s − 1)/(s + 1), and direct differentiation yields two partial
derivatives with an identical prefactor:
∂E
1
=
,
∂Keff (K,0) s(s + 1)2

∂E
K
=−
.
∂r (K,0)
s(s + 1)2

2 /γ 2 ) and r =
Because Keff − K = −K(K − 1)γrel /(Kγrel + γϕ ) = −K(K − 1)γrel /γϕ + O(γrel
ϕ √
2(K−1)
γrel γϕ
γϕ
K−1
2
2
+ O(γrel /Ω ), first-order expansion yields (20). By AM–GM on γϕ + 2Ω2 ≥
,
Ω
2Ω2
equality holds uniquely at (21) (Lean T21, T34; exact Q witness in C08).

6

Theorem 4: Single-Site (Mc = 1) Quantum Zeno Notch and
Band-Pass Filter

By Theorem 1(a), no classical Markov receptor with Mc = 1 can ever produce a non-monotonic
concentration response (such as a notch or band-pass filter). We now prove that adding a single
9


√
irreversible catalytic return J12 = γ12 |2⟩⟨1| to Model 1A (Model 2) shatters classical Mc = 1
monotonicity with an exact golden-ratio phase boundary and up to 100%-contrast filtering.
Theorem 4 (Single-site Mc = 1 Quantum Zeno notch and band-pass filter). Consider Model 2 on
√
√
span{|0⟩, |1⟩, |2⟩} with H = Ω(|0⟩⟨2| + |2⟩⟨0|), jump operators Jon (c) = c|1⟩⟨0|, Joff = γoff |0⟩⟨1|,
√
√
J12 = γ12 |2⟩⟨1|, J20 = γ20 |0⟩⟨2|, and uniform site dephasing (4) of rate γϕ ≥ 0. Set γτ :=
γ20 + 2γϕ , x := c/γτ , R := 4Ω2 /(γ20 γτ ), α := γτ /(γoff + γ12 ), and s12 := αγ12 /γ20 . Then:
(a) Exact steady state: The active conformer occupancy f2 (x) := p2 (x) is
f2 (x) =

s12 x(1 + x) + R
.
(1 + R + x)(1 + αx) + s12 x(1 + x) + R

(22)

(b) Exact golden-ratio notch threshold (symmetric kinetics γ12 = γ20 ): When γ12 = γ20
(so s12 = α and f2 (∞) = 1/2), f2 (x) is strictly non-monotonic (possessing a unique interior
notch minimum xmin > 0 with f2 (xmin ) < min{f2 (0), f2 (∞)}, and complementary band-pass
peak 1 − f2 (x)) if and only if
√
−1 + 1 + 4α2
2
R α + R − α > 0 ⇐⇒ R > Rnotch (α) :=
∈ (0, 1).
(23)
2α
√

In particular, at α = 1, the exact threshold is the inverse golden ratio Rnotch (1) = 5−1
≈
2
0.618034, and all curves pass through the R-independent isosbestic point f2 (1) = 1/3.
(c) 100%-contrast notch limit: Writing f2 (0) := limx→0+ f2 (x) = R/(1 + 2R) (the unique
steadypstate on span{|0⟩, |2⟩} at c = 0), at symmetric kinetics with R ≫ α−1 , evaluating at
x0 = R/α yields
f2 (0) =

R
1
→ ,
1 + 2R
2

1
f2 (∞) = ,
2

f2 (xmin ) ≤ f2 (x0 ) < √

2
1
+ −−−−→ 0, (24)
R→∞
R
αR

giving 100% relative notch contrast 1 − f2 (xmin )/f2 (0) → 1 (and band-pass contrast 1 −
f2 (xmin ) → 1) on a receptor with Mc = 1.
Proof. In steady state, ṗ1 = cp0 − (γoff + γ12 )p1 = 0 =⇒ p̃1 = αx. Substituting v = 2Ω(p0 −
4Ω2
p2 )/(c + γτ ) into ṗ2 = γ12 p1 − γ20 p2 + 2Ωv = 0 yields γ20 p̃2 = γ12 αx + c+γ
(1 − p̃2 ), hence
τ
x(1+x)+R
p̃2 = s121+R+x
and (22) (verified over Q in C09).
For γ12 = γ20 (s12 = α), write f2 (x) = N (x)/D(x) with N (x) = αx2 + αx + R and D(x) =
2αx2 + (1 + 2α + Rα)x + (1 + 2R). Direct algebraic expansion (Lean T23) gives the exact derivative
numerator
N ′ (x)D(x) − N (x)D′ (x) = α(Rα + 1)x2 + 2αx − (R2 α + R − α).
(25)

Because the coefficients of x2 and x are strictly positive for all R, α > 0, this quadratic has a
root xmin > 0 (where f2′ changes sign from negative to positive) if and only if its constant term is
negative, i.e. R2 α + R − α > 0, proving (23) (Lean T22, T24; exact rational bracket inpC10). At
α = 1, x = 1, f2 (1) = (R + 2)/(3R + 6) = 1/3 identically for all R ≥ 0. Finally, at x0 = R/α (so
αx20 = R), N (x0 ) = 2R+αx0 and D(x
0 (Lean T25), proving
√ 0 ) = 4R+1+(1+2α)x0 +Rαx0 > Rαx
4
f2 (x0 ) < (2R + αx0 )/(Rαx0 ) = 2/ αR + 1/R (witness C11: at R = 10 , α = 1, f2 (0) > 0.499,
f2 (100) < 0.02, f2 (∞) = 0.50).

10


Figure 3: Single-site (Mc = 1) Quantum Zeno Notch and Band-Pass Filter (Theorem 4).
(a) Active conformer occupancy f2 (x) at symmetric kinetics (α = 1) for R √
∈ {0, 0.5, 5, 102 , 104 }:
classical and sub-threshold curves are strictly monotonic, whereas R > ( 5 − 1)/2 carves an
arbitrarily deep Zeno notch (f2min < 0.02 at R = 104 ), with full 9 × 9 GKSL dots landing directly
on the analytical curve and all curves crossing the exact isosbestic point
f2 (1) = 1/3. (b) Exact
√
5−1
(α, R) phase diagram marking the inverse golden ratio (α = 1, R = 2 ≈ 0.618).

7

Theorem 5: All-N Multi-Site (Mc = N ) Quantum Zeno Allostery

Does Quantum Zeno Allostery break the classical Matrix-Tree ceiling |nH | ≤ N for arbitrarily
many binding sites N ≥ 1? Consider Model 3 on H = span{|0⟩,
|1⟩, . . . , |N ⟩, |N +1⟩, .√. . , |N +K⟩}
√
c

γoff

(d = N + K + 1): a sequential N -site binding chain |n⟩ −−→ |n + 1⟩ and |n + 1⟩ −−−→ |n⟩ for
n = 0, . . . , N − 1 (Mc = N ), coherently coupled at the unbound state |0⟩ to K conformers via
P +K
√
H=Ω N
γrel |0⟩⟨k| and uniform site dephasing (4).
k=N +1 (|0⟩⟨k| + |k⟩⟨0|) with relaxation
Theorem 5 (All-N multi-site ceiling breaking). For every N ≥ 1, K ≥ 1, γoff , γrel , Ω > 0, and
γϕ ≥ 0, Model 3 has a unique steady state with unnormalized weights p̃j = (c/γoff )j (0 ≤ j ≤ N )
and p̃conf = Keff Reff /(1 + Reff + x), where Keff , Reff are given by (18) and x = c/(γrel + 2γϕ ).
Consequently:
(a) Conformer occupancy breaks N → N + 1 universally: For every choice of positive
parameters, writing y := c/γoff ,
N
j
x
j=1 j y
|nH (pconf ; c)| =
+ PN
−−−→ N + 1.
j c→∞
1 + Reff + x
j=0 y

P

(26)

(b) Fully bound occupancy pN (c) strictly breaks N for every N ≥ 1: Define u :=
x/(1 + Reff ) and b := γτ (1 + Reff )/γoff . In the coherent, fast-unbinding regime—specifically
at the explicit universal witness
u = 1,

b=

1
,
4N 2 + 1

(27)

in the coherent limit Reff → ∞ (and by continuity for all sufficiently large finite Reff )—one
has nH (pN ; u = 1) > N strictly for every N ≥ 1 and Keff ≥ 1.
Proof. Because binding/unbinding transitions between |1⟩, . . . , |N ⟩ do not couple to the conformer
manifold, detailed balance along the sequential chain enforces p̃j = (c/γoff )j p̃0 (0 ≤ j ≤ N ), while
√
the coherence equation for ρ0B is identical to Theorem 3 because only the outgoing jump c|1⟩⟨0|
leaves |0⟩. Thus p̃conf /p̃0 = Keff Reff /(1 + Reff + x).
11


Figure 4: All-N multi-site (Mc = N ) Quantum Zeno breaking of the classical MatrixTree ceiling (Theorem 5). (a) Maximum Hill coefficient vs. site number N = 1, . . . , 6 for both
conformer occupancy |nH (pconf )| → N + 1 (red) and fully bound occupancy nmax
H (pN ) at Keff = 1
(blue) and Keff = 10 (green), all strictly exceeding the classical Matrix-Tree bound nH ≤ N (black
dashed). (b) Strictly positive quantum excess ∆nH = nmax
H (pN ) − N > 0 persisting across all
N ≥ 1 and rising strongly with Keff .
Part (a). The conformer odds Oconf (c) =

Keff Reff
PN
(1+Reff +x) j=0 y j

directly differentiate to (26),

approaching 1 + N = N + 1 as c → ∞ (Lean T27; exact Q verification C12).
Part (b). Writing y = bu, the odds of the fully bound state |N ⟩ in the limit Reff → ∞ are
P −1
Keff
j
ON (u) = (bu)N /DN −1 (u), where DN −1 (u) := 1+u
+ N
j=0 (bu) . Its log-derivative is
nH (pN ; u) = N −

′
u DN
−1 (u)
,
DN −1 (u)

′
u DN
−1 (u) = −

At u = 1 and b = 4N12 +1 < 1, since bj ≤ b for j ≥ 1 and
sum equal to 0 for N = 1),
N
−1
X
j=1

jbj ≤ b

N
−1
X

j < N 2b =

j=1

PN −1
j=1

N
−1
X
Keff u
+
j(bu)j .
(1 + u)2
j=1

j = N (N2−1) < N 2 (with the empty

N2
1
Keff
< ≤
2
4N + 1
4
4

′
(Lean T28–T30; exact Q witness C13). Hence DN
−1 (1) < 0 and nH (pN ; u = 1) > N strictly for
every N ≥ 1. By continuity, the strict inequality holds at finite sufficiently large Reff (verified
directly on full (N + K + 1)2 -dimensional GKSL matrices for N = 2, 3, 4 in our adversarial test
suite).

8

Theorem 6: Dephasing Fragility and Restoration of Classical
Limits

A central requirement for honest quantum-biology theory is establishing exact fragility laws
governing how environmental decoherence restores classical behavior.
Theorem 6 (Dephasing fragility and classical restoration).
(a) K = 1 monotonic decay vs. K ≥ 2 Goldilocks contrast: In Model 1A (K = 1),
nmax
H (p1 ; R(γϕ )) is strictly decreasing in γϕ ≥ 0 and obeys the universal fragility envelope
0 < nmax
p1 ; R(γϕ ) − 1 <
H


R(γϕ )
Ω2
=
−−−−→ 0.
4
γ20 (γ20 + 2γϕ ) γϕ →∞
12

(28)


In Model 1B (K ≥ 2), nmax
H (p1 ; K, γϕ ) is non-monotonic in γϕ for sufficiently large Ω/γrel
(Theorem 3c; whereas when Ω/γrel ≪ 1, it decays monotonically in γϕ ), yet for γϕ ≫ Ω2 /γrel
2
Keff Reff
still obeys 0 < nmax
→ 0.
= γrel (γKΩ
H −1<
4
rel +2γϕ )
(b) Exact critical dephasing destroying the Zeno notch: In Model 2 at symmetric kinetics
(γ12 = γ20 ), define the critical total coherence decay rate
γτcrit :=

p

16Ω4 + 4Ω2 γ20 (γoff + γ20 )
,
γ20

γϕcrit :=

γτcrit − γ20
.
2

(29)

The non-monotonic Zeno notch/band-pass phase exists if and only if γ20 + 2γϕ < γτcrit
(equivalently γϕ < γϕcrit ). In particular, γϕcrit > 0 if and only if a notch exists at γϕ = 0;
whenever γτcrit ≤ γ20 (so γϕcrit ≤ 0), or whenever γϕ ≥ γϕcrit > 0, classical monotonicity of
f2 (c) is strictly restored.
max
Proof. √
Part (a). Since
R(γϕ ) = 4Ω2 /(γ20 (γ20 + 2γϕ )) is strictly decreasing
in γϕ and
√
√ nH (p12; R) =
√
d
2
−1 + 2 + R−1 ) ] < 0),
1 + R/( 1 + R + 1 + 2R) is strictly increasing in R (because
√ dR [( 1 + R √
max
n√
decays√ monotonically in γϕ for K = 1. Moreover, 1 + R > 1 and 1 + 2R > 1 imply
H
( 1 + R + 1 + 2R)2 > 4, yielding (28) (Lean T32–T33; exact Q verification C15). The same
denominator bound > 4 yields Keff Reff /4 for all K ≥ 1.
Part (b). Substituting R = 4Ω2 /(γ20 γτ ) and α = γτ /(γoff + γ20 ) into the notch condition
2
2 γ (γ
R α + R − α > 0 of Theorem 4(b) and clearing the positive denominator γ20
τ off + γ20 ) yields
the exact algebraic equivalence (Lean T26):


2 2
γτ 16Ω4 + 4Ω2 γ20 (γoff + γ20 ) − γ20
γτ > 0,

which holds if and only if γτ2 < (γτcrit )2 as stated in (29) (exact rational witness in C10).

9

Triple-Layer Formal and Adversarial Verification

To guarantee zero algebraic slips, floating-point artifacts, or hidden physical inconsistencies, all
six theorems are backed by three independent verification artifacts archived with this manuscript:
1. Constructive Zero-Import Lean 4.36.0 Formalization (lean/QuantumAllostery.lean):
Contains 36 theorems (T01–T36) formalizing the cleared-integer polynomial identities, AM–
GM and determinant inequalities, exact rational brackets, and finite integer witnesses
underlying Theorems 1–6 (analytic derivatives, limits, and infinite-series arguments are
proved in Sections 3–8 and cross-checked in layers 2–3). Compiles cleanly under lean
-DwarningAsError=true with 0 sorry, 0 Classical.choice, and BAD_AXIOMS=[] (depending strictly on [propext, Quot.sound] or [propext]).
2. AST-Audited Pure-Stdlib Exact-Q Verifier (verify_zero_float.py): Uses exclusively Python standard-library int and fractions.Fraction, self-audits its own AST for
zero floating-point literals, complex literals, float/round casts, banned numerical libraries, or
integer true divisions (counts=[0,0,0,0,0]), and emits 16 SHA-256 certificates (C01–C16)
with manifest hash 61a1e950b498a8dc....
3. Adversarial Full-Density-Matrix GKSL Suite (tests/test_adversarial.py): 86
parametrized pytest cases constructing full d2 × d2 GKSL Liouvillians (never relying on
reduced ansatzes), confirming Hermiticity, Tr(ρ) = 1, positive semidefiniteness (λmin (ρ) ≥ 0),
CPTP real-time evolution via etL , equilibrium BKM suppression (N = 1, 2), single-site Mc =
1 ceiling breaking and midpoint coincidence, K-star bright–dark reduction (K = 1, . . . , 5) to
< 10−12 , Goldilocks dephasing enhancement, golden-ratio Zeno notch and critical dephasing,
and all-N breaking (N = 2, 3, 4). All 86/86 tests pass.
13


10

Discussion, Scope Boundaries, and Open Problems

Unified hierarchy of single-site (Mc = 1) ultrasensitivity. Our theorems establish a sharp
strict hierarchy of maximal single-site (Mc = 1) Hill coefficients (Lean T36, certificate C16):
√
√
√
tanh(β∆)
4
2 K +1
√
<
1
<
4
−
2
<
<
·
·
·
<
< |{z}
2
.
2
<
3
−
3
|{z}
| {z }
| {z }
β∆
3
K +1+1
K→∞
or
| {z } Class. Mc =1 K=1 or γϕ =0 K=2, f˜2 mid. |{z}
|
{z
}
Eq. N =1

(≈1.172)

(≈1.268)

K=3

All-K ceiling

|nH (p2 )|

Physically, the extra factor of +1 in effective Hill order arises because the single ligand-binding jump
√
Jon = c|1⟩⟨0| acts twice: once classically on populations (rate c) and once non-commutatively
as a Zeno measurement dephasing conformational coherence ρ0B (rate c/2). Unlike classical
equilibrium cooperativity, which requires multiple physical binding sites (N ≥ 2), or classical
nonequilibrium cooperativity, which requires multiple ligand-dependent steps (Mc ≥ 2), quantum
† J ] ̸= 0 to turn a single binding event
allostery leverages Hilbert-space non-commutativity [H, Jon
on
into an effective two-step cooperative or band-pass switch.
Physical realizability and honest limits. From Theorem 6, observing a substantial Hill
excess ∆nH ≳ 0.1 or a deep Zeno notch requires R = 4Ω2 /(γ20 (γ20 +2γϕ )) ≳ 1, i.e. coherent conformational/electronic tunneling Ω comparable to or exceeding the geometric mean of relaxation and
√
dephasing γ20 γϕ . In room-temperature aqueous proteins where vibrational dephasing typically
reaches γϕ ∼ 1012 –1013 s−1 , steady-state conformational tunneling cannot satisfy R ≳ 1, so classical
Markov bounds remain completely intact in native physiological allostery. By contrast, our exact
equations directly apply to engineered quantum biosensors and photochemical/cryogenic molecular
switches—such as radical-pair or chromophore conformational gates, nitrogen-vacancy spin-coupled
molecular probes, and superconducting-qubit or trapped-ion artificial receptors—where
p Ω/γϕ ≳ 1
and controlled site dephasing can deliberately target the Goldilocks peak γϕ∗ (K) ≈ 2(K − 1) Ω.
Four Concrete Open Problems.
1. Global universal single-site (Mc = 1) GKSL ceiling: We proved nmax
H (p1 ) → 2
across all K-conformer stars and |nH (p2 )| → 2. Can any finite-dimensional GKSL receptor
with Mc = 1 (including arbitrary non-Hermitian coherences, non-star graph Hamiltonians,
or multiple non-binding jump channels) exceed |nH | > 2, or is |nH | ≤ 2Mc a universal
non-commutative Matrix-Tree bound?
2. Thermodynamic cost (entropy production) per unit quantum Hill excess: In
classical nonequilibrium allostery, achieving nH > Neq incurs a sharp thermodynamic
uncertainty / cycle-affinity cost [5,8]. What is the exact minimum GKSL entropy production
rate σmin (∆nH ) required to sustain a given quantum excess ∆nH = nH − Mc > 0?
3. Non-Markovian and structured-bath allostery: Does coupling the conformer manifold
to a structured underdamped vibrational mode (beyond GKSL Markovianity) sharpen
the
√ Goldilocks dephasing peak (21) or lower the golden-ratio notch threshold Rnotch (1) =
( 5 − 1)/2?
4. Multi-ligand quantum logic gates: Extending Model 2 to two distinct ligands (cA , cB )
with McA = McB = 1, can single-site Zeno interference realize exact XOR or band-pass
coincidence gates forbidden to classical Mc = (1, 1) Markov networks?

14


A

Explicit Generators, Lean Theorem Inventory, and Exact-Q
Certificates

A.1

Explicit Reduced Steady-State Matrix for Model 1A and Model 2

In the real basis v = (p0 , p1 , p2 , Im ρ02 )T , the exact GKSL steady-state equation Lc (ρ) = 0 for
Model 2 (γ12 ≥ 0, reducing to Model 1A at γ12 = 0) reads Mred v = 0 with




−c
γoff
γ20
−2Ω
 c −(γ + γ )

0
0


12
off
Mred = 
.
0

γ12
−γ20
2Ω
1
Ω
0
−Ω − 2 (c + γ20 + 2γϕ )

(30)

Direct matrix-vector multiplication Mred v = 0 is verified in exact rational arithmetic over Q in
certificates C03 (Model 1A) and C09 (Model 2).

A.2

Inventory of All 36 Constructive Lean 4.36.0 Theorems (BAD_AXIOMS=[])
ID

Formalized Statement in lean/QuantumAllostery.lean

T01–T03

Classical Mc = 1 Matrix-Tree Hill bounds |nH | ≤ 1 and c-invariant
monotonicity determinant.
Equilibrium variance ceiling 4m(N − m) ≤ N 2 and N = 1 BKM Taylor
suppression certificate.
Model 1A steady-state
√ balance, strict nH (p1 ) > 1, AM–GM global
optimality, and 4 − 2 2 ceiling.
Conformer p2 log-odds doubling (< 2), √
midpoint
2
qmin
(R) = 4(1 + R)/(1 + 2R),
and
3
−
√ 3 bracket.
√
All-K Ramanujan ceiling 2 K + 1/( K + 1 + 1), strict < 2 bound,
and strict monotonicity in K.
K-star dark-manifold balance, Keff (γϕ ) ∈ (1, K), Keff Reff cancellation,
and K = 2 Goldilocks witness.
Model 2 Zeno notch initial slope, exact derivative quadratic, sign
witnesses at R = 0, 1 for Rnotch (α) ∈ (0, 1), 100%-contrast bound, and
critical dephasing equivalence.
All-N conformer degree N + 1, explicit N = 2, 3 bound witnesses,
universal all-N bound witness (b = 4N12 +1 ), and N = 1 odds
denominator.
Large-dephasing K = 1 fragility bound < R/4, Goldilocks scaling
2
positivity√2(K − 1)Ω
√ > 0, and strict hierarchy
1 < 4 − 2 2 < 3 − 3 < 4/3 < 2.

T04, T35
T05–T09
T10–T13
T14–T16
T17–T21
T22–T26

T27–T31

T32–T34, T36

A.3

Inventory of All 16 Exact-Q SHA-256 Certificates (verify_zero_float.py)
ID

Verified Exact-Q Claim

SHA-256 Prefix

C01
C02
C03
C04

Self-AST zero-float purity audit (counts=[0,0,0,0,0])
Classical Mc = 1 Matrix-Tree Hill ceiling |nH | ≤ 1 grid
Model 1A exact 4 × 4 GKSL steady state over Q
Pell-rational witnesses for Model 1A global peak
nmax
H (p1 ; R)
Exact brackets for K = 1, 2, 3 ceilings & K = 3 witness
> 1.31
2
Conformer p2 doubling (> 1.99, < 2) & qmin
(R) → 2

ae79a1376320a4ac
1446a624488218fb
e8dcbf6552a5f1bf
87633365d2ddbcd1

C05
C06

15

58e6bbc920dc7d89
52473af210762bb3


ID

Verified Exact-Q Claim

SHA-256 Prefix

C07
C08

Exact K-star bright–dark balance over Q (K = 2, 3, 4)
Goldilocks peak witness (K = 3:
1.1716 →> 1.33 →< 1.01)
Model 2 Zeno notch 4 × 4√GKSL steady state over Q
√
& γϕcrit = 6 − 12
Golden-ratio Rnotch (1) = 5−1
2
100%-contrast notch witness (R = 104 :
0.499 →< 0.02 → 0.50)
All-N (N = 1..4) conformer breaking
N + 0.9 < |nH (pconf )| < N + 1
All-N (N = 1..5) fully bound pN witness beating N
Term-by-term Taylor coefficient check (k = 1..6) for
sinh(u) < u cosh(u)
max
Large-dephasing restoration
√ 0 < nH√ − 1 < R/4 → 0
Strict hierarchy 1 < 4 − 2 2 < 3 − 3 < 4/3 < 2

807d474fc0bb17b0
93cb770dee8a039d

C09
C10
C11
C12
C13
C14
C15
C16

4cf4bae1dfdfa3b0
941753143983a1f5
1a97cb2ee3006374
1356204f8c975c3a
80fa387d6a8e1844
dc0f2767f041c35e
162b4047e55fca68
44c40a5a236a1fbb

Manifest SHA-256: 61a1e950b498a8dcc39703341ae5e5e05f27b1654d78224c806f7b150f46677b.

References
[1] Archibald Vivian Hill. The possible effects of the aggregation of the molecules of haemoglobin
on its dissociation curves. Journal of Physiology, 40:iv–vii, 1910.
[2] Gilbert Smithson Adair. The hemoglobin system. VI. The oxygen dissociation curve of
hemoglobin. Journal of Biological Chemistry, 63(2):529–545, 1925.
[3] Jacques Monod, Jeffries Wyman, and Jean-Pierre Changeux. On the nature of allosteric
transitions: a plausible model. Journal of Molecular Biology, 12(1):88–118, 1965.
[4] Daniel E. Koshland, George Némethy, and David Filmer. Comparison of experimental binding
data and theoretical models in proteins containing subunits. Biochemistry, 5(1):365–385,
1966.
[5] Javier Estrada, Felix Wong, Angela DePace, and Jeremy Gunawardena. Information integration and energy expenditure in gene regulation. Cell, 166(1):234–244, 2016.
[6] Rosa Martínez-Corral, Kee-Myoung Nam, Angela H. DePace, and Jeremy Gunawardena. The
Hill function is the universal hopfield barrier for equilibrium gene regulation. Proceedings of
the National Academy of Sciences, 121(18):e2318329121, 2024.
[7] Felix Wong, Ariel Amir, and Jeremy Gunawardena. Energy-speed-accuracy relation in
complex networks for biological discrimination. Physical Review E, 98(1):012420, 2018.
[8] Jeremy A. Owen, Todd R. Gingrich, and Jordan M. Horowitz. Universal thermodynamic
bounds on nonequilibrium response with biochemical applications. Physical Review X,
10(1):011066, 2020.
[9] William Thomas Tutte. The dissection of equilateral triangles into equilateral triangles.
Mathematical Proceedings of the Cambridge Philosophical Society, 44(4):463–482, 1948.
[10] Jürgen Schnakenberg. Network theory of microscopic and macroscopic behavior of master
equation systems. Reviews of Modern Physics, 48(4):571–585, 1976.

16


[11] Lluis Eriksson. Non-commutative evolutionary dynamics: Lindbladian selection, quantum
eigen thresholds, and coherent escapes from evolutionary traps. AIRR.SCIENCE Preprint
ARR-2026-31HZQD7CW79MQ8ES, 2026.
[12] Lluis Eriksson. Non-commutative quantum kinetic proofreading: Breaking the hopfield–ninio
classical error floor via coherent quantum zeno discrimination. AIRR.SCIENCE Preprint
ARR-2026-5XW1JR6MZP9X98SA, 2026.
[13] Lluis Eriksson. Quantum chemical reaction network theory (q-crnt): Lindbladian deficiency, non-commutative detailed balance, and exceptional-point chemical oscillations.
AIRR.SCIENCE Preprint ARR-2026-0F7TWRXXRA9NNBTB, 2026.
[14] Dénes Petz. Monotone metrics on matrix spaces. Linear Algebra and its Applications,
244:81–96, 1996.
[15] Vittorio Gorini, Andrzej Kossakowski, and E. C. George Sudarshan. Completely positive
dynamical semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825,
1976.
[16] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.
[17] Baidyanath Misra and E. C. George Sudarshan. The Zeno’s paradox in quantum theory.
Journal of Mathematical Physics, 18(4):756–763, 1977.
[18] Martin B. Plenio and Susana F. Huelga. Dephasing-assisted transport: quantum networks
and biomolecules. New Journal of Physics, 10(11):113019, 2008.
[19] Patrick Rebentrost, Masoud Mohseni, Ivan Kassal, Seth Lloyd, and Alán Aspuru-Guzik.
Environment-assisted quantum transport. New Journal of Physics, 11(3):033003, 2009.
[20] Filippo Caruso, Alex W. Chin, Animesh Datta, Susana F. Huelga, and Martin B. Plenio.
Highly efficient energy excitation transfer in light-harvesting complexes: The fundamental
role of noise-assisted transport. Journal of Chemical Physics, 131(10):105106, 2009.

17
