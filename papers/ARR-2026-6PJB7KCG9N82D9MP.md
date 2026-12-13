# Exact Non-Perturbative Bounds for Lattice QCD I = 2 Two-Pion Four-Point Correlators: All-Coupling Direct-Crossed Wick Positivity, Exact 1D SU(N) Repulsive Scattering Solutions, and 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6PJB7KCG9N82D9MP/](https://airr.science/papers/ARR-2026-6PJB7KCG9N82D9MP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6PJB7KCG9N82D9MP/ARR-2026-6PJB7KCG9N82D9MP-v1.pdf](https://airr.science/papers/ARR-2026-6PJB7KCG9N82D9MP/ARR-2026-6PJB7KCG9N82D9MP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6PJB7KCG9N82D9MP` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** two-pion scattering, I=2 four-point correlator, Direct-Crossed Wick positivity, Combes-Thomas bound, 1D SU(3) lattice QCD, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.13/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731250](https://doi.org/10.5281/zenodo.24731250) · **ARK:** [ark:/77985/a1arr20266pjb7kcg9n82d9mp.v1](https://n2t.net/ark:/77985/a1arr20266pjb7kcg9n82d9mp.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD I = 2 Two-Pion Four-Point Correlators: All-Coupling Direct-Crossed Wick Positivity, Exact 1D SU(N) Repulsive Scattering Solutions, and 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-6PJB7KCG9N82D9MP (v1). https://airr.science/papers/ARR-2026-6PJB7KCG9N82D9MP/ https://doi.org/10.5281/zenodo.24731250

```bibtex
@article{arr_2026_6pjb7kcg9n82d9mp,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD I = 2 Two-Pion Four-Point Correlators: All-Coupling Direct-Crossed Wick Positivity, Exact 1D SU(N) Repulsive Scattering Solutions, and 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6PJB7KCG9N82D9MP (v1)},
  url     = {https://airr.science/papers/ARR-2026-6PJB7KCG9N82D9MP/},
  doi     = {10.5281/zenodo.24731250},
}
```

## Abstract

We prove three cluster-expansion-free, non-perturbative theorems for the maximal-isospin (I = 2, pi+pi+) two-pion four-point correlator C_{pi pi}^{I=2}(t) = D_tilde(t) - C_tilde(t) in SU(N) staggered lattice QCD (N >= 2, bare quark mass m > 0). First, on any finite D-dimensional periodic torus with even side lengths (D >= 1) at arbitrary gauge coupling beta >= 0 and sea-flavor count N_f >= 0, expressing the Direct and Crossed Wick contractions via the slice-summed positive semi-definite Gram matrix M(t; U) = B^dag B >= 0 proves pointwise positivity 0 <= C_tilde <= ||M_11||_HS ||M_22||_HS <= D_tilde, the exact same-site 1/N quark-exchange floor (1/N) D_tilde_{x,x} <= C_tilde_{x,x} <= D_tilde_{x,x}, and the unconditional Combes-Thomas mass floor M_{pi pi}^{I=2} >= 4 arcsinh(m). Second, in 1D SU(N) staggered QCD with N_f = 2 on an antiperiodic ring of even length N_tau >= 2, fermion-determinant cancellation yields exact finite closed forms: for SU(2), pseudoreality locks C_{pi pi}^{I=2}(t; W) = C_tilde(t; W) = (1/2) D_tilde(t; W) (R_{I=2} === 1/2, odd-t chiral limit 80/21), whereas for physical SU(3) we derive an explicit polynomial formula for <C_{pi pi}^{I=2}>, an exact 8-harmonic formula for <C_tilde> (explicit H_0..H_7 in Appendix A), strict repulsion 0 < R_{I=2}^{SU(3)} < 2/3, and exact rational odd-t chiral limits 16, 236/23, and 92/151. Third, in 4D Yang-Mills and staggered QCD (kappa_QCD > 0), sixth-power Combes-Thomas gradient bounds ||grad_HS C_bar_{pi pi}^{I=2}(t)||_HS^2 <= 8 N (N-1)^2 Phi(d,m)^6 / (V m^4) yield >3.87e12x variance and Herbst tightening at m = 3, d = 4 (>2.52e15x at m = 4, d = 4). All 24 benchmark rows are certified at 140-digit algebraic precision and formally verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD I = 2
TWO-PION FOUR-POINT CORRELATORS: ALL-COUPLING
DIRECT–CROSSED WICK POSITIVITY, EXACT 1D SU(N) REPULSIVE
SCATTERING SOLUTIONS, AND 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, non-perturbative theorems for the maximal-
isospin (I = 2, π+π+) two-pion four-point correlator CI=2
ππ (t) = eD(t) −eC(t) in SU(N) staggered
lattice QCD (N ≥2, bare quark mass m > 0). First, on any finite D-dimensional periodic torus
with even side lengths (D ≥1) at arbitrary gauge coupling β ≥0 and arbitrary sea-flavor count
Nf ≥0, expressing the zero-momentum Direct ( eD) and Crossed quark-exchange ( eC) Wick con-
tractions via the slice-summed 2N × 2N positive semi-definite propagator Gram matrix M(t; U) =
B†B ⪰0 proves pointwise positivity 0 ≤eCx1,x2(t; U) ≤∥M11∥HS∥M22∥HS ≤eDx1,x2(t; U) (hence
CI=2
ππ (x1, x2; t; U) ≥0 configuration-by-configuration), the exact same-site 1/N quark-exchange
floor
1
N eDx,x ≤eCx,x ≤eDx,x (0 ≤CI=2
ππ (x, x) ≤(1 −
1
N ) eDx,x), and the unconditional Combes–
Thomas mass floor M I=2
ππ
≥4 arcsinh(m). Second, in 1D SU(N) staggered QCD with Nf = 2
dynamical flavors on an antiperiodic ring of even length Nτ ≥2, fermion-determinant cancellation
yields exact finite closed forms requiring neither infinite series nor quadrature: for SU(2), pseu-
doreality enforces configuration-wise identity CI=2
ππ (t; W) = eC(t; W) = 1
2 eD(t; W) (hence ensemble
ratio RSU(2)
I=2
≡1
2, with odd-t chiral limit limm→0+⟨CI=2
ππ (todd)⟩= 80
21), whereas for physical SU(3)
we obtain an explicit polynomial formula for ⟨CI=2
ππ (t)⟩, an exact 8-harmonic formula for ⟨eC(t)⟩
(with explicit polynomials H0, . . . , H7 listed in Appendix A), strict finite-volume repulsive sup-
pression 0 < RSU(3)
I=2 (t; m, Nτ) <
2
3 for every m > 0 and t, and exact rational odd-t chiral limits
limm→0+⟨CI=2
ππ ⟩= 16, limm→0+⟨eC⟩= 236
23 , and limm→0+ RSU(3)
I=2
=
92
151 ≈0.609272. Third, in 4D
Yang–Mills and dynamical staggered QCD (κQCD > 0, even Ns, Nτ ≥4), site-orthogonality and
Combes–Thomas slice norms yield sixth-power exponentially distance-decaying Hilbert–Schmidt
gradient ceilings ∥∇HSC
I=2
ππ (t)∥2
HS ≤
8N(N−1)2Φ(d,m)6
V m4
, producing > 3.87 × 1012× variance and
Herbst concentration tightening at m = 3, d = 4 (> 2.52 × 1015× at m = 4, d = 4).
All 24
benchmark rows (Tables 1–3) are certified at true 140-digit algebraic interval precision (zero special
functions, zero quadrature), cross-checked by four independent pytest tests, and formally verified
in standalone zero-axiom Lean 4.36.0.
1. Introduction
The maximal-isospin (I = 2, π+π+) two-pion channel is the benchmark hadronic scattering
system in lattice QCD: free of disconnected annihilation diagrams, its finite-volume energy shift
∆Eππ > 0 encodes the repulsive s-wave scattering length aI=2
0
via Lüscher’s quantization for-
mula [5, 6]. At the quark level, the repulsive interaction arises from Pauli quark exchange between
the two pions, entering the four-point correlator as a negative Crossed diagram eC subtracted from
the positive Direct diagram eD: CI=2
ππ (t) = eD(t) −eC(t). While Weingarten’s classic hadron in-
equalities [7] constrain two-point meson and baryon correlators, rigorous non-perturbative bounds
on the four-point Direct–Crossed difference, exact finite-volume Nf = 2 dynamical benchmarks,
and finite-volume estimator concentration for four-point scattering observables remain sparsely
developed.
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
In this paper we establish three rigorous, cluster-expansion-free non-perturbative theorems for
I = 2 two-pion four-point correlators in SU(N) staggered lattice QCD:
(1) All-coupling Direct–Crossed Wick positivity, 1/N quark-exchange floor, and
Combes–Thomas mass floor (Theorem 2.2): On any D-dimensional periodic torus
with even side lengths (D ≥1, N ≥2, m > 0, arbitrary β ≥0 and Nf ≥0), recasting eD
and eC through the slice-summed Gram matrix M = B†B ⪰0 proves configuration-wise
positivity 0 ≤eCx1,x2 ≤eDx1,x2, the exact same-site 1/N quark-exchange floor
1
N eDx,x ≤
eCx,x ≤eDx,x (hence 0 ≤CI=2
ππ (x, x) ≤(1 −1
N ) eDx,x), and the Combes–Thomas two-pion
mass floor MI=2
ππ
≥4 arcsinh(m).
(2) Exact 1D SU(3) and SU(2) Nf = 2 finite closed forms and chiral repulsion limits
(Theorem 3.1): Exact fermion-determinant cancellation on the even antiperiodic ring
yields purely finite closed forms (zero infinite series, zero quadrature): SU(2) pseudoreality
locks RSU(2)
I=2
≡1
2 identically, whereas physical SU(3) obeys strict finite-volume repulsion
0 < RSU(3)
I=2 (t; m, Nτ) < 2
3 for all m > 0, approaching 2
3 as Nτ →∞and exact rational chiral
odd-t limits ⟨CI=2
ππ ⟩= 16, ⟨eC⟩= 236
23 , and RSU(3)
I=2
= 92
151 as m →0+.
(3) Exponentially distance-decaying 4D Bakry–Émery concentration (Theorem 4.1):
Inside the 4D Bakry–Émery logarithmic Sobolev window κQCD > 0 [1, 4], sixth-power
Combes–Thomas gradient bounds ∥∇HSC
I=2
ππ (t)∥2
HS ≤8N(N −1)2Φ(d, m)6/(V m4) yield
O(Φ(d, m)6/(V m4)) variances and Θ(V m4/Φ(d, m)6) Herbst rates, tightening distance-
blind d = 0 bounds by > 3.87 × 1012× at m = 3, d = 4.
All 24 discrete benchmark rows (Tables 1–3) are certified at true 140-digit algebraic interval
precision (mp.mp.dps = mp.iv.dps = 140, zero special functions, zero quadrature), cross-checked
by four independent pytest tests, and formally verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling Direct–Crossed Wick Positivity and Combes–Thomas Mass Floor
Let Λ = TD−1
Ns
× TNτ (D ≥1, Ns, Nτ ≥2 even, V = ND−1
s
Nτ) with SU(N) link variables
U ∈SU(N)|E| (N ≥2). Define the standard D-dimensional staggered Dirac operator on CNV with
bare mass m > 0 and antiperiodic temporal boundary conditions by
D(U) := mI + Dhop(U),
Dhop(U)ψ

(x) := 1
2
D
X
µ=1
ηµ(x)

σ+
µ (x)Uµ(x)ψ(x + ˆµ) −σ−
µ (x)Uµ(x −ˆµ)†ψ(x −ˆµ)

,
(1)
where ηµ(x) := (−1)
P
ν<µ xν ∈{±1} are the Kogut–Susskind phases and σ±
µ (x) = −1 if µ = D
and the link wraps across the temporal boundary (+1 otherwise). Then Dhop(U)† = −Dhop(U)
anti-commutes with the site-parity operator (ϵψ)(x) := (−1)
PD
µ=1 xµψ(x), whence ϵD(U)ϵ = D(U)†
and det D(U) > 0. The propagator G(y, x; U) := D(U)−1
y,x ∈CN×N satisfies ϵ(x)G(x, y; U)ϵ(y) =
G(y, x; U)†.
Definition 2.1 (Zero-Momentum I = 2 Two-Pion Direct and Crossed Contractions). For two
degenerate staggered quark flavors u, d, let P +(x) := ¯d(x)ϵ(x)u(x) and P −(x) := ¯u(x)ϵ(x)d(x) be
the local Goldstone π± interpolating fields. Given spatial sources x1 = (⃗x1, 0), x2 = (⃗x2, 0) and
time separation t ∈ZNτ , stack the slice-t propagator columns from source xa (a ∈{1, 2}) into the
NN D−1
s
×N matrix Ba(t; U) := {G((⃗y, t), xa; U)}⃗y∈TD−1
Ns , and define the N ×N slice-summed Gram
blocks
Mab(t; U) := Ba(t; U)†Bb(t; U) =
X⃗
y∈TD−1
Ns
G((⃗y, t), xa; U)† G((⃗y, t), xb; U) ∈CN×N.
(2)


EXACT BOUNDS FOR LATTICE QCD I = 2 TWO-PION FOUR-POINT CORRELATORS
3
Evaluating the Grassmann Wick contraction
1
2
P⃗
y1,⃗y2⟨P +(⃗y1, t)P +(⃗y2, t)P −(x1)P −(x2)⟩U using
ϵ(x)G(x, y)ϵ(y) = G(y, x)† yields the zero-momentum Direct, Crossed (quark-exchange), and I = 2
two-pion correlators:
eDx1,x2(t; U) := C(x1)
π
(t; U) C(x2)
π
(t; U) =
Tr M11(t; U)
Tr M22(t; U)

,
(3)
eCx1,x2(t; U) :=
X⃗
y1,⃗y2
Tr
G(y1, x1)G(y2, x1)†G(y2, x2)G(y1, x2)†
=


M12(t; U)


2
HS,
(4)
CI=2
ππ (x1, x2; t; U) := eDx1,x2(t; U) −eCx1,x2(t; U),
(5)
where C(xa)
π
(t; U) := Tr Maa(t; U) = P⃗
y ∥G((⃗y, t), xa; U)∥2
HS is the single-pion correlator.
For temporal distance d := min(t, Nτ −t) and µ := arcsinh(m) > 0, define the optimal Combes–
Thomas resolvent envelope [3]
Φ(d, m) :=
inf
0≤α<µ
e−αd
m −sinh α =



1
m,
dm ≤1,
z−d
∗
m−1
2 (z∗−z−1
∗
),
dm > 1,
z∗:= dm +
p
d2(m2 + 1) −1
d + 1
. (6)
Theorem 2.2 (All-Coupling Direct–Crossed Positivity, 1/N Repulsion Floor, and Mass Floor).
For every D ≥1, every even Ns, Nτ ≥2, every N ≥2, every m > 0, every U ∈SU(N)|E|, and
every t ∈ZNτ (with d := min(t, Nτ −t)):
(1) Configuration-wise Direct–Crossed Wick positivity:
For any two sources x1 =
(⃗x1, 0), x2 = (⃗x2, 0),
0 ≤eCx1,x2(t; U) ≤


M11(t; U)


HS


M22(t; U)


HS ≤eDx1,x2(t; U),
(7)
and hence CI=2
ππ (x1, x2; t; U) ≥0 pointwise for every gauge configuration U.
(2) Exact same-site 1/N quark-exchange floor and (1−1/N) ceiling: When x1 = x2 = x
(writing Mx := M11 = M22 = M12 ⪰0),
1
N
eDx,x(t; U) ≤eCx,x(t; U) ≤eDx,x(t; U),
0 ≤CI=2
ππ (x, x; t; U) ≤

1 −1
N

eDx,x(t; U).
(8)
Consequently, under any gauge-field probability measure µ with ⟨eDx,x(t)⟩µ > 0 (in partic-
ular, any strictly positive Haar density such as pure Wilson Yang–Mills at any β ≥0 or
dynamical QCD with arbitrary Nf ≥1), the repulsive I = 2 scattering ratio RI=2(t) :=
⟨CI=2
ππ (x, x; t)⟩µ/⟨eDx,x(t)⟩µ satisfies 0 ≤RI=2(t) ≤1 −1
N .
(3) All-coupling Combes–Thomas envelope and two-pion mass floor:
0 ≤C(x)
π (t; U) ≤N Φ(d, m)2,
0 ≤CI=2
ππ (x1, x2; t; U) ≤eDx1,x2(t; U) ≤N2 Φ(d, m)4,
(9)
with the sharpened same-site ceiling CI=2
ππ (x, x; t; U) ≤N(N −1) Φ(d, m)4. In particular, on
any sequence of lattices with Nτ ≥2d →∞, the I = 2 two-pion mass obeys the unconditional
all-coupling floor
MI=2
ππ
:= lim inf
d→∞

−1
d ln

CI=2
ππ (x1, x2; d)

µ

= −lim sup
d→∞
1
d ln

CI=2
ππ (x1, x2; d)

µ ≥4 arcsinh(m).
Proof. For part (1), by (2) and trace cyclicity,
eCx1,x2(t; U) = Tr(M†
12M12) = Tr(B†
2B1B†
1B2) = Tr
(B1B†
1)(B2B†
2)

≥0.


4
LLUÍS ERIKSSON
Since BaB†
a ⪰0 has the exact same non-zero eigenvalues as Maa = B†
aBa ⪰0, Cauchy–Schwarz in
the Hilbert–Schmidt inner product gives
Tr
(B1B†
1)(B2B†
2)

≤∥B1B†
1∥HS∥B2B†
2∥HS = ∥M11∥HS∥M22∥HS
≤(Tr M11)(Tr M22) = eDx1,x2(t; U),
using (PN
i=1 λ2
i )1/2 ≤PN
i=1 λi for λi ≥0. This proves (7).
For part (2), when x1 = x2 = x, let λ1, . . . , λN ≥0 be the eigenvalues of Mx ⪰0. Then eDx,x =
(PN
i=1 λi)2 and eCx,x = PN
i=1 λ2
i , so Cauchy–Schwarz (PN
i=1 λi)2 ≤N PN
i=1 λ2
i gives 1
N eDx,x ≤eCx,x ≤
eDx,x, proving (8) and (by taking expectations) 0 ≤RI=2(t) ≤1 −1
N .
For part (3), let Pt denote orthogonal projection onto time slice xD = t, and define the tem-
poral Combes–Thomas boost Dα := eαρD(U)e−αρ with 1-Lipschitz temporal distance ρ(z) :=
distTNτ (zD, 0). Because temporal links carry hopping prefactor 1
2 and | 1
2(e±α −e∓α)| = sinh α,
the symmetric part of Dα satisfies
1
2(Dα + D†
α) ⪰(m −sinh α)I for all 0 ≤α < µ, whence
∥D−1
α ∥op ≤(m −sinh α)−1 and ∥PtD(U)−1P0∥op ≤e−αd∥D−1
α ∥op ≤
e−αd
m−sinh α.
Maximizing the
strictly concave function f(α) := αd + ln(m −sinh α) (f′′(α) < 0) on [0, µ) yields α∗= 0 if
dm ≤1 and the unique root z∗= eα∗> 1 of (d + 1)z2 −2dmz −(d −1) = 0 if dm > 1, proving
∥PtD(U)−1P0∥op ≤Φ(d, m). Since C(x)
π (t; U) = PN
c=1 ∥PtD(U)−1P0ex,c∥2
2 ≤N∥PtD(U)−1P0∥2
op ≤
N Φ(d, m)2, combining with (7)–(8) establishes (9). Finally, since Φ(d, m) ≤e−αd/(m −sinh α) for
every α ∈[0, µ), lim supd→∞
1
d ln Φ(d, m) ≤−µ, yielding MI=2
ππ
≥4µ = 4 arcsinh(m).
□
3. Exact 1D SU(3) and SU(2) Nf = 2 Repulsive Scattering Solutions
To solve the dynamical two-flavor (Nf = 2) I = 2 scattering problem in exact closed form,
consider 1D SU(N) staggered lattice QCD (D = 1, N ∈{2, 3}) on an even antiperiodic ring TNτ
(Nτ ≥2 even) [2]. After gauge-fixing all temporal links except one to IN, the measure reduces to a
single Haar integral over the Polyakov loop W ∈SU(N) with eigenvalues {eiθa}N
a=1 (PN
a=1 θa ≡0
(mod 2π)) weighted by (det D1(W))2:
det D1(W) = 2−N(Nτ−1)
N
Y
a=1
c + cos θa

,
c := cosh(Nτµ),
µ := arcsinh(m).
(10)
For each t ∈{0, 1, . . . , Nτ −1}, set At := sinh((Nτ −t)µ), Bt := sinh(tµ) for t even, and At :=
cosh((Nτ −t)µ), Bt := cosh(tµ) for t odd; define
pt := A2
t + B2
t ,
st := (−1)t 2AtBt.
(11)
Diagonalizing W gives the exact scalar propagator magnitude squared |gt(eiθ)|2 =
pt−st cos θ
cosh2 µ (c+cos θ)2 ,
and hence
eD(t; W) =
 N
X
a=1
|gt(eiθa)|2
!2
,
eC(t; W) =
N
X
a=1
|gt(eiθa)|4,
CI=2
ππ (t; W) = 2
X
1≤a<b≤N
|gt(eiθa)|2 |gt(eiθb)|2.
(12)
Theorem 3.1 (Exact 1D SU(2) Pseudoreality vs. SU(3) Nf = 2 Repulsive Scattering). For every
bare mass m > 0, every even Nτ ≥2, and every t ∈{0, 1, . . . , Nτ −1} in 1D Nf = 2 dynamical
staggered QCD (with c = cosh(Nτµ), S := sinh(Nτµ), q := e−Nτµ):


EXACT BOUNDS FOR LATTICE QCD I = 2 TWO-PION FOUR-POINT CORRELATORS
5
(1) Exact SU(2) pseudoreality saturation: For N = 2, CI=2
ππ (t; W) = eC(t; W) = 1
2 eD(t; W)
identically for every W ∈SU(2) (so RSU(2)
I=2 (t; m, Nτ) ≡1
2), and

CI=2
ππ (t)

SU(2),Nf=2 =
2
p2
t + 1
4s2
t

cosh4 µ
c4 + 3
2c2 + 1
8
,
(13)
with odd-t chiral limit limm→0+⟨CI=2
ππ (todd)⟩SU(2),Nf=2 = 80
21.
(2) Exact finite closed forms for physical SU(3) (N = 3): Setting Z3(c) := c6 −1
2c4 +
c3 + 3
16c2 −3
8c + 1
8,

CI=2
ππ (t)

SU(3),Nf=2 = (6c2 + 3) p2
t + (4c + 1) ptst +
−c2 + 3c −1
4

s2
t
cosh4 µ Z3(c)
,
(14)

 eC(t)

SU(3),Nf=2 =
1
cosh4 µ Z3(c)
7
X
k=0
Hk(c, pt, st) (−1)k(c + kS) qk
S3
,
(15)
where H0, . . . , H7 are explicit rational polynomials of degree at most 4 in c and quadratic
in (pt, st) (total degree 6 in (c, pt, st) for k ≤5, total degree 4 for H6, and H7 =
1
32s2
t ),
extracted from the SU(3) Weyl measure 1
6|∆(eiθ)|2 and listed explicitly in Appendix A.
(3) Strict finite-volume repulsion, Nτ →∞saturation, and exact rational chiral
limits: For every m > 0, even Nτ ≥2, and t ∈{0, . . . , Nτ −1},
0 < RSU(3),Nf=2
I=2
(t; m, Nτ) < 2
3 = 1 −1
N ,
(16)
with Nτ →∞saturation limNτ→∞⟨CI=2
ππ (t)⟩=
6
cosh4 µe−4µt (MI=2
ππ
= 4 arcsinh(m)) and
limNτ→∞RSU(3),Nf=2
I=2
= 2
3. In the chiral limit m →0+ at fixed even Nτ ≥2, every even-t
correlator (including t = 0) vanishes, whereas every odd t converges to the exact rational
limits
lim
m→0+

CI=2
ππ (todd)

= 16,
lim
m→0+

 eC(todd)

= 236
23 ,
lim
m→0+ RSU(3),Nf=2
I=2
(todd) = 92
151.
(17)
Proof. For part (1), any W ∈SU(2) has eigenvalues e±iθ with identical cos(±θ) = cos θ, so
|gt(eiθ)|2 = |gt(e−iθ)|2 identically, immediately forcing CI=2
ππ (t; W) = eC(t; W) = 2|gt(eiθ)|4 =
1
2 eD(t; W). Multiplying 2|gt(eiθ)|4 by the Nf = 2 determinant factor (c + cos θ)4 cancels the de-
nominator identically, leaving
2
cosh4 µ(pt −st cos θ)2. Integrating against the SU(2) Weyl density
2
π sin2 θ dθ using
2
π
R π
0 {1, cos2 θ, cos4 θ} sin2 θ dθ = {1, 1
4, 1
8} yields ZSU(2),Nf=2(c) = c4 + 3
2c2 + 1
8
and (13). At m →0+ for odd t, c = 1, cosh µ = 1, pt = 2, st = −2, giving 2(4 + 1)/(21/8) = 80
21.
For part (2), multiplying CI=2
ππ (t; W) in (12) by the SU(3) Nf = 2 determinant factor Q3
j=1(c +
cos θj)2 cancels (c + cos θa)2(c + cos θb)2 identically in every pair (a, b). By S3 Weyl symmetry,
the Haar expectation equals
6
cosh4 µ Z3(c) times the constant term [z0
1z0
2] of 1
6|∆(z1, z2, z3)|2(pt −
st cos θ1)(pt −st cos θ2)(c + cos θ3)2 (z3 = z−1
1 z−1
2 ), where |∆|2 = Q
a<b(2 −za/zb −zb/za). Direct
finite Laurent expansion yields Z3(c) and (14). Similarly, in ⟨eC(t)⟩, multiplying by Q3
j=1(c+cos θj)2
leaves a single denominator (c+cos θ1)−2 multiplied by the finite Laurent polynomial Pcr(z1, z2) :=
|∆|2(pt−st cos θ1)2(c+cos θ2)2(c+cos θ3)2, whose z0
2-projection has degree 7 in z±1
1 . Differentiating
the Poisson kernel
1
c+cos θ = 1
S
P
k∈Z(−q)|k|eikθ with respect to c gives
1
(c+cos θ)2 =
1
S3
P
k∈Z(−1)k(c+
|k|S)q|k|eikθ; orthogonality eliminates all |k| > 7, proving (15).
For part (3), for any m > 0 and any t, pt −st cos θ = A2
t + B2
t −(−1)t2AtBt cos θ > 0 almost
everywhere on SU(3) (strictly everywhere if t̸ = Nτ/2, and vanishing only at cos θ = (−1)t when


6
LLUÍS ERIKSSON
t = Nτ/2), so |gt(eiθa)|2 > 0 a.e. and ⟨CI=2
ππ (t)⟩> 0, giving RI=2 > 0. Moreover, for any W ∈SU(3),
eD(t; W) −3
2CI=2
ππ (t; W) = 1
2
X
1≤a<b≤3

|gt(eiθa)|2 −|gt(eiθb)|22
≥0.
Since u 7→
pt−stu
(c+u)2 is strictly non-constant on [−1, 1] (numerator degree ≤1, denominator de-
gree 2, pt > 0 for all m > 0 and all t), the right-hand side is strictly positive on the open set
{cos θ1̸ = cos θ2} ⊂SU(3), proving (16). As Nτ →∞at fixed t, c ∼1
2eNτµ, pt ∼1
4e2(Nτ−t)µ, and
|st| = 2AtBt = O(eNτµ), so st/pt = O(e−(Nτ−2t)µ) and (4c + 1)ptst/(c2p2
t ) = O(e−2(Nτ−t)µ) →0;
hence (14)–(15) give ⟨CI=2
ππ ⟩∼
6
cosh4 µe−4µt and ⟨eC⟩∼
3
cosh4 µe−4µt (RI=2 →2
3). Finally, as m →0+
at fixed even Nτ ≥2, every even t (including t = 0, where p0 = S2 = O(m2) and s0 = 0) satisfies
⟨CI=2
ππ ⟩= O(m4) →0 and ⟨eC⟩= O(m) →0, whereas for odd t we have c →1, pt →2, st →−2, so
Z3(1) = 23
16, (14) gives 23/(23/16) = 16, and in eC(todd) = P3
a=1
4
(1+cos θa)2 the factor (1 + cos θa)2
cancels completely against Q
j(1 + cos θj)2, yielding
1
Z3(1) · 2[z0
1z0
2](|∆|2(1 + cos θ2)2(1 + cos θ3)2) =
59/4
23/16 = 236
23 , ⟨eD⟩= 604
23 , and RI=2 =
16
604/23 = 92
151, proving (17).
□
4. 4D Bakry–Émery Exponentially Distance-Decaying Concentration
On the 4D periodic torus Λ = T3
Ns × TNτ with even side lengths (Ns, Nτ ≥4, V = N3
s Nτ, |E| =
4V ), consider the dynamical SU(N) lattice QCD measure dµdyn(U) := Z−1e−SW (U)(det D(U))Nf dµH(U)
with standard Wilson action SW (U) := β P
p∈P(1 −1
N Re Tr Up) (γ := β/N2 ≥0) and Nf ∈Z≥0
staggered flavors of bare mass m > 0 (D(U) as in (1)), equipped with the Hilbert–Schmidt metric
⟨X, Y ⟩HS = Tr(X†Y ) and Bakry–Émery curvature lower bound
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
(18)
For each time separation t ∈ZNτ , define the translation-averaged same-site Direct, Crossed, and
I = 2 two-pion estimators by
D(t; U) := 1
V
X
x∈Λ
eDx,x(t; U),
C(t; U) := 1
V
X
x∈Λ
eCx,x(t; U),
C
I=2
ππ (t; U) := D(t; U) −C(t; U),
(19)
where for each source x = (⃗x, x4), Mx(t; U) := P⃗
y G((⃗y, x4 + t), x; U)†G((⃗y, x4 + t), x; U).
Theorem 4.1 (Exponentially Distance-Decaying 4D Bakry–Émery Four-Point Concentration).
Assume κQCD > 0 on Λ = T3
Ns × TNτ (Ns, Nτ ≥4 even, N ≥2, Nf ≥0, m > 0). Then µdyn
satisfies LSI(κQCD), and for every t ∈ZNτ (d := min(t, Nτ −t)), every U ∈SU(N)|E|, and every
u > 0:
(1) Sixth-power Combes–Thomas gradient ceilings:


∇HSC
I=2
ππ (t)


2
HS ≤8N(N −1)2 Φ(d, m)6
V m4
,


∇HSC(t)


2
HS ≤8N Φ(d, m)6
V m4
,


∇HSD(t)


2
HS ≤8N3 Φ(d, m)6
V m4
.
(20)
(2) Distance-decaying variance ceilings and Herbst concentration: With rate cI=2(d, m) :=
κQCDm4/(16N(N −1)2Φ(d, m)6),
V Varµdyn
C
I=2
ππ (t)

≤8N(N −1)2 Φ(d, m)6
κQCD m4
,
(21)
µdyn


C
I=2
ππ (t) −EC
I=2
ππ (t)


 ≥u

≤2 exp
−cI=2(d, m) V u2
,
(22)


EXACT BOUNDS FOR LATTICE QCD I = 2 TWO-PION FOUR-POINT CORRELATORS
7
tightening the distance-blind (d = 0) bound by the exact exponential factor Gain(d, m) :=
(m Φ(d, m))−6 = Θ(d−6e6 arcsinh(m) d). Analogous variance and Herbst bounds hold for C(t)
and D(t) with N(N −1)2 replaced by N and N3.
Proof. On the 4D torus with even side lengths Ns, Nτ ≥4 (so no plaquette repeats a link), RicHS =
N
2 I and each link belongs to 6 plaquettes, giving | HessHS SW (η, η)| ≤24γN∥η∥2
HS. For Nf ≥1,
setting H := D†D = m2I −D2
hop ⪰m2I and G−:= DhopH−1 gives ∥G−∥op ≤
1
2m, ∥D−1∥op ≤m−1,
∥D′∥2
HS = 1
2∥η∥2
HS, ∥D′′∥1 ≤∥η∥2
HS, and
d2
ds2 (−Nf ln det D) = Nf Tr(G−D′′) + Nf Tr((D−1D′)2)
(by ϵ-chiral annihilation Tr(mH−1D′′) = 0). Hence | HessHS(−Nf ln det D)(η, η)| ≤Nf m+1
2m2 ∥η∥2
HS,
establishing LSI(κQCD) via Bakry–Émery [1].
For part (1), let Px denote the orthogonal projection onto site x = (⃗x, x4) ∈Λ and Px4+t the or-
thogonal projection onto time slice x4+t (mod Nτ). Differentiating Mx(t; U) = PxD(U)−1†Px4+tD(U)−1Px
along a constant-speed geodesic Ue(s) = esηeUe (ηe ∈su(N)), using
d
dsD−1 = −D−1D′D−1:
d
ds


s=0
Mx(t; U(s)) = −Px

D−1†D′†D−1†Px4+tD−1 + D−1†Px4+tD−1D′D−1
Px.
For any smooth family of Hermitian matrices Ax ∈CN×N supported at site x, taking the trace
yields
1
V
X
x∈Λ
Tr

Ax
d
ds


s=0
Mx

= −2
V Re Tr
D′ D−1WD−1
,
W :=
X
x∈Λ
PxAxPxD−1†Px4+t.
Choosing Ax = 2((Tr Mx)IN −Mx) for C
I=2
ππ (t), Ax = 2Mx for C(t), and Ax = 2(Tr Mx)IN for
D(t) matches the respective derivatives. Applying Theorem 2.2(3) with shifted temporal distance
ρ(z) := distTNτ (z4, x4) gives ∥Px4+tD−1Px∥op ≤Φ(d, m) uniformly in x, so 0 ⪯Mx ⪯Φ(d, m)2IN
and every eigenvalue λi of Mx lies in [0, Φ(d, m)2]:
• for C
I=2
ππ : Ax has eigenvalues 2 P
j̸=i λj ∈[0, 2(N −1)Φ(d, m)2], hence ∥Ax∥HS ≤2
√
N(N −
1)Φ(d, m)2;
• for C: ∥Ax∥HS = 2∥Mx∥HS ≤2
√
N Φ(d, m)2;
• for D: ∥Ax∥HS = 2
√
N Tr Mx ≤2N3/2 Φ(d, m)2.
Because the site projections {Px}x∈Λ are pairwise orthogonal, the blocks Wx := PxAxPxD−1†Px4+t
have pairwise orthogonal column spaces (ranges, inside ran Px) across x ∈Λ, giving
∥W∥2
HS =
X
x∈Λ


PxAxPxD−1†Px4+t


2
HS ≤
X
x∈Λ
∥Ax∥2
HS ∥PxD−1†Px4+t∥2
op ≤V Φ(d, m)2 max
x∈Λ ∥Ax∥2
HS.
Since ∥D−1∥op ≤m−1 and ∥D′∥HS =
1
√
2∥η∥HS, Cauchy–Schwarz yields


2
V Re Tr(D′ D−1WD−1)


 ≤2
V · ∥η∥HS
√
2
· ∥W∥HS
m2
,
squaring to (20). Poincaré’s inequality and Herbst’s sub-Gaussian concentration bound [4] under
LSI(κQCD) yield (21)–(22).
□
5. Certified 140-Digit Benchmarks, Lean 4 Verification, and Cross-Checks
All 24 benchmark rows across Tables 1–3 are certified by certify_pion_scattering.py in true
140-digit algebraic interval arithmetic (mp.mp.dps = mp.iv.dps = 140, zero special functions, zero
quadrature, evaluating eµ = m +
√
m2 + 1 purely algebraically) and outward-rounded strictly via
exact integer divmod arithmetic from certs_pion_scattering.json. The standalone zero-import,
zero-axiom Lean 4.36.0 file PionScatteringCerts.lean passes lean with -DwarningAsError=true,
zero warnings, and zero axioms across 6 theorems proved strictly by rfl. Four independent pytest


8
LLUÍS ERIKSSON
tests pass: (1) 4D SU(3) exact staggered Dirac inversion verifying Theorem 2.2; (2) 25,000-sample
Haar SU(3) Nf = 2 Monte Carlo plus SU(2) pseudoreality and chiral limit m = 10−5 verify-
ing Theorem 3.1; (3) 4D SU(3) central finite-difference verification of all three sixth-power gra-
dient ceilings (20); and (4) independent 100-digit recomputation of all 24 JSON rows.
All re-
production artifacts are archived at the companion repository https://airr.science/papers/
ARR-2026-6PJB7KCG9N82D9MP/.
Table 1. Certified 140-digit exact 1D SU(3) Nf = 2 two-pion I = 2 scatter-
ing benchmarks (Theorem 3.1), showing strict finite-volume repulsive suppression
RI=2 < 2
3 (dropping to 0.366353 at m = 1/5, Nτ = 4, t = 2) and the all-coupling
Combes–Thomas ceiling 6Φ(d, m)4 (↑, 4 sig. digits; outward binary interval round-
ing yields 3.751e+03 for exact 6 · 54 = 3750 at non-dyadic m = 1/5).
m
Nτ
t
CI=2
ππ (t) interval
eC(t) interval
RI=2(t) interval
6Φ(d, m)4 (↑)
1/5
4
1
[8.075560, 8.075561]
[4.302429, 4.302430]
[0.652412, 0.652413]
3.751e+03
1/5
4
2
[0.353967, 0.353968]
[0.612224, 0.612225]
[0.366352, 0.366353]
3.751e+03
1/2
4
1
[0.874548, 0.874549]
[0.453711, 0.453712]
[0.658416, 0.658417]
9.600e+01
1/2
4
2
[0.198094, 0.198095]
[0.205183, 0.205184]
[0.491210, 0.491211]
9.600e+01
1
4
1
[0.046988, 0.046989]
[0.024556, 0.024557]
[0.656763, 0.656764]
6.000e+00
1
4
2
[0.004163, 0.004164]
[0.003854, 0.003855]
[0.519253, 0.519254]
2.004e+00
1/2
6
1
[0.596555, 0.596556]
[0.302987, 0.302988]
[0.663175, 0.663176]
9.600e+01
1/2
6
2
[0.092960, 0.092961]
[0.064624, 0.064625]
[0.589906, 0.589907]
9.600e+01
1/2
6
3
[0.048129, 0.048130]
[0.034397, 0.034398]
[0.583202, 0.583203]
6.636e+01
1
6
3
[0.000129, 0.000130]
[0.000114, 0.000115]
[0.532181, 0.532182]
2.541e-01
Table 2. Certified 140-digit 1D Nf = 2 color-group comparison: SU(2) pseu-
doreality exact saturation (RI=2 ≡0.500000) vs. SU(3) finite-volume repulsion
(RI=2 →92
151 ≈0.609272 as m →0+ at odd t, and →2
3 as Nτ →∞).
N
m
Nτ
t
CI=2
ππ (t) interval
eC(t) interval
RI=2(t) interval
2
1/10
4
1
[3.340611, 3.340612]
[3.340611, 3.340612]
[0.500000, 0.500000]
2
1/2
4
1
[0.344086, 0.344087]
[0.344086, 0.344087]
[0.500000, 0.500000]
2
1
6
3
[0.000065, 0.000066]
[0.000065, 0.000066]
[0.500000, 0.500000]
3
1/10
4
1
[13.352694, 13.352695]
[7.836738, 7.836739]
[0.630158, 0.630159]
3
1/2
8
1
[0.565116, 0.565117]
[0.283372, 0.283373]
[0.666026, 0.666027]
3
2
6
3
[0.000000, 0.000001]
[0.000000, 0.000001]
[0.526518, 0.526519]
Table 3. Certified 140-digit 4D Bakry–Émery exponentially distance-decaying con-
centration ceilings for C
I=2
ππ (t) at γ = 1/100 (Theorem 4.1): upward-rounded (↑) ceil-
ings for Φ(d, m) and V Var, downward-rounded (↓) lower bounds for κQCD, Herbst
rate cI=2, and Gain(d, m) = (mΦ(d, m))−6 (exact 1 at d = 0, interior floor 0.9999).
N
Nf
m
d
κQCD (↓)
Φ(d, m) (↑)
V Var(CI=2
ππ ) (↑)
cI=2 (↓)
Gain(d, m) (↓)
3
0
3
0
0.780000
3.334e-01
2.085e-03
2.398e+02
9.999e-01
3
0
3
2
0.780000
5.550e-02
4.437e-08
1.126e+07
4.697e+04
3
0
3
4
0.780000
2.660e-03
5.381e-16
9.292e+14
3.873e+12
3
2
3
2
0.335555
5.550e-02
1.032e-07
4.847e+06
4.697e+04
3
2
3
4
0.335555
2.660e-03
1.251e-15
3.997e+14
3.873e+12
3
2
4
4
0.467500
6.775e-04
7.754e-20
6.448e+18
2.525e+15
4
2
3
4
0.595555
2.660e-03
2.115e-15
2.365e+14
3.873e+12
2
2
3
4
0.075555
2.660e-03
9.258e-16
5.400e+14
3.873e+12


EXACT BOUNDS FOR LATTICE QCD I = 2 TWO-PION FOUR-POINT CORRELATORS
9
m
RI=2(t)
0.0
0.4
0.8
1.2
1.6
2.0
0.25
0.35
0.45
0.55
0.65
Nτ =6, t=1
Nτ =4, t=1
Nτ =6, t=3
Nτ =4, t=2
SU(2) (1/2)
2/3 (92/151 chiral)
(a) 1D Nf = 2 repulsive ratio RI=2(t)
d
log10 Gain(d, m)
0
1
2
3
4
5
6
0
4
8
12
16
20
24
m = 4
m = 3
m = 2
(b) 4D Combes–Thomas concentration gain
Figure 1. Exact 1D Nf = 2 repulsive two-pion scattering and 4D Combes–Thomas
concentration gain. (a) Repulsive ratio RI=2(t) = ⟨CI=2
ππ (t)⟩/⟨eD(t)⟩in 1D SU(3)
Nf = 2 QCD (strictly below 2/3, meeting
92
151 at m →0+ for odd t) contrasted
with exact SU(2) pseudoreality saturation RI=2 ≡1/2 (dashed). (b) Exponential
4D variance/Herbst tightening factor log10 Gain(d, m) = 6 log10(mΦ(d, m))−1 vs.
temporal distance d for m ∈{2, 3, 4} (clipped at 1024 for m = 4, d = 6, exact
1025.35; dots mark Table 3 benchmarks).
6. Limitations and Scope
We state the exact boundaries of our theorems candidly:
(i) Scattering phase shifts vs. finite-volume correlator bounds: Theorem 2.2 establishes all-
coupling configuration-wise Direct–Crossed positivity, the same-site 1/N quark-exchange
floor, and the mass floor MI=2
ππ
≥4 arcsinh(m) (which vanishes as m →0+); it does not
extract the continuum Lüscher s-wave scattering length aI=2
0
or prove ∆Eππ > 0 in 4D
weak-coupling QCD.
(ii) 1D gauge reduction vs. 4D dynamics: Theorem 3.1 solves 1D Nf = 2 staggered QCD
without spatial plaquettes, serving as an exact analytically tractable benchmark for SU(2)
pseudoreality saturation vs. SU(3) finite-volume repulsive suppression.
(iii) Strong-coupling heavy-quark LSI window: Theorem 4.1 requires κQCD > 0 (hence γ =
β/N2 < 1/48 and heavy quarks m > 0 when Nf ≥1), outside the weak-coupling 4D
continuum scaling regime.
(iv) Scope of Lean 4 verification: The standalone file PionScatteringCerts.lean formally
verifies the 24 discrete scaled benchmark rows, RI=2 bounds, SU(2) pseudoreality, exact
chiral rational algebra, and rational κQCD / Herbst cross-checks in Tables 1–3, whereas the
analytic proofs of Theorems 2.2–4.1 are established mathematically in Sections 2–4.
Within these rigorous boundaries, Theorems 2.2–4.1 deliver all-coupling Direct–Crossed Wick
positivity and 1/N repulsion ceilings, exact finite closed forms for 1D SU(2) and SU(3) Nf = 2
two-pion scattering, and exponentially distance-decaying 4D Bakry–Émery concentration for four-
point scattering estimators.
Appendix A. Explicit Crossed-Diagram Harmonic Polynomials H0, . . . , H7
Extracting Hk(c, pt, st) := 1
2[zk
1z0
2] Pcr(z1, z2)+ 1
2(1−δk,0)[z−k
1 z0
2] Pcr(z1, z2) directly from the finite
Laurent polynomial Pcr(z1, z2) = |∆(z1, z2, z3)|2(pt−st cos θ1)2(c+cos θ2)2(c+cos θ3)2 (z3 = z−1
1 z−1
2 )


10
LLUÍS ERIKSSON
yields the exact rational polynomials entering (15):
H0 =
3c4 + c2 −c + 11
16

p2
t +
4c3 −5c2 + c + 3
8

ptst
+
 3
2c4 −c3 + 7
8c2 −3
4c + 3
8

s2
t,
H1 =
−4c3 + 5c2 −c −3
8

p2
t +
−6c4 + 4c3 −7
2c2 + 3c −3
2

ptst
+
 1
2c4 −3c3 + 15
4 c2 −c −5
32

s2
t,
H2 =
−4c3 + 3
2c2 −c + 1
8

p2
t +
−2c4 + 4c3 −5c2 + 2c −1
8

ptst
+
 3
2c4 −2c3 + 13
8 c2 −c + 11
32

s2
t,
H3 =
2c4 −c + 1
2

p2
t +
4c3 −3c2 + c + 1
8

ptst
+
c4 −c3 + 5
4c2 −3
4c + 3
16

s2
t,
H4 =
 3
2c2 −1
4

p2
t +
−2c4 + c −5
8

ptst +
−c3 + 9
8c2 −1
4c −3
32

s2
t,
H5 = 1
8 p2
t +
−3
2c2 + 1
4

ptst +
 1
2c4 −1
4c + 3
16

s2
t,
H6 = −1
8 ptst +
 3
8c2 −1
16

s2
t,
H7 =
1
32 s2
t.
References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de Probabilités XIX, Lecture Notes
in Math., 1123:177–206, 1985.
[2] Neven Bilić and Krešimir Demeterfi. One-dimensional QCD with finite chemical potential. Phys. Lett. B,
212(1):83–87, 1988.
[3] Jean-Michel Combes and Lawrence Thomas. Asymptotic behaviour of eigenfunctions for multiparticle Schrödinger
operators. Commun. Math. Phys., 34:251–270, 1973.
[4] Michel Ledoux. The Concentration of Measure Phenomenon, volume 89 of Mathematical Surveys and Monographs.
American Mathematical Society, Providence, RI, 2001.
[5] Martin Lüscher. Two-particle states on a torus and their relation to the scattering matrix. Nucl. Phys. B,
354(3):531–578, 1991.
[6] Stephen R. Sharpe, Rajan Gupta, and Gregory W. Kilcup. Lattice calculation of I = 2 pion scattering length.
Nucl. Phys. B, 383(1–2):309–354, 1992.
[7] Don Weingarten. Mass inequalities for QCD. Phys. Rev. Lett., 51(20):1830–1833, 1983.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-6PJB7KCG9N82D9MP/
