# Exact Z_2-Symmetrized Parity-Tilt Compression and Wigner-Semicircle Neyman-Pearson Envelopes, All-Dimension S^d Kantorovich-Rubinstein-to-Poincare Dipole Ratios, and Sharp All-SU(N) K-Staple Quadratic Decimation Hessians

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0WQZ77CV718SSBZX/](https://airr.science/papers/ARR-2026-0WQZ77CV718SSBZX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0WQZ77CV718SSBZX/ARR-2026-0WQZ77CV718SSBZX-v1.pdf](https://airr.science/papers/ARR-2026-0WQZ77CV718SSBZX/ARR-2026-0WQZ77CV718SSBZX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0WQZ77CV718SSBZX` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Z2-parity symmetrization, Neyman-Pearson lemma, Wigner semicircle law, Kantorovich-Rubinstein distance, Wallis-Poincare bracket, Color-0 decimation, SU(N) Hessian ceiling, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.42/10 (3★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260wqz77cv718ssbzx.v1](https://n2t.net/ark:/77985/a1arr20260wqz77cv718ssbzx.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Z_2-Symmetrized Parity-Tilt Compression and Wigner-Semicircle Neyman-Pearson Envelopes, All-Dimension S^d Kantorovich-Rubinstein-to-Poincare Dipole Ratios, and Sharp All-SU(N) K-Staple Quadratic Decimation Hessians. AIRR.SCIENCE, ARR-2026-0WQZ77CV718SSBZX (v1). https://airr.science/papers/ARR-2026-0WQZ77CV718SSBZX/

```bibtex
@article{arr_2026_0wqz77cv718ssbzx,
  author  = {Lluis Eriksson},
  title   = {{Exact Z_2-Symmetrized Parity-Tilt Compression and Wigner-Semicircle Neyman-Pearson Envelopes, All-Dimension S^d Kantorovich-Rubinstein-to-Poincare Dipole Ratios, and Sharp All-SU(N) K-Staple Quadratic Decimation Hessians}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0WQZ77CV718SSBZX (v1)},
  url     = {https://airr.science/papers/ARR-2026-0WQZ77CV718SSBZX/},
}
```

## Abstract

We establish three self-contained analytical theorems for strong-coupling W_1-Dobrushin and Color-0 block-decimation analyses of \SU(N) lattice gauge theory (N \ge 2), certified by an \texttt{ast}-audited zero-float exact rational and 140-digit outward-rounded interval certifier (24 rows across Tables 1-3) and a standalone zero-axiom Lean 4.36.0 arithmetic certificate. First (Theorem \ref{thm:parity-np}), for any compact group G with a central involution \tau \in Z(G) and any bounded potential H = H_{\mathrm{even}} + H_{\mathrm{odd}}, we prove that expectations of every \tau-even nonnegative observable Q under \mu_H(dU) \propto e^{-H(U)}\,dU depend solely on the symmetrized effective oscillation M_{\mathrm{sym}}:= \osc(H_{\mathrm{even}}) + \log\cosh(\|H_{\mathrm{odd}}\|_\infty) \le \osc(H_{\mathrm{even}}) + \frac{1}{2}\|H_{\mathrm{odd}}\|_\infty^2, yielding quadratic rather than linear suppression of the odd channel (an 8.325\times exponent compression at \|H_{\mathrm{odd}}\|_\infty = \frac{1}{2}). Specializing to the Wigner semicircle law \rho(x) = \frac{2}{\pi}\sqrt{1-x^2} of a coordinate x = u_3 on \SU(2) \cong S^3, we solve the Neyman-Pearson worst-tilt problem in closed form: \mathcal{F}_{\mathrm{NP}}(M):= \sup_{\osc(\log w)\le M} \E_{w\rho}[x^2]/\E_\rho[x^2] = 4\cos^2\alpha_*(M) \in [1, 4) \textup{(}where \E_{w\rho} denotes expectation under the normalized density proportional to w(x)\rho(x)\textup{)}, strictly improving upon Holley-Stroock e^M for every M > 0 (e.g., \mathcal{F}_{\mathrm{NP}}(1) \approx 1.4513 vs.\ e \approx 2.7183) and remaining bounded by 4 as M \to \infty. Second (Theorem \ref{thm:sd-kr}), for every sphere S^d (d \ge 1), we compute the exact Kantorovich-Rubinstein W_1-to-Poincar\'e dipole ratio \mathcal{R}_d:= \sqrt{\frac{d+1}{d}}\frac{\Gamma((d+1)/2)^2}{\Gamma(d/2)\Gamma(d/2+1)} (specifically \mathcal{R}_3 = \frac{16\sqrt{3}}{9\pi} \approx 0.98014 on \SU(2) \cong S^3(\sqrt{2}), with dipole W_1 norm \frac{16\sqrt{2}}{9\pi}), prove the exact algebraic pairing identity \mathcal{R}_d\mathcal{R}_{d+1} = \sqrt{1 - (d+1)^{-2}} and an elementary infinite-product proof of strict monotonicity \mathcal{R}_d < \mathcal{R}_{d+1} < 1, and deduce the sharp two-sided Wallis-Poincar\'e bracket (1 - d^{-2})^{1/4} < \mathcal{R}_d < (1 - (d+1)^{-2})^{1/4} for all d \ge 2 (capturing the exact 1 - \frac{1}{4d^2} + O(d^{-3}) asymptotics). Third (Theorem \ref{thm:sun-quad}), for every N \ge 2, we prove the sharp 4-link Hilbert-Schmidt Hessian ceiling \Hess_4(\ReTr(U_1 U_2 U_3^\dagger U_4^\dagger)) \preceq 4 I_{4(N^2-1)} (attained with exact equality +4 for every even and odd N \ge 2) and the universal K-staple Color-0 quadratic decimation Hessian envelope \Hess_{2K}(\frac{1}{2}\|M\|_{\HS}^2) \preceq \min(4(K-1),\, 2K + 2\|M\|_{\mathrm{op}})\,I_{2K(N^2-1)} (\min(28, 16 + 2\|M\|_{\mathrm{op}}) on 4\mathrm{D} D_4 at K = 8, crossing over at \|M\|_{\mathrm{op}} = K - 2 = 6).

## Full Text

EXACT Z2-SYMMETRIZED PARITY-TILT VARIANCE COMPRESSION AND
WIGNER-SEMICIRCLE NEYMAN–PEARSON ENVELOPES ON S3, EXACT
ALL-DIMENSION Sd KANTOROVICH–RUBINSTEIN VS. POINCARÉ DIPOLE
RATIOS, AND SHARP ALL-SU(N) QUADRATIC COLOR-0 HESSIAN ENVELOPES
LLUIS ERIKSSON
Abstract. We establish three self-contained analytical theorems for strong-coupling W1-Dobrushin and
Color-0 block-decimation analyses of SU(N) lattice gauge theory (N ≥2), certified by an ast-audited zero-
float exact rational and 140-digit outward-rounded interval certifier (24 rows across Tables 1–3) and a stan-
dalone zero-axiom Lean 4.36.0 arithmetic certificate. First (Theorem 2.1), for any compact group G with a
central involution τ ∈Z(G) and any bounded potential H = Heven +Hodd, we prove that expectations of ev-
ery τ-even nonnegative observable Q under µH(dU) ∝e−H(U) dU depend solely on the symmetrized effective
oscillation Msym := osc(Heven) + log cosh(∥Hodd∥∞) ≤osc(Heven) + 1
2 ∥Hodd∥2
∞, yielding quadratic rather
than linear suppression of the odd channel (an 8.325× exponent compression at ∥Hodd∥∞= 1
2 ). Specializing
to the Wigner semicircle law ρ(x) = 2
π
√
1 −x2 of a coordinate x = u3 on SU(2) ∼
= S3, we solve the Neyman–
Pearson worst-tilt problem in closed form: FNP(M) := suposc(log w)≤M Ewρ[x2]/Eρ[x2] = 4 cos2 α∗(M) ∈
[1, 4) (where Ewρ denotes expectation under the normalized density proportional to w(x)ρ(x)), strictly im-
proving upon Holley–Stroock eM for every M > 0 (e.g., FNP(1) ≈1.4513 vs. e ≈2.7183) and remaining
bounded by 4 as M →∞.
Second (Theorem 3.1), for every sphere Sd (d ≥1), we compute the ex-
act Kantorovich–Rubinstein W1-to-Poincaré dipole ratio Rd :=
√
d+1
d
Γ((d+1)/2)2
Γ(d/2)Γ(d/2+1) (specifically R3 =
16
√
3
9π
≈0.98014 on SU(2) ∼
= S3(
√
2), with dipole W1 norm 16
√
2
9π ), prove the exact algebraic pairing identity
RdRd+1 =
√
1 −(d + 1)−2 and an elementary infinite-product proof of strict monotonicity Rd < Rd+1 < 1,
and deduce the sharp two-sided Wallis–Poincaré bracket (1−d−2)1/4 < Rd < (1−(d+1)−2)1/4 for all d ≥2
(capturing the exact 1 −
1
4d2 + O(d−3) asymptotics). Third (Theorem 4.1), for every N ≥2, we prove the
sharp 4-link Hilbert–Schmidt Hessian ceiling Hess4(Re Tr(U1U2U†
3U†
4)) ⪯4I4(N2−1) (attained with exact
equality +4 for every even and odd N ≥2) and the universal K-staple Color-0 quadratic decimation Hessian
envelope Hess2K( 1
2 ∥M∥2
HS) ⪯min(4(K −1), 2K + 2∥M∥op) I2K(N2−1) (min(28, 16 + 2∥M∥op) on 4D D4
at K = 8, crossing over at ∥M∥op = K −2 = 6).
1. Introduction
Quantitative W1-Wasserstein Dobrushin [2, 6] and zero-seed Color-0 block-decimation analyses of strong-
coupling SU(N) lattice Yang–Mills theory [7] on the four-dimensional lattice D4 [1] encounter three recurring
analytical bottlenecks in the bi-invariant Hilbert–Schmidt metric ∥X∥2
HS := Tr(X†X) on su(N):
(1) bounding tilted variances EµH[Q] of Z2-even observables without paying the crude exponential Holley–
Stroock factor eosc(H) [4];
(2) quantifying the exact gap between Kantorovich–Rubinstein W1 transport norms and L2 Poincaré bounds
for first spherical harmonics on S3 ∼= SU(2) and general spheres Sd [6]; and
(3) controlling the 2K-link Hilbert–Schmidt Hessian of the fundamental quadratic decimation potential
1
2∥M∥2
HS (M = PK
α=1 Sα) across all ranks N ≥2 without losing the balanced critical-point factor 2K
at M = 0.
Sections 2–4 establish sharp, closed-form theorems resolving all three bottlenecks, and Section 5 documents
the scope and zero-float/Lean 4 verification of all 24 certified rows in Tables 1–3.
2020 Mathematics Subject Classification. 81T25, 22E46, 49Q22, 33B15, 60E15.
Key words and phrases. Lattice Yang–Mills theory, D4 lattice, Z2-parity symmetrization, Neyman–Pearson lemma, Wigner
semicircle law, Kantorovich–Rubinstein distance, Wallis–Poincaré bracket, Color-0 decimation.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-0WQZ77CV718SSBZX v1  [Mathematical physics]  2 Dec 2026


2
LLUIS ERIKSSON
2. Z2-Symmetrized Parity-Tilt Compression and Wigner-Semicircle Neyman–Pearson
Envelopes
Let G be a compact topological group equipped with normalized Haar measure dU and a central involution
τ ∈Z(G) (τ 2 = e, τ̸ = e; e.g., τ = −IN in SU(N) for even N). Every bounded measurable potential
H : G →R decomposes uniquely as H = Heven + Hodd, where Heven(U) :=
1
2(H(U) + H(τU)) and
Hodd(U) :=
1
2(H(U) −H(τU)) satisfy Heven(τU) = Heven(U) and Hodd(τU) = −Hodd(U). Denote the
tilted Gibbs probability measure by µH(dU) := Z−1
H e−H(U) dU, and write ∥f∥∞:= supG |f| for the uniform
supremum norm and osc(f) := supG f −infG f for the pointwise oscillation.
On S3 ∼= SU(2), any unit coordinate x = u3 ∈[−1, 1] has exact Haar marginal equal to the Wigner
semicircle density ρ(x) := 2
π
√
1 −x2 on [−1, 1], with Eρ[x2] = 1
4. For any M ≥0, degree-0 homogeneity in w
reduces the constraint osc(log w) ≤M to positive measurable weights w : [−1, 1] →[e−M, 1], defining the
worst-tilt second-moment amplification factor:
FNP(M) :=
sup
e−M≤w≤1
R 1
−1 x2w(x)ρ(x) dx
1
4
R 1
−1 w(x)ρ(x) dx
.
(1)
For α ∈[0, π
2 ], define the symmetric polar cap mass and second moment
D(α) :=
Z
|x|≥cos α
ρ(x) dx = 2
π

α −1
2 sin 2α

,
N(α) :=
Z
|x|≥cos α
x2ρ(x) dx = 1
2π

α −1
4 sin 4α

.
(2)
Theorem 2.1 (Z2-Symmetrized Tilt Compression and Exact Wigner-Semicircle NP Envelope).
(a) Exact Z2-parity symmetrization and quadratic odd-channel compression. For every bounded measurable
potential H = Heven + Hodd on G and every nonnegative τ-even observable Q ∈L1(G) (Q(τU) =
Q(U) ≥0),
EµH[Q] =
R
G Q(U) e−Heven(U) cosh
Hodd(U)

dU
R
G e−Heven(U) cosh
Hodd(U)

dU
.
(3)
Consequently, EµH[Q] = Eµ ˜
H[Q] for the τ-even effective potential ˜H := Heven −log cosh(Hodd), whose
oscillation satisfies
osc( ˜H) ≤Msym := osc(Heven) + log cosh
∥Hodd∥∞

≤osc(Heven) + 1
2∥Hodd∥2
∞,
(4)
replacing the linear odd-channel bound osc(Hodd) ≤2∥Hodd∥∞by the quadratic bound 1
2∥Hodd∥2
∞(for
example, at ∥Hodd∥∞= 1
2 with Heven = 0, log cosh( 1
2) ∈[0.120114506958, 0.120114506959] vs. linear 1,
an 8.325× exponent compression).
(b) Exact closed-form Wigner-semicircle Neyman–Pearson envelope. For every M > 0, the equation
(1 −e−M)
N(α) −cos2(α) D(α)

= e−M
cos2 α −1
4

(5)
admits a unique root α∗(M) ∈(0, π
3 ), and the exact worst-tilt amplification factor (1) is given by
FNP(M) = 4 cos2α∗(M)

∈(1, 4),
(6)
attained by w∗(x) = 1|x|≥cos α∗(M) + e−M1|x|<cos α∗(M). Moreover, FNP(0) = 1, FNP(M) < min(4, eM)
strictly for every M > 0, and limM→∞FNP(M) = 4. In particular, on SU(2) ∼= S3, every potential
H = Heven + Hodd obeys EµH[u2
3] ≤1
4FNP(Msym).
Proof. Part (a).
By left-invariance of Haar measure under the involution U 7→τU and the identities
Q(τU) = Q(U), Heven(τU) = Heven(U), Hodd(τU) = −Hodd(U), averaging numerator and denominator
over U and τU replaces e−H(U) by 1
2(e−H(U) + e−H(τU)) = e−Heven(U) cosh(Hodd(U)), proving (3). Since
0 ≤log cosh(y) ≤log cosh(∥Hodd∥∞) for all |y| ≤∥Hodd∥∞, the triangle inequality for osc yields the first
inequality in (4).
The second follows from
d
dy( 1
2y2 −log cosh y) = y −tanh y ≥0 for all y ≥0 (since
d
dy(y −tanh y) = tanh2 y ≥0).
Part (b).
For any admissible weight w : [−1, 1] →[e−M, 1] and any level λ ∈( 1
4, 1), the inequality
R 1
−1 x2wρ dx/
R 1
−1 wρ dx ≤λ is equivalent to
R 1
−1(x2−λ)w(x)ρ(x) dx ≤0. By the Neyman–Pearson lemma [5],
the linear functional w 7→
R 1
−1(x2 −λ)wρ dx over e−M ≤w ≤1 is uniquely maximized (up to null sets) by


Z2-PARITY TILT COMPRESSION, Sd KR–POINCARÉ RATIOS, AND SU(N) QUADRATIC HESSIANS
3
the threshold weight wα(x) := 1|x|≥cos α + e−M1|x|<cos α with cos2 α = λ (α ∈(0, π
3 ) since cos( π
3 ) =
1
2).
Substituting x = cos θ (θ ∈[0, π], ρ(cos θ) sin θ dθ =
2
π sin2 θ dθ) gives D(α) =
4
π
R α
0 sin2 θ dθ and N(α) =
4
π
R α
0 cos2 θ sin2 θ dθ, evaluating directly to (2). Writing
RM(α) := (1 −e−M)N(α) + 1
4e−M
(1 −e−M)D(α) + e−M ,
define gM(α) := (1 −e−M)(N(α) −cos2(α) D(α)) −e−M(cos2 α −1
4).
Since N ′(α) =
4
π cos2 α sin2 α =
cos2(α) D′(α), differentiation yields
g′
M(α) = 2 cos α sin α
(1 −e−M)D(α) + e−M
> 0
∀α ∈

0, π
2

.
Moreover, gM(0) = −3
4e−M < 0 and gM( π
3 ) = (1 −e−M)(N( π
3 ) −1
4D( π
3 )) > 0 (since x2 > 1
4 on |x| > 1
2).
Hence gM has a unique zero α∗(M) ∈(0, π
3 ), solving (5). Now R′
M(α) =
(1−e−M)D′(α)
((1−e−M)D(α)+e−M)2 (−gM(α)), so
RM is strictly increasing on (0, α∗(M)) and strictly decreasing on (α∗(M), π
2 ), attaining its unique global
maximum at α∗(M) with value RM(α∗(M)) = cos2 α∗(M). Evaluating the threshold characterization at
λ∗:= cos2 α∗(M) ∈( 1
4, 1) gives
R 1
−1(x2 −λ∗)wρ dx ≤
R 1
−1(x2 −λ∗)wα∗ρ dx = 0 for every admissible w, so
the supremum in (1) equals 4RM(α∗(M)) = 4 cos2 α∗(M), proving (6). Because RM(α∗) < 1 and w∗(x) ≤1,
FNP(M) < 4; and since Ew∗ρ[x2] =
∫
x2w∗ρ
∫
w∗ρ
<
∫
x2ρ
e−M ∫
ρ = 1
4eM (strictly because w∗is nonconstant for M > 0),
FNP(M) < eM. As M →∞, gM(α) →N(α) −cos2(α) D(α) > 0 for every fixed α > 0, forcing α∗(M) →0+
and FNP(M) →4. Finally, applying Part (a) to the τ-even observable Q(U) = u3(U)2 and disintegrating
Haar measure on S3 along u3 = x induces the admissible 1D weight w(x) := EHaar[e−( ˜
H−inf ˜
H) | u3 = x] ∈
[e−Msym, 1], so (6) yields EµH[u2
3] ≤1
4FNP(Msym).
□
3. Exact All-Dimension Sd Kantorovich–Rubinstein vs. Poincaré Dipole Ratios
Let Sd(R) ⊂Rd+1 (d ≥1, R > 0) be the d-dimensional round sphere of radius R with geodesic distance
dSd(R), normalized surface measure σd, and Laplace–Beltrami spectral gap λ1(Sd(R)) =
d
R2 . Consider the
unit-variance first spherical harmonic (dipole mode) f1(u) :=
√
d + 1 cos θ (θ ∈[0, π] the polar angle from
the north pole, so Eσd[f1] = 0 and Varσd(f1) = 1). For the infinitesimal dipole perturbation µϵ = (1+ϵf1)σd,
the Kantorovich–Rubinstein duality formula [6] defines the exact first-order W1 transport norm
W1,dip
Sd(R)

:= lim
ϵ→0+
W1(µϵ, σd)
ϵ
=
sup
∥g∥Lip≤1
Z
Sd(R)
g f1 dσd,
(7)
whereas by Rademacher’s theorem (|∇g| ≤1 a.e. for ∥g∥Lip ≤1), the Poincaré inequality Varσd(g) ≤
λ1(Sd(R))−1 and Cauchy–Schwarz give W1,dip(Sd(R)) ≤λ1(Sd(R))−1/2p
Var(f1) =
R
√
d. Define the radius-
independent dimensionless ratio
Rd := W1,dip(Sd(R))
R/
√
d
.
(8)
Theorem 3.1 (Exact Sd KR–Poincaré Dipole Ratio, Pairing Identity, and Wallis Bracket). For every integer
d ≥1:
(a) Exact closed-form evaluation. The optimal 1-Lipschitz test function in (7) is the signed geodesic distance
g∗(θ) = −Rθ, yielding
Rd =
r
d + 1
d
R π
0 sind θ dθ
R π
0 sind−1 θ dθ =
r
d + 1
d
Γ
 d+1
2
2
Γ
 d
2

Γ
 d
2 + 1
.
(9)
In particular,
R1 = 2
√
2
π ,
R2 = π
√
6
8
,
R3 = 16
√
3
9π ,
R4 = 9π
√
5
64
,
(10)
and for (SU(2), ∥· ∥HS) ∼= S3(
√
2), W1,dip(SU(2)) = 16
√
2
9π
∈[0.800281169917, 0.800281169918] vs. the
Poincaré bound
q
2
3 ≈0.816497.


4
LLUIS ERIKSSON
(b) Exact algebraic pairing identity and strict monotonicity. For every integer d ≥1,
Rd Rd+1 =
p
d(d + 2)
d + 1
=
s
1 −
1
(d + 1)2 ,
Rd+2
Rd
=
s
(d + 1)3(d + 3)
d(d + 2)3
> 1,
(11)
and Rd admits the convergent infinite product Rd = Q∞
k=0
1 −
2(d+2k)+3
(d+2k+1)3(d+2k+3)
1/2, which implies
strict monotonicity Rd < Rd+1 < 1 for all d ≥1 and limd→∞Rd = 1.
(c) Sharp two-sided Wallis–Poincaré bracket and exact O(d−2) asymptotics. For every integer d ≥2,

1 −1
d2
1/4
< Rd <

1 −
1
(d + 1)2
1/4
,
(12)
capturing the exact large-d expansion Rd = 1−
1
4d2 +O(d−3) (for example, on S3: (8/9)1/4 ≈0.970984 <
R3 ≈0.980140 < (15/16)1/4 ≈0.983995).
Proof. Part (a).
By O(d)-averaging around the north pole (which for d = 1 averages g(ϕ) and g(−ϕ)
via O(1) = {±1}), preserving the 1-Lipschitz constraint and leaving f1(θ) =
√
d + 1 cos θ invariant, the
supremum in (7) reduces to 1-Lipschitz radial functions g(θ) with |g′(θ)| ≤R a.e. on [0, π]. Writing Ik :=
R π
0 sink θ dθ and integrating by parts using
d
dθ( 1
d sind θ) = cos θ sind−1 θ,
Z
Sd(R)
g f1 dσd =
√
d + 1
Id−1
Z π
0
g(θ) cos θ sind−1 θ dθ =
√
d + 1
d Id−1
Z π
0
(−g′(θ)) sind θ dθ ≤R
√
d + 1
d
Id
Id−1
,
with equality in the radial reduction at g′(θ) ≡−R; moreover, applying the same integration by parts along
every meridian ω ∈Sd−1 forces ∂θg(θ, ω) = −R a.e. on every meridian, so g∗(θ) = −Rθ is the unique
maximizer up to an additive constant among all 1-Lipschitz functions on Sd(R). Dividing by R/
√
d yields
the first equality in (9). Substituting Ik = √π Γ( k+1
2 )/Γ( k
2 + 1) gives the Gamma-function representation
in (9) and the explicit values (10).
Part (b). From (9) and the recurrence Γ(z + 1) = zΓ(z),
Rd Rd+1 =
r
d + 2
d
Γ( d+1
2 )Γ( d
2 + 1)
Γ( d
2)Γ( d+3
2 )
=
r
d + 2
d
d/2
(d + 1)/2 =
p
d(d + 2)
d + 1
=
s
1 −
1
(d + 1)2 .
Similarly,
Rd+2
Rd
=
s
d(d + 3)
(d + 1)(d + 2)
(d + 1)2
d(d + 2) =
s
(d + 1)3(d + 3)
d(d + 2)3
,
and expanding gives (d + 1)3(d + 3) −d(d + 2)3 = 2d + 3 > 0, proving (11). Because Id+1 =
d
d+1Id−1
and Cauchy–Schwarz gives I2
d < Id−1Id+1 =
d
d+1I2
d−1, we have Rd < 1 for all d ≥1; combining with
RdRd+1 =
p
1 −(d + 1)−2 →1 forces limd→∞Rd = 1. Telescoping Rd/Rd+2K as K →∞therefore yields
Rd =
∞
Y
k=0
Rd+2k
Rd+2k+2
=
∞
Y
k=0

1 −
2(d + 2k) + 3
(d + 2k + 1)3(d + 2k + 3)
1/2
.
For x > 0, set h(x) :=
2x+3
(x+1)3(x+3) > 0. Then
h′(x)
h(x) =
2
2x + 3 −
3
x + 1 −
1
x + 3 = 2(x + 1)(x + 3) −(2x + 3)(4x + 10)
(2x + 3)(x + 1)(x + 3)
=
−(6x2 + 24x + 24)
(2x + 3)(x + 1)(x + 3) < 0,
so every factor (1 −h(d + 2k))1/2 is strictly increasing in d, proving Rd < Rd+1 < 1 for all d ≥1.
Part (c).
Since Rd−1 < Rd < Rd+1 for every d ≥2, the pairing identity (11) immediately gives
√
1 −d−2 = Rd−1Rd < R2
d < RdRd+1 =
p
1 −(d + 1)−2. Taking square roots proves the Wallis–Poincaré
bracket (12) (cf. [3] for classical Gamma-ratio inequalities), and expanding (1 −d−2)1/4 = 1 −
1
4d2 + O(d−4)
and (1 −(d + 1)−2)1/4 = 1 −
1
4d2 + O(d−3) yields the exact O(d−2) law.
□


Z2-PARITY TILT COMPRESSION, Sd KR–POINCARÉ RATIOS, AND SU(N) QUADRATIC HESSIANS
5
M
factor
0.5
1.0
1.5
2.0
1
2
3
4
5
NP ceiling 4
Holley–Stroock eM
FNP(1) ≈1.451
FNP(2) ≈1.942
(a) Wigner-semicircle FNP(M) vs. eM
d
Rd
1
2
3
4
5
6
7
8
0.90
0.95
1.00
S3: R3 = 16
√
3
9π
(1 −d−2)1/4 < Rd < (1 −(d + 1)−2)1/4
(b) All-dimension Sd dipole ratio Rd
Figure 1. Quantitative summary of Theorems 2.1 and 3.1. (a) Exact Wigner-semicircle
Neyman–Pearson worst-tilt factor FNP(M) = 4 cos2 α∗(M) (solid blue) vs. the Holley–
Stroock factor eM (dashed red) and universal ceiling 4.
(b) Exact all-dimension Sd
Kantorovich–Rubinstein-to-Poincaré dipole ratio Rd (solid blue, highlighting S3 ∼= SU(2)
in red) enclosed tightly inside the exact Wallis–Poincaré bracket (12) for all d ≥2.
4. Sharp All-SU(N) 4-Link Plaquette Ceiling and K-Staple Quadratic Hessian Envelope
Let N ≥2 and equip SU(N) with the Hilbert–Schmidt metric ∥X∥2
HS = Tr(X†X) on su(N). In Color-
0 block decimation around a link Ue ∈SU(N) with K ≥2 two-link staples Sα = UaαUbα ∈SU(N)
(α = 1, . . . , K) built from 2K distinct remaining links, let cF ∈R be the fundamental character-expansion
coeﬀicient and define the fundamental plaquette character channel by δF (V ) := NcF (χF (V ) + χ ¯
F (V )) =
2NcF Re Tr(V ) for N ≥3 and δF (V ) := NcF χF (V ) = 2cF Tr(V ) for N = 2 (where F ∼= ¯F is pseudoreal). Us-
ing the Haar identity
R
SU(N) Re Tr(UeS†
α) Re Tr(UeS†
γ) dUe =
1
2N Re Tr(S†
αSγ) for N ≥3 (and 1
N Re Tr(S†
αSγ)
for N = 2), the fundamental quadratic cluster integral is
Z(F )
2
(S1, . . . , SK) =
X
1≤α<γ≤K
Z
SU(N)
δF (UeS†
α) δF (UeS†
γ) dUe = 2Nc2
F
1
2∥M∥2
HS −KN
2

(13)
for N ≥3 (and 2c2
F ( 1
2∥M∥2
HS −K) for N = 2), where M := PK
α=1 Sα ∈CN×N and 1
2∥M∥2
HS = KN
2
+
P
1≤α<γ≤K Re Tr(S†
αSγ).
Theorem 4.1 (All-SU(N) 4-Link Plaquette Ceiling and K-Staple Quadratic Hessian Envelope). Let N ≥2
and K ≥2.
(a) Exact sharp 4-link plaquette Hessian ceiling across all ranks.
On (SU(N)4, ∥· ∥HS), the function
F4(U1, U2, U3, U4) := Re Tr(U1U2U †
3U †
4) satisfies the sharp global Hessian bound


Hess4 F4(U1, U2, U3, U4)


op ≤4
∀(U1, U2, U3, U4) ∈SU(N)4,
(14)
with the upper eigenvalue +4 attained with exact equality for every integer N ≥2 (both even and odd)
whenever W := U1U2U †
3U †
4 has at least two eigenvalues equal to −1 (e.g., W = diag(−1, −1, 1, . . . , 1) ∈
SU(N)).
(b) Exact K-staple quadratic decimation Hessian envelope.
For any tuple (Ua1, Ub1, . . . , UaK, UbK) ∈
SU(N)2K with M = PK
α=1 Sα and operator norm ∥M∥op ∈[0, K], the 2K-link Hilbert–Schmidt Rie-
mannian Hessian of wN := 1
2∥M∥2
HS satisfies the universal two-branch envelope
Hess2K
1
2∥M∥2
HS

⪯min
4(K −1), 2K + 2∥M∥op

I2K(N 2−1),
(15)
whose two branches cross over cleanly at ∥M∥op = K−2 (specifically min(28, 16+2∥M∥op) with crossover
∥M∥op = 6 on 4D D4 at K = 8, and min(20, 12+2∥M∥op) with crossover ∥M∥op = 4 for K = 6 two-link
staples, e.g., triangular plaquettes on the 4D root lattice A4). At every balanced critical point M = 0
(global minimum of wN, corresponding to a balanced stationary point of the inverted effective decimation
potential −wN), (15) reduces strictly to 2K I2K(N 2−1) (16I on 4D D4) for every rank N ≥2. Moreover,
the same calculation gives the two-sided lower bound Hess2K wN ⪰−min(4(K −1), 2∥M∥op) I2K(N 2−1).


6
LLUIS ERIKSSON
Proof. Part (a). Consider any unit-speed geodesic Uj(s) = UjesZj (j = 1, 2, 3, 4) with Zj ∈su(N) and
P4
j=1 ∥Zj∥2
HS = 1. By Ad-isometry, U1(s)U2(s)U3(s)†U4(s)† = Wes ˜
Z1es ˜
Z2es ˜
Z3es ˜
Z4 with W = U1U2U †
3U †
4 ∈
SU(N) and ∥˜Zj∥HS = ∥Zj∥HS. Differentiating twice at s = 0 gives
d2
ds2 F4


s=0 = Re Tr

W
 4
X
j=1
˜Z2
j + 2
X
1≤j<k≤4
˜Zj ˜Zk


.
Because W is unitary (∥W∥op = 1) and ∥AB∥1 ≤∥A∥HS∥B∥HS by Cauchy–Schwarz for the trace norm,


d2
ds2 F4


s=0


 ≤
4
X
j=1
∥˜Zj∥2
HS + 2
X
1≤j<k≤4
∥˜Zj∥HS∥˜Zk∥HS =
 4
X
j=1
∥Zj∥HS
2
≤4
4
X
j=1
∥Zj∥2
HS = 4,
proving (14). For attainment at every N ≥2, choose W = diag(−1, −1, 1, . . . , 1) ∈SU(N) (det W = (−1)2 =
+1) and ˜Z1 = ˜Z2 = ˜Z3 = ˜Z4 = 1
2X with X =
i
√
2 diag(1, −1, 0, . . . , 0) ∈su(N) (∥X∥HS = 1, P4
j=1 ∥˜Zj∥2
HS =
1). Then P
j ˜Z2
j + 2 P
j<k ˜Zj ˜Zk = (2X)2 = 4X2 = −2 diag(1, 1, 0, . . . , 0), so Re Tr(W · 4X2) = +4.
Part (b). Along any unit-speed geodesic Sα(s) = Sαes ˜
XαesYα with z2
α := ∥˜Xα∥2
HS+∥Yα∥2
HS and PK
α=1 z2
α =
1:
• Pairwise branch 4(K −1). Expanding wN = KN
2
+ P
1≤α<γ≤K Re Tr(S†
αSγ) and applying Part (a) to
each 4-link term S†
αSγ (rescaled by the total norm squared z2
α + z2
γ) yields
d2wN
ds2


s=0 ≤
X
1≤α<γ≤K
4(z2
α + z2
γ) = 4(K −1)
K
X
α=1
z2
α = 4(K −1).
• Total-sum branch 2K + 2∥M∥op. Writing
˙M = PK
α=1 Sα( ˜Xα + Yα) and ¨
M = PK
α=1 SαBα with Bα :=
˜X2
α + 2 ˜XαYα + Y 2
α , we have d2wN
ds2


s=0 = ∥˙M∥2
HS + Re Tr(M † ¨
M). By the triangle inequality and Cauchy–
Schwarz, ∥˙M∥HS ≤PK
α=1 ∥˜Xα + Yα∥HS ≤PK
α=1
√
2 zα ≤
√
2K, so ∥˙M∥2
HS ≤2K. For the second term,
∥Bα∥1 ≤(∥˜Xα∥HS +∥Yα∥HS)2 ≤2z2
α, hence | Re Tr(M † ¨
M)| ≤PK
α=1 ∥M∥op∥Bα∥1 ≤2∥M∥op
PK
α=1 z2
α =
2∥M∥op. Adding the two bounds gives d2wN
ds2


s=0 ≤2K +2∥M∥op; conversely, since ∥˙M∥2
HS ≥0, the same
estimates immediately yield d2wN
ds2


s=0 ≥−min(4(K −1), 2∥M∥op).
Taking the minimum of the two upper branches proves (15), with crossover 2K + 2∥M∥op = 4(K −1) ⇐⇒
∥M∥op = K−2. (Note that for 3-link staples on 4D Z4 square plaquettes at K = 6, each pair S†
αSγ involves 6
links, giving the analogous two-branch ceiling min(6(K −1), 3K + 3∥M∥op) = min(30, 18 + 3∥M∥op), which
still crosses over at ∥M∥op = K −2 = 4.)
□
5. Scope, Zero-Float Verification, and Lean 4 Arithmetic Certificate
Remark 5.1 (Scope). Theorems 2.1–4.1 establish exact single-group parity-tilt and Neyman–Pearson vari-
ance bounds, exact Sd Kantorovich–Rubinstein transport ratios, and exact all-SU(N) quadratic decimation
Hessian ceilings. They do not claim a proof of the interacting four-dimensional continuum Yang–Mills mass
gap; rather, they supply sharp, self-contained analytical primitives for strong-coupling W1-Dobrushin and
Color-0 block-decimation bounds.
All 24 certified rows in Tables 1–3 follow directly from Sections 2–4. In the companion archival pack-
age (record ARR-2026-0WQZ77CV718SSBZX), they are additionally reproduced by the zero-float script certify_z2_np_sd_
w1_sun_quad.py (0 float literals, 0 float() calls, exact rational arithmetic via fractions.Fraction and 140-digit
mpmath.iv outward rounding, JSON digest fa3fdf17a5995e36), cross-checked by the 4/4 pytest suite test_z2_np_sd_
w1_sun_quad.py (256-node Gauss–Legendre checks of (3) and (6), 128-node quadrature checks of R1, . . . , R10
and (11)–(12) to < 10−13, exact +4 attainment checks for N = 2, . . . , 5, and randomized SU(3)/SU(4)
K = 8 checks of (15)), and accompanied by the standalone zero-import, zero-axiom Lean 4.36.0 file
D4ParityNpSdW1QuadCerts.lean, which certifies by pure Nat kernel reduction (rfl) the finite arithmetic cores of
Theorems 2.1–4.1.


Z2-PARITY TILT COMPRESSION, Sd KR–POINCARÉ RATIOS, AND SU(N) QUADRATIC HESSIANS
7
Table 1. Certified 12-digit outward-rounded enclosures for Theorem 2.1 (Z2-parity oscilla-
tion compression and exact Wigner-semicircle Neyman–Pearson factors).
Quantity
Exact Expression
Certified Lower
Certified Upper
Symmetrized oscillation log cosh( 1
2) (vs. linear 1)
log cosh(1/2)
0.120114506958
0.120114506959
Exponent compression ratio 1/ log cosh( 1
2)
1/ log cosh(1/2)
8.325389041869
8.325389041870
Symmetrized oscillation log cosh(1) (vs. linear 2)
log cosh(1)
0.433780830483
0.433780830484
Wigner-semicircle NP factor FNP( 1
4) (vs. e1/4)
4 cos2 α∗(1/4)
1.106092138791
1.106092138792
Wigner-semicircle NP factor FNP( 1
2) (vs. e1/2)
4 cos2 α∗(1/2)
1.217182684536
1.217182684537
Wigner-semicircle NP factor FNP(1) (vs. e)
4 cos2 α∗(1)
1.451295136226
1.451295136227
Wigner-semicircle NP factor FNP(2) (vs. e2)
4 cos2 α∗(2)
1.941966870496
1.941966870497
Universal NP ceiling supM≥0 FNP(M)
4
4.000000000000
4.000000000000
Table 2. Certified 12-digit outward-rounded enclosures for Theorem 3.1 (exact all-
dimension Sd KR–Poincaré dipole ratios and Wallis–Poincaré bracket).
Quantity
Exact Expression
Certified Lower
Certified Upper
Exact S1 KR–Poincaré dipole ratio R1
2
√
2/π
0.900316316157
0.900316316158
Exact S2 KR–Poincaré dipole ratio R2
π
√
6/8
0.961912372621
0.961912372622
Exact S3 ∼= SU(2) KR–Poincaré dipole ratio R3
16
√
3/(9π)
0.980140258527
0.980140258528
Exact S4 KR–Poincaré dipole ratio R4
9π
√
5/64
0.987864571552
0.987864571553
Exact pairing product R3R4 =
√
1 −1/16
√
15/4
0.968245836551
0.968245836552
Wallis–Poincaré lower bracket for R3
(8/9)1/4
0.970983543414
0.970983543415
Wallis–Poincaré upper bracket for R3
(15/16)1/4
0.983994835632
0.983994835633
Exact SU(2) ∼= S3(
√
2) dipole W1 norm
16
√
2/(9π)
0.800281169917
0.800281169918
Table 3. Certified 12-digit outward-rounded enclosures for Theorem 4.1 (sharp all-SU(N)
4-link plaquette ceiling and K-staple quadratic Hessian envelope).
Quantity
Exact Expression
Certified Lower
Certified Upper
Sharp all-SU(N) 4-link ceiling ∥Hess4 F4∥op
4
4.000000000000
4.000000000000
4D D4 (K = 8) pairwise ceiling 4(K −1)
28
28.000000000000
28.000000000000
4D D4 (K = 8) balanced (M = 0) critical ceiling 2K
16
16.000000000000
16.000000000000
4D D4 (K = 8) crossover ∥M∥op = K −2
6
6.000000000000
6.000000000000
4D D4 (K = 8) envelope value at ∥M∥op = 2
20
20.000000000000
20.000000000000
4D D4 (K = 8) envelope value at ∥M∥op = 4
24
24.000000000000
24.000000000000
K = 6 two-link (4D A4) pairwise ceiling 4(K −1)
20
20.000000000000
20.000000000000
K = 6 two-link (4D A4) crossover ∥M∥op = K −2
4
4.000000000000
4.000000000000
6. Conclusion
We have proved three exact, closed-form analytical theorems supporting strong-coupling W1-Dobrushin
and Color-0 decimation bounds in SU(N) lattice gauge theory. First, Z2-parity symmetrization compresses
odd-channel oscillation quadratically to log cosh(∥Hodd∥∞), and the Wigner-semicircle Neyman–Pearson
factor FNP(M) = 4 cos2 α∗(M) < min(4, eM) provides the sharpest possible worst-tilt variance bound on
SU(2) ∼= S3. Second, the exact all-dimension Sd Kantorovich–Rubinstein-to-Poincaré dipole ratio Rd satisfies
the exact algebraic pairing identity RdRd+1 =
p
1 −(d + 1)−2, increases strictly to 1, and lies inside the
sharp Wallis–Poincaré bracket (1 −d−2)1/4 < Rd < (1 −(d + 1)−2)1/4 for all d ≥2. Third, the sharp
all-SU(N) 4-link Hessian ceiling +4 and K-staple envelope min(4(K −1), 2K + 2∥M∥op) combine pairwise
stability with exact 2K balanced critical-point control across every rank N ≥2.
References
1. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10, 2955–2960.


8
LLUIS ERIKSSON
2. Roland L. Dobrushin, The description of a random field by means of conditional probabilities and conditions of its regularity,
Theory of Probability and Its Applications 13 (1968), no. 2, 197–224.
3. Walter Gautschi, Some elementary inequalities relating to the gamma and incomplete gamma function, Journal of Mathe-
matics and Physics 38 (1959), no. 1–4, 77–81.
4. Richard Holley and Daniel W. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, Journal of Statistical
Physics 46 (1987), no. 5–6, 1159–1194.
5. Jerzy Neyman and Egon S. Pearson, On the problem of the most eﬀicient tests of statistical hypotheses, Philosophical
Transactions of the Royal Society of London A 231 (1933), 289–337.
6. Cédric Villani, Optimal transport: Old and new, Grundlehren der mathematischen Wissenschaften, vol. 338, Springer, Berlin,
2009.
7. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
