# Exact Schatten-p Finsler Contraction Constants of the Discrete Algebraic Riccati Map: Process-Measurement Noise-Floor Splitting, Sharp Global Lipschitz Law, and Three-Phase Invariant-Box Transitions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1S1CPXM3AE91HREP/](https://airr.science/papers/ARR-2026-1S1CPXM3AE91HREP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1S1CPXM3AE91HREP/ARR-2026-1S1CPXM3AE91HREP-v1.pdf](https://airr.science/papers/ARR-2026-1S1CPXM3AE91HREP/ARR-2026-1S1CPXM3AE91HREP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1S1CPXM3AE91HREP` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** discrete algebraic Riccati equation, Kalman filter, Thompson metric, affine-invariant Riemannian geometry, Schatten-p Finsler metrics, contraction theory, positive-definite matrices
- **AIRR-RATING-1.4 Screening:** 4.12/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24652349](https://doi.org/10.5281/zenodo.24652349) · **ARK:** [ark:/77985/a1arr20261s1cpxm3ae91hrep.v1](https://n2t.net/ark:/77985/a1arr20261s1cpxm3ae91hrep.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Schatten-p Finsler Contraction Constants of the Discrete Algebraic Riccati Map: Process-Measurement Noise-Floor Splitting, Sharp Global Lipschitz Law, and Three-Phase Invariant-Box Transitions. AIRR.SCIENCE, ARR-2026-1S1CPXM3AE91HREP (v1). https://airr.science/papers/ARR-2026-1S1CPXM3AE91HREP/ https://doi.org/10.5281/zenodo.24652349

```bibtex
@article{arr_2026_1s1cpxm3ae91hrep,
  author  = {Lluis Eriksson},
  title   = {{Exact Schatten-p Finsler Contraction Constants of the Discrete Algebraic Riccati Map: Process-Measurement Noise-Floor Splitting, Sharp Global Lipschitz Law, and Three-Phase Invariant-Box Transitions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1S1CPXM3AE91HREP (v1)},
  url     = {https://airr.science/papers/ARR-2026-1S1CPXM3AE91HREP/},
  doi     = {10.5281/zenodo.24652349},
}
```

## Abstract

Let P_n denote the open cone of real n x n symmetric positive-definite matrices equipped with the affine-invariant Schatten-p Finsler geodesic metrics d_p(X, Z) = ||log(X^{-1/2} Z X^{-1/2})||_{S_p} (1 <= p <= inf), encompassing both the Thompson part metric (p = inf) and the Cartan-Hadamard Riemannian metric (p = 2). For arbitrary A in R^{n x n} and Q, R in P_n, consider the discrete-time algebraic Riccati (Kalman filter) map Phi(X) = Q + A (X^{-1} + R)^{-1} A^T on P_n, with dimensionless signal-to-noise gain gamma = ||Q^{-1/2} A R^{-1/2}||_op^2 and noise-floor product delta = lambda_min(Q^{1/2} R Q^{1/2}) > 0. First, for the whitened closed-loop operator M(X) = Phi(X)^{-1/2} A (I_n + X R)^{-1} X^{1/2}, we prove the exact PSD process-measurement noise-floor splitting I_n - M(X) M(X)^T = Sigma_Q(X) + Sigma_R(X) > 0 and prove that the instantaneous Finsler Jacobian norm of D Phi(X) equals ||M(X)||_op^2 identically for every p in [1, inf]. Second, we determine the exact global Schatten-p Lipschitz constant of Phi on P_n for every n >= 1 and every p in [1, inf]: Lip_{d_p}(Phi) = (sqrt(1 + gamma) - 1)/(sqrt(1 + gamma) + 1) = tanh^2((1/2) arcsinh sqrt(gamma)), attained identically at X* = (1 + gamma)^{-1/2} R^{-1}, improving classical Bougerol/Lee-Lim bounds gamma/(1 + gamma) by 4x at small gamma and yielding a quadratic speedup in the contraction gap as gamma -> inf. On the geodesically convex one-step invariant box B = {Q <= X <= Q + A R^{-1} A^T}, we prove a sharp two-phase contraction transition at delta_c(gamma) = (1 + gamma)^{-1/2}. Third, we establish the fixed-point Kalman information-gain trace identity, periodic composition bounds, and commuting fixed-point formulas. Fourth, we prove universal one-step a posteriori Banach error certificates and nonlinear model-perturbation stability bounds across every Schatten-p metric.

## Full Text

Exact Schatten-p Finsler Contraction Constants of the
Discrete Algebraic Riccati Map:
Process–Measurement Noise-Floor Splitting, Sharp
Global Lipschitz Law, and Three-Phase Invariant-Box
Transitions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
November 29, 2026
Abstract
Let Pn denote the open cone of real n × n symmetric positive-definite matrices (n ≥1)
equipped with the family of affine-invariant Schatten-p Finsler geodesic metrics dp(X, Z) :=
∥log(X−1/2ZX−1/2)∥Sp (1 ≤p ≤∞), encompassing both the Thompson part metric (p = ∞)
and the Cartan–Hadamard Riemannian metric (p = 2). For any matrix A ∈Rn×n (not
necessarily invertible) and positive-definite process and measurement noise matrices Q, R ∈Pn,
consider the discrete-time algebraic Riccati (Kalman filter) map Φ(X) := Q + A(X−1 +
R)−1A⊤on Pn, with dimensionless signal-to-noise gain γ := ∥Q−1/2AR−1/2∥2
op and process–
measurement noise-floor product δ := λmin(Q1/2RQ1/2) > 0.
First, expressing the Fréchet derivative DΦ(X)[H] = L(X)HL(X)⊤via the closed-
loop Kalman matrix L(X) := A(In + XR)−1 and its whitened operator M(X) :=
Φ(X)−1/2L(X)X1/2, we prove the exact positive-semidefinite process–measurement noise-floor
splitting
In −M(X)M(X)⊤= ΣQ(X) + ΣR(X) ≻0,
where ΣQ(X) := Y −1/2QY −1/2 and ΣR(X) := Y −1/2L(X)XRXL(X)⊤Y −1/2 (Y = Φ(X)),
and prove via singular-value monotonicity and rank-one saturation that the instantaneous
Finsler Jacobian norm of DΦ(X) equals ∥M(X)∥2
op identically for every p ∈[1, ∞] (and every
unitarily invariant norm).
Second, via a five-line operator-quadratic completion of the square, we determine the exact
global Schatten-p Lipschitz constant of Φ on the entire cone Pn for every n ≥1 and every
p ∈[1, ∞]:
Lipdp
Φ


Pn

=
sup
X∈Pn
∥M(X)∥2
op =
√1 + γ −1
√1 + γ + 1 = tanh2
1
2 arcsinh √γ

,
attained identically at X∗= (1 + γ)−1/2R−1. This improves classical contraction bounds
γ/(1 + γ) (Lee–Lim; Liverani–Wojtkowski) by an exact factor of 4 at small γ and yields a
quadratic speedup in the guaranteed contraction gap 1 −θ as γ →∞(18.3× faster at γ = 100
and 61.3× at γ = 1000). Restricting to the weakly geodesically convex one-step invariant box
B = {X ∈Pn : Q ⪯X ⪯Q + AR−1A⊤} with upper noise-floor invariant µ := λmax(R1/2(Q +
AR−1A⊤)R1/2), we establish a three-phase invariant-box contraction upper bound θbox(γ, δ, µ)
governed by the symmetric boundary function ψγ(s) := γs/((1 + s)(1 + (1 + γ)s)) and critical
threshold δc(γ) = (1 + γ)−1/2: θbox = ψγ(µ) < θglob(γ) in the upper-truncated phase µ < δc,
θbox = θglob(γ) in the interior-peak phase δ ≤δc ≤µ, and θbox = ψγ(δ) < θglob(γ) in the
lower-truncated phase δ > δc—exact throughout all three phases in n = 1 (where µ = (1+γ)δ)
and a universal upper bound for n ≥2.
1
AIRR.SCIENCE  ·  ARR-2026-1S1CPXM3AE91HREP v1  [math.OC]  29 Nov 2026


Third, we establish the exact fixed-point Kalman information-gain trace identity
Tr(M(X∗)M(X∗)⊤) + Tr(ΣQ(X∗)) + Tr(ΣR(X∗))
=
n,
exact spectral-radius domi-
nance ρ(L(X∗))2 ≤∥M(X∗)∥2
op ≤θbox(γ, δ, µ), submultiplicative contraction for time-
varying/periodic Riccati compositions, and closed-form fixed-point laws for commuting
systems.
Fourth, we derive universal one-step a posteriori Banach error certificates dp(Xk, X∗) ≤
(1−θbox)−1dp(Xk, Φ(Xk)) and model-perturbation stability bounds valid across every Schatten-
p metric p ∈[1, ∞].
All theorems are verified to machine precision in an open-source
reproducibility suite.
Keywords: discrete algebraic Riccati equation, Kalman filter, Thompson metric, affine-invariant
Riemannian geometry, Schatten-p Finsler metrics, contraction theory, positive-definite matrices.
1
Introduction
The discrete-time algebraic Riccati equation (DARE)
X = Φ(X) := Q + A
X−1 + R
−1A⊤= Q + AX(In + RX)−1A⊤,
X ∈Pn,
(1)
with state transition A ∈Rn×n, process noise covariance Q ∈Pn, and measurement precision
R = C⊤V −1C ∈Pn, lies at the core of Kalman filtering, linear-quadratic optimal control, matrix
means, and stochastic stability [3, 2, 5, 1].
A landmark geometric insight due to Bougerol [2] (who established contraction of random
Riccati maps in the affine-invariant Riemannian metric d2 via symplectic geometry) and developed
in the Thompson part metric d∞(X, Z) = ∥log(X−1/2ZX−1/2)∥op [8] by Liverani–Wojtkowski
[7], Lawson–Lim [4], and Lee–Lim [5] is that Φ is a strict contraction on Pn. Specifically, by
Birkhoff–Bushell projective contraction of the matrix inversion X 7→(X−1 +R)−1 and translation
Z 7→Q + Z, classical Thompson-metric analyses establish the contraction factor
θLL(γ) :=
γ
1 + γ ,
γ := ∥Q−1/2AR−1/2∥2
op = λmax
Q−1/2AR−1A⊤Q−1/2,
(2)
in the Thompson metric d∞. While elegant, this classical bound leaves four fundamental geometric
questions unresolved:
1. Simultaneous process–measurement noise-floor structure. The classical bound (2)
decouples the translation Q + (·) from the parallel-sum contraction (X−1 + R)−1, discarding
the constructive interaction of Q and R inside the Fréchet derivative DΦ(X). What is the
exact operator identity governing In −M(X)M(X)⊤for the whitened closed-loop Kalman
operator M(X)?
2. Exact global Lipschitz constant across all Schatten-p Finsler metrics. What is the
exact global Lipschitz constant Lipdp(Φ


Pn) in the affine-invariant Riemannian metric (p = 2),
the trace-Finsler metric (p = 1), and the Thompson metric (p = ∞)? Does it depend on p or
n, and is it strictly sharper than γ/(1 + γ)?
3. Invariant-box contraction phase transition. Since Φ(Pn) ⊆B := {X ∈Pn : Q ⪯X ⪯
Q + AR−1A⊤} in a single iteration, when does restricting to B strictly improve the global
contraction rate, and what is the exact critical noise-floor threshold?
4. Universal a posteriori error and perturbation certificates. How do sharp Schatten-p
contraction constants translate into computable one-step error certificates dp(Xk, X∗) and
parameter-perturbation stability bounds across all p ∈[1, ∞]?
2


Summary of Main Results
This paper resolves all four questions through four tightly coupled theorems:
• Theorem 2.2 (Process–Measurement Noise-Floor Splitting and Universal Schatten-
p Jacobian Norm): For every X ∈Pn and arbitrary A ∈Rn×n, In −M(X)M(X)⊤=
ΣQ(X) + ΣR(X) ≻0, and the exact Finsler Jacobian norm of DΦ(X) equals ∥M(X)∥2
op
identically for every Schatten-p norm p ∈[1, ∞] (and every unitarily invariant norm).
• Theorem 3.1 (Exact Global Schatten-p Lipschitz Law and Three-Phase Invariant-
Box Contraction): For every n ≥1 and p ∈[1, ∞], Lipdp(Φ


Pn) = θglob(γ) := (√1 + γ −
1)/(√1 + γ + 1) = tanh2(1
2 arcsinh √γ), attained identically at X∗= (1 + γ)−1/2R−1. On the
weakly geodesically convex invariant box BA,Q,R with lower and upper noise-floor invariants
(δ, µ), contraction obeys a symmetric three-phase upper bound θbox(γ, δ, µ) governed by
ψγ(s) = γs/((1 + s)(1 + (1 + γ)s))—dropping strictly below θglob(γ) both when µ < δc
(upper-truncated) and when δ > δc (lower-truncated), and exact throughout all three phases
in n = 1.
• Theorem 4.1 (Kalman Information-Gain Identity, Periodic Composition, and Com-
muting Fixed Points): At the unique fixed point X∗, Tr(M(X∗)M(X∗)⊤) + Tr(ΣQ(X∗)) +
Tr(ΣR(X∗)) = n and ρ(L(X∗))2 ≤∥M(X∗)∥2
op ≤θbox(γ, δ, µ); periodic Riccati compositions
contract at rate ≤Qk
j=1 θglob(γj); and commuting systems yield exact closed-form fixed points.
• Theorem
5.1
(Universal
Schatten-p
A
Posteriori
Error
Certificates
and
Perturbation Stability):
We establish sharp one-step error bounds dp(Xk, X∗) ≤
(1 −θbox)−1dp(Xk, Φ(Xk)) and nonlinear model-perturbation bounds dp( eX∗, X∗)
≤
(1 −θglob(γ))−1dp(Φ( eX∗), eX∗) (and symmetrically with eγ and
eΦ(X∗)) valid for every
p ∈[1, ∞].
All proofs and numerical benchmarks (4/4 pytest modules) are openly archived at:
https://github.com/lluiseriksson/riccati-schatten-contraction.
2
Process–Measurement Noise-Floor Splitting and Schatten-p
Jacobian Norm
Let Sn be the vector space of real n × n symmetric matrices and Pn ⊂Sn the open cone of
symmetric positive-definite matrices. At each basepoint X ∈Pn, the tangent space TXPn ∼= Sn
carries the affine-invariant Schatten-p Finsler norm (1 ≤p ≤∞)
∥H∥Sp(X) :=


X−1/2HX−1/2

Sp,
∥∆∥Sp :=



Pn
i=1 |λi(∆)|p1/p,
1 ≤p < ∞,
max1≤i≤n |λi(∆)| = ∥∆∥op,
p = ∞.
By the Exponential Metric Increasing (EMI) property of Pn for unitarily invariant Finsler norms
[1, Ch. 6] (see also [8, 4, 6]), every piecewise-C1 curve η : [0, 1] →Pn connecting X to Z has
Finsler length
R 1
0 ∥˙η(t)∥Sp(η(t)) dt ≥∥log(X−1/2ZX−1/2)∥Sp, with equality achieved along the
canonical weighted geometric mean curve
γX,Z(t) := X#tZ = X1/2X−1/2ZX−1/2tX1/2,
t ∈[0, 1],
(3)
which therefore is a minimizing Finsler geodesic for every p ∈[1, ∞] with constant speed
∥˙γX,Z(t)∥Sp(γX,Z(t)) = ∥log(X−1/2ZX−1/2)∥Sp (unique for 1 < p < ∞, and a distinguished
minimizing geodesic for p ∈{1, ∞}), inducing the exact geodesic distance
dp(X, Z) =


log(X−1/2ZX−1/2)


Sp,
X, Z ∈Pn,
p ∈[1, ∞].
(4)
3


Setting p = ∞recovers the Thompson part metric,
d∞(X, Z) = max
log λmax(X−1Z), log λmax(Z−1X)
	,
while p = 2 yields the Cartan–Hadamard affine-invariant Riemannian distance d2(X, Z) =
∥log(X−1/2ZX−1/2)∥F .
Definition 2.1 (Whitened Closed-Loop Operator and Noise-Floor Matrices). Fix A ∈Rn×n
and Q, R ∈Pn.
For any X ∈Pn, write F(X) := (X−1 + R)−1 = (In + XR)−1X ∈Pn,
Y := Φ(X) = Q + AF(X)A⊤∈Pn, and define the closed-loop Kalman matrix L(X), whitened
closed-loop operator M(X), and process/measurement noise-floor matrices ΣQ(X), ΣR(X) by
L(X) := A(In + XR)−1,
M(X) := Y −1/2L(X)X1/2,
ΣQ(X) := Y −1/2QY −1/2,
ΣR(X) := Y −1/2L(X)XRXL(X)⊤Y −1/2.
Theorem 2.2 (Process–Measurement Noise-Floor Splitting and Universal Schatten-p Jacobian
Norm). Let A ∈Rn×n (not necessarily invertible) and Q, R ∈Pn. For every X ∈Pn:
(a) Exact Congruence Fréchet Derivative. The Fréchet derivative of Φ at X along H ∈Sn
is the positive congruence map
DΦ(X)[H] = L(X) H L(X)⊤,
(5)
which in whitened tangent coordinates ∆:= X−1/2HX−1/2 ∈Sn becomes
Y −1/2DΦ(X)[X1/2∆X1/2]
Y −1/2 = M(X) ∆M(X)⊤.
(6)
(b) Exact Process–Measurement Noise-Floor Splitting. The whitened closed-loop operator
satisfies the exact positive-definite identity
In −M(X)M(X)⊤= ΣQ(X) + ΣR(X) ≻0,
(7)
with ΣQ(X) ≻0 and ΣR(X) ⪰0. Consequently, ∥M(X)∥2
op = 1−λmin(ΣQ(X)+ΣR(X)) < 1.
(c) Universal Schatten-p Jacobian Norm.
For every p ∈[1, ∞] (and indeed for the
restriction to Sn of any orthogonally bi-invariant norm on Rn×n, i.e., any symmetric gauge
function of singular values), the exact induced Finsler operator norm of DΦ(X) is independent
of p and equals
∥DΦ(X)∥Sp(X)→Sp(Φ(X)) :=
sup
H∈Sn\{0}
∥DΦ(X)[H]∥Sp(Φ(X))
∥H∥Sp(X)
= ∥M(X)∥2
op.
(8)
Proof. (a) Differentiating F(X) = (X−1 + R)−1 via D(U−1)[V ] = −U−1V U−1 gives
DF(X)[H] = −(X−1 + R)−1−X−1HX−1(X−1 + R)−1 = (In + XR)−1H(In + RX)−1,
since (X−1 + R)−1X−1 = (In + XR)−1 and X−1(X−1 + R)−1 = (In + RX)−1 = ((In + XR)−1)⊤.
Multiplying on the left by A and on the right by A⊤yields (5), and substituting H = X1/2∆X1/2
with M(X) = Y −1/2L(X)X1/2 gives (6).
(b) Observe the resolvent identity
F(X) = (X−1 + R)−1(X−1 + R)(X−1 + R)−1
= (X−1 + R)−1X−1(X−1 + R)−1 + (X−1 + R)−1R(X−1 + R)−1.
4


Using (X−1 + R)−1X−1 = (In + XR)−1 and (X−1 + R)−1 = (In + XR)−1X, the two summands
rewrite cleanly as
F(X) = (In + XR)−1X(In + RX)−1 + (In + XR)−1XRX(In + RX)−1.
Pre-multiplying by Y −1/2A and post-multiplying by A⊤Y −1/2, and substituting the identity
Y −1/2AF(X)A⊤Y −1/2 = Y −1/2(Y −Q)Y −1/2 = In −ΣQ(X), yields
In −ΣQ(X) = M(X)M(X)⊤+ ΣR(X),
which rearranges directly to (7).
Since Q ≻0 and Y ≻0, ΣQ(X) ≻0, while ΣR(X) =
(Y −1/2L(X)XR1/2)(Y −1/2L(X)XR1/2)⊤⪰0. Hence λmin(ΣQ(X)+ΣR(X)) ≥λmin(ΣQ(X)) > 0,
giving ∥M(X)∥2
op = λmax(M(X)M(X)⊤) = 1 −λmin(ΣQ(X) + ΣR(X)) < 1.
(c) By (6), ∥DΦ(X)∥Sp(X)→Sp(Y ) = sup∥∆∥Sp=1 ∥M(X)∆M(X)⊤∥Sp. By Horn’s singular-
value inequality si(B1B2B3) ≤∥B1∥opsi(B2)∥B3∥op (i = 1, . . . , n) [1], every ∆∈Sn satisfies
si
M(X)∆M(X)⊤ ≤∥M(X)∥2
op si(∆)
∀i ∈{1, . . . , n},
so ∥M(X)∆M(X)⊤∥Sp ≤∥M(X)∥2
op∥∆∥Sp for every p ∈[1, ∞] (and for every symmetric gauge
function of singular values). Conversely, if M(X) = 0 (equivalently A = 0), both sides of (8)
vanish trivially; otherwise, let v ∈Rn (∥v∥2 = 1) be a top right singular vector of M(X) with
∥M(X)v∥2 = ∥M(X)∥op > 0, and choose the rank-one symmetric tangent vector ∆0 := vv⊤∈Sn.
Then ∥∆0∥Sp = 1 for every p ∈[1, ∞], and M(X)∆0M(X)⊤= (M(X)v)(M(X)v)⊤is rank-
one with unique nonzero eigenvalue ∥M(X)∥2
op, so ∥M(X)∆0M(X)⊤∥Sp = ∥M(X)∥2
op, proving
(8).
3
Exact Global Schatten-p Lipschitz Constant and Three-Phase
Invariant-Box Law
Define the dimensionless system gain γ together with the lower and upper invariant-box noise-floor
parameters (δ, µ):
γ :=


Q−1/2AR−1/2

2
op ≥0,
δ := λmin
Q1/2RQ1/2 > 0,
µ := λmax

R1/2Q + AR−1A⊤R1/2
≥δ,
(9)
and the compact order interval (one-step invariant box)
BA,Q,R :=
X ∈Pn : Q ⪯X ⪯Q + AR−1A⊤	.
Since 0 ≺(X−1 + R)−1 ≺R−1 for every X ∈Pn, we have Φ(Pn) ⊆BA,Q,R. Moreover, by
Loewner monotonicity of the weighted matrix geometric mean (3) (X1 ⪯Y1 and X2 ⪯Y2 =⇒
X1#tX2 ⪯Y1#tY2 for all t ∈[0, 1] [1]), for any X, Z ∈BA,Q,R the canonical minimizing geodesic
γX,Z(t) = X#tZ lies entirely in BA,Q,R; thus BA,Q,R is weakly geodesically convex in (Pn, dp) for
every p ∈[1, ∞] (and strongly geodesically convex for 1 < p < ∞, where minimizing geodesics
are unique). Note that in n = 1 (A = a, Q = q, R = r), δ = qr and µ = r(q + a2/r) = (1 + γ)δ.
Theorem 3.1 (Exact Global Schatten-p Lipschitz Law and Three-Phase Invariant-Box Contrac-
tion). Let A ∈Rn×n (n ≥1) and Q, R ∈Pn, with invariants (γ, δ, µ) as in (9). Define
θglob(γ) :=
√1 + γ −1
√1 + γ + 1 =
γ
1 + √1 + γ
2 = tanh2
1
2 arcsinh √γ

.
(10)
5


(a) Exact Global Schatten-p Lipschitz Constant on Pn. For every p ∈[1, ∞] and every
n ≥1,
Lipdp
Φ


Pn
 :=
sup
X,Z∈Pn
X̸=Z
dp(Φ(X), Φ(Z))
dp(X, Z)
=
sup
X∈Pn
∥M(X)∥2
op = θglob(γ),
(11)
with the supremum supX∈Pn ∥M(X)∥2
op attained identically at the explicit matrix
X∗:=
1
√1 + γ R−1 ∈Pn.
(12)
Compared with the classical bound θLL(γ) = γ/(1 + γ), θglob(γ) is strictly smaller for every
γ > 0, improving the contraction factor by 4× as γ →0+ (θglob(γ) ∼γ/4) and improving the
guaranteed contraction gap 1 −θ quadratically as γ →∞(1 −θglob(γ) = 2/(√1 + γ + 1) ∼
2/√γ vs. 1 −θLL(γ) ∼1/γ).
(b) Three-Phase Invariant-Box Contraction Law. Define the critical threshold δc(γ) :=
(1 + γ)−1/2, the symmetric boundary contraction function ψγ(s) := γs/((1 + s)(1 + (1 + γ)s))
(s > 0), and the piecewise-closed box contraction bound
θbox(γ, δ, µ) :=









ψγ(µ),
µ < δc(γ)
(Phase I: Upper-Box-Truncated),
θglob(γ),
δ ≤δc(γ) ≤µ
(Phase II: Interior Peak),
ψγ(δ),
δ > δc(γ)
(Phase III: Lower-Box-Truncated).
(13)
Then for every X, Z ∈BA,Q,R and every p ∈[1, ∞],
dp
Φ(X), Φ(Z)
 ≤θbox(γ, δ, µ) dp(X, Z),
(14)
with θbox(γ, δ, µ) < θglob(γ) strictly throughout Phases I and III whenever γ > 0. In dimension
n = 1 (where µ = (1 + γ)δ, so Phase II is the exact window (1 + γ)−3/2 ≤δ ≤(1 + γ)−1/2),
(13) equals the exact invariant-box Lipschitz constant Lipdp(Φ|B) across all three phases
(attained at X = q + a2/r in Phase I, X = X∗in Phase II, and X = q in Phase III). For
n ≥2, (13) is a universal upper bound on supX∈B ∥M(X)∥2
op (and hence on Lipdp(Φ|B));
instantaneous Jacobian equality ∥M(X)∥2
op = θbox(γ, δ, µ) holds at X ∈BA,Q,R whenever
a top right singular vector v1 of eA = Q−1/2AR−1/2 is an eigenvector of R1/2XR1/2 with
eigenvalue s ∈{µ, δc, δ} in Phase I, II, or III respectively (noting that when A is singular,
Lipdp(Φ|B) can remain strictly smaller if BA,Q,R has zero thickness along v1v⊤
1 ).
Proof. (a) If A = 0, then γ = 0, Φ ≡Q, and (11) holds trivially (0 = 0). Assume A ̸= 0, so γ > 0.
Fix any X ∈Pn and any θ ∈(0, 1). By definition of M(X) and Y = Q + A(X−1 + R)−1A⊤,
∥M(X)∥2
op ≤θ ⇐⇒A(X−1 + R)−1X−1(X−1 + R)−1A⊤⪯θ Q + θ A(X−1 + R)−1A⊤.
Expanding (X−1 + R)−1 = (X−1 + R)−1(X−1 + R)(X−1 + R)−1 on the right-hand side and
moving the second term to the left gives the equivalent condition
A(X−1 + R)−1(1 −θ)X−1 −θR
(X−1 + R)−1A⊤⪯θ Q.
Setting eA := Q−1/2AR−1/2 (so ∥eA∥2
op = γ) and Z := R−1/2X−1R−1/2 ∈Pn, conjugating by
Q−1/2 transforms this equivalently into
eA gθ(Z) eA⊤⪯θ In,
where
gθ(z) := (1 −θ)z −θ
(z + 1)2
(z > 0).
(15)
6


Substituting t := z + 1 > 1 completes the square identically:
gθ(z) = (1 −θ)t −1
t2
= (1 −θ)2
4
−
1
t −1 −θ
2
2
≤(1 −θ)2
4
,
(16)
with unique maximum attained at t∗=
2
1−θ > 1, i.e., z∗= 1+θ
1−θ > 0. By the spectral theorem,
gθ(Z) ⪯(1−θ)2
4
In for every Z ∈Pn, hence
eA gθ(Z) eA⊤⪯(1 −θ)2
4
eA eA⊤⪯(1 −θ)2
4
γ In.
Choosing θ = θglob(γ) ∈(0, 1)—the unique root in (0, 1) of (1−θ)2
4
γ = θ, verified by γ(1 −
θ)2 = 4θ
⇐⇒
1+θ
1−θ = √1 + γ
⇐⇒
θ =
√1+γ−1
√1+γ+1—establishes (15) for every X ∈Pn, so
∥M(X)∥2
op ≤θglob(γ) globally. (For the hyperbolic identity, let sinh u = √γ, so cosh u = √1 + γ
and tanh2(u/2) = (cosh u −1)/(cosh u + 1) = θglob(γ).)
To prove exact attainment at X∗= (1 + γ)−1/2R−1, observe that Z∗:= R−1/2(X∗)−1R−1/2 =
√1 + γ In = z∗In, so gθglob(Z∗) =
(1−θglob)2
4
In.
Letting u ∈Rn (∥u∥2 = 1) be a top left
singular vector of eA ( eA eA⊤u = γu), we obtain u⊤eAgθglob(Z∗) eA⊤u = (1−θglob)2
4
γ = θglob(γ), forcing
∥M(X∗)∥2
op = θglob(γ) identically.
Finally, for any X, Z ∈Pn, let γX,Z(t) = X#tZ be the minimizing geodesic (3) and η(t) :=
Φ(γX,Z(t)). By Theorem 2.2(c) and Finsler arc-length minimality of dp,
dp
Φ(X), Φ(Z)
 ≤
Z 1
0


 ˙η(t)


Sp(η(t)) dt =
Z 1
0


DΦ(γX,Z(t))[ ˙γX,Z(t)]


Sp(η(t)) dt
≤
 
sup
t∈[0,1]
∥M(γX,Z(t))∥2
op
! Z 1
0


˙γX,Z(t)


Sp(γX,Z(t)) dt ≤θglob(γ) dp(X, Z).
(17)
Conversely, taking Zε := (X∗)1/2 exp(εvv⊤)(X∗)1/2 where v is a top right singular vector of
M(X∗), first-order expansion along the geodesic yields limε→0+ dp(Φ(X∗), Φ(Zε))/dp(X∗, Zε) =
∥M(X∗)vv⊤M(X∗)⊤∥Sp = ∥M(X∗)∥2
op = θglob(γ), establishing exact equality in (11).
(b) If A = 0 then γ = 0 and (14) is trivial (0 = 0), so assume γ > 0. For any X ∈BA,Q,R, the
two-sided Loewner inequality Q ⪯X ⪯Q + AR−1A⊤implies (Q + AR−1A⊤)−1 ⪯X−1 ⪯Q−1,
and conjugating by R−1/2 gives
µ−1In = λmin

R−1/2Q + AR−1A⊤−1R−1/2
In
⪯Z = R−1/2X−1R−1/2 ⪯λmax
R−1/2Q−1R−1/2In = δ−1In.
Hence every eigenvalue z of Z lies in the compact interval [µ−1, δ−1]. From (16), gθ(z) is strictly
unimodal on (0, ∞): strictly increasing on (0, z∗(θ)] and strictly decreasing on [z∗(θ), ∞), where
z∗(θ) = 1+θ
1−θ. In Phase II (δ ≤δc(γ) ≤µ), part (a) gives ∥M(X)∥2
op ≤θglob(γ).
For any s > 0, set θ(s) := ψγ(s) =
γs
(1+s)(1+(1+γ)s) ∈(0, 1). Direct algebraic evaluation verifies
γgθ(s)(s−1) = γs(1−θ(s))−γs2θ(s)
(1+s)2
= θ(s) and the exact sign identity
θ(s) −1 −s
1 + s = γs −(1 −s)
1 + (1 + γ)s

(1 + s)
1 + (1 + γ)s

=
(1 + γ)s2 −1
(1 + s)
1 + (1 + γ)s
.
(18)
Since z∗(θ(s)) = 1+θ(s)
1−θ(s) > s−1 ⇐⇒θ(s) > 1−s
1+s (and reverse inequality when <), identity (18)
resolves both boundary phases simultaneously:
• Phase III (δ > δc(γ)): Taking s = δ in (18) gives (1+γ)δ2 > 1, hence z∗(ψγ(δ)) > δ−1. Thus
gψγ(δ)(z) is strictly increasing on [µ−1, δ−1], so gψγ(δ)(Z) ⪯gψγ(δ)(δ−1)In and eAgψγ(δ)(Z) eA⊤⪯
γgψγ(δ)(δ−1)In = ψγ(δ)In.
7


• Phase I (µ < δc(γ)): Taking s = µ in (18) gives (1 + γ)µ2 < 1, hence z∗(ψγ(µ)) <
µ−1. Thus gψγ(µ)(z) is strictly decreasing on [µ−1, δ−1], so gψγ(µ)(Z) ⪯gψγ(µ)(µ−1)In and
eAgψγ(µ)(Z) eA⊤⪯γgψγ(µ)(µ−1)In = ψγ(µ)In.
In both phases, strict inequality ψγ(s) < θglob(γ) follows because ϕs(θ) := γgθ(s−1) −θ is strictly
decreasing in θ and satisfies ϕs(θglob) < γgθglob(z∗(θglob)) −θglob = 0 = ϕs(ψγ(s)) whenever
s ̸= δc(γ). Because BA,Q,R is weakly geodesically convex, repeating (17) along γX,Z(t) = X#tZ ∈
BA,Q,R proves (14). For any n ≥2, if X ∈BA,Q,R satisfies R1/2XR1/2v1 = sv1 (equivalently
Zv1 = s−1v1) for a unit top right singular vector v1 of eA (with eAv1 = √γ u1, ∥u1∥2 = 1)
and s ∈{µ, δc, δ} matching Phase I, II, or III, then u⊤
1 eAgθbox(Z) eA⊤u1 = γ v⊤
1 gθbox(Z)v1 =
γgθbox(s−1) = θbox, proving instantaneous Jacobian attainment ∥M(X)∥2
op = θbox(γ, δ, µ). Finally,
when n = 1 (A = a, Q = q, R = r, with δ = qr, µ = (1 + γ)δ, and a2 = γδ), evaluating
M(sr−1)2 = a2(s/r)/[(1 + s)2(q + a2s/(r(1 + s)))] = ψγ(s) for s ∈[δ, µ] gives exact box-Lipschitz
attainment at X = µr−1 = q + a2/r in Phase I, X = X∗= δcr−1 ∈[q, q + a2/r] in Phase II, and
X = δr−1 = q in Phase III (using one-sided perturbations inside [q, q+a2/r] at the endpoints).
4
Fixed-Point Information-Gain Law, Periodic Compositions,
and Commuting Spectra
Because (Pn, dp) is a complete metric space for every p ∈[1, ∞] [1, 8], Theorem 3.1 guarantees
that Φ possesses a unique fixed point X∗= Φ(X∗) ∈BA,Q,R.
Theorem 4.1 (Fixed-Point Information-Gain Identity, Periodic Composition, and Commuting
Systems). Let A ∈Rn×n, Q, R ∈Pn, and let X∗∈BA,Q,R be the unique fixed point of (1).
(a) Exact Kalman Information-Gain Trace Identity and Spectral-Radius Bound. At
X∗, the whitened closed-loop operator M(X∗) = X−1/2
∗
L(X∗)X1/2
∗
is similar to L(X∗) and
satisfies
Tr
M(X∗)M(X∗)⊤ + Tr
X−1
∗Q
 + Tr
L(X∗)⊤X−1
∗L(X∗)X∗RX∗
 = n,
(19)
together with the strict Schur-stability chain
ρ
L(X∗)
2 = ρ
M(X∗)
2 ≤∥M(X∗)∥2
op ≤θbox(γ, δ, µ) ≤θglob(γ) < 1.
(20)
(b) Time-Varying and Periodic Riccati Compositions.
For any sequence of k ≥1
Riccati maps Φj(X) = Qj + Aj(X−1 + Rj)−1A⊤
j (Aj ∈Rn×n, Qj, Rj ∈Pn) with gains
γj := ∥Q−1/2
j
AjR−1/2
j
∥2
op, the k-step composition Ψk := Φk ◦· · · ◦Φ1 is a strict contraction
on (Pn, dp) for every p ∈[1, ∞] with
Lipdp
Ψk


Pn
 ≤
k
Y
j=1
θglob(γj),
(21)
guaranteeing a unique globally attracting k-periodic orbit for periodic Kalman filters.
(c) Closed-Form Commuting Systems. Suppose A, Q, R are simultaneously orthogonally
diagonalizable (A = U diag(a)U⊤, Q = U diag(q)U⊤, R = U diag(r)U⊤with qi, ri > 0).
Then X∗= U diag(x∗)U⊤has exact eigenvalues
x∗,i = 1
2
 
bi +
s
b2
i + 4qi
ri
!
,
bi := qi −r−1
i
+ a2
i r−1
i
,
(22)
with γ = maxi a2
i /(qiri), δ = mini qiri, and exact fixed-point contraction rate ∥M(X∗)∥2
op =
maxi a2
i /(1 + x∗,iri)2.
8


Proof. (a) Setting X = Y = X∗in Theorem 2.2(b) and taking traces of (7) using cyclicity
Tr(X−1/2
∗
QX−1/2
∗
) = Tr(X−1
∗Q) and Tr(X−1/2
∗
LX∗RX∗L⊤X−1/2
∗
) = Tr(L⊤X−1
∗LX∗RX∗) yields
(19). Since M(X∗) = X−1/2
∗
L(X∗)X1/2
∗
is similar to L(X∗), ρ(L(X∗)) = ρ(M(X∗)) ≤∥M(X∗)∥op,
and Theorem 3.1 gives (20).
(b) Applying Theorem 3.1(a) inductively to Φ1, . . . , Φk yields dp(Ψk(X), Ψk(Z))
≤
(Qk
j=1 θglob(γj))dp(X, Z) for all X, Z
∈Pn, and Banach’s contraction principle yields a
unique attracting fixed point of Ψk.
(c) In the common eigenbasis U, (1) decouples into n scalar equations xi = qi + a2
i xi/(1 +
rixi) ⇐⇒rix2
i −(qiri −1 + a2
i )xi −qi = 0, whose unique positive root is (22). In this basis
M(X∗) = diag(ai/(1 + x∗,iri)), giving ∥M(X∗)∥2
op = maxi a2
i /(1 + x∗,iri)2.
5
A Posteriori Error Certificates and Perturbation Stability
Theorem 5.1 (Universal Schatten-p Error Certificates and Model Perturbation Stability). Let
A ∈Rn×n, Q, R ∈Pn, and p ∈[1, ∞].
(a) One-Step A Posteriori Banach Error Certificate. Let X0 ∈Pn be arbitrary and
Xk+1 := Φ(Xk) (k ≥0). Then for every k ≥1 (so Xk ∈BA,Q,R automatically),
dp(Xk, X∗) ≤
dp(Xk, Xk+1)
1 −θbox(γ, δ, µ),
dp(Xk+1, X∗) ≤
θbox(γ, δ, µ)
1 −θbox(γ, δ, µ) dp(Xk, Xk+1), (23)
and for all k ≥0, dp(Xk, X∗) ≤θglob(γ)kdp(X0, X∗).
(b) Nonlinear Model-Perturbation Stability. Let eΦ(X) := eQ + eA(X−1 + eR)−1 eA⊤be any
perturbed Riccati map ( eA ∈Rn×n, eQ, eR ∈Pn) with gain eγ := ∥eQ−1/2 eA eR−1/2∥2
op and unique
fixed point eX∗. Then for every p ∈[1, ∞],
dp( eX∗, X∗) ≤min
(
dp
Φ( eX∗), eX∗

1 −θglob(γ)
, dp
eΦ(X∗), X∗

1 −θglob(eγ)
)
.
(24)
Proof. (a) Because Xk ∈BA,Q,R for every k ≥1 and X∗∈BA,Q,R, the triangle inequality and
Theorem 3.1(b) give
dp(Xk, X∗) ≤dp(Xk, Xk+1) + dp
Φ(Xk), Φ(X∗)
 ≤dp(Xk, Xk+1) + θbox(γ, δ, µ) dp(Xk, X∗).
Rearranging gives the first inequality in (23), and combining it with dp(Xk+1, X∗)
=
dp(Φ(Xk), Φ(X∗)) ≤θbox(γ, δ, µ) dp(Xk, X∗) yields the second.
The global geometric bound
dp(Xk, X∗) ≤θglob(γ)kdp(X0, X∗) follows by iterating Theorem 3.1(a) from X0 ∈Pn.
(b) By the triangle inequality, X∗= Φ(X∗), and Theorem 3.1(a) applied to Φ on ( eX∗, X∗),
dp( eX∗, X∗) ≤dp
Φ( eX∗), Φ(X∗)
 + dp
Φ( eX∗), eX∗
 ≤θglob(γ) dp( eX∗, X∗) + dp
Φ( eX∗), eX∗
,
which rearranges to dp( eX∗, X∗) ≤(1 −θglob(γ))−1dp(Φ( eX∗), eX∗). Interchanging the roles of
(Φ, X∗, γ) and (eΦ, eX∗, eγ) yields the second bound, establishing (24).
6
Computational Verification and Benchmark Tables
All four theorems were verified programmatically using scripts/verify_all.py and the auto-
mated test suite tests/test_riccati_contraction.py (4/4 pytest modules passing in < 1 s).
Key numerical benchmarks are summarized in Tables 1 and 2 and visualized in Figures 1 and 2.
9


• Theorem 2.2 (160 random systems across n ∈{2, 3, 5, 8}, including rank-deficient
A): Noise-floor splitting (7) matched to max entry error 1.25 × 10−14; exact Schatten-p
Jacobian norm saturation (8) across p ∈{1, 2, ∞} matched to 8.88 × 10−16; trace sum
Tr(MM⊤) + Tr(ΣQ) + Tr(ΣR) = n matched to 3.29 × 10−14.
• Theorem 3.1 (165 random systems across n ∈{2, 4, 6}, spanning 13 Phase I upper-
truncated, 28 Phase II interior-peak, and 124 Phase III lower-truncated boxes, plus
exact n = 1 tests across all three phases): Zero global Jacobian violations (0.0); exact
attainment at X∗= (1 + γ)−1/2R−1 verified across all 165 systems to max error 3.22 × 10−15;
zero three-phase invariant-box Jacobian violations (0.0); zero geodesic distance contraction
violations across p ∈{1, 2, ∞} (0.0); exact n = 1 attainment across all three phases at γ = 10
(δ ∈{0.01, 0.10, 1.0}, e.g., Phase I θbox = 0.448412) matched to < 10−14. Table 1 quantifies
the exact 4× small-γ reduction and quadratic large-γ gap speedup over classical Lee–Lim
bounds (18.28× at γ = 100, 61.34× at γ = 1000).
• Theorems 4.1 and 5.1 (5 canonical benchmark systems in Table 2): Fixed-point
iterations initialize at X0 = Q ∈BA,Q,R and terminate at the first 1-indexed step m ≥1
satisfying Thompson-metric residual d∞(Xm−1, Xm) < 10−12 (well above IEEE-754 float64
rounding noise, ensuring exact reproducibility across implementations). The a posteriori
Banach certificate (23) is evaluated at X3 (k = 3); perturbation stability (24) is verified
in both directions for the +5% process-noise perturbation eQ = 1.05 Q ( eA = A, eR = R).
Fixed-point trace identity (19) matched to 6.22 × 10−15; commuting closed-form fixed point
(22) on Commuting_3D matched to 1.69 × 10−14; zero violations of (23) and (24) across
p ∈{1, 2, ∞} (representative p = ∞certificates at X3: Scalar: 9.23 × 10−5 ≤1.79 × 10−4,
Lower-truncated 3D: 1.14 × 10−4 ≤1.17 × 10−4, Unstable 4D: 2.95 × 10−1 ≤5.40 × 10−1;
+5% perturbation bounds in d∞: Lower-truncated 3D: 4.33 × 10−2 ≤4.76 × 10−2, Unstable
4D: 3.57 × 10−2 ≤5.99 × 10−2).
Explicit Benchmark System Specifications (Table 2).
All five systems are defined explicitly
as follows (with θbox, θglob, θLL computed in double precision from unrounded invariants):
1. Scalar high-gain (n = 1): A = [10], Q = [1], R = [1].
2. Commuting 3D (n = 3): A = diag(0.5, 2, 5), Q = I3, R = diag(1, 0.5, 0.2).
3. Lower-truncated 3D (n = 3): A =
 1.2 0.3 0
0 0.9 0.4
0.2 0 1.1
, Q = 2I3, R = 1.5I3.
4. Singular A 4D (rank 3): A =
 2
1
0 0
0 1.5 0.8 0
0
0 0.9 0
0.5 0
0 0
, Q = I4, R = 0.5I4.
5. Unstable Kalman 4D (n = 4): A =
 1.4 0.6 0
0
0 1.3 0.5 0
0
0 1.2 0.4
0
0
0 1.1
, Q = 0.5I4, R = 0.25I4.
Table 1: Exact global Schatten-p Lipschitz constant θglob(γ) (Theorem 3.1(a)) versus classical
Lee–Lim bound θLL(γ) = γ/(1 + γ).
Gain γ
θLL(γ)
θglob(γ)
Gap 1 −θLL
Gap 1 −θglob
Gap speedup
Ratio θLL/θglob
0.01
0.009901
0.002488
0.990099
0.997512
1.01×
3.98×
0.10
0.090909
0.023823
0.909091
0.976177
1.07×
3.82×
1.00
0.500000
0.171573
0.500000
0.828427
1.66×
2.91×
10.00
0.909091
0.536675
0.090909
0.463325
5.10×
1.69×
100.00
0.990099
0.819002
0.009901
0.180998
18.28×
1.21×
1000.00
0.999001
0.938723
0.000999
0.061277
61.34×
1.06×
10


Table 2: Fixed-point spectral rates and contraction bounds across five explicitly specified
benchmark systems (initialized at X0 = Q; Iters reports the first 1-indexed step m ≥1 with
d∞(Xm−1, Xm) < 10−12; contraction bounds evaluated from unrounded double-precision invari-
ants).
System
γ
δ
ρ(L(X∗))2
∥M(X∗)∥2
op
θbox
θglob
θLL
Iters
Scalar high-gain (n = 1)
100.0000
1.000
0.0098
0.0098
0.4902
0.8190
0.9901
8
Commuting 3D (n = 3)
125.0000
0.200
0.1860
0.1860
0.7952
0.8364
0.9921
19
Lower-truncated 3D (n = 3)
0.6356
3.000
0.0615
0.0616
0.0807
0.1224
0.3886
11
Singular A 4D (rank 3)
11.8780
0.500
0.2026
0.2826
0.5322
0.5641
0.9223
19
Unstable Kalman 4D (n = 4)
24.3699
0.125
0.4387
0.5071
0.6687
0.6687
0.9606
36
10−2
10−1
100
101
102
103
Dimensionless signal-to-noise gain γ = ‖Q−1/2AR−1/2‖2
op
10−3
10−2
10−1
100
Guaranteed contraction gap 1 −θ
18.3 ×  faster at γ = 100
(61 ×  at γ = 103)
(a) Exact Global Schatten-p Contraction Gap vs. Classical Bound
Exact global gap 1 −θglob(γ) =
2
√1 + γ + 1
Classical Lee–Lim gap 1 −
γ
1 + γ =
1
1 + γ
10−3
10−2
10−1
100
101
Process–measurement noise-floor product δ = λmin(Q1/2RQ1/2)
0.0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
0.8
0.9
Three-phase box bound θbox(γ, δ, μ) (n = 1 exact)
(b) Three-Phase Invariant-Box Law (δ −
c = (1 + γ)−3/2, δ +
c = (1 + γ)−1/2)
γ = 1 (δ −
c = 0.354, δ +
c = 0.707)
γ = 10 (δ −
c = 0.027, δ +
c = 0.302)
γ = 100 (δ −
c = 0.001, δ +
c = 0.100)
Figure 1: (a) Guaranteed global Schatten-p contraction gap 1 −θglob(γ) = 2/(√1 + γ + 1)
versus classical Lee–Lim gap 1/(1 + γ): exact quadratic speedup as γ →∞(18.3× at γ = 100,
61.3× at γ = 1000).
(b) Three-phase invariant-box contraction law θbox(γ, δ, µ) in n = 1
(where µ = (1 + γ)δ and the bound is exact across all three phases): upper-truncated Phase I
(δ < δ−
c = (1 + γ)−3/2), interior-peak Phase II (δ−
c ≤δ ≤δ+
c ), and lower-truncated Phase III
(δ > δ+
c = (1 + γ)−1/2), with both phase boundaries marked by circles.
0.0
2.5
5.0
7.5
10.0
12.5
15.0
17.5
Riccati iteration k
10−7
10−6
10−5
10−4
10−3
10−2
10−1
100
101
Schatten-p geodesic distance dp(Xk, X * )
(a) Unstable 4D Kalman Convergence Across All p ∈{1, 2, ∞}
Thompson d∞(Xk, X * )
Riemannian d2(Xk, X * )
Trace-Finsler d1(Xk, X * )
Sharp global θk
glob (θ = 0.669)
Lee--Lim θk
LL (θ = 0.961)
10−3
10−2
10−1
100
101
Scaling s along ray X(s) = sR−1
0.0
0.2
0.4
0.6
0.8
Instantaneous contraction ‖DΦ(X)‖Sp = ‖M(X)‖2
op
Box entry s = δ
(b) Exact Peak Attainment at X * = (1 + γ)−1/2R−1 (3D System)
Exact Jacobian norm ‖M(sR−1)‖2
op
Global sharp ceiling θglob = 0.8364
Box ceiling θbox = 0.7952
Exact peak s * = (1 + γ)−1/2 = 0.0891
Figure 2: (a) Convergence of the unstable 4D Kalman system in Thompson (d∞), Riemannian
(d2), and trace-Finsler (d1) metrics compared with our sharp global envelope θk
glob (θglob = 0.669)
and classical Lee–Lim θk
LL (θLL = 0.961). (b) Exact peak attainment ∥M(sR−1)∥2
op = θglob(γ) at
s∗= (1 + γ)−1/2 on the 3D commuting system, alongside the Phase-III lower-box entry s = δ.
11


7
Discussion and Open Directions
We have established the exact global Schatten-p Finsler Lipschitz constant θglob(γ) = (√1 + γ −
1)/(√1 + γ + 1) and three-phase invariant-box contraction law for the discrete algebraic Riccati
map across all dimensions n ≥1 and all p ∈[1, ∞]. Two natural open problems follow directly
from our framework:
1. Semidefinite Q, R ⪰0 multi-step contraction.
Extending the noise-floor splitting
In −M(X)M(X)⊤= ΣQ(X) + ΣR(X) to observable/stabilizable pairs with singular Q ⪰0
or R ⪰0 via k-step controllability and observability Gramians.
2. Bures–Wasserstein Riccati contraction constants. Determining whether the exact
Bures–Wasserstein (optimal transport) Lipschitz constant of Φ on Pn admits an analogous
closed-form expression in (γ, δ, µ).
Reproducibility and Open-Source Code
All numerical experiments, tables, figures, and automated tests (4/4 pytest modules) are openly
archived under the MIT license at:
https://github.com/lluiseriksson/riccati-schatten-contraction.
References
[1] R. Bhatia, Positive Definite Matrices, Princeton University Press, Princeton, NJ, 2007.
[2] P. Bougerol, Kalman filtering with random coefficients and contractions, SIAM J. Control
Optim. 31 (1993), 942–959.
[3] P. Lancaster and L. Rodman, Algebraic Riccati Equations, Oxford University Press, Oxford,
1995.
[4] J. Lawson and Y. Lim, The geometric mean, matrices, metrics, and more, Amer. Math.
Monthly 108 (2001), 797–812.
[5] H. Lee and Y. Lim, Invariant metrics, contractions and nonlinear matrix equations, Nonlin-
earity 21 (2008), 857–878.
[6] Y. Lim and M. Pálfia, Matrix power means and the Karcher mean, J. Funct. Anal. 262 (2012),
1498–1514.
[7] C. Liverani and M. P. Wojtkowski, Generalization of the Hilbert metric to the space of positive
definite matrices, Pacific J. Math. 166 (1994), 339–355.
[8] A. C. Thompson, On certain contraction mappings in a partially ordered vector space, Proc.
Amer. Math. Soc. 14 (1963), 438–443.
12
