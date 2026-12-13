# Sharp Non-Asymptotic Shadow-Energy Geometry, Symmetric Splitting Metrics, Nonlinear Peano-Kernel Defects, and Conformal Dissipation for Symplectic Integrators

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3QE5CNAMRJ8TCSBT/](https://airr.science/papers/ARR-2026-3QE5CNAMRJ8TCSBT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3QE5CNAMRJ8TCSBT/ARR-2026-3QE5CNAMRJ8TCSBT-v1.pdf](https://airr.science/papers/ARR-2026-3QE5CNAMRJ8TCSBT/ARR-2026-3QE5CNAMRJ8TCSBT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3QE5CNAMRJ8TCSBT` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** symplectic integrators, Stormer-Verlet, modified Hamiltonian, symmetric splitting methods, Peano kernel, shadow energy, conformal symplectic splitting, optimal damping
- **AIRR-RATING-1.4 Screening:** 3.80/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24652357](https://doi.org/10.5281/zenodo.24652357) · **ARK:** [ark:/77985/a1arr20263qe5cnamrj8tcsbt.v1](https://n2t.net/ark:/77985/a1arr20263qe5cnamrj8tcsbt.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Non-Asymptotic Shadow-Energy Geometry, Symmetric Splitting Metrics, Nonlinear Peano-Kernel Defects, and Conformal Dissipation for Symplectic Integrators. AIRR.SCIENCE, ARR-2026-3QE5CNAMRJ8TCSBT (v1). https://airr.science/papers/ARR-2026-3QE5CNAMRJ8TCSBT/ https://doi.org/10.5281/zenodo.24652357

```bibtex
@article{arr_2026_3qe5cnamrj8tcsbt,
  author  = {Lluis Eriksson},
  title   = {{Sharp Non-Asymptotic Shadow-Energy Geometry, Symmetric Splitting Metrics, Nonlinear Peano-Kernel Defects, and Conformal Dissipation for Symplectic Integrators}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3QE5CNAMRJ8TCSBT (v1)},
  url     = {https://airr.science/papers/ARR-2026-3QE5CNAMRJ8TCSBT/},
  doi     = {10.5281/zenodo.24652357},
}
```

## Abstract

We establish four self-contained, sharp non-asymptotic structural theorems governing modified Hamiltonians, all-time energy envelopes, nonlinear shadow-energy defects, and conformal dissipation for symplectic integrators on separable Hamiltonian systems H(q,p) = (1/2) p^T M^{-1} p + V(q). First, for coupled quadratic Hamiltonians, we sum the Baker-Campbell-Hausdorff series to all orders into an exact closed-form modified Hamiltonian for Stormer-Verlet, prove the sharp four-method energy excursion hierarchy, and establish two-sided symplectic phase-velocity bracketing 2 arctan(theta/2) < theta < 2 arcsin(theta/2). Second, for any palindromic s-stage symmetric splitting of order 2p, time-reversibility yields an explicit purely diagonal positive-definite invariant metric and exact 1 + O(theta^{2p}) energy ratio. Third, for general C^3 nonlinear potentials, exact Peano-kernel defect identities prove sharp stiffness-independent bounds (M_3/12)||Delta q||^3 (KDK shadow energy) and (M_3/24)||Delta q||^3 (Implicit Midpoint). Fourth, for symmetric conformal symplectic splitting of damped systems, we prove exact conformal symplecticity, an exact nonlinear shadow-energy dissipation identity, damping-invariant Schur stability (0 < theta_d < 2), and the unique closed-form optimal damping eta_*(theta).

## Full Text

Sharp Non-Asymptotic Shadow-Energy Geometry,
Symmetric Splitting Metrics, Nonlinear Peano-Kernel
Defects, and Conformal Dissipation for Symplectic
Integrators
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four self-contained, sharp non-asymptotic structural theorems governing
modified Hamiltonians, all-time energy envelopes, nonlinear shadow-energy defects, and
conformal dissipation for symplectic integrators on separable Hamiltonian systems H(q, p) =
1
2p⊤M −1p + V (q) (M = M ⊤≻0 on Rd).
First, for coupled quadratic Hamiltonians
V (q) = 1
2q⊤Kq (K ≻0) with eigenfrequencies 0 < ω1 ≤· · · ≤ωd and θj := ωjh, we derive
the exact invariant quadratic forms IKDK
h
, IDKD
h
, and ISE
h , construct the exact closed-form
modified Hamiltonian eHKDK
h
= Pd
j=1
2 arcsin(θj/2)
θj√
1−θ2
j /4 IKDK
h,j
(convergent as an h-power series on
|θd| < 2), prove the sharp all-time energy excursion hierarchy across Explicit Euler, Symplectic
Euler (2θd/(2 −θd)), St¨ormer–Verlet (θ2
d/(4 −θ2
d)), and Implicit Midpoint (0), and establish
sharp two-sided symplectic phase-velocity bracketing 2 arctan(θ/2) < θ < 2 arcsin(θ/2).
Second, for any palindromic s-stage symmetric symplectic splitting Φh of order 2p, we prove
that time-reversibility forces its 2 × 2 modal transfer matrix to have identical diagonal
entries Ps(θ2) (a polynomial in θ2 of degree at most s) and admits an explicit purely
diagonal positive-definite invariant metric Gs(θ) whenever |Ps(θ2)| < 1, yielding the exact
all-time energy excursion ratio κs(θ) = max
(Ms)2
12/(1−P 2
s ), (1−P 2
s )/(Ms)2
12

= 1+O(θ2p).
Third, for general nonlinear potentials V ∈C3(Rd) and arbitrary h > 0, we prove exact
Peano-kernel defect identities showing that the nonlinear St¨ormer–Verlet shadow energy
EKDK
h
(q, p) = H(q, p) −h2
8 ∥M −1/2∇V (q)∥2
2 and the Implicit Midpoint true energy H satisfy
|∆EKDK
h
| ≤
M3
12 ∥∆q∥3
2 and |∆HIM| ≤
M3
24 ∥∆q∥3
2 (sharp for cubic potentials, opposite in
sign, and strictly independent of linear stiffness K).
Fourth, for symmetric conformal
symplectic splitting ΨCS
h
= Dh/2 ◦ΦKDK
h
◦Dh/2 of damped Hamiltonian systems (γ > 0),
we prove exact conformal symplecticity (ΨCS
h )∗ω = e−γhω, an exact nonlinear shadow-
energy dissipation identity, damping-invariant Schur stability (0 < θd < 2 for every γ > 0),
exact underdamped modulus |λ±| = e−γh/2, and the unique closed-form optimal damping
η∗(θ) = 2 arccosh(|1 −θ2/2|−1) for all θ ∈(0, 2) \ {
√
2}. All four theorems are verified across
255 randomized and structured benchmarks with zero bound violations.
Keywords: symplectic integrators, St¨ormer–Verlet, modified Hamiltonian, symmetric splitting
methods, Peano kernel, shadow energy, conformal symplectic splitting, optimal damping.
MSC 2020: 65P10, 37M15, 70H05, 65L06, 34D20.
1
Introduction
Symplectic integrators preserve the canonical two-form ω = Pd
i=1 dqi ∧dpi on phase space R2d
and exhibit remarkable long-time energy fidelity on Hamiltonian systems [1, 4, 5, 6]. For a
1
AIRR.SCIENCE  ·  ARR-2026-3QE5CNAMRJ8TCSBT v1  [math.NA]  29 Nov 2026


separable Hamiltonian
H(q, p) := 1
2p⊤M−1p + V (q),
(q, p) ∈Rd × Rd,
(1)
with symmetric positive definite mass matrix M = M⊤≻0 and smooth potential V : Rd →R,
the canonical equations ˙q = M−1p, ˙p = −∇V (q) are commonly integrated by kick–drift–kick
(KDK) St¨ormer–Verlet ΦKDK
h
,
p1/2 = p0 −h
2∇V (q0),
q1 = q0 + hM−1p1/2,
p1 = p1/2 −h
2∇V (q1),
(2)
higher-order palindromic compositions thereof [7, 8], or the implicit midpoint rule ΦIM
h
[1]. In
dissipative mechanics ˙q = M−1p, ˙p = −∇V (q) −γp (γ > 0), conformal symplectic splittings
ΨCS
h
= Dh/2 ◦ΦKDK
h
◦Dh/2 preserve the exact exponential contraction of ω [9, 10].
Classical backward error analysis explains long-time near-conservation of energy via asymp-
totic Baker–Campbell–Hausdorff (BCH) series for a truncated modified Hamiltonian valid over
exponentially long times for analytic potentials [2, 3, 1]. Yet four fundamental non-asymptotic,
exact questions deserve a unified, elementary, closed-form treatment without asymptotic trunca-
tion:
1. All-orders modified Hamiltonian, exact energy envelopes, and phase bracketing (Theo-
rem 2.1): For coupled quadratic Hamiltonians, what is the exact closed-form all-orders
modified Hamiltonian eHKDK
h
, what are the sharp all-time energy excursion constants across
Explicit Euler, Symplectic Euler, St¨ormer–Verlet, and Implicit Midpoint, and how do
Verlet and Implicit Midpoint bracket the exact phase velocity?
2. Universal diagonal invariant metrics for arbitrary symmetric splittings (Theorem 3.1): For
any palindromic s-stage symmetric splitting of order 2p (including Yoshida and Suzuki
schemes), how does time-reversibility produce an explicit purely diagonal positive-definite
invariant metric Gs(θ) and exact 1 + O(θ2p) all-time energy ratio?
3. Exact nonlinear shadow-energy Peano-kernel defect laws (Theorem 4.1): For arbitrary
nonlinear V ∈C3(Rd) and any step size h > 0, what exact integral identities govern the one-
step defect of the nonlinear KDK shadow energy EKDK
h
(q, p) = H(q, p)−h2
8 ∥M−1/2∇V (q)∥2
2
and the Implicit Midpoint energy H, and why are both bounds completely independent of
arbitrarily large linear stiffness K?
4. Conformal symplectic stability, optimal damping, and nonlinear dissipation (Theorem 5.1):
For symmetric conformal splitting ΨCS
h
under linear damping γ > 0, why is the asymptotic
stability threshold 0 < θd < 2 strictly independent of γ, what unique closed-form damping
η∗(θ) minimizes the spectral radius, and what exact nonlinear shadow-energy dissipation
law governs damped anharmonic oscillators?
Notation and Modal Coordinates
Throughout, d ≥1, M = M⊤≻0, and ∥· ∥2 denotes the Euclidean norm on Rd. For a
quadratic potential V (q) =
1
2q⊤Kq with K = K⊤≻0, the symmetrized stiffness matrix
W := M−1/2KM−1/2 ≻0 admits an orthonormal spectral decomposition W = UΩ2U⊤with
U⊤U = Id and Ω= diag(ω1, . . . , ωd), 0 < ω1 ≤· · · ≤ωd. Introducing the canonical normal-mode
coordinates
ˆq := Ω1/2U⊤M1/2q,
ˆp := Ω−1/2U⊤M−1/2p,
(3)
we have dˆq ∧dˆp = dq ∧dp (a linear symplectomorphism) and H(q, p) = Pd
j=1 Hj(ˆqj, ˆpj)
with Hj(ˆqj, ˆpj) := 1
2ωj(ˆq2
j + ˆp2
j). Every linear integrator decouples into d independent 2 × 2
2


blocks parameterized by the dimensionless frequencies θj := ωjh > 0. For V ∈C3(Rd), we
write D3V (q)[v, v, v] :=
d3
ds3


s=0 V (q + sv) and define the symmetric trilinear operator norm
∥D3V (q)∥op := sup∥v∥2=1 |D3V (q)[v, v, v]|.
2
Exact Modified Hamiltonian, All-Time Envelopes, and Phase
Bracketing
On each normal mode (ˆqj, ˆpj) with θ = ωjh, KDK St¨ormer–Verlet (2) acts via the symplectic
matrix
S(θ) :=

1 −θ2/2
θ
−θ(1 −θ2/4)
1 −θ2/2

∈SL(2, R).
(4)
Comparing KDK Verlet, drift–kick–drift (DKD) Verlet (q1/2 = q0 + h
2M−1p0, p1 = p0 −hKq1/2,
q1 = q1/2 + h
2M−1p1), Symplectic Euler (p1 = p0 −hKq0, q1 = q0 + hM−1p1), Explicit Euler
(q1 = q0 + hM−1p0, p1 = p0 −hKq0), and Implicit Midpoint (q1 −q0 =
h
2M−1(p0 + p1),
p1 −p0 = −h
2K(q0 + q1)) yields the following exact structural hierarchy.
Theorem 2.1 (Exact All-Orders Modified Hamiltonian, Energy Hierarchy, and Phase Bracket-
ing). Consider H(q, p) = 1
2p⊤M−1p+ 1
2q⊤Kq with M, K ≻0, eigenfrequencies 0 < ω1 ≤· · · ≤ωd,
and θj := ωjh.
(a) Exact invariants, all-orders modified Hamiltonian, and sharp Verlet envelope.
For every 0 < h < 2/ωd, KDK St¨ormer–Verlet preserves identically the positive-definite
shadow energy
IKDK
h
(q, p) := H(q, p) −h2
8 ∥M−1/2Kq∥2
2 = 1
2p⊤M−1p + 1
2q⊤

K −h2
4 KM−1K

q, (5)
and coincides with the exact time-h canonical Hamiltonian flow ΦKDK
h
= exp(hX e
HKDK
h
) of
the all-orders modified Hamiltonian
eHKDK
h
(q, p) :=
d
X
j=1
2 arcsin(θj/2)
θj
q
1 −θ2
j/4
IKDK
h,j
(ˆqj, ˆpj),
(6)
where IKDK
h,j
(ˆqj, ˆpj) = 1
2ωj
(1−θ2
j/4)ˆq2
j +ˆp2
j

. Analogously, DKD Verlet preserves IDKD
h
(q, p) :=
H(q, p) −h2
8 ∥K1/2M−1p∥2
2. For both KDK and DKD Verlet and every z0 = (q0, p0) ∈
R2d \ {0},

1 −θ2
d
4

H(z0) ≤H(zn) ≤
1
1 −θ2
d/4 H(z0)
∀n ∈Z,
(7)
yielding the sharp relative energy excursion supn∈Z
|H(zn)−H(z0)|
H(z0)
≤
θ2
d
4−θ2
d (tight on mode
d with ˆqd,0 = 0, ˆpd,0 ̸= 0 and all other modes zero for KDK—or ˆpd,0 = 0, ˆqd,0 ̸= 0 for
DKD—where the supremum over n ∈Z equals
θ2
d
4−θ2
d whenever 2
π arcsin(θd/2) /∈Q, and is
attained at any finite integer n with 2n arcsin(θd/2) ≡π
2 (mod π)).
(b) Exact four-method energy hierarchy. For every h > 0 and z0 ∈R2d \ {0}:
 Explicit Euler: H(En
hz0) = Pd
j=1(1 + θ2
j)nHj(z0) ≥(1 + θ2
1)nH(z0) for all n ≥0
(unconditional exponential blow-up).
3


 Symplectic Euler (0 < θd < 2): preserves ISE
h (q, p) := H(q, p) −h
2p⊤M−1Kq ≻0
identically and satisfies
2 −θd
2 + θd
H(z0) ≤H(zn) ≤2 + θd
2 −θd
H(z0)
∀n ∈Z.
(8)
 Implicit Midpoint: unconditionally preserves H((ΦIM
h )nz0) = H(z0) for all h > 0 and
all n ∈Z.
(c) Sharp symplectic phase-velocity bracketing. On each mode θ ∈(0, 2), Implicit
Midpoint and St¨ormer–Verlet have exact per-step rotation angles ϕIM(θ) = 2 arctan(θ/2)
and ϕSV(θ) = 2 arcsin(θ/2), bracketing the exact flow angle θ strictly with non-asymptotic
bounds (asymptotically sharp as θ →0+)
θ3
12(1 + θ2/4) < θ −ϕIM(θ) < θ3
12,
θ3
24 < ϕSV(θ) −θ <
θ3
12
p
1 −θ2/4
1 +
p
1 −θ2/4
.
(9)
Proof. (a) In modal coordinates (3), ∥M−1/2Kq∥2
2 = Pd
j=1 ω3
j ˆq2
j , so IKDK
h
(q, p) = Pd
j=1 IKDK
h,j
(ˆqj, ˆpj)
with quadratic form matrix 1
2ωjQθj, Qθ := diag(a, 1) where a := 1 −θ2/4 > 0. Direct matrix
multiplication using (1 −θ2/2)2 + θ2a = 1 gives
S(θ)⊤QθS(θ) =

a(1 −θ2/2)2 + θ2a2
a(1 −θ2/2)θ −(1 −θ2/2)θa
a(1 −θ2/2)θ −(1 −θ2/2)θa
aθ2 + (1 −θ2/2)2

=
a
0
0
1

= Qθ,
proving exact invariance of IKDK
h
(and symmetrically IDKD
h
for DKD Verlet, whose modal matrix
is SDKD(θ) =
1 −θ2/2
θ(1 −θ2/4)
−θ
1 −θ2/2

= S(−θ)⊤= RS(θ)⊤R with momentum-reversal matrix
R := diag(1, −1), directly preserving diag(1, a) since SDKD(θ)⊤diag(1, a)SDKD(θ) = diag(1, a)).
Next, define the canonical rescaling xj := a1/4
j
ˆqj, yj := a−1/4
j
ˆpj (dxj ∧dyj = dˆqj ∧dˆpj).
Conjugating S(θj) by Dj := diag(a1/4
j
, a−1/4
j
) yields the exact planar rotation
DjS(θj)D−1
j
=
1 −θ2
j/2
θj√aj
−θj√aj
1 −θ2
j/2

=
 cos ϕj
sin ϕj
−sin ϕj
cos ϕj

,
ϕj := 2 arcsin(θj/2) ∈(0, π),
since cos ϕj = 1 −2 sin2(ϕj/2) = 1 −θ2
j/2 and sin ϕj = 2 sin(ϕj/2) cos(ϕj/2) = θj
q
1 −θ2
j/4 > 0.
In canonical coordinates (xj, yj), IKDK
h,j
= 1
2ωj√aj(x2
j + y2
j ), so the Hamiltonian ηjIKDK
h,j
=
ϕj
2h(x2
j + y2
j ) with ηj :=
ϕj
θj√aj generates exact clockwise rotation by angle ϕj over time h, proving
(6) (note that ηj is real-analytic in θ2
j for |θj| < 2, so the h-power-series rearrangement of the
modified Hamiltonian converges absolutely for all |θd| < 2, in contrast to the formal double Lie
series of BCH whose radius of convergence can be smaller [2, 1]). Because (1 −θ2
d/4)H(z) ≤
IKDK
h
(z) ≤H(z) for all z ∈R2d and IKDK
h
(zn) = IKDK
h
(z0), we obtain (1 −θ2
d/4)H(z0) ≤
IKDK
h
(zn) ≤H(zn) ≤(1 −θ2
d/4)−1IKDK
h
(zn) ≤(1 −θ2
d/4)−1H(z0), establishing (7). On mode d
with ˆqd,0 = 0, ˆpd,0 ̸= 0, we have Ih,d(z0) = Hd(z0) and (xd,n, yd,n) = a−1/4
d
ˆpd,0(sin(nϕd), cos(nϕd)),
so Hd(zn)/Hd(z0) = a−1
d
sin2(nϕd) + cos2(nϕd) = 1 +
θ2
d
4−θ2
d sin2(nϕd), attaining
θ2
d
4−θ2
d whenever
supn sin2(nϕd) = 1.
(b) In modal coordinates, Explicit Euler acts on mode j via E(θj) =
 1
θj
−θj
1

, satisfying
E(θj)⊤E(θj) = (1 + θ2
j)I2, so Hj(E(θj)nzj,0) = (1 + θ2
j)nHj(zj,0).
Symplectic Euler acts
via SSE(θ) =
1 −θ2
θ
−θ
1

, and direct verification shows SSE(θ)⊤QSE(θ)SSE(θ) = QSE(θ) for
4


QSE(θ) :=

1
−θ/2
−θ/2
1

, proving exact invariance of ISE
h . Since QSE(θ) has eigenvalues 1±θ/2
with orthogonal eigenvectors v± :=
1
√
2(1, ∓1)⊤(QSE(θ)v+ = (1 + θ/2)v+ and QSE(θ)v−=
(1 −θ/2)v−), we have (1 −θd/2)H ≤ISE
h
≤(1 + θd/2)H, which immediately yields (8) (and
relative excursion ≤
2θd
2−θd ); moreover, conjugating SSE(θd) by QSE(θd)1/2 produces an exact
planar rotation by angle ϕd = 2 arcsin(θd/2), so initializing mode d along v+ (where ISE
h,d =
(1 + θd/2)Hd) yields Hd(zn)/Hd(z0) = 1 +
2θd
2−θd sin2(nϕd), proving sharpness of (8) whenever
supn sin2(nϕd) = 1. Implicit Midpoint acts via the Cayley matrix C(θ) =
I2 −θ
2J2
−1I2 +
θ
2J2

=
1
1+θ2/4
1 −θ2/4
θ
−θ
1 −θ2/4

∈SO(2) (where J2 =
 0
1
−1
0

), which is orthogonal for
every θ > 0 and rotates by exact angle ϕIM(θ) = 2 arctan(θ/2), conserving H identically.
(c) Set u := θ/2 ∈(0, 1). For Implicit Midpoint,
θ −ϕIM(θ) = 2(u −arctan u) = 2
Z u
0
t2
1 + t2 dt.
Since (1 + u2)−1 < (1 + t2)−1 < 1 on (0, u) and
R u
0 t2 dt = u3/3 = θ3/24, we obtain the first pair
of strict bounds in (9). For St¨ormer–Verlet,
ϕSV(θ) −θ = 2(arcsin u −u) = 2
Z u
0

1
√
1 −t2 −1

dt = 2
Z u
0
t2
√
1 −t21 +
√
1 −t2 dt.
Because t 7→
√
1 −t2(1+
√
1 −t2) is strictly decreasing on [0, u] from 2 to
√
1 −u2(1+
√
1 −u2),
bounding the denominator by its endpoint values proves the second pair of strict bounds in
(9).
3
Universal Diagonal Invariant Metrics for Symmetric s-Stage
Splittings
Consider an arbitrary palindromic s-stage symmetric composition of KDK St¨ormer–Verlet steps
[7, 8, 1]:
Φh := ΦKDK
αsh ◦· · · ◦ΦKDK
α1h ,
αs+1−k = αk (∀k ∈{1, . . . , s}),
s
X
k=1
αk = 1.
(10)
Notable instances include classical St¨ormer–Verlet (s = 1, α1 = 1), Yoshida’s fourth-order triple-
jump scheme (s = 3, α1 = α3 = (2−21/3)−1, α2 = −21/3(2−21/3)−1) [7], and Suzuki’s five-stage
fourth-order fractal scheme (s = 5, α1 = α2 = α4 = α5 = (4−41/3)−1, α3 = 1−4α1) [8]. On each
normal mode θ = ωjh, Φh acts via the product transfer matrix Ms(θ) := S(αsθ) · · · S(α1θ) ∈
SL(2, R).
Theorem 3.1 (Universal Diagonal Invariant Metric and Order-2p Energy Envelope). Let Φh
be any palindromic s-stage symmetric splitting (10) applied to a coupled quadratic Hamiltonian
H(q, p) = 1
2p⊤M−1p + 1
2q⊤Kq (M, K ≻0).
(a) Exact time-reversal diagonal symmetry and purely diagonal invariant metric.
For every θ ∈R, the modal transfer matrix Ms(θ) =
as(θ)
bs(θ)
cs(θ)
ds(θ)

∈SL(2, R) satisfies
as(θ) = ds(θ) =: Ps(θ2) (a polynomial in θ2 of degree at most s with Ps(0) = 1), while
bs(θ) and cs(θ) are odd polynomials in θ. Whenever |Ps(θ2)| < 1, we have bs(θ) ̸= 0,
5


−bs(θ)cs(θ) = 1 −Ps(θ2)2 > 0, and with σ := sgn(bs(θ)) ∈{±1} the purely diagonal
positive-definite matrix
Gs(θ) := diag
−σcs(θ), σbs(θ)

≻0
(11)
is exactly invariant under Ms(θ), i.e., Ms(θ)⊤Gs(θ)Ms(θ) = Gs(θ).
(b) Sharp all-time energy ratio and order-2p scaling. Whenever |Ps(θ2
j)| < 1 for every
mode j ∈{1, . . . , d}, defining
κs(θ) := max

bs(θ)2
1 −Ps(θ2)2 , 1 −Ps(θ2)2
bs(θ)2

≥1,
(12)
each modal energy satisfies κs(θj)−1Hj(z0) ≤Hj(zn) ≤κs(θj)Hj(z0) for all n ∈Z, and
hence the total energy satisfies

max
1≤j≤d κs(θj)
−1
H(z0) ≤H(zn) ≤

max
1≤j≤d κs(θj)

H(z0)
∀n ∈Z.
(13)
Moreover, if Φh has classical order 2p (p ≥1), then κs(θ) −1 = O(θ2p) as θ →0.
Proof. (a) Let R := diag(1, −1) be the momentum-reversal involution (R2 = I2). Directly from
(4), RS(αθ)R =

1 −α2θ2/2
−αθ
αθ(1 −α2θ2/4)
1 −α2θ2/2

= S(−αθ) = S(αθ)−1. Using palindromicity
αs+1−k = αk, we obtain simultaneously
RMs(θ)R =
RS(αsθ)R

· · ·
RS(α1θ)R

= S(−αsθ) · · · S(−α1θ) = Ms(−θ)
and
RMs(θ)R = S(αsθ)−1 · · · S(α1θ)−1 =
S(α1θ) · · · S(αsθ)
−1 = Ms(θ)−1.
Because det Ms(θ) = 1, Ms(θ)−1 =
 ds
−bs
−cs
as

, whereas RMs(θ)R =
 as
−bs
−cs
ds

. Equating
the two gives as(θ) = ds(θ) identically, and equating Ms(−θ) = RMs(θ)R shows that as(θ) =
Ps(θ2) is even while bs(θ), cs(θ) are odd. Since S(0) = I2, Ps(0) = 1. To verify degθ2 Ps ≤s,
we check by induction on k ≥1 that any product Mk = S(αkθ)Mk−1 satisfies degθ(ak) ≤2k,
degθ(bk) ≤2k −1, degθ(ck) ≤2k + 1, and degθ(dk) ≤2k: this holds for k = 1 directly from
(4), and left-multiplying by S(αk+1θ) gives degθ(ak+1) ≤max(2 + 2k, 1 + 2k + 1) = 2(k + 1),
degθ(bk+1) ≤max(2 + 2k −1, 1 + 2k) = 2(k + 1) −1, degθ(ck+1) ≤max(3 + 2k, 2 + 2k + 1) =
2(k + 1) + 1, and degθ(dk+1) ≤max(3 + 2k −1, 2 + 2k) = 2(k + 1). Hence Ps(θ2) has degree at
most s in θ2. Now suppose |Ps(θ2)| < 1. From det Ms(θ) = Ps(θ2)2 −bs(θ)cs(θ) = 1, we have
−bs(θ)cs(θ) = 1 −Ps(θ2)2 > 0. Therefore bs(θ) ̸= 0, and with σ := sgn(bs(θ)), both −σcs(θ) > 0
and σbs(θ) > 0, so Gs(θ) ≻0. Direct multiplication using as = ds and a2
s −bscs = 1 verifies
M⊤
s GsMs =

−σcsa2
s + σbsc2
s
−σcsasbs + σbscsas
−σcsasbs + σbscsas
−σcsb2
s + σbsa2
s

=
−σcs(a2
s −bscs)
0
0
σbs(a2
s −bscs)

= Gs.
(b) For a diagonal positive-definite matrix Gs = diag(g1, g2) with g1 = −σcs > 0, g2 =
σbs > 0, its condition number is max(g2/g1, g1/g2). Substituting g1g2 = −bscs = 1 −P 2
s gives
g2/g1 = g2
2/(g1g2) = b2
s/(1 −P 2
s ), so the condition number of Gs(θ) is identically κs(θ) in
(12). Because z⊤
j,nGs(θj)zj,n = z⊤
j,0Gs(θj)zj,0 and λmin(Gs)∥z∥2
2 ≤z⊤Gsz ≤λmax(Gs)∥z∥2
2, it
follows immediately that κs(θj)−1Hj(z0) ≤Hj(zn) ≤κs(θj)Hj(z0); summing over j = 1, . . . , d
proves (13). Finally, if Φh has order 2p, then Ms(θ) agrees with the exact harmonic rotation
6


 cos θ
sin θ
−sin θ
cos θ

through degree 2p in θ. By parity, the even error Ps(θ2) −cos θ = O(θ2p+2)
and the odd error bs(θ) −sin θ = O(θ2p+1). Consequently,
bs(θ)2 = sin2 θ + O(θ2p+2),
1 −Ps(θ2)2 = sin2 θ + O(θ2p+2),
and dividing by 1 −Ps(θ2)2 = θ2(1 + O(θ2)) yields
bs(θ)2
1−Ps(θ2)2 = 1 + O(θ2p), hence κs(θ) −1 =
O(θ2p).
4
Exact Nonlinear Shadow-Energy Peano-Kernel Defect Laws
We now drop all linearity assumptions and consider general nonlinear separable Hamiltonians
H(q, p) = 1
2p⊤M−1p + V (q) with M = M⊤≻0 and V ∈C3(Rd). Motivated by (5), define the
nonlinear KDK shadow energy
EKDK
h
(q, p) := H(q, p) −h2
8


M−1/2∇V (q)


2
2.
(14)
Remarkably, for every step size h > 0 and every nonlinear C3 potential V , the exact one-step
energy defects of both KDK St¨ormer–Verlet (in EKDK
h
) and Implicit Midpoint (in H) collapse to
exact quadrature Peano kernels involving only the third derivative D3V .
Theorem 4.1 (Exact Nonlinear Shadow-Energy Peano-Kernel Defects and Stiffness Indepen-
dence). Let M = M ⊤≻0, V ∈C3(Rd), and h > 0.
(a) Exact KDK St¨ormer–Verlet Peano-kernel defect.
For any (q0, p0) ∈R2d, let
(q1, p1) = ΦKDK
h
(q0, p0) via (2) and set ∆q := q1 −q0 = hM−1p1/2. Then
EKDK
h
(q1, p1) −EKDK
h
(q0, p0) =
Z 1
0
t(t −1)
2
D3V (q0 + t∆q)[∆q, ∆q, ∆q] dt.
(15)
Setting M3(q0, q1) := supt∈[0,1] ∥D3V (q0 + t∆q)∥op, we have the sharp bound


EKDK
h
(q1, p1) −EKDK
h
(q0, p0)


 ≤M3(q0, q1)
12
∥∆q∥3
2.
(16)
(b) Exact Implicit Midpoint Peano-kernel defect (half constant, opposite sign).
For any solution (q1, p1) of the Implicit Midpoint equations q1 −q0 = h
2M−1(p0 + p1),
p1 −p0 = −h∇V
 q0+q1
2

with ∆q := q1 −q0,
H(q1, p1)−H(q0, p0) =
Z 1
0
Kmid(t) D3V (q0+t∆q)[∆q, ∆q, ∆q] dt,
Kmid(t) := 1
2 min(t, 1−t)2,
(17)
yielding the sharp bound


H(q1, p1) −H(q0, p0)


 ≤M3(q0, q1)
24
∥∆q∥3
2.
(18)
Both (16) and (18) are attained with exact equality for every cubic anharmonic potential
V (q) =
1
2q⊤Kq + α
3 ⟨e, q⟩3 (∥e∥2 = 1, M3 = 2|α|) along any step with ∆q = λe ∥e
(achievable for every such potential and any λ ̸= 0 by choosing p0 = λ
hMe + h
2∇V (q0) for
KDK, or p0 = λ
hMe+ h
2∇V (q0+ 1
2λe) for Implicit Midpoint), with exact defects −α
6 ⟨e, ∆q⟩3
(KDK) and + α
12⟨e, ∆q⟩3 (Implicit Midpoint).
7


(c) Stiffness-independent N-step telescoping envelope. If V (q) = 1
2q⊤Kq + U(q) with
arbitrarily stiff K = K⊤and supq∈Rd ∥D3U(q)∥op ≤M3 < ∞, then along any N-step
KDK trajectory {(qk, pk)}N
k=0,


EKDK
h
(qN, pN)−EKDK
h
(q0, p0)


 ≤M3
12
N−1
X
k=0
∥qk+1−qk∥3
2 = M3h3
12
N−1
X
k=0
∥M−1pk+1/2∥3
2, (19)
whose defect constant M3/12 is strictly independent of ∥K∥op (while trajectory boundedness
for KDK when K ≻0 still requires the linear stability restriction ωdh < 2), with the
analogous M3
24
PN−1
k=0 ∥qk+1−qk∥3
2 bound for any existing N-step Implicit Midpoint trajectory
in H.
Proof. (a) From (2), p0 = p1/2 + h
2∇V (q0) and p1 = p1/2 −h
2∇V (q1). Expanding the kinetic
energy difference in the M−1-inner product yields the exact identity
1
2p⊤
1 M−1p1 −1
2p⊤
0 M−1p0 = −h
2
∇V (q0) + ∇V (q1)
⊤M−1p1/2 + h2
8

∥M−1/2∇V (q1)∥2
2 −∥M−1/2∇V (q0)∥2
2

= −1
2
∇V (q0) + ∇V (q1)
⊤∆q + h2
8

∥M−1/2∇V (q1)∥2
2 −∥M−1/2∇V (q0)∥2
2

,
since hM−1p1/2 = ∆q. Adding V (q1) −V (q0) and moving the h2
8 terms to the left-hand side
gives
EKDK
h
(q1, p1) −EKDK
h
(q0, p0) = V (q1) −V (q0) −1
2
∇V (q0) + ∇V (q1)
⊤∆q.
Define ψ(t) := V (q0 + t∆q) ∈C3([0, 1]), so ψ′′′(t) = D3V (q0 + t∆q)[∆q, ∆q, ∆q]. Integrating by
parts twice on [0, 1],
Z 1
0
t(t −1)
2
ψ′′′(t) dt =
t(t −1)
2
ψ′′(t)
1
0
−
Z 1
0

t −1
2

ψ′′(t) dt
= −

t −1
2

ψ′(t)
1
0
+
Z 1
0
ψ′(t) dt = ψ(1) −ψ(0) −1
2
ψ′(0) + ψ′(1)

,
proving (15). Since t(t−1)
2
≤0 on [0, 1] with
R 1
0
t(1−t)
2
dt = 1
12, taking absolute values gives (16).
(b) For Implicit Midpoint, 1
2(p⊤
1 M−1p1 −p⊤
0 M−1p0) = (p1 −p0)⊤M−1 p0+p1
2
= −∇V (q0 +
1
2∆q)⊤∆q, so H(q1, p1) −H(q0, p0) = ψ(1) −ψ(0) −ψ′(1/2). Integrating by parts twice on [0, 1
2]
and [1
2, 1] separately:
Z 1/2
0
t2
2 ψ′′′(t) dt +
Z 1
1/2
(1 −t)2
2
ψ′′′(t) dt = −
Z 1/2
0
t ψ′′(t) dt +
Z 1
1/2
(1 −t)ψ′′(t) dt
= −1
2ψ′(1/2) +
Z 1/2
0
ψ′(t) dt −1
2ψ′(1/2) +
Z 1
1/2
ψ′(t) dt
= ψ(1) −ψ(0) −ψ′(1/2),
where the ψ′′(1/2) boundary terms cancel identically because Kmid is continuous at t = 1
2. This
proves (17). Since Kmid(t) ≥0 with
R 1
0 Kmid(t) dt = 1
24, taking absolute values gives (18). For
V (q) = 1
2q⊤Kq + α
3 ⟨e, q⟩3, D3V (q)[∆q⊗3] = 2α⟨e, ∆q⟩3 is constant, directly yielding −α
6 ⟨e, ∆q⟩3
and + α
12⟨e, ∆q⟩3.
(c) Since D3(1
2q⊤Kq) ≡0, D3V ≡D3U is completely independent of K; summing (16) over
k = 0, . . . , N −1 by the triangle inequality proves (19).
8


5
Conformal Symplectic Splitting: Stability, Optimal Damping,
and Dissipation
Consider the linearly damped Hamiltonian system ˙q = M−1p, ˙p = −∇V (q) −γp with damping
constant γ > 0, integrated by the symmetric conformal symplectic splitting [9]
ΨCS
h
:= Dh/2 ◦ΦKDK
h
◦Dh/2,
Dτ(q, p) :=
q, e−γτp

.
(20)
Theorem 5.1 (Conformal Symplecticity, Damping-Invariant Stability, and Optimal Damping).
Let M = M ⊤≻0, γ > 0, h > 0, and η := γh > 0.
(a) Exact conformal symplecticity and nonlinear shadow-energy dissipation. For
every V ∈C3(Rd), ΨCS
h
is exactly conformal symplectic, (ΨCS
h )∗ω = e−γhω, and every step
(q1, p1) = ΨCS
h (q0, p0) (∆q := q1 −q0) obeys the exact shadow-energy dissipation identity
EKDK
h
(q1, p1) −EKDK
h
(q0, p0) = −1 −e−γh
2
∥M−1/2p0∥2
2 −eγh −1
2
∥M−1/2p1∥2
2
+
Z 1
0
t(t −1)
2
D3V (q0 + t∆q)[∆q, ∆q, ∆q] dt.
(21)
In particular, for every quadratic potential V (q) =
1
2q⊤Kq (K ≻0) with 0 < h <
2/ωd, EKDK
h
= IKDK
h
≻0 is an exact nonincreasing discrete Lyapunov function along all
trajectories of ΨCS
h .
(b) Damping-invariant Schur stability and unique closed-form optimal damping.
On each normal mode θ = ωjh > 0 of a quadratic system V (q) = 1
2q⊤Kq, the modal
transfer matrix C(θ, η) := diag(1, e−η/2)S(θ) diag(1, e−η/2) has det C(θ, η) = e−η and
tr C(θ, η) = (1 −θ2/2)(1 + e−η). Consequently:
(i) Asymptotic stability (ρ(C(θ, η)) < 1) holds if and only if 0 < θ < 2, strictly indepen-
dent of γ > 0.
(ii) In the underdamped regime |1 −θ2/2| cosh(η/2) < 1, the eigenvalues are a complex-
conjugate pair with exact modulus |λ±| = e−γh/2 (zero step-size decay-rate error).
(iii) For every θ ∈(0, 2) \ {
√
2}, the spectral radius ρ(C(θ, η)) is uniquely minimized over
η ∈(0, ∞) at the discrete critical damping
η∗(θ) := 2 arccosh

1
|1 −θ2/2|

,
ρ∗(θ) := min
η>0 ρ(C(θ, η)) =
|1 −θ2/2|
1 + θ
p
1 −θ2/4
,
(22)
whereas at the quadrature resonance θ =
√
2, ρ(C(
√
2, η)) = e−η/2 decreases strictly
to 0 as η →∞.
Proof. (a) Since D∗
τω = P
i dqi ∧d(e−γτpi) = e−γτω and (ΦKDK
h
)∗ω = ω, composition gives
(ΨCS
h )∗ω = e−γhω. Write ˜p0 := e−γh/2p0, (q1, ˜p1) := ΦKDK
h
(q0, ˜p0), and p1 := e−γh/2˜p1 (so
˜p1 = eγh/2p1). Because Dh/2 leaves q (and thus V (q) and ∥∇V (q)∥) unchanged,
EKDK
h
(q0, ˜p0) −EKDK
h
(q0, p0) = −1 −e−γh
2
∥M−1/2p0∥2
2,
EKDK
h
(q1, p1) −EKDK
h
(q1, ˜p1) = −eγh −1
2
∥M−1/2p1∥2
2.
Summing these two identities with Theorem 4.1(a) applied to (q0, ˜p0) 7→(q1, ˜p1) establishes (21).
When V is quadratic, D3V ≡0, so EKDK
h
(q1, p1) ≤EKDK
h
(q0, p0) identically.
9


(b) Directly from (4), det C(θ, η) = e−η det S(θ) = e−η and tr C(θ, η) = (1 −θ2/2)(1 + e−η).
By the Jury–Schur criterion for a real quadratic λ2 −tλ + d = 0 with d = e−η ∈(0, 1), both
roots satisfy |λ| < 1 if and only if |t| < 1 + d. Here |t| < 1 + d ⇐⇒|1 −θ2/2|(1 + e−η) <
1 + e−η ⇐⇒|1 −θ2/2| < 1 ⇐⇒0 < θ < 2, proving (i). The discriminant of λ2 −tλ + d = 0 is
∆(θ, η) := t2 −4d = 4e−η
(1 −θ2/2)2 cosh2(η/2) −1

.
Hence ∆< 0 if and only if |1 −θ2/2| cosh(η/2) < 1, in which case λ± are complex conjugates
with |λ±| =
√
d = e−η/2 = e−γh/2, proving (ii). At θ =
√
2, t = 0 so λ± = ±ie−η/2 and ρ = e−η/2.
Now fix θ ∈(0, 2) \ {
√
2}, set c := |1 −θ2/2| ∈(0, 1), and note
√
1 −c2 = θ
p
1 −θ2/4 > 0.
On (0, η∗(θ)], c cosh(η/2) ≤1, so ρ(C(θ, η)) = e−η/2 decreases strictly to u∗:= e−η∗(θ)/2. Since
cosh(η∗/2) = 1/c implies sinh(η∗/2) =
√
1 −c2/c, we have eη∗/2 = (1 +
√
1 −c2)/c and hence
u∗=
c
1+
√
1−c2 = ρ∗(θ).
On [η∗(θ), ∞), setting u := e−η/2 ∈(0, u∗] gives ∆≥0 and the
larger-modulus real root has modulus
g(u) := c(1 + u2) + D(u)
2
,
D(u) :=
p
c2(1 + u2)2 −4u2 > 0
(0 < u < u∗).
Differentiating with respect to u ∈(0, u∗) yields g′(u) =
u
D(u)
cD(u) + c2(1 + u2) −2

. Since
c < 1 and u < 1, we have 2 −c2(1 + u2) > 0, and direct algebra cancels both c4(1 + u2)2 and
4c2u2:
2 −c2(1 + u2)
2 −c2D(u)2 = 4(1 −c2) > 0.
Hence cD(u) < 2 −c2(1 + u2), so g′(u) < 0 on (0, u∗), meaning η 7→ρ(C(θ, η)) is strictly
increasing on [η∗(θ), ∞). Therefore η∗(θ) is the unique global minimizer on (0, ∞) with minimum
value (22).
6
Computational Verification and Explicit Benchmarks
All four theorems were verified programmatically via a self-contained Python suite (symplectic geo.py,
verify all.py, and test symplectic geo.py; four automated unit tests passing in 0.45 s)
across 255 deterministic randomized and structured benchmarks using NumPy default rng
streams.
 Theorem 2.1 suite (seed 202661, 75 coupled oscillators): Across d ∈{2, 4, 6} (25
random SPD pairs (M, K) per d, eigenvalues of M ∈[0.5, 2.5] and K ∈[0.6, 5.0], θd ∼
Unif(0.15, 1.55), integrated 40 steps), the exact modified-Hamiltonian flow exp(hX e
HKDK
h
)
matched ΦKDK
h
to 2.32 × 10−14; relative drifts of IKDK
h
, IDKD
h
, ISE
h , and HIM were at most
5.28 × 10−15; the Explicit Euler growth identity held to 1.21 × 10−14; and the all-time
envelopes (7)–(8) and phase brackets (9) exhibited 0.0 violation (Figure 1).
 Theorem 3.1 suite (seed 202662, 60 palindromic schemes): Testing Verlet (θ ∼
Unif(0.08, 1.85)), Yoshida-4 (θ ∼Unif(0.08, 1.35)), Suzuki-4 (θ ∼Unif(0.08, 2.40)), and
57 random palindromic 3-stage splittings (α1 ∼Unif(0.15, 0.70), α2 = 1 −2α1, θ ∼
Unif(0.08, 0.90), z0 ∼N(0, I2)), diagonal symmetry |as −ds| held to 2.22 × 10−16, metric
invariance ∥M⊤
s GsMs −Gs∥/∥Gs∥held to 5.04 × 10−16, and the κs(θ) all-time envelope
(13) had 0.0 violation across 50-step rollouts (Table 1, Figure 1(a)).
 Theorem 4.1 suite (seed 202663, 60 stiff nonlinear Hamiltonians): Across d ∈
{2, 4, 6} (20 Haar-orthogonal random SPD matrices M with eigenvalues ∼Unif(0.7, 2.0)
and stiff SPD matrices K with eigenvalues ∼Unif(1.0, 40.0), plus anharmonic pertur-
bations U(q) = P
i(ai sin(biqi) + ci
3 q3
i ) with ai ∼Unif(−0.4, 0.4), bi ∼Unif(0.4, 1.1),
10


Table 1: Exact quantitative benchmarks across four dimensionless frequencies θ = ωh (Theo-
rems 2.1, 3.1, and 5.1). Higher-order symmetric splittings reduce the worst-case all-time energy
excursion κs(θ) −1 from O(θ2) (Verlet) to O(θ4) (Yoshida-4 and Suzuki-4), while optimal
conformal damping η∗(θ) attains the exact minimum spectral radius ρ∗(θ).
θ = ωh
Verlet
θ2
4−θ2
Yoshida-4 κY4 −1
Suzuki-4 κS4 −1
Optimal η∗(θ)
Min. radius ρ∗(θ)
0.20
0.010101
0.000125
0.000012
0.4034
0.8173
0.50
0.066667
0.005710
0.000464
1.0567
0.5896
0.80
0.190476
0.049911
0.003225
1.8713
0.3923
1.20
0.562500
0.513810
0.018580
3.8918
0.1429
0.2
0.4
0.6
0.8
1.0
1.2
1.4
1.6
Dimensionless frequency θ = ωh
10−8
10−6
10−4
10−2
100
Exact worst-case energy excursion κs(θ) −1
(a) Universal Splitting Energy Envelopes (Theorems 2.1 and 3.1)
Symplectic Euler 2θ/(2 −θ) (O(θ))
Störmer–Verlet θ2/(4 −θ2) (O(θ2))
Yoshida 4th-order κY4(θ) −1 (O(θ4))
Suzuki 5-stage 4th-order κS4(θ) −1 (O(θ4))
0.25
0.50
0.75
1.00
1.25
1.50
1.75
Dimensionless frequency θ = ωh
10−7
10−6
10−5
10−4
10−3
10−2
10−1
100
Phase error |ϕ(θ) −θ| (rad)
(b) Exact Symplectic Phase-Velocity Bracketing (Theorem 2.1)
Verlet phase advance ϕSV(θ) −θ
Sharp upper bound 
θ3
12√1 −θ2/4(1 + √1 −θ2/4)
Asymptotic lower bound θ3/24
Implicit Midpoint lag θ −ϕIM(θ)
Sharp upper bound θ3/12
Figure 1: (a) Exact all-time energy excursion κs(θ) −1 versus dimensionless frequency θ = ωh
for Symplectic Euler (O(θ)), St¨ormer–Verlet (O(θ2)), Yoshida 4th-order (O(θ4)), and Suzuki
5-stage 4th-order (O(θ4)) (Theorems 2.1–3.1). (b) Exact symplectic phase errors ϕSV(θ) −θ
and θ −ϕIM(θ) tightly trapped by the sharp non-asymptotic bounds (9) (Theorem 2.1(c)).
ci ∼Unif(−0.2, 0.2), q0, p0 ∼N(0, 0.52Id), and ωdh ∼Unif(0.05, 0.4)), 8-point Gauss–
Legendre evaluation of (15) on [0, 1] and piecewise 8-point Gauss–Legendre evaluation
of (17) on [0, 1
2] and [1
2, 1] matched observed one-step defects to 1.30 × 10−14 (KDK) and
1.53 × 10−14 (IM), both stiffness-independent bounds (16) and (18) had 0.0 violation, and
exact cubic sharpness held to 2.88 × 10−15 (Figure 2(a)).
 Theorem 5.1 suite (seed 202664, 60 damped systems): Across random (θ, η) ∈
(0.1, 1.92) × (0.05, 2.5), det C(θ, η) = e−η held to 2.22 × 10−16, underdamped modulus
|λ±| = e−η/2 held to 3.33 × 10−16, optimal damping (22) matched numerical eigenvalues
to 1.25 × 10−8 (the expected O(√εmach) sensitivity of a defective repeated real root), and
the nonlinear conformal dissipation identity (21) (evaluated via 8-point Gauss–Legendre
quadrature on d = 4 anharmonic potentials V (q) = 1
2q⊤Kq + P4
i=1 ai cos(qi) with M
eigenvalues ∼Unif(0.8, 2.0), K eigenvalues ∼Unif(0.5, 4.0), ai ∼Unif(−0.3, 0.3), h = 0.12,
γ = η/h, q0, p0 ∼N(0, 0.62I4)) held to 1.11 × 10−15 (Table 1, Figure 2(b)).
7
Discussion and Open Directions
The four theorems above establish a non-asymptotic algebraic counterpart to backward error
analysis for separable Hamiltonian systems, replacing formal BCH truncations with exact shadow-
energy invariants, diagonal splitting metrics, quadrature Peano-kernel identities, and closed-form
optimal conformal damping. Three natural extensions remain open:
11


0
20
40
60
80
100
120
Step index k (ω2 = 50, α = 0.6, h = 0.08)
10−6
10−5
10−4
10−3
10−2
10−1
Absolute energy defect
(a) Stiffness-Independent Nonlinear Shadow Energy (Theorem 4.1)
True energy |H(zk) −H(z0)| (stiffness-sensitive)
KDK shadow energy |KDK
h
(zk) −KDK
h
(z0)|
Implicit Midpoint |H(zIM
k ) −H(z0)|
Thm 4.1 telescoping bound M3
12∑‖Δqj‖3
0.0
0.5
1.0
1.5
2.0
2.5
3.0
3.5
4.0
Dimensionless damping η = γh
0.2
0.3
0.4
0.5
0.6
0.7
0.8
0.9
1.0
Mode spectral radius ρ(ΨCS
h )
(b) Conformal Splitting Critical-Damping Optimality (Theorem 5.1)
θ = 0.35 (η * = 0.72, ρ * = 0.698)
θ = 0.70 (η * = 1.57, ρ * = 0.456)
θ = 1.05 (η * = 2.88, ρ * = 0.237)
Exact underdamped floor e−η/2
Figure 2: (a) Stiff anharmonic oscillator (V (q) = 1
2ω2q2 + α
3 q3 with ω2 = 50, α = 0.6, h =
0.08, q0 = 0.45, p0 = 1.2): the nonlinear KDK shadow energy EKDK
h
eliminates the large
O(h2ω2) true-energy oscillation and stays strictly below the stiffness-independent Theorem 4.1(c)
telescoping envelope. (b) Conformal symplectic spectral radius ρ(C(θ, η)) versus η = γh across
θ ∈{0.35, 0.70, 1.05}, showing exact underdamped decay e−η/2 and unique critical-damping
minima (η∗, ρ∗) (Theorem 5.1(b)).
1. Higher-order nonlinear shadow-energy Peano kernels: Extending the exact KDK
shadow-energy identity (15) to fourth-order palindromic splittings (such as Yoshida-4 and
Suzuki-4) to isolate fifth-order Peano-kernel remainders independent of linear stiffness K
is an inviting target.
2. Multimode optimal damping in conformal symplectic optimization: In momentum-
accelerated optimization and underdamped Langevin sampling across a spectrum [ω1, ωd],
choosing a single scalar damping γ to minimize maxj ρ(C(ωjh, γh)) via Theorem 5.1(b)
yields a discrete analog of Nesterov–Polyak heavy-ball tuning whose exact minimax rate
merits further analysis.
3. Non-separable and Riemannian symplectic splitting: Generalizing the exact Peano-
kernel defect identities to midpoint and RATTLE integrators on holonomically constrained
configuration manifolds remains open.
Reproducibility and Data Availability
All analytical verifications, unit tests, and figure generation scripts are openly archived under
the MIT license (version v1.0.3) at:
https://github.com/lluiseriksson/symplectic-shadow-energy-geometry.
References
[1] E. Hairer, C. Lubich, and G. Wanner, Geometric Numerical Integration: Structure-Preserving
Algorithms for Ordinary Differential Equations, 2nd ed. Springer, Berlin, 2006.
[2] E. Hairer, “Backward analysis of numerical integrators and symplectic methods,” Annals of Numerical
Mathematics, vol. 1, pp. 107–132, 1994.
[3] R. D. Skeel and D. J. Hardy, “Practical construction of modified Hamiltonians,” SIAM Journal on
Scientific Computing, vol. 23, no. 4, pp. 1172–1188, 2001.
[4] J. M. Sanz-Serna and M. P. Calvo, Numerical Hamiltonian Problems. Chapman & Hall, London,
1994.
12


[5] B. Leimkuhler and S. Reich, Simulating Hamiltonian Dynamics. Cambridge University Press, 2004.
[6] R. I. McLachlan and G. R. W. Quispel, “Splitting methods,” Acta Numerica, vol. 11, pp. 341–434,
2002.
[7] H. Yoshida, “Construction of higher order symplectic integrators,” Physics Letters A, vol. 150,
no. 5–7, pp. 262–268, 1990.
[8] M. Suzuki, “Fractal decomposition of exponential operators with applications to many-body theories
and Monte Carlo simulations,” Physics Letters A, vol. 146, no. 6, pp. 319–323, 1990.
[9] R. McLachlan and M. Perlmutter, “Conformal Hamiltonian systems,” Journal of Geometry and
Physics, vol. 39, no. 4, pp. 276–300, 2001.
[10] G. Fran¸ca, J. Sulam, D. P. Robinson, and R. Vidal, “Conformal symplectic and relativistic opti-
mization,” Journal of Statistical Mechanics: Theory and Experiment, vol. 2020, no. 12, p. 124008,
2020.
13
