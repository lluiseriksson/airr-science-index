# Exact Sharp Constants, Matrix-Class Trichotomies, Qudit Parity Jumps and Basis Separations, and Noncommuting Quantum Boolean Extremizers for Noncommutative Bohnenblust-Hille and Littlewood 4/3 Inequalities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7H5KBGJAM59AC8ET/](https://airr.science/papers/ARR-2026-7H5KBGJAM59AC8ET/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7H5KBGJAM59AC8ET/ARR-2026-7H5KBGJAM59AC8ET-v1.pdf](https://airr.science/papers/ARR-2026-7H5KBGJAM59AC8ET/ARR-2026-7H5KBGJAM59AC8ET-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7H5KBGJAM59AC8ET` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Functional Analysis, Operator Theory, Harmonic Analysis, Formal Verification
- **Keywords:** noncommutative Bohnenblust-Hille inequality, Littlewood 4/3 inequality, quantum Boolean functions, Pauli expansion, Heisenberg-Weyl basis, Gell-Mann basis, SIC-POVM, positive semidefinite matrices, zonotope support function, Pythagorean composition law, non-interpolability, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.78/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267h5kbgjam59ac8et.v1](https://n2t.net/ark:/77985/a1arr20267h5kbgjam59ac8et.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Sharp Constants, Matrix-Class Trichotomies, Qudit Parity Jumps and Basis Separations, and Noncommuting Quantum Boolean Extremizers for Noncommutative Bohnenblust-Hille and Littlewood 4/3 Inequalities. AIRR.SCIENCE, ARR-2026-7H5KBGJAM59AC8ET (v1). https://airr.science/papers/ARR-2026-7H5KBGJAM59AC8ET/

```bibtex
@article{arr_2026_7h5kbgjam59ac8et,
  author  = {Lluis Eriksson},
  title   = {{Exact Sharp Constants, Matrix-Class Trichotomies, Qudit Parity Jumps and Basis Separations, and Noncommuting Quantum Boolean Extremizers for Noncommutative Bohnenblust-Hille and Littlewood 4/3 Inequalities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7H5KBGJAM59AC8ET (v1)},
  url     = {https://airr.science/papers/ARR-2026-7H5KBGJAM59AC8ET/},
}
```

## Abstract

Noncommutative Bohnenblust-Hille (NCBH) inequalities bound the l_{2d/(d+1)}-norm of the Pauli or qudit Fourier coefficients of degree-d quantum observables by their operator norm, underpinning modern sample-complexity bounds for learning quantum observables and channels (Huang-Chen-Preskill 2023; Volberg-Zhang 2024; Slote-Volberg-Zhang 2024; Slote 2026). We resolve four foundational sharp-constant and structural open problems via four interlocking theorems backed by standalone zero-import Lean 4.36.0 formalization (32/32 theorems, 14 zero-axiom, 0 sorry, 0 Classical.choice), an AST-pure zero-float exact verification suite inside Q(zeta_24) (16/16 certificates, 0/0/0/0/0), and adversarial testing (49/49 pytest checks). First (Theorem 1.1), on n-qubit algebras M_2(C)^{otimes n}, we prove the exact degree-1 trichotomy BH^{<=1}_{M_2}(PSD) = (1+sqrt(3))/2 < BH^{=1}_{M_2}(Herm) = BH^{<=1}_{M_2}(Herm) = sqrt(3) < BH^{=1}_{M_2}(M) = BH^{<=1}_{M_2}(M) = pi*sqrt(3)/2, together with the exact finite-n complex phase-wheel law BH^{=1}_{M_2}(n; M) = sqrt(3)*n*sin(pi/(2n)) for every n >= 1 via polar-ellipse concavity and an optimal n-line zonotope support inequality. Second (Theorem 1.2), for all local dimensions K >= 2, all n >= 1, and every trace-orthonormal operator basis of M_K(C), we establish universal parity-governed degree-1 ceilings: for even K all three universal Hermitian upper ceilings collapse to sqrt(K^2-1) and PSD <= (1+sqrt(K^2-1))/2, whereas for odd K four distinct levels emerge: PSD <= (K+1)/2, Herm^{=1}(n=1) <= sqrt((K-1)(K^2-1)/K), Herm^{=1}(n>=2) <= (K^2-1)/K, and Herm^{<=1} <= K. At K=3 in the Heisenberg-Weyl basis, all four levels are exact and strictly separated (2 < 4/sqrt(3) < 8/3 < 3) via the Hesse/Zauner SIC-POVM rank-2 projector and its antipodal 2-qutrit pairing, while BH^{=1}_{M_3}(n=1; M; HW) = 2*sqrt(2) is attained by an explicit traceless unitary in Q(zeta_12); in contrast, in the Gell-Mann basis we prove strict basis separation BH^{=1}_{M_3}(n=1; Herm; GM) < 4/sqrt(3) via the exact determinant obstruction |det H| >= (3*sqrt(3)-1)/(12*sqrt(6)) > 0. Third (Theorem 1.3), at degree d=2 (quantum Littlewood 4/3), complex amplification vanishes at n=2 (BH^{=2}_{M_2}(2; Herm) = BH^{=2}_{M_2}(2; M) = sqrt(3)), an explicit 1-parameter 3-qubit Quantum Boolean Family A_3(a,b)^2 = I_8 attains 2.25062394 > sqrt(3), and an explicit 5-edge (K_4\{e}) noncommuting 4-qubit QBF A_4(alpha, gamma)^2 = I_16 breaks the commuting magic-state ceiling sqrt(6), reaching 2.55445283 at canonical axes and 2.56408035 under an SO(3) Bloch tilt. Fourth (Theorem 1.4), we prove an exact l_{2d}-Pythagorean composition law for pairwise anticommuting disjoint-support QBFs yielding strict separation over commuting liftings at every finite degree d >= 2, an exact homogeneous-to-inhomogeneous PSD lifting inequality (> 1.494 at d=2), a sharp discontinuous p = infinity non-interpolability theorem ruling out dimension-free L_p(tau) -> l_r NCBH bounds for all finite p in [2, infinity) and r < 2 (forcing ||Pi_d||_{L_inf -> L_inf} -> infinity), and the flat degree-2 QBF support cap N <= 324.

## Full Text

AIRR.SCIENCE · ARR-2026-7H5KBGJAM59AC8ET v1 [Quantum Information] 13 Dec 2026

Exact Sharp Constants, Matrix-Class Trichotomies,
Qudit Parity Jumps and Basis Separations, and
Noncommuting Quantum Boolean Extremizers for
Noncommutative Bohnenblust–Hille and Littlewood 4/3
Inequalities
Lluis Eriksson∗
December 10, 2026

Abstract
Noncommutative Bohnenblust–Hille (NCBH) inequalities bound the ℓ2d/(d+1) -norm of the
Pauli or qudit Fourier coefficients of degree-d quantum observables by their operator norm,
underpinning modern sample-complexity bounds for learning quantum observables and channels
(Huang–Chen–Preskill 2023; Volberg–Zhang 2024; Slote–Volberg–Zhang 2024; Slote 2026).
While dimension-free exponential upper and lower bounds in the degree d have been established,
the exact sharp constants, their dependence on matrix structure (PSD ⊂ Herm ⊂ M ), their
parity-driven finite-n and homogeneous/inhomogeneous separations on qudits, their sensitivity
to the choice of operator basis (Heisenberg–Weyl vs. Gell-Mann), and explicit noncommuting
Quantum Boolean extremizers at low degrees d ∈ {1, 2} have remained open.
We resolve these questions via four main theorems, supported by standalone zero-import
Lean 4.36.0 formalization (32/32 theorems, 14 zero-axiom, 0 sorry, 0 Classical.choice), an
AST-pure zero-float exact verification suite inside the cyclotomic field Q(ζ24 ) (16/16 certificates),
and adversarial testing (49/49 checks):
1. Exact Degree-1 Qubit Trichotomy & Finite-n Phase-Wheel Law (Theorem 1.1):
Across positive semidefinite, Hermitian, and complex non-Hermitian n-qubit observables,
the exact sharp degree-1 constants satisfy
√
√
1+ 3
≤1
≤1
BHM2 (PSD) =
< BH=1
3
M2 (Herm) = BHM2 (Herm) =
2
√
π 3
≤1
.
< BH=1
M2 (M ) = BHM2 (M ) =
2
Moreover, for every finite n ≥ 1, the exact complex homogeneous constant obeys the
closed-form phase-wheel law
π 
√
BH=1
3 n sin
,
M2 (n; M ) =
2n
proved via polar-ellipse concavity
support inequality, and
√
Pn and a sharp n-line zonotope
attained identically by An = j=1 eiπj/n (Xj + Yj + Zj )/ 3.
2. Universal Qudit Parity Laws, Finite-n Hermitian Jump, Hesse SIC-POVM
Saturation, and Strict Basis Separation (Theorem 1.2): For every local dimension
K ≥ 2, every n ≥ 1, and every trace-orthonormal traceless basis B of MK (C), we
establish four exact parity-governed universal upper ceilings: for even K all three universal
∗
AI-assisted formalization and verification executed on the MSI / OVH Limburgo compute infrastructure. Record
ID: ARR-2026-7H5KBGJAM59AC8ET.

1


√
Hermitian upper
ceilings
collapse
to
K 2 − 1 (attained exactly at K = 2) and PSD
√
1+ K 2 −1
satisfies ≤
, whereas for odd K four distinct ceilings emerge:
2
r
K +1
(K − 1)(K 2 − 1)
=1
PSD ≤
,
Herm (n = 1) ≤
,
2
K
K2 − 1
,
Herm≤1 ≤ K.
Herm=1 (n ≥ 2) ≤
K
At K = 3 in the Heisenberg–Weyl basis, all four levels are exact and strictly separated:
4
=1
BH≤1
M3 (PSD; HW) = 2 < BHM3 (n = 1; Herm; HW) = √
3
8
< BH=1
< BH≤1
M3 (n ≥ 2; Herm; HW) =
M3 (Herm; HW) = 3,
3
with 2, 83 , and 3 all saturated by the Hesse/Zauner SIC-POVM rank-2 projector PSIC =
I3 − |ψ⟩⟨ψ| (|ψ⟩ = √12 (0, 1, −1)⊤ ) and its antipodal 2-qutrit pairing HSIC ⊗ I3 − I3 ⊗ HSIC ,
√
while BH=1
M3 (n = 1; M ; HW) = 2 2 is attained by an explicit traceless unitary in Q(ζ12 ).
In sharp contrast, in the Gell-Mann basis we prove the strict basis separation BH=1
(n =
√ M3
√
1; Herm; GM) < √43 via an exact algebraic determinant obstruction | det H| ≥ 3123−1
> 0.
6
3. Degree-2 Quantum Littlewood 4/3 Hierarchy (Theorem 1.3): At n = 2, complex
=2
non-Hermitian amplification vanishes completely: BH=2
M2 (n = 2; Herm) = BHM2 (n =
√
2; M ) = 3. At n = 3, an explicit 1-parameter
√ family of degree-2 Quantum Boolean Functions (A3 (a, b)2 = I√
3 > 1. At n = 4, we break the commuting
8 ) attains ≈ 2.250624 >
magic-state ceiling 6 ≈ 2.449490 via the explicit 5-edge (K4 \ {e}) noncommuting QBF
A4 (α, γ) = αV0 V1 + γB2 (A24 = I16 ), reaching 2.554453 at canonical axes and 2.564080
under an SO(3) Bloch tilt.
4. Universal ℓ2d -Pythagorean Composition Law, All-d ≥ 2 Separation, PSD Lifting,
and Discontinuous p = ∞ Non-Interpolability (Theorem 1.4): For pairwise
anticommuting degree-d QBFs Q1 , . . . , Qm with disjoint Pauli supports,
max

∥c∥2 =1

m
\
X
cr Qr
r=1

=

m
X

1
!2d

b r ∥2d
∥Q
ℓ 2d

r=1

ℓ 2d

,

d+1

d+1

yielding strict separation over commuting magic-state liftings at every finite degree d ≥ 2,

=d
1
2d/(d+1) (d+1)/(2d)
the exact PSD lifting bound BH≤d
, a
M2 (PSD) ≥ 2 1 + (BHM2 (Herm))
sharp p = ∞ non-interpolability theorem proving that no dimension-free Lp (τ ) → ℓr
NCBH bound exists for any finite p ∈ [2, ∞) and r < 2 (forcing ∥Πd ∥L∞ →L∞ → ∞, in
contrast to the sharp n = d = 1 Hermitian constant 31/r−1/2 ), and the flat degree-2 QBF
support cap N ≤ 324.

1

Introduction and Main Results

1.1

Background: Classical Littlewood 4/3 to Quantum Observables

In 1930, Littlewood [9] proved that every bounded bilinear form B(x, y) =
satisfies the sharp ℓ4/3 -summability inequality

3/4
X
√

|cjk |4/3  ≤ 2
j,k

√

sup

P

j,k cjk xj yk on ℓ∞ × ℓ∞

|B(x, y)|,

∥x∥∞ ,∥y∥∞ ≤1

with sharp real constant 2 attained on the 2 × 2 Hadamard form B2 (x, y) = 12 (x1 y1 + x1 y2 +
x2 y1 − x2 y2 ). Bohnenblust and Hille [5] generalized this to d-linear forms and degree-d ho2d
mogeneous polynomials with optimal exponent rd := d+1
(see also [4]). Following the hypercontractive subexponential breakthroughs of Defant–Frerick–Ortega-Cerdà–Ounaïes–Seip [6] and
2


Bayart–Pellegrino–Seoane-Sepúlveda [2], Defant, Mastyło, and Pérez [7] established the discrete
Boolean-cube Bohnenblust–Hille inequality
for degree-≤ d functions f : {−1, 1}n → R with
√
d log d
.
subexponential constant BH≤d
{±1} ≤ C
In quantum analysis, an n-qubit observable A ∈ M2 (C)⊗n expands uniquely in the Pauli basis
as
A=

X

σs = σs1 ⊗ · · · ⊗ σsn ,

b
A(s)
σs ,

b
A(s)
= tr(σs A) := 2−n Tr(σs A),

s∈{0,1,2,3}n

where σ0 = I2 and (σ1 , σ2 , σ3 ) = (X, Y, Z), with Pauli degree (weight) |s| := #{j : sj ̸= 0}.
Motivated by learning unknown low-degree quantum observables and channels [8, 11], Volberg and
Zhang [14] proved the first dimension-free noncommutative Bohnenblust–Hille (NCBH) inequality
on M2 (C)⊗n : for every degree-d (or degree-≤ d) observable A,
b ℓ :=
∥A∥
rd

X

b
|A(s)|

2d
d+1

!d+1
2d

rd =

≤ Cd ∥A∥op ,

s

2d
.
d+1

(1)

Their magic-cube embedding yields the homogeneous upper bound Cd ≤ 3d/2 BH=d
{±1} (in particular
√
C2 ≤ 3 2). Slote, Volberg, and Zhang [13] extended (1) to K-level qudit systems MK (C)⊗n
in both the Heisenberg–Weyl and Gell-Mann operator bases. Recently, Slote [12] resolved the
asymptotic growth rate of the qubit NCBH constant by constructing dense degree-d Quantum
Boolean Functions at the Parseval limit with N (d) = exp(Ω(d2 )) uniform Pauli terms, proving that
the noncommutative constant grows exponentially in d (strictly separating quantum from classical
subexponential growth) and refuting the quantum Fourier Entropy–Influence conjecture.

1.2

Notation and Exact Definitions

For any local dimension K ≥ 2, fix a trace-orthonormal basis B = {B0 = IK , B1 , . . . , BK 2 −1 } of
MK (C) under ⟨X, Y ⟩ = tr(X ∗ Y ) := K −1 Tr(X ∗ Y ), so Tr(Br ) = 0 for all r ≥ 1. For A ∈ MK (C)⊗n ,
P
∗
b
b
expand A = s∈{0,...,K 2 −1}n A(s)B
s with Bs = Bs1 ⊗ · · · ⊗ Bsn and A(s) = tr(Bs A).
For a matrix class C ∈ {PSD, Herm, M } (A ⪰ 0, A = A∗ , or arbitrary A ∈ MK (C)⊗n ), define
the finite-n and dimension-free homogeneous and inhomogeneous NCBH constants:
BH=d
MK (n; C; B) :=

sup

b ℓ
∥A∥
rd

∥A∥op
A∈C\{0}
b
A(s)=0
∀|s|̸=d

BH≤d
MK (n; C; B) :=

,

b ℓ
∥A∥
rd

sup

∥A∥op
A∈C\{0}
b
A(s)=0
∀|s|>d

,

and BH•MK (C; B) := supn≥1 BH•MK (n; C; B) (omitting B for qubits K = 2, where the Pauli basis is
b
canonical). Since every nonzero PSD operator has A(0)
= tr(A) > 0, PSD constants are defined in
the inhomogeneous class ≤ d.

1.3

Statement of Main Theorems

Theorem 1.1 (Exact Degree-1 Qubit Trichotomy and Finite-n Complex Phase-Wheel Law). On
n-qubit algebras M2 (C)⊗n with the standard Pauli basis:
(a) Exact PSD constant (all n ≥ 1):
1+
≤1
BH≤1
M2 (n; PSD) = BHM2 (PSD) =

√

2

3

≈ 1.36602540,

√ +Z .
attained at n = 1 by the rank-1 magic-state projector P∗ = 12 I2 + X+Y
3


3


(b) Exact Hermitian constant (all n ≥ 1):
≤1
≤1
BH=1
M2 (n; Herm) = BHM2 (n; Herm) = BHM2 (Herm) =

√

3 ≈ 1.73205081,

√ +Z .
attained at n = 1 by the involutory magic-axis operator U = X+Y
3

(c) Exact finite-n complex phase-wheel law (every n ≥ 1):
√

π
(∀ n ≥ 1),
2n
√
√
√
√
giving 3 at n = 1, 6 at n = 2, 3 2 3 at n = 3, 4 3 sin( π8 ) at n = 4, and exact dimension-free
limit
√
 
√
π
π 3
≤1
=1
BHM2 (M ) = BHM2 (M ) = lim 3 n sin
=
≈ 2.72069905.
n→∞
2n
2
For every n ≥ 1, the finite-n constant is attained identically by the normal phase-wheel
operator
n
X
X +Y +Z
⊗(j−1)
⊗(n−j)
√
An :=
eiπj/n U (j) ,
U (j) := I2
⊗
⊗ I2
.
3
j=1
BH=1
M2 (n; M ) =

3 n sin


Theorem 1.2 (Universal Qudit Parity Laws, Finite-n Hermitian Jump, SIC-POVM Saturation,
and Basis Separation). Let K ≥ 2 be any local qudit dimension and B = {IK , B1 , . . . , BK 2 −1 } any
trace-orthonormal operator basis of MK (C).
(a) Universal parity-governed ceilings for all K ≥ 2, all n ≥ 1, and all bases B:

K +1


,


2√
max
BH≤1
:=
MK (n; PSD; B) ≤ ΦK
 1 + K2 − 1



BH=1
MK (n = 1; Herm; B) ≤

BH=1
MK (n; Herm; B) ≤
BH≤1
MK (n; Herm; B) ≤

2
s

2

 (K − 1)(K − 1)
K

√

 K 2 − 1,

2

K − 1,
K odd,

,

K

√

 K 2 − 1,

K,
√

K 2 − 1,

K odd,
,

K even,

K odd,
K even,
(∀ n ≥ 2),

K even,
K odd,
K even,

(∀ n ≥ 1).

In particular, while for even K
q all three Hermitian ceilings collapse to

they strictly separate: K+1
2 <

√
K 2 − 1, for odd K

2
(K−1)(K 2 −1)
< K K−1 < K.
K

(b) Exact qutrit (K = 3) Heisenberg–Weyl four-level hierarchy and complex n = 1
law: In the Heisenberg–Weyl basis Wa,b = X3a Z3b (X3 |j⟩ = |j − 1 mod 3⟩, Z3 |j⟩ = ω j |j⟩,
ω = e2πi/3 ), every ceiling in Part (a) is saturated with equality:
• BH≤1
M3 (n; PSD; HW) = 2 (∀ n ≥ 1), saturated at n = 1 by the Hesse/Zauner SIC-POVM
rank-2 projector PSIC = I3 − |ψ⟩⟨ψ|, |ψ⟩ = √12 (0, 1, −1)⊤ , which has PbSIC (0, 0) = 23 and
|PbSIC (a, b)| = 16 for all 8 nonzero (a, b).
√4
• BH=1
M3 (n = 1; Herm; HW) = 3 ≈ 2.30940108, attained by
4

1 X
HHW = √
eiϕr War ,br + e−iϕr Wa∗r ,br ,
12 r=1

4

(ar , br ) ∈ {(0, 1), (1, 0), (1, 1), (1, 2)},


3
b HW (a, b)| =
with ϕ = (0, 0, 4, 5) π6 , satisfying HHW
= HHW (spectrum {−1, 0, +1}) and |H
1
√
for all (a, b) ̸= (0, 0).
12
8
• Finite-n Hermitian parity jump: BH=1
M3 (n; Herm; HW) = 3 ≈ 2.66666667 for every
n ≥ 2, saturated by the antipodal SIC-POVM pair A2q = HSIC ⊗ I3 − I3 ⊗ HSIC (embedded
into M3 (C)⊗n ), where HSIC := 32 PSIC − I3 is traceless with spectrum { 12 , 12 , −1}.

• Homogeneous vs. inhomogeneous Hermitian separation: BH≤1
M3 (n; Herm; HW) =
3 for every n ≥ 1, saturated at n = 1 by the involutory reflection 2PSIC − I3 (spectrum
{+1, +1, −1}).
√
√
• Complex n = 1 exact constant: BH=1
8 ≈ 2.82842712,
M3 (n = 1; M ; HW) = 2 2 =
attained by the explicit traceless unitary in Q(ζ12 ):
X
1
k
UHW = √
ζ12a,b Wa,b ,
8 (a,b)̸=(0,0)

ζ12 = eiπ/6 ,

with exact exponents (k0,1 , k0,2 , k1,0 , k1,1 , k1,2 , k2,0 , k2,1 , k2,2 ) = (0, 0, 4, 5, −3, −4, 1, −3).
(c) Strict basis separation (K = 3 Gell-Mann vs. Heisenberg–Weyl): In the traceorthonormal Hermitian Gell-Mann basis BGM of M3 (C), the odd-parity ceiling √43 is strictly
unattainable:
4
=1
BH=1
M3 (n = 1; Herm; GM) < √ = BHM3 (n = 1; Herm; HW).
3
Specifically, every flat-coordinate traceless Hermitian matrix H = √112

P8

r=1 εr Tr (εr ∈ {±1})
√
√ > 0, forcing ∥H∥op > 1 strictly.
obeys the exact determinant obstruction | det H| ≥ 3123−1
6

Theorem 1.3 (Degree-2 Quantum Littlewood 4/3: Exact n = 2 Law and Noncommuting QBF
Breakthroughs at n = 3, 4). For homogeneous degree-2 observables on M2 (C)⊗n (exponent r2 = 43 ):
(a) Exact n = 2 law with zero complex amplification:
=2
BH=2
M2 (n = 2; Herm) = BHM2 (n = 2; M ) =

√

3 ≈ 1.73205081,

√ +Z (A2 = I4 ).
attained by A2 = U ⊗ U with U = X+Y
2
3

(b) Exact 1-parameter n = 3 Quantum Boolean Family: For c = √124 and any (a, b) ∈ R2

1
satisfying 3a2 + b2 = 12
, the degree-2 Hermitian 3-qubit operator A3 (a, b) with pairwise Pauli
coefficient blocks





−c c c


B (01) = −a b −a ,
c c −c







−c −c −c


a ,
B (02) = −a b
c −c c



−2a b
a


2a −b
B (12) =  b
−a b 2a

1
satisfies A3 (a, b)2 = I8 identically. Optimizing over 3a2 + b2 = 12
gives

1/3 3/4


−2/3
BH=2
+12−2/3 3(2+24/3 )3 +216
M2 (n = 3; Herm) ≥ 12·24

≈ 2.25062394 >

√

3 > 1.

√
(c) n = 4 noncommuting 5-edge (K4 \{e}) QBF breakthrough beating 6: Let (u, v) be any
√ +Z .
orthonormal pair in R3 , let Uk = u · σ (k) , Vk = v · σ (k) (k ∈ {0, 1}), and let U2 = U3 = X+Y
3
Define the commuting K2,2 magic-state lift and the anticommuting 5-th edge:
B2 :=


1
(U0 + U1 )U2 + (U0 − U1 )U3 ,
2

V01 := V0 V1 .

2 = I , {B , V } = 0, and B , V
Then B22 = V01
16
2 01
2 01 have disjoint Pauli supports. Hence for
2
2
every α, γ ∈ R with α + γ = 1, A4 (α, γ) := αV01 + γB2 is a degree-2 Quantum Boolean
Function (A24 = I16 ) whose optimal ℓ4/3 -norm strictly beats the commuting magic-state ceiling
√
6 ≈ 2.44948974:

5


• At canonical axes u = √13 (1, 1, 1)⊤ , v = √16 (1, 1, −2)⊤ :
(2 + 24/3 )6
36 +
1296

max ∥Ab4 (α, γ)∥ℓ4/3 =

α2 +γ 2 =1

!1/4

≈ 2.55445283 >

√

6

5 12
(already exceeded by the explicit rational witness (α, γ) = ( 13
, 13 )).

• Under optimal SO(3) rotation of the orthonormal pair (u, v) on qubits {0, 1}:
BH=2
M2 (n = 4; Herm) ≥

max

∥u∥2 =∥v∥2 =1
u⊥v

12∥u∥4ℓ4/3 + ∥v∥8ℓ4/3

1/4

≈ 2.56408035 >

√

6.

Theorem 1.4 (ℓ2d -Pythagorean Composition Law, Universal d ≥ 2 Separation, PSD Lifting, and
p = ∞ Non-Interpolability). For every homogeneous degree d ≥ 1 on M2 (C)⊗n with exponent
2d
rd = d+1
:
(a) Exact ℓ2d -Pythagorean composition law: If Q1 , . . . , Qm ∈ M2 (C)⊗n are pairwise anticommuting degree-d Quantum Boolean Functions (Q∗r = Qr , Q2r = I, {Qr , Qs } = 0 for
r ̸= s) with pairwise disjoint Pauli supports, then for every unit vector c ∈ Rm (∥c∥2 = 1),
P
2
Q(c) = m
r=1 cr Qr satisfies Q(c) = I and
d
max ∥Q(c)∥

ℓrd =

∥c∥2 =1

m
X
r=1

b r ∥d
with unique positive maximizer c∗r = ∥Q
ℓr

!1

2d

b r ∥2d
∥Q

ℓrd

,

. P


m
b 2d 1/2 .
s=1 ∥Qs ∥ℓrd

d

(b) Universal strict noncommutative separation for all d ≥ 2: For every d ≥ 2, setting
√k +Zk ) yields
Bd = B2 ⊗ U4 ⊗ · · · ⊗ Ud+1 and Vd = V01 ⊗ U4 ⊗ · · · ⊗ Ud+1 (Uk = Xk +Y
3
anticommuting degree-d QBFs with disjoint Pauli supports satisfying
bd ∥2d + ∥Vbd ∥2d
∥Ab∗d+2 ∥ℓrd = ∥B
ℓr
ℓr
d

d

1

2d

bd ∥ℓ =
> ∥B
rd

√

bd,cl ∥ℓ
3 ∥B
rd

strictly for every d ≥ 2. More generally, any commuting degree-d magic-state lifting B whose
underlying classical QBF depends linearly on a qubit pair {0, 1} (meaning B = U0 R0 + U1 R1
with R0 , R1 supported off {0, 1} and {U0 , V0 } = {U1 , V1 } = 0) admits a disjoint anticommuting
partner V∗ = V0 V1 Uw3 · · · Uwd (for any d − 2 distinct indices w3 , . . . , wd ∈
/ {0, 1}) strictly
beating its commuting lifting norm.
(c) Exact homogeneous-to-inhomogeneous PSD lifting law: For every d ≥ 1,
BH≤d
M2 (PSD) ≥

rd r1d
1
1 + BH=d
(Herm)
,
M2
2

√

which is exact at d = 1 ( 1+2 3 ) and yields BH≤2
M2 (PSD) > 1.494 at d = 2.
(d) Discontinuous p = ∞ non-interpolability, sharp n = d = 1 law, and flat-QBF
support bound: For every degree d ≥ 1, every finite Schatten exponent p ∈ [2, ∞), and
b ℓ ≤ Cp,d ∥A∥
every target exponent r ∈ [1, 2), no dimension-free inequality ∥A∥
Lp (τ ) holds on
r
⊗n
p
1/p
homogeneous degree-d observables Hd ⊂ M2 (C) (where ∥A∥Lp (τ ) := (tr |A| ) ); specifically,

Pm
the commuting degree-d family Am :=
j=1 Zj ⊗ Zm+1 ⊗ · · · ⊗ Zm+d−1 (n = m + d − 1)
obeys
1
1
∥Abm ∥ℓr
m r − 2 m→∞
≥√
−−−−→ ∞,
∥Am ∥Lp (τ )
p−1

6


Table 1: Exact sharp constants and certified bounds established in Theorems 1.1–1.4 (record
ARR-2026-7H5KBGJAM59AC8ET).
Setting

Class / Basis

d = 1, K = 2, all n
d = 1, K = 2, all n

PSD (Pauli)
Herm (Pauli)

d = 1, K = 2, finite n
d = 1, K = 2, n → ∞

M (Pauli)
M (Pauli)

d = 1, K = 3, all n
d = 1, K = 3, n = 1
d = 1, K = 3, n = 1
d = 1, K = 3, n ≥ 2
d = 1, K = 3, all n
d = 1, K = 3, n = 1

PSD (HW)
Herm=1 (HW)
Herm=1 (GM)
Herm=1 (HW)
Herm≤1 (HW)
M =1 (HW)

d = 2, K = 2, n = 2
d = 2, K = 2, n = 3
d = 2, K = 2, n = 4
d = 2, K = 2, all n
d ≥ 2, K = 2, n = d + 2

Herm & M
Herm (QBF)
Herm (QBF)
PSD
Herm (QBF)

Exact Constant / Bound
√
(1 + 3)/2 ≈ 1.366025
√
3 ≈ 1.732051
√
π
3 n sin( 2n
)
√
π 3/2 ≈ 2.720699

Status & Extremizer

2
√
4/ 3 ≈ 2.309401
√
< 4/ 3 (num. ≈ 2.290864)
8/3 ≈ 2.666667
3
√
2 2 ≈ 2.828427
√
3 ≈ 1.732051
√
≥ 2.250624 > 3
√
≥ 2.554453 / 2.564080 > 6
> 1.494
bd ∥ℓr (strict ∀d ≥ 2)
> ∥B
d

Exact (Hesse SIC-POVM PSIC )
Exact (ϕ = (0, 0, 4, 5) π6 )
Strict separation (det obstruction)
Exact ∀n ≥ 2 (Antipodal SIC pair)
Exact ∀n ≥ 1 (2PSIC − I3 )
Exact (Traceless unitary in Q(ζ12 ))

Exact (P∗ = 21 (I + U ))
√ +Z )
Exact (U = X+Y
3
Exact ∀n ≥ 1 (Phase wheel An )
Exact (Asymptotic phase wheel)

Exact (Zero complex jump)
1-param QBF (A23 = I8 )
5-edge K4 \ {e} QBF (A24 = I16 )
PSD lifting from A4
ℓ2d -Pythagorean tower

√
and at p = 4 has exact norm ∥Am ∥L4 (τ ) = (3m2 − 2m)1/4 (already exceeding (π 3/2)1/2 at
d = 1, r = 43 , m = 22). Consequently, the degree-d projection Πd : M2 (C)⊗n → Hd necessarily
satisfies ∥Πd ∥L∞ →L∞ → ∞ as n → ∞. By contrast, at fixed n = d = 1 on Hermitian
b ℓ ≤ 3 r1 − 12 ∥A∥
observables, ∥A∥
Lp (τ ) holds sharply for all p ∈ [2, ∞] and r ∈ [1, 2]. Finally, any
r
flat degree-d Quantum Boolean Function with N nonzero Pauli coefficients of equal modulus
2d
N −1/2 obeys N ≤ BH=d
; combined with Volberg–Zhang’s bound BH=2
M2 (Herm)
M2 (Herm) ≤
√
√
=2
BHM2 (M ) ≤ 3 2 [14], every flat degree-2 QBF has at most N ≤ (3 2)4 = 324 Pauli terms.

2

Proof of Theorem 1.1: Degree-1 Qubit Trichotomy and PhaseWheel Law

2.1

Proof of Parts (a) and (b): Exact PSD and Hermitian Constants

Write any degree-≤ 1 Hermitian n-qubit observable as A = c0 I + nj=1 (vj · σ (j) ) with c0 ∈ R and
vj ∈ R3 . Because the local terms vj ·σ (j) act on distinct tensor factors with spectra {−∥vj ∥2 , +∥vj ∥2 },
the spectrum of A is


P

spec(A) =




Setting S :=

c0 +

n
X

εj ∥vj ∥2 : ε ∈ {−1, +1}n



.



j=1

j=1 ∥vj ∥2 ≥ 0, we have λmin (A) = c0 − S, λmax (A) = c0 + S, and ∥A∥op = |c0 | + S.

Pn

Hermitian case (b). By Cauchy–Schwarz on each R3 vector (∥vj ∥1 ≤
t17_qubit_l1_l2_cs),
b ℓ = |c0 | +
∥A∥
1

n
X

∥vj ∥1 ≤ |c0 | +

√

3S ≤

√

3(|c0 | + S) =

√

√

3∥vj ∥2 , Lean 4

3 ∥A∥op .

j=1

b ∥ℓ =
√ +Z with ∥U ∥op = 1 and ∥U
Setting n = 1, c0 = 0, v1 = √13 (1, 1, 1)⊤ gives U = X+Y
1
3
proving sharpness in both homogeneous and inhomogeneous classes for all n ≥ 1.

7

√

3,


PSD case (a). Normalize ∥A∥op = 1. Since A ⪰ 0, λmin (A) = c0 − S ≥ 0 and λmax (A) =
c0 + S = 1, whence S ≤ c0 , S ≤ 1 − c0 , and 2S ≤ 1. By Cauchy–Schwarz and the exact algebraic
identity (Lean 4 t30_deg1_psd_domination)
√
√
√
(1 + 3) − (2c0 + 2 3 S) = ( 3 − 1)(1 − 2S) + 2(1 − c0 − S) ≥ 0,
√
√
b ℓ ≤ c0 + 3 S ≤ 1+ 3 . Equality holds at P∗ = 1 (I2 + U ) ⪰ 0 (P 2 = P∗ , ∥P∗ ∥op = 1,
we deduce ∥A∥
∗
1
2
2
√

∥Pb∗ ∥ℓ1 = 1+2 3 ).

2.2

Proof of Part (c): Exact Finite-n Complex Phase-Wheel Law

Lemma 2.1 (Exact n-Line Zonotope Support Inequality). For every integer n ≥ 1, nonnegative
weights a1 , . . . , an ≥ 0, and angles ϕ1 , . . . , ϕn ∈ [0, π),
M := max

θ∈[0,π)

n
X

aj | cos(θ − ϕj )| ≥

j=1

n
X
1

aj .
π
n sin 2n
j=1

(2)

Equality holds when all aj are equal and ϕj are uniformly spaced by π/n.
Proof. For n = 1, M = a1 = a1 /(1 · sin( π2 )). Assume n ≥ 2. If all aj = 0 (m = 0), both sides
of (2) vanish trivially. Otherwise, merging terms with identical angle ϕj (mod π) and discarding
zero weights replaces n by m ∈ {1, . . . , n} distinct angles; since x 7→ sinx x is strictly decreasing
π
π
on (0, π2 ], m sin( P
2m ) ≤ n sin( 2n ), so it suffices to prove (2) for m ≥ 2 distinct angles (if m = 1,
a

j
M = aj ≥ n sin(π/(2n))
immediately).
Pm
Let h(θ) := j=1 aj | cos(θ − ϕj )| (π-periodic and continuous). Its points of non-differentiability
in R/πZ are the m distinct roots θk ≡ ϕk + π2 (mod π) sorted cyclically as θ1 < θ2 < · · · < θm <
P
θm+1 := θ1 + π, with arc lengths αk := θk+1 − θk ∈ (0, π) summing to m
k=1 αk = π. On each
closed arc [θk , θk+1 ], every sign sgn(cos(θ − ϕj )) is constant, so h(θ) = Ak cos(θ − γk ) ≥ 0 for some
amplitude Ak ≥ 0 and phase γk ∈ R.
We claim that on every arc [θk , θk+1 ],

P

Z θk+1
θk

h(θ) dθ ≤ 2M sin


αk
2


(3)

.

θ +θ

Denote θ̄k = k 2 k+1 . Shifting γk by an integer multiple of 2π so |γk − θ̄k | ≤ π, nonnegativity of h
on [θk , θk+1 ] forces γk ∈ [θk+1 − π2 , θk + π2 ].
• Case 1: γk ∈ [θk , θk+1 ]. Then M ≥ h(γk ) = Ak , and direct integration yields
Z θk+1
θk

Ak cos(θ − γk ) dθ = 2Ak sin


αk
2


cos(γk − θ̄k ) ≤ 2M sin


αk
2


.

• Case 2: γk ∈
/ [θk , θk+1 ]. By reflection symmetry θ 7→ θk + θk+1 − θ, assume γk < θk . Put
δ := θk − γk ∈ (0, π2 ); since h(θk+1 ) = Ak cos(δ + αk ) ≥ 0, we have δ + αk ≤ π2 and
M ≥ h(θk ) = Ak cos δ. Hence
Z θk+1
θk

Ak cos(θ − γk ) dθ = Ak sin(δ + αk ) − sin δ


= Ak cos δ sin αk − (1 − cos αk ) tan δ
 
 
 
αk
αk
αk
≤ M sin αk = 2M sin
cos
≤ 2M sin
.
2
2
2


8


Summing (3) over k = 1, . . . , m, using 0π | cos(θ − ϕj )| dθ = 2, and applying Jensen’s inequality to
the concave function t 7→ sin(t/2) on [0, π] gives
R

2

m
X
j=1

aj =

Z π
0

h(θ) dθ =

m Z θk+1
X

h(θ) dθ

k=1 θk
m
X

αk
≤ 2M
sin
2
k=1


π
≤ 2M · m sin
2m


π
≤ 2M · n sin
,
2n


establishing (2). For equal weights aj = 1 and ϕj = πj
n , the midpoints between consecutive roots
π(2k+1)
π
πk
θk ≡ n + 2 (mod π) occur at θ = 2n for even n and at θ = πk
n for odd n; in both parities,
Pn−1
π(2j+1) 
1
direct evaluation gives M = j=0 sin
= sin(π/(2n)) , matching (2) identically.
2n
Proof of Theorem 1.1(c). Let A = nj=1 (vj · σ (j) ) with vj ∈ C3 .
Case n = 1: Direct Pauli multiplication yields (v · σ)∗ (v · σ) = ∥v∥22 I2 + i(v̄ × v) · σ. Since
i(v̄ × v) ∈ R3 , the eigenvalues of (v · σ)∗ (v · σ) are ∥v∥22 ± ∥v̄ × v∥2 , so
P

∥v · σ∥2op = ∥v∥22 + ∥v̄ × v∥2 ≥ ∥v∥22
(verified via Lagrange’s cross-product√identity in
and
√ Lean 4 t18_lagrange_cross_identity
√
√
π
b
certificate C15). Thus ∥A∥ℓ1 = ∥v∥1 ≤ 3∥v∥2 ≤ 3∥A∥op , matching 3 · 1 · sin( 2 ) = 3.
Case n ≥ 2: For every θ ∈ [0, π), the Hermitian part Re(eiθ A) = 12 (eiθ A + e−iθ A∗ ) satisfies
P
∥ Re(eiθ A)∥op ≤ ∥A∥op and acts as nj=1 (Re(eiθ vj ) · σ (j) ) on disjoint qubits. Hence
∥A∥op ≥ max

n
X

θ∈[0,π)

∥ Re(eiθ vj )∥2 .

j=1

Set rj := ∥vj ∥2 . Writing the complex dot product vj · vj :=
(since |vj · vj | ≤ ∥vj ∥22 ) and ϕj ∈ [0, π), we expand
∥ Re(eiθ vj )∥22 =

2
2 −2iϕj with ρ ∈ [0, 1]
j
a=1 vj,a = ρj rj e

P3

rj2
∗


1 iθ
e vj + e−iθ v̄j eiθ vj + e−iθ v̄j =
1 + ρj cos(2(θ − ϕj )) ,
4
2

so that
∥ Re(e vj )∥2 = rj
iθ

r

(1 − ρj ) ·

1
+ ρj cos2 (θ − ϕj ).
2

√
Since t 7→ t is concave on [0, ∞) (by Lean 4 t13_concavity_chord_identity), its chord from
ρ = 0 to ρ = 1 gives
1
∥ Re(eiθ vj )∥2 ≥ rj (1 − ρj ) √ + rj ρj | cos(θ − ϕj )|.
2
Put b :=

j=1 rj (1 − ρj ) ≥ 0 and aj := rj ρj ≥ 0, so b +

Pn

j=1 aj =

Pn

j=1 rj . By Lemma 2.1,

Pn

n
n
X
X
b
b
1
∥A∥op ≥ √ + max
aj | cos(θ − ϕj )| ≥ √ +
aj .
π
) j=1
2 θ∈[0,π) j=1
2 n sin( 2n
1
1
≥ n sin(π/(2n))
, we obtain
Because n ≥ 2 implies √12 = 2 sin(π/4)
n
n
b + nj=1 aj
j=1 ∥vj ∥2
j=1 ∥vj ∥1
√
∥A∥op ≥
=
≥
,
π
π
π
n sin( 2n )
n sin( 2n )
3 n sin( 2n
)

P

proving BH=1
M2 (n; M ) ≤

P

√
π
3 n sin( 2n
).
9

P


Figure 1: (a) Degree-1 qubit trichotomy and exact finite-n complex phase-wheel law BH=1
M2 (n; M ) =
√
π
3 n sin( 2n
) (Theorem 1.1). (b) Universal all-K qudit PSD parity ceiling showing exact Hesse
√
SIC-POVM saturation
at K = 3 (= 2.0), exact K = 3 Heisenberg–Weyl n = 1 Hermitian (4/ 3)
√
and complex (2 2) constants, and strict Gell-Mann separation (Theorem 1.2).
Exact attainment: The normal phase wheel An = nj=1 eiπj/n U (j) commutes across qubits
P
P
and has eigenvalues nj=1 εj eiπj/n (ε ∈ {±1}n ). Thus ∥An ∥op = maxθ∈[0,π) nj=1 | cos(θ − πj
n )| =
√
1
bn ∥ℓ = n 3, yielding exact equality for every n ≥ 1.
,
while
∥
A
1
sin(π/(2n))
P

Inhomogeneous extension: For A = c0 I + nj=1 (vj · σ (j) ) with c0 = |c0 |e−iϕ0 ∈ C, applying
P
Lemma 2.1 to ∥ Re(eiθ A)∥op = |c0 | | cos(θ − ϕ0 )| + nj=1 ∥ Re(eiθ vj )∥2 gives
P





n
|c0 | + nj=1 ∥vj ∥2
2
2
1 X
b ℓ ,
√
∥A∥op ≥
∥vj ∥1  ≥ √ ∥A∥
≥
|c
|
+
0
1
π
(n + 1) sin( 2(n+1) )
π
3 j=1
π 3

P

√

π 3
whence BH≤1
M2 (M ) = 2 .

3

Proof of Theorem 1.2: Qudit Parity Laws, SIC-POVM Saturation, and Basis Separation

3.1

Proof of Part (a): Universal Parity-Governed Ceilings for All K ≥ 2 and
All n ≥ 1

Lemma 3.1 (Single-Qudit Spectral PSD Ceiling). Let K ≥ 2, let B = {IK , B1 , . . . , BK 2 −1 } be any
trace-orthonormal basis of MK (C), and let A ∈ MK (C) satisfy 0 ⪯ A ⪯ IK . Then

max
b
∥A∥
:=
ℓ1 (B) ≤ ΦK


K +1


,


2√

1
+
K2 − 1


,
2

K odd,
K even.

b
Proof. Let e = (e1 , . . . , eK ) ∈ [0, 1]K be the eigenvalues of A, with mean ē = K1 K
i=1 ei = A(0) and
1 PK
2
spectral variance Var(e) = K i=1 (ei − ē) . By Parseval’s identity in B and Cauchy–Schwarz over
the K 2 − 1 traceless basis elements,
P

b
∥A∥

ℓ1 (B) = ē +

2 −1
KX

b
|A(r)|
≤ ē +

r=1

10

p

q

K 2 − 1 Var(e) =: ΨK (e).


Because e 7→ Var(e) = K −1/2 ∥e − ē1∥2 is a seminorm on RK , ΨK (e) is convex and continuous on
the compact cube [0, 1]K . By Bauer’s maximum principle [1], ΨK attains its global maximum at
an extreme point e ∈ {0, 1}K , i.e., a projection of integer rank r ∈ {0, 1, . . . , K}, where ē = Kr and
Var(e) = r(K−r)
. Thus
K2
p

max ΨK (e) =

e∈[0,1]K

max

r∈{0,...,K}

ΦK (r),

ΦK (r) :=

r+

(K 2 − 1) r(K − r)
.
K

p

• Odd K = 2m + 1: At r = m + 1 = K+1
2 , the discriminant is an exact perfect square (Lean 4
t15_odd_K_psd_exact_square, t16_odd_K_psd_peak_value):
2

((2m + 1)2 − 1)(m + 1)m = 4m(m + 1) · m(m + 1) = 2m(m + 1) ,
giving Φ2m+1 (m + 1) = (m+1)+2m(m+1)
= m + 1 = K+1
2m+1
2 . For any real x ∈ [0, 1],
2

K · K+1
2 − Kx

K +1
2


− (K 2 − 1)K 2 x(1 − x) = K 2 Kx −

2

≥ 0,

confirming ΦK (m + 1) = K+1
is the unique global maximum.
2
1
1
m
• Even K = 2m: The continuous maximizer
x∗ = K+1
2K = 2 + 2K lies strictly between K and
p
m+1
(K 2 − 1)x(1 − x) on [0, 1], the integer maximum
K , so by strict concavity of x 7→ x +
occurs at r ∈ {m, m + 1}. For any d = r − m ∈ {1, . . . , m},

K ΦK (m) − ΦK (m + d) =


p

K2 − 1 m −

p

m2 − d2 − d > 0 ⇐⇒ K 2 d2 > K 2 − 1,


which holds for every d ≥ 1 (Lean 4 t14_even_K_psd_parity_core, certificate
C07). Hence
√
1+ K 2 −1
r = m = K/2 is the unique integer maximizer, with value ΦK (K/2) =
.
2
(j)

Proof of Theorem 1.2(a). 1. All-n PSD bound: Write A = c0 I + nj=1 Hj ⪰ 0 with each
Hj ∈ MK (C) Hermitian traceless and ∥A∥op = 1. Let Mj := λmax (Hj ) ≥ 0, mj := −λmin (Hj ) ≥ 0,
P
P
(j)
M := nj=1 Mj , m := nj=1 mj . Since the Hj act on disjoint sites,
P

0 ≤ λmin (A) = c0 − m,

1 = λmax (A) = c0 + M,

For every site j with Mj + mj > 0, the shifted matrix Aej :=

Hj +mj IK
Mj +mj

M + m ≤ 1.
satisfies 0 ⪯ Aej ⪯ IK and

m

j
Aej (0) = Mj +m
. Applying Lemma 3.1 to Aej gives
j

b

2

KX
−1
1
mj
be
max
b j (r)| = ∥A
+
|H
j ∥ℓ1 (B) ≤ ΦK ,
Mj + mj
Mj + mj r=1
2

−1 b
max
so K
r=1 |Hj (r)| ≤ ΦK (Mj + mj ) − mj (trivially valid also when Hj = 0). Summing over
j = 1, . . . , n and adding c0 = 1 − M :

P

max
max
max
max
b
∥A∥
ℓ1 (B) ≤ c0 +ΦK (M +m)−m = 1−(M +m) +ΦK (M +m) = 1+(ΦK −1)(M +m) ≤ ΦK ,


using M + m ≤ 1 and Φmax
> 1.
K
2. All-n inhomogeneous Hermitian bound: Let A = A∗ have degree ≤ 1 and ∥A∥op = 1.
b
Replacing A by −A if necessary, assume A(0)
≥ 0. Then P := I+A
satisfies 0 ⪯ P ⪯ I with
2
b
Pb (0) = 1+A(0)
≥ 12 and Pb (s) = 12 A(s)
for all s ̸= 0. Applying the all-n PSD bound just proved to
2
P gives
b

(
b
b
∥A∥
ℓ1 (B) = 2P (0) − 1 + 2


X

|Pb (s)| = 2∥Pb ∥ℓ1 (B) − 1 ≤ 2Φmax
K −1=

s̸=0

11

K,
√
K 2 − 1,

K odd,
K even.


3. Single-qudit (n = 1) homogeneous Hermitian bound: Let H = H ∗ ∈ MK (C)
have Tr(H) = 0 and ∥H∥op = 1, with eigenvalues λ1 , . . . , λK ∈ [−1, 1] summing to 0. Because
P
K : P λ = 0}, its maximum
2
λ 7→ K
i=1 λi is convex on the compact polytope {λ ∈ [−1, 1]
i i
occurs at an extreme point, which can have at most one coordinate strictly in (−1, 1). Hence
at most K coordinates (for even K) or K − 1 coordinates (for odd K, forcing the remaining
coordinate to be 0) can equal ±1, giving tr(H 2 ) ≤ 1 (even K) and tr(H 2 ) ≤ K−1
K (odd K; Lean 4
t21_qutrit_traceless_variance_ceiling for K = 3). Cauchy–Schwarz over the K 2 −1 traceless
elements yields
b
∥H∥
ℓ1 (B) ≤

q

(K 2 − 1) tr(H 2 ) ≤

s

2

 (K − 1)(K − 1)

K

√

 K 2 − 1,

,

K odd,
K even.
(j)

4. Multi-qudit (n ≥ 2) homogeneous Hermitian bound: Write A = nj=1 Hj with
P
P
each Hj traceless Hermitian and ∥A∥op = max(M, m) = 1, where M = nj=1 Mj , m = nj=1 mj
P

H +m I

j
j K
as above. For each site j with Mj + mj > 0, the shifted operator Aej = M
has spectrum in
j +mj
[0, 1], so by Bauer’s maximum principle [1] applied to the convex variance functional Var(e) on
[0, 1]K (refining Bhatia–Davis [3], Lean 4 t29_bhatia_davis_two_point),



K2 − 1


,

tr(Hj2 )
r(K − r)
4K 2
= Var(Aej ) ≤
max
=
2
2
1

(Mj + mj )
K
r∈{1,...,K−1}

 ,
4

K odd,
K even.

By Cauchy–Schwarz on each site j,
bj ∥
∥H
ℓ1 (B) ≤

p

K2 − 1

q

tr(Hj2 ) ≤


2

K − 1,

Mj + mj
K odd,
· √K

2
 K 2 − 1, K even.

Summing over j = 1, . . . , n and using M + m ≤ 2 max(M, m) = 2∥A∥op yields the exact multi-qudit
√
2
ceiling K K−1 (odd K) and K 2 − 1 (even K).

3.2

Proof of Part (b): Exact Qutrit (K = 3) Heisenberg–Weyl Saturation

Let ω = e2πi/3 , X3 |j⟩ = |j − 1 mod 3⟩, Z3 |j⟩ = ω j |j⟩, and Wa,b = X3a Z3b for (a, b) ∈ Z23 . All matrix
identities below are verified exactly inside Q(ζ24 ) in certificates C03–C05.
1. PSD (= 2) and inhomogeneous Hermitian (= 3): Take the Hesse/Zauner SIC-POVM fiducial
state |ψ⟩ = √12 (0, 1, −1)⊤ ∈ C3 [15, 10] and its complementary rank-2 projector
1 0

PSIC = I3 − |ψ⟩⟨ψ| = 0 12
0 12


0



1
2 .
1
2

1
Direct evaluation over Q(ω) gives PbSIC (0, 0) = 23 and |PbSIC (a, b)|2 = 36
for all 8 nonzero
2
2
b
(a, b) ∈ Z3 \ {(0, 0)} (certificate C03), whence ∥PSIC ∥ℓ1 (HW) = 3 + 8 · 61 = 2 (Lean 4
t06_qutrit_hesse_sic_exact_2). Likewise, Ain := 2PSIC − I3 satisfies A2in = I3 (∥Ain ∥op =
1), Abin (0, 0) = 13 , and |Abin (a, b)| = 13 for all 8 nonzero (a, b), giving ∥Abin ∥ℓ1 (HW) = 13 + 8 · 13 = 3.
√
P
2. Homogeneous Hermitian n = 1 (= 4/ 3): For HHW = √112 4r=1 (eiϕr War ,br + e−iϕr Wa∗r ,br )
with pairs (0, 1), (1, 0), (1, 1), (1, 2) and ϕ = (0, 0, 4, 5) π6 , exact cyclotomic matrix arithmetic
∗
2 ) = 2, and
over Q(ζ24 ) (certificate C04) verifies HHW
= HHW , Tr(HHW ) = 0, Tr(HHW
3
b
HHW = HHW . Thus spec(HHW ) = {−1, 0, +1}, ∥HHW ∥op = 1, and |HHW (a, b)| = √112 for all
8
4
b HW ∥
8 nonzero (a, b), yielding ∥H
ℓ1 (HW) = √12 = √3 .

12


3. Finite-n Hermitian jump (= 8/3 for all n ≥ 2): Set HSIC := 32 PSIC − I3 , which is traceless
b SIC (a, b)| = 1 for all 8 nonzero (a, b), so ∥H
b SIC ∥
with spectrum { 12 , 21 , −1} and |H
ℓ1 (HW) = 2.
4
On n = 2 qutrits, the antipodal pair A2q := HSIC ⊗ I3 − I3 ⊗ HSIC is traceless Hermitian
with spectrum {− 32 , 0, + 32 } (verified via the exact minimal polynomial A2q (A22q − 94 I9 ) = 0 in
4
certificate C03), so ∥A2q ∥op = 32 while ∥Ab2q ∥ℓ1 (HW) = 2 + 2 = 4, achieving 3/2
= 83 identically
⊗(n−2)

(and embedded into any n ≥ 2 by tensoring with I3
).
√
∗
4. Complex n = 1 (= 2 2): For any traceless A ∈ M3 (C) with ∥A∥
√ op =√1, tr(A A) ≤ 1, so
b
Cauchy–Schwarz over the 8 nonzero (a, b) gives ∥A∥
8 = 2 2. Conversely, for
ℓ1 (HW) ≤
k

UHW = √18 (a,b)̸=(0,0) ζ12a,b Wa,b with exponents (0, 0, 4, 5, −3, −4, 1, −3), exact arithmetic
∗ U
over Q(ζ24 ) (certificate C05) confirms Tr(UHW ) = 0, UHW
3 (∥UHW ∥op = 1), and
HW = I√
1
2
b
b
|UHW (a, b)| = 8 for all 8 nonzero (a, b), attaining ∥UHW ∥ℓ1 (HW) = 2 2.
P

3.3

Proof of Part (c): Strict Gell-Mann vs. Heisenberg–Weyl Basis Separation

Proof of Theorem 1.2(c). Let BGM = {T1 , . . . , T8 } be the trace-orthonormal Hermitian Gell-Mann
basis of traceless matrices in M3 (C) (satisfying tr(Tr Ts ) = δrs ): the six
p off-diagonalpgenerators
T1 , T2 (pair (1, 2)), T4 , T5 (pair (1, 3)),pT6 , T7 (pair (2, 3)) have entries ± 3/2 and ±i 3/2, while
the two diagonal generators are T3 = 3/2 diag(1, −1, 0) and T8 = √12 diag(1, 1, −2).

By compactness of the unit sphere in Herm0 (M3 (C)), BH=1
M3 (n = 1; Herm; GM) is attained by
P
some traceless Hermitian matrix H = 8r=1 cr Tr with ∥H∥op = 1. Suppose for contradiction that
4
b
∥H∥
ℓ1 (GM) = √3 . Tracing the equality conditions in the Cauchy–Schwarz and variance inequalities
of Part (a):
q P

1. Equality in 8r=1 |cr | ≤ 8 8r=1 c2r forces flat coordinate magnitudes |cr | = √112 for all
r
r = 1, . . . , 8, so cr = √ε12
with εr ∈ {±1}.
P

2. Equality in tr(H 2 ) = 23 with ∥H∥op = 1 and Tr(H) = 0 forces spec(H) = {−1, 0, +1}, hence
det H = 0.
8
We compute det H explicitly for every ε ∈ {±1}8 . The diagonal entries are h11 = √ε38 + √ε24
,
8
8
h22 = − √ε38 + √ε24
, h33 = − √2ε24
, so by the exact identity (x + y)(−x + y)(−2y) = 2y(x2 − y 2 ) (Lean 4
t22_qutrit_gm_diag_product),

2ε8
h11 h22 h33 = √
24


1
1
−
8 24


=

ε8
√ .
12 6

−iε2
−iε5
−iε7
For the off-diagonal entries, h12 = ε1√
, h13 = ε4√
, h23 = ε6√
, each has |hij |2 = 14 . Using
8
8
8
h11 + h22 + h33 = 0, the cross-term vanishes identically:

1
h11 |h23 |2 + h22 |h13 |2 + h33 |h12 |2 = (h11 + h22 + h33 ) = 0.
4
Finally, h12 h23 h31 = 8−3/2 (ε1 − iε2 )(ε6 − iε7 )(ε4 + iε5 ), whose real part is 8−3/2 (ε1 ε6 ε4 + ε1 ε7 ε5 +
ε2 ε6 ε5 − ε2 ε7 ε4 ). By Lean 4 t23_qutrit_gm_offdiag_cube_sq, this sum of four ±1 terms with
4
1
product −1 has square identically equal to 4, so 2 Re(h12 h23 h31 ) = ± 8√
= ± 4√
. Expanding
8
2
2
2
2
det H = h11 h22 h33 + 2 Re(h12 h23 h31 ) − (h11 |h23 | + h22 |h13 | + h33 |h12 | ) gives
√
1
1
3 3−1
√ >0
| det H| ≥ √ − √ =
4 2 12 6
12 6
√
(since (3 3)2 = 27 > 1, Lean 4 t08_qutrit_gm_det_obstruction and exhaustive 256/256 verifi√4
cation in certificate C06), contradicting det H = 0. Therefore BH=1
M3 (n = 1; Herm; GM) < 3 .
13


Remark 3.2. High-precision numerical optimization (Nelder–Mead over 80 restarts) gives BH=1
M3 (n =
1; Herm; GM) ≈ 2.29086355, compared to √43 ≈ 2.30940108 in the Heisenberg–Weyl basis. Thus,
already at degree d = 1 on a single qutrit, the sharp NCBH constant depends strictly on the choice
of orthonormal operator basis from [13].

4

Proof of Theorem 1.3: Degree-2 Quantum Littlewood 4/3 Hierarchy

4.1

Proof of Part (a): Exact n = 2 Law and Vanishing of Complex Amplification

Proof of Theorem 1.3(a). Let A = 3a,b=1 Cab σa ⊗ σb ∈ M2 (C)⊗2 be an arbitrary complex degree-2
P
operator (C ∈ M3 (C)). By Parseval’s identity in the normalized trace tr(A∗ A) = 3a,b=1 |Cab |2 =
∥C∥2F and the elementary spectral inequality ∥A∥L2 (τ ) ≤ ∥A∥op , we have ∥C∥F ≤ ∥A∥op . Applying
Hölder’s inequality to the 9-entry vector C with exponents (p, q) = ( 32 , 3) gives
P

3
X



|Cab |4/3 ≤ 91/3 

a,b=1

3
X

2/3
4/3

|Cab |2 

= 91/3 ∥C∥F .

√

√

a,b=1

Raising both sides to the 3/4 power yields
b ℓ
∥A∥
≤ 91/4 ∥C∥F =
4/3

3 ∥C∥F ≤

3 ∥A∥op

(Lean 4 t12_n2_d2_parseval_const). Conversely, the Hermitian Quantum Boolean Function
√ +Z satisfies A2 = I4 (∥A2 ∥op = 1) and Cab = 1 for all 9 pairs
A2 = U ⊗ U with U = X+Y
2
3
3
√
2
−4/3
b
(a, b) ∈ {1, 2, 3} , attaining ∥A2 ∥ℓ4/3 = (9 · 3
)3/4 = 3 (certificate C08).
√
Remark 4.1 (Contrast with Degree 1). At√n = 2,
degree-1 observables experience a dramatic 2
√
complex amplification (BH=1
3 < 6 = BH=1
degree-2 observables
M2 (2; Herm) =
M2 (2; M )), whereas
√
=2
exhibit zero complex amplification (BHM2 (2; Herm) = BH=2
(2;
M
)
=
3).
The underlying
M2
geometric reason is that at n √
= d = 2, all 9 basis elements σa ⊗ σb live on a single edge, so the
Parseval–Hölder ceiling 91/4 = 3 is already saturated by a rank-1 Hermitian tensor product U ⊗ U .

4.2

Proof of Part (b): Exact 1-Parameter 3-Qubit Quantum Boolean Family

ea + b L
e b into
Proof of Theorem 1.3(b). For any (a, b, c) ∈ R3 , decompose A3 (a, b, c) = c Ce + a L
⊗3
three coefficient-free Hermitian degree-2 operators on M2 (C) :

Ce = (−XX + XY + XZ + ZX + ZY − ZZ)01 + (−XX − XY − XZ + ZX − ZY + ZZ)02 ,
e a = (−Y X − Y Z)01 + (−Y X + Y Z)02 + (−2XX + XZ + 2Y Y − ZX + 2ZZ)12 ,
L
e b = (Y Y )01 + (Y Y )02 + (XY + Y X − Y Z + ZY )12 ,
L
(i) (j)

where (Pr Ps )ij denotes σr σs . Define the explicit 9-term degree-2 residual operator
R := IXX + IXZ − IY Y − IZX − IZZ − Y IX + Y IZ − Y XI − Y ZI.
Direct Pauli multiplication (verified symbolically and in exact integer 8 × 8 matrix arithmetic in
certificate C09) yields the six exact algebraic identities
e L
e a } = {C,
e L
e b } = {L
ea, L
e b } = 0,
{C,

Ce 2 = 12I8 + 4R,

e 2 = 18I8 − 6R,
L
a

e 2 = 6I8 − 2R.
L
b

e 2 + b2 L
e 2 + ca{C,
e L
e a } + cb{C,
e L
e b } + ab{L
ea, L
e b } therefore gives
Expanding A3 (a, b, c)2 = c2 Ce 2 + a2 L
a
b
3
the exact symbolic formula valid for all (a, b, c) ∈ R :

A3 (a, b, c)2 = 6(3a2 + b2 + 2c2 ) I8 − 2(3a2 + b2 − 2c2 ) R
14


(cf. Lean 4 t10_q3_parseval_budget, t24_q3_qbf_parseval). Consequently, A3 (a, b, c)2 = I8
1
holds identically along the entire ellipse 3a2 + b2 = 2c2 = 12
, i.e., for c = √124 and every (a, b) ∈ R2

1
satisfying 3a2 + b2 = 12
.
2
Since A3 (a, b) = I8 implies ∥A3 (a, b)∥op = 1, counting multiplicities in B (01) , B (02) , B (12) (12
entries of ±c, 6 of ±a, 3 of ±2a, and 6 of ±b) yields
4/3

∥Ab3 (a, b)∥ℓ4/3 = 12c4/3 + 3(2 + 24/3 )|a|4/3 + 6|b|4/3 .
1
Substituting x = 3a2 ≥ 0, y = b2 ≥ 0 (x+y = 12
) turns the (a, b) term into 31/3 (2+24/3 )x2/3 +6y 2/3 .
1
is
By Hölder’s inequality with conjugate exponents ( 23 , 3), its exact maximum over x + y = 12


1
12

2/3 

3

31/3 (2 + 24/3 )

+ 63

1/3

= 12−2/3 3(2 + 24/3 )3 + 216

1/3

,

attained uniquely at y/x = b2 /(3a2 ) = 72/(2 + 24/3 )3 , i.e., b2 /a2 = 216/(2 + 24/3 )3 . Adding
12 · 24−2/3 and√raising to the 3/4 power yields ≈ 2.25062394 (certified inside (2.2506239, 2.2506240)
strictly above 3 by exact integer roots in certificate C09).

4.3

Proof of Part (c): n = 4 Noncommuting 5-Edge (K4 \ {e}) Breakthrough

Proof of Theorem 1.3(c). Let (u, v) be any orthonormal pair in R3 and put Uk = u·σ (k) , Vk = v·σ (k)
√ +Z . By Pauli algebra, U 2 = V 2 = I and {Uk , Vk } = 0 for
for k ∈ {0, 1}, and U2 = U3 = X+Y
k
k
3
k ∈ {0, 1}.
2 = V 2 V 2 = I . Since U , U , U , U pairwise commute
1. Involution of B2 and V01 : Clearly V01
16
0
1
2
3
0 1
and square to I, we have (U0 ± U1 )2 = 2I ± 2U0 U1 and (U0 + U1 )(U0 − U1 ) = 0 (Lean 4
t25_b2_hadamard_involution), whence

B22 =


1
(2I + 2U0 U1 )I + (2I − 2U0 U1 )I + 0 = I16 .
4

2. Exact anticommutation: For each term U0 U2 , U0 U3 , U1 U2 , U1 U3 in B2 , V01 = V0 V1 anticommutes on exactly one qubit (either qubit 0 or qubit 1) and commutes on all other qubits!
Therefore {B2 , V01 } = 0 identically (verified in exact 16 × 16 matrices over Q(ζ24 ) in certificate
C10).
3. Disjoint Pauli supports: B2 is supported on the four edges {(0, 2), (1, 2), (0, 3), (1, 3)} of K2,2 ,
whereas V01 is supported solely on the fifth edge {(0, 1)}. Hence their Pauli supports are
disjoint.
Therefore A4 (α, γ) = αV01 +γB2 satisfies A24 = (α2 +γ 2 )I16 = I16 for every α2 +γ 2 = 1. Computing
the component ℓ4/3 norms:
b2 ∥4/3 = 4 ·
∥B
ℓ4/3

 4/3
1

2

4/3

4/3

∥u∥ℓ4/3 · 31/3 = 22/3 · 31/3 ∥u∥ℓ4/3 ,

4/3

4/3 2

∥Vb01 ∥ℓ4/3 = ∥v∥ℓ4/3 ,

4
8
b2 ∥4
b 4
so ∥B
ℓ4/3 = 12∥u∥ℓ4/3 and ∥V01 ∥ℓ4/3 = ∥v∥ℓ4/3 . Applying the ℓ4 -Pythagorean composition law
(Theorem 1.4(a) below, proved independently via Hölder’s inequality) yields

max ∥Ab4 (α, γ)∥ℓ4/3 = 12∥u∥4ℓ4/3 + ∥v∥8ℓ4/3

α2 +γ 2 =1

1/4

.

At the canonical orthogonal pair u0 = √13 (1, 1, 1)⊤ , v0 = √16 (1, 1, −2)⊤ (Lean 4 t26_canonical_
√
bloch_ortho), ∥u0 ∥4ℓ4/3 = 3 so 12∥u0 ∥4ℓ4/3 = 36 = ( 6)4 , while ∥v0 ∥8ℓ4/3 = (2 + 24/3 )6 /1296 > 6.578,
√
yielding ≈ 2.55445283 > 6 (certified strictly > 2.55445 and already exceeded by the rational QBF
5 12
(α, γ) = ( 13
, 13 ) in certificate C10). Rotating (u0 , v0 ) in its own plane sacrifices a second-order
√
amount of ∥u∥4ℓ4/3 for a larger first-order gain in ∥v∥8ℓ4/3 , reaching ≈ 2.56408035 > 6.

15


Figure
2: (a) Degree-2 quantum Littlewood
4/3 hierarchy from classical n = 2, 3 (1.000) and K2,2
√
√
( 2) to the exact √
n = 2 qubit law ( 3), the 3-qubit 1-parameter QBF (2.251), the commuting
magic-state limit ( 6), and our noncommuting 5-edge K4 \ {e} QBF (2.554 canonical, 2.564 with
SO(3) tilt). (b) Exact anticommuting mixing profile of A4 (θ) = sin θ V01 + cos θ B2 (A4 (θ)2 = I16 ).

5

Proof of Theorem 1.4: ℓ2d -Pythagorean Tower, PSD Lifting, and
p = ∞ Discontinuity

5.1

Proof of Part (a): Exact ℓ2d -Pythagorean Composition Law

Proof of Theorem 1.4(a). Since Q∗r = Qr , Q2r = I, and {Qr , Qs } = 0 for r ̸= s, for any c ∈ Rm
with ∥c∥2 = 1,
!
Q(c)2 =

m
X

c2r Q2r +

r=1

m
X

cr cs {Qr , Qs } =

X

c2r I = I,

r=1

1≤r<s≤m

so ∥Q(c)∥op = 1. Because the Qr have pairwise disjoint Pauli supports, writing xr := c2r ≥ 0
P
2d
b
( m
r=1 xr = 1) and Nr := ∥Qr ∥ℓrd > 0 with rd = d+1 gives
[ rd =
∥Q(c)∥
ℓr
d

m
X

b r ∥rd =
|cr |rd ∥Q
ℓr
d

r=1

m
X

d

2d

xrd+1 Nrd+1 .

r=1

1
1
Apply Hölder’s inequality with conjugate exponents p = d+1
d and q = d + 1 ( p + q = 1, verified in
C11, with the d = 2 case proved as an exact polynomial identity in Lean 4 t27_l4_pythagorean_
holder_identity and t28_l4_pythagorean_holder_nonneg):
m
X
r=1

d
d+1

xr

2d
d+1

Nr

≤

m
X
r=1

! d

d+1

xr

m
X

2d
d+1

Nr

d+1

! 1

d+1

r=1

! 1

d+1

Nr2d

.

r=1

[
Raising both sides to the power r1d = d+1
2d yields ∥Q(c)∥ℓrd ≤
P
2d
∗
d
only if xr is proportional to Nr , i.e., cr = Nr /( s Ns2d )1/2 .

5.2

=

m
X

Pm

2d
r=1 Nr

1

2d

, with equality if and

Proof of Part (b): Universal Strict Separation for All d ≥ 2

Proof of Theorem 1.4(b). Fix any degree d ≥ 2 and put n = d + 2. Let B2 , V01 be the 4-qubit
degree-2 QBFs from Theorem 1.3(c) with canonical axes u = √13 (1, 1, 1)⊤ , v = √16 (1, 1, −2)⊤ , and
define on d + 2 qubits
Bd := B2 ⊗ U4 ⊗ · · · ⊗ Ud+1 ,

Vd := V01 ⊗ U4 ⊗ · · · ⊗ Ud+1 ,
16


√k +Zk on each qubit k ∈ {4, . . . , d + 1}. Then Bd , Vd are homogeneous of degree
where Uk = Xk +Y
3
2 ⊗ I = I, and {B , V } = {B , V } ⊗ I = 0. Moreover,
d, satisfy Bd2 = B22 ⊗ I = I, Vd2 = V01
2 01
d d
Bd is supported on d-tuples containing one of the four edges of B2 , while Vd is supported on the
single d-tuple {0, 1, 4, . . . , d + 1}, so their Pauli supports are completely disjoint. By Part (a), their
optimal mixture satisfies

bd ∥2d + ∥Vbd ∥2d
∥Ab∗d+2 ∥ℓrd = ∥B
ℓr
ℓr
d

1

2d

d

b d ∥ℓ
> ∥B
rd

strictly for every d ≥ 2 (Lean 4 t32_pythagorean_strict_increment; explicitly verified in 32
√× 32
matrices over Q(ζ24 ) at d = 3 in certificate C12, beating the commuting lift 1081/6 = 21/3 3 by
+2.74%). Notice also that for any classical degree-d Boolean function fcl lifted by substituting
√
1
√k +Zk , each d-tuple gains a factor (∥u∥ℓ )d = (31/rd −1/2 )d = 3d· 2d =
xk 7→ Uk = Xk +Y
3 identically
r
d
3
for every d ≥ 1! Finally, if any commuting QBF B = U0 R0 + U1 R1 is linear in a qubit pair
{0, 1} (with R0 , R1 supported off {0, 1}), then V∗ = V0 V1 Uw3 · · · Uwd (for any d − 2 distinct indices
w3 , . . . , w d ∈
/ {0, 1}) anticommutes with both U0 R0 (on qubit 0 only) and U1 R1 (on qubit 1 only),
b ℓ via Part (a).
has disjoint Pauli support from B, and therefore strictly improves ∥B∥
rd

5.3

Proof of Parts (c) and (d): PSD Lifting, p = ∞ Non-Interpolability, and
Flat-QBF Cap

Proof of Theorem 1.4(c)–(d). Part (c) (PSD Lifting): Let H be any homogeneous degree-d
Hermitian observable with ∥H∥op = 1. Then P := 12 (I + H) satisfies 0 ⪯ P ⪯ I with ∥P ∥op ≤ 1,
b
Pb (0) = 12 , and Pb (s) = 12 H(s)
for all |s| = d. Because the supports {0} and {|s| = d} are disjoint,
1
1
rd rd
b
1 + ∥H∥ℓr
.
rd =
d
2

∥Pb ∥ℓ

1
Taking the supremum over degree-d Hermitian H with ∥H∥op = 1 yields BH≤d
M2 (PSD) ≥ 2 1 +
√

rd 1/rd . At d = 1 (r = 1, BH=1 (Herm) =
(BH=d
3), this recovers the exact constant
1
M2 (Herm))
M2
√
≤2
1+ 3
4
2 ; at d = 2 (r2 = 3 ), substituting H = A4 from Theorem 1.3(c) gives BHM2 (PSD) > 1.494

(certified in C13).
Part (d) (p = ∞ non-interpolability, sharp n = d = 1 law, and flat-QBF cap): Fix any
d ≥ 1, p ∈ [2, ∞), and r ∈ [1, 2). Consider the commuting homogeneous degree-d observable on
n = m + d − 1 qubits:


Am := 

m
X

Zj  ⊗ Zm+1 ⊗ · · · ⊗ Zm+d−1 .

j=1

Because the Zj are diagonal in the computational basis with entries ±1, the 2n eigenvalues of Am
have the exact empirical distribution of the Rademacher sum Sm =
Bonami–Beckner hypercontractivity (Khintchine’s inequality),
∥Am ∥Lp (τ ) = E|Sm |p

1/p

≤

p

p − 1 E|Sm |2

1/2

j=1 εj (εj

Pm

=

p−1

p

√

i.i.d.

∼ Unif{±1}). By

m,

whereas Am has m Pauli coefficients all equal to 1, so ∥Abm ∥ℓr = m1/r . Therefore
1

1

∥Abm ∥ℓr
m r − 2 m→∞
≥√
−−−−→ ∞
∥Am ∥Lp (τ )
p−1
4 ] = m + 3m(m −
for every r < 2 and every finite p ∈ [2, ∞). In particular, at p = 4, expanding E[Sm
1) = 3m2 − 2m gives ∥Am ∥L4 (τ ) = (3m2 − 2m)1/4 identically (verified directly in exact matrices
√

for m ≤ 4 in C14); at d = 1, r = 43 , m = 22, we already have 223/4 > ( π 2 3 )1/2 (3 · 222 − 2 · 22)1/4
(Lean 4 t31_rademacher_l4_divergence_m22 and C14).
17


Figure 3: (a) Universal strict separation between our noncommuting ℓ2d -Pythagorean QBF tower
A∗d+2 and the commuting magic-state lift Bd for all degrees d ≥ 2 (Theorem 1.4(b)). (b) Exact
Rademacher L4 (τ ) → ℓr divergence curves ∥Abm ∥ℓr /∥Am ∥L4 (τ ) = m1/r /(3m2 − 2m)1/4 → ∞
illustrating the discontinuous p = ∞ non-interpolability threshold (Theorem 1.4(d)), including the
m = 22 crossing for d = 1, r = 4/3.
To deduce ∥Πd ∥L∞ →L∞ → ∞, suppose for contradiction that supn≥d ∥Πd ∥L∞ →L∞ ≤ Kd < ∞.
Then the composition Fd ◦ Πd maps L2 (τ ) → ℓ2 with norm 1 and L∞ (τ ) → ℓrd with norm
⊗n would
≤ Kd BH=d
M2 (M ), so complex Riesz–Thorin interpolation on the full algebra M2 (C)
2dp
produce a dimension-free Lp (τ ) → ℓr bound with r = dp+p−2 < 2 for p ∈ (2, ∞), contradicting the
divergence of Am .
At fixed n = d = 1 for Hermitian A = v · σ, |A| = ∥v∥2 I2 , so ∥A∥Lp (τ ) = ∥v∥2 for all
1

1

p ∈ [2, ∞], while
Hölder’s inequality gives ∥v∥ℓr ≤ 3 r − 2 ∥v∥2 for all r ∈ [1, 2], attained sharply at
√
v = (1, 1, 1)⊤ / 3.
Finally, if Q is a flat degree-d Quantum Boolean Function (Q2 = I) with N nonzero Pauli
P b
2 = 1 forces |Q(s)|
b
coefficients of equal modulus, Parseval’s identity |Q(s)|
= N −1/2 on its support,
so
1
1

1
b ℓ = N · N −rd /2 1/rd = N rd − 2 = N 2d
∥Q∥
≤ BH=d
M2 (Herm),
rd
2d . Substituting Volberg–Zhang’s bound BH=2 (Herm) ≤ BH=2 (M ) ≤
whence N ≤ (BH=d
M2 (Herm))
M2
M2
√
√ 4
3 2 [14] gives N ≤ (3 2) = 324 (Lean 4 t09_deg2_magic_cube_qbf_cap, certificate C16).

6

Four-Pillar Machine Verification and Reproducibility

The algebraic identities, finite-dimensional matrix constructions, exact determinant obstructions,
and explicit counterexample crossings underlying Theorems 1.1–1.4 are independently verified across
four pillars executed on OVH Limburgo compute (/srv/work/msi/frontier-engine-1/cycle9-ncbh/);
continuous analytic arguments (such as Lemma 2.1 and Bauer’s maximum principle) are proved
completely in Sections 2–5 above.
• Pillar 1 (Standalone Lean 4.36.0): Compiled under lean -DwarningAsError=true with
zero external imports (pure Init), certifying 32 algebraic and threshold theorems (t01–t32),
of which 14 (t01–t12, t26, t31) depend on zero axioms and the remaining 18 depend only
on [propext, Quot.sound] (zero Classical.choice, zero sorry, zero native_decide).
• Pillar 2 (Exact Cyclotomic Field Q(ζ24 ) Verification): Implementing exact arithmetic
in Q(ζ24 ) = Q[z]/(z 8 − z 4 + 1) over fractions.Fraction and passing a 5-metric AST purity
18


Table 2: Summary of the four machine-verification pillars for record ARR-2026-7H5KBGJAM59AC8ET.
Pillar

Artifact

Pillar 1 (Lean 4.36.0) Noncommutative
BohnenblustHille.lean
Pillar 2 (Exact- verify_zero_float_c9.py
Q(ζ24 ))
Pillar 3 (Adversarial) test_adversarial_c9.py
Pillar 4 (Figures)
generate_figures_c9.py

Scope

Result

32 theorems, Init-only

32/32 PASS (14 zero-axiom, 0
sorry, 0 Classical.choice)
C01–C16 exact rings
16/16 PASS, AST purity
0/0/0/0/0
Random/extremal tests 49/49 pytest PASS (0.89s)
3 deterministic 300-DPI Visually audited, zero overlap
PNGs

audit (0/0/0/0/0: zero floats, zero complex literals, zero float/complex casts, zero forbidden
numeric imports, zero raw integer divisions), certificates C01–C16 verify exact matrix identities
up to 32 × 32—including all 6 symbolic 8 × 8 identities proving A3 (a, b, c)2 = I8 across the
entire ellipse (C09), all 256 flat Gell-Mann determinants (C06), exact 9 × 9 antipodal SICPOVM pairing (C03), exact 16 × 16 A4 and 32 × 32 degree-3 QBFs (C10, C12), and the m = 22
Rademacher L4 → ℓ4/3 crossing (C14)—producing MANIFEST.json with SHA-256
6fcca533c5036bba75da609c557e3bb2c68ca0ebd2917f37adad8fa1c30df1d0.
• Pillar 3 (Adversarial pytest): 49 parameterized tests verifying every upper bound across
random PSD, Hermitian, and non-Hermitian qubit and qudit (K = 2, . . . , 6) matrices, 5
points on the A3 ellipse, the A4 SO(3) tilt, and the L4 → ℓr non-interpolability divergence.

7

Open Problems

We conclude with three sharp open problems highlighted by our results:
Open Problem 7.1 (Exact Dimension-Free Quantum Littlewood 4/3 Constant). Theorem 1.3(c) and
Volberg–Zhang [14] bracket the homogeneous degree-2 Hermitian qubit constant inside
√
2.56408035 ≤ BH=2
M2 (Herm) ≤ 3 2 ≈ 4.24264069.
Can a larger family of pairwise anticommuting degree-2 QBFs (or a non-Boolean Hermitian
extremizer at n ≥ 5) push the lower bound above 3, or is BH=2
M2 (Herm) < 3? Moreover, does
=2
BH=2
(M
)
strictly
exceed
BH
(Herm)
for
n
≥
3?
M2
M2
Open Problem 7.2 (Zauner’s Conjecture and Exact Odd-Qudit PSD Saturation for K ≥ 5). By
Theorem 1.2(a), for every odd K ≥ 3 the universal degree-1 PSD ceiling K+1
is saturated in
2
the Heisenberg–Weyl basis if and only if there exists a rank- K+1
projection
P
∈
MK (C) with
2
1
b
flat Heisenberg–Weyl coefficients |P (a, b)| = 2K for all (a, b) ̸= (0, 0). At K = 3, rank-2 equals
K − 1 and saturation is equivalent to the Hesse/Zauner SIC-POVM fiducial vector. For odd
K ≥ 5 (starting with K = 5, rank 3), do flat-HW rank- K+1
projections exist, or does an algebraic
2
≤1
K+1
obstruction strictly separate BHMK (PSD; HW) from 2 ?
Open Problem 7.3 (Exact Value of BH=1
M3 (n = 1; Herm; GM) and Multi-Qutrit Gell-Mann Jump).
Theorem 1.2(c) proves BH=1
(n
=
1;
Herm;
GM) < √43 with numerical value ≈ 2.29086355. DeM3
termine the exact algebraic closed form of BH=1
M3 (n = 1; Herm; GM), and determine whether the
=1
multi-qutrit Gell-Mann constant BHM3 (n ≥ 2; Herm; GM) also remains strictly below 83 .

References
[1] H. Bauer. Minimalstellen von Funktionen und Extremalpunkte. Archiv der Mathematik,
9:389–393, 1958.
19


[2] F. Bayart, D. Pellegrino, p
and J. B. Seoane-Sepúlveda. The Bohr radius of the n-dimensional
polydisk is equivalent to (log n)/n. Advances in Mathematics, 264:726–746, 2014.
[3] R. Bhatia and C. Davis. A better bound on the variance. The American Mathematical Monthly,
107(4):353–357, 2000.
[4] R. C. Blei. Analysis in Integer and Fractional Dimensions, volume 71 of Cambridge Studies in
Advanced Mathematics. Cambridge University Press, 2001.
[5] H. F. Bohnenblust and E. Hille. On the absolute convergence of Dirichlet series. Annals of
Mathematics, 32(3):600–622, 1931.
[6] A. Defant, L. Frerick, J. Ortega-Cerdà, M. Ounaïes, and K. Seip. The Bohnenblust–Hille
inequality for homogeneous polynomials is hypercontractive. Annals of Mathematics, 174(1):485–
497, 2011.
[7] A. Defant, M. Mastyło, and A. Pérez. On the Fourier spectrum of functions on Boolean cubes.
Mathematische Annalen, 374:653–680, 2019.
[8] H.-Y. Huang, S. Chen, and J. Preskill. Learning to predict arbitrary quantum processes. PRX
Quantum, 4:040337, 2023.
[9] J. E. Littlewood. On bounded bilinear forms in an infinite number of variables. Quarterly
Journal of Mathematics (Oxford), 1:164–174, 1930.
[10] J. M. Renes, R. Blume-Kohout, A. J. Scott, and C. M. Caves. Symmetric informationally
complete quantum measurements. Journal of Mathematical Physics, 45(6):2171–2180, 2004.
[11] C. Rouzé, M. Wirth, and H. Zhang. Quantum Talagrand, KKL and Friedgut’s theorems and
the learnability of quantum Boolean functions. Communications in Mathematical Physics,
405:95, 2024.
[12] J. Slote. Dense Hamiltonians at the Parseval limit: The noncommutative BH constant is
exponential and the quantum FEI conjecture is false. arXiv preprint, University of Washington,
August 2026, 2026.
[13] J. Slote, A. Volberg, and H. Zhang. Noncommutative Bohnenblust–Hille inequality for qudit
systems. arXiv:2406.08509, 2024.
[14] A. Volberg and H. Zhang. Noncommutative Bohnenblust–Hille inequalities. Mathematische
Annalen, 389:1657–1676, 2024.
[15] G. Zauner. Quantendesigns: Grundzüge einer nichtkommutativen Designtheorie. PhD thesis,
Universität Wien, 1999.

20
