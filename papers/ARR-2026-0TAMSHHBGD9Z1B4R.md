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

AIRR.SCIENCE · ARR-2026-0TAMSHHBGD9Z1B4R v1 [Mathematical physics] 13 Dec 2026

EXACT NON-PERTURBATIVE BOUNDS FOR THE FOURTH-ORDER
B
BARYON-NUMBER KURTOSIS RATIO κσ 2 = χB
4 /χ2 IN LATTICE QCD:
CANONICAL SKELLAM ENVELOPES, ALL-SU(N ) TOEPLITZ–CHEBYSHEV
CHIRAL TRICHOTOMY, AND 4D BAKRY–ÉMERY CEILINGS
LLUIS ERIKSSON
Abstract. We establish three exact non-perturbative theorems governing the fourth-order baryonB
B
number kurtosis ratio κσ 2 := χB
4 /χ2 and second-order baryon susceptibility χ2 in finite-temperature
SU(N ) lattice QCD (N ≥ 2). First, for any charge-conjugation-symmetric grand partition function
∑
Z(µB ) = Z0 + 2 K
k=1 Zk cosh(kµB ) with nonnegative canonical weights Zk ≥ 0, we prove the exact
B
B
2
B
canonical sandwich 1−3χB
2 ≤ χ4 /χ2 ≤ K −3χ2 , the exact two-level (K = 1) Skellam-confinement
2
3r
law κσ = 1 − 1+r ∈ (−2, 1) (r := 2Z1 /Z0 , crossing zero at r∗ = 21 ), and the exact all-N contin2

2

B
6
uum Stefan–Boltzmann drop factor π 6N from the hadronic Skellam limit 1 to (χB
4 /χ2 )SB = π 2 N 2
( 3π2 2 ≈ 0.06755 for SU(3), drop ≈ 14.804×). Second, in one-dimensional staggered SU(3) lattice
QCD (SW ≡ 0, Nf ∈ {1, 2, 3}) at arbitrary quark fugacity c ≥ 1, exact Weyl integration yields
B
2
closed-form rational canonical partition functions and cumulant ratios χB
2 (c), χ4 (c), κσ (c), prov2
2
3
ing exact chiral-limit vanishing κσ (1) = 0 at Nf = 1, strictly negative chiral kurtosis κσ (1) = − 46
−3
15636
(Nf = 2) and − 249917 (Nf = 3), and universal 1 − O(c ) convergence to the Skellam limit as
c → ∞. Third, for general SU(N ) (N ≥ 2) 1D Nf = 1 QCD, exact Toeplitz–Chebyshev evaluation
2
N (c)−4
proves ZN,1 (c; µB ) = 2−N (UN (c) + 2 cosh µB ) and κσN,1
(c) = U
, revealing a sharp all-N
UN (c)+2
2
N −3
chiral-limit (c = 1, UN (1) = N + 1) kurtosis trichotomy κσN,1 (1) = N +3 (− 15 < 0 for N = 2;
0 for N = 3; > 0 for all N ≥ 4), complemented by O(m−8 ) 4D dynamical Bakry–Émery disconnected baryon-variance ceilings. All 24 certified rows across Tables 1–3 are verified in zero-float
exact rational and 140-digit arithmetic, 4/4 pytest suites (including 2D SU(3) and 1D SU(2) Weyl
quadrature), and four zero-axiom Lean 4.36.0 theorems.

1. Introduction
B
The fourth-to-second baryon-number cumulant ratio κσ 2 := χB
4 /χ2 is a flagship diagnostic of
both deconfinement and critical fluctuations in strongly interacting matter [4, 5, 7, 2]. In the
confined Hadron Resonance Gas (HRG) regime, uncorrelated baryons and antibaryons of baryon
B
number B = ±1 obey a Skellam distribution with χB
4 /χ2 = 1; in the high-temperature deconfined
quark-gluon plasma, free quarks carry fractional baryon number B = ± N1 , collapsing the continuum
Stefan–Boltzmann ratio to π26N 2 ( 3π2 2 ≈ 0.06755 for N = 3). Moreover, at finite density or small
B
quark mass, χB
4 /χ2 can become strictly negative [7].
In this paper we establish three cluster-expansion-free non-perturbative theorems providing exact
analytical bounds and rational reference benchmarks:
B
B
• Theorem 2.1: Exact all-coupling canonical cumulant sandwich 1 − 3χB
2 ≤ χ4 /χ2 ≤
1
3r
2
B
2
K − 3χ2 , exact two-level Skellam law κσ = 1 − 1+r with zero-crossing r∗ = 2 , and exact
2

2

all-N Stefan–Boltzmann drop π 6N .
• Theorem 3.1: Closed-form exact rational 1D SU(3) (Nf ∈ {1, 2, 3}) canonical partition
functions and baryon kurtosis ratios κσ 2 (c) (Table 1).
Date: December 1, 2026.
1


2

LLUIS ERIKSSON

• Theorem 4.1: Exact all-SU(N ) (N ≥ 2) 1-flavor Toeplitz–Chebyshev chiral kurtosis tri2 (1) = N −3 (Table 2) and 4D dynamical Bakry–Émery O(m−8 ) disconnected
chotomy κσN,1
N +3
baryon-variance ceilings (Table 3).
2. Canonical Skellam Envelopes and All-N Stefan–Boltzmann Asymptotics
P
BµB be a finite-volume charge-conjugation-symmetric (Z
Let Z(µB ) = K
−B = ZB )
B=−K ZB e
grand partition function at dimensionless baryon chemical potential µB , with baryon cumulants
∂ 2n ln Z
χB
2n := ∂µ2n µ =0 .
B

B

Theorem 2.1 (Canonical kurtosis sandwich, exact two-level Skellam law, and all-N SB drop).
(1) (Universal nonnegative-canonical sandwich.) Whenever Zk ≥ 0 for all 0 ≤ k ≤ K and
χB
2 > 0,
1 − 3 χB
2 ≤

χB
4
≤ K 2 − 3 χB
2.
B
χ2

(1)

In particular, for a two-level canonical system (K = 1, Z(µB ) = Z0 + 2Z1 cosh µB with
Z0 , Z1 > 0) and fugacity ratio r := 2Z1 /Z0 > 0, both inequalities in (1) collapse to the exact
identity
3r
r
χB
χB
,
κσ 2 := 4B = 1 −
∈ (−2, 1),
(2)
2 =
1+r
1
+r
χ2
crossing zero at r∗ = 21 (Z1 /Z0 = 14 ), with κσ 2 > 0 for r < 21 and κσ 2 < 0 for r > 21 .
(2) (Exact all-N continuum Stefan–Boltzmann drop.) For Nf flavors of free massless continuum quarks carrying baryon charge N1 (µ̂q = µ̂B /N ), the grand potential obeys PTSB
4 =

7π 2
1
1 2
4
N Nf 180 + 6 µ̂q + 12π2 µ̂q , yielding the flavor-independent exact continuum ratio
 B
6
χ4
= 2 2
(∀N ≥ 2),
(3)
B
χ2 SB π N
2

2

and exact deconfinement drop factor π 6N relative to the HRG Skellam limit 1 (Table 2).
Proof. (1) Setting pk := 2Zk /Z(0) ≥ 0 for k = 1, . . . , K, the even moments of B are m2 =
PK
PK
2
B
4
B
2
2
2
k=1 k pk = χ2 and m4 =
k=1 k pk , giving χ4 = m4 − 3m2 . Because 1 ≤ k ≤ K for every
2
B
2
k ∈ {1, . . . , K} and pk ≥ 0, we have m2 ≤ m4 ≤ K m2 ; dividing χ4 = m4 − 3m2 by m2 = χB
2 >0
r
yields (2).
proves (1), and K = 1 with p1 = 1+r

2
1
1
2
4 twice and four times at
(2) Differentiating PSB /T 4 = N Nf 7π
180 + 6 (µ̂B /N ) + 12π 2 (µ̂B /N )
N

2N

f
f
6
SB
µ̂B = 0 gives χSB
2 = 3N and χ4 = π 2 N 3 ; their ratio is identically π 2 N 2 .

□

3. Exact Rational 1D SU(3) (Nf = 1, 2, 3) Baryon Kurtosis
In 1D staggered SU(3) lattice QCD (SW ≡ 0, Nf degenerate flavors with fugacity parameter
c := cosh(Nτ arsinh(m)) ≥ 1) [3, 6], the partition function is
" 3
#
Z
 Nf
Y
µB 
(Nf )
Z
(c; µB ) :=
c + cos θa − i 3
dHaar(U ).
(4)
SU(3)

a=1

Theorem 3.1 (Closed-form 1D SU(3) canonical partition functions and baryon kurtosis). For Nf ∈
PNf (Nf )
ak (c) cosh(kµB )
{1, 2, 3} and every c ≥ 1, the exact canonical expansion Z (Nf ) (c; µB ) = k=0


EXACT NON-PERTURBATIVE FOURTH-ORDER BARYON KURTOSIS RATIO BOUNDS IN LATTICE QCD

3

has strictly positive rational polynomial coeﬀicients:
c(2c2 − 1) 1
+ cosh µB ,
2
4
2 + 1)(8c4 − 6c2 + 3)
c(8c2 − 3)
1
(4c
+
cosh µB +
cosh(2µB ),
Z (2) (c; µB ) =
32
8
32
c(4c2 + 3)(32c6 − 24c4 + 36c2 − 9) 320c6 − 120c4 + 36c2 + 9
Z (3) (c; µB ) =
+
cosh µB
128
128
c(10c2 − 3)
1
+
cosh(2µB ) +
cosh(3µB ).
32
256

Z (1) (c; µB ) =

(5)
(6)

(7)

B
2
Consequently, all three cumulants χB
2 , χ4 , κσ are exact rational functions of c satisfying (1) with:
−2c−2
, which vanishes identically at the chiral limit c = 1
(1) For Nf = 1: κσ 2 (c) = 4c
4c3 −2c+1
1
B
B
(χ2 (1) = 3 , χ4 (1) = 0) and is strictly positive for all c > 1, approaching 1 − 4c33 + O(c−5 ).
3
(2) For Nf = 2, 3: the chiral limit c = 1 exhibits strictly negative kurtosis, κσ 2 (1) = − 46
15636
(Nf = 2) and κσ 2 (1) = − 249917
(Nf = 3), transitioning monotonically to positive Skellam
2
−
confinement κσ (c) → 1 as c → ∞ (Table 1).
Q
Proof. Setting za := eiθa (z1 z2 z3 = 1) and t := eµB /3 , the integrand is 3a=1 (c + 21 (za t + za−1 t−1 ))Nf
Q
against the SU(3) Weyl weight 61 a̸=b (1 − za zb−1 ). By Z3 center invariance (za 7→ e2πi/3 za ), only
powers t3k = ekµB (|k| ≤ Nf ) survive constant-term extraction in (z1 , z2 ), yielding the exact
3

(N )

polynomials (5)–(7). Positivity of every ak f (c) on [1, ∞) follows from the explicit factorizations
6
4
2
6
4
2
(2c2 −1 ≥ 1, 8c4 −6c2 +3 = 8(c2 − 38 )2 + 15
8 > 0, 32c −24c +36c −9 ≥ 35, and 320c −120c +36c +
9 ≥ 245, 10c2 − 3 ≥ 7 for c ≥ 1). Setting c = 1 + x (x ≥ 0), direct expansion confirms that both
d
the numerator and denominator of dc
κσ 2 (c) have strictly positive coeﬀicients for Nf ∈ {1, 2, 3}
(N )

(N )

(so κσ 2 (c) increases strictly on [1, ∞)), while leading large-c ratios a1 f /a0 f = O(c−3 ) yield
21
−5 ) (N = 2), and
the universal Skellam asymptotics 1 − 4c33 + O(c−5 ) (Nf = 1), 1 − 8c
f
3 + O(c
P
P 4
6
−5
B
2
B
2
1 − c3 + O(c ) (Nf = 3). Evaluating χ2 = ( k ak )/Z(0) and χ4 = ( k ak )/Z(0) − 3(χB
2)
yields all 10 exact rational rows in Table 1.
□
4. All-SU(N ) Toeplitz–Chebyshev Chiral Trichotomy and 4D Bakry–Émery
Ceilings
We now generalize the Nf = 1 result to every SU(N ) (N ≥ 2) via an exact Toeplitz–Chebyshev
identity, and prove an O(m−8 ) Bakry–Émery disconnected baryon-variance ceiling in 4D dynamical
lattice QCD [8, 1].
Theorem 4.1 (All-SU(N ) chiral kurtosis trichotomy and 4D Bakry–Émery baryon ceiling).
(1) (Exact all-SU(N ) Toeplitz–Chebyshev baryon kurtosis trichotomy.)
R ForQevery N ≥ 2 and
c ≥ 1, the 1D 1-flavor SU(N ) partition function ZN,1 (c; µB ) := SU(N ) N
a=1 (c + cos(θa −
iµB /N )) dHaar(U ) evaluates in closed form via the Chebyshev polynomial of the second kind
UN (c):
ZN,1 (c; µB ) =

UN (c) + 2 cosh µB
,
2N

2
κσN,1
(c) =

UN (c) − 4
.
UN (c) + 2

(8)

2 (1) = N −3 exhibits an exact three-way
At the chiral limit c = 1 (UN (1) = N + 1), κσN,1
N +3
trichotomy in color number N : strictly negative (− 51 ) for N = 2, identically zero for N = 3,
−3
and strictly positive ( N
N +3 ↑ 1) for every N ≥ 4 (Table 2).


4

LLUIS ERIKSSON

(2) (4D dynamical Bakry–Émery baryon-variance concentration.) On any finite 4D hypercubic
torus with even temporal extent Nτ ≥ 4 (and even spatial extents Ls ≥ 4), consider 4D
dynamical Nf -flavor rooted staggered SU(N ) lattice QCD (N ≥ 2, degenerate quark mass
m > 0, γ = β/(2N )). Whenever


Nf (m + 1)
1
κQCD := N
− 24γ −
> 0,
(9)
2
2m2
N

2

N2

1 ∂ ln Z
+ Nf2 Dqq (with
the volume-normalized baryon susceptibility χB
= Nf2 χconn
qq
2 := V ∂µ2
µ =0
B

B

per-link chemical potential µq = µB /N and χconn
:= V1 E[ 14 Tr(M −1 ∂µ2 M − (M −1 ∂µ M )2 )])
qq
obeys the volume-independent O(m−8 ) disconnected-shift ceilings
Nf Bm
N2 B
,
χ2 − χconn
≤ DB :=
qq
Nf
κQCD

χB
2 −

Nf2 Bm
Nf conn
phys
,
χ
≤
D
:=
B
N 2 qq
N 2 κQCD

(10)

phys
N
where Bm := 1216
(giving O(1) large-N ceilings in DB and O(N −2 ) in DB
at fixed bare
m8
1
coupling γ < 48 , certified across 8 heavy-quark regimes in Table 3).

R
Proof. (1) Expanding ZN,1 (c; µB ) = SU(N ) det(cIN + 21 (eµB /N U + e−µB /N U † )) dHaar(U ) via Andréief’s identity on U(N ) projected to det U = 1: the B = 0 canonical sector equals the N × N
tridiagonal Toeplitz determinant TN (c) := det(cδij + 21 δ|i−j|,1 ), which satisfies the exact recurrence TN (c) = cTN −1 (c) − 14 TN −2 (c) with T0 = 1, T1 = c, identifying TN (c) = 2−N UN (c) identically for every N ≥ 1. In the B = ±1 sectors, the unique det U = 1 terms carrying e±µB are
det( 21 eµB /N U ) = 2−N eµB and det( 21 e−µB /N U † ) = 2−N e−µB (each contributing 2−N after Haar integration); summing gives ZN,1 (c; µB ) = 2−N (UN (c) + 2 cosh µB ). Applying (2) with r = UN2(c)

UN (c)−4
6
N −3
2 (c) = 1 −
gives κσN,1
UN (c)+2 = UN (c)+2 , and UN (1) = N + 1 yields N +3 .

†
(2) On any finite bipartite hypercubic torus (Ls ≥ 4 even, Nτ ≥ 4 even), Dhop
= −Dhop
has purely imaginary spectrum paired under staggered parity, so det M (U ; m, 0) > 0 on every
N
configuration and Seﬀ (U ) = SW (U ) − 4f ln det M (U ; m, 0) is smooth and real. On SU(N )|E| with
product HS metric (RicHS = N2 gHS ), the global Wilson Hessian across all links (including offdiagonal plaquette-sharing link pairs) obeys | HessHS SW (v, v)| ≤ 48γkvk2HS ≤ 24N γkvk2HS (N ≥
2), and each rooted staggered determinant obeys | HessHS (− 41 ln det M )(v, v)| ≤ 2m+1
kvk2HS ≤
8m2
m+1
′
2
kvkHS globally (using HS orthogonality of ∂Xe M for distinct links e 6= e ). Hence (9) enforces
2m2
RicHS + HessHS Seﬀ (U )  κQCD gHS globally, giving the Bakry–Émery Poincaré inequality Var(F ) ≤
2
κ−1
QCD E[k∇HS F kHS ] [1].
For the single-flavor observable nq (U ) = 41 Tr(M −1 ∂µ M ) (M = mI + Dhop , kDhop kop ≤ 4,
kM −1 kop ≤ m−1 , k∂µ M kop ≤ 1), bipartiteness implies nq (U ) ∈ iR, charge conjugation U 7→
U ∗ gives E[nq ] = 0, and Dqq = V1 E[n2q ] = − V1 Var(inq ) ≤ 0 (for N = 2, SU(2) pseudoreality
even forces nq ≡ 0 and Dqq ≡ 0 identically). For any single link e = (x, ν) with unit tangent
Xe√∈ su(N ) (kXe kHS = 1), the two-site operators
∂Xe M and (for ν = 0) ∂Xe ∂µ M have HS norm
√
4
1/ 2 and rank ≤ 2N , so | Tr(K ∂Xe M )| ≤ N kKkop . Setting A := −m−1 Dhop (kAkop ≤ m
),
1
−1
−1
−1
R := M
= m (I − A) , and B := ∂µ M , differentiating gives ∂Xe nq = 4 Tr(R ∂Xe ∂µ M ) −
1
M
)
RBR). Because the torus is bipartite with Nτ ≥ 4 even (so no length-2 temporal
Tr((∂
Xe
4
loop exists), Tr(∂Xe ∂µ M ) = Tr(A2 ∂Xe ∂µ M ) = 0 and Tr((∂Xe M )(AB + BA)) = 0 by odd hop
1
1
parity, while Tr(A ∂Xe ∂µ M ) = 4m
Tr(Ue† Ue Xe + Ue Xe Ue† ) = 2m
Tr(Xe ) = 0 and (for ν = 0)
†
†
1
1
Tr((∂Xe M )B) = 4 Tr(Ue Xe Ue + Xe Ue Ue ) = 2 Tr(Xe ) = 0 vanish identically because Xe ∈ su(N ) is


EXACT NON-PERTURBATIVE FOURTH-ORDER BARYON KURTOSIS RATIO BOUNDS IN LATTICE QCD

5

traceless and Nτ ≥ 4 forbids length-2 temporal wrap-around loops. The exact resolvent identities
R − m−1 (I + A + A2 ) = m−1 A3 (I − A)−1 ,


RBR − m−2 (B + AB + BA) = m−2 A2 (I − A)−1 B(I − A)−1 + BA2 (I − A)−1 + ABA(I − A)−1 ,
48
64
−1 k
−1 k
have operator norms at most m
op = mkM
op ≤ 1),
4 and m4 respectively (using k(I − A)
√

√

√

N
yielding |∂Xe nq | ≤ 12m4N on the 3V spatial links and |∂Xe nq | ≤ (16+12)
= 28m4N on the V timelike
m4
P
N
links. Summing over all 4V links gives V1 e∈E k∇e nq k2HS ≤ (3 · 122 + 282 ) mN8 = 1216
= Bm ; the
m8
Bm
1
Poincaré inequality then yields |Dqq | = V Var(inq ) ≤ κQCD , proving (10).
□

5. Zero-Float 140-Digit, pytest, and Zero-Axiom Lean 4 Certification
All 24 certified rows across Tables 1–3 are produced by a zero-float (ast-audited) exact rational
and 140-digit script (certify_baryon_kurtosis.py, certifying π via Machin’s series with explicit
remainder intervals), cross-checked by four independent pytest suites (including direct 2D SU(3)
and 1D SU(2) numerical Weyl quadrature), and backed by four standalone zero-axiom Lean 4.36.0
theorems in BaryonKurtosisCerts.lean verified under lean -DwarningAsError=true. All companion artifacts are archived at AIRR record ARR-2026-0TAMSHHBGD9Z1B4R.
κσ 2
1.0

Nf = 2

0.2

Nf = 3

0.0

2

3

1/4
1/7
2

c
1

1/3

0.4

Nf = 1

0.5
0.0
−0.2

2
κσN,1
(1)

Skellam = 1

4

(a) 1D SU(3) baryon kurtosis (Nf = 1, 2, 3)

−0.2

0
3
−1/5

4

5

6

N

−3
(b) All-SU(N ) chiral trichotomy N
N +3

Figure 1. (a) Exact 1D SU(3) baryon kurtosis ratio κσ 2 (c) for Nf = 1, 2, 3 approaching the Skellam limit 1 as c → ∞ (Table 1). (b) Exact all-SU(N ) 1-flavor
2 (1) = N −3 (Table 2): negToeplitz–Chebyshev chiral-limit kurtosis trichotomy κσN,1
N +3
ative for N = 2, exact zero for N = 3, and positive for all N ≥ 4.

B
Table 1. Exact rational 1D SU(3) (Nf ∈ {1, 2, 3}) baryon cumulants χB
2 , χ4 and
B
−6 enclosures (Theorem 3.1).
kurtosis ratio κσ 2 = χB
4 /χ2 with outward-rounded 10
Row

(Nf , c)

Exact χB
2

Exact χB
4

Exact κσ 2

1
(1, 1)
1/3
0
0
2 (1, 5/4)
16/101
848/10201
53/101
3
(1, 2)
1/29
26/841
26/29
4
(1, 4)
1/249
82/20667
82/83
5
(2, 1)
12/23
−18/529
−3/46
6 (2, 3/2)
94/391
14938/152881
7469/18377
7
(2, 3)
416/11459
4316530/131308681
2158265/2383472
8
(3, 1)
723/1037
−46908/1075369
−15636/249917
9 (3, 3/2)
720/1783
242064/3179089
1681/8915
10
(3, 3) 456147/5527441 2036008910448/30552604008481 226223212272/280147292203

κσ 2 enclosure
[0.000000, 0.000000]
[0.524752, 0.524753]
[0.896551, 0.896552]
[0.987951, 0.987952]
[−0.065218, −0.065217]
[0.406431, 0.406432]
[0.905513, 0.905514]
[−0.062565, −0.062564]
[0.188558, 0.188559]
[0.807515, 0.807516]


6

LLUIS ERIKSSON

Table 2. Exact all-SU(N ) (N = 2, . . . , 6) 1-flavor Toeplitz–Chebyshev kurtosis
6
2 (c) = UN (c)−4 and 140-digit continuum Stefan–Boltzmann ratios
/ deκσN,1
UN (c)+2
π2 N 2
2

2

confinement drop π 6N (Theorems 2.1–4.1).
Row

2
UN (c) Exact κσN,1
(c)

(N, c)

1 (2, 1)
2 (2, 3/2)
3 (3, 1)
4 (4, 1)
5 (5, 1)
6 (6, 1)

−1/5
2/5
0
1/7
1/4
1/3

3
8
4
5
6
7

2

SB π26N 2

Deconfinement drop π 6N

0.15198178
0.15198178
0.06754746
0.03799544
0.02431708
0.01688686

6.579736×
6.579736×
14.80441×
26.31895×
41.12335×
59.21763×

2

Table 3. Certified 4D dynamical Nf -flavor Bakry–Émery curvature floors κQCD >
phys
0 and O(m−8 ) baryon disconnected-variance ceilings DB and DB
(Bm =
1216N/m8 , even Nτ ≥ 4, Theorem 4.1(2)).
Row (N, Nf , m)
1
2
3
4
5
6
7
8

(3, 2, 4)
(3, 2, 6)
(3, 2, 8)
(3, 3, 6)
(3, 3, 8)
(3, 2, 6)
(3, 2, 8)
(2, 2, 8)

γ

κQCD floor

DB UB

phys
UB
DB

1/200
1/200
1/200
1/200
1/200
1/100
1/100
1/100

0.827500
0.945555
0.999375
0.848333
0.929062
0.585555
0.639375
0.379375

1.346 × 10−1
4.594 × 10−3
4.352 × 10−4
7.681 × 10−3
7.022 × 10−4
7.419 × 10−3
6.802 × 10−4
7.642 × 10−4

2.990 × 10−2
1.021 × 10−3
9.670 × 10−5
2.561 × 10−3
2.341 × 10−4
1.649 × 10−3
1.512 × 10−4
3.821 × 10−4

6. Discussion and Honest Physical Scope
Theorems 2.1–4.1 isolate exact algebraic mechanisms governing the baryon-number kurtosis ratio
κσ 2 : universal canonical Skellam envelopes, exact rational 1D SU(3) (Nf = 1, 2, 3) sign-flips, the
−3
exact all-SU(N ) Toeplitz–Chebyshev chiral trichotomy N
N +3 , and 4D Bakry–Émery disconnectedvariance concentration. We note two honest scope limitations: Theorems 3.1 and 4.1(1) govern 1D
lattice QCD (SW ≡ 0), and Theorem 4.1(2) applies to the strong-coupling heavy-quark curvature
1
regime κQCD > 0 (γ < 48
), leaving the continuum 4D QCD critical-point kurtosis near Tc outside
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

Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-0TAMSHHBGD9Z1B4R/

7
