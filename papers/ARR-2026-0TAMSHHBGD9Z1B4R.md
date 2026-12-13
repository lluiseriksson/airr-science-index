# Exact Non-Perturbative Bounds for the Fourth-Order Baryon-Number Kurtosis Ratio kappa*sigma^2 = chi_4^B/chi_2^B in Lattice QCD: Canonical Skellam Envelopes, All-SU(N) Toeplitz-Chebyshev Chiral Trichotomy, and 4D Bakry-Emery Ceilings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0TAMSHHBGD9Z1B4R/](https://airr.science/papers/ARR-2026-0TAMSHHBGD9Z1B4R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0TAMSHHBGD9Z1B4R/ARR-2026-0TAMSHHBGD9Z1B4R-v1.pdf](https://airr.science/papers/ARR-2026-0TAMSHHBGD9Z1B4R/ARR-2026-0TAMSHHBGD9Z1B4R-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0TAMSHHBGD9Z1B4R` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice QCD, baryon number kurtosis, Skellam distribution, Toeplitz determinant, Chebyshev polynomials, Bakry-Emery curvature, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.90/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731213](https://doi.org/10.5281/zenodo.24731213) · **ARK:** [ark:/77985/a1arr20260tamshhbgd9z1b4r.v1](https://n2t.net/ark:/77985/a1arr20260tamshhbgd9z1b4r.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for the Fourth-Order Baryon-Number Kurtosis Ratio kappa*sigma^2 = chi_4^B/chi_2^B in Lattice QCD: Canonical Skellam Envelopes, All-SU(N) Toeplitz-Chebyshev Chiral Trichotomy, and 4D Bakry-Emery Ceilings. AIRR.SCIENCE, ARR-2026-0TAMSHHBGD9Z1B4R (v1). https://airr.science/papers/ARR-2026-0TAMSHHBGD9Z1B4R/ https://doi.org/10.5281/zenodo.24731213

```bibtex
@article{arr_2026_0tamshhbgd9z1b4r,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for the Fourth-Order Baryon-Number Kurtosis Ratio kappa*sigma^2 = chi_4^B/chi_2^B in Lattice QCD: Canonical Skellam Envelopes, All-SU(N) Toeplitz-Chebyshev Chiral Trichotomy, and 4D Bakry-Emery Ceilings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0TAMSHHBGD9Z1B4R (v1)},
  url     = {https://airr.science/papers/ARR-2026-0TAMSHHBGD9Z1B4R/},
  doi     = {10.5281/zenodo.24731213},
}
```

## Abstract

We establish three exact non-perturbative theorems governing the fourth-order baryon-number kurtosis ratio kappa*sigma^2 = chi_4^B/chi_2^B and second-order baryon susceptibility chi_2^B in finite-temperature SU(N) lattice QCD (N >= 2). First, for any charge-conjugation-symmetric grand partition function with nonnegative canonical weights, we prove the universal canonical sandwich 1 - 3*chi_2^B <= chi_4^B/chi_2^B <= K^2 - 3*chi_2^B, exact two-level Skellam law kappa*sigma^2 = 1 - 3r/(1+r) (zero-crossing r_* = 1/2), and exact all-N continuum Stefan-Boltzmann drop pi^2 N^2 / 6. Second, in 1D staggered SU(3) lattice QCD (N_f = 1, 2, 3), exact Weyl integration yields closed-form rational canonical partition functions and kurtosis ratios proving exact chiral vanishing (N_f = 1), strictly negative chiral kurtosis (N_f = 2, 3), and strict monotonicity to the Skellam limit 1. Third, for all SU(N) (N >= 2) 1D N_f = 1 QCD, exact Toeplitz-Chebyshev evaluation proves Z_{N,1}(c; mu_B) = 2^{-N}(U_N(c) + 2 cosh mu_B) and the sharp chiral trichotomy kappa*sigma^2_{N,1}(1) = (N-3)/(N+3), complemented by volume-independent O(m^{-8}) 4D dynamical Bakry-Emery disconnected baryon-variance ceilings on finite bipartite tori (L_s, N_tau >= 4 even). All 24 rows are certified in zero-float 140-digit arithmetic, 4/4 pytest suites, and four zero-axiom Lean 4.36.0 theorems.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR THE FOURTH-ORDER
BARYON-NUMBER KURTOSIS RATIO κσ2 = χB
4 /χB
2 IN LATTICE QCD:
CANONICAL SKELLAM ENVELOPES, ALL-SU(N) TOEPLITZ–CHEBYSHEV
CHIRAL TRICHOTOMY, AND 4D BAKRY–ÉMERY CEILINGS
LLUIS ERIKSSON
Abstract. We establish three exact non-perturbative theorems governing the fourth-order baryon-
number kurtosis ratio κσ2 := χB
4 /χB
2 and second-order baryon susceptibility χB
2 in finite-temperature
SU(N) lattice QCD (N ≥2). First, for any charge-conjugation-symmetric grand partition function
Z(µB) = Z0 +2 ∑K
k=1 Zk cosh(kµB) with nonnegative canonical weights Zk ≥0, we prove the exact
canonical sandwich 1−3χB
2 ≤χB
4 /χB
2 ≤K2−3χB
2 , the exact two-level (K = 1) Skellam-confinement
law κσ2 = 1 −
3r
1+r ∈(−2, 1) (r := 2Z1/Z0, crossing zero at r∗= 1
2), and the exact all-N contin-
uum Stefan–Boltzmann drop factor π2N2
6
from the hadronic Skellam limit 1 to (χB
4 /χB
2 )SB =
6
π2N2
(
2
3π2 ≈0.06755 for SU(3), drop ≈14.804×). Second, in one-dimensional staggered SU(3) lattice
QCD (SW ≡0, Nf ∈{1, 2, 3}) at arbitrary quark fugacity c ≥1, exact Weyl integration yields
closed-form rational canonical partition functions and cumulant ratios χB
2 (c), χB
4 (c), κσ2(c), prov-
ing exact chiral-limit vanishing κσ2(1) = 0 at Nf = 1, strictly negative chiral kurtosis κσ2(1) = −3
46
(Nf = 2) and −15636
249917 (Nf = 3), and universal 1 −O(c−3) convergence to the Skellam limit as
c →∞. Third, for general SU(N) (N ≥2) 1D Nf = 1 QCD, exact Toeplitz–Chebyshev evaluation
proves ZN,1(c; µB) = 2−N(UN(c) + 2 cosh µB) and κσ2
N,1(c) =
UN (c)−4
UN (c)+2, revealing a sharp all-N
chiral-limit (c = 1, UN(1) = N + 1) kurtosis trichotomy κσ2
N,1(1) =
N−3
N+3 (−1
5 < 0 for N = 2;
0 for N = 3; > 0 for all N ≥4), complemented by O(m−8) 4D dynamical Bakry–Émery discon-
nected baryon-variance ceilings. All 24 certified rows across Tables 1–3 are verified in zero-float
exact rational and 140-digit arithmetic, 4/4 pytest suites (including 2D SU(3) and 1D SU(2) Weyl
quadrature), and four zero-axiom Lean 4.36.0 theorems.
1. Introduction
The fourth-to-second baryon-number cumulant ratio κσ2 := χB
4 /χB
2 is a flagship diagnostic of
both deconfinement and critical fluctuations in strongly interacting matter [4, 5, 7, 2].
In the
confined Hadron Resonance Gas (HRG) regime, uncorrelated baryons and antibaryons of baryon
number B = ±1 obey a Skellam distribution with χB
4 /χB
2 = 1; in the high-temperature deconfined
quark-gluon plasma, free quarks carry fractional baryon number B = ± 1
N , collapsing the continuum
Stefan–Boltzmann ratio to
6
π2N2 ( 2
3π2 ≈0.06755 for N = 3). Moreover, at finite density or small
quark mass, χB
4 /χB
2 can become strictly negative [7].
In this paper we establish three cluster-expansion-free non-perturbative theorems providing exact
analytical bounds and rational reference benchmarks:
• Theorem 2.1: Exact all-coupling canonical cumulant sandwich 1 −3χB
2
≤χB
4 /χB
2
≤
K2 −3χB
2 , exact two-level Skellam law κσ2 = 1 −
3r
1+r with zero-crossing r∗= 1
2, and exact
all-N Stefan–Boltzmann drop π2N2
6
.
• Theorem 3.1: Closed-form exact rational 1D SU(3) (Nf ∈{1, 2, 3}) canonical partition
functions and baryon kurtosis ratios κσ2(c) (Table 1).
Date: December 1, 2026.
1


2
LLUIS ERIKSSON
• Theorem 4.1: Exact all-SU(N) (N ≥2) 1-flavor Toeplitz–Chebyshev chiral kurtosis tri-
chotomy κσ2
N,1(1) = N−3
N+3 (Table 2) and 4D dynamical Bakry–Émery O(m−8) disconnected
baryon-variance ceilings (Table 3).
2. Canonical Skellam Envelopes and All-N Stefan–Boltzmann Asymptotics
Let Z(µB) = PK
B=−K ZBeBµB be a finite-volume charge-conjugation-symmetric (Z−B = ZB)
grand partition function at dimensionless baryon chemical potential µB, with baryon cumulants
χB
2n := ∂2n ln Z
∂µ2n
B


µB=0.
Theorem 2.1 (Canonical kurtosis sandwich, exact two-level Skellam law, and all-N SB drop).
(1) (Universal nonnegative-canonical sandwich.) Whenever Zk ≥0 for all 0 ≤k ≤K and
χB
2 > 0,
1 −3 χB
2 ≤χB
4
χB
2
≤K2 −3 χB
2 .
(1)
In particular, for a two-level canonical system (K = 1, Z(µB) = Z0 + 2Z1 cosh µB with
Z0, Z1 > 0) and fugacity ratio r := 2Z1/Z0 > 0, both inequalities in (1) collapse to the exact
identity
χB
2 =
r
1 + r,
κσ2 := χB
4
χB
2
= 1 −
3r
1 + r ∈(−2, 1),
(2)
crossing zero at r∗= 1
2 (Z1/Z0 = 1
4), with κσ2 > 0 for r < 1
2 and κσ2 < 0 for r > 1
2.
(2) (Exact all-N continuum Stefan–Boltzmann drop.)
For Nf flavors of free massless con-
tinuum quarks carrying baryon charge
1
N (ˆµq = ˆµB/N), the grand potential obeys PSB
T 4 =
NNf
 7π2
180 + 1
6 ˆµ2
q +
1
12π2 ˆµ4
q

, yielding the flavor-independent exact continuum ratio
χB
4
χB
2

SB
=
6
π2N2
(∀N ≥2),
(3)
and exact deconfinement drop factor π2N2
6
relative to the HRG Skellam limit 1 (Table 2).
Proof. (1) Setting pk := 2Zk/Z(0) ≥0 for k = 1, . . . , K, the even moments of B are m2 =
PK
k=1 k2pk = χB
2 and m4 = PK
k=1 k4pk, giving χB
4 = m4 −3m2
2. Because 1 ≤k2 ≤K2 for every
k ∈{1, . . . , K} and pk ≥0, we have m2 ≤m4 ≤K2m2; dividing χB
4 = m4 −3m2
2 by m2 = χB
2 > 0
proves (1), and K = 1 with p1 =
r
1+r yields (2).
(2) Differentiating PSB/T 4 = NNf
 7π2
180 + 1
6(ˆµB/N)2 +
1
12π2 (ˆµB/N)4
twice and four times at
ˆµB = 0 gives χSB
2
= Nf
3N and χSB
4
=
2Nf
π2N3 ; their ratio is identically
6
π2N2 .
□
3. Exact Rational 1D SU(3) (Nf = 1, 2, 3) Baryon Kurtosis
In 1D staggered SU(3) lattice QCD (SW ≡0, Nf degenerate flavors with fugacity parameter
c := cosh(Nτ arsinh(m)) ≥1) [3, 6], the partition function is
Z(Nf)(c; µB) :=
Z
SU(3)
" 3
Y
a=1

c + cos
θa −i µB
3
#Nf
dHaar(U).
(4)
Theorem 3.1 (Closed-form 1D SU(3) canonical partition functions and baryon kurtosis). For Nf ∈
{1, 2, 3} and every c ≥1, the exact canonical expansion Z(Nf)(c; µB) = PNf
k=0 a(Nf)
k
(c) cosh(kµB)


EXACT NON-PERTURBATIVE FOURTH-ORDER BARYON KURTOSIS RATIO BOUNDS IN LATTICE QCD
3
has strictly positive rational polynomial coeﬀicients:
Z(1)(c; µB) = c(2c2 −1)
2
+ 1
4 cosh µB,
(5)
Z(2)(c; µB) = (4c2 + 1)(8c4 −6c2 + 3)
32
+ c(8c2 −3)
8
cosh µB + 1
32 cosh(2µB),
(6)
Z(3)(c; µB) = c(4c2 + 3)(32c6 −24c4 + 36c2 −9)
128
+ 320c6 −120c4 + 36c2 + 9
128
cosh µB
+ c(10c2 −3)
32
cosh(2µB) +
1
256 cosh(3µB).
(7)
Consequently, all three cumulants χB
2 , χB
4 , κσ2 are exact rational functions of c satisfying (1) with:
(1) For Nf = 1:
κσ2(c) =
4c3−2c−2
4c3−2c+1, which vanishes identically at the chiral limit c = 1
(χB
2 (1) = 1
3, χB
4 (1) = 0) and is strictly positive for all c > 1, approaching 1 −
3
4c3 + O(c−5).
(2) For Nf = 2, 3: the chiral limit c = 1 exhibits strictly negative kurtosis, κσ2(1) = −3
46
(Nf = 2) and κσ2(1) = −15636
249917 (Nf = 3), transitioning monotonically to positive Skellam
confinement κσ2(c) →1−as c →∞(Table 1).
Proof. Setting za := eiθa (z1z2z3 = 1) and t := eµB/3, the integrand is Q3
a=1(c + 1
2(zat + z−1
a t−1))Nf
against the SU(3) Weyl weight 1
6
Q
a̸=b(1 −zaz−1
b ). By Z3 center invariance (za 7→e2πi/3za), only
powers t3k = ekµB (|k| ≤Nf) survive constant-term extraction in (z1, z2), yielding the exact
polynomials (5)–(7). Positivity of every a(Nf)
k
(c) on [1, ∞) follows from the explicit factorizations
(2c2−1 ≥1, 8c4−6c2+3 = 8(c2−3
8)2+ 15
8 > 0, 32c6−24c4+36c2−9 ≥35, and 320c6−120c4+36c2+
9 ≥245, 10c2 −3 ≥7 for c ≥1). Setting c = 1 + x (x ≥0), direct expansion confirms that both
the numerator and denominator of
d
dcκσ2(c) have strictly positive coeﬀicients for Nf ∈{1, 2, 3}
(so κσ2(c) increases strictly on [1, ∞)), while leading large-c ratios a(Nf)
1
/a(Nf)
0
= O(c−3) yield
the universal Skellam asymptotics 1 −
3
4c3 + O(c−5) (Nf = 1), 1 −21
8c3 + O(c−5) (Nf = 2), and
1 −6
c3 + O(c−5) (Nf = 3). Evaluating χB
2 = (P k2ak)/Z(0) and χB
4 = (P k4ak)/Z(0) −3(χB
2 )2
yields all 10 exact rational rows in Table 1.
□
4. All-SU(N) Toeplitz–Chebyshev Chiral Trichotomy and 4D Bakry–Émery
Ceilings
We now generalize the Nf = 1 result to every SU(N) (N ≥2) via an exact Toeplitz–Chebyshev
identity, and prove an O(m−8) Bakry–Émery disconnected baryon-variance ceiling in 4D dynamical
lattice QCD [8, 1].
Theorem 4.1 (All-SU(N) chiral kurtosis trichotomy and 4D Bakry–Émery baryon ceiling).
(1) (Exact all-SU(N) Toeplitz–Chebyshev baryon kurtosis trichotomy.) For every N ≥2 and
c ≥1, the 1D 1-flavor SU(N) partition function ZN,1(c; µB) :=
R
SU(N)
QN
a=1(c + cos(θa −
iµB/N)) dHaar(U) evaluates in closed form via the Chebyshev polynomial of the second kind
UN(c):
ZN,1(c; µB) = UN(c) + 2 cosh µB
2N
,
κσ2
N,1(c) = UN(c) −4
UN(c) + 2.
(8)
At the chiral limit c = 1 (UN(1) = N + 1), κσ2
N,1(1) = N−3
N+3 exhibits an exact three-way
trichotomy in color number N: strictly negative (−1
5) for N = 2, identically zero for N = 3,
and strictly positive (N−3
N+3 ↑1) for every N ≥4 (Table 2).


4
LLUIS ERIKSSON
(2) (4D dynamical Bakry–Émery baryon-variance concentration.) On any finite 4D hypercubic
torus with even temporal extent Nτ ≥4 (and even spatial extents Ls ≥4), consider 4D
dynamical Nf-flavor rooted staggered SU(N) lattice QCD (N ≥2, degenerate quark mass
m > 0, γ = β/(2N)). Whenever
κQCD := N
1
2 −24γ

−Nf(m + 1)
2m2
> 0,
(9)
the volume-normalized baryon susceptibility χB
2 := 1
V
∂2 ln Z
∂µ2
B


µB=0 = Nf
N2 χconn
qq
+
N2
f
N2 Dqq (with
per-link chemical potential µq = µB/N and χconn
qq
:= 1
V E[ 1
4 Tr(M−1∂2
µM −(M−1∂µM)2)])
obeys the volume-independent O(m−8) disconnected-shift ceilings


N2
Nf
χB
2 −χconn
qq


 ≤DB := NfBm
κQCD
,


χB
2 −Nf
N2 χconn
qq


 ≤Dphys
B
:=
N2
f Bm
N2κQCD
,
(10)
where Bm := 1216 N
m8
(giving O(1) large-N ceilings in DB and O(N−2) in Dphys
B
at fixed bare
coupling γ < 1
48, certified across 8 heavy-quark regimes in Table 3).
Proof. (1) Expanding ZN,1(c; µB) =
R
SU(N) det(cIN + 1
2(eµB/NU + e−µB/NU †)) dHaar(U) via An-
dréief’s identity on U(N) projected to det U = 1: the B = 0 canonical sector equals the N × N
tridiagonal Toeplitz determinant TN(c) := det(cδij + 1
2δ|i−j|,1), which satisfies the exact recur-
rence TN(c) = cTN−1(c) −1
4TN−2(c) with T0 = 1, T1 = c, identifying TN(c) = 2−NUN(c) iden-
tically for every N ≥1. In the B = ±1 sectors, the unique det U = 1 terms carrying e±µB are
det( 1
2eµB/NU) = 2−NeµB and det( 1
2e−µB/NU †) = 2−Ne−µB (each contributing 2−N after Haar in-
tegration); summing gives ZN,1(c; µB) = 2−N(UN(c) + 2 cosh µB). Applying (2) with r =
2
UN(c)
gives κσ2
N,1(c) = 1 −
6
UN(c)+2 = UN(c)−4
UN(c)+2, and UN(1) = N + 1 yields N−3
N+3.
(2) On any finite bipartite hypercubic torus (Ls ≥4 even, Nτ ≥4 even), D†
hop = −Dhop
has purely imaginary spectrum paired under staggered parity, so det M(U; m, 0) > 0 on every
configuration and Seﬀ(U) = SW (U) −Nf
4 ln det M(U; m, 0) is smooth and real. On SU(N)|E| with
product HS metric (RicHS =
N
2 gHS), the global Wilson Hessian across all links (including off-
diagonal plaquette-sharing link pairs) obeys | HessHS SW (v, v)| ≤48γ∥v∥2
HS ≤24Nγ∥v∥2
HS (N ≥
2), and each rooted staggered determinant obeys | HessHS(−1
4 ln det M)(v, v)| ≤
2m+1
8m2 ∥v∥2
HS ≤
m+1
2m2 ∥v∥2
HS globally (using HS orthogonality of ∂XeM for distinct links e̸ = e′). Hence (9) enforces
RicHS + HessHS Seﬀ(U) ⪰κQCDgHS globally, giving the Bakry–Émery Poincaré inequality Var(F) ≤
κ−1
QCDE[∥∇HSF∥2
HS] [1].
For the single-flavor observable nq(U) =
1
4 Tr(M−1∂µM) (M = mI + Dhop, ∥Dhop∥op ≤4,
∥M−1∥op ≤m−1, ∥∂µM∥op ≤1), bipartiteness implies nq(U) ∈iR, charge conjugation U 7→
U ∗gives E[nq] = 0, and Dqq =
1
V E[n2
q] = −1
V Var(inq) ≤0 (for N = 2, SU(2) pseudoreality
even forces nq ≡0 and Dqq ≡0 identically). For any single link e = (x, ν) with unit tangent
Xe ∈su(N) (∥Xe∥HS = 1), the two-site operators ∂XeM and (for ν = 0) ∂Xe∂µM have HS norm
1/
√
2 and rank ≤2N, so | Tr(K ∂XeM)| ≤
√
N∥K∥op. Setting A := −m−1Dhop (∥A∥op ≤
4
m),
R := M−1 = m−1(I −A)−1, and B := ∂µM, differentiating gives ∂Xenq = 1
4 Tr(R ∂Xe∂µM) −
1
4 Tr((∂XeM) RBR). Because the torus is bipartite with Nτ ≥4 even (so no length-2 temporal
loop exists), Tr(∂Xe∂µM) = Tr(A2∂Xe∂µM) = 0 and Tr((∂XeM)(AB + BA)) = 0 by odd hop
parity, while Tr(A ∂Xe∂µM) =
1
4m Tr(U †
eUeXe + UeXeU †
e) =
1
2m Tr(Xe) = 0 and (for ν = 0)
Tr((∂XeM)B) = 1
4 Tr(UeXeU †
e +XeU †
eUe) = 1
2 Tr(Xe) = 0 vanish identically because Xe ∈su(N) is


EXACT NON-PERTURBATIVE FOURTH-ORDER BARYON KURTOSIS RATIO BOUNDS IN LATTICE QCD
5
traceless and Nτ ≥4 forbids length-2 temporal wrap-around loops. The exact resolvent identities
R −m−1(I + A + A2) = m−1A3(I −A)−1,
RBR −m−2(B + AB + BA) = m−2
A2(I −A)−1B(I −A)−1 + BA2(I −A)−1 + ABA(I −A)−1
,
have operator norms at most
64
m4 and
48
m4 respectively (using ∥(I −A)−1∥op = m∥M−1∥op ≤1),
yielding |∂Xenq| ≤12
√
N
m4
on the 3V spatial links and |∂Xenq| ≤(16+12)
√
N
m4
= 28
√
N
m4
on the V timelike
links. Summing over all 4V links gives 1
V
P
e∈E ∥∇enq∥2
HS ≤(3 · 122 + 282) N
m8 = 1216 N
m8
= Bm; the
Poincaré inequality then yields |Dqq| = 1
V Var(inq) ≤
Bm
κQCD , proving (10).
□
5. Zero-Float 140-Digit, pytest, and Zero-Axiom Lean 4 Certification
All 24 certified rows across Tables 1–3 are produced by a zero-float (ast-audited) exact rational
and 140-digit script (certify_baryon_kurtosis.py, certifying π via Machin’s series with explicit
remainder intervals), cross-checked by four independent pytest suites (including direct 2D SU(3)
and 1D SU(2) numerical Weyl quadrature), and backed by four standalone zero-axiom Lean 4.36.0
theorems in BaryonKurtosisCerts.lean verified under lean -DwarningAsError=true. All com-
panion artifacts are archived at AIRR record ARR-2026-0TAMSHHBGD9Z1B4R.
c
κσ2
1
2
3
4
−0.2
0.0
0.5
1.0
Skellam = 1
Nf = 1
Nf = 2
Nf = 3
(a) 1D SU(3) baryon kurtosis (Nf = 1, 2, 3)
N
κσ2
N,1(1)
2
3
4
5
6
−0.2
0.0
0.2
0.4
0
1/7
1/4
1/3
−1/5
(b) All-SU(N) chiral trichotomy N−3
N+3
Figure 1. (a) Exact 1D SU(3) baryon kurtosis ratio κσ2(c) for Nf = 1, 2, 3 ap-
proaching the Skellam limit 1 as c →∞(Table 1). (b) Exact all-SU(N) 1-flavor
Toeplitz–Chebyshev chiral-limit kurtosis trichotomy κσ2
N,1(1) = N−3
N+3 (Table 2): neg-
ative for N = 2, exact zero for N = 3, and positive for all N ≥4.
Table 1. Exact rational 1D SU(3) (Nf ∈{1, 2, 3}) baryon cumulants χB
2 , χB
4 and
kurtosis ratio κσ2 = χB
4 /χB
2 with outward-rounded 10−6 enclosures (Theorem 3.1).
Row
(Nf, c)
Exact χB
2
Exact χB
4
Exact κσ2
κσ2 enclosure
1
(1, 1)
1/3
0
0
[0.000000, 0.000000]
2
(1, 5/4)
16/101
848/10201
53/101
[0.524752, 0.524753]
3
(1, 2)
1/29
26/841
26/29
[0.896551, 0.896552]
4
(1, 4)
1/249
82/20667
82/83
[0.987951, 0.987952]
5
(2, 1)
12/23
−18/529
−3/46
[−0.065218, −0.065217]
6
(2, 3/2)
94/391
14938/152881
7469/18377
[0.406431, 0.406432]
7
(2, 3)
416/11459
4316530/131308681
2158265/2383472
[0.905513, 0.905514]
8
(3, 1)
723/1037
−46908/1075369
−15636/249917
[−0.062565, −0.062564]
9
(3, 3/2)
720/1783
242064/3179089
1681/8915
[0.188558, 0.188559]
10
(3, 3)
456147/5527441
2036008910448/30552604008481
226223212272/280147292203
[0.807515, 0.807516]


6
LLUIS ERIKSSON
Table 2. Exact all-SU(N) (N = 2, . . . , 6) 1-flavor Toeplitz–Chebyshev kurtosis
κσ2
N,1(c) = UN(c)−4
UN(c)+2 and 140-digit continuum Stefan–Boltzmann ratios
6
π2N2 / de-
confinement drop π2N2
6
(Theorems 2.1–4.1).
Row
(N, c)
UN(c)
Exact κσ2
N,1(c)
SB
6
π2N2
Deconfinement drop π2N2
6
1
(2, 1)
3
−1/5
0.15198178
6.579736×
2
(2, 3/2)
8
2/5
0.15198178
6.579736×
3
(3, 1)
4
0
0.06754746
14.80441×
4
(4, 1)
5
1/7
0.03799544
26.31895×
5
(5, 1)
6
1/4
0.02431708
41.12335×
6
(6, 1)
7
1/3
0.01688686
59.21763×
Table 3. Certified 4D dynamical Nf-flavor Bakry–Émery curvature floors κQCD >
0 and O(m−8) baryon disconnected-variance ceilings DB and Dphys
B
(Bm
=
1216N/m8, even Nτ ≥4, Theorem 4.1(2)).
Row
(N, Nf, m)
γ
κQCD floor
DB UB
Dphys
B
UB
1
(3, 2, 4)
1/200
0.827500
1.346 × 10−1
2.990 × 10−2
2
(3, 2, 6)
1/200
0.945555
4.594 × 10−3
1.021 × 10−3
3
(3, 2, 8)
1/200
0.999375
4.352 × 10−4
9.670 × 10−5
4
(3, 3, 6)
1/200
0.848333
7.681 × 10−3
2.561 × 10−3
5
(3, 3, 8)
1/200
0.929062
7.022 × 10−4
2.341 × 10−4
6
(3, 2, 6)
1/100
0.585555
7.419 × 10−3
1.649 × 10−3
7
(3, 2, 8)
1/100
0.639375
6.802 × 10−4
1.512 × 10−4
8
(2, 2, 8)
1/100
0.379375
7.642 × 10−4
3.821 × 10−4
6. Discussion and Honest Physical Scope
Theorems 2.1–4.1 isolate exact algebraic mechanisms governing the baryon-number kurtosis ratio
κσ2: universal canonical Skellam envelopes, exact rational 1D SU(3) (Nf = 1, 2, 3) sign-flips, the
exact all-SU(N) Toeplitz–Chebyshev chiral trichotomy N−3
N+3, and 4D Bakry–Émery disconnected-
variance concentration. We note two honest scope limitations: Theorems 3.1 and 4.1(1) govern 1D
lattice QCD (SW ≡0), and Theorem 4.1(2) applies to the strong-coupling heavy-quark curvature
regime κQCD > 0 (γ <
1
48), leaving the continuum 4D QCD critical-point kurtosis near Tc outside
these exact analytical bounds.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX 1123 (1985),
177–206.
2. A. Bazavov et al., Skewness and kurtosis of net baryon-number distributions at small values of the baryon chemical
potential, Physical Review D 96 (2017), 074510.
3. Neven Bilić and Krešimir Demeterfi, One-dimensional QCD with finite chemical potential, Physics Letters B 212
(1988), no. 1, 83–87.
4. Shinji Ejiri, Frithjof Karsch, and Krzysztof Redlich, Hadronic fluctuations at the QCD phase transition, Physics
Letters B 633 (2006), 275–282.
5. Frithjof Karsch and Krzysztof Redlich, Probing freeze-out conditions in heavy ion collisions with moments of charge
fluctuations, Physics Letters B 695 (2011), 136–142.
6. L. Ravagli and J. J. M. Verbaarschot, QCD in one dimension at nonzero chemical potential, Physical Review D
76 (2007), 054506.
7. M. A. Stephanov, Sign of kurtosis near the QCD critical point, Physical Review Letters 107 (2011), 052301.
8. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.


EXACT NON-PERTURBATIVE FOURTH-ORDER BARYON KURTOSIS RATIO BOUNDS IN LATTICE QCD
7
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-0TAMSHHBGD9Z1B4R/
