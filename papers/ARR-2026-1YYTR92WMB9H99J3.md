# Pythagorean Exponential Clustering, Minkowski Spacetime Decay, and Sharp Power-Law Bounds for Gapped Quantum Many-Body Systems via the Cauchy-Carleman-Bessel Contour

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1YYTR92WMB9H99J3/](https://airr.science/papers/ARR-2026-1YYTR92WMB9H99J3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1YYTR92WMB9H99J3/ARR-2026-1YYTR92WMB9H99J3-v1.pdf](https://airr.science/papers/ARR-2026-1YYTR92WMB9H99J3/ARR-2026-1YYTR92WMB9H99J3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1YYTR92WMB9H99J3` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Quantum statistical mechanics, Many-body quantum physics, Complex analysis
- **Keywords:** exponential clustering, Lieb-Robinson bounds, Cauchy-Carleman-Bessel contour, Pythagorean correlation length, Minkowski spacetime clustering, gapped quantum many-body systems, Gaussian filter barrier, long-range interactions, Wightman-Bessel extremality, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.72/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261yytr92wmb9h99j3.v1](https://n2t.net/ark:/77985/a1arr20261yytr92wmb9h99j3.v1)

## How to Cite

> Lluis Eriksson (2026). Pythagorean Exponential Clustering, Minkowski Spacetime Decay, and Sharp Power-Law Bounds for Gapped Quantum Many-Body Systems via the Cauchy-Carleman-Bessel Contour. AIRR.SCIENCE, ARR-2026-1YYTR92WMB9H99J3 (v1). https://airr.science/papers/ARR-2026-1YYTR92WMB9H99J3/

```bibtex
@article{arr_2026_1yytr92wmb9h99j3,
  author  = {Lluis Eriksson},
  title   = {{Pythagorean Exponential Clustering, Minkowski Spacetime Decay, and Sharp Power-Law Bounds for Gapped Quantum Many-Body Systems via the Cauchy-Carleman-Bessel Contour}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1YYTR92WMB9H99J3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1YYTR92WMB9H99J3/},
}
```

## Abstract

For a gapped quantum many-body system with spectral gap Delta > 0 above its ground-state manifold and Lieb-Robinson bound ||[A(t), B]|| <= C_LR ||A|| ||B|| min(1, e^{mu(v|t| - r)}), the classical Hastings-Koma (2006) and Nachtergaele-Sims (2006) clustering theorems establish ground-state correlation length xi_HKNS = 2v/Delta + 1/mu, suffering a persistent factor-of-2 loss relative to the relativistic Fredenhagen correlation length v/Delta as Delta/(mu v) -> 0. We resolve this twenty-year factor-of-2 gap by introducing an explicit cut-plane analytic kernel, the Cauchy-Carleman-Bessel (CCB) kernel K_{T,Delta,s}(z) = e^{Delta sqrt(T^2 - z^2)} / ((z - s) sqrt(T^2 - z^2)), proved via displaced poles z = s +/- i eta (eta -> 0+), the Poisson kernel, dominated convergence, and an exact closed-form tail integral without assuming boundedness of H. First, we prove the Pythagorean exponential clustering theorem: for arbitrarily degenerate ground-state spaces (dim P_0 >= 1), the symmetrized excited-sector correlator decays as |C_sym(A, B)| <= (M_avg + C_LR/(2 pi)) (1 + (Delta/(mu v))^2)^{1/4} sqrt(pi v / (Delta r)) e^{-r / xi_opt} (with an explicit uniform constant when r is small), where the correlation length obeys the exact Pythagorean law xi_opt = sqrt((v/Delta)^2 + (1/mu)^2), eliminating the factor-of-2 loss universally, attaining a peak ratio sqrt(5) ~ 2.236x over xi_HKNS at rho = mu v/Delta = 2, and sharpening quasi-degenerate ground-band clustering constants to sqrt(pi)/2. Second, we prove three sharpness and extremality theorems: (i) an exact piecewise Gaussian-filter barrier showing that every bilateral Gaussian kernel is limited to E*(rho) = mu r/(1+rho^2) for rho <= 1 and mu r/(2 rho) for rho > 1 (peaking at the golden ratio phi = (1+sqrt(5))/2 over HKNS at rho = phi-1, strictly dominated by the CCB exponent for all rho > 0); (ii) exact lattice Klein-Gordon saturation with non-asymptotic gap Delta/(2 sqrt(3)) and continuum limit Delta/c, complemented by a 1D transverse-field Ising model (TFIM) exact-diagonalization benchmark; and (iii) Wightman-Bessel K_0 extremality proving that no causal contour method can surpass Delta T asymptotically. Third, evaluating the CCB contour at s in (-T_*, T_*) yields Minkowski spacetime clustering with effective cone velocity v_eff = sqrt(v^2 + (Delta/mu)^2), collapsing cleanly to the exact relativistic spacetime rate Delta sqrt(r^2 - c^2 s^2)/c as mu -> infinity. Fourth, transferring the CCB kernel to long-range interactions gives the Pythagorean power-law exponent alpha_eff = (Delta / sqrt(Delta^2 + v^2)) alpha for logarithmic light cones, sharpens the linear-cone prefactor to (pi^2/4)^{gamma/2} with undegraded r^{-alpha} decay, and yields sharp stretched-exponential bounds. All algebraic identities, interval enclosures, many-body benchmarks, and discrete formalizations are certified across four independent verification layers including 22 pure-Init Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-1YYTR92WMB9H99J3 v1 [Mathematical physics] 16 Dec 2026

Pythagorean Exponential Clustering, Minkowski
Spacetime Decay,
and Sharp Power-Law Bounds for Gapped Quantum
Many-Body Systems
via the Cauchy–Carleman–Bessel Contour
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026
Abstract
In the classical exponential clustering theorems of Hastings and Koma (2006) and Nachtergaele and Sims (2006), a spectral gap ∆ > 0 above the ground state of a quantum lattice Hamiltonian together with a Lieb–Robinson bound ∥[A(t), B]∥op ≤ C∥A∥∥B∥(eµv|t| − 1)e−µr implies
1
exponential decay of connected equal-time correlations with correlation length ξHKNS = 2v
∆ + µ.
In the continuum and near-critical limit ∆/(µv) → 0, this bound loses an exact factor of
2 relative to the relativistic Klein–Gordon and Fredenhagen value v/∆, an obstruction enforced by Hardy’s uncertainty principle on the bilateral Gaussian filter used in Fourier-based
proofs. Here we replace the Gaussian filter by an exact contour identity on the cut complex plane ΩT = C√\ ((−∞, −T ] ∪ [T,√∞)) driven by the Cauchy–Carleman–Bessel kernel
KT,∆,s (z) = exp(∆ T 2 − z 2 )/((z − s) T 2 − z 2 ), proved via displaced-pole residues, Poissonkernel limits, and Lebesgue dominated convergence without requiring boundedness of the
Hamiltonian. From this single mechanism we establish four non-asymptotic theorems. First
(Theorem 1.1), for any arbitrarily degenerate gapped ground space P0 = ker(H − E0 ) (without uniqueness or commutation AP0 B = BP0 A), the symmetrizedpconnected correlation
Csym (A, B) decays with the Pythagorean correlation length ξopt = (v/∆)2 + (1/µ)2 and
asymptotic prefactor
strictly improving ξHKNS across all (∆, µ, v) ∈ (0, ∞)3
√ Mavg ≤ ∥A∥∥B∥,
√
by a factor in (1, 5] (attaining 5 uniquely at µv/∆ = 2 and converging to 2 as ∆/(µv) → 0),
reducing directly to Fredenhagen’s optimal relativistic constant 1 as µ → ∞, and extending
to quasi-degenerate topological bands of width W > 0 (Corollary 1.2). Second (Theorem 1.3),
we prove the exact piecewise Gaussian–Hardy barrier within the bilateral Gaussian-filter
model, supα,T >0 EGauss (α, T ) = µr/(1 + ρ2 ) for ρ = µv/∆ ≤ 1 and ∆r/(2v) for ρ > 1
(strictly beaten by our Pythagorean rate for every ρ > 0), and establish exact saturation
of the constant 1 in v/∆ via the 1D lattice Klein–Gordon Weyl algebra, spatially mollified (1 + 1)D Wightman–Bessel correlators, and a 1D transverse-field Ising benchmark.
Third (Theorem
the pole to s ∈ (−T∗ , T∗ ) yields Minkowski
spacetime clusterp
p 1.4), shifting

2 − v 2 s2 with effective light-cone velocity v
2 + (∆/µ)2 throughing exp − v∆
r
=
v
eff
eff
eff
out the entire exterior cone |s| < r/veff . Fourth (Theorem 1.5), the same contour raises
∆
the Hastings–Koma long-range power-law clustering exponent from αHK = ∆+2v
α to the
√
∆
Pythagorean exponent αeff = √∆2 +v2 α (again gaining up to 5), preserves the exact exponent r−α up to (log r)γ/2 under linear-cone algebraic tails |t|γ /rα , and achieves the same
η
Pythagorean gain for stretched-exponential interactions e−µr . Integer-arithmetic shadows of all 22 homogeneous polynomial cores are formally verified in standalone pure-Init
Lean 4.36.0 (axioms strictly in {propext, Quot.sound}, zero Mathlib), accompanied by zerofloat symbolic verification, 75-digit interval arithmetic, and exact many-body benchmarks
at https://github.com/lluiseriksson/pythagorean-exponential-clustering-lean4
(tag v1.0.0).

1


1

Introduction and Main Results

A foundational theorem of quantum many-body physics asserts that a strictly positive spectral
gap ∆ > 0 above the ground state forces connected spatial correlations to decay exponentially
with distance. In relativistic quantum field theory, strict Einstein locality ([A(t), B] = 0 for
|t| < r/c) enabled Fredenhagen [4] to prove the sharp cluster bound
M+ + M−
∆
⟨Ω|AB|Ω⟩ − ⟨Ω|A|Ω⟩⟨Ω|B|Ω⟩ ≤
exp − r ,
2
c


(1)

where M+ = ∥(I − P0 )A∗ Ω∥∥(I − P0 )BΩ∥ and M− = ∥(I − P0 )B ∗ Ω∥∥(I − P0 )AΩ∥, with exact
constant 1 and exact Compton inverse correlation length ∆/c. In non-relativistic quantum lattice
systems, strict light cones are absent. In their landmark papers, Hastings [6], Hastings and
Koma [8] (Theorems 1 and 2), and Nachtergaele and Sims [12] (Theorem 2; see also Nachtergaele,
Ogata, and Sims [11] and the review [14]) replaced Einstein locality by the Lieb–Robinson
bound [10]

∥[A(t), B]∥op ≤ C∥A∥∥B∥ eµv|t| − 1 e−µr
(t ∈ R),
(2)
inside a Gaussian-filtered Fourier representation of the ground-state projector (where v is normalized so that the light-cone exponent is µ(v|t| − r), matching [12, Theorem 2] and [8, Theorem 1]
after setting vHK = µv). That synthesis proved exponential clustering for all gapped short-range
lattice systems with correlation length
ξHKNS =

2v
1
+ ,
∆
µ

−1
=
ξHKNS

µ∆
.
∆ + 2µv

(3)

Applying the same Gaussian filter to long-range interactions obeying the exponential-cone
Lieb–Robinson bound ∥[A(t), B]∥op ≤ C∥A∥∥B∥(ev|t| − 1)(1 + r)−α yielded the Hastings–Koma
power-law exponent [8, Theorem 2]
αHK =

∆
α.
∆ + 2v

(4)

Over the past two decades, substantial progress has tightened Lieb–Robinson velocities [13,
14, 17, 2], long-range light cones [3, 9, 16], and frustration-free correlation lengths (ξ = O(∆−1/2 )
via Chebyshev polynomials [5]). Nevertheless, in the general (possibly frustrated) gapped
clustering theorem, the factor of 2 in (3) and (4) has persisted: as ∆/(µv) → 0 (approaching a
quantum critical point or a continuum scaling limit), equation (3) predicts ξHKNS ∼ 2v/∆, twice
the physical Klein–Gordon correlation length v/∆. This loss is structural within the bilateral
Gaussian-filter framework: a Gaussian filter exp(−αt2 ) has frequency tail exp(−∆2 /(4α)) and time
tail exp(−αT 2 ), whose product of exponents is locked by AM–GM (reflecting Hardy’s uncertainty
principle for Gaussians) to 14 ∆2 T 2 , forcing min(∆2 /(4α), αT 2 ) ≤ 12 ∆T (Theorem 1.3(i)). NonGaussian real-line quasi-analytic filters (such as the Gevrey/Ingham filters discussed in [7]) can
approach ∆/v only up to sub-exponential corrections rather than achieving the exact exponential
factor e−∆T .
√
In this monograph, we adapt Fredenhagen’s cut-plane T 2 − z 2 analytic device [4] from strict
Einstein locality to approximate Lieb–Robinson locality on the cut complex plane
ΩT := C \ (−∞, −T ] ∪ [T, ∞)


(T > 0),

using the Cauchy–Carleman–Bessel kernel
√

exp ∆ T 2 − z 2
√
KT,∆,s (z) :=
(z − s) T 2 − z 2

(s ∈ (−T, T )),

(5)

√
where w(z) := T 2 − z 2 denotes the principal holomorphic branch on ΩT satisfying
Re w(z) > 0
√
2
and w(0) = T . While Fredenhagen [4] employed the cut-plane weight exp(∆ T − z 2 ) at s = 0
2


under exact vanishing of the commutator on (−T, T ), extending it to approximate Lieb–Robinson
locality and unequal times s =
̸ 0 combines three exact mechanisms: (a) a displaced-pole residue
and Poisson-kernel derivation on ΩT (requiring no boundedness of H and cancelling the degenerate
ground-space offset c0 identically by oddness at s = 0) governed by the Carleman real-part identity
(u2 − τ 2 )(u2 + t2 ) = T 2 u2 ;R (b) pure oscillation |e∆w(t±i0) | = 1 on |t| > T together with the exact
tail-integral cancellation |t|>T |t−s|√dtt2 −T 2 = √T 2π−s2 and finite Hilbert transform vanishing for
all s ∈ (−T, T ); (c) under the trigonometric substitution t = T sin θ, the interior
Lieb–Robinson
p
exponent becomes ∆T cos θ + µvT sin θ, whose exact angular maximum T ∆2 + (µv)2 yields a
Pythagorean (ℓ2 ) coupling of v/∆ and 1/µ in place of the classical ℓ1 sum (3).

1.1

Standing Setting and Notation

Let H be a self-adjointR operator (not assumed bounded) on a complex Hilbert space H with spectral
decomposition H = R λ dEH (λ), ground-state energy E0 = inf Spec(H) > −∞, ground-space
spectral projection P0 := EH ({E0 }), and spectral gap ∆ > 0, meaning
Spec(H) ⊆ {E0 } ∪ [E0 + ∆, ∞).

(6)

For bounded operators A, B ∈ B(H), write A(t) := eiHt Ae−iHt (t ∈ R). Given any normalized
ground state ψ ∈ Ran(P0 ) (∥ψ∥ = 1), define the two one-sided dynamical connected correlators
F+ (z) := ⟨ψ|A(I − P0 )e−i(H−E0 )z B|ψ⟩

(Im z ≤ 0),

(7)

F− (z) := ⟨ψ|B(I − P0 )e+i(H−E0 )z A|ψ⟩

(Im z ≥ 0),

(8)

the symmetrized connected correlation function at time offset s ∈ R,
Csym (A(s), B) :=


F+ (s) + F− (s)
1
= ⟨ψ| A(s)(I − P0 )B + B(I − P0 )A(s) |ψ⟩,
2
2

(9)

the ground-space commutator offset c0 := ⟨ψ|(AP0 B − BP0 A)|ψ⟩, and the excitation amplitudes
M+ := ∥(I − P0 )A∗ ψ∥ ∥(I − P0 )Bψ∥,
M + + M−
≤ ∥A∥∥B∥.
Mavg :=
2

M− := ∥(I − P0 )B ∗ ψ∥ ∥(I − P0 )Aψ∥,

(10)

When the ground state is unique (P0 = |ψ⟩⟨ψ|), c0 = 0 identically; if in addition [A, B] = 0,
then F+ (0) = F− (0) and Csym (A, B) = ⟨ψ|AB|ψ⟩ − ⟨ψ|A|ψ⟩⟨ψ|B|ψ⟩ is the ordinary connected
correlation function.

1.2

Statements of the Four Main Theorems

Theorem 1.1 (Pythagorean Exponential Clustering for Degenerate Ground Spaces). Assume (6),
let ψ ∈ Ran(P0 ) be any normalized ground state (of arbitrary degeneracy dim Ran(P0 ) ≥ 1, with
no assumption on c0 ), and let A, B ∈ B(H) obey the Lieb–Robinson bound (2) for constants
C, µ, v, r > 0. Define the dimensionless velocity-to-gap ratio ρ := µv/∆ ∈ (0, ∞), the saddle angle
θ∗ := arctan ρ ∈ (0, π/2), the Pythagorean correlation length
ξopt :=

s

v
∆

2

+

 2
1

µ

,

−1
ξopt
=p

µ∆
∆2 + (µv)2

µ
=p
,
1 + ρ2

(11)

and the explicit non-asymptotic prefactor function (R := µr > 0)
!
√
R sin θ∗
π
θ∗ sin θ∗
−2R sin2 (θ∗ /4)
√ +
Ψ(ρ, R) := min
,
Re
.
2
2π
2 sin(θ∗ /2) R

3

(12)


Then the equal-time symmetrized connected correlation satisfies


Csym (A, B) ≤ Mavg + C∥A∥∥B∥ Ψ(ρ, µr) exp −

r

!

ξopt

(13)

.

Moreover:
(i) Exact asymptotic Fredenhagen constant. For fixed (∆, µ, v), Ψ(ρ, µr) = O((µr)−1/2 ) →
0 as r → ∞, so the asymptotic prefactor is Mavg ≤ ∥A∥∥B∥. In the relativistic limit µ → ∞
at fixed (r, v, ∆), ξopt → v/∆ and Ψ(ρ, µr) → 0, recovering (1) with exact constant 1.
(ii) Strict universal dominance over ξHKNS . For every (∆, µ, v) ∈ (0, ∞)3 ,
1<
with equality ξHKNS /ξopt =

√

√
ξHKNS
2ρ + 1
=p 2
≤ 5,
ξopt
ρ +1

(14)

5 ≈ 2.2361 if and only if ρ = 2, and limρ→∞ ξHKNS /ξopt = 2.

Corollary 1.2 (Quasi-Degenerate Isolated Spectral Bands). Suppose Spec(H) ⊆ [E− , E+ ] ∪
[E+ + ∆, ∞) with band width W := E+ − E− ≥ 0 and gap ∆ > 0, let PI0 := EH ([E− , E+ ]),
and let ψ ∈ Ran(PI0 ) be a normalized eigenstate of H with eigenvalue E ∈ [E− , E+ ]. Define
Mavg,I0 := 12 ∥(I − PI0 )A∗ ψ∥∥(I − PI0 )Bψ∥ + ∥(I − PI0 )B ∗ ψ∥∥(I − PI0 )Aψ∥ ≤ ∥A∥∥B∥ and
Csym,I0 (A, B) := 12 ⟨ψ|(A(I − PI0 )B + B(I − PI0 )A)|ψ⟩. Under (2), we have
! √
s


π W
r
r
+
∥A∥∥B∥. (15)
Csym,I0 (A, B) ≤ Mavg,I0 + C∥A∥∥B∥ Ψ(ρ, µr) exp −
ξopt
2 ∆ ξopt
In particular, for topologically ordered phases on a finite torus of linear size L with exponentially
small splitting W = O(e−L/ξ0 ), the exponential term dominates and preserves the Pythagorean
correlation length ξopt across separations r ≲ (ξopt /ξ0 )L (up to logarithmic corrections), where
the band-width floor remains subordinate to e−r/ξopt .
Theorem 1.3 (Sharpness, Physical Saturation, and the Exact Gaussian–Hardy Barrier). The
factor of 1 in the limit lim∆/(µv)→0 (∆ξopt /v) = 1 is sharp, and the Cauchy–Carleman–Bessel
contour strictly overcomes the optimal barrier within the bilateral Gaussian-filter model:
(i) Exact Gaussian–Hardy barrier. Let
∆2
EGauss (α, T ) := min
, αT 2 , µr − max (µvt − αt2 )
4α
t∈[0,T ]

!

be the modeled decay exponent of a bilateral Gaussian filter exp(−αt2 ) truncated at |t| = T
under (2). Then for all ∆, µ, v, r > 0 (ρ = µv/∆),
∗
EGauss
:=

sup

α>0, T >0

EGauss (α, T ) =

 µr


 1 + ρ2 ,

0 < ρ ≤ 1,

∆r
µr



=
,

ρ > 1.

2v

2ρ

(16)

∗
∗
In particular, the optimal Gaussian correlation
length ξGauss
:= r/EGauss
beats ξHKNS by a√peak
√
1+ 5
factor equal to the golden ratio φ = 2 ≈ 1.6180, attained uniquely at ρ = φ − 1 = 5−1
2 .
p
∗
∗
2
Moreover, the Pythagorean exponent ECCB := r/ξopt = µr/ 1 + ρ strictly dominates EGauss
for every ρ > 0:
p
√

1 + ρ2 ∈ (1, 2], 0 < ρ ≤ 1,


∗
∗
ECCB
ECCB
=
lim
= 2.
(17)
√
2ρ
∗
ρ→∞ E ∗

EGauss

∈
(
2,
2),
ρ
>
1,
Gauss
p
1 + ρ2

4


(ii) Lattice Klein–Gordon dispersion bound q
and saturation. For the 1D massive lattice

Klein–Gordon chain with dispersion ω(k) = ∆2 + 4J 2 sin2 (k/2) (∆, J > 0), every µ > 0
obeys maxk∈[−π,π] | Im ω(k + iµ)| ≤ 2J sinh(µ/2), yielding the Lieb–Robinson velocity upper
iλqx . Optimizing Theorem 1.1
bound vKG (µ) = 2J
µ sinh(µ/2) for bounded Weyl observables e
over µ > 0 yields the two-sided asymptotic
−1

sup ξopt (µ)
µ>0

∆2
∆
∆
=
+O
= sup q
1− √
J
J2
2 3J
µ>0
∆2 + 4J 2 sinh2 (µ/2)
µ∆

!!

(18)

as ∆/J → 0+ , matching the exact ground-state correlation rate κKG = 2 arsinh(∆/(2J)) =
∆
1
2
−1 → ∆/c in
J (1 − 24 (∆/J) + · · · ) to leading order (exact ratio 1), and achieving (aξopt )
physical length units in the continuum limit a → 0, J = c/a.
x
(iii) 1D transverse-field Ising benchmark. For HTFIM = − j (Jσjx σj+1
+ hσjz ) (h > J >
0), the spectral gap is ∆ = 2(h − J), the exact Bogoliubov quasiparticle group velocity is
vg = maxk |ε′ (k)| = 2J (independent of h > J), the BdG fermion generator obeys the
Lieb–Robinson velocity bound vBdG (µ) = 2J
µ sinh µ for all µ > 0, and the exact paramagnetic
TFIM
order-parameter decay rate κTFIM = log(h/J) = log(1+∆/vg ) satisfies lim∆/vg →0+ κ∆/v
= 1.
g

P

(iv) Abstract Wightman–Bessel extremality. In the strict light-cone class (µ → ∞, i.e.,
F+ (t) = F− (t) on (−T, T ), Hilbert-space excitation amplitudes M+ = M− = 1, spectral
support in [∆, ∞)), spatially mollified (1 + 1)D Klein–Gordon Wightman correlators FT,ε (z)
satisfy


− log |F (0)|
log(∆T ) T →∞
inf
≤1+O
−−−−→ 1.
(19)
F admissible
∆T
∆T
Theorem 1.4 (Minkowski Spacetime Light-Cone Clustering for Unequal-Time Correlations).
Assume (6), let ψ ∈ Ran(P0 ) be a normalized ground state, and suppose c0 = ⟨ψ|(AP0 B −
BP0 A)|ψ⟩ = 0 (automatic whenever dim Ran(P0 ) = 1). Let g(t) := −⟨ψ|[A(t), B]|ψ⟩ be continuously differentiable on R and obey the Lieb–Robinson bounds
|g ′ (t)| ≤ C1 ∥A∥∥B∥ eµv|t|−µr

|g(t)| ≤ C0 ∥A∥∥B∥ eµv|t|−µr ,

(t ∈ R),

(20)

for constants C0 , C1 , µ, v, r > 0. (For local observables under short-range lattice Hamiltonians,
g ′ (t) = −i⟨ψ|[[H, A](t), B]|ψ⟩ automatically satisfies (20) because [H, A] is itself locally supported.)
Define the effective Pythagorean light-cone velocity and optimal contour radius
s

veff := ∆ ξopt =

v2 +


∆
µ

2

T∗ :=

,

r
µr
.
=p 2
veff
∆ + (µv)2

(21)

Then for every time offset s ∈ (−T∗ , T∗ ), setting δ := 12 (T∗ − |s|) > 0,
2δ
C1 +
Csym (A(s), B) ≤ Mavg + ∥A∥∥B∥
π
"

4δ∆T∗
p
+
π T∗2 − s2

∆q 2
2 s2 .
× exp −
r − veff
veff


p

T∗2 − s2
δ

!

!#

C0
(22)


In the relativistic limit µ → ∞ with g(t) ≡ 0 on (−r/c, r/c), equation (22) collapses
identically
√

to the exact Minkowski–Fredenhagen bound |Csym (A(s), B)| ≤ Mavg exp − ∆c r2 − c2 s2 for all
|s| < r/c.
Theorem 1.5 (Pythagorean Power-Law and Stretched-Exponential Clustering for Long-Range
Systems). Assume (6), let ψ ∈ Ran(P0 ) be any normalized ground state (of arbitrary degeneracy,
without assuming c0 = 0), and let A, B ∈ B(H).
5


(i) Exponential-cone algebraic tail (Hastings–Koma regime). If the commutator obeys
∥[A(t), B]∥op ≤ C∥A∥∥B∥(ev|t| − 1)(1 + r)−α for C, v, α, r > 0, then setting ρ1 := v/∆ and
Rα := α log(1 + r),


Csym (A, B) ≤ Mavg + C∥A∥∥B∥ Ψ(ρ1 , Rα ) (1 + r)−αeff ,

αeff := √

∆
∆2 + v 2

α. (23)

The Pythagorean exponent strictly dominates the Hastings–Koma exponent (4) for all ∆, v > 0:
1<
attaining

√

√
∆ + 2v
αeff
=√
≤ 5,
αHK
∆2 + v 2

5 uniquely at v = 2∆ and converging to 2 as ∆/v → 0.

(ii) Linear-cone algebraic tail (Kuwahara–Saito / Tran et al. regime). If ∥[A(t), B]∥op ≤
C∥A∥∥B∥ |t|γ r−α for |t| ≤ r/vLR with γ ≥ 1, α > 0, and r > 1 large enough that Tlog :=
α
∆ log r ≤ r/vLR , then


C∥A∥∥B∥
γ
Csym (A, B) ≤ Mavg +
Γ
2π
2

 

π2
4



!γ/2

(α log r)γ/2  −α
r ,
∆γ

(24)

preserving the exact algebraic decay exponent α without degradation.
(iii) Stretched-exponential interactions. If ∥[A(t), B]∥op ≤ C∥A∥∥B∥(ev|t| − 1) exp(−µrη )
with η ∈ (0, 1), then
µ∆
Csym (A, B) ≤ Mavg + C∥A∥∥B∥ Ψ(v/∆, µr ) exp − √
rη .
∆2 + v 2


η


(25)

Table 1 summarizes the quantitative improvements established across all four regimes.
Table 1: Comparison between classical Gaussian-filter clustering bounds (Hastings–Koma 2006
/ Nachtergaele–Sims 2006), the optimal Gaussian–Hardy barrier (Theorem 1.3(i)), and the
Cauchy–Carleman–Bessel
(CCB) bounds of Theorems 1.1, 1.4, and 1.5. Here ρ = µv/∆ and
p
veff = v 2 + (∆/µ)2 .
Regime

Classical HKNS (2006) Optimal Gaussian (Thm. 1.3(i)) CCB Contour (This Work)
2

s

 2

2v
1
+
∆
µ
2v
ξ∼
∆

1+ρ
2v
(ρ ≤ 1);
(ρ > 1)
µ
∆
2v
ξ∼
∆

Peak gain over HKNS

1

φ = 1+2 5 ≈ 1.618 (ρ = φ − 1)

1
v 2
+
∆
µ
v
ξ∼
(2× gain)
∆
√
5 ≈ 2.236 (ρ = 2)

Relativistic µ → ∞

e−∆r/(2c)

e−∆r/(2c)

Mavg e−∆r/c (Fredenhagen)

non-Minkowski

exp − v∆
eff

∆2
∆
(v ≤ ∆);
(v > ∆)
∆2 + v 2
2v

√
∆
√
(up to 5×)
2
2
∆ +v

Short-range ξ
Small-gap ∆/(µv) → 0

Unequal-time |s| < r/veff non-Minkowski
Long-range αeff /α

2

∆
∆ + 2v

√


p

2 2
r2 − veff
s


The Cauchy–Carleman–Bessel Contour Representation

All four theorems flow from a single complex-analytic representation on the cut plane ΩT =
C \ ((−∞, −T ] ∪ [T, ∞)). We first establish
√ the exact algebraic and asymptotic properties of the
Carleman square-root function w(z) = T 2 − z 2 .
6


Lemma 2.1 (Carleman Cut-Plane Branch and Uniform Asymptotics). Fix T >√0. For every
z = t + iτ ∈ ΩT , we have T 2 − z 2 ∈
/ (−∞, 0], so the principal square root w(z) := T 2 − z 2 with
Re w(z) > 0 is holomorphic on ΩT and satisfies w(0) = T . Writing w(z) = u + iṽ (u > 0, ṽ ∈ R),
the following hold for all z = t + iτ ∈ ΩT :
(i) Exact algebraic identity: (u2 − τ 2 )(u2 + t2 ) = T 2 u2 .
√
√
(ii) Uniform bounds: |τ | ≤ u ≤ τ 2 + T 2 and, for R := |z| = t2 + τ 2 > 0,
0 ≤ u − |τ | ≤

T2
.
R

(iii) Boundary values along R: For |t| < T , w(t ± i0) =
p

w(t + i0) = −i sgn(t) t2 − T 2 ,

(26)
√

T 2 − t2 > 0. For |t| > T ,
p

w(t − i0) = +i sgn(t) t2 − T 2 .

(27)

In particular, Re w(t ± i0) = 0 and |e∆w(t±i0) | = 1 for every |t| > T and ∆ ∈ R.
Proof. Since T 2 − (t + iτ )2 = (T 2 − t2 + τ 2 ) − 2itτ , its imaginary part vanishes iff t = 0 or τ = 0.
If t = 0, the real part is T 2 + τ 2 > 0. If τ = 0, the real part is T 2 − t2 , which is ≤ 0 iff |t| ≥ T .
Hence T 2 − z 2 ∈
/ (−∞, 0] on ΩT , so the principal branch w(z) = u + iṽ with u > 0 is holomorphic
on ΩT .
Equating real and imaginary parts of (u + iṽ)2 = T 2 − (t + iτ )2 gives u2 − ṽ 2 = T 2 − t2 + τ 2
and uṽ = −tτ . Substituting ṽ = −tτ /u (valid since u > 0) and multiplying by u2 yields
u4 − (T 2 − t2 + τ 2 )u2 − t2 τ 2 = 0 ⇐⇒ (u2 − τ 2 )(u2 + t2 ) = T 2 u2 ,
proving (i) (whose integer polynomial shadow is verified in Lean 4 as carleman_realpart_
identity). Since u > 0, both u2 + t2 > 0 and T 2 u2 > 0, whence u2 − τ 2 > 0, i.e. u > |τ |, and
√
2 u2
2
u2 − τ 2 = uT2 +t
τ 2 + T 2 . Moreover, u2 ≥ τ 2 implies u2 + t2 ≥ τ 2 + t2 = R2 , so
2 ≤ T , i.e. u ≤
0 ≤ u − |τ | =

u2 − τ 2
T 2 u2
T 2u
T2
T2
√
= 2
≤
≤
≤
,
u + |τ |
(u + t2 )(u + |τ |)
u2 + t2
R
u2 + t2

establishing (26). Finally, for t > T and ε ↓ 0, T 2 − (t + iε)2 = −(t2 − T 2 ) − 2itε + ε2 approaches
the negative real axis from the lower √
half-plane (arg → −π + ), so its principal square root has
arg → −π/2+ , giving w(t + i0) = −i t2 − T 2 ; the remaining three signs follow by conjugate
symmetry w(z̄) = w(z) and evenness w(−z) = w(z).
Lemma 2.2 (Exact Tail Integral and Finite Hilbert Transform Cancellation). For every T > 0
and every s ∈ (−T, T ),
dt
π
√
=√
,
2
2
2
T − s2
|t|>T |t − s| t − T
Z T
dt
√
P.V.
= 0.
−T (t − s) T 2 − t2
Z

(28)
(29)

Proof. Set y := s/T ∈ (−1, 1) and rescale t = T u. For u > 1, let q(u) := √
Φ(u) := √ 1

1−y 2

uy−1
√
1−y 2 u2 −1

arctan q(u). Differentiating directly yields

y(u2 − 1) − u(uy − 1)
u−y
q ′ (u) = p
=p
,
3/2
2
2
1 − y (u − 1)
1 − y 2 (u2 − 1)3/2

7

1 + q(u)2 =

(u − y)2
,
(1 − y 2 )(u2 − 1)

and


q ′ (u)
1
= (u−y)√
(verified symbolically in Layer 1). Since y < 1, we have
u2 −1
1−y 2 (1+q(u)2 )
p
arcsin y
q(u) → −∞ as u ↓ 1 and q(u) → y/ 1 − y 2 as u → ∞, so Φ(1+ ) = − √ π 2 and Φ(∞) = √
.
2 1−y
1−y 2

so Φ′ (u) = √
Thus

Z ∞
T

π

+ arcsin(s/T )
dt
1
√
=
Φ(∞) − Φ(1+ ) = 2 √
.
2
2
T
(t − s) t − T
T 2 − s2

Replacing s by −s yields
π
− arcsin(s/T )
dt
√
= 2 √
.
T 2 − s2
−∞ |t − s| t2 − T 2

Z −T

Adding the two pieces cancels ± arcsin(s/T ) identically and proves (28).
For (29), substitute t = T sin θ (θ ∈ (−π/2, π/2)) and s = T sin α (α ∈ (−π/2, π/2)), then
2 dx
set x = tan(θ/2) ∈ (−1, 1) and a = tan(α/2) ∈ (−1, 1). Since dθ = 1+x
2 and sin θ − sin α =
2(x−a)(1−ax)
, partial fractions give
(1+x2 )(1+a2 )

dθ
1 + a2
=
sin θ − sin α
1 − a2


1
a
dx.
+
x − a 1 − ax


Letting ε ↓ 0 on [−1, a − ε] ∪ [a + ε, 1] yields
1 + a2
1−a
1+a
ε↓0
log
+ log
+ O(ε) −−→ 0.
2
1−a
1+a
1−a


2x
′
Since the change of variables t(x) = T 1+x
2 is smooth with t (a) > 0, mapping symmetric intervals
[s − δ, s + δ] to [a − ε− , a + ε+ ] has ε+ /ε− = 1 + O(δ), contributing log(ε+ /ε− ) = O(δ) → 0. This
proves (29).

Proposition 2.3 (Master Cauchy–Carleman–Bessel Contour Identity). Let H be any self-adjoint
operator on H (not assumed bounded) satisfying (6), let ψ ∈ Ran(P0 ) with ∥ψ∥ = 1, and let
A, B ∈ B(H). Fix T > 0.
(i) Equal-time bound (s = 0, arbitrary ground-space degeneracy). Suppose the commuR T |⟨ψ|[A(t),B]|ψ⟩|
√
tator satisfies −T
dt < ∞. Then without assuming c0 = 0 or boundedness of
|t| T 2 −t2
H,
Z T
⟨ψ|[A(t), B]|ψ⟩ −∆(T −√T 2 −t2 )
T
−∆T
√
Csym (A, B) ≤ Mavg e
+
e
dt.
(30)
2π −T |t| T 2 − t2
(ii) Unequal-time bound (s ∈ (−T, T )). Suppose c0 = 0 and g(t) := −⟨ψ|[A(t), B]|ψ⟩
is
√
2
2
continuously differentiable on (−T, T ) with g ∈ L∞ ([−T, T ]). Setting h(t) := g(t) e∆ T −t ,
we have
√
Z
√
T 2 − s2 −∆√T 2 −s2 T
h(t) − h(s)
−∆ T 2 −s2
√
Csym (A(s), B) ≤ Mavg e
+
e
dt . (31)
2π
−T (t − s) T 2 − t2
Proof. By the spectral theorem and (6), the functions F+ (z) and F− (z) in (7)–(8) admit the
spectral representations
F+ (z) =

Z

e
[∆,∞)

−iωz

dµ+ (ω)

(Im z ≤ 0),

F− (z) =

Z
[∆,∞)

e+iωz dµ− (ω)

(Im z ≥ 0),

where µ+ , µ− are complex Borel measures on [∆, ∞) of total variation at most M+ , M− respectively
(by Cauchy–Schwarz on spectral projections). Hence F− is continuous on C+ , holomorphic on
C+ , and obeys |F− (t + iτ )| ≤ M− e−∆τ for all t ∈ R, τ ≥ 0; similarly F+ is continuous on C− ,
holomorphic on C− , and obeys |F+ (t − iτ )| ≤ M+ e−∆τ .
8


Fix s ∈ (−T, T ) and a displaced-pole parameter η > 0. Consider the meromorphic functions
g+,η (z) :=

F− (z) e∆w(z)
(z − s − iη) w(z)

(z ∈ C+ ),

g−,η (z) :=

F+ (z) e∆w(z)
(z − s + iη) w(z)

(z ∈ C− ).

In C+ , g+,η has a single simple pole at z = s + iη with residue F− (s + iη)e∆w(s+iη) /w(s + iη). On
the large semicircular arc |z| = R > max(2T, |s| + η) in C+ , Lemma
2.1(ii) gives |F− (z)e∆w(z) | ≤
√
2 /R
2
2
1/2
∆(u−τ
)
∆T
, while |w(z)| = |T − z |
≥ R2 − T 2 , so |g+,η (z)| = O(R−2 )
M− e
≤ M− e
uniformly in arg z ∈ [0, π]. Around the branch points ±T , |g+,η (z)| = O(|z ∓ T |−1/2 ) is uniformly
integrable. Applying the residue theorem on the counterclockwise boundary of {Im z ≥ δ0 }∩{|z| <
R} (where 0 < δ0 < η and g+,η is holomorphic up to the boundary), letting
√ R → ∞, and then
passing δ0 ↓ 0 via Lebesgue dominated convergence (using |w(t + iδ0 )| ≥ t2 − T 2 for |t| > T
and the uniform |t ∓ T |−1/2 envelope near ±T ) yields
2πi

F− (s + iη) e∆w(s+iη)
=
w(s + iη)

F− (t) e∆w(t+i0)
dt.
−∞ (t − s − iη) w(t + i0)

Z ∞

(32)

Analogously, integrating g−,η clockwise along the boundary of C− ∩ {|z| < R} (so the real axis
runs from −∞ to +∞ and the pole s − iη carries negative orientation) yields
−2πi

F+ (s − iη) e∆w(s−iη)
=
w(s − iη)

F+ (t) e∆w(t−i0)
dt.
−∞ (t − s + iη) w(t − i0)

Z ∞

(33)

Subtracting (33) from (32),
we split the real line into (−T, T ) and {|t| > T }. On (−T, T ),
√
w(t + i0) = w(t − i0) = T 2 − t2 and
(t − s) F− (t) − F+ (t)
η F− (t) + F+ (t)
F− (t)
F+ (t)
−
=
+i
.
2
2
t − s − iη t − s + iη
(t − s) + η
(t − s)2 + η 2


 √ 2 2 √
Because t 7→ F− (t) + F+ (t) e∆ T −t / T 2 − t2 is continuous at t = s (by strong continuity of
e∓i(H−E0 )t ) and integrable on (−T, T ), the Poisson kernel (t−s)η2 +η2 converges as η ↓ 0 to πδ(t − s),
giving
 √ 2 2
 √ 2 2
Z T
F− (s) + F+ (s) e∆ T −s
η F− (t) + F+ (t) e∆ T −t
√
√
dt = iπ
.
lim i
η↓0
(t − s)2 + η 2
T 2 − t2
T 2 − s2
−T

On the left-hand side √
of (32) minus (33), continuity of F± on C∓ and of w at s gives the limit
2
2 √
∆
2πi(F− (s) + F+ (s))e T −s / T 2 − s2 . Moving the Poisson limit to the left-hand side leaves
2πi − πi = πi:
 √ 2 2
F+ (s) + F− (s) e∆ T −s
√
iπ
= lim Iin (η) + lim Itail (η),
(34)
η↓0
η↓0
T 2 − s2
where
√

(t − s) F− (t) − F+ (t) e∆ T −t
√
Iin (η) :=
dt,
(t − s)2 + η 2
T 2 − t2
−T


Z T

Itail (η) :=

Z
|t|>T

"

2

2

F+ (t) e∆w(t−i0)
F− (t) e∆w(t+i0)
−
dt.
(t − s − iη) w(t + i0) (t − s + iη) w(t − i0)
#

For the tails |t| > T , Lemma 2.1(iii) gives |e∆w(t±i0) | = 1 and |w(t ± i0)| =
|t − s ∓ iη| ≥ |t − s|. By dominated convergence and Lemma 2.2 (28),
lim sup |Itail (η)| ≤ (M+ + M− )
η↓0

√
t2 − T 2 , while

dt
π(M+ + M− )
√
= √
.
2
2
T 2 − s2
|t|>T |t − s| t − T

Z

9

(35)


We now evaluate limη↓0 Iin (η) in cases (i) and (ii). Since e±i(H−E0 )t ψ = ψ and e±i(H−E0 )t P0 =
P0 , we have for all t ∈ R:
F− (t) − F+ (t) = ⟨ψ|Bei(H−E0 )t A|ψ⟩ − ⟨ψ|BP0 A|ψ⟩ − ⟨ψ|Ae−i(H−E0 )t B|ψ⟩ + ⟨ψ|AP0 B|ψ⟩
= −⟨ψ|[A(t), B]|ψ⟩ + c0 .
√
∆

(36)

T 2 −t2

c0 e √
Case (i): s = 0. For every η > 0, the integrand t2t+η
is strictly odd on (−T, T ) and
2
T 2 −t2
integrable, so its integral over (−T, T ) vanishes identically for every η > 0 regardless of
c . For
√ 0
T 2 −t2

≤ |⟨ψ|[A(t),B]|ψ⟩|
the commutator term, t ⟨ψ|[A(t),B]|ψ⟩
, which belongs to L1 ([−T, T ], e √T 2 −t2 dt)
|t|
t2 +η 2
by hypothesis. By Lebesgue dominated convergence,
∆

√

2

2

⟨ψ|[A(t), B]|ψ⟩ e∆ T −t
√
dt.
lim Iin (η) = −
η↓0
t T 2 − t2
−T
Z T

∆T

Combining this with (34) and (35) at s = 0 and dividing by 2πeT yields (30).
√
2
2
Case (ii): s ∈ (−T, T ) with c0 = 0. Here F− (t) − F+ (t) = g(t) and h(t) = g(t)e∆ T −t ∈
≤ |h(t)−h(s)|
C 1 ((−T, T ))∩L∞ ([−T, T ]). Write h(t) = (h(t)−h(s))+h(s). Because (t−s)(h(t)−h(s))
|t−s|
(t−s)2 +η 2
is bounded near t = s and belongs to L1 ([−T, T ], (T 2 − t2 )−1/2 dt), dominated convergence gives
(t − s) h(t) − h(s)
dt
√
lim
=
2
2
η↓0 −T
(t − s) + η
T 2 − t2


Z T

Z T

h(t) − h(s)
√
dt.
−T (t − s) T 2 − t2

For the constant piece h(s), choose δ ∈ (0, T − |s|) and split [−T, T ] into [s − δ, s + δ] and its
(t−s)k(s)
complement. Writing k(t) := (T 2 − t2 )−1/2 , on [s − δ, s + δ] the odd term (t−s)
2 +η 2 integrates to
0 for every η > 0, while (t−s)(k(t)−k(s))
is dominated by sup[s−δ,s+δ] |k ′ |. Passing η ↓ 0 gives
(t−s)2 +η 2
T
dt
t−s
√
√
dt = P.V.
=0
lim
2
2
2
2
η↓0 −T ((t − s) + η ) T − t
−T (t − s) T 2 − t2

Z T

Z

√
∆ T 2 −s2
2πe
√
by Lemma 2.2 (29). Combining with (34) and (35) and dividing by
T 2 −s2

3

yields (31).

Proof of Theorem 1.1 and Corollary 1.2

We first record an elementary cosine-parabola inequality used in both Theorem 1.1 and Theorem 1.5.
Lemma 3.1 (Cosine-Parabola Upper Bound). For every ϕ ∈ [−π/2, π/2],
cos ϕ ≤ 1 −

4 2
ϕ ,
π2

equivalently

1 − cos ϕ ≥

4 2
ϕ .
π2

(37)

Proof. By evenness it suffices to prove f (ϕ) := 1 − π42 ϕ2 − cos ϕ ≥ 0 on [0, π/2]. We have f (0) = 0,
f (π/2) = 0, f ′ (ϕ) = sin ϕ− π82 ϕ, and f ′′ (ϕ) = cos ϕ− π82 . Since π82 ∈ (0, 1), f ′′ is strictly decreasing
on [0, π/2] with a unique zero ϕ0 = arccos(8/π 2 ) ∈ (0, π/2), being positive on [0, ϕ0 ) and negative
on (ϕ0 , π/2]. Thus f ′ increases from f ′ (0) = 0 to a positive maximum at ϕ0 and then decreases
to f ′ (π/2) = 1 − π4 < 0. Hence f ′ has a unique zero ϕ1 ∈ (ϕ0 , π/2), so f increases on [0, ϕ1 ] and
decreases on [ϕ1 , π/2], proving f (ϕ) ≥ min(f (0), f (π/2)) = 0 on [0, π/2]. (Additionally certified
on 400 boxes by 75-digit interval arithmetic in Layer 2.)
Proof of Theorem 1.1. By (2), for all t ̸= 0,
⟨ψ|[A(t), B]|ψ⟩
eµv|t| − 1 −µr
1
≤ C∥A∥∥B∥
e
≤ C∥A∥∥B∥ min µv,
eµv|t|−µr ,
|t|
|t|
|t|


10


(38)


using the elementary inequalities ex − 1 ≤ xex and ex − 1 ≤ ex for all x ≥ 0. In particular the
integrability hypothesis
of Proposition 2.3(i) holds for every T > 0. Substituting t = T sin θ
√
(θ ∈ [0, π/2], dt/ T 2 − t2 = dθ) into (30) and using symmetry in t 7→ −t gives
1
Csym (A, B) ≤ Mavg e
min µvT,
e∆T cos θ+µvT sin θ dθ.
sin θ
0
(39)
p
Set Reff (T ) := T ∆2 + (µv)2 and θ∗ := arctan(µv/∆) ∈ (0, π/2), so that cos θ∗ = √ 2∆ 2 ,
−∆T

C∥A∥∥B∥ −∆T −µr
+
e
π

Z π/2


∆ +(µv)

sin θ∗ = √ 2µv

, and
2

∆ +(µv)

∆T cos θ + µvT sin θ = Reff (T ) cos(θ − θ∗ ).
Choosing the optimal contour radius
T∗ := p

µr

(40)

∆2 + (µv)2

yields Reff (T∗ ) = µr =: R, µvT∗ = R sin θ∗ , and
µ∆
r
∆T∗ = p 2
r=
.
2
ξopt
∆ + (µv)
At T = T∗ , the prefactor exponential in (39) becomes e−∆T∗ −R+R = e−r/ξopt , so (39) reduces to
"

C∥A∥∥B∥
Csym (A, B) ≤ Mavg +
π

Z π/2
0

1
min R sin θ∗ ,
e−R(1−cos(θ−θ∗ )) dθ e−r/ξopt . (41)
sin θ


#


We bound the integral in two ways and take the minimum. First, bounding the integrand
θ∗
by R sin θ∗ on [0, π/2] immediately yields π1 · π2 R sin θ∗ = R sin
. Second, split [0, π/2] =
2
[0, θ∗ /2] ∪ [θ∗ /2, π/2]:
• On [0, θ∗ /2], we have θ∗ − θ ≥ θ∗ /2, so 1 − cos(θ − θ∗ ) ≥ 1 − cos(θ∗ /2) = 2 sin2 (θ∗ /4). Using
min(R sin θ∗ , 1/ sin θ) ≤ R sin θ∗ gives
1
π

Z θ∗ /2
0

R sin θ∗ e−R(1−cos(θ−θ∗ )) dθ ≤

θ∗ sin θ∗
2
R e−2R sin (θ∗ /4) .
2π

• On [θ∗ /2, π/2], we have sin θ ≥ sin(θ∗ /2) > 0 and |θ − θ∗ | ≤ π/2. Applying Lemma 3.1
(cos(θ − θ∗ ) ≤ 1 − π42 (θ − θ∗ )2 ) gives
1
π

1 −R(1−cos(θ−θ∗ ))
1
e
dθ ≤
sin
θ
π
sin(θ
θ∗ /2
∗ /2)

Z π/2

Z ∞
−∞

4R

2

e− π2 ϕ dϕ =

√
π
√ .
2 sin(θ∗ /2) R

θ∗
Adding the two pieces and taking the minimum with R sin
establishes (12) and (13).
2
For (i), at fixed (∆, µ, v) the second term in Ψ(ρ, R) decays as O(R−1/2 ) + O(Re−cR )√=
O(R−1/2 ) → 0 as R = µr → ∞; as µ → ∞ at fixed (r, v, ∆), we have θ∗ → π/2, sin(θ∗ /2) → 1/ 2,
sin2 (θ∗ /4) → sin2 (π/8)p> 0, and R = µr → ∞, so Ψ(ρ, µr) → 0 and ξopt → v/∆. For (ii),
ξHKNS /ξopt = (2ρ + 1)/ ρ2 + 1. The exact algebraic identity

5(ρ2 + 1) − (2ρ + 1)2 = (ρ − 2)2 ≥ 0
(whose integer polynomial shadows are verified in Lean 4 as√hkns_over_pythag_le_sqrt5 and
hkns_over_pythag_attains_sqrt5) proves ξHKNS /ξopt ≤ 5 with equality iff ρ = 2, while
(2ρ p
+ 1)2 − (ρ2 + 1) = 3ρ2 + 4ρ > 0 proves strict dominance > 1 for all ρ > 0, and limρ→∞ (2ρ +
1)/ ρ2 + 1 = 2.
11


Proof of Corollary 1.2. Let Hψ = Eψ with E ∈ [E− , E+ ], and define F+ (z) := ⟨ψ|A(I −
PI0 )e−i(H−E)z B|ψ⟩ (Im z ≤ 0) and F− (z) := ⟨ψ|B(I − PI0 )e+i(H−E)z A|ψ⟩ (Im z ≥ 0). Since
(H − E)(I − PI0 ) ≥ (E+ + ∆ − E)(I − PI0 ) ≥ ∆(I − PI0 ), the spectral supports of F± remain
in [∆, ∞) with excitation amplitudes bounded by Mavg,I0 , so the displaced-pole contour identity (34)–(35) of Proposition 2.3 holds verbatim with (E0 , P0 , Mavg ) replaced by (E, PI0 , Mavg,I0 ).
Along t ∈ R,
F− (t) − F+ (t) = −⟨ψ|[A(t), B]|ψ⟩ + c0,I0 + RW (t),
where c0,I0 := ⟨ψ|(API0 B − BPI0 A)|ψ⟩ is independent of t (hence integrates to 0 against the odd
kernel at s = 0) and
RW (t) := ⟨ψ|A e−i(H−E)t − I PI0 B|ψ⟩ − ⟨ψ|B e+i(H−E)t − I PI0 A|ψ⟩.


For every λ ∈ Spec(HPI0 ) ⊆ [E− , E+ ], |λ − E| ≤ E+ − E− = W , so |e∓i(λ−E)t − 1| ≤ W |t| and
hence |RW (t)|/|t| ≤ 2W ∥A∥∥B∥ for all t ̸= 0. Applying this (E, PI0 ) contour identity at T = T∗
and substituting t = T∗ sin θ yields the extra term
2W ∥A∥∥B∥
T∗
π

Z π/2
0

2W ∥A∥∥B∥
e−∆T∗ (1−cos θ) dθ ≤
T∗
π

Z ∞

√

∗ θ2
− 4∆T
π2

e
0

π
dθ =
W
2

s

T∗
∥A∥∥B∥,
∆

using Lemma 3.1 (1 − cos θ ≥ π42 θ2 on [0, π/2]). Since ∆T∗ = r/ξopt , we have W
W
∆

p

T∗ /∆ =

q

r/ξopt , proving (15).

4

Proof of Theorem 1.3: Sharpness and the Gaussian–Hardy
Barrier

4.1

Exact Gaussian–Hardy Barrier (Part (i))

Proof of Theorem 1.3(i). For any α > 0 and T > 0, write
EGauss (α, T ) = min E1 (α), E2 (α, T ), E3 (α, T ) ,


2

2
2
where E1 (α) := ∆
4α , E2 (α, T ) := αT , and E3 (α, T ) := µr − maxt∈[0,T ] (µvt − αt ). First,
1 2 2
E1 (α)E2 (α, T ) = 4 ∆ T enforces the Hardy product obstruction

min(E1 (α), E2 (α, T )) ≤

∆T
2

∀ α, T > 0

(42)

(whose integer shadow is verified in Lean 4 as gaussian_hardy_product_obstruction). We
analyze the two regimes of ρ = µv/∆:
Case 1: ρ > 1. Suppose for contradiction that EGauss (α, T ) > ∆r
2v for some (α, T ). By (42),
∆T
∆r
2 at t = r/v ∈ (0, T ) yields
≥
E
(α,
T
)
>
,
so
T
>
r/v.
Evaluating
µvt
−
αt
Gauss
2
2v
2
maxt∈[0,T ] (µvt − αt2 ) ≥ µr − α(r/v)2 , whence E3 (α, T ) ≤ α(r/v)2 . Multiplying by E1 (α) = ∆
4α
2 2
gives EGauss (α, T )2 ≤ E1 (α)E3 (α, T ) ≤ ∆4vr2 , contradicting EGauss (α, T ) > ∆r
2v . Conversely,
∆v
2
choosing T = r/v and α = 2r gives 2αT = ∆ < µv (since ρ > 1), so µvt − αt peaks on [0, T ] at
∆r
∗
the endpoint t = T , where E1 = E2 = E3 = ∆r
2v . Hence EGauss = 2v for all ρ > 1.
µv
Case 2: 0 < ρ ≤ 1. Set t0 := 2α .
2

2

(µv)
2
• If T ≥ t0 , then maxt∈[0,T ] (µvt − αt2 ) = (µv)
4α , so E3 (α, T ) = µr − 4α . Since ρ E1 (α) +
µr
E3 (α, T ) = µr, we obtain EGauss (α, T ) ≤ min(E1 (α), E3 (α, T )) ≤ 1+ρ2 .

12


2 peaks on [0, T ] at t = T , giving E (α, T ) =
• If T < t0 , set x := 2αT
2
µv ∈ (0, 1). Then µvt − αt

x
x
2−x
2
αT = 2 µvT and E3 (α, T ) = µr − 1 − 2 µvT . Eliminating µvT gives x E2 (α, T ) +
E3 (α, T ) = µr, whence

EGauss (α, T ) ≤ min(E2 (α, T ), E3 (α, T )) ≤

x
1
µr
µr < µr ≤
,
2
2
1 + ρ2

since x < 1 and ρ ≤ 1 implies 1 + ρ2 ≤ 2.
2

2

∆
Conversely, choosing α = ∆ +(µv)
and T = 2α
= ∆22µr∆
gives 2αT = ∆ ≥ µv (since
4µr
+(µv)2
µr
ρ ≤ 1), so T ≥ t0 and E1 = E2 = E3 = 1+ρ2 . This proves (16). For the comparison
∗
∗
∗
between ξHKNS = (2ρ + 1)/µ and ξGauss
= r/EGauss
, on ρ ≥ 1 we have ξHKNS /ξGauss
=
√
2ρ+1
1+ 5
1
3
∗
1 + 2ρ ≤ 2 , whereas on 0 < ρ ≤ 1 we have ξHKNS /ξGauss = 1+ρ2 ; with φ = 2 and
√

ρφ = φ − 1 = 5−1
∈ (0, 1), the exact identity φ(1 + ρ2 ) − (2ρ + 1) = φ(ρ − ρφ )2 ≥ 0
2
∗
(verified symbolically in Layer 1) proves supρ>0 ξHKNS /ξGauss
= φ, attained uniquely at ρ = ρφ .
p
∗
∗
2
Dividing ECCB = µr/ 1 + ρ by EGauss yields (17) immediately (integer dominance shadows verified in Lean 4 as gaussian_barrier_small_rho, gaussian_barrier_large_rho, and
gaussian_barrier_upper_two).

4.2

Lattice Klein–Gordon Exact Dispersion Bound and Saturation (Part (ii))

Proof of Theorem 1.3(ii). Consider the 1D massive harmonic lattice (lattice Klein–Gordon chain)
with Hamiltonian
HKG =


1 X 2
px + ∆2 qx2 + J 2 (qx+1 − qx )2 ,
2 x∈Z

∆, J > 0,

q

whose single-particle dispersion is ω(k) = ∆2 + 4J 2 sin2 (k/2) = ∆2 + 2J 2 (1 − cos k) (k ∈
[−π, π]). For any complex momentum k + iµ (µ > 0), write ω(k + iµ)2 = a + ib with
p

a = ∆2 + 2J 2 (1 − cos k cosh µ),
b = 2J 2 sin k sinh µ.
√
√
Using (Im a + ib)2 = 12 ( a2 + b2 − a) and the elementary mass-monotonicity inequality (if
q

q

a2 ≥ a1 then a22 + b2 − a2 ≤ a21 + b2 − a1 , whose integer shadow is verified in Lean 4 as
kg_imag_part_monotone_in_mass), setting ∆ = 0 can only increase | Im ω(k + iµ)|:
Im ω(k + iµ) ≤ Im 2J sin((k + iµ)/2)


= 2J cos(k/2) sinh(µ/2) ≤ 2J sinh(µ/2)

for all k ∈ [−π, π].
Now observe that both functions
cos(ω(k)t) =

∞
X
(−1)n t2n
n=0

(2n)!

∞
X
sin(ω(k)t)
(−1)n t2n+1
=
ω(k)2n ,
ω(k)
(2n
+
1)!
n=0

ω(k)2n ,

are entire 2π-periodic functions of k ∈ C (no branch cuts occur). ShiftingR the Fourier contour
π
i
ikr cos(ω(k)t) dk
from k ∈ [−π, π] to k + iµ (µ > 0) in the exact commutators [q0 (t), pr ] = 2π
−π e
i
and [q0 (t), qr ] = − 2π

Rπ

−π e

ikr sin(ω(k)t) dk therefore yields, for every µ > 0 and every t ∈ R,
ω(k)

[q0 (t), pr ] ≤ cosh 2J sinh(µ/2) |t| e−µr ,


sinh 2J sinh(µ/2) |t| −µr
[q0 (t), qr ] ≤
e ,
2J sinh(µ/2)


giving the Lieb–Robinson velocity upper bound vKG (µ) = 2J
µ sinh(µ/2). Because [q0 (t), qr ] is a
x
scalar multiple of the identity and sinh x ≤ e − 1 for all x ≥ 0, the Baker–Campbell–Hausdorff
13


identity transfers the [q0 (t), qr ] bound directly to bounded Weyl operators A = eiλq0 and B = eiλqr
(∥A∥ = ∥B∥ = 1) in the exact form (2):
2

[eiλq0 (t) , eiλqr ] op = e−λ [q0 (t),qr ] − 1 ≤ λ2 [q0 (t), qr ] ≤


λ2
eµvKG (µ)|t| − 1 e−µr .
2J sinh(µ/2)

Substituting µvKG (µ) = 2J sinh(µ/2) into Theorem 1.1 gives
µ∆
∆/J
ξopt (µ)−1 = q
=s
 ,

2 sinh(µ/2) 2
δ2
∆2 + 4J 2 sinh2 (µ/2)
+
µ2
µ

δ :=

∆
.
J

2

To prove the two-sided asymptotic (18) as δ → 0+ , observe first that 2 sinh(µ/2)
≥ 1 + µ24 for all
µ
µ > 0, whence 2 sinh(µ/2)
µ
uniform upper bound

2

2

2

2

≥ 1 + µ12 . By AM–GM, µδ 2 + µ12 ≥ √δ3 for every µ > 0, yielding the

sup ξopt (µ)

−1

µ>0

∆
δ
2
√ = J 1 − 2√3 + O(δ ) .
1 + δ/ 3

≤q

∆/J


2

2

∗ /2)
Conversely, evaluating at µ∗ = 121/4 δ 1/2 gives µδ 2 + 2 sinh(µ
= 1 + √δ3 + O(δ 2 ), establishing
µ∗
∗
the matching lower bound and hence (18). Meanwhile, the exact ground-state two-point function
1 R π eikr
iλq0 eiλqr ⟩ = e−λ2 ⟨q02 ⟩ (e−λ2 ⟨q0 qr ⟩ −
⟨q0 qr ⟩ = 2π
c
−π 2ω(k) dk (and the connected Weyl correlator ⟨e
2

2

1) ∼ −λ2 e−λ ⟨q0 ⟩ ⟨q0 qr ⟩) has nearest branch point at k = iκKG where ∆2 − 4J 2 sinh2 (κKG /2) = 0,
sup ξopt (µ)−1

µ
1 2
i.e. κKG = 2 arsinh(∆/(2J)) = ∆
= 1, proving
J (1 − 24 δ + · · · ). Hence lim∆/J→0+
κKG
unconditionally that no universal clustering bound under (2) can improve ξopt ∼ v/∆ to cv/∆ with
c < 1. In the continuum limit a → 0 with J = c/a, r = x/a, and µ = µ̃a, we have 2J sinh(µ/2) →
cµ̃ for all µ̃ > 0, so letting µ̃ → ∞ gives the physical-length decay rate (aξopt )−1 → ∆/c = κKG,cont
identically.

4.3

1D Transverse-Field Ising Saturation and N = 12 ED Benchmark (Part
(iii))

Proof of Theorem 1.3(iii). Under the Jordan–Wigner and Bogoliubov transformations [15], the
P
x
paramagnetic 1D transverse-field Ising chain HTFIM = − j (Jσjx σj+1
+ hσjz ) (h > J > 0)
diagonalizes to free fermions with quasiparticle dispersion
p

ε(k) = 2 h2 + J 2 − 2hJ cos k,
Differentiating ε(k) yields
ε′ (k)

2

=

∆ = ε(0) = 2(h − J).

4h2 J 2 (1 − cos2 k)
.
h2 + J 2 − 2hJ cos k

Setting c := cos k ∈ [−1, 1] and differentiating with respect to c shows that the unique maximum
on (−1, 1) occurs at c∗ = J/h ∈ (0, 1), where
ε′ (k∗ )

2

=

4h2 J 2 (1 − J 2 /h2 )
4J 2 (h2 − J 2 )
=
= 4J 2
h2 + J 2 − 2J 2
h2 − J 2

(certified symbolically in Layer 1), so vg = maxk |ε′ (k)| = 2J independently of h > J. Moreover,
in momentum space the Bogoliubov–de Gennes (BdG) single-particle generator is the 2 × 2 matrix
hBdG (k) = 2(h − J cos k)σz + 2J sin k σy , whose time evolution e−ithBdG (k) is entire in k ∈ C. At
k + iµ, its anti-Hermitian part Im hBdG (k + iµ) = 2J sinh µ (sin k σz + cos k σy ) has exact operator
norm 2J sinh µ for all k ∈ [−π, π] (verified symbolically in Layer 1), so contour shifting k 7→ k + iµ
14


yields ∥e−ithBdG (k+iµ) ∥op ≤ e2J sinh µ |t| and hence the free-fermion Lieb–Robinson velocity bound
vBdG (µ) = 2J
µ sinh µ for all µ > 0. In the paramagnetic phase h > J, the exact ground-state spinspin correlation function ⟨σ0x σrx ⟩ (an odd Jordan–Wigner string observable) decays exponentially
with exact rate κTFIM = log(h/J) = log(1 + ∆/vg ) [15, 1] (while the local even-fermion correlator
TFIM
⟨σ0z σrz ⟩c decays as 2κTFIM ). Consequently, lim∆/vg →0+ κ∆/v
= 1, providing a solvable spin-chain
g
benchmark complementing the unconditional sharpness proofs in parts (ii) and (iv).
Table 2 compares the exact correlation rates of both the 1D lattice Klein–Gordon model and
the 1D TFIM (supplemented by N = 12, dim H = 212 = 4096 periodic exact diagonalization
in Layer 2) against supµ ξopt (µ)−1 and supµ ξHKNS (µ)−1 . Across the benchmark range, our
Pythagorean bound captures 81.9% to 99.4% of the exact lattice correlation
rate, outperforming
√
HKNS by 2.05× to 2.236× (approaching the exact theoretical ceiling 5 ≈ 2.2361).
Table 2: Quantitative comparison of exact ground-state inverse correlation lengths against
supµ ξopt (µ)−1 (Theorem 1.1) and supµ ξHKNS (µ)−1 (3) for the 1D lattice Klein–Gordon chain
sinh µ
(v(µ) = 2J
for free
µ sinh(µ/2)) and the 1D paramagnetic TFIM (vg = 2J, v(µ) = vg µ
Bogoliubov fermions, alongside N = 12 periodic ED gaps on dim H = 4096). All values are
generated by src/hp_certify.py.
−1
−1
−1
−1
−1
supµ ξHKNS
/κexact ξopt
/ξHKNS
supµ ξopt
ξopt

Model / Parameter

κexact

1D KG, ∆/J = 0.02
1D KG, ∆/J = 0.10
1D KG, ∆/J = 0.40
1D KG, ∆/J = 1.00

0.020000
0.099958
0.397380
0.962424

N = 12 ED Gap

0.019885
0.097217
0.359767
0.788328

0.009705
0.045906
0.163170
0.352552

99.43%
97.26%
90.53%
81.91%

2.049×
2.118×
2.205×
2.236×

n/a
n/a
n/a
n/a

1D TFIM, h/J = 1.2 0.182322 0.179884
1D TFIM, h/J = 1.5 0.405465 0.394164
1D TFIM, h/J = 2.0 0.693147 0.662743

0.081585
0.176276
0.299622

98.66%
97.21%
95.61%

2.205×
2.236×
2.212×

0.42810 (∆ = 0.4)
1.00303 (∆ = 1.0)
2.00014 (∆ = 2.0)

4.4

Abstract Wightman–Bessel Extremality (Part (iv))

Proof of Theorem 1.3(iv). Fix ∆, v > 0 and a smearing width ε > 0. Let φε (x) := 1ε 1 − |x|
ε +
be the nonnegative unit-mass triangular mollifier supported in [−ε, ε], whose Fourier transform
2
is φbε (k) = sin(εk/2)
≥ 0. For any T0 > 2ε/v, consider the spatially smeared (1 + 1)D massive
εk/2
Klein–Gordon Wightman two-point function at spatial separation r0 := vT0 :


WT0 ,ε (z) :=

1
2π

Z ∞
−∞

|φbε (k)|2

e−iω(k)z+ikvT0
dk
2ω(k)

(Im z ≤ 0),

√
where ω(k) = ∆2 + v 2 k 2 ≥ ∆. Because |φbε (k)|2 /(2ω(k)) ∈ L1 (R), the normalization constant
bε (k)|2
1 R ∞ |φ
Zε := 2π
−∞ 2ω(k) dk is strictly finite and positive, independent of T0 . Define the normalized
pair
WT0 ,ε (z)
WT0 ,ε (−z)
F+ (z) :=
(Im z ≤ 0),
F− (z) :=
(Im z ≥ 0).
Zε
Zε
Then:
(a) Both F+ and F− have spectral support in [∆, ∞) with Hilbert-space excitation amplitudes M+ = M− = 1 (hence spectral total variation ∥µ± ∥TV ≤ 1), since WT0 ,ε (z) =
⟨Ω|ϕ(φε )e−iHKG z ϕ(φε (· − vT0 ))|Ω⟩ and ∥ϕ(φε )Ω∥2 = Zε .
(b) By Einstein causality of the (1 + 1)D Klein–Gordon field and the fact that supp φε ⊂ [−ε, ε]
and supp φε (· − vT0 ) ⊂ [vT0 − ε, vT0 + ε] are separated by distance vT0 − 2ε = vT where
T := T0 − 2ε/v > 0, we have F+ (t) = F− (t) identically for all t ∈ (−T, T ).
15


1
(c) At z = 0, the exact Bessel identity 2π
identity give

ikx
1
∆
√ e
−∞ 2 ∆2 +v 2 k2 dk = 2πv K0 ( v |x|) and Parseval’s

R∞

∆
1
φε (x)φε (y)
K0
|vT0 + x − y| dx dy.
2πv
v
−ε

Z ε Z ε

WT0 ,ε (0) =

−ε


Since φε ≥ 0, φε = 1, K0 is positive and strictly decreasing on (0, ∞), and |vT0 + x − y| ≤
vT0 + 2ε = v(T + 4ε/v), we obtain
R

F+ (0) ≥


1
K0 ∆(T + 4ε/v) .
2πvZε

For every u ≥ 1, the elementary bound cosh s ≤ 1 + s2 on [0, 1] gives
K0 (u) =

Z ∞

e

−u cosh s

0

ds ≥

Z 1

e

−u(1+s2 )

0

e−u
ds = √
u

Z √u
0

e−u
2
e−y dy ≥ √
u

e−u
2
e−y dy > √ .
2 u
0

Z 1

Therefore, fixing any ε > 0 (e.g. ε = v/(4∆)) and letting T → ∞ yields
log 4πvZε ∆(T + 4ε/v)
4ε
log(∆T )
− log F+ (0)
≤1+
+
=1+O
∆T
vT
∆T
∆T
p


T →∞

−−−−→ 1,

proving (19).

5

Proof of Theorem 1.4: Minkowski Spacetime Light-Cone Clustering

Proof of Theorem 1.4. With veff =

p

v 2 + (∆/µ)2 and T∗ = √ 2µr

∆ +(µv)2

r
= veff
, direct algebra

(integer polynomial shadow verified in Lean 4 as minkowski_effective_velocity_sq) gives for
every s ∈ (−T∗ , T∗ ):
q
∆q 2
2 s2 .
∆ T∗2 − s2 =
r − veff
veff
Furthermore, for every u ∈ [−T∗ , T∗ ], the Cauchy–Schwarz inequality (integer shadow verified in
Lean 4 as minkowski_spacetime_cauchy_schwarz) gives
q

∆ T∗2 − u2 + µv|u| ≤

q

q

q

∆2 + (µv)2 (T∗2 − u2 ) + u2 = T∗ ∆2 + (µv)2 = µr.
(43)
√ 2
2
In particular, writing h(u) := g(u)e∆ T∗ −u , the hypothesis (20) together with (43) implies the
uniform pointwise bound
√ 2
2
|h(u)| ≤ C0 ∥A∥∥B∥ e∆ T∗ −u +µv|u|−µr ≤ C0 ∥A∥∥B∥
∀ u ∈ [−T∗ , T∗ ],
(44)
and for all u ∈ (−T∗ , T∗ ),
√
∆u
∆ T∗2 −u2
g (u) − p 2
g(u)
e
≤
T∗ − u2
!

′

|h (u)| =

′

∆T∗
C1 + p 2
C0 ∥A∥∥B∥.
T∗ − u2
!

(45)

Now apply Proposition 2.3(ii) at T = T∗ and split [−T∗ , T∗ ] into the symmetric neighborhood
Jδ := [s − δ, s + δ] and its complement Jδc := [−T∗ , T∗ ] \ Jδ , where δ := 12 (T∗ − |s|) > 0.
Note that Jδ ⊂ (−T∗ , T∗ ) and for every u ∈ Jδ we have T∗ − |u| ≥ δ = 12 (T∗ − |s|) and
T∗ + |u| ≥ T∗ ≥ 12 (T∗ + |s|), whence
q

T∗2 − u2 =

We bound the two parts of

q

(T∗ − |u|)(T∗ + |u|) ≥

1q 2
T∗ − s2
2

h(t)−h(s)
√
−T∗ (t−s) T 2 −t2 dt separately:
∗

R T∗

16

∀ u ∈ Jδ .

(46)


• Near-pole interval Jδ : By the mean-value theorem, (45), and (46), for all t ∈ Jδ \ {s},
h(t) − h(s)
≤ sup |h′ (u)| ≤
t−s
u∈Jδ

2∆T∗
C1 + p 2
C0 ∥A∥∥B∥.
T∗ − s2
!

Using (T∗2 − t2 )−1/2 ≤ 2(T∗2 − s2 )−1/2 on Jδ (length 2δ) yields
|h(t) − h(s)|
4δ
p
dt ≤ p 2
2
2
T∗ − s2
Jδ |t − s| T∗ − t

Z

2∆T∗
C1 + p 2
C0 ∥A∥∥B∥.
T∗ − s2
!

• Exterior interval Jδc : Here |t − s| ≥ δ and |h(t) − h(s)| ≤ 2C0 ∥A∥∥B∥ by (44), so
2C0 ∥A∥∥B∥
|h(t) − h(s)|
p
dt ≤
2
2
c
δ
Jδ |t − s| T∗ − t

Z

Z T∗
−T∗

p

dt
2πC0 ∥A∥∥B∥
=
.
2
2
δ
T∗ − t

√ 2
√
T∗ −s2 −∆ T∗2 −s2
Multiplying the sum of both contributions by
e
and substituting into (31)
2π
proves (22). In the relativistic limit g(t) ≡ 0 on (−r/c, r/c), choosing T = √
r/c in (31) eliminates
the interior integral identically and yields |Csym (A(s), B)| ≤ Mavg exp(− ∆c r2 − c2 s2 ).
Table 3 gives a numerical illustration of the hyperbolic spacetime behavior of Theorem 1.4,
displaying the (unbounded, unnormalized) two-point function |GKG (s, 16)| = |⟨q0 (s)q16 ⟩| of the
1D latticeqKlein–Gordon model (∆ = 0.4, J = 1, µ = 0.6) alongside the exponential envelope
2 s2 ) (omitting prefactors) and the continuum (1 + 1)D Wightman propagator
exp(− v∆
r2 − veff
√eff
K0 (∆ r2 − s2 )/(2π) (evaluated at c = 1, whereas veff ≈ 1.214).
Table 3: Numerical illustration of unequal-time decay on the 1D lattice Klein–Gordon chain at
r = 16 (∆ = 0.4, J = 1, µ = 0.6, veff ≈ 1.214,
q T∗ ≈ 13.175) compared against the Minkowski–
∆
2 s2 ) of Theorem 1.4 (without prefactors)
Pythagorean exponential envelope exp(− veff r2 − veff
√
and the continuum (1 + 1)D Wightman–Bessel propagator K0 (∆ r2 − s2 )/(2π) at c = 1. Values
generated by src/hp_certify.py.

6

s/T∗

s

Lattice |GKG (s, 16)|

Minkowski–Pythag. Env.

1
K0
Continuum 2π

0.00
0.30
0.60
0.85

0.000
3.953
7.905
11.199

1.327 × 10−4
1.652 × 10−4
3.392 × 10−4
1.156 × 10−3

5.143 × 10−3
6.557 × 10−3
1.476 × 10−2
6.228 × 10−2

1.286 × 10−4
1.593 × 10−4
3.174 × 10−4
9.417 × 10−4

Proof of Theorem 1.5: Long-Range Power-Law and StretchedExponential Clustering

Proof of Theorem 1.5. Part (i) (Exponential-cone algebraic tail). Rewrite (1 + r)−α = e−Rα with
Rα := α log(1 + r) > 0. The Lieb–Robinson hypothesis ∥[A(t), B]∥op ≤ C∥A∥∥B∥(ev|t| − 1)e−Rα
has the exact form (2) with parameters
√ (µ̃, ṽ, r̃) = (1, v, Rα ), so ρ1 = v/∆ and R = Rα . Applying
Theorem 1.1 directly with T∗ = Rα / ∆2 + v 2 gives
e

−∆T∗


= exp − √

∆
α log(1 + r) = (1 + r)−αeff ,
2
2
∆ +v


αeff = √

∆
∆2 + v 2

α,

and prefactor Mavg + C∥A∥∥B∥ Ψ(ρ1 , Rα ), proving (23). The exact gain identity 5(∆2 + v 2 ) − (∆ +
2v)2 = (v − 2∆)2 ≥ 0 (integer shadow verified in Lean 4 as long_range_exponent_dominance
17


√
and long_range_gain_sharp_sqrt5) proves 1 < αeff /αHK ≤ 5 with unique attainment at
v = 2∆ and limit 2 as ∆/v → 0.
α
Part (ii) (Linear-cone algebraic tail). Choose T := Tlog = ∆
log r ≤ r/vLR in Proposition 2.3(i).
|⟨ψ|[A(t),B]|ψ⟩|
−∆T
−α
Then e
= r , and on [−T, T ] we have
≤ C∥A∥∥B∥ |t|γ−1 r−α (integrable at
|t|
t = 0 since γ ≥ 1). Substituting t = T sin θ (θ ∈ [0, π/2]) into (30) and using sin θ ≤ θ and
Lemma 3.1 (1 − cos θ ≥ π42 θ2 ) gives
C∥A∥∥B∥ γ −α π/2
Csym (A, B) ≤ Mavg r +
(sin θ)γ−1 e−∆T (1−cos θ) dθ
T r
π
0
Z
2
C∥A∥∥B∥ γ −α ∞ γ−1 − 4∆T
−α
≤ Mavg r +
θ
e π2 θ dθ.
T r
π
0
Z

−α

2

γ/2

π
Changing variables to y = 4∆T
θ2 evaluates the integral exactly to 12 Γ(γ/2) 4∆T
. Since
π2
γ
−γ/2
−γ/2
γ/2
−γ
γ/2
T (∆T )
=∆
T
= ∆ (α log r) , this proves (24).
Part (iii) (Stretched-exponential interactions). Substituting R := µrη and (µ̃, ṽ, r̃) = (1, v, µrη )
into Theorem 1.1 immediately yields (25).

As a numerical illustration of the r−α scaling targeted by Theorem 1.5(ii), Layer 2 evaluates
the exact ground-state two-point correlator GAB (r) of a gapped two-band 1D fermionic chain
PN/2−1
(N = 256 sites, Bloch Hamiltonian H(k) = ∆σz + Jfα (k)σx with fα (k) = 2 r=1 r−α cos(kr),
∆ = 3, J = 0.25; we do not verify the linear-cone hypothesis |t|γ r−α for this model here). Between
r = 16 and r = 32, the empirical decay exponents − log2 (|GAB (32)|/|GAB (16)|) are 2.4945
(α = 2.5), 2.9935 (α = 3.0), and 3.9936 (α = 4.0), matching the algebraic decay power α of the
hopping amplitude.

7

Four-Layer Verification, Lean 4.36.0 Formalization, and Honest
Scope

Every algebraic identity, interval estimate, and many-body benchmark in this work is backed by
an open-source MIT repository at https://github.com/lluiseriksson/pythagorean-expon
ential-clustering-lean4 (tag v1.0.0) verified by four independent automated layers under
continuous integration:
Layer 1. Zero-float symbolic certification (src/verify_zero_float.py). Self-audits its own
Python AST to enforce AST = (0, 0, 0) (zero floating-point literals, zero float/evalf
calls, zero numeric-float module imports), verifies 8 core symbolic and exact rational
identities
in SymPy and fractions.Fraction (Carleman identity, Pythagorean balance,
√
5 defect at ρ = 2, both regimes of the Gaussian–Hardy barrier and its golden-ratio
peak φ√over HKNS, tail antiderivative Φ′ (u), Minkowski effective-velocity identity, longrange 5 defect, and TFIM group velocity plus BdG imaginary-part norm 2J sinh µ),
and enforces bit-exact agreement against the committed certificate via –check.
Layer 2. 75-digit interval and exact many-body certification (src/hp_certify.py). Certifies Lemma 3.1 over 400 boxes in 75-digit mpmath.iv interval arithmetic, verifies the
complex Cauchy–Carleman–Bessel contour identity (34) at s ∈ {0, 0.7, −1.1} to errors
< 1.7 × 10−27 (and tail integral (28) to 0.0 error at 55 digits), performs a numerical
validity check confirming Iexact /e−r/ξopt ≤ Ψ(ρ, R) and 75-digit gain enclosures across
a parameter grid, executes N = 12 (dim H = 4096) periodic exact diagonalization of
1D TFIM, runs the 1D lattice Klein–Gordon and N = 256 long-range illustrations, and
enforces bit-exact agreement against the committed certificate via –check.

18


Layer 3. Standalone pure-Init Lean 4.36.0 integer shadows. The Lean module lean/P
ythagoreanClustering/CoreAlgebra.lean builds cleanly under lake build –wfail
with zero external dependencies (zero Mathlib) and zero trusted-kernel escapes (zero
sorry, zero native_decide, zero Classical.choice). All 22 universally quantified
integer theorems (from carleman_realpart_identity through kg_imag_part_m
onotone_in_mass) are audited by lean/check_axioms.py and depend strictly on
{propext, Quot.sound}.
Layer 4. Deterministic and adversarial test suite. The file tests/test_pythagorean_
clustering.py runs eight deterministic pytest -v -W error checks re-executing Layers 1 and 2 in –check mode without -O, performing adversarial grid searches over (α, T )
to confirm the exact piecewise Gaussian–Hardy barrier in both ρ ≤ 1 and ρ > 1, and
verifying exact c0 cancellation, finite Hilbert transform vanishing, and the sharpened
Corollary 1.2 / Theorem 1.5(ii) integral bounds.
Remark 7.1 (Honest Scope and Methodological Boundaries). To keep the formal-versus-analytic
boundary completely transparent, three limitations are noted explicitly:
(a) Scope of Lean 4 verification: The standalone pure-Init Lean 4.36.0 development formally
proves integer-arithmetic shadows of the 22 homogeneous polynomial identities and dominance
inequalities (over Z). Polynomial identities transfer identically to R, and homogeneous
polynomial inequalities transfer to Q>0 upon clearing common denominators; non-polynomial
∗
bounds (such as u − |τ | ≤ T 2 /R, Lemma 3.1, the supremum characterization of EGauss
,
and the complex-analytic residue, Poisson-kernel, and dominated-convergence arguments of
Proposition 2.3) are proved analytically in Sections 2–6 and cross-checked in Layers 1 and 2.
(b) Frustration-free quadratic gap scaling: When H = j Pj is frustration-free with positive local
projectors Pj ≥ 0, Gosset and Huang [5] achieve the stronger quadratic scaling ξ = O(∆−1/2 )
via Chebyshev polynomials of H. That speedup requires frustration-freeness (H ≥ 0 with
E0 = 0) and does not hold for general (frustrated) gapped Hamiltonians, where ξ ∼ v/∆ is
sharp (Theorem 1.3(ii),(iv)).
P

̸ 0: Whereas equal-time clustering (Theorem 1.1 and Theo(c) Degenerate ground spaces at s =
rem 1.5) requires no assumption on c0 = ⟨ψ|(AP0 B − BP0 A)|ψ⟩ because c0 cancels identically
by oddness at s = 0, the unequal-time Minkowski bound (Theorem 1.4) requires c0 = 0.
This holds automatically for unique ground states and under exact local indistinguishability
(P0 AP0 ∝ P0 ); on a finite torus of linear size L with approximate topological indistinguishability ∥P0 AP0 − aP0 ∥op = O(e−L/ξ0 ), one has |c0 | = O(e−L/ξ0 ), which introduces an additive
finite-size floor of the same exponential order.

Disclosure
This manuscript was authored by Lluis Eriksson using Google Antigravity AI research tooling
for mathematical exploration, symbolic and interval computation, Lean 4 formalization, and
manuscript preparation. All theorems, proofs, and software artifacts were audited and verified
through the four-layer CI pipeline documented in Section 7.

References
[1] E. Barouch and B. M. McCoy, Statistical mechanics of the XY model. II. Spin-correlation
functions, Phys. Rev. A 3 (1971), 786–804.
[2] C.-F. Chen, A. Lucas, and C. Yin, Speed limits and locality in many-body quantum dynamics,
Rep. Prog. Phys. 86 (2023), 116001.
19


[3] M. Foss-Feig, Z.-X. Gong, C. W. Clark, and A. V. Gorshkov, Nearly linear light cones in
long-range interacting quantum systems, Phys. Rev. Lett. 114 (2015), 157201.
[4] K. Fredenhagen, A remark on the cluster theorem, Commun. Math. Phys. 97 (1985), 461–463.
[5] D. Gosset and Y. Huang, Correlation length versus gap in frustration-free systems, Phys.
Rev. Lett. 116 (2016), 097202.
[6] M. B. Hastings, Lieb–Schultz–Mattis in higher dimensions, Phys. Rev. B 69 (2004), 104431.
[7] M. B. Hastings, Locality in quantum systems, in Quantum Theory from Small to Large
Scales, Lecture Notes of the Les Houches Summer School, Vol. 95, Oxford University Press
(2012), arXiv:1008.5137.
[8] M. B. Hastings and T. Koma, Spectral gap and exponential decay of correlations, Commun.
Math. Phys. 265 (2006), 781–804.
[9] T. Kuwahara and K. Saito, Strictly linear light cones in long-range interacting systems of
arbitrary dimensions, Phys. Rev. X 10 (2020), 031010.
[10] E. H. Lieb and D. W. Robinson, The finite group velocity of quantum spin systems, Commun.
Math. Phys. 28 (1972), 251–257.
[11] B. Nachtergaele, Y. Ogata, and R. Sims, Propagation of correlations in quantum lattice
systems, J. Stat. Phys. 124 (2006), 1–13.
[12] B. Nachtergaele and R. Sims, Lieb–Robinson bounds and the exponential clustering theorem,
Commun. Math. Phys. 265 (2006), 119–130.
[13] B. Nachtergaele and R. Sims, Much ado about something: Why Lieb–Robinson bounds are
useful, IAMP News Bull. (2010), 22–29.
[14] B. Nachtergaele, R. Sims, and A. Young, Quasi-locality bounds for quantum lattice systems.
I. Lieb–Robinson bounds, quasi-local maps, and spectral flow automorphisms, J. Math. Phys.
60 (2019), 061101.
[15] P. Pfeuty, The one-dimensional Ising model with a transverse field, Ann. Phys. 57 (1970),
79–90.
[16] M. C. Tran, C.-F. Chen, A. Ehrenberg, A. Y. Guo, A. Deshpande, Y. Hong, Z.-X. Gong,
A. V. Gorshkov, and A. Lucas, Hierarchy of linear light cones with long-range interactions,
Phys. Rev. X 10 (2020), 031009.
[17] Z. Wang and K. R. A. Hazzard, Tightening the Lieb–Robinson bound in locally interacting
systems, PRX Quantum 1 (2020), 010303.

20
