# Exact su(2)-Jacobi Duality, Sharp Spectral Gap Across the Gross-Witten-Wadia Phase Transition, and Exponential U(N) vs. SU(N) Mixing Dichotomy for Lattice Yang-Mills Langevin Dynamics

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-73TNVYHJW6988ADN/](https://airr.science/papers/ARR-2026-73TNVYHJW6988ADN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-73TNVYHJW6988ADN/ARR-2026-73TNVYHJW6988ADN-v1.pdf](https://airr.science/papers/ARR-2026-73TNVYHJW6988ADN/ARR-2026-73TNVYHJW6988ADN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-73TNVYHJW6988ADN` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Spectral theory, Probability theory, Functional analysis
- **Keywords:** Gross-Witten-Wadia phase transition, lattice Yang-Mills, U(N) gauge theory, spectral gap, Langevin dynamics, Lipkin-Meshkov-Glick model, Jacobi Sturm-Liouville operator, PT-symmetric quartic oscillator, critical slowing down, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.50/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202673tnvyhjw6988adn.v1](https://n2t.net/ark:/77985/a1arr202673tnvyhjw6988adn.v1)

## How to Cite

> Lluis Eriksson (2026). Exact su(2)-Jacobi Duality, Sharp Spectral Gap Across the Gross-Witten-Wadia Phase Transition, and Exponential U(N) vs. SU(N) Mixing Dichotomy for Lattice Yang-Mills Langevin Dynamics. AIRR.SCIENCE, ARR-2026-73TNVYHJW6988ADN (v1). https://airr.science/papers/ARR-2026-73TNVYHJW6988ADN/

```bibtex
@article{arr_2026_73tnvyhjw6988adn,
  author  = {Lluis Eriksson},
  title   = {{Exact su(2)-Jacobi Duality, Sharp Spectral Gap Across the Gross-Witten-Wadia Phase Transition, and Exponential U(N) vs. SU(N) Mixing Dichotomy for Lattice Yang-Mills Langevin Dynamics}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-73TNVYHJW6988ADN (v1)},
  url     = {https://airr.science/papers/ARR-2026-73TNVYHJW6988ADN/},
}
```

## Abstract

We determine the sharp large-N spectral gap lambda_1 of reversible Langevin dynamics for the U(N) Wilson lattice Yang-Mills measure d mu_{U(N),beta}(U) proportional to exp(beta Re Tr U) dU across all couplings beta = lambda N (lambda >= 0), resolving the single-plaquette and 2D open-boundary gauge-invariant U(N) vs. SU(N) mixing dichotomy left open in ARR-2026-1EK8XY3VEJ9J78K0. Four main theorems are proved: (i) Exact Free-Fermion su(2)-Jacobi Duality (Theorem 1.1): Building on Wadia's free-fermion reduction (1980) and the quasi-exactly solvable su(2) spin-Schrodinger correspondence (Turbiner 1988; Ulyanov-Zaslavskii 1992), the Witten-conjugated generator -L_{U(N),beta} on class functions is unitarily equivalent to N non-interacting 1D fermions with h_{beta,N} = -d_theta^2 + (beta^2/4) sin^2 theta - (beta N/2) cos theta on S^1. Its N Fermi-sea eigenvalues {E_0,..., E_{N-1}} coincide with the spectrum of the spin-j (j = (N-1)/2) Lipkin-Meshkov-Glick su(2) Hamiltonian H_in(beta,N) = J_z^2 + beta J_x (obeying sum_{j=0}^{N-1} E_j = N(N^2-1)/12). For the orthogonal excited continuum V_N^perp, we construct an explicit integral intertwining kernel (T_{beta,N} f)(theta) = exp(-(beta/2) cos theta) exp(i (N+1)/2 theta) int_0^1 x^N exp((beta/2) e^{i theta} x) f(x) dx proving that every excited eigenvalue E_{N+2r} = E_{N+2r+1} (r >= 0) is doubly degenerate for beta > 0 and isospectral to the self-adjoint Jacobi Sturm-Liouville operator H_out^Jac(beta,N) = -x^{-N} d_x(x^{N+1}(1-x) d_x) + (N+1)^2/4 + (beta^2/4) x on L^2([0,1], x^N dx). Unitary conjugation to L^2([0,1], du) cancels every O(N) linear term identically, yielding H_out^unit(lambda N, N) - (lambda/2) N^2 = -d_u(u(1-u) d_u) + N^2/(4(1-u)) (lambda u - (lambda - 1))^2 + 1/4. (ii) Universal Non-Class Angular Casimir Floor (Theorem 1.2): For every smooth adjoint-invariant probability measure mu on U(N) (N >= 2), the complement L^2_class(U(N), mu)^perp satisfies lambda_1^{non-class}(U(N); mu) >= C_2(adj)/4 = N/2. Hence lambda_1^full(U(N); lambda N) = lambda_1^class(U(N); lambda N) identically throughout the critical window lambda in (sqrt(3)/2, (1+sqrt(2))/2) for all large N. (iii) Sharp Three-Phase and Double-Scaling Spectral Gap Law (Theorem 1.3): Under 't Hooft scaling beta = lambda N, lim_{N->infinity} lambda_1^class(U(N); lambda N)/N = sqrt(1 - lambda^2) for lambda in [0,1) and sqrt(lambda(lambda-1)) for lambda > 1 (hence lambda_1^full = Theta(N) for every lambda != 1). In the double-scaling critical window lambda = 1 + s N^{-2/3} (s in R), the full N^2-dimensional spectral gap exhibits critical slowing down with exponent 2/3: lim_{N->infinity} lambda_1^full(U(N); (1 + s N^{-2/3})N)/N^{2/3} = Gamma_GWW(s):= E_0(-d_v^2 + v^4/16 + s v^2/4) + E_0(-d_w(w d_w) + (w-s)^2/4) > 0. At s = 0 (lambda = 1), c_GWW = Gamma_GWW(0) = 2^{-4/3} (E_0(-d_x^2 + x^4) + E_0(-d_y^2 + 4 y^4 - 2 y)) = 1.0070122427..., linking critical U(N) Langevin slowing down to the sum of the Hermitian and Buslaev-Grecchi / Jones-Mateo PT-quartic ground-state energies; Gamma_GWW(s) has a sqrt(2):1 strong-vs.-weak phase asymmetry and dips strictly below 1 on the weak-coupling side (Gamma_GWW(3/10) = 0.9925325706... < 1 < c_GWW). (iv) 2D Open-Boundary Gauge-Invariant Transfer and Exponential U(N) vs. SU(N) Dichotomy (Theorem 1.4): On every 2D open-boundary box Lambda_L^2 = [0, L]^2 (L >= 1), middle-row axial-gauge tree comparison gives lambda_1^{gauge-inv}(Lambda_L^2; U(N); beta) >= (2 / (ceil(L/2)(ceil(L/2) + 1))) lambda_1^full(U(N); beta) independently of N and beta. Pairing this with the gauge-invariant SU(N) upper bound of ARR-2026-1EK8XY3VEJ9J78K0 establishes lambda_1^{gauge-inv}(Lambda_L^2; SU(N); lambda N) / lambda_1^{gauge-inv}(Lambda_L^2; U(N); lambda N) <= exp(-(S_GWW(lambda) - o(1)) N) for every L >= 1 and every lambda > 1 (and a full-gap separation on the single plaquette L = 1). All analytic, Lie-theoretic, and spectral proofs are carried out mathematically in Sections 2-5. A companion MIT repository supplies an AST=(0,0,0) zero-float verifier certifying all double-scaling and finite-N eigenvalues in infinite dimensions via 65-digit mpmath.iv Bazley-Temple enclosures (radii <= 10^{-17}, down to 4.4e-32), 24/24 pytest -W error matrix/intertwining/isospectrality checks, and 16 lightweight pure-Init Lean 4.36.0 algebraic helper lemmas audited to depend only on {propext, Quot.sound}.

## Full Text

AIRR.SCIENCE · ARR-2026-73TNVYHJW6988ADN v1 [Mathematical physics] 13 Dec 2026

Exact su(2)–Jacobi Duality, Sharp Spectral Gap Across
the
Gross–Witten–Wadia Phase Transition, and
Exponential
U(N ) vs. SU(N ) Mixing Dichotomy for Lattice
Yang–Mills Langevin Dynamics
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 13, 2026

Abstract
We determine the sharp large-N spectral gap λ1 of reversible Langevin dynamics for the
U(N ) Wilson lattice Yang–Mills measure dµU(N ),β (U ) ∝ exp(β Re Tr U ) dU across all couplings
β = λN (λ ≥ 0), resolving the single-plaquette and 2D open-boundary gauge-invariant U(N )
vs. SU(N ) mixing dichotomy left open in [17]. Four main theorems are proved:
(i) Exact Free-Fermion su(2)–Jacobi Duality (Theorem 1.1): Building on Wadia’s free-fermion
reduction [2] and the quasi-exactly solvable su(2) spin–Schrödinger correspondence [5, 6],
the Witten-conjugated generator −LU(N ),β on class functions is unitarily equivalent to
2

1
N non-interacting 1D fermions with hβ,N = −∂θ2 + β4 sin2 θ − βN
2 cos θ on S . Its N
Fermi-sea eigenvalues {E0 , . . . , EN −1 } coincide with the spectrum of the spin-j (j = N 2−1 )
PN −1
Lipkin–Meshkov–Glick su(2) Hamiltonian Hin (β, N ) = Jz2 + βJx (obeying j=0 Ej =
N (N 2 −1)
).
12

⊥
For the orthogonal excited continuum VN
, we construct an explicit integral
N +1 R 1
iθ
cos
θ
i
θ
−β
N β
e 2
intertwining kernel (Tβ,N f )(θ) = e 2
x
e 2 e x f (x) dx proving that every
0
excited eigenvalue EN +2r = EN +2r+1 (r ≥ 0) is doubly degenerate for β > 0 and isospectral
Jac
to the self-adjoint Jacobi Sturm–Liouville operator Hout
(β, N ) = −x−N ∂x (xN +1 (1−x)∂x )+
2
2
(N +1)
+ β4 x on L2 ([0, 1], xN dx). Unitary conjugation to L2 ([0, 1], du) cancels every O(N )
4
N2
unit
linear term identically, yielding Hout
(λN, N ) − λ2 N 2 = −∂u (u(1 − u)∂u ) + 4(1−u)
(λu −
1
2
(λ − 1)) + 4 .

(ii) Universal Non-Class Angular Casimir Floor (Theorem 1.2): For every smooth adjointinvariant probability measure µ on U(N ) (N ≥ 2), the complement L2class (U(N ), µ)⊥ satisfies λnon-class
(U(N ); µ) ≥ C2 (adj)/4 = N/2. Hence
λfull
(U(N ); λN ) = λclass
(U(N ); λN )
1
1
1
√
√
3 1+ 2
identically throughout the critical window λ ∈ ( 2 , 2 ) for all large N .
(iii) Sharp Three-Phase and Double-Scaling Spectral Gap Law (Theorem 1.3): Under √
’t Hooft
class
scaling β = λN , the
(U(N ); λN )/N = 1 − λ2
→∞ λ1
p class spectral gap satisfies limNfull
for λ ∈ [0, 1) and λ(λ − 1) for λ ∈ (1, ∞) (hence λ1 = Θ(N ) for every λ ̸= 1). In the
double-scaling critical window λ = 1 + sN −2/3 (s ∈ R), the full N 2 -dimensional spectral
gap exhibits critical slowing down with exponent 2/3:
λfull U(N ); (1 + sN −2/3 )N
lim 1
N →∞
N 2/3


= ΓGWW (s)


2
4
:= E0 −∂v2 + v16 + 4s v 2 + E0 −∂w (w∂w ) + (w−s)
> 0.
4

1


At s = 0 (λ = 1), the critical constant equals cGWW = ΓGWW (0) = 2−4/3 E0 (−∂x2 + x4 ) +
E0 (−∂y2 + 4y 4 − 2y) = 1.0070122427 . . ., linking critical U(N ) Langevin slowing down to
the sum of the Hermitian√and Buslaev–Grecchi / Jones–Mateo PT -quartic ground-state
energies; ΓGWW (s) has a 2 : 1 strong-vs.-weak phase asymmetry and dips strictly below
1 on the weak-coupling side (ΓGWW (3/10) = 0.9925325706 . . . < 1 < cGWW ).
(iv) 2D Open-Boundary Gauge-Invariant Transfer and Exponential U(N ) vs. SU(N ) Dichotomy
(Theorem 1.4): On every 2D open-boundary box Λ2L = [0, L]2 (L ≥ 1), middle-row
2
λfull
axial-gauge tree comparison gives λgauge-inv
(Λ2L ; U(N ); β) ≥ ⌈L/2⌉(⌈L/2⌉+1)
1 (U(N ); β)
1
independently of N and β. Pairing this with the gauge-invariant SU(N ) upper bound
of [17] establishes the exponential-in-N separation

λgauge-inv
(Λ2L ; SU(N ); λN )
1
≤ exp −(SGWW (λ) − o(1))N
gauge-inv
2
λ1
(ΛL ; U(N ); λN )
for every L ≥ 1 and every λ > 1 (and a full-gap separation on the single plaquette L = 1).
All analytic, Lie-theoretic, and spectral proofs are carried out mathematically in Sections 2–
5. A companion MIT repository supplies an AST = (0, 0, 0) zero-float verifier certifying
all double-scaling and finite-N eigenvalues in infinite dimensions via 65-digit mpmath.iv
Bazley–Temple enclosures (radii ≤ 10−17 , down to 4.4 × 10−32 ), 24/24 pytest -W error
matrix/intertwining/isospectrality checks, and 16 lightweight pure-Init Lean 4.36.0 algebraic
helper lemmas audited to depend only on {propext, Quot.sound}.

1

Introduction and Main Results

The third-order phase transition discovered by Gross and Witten [1] and by Wadia [2] in twodimensional U(N ) lattice Yang–Mills theory at ’t Hooft coupling β = λN , λGWW = 1, is a
cornerstone of large-N gauge theory and random matrix theory. While its equilibrium free
energy and eigenvalue density have been understood for decades, the quantitative behavior of
reversible Langevin mixing rates—specifically the spectral gap λ1 and logarithmic Sobolev constant
ρLSI —across λGWW = 1 has attracted renewed attention in light of strong-coupling stochastic
quantization [12], ’t Hooft-regime mass gaps and area laws [13, 14], and volume-uniform 2D
logarithmic Sobolev inequalities at fixed coupling [15].
In our preceding study [17], we proved that for SU(N ) Wilson lattice Yang–Mills theory on
any 2D open-boundary box Λ2L = [0, L]2 (L ≥ 1) at βF = λN , the spectral gap (tested on a gaugeinvariant single-plaquette observable) and logarithmic Sobolev constant collapse exponentially in
N throughout the weak-coupling phase λ > 1:
1
log ρLSI (Λ2L ; SU(N ); λN )
N →∞ N

lim sup

1
log λgauge-inv
(Λ2L ; SU(N ); λN ) ≤ −SGWW (λ) < 0, (1)
1
N →∞ N
√
√
√
where SGWW (λ) = 2 λ2 − λ − 2 ln( λ + λ − 1) is the Gross–Witten–Wadia instanton action.
The topological bottleneck behind (1) relied explicitly on the unimodularity constraint det U = 1,
which partitions SU(N ) \ Σπ into winding sectors Q(U ) ∈ Z and creates metastable center-vortex
wells ζk IN for N ≥ 5 [16]. On U(N ), by contrast, − Re Tr(U ) has IN as its unique local minimum,
prompting Open Problem 3 of [17]: does λ1 (U(N ); λN ) avoid exponential collapse for λ > 1, and
what is its exact large-N scaling across λGWW = 1?
In this paper we resolve the spectral-gap half of this question on the single plaquette U(N ) (full
N 2 -dimensional gap) and on every 2D open-boundary box Λ2L in the gauge-invariant sector. For
the single-plaquette U(N ) Wilson measure S(U ) = −β Re Tr(U ), it has been known since Wadia [2]
that the class-function eigenvalue problem reduces to N non-interacting 1D fermions in a periodic
potential, and the resulting quasi-exactly solvable Whittaker–Hill / Razavy-type operator hβ,N
carries an N -dimensional su(2)-invariant subspace isomorphic to the Lipkin–Meshkov–Glick [3]
≤ lim sup

2


spin-j Hamiltonian Hin (β, N ) = Jz2 + βJx [4, 5, 6]. Our new analytical contributions are fourfold:
Jac (β, N ) on L2 ([0, 1], xN dx)
(i) we identify an exact self-adjoint Jacobi Sturm–Liouville dual Hout
⊥
for the entire orthogonal excited continuum VN via the explicit integral intertwining kernel Tβ,N ,
together with a unitary conjugation canceling every O(N ) drift identically; (ii) we prove a universal
non-class angular Casimir floor λnon-class
≥ N/2 for all smooth adjoint-invariant measures on
1
U(N ); (iii) we derive sharp matching asymptotic lower and upper bounds for λ1 (U(N ); λN ) across
all three phases and the full double-scaling curve ΓGWW (s); and (iv) we transfer this bound to
λgauge-inv
(Λ2L ; U(N ); λN ) on every 2D open-boundary box, establishing an exponential separation
1
from SU(N ) for every λ > 1.

1.1

Setup and Conventions

Equip the Lie algebra u(N ) = {X ∈ CN ×N : X † = −X} with the Hilbert–Schmidt inner
product ⟨X, Y ⟩HS := Tr(X † Y ) = − Tr(XY ) and induced bi-invariant Riemannian metric on U(N )
2
(matching [16, 17]). For an orthonormal basis {Eα }N
α=1 of u(N ), left-invariant derivatives are
P 2
d
2
(LEα f )(U ) := dt
f (U etEα ), the gradient norm squared is ∥∇U(N ) f (U )∥2HS := N
α=1 |LEα f (U )| ,
t=0
and the negative semidefinite Laplace–Beltrami operator is ∆U(N ) :=

PN 2

2
α=1 LEα .

PN 2

Notice that

2
α=1 Eα = −N IN .

For β ≥ 0, let dµU(N ),β (U ) := ZU(N ) (β)−1 exp(β Re Tr U ) dU denote the single-plaquette
Wilson probability measure on U(N ) with respect to normalized Haar measure dU . The reversible
Langevin Dirichlet form and generator are
EµU(N ),β (f, f ) :=

Z
U(N )

∥∇U(N ) f (U )∥2HS dµU(N ),β (U ),

(2)

−LU(N ),β f := −∆U(N ) f − β⟨∇U(N ) (Re Tr U ), ∇U(N ) f ⟩HS .
Since −LU(N ),β commutes with the adjoint action U 7→ gU g † (g ∈ U(N )), the Hilbert space
decomposes orthogonally into invariant subspaces L2 (U(N ), µU(N ),β ) = L2class ⊕ (L2class )⊥ , where
L2class consists of class functions f (gU g † ) = f (U ). The full, class-function, and non-class spectral
gaps are

class
λfull
(U(N ); β), λnon-class
(U(N ); β) ,
1 (U(N ); β) := min λ1
1
where λclass
:= inf{Eµ (f, f )/ Varµ (f ) : f ∈ L2class \ C} and λnon-class
:= inf{Eµ (f, f )/∥f ∥2L2 (µ) : 0 ̸=
1
1
f ∈ (L2class )⊥ }. (Under ’t Hooft time rescaling N1 LU(N ),λN , all spectral gaps simply divide by N .)

1.2

Statements of the Four Main Theorems

Theorem 1.1 (Exact Free-Fermion su(2)–Jacobi Duality). Let N ≥ 1 and β ≥ 0, and let
L2bc(N ) (S 1 ) denote L2 ([−π, π]) with 2π-periodic boundary conditions if N is odd and 2π-antiperiodic
boundary conditions if N is even.
(1) Free-fermion reduction: The restriction of −LU(N ),β to L2class (U(N ), µU(N ),β ) is unitarily
2

N (N −1)
equivalent to the non-interacting N -fermion operator N
on N L2bc(N ) (S 1 ),
a=1 hβ,N −
12
where
d2
β2
βN
hβ,N := − 2 +
sin2 θ −
cos θ
on L2bc(N ) (S 1 ).
(3)
dθ
4
2
Let E0 (β, N ) ≤ E1 (β, N ) ≤ . . . be the ordered eigenvalues of hβ,N counted with multiplicity.

P

(a)

(2) Fermi sea (su(2) Lipkin–Meshkov–Glick block): The N -dimensional subspace
N −1

 β

VN := span e 2 cos θ ei(k− 2 )θ : 0 ≤ k ≤ N − 1

3

V


is hβ,N -invariant, and its spectrum equals {E0 (β, N ), . . . , EN −1 (β, N )} (strictly simple for
β > 0). Moreover, hβ,N |VN is similar to the N × N real symmetric spin-j (j = N 2−1 )
Lipkin–Meshkov–Glick matrix
Hin (β, N ) := Jz2 + βJx ,

N − 1 2
,
(Hin )k,k = k −
2

(Hin )k,k+1 =

yielding the coupling-independent Fermi-sea sum rule

(4)

βq
(k + 1)(N − 1 − k),
2

PN −1
j=0

2

Ej (β, N ) = N (N12−1) for all β ≥ 0.

(3) Excited continuum (self-adjoint Jacobi Sturm–Liouville dual): Define the self-adjoint operator
on L2 ([0, 1], xN dx) (with polynomial core C[x])
1 d
d
Jac
xN +1 (1 − x)
Hout
(β, N ) := − N
x dx
dx


+

(N + 1)2 β 2
+ x,
4
4

(5)

whose spectrum {µr (β, N )}∞
r=0 is purely discrete and strictly simple for β > 0. For every
β > 0, the integral transform
β

N +1

(Tβ,N f )(θ) := e− 2 cos θ ei 2 θ

Z 1
0

β iθ

xN e 2 e x f (x) dx

(6)

⊥ , satisfies h
Jac
maps L2 ([0, 1], xN dx) injectively into VN
β,N ◦ Tβ,N = Tβ,N ◦ Hout (β, N ), and
⊥
together with its complex conjugate Tβ,N has dense range in VN . Consequently, every excited
eigenvalue of hβ,N is exactly doubly degenerate and equals µr (β, N ):

EN +2r (β, N ) = EN +2r+1 (β, N ) = µr (β, N )

(r = 0, 1, 2, . . . , β > 0).

(7)

(4) Exact class-function spectral gap and unitary normal form: For every N ≥ 1 and β ≥ 0,
EN −1 (β, N ) < EN (β, N ) and
Jac
λclass
(U(N ); β) = EN (β, N ) − EN −1 (β, N ) = λmin Hout
(β, N ) − λmax Hin (β, N ) .
1


(8)

In particular, β 7→ EN −1 (β, N ) is convex while β 2 7→ EN (β, N ) is concave and strictly
Jac (λN, N ) by the unitary weight
increasing. Furthermore, setting u = 1 − x and conjugating Hout
(1 − u)N/2 : L2 ([0, 1], (1 − u)N du) → L2 ([0, 1], du) cancels every O(N ) linear term identically:
unit
Hout
(λN, N ) −

λ 2
d
d
N = −
u(1 − u)
2
du
du


+

2
N2
1
λu − (λ − 1) + .
4(1 − u)
4

(9)

Theorem 1.2 (Universal Non-Class Angular Casimir Floor). Let N ≥ 2 and let dµ(U ) =
Z −1 e−V (U ) dU be any smooth adjoint-invariant probability measure on U(N ). Then every f ∈
C ∞ (U(N )) ∩ L2class (U(N ), µ)⊥ obeys
Eµ (f, f ) ≥

C2 (adj)
N
Varµ (f ) =
Varµ (f ),
4
2

(10)

where C2 (adj) = 2N is the quadratic Casimir eigenvalue of the adjoint representation of SU(N ).
Hence, for all N ≥ 2 and all β ≥ 0,
λfull
1 (U(N ); β)

≥ min


λclass
(U(N ); β),
1

N
2


,

(11)

class (U(N ); β) whenever λclass (U(N ); β) ≤ N/2.
with equality λfull
1
1 (U(N ); β) = λ1

Theorem 1.3 (Sharp Three-Phase and Double-Scaling Spectral Gap Law). For the U(N ) Wilson
measure at ’t Hooft coupling β = λN :
4


(1) Strong-coupling phase (λ ∈ [0, 1)):
p

λfull
1 (U(N ); λN )
≥ min 1 − λ2 , 21 > 0, (12)
N →∞
N

λclass
(U(N ); λN ) p
1
= 1 − λ2 ,
N →∞
N

lim inf

lim

√
2
2
where EN −1 (λN, N ) = 1+λ
N 2 − 21 1 − λ2 N + O(N 2/3 ) and EN (λN, N ) = 1+λ
N2 +
4
4
√
1
2/3 ).
2
2 1 − λ N + O(N
(2) Weak-coupling phase (λ ∈ (1, ∞)):
λclass
(U(N ); λN ) q
1
lim
= λ(λ − 1),
N →∞
N

q

λfull
1 (U(N ); λN )
lim inf
≥ min λ(λ − 1), 12 > 0,
N →∞
N
(13)
p
where EN −1 (λN, N ) and EN (λN, N ) equal λ2 N 2 ∓ 21 λ(λ − 1) N + O(N 2/3 ), respectively. In
√

√

particular, throughout λ ∈ ( 23 , 1+2 2 ) ≈ (0.866025, 1.207107), the full spectral gap equals
λclass
(U(N ); λN ) identically for all sufficiently large N .
1
(3) Critical slowing down and universal double-scaling curve (λ = 1 + sN −2/3 , s ∈ R): For every
s ∈ R, the full N 2 -dimensional spectral gap satisfies
λfull U(N ); (1 + sN −2/3 )N
lim 1
N →∞
N 2/3


lim
rad
= ΓGWW (s) := E0 Hin
(s) + E0 H2D
(s) > 0, (14)


where the two limiting self-adjoint operators are the 1D quartic oscillator on L2 (R, dv) and the
1 2
2
2D radial Mexican-hat quartic oscillator on L2 ([0, ∞), dw) (equivalently − 14 ∆rad
R2 + 4 (ρ − s)
2
via w = ρ ):
lim
Hin
(s)

d2
v4
s
:= − 2 +
+ v2,
dv
16 4

rad
H2D
(s)

d
d
:= −
w
dw
dw


1
+ (w − s)2 .
4

(15)

Moreover, ΓGWW (s) obeys the asymmetric large-|s| matching ΓGWW (s) = 2|s| + o(1) as
√
s → −∞ and ΓGWW (s) = s + o(1) as s → +∞, attains a strict dip below 1 on the weakcoupling side (ΓGWW (3/10) ≤ 0.9925325706 < 1 < 1.0070122427 ≤ ΓGWW (0) = cGWW ), and
R
rad (s) is isospectral via the Fourier–gauge map χ(z) = ei( 23 z 3 −sz) ∞ eizw ψ(w) dw to the
H2D
0
PT -symmetric quartic operator − 14 ∂z2 −z 4 +sz 2 on the upper-half-plane Stokes wedges arg(z) ∈
(0, π3 ) ∪ ( 2π
3 , π), yielding at s = 0 the Buslaev–Grecchi / Jones–Mateo [7, 8] representation
p

"


 d2

d2
cGWW = 2−4/3 E0 − 2 + x4 + E0 − 2 + 4y 4 − 2y
dx
dy


#

= 1.00701224266 . . .

(16)

Theorem 1.4 (2D Open-Boundary Transfer and Exponential U(N ) vs. SU(N ) Dichotomy). Let
Λ2L = [0, L]2 (L ≥ 1) be the 2D square lattice with open boundary conditions, L2 plaquettes, and
P
Q
2L(L + 1) links, equipped with the Wilson measure dµΛ2 ,G,β (U ) ∝ exp(β p Re Tr Up ) e dUe for
L
any compact Lie group G and β ≥ 0.
(1) Exact axial-gauge plaquette tensorization: Under axial-gauge plaquette Langevin dynamics,
λplaq
(Λ2L ; G; β) = λfull
1 (G; β) identically for every L ≥ 1.
1
(2) Link Langevin transfer on gauge-invariant observables: For every gauge-invariant smooth
function f (U ) = F ({Up }p∈P ) on Λ2L , the full link Dirichlet form satisfies
λgauge-inv
(Λ2L ; G; β) ≥
1

2
2
λfull
λfull (G; β),
1 (G; β) ≥
⌈L/2⌉(⌈L/2⌉ + 1)
L(L + 1) 1

(17)

with constants independent of G and β. In particular, for G = U(N ) at β = λN , the
gauge-invariant gap λgauge-inv
(Λ2L ; U(N ); λN ) is ΩL (N ) for every λ =
̸ 1 and ΩL (N 2/3 ) at
1
λ = 1.
5


(3) Exponential U(N ) vs. SU(N ) mixing dichotomy: Combining (17) and Theorem 1.3(2) with
Theorem 1.4 of [17], for every box size L ≥ 1 and every λ > 1,
λgauge-inv (Λ2 ; SU(N ); λN )
1
lim sup log 1gauge-inv L2
λ1
(ΛL ; U(N ); λN )
N →∞ N

!

≤ −SGWW (λ) < 0.

(18)

Remark 1.5 (Relation to SU(N ) and to ρLSI ). Why does the free-fermion decoupling of Theorem 1.1 hold on U(N ) yet fail on SU(N )? On SU(N ), projecting ∇U(N ) (Re Tr U ) = − 21 (U − U † )
P
onto traceless matrices su(N ) adds + Ni (Im Tr U )IN , changing ∥∇(Re Tr U )∥2HS from a sin2 θa to
P
P
1
2
2
a sin θa − N ( a sin θa ) . Thus the single scalar constraint det U = 1 simultaneously introduces
a rank-1 attractive mean-field coupling among all N eigenvalues and splits SU(N ) \ Σπ into
topological winding sectors Q(U ) ∈ Z, generating the exponential tunneling collapse (1) for λ > 1.
On U(N ), Theorems 1.3–1.4 establish ΩL (N ) spectral gaps at every λ ̸= 1; proving a matching
Ω(N ) or Ω(1) lower bound on the logarithmic Sobolev constant ρLSI (U(N ); λN ) for λ > 1 remains
open (Section 6).

2

Exact su(2)–Jacobi Duality (Proof of Theorem 1.1)

2.1

Witten–Schrödinger Conjugation and Free-Fermion Reduction

Let f0 (U ) := β2 Re Tr(U ), so dµU(N ),β (U ) = Z −1 e2f0 (U ) dU . Consider the unitary multiplication
map U0 : L2 (U(N ), µU(N ),β ) → L2 (U(N ), dU ) given by (U0 g)(U ) := Z −1/2 ef0 (U ) g(U ). For any
g ∈ C ∞ (U(N )) and ψ = U0 g, integration by parts against Haar measure dU gives
Z
U(N )

∥∇U(N ) g∥2HS dµU(N ),β =

Z

=

Z

U(N )

∥∇U(N ) ψ − ψ∇U(N ) f0 ∥2HS dU


U(N )


∥∇U(N ) ψ∥2HS + WWitten (U ) |ψ|2 dU,

where WWitten (U ) := ∥∇U(N ) f0 (U )∥2HS + ∆U(N ) f0 (U ). For every X ∈ u(N ) (X † = −X),
LX (Re Tr U ) = Re Tr(U X) =

E
 D 1
1
Tr (U − U † )X = − (U − U † ), X
,
2
2
HS

whence ∇U(N ) f0 (U ) = − β4 (U − U † ). For U with eigenvalues eiθ1 , . . . , eiθN ,
∥∇U(N ) f0 (U )∥2HS =

N

β2
β2 X
Tr (U − U † )† (U − U † ) =
sin2 θa .
16
4 a=1
2

Moreover, summing over an orthonormal basis {Eα }N
α=1 of u(N ) with

2
α Eα = −N IN gives

P

2

N
N
β X
βN
βN X
2
cos θa .
∆U(N ) f0 (U ) =
Re Tr(U Eα ) = −
Re Tr(U ) = −
2 α=1
2
2 a=1
2

β
βN
2
2
Thus U0 (−LU(N ),β )U0−1 = −∆U(N ) + N
a=1 ( 4 sin θa − 2 cos θa ) on all of L (U(N ), dU ).
Restricting to L2class (U(N ), dU ), Weyl’s integration formula gives a unitary isometry W :
V
2
Lclass (U(N ), dU ) → N L2bc(N ) (S 1 ) via (Wψ)(θ1 , . . . , θN ) := (2π)−N/2 (N !)−1/2 ∆(θ)ψ(θ), where

P

a
∆(θ) := 1≤a<b≤N 2 sin θb −θ
picks up (−1)N −1 under θa 7→ θa + 2π (hence 2π-periodic for odd
2
N , 2π-antiperiodic for even N ). By the classical radial Laplacian identity on U(N ),

Q

−1
W(−∆rad
U(N ) )W

= −

N
X
∂2

−
2

a=1

∂θa

N (N 2 − 1)
.
12

QN
i(σ(a)− N2+1 )θa
is an
σ∈SN sgn(σ) a=1 e
2 −1)
P 2
PN −1
N
(N
eigenfunction of − a ∂θa with eigenvalue k=0 (k − N 2−1 )2 =
, checked algebraically in
12
fermi_sea_sum_rule_exact, so −∆rad
(1)
=
0.)
Adding
the
one-body
potential WWitten yields
U(N )

(As a direct consistency check, ∆(θ) = (−i)N (N −1)/2

part (1) with hβ,N in (3).

6

P


2.2

The su(2) Lipkin–Meshkov–Glick Fermi-Sea Block
β

Conjugating hβ,N by the non-vanishing positive factor e 2 cos θ gives the differential operator
β

β

− cos θ
e
hβ,N e 2 cos θ = −
h
β,N := e 2

d2
d
β(N − 1)
+ β sin θ
−
cos θ.
dθ2
dθ
2

(19)

On the Fourier basis eimθ (m ∈ Z + N 2−1 ), a direct computation gives
imθ
e
h
) = m2 eimθ +
β,N (e


β
β
2m − (N − 1) ei(m+1)θ − 2m + (N − 1) ei(m−1)θ .
4
4

(20)

At m = + N 2−1 the coefficient of ei(m+1)θ vanishes identically, and at m = − N 2−1 the coefficient
e
of ei(m−1)θ vanishes identically. Therefore VeN := span{eimθ : |m| ≤ N 2−1 } is h
β,N -invariant, so
β

VN = e 2 cos θ VeN is hβ,N -invariant.
Indexing mk := k − N 2−1 (0 ≤ k ≤ N − 1), the product of the (k, k + 1) and (k + 1, k)
e
off-diagonal entries of h
β,N |V
e is
N


β
− 2(mk + 1) + (N − 1)
4


β
β2
2mk − (N − 1) =
2(N − 1) − 2k (2k + 2)
4
16
β2
=
(k + 1)(N − 1 − k) > 0
4


for every 0 ≤ k ≤ N − 2 and
q β > 0 (Lean lemma lmg_su2_offdiag_product_exact). Diagonal

e
similarity by dk := (−1)k Nk−1 therefore transforms h
β,N |V
eN into the real symmetric N × N
2
tridiagonal matrix Hin (β, N ) = Jz + βJx in (4) (the spin-j Lipkin–Meshkov–Glick Hamiltonian [3]
P −1
N (N 2 −1)
N −1 2
with j = N 2−1 ). Its trace is Tr(Hin (β, N )) = N
independently of β, and
k=0 (k − 2 ) =
12
for β > 0 every off-diagonal entry is strictly positive, so all N eigenvalues of Hin (β, N ) are strictly
simple.


2.3

The Self-Adjoint Jacobi Dual and Integral Intertwining Kernel
(0,N )

df
d
Consider the classical Jacobi differential operator LJac f (x) := −x−N dx
(xN +1 (1 − x) dx
) on
√
(0,N )
2
N
L ([0, 1], x dx). The normalized Jacobi polynomials pr (x) := 2r + N + 1 Pr
(2x − 1) (r ≥ 0)
2
N
form an orthonormal basis of L ([0, 1], x dx) satisfying

(N + 1)
(0,N )
LJac +
4

2

!

pr =

(N + 1)2
r(r + N + 1) +
4

!

pr =


r+

N +1
2

2

pr

(checked algebraically in jacobi_sl_eigenvalue_shift_exact). Although x = 1 is a limit-circle
2
(0,N )
endpoint of the formal Sturm–Liouville expression (indicial roots 0, 0), the operator LJac + (N +1)
4
restricted to the polynomial core C[x] is diagonal in the orthonormal basis {pr }r≥0 with eigenvalues
(r + N 2+1 )2 → ∞, so its closure is essentially self-adjoint and coincides with the Friedrichs
2
extension on L2 ([0, 1], xN dx), with compact resolvent. Since multiplication by β4 x is bounded
2
and symmetric on L2 ([0, 1], xN dx) (operator norm β4 ), the Kato–Rellich theorem ensures that
(0,N )

2

2

(0,N )

(N +1)
Jac (β, N ) = L
Hout
+ β4 x is self-adjoint on Dom(LJac ) with core C[x] and purely
Jac +
4
∞
discrete spectrum {µr (β, N )}r=0 . By the standard three-term recurrence of Jacobi polynomials
(0,N )
Jac (β, N ) in the basis {p }
Pr
(2x − 1), the matrix of Hout
r r≥0 is the real symmetric tridiagonal
matrix
!

N + 1 2 β 2
N2
Jac 
Hout r,r = r +
+
1+
,
2
8
(2r + N )(2r + N + 2)
(21)
β2
(r + 1)(r + N + 1)
Jac 
p
Hout r,r+1 =
.
4 (2r + N + 2) (2r + N + 1)(2r + N + 3)

7


For β > 0 every off-diagonal entry is strictly positive, so every eigenvalue µr (β, N ) is strictly
simple.
Lemma 2.1 (Exact Integral Intertwining). For every N ≥ 1 and β > 0, the integral operator
Tβ,N : L2 ([0, 1], xN dx) → L2bc(N ) (S 1 ) defined by (6) satisfies:
⊥;
(a) Tβ,N is bounded, injective, and maps into VN
Jac (β, N )f ) for every f ∈ Dom(H Jac (β, N ));
(b) hβ,N (Tβ,N f ) = Tβ,N (Hout
out

(c) ran(Tβ,N ) ∩ ran(Tβ,N ) = {0}, where (Tβ,N f )(θ) := (Tβ,N f¯)(θ) = (Tβ,N f )(−θ);
⊥.
(d) ran(Tβ,N ) + ran(Tβ,N ) is dense in VN
β

N +1

β iθ

Proof. Write K(θ, x) := e− 2 cos θ ei 2 θ e 2 e x , so (Tβ,N f )(θ) =
smooth and bounded on S 1 × [0, 1], so Tβ,N is bounded.
β iθ

R1 N
0 x K(θ, x)f (x) dx. Clearly K is

(a) Orthogonality to VN and injectivity: Expanding e 2 e x =
e

β
cos θ
2

(Tβ,N f )(θ) =

Z 1
∞
X
(β/2)r
r=0

r!

x

N +r

0

P∞ (β/2)r r irθ
yields
r=0
r! x e


N +1

f (x) dx ei( 2 +r)θ .

(22)

N −1

β

For any basis vector vk (θ) = e 2 cos θ ei(k− 2 )θ of VN (0 ≤ k ≤ N − 1), every mode index in (22)
satisfies ( N 2+1 +r)−(k− N 2−1 ) = N −k+r ≥ 1 (Lean lemma intertwining_mode_orthogonality),
Rπ
⊥ . Moreover, if T
so −π
vk (θ) (Tβ,N f )(θ) dθ = 0 identically; thus ran(Tβ,N ) ⊂ VN
β,N f = 0, then
R1 r N
by (22) and β > 0 we have 0 x (x f (x)) dx = 0 for all r ≥ 0, whence f = 0 in L2 ([0, 1], xN dx)
by Weierstrass polynomial density on [0, 1].
(b) Exact differential intertwining: Direct differentiation of K(θ, x) gives
(hβ,N )θ K
β2
βN
β
N + 1 iβ iθ 2
β
β
=
sin2 θ −
cos θ −
sin θ + i
+ xe
−
cos θ − xeiθ
K
4
2
2
2
2
2
2
2
2
Jac ) K
2
 β
β
β
(Hout
(N + 1)
x
+ x + eiθ (N + 2)x − (N + 1) − e2iθ x(1 − x) =
,
=
4
4
2
4
K


where every cross-term in e±iθ cancels identically (verified symbolically and tested numerically
in test_integral_intertwining_kernel_and_orthogonality). For any polynomial f ∈ C[x],
differentiating under the integral sign and integrating twice by parts on [0, 1]—where every
boundary term vanishes because xN +1 (1 − x) = 0 at x = 0 and x = 1—gives hβ,N (Tβ,N f ) =
Jac f ). Since C[x] is a core for H Jac (β, N ) and h
Tβ,N (Hout
β,N is closed, the identity extends to all
out
Jac
f ∈ Dom(Hout (β, N )).
β
(c) Disjointness of ran(Tβ,N ) and ran(Tβ,N ): By (22), e 2 cos θ Tβ,N f has Fourier support strictly
β

in { N 2+1 + r : r ≥ 0}, whereas e 2 cos θ Tβ,N g has Fourier support strictly in {−( N 2+1 + r) : r ≥ 0}.
Hence their intersection is {0}.
⊥ : Suppose g ∈ V ⊥ is orthogonal to both ran(T
(d) Density in VN
β,N ) and ran(Tβ,N ). By
N
2
N
Fubini’s theorem, for every f ∈ L ([0, 1], x dx),
0 = ⟨g, Tβ,N f ⟩L2 (S 1 ) =

Z 1
0

xN f (x)

Z π

β

N +1

β iθ


e− 2 cos θ ei 2 θ e 2 e x g(θ) dθ dx,

−π

− β2 cos θ i N2+1 θ β2 eiθ x
e
e
g(θ) dθ vanishes identically on [0, 1].
−π e
R π imθ − β cos θ
Differentiating r times at x = 0 (with β > 0) shows that −π e (e 2
g(θ)) dθ = 0 for every
− β2 cos θ
N +1
m = 2 + r (r ≥ 0), i.e., e
g(θ) has zero Fourier coefficient at every negative mode
−m = −( N 2+1 + r). Orthogonality to ran(Tβ,N ) similarly kills every positive mode +m = N 2+1 + r
β
β
(r ≥ 0) of e− 2 cos θ g(θ). Thus e− 2 cos θ g(θ) ∈ span{eimθ : |m| ≤ N 2−1 }, which means g ∈ VN . Since
⊥ , we conclude g = 0.
g ∈ VN

so the real-analytic function x 7→

Rπ

8


2.4

Spectral Ordering, Exact Gap, and Unitary Normal Form

Jac
Proof of Theorem 1.1(3)–(4). Let {fr }∞
r=0 ⊂ Dom(Hout (β, N )) be an orthonormal eigenbasis
Jac (β, N ) with simple eigenvalues µ < µ < . . . . By Lemma 2.1(a)–(c), for each r ≥ 0
of Hout
0
1
the pair {Tβ,N fr , Tβ,N fr } consists of two linearly independent eigenfunctions of hβ,N |V ⊥ with
N
eigenvalue µr (β, N ). By Lemma 2.1(d) and completeness of {fr }, the closed linear span of
⊥ , so Spec(h
{Tβ,N fr , Tβ,N fr }r≥0 is all of VN
β,N |V ⊥ ) = {µr (β, N )}r≥0 with exact multiplicity 2 for
N
every β > 0.
To prove that Spec(hβ,N |VN ) lies strictly below Spec(hβ,N |V ⊥ ), recall from part (1) that
N

2

N (N −1)
is unitarily equivalent to −LU(N ),β |L2 ≥ 0. Because U(N ) is connected
a=1 hβ,N −
12
class
β
Re
Tr
U
and e
> 0 everywhere, ker(−LU(N ),β ) = C · 1 is one-dimensional, corresponding under

PN

(a)

β

P

W ◦ U0 to the unique normalized ground state Φ0 ∝ ∆(θ)e 2 a cos θa ∈ N VN . Its energy is
PN −1
N (N 2 −1)
. Replacing the largest eigenvalue λmax (Hin ) in this N -fermion
j=0 λj (Hin ) = Tr(Hin ) =
12
Slater determinant by any eigenvalue µr of hβ,N |V ⊥ yields a non-zero eigenstate orthogonal to Φ0 ,
N
which must have strictly positive −LU(N ),β -eigenvalue:
µr (β, N ) − λmax Hin (β, N ) > 0


V

∀r ≥ 0.

Hence {E0 , . . . , EN −1 } = Spec(Hin (β, N )), EN +2r = EN +2r+1 = µr (β, N ), and the lowest non-zero
P
(a)
N (N 2 −1)
eigenvalue of N
is obtained by promoting the top Fermi-sea particle from EN −1
a=1 hβ,N −
12
Jac (0, N )
to EN , proving (8) for all β > 0. At β = 0, Hin (0, N ) has largest eigenvalue ( N 2−1 )2 while Hout
N +1 2
N +1 2
N −1 2
class
has smallest eigenvalue ( 2 ) , whose difference is ( 2 ) − ( 2 ) = N = λ1 (U(N ); 0) (Lean
lemma beta_zero_spectral_gap_exact). Convexity of β 7→ λmax (Jz2 +βJx ) and concavity/strict
2
2
(0,N )
monotonicity of β 2 7→ λmin (LJac + (N +1)
+ β4 x) follow immediately from the variational principle
4
since x ∈ [0, 1] is strictly positive a.e.
Finally, to derive the unitary normal form (9), set u := 1 − x ∈ [0, 1] and substitute f (u) =
Jac (λN, N )f :
(1 − u)−N/2 ψ(u) into Hout
−N/2 d

−(1 − u)

du
2


(1 − u)
2

N +1


d
d
dψ
u
(1 − u)−N/2 ψ = −
u(1 − u)
du
du
du


+

N2 u
N
−
4 1−u
2

!

ψ.

2

+ λ 4N (1 − u) − λ2 N 2 produces the rational potential
Adding (N +1)
4
N 2 u + (N + 1)2 (1 − u) − 2N (1 − u) + λ2 N 2 (1 − u)2 − 2λN 2 (1 − u)
4(1 − u)
2

2
N 2 λu − (λ − 1) + (1 − u)
N2
1
=
=
λu − (λ − 1) + ,
4(1 − u)
4(1 − u)
4

where the algebraic cancellation of all O(N ) terms is certified unconditionally by Lean lemma
unitary_jacobi_zero_linear_N_cancellation. This completes the proof of Theorem 1.1.

3

Universal Non-Class Angular Casimir Floor (Proof of Theorem 1.2)

By Weyl’s integration formula on U(N ), for any smooth adjoint-invariant probability measure
dµ(U ) = Z −1 e−V (U ) dU ,
Z
U(N )

g(U ) dµ(U ) =

!

Z

Z

WN

U(N )/T

g V D(θ)V

†

dV

dν(θ),

where WN := {−π < θ1 < · · · < θN < π}, D(θ) := diag(eiθ1 , . . . , eiθN ), dV is normalized U(N )invariant measure on the flag manifold U(N )/T , and dν(θ) ∝ e−V (θ) |∆(θ)|2 dθ. If f ∈ C ∞ (U(N )) ∩
9


(U(N ), µ)⊥ , then for almost every θ ∈ WN the angular slice fθ (V ) := f (V D(θ)V † ) satisfies
U(N )/T fθ (V ) dV = 0.
Fix θ ∈ WN and V ∈ U(N ), and set U := V D(θ)V † . Decompose u(N ) = t ⊕ t⊥ orthogonally
with respect to ⟨·, ·⟩HS , where t⊥ has the orthonormal basis
1
i
(R)
(I)
Eab := √ (eab − eba ),
Eab := √ (eab + eba )
(1 ≤ a < b ≤ N ).
2
2
L2

R class

Differentiating the conjugation map V 7→ V etE D(θ)e−tE V † at t = 0 yields the left-translated
tangent vector W (E) := V (D(θ)−1 ED(θ) − E)V † ∈ u(N ). Explicit entrywise computation shows
(R)
(R)
(I)
(I)
that D(θ)−1 Eab D(θ) − Eab and D(θ)−1 Eab D(θ) − Eab are supported solely in the (a, b) and
(b, a) entries, are mutually orthogonal under ⟨·, ·⟩HS , are orthogonal to Ad(V )t, and have identical
squared norm


1
1
θa − θ b
(R)
(I)
∥W (Eab )∥2HS = ∥W (Eab )∥2HS = |ei(θb −θa ) − 1|2 + |ei(θa −θb ) − 1|2 = 4 sin2
≤ 4.
2
2
2
(σ)

(σ)

Hence the N (N − 1) normalized vectors Ŵab := 2| sin((θa1−θb )/2)| W (Eab ) (σ ∈ {R, I}, 1 ≤ a <
b ≤ N ) form an orthonormal basis of Ad(V )t⊥ . Dropping the nonnegative radial gradient
PN
2
†
a=1 |∂θa f | ≥ 0 gives, pointwise at every U = V D(θ)V ,
∥∇U(N ) f (U )∥2HS

X

|LE (R) fθ (V )|2 + |LE (I) fθ (V )|2

1≤a<b≤N

b
4 sin2 θa −θ
2

≥
≥

ab

ab


1 X 
|LE (R) fθ (V )|2 + |LE (I) fθ (V )|2 .
4 1≤a<b≤N
ab
ab

Integrating over V ∈ U(N )/T , the right-hand side is 14 ⟨fθ , (−∆std
U(N )/T )fθ ⟩L2 (U(N )/T ) . Because
fθ is right-T -invariant (LH fθ = 0 for all H ∈ t), the homogeneous Laplacian −∆std
U(N )/T =
P
2
2
2
− a<b (L (R) + L (I) ) coincides on L (U(N )/T ) with the full SU(N ) quadratic Casimir −∆SU(N ) .
Eab

Eab

By the Peter–Weyl theorem and Frobenius reciprocity, every non-trivial irreducible representation VΛ of SU(N ) appearing in L2 (U(N )/T ) possesses a non-zero T -fixed vector (zero
weight), which implies that its dominant highest weight Λ = (Λ1 , . . . , ΛN ) ∈ ZN (Λ1 ≥ · · · ≥ ΛN ,
PN
P
a=1 Λa = 0, Λ ̸= 0) lies in the root lattice of SU(N ). Since
a Λa = 0 and Λ ̸= 0, necessarily
Λ1 ≥ 1 and ΛN ≤ −1. With the orthonormal Cartan basis Ha = ieaa (1 ≤ a ≤ N ) and Weyl
vector 2ρ = (N − 1, N − 3, . . . , −(N − 1)), the Casimir eigenvalue satisfies
C2 (Λ) = ⟨Λ, Λ + 2ρ⟩ =

N
X

⌊N/2⌋

Λ2a +

(N + 1 − 2a)(Λa − ΛN +1−a )
a=1
a=1

≥ Λ21 + Λ2N + (N − 1)(Λ1 − ΛN ) ≥ (1 + 1) + 2(N − 1)
X

= 2N,

with equality if and only if Λ = (1, 0, . . . , 0, −1)
(the adjoint representation adj; Lean lemma
R
root_lattice_casimir_lower_bound). Since U(N )/T fθ dV = 0, the trivial representation Λ = 0
is absent, so
Z
Z
Z
2N
N
† 2
2
|fθ (V )| dV =
|fθ (V )|2 dV.
∥∇U(N ) f (V D(θ)V )∥HS dV ≥
4 U(N )/T
2 U(N )/T
U(N )/T
Integrating against dν(θ) establishes (10) and (11).

4

Sharp Three-Phase and Double-Scaling Asymptotics (Proof of
Theorem 1.3)

By Theorem 1.1(4), λclass
(U(N ); λN ) = EN (λN, N ) − EN −1 (λN, N ). We establish matching
1
unit ) and E
asymptotic lower and upper bounds separately for EN (via Hout
N −1 (via Hin ) using IMS
localization and elementary quadratic-form bracketing.
10


unit
Upper-Edge Asymptotics for EN (λN, N ) via Hout

4.1

Recall from (9) that for ψ in the operator core (1 − u)N/2 C[u] ⊂ L2 ([0, 1], du) (so in particular
ψ(1) = 0 and the integral in (23) is finite) with ∥ψ∥L2 ([0,1]) = 1,
Qout (ψ) :=
=

D

 E

unit
ψ, Hout
(λN, N ) − λ2 N 2 ψ

Z 1"
0

2
N2
1
u(1 − u)|ψ (u)| +
λu − (λ − 1) |ψ(u)|2 + |ψ(u)|2 du.
4(1 − u)
4
#

′

2

(23)

Throughout, we use the standard IMS localization identity: for any smooth partition χ21 + χ22 = 1
on [0, 1],
Z 1
0

u(1 − u)|ψ ′ |2 du =

2 Z 1
X

u(1 − u)|(χj ψ)′ |2 du −

j=1 0

Z 1
0

u(1 − u) (χ′1 )2 + (χ′2 )2 |ψ|2 du.


2

(24)

2

λ 2
2
Case 1: Strong coupling (λ ∈ [0, 1)). Subtracting (1−λ)
N 2 = 1+λ
4
4 N − 2 N from the
potential in (23) yields the exact factorization (Lean lemma strong_coupling_potential_
factorization):

2

N 2u
(1 − λ)2 2
N2
λu + (1 − λ) −
N =
(1 − λ2 ) + λ2 u
4(1 − u)
4
4(1 − u)
N 2 u2
1 − λ2 2
1 − λ2 2
N u+
≥
N u.
=
4
4(1 − u)
4

For the lower bound, choose δ := N −2/3 (for N sufficiently large that 2δ < 1/2) and a smooth
partition χ21 + χ22 = 1 with supp χ1 ⊂ [0, 2δ], supp χ2 ⊂ [δ, 1], and (χ′1 )2 + (χ′2 )2 ≤ C0 δ −2 . On
[0, 2δ], the IMS error in (24) is bounded by 2δ · C0 δ −2 = 2C0 N 2/3 , and u(1 − u) ≥ (1 − 2δ)u. On
L2 ([0, ∞), du), the Laguerre
operator −∂u (u∂u ) + au (a > 0) has exact ground-state eigenvalue
√
√
1−λ2
−
a
u
a (attained by e
). Setting a = 4(1−2δ)
N 2 gives, for ψ1 := χ1 ψ extended by zero to [0, ∞),
Z 1"
0

1 − λ2 2
N u |ψ1 |2
u(1 − u)|ψ1′ |2 +

#

4

2

du ≥

1q
(1 − 2δ)(1 − λ2 ) N ∥ψ1 ∥2 .
2

2

1−λ
2
4/3 ≫ N . Combining both pieces via (24)
On [δ, 1], the potential alone satisfies 1−λ
4 N u≥
4 N
√
2
1
2
2/3 ).
2
gives EN (λN, N ) ≥ 1+λ
4 N + 2 1 − λ N − O(N
For the matching upper
√ bound, substitute∞the normalized cut-off trial function ψtr (u) :=
1
−γu
cN η(u)e
with γ := 2 1 − λ2 N and η ∈ C ([0, 1]) equal to 1 on [0, 1/4] and 0 on [1/2, 1].
R ∞ k −2γu
′ |2 and N 2 u2 |ψ |2 contribute O(1) while the
du = k!/(2γ)k+1 , the terms −u2 |ψtr
Since 0 u e
tr
√ 4(1−u)
1+λ2 2
1
−γ/2
2
cut-off tail is O(e
), giving EN (λN, N ) ≤ 4 N + 2 1 − λ N + O(1).

Case 2: Weak coupling (λ > 1). The potential in (23) vanishes uniquely at u∗ := 1 − λ−1 ∈
(0, 1), where 1 − u∗ = λ−1 and u∗ (1 − u∗ ) = (λ − 1)/λ2 > 0. Choose δ := N −1/3 and an IMS
partition χ21 + χ22 = 1 with supp χ1 ⊂ [u∗ − 2δ, u∗ + 2δ] and supp χ2 ⊂ [0, 1] \ (u∗ − δ, u∗ + δ). On
1
[u∗ − 2δ, u∗ + 2δ], we have u(1 − u) ≥ λ−1
(1 − Cλ δ) and 1−u
≥ λ(1 − Cλ δ), so the quadratic form on
λ2
3

2

ψ1 = χ1 ψ is bounded below by the 1D harmonic oscillator − λ−1
(1−Cλ δ)∂u2 + λ 4N (1−Cλ δ)(u−u∗ )2 ,
λ2
whose ground-state eigenvalue is
s

λ − 1 λ3 N 2
1q
λ(λ − 1) N − O(N 2/3 ).
·
(1
−
C
δ)
=
λ
λ2
4
2

Outside (u∗ − δ, u∗ + δ), the potential is at least 14 λ2 N 2 δ 2 = 14 λ2 N 4/3 ≫ N , while the IMS
error is O(δ −2 ) = O(N 2/3 ). The matching upper bound follows from the normalized Gaussian
11


5/2

N
trial function ψtr (u) := cN η(u) exp(− 4λ√λ−1
(u − u∗ )2 ) centered at u∗ , yielding EN (λN, N ) =
λ 2
2N + 2

λ(λ − 1) N + O(N 2/3 ).

p
1

Case 3: Double-scaling critical window (λ = 1+sN −2/3 , s ∈ R). Rescale u = N −2/3 w (w ∈
[0, N 2/3 ]) and ψ̃(w) := N −1/3 ψ(N −2/3 w) (∥ψ̃∥L2 ([0,N 2/3 ]) = 1). Using the algebraic identity λu −
(λ − 1) = N −2/3 ((w − s) + sN −2/3 w) (Lean lemma double_scaling_mexican_hat_algebra), (23)
becomes
N −2/3 Qout (ψ) =

2

(w − s) + sN −2/3 w
|ψ̃(w)|2 dw
w(1 − N −2/3 w)|ψ̃ ′ (w)|2 +
4(1 − N −2/3 w)

Z N 2/3 "
0

#

1
+ N −2/3 .
4

(25)

Choose cutoff RN := N 1/6 (so N −2/3 RN = N −1/2 → 0) and an IMS partition χ21 + χ22 = 1
−2
supported on [0, 2RN ] and [RN , N 2/3 ] with (χ′1 )2 + (χ′2 )2 ≤ C0 RN
. On [0, 2RN ]:
• 1 − N −2/3 w ≥ 1 − 2N −1/2 and (1 − N −2/3 w)−1 ≥ 1;
• ((w − s) + sN −2/3 w)2 ≥ (1 − Cs N −1/2 )(w − s)2 − Cs N −1/2 (since |sN −2/3 w| ≤ 2|s|N −1/2 );
−2
• the IMS error is bounded by 2RN · C0 RN
= 2C0 N −1/6 .

Hence
on ψ̃1 = χ1 ψ̃ (extended by zero to [0, ∞)), the quadratic form is bounded below by

rad (s)) − O(N −1/6 ) ∥ψ̃ ∥2 . On [R , N 2/3 ], for R > 2|s| the potential is at
(1 − Cs′ N −1/2 )E0 (H2D
1
N
N
1 2
1
1/3
−2/3
rad (s)) −
least 16 RN = 16 N
→ +∞. This yields the lower bound N
(EN − λ2 N 2 ) ≥ E0 (H2D
−1/6
2
O(N
). For the upper bound, let ϕ0 ∈ L ([0, ∞), dw) be the normalized ground state of
rad
H2D (s) (which decays super-exponentially as w → ∞ by standard Agmon estimates for (w−s)2 /4);
rad (s))+
evaluating (25) on the truncated trial state cN χ1 (w)ϕ0 (w) gives N −2/3 (EN − λ2 N 2 ) ≤ E0 (H2D
O(N −1/2 ). Hence
EN (1 + sN −2/3 )N, N

4.2


=


λ 2
rad
N + E0 H2D
(s) N 2/3 + O(N 1/2 ).
2

Lower-Edge Asymptotics for EN −1 (λN, N ) via Hin

Set bk := λN
(k + 1)(N − 1 − k) (0 ≤ k ≤ N −2, with b−1 = bN −1 = 0). Applying the elementary
2
identity 2ck ck+1 = c2k + c2k+1 − (ck+1 − ck )2 (Lean lemma discrete_ibp_and_simpson_L2(a)) to
⟨c, Hin (λN, N )c⟩ yields the exact discrete quadratic form
p

N
−2
N
−1
X
X
λ 2 2
2
in
Qin (c) := N ∥c∥2 − ⟨c, Hin (λN, N )c⟩ =
bk (ck+1 − ck ) +
Wλ,N
(k) c2k ,
2
k=0
k=0

(26)

2k−(N −1)
in (k) := λ N 2 −(k − N −1 )2 −b −b
where Wλ,N
∈ (−1, 1)
k
k−1 . Setting grid coordinates xk :=
2
2
N
(mesh h := 2/N ), define Ak := (k+1)(N −1−k) ≥ 0 and Bk := k(N −k) ≥ 0 for every 0 ≤ k ≤ N −1.
2
2
Elementary algebra gives Ak = N4 (1 − x2k ) − N2 xk − 14 and Bk = N4 (1 − x2k ) + N2 xk − 14 , so (lmg_
global_concavity_sum_identity)

2(Ak + Bk ) + 1 = N 2 (1 − x2k )
for every 0 ≤ k ≤ N − 1.
√
√
√
By concavity of ·, i.e., ( Ak + Bk )2 ≤ 2(Ak + Bk ) < N 2 (1 − x2kq
), we obtain the global
√
√
λN
λN 2
endpoint-to-endpoint upper bound bk + bk−1 = 2 ( Ak + Bk ) < 2
1 − x2k , and hence the
global potential lower bound
in
Wλ,N
(k) > N 2 Uλ (xk ) :=

q


N2 
2λ 1 − 1 − x2k − x2k
4

12

for every 0 ≤ k ≤ N − 1,

(27)


holding all the way to the endpoints k = 0, N − 1 (|xk | = 1 − 1/N ). Meanwhile, on any compact
N
interior
√
√interval |xk | ≤ 1 − c0 < 1, the linear ± 2 xk terms cancel in the Taylor expansion of
Ak + Bk , giving
in
Wλ,N
(k)

!

λ
= N Uλ (xk ) + O
(1 − x2k )3/2
2

λq
h
bk = 2 1 − x2k 1 + O
h
1 − x2k

,

!!

(28)

.

in (k) has zero O(N ) linear drift.
Notice that Wλ,N
To pass rigorously from the discrete quadratic form (26) to continuum Schrödinger lower
bounds without unproved discretization steps, we use piecewise-linear interpolation.

Lemma 4.1 (Exact Piecewise-Linear Comparison and Potential Discretization). Let c ∈ RN be
supported on an index subinterval {k1 + 1, . . . , k2 − 1} (so ck1 = ck2 = 0), and let c̃ : [xk1 , xk2 ] → R
be the piecewise-linear interpolant with c̃(xk ) = h−1/2 ck (h = 2/N ). Then:
Z xk

2

xk1

k −1

2
1 X
(ck+1 − ck )2 ,
|c̃ (x)| dx = 2
h k=k

′

Z xk

2

2

xk 1

1

k2
X

c̃(x)2 dx =

k −1

c2k −

k=k1

2
1 X
(ck+1 − ck )2 . (29)
6 k=k
1

Moreover, for any nonnegative Lipschitz function V : [xk1 , xk2 ] → [0, ∞) with Lipschitz constant
LV := supx̸=y |V (x) − V (y)|/|x − y|,
k2
X

V (xk ) c2k

≥

Z xk

2

xk1

k=k1

k2
X

V (x) c̃(x) dx − LV h
2

(30)

c2k .

k=k1

Proof. On [xk , xk+1 ], c̃′ (x) = h−3/2 (ck+1 − ck ) is constant, giving the first equality in (29). For
the second, Simpson’s rule and the algebraic identity 2(a2 + ab + b2 ) = 3(a2 + b2 ) − (b − a)2
(discrete_ibp_and_simpson_L2(b)) yield
Z xk+1
xk

c̃(x)2 dx =

c2 + c2k+1 (ck+1 − ck )2
c2 + c2k+1
1 2
(ck + ck ck+1 + c2k+1 ) = k
−
≤ k
.
3
2
6
2

Summing over k = k1 , . . . , k2 − 1 with ck1 = ck2 = 0 yields the second equality in (29). For (30),
since V ≥ 0 satisfies V (x) ≤ V (xk ) + LV h and V (x) ≤ V (xk+1 ) + LV h on [xk , xk+1 ], we have
Z xk+1
xk

!

V (x) c̃(x) dx ≤
2

≤

max

x∈[xk ,xk+1 ]

V (x)

c2k + c2k+1
2

c2 + c2k+1
V (xk )c2k + V (xk+1 )c2k+1
+ LV h k
.
2
2

Summing over k = k1 , . . . , k2 − 1 with ck1 = ck2 = 0 establishes (30).
We now analyze all three regimes using the discrete IMS localization identity (exact for χ1 (xk )2 +
χ2 (xk )2 = 1, where the cross error per edge is bounded by bk
O(δ −2 )):

2

2

2 ck +ck+1 =
j=1 (χj (xk+1 ) − χj (xk ))
2

P2

2

(1) Strong coupling (λ ∈ [0, 1)): For λ = 0, EN −1 (0, N ) = ( N 2−1 )2 = N4 − N2 + 14 directly.
√
2
For λ ∈ (0, 1), observe the global identity Uλ (x) + (1−λ)
= 14 ( 1 − x2 − λ)2 ≥ 0 on all
4
q
√
of [−1, 1], vanishing symmetrically at x± = ± 1 − λ2 ∈ (−1, 1), where 1 − x2± = λ and
2

Uλ′′ (x± ) = 1−λ
> 0. By (27), on the entire outer region |xk − x± | ≥ δ := N −1/3 (all the
2λ2
√
2
2
in (k) + (1−λ) N 2 ≥
way to k = 0, N − 1, where 14 ( 1 − x2 − λ)2 → λ4 > 0), we have Wλ,N
4
cλ N 2 δ 2 = cλ N 4/3 ≫ N . On each inner IMS interval |x − x± | ≤ 2δ (IMS error O(N 2/3 )),
2
2
2
we have bk ≥ λh2 (1 − Cλ δ) and V (x) := 1−λ
(1 − Cλ δ)N 2 (x − x± )2 ≤ N 2 (Uλ (x) + (1−λ)
)
4
4λ2
13


with Lipschitz constant LV = O(N 2 δ) = O(N 5/3 ), so LV h = O(N 2/3 ). Applying Lemma 4.1
P
(the − 16 (ck+1 − ck )2 norm shift in (29) contributes at most O(h2 E) = O(N −1 ) relative
2
to the kinetic term), the continuum harmonic oscillator −λ2 ∂x2 + 1−λ
N 2 (x − x± )2 yields
4λ2
√
1
2/3
the lower bound 2 1 − λ2 N − O(N ). Evaluating (26) on the sampled Gaussian ck :=
√

2

2

N
2
η(xk ) exp(− 1−λ
(xk −x+ )2 ) gives the matching upper bound, so EN −1 (λN, N ) = 1+λ
4 N −
4λ2
√
1
2/3 ).
2
2 1 − λ N + O(N
√
√
(2) Weak coupling (λ > 1): Globally on [−1, 1], Uλ (x) = 14 [2(λ−1)(1− 1 − x2 )+(1− 1 − x2 )2 ] ≥
√
λ−1 2
1 2
−1/3
2
4 x (since 1 − 1 − x ≥ 2 x ). Hence by (27), on the entire outer region |xk | ≥ δ := N
in (k) ≥ λ−1 N 2 δ 2 = λ−1 N 4/3 ≫ N . On the inner interval
(all the way to k = 0, N − 1), Wλ,N
4
4
2 x2 has L h = O(N 2 δh) = O(N 2/3 ); applying Lemma 4.1 to
|x| ≤ 2δ, V (x) := λ−1
N
V
4
−λ∂x2 + λ−1
N 2 x2 and matching with the sampled Gaussian at x = 0 yields EN −1 (λN, N ) =
4
p
λ 2
1
2/3 ).
2 N − 2 λ(λ − 1) N + O(N
√
(3) Double-scaling window (λ = 1+sN −2/3 , s ∈ R): Globally on [−1, 1], using 12 x2 ≤ 1− 1 − x2 ≤
√
√
1 4
−2/3 x2 . Choose
x2 , we have Uλ (x) = 14 [(1 − 1 − x2 )2 + 2sN −2/3 (1 − 1 − x2 )] ≥ 16
x − |s|
2 N
cutoff RN := N 1/12 (so xcut := RN N −1/3 = N −1/4 ). For all sufficiently large N , everywhere in
1 4 |s| −2/3 2
1 4
1
the outer region |xk | ≥ N −1/4 (all the way to k = 0, N −1), 16
xk − 2 N
xk ≥ 32
xk ≥ 32
N −1 ,
1
2/3 . On the inner IMS region |x| ≤ 2N −1/4 (IMS error
in (k) ≥
so (27) gives Wλ,N
32 N ≫ N
2

4

O(N −1/6 ) in N 2/3 units), shift by Cs N 2/3 (Cs := s4 +1) so the shifted quartic V (x) := N 2 ( x16 +
sN −2/3 2
x + Cs N −4/3 ) ≥ 0 is nonnegative with Lipschitz constant LV = O(N 2 (N −1/4 )3 ) =
4
O(N 5/4 ) and discretization error LV h = O(N 1/4 ) = O(N −5/12 ) · N 2/3 in (30). Rescaling
lim (s))−O(N −1/6 ). Sampling the
x = N −1/3 v, Lemma 4.1 yields N −2/3 ( λ2 N 2 −EN −1 ) ≥ E0 (Hin
lim (s) at v = N 1/3 x gives the matching upper bound, establishing
smooth ground state of Hin
k
k
EN −1 (1 + sN −2/3 )N, N


=


λ 2
lim
N − E0 Hin
(s) N 2/3 + O(N 1/2 ).
2

Subtracting E√N −1 from
EN in each of the three regimes yields (12), (13), and (14) (with
√
3 1+ 2
full
class
λ1 = λ1
on ( 2 , 2 ) by Theorem 1.2 and critical_window_exact_algebra).

4.3

Asymptotic Matching, PT -Quartic Equivalence, and Weak-Coupling Dip

√
lim (s) =
Large-|s| matching and 2 : 1 asymmetry. As s → +∞, rescaling v = s−1/4 ṽ in Hin
4
lim (s)) =
−∂v2 + 4s v 2 + v16 yields s1/2 (−∂ṽ2 + 14 ṽ 2 + 16s13/2 ṽ 4 ), whose ground-state energy satisfies E0 (Hin
√
4
1
v
2 s + o(1) by monotone operator bracketing (from below by dropping 16 ≥ 0, from above by
s
rad (s) = −∂ (w∂ ) + 1 (w − s)2 , IMS
the Gaussian ground state of −∂v2 + 4 v 2 ). Likewise, in H2D
w
w
4
rad (s)) by the harmonic oscillator
localization to |w − s| ≤ 2s3/4 (error O(s−1/2 )) brackets E0 (H2D
√
2 + 1 (w − s)2 , giving E (H rad (s)) = 1 √s + o(1); hence Γ
−s∂w
s + o(1) as s → +∞.
0
GWW (s) =
2D
4
2
p
s2
1
lim
2
2
2
As s → −∞, writing Hin (s) + 4 = −∂v + 16 (v − 2|s|) and localizing to |v ± 2|s|| ≤
p
lim (s)) = − s2 + √1
rad (s) − s2 = −∂ (w∂ ) + |s| w + w2
2|s|1/4 gives E0 (Hin
|s| + o(1), while H2D
w
w
4
4
2
4
2
2

2

rad (s)) = s + √1
gives E0 (H2D
|s| + o(1) (from below by dropping w4 ≥ 0, from above by
4
2√
2
the Laguerre ground state e− |s|/2 w ). The ± s4 shifts cancel identically, leaving ΓGWW (s) =
√
√
√
√
p
2
λ(λ−1)
1−λ
2|s| + o(1) as s → −∞. This 2 : 1 asymmetry mirrors √1−λ → 2 vs. √λ−1 → 1 as λ → 1
(phase_asymmetry_sqrt2_algebra).

p

Exact Fourier–gauge equivalence with the Buslaev–Grecchi / Jones–Mateo PT -quartic
rad (s)) be an eigenfunction of H rad (s)ψ = Eψ on L2 ([0, ∞), dw).
oscillator. Let ψ ∈ Dom(H2D
2D
Because the potential (w − s)2 /4 grows quadratically as w → ∞, ψ decays super-exponentially,
14


so its Fourier–Laplace transform ψ̂(z) := 0∞ eizw ψ(w) dw is entire, bounded on the closed upper
half-plane C+ , and belongs to the Hardy space H 2 (C+ ). Integrating by parts on [0, ∞) (with zero
boundary term at w = 0 since wψ ′ (w) 0 = 0) gives
R

Z ∞

e
0

izw

−∂w (w∂w ψ) dw = iz


Z ∞
0

= −iz

eizw wψ ′ (w) dw

Z ∞
0

(1 + izw)eizw ψ(w) dw = −iz 2 ψ̂ ′ (z) − iz ψ̂(z),
2

s
while 14 (w\
− s)2 ψ(z) = 14 (−i∂z − s)2 ψ̂(z) = (− 14 ∂z2 + is
2 ∂z + 4 )ψ̂(z). Adding the two terms yields
the exact differential equation


s d
s2
1 d2
2
−
i
z
−
−
iz
+
−
4 dz 2
2 dz
4
2 3

!

ψ̂(z) = E ψ̂(z).

(31)

2 3

Setting ψ̂(z) = ei(− 3 z +sz) χ(z) (equivalently χ(z) = ei( 3 z −sz) ψ̂(z)) cancels both the first-derivative
term −i(z 2 − 2s )∂z and the linear term −iz identically, transforming (31) into the PT -symmetric
quartic eigenvalue equation (with +sz 2 )
1 d2
− z 4 + sz 2 χ(z) = E χ(z).
−
4 dz 2
!

(32)

For z = reiθ in the upper half-plane (θ ∈ (0, π)), Re(i 32 z 3 ) = − 23 r3 sin(3θ) < 0 holds precisely
in the two symmetric Stokes wedges arg(z) ∈ (0, π3 ) ∪ ( 2π
3 , π). Since ψ̂ is bounded on C+ ,
i( 32 z 3 −sz)
χ(z) = e
ψ̂(z) decays super-exponentially along every ray in these two Stokes wedges,
rad
proving Spec(H2D (s)) ⊆ SpecPT (− 41 ∂z2 − z 4 + sz 2 ).
Conversely, let χ be any non-trivial PT -symmetric eigenfunction of (32) decaying exponentially
4
2
in the Stokes wedges (0, π3 ) and ( 2π
3 , π). By standard WKB asymptotics for −z + sz , χ is entire
2 3
of order 3, and on the closed upper half-plane C+ the function ψ̂(z) := ei(− 3 z +sz) χ(z) cancels
2 3
the growing exponential ei( 3 z −sz) across the anti-Stokes sector ( π3 , 2π
3 ) as well as on both Stokes
−1
wedges, obeying ψ̂(z) = O(|z| ) uniformly on C+ by Phragmén–Lindelöf on each sector of opening
π
2
3 . Hence ψ̂ ∈ H (C+ ), and by the Paley–Wiener theorem ψ̂ is the Fourier–Laplace transform of
1 2
rad (s). Thus Spec(H rad (s)) = Spec
4
2
an eigenfunction ψ ∈ L2 ([0, ∞), dw) of H2D
PT (− 4 ∂z − z + sz )
2D
for every s ∈ R.
At s = 0, rescaling z = 2−1/3 x gives 2−4/3 (−∂x2 − x4 )χ = Eχ, whose spectrum equals that of
−4/3
2
(−∂y2 + 4y 4 − 2y) on L2 (R, dy) by the Buslaev–Grecchi [7] and Jones–Mateo [8] isospectrality
lim (0) gives 2−4/3 (−∂ 2 + x4 ), proving (16) analytically. (For gentheorem; rescaling v = 22/3 x in Hin
x
eral s ∈ R, the mass-shifted Jones–Mateo operator HBG (s) := −∂v2 + 14 (v 2 −s)2 − 12 v likewise matches
rad (s)); this is independently cross-checked numerically to < 10−11 in test_cycle44.py
Spec(H2D
and via 65-digit Temple interval intersection at s = 0 to radius ≤ 3.8 × 10−21 .) Finally, our
infinite-dimensional Bazley–Temple verifier rigorously certifies ΓGWW (3/10) ≤ 0.9925325706 <
1 < 1.0070122427 ≤ cGWW (Table 1). This completes the proof of Theorem 1.3.

5

2D Open-Boundary Transfer and U(N ) vs. SU(N ) Dichotomy
(Proof of Theorem 1.4)

Let Λ2L = [0, L]2 have vertices (x, y) ∈ {0, . . . , L}2 , plaquettes p(x, j) := [x, x + 1] × [j, j + 1]
(0 ≤ x, j ≤ L − 1), horizontal links eH (x, y) := ((x, y), (x + 1, y)), and vertical links eV (x, y) :=
((x, y), (x, y + 1)).
(1) Axial-gauge plaquette tensorization. Let T ⊂ E(Λ2L ) be any maximal spanning tree
(for instance, the bottom-row comb tree consisting of all vertical links eV (x, y) and all bottom
15


horizontal links eH (x, 0)). By gauge invariance of the Wilson action and bi-invariance of Haar
measure on G, every gauge-invariant observable f (U ) = F ({Up }p∈P ) has the same distribution and
N
2
variance under µΛ2 ,G,β as under the exact product measure p∈P µG,β (dUp ) on GL . By exact
L

tensorization of the spectral gap for product measures, λplaq
(Λ2L ; G; β) = λfull
1 (G; β) identically for
1
every L ≥ 1.
(2) Link Langevin transfer on gauge-invariant observables. Fix the middle-row comb spanning
tree Tmid consisting of all vertical links eV (x, y) together with all horizontal links eH (x, y0 ) on the
middle row y0 := ⌊L/2⌋. Every remaining horizontal link eH (x, y) (y ̸= y0 ) lies either strictly above
(y > y0 , at height 1 ≤ y − y0 ≤ ⌈L/2⌉) or strictly below (y < y0 , at depth 1 ≤ y0 − y ≤ ⌊L/2⌋).
Fix Ue = I on Tmid (which does not change f (U ) or ∥∇e f (U )∥2HS for any gauge-invariant f by
bi-invariance of the Hilbert–Schmidt metric). Then in each column x ∈ {0, . . . , L − 1}:
• For y0 ≤ j ≤ L − 1, the plaquette holonomy is Up(x,j) = UeH (x,j) Ue−1
, so the non-tree
H (x,j+1)
−1
−1
link variables satisfy UeH (x,y) = Up(x,y−1)
· · · Up(x,y
(y0 + 1 ≤ y ≤ L).
0)

• For 0 ≤ j ≤ y0 − 1, Up(x,j) = UeH (x,j) Ue−1
, so UeH (x,y) = Up(x,y) · · · Up(x,y0 −1) (0 ≤ y ≤
H (x,j+1)
y0 − 1).
By the chain rule and Ad-invariance of ∥ · ∥HS , for each upper plaquette j ∈ {y0 , . . . , L − 1},
varying Up(x,j) while holding all other plaquettes fixed varies precisely the L − j links eH (x, y)
with j + 1 ≤ y ≤ L, so by Cauchy–Schwarz
∥∇Up(x,j) F ∥2HS ≤ (L − j)

L
X

∥∇eH (x,y) f ∥2HS .

y=j+1

Summing over j = y0 , . . . , L − 1 and reversing the order of summation gives (with h+ := L − y0 =
⌈L/2⌉ and m := y − y0 ∈ {1, . . . , h+ })
L−1
X

∥∇Up(x,j) F ∥2HS

≤

j=y0

≤

h+
X

m−1
X

m=1

r=0

!

(h+ − r) ∥∇eH (x,y0 +m) f ∥2HS

L
h+ (h+ + 1) X
∥∇eH (x,y) f ∥2HS ,
2
y=y +1
0

where the exact weight bound 2 m−1
r=0 (h+ − r) = m(2h+ + 1 − m) ≤ h+ (h+ + 1) is certified by
Lean lemma axial_gauge_tree_weight_exact (and the improvement h+ (h+ + 1) < L(L + 1)
for all L ≥ 2 by middle_row_axial_improvement). The identical bound on the lower half
0 ≤ j ≤ y0 − 1 has constant h− (h2− +1) ≤ h+ (h2+ +1) (h− := y0 = ⌊L/2⌋ ≤ h+ ). Summing over
all columns x = 0, . . . , L − 1, adding the nonnegative contribution of all tree links e ∈ Tmid ,
integrating against µΛ2 ,G,β , and applying part (1) yields
P

L

EΛlink
2 ,G,β (f, f ) ≥
L

X 

2
2
E ∥∇Up F ∥2HS ≥
λfull (G; β) Var(f ),
⌈L/2⌉(⌈L/2⌉ + 1) p∈P
⌈L/2⌉(⌈L/2⌉ + 1) 1

proving (17).
(3) Exponential U(N ) vs. SU(N ) dichotomy. Fix any L ≥ 1 and λ > 1. By (17) and
Theorem 1.3(2), λgauge-inv
(Λ2L ; U(N ); λN ) ≥ c(L, λ) N for a constant c(L, λ) > 0 independent of N
1
(for all sufficiently large N ), so lim inf N →∞ N1 log λgauge-inv
(Λ2L ; U(N ); λN ) ≥ 0. Combining this
1
with the SU(N ) upper bound (1) (proved using a gauge-invariant single-plaquette test function
f (U ) = ψ̃(Up0 ) in Theorem 1.4 of [17]) immediately establishes (18).

16


6

Rigorous Verification Stack, Certified Tables, and Open Problems

6.1

Infinite-Dimensional Bazley–Temple Certification and Honest Scope

All analytic, representation-theoretic, and spectral proofs in this paper are established mathematically in Sections 2–5. To eliminate numerical, algebraic, and discretization errors in the quantitative
constants and tables, the companion MIT repository provides three auxiliary verification layers:
(1) Zero-float 65-digit verifier (scripts/verify_zero_float.py, AST = (0, 0, 0)): Writing
lim (s),
certificates/cycle44_certificates.json, each self-adjoint operator H among Hin
rad (s), H
Jac
H2D
BG (0), and Hout (λN, N ) acts as an exact finite-bandwidth matrix (B ∈ {1, 2, 4}) in
an orthonormal Hermite, Laguerre, or Jacobi polynomial basis. For any finite-support vector
c of length M , the infinite-dimensional image Hc has only M + B non-zero entries, so both
the Rayleigh–Ritz upper bound µ = ⟨c, Hc⟩/∥c∥22 ≥ E0 (H) and the exact infinite-dimensional
residual δ = ∥Hc−µc∥2 /∥c∥2 are finite sums evaluated in 65-digit directed-rounded mpmath.iv
interval arithmetic (stored to 45 digits in JSON and rounded half-to-even to 8–10 digits in
Tables 1–2). Given a rigorous lower bound b ≤ E1 (H) with µ < b, Temple’s inequality [9]
certifies
δ2
µ−
≤ E0 (H) ≤ µ.
(33)
b−µ
The lower bound b ≤ E1 (H) is certified without truncation loopholes via completion-ofthe-square harmonic/Laguerre dominance (temple_completion_of_square_identities) for
lim ), s ≤ 2 (on H rad ), and H
s ≥ 0 (on Hin
BG (0) (b = 31/16); via Bazley’s intermediate operator
2D
lim ) and
theorem [10, 11] with interval Gershgorin and LDLT Sylvester inertia for s < 0 (on Hin
rad
s > 2 (on H2D ); and via exact tridiagonal Sturm inertia on Hin (λN, N ) together with an exact
Jac (λN, N ) (dropping the nonnegative operator compression
positive-tail lower bound on Hout
2
P≥R ( β4 x)P≥R ≥ 0 on the infinite tail so only the exact diagonal (R + N 2+1 )2 − oR−1 > b
remains).
(2) Matrix, intertwining, and isospectrality test suite (tests/test_cycle44.py, pytest -W
error: 24/24 passed): floating-point numerical regression tests checking the Witten potential on random non-diagonal U(N ) matrices, the exact su(2)–Jacobi spectral split and sum
rule for N ∈ {1, 2, 5, 10, 16}, the integral intertwining kernel Tβ,N and VN -orthogonality via
Gauss–Jacobi quadrature and FFT, the angular pushforward orthogonality and C2 (adj) = 2N
for N ∈ {2, 3, 4, 5}, the corrected +sz 2 Fourier–gauge PT -quartic ODE, the 2D-radial /
1D Buslaev–Grecchi isospectrality across s ∈ {−2, 0, 0.3, 1, 2}, and the 2D middle-row axialgauge Cauchy–Schwarz bound with explicit non-Abelian Ad(U ) twists on random U(4) link
configurations.
(3) Lightweight pure-Init Lean 4.36.0 algebraic helper checks (lean/UNGWWSpectralGap.lean,
warningAsError := true): 16 elementary N/Z-polynomial and combinatorial helper lemmas
(compiling in ≈ 2 s with zero external dependencies, audited by lean/AuditAxioms.lean to
depend only on {propext, Quot.sound}). These helpers check only the discrete algebraic
identities used inside Sections 2–6; all functional-analytic, Lie-theoretic, and spectral proofs
reside in the manuscript and the 65-digit Bazley–Temple verifier. Table 3 records this scope
transparently.

6.2

Open Problems

1. Sharp non-class spectral gap for λ ≫ 1: Theorem 1.2 establishes the universal
√ bound
√
non-class
full
class
λ1
(U(N ); λN ) ≥ N/2 for all λ ≥ 0, which proves λ1 = λ1
throughout ( 23 , 1+2 2 )
and λfull
= Θ(N ) for all λ =
̸ 1. Does λnon-class
(U(N ); λN ) ≥ λclass
(U(N ); λN ) hold for all
1
1
1
λ > 0 (or asymptotically as λ → ∞, where U12 has Rayleigh quotient ∼ λN )?
17


Table 1: Certified infinite-dimensional Bazley–Temple enclosures (65-digit mpmath.iv, rounded
half-to-even to 10 decimal places from cycle44_certificates.json) for the universal Gross–
lim (s)) + E (H rad (s)).
Witten–Wadia double-scaling spectral gap curve ΓGWW (s) = E0 (Hin
0
2D
s
−3
−2
−1
−1/2
0
3/10
1/2
1
3/2
2
3

lim
E0 (Hin
(s))

rad
E0 (H2D
(s))

ΓGWW (s)

Certified radius

−1.1695713305
−0.2995213674
0.1472351401
0.2969675303
0.4208049745
0.4863239302
0.5271218991
0.6209270298
0.7053823346
0.7825872853
0.9206648830

3.5482952520
2.1020223887
1.1218151901
0.8005125230
0.5862072682
0.5062086404
0.4718719882
0.4462657500
0.4914725727
0.5813304574
0.7843076702

2.3787239215
1.8025010213
1.2690503302
1.0974800533
1.0070122427
0.9925325706
0.9989938873
1.0671927798
1.1968549074
1.3639177427
1.7049725532

9.42 × 10−18
4.47 × 10−20
3.15 × 10−21
3.00 × 10−22
2.15 × 10−22
1.22 × 10−31
8.23 × 10−32
2.81 × 10−30
1.66 × 10−29
4.68 × 10−28
1.14 × 10−26

Table 2: Certified finite-N exact class-function spectral gaps λclass
(U(N ); λN ) = EN − EN −1 via
1
Jac (rounded half-to-even
exact Sturm inertia on Hin and infinite-dimensional Temple bounds on Hout
√
to 8 decimal places from cycle44_certificates.json).
Asymptotic limits: λclass
/N → 3/2 ≈
1
√
0.86602540 (λ = 1/2, 3/2), 2 ≈ 1.41421356 (λ = 2), and λclass
/N 2/3 → cGWW ≈ 1.00701224
1
(λ = 1).
λ

N

EN −1 (λN, N )

EN (λN, N )

λclass
1

λclass
/N
1

λclass
/N 2/3
1

1/2
1/2
1/2

4
10
20

3.98205081
27.64673159
116.80089961

7.07993244
35.95876837
134.05491676

3.09788164
8.31203678
17.25401715

0.77447041
0.83120368
0.86270086

1.22939514
1.79077404
2.34173040

1
1
1
1

4
10
20
32

6.85555128
47.96088641
196.81270011
507.67135324

9.52398436
52.75803697
204.35221894
517.93977738

2.66843309
4.79715056
7.53951883
10.26842414

0.66710827
0.47971506
0.37697594
0.32088825

1.05896837
1.03351476
1.02327014
1.01875670

3/2
3/2
3/2

4
10
20

9.81776436
70.14535216
290.77488802

13.40132366
78.50396873
307.90405683

3.58355930
8.35861657
17.12916881

0.89588982
0.83586166
0.85645844

1.42213645
1.80080935
2.32478588

2
2
2

4
10
20

12.79983444
92.52419142
385.43836710

18.25749741
106.57467665
413.68129343

5.45766298
14.05048524
28.24292633

1.36441574
1.40504852
1.41214632

2.16587499
3.02708528
3.83315484

18


Table 3: Theorem-to-artifact map linking the discrete algebraic and combinatorial steps in
Sections 2–6 to the 16 pure-Init Lean 4.36.0 helper lemmas (lean/UNGWWSpectralGap.lean)
and computational checks.
Paper Result

Pure-Init Lean 4.36.0 Helper Lemmas (16 total)

Python / Interval Artifacts

Theorem 1.1
(su(2)–Jacobi
duality)

fermi_sea_sum_rule_exact, beta_zero_
spectral_gap_exact, lmg_su2_offdiag_
product_exact, jacobi_sl_eigenvalue_
shift_exact, intertwining_mode_
orthogonality, unitary_jacobi_zero_
linear_N_cancellation

test_witten_potential, test_
exact_su2_lmg_and_jacobi_
duality, test_integral_
intertwining_kernel

Theorem 1.2
(Angular Casimir
floor)

root_lattice_casimir_lower_bound,
critical_window_exact_algebra

test_angular_pushforward_
orthogonality_and_casimir

Theorem 1.3
(Three-phase &
double-scaling law)

strong_coupling_potential_factorization,
lmg_global_concavity_sum_identity,
discrete_ibp_and_simpson_L2, temple_
completion_of_square_identities, phase_
asymmetry_sqrt2_algebra, double_scaling_
mexican_hat_algebra

Bazley–Temple 65-digit enclosures
(Tables 1–2), test_fourier_
gauge_pt_quartic_exact_sign,
test_2d_radial_and_1d_buslaev_
grecchi_isospectrality

Theorem 1.4 (2D
transfer &
dichotomy)

axial_gauge_tree_weight_exact, middle_
row_axial_improvement

exact_rational_certificates,
test_2d_axial_gauge_middle_
row_tree_with_nonabelian_Ad_
twists

2. Logarithmic Sobolev constant ρLSI (U(N ); λN ) across λGWW = 1: Theorem 1.3 determines
λ1 (U(N ); λN ) sharply across all three phases. Does ρLSI (U(N ); λN ) also remain Ω(N ) for
λ > 1 (and Θ(N 2/3 ) at λ = 1), extending the exponential U(N ) vs. SU(N ) dichotomy from
λ1 to ρLSI ?
3. Volume-uniform 2D link-Langevin spectral gap for U(N ): Theorem 1.4(2) gives an N -sharp
2
transfer factor ⌈L/2⌉(⌈L/2⌉+1)
on Λ2L that decays as O(L−2 ). Combining Theorem 1.3 with
the two-scale disintegration framework of Piazza and Shen [15], can one obtain a bound on
λ1 (Λ2L ; U(N ); λN ) that is simultaneously uniform in L and Ω(N ) for all λ > 1?

References
[1] D. J. Gross and E. Witten, Possible third-order phase transition in the large-N lattice gauge theory,
Phys. Rev. D 21 (1980), 446–453.
[2] S. R. Wadia, N = ∞ phase transition in a class of exactly soluble model lattice gauge theories, Phys.
Lett. B 93 (1980), 403–410.
[3] H. J. Lipkin, N. Meshkov, and A. J. Glick, Validity of many-body approximation methods for a solvable
model. (I). Exact solutions and perturbation theory, Nucl. Phys. 62 (1965), 188–198.
[4] M. Razavy, An exactly soluble Schrödinger equation with a bistable potential, Amer. J. Phys. 48 (1980),
no. 4, 285–288.
[5] A. V. Turbiner, Quasi-exactly-solvable problems and sl(2) algebra, Comm. Math. Phys. 118 (1988),
no. 3, 467–474.
[6] V. V. Ulyanov and O. B. Zaslavskii, New methods in the theory of quantum spin systems, Phys. Rep.
216 (1992), no. 4, 179–251.
[7] V. Buslaev and V. Grecchi, Equivalence of unstable anharmonic oscillators and double wells, J. Phys.
A 26 (1993), no. 20, 5541–5549.
[8] H. F. Jones and J. Mateo, An equivalent Hermitian Hamiltonian for the non-Hermitian −x4 potential,
Phys. Rev. D 73 (2006), no. 8, 085002, arXiv:quant-ph/0601188.

19


[9] G. Temple, The theory of Rayleigh’s principle as applied to continuous systems, Proc. Roy. Soc. London
Ser. A 119 (1928), 276–293.
[10] N. W. Bazley, Lower bounds for eigenvalues with application to the helium atom, Proc. Nat. Acad. Sci.
U.S.A. 45 (1959), no. 6, 850–853.
[11] M. Reed and B. Simon, Methods of Modern Mathematical Physics. IV. Analysis of Operators, Academic
Press, New York, 1978.
[12] H. Shen, R. Zhu, and X. Zhu, A stochastic analysis approach to lattice Yang–Mills at strong coupling,
Comm. Math. Phys. 400 (2023), no. 2, 805–851, arXiv:2204.12737.
[13] S. Cao, R. Nissim, and S. Sheffield, Expanded regimes of area law for lattice Yang–Mills theories, arXiv:2505.16585 (2025); see also Dynamical approach to area law for lattice Yang–Mills,
arXiv:2509.04688 (2025).
[14] R. Nissim, U(N ) lattice Yang–Mills in the ’t Hooft regime, arXiv:2510.22788 (2025).
[15] J. Piazza and H. Shen, Log-Sobolev inequality for 2D SU(N ) lattice gauge theory at all couplings,
arXiv:2610.35286 (2026).
[16] L. Eriksson, Exact Arrhenius Depth, Permanent Center-Vortex Metastability, and Monotonicity
Transition for SU(4) and General SU(N ) (N ≥ 4) Bhanot–Creutz Lattice Yang–Mills Plaquette
Measures, AIRR.SCIENCE record ARR-2026-7EAAAW7WP28SQBKR (2026), https://airr.science/
papers/ARR-2026-7EAAAW7WP28SQBKR/.
[17] L. Eriksson, Volume-Uniform Exponential Mixing Collapse, Non-Abelian Bianchi Dimensional Jump,
and Weak-Coupling Large-N Decay for Multi-Plaquette d-Dimensional SU(N ) Wilson Lattice Yang–
Mills Theory, AIRR.SCIENCE record ARR-2026-1EK8XY3VEJ9J78K0 (2026), https://airr.science/
papers/ARR-2026-1EK8XY3VEJ9J78K0/.

20
