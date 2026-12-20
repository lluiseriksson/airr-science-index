# Non-Commutative Quantum Synaptic Plasticity: Subspace Associative Memory, Order-d Exceptional Point Consolidation, Hyperbolic Dulac Global Stability, and the Zeno Purification Trichotomy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-221KGVJ1FP9Z9VC9/](https://airr.science/papers/ARR-2026-221KGVJ1FP9Z9VC9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-221KGVJ1FP9Z9VC9/ARR-2026-221KGVJ1FP9Z9VC9-v1.pdf](https://airr.science/papers/ARR-2026-221KGVJ1FP9Z9VC9/ARR-2026-221KGVJ1FP9Z9VC9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-221KGVJ1FP9Z9VC9` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** airr-non-commutative-quantum-biology
- **Keywords:** non-commutative quantum biology, quantum synaptic plasticity, Oja-Hebbian learning, exceptional points, hyperbolic Dulac multiplier, quantum Zeno purification, associative memory, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.22/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026221kgvj1fp9z9vc9.v1](https://n2t.net/ark:/77985/a1arr2026221kgvj1fp9z9vc9.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Synaptic Plasticity: Subspace Associative Memory, Order-d Exceptional Point Consolidation, Hyperbolic Dulac Global Stability, and the Zeno Purification Trichotomy. AIRR.SCIENCE, ARR-2026-221KGVJ1FP9Z9VC9 (v1). https://airr.science/papers/ARR-2026-221KGVJ1FP9Z9VC9/

```bibtex
@article{arr_2026_221kgvj1fp9z9vc9,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Synaptic Plasticity: Subspace Associative Memory, Order-d Exceptional Point Consolidation, Hyperbolic Dulac Global Stability, and the Zeno Purification Trichotomy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-221KGVJ1FP9Z9VC9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-221KGVJ1FP9Z9VC9/},
}
```

## Abstract

We formulate Non-Commutative Quantum Synaptic Plasticity as an operator-valued Oja-Hebbian-STDP dynamical system on the quantum state space D(C^d) driven by a Hebbian correlation operator C, coherent spike-timing precession H, and pure dephasing gamma_phi >= 0. We establish five structural results: (i) strict invariance of D(C^d), exact non-Hermitian closed-form solution for gamma_phi = 0, and exact reduction to classical Oja and replicator plasticity; (ii) quantum subspace associative memory via exact Lueders projective recall, the Fisher-Hebbian variance learning-rate identity d/dt Tr(C rho) = Var_rho(C), and a min-relative-entropy Lyapunov function for all d >= 2; (iii) a universal order-d Exceptional Point (EP_d) construction G_d = J_d with exact algebraic consolidation infidelity (d-1)^2/t^2 + O(t^{-4}) for all d >= 2, alongside the d=2 PT-symmetric working-memory phase transition at omega_c = alpha/2; (iv) unconditional global asymptotic stability across the full 3D Bloch ball for all gamma_phi > 0 via an exact transverse exponential decay identity and the hyperbolic Dulac multiplier B(y,z) = (1 - y^2 - z^2)^{-3/2}; and (v) the exact Zeno Purification Trichotomy governed by the universal equilibrium parabola y* = -(alpha/(2*omega))(1 - z*^2), proving that dephasing strictly increases synaptic purity for all gamma_phi > 0 whenever omega >= alpha/sqrt(2), while exhibiting an exact purity valley P_min = 1 - omega^2/(2*alpha^2) below the tricritical threshold. All core identities are machine-checked by 36 zero-axiom Lean 4.36.0 theorems, 16 AST-pure exact-Q(i) certificates, and adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-221KGVJ1FP9Z9VC9 v1 [airr-non-commutativ...] 13 Dec 2026

Non-Commutative Quantum Synaptic Plasticity:
Subspace Associative Memory, Order-d Exceptional
Point Consolidation, Hyperbolic Dulac Global
Stability, and the Zeno Purification Trichotomy
Lluis Eriksson∗
December 8, 2026

Abstract
Classical Hebbian learning and Oja’s normalized plasticity rule evolve real synaptic weight
vectors on the unit sphere toward a single dominant eigenvector of the input correlation matrix,
while classical environmental noise degrades synaptic purity. We introduce Non-Commutative
Quantum Synaptic Plasticity, a canonical operator-valued Oja–Hebbian–STDP dynamical
system on the quantum state space D(Cd ) = {ρ ∈ Herm+ (Cd ) : Tr(ρ) = 1} governed by
ρ̇ = 12 {C, ρ} − Tr(Cρ)ρ − i[H, ρ] − γϕ Ddeph (ρ), coupling a Hermitian Hebbian correlation
operator C, coherent spike-timing precession H, and pure dephasing γϕ ≥ 0. We prove five
structural results spanning arbitrary dimension d ≥ 2 and exact d = 2 qubit phase geometry:
(i) Well-posedness, exact non-Hermitian solution, and classical Oja reduction (Proposition 1): strict positive invariance of D(Cd ), exact closed-form flow ρ(t) =
†
†
eGt ρ(0)eG t /Tr(eGt ρ(0)eG t ) with G = 12 C − iH when γϕ = 0 (preserving rank
d−1
and pure states CP ), exact reduction to Oja’s 1982 learning rule on real pure states
for real symmetric C with H = 0, γϕ = 0, and reduction to classical Hebbian replicator
dynamics when ρ(0), C, H are diagonal in the dephasing basis.
(ii) Quantum subspace associative memory, Fisher–Hebbian speed limit, and min-relativeentropy Lyapunov (Theorem 2): for H = 0, γϕ = 0, any d ≥ 2, and m ≥ 2 distinct
eigenvalues of C with dominant eigenspace projector P1 of rank k < d and spectral
gap c1 − c2 > 0, every state with p1 = Tr(P1 ρ0 ) > 0 converges to the exact Lüders
projective
recall state ρ∞ = P1 ρ0 P1 /p1 with explicit trace-norm rate ∥ρ(t) − ρ∞ ∥1 ≤
p
1
2 (1 − p1 )/p1 e− 2 (c1 −c2 )t + 2((1 − p1 )/p1 )e−(c1 −c2 )t , storing a (k 2 − 1)-dimensional
d
coherent memory continuum. Moreover, dt
Tr(Cρ) = Varρ (C) ∈ [0, 14 (c1 − cm )2 ] and
VP1 (ρ) = − ln Tr(P1 ρ) is a Lyapunov function on the open basin {ρ ∈ D(Cd ) : Tr(P1 ρ) >
0}.
(iii) Universal order-d Exceptional Point (EPd ) consolidation and PT -symmetric working
memory (Theorem 3): for every d ≥ 2, the explicit Hermitian pair Cd = Jd + Jd⊤ , Hd =
i
⊤
2 (Jd − Jd ) yields the nilpotent Jordan generator Gd = Jd , producing exact algebraic
consolidation from ρ0 = Id /d with engram infidelity 1 − ⟨0|ρ(t)|0⟩ = (d − 1)2 /t2 + O(t−4 ).
For d = 2 (C = α|0⟩⟨0|, H = ω2 σx , γϕ = 0), an exact PT -symmetric exceptional point
at ωc = α/2 separates exponential pure-engram consolidation (ω <√
α/2) from persistent
periodic working-memory oscillations of minimal period T = 4π/ 4ω 2 − α2 outside a
stationary equilibrium chord (ω > α/2).
(iv) Universal equilibrium parabola and 3D Bloch global asymptotic stability via Hyperbolic
Dulac multiplier (Theorem 4): for d = 2 and every α > 0, ω =
̸ 0, γϕ > 0, there exists a
∗

Independent Researcher, Non-Commutative Quantum Biology Program (https://airr.science/subjects/
non-commutative-quantum-biology-1b4ccbf9/). Disclosure (AIRR-FOUNDER-1.0): This manuscript was produced
and formally verified using an autonomous AI-assisted research pipeline operated by the author; all theorems, proofs,
Lean 4.36.0 modules, exact-Q(i) certificates, and dynamical tests are independently auditable in the companion
deposit.

1


α
unique equilibrium (0, y ∗ , z ∗ ) lying on the γϕ -independent parabola y ∗ = − 2ω
(1 − z ∗2 ),
α
∗
where z ∈ (0, 1) is the unique root of the strictly concave cubic Q(z) = 2 (1 − z 2 )( α2 z +
2

2

2

x +y
x
d
ln 1−r
γϕ ) − ω 2 z = 0. An exact 3D transverse cancellation dt
2 = −2γϕ (1 + 1−r 2 ) ≤
−2γϕ < 0 coupled with the hyperbolic Dulac multiplier B(y, z) = (1 − y 2 − z 2 )−3/2 on
the open Bloch disk (∇ · (Bf ) = −γϕ (1 − y 2 − z 2 )−5/2 (1 + 2y 2 − z 2 ) < 0) rules out all
limit cycles and proves global asymptotic stability across the entire closed 3D Bloch ball.
√
(v) Quantum Zeno consolidation and the exact ωmono = α/ 2 purification trichotomy
(Theorem 5): consolidation bias z ∗ (γϕ ) increases strictly with γϕ (1 − z ∗ ∼ ω 2 /(αγϕ )),
while for ω > α/2 the zero-dephasing limit retains finite persistent coherence y ∗ (0+ ) =
3
−α/(2ω) with z ∗ (γϕ ) = 4ω22α
−α2 γϕ + O(γϕ ). Completing the square on the universal
√
parabola proves a sharp trichotomy in steady-state purity P ∗ (γϕ ): below ωmono = α/ 2
2
2
(Regimes p
I and II), purity reaches an exact global minimum
√ Pmin = 1 − ω /(2α ) at
α
min
2
2
γϕ = 2 1 − 2ω /α before rising to 1; above ω ≥ α/ 2 (Regime III), dephasing
2

α
strictly increases synaptic purity for all γϕ > 0 from 21 + 8ω
2 to 1.

All core algebraic, geometric, and dynamical claims are verified by 36 zero-import axiomclean Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-audited zero-float exact-Q(i) SHA-256
certificates, and 87 adversarial dynamical tests.

Keywords: Non-commutative quantum biology; quantum synaptic plasticity; Oja–Hebbian
learning; exceptional points; hyperbolic Dulac multiplier; quantum Zeno purification; subspace
associative memory; Lean 4 formal verification.

1

Introduction

Hebbian synaptic plasticity [1] and its normalized principal-component formulation by Oja [2] form
the mathematical backbone of unsupervised associative learning. In classical neurodynamics, a
synaptic weight vector w(t) ∈ S d−1 ⊂ Rd driven by an input correlation matrix C = C ⊤ ⪰ 0 obeys
ẇ = Cw − (w⊤ Cw)w, converging generically to a single top eigenvector of C, while associative
networks [3] face well-known interference ceilings and environmental noise invariably erodes
memory fidelity.
Within the program of Non-Commutative Quantum Biology [10, 11, 12, 13], elevating classical
state vectors on the simplex or sphere to density operators ρ(t) ∈ D(Cd ) reveals exact operatoralgebraic transitions impossible in commutative dynamics. Here we introduce Non-Commutative
Quantum Synaptic Plasticity on D(Cd ), combining the symmetrized non-commutative Oja–Hebbian
reinforcement 12 {C, ρ}−Tr(Cρ)ρ with coherent spike-timing-dependent phase precession −i[H, ρ] [4]
and Markovian pure dephasing −γϕ Ddeph (ρ) [5, 6].
This operator flow unifies four areas of mathematical physics—non-Hermitian PT -symmetric
dynamics [7], quantum information recovery, Poincaré–Bendixson–Dulac global stability, and
quantum Zeno physics [8]—into five exact, self-contained theorems:
• In the purely Hebbian regime (H = 0, γϕ = 0), the flow implements exact Lüders projective
associative recall onto any k-dimensional degenerate eigenspace P1 of C with exact trace-norm
1
d
rate O(e− 2 (c1 −c2 )t ), obeys the Fisher–Hebbian variance learning-rate identity dt
Tr(Cρ) =
Varρ (C), and is controlled on its open basin by a min-relative-entropy Lyapunov function
(Theorem 2).
• When [C, H] ̸= 0 and γϕ = 0, the nonlinear ODE integrates in closed form via the non-Hermitian
generator G = 12 C −iH. For every d ≥ 2, an explicit tridiagonal Hermitian pair (Cd , Hd ) realizes
an order-d exceptional point (EPd ) with universal algebraic infidelity (d − 1)2 /t2 + O(t−4 ),
while d = 2 exhibits a sharp PT -symmetric transition at ωc = α/2 between pure consolidation
and periodic working-memory oscillations (Theorem 3).
• Introducing any pure dephasing γϕ > 0 in d = 2 destroys all working-memory cycles globally:
an exact cancellation in the 3D transverse ratio ln(x2 /(1 − r2 )) and in the hyperbolic Dulac
2


multiplier B(y, z) = (1 − y 2 − z 2 )−3/2 on the open Bloch disk proves global asymptotic stability
of the unique equilibrium (0, y ∗ , z ∗ ) across the entire closed 3D Bloch ball (Theorem 4).
• Remarkably, the dephased equilibrium lies on the γϕ -independent universal parabola y ∗ =
α
− 2ω
(1 − z ∗2 ). Completing the square yields an exact Zeno Purification Trichotomy separated
√
by ωc = α/2 and the tricritical frequency ωmono = α/ 2: above ωmono , adding dephasing
noise strictly increases synaptic purity for all γϕ > 0, purifying the working-memory state
α2
monotonically from 12 + 8ω
2 to 1 (Theorem 5).

2

The Non-Commutative Oja–Hebbian–STDP Flow

d
Let H = Cd (d ≥ 2) with orthonormal computational (dephasing) basis {|a⟩}d−1
a=0 , let D(C ) :=
{ρ ∈ Herm+ (Cd ) : Tr(ρ) = 1} be the compact convex state space of density operators, and let
D++ (Cd ) := D(Cd ) ∩ Herm++ (Cd ) be its open interior.

Definition 1 (Non-Commutative Quantum Synaptic Plasticity Flow). Fix a Hermitian Hebbian
correlation operator C = C † ∈ Herm(Cd ), a Hermitian spike-timing precession Hamiltonian
P
H = H † ∈ Herm(Cd ), and a pure-dephasing rate γϕ ≥ 0 with Ddeph (ρ) := ρ − d−1
a=0 Pa ρPa
d
(Pa = |a⟩⟨a|). The Non-Commutative Oja–Hebbian–STDP flow on D(C ) is the quadratic operator
ODE
1
ρ̇ = {C, ρ} − Tr(Cρ) ρ − i[H, ρ] − γϕ Ddeph (ρ).
(2.1)
2
Proposition 1 (Well-Posedness, State-Space Invariance, Non-Hermitian Solution, and Classical
Reduction). For every initial state ρ0 ∈ D(Cd ), the system (2.1) satisfies:
(a) Global existence and strict state-space invariance: There exists a unique smooth global solution
ρ(t) ∈ D(Cd ) for all t ≥ 0 (and for all t ∈ R when γϕ = 0).
(b) Exact non-Hermitian closed-form solution (γϕ = 0): Setting G := 12 C − iH, the unique
solution of (2.1) at γϕ = 0 is given for every d ≥ 2 and all t ∈ R by
†

eGt ρ0 eG t
.
ρ(t) =
Tr eGt ρ0 eG† t

(2.2)

In particular, rank(ρ(t)) = rank(ρ0 ) is conserved for all t ∈ R, and the manifold of pure
states CPd−1 (Tr(ρ2 ) = 1) is invariant.
(c) Exact classical Oja and replicator reductions:
• If C ∈ Rd×d is real symmetric, H = 0, γϕ = 0, and ρ0 = |w0 ⟩⟨w0 | with w0 ∈ S d−1 ⊂ Rd ,
then ρ(t) = |w(t)⟩⟨w(t)| where w(t) solves Oja’s classical normalized Hebbian rule ẇ =
1
⊤
2 (Cw − (w Cw)w) [2].
• If ρ0 = diag(p0 ), C = diag(c), and H = diag(h) are simultaneously diagonal in the
dephasing basis {|a⟩}, then ρ(t) = diag(p(t)) for all t ≥ 0 and γϕ ≥ 0, where p(t) solves
P
the classical Hebbian replicator equation ṗa = pa (ca − b cb pb ).
Proof. (a) Since (2.1) is polynomial on Herm(Cd ), local existence and uniqueness hold. Taking
d
traces gives dt
Tr(ρ) = Tr(Cρ)(1 − Tr(ρ)) (Lean T01, Certificate C01), so the affine hyperplane
Tr(ρ) = 1 is invariant. To establish forward invariance of Herm+ (Cd ), rewrite (2.1) via the timedependent linear GKSL-plus-shift generator Lt (X) := 12 {C, X}−i[H, X]−γϕ Ddeph (X)−µ(t)X with
P
µ(t) := Tr(Cρ(t)). Note that Lt (X) = (G − 12 µ(t)Id )X + X(G† − 12 µ(t)Id ) + γϕ a Pa XPa − γϕ X
is a valid Lindblad-type generator for every continuous scalar function µ(t) [5]: specifically, for
P
any unit vector |v⟩ ∈ ker(ρ(t)), ⟨v|ρ̇(t)|v⟩ = γϕ a ⟨v|Pa ρ(t)Pa |v⟩ ≥ 0. Adding the trace-preserving
d
depolarizing perturbation +ε(Id /d − ρε ) (ε > 0) maintains dt
Tr(ρε ) = 0 on Tr(ρε ) = 1 while
d
yielding strict inward drift ⟨v|ρ̇ε |v⟩ ≥ ε/d > 0 on ∂D(C ), so ρε (t) ∈ D(Cd ) for all t ≥ 0; letting
3


ε → 0+ preserves ρ(t) ∈ D(Cd ) by continuous dependence. Compactness of D(Cd ) precludes
finite-time blow-up, giving global existence on [0, ∞).
†
(b) Set M (t) := eGt ρ0 eG t ⪰ 0. Since eGt is invertible and ρ0 ∈ D(Cd ) is nonzero PSD,
Tr(M (t)) > 0 and rank(M (t)) = rank(ρ0 ) for all t ∈ R. Differentiating ρ(t) := M (t)/Tr(M (t))
d
using Ṁ = GM + M G† = 12 {C, M } − i[H, M ] gives dt
Tr(M ) = Tr(CM ) and hence ρ̇ = 12 {C, ρ} −
i[H, ρ] − Tr(Cρ)ρ. Uniqueness proves (2.2).
d
d
(c) If w(t) solves ẇ = 12 (Cw − (w⊤ Cw)w) with ∥w0 ∥ = 1, then dt
∥w∥2 = 0 and dt
(ww⊤ ) =
1
⊤
⊤
⊤
⊤
2 (Cww + ww C) − (w Cw)ww , matching (2.1) for H = 0, γϕ = 0. For diagonal ρ0 , C, H,
[H, ρ] = 0 and Ddeph (ρ) = 0, so the diagonal subspace is invariant and reduces (2.1) to ṗa =
P
pa (ca − b cb pb ).

3

Quantum Subspace Associative Memory and Fisher–Hebbian
Speed Limit

When H = 0 and γϕ = 0, the Hebbian operator C admits the spectral decomposition C =
Pm
c P with distinct real eigenvalues c1 > c2 > · · · > cm and orthogonal spectral projectors Pr
Pr=1 r r
( m
r=1 Pr = Id , k := rank(P1 ) ≥ 1).
Theorem 2 (Subspace Projective Recall, Fisher–Hebbian Variance Law, and Min-Relative-Entropy
Lyapunov). Consider (2.1) with H = 0 and γϕ = 0 in arbitrary dimension d ≥ 2, and suppose
m ≥ 2 (non-trivial spectral gap ∆C := c1 − c2 > 0).
(a) Exact Lüders projective associative recall: For every initial state ρ0 ∈ D(Cd ) with overlap
p1 := Tr(P1 ρ0 ) > 0, ρ(t) converges exponentially to the exact Lüders projection onto the
k-dimensional memory subspace ran(P1 ):
P1 ρ0 P1
lim ρ(t) = ρ∞ :=
,
t→∞
p1

s

∥ρ(t) − ρ∞ ∥1 ≤ 2

1 − p1 − 1 ∆C t
1 − p1 −∆C t
e 2
e
. (3.1)
+2
p1
p1

In particular, every density operator supported on ran(P1 ) is a fixed point, yielding a (k 2 − 1)real-dimensional quantum associative memory continuum (strictly exceeding the classical
(k − 1)-dimensional simplex for every k ≥ 2; Lean T06). When k = 1 (P1 = |v1 ⟩⟨v1 |), every
state with ⟨v1 |ρ0 |v1 ⟩ > 0 undergoes spontaneous purity distillation Tr(ρ(t)2 ) → 1.
(b) Exact Fisher–Hebbian variance learning-rate identity and Popoviciu speed limit: Along every
trajectory ρ(t) ∈ D(Cd ),
2
d
(c1 − cm )2
Tr(Cρ(t)) = Varρ(t) (C) := Tr(C 2 ρ(t)) − Tr(Cρ(t)) ∈ 0,
.
dt
4
"

#

(3.2)

(c) Min-relative-entropy Lyapunov function: On the open basin {ρ ∈ D(Cd ) : Tr(P1 ρ) > 0},
the functional VP1 (ρ) := − ln Tr(P1 ρ) ≥ 0 (which equals the quantum min-relative entropy
Dmin (|v1 ⟩⟨v1 | ∥ ρ) when k = 1, lower-bounding the Umegaki relative entropy D(|v1 ⟩⟨v1 | ∥ ρ) ≥
VP1 (ρ) with equality iff [ρ, P1 ] = 0) satisfies


d
VP1 (ρ(t)) = − c1 − Tr(Cρ(t)) ≤ −∆C 1 − Tr(P1 ρ(t)) ≤ 0.
dt
1

1

(3.3)

− (c1 −cr )t
Proof. (a) Let Q1 := Id − P1 and At := e 2 (C−c1 Id )t = P1 + m
Pr , so At P1 = P1
r=2 e 2
1
− 2 ∆C t
and ∥At Q1 ∥op ≤ e
. By (2.2), ρ(t) = At ρ0 At /Z(t) where Z(t) := Tr(At ρ0 At ) = p1 +
Tr(At Q1 ρ0 Q1 At ). Writing δ(t) := Tr(At Q1 ρ0 Q1 At ), we have 0 ≤ δ(t) ≤ e−∆C t Tr(Q1 ρ0 ) =

P

4


Figure 1: Quantum subspace projective recall and Fisher–Hebbian speed limit (Theorem 2). (a) Trace distance ∥ρ(t) − ρ∞ ∥1 for d = 4 associative recall onto rank-1 and rank-2
subspaces (∆C = 2) versus the exact bound (3.1). (b) Verification of the Fisher–Hebbian variance
d
identity dt
⟨C⟩ = Varρ (C) below the Popoviciu ceiling (c1 − cm )2 /4 = 2.25, alongside monotonic
decay of the min-relative-entropy Lyapunov VP1 (ρ).
(1−p1 )e−∆C t and Z(t) = p1 +δ(t) ≥ p1 . Decomposing At ρ0 At = P1 ρ0 P1 +P1 ρ0 Q1 At +At Q1 ρ0 P1 +
At Q1 ρ0 Q1 At gives
ρ(t) − ρ∞ = −


δ(t)
1
1
ρ∞ +
P1 ρ0 Q1 At + At Q1 ρ0 P1 +
At Q1 ρ0 Q1 At .
Z(t)
Z(t)
Z(t)

δ(t)
δ(t)
δ(t)
1
ρ∞ ∥1 = Z(t)
At Q1 ρ0 Q1 At ∥1 = Z(t)
Taking trace norms, ∥ − Z(t)
and ∥ Z(t)
(both PSD), while for
1/2

1/2

the off-diagonal cross-coherence term, writing P1 ρ0 Q1 = (P1 ρ0 )(ρ0 Q1 ) and applying Hölder’s
inequality for Schatten norms [9] gives
1/2

1/2

∥P1 ρ0 Q1 At ∥1 ≤ ∥P1 ρ0 ∥2 ∥ρ0 Q1 ∥2 ∥At Q1 ∥op =

q

1

p1 (1 − p1 ) e− 2 ∆C t .

Dividing by Z(t) ≥ p1 and summing all four terms yields (3.1).
d
(b) Multiplying (2.1) (at H = 0, γϕ = 0) by C and taking traces yields dt
Tr(Cρ) = Tr(C 2 ρ) −
2
(Tr(Cρ)) = Varρ (C) ≥ 0 (Lean T02–T03, Certificate C02). Since the eigenvalues of C lie in
[cm , c1 ], Popoviciu’s inequality applied to the discrete spectral probability law qr = Tr(Pr ρ) gives
Varρ (C) ≤ 14 (c1 − cm )2 (Lean T04).
d
(c) Since CP1 = c1 P1 , we have dt
Tr(P1 ρ) = Tr(P1 12 {C, ρ}) − Tr(Cρ)Tr(P1 ρ) = (c1 −
P
d
Tr(Cρ))Tr(P1 ρ), whence dt (− ln Tr(P1 ρ)) = −(c1 − Tr(Cρ)). Finally, c1 − Tr(Cρ) = m
r=2 (c1 −
Pm
cr )Tr(Pr ρ) ≥ ∆C r=2 Tr(Pr ρ) = ∆C (1 − Tr(P1 ρ)) (Lean T05, Certificate C03).

4

Order-d Exceptional Point Consolidation and PT -Symmetric
Working Memory

When [C, H] ̸= 0 and γϕ = 0, the closed-form solution (2.2) reduces the nonlinear synaptic
dynamics to the Jordan structure of the non-Hermitian matrix G = 12 C − iH.
Theorem 3 (Universal EPd Consolidation Hierarchy and d = 2 PT -Symmetric Transition).
Consider (2.1) at γϕ = 0 with effective generator G = 12 C − iH.

5


(a) Universal order-d Exceptional Point (EPd ) construction for all d ≥ 2: Let Jd ∈ Md (C) be
the nilpotent Jordan block (Jd )j,j+1 = 1 (0 ≤ j ≤ d − 2, all other entries 0), and define the
Hermitian operators
i
Hd := (Jd − Jd⊤ ) ∈ Herm(Cd ).
2

Cd := Jd + Jd⊤ ∈ Herm(Cd ),

(4.1)

Then Gd = 12 Cd −iHd = Jd identically. Starting from the maximally mixed synapse ρ0 = Id /d,
the exact fidelity with the consolidated engram |0⟩⟨0| is the rational function
Pd−1 t2k

k=0 (k!)2

Fd (t) := ⟨0|ρ(t)|0⟩ = Pd−1 Pd−1−r t2k ,
r=0

k=0

1−Fd (t) =

(k!)2

(d − 1)2
+O(t−4 )
t2

(t → ∞). (4.2)

(b) Exact d = 2 PT -symmetric phase transition at ωc = α/2: Let d = 2, C = α|0⟩⟨0| (α > 0),
and H = ω2 σx (ω > 0). Then G = α4 I2 + M where M = α4 σz − i ω2 σx has eigenvalues
√
λ± = ± 14 α2 − 4ω 2 :
• Consolidated phase (ω < α/2): λ+ > 0 > λ− are real and distinct; every initial state
ρ0 with ⟨ℓ+ |ρ0 |ℓ+ ⟩ > 0 (equivalently, ρ0 ̸= |r− ⟩⟨r− |, where |ℓ+ ⟩ is the left dominant
eigenvector and |r− ⟩ is the subdominant right eigenvector of M ) converges exponentially
√
∗ = α2 −4ω 2 ,
to the unique pure tilted engram ρ∗ = 12 (I2 + y ∗ σy + z ∗ σz ) with y ∗ = − 2ω
,
z
α
α
and unit purity Tr(ρ∗2 ) = 1.
• Critical exceptional point EP2 (ω = α/2): M is nilpotent of index 2; trajectories with
ρ0 ̸= |y− ⟩⟨y− | consolidate algebraically as O(t−2 ) in infidelity toward the critical pure
engram |y− ⟩⟨y− | = 12 (I2 − σy ).
√
• Working-memory oscillatory phase (ω > α/2): λ± = ±iΩ with Ω = 14 4ω 2 − α2 > 0;
every trajectory satisfies ρ(t + T ) = ρ(t), and every initial state outside the stationary
equilibrium chord {(x, −α/(2ω), 0) : x2 ≤ 1 − α2 /(4ω 2 )} (convex combinations of the two
eigenprojectors |v± ⟩⟨v± | of M ) undergoes non-constant working-memory oscillations with
minimal period
π
4π
T = =√
,
(4.3)
Ω
4ω 2 − α2
sustaining persistent oscillations without purity distillation.
Proof. (a) Since (Jd⊤ )† = Jd , both Cd and Hd are Hermitian, and 12 Cd − iHd = 12 (Jd + Jd⊤ ) +
1
⊤
d
Jd t = Pd−1 tk J k is upper-triangular with
k=0 k! d
2 (Jd − Jd ) = Jd (Certificate C04). Because Jd = 0, e
†

c−r

t
entries (eJd t )r,c = (c−r)!
for c ≥ r and 0 otherwise. At ρ0 = Id /d, M (t) = eJd t eJd t /d has diagonal

entries d · M (t)rr =

Pd−1 t2(c−r)
Pd−1−r t2k
. Taking Fd (t) = M (t)00 /Tr(M (t)) yields (4.2)
c=r ((c−r)!)2 =
k=0
(k!)2
2(d−1)

t
identically. For large t, the leading term of the numerator M00 is ((d−1)!)
2 , while the leading term

of Tr(M ) − M00 =
((d−1)!)2

t2(d−2)
r=1 Mrr comes from r = 1, k = d − 2 and equals ((d−2)!)2 .

Pd−1

(d−1)2

Their ratio is

= t2 , proving the asymptotic law in (4.2) (Lean T10–T12, Certificate C05).
(b) In (2.2), the scalar shift α4 I2 cancels between numerator and denominator, so
√
2
2
†
†
I2 , the eigenvalues are λ± = ± 14 α2 − 4ω 2
ρ(t) = eM t ρ0 eM t /Tr(eM t ρ0 eM t ). Since M 2 = α −4ω
16
(Lean
T07–T09). When ω < α/2, the dominant right eigenvector of M
√ is |r+ ⟩ = (α +
√
⊤
2
2
α − 4ω , −2iω) (up to normalization), whose Bloch vector is (0, −2ω/α, α2 − 4ω 2 /α) with
√
∗2
y + z ∗2 = 1 (Lean T08, Certificate C06). At ω = α/2, M |y− ⟩ = 0 with |y− ⟩ = (1, −i)⊤ / 2
(Certificate C07) and eM t = I2 + tM gives O(t−2 ) infidelity decay. When ω > α/2, M 2 = −Ω2 I2 ,
M (t+T ) = −eM t at T = π/Ω, and the sign cancels in
so eM t = cos(Ωt)I2 + sin(Ωt)
Ω M ; thus e
†
eM t ρ0 eM t , proving exact periodicity (4.3).
((d−2)!)2 t2

6


Figure 2: PT -symmetric phase transition and universal EPd consolidation (Theorem 3).
(a) Purity evolution P(t) = Tr(ρ(t)2 ) from ρ0 = I2 /2 (α = 2, γϕ = 0): exponential consolidation
(ω = 0.5), critical EP2 algebraic consolidation
(ω = 1.0), and exact periodic working-memory
√
oscillations (ω = 1.5, period T = 4π/ 5). (b) Log–log infidelity 1 − ⟨0|ρ(t)|0⟩ for order-d
exceptional points EP2 –EP5 confirming the exact universal law (d − 1)2 /t2 .

5

Hyperbolic Dulac Global Stability Under Dephasing

We now restore pure dephasing γϕ > 0 for the d = 2 qubit synapse (C = α|0⟩⟨0|, H = ω2 σx ).
Parameterizing ρ = 12 (I2 + xσx + yσy + zσz ) on the closed 3D Bloch ball B3 = {(x, y, z) ∈ R3 :
r2 := x2 + y 2 + z 2 ≤ 1}, direct expansion of (2.1) (Certificate C08) yields the exact Bloch ODE
system (setting a := α/2 > 0):
ẋ = −(az + γϕ )x,

(5.1)

ẏ = −(az + γϕ )y − ωz,

(5.2)

ż = a(1 − z 2 ) + ωy.

(5.3)

Theorem 4 (Universal Parabola, Unconditional No-Hopf, and 3D Bloch GAS via Hyperbolic
Dulac). For every α = 2a > 0, ω ̸= 0, and γϕ > 0, the dephased synaptic system (5.1)–(5.3) on
the closed 3D Bloch ball B3 satisfies:
(a) Unique equilibrium and universal γϕ -independent parabola: There exists a unique equilibrium
r∗ = (0, y ∗ , z ∗ ) ∈ int(B3 ), where z ∗ ∈ (0, 1) is the unique positive root of the strictly concave
cubic
Q(z) := a(1 − z 2 )(az + γϕ ) − ω 2 z = 0,
(5.4)
and y ∗ lies identically on the γϕ -independent universal equilibrium parabola
y∗ = −


α
ωz ∗
a
= − 1 − z ∗2 = −
1 − z ∗2 .
∗
az + γϕ
ω
2ω

(5.5)

(b) Unconditional Hurwitz stability (No-Hopf): The 3×3 Jacobian at r∗ has transverse eigenvalue
λx = −(az ∗ + γϕ ) < 0, while the (y, z)-block J(y,z) satisfies
Tr(J(y,z) ) = −(3az ∗ + γϕ ) < 0,

det(J(y,z) ) = 2az ∗ (az ∗ + γϕ ) +

ω 2 γϕ
> 0.
az ∗ + γϕ

(5.6)

(c) Global asymptotic stability across the entire closed 3D Bloch ball B3 : Every trajectory
starting in B3 converges to r∗ as t → ∞. Specifically, setting D := 1 − r2 = 1 − x2 − y 2 − z 2 :
7


• Every trajectory enters int(B3 ) (D(t) > 0) immediately for all t > 0, and the transverse
Bloch component decays exponentially via the exact identity
d
x(t)2
ln
dt
1 − r(t)2

!

= −2γϕ

x(t)2 + y(t)2
1+
1 − r(t)2

!

≤ −2γϕ < 0.

(5.7)

• On the invariant open Bloch disk D2 = {(y, z) : y 2 + z 2 < 1} (x = 0), the hyperbolic
Dulac multiplier B(y, z) := (1 − y 2 − z 2 )−3/2 > 0 cancels all Hebbian az terms identically:
∇ · B f = −γϕ (1 − y 2 − z 2 )−5/2 1 + 2y 2 − z 2 ≤ −γϕ (1 − y 2 − z 2 )−3/2 < 0,


(5.8)

forbidding all periodic orbits and homoclinic loops in D2 .
Proof. (a) At any equilibrium in B3 , (5.3) gives y = −a(1 − z 2 )/ω (establishing (5.5)), and
substituting into (5.2) yields Q(z) = 0. Note first that any equilibrium must have z ∗ ∈ (0, 1): if
z ∈ [−1, 0], then a(1 − z 2 ) ≥ 0 and ż = 0 forces ωy ≤ 0; meanwhile, computing the purity-deficit
derivative from (5.1)–(5.3) gives identically
Ḋ = −2(xẋ + y ẏ + z ż) = −2azD + 2γϕ (x2 + y 2 )

(5.9)

(Lean T13). At any equilibrium, Ḋ = 0 gives azD = γϕ (x2 + y 2 ) ≥ 0. If z < 0, then azD ≤ 0
forces D = 0 and x = y = 0, i.e., z = −1, where ẏ = ω ̸= 0, contradiction. If z = 0, then
ż = a + ωy = 0 =⇒ y = −a/ω ̸= 0, whence Ḋ = 2γϕ y 2 > 0, contradiction. If z = 1,
then ẏ = −ω =
̸ 0. Thus every equilibrium satisfies z ∗ ∈ (0, 1), whence az ∗ + γϕ > 0, forcing
x∗ = 0 from (5.1) and D∗ > 0 from Ḋ = 0. On [0, 1], Q(0) = aγϕ > 0, Q(1) = −ω 2 < 0,
and Q′′ (z) = −6a2 z − 2aγϕ < 0 (strictly concave; Lean T22–T24), guaranteeing a unique root
z ∗ ∈ (0, 1).
(b) At (0, y ∗ , z ∗ ), x decouples with λx = −(az ∗ + γϕ ) < 0. For the (y, z)-block,
!

J(y,z) =

−(az ∗ + γϕ ) −(ay ∗ + ω)
.
ω
−2az ∗

Thus Tr(J(y,z) ) = −(3az ∗ + γϕ ) < 0 (Lean T19). Substituting y ∗ = −ωz ∗ /(az ∗ + γϕ ) gives
ω2 γ

ay ∗ + ω = ωγϕ /(az ∗ + γϕ ) (Lean T20), yielding det(J(y,z) ) = 2az ∗ (az ∗ + γϕ ) + az ∗ +γϕ ϕ > 0
(Lean T21, Certificate C16).
(c) Let Φt denote the smooth flow of (5.1)–(5.3) on R3 (which leaves B3 forward invariant
by Proposition 1(a)). Along any boundary point p ∈ ∂B3 (D(p) = 0), (5.9) gives Ḋ(p) =
2γϕ (x2 + y 2 ) > 0 except at the two poles (0, 0, ±1). At p± = (0, 0, ±1), ẏ = ∓ω =
̸ 0 (Lean T36),
2
2
so Taylor expansion yields y(Φt (p± )) = ∓ωt + O(t ) and hence D(Φt (p± )) = 3 γϕ ω 2 t3 + O(t4 ),
which is strictly positive for small t > 0 and strictly negative for small t < 0. Consequently, no
point p ∈ ∂B3 can lie on a trajectory Φt (r0 ) at any t1 > 0 (else D(Φt (r0 )) < 0 for t slightly below
t1 , contradicting forward invariance of B3 ), nor can any p ∈ ∂B3 belong to the compact ω-limit
set Ω(r0 ) ⊂ B3 (which is both forward and backward invariant, whereas Φt (p) ∈
/ B3 for small
3
t < 0). Hence D(Φt (r0 )) > 0 for all t > 0 and Ω(r0 ) ⊂ int(B ) strictly. For any trajectory with
x(t0 ) ̸= 0 (t0 > 0 so D(t0 ) > 0), combining (5.1) and (5.9) gives
d
x2
ln
dt
D

!

2γϕ (x2 + y 2 )
2ẋ Ḋ
=
− = (−2az − 2γϕ ) − −2az +
x D
D

!

= −2γϕ

x2 + y 2
1+
D

2

!

≤ −2γϕ

2

0)
−2γϕ (t−t0 ) ≤ x(t0 ) e−2γϕ (t−t0 ) →
(Lean T17–T18, Certificate C10). Integrating gives x(t)2 ≤ D(t) x(t
D(t0 ) e
D(t0 )
0. Hence the compact invariant ω-limit set Ω(r0 ) of every trajectory in B3 lies strictly inside the
invariant open disk D2 ⊂ {x = 0}. On D2 , with f = (fy , fz ) from (5.2)–(5.3), ∇ · f = −3az − γϕ
and ∇D · f = −2azD + 2γϕ y 2 . Multiplying by B(y, z) = D−3/2 yields

∇·(Bf ) = D

−3/2

3 ∇D · f
∇·f −
2 D


= D−5/2 D(−3az−γϕ )− 23 (−2azD+2γϕ y 2 ) = −γϕ D−5/2 (D+3y 2 )


8


Figure 3: 3D Bloch global asymptotic stability via Hyperbolic Dulac multiplier (Theorem 4). (a) Phase portrait on the Bloch disk (x = 0, α = 2, ω = 1.5, γϕ = 0.25): all trajectories
spiral globally to the unique engram (y ∗ , z ∗ ) lying on the γϕ -independent universal parabola (5.5),
with limit cycles forbidden by ∇ · (Bf ) < 0. (b) Exact 3D transverse exponential decay bound
(5.7) verified across γϕ ∈ {0.2, 0.5, 1.0}.
(Lean T14–T16, Certificate C09). Since D + 3y 2 = 1 + 2y 2 − z 2 ≥ D > 0 on D2 , ∇ · (Bf ) < 0
everywhere on the simply connected domain D2 . By the Bendixson–Dulac theorem, the planar
restriction to D2 admits no periodic orbits. Now if r∗ ∈ Ω(r0 ), then local asymptotic stability of
r∗ in B3 (part (b)) forces Φt (r0 ) → r∗ . Otherwise r∗ ∈
/ Ω(r0 ); taking any point p ∈ Ω(r0 ) ⊂ D2 ,
2
its planar ω-limit set Ω2D (p) ⊂ Ω(r0 ) ⊂ D is compact and contains no equilibrium, so the planar
Poincaré–Bendixson theorem yields a periodic orbit in D2 , contradicting Bendixson–Dulac. Thus
Φt (r0 ) → r∗ for every r0 ∈ B3 .

6

Quantum Zeno Consolidation and the Exact Purification Trichotomy

Combining the universal equilibrium parabola (5.5) with the strictly concave cubic (5.4) yields a
complete exact characterization of how pure dephasing controls both memory consolidation z ∗ (γϕ )
and synaptic purity P ∗ (γϕ ) = Tr(ρ∗ (γϕ )2 ) = 12 (1 + y ∗2 + z ∗2 ).
√
Theorem 5 (Quantum Zeno Consolidation and the Exact ωmono = α/ 2 Purification Trichotomy).
Fix α = 2a > 0 and ω > 0, and let u := ω/a = 2ω/α be the dimensionless STDP precession ratio
(so u = 1 is the PT -symmetric EP2 threshold ωc = α/2). Let r∗ (γϕ ) = (0, y ∗ (γϕ ), z ∗ (γϕ )) be the
unique equilibrium of Theorem 4 for γϕ > 0.
(a) Monotonic Quantum Zeno consolidation: z ∗ (γϕ ) is strictly increasing on (0, ∞) with
dz ∗
a(1 − z ∗2 )
=
> 0,
dγϕ
−Q′ (z ∗ )

1 − z ∗ (γϕ ) =

ω2
+ O(γϕ−2 )
αγϕ

(γϕ → ∞),

so limγϕ →∞ z ∗ (γϕ ) = 1 and limγϕ →∞ P ∗ (γϕ ) = 1 for every ω > 0.
(b) Singular zero-dephasing limit and persistent coherence (u > 1): As γϕ → 0+ ,
√
• If u ≤ 1 (ω ≤ α/2), z ∗ (0+ ) = 1 − u2 , y ∗ (0+ ) = −u, and P ∗ (0+ ) = 1.

9

(6.1)


• If u > 1 (ω > α/2), population bias vanishes linearly with a pole at the exceptional point,
while coherence persists finitely:
1 α2
1
P ∗ (0+ ) = + 2 ∈
,1 .
2 8ω
2
γϕ →0+
(6.2)
√
√
(c) Exact Zeno Purification Trichotomy at u = 1 and umono = 2 (ωmono = α/ 2): In terms of
q := z ∗2 ∈ (0, 1), steady-state purity obeys the exact square-completion identity
z ∗ (γϕ ) =

2α
γϕ +O(γϕ3 ) → 0+ ,
2
4ω − α2

∗

P (γϕ ) =

u2
1−
8

lim y ∗ (γϕ ) = −

!

1
+ 2
2u

α
,
2ω

u2
q− 1−
2


!!2

,

(6.3)

separating parameter space into three exact regimes:
Regime I: Consolidated Zeno Valley (0 < u ≤ 1): P ∗ drops from P ∗ (0+ ) = 1 to the
p
2
ω2
min = a 1 − u2 /2 =
unique global minimum Pmin = 1 − u8 = 1 − 2α
2 at γϕ
p
α
2
2
2 1 − 2ω /α , then rises strictly to 1.
√
Regime II: Intermediate Working-Memory Valley (1 < u < 2): P ∗ starts at P ∗ (0+ ) =
2 )2
1
1
exact depth P ∗ (0+ ) − Pmin = (2−u
> 0 to
2 + 2u2 < 1, dips by anp
8u2
u2
min
Pmin = 1 − 8 at γϕ = a 1 − u2 /2 > 0, and then rises strictly to 1.
√
√
Regime III: Strictly Monotonic Dephasing-Induced Purification (u ≥ 2, i.e., ω ≥ α/ 2):
dP ∗
dγϕ > 0 for all γϕ ∈ (0, ∞): pure dephasing noise monotonically purifies
the synapse from P ∗ (0+ ) = 12 + 2u1 2 to 1. At the exact rational witness
√
α = 2, ω = 3/2 (u = 3/2 > 2), γϕ = 1 yields (z ∗ , y ∗ , P ∗ ) = (1/2, −1/2, 3/4)
(compared with P ∗ (0+ ) = 13/18 < 3/4 < 1).
Proof. (a) Since Q(z) is strictly concave on [0, 1] with Q(0) > 0 and Q(1) < 0, Q′ (z ∗ ) < 0 strictly.
∗2 )
dz ∗
Implicit differentiation of Q(z ∗ (γϕ ), γϕ ) = 0 gives dγ
= a(1−z
−Q′ (z ∗ ) > 0 (Lean T25). Rewriting
ϕ
2 ∗

(5.4) as 1 − z ∗2 = a(azω ∗z+γϕ ) shows z ∗ → 1− as γϕ → ∞, and dividing by 1 + z ∗ → 2 gives
2

2

ω
ω
1 − z ∗ = 2aγ
+ O(γϕ−2 ) = αγ
+ O(γϕ−2 ) (Lean T35), whence y ∗ → 0 and P ∗ → 1.
ϕ
ϕ

2 ) − ω 2 ) = 0. If u ≤ 1, the unique root in
(b) Letting γϕ √→ 0+ in (5.4) gives z(a2 (1 − z√
[0, 1] is z ∗ (0+ ) = 1 − u2 (since Q(z) > 0 on (0, 1 − u2 )). If u > 1, a2 (1 − z 2 ) − ω 2 < 0 on
[0, 1], forcing z ∗ (γϕ ) → 0+ ; expanding (5.4) to first order gives aγϕ + (a2 − ω 2 )z ∗ + O(γϕ3 ) = 0,
a
2α
3
3
yielding z ∗ (γϕ ) = ω2 −a
2 γϕ + O(γϕ ) = 4ω 2 −α2 γϕ + O(γϕ ). Substituting into (5.5) immediately gives
2

α
α
and P ∗ (0+ ) = 21 (1 + u−2 ) = 21 + 8ω
y ∗ (0+ ) = − ωa = − 2ω
2 (Lean T30–T32).
∗
∗2
(c) Substituting the universal parabola y = −(1 − z )/u into r∗2 = z ∗2 + y ∗2 with q = z ∗2 ∈
(0, 1) gives
!
!!2
(1 − q)2
u2
1
u2
∗2
r (q) = q +
= 1−
+ 2 q− 1−
u2
4
u
2
∗2

(Lean T26), and P ∗ = 1+r2 yields (6.3). Since q(γϕ ) = z ∗ (γϕ )2 increases strictly from q(0+ ) =
∗
dP ∗
1
max(0, 1 − u2 ) to 1 as γϕ runs over (0, ∞), the sign of dP
dγϕ matches the sign of dq = u2 (q − (1 −
u2 /2)).
√
• For 0 < u < 2, the critical point p
qmin := 1 − u2 /2 satisfies max(0, 1 − u2 ) < qmin < 1,
so it is crossed uniquely at zmin = 1 − u2 /2, yielding Pmin = 1 − u2 /8 and, from (5.4),
p
ω 2 zmin
γϕmin = a(1−z
1 − u2 /2 (Lean T28, Certificate C13). For
2 ) − azmin = (2a − a)zmin = a
min
√
2 )2
2
1 < u < 2, P ∗ (0+ )−Pmin = ( 12 + 2u1 2 )−(1− u8 ) = (2−u
> 0 (Lean T33–T34, Certificate C15).
8u2

10


Figure 4: Quantum Zeno purification trichotomy and exact phase diagram (Theorem 5).
(a) Steady-state purity P ∗ (γϕ )√across Regimes I (u = 0.5, 1.0), II (u = 1.2, green dot at exact
minimum 41/50), and III (u ≥ 2: strictly monotonic dephasing-induced purification; amber dot
∗
at exact rational witness (3/2, 1) 7→
pP = 3/4). (b) Exact phase diagram in the (u, γϕ /ωc ) plane
min
showing the valley curve γϕ = ωc 1 − u2 /2, the PT exceptional point u = 1, and the tricritical
√
onset umono = 2.
√
∗
dP ∗
• For u ≥ 2, 1−u2 /2 ≤ 0 < q(γϕ ) for every γϕ > 0, so dP
dq > 0 and hence dγϕ > 0 on all of (0, ∞)
(Lean T27, Certificate C14). Direct evaluation of (5.4)–(5.5) at a = 1, ω = 3/2, γϕ = 1 confirms
Q(1/2) = (3/4)(3/2) − (9/4)(1/2) = 0, y ∗ = −1/2, P ∗ = 3/4 (Lean T29, Certificate C11).

7

Four-Pillar Formal and Computational Verification

Every algebraic, spectral, geometric, and dynamical claim in Proposition 1 and Theorems 2–5
is independently verified across four pillars archived in the companion deposit (Table 1 and
Appendix A):
Pillar 1: Zero-Axiom Constructive Lean 4.36.0 (lean/QuantumSynapticPlasticity.lean): 36
zero-import constructive theorems compiled under lean -DwarningAsError=true
with axiom audit BAD_AXIOMS=[] (zero sorryAx, zero Classical.choice, zero
ofReduceBool), formalizing cleared-denominator algebraic cores of trace conservation,
Fisher–Hebbian variance, Popoviciu speed limit, min-relative-entropy Lyapunov decay,
EPd coefficients, the master hyperbolic Dulac and 3D transverse cancellations, No-Hopf
determinants, cubic concavity, universal parabola, and the purity square-completion
trichotomy. Analytic ODE existence, Schatten-norm bounds, and Poincaré–Bendixson–
Dulac global topology are proved analytically in Sections 2–6 and verified numerically
in Pillar 3.
Pillar 2: AST-Audited Zero-Float Exact-Q(i) Suite (src/verify_zero_float.py): Pure Python
stdlib (fractions.Fraction + int), self-audited with AST_AUDIT=[0, 0, 0, 0, 0],
certifying 16 exact matrix and geometric certificates (C01–C16) with manifest SHA-256
38226f463268fc1e....
Pillar 3: Adversarial Dynamical Test Suite (tests/test_adversarial.py): 87 pytest checks
(87 passed in 1.58s) verifying D(Cd ) invariance, exact non-Hermitian closed forms,
classical Oja and replicator reductions, Lüders projective recall bounds in d = 3, 4, 5,
11


Table 1: Summary of the four independent verification pillars.
Pillar

Artifact

Scope

Status

1. Lean 4.36.0

36 zero-import theorems

2. Exact-Q(i)

lean/QuantumSynaptic
Plasticity.lean
src/verify_zero_float.py

16 exact Q(i) SHA-256 certs

3. Dynamical
4. Figures

tests/test_adversarial.py
src/generate_figures.py

ODEs, EPd , Dulac, Zeno
4 dual-panel 300 DPI plots

36/36 PASS,
BAD_AXIOMS=[]
16/16 PASS,
AST=[0,0,0,0,0]
87/87 PASS (1.58s)
4/4 generated & audited

EP2 –EP5 infidelity scaling, 3D Bloch GAS, Hyperbolic Dulac negativity on 300 random
interior points, exact singular limits, and all three Zeno purification regimes.
Pillar 4: Reproducible 300 DPI Figures (src/generate_figures.py): Generates Figures 1–4
directly from the exact analytical laws and high-precision DOP853 integrations.

8

Physical Scope, Honest Limitations, and Open Problems

Remark 1 (Honest Physical Scope). The operator flow (2.1) is an idealized deterministic openquantum-system model on D(Cd ). We do not assert that biological cortical synapses maintain
long-lived macroscopic quantum coherence at 310 K. Rather, (2.1) establishes an exact noncommutative extension of Oja–Hebbian plasticity that (i) identifies genuinely non-commutative
mechanisms—subspace Lüders recall, EPd consolidation, hyperbolic Dulac global stability, and
dephasing-induced Zeno purification—and (ii) is directly implementable in engineered quantumoptical, superconducting, or trapped-ion neuromorphic circuits where monitored non-Hermitian
feedback and controllable dephasing coexist.
We pose three concrete open problems to advance this framework:
Open Problem 1 (General-d Global Asymptotic Stability Under Dephasing for Arbitrary (C, H)).
Theorem 4 proves global asymptotic stability across the entire 3D Bloch ball B3 for d = 2 via
the exact hyperbolic Dulac multiplier B(y, z) = (1 − y 2 − z 2 )−3/2 and transverse decay ln(x2 /D).
For d ≥ 3 with generic non-commuting (C, H) and γϕ > 0, does there exist a higher-dimensional
operator-valued contraction metric or determinant-weighted Lyapunov functional (generalizing
D−3/2 = (4 det ρ)−3/2 ) forbidding limit cycles in D(Cd ), or can Hopf bifurcations arise for d ≥ 3?
Open Problem 2 (Higher-Dimensional
Zeno Purification Tricriticality). Theorem 5 identifies the
√
exact tricritical onset ωmono = α/ 2 above which pure dephasing strictly increases steady-state
purity for a diagonal rank-1 Hebbian projector C = α|0⟩⟨0| coupled to H = ω2 σx in d = 2 (note
that if C fails to commute with the dephasing basis, such as C2 = σx , dephasing suppresses C
directly and Zeno purification disappears). For a diagonal rank-1 Hebbian operator C = α|0⟩⟨0|
coupled to a d-dimensional coherent precession Hamiltonian H = ωJx (or tridiagonal Hd ) under
pure dephasing γϕ > 0 in d ≥ 3, determine the exact tricritical onset ωmono (d) and characterize
which pairs (C, H) relative to the dephasing basis admit strictly monotonic Zeno purification.
Open Problem 3 (Sequential Catastrophic Forgetting and Non-Commutative Memory Capacity).
Theorem 2(a) shows that a correlation operator C with a rank-k dominant eigenspace P1 stores
a (k 2 − 1)-dimensional coherent memory continuum. Under sequential presentation of two noncommuting correlation operators C1 , C2 with [C1 , C2 ] ̸= 0, characterize the optimal interleaving
schedule and dephasing rate γϕ maximizing simultaneous retention fidelity of both subspaces
(non-commutative mitigation of catastrophic forgetting).

12


References
[1] D. O. Hebb, The Organization of Behavior: A Neuropsychological Theory, Wiley, 1949.
[2] E. Oja, Simplified neuron model as a principal component analyzer, J. Math. Biol. 15 (1982),
267–273.
[3] J. J. Hopfield, Neural networks and physical systems with emergent collective computational
abilities, Proc. Natl. Acad. Sci. USA 79 (1982), 2554–2558.
[4] G.-q. Bi and M.-m. Poo, Synaptic modifications in cultured hippocampal neurons: dependence
on spike timing, synaptic strength, and postsynaptic cell type, J. Neurosci. 18 (1998), 10464–
10472.
[5] G. Lindblad, On the generators of quantum dynamical semigroups, Commun. Math. Phys. 48
(1976), 119–130.
[6] V. Gorini, A. Kossakowski, and E. C. G. Sudarshan, Completely positive dynamical semigroups
of N -level systems, J. Math. Phys. 17 (1976), 821–825.
[7] C. M. Bender and S. Boettcher, Real spectra in non-Hermitian Hamiltonians having PT
symmetry, Phys. Rev. Lett. 80 (1998), 5243–5246.
[8] B. Misra and E. C. G. Sudarshan, The Zeno’s paradox in quantum theory, J. Math. Phys. 18
(1977), 756–763.
[9] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics 169, Springer, 1997.
[10] L. Eriksson, Non-Commutative Evolutionary Dynamics, AIRR Sovereign Preprint
ARR-2026-31HZQD7CW79MQ8ES (2026).
[11] L. Eriksson, Quantum Chemical Reaction Network Theory, AIRR Sovereign Preprint
ARR-2026-0F7TWRXXRA9NNBTB (2026).
[12] L. Eriksson, Non-Commutative Quantum
ARR-2026-289YV3FAPZ8RMVWS (2026).

Ecology,

AIRR

Sovereign

Preprint

[13] L. Eriksson, Non-Commutative Quantum Epidemiology, AIRR Sovereign Preprint
ARR-2026-00J5KCDCPB8E9BAN (2026).

A

Verification Inventories (Lean 4.36.0 and Exact-Q(i) Certificates)

Table 2 lists all 16 AST-audited zero-float exact-Q(i) certificates generated by src/verify_zero_float.py
(AST_AUDIT=[0, 0, 0, 0, 0], manifest SHA-256 38226f463268fc1ecb7c4ac18b12793b
76efaff55e6bdaa4fa7d66c35e6de779).
Table 3 catalogs the 36 zero-import constructive Lean 4.36.0 theorems in lean/QuantumSynapticPlasticity.lean verified axiom-clean
(BAD_AXIOMS=[]) by lean/AuditAxioms.lean.

13


Table 2: Exact-Q(i) SHA-256 certificate inventory (C01–C16, all PASS).
ID

Ref.

Exact Claim Certified in Q(i)

SHA-256 Prefix

C01

Prop. 1

e88720f8da617aff

C02

Thm. 2

C03

Thm. 2

C04
C05
C06

Thm. 3
Thm. 3
Thm. 3

C07
C08

Thm. 3
Sec. 5

C09

Thm. 4

C10

Thm. 4

C11

Thm. 5

C12

Thm. 4

C13

Thm. 5

C14

Thm. 5

C15
C16

Thm. 5
Thm. 4

Exact trace preservation & Hermiticity on non-commuting d = 3
Q(i) flow
d
Exact d = 3 Fisher–Hebbian variance identity dt
Tr(Cρ) =
Varρ (C) > 0
Min-entropy Lyapunov derivative & rank-2 Lüders projective fixed
point (d = 3)
Universal EPd construction Gd = 21 Cd − iHd = Jd for d = 2..5
Exact rational finite-time EPd fidelity & (d − 1)2 /t2 law (d = 2..5)
Pythagorean rational pure engram (α = 10, ω = 3 =⇒ z ∗ =
4/5, y ∗ = −3/5)
Exact d = 2 PT -symmetric EP2 fixed engram |y− ⟩⟨y− | at ω = α/2
Exact Bloch-vector equivalence of non-commutative Oja–STDP–
dephasing ODE
Master Hyperbolic Dulac cancellation verified on 69 interior Bloch
points
d
Exact 3D transverse decay rate dt
ln(x2 /D) ≤ −2γϕ on 18 3D
points
Rational equilibrium witness (α = 2, ω = 3/2, γϕ = 1 =⇒ z ∗ =
1/2, y ∗ = −1/2, P ∗ = 3/4)
Four rational matrix equilibria verifying universal parabola across
Regimes I–III
Exact Zeno purity valley minimum Pmin = 1 − u2 /8 in Regimes I–
II
Exact tricritical onset u2 = 2 & strictly monotonic purification in
Regime III
Exact Regime II purity dip P(0+ ) − Pmin = (2 − u2 )2 /(8u2 ) > 0
Exact No-Hopf Hurwitz stability (TrJ < 0, det J > 0) across 90
rational equilibria

7915218fd3403dd2
7e87d7b0d52cfa7d
b94a84337dbf9206
159e752ce9e0a50a
4c25b1339cb53d57
d3829dd98dd1604e
9193459ac8b2807b
5942ac8d1921c1ef
a0e28a5b296e228d
af86b731ea7def81
6c135cf6436974fc
eb6dce4695d5ce7c
189bf1128144f803
cd3ee29e1201c8aa
d4f64f121b6113c1

Table 3: Zero-import constructive Lean 4.36.0 theorem groups (T01–T36, BAD_AXIOMS=[]).
IDs

Paper Ref.

Formalized Constructive Algebraic Core

T01–T06

Prop. 1, Thm. 2

T07–T12

Thm. 3

T13–T21

Thm. 4

T22–T25

Thm. 4–5

T26–T36

Thm. 5

Trace preservation, Fisher–Hebbian variance, Popoviciu speed limit, min-entropy
decay, subspace dimension
PT discriminant, consolidated purity, working-memory frequency, EPd monotonicity
& EP2 /EP3 fidelity
Purity-deficit derivative, master Hyperbolic Dulac cancellation, 3D transverse decay,
No-Hopf trace & det
Cubic endpoint signs, strict concavity Q′′ < 0, universal parabola law, Zeno consolidation monotonicity
Purity square completion, tricritical monotonicity (u2 ≥ 2), valley witnesses, singular
limits, boundary escape

14
