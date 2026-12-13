# Exact Quantitative Nonlinear Hard-Blocking Slice Reparameterization, Full Shifted-Slice Coupled Kotecky-Preiss Convergence, and Infinite-Range (J -> infinity) Radon-Nikodym Free-Energy Control at m^2=0 on 4D Z^4 and tilde-D4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-171AWD58C89ACBKZ/](https://airr.science/papers/ARR-2026-171AWD58C89ACBKZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-171AWD58C89ACBKZ/ARR-2026-171AWD58C89ACBKZ-v1.pdf](https://airr.science/papers/ARR-2026-171AWD58C89ACBKZ/ARR-2026-171AWD58C89ACBKZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-171AWD58C89ACBKZ` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** constructive Yang-Mills, Balaban renormalization group, nonlinear hard-blocking slice, Kotecky-Preiss cluster expansion, Radon-Nikodym free energy, D4 lattice gauge theory, finite-range decomposition, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.42/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026171awd58c89acbkz.v1](https://n2t.net/ark:/77985/a1arr2026171awd58c89acbkz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantitative Nonlinear Hard-Blocking Slice Reparameterization, Full Shifted-Slice Coupled Kotecky-Preiss Convergence, and Infinite-Range (J -> infinity) Radon-Nikodym Free-Energy Control at m^2=0 on 4D Z^4 and tilde-D4. AIRR.SCIENCE, ARR-2026-171AWD58C89ACBKZ (v1). https://airr.science/papers/ARR-2026-171AWD58C89ACBKZ/

```bibtex
@article{arr_2026_171awd58c89acbkz,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantitative Nonlinear Hard-Blocking Slice Reparameterization, Full Shifted-Slice Coupled Kotecky-Preiss Convergence, and Infinite-Range (J -> infinity) Radon-Nikodym Free-Energy Control at m^2=0 on 4D Z^4 and tilde-D4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-171AWD58C89ACBKZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-171AWD58C89ACBKZ/},
}
```

## Abstract

We resolve the two remaining single-step small-field analytic boundaries in the constructive b=2 Balaban renormalization group step for four-dimensional SU(N) lattice Yang-Mills theory at bare mass m^2=0 on both Z^4 and tilde-D4. First, we prove an exact quantitative implicit-function theorem for the nonlinear hard-blocking constraint manifold Q_Lambda^{nl}(a_perp + (Q^{lin})^* v) = 0, exploiting the Baker-Campbell-Hausdorff (BCH) integral remainder cancellation ad_X X = ad_Y Y = 0, convexity of theta_Z(t) = 2 arcsin(2 sin(t/2)), and star-shapedness of psi(x) = sqrt(x^2 + (1 - x cot x)^2) to certify Banach contraction existence, uniqueness, C^infinity regularity, and exact block decoupling of the slice map a_sl(a_perp) = a_perp + (Q^{lin})^* phi(a_perp) uniformly for all N >= 2 across g_0 R_perp <= 0.10. Second, on tilde-D4 we construct 12 W(D_4)-isometric 59-edge blocking cells S_r = g_r(S_0) tiling D_4/2D_4 equipped with matching-compatible depth-2 spanning trees T_r' = g_r(T_0') containing all 8 blocking matching edges (analogous to the S_4-isometric leaf-mu hypercube tree on Z^4), enforcing exact algebraic zero sum on ker(Q_L^{lin}) with zero O(theta_max^2) holonomy leakage and certifying unconditional curved gauge floors lambda_inf(0.002) >= 0.668237 and lambda_inf(0.006) >= 0.386291. Propagating a_sl(a_perp) into every single-step interaction and measure factor on the exact slice-complete support E_sl^Lambda (320 links, q_{1,sl}=31, D_{cov,1,sl}=251 on Z^4; 2416 links, q_{1,sl}=122, D_{cov,1,sl}=1357 on tilde-D4) certifies full shifted-slice coupled J=1 Kotecky-Preiss convergence uniformly as N_blk -> infinity. Third, we prove an exact two-sided uniform-in-volume Radon-Nikodym free-energy sandwich comparing d mu_{C_{loc,J}(U)} with the exact infinite-range covariance C_inf(U) = (H_U^Lambda)^{-1} at m^2=0 via the spectral cancellation Lambda_ub(1 - rho) = lambda_inf, together with an exact PSD multi-shell decomposition C_inf(U) = sum_{s=0}^inf Gamma_s(U). All 24 bounds across Tables 1-3 are certified with 35-digit outward-rounded interval arithmetic, 5 zero-axiom Lean 4.36.0 combinatorial checks, and 7 independent numerical tests.

## Full Text

AIRR.SCIENCE · ARR-2026-171AWD58C89ACBKZ v1 [Mathematical Physics] 7 Dec 2026

Exact Quantitative Nonlinear Hard-Blocking Slice
Reparameterization,
Full Shifted-Slice Coupled Kotecký–Preiss
Convergence, and
Infinite-Range (J → ∞) Radon–Nikodym Free-Energy
Control
2
at m = 0 on 4D Z4 and D̃4
Lluís Eriksson
Independent Researcher, Östersund, Sweden
ARR-2026-171AWD58C89ACBKZ

December 7, 2026
Abstract
We resolve the two remaining single-step small-field analytic boundaries in the constructive
b = 2 Bałaban renormalization group step for four-dimensional SU(N ) lattice Yang–Mills theory
at bare mass m2 = 0 on both Z4 and D̃4 [8, 7, 6]. First, we prove an exact quantitative implicitlin ∗
function theorem for the nonlinear hard-blocking constraint manifold Qnl
Λ (a⊥ + (Q ) v) = 0.
Exploiting the exact Lie-algebraic cancellation adX X = adY Y = 0 inside the Baker–Campbell–
Hausdorff (BCH) integral remainder
together with the convexity of θZ (t) = 2 arcsin(2 sin(t/2))
p
cot x)2 , we derive the uniform-in-N residual bound
and star-shapedness of ψ(x) = x2 + (1 − x √
nl
∥QX,r (a⊥ )∥F ≤ 2R⊥ [ψ(θZ (g0 R⊥ )) + g0 R⊥ / 2] and prove by Banach contraction (with Lipschitz constant L = εQ (g0 Rsl ) < 1 across all g0 R⊥ ≤ 0.10) existence, uniqueness, C ∞ regularity, and exact block decoupling of the slice map asl (a⊥ ) = a⊥ + (Qlin )∗ ϕ(a⊥ ), yielding
the deterministic per-link bound ∥asl,e ∥F ≤ Rsl = R⊥ + δsl . Second, on D̃4 we construct 12
W (D4 )-isometric 59-edge blocking cells Sr = gr (S0 ) (|W (D4 )| = 192 = 24 × 8) tiling D4 /2D4 ,
each equipped with a matching-compatible depth-2 spanning tree Tr′ = gr (T0′ ) containing all
8 blocking matching edges (xp , xp + r) (analogous to the S4 -isometric leaf-µ hypercube tree
′
on Z4 ), so that Qlin
X,r (a) = 0 enforces exact algebraic zero sum of the 16 Tr -tree-transported
2
) holonomy leakage. Directly
link variables on arbitrary curved backgrounds with zero O(θmax
lin
on ker QL we certify the unconditional flat floor λ0 (S0 ) ≥ 0.832109, matching-tree Perron–
4 ,L
Frobenius cycle bound PF(S0′ ) ≤ 15.658394, and curved gauge floors λD̃
(0.002) ≥ 0.668237
∞
D̃4 ,L
and λ∞ (0.006) ≥ 0.386291, eliminating any Voronoi-vs.-link subspace or tree-alignment mismatch. Propagating asl (a⊥ ) into every single-step interaction and measure factor—the quadratic
√
4
action shift Vsl,X (with exact block constants CslZ = 2560 and CslD̃4 = 8448 2), the normal
′
Euler–Lagrange variation VLag,X (vanishing for classical backgrounds SW
(U ) = 0 and bounded
′
lin ∗
by 8dΛ µLag (δsl /g0 ) for constrained minimizers SW (U ) = (Q ) λLag (U )), the Wilson remainder, the Haar Jacobian, the nonlinear blocking Jacobian, and all-order off-block Faddeev–Popov
ghost loops—on the exact slice-complete support EslΛ (320 links, q1,sl = 31, Dcov,1,sl = 251
on Z4 ; 2416 links, q1,sl = 122, Dcov,1,sl = 1357 on D̃4 ), we certify full shifted-slice coupled
J = 1 Kotecký–Preiss convergence uniformly as Nblk → ∞. Third, we prove an exact two-sided
uniform-in-volume Radon–Nikodym free-energy sandwich comparing the J-truncated measure
Λ −1
dµCloc,J (U ) with the exact infinite-range covariance C∞ (U ) = (HU
) at m2 = 0, where the
Λ
Λ
Λ
Λ
exact spectral cancellation Λub (1 − ρ̃ ) ≡ λ∞ sharpens the upper P
envelope by ΛΛ
ub /λ∞ ∼ 10–
∞
2
10 , alongside an exact PSD multi-shell decomposition C∞ (U ) = s=0 Γs (U ). All 24 bounds
across Tables 1–3 are certified with 35-digit outward-rounded interval arithmetic, 5 zero-axiom
Lean 4.36.0 combinatorial checks, and 7 independent numerical tests.

1


1

Introduction and Preliminaries

In Bałaban’s constructive renormalization group (RG) approach to four-dimensional SU(N ) lattice Yang–Mills theory [1, 2, 3, 5, 12], a single b = 2 blocking step around a small-field curved
background U integrates fine-lattice fluctuations a ∈ Ω1 (Λ, su(N )) against the hard-blocking Dirac
delta δ(Qnl
Λ (a)), the Haar exponential-coordinate Jacobian JHaar (g0 a), and the curved-background
Faddeev–Popov determinant det MFP (U, a) [9, 11]. Recent papers [8, 7, 6] established infinitevolume curved-background Bochner–Weitzenböck positivity at m2 = 0 on both Z4 and D̃4 =
2−1/4 D4 [4], constructed an explicit positive-semidefinite white-noise finite-range decomposition
(WN-FRD) Cloc,J (U ), bounded JHaar and the nonlinear b = 2 transverse blocking Jacobian JQ,X ,
and resummed all-order off-block Faddeev–Popov ghost loops into a coupled J = 1 Kotecký–Preiss
(KP) cluster expansion [13] via Finner’s inequality [10].
Two explicit single-step analytic boundaries were left open in [6]:
1. Implicit-function slice shift v = ϕ(a⊥ ): While [6] bounded the exact Fubini transverse
lin ∗ −1
Jacobian JQ,X (a) = | det(DQnl
X (a)(QX ) )| , the coupled cluster expansion evaluated the
Wilson action, Jacobians, ghost loops, and cutoff at the flat-hyperplane coordinate a⊥ ∈
ker Qlin rather than at the exact nonlinear slice point asl (a⊥ ) = a⊥ + (Qlin )∗ ϕ(a⊥ ) solving
Qnl
Λ (asl ) = 0.
2. Exact J → ∞ full-covariance comparison: The coupled KP expansion of [8, 7, 6] acted on
the finite-range J = 1 covariance Cloc,1 (U ), without an explicit uniform-in-volume free-energy
Λ )−1 at
comparison between dµCloc,J (U ) and the exact infinite-range covariance C∞ (U ) = (HU
2
m = 0.
Here we close both boundaries rigorously across all SU(N ) (N ≥ 2) on both 4D Z4 and 4D D̃4 .

1.1

Conventions and Hard-Blocked Quadratic Operator

We maintain exact compatibility with [8, 7, 6]:
G
• Inner products and orientation: Hermitian generators {T α }dα=1
(dG = N 2 − 1) of su(N )
P
1 αβ
α
β
α
satisfy Tr(T T ) = 2 δ . Link fields ae =
carry Frobenius norm ∥ae ∥2F =
α ae,α T
P
Tr(a2e ) = 12 α a2e,α and coordinate inner product

⟨a, b⟩coord :=

X

ae,α be,α = 2⟨a, b⟩F .

e,α
−1
Incoming links obey U(y,x) = U(x,y)
and left-multiplication fluctuations Ue′ = eig0 ae Ue obey
−1
a(x,y) U(x,y) . On (su(N ), ⟨·, ·⟩coord ), i adA is real skew-symmetric (equivalently
a(y,x) = −U(x,y)
adA is Hermitian on su(N )C ); the eigenvalues y = g0 (µr − µs ) ∈ R of g0 adA satisfy |y| ≤
√
2g0 ∥A∥F .

• Action, gauge fixing, and hard-blocking subspace: Each coarse block X ∈ B owns
Z4
D̃4
nΛ
own = 16dΛ fine links (dZ4 = 4 =⇒ nown = 64; dD̃4 = 12 =⇒ nown = 192) and 16 fine
sites. Summing over canonical undirected plaquettes P(Λ) (96 squares per block on Z4 ; 512
canonical
√ triangles per block on D̃4 , equivalently 1536 vertex-anchored ordered triangles with
weight 2), the Wilson action is
Λ
SW
(U ) =

X
cΛ
norm
Re Tr(IN − Up ),
g02 p∈P(Λ)

4

cZnorm = 2,

√
4
cD̃
norm = 3 2,

(1)

matching [8, 7, 6]. Defining the covariant divergence GU : Ω1 (Λ, su(N )) → Ω0 (Λ, su(N )) by
P
(GU a)x := e=(x,y) ae (so G∗U GU matches G(U )G(U )∗ of [8]), the Feynman-gauge quadratic
√
Λ = ∆Λ
∗
fluctuation operator HU
W,U + γΛ GU GU (γZ4 = 1, γD̃4 = 1/(3 2), strictly site-local
2


without block-constant projection as in [8]) acts on the linear hard-blocked subspace ker Qlin
L
of per-block dimension nΛ
hb dG , where
4

4

D̃4
4
nD̃
hb := nown − dD̃4 = 192 − 12 = 180.

nZhb := nZown − dZ4 = 64 − 4 = 60,

(2)

lin
4
On Z4 , ker Qlin
L = ker Qcube coincides identically with the 2 -hypercube blocking kernel of [8];
on D̃4 , Lemma 3.1 below proves the curved-background spectral enclosure directly on ker Qlin
L
via 12 W (D4 )-isometric 59-edge cells Sr = gr (S0 ) (avoiding any mismatch with ker Qlin
Vor16 ):
Λ
Λ
0 < λΛ
∞ I ⪯ HU ⪯ Λub I,

K̃ := I −

1
Λ
HU
,
ΛΛ
ub

ρ̃Λ := 1 −

λΛ
∞
∈ (0, 1),
ΛΛ
ub

(3)

√
√
√
4
4
where ΛZub (θmax ) = 16 + (12 + 6 2) sin θmax and ΛD̃
ub (θmax ) = 44 2 + 12 6 sin θmax . The
Λ )−1 .
J-truncated WN-FRD covariance is Cloc,J (U ) = C∞ (U )(I − K̃ 2J ) with C∞ (U ) = (HU

2

Exact Quantitative Nonlinear Hard-Blocking Slice Theorem

By Lemma 3.1 of [6], on both Z4 and D̃4 the fine links of Λ partition globally into pairwise-disjoint
16-link sets LX,r (X ∈ B, r ∈ ΦΛ
+ ), each consisting of 8 disjoint 2-step paths xp → xp + r → xp + 2r.
Writing (Xp , Yp ) for the two fine fluctuations of pair p ∈ {1, . . . , 8} in LX,r around the backgroundblocked coarse link U (1) (so Qnl
X,r (0) = 0), the normalized linear and nonlinear blocking maps
are
Qlin
X,r (a) =

8
1X
(Xp + Yp ),
4 p=1

Qnl
X,r (a) =

8
1X
Z(Xp , Yp ),
4 p=1

Z(X, Y ) :=


1
ln eig0 X eig0 Y , (4)
ig0

∗
lin ∗
with (Qlin
= 41 (v, . . . , v) ∈ su(N )16 satisfying Qlin
X,r ) (v)p
X,r (QX,r ) = IdG . Recall from [6] the spectral
defect ψ(x) := x2 + (1 − x cot x)2 on [0, π) and, for 2 sin(t/2) < 1,

t
θZ (t) := 2 arcsin 2 sin
,
2


t
t
εQ (t) := ψ θZ (t) + √ + sin √ .
2
2


Theorem 2.1 (Quantitative Nonlinear Hard-Blocking Slice Implicit-Function Theorem). Let Λ ∈
{Z4 , D̃4 }, N ≥ 2, and a⊥ ∈ ker Qlin satisfy ∥a⊥,e ∥F ≤ R⊥ for all e ∈ LX,r on the principal branch
0 ≤ g0 R⊥ < π with 2 sin(g0 R⊥ /2) < 1 (equivalently g0 R⊥ < π/3). Define the normalized BCH
residual
h
 g0 R⊥ i
η0 (g0 , R⊥ ) := 2R⊥ ψ θZ (g0 R⊥ ) + √
.
(5)
2
Then:
1. Exact BCH integral remainder and uniform residual bound: For every pair (X, Y )
with ∥X∥F , ∥Y ∥F ≤ R⊥ , setting Z(s) := ig10 ln(eig0 sX eig0 sY ),
Z(X, Y ) − (X + Y ) =

Z 1h
0

i

Φ ig0 adZ(s) e−ig0 s adY X + Y − (X + Y ) ds,


(6)

where Φ(z) = z/(1 − e−z ). Consequently, ∥Z(X, Y ) − (X + Y )∥F ≤ 12 η0 (g0 , R⊥ ) and
Qnl
X,r (a⊥ ) F ≤ η0 (g0 , R⊥ ).

(7)

2. Exact block-decoupled Banach contraction: Suppose ρv > 0 satisfies Rsl := R⊥ + 14 ρv ,
g0 Rsl < π, 2 sin(g0 Rsl /2) < 1 (i.e. g0 Rsl < π/3), εQ (g0 Rsl ) < 1, and
η0 (g0 , R⊥ )
≤ ρv .
1 − εQ (g0 Rsl )
3

(8)


lin ∗
Then the equation Qnl
X,r (a⊥ + (QX,r ) v) = 0 admits a unique solution vX,r = ϕX,r (a⊥,LX,r )
in the closed Frobenius ball B F (0, ρv ) ⊂ su(N ). The solution depends smoothly (C ∞ ) and
exclusively on a⊥ |LX,r (completely block-decoupled across all (X, r)), and the shifted nonlinear
slice configuration asl (a⊥ ) := a⊥ + (Qlin )∗ ϕ(a⊥ ) satisfies
1
ρv
∥δae ∥F = ∥ϕX,r (a⊥ )∥F ≤ δsl := ,
∥asl,e ∥F ≤ Rsl = R⊥ + δsl
(∀e ∈ LX,r ). (9)
4
4

Proof. (1) Differentiating eig0 Z(s) = eig0 sX eig0 sY with respect to s ∈ [0, 1] via the right-trivialized
d ig0 Z
exponential derivative e−ig0 Z ds
e
= ig0 Φ−1 (ig0 adZ )Z ′ (s) gives
ig0 Φ−1 ig0 adZ(s) Z ′ (s) = e−ig0 sY ig0 X eig0 sY + ig0 Y = ig0 e−ig0 s adY X + Y ,


where Φ−1 (ig0 s adX )X = X and Φ−1 (ig0 s adY )Y = Y identically because adX X = adY Y = 0.
Canceling ig0 , applying Φ(ig0 adZ(s) ), and integrating from Z(0) = 0 to Z(1) = Z(X, Y ) yields (6).
Let w(s) := e−ig0 s adY X + Y . Since e−ig0 s adY is orthogonal on (su(N ), ∥ · ∥F ), ∥w(s)∥F ≤
∥X∥F + ∥Y ∥F ≤ 2R⊥ . Decompose the integrand of (6) as
Φ ig0 adZ(s) w(s) − (X + Y ) = Φ(ig0 adZ(s) ) − I w(s) + e−ig0 s adY − I X.
√
2sg0 R⊥ , so
For the second term, the eigenvalues
y = sg√
0 (µr − µs ) of sg0 adY obey |y| ≤
√
2 . For the first term, by Theorem 3.2(2)
∥(e−ig0 s adY − I)X∥F ≤ 2 sin(sg0 R⊥ / 2)R⊥ ≤ 2 s g0 R⊥
of [6] applied to (sX, sY ), ∥Φ(ig0 adZ(s) ) − I∥op ≤ ψ(θZ (sg0 R⊥ )). Now observe two elementary
monotonicities:


q

• For t ∈ (0, 2 arcsin(1/2)), θZ′ (t) = 2 cos(t/2)/ 1 − 4 sin2 (t/2) and
θZ′′ (t) =

3 sin(t/2)

3/2 > 0,

1 − 4 sin2 (t/2)

so θZ is strictly convex with θZ (0) = 0, giving θZ (st) ≤ sθZ (t) for all s ∈ [0, 1].
22n |B2n | 2n
x has strictly positive Taylor coefficients, so (1 −
p (2n)!
x cot x)/x and hence ψ(x)/x = 1 + ((1 − x cot x)/x)2 are strictly increasing. Thus ψ(sx) ≤

• On (0, π), 1 − x cot x =

P∞

n=1

sψ(x) for all s ∈ [0, 1].

Combining both yields ψ(θZ (sg0 R⊥ )) ≤ s ψ(θZ (g0 R⊥ )). Integrating over s ∈ [0, 1] (with
1
2 ) gives
∥Z(X, Y ) − (X + Y )∥F ≤

Z 1h
0

2R⊥ s ψ θZ (g0 R⊥ ) +


√

R1

0 s ds =

i

2
2 s g0 R⊥
ds

h
 g0 R⊥ i
1
= R⊥ ψ θZ (g0 R⊥ ) + √
= η0 (g0 , R⊥ ).
2
2
8
1
nl
Because Qlin
p=1 (Z(Xp , Yp ) − (Xp + Yp )), and summing over 8
X,r (a⊥ ) = 0, we have QX,r (a⊥ ) = 4
pairs yields (7).
lin ∗
(2) Define the contraction map T (v) := v − Qnl
X,r (a⊥ + (QX,r ) v) on B F (0, ρv ). For every
v ∈ B F (0, ρv ), each fine link of LX,r obeys ∥a⊥,e + 41 v∥F ≤ R⊥ + 14 ρv = Rsl . By Theorem 3.2(2)
of [6], the differential satisfies

P

lin ∗
lin ∗
∥DT (v)∥op = IdG − DQnl
X,r a⊥ + (QX,r ) v (QX,r ) op = ∥EQ,X,r ∥op ≤ εQ (g0 Rsl ) < 1.


Thus T is an εQ (g0 Rsl )-contraction on B F (0, ρv ), and for any v ∈ B F (0, ρv ),
∥T (v)∥F ≤ ∥T (0)∥F + εQ (g0 Rsl )∥v∥F ≤ η0 (g0 , R⊥ ) + εQ (g0 Rsl )ρv ≤ ρv
by (8). Banach’s fixed-point theorem yields a unique fixed point vX,r = ϕX,r (a⊥,LX,r ) ∈ B F (0, ρv );
∞ regularity by the classical implicit-function theorem.
invertibility of Dv Qnl
X,r = I + EQ,X,r gives C
Since the sets LX,r are pairwise disjoint, ϕX,r decouples across all (X, r) and (9) follows immediately.
Table 1 certifies (8) uniformly for all N ≥ 2 and both Z4 and D̃4 across g0 R⊥ ∈ [0.001, 0.100].
4


Table 1: Certified quantitative nonlinear b = 2 hard-blocking slice bounds (Theorem 2.1), uniform
for all N ≥ 2 and both Z4 and D̃4 , computed with 35-digit outward-rounded mpmath.iv with exact
rational interval back-verification. Columns report normalized BCH residual η0 /R⊥ , relative perlink slice shift δsl /R⊥ = ρv /(4R⊥ ), Banach contraction constant L = εQ (g0 Rsl ) < 1, and relative
enlarged radius Rsl /R⊥ = 1 + δsl /R⊥ (all rounded up).

3

Dimensionless regime g0 R⊥

η0 /R⊥ (≤)

δsl /R⊥ (≤)

L = εQ (g0 Rsl ) (≤)

Rsl /R⊥ (≤)

g0 R⊥ = 0.001
g0 R⊥ = 0.005
g0 R⊥ = 0.010
g0 R⊥ = 0.020
g0 R⊥ = 0.040
g0 R⊥ = 0.060
g0 R⊥ = 0.080
g0 R⊥ = 0.100

0.005415
0.027072
0.054144
0.108296
0.216658
0.325154
0.433852
0.542820

0.001359
0.006887
0.014022
0.029121
0.063371
0.105102
0.158809
0.235159

0.003419
0.017189
0.034622
0.070279
0.145272
0.226569
0.317024
0.422921

1.001359
1.006887
1.014022
1.029121
1.063371
1.105102
1.158809
1.235159

Weyl-Isometric Blocking Cells and Full Shifted-Slice KP Convergence

We first prove an unconditional curved-background gauge spectral floor directly on the exact linkblocking kernel ker Qlin
L of D̃4 via W (D4 )-isometric 59-edge blocking cells, and then propagate
the exact nonlinear slice point asl (a⊥ ) = a⊥ + δa(a⊥ ) (δa = (Qlin )∗ ϕ(a⊥ )) into every single-step
interaction and measure factor.

3.1

Weyl-Isometric 59-Edge Blocking Cells on D̃4

On Z4 , each 8-pair blocking set LX,r has link-base vertices equal to the 16-site hypercube 2X +
4
{0, 1}4 for all 4 directions r = eµ ∈ ΦZ+ . Ordering coordinate µ last in the lexicographic hypercube
spanning tree Tµ′ places all 8 blocking matching edges (xp , xp + eµ ) inside Tµ′ (by S4 permutation
symmetry, with the identical Perron–Frobenius bound PF(cube) ≤ 4.982204 verified in certify_
lin
′
ym238.py), so ker Qlin
L = ker Qcube enforces exact zero sum of the 16 Tµ -tree-transported link
4
variables and directly inherits the curved floor of [8]. On D̃4 , however, for a fixed root r ∈ ΦD̃
+
lin
lin
some base sites of L0,r lie outside Vor16 so that ker QL ̸= ker QVor16 . The next lemma resolves
both the subspace mismatch and curved matching-tree alignment unconditionally on D̃4 .

Lemma 3.1 (Weyl-Isometric 59-Edge Cells, Matching-Compatible Tree T0′ , and Unconditional
D̃4
Curved Floor on ker Qlin
L for D̃4 ). Let r0 := (0, 1, −1, 0) ∈ Φ+ , and let S0 ⊂ D4 be the 16-vertex
set formed by the 8 pairs {xp , xp + r0 } representing the 8 coset pairs of D4 /2D4 under translation
by r0 (selecting xp ∈ Vor16 with xp + r0 ∈ Vor16 whenever available, with x1 = (0, 0, 0, 0)). For
4
each r ∈ ΦD̃
24 × 8, with 8 Weyl elements mapping r0 7→ r,
+ , pick gr ∈ W (D4 ) (|W (D4 )| = 192 =
P
selecting the one minimizing |gr (S0 ) \ Vor16 | and x∈S0 ∥gr (x)∥22 ), set Sr := gr (S0 ), and define the
8-pair blocking set LX,r := {(2X + x, 2X + x + r) : x ∈ Sr } for every coarse block X ∈ B. Then:
1. Global D4 -isometric tiling: Each Sr is a complete set of 16 coset representatives of D4 /2D4
(so {LX,r }
D̃4 partitions E(D̃4 ) globally into disjoint 16-link 8-pair blocking sets), and
X∈B,r∈Φ+

every Sr is D4 -isometric to S0 with exactly 59 internal nearest-neighbor edges.
2. Matching-compatible depth-2 spanning tree T0′ and exact cycle-fill bound: All 7 nonorigin base vertices x2 , . . . , x8 of S0 are D4 -roots adjacent to x1 = (0, 0, 0, 0). Consequently,
the 7 star edges (0, xp ) (p = 2, . . . , 8) together with all 8 blocking matching edges (xp , xp + r0 )
(p = 1, . . . , 8) form a depth-2 spanning tree T0′ ⊂ S0 (7 + 8 = 15 tree edges) containing every
blocking matching edge. All 59 − 15 = 44 non-tree edges of S0 \ T0′ close fundamental cycles
with exact explicit D4 -triangle fill multiplicities: 16 3-cycles (fill 1), 13 chorded 4-cycles (fill
5


2), 3 apexed 4-cycles (fill 4), and 12 doubly-chorded 5-cycles (fill 3). Certified via 35-digit
16 × 16 interval Cholesky (certify_ym238.py) and independently verified in test_5,
PF(S0′ ) ≤ 15.658394.

λ0 (S0 ) ≥ 0.832109,

(10)

3. Exact curved tree-transport alignment and unconditional gauge floor on ker Qlin
L :
Setting Tr′ := gr (T0′ ) on every cell 2X + Sr and transporting each pair p ∈ {1, . . . , 8} to the
root 2X along the unique Tr′ -path γp : 2X → 2X + xp makes Xp = AdU (γp ) a(2X+xp ,2X+xp +r)
and Yp = AdU (γp )U(2X+xp ,2X+xp +r) a(2X+xp +r,2X+xp +2r) coincide identically with the 16 Tr′ -treetransported link variables ã(2X+x,2X+x+r) (x ∈ Sr ), so Qlin
X,r (a) = 0 enforces exact algebraic
2
zero sum on every curved background U with zero O(θmax ) leakage. Hence the directional
4
Neumann scalar floor on every cell 2X + Sr (r ∈ ΦD̃
+ ) obeys
4 ,L
λD̃
(θmax ) := λ0 (S0 ) −
sc

2 PF(S0′ )
√
sin θmax ,
3 2

(11)

4 ,L (θ
and substituting λD̃
max ) into the Bochner–Weitzenböck decomposition of Theorem 3.2
sc
of [8] yields directly on ker Qlin
L the unconditional curved gauge floors
4 ,L
λD̃
∞ (0.002) ≥ 0.668237,

D̃4 ,L
λ∞
(0.006) ≥ 0.386291.

(12)

4
Meanwhile, the scalar Faddeev–Popov ghost operator −∆D̃
sc,U acts on zero-sum scalar gauge
modes on Vor16 , retaining λ0 (Vor16 ) ≥ 0.874467 and PF(Vor16 ) ≤ 11.350331 from [8].

Proof. Because W (D4 ) acts linearly on D4 preserving both the sublattice 2D4 and the root system ΦD̃4 , the 16 cosets of D4 /2D4 , the 59 internal D4 -edges of S0 , and the matching-compatible
spanning tree T0′ are preserved identically by every gr ∈ W (D4 ), proving (1). Direct inspection of
S0 confirms that all 7 non-origin base sites x2 , . . . , x8 lie in ΦD̃4 , so T0′ spans S0 at depth 2 while
containing all 8 matching edges (xp , xp + r0 ); enumerating all 44 fundamental cycles in S0 \ T0′
yields exact triangle-fill counts 16 × 1, 13 × 2, 3 × 4, and 12 × 3, and 35-digit interval Cholesky
1
′
factorization of 3√
L + 10
16 J16 −λ0 I16 ≻ 0 and PF I16 −WS0 ≻ 0 certifies (10), proving (2). For (3),
2 S0
′
because (xp , xp + r) ∈ Tr for every p = 1, . . . , 8, the concatenated path γp · (2X + xp , 2X + xp + r) is
1P
identically the unique Tr′ -path from 2X to 2X + xp + r, so Qlin
x∈Sr ã(2X+x,2X+x+r) = 0
X,r (a) = 4
holds identically in Tr′ -tree gauge on arbitrary curved U . Decomposing the covariant link Laplacian
4
for each r ∈ ΦD̃
+ across {2X + Sr }X∈B , dropping PSD inter-cell edges, and applying the treegauge holonomy bound of [8] verbatim to (Sr , Tr′ ) ∼
= (S0 , T0′ ) yields (11) and certifies (12) via the
exact Bochner–Weitzenböck formula (c = 0.98, ε = 0.06 at θmax = 0.002; c = 0.95, ε = 0.19 at
θmax = 0.006).

3.2

Exact Slice-Complete Link Support and Quadratic Action Shift

By Lemma 3.1(1) (and hypercube blocking on Z4 ), every fine link e ∈ E(Λ) belongs to a unique
coarse-link blocking set LY (e),r(e) . Assigning each fine link e to the coarse block Y (e) defines Qblock ownership (which coincides with left-endpoint ownership on Z4 and preserves exact global
Q
Λ (X) := SdΛ L
factorization X JHaar,X with JHaar,X supported on EQ
r=1 X,r ). For each block X, let
Λ
Λ
Λ
Λ
4
Ebase (X) := EW (X) ∪ EFP (X) ∪ EQ (X) (192 links on Z ; 590 links on D̃4 under the W (D4 ) cells
Sr ) and define the slice-complete link support
EslΛ (X) :=

[

LY (e),r(e) ,

χsl
R⊥ ,X (a⊥ ) :=

Λ (X)
e∈Ebase

Y

1{∥a⊥,e ∥F ≤R⊥ } .

(13)

Λ (X)
e∈Esl

Λ
Whenever χsl
R⊥ ,X (a⊥ ) = 1, Theorem 2.1(2) ensures deterministically that every e ∈ Ebase (X) obeys
∥δae ∥F ≤ δsl and ∥asl,e ∥F ≤ Rsl . Direct enumeration under Q-block ownership (certify_ym238.py

6


and test_5) yields exact counts:
4

Z4 : |EslZ | = 320,
D̃4 : |EslD̃4 | = 2416,

4

4

Z
= 31,
q1,sl

Z
|N0,sl
| = 9,

4

(14)

D̃4
D̃4
,
= 1357 > 169 = Dgh,1
Dcov,1,sl

D̃4
= 122,
q1,sl

D̃4
| = 25,
|N0,sl

4

Z
Z
Dcov,1,sl
= 251 > 41 = Dgh,1
,

(15)

Λ (0) ⊂ GΛ
with strict inclusion Nsc,2
cov,1,sl (0) on both lattices (notice that the W (D4 )-isometric cells
D̃4
D̃4
simultaneously tighten q1,sl
and Dcov,1,sl
).
′ (U ) =
Around a constrained Bałaban background U satisfying the Euler–Lagrange equation SW
lin
∗
(Q ) λLag (U ) with per-coarse-link multiplier bound ∥λLag,X,r (U )∥F ≤ µLag (µLag = 0 for any
′ (U ) = 0), expanding S Λ (eig0 asl U ) + γΛ ∥G a ∥2
unconstrained classical Yang–Mills solution SW
U sl coord
W
2
yields two strictly block-local slice-shift perturbations: the first-order normal variation

X
1 ′
1
⟨SW (U ), asl ⟩coord = ⟨λLag (U ), Qlin a⊥ ⟩coord +
VLag,X (a⊥ ),
g0
g0
X∈B
|

{z

}

=0
d

Λ
1 X
⟨λLag,X,r (U ), ϕX,r (a⊥ )⟩coord ,
VLag,X (a⊥ ) :=
g0 r=1

1
Λa ⟩
Λ
and the quadratic action shift 12 ⟨asl , HU
sl coord − 2 ⟨a⊥ , HU a⊥ ⟩coord =

Vsl,X (a⊥ ) :=

2Qp (U ; δa, a⊥ ) + Qp (U ; δa) +

X 

P

(16)

X∈B Vsl,X (a⊥ ), where

2Gx (U ; δa, a⊥ ) + Gx (U ; δa) ,

X


(17)

x∈X

p∈P(X)
Λ

with Qp (U ; b) = cnorm
2 Re Tr(Up (
Gx (U ; b) = γΛ ∥(GU b)x ∥2F .

P
2
4
j b̃j + 2
j<k b̃j b̃k )) (m = 4 on Z , m = 3 on D̃4 ) and site-local

P

Theorem 3.2 (Full Shifted-Slice Coupled J = 1 Kotecký–Preiss Convergence). Let Λ ∈ {Z4 , D̃4 },
′ (U ) = (Qlin )∗ λ
N ≥ 2, and let U be a curved background obeying SW
Lag (U ) with multiplier bound
Λ
Λ
∥λLag,X,r (U )∥F ≤ µLag , gauge floor λ∞ > 0, and scalar contraction ρ̃sc ∈ (0, 1).
1. Exact quadratic and normal-variation slice-shift bounds: Whenever χsl
R⊥ ,X (a⊥ ) = 1
and (8) holds, both Vsl,X (a⊥ ) and VLag,X (a⊥ ) depend strictly on a⊥ |E Λ (X) and obey
sl

Vsl,X (a⊥ ) ≤ CslΛ 2δsl R⊥ + δsl2 ,


4

CslZ = 2560,

and
VLag,X (a⊥ ) ≤ 8dΛ µLag

√
CslD̃4 = 8448 2,

(18)

δsl
.
g0

(19)

2
2. Complete shifted-slice KP convergence: Let R⊥ > 0 satisfy u := 2λΛ
∞ R⊥ /dG > 1, and
Λ β ≤ 1, and
let g0 > 0 satisfy (8) with Rsl = R⊥ + δsl , β1 := β1 (g0 Rsl ), tcov := 64Dgh,1
1
1
Λ
2
Λ
15dG Dgh,1 β1 /(1 − Dgh,1 β1 ) ≤ 2 . Define
sl
3
wloc
:= MVΛ g0 Rsl
+ CslΛ 2δsl R⊥ + δsl2 + 8dΛ µLag


1
+ dΛ dG ln
1 − εQ (g0 Rsl )
sl
ζloc
:=

sl
wloc

e

−1 +


!

δsl
ub
+ HHaar
(g0 Rsl )
g0

1
+ 15dG ln
,
1 − β1


d

G
|EslΛ | e− 2 (u−1−ln u)

Λ
1/q1,sl


(20)
15dG

,

4032D Λ
sl
gh,1
ζtot
:= e

sl
ζloc
+ tcov .


(21)

Then the complete shifted-slice polymer partition function
"
sl
ZJ=1
(Nblk ) := ECloc,1 (U )

Y

sl (a )
−WX
⊥
χsl
R⊥ ,X (a⊥ ) e

X∈B

7


#

det I + B1 (asl (a⊥ ))


(22)


where
WXsl := VW,X (asl ) + Vsl,X (a⊥ ) + VLag,X (a⊥ ) − ln JHaar,X (asl ) − ln JQ,X (asl ),
1
sl
sl )|V |
ub
[7, 6], satisfies |Zcomp
(V )| ≤ (ζtot
with | ln JHaar,X | ≤ HHaar
and | ln JQ,X | ≤ dΛ dG ln 1−ε
Q
for every connected polymer V ⊂ B. Whenever
Λ
sl
e Dcov,1,sl
ζtot
Λ
sl
1 − 4e (Dcov,1,sl
− 1) ζtot

≤ 1,

(23)

the shifted-slice cluster expansion converges absolutely and uniformly as the block volume
Nblk → ∞ with exponential decay of truncated correlations at rate a = 1.
Proof. (1) By Frobenius Cauchy–Schwarz and unitarity of Up , for any plaquette p of length m,
Λ

2
cΛ
norm m
max ∥bj ∥F max ∥ck ∥F . Summing over the
2
Λ
m2
(2δsl R⊥ + δsl2 ), giving 96 · 2·16
|P(X)| canonical plaquettes owned by X contributes |P(X)| cnorm
2
2 =
√
√
3 2·9
4
1536 on Z and 512 · 2 = 6912 2 on D̃4 . For the site-local gauge-fixing term Gx (U ; b) =
γΛ ∥(GU b)x ∥2F , at each of the 16 sites x ∈ X, ∥(GU b)x ∥F ≤ zΛ max ∥be ∥F (zZ4 = 8, zD̃4 = 24).
P
Hence x∈X |2Gx (δa, a⊥ ) + Gx (δa)| ≤ 16γΛ zΛ2 (2δsl R⊥ + δsl2 ), contributing 16 · 1 · 64 = 1024 on
√
4
1
· 576 = 1536 2 on D̃4 . Adding both gives CslZ = 1536 + 1024 = 2560 and
Z4 and 16 · 3√
2
√
√
√
CslD̃4 = 6912 2+1536 2 = 8448 2, proving (18). For the normal variation (16), since ⟨u, v⟩coord =

|Qp (U ; b, c)| ≤ cnorm
2 (

j=1 ∥bj ∥F )(

Pm

k=1 ∥ck ∥F ) ≤

Pm

2⟨u, v⟩F and ∥ϕX,r (a⊥ )∥F ≤ ρv = 4δsl , Cauchy–Schwarz over r = 1, . . . , dΛ yields |VLag,X (a⊥ )| ≤
1 PdΛ
r=1 2µLag (4δsl ) = 8dΛ µLag (δsl /g0 ), proving (19).
g0
(2) By Theorem 2.1(2) and (13), χsl
R⊥ ,X (a⊥ ) = 1 guarantees ∥asl,e ∥F ≤ Rsl on every link
Λ (X) ⊂ E Λ (X) under Q-block
entering VW,X (asl ), ln JHaar,X (asl ) (summed over the 16dΛ links EQ
base
sl
ownership), ln JQ,X (asl ), and Ugh (S; asl ), while WX and Ugh ({X}; asl ) depend strictly on a⊥ |E Λ (X) .
sl

Λ β ≤ 1 automatically entails D Λ β ≤ 1/64 < 1, and 2 sin(g R /2) <
Note that tcov = 64Dgh,1
1
0 sl
gh,1 1
√
Λ (0) ⊂ GΛ
1 entails g0 Rsl < π/3 < 2π (guaranteeing Haar regularity). Because Nsc,2
cov,1,sl (0),
Λ
Λ
∗
HU = ∆W,U + γΛ GU GU has strictly site-local gauge-fixing supports, and Lemma 3.1 certifies
4 ,L > 0 directly on ker Qlin , the proof of Theorem 4.2 of [6] applies verbatim with R 7→ R
λD̃
sl in
∞
L
Λ
Λ
Λ
Λ
the interaction bounds, R⊥ in the Gaussian Chernoff exponent u, |Etot | 7→ |Esl |, q1 7→ q1,sl , and
Λ
Λ
Dcov,1
7→ Dcov,1,sl
.

Remark 3.3 (Constrained minimizers with µLag > 0). Table 2 certifies Theorem 3.2 in the classical′ (U ) = 0, covering flat, constant-curvature Abelian, and classical
background regime µLag = 0 (SW
Yang–Mills backgrounds). For a general constrained Bałaban minimizer with µLag = O(θmax ) > 0,
2 ) represents the second fundamental form of the
the normal variation VLag,X (a⊥ ) = O(µLag R⊥
curved slice {Qnl
Λ = 0}; in (20) it remains small either under Bałaban’s small-field background
Λ (shifting the
scaling µLag = O(g0 ) or once its quadratic Hessian D2 ϕ(0) is absorbed into HU
spectral floor by O(µLag )).
sl (µ
Table 2 reports the 35-digit certified full shifted-slice KP coupling thresholds gKP
Lag = 0)
4
across all 8 curved-background regimes on Z and D̃4 for SU(2), SU(3), and SU(4).

4

Exact Infinite-Range (J → ∞) Radon–Nikodym Free-Energy
Control

We now compare the J-truncated WN-FRD partition function ZJ (Nblk ) := ECloc,J (U ) [I(a⊥ )] with
the exact infinite-range covariance partition function Z∞ (Nblk ) := EC∞ (U ) [I(a⊥ )] on any finite
periodic volume of Nblk blocks, and establish the exact PSD multi-shell decomposition of C∞ (U ) =
Λ )−1 at m2 = 0.
(HU
8


Table 2: Certified full shifted-slice coupled J = 1 Kotecký–Preiss thresholds (Theorem 3.2 at
µLag = 0), evaluating all five single-step components (VW , Vsl , ln JHaar , ln JQ , and all-order off4
block ghost loops) at the exact nonlinear slice point asl = a⊥ + (Qlin )∗ ϕ(a⊥ ) on EslΛ (CslZ = 2560,
√
∗ (rounded up), perCslD̃4 = 8448 2), computed with 35-digit outward-rounded mpmath.iv. Here R⊥
ub (rounded up at g sl ), and g sl (rounded down) satisfy (23)
link shift δsl and quadratic shift Vsl,X
KP
KP
strictly.
Full shifted-slice regime (µLag = 0)

∗
R⊥
(≤)

sl
δsl (gKP
) (≤)

ub
sl
Vsl,X
(gKP
) (≤)

sl
gKP
(≥)

Z4 , θmax ≤ 0.02, SU(2)
Z4 , θmax ≤ 0.02, SU(3)
Z4 , θmax ≤ 0.02, SU(4)
Z4 , θmax ≤ 0.04, SU(3)
Z4 , θmax ≤ 0.06, SU(3)

14.6295
14.9111
15.2422
18.6664
27.4732

2.430 × 10−9
2.321 × 10−9
2.242 × 10−9
1.855 × 10−9
1.262 × 10−9

1.820 × 10−4
1.772 × 10−4
1.750 × 10−4
1.773 × 10−4
1.774 × 10−4

8.386 × 10−12
7.710 × 10−12
7.128 × 10−12
3.932 × 10−12
1.234 × 10−12

D̃4 , θmax ≤ 0.002, SU(2)
D̃4 , θmax ≤ 0.002, SU(3)
D̃4 , θmax ≤ 0.006, SU(3)

45.5579
45.8149
60.2580

3.079 × 10−11
2.980 × 10−11
2.266 × 10−11

3.352 × 10−5
3.263 × 10−5
3.263 × 10−5

1.095 × 10−14
1.048 × 10−14
4.610 × 10−15

Theorem 4.1 (Exact Uniform-in-Volume J → ∞ Radon–Nikodym Free-Energy Sandwich and
Λ satisfies (3) on ker Qlin
Multi-Shell Decomposition). Let Λ ∈ {Z4 , D̃4 }, N ≥ 2, and suppose HU
Λ
with contraction ratio ρ̃Λ = 1 − λΛ
∞ /Λub ∈ (0, 1).
1. Exact spectral cancellation and Radon–Nikodym density: For every J ≥ 1, the inΛ K̃ 2J (I − K̃ 2J )−1 is positive
verse covariance difference ∆HJ := Cloc,J (U )−1 − C∞ (U )−1 = HU
semidefinite on ker Qlin and obeys the sharpened operator-norm bound
Λ 2J
0 ⪯ HU
K̃ I − K̃ 2J

−1

⪯ λΛ
∞

(ρ̃Λ )2J
I.
1 − (ρ̃Λ )2J

(24)

2. Exact uniform-in-volume free-energy sandwich: Let I(a⊥ ) ≥ 0 be any nonnegative
measurable functional (not µCloc,J (U ) -almost-everywhere zero) supported inside the small-field
ball RR⊥ = {a⊥ : ∥a⊥,e ∥F ≤ R⊥ ∀e}—in particular the strictly positive shifted-slice integrand
of (22). Then for every finite periodic volume Nblk ≥ 1 and every J ≥ 1,
−∆−
RN (J) ≤

1
Z∞ (Nblk )
ln
≤ ∆+
RN (J),
Nblk
ZJ (Nblk )

(25)

where
1 Λ
∆−
RN (J) := nhb dG ln
2


1
1 − (ρ̃Λ )2J


Λ
Λ 2
∆+
RN (J) := nown λ∞ R⊥

,

(ρ̃Λ )2J
.
1 − (ρ̃Λ )2J

(26)

In particular, limJ→∞ supNblk ≥1 N1blk | ln Z∞ (Nblk ) − ln ZJ (Nblk )| = 0 exponentially fast in J.
3. Exact PSD multi-shell finite-range decomposition of C∞ (U ): The exact full covariance decomposes into mutually commuting PSD finite-range shells
C∞ (U ) =

∞
X

Γs (U ),

Γs (U ) := K̃ s Cloc,1 (U ) K̃ s =

s=0
Λ

with ∥Γs (U )∥op ≤ 1+ρ̃
(ρ̃Λ )2s . Splitting a⊥ =
ΛΛ
ub

P∞

ϕs ∼ N (0, Γs (U )) with shell radii R
√s := R⊥ (1 −

s=0 ϕs

1
K̃ s (I + K̃)K̃ s ⪰ 0,
ΛΛ
ub

(27)

into independent Gaussian fields

ρ̃Λ )(ρ̃Λ )s/2 (

P∞

s=0 Rs = R⊥ ), the shell
2
2ΛΛ
ρ̃Λ )2 R⊥
Λ
−s
ub (1−
Chernoff ratios satisfy us :=
(ρ̃ ) , which grow exponentially in s (entering
(1+ρ̃Λ )dG
p
the Chernoff regime us > 1 for sufficiently large s once (ρ̃Λ )−s overcomes (1− ρ̃Λ )2 ), yielding

p

super-exponential tail decay across high shells s → ∞.
9


Table 3: Certified infinite-range (J → ∞) uniform-in-volume Radon–Nikodym free-energy sandwich
∗ of Table 2, computed with 35-digit outward(Theorem 4.1) evaluated at the shifted-slice radii R⊥
rounded mpmath.iv. Columns report gauge WN-FRD contraction ratio ρ̃Λ (rounded up), minimal
+
−3 per block uniformly for all N
integer JRN achieving max(∆−
blk ≥ 1, and certified
RN , ∆RN ) ≤ 10
−
+
lower/upper envelopes ∆RN (JRN ), ∆RN (JRN ) (rounded up).
∗
Curved-background regime (at R⊥
of Table 2)

ρ̃Λ (≤)

JRN

∆−
RN (JRN ) (≤)

∆+
RN (JRN ) (≤)

Z4 , θmax ≤ 0.02, SU(2)
Z4 , θmax ≤ 0.02, SU(3)
Z4 , θmax ≤ 0.02, SU(4)
Z4 , θmax ≤ 0.04, SU(3)
Z4 , θmax ≤ 0.06, SU(3)

0.911639
0.911639
0.911639
0.944989
0.975208

91
92
92
149
336

4.385 × 10−6
9.718 × 10−6
1.823 × 10−5
1.141 × 10−5
1.132 × 10−5

9.677 × 10−4
8.355 × 10−4
8.730 × 10−4
9.809 × 10−4
9.725 × 10−4

D̃4 , θmax ≤ 0.002, SU(2)
D̃4 , θmax ≤ 0.002, SU(3)
D̃4 , θmax ≤ 0.006, SU(3)

0.989272
0.989272
0.993810

900
900
1564

9.977 × 10−7
2.661 × 10−6
2.641 × 10−6

9.840 × 10−4
9.951 × 10−4
9.878 × 10−4

Λ = ΛΛ (I − K̃), every eigenvalue
Proof. (1) Since Cloc,J = C∞ (I − K̃ 2J ) and K̃ commutes with HU
ub
Λ
y ∈ [0, ρ̃ ] of K̃ maps to the eigenvalue

ΛΛ
(ρ̃Λ )2J
ΛΛ
y 2J
Λ
Λ
ub
ub
∈
0,
=
0,
Λ
(1
−
ρ̃
)
=
.
P
P
ub
2J
2J
−k
Λ −k
1 − y 2J
1 − (ρ̃Λ )2J
k=1 y
k=1 (ρ̃ )
"

ΛΛ
ub (1 − y)

#

"

#

Λ
Λ
Λ factor by
Using the exact identity ΛΛ
ub (1 − ρ̃ ) ≡ λ∞ establishes (24) (sharpening the naive Λub P
Λ
Λ
2
Λ
Λub /λ∞ ∼ 10–10 ; verified on live PSD matrices in test_6). Notice also that λ 7→ Λub / 2J
k=1 (1 −
Λ
−k
Λ
2J
Λ
2J
Λ
λ/Λub ) = λ(1 − λ/Λub ) /(1 − (1 − λ/Λub ) ) is strictly decreasing in λ ∈ (0, Λub ), so replacing
±
Λ
Λ
Λ
λΛ
∞ by any certified lower floor λlb ≤ λ∞ (and ρ̃ by ρ̃ub = 1 − λlb /Λub ) upper-bounds ∆RN (J) in
Λ
Table 3 (strictly whenever λlb < λ∞ ).
(2) On ker Qlin (dimension nΛ
hb dG Nblk ), the exact Gaussian Radon–Nikodym derivative is

dµC∞ (U )
1/2
1
(a⊥ ) = det I − K̃ 2J
exp + a⊥ , ∆HJ a⊥ coord .
lin
dµCloc,J (U )
2
ker Q


Λ

Since 0 ⪯ K̃ ⪯ ρ̃Λ I, we have (1 − (ρ̃Λ )2J )nhb dG Nblk /2 ≤ det(I − K̃ 2J )1/2 ≤ 1. Moreover, on RR⊥
P
2
every owned link has ∥a⊥,e ∥F ≤ R⊥ , so ∥a⊥ ∥2coord = 2 e ∥a⊥,e ∥2F ≤ 2nΛ
own Nblk R⊥ . Combining this
with (24) yields the pointwise two-sided bound
−

e−Nblk ∆RN (J) ≤

dµC∞ (U )
+
(a⊥ ) ≤ e+Nblk ∆RN (J)
dµCloc,J (U )

(∀a⊥ ∈ RR⊥ ).

Integrating against I(a⊥ ) dµCloc,J (U ) ≥ 0 and taking N1blk ln gives (25).
P
P∞
s
s
2s + K̃ 2s+1 ) = P∞ K̃ k =
(3) Summing the geometric series ∞
s=0 K̃ (I + K̃)K̃ =
s=0 (K̃
k=0
−1 yields (27). Since 0 ⪯ K̃ ⪯ ρ̃Λ I, each Γ (U ) is PSD
(I − K̃)−1 and multiplying by (ΛΛ
s
ub )
Λ
(ρ̃Λ )2s . Substituting Rs2 /∥Γs ∥op into the coordinate Chernoff exponent
with norm at most 1+ρ̃
ΛΛ
ub

2Rs2 /(dG ∥Γs ∥op ) ≥ us cancels (ρ̃Λ )s against (ρ̃Λ )2s to produce the exponentially growing factor
(ρ̃Λ )−s .
+
−3
Table 3 certifies the exact minimal truncation order JRN achieving max(∆−
RN , ∆RN ) ≤ 10
per block uniformly in Nblk across all 8 regimes, and Figure 1 summarizes both the nonlinear slice
contraction bounds (Table 1) and the exact J → ∞ Radon–Nikodym orders JRN (Table 3).

10


(a) Slice shift δsl /R⊥ and contraction L
Ratio
0.50

(b) Full-covariance order log10 JRN (Table 3)

log10 JRN
4.0

L = εQ (g0 Rsl ) ≤ 0.423

0.40

3.0

Z4 : JRN ∈ [91, 336]

D̃4 : JRN ∈ [900, 1564]

0.30
2.0
0.20
1.0

0.10

δsl /R⊥ ≤ 0.236

0.00
0.00

0.02

0.04

0.06

0.08

0.10

g0 R⊥

Regime

0.0
Z2

Z3

Z4 Z34 Z36 D2 D3 D36

Figure 1: Summary of certified nonlinear slice reparameterization and J → ∞ Radon–Nikodym
free-energy control. (a) Relative per-link slice shift δsl /R⊥ and Banach contraction constant L =
εQ (g0 Rsl ) from Table 1 across g0 R⊥ ∈ [0, 0.10] (all N ≥ 2). (b) Minimal WN-FRD truncation
+
−3 per block uniformly in N
orders log10 JRN from Table 3 guaranteeing max(∆−
blk ≥ 1
RN , ∆RN ) ≤ 10
across regimes Z2–D36 .

5

Verification Stack, Candid Scope, and Outlook

5.1

Reproducible Verification Stack

All 24 entries in Tables 1–3 are produced deterministically by the zero-float script src/certify_
ym238.py using 35-digit outward-rounded mpmath.iv with exact rational interval back-verification
of every formatted endpoint, serialized to artifacts/ym238_certified.json (24 rows, runtime
14.3 s). Independent verification comprises:
• Zero-axiom Lean 4.36.0 combinatorial checks (lean/Core.lean): Five standalone
Nat theorems (ym238_slice_shift_quadratic_constants, ym238_slice_supports_
and_kp_denominators,
ym238_hard_blocked_dof_counts,
ym238_transverse_and_
cover_root_constants,
and ym238_sun_and_radon_nikodym_dims) compile with
-DwarningAsError=true and zero axioms (#print axioms). These formalize only the
finite integer identities (Csl constants 2560, 8448, |Esl | = 320, 2416, Dcov,1,sl = 251, 1357,
59 − 15 = 44, 7 + 8 = 15, 16 + 13 + 3 + 12 = 44, 24 × 8 = 192, nhb = 60, 180, 4032, and KP
denominators), not Lie groups, Banach fixed points, Hilbert-space operators, or Gaussian
measures.
• Independent pytest suite (tests/test_ym238.py, 7/7 passing, single-threaded
BLAS OPENBLAS_NUM_THREADS=1): Includes an AST zero-float audit of certify_ym238.py;
schema and monotonicity checks across all 24 certified rows; live SU(3) verification of
the BCH integral remainder bound (7) and Banach contraction fixed-point solver for
lin ∗
Qnl
X,r (a⊥ + (Q ) v) = 0 across g0 R⊥ ∈ {0.01, 0.04, 0.10}; live curved SU(3) plaquette verification of the quadratic √
slice-shift bound (18) on both squares (Z4 , cnorm = 2) and canonical
triangles (D̃4 , cnorm = 3 2); complete independent re-enumeration of all 12 W (D4 )-isometric
59-edge cells Sr = gr (S0 ), the matching-compatible depth-2 spanning tree T0′ , all 44 cycle-fill
weights, λ0 (S0 ), PF(S0′ ), (|Esl |, |N0,sl |, q1,sl , Dcov,1,sl ), and Nsc,2 ⊂ Gcov,1,sl on both Z4 and
D̃4 ; live finite-dimensional matrix verification of the exact spectral cancellation (24) and
two-sided Radon–Nikodym log-density sandwich (25); and an independent log-space recomputation (avoiding IEEE float64 underflow and recomputing all curved floors directly from
cell constants with zero hardcoded floors) of all 16 rows of Tables 2–3.

5.2

Candid Scope and Outlook

Theorems 2.1–4.1 close both single-step analytic boundaries deferred in [6], subject to three clear
scope boundaries:
11


1. Free-energy density vs. infinite-range multi-point correlations: Theorem 4.1(2) controls the per-block free-energy density N1blk ln(Z∞ /ZJ ) uniformly in Nblk ≥ 1 as J → ∞,
whereas Theorem 3.2 proves polymer cluster convergence of truncated multi-point correlations at fixed J = 1. Extending polymer convergence of truncated correlations directly to
J = ∞ requires integrating the multi-shell decomposition (27) shell by shell.
2. Single b = 2 blocking step: All results address one blocking step in the small-field region
RR⊥ around a curved background U with curvature θmax . Tracking the renormalized effective
action, running coupling gk , and background field across arbitrarily many RG iterations
b = 2 → b = 4 → · · · (ultraviolet stability) remains a major constructive step.
3. Large-field regions and infrared mass gap: Large-field fluctuations outside RR⊥ are
controlled via Gaussian Chernoff tails inside the single-step cluster expansion; full large-field
stability across scales and non-perturbative infrared mass-gap generation in four-dimensional
SU(N ) Yang–Mills theory remain open Millennium Prize problems [12].

References
[1] Tadeusz Bałaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics, 98(1):17–51, 1985.
[2] Tadeusz Bałaban. Renormalization group approach to lattice gauge field theories. I. Generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109(2):249–301, 1987.
[3] Tadeusz Bałaban. Large field renormalization. I. The basic step of the R operation. Communications in Mathematical Physics, 122(2):175–202, 1989.
[4] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review
D, 26(10):2955–2960, 1982.
[5] Jonathan Dimock. The renormalization group according to Bałaban – I. Small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[6] Lluís Eriksson. All-order off-block Faddeev–Popov ghost-loop resummation, exact nonlinear
b = 2 Bałaban hard-blocking constraint Jacobians, and complete single-step Kotecký–Preiss
convergence on 4D Z4 and D̃4 . AIRR.SCIENCE Preprint ARR-2026-5S0KGFVZ8Y9KNSBW,
2026.
[7] Lluís Eriksson. Exact all-SU(N ) Haar exponential-coordinate Jacobian bounds, Gribov-free
curved-background Faddeev–Popov ghost positivity at m2 = 0, and full Wilson–Haar–ghost
coupled Kotecký–Preiss convergence on 4D Z4 and D̃4 . AIRR.SCIENCE Preprint ARR-20261FSA48XWQG8Z2TST, 2026.
[8] Lluís Eriksson. Exact gauge-invariant non-Abelian curved-background Bochner–Weitzenböck
dominance on 4D Z4 and D̃4 , explicit PSD white-noise finite-range decomposition of the hardblocking m2 = 0 Bałaban covariance, and coupled finite-range Kotecký–Preiss convergence.
AIRR.SCIENCE Preprint ARR-2026-4EB1CR1Q828SBTQ5, 2026.
[9] Ludvig D. Faddeev and Victor N. Popov. Feynman diagrams for the Yang–Mills field. Physics
Letters B, 25(1):29–30, 1967.
[10] Helmut Finner. A generalization of Hölder’s inequality and some probability inequalities.
Annals of Probability, 20(4):1893–1901, 1992.
[11] Vladimir N. Gribov. Quantization of non-Abelian gauge theories. Nuclear Physics B, 139(1–
2):1–19, 1978.
12


[12] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. In The Millennium Prize
Problems, pages 129–152. Clay Mathematics Institute and American Mathematical Society,
2006.
[13] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.

13
