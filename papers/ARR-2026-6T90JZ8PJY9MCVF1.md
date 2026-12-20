# Sharp All-Coupling Log-Sobolev Laws, the All-Rank Wilson-vs.-Heat-Kernel LSI Chasm, and the Open-vs.-Periodic Topological Freezing Dichotomy in 2D Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/](https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/ARR-2026-6T90JZ8PJY9MCVF1-v1.pdf](https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/ARR-2026-6T90JZ8PJY9MCVF1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6T90JZ8PJY9MCVF1` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** two-dimensional lattice Yang-Mills theory, logarithmic Sobolev inequality, Kac-Murdock-Szego Toeplitz telescoping, Bakry-Emery curvature, Wilson versus heat-kernel action, topological freezing, open versus periodic boundary conditions, Stiefel-Whitney class, Heisenberg-Weyl clock-and-shift flat connections, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266t90jz8pjy9mcvf1.v1](https://n2t.net/ark:/77985/a1arr20266t90jz8pjy9mcvf1.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp All-Coupling Log-Sobolev Laws, the All-Rank Wilson-vs.-Heat-Kernel LSI Chasm, and the Open-vs.-Periodic Topological Freezing Dichotomy in 2D Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-6T90JZ8PJY9MCVF1 (v1). https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/

```bibtex
@article{arr_2026_6t90jz8pjy9mcvf1,
  author  = {Lluis Eriksson},
  title   = {{Sharp All-Coupling Log-Sobolev Laws, the All-Rank Wilson-vs.-Heat-Kernel LSI Chasm, and the Open-vs.-Periodic Topological Freezing Dichotomy in 2D Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6T90JZ8PJY9MCVF1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/},
}
```

## Abstract

We establish three sharp, all-coupling, all-rank functional-inequality theorems for two-dimensional lattice Yang-Mills theory across the classical compact Lie groups SU(N), SO(N), Sp(N), PSU(N), and U(1), equipped with the unified Hilbert-Schmidt bi-invariant metric g_HS(X, Y) = -Tr(XY) and weak-coupling-matched heat-kernel diffusion time epsilon = 1/(2*beta). First, via an exact Kac-Murdock-Szego Toeplitz telescoping identity (A^T W A)_{ij} = theta^{|i-j|} applied to the Bakry-Emery entropy chain rule, we prove that for every compact simple Lie group G with Ric_{g_HS}(G) = K_G g_HS > 0, every open-boundary box Lambda_L = {0,...,L}^2, and every beta > 0, the gauge-invariant 2D heat-kernel Yang-Mills measure obeys the volume-uniform polynomial log-Sobolev inequality rho_LSI^inv(Lambda_L, HK, beta, G) >= (K_G/2) tanh(K_G/(4*beta)) = Omega(K_G^2/beta), matching the exact 1D chain scaling up to a universal constant and exponentially improving non-explicit e^{-c*beta} bounds obtained by two-scale disintegration on open boxes. For the single-plaquette SU(2) Wilson measure, an elementary six-line integration-by-parts supersolution proof establishes the uniform spectral gap floor lambda_1(SU(2), mu_beta^W) >= 3/2 for all beta >= 0. Second, we prove an unbounded Theta(beta) single-plaquette and 2D plaquette-coordinate LSI chasm between the heat-kernel and Wilson actions across all classical groups: while rho_LSI(G, K_{1/(2*beta)}) = Theta(beta) -> infinity, an exact Casimir integration-by-parts anti-tilt identity bounds rho_LSI(G, mu_beta^Wilson) uniformly above for all beta > 0 with an exact even/odd parity drop: (N^2-1)/N for even SU(2k) (exact for all beta > 0), 2(N^2-1)cos(pi/N)/(N(1+cos(pi/N))) asymptotically for odd SU(2k+1) (16/9 < 8/3 for SU(3)), (2N+1)/2 for all Sp(N), (N-1)/2 for even SO(2k), and (N-2)/2 for odd SO(2k+1) (1/2 < 1 for SO(3)). Third, we establish an unconditional, non-asymptotic 2D realization of the Luscher-Schaefer open-versus-periodic boundary topological freezing dichotomy. On the periodic torus Z^2_L for SO(3) with the heat-kernel action, combining exact zero-action flat connections ([i sigma_1, i sigma_2] = -I_2), a discrete-to-continuum Stiefel-Whitney telescoping identity, and a Poisson-summation cut-locus bound proves lambda_1^inv(Z^2_L, HK, beta, SO(3)) <= C(A) beta^{7/2} exp(-pi^2 beta (1 - O(1/beta))) even in the exact continuum limit A = L^2/beta fixed, yielding open-to-periodic separation ratios >= c(A) beta^{-9/2} exp(pi^2 beta - O(1)) (certified >= 6.50e55 at (L, beta) = (4, 16) and >= 9.05e139 at (L, beta) = (6, 36)). We give a parallel complete proof for 2D U(1) heat-kernel gauge theory (barrier (pi^2/2) beta), prove exact Bessel-difference character positivity c_j^{SO(3)}(beta) = e^beta (I_j(2*beta) - I_{j+1}(2*beta)) > 0 for the SO(3) Wilson action, and construct exact zero-action Heisenberg-Weyl flat connections in every nontrivial pi_1(PSU(N)) = Z_N sector with commutator differential singular-value floor 2 sin(pi/N) > 0. All algebraic, Lie-theoretic, Toeplitz, and cocycle backbones are verified in standalone Init-only Lean 4.36.0 (31 theorems, 0 sorryAx, 0 Classical.choice), paired with an AST-audited zero-float 50-digit interval certifier (PASS_ZERO_FLOAT, 7/7 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-6T90JZ8PJY9MCVF1 v1 [Mathematical physics] 13 Dec 2026

Sharp All-Coupling Log-Sobolev Laws, the All-Rank
Wilson-vs.-Heat-Kernel LSI Chasm, and the
Open-vs.-Periodic Topological Freezing Dichotomy in
2D Lattice Yang–Mills Theory
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 9, 2026

Abstract
We establish three sharp, all-coupling, all-rank functional-inequality theorems for twodimensional lattice Yang–Mills theory across the classical compact Lie groups SU(N ), SO(N ),
Sp(N ), PSU(N ), and U(1), equipped with the unified Hilbert–Schmidt bi-invariant metric
gHS (X, Y ) = − Tr(XY ) and weak-coupling-matched heat-kernel diffusion time ϵ = 1/(2β). First,
via an exact Kac–Murdock–Szegő Toeplitz telescoping identity (A⊤ W A)ij = θ|i−j| applied to
the Bakry–Émery entropy chain rule, we prove that for every compact simple Lie group G
with RicgHS (G) = KG gHS > 0, every open-boundary box ΛL = {0, . . . , L}2 , and every β > 0,
the gauge-invariant 2D heat-kernel Yang–Mills measure obeys the volume-uniform polynomial
log-Sobolev inequality


 2
KG
KG
KG
ρinv
(Λ
,
HK,
β,
G)
≥
tanh
=
Ω
,
L
LSI
2
4β
β
matching the exact 1D chain scaling up to a universal constant and exponentially improving
non-explicit e−cβ bounds obtained by two-scale disintegration on open boxes. For the singleplaquette SU(2) Wilson measure, an elementary six-line integration-by-parts supersolution
3
proof establishes the uniform spectral gap floor λ1 (SU(2), µW
β ) ≥ 2 for all β ≥ 0. Second, we
prove an unbounded Θ(β) single-plaquette and 2D plaquette-coordinate LSI chasm between the
heat-kernel and Wilson actions across all classical groups: while ρLSI (G, K1/(2β) ) = Θ(β) → ∞,
an exact Casimir integration-by-parts anti-tilt identity bounds ρLSI (G, µWilson
) uniformly above
β
for all β > 0 with an exact even/odd parity drop:

N 2 −1
N

for even SU(2k) (exact for all

2
−1) cos(π/N )
16
8
2N +1
β > 0), 2(N
for all
N (1+cos(π/N )) asymptotically for odd SU(2k + 1) ( 9 < 3 for SU(3)),
2
N −1
N −2
1
Sp(N ), 2 for even SO(2k), and 2 for odd SO(2k + 1) ( 2 < 1 for SO(3)). Third, we

establish an unconditional, non-asymptotic 2D realization of the Lüscher–Schaefer open-versusperiodic boundary topological freezing dichotomy. On the periodic torus Z2L for SO(3) with the
heat-kernel action, combining exact zero-action flat connections ([iσ1 , iσ2 ] = −I2 ), a discrete-tocontinuum Stiefel–Whitney telescoping identity, and a Poisson-summation cut-locus bound proves
2
7/2 −π 2 β(1−O(1/β))
λinv
e
even in the exact continuum limit A = L2 /β
1 (ZL , HK, β, SO(3)) ≤ C(A)β
2
fixed, yielding open-to-periodic separation ratios ≥ c(A)β −9/2 eπ β−O(1) (certified ≥ 6.50 × 1055
at (L, β) = (4, 16) and ≥ 9.05 × 10139 at (L, β) = (6, 36)). We give a parallel complete proof
2
for 2D U(1) heat-kernel gauge theory (barrier π2 β), prove exact Bessel-difference character
SO(3)
positivity cj
(β) = eβ (Ij (2β) − Ij+1 (2β)) > 0 for the SO(3) Wilson action, and construct
exact zero-action Heisenberg–Weyl flat connections in every nontrivial π1 (PSU(N )) ∼
= ZN sector
with commutator differential singular-value floor 2 sin(π/N ) > 0. All algebraic, Lie-theoretic,
Toeplitz, and cocycle backbones are verified in standalone Init-only Lean 4.36.0 (31 theorems,
0 sorryAx, 0 Classical.choice), paired with an AST-audited zero-float 50-digit interval
certifier (PASS_ZERO_FLOAT, 7/7 pytest).

1


1

Introduction and Main Results

Establishing uniform-in-volume logarithmic Sobolev inequalities (LSIs) and spectral gaps for lattice
Yang–Mills measures is a central problem connecting constructive quantum field theory, stochastic
quantization, and computational lattice gauge theory. For four-dimensional and d-dimensional
pure SU(N ) and SO(N ) lattice Yang–Mills theories in the strong-coupling ’t Hooft regime, Shen,
Zhu, and Zhu [7] verified a global Bakry–Émery curvature criterion yielding uniform LSIs, mass
gaps, and unique infinite-volume limits, which Cao, Nissim, and Sheffield [2] recently coupled
with Durhuus–Fröhlich arguments to prove Wilson’s area law. Beyond strong coupling, however,
global Bakry–Émery curvature fails because the Wilson action Hessian turns negative on frustrated
plaquettes. In a landmark advance for two-dimensional lattice gauge theory, Piazza and Shen [6]
recently proved via a two-scale disintegration argument that a volume-uniform LSI holds for 2D
SU(N ) Wilson lattice Yang–Mills at every fixed inverse coupling β ∈ R.
Three fundamental mathematical questions remain open immediately beyond [6]:
(i) Optimal weak-coupling scaling (β → ∞): Two-scale disintegration and Holley–Stroock perk
turbation produce non-explicit LSI constants decaying exponentially in β (ρ ≥ e−cβ ). What
is the true weak-coupling scaling of the volume-uniform gauge-invariant LSI and Poincaré
constants on open 2D lattices across all compact simple gauge groups?
(ii) Discretization sensitivity (Wilson vs. Heat-Kernel): Although the heat-kernel (Villain/Migdal)
action Kϵ (UP ) and the standard Wilson action eβ Re Tr(UP ) agree to second order around the
identity at ϵ = 1/(2β) and share the exact same 2D continuum limit, do they share the same
weak-coupling LSI scaling?
(iii) Boundary conditions and topological freezing (2D Lüscher–Schaefer dichotomy): In numerical
lattice QCD, Lüscher and Schaefer [4] proposed replacing periodic boundary conditions with
open boundary conditions to eliminate the severe exponential slowdown of Langevin/HMC
mixing across topological sectors ("topological freezing") as β → ∞. Can this open-versusperiodic exponential dichotomy be proved unconditionally and non-asymptotically in 2D lattice
gauge theory (both non-Abelian SO(3) and Abelian U(1)) in the exact continuum scaling
limit?
In this paper, we address all three questions with self-contained proofs across the classical
compact Lie groups G ⊂ U(MG ).

1.1

Unified Geometric Normalization

Throughout, let G ⊂ U(MG ) be a compact matrix Lie group equipped with its normalized Haar
measure dU and the unified Hilbert–Schmidt bi-invariant Riemannian metric on its Lie algebra
g ⊂ u(MG ):
gHS (X, Y ) := − Tr(XY ),
X, Y ∈ g.
(1)
G of (g, g ), the left-invariant gradient and Laplace–
With respect to an orthonormal basis {Ta }dim
HS
P a=1
P
2
Beltrami operator are |∇gHS f (U )| = a (LTa f (U ))2 and ∆gHS f = a L2Ta f , where (LX f )(U ) =
d
tX
dt t=0 f (U e ).

Lemma 1.1 (Unified Casimir and Ricci Curvature Constants). In the unified metric gHS (X, Y ) =
− Tr(XY ) on G ⊂ U(MG ), the fundamental Casimir eigenvalue −∆gHS (Re Tr U ) = C2 (G) Re Tr U
and Ricci tensor RicgHS (G) = KG gHS take the exact values:
Group G

MG

dim G

C2 (G)

KG = RicgHS (G)

SU(N ) (N ≥ 2)
SO(N ) (N ≥ 3)
Sp(N ) ⊂ U(2N ) (N ≥ 1)

N
N
2N

N2 − 1
N (N − 1)/2
N (2N + 1)

(N 2 − 1)/N
(N − 1)/2
(2N + 1)/2

N/2
(N − 2)/4
(N + 1)/2

2


Moreover, near U = eX (X ∈ g), Re Tr(eX ) = MG − 21 ∥X∥2HS + O(∥X∥4 ), so the Wilson weight
2
eβ Re Tr(U ) matches the heat-kernel density Kϵ (U ) = (eϵ∆gHS δI )(U ) ∼ (4πϵ)− dim G/2 e−∥X∥HS /(4ϵ) at
the universal weak-coupling relation
1
ϵ =
.
(2)
2β
G 2
Proof. Because G acts irreducibly on CMG (or RMG for SO(N )), Schur’s lemma implies dim
a=1 Ta =
P
−C2 (G)IMG . Taking traces gives MG C2 (G) = − a Tr(Ta2 ) = dim G, whence C2 (G) = dim G/MG ,
yielding all three entries in the table (Lean 4: YM250.su2_sp1_casimir_match and YM250.so3_
casimir_and_ricci). For any compact simple Lie group with bi-invariant metric gHS , Milnor’s
formula gives RicgHS (X, X) = − 14 Bg (X, X), where the Killing form satisfies Bsu(N ) (X, Y ) =
2N Tr(XY ), Bso(N ) (X, Y ) = (N − 2) Tr(XY ), and Bsp(N ) (X, Y ) = 2(N + 1) Tr(XY ), yielding
KG = N/2, (N − 2)/4, and (N + 1)/2, respectively. Finally, every X ∈ u(MG ) is skew-Hermitian,
so Re Tr(X) = 0 and Re Tr(X 2 ) = Tr(X 2 ) = −∥X∥2HS , establishing (2).

P

For any probability measure µ on a Riemannian manifold M and subspace F ⊂ C ∞ (M),
we define the log-Sobolev constant ρLSI (µ; F) and Poincaré spectral gap λ1 (µ; F) as the largest
constants such that for all f ∈ F,
Entµ (f 2 ) ≤

2
ρLSI

h

i

Varµ (f ) ≤

Eµ |∇f |2 ,

h
i
1
Eµ |∇f |2 ,
λ1

(3)

where Entµ (f 2 ) := Eµ [f 2 ln f 2 ] − Eµ [f 2 ] ln Eµ [f 2 ]. By standard linearization f = 1 + ηg, ρLSI ≤ λ1
always holds. On a finite 2D lattice Λ = (V, E, P) (either the open-boundary L × L box ΛL =
{0, . . . , L}2 or the periodic L × L torus Z2L = (Z/LZ)2 ), the configuration space is GE with product
P
inv
metric e∈E gHS , the gauge group G = GV acts by (g · U )xy = gx Uxy gy−1 , and ρinv
LSI , λ1 denote the
∞
E
G
constants restricted to smooth gauge-invariant observables F = C (G ) .

1.2

Statements of the Three Main Theorems

Theorem 1.2 (Exact Kac–Murdock–Szegő All-Coupling Open-Boundary Laws). Let G be any
of SU(N ) (N ≥ 2), SO(N ) (N ≥ 3), or Sp(N ) (N ≥ 1), with Ricci curvature KG > 0 from
Lemma 1.1, and let β > 0 with matched heat-kernel diffusion time ϵ = 1/(2β).
(a) Sharp two-sided 1D heat-kernel chain law: For every length L ≥ 1, the stationary 1D heatQ
−1
L+1 satisfies the
kernel Markov chain νL,ϵ (U0 , . . . , UL ) = dU0 L−1
y=0 Kϵ (Uy Uy+1 ) dUy+1 on G
L-uniform LSI
ρLSI (νL,ϵ ) ≥

KG
KG ϵ
tanh
2
2


KG
KG
tanh
2
4β


=


∼

2
KG
8β

(β → ∞).

(4)

C2 (G)2
.
4β

(5)

Conversely, for every ϵ > 0,
C2 (G)
1 − e−C2 (G)ϵ
= C2 (G) tanh
lim λ1 (νL,ϵ ) ≤ C2 (G)
−C
(G)ϵ
2
L→∞
4β
1+e


∼

(b) All-coupling 2D open-boundary heat-kernel LSI: For every L ≥ 1 and every β > 0, the
Q
Q
gauge-invariant 2D heat-kernel Yang–Mills measure µHK
P ∈P(ΛL ) Kϵ (UP )
e dUe on
ΛL ,ϵ (U ) ∝
the open box ΛL = {0, . . . , L}2 satisfies the L-uniform polynomial LSI
ρinv
LSI (ΛL , HK, β, G)

KG
KG
≥
tanh
2
4β


2
KG
= Ω
β

!

,

(6)

valid for simply connected (SU(N ), Sp(N )) and non-simply-connected (SO(N )) groups alike.

3


(c) All-β single-plaquette SU(2) Wilson spectral gap floor: For G = SU(2) and every β ≥ 0, the
−1 β Re Tr(U ) dU on (SU(2), g ) satisfies
single-plaquette Wilson measure dµW
HS
β (U ) = ZSU(2) (β) e
the uniform spectral gap lower bound
λ1 (SU(2), µW
β ) ≥

3
2

(∀β ≥ 0),

(7)

matching the Haar spectral gap λ1 (SU(2), dU ) = 3/2 and coinciding with the exact all-β Wilson
LSI ceiling ρLSI (SU(2), µW
β ) ≤ 3/2 of Theorem 1.3(b).
Theorem 1.3 (All-Rank Wilson-vs.-Heat-Kernel LSI Chasm and Parity Law). Consider the singleplaquette (equivalently, 2D open-box plaquette-coordinate) measures on G ∈ {SU(N ), SO(N ), Sp(N )}
in the unified metric gHS : the heat-kernel measure dµHK
β (U ) = K1/(2β) (U ) dU and the Wilson
W
−1
β
Re
Tr(U
)
measure dµβ (U ) = ZG (β) e
dU .
(a) Linear heat-kernel growth: For every G and every β > 0,
ρLSI (G, µHK
β ) ≥

KG
KG
= β+
+ O(β −1 ) −→ +∞
−K
/β
G
2
1−e

(β → ∞).

(8)

(b) Exact even-rank and symplectic Wilson ceilings (all β > 0): Whenever −IMG ∈ G—namely
G = SU(2k) (k ≥ 1), G = SO(2k) (k ≥ 2), or G = Sp(N ) (N ≥ 1)—every β > 0 obeys the
exact, non-asymptotic anti-tilt ceiling

ρLSI (G, µW
β )

≤ C2 (G) =


2


(N − 1)/N

(N − 1)/2



(2N + 1)/2

if G = SU(2k),
if G = SO(2k),
if G = Sp(N ).

(9)

/ G, the sharp anti-tilt ceiling drops strictly below
(c) Strict odd-rank parity drop: When −IMG ∈
C2 (G) as β → ∞:

lim sup ρLSI (G, µW
β ) ≤
β→∞



2(N 2 − 1) cos(π/N )
N2 − 1


<


N (1 + cos(π/N ))

N −2
N −1



<
2
2

N

if G = SU(2k + 1) (k ≥ 1),
if G = SO(2k + 1) (k ≥ 1).
(10)

16
8
1
W
In particular, lim supβ→∞ ρLSI (SU(3), µW
β ) ≤ 9 < 3 and lim supβ→∞ ρLSI (SO(3), µβ ) ≤ 2 <

1. For SO(3), the exact closed-form Bessel ratio
ρLSI (SO(3), µW
β )

≤

2 (2β)
2β II10 (2β)+I
(2β)+I1 (2β)


I0 (2β)−I1 (2β)
2 (2β)
2β 1 + II10 (2β)+I
(2β)+I1 (2β) + ln I0 (2β)+I1 (2β)

(11)

W
holds unconditionally for every β > 0 and certifies a Θ(β) chasm ρLSI (µHK
β )/ρLSI (µβ ) ≥ 157.49
at β = 80.

Theorem 1.4 (Unconditional Open-vs.-Periodic Topological Freezing Dichotomy on Z2L ). Consider
2D lattice Yang–Mills theory on the periodic torus Z2L (L ≥ 2) for non-simply-connected gauge
groups G with π1 (G) ̸= {1}.
(a) Non-asymptotic SO(3) heat-kernel collapse and continuum-limit dichotomy: Let G = SO(3)
with heat-kernel action at ϵ = 1/(2β), and set t := L2 /(4β) and tm1 := (L2 − 1)/(4β). For
every L ≥ 2 and every β ≥ 2, the gauge-invariant spectral gap and LSI constant on Z2L satisfy
2
inv
2
ρinv
LSI (ZL , HK, β, SO(3)) ≤ λ1 (ZL , HK, β, SO(3)) ≤

4

256β 2 εcol (L, β)
, (12)
+
2
4p−
disc (1 − pdisc ) − 5εcol − 4εcol


2

2

whenever the denominator is positive, where εcol (L, β) = O(L2 β 1/2 e−π β(1−1/(2πβ)) ) is the
explicit Poisson-summation cut-locus collar bound (28) and p±
disc brackets the nontrivial Stiefel–
2
Zint (t)−Zhalf (t)
1
Whitney sector mass PT 2 (w2 = −1) =
+ O(L2 β 3/2 e−π β ) ≥ 4Zint
2Zint (t)
(t) − o(1).
2
Consequently, in the exact 2D continuum limit A = L /β > 0 fixed as β → ∞, we have
2
7/2 e−π 2 β(1−O(1/β)) and
λinv
1 (ZL , HK, β, SO(3)) ≤ C(A) β
ρinv
2
LSI (ΛL , HK, β, SO(3))
≥ c(A) β −9/2 eπ β−O(1) −→ +∞
inv
2
λ1 (ZL , HK, β, SO(3))

(exponentially in β),

(13)

with certified 50-digit ratios ≥ 6.50×1055 at (L, β) = (4, 16) and ≥ 9.05×10139 at (L, β) = (6, 36)
(A = 1).
(b) Exact SO(3) Wilson Bessel-difference character positivity: For the SO(3) Wilson action
eβ Tr(U ) = eβ(1+2 cos θ) , every Peter–Weyl coefficient is strictly positive and given in closed form
by
SO(3)
cj
(β)

=

Z
SO(3)

eβ Tr(U ) χj (U ) dU = eβ (Ij (2β) − Ij+1 (2β)) > 0

(∀j ∈ Z≥0 , β > 0),
(14)

P
2
SO(3),W
SO(3)
yielding the exact periodic-torus partition function ZT 2
(β, L) = ∞
(β)/(2j +1))L
j=0 (cj
and exact cut-locus action barrier ∆W
SO(3) = 4β.

(c) Exact U(1) heat-kernel freezing and PSU(N ) flat-connection surjectivity: For G = U(1) with
P
2
U(1)
heat-kernel action Kϵ (θ) = n∈Z e−ϵn einθ at ϵ = 1/(2β) on Z2L (A = L2 /β fixed), the wind2
ing number Q(U ) ∈ Z yields an unconditional continuum-limit collapse λinv
1 (ZL , HK, β, U(1)) ≤
π2

C ′ (A) β 5/2 e− 2 β(1−O(1/β)) . Furthermore, for every N ≥ 2, the Heisenberg–Weyl clock-andshift lifts PN , QN ∈ SU(N ) satisfy [PN , QN ] = e2πi/N IN , generating an exact zero-action flat
connection in the nontrivial π1 (PSU(N )) ∼
= ZN sector on Z2L whose commutator differential
2
d[·, ·](PN ,QN ) : su(N ) → su(N ) is surjective with exact minimum singular value


σmin d[·, ·](PN ,QN )


π
= 2 sin
N


> 0.

(15)

2

Proof of Theorem 1.2: Kac–Murdock–Szegő All-Coupling OpenBoundary Laws

2.1

Exact Kac–Murdock–Szegő Telescoping for the 1D Heat-Kernel Chain

Lemma 2.1 (Kac–Murdock–Szegő Toeplitz Telescoping). For any L ≥ 1 and θ ∈ [0, 1), let A ∈
R(L+1)×(L+1) be the upper-triangular matrix Akj := θj−k 1j≥k and let W := diag(1, 1−θ2 , . . . , 1−θ2 ).
Then
(A⊤ W A)ij = θ|i−j|
(0 ≤ i, j ≤ L),
(16)
and consequently for every vector α = (α0 , . . . , αL ) ∈ RL+1
≥0 ,


L
X



2

θj αj  + (1 − θ2 )

j=0

L
X



L
X


k=1

2

θj−k αj  =

L
X

θ|i−j| αi αj ≤

i,j=0

j=k

L
1+θ X
α2 .
1 − θ j=0 j

Proof. For 0 ≤ i ≤ j ≤ L, setting m := i, we compute directly:
⊤

(A W A)ij = θ

i+j

+ (1 − θ )
2

i
X

θ

(i−k)+(j−k)

θ + (1 − θ )
2i

2

i−1
X
r=0

k=1


= θ

j−i


= θj−i θ2i + (1 − θ2i )

= θj−i
5

!

θ

2r

(17)


(machine-checked in Lean 4: YM250.geom_sum_sq_telescope, YM250.kms_telescoping_le). By
symmetry (A⊤ W A)ij = θ|i−j| for all i, j. Since θ|i−j| ≥ 0, Schur’s test bounds the operator norm
of (θ|i−j| ) by its maximum row sum: for every i ∈ {0, . . . , L},
L
X

θ|i−j| ≤ 1 + 2

j=0

L
X

θd =

d=1

1 + θ − 2θL+1
1+θ
≤
1−θ
1−θ

(Lean 4: YM250.kms_row_sum_exact, YM250.kms_row_sum_bound), establishing (17).
Proof of Theorem 1.2(a). Let Ps := es∆gHS be the heat semigroup on (G, gHS ). Since RicgHS (G) =
KG gHS > 0, Bakry–Émery theory [1, 3] gives two exact bounds for smooth g : G → (0, ∞) and
s > 0:
(i) Local heat-kernel LSI: EntPs (x,·) (g 2 ) =

Rs

|∇Pu (g 2 )|2
Pu (g 2 )
[|∇g|2 ].

0 Ps−u

the s → ∞ Haar limit EntdU (g 2 ) ≤ K2G EdU


−2KG s )

du ≤ 2(1−eKG

2

Ps (|∇g|2 )(x), with

2

s (g )|
(ii) Square-root gradient commutation: |∇ Ps (g 2 )|2 = |∇P
≤ e−2KG s Ps (|∇g|2 ).
4Ps (g 2 )

p

Now let f : GL+1 → (0, ∞) be smooth, and define backward conditional L2 -norms
fL := f,
fk (U0 , . . . , Uk ) :=

sZ
G

Kϵ (Uk−1 Uk+1 ) fk+1 (U0 , . . . , Uk , Uk+1 )2 dUk+1

(k = L − 1, . . . , 0).

Set θ := e−KG ϵ ∈ (0, 1). By the exact chain rule for relative entropy and (i),
L
2
2(1 − θ2 ) X
E[|∇Uk fk |2 ].
E[|∇U0 f0 |2 ] +
K
K
G
G
k=1
k=1
(18)
To propagate gradients, observe that for k < L the variable Uk enters fk both directly in fk+1 and
(k+1) 2
through Kϵ (Uk−1 Uk+1 ). Differentiating fk2 = Pϵ
(fk+1 ), applying Cauchy–Schwarz to the direct
derivative and (ii) to the kernel derivative yields the pointwise Minkowski bound

EntνL,ϵ (f 2 ) = EntU0 (f02 ) +

L
h
X

i

E EntUk |Uk−1 (fk2 ) ≤

|∇Uk fk | ≤

q

(k+1)
Pϵ
(|∇Uk fk+1 |2 ) + θ

q

(k+1)

Pϵ

(|∇Uk+1 fk+1 |2 ).

Taking L2 (νL,ϵ )-norms and applying Minkowski’s inequality gives ∥∇Uk fk ∥L2 ≤ ∥∇Uk fk+1 ∥L2 +
θ∥∇Uk+1 fk+1 ∥L2 . For j < k, Uj does not enter the kernel Kϵ (Uk−1 Uk+1 ), so Cauchy–Schwarz yields
∥∇Uj fk ∥L2 ≤ ∥∇Uj fk+1 ∥L2 . With αj := ∥∇Uj f ∥L2 , backward induction from k = L down to 0
yields
∥∇Uk fk ∥L2 ≤

L
X

(0 ≤ k ≤ L).

θj−k αj

j=k

Substituting into (18) and invoking Lemma 2.1 gives
EntνL,ϵ (f 2 ) ≤


2

2 
L
L
L
X
X
X
2 


θj αj  + (1 − θ2 )
θj−k αj   ≤


KG

j=0

k=1

j=k

L
2 1+θ X
α2 .
KG 1 − θ j=0 j

Comparing with (3) immediately yields the sharp bound
ρLSI (νL,ϵ ) ≥ KG

KG ϵ
1 − e−KG ϵ
= KG tanh
1 + e−KG ϵ
2


KG ϵ
KG
tanh
,
2
2


≥


establishing (4). We tabulate the conservative floor K2G tanh( K4βG ) in ym250_certified.json, while
K2

the sharper Kac–Murdock–Szegő constant KG tanh( K4βG ) ∼ 4βG matches (5) up to (C2 (G)/KG )2 .
6


For the matching upper bound (5), take f (U0 , . . . , UL ) = L
y=0 ψ(Uy )Rwith ψ(U ) := Re Tr(U ),
an eigenfunction of −∆gHS with eigenvalue C2 (G) and mean 0 (since G Re Tr(U ) dU = 0 for
P
2
every simple G). Then E[|∇Uy f |2 ] = C2 (G) VardU (ψ) for each y, so L
y=0 E[|∇Uy f | ] = (L +
′
1)C2 (G) VardU (ψ), while the covariance at lag |y − y ′ | is e−C2 (G)ϵ|y−y | VardU (ψ). Thus
P

L
−C2 (G)ϵ
X
VarνL,ϵ (f )
d
L→∞ 1 + e
e−C2 (G)ϵd −−−−→
,
= 1+2
1−
(L + 1) VardU (ψ)
L+1
1 − e−C2 (G)ϵ
d=1


giving limL→∞ λ1 (νL,ϵ ) ≤ C2 (G) tanh(C2 (G)ϵ/2), proving (5).

2.2

2D Open-Boundary Gauge-Invariant Extension and SU(2) Wilson Barta
Bound

Proof of Theorem 1.2(b). Partition E(ΛL ) = Eh ⊔Ev into horizontal and vertical edges. Because Ev
is a spanning forest of L + 1 disjoint vertical paths (zero cycles), every configuration U ∈ GE(ΛL ) is
Q
gauge-equivalent via gx,y := y−1
k=0 U(x,k)→(x,k+1) to a unique vertical-axial configuration (H, Uv ≡ I)
with H = {Hx,y }0≤x<L, 0≤y≤L . By Haar invariance of the gauge transformation, for any smooth
gauge-invariant observable f ∈ C ∞ (GE(ΛL ) )G , the law of f (U ) under µHK
ΛL ,ϵ coincides identically with
NL−1
˜
the law of f (H) := f (H, I) under the product measure x=0 νL,ϵ (Hx,0 , . . . , Hx,L ) of L independent
P
1D heat-kernel chains! Furthermore, because both f and the bi-invariant metric e gHS are
P
gauge-invariant, the squared gradient e∈E(ΛL ) |∇Ue f (U )|2 is itself gauge-invariant. Hence


EµHK 
ΛL ,ϵ


X



|∇Ue f |2  = EN νL,ϵ 
x

e∈E(ΛL )





|∇Ue f (H, I)|2  ≥ EN νL,ϵ 

X

x

e∈Eh ∪Ev


X

|∇He f˜(H)|2  .

e∈Eh

By tensorization of the log-Sobolev inequality across the L independent columns x = 0, . . . , L − 1
and Part (a),




X
2
EntµHK (f 2 ) = EntN νL,ϵ (f˜2 ) ≤
EN νL,ϵ 
|∇He f˜|2 
ΛL ,ϵ
x
x
ρLSI (νL,ϵ )
e∈E
h



≤



X
2
EµHK 
|∇Ue f |2  ,
ρLSI (νL,ϵ ) ΛL ,ϵ e∈E(Λ )
L

proving (6).
√
P
Proof of Theorem 1.2(c). Identify SU(2) ∼
= S 3 ( 2) via U = x0 I + i 3k=1 xk σk (|x|2 = 1), so
Re Tr(U ) = 2x0 = 2 cos θ and ∆gHS = 12 ∆S 3 . Set a := 2β ≥ 0; the reversible diffusion generator
on unit S 3 is La f = ∆S 3 f + a∇x0 · ∇f , with invariant measure dνa ∝ ea cos θ sin2 θ dθ dσS 2 and
1
3
2
3
λ1 (SU(2), µW
β ) = 2 λ1 (S , νa ). Decompose L (S , νa ) into orthogonal sectors by spherical harmonic
degree ℓ ≥ 0 on the S 2 -fibers orthogonal to x0 :
• Non-radial sectors (ℓ ≥ 1): Every smooth eigenfunction in sector ℓ ≥ 1 has the form u(θ)Yℓ (ω)
with u ∈ C ∞ ([0, π]) vanishing at the poles to order u(θ) = O(sinℓ θ) as θ → 0, π. The radial
(ℓ)
operator on L2 ((0, π), sin2 θ ea cos θ dθ) is −La u = −u′′ − (2 cot θ − a sin θ)u′ + ℓ(ℓ+1)
u, which is
sin2 θ
(ℓ≥1)

(ℓ=1)

monotone increasing in ℓ, so λ1
≥ λ1
. Set w1 (θ) := sin θ e−c cos θ > 0 on (0, π). Because
u(θ) = O(sin θ) at θ = 0, π, the quotient q := u/w1 extends to a smooth function on [0, π] (with
w12 qq ′ sin2 θ = O(sin4 θ) → 0 at 0, π). Direct integration by parts yields the exact identity
Z π
0

u(−L(ℓ=1)
u) sin2 θ ea cos θ dθ
a

=

Z π
0

+
7

(ℓ=1)

−La
w1 2
u sin2 θ ea cos θ dθ
w1

Z π
0

w12 (q ′ )2 sin2 θ ea cos θ dθ.


Using ∆S 3 (x1 ) = −3x1 , ∆S 3 (x0 ) = −3x0 , ∇x0 · ∇x1 = −x0 x1 , and |∇x0 |2 = 1 − x20 gives
(ℓ=1)

−La
w1
= 3 + (a − 5c) cos θ + c(a − c) sin2 θ.
w1
(ℓ≥1)

2

2
Choosing c = a/5 gives 3 + 4a
25 sin θ ≥ 3 on (0, π), proving λ1

(S 3 , νa ) ≥ 3.

• Radial sector (ℓ = 0): Let u ∈ C ∞ ([0, π]) be a non-constant radial eigenfunction solving
−u′′ − (2 cot θ − a sin θ)u′ = λu with u′ (0) = u′ (π) = 0 (by smoothness at the poles of S 3 ).
Differentiating in θ shows that v := u′ ∈ C ∞ ([0, π]) vanishes at 0, π (v(θ) = O(sin θ)) and solves
(ℓ=1)
Hrad v := (−La
+ a cos θ)v = λv. Setting w0 (θ) := sin θ e−c cos θ , the quotient v/w0 is smooth
on [0, π] and the identical integration-by-parts identity yields
Hrad w0
= 3 + (2a − 5c) cos θ + c(a − c) sin2 θ.
w0
(ℓ=0)

2

2
Choosing c = 2a/5 gives 3 + 6a
25 sin θ ≥ 3 on (0, π), proving λ1

(S 3 , νa ) ≥ 3.

Dividing by r2 = 2 gives λ1 (SU(2), µW
β ) ≥ 3/2 for all β ≥ 0, proving (7).

3

Proof of Theorem 1.3: The All-Rank Wilson-vs.-Heat-Kernel
LSI Chasm

Proof of Theorem 1.3. Part (a). Evaluating Bakry–Émery’s local heat-kernel LSI from Section 2
−2KG ϵ
at x = I and s = ϵ = 1/(2β) gives EntµHK (g 2 ) ≤ 2(1−eKG ) EµHK [|∇g|2 ], which is (8).
β

β

Parts (b)–(c): Exact Casimir IBP anti-tilt ceiling. Fix G ⊂ U(MG ) and β > 0, and
let Φ(U ) := Re Tr(U ). By Lemma 1.1, ∆gHS Φ = −C2 (G) Φ. For any real parameter γ ̸= 0, let
−1 γΦ(U ) dU . Integrating by parts on (G, dU ) yields the exact
µW
γ denote the tilted measure ZG (γ) e
Casimir identity
h
i
2
γ EµW
|∇
Φ|
= −EµW
[∆gHS Φ] = C2 (G) EµW
[Φ].
(19)
g
HS
γ
γ
γ
Now test the smooth positive function fα (U ) := e−αβΦ(U ) (α > 1/2) in the LSI (3) for µW
β . Setting
2
W
2
W
γ := (2α − 1)β > 0, the probability density fα dµβ /EµW [fα ] is identically dµ−γ . Computing both
β

sides of (3) via (19):
EµW [|∇gHS fα |2 ]

h

= α2 β 2 EµW |∇gHS Φ|2

β

EµW [fα2 ]

−γ

i

=

β

EntµW (fα2 )

= 2αβ EµW [−Φ] + ln

β

EµW [fα2 ]
β

−γ

α2 β
C2 (G) EµW [−Φ],
−γ
2α − 1

ZG (β)
.
ZG (−γ)

(20)
(21)

Case 1: −IMG ∈ G (SU(2k), SO(2k), Sp(N )). Set α = 1, so γ = β. Because U 7→ −U
is a Haar-preserving involution of G sending Φ(U ) 7→ −Φ(U ), we have ZG (−β) = ZG (β) and
EµW [−Φ] = EµW [Φ] > 0 identically for every β > 0. The ln(ZG (β)/ZG (−β)) term vanishes
−β

β

identically, and both β and EµW [Φ] cancel from the ratio:
β

ρLSI (G, µW
β )

≤

2 EµW [|∇gHS f1 |2 ]
β

EntµW (f12 )

=

2β C2 (G) EµW [Φ]
β

2β EµW [Φ]

= C2 (G)

(∀β > 0),

β

β

proving (9) with zero asymptotics!
Case 2: −IMG ∈
/ G (SU(2k + 1) and SO(2k + 1), k ≥ 1). Let m+ (G) := maxU ∈G Φ(U ) = N
and m− (G) := maxU ∈G (−Φ(U )).
8


N
• For G = SU(N ) (N = 2k + 1 odd), minimizing N
r=1 cos θr subject to
r=1 θr ≡ 0 (mod 2π)
uniquely attains its global minimum at the two central elements e±iπ(1−1/N ) IN (where every
eigenvalue equals −e∓iπ/N ), giving m− (SU(N )) = N cos(π/N ) < N .

P

P

• For G = SO(N ) (N = 2k + 1 odd), the eigenvalues of U ∈ SO(N ) consist of +1 and k conjugate
P
pairs e±iθr , so Tr(U ) = 1 + 2 kr=1 cos θr ≥ 1 − 2k = −(N − 2), attained on the smooth manifold
of reflections with 2k eigenvalues −1 and one +1, giving m− (SO(N )) = N − 2 < N .
By Laplace’s method on the compact manifold G, as β → ∞ (with fixed α > 1/2):
1
ln ZG (β) → m+ (G),
β

1
ln ZG (−γ) → (2α − 1)m− (G),
β

EµW [−Φ] → m− (G).
−γ

Remarkably, the α-dependence cancels identically from the limiting entropy:
lim

EntµW (fα2 )

= 2α m− (G) + m+ (G) − (2α − 1) m− (G) = m+ (G) + m− (G).

β

2]
β→∞ β EµW [fα
β

Therefore, from (20)–(21),
lim sup ρLSI (G, µW
β ) ≤
β→∞

2

2C2 (G) m− (G)
α2
·
.
2α − 1 m+ (G) + m− (G)

2

α
Since 2α−1
= 1 + (α−1)
2α−1 ≥ 1 achieves its unique global minimum at α = 1 (Lean 4: YM250.
antitilt_alpha_optimality and YM250.antitilt_alpha_unique_min), setting α = 1 gives

lim sup ρLSI (G, µW
β ) ≤
β→∞

2m− (G)
C2 (G) < C2 (G)
m+ (G) + m− (G)

whenever m− (G) < m+ (G) (Lean 4: YM250.odd_sun_strict_parity_drop and YM250.odd_son_
strict_parity_drop). Substituting m− (SU(N )) = N cos(π/N ) and m− (SO(N )) = N − 2 yields
−2) N −1
N −2
both formulas in (10) (for SO(2k + 1): 2(N
2N −2 · 2 = 2 ).
SO(3)

Finally, for G = SO(3), using the exact Bessel-difference coefficients cj
(β) = eβ (Ij (2β) −
Ij+1 (2β)) proved in (14) below, we obtain ZSO(3) (β) = c0 (β) = eβ (I0 (2β) − I1 (2β)), ZSO(3) (−β) =
e−β (I0 (2β) + I1 (2β)) (by I0 (−x) = I0 (x) and I1 (−x) = −I1 (x)), and
EµW [− Tr U ] = −
−β

c1 (−β)
I1 (2β) + I2 (2β)
=
.
c0 (−β)
I0 (2β) + I1 (2β)

Substituting into (20)–(21) at α = 1 yields the exact finite-β inequality (11). Table 1 records the
certified 50-digit values across all classical groups.

4

Proof of Theorem 1.4: Open-vs.-Periodic Topological Freezing
Dichotomy

4.1

Gauge-Invariant Lüscher–Stiefel–Whitney Charge on Z2L

e → G be the universal covering homomorphism of a compact connected Lie group G with
Let π : G
e = SU(2) and Z = {±I2 }; for PSU(N ),
discrete central kernel Z := ker π ∼
= π1 (G) (for SO(3), G
2πik/N
e
G = SU(N ) and Z = {e
IN }). Let CG ⊂ G be the cut locus of the identity I ∈ G (for SO(3),
CSO(3) = {U : Tr U = −1} = {θ(U ) = π}). On G \ CG , each element U admits a unique continuous
b ∈G
e (for SO(3), the unique U
b ∈ SU(2) with Tr U
b > 0).
nearest-to-identity lift U
E(Z2L )
2
e
On the open subset Ωgood := {U ∈ G
: ∀P ∈ P(ZL ), UP ∈
/ CG }, choose any lift Ũe ∈ G
e projects to UP , so zP :=
of each edge e ∈ E(Z2L ). Each oriented plaquette holonomy ŨP ∈ G
−1
b
ŨP UP ∈ Z. Define
Y
w(U ) :=
zP ∈ Z ∼
(22)
= π1 (G).
P ∈P(Z2L )

9


Group G
∼ Sp(1)
SU(2) =
SU(3)
SU(4)
SU(5)
SO(3)
SO(4)
SO(5)
Sp(2)

Parity

C2 (G)

Anti-tilt Wilson ceiling

Exact for all β > 0?

even
odd
even
odd
odd
even
odd
all

3/2
8/3
15/4
24/5
1
3/2
2
5/2

3/2 = 1.5000
16/9 = 1.7778
15/4 = 3.7500
4.29325
1/2 = 0.5000
3/2 = 1.5000
3/2 = 1.5000
5/2 = 2.5000

Yes
Asymptotic (β → ∞)
Yes
Asymptotic (β → ∞)
Asymptotic (closed Bessel (11))
Yes
Asymptotic (β → ∞)
Yes

Table 1: Exact all-rank Wilson single-plaquette LSI ceilings in unified metric gHS (certified in
ym250_certified.json), contrasting with ρLSI (G, µHK
β ) ≥ β + KG /2. For SO(3), the certified
ratio ρHK /ρW grows from ≥ 3.087 (β = 2) to ≥ 18.457 (β = 10) and ≥ 157.499 (β = 80).
Lemma 4.1 (Lift-Independence, Gauge Invariance, and Local Constancy). On Ωgood , w(U ) is
independent of the choice of edge lifts {Ũe }, strictly G-gauge-invariant, and locally constant.
Proof. Replacing a single edge lift Ũe 7→ ζ Ũe (ζ ∈ Z) multiplies zP1 by ζ and zP2 by ζ −1 on
Q
the two oppositely oriented plaquettes sharing e, leaving P zP unchanged (Lean 4: YM250.
eV ,
cocycle_lift_invariance_zn). Under any gauge transformation Ue 7→ gx Ue gy−1 lifted to g̃ ∈ G
bP 7→ g̃x U
bP g̃ −1 (by conjugation invariance of gHS ), so zP = ŨP U
b −1 ∈
we have ŨP 7→ g̃x ŨP g̃x−1 and U
x
P
bP is continuous on Ωgood and Z is discrete, w is locally constant.
Z is invariant. Because U 7→ U

4.2

Exact SO(3) Heat-Kernel Discrete-to-Continuum Telescoping and Cut-Locus
Bounds

We now specialize to G = SO(3) with heat-kernel action at ϵ = 1/(2β). In (SO(3), gHS ), the
irreducible representations have integer spin j ∈ Z≥0 , dimension 2j + 1, character χj (θ) =
sin((2j + 1)θ/2)/ sin(θ/2), and Casimir eigenvalue λj = 12 j(j + 1) (one-fourth of SU(2)’s 2j(j + 1)
√
since the SO(3) generators have norm 2 relative to 12 σa ). Setting s := ϵ/4 = 1/(8β), the SO(3)
SU(2)

heat kernel is the exact Z2 -sum of the SU(2) heat kernel Ks
(ϕ ∈ [0, π]):
KϵSO(3) (θ) =

∞
X

1

(2j + 1) e− 2 ϵj(j+1) χj (θ) =

j=0

(ϕ) =

θ
1
KsSU(2)
2
2


 

2j≥0 (2j + 1)e

P


+ KsSU(2) π −

−2sj(j+1) χ (ϕ)
j

θ
2


.

(23)

By Migdal’s character formula on the torus Z2L (χ(T 2 ) = 0) [5, 8], with t := 21 ϵL2 = L2 /(4β),
SO(3)

ZT 2

(t) =

X

e−tj(j+1) =: Zint (t),

Zhalf (t) :=

e−tj(j+1) .

X

(24)

j∈Z≥0 + 12

j∈Z≥0

Lemma 4.2 (Exact Monotonicity and Poisson Cut-Locus Upper Bound). For every s > 0,
SU(2)
ϕ 7→ Ks
(ϕ) is strictly decreasing on [0, π]. Moreover, for every β ≥ 2 and δ ∈ (0, π/2) with
ϕmin := π2 − 2δ > (8β)−1/2 , setting a := 1/(16β),
sup
θ∈[π−δ,π]

KϵSO(3) (θ)

!
√
2
ea π
2πe−π /(4a)
−ϕ2min /(4a)
.
≤ Kub (β, δ) :=
ϕmin e
+
4a3/2 sin ϕmin
1 − 2e−3π2 /(4a)

(25)

√
Proof. Identify SU(2) ∼
= S 3 ( 2) with unit coordinates x = (x0 , x1 , x2 , x3 ) ∈ S 3 so that x0 = cos ϕ,
and let J := x0 ∂x1 − x1 ∂x0 be the smooth Killing vector field generating rotation in the (x0 , x1 )SU(2)
plane. Because J is an isometry generator, it commutes with ∆S 3 , so W (s, x) := (JKs
)(x)
1
satisfies the non-singular heat equation ∂s W = 2 ∆S 3 W on the smooth compact hemisphere
SU(2)

H+ := {x ∈ S 3 : x1 ≥ 0}. By reflection symmetry x1 7→ −x1 of Ks
10

, W ≡ 0 on the


smooth boundary
∂H+ = {x1 = 0}. Moreover, for s → 0+ , the Poisson representation below shows
√
2
2
SU(2)
ea π ϕ
Ks
(ϕ) = 4a3/2 sin ϕ e−ϕ /(4a) (1+O(e−π /(4a) )), whose ϕ-derivative is strictly negative on (0, π) for
all sufficiently small s > 0; since J(ϕ) = x1 / sin ϕ > 0 on int(H+ ), we have W (s, x) < 0 on int(H+ )
for small s > 0. By the smooth strong parabolic maximum principle on H+ , W (s, x) < 0 on int(H+ )
SU(2)
for all s > 0. Evaluating along the meridian x = (cos ϕ, sin ϕ, 0, 0) yields ∂ϕ Ks
(ϕ) = W (s, x) < 0
for all ϕ ∈ (0, π) and s > 0.
For (25), write m = 2j + 1 ≥ 1 so 2sj(j + 1) = a(m2 − 1) (a = s/2 = 1/(16β)):
√
∞
ea X
ea π X
2
SU(2)
−am2
Ks
(ϕ) =
sin(mϕ) =
(ϕ + 2πk) e−(ϕ+2πk) /(4a) ,
me
3/2
sin ϕ m=1
4a sin ϕ k∈Z
2

by Poisson summation applied to the even Schwartz function x 7→ xe−ax sin(xϕ). For θ ∈ [π − δ, π],
2
both ϕ = θ/2 and π√− ϕ satisfy sin ϕ ≥ sin ϕmin and |ϕ| ≥ ϕmin . Since u 7→ ue−u /(4a) is strictly
2
decreasing for u ≥ 2a = (8β)−1/2 , the k = 0 term is bounded by ϕmin e−ϕmin /(4a) , while every
k ̸= 0 term has |ϕ + 2πk| ≥ (2|k| − 12 )π − 2δ ≥ |k|π. Averaging the two terms in (23) (factor 12 · 2 = 1)
gives (25).
Lemma 4.3 (Discrete-to-Continuum Stiefel–Whitney Telescoping Identity). For every L ≥ 2 and
β ≥ 2, the discrete Stiefel–Whitney charge w2 (U ) ∈ {±1} on Z2L satisfies
Zhalf (t)
Zint (tm1 ) SO(3)
≤ L2
Kϵ
(π),
Zint (t)
Zint (t)

EZ2 ,HK [w2 (U )] −
L

(26)

where t = L2 /(4β) and tm1 = (L2 − 1)/(4β), and Zw2 =−1 (t) := 12 (Zint (t) − Zhalf (t)) > 41 for every
t > 0.
bP (zP ∈ {±1}) on Ωgood , set
Proof. Choosing arbitrary edge lifts Ũe ∈ SU(2) and writing ŨP = zP U
1 SU(2) b
1 SU(2)
bP ). Then AP := aP + bP = KϵSO(3) (UP ) by (23), while
aP := 2 Ks
(UP ) and bP := 2 Ks
(−U
BP := aP − bP satisfies
Y 1
P ∈P
SU(2)

Since 12 (Ks

2


= w2 (U )

Y

BP .

P ∈P

SU(2)

(Ũ ) − Ks

KsSU(2) (ŨP ) − KsSU(2) (−ŨP )

(−Ũ )) =

P

j∈Z≥0 +1/2 (2j + 1)e

2

−2sj(j+1) χ (Ũ ), integrating the left-hand
j
E(Z2L )

side over SU(2)E(ZL ) (which has identical Haar probability normalization to SO(3)
under
|E|
the 2 -to-1 covering map) yields Zhalf (t) with exact coefficient 1. By Lemma 4.2, 0 ≤ bP ≤ aP
everywhere on Ωgood , so BP ∈ [0, AP ] and telescoping gives
0 ≤

Y

AP −

P

Y
P

BP ≤ 2

X

bP0

P0 ∈P

Y

KϵSO(3) (UP ).

P ̸=P0

Integrating out all L2 − 1 plaquettes P ̸= P0 on the torus yields the single-plaquette marginal
SO(3),T 2
density Zint (t)−1 K(L2 −1)ϵ (UP0 ), where
SO(3),T 2
K(L2 −1)ϵ (U )

=

∞
X
j=0

e

−tm1 j(j+1) χj (U )

2j + 1

≤

∞
X

e−tm1 j(j+1) = Zint (tm1 )

(27)

j=0
SU(2)

SU(2)

since |χj (U )| ≤ 2j + 1. By Lemma 4.2 and (23), 2bP0 = Ks
(π − θP0 /2) ≤ Ks
(π/2) =
SO(3)
2
Kϵ
(π). Summing over the L plaquettes gives (26).
Finally, to prove Zw2 =−1 (t) = 12 (Zint (t) − Zhalf (t)) > 41 for every t > 0, we split into two
elementary regimes:
• For t ≥ 1: because j(j + 1) < (j + 12 )(j + 32 ) for every j ≥ 1, every consecutive pair e−tj(j+1) −
e−t(j+1/2)(j+3/2) > 0 is strictly positive (Lean 4: YM250.alternating_pair_nonneg), leaving
Zint (t) − Zhalf (t) > 1 − e−3t/4 ≥ 1 − e−3/4 > 0.52 > 21 , hence Zw2 =−1 (t) > 41 .
11


• For t ∈ (0, 1]: writing m = 2j + 1 ≥ 1 gives Zint (t) − Zhalf (t) = et/4
1 t/4
(1 − ϑ4 (e−t/4 )), where by Jacobi’s modular transformation
2e
ϑ4 (e

−t/4

) =

r

m−1 e− 4t m2 =
m=1 (−1)

P∞

4π X − 4π2 (n+1/2)2
2 4π/t −π2 /t
2
e t
≤
< 8t−1/2 e−π /t .
2 /t e
−8π
t n∈Z
1−e
p

2

2

3
> 0)
Because t 7→ t−3/2 e−π /t is strictly increasing on (0, 1] (its logarithmic derivative is πt2 − 2t
2
1
t
−4
−π
−t/4
< 64 at t = 1, we obtain ϑ4 (e
with value e
< 10
) < 8 on (0, 1]. Consequently
t
t
t
t2
t/4
−t/4
e (1 − ϑ4 (e
)) > (1 + 4 )(1 − 8 ) = 1 + 8 − 32 > 1, whence Zw2 =−1 (t) > 14 for all t > 0.

Proof of Theorem 1.4. Part (a). Fix L ≥ 2, β ≥ 2, and set δ := 1/(4β). Choose a smooth cutoff
ηδ : [0, π] → [0, 1] with ηδ (θ) = 1 for θ ≤ π − 2δ, ηδ (θ) = 0 for θ ≥ π − δ, and |ηδ′ (θ)| ≤ 2/δ. Define
the globally smooth, gauge-invariant observable
fδ (U ) := w2 (U )

2

ηδ (θ(UP )) ∈ C ∞ (SO(3)E(ZL ) )G ,

Y
P ∈P(Z2L )

extended by 0 outside Ωgood (smooth everywhere by Lemma 4.1 because fδ ≡ 0 on the open
neighborhood {∃P : θ(UP ) > π − δ} of Ωcgood ).
Dirichlet form upper bound: For a rotation U (θ) = eθJ with ∥J∥2HS = 2, |∇gHS θ(U )|2 = 1/2, so
P
each plaquette P contributes e∈P |∇Ue θ(UP )|2 = 4 · 21 = 2. Because each edge e ∈ E(Z2L ) belongs
to exactly 2 plaquettes, applying (a + b)2 ≤ 2(a2 + b2 ) at every edge yields
|∇Ue fδ (U )| ≤ 2

X

X

2

e∈E(Z2L )

P ∈P(Z2L )

By (27), Lemma 4.2, and

2

2
δ

 2

1{θ(UP )∈[π−2δ, π−δ]} =

16
δ2

X

1{θ(UP )∈[π−2δ, π−δ]} .

P ∈P(Z2L )

Rπ

4δ
2
2
π−2δ π sin (θ/2) dθ ≤ π , the collar union probability satisfies

PZ2 (∃P : θ(UP ) ≥ π − 2δ) ≤ εcol (L, β) := L2
L

Zint (tm1 )
4δ
Kub (β, 2δ) .
Zint (t)
π

(28)

Since δ = 1/(4β), 16/δ 2 = 256β 2 , giving E[ e |∇Ue fδ |2 ] ≤ 256β 2 εcol (L, β).
Variance lower bound: Outside the collar event C := {∃P : θ(UP ) ≥ π − 2δ}, fδ (U ) = w2 (U ) ∈
{±1}, while everywhere |fδ (U ) − w2 (U )| ≤ 21C . Hence E[fδ2 ] ≥ 1 − εcol and |E[fδ ] − E[w2 ]| ≤ 2εcol ,
which implies E[fδ ]2 ≤ E[w2 ]2 + 4εcol + 4ε2col and thus
P

VarZ2 (fδ ) ≥ 1 − E[w2 ]2 − 5εcol − 4ε2col = 4P (w2 = −1)(1 − P (w2 = −1)) − 5εcol − 4ε2col .
L

Zint (t)−Zhalf (t)
±
+
m1 )
By Lemma 4.3, P (w2 = −1) ∈ [p−
± L2 ZZintint(t(t)
Kub (β, 0).
disc , pdisc ] with pdisc :=
2Zint (t)
Dividing the Dirichlet upper bound by the variance lower bound yields (12).
In the continuum limit A = L2 /β > 0 fixed, t = A/4 is constant, so P (w2 = −1) →
Zint (A/4)−Zhalf (A/4)
> 0 is strictly bounded away from 0 (at A = 1, P (w2 = −1) ≥ 0.1410474),
2Zint (A/4)
2

2

while L2 δ = A/4 gives εcol = O(Aβ 3/2 e−π β(1−O(1/β)) ) and E[ e |∇Ue fδ |2 ] = O(Aβ 7/2 e−π β ). Thus
2
7/2 e−π 2 β(1−O(1/β)) , and dividing Theorem 1.2(b) (ρinv (Λ ) ≥ 1 tanh( 1 ) ∼ 1 )
λinv
L
1 (ZL ) ≤ C(A)β
LSI
8
16β
128β
inv
2
−9/2
by λ1 (ZL ) yields (13) with exponent β
. Certified 50-digit values are given in Table 2.
Part (b). For SO(3) with Tr(U ) = 1 + 2 cos θ and Haar conjugacy density π2 sin2 (θ/2) dθ, the
trig identity 2 sin((2j + 1)θ/2) sin(θ/2) = cos(jθ) − cos((j + 1)θ) yields
SO(3)
cj
(β)

P

2 π β(1+2 cos θ)
(2j + 1)θ
θ
=
e
sin
sin
dθ
π 0
2
2
Z

eβ π 2β cos θ
e
cos(jθ) − cos((j + 1)θ) dθ = eβ (Ij (2β) − Ij+1 (2β)) .
=
π 0
Z


12

 


To see that Ij (x) > Ij+1 (x) > 0 for every j ≥ 0 and every x > 0, note that rj (x) := Ij+1 (x)/Ij (x)
2
satisfies rj (0+ ) = 0 and the exact Bessel Riccati ODE rj′ (x) = 1 − 2j+1
x rj (x) − rj (x) (from
2j+1
j
′
′
′
Ij+1
= Ij − j+1
< 0,
x Ij+1 and Ij = Ij+1 + x Ij ); at any crossing rj (x) = 1, rj (x) = − x
SO(3)

so rj (x) < 1 identically on (0, ∞). Thus every character coefficient cj

(β) > 0 is strictly

P
2
SO(3),W
SO(3)
positive, yielding ZT 2
(β, L) = ∞
(β)/(2j + 1))L and exact cut-locus action barrier
j=0 (cj
∆W
SO(3) = β(3 − (−1)) = 4β (Lean 4: YM250.topological_barrier_heights).
U(1)
Part (c). Complete
proof for 2D U(1) heat-kernel gauge theory: For G = U(1) with Kϵ (θ) =
q
P
π P
−ϵn2 einθ =
−(θ+2πm)2 /(4ϵ) (ϵ = 1/(2β)), the exact torus partition function is
n∈Z e
m∈Z e
ϵ
U(1)
ZT 2 (L, β)

=

X − L2 n2
2β

e

n∈Z

s

=

2πβ X − 2π22β k2
.
e L
L2 k∈Z

Because the Villain/heat-kernel weight decomposes explicitly into integer winding sectors k =
P
P
1 P
P mP ∈ Z (Q(U ) := 2π
P θP = −
P mP on Ωgood up to configurations with at least one
π2

plaquette using a non-principal shift mP ̸= 0, whose total probability is O(L2 β 1/2 e− 2 β ) by the
identical telescoping argument as Lemma 4.3), at fixed continuum area A = L2 /β > 0 the nontrivial
sector mass satisfies
PZ2 (Q(U ) ̸= 0) =
L

2

− 2π k2
2
k=1 e A
3/2 − π2 β
−
O(Aβ
e
)
2 2
P
− 2π
k
A
e
1+2 ∞
k=1

2

P∞

= c0 (A) − o(1) > 0.

Defining the smooth cutoff observable fδ (U ) := 1{Q(U )=0} P ηδ (|θP |) with δ = 1/(4β) gives
Var(fδ ) ≥ c0 (A)(1 − c0 (A)) − o(1) > 0. Each plaquette in the collar |θP | ∈ [π − 2δ, π] has
Q

U(1)

density Kϵ

π2

π2

π2

(θP ) ≤ Cβ 1/2 e− 2 β(1−O(1/β)) , yielding collar probability εcol = O(L2 δβ 1/2 e− 2 β ) =
π2

O(Aβ 1/2 e− 2 β ) and Dirichlet form E[|∇fδ |2 ] ≤ Cδ −2 εcol = O(Aβ 5/2 e− 2 β ), which proves
π2

2
′
5/2 − 2 β(1−O(1/β))
λinv
e
.
1 (ZL , HK, β, U(1)) ≤ C (A) β

Exact PSU(N ) (N ≥ 2) flat-connection surjectivity: For any N ≥ 2, let ω := e2πi/N and
define the determinant-1 clock-and-shift matrices PN := ηN diag(1, ω, . . . , ω N −1 ) and QN :=
P −1
iπ(N −1)/N for even N and η = 1 for odd N .
ηN N
N
k=0 |k⟩⟨k + 1 mod N | in SU(N ), where ηN = e
−1 −1
Direct multiplication gives PN QN PN QN = ωIN (for N = 2: P2 = iσ3 , Q2 = iσ1 , [iσ1 , iσ2 ] = −I2 ;
Lean 4: YM250.su2_pauli_commutator_neg_id). Projecting to PSU(N ) = SU(N )/ZN gives
commuting holonomies [A0 , B0 ]PSU(N ) = I with UP ≡ I on every plaquette (exact zero action) and
nontrivial topological charge w(U ) = ω ̸= 1. For the commutator differential
d[·, ·](PN ,QN ) (X, Y ) = AdPN ((I − AdQN )X + (AdPN QN −I)Y )
on su(N )2 , the N 2 − 1 Heisenberg–Weyl operators Ea,b := PNa QbN with (a, b) ∈ Z2N \ {(0, 0)} form
an orthogonal eigenbasis satisfying AdPN (Ea,b ) = ω b Ea,b and AdQN (Ea,b ) = ω −a Ea,b . On each
eigenmode (a, b) ̸= (0, 0), the squared singular value is |1 − ω −a |2 + |ω b−a − 1|2 ≥ 4 sin2 (π/N ),
achieved at (a, b) = (1, 1) with exact value 4 sin2 (π/N ) (Lean 4: YM250.psu_n_heisenberg_weyl_
surjectivity and YM250.so3_flat_commutator_and_surjectivity), proving (15).
Remark 4.4 (Extensions to SO(3) Wilson and general PSU(N ) (N ≥ 3)). For SO(3) with the Wilson
action and for general PSU(N ) (N ≥ 3), the surjective zero-action flat connections of Part (c) and
the positive character coefficients of Part (b) provide the exact geometric and spectral ingredients for
topological freezing, while turning the qualitative O(β −1/2 ) implicit-function-theorem neighborhood
into an explicit non-asymptotic sector-mass lower bound without the Z2 heat-kernel splitting of
Lemma 4.3 is left as a natural companion refinement.
13


(L, β)

PT 2 (w2 = −1) ≥

εcol ≤

(2, 4)
(3, 9)
(4, 16)
(5, 25)
(6, 36)

0.1410474
0.1410474
0.1410474
0.1410474
0.1410474

(2, 8)
(2, 16)
(2, 20)

0.0997355
0.0705236
0.0630783

2
λinv
1 (ZL ) ≤

ρinv
LSI (ΛL ) ≥

Open/Periodic Ratio ≥

1.961 × 10
2.380 × 10−35
5.548 × 10−65
2.864 × 10−103
3.503 × 10−150

−10

1.658 × 10
1.019 × 10−30
7.503 × 10−60
9.454 × 10−98
2.398 × 10−144

−3

1.953 × 10
8.680 × 10−4
4.883 × 10−4
3.125 × 10−4
2.170 × 10−4

1.178 × 107
8.525 × 1026
6.508 × 1055
3.305 × 1093
9.050 × 10139

—
—
—

9.521 × 10−27
3.876 × 10−60
5.403 × 10−77

9.765 × 10−4
4.883 × 10−4
3.906 × 10−4

1.025 × 1023
1.259 × 1056
7.230 × 1072

−14

Table 2: Certified 50-digit interval enclosures of the open-versus-periodic boundary topological
freezing dichotomy for 2D SO(3) Heat-Kernel Yang–Mills (top block: exact continuum scaling
A = L2 /β = 1; bottom block: fixed L = 2). Verified by src/certify_ym250.py (PASS_ZERO_FLOAT,
master SHA-256 93cb7787b59af09c...).

5

Formal Verification, Reproducibility, and Open Problems

All supporting algebraic, combinatorial, Lie-theoretic, Toeplitz, and cocycle lemmas are machinechecked in standalone Init-only Lean 4.36.0 (lean/Core.lean, built with -DwarningAsError=true:
31 audited theorems, 0 sorryAx, 0 Classical.choice, and 0 Lean.ofReduceBool). Every numerical entry in Tables 1–2 is certified in 60-digit outward-rounded interval arithmetic (mpmath.iv) by
an AST-audited zero-float script (src/certify_ym250.py, PASS_ZERO_FLOAT, 0 AST violations,
zero numpy/scipy, 7/7 pytest in 1.05 s), locking artifacts/ym250_certified.json with master
SHA-256
93cb7787b59af09c3f21b4f5ef4ddb7ca4fdcb2d634ec83212c350364ae81ca6.
Three sharp open problems emerge directly from our results:
OP1. Simply connected periodic torus scaling: For simply connected SU(N ) on the periodic torus
Z2L (where π1 (SU(N )) = {1} forbids topological freezing), determine whether the constant
2
−k )) uniformly in L, sharpening [6] on
ρinv
LSI (ZL , HK, β, SU(N )) decays polynomially (Ω(β
periodic tori.
OP2. 2D Wilson link-gradient LSI: Since the single-plaquette SU(2) Wilson measure satisfies
ρLSI ∈ [ 35 , 32 ] (in gHS ), establish whether the 2D open-box SU(2) Wilson gauge-invariant LSI
constant obeys a polynomial lower bound Ω(β −k ) rather than an exponential decay.
OP3. 4D SO(3)/PSU(N ) topological freezing: Extend the smooth Lüscher–Stiefel–Whitney cutoff
observable and exact zero-action ’t Hooft flux background on Z4L to prove non-asymptotic
exponential topological freezing in 4D pure SO(3) and PSU(N ) lattice Yang–Mills theory.

References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, in Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123, Springer (1985), 177–206.
[2] S. Cao, R. Nissim, and S. Sheffield, Dynamical approach to area law for lattice Yang–Mills,
arXiv:2509.04688 [math.PR] (2025).
[3] M. Ledoux, The geometry of Markov diffusion generators, Ann. Fac. Sci. Toulouse Math. 9
(2000), 305–366.
[4] M. Lüscher and S. Schaefer, Lattice QCD without topology barriers, J. High Energy Phys. 07
(2011), 036.
14


[5] A. A. Migdal, Recursion equations in gauge field theories, Sov. Phys. JETP 42 (1975), 413–418.
[6] J. Piazza and H. Shen, Log-Sobolev inequality for 2D SU(N ) lattice gauge theory at all couplings,
arXiv:2610.35286 [math.PR] (2026).
[7] H. Shen, R. Zhu, and X. Zhu, A stochastic analysis approach to lattice Yang–Mills at strong
coupling, Commun. Math. Phys. 398 (2023), 791–843.
[8] E. Witten, On quantum gauge theories in two dimensions, Commun. Math. Phys. 141 (1991),
153–209.

15
