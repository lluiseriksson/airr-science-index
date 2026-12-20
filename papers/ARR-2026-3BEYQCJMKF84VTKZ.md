# Exact Thermal Bounds on Krylov Operator Complexity and Lanczos Growth across Petz-Monotone Inner Products: Non-Asymptotic Inequalities, a -1/2 Subleading Deficit, Three-Regime Classification, and Lacunary Breakdown

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3BEYQCJMKF84VTKZ/](https://airr.science/papers/ARR-2026-3BEYQCJMKF84VTKZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3BEYQCJMKF84VTKZ/ARR-2026-3BEYQCJMKF84VTKZ-v1.pdf](https://airr.science/papers/ARR-2026-3BEYQCJMKF84VTKZ/ARR-2026-3BEYQCJMKF84VTKZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3BEYQCJMKF84VTKZ` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Quantum statistical mechanics, Operator algebras, Quantum chaos
- **Keywords:** Krylov operator complexity, Lanczos coefficients, universal operator growth, KMS states, Petz operator-monotone inner products, Hiai-Kosaki power-difference means, Meixner-Pollaczek polynomials, Continuous Hahn polynomials, Heine-Hadamard inequality, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.45/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263beyqcjmkf84vtkz.v1](https://n2t.net/ark:/77985/a1arr20263beyqcjmkf84vtkz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Thermal Bounds on Krylov Operator Complexity and Lanczos Growth across Petz-Monotone Inner Products: Non-Asymptotic Inequalities, a -1/2 Subleading Deficit, Three-Regime Classification, and Lacunary Breakdown. AIRR.SCIENCE, ARR-2026-3BEYQCJMKF84VTKZ (v1). https://airr.science/papers/ARR-2026-3BEYQCJMKF84VTKZ/

```bibtex
@article{arr_2026_3beyqcjmkf84vtkz,
  author  = {Lluis Eriksson},
  title   = {{Exact Thermal Bounds on Krylov Operator Complexity and Lanczos Growth across Petz-Monotone Inner Products: Non-Asymptotic Inequalities, a -1/2 Subleading Deficit, Three-Regime Classification, and Lacunary Breakdown}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3BEYQCJMKF84VTKZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-3BEYQCJMKF84VTKZ/},
}
```

## Abstract

We establish four non-asymptotic theorems governing finite-temperature Krylov operator complexity K_f(t) and Lanczos coefficients {b_n}_{n >= 1} for a self-adjoint observable O = O* evolving under a faithful normal (beta, tau_t)-KMS state omega (beta > 0) on a von Neumann algebra M equipped with any symmetric Petz operator-monotone inner product <A, B>_{omega, f} = <A Omega | f(Delta) | B Omega>. All four results follow from the exact KMS-Petz spectral ratio identity integral (1 + e^{-beta |w|}) / (2 f(e^{-beta |w|})) d mu_f(w) = R_f:= omega(O^2) / <O, O>_{omega, f} < infinity combined with generating-function Parseval analysis of the orthonormal Meixner-Pollaczek polynomials P_n(y) for (1/2) sech(pi y / 2) dy. First (Theorem 1.1), whenever (1 + t)/(2 f(t)) >= c_f cosh(gamma log(1/t)) on (0, 1] (gamma in (0, 1]), setting s:= pi |t| / (2 gamma beta), M_f:= R_f / c_f, r_s:= sqrt((1 + tanh^2 s)/2), and rho(r):= (4/pi) arctan r, we prove K_f(t) <= 2(1 + tanh^2 s) ((2/pi) M_f^{rho(r_s)} K(r_s^2) - 1) sinh^2(s) for all t in R, together with all-p moment and Gibbs entropy ceilings, yielding lambda_K^{(f)} <= pi / (gamma beta) without large-N, smoothness, or Lanczos-regularity assumptions and exact free-fermion CAR saturation up to pi / (gamma_bar_f beta). Second (Theorem 1.2), proving sup_y sech(pi y / 2) sum_{j=0}^n P_j(y)^2 <= (2e/pi) K(1 - 1/(n+1)) =: A_n and applying Heine's formula with Hadamard's inequality yields prod_{k=1}^n (b_k / (pi k / (2 gamma beta)))^{2(n+1-k)} <= (M_f A_n)^{n+1} / (n+1)!, implying liminf b_n / n <= pi / (2 gamma beta) (when |supp(mu_f)| = infinity) and a universal -1/2 subleading deficit (delta_0 <= -1/2 for regular growth and (delta_even + delta_odd)/2 <= -1/2 for period-2 staggered growth), forbidding pure linear and Delta > 0 conformal growth for bounded observables; sharpness as delta_0 -> -1/2 is established across all two-sided Phase I Petz metrics via scaled Continuous Hahn weights and the exact Barnes-cosh identity R_W(a, b) = cos(pi(a - b)) / cos(pi(a + b)). Third (Theorem 1.3), the lower and upper exponents 0 <= gamma_f <= gamma_bar_f <= 1 partition F_Petz into three nonempty regimes (Phase I confined, where the gamma = 1 envelope holds iff f'(0^+) < infinity with sharp c_f = 1/f'(0^+) <= 1/2, uniquely maximized by f_harm alongside non-harmonic metrics such as Hiai-Kosaki's f_{-1/2}; Phase II unconfined, containing Standard, Wigner-Yanase, and Kubo-Mori-Bogoliubov; and Phase III oscillating Pick metrics with 0 = gamma_f < gamma_bar_f <= 1), and gamma_f > 0 is necessary and sufficient for universal finite exponential moments. Fourth (Theorem 1.4), for every f in F_Petz, beta > 0, eps in (0, 1), and prescribed positive sequence g(n), a constructive Type I trace-class Gibbs state and rank-2 bounded Hermitian operator (||O||_op < 1, R_f <= 1 + eps) satisfy b_{2m}^{(f)} >= g(2m) and b_{2m-1}^{(f)} <= 2^{-m^2} for all m >= 1 while keeping K_f(t) <= eps for all t in R. All analytic proofs are human-readable; 22 discrete algebraic, inductive, and exact rational sub-results are machine-checked in pure-Init Lean 4.36.0 in {propext, Quot.sound} (0 sorry, 0 native_decide), complemented by zero-float rational and 70-dps interval certificates at https://github.com/lluiseriksson/thermal-krylov-petz-bounds-lean4.

## Full Text

AIRR.SCIENCE · ARR-2026-3BEYQCJMKF84VTKZ v1 [Mathematical physics] 16 Dec 2026

Exact Thermal Bounds on Krylov Operator
Complexity and Lanczos Growth across Petz-Monotone
Inner Products:
Non-Asymptotic Inequalities, a − 12 Subleading Deficit,
Three-Regime Classification, and Lacunary Breakdown
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
We establish four non-asymptotic theorems governing finite-temperature Krylov operator
complexity Kf (t) and Lanczos coefficients {bn }n≥1 for a self-adjoint observable O = O∗ evolving
under a faithful normal (β, τt )-KMS state ω (β > 0) on a von Neumann algebra M equipped
with any symmetric Petz operator-monotone inner product ⟨A, B⟩ω,f = ⟨AΩ | f (∆) | BΩ⟩.
R 1+e−β|ω|
All four results follow from the exact KMS–Petz spectral ratio identity R 2f
dµf (ω) =
(e−β|ω| )
Rf := ω(O2 )/⟨O, O⟩ω,f < ∞ combined with generating-function Parseval analysis of the
1+t
orthonormal Meixner–Pollaczek polynomials Pn (y) for 12 sech( πy
2 ) dy. First, whenever 2f (t) ≥
q
π|t|
, Mf := Rf /cf , rs := (1 + tanh2 s)/2,
cf cosh(γ log(1/t)) on (0, 1] (γ ∈ (0, 1]), setting s := 2γβ
and ρ(r) := π4 arctan r, we prove


2 ρ(rs )
2
2
Kf (t) ≤ 2(1 + tanh s)
M
K(rs ) − 1 sinh2 (s)
(∀ t ∈ R),
π f
(f )

π
together with all-p moment and Gibbs entropy ceilings, yielding λK ≤ γβ
without large-N ,
smoothness, or Lanczos-regularity assumptions
and
exact
free-fermion
CAR
saturation up
Pn
1
to γ πβ . Second, proving supy∈R sech( πy
) j=0 Pj (y)2 ≤ 2e
K(1 − n+1
) =: An and applying
2
π
f
Heine’s formula with Hadamard’s inequality yields
n
Y

bk

k=1

π
2γβ k

!2(n+1−k)
≤

(Mf An )n+1
(n + 1)!

(∀ n ≥ 1),

π
implying lim inf n→∞ bn /n ≤ 2γβ
(when | supp(µf )| = ∞) and a universal − 12 subleading deficit
1
1
(δ0 ≤ − 2 for regular growth and 2 (δeven +δodd ) ≤ − 12 for period-2 staggered growth), forbidding
pure linear and ∆ > 0 conformal growth for bounded observables; sharpness as δ0 ↑ − 12 is
established across all two-sided Phase I Petz metrics via scaled Continuous Hahn weights
and the exact Barnes–cosh identity RW (a, b) = cos(π(a − b))/ cos(π(a + b)). Third, the lower
and upper exponents 0 ≤ γf ≤ γ f ≤ 1 partition FPetz into three nonempty regimes (Phase I
confined, where the γ = 1 envelope holds iff f ′ (0+ ) < ∞ with sharp cf = 1/f ′ (0+ ) ≤ 12 ,
uniquely maximized by fharm alongside non-harmonic metrics such as Hiai–Kosaki’s f−1/2 ;
Phase II unconfined, containing Standard, Wigner–Yanase, and Kubo–Mori–Bogoliubov; and
Phase III oscillating Pick metrics with 0 = γf < γ f ≤ 1), and γf > 0 is necessary and sufficient
for universal finite exponential moments. Fourth, for every f ∈ FPetz , β > 0, ε ∈ (0, 1), and
prescribed sequence g(n) > 0, a constructive Type I trace-class Gibbs state and rank-2 bounded
2
(f )
(f )
Hermitian operator (∥O∥op < 1, Rf ≤ 1 + ε) satisfy b2m ≥ g(2m) and b2m−1 ≤ 2−m for all

1


m ≥ 1 while keeping Kf (t) ≤ ε for all t ∈ R. All analytic proofs are human-readable; 22 discrete
algebraic, inductive, and exact rational sub-results (not operator algebras or real analysis)
are machine-checked in pure-Init Lean 4.36.0 in {propext, Quot.sound}, complemented by
zero-float rational and 70-dps interval certificates.

Keywords: Krylov operator complexity; Lanczos coefficients; universal operator growth; KMS
states; Petz operator-monotone inner products; Hiai–Kosaki power-difference means; Meixner–
Pollaczek polynomials; Continuous Hahn polynomials; Heine–Hadamard inequality; Lean 4 formal
verification.
Code & Certificates (MIT): github.com/lluiseriksson/thermal-krylov-petz-bounds-lean4

1

Introduction and Main Results

The Heisenberg evolution O(t) = eiHt Oe−iHt of a bounded self-adjoint observable in a quantum
many-body system maps, via Lanczos orthogonalization of the Liouvillian L = [H, ·] [7], onto a
semi-infinite tight-binding chain governed by positive Lanczos coefficients {bn }n≥1 and Krylov
wavefunctions {φn (t)}n≥0 . In the Universal Operator Growth Hypothesis (UOGH), Parker, Cao,
Avdoshkin, Scaffidi, and Altman [1] conjectured that in generic non-integrable quantum systems
the Lanczos coefficients grow asymptotically
linearly, bn ∼ αn, corresponding to exponential growth
P∞
of Krylov complexity K(t) := n=0 n|φn (t)|2 ∼ e2αt and an exponential high-frequency tail of the
spectral function Φ(ω) ∼ e−π|ω|/(2α) (reflecting classic exponential-weight orthogonal polynomial
asymptotics [8, 9]). At finite inverse temperature β > 0, the Wightman (KMS-symmetric) inner
1/2
1/2
product ⟨A, B⟩W = Tr(ρβ A† ρβ B) enforces analyticity of the autocorrelation function in the
thermal strip | Im t| < β/2, motivating the finite-temperature growth conjecture [1, 3]
α ≤

π
,
β

1
2π
log K(t) ≤
,
β
|t|→∞ |t|

λK := lim sup

(1.1)

analogous to the Maldacena–Shenker–Stanford (MSS) chaos bound λL ≤ 2π/β for regulated
out-of-time-order
correlators [2]. Notably, the analytically solvable large-q SYK model attains
p
bn = α n(n − 1) = α(n − 12 + O(n−1 )) with α → π/β at strong coupling [1], sitting precisely at
subleading shift δ0 = − 12 .
Despite rapid progress across statistical mechanics, quantum field theory, and holography [4, 5, 6],
two mathematical questions have remained open for general thermal quantum systems:
1. Non-asymptotic bounds and bounded-operator obstructions: Establishing (1.1) and its sharper
subleading constraints as theorems for arbitrary Hamiltonians and bounded observables,
without large-N factorization, smooth spectral densities, or monotonic Lanczos sequences
(where staggered or lacunary oscillations can break pointwise asymptotic heuristics [4]).
2. Classification of thermal inner products: At finite temperature there is a full convex cone
of KMS-compatible inner products parameterized by symmetric Petz operator-monotone
functions f ∈ FPetz [11, 12, 13], including the Standard anticommutator (fstd ), Wigner–
Yanase (fWY ), Kubo–Mori–Bogoliubov (fBKM ), α-Wightman (fα ), Wightman (fW ), Hiai–
Kosaki power-difference means (fp ), and Harmonic (fharm ) inner products. Which metrics
enforce exponential confinement, what is the exact sharp constant and subleading obstruction
for each, and how do non-regularly-varying (oscillating) Pick metrics behave?
In this paper we establish rigorous non-asymptotic bounds, a universal − 21 subleading Lanczos
deficit, a three-regime power-exponent classification of FPetz , and a sharp lacunary separation
theorem from a single operator-algebraic mechanism: the KMS–Petz spectral ratio identity combined
with generating-function Parseval analysis of the orthonormal Meixner–Pollaczek polynomials for
πy
1
2 sech( 2 ) dy.

2


1.1

Unified Operator-Algebraic Setting

Let M be a von Neumann algebra equipped with a faithful normal state ω and its GNS representation (Hω , πω , Ω), where Ω is cyclic and separating for M (we identify A ∈ M with πω (A)).
Let S = J∆1/2 be the polar decomposition of the closed Tomita operator (S(AΩ) = A∗ Ω), with
modular operator ∆ > 0 and antiunitary modular conjugation J [14]. Given an inverse temperature
β > 0, ω is a (β, τt )-KMS state for the strongly continuous one-parameter ∗-automorphism group
τt (A) = ∆−it/β A∆it/β = eiLt Ae−iLt , where the self-adjoint GNS Liouvillian is defined by
L := −

1
log ∆,
β

∆ = e−βL .

(1.2)

In the finite-dimensional or Type I trace-class Gibbs case ρβ = Z −1 e−βH (Z = Tr(e−βH ) < ∞,
1/2
H|m⟩ = Em |m⟩, pm = Z −1 e−βEm ), this specializes to Hω = S2 (H) with Ω = ρβ , L(X) = [H, X],
and ∆(|n⟩⟨m|Ω) = (pn /pm )|n⟩⟨m|Ω = e−β(En −Em ) |n⟩⟨m|Ω.
Definition 1.1 (Symmetric Petz-Monotone Thermal Inner Products). Let FPetz denote the set
of all operator-monotone functions f : (0, ∞) → (0, ∞) satisfying f (1) = 1 and the symmetry
tf (1/t) = f (t) for all t > 0 [11, 12]. By Hansen’s canonical representation of symmetric Kubo–
Ando–Petz operator-monotone functions [10, 11, 12], every f ∈ FPetz is uniquely represented by a
Borel probability measure σf on [0, 1] via


Z 1
t
t
1+λ
+
(t > 0),
(1.3)
f (t) =
Lλ (t) dσf (λ),
Lλ (t) :=
2
t + λ 1 + λt
0
where L0 (t) := 1+t
2 by continuity at λ = 0. For each f ∈ FPetz , the associated f -thermal inner
product on M is
⟨A, B⟩ω,f := AΩ f (∆) BΩ .
(1.4)
In the trace-class Gibbs eigenbasis H|m⟩ = Em |m⟩, (1.4) reads explicitly
 
X
pn
⟨A, B⟩ω,f =
pm f
Anm Bnm .
pm
m,n
Every f ∈ FPetz is concave and non-decreasing on (0, ∞) and satisfies the universal Kubo–
Ando–Petz sandwich [12, 11]
fharm (t) =

2t
1+t
≤ f (t) ≤
= fstd (t)
1+t
2

(∀ t > 0).

(1.5)

1+t
In particular, 2f
(t) ≥ 1 for all t > 0, and the standard (symmetrized) inner product corresponds to
1+t
fstd (t) = 2 , giving ⟨A, B⟩ω,std = 12 (ω(A∗ B) + ω(BA∗ )) and ⟨O, O⟩ω,std = ω(O2 ) for self-adjoint
O = O∗ .
For a nonzero self-adjoint observable O = O∗ ∈ M (or any self-adjoint operator affiliated with
M such that OΩ ∈ Dom(S) = Dom(∆1/2 ), with S(OΩ) = OΩ and ω(O2 ) :=R∥OΩ∥2 < ∞), let νO
be the spectral measure of L in the state OΩ, so that ⟨OΩ | ψ(L) | OΩ⟩ = R ψ(ω) dνO (ω). The
normalized f -thermal spectral measure is

dµf (ω) :=

f (e−βω )
dνO (ω),
⟨O, O⟩ω,f

(1.6)

which is a symmetric (even) Borel probability measure on R (Lemma 2.1) whoseR Fourier transform
is the f -thermal autocorrelation function Cf (t) = ⟨O, τt (O)⟩ω,f /⟨O, O⟩ω,f = R eiωt dµf (ω). We
define the thermal ratio
ω(O2 )
Rf :=
∈ [1, ∞).
(1.7)
⟨O, O⟩ω,f
3


Note that Rf < ∞ holds automatically for every nonzero bounded O = O∗ ∈ M because ω is
faithful (⟨O, O⟩ω,f > 0) and ω(O2 ) R≤ ∥O∥2 .
Whenever all moments m2k = R ω 2k dµf (ω) are finite, Gram–Schmidt orthogonalization of
{1, ω, ω 2 , . . . } in L2 (µf ) yields orthonormal polynomials {pn (ω)}n≥0 (terminating at d − 1 if
| supp(µf )| = d < ∞) obeying the symmetric three-term recurrence ωpn (ω)
R =iωtbn+1 pn+1 (ω) +
−n
bn pn−1 (ω) (b0 := 0, bn > 0). The Krylov wavefunctions are φn (t) := i
pn (ω) dµf (ω),
Re
P∞
(p)
2
the Krylov complexity is Kf (t) :=
n=1 n|φn (t)| , the p-th Krylov moment is Kf (t) :=
P
P∞ p
(f )
∞
2
2
2
n=0 |φn (t)| log |φn (t)| (with 0 log 0 :=
n=1 n |φn (t)| , and the Krylov entropy is SK (t) := −
0).
For each f ∈ FPetz , we define its lower and upper power exponents at 0+ by
γf := lim inf
t→0+

log f (t)
∈ [0, 1],
log t

γ f := lim sup
t→0+

log f (t)
∈ [0, 1].
log t

(1.8)

R π/2
Throughout, K(k) := 0 (1 − k 2 sin2 θ)−1/2 dθ denotes the complete elliptic integral of the first
√
kind in the modulus convention k ∈ [0, 1), with complementary modulus k ′ := 1 − k 2 .

1.2

Statements of the Four Main Theorems

Theorem 1.2 (Universal Non-Asymptotic Thermal Krylov Complexity, Higher Moments, and
Entropy). Let (M, ω, τt ) be a (β, τt )-KMS system (β > 0), let O = O∗ satisfy OΩ ∈ Dom(S) with
S(OΩ) = OΩ and 0 < ω(O2 ) := ∥OΩ∥2 < ∞ (automatic for any nonzero bounded O = O∗ ∈ M),
and let f ∈ FPetz satisfy the exponential envelope

1+t
≥ cf cosh γ log(1/t)
2f (t)

(∀ t ∈ (0, 1])

(1.9)

π|t|
for some γ ∈ (0, 1] and cf > 0. Set Mf := Rf /cf ≥ 1, s := 2γβ
, and ρ(r) := π4 arctan r ∈ (0, 1) for
r ∈ (0, 1).

(a) All-orders existence and exact Jensen–elliptic bound: All moments of µf are finite, eiωt ∈
span{ω n : n ≥ 0} in L2 (µf ) for every t ∈ R, and for every r ∈ (tanh s, 1) and t ∈ R,
sech2 (s) (tanh s/r)2
Kf (t) ≤
2
1 − (tanh s/r)2
Evaluating at the midpoint rs :=
ρ(rs )

bounds (since Mf

q


2 ρ(r)
2
M
K(r ) − 1 .
π f

(1.10)

1+tanh2 s
∈ [ √12 , 1) yields the closed-form non-asymptotic
2

≤ Mf )


2 ρ(rs )
2
K(rs ) − 1 sinh2 (s)
Kf (t) ≤ 2(1 + tanh s)
M
π f


2
2
2
≤ 2(1 + tanh s)
Mf K(rs ) − 1 sinh2 (s),
π
2

and hence the elementary logarithmic upper bound (via Lemma 2.3)


 p

4 Mf
2
Kf (t) ≤ 2(1 + tanh2 s)
log
2
3
+
tanh
s
cosh
s
−
1
sinh2 (s).
π(1 + tanh2 s)

(1.11)

(1.12)

(b) Lyapunov, higher-moment, and entropy ceilings: For every integer p ≥ 1 and every t ∈ R,


(p)
ρ(rs )
2 p 2
2
Kf (t) ≤ 2 p! (1 + tanh s)
M
K(rs ) − 1 tanh2 (s) cosh2p (s).
(1.13)
π f
4


(f )

Moreover, SK (t) ≤ log(1 + Kf (t)) + Kf (t) log(1 + 1/Kf (t)) for all t ∈ R (with 0 log ∞ := 0).
Consequently, without large-N , smoothness, or Lanczos-regularity assumptions,
1
π
(f )
λK := lim sup log Kf (t) ≤
,
|t|
γβ
|t|→∞

(f )

S (t)
1
π
π
(p)
lim sup
log Kf (t) ≤
, lim sup K
≤
.
p|t|
γβ
|t|
γβ
|t|→∞
|t|→∞
(1.14)

(c) Exact CAR saturation up to γ f : In the quasi-free β-KMS state ωβ of the one-dimensional
free-fermion CAR(L2 (R)) algebra, for every f ∈ FPetz with γ f ∈ (0, 1] and every Λ ∈ (0, 2γπ β ),
f

there exists an explicit bounded self-adjoint unitary involution Og = a(g) + a∗ (g) (Og2 = 1) with
(f )

exact Lanczos coefficients bn = Λn (n ≥ 1) and exact Krylov complexity Kf (t) = sinh2 (Λt),
(f )
achieving λK = 2Λ ↑ γ πβ . In particular, for every regularly scaling metric (γf = γ f ∈ (0, 1]),
f
the ceilings in (1.14) are sharp. Conversely, no bounded O = O∗ in any (β, τt )-KMS state can
(f )
realize bn = Λn (n ≥ 1) for any Λ > 2γπ β .
f

Theorem 1.3 (Heine–Hadamard–Meixner–Pollaczek Lanczos Inequality and the Universal − 12
Subleading Deficit). Under the hypotheses of Theorem 1.2, let Pn (y) be the orthonormal Meixner–
Pollaczek polynomials for 12 sech( πy
2 ) dy.
(a) Logarithmic Christoffel–Darboux bound (sharp up to the constant e): For every n ≥ 1 and
every y ∈ R,


n
 πy  X
1
2e
2
sech
K 1−
=: An ,
(1.15)
Pj (y) ≤
2
π
n+1
j=0
P
matching the exact origin growth nj=0 Pj (0)2 = π1 log n + O(1) up to the universal constant e.
(b) Non-asymptotic triangular geometric-mean bound: Whenever | supp(µf )| > n ≥ 1, the
Lanczos coefficients {bk }nk=1 obey
n
Y

bk

k=1

π
2γβ k

!2(n+1−k)
≤

(Mf An )n+1
.
(n + 1)!

(1.16)

Taking logarithms gives
n

X
2
(n + 1 − k) log
n(n + 1)
k=1

bk
π
2γβ k

!
≤ −

log(n + 1) − log(e Mf An )
,
n

(1.17)

π
whenever | supp(µf )| = ∞.
and therefore lim inf n→∞ bn /n ≤ 2γβ

(c) Universal − 12 subleading deficit (regular and staggered) and Continuous Hahn sharpness:
π
(i) If | supp(µf )| = ∞ and bk = 2γβ
(k + δ0 + o(1)) as k → ∞ (with Rf < ∞), then necessarily

1
δ0 ≤ − .
2

(1.18)

More generally, for any period-2 staggered sequence with b2m = αeven (2m) + o(m) and
√
π
b2m−1 = αodd (2m − 1) + o(m) (αeven , αodd > 0), one has αeven αodd ≤ 2γβ
; if moreover
π
π
π
αeven = αodd = 2γβ with b2m = 2γβ (2m+δeven +o(1)) and b2m−1 = 2γβ (2m−1+δodd +o(1)),
then necessarily 12 (δeven + δodd ) ≤ − 12 . In particular, in the Wightman inner product
(γ = 12 ), pure linear growth bk = βπ k (δ0 = 0) and every conformal scaling family
p
bk = βπ k(k + 2∆ − 1) with ∆ > 0 (δ0 = ∆ − 12 > − 12 ) are forbidden for every bounded
p
observable, whereas the large-q SYK sequence bk = βπ k(k − 1) sits right at the boundary
δ0 = − 12 [1].
5


1+t
(ii) Conversely, for every f ∈ FPetz obeying a two-sided envelope cf cosh(γ log(1/t)) ≤ 2f
(t) ≤
Cf cosh(γ log(1/t)) on (0, 1] (which holds for every α-Wightman metric with Cf = 2,
Wightman with Cf = 1, every Harmonic–Wightman metric with Cf = 1, and every
f ′ (0+ ) < ∞ metric including Harmonic and Hiai–Kosaki f−1/2 with Cf = 1) and any
a, b > 0 with a + b < 12 , the scaled symmetric Continuous Hahn weight wa,b (x) =
|Γ(a + ix)Γ(b + ix)|2 (x = γβω
2π ) is realized by an explicit bounded CAR unitary involution
Og(f ) (O2 = 1) with thermal ratio bounded by
a,b

Rf (a, b) ≤ Cf RW (a, b),

RW (a, b) =

cos(π(a − b))
< ∞
cos(π(a + b))

(1.19)

(with exact equality Rf (a, b) = RW (a, b) for Wightman fW ) and exact Lanczos coefficients
(f )
(f )
π
π 2 4n(n+2a−1)2 (n+4a−2)
obeying bn = 2γβ
(n+(a+b−1)+O(n−1 )) (for a = b: (bn )2 = ( 2γβ
) (2n+4a−3)(2n+4a−1) ),
1
1
attaining δ0 = a + b − 1 ↑ − 2 as a + b ↑ 2 .
Theorem 1.4 (Three-Regime Power-Exponent Classification of FPetz and Exponential-Moment
Criterion). Every f ∈ FPetz belongs to exactly one of three nonempty regimes determined by
0 ≤ γf ≤ γ f ≤ 1:
(a) Phase I (γf ∈ (0, 1], exponentially confined): Every f ∈ FPetz with γf > 0 enforces finite
(f )
(f )
moments to all orders, λK ≤ γfπβ , and lim inf n→∞ bn /n ≤ 2γπf β (whenever | supp(µf )| = ∞)
for every bounded O = O∗ . Explicit envelopes (1.9) span the entire interval γ ∈ (0, 1] via:
α

1−α

branch fα (t) = t +t2
 the
√ α-Wightman
1
t at α = 2 );

(α ∈ (0, 12 ]): cf = 1, γ = α (Wightman fW (t) =

2
1
 the Loewner-monotone Harmonic–Wightman branch fs (t) = t−s +t
s−1 (s ∈ [ 2 , 1]): fs ∈
FPetz , cf = 12 , γ = s.

Characterization of the optimal endpoint γ = 1: Across all of FPetz , γf ≤ 1. By (1.3),
R1
2
f ′ (0+ ) := limt→0+ f (t)/t = 0 (1+λ)
2λ dσf (λ) ∈ [2, ∞]. The exponential envelope (1.9) holds
at γ = 1 with some cf > 0 if and only if f ′ (0+ ) < ∞, in which case γf = γ f = 1 with
π
sharp maximal constant cf = f ′ (01 + ) ≤ 21 and optimal ceilings 2β
(Lanczos) and βπ (Krylov).
2t
The minimal Harmonic metric fharm (t) = 1+t
uniquely minimizes f ′ (0+ ) = 2 (equivalently,
1
uniquely maximizes cf = 2 and uniquely minimizes f pointwise in FPetz ), whereas infinitely
many non-harmonic metrics also satisfy f ′ (0+ ) < ∞ (such as the Hiai–Kosaki power-difference
−1/2

−1)
mean f−1/2 (t) = 3(tt−3/2 −1
= t+√3tt+1 ∈ FPetz with f ′ (0+ ) = 3, cf = 13 [13]) and logarithmicboundary metrics (e.g. σf = dλ on [0, 1]) attain γf = γ f = 1 with f ′ (0+ ) = ∞.

(b) Phase II (γ f = 0, completely unconfined): The Standard (fstd (t) = 1+t
2 ), Wigner–Yanase
√

t−1
(fWY (t) = ( 1+2 t )2 ), and Kubo–Mori–Bogoliubov (fBKM (t) = log
t ) inner products all satisfy
γf = γ f = 0. For every f ∈ FPetz with γ f = 0 and every β > 0:

(i) For every Λ > 0, an explicit bounded CAR unitary involution Og (Og2 = 1) in ωβ achieves
(f )

(f )

exact bn = Λn (n ≥ 1), Kf (t) = sinh2 (Λt), and λK = 2Λ, while for the same (Og , ωβ )
every Phase I metric remains strictly confined by Theorem 1.2.
P
−βH ) = (1 − e−β )−1 < ∞)
(ii) For the quantum harmonic oscillator H = ∞
k=0 k|k⟩⟨k|√(Tr(e
P∞
and the explicit rank-2 star-graph operator O = k=1 πk6 (|0⟩⟨k| + |k⟩⟨0|) (∥O∥op = 1),
(f )

m2 = +∞ simultaneously for fstd , fWY , and fBKM , while every Phase I metric has all
moments finite.
(c) Phase III (0 = γf < γ f ≤ 1, oscillating Pick regime) and exact exponential-moment
equivalence: Phase III is nonempty: explicit discrete Hansen–Loewner probability measures
6


P
1
σf = ∞
k=1 pk δλk in (1.3) realize both (γf , γ f ) = (0, 1) (in Phase III) and (γf , γ f ) = ( 2 , 1)
π
(oscillating inside Phase I). Whenever γf < γ f , the general ceiling γf β (absent in Phase III)
and the exact-sech CAR saturation γ πβ from Theorem 1.2(c) strictly separate, leaving the
f

(f )

sharp universal λK in oscillating regimes open. Moreover, across all of FPetz ,


∗,
for every trace-class Gibbs state
ρ
and
bounded
O
=
O
β
R
γf > 0 ⇐⇒
;
there exists c > 0 such that R ec|ω| dµf (ω) < ∞
specifically, for every f ∈ FPetz with γf = 0 (both Phase II and Phase III), a constructive
Type
I trace-class Gibbs state and rank-2 bounded Hermitian operator (∥O∥op = 1) satisfy
R c|ω|
dµf (ω) = +∞ for every c > 0.
Re
Theorem 1.5 (Sharp Lacunary Breakdown of Pointwise/lim sup Lanczos Bounds Despite Uniform
Krylov Confinement). Let f ∈ FPetz be any symmetric Petz inner product (in particular any
Phase I metric, including Wightman and Harmonic), let β > 0, ε ∈ (0, 1), and let {g(n)}n≥1
be any prescribed positive sequence.
P There exists a constructive Type I trace-class Gibbs state
ρβ = Z −1 e−βH on ℓ2 (Z≥0 ) (H = ∞
k=0 ωk |k⟩⟨k| with ω0 = 0) and a constructive bounded rank-2
Hermitian operator
O = c0 |0⟩⟨0| +

∞
X


ck |0⟩⟨k| + |k⟩⟨0| ,

∥O∥op < 1,

Rf ≤ 1 + ε,

k=1

such that:
(f )

(a) b2m ≥ g(2m) for every m ≥ 1; in particular, setting g(n) = ng̃(n) implies lim supn→∞
(f )
bn /g̃(n) = +∞ for any positive sequence {g̃(n)}, refuting every pointwise or lim sup thermal
bound on bn ;
(f )

(f )

2

(b) b2m−1 ≤ 2−m for every m ≥ 1 (super-exponential decay, maintaining lim inf n→∞ bn /n = 0
and strict compliance with Theorem 1.3(b));
(c) Uniform global Krylov confinement: Kf (t) ≤ ε for all t ∈ R.

2

KMS–Petz Spectral Identity and Meixner–Pollaczek Analysis

We establish three foundational lemmas that drive all four main theorems.
Lemma 2.1 (Exact KMS–Petz Spectral Ratio Identity). Let (M, ω, τt ) be a (β, τt )-KMS system
(β > 0), let O = O∗ satisfy OΩ ∈ Dom(S) = Dom(∆1/2 ) with S(OΩ) = OΩ and 0 < ω(O2 ) :=
∥OΩ∥2 < ∞, and let f ∈ FPetz . Then the f -thermal spectral measure µf in (1.6) is an even Borel
probability measure on R, and
Z ∞
1 + e−β|ω|
ω(O2 )
dµ
(ω)
=
R
=
∈ [1, ∞).
(2.1)
f
f
−β|ω| )
⟨O, O⟩ω,f
−∞ 2f (e
In particular, if f satisfies the exponential envelope (1.9) with parameters (γ, cf ), then
Z ∞
Rf
cosh(γβω) dµf (ω) ≤
=: Mf < ∞.
cf
−∞

(2.2)

Proof. Because OΩ ∈ Dom(∆1/2 ) satisfies J∆1/2 OΩ = S(OΩ) = OΩ, where J is antiunitary
with J∆J = ∆−1 and hence JLJ = −L by (1.2), we obtain for every bounded real-valued Borel
function ψ on R:
Z
ψ(ω) dνO (ω) = ⟨OΩ | ψ(L) | OΩ⟩ = ⟨Jψ(L)OΩ | JOΩ⟩
R
Z
1/2
1/2
= ⟨ψ(−L)∆ OΩ | ∆ OΩ⟩ =
ψ(−ω) e−βω dνO (ω).
R

7


Thus dνO (−ω) = e−βω
by monotone convergence (truncating ψ ∧ M as
R dνO (ω) as measures;
R
M → ∞), the identity R ψ(ω) dνO (ω) = R ψ(−ω)e−βω dνO (ω) extends to every nonnegative Borel
function ψ : R → [0, ∞] (including the unbounded weight f (e−βω )). Using the Petz symmetry
tf (1/t) = f (t) at t = e−βω , we obtain for every bounded Borel h:
Z
Z
Z
h(−ω)f (e−βω ) dνO (ω) =
h(ω)f (eβω )e−βω dνO (ω) =
h(ω)f (e−βω ) dνO (ω),
R

R

R
−βω

βω

1+e
1+e
so µf is even. Furthermore, the kernel rf (ω) := 2f
is itself even because rf (−ω) = 2f
=
(e−βω )
(eβω )
eβω (e−βω +1)
2eβω f (e−βω )

−β|ω|

1+e
= rf (ω), so rf (ω) = 2f
. Integrating rf (ω) against dµf (ω) cancels f (e−βω )
(e−β|ω| )

identically (using ∥∆1/2 OΩ∥2 = ∥JOΩ∥2 = ∥OΩ∥2 = ω(O2 )):
Z

1
rf (ω) dµf (ω) =
⟨O, O⟩ω,f
R

∥OΩ∥2 + ∥∆1/2 OΩ∥2
1 + e−βω
ω(O2 )
dνO (ω) =
=
= Rf .
2
2 ⟨O, O⟩ω,f
⟨O, O⟩ω,f
R

Z

Finally, by (1.5), rf (ω) ≥ 1 for all ω ∈ R, whence Rf ≥ 1. Under (1.9) applied at t = e−β|ω| ∈ (0, 1],
we have rf (ω) ≥ cf cosh(γβ|ω|) = cf cosh(γβω), giving (2.2).
Lemma 2.2 (Meixner–Pollaczek Generating Function and Parseval Bound). Let {Pn (y)}n≥0
denote the orthonormal polynomials of the symmetric probability measure dµ∗ (y) = 12 sech( πy
2 ) dy,
determined by P0 (y) = 1, P1 (y) = y, and the recurrence
y Pn (y) = (n + 1) Pn+1 (y) + n Pn−1 (y)

(n ≥ 1).

(2.3)

Then:
(a) For every y ∈ R and every complex z with |z| < 1,
G(z; y) :=

∞
X

z n Pn (y) = (1 + z 2 )−1/2 exp(y arctan z),

(2.4)

n=0
1
where (1 + z 2 )−1/2 and arctan z = 2i
log 1+iz
1−iz take their principal branches on |z| < 1. In
particular, for every y ∈ R and s ≥ 0, setting z = i tanh s gives the pointwise convergent
expansion
∞
X
iys
e
= sech(s)
in tanhn (s) Pn (y).
(2.5)
n=0

(b) For every r ∈ (0, 1) and every y ∈ R, setting ρ(r) := π4 arctan r ∈ (0, 1),
∞
X
n=0

r

2n


cosh 2y Re arctan(reiθ )
dθ
|1 + r2 e2iθ |
−π

2
≤
K(r2 ) cosh 2y arctan r
π
h
 πy iρ(r)
 πy 
2
2
≤
K(r2 ) cosh
≤
K(r2 ) cosh
.
π
2
π
2

1
Pn (y) =
2π
2

Z π

(2.6)

2 )−1/2 exp(y arctan z) is holomorphic on the open unit disk |z| < 1,
Proof. (a) Since G(z; y) = (1 + zP
n
it has a convergent power series ∞
n=0 P̃n (y)z with P̃0 (y) = G(0; y) = 1 and P̃1 (y) = ∂z G(0; y) = y.
Logarithmic differentiation yields (1 + z 2 ) ∂z G(z; y) = (y − z) G(z; y). Equating coefficients of z n
(n ≥ 1) gives (n+1)P̃n+1 (y)+(n−1)P̃n−1 (y) = y P̃n (y)− P̃n−1 (y), i.e., (n+1)P̃n+1 (y)+nP̃n−1 (y) =
y P̃n (y), which matches (2.3) identically. Hence P̃n = Pn for all n ≥ 0. Since b∗n = n, the leading
coefficient of Pn (y) is κn = (n!)−1 ; at z = i tanh s (|z| = tanh s < 1), we have (1 + z 2 )−1/2 = cosh s
1
1−tanh s
and arctan(i tanh s) = 2i
log 1+tanh
s = is, establishing (2.5). Orthonormality of {Pn } with respect

8


1
to 12 sech( πy
2 ) dy is the standard Meixner–Pollaczek orthogonality relation at parameter λ = 2 ,
π
ϕ = 2 [15, Section 9.7] (and is verified exactly against the Euler secant moments E2k for n ≤ 7 in
Lean 4.36.0 and n ≤ 10 in Layer 1).
(b) Applying Parseval’s identity on the circle |z| = r < 1 to z 7→ G(z; y) yields

Z π
Z π
∞
X
exp 2y Re arctan(reiθ )
1
1
2n
2
iθ
2
r Pn (y) =
|G(re ; y)| dθ =
dθ.
2π −π
2π −π
|1 + r2 e2iθ |
n=0

Let u(θ) := 2 Re arctan(reiθ ). Since arctan(−z) = − arctan(z), shifting θ 7→ θ + π sends u(θ) 7→
−u(θ) while leaving |1 + r2 e2iθ | invariant; averaging over θ and θ + π replaces exp(yu(θ)) by
cosh(yu(θ)), proving the equality in (2.6).
iθ
Next, for w := 1+ire
, we have Re((1 + ireiθ )(1 + ire−iθ )) = 1 − r2 > 0, so Re w > 0 for
1−ireiθ
cos θ
2r
all θ ∈ [−π, π]. Because u(θ) = arg w, this gives |u(θ)| = | arctan( 2r1−r
2 )| ≤ arctan( 1−r 2 ) =
2 arctan r = π2 ρ(r) < π2 . Hence cosh(yu(θ)) ≤ cosh(2y arctan r) for all y ∈ R and θ ∈ [−π, π].
Furthermore, for any ρ ∈ (0, 1] and x ≥ 0, the function ψ(x) := log cosh(ρx) − ρ log cosh x
satisfies ψ(0) = 0 and ψ ′ (x) = ρ(tanh(ρx) − tanh x) ≤ 0, so cosh(ρx) ≤ (cosh x)ρ ≤ cosh x for
ρ(r) ≤ cosh( πy ).
all x ∈ R. Setting x = πy
ρ(r) gives cosh(2y arctan r) ≤ [cosh( πy
2 and ρ = q
2 )]
2
4r2
2
Finally, writing |1 + r2 e2iθ | = (1 + r2 ) 1 − (1+r
sin
θ
and
applying
Landen’s
transformation
2 )2
2r
2
2
K( 1+r
2 ) = (1 + r )K(r ) gives

1
2π

Z π


dθ
2
2r
2
=
K
= K(r2 ),
2
2
2
2iθ
π(1 + r )
1+r
π
−π |1 + r e |

completing the proof of (2.6).
Lemma 2.3 (Sharp Elementary
Elliptic Integral Bound). For every modulus k ∈ (0, 1) with
√
complementary modulus k ′ = 1 − k 2 ,


1
2(1 + k)
K(k) ≤ log
.
(2.7)
k
k′
R1
Proof. Substituting u = cos θ ∈ [0, 1] gives K(k) = 0 (1 − u2 )−1/2 (k ′2 + k 2 u2 )−1/2 du. Decomposing
u2 √
(1 − u2 )−1/2 = 1 + √1−u2 (1+
yields
1−u2 )
Z 1
0

 


du
1
k
1
1+k
√
,
= arcsinh ′ = log
k
k
k
k′
k ′2 + k 2 u2

u
while √k′2 +k
≤ k1 on [0, 1] yields
2 u2

Z 1
0

Z
u2 du
1 1
u du
√
√
√
√
√
≤
k 0
k ′2 + k 2 u2 1 − u2 (1 + 1 − u2 )
1 − u2 (1 + 1 − u2 )
p
i 1
1h
log 2
− log 1 + 1 − u2
.
=
=
k
k
0

Summing both pieces gives (2.7), matching K(k) = log(4/k ′ ) + o(1) as k → 1− in both leading and
additive terms.

3

Proof of Theorem 1.2: Universal Krylov Complexity Bounds

π|t|
πy
Proof of Theorem 1.2. Set y := 2γβ
π ω, so that γβω = 2 and ωt =R ±ys with s := 2γβ ≥ 0. Since
µf is even, Kf (−t) = Kf (t) and we may assume t ≥ 0. By (2.2), R cosh( πy
2 ) dµf (ω) ≤ Mf < ∞,
R 2k
(γβω)2k
so all moments m2k = R ω dµf (ω) are finite because (2k)! ≤ cosh(γβω).

9


Step 1: Polynomial truncation, Jensen sharpening, and L2 (µf ) density. For any
P
n
n
integer N ≥ 0, define the degree-≤ N polynomial QN (ω)P
:= sech(s) N
n=0 i tanh (s) Pn (y).
n
n
By (2.5), the pointwise remainder is eiωt − QN (ω) = sech(s) ∞
n=N +1 i tanh (s) Pn (y). Fix any
2
rP∈ (tanh s, 1) and set qr := (tanh s/r) ∈ [0, 1). Applying the Cauchy–Schwarz inequality to
∞
n tanh s n n
n=N +1 i ( r ) (r Pn (y)) yields, for every ω ∈ R,
eiωt − QN (ω)

2

≤ sech2 (s)

qrN +1
1 − qr

∞
X

r2n Pn (y)2 .

(3.1)

n=N +1

P
2n
2
Since P0 (y)2 = 1 is absent from the tail sum (N +1 ≥ 1), Lemma 2.2(b) gives ∞
n=N +1 r Pn (y) ≤
πy
2
2
ρ(r) − 1. Integrating against the probability measure dµ (ω) and applying Jensen’s
f
π K(r )[cosh( 2 )]
inequality to the concave function u 7→ uρ(r) (ρ(r) ∈ (0, 1)) together with (2.2) yields


Z
2
qrN +1 2 ρ(r)
2
iωt
iωt
2
2
distL2 (µf ) e , PN
≤
e − QN (ω) dµf (ω) ≤ sech (s)
M
K(r ) − 1 .
1 − qr π f
R
(3.2)
Since qr < 1, the right-hand side vanishes as N → ∞, proving directly that eiωt lies in the closed
Krylov subspace K = span{ω n : n ≥ 0} ⊂ L2 (µf ) for every t ∈ R.
Step 2: Layer-cake summation and midpoint optimization. Because eiωt ∈ K and {pn } is
an
basis of K (finite if | supp(µf )| <P
∞, countable otherwise), Parseval’s identity gives
P∞orthonormal
∞
2 = 1 and dist
iωt , P )2 =
2
(t)|
(e
|φ
2
n
N
L (µf )
n=0
n=N +1 |φn (t)| for every N ≥ 0. By Tonelli’s
theorem (finite-truncation identity in Lean 4: layer cake sum identity),
Kf (t) =

∞
X

∞
∞
X
X

n |φn (t)|2 =

n=1

|φn (t)|2 =

N =0 n=N +1

∞
X

distL2 (µf ) eiωt , PN

2

.

(3.3)

N =0

P∞

qr
Substituting (3.2) into (3.3) and summing N =0 qrN +1 = 1−q
gives (1.10). Setting q := tanh2 s ∈
r
q
2q
1−q
2
[0, 1) and choosing r = rs = 1+q
2 gives 1 − q = sech s, qr = 1+q , and 1 − qr = 1+q , whence
(Lean 4: midpoint factor identity)

sech2 (s) qr
q
= 2(1 + q)
= 2(1 + tanh2 s) sinh2 (s),
2
(1 − qr )
1−q
2

ρ(r )

s
establishing (1.11) (with Mf s ≤ Mf since Mf ≥ 1 and ρ(rs ) < 1). At k = rs2 = 1+tanh
, we have
2
√
p
2
2
2(1+k)
s
s
1 + k = 3+tanh
and k ′ = 3+tanh
= 2 3 + tanh2 s cosh s; substituting Lemma 2.3
2
2 cosh s , so
k′
into (1.11) gives (1.12).

Step 3: Higher moments and Krylov entropy. For any integer p ≥ 1, Tonelli’s theorem gives
P
(p)
p
p
iωt , P )2 (Lean 4: higher moment p2 layer cake).
Kf (t) = ∞
N
N =0 ((N + 1) − N ) distL2 (µf ) (e

Q
p−1
+p−1
p
p
p−1
Using (N + 1) − N ≤ p(N + 1)
≤ p j=1 (N + j) = p! N p−1
for all N ≥ 0 (Lean 4:

P∞
N +p−1 N
higher moment binomial dom for p = 2, 3) and N =0 p−1 qr = (1 − qr )−p , (3.2) gives
(p)
Kf (t)

p! qr
≤ sech (s)
(1 − qr )p+1
2


2 ρ(r)
2
M
K(r ) − 1 .
π f

2

(s) qr
Evaluating at r = rs yields sech
= 2(1 + tanh2 s)p tanh2 (s) cosh2p (s), establishing (1.13).
(1−qr )p+1
(f )

(f )

For SK (t), if K := Kf (t) = 0 then SK (t) = 0; if K > 0, non-negativity of the Kullback–Leibler
1
K n
divergence against the geometric distribution qgeom (n) = 1+K
( 1+K
) yields
(f )
SK (t)

≤ −

∞
X
n=0


1
|φn (t)| log qgeom (n) = log(1 + K) + K log 1 +
.
K
2

10


π|t|
As s = 2γβ
→ ∞, sinh2 (s) ∼ 14 e2s , cosh2p (s) ∼ 2−2p e2ps , and K(rs2 ) = O(s), yielding (1.14).

Step 4: Exact CAR saturation up to γ f and converse obstruction. Let A = CAR(L2 (R))
be the canonical anticommutation relations C ∗ -algebra generated by a(g) (antilinear in g) and
a∗ (g) (linear in g) with {a(g), a∗ (h)} = ⟨g, h⟩1, {a(g), a(h)} = 0, time evolution
τt (a(g)) = a(eiωt g),
R
and unique quasi-free β-KMS state ωβ determined by ωβ (a∗ (g)a(h)) = R g(ω)h(ω)(1 + eβω )−1 dω
R
and ωβ (a(g)a∗ (h)) = R g(ω)h(ω)(1 + e−βω )−1 dω [14]. For any g ∈ L2 (R) with ∥g∥2 = 1, the
Hermitian operator Og := a(g) + a∗ (g) satisfies Og2 = {a(g), a∗ (g)} = 1 (bounded self-adjoint
unitary involution, ∥Og ∥op = 1, ωβ (Og2 ) = 1) and

ωβ Og τt (Og ) =

Z 
R

eiωt
e−iωt
+
1 + e−βω
1 + eβω


|g(ω)|2 dω.

2

2|g(ω)|
Choosing |g(ω)|2 even yields dνOg (ω) = 1+e
−βω dω, and therefore, for every f ∈ FPetz ,
(g)

dµf (ω) =

1 2f (e−β|ω| )
|g(ω)|2 dω,
Zf (g) 1 + e−β|ω|

Zf (g) = ⟨Og , Og ⟩ωβ ,f .

(3.4)

π
Now let Λ ∈ (0, 2γπ β ). Because γ f = lim supt→0+ loglogf (t)
t , for any ε > 0 such that γ f + ε < 2Λβ
f

γ f +ε
there exists t0 ∈ (0, 1) with loglogf (t)
(since log t < 0). Hence
t ≤ γ f + ε on (0, t0 ], i.e., f (t) ≥ t
−β|ω|

1+e
1
rf (ω) = 2f
= O(e(γ f +ε)β|ω| ) as |ω| → ∞, so rf (ω) sech( πω
2Λ ) ∈ L (R). Setting
(e−β|ω| )

|g(ω)|2 :=

 πω 
1 + e−β|ω|
,
sech
CΛ,f 2f (e−β|ω| )
2Λ
1

(3.5)

with CΛ,f > 0 normalized so ∥g∥2 = 1, cancels the Petz factor in (3.4) identically and yields
(g)
(f )
1
dµf (ω) = 2Λ
sech( πω
2Λ ) dω. By Lemma 2.2(a), its exact Lanczos coefficients are bn = Λn (n ≥ 1)
(f )

and Kf (t) = sinh2 (Λt), achieving λK = 2Λ ↑ γ πβ .
f

(f )

Conversely, suppose a bounded O = O∗ in some (β, τt )-KMS state realized bn = Λn for all
n ≥ 1 with Λ > 2γπ β . Because the Euler secant moments m2k = Λ2k E2k satisfy Carleman’s
f
R
π
condition (having finite exponential moment ec|ω| dµ < ∞ for c < 2Λ
), the spectral measure
1
πω
π
is uniquely determined as dµf (ω) = 2Λ sech( 2Λ ) dω. Choose ε > 0 with γ f − ε > 2Λβ
. By
−βωm ↓ 0 (ω → +∞) with
definition of γ f = lim supt→0+ loglogf (t)
m
t , there exists a sequence tm = e
γ −ε

f (tm ) ≤ tmf = e−(γ f −ε)βωm . Because f is non-decreasing on (0, ∞), for every ω ∈ [ωm , ωm + 1]
we have f (e−βω ) ≤ f (e−βωm ) ≤ e−(γ f −ε)βωm , so rf (ω) ≥ 12 e(γ f −ε)βωm . Passing to a subsequence
with disjoint intervals [ωm , ωm + 1] gives
∞

Z
Rf =

 πω 
1
1 X 1 (γ f −ε)βωm − π (ωm +1)
rf (ω)
sech
e
= +∞,
dω ≥
e 2Λ
2Λ
2Λ
2Λ
2
R
m=1

contradicting Rf < ∞ from Lemma 2.1.
Table 1 illustrates Theorem 1.2 on both the UV-regulated Meixner–Pollaczek family and the
ρ(r )
interacting L = 5 mixed-field Ising chain [17]. The Jensen factor Mf s noticeably tightens the
short- and moderate-time bounds (e.g., reducing the Harmonic bound at β = 2.0, t = 0.5 from
1.4082 to 1.0004), the Harmonic Petz inner product tightens the β = 1.0, t = 2.0 bound by nearly
400× relative to Wightman, and the Gibbs entropy bound tracks SK (t) within 0.93% across all
t = 0.5 rows in Panel B.

11


Table 1: Layer-2 verification benchmarks for Theorem 1.2. Top (Panel A): 70-dps mpmath.iv
πy
certified values for the UV-regulated Meixner–Pollaczek family dµε (y) = 1+ε
2 sech((1 + ε) 2 ) dy
2 s
π
(RW = sec( 2(1+ε) ), exact K(t) = sinh ( 1+ε )). Bottom (Panel B): float64 exact diagonalization
and
(n ≤P64) for the interacting L = 5 mixed-field Ising chain H =
P4 reorthogonalizedPLanczos
5
5
2
j=1 Zj Zj+1 + 1.05
j=1 Xj + 0.5
j=1 Zj with center-site observable O = Z3 (O = 1).
Panel A: UV-regulated Meixner–Pollaczek family (70-dps mpmath.iv certified)
ε

s

RW

0.50
0.50
0.10
0.10
0.01

0.5
2.0
1.0
4.0
2.0

2.000000
2.000000
7.026674
7.026674
64.30119

Kexact Jensen UB (1.11) Elliptic UB (1.11) Elem. UB (1.12)
0.115288
3.115350
1.080742
359.6186
12.62429

0.662221
125.6356
28.98338
59518.38
5399.513

0.814529
127.0407
34.22338
59544.40
5665.570

1.272846
130.2842
39.24343
59565.37
5769.850

Panel B: Interacting L = 5 Mixed-Field Ising Chain (O = Z3 , float64 Lanczos n ≤ 64)

4

Inner product

β

t

Rf

Kexact (t)

Jensen UB (1.11)

SK (t)/SGibbs

Wightman (γ = 12 )
Wightman (γ = 21 )
Wightman (γ = 12 )
Harmonic (γ = 1)
Harmonic (γ = 1)
Harmonic (γ = 1)
Harmonic (γ = 1)

1.0
1.0
2.0
1.0
1.0
2.0
2.0

0.5
2.0
0.5
0.5
2.0
0.5
2.0

1.333392
1.333392
1.724712
1.582436
1.582436
2.183879
2.183879

0.594850
12.29125
0.236321
0.353223
8.136553
0.115678
2.404030

19.62155
1.4114 × 106
2.009733
5.012206
3578.129
1.000390
104.7110

1.0438/1.0534
2.9721/3.5485
0.6016/0.6032
0.7750/0.7769
2.8594/3.1554
0.3707/0.3716
1.8752/2.0611

Proof of Theorem 1.3: Heine–Hadamard Bound and the − 12
Deficit

Proof of Theorem 1.3. (a) For any n ≥ 1 and r ∈ (0, 1), non-negativity of Pj (y)2 and Lemma 2.2(b)
give
n
∞
 πy  X
 πy  X
2 −2n
2
−2n
r
K(r2 ).
sech
Pj (y) ≤ r
sech
r2j Pj (y)2 ≤
2
2
π
j=0

j=0

1
n
Choosing r2 = 1 − n+1
= n+1
∈ [ 12 , 1) yields r−2n = (1 + n1 )n < e for all n ≥ 1, establishing (1.15).
P
m (2m−1)!! z 2m , so P
At y = 0, (2.4) gives G(z; 0) = (1 + z 2 )−1/2 = ∞
2m+1 (0) = 0 and
m=0 (−1)
(2m)!!

P
2
(2m−1)!!
n
1
P2m (0)2 = (2m)!!
= πm
+ O(m−2 ) by Wallis’s product; hence j=0 Pj (0)2 = π1 log n + O(1),
1
e
while An = 2e
π K(1 − n+1 ) = π log n + O(1).
R
2γβ
πy
(b) Rescale to y = 2γβ
π ω, so that b̃k :=
π bk and µ̃ obeys R cosh( 2 ) dµ̃(y) ≤ Mf . Let
Hn (µ̃) := (m̃i+j )0≤i,j≤n be the (n + 1) × (n + 1) Hankel moment matrix of µ̃. By Gram–Schmidt
orthogonalization of {1, y, . . . , y n } in L2 (µ̃), the monic orthogonal polynomials πj (y) = y j + . . .
Q
satisfy ∥πj ∥2L2 (µ̃) = jk=1 b̃2k , whence

det Hn (µ̃) =

n
Y

∥πj ∥2L2 (µ̃)

j=0

n
Y
2(n+1−k)
=
b̃k
.
k=1

By Heine’s integral identity (expanding det(yij+k ) via multilinearity and symmetrizing over all
(n + 1)! permutations of (y0 , . . . , yn )),
Z
Y
1
det Hn (µ̃) =
(yj − yi )2 dµ̃(y0 ) · · · dµ̃(yn ).
(n + 1)! Rn+1
0≤i<j≤n

Since the orthonormal Meixner–Pollaczek polynomials Pj (y) have leading coefficients κj = (j!)−1 =
12


Qj

k=1 k

Qn

−1 , column operations give det(P (y ))
j i 0≤i,j≤n = (
n
Y
k=1

b̃k
k

!2(n+1−k)

1
=
(n + 1)!

Z
Rn+1


k=1 k

−(n+1−k) )

Q

0≤i<j≤n (yj − yi ), so


2
det Pj (yi ) 0≤i,j≤n dµ̃(y0 ) · · · dµ̃(yn ).

q
Applying Hadamard’s determinant inequality to the rows of Mij := sech( πy2 i ) Pj (yi ) and using
part (a) yields


n
n
n


X
Y
Y

2
πyi
sech πyi
= (det M )2 ≤
Pj (yi )2  ≤ An+1
det(Pj (yi ))
sech
n .
2
2
i=0

i=0

j=0

Q
Multiplying by ni=0 cosh( πy2 i ) and integrating against dµ̃(y0 ) · · · dµ̃(yn ) establishes
P (1.16). Using
(n + 1)! ≥ ((n + 1)/e)n+1 , taking logarithms, and dividing by n(n + 1) = nk=1 2(n + 1 − k)
(Lean 4: triangular weight sum) yields (1.17). If b̃k /k ≥ 1 + η (η > 0) for all k ≥ k0 , the
left-hand side of (1.17) has lim inf ≥ log(1 + η) > 0 while the right-hand side tends to 0, proving
lim inf n→∞ b̃n /n ≤ 1.
(c)(i) For a period-2 staggered sequence with rescaled slopes α̃even := 2γβ
π αeven > 0 and α̃odd :=
2γβ
1
−1 ) in the triangular
π αodd > 0, even and odd indices each carry asymptotic weight 2 + O(n √
average (1.17), so the left-hand side converges to 12 log α̃even + 12 log α̃odd = log α̃even α̃odd , forcing
√
α̃even α̃odd ≤ 1. Now suppose α̃even = α̃odd = 1 with b̃2m = 2m + δeven + o(1) and b̃2m−1 =
2m − 1 + δodd + o(1) (recovering the regular case when δeven = δodd = δ0 ). For any ε > 0 and all
sufficiently large k ≥ k1 , log(b̃k /k) ≥ (δk mod 2 − 2ε)/k. Summing separately over even and odd
k ∈ [k1 , n] (each harmonic sum contributing 12 log n + O(1)) gives
n
X
k=k1

2(n + 1 − k)

δk mod 2 − 2ε
= (δeven + δodd − 4ε) n log n + O(n).
k

Dividing by n(n + 1) and comparing with (1.17) (where log An = O(log log n)) gives (δeven + δodd −
4ε) logn n + O( n1 ) ≤ − logn n + O( log nlog n ). Multiplying by n/ log n, letting n → ∞, and then ε ↓ 0
yields 12 (δeven + δodd ) ≤ − 12 (and hence δ0 ≤ − 21 ).
(c)(ii) Sharpness via symmetric Continuous Hahn weights and Barnes’ identity. Fix a, b > 0 with
−1
a + b < 12 , and consider the probability density dµa,b (x) = Za,b
|Γ(a + ix)Γ(b + ix)|2 dx on R (with
aξ

e
ξ
ω = 4π
β x, y = 4x). Define F (ξ) := (1+eξ )a+b for ξ ∈ R. Substituting u = e in the Euler Beta
integral gives its exact Fourier transform:
Z ∞
Z ∞
Γ(a + ix)Γ(b − ix)
Fb(x) :=
eixξ F (ξ) dξ =
ua+ix−1 (1 + u)−(a+b) du =
.
Γ(a + b)
−∞
0

Since |Γ(b − ix)| = |Γ(b + ix)|, Plancherel’s theorem ∥Fb∥22 = 2π∥F ∥22 immediately proves Barnes’
First Lemma [16]:
Z ∞
Z ∞
Γ(2a)Γ(2b)Γ(a + b)2
u2a−1 du
2
2
Za,b =
|Γ(a + ix)Γ(b + ix)| dx = 2π Γ(a + b)
=
2π
.
Γ(2a + 2b)
(1 + u)2a+2b
−∞
0
Next, F (ξ) is holomorphic in the horizontal strip | Im ξ| < π and decays exponentially as | Re ξ| → ∞
(|F (σ + iθ)| = O(eaσ ) as σ → −∞ and O(e−bσ ) as σ → +∞, uniformly on compact subsets of
|θ| < π). Hence Cauchy’s theorem with vanishing vertical edges gives, for every θ ∈ (−π, π),
Z ∞
eixξ F (ξ + iθ) dξ = eθx Fb(x).
−∞

13


Plancherel’s theorem therefore yields
Z ∞
Z ∞
Z ∞
2θx b
2
2
e |F (x)| dx = 2π
|F (ξ + iθ)| dξ = 2π
−∞

−∞

0

u2a−1
du.
|1 + ueiθ |2(a+b)

For every u > 0 and θ ∈ (−π, π), we have the uniform lower bound |1 + ueiθ | ≥ |1 − u|, so
the integrand on the right-hand side is dominated by the integrable function u2a−1 |1 − u|−2(a+b)
(integrable at u = 1 since 2(a + b) < 1, at u = 0 since 2a > 0, and at u = ∞ since 2b > 0). Passing
to the limit θ ↑ π (by monotone convergence on x ≥ 0 and dominated convergence on x < 0, and
by dominated convergence on the right-hand side; symmetrically for θ ↓ −π) gives
Z ∞
Z ∞
u2a−1
2
b
cosh(2πx) |F (x)| dx = 2π
du.
|1 − u|2a+2b
−∞
0
Splitting at u = 1 and substituting v = 1/u on (1, ∞) evaluates the integral as 2π[B(2a, 1 −
2a − 2b) + B(2b, 1 − 2a − 2b)]. Dividing by 2πB(2a, 2b) and applying Euler’s reflection formula
Γ(z)Γ(1 − z) = π/ sin(πz) gives
Γ(2a + 2b)Γ(1 − 2a − 2b) Γ(2a + 2b)Γ(1 − 2a − 2b)
+
Γ(2b)Γ(1 − 2b)
Γ(2a)Γ(1 − 2a)
sin(2πb) + sin(2πa)
cos(π(a − b))
=
=
,
sin(2π(a + b))
cos(π(a + b))

RW (a, b) =

proving the exact formula RW (a, b) = cos(π(a − b))/ cos(π(a + b)) in (1.19). Now let f ∈ FPetz obey
1+t
a two-sided envelope cf cosh(γ log(1/t)) ≤ 2f
(t) ≤ Cf cosh(γ log(1/t)) on (0, 1] (for α-Wightman,
−α
α
α
1−α
1−2α
2α
(t + t )(t + t
) = 1+t
+ t + t ≥ 1 + t gives Cf = 2, and Cf = 1 at α = 12 ; for
Harmonic–Wightman, 2f1+t
= 12 (cosh(s log(1/t)) + cosh((1 − s) log(1/t))) ≤ cosh(s log(1/t)) gives
s (t)
1+cosh(log(1/t))
2t
1+t
Cf = 1; and for every f ∈ FPetz with f ′ (0+ ) < ∞, f (t) ≥ 1+t
gives 2f
≤
2
(t) ≤
2π
cosh(log(1/t)), hence Cf = 1). Scaling ω = γβ
x (so γβω = 2πx and y = 2γβ
π ω = 4x) and setting
(f )

|ga,b (ω)|2 ∝ rf (ω)|Γ(a + ix)Γ(b + ix)|2 in (3.4) produces a finite-L1 test function because
Z
Z
cos(π(a − b))
Rf (a, b) =
rf (ω) dµa,b (x) ≤ Cf
cosh(2πx) dµa,b (x) = Cf
< ∞,
cos(π(a
+ b))
R
R
with equality for Wightman (Cf = cf = 1), realizing dµa,b via the bounded CAR unitary
involution Og(f ) (O2 = 1). Finally, the monic symmetric Continuous Hahn orthogonal polynomials
a,b

pn (x; a, b, a, b) have exact recurrence [15, Section 9.4]
2
(x) 2
(b(y)
n ) = 16 (bn ) =

16 n (n + 2a − 1)(n + 2b − 1)(n + a + b − 1)2 (n + 2a + 2b − 2)
.
(2n + 2a + 2b − 3)(2n + 2a + 2b − 2)2 (2n + 2a + 2b − 1)

(4.1)

For a = b ∈ (0, 41 ), the factor (2n + 4a − 2)2 = 4(n + 2a − 1)2 cancels cleanly (Lean 4:
continuous hahn equal param reduce), giving
2
(b(y)
n ) =

4n(n + 2a − 1)2 (n + 4a − 2)
(2n + 4a − 3)(2n + 4a − 1)

(n ≥ 1),
(y)

2

16a
where at n = 1 the factor (4a − 1) cancels identically leaving (b1 )2 = 4a+1
> 0 (Lean 4:
continuous hahn n1 cancel). The identity (Lean 4: continuous hahn subleading exact)
2
2
(b(y)
n ) − (n + 2a − 1) = −

(n + 2a − 1)2 (4a − 3)(4a − 1)
< 0
(2n + 4a − 3)(2n + 4a − 1)

(∀ n ≥ 2)

(y)

shows directly that bn = n + (2a − 1) + O(n−1 ). Expanding (4.1) for general a, b > 0 (a + b < 21 )
(y)

yields bn = n + (a + b − 1) + O(n−1 ), attaining δ0 = a + b − 1 ↑ − 12 as a + b ↑ 12 .

14


Table 2: Layer-2 verification benchmarksP
for Theorem 1.3. Top: weighted Meixner–Pollaczek
Christoffel–Darboux diagonal Dn (0, 0) := nj=0 Pj (0)2 and 150-point numerical grid maxima on
1
[0, 2n+5] compared against the 70-dps mpmath.iv-certified bound An = 2e
π K(1 − n+1 ). Bottom:
1
symmetric Continuous Hahn family approaching δ0 = − 2 , verifying (1.19) to < 4 × 10−45 against
desingularized quadrature and independently recovering b1 , . . . , b4 from first-principles 55-dps
moment quadrature to < 7 × 10−56 .
Panel A: Weighted Christoffel–Darboux kernel (Theorem 1.3(a))
n
1
2
5
10
20
40

Dn (0, 0) Grid max ([0, 2n+5]) An (70-dps iv)
1.00000000
1.25000000
1.39062500
1.62361145
1.82238934
2.03160764

An /Dn (0, 0)

Bound

2.9172
2.5053
2.5725
2.4748
2.4807
2.4925

Holds
Holds
Holds
Holds
Holds
Holds

|Rquad − RW | maxn≤4 |bquad
− bn |
n

LHS / RHS (n = 12)

1.00000000
1.25000000
1.39062500
1.62361145
1.82238934
2.03160764

2.91721115
3.13165124
3.57740938
4.01811731
4.52085712
5.06373337

Panel B: Continuous Hahn exact sharpness family (Theorem 1.3(c))
(a, b)
(0.10, 0.20)
(0.20, 0.20)
(0.10, 0.35)
(0.24, 0.24)

5

δ0
−0.70
−0.60
−0.55
−0.52

RW (a, b) exact
1.6180339887 (φ)
3.2360679775 (2φ)
4.5201470213
15.9259711099

−47

9.9 × 10
1.2 × 10−45
1.8 × 10−45
3.5 × 10−45

−56

3.1 × 10
9.36 × 10−22 < 8.93
−56
6.0 × 10
4.22 × 10−16 < 7.32 × 104
−56
6.9 × 10
3.66 × 10−16 < 5.64 × 106
6.8 × 10−56 7.77 × 10−13 < 7.27 × 1013

Proof of Theorem 1.4: Three-Regime Petz Classification

2t
Proof of Theorem 1.4. By (1.5), t ≤ 1+t
≤ f (t) ≤ 1+t
2 ≤ 1 on (0, 1], so 0 ≤ γf ≤ γ f ≤ 1,
partitioning FPetz into the three disjoint regimes γf > 0 (Phase I), γ f = 0 (Phase II), and
0 = γf < γ f ≤ 1 (Phase III).

(a) Phase I (γf ∈ (0, 1]), explicit continuum, and the γf = 1 Loewner face. If γf > 0,
1+t
then for every γ ∈ (0, γf ) there exists Cγ ≥ 1 such that f (t) ≤ Cγ tγ on (0, 1], giving 2f
(t) ≥
1
2Cγ cosh(γ log(1/t)). Applying Theorems 1.2–1.3 and letting γ ↑ γf establishes all Phase I ceilings.
α

1−α

On the α-Wightman branch fα (t) = t +t2
(α ∈ (0, 12 ]), setting x := tα and y := t1−α
(0 < y ≤ x ≤ 1, xy = t) gives 2x(1 + xy) − (x + y)(1 + x2 ) = (x − y)(1 − x2 ) ≥ 0 (Lean 4:
alpha wightman envelope nonneg), yielding (1.9) with cf = 1, γ = α. On the Harmonic–
2
1
iθ ∈ C
Wightman branch fs (t) = t−s +t
+
s−1 (s ∈ [ 2 , 1]), fs (1) = 1, tfs (1/t) = fs (t), and for z = ρe
(θ ∈ (0, π)),


1
1
Im
= − ρ−s sin(sθ) + ρs−1 sin((1 − s)θ) < 0,
fs (z)
2
so Im fs (z) > 0 on C+ ; hence fs ∈ FPetz by Loewner’s theorem [12]. Writing u := ts and v := t1−s
(uv = t) gives (Lean 4: harmonic wightman envelope lower)
1+t
(1 + uv)(u−1 + v −1 )
(u−1 + u) + (v −1 + v)
=
=
2fs (t)
4
4
cosh(s log(1/t)) + cosh((1 − s) log(1/t))
1
1
=
≥ cosh(s log(1/t)) + ,
2
2
2
establishing (1.9) with cf = 12 and γ = s.
For the optimal endpoint γ = 1, monotone convergence on (1.3) as t ↓ 0 yields


Z 1
Z 1
f (t)
1+λ 1
(1 + λ)2
′ +
f (0 ) = lim
=
+ 1 dσf (λ) =
dσf (λ) ∈ [2, ∞].
2
λ
2λ
t→0+ t
0
0

15


If f ′ (0+ ) < ∞, concavity of f with f (0+ ) = 0 implies 1 ≤ f (t)/t ≤ f ′ (0+ ) on (0, 1] (hence
γf = γ f = 1), and because 1 ≥ t on (0, 1],

1+t
1+t
t−1 + 1
t−1 + t
1
≥
=
≥
= ′ + cosh log(1/t) ,
′
+
′
+
′
+
2f (t)
2f (0 )t
2f (0 )
2f (0 )
f (0 )
establishing (1.9) at γ = 1 with cf = 1/f ′ (0+ ). Conversely, if (1.9) holds at γ = 1 with some cf > 0,
1+t
′ +
′ +
then f (t)/t ≤ c (1+t
2 ) on (0, 1], whence f (0 ) = limt→0+ f (t)/t ≤ 1/cf < ∞ and cf ≤ 1/f (0 ) is
f

2

2

(1−λ)
sharp. Moreover, because (1+λ)
≥ 0 on (0, 1] with equality if and only if λ = 1 (Lean 4:
2λ −2 =
2λ
′
petz loewner minimal deriv), we have f (0+ ) ≥ 2 with equality if and only if σf = δ1 , i.e.,
−1/2

−1)
f = fharm . For the Hiai–Kosaki power-difference mean f−1/2 (t) = 3(tt−3/2 −1
= t+√3tt+1 ∈ FPetz [13],
√
′
f−1/2
(0+ ) = 3, and setting s = t ∈ (0, 1] yields (1 + s2 )(s2 + s + 1) − (s4 + 1) = s(s + 1)2 > 0
(Lean 4: hiai kosaki gamma1 envelope), confirming (1.9) with γ = 1 and cf = f ′ (01 + ) = 13 . By

contrast, the uniform Loewner measure dσf (λ) = dλ on [0, 1] gives f (t) = 12 t log(1/t) + O(t) as
t → 0+ , attaining γf = γ f = 1 with f ′ (0+ ) = ∞.
(b) Phase II (γ f = 0, completely unconfined). For fstd and fWY , f (0+ ) > 0; for fBKM (t) =
log fBKM (t)
1−t
→ 0.
log t
log(1/t) ,

Part (i) follows directly from Step 4 of Theorem 1.2: since γ f = 0, for
π

− 4Λ |ω|
π
any Λ > 0 choosing ε = 4Λβ
gives rf (ω) sech( πω
) ∈ L1 (R), so the CAR unitary
2Λ ) = O(e
(f )

involution Og in (3.5) yields exact bn = Λn and Kf (t) = sinh2 (Λt), while any Phase
P I metric
remains confined for the same (Og , ωβ ). For part (ii), on √
H = ℓ2 (Z≥0 ) with H = ∞
k=0 k|k⟩⟨k|
P∞
6
−β
−β
−βk
−1
(Z = (1 − e ) < ∞, pk = (1 − e )e
) and O = k=1 πk (|0⟩⟨k| + |k⟩⟨0|) (rank 2, ∥O∥op = 1),
P∞ 2 (f )
12p0 P∞
−βk ), which diverges linearly
the unnormalized second moment
k=1 f (e
Pis −1 k=1 k Wk = π2
for fstd , fWY and harmonically ( k = ∞) for fBKM , while converging to all orders for every
Phase I metric.
(c) Phase III (0 = γf < γ f ≤ 1) and exact exponential-moment equivalence. To prove
2
2
nonemptiness of Phase III,
set Bm := 2m , Am := 2m +m , λm := e−Am ∈ (0, 1),
pm :=
P
Pand
∞
−Bm ), and define f
Zp−1 e−Bm (m ≥ 1, Zp = ∞
e
∈
F
by
(1.3)
with
σ
=
p
osc
Petz
m=1
m=1 m δλm .
1+λk
1
Since 2 ∈ ( 2 , 1):
λm
 At t = λm = e−Am , the k = m term alone gives fosc (λm ) ≥ p2m · 2λ
= 4Z1 p e−Bm , so
m
B +log(4Z )
log fosc (λm )
≤ m Am p = 2−m + o(1) → 0, proving γfosc = 0.
log λm
m
 At t = sm := e−Bm+1 (note λm+1 ≪ sm ≪ λm ), for k ≤ m we have sms+λ
= eAm −Bm+1
≤ λsm
m
k
P
sm
2 −Bm+1
and 1+λk sm ≤ sm , while for k ≥ m + 1 each kernel is ≤ 2 and k≥m+1 pk ≤ Zp e
. Thus

fosc (sm )
−Am −O(1)
fosc (sm ) ≤ (eAm + 1 + 4/Zp )e−Bm+1 , so loglog
= 1 − 2−m−1 − o(1) → 1,
≥ Bm+1B
sm
m+1
proving γ fosc = 1.
k

Similarly, choosing λk = e−Ak with Ak := 22 (Ak+1 = A2k ) and pk = Zq−1 e−Ak /2 yields f ∈ FPetz
oscillating inside Phase I with (γf , γ f ) = ( 12 , 1): for any t = e−X ∈ [λm+1 , λm ) (Am < X ≤ Am+1 ),
splitting the Loewner sum into k ≤ m (pk t/λk ≤ Zq−1 e(Ak −Am )/2 t1/2 ) and k ≥ m + 1 (pk ≤
1/2

Zq−1 e−(Ak −Am+1 )/2 t1/2 ) gives f (t) ≤ (4/Zq + 1)t1/2 uniformly on (0, 1], while f (λm ) ≥ 4Z1 q λm

forces γf = 21 and f (e−Am+1 /2 ) ≤ (2Zq−1 eAm /2 + 2Zq−1 + 1)e−Am+1 /2 forces γ f = 1.
Finally, we prove the exact equivalence
for finite exponential moments across all of FPetz . If
R
γf > 0, choosing any γ ∈ (0, γf ) gives R eγβ|ω| dµf (ω) ≤ 2Mf < ∞ for every bounded O = O∗ in
every (β, τt )-KMS state by Lemma 2.1. Conversely, suppose γf = 0 (either Phase II or Phase III).
2
m)
Then for each integer m ≥ 1 there exists tm = e−βEm ∈ (0, e−βm ) with loglogf (t
≤ m12 , i.e.,
tm
2

f (e−βEm ) ≥ e−βEm /m and
Em > m2 . Passing to a strictly increasingPsubsequence {Em }m≥1
P∞
2
−βEm < ∞) and
with Em ≥ m , let H = m=0 Em |m⟩⟨m| (E0 := 0; clearly Z = 1 + ∞
m=1 e
16


Table 3: Three-regime classification of symmetric Petz operator-monotone thermal inner products
(Theorem 1.4). Phase I envelopes (including Hiai–Kosaki f−1/2 ) and the Phase III oscillating (0, 1)
witness are verified in Layer 2; algebraic identities are formalized in Lean 4.36.0.
Petz inner product
Standard (anticommutator)
Wigner–Yanase
Kubo–Mori–Bogoliubov
Oscillating Pick fosc

Regime

1+t
2
√
1+ t 2
( 2 )
t−1
P log t

II (unconfined)
II (unconfined)
II (unconfined)
III (oscillating)

(0, 0)
(0, 0)
(0, 0)
(0, 1)

n/a
∞
∞
n/a
∞
∞
n/a
∞
∞
n/a no exp. mom. open (CAR ≤ πβ )

I (confined)
I (confined)
I (confined)
I (γ = 1 face)
I (min. f , max cf )

(α, α)
( 12 , 12 )
(s, s)
(1, 1)
(1, 1)

1
1

pk Lλk (t)

α-Wightman (α ∈ (0, 21 ))
Wightman (KMS-symmetric)
Harmonic–Wightman (s ∈ ( 12 , 1))
Hiai–Kosaki (p = − 12 )
Harmonic (minimal Petz)

tα +t1−α
√2

t

2
t−s +ts−1
3t
√
t+ t+1
2t
1+t

(γf , γ f ) cf

lim inf bn /n

(f )

f (t)

π
2αβ
π
β
π
2sβ
π
2β
π
2β

1
2
1
3
1
2

λK

π
αβ
2π
β
π
sβ
π
β
π
β

P∞ √6
O =
m=1 πm (|0⟩⟨m| + |m⟩⟨0|) (rank 2, ∥O∥op = 1). For any c > 0, choosing m0 so that
β/m2 ≤ c/2 for all m ≥ m0 yields
Z
2
∞
∞
X
6
6 X e(c/2)m
ec|ω| dµf (ω) ∝
ecEm f (e−βEm ) 2 2 ≥ 2
= +∞.
π m
π m=m
m2
R
m=1

6

0

Proof of Theorem 1.5: Sharp Lacunary Breakdown

Proof of Theorem 1.5. Fix any f ∈ FPetz , β > 0, ε ∈ (0, 1), and any positive
{g(n)}n≥1 .
P∞ wsequence
k
We construct a discrete symmetric
probability measure µ = w0 δ0 + k=1 2 (δωk + δ−ωk ) (0 <
P
ω1 < ω 2 < . . . , w 0 = 1 − ∞
w
>
0) satisfying parts (a)–(c), and then realize µ exactly as µf
k=1 k
for a rank-2 bounded Hermitian operator on a trace-class Gibbs state.
Step 1: Variational bounds on ∥π2m−1 ∥2 and ∥π2m ∥2 . The monic orthogonal polynomiR
als πn (ω) = ω n + . . . of µ satisfy b2n = ∥πn ∥2L2 (µ) /∥πn−1 ∥2L2 (µ) and ∥πn ∥2L2 (µ) = inf{ q 2 dµ :
q monic, deg q = n}.
Q
2
Upper bound on ∥π2m−1 ∥2 : Taking the monic odd trial polynomial q2m−1 (ω) := ω m−1
j=1 (ω −
2
ωj ), which vanishes on Sm−1 := {0, ±ω1 , . . . , ±ωm−1 }, yields
∥π2m−1 ∥2 ≤

Z

2
q2m−1 (ω)2 dµ(ω) = wm ωm
Pm +

R

∞
X
k=m+1

wk ωk2

m−1
Y

(ωk2 − ωj2 )2 ,

(6.1)

j=1

Qm−1

2 − ω 2 )2 > 0 (empty product = 1 for m = 1).
where Pm := j=1 (ωm
j
Lower bound on ∥π2m ∥2 : For any monic polynomial q of degree
2m, Lagrange
interpolation on
P
Q

the 2m + 1Qdistinct nodes Sm = {0, ±ω1 , . . . , ±ωm } gives 1 = x∈Sm q(x)/ y∈Sm \{x} (x − y). Writing λx := y∈Sm \{x} |x − y| and applying Cauchy–Schwarz (Lean 4: cauchy schwarz finite sum)
yields
!
!
!
X
X
X
1
1
2
2
1 ≤
µ({x})q(x)
≤ ∥q∥L2 (µ)
.
µ({x}) λ2x
µ({x}) λ2x
x∈Sm
x∈Sm
x∈Sm
Qm
Q
2
2
2
2
Evaluating λ0 = j=1 ωj and λ±ωk = 2ωk j∈{1,...,m}\{k} |ωk − ωj | and combining the symmetric
±ωk terms gives
−1

1
2
+ Dm
,
∥π2m ∥ ≥
4 P
wm ωm
m
(6.2)
m−1
X
1
1
Q
Q
Dm :=
.
4 +
w0 m
wk ωk4 j∈{1,...,m}\{k} (ωk2 − ωj2 )2
j=1 ωj
k=1

17


Step 2: Lebesgue-function bound on K(t). For m = 0, the constant trial polynomial
Q0 (ω) ≡ 1 gives a remainder eiωt − Q0 (ω) that
vanishes at ω = 0 and satisfies |eiωt − 1|2 ≤ 4, so
P
∞
distL2 (µ) (eiωt , P1 )2 ≤ distL2 (µ) (eiωt , P0 )2 ≤ 4 k=1 wk . For each m ≥ 1, let Q2m,t (ω) ∈ P2m be the
unique Lagrange interpolant of ω 7→ eiωt on Sm . Since |eixt | = 1 on Sm , |Q2m,t (ω)| ≤ Λm (ω) :=
P
Q
|ω−y|
iωt − Q
2m,t (ω) = 0 on Sm . Hence, for every
x∈Sm
y∈Sm \{x} |x−y| uniformly in t ∈ R, while e
t ∈ R and every m ≥ 1,
distL2 (µ) e

iωt

, P2m+1

2

iωt

≤ distL2 (µ) e

, P2m

2

≤

∞
X

2
wk 1 + Λm (ωk ) .

(6.3)

k=m+1

Step 3: Recursive parameter choice and exact cancellation. Set η := min(ε, 41 ) and choose
(ωm , wm ) recursively for m = 1, 2, . . . :

 Pick ωm ≥ max 2g(2m), 2ωm−1 , 2m (with ω0 := 1).
 Replace w0−1 by 2 inside Dm in (6.2) to define an explicit upper majorant Dm depending only
on ω1 , . . . , ωm and w1 , . . . , wm−1 .
 Pick wm > 0 sufficiently small that simultaneously:
P∞
P∞
η
η
1
1
(i) wm cosh(βωm ) ≤ 16·2
m , ensuring
k=1 wk ≤ 16 < 2 (so w0 > 2 ) and
k=1 wk cosh(βωk ) ≤
η
;
16
1
4
4 P D ≤ 1 (so ∥π
2
(ii) wm ωm
m m
2m ∥ ≥ 2 wm ωm Pm );
4j−2
1
(iii) for every 1 ≤ j < m, wm ωm
≤ 2m−j
wj ωj2 Pj (so ∥π2j−1 ∥2 ≤ 2wj ωj2 Pj );
η
(iv) for every 1 ≤ j < m, wm (1 + Λj (ωm ))2 ≤ 4·2m
·m ;
2

1
2 P ≤ 2−2m ∥π
4
2
(v) 2wm ωm
m
2m−2 ∥ (using the lower bound 2 wm−1 ωm−1 Pm−1 from (ii) for m ≥ 2
2
−2
and 2w1 ω1 ≤ 2 for m = 1).

Combining (ii) and (iii), the strictly positive factor wm Pm cancels identically:
b22m =

1
4
2
ωm
∥π2m ∥2
2 wm ωm Pm
≥
=
≥ g(2m)2
2 P
∥π2m−1 ∥2
2 wm ωm
4
m

(∀ m ≥ 1),

proving part (a) (Lean 4: lacunary ratio cancellation). From (iii) and (v), we obtain b22m−1 =
2 P /∥π
2
−2m2 , so b
−m2 for every m ≥ 1, proving
∥π2m−1 ∥2 /∥π2m−2 ∥2 ≤ 2wm ωm
m
2m−2 ∥ ≤ 2
2m−1 ≤ 2
part
the layer-cake identity (3.3) over
∈ {0, 1} (which contributes at most
P (b). Summing
P∞ NP
∞
η
η
2
8 ∞
w
≤
)
and
N
≥
2
(contributing
at
most
2
k=1 k
m=1
k=m+1 wk (1 + Λm (ωk )) ≤ 2 by (iv))
2
gives K(t) ≤ η ≤ ε uniformly for all t ∈ R, proving part (c).
2
Step
H :=
P∞ 4: Explicit Type I trace-class kGibbs realization.
P∞ −βωOn H = ℓ (Z≥0 ), define
1
k
ω
|k⟩⟨k|
(ω
:=
0).
Since
ω
≥
2
,
Z
=
1
+
e
<
∞.
Fix
c
:=
and
set
0
0
k
k=0 k q
k=1
2
wk
−βω
−βω
k
k
ck := c0 2 w f (e−βωk ) (k ≥ 1). By (1.5), f (e
) ≥ e
, so condition (i) and w0 > 12
0
P∞ 2
η
1 P∞
1
give ∥v∥2 :=
k=1 ck ≤ 2
k=1 wk cosh(βωk ) ≤q32 < 4 . The rank-2 self-adjoint operator
√
O := c0 |0⟩⟨0| + |0⟩⟨v| + |v⟩⟨0| has ∥O∥op = 12 ( 12 + 14 + 4∥v∥2 ) < 1+4 5 < 1 and induces µf = µ
−βωk 2

)
k)
identically. Finally, since rf (ωk )P≤ (1+e
= 1+cosh(βω
≤ cosh(βωk ) by (1.5), Lemma 2.1 and
−βωk
2
4e
∞
η
condition (i) give Rf = w0 + k=1 wk rf (ωk ) ≤ 1 + 16 ≤ 1 + ε. Notice that Step 4 uses only
2t
the universal Kubo–Ando–Petz lower bound f (t) ≥ 1+t
≥ t on (0, 1], so the construction applies
identically across all three regimes of FPetz .

18


Table 4: Explicit 4-level lacunary Gibbs witness (β = 1, ωm = 4m , wm = 10−3 , 10−11 , 10−27 , 10−59 ,
RW = 1.002956596): Lagrange–Cauchy–Schwarz lower bounds and monic odd upper bounds are
certified over Q (Layer 1; 3 levels in Lean 4.36.0), and bn , KW (t) are evaluated at 260-dps (Layer 2).
Because all ωm = 4m are integer multiples of 4, KW (t) is exactly π2 -periodic; a period-grid scan
′′ (π/4) ≈ −0.09587 < 0) locate its maximum K (π/4) = 0.00799202
and local concavity check (KW
W
at t ≡ π4 (mod π2 ).
Level m
1
2
3
4

ωm

b2m−1

b2m

b2m /ωm

4
16
64
256

−1

3.99800430
15.9999808
64.0000000
256.000000

0.999501
0.999999
1.000000
1.000000

1.2649 × 10
2.4012 × 10−2
1.6320 × 10−4
1.0483 × 10−10

Global Krylov confinement (260-dps point evaluations): KW (0.5) = 0.004834, KW (2) = 0.003601,
KW (10) = 0.006107, KW (50) = 0.001288; period peak KW (π/4) = 0.00799202 (numerical scan over
[0, π/2]).

7

Four-Layer Verification and Honest Scope Disclosure

All computational and formal artifacts in this paper are backed by four independent verification
layers executed in continuous integration on the companion MIT repository:
1. Layer 1 (src/verify zero float.py, run under python -O): Self-audited exact Fraction/int
certification with AST=(0, 0, 0) (zero floating-point literals, zero float/complex calls, zero
numerical-library imports) and assertion-stripping-immune require() checks. Certifies Euler
secant moments E0 , . . . , E20 , Meixner–Pollaczek
and exact orthonormality up to
Qn recurrence
2(n+1−k)
n = 10, Hankel determinants det Hn (E) = k=1 k
(n ≤ 8), exact Petz envelope
identities (including Hiai–Kosaki f−1/2 and Loewner minimal derivative), Continuous Hahn
recurrence reduction and n = 1 cancellation, exact Q-rational Lagrange–Cauchy–Schwarz
bounds for the 4-level lacunary witness, and exact KMS–Petz identities on finite Gibbs
matrices.
2. Layer 2 (src/hp certify.py, 70-dps mpmath.iv plus high-precision mpf and float64 checks):
Certified 70-digit interval arithmetic (monotone AGM enclosures for K(k) and half-angle
Taylor enclosures for arctan r) for Landen’s Parseval identity, Lemma 2.3, Phase I Petz
envelopes (including f−1/2 ), Table 1 Panel A (Jensen, elliptic, and elementary UBs), and
Table 2 Panel A (An ). Point multi-precision arithmetic (mpmath.mpf) verifies the oscillating
(0, 1) Pick witness (100-dps), the Barnes–cosh identity (1.19) (70-dps, < 4 × 10−45 ), firstprinciples Continuous Hahn moment quadrature (b1 , . . . , b4 , 55-dps, < 7 × 10−56 ), and the
4-level lacunary witness + exact π/4 global supremum (260-dps). Table 1 Panel B uses
numpy.float64 exact diagonalization and reorthogonalized Lanczos.
3. Layer 3 (lean/ThermalKrylov/Core.lean, Lean 4.36.0 pure-Init): Twenty-two algebraic,
inductive, and exact rational certificate theorems compiled with warnings treated as errors (-DwarningAsError=true) and audited via lean/check axioms.py; all 22/22 declarations
depend solely on {propext, Quot.sound}, with zero sorry, zero native decide, and zero
Classical.choice.
4. Layer 4 (tests/test thermal krylov.py, run with pytest -v -W error): Deterministic symbolic (SymPy), randomized Gibbs (16 Hamiltonians × 5 Petz metrics), free-fermion CAR,
harmonic-oscillator, oscillating Pick, lacunary, and automated LaTeX-table-vs.-JSON 1:1
regression tests.
Honest Scope Disclosure. The analytic theorems (Theorems 1.2–1.5), including Tomita–
Takesaki modular spectral theory, Parseval/Plancherel integration, Landen’s transformation,
19


Heine’s integral identity, Hadamard’s determinant inequality, Loewner Pick representations, and
Continuous Hahn asymptotics, are proved by complete human-readable mathematical proofs
in Sections 2–6. The pure-Init Lean 4.36.0 development does not formalize operator algebras,
Lebesgue integration, or complex analysis; rather, it provides machine-checked verification of 22
discrete, algebraic, inductive, and exact rational sub-results (cleared Petz and Hiai–Kosaki envelope
inequalities, Loewner minimal-derivative uniqueness, arbitrary-M layer-cake and p = 2 summation
identities, higher-moment binomial domination, midpoint algebra, arbitrary-n triangular weight
sums, kernel-decide Meixner–Pollaczek orthonormality up to n = 7 and Hankel determinants up
to n = 6, Continuous Hahn factor reductions and subleading polynomial cancellation, arbitrary-m
finite-sum Cauchy–Schwarz, cancelled lacunary ratio inequality, and full 3-level rational lacunary
witness certification including Lagrange–Cauchy–Schwarz lower bounds and monic odd upper
bounds). Table 1 Panel B (float64 Lanczos) and the grid searches in Table 2 Panel A serve as
numerical corroborations rather than proof steps.

References
[1] D. E. Parker, X. Cao, A. Avdoshkin, T. Scaffidi, and E. Altman, A universal operator growth
hypothesis, Phys. Rev. X 9 (2019), 041017.
[2] J. Maldacena, S. H. Shenker, and D. Stanford, A bound on chaos, J. High Energy Phys. 08
(2016), 106.
[3] Y. Gu, A. Kitaev, and P. Zhang, A two-way approach to out-of-time-order correlators, J. High
Energy Phys. 03 (2022), 133.
[4] A. Avdoshkin and A. Dymarsky, Euclidean operator growth and quantum chaos, Phys. Rev.
Research 2 (2020), 043234.
[5] A. Dymarsky and M. Smolkin, Krylov complexity in conformal field theory, Phys. Rev. D 104
(2021), L081702.
[6] P. Nandy, A. S. Matsoukas-Roubeas, P. Martı́nez-Azcona, A. Dymarsky, and A. del Campo,
Quantum dynamics in Krylov space: methods and applications, Phys. Rep. 1125–1128 (2025),
1–82.
[7] V. S. Viswanath and G. Müller, The Recursion Method: Application to Many-Body Dynamics,
Lecture Notes in Physics m23, Springer, Berlin, 1994.
[8] E. Levin and D. S. Lubinsky, Orthogonal Polynomials for Exponential Weights, CMS Books
in Mathematics, Springer, New York, 2001.
[9] D. S. Lubinsky, A survey of weighted polynomial approximation with exponential weights, Surv.
Approx. Theory 3 (2007), 1–105.
[10] F. Hansen, Metric adjusted skew information, Proc. Natl. Acad. Sci. USA 105 (2008), 9909–
9916.
[11] D. Petz, Monotone metrics on matrix spaces, Linear Algebra Appl. 244 (1996), 81–96.
[12] F. Kubo and T. Ando, Means of positive linear operators, Math. Ann. 246 (1980), 205–224.
[13] F. Hiai and H. Kosaki, Means for matrices and comparison of their norms, Indiana Univ.
Math. J. 48 (1999), 899–936.
[14] O. Bratteli and D. W. Robinson, Operator Algebras and Quantum Statistical Mechanics 2,
2nd ed., Springer, Berlin, 1997.

20


[15] R. Koekoek, P. A. Lesky, and R. F. Swarttouw, Hypergeometric Orthogonal Polynomials and
Their q-Analogues, Springer, Berlin, 2010.
[16] E. W. Barnes, A new development of the theory of the hypergeometric functions, Proc. London
Math. Soc. (2) 6 (1908), 141–177.
[17] M. C. Bañuls, J. I. Cirac, and M. B. Hastings, Strong and weak thermalization of infinite
nonintegrable quantum systems, Phys. Rev. Lett. 106 (2011), 050405.

21
