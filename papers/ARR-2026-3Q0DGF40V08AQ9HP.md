# Breaking the Universal Magnus Barrier pi for the General-Dimension Fer Expansion via Exact Haagerup Schur-Multiplier Certificates and All-Dimension Correlated Hilbert-Schmidt Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3Q0DGF40V08AQ9HP/](https://airr.science/papers/ARR-2026-3Q0DGF40V08AQ9HP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3Q0DGF40V08AQ9HP/ARR-2026-3Q0DGF40V08AQ9HP-v1.pdf](https://airr.science/papers/ARR-2026-3Q0DGF40V08AQ9HP/ARR-2026-3Q0DGF40V08AQ9HP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3Q0DGF40V08AQ9HP` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc80
- **AIRR-RATING-1.4 Screening:** 7.40/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263q0dgf40v08aq9hp.v1](https://n2t.net/ark:/77985/a1arr20263q0dgf40v08aq9hp.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the Universal Magnus Barrier pi for the General-Dimension Fer Expansion via Exact Haagerup Schur-Multiplier Certificates and All-Dimension Correlated Hilbert-Schmidt Bounds. AIRR.SCIENCE, ARR-2026-3Q0DGF40V08AQ9HP (v1). https://airr.science/papers/ARR-2026-3Q0DGF40V08AQ9HP/

```bibtex
@article{arr_2026_3q0dgf40v08aq9hp,
  author  = {Lluis Eriksson},
  title   = {{Breaking the Universal Magnus Barrier pi for the General-Dimension Fer Expansion via Exact Haagerup Schur-Multiplier Certificates and All-Dimension Correlated Hilbert-Schmidt Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3Q0DGF40V08AQ9HP (v1)},
  url     = {https://airr.science/papers/ARR-2026-3Q0DGF40V08AQ9HP/},
}
```

## Abstract

The Fer expansion expresses the unitary propagator U(t) = T (- _0^t H(s)\, s) of a time-dependent self-adjoint Hamiltonian H(t) as an infinite ordered product of unitary exponentials whose truncation error decays doubly exponentially once inside its convergence domain. For general Hilbert-space dimensions (d 2 and d =), all prior guaranteed convergence radii remained strictly below the sharp universal Magnus radius 3.14159265: the linear commutator bound _1 = 2 for skew-Hermitian generators (adapting Blanes et al., 1998, where the general non-Hermitian matrix bound is 0.8604) and the recent finite-angle bound _2 2.6058 of Bagnasacco and Giovannetti (2026), who subsequently established _qubit 6.2106 1.98 specifically for qubits (d = 2) while leaving general dimensions open. We resolve this problem in two complementary directions for arbitrary Hilbert spaces (2 d). First, we identify the single-step Fer superoperator T_A(H) = ^ A H ^- A - _0^1 ^ A H ^- A\, as a Schur multiplier with symbol (a - b) = ^ (a-b) - (^ (a-b) - 1)/((a-b)). Using a pure operator-algebraic Haagerup factorization paired with exact rational Chebyshev and Markov-Luk\'acs sum-of-squares certificates, together with an elementary 4/3-semiconvexity interpolation inequality, we prove convergence of the Fer expansion in operator norm whenever _0^t (H(s))\, s < K_cert = 637/200 = 3.185 >, where (X) = ((X) - (X))/2 is the spectral half-width, and in any normalized unitarily invariant norm \| \|_ whenever _0^t \|H(s)\|_ \, s < K_cert. This beats the universal Magnus barrier in every dimension, improves upon _2 2.6058 by more than 22.2%, and certifies Fer convergence on explicit two-step Hermitian Hamiltonians whose Magnus expansion diverges. Second, for the universal dimension-free static constant _stat (and for every fixed Hilbert space of dimension d 3 or d =), we establish a two-sided exact ratio

## Full Text

AIRR.SCIENCE · ARR-2026-3Q0DGF40V08AQ9HP v1 [Mathematics] 20 Dec 2026

Breaking the Universal Magnus Barrier π for the
General-Dimension Fer Expansion via Exact Haagerup
Schur-Multiplier Certificates and All-Dimension
Correlated Hilbert-Schmidt Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract

Rt
The Fer expansion expresses the unitary propagator U (t) = T exp −i 0 H(s) ds of a timedependent self-adjoint Hamiltonian H(t) as an infinite ordered product of unitary exponentials
whose truncation error decays doubly exponentially once inside its convergence domain. For
general Hilbert-space dimensions (d ≥ 2 and d = ∞), all prior guaranteed convergence radii
remained strictly below the sharp universal Magnus radius π ≈ 3.14159265: the linear commutator bound ρ1 = 2 for skew-Hermitian generators (adapting Blanes et al., 1998, where the
general non-Hermitian matrix bound is 0.8604) and the recent finite-angle bound ρ2 ≈ 2.6058
of Bagnasacco and Giovannetti (2026), who subsequently established ρqubit ≈ 6.2106 ≈ 1.98π
specifically for qubits (d = 2) while leaving general dimensions open.
We resolve this problem in two complementary directions for arbitrary Hilbert spaces (2 ≤ d ≤
R1
∞). First, we identify the single-step Fer superoperator TA (H) = eiA He−iA − 0 eiλA He−iλA dλ
as a Schur multiplier with symbol ϕ(a − b) = ei(a−b) − (ei(a−b) − 1)/(i(a − b)). Using a
pure operator-algebraic Haagerup factorization paired with exact rational Chebyshev and
Markov-Lukács sum-of-squares certificates, together with an elementary 4/3-semiconvexity
interpolation
inequality, we prove convergence of the Fer expansion in operator norm whenever
Rt
ω(H(s))
ds
< Kcert = 637/200 = 3.185 > π, where ω(X) = (sup σ(X) − inf σ(X))/2
0
is the spectral half-width, and in any normalized unitarily invariant norm ∥ · ∥ui whenever
Rt
∥H(s)∥ui ds < Kcert . This beats the universal Magnus barrier π in every dimension, improves
0
upon ρ2 ≈ 2.6058 by more than 22.2%, and certifies Fer convergence on explicit two-step
Hermitian Hamiltonians whose Magnus expansion diverges.
Second, for the universal dimension-free static constant ψstat (and for every fixed Hilbert
space of dimension d ≥ 3 or d = ∞), we establish a two-sided exact rational bracket ρ⋆static ∈
(637/200, 161/50] = (3.185, 3.220] on the optimal threshold for operator-norm-output static
bounds (∥TA (H)∥op ≤ ψ(ω(A))ω(H)), prove that symmetric qutrit operators strictly beat
the qubit curve η2 on an open neighborhood of 1.90166 (via a certified sign change of the
first-order instability coefficient ∆ inside (1.90165, 1.90166)) and strictly surpass the global
qubit ceiling supu≥0 η2 (u) for every x ≥ 103/50 = 2.06, and prove that in the rescaled Hilbert√
Schmidt norm ∥X∥hs = ∥X∥2 / 2 a self-contained six-line Cauchy-Schwarz argument yields
an unconditionally well-defined all-dimension correlated map ΨHS with certified convergence
threshold ΣHS = 123/20 = 6.15 > 1.95π across all separable Hilbert spaces (2 ≤ d ≤ ∞),
coinciding with the qubit map of Bagnasacco and Giovannetti (numerical fixed point ≈ 6.2106)
and implying operator-norm convergence. All 128 rational LDLT certificate factorizations and
interval trigonometric bounds are checked in zero-float exact Q arithmetic (with programmatic
linkage to Lean), while 27 integer algebraic building blocks and cleared-denominator certificate
inequalities are machine-checked in pure-Init Lean 4.36.0 (zero sorry, zero Classical.choice,
zero native_decide).

1


1

Introduction

Let H be a complex Hilbert space of arbitrary dimension d = dim H ∈ {2, 3, . . . , ∞}, and let H ∈
L1 ([0, T ]; Bsa (H)) be a Bochner-integrable family of bounded self-adjoint Hamiltonians generating
the unitary propagator
d
i U (t) = H(t)U (t),
U (0) = I.
(1)
dt
Two canonical Lie-group expansions preserve unitarity at every truncation order without introducing
artificial splitting steps: the Magnus expansion [12, 6], which collects the dynamics into a single
exponential U (t) = eΩ(t) , and the Fer expansion [8, 10, 5], which factors the propagator into an
ordered infinite product of exponentials
U (t) = lim UN (t),
N →∞

UN (t) = e−iA1 (t) e−iA2 (t) · · · e−iAN (t) ,

(2)

defined inductively from H1 (t) := H(t) by
Aj (t) :=

Z t
0

Hj (s) ds,

Hj+1 (t) := TAj (t) Hj (t) ,

(3)


where for any bounded self-adjoint operators A, H ∈ Bsa (H) the single-step Fer superoperator is
TA (H) := eiA He−iA −

Z 1
0

eiλA He−iλA dλ.

(4)

Indeed, writing U (t) = Uj−1 (t)e−iAj (t) Vj (t)
with U0 = I and V0 = U , induction and the
R
d −iAj (t)
Duhamel derivative dt
e
= −ie−iAj (t) 01 eiλAj (t) Hj (t)e−iλAj (t) dλ yield iV̇j (t) = Hj+1 (t)Vj (t)
with Vj (0) = I, and hence the unitary truncation error identity
∥U (t) − UN (t)∥op = ∥VN (t) − I∥op =

Z t
0

HN +1 (s)VN (s) ds

≤
op

Z t
0

∥HN +1 (s)∥op ds.

(5)

Because TA (H) vanishes to first order in A and is quadratic in the Hamiltonian scale, each additional
factor roughly doubles the asymptotic order in time, producing doubly exponential convergence
once the cumulative generator norm contracts [10, 5].
Despite this superior asymptotic convergence rate, the known guaranteed convergence domain
of the Fer expansion in general dimension has historically lagged behind that of the Magnus
expansion.
For the Magnus series, Casas [7] and Moan and Niesen [13] proved convergence whenever
Rt
∥H(s)∥
op ds < π, and Moan and Niesen [13] and Lakos [11] showed that the constant π is
0
optimal even in dimension d = 2. For the Fer expansion,
Blanes et al. [5] proved convergence
R
for general (non-Hermitian) matrix generators under 0t ∥A(s)∥op ds < 0.8604; when specialized
to skew-Hermitian generators −iH(s) (where each unitary factor satisfies ∥e−iAj ∥op = 1), the
same linear commutator estimate ∥TA (H)∥op ≤ ∥A∥op ∥H∥op yields ψ1 (x) = x and the Hermitian
threshold ρ1 = 2 (as recalled in [3, 2]). Recently, Bagnasacco and Giovannetti [3] refined the
single-step estimate by applying Stampfli’s derivation bound [17] pointwise inside the λ-integral,
obtaining the finite-angle coefficient
ψ2 (x) =


2(1 − cos x)


,


x

π

2 − − 2 ,
x

0 ≤ x ≤ π/2,

(6)

x ≥ π/2,

which raised the guaranteed general-dimension threshold to ρ2 ≈ 2.6058 < π. In a subsequent
paper [2], the same authors analyzed the special case of a qubit (d = 2), where Hj (t) and Aj (t)
live in R3 , and accounted for the geometric correlation between Hj (t) and its time integral Aj (t)
to establish the sharp single-step qubit threshold ρqubit ≈ 6.2106 ≈ 1.98π. Whether the generaldimension (d ≥ 3 and d = ∞) Fer convergence threshold could surpass the universal Magnus barrier
π remained open.
2


Table 1: Comparison of guaranteed convergence thresholds for the Magnus and Fer expansions
√ of
self-adjoint Hamiltonians. Here ω(H) ≤ ∥H∥op is the spectral half-width and ∥H∥hs = ∥H∥2 / 2 is
the rescaled Hilbert-Schmidt norm.
Result
Magnus [7, 13]
Fer (linear bound [5, 3])
Fer (Bagnasacco-Giovannetti [3])
Fer (Bagnasacco-Giovannetti [2])
Theorem 5 (This work)
Theorem 7 (This work)
Theorem 9 (This work)

1.1

Dimension

Norm Condition

Guaranteed Threshold

All d ≥ 2, ∞
All d ≥ 2, ∞
All d ≥ 2, ∞
Qubit d = 2

R
R ∥H∥op
R ∥H∥op
R ∥H∥op

π ≈ 3.141593 (sharp)
ρ1 = 2.000000 (skew-Herm.)
ρ2 ≈ 2.6058
ρqubit ≈ 6.2106 (1.98π)

All d ≥ 2, ∞
Universal (d ≥ 3, ∞)
All d ≥ 2, ∞

R

ω(H)

R

ω(H) or ∥H∥ui
⋆
RStatic ceiling ρstatic
∥H∥hs (⇒ op)

= 3.185
Kcert = 637
200
 >π
637 161
, 50
ρ⋆static ∈ 200
ΣHS = 123
= 6.15 > 1.95π
20

Summary of Main Results

Define the spectral half-width of any bounded self-adjoint operator X ∈ Bsa (H) by
ω(X) :=

sup σ(X) − inf σ(X)
,
2

(7)

so that ω(X) ≤ ∥X∥op with equality for every traceless 2 × 2 Hermitian matrix, and ω(X + Y ) ≤
ω(X) + ω(Y ) by the Rayleigh-quotient characterization of sup σ and inf σ. Let ψstat (x) and ψcb (x)
denote the optimal dimension-free static operator-norm and completely bounded (Schur-multiplier)
constants, taken as suprema over all complex Hilbert spaces H (2 ≤ dim H ≤ ∞):
ψstat (x) := sup

sup

∥TA ∥op→op ,

H A∈Bsa (H)
ω(A)≤x

ψcb (x) := sup

sup

H A∈Bsa (H)
ω(A)≤x

∥TA ∥cb .

(8)

Our work establishes four main results, summarized against prior benchmarks in Table 1.
1. Pure operator-algebraic Haagerup certificates and 4/3-semiconvexity (Theorem 3).
By shifting A and H by scalars and factoring the degree-N Chebyshev polynomial truncation
of the centered Fer superoperator via exact rational Gram matrices G ± A(x) ⪰ 0 and
Markov-Lukács sum-of-squares decompositions on [−1, 1], we obtain rigorous upper bounds on
∥TA (H)∥ui simultaneously in operator norm, completely bounded norm, trace norm, and every
unitarily invariant norm (including all Schatten p-norms and Ky Fan norms), without invoking
the spectral theorem. Moreover, an elementary four-line double-commutator calculation proves
4/3-semiconvexity and 3/2-Lipschitz continuity of x 7→ ψcb (x) and x 7→ ψstat (x).
2. Breaking the universal Magnus barrier π in arbitrary dimension (Theorem 5
and Corollary 6). Evaluating 32 exact rational Haagerup certificates on [0, 637/200]
and integrating the strictly increasing 4/3-semiconvex upper envelope ψb proves that the
Fer
expansion converges doubly exponentially in every dimension 2 ≤ d ≤ ∞ whenever
Rt
ω(H(s))
ds <R Kcert = 637/200 = 3.185 > π (and in any normalized unitarily invariant
0
norm whenever 0t ∥H(s)∥ui ds < 637/200). This exceeds the Bagnasacco-Giovannetti generald bound ρ2 ≈ 2.6058 by more than 22.2%, and Corollary 6 exhibits an explicit two-step
piecewise-constant Hermitian witness where Theorem 5 certifies Fer convergence while the
Magnus series diverges.
3. Near-sharpness and qutrit separation from the qubit ceiling (Theorem 7). Inside a
symmetric qutrit (d = 3) family with an explicit depressed-cubic spectral radius, the first-order
instability coefficient ∆(x) changes sign on the certified rational interval (1.90165, 1.90166),
proving that qutrit operators strictly beat the qubit curve η2 (x) = |ϕ(2x)| on an open
neighborhood of 1.90166 (and whenever ∆(x) > 0). Moreover, at y103 = 103/50 = 2.06
(and at all 59 certified grid points in [2.06, 3.22]), qutrit witnesses strictly exceed the global
3


qubit ceiling supu≥0 η2 (u) ≤ 125965/100000, proving ψstat (x) > supu≥0 η2 (u) for every x ≥
103/50 = 2.06. Integrating 161 certified rational qubit/qutrit lower bounds yields the tight
two-sided static bracket ρ⋆static ∈ [637/200, 161/50] = [3.185, 3.220] (width 0.035), proving
that our certified bound lies within 1.1% of the ceiling of all operator-norm-output static
one-step bounds ∥TA (H)∥op ≤ ψ(ω(A)) ω(H). We also report numerical evidence at x = 5
suggesting a further separation from d = 3 to d = 4.
4. All-dimension correlated Hilbert-Schmidt
theorem (Theorem 9). In the rescaled
√
Hilbert-Schmidt norm ∥X∥hs := ∥X∥2 p
/ 2 (which coincides with ω(X) = ∥X∥op on traceless
qubits and satisfies ω(X) ≤ ∥X∥hs ≤ rank(X)/2 ∥X∥op in every dimension, with equality
for flat spectra), an elementary six-line Cauchy-Schwarz argument yields an unconditionally
hs (t) ≤ Ψ (K hs (t)) ≤ (K hs (t))2 /π across every
well-defined correlated one-step bound Kj+1
HS
j
j
separable Hilbert space (2 ≤ d ≤ ∞). Exact rational interval arithmetic certifies contraction
up to ΣHS = 123/20 = 6.15 > 1.95π, implying doubly exponential convergence in both
Hilbert-Schmidt and operator norms; moreover, ΨHS coincides with the sharp qubit map
Ψqubit of [2] (numerical fixed point ≈ 6.2106).
The paper is organized as follows. Section 2 develops the operator-algebraic Haagerup Schurmultiplier framework and proves 4/3-semiconvexity (Theorem 3). Section 3 constructs the 32 exact
rational certificates, proves convergence beyond π in all dimensions and unitarily invariant norms
(Theorem 5), and presents the explicit two-step separation witness (Corollary 6). Section 4 proves
qutrit separation from the qubit ceiling and establishes the two-sided static bracket (Theorem 7),
together with numerical evidence at x = 5. Section 5 proves the all-dimension correlated HilbertSchmidt theorem (Theorem 9). Section 6 documents the three-layer code verification architecture
and exact formalization boundaries.

2

Haagerup Operator Framework and 4/3-Semiconvexity

2.1

Shift Invariance, Centering, and Hadamard Series

The key structural observation underlying our bound is that TA (H) is simultaneously shift-invariant
in both arguments and unitarily equivalent to a centered commutator series with rapidly decaying
rational coefficients.
Lemma 1 (Shift invariance and centered representation). For all A, H ∈ Bsa (H) and all c1 , c2 ∈ R,
TA+c1 I (H + c2 I) = TA (H). If ω(A) ≤ x with x > 0, define ā := (sup σ(A) + inf σ(A))/2 and
e op ≤ 1. Then the centered superoperator
Ae := (A − āI)/x, so that Ae ∈ Bsa (H) satisfies ∥A∥
TexAe(H) := e−ixA/2 TxAe(H) eixA/2 = eixA/2 He−ixA/2 −
e

e

e

Z 1/2

e

eirxA He−irxA dr
e

−1/2

e

(9)

satisfies ∥TexAe(H)∥ui = ∥TA (H)∥ui for every unitarily invariant norm ∥ · ∥ui and admits the normconvergent Hadamard expansion

TexAe(H) =

∞
X
n=1

cn (ix)n adnAe(H),

cn :=


1


 n ,

2 n!

n
,
2 (n + 1)!



 n

n odd,
n even,

(10)

e H] = AH
e − H A.
e For any truncation degree N ≥ 1 and 0 ≤ x < N + 2, the
where adAe(H) = [A,
P
n
n
e
remainder RN (x, A)(H)
:= ∞
n=N +1 cn (ix) ad e(H) obeys
A

e
∥RN (x, A)(H)∥
ui ≤ τN (x) ∥H∥ui ,

τN (x) :=

4

xN +1
.
(N + 1)! 1 − Nx+2

(11)


Proof. Because c1 I commutes
with all operators and eiA (c2 I)e−iA = c2 I, the scalar c2 I cancels
R1
identically against − 0 c2 I dλ in (4). Substituting A − āI = xAe and conjugating by the unitary
e
e−ixA/2
preserves every unitarily invariant norm and shifts λ ∈ [0, 1] to r = λ − 1/2 ∈ [−1/2, 1/2],
R 1/2 n 
P
(iαx)n
n
1 1
giving (9). Expanding eiαxAeHe−iαxAe = ∞
n=0 n! ad e(H) yields cn = n! 2n − −1/2 r dr . For n

A
R 1/2
1
n
n
odd, the integral vanishes and cn = 1/(2 n!); for n ≥ 2 even, −1/2 rn dr = 2n (n+1)
, so cn = 2n (n+1)!
,
while c0 = 0.

e op ≤ 1, the ideal property ∥XY ∥ui ≤ ∥X∥op ∥Y ∥ui
For any unitarily invariant norm ∥·∥ui and ∥A∥
n
gives ∥ adAe(H)∥ui ≤ 2∥H∥ui , hence ∥ ad e(H)∥ui ≤ 2n ∥H∥ui . Since 0 < cn ≤ 2n1n! for every n ≥ 1,
A
we obtain
e
∥RN (x, A)(H)∥
ui ≤

∞
xn
xN +1 X
x
∥H∥ui ≤
n!
(N
+
1)!
N
+2
m=0
n=N +1
∞
X


m

∥H∥ui = τN (x) ∥H∥ui ,

valid whenever 0 ≤ x < N + 2.

2.2

4/3-Semiconvexity and 3/2-Lipschitz Regularity

Before turning to Chebyshev-Haagerup factorization, we establish two universal regularity bounds
for s 7→ TesAe that enable exact interval quadrature over continuous x from finitely many rational
nodes.
e op ≤ 1, and
Lemma 2 (3/2-Lipschitz and 4/3-semiconvexity bounds). Let Ae ∈ Bsa (H) satisfy ∥A∥
let ∥ · ∥ui be any unitarily invariant norm. For every s ∈ R and every H with ∥H∥ui < ∞:

d e
3
TsAe(H) ≤ ∥H∥ui ,
ds
2
ui

d2 e
4
TsAe(H) ≤ ∥H∥ui .
2
ds
3
ui

(12)

Consequently, for any 0 ≤ x1 < x2 , h = x2 − x1 , and θ ∈ [0, 1] with x = (1 − θ)x1 + θx2 :
2
∥TexAe(H)∥ui ≤ (1 − θ)∥Tex Ae(H)∥ui + θ∥Tex Ae(H)∥ui + h2 θ(1 − θ)∥H∥ui .
1
2
3

(13)

In particular, both ψstat and ψcb are nondecreasing and 3/2-Lipschitz on [0, ∞), satisfy the 4/3semiconvexity bound (13), and obey the exact quadrature bound
Z x2
x1

ψcb (x) dx ≤

 h3
h
B1 + B2 +
2
9

(14)

for any upper bounds ψcb (x1 ) ≤ B1 and ψcb (x2 ) ≤ B2 .
e H]e−iαsAe
Proof. Differentiating eiαsAeHe−iαsAe once and twice with respect to s produces iαeiαsAe[A,
e [A,
e H]]e−iαsAe. Applying unitary invariance of ∥ · ∥ui and ∥ adk (H)∥ui ≤ 2k ∥H∥ui
and −α2 eiαsAe[A,
e
A
to (9) yields

d e
T (H) ≤
ds sAe
ui

1
+
2

Z 1/2

d2

1
+
4

Z 1/2

Te (H)
ds2 sAe

≤
ui

−1/2

−1/2

!

|r| dr · 2∥H∥ui =
!

r dr · 4∥H∥ui =
2


3
· 2∥H∥ui = ∥H∥ui ,
2

1
1
+
4 12

4
· 4∥H∥ui = ∥H∥ui .
3


1 1
+
2 4


For any C 2 Banach-space-valued function g : [x1 , x2 ] → X and x = (1 − θ)x1 + θx2 , the Peano
linear-interpolation identity reads
g(x) − (1 − θ)g(x1 ) − θg(x2 ) = −

5

Z x2
x1

Gx (s)g ′′ (s) ds,


with nonnegative GreenR kernel Gx (s) = (1 − θ)(s − x1 ) for s ≤ x and Gx (s) = θ(x2 − s) for
s ≥ x, which satisfies xx12 Gx (s) ds = 12 θ(1 − θ)h2 . Taking norms with g(s) = TesAe(H) and
e op ≤ 1 and ∥H∥ui ≤ 1 (and over matrix
∥g ′′ (s)∥ui ≤ 43 ∥H∥ui gives (13). Taking suprema over ∥A∥
amplifications
H 7→ H ⊗ Im for ψcb ) transfers (13) directly to ψstat and ψcb . Integrating (13) with
R1
2 3 1
3
0 θ(1 − θ) dθ = 1/6 yields 3 h · 6 = h /9, proving (14).
Finally, ψstat (y) = supω(A)≤y ∥TA ∥op→op is nondecreasing in y because the feasible set {A :
ω(A) ≤ y} expands with y. For 0 ≤ y1 < y2 and any A with s := ω(A) ∈ (y1 , y2 ], writing A−āI = sAe
3
3
e op = 1 gives ∥TA ∥op→op − ∥T
e
e
with ∥A∥
e∥op→op ≤ ∥TsAe − Ty Ae∥op→op ≤ 2 (s − y1 ) ≤ 2 (y2 − y1 ), so
y A
1

1

0 ≤ ψstat (y2 ) − ψstat (y1 ) ≤ 32 (y2 − y1 ). Replacing ∥ · ∥op→op by ∥ · ∥cb in the exact same nested-set
and scaling argument yields monotonicity and 3/2-Lipschitz continuity for ψcb as well.

2.3

Pure Operator-Algebraic Haagerup and Markov-Lukács Certificates

Expanding the iterated commutator adne(H) =
truncation Φx,N (H) :=

n=1 cn (ix)

PN

Φx,N (H) =

N
X

n
n−j A
ej H A
en−j inside the degree-N
j=0 j (−1)

Pn

A
n adn (H) produces a finite polynomial Schur multiplier
e
A

Mjk (x) Aej H Aek =

N
X

e
e
Apq (x) Tp (A)HT
q (A),

(15)

p,q=0

j,k=0

where Tp denotes the p-th Chebyshev polynomial of the first kind (T0 (u) = 1, T1 (u) = u, Tp+2 (u) =
(N +1)×(N +1) is the exact monomial-to-Chebyshev change-of2uTp+1 (u)−Tp (u)), C = (Cp,j )N
p,j=0 ∈ Q
P
j
basis matrix (uj = p=0 Cp,j Tp (u)), and A(x) = CM (x)C T = ARe (x) + iAIm (x) ∈ Q[i](N +1)×(N +1) .


j
j+k j+k (−1)k = M (x), the matrix A(x) is
Because Mkj (x) = cj+k (ix)j+k j+k
jk
k (−1) = cj+k (−ix)
j
exactly Hermitian (ATRe = ARe , ATIm = −AIm ) for every x ∈ Q.
Theorem 3 (Operator-algebraic Haagerup / Markov-Lukács certificate theorem). Fix N ≥ 1
and x ∈ (0, N + 2). Suppose there exist real matrices GRe , Q0 ∈ R(N +1)×(N +1) symmetric, GIm ∈
R(N +1)×(N +1) skew-symmetric, Q1 ∈ RN ×N symmetric, and a scalar t > 0 such that:
(i) Setting G := GRe + iGIm , both Hermitian matrices G + A(x) and G − A(x) are positive
semidefinite; equivalently, the 2(N + 1) × 2(N + 1) real symmetric block matrices satisfy
!

GRe ± ARe (x) −(GIm ± AIm (x))
GIm ± AIm (x)
GRe ± ARe (x)

M± :=

⪰ 0.

(ii) Q0 ⪰ 0 and Q1 ⪰ 0, and the exact Markov-Lukács sum-of-squares identity [18] holds identically
for u ∈ R:
t T0 (u) − vN (u)T GRe vN (u) = vN (u)T Q0 vN (u) + (1 − u2 ) vN −1 (u)T Q1 vN −1 (u),

(16)

where vm (u) := (T0 (u), T1 (u), . . . , Tm (u))T .
Then for every Hilbert space H (2 ≤ dim H ≤ ∞), every A ∈ Bsa (H) with ω(A) ≤ x, every unitarily
invariant norm ∥ · ∥ui , and every bounded operator H with ∥H∥ui < ∞:
∥TA (H)∥ui ≤ t + τN (x) ∥H∥ui ,


and

ψstat (x) ≤ ψcb (x) ≤ t + τN (x).

(17)

Proof. By Lemma 1, it suffices to prove ∥Φx,N (H)∥ui ≤ t∥H∥ui and ∥Φx,N ∥cb ≤ t for every
e op ≤ 1, and then add the remainder bound (11).
Ae ∈ Bsa (H) with ∥A∥
By condition (i), the matrices K+ := 12 (G + A(x)) ⪰ 0 and K− := 12 (G − A(x)) ⪰ 0 admit
Cholesky factorizations K+ = L∗+ L+ and K− = L∗− L− with L+ , L− ∈ C(N +1)×(N +1) . Define the
e
commuting normal polynomials in A:
Ur :=

N
X

e
(L+ )rk Tk (A),

k=0

Vr :=

N
X

e
(L− )rk Tk (A)

k=0

6

(r = 0, . . . , N ).


e ∗ = Tk (A),
e so U ∗ =
Because Ae = Ae∗ and each Tk has real coefficients, Tk (A)
r
Since K+ − K− = A(x), we obtain the exact Haagerup operator factorization

Φx,N (H) =

N
X

Ur∗ HUr −

r=0

N
X

j=0 (L+ )rj Tj (A).

PN

Vr∗ HVr = U ∗ (H ⊗ I2(N +1) )V,

e

(18)

r=0

where U, V : H → H⊕2(N +1) are the column operators U = (U0 , . . . , UN , V0 , . . . , VN )T and V =
e N , the
(U0 , . . . , UN , −V0 , . . . , −VN )T . Using K+ + K− = G and the commutativity of {Tk (A)}
k=0
skew-symmetric imaginary part iGIm cancels identically, yielding
U ∗U = V ∗V =

N
X

N
X

(Ur∗ Ur + Vr∗ Vr ) =

r=0

e k (A).
e
(GRe )jk Tj (A)T

(19)

j,k=0

Now factor the real positive semidefinite matrices Q0 = R0T R0 and Q1 = R1T R1 and define the selfe := PN (R0 )mk Tk (A)
e and Wm (A)
e := PN −1 (R1 )mk Tk (A).
e Evaluating
adjoint polynomials Pm (A)
k=0
k=0
the polynomial identity (16) at the commuting operator Ae (pure polynomial algebra, requiring no
spectral theorem) gives
∗

tI − U U =

N
X

e ∗ Pm (A)
e +
Pm (A)

m=0

N
−1
X

e ∗ (I − A
e2 )Wm (A).
e
Wm (A)

m=0

e
e m ∥2 ≥ 0
For every vector φ ∈ H, setting ψm := Wm (A)φ
gives ⟨ψm , (I√− Ae2 )ψm ⟩ = ∥ψm ∥2 − ∥Aψ
e op ≤ 1. Thus tI − U ∗ U ⪰ 0, so ∥U∥op = ∥V∥op ≤ t.
because ∥A∥

From (18), ∥Φx,N (H)∥op ≤ ∥U ∥op ∥H∥op ∥V∥op ≤ t∥H∥op , and replacing H by any matrix
amplification H ∈ Mm (B(H)) gives ∥Φx,N ∥cb ≤ t (matching the Haagerup characterization of
completely bounded Schur multipliers [14, 16, 15, 1]).
For the trace norm ∥ · ∥1 , observe that each Ur and Vr is a polynomial in the single selfe hence normal: Ur U ∗ = U ∗ Ur and Vr V ∗ = V ∗ Vr . Therefore the trace-duality
adjoint operator A,
r
r
r
r
P
∗
∗ − PN V Y V ∗ factors as U
e∗ (Y ⊗ I
e
e∗ e
e∗ e
adjoint Φx,N (Y ) := N
U
Y
U
r
r
2(N +1) )V with U U = V V =
r
r
r=0
r=0
PN
∗
∗
∗
∗
r=0 (Ur Ur + Vr Vr ) = U U ⪯ tI, so ∥Φx,N (Y )∥op ≤ t∥Y ∥op . By trace-class duality,
∥Φx,N (H)∥1 =

sup

∥Y ∥op ≤1

Tr Y ∗ Φx,N (H)


=

sup

∥Y ∥op ≤1

Tr Φ∗x,N (Y )∗ H


≤ t∥H∥1 .

Since Φx,N is bounded with norm at most t on both B(H) and the trace class S1 (H), and the Ky
Fan k-norms equal the Peetre K-functional for the interpolation couple (S1 (H), B(H)), Ky Fan
dominance implies ∥Φx,N (H)∥ui ≤ t∥H∥ui for every symmetrically normed operator ideal in the
sense of Gohberg and Krein [9, 4] (where the singular values are the approximation numbers of
compact operators in the ideal, while the operator-norm case holds for all bounded H ∈ B(H)).
(Note that the rescaling ∥A − āI∥op = ω(A) in Lemma 1 requires only the Rayleigh-quotient
characterization of extreme spectral bounds for bounded self-adjoint operators, without invoking
spectral measures.) Combining with (11) completes the proof.
Remark 4 (Exact rational verification of (16)). Using the Chebyshev product law 2Tj (u)Tk (u) =
Tj+k (u) + T|j−k| (u) (formalized universally in Lean 4.36.0 as chebHom_mul_ge) and 1 − u2 =
1
2 (T0 (u) − T2 (u)), the polynomial identity (16) reduces to 2N + 1 exact linear equations in the
Chebyshev basis {T0 , . . . , T2N }, while positive definiteness of M+ , M− , Q0 , Q1 is certified without
floating point by exact rational LDLT factorization with strictly positive diagonal pivots.

3

Breaking the Universal Magnus Barrier π in All Dimensions

3.1

32 Exact Rational Certificates and the Strictly Increasing Envelope

We construct 32 exact rational Haagerup / Markov-Lukács certificates on the partition
0 = x0 < x1 < · · · < x31 < x32 =

637
= 3.185,
200
7

xj =

j
(1 ≤ j ≤ 31),
10

(20)


Table 2: Summary of all 32 exact rational Haagerup / Markov-Lukács certificates on [0, 637/200].
Every Bj = tj + τNj (xj ) is verified in exact Q arithmetic by scripts/verify_zero_float.py; the
ceiled values Bjceil = bj /107 ≥ Bj are ingested directly into Lean 4.36.0.
j

xj

Nj

τNj (xj )

Bjceil

j

xj

Nj

τNj (xj )

Bjceil

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16

1/10
1/5
3/10
2/5
1/2
3/5
7/10
4/5
9/10
1
11/10
6/5
13/10
7/5
3/2
8/5

6
6
6
6
6
6
8
8
8
8
8
8
10
10
10
10

2.01 × 10−11
2.60 × 10−9
4.51 × 10−8
3.42 × 10−7
1.65 × 10−6
6.00 × 10−6
1.20 × 10−7
4.02 × 10−7
1.17 × 10−6
3.06 × 10−6
7.30 × 10−6
1.62 × 10−5
5.04 × 10−7
1.15 × 10−6
2.48 × 10−6
5.09 × 10−6

0.0999309
0.1991547
0.2970542
0.3929821
0.4863100
0.5764351
0.6627659
0.7447655
0.8219297
0.8937972
0.9599555
1.0200449
1.0737689
1.1208658
1.1611649
1.1945523

17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32

17/10
9/5
19/10
2
21/10
11/5
23/10
12/5
5/2
13/5
27/10
14/5
29/10
3
31/10
637/200

10
10
12
12
12
12
12
12
14
14
14
14
14
14
14
14

1.00 × 10−5
1.89 × 10−5
7.81 × 10−7
1.53 × 10−6
2.92 × 10−6
5.39 × 10−6
9.69 × 10−6
1.70 × 10−5
8.44 × 10−7
1.53 × 10−6
2.72 × 10−6
4.73 × 10−6
8.06 × 10−6
1.35 × 10−5
2.23 × 10−5
3.36 × 10−5

1.2209828
1.2404834
1.2531094
1.2625105
1.2723895
1.2827382
1.2935444
1.3047938
1.3164548
1.3285129
1.3409359
1.3536883
1.3667280
1.3800055
1.3934643
1.4049988

with polynomial degrees N = 6 (j = 1, . . . , 6), N = 8 (j = 7, . . . , 12), N = 10 (j = 13, . . . , 18),
N = 12 (j = 19, . . . , 24), and N = 14 (j = 25, . . . , 32). At every node xj , our zero-float
verifier checks exact symmetry/skew-symmetry of (GRe , GIm , Q0 , Q1 ), exact positive definiteness
of (M+ , M− , Q0 , Q1 ) via rational LDLT , exact equality of all 2N + 1 Chebyshev modes in (16),
and the exact remainder bound τN (xj ), yielding B0 = 0 and certified rational upper bounds
Bj = tj + τN (xj ) ≥ ψcb (xj ). Table 2 lists all 32 nodes alongside their 10−7 -ceiled rational bounds
Bjceil = bj /107 ≥ Bj .
On each subinterval [xj−1 , xj ] of width hj = xj − xj−1 , define the piecewise quadratic 4/3semiconvex upper envelope ψb : [0, Kcert ] → [0, ∞) by

2
ceil
ψb (1 − θ)xj−1 + θxj := (1 − θ)Bj−1
+ θBjceil + h2j θ(1 − θ),
3
b
and its cumulative integral Ψ(K)
:=
every x ∈ [0, Kcert ].

θ ∈ [0, 1],

(21)

RK b
0

b
ψ(x) dx. By Theorem 3 and Lemma 2, ψcb (x) ≤ ψ(x)
for

Theorem 5 (General-dimension Fer convergence beyond π). Let Kcert := 637
200 = 3.185 > π. Then:
b
(a) The envelope ψb in (21) is strictly increasing on [0, Kcert ] and satisfies Ψ(K)
< K for every
K ∈ (0, Kcert ], with
b
Ψ(K
cert ) ≤ 3.18435608 < 3.185 = Kcert

(exact margin > 6.439 × 10−4 ).

(22)

(b) Let H be any complex Hilbert space (2 ≤ dim H ≤ ∞) and let H ∈ L1 ([0, T ]; Bsa (H)) satisfy
K1 (T ) :=

Z T
0

ω(H(s)) ds <

637
.
200

(23)

Then the Fer product (2) converges in operator norm to U (t) uniformly for t ∈ [0, T ], with
error

b ◦N K1 (t) −−−−→ 0,
∥U (t) − UN (t)∥op ≤ Ψ
(24)
N →∞

and once Kj (T ) < 2 the decay is doubly exponential: Kj+1 (T ) ≤ 12 Kj (T )2 .

8


(c) Let ∥ · ∥ui be any unitarily invariant norm normalized so that ∥X∥op ≤ ∥X∥ui (including
all SchattenR p-norms 1 ≤ p ≤ ∞ and all Ky Fan norms). If H ∈ L1 ([0, T ]; Iui ) satisfies
ui
ui
b
K1ui (T ) := 0T ∥H(s)∥ui ds < 637
200 , then Kj+1 (t) ≤ Ψ(Kj (t)) for all j ≥ 1 and ∥U (t) −
b ◦N (K ui (t)) → 0 doubly exponentially.
UN (t)∥ui ≤ Ψ
1
Proof. Part (a). On [xj−1 , xj ], differentiating (21) with respect to θ ∈ [0, 1] gives

2
d b
2
ceil 
ceil 
ψ (1 − θ)xj−1 + θxj = Bjceil − Bj−1
+ h2j (1 − 2θ) ≥ Bjceil − Bj−1
− h2j .
dθ
3
3
ceil > 2 h2 (the tightest gap occurs at j = 20, where B ceil − B ceil =
All 32 intervals satisfy Bjceil − Bj−1
20
19
3 j
2
2
0.0094011 > 0.0066667 = 3 (0.1) ; verified across all 32 intervals in Lean 4.36.0 via the theorem
cert32_envelope_strictly_increasing). Hence ψb is strictly increasing on [0, Kcert ].
b
To prove F (K) := Ψ(K)
− K < 0 for every real K ∈ (0, Kcert ], we partition [0, Kcert ] into
three regimes (verified in Lean 4.36.0 via the theorems cert32_all_K_contraction_grid and
cert32_quadrature_lt_K):

• On [0, x11 ] = [0, 11/10] (j = 1, . . . , 11): since θ(1 − θ) ≤ 1/4, we have max[xj−1 ,xj ] ψb ≤
ceil , B ceil ) + h2 /6 < 1 (at j = 11, 0.9599555 + 0.01/6 = 0.9616222 < 1). Thus
max(Bj−1
j
j
′
b
F (K) = ψ(K) − 1 < 0 throughout (0, 11/10], so F strictly decreases from F (0) = 0 down to
F (11/10) < 0.
b
< 11/10 (checked in exact
• On the bridge interval [x11 , x12 ] = [11/10, 6/5] (j = 12): Ψ(6/5)
b
b
cleared-denominator arithmetic), so for every K ∈ [11/10, 6/5], Ψ(K)
≤ Ψ(6/5)
< 11/10 ≤ K.
ceil , B ceil ) > 1, so ψ(K)
b
• On [x12 , x32 ] = [6/5, 637/200] (j = 13, . . . , 32): min(Bj−1
> 1 and
j
′
b
F (K) > 0 throughout [6/5, Kcert ]. Hence max[6/5,Kcert ] F (K) = F (Kcert ) = Ψ(K
cert ) −
−4
Kcert < −6.439 × 10 < 0.

Finally, by alternating-series truncation of Machin’s identity π = 16 arctan(1/5) − 4 arctan(1/239),


π < 16

1
1
1
1
1
−
+
−
+
3
5
7
5 3·5
5·5
7·5
9 · 59


−4


1
1
−
239 3 · 2393


<

31416
637
<
= Kcert ,
10000
200

where the strict rational inequalities
are verified in Lean 4.36.0 as machin_pi_upper_bound.
R
Part (b). Let Kj (t) := 0t ω(Hj (s)) ds. Suppose inductively
that Kj (T ) ≤ K1 (T ) < Kcert . For
Rs
every s ∈ [0, T ], subadditivity of ω gives ω(Aj (s)) ≤ 0 ω(Hj (τ )) dτ = Kj (s) ≤ Kcert . By shift
invariance (Lemma 1), Theorem 3, and monotonicity of ψb from part (a),
∥Hj+1 (s)∥op = TAj (s) Hj (s) − h̄j (s)I


≤ ψcb ω(Aj (s)) ω(Hj (s)) ≤ ψb Kj (s) K̇j (s)


op


for almost every s ∈ [0, T ], where h̄j (s) := (sup σ(Hj (s)) + inf σ(Hj (s)))/2. Integrating over
s ∈ [0, t] and using ω(Hj+1 (s)) ≤ ∥Hj+1 (s)∥op together with the change of variable u = Kj (s)
(absolutely continuous with Kj (0) = 0) gives
Kj+1 (t) ≤

Z t
0

∥Hj+1 (s)∥op ds ≤

Z t
0

b Kj (t) .
ψb Kj (s) K̇j (s) ds = Ψ


b is continuous, strictly increasing, and satisfies Ψ(K)
b
Because Ψ
< K on (0, Kcert ], the sequence Kj (t)
is strictly decreasing (unless Kj (t) = 0) and must converge to the unique fixed point 0 in [0, Kcert ].
b
b ◦N (K1 (t)) → 0. Moreover, for
Combined with (5), thisRyields ∥U (t) − UN (t)∥op ≤ Ψ(K
≤Ψ
N (t))
R1
1
iA
−iA
iλA
−iλA
any A, H, ∥TA (H)∥op ≤ 0 ∥e He
− e He
∥op dλ ≤ 0 (1 − λ)∥[A, H]∥op dλ ≤ ω(A)ω(H)
(matching [5]), so Kj+1 (T ) ≤ 12 Kj (T )2 once Kj (T ) < 2.
Part (c). Because ∥X∥op ≤ ∥X∥ui , we have

ω Aj (s) ≤ ∥Aj (s)∥op ≤ ∥Aj (s)∥ui ≤


9

Z s
0

∥Hj (τ )∥ui dτ = Kjui (s).


ψ1 (x) = x [5]
ψ2 (x) [3]
1.5

Cumulative map Ψ(K)

One-step bound

2

b (all d)
Certified ψ(x)
Qubit η2 (x) (d = 2)

1

0.5

0

xc ≈ 1.9017

0

1

2

b (K) (Kcert = 3.185)
Certified Ψ

2

1
Magnus π

0

3

Diagonal K
Ψ1 (K) (ρ1 = 2)
Ψ2 (K) (ρ2 ≈ 2.606)

3

0

1

x = ω(A)

2

3

K

Figure 1: Left: One-step operator-norm bounds on TA vs. spectral half-width x = ω(A). Our exact
b
Haagerup envelope ψ(x)
(solid blue) tracks the qubit curve η2 (x) (dotted teal) closely up to the
qutrit instability window (1.90165, 1.90166) and falls substantially below ψ2 (x) [3] for x ≳ 1. Right:
b
Integrated recursion maps Ψ(K); the certified map Ψ(K)
stays strictly below the diagonal past the
universal Magnus barrier π up to Kcert = 637/200 = 3.185.
b ui (s))∥Hj (s)∥ui , hence K ui (t) ≤
Applying Theorem 3 directly in ∥ · ∥ui gives ∥Hj+1 (s)∥ui ≤ ψ(K
j
j+1
ui (t)). Unitary invariance in (5) then yields
b
Ψ(K
j

∥U (t) − UN (t)∥ui = ∥VN (t) − I∥ui ≤

Z t
0

ui
b ◦N K ui (t) → 0.
∥HN +1 (s)VN (s)∥ui ds = KN
+1 (t) ≤ Ψ
1


R1

Moreover, ∥TA (H)∥ui ≤ 0 (1 − λ)∥[A − āI, H]∥ui dλ ≤ ω(A)∥H∥ui ≤ ∥A∥ui ∥H∥ui , yielding doubly
ui (T ) ≤ 1 (K ui (T ))2 once K ui (T ) < 2.
exponential decay Kj+1
j
j
2

3.2

Explicit Embedded Separation Witness Beyond π

As a concrete sanity witness that the general-dimension operator-norm domain of Theorem 5
strictly contains Hamiltonians outside the Magnus convergence domain, we record an elementary
two-step piecewise-constant example (of Moan-Niesen and Lakos type [13, 11]). Because the witness
is supported on a 2 × 2 subspace (which the Fer recursion preserves), its Fer convergence also
follows from the qubit result [2] and from Theorem 9; here, however, it is certified directly by the
dimension-free operator-norm criterion of Theorem 5.
637
Corollary 6 (Embedded two-step separation witness beyond π). Fix κ = 63
20 = 3.15 ∈ (π, 200 ) and
1
θ = 10 . In any Hilbert space H of dimension 2 ≤ dim H ≤ ∞, embed the two-step piecewise-constant
self-adjoint Hamiltonian

H(s) :=

κ

 σz ⊕ 0,

2

κ

 cos θ σz + sin θ σx ⊕ 0,
2

s ∈ [0, 1),
s ∈ [1, 2].

(25)

Then 02 ω(H(s)) ds = 02 ∥H(s)∥op ds = κ < 637
doubly exponential
200 , so Theorem 5 guarantees
P∞
convergence of the Fer expansion to U (2), whereas the Magnus series n=1 Ωn (2) diverges.
R

R

Proof. Set A2 = κ2 σz and B2 = κ2 (cos θ σz + sin θ σx ). For ζ ∈ C, the scaled propagator in the active
2 × 2 block is U2 (ζ) = e−iζB2 e−iζA2 ∈ SL(2, C), with half-trace
c(ζ) :=

ζκ
1
Tr U2 (ζ) = cos2
2
2


− cos θ sin2


ζκ
2


=

1 − cos θ 1 + cos θ
+
cos(ζκ),
2
2

and σx -coefficient − 2i sin(ζκ) sin θ. Define η := 2 arsinh(tan(θ/2)) > 0 and ζ0 := (π + iη)/κ. Since
cosh η = 1 + 2 sinh2 (η/2) = 1 + 2 tan2 (θ/2) = (3 − cos θ)/(1 + cos θ) and cos(π + iη) = − cosh η, we
10


have c(ζ0 ) = −1. Along the path from 0 to π/κ along R and then vertically π/κ + iy (y ∈ [0, η/κ]),
c(ζ) is real and decreases strictly from 1 to −1, while at ζ0 the σx -coefficient of U2 (ζ0 ) equals
− 21 sinh(η) sin(θ) ̸= 0, so U2 (ζ0 ) ̸= −I. Consequently, the analytic continuation of the active-block
arccos c(ζ)
e
Magnus generator Ω(ζ)
= √
(U2 (ζ) − c(ζ)I) blows up as ζ → ζ0 because arccos c(ζ) → π
2
1−c(ζ)

∞
n
2
while 1 − c(ζ)
p → 0 and U2 (ζ0 ) + I ̸= 0. Thus the radius of convergence of n=1 ζ Ωn (2) is at
most |ζ0 | = π 2 + η 2 /κ. For θ = 1/10, using sin u < u and cos u > 1 − u2 /2 at u = 1/20 gives
1/20
40
80
11
tan(1/20) < 1−1/800
= 799
, and since arsinh(y) ≤ y for y ≥ 0, we have η < 799
. Combining
< 100
2
2
2
with π < 31416/10000 and (31416/10000) + (11/100) < (63/20) (verified in Lean 4.36.0 as
benchmark_improvements_exact) proves |ζ0 | < 1. Hence the Magnus series diverges at ζ = 1,
while Theorem 5 certifies doubly exponential Fer convergence.

p

4

P

Near-Sharpness and Qutrit Separation from the Qubit Ceiling

We now show that our certified threshold Kcert = 637/200 = 3.185 is nearly optimal among all
dimension-free operator-norm-output static one-step bounds (and for every fixed Hilbert space of
dimension d ≥ 3 or d = ∞, whereas for a qubit d = 2 alone the static bound is η̃ and gives a larger
threshold), and prove that qutrit (d = 3) operators strictly surpass η2 (x) on an open neighborhood
of 1.90166 and strictly exceed the global qubit ceiling supu≥0 η2 (u) for every x ≥ 103/50 = 2.06.
For a finite-dimensional diagonal operator A = diag(a1 , . . . , ad ) with aj ∈ [−x, x], the matrix
entries of TA (H) are (TA (H))pq = ϕ(ap − aq )Hpq , where
ϕ(z) :=



0,

eiz − 1

eiz −
,
iz

z = 0,
z ̸= 0,

s

|ϕ(z)| =

1−

2 sin z 2(1 − cos z)
+
.
z
z2

(26)

For a qubit (d = 2) with A = diag(−x, x), the exact operator norm of TA is achieved on H = σx
and equals
s
sin(2x) 1 − cos(2x)
+
.
(27)
η2 (x) := |ϕ(2x)| = 1 −
x
2x2
For a symmetric qutrit (d = 3) with A = diag(−x, 0, x) and the unitary Householder reflection
√ √
√
H = 2vv ∗ − I defined by the unit vector v = ( q, 1 − 2q, q)T (q ∈ [0, 1/2]), ∥H∥op = 1 and
√
√
√
TA (H) = 2TA (vv ∗ ) = 2Dv P (x)Dv , where Dv = diag( q, 1 − 2q, q) and P (x)jk = ϕ(aj − ak )
is Hermitian with zero diagonal. Writing M (x, q) := 2Dv P (x)Dv , direct computation of the
characteristic polynomial det(λI − M (x, q)) = 0 yields the exact depressed cubic
λ3 − p(x, q) λ − c(x, q) = 0,

(28)

where
p(x, q) := 4q 2 |ϕ(2x)|2 + 8q(1 − 2q)|ϕ(x)|2 ,

(29)

c(x, q) := 16q (1 − 2q) Re ϕ(x) ϕ(2x) .

(30)

2

2


Because M (x, q) is Hermitian, its operator norm equals the largest magnitude λ3 (x, q) = max{|λ| :
λ3 − pλ − c = 0}, which satisfies λ3 (x, q) ≥ λ+ for the unique positive root λ+ of λ3 − pλ − |c| = 0.
Theorem 7 (Qutrit instability,
separation from the global qubit ceiling, and static bracket).
R
Define ρ⋆static := inf{K > 0 : 0K ψstat (x) dx ≥ K}, the exact convergence threshold attainable by
dimension-free operator-norm-output static one-step bounds of the form ∥TA (H)∥op ≤ ψ(ω(A)) ω(H)
(equivalently, on any fixed Hilbert space of dimension d ≥ 3 or d = ∞, the upper bounds below apply
verbatim since qutrit witnesses embed in H). Then:

11


(a) Qutrit instability and separation from the global qubit ceiling. Inside the symmetric
√
√ √
qutrit family A = diag(−x, 0, x), H = 2vv ∗ − I (v = ( q, 1 − 2q, q)T ), writing q = 12 − ε
(ε > 0) in (28) yields


λ3
where

1
2ε
x, − ε = η2 (x) +
∆(x) + O(ε2 ),
2
η2 (x)


2 Re ϕ(x)2 ϕ(2x)
∆(x) := 2|ϕ(x)| +
|ϕ(2x)|

(31)


2

− |ϕ(2x)|2 .

(32)

The coefficient ∆(x) changes sign strictly on the certified interval (38033/20000, 95083/50000),
that is (1.90165, 1.90166), with ∆(1.90165) < 0 < ∆(1.90166). Consequently, by continuity, symmetric qutrits strictly surpass η2 (x) on an open neighborhood of 1.90166 (and
at every x where ∆(x) > 0). Moreover, at all 59 certified grid points yj = j/50 in
[103/50, 161/50] = [2.06, 3.22], the qutrit lower bound Lj strictly exceeds the global qubit
ceiling Mhi = 125965/100000 (an upper bound on supu≥0 η2 (u)); by monotonicity of ψstat ,
ψstat (x) > sup η2 (u)

for every x ≥

u≥0

103
= 2.06.
50

(33)

(b) Two-sided exact rational bracket on ρ⋆static . Integrating 161 exact rational qubit/qutrit
lower-bound witnesses at yj = j/50 (j = 1, . . . , 161) via the exact monotone 3/2-Lipschitz
R 161/50
ψstat (x) dx ≥ 3.223118 > 3.22 = 161/50. Combined with
lower quadrature gives 0
Theorem 5,
637
161
= 3.185 < ρ⋆static ≤
= 3.220
200
50

7
(bracket width 200
= 0.035).

(34)

Proof. Part (a). Set q = 12 − ε in (29) and (30):

1
− ε = η2 (x)2 + 4ε 2|ϕ(x)|2 − η2 (x)2 + O(ε2 ),
2


1
c x, − ε = 8ε Re ϕ(x)2 ϕ(2x) + O(ε2 ).
2


p x,

Expanding the largest root λ3 (x, 12 − ε) = η2 (x) + αε + O(ε2 ) in λ3 − pλ − |c| = 0 yields
2η2 (x)2 α = 4η2 (x) 2|ϕ(x)|2 − η2 (x)2 + 8 Re ϕ(x)2 ϕ(2x) ,


and dividing by 2η2 (x)2 gives α = η22(x) ∆(x), proving (31). Exact rational interval arithmetic
in verify_zero_float.py verifies ∆(38033/20000) < 0 < ∆(95083/50000), and simultaneously
certifies both supu≥0 η2 (u) ≤ Mhi = 125965/100000 (see proof of Theorem 9(c)) and Lj > Mhi at
all 59 nodes yj ∈ [103/50, 161/50], starting at y103 = 103/50. Because ψstat is nondecreasing by
Lemma 2, every x ≥ 103/50 satisfies
ψstat (x) ≥ ψstat


103
50


≥ L103 > Mhi ≥ sup η2 (u).
u≥0

Part (b). By Lemma 2, ψstat is both nondecreasing and 3/2-Lipschitz on [0, ∞). On any
subinterval [yj−1 , yj ] of width h = yj − yj−1 where ψstat (yj−1 ) ≥ L
and ψstat (yj ) ≥ Lj , every
 j−1
y = yj−1 + t (t ∈ [0, h]) obeys ψstat (y) ≥ max Lj−1 , Lj − 32 (h − t) . Integrating this exact lower
envelope gives

(Lj − Lj−1 )2


hLj−1 +
,


Z yj

3
ψstat (y) dy ≥ h L − 3 h,
j

4
yj−1





hLj−1 ,

12

0 < Lj − Lj−1 ≤ 23 h,
Lj − Lj−1 > 32 h,
Lj ≤ Lj−1 .


At each strictly increasing node yj = j/50 (j = 1, . . . , 161), verify_zero_float.py computes an
exact rational lower bound Lj ≤ ψstat (yj ) via exact interval arithmetic on η2 (yj ) (for yj ≤ 1.90) and
R 161/50
on the positive root of the depressed cubic (28) (for yj > 1.90), summing to 0
ψstat (y) dy ≥
3.22311841 > 161/50, which implies ρ⋆static ≤ 161/50. The lower bound 637/200 ≤ ρ⋆static follows
from Theorem 5.
Remark 8 (Numerical evidence for a d = 3 → d = 4 separation at x = 5). At x = 5, consider
the 4 × 4 operator A = diag(−5,p
−7/5, 7/5, 5)
= 5) and the unitary Hermitian reflection
p (so ω(A)√
√
H = 2vv ∗ − I with v = ( q4 , 1/2 − q4 , 1/2 − q4 , q4 )T and rational weights q4 = 53/200
(vj2 ∈ {53/200, 47/200}). Direct numerical evaluation in tests/test_adversarial.py yields
∥TA (H)∥op = ∥2Dv P4 Dv ∥op > 1.569, whereas 1500 random Gaussian 3 × 3 Hermitian contractions
sampled over ω(A) ∈ [0.5, 5], together with a grid over d = 3 reflections, remain below 1.55. We
record this strictly as numerical evidence suggesting a second dimension transition d = 3 → d = 4
below x = 5; proving a rigorous global d = 3 upper bound over all ω(A) ≤ 5 remains an open
problem.

5

All-Dimension Correlated Hilbert-Schmidt Theorem

Theorem 7 proves that no operator-norm-output static one-step bound of the form ∥TA (H)∥op ≤
ψ(ω(A)) ω(H) can surpass 3.220 in general dimension. Pushing the guaranteed threshold far beyond
3.220 therefore motivates capturing the dynamical correlation between Hj (t) and its time integral
Aj (t), which Bagnasacco and Giovannetti [2] achieved for qubits (d = 2) via R3 geometry and an
Euler-Lagrange variational analysis. Remarkably, in the rescaled Hilbert-Schmidt norm
1
∥X∥hs := √ ∥X∥2 =
2


1/2
1
Tr(X ∗ X)
,
2


(35)

the correlated radial-speed inequality extends directly to every finite dimension d ≥ 2 and to
separable infinite-dimensional Hilbert spaces (d = ∞) via an elementary six-line Cauchy-Schwarz
proof. Note the trade-off in norm scaling: while the convergence
pthreshold constant is completely
independent of d, the Hilbert-Schmidt norm satisfies ∥X∥hs ≤ rank(X)/2 ∥X∥op (with equality
for flat spectra) and requires Hilbert-Schmidt generators when d = ∞; nevertheless, on traceless
qubits ∥X∥hs = ω(X) = ∥X∥op , and in every dimension convergence in ∥ · ∥hs automatically implies
convergence in operator norm.
Define the nondecreasing envelope η̃(r) := sup0≤u≤r η2 (u) and its global maximum M⋆ :=
supu≥0 η2 (u) (which is attained on [0, 2.06], as certified below). For every level m ∈ [0, M⋆ ], let
x(m) := inf u ≥ 0 : η2 (u) = m


(36)

be the first hitting time of level m by the continuous function η2 (with η2 (0) = 0). By construction,
η̃(u) ≤ m for every u ∈ [0, x(m)] with no monotonicity assumption on η2 , so the convex variational
map
!
ΨHS (Σ) :=

sup

mΣ −

m∈[0,M⋆ ]

Z x(m) q

m2 − η̃(u)2 du

0

(37)

is unconditionally well-defined for all Σ ≥ 0.
Theorem 9 (All-dimension correlated Hilbert-Schmidt convergence theorem). Let H be any
separable complex Hilbert space (2 ≤ dim H ≤ ∞) and let H ∈ L1 ([0, T ]; S2sa
(H)) be a BochnerR
integrable path of self-adjoint Hilbert-Schmidt Hamiltonians. Define Kjhs (t) := 0t ∥Hj (s)∥hs ds along
the Fer recursion (3). Then:
(a) Universal pointwise correlated inequality. For every j ≥ 1, Hj+1 ∈ L1 ([0, T ]; S2sa (H)),
and with fj (s) := ∥Aj (s)∥hs and hj (s) := ∥Hj (s)∥hs ,
∥Hj+1 (s)∥hs ≤ η̃ fj (s)

q

2

hj (s)2 − fj′ (s)
13

for almost every s ∈ [0, T ].

(38)


(b) Universal integrated one-step bound and quadratic decay. For every j ≥ 1 and
t ∈ [0, T ],
2
Kjhs (t)

hs
hs
Kj+1 (t) ≤ ΨHS Kj (t) ≤
.
(39)
π
(c) Certified all-dimension convergence past 1.95π. The map ΨHS is nondecreasing and
convex on [0, ∞) with ΨHS (0) = 0 and satisfies the exact rational bound
ΨHS


123
20


≤ 6.147939 < 6.15 =

123
=: ΣHS > 1.95π.
20

(40)

Consequently, ΨHS (Σ) < Σ for every Σ ∈ (0, ΣHS ]. Whenever K1hs (T ) < ΣHS , the Fer
product (2) converges doubly exponentially in both Hilbert-Schmidt norm and operator norm:
√

hs
∥U (t) − UN (t)∥op ≤ 2 ∥U (t) − UN (t)∥hs
and
∥U (t) − UN (t)∥hs ≤ Ψ◦N
HS K1 (t) → 0.
(41)
Additionally, ω(X) ≤ ∥X∥hs for every X ∈ S2sa (H).
Proof. Part (a). Drop the index j. Because A(t) = 0t H(s) ds is absolutely continuous in the
real Hilbert space (S2sa (H), ⟨X, Y ⟩hs = 12 Tr(XY )), the scalar radius f (s) = ∥A(s)∥hs is absolutely continuous with |f ′ (s)| ≤ h(s) a.e. At any Lebesgue point s of H: if A(s) = 0, then
Hj+1 (s) = T0 (H(s)) = 0 and η̃(0) = 0, so (38) is trivial. If A(s) ̸= 0, then f (s) > 0 and
f ′ (s) = ⟨A(s), H(s)⟩hs /f (s).
Since A(s) is compact and self-adjoint, the spectral theorem gives an orthonormal eigenbasis
P
{ep }p≥1 of H with A(s)ep = ap ep and 12 p a2p = f (s)2 . Writing Hpq := ⟨ep , H(s)eq ⟩, we have
P
⟨A(s), H(s)⟩hs = 12 p ap Hpp . By the Cauchy-Schwarz inequality,
R

′

f (s)

2

2
1P
1X 2
p ap Hpp
2
H ,
≤
1P
2
2 p pp
p ap
2


=

and therefore the off-diagonal Hilbert-Schmidt energy satisfies
2
1X
1X 2
|Hpq |2 = ∥H(s)∥2hs −
Hpp ≤ h(s)2 − f ′ (s) .
2 p̸=q
2 p

For every pair p =
̸ q, the elementary inequality (ap − aq )2 ≤ 2(a2p + a2q ) (integer version formalized
in Lean 4.36.0 as hs_eigenvalue_spread_sq) implies
|ap − aq |2 ≤ 2(a2p + a2q ) ≤ 2

X

a2r = 4f (s)2 =⇒ |ap − aq | ≤ 2f (s),

r≥1

and simultaneously proves ω(X) = (λmax (X) − λmin (X))/2 ≤ ∥X∥hs for every X ∈ S2sa (H). Since
(TA(s) (H(s)))pq = ϕ(ap − aq )Hpq with ϕ(0) = 0 and |ϕ(z)| = η2 (|z|/2), every p =
̸ q satisfies
|ϕ(ap − aq )| = η2 (|ap − aq |/2) ≤ η̃(f (s)). Summing over p ̸= q yields
∥TA(s) (H(s))∥2hs =

2 1 X
2

1X
|ϕ(ap − aq )|2 |Hpq |2 ≤ η̃ f (s) ·
|Hpq |2 ≤ η̃ f (s) h(s)2 − f ′ (s)2 ,
2 p̸=q
2 p̸=q

proving (38). Since η̃ ≤ M⋆ , Hj+1 ∈ L1 ([0, T ]; S2sa (H)).
Part (b) (Six-line Cauchy-Schwarz proof of (39)). Fix t ∈ [0, T ] and let s1 ∈ [0, t] be the
first maximizer of the continuous function f on [0, t], with fmax := f (s1 ) = maxs∈[0,t] f (s). Set
m := η̃(fmax ) ∈ [0, M⋆ ], so that η̃(f (s)) ≤ m for every s ∈ [0, t], and observe that the first hitting
time x(m) in (36) satisfies x(m) ≤ fmax because η2 attains its maximum m on the compact interval
[0, fmax ].

14


q
√
1. On [0, s1 ], the 2D Cauchy-Schwarz inequality ax1 + bx2 ≤ a2 + b2 x21 + x22 (valid regardless
of the sign of f ′ (s); integer version formalized as variational_cs_ineq) gives
q

η̃(f (s)) h(s)2 − f ′ (s)2 +

q

m2 − η̃(f (s))2 f ′ (s) ≤ m h(s)

a.e. on [0, s1 ].

(r) := 0r m2 − η̃(u)2 du on [0, fmax ], the chain rule
2. Defining the Lipschitz antiderivativeR Gm
s1 p 2
for absolutely continuous f gives 0
m − η̃(f (s))2 f ′ (s) ds = Gm (f (s1 )) − Gm (f (0)) =
Gm (fmax ), even if f is non-monotone on [0, s1 ].
R p

3. On [s1 , t], we simply use η̃(f (s)) h(s)2 − f ′ (s)2 ≤ m h(s).
p

4. Summing [0, s1 ] and [s1 , t] and noting Gm (fmax ) ≥ Gm (x(m)) (since x(m) ≤ fmax and the
integrand is nonnegative) yields
hs
Kj+1
(t) ≤ m

Z t
0

h(s) ds − Gm (fmax )

≤ m Kjhs (t) −

Z x(m) q
0

m2 − η̃(u)2 du ≤ ΨHS Kjhs (t) .


To prove ΨHS (Σ) ≤ Σ2 /π unconditionally in three elementary lines: observe that |ϕ(z)| = 01 (eiz −
R
eiλz ) dλ ≤ 01 (1 − λ)|z| dλ = |z|/2, so η2 (u) = |ϕ(2u)| ≤ u and hence η̃(u) ≤ u for all u ≥ 0. For
every m ∈ [0, M⋆ ], m = η2 (x(m)) ≤ x(m), so [0, m] ⊆ [0, x(m)] and
R

Z x(m) q
0
Σ2

m2 − η̃(u)2 du ≥

2Σ 2

Z mp
0

m2 − u2 du =

π 2
m ,
4

Σ2

whence mΣ − π4 m2 = π − π4 m − π
≤ π for every m ∈ [0, M⋆ ].
39
Part (c). For every u ≥ 5/2, (27) gives η2 (u)2 ≤ 1 + u1 + u12 ≤ 25
= 1.56 (rational tail
bound formalized in Lean 4.36.0 as eta2_tail_bound_all_ge_five_halves), whereas at u⋆ =
204279/100000 exact rational interval arithmetic gives η2 (u⋆ )2 > 1.58538 > 39/25. Combined
with exact interval verification on [2.06, 2.50] in verify_zero_float.py proving η2 (u) < η2 (u⋆ )
on [2.06, 2.50], every first hitting time x(m) (m ∈ [0, M⋆ ]) lies strictly inside [0, 2.06]. Across
430 rational subintervals of [0, 2.06], using the monotone cumulative upper envelope Ẽub [k] =
R x(m) p
max1≤j≤k Eub [j] ≥ supu≤rk η̃(u), exact rational Riemann lower bounds on 0
m2 − η̃(u)2 du
certify (40). Because ΨHS (Σ) is a pointwise supremum of affine functions Σ 7→ mΣ − I(m) with
slopes m ≥ 0, it is nondecreasing and convex on [0, ∞) with ΨHS (0) = 0; therefore ΨHS (Σ) < Σ
holds for every Σ ∈ (0, ΣHS ] immediately by convexity, and monotonicity preserves the bound
under
iteration Ψ◦N
HS . Finally, for every unitary VN (t), ∥U
√ (t) − UN (t)∥hs = ∥VN (t) − I∥hs ≤
Rt
hs (t), and ∥X∥
∥H
(s)V
(s)∥
ds
=
K
≤
∥X∥
=
2∥X∥hs yields (41).
op
2
N
+1
N
hs
N +1
0
Remark 10 (Identification with the sharp qubit map of [2]). On the initial interval [0, x⋆ ] where
η2 is strictly increasing up to its global peak x⋆ ≈ 2.0428 (as established in [2]), η̃(u) = η2 (u)
and m = η2 (x) is a bijection [0, x⋆ ] ↔ R[0, p
M⋆ ]. Thus ΨHS (Σ) coincides identically with the qubit
x
map Ψqubit (Σ) = max0≤x≤x⋆ [η2 (x)Σ − 0 η2 (x)2 − η2 (u)2 du] of Bagnasacco and Giovannetti [2],
whose unrounded numerical fixed point is ρqubit ≈ 6.2106 ≈ 1.98π. Moreover, embedding any
traceless planar qubit Hamiltonian H2 (t) from [2] as H(t) = H2 (t) ⊕ 0 in any dimension d ≥ 2
preserves ∥H(t)∥hs = ω(H2 (t)) and the block structure of the Fer recursion, showing that ΨHS is
approached (and, under the attainability construction of [2], attained) in every dimension d ≥ 2.

6

Verification Architecture and Formalization Scope

To ensure that no numerical artifact, floating-point rounding error, or hidden assumption enters our
certified bounds, all quantitative claims are backed by a transparent three-code-layer verification
pipeline accompanying this manuscript, summarized in Table 3.
15


Table 3: Exact verification scope across the three code layers accompanying this paper.
Layer

Artifact

What Is Verified (Exact Scope)

Layer 1:
Zero-Float Exact
Q Replay

scripts/verify_zero_float.py +
certs/fer_haagerup_certs.json

AST audit (0,0,0) and runtime_floats=0. Strict
node ordering (xj and yj ); exact rational LDLT PD
check of all 128 matrices (M+ , M− , Q0 , Q1 ); exact
2N + 1 Chebyshev Markov-Lukács identities;
programmatic cross-check linking
lean/FerMagnusBarrier.lean certBounds
(bj /107 ≥ Bj ) and gridSteps; strict envelope
monotonicity on all 32 intervals; unified bridge check
b (6/5) < 11/10; exact Machin π enclosure;
Ψ
Kcert = 637/200; xc ∈ (1.90165, 1.90166); 59 qutrit
nodes beating global qubit ceiling Mhi ; 161-node
static bracket 161/50; global η2 peak localization on
[0, 2.06] and ΣHS = 123/20 contraction.

Layer 2:
Adversarial
Numerical Suite

tests/test_adversarial.py
(pytest -v -W error, 8/8 PASS)

Direct numerical verification of TA (H) across
d ∈ {2, 3, 4, 6, 8, 10, 12} in Schatten p ∈ {1, 2, 4, ∞}
and all Ky Fan k-norms (k = 1, . . . , d); Hadamard
series tail; exact qutrit cubic; sampled d = 3 vs.
d = 4 numerical comparison at x = 5 (Remark 8);
2-step Magnus branch-point divergence + smooth
rotating field in d ∈ {2, 3, 4, 8}; Theorem 9 pointwise
and integrated checks in d ∈ {2, 3, 4, 6, 10}; negative
controls rejecting both 10−6 (Markov-Lukács) and
1/20 (LDLT ) Gram perturbations; Layer 1
byte-identical --check replay.

Layer 3: Pure-Init
Lean 4.36.0

lean/FerMagnusBarrier.lean +
lean/AuditAxioms.lean (lake
build --wfail + leanchecker
--fresh)

All 27 public theorems audited in
AuditAxioms.lean, zero sorry, zero
Classical.choice, zero native_decide: integer
algebraic building blocks (homogeneous Chebyshev
multiplication, nonnegative weighted sum-of-squares
positivity, scalar real-block pairing identity,
Haagerup polarization, finite-list complex and real
Cauchy-Schwarz, (a − b)2 ≤ 2(a2 + b2 ), rational
1 + 1/u + 1/u2 ≤ 39/25 on u ≥ 5/2, rational
semiconvex envelope monotonicity and
sub/super-unity lemmas) plus exact
cleared-denominator arithmetic for the 32-node
quadrature, strict envelope monotonicity, all-K
contraction grid, truncated Machin upper bound
< 31416/10000, and benchmark/separation
inequalities.

We emphasize the exact boundary between formal layers: the 128 dense rational LDLT
factorizations, the 2N + 1 Chebyshev mode equalities, the analytic alternating-series trigonometric
enclosures, and the programmatic ceiling check linking bj /107 ≥ Bj to certBounds are verified in
exact arbitrary-precision Q arithmetic by Layer 1 (fractions.Fraction, checked by static AST
inspection and summary-output type audit). Layer 3 independently machine-checks in pure-Init
Lean 4.36.0 the discrete integer/combinatorial building blocks listed in Table 3 together with all
cleared-denominator node inequalities for quadrature, envelope monotonicity, all-K contraction,
truncated Machin arithmetic, and benchmark comparisons consuming those linked certBounds.

7

Discussion and Open Directions

We have resolved the general-dimension Fer convergence barrier in two complementary senses: in
operator norm and every normalized unitarily invariant norm, the Fer expansion converges past
the universal Magnus barrier π up to Kcert = 637/200 = 3.185 in every Hilbert-space dimension
16


2 ≤ d ≤ ∞; and in the rescaled Hilbert-Schmidt norm, the correlated bound of Theorem 9 certifies
convergence up to ΣHS = 123/20 = 6.15 > 1.95π across all separable Hilbert spaces 2 ≤ d ≤ ∞ (with
ΨHS coinciding with the sharp qubit map of [2]), implying operator-norm convergence whenever
the generator is Hilbert-Schmidt.
Two concrete open problems remain for future work. First, our two-sided bracket ρ⋆static ∈
[3.185, 3.220] pins down the ceiling of all operator-norm-output static one-step bounds ∥TA (H)∥op ≤
ψ(ω(A)) ω(H) to within 1.1%; proving a rigorous global d = 3 upper bound at x = 5 (confirming the
numerical evidence of Remark 8 for a d = 3 → d = 4 separation) and determining whether ψstat (x) =
ψcb (x) holds identically for all x > 0 are attractive open questions in Schur-multiplier theory. Second,
while Theorem 9 achieves a dimension-free correlated threshold past 1.95π in Hilbert-Schmidt
norm, it remains open whether a half-width-output static bound ω(TA (H)) ≤ ψω (ω(A)) ω(H) or a
dynamical correlation inequality in operator norm can push the general-dimension operator-norm
Fer radius beyond ρ⋆static ≤ 3.220.

Acknowledgments
The author acknowledges the use of automated symbolic, optimization, and formal verification
software in the construction and auditing of the exact rational certificates and Lean 4 proofs; all
mathematical formulations, proofs, and conclusions are the sole responsibility of the author.

References
[1] A. B. Aleksandrov and V. V. Peller. Operator Lipschitz functions. Russian Mathematical
Surveys, 71(4):605-702, 2016.
[2] Lorenzo Bagnasacco and Vittorio Giovannetti. Fer expansion converges almost twice as far as
Magnus for qubits, 2026.
[3] Lorenzo Bagnasacco and Vittorio Giovannetti. Improved convergence radius of the Fer
expansion for Hermitian generators, 2026.
[4] Rajendra Bhatia. Matrix Analysis, volume 169 of Graduate Texts in Mathematics. Springer,
New York, 1997.
[5] Sergio Blanes, Fernando Casas, José A. Oteo, and José Ros. Magnus and Fer expansions for
matrix differential equations: the convergence problem. Journal of Physics A: Mathematical
and General, 31(1):259-268, 1998.
[6] Sergio Blanes, Fernando Casas, José A. Oteo, and José Ros. The Magnus expansion and some
of its applications. Physics Reports, 470(5-6):151-238, 2009.
[7] Fernando Casas. Sufficient conditions for the convergence of the Magnus expansion. Journal
of Physics A: Mathematical and Theoretical, 40(50):15001-15017, 2007.
[8] François Fer. Résolution de l’équation matricielle U̇ = pU par produit infini d’exponentielles
matricielles. Bulletin de la Classe des Sciences, Académie Royale de Belgique, 44:818-829,
1958.
[9] Israel C. Gohberg and Mark G. Krein. Introduction to the Theory of Linear Nonselfadjoint
Operators, volume 18 of Translations of Mathematical Monographs. American Mathematical
Society, Providence, RI, 1969.
[10] Arieh Iserles. Solving linear ordinary differential equations by exponentials of iterated commutators. Numerische Mathematik, 45(2):183-199, 1984.

17


[11] Gyula Lakos. Convergence estimates for the Magnus expansion II. C ∗ -algebras, 2019.
[12] Wilhelm Magnus. On the exponential solution of differential equations for a linear operator.
Communications on Pure and Applied Mathematics, 7(4):649-673, 1954.
[13] Per Christian Moan and Jitse Niesen. Convergence of the Magnus series. Foundations of
Computational Mathematics, 8(3):291-301, 2008.
[14] Vern I. Paulsen. Completely Bounded Maps and Operator Algebras, volume 78 of Cambridge
Studies in Advanced Mathematics. Cambridge University Press, Cambridge, 2002.
[15] Vladimir V. Peller. Hankel operators in the perturbation theory of unitary and self-adjoint
operators. Functional Analysis and Its Applications, 19(2):111-123, 1985.
[16] Gilles Pisier. Similarity Problems and Completely Bounded Maps, volume 1618 of Lecture
Notes in Mathematics. Springer, Berlin, 2001.
[17] Joseph G. Stampfli. The norm of a derivation. Pacific Journal of Mathematics, 33(3):737-747,
1970.
[18] Gábor Szegő. Orthogonal Polynomials, volume 23 of AMS Colloquium Publications. American
Mathematical Society, Providence, RI, 4th edition, 1975.

18
