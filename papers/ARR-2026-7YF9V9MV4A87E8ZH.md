# Exponential Slowing Down Without Topology: Exact Harmonic-Potential Fisher-Harmonic-Mean Lower Bounds, All-Rank U(N) Open-Box Barriers, and Thermodynamic-Limit T_L^2 Freezing in 2D Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7YF9V9MV4A87E8ZH/](https://airr.science/papers/ARR-2026-7YF9V9MV4A87E8ZH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7YF9V9MV4A87E8ZH/ARR-2026-7YF9V9MV4A87E8ZH-v1.pdf](https://airr.science/papers/ARR-2026-7YF9V9MV4A87E8ZH/ARR-2026-7YF9V9MV4A87E8ZH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7YF9V9MV4A87E8ZH` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Functional analysis, Differential geometry
- **Keywords:** Lattice Yang-Mills theory, Logarithmic Sobolev inequality, Poincare inequality, Open box, Harmonic potential, Fisher information, Unitary group, Thermodynamic limit, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.75/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267yf9v9mv4a87e8zh.v1](https://n2t.net/ark:/77985/a1arr20267yf9v9mv4a87e8zh.v1)

## How to Cite

> Lluis Eriksson (2026). Exponential Slowing Down Without Topology: Exact Harmonic-Potential Fisher-Harmonic-Mean Lower Bounds, All-Rank U(N) Open-Box Barriers, and Thermodynamic-Limit T_L^2 Freezing in 2D Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-7YF9V9MV4A87E8ZH (v1). https://airr.science/papers/ARR-2026-7YF9V9MV4A87E8ZH/

```bibtex
@article{arr_2026_7yf9v9mv4a87e8zh,
  author  = {Lluis Eriksson},
  title   = {{Exponential Slowing Down Without Topology: Exact Harmonic-Potential Fisher-Harmonic-Mean Lower Bounds, All-Rank U(N) Open-Box Barriers, and Thermodynamic-Limit T_L^2 Freezing in 2D Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7YF9V9MV4A87E8ZH (v1)},
  url     = {https://airr.science/papers/ARR-2026-7YF9V9MV4A87E8ZH/},
}
```

## Abstract

Prior exponential-in-beta lower bounds for logarithmic Sobolev (LSI) and Poincare constants in two-dimensional lattice Yang-Mills theory relied on topological sectors on periodic tori T_L^2 = (Z/LZ)^2, leaving open whether simply connected open boxes Lambda_L = {0,...,L}^2 - whose plaquette holonomies are strictly i.i.d. with zero topological constraints - exhibit polynomial or exponential volume-uniform coupling growth. We resolve this question across every non-semisimple compact connected matrix Lie group G subset U(d) (every G admitting a nontrivial continuous character chi: G -> U(1), including U(N) for all N >= 1) by introducing the smooth (C^infty; real-analytic when w is) periodic harmonic potential h_w(theta):= theta - kappa(w) * int_0^theta w(s)^{-1} ds on U(1), where kappa(w):= (E_Haar[w^{-1}])^{-1} is the harmonic mean of the single-plaquette density w. Pairing h_w with an exact integration-by-parts Cramer-Rao inequality E_w[h_w^2] >= (1 - kappa(w))^2 / I(w) and a constant-1 central Fisher-information data-processing bound ||xi_chi||_{g_HS}^2 * I(w_chi) <= beta (valid for both Wilson and heat-kernel actions) yields the universal open-box lower bound C_LS^{inv}(mu_{Lambda_L, G, w_G}) >= C_P^{inv}(mu_{Lambda_L, G, w_G}) >= (1 - kappa(w_chi)) / (beta * [8*(1 - kappa(w_chi))*sin^2(pi/(2*(L+1))) + 4*kappa(w_chi)]) for every L >= 1 and beta > 0. Four unconditional, self-contained results follow: (1) For Wilson U(1), where kappa(w_beta) = I_0(beta)^{-2} and I(w_beta) = beta*I_1(beta)/I_0(beta) identically, we obtain an all-beta > 0 closed-form lower bound establishing a two-sided sub-critical open-box law (L+1)^2/(30*beta) <= C_P^{inv}(mu_{Lambda_L, U(1), beta}) <= pi^2*(L+1)^2/(8*beta) (constant ratio < 38) across 1 <= L <= (1/2)*I_0(beta), an exponential lower bound >= (1/200)*beta^{-2}*e^{2*beta} for all L >= I_0(beta) (~ (1/(8*pi))*beta^{-2}*e^{2*beta} as L -> infty), and an exponential onset-scale separation L_onset^Lambda(beta) = Theta(beta^{-1/2}*e^beta) versus L_onset^T(beta) = O(sqrt(beta)) against T_L^2. (2) For every non-abelian U(N) (N >= 1) on Lambda_L, an exact Lagrange-multiplier identity max_{det U = e^{i*theta}} Re Tr(U) = N*cos(theta/N) and explicit Weyl-integration lower bound yield liminf_{L->infty} C_LS^{inv}(mu_{Lambda_L, U(N), beta}) >= c_N^{Wil}*beta^{-(N^2/2+2)}*e^{Delta_N^{Wil}*beta} with Delta_N^{Wil} = 2*N*sin^2(pi/(2*N)) (sharpened explicitly to (1/600)*beta^{-4}*e^{2*beta} for U(2), beta >= 6). (3) For the heat-kernel (Villain) action on U(N) (N >= 1) on Lambda_L, the exact pushforward det_*(p_{1/(2*beta)}^{U(N)}) = p_{N/(2*beta)}^{U(1)} yields the fully explicit all-rank bound liminf_{L->infty} C_LS^{inv} >= (1/450)*N^{3/2}*beta^{-5/2}*e^{(pi^2/(2*N))*beta} (beta >= 2*N), with lower-bound barrier ratio Delta_1^{HK}/Delta_1^{Wil} = pi^2/4 > 2.467 and Delta_N^{HK}/Delta_N^{Wil} -> 1 as N -> infty. (4) On periodic tori T_L^2, the global cutoff-free observable F(U) = sum_{q in P(T_L^2)} h_w(theta_q) establishes all-volume thermodynamic-limit freezing for every L >= ceil(6*sqrt(beta)) up to L -> infty for both Wilson and heat-kernel U(1). Combined with the archival linear-exponent upper bound of Eriksson (2026), these lower bounds also conditionally yield two-sided Theta(beta) growth laws on Lambda_L for every U(N). Machine-verified discrete algebraic and incidence identities (24 pure-Init Lean 4.36.0 theorems, 0 sorryAx/Classical.choice/ofReduceBool) and 50-digit outward-rounded mpmath.iv interval certificates (576 total checks: 494 exact Fraction/int + 45 analytic all-beta load-bearing + 12 diagnostic interval + 25 AST/Lean checks, AST_AUDIT=(0,0,0), 7/7 pytest -W error) are archived in the companion MIT repository.

## Full Text

AIRR.SCIENCE · ARR-2026-7YF9V9MV4A87E8ZH v1 [Mathematical physics] 12 Dec 2026

Exponential Slowing Down Without Topology:
Exact Harmonic-Potential Fisher–Harmonic-Mean
Lower Bounds,
All-Rank U(N ) Open-Box Barriers, and
Thermodynamic-Limit T2L Freezing
in 2D Lattice Yang–Mills Theory
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 12, 2026

Abstract
Prior exponential-in-β lower bounds for logarithmic Sobolev (LSI) and Poincaré constants
in two-dimensional lattice Yang–Mills theory relied on topological sectors on periodic tori
T2L = (Z/LZ)2 , leaving open whether simply connected open boxes ΛL = {0, . . . , L}2 —whose
plaquette holonomies are strictly i.i.d. with zero topological constraints—exhibit polynomial or exponential volume-uniform coupling growth. We resolve this question across every non-semisimple compact connected matrix Lie group G ⊂ U(d) (every G admitting a
nontrivial continuous character χ : G → U(1), including U(N ) for all N ≥ 1) by introducing the smooth (C ∞ ; real-analytic when w is) periodic harmonic potential hw (θ) :=
Rθ
θ − κ(w) 0 w(s)−1 ds on U(1), where κ(w) := (EHaar [w−1 ])−1 is the harmonic mean of
the single-plaquette density w. Pairing hw with an exact integration-by-parts Cramér–Rao
inequality Ew [h2w ] ≥ (1 − κ(w))2 /I(w) and a constant-1 central Fisher-information dataprocessing bound ∥ξχ ∥2gHS I(wχ ) ≤ β (valid for both Wilson and heat-kernel actions) yields
the universal open-box lower bound
1 − κ(wχ )


π
β 8(1 − κ(wχ )) sin2 2(L+1)
+ 4κ(wχ )

inv
CLS
(µΛL ,G,wG ) ≥ CPinv (µΛL ,G,wG ) ≥

for every L ≥ 1 and β > 0. Four unconditional, self-contained results follow: (1) For
Wilson U(1), where κ(wβ ) = I0 (β)−2 and I(wβ ) = βI1 (β)/I0 (β) identically, we obtain
an all-β > 0 closed-form lower bound establishing a two-sided sub-critical open-box law
2
2
(L+1)2
≤ CPinv (µΛL ,U(1),β ) ≤ π (L+1)
(constant ratio < 38) across 1 ≤ L ≤ 21 I0 (β), an
30β
8β
1 −2 2β
1
−2 2β
β e as L → ∞), and
exponential lower bound ≥ 200 β e for all L ≥ I0 (β) (∼ 8π
√
Λ
−1/2 β
an exponential onset-scale separation Lonset (β) = Θ(β
e ) versus LTonset (β) = O( β)
against T2L . (2) For every non-abelian U(N ) (N ≥ 1) on ΛL , an exact Lagrange-multiplier
identity maxdet U =eiθ ℜTr(U ) = N cos(θ/N ) and explicit Weyl-integration lower bound yield
π
inv
−(N 2 /2+2) ∆Wil
) (sharpened
lim inf L→∞ CLS
(µΛL ,U(N ),β ) ≥ cWil
e N β with ∆Wil
= 2N sin2 ( 2N
N β
N
1
−4 2β
explicitly to 600 β e for U(2), β ≥ 6). (3) For the heat-kernel (Villain) action on U(N )
U(N )
U(1)
(N ≥ 1) on ΛL , the exact pushforward det∗ (p1/(2β) ) = pN/(2β) yields the fully explicit allπ2

2

1
inv
N 3/2 β −5/2 e 2N β (β ≥ 2N ), proving the π4 > 2.467 heatrank bound lim inf L→∞ CLS
≥ 450
kernel-versus-Wilson barrier chasm on open boxes with ∆HK
/∆Wil
NP
N → 1 as N → ∞. (4) On
2
periodic tori TL , the global cutoff-free observable F (U ) = q∈P (T2 ) hw (θq ) establishes allL
√
volume thermodynamic-limit freezing for every L ≥ ⌈6 β⌉ up to L → ∞ for both Wilson
and heat-kernel U(1). Combined with the archival linear-exponent upper bound of [4], these

1


lower bounds also conditionally yield two-sided Θ(β) growth laws on ΛL for every U(N ).
Discrete algebraic and incidence identities (24 pure-Init Lean 4.36.0 theorems) and 50-digit
outward-rounded mpmath.iv certificates (576 checks) are documented in Section 6.

Contents
1 Introduction and Main Results
1.1 Geometric Setup and Functional-Inequality Conventions . . . . . . . . . . . . . . .
1.2 Statements of the Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
4

2 Proof of Theorem 1.1: The Harmonic Potential and Central Fisher Data Processing
6
2.1 Construction and Exact Moment Identities for hw . . . . . . . . . . . . . . . . . . 6
2.2 Central Character Pushforward and Universal Constant-1 Fisher Bound . . . . . . 6
2.3 Proof of Theorem 1.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3 Proof of Theorem 1.2: Exact Wilson U(1) Phase Diagram

8

4 Proof of Theorem 1.3: All-Rank U(N ) Open-Box Laws and Wilson-vs.-HeatKernel Barrier Spectrum
9
5 Proof of Theorem 1.5: All-Volume Freezing on T2L

12

6 Formal Verification Boundary and Open Problems
14
6.1 Exact Scope of Machine Verification . . . . . . . . . . . . . . . . . . . . . . . . . . 14
6.2 Open Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15

1

Introduction and Main Results

Two-dimensional lattice Yang–Mills theory on a compact connected matrix Lie group G ⊂ U(d)
has recently served as a testing ground for volume-uniform logarithmic Sobolev inequalities
(LSI) across all couplings β ∈ R. Following the initial volume-uniform SU(N ) bounds of Piazza and Shen [6] (single-exponential-in-β 2 log(2 + |β|) on open boxes ΛL = {0, . . . , L}2 and
double-exponential on periodic tori T2L = (Z/LZ)2 ), archival work established universal single2
exponential linear-exponent upper bounds CLS (µΩL ,G,β ) ≤ exp((8d + 16
3 A0 (G))|β| + OG (log (2 +
2
|β|))) on both ΛL and TL (with certified exponents 35|β| for U(1), 70|β| for SU(2), and 78β
for SO(3)), together with matching exponential topological-freezing lower bounds ≥ cU(1) β −2 e2β
√
and ≥ cSO(3) β −3 e4β on periodic tori T2Lβ at the critical scale Lβ = ⌈6 β⌉ [2, 3, 4]. (We note
that [6] is an arXiv preprint and [2, 3, 4] are unrefereed archival records; every lower bound, the
sub-critical upper bound of Theorem 1.2(i), and the onset-scale separation of Theorem 1.2(iii)
proved in this paper are completely self-contained modulo classical published theorems, while the
conditional two-sided Θ(β) synthesis in Remark 1.4 combines our unconditional lower bounds
with the linear-exponent upper bound of [4].)
In all prior lower-bound constructions, exponential slowing down in β was driven by global
topology on T2L (π1 (T2L ) ̸= 0, H2 (T2L ; Z) = Z), via cut-locus smoothed topological-charge
or Stiefel–
√
Whitney parity observables supported on a single critical volume Lβ = ⌈6 β⌉ (where the cutlocus probability L2 e−2β stays small). On simply connected open boxes ΛL , axial gauge identifies
the joint distribution of the L2 plaquette holonomies (Wq )q∈P (ΛL ) with the exact i.i.d. product
√
2
measure wβ⊗L —there are no global constraints, no topological sectors, and at L = Lβ = ⌈6 β⌉
the open-box gauge-invariant constants grow only polynomially (CPinv = O(1) proved here in
inv = O(β) in [4]). This left two fundamental questions open:
Theorem 1.2(i), and CLS

2


(a) Does exponential slowing down persist on simply connected open boxes ΛL
inv (µ
as L → ∞? Or does the absence of topology force supL≥1 CLS
ΛL ,G,β ) to grow only
polynomially in β?
(b) Does exponential freezing on periodic tori T2L hold uniformly for all sufficiently
large volumes L ≥ L0 (β) up to the thermodynamic limit L → ∞? Cut-locus
Q
truncation tests q ψδ (θq ) break down once L2 ≳ e2β , leaving lim inf L→∞ CPinv (µT2 ,G,β )
L
unaddressed by naive cutoff observables.
We resolve both questions unconditionally via a single elementary cutoff-free construction:
the
R
smooth (C ∞ ; real-analytic whenever w is) periodic harmonic potential hw (θ) := θ−κ(w) 0θ w(s)−1 ds
on U(1). Because h′w (θ) = 1 − κ(w)/w(θ) differs from the constant 1 by a mean-κ(w) fluctuation
P
of exact variance κ(w)(1 − κ(w)), linear combinations F (U ) = q vq hw (arg χ(Wq (U ))) along the
πy
πx
lowest discrete Dirichlet eigenmode vq = sin( L+1
) sin( L+1
) on ΛL (or the constant mode vq ≡ 1
on T2L ) require no cut-locus smoothing whatsoever, yield closed-form bounds for every L ≥ 1
and β > 0, and reveal that exponential slowing down occurs even without topology across every
non-semisimple compact connected Lie group G (including U(N ) for every N ≥ 1), delayed on
−1/2 eβ ) rather than the torus bound
ΛL to the exponentially
large onset scale LΛ
onset (β) = Θ(β
√
LTonset (β) = O( β).

1.1

Geometric Setup and Functional-Inequality Conventions

Let G ⊂ U(d) be a compact connected matrix Lie group with Lie algebra g ⊂ u(d) equipped
with the bi-invariant Hilbert–Schmidt inner product gHS (X, Y ) := −Tr(XY ) and normalized
Haar probability measure dU . On ΩL ∈ {ΛL , T2L } (L ≥ 1), let E(ΩL ) be the set of oriented edges (|E(ΛL )| = 2L(L + 1), |E(T2L )| = 2L2 ; Lean open_box_edge_partition) and
P (ΩL ) the set of L2 unit plaquettes. Given any smooth strictly positive class-function prob−1 ) = w(U ) (in particular, the Wilson density
ability density w : G → (0, ∞) obeying w(U
R βℜTr(U )
G
−1
βℜTr(U
)
wβ (U ) := ZG (β) e
with ZG (β) := G e
dU , or the Laplace–Beltrami heat kernel
P
−λ
(λ)/(2β)
G
χλ (U ) with respect to dU ), the 2D lattice Yang–Mills
p1/(2β) (U ) = λ∈Gb(dim Vλ )e Cas
probability measure on G|E(ΩL )| is

µΩL ,G,w ( dU ) :=

1

Y

ZΩL ,G,w q∈P (Ω )

w Wq (U )


Y

dUe ,

(1)

e∈E(ΩL )

L

where Wq (U ) ∈ G is the counterclockwise boundary holonomy of plaquette q. (We write µΩL ,G,β
for Wilson wβG and µΩL ,G,HK,β for heat-kernel pG
1/(2β) .)
For a smooth probability measure µ on (G|E| , e∈E gHS ), we denote by CP (µ) and CLS (µ)
the optimal Poincaré and logarithmic Sobolev constants satisfying
L

Varµ (F ) ≤ CP (µ) Eµ ∥∇F ∥2gHS ,


Entµ (f ) ≤ 2 CLS (µ) Eµ ∥∇ f ∥2gHS


p


(2)

for all smooth F and all smooth f > 0, recalling the universal linearization inequality CP (µ) ≤
CLS (µ) (from f = (1+εF )2 , ε → 0). Restricting (2) to smooth gauge-invariant observables F, f ∈
C ∞ (G|E| ) (i.e., invariant under (Uxy ) 7→ (gx Uxy gy−1 ) for all (gx ) ∈ GV (ΩL ) ) defines CPinv (µ) ≤
inv (µ) and C inv (µ) ≤ C (µ), C inv (µ) ≤ C (µ). Note that every test function constructed
CLS
P
LS
P
LS
in this paper is a smooth function of the plaquette holonomies (Wq (U ))q∈P (ΩL ) (hence strictly
gauge-invariant).
For any smooth strictly positive even probability density w ∈ C ∞ (U(1); (0, ∞)) with respect
dθ
on U(1) = R/2πZ, define its harmonic mean κ(w) and Fisher
to normalized Haar measure 2π
information I(w) by
κ(w) :=


1
2π

dθ
−π w(θ)

Z π

−1

∈ (0, 1],

1
I(w) :=
2π

Z π
−π

By Cauchy–Schwarz, κ(w) < 1 and I(w) > 0 whenever w ̸≡ 1.
3

2

(log w)′ (θ) w(θ) dθ ∈ [0, ∞).
(3)


1.2

Statements of the Main Theorems

Theorem 1.1 (Universal Harmonic-Potential Fisher–Harmonic-Mean Lower Bound on Open
Boxes). Let G ⊂ U(d) be any compact connected matrix Lie group admitting a nontrivial continuous group homomorphism (character) χ : G → U(1) (equivalently, dim Z(G) ≥ 1), with
unique nonzero central differential vector ξχ ∈ z(g) defined by χ∗ (X) = i gHS (ξχ , X) (X ∈ g).
Let wG ∈ C ∞ (G; (0, ∞)) be any class-function probability density with wG (U −1 ) = wG (U ) whose
pushforward wχ := χ∗ wG on U(1) is non-constant (wχ ̸≡ 1). Then for every open-box side length
L ≥ 1:
inv
CLS
µΛL ,G,wG


≥ CPinv µΛL ,G,wG


≥

1 − κ(wχ )
h

π
∥ξχ ∥2gHS I(wχ ) 8 1 − κ(wχ ) sin2 2(L+1)
+ 4 κ(wχ )


i . (4)

Moreover, for both the Wilson density wG = wβG (β > 0) and the heat-kernel density wG = pG
1/(2β)
(β > 0), the central Fisher-information product obeys the universal constant-1 bound
∥ξχ ∥2gHS I(wχ ) ≤ β

(∀β > 0),

(5)

yielding in particular the thermodynamic-limit open-box lower bound
inv
lim inf CLS
µΛL ,G,wG


L→∞

≥ lim inf CPinv µΛL ,G,wG
L→∞


≥

1 − κ(wχ )
.
4 β κ(wχ )

(6)

Theorem 1.2 (Exact All-β Wilson U(1) Open-Box Bounds, Two-Sided Θ(L2 /β) Sub-Critical
Scaling, and Open-vs.-Torus Onset Separation). For 2D Wilson U(1) lattice Yang–Mills theory
U(1)
U(1)
on open boxes ΛL , κ(wβ ) = I0 (β)−2 and I(wβ ) = β I1 (β)/I0 (β) identically, so for every
L ≥ 1 and every β > 0:

inv
CLS
µΛL ,U(1),β

≥


CPinv µΛL ,U(1),β

≥

I0 (β) 1 − I0 (β)−2
h


π
β I1 (β) 8 1 − I0 (β)−2 sin2 2(L+1)
+ 4 I0 (β)−2


i.

(7)

Consequently, for all β ≥ 2:
(i) (Sharp two-sided Θ(L2 /β) sub-critical open-box scaling) The upper bound CPinv (µΛL ,U(1),β ) ≤
π 2 (L+1)2
8β

holds for every L ≥ 1 and β > 0; combined with (7), for every β ≥ 2 and every

1 ≤ L ≤ 21 I0 (β),


(L + 1)2
π 2 (L + 1)2
≤ CPinv µΛL ,U(1),β ≤
30 β
8β

(8)

2

(universal upper-to-lower constant ratio 30π
8 < 37.02 < 38).
(ii) (Unconditional exponential open-box lower bound without topology) For every L ≥ I0 (β)
and β ≥ 2,


1 −2 2β
inv
CLS
µΛL ,U(1),β ≥ CPinv µΛL ,U(1),β ≥
β e ,
(9)
200
and in the thermodynamic limit L → ∞ (for every β > 0),
I0 (β)3 1 − I0 (β)−2
≥
4 β I1 (β)

1 −2 2β
β e .
8π
(10)
(iii) (Exponential onset-scale separation between T2L and ΛL ) For Ω ∈ {Λ, T2 } and threshold
1
c0 := 200
, define the exponential-onset lattice size

inv
lim inf CLS
µΛL ,U(1),β
L→∞

≥


lim inf CPinv µΛL ,U(1),β
L→∞


inv
LΩ
onset (β) := inf L ≥ 1 : CP µΩL ,U(1),β


∼

1 −2 2β
β e
.
200


≥

(11)

1 −1/2 β
−1/2 eβ ). By
Then for all β ≥ 2, 5π
β
e − 1 ≤ LΛ
⌈I0 (β)⌉, √so LΛ
onset (β) ≤
onset (β) = Θ(β
√
contrast, Theorem 1.5(i) implies LTonset (β) ≤ ⌈6 β⌉ = O( β) for all β ≥ 10, yielding an
T
−1 β
exponential onset-scale separation LΛ
onset (β)/Lonset (β) ≥ c β e (∀β ≥ 10).

4


Theorem 1.3 (All-Rank Non-Abelian U(N ) Open-Box Lower Bounds and Wilson-vs.-Heat-Kernel
Barriers). Let N ≥ 1 and let χ = det : U(N ) → U(1) (∥ξdet ∥2gHS = N ).
(i) (Exact determinant-constrained Wilson maximum) For every N ≥ 1 and every θ ∈ [−π, π],


max ℜTr(U ) = N cos

U ∈U(N )
det U =eiθ

θ
N


(12)

,

π
so the antipodal (det U = −1) Wilson action barrier is exactly ∆Wil
N := N (1 − cos N ) =
√
π
2N sin2 ( 2N
) (∆Wil
= ∆Wil
= 4 − 2 2).
= 2, ∆Wil
= 32 , ∆Wil
1
4
2
3
(ii) (Wilson U(N ) open-box exponential lower bounds for every N ≥ 1) With cWeyl
> 0 defined
N
cWeyl

N
explicitly in (26) and cWil
N := 8πe , let βN ≥ 1 be any threshold satisfying

1
2 for all β ≥ βN . Then for all β ≥ βN ,
inv
lim inf CLS
µΛL ,U(N ),β


L→∞

≥ lim inf CPinv µΛL ,U(N ),β


L→∞

Wil
2
πe
β N /2+1 e−∆N β ≤
cWeyl
N

2

Wil

−(N /2+2) ∆N β
≥ cWil
e
.
N β

(13)

I1 (2β cos(θ/2))
det (θ) =
For non-abelian U(2), the exact closed-form determinant marginal wβ,2
β cos(θ/2) ZU(2) (β)
yields the fully explicit non-asymptotic bound
inv
lim inf CLS
µΛL ,U(2),β


L→∞

≥ lim inf CPinv µΛL ,U(2),β
L→∞


1 −4 2β
β e
600

≥

(∀β ≥ 6).

(14)

(iii) (Heat-kernel / Villain U(N ) open-box bounds and exact barrier chasm) For every N ≥ 1
U(N )
U(1)
and β > 0, det∗ (p1/(2β) ) = pN/(2β) identically, yielding for all β ≥ 2N :
inv
lim inf CLS
µΛL ,U(N ),HK,β
L→∞


≥ lim inf CPinv µΛL ,U(N ),HK,β


L→∞

≥

1
HK
N 3/2 β −5/2 e∆N β , (15)
450

2

2

π
HK
Wil = π > 2.467 on simply connected open boxes
where ∆HK
N := 2N . In particular, ∆1 /∆1
4
2

(π/(2N ))
Wil
ΛL , while ∆HK
N /∆N = sin2 (π/(2N )) → 1 monotonically as N → ∞.

Remark 1.4 (Conditional Two-Sided Θ(β) Synthesis with Archival Upper Bounds). The archival
2
record [4] proves a linear-exponent upper bound CLS (µΛL ,G,β ) ≤ exp((8d+ 16
3 A0 (G))β+OG (log (2+
β))) uniformly in L ≥ 1 on open boxes ΛL for every compact connected G ⊂ U(d) (and 35β explicitly for U(1)). Conditional on that upper bound, Theorem 1.2(ii) and Theorem 1.3(ii) yield the
two-sided open-box growth laws that both log supL≥1 CLS (µΛL ,U(N ),β ) and log supL≥1 CPinv (µΛL ,U(N ),β )
are Θ(β) as β → +∞ for every N ≥ 1 (with two-sided bracket [2, 35] for Wilson U(1)).
Theorem 1.5 (All-Volume Thermodynamic-Limit Freezing on Periodic Tori T2L ). Consider the
P
real-analytic, cutoff-free gauge-invariant observable F (U ) := q∈P (T2 ) hw (θq (U )) on T2L (L ≥ 2).
L

2

(i) (Wilson U(1) on T2L ) For every L ≥ 2 and β > 0, EµT2 ,U(1),β [∥∇F ∥2gHS ] ≤ I08L
identically.
(β)2
L
√
For every β ≥ 10 and every lattice size L ≥ ⌈6 β⌉ (all the way to L → ∞),
I0 (β)3 1 − I0 (β)−2
≥
10 β I1 (β)

2

1 −2 2β
β e .
(16)
20π
√
(ii) (Heat-kernel U(1) on T2L ) For every β ≥ 2 and every lattice size L ≥ ⌈6 β⌉ (all the way
to L → ∞),

inv
CLS
µT2 ,U(1),β
L

≥


CPinv µT2 ,U(1),β
L

inv
CLS
µT2 ,U(1),HK,β
L


≥ CPinv µT2 ,U(1),HK,β
L

5


≥

∼

π2
1
β −5/2 e 2 β .
1000

(17)


2

Proof of Theorem 1.1: The Harmonic Potential and Central
Fisher Data Processing

2.1

Construction and Exact Moment Identities for hw

Lemma 2.1 (Harmonic Potential, Exact Derivative Moments, and Cramér–Rao Floor). Let
dθ
w ∈ C ∞ (U(1); (0, ∞)) be an even probability density with respect to 2π
(w ̸≡ 1), with harmonic
mean κ = κ(w) ∈ (0, 1) and Fisher information I = I(w) ∈ (0, ∞). Define hw : [−π, π] → R by
hw (θ) := θ − κ(w)

Z θ
0

ds
.
w(s)

(18)

Then:
(i) hw extends to a smooth, odd, 2π-periodic function hw ∈ C ∞ (U(1)) with hw (0) = hw (±π) = 0
and derivative h′w (θ) = 1 − κ(w)
w(θ) ; in particular Ew [hw ] = 0.
(ii) The derivative satisfies exact mean and variance identities:
Ew h′w


Varw h′w

= 1 − κ(w),


= κ(w) 1 − κ(w) .


(19)

(iii) (Exact Cramér–Rao variance floor)
2

 2

≥

Ew hw

1 − κ(w)
.
I(w)

(20)

π
π
Proof. (i) Since w is even, 0π w(s)−1 ds = 12 −π
w(s)−1 ds = κ(w)
, so hw (π) = π − π = 0 and
′
by oddness hw (−π) = 0. Moreover hw (θ) = 1 − κ(w)/w(θ) is smooth and 2π-periodic on R, so
all derivatives of hw are 2π-periodic and hw ∈ C ∞ (U(1)). Oddness of hw and evenness of w give
Ew [hw ] = 0.
dθ
(ii) Setting X(θ) := 1 − h′w (θ) = κ(w)/w(θ), direct integration against w(θ) 2π
yields

R

1
Ew [X] =
2π

Z π
−π

R

κ(w) dθ = κ(w),

1
Ew [X ] =
2π
2

κ(w)2
1
dθ = κ(w)2 ·
= κ(w).
κ(w)
−π w(θ)

Z π

Hence Ew [h′w ] = 1 − κ(w) and Varw (h′w ) = Varw (X) = κ(w) − κ(w)2 = κ(w)(1 − κ(w)) (arith.
shadow: harmonic_deriv_variance_nat).
(iii) Because hw , w ∈ C ∞ (U(1)) are 2π-periodic, integration by parts gives
Ew hw (θ) − (log w)′ (θ)


1 π
hw (θ) w′ (θ) dθ
2π −π
Z
1 π ′
=
h (θ) w(θ) dθ = Ew [h′w ] = 1 − κ(w).
2π −π w
= −

Z

Applying Cauchy–Schwarz yields (1 − κ(w))2 ≤ Ew [h2w ] Ew [((log w)′ )2 ] = Ew [h2w ] I(w), proving (20).

2.2

Central Character Pushforward and Universal Constant-1 Fisher Bound

Lemma 2.2 (Central Fisher-Information Data Processing). Let G ⊂ U(d) be compact connected
with nontrivial continuous character χ : G → U(1) and nonzero central vector ξχ ∈ z(g) satisfying
χ∗ (X) = i gHS (ξχ , X). For any smooth class-function density wG > 0 with wG (U −1 ) = wG (U )
and pushforward wχ := χ∗ wG on U(1):
(i) wχ ∈ C ∞ (U(1); (0, ∞)) is even (wχ (−θ) = wχ (θ)), and for every smooth F0 ∈ C ∞ (U(1)),
∥∇U (F0 ◦ χ)∥2gHS = ∥ξχ ∥2gHS |F0′ (arg χ(U ))|2 identically on G.
ˆ
(ii) Letting ξˆ := ξχ /∥ξχ ∥gHS ∈ z(g), we have ∥ξχ ∥2gHS I(wχ ) ≤ EwG [(ξ(log
wG ))2 ].
2
(iii) For Wilson wG = wβG (β > 0) and for heat-kernel wG = pG
1/(2β) (β > 0), ∥ξχ ∥gHS I(wχ ) ≤ β.
6


Proof. (i) Since χ is a continuous homomorphism, χ(V U V −1 ) = χ(U ) implies χ∗ (Ad(V )X) =
χ∗ (X) for all V ∈ G, so ξχ ∈ z(g). Moreover χ(U −1 ) = χ(U )−1 = χ(U ) and wG (U −1 ) = wG (U )
force wχ (−θ) = wχ (θ). Differentiating s 7→ F0 (χ(U esX )) = F0 (χ(U )eisgHS (ξχ ,X) ) at s = 0 gives
X(F0 ◦ χ)(U ) = gHS (ξχ , X) F0′ (arg χ(U )), so ∥∇U (F0 ◦ χ)∥2gHS = ∥ξχ ∥2gHS |F0′ (arg χ(U ))|2 .
(ii) Set γ(s) := exp(s ξχ /∥ξχ ∥2gHS ) ∈ Z(G), so χ(U γ(s)) = χ(U )eis for all U ∈ G and s ∈ R.
For any test function ϕ ∈ C ∞ (U(1)), translating by γ(s) (which preserves Haar measure dU ) and
differentiating at s = 0 gives
1
2π

1
ϕ (θ) wχ (θ) dθ = −
2π
−π

Z π

′

Z π
−π

ϕ(θ) wχ′ (θ) dθ

= −

Z
G

ϕ(arg χ(U ))

ˆ G )(U )
ξ(w
dU,
∥ξχ ∥gHS

iθ
ˆ
whence (log wχ )′ (θ) = ∥ξχ ∥−1
gHS EwG [ξ(log wG )(U ) | χ(U ) = e ] a.e. Squaring and applying
ˆ
Jensen’s inequality for conditional expectation proves ∥ξχ ∥2gHS I(wχ ) ≤ EwG [(ξ(log
wG ))2 ].
ˆ
(iii) Wilson action (wG = wβG , β > 0): Since ξˆ ∈ z(g) ⊂ u(d) is skew-Hermitian (ξˆ∗ = −ξ)
ˆ ξ)
ˆ = −Tr(ξˆ2 ) = 1, the matrix P := −ξˆ2 = ξˆ∗ ξˆ is Hermitian positive semidefinite with
with gHS (ξ,
Tr(P ) = 1. Integrating by parts along the central 1-parameter subgroup U 7→ U esξ̂ gives


2 


ˆ
EwG ξ(log
wβG )
= −EwG ξˆ2 (βℜTrU ) = β EwG ℜTr(U P ) ≤ β Tr(P ) = β,
β

β

β

where |Tr(U P )| ≤ Tr(P ) = 1 holds for every U ∈ U(d) and P ≥ 0 by spectral decomposition
P
P = j λj uj u∗j (|⟨uj , U uj ⟩| ≤ 1).
k
Heat-kernel action (wG = pG
1/(2β) , β > 0): For every integer k ∈ Z, χ : G → U(1) is a
1-dimensional unitary character with X(χk ) = ik gHS (ξχ , X) χk , so −∆gHS (χk ) = ∥ξχ ∥2gHS k 2 χk .
2

2

−t∥ξχ ∥g k
−k G
HS
Hence the k-th Fourier coefficient of χ∗ pG
, proving the
t is G χ(U ) pt (U ) dU = e
U(1)
′
2
G
exact identity χ∗ pt = p∥ξχ ∥2 t for all t > 0. Setting t := ∥ξχ ∥gHS /(2β), the wrapped Gaus-

R

gHS

U(1)

dθ
sian pt′ (θ) = 2π k∈Z gt′ (θ + 2πk) (normalized with respect to 2π
) is the pushforward of
2 /(4t′ )
′
−1/2
−x
the R-Gaussian gt′ (x) = (4πt )
e
under R → R/2πZ. By the identical conditionalexpectation Jensen inequality (data processing of Fisher information under R → R/2πZ, unafU(1)
U(1)
fected by the constant factor 2π in log pt′ ), I(pt′ ) ≤ IR (gt′ ) = 2t1′ = ∥ξχ ∥β2 , proving (5).

P

gHS

2.3

Proof of Theorem 1.1

Proof of Theorem 1.1. Fix L ≥ 1 and any nonzero vector v = (vq )q∈P (ΛL ) ∈ RP (ΛL ) . Define the
smooth gauge-invariant test function F ∈ C ∞ (G|E(ΛL )| ) by
F (U ) :=

X

vq hwχ arg χ(Wq (U )) .

(21)


q∈P (ΛL )

On the simply connected open box ΛL , fixing an axial spanning tree shows that the L2 plaquette
holonomies (Wq (U ))q∈P (ΛL ) are mutually independent with marginal law wG , so the scalar angles
Θq := arg χ(Wq (U )) ∈ U(1) are i.i.d. with density wχ . By Lemma 2.1(i), E[F ] = 0 and
VarµΛL ,G,wG (F ) = Ewχ h2wχ


X


(22)

vq2 .

q∈P (ΛL )

Now compute E[∥∇U F ∥2gHS ] exactly. Since χ(Wq (U )) = e∈∂q χ(Ue )σe,q (σe,q ∈ {±1} the orientation of e in ∂q), Lemma 2.2(i) gives at every edge e ∈ E(ΛL ):
Q

2


2

∇Ue F (U ) g

HS

= ∥ξχ ∥2gHS 

X
q∋e

7

σe,q vq h′wχ (Θq ) .


Writing h′wχ (Θq ) = (1 − κ) + ηq where κ := κ(wχ ) and the fluctuations ηq := h′wχ (Θq ) − (1 − κ)
are i.i.d. mean-zero with variance κ(1 − κ) by Lemma 2.1(ii), taking expectation yields for every
e ∈ E(ΛL ):

2

X
X


2
v2 .
σe,q vq  + κ(1 − κ)
(1 − κ) 

h

i

2

E ∇ Ue F g

HS

= ∥ξχ ∥2gHS

q

q∋e

q∋e

Summing over all e ∈ E(ΛL ): (a) every boundary edge e ∈ ∂ΛL belongs to 1 plaquette and every
interior edge belongs to 2 adjacent plaquettes with opposite orientations (open_box_plaquette_
P
P
edge_incidence), so e∈E(ΛL ) ( q∋e σe,q vq )2 = ⟨v, (−∆ΛL )v⟩ is the exact discrete Dirichlet energy of v on the L × L dual grid P (ΛL ) with zero Dirichlet boundary condition outside ΛL ; and
P
P
(b) every plaquette q ∈ P (ΛL ) has exactly 4 boundary edges, so e∈E(ΛL ) q∋e vq2 = 4∥v∥22 .
Therefore
EµΛL ,G,wG ∥∇U F ∥2gHS


h

i

= ∥ξχ ∥2gHS (1 − κ)2 ⟨v, (−∆ΛL )v⟩ + 4κ(1 − κ) ∥v∥22 .

(23)

πy
πx
) sin( L+1
) for q = (x, y) ∈ {1, . . . , L}2 gives the lowest Dirichlet eigenvalue
Choosing vq := sin( L+1
π
⟨v, (−∆ΛL )v⟩ = 8 sin2 ( 2(L+1)
)∥v∥22 . Dividing (22) by (23), applying Lemma 2.1(iii) (E[h2wχ ] ≥ (1−
κ)2 /I(wχ )), and cancelling a factor 1−κ > 0 (arith. shadow cramer_rao_factor_cancellation)
π
) → 0)
proves (4). Finally, (5) follows from Lemma 2.2(iii), and taking L → ∞ (sin2 ( 2(L+1)
yields (6).

3

Proof of Theorem 1.2: Exact Wilson U(1) Phase Diagram

Proof of Theorem 1.2. For G = U(1) with χ = id (∥ξχ ∥2gHS = 1) and wβ (θ) = eβ cos θ /I0 (β)
(β > 0):
R
1 Rπ
−1 dθ = I0 (β) π e−β cos θ dθ =
• Exact harmonic mean: Substituting θ = π−u yields 2π
−π wβ (θ)
−π
2π
I0 (β)2 , so κ(wβ ) = I0 (β)−2 ∈ (0, 1).
• Exact Fisher information: (log wβ )′ (θ) = −β sin θ, and integrating by parts once (using
d β cos θ
sin θ eβ cos θ = − β1 dθ
e
) gives
I(wβ ) =

β2
πI0 (β)

Z π
0

sin θ · sin θ eβ cos θ dθ =

1
β2
·
πI0 (β) β

Z π
0

cos θ eβ cos θ dθ =

β I1 (β)
.
I0 (β)

Plugging both identities into (4) immediately yields the exact all-L ≥ 1, all-β > 0 lower bound (7).
Taking L → ∞ proves (10), whose asymptotic limit follows from I1 (β)/I0 (β) → 1 and I0 (β) ∼
(2πβ)−1/2 eβ .
Proof of (i): Two-sided Θ(L2 /β) sub-critical regime (1 ≤ L ≤ 12 I0 (β), β ≥ 2). For
the lower bound, note that I0 (β)/I1 (β) > 1 (Soni [7]), I0 (β) is strictly increasing on [0, ∞) so
2π 2
1
π
1 − I0 (β)−2 ≥ 1 − I0 (2)−2 > 0.8075 (C02), sin x ≤ x gives 8 sin2 ( 2(L+1)
) ≤ (L+1)
2 , and L ≤ 2 I0 (β)
together with (L + 1)2 ≤ 4L2 (open_box_L_plus_one_sq_le_4L_sq) gives 4I0 (β)−2 ≤ L12 ≤
4
. Plugging these into (7) yields
(L+1)2
CPinv µΛL ,U(1),β


≥

1 − I0 (2)−2 (L + 1)2
(L + 1)2
>
2π 2 + 4
β
30 β

1
(C02, Lean arith. shadow wilson_u1_subcritical_const_30: 0.8075/(2π 2 + 4) > 0.0340 > 30
).
2

2

For the self-contained upper bound CPinv (µΛL ,U(1),β ) ≤ π (L+1)
(valid for all L ≥ 1 and
8β
1
1
β > 0): embed C (U(1)) ⊂ C ([−π, π]) and apply Muckenhoupt’s 1D Poincaré criterion [5, 1]
U(1)
eβ cos θ
to the symmetric density ρ(θ) = 2πI
(median 0): CP (wβ ) ≤ 4 supr∈(0,π) P (r), where
0 (β)
R π β cos θ  R r −β cos θ 
P (r) :=
dθ 0 e
dθ . Substituting θ = π − u in both integrals yields the
r e
8


exact symmetry P (π − s) ≡ P (s) on (0, π), reducing the supremum to r ∈ (0, π2 ]. Write

 R
R
P (r) = rπ e−β(cos r−cos θ) dθ 0r e−β(cos θ−cos r) dθ . On θ ∈ [0, r], cos θ ≥ cos r trivially gives
R r −β(cos θ−cos r)
dθ ≤ r. On θ ∈ [r, π] (with r ∈ (0, π2 ]), we have cos r − cos θ ≥ π42 r(θ − r):
0 e
R
π
indeed, on [r, 2 ], sin t ≥ sin r ≥ π2 r implies cos r − cos θ = rθ sin t dt ≥ π2 r(θ − r) ≥ π42 r(θ − r);
on [ π2 , π], cos r − cos θ = sin( π2 − r) + sin(θ − π2 ) ≥ π2 ( π2 − r) + π2 (θ − π2 ) = π2 (θ − r) ≥ π42 r(θ − r)
R
π2
because π2 r ≤ 1. Integrating yields rπ e−β(cos r−cos θ) dθ ≤ 4βr
. Multiplying cancels r identically:
2

U(1)

2

π
π
P (r) ≤ r · 4βr
= 4β
for all r ∈ (0, π2 ] (hence all r ∈ (0, π) and all β > 0), giving CP (wβ
π2

)≤

π2

4 · 4β = β . For any smooth gauge-invariant f (U ) = F ((Wq (U ))q∈P (ΛL ) ), letting vq := ∂θq F , the
π
8
2
discrete Dirichlet energy obeys ∥∇U f ∥2gHS ≥ 8 sin2 ( 2(L+1)
)∥v∥22 ≥ (L+1)
2 ∥v∥2 , so tensorization of
U(1)

CP (wβ

U(1) ⊗L2

2

) ≤ πβ over (wβ

)

2

2

, completing (8). The constant
yields CPinv (µΛL ,U(1),β ) ≤ π (L+1)
8β

2

ratio satisfies 30π
8 < 37.02 < 38 (C02, Lean wilson_u1_two_sided_ratio_38).
Proof of (ii)–(iii): Super-critical lower bound (L ≥ I0 (β), β ≥ 2) and onset-scale
π
separation. When L ≥ I0 (β), (L + 1)2 ≥ L2 ≥ I0 (β)2 (sq_le_succ_sq), so 8 sin2 ( 2(L+1)
)≤
2π 2
, and (7) gives
I0 (β)2
inv
CLS
µΛL ,U(1),β


≥ CPinv µΛL ,U(1),β


≥

1 − I0 (2)−2 I0 (β)2
.
2π 2 + 4
β

2

Using 1 − cos θ ≤ θ2 on [0, π] and the elementary Gaussian tail bound erfc(x) = √2π
2

2

2

R ∞ −t2
dt ≤
x e

2

e−x (x ≥ 0, since e−(x+u) ≤ e−x −u for x, u ≥ 0), we obtain for all β > 0:
−β

e

1
I0 (β) =
π

Z π

e
0

−β(1−cos θ)

1
dθ ≥
π

2

Z π

−βθ2 /2

e
0

p

−π 2 2

−2

2

2

1 − e−βπ /2
1 − erfc(π β/2)
√
√
≥
.
dθ =
2πβ
2πβ
(24)

1
0 (2)
· (1−e2π ) > 0.0054 > 200
For β ≥ 2, (1 − e−βπ /2 )2 ≥ (1 − e−π )2 > 0.9998, so 1−I
(C02,
2π 2 +4
Lean wilson_u1_supercritical_const_200), proving (9).
For (iii), consider LΩ
onset (β) in (11). On ΛL (β ≥ 2): by (9), L = ⌈I0 (β)⌉ already satis1
−1/2 eβ ); conversely, any L ≥ 1 satisfying
fies CPinv ≥ 200
β −2 e2β , so LΛ
onset (β) ≤ ⌈I0 (β)⌉ = O(β
2

2

1
1
1 −1/2 β
CPinv (µΛL ,U(1),β ) ≥ 200
β −2 e2β must obey π (L+1)
≥ 200
β −2 e2β , i.e., L + 1 ≥ 5π
β
e , proving
8β
√
−1/2
β
2
Λ
e ). On TL (β ≥ 10): by Theorem 1.5(i), at L = ⌈6 β⌉, (24) and I0 /I1 > 1
Lonset (β) = Θ(β
give
2

(1 − I0 (10)−2 )2 (1 − e−5π )2 −2 2β
1 −2 2β
CPinv µT2 ,U(1),β ≥
β e >
β e
L
20π
200
√
√
(C05, Lean torus_wilson_onset_clears_200), so LTonset (β) ≤ ⌈6 β⌉ = O( β), establishing (iii).

4

Proof of Theorem 1.3: All-Rank U(N ) Open-Box Laws and
Wilson-vs.-Heat-Kernel Barrier Spectrum

Proof of Theorem 1.3. Equip U(N ) with χ = det : U(N ) → U(1). For X ∈ u(N ), det∗ (X) =
Tr(X) = i gHS (iIN , X), so ξdet = iIN ∈ z(u(N )) and ∥ξdet ∥2gHS = −Tr((iIN )2 ) = N . By Theorem 1.1 (with exact cancellation of N between ∥ξdet ∥2gHS = N and I(wdet ) ≤ β/N ), for both
Wilson and heat-kernel actions on U(N ),
inv
lim inf CLS
µΛL ,U(N ),w
L→∞


≥ lim inf CPinv µΛL ,U(N ),w
L→∞


≥

1 − κ(wdet )
.
4 β κ(wdet )

(25)

Proof of (i): Exact determinant-constrained Wilson maximum (12). The case N = 1
is immediate (ℜeiθ = cos θ). Fix N ≥ 2 and θ ∈ [−π, π]. By unitary diagonalization, (12)
9


maximizes f (ψ1 , . . . , ψN ) := N
j=1 cos ψj over the compact submanifold Mθ := {(ψ1 , . . . , ψN ) ∈
PN
N
(R/2πZ) : j=1 ψj ≡ θ (mod 2π)}. Since the constraint gradient (1, . . . , 1) is nowhere vanishing, every maximizer satisfies the Lagrange-multiplier condition sin ψ1 = · · · = sin ψN = λ ∈
[−1, 1]. Choosing the unique α ∈ [− π2 , π2 ] with sin α = λ, every coordinate obeys ψj ≡ α or
ψj ≡ π − α (mod 2π). Let r ∈ {0, . . . , N } be the number of coordinates congruent to α (where
cos ψj = cos α ≥ 0) and N − r those congruent to π − α (where cos ψj = − cos α ≤ 0). Then
f = (2r − N ) cos α:
• If r = N , then N α ≡ θ (mod 2π), so α = θ+2πk
∈ [− π2 , π2 ] for some k ∈ Z. Since
N
θ ∈ [−π, π] implies |θ| ≤ |θ + 2πk| for all k ∈ Z and cos is decreasing on [0, π2 ], the maximum
is N cos(θ/N ) (attained at k = 0, and also at k = ∓1 when θ = ±π).
• If r ≤ N − 1, then 2r − N ≤ N − 2 (lagrange_suboptimal_multiplicity), so f ≤
2
max(0, N − 2). For N = 2, N − 2 = 0 ≤ 2 cos(θ/2). For every N ≥ 3, using cos x ≥ 1 − x2
and π 2 < 9.87 < 10 (C04, Lean lagrange_dominance_all_N_ge_3) gives
P


N cos

θ
N


≥ N cos

π
N

π2
π2
> N−
> N − 2,
2N
6


≥ N−

strictly dominating all r ≤ N − 1 critical points.
This proves (12) for every N ≥ 1 and θ ∈ [−π, π].
Proof of (ii): Wilson U(N ) open-box lower bounds (13) and explicit U(2) bound (14).
By the Weyl integration formula on U(N ),
1
ZU(N ) (β) =
N!


Z

Y

e

iθj

iθk 2

−e

[−π,π]N 1≤j<k≤N

expβ

N
X



cos θj 

N
Y
dθj
j=1

j=1

2π

.

θ2

1
and |eiθj − eiθk | =
Restricting to θj ∈ [−β −1/2 , β −1/2 ] (β ≥ 1), where cos θj ≥ 1 − 2j ≥ 1 − 2β
√
θ −θ
2| sin j 2 k | ≥ π2 |θj − θk | (since |θj − θk |/2 ≤ 1 < π2 ), and substituting xj = β θj ∈ [−1, 1] (total
2
power β −N/2−N (N −1)/2 = β −N /2 ; Lean weyl_beta_exponent_un) gives
2

ZU(N ) (β) ≥ cWeyl
eN β β −N /2 ,
N

cWeyl
:=
N

e−N/2
N !(2π)N

2
π

 N (N −1)

JN > 0

(∀β ≥ 1), (26)

where JN := [−1,1]N j<k (xj −xk )2 dx1 · · · dxN > 0 is the positive rational Selberg Vandermonde
integral (J1 = 2, J2 = 83 , J3 = 64
45 ; verified exactly in C01).
π
s
Meanwhile, by (12), for every θ = π − s with s ∈ [0, β1 ] (β ≥ 1), cos( π−s
N ) − cos( N ) ≤ N , so
π
N cos( Nθ ) ≤ N cos( N
) + β1 , and hence
R

det
wβ,N
(π − s)

Q

=

1
ZU(N ) (β)

Z

iθ/N TrV )

eβℜ(e

SU(N )

dV ≤

e · eβN cos(π/N )
e
2
Wil
≤ Weyl β N /2 e−∆N β .
ZU(N ) (β)
cN

det over s ∈ [0, 1 ] (and symmetrically [−π, −π + 1 ]) yields
Integrating 1/wβ,N
β
β
det −1
κ(wβ,N
)
=

det ) ≤
so κ(wβ,N

1
2π

cWeyl
dθ
2
Wil
N
≥
β −(N /2+1) e∆N β ,
det (θ)
πe
w
−π β,N

Z π

Wil
2
πe
β N /2+1 e−∆N β .
cWeyl
N

For any β ≥ βN (where this right-hand side is ≤ 21 ),
cWeyl

N
substituting into (25) yields (13) with cWil
N := 8πe . (Heuristically, for N ≥ 3, a Laplace upper
bound on the SU(N ) integral uniform in s ∈ [0, 1/β] near the two central maxima V = IN
2
and V = e−2πi/N IN is expected to cancel β −(N −1)/2 and sharpen the polynomial prefactor to
Wil
β −5/2 e∆N β , though we do not prove that uniformity here.)

10


For non-abelian U(2), TrV ∈ R for all V ∈ SU(2) (eigenvalues e±iϕ , TrV = 2 cos ϕ), so
ℜ(eiθ/2 TrV ) = 2 cos( 2θ ) cos ϕ and the Weyl integral over SU(2) evaluates in closed form:
Z

f2 (θ) :=

βℜ(eiθ/2 TrV )

e
SU(2)

2
dV =
π

Z π
0

I1 2β cos(θ/2)
dϕ =
,
β cos(θ/2)


sin ϕ e

2β cos(θ/2) cos ϕ

2

1 π
det (θ) = f (θ)/Z
giving wβ,2
2
U(2) (β) with ZU(2) (β) = π 0 f2 (θ) dθ.
s
• Antipodal upper bound: On θ = π−s with s ∈ [0, β1 ], x := 2β cos( π−s
2 ) = 2β sin( 2 ) ≤ βs ≤ 1.

R

2m

(x/2)
Since x 7→ 2I1x(x) = ∞
m=0 m!(m+1)! is strictly increasing on [0, ∞), f2 (π − s) ≤ 2I1 (1) <
1.131 < 56 (C04).
R
• Explicit lower bound on ZU(2) (β) (β ≥ 2): For any x > 0, I1x(x) = π1 0π sin2 u ex cos u du =
ex R π
2
−x(1−cos u) du. On u ∈ [0, 1], concavity of sin gives sin u ≥ (sin 1)u > 5 u (C04)
π 0 sin u e
6
p
2
and 1 − cos u ≤ u2 , so setting s = x/2 u yields

P

I1 (x)
ex 25
≥
x
π 36

 3/2 √
2
π

4

x

Z ∞

− √

For any s0 > 0, integrating by parts once and using

2 −s2

s e
x/2

!

ds .

R ∞ −s2
2
ds ≤ 2s10 e−s0 bounds the tail
s0 e
2

2

by ( s20 + 4s10 )e−s0 . On θ ∈ [0, β −1/2 ] (β ≥ 2), x = 2β cos( 2θ ) ≥ 2β(1 − θ8 ) ≥ 2β − 14 ≥ 15
4 ,
√

so s0 = 15/8, 4π − ( s20 + 4s10 )e−15/8 > 0.31 (C04), and integrating f2 (θ) = 2[I1 (x)/x] over
1
(C04).
θ ∈ [0, β −1/2 ] gives ZU(2) (β) ≥ cZ2 β −2 e2β with cZ2 > 0.0339 > 30
p

Z

(β)

1
det )−1 ≥ U(2)
−3 2β
det
Combining both bounds on s ∈ [0, β1 ] gives κ(wβ,2
πβ(6/5) ≥ 36π β e , i.e. κ(wβ,2 ) ≤
36π β 3 e−2β for all β ≥ 2. Since β 7→ β 3 e−2β is strictly decreasing on ( 23 , ∞), for all β ≥ 6 we
det ) ≤ 36π · 216 e−12 < 0.151 < 1 (C04), so (25) gives lim inf
inv
have κ(wβ,2
L→∞ CP (µΛL ,U(2),β ) ≥
5
4/5 −4 2β
1
> 600
β −4 e2β (C04, Lean wilson_u2_const_600), proving (14).
4·36π β e

Proof of (iii): Heat-kernel U(N ) explicit all-rank bound (15).
q By Lemma 2.2(iii),
U(N )

U(1)

U(1)

U(1)

det∗ (p1/(2β) ) = pN/(2β) = p1/(2β̃) where β̃ := β/N ≥ 2. Write p1/(2β̃) (θ) =

2π β̃

P

k∈Z e

−β̃(θ+2πk)2 /2

and restrict to θ = π − s with s ∈ [0, π1β̃ ]. Then:
2

2

• k = 0: (π − s)2 = π 2 − 2πs + s2 ≥ π 2 − β̃2 , so e−β̃(π−s) /2 ≤ e · e−β̃π /2 .
2

2

• k = −1: |π − s − 2π| = π + s ≥ π, so e−β̃(π+s) /2 ≤ e−β̃π /2 .
• k∈
/ {0, −1}: pairing k = m and k = −m − 1 (m ≥ 1) gives |π − s + 2πm| ≥ (2m + 1)π −
P
2
1
e−β̃(π−s+2πk) /2 ≤
k∈{0,−1}
/
π ≥ 2mπ and |π − s − 2π(m + 1)| ≥ (2m + 1)π ≥ 2mπ, so
2

−2β̃m2 π 2 ≤ 2e−3π /2 e−β̃π 2 /2 < 10−6 e−β̃π 2 /2 for all β̃ ≥ 1 (C03).
1−e−2π2
q
2
U(1)
Since e + 1 + 10−6 < 3.72 < 4 (C03), we obtain p1/(2β̃) (π − s) ≤ 4 2π β̃ e−β̃π /2
U(1)
Integrating 1/p1/(2β̃) over [−π, −π + π1β̃ ] ∪ [π − π1β̃ , π] yields

2

P∞

m=1 e

U(1)

κ p1/(2β̃)


2

≤ CHK β̃ 3/2 e−β̃π /2 ,

√
CHK := 4π 2 2π < 99

on [0, π1β̃ ].

(∀β̃ ≥ 1)

(27)

2

(C03). Because β̃ 7→ β̃ 3/2 e−β̃π /2 is strictly decreasing for β̃ > π32 < 1, at all β̃ = β/N ≥ 2 we
√
2
1
have κ ≤ CHK · 2 2 e−π < 0.015 < 50
(C03). Substituting into (25) gives
inv
lim inf CLS
µΛL ,U(N ),HK,β
L→∞


≥

π2
1 − 1/50 3/2 −5/2 π2 β
1
N β
e 2N >
N 3/2 β −5/2 e 2N β
4 CHK
450
2

Wil = π ∈ (2.467, 2.468)
(C03, Lean hk_un_all_rank_const_450), proving (15). Finally, ∆HK
1 /∆1
4
π 2
Wil
2 π
(C03, Lean hk_vs_wilson_u1_barrier_ratio) and ∆HK
N /∆N = ( 2N ) / sin ( 2N ) → 1 as N →
∞.

11


Proof of Theorem 1.5: All-Volume Freezing on T2L

5

Lemma 5.1 (Exact U(1) Torus Marginals and Global Harmonic-Potential Gradient Bound).
LetR w ∈ C ∞ (U(1); (0, ∞)) be any even probability density with Fourier coefficients ŵ(n) :=
π
1
2
2π −π cos(nθ) w(θ) dθ (n ∈ Z, ŵ(0) = 1) and A := L (L ≥ 2). Under µT2L ,U(1),w , the joint
Q
P
law of (Wq )q∈P (T2 ) is w⊗A conditioned on q Wq = 1, with partition function ZA := n∈Z ŵ(n)A
L
and exact 1- and 2-plaquette marginal densities (q ̸= q ′ ):
ρq (θ) =

w(θ) X
ŵ(n)A−1 cos(nθ),
ZA n∈Z

ρq,q′ (θ1 , θ2 ) =

w(θ1 )w(θ2 ) X
ŵ(n)A−2 ein(θ1 +θ2 ) . (28)
ZA
n∈Z

For the smooth (C ∞ ; real-analytic when w is) gauge-invariant observable F (U ) :=
(writing hβ := hwU(1) ):

P

q∈P (T2L ) hw (θq (U ))

β

(i) (Dirichlet-energy upper bound) For every L ≥ 2:

EµT2 ,U(1),w ∥∇F ∥2gHS


≤ 8A κ(w)

A−1
n∈Z |ŵ(n)|

P

ZA

L

U(1)

For Wilson w = wβ

(29)

.

(β > 0), this sharpens identically for every L ≥ 2 and β > 0 to
EµT2 ,U(1),β ∥∇F ∥2gHS


8A
.
I0 (β)2

≤

L

(30)

(ii) (Exact variance decomposition) EµT2 [F ] = 0, and
L

VarµT2 ,U(1),w (F ) = A Eρq h2w −


L


∞
2
2A(A − 1) X
ŵ(n)A−2 Ew [hw (θ) sin(nθ)] .
ZA
n=1

Proof. Since U(1) is abelian, integrating over all 2L2 edges
of T2L subject to
P
in

θ
q q

(31)

q Wq = 1 via Fourier
P
immediately gives ZA = n∈Z ŵ(n)A

Q

expansion of the Dirac delta δU(1) ( q θq ) = n∈Z e
and (28).
(i) On T2L , every edge e ∈ E(T2L ) lies on two plaquettes q+ (e), q− (e) with opposite orientations
(torus_plaquette_edge_incidence). Thus the constant 1 in h′w (θ) = 1 − κ(w)/w(θ) cancels
identically on every edge:
P

P

∂θe F = h′w (θq+ ) − h′w (θq− ) =

κ(w)
κ(w)
−
.
w(θq− ) w(θq+ )

Applying (a − b)2 ≤ 2(a2 + b2 ) (two_term_sq_bound) and summing over all 2A edges (each
plaquette has 4 boundary edges, 2 · 4 = 8) yields
∥∇F ∥2gHS ≤ 8

X
q∈P (T2L )

κ(w)2
.
w(θq )2

Taking expectation against ρq in (28) gives
EµT2 ∥∇F ∥2gHS


8A κ(w)2 X
1
ŵ(n)A−1
ZA
2π
n∈Z


≤

L

cos(nθ)
dθ .
−π w(θ)

Z π


(32)

π cos(nθ)
π
1
1
dθ
−1
For general even w > 0, | 2π
−π w(θ) dθ| ≤ 2π −π w(θ) = κ(w) , proving (29). For Wilson
wβ (θ) = eβ cos θ /I0 (β) (β > 0), substituting θ = π − u evaluates the inner integral exactly:

R

1
2π

cos(nθ)
I0 (β)
dθ =
2π
−π wβ (θ)

Z π

Z π
−π

R

cos(nθ) e−β cos θ dθ = (−1)n I0 (β) In (β) = (−1)n I0 (β)2 ŵβ (n).
12


Plugging this and κ(wβ ) = I0 (β)−2 into (32) yields E[∥∇F ∥2 ] ≤ I08A
·
(β)2

P
n∈Z

(−1)n ŵβ (n)A

P
n∈Z

ŵβ (n)A

≤ I08A
(β)2

(since ŵβ (n) = In (β)/I0 (β) > 0 for all n ∈ Z and β > 0), proving (30).
(ii) Oddness of hw and evenness of ρq give E[F ] = 0. Expanding E[F 2 ] = A Eρq [h2w ] + A(A −
1)Eρq,q′ [hw (θ1 )hw (θ2 )] and using Ew [hw (θ)einθ ] = i Ew [hw (θ) sin(nθ)] (since hw is odd) yields
P
A−2 (E [h sin(nθ)])2 , proving (31).
Eρq,q′ [hw (θ1 )hw (θ2 )] = − Z2A ∞
w w
n=1 ŵ(n)
A−1 .
Proof of Theorem 1.5. For any even w > 0 with ŵ(n) > 0 (n ∈ Z), let DA := 2 ∞
n=1 ŵ(n)
P∞
2
A
By (28), ZA = 1 + 2 n=1 ŵ(n)A ≤ 1 + DA and Eρq [h2w ] ≥ 1−D
ZA Ew [hw ]. For the cross-term
in (31), Cauchy–Schwarz and | sin(nθ)| ≤ n| sin θ| (for all n ≥ 1) give

P

2

Ew [hw (θ) sin(nθ)]

≤ Ew [h2w ] Ew [sin2 (nθ)] ≤ n2 Ew [h2w ] Ew [sin2 θ].
−2/β

U(1)

I1 (β)
For both Wilson wβ (Ewβ [sin2 θ] = βI
< β1 ) and heat-kernel p1/(2β) (E[sin2 θ] = 1−e2
0 (β)

we have Ew [sin2 θ] < β1 . Setting SA := 2(A−1)
β

< β1 ),

P∞

2
A−2 , (31) gives
n=1 n ŵ(n)

VarµT2 ,U(1),w (F ) ≥ A Ew [h2w ]
L

1 − DA − SA
.
1 + DA

(33)

(i) Wilson U(1) (β ≥ 10, A = L2 ≥ 36β). We first note the self-contained 5-line heatU(1)
U(1)
kernel minorization wβ (θ) ≥ 45 p1/(2β) (θ) for all β ≥ 10: substituting u = 2 sin(θ/2) ∈ [0, 2]
in e−β I0 (β) = π1

R π −β(1−cos θ)
2
e
dθ and splitting at u = 1 (where (1 − u2 /4)−1/2 ≤ 1 + u on
0

U(1)

4

−β I (β) ≤ √ 1 (1 + 1 ) + 2 e−β/2 , while p
[0, 1] and 12 (1 − u2 /4)−1/2 du = 2π
0
3 ) gives e
4β
3
1/(2β) (θ) =
2πβ
√
√
√
P
2
2
2πβ k∈Z e−β(θ+2πk) /2 ≤ 2πβ(1 + 3e−(π /2−2)β )e−β(1−cos θ) on [−π, π]; since βe−β/2 deU(1) U(1)
creases for β > 1, evaluating at β = 10 gives wβ /p1/(2β) > 0.942 > 45 for all β ≥ 10 (C05).
Because cos(nθ) is 2π-periodic for every integer n ≥ 1, integrating 1 − cos(nθ) ≥ 0 against
U(1)
U(1)
wβ ≥ 45 p1/(2β) has zero wrap-around error:

R

1 − ŵβ (n) ≥


4
2
1 − e−n /(2β)
5

(∀n ≥ 1, ∀β ≥ 10).

1
Set y := A−2
≥ 35.8 (integer shadow: torus_y_lower_bound_358), so A−1
≤ y + 10
(integer
β
β
shadow: torus_y_plus_tenth):
√
−u
−2
−2 2
n2
• Zone 1 (1 ≤ n ≤ 2 β): u = 2β
≤ 2, so 1−eu ≥ 1−e2 gives ŵβ (n) ≤ 1 − 54 · 1−e4 nβ ≤
2

2

1
1
)e−0.172yn is strictly decreasing for all y ≥ 35.8 > 0.172
e−0.172 n /β (C05). Since y 7→ (y + 10
and n ≥ 1, the Zone-1 contribution to SA is maximized at y = 35.8 and bounded by < 0.153
(C05).
√
• Zone 2 (2 β < n ≤ 2β): u > 2, so ŵβ (n) ≤ 1 − 54 (1 − e−2 ) < 0.31 (C05). The contribution
to SA is at most 2(A−1)
· 2β · (2β)2 · (0.31)A−2 = 16β 2 (A − 1)(0.31)A−2 , strictly decreasing
β
in A ≥ 36β and in β ≥ 10, hence < 16 · 100 · 359 · (0.31)358 < 10−20 (C05).
• Zone 3 (n > 2β): Integration by parts once (sin(nπ) = 0) gives

ŵβ (n) =

β
πnI0 (β)

Z π
0

sin(nθ) sin θ eβ cos θ dθ ≤

β
.
n

Since A ≥ 360 and A − 5 > 2β (integer shadow: torus_zone3_denominator_clearance),
P
2β
we have n>2β n−(A−4) ≤ (2β)−(A−4) (1 + A−5
) ≤ 2(2β)−(A−4) , so Zone 3 contributes at
most
4(A − 1)β A−3 (2β)−(A−4) = 64(A − 1)β 2−A ≤ 64 · 359 · 10 · 2−360 < 10−20
(C05).
13


Thus SA < 0.154 uniformly for all β ≥ 10 and all A ≥ 36β, while the identical three-zone estimate
yields DA < 0.005 (C05). Hence (33) gives VarµT2 (F ) ≥ 1−0.005−0.154
A Ewβ [h2β ] > 45 A Ewβ [h2β ]
1.005
L

(C05, Lean torus_wilson_variance_floor_four_fifths). Dividing by (30) (≤ I08A
) and
(β)2
I0 (β)
applying Lemma 2.1(iii) (Ewβ [h2β ] ≥ βI
(1 − I0 (β)−2 )2 ) cancels A identically and proves (16)
1 (β)
√
for every L ≥ ⌈6 β⌉.
2
(ii) Heat-kernel U(1) (β ≥ 2, A = L2 ≥ 36β). Here ŵ(n) = e−n /(2β) > 0 for all n ∈ Z.
35
A−1
71
A−2
For all β ≥ 2 and A ≥ 36β ≥ 72, we have A−2
≥ 35
2β ≥ 2 and 2β ≥ 4 , with y :=
β
2

and 2(A−1)
≤ 2(y + 12 ). Since y 7→ 2(y + 12 )e−yn /2 decreases for y ≥ 35, C05 certifies SA <
β
99
A Ew [h2w ] (Lean torus_hk_
2·10−6 < 10−3 and DA < 10−7 < 10−3 , so (33) yields VarµT2 (F ) ≥ 100
L

variance_floor_99), while (29) yields E[∥∇F ∥2 ] ≤ 8A κ(w) (1 + DA ) ≤ 8.01A κ(w). Applying
U(1)
Lemma 2.1(iii) (Ew [h2w ] ≥ (1 − κ)2 /I(w)) with I(p1/(2β) ) ≤ β (Lemma 2.2(iii)) and (27) at N = 1
2

1
(κ ≤ CHK β 3/2 e−βπ /2 < 50
, CHK < 99, so (1 − κ)2 > 0.9604) gives
inv
CLS
µT2 ,U(1),HK,β
L


≥

π2
1
(99/100) (1 − κ)2
>
β −5/2 e 2 β
8.01 β κ
1000

(C05: 0.001226
> 10−3 ; Lean torus_hk_const_1000), proving (17) for every β ≥ 2 and every
√
L ≥ ⌈6 β⌉.

6

Formal Verification Boundary and Open Problems

6.1

Exact Scope of Machine Verification

All verification artifacts are archived under the MIT license in the companion repository https:
//github.com/lluiseriksson/ym2d-openbox-harmonic-lsi. To maintain an exact separation
between machine-checked discrete algebra, outward-rounded interval enclosures, and classical
analysis:
• Standalone pure-Init Lean 4.36.0 (YM2DOpenBoxHarmonicLSI.lean): 24 public theorems compiled under -DwarningAsError=true (leanprover/lean4:v4.36.0) with zero
external imports, audited via AuditAxioms.lean (lean/audit_axioms_output.txt) with
zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool. These consist of
(a) universal Nat lattice-incidence, Weyl dimension-counting, Lagrange multiplicity, harmonicmoment algebra, and integer-β torus index shadows; and (b) cleared-denominator integer
checks whose real-number bracket hypotheses appear explicitly as free Nat parameters discharged one-to-one in Python. Lean certifies no real-number or transcendental inequality.
• 50-digit interval and exact-rational verifier (verify_zero_float.py): 576 total checks
(PASS_INTERVAL_AND_EXACT_Q, mpmath 1.3.0, 7/7 pytest -v -W error, AST_AUDIT =
(0,0,0) enforcing zero Python float() calls, zero float literals, and zero math references).
All numerical assertions operate directly on 50-digit outward-rounded mpmath.iv interval
endpoints (.a/.b), while human-readable 10-digit decimal summaries and SHA-256 digests
of all four source/audit files are archived in certificates/report.json. Specifically: 45
analytic all-β load-bearing 50-digit outward-rounded mpmath.iv checks plus 12
diagnostic/barrier-table interval checks (57 interval checks total) across C02 (9 ana1
1
lytic + 3 diagnostic: Theorem 1.2 constants > 30
, > 200
, ratio < 38), C03 (10 analytic + 5
1
Wil
diagnostic: Theorem 1.3(iii) all-N heat-kernel constant > 450
, π 2 /4 > 2.467, and ∆HK
N /∆N
2
for N = 1, . . . , 5), C04 (9 analytic + 4 diagnostic: Lagrange π /6 < 2, explicit U(2) constant
1
, and ∆1 , . . . , ∆4 ), and C05 (17 analytic: Theorem 1.5 all-volume T2L Wilson variance
> 600
1
1
floor > 54 , onset clearance > 200
, and heat-kernel constant > 1000
retaining (1 − κ)2 ); plus
C01 (494 exact int/Fraction checks including exact Selberg integrals J1 = 2, J2 = 38 ,
64
J3 = 45
) and C06 (25 checks: AST + 24 Lean theorems).
14


• Classical analytic proofs (Sections 2–5): All lower bounds, the sub-critical upper
bound of Theorem 1.2(i), and the onset-scale separation of Theorem 1.2(iii) are proved in
full in this paper modulo cited classical published results (Muckenhoupt [5], Bakry–Gentil–
Ledoux [1], and Soni [7]); only the conditional two-sided Θ(β) synthesis in Remark 1.4
invokes the archival upper bound [4].
Table 1: Summary of open-box (ΛL ) and all-volume periodic-torus (T2L ) bounds proved in Theorems 1.1–1.5 (45 analytic all-β load-bearing + 12 diagnostic 50-digit mpmath.iv checks; 576 total
checks; 24 pure-Init Lean 4.36.0 theorems).
Group / Action
Wilson U(1)
Wilson U(1)
Wilson U(2)

Geometry

Wilson U(1)
Heat-Kernel U(1)

6.2

inv ≥ C inv )
Proved Bound (CLS
P

β ≥ 2, 1 ≤ L ≤ 21 I0 (β)

(L+1)2
π 2 (L+1)2
(upper ≤
)
30β
8β
1
1 −2 2β
≥ 200
β −2 e2β (∼ 8π
β e )
1
β −4 e2β
≥ 600
Wil
2
Wil
≥ cN β −(N /2+2) e∆N β
2
π
1
≥ 450
N 3/2 β −5/2 e 2N β
I0 (β)3 (1−I0 (β)−2 )2
1
∼ 20π
β −2 e2β
≥
10βI1 (β)

ΛL (sub-crit.)
ΛL (super-crit.) β ≥ 2, L ≥ I0 (β)
ΛL (L → ∞)
β≥6

Wilson U(N ) (N ≥ 1) ΛL (L → ∞)
Heat-Kernel U(N )

Valid Regime

ΛL (L → ∞)

β ≥ βN
N ≥ 1, β ≥ 2N

p

T2L (all large L) β ≥ 10, L ≥ ⌈6

p

T2L (all large L) β ≥ 2, L ≥ ⌈6

β⌉

2

β⌉

π
1
≥ 1000
β −5/2 e 2 β

Barrier / Scaling
Θ(L2 /β)
2β
2β
π
2N sin2 ( 2N
)β
π2
β
2N

2β
π2
β
2

Open Problems

Open Problem 1. Semisimple groups on simply connected open boxes (SU(2) and
SO(3) on ΛL ): Theorem 1.1 requires a nontrivial continuous character
χ : G → U(1) (dim Z(G) ≥ 1). Determining whether semisimple groups
(dim Z(G) = 0) such as SU(2) or SO(3) have polynomial or exponential
volume-uniform supL≥1 CLS (µΛL ,G,β ) on simply connected open boxes ΛL
remains completely open.
Open Problem 2. Exact thermodynamic-limit exponent for 2D Wilson U(1): While
Theorems 1.2 and 1.5 prove the lower barrier 2β on both ΛL and T2L (matching the single-plaquette instanton cost 1 − cos π = 2), narrowing the upper
bound 35β of [4] down to 2β remains open.
Open Problem 3. Higher-dimensional U(1) and U(N ) (d = 3): In d = 3, compact U(1)
lattice Yang–Mills exhibits a Polyakov mass gap m(β) ≍ e−cβ for all β >
0, whereas Bianchi constraints couple adjacent plaquettes; extending the
harmonic-potential method to d = 3 open cubes remains open.

References
[1] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
Grundlehren der mathematischen Wissenschaften 348, Springer, 2014.
[2] L. Eriksson, Linear-Exponent All-Coupling Log-Sobolev Inequalities for Two-Dimensional
Lattice Yang–Mills Theory via Multiscale Dyadic Renormalization, AIRR.SCIENCE Record
ARR-2026-4YCG5SA1MT9FF94A (December 11, 2026), https://airr.science/papers/
ARR-2026-4YCG5SA1MT9FF94A/.
[3] L. Eriksson, Sharp All-Coupling Log-Sobolev Laws, the All-Rank Wilson-vs.-Heat-Kernel LSI
Chasm, and the Open-vs.-Periodic Topological Freezing Dichotomy in 2D Lattice Yang–Mills
Theory, AIRR.SCIENCE Record ARR-2026-6T90JZ8PJY9MCVF1 (December 9, 2026), https:
//airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/.

15


[4] L. Eriksson, Universal Linear-Exponent Log-Sobolev Inequalities on Periodic TwoDimensional Tori for Every Compact Lie Group and Exact Θ(β) Wilson TopologicalFreezing Laws, AIRR.SCIENCE Record ARR-2026-2N1M46ZTAB8CP9D1 (December 12, 2026),
https://airr.science/papers/ARR-2026-2N1M46ZTAB8CP9D1/.
[5] B. Muckenhoupt, Hardy’s inequality with weights, Studia Math. 44 (1972), 31–38.
[6] L. Piazza and H. Shen, Log-Sobolev inequalities for two-dimensional lattice Yang–Mills,
arXiv:2610.35286 (October 26, 2026).
[7] R. P. Soni, On an inequality for modified Bessel functions, J. Math. and Phys. 44 (1965),
406–407.

16
