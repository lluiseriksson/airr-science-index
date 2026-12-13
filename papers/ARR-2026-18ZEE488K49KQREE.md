# Exact Non-Perturbative Bounds for SU(N) Lattice QCD in External Abelian Magnetic Fields: Diamagnetic Scalar Dominance, Exact 2D Magnetic Catalysis, and Bakry-Emery Susceptibility Controls

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-18ZEE488K49KQREE/](https://airr.science/papers/ARR-2026-18ZEE488K49KQREE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-18ZEE488K49KQREE/ARR-2026-18ZEE488K49KQREE-v1.pdf](https://airr.science/papers/ARR-2026-18ZEE488K49KQREE/ARR-2026-18ZEE488K49KQREE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-18ZEE488K49KQREE` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** magnetized lattice QCD, diamagnetic inequality, magnetic catalysis, Landen duality, staggered fermions, sinusoidal magnetic field, Bakry-Emery curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.50/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24665511](https://doi.org/10.5281/zenodo.24665511) · **ARK:** [ark:/77985/a1arr202618zee488k49kqree.v1](https://n2t.net/ark:/77985/a1arr202618zee488k49kqree.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for SU(N) Lattice QCD in External Abelian Magnetic Fields: Diamagnetic Scalar Dominance, Exact 2D Magnetic Catalysis, and Bakry-Emery Susceptibility Controls. AIRR.SCIENCE, ARR-2026-18ZEE488K49KQREE (v1). https://airr.science/papers/ARR-2026-18ZEE488K49KQREE/ https://doi.org/10.5281/zenodo.24665511

```bibtex
@article{arr_2026_18zee488k49kqree,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for SU(N) Lattice QCD in External Abelian Magnetic Fields: Diamagnetic Scalar Dominance, Exact 2D Magnetic Catalysis, and Bakry-Emery Susceptibility Controls}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-18ZEE488K49KQREE (v1)},
  url     = {https://airr.science/papers/ARR-2026-18ZEE488K49KQREE/},
  doi     = {10.5281/zenodo.24665511},
}
```

## Abstract

We establish four cluster-expansion-free, rigorous non-perturbative theorems for SU(N) lattice gauge theories (N >= 2) coupled to external Abelian U(1) magnetic fields: (1) pointwise Brydges-Frohlich-Seiler diamagnetic inequality det K(U, u) >= det K(I_N, 1) and scalar-QCD partition-function dominance across all beta > 0; (2) two-line convexity proof of strict 2D staggered magnetic catalysis Sigma_st^(2D)(m, pi) > Sigma_st^(2D)(m, 0), zero-quadrature 140-digit hypergeometric series certifying 2.919x catalysis at m = 1/4, and exact Landen mass-renormalization duality Sigma_st^(2D)(2m*sqrt(m^2+2), pi) = (1/(2m))*Sigma_st^(2D)(m, 0) (giving Sigma_st^(2D)(3/2, pi) = Sigma_st^(2D)(1/2, 0) identically); (3) all-coupling 4D periodic sinusoidal magnetic-field single-flavor positivity and magnetization ceilings; and (4) field-strength-independent 4D dynamical Bakry-Emery curvature kappa_mag = N*(1/2 - 24*gamma) - (2/m + 1/m^2) > 0 for physical Nf = 2 charges (+2/3, -1/3) and link-phase susceptibility ceiling |chi_mag^(b)|. All 23 benchmarks are certified at 140-digit mpmath.iv precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR SU(N) LATTICE QCD IN
EXTERNAL ABELIAN MAGNETIC FIELDS: DIAMAGNETIC SCALAR
DOMINANCE, EXACT 2D MAGNETIC CATALYSIS, AND BAKRY–ÉMERY
SUSCEPTIBILITY CONTROLS
LLUÍS ERIKSSON
Abstract. We establish four cluster-expansion-free, rigorous non-perturbative theorems for
SU(N) lattice gauge theories (N ≥2) coupled to external Abelian U(1) magnetic ﬁelds. First, for
SU(N) × U(1) charged scalar QCD with bare mass m > 0 on any ﬁnite periodic torus TNτ × Td−1
L
(d ≥2), the convergent hopping expansion proves the pointwise Brydges–Fröhlich–Seiler dia-
magnetic inequality det K(U, u) ≥det K(IN, 1) for every (U, u) ∈SU(N)|E| × U(1)|E|, yielding
exact diamagnetic partition-function dominance Zscalar-QCD(β, m, u) ≤ZYM(β) det K(IN, 1)−Ns
across all β > 0. Second, for 2D staggered lattice fermions in a uniform external magnetic ﬂux
Φ ∈{0, π} per plaquette (U = I), strict convexity of t 7→m/(m2 + t) yields a two-line proof
of strict magnetic catalysis Σ(2D)
st
(m, π) > Σ(2D)
st
(m, 0) for every m > 0 alongside opposite strict
free-energy ordering f (2D)
st
(m, π) < f (2D)
st
(m, 0).
Exact zero-quadrature hypergeometric series
certify catalysis enhancement up to 2.919× at m = 1/4 (diverging as O(1/m) as m →0+) and
reveal the exact Landen mass-renormalization duality Σ(2D)
st
(2m
√
m2 + 2, π) =
1
2mΣ(2D)
st
(m, 0) (in
particular Σ(2D)
st
(3/2, π) = Σ(2D)
st
(1/2, 0) identically).
Third, for 4D SU(N) magnetized lattice
QCD with periodic sinusoidal magnetic ﬁelds u2(x; b) = exp(iqfb sin(2πx1/L)) and arbitrary
quark charges (qf), we prove strict single-ﬂavor determinant positivity det Df(U, uf(b)) > 0 and
all-coupling (∀β > 0, ∀b ∈R) magnetization and condensate-sensitivity ceilings.
Fourth, on
TNτ × T3
L (Nτ, L ≥4 even) for full dynamical Nf = 2 magnetized QCD with physical quark
charges (qu, qd) = (+ 2
3, −1
3), unitarity of u2(x; b) yields a ﬁeld-strength-independent Bakry–Émery
curvature ﬂoor κmag = N( 1
2 −24γ) −( 2
m +
1
m2 ) > 0 and a volume- and b-uniform ceiling on
the link-phase susceptibility |χ(b)
mag(β, m, b)|. All 23 benchmarks across Tables 1–3 are certiﬁed in
140-digit outward-rounded interval arithmetic, cross-checked via direct scalar diamagnetic deter-
minants, 2D momentum integration, and ﬁnite-diﬀerence magnetized Hessian/gradient tests, and
their integer-scaled (1012) inequalities and charge/duality identities are mechanically veriﬁed in a
standalone zero-import, zero-axiom Lean 4.36.0 kernel (analytical proofs are given in Sections 2–4).
1. Introduction
Strong Abelian magnetic ﬁelds profoundly reshape the non-perturbative QCD vacuum, driving
magnetic catalysis of chiral symmetry breaking at low temperature, inverse magnetic catalysis near
the crossover, and a transition from diamagnetic scalar response to paramagnetic quark–gluon
susceptibility [6, 8, 3, 4, 5]. Unlike baryon chemical potential, external Abelian magnetic ﬁelds
couple through purely unitary U(1) link phases ue ∈U(1), preserving positivity of each staggered
quark determinant and allowing direct periodic-ﬁeld probes of the QCD magnetic susceptibility
without boundary-twist artifacts [4, 5].
In this paper we prove four elementary, cluster-expansion-free non-perturbative theorems for
magnetized SU(N) lattice gauge theories:
(1) Pointwise
Brydges–Fröhlich–Seiler
diamagnetic
scalar
dominance
(Theo-
rem 2.1): Convergent hopping expansion proves det K(U, u) ≥det K(IN, 1) pointwise for
every (U, u) ∈SU(N)|E| × U(1)|E| and m > 0.
Date: November 29, 2026.
1


2
LLUÍS ERIKSSON
(2) Exact 2D staggered magnetic catalysis and Landen mass-renormalization du-
ality (Theorem 2.2): Strict convexity proves Σ(2D)
st
(m, π) > Σ(2D)
st
(m, 0) for all m > 0,
exact zero-quadrature hypergeometric series certify catalysis up to 2.919× at m = 1/4, and
a Landen duality identity locks Σ(2D)
st
(2m
√
m2 + 2, π) =
1
2mΣ(2D)
st
(m, 0) [9, 8].
(3) All-coupling 4D magnetized QCD positivity and magnetization ceilings (Theo-
rem 3.1): For periodic sinusoidal magnetic ﬁelds u2(x; b) = exp(iqfb sin(2πx1/L)), strict
single-ﬂavor positivity det Df > 0 holds for every b ∈R, yielding all-β, b-uniform ceilings
|∂bfQCD| ≤NQ1/m and |∂bΣquench
f
| ≤N|qf|/m2.
(4) Field-strength-uniform 4D dynamical Bakry–Émery curvature and magnetic
susceptibility (Theorem 4.1): On TNτ × T3
L (Nτ, L ≥4 even) for physical Nf = 2
quark charges (qu, qd) = (+2
3, −1
3), unitarity of u2(x; b) yields a b-independent Bakry–Émery
curvature ﬂoor κmag = N(1
2 −24γ) −( 2
m +
1
m2 ) > 0 [1, 2] and a volume- and b-uniform
susceptibility ceiling χ(b)
mag(β, m, b).
All 23 benchmarks across Tables 1–3 are certiﬁed in 140-digit outward-rounded interval arith-
metic (mpmath.iv with mp.mp.dps = 140 and mp.iv.dps = 140, zero black-box special functions,
zero quadrature), cross-checked via independent tests (4/4 pytest passing), and their integer-
scaled (1012) inequalities and charge/duality identities are mechanically veriﬁed in a standalone
zero-import, zero-axiom Lean 4.36.0 kernel (MagnetizedQcdCerts.lean) [7].
2. Pointwise Scalar Diamagnetic Dominance and Exact 2D Staggered Magnetic
Catalysis
Let Λ = TNτ × Td−1
L
(d ≥2, Nτ, L ≥2 even, V = NτLd−1, |E| = dV unoriented links) carry
SU(N) gauge links Ue and external Abelian link phases ue ∈U(1). We denote by dU the nor-
malized product Haar probability measure on SU(N)|E|, by SW (U) :=
β
N
P
p Re Tr(IN −Up) the
Wilson gauge action summed over all unoriented plaquettes p (with ZYM(β) :=
R e−SW (U) dU),
by (Tµψ)(x) := ψ(x + ˆµ) the unitary forward-shift operator, and by Uµ, uµ the site-diagonal mul-
tiplication operators (Uµψ)(x) := U(x,µ)ψ(x) and (uµψ)(x) := u(x,µ)ψ(x).
The gauged lattice
Klein–Gordon operator for a charged fundamental scalar of bare mass m > 0 is
K(U, u) := (m2 + 2d)I −A(U, u),
A(U, u) :=
d−1
X
µ=0
uµUµTµ + T †
µU†
µu∗
µ
.
(1)
Theorem 2.1 (Pointwise Brydges–Fröhlich–Seiler diamagnetic inequality for SU(N) × U(1) scalar
QCD). For every d ≥2, N ≥1, m > 0, U ∈SU(N)|E|, and u ∈U(1)|E|, K(U, u) is strictly positive
deﬁnite (K(U, u) ≥m2I) and satisﬁes
det K(U, u) ≥det K(IN, 1) =
det K(1, 1)
N > 0.
(2)
Consequently, for any Ns ≥1 charged scalar ﬂavors and every gauge coupling β > 0, the scalar-
QCD partition function obeys the exact diamagnetic ceiling
Zscalar-QCD(β, m, u) :=
Z
e−SW (U) det K(U, u)−Ns dU ≤ZYM(β) det K(IN, 1)−Ns,
and at U ≡IN, Zfree
scalar(m, u) := det K(IN, u)−Ns ≤det K(IN, 1)−Ns = Zfree
scalar(m, 1).
Proof. Since each uµUµTµ is unitary on CNV , ∥A(U, u)∥op ≤2d < m2 + 2d, so K(U, u) ≥m2I > 0
and the matrix logarithm expands as an absolutely convergent hopping series:
ln det K(U, u) = NV ln(m2 + 2d) −
∞
X
k=1
1
k(m2 + 2d)k Tr
A(U, u)k.


EXACT NON-PERTURBATIVE BOUNDS FOR MAGNETIZED SU(N) LATTICE QCD
3
Expanding Tr(A(U, u)k) = P
|γ|=k Re Tr(Hγ) over all closed nearest-neighbor walks γ of length k on
Λ, where each forward step contributes ueUe and each backward step contributes (ueUe)† (pairing
γ with its reverse γ−1, while self-reverse walks γ = γ−1 already satisfy Hγ = H†
γ), unitarity of Hγ ∈
U(N) implies Re Tr(Hγ) ≤N = Tr(IN) term by term, whence Tr(A(U, u)k) ≤Tr(A(IN, 1)k) for
every k ≥1. Subtracting the two series proves ln det K(U, u) ≥ln det K(IN, 1) and hence (2).
□
We now turn to 2D staggered fermions [10] at U = I in a uniform external magnetic ﬂux
Φ ∈{0, π} per plaquette (u1(x) = 1, u2(x) = eiΦx1):
Dst(Φ)ψ
(x) = mψ(x) + 1
2
ψ(x + ˆ1) −ψ(x −ˆ1)
 + 1
2(−1)x1eiΦx1ψ(x + ˆ2) −ψ(x −ˆ2)
.
Taking the thermodynamic limit along even L →∞(where uniform smoothness of the Bloch
integrands for m > 0 guarantees Riemann-sum convergence and diﬀerentiation under the limit),
let f(2D)
st
(m, Φ) := limL→∞L−2 ln det(Dst(Φ)†Dst(Φ)) and Σ(2D)
st
(m, Φ) :=
1
2∂mf(2D)
st
(m, Φ) =
limL→∞m
L2 Tr(Dst(Φ)†Dst(Φ))−1.
Theorem 2.2 (Exact 2D staggered lattice magnetic catalysis and Landen mass-renormaliza-
tion duality). For every bare quark mass m > 0, deﬁne the hypergeometric series S(z) :=
P∞
n=0
2n
n
/4n2zn (z ∈(0, 1)).
(1) Exact zero-quadrature chiral condensates and strict magnetic catalysis:
Σ(2D)
st
(m, 0) =
m
m2 + 1 S

1
(m2 + 1)2

,
(3)
Σ(2D)
st
(m, π) =
1
√
m2 + 4 S

4
m2 + 4

.
(4)
Moreover, strictly for every m > 0,
Σ(2D)
st
(m, π) > Σ(2D)
st
(m, 0),
f(2D)
st
(m, π) < f(2D)
st
(m, 0).
(5)
(2) Exact Landen mass-renormalization duality: For every m > 0,
Σ(2D)
st

2m
p
m2 + 2, π

=
1
2m Σ(2D)
st
(m, 0),
(6)
and in particular Σ(2D)
st
(3/2, π) = Σ(2D)
st
(1/2, 0) identically.
Proof. At Φ = 0, the two anti-Hermitian kinetic pieces̸ D1 = 1
2(T1 −T †
1) and̸ D2 = 1
2(−1)x1(T2 −
T †
2) anticommute ({̸ D1,̸ D2} = 0), so Dst(0)†Dst(0) = m2I−̸
D2
1−̸
D2
2 has Bloch eigenvalues
λ2
0(k) = m2 + sin2 k1 + sin2 k2 on [−π, π]2. At Φ = π, (−1)x1eiπx1 = +1 cancels the staggered
ﬂux identically, yielding translation-invariant Bloch eigenvalues λ2
π(k) = m2 + (sin k1 + sin k2)2 =
m2 + sin2 k1 + sin2 k2 + 2 sin k1 sin k2. Averaging over k2 ↔−k2, strict convexity of t 7→m/(m2 + t)
and strict concavity of t 7→ln(m2 + t) on t ≥0 give
1
2

m
m2 + (sin k1 + sin k2)2 +
m
m2 + (sin k1 −sin k2)2

>
m
m2 + sin2 k1 + sin2 k2
whenever sin k1 sin k2̸ = 0 (and the reverse inequality for ln), integrating to (5).
For (3), write m2 +sin2 k1 +sin2 k2 = (m2 +1)(1−X/(m2 +1)) with X := 1
2(cos 2k1 +cos 2k2) =
cos(k1+k2) cos(k1−k2). Since (k1, k2) 7→(u, v) := (k1+k2, k1−k2) mod 2π preserves the normalized
Haar measure on T2, |X| ≤1 < m2+1, and E[X2n] = (E[cos2n u])2 = (
2n
n
/4n)2 (with odd moments
vanishing), expanding (1−X/(m2+1))−1 term by term yields (3). For (4), write (sin k1+sin k2)2 =
4 sin2(u/2) cos2(v/2) = (1−cos u)(1+cos v) with independent uniform (u, v) ∈[−π, π]2. Integrating


4
LLUÍS ERIKSSON
over u via
1
2π
R π
−π
du
a−b cos u = (a2 −b2)−1/2 with a = m2 + (1 + cos v) and b = 1 + cos v gives
a2 −b2 = m2(m2 + 2 + 2 cos v) = m2(m2 + 4 cos2(v/2)), whence
Σ(2D)
st
(m, π) = 1
2π
Z π
−π
dv
p
m2 + 4 cos2(v/2) =
1
√
m2 + 4 · 1
2π
Z π
−π
dw
q
1 −
4
m2+4 sin2 w
.
Expanding (1 −z sin2 w)−1/2 = P∞
n=0(
2n
n
/4n)zn sin2n w and integrating
1
2π
R π
−π sin2n w dw =
2n
n
/4n yields (4). Finally, setting M := 2m
√
m2 + 2 gives M2+4 = 4(m2+1)2, so
4
M2+4 =
1
(m2+1)2
and
1
√
M2+4 =
1
2(m2+1) =
1
2m
m
m2+1, proving (6) immediately.
□
3. All-Coupling 4D Magnetized QCD Positivity and Magnetization Ceilings
On Λ = TNτ × T3
L (Nτ, L ≥4 even, V = NτL3), let ηµ(x) := (−1)
P
ν<µ xν (η0 = 1) be the stan-
dard Kogut–Susskind staggered phases and ϵ(x) := (−1)
P3
ν=0 xν the site parity operator. Couple Nf
staggered quark ﬂavors of bare mass m > 0 and electric charges (q1, . . . , qNf ) ∈RNf to the smooth
periodic sinusoidal magnetic ﬁeld [4, 5] generated by link phases u(f)
2 (x; b) := exp
iqfb sin(kx1)

(k := 2π/L, link-phase amplitude b ∈R, corresponding to physical sinusoidal magnetic ﬁeld am-
plitude B0 = kb = 2πb/L, and u(f)
µ
≡1 for µ̸ = 2):
Df(U; b) := mI + 1
2
3
X
µ=0
ηµ
u(f)
µ (b)UµTµ −T †
µU†
µu(f)
µ (b)∗.
(7)
Set Q1 := PNf
f=1 |qf| and Q2 := PNf
f=1 q2
f (for physical Nf = 2 QCD with qu = +2
3, qd = −1
3:
Q1 = 1, Q2 = 5
9).
Theorem 3.1 (All-coupling single-ﬂavor positivity, magnetization, and condensate-sensitivity ceil-
ings). Let d = 4, N ≥2, m > 0, β > 0, Nτ, L ≥4 even, and b ∈R.
(1) Strict single-ﬂavor positivity and uniform spectral gap: For every ﬂavor f, ev-
ery U ∈SU(N)|E|, and every b ∈R,̸
Df(U; b) := Df(U; b) −mI is anti-Hermitian, so
σmin(Df(U; b)) ≥m > 0, ∥Df(U; b)−1∥op ≤1/m, and det Df(U; b) = det(D†
fDf)1/2 > 0 is
strictly real and positive.
(2) All-coupling
magnetization
and
free-energy
ceilings:
For ZQCD(β, m, b)
:=
R e−SW (U) QNf
f=1 det Df(U; b) dU and fQCD(β, m, b)
:=
V −1 ln ZQCD(β, m, b), uniformly
in V , β > 0, and b ∈R,


∂bfQCD(β, m, b)


 ≤NQ1
m ,


fQCD(β, m, b) −fQCD(β, m, 0)


 ≤NQ1|b|
m
,
(8)
and for the quenched condensate Σquench
f
(β, m, b) := V −1⟨Tr Df(U; b)−1⟩YM, |∂bΣquench
f
| ≤
N|qf|/m2.
Proof. Because u(f)
2 (x; b) = eiqfb sin(kx1) ∈U(1) depends only on x1, it commutes with T2, so̸
Df(U; b)† = −̸
Df(U; b) and ϵ̸
Dfϵ = −̸
Df.
Thus all nonzero eigenvalues of̸
Df oc-
cur in conjugate pairs ±iλj (λj > 0), while any zero mode contributes +m > 0 to Df =
mI+̸
Df, yielding det Df = det(D†
fDf)1/2 > 0 and ∥D−1
f ∥op ≤1/m. Diﬀerentiating (7) gives
∂bDf = iqf
2 sin(kx1)η2(u(f)
2 U2T2 + T †
2U†
2u(f)∗
2
) and ∂2
b Df = −
q2
f
2 sin2(kx1)η2(u(f)
2 U2T2 −T †
2U†
2u(f)∗
2
),
so ∥∂bDf∥op ≤|qf| and ∥∂2
b Df∥op ≤q2
f uniformly in L, U, b. Hence | Tr(D−1
f ∂bDf)| ≤NV |qf|/m
and |∂b Tr(D−1
f )| = | Tr(D−1
f (∂bDf)D−1
f )| ≤NV |qf|/m2, yielding (8) immediately upon averaging
and integrating in b.
□


EXACT NON-PERTURBATIVE BOUNDS FOR MAGNETIZED SU(N) LATTICE QCD
5
4. 4D Dynamical Bakry–Émery Curvature and b-Uniform Magnetic Susceptibility
We now control the dynamical 4D SU(N) magnetized QCD measure dµb ∝e−SW (U)−Sf(U;b) dU
with Sf(U; b) := −PNf
f=1 ln det Df(U; b).
Theorem 4.1 (Field-strength-uniform 4D Bakry–Émery curvature and dynamical magnetic sus-
ceptibility). Let Λ = TNτ × T3
L (Nτ, L ≥4 even), N ≥2, γ := β/N2 > 0, m > 0, and Nf ≥1
staggered ﬂavors with charges (q1, . . . , qNf ). Deﬁne the b-independent curvature ﬂoor
H(Nf)
f
(m) := Nf
 1
m +
1
2m2

,
κmag(N, γ, m, Nf) := N
1
2 −24γ

−H(Nf)
f
(m).
(9)
Whenever κmag(N, γ, m, Nf) > 0, uniformly in volume V and every magnetic ﬁeld amplitude
b ∈(−∞, +∞):
(1) Under the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS := P
e∈E Tr(X†
eYe) on SU(N)|E|,
Ric + Hess(SW + Sf(·; b)) ≥κmag I, so µb satisﬁes LSI(κmag) and Poincaré spectral gap
λ1 ≥κmag (strictly independent of both b and the physical ﬁeld amplitude B0 = 2πb/L).
(2) The dynamical link-phase susceptibility χ(b)
mag(β, m, b) := ∂2
b fQCD(β, m, b) obeys the two-sided
bound


χ(b)
mag(β, m, b)


 ≤NQ2
 1
m + 1
m2

+
NQ2
1
2 κmag(N, γ, m, Nf)
 1
m + 1
m2
2
(10)
(equivalently, in terms of the physical sinusoidal ﬁeld amplitude B0 = 2πb/L, the physical
susceptibility converts as χphys := ∂2
B0fQCD = ( L
2π)2χ(b)
mag).
Proof. For part (1), under ⟨X, Y ⟩HS = Tr(X†Y ) = −Tr(XY ) on each su(N) link factor, the Killing
form is B(X, Y ) = Trsu(N)(adX adY ) = 2N Tr(XY ) = −2N⟨X, Y ⟩HS, giving RicSU(N)(X, X) =
−1
4B(X, X) = N
2 ∥X∥2
HS. Along bi-invariant geodesics Ue(s) = UeesXe (Xe ∈su(N)), diﬀerenti-
ating an unoriented plaquette holonomy Up(s) = Ue1(s)σ1 · · · Ue4(s)σ4 twice at s = 0 yields four
diagonal terms bounded by ∥X2
ej∥1 = ∥Xej∥2
HS and six cross terms bounded by 2∥Xei∥HS∥Xej∥HS
via Cauchy–Schwarz, so | Hessp SW (X, X)| ≤
β
N (P4
j=1 ∥Xej∥HS)2 ≤4γN P
e∈∂p ∥Xe∥2
HS. Because
each link in d = 4 lies on 2(d −1) = 6 plaquettes, summing over all p proves | Hess SW (X, X)| ≤
24γN∥X∥2
HS and hence Ric + Hess SW ≥N(1
2 −24γ)I.
Next, for each ﬂavor f, write D′′
f = P
e∈E Bf,e along Ue(s) = UeesXe, so Hess(−ln det Df)(X, X) =
−Re Tr(D−1
f D′′
f −D−1
f D′
fD−1
f D′
f). Because u(f)
µ (b) ∈U(1) has unit modulus, each edge e con-
tributes two 1
2-weighted oﬀ-diagonal blocks to Bf,e, giving ∥Bf,e∥1 = ∥X2
e ∥1 = ∥Xe∥2
HS and ∥D′′
f∥1 ≤
∥X∥2
HS; moreover, since Nτ, L ≥4 makes all directed edge blocks pairwise disjoint, ∥D′
f∥2
HS =
1
2
P
e∈E ∥Xe∥2
HS =
1
2∥X∥2
HS identically for every b ∈R.
Hence | Hess(−ln det Df)(X, X)| ≤
( 1
m +
1
2m2 )∥X∥2
HS; summing over f = 1, . . . , Nf yields Ric + Hess(SW + Sf) ≥κmag I > 0, giving
LSI(κmag) [1, 2].
For part (2), χ(b)
mag = V −1⟨∂2
b
P
f ln det Df⟩+V −1 Varµb(G), where G(U; b) := P
f Re Tr(D−1
f ∂bDf).
From ∥∂bDf∥op ≤|qf| and ∥∂2
b Df∥op ≤q2
f, the connected term obeys V −1|⟨∂2
b
P
f ln det Df⟩| ≤
NQ2( 1
m +
1
m2 ). For any unit tangent vector X (∥X∥HS = 1), ⟨∇G, X⟩= P
f Re Tr(D−1
f ∂bD′
f −
D−1
f D′
fD−1
f ∂bDf). Since ∂bD′
f acts only on µ = 2 links with factor | sin(kx1)| ≤1, ∥∂bD′
f∥HS ≤
|qf|/
√
2, while ∥D′
f∥HS = 1/
√
2, ∥D−1
f ∥HS ≤
√
NV /m, and ∥D−1
f (∂bDf)D−1
f ∥HS ≤|qf|
√
NV /m2.
Cauchy–Schwarz yields ∥∇G∥HS ≤
p
NV/2 Q1( 1
m +
1
m2 ), and applying the Poincaré inequality
Varµb(G) ≤κ−1
magE[∥∇G∥2
HS] cancels V identically and proves (10).
□


6
LLUÍS ERIKSSON
5. Certified 140-Digit Benchmarks and Independent Verification
All 23 benchmarks in Tables 1–3 were certiﬁed by certify_magnetized_qcd.py in mpmath.iv
at 140-digit precision (mp.mp.dps = 140, mp.iv.dps = 140, zero black-box special functions, zero
quadrature), outward-rounded directly via mp.floor/mp.ceil at scale 1012.
Table 1. Certiﬁed 140-digit 2D staggered lattice magnetic catalysis Σ(2D)
st
(m, π) >
Σ(2D)
st
(m, 0) (Theorem 2.2). Notice the exact Landen duality identity Σ(2D)
st
(3/2, π) =
Σ(2D)
st
(1/2, 0) ∈[0.508099, 0.508100].
m
Σ(2D)
st
(m, 0) ∈
Σ(2D)
st
(m, π) ∈
∆Σ(m) ≥
Ratio Σ(π)/Σ(0) ≥
1/4
[0.376855, 0.376856]
[1.100136, 1.100137]
0.723281
2.9192
1/2
[0.508099, 0.508100]
[0.873995, 0.873996]
0.365896
1.7201
3/4
[0.545222, 0.545223]
[0.739153, 0.739154]
0.193931
1.3556
1
[0.536591, 0.536592]
[0.642637, 0.642638]
0.106046
1.1976
3/2
[0.473085, 0.473086]
[0.508099, 0.508100]
0.035014
1.0740
2
[0.404092, 0.404093]
[0.417313, 0.417314]
0.013220
1.0327
3
[0.300754, 0.300755]
[0.303414, 0.303415]
0.002660
1.0088
4
[0.235498, 0.235499]
[0.236251, 0.236252]
0.000753
1.0031
5
[0.192378, 0.192379]
[0.192648, 0.192649]
0.000269
1.0014
Table 2. Certiﬁed all-coupling (∀β > 0, ∀b ∈R) 4D SU(N) magnetization
ceiling |∂bfQCD| ≤NQ1/m and summed quenched condensate-sensitivity ceiling
P
f |∂bΣquench
f
| ≤NQ1/m2 for physical (Q1 = 1, Q2 = 5/9) and unit (Q1 = Q2 = 2)
Nf = 2 charges (Theorem 3.1).
N
Charge mode
m
|∂bfQCD| ≤
P
f |∂bΣquench
f
| ≤
2
physical (qu = 2
3, qd = −1
3)
1/2
4.0000
8.0000
3
physical (qu = 2
3, qd = −1
3)
1/2
6.0000
12.0000
3
physical (qu = 2
3, qd = −1
3)
1
3.0000
3.0000
3
physical (qu = 2
3, qd = −1
3)
2
1.5000
0.7500
3
unit (qu = qd = 1)
1
6.0000
6.0000
4
physical (qu = 2
3, qd = −1
3)
1
4.0000
4.0000
Independent Veriﬁcation and Zero-Axiom Lean 4.36.0 Benchmark Kernel. Our repos-
itory provides a four-part test suite (test_magnetized_qcd.py, 4/4 passing) and a standalone
69-line Lean 4.36.0 kernel (MagnetizedQcdCerts.lean):
• Direct pointwise scalar diamagnetic test: Veriﬁes det K(U, u) ≥det K(IN, 1) across random
4 × 4 SU(2)/SU(3) × U(1) conﬁgurations.
• Direct 2D momentum-space quadrature and Landen duality check: Independently veriﬁes
Table 1 to 10−8 via 128×128 and 512×512 Brillouin-zone grids and conﬁrms Σ(2D)
st
(3/2, π) =
Σ(2D)
st
(1/2, 0) to 10−14.
• Direct 2D 4×4 slice ﬁnite-diﬀerence magnetized Hessian and susceptibility-gradient checks:
Veriﬁes single-ﬂavor determinant positivity, the single-edge disjointness Hessian bound
| Hess Sf(X, X)| ≤( 2
m +
1
m2 )∥X∥2
HS, and ∥∇G∥HS at b = 1.7 for physical charges (+2
3, −1
3)
on SU(2) and SU(3).
• Zero-axiom Lean 4.36.0 benchmark kernel: MagnetizedQcdCerts.lean compiles cleanly
under -DwarningAsError=true with 0 warnings, 0 sorry, and #print axioms reporting


EXACT NON-PERTURBATIVE BOUNDS FOR MAGNETIZED SU(N) LATTICE QCD
7
Table 3. Certiﬁed 140-digit 4D full dynamical Nf = 2 magnetized QCD (qu =
+2
3, qd = −1
3) b-uniform Bakry–Émery curvature ﬂoor κmag = κYM −H(2)
f
(m) > 0
and link-phase susceptibility ceiling |χ(b)
mag| (Theorem 4.1; physical susceptibility
converts as χphys = (L/2π)2χ(b)
mag).
N
γ
m
κYM ≥
H(2)
f
≤
κmag ≥
|χ(b)
mag| ≤
2
1/100
5
0.520000
0.440000
0.080000
0.986667
2
1/200
4
0.760000
0.562500
0.197500
0.841685
3
1/100
4
0.780000
0.562500
0.217500
1.194325
3
1/80
5
0.600000
0.440000
0.160000
0.940000
3
1/60
8
0.300000
0.265625
0.034375
1.097302
4
1/100
3
1.040000
0.777778
0.262222
2.494246
4
1/60
6
0.400000
0.361112
0.038888
2.376544
6
1/100
2
1.560000
1.250000
0.310000
7.943549
m
Σ(2D)
st
(m, Φ)
0
1
2
3
4
5
0
0.3
0.6
0.9
1.2
Φ = π (catalysis)
Φ = 0
(a) 2D staggered magnetic catalysis
m
κmag (4D)
1
2
3
4
5
6
0
0.35
0.70
1.05
1.40
N = 6 (γ = 1/100)
N = 3 (γ = 1/100)
(b) 4D b-uniform dynamical curvature
Figure 1. Certiﬁed magnetized lattice QCD proﬁles. (a) Exact 2D staggered chiral
condensates Σ(2D)
st
(m, π) > Σ(2D)
st
(m, 0) showing 2.92× catalysis at m = 1/4 and the
Landen duality tie Σ(2D)
st
(3/2, π) = Σ(2D)
st
(1/2, 0) (Theorem 2.2). (b) 4D b-uniform
dynamical Bakry–Émery curvature ﬂoor κmag at γ = 1/100 (Theorem 4.1).
zero axioms across all ﬁve theorems certifying the 23 outward-rounded (1012) inequalities
and charge/duality identities (analytical proofs are in Sections 2–4).
6. Scope and Limitations
(1) Free-fermion 2D catalysis vs. 4D inverse magnetic catalysis: Theorem 2.2 proves exact
magnetic catalysis for 2D staggered fermions at U = I and Φ = π; resolving the 4D dy-
namical sea-quark competition that produces inverse magnetic catalysis near Tc [3] requires
non-perturbative control beyond strong-coupling heavy-quark windows.
(2) Strong-coupling heavy-quark window and sinusoidal b vs. B0 scaling: Theorem 4.1 holds
uniformly for all b ∈R and all volumes V , requiring κmag = N(1
2 −24γ) −( 2
m +
1
m2 ) > 0
(γ < 1/48 and m ≳Θ(N−1/2) as N →∞). While κmag is strictly independent of both V
and the physical magnetic ﬁeld amplitude B0 = 2πb/L, the physical susceptibility χphys =
( L
2π)2χ(b)
mag picks up the geometric O(L2) sinusoidal-ﬁeld conversion factor as L →∞at
ﬁxed B0.


8
LLUÍS ERIKSSON
Data and Code Availability
All veriﬁcation scripts (certify_magnetized_qcd.py, generate_lean.py), certiﬁed 140-digit
data (magnetized_qcd_certs.json), independent tests (test_magnetized_qcd.py), and the stan-
dalone zero-axiom Lean 4.36.0 benchmark kernel (MagnetizedQcdCerts.lean) are archived online
at:
https://airr.science/papers/ARR-2026-18ZEE488K49KQREE/
References
1. Dominique Bakry and Michel Émery, Diﬀusions hypercontractives, Séminaire de Probabilités XIX 1983/84, Lec-
ture Notes in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diﬀusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. G. S. Bali, F. Bruckmann, G. Endrődi, Z. Fodor, S. D. Katz, S. Krieg, A. Schäfer, and K. K. Szabó, The QCD
phase diagram for external magnetic ﬁelds, Journal of High Energy Physics 2012 (2012), no. 2, 044.
4. G. S. Bali, F. Bruckmann, G. Endrődi, F. Gruber, and A. Schäfer, Magnetic ﬁeld-induced gluonic (inverse)
catalysis and pressure (an)isotropy in QCD, Journal of High Energy Physics 2013 (2013), no. 4, 130.
5. Claudio Bonati, Massimo D’Elia, Marco Mariti, Francesco Negro, and Francesco Sanﬁlippo, Magnetic suscep-
tibility of strongly interacting matter across the deconﬁnement transition, Physical Review Letters 111 (2013),
no. 18, 182001.
6. David Brydges, Jürg Fröhlich, and Erhard Seiler, Diamagnetic and critical properties of Higgs lattice gauge
theories, Nuclear Physics B 152 (1979), no. 3–4, 521–532.
7. Leonardo de Moura and Sebastian Ullrich, The Lean 4 theorem prover and programming language, Automated
Deduction – CADE 28, Lecture Notes in Computer Science, vol. 12699, Springer, 2021, pp. 625–635.
8. V. P. Gusynin, V. A. Miransky, and I. A. Shovkovy, Catalysis of dynamical ﬂavor symmetry breaking by a
magnetic ﬁeld in 2 + 1 dimensions, Physical Review Letters 73 (1994), no. 26, 3499–3502.
9. Douglas R. Hofstadter, Energy levels and wave functions of Bloch electrons in rational and irrational magnetic
ﬁelds, Physical Review B 14 (1976), no. 6, 2239–2249.
10. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
Independent Researcher, Östersund, Sweden
Email address: https://airr.science/papers/ARR-2026-18ZEE488K49KQREE/
