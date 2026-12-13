# Exact Arrhenius Depth, Permanent Center-Vortex Metastability, and Monotonicity Transition for SU(4) and General SU(N) (N >= 4) Bhanot-Creutz Lattice Yang-Mills Plaquette Measures

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7EAAAW7WP28SQBKR/](https://airr.science/papers/ARR-2026-7EAAAW7WP28SQBKR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7EAAAW7WP28SQBKR/ARR-2026-7EAAAW7WP28SQBKR-v1.pdf](https://airr.science/papers/ARR-2026-7EAAAW7WP28SQBKR/ARR-2026-7EAAAW7WP28SQBKR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7EAAAW7WP28SQBKR` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Functional analysis, Differential geometry
- **Keywords:** lattice Yang-Mills, Bhanot-Creutz action, SU(N) center vortices, Arrhenius depth, Holley-Kusuoka-Stroock, logarithmic Sobolev inequality, hypocycloid, Lean 4
- **AIRR-RATING-1.4 Screening:** 9.10/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267eaaaw7wp28sqbkr.v1](https://n2t.net/ark:/77985/a1arr20267eaaaw7wp28sqbkr.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Arrhenius Depth, Permanent Center-Vortex Metastability, and Monotonicity Transition for SU(4) and General SU(N) (N >= 4) Bhanot-Creutz Lattice Yang-Mills Plaquette Measures. AIRR.SCIENCE, ARR-2026-7EAAAW7WP28SQBKR (v1). https://airr.science/papers/ARR-2026-7EAAAW7WP28SQBKR/

```bibtex
@article{arr_2026_7eaaaw7wp28sqbkr,
  author  = {Lluis Eriksson},
  title   = {{Exact Arrhenius Depth, Permanent Center-Vortex Metastability, and Monotonicity Transition for SU(4) and General SU(N) (N >= 4) Bhanot-Creutz Lattice Yang-Mills Plaquette Measures}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7EAAAW7WP28SQBKR (v1)},
  url     = {https://airr.science/papers/ARR-2026-7EAAAW7WP28SQBKR/},
}
```

## Abstract

We determine the exact global Holley-Kusuoka-Stroock (HKS) Arrhenius minimax depth m_HKS(SU(N); beta_F, beta_A) governing the exponential decay of both the spectral gap lambda_1 and the logarithmic Sobolev constant rho_LSI of the single-plaquette Bhanot-Creutz lattice Yang-Mills measure d mu_{beta_F, beta_A}(U) propto exp(beta_F Re Tr U + beta_A |Tr U|^2) dU on SU(N) for every rank N >= 4 and all couplings (beta_F, beta_A) in [0, infinity)^2 \ {(0, 0)} (including m_HKS(SU(4); beta_F, 0) = 0). Resolving the first open problem left by our preceding SU(3) spinodal study (ARR-2026-5X2JNZ6J7F9XW9SB), we establish five main results: (i) a complete classification of all local minima of the one-plaquette potential on SU(N) (N >= 2), showing that only center elements zeta_k I_N can be local minima with scalar Hessian eigenvalue beta_F cos(2 pi k / N) + 2 N beta_A, so zeta_1 I_N is permanently metastable for every beta_A > 0 at N = 4 and for all (beta_F, beta_A) != (0, 0) -- including pure Wilson (beta_A = 0) -- at every N >= 5; (ii) a self-contained proof of the ray containment theorem on the filled N-cusped hypocycloid H_N = Tr(SU(N)) via Lagrange multipliers and constrained block-Hessian perturbation; (iii) the exact global equality m_HKS(SU(N); beta_F, beta_A) = d(zeta_1 I_N) = W(H_N(phi_*)) - W(N zeta_1), proved from below by a two-ray wedge barrier S_{alpha_*} in the complex trace plane and from above by an exact 2D trigonometric cone decomposition proving pointwise dominance of the fundamental arc Gamma_1 over every higher center-vortex arc Gamma_k (2 <= k <= floor(N/2)); (iv) an exact closed-form algebraic law for SU(4), m_HKS(SU(4); beta_F, beta_A) = c_*^2 (24 beta_A - beta_F c_*) = (1024 beta_A^3 / beta_F^2) (1 - 2 c_*^2)^2 (1 + c_*^2) < 1024 beta_A^3 / beta_F^2 with c_* = (sqrt(beta_F^2 + 512 beta_A^2) - beta_F) / (32 beta_A), an exact pure-Wilson formula m_HKS^{Wilson}(SU(N); beta_F) = beta_F [N cos(2 pi / N) - (N - 2) cos(pi / (N - 2))] = beta_F (2 - 3 pi^2 / (2 N) + O(N^{-2})) for all N >= 5, and a sharp rank monotonicity transition at N = 7 vs. N = 8: at fixed beta_A > 0, beta_F -> m_HKS(SU(N); beta_F, beta_A) is strictly U-shaped (non-monotonic) for N in {5, 6, 7} -- dropping by 49.18% at beta_F / beta_A approx 43.4785 for SU(5) -- and strictly increasing on [0, infinity) for all N >= 8; and (v) exact Morse-Bott index-1 saddle geometry on O(phi_*) cong CP^{N-1} together with exact logarithmic asymptotics for lambda_1 and rho_LSI. Underlying unconditional Z-polynomial identities, integer-order minimax reductions, and integer-certificate inequalities are formally verified in standalone pure-Init Lean 4.36.0 (16 theorems, zero sorryAx, zero Classical.choice; transfer from Z to R and analytic steps are proved in Sections 2-6), and all numerical enclosures are certified by a zero-float 55-digit interval verifier (mpmath==1.3.0, AST_AUDIT=[0,0,0,0]), complemented by a 3D SU(4) Weyl-alcove discrete-grid minimax cross-check.

## Full Text

AIRR.SCIENCE · ARR-2026-7EAAAW7WP28SQBKR v1 [Mathematical physics] 12 Dec 2026

Exact Arrhenius Depth, Permanent Center-Vortex
Metastability, and Monotonicity Transition for SU(4)
and General SU(N ) (N ≥ 4) Bhanot–Creutz Lattice
Yang–Mills Plaquette Measures
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 12, 2026

Abstract
We determine the exact global Holley–Kusuoka–Stroock (HKS) Arrhenius minimax depth
mHKS (SU(N ); βF , βA ) governing the exponential decay of both the spectral gap λ1 and the
logarithmic Sobolev constant ρLSI of the single-plaquette Bhanot–Creutz lattice Yang–Mills
measure dµβF ,βA (U ) ∝ exp(βF Re Tr U + βA | Tr U |2 ) dU on SU(N ) for every rank N ≥ 4 and
all couplings (βF , βA ) ∈ [0, ∞)2 \ {(0, 0)} (including mHKS (SU(4); βF , 0) = 0). Resolving the
first open problem left by our preceding SU(3) spinodal study, we establish five main results: (i)
a complete classification of all local minima of the one-plaquette potential on SU(N ) (N ≥ 2),
showing that only center elements ζk IN can be local minima and that ζ1 IN is permanently
metastable for every βA > 0 at N = 4 and for all (βF , βA ) ̸= (0, 0)—including pure Wilson
(βA = 0)—at every N ≥ 5; (ii) a self-contained proof of the ray containment theorem on
the filled N -cusped hypocycloid HN = Tr(SU(N )) via Lagrange multipliers and constrained
block-Hessian perturbation; (iii) the exact global equality mHKS (SU(N ); βF , βA ) = d(ζ1 IN ) =
W (HN (ϕ∗ )) − W (N ζ1 ), proved from below by a two-ray wedge barrier Sα∗ in the complex
trace plane and from above by an exact trigonometric cone decomposition proving pointwise
dominance of the fundamental arc Γ1 over every higher center-vortex arc Γk (2 ≤ k ≤ ⌊N/2⌋);
(iv) an exact closed-form algebraic law for SU(4),
mHKS (SU(4); βF , βA ) = c2∗ (24βA − βF c∗ ) =

3
3
1024 βA
1024 βA
2 2
2
(1
−
2c
)
(1
+
c
)
<
,
∗
∗
βF2
βF2

p
2 − β )/(32β ), an exact pure-Wilson formula mWilson (SU(N ); β ) =
with c∗ = ( βF2 + 512βA
F
A
F
HKS
βF [N cos(2π/N ) − (N − 2) cos(π/(N − 2))] = βF (2 − 3π 2 /(2N ) + O(N −2 )) for all N ≥ 5,
and a sharp rank monotonicity transition at N = 7 vs. N = 8: at fixed βA > 0, βF 7→
mHKS (SU(N ); βF , βA ) is strictly U-shaped (non-monotonic) for N ∈ {5, 6, 7}—dropping by
49.18% at βF /βA ≈ 43.4785 for SU(5)—and strictly increasing on [0, ∞) for all N ≥ 8; and (v)
exact Morse–Bott index-1 saddle geometry on O(ϕ∗ ) ∼
= CPN −1 together with exact logarithmic
asymptotics for λ1 and ρLSI . Underlying unconditional Z-polynomial identities, integer-order
minimax reductions, and integer-certificate inequalities are formally verified in standalone
pure-Init Lean 4.36.0 (16 theorems, zero sorryAx, zero Classical.choice; transfer from Z to
R and analytic steps are proved in Sections 2–6), and all numerical enclosures are certified by a
zero-float 55-digit interval verifier (mpmath==1.3.0), complemented by a 3D SU(4) Weyl-alcove
discrete-grid minimax cross-check.

1


1

Introduction and Main Results

The fundamental-adjoint (Bhanot–Creutz) lattice Yang–Mills single-plaquette measure [3] on
SU(N ) is the Gibbs probability measure
dµβF ,βA (U ) =


1
exp −V (U ) dU,
ZN (βF , βA )

V (U ) := −βF Re Tr(U ) − βA | Tr(U )|2 ,

(1)

where dU is normalized Haar measure on SU(N ) equipped with the standard bi-invariant Riemannian metric ⟨X, Y ⟩HS = Tr(X ∗ Y ) on su(N ), and (βF , βA ) ∈ [0, ∞)2 \{(0, 0)}. Understanding sharp
spectral-gap (λ1 ) and logarithmic Sobolev (ρLSI ) rates of single-plaquette and multi-plaquette
measures is a foundational input to Dobrushin–Shlosman and Zegarliński multiscale decoupling arguments in constructive lattice gauge theory, complementing the classical large-N single-plaquette
Gross–Witten–Wadia phase structure [1, 2]. We adopt the standard normalization
λ1 (µ) :=

inf

Eµ (f, f )

Varµ (f )>0 Varµ (f )

ρLSI (µ) :=

,

inf

Eµ (f, f )

Entµ (f 2 )>0 Entµ (f 2 )

,

where Eµ (f, f ) = SU(N ) |∇f |2HS dµ and Entµ (f 2 ) = f 2 log(f 2 /µ(f 2 )) dµ, under which the universal inequality 2ρLSI (µ) ≤ λ1 (µ) holds.
In two preceding works [8, 9], we established that low-rank groups N ∈ {2, 3} possess a
finite spinodal boundary in the (βF , βA ) first quadrant: for SU(2), the center element −I2 loses
local stability along βF = 4βA , whereas for SU(3) the center pair ζ±1 I3 = e±2πi/3 I3 loses local
stability along βF = 12βA with a cubic A2 spinodal singularity. Above those lines, the oneplaquette measure becomes unimodal at IN and avoids center-vortex metastability. By contrast,
[9] observed that at rank N ≥ 4 the Hessian of V at ζ1 IN = e2πi/N IN no longer changes sign
in the first quadrant, raising the open problem of computing the exact global Arrhenius depth
mHKS (SU(N ); βF , βA ) for SU(4) and general SU(N ) (N ≥ 4).
The present paper solves that open problem in full generality and uncovers a four-regime rank
hierarchy across all N ≥ 2. Let ζk := e2πik/N (k = 0, 1, . . . , N − 1) denote the N -th roots of unity,
so Z(SU(N )) = {ζk IN : 0 ≤ k ≤ N − 1}. For any continuous path γ ∈ C([0, 1], SU(N )), define
the minimax elevation between X, Y ∈ SU(N ) and the global Holley–Kusuoka–Stroock (HKS)
critical depth [5, 7] by
R

R

Vb (X, Y ) :=
mHKS :=

inf

max V (γ(t)),

γ∈C([0,1],SU(N )) t∈[0,1]
γ(0)=X, γ(1)=Y


sup

X,Y ∈SU(N )


(2)

Vb (X, Y ) − V (X) − V (Y ) + min V .
SU(N )

Define the one-parameter boundary curve in SU(N ) and its trace image
U (ϕ) := diag eiϕ , . . . , eiϕ , e−i(N −1)ϕ ,


HN (ϕ) := Tr(U (ϕ)) = (N − 1)eiϕ + e−i(N −1)ϕ ,

(3)

and the trace-plane potential W (z) := −βF Re(z) − βA |z|2 , so that V (U ) = W (Tr(U )). The trace
image HN := {Tr(U ) : U ∈ SU(N )} ⊂ C is the filled N -cusped hypocycloid [6] whose cusps are
N ζk = HN (2πk/N ) and whose k-th boundary arc Γk := {HN (ϕ) : ϕ ∈ [2π(k − 1)/N, 2πk/N ]}
connects N ζk−1 to N ζk .
Theorem 1.1 (Classification of Local Minima and Permanent Center-Vortex Metastability). Let
N ≥ 2 and (βF , βA ) ∈ [0, ∞)2 \ {(0, 0)}.
1. Every local minimum of V on SU(N ) is a center element ζk IN for some k ∈ {0, 1, . . . , N −1}.
2. At ζk IN , the Riemannian Hessian of V on (su(N ), ⟨·, ·⟩HS ) is a scalar multiple of the identity
with exact eigenvalue
2πk
λHess (ζk IN ) = βF cos
+ 2N βA .
(4)
N
2


3. Consequently, ζ1 IN is a strict local minimum for every (βF , βA ) ∈ [0, ∞) × (0, ∞) when
N = 4 (with a degenerate cubic inflection at βA = 0, βF > 0), and for every (βF , βA ) ∈
[0, ∞)2 \ {(0, 0)}—including the pure Wilson action βA = 0—when N ≥ 5. More generally,
ζk IN is permanently metastable at βA = 0 whenever 1 ≤ k < N/4 or 3N/4 < k ≤ N − 1.
Theorem 1.1 provides a concise, self-contained Hessian proof recovering the one-plaquette
local-minima classification of Bachas and Dashen [4] for all Bhanot–Creutz couplings. Our second
theorem establishes the exact ray containment property of HN from first principles.
Theorem 1.2 (Self-Contained Ray Containment on the Filled N -Hypocycloid). Let N ≥ 3.
′ (ϕ)H (ϕ) = (N − 1)(N − 2) 1 − cos(N ϕ) ≥ 0, with strict
1. For every ϕ ∈ R, Im HN
N
inequality whenever ϕ ∈
/ 2π
Hence
α(ϕ) := arg HN (ϕ) maps [0, 2π] strictly increasingly
Z.
N
and homeomorphically onto [0, 2π], with α(2πk/N ) = 2πk/N .


2. For every α ∈ (0, 2π/N ), let ϕ(α) ∈ (0, 2π/N ) be the unique preimage of α. Then for
every U ∈ SU(N ) whose trace lies on the closed ray Rα := {reiα : r ≥ 0}, we have
| Tr(U )| ≤ |HN (ϕ(α))|, with equality if and only if U is conjugate to U (ϕ(α)).
Combining Theorems 1.1 and 1.2 with an exact trigonometric cone identity comparing all
center-vortex arcs yields our main minimax theorem.
Theorem 1.3 (Exact Global HKS Arrhenius Depth for All N ≥ 4). Let N ≥ 4, and let
(βF , βA ) ∈ [0, ∞)2 \ {(0, 0)}, assuming βA > 0 if N = 4.
1. The saddle equation
fN (u) := βF cos (N − 2)u + 2N βA cos(N u) = 0


(5)

admits a unique root u∗ ∈ (0, π/N ), and ϕ∗ := 2u∗ ∈ (0, 2π/N ) is the unique maximizer of
ϕ 7→ W (HN (ϕ)) on [0, 2π/N ], with Re HN (ϕ∗ ) > 0.
2. The global HKS critical depth (2) equals the exact depth d(ζ1 IN ) := Vb (ζ1 IN , IN ) − V (ζ1 IN )
of the fundamental center-vortex well:

2π
− (N − 1) cos ϕ∗ − cos (N − 1)ϕ∗
N

+ 2(N − 1)βA 1 − cos(N ϕ∗ ) .


mHKS (SU(N ); βF , βA ) = βF N cos

(6)

In particular, every higher center-vortex well ζk IN (2 ≤ k ≤ ⌊N/2⌋) has strictly smaller
depth than ζ1 IN whenever βF > 0 (and equal depth 4(N − 1)βA when βF = 0). In the
remaining borderline pure-Wilson case N = 4, βA = 0, βF > 0, Theorem 1.1 and Lemma 4.1
yield mHKS (SU(4); βF , 0) = 0 because I4 is the unique local minimum of V .
Theorem 1.4 (Closed-Form SU(4), Pure-Wilson, and Rank-Transition Laws). The exact minimax
depth mHKS (SU(N ); βF , βA ) satisfies the following explicit laws:
1. Exact SU(4) algebraic formula: For every βF ≥ 0 and βA > 0, setting
q

c∗ := cos ϕ∗ =

2 −β
βF2 + 512βA
F

32βA


1 i
∈ 0, √ ,
2

(7)

we have
mHKS (SU(4); βF , βA ) = c2∗ 24βA − βF c∗ .


(8)

Moreover, for all βF > 0 and βA > 0,
mHKS (SU(4); βF , βA ) =

3
3
1024 βA
1024 βA
2 2
2
1
−
2c
1
+
c
<
,
∗
∗
βF2
βF2

with the small-βA asymptotic expansion mHKS (SU(4); βF , βA ) =
At βF = 0, mHKS (SU(4); 0, βA ) = 12βA .
3

(9)

3
5
1024 βA
196608 βA
7 ).
−
+ O(βA
2
4
βF
βF


2. Exact pure-Wilson and pure-adjoint laws: For every N ≥ 5 and βF > 0 (βA = 0),
π
ϕW
∗ (N ) = N −2 and
2π
π i
> 0,
(10)
− (N − 2) cos
N
N −2
√
√
with closed forms 5 5−11
βF (N = 5) and (3 − 2 2)βF (N = 6), and large-N asymptotic
4
h

mWilson
HKS (SU(N ); βF ) = βF N cos


mWilson
HKS (SU(N ); βF ) = βF 2 −


3π 2
+ O(N −2 ) .
2N

(11)

For every N ≥ 2 and βA > 0 (βF = 0), ϕ∗ = π/N and mAdj
HKS (SU(N ); βA ) = 4(N − 1)βA .
3. Convexity and the N = 7 vs. N = 8 monotonicity transition: For every N ≥ 4,
(βF , βA ) 7→ mHKS (SU(N ); βF , βA ) is convex, positively 1-homogeneous, and strictly increasing in βA . As a function of βF ∈ [0, ∞) at fixed βA > 0:
• for N = 4, it is strictly decreasing from 12βA to 0;
• for N ∈ {5, 6, 7}, it is strictly U-shaped (decreasing on [0, rmin (N )βA ] to a unique global
minimum mmin (N )βA < 4(N − 1)βA , then strictly increasing to +∞ with asymptotic
slope mWilson
HKS (SU(N ); 1));
• for every N ≥ 8, it is strictly increasing on all of [0, ∞).
Theorem 1.5 (Morse–Bott Index-1 Saddle Geometry and Exact Spectral-Gap / LSI Rates). Let
N ≥ 4 and (bF , bA ) ∈ [0, ∞)2 \ {(0, 0)} (with bA > 0 if N = 4), and consider the scaled family
µλ := µλbF ,λbA on (SU(N ), ⟨·, ·⟩HS ) as λ → ∞.
1. The conjugacy orbit O(ϕ∗ ) = {gU (ϕ∗ )g −1 : g ∈ SU(N )} ∼
= CPN −1 is a non-degenerate Morse–
Bott critical submanifold of exact index 1: on TU (ϕ∗ ) SU(N ) ∼
= su(N ) (dimension N 2 − 1),
Hess V (U (ϕ∗ )) has 2(N − 1) zero modes tangent to O(ϕ∗ ), exactly 1 strictly negative eigenvalue W ′′ (ϕ∗ )/(N (N −1)) < 0 along the hypocycloid direction Harc = i diag(1, . . . , 1, −(N −1))
(which has ∥Harc ∥2HS = N (N − 1)), and (N − 1)2 − 1 strictly positive transverse eigenvalues
equal to bF cos ϕ∗ + 2bA ((N − 1) + cos(N ϕ∗ )) > 0.
2. Both the spectral gap λ1 (µλ ) and the logarithmic Sobolev constant ρLSI (µλ ) obey the exact
Arrhenius exponential law
1
1
lim − log λ1 (µλ ) = lim − log ρLSI (µλ ) = mHKS (SU(N ); bF , bA ) = d(ζ1 IN ).
λ→∞ λ
λ

λ→∞

(12)

In particular, for the pure Wilson action at ’t Hooft scaling βF = λ′ tH N (N ≥ 5),
mWilson
HKS (SU(N ); λ′ tH N ) = 2λ′ tH N −

2

3π 2
λ′ tH + O(N −1 ).
2

Classification of Local Minima and Center-Vortex Stability

Proof of Theorem 1.1. Because V (U ) = W (Tr(U )) is class-invariant, we restrict to the maximal
P
P
iθj and C :=
torus T = {diag(eiθ1 , . . . , eiθN ) : N
2π)}. Setting T0 := N
j=1 θj ≡ 0 (mod P
j=1 e
2
βF + 2βA T0 , a direct differentiation of V (θ) = −βF j cos θj − βA |T0 | gives, for any tangent
P
vector η = (η1 , . . . , ηN ) ∈ RN with N
j=1 ηj = 0,


∂V
= βF sin θj + 2βA Im eiθj T0 = Im eiθj C ,
∂θj

4

(13)


and the exact Cartan second variation
δ 2 V (θ)[η] =

N
X

Re eiθj C ηj2 − 2βA


j=1

N
X

2

(14)

ηj eiθj .

j=1

Suppose U ∈ SU(N ) is a local minimum of V . If C = 0, then necessarily βA > 0 and Tr(U ) =
−βF /(2βA ), which is the unique global maximum of W (z) = −βA |z + βF /(2βA )|2 + βF2 /(4βA ).
Since Tr is non-constant on every neighborhood of U in SU(N ), U cannot be a local minimum.
P
Hence C = |C|eiχ ̸= 0. By Lagrange multipliers for the constraint j θj ≡ 0, stationarity
requires |C| sin(θj − χ) = µ for some µ ∈ R independent of j. Thus every eigenangle satisfies
θj − χ ∈ {α, π − α} (mod 2π) for a single α ∈ [−π/2, π/2] with sin α = µ/|C|.
• If cos α = 0, then α = ±π/2 and π − α ≡ α (mod 2π), so all eigenvalues coincide and
U = ζk IN is central.
• Suppose cos α > 0, with m+ eigenvalues equal to ei(χ+α) (where Re(eiθj C) = |C| cos α > 0)
and m− eigenvalues equal to ei(χ+π−α) (where Re(eiθj C) = −|C| cos α < 0), with m+ +m− =
N . If m− = 0, U is central. If m− ≥ 2, choose a nonzero η supported on the m− block with
P
P
P
P
ηj = 0; then ηj eiθj = ei(χ+π−α) ηj = 0, so (14) gives δ 2 V [η] = −|C| cos α ηj2 < 0,
contradicting local minimality.
• Finally, if m− = 1 and m+ = N − 1, choose η = (1, . . . , 1, −(N − 1)) (putting +1 on the m+
P
block and −(N − 1) on the single m− coordinate). Then ηj = 0 and (14) yields
δ 2 V [η] = |C| cos α (N − 1) − (N − 1)2 − 2βA


X

ηj eiθj

2

j

= −(N − 1)(N − 2)|C| cos α − 2βA

X

2

ηj eiθj .

j

For N ≥ 3, −(N − 1)(N − 2) ≤ −2 < 0 (verified in Lean Theorem 7) and −2βA | · |2 ≤ 0,
so δ 2 V [η] < 0. For N = 2, if βA > 0 then |η1 eiθ1 + η2 eiθ2 |2 = |ei(χ+α) − ei(χ+π−α) |2 =
4 cos2 α > 0, giving δ 2 V [η] = −8βA cos2 α < 0; if βA = 0 and βF > 0, sin θ1 = sin(−θ1 )
forces θ1 ∈ {0, π}, i.e. U = ±I2 .
Thus every local minimum of V on SU(N ) is a center element ζk IN .
To compute the Hessian at ζk IN , take any X ∈ su(N ) (X ∗ = −X, Tr X = 0) and set

2
3
U (t) = ζk exp(tX). Expanding Tr(U (t)) = ζk N − t2 ∥X∥2HS + t6 Tr(X 3 ) + O(t4 ) with ∥X∥2HS =
Tr(X ∗ X) = − Tr(X 2 ) and noting Tr(X 3 ) ∈ iR (since (X 3 )∗ = −X 3 , so no O(t3 ) term enters
| Tr(U (t))|2 ) gives
−βF Re Tr(U (t)) = −βF N cos

2πk t2
2πk
+ βF cos
∥X∥2HS
N
2
N


t3
βF Re ζk Tr(X 3 ) + O(t4 ),
6
t2
−βA | Tr(U (t))|2 = −βA N 2 + (2N βA )∥X∥2HS + O(t4 ).
2

−

2

d
tX )
Summing gives dt
= βF cos(2πk/N ) + 2N βA ∥X∥2HS , establishing (4). At k = 1:
2 V (ζk e
t=0
for N = 4, cos(π/2) = 0, so λHess (iI4 ) = 8βA > 0 for all βA > 0, while at βA = 0, βF > 0 choosing
X = i diag(1, 1, 1, −3) yields Tr(X 3 ) = 24i and V (ietX ) = +4βF t3 + O(t5 ) (cubic inflection). For
N ≥ 5, cos(2π/N ) > 0, so λHess (ζ1 IN ) > 0 for every (βF , βA ) ∈ [0, ∞)2 \ {(0, 0)}, and likewise
whenever 1 ≤ k < N/4.


5


3

Self-Contained Ray Containment on the Filled N -Hypocycloid

′ (ϕ) =
Proof of Theorem 1.2. Part
1. Differentiating HN (ϕ) = (N − 1)eiϕ + e−i(N −1)ϕ gives HN

i(N − 1) eiϕ − e−i(N −1)ϕ . Setting c = cos ϕ, s = sin ϕ, cm = cos((N − 1)ϕ), sm = sin((N − 1)ϕ),
direct multiplication (formally verified in Lean Theorem 9) yields
′
HN
(ϕ)HN (ϕ) = i(N − 1) (N − 1) + eiN ϕ − (N − 1)e−iN ϕ − 1


= i(N − 1) (N − 2) 1 − cos(N ϕ) + iN sin(N ϕ) ,


′ (ϕ)H (ϕ) = (N − 1)(N − 2) 1 − cos(N ϕ) . Since N ≥ 3, Re e−iϕ H (ϕ) = (N − 1) +
so Im HN
N
N
cos(N ϕ) ≥ N − 2 ≥ 1 > 0 everywhere, so HN (ϕ) stays in the open right half-plane rotated by eiϕ
(winding number 1) and |HN (ϕ)| ≥ N − 2 ≥ 1. Hence the continuous branch α(ϕ) = arg HN (ϕ)
′ (ϕ)H (ϕ))/|H (ϕ)|2 > 0 for every ϕ ∈
with α(0) = 0 is smooth with α′ (ϕ) = Im(HN
/ 2π
N
N
N Z,
mapping [0, 2π] strictly increasingly and homeomorphically onto [0, 2π] with α(2πk/N ) = 2πk/N .
Part 2. Fix α ∈ (0, 2π/N ) and consider the smooth optimization problem


maximize F (θ) :=


N
X


cos(θj − α)

j=1

subject to g1 (θ) :=

N
X

θj ≡ 0

(mod 2π),

g2 (θ) :=

j=1

N
X

sin(θj − α) = 0

j=1

on the compact torus (R/2πZ)N . Since Re(e−iα Tr(U )) = F (θ) and Im(e−iα Tr(U )) = g2 (θ),
the feasible set Kα is compact and nonempty (containing the boundary point U (ϕ(α)), where
F = |HN (ϕ(α))| ≥ N − 2 ≥ 1 > 0). Hence F attains its global maximum rmax ≥ N − 2 > 0 at
some θ∗ ∈ Kα .
We first verify the linear independence constraint qualification (LICQ) at θ∗ . The gradients
∗ − α)) are linearly dependent if and
∇g1 (θ∗ ) = (1, . . . , 1) and ∇g2 (θ∗ ) = (cos(θ1∗ − α), . . . , cos(θN
only if cos(θj∗ − α) = c0 is independent of j, meaning θj∗ − α ≡ ±γ (mod 2π) for some γ ∈ [0, π].
• If sin γ = 0, then either all θj∗ ≡ α (giving θj∗ ≡ N α ∈ (0, 2π), impossible) or all θj∗ ≡ α + π
(which yields F (θ∗ ) = −N < 0, contradicting F (θ∗ ) = rmax > 0).
P

• If sin γ ̸= 0, let k coordinates have +γ and N − k have −γ. Then 0 = g2 (θ∗ ) = (2k − N ) sin γ
P
forces N even and k = N/2, whence θj∗ ≡ N α ∈ (0, 2π), again impossible.
Thus LICQ holds at every global maximizer θ∗ . By the Lagrange multiplier theorem, there exist
λ, µ ∈ R such that the Lagrangian
L(θ) := F (θ) + λg2 (θ) + µg1 (θ) =

p

1 + λ2

N
X

cos(θj − α − ψ) + µ

j=1

N
X

θj

j=1

(where tan ψ = λ) satisfies ∇L(θ∗ ) = 0 √
and δ 2 L(θ∗ )[η] ≤ 0 for all η ∈ ker Dg1 (θ∗ ) ∩ ker Dg2 (θ∗ ).
∗
Stationarity gives sin(θj − α − ψ) = µ/ 1 + λ2 for all j, so θj∗ − α − ψ ∈ {γ0 , π − γ0 } (mod 2π)
takes at most two values with opposite cosines cos γ0 and − cos γ0 .
• If cos γ0 = 0, all θj∗ coincide modulo 2π, forcing Tr(U ∗ ) = N ζk and α ∈ 2π
N Z, a contradiction.
• Thus cos γ0 =
̸ 0. Suppose a block of m ≥ 2 coordinates shares a common angle θa∗ with
P
cos(θa∗ − α − ψ) < 0. Choose any nonzero η supported on that block with ηj = 0. Then
P
P
∇g1 (θ∗ )·η = ηj = 0 and ∇g2 (θ∗ )·η = cos(θa∗ −α) ηj = 0, so η ∈ ker Dg1 (θ∗ )∩ker Dg2 (θ∗ ).
Yet
p
X
δ 2 L(θ∗ )[η] = − 1 + λ2 cos(θa∗ − α − ψ)
ηj2 > 0,
j

contradicting second-order optimality.
6


Therefore, the negative-cosine block has multiplicity at most 1. Since α ∈
/ 2π
N Z, it cannot have
multiplicity 0, so it has multiplicity exactly 1 and the remaining N − 1 eigenvalues are equal: U ∗
is conjugate to U (ϕ) for some ϕ ∈ [0, 2π). Because arg HN (ϕ) = α ∈ (0, 2π/N ), Part 1 yields the
unique solution ϕ = ϕ(α), proving | Tr(U )| ≤ |HN (ϕ(α))| with equality only on the conjugacy
orbit O(ϕ(α)).

4

Exact Global HKS Minimax Depth: Wedge Barrier and Cone
Dominance

We first record two short, completely general order-theoretic lemmas on any compact connected Riemannian manifold M (whose underlying integer-order inequalities are checked in Lean Theorems 11
and 12).
Lemma 4.1 (Rooted Equivalence and Open-Sublevel Reduction). Let V ∈ C ∞ (M, R) attain its
global minimum at xmin ∈ M .
1. The symmetric HKS depth (2) satisfies mHKS = supx∈M Vb (x, xmin ) − V (x) .


2. Every x ∈ M satisfies Vb (x, xmin ) − V (x) ≤ supx∗ ∈LocMin(V ) Vb (x∗ , xmin ) − V (x∗ ) .


Proof. (1) By path concatenation, Vb (x, y) ≤ max(Vb (x, xmin ), Vb (y, xmin )). Since V (xmin ) ≤
min(V (x), V (y)), Lean Theorem 11 gives Vb (x, y) − V (x) − V (y) + V (xmin ) ≤ max(Vb (x, xmin ) −
V (x), Vb (y, xmin ) − V (y)), and setting y = xmin attains equality. (2) Fix x ∈ M and ε > 0. Let Cε
be the connected component of the open set {y ∈ M : V (y) < V (x) + ε} containing x; since M
is a manifold, Cε is path-connected. Let x∗ ∈ Cε minimize V on the compact closure Cε . Since
V (x∗ ) ≤ V (x) < V (x)+ε, x∗ cannot lie on ∂Cε (where V = V (x)+ε), so x∗ ∈ Cε is a local minimum
of V on M , with Vb (x, x∗ ) ≤ V (x) + ε. By ultrametricity Vb (x, xmin ) ≤ max(Vb (x, x∗ ), Vb (x∗ , xmin ))
and Lean Theorem 12,
Vb (x, xmin ) − V (x) ≤ max ε, Vb (x∗ , xmin ) − V (x∗ ) .


Letting ε → 0+ completes the proof.
Next we prove the exact trigonometric cone identity showing that the fundamental arc Γ1
dominates every higher center-vortex arc Γk (2 ≤ k ≤ ⌊N/2⌋) pointwise.
Lemma 4.2 (Exact Trigonometric Cone Dominance of Γ1 over Γk ). Let N ≥ 4, 2 ≤ k ≤ ⌊N/2⌋,
. Then for every ϕ̃ ∈ (0, 2π/N ),
and ψ := 2π(k−1)
N
h

∆k (ϕ̃) := Re 1 − eiψ N ζ1 − HN (ϕ̃)


i

> 0,

(15)

with ∆k (0) ≥ 0 and ∆k (2π/N ) = 0.
Proof. Write 1 − eiψ = 2 sin π(k−1)
eiθ with θ := − π2 + π(k−1)
N
N , and introduce the two unit cone
π(k+1)
π
iθ
iθ
1
2
generators u1 := e (θ1 := − N ) and u2 := e (θ2 := − π2 − 2π
N ). Set a := θ − θ2 =
N
π
π
and b := θ1 − θ = π2 − πk
,
so
a
+
b
=
θ
−
θ
=
+
.
Applying
the
exact
2D
cone
identity
1
2
N
2
N
sin(a + b) cos(x) = sin(a) cos(x − b) + sin(b) cos(x + a) (Lean Theorem 10) to x = −(θ + arg(z))
(using cos(−x) = cos x, θ1 = θ + b, and θ2 = θ − a) gives, for every z ∈ C,
cos

π
π(k + 1)
πk
Re(eiθ z) = sin
Re(e−iπ/N z) + cos
Im(e−2πi/N z).
N
N
N

π
π π
Evaluate both inner products at z = N ζ1 − HN (ϕ̃) with w := ϕ̃ − N
∈ (− N
, N ) and s := 2π
N − ϕ̃ ∈
2π
(0, N ):


π
− (N − 1) cos w + cos (N − 1)w ,
g(w) := Re e−iπ/N (N ζ1 − HN (ϕ̃)) = N cos
N


−2πi/N
q(s) := Im e
(N ζ1 − HN (ϕ̃)) = (N − 1) sin s − sin (N − 1)s .

7


For g(w): g is even, g(±π/N ) = 0, and on w ∈ (0, π/N ) we have g ′ (w) = (N − 1)[sin w −
sin((N − 1)w)] = −2(N − 1) sin( N 2−2 w) cos( N2 w) < 0, so g(w) > 0 strictly on (−π/N, π/N ).
For q(s): q(0) = 0 and on s ∈ (0, 2π/N ) we have q ′ (s) = (N − 1)[cos s − cos((N − 1)s)] =
2(N − 1) sin( N2 s) sin( N 2−2 s) > 0, so q(s) > 0 strictly on (0, 2π/N ). Finally, for 2 ≤ k ≤ ⌊N/2⌋ and
π
N ≥ 4, we have sin π(k−1)
> 0, cos N
> 0, sin π(k+1)
> 0, and cos πk
N
N
N ≥ 0. Hence
∆k (ϕ̃) =

i
h
2 sin π(k−1)
πk
π(k + 1)
N
g(w)
+
cos
q(s)
>0
sin
π
cos N
N
N

(16)

for every ϕ̃ ∈ (0, 2π/N ).
Proof of Theorem 1.3. Part 1. Along the boundary arc Γ1 (ϕ = 2u, u ∈ [0, π/N ]), we have
|HN (ϕ)|2 = (N − 1)2 + 1 + 2(N − 1) cos(N ϕ) and Re HN (ϕ) = (N − 1) cos ϕ + cos((N − 1)ϕ).
Differentiating with respect to ϕ yields the common-factor identity


d
W HN (ϕ) = (N − 1)βF sin ϕ + sin((N − 1)ϕ) + 2N (N − 1)βA sin(N ϕ)
dϕ
= 2(N − 1) sin(N u) fN (u),

(17)

where fN (u) = βF cos((N − 2)u) + 2N βA cos(N u). On (0, π/N ), sin(N u) > 0. Moreover,
fN (0) = βF + 2N βA > 0, while
fN

π

N

= −βF cos

2π
− 2N βA < 0
N

′ (u) = −(N − 2)β sin((N − 2)u) −
for every N ≥ 4 (with βA > 0 when N = 4). Since fN
F
2N 2 βA sin(N u) < 0 on all of (0, π/N ), fN is strictly decreasing and has a unique zero u∗ ∈ (0, π/N ).
Thus ϕ∗ = 2u∗ is the unique global maximizer of W (HN (ϕ)) on [0, 2π/N ], with ϕ∗ ≤ Nπ−2 (attained
at βA = 0 for N ≥ 5). For N = 4, Re H4 (ϕ∗ ) = 4 cos3 ϕ∗ > 0 since ϕ∗ ∈ (0, π/2); for N ≥ 5,
d
dϕ Re HN (ϕ) = −2(N − 1) sin(N u) cos((N − 2)u) changes sign from negative to positive at
π
ϕW
∗ = N −2 , so
 π 
π
Re HN (ϕ∗ ) ≥ Re HN
= (N − 2) cos
> 0.
N −2
N −2
Hence α∗ := arg HN (ϕ∗ ) ∈ (0, 2π/N ) satisfies cos α∗ = Re HN (ϕ∗ )/|HN (ϕ∗ )| > 0.
Part 2 (Lower bound). Consider the V-shaped two-ray barrier Sα∗ := Rα∗ ∪ R−α∗ =
{re±iα∗ : r ≥ 0} ⊂ C. Since 0 < α∗ < 2π/N , C \ Sα∗ is the disjoint union of the open right
wedge Ω+ := {reiθ : r > 0, |θ| < α∗ } containing N and its open complement Ω− := {reiθ : r >
0, α∗ < θ < 2π − α∗ } containing N ζ1 , . . . , N ζN −1 . Let γ : [0, 1] → SU(N ) be any continuous path
from ζ1 IN to IN . Then t 7→ Tr(γ(t)) is a continuous path in HN from N ζ1 ∈ Ω− to N ∈ Ω+ , so
there exists t0 ∈ (0, 1) such that z0 := Tr(γ(t0 )) ∈ Sα∗ ∩ HN . Writing z0 = re±iα∗ , Theorem 1.2
(together with conjugation symmetry Tr(U ∗ ) = Tr(U )) yields 0 ≤ r ≤ |HN (ϕ∗ )|. Because βF ≥ 0,
βA ≥ 0, and cos α∗ > 0, the radial profile r 7→ W (re±iα∗ ) = −βF r cos α∗ − βA r2 is monotonically
non-increasing on [0, ∞), so

V (γ(t0 )) = W (re±iα∗ ) ≥ W |HN (ϕ∗ )|eiα∗ = W HN (ϕ∗ ) .


Taking the infimum over all paths γ gives Vb (ζ1 IN , IN ) ≥ W (HN (ϕ∗ )). On the other hand, the
explicit arc U (ϕ) (ϕ ∈ [0, 2π/N ]) attains maxϕ V (U (ϕ)) = W (HN (ϕ∗ )). Therefore Vb (ζ1 IN , IN ) =
W (HN (ϕ∗ )) and d(ζ1 IN ) = W (HN (ϕ∗ )) − W (N ζ1 ), which simplifies to (6) using |N ζ1 |2 −
|HN (ϕ∗ )|2 = N 2 − [(N − 1)2 + 1 + 2(N − 1) cos(N ϕ∗ )] = 2(N − 1)(1 − cos(N ϕ∗ )).
Part 2 (Global upper bound and strict dominance of ζ1 IN ). By Theorem 1.1 and
Lemma 4.1, we have mHKS = max0≤k≤N −1 d(ζk IN ) (with d(IN ) = 0). By conjugation symmetry
V (U ) = V (U ), it suffices to consider 1 ≤ k ≤ ⌊N/2⌋. For any k ∈ {2, . . . , ⌊N/2⌋}, consider the
piecewise boundary path from ζk IN to IN traversing Γk , Γk−1 , . . . , Γ1 . Its maximum height is
8


max1≤j≤k maxΓj W . Separating the j = 1 arc from 2 ≤ j ≤ k and using V (ζk IN ) ≥ V (ζj IN )
(strictly for j < k whenever βF > 0), we obtain


d(ζk IN ) ≤ max max W − V (ζk IN ), max hj ,
Γ1

hj := max W − V (ζj IN ).
Γj

2≤j≤k

For any j ∈ {2, . . . , ⌊N/2⌋} and any ϕ = 2π(j−1)
+ ϕ̃ ∈ Γj (ϕ̃ ∈ [0, 2π/N ]), we have HN (ϕ) =
N
2π(j−1)
iψ
2
j
e HN (ϕ̃) with ψj = N . Thus |HN (ϕ)| = |HN (ϕ̃)|2 , and the adjoint parts of W (HN (ϕ)) −
W (N ζj ) and W (HN (ϕ̃)) − W (N ζ1 ) cancel identically, leaving
W (HN (ϕ̃)) − W (N ζ1 ) − W (HN (ϕ)) − W (N ζj )


h

= βF Re 1 − eiψj N ζ1 − HN (ϕ̃)


i

= βF ∆j (ϕ̃) ≥ 0

by Lemma 4.2, with strict inequality on ϕ̃ ∈ (0, 2π/N ) whenever βF > 0. At the endpoints of
Γj , when βF > 0 we have W (N ζj−1 ) − W (N ζj ) ≤ W (N ) − W (N ζ1 ) < 0 < h1 (at ϕ̃ = 0) and
W (N ζj )−W (N ζj ) = 0 < h1 (at ϕ̃ = 2π/N ); hence every maximizer on Γj yields hj < h1 = d(ζ1 IN )
strictly when βF > 0. Because V (ζk IN ) > V (ζ1 IN ) also yields maxΓ1 W − V (ζk IN ) < maxΓ1 W −
V (ζ1 IN ) = h1 , we conclude d(ζk IN ) < d(ζ1 IN ) strictly for all 2 ≤ k ≤ ⌊N/2⌋ whenever βF > 0.
When βF = 0, the same comparison gives d(ζk IN ) ≤ h1 = 4(N − 1)βA ; conversely, since N ζk ∈ Ω−
for every 1 ≤ k ≤ N − 1, the two-ray barrier Sπ/N yields Vb (ζk IN , IN ) ≥ W (HN (π/N )) =
−(N − 2)2 βA , so d(ζk IN ) = 4(N − 1)βA for all 1 ≤ k ≤ N − 1. In both cases, mHKS = d(ζ1 IN ).

5

Closed-Form SU(4), Pure-Wilson N ≥ 5, and the N = 7 vs. N = 8
Transition

Proof of Theorem 1.4. Part 1 (SU(4)). At N = 4, u = ϕ/2 ∈ (0, π/4), so c := cos ϕ =
cos(2u) ∈ (0, 1) and cos(4u) = 2c2 − 1. The saddle equation (5) becomes 16βA c2 + βF c − 8βA = 0,
whose unique positive root is (7). Using the exact Chebyshev identities Re H4 (ϕ) = 4c3 and
|H4 (ϕ)|2 = 16 − 48c2 + 48c4 (Lean Theorem 1), formula (6) becomes
mHKS (SU(4); βF , βA ) = −4βF c3∗ + 48βA c2∗ (1 − c2∗ ) = c2∗ (24βA − βF c∗ )
by the exact polynomial reduction modulo 16βA c2∗ + βF c∗ − 8βA = 0 (Lean Theorem 2). At βF = 0,
2c2∗ = 1 gives 12βA (Lean Theorem 3). For βF > 0, βA > 0, substituting βF c∗ = 8βA (1 − 2c2∗ ) into
βF2 c2∗ (24βA − βF c∗ ) gives the exact factorization (9) (Lean Theorem 4). Since 0 < c2∗ < 1/2, Lean
Theorem 5 yields 1 − (1 − 2c2∗ )2 (1 + c2∗ ) = c2∗ (3 − 4c4∗ ) > 2c2∗ > 0, proving the strict universal bound
3 /β 2 . Setting x := β /β → 0+ gives c = 8x−1024x3 +O(x5 ) and
mHKS (SU(4); βF , βA ) < 1024βA
∗
A
F
F
2
2
2
2
6
(1−2c∗ ) (1+c∗ ) = 1−3c∗ +4c∗ = 1−192x2 +O(x4 ), whence mHKS = βF (1024x3 −196608x5 +O(x7 )).
Part 2 (Pure Wilson and pure adjoint). At βA = 0, βF > 0 (N ≥ 5), (5) reduces to
π
W
cos((N − 2)u) = 0 on (0, π/N ), giving u∗ = 2(Nπ−2) and ϕW
∗ (N ) = N −2 . Since cos((N − 1)ϕ∗ ) =
π
π
cos(π + N −2 ) = − cos N −2 , (6) simplifies directly to (10). At N = 5 and N = 6, cos(2π/5) =
√
√
√
√
( 5 − 1)/4, cos(π/3) = 1/2, and cos(π/4) = 2/2 give 5 5−11
βF > 0 and (3 − 2 2)βF > 0
4
2
−3 ) and
(positivity certified in Lean Theorem 13). Expanding N cos(2π/N ) = N − 2π
N + O(N
2
(N − 2) cos( Nπ−2 ) = (N − 2) − 2(Nπ−2) + O(N −3 ) gives (11) (note that the two-term asymptotic is
only accurate at large N ; for N ≤ 7, 2 − 3π 2 /(2N ) is negative while the exact depth (10) is strictly
π
π
positive). At βF = 0, βA > 0: for N ≥ 4, (5) gives u∗ = 2N
, ϕ∗ = N
, |HN (π/N )| = N − 2, and
Adj
2
2
mHKS = βA (N − (N − 2) ) = 4(N − 1)βA (Lean Theorem 6). The same formula holds for N = 3
because Theorem 1.2 applies for all N ≥ 3 and Sπ/3 separates 3ζ1,2 from 3 with |H3 (π/3)| = 1
(giving depth (9 − 1)βA = 8βA , attained along U (ϕ)), and for N = 2 because Tr(SU(2)) = [−2, 2]
with the barrier Tr = 0 separating −2 from +2 (giving depth (4 − 0)βA = 4βA ; see also [8]).
9


Part 3 (Convexity and N = 7 vs. N = 8 transition). By Theorem 1.3,
mHKS (SU(N ); βF , βA ) =

max

ϕ∈[0,2π/N ]

h


βF N cos


2π
− Re HN (ϕ)
N
i

+ 2(N − 1)βA 1 − cos(N ϕ)

is the pointwise maximum of linear functions of (βF , βA ), hence convex and positively 1homogeneous. By Danskin’s envelope theorem (since the maximizer ϕ∗ is unique), for βA > 0 its
partial derivatives are

∂mHKS
= 2(N − 1) 1 − cos(N ϕ∗ ) > 0,
∂βA

∂mHKS
2π
= N cos
− Re HN (ϕ∗ ).
∂βF
N

As βF increases from 0 to ∞ at fixed βA > 0, ϕ∗ increases strictly from π/N to π/(N − 2) (or
d
π/2 for N = 4). Since dϕ
Re HN (ϕ) = −2(N − 1) sin(N u) cos((N − 2)u) < 0 on (0, π/(N − 2)),
Re HN (ϕ∗ ) decreases strictly from (N − 2) cos(π/N ) to (N − 2) cos(π/(N − 2)) (or 0 for N = 4).
Therefore βF 7→ mHKS (SU(N ); βF , βA ) is strictly convex on [0, ∞), with initial slope at βF = 0
given by
∂mHKS
2π
π
σN :=
= N cos
− (N − 2) cos .
∂βF βF =0
N
N
Setting t := cos(π/N ), Lean Theorem 14 gives the exact identity
σN = 2N t2 − (N − 2)t − N = 2 cos

π 
π
π
− 2N sin2
1 + 2 cos
.
N
2N
N

Direct certified 55-digit interval evaluation (Table 2) gives σ4 ≈ −1.4142 <
5 ≈ −0.8820 < 0,
q 0, σ√
√
σ6 ≈ −0.4641 < 0, and σ7 ≈ −0.1404 < 0. At N = 8, σ8 = 4 2 − 3 2 + 2 > 0 because
(32 − 18)2 = 196 > 162 = 92 · 2 (Lean Theorem 15). For every N ≥ 9, sin(π/(2N )) < π/(2N ),
1 + 2 cos(π/N ) < 3, π 2 < 10, and cos(π/N ) ≥ cos(π/9) > 9/10 yield
σN > 2 ·

3π 2
9
30
9
−
> −
>0
10
2N
5 2N

(cleared integer inequality 150 < 18N proved for all N ≥ 9 in Lean Theorem 15). Because the
asymptotic slope as βF → ∞ is mWilson
HKS (SU(N ); 1) > 0 for all N ≥ 5 (and 0 for N = 4), strict
convexity immediately implies the three regimes of Part 3.

6

Morse–Bott Saddle Geometry and Exact Spectral-Gap / LSI
Rates

Proof of Theorem 1.5. Part 1. The centralizer of U (ϕ∗ ) in SU(N ) is K := S(U(N − 1) × U(1)),
of dimension (N − 1)2 , so O(ϕ∗ ) ∼
= SU(N )/K ∼
= CPN −1 has dimension 2(N − 1), giving 2(N − 1)
zero modes of Hess V (U (ϕ∗ )). The orthogonal complement k = su(N − 1) ⊕ RHarc splits into the
1-dimensional hypocycloid arc direction Harc = i diag(1, . . . , 1, −(N − 1)) and the ((N − 1)2 − 1)dimensional simple subalgebra su(N − 1) acting on the (N − 1)-fold degenerate eigenspace eiϕ∗ .
Along Harc , differentiating (17) at u∗ = ϕ∗ /2 (where fN (u∗ ) = 0) yields
h

d2
W
(H
(ϕ))
=
−(N
−
1)
sin(N
u
)
(N − 2)bF sin (N − 2)u∗
∗
N
2
dϕ
ϕ=ϕ
∗

i

+ 2N 2 bA sin(N u∗ ) < 0,

10


giving exactly 1 strictly negative eigenvalue. On su(N − 1), Ad(SU(N − 1))-invariance forces
Hess V (U (ϕ∗ )) su(N −1) to be a scalar multiple of the identity; evaluating (14) on a traceless diagonal
perturbation η = (η1 , . . . , ηN −1 , 0) with

PN −1
j=1

ηj = 0 (for which

P

ηj eiθj = 0) gives the eigenvalue

λ⊥ = Re eiϕ∗ C = bF cos ϕ∗ + 2bA (N − 1) + cos(N ϕ∗ ) .


Since N ≥ 4 implies ϕ∗ ∈ (0, π/2) (as ϕ∗ ≤ Nπ−2 ≤ π2 and strict for N = 4, bA > 0), we have
cos ϕ∗ > 0 and (N − 1) + cos(N ϕ∗ ) ≥ N − 2 ≥ 2 > 0, hence λ⊥ > 0. The dimension count
1 + (N − 2) + (N − 1)(N − 2) + 2(N − 1) = N 2 − 1 is verified in Lean Theorem 8.
Part 2. Fix ε > 0. By Theorem 1.3 and Theorem 1.2, V (U ) ≥ W (HN (ϕ∗ )) on the compact
set T −1 (Sα∗ ). By continuity of V and compactness of SU(N ), choose δ > 0 sufficiently small that:
(a) Bδ := {U : dist(Tr U, Sα∗ ) ≤ 2δ} satisfies V (U ) ≥ W (HN (ϕ∗ )) − ε on Bδ ; and (b) N ζ1 ∈ Ωδ− :=
{z ∈ Ω− : dist(z, Sα∗ ) > 2δ} while N ∈
/ Ω− . Choose a smooth cutoff χδ ∈ C ∞ (SU(N ), [0, 1]) with
−1
δ
χδ ≡ 1 on T (Ω− ) and χδ ≡ 0 on T −1 (C \ Ω− ). Then supp(∇χδ ) ⊂ Bδ , so the Dirichlet form
obeys
Z
∥∇χδ ∥2∞ −λ(W (HN (ϕ∗ ))−ε)
Eµλ (χδ , χδ ) =
|∇χδ |2 dµλ ≤
e
.
Zλ
SU(N )
Choosing a small geodesic ball Br (ζ1 IN ) ⊂ T −1 (Ωδ− ) on which V ≤ V (ζ1 IN ) + ε gives µλ (χ2δ ) ≥
vol(Br ) −λ(V (ζ1 IN )+ε)
. Meanwhile, on a small ball around IN ∈ {χδ = 0}, µλ (χδ = 0) → 1 as
Zλ e
λ → ∞ when bF > 0 (and µλ (χδ = 0) ≥ 1/N by ZN symmetry when bF = 0), so Varµλ (χδ ) =
µλ (χ2δ ) − µλ (χδ )2 ≥ c0 µλ (χ2δ ) for large λ and a positive constant c0 . Hence
2ρLSI (µλ ) ≤ λ1 (µλ ) ≤

Eµλ (χδ , χδ )
≤ Cδ,r e−λ(d(ζ1 IN )−2ε) .
Varµλ (χδ )

Taking λ1 log, letting λ → ∞, and then ε → 0+ yields lim supλ→∞ λ1 log λ1 (µλ ) ≤ −d(ζ1 IN ) and
lim supλ→∞ λ1 log ρLSI (µλ ) ≤ −d(ζ1 IN ). Conversely, the Holley–Kusuoka–Stroock logarithmic
Sobolev lower bound [5, Theorem 2.1 and Section 3] (see also [7]) on the compact connected
Riemannian manifold SU(N ) gives lim inf λ→∞ λ1 log ρLSI (µλ ) ≥ −mHKS , which together with
λ1 ≥ 2ρLSI and Theorem 1.3 (mHKS = d(ζ1 IN )) proves (12).

7

Formal Verification and 55-Digit Certified Enclosures

To guarantee zero algebraic or numerical slips, we accompany this manuscript with an open-source
MIT verification suite comprising three independent layers:
1. Standalone Pure-Init Lean 4.36.0 Core (lean/SUNCenterVortexArrhenius.lean):
Sixteen theorems compiled with warningAsError := true, zero Mathlib, zero sorryAx,
zero Classical.choice, and zero Lean.ofReduceBool (audited via AuditAxioms.lean;
every theorem depends on at most [propext, Quot.sound] or no axioms at all). The
Lean core verifies unconditional Z-polynomial identities (Theorems 1–10 and 14: SU(4)
Chebyshev traces, quadratic depth reduction, pure-adjoint and universal cubic ideal factorizations, strict upper-bound polynomial, general-SU(N ) pure-adjoint depth, Bachas–Dashen
negative curvature, Morse–Bott dimension count, hypocycloid angular-velocity ideal identity, 2D trigonometric cone identity, and the σN rewrite), integer-order HKS reductions
(Theorems 11–12), and concrete integer-inequality certificates (Theorems 13, 15, 16: pureWilson SU(5)/SU(6) positivity, N = 8 and N ≥ 9 threshold inequalities, and the SU(4)
benchmark enclosure mHKS (SU(4); 1, 1) ∈ (10.6755130, 10.6755137)). By standard algebra,
every unconditional identity in Z[x1 , . . . , xk ] holds identically in every commutative ring
(in particular R); this ring-transfer step, the analytic reductions to the integer certificates
(e.g. σ8 > 0 ⇐⇒ 196 > 162, cos(π/9) > 9/10, and monotonicity of c 7→ c2 (24 − c)), the
real-valued order arguments of Lemma 4.1, and all Lie-theoretic / HKS analytic proofs are
carried out in Sections 2–6 and are not formalized in Lean.
11


2. 55-Digit Zero-Float Interval Verifier (scripts/verify_zero_float.py): Pinned to
mpmath==1.3.0 (iv.dps = 55), checked by self-AST inspection (AST_AUDIT = [0, 0, 0,
0]: zero float literals, zero float() calls, zero math/numpy/scipy imports, zero complex
literals; note that AST inspection checks syntactic constructs and does not independently
rule out int/int division, which is avoided by construction via Fraction and iv.mpf). It
certifies the SU(4) closed form against monotonicity-pruned 1D interval branch-and-bound
maximization to 10−35 (carrying pruned upper bounds across all iterations), pure-Wilson
depths (N ≥ 5) and the N ∈ {5, 6, 7} U-shaped minima, and Morse–Bott index-1 eigenvalues
and interior cone positivity for N ∈ {4, 5, 6, 7, 8, 10, 12}. As an independent heuristic discretegrid cross-check (not a continuous bound), it also computes discrete minimax depths on the
n = 36 3D SU(4) Weyl-alcove simplex (9,139 vertices, 50,616 edges) at (βF , βA ) = (1, 1),
yielding ddisc (ζ1 I4 ) = 10.6754292355 . . . (within 8.405 × 10−5 of the exact continuous value
10.6755132818 . . . ) and ddisc (ζ2 I4 ) = 9.5119170995 · · · < ddisc (ζ1 I4 ).
3. Automated Regression Suite (tests/test_verify_zero_float.py): Seven tests pass
under pytest -v -W error, confirming bit-exact reproducibility of certificates/report.
json with SHA-256 digest
f14495df80c54dbc7774b93f7a4a427533e7d7a9b35b4239513b3beb1a26b757.

Table 1: Certified 55-digit enclosures (rounded to 12 significant digits) for SU(4) Bhanot–Creutz
Arrhenius depths mHKS (SU(4); βF , βA ) from (8), verified against monotonicity-pruned 1D interval
3 /β 2 .
B&B (10−35 ) and the universal strict cubic upper bound 1024 βA
F
βF

βA

c∗ = cos ϕ∗

mHKS (SU(4); βF , βA )

3
/βF2 )
mHKS /(1024βA

0
1/4
1
4
10
1
1

1
1
1
1
1
1/20
10−3

0.707106781187
0.699337438242
0.676546978307
0.593070330817
0.460582304803
0.318729304409
0.007998976262

12.0000000000
11.6522417217
10.6755132818
7.60716977076
4.11420427580
0.0895268530435
1.02380344232 × 10−6

—
0.000711196394
0.010425305939
0.118862027668
0.401777761308
0.699428539402
0.999808049137

Table 2: Certified 55-digit enclosures (rounded to 9–12 significant digits) for the initial βF slope σN = N cos(2π/N ) − (N − 2) cos(π/N ) (exhibiting the N = 7 vs. N = 8 monotonicity
†
transition), exact pure-Wilson depth mWilson
HKS (SU(N ); 1) ( analytic value 0 at N = 4), canonical
depth mHKS (SU(N ); 1, 1), and Morse–Bott index-1 saddle quantities W ′′ (ϕ∗ ) and λ⊥ (ϕ∗ ) at
(βF , βA ) = (1, 1).
N

σN

mWilson
HKS (N ; 1)

mHKS (N ; 1, 1)

W ′′ (ϕ∗ )

λ⊥ (ϕ∗ )

4
5
6
7
8
10
12
16
20

−1.4142135624
−0.8819660113
−0.4641016151
−0.1404157265
+0.1135770544
+0.4817178134
+0.7330465825
+1.0510785945
+1.2427401952

0†
0.04508497187
0.17157287525
0.31934364114
0.46070182679
0.69913368366
0.88173968246
1.13308174964
1.29459077168

10.6755132818
15.1707332840
19.5690188537
23.8816195287
28.1289282495
36.4899966931
44.7379974895
—
—

−99.7159950
−209.296524
−376.996981
−614.770492
−934.592505
−1868.32979
−3274.14469
—
—

4.70515422
6.80819075
8.86564154
10.9007739
12.9237728
16.9510185
20.9659097
—
—

12


Table 3: Certified 55-digit enclosures (rounded to 12 significant digits) for the unique non-monotonic
U-shaped minimum of βF 7→ mHKS (SU(N ); βF , βA ) in the intermediate permanent-metastability
regime N ∈ {5, 6, 7}.

8

N

ϕmin

(βF /βA )min

mmin /βA

4(N − 1)

Relative drop

5
6
7

0.939196477584
0.644604873585
0.478060548751

43.4785391800
15.3345610929
3.90139010404

8.13124685142
17.4781162176
23.7491440226

16
20
24

49.1797%
12.6094%
1.0452%

Discussion and Open Problems

Together with our earlier SU(2) and SU(3) analyses [8, 9], Theorems 1.1–1.5 complete the exact
phase diagram of one-plaquette Bhanot–Creutz center-vortex metastability across all special
unitary groups SU(N ), revealing four distinct regimes: (1) finite-spinodal low ranks N ∈ {2, 3};
(2) borderline rank N = 4, where pure Wilson has a cubic inflection (mHKS = 0) while any
3 /β 2 ; (3) intermediate permanentβA > 0 opens the algebraic barrier c2∗ (24βA − βF c∗ ) ∼ 1024βA
F
metastability ranks N ∈ {5, 6, 7}, where mHKS > 0 persists down to βA = 0 yet the barrier is strictly
U-shaped in βF /βA ; and (4) high-rank monotonically strengthening permanent metastability
N ≥ 8, where mWilson
HKS (SU(N ); βF ) → 2βF and mHKS increases strictly in both couplings.
Two natural open problems arise directly from Theorem 1.5: (i) computing the exact Eyring–
Kramers prefactor of λ1 (µλ ) and ρLSI (µλ ) around the CPN −1 Morse–Bott saddle orbit O(ϕ∗ )
via the Menz–Schlichting [7] Laplace expansion on homogeneous spaces; and (ii) determining
whether the exact pure-Wilson single-plaquette depth mWilson
HKS (SU(N ); λ′ tH N ) ∼ 2λ′ tH N induces
a quantitative threshold for multi-plaquette 2D/4D lattice Yang–Mills Glauber and Langevin
mixing times at large N .

References
[1] D. J. Gross and E. Witten, Possible third-order phase transition in the large-N lattice gauge
theory, Phys. Rev. D 21 (1980), 446–453.
[2] S. R. Wadia, N = ∞ phase transition in a class of exactly soluble model lattice gauge theories,
Phys. Lett. B 93 (1980), 403–410.
[3] G. Bhanot and M. Creutz, Variant actions and phase structure in lattice gauge theory, Phys.
Rev. D 24 (1981), 3212–3217.
[4] C. Bachas and R. Dashen, Phase transitions and local minima of the action, Nucl. Phys. B
210 (1982), 583–597.
[5] R. A. Holley, S. Kusuoka, and D. W. Stroock, Asymptotics of the spectral gap with applications
to the theory of simulated annealing, J. Funct. Anal. 83 (1989), 333–347.
[6] N. Kaiser, Mean eigenvalues for simple, simply connected, compact Lie groups, J. Phys. A:
Math. Gen. 39 (2006), 15287–15298.
[7] G. Menz and A. Schlichting, Poincaré and logarithmic Sobolev inequalities by decomposition of
the energy landscape, Ann. Probab. 42 (2014), no. 5, 1809–1884.
[8] L. Eriksson, Sharp Spinodal Spectral-Gap vs. Log-Sobolev Separation and Universal Crossover
Profile for the SU(2) Bhanot–Creutz Lattice Yang–Mills Plaquette Measure, AIRR.SCIENCE
record ARR-2026-7XTNTC9DJ19SZAFB (2026), https://airr.science/papers/ARR-2026-7
XTNTC9DJ19SZAFB/.

13


[9] L. Eriksson, Spinodal Universality Dichotomy and Sharp 8-Dimensional Spectral-Gap vs.
Log-Sobolev Separation for Higher-Rank SU(N ) Bhanot–Creutz Lattice Yang–Mills Plaquette
Measures, AIRR.SCIENCE record ARR-2026-5X2JNZ6J7F9XW9SB (2026), https://airr.sci
ence/papers/ARR-2026-5X2JNZ6J7F9XW9SB/.

14
