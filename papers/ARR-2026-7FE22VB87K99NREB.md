# Exterior-Power Center-Eradicating Lattice Gauge Actions, All-N Schwinger-Dyson Character Gaps, and Non-Abelian Covariant Frustration Floors on D_4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7FE22VB87K99NREB/](https://airr.science/papers/ARR-2026-7FE22VB87K99NREB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7FE22VB87K99NREB/ARR-2026-7FE22VB87K99NREB-v1.pdf](https://airr.science/papers/ARR-2026-7FE22VB87K99NREB/ARR-2026-7FE22VB87K99NREB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7FE22VB87K99NREB` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, exterior-power action, Schwinger-Dyson character gap, D4 lattice frustration, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731297](https://doi.org/10.5281/zenodo.24731297) · **ARK:** [ark:/77985/a1arr20267fe22vb87k99nreb.v1](https://n2t.net/ark:/77985/a1arr20267fe22vb87k99nreb.v1)

## How to Cite

> Lluis Eriksson (2026). Exterior-Power Center-Eradicating Lattice Gauge Actions, All-N Schwinger-Dyson Character Gaps, and Non-Abelian Covariant Frustration Floors on D_4. AIRR.SCIENCE, ARR-2026-7FE22VB87K99NREB (v1). https://airr.science/papers/ARR-2026-7FE22VB87K99NREB/ https://doi.org/10.5281/zenodo.24731297

```bibtex
@article{arr_2026_7fe22vb87k99nreb,
  author  = {Lluis Eriksson},
  title   = {{Exterior-Power Center-Eradicating Lattice Gauge Actions, All-N Schwinger-Dyson Character Gaps, and Non-Abelian Covariant Frustration Floors on D_4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7FE22VB87K99NREB (v1)},
  url     = {https://airr.science/papers/ARR-2026-7FE22VB87K99NREB/},
  doi     = {10.5281/zenodo.24731297},
}
```

## Abstract

We establish three exact, self-contained analytic theorems addressing structural obstructions in non-Abelian \mathrm{SU}(N) lattice Yang-Mills theory (N \ge 2). First, we classify all center critical points z_k = e^{2\pi i k/N} I_N of the standard Wilson potential V_{\mathrm{W}}(U) = 1 - \frac{1}{N}\operatorname{Re}\Tr(U), showing exact flat saddles (\Hess V_{\mathrm{W}}(z_k) = 0) exist if and only if 4 \mid N and spurious nontrivial center local minima exist if and only if N \ge 5 (count 2\lfloor (N-1)/4\rfloor). We then construct an explicit 100% character-positive, Osterwalder-Seiler reflection-positive exterior-power single-plaquette potential V_{\mathrm{ext}}(U) = \frac{2 H_{N-1}}{N} - \frac{1}{N(N-1)}\sum_{p=1}^{N-1}\binom{N-2}{p-1}^{-1}\chi_{\Lambda^p}(U) that reduces identically to V_{\mathrm{W}} for N \in \{2,3\}, preserves the exact continuum Hessian \Hess V_{\mathrm{ext}}(I_N) = \frac{1}{N} g_{\mathrm{HS}}, and renders every nontrivial center element strictly negative-definite with uniform Hessian \Hess V_{\mathrm{ext}}(z_k) = -\frac{1}{N(N-1)} g_{\mathrm{HS}} \prec 0 and exact harmonic height V_{\mathrm{ext}}(z_k) = \frac{2}{N}\sum_{p=1}^{N-1}\frac{1-\cos(2\pi k p/N)}{p} > 0. Second, via a two-line bi-invariant Schwinger-Dyson integration-by-parts identity on \mathrm{SU}(N), we prove the universal non-perturbative fundamental character gap 1 - c_{\mathrm{fund}}(\beta) \ge \frac{N^2-1}{2\beta + N^2 - 1} (asymptotically exact as \beta \to \infty for every N \ge 2) and the linear-in-\beta all-representation Casimir decay bound |c_\lambda(\beta)| \le \frac{2(N^2-1)\beta}{N C_2(\lambda)} for every nontrivial irreducible representation \lambda \neq 0 and all \beta > 0. Third, for \mathrm{SU}(2) gauge fields we derive the exact closed-form non-Abelian covariant frustration gap \kappa_{\mathrm{nc}}(W_1, W_2) and prove volume-uniform lower bounds on the ground-state eigenvalue \lambda_0(\Delta_U^{\mathrm{adj}}) of the unnormalized covariant graph adjoint Laplacian, showing that matched edge-sharing (or edge-disjoint) triangular plaquette pairs on the D_4 root lattice yield an exact \frac{8}{3}\times larger combinatorial floor constant (\frac{1}{6} vs.\ \frac{1}{16} for edge-sharing pairs; \frac{1}{3} vs.\ \frac{1}{8} for edge-disjoint pairs) than square plaquette pairs on \Z^4. All 24 certified rows across Tables 1-3 are verified by a zero-float exact rational and 140-digit outward-rounded interval script, 4/4 \texttt{pytest} suites, and four standalone zero-axiom Lean 4.36.0 kernel theorems.

## Full Text

EXTERIOR-POWER CENTER-ERADICATING LATTICE GAUGE ACTIONS,
ALL-N SCHWINGER–DYSON CHARACTER GAPS, AND NON-ABELIAN
COVARIANT FRUSTRATION FLOORS ON D4
LLUIS ERIKSSON
Abstract. We establish three exact, self-contained analytic theorems addressing structural ob-
structions in non-Abelian SU(N) lattice Yang–Mills theory (N ≥2). First, we classify all center
critical points zk = e2πik/NIN of the standard Wilson potential VW(U) = 1 −1
N Re Tr(U), showing
exact flat saddles (Hess VW(zk) = 0) exist if and only if 4 | N and spurious nontrivial center local
minima exist if and only if N ≥5 (count 2⌊(N −1)/4⌋). We then construct an explicit 100%
character-positive, Osterwalder–Seiler reflection-positive exterior-power single-plaquette potential
Vext(U) =
2HN−1
N
−
1
N(N−1)
∑N−1
p=1
(N−2
p−1
)−1χΛp(U) that reduces identically to VW for N ∈{2, 3},
preserves the exact continuum Hessian Hess Vext(IN) =
1
N gHS, and renders every nontrivial cen-
ter element strictly negative-definite with uniform Hessian Hess Vext(zk) = −
1
N(N−1)gHS ≺0 and
exact harmonic height Vext(zk) =
2
N
∑N−1
p=1
1−cos(2πkp/N)
p
> 0. Second, via a two-line bi-invariant
Schwinger–Dyson integration-by-parts identity on SU(N), we prove the universal non-perturbative
fundamental character gap 1 −cfund(β) ≥
N2−1
2β+N2−1 (asymptotically exact as β →∞for every
N ≥2) and the linear-in-β all-representation Casimir decay bound |cλ(β)| ≤
2(N2−1)β
NC2(λ)
for every
nontrivial irreducible representation λ̸ = 0 and all β > 0. Third, for SU(2) gauge fields we derive
the exact closed-form non-Abelian covariant frustration gap κnc(W1, W2) and prove volume-uniform
lower bounds on the ground-state eigenvalue λ0(∆adj
U ) of the unnormalized covariant graph adjoint
Laplacian, showing that matched edge-sharing (or edge-disjoint) triangular plaquette pairs on the
D4 root lattice yield an exact
8
3× larger combinatorial floor constant ( 1
6 vs.
1
16 for edge-sharing
pairs; 1
3 vs. 1
8 for edge-disjoint pairs) than square plaquette pairs on Z4. All 24 certified rows across
Tables 1–3 are verified by a zero-float exact rational and 140-digit outward-rounded interval script,
4/4 pytest suites, and four standalone zero-axiom Lean 4.36.0 kernel theorems.
1. Introduction
Three structural mechanisms repeatedly obstruct weak-coupling and multiscale analyses of four-
dimensional SU(N) lattice Yang–Mills theory [8, 5, 7, 1]:
(1) Center-sector metastability and flat saddles of the Wilson action. At large N ≥5, the
single-plaquette Wilson potential VW(U) = 1 −1
N Re Tr(U) develops spurious local minima
at nontrivial center elements zk = e2πik/NIN (driving bulk first-order transitions [4, 2]),
while whenever 4 | N it develops degenerate flat saddles (Hess VW(zk) = 0) that obstruct
weak-coupling Log-Sobolev bounds [6].
(2) All-N, all-β character-gap and high-Casimir decay bounds. Controlling Peter–Weyl char-
acter expansions of single-plaquette Wilson measures dµβ(U) ∝exp
 β
N Re Tr U

dU across
all N ≥2 and β > 0 requires non-perturbative lower bounds on 1 −cfund(β) and uniform
high-Casimir decay estimates on |cλ(β)| without β2 blow-up [6].
(3) Non-Abelian covariant Laplacian mass floors.
In background-field and multiscale RG
steps [1], flat zero modes of −∆0 are lifted by background curvature [Wp1, Wp2]̸ = 0 of
the covariant adjoint Laplacian ∆adj
U
= d∗
UdU; quantifying this lifting uniformly in lattice
Date: December 1, 2026.
1


2
LLUIS ERIKSSON
volume and comparing Z4 squares with D4 triangles [3] determines the geometric spectral
floor.
Sections 2–4 resolve each mechanism by an exact, self-contained analytic theorem (Theorems 2.1,
3.1, and 4.1). Section 5 summarizes the zero-float 140-digit interval, pytest, and standalone zero-
axiom Lean 4.36.0 verification artifacts (Tables 1–3 and Figure 1), and Section 6 states the honest
physical scope of our results.
2. Exterior-Power Center Eradication for All SU(N)
Equip the Lie algebra su(N) = {X ∈CN×N : X† = −X, Tr X = 0} with the bi-invariant
Hilbert–Schmidt inner product gHS(X, Y ) := Tr(X†Y ) = −Tr(XY ) and norm ∥X∥2
HS = −Tr(X2).
For N ≥2 and 1 ≤p ≤N −1, let χΛp(U) := TrΛpCN (ΛpU) = ep(λ1, . . . , λN) denote the p-th
fundamental exterior-power character of U ∈SU(N) (the p-th elementary symmetric polynomial
of its eigenvalues λ1, . . . , λN). Define the exterior-power single-plaquette potential
Vext(U) := Φext(IN) −Φext(U),
Φext(U) :=
1
N(N −1)
N−1
X
p=1
1
N−2
p−1
χΛp(U),
(1)
and let HN−1 := PN−1
j=1
1
j be the (N −1)-th harmonic number.
Theorem 2.1 (Center critical-point dichotomy and universal exterior-power eradication). Let N ≥
2 and let zk := e2πik/NIN (k = 0, 1, . . . , N −1) enumerate the center Z(SU(N)) (Table 1).
(1) (Exact Wilson center dichotomy.) Every zk is a critical point of VW(U) = 1 −1
N Re Tr(U)
with exact Riemannian Hessian Hess VW(zk) = cos(2πk/N)
N
gHS. Consequently, VW possesses
a nontrivial flat saddle (Hess VW(zk) = 0, k̸ = 0) if and only if 4 | N, and possesses a
spurious nontrivial center local minimum (Hess VW(zk) ≻0, k̸ = 0) if and only if N ≥5,
with exact count 2⌊(N −1)/4⌋.
(2) (Realness, character positivity, OS-RP, and N ∈{2, 3} coincidence.) Because χΛp(U) =
χΛN−p(U) and
N−2
p−1

=
 N−2
N−p−1

, Φext(U) is real-valued with strictly positive character
weights wp =

N(N −1)
N−2
p−1
−1 > 0, obeys Φext(IN) = 2HN−1
N
, satisfies Vext(U) ≥0 with
Vext(U) = 0 ⇐⇒U = IN, and preserves Osterwalder–Seiler reflection positivity for every
coupling β > 0 on any reflection-symmetric lattice. Moreover, Vext ≡VW identically for
N ∈{2, 3}.
(3) (Universal eradication of all nontrivial center minima and flat saddles.) For every N ≥2,
Hess Vext(IN) = + 1
N gHS = Hess VW(IN), whereas at every nontrivial center element zk
(1 ≤k ≤N −1),
Hess Vext(zk) = −
1
N(N −1)gHS ≺0,
Vext(zk) = 2
N
N−1
X
p=1
1 −cos(2πkp/N)
p
> 0.
(2)
Proof. (1) Along a geodesic U(t) = zketX (X ∈su(N)), we have Tr(zketX) = e2πik/N(N +
t Tr X + t2
2 Tr(X2) + O(t3)). Because Tr X = 0 and Tr(X2) = −∥X∥2
HS, taking real parts gives
d
dt


0VW(U(t)) = 0 and d2
dt2


0VW(U(t)) = cos(2πk/N)
N
∥X∥2
HS. For 1 ≤k ≤N −1, cos(2πk/N) = 0 ⇐⇒
4k ∈{N, 3N} ⇐⇒4 | N, while cos(2πk/N) > 0 holds precisely when 4k < N or 4k > 3N, giving
2⌊(N −1)/4⌋indices (positive iff N ≥5).


EXTERIOR-POWER CENTER ERADICATION, SCHWINGER–DYSON GAPS, AND D4 FRUSTRATION
3
(2) Since det U = 1, χΛp(U) = ep(λ−1
1 , . . . , λ−1
N ) = eN−p(λ1, . . . , λN) = χΛN−p(U), and wN−p =
wp > 0 implies Φext(U) ∈R. Using the exact binomial identity
(N
p)
(N−2
p−1) = N(N−1)
p(N−p) ,
Φext(IN) =
1
N(N −1)
N−1
X
p=1
N
p

N−2
p−1
 =
N−1
X
p=1
1
p(N −p) = 1
N
N−1
X
p=1
1
p +
1
N −p

= 2HN−1
N
.
Because Φext(U) ∈R, we have Φext(U) = PN−1
p=1 wp Re χΛp(U) with Re χΛp(U) ≤|χΛp(U)| ≤
N
p

,
and equality at p = 1 (Re Tr U = N) holds if and only if U = IN; hence Vext(U) ≥0 with
unique zero at IN. Because −βVext(U) = const + β PN−1
p=1 wpχΛp(U) with βwp > 0 and products
of irreducible characters decompose with nonnegative integer tensor-product multiplicities, the
Boltzmann weight e−βVext(U) expands in nonnegative combinations of irreducible characters and
preserves Osterwalder–Seiler reflection positivity [5] for all β > 0 on any lattice reflection preserving
plaquettes and mapping crossing plaquettes as g+θ(g+)−1. For N = 2, Φext(U) = 1
2 Tr U; for N = 3,
χΛ2(U) = Tr U gives Φext(U) = 1
6(Tr U + Tr U) = 1
3 Re Tr U; hence Vext ≡VW for N ∈{2, 3}.
(3) Consider the generating polynomial PN
p=0 spχΛp(etX) = det(IN + setX) (for |s| < 1). Factor-
ing out (1 + s)IN and setting r :=
s
1+s,
det(IN + setX) = (1 + s)N det

IN + r
tX + t2
2 X2 + O(t3)

.
Using det(IN + A) = 1 + Tr A + 1
2
(Tr A)2 −Tr(A2)

+ O(∥A∥3) together with Tr X = 0, the
coeﬀicient of t vanishes and the coeﬀicient of t2
2 equals
(1 + s)N(r −r2) Tr(X2) = −s(1 + s)N−2∥X∥2
HS = −∥X∥2
HS
N−1
X
p=1
N −2
p −1

sp.
Hence
d
dt


0χΛp(etX) = 0 and
d2
dt2


0χΛp(etX) = −
N−2
p−1

∥X∥2
HS for every 1 ≤p ≤N −1.
By
homogeneity χΛp(zketX) = e2πikp/NχΛp(etX), we immediately obtain
d
dt


0Vext(zketX) = 0 (so every
zk is a critical point of Vext), while multiplying by wp = [N(N −1)
N−2
p−1

]−1 cancels
N−2
p−1

identically
and yields
Hess Vext(zk) =
1
N(N −1)


N−1
X
p=1
cos 2πkp
N

gHS.
For k = 0 the sum equals N −1, giving Hess Vext(IN) = + 1
N gHS. For every 1 ≤k ≤N −1,
PN−1
p=0 e2πikp/N = 0 implies PN−1
p=1 cos 2πkp
N
= −1, giving Hess Vext(zk) = −
1
N(N−1)gHS ≺0. Finally,
Vext(zk) =
N−1
X
p=1
1 −cos(2πkp/N)
p(N −p)
= 1
N
N−1
X
p=1
1
p +
1
N −p
 1 −cos(2πkp/N)

= 2
N
N−1
X
p=1
1 −cos(2πkp/N)
p
> 0,
using cos(2πk(N −p)/N) = cos(2πkp/N) and 1 −cos(2πk/N) > 0 at p = 1.
□
3. Exact All-N Schwinger–Dyson Character Gap and Casimir Decay
Fix N ≥2 and β > 0, and consider the single-plaquette Wilson probability measure on SU(N):
dµβ(U) := 1
Zβ
exp
βP(U)

dU,
P(U) := 1
N Re Tr(U),
(3)


4
LLUIS ERIKSSON
where dU is normalized Haar measure. Fix a gHS-orthonormal basis {Ta}N2−1
a=1
of su(N) (Tr(T †
aTb) =
δab) and define the bi-invariant Laplacian ∆f(U) := P
a
d2
dt2


0f(UetTa), with P
a T 2
a = −N2−1
N
IN.
Every irreducible character χλ of dimension dλ obeys −∆χλ = C2(λ)χλ, with C2(fund) = N2−1
N
and C2(adj) = 2N (for SU(2) spin j, C2(j) = 2j(j + 1)). Set cλ(β) := d−1
λ
R
SU(N) χλ(U) dµβ(U)
and cfund(β) :=
R
SU(N) P(U) dµβ(U).
Theorem 3.1 (Universal all-N, all-β Schwinger–Dyson gap and Casimir spectral decay). For every
N ≥2, every β > 0, and every nontrivial irreducible representation λ̸ = 0 of SU(N) (Table 2):
(1) (Asymptotically sharp fundamental gap.)
1 −cfund(β) ≥
N2 −1
2β + N2 −1,
lim
β→∞
1 −cfund(β)
(N2 −1)/(2β + N2 −1) = 1.
(4)
(2) (Linear-in-β all-representation Casimir decay.)


cλ(β)


 ≤2(N2 −1)β
N C2(λ) .
(5)
In particular, for SU(2) spin j ≥1
2, I2j+1(β)
I1(β)
= cj(β) ≤
3β
2j(j+1), and for the SU(N) adjoint
representation, |cadj(β)| ≤N2−1
N2 β.
Proof. Set V (U) := βP(U). Since −∆P = C2(fund)P = N2−1
N
P, we have −∆V = N2−1
N
βP.
(1) Integration by parts on (SU(N), dU) gives
N2 −1
N
cfund(β) =
Z
(−∆P) dµβ =
Z
⟨∇P, ∇V ⟩HS dµβ = β
Z
∥∇P(U)∥2
HS dµβ.
For each a, ∇aP(U) = 1
N Re Tr(UTa) =
1
2N Tr
(U −U †)Ta

= −1
N gHS(A0, Ta), where A := 1
2(U −
U †) and A0 := A −Tr A
N IN ∈su(N) is its traceless projection. By Parseval’s identity and the
eigenvalue representation U ∼diag(eiθ1, . . . , eiθN ),
N2∥∇P(U)∥2
HS = ∥A0∥2
HS ≤∥A∥2
HS =
N
X
j=1
sin2 θj
=
N
X
j=1
(1 −cos θj)(1 + cos θj) ≤2
N
X
j=1
(1 −cos θj) = 2N
1 −P(U)

.
Dividing by N2 gives ∥∇P(U)∥2
HS ≤2
N (1 −P(U)). Integrating against dµβ yields N2−1
N
cfund(β) ≤
2β
N (1−cfund(β)), which rearranges directly to (2β+N2−1)cfund(β) ≤2β, i.e. 1−cfund(β) ≥
N2−1
2β+N2−1.
As β →∞, Laplace’s method around U = eX/√β uses Re Tr(X3) = 0 (since X† = −X) to
give 1 −P(U) =
1
2Nβ∥X∥2
HS + O(β−2) and an even Haar-measure Jacobian det sinh(ad X/(2√β))
ad X/(2√β)
=
1+O(β−1) under the Gaussian weight exp(−1
2N ∥X∥2
HS) on RN2−1, so 1−cfund(β) = N2−1
2β
+O(β−2),
confirming asymptotic sharpness.
(2) Integrating ∆(eV ) = (∆V + ∥∇V ∥2
HS)eV over SU(N) yields the exact identity
Z
∥∇V ∥2
HS dµβ =
Z
(−∆V ) dµβ = N2 −1
N
β cfund(β).
Applying integration by parts directly to χλ gives
C2(λ)cλ(β) = 1
dλ
Z
(−∆χλ) eV dU
Zβ
= 1
dλ
Z
χλ (−∆eV )dU
Zβ
= 1
dλ
Z
χλ
−∆V −∥∇V ∥2
HS

dµβ.


EXTERIOR-POWER CENTER ERADICATION, SCHWINGER–DYSON GAPS, AND D4 FRUSTRATION
5
Using |χλ(U)| ≤dλ, | −∆V (U)| = N2−1
N
β|P(U)| ≤N2−1
N
β, and ∥∇V ∥2
HS ≥0 with cfund(β) ≤1,
C2(λ)


cλ(β)


 ≤N2 −1
N
β
Z
|P| dµβ +
Z
∥∇V ∥2
HS dµβ ≤2(N2 −1)
N
β.
Dividing by C2(λ) > 0 establishes (5) with no β2 growth. Substituting C2(j) = 2j(j + 1) (N = 2)
and C2(adj) = 2N yields the stated specializations.
□
4. Non-Abelian Covariant Frustration Gap and 8
3× D4 Mass Floor
Let G = SU(2) act on su(2) ∼= R3 by the adjoint representation Ad(W) ∈SO(3).
Writing
W = cos θ I2 + i sin θ (n · σ) with n ∈S2 (θ ∈[0, π]), Ad(W) is rotation by angle 2θ around axis
n, and s(W) := 4 −(Tr W)2 = 4 sin2 θ ∈[0, 4]. Given two holonomies W1, W2 ∈SU(2), define the
local non-Abelian frustration gap
κnc(W1, W2) := min
∥v∥=1


(Ad(W1) −I3)v


2 +


(Ad(W2) −I3)v


2
.
(6)
On a finite periodic lattice Λ with undirected edge set E(Λ) and link variables Ue ∈SU(2), let
(dUϕ)a→b := ϕ(b) −Ad(Ua→b)ϕ(a) for adjoint fields ϕ : Λ →R3, and define the covariant adjoint
Laplacian ∆adj
U
:= d∗
UdU via ⟨ϕ, ∆adj
U ϕ⟩= P
e∈E(Λ) ∥(dUϕ)e∥2 with lowest eigenvalue λ0(∆adj
U ) :=
min∥ϕ∥2=1⟨ϕ, ∆adj
U ϕ⟩.
Theorem 4.1 (Exact covariant frustration gap and 8
3× D4 vs. Z4 mass floor). Let W1, W2 ∈SU(2)
with sj := 4 −(Tr Wj)2 (j = 1, 2), and let ΛZ4 = (Z/LZ)4 and ΛD4 = {x ∈(Z/LZ)4 : 2 | P4
i=1 xi}
(L ≥4 even) be finite periodic tori (Table 3).
(1) (Exact closed-form frustration gap.) Whenever s1+s2 > 0, with ∥[W1, W2]∥2
HS = 1
2s1s2∥n1×
n2∥2,
κnc(W1, W2) =
4∥[W1, W2]∥2
HS
s1 + s2 +
q
(s1 + s2)2 −8∥[W1, W2]∥2
HS
≥
2∥[W1, W2]∥2
HS
(4 −(Tr W1)2) + (4 −(Tr W2)2),
(7)
where both sides vanish if and only if [W1, W2] = 0 (while for s1 + s2 = 0, i.e. W1, W2 ∈
{±I2}, κnc(W1, W2) = 0).
(2) (Volume-uniform Z4 square mass floor.) Assigning to each x ∈ΛZ4 the edge-sharing orthog-
onal square pair p12(x), p13(x) anchored at x, every undirected edge lies in at most 4 chosen
plaquettes, yielding the volume-uniform graph-Laplacian bound
λ0
∆adj
U,Z4

≥1
16 min
x∈ΛZ4 κnc
Wp12(x), Wp13(x)

.
(8)
(3) (Matched-pairing 8
3× combinatorial floor ratio on D4.) On ΛD4, using the D4 root vectors
u = (1, 1, 0, 0), v = (1, 0, 1, 0), w = (1, 0, 0, 1) (so v −u, w −u ∈Φ(D4)), assign to each
x ∈ΛD4 the edge-sharing triangular pair T1(x) = (x, x+u, x+v) and T2(x) = (x, x+u, x+w).
Every undirected edge lies in at most 2 chosen triangles, yielding
λ0
∆adj
U,D4

≥1
6 min
x∈ΛD4
κnc
WT1(x), WT2(x)

,
(9)
an exact combinatorial ratio of
1/6
1/16 = 8
3 over (8).
Remark 4.2 (Edge-disjoint pairings and kinetic normalization). Choosing edge-disjoint plaquette
pairs at each vertex x halves the maximum edge multiplicity on both lattices while preserving
the same 8
3 ratio: (p12(x), p34(x)) on ΛZ4 has max multiplicity 2 (coeﬀicient 1
8), whereas T1(x) =
(x, x+u1, x+v1) and T ′
2(x) = (x, x+u2, x+v2) with u1 = (1, 1, 0, 0), v1 = (1, 0, 1, 0), u2 = (0, 0, 1, 1),
v2 = (1, 0, 0, 1) use 6 pairwise distinct undirected D4 root directions and have max multiplicity 1


6
LLUIS ERIKSSON
(coeﬀicient 1
3, ratio 1/3
1/8 = 8
3). Note that (8)–(9) compare unnormalized graph-Laplacian constants
(∆adj
U,D4 sums over 24 neighbors with continuum kinetic factor 6|∇ϕ|2 versus 8 neighbors and |∇ϕ|2
on Z4, and triangular vs. square plaquette areas also rescale κnc in the continuum limit).
Proof. (1) For a single rotation Rj = Ad(Wj) by angle 2θj about nj ∈S2, decomposing v =
(nj · v)nj + v⊥gives ∥(Rj −I3)v∥2 = 4 sin2 θj∥v⊥∥2 = sj(1 −(nj · v)2). Hence
Q(v) := ∥(R1 −I3)v∥2 + ∥(R2 −I3)v∥2 = (s1 + s2) −v⊤Mv,
M := s1n1n⊤
1 + s2n2n⊤
2 .
The positive semidefinite matrix M has rank ≤2, trace s1 + s2, and 2 × 2 minor determi-
nant s1s2(1 −(n1 · n2)2) = s1s2∥n1 × n2∥2 on span{n1, n2}.
Thus λmax(M) =
1
2
s1 + s2 +
p
(s1 + s2)2 −4s1s2∥n1 × n2∥2
, so
κnc(W1, W2) = (s1 + s2) −λmax(M) =
2s1s2∥n1 × n2∥2
s1 + s2 +
p
(s1 + s2)2 −4s1s2∥n1 × n2∥2 .
Now [W1, W2] = [i sin θ1(n1 · σ), i sin θ2(n2 · σ)] = −2i sin θ1 sin θ2 ((n1 × n2) · σ), whose squared
Hilbert–Schmidt norm is ∥[W1, W2]∥2
HS = 8 sin2 θ1 sin2 θ2∥n1×n2∥2 = 1
2s1s2∥n1×n2∥2 (since Tr((a·
σ)2) = 2∥a∥2). Substituting s1s2∥n1 × n2∥2 = 2∥[W1, W2]∥2
HS gives the exact identity in (7), and
replacing the square root by its upper bound s1 + s2 yields the rational lower bound.
(2)–(3) Around any closed plaquette loop p = (v0
e1
−→v1
e2
−→· · · em
−−→vm = v0) of length m with
Wp := Uem · · · Ue1 and τe := Ad(Ue) ∈SO(3), the exact telescoping identity
I3 −Ad(Wp)

ϕ(v0) =
m
X
j=1
τem · · · τej+1
ϕ(vj) −τejϕ(vj−1)

together with orthogonality of each τe and Cauchy–Schwarz implies


(Ad(Wp) −I3)ϕ(v0)


2 ≤m
m
X
j=1
∥(dUϕ)ej∥2.
On ΛZ4 (m = 4), summing over all x ∈ΛZ4 covers every ˆe1-edge 4 times (twice in p12 and twice in
p13) and every ˆe2- or ˆe3-edge 2 times; thus maximum edge multiplicity is 4, giving
X
x∈ΛZ4
κnc(Wp12(x), Wp13(x))∥ϕ(x)∥2 ≤4 · 4
X
e∈E(ΛZ4)
∥(dUϕ)e∥2 = 16⟨ϕ, ∆adj
U,Z4ϕ⟩,
proving (8). On ΛD4 (m = 3), the five root directions u, v, w, v −u, w −u ∈Φ(D4) are pairwise
distinct (none is the negative of another, since u = (1, 1, 0, 0), v = (1, 0, 1, 0), w = (1, 0, 0, 1),
v −u = (0, −1, 1, 0), w −u = (0, −1, 0, 1)). Hence as x varies over ΛD4, each undirected u-edge is
used exactly twice (T1(x) and T2(x)), while each undirected edge in direction v, w, v −u, or w −u
is used exactly once. Maximum edge multiplicity is therefore 2, yielding
X
x∈ΛD4
κnc(WT1(x), WT2(x))∥ϕ(x)∥2 ≤3 · 2
X
e∈E(ΛD4)
∥(dUϕ)e∥2 = 6⟨ϕ, ∆adj
U,D4ϕ⟩,
which proves (9) and the exact ratio
1/6
1/16 = 8
3.
□
5. Zero-Float 140-Digit, pytest, and Zero-Axiom Lean 4 Certification
All 24 rows across Tables 1–3 are certified by a zero-float (ast-audited) exact rational and
140-digit outward-rounded interval script (certify_vext_sd_frustration.py), cross-checked by
4/4 pytest suites (test_vext_sd_frustration.py), and backed by four standalone zero-import,
true zero-axiom Lean 4.36.0 kernel theorems in VextSDFrustrationCerts.lean compiled with
-DwarningAsError=true (#print axioms empty). All companion artifacts are archived at AIRR
record ARR-2026-7FE22VB87K99NREB.


EXTERIOR-POWER CENTER ERADICATION, SCHWINGER–DYSON GAPS, AND D4 FRUSTRATION
7
N
Hess V (z1)
3
4
5
6
7
8
+0.10
0
−0.10
−0.20
VW (spurious min N ≥5)
Vext (−
1
N(N−1) < 0)
(a) Center Hessian at z1 (Table 1)
Geometric factor
0
1
2
3
4
2
4
Max mult.
8
3
1
Rel. floor (Z4 = 1)
D4 tri.
Z4 sq.
(b) D4 vs. Z4 graph floor (Table 3)
Figure 1. (a) Exact center Hessian at z1 = e2πi/NIN for Wilson VW (flat sad-
dle at N = 4, spurious positive local minimum for all N ≥5) vs. exterior-power
Vext (strictly negative-definite −
1
N(N−1) for all N ≥2, Theorem 2.1).
(b) Ex-
act matched-pairing edge-multiplicity halving (2 vs. 4) and relative unnormalized
graph-Laplacian floor constant ( 1/6
1/16 = 8
3 vs. 1, normalized to Z4 = 1) on D4 vs. Z4
(Theorem 4.1, Remark 4.2).
Table 1. Certified center Hessians and exact harmonic center heights for Vext(U)
vs. VW(U) (Rows 1–8, Theorem 2.1).
Row
Certified Quantity
Exact / Method
10−6 Enclosure
Structural Note
1
SU(4) Hess Vext(z1)
−1/12
[−0.083334, −0.083333]
Eliminates Wilson flat saddle (0)
2
SU(5) Wilson Hess VW(z1)
(
√
5 −1)/20
[0.061803, 0.061804]
Spurious center local min (> 0)
3
SU(5) Hess Vext(z1–z4)
−1/20
[−0.050000, −0.050000]
Strict negative-definite maximum
4
SU(6) Hess Vext(z1–z5)
−1/30
[−0.033334, −0.033333]
Eliminates 2 Wilson local minima
5
SU(4) center height Vext(z1)
7/6
[1.166666, 1.166667]
Exact 2
4 (1 + 1 + 1
3 ) > 0
6
SU(4) center height Vext(z2)
4/3
[1.333333, 1.333334]
Exact 2
4 (2 + 0 + 2
3 ) > 0
7
SU(5) center height Vext(z1)
140d iv
[0.948497, 0.948498]
Strictly positive barrier
8
SU(6) center height Vext(z1)
287/360
[0.797222, 0.797223]
Exact rational harmonic height
Table
2. Certified all-N
Schwinger–Dyson fundamental character gaps 1 −
cfund(β) ≥
N2−1
2β+N2−1 and Casimir spectral decay |cλ(β)| ≤
2(N2−1)β
NC2(λ)
(Rows 1–8,
Theorem 3.1).
Row
Certified Quantity
Exact / Method
10−6 Enclosure
Structural Note
1
SU(2) exact gap 1 −I2/I1 (β = 1)
> 3/5
[0.759806, 0.759807]
Exact/LB ratio ∈[1.266343, 1.266344]
2
SU(2) exact gap 1 −I2/I1 (β = 10)
> 3/23
[0.145814, 0.145815]
Exact/LB ratio ∈[1.117912, 1.117913]
3
SU(2) exact gap 1 −I2/I1 (β = 100)
> 3/203
[0.014962, 0.014963]
Ratio ∈[1.012436, 1.012437] →1+
4
SU(3) SD fundamental LB (β = 6)
2/5
[0.400000, 0.400000]
8/(12 + 8) all-β lower bound
5
SU(4) SD fundamental LB (β = 10)
3/7
[0.428571, 0.428572]
15/(20 + 15) all-β lower bound
6
SU(2) cj=5(10) = I11(10)/I1(10)
< 1/2
[0.003195, 0.003196]
Strictly below Casimir UB 30
60 = 1
2
7
SU(2) Casimir UB (j = 10, β = 10)
3/22
[0.136363, 0.136364]
Linear in β, zero β2 growth
8
SU(3) adjoint Casimir UB (β = 1)
8/9
[0.888888, 0.888889]
C2(adj) = 6, UB = N2−1
N2
β
6. Discussion and Honest Physical Scope
Theorems 2.1–4.1 provide three exact, self-contained analytic tools for non-Abelian lattice gauge
theory: (i) a 100% character-positive, reflection-positive exterior-power action Vext that eliminates
all Wilson center flat saddles (4 | N) and spurious center local minima (N ≥5) across every SU(N)
while preserving the exact continuum normalization; (ii) an asymptotically sharp, two-line all-N
Schwinger–Dyson fundamental character gap and linear-in-β Casimir decay bound; and (iii) an
exact non-Abelian covariant frustration gap showing that D4 triangular plaquettes sharpen the


8
LLUIS ERIKSSON
Table 3. Certified Q[i] SU(2) non-Abelian covariant frustration gaps (W1 = 3
5I +
i 4
5σ1, W2 =
5
13I + i 12
13σ2, W3 = i( 3
5σ1 + 4
5σ2)) and exact 8
3× D4 vs. Z4 mass-floor
ratio (Rows 1–8, Theorem 4.1).
Row
Certified Quantity
Exact / Method
10−6 Enclosure
Structural Note
1
Orthogonal pair ∥[W1, W2]∥2
HS
18432/4225
[4.362603, 4.362604]
Exact 1
2 s1s2∥n1 × n2∥2
2
Orthogonal exact κnc(W1, W2)
64/25
[2.560000, 2.560000]
Equals min(s1, s2) at n1 ⊥n2
3
Orthogonal rational commutator LB
288/197
[1.461928, 1.461929]
Strictly ≤κnc(W1, W2)
4
Oblique exact κnc(W1, W3)
140d iv
[1.229439, 1.229440]
∥n1 × n3∥2 = 16/25, s3 = 4
5
Oblique rational commutator LB
1024/1025
[0.999024, 0.999025]
Strictly ≤κnc(W1, W3)
6
Z4 volume-uniform mass coeff.
1/16
[0.062500, 0.062500]
m = 4 edges × max mult. 4
7
D4 volume-uniform mass coeff.
1/6
[0.166666, 0.166667]
m = 3 edges × max mult. 2
8
D4/Z4 covariant mass-floor gain
8/3
[2.666666, 2.666667]
Exact
1/6
1/16 geometric factor
volume-uniform adjoint Laplacian mass floor by 8
3× over Z4. We emphasize honestly that these re-
sults do not construct the 4D continuum Yang–Mills measure or prove a uniform continuum mass
gap: Theorem 2.1 eliminates single-plaquette center metastability without excluding non-center
saddles (such as diag(1, 1, −1, −1) ∈SU(4)) or multi-plaquette critical points; Theorem 3.1 governs
single-plaquette Wilson distributions; and Theorem 4.1 is deterministic in a fixed non-Abelian back-
ground gauge field U and compares unnormalized graph-Laplacian constants for matched plaquette
pairings (Remark 4.2).
References
1. Tadeusz Balaban, Large field renormalization II. Localization, exponentiation, and bounds for the R operation,
Communications in Mathematical Physics 122 (1989), no. 3, 355–392.
2. Gyan Bhanot and Michael Creutz, Variant actions and phase structure in lattice gauge theory, Physical Review D
24 (1981), no. 12, 3212–3217.
3. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10,
2955–2962.
4. Michael Creutz, Phase diagrams for coupled spin-gauge systems, Physical Review D 24 (1981), no. 4, 1002–1009.
5. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
6. Jack Piazza and Hao Shen, Log-Sobolev inequality for 2D SU(n) lattice gauge theory at all couplings, arXiv preprint
arXiv:2610.35286 (2026).
7. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer-Verlag, Berlin, 1982.
8. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
