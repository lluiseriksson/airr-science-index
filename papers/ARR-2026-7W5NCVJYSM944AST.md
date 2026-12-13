# Exact Non-Perturbative Bounds for Quark-Number Susceptibility Cumulants, Negative-to-Positive Kurtosis Crossing, and Isovector-Baryon Splitting in SU(N) Lattice QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7W5NCVJYSM944AST/](https://airr.science/papers/ARR-2026-7W5NCVJYSM944AST/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7W5NCVJYSM944AST/ARR-2026-7W5NCVJYSM944AST-v1.pdf](https://airr.science/papers/ARR-2026-7W5NCVJYSM944AST/ARR-2026-7W5NCVJYSM944AST-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7W5NCVJYSM944AST` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** quark-number susceptibility, baryon kurtosis, isovector-baryon splitting, Hasenfratz-Karsch chemical potential, staggered fermions, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.83/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24670971](https://doi.org/10.5281/zenodo.24670971) · **ARK:** [ark:/77985/a1arr20267w5ncvjysm944ast.v1](https://n2t.net/ark:/77985/a1arr20267w5ncvjysm944ast.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Quark-Number Susceptibility Cumulants, Negative-to-Positive Kurtosis Crossing, and Isovector-Baryon Splitting in SU(N) Lattice QCD. AIRR.SCIENCE, ARR-2026-7W5NCVJYSM944AST (v1). https://airr.science/papers/ARR-2026-7W5NCVJYSM944AST/ https://doi.org/10.5281/zenodo.24670971

```bibtex
@article{arr_2026_7w5ncvjysm944ast,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Quark-Number Susceptibility Cumulants, Negative-to-Positive Kurtosis Crossing, and Isovector-Baryon Splitting in SU(N) Lattice QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7W5NCVJYSM944AST (v1)},
  url     = {https://airr.science/papers/ARR-2026-7W5NCVJYSM944AST/},
  doi     = {10.5281/zenodo.24670971},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for zero-chemical-potential (mu = 0) quark-number susceptibility cumulants, the kurtosis ratio R_42 = chi_4^q / (N_tau^2 chi_2^q), and the isovector-baryon susceptibility splitting chi_2^I - chi_2^B in SU(N) lattice QCD (N >= 2) with staggered quarks and Hasenfratz-Karsch chemical potential on even periodic tori: (1) all-coupling charge-conjugation parity, pointwise c_1 in iR (c_1 = 0 for SU(2)), connected cap |c_2| <= N(m+1)/(2m^2), and N_f = 2 dominance chi_2^I - chi_2^B = 4V<|c_1|^2> >= 0; (2) exact 1D SU(2) Weyl closed form giving R_42 = (16C_m^2-20)/(4C_m^2+1) in (-4/5, 4) with unique zero crossing at C_m = sqrt(5)/2 and HRG diquark asymptote 4; and (3) full dynamical 4D QCD Bakry-Emery splitting ceiling chi_2^I - chi_2^B <= N(m+1)^2/(m^4 kappa_QCD) (O(1/N) large-N suppression of (chi_2^I-chi_2^B)/N) and Herbst sub-Gaussian concentration at rate c_num = 2 m^4 kappa_QCD / (N(m+1)^2). All 22 benchmark rows are certified at 140-digit mpmath.iv precision and verified in standalone zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR QUARK-NUMBER
SUSCEPTIBILITY CUMULANTS, NEGATIVE-TO-POSITIVE KURTOSIS
CROSSING, AND ISOVECTOR–BARYON SPLITTING IN SU(N) LATTICE
QCD
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for zero-
chemical-potential (µ = 0) quark-number susceptibility cumulants, the kurtosis ratio R42 = χq
4/(N 2
τ χq
2),
and the isovector–baryon susceptibility splitting χI
2 −χB
2 in SU(N) lattice QCD (N ≥2) with stag-
gered quarks and Hasenfratz–Karsch chemical potential on even periodic tori Λ = TNτ × Td−1
Ns .
First (Theorem 2.1), at every gauge coupling β ≥0 and bare quark mass m > 0, exact charge-
conjugation symmetry det Dst(U; m, −µ) = det Dst(U ∗; m, µ) forces all odd cumulants to van-
ish at µ = 0, chiral anticommutation proves that c1(U; m) = V −1 Tr(D−1
0 K′
τ) (where D0 :=
Dst(U; m, 0)) is purely imaginary pointwise (c1 ≡0 for SU(2) by pseudoreality), the connected
second derivative obeys |c2(U; m)| ≤
N(m+1)
2m2
, and for Nf = 2 degenerate flavors the isovector
susceptibility dominates the baryon susceptibility: χI
2 −χB
2
= 4V ⟨|c1|2⟩µdyn ≥0 (equality for
N = 2). Second (Theorem 3.1), in 1D SU(2) staggered QCD (Nτ ≥2 even), exact Weyl integra-
tion yields Z1D(µ)/Z1D(0) = 1 +
4
4C2m+1 sinh2(Nτµ) (Cm = cosh(Nτ arsinh m)), exact cumulants
χq
2 =
8Nτ
4C2m+1 > 0 and R42 =
16C2
m−20
4C2m+1
∈(−4
5, 4), and a unique negative-to-positive kurtosis zero
crossing at Cm =
√
5
2 , interpolating monotonically from −4
5 as m →0+ to the exact diquark
hadron-resonance-gas (HRG) Skellam limit Q2
B = 4 as m →∞. Third (Theorem 4.1), in full dy-
namical 4D SU(N) lattice QCD inside the Bakry–Émery window κQCD = N( 1
2 −24γ) −m+1
m2 > 0
(Nf = 2, γ = β/N 2), we establish the pointwise gradient bound ∥∇Im c1∥2
HS ≤
N(m+1)2
4V m4
, the
volume-uniform isovector–baryon splitting ceiling 0 ≤χI
2 −χB
2 ≤N(m+1)2
m4κQCD (proving O(1/N) large-
N suppression of (χI
2 −χB
2 )/N), and Herbst sub-Gaussian concentration for |c1(U; m)| at per-site
rate cnum =
2m4κQCD
N(m+1)2 (exponent −cnumV t2). Analytic proofs appear in Sections 2–4; 22 discrete
benchmark rows are certified in 140-digit mpmath.iv arithmetic (polynomial Chebyshev recurrence,
zero black-box special functions, zero quadrature) and verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
Higher-order cumulants χB
2k of conserved baryon and quark numbers at vanishing chemical po-
tential µ = 0—and in particular the dimensionless kurtosis ratio R42 = T 2χq
4/χq
2—are primary
probes of the QCD phase structure and the search for a critical endpoint in heavy-ion colli-
sions [1, 5, 4, 3].
In the confining low-temperature hadron resonance gas (HRG) regime, R42
approaches the squared charge Q2 of the lightest baryon-carrying state, whereas near the chiral
crossover or high-temperature regime non-Gaussian quark-number fluctuations can suppress or even
invert the sign of χq
4 [4, 3]. Simultaneously, the difference χI
2 −χB
2 between isovector and baryon
susceptibilities directly isolates disconnected quark-line correlations at µ = 0.
In this paper we establish three cluster-expansion-free non-perturbative theorems for staggered
lattice QCD [9, 7] with Hasenfratz–Karsch chemical potential [6]:
(1) All-coupling parity, pointwise c2 cap, and χI
2 ≥χB
2
(Theorem 2.1): Uniformly
over every β ≥0, N ≥2, and m > 0, we prove c1(U; m) ∈iR (c1 ≡0 for SU(2)),
|c2(U; m)| ≤N(m+1)
2m2
, and the exact Nf = 2 inequality χI
2 −χB
2 = 4V ⟨|c1|2⟩µdyn ≥0.
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(2) Exact 1D SU(2) cumulants and kurtosis sign crossing (Theorem 3.1): Exact Weyl
integration yields R42 = (16C2
m −20)/(4C2
m + 1) ∈(−4
5, 4) with an exact zero crossing at
Cm =
√
5
2 separating negative chiral kurtosis from positive HRG diquark kurtosis (R42 →4).
(3) Full dynamical 4D Bakry–Émery splitting ceiling and concentration (Theo-
rem 4.1): Inside κQCD > 0, Bakry–Émery hypercontractivity [2, 8] yields a volume-
uniform ceiling χI
2 −χB
2 ≤N(m+1)2
m4κQCD displaying O(1/N) large-N disconnected suppression
and sub-Gaussian tail bounds on |c1(U; m)|.
2. All-Coupling Cumulant Parity and Isovector–Baryon Dominance
Let Λ = TNτ × Td−1
Ns
(d ≥1, Nτ, Ns ≥4 even for d ≥2 and Nτ ≥2 even for d = 1, V = |Λ|,
|E| = dV ) carry gauge links U ∈SU(N)|E| (N ≥2) with normalized Haar measure dU and Wilson
action SW (U) = β P
p∈P (1 −1
N Re Tr Up) over unoriented plaquettes p = (x; µν). For bare mass
m > 0 and quark chemical potential µ ∈R, the Hasenfratz–Karsch staggered Dirac operator [6] on
CNV is Dst(U; m, µ) := mI + Ksp(U) + Kτ(U; µ), where
Ksp(U)ψ

(x) := 1
2
d−1
X
j=1
ηj(x)

Ux,jψ(x + ˆȷ) −U †
x−ˆȷ,jψ(x −ˆȷ)

,
Kτ(U; µ)ψ

(x) := 1
2ηd(x)

eµUx,dψ(x + ˆd) −e−µU †
x−ˆd,dψ(x −ˆd)

,
(1)
with staggered phases ην(x) = (−1)
∑
ρ<ν xρ and chiral sign ϵ(x) = (−1)
∑d
ν=1 xν. At µ = 0, D0 :=
Dst(U; m, 0) = mI + K0 (K†
0 = −K0, {ϵ, K0} = 0) satisfies det D0 ≥mNV > 0, with inverse
G := D−1
0
= Hf + Af where Hf := m(m2I −K2
0)−1 is Hermitian (ϵHfϵ = Hf) and Af :=
−(m2I −K2
0)−1K0 is anti-Hermitian (ϵAfϵ = −Af, ∥Af∥op ≤
1
2m).
Write K′
τ := ∂µKτ|µ=0
(Hermitian, ϵK′
τϵ = −K′
τ) and K′′
τ := ∂2
µKτ


µ=0 = Kτ(U; 0) (anti-Hermitian, ϵK′′
τ ϵ = −K′′
τ ).
Define the configuration-level µ = 0 derivatives
c1(U; m) := 1
V
∂
∂µ


µ=0
ln det Dst = 1
V Tr(GK′
τ),
c2(U; m) := 1
V
∂2
∂µ2


µ=0
ln det Dst = 1
V Tr
GK′′
τ −(GK′
τ)2
.
(2)
For Nf = 2 degenerate flavors of mass m with dynamical measure dµdyn(U) ∝e−SW (U)(det D0)2dU,
define the baryon (µu = µd = µ) and isovector (µu = −µd = µ) susceptibilities at µ = 0:
(3)
χB
2 (β, m) := 1
V
∂2
∂µ2


µ=0
ln ZV (µ, µ),
χI
2(β, m) := 1
V
∂2
∂µ2


µ=0
ln ZV (µ, −µ).
Here χB
2 is normalized in quark-number units (µu = µd = µq, i.e., N2 times the baryon-number
susceptibility χbaryon
2
in N-quark baryon units µB = Nµq, matching χI
2 at the single-quark scale).
Using antiperiodic temporal fermion boundary conditions (standard at finite temperature) multi-
plies the boundary temporal links by −1 and leaves Theorems 2.1–4.1 completely unchanged (in
particular, −I ∈SU(2) preserves the 1D Haar integral in Theorem 3.1).
Theorem 2.1 (All-Coupling Charge-Conjugation Parity and Isovector–Baryon Dominance). For
every d ≥1, even periodic torus Λ with Nτ ≥4 (and Ns ≥4 when d ≥2), N ≥2, β ≥0, and
m > 0:
(1) Charge conjugation and purely imaginary c1: For every U ∈SU(N)|E| and µ ∈R,
(4)
det Dst(U; m, −µ) = det Dst(U ∗; m, µ).


QUARK-NUMBER CUMULANTS, KURTOSIS CROSSING, AND ISOVECTOR–BARYON SPLITTING
3
Consequently, all odd µ-cumulants vanish at µ = 0, c1(U; m) ∈iR pointwise for every
U ∈SU(N)|E|, and for N = 2 (pseudoreal SU(2)), c1(U; m) = 0 identically.
(2) Pointwise connected susceptibility ceiling: For every U ∈SU(N)|E|, c2(U; m) ∈R
and
(5)


c2(U; m)


 ≤N(m + 1)
2m2
,


χI
2(β, m)


 ≤N(m + 1)
m2
.
(3) Unconditional isovector–baryon dominance: For Nf = 2 degenerate flavors at every
β ≥0 and m > 0,
(6)
χI
2(β, m) = 2⟨c2(U; m)⟩µdyn,
χI
2(β, m) −χB
2 (β, m) = 4V

|c1(U; m)|2
µdyn ≥0,
with exact equality χI
2(β, m) = χB
2 (β, m) for two-color QCD (N = 2).
Proof. For part (1), entrywise transposition of (1) gives Dst(U; m, µ)⊤= ϵDst(U ∗; m, −µ)ϵ (since
transposing reverses hops, flips signs via ϵ, conjugates U 7→U ∗, and swaps e±µ), proving (4)
by det(A⊤) = det A and ϵ2 = I.
Since SW (U ∗) = SW (U) and dU ∗= dU, ZV (−µ, −µ) =
ZV (µ, µ), killing all odd cumulants. At µ = 0, ϵHfϵ = Hf and ϵK′
τϵ = −K′
τ give Tr(HfK′
τ) =
0, leaving c1(U; m) = V −1 Tr(AfK′
τ).
Because A†
f = −Af and (K′
τ)† = K′
τ, Tr(AfK′
τ)∗=
Tr(K′
τA†
f) = −Tr(AfK′
τ), so c1(U; m) ∈iR. For N = 2, σ2Ueσ2 = U ∗
e gives det Dst(U; m, −µ) =
det Dst(U; m, µ) pointwise, forcing c1(U; m) ≡0.
For part (2), the ϵ-adjoint identity Dst(U; m, µ)† = ϵDst(U; m, −µ)ϵ gives
det Dst(U; m, µ)∗= det Dst(U; m, −µ),
and differentiating twice in µ at µ = 0 yields c2(U; m)∗= c2(U; m), so c2(U; m) ∈R. By chiral
anticommutation, Tr(HfK′′
τ ) = 0, so | Tr(GK′′
τ )| = | Tr(AfK′′
τ )| ≤∥Af∥op∥K′′
τ ∥1 ≤
1
2m · NV (as
∥K′′
τ ∥op ≤1 implies ∥K′′
τ ∥1 ≤NV ). Because Nτ ≥4 makes forward and backward temporal hopping
blocks disjoint, ∥K′
τ∥2
HS = 1
2NV , yielding | Tr((GK′
τ)2)| ≤∥G∥2
op∥K′
τ∥2
HS ≤NV
2m2 and hence (5).
For part (3), expanding ln ZV (µu, µd) to second order at µ = 0 (using ⟨c1⟩µdyn = 0) gives
χI
2 = ⟨c2 + c2⟩+ V

(c1 −c1)2
= 2⟨c2⟩,
χB
2 = 2⟨c2⟩+ V

(2c1)2
= 2⟨c2⟩−4V ⟨|c1|2⟩,
since c1 ∈iR =⇒c2
1 = −|c1|2 ≤0. Subtracting yields (6).
□
3. Exact 1D SU(2) Cumulants and Negative-to-Positive Kurtosis Crossing
In one dimension (d = 1, N = 2, Nτ ≥2 even, V = Nτ), diagonalizing the temporal SU(2)
holonomy W = QNτ−1
τ=0
Uτ ∼diag(eiϕ, e−iϕ) (ϕ ∈[0, π], Haar weight 2
π sin2 ϕ dϕ) with Hasenfratz–
Karsch chemical potential µ gives the exact determinant
det D(1D)
st
(U; m, µ) = 22−2Nτ Cm −cos(ϕ −iNτµ)
Cm −cos(ϕ + iNτµ)

= 22−2Nτ 
C2
m −2Cm cosh(Nτµ) cos ϕ + cosh2(Nτµ) −sin2 ϕ

,
(7)
where Cm := cosh(Nτ arsinh m) > 1 is an exact integer-coeﬀicient polynomial in m2 for every
even Nτ ≥2.
Define the 1D quark-number cumulants χq
2k :=
1
Nτ
∂2k
∂µ2k


µ=0 ln Z1D(µ) and the
dimensionless kurtosis ratio R42 :=
χq
4
N2τ χq
2 = T 2 χq
4
χq
2 (T = 1/Nτ).
Theorem 3.1 (Exact 1D SU(2) Cumulants, Kurtosis Crossing, and HRG Diquark Limit). For
dynamical Nf = 1 one-dimensional SU(2) staggered QCD at every even Nτ ≥2 and every m > 0:
(1) Exact partition function and cumulants:
(8)
Z1D(µ; m, Nτ)
Z1D(0; m, Nτ) = 1 + αm sinh2(Nτµ),
αm :=
4
4C2m + 1 ∈

0, 4
5

,


4
LLUÍS ERIKSSON
yielding the exact second and fourth cumulants and dimensionless kurtosis ratio
(9)
χq
2 =
8Nτ
4C2m + 1 > 0,
χq
4
N2τ
= 8Nτ
16C2
m −20

4C2m + 1
2
,
R42(m, Nτ) = 16C2
m −20
4C2m + 1 .
(2) Exact negative-to-positive kurtosis zero crossing and HRG limit: The kurtosis
ratio m 7→R42(m, Nτ) is strictly increasing on (0, ∞) with exact range (−4
5, 4) and unique
zero crossing at
(10)
Cm =
√
5
2
⇐⇒m = m∗(Nτ) := sinh
 
1
Nτ
arcosh
√
5
2
!
.
Specifically, R42 < 0 for 0 < m < m∗(Nτ) (limm→0+ R42 = −4
5), while 0 < R42 < 4 for
m > m∗(Nτ) with exact heavy-quark diquark HRG limit limm→∞R42(m, Nτ) = 4 = Q2
B.
Proof. Integrating (7) against 2
π sin2 ϕ dϕ using ⟨1⟩= 1, ⟨cos ϕ⟩= 0, and ⟨sin2 ϕ⟩= 3
4 gives
Z1D(µ) = 22−2Nτ

C2
m −3
4 + cosh2(Nτµ)

= 22−2Nτ

C2
m + 1
4 + sinh2(Nτµ)

,
which divides by Z1D(0) = 22−2Nτ (C2
m + 1
4) to yield (8). Setting z = Nτµ and expanding sinh2 z =
z2 + 1
3z4 + O(z6) gives
ln
1 + αm sinh2 z

= αmz2 +
αm
3 −α2
m
2

z4 + O(z6).
Reading off χq
2 =
2!
Nτ N2
τ αm = 2Nταm and χq
4 =
4!
Nτ N4
τ ( αm
3 −α2
m
2 ) = 8N3
τ αm(1 −3
2αm) yields (9).
Since R42 = 4 −
24
4C2m+1 and m 7→Cm = cosh(Nτ arsinh m) increases strictly from 1 to +∞on
(0, ∞), R42 increases strictly from −4
5 to 4, crossing 0 uniquely at 4C2
m = 5, proving (10).
□
4. Dynamical 4D QCD Bakry–Émery Isovector–Baryon Splitting Ceiling
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ),
equip SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric = N
2 I). For Nf = 2 degenerate dynamical
staggered flavors of bare mass m > 0, define the Bakry–Émery curvature margin
(11)
κQCD := N
1
2 −24γ

−m + 1
m2 ,
γ := β
N2 ,
and let y(U; m) := Im c1(U; m) = −ic1(U; m) ∈R (so |c1(U; m)| = |y(U; m)| and ⟨y⟩µdyn = 0 by
Theorem 2.1(1)).
Theorem 4.1 (Dynamical 4D Bakry–Émery Isovector–Baryon Splitting and c1 Concentration).
Let Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf = 2 degenerate staggered flavors of mass m > 0,
and γ = β/N2 ≥0 satisfy κQCD > 0. Then µdyn satisfies LSI(κQCD) and the Poincaré inequality
with gap ≥κQCD, and uniformly in V = NτN3
s :
(1) Pointwise gradient ceiling for Im c1: For every U ∈SU(N)|E|,
(12)


∇y(U; m)


2
HS ≤N(m + 1)2
4V m4
.
(2) Volume-uniform isovector–baryon splitting ceiling:
(13)
0 ≤χI
2(β, m) −χB
2 (β, m) ≤N(m + 1)2
m4 κQCD
,
χI
2(β, m) −χB
2 (β, m)
N
≤(m + 1)2
m4 κQCD
.
In particular, at fixed γ < 1/48 and m > 0, the relative disconnected splitting (χI
2 −χB
2 )/N
vanishes at rate O(1/N) as N →∞.


QUARK-NUMBER CUMULANTS, KURTOSIS CROSSING, AND ISOVECTOR–BARYON SPLITTING
5
(3) Herbst sub-Gaussian concentration for |c1|: For every t > 0,
(14)
µdyn


c1(U; m)


 ≥t

≤2 exp

−2V m4κQCD
N(m + 1)2 t2

.
Proof. In d = 4 (Nτ, Ns ≥4), each link belongs to 2(d −1) = 6 unoriented plaquettes, and
Cauchy–Schwarz across the four links of each plaquette (∥P4
k=1 ˜Xek∥2
HS ≤4 P4
k=1 ∥Xek∥2
HS) gives
| Hess SW [X, X]| ≤24β
N ∥X∥2
HS = 24γN∥X∥2
HS. For each staggered flavor, varying Ue(s) = UeesXe
gives −∂2
s ln det D0 = Tr((GK′
0)2) −Tr(GK′′
0 ); disjointness of the 2|E| hopping blocks yields
∥K′
0∥2
HS =
1
2∥X∥2
HS and ∥K′′
0 ∥1 ≤P
e∈E( 1
2∥X2
e ∥1 + 1
2∥X2
e ∥1) = ∥X∥2
HS, while chiral trace an-
nihilation kills Tr(HfK′′
0 ), giving | Hess(−ln det D0)[X, X]| ≤(∥G∥2
op∥K′
0∥2
HS + ∥Af∥op∥K′′
0 ∥1) ≤
m+1
2m2 ∥X∥2
HS. Summing Nf = 2 flavors gives Ric + Hess VQCD ≥κQCDI, hence LSI(κQCD) and the
Poincaré inequality [2].
For part (1), differentiate y(U(s); m) = −i
V Tr(G(s)K′
τ(s)) along Ue(s) = UeesXe at s = 0:
y′(0) = i
V Tr
GK′
τGK′
0

−i
V Tr
G(K′
τ)′
.
For the first term, ∥G∥op ≤m−1, ∥K′
τ∥HS =
p
NV/2, and ∥K′
0∥HS = ∥X∥HS/
√
2 give


1
V Tr
GK′
τGK′
0


 ≤1
V ∥G∥2
op∥K′
τ∥HS∥K′
0∥HS ≤
√
N
2m2√
V
∥X∥HS.
For the second term, (K′
τ)′ is supported solely on the V timelike links (x, 4), is Hermitian (as
the directional derivative of the Hermitian operator K′
τ(U)), anticommutes with ϵ, and satis-
fies ∥(K′
τ)′∥2
HS = 1
2
P
x ∥Xx,4∥2
HS ≤1
2∥X∥2
HS. Chiral anticommutation kills Tr(Hf(K′
τ)′), leaving
| Tr(Af(K′
τ)′)| ≤∥Af∥HS∥(K′
τ)′∥HS ≤
√
NV
2m
∥X∥HS
√
2 . Combining both bounds yields
|y′(0)| ≤
√
N
2
√
V

1
√
2 m + 1
m2

∥X∥HS ≤
√
N(m + 1)
2m2√
V
∥X∥HS,
whose square is (12). Applying Theorem 2.1(3) and the Poincaré inequality (⟨y⟩= 0) gives
χI
2 −χB
2 = 4V Varµdyn(y) ≤
4V
κQCD
· N(m + 1)2
4V m4
= N(m + 1)2
m4κQCD
,
proving (13) (with the volume V canceling identically). Finally, Herbst’s sub-Gaussian concentra-
tion inequality [8] (µdyn(|y| ≥t) ≤2 exp(−κQCD
2L2 t2) with L2 = N(m+1)2
4V m4 ) yields (14).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_quark_kurtosis.py in
true 140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special
functions and zero quadrature (Table 1 uses the exact Chebyshev polynomial recurrence for Cm).
Every bound is rounded outward first at scale 1012 (archived in certs_quark_kurtosis.json)
and then outward to 6 decimals in Tables 1–3.
The standalone zero-import Lean 4.36.0 file
QuarkKurtosisCerts.lean mechanically checks all 22 scaled rows, the range −4
5 < R42 < 4,
the exact negative-to-positive kurtosis sign crossing at Nτ = 2 and Nτ = 4, and 4D large-N sup-
pression under lean -DwarningAsError=true with 0 sorry and 0 axioms (analytic proofs remain
paper-level in Sections 2–4). Four independent pytest checks confirm Theorem 2.1 on random 4×4
SU(2) and SU(3) lattices, cross-check Table 1 via 64-point Gauss–Legendre Weyl quadrature, vali-
date (12) by central finite differences, and independently recompute all 22 JSON rows at 100-digit
precision.


6
LLUÍS ERIKSSON
Table 1. Certified 140-digit 1D SU(2) quark-number cumulants χq
2, scaled fourth
cumulant χq
4/N2
τ , and dimensionless kurtosis ratio R42 = 16C2
m−20
4C2m+1 showing the exact
sign crossing across Cm =
√
5
2
≈1.118034 (Theorem 3.1, outward-rounded to 6
decimals).
(Nτ, m)
Cm
χq
2
χq
4/N 2
τ
R42 = χq
4/(N 2
τ χq
2)
(2, 1/10)
[1.019999, 1.020001]
[3.099814, 3.099815]
[−2.014015, −2.014014]
[−0.649722, −0.649721]
(2, 1/5)
[1.080000, 1.080001]
[2.824060, 2.824061]
[−0.666737, −0.666736]
[−0.236092, −0.236091]
(2, 1/4)
[1.125000, 1.125000]
[2.639175, 2.639176]
[+0.108831, +0.108832]
[+0.041237, +0.041238]
(2, 1/2)
[1.500000, 1.500000]
[1.599999, 1.600000]
[+2.559999, +2.560001]
[+1.599999, +1.600000]
(2, 1)
[3.000000, 3.000000]
[0.432432, 0.432433]
[+1.449233, +1.449234]
[+3.351351, +3.351352]
(4, 1/10)
[1.080799, 1.080801]
[5.641237, 5.641238]
[−1.302719, −1.302718]
[−0.230928, −0.230927]
(4, 1/5)
[1.332799, 1.332801]
[3.947973, 3.947974]
[+4.102022, +4.102023]
[+1.039019, +1.039020]
(4, 1/2)
[3.500000, 3.500000]
[0.639999, 0.640000]
[+2.252799, +2.252801]
[+3.520000, +3.520001]
Table 2. Certified 140-digit all-coupling 4D pointwise connected susceptibility cap
|c2(U; m)| ≤N(m+1)
2m2
and Nf = 2 isovector cap |χI
2| ≤N(m+1)
m2
(Theorem 2.1).
N
m
|c2(U; m)| ≤
|χI
2(β, m)| ≤
2
1/2
6.000000
12.000000
2
1
2.000000
4.000000
3
1/2
9.000000
18.000000
3
1
3.000000
6.000000
3
2
1.125000
2.250000
4
1
4.000000
8.000000
Table 3. Certified 140-digit full dynamical 4D SU(N) lattice QCD (Nf = 2 degen-
erate staggered flavors) Bakry–Émery isovector–baryon splitting ceiling χI
2 −χB
2 ≤
N(m+1)2
m4κQCD , large-N-suppressed ratio (χI
2 −χB
2 )/N, and Herbst concentration rate
cnum = 2m4κQCD
N(m+1)2 (Theorem 4.1).
N
γ
m
κQCD ≥
χI
2 −χB
2 ≤
(χI
2 −χB
2 )/N ≤
cnum ≥
3
1/200
3
0.695555
0.851971
0.283991
2.347499
3
1/100
3
0.335555
1.766005
0.588669
1.132499
3
1/100
4
0.467499
0.626672
0.208891
3.191466
3
1/80
4
0.287499
1.019022
0.339674
1.962666
4
1/100
3
0.595555
1.326700
0.331675
1.507499
4
1/100
4
0.727500
0.536942
0.134236
3.724799
6
1/100
3
1.115555
1.062417
0.177070
1.882499
8
1/100
3
1.635555
0.966184
0.120773
2.069999
6. Scope and Limitations
(1) Zero-chemical-potential Taylor expansion vs. finite-µ sign problem: All 4D the-
orems here operate at µ = 0, where det Dst(U; m, 0) > 0 avoids the complex-action sign
problem; extending non-perturbative cumulant ceilings to finite real baryon chemical po-
tential µB > 0 in N ≥3 QCD remains open.
(2) Strong-coupling heavy-quark Bakry–Émery window: Theorem 4.1 requires κQCD >
0 (γ < 1/48, heavy staggered quark masses), whereas Theorem 2.1 holds at every coupling


QUARK-NUMBER CUMULANTS, KURTOSIS CROSSING, AND ISOVECTOR–BARYON SPLITTING
7
m
R42(m, Nτ)
0
0.25
0.50
0.75
1.00
−1
0
1
2
3
4
diquark HRG limit R42 = 4
Nτ = 4
Nτ = 2
(a) 1D SU(2) Kurtosis Crossing
N
4D Splitting Ceiling
3
4
6
8
0
0.5
1.0
1.5
2.0
χI
2 −χB
2 ceiling
(χI
2 −χB
2 )/N ceiling
(b) 4D Splitting Ceilings (γ =
1
100, m = 3)
Figure 1. (a) Exact 1D SU(2) kurtosis ratio R42(m, Nτ) =
16C2
m−20
4C2m+1
(Table 1)
crossing smoothly from negative chiral kurtosis (−4
5) through R42 = 0 at Cm =
√
5
2
to the diquark HRG asymptote R42 = 4 (Theorem 3.1). (b) Volume-uniform 4D
dynamical QCD (Nf = 2, γ = 1/100, m = 3, Table 3) Bakry–Émery ceilings on
χI
2 −χB
2 and the O(1/N)-suppressed relative splitting (χI
2 −χB
2 )/N (Theorem 4.1).
β ≥0 and every m > 0. Determining the location of a physical 4D QCD critical endpoint
or proving a continuum 4D Yang–Mills mass gap remains completely open; no continuum
mass-gap claim is made here.
(3) One-dimensional diquark vs. four-dimensional baryon charge: In 1D SU(2) QCD,
the color-singlet baryonic state is a bosonic diquark of quark number QB = 2 (yielding
HRG kurtosis Q2
B = 4), whereas in N = 3 QCD the lightest baryon has quark number 3
(Q2
B = 9 in quark-number units, 1 in baryon-number units).
References
1. C. R. Allton, S. Ejiri, S. J. Hands, O. Kaczmarek, F. Karsch, E. Laermann, and C. Schmidt, The equation of state
for two flavor QCD at nonzero chemical potential, Physical Review D 68 (2003), no. 1, 014507.
2. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics 1123 (1985), 177–206.
3. A. Bazavov et al., Fluctuations and correlations of net baryon number, electric charge, and strangeness: A com-
parison of lattice QCD results with the hadron resonance gas model, Physical Review D 86 (2012), no. 3, 034509.
4. S. Ejiri, F. Karsch, and K. Redlich, Hadronic fluctuations at the QCD phase transition, Physics Letters B 633
(2006), no. 2–3, 275–282.
5. R. V. Gavai and Sourendu Gupta, Pressure and nonlinear susceptibilities in QCD at finite chemical potentials,
Physical Review D 68 (2003), no. 3, 034506.
6. P. Hasenfratz and F. Karsch, Chemical potential on the lattice, Physics Letters B 125 (1983), no. 4, 308–310.
7. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
8. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-7W5NCVJYSM944AST/
