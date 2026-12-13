# Exact Non-Perturbative Bounds for the Baryon-Strangeness Correlation C_BS in Lattice QCD: All-Coupling SU(2) Locking and Degenerate Ceiling, Exact 1D SU(3) Rational Crossover, and 4D Bakry-Emery Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2JQ1YSQGSX8QK972/](https://airr.science/papers/ARR-2026-2JQ1YSQGSX8QK972/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2JQ1YSQGSX8QK972/ARR-2026-2JQ1YSQGSX8QK972-v1.pdf](https://airr.science/papers/ARR-2026-2JQ1YSQGSX8QK972/ARR-2026-2JQ1YSQGSX8QK972-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2JQ1YSQGSX8QK972` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** baryon-strangeness correlation, Koch-Majumder-Randrup diagnostic, finite-temperature lattice QCD, strangeness susceptibility, SU(2) pseudoreality locking, Weyl character integration, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.10/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731446](https://doi.org/10.5281/zenodo.24731446) · **ARK:** [ark:/77985/a1arr20262jq1ysqgsx8qk972.v1](https://n2t.net/ark:/77985/a1arr20262jq1ysqgsx8qk972.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for the Baryon-Strangeness Correlation C_BS in Lattice QCD: All-Coupling SU(2) Locking and Degenerate Ceiling, Exact 1D SU(3) Rational Crossover, and 4D Bakry-Emery Bounds. AIRR.SCIENCE, ARR-2026-2JQ1YSQGSX8QK972 (v1). https://airr.science/papers/ARR-2026-2JQ1YSQGSX8QK972/ https://doi.org/10.5281/zenodo.24731446

```bibtex
@article{arr_2026_2jq1ysqgsx8qk972,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for the Baryon-Strangeness Correlation C_BS in Lattice QCD: All-Coupling SU(2) Locking and Degenerate Ceiling, Exact 1D SU(3) Rational Crossover, and 4D Bakry-Emery Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2JQ1YSQGSX8QK972 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2JQ1YSQGSX8QK972/},
  doi     = {10.5281/zenodo.24731446},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative theorems for the Koch-Majumder-Randrup baryon-strangeness correlation C_BS:= -3 chi_{BS}/chi_S in finite-temperature SU(N) lattice QCD (N >= 2) with (2+1) and (1+1) unrooted staggered quark flavors (m_u, m_s > 0) on D-dimensional even tori (N_s, N_tau >= 4). First, at every beta >= 0, we establish C_BS^{(2+1)} - 1 = 2 chi_{us}/chi_{ss} = -2 NV <(Im n_u)(Im n_s)>/chi_{ss}, prove exact all-dimension SU(2) pseudoreality locking C_BS^{SU(2)} === 1 and static purely spatial locking C_BS === 1, prove the unconditional degenerate N_f=3 ceiling C_BS^{(2+1)}(m, m) <= 1, and derive an all-coupling Cauchy-Schwarz deviation envelope. Second, in 1D SU(3) lattice QCD, partition functions cancel identically in C_BS, yielding closed-form rational functions with strictly positive denominators, strict chiral-light monotonicity across C_BS^{(2+1)}(1, 3/2) = 1 to 129/119 > 1, strict degenerate kaon suppression, and a heavy-strange flavor-number sign-split window where C_BS^{(2+1)} > 1 while C_BS^{(1+1)} < 1. Third, in 4D dynamical (2+1)-flavor Bakry-Emery lattice QCD (kappa_{QCD}^{2+1} > 0), epsilon-parity trace cancellation yields volume-independent O(m_u^{-4} m_s^{-4}) bounds on |-3 chi_{BS} - chi_{ss}|, an O(m_s^{-8}) disconnected strangeness gap, and an O(m^{-10}) midpoint-cancellation variance and Herbst concentration bound for Delta Sigma_{us} (> 949x sharper at (10,12)). All 24 rows are certified in exact rational / 140-digit arithmetic, 4/4 pytest, and zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR THE
BARYON–STRANGENESS CORRELATION CBS IN LATTICE QCD:
ALL-COUPLING SU(2) LOCKING AND DEGENERATE CEILING, EXACT 1D
SU(3) RATIONAL CROSSOVER, AND 4D BAKRY–ÉMERY BOUNDS
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative theorems for the Koch–
Majumder–Randrup baryon–strangeness correlation CBS := −3 χBS/χS in finite-temperature SU(N)
lattice QCD (N ≥2) with (2 + 1) and (1 + 1) unrooted staggered quark flavors (mu, ms > 0)
on D-dimensional even periodic-spatial / anti-periodic-temporal tori Λ (Ns, Nτ ≥4 even, T =
1/Nτ). First, at every gauge coupling β ≥0, every N ≥2, and all quark masses mu, ms > 0
(whenever χss̸ = 0), we establish the exact fluctuation representation C(2+1)
BS
−1 =
2χus
χss
=
−
2NV ⟨(Im nu)(Im ns)⟩QCD
χss
, prove exact all-dimension SU(2) pseudoreality locking CSU(2)
BS
≡1 and
static purely spatial magnetic-background locking CBS(Usp, IN) = 1, prove the unconditional
degenerate Nf = 3 ceiling C(2+1)
BS
(m, m) ≤1 (whenever χss > 0), and derive an all-coupling
Cauchy–Schwarz deviation envelope.
Second, in 1D anti-periodic SU(3) lattice QCD, the par-
tition functions Z3 and Z2+1
3
cancel identically in CBS, yielding closed-form rational functions
of (cu, cs) (cf := cosh(Nτ arcsinh mf) ≥1) with strictly positive denominators (16N (1+1)
ss
≥55,
256N (2+1)
ss
≥2199). In the chiral light-quark limit cu = 1, C(2+1)
BS
(1, cs) =
3(172c2
s+304cs+247)
476c2s+952cs+771
rises
strictly monotonically from
723
733 ≈0.986357 through the exact rational crossing C(2+1)
BS
(1, 3
2) = 1
to the heavy-strange baryon-enhanced limit
129
119 ≈1.084034 > 1, whereas on the degenerate
Nf = 3 diagonal 0 < C(2+1)
BS
(c, c) < 1 decays as
15
2 c−1 →0 (kaon suppression). In the heavy-
strange limit cs →∞, we uncover a flavor-number sign split on cu ∈( 1+
√
2
2
, c∗
u) (c∗
u ≈1.325547)
where C(2+1)
BS
> 1 while C(1+1)
BS
< 1. Third, in 4D dynamical (2 + 1)-flavor Bakry–Émery lattice
QCD (κ2+1
QCD(N, mu, ms, γ) > 0), ϵ-parity trace cancellation yields volume-independent O(m−4
u m−4
s )
bounds on | −3χBS −χss| = 2|χus|, an O(m−8
s ) disconnected strangeness gap ⟨χconn
s
⟩−χss, and
an O(m−10) midpoint-cancellation variance and Herbst concentration bound for the flavor chiral-
condensate splitting ∆Σus(U) (> 949× sharper at (10, 12)). All 24 benchmark rows are certified
in exact rational and 140-digit arithmetic, independently verified by 4/4 numerical and 3D finite-
difference tests, and checked as discrete inequalities in standalone zero-axiom Lean 4.36.0.
1. Introduction and Main Contributions
Proposed by Koch, Majumder, and Randrup [8], the baryon–strangeness correlation coeﬀicient
CBS := −3 χBS
χS
(1)
is a canonical diagnostic of deconfinement and strangeness-carrying degrees of freedom in finite-
temperature Quantum Chromodynamics [6, 3, 4]. Because each strange quark carries baryon num-
ber B = + 1
3 and strangeness S = −1, an ideal gas of uncorrelated quasiquarks locks identically at
CBS = 1. In confined hadronic matter, strange mesons (K+ = u¯s, K0 = d¯s) carry B = 0, |S| = 1
and suppress CBS < 1, whereas strange baryons (Λ/Σ ∼qqs, B = 1, S = −1) carry correlated
light- and strange-quark numbers and push CBS > 1 when light quarks are much lighter than the
strange quark.
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
This paper establishes three cluster-expansion-free non-perturbative theorems governing CBS for
unrooted staggered quarks:
• Theorem 2.1 (All-coupling CBS identities, SU(2) locking, and degenerate ceiling):
At every β ≥0, N ≥2, D ≥1, and mu, ms > 0, we prove C(2+1)
BS
= 1 + 2χus
χss
(and
C(1+1)
BS
= 1 + χus
χss ), prove exact all-coupling SU(2) locking CSU(2)
BS
≡1 and static purely
spatial magnetic-background locking CBS(Usp, IN) = 1, prove the unconditional degenerate
Nf = 3 upper bound C(2+1)
BS
(m, m) ≤1 (whenever χss > 0), and establish an all-coupling
Cauchy–Schwarz deviation envelope.
• Theorem 3.1 (Exact 1D SU(3) (2 + 1)- and (1 + 1)-flavor rational CBS crossover
and flavor-number sign split): Using the 1D anti-periodic determinant identity [5, 10],
the partition functions cancel identically in CBS, giving exact rational functions of (cu, cs)
with strictly positive denominators. We prove strict monotonicity of C(2+1)
BS
(1, cs) from 723
733
across the exact rational crossing C(2+1)
BS
(1, 3
2) = 1 to 129
119 > 1, prove strict kaon suppression
0 < C(2+1)
BS
(c, c) < 1 on the degenerate diagonal (c ≥1), and identify the exact heavy-
strange flavor-number sign split on cu ∈( 1+
√
2
2
, c∗
u) (c∗
u ≈1.325547) where C(2+1)
BS
> 1 while
C(1+1)
BS
< 1.
• Theorem 4.1 (4D dynamical (2 + 1)-flavor Bakry–Émery bounds and O(m−10)
condensate-splitting concentration): Under κ2+1
QCD(N, mu, ms, γ) > 0 [1, 2], ϵ-parity
trace cancellation yields volume-independent O(m−4
u m−4
s ) bounds on | −3χBS −χss|, an
O(m−8
s ) disconnected strangeness gap, and an O(m−10) midpoint-cancellation Bakry–Émery
variance and Herbst concentration bound for ∆Σus(U) := Σ(U; mu) −Σ(U; ms) (> 949×
sharper than the classic O(m−4) ceiling at (10, 12)).
2. Lattice Setup and All-Coupling CBS Theorems
Let Λ := TD−1
Ns
× TNτ (D ≥1, Ns, Nτ ≥4 even, Vs := ND−1
s
with Vs := 1 for D = 1, V := VsNτ,
|E| = DV ) carry gauge links Ue ∈SU(N) (N ≥2). For bare quark mass mf > 0 and flavor
chemical potential µf ∈R, the Hasenfratz–Karsch staggered Dirac operator [11, 9, 7] is
Df(U; µf) := mfI + Dsp(U) + 1
2

eµf TD(U) −e−µf TD(U)†
,
(2)
where ηµ(x) := (−1)
∑
ν<µ xν (η1 ≡1), σ+
D(x) := (−1)δxD,Nτ −1, (Tµψ)(x) := ηµ(x)Uµ(x)ψ(x + ˆµ)
(µ < D), (TDψ)(x) := ηD(x)σ+
D(x)UD(x)ψ(x + ˆD), Dsp := 1
2
PD−1
µ=1 (Tµ −T †
µ) (Dsp ≡0 for D = 1),
DD := 1
2(TD−T †
D), Dhop := Dsp+DD, ND := 1
2(TD+T †
D) = ∂µf Df(U; 0), and ϵ(x) := (−1)
∑D
µ=1 xµ.
At µf = 0, Df(U) := mfI + Dhop(U) satisfies det Df(U) ≥mNV
f
> 0, Gf := D−1
f , and Mf :=
(m2
fI −D2
hop)−1.
For (2 + 1) unrooted staggered flavors (u, d, s) with md = mu > 0, ms > 0, and Wilson ac-
tion SW (U) := −β
N
P
p Re Tr Up (β ≥0, γ := β/N2), the partition function is Z2+1(µu, µd, µs) :=
R
det Du(U; µu) det Dd(U; µd) det Ds(U; µs) e−SW (U) Q
e dHaar(Ue) (and analogously Z1+1(µu, µs) for
(1 + 1) flavors). Define the configuration-wise chiral condensate, quark-number density, connected
susceptibility, and µ = 0 flavor susceptibilities (f, g ∈{u, d, s}):
Σ(U; mf) :=
1
NV Tr Gf(U),
nf(U) :=
1
NV Tr
ND(U)Gf(U)

,
χconn
f
(U) :=
1
NV Tr
DDGf −NDGfNDGf

,
χfg :=
1
NV
∂2 ln Z
∂µf∂µg


µ=0
.
(3)


BARYON–STRANGENESS CORRELATION CBS BOUNDS
3
With baryon and strangeness chemical potentials (µB, µS) entering via µu = µd = 1
3µB and µs =
1
3µB −µS (for (2 + 1) flavors; omit µd for (1 + 1) flavors), χBS :=
1
NV ∂µB∂µS ln Z


0 and χS :=
1
NV ∂2
µS ln Z


0.
Theorem 2.1 (All-coupling CBS representation, SU(2) locking, and degenerate ceiling). Let D ≥1,
N ≥2, Ns, Nτ ≥4 even, β ≥0, and mu, ms > 0.
(1) (Exact fluctuation representation of CBS.) In (2+1)-flavor lattice QCD (whenever χss̸ = 0,
with all susceptibilities evaluated in the corresponding Z2+1 or Z1+1 ensemble),
χBS = −1
3
χss+2χus

,
χS = χss,
C(2+1)
BS
= 1+2χus
χss
= 1−
2NV

(Im nu)(Im ns)

QCD
χss
, (4)
while in (1 + 1)-flavor lattice QCD, C(1+1)
BS
= 1 + χus
χss = 1 −NV ⟨(Im nu)(Im ns)⟩QCD
χss
.
(2) (Exact SU(2) and static-magnetic locking to CBS ≡1.)
If N = 2, then nf(U) ≡0
for every U ∈SU(2)|E|, so χSU(2)
us
≡0 and CSU(2)
BS
≡1 identically across all D ≥1,
β ≥0, and mu, ms > 0 (whenever χss̸ = 0). Likewise, over any ensemble of static purely
spatial backgrounds U = (Usp, IN) (Uµ(xsp, xD) = Uµ(xsp) for µ < D and UD ≡IN),
nf(Usp, IN) = 0 pointwise and CBS ≡1.
(3) (Unconditional degenerate Nf = 3 ceiling and Cauchy–Schwarz envelope.) On the degen-
erate locus mu = md = ms = m (whenever χss > 0),
C(2+1)
BS
(m, m) = 1 −
2NV

(Im nu)2
QCD
χss
≤1
(5)
unconditionally at every β ≥0 and N ≥2. For general mu, ms > 0 with χss > 0,


C(2+1)
BS
−1


 ≤
2
χss
q⟨χconn
u
⟩QCD −χuu
⟨χconn
s
⟩QCD −χss

≤2NV D6
χss m4um4s
.
(6)
Proof. (1) By the chain rule on µu = µd = 1
3µB and µs = 1
3µB −µS, ∂µS = −∂µs and ∂µB =
1
3(∂µu +∂µd +∂µs), so χS = χss and χBS = −1
3(χus +χds +χss) = −1
3(χss +2χus) by u ↔d isospin
degeneracy. Because ϵNDϵ = −ND, N †
D = ND, and ϵGfϵ = G†
f, we have nf(U) ∈iR; charge
conjugation U 7→U gives ⟨nf⟩QCD = 0, so χus = NV ⟨nuns⟩QCD = −NV ⟨(Im nu)(Im ns)⟩QCD and
χff = ⟨χconn
f
⟩QCD −NV ⟨(Im nf)2⟩QCD, proving (4).
(2) For N = 2, τ2Ueτ2 = Ue implies nf(U) = nf(U); combined with nf(U) ∈iR, nf(U) ≡0, so
χus ≡0 and CSU(2)
BS
≡1. For static purely spatial U = (Usp, IN), the unitary staggered reflection
(Pψ)(xsp, xD) := (−1)xDψ(xsp, Nτ −1 −xD) satisfies PTµP −1 = Tµ (µ < D), PTDP −1 = −T †
D,
hence PDfP −1 = Df and PNDP −1 = −ND, forcing nf(Usp, IN) = 0.
(3) Setting mu = ms in (4) gives (5). Cauchy–Schwarz on L2(dµQCD) gives


χus


 ≤
q
NV ⟨(Im nu)2⟩QCD
q
NV ⟨(Im ns)2⟩QCD =
q⟨χconn
u
⟩QCD −χuu
⟨χconn
s
⟩QCD −χss

,
while nf(U) = −
1
m2
fNV Tr(NDD3
hopMf) (using Tr(NDMf) = Tr(NDDhop) = 0 for Nτ ≥4) gives
|nf(U)| ≤D3/m4
f, yielding (6).
□
3. Exact 1D SU(3) Rational CBS Crossover and Flavor-Number Sign Split
On the 1D anti-periodic ring TNτ (Nτ ≥4 even, Dsp ≡0, SW ≡0) with color group SU(3), set
cf := cosh(Nτ arcsinh mf) = TNτ/2(1 + 2m2
f) ≥1 (cf ∈Q for mf ∈Q≥0).
Theorem 3.1 (Exact 1D SU(3) rational CBS formulas, chiral crossing, and heavy-strange sign
split). Let Nτ ≥4 be even and mu, ms ≥0 (so cu, cs ≥1).


4
LLUÍS ERIKSSON
(1) (Exact partition-function cancellation and rational CBS formulas.) In both (1+1)- and (2+
1)-flavor 1D SU(3) QCD, the partition functions cancel identically, yielding C(1+1)
BS
(cu, cs) =
1 + N(1+1)
us
N(1+1)
ss
and C(2+1)
BS
(cu, cs) = 1 + 2N(2+1)
us
N(2+1)
ss
, where
16N(1+1)
ss
= (8c2
u + 4cu −2)(c2
s + 2cs) + 36c3
u −2c2
u −19cu + 10 ≥55 > 0,
16N(1+1)
us
= −(8c2
u −8cu −2)(c2
s −cs) + 2c2
u −2cu −1,
(7)
256N(2+1)
ss
= (256c5
u + 192c4
u −64c3
u + 48c2
u + 64cu −20)(c2
s + 2cs)
+ 576c6
u −64c5
u −320c4
u + 640c3
u + 100c2
u −244cu + 83 ≥2199 > 0,
256N(2+1)
us
= (−128c5
u + 192c4
u + 32c3
u −96c2
u + 16cu + 4)(c2
s −cs)
+ 32c5
u −32c4
u −32c3
u + 16c2
u + 2cu −1.
(8)
(2) (Strict chiral-light monotonicity, exact crossing at cs = 3
2, and degenerate Nf = 3 suppres-
sion.) At cu = 1 (mu = 0),
C(2+1)
BS
(1, cs) = 3(172c2
s + 304cs + 247)
476c2s + 952cs + 771
(9)
is strictly increasing on [1, ∞) from C(2+1)
BS
(1, 1) =
723
733 < 1, crosses unity at the exact
rational point C(2+1)
BS
(1, 3
2) = 1, and approaches 129
119 > 1 as cs →∞. On the degenerate
diagonal cu = cs = c ≥1,
C(2+1)
BS
(c, c) =
3(640c6 −240c4 + 320c3 + 72c2 −96c + 27)
256c7 + 1280c6 + 256c5 −400c4 + 800c3 + 208c2 −284c + 83 ∈(0, 1)
(10)
strictly for all c ≥1, with heavy-quark kaon suppression C(2+1)
BS
(c, c) ∼15
2 c−1 →0.
(3) (Heavy-strange rational limits and flavor-number sign split.) As cs →∞at fixed cu ≥1,
lim
cs→∞C(1+1)
BS
(cu, cs) =
6cu
4c2u + 2cu −1,
lim
cs→∞C(2+1)
BS
(cu, cs) =
3(48c4
u −12c2
u + 8cu −1)
64c5u + 48c4u −16c3u + 12c2u + 16cu −5.
(11)
The (1+1)-flavor limit crosses unity at c(1+1)
u
= 1+
√
2
2
≈1.207107, whereas the (2+1)-flavor
limit crosses unity at the unique real root c∗
u ≈1.325547 of 8c3
u −4c2
u −8cu −1 = 0, since
the c2
s coeﬀicient of 256N(2+1)
us
factors as −4(2cu −1)2(8c3
u −4c2
u −8cu −1). Consequently,
on the open flavor-number sign-split window cu ∈( 1+
√
2
2
, c∗
u) (e.g., cu = 5
4), (2 + 1)-flavor
QCD exhibits baryon enhancement (C(2+1)
BS
> 1) while (1 + 1)-flavor QCD is already kaon-
suppressed (C(1+1)
BS
< 1).
Proof. (1) In temporal gauge with Polyakov loop W ∈SU(3) having eigenvalues {z1, z2, z3 =
(z1z2)−1} on |za| = 1, the 1D anti-periodic determinant identity [10] expands as
23(Nτ−1) det Df(W; µf) =
3
Y
a=1

cf + zaeNτµf + z−1
a e−Nτµf
2

= f0(z; cf) + (Nτµf)f1(z; cf) + (Nτµf)2
2
f2(z; cf) + O(µ3
f).
Extracting the Laurent constant term [z0
1z0
2] against the SU(3) Weyl density W3(z1, z2) = 1
6
Q
a<b(za−
zb)(z−1
a
−z−1
b ) yields χss = Nτ
3
Nss
Z
and χus = Nτ
3
Nus
Z , so Z and Nτ
3 cancel identically in CBS. Com-
puting N(1+1)
ss
= [z0
1z0
2](f0(cu)f2(cs)W3), N(1+1)
us
= [z0
1z0
2](f1(cu)f1(cs)W3), N(2+1)
ss
= [z0
1z0
2](f0(cu)2f2(cs)W3),


BARYON–STRANGENESS CORRELATION CBS BOUNDS
5
and N(2+1)
us
= [z0
1z0
2](f1(cu)f0(cu)f1(cs)W3) yields (7)–(8). Substituting cu = 1 + x and cs = 1 + y
(x, y ≥0), direct expansion shows that every monomial coeﬀicient of 16N(1+1)
ss
(1 + x, 1 + y) is at
least 8 (constant term 55) and every monomial coeﬀicient of 256N(2+1)
ss
(1 + x, 1 + y) is at least 256
(constant term 2199), proving strict positivity of both denominators everywhere on cu, cs ≥1.
(2) Setting cu = 1 in (8) gives (9), with exact derivative
d
dcs
C(2+1)
BS
(1, cs) = 120(476c2
s + 752cs −19)
(476c2s + 952cs + 771)2 > 0
(∀cs ≥1),
since 476c2
s +752cs−19 ≥1209 > 0. Evaluating at cs = 1, 3
2, ∞gives 723
733, 1, 129
119. Setting cu = cs = c
gives (10): substituting c = 1 + x (x ≥0) makes every coeﬀicient of the numerator ≥1920 > 0,
proving C(2+1)
BS
(c, c) > 0. Moreover, −N(2+1)
us
(c, c) =
R
SU(3) |f1(z; c)|2f0(z; c) dW > 0 strictly (at
z1 = z2 = z3 = e2πi/3, f0 = (c −1
2)3 ≥
1
8 > 0 and |f1| =
3
√
3
2 (c −1
2)2 ≥
3
√
3
8
> 0, so the
integrand is strictly positive on an open neighborhood where W3 > 0 almost everywhere), proving
C(2+1)
BS
(c, c) < 1 strictly for all c ≥1.
(3) Taking ratios of the c2
s leading coeﬀicients in (7)–(8) yields (11). For p(cu) := 8c3
u−4c2
u−8cu−1,
one has p′(cu) = 8(3c2
u −cu −1) ≥8 > 0 on [1, ∞), with p(1) = −5, p( 5
4) = −13
8 < 0, and
p( 3
2) = +5 > 0; thus its unique root on [1, ∞) satisfies c∗
u ∈( 5
4, 3
2) (c∗
u ≈1.325547 >
1+
√
2
2
),
establishing the flavor-number sign-split window.
□
4. 4D Dynamical (2 + 1)-Flavor Bakry–Émery Bounds
Equip SU(N)|E| in D = 4 (Ns, Nτ ≥4 even) with the bi-invariant Hilbert–Schmidt metric
⟨X, Y ⟩HS := Tr(X†Y ) on su(N) (RicHS = N
2 I). For (2+1) dynamical staggered flavors (mu, mu, ms)
and Wilson coupling γ := β/N2 ≥0, define the (2 + 1)-flavor Bakry–Émery curvature floor and
gradient ceilings:
κ2+1
QCD(N, mu, ms, γ) := N
1
2 −24γ

−mu + 1
m2u
−ms + 1
2m2s
,
Bn(m) :=
2176
m4(m2 + 16)2 ,
B∗
Σ(m) := min

27
128m4 , 1024(m2 + 8)2
m6(m2 + 16)4

.
(12)
Theorem 4.1 (4D dynamical (2 + 1)-flavor Bakry–Émery CBS and O(m−10) ∆Σus bounds). Let
D = 4, N ≥2, Ns, Nτ ≥4 even, β ≥0, and mu, ms > 0. Setting S2+1
F
(U) := −2 ln det Du(U) −
ln det Ds(U) and ∆Σus(U) := Σ(U; mu)−Σ(U; ms), one has RicHS + HessHS(SW +S2+1
F
) ⪰κ2+1
QCD I.
Whenever κ2+1
QCD > 0:
(1) (Volume-independent O(m−4
u m−4
s ) baryon–strangeness deviation and O(m−8
s ) strangeness
gap.)


−3χBS −χss


 = 2


χus


 ≤
4352
κ2+1
QCD m2um2s(m2u + 16)(m2s + 16),
(13)
0 ≤

χconn
s

QCD −χss ≤
2176
κ2+1
QCD m4s(m2s + 16)2 .
(14)
Whenever χss > 0, dividing (13) by χss yields the conditional locking bound |C(2+1)
BS
−1| ≤
4352
κ2+1
QCD χss m2um2s(m2u+16)(m2s+16) (Theorem 4.1 bounds | −3χBS −χss| directly without assuming
an explicit lower bound on χss).


6
LLUÍS ERIKSSON
(2) (O(m−10) midpoint-cancellation variance and Herbst concentration for ∆Σus.)
Setting
B∗
∆Σ(mu, ms) := 2
B∗
Σ(mu) + B∗
Σ(ms)

, for every δ > 0,
NV VarQCD
∆Σus

≤B∗
∆Σ(mu, ms)
κ2+1
QCD
,
µQCD


∆Σus −⟨∆Σus⟩


 ≥δ

≤2 exp
 
−
κ2+1
QCD
2B∗
∆Σ(mu, ms)NV δ2
!
.
(15)
Proof. Each 4D plaquette p = (e1, e2, e3, e4) satisfies


HessHS(−Re Tr Up)(η, η)


 ≤
 4
X
i=1
∥ηei∥HS
!2
≤4
4
X
i=1
∥ηei∥2
HS,
giving | HessHS SW (η, η)| ≤24γN∥η∥2
HS (6 plaquettes per link). For each flavor f, since (mfMf)(x+
ˆµ, x) = 0 by ϵ-parity,


Gf(x+ˆµ, x)


op =


(−DhopMf)(x+ˆµ, x)


op ≤
1
2mf
,


HessHS(−ln det Df)(η, η)


 ≤mf + 1
2m2
f
∥η∥2
HS;
summing over two light flavors and one strange flavor yields κ2+1
QCD.
(1) Writing Gf = Gf,+ + Gf,−(Gf,+ = mfMf, Gf,−= −DhopMf) and adding
1
m2
fNV times the
differentiated exact identity d[Tr(N4Dhop)][η] = 0 cancels all O(m−1
f ) and O(m−2
f ) terms of dnf[η]
under ϵ-parity. Splitting η = (ηsp, ηtmp) orthogonally and using ∥N4∥2
HS = 1
2NV , ∥Dhop∥2
HS =
2NV , ∥dD[η]∥2
HS = 1
2∥η∥2
HS, and supu∈[0,16]
u
(m2
f+u)2 ≤
16
m2
f(m2
f+16) (∀mf > 0) yields spatial bound
24
m2
f(m2
f+16)
√
NV and temporal bound
24+16
m2
f(m2
f+16)
√
NV , hence ∥∇HS Im nf∥2
HS ≤
242+402
m4
f(m2
f+16)2NV
=
Bn(mf)
NV
. By Bakry–Émery Poincaré [1, 2] (⟨Im nf⟩QCD = 0), NV ⟨(Im nf)2⟩QCD ≤Bn(mf)/κ2+1
QCD,
giving (14) via ⟨χconn
s
⟩−χss = NV ⟨(Im ns)2⟩QCD and (13) via Cauchy–Schwarz:
2


χus


 ≤2
q
NV ⟨(Im nu)2⟩QCD
q
NV ⟨(Im ns)2⟩QCD.
(2) For each flavor f, ϵ-parity kills the even part of G2
f in dΣ(U; mf)[η] = −1
NV Tr(G2
f dD[η]) =
2mf
NV Tr(DhopM2
f dD[η]). Because Ns, Nτ ≥4, Tr(D2
hop) ≡−2NV is gauge-invariant, so Tr(Dhop dD[η]) =
0. Subtracting c0 = 0 (where maxu≥0
u
(m2
f+u)4 =
27
256m6
f at u = m2
f/3 yields
27
128m4
f ) or the spectral
midpoint cmid(mf) := 1
2(m−4
f
+ (m2
f + 16)−2) and applying Cauchy–Schwarz with ∥dD[η]∥2
HS =
1
2∥η∥2
HS and Tr(−D2
hop) = 2NV gives ∥∇HSΣ(U; mf)∥2
HS ≤
B∗
Σ(mf)
NV
.
By ∥a −b∥2 ≤2∥a∥2 +
2∥b∥2, ∥∇HS∆Σus∥2
HS ≤B∗
∆Σ(mu,ms)
NV
; Bakry–Émery Poincaré and Herbst inequalities then estab-
lish (15).
□
5. Certified 140-Digit Benchmarks and Diagnostics
All 24 benchmark rows across Tables 1–3 are exact rational numbers computed via fractions.Fraction
and cross-checked in true 140-digit interval arithmetic (mpmath.iv at 140 decimal digits, zero black-
box special functions, zero quadrature, exact integer outward rounding). In Table 3, the sharpening
gain compares the O(m−10) midpoint variance ceiling B∗
∆Σ/κ2+1
QCD against the classic un-cancelled
O(m−4) bound (m−4
u
+ m−4
s )/κ2+1
QCD.


BARYON–STRANGENESS CORRELATION CBS BOUNDS
7
Table 1. Certified exact rational 1D SU(3) (2 + 1)-flavor vs. (1 + 1)-flavor
CBS benchmarks (Theorem 3.1(1)–(2)).
Row 2 hits the exact rational crossing
C(2+1)
BS
(1, 3
2) = 1; Rows 3–5 exhibit baryon enhancement (CBS > 1); Rows 6–8 con-
firm unconditional degenerate Nf = 3 kaon suppression (CBS < 1).
Row
(mu, ms, Nτ) or (cu, cs)
C(2+1)
BS
C(1+1)
BS
Regime
1
(0, 0, 4)
[0.986357, 0.986358]
[0.981818, 0.981819]
kaon (< 1)
2
c = (1, 3/2)
[1.000000, 1.000000]
[1.006451, 1.006452]
exact (= 1)
3
(0, 1/2, 4)
[1.032212, 1.032213]
[1.075862, 1.075863]
baryon (> 1)
4
(0, 1, 4)
[1.070217, 1.070218]
[1.166820, 1.166821]
baryon (> 1)
5
(1/10, 1, 4)
[1.057296, 1.057297]
[1.092898, 1.092899]
baryon (> 1)
6
(1/4, 1/4, 4)
[0.994599, 0.994600]
[0.986736, 0.986737]
kaon (< 1)
7
(1/2, 1/2, 4)
[0.842807, 0.842808]
[0.838407, 0.838408]
kaon (< 1)
8
(1, 1, 4)
[0.339667, 0.339668]
[0.374215, 0.374216]
kaon (< 1)
9
(1/2, 1, 4)
[0.609540, 0.609541]
[0.500452, 0.500453]
kaon (< 1)
10
(1/2, 1, 6)
[0.254946, 0.254947]
[0.186470, 0.186471]
kaon (< 1)
Table 2. Certified exact rational heavy-strange limits limcs→∞CBS(cu, cs) (The-
orem 3.1(3)).
Row 3 (cu = 5/4) lies inside the flavor-number sign-split window
( 1+
√
2
2
, c∗
u), where C(2+1)
BS
> 1 while C(1+1)
BS
< 1.
Row
cu
limcs→∞C(2+1)
BS
limcs→∞C(1+1)
BS
Comparison
1
1
[1.084033, 1.084034]
[1.200000, 1.200000]
both > 1
2
11/10
[1.064166, 1.064167]
[1.092715, 1.092716]
both > 1
3
5/4
[1.023214, 1.023215]
[0.967741, 0.967742]
split (> 1 vs. < 1)
4
3/2
[0.944521, 0.944522]
[0.818181, 0.818182]
both < 1
5
2
[0.798045, 0.798046]
[0.631578, 0.631579]
both < 1
6
5
[0.390660, 0.390661]
[0.275229, 0.275230]
both < 1
Table 3. Certified 4D dynamical (2 + 1)-flavor Bakry–Émery bounds (Theo-
rem 4.1): baryon–strangeness deviation | −3χBS −χss|, disconnected strangeness
gap ⟨χconn
s
⟩−χss, O(m−10) midpoint ∆Σus variance ceiling, and sharpening gain
over the classic O(m−4) variance bound. For Row 8 (SU(2)), both −3χBS −χss ≡0
and ⟨χconn
s
⟩−χss ≡0 already hold identically by Theorem 2.1(1)–(2), so the non-
trivial content is κ2+1
QCD and NV Var(∆Σus).
Row
(N, mu, ms, γ)
κ2+1
QCD ≥
| −3χBS −χss| ≤
⟨χconn
s
⟩−χss ≤
NV Var(∆Σus) ≤
Gain ≥
1
(3, 4, 4, 1/200)
0.671250
2.474 × 10−2
1.237 × 10−2
8.184 × 10−4
14.2×
2
(3, 4, 6, 1/200)
0.730277
6.218 × 10−3
8.503 × 10−4
3.921 × 10−4
16.3×
3
(3, 4, 8, 1/200)
0.757187
2.193 × 10−3
1.097 × 10−4
3.641 × 10−4
15.0×
4
(3, 6, 8, 1/200)
0.875243
5.188 × 10−4
9.484 × 10−5
1.441 × 10−5
80.5×
5
(3, 6, 12, 1/200)
0.900416
1.121 × 10−4
4.553 × 10−6
1.294 × 10−5
70.3×
6
(3, 8, 12, 1/100)
0.594236
6.209 × 10−5
6.899 × 10−6
1.705 × 10−6
288.6×
7
(3, 10, 12, 1/100)
0.624861
2.606 × 10−5
6.561 × 10−6
2.499 × 10−7
949.4×
8
(2, 6, 8, 1/100)
0.255243
1.779 × 10−3
3.253 × 10−4
4.942 × 10−5
80.5×


8
LLUÍS ERIKSSON
cs
C(2+1)
BS
1
2
3
4
5
6
0.8
0.9
1.0
1.1
129
119
cu = 1
cu = 5/4
cu = 2
(a) 1D SU(3) C(2+1)
BS
(cu, cs)
cu
CBS(cu, ∞)
1.0
1.5
2.0
2.5
3.0
0.5
0.75
1.0
1.25
(2 + 1)-flavor
(1 + 1)-flavor
(b) Heavy-strange limit cs →∞
Figure 1. Exact 1D SU(3) baryon–strangeness correlation CBS from Theorem 3.1.
(a) C(2+1)
BS
(cu, cs) vs. cs: at chiral light quarks cu = 1 (solid blue), C(2+1)
BS
rises
monotonically across the exact rational crossing C(2+1)
BS
(1, 3
2) = 1 (black dot) toward
129
119 (dotted asymptote). (b) Heavy-strange limit cs →∞comparing (2 + 1)-flavor
(solid blue) and (1 + 1)-flavor (dashed red): the shaded band cu ∈( 1+
√
2
2
, c∗
u) (c∗
u ≈
1.325547) marks the flavor-number sign split where C(2+1)
BS
> 1 while C(1+1)
BS
< 1.
6. Reproducibility, Independent Verification, and Physical Scope
(1) Exact rational and 140-digit certification: All verification scripts, data, and Lean cer-
tificates are archived at AIRR record ARR-2026-2JQ1YSQGSX8QK972. Running certify_cbs.py
regenerates certs_cbs.json (all 24 rows of Tables 1–3) via exact rational arithmetic
(fractions.Fraction) and true 140-digit interval arithmetic (mpmath.iv at 140 decimal
digits, zero special functions, zero quadrature, exact integer outward rounding).
(2) Independent 4/4 numerical and 3D finite-difference verification: Running pytest
-q on test_cbs.py passes all 4/4 tests: (i) 40,000-sample SU(3) Haar Monte Carlo verifying
both (2 + 1)- and (1 + 1)-flavor CBS benchmarks; (ii) exact verification of C(2+1)
BS
(1, 3
2) = 1,
C(2+1)
BS
(1, 1) = 723
733, the heavy-strange limits 129
119 and 6
5, and the cu = 5
4 flavor-number sign
split; (iii) random 3D 43 SU(2) verification of |nf(U)| < 10−14 (CBS ≡1) and the O(m−10)
midpoint gradient ceiling on ∆Σus; and (iv) independent 100-digit recomputation of all 24
rows.
(3) Standalone zero-axiom Lean 4.36.0 checking: Running generate_lean.py and lean
-DwarningAsError=true on BaryonStrangenessCbsCerts.lean passes with 0 warnings,
0 sorry, and 0 axioms across all 4 theorems (#print axioms reports does not depend
on any axioms for every theorem). Formalization boundary: Lean mechanically verifies
all 24 exported discrete inequalities via definitional reflection (rfl), whereas the analytic
derivations of Theorems 2.1–4.1 are proved in Sections 2–4.
(4) Physical scope boundaries: Theorem 2.1 holds at every β ≥0 and D ≥1 for unrooted
staggered quarks. Theorem 3.1 treats 1D SU(3) lattice QCD (no spatial dynamics or pla-
quette coupling), isolating color-singlet Polyakov-loop confinement. Theorem 4.1 requires
the strong-coupling heavy-quark condition κ2+1
QCD > 0; extending quantitative CBS bounds
into the weak-coupling 4D continuum crossover [3, 4] remains open.
References
[1] D. Bakry and M. Émery. Diffusions hypercontractives. Séminaire de Probabilités XIX, 1123:177–206, 1985.


BARYON–STRANGENESS CORRELATION CBS BOUNDS
9
[2] D. Bakry, I. Gentil, and M. Ledoux. Analysis and Geometry of Markov Diffusion Operators. Springer, 2014.
[3] A. Bazavov et al. Fluctuations and correlations of net baryon number, electric charge, and strangeness: A
comparison of lattice QCD results with the hadron resonance gas model. Physical Review D, 86:034509, 2012.
[4] R. Bellwied et al. Fluctuations and correlations in high temperature QCD. Physical Review D, 92:114505, 2015.
[5] N. Bilić and K. Demeterfi. One-dimensional QCD with finite chemical potential. Physics Letters B, 212(1):83–87,
1988.
[6] R. V. Gavai and S. Gupta. Fluctuations, strangeness and quasi-quarks in heavy-ion collisions from lattice QCD.
Physical Review D, 73:014004, 2006.
[7] P. Hasenfratz and F. Karsch. Chemical potential on the lattice. Physics Letters B, 125(4):308–310, 1983.
[8] V. Koch, A. Majumder, and J. Randrup. Baryon-strangeness correlations: A diagnostic of strongly interacting
matter. Physical Review Letters, 95:182301, 2005.
[9] J. Kogut and L. Susskind. Hamiltonian formulation of Wilson’s lattice gauge theories. Physical Review D,
11(2):395–408, 1975.
[10] L. Ravagli and J. J. M. Verbaarschot. QCD in one dimension at nonzero chemical potential. Physical Review D,
76:054506, 2007.
[11] K. G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science/papers/ARR-2026-2JQ1YSQGSX8QK972/
