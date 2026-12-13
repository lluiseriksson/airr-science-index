# Uniform All-Rank (SU(N) for Every N >= 2) Infinite-Volume Mass Gap, Log-Sobolev Inequality, and Gibbs Uniqueness for Four-Dimensional Hypercubic (Z^4) and D4 Wilson Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7AMMR2RJT19NSB7N/](https://airr.science/papers/ARR-2026-7AMMR2RJT19NSB7N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7AMMR2RJT19NSB7N/ARR-2026-7AMMR2RJT19NSB7N-v1.pdf](https://airr.science/papers/ARR-2026-7AMMR2RJT19NSB7N/ARR-2026-7AMMR2RJT19NSB7N-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7AMMR2RJT19NSB7N` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, mass gap, logarithmic Sobolev inequality, Wilson action, SU(N) gauge theory, large-N limit, temporal gauge, Osterwalder-Schrader reflection positivity, Dobrushin uniqueness, Stein's method, interval arithmetic
- **AIRR-RATING-1.4 Screening:** 3.90/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267ammr2rjt19nsb7n.v1](https://n2t.net/ark:/77985/a1arr20267ammr2rjt19nsb7n.v1)

## How to Cite

> Lluis Eriksson (2026). Uniform All-Rank (SU(N) for Every N >= 2) Infinite-Volume Mass Gap, Log-Sobolev Inequality, and Gibbs Uniqueness for Four-Dimensional Hypercubic (Z^4) and D4 Wilson Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-7AMMR2RJT19NSB7N (v1). https://airr.science/papers/ARR-2026-7AMMR2RJT19NSB7N/

```bibtex
@article{arr_2026_7ammr2rjt19nsb7n,
  author  = {Lluis Eriksson},
  title   = {{Uniform All-Rank (SU(N) for Every N >= 2) Infinite-Volume Mass Gap, Log-Sobolev Inequality, and Gibbs Uniqueness for Four-Dimensional Hypercubic (Z^4) and D4 Wilson Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7AMMR2RJT19NSB7N (v1)},
  url     = {https://airr.science/papers/ARR-2026-7AMMR2RJT19NSB7N/},
}
```

## Abstract

We prove infinite-volume Gibbs uniqueness, a uniform infinite-volume logarithmic Sobolev inequality (LSI), exponential decay of all connected gauge-invariant correlations, and an explicit positive Osterwalder-Schrader physical mass gap for canonical four-dimensional Wilson lattice Yang-Mills theory simultaneously for EVERY integer gauge rank N >= 2 (up to and including the planar limit N -> infinity), with zero character-expansion truncations, zero box subdivisions, and zero numerical seeds. On the four-dimensional hypercubic lattice Z^4, an acyclic temporal-gauge reduction trims the active neighbor degree of every spatial link from 18 to 14 (12 spatial + 2 temporal) while preserving reflection positivity across the central temporal hyperplane Pi_0 on symmetric boxes Lambda_{L,T} = [-L,L]^{d-1} x [-T,T+1] and transferring it to the unique infinite-volume state (with an interior-box conditioning bridge covering arbitrary unfixed and periodic boundary conditions). Combining the exact Bakry-Emery-Lichnerowicz-Ledoux CD(rho_BE, N^2-1) curvature bound with Otto-Reznikoff tensorization yields a strictly positive infinite-volume LSI constant rho_LSI^inf > 0 for every N >= 2 throughout kappa < 1/40 (lambda_tH > 80) on Z^4_tg. Beyond the Bakry-Emery barrier, an exact su(N) Stein-Weingarten anti-Hermitian projection eliminates all explicit N-dependence upon scaling u = sqrt(N)*sd(g), and a second-order Stein identity on Re Tr(Z^2) (with exact Cayley-Hamilton reduction for N = 2) yields a strictly N-monotone quadratic variance closure certifying EVERY rank N >= 2 simultaneously at kappa_0 = 3/100 (1.440x the classical unfixed Bakry-Emery threshold 1/48), extending to kappa = 17/500 (1.632x BE) for all N >= 18 and kappa -> 0.034533 (1.658x BE) as N -> infinity, together with 4D D4 triangular-plaquette Wilson bounds (k = 8, d_nbr = 16, kappa_BE = 1/48) up to kappa = 13/500 (1.248x BE for SU(2)), 1/40 (1.200x BE for all N >= 5), and 27/1000 (1.296x BE for all N >= 12). An anisotropic 12-spatial/2-temporal Dobrushin-Combes-Thomas exponential weighting yields m_phys = log((1 - 12*c_1)/(2*c_1)), sharpening the OS mass gap by 4.5x-6.9x near the contraction threshold. All 24 benchmarks are certified in 140-digit zero-float interval arithmetic, verified by four pytest suites including 40,000-sample Haar Monte Carlo, and backed by a five-theorem zero-axiom Lean 4.36.0 core.

## Full Text

UNIFORM ALL-RANK (SU(N) FOR EVERY N ≥2) INFINITE-VOLUME MASS
GAP, LOG-SOBOLEV INEQUALITY, AND GIBBS UNIQUENESS FOR
FOUR-DIMENSIONAL HYPERCUBIC (Z4) AND D4 WILSON LATTICE
YANG–MILLS THEORY
LLUÍS ERIKSSON
Abstract. We establish uniform all-rank (SU(N) simultaneously for every integer N ≥2) infinite-
volume Gibbs uniqueness, a uniform logarithmic Sobolev inequality, exponential decay of all con-
nected gauge-invariant correlations, and an explicit positive Osterwalder–Schrader physical mass
gap mphys > 0 for canonical four-dimensional Wilson lattice Yang–Mills theory on both the hyper-
cubic lattice Z4 and the root lattice D4, with action SW (U) = −κN ∑
P Re Tr(UP ) parameterized
by the ’t Hooft coupling κ = 2/(g2
0N) = 2/λtH = βQCD/N 2. Our proof combines four analytic
ingredients with zero rank-dependent L∞blowup and zero numerical box subdivisions: (i) exact
acyclic temporal-gauge reduction on Zd (d ≥2), which preserves Osterwalder–Schrader reflection
positivity across every half-integer time hyperplane while cutting the active neighbor degree from
6(d−1) to 6d−10 (18 →14 on Z4); (ii) exact Bakry–Émery–Lichnerowicz–Ledoux CD(ρBE, N 2−1)
single-link curvature ρ0 = N2−1
N2−2N( 1
2 −kκ) coupled with the Otto–Reznikoff criterion to yield an
explicit uniform infinite-volume logarithmic Sobolev inequality ρ∞
LSI > 0 for every N ≥2 when-
ever κ < 1/40 on Z4; (iii) an exact all-SU(N) Stein–Weingarten anti-Hermitian projection identity
on su(N) that reduces the single-link conditional covariance variance u =
√
N sdµe(g) to an N-
independent quadratic closure Aqu2 ≤G2 + bqu (sharpened at N = 2 by Cayley–Hamilton and for
all N ≥3 by a second-order Stein identity on Re Tr(Z2)), whose normalized coeﬀicients are strictly
monotone decreasing in N ≥N0 ≥3; and (iv) an anisotropic weighted Dobrushin–Combes–Thomas
transfer bound exploiting the 12-spatial / 2-temporal neighbor split of temporal gauge on Z4 to
prove mphys ≥log
(
(1 −12c1)/(2c1)
)
> 0. Certified in 140-digit zero-float interval arithmetic (24/24
rows across Z4, D4, and Z3) with a zero-axiom Lean 4.36.0 algebraic core, our theorem certifies a
positive infinite-volume mass gap simultaneously for every N ≥2 up to κ = 3/100 (1.440× classical
unfixed Bakry–Émery κBE = 1/48), reaching κ = 17/500 (1.632 × κBE) uniformly for all N ≥18
and κ →0.03453 (1.658 × κBE) as N →∞, while remaining strictly at finite lattice spacing and
strong-to-intermediate ’t Hooft coupling.
1. Introduction
Establishing the existence of a non-trivial four-dimensional continuum SU(N) Yang–Mills quan-
tum field theory with a strictly positive mass gap remains one of the central open problems of
mathematical physics [7]. In the lattice regularization introduced by Wilson [12] and given an
axiomatic Hilbert-space foundation via Osterwalder–Schrader reflection positivity by Osterwalder
and Seiler [9, 11], the canonical Euclidean Boltzmann weight on a finite lattice Λ is
dµΛ(U) = 1
ZΛ
exp

κN
X
P∈P(Λ)
Re Tr(UP )

Y
e∈E(Λ)
dUe,
κ :=
2
g2
0N =
2
λtH
= βQCD
N2
> 0,
(1)
where dUe is normalized Haar measure on SU(N), UP is the ordered product of link variables
around plaquette P, and λtH = g2
0N is the ’t Hooft coupling. The scaling factor κN in (1) is the
unique normalization in which the single-plaquette free energy, the Gross–Witten–Wadia large-N
Date: December 2, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-7AMMR2RJT19NSB7N v1  [Mathematical Physics]  2 Dec 2026


2
LLUÍS ERIKSSON
transition κGWW = 1 [6], and the perturbative ’t Hooft expansion all remain nontrivial as N →∞
[3].
A longstanding obstruction in constructive lattice gauge theory is proving explicit, quantita-
tively sharp infinite-volume uniqueness, functional inequalities, and spectral mass gaps uniformly
across all gauge ranks N ≥2 for the canonical Wilson action (1).
Unlike the Menotti–Onofri
heat-kernel action—where each character coeﬀicient decays Gaussianly as e−tC2(R)—the Wilson
plaquette density WκN(V ) ∝exp(κN Re Tr V ) has L∞norm growing as exp
(κ −κ2/4)N2
for
0 < κ ≤1, causing every pointwise Holley–Stroock oscillation or Witten-potential bound to col-
lapse exponentially with N2. By contrast, Bakry–Émery curvature [1, 2] scales linearly with N:
on SU(N) equipped with the Hilbert–Schmidt bi-invariant metric ⟨X, Y ⟩HS = Tr(X†Y ), one has
RicSU(N) = N
2 I and ∥Hess He∥op ≤kκN, where k is the number of minimal plaquettes incident to
a link (k = 6 square plaquettes on Z4, k = 8 equilateral triangles on D4—since each of the 24 root
vectors v of D4 with ∥v∥2 = 2 has exactly 8 root partners w with w · v = 1, giving dnbr = 16—
and k = 4 on Z3). Classical unfixed Bakry–Émery coupling bounds compare the cross-Hessian
∥∇e∇e′H∥op ≤κN directly against ρBE = N( 1
2 −kκ), yielding contraction only for
κ < κunﬁxed
BE
:=
1
2(k + dunﬁxed
nbr
) =





1
48 ≈0.020833
on 4D Z4 (k = 6, dnbr = 18),
1
48 ≈0.020833
on 4D D4 (k = 8, dnbr = 16),
1
32 = 0.031250
on 3D Z3 (k = 4, dnbr = 12).
(2)
In this paper we substantially break the classical all-N Bakry–Émery barrier (2) across every
gauge rank N ≥2 simultaneously, without introducing any character-expansion truncation, box
subdivision, or N-dependent L∞blowup. Our main theorem combines four exact structural mech-
anisms:
(1) Exact Temporal-Gauge Reduction and Reflection Positivity (Theorem 2.2). On
any hypercubic box Λ = [−L, L]d−1 × [−T, T] ⊂Zd (d ≥2) with free temporal boundary
conditions, the vertical forest T0 of all temporal links is acyclic. Fixing Ue = IN on T0 is
exact for every gauge-invariant observable, preserves reflection positivity across every half-
integer time hyperplane x0 = t + 1
2, and reduces the active neighbor degree of every spatial
link from 6(d −1) to 6d −10 (18 →14 on Z4, split into 12 same-time spatial neighbors and
only 2 temporal neighbors at ∆t = ±1).
(2) Uniform Infinite-Volume Log-Sobolev Inequality (Theorem 3.1). Combining the
Lichnerowicz–Ledoux finite-dimensional curvature improvement ρ0 = N2−1
N2−2N( 1
2 −kκ) with
the Otto–Reznikoff criterion [10] yields an explicit uniform infinite-volume logarithmic
Sobolev inequality ρ∞
LSI > 0 for every N ≥2 whenever κ <
1
40 on Z4 in temporal gauge
(and up to κ < 3
92 for SU(2)).
(3) Exact All-SU(N) Stein–Weingarten Anti-Hermitian Projection (Theorem 3.2).
Rather than bounding the cross-Hessian by its worst-case operator norm κN, we work in
L2-Poincaré–Dobrushin space and compute the conditional variance v2 = Varµe(g) of the
directional derivative g(U) = Re Tr(UA†) (∥A∥HS = 1) using exact integration by parts
(Stein’s identity) on SU(N). Because g is an eigenfunction of −∆SU(N) with eigenvalue
λfree
1
= N2−1
N
≈N (twice the Ricci curvature N
2 !) and the constant term −1
2 Re Tr(M†A) in
⟨∇He, ∇g⟩HS vanishes identically against the centered variable ˜g = g −Eµe[g], every factor
of N cancels out identically upon setting u =
√
N v.
Furthermore, the anti-Hermitian
projection ∥∇g∥2
HS = 1
2 −1
2 Re Tr(Z2) −1
N (Im Tr Z)2 reduces Eµe[∥∇g∥2
HS] from 1 toward 1
2
for all N ≥3 (via a second-order Stein identity on Re Tr(Z2)) and equals 1−1
2g2 identically
at N = 2 by Cayley–Hamilton.
Crucially, the resulting normalized quadratic bound is
monotone decreasing in N on [N0, ∞) for every N0 ≥3, so evaluating a single finite-N0
envelope rigorously certifies every integer rank N ≥N0 simultaneously.


ALL-RANK SU(N) MASS GAP AND LSI FOR 4D WILSON YANG–MILLS
3
(4) Anisotropic Weighted Dobrushin–Combes–Thomas Mass Gap (Theorem 4.1).
Exploiting the 12-spatial / 2-temporal neighbor split of temporal gauge on Z4, we prove an
explicit Osterwalder–Schrader physical mass gap
mphys(N, κ) ≥log
1 −12c1(N, κ)
2c1(N, κ)

> 0,
(3)
which exceeds the naive isotropic decay rate log(1/(14c1)) by a factor of 4.8× to 6.9× near
the contraction boundary.
Our concrete certified results on 4D Z4 (Table 1) establish a positive infinite-volume Osterwalder–
Schrader mass gap and Gibbs uniqueness simultaneously for every integer N ≥2 throughout
0 < κ ≤
3
100 (1.440× classical unfixed Bakry–Émery
1
48, i.e., λtH ≥200
3
≈66.67), extending to
κ =
4
125 (1.536 × κBE) uniformly for all N ≥7, κ =
17
500 (1.632 × κBE) uniformly for all N ≥18,
and κ →0.034533 (1.658 × κBE) as N →∞. On unfixed 4D Z4 we certify all N ≥2 up to κ = 13
500
(1.248 × κBE) and all N ≥12 up to κ =
29
1000 (1.392 × κBE); on 4D D4 (k = 8 minimal triangles
per link, dnbr = 16, κBE = 1/48) we reach κ =
13
500 for SU(2) (1.248 × κBE), κ =
1
40 for all N ≥5
(1.200 × κBE), and κ =
27
1000 for all N ≥12 (1.296 × κBE); and on 3D Z3 temporal gauge we reach
κ =
53
1000 for SU(2) (1.696 × κBE) and κ =
49
1000 for all N ≥5 (1.568 × κBE).
2. Exact SU(N) Lie-Algebra Identities and Temporal-Gauge Reduction
2.1. Metric Normalization and Casimir Contraction. For any integer N ≥2, let su(N) =
{X ∈CN×N : X† = −X, Tr X = 0} carry the bi-invariant Hilbert–Schmidt inner product
⟨X, Y ⟩HS = Tr(X†Y ) = −Tr(XY ) and norm ∥X∥HS =
p
Tr(X†X).
Let {Ta}N2−1
a=1
be an or-
thonormal basis of su(N), so T †
a = −Ta, Tr(Ta) = 0, and Tr(T †
aTb) = δab. For a smooth function
f ∈C∞(SU(N), R), the left-invariant directional derivative, gradient, and Laplace–Beltrami oper-
ator are
(∇af)(U) := d
dt


t=0
f(UetTa),
∥∇f(U)∥2
HS :=
N2−1
X
a=1
(∇af(U))2,
(∆f)(U) :=
N2−1
X
a=1
d2
dt2


t=0
f(UetTa).
The orthogonal projection of an arbitrary matrix B ∈CN×N onto the real subspace su(N) ⊂CN×N
(with real inner product Re Tr(B†C)) is
Πsu(N)(B) := B −B†
2
−i Im Tr(B)
N
IN.
(4)
For any B, C ∈CN×N, direct expansion of Re Tr
Πsu(N)(B)†Πsu(N)(C)

gives the fundamental
anti-Hermitian inner-product identity
⟨Πsu(N)(B), Πsu(N)(C)⟩HS = 1
2 Re Tr(B†C) −1
2 Re Tr(BC) −1
N Im Tr(B) Im Tr(C).
(5)
Lemma 2.1 (Exact SU(N) Casimir Contraction and Stein Identities). Let N ≥2, let U ∈SU(N),
let M ∈CN×N satisfy ∥M∥op ≤k (hence ∥M∥HS ≤k
√
N), and let A ∈CN×N satisfy ∥A∥HS = 1.
Set Z := U †A, ZM := U †M, He(U) := −κN Re Tr(UM †), g(U) := Re Tr(UA†) = Re Tr(Z),
F(U) := Re Tr(Z2), and ψ(U) := Im Tr(ZM). Then for every U ∈SU(N):


4
LLUÍS ERIKSSON
(a) Casimir contraction and curvature: For every R ∈CN×N,
N2−1
X
a=1
TaRTa = −Tr(R) IN + 1
N R,
N2−1
X
a=1
T 2
a = −N2 −1
N
IN,
RicSU(N)(X, X) = N
2 ∥X∥2
HS.
(6)
In particular, −∆g = λfree
1
g and −∆ψ = λfree
1
ψ with λfree
1
:= N2−1
N
.
(b) Gradient-square and Cayley–Hamilton reduction:
∥∇g(U)∥2
HS = 1
2 −1
2 Re Tr(Z2) −1
N (Im Tr Z)2.
(7)
Moreover, if N = 2 and A = V1XV2 with V1, V2 ∈SU(2) and X ∈su(2), ∥X∥HS = 1, then
∥∇g(U)∥2
HS = 1 −1
2g(U)2 identically.
(c) Second-order Laplacian of F(U) = Re Tr(Z2):
−∆F(U) = 2(N2 −2)
N
Re Tr(Z2) + 2(Re Tr Z)2 −2(Im Tr Z)2.
(8)
(d) Gradient inner products and pointwise bounds:
⟨∇He, ∇g⟩HS = κN

−1
2 Re Tr(M†A) + 1
2 Re Tr(ZMZ) + 1
N Im Tr(ZM) Im Tr(Z)

,
(9)
⟨∇He, ∇F⟩HS = κN

Re Tr(ZMZ2) −Re Tr(Z†
MZ2) + 2
N Im Tr(ZM) Im Tr(Z2)

,
(10)
⟨∇He, ∇ψ⟩HS = κN
1
2 Im Tr(Z2
M) −1
N Im Tr(ZM) Re Tr(ZM)

.
(11)
Consequently, |⟨∇He, ∇F⟩HS| ≤2κN
k + 1
N | Im Tr ZM|

, |⟨∇He, ∇ψ⟩HS| ≤k2κN 2, and
the fluctuating function h2(U) := 1
2 Re Tr(ZMZ) obeys the N-independent pointwise bound
∥∇h2(U)∥HS ≤k.
Proof. (a) Completing {Ta} with T0 :=
i
√
N IN gives an orthonormal basis of u(N) with
N2−1
X
α=0
(Tα)ij(Tα)kl = −δilδjk.
Subtracting the T0 term (T0)ij(T0)kl = −1
N δijδkl yields PN2−1
a=1 (TaRTa)il = −δil Tr(R) + 1
N Ril.
Setting R = IN gives P
a T 2
a = −N2−1
N
IN. The Killing form of su(N) is B(X, Y ) = 2N Tr(XY ) =
−2N⟨X, Y ⟩HS, and for any compact Lie group with bi-invariant metric, Ric(X, Y ) = −1
4B(X, Y ) =
N
2 ⟨X, Y ⟩HS. Since ∆(U) = U P
a T 2
a = −N2−1
N
U, both g and ψ are eigenfunctions of −∆with
eigenvalue λfree
1
.
(b) Differentiating g(UetTa) = Re Tr(e−tTaZ) gives ∇ag = −Re Tr(TaZ) = Re Tr(T †
aZ) =
⟨Ta, Πsu(N)(Z)⟩HS, so ∥∇g∥2
HS = ∥Πsu(N)(Z)∥2
HS. Setting B = C = Z in (5) and noting ∥Z∥2
HS =
∥A∥2
HS = 1 yields (7). For N = 2 and A = V1XV2, any X ∈su(2) with ∥X∥HS = 1 has eigen-
values ±i/
√
2, so det(Z) = det(X) =
1
2.
By the 2 × 2 Cayley–Hamilton theorem, Tr(Z2) =
(Tr Z)2 −2 det(Z) = (Re Tr Z)2 −(Im Tr Z)2 + 2i(Re Tr Z)(Im Tr Z) −1; taking real parts and
substituting into (7) cancels (Im Tr Z)2 identically and gives ∥∇g∥2
HS = 1 −1
2(Re Tr Z)2 = 1 −1
2g2.
(c) For F(U) = Re Tr(Z2) with Z(t) = e−tTaZ, the second derivative at t = 0 is Re Tr(2T 2
a Z2 +
2TaZTaZ). Summing over a via (6) gives
∆F = 2 Re Tr

−N2 −1
N
Z2 −(Tr Z)Z + 1
N Z2
= −2(N2 −2)
N
Re Tr(Z2) −2 Re Tr
(Tr Z)2
,
which rearranges to (8) since Re(z2) = (Re z)2 −(Im z)2.


ALL-RANK SU(N) MASS GAP AND LSI FOR 4D WILSON YANG–MILLS
5
(d) For He(UetTa) = −κN Re Tr(UetTaM†), differentiating at t = 0 gives
∇aHe = −κN Re Tr(TaZ†
M) = −κN⟨Ta, Πsu(N)(ZM)⟩HS,
since T †
a = −Ta implies ⟨Ta, B⟩HS = Re Tr(T †
aB) = −Re Tr(TaB) = Re Tr(TaB†), while ∇ag =
⟨Ta, Πsu(N)(Z)⟩HS. Taking the sum over a via (5) yields (9) (noting Z†
MZ = M†UU †A = M†A).
Similarly, ∇aF = −2 Re Tr(TaZ2) = 2⟨Ta, Πsu(N)(Z2)⟩HS, and applying (5) with B = ZM, C = Z2
gives (10). By von Neumann’s trace inequality, | Re Tr(ZMZ2)| ≤∥ZM∥op∥Z2∥1 ≤k∥Z∥2
HS = k,
| Re Tr(Z†
MZ2)| ≤k, and | Im Tr(Z2)| ≤∥Z2∥1 ≤1, proving the bound on |⟨∇He, ∇F⟩HS|. For
ψ(U) = Im Tr(ZM),
∇aψ = −Im Tr(TaZM) = Re Tr(Ta(iZM)) = −⟨Ta, Πsu(N)(iZM)⟩HS;
applying (5) with B = ZM and C = iZM yields (11), since Re Tr(iZ†
MZM) = 0, −Re Tr(iZ2
M) =
Im Tr(Z2
M), and Im Tr(iZM) = Re Tr(ZM). Because
| Im Tr(Z2
M)| ≤∥ZM∥2
HS ≤k2N,
| Im Tr(ZM) Re Tr(ZM)| ≤1
2| Tr(ZM)|2 ≤1
2k2N2,
we obtain |⟨∇He, ∇ψ⟩HS| ≤k2κN 2. Finally,
∇ah2 = −1
2 Re Tr
Ta(ZMZ + ZZM)

=
D
Ta, Πsu(N)
ZMZ + ZZM
2
E
HS,
so
∥∇h2(U)∥HS ≤1
2∥ZMZ + ZZM∥HS ≤∥ZM∥op∥Z∥HS ≤k · 1 = k.
□
2.2. Exact Temporal-Gauge Reduction and Reflection Positivity.
Theorem 2.2 (Temporal-Gauge Reduction and Reflection Positivity on Zd). Let d ≥2 and let
ΛL,T = [−L, L]d−1 ×[−T, T +1] ⊂Zd be a reflection-symmetric box (symmetric across Π0 := {x0 =
1
2}) with free boundary conditions in the Euclidean time coordinate x0 ∈[−T, T +1] (and either free
or periodic spatial boundary conditions). Let T0 := {(x, ˆ0) : x0 ∈[−T, T]} be the set of all temporal
links. Then:
(a) Exact gauge elimination: T0 is a spanning forest of vertical paths with zero closed loops.
For every gauge-invariant observable O on SU(N)E(ΛL,T ),
EµΛL,T [O] = Eνtg
ΛL,T

O


Ue=IN ∀e∈T0

,
where νtg
ΛL,T is the Gibbs measure on spatial links Esp(ΛL,T ) with bulk Hamiltonian
Htg
ΛL,T (U) = −κN
d−1
X
x, i=1
Re Tr
U(x,ˆi)U †
(x+ˆ0,ˆi)

−κN
X
P∈Psp(ΛL,T )
Re Tr(UP ).
(12)
(b) Neighbor reduction: Every interior spatial link e ∈Esp(ΛL,T ) still belongs to k = 2(d −1)
plaquettes (2 temporal, 2(d −2) spatial), so ∥Me∥op ≤k, while its active neighbor count
drops from dunﬁxed
nbr
= 6(d −1) to
dtg
nbr(d) = 2 + 3 · 2(d −2) = 6d −10
(14 on Z4, 8 on Z3).
(13)
Specifically, on Z4 each interior spatial link interacts with 12 spatial neighbors at the same
time slice ∆t = 0 and only 2 temporal neighbors at ∆t = ±1.
(c) Osterwalder–Schrader reflection positivity: For every κ > 0 and every N ≥2, the temporal-
gauge measure νtg
ΛL,T is reflection-positive across the symmetry hyperplane Π0 = {x0 = 1
2}
(and by time-translation invariance, every unique infinite-volume limit νtg
∞is reflection-
positive across every half-integer time hyperplane Πt = {x0 = t + 1
2}).


6
LLUÍS ERIKSSON
Proof. (a) Define the gauge transformation g(x0,⃗x) ∈SU(N) recursively from g(0,⃗x) = IN by
g(x0 + 1,⃗x) = g(x0,⃗x)U(x0,⃗x),ˆ0 for x0 ≥0 and g(x0 −1,⃗x) = g(x0,⃗x)U †
(x0−1,⃗x),ˆ0 for x0 ≤0. This
change of variables maps every temporal link to IN, preserves the product Haar measure by bi-
invariance, and leaves every plaquette trace and every gauge-invariant observable unchanged. (b)
Each temporal plaquette Re Tr(U(x,ˆi)U †
(x+ˆ0,ˆi)) couples e to exactly 1 other active link instead of 3,
removing 2×2 = 4 neighbors and yielding 6(d−1)−4 = 6d−10. (c) The box ΛL,T = [−L, L]d−1 ×
[−T, T +1] is invariant under time reflection Θ0 : (x0,⃗x) 7→(1−x0,⃗x) across Π0 = {x0 = 1
2}. All spa-
tial plaquette terms lie strictly on one side of Π0 and pair symmetrically under Θ0, while each tem-
poral link-pair weight crossing Π0 is exp
κN Re Tr(UV †)

= P∞
m=0
(κN)m
m!
PN
a,b=1 Re(UabV ∗
ab)
m, a
convergent sum of positive-definite tensor products P
α fα(U)fα(V )∗on L2(SU(N)). Applying the
standard Osterwalder–Seiler factorization [9] establishes reflection positivity across Π0 for all κ > 0
and all N ≥2; taking L, T →∞(with uniqueness from Theorem 4.1) transfers reflection positivity
to every Πt by time-translation invariance.
□
3. Uniform All-N Curvature, Log-Sobolev Inequality, and Stein–Weingarten
Closure
3.1. Bakry–Émery–Lichnerowicz–Ledoux Curvature and Infinite-Volume LSI.
Theorem 3.1 (Single-Link Curvature and Infinite-Volume Otto–Reznikoff LSI). Let N ≥2, let
k ≥1 be the plaquette-per-link degree and dnbr ≥1 be the active neighbor degree (where any two
distinct active links share at most one plaquette, which holds on Zd and on 4D D4).
Suppose
0 < κ <
1
2k. Then:
(a) Every single-link conditional law µe(dU) ∝exp(κN Re Tr(UM †
e)) dU satisfies the Bakry–
Émery curvature-dimension bound CD(ρBE, N 2 −1) with ρBE = N( 1
2 −kκ) > 0. Conse-
quently, its spectral gap λ1(µe) and log-Sobolev constant ρLSI(µe) obey
λ1(µe) ≥ρLSI(µe) ≥ρ0(N, k, κ) := N2 −1
N2 −2 N
1
2 −kκ

> 0.
(14)
(b) Whenever κ < κLSI(N) :=
N2−1
2
k(N2−1)+dnbr(N2−2)
, every finite-volume and infinite-volume
Gibbs measure satisfies a uniform logarithmic Sobolev inequality with constant
ρ∞
LSI ≥ρ0(N, k, κ) −dnbrκN = N
N2 −1
N2 −2
1
2 −kκ

−dnbrκ

> 0.
(15)
In particular, since N2−1
N2−2 > 1 for all N ≥2, every κ <
1
2(k+dnbr) (κ <
1
40 on 4D Z4 in
temporal gauge) guarantees ρ∞
LSI > 0 simultaneously for every N ≥2.
Proof. (a) Along any geodesic U(t) = UetX with X ∈su(N) and ∥X∥HS = 1, we have X†X =
−X2 ⪰0 with Tr(X†X) = 1, whence
Hess He(X, X) = −κN Re Tr(UX2M†
e) = κN Tr

X†X · M†
eU + U †Me
2

≥−κN∥Me∥op ≥−kκN.
Combining this with RicSU(N) =
N
2 I from (6) establishes CD(ρBE, N 2 −1) on the (N2 −1)-
dimensional manifold SU(N). By the Lichnerowicz–Bakry–Émery–Ledoux theorem [2, 8], λ1(µe) ≥
ρLSI(µe) ≥
d
d−1ρBE with d = N2 −1, proving (14). (b) On Zd, any two distinct links share at
most one square plaquette; on D4, any two distinct edges determine at most one triangle. For
each neighbor pair (e, e′) sharing a plaquette P, differentiating Ue′ 7→Ue′etX (∥X∥HS = 1) gives
δX∇eHe = −κNΠsu(N)(U †
e ˙SP ) with ∥˙SP ∥HS = ∥X∥HS = 1, hence ∥∇e∇e′H∥op ≤κN. Summing
over the dnbr neighbors yields P
e′̸=e ∥∇e∇e′H∥op ≤dnbrκN, and the Otto–Reznikoff criterion [10]
(Theorem 1) immediately yields (15).
□


ALL-RANK SU(N) MASS GAP AND LSI FOR 4D WILSON YANG–MILLS
7
3.2. Exact All-SU(N) Stein–Weingarten Quadratic Variance Closure. We now show how
to push strictly past κLSI(N) across all ranks N ≥2 simultaneously by replacing the worst-case
cross-Hessian norm with the exact L2-Poincaré–Dobrushin interaction coeﬀicient
Ce,e′ := sup
b.c.
sup
∥X∥HS=1
sdµe(∇e′,XHe)
p
λ1(µe)
= sup
b.c.
sup
∥A∥HS=1
κN sdµe(g)
p
λ1(µe)
,
(16)
where g(U) = Re Tr(UA†) with A = ˙SP = V1Ue′XV2. Set the N-normalized single-link gap and
free gap
˜λ1 := λ1(µe)
N
≥N2 −1
N2 −2
1
2 −kκ

,
˜λfree := λfree
1
N
= N2 −1
N2
,
and define the N-rescaled standard deviation u :=
√
N sdµe(g).
Then (16) becomes Ce,e′ ≤
κu/
p˜λ1—with zero explicit N-dependence.
Theorem 3.2 (All-SU(N) Stein–Weingarten Quadratic Closure and Monotone All-N Envelope).
Let N ≥2, k ≥1, and 0 < κ <
1
2k, and let ˜λ1 > 0 be any lower bound on λ1(µe)/N. Define
Lψ(N, k, κ, ˜λ1) :=
s
k2
N2˜λ1
+
 k2κN 2
N2 −1
2
,
(17)
Lϕ(N, k, κ, ˜λ1) :=
s
1
N2˜λ1
+
 kκN 2
N2 −1
2
,
(18)
CQ(N, k, κ, ˜λ1) := k + Lψ + k Lϕ,
bq := κCQ
p˜λ1
.
(19)
Then the rescaled standard deviation u =
√
N sdµe(g) satisfies:
(a) Exact SU(2) Cayley–Hamilton branch (N = 2):

˜λfree + 1
4

u2 −bqu −1 ≤0,
u ≤u2 :=
bq +
q
b2q + 4(˜λfree + 1
4)
2(˜λfree + 1
4)
.
(20)
(b) Exact SU(N) Stein–Weingarten branch (N ≥3): Setting cu2 :=
1
2(N2−2), Ast := ˜λfree−cu2 >
0, and
G2,st := 1
2 +
N2
2(N2 −2)
" kκN 2
N2 −1
2
+ κ(k + Lψ)
#
,
(21)
both Astu2 −bqu −G2,st ≤0 and ˜λfreeu2 −bqu −1 ≤0 hold, so
u ≤uN := min


bq +
q
b2q + 4AstG2,st
2Ast
,
bq +
q
b2q + 4˜λfree
2˜λfree

.
(22)
(c) Monotone All-(N ≥N0) Dominance: Fix any integer N0 ≥3 and replace ˜λ1 by its N-
independent infimum ˜ρ :=
1
2 −kκ.
Then every upper bound Lψ, Lϕ, CQ, bq, G2,st, cu2 is
strictly decreasing in N on [N0, ∞) while ˜λfree and Ast are strictly increasing in N on
[N0, ∞). Consequently, for every integer N ≥N0,
Ce,e′(N, κ) ≤cenv
1
(N0, κ) :=
κ uenv
N0
q
1
2 −kκ
,
(23)
where uenv
N0 is evaluated at (N0, ˜λ1 = 1
2 −kκ). We record the certified gradient-square upper
bound G2 := 1 for N = 2 and G2 := G2,st + cu2u2
N for N ≥3 whenever the Stein branch
attains the minimum in (22) (otherwise G2 := 1).


8
LLUÍS ERIKSSON
Proof. We use exact integration by parts (Stein’s identity) for µe(dU) ∝e−He(U)dU on SU(N): for
every smooth φ ∈C∞(SU(N)),
Eµe[−∆φ] = −Eµe[⟨∇He, ∇φ⟩HS].
(24)
Step 1 (L2 bounds on ψ and ϕ). For ψ = Im Tr(ZM), ∥∇ψ∥HS ≤∥M∥HS ≤k
√
N, so the Poincaré
inequality on µe yields Varµe(ψ) ≤k2N/λ1(µe) = k2/˜λ1. Applying (24) to ψ with −∆ψ = λfree
1
ψ
and Lemma 2.1(d) gives
1
N |Eµe[ψ]| ≤k2κN 2
Nλfree
1
= k2κN 2
N2 −1,
whence
1
N ∥ψ∥L2(µe) =
q
1
N2 Varµe(ψ) + ( 1
N Eµe[ψ])2 ≤Lψ. Similarly, for either ϕ = Re Tr(Z) = g
or ϕ = Im Tr(Z) (with ∥A∥HS = 1), ∥∇ϕ∥HS ≤1, so Varµe(ϕ) ≤1/(N ˜λ1), and |⟨∇He, ∇ϕ⟩HS| ≤
κN∥Πsu(N)(ZM)∥HS∥Πsu(N)(Z)∥HS ≤kκN 3/2, giving
1
√
N |Eµe[ϕ]| ≤kκN2
N2−1 and
1
√
N ∥ϕ∥L2(µe) ≤Lϕ.
Step 2 (Centered Stein identity for Varµe(g)). Let ˜g := g −Eµe[g]. Since −∆(˜g2) = 2˜g(−∆g) −
2∥∇g∥2
HS = 2λfree
1
˜gg −2∥∇g∥2
HS and Eµe[˜gg] = Varµe(g) = v2, applying (24) to φ = ˜g2 and dividing
by 2 yields
λfree
1
v2 = Eµe[∥∇g∥2
HS] −Eµe

˜g ⟨∇He, ∇g⟩HS

.
(25)
Substituting (9) into the second term, the constant −1
2 Re Tr(M†A) integrates to zero against ˜g
because Eµe[˜g] = 0! Hence
−Eµe

˜g ⟨∇He, ∇g⟩HS

= −κN Covµe(g, h2 + h3),
where h2 = 1
2 Re Tr(ZMZ) and h3 =
1
N Im Tr(ZM) Im Tr(Z). By Lemma 2.1(d), ∥∇h2∥HS ≤k
pointwise. For h3, the product rule and Minkowski’s inequality in L2(µe) give
∥∇h3∥L2(µe) ≤1
N ∥ψ∥L2(µe) · 1 + 1
N ∥Im Tr Z∥L2(µe) · k
√
N ≤Lψ + kLϕ.
Thus ∥∇(h2 + h3)∥L2(µe) ≤k + Lψ + kLϕ = CQ. By Cauchy–Schwarz and the Poincaré inequality
on µe,


κN Covµe(g, h2 + h3)


 ≤κN v
CQ
p
λ1(µe)
= κCQ
p˜λ1
(
√
N v) = bqu.
(26)
Notice that λfree
1
v2 = ˜λfreeu2, so (25)–(26) yield ˜λfreeu2 ≤Eµe[∥∇g∥2
HS] + bqu.
Step 3 (Bounding Eµe[∥∇g∥2
HS]). Since ∥∇g∥2
HS ≤1 pointwise, ˜λfreeu2 −bqu−1 ≤0 always holds.
For N = 2, Lemma 2.1(b) gives Eµe[∥∇g∥2
HS] = 1 −1
2Eµe[g2] ≤1 −1
2v2 = 1 −1
4u2, yielding (20).
For N ≥3, applying (24) to F = Re Tr(Z2) with (8) and solving for −1
2Eµe[Re Tr(Z2)] yields
−1
2Eµe[Re Tr(Z2)] =
N
2(N2 −2)

Eµe[g2] −Eµe[(Im Tr Z)2] + 1
2Eµe[⟨∇He, ∇F⟩HS]

.
Dropping the non-positive terms −1
N (Im Tr Z)2 ≤0 and −
N
2(N2−2)(Im Tr Z)2 ≤0 in (7), using
Eµe[g2] = v2 + (Eµe[g])2 ≤u2
N + N( kκN2
N2−1)2, and applying Lemma 2.1(d) with Eµe[ 1
N |ψ|] ≤Lψ gives
Eµe[∥∇g∥2
HS] ≤1
2 +
u2
2(N2 −2) +
N2
2(N2 −2)
" kκN 2
N2 −1
2
+ κ(k + Lψ)
#
= G2,st + cu2u2.
Moving cu2u2 to the left-hand side (note Ast = 1 −
1
N2 −
1
2(N2−2) ≥8
9 −1
14 = 103
126 > 0 for all N ≥3)
yields Astu2 −bqu −G2,st ≤0, proving (22).
Step 4 (Monotonicity in N ≥N0 ≥3). For N ≥N0 ≥3, N2−1
N2
and N2−2
N2
are strictly increasing
in N, whereas
1
N2 ,
N2
N2−1,
N2
N2−2, and cu2 =
1
2(N2−2) are strictly decreasing in N. Because ˜λ1 =


ALL-RANK SU(N) MASS GAP AND LSI FOR 4D WILSON YANG–MILLS
9
N2−1
N2−2( 1
2 −kκ) > 1
2 −kκ = ˜ρ for all N ≥3, replacing ˜λ1 by ˜ρ and N by N0 simultaneously increases
Lψ, Lϕ, CQ, bq, G2,st, cu2 and decreases ˜λfree, Ast, proving (23).
□
4. Infinite-Volume Uniqueness and Anisotropic Osterwalder–Schrader Mass Gap
Theorem 4.1 (Infinite-Volume Gibbs Uniqueness and Anisotropic Temporal Mass Gap). Fix a
lattice Λ ∈{Z4
tg, Z4
unﬁxed, D4, Z3
tg} with parameters (k, dnbr, dtp) (where dtp = 2 for temporal-gauge
Z4
tg and Z3
tg, and dtp = 0 for unfixed lattices). Suppose that for a given rank N ≥2 (or uniformly for
all N ≥N0) and coupling κ ∈(0, 1
2k), the single-neighbor interaction bound c1(N, κ) := κuN/
p˜λ1
of Theorem 3.2 satisfies
αW1(N, κ) := dnbr c1(N, κ) < 1.
(27)
Then:
(a) Infinite-volume Gibbs uniqueness: There exists a unique infinite-volume temporal-gauge
Gibbs state νtg
∞(and unique unfixed Gibbs state when dtp = 0).
Moreover, on Zd
tg,
limΛ↗Zd Eµξ
Λ[O] = Eνtg
∞[O|T0=IN ] holds for every local gauge-invariant observable O in-
dependently of all finite-volume boundary conditions ξ (including fixed-link and periodic
temporal boundary conditions).
(b) Exponential decay and isotropic rate: For any two local smooth observables F, G whose
finite supports have graph separation r = distgraph(supp(F), supp(G)),


Covµ∞(F, G)


 ≤C(F, G)
1 −αW1
e−misor,
miso := log
 1
αW1

> 0.
(c) Anisotropic Osterwalder–Schrader physical mass gap (dtp = 2): On Zd
tg (d ∈{3, 4}), let
dsp := dnbr −2 (12 on Z4
tg, 6 on Z3
tg). Then for any two local gauge-invariant observables
O1, O2 supported in Euclidean time slabs separated by temporal distance t ≥1,


Covµ∞(O1, O2)


 ≤COS(O1, O2) e−mphyst,
mphys := log
1 −dsp c1
2c1

> 0.
(28)
Consequently, the Osterwalder–Schrader transfer matrix T = e−H on the physical Hilbert
space Hphys has a strictly positive spectral mass gap inf spec(H|Ω⊥
0 ) ≥mphys > 0.
Proof. (a)–(b) Let Pef := Eµe[f | U−e] be the single-link conditional expectation operator. For
any e′̸ = e and any smooth local function f, differentiating under the integral gives ∇e′(Pef) =
Pe(∇e′f) −Covµe(f, ∇e′He). By Cauchy–Schwarz, the single-site Poincaré inequality on µe, and
(16),
∥∇e′(Pef)∥L2 ≤∥∇e′f∥L2 + Ce,e′∥∇ef∥L2,
∥∇e(Pef)∥L2 = 0,
(29)
with P
e′̸=e Ce,e′ ≤dnbrc1 = αW1 < 1. Iterating (29) in a systematic Gauss–Seidel sweep (standard
L2-Dobrushin–Zegarlinski contraction [4, 5, 13]) gives the matrix Neumann bound


CovµΛ(F, G)


 ≤
1
λmin
1
X
e,e′∈E(Λ)

(I −C)−1
e,e′ ∥∇eF∥L2 ∥∇e′G∥L2,
(30)
uniformly in Λ and all boundary conditions, proving both uniqueness of νtg
∞(via W1/L2 oscillation
contraction across ∂Λ) and the isotropic bound P
dist(e,e′)≥r[(I −C)−1]e,e′ ≤αr
W1/(1 −αW1). To
bridge arbitrary unfixed boundary conditions ξ (including periodic temporal boundary conditions
carrying Polyakov loops) on Λ ⊃Λ0 := [−L0, L0]d−1 × [−T0, T0 + 1], condition the unfixed measure
µξ
Λ on all links outside E(Λ0) and apply the gauge transformation of Theorem 2.2(a) strictly to the
interior vertices of Λ0 (eliminating the acyclic interior temporal forest T0(Λ0) while mapping the con-
ditioned exterior links to an effective spatial boundary condition ˜ξ on ∂Λ0). Because the temporal-
gauge Dobrushin contraction αW1 < 1 holds uniformly over all ˜ξ, for any local gauge-invariant


10
LLUÍS ERIKSSON
N
Certified κ = 2/λtH
0.020
0.024
0.028
0.032
0.036
2
3
4
5
10
∞
Classical Unfixed BE (1/48)
All-N Otto–Reznikoff LSI (1/40)
Z4 unfixed SW
κ0 =3/100
Z4
tg SW (1.44–1.66× BE)
(a) 4D Z4 Coupling Frontier
Rank
Gap at κ0 = 3/100
0.20
0.40
0.60
0.80
1.00
1.20
SU(2)SU(3)SU(4)SU(5)SU(10)N ≥5
mphys (OS temporal)
miso (isotropic)
(b) Temporal vs. Isotropic Gap
Figure 1. Certified 4D hypercubic Z4 Wilson lattice Yang–Mills frontiers across all
gauge ranks N ≥2. (a) Temporal-gauge Stein–Weingarten closure (blue) uniformly
breaks the classical unfixed Bakry–Émery barrier κBE = 1/48 (red dashed) by 1.44×
to 1.66× for every N ≥2, while temporal-gauge Otto–Reznikoff LSI (orange dotted)
holds uniformly for all N ≥2 below 1/40. (b) At the uniform all-rank coupling κ0 =
3/100, the anisotropic Osterwalder–Schrader mass gap mphys exceeds the isotropic
decay rate miso by 4.5×–6.6×.
observable O supported in Ω⋐Λ0 we obtain |Eµξ
Λ[O] −Eνtg
∞[O|T0=IN ]| ≤C(O) αdist(Ω,∂Λ0)
W1
→0 as
L0, T0 →∞, uniformly in ξ.
(c) Conjugate the interaction matrix C by the temporal exponential weights W±m = diag(e±mt(e))
directly at m = mphys := log
 1−dspc1
2c1

> 0, where t(e) ∈Z is the Euclidean time coordinate
of spatial link e.
Since dsp neighbors of e have ∆t = 0, one neighbor has ∆t = +1, and one
has ∆t = −1, setting x := emphys =
1−dspc1
2c1
> 1 gives x + x−1 < 2x, so the row sum of
C(±mphys)
e,e′
:= e±mphys(t(e′)−t(e))Ce,e′ satisfies strictly
∥C(±mphys)∥∞≤dsp c1 + c1
emphys + e−mphys
= dsp c1 + 2c1 cosh(mphys) < dsp c1 + 2c1emphys = 1.
Hence ∥(I −C(±mphys))−1∥∞≤
1 −dspc1 −2c1 cosh mphys
−1 < ∞, which implies [(I −C)−1]e,e′ ≤
C0 e−mphys|t(e′)−t(e)| for both signs of t(e′) −t(e) directly at m = mphys. Substituting into (30) gives
(28), and by Osterwalder–Schrader spectral calculus, ⟨˜F, T2t ˜F⟩≤Ce−2mphyst for all t ≥1 yields
∥T|Ω⊥
0 ∥≤e−mphys, hence inf spec(H|Ω⊥
0 ) ≥mphys.
□
5. 140-Digit Zero-Float Certification and Zero-Axiom Lean 4 Core
All numerical certificates in Tables 1–3 are produced by a standalone zero-float Python certifier
(certify_ym179.py) audited via Python’s ast module to contain zero floating-point literals and
zero float() calls. Every coupling κ ∈Q>0 is represented exactly via fractions.Fraction, and
every arithmetic operation, square root, and logarithm is executed in 140-digit outward-rounded
interval arithmetic (mpmath.iv, mp.dps = iv.dps = 140). Lower bounds are rounded downward
(⌊·⌋) and upper bounds upward (⌈·⌉) at 9 decimal places; the complete 24-row JSON certificate
carries SHA-256 prefix c0c6bd2caf2322dc.
In parallel, our standalone zero-import Lean 4.36.0 core (lean/Core.lean) compiles cleanly
with -DwarningAsError=true and zero axioms (#print axioms reports does not depend on any
axioms for every theorem):
(1) temporal_gauge_neighbor_reduction (exact 6d −10 neighbor reduction),
(2) anisotropic_temporal_mass_gap (temporal transfer-ratio positivity),
(3) otto_reznikoff_all_N_lsi (uniform all-N ≥2 Otto–Reznikoff LSI),


ALL-RANK SU(N) MASS GAP AND LSI FOR 4D WILSON YANG–MILLS
11
Table 1. Simultaneous all-rank (∀N ≥2) certified 4D Z4 temporal-gauge Wilson
mass gap and contraction bounds (k = 6, dnbr = 14, dtp = 2, 140-digit outward-
rounded mpmath.iv). Rows T1-R1–R3 together with the monotone envelope T1-R6
certify every integer rank N ≥2 simultaneously at κ0 = 3/100 (1.440× classical
unfixed Bakry–Émery κBE = 1/48).
Row
Rank
κ
κ/κBE
˜λ1 ≥
G2 ≤
u ≤
αW1 ≤
miso ≥
mphys ≥
T1-R1
SU(2)
3/100
1.440
0.480000
1.000000
1.379763
0.836437
0.178604
0.862398
T1-R2
SU(3)
3/100
1.440
0.365714
0.851717
1.408434
0.978171
0.022070
0.145150
T1-R3
SU(4)
3/100
1.440
0.342857
0.728258
1.254252
0.899658
0.105740
0.577027
T1-R4
SU(5)
3/100
1.440
0.333913
0.685895
1.183582
0.860263
0.150518
0.759428
T1-R5
SU(10)
3/100
1.440
0.323265
0.637873
1.078818
0.796926
0.226994
1.023802
T1-R6
∀N ≥5
3/100
1.440
0.320000
0.687152
1.195488
0.887605
0.119229
0.634667
T1-R7
∀N ≥7
4/125
1.536
0.308000
0.666949
1.165738
0.941031
0.060779
0.363708
T1-R8
∀N ≥18
17/500
1.632
0.296000
0.649143
1.126292
0.985399
0.014709
0.098690
Table 2. Sharp rational coupling frontiers on 4D Z4 comparing temporal-gauge
(dnbr = 14) and unfixed-gauge (dnbr = 18) Stein–Weingarten contraction (140-digit
outward-rounded mpmath.iv). Rows T2-R5–R7 certify unfixed 4D Z4 simultane-
ously for every N ≥2 at κ = 13/500 (1.248 × κBE).
Row
Lattice
Rank
κ
κ/κBE
CQ ≤
u ≤
αW1 ≤
miso ≥
mphys ≥
T2-R1
Z4
tg
SU(2)
33/1000
1.584
15.460784
1.448444
0.994248
0.005769
0.039702
T2-R2
Z4
tg
SU(3)
303/10000
1.454
13.072558
1.418212
0.997621
0.002382
0.016556
T2-R3
Z4
tg
SU(4)
79/2500
1.517
11.740349
1.297551
0.995399
0.004612
0.031849
T2-R4
Z4
tg
SU(10)
169/5000
1.622
9.292255
1.155845
0.998195
0.001807
0.012582
T2-R5
Z4
unf
SU(2)
7/250
1.344
14.917091
1.338806
0.956167
0.044823
—
T2-R6
Z4
unf
SU(3)
13/500
1.248
12.718104
1.287601
0.961063
0.039715
—
T2-R7
Z4
unf
∀N ≥4
13/500
1.248
11.490902
1.174539
0.937204
0.064854
—
T2-R8
Z4
unf
∀N ≥12
29/1000
1.392
8.736498
1.049311
0.959326
0.041525
—
(4) monotone_N_envelope (exact all-N ≥N0 rational monotonicity),
(5) stein_weingarten_quadratic_closure (square-root-free closure Mu < S from Aqu2 ≤
G2 + bqu and M2G2 + MbqS < AqS2).
Additionally, our independent pytest suite (test_ym179.py, 4/4 passing) verifies: (1) the zero-
float AST audit and all 24 certified rows; (2) all six SU(N) Lie-algebra identities of Lemma 2.1 to
machine precision (< 10−12) across N ∈{2, 3, 4, 5, 6}; (3) direct 40,000-sample importance-sampled
Haar Monte Carlo verification of sdµe(g) < ucert/
√
N at worst-case aligned staples M = 6IN for
SU(2), SU(3), SU(4); and (4) strict dominance of every monotone all-(N ≥N0) envelope over exact
finite-N bounds up to N = 1000.
6. Discussion, Scope, and Continuum Limitations
Three structural features of the Stein–Weingarten mechanism merit emphasis:
• Rank-uniformity without character truncations: Whereas character-expansion proofs for the
Wilson action suffer from non-elementary Bessel determinants at finite N and exponential
L∞growth as N →∞, our proof uses only elementary Lie-algebra identities on su(N) and
Bakry–Émery curvature, achieving its strongest relative gain (1.658 × κBE on Z4
tg) precisely
in the large-N limit N →∞.
• Why SU(2) outperforms SU(3): In Table 1, the SU(2) frontier (κ ≈0.0331) exceeds SU(3)
(κ ≈0.0303) because SU(2) benefits simultaneously from the maximal Lichnerowicz factor


12
LLUÍS ERIKSSON
Table 3. Certified infinite-volume Otto–Reznikoff logarithmic Sobolev inequality
(ρ∞
LSI/N > 0, rows T3-R1–R3, covering every N ≥2 at κ ≤1/42) and extensions
to 4D D4 (k = 8 minimal triangles per link, dnbr = 16, κBE = 1/48) and 3D Z3
tg
(k = 4, dnbr = 8) Wilson lattice Yang–Mills theory. Dashes in mphys mark unfixed
lattices (dtp = 0) where only the isotropic rate miso is certified.
Row
Lattice
Rank
κ
κ/κBE
ρ∞
LSI/N ≥
LSI?
αW1 ≤
miso ≥
mphys ≥
T3-R1
Z4
tg
SU(2)
3/100
1.440
+0.059999
Yes
0.836437
0.178604
0.862398
T3-R2
Z4
tg
SU(3)
1/40
1.200
+0.049999
Yes
0.697242
0.360622
1.396135
T3-R3
Z4
tg
∀N ≥3
1/42
1.143
+0.023809
Yes
0.708122
0.345139
1.357201
T3-R4
D4
SU(2)
13/500
1.248
+0.021999
Yes
0.937138
0.064924
—
T3-R5
D4
∀N ≥5
1/40
1.200
—
No
0.935246
0.066945
—
T3-R6
D4
∀N ≥12
27/1000
1.296
—
No
0.965736
0.034865
—
T3-R7
Z3
tg
SU(2)
53/1000
1.696
+0.007999
Yes
0.973343
0.027019
0.103955
T3-R8
Z3
tg
∀N ≥5
49/1000
1.568
—
No
0.897777
0.107834
0.375317
N2−1
N2−2 = 3
2 (versus 8
7 at N = 3) and the exact Cayley–Hamilton identity ∥∇g∥2
HS = 1 −1
2g2.
For N ≥4, the Stein suppression of 1
2 Re Tr(Z2) and the O(1/N) decay of the trace term
h3 drive κ(N) monotonically upward to 0.034533.
• Explicit continuum limitation: Our theorem establishes infinite-volume Gibbs uniqueness,
a uniform log-Sobolev inequality, and a strictly positive Osterwalder–Schrader mass gap at
fixed lattice spacing in the strong-coupling ’t Hooft regime (λtH = 2/κ ≳58–67 on Z4).
Constructing the continuum limit of 4D SU(N) Yang–Mills theory requires controlling the
weak-coupling regime κ →∞(λtH →0) across infinitely many RG scales and matching to
an infrared mass gap; bridging κ ≈0.0345 to asymptotic scaling remains open.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Sourav Chatterjee, Yang–Mills for probabilists, Probability and Analysis in Interacting Physical Systems, Springer
Proceedings in Mathematics & Statistics 283 (2019), 1–16.
4. Roland L. Dobrushin, The description of a random field by means of conditional probabilities and conditions of
its regularity, Theory of Probability and Its Applications 13 (1968), no. 2, 197–224.
5.
, Prescribing a system of random variables by conditional distributions, Theory of Probability and Its
Applications 15 (1970), no. 3, 458–486.
6. David J. Gross and Edward Witten, Possible third-order phase transition in the large-N lattice gauge theory,
Physical Review D 21 (1980), no. 2, 446–453.
7. Arthur Jaffe and Edward Witten, Quantum Yang–Mills theory, The Millennium Prize Problems, Clay Mathe-
matics Institute and American Mathematical Society, 2006, pp. 129–152.
8. Michel Ledoux, The geometry of Markov diffusion generators, Annales de la Faculté des Sciences de Toulouse 9
(2000), no. 2, 305–366.
9. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
10. Felix Otto and Maria G. Reznikoff, A new criterion for the logarithmic Sobolev inequality and two applications,
Journal of Functional Analysis 243 (2007), no. 1, 121–157.
11. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer-Verlag, Berlin, 1982.
12. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
13. Bogusław Zegarlinski, The strong decay to equilibrium for the stochastic dynamics of unbounded spin systems on
a lattice, Communications in Mathematical Physics 175 (1996), no. 2, 401–432.
