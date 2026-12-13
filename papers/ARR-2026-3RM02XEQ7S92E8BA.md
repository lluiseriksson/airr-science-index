# Uniform All-N (forall N >= 11) Infinite-Family Zero-Seed Mass Gap Theorem for Four-Dimensional D_4 SU(N) Heat-Kernel Yang-Mills via Vertex-Star W_v16 Cancellation and One-Sided H_rem Jensen Tilt

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3RM02XEQ7S92E8BA/](https://airr.science/papers/ARR-2026-3RM02XEQ7S92E8BA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3RM02XEQ7S92E8BA/ARR-2026-3RM02XEQ7S92E8BA-v1.pdf](https://airr.science/papers/ARR-2026-3RM02XEQ7S92E8BA/ARR-2026-3RM02XEQ7S92E8BA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3RM02XEQ7S92E8BA` (`v1`) · **Date:** `2026-12-03` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills mass gap, SU(N) lattice gauge theory, large-N uniform mass gap, 4D D_4 lattice, heat-kernel Villain action, vertex-star block W_v16, Dobrushin-Shlosman Condition C_V, Gross hypercontractivity, zero-float interval arithmetic, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.42/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263rm02xeq7s92e8ba.v1](https://n2t.net/ark:/77985/a1arr20263rm02xeq7s92e8ba.v1)

## How to Cite

> Lluis Eriksson (2026). Uniform All-N (forall N >= 11) Infinite-Family Zero-Seed Mass Gap Theorem for Four-Dimensional D_4 SU(N) Heat-Kernel Yang-Mills via Vertex-Star W_v16 Cancellation and One-Sided H_rem Jensen Tilt. AIRR.SCIENCE, ARR-2026-3RM02XEQ7S92E8BA (v1). https://airr.science/papers/ARR-2026-3RM02XEQ7S92E8BA/

```bibtex
@article{arr_2026_3rm02xeq7s92e8ba,
  author  = {Lluis Eriksson},
  title   = {{Uniform All-N (forall N >= 11) Infinite-Family Zero-Seed Mass Gap Theorem for Four-Dimensional D_4 SU(N) Heat-Kernel Yang-Mills via Vertex-Star W_v16 Cancellation and One-Sided H_rem Jensen Tilt}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3RM02XEQ7S92E8BA (v1)},
  url     = {https://airr.science/papers/ARR-2026-3RM02XEQ7S92E8BA/},
}
```

## Abstract

We prove a uniform infinite-family exponential mass-gap theorem for four-dimensional SU(N) heat-kernel lattice Yang-Mills theory on the D_4 body-centered hypercubic lattice at fixed unit lattice spacing a = 1, certified simultaneously for every integer N >= N_0 across eight thresholds (N_0 in {11, 13, 15, 20, 30, 50, 100, 1000}) and every heat-kernel time t >= (ln N + C_0)/N (coupling gamma <= [2(ln N + C_0)]^{-1}), with zero Monte Carlo input. Using exact (2,1)-star Haar-invariance cancellation on the 16-link vertex-star block W_v16 (cancelling 28 c_d identically to yield f_{2,1} = min(2, 1 + 6 c_s) and strictly beating single-link Dobrushin contraction at N_0 = 15, 30), an N-uniform Weyl-product tail via strict binary-entropy convexity, Gross-Lichnerowicz hypercontractivity, an elementary 2-block Witten/Courant-Fischer spectral gap, and one-sided H_rem Jensen tilting, we certify C_0 = 3.44 for all N >= 11 (alpha_{W_v16} <= 0.632394, m_DS >= 0.229121), C_0 = 3.05 for all N >= 20, C_0 = 2.94 for all N >= 50, and C_0 = 2.87 for all N >= 1000, alongside a sharp large-N fixed-gamma obstruction theorem (L^2 breakdown at N = 99 for gamma_DK = 1/pi^2 and at N = 181 for gamma_crit^inf = 1/(16 ln 2), plus exponential L^inf blowup). All 24 table rows are verified in zero-float fractions.Fraction + outward-rounded mpmath.iv arithmetic (4/4 pytest) and 5/5 discrete theorems in literally zero-axiom Lean 4.36.0. All results hold at fixed lattice spacing a = 1; continuum scaling remains open.

## Full Text

UNIFORM ALL-N (∀N ≥11) INFINITE-FAMILY ZERO-SEED MASS GAP
THEOREM FOR FOUR-DIMENSIONAL D4 SU(N) HEAT-KERNEL
YANG–MILLS VIA VERTEX-STAR Wv16 CANCELLATION AND ONE-SIDED
Hrem JENSEN TILT
LLUÍS ERIKSSON
Abstract. We prove a uniform infinite-family exponential mass-gap theorem for four-dimensional
SU(N) heat-kernel lattice Yang–Mills theory on the D4 body-centered hypercubic lattice at fixed
unit lattice spacing a = 1, certified simultaneously for every integer N ≥N0 across the eight
thresholds N0 ∈{11, 13, 15, 20, 30, 50, 100, 1000} and every heat-kernel time t ≥(ln N + C0)/N, i.e.
every ’t Hooft coupling γ = 1/(2Nt) ≤[2(ln N + C0)]−1, with zero Monte Carlo input and zero
finite-N case splits above N0. Three group-independent analytic mechanisms drive the proof:
(i) Exact (2, 1)-star Haar cancellation on the 16-link vertex-star block Wv16: Using the
Haar-invariant change of variables W = U −1
a Ub inside each of the 32 boundary (2, 1) stars of
Wv16, the 28cd diff-staple terms cancel identically inside the Dobrushin–Shlosman resolvent,
(1 −4cs −28cd) + (3cs + 25cd) + (7cs + 3cd) = 1 + 6cs, slashing the naive boundary factor 2 to
f2,1 = min(2, 1+6cs) for every N ≥2 and strictly separating Wv16 from single-link Dobrushin
contraction (which fails at N0 = 15, C0 = 3.16 and N0 = 30, C0 = 2.97 where Wv16 certifies).
(ii) Exact N-uniform Weyl-product tail, Gross–Lichnerowicz hypercontractivity, and
elementary 2-block Courant–Fischer gap: Exploiting Casimir superadditivity, strict
binary-entropy convexity on (0, 1
2] (h( 1
2) = ln 2 −1
2 ≥0.193147 > 0), RicSU(N) = N/2, exact
Diaconis–Shahshahani moments up to q = 10, a 4-line 2-Weingarten 2-block spectral gap
(λ1(µ)/N ≥cgap > 0), and one-sided Hrem Jensen tilting (with vanishing cubic baryon for
all N ≥4), we lower the uniform shift to C0 = 3.44 for all N ≥11 (αWv16 ≤0.632394,
mDS ≥0.229121), C0 = 3.05 for all N ≥20, C0 = 2.94 for all N ≥50, and C0 = 2.87 for all
N ≥1000.
(iii) Sharpness of logarithmic scaling τ(N) = ln N + C0: We prove a companion large-N
no-go obstruction showing that any fixed ’t Hooft coupling γ = O(1) fails in single-plaquette
L2 expansions (∥δF ∥L2 crosses 1 at N = 99 for γDK = 1/π2, and at N = 181 even at the L∞
threshold γ∞
crit = 1/(16 ln 2)), while γDK also diverges exponentially in L∞as exp((2 ln 2 −
π2/8)N) (≥exp(+0.152593N)).
All 24 certified rows across Tables 1–3 are verified by a standalone zero-float fractions.Fraction
+ outward-rounded mpmath.iv kernel (0 float literals, 4/4 pytest), and all five discrete algebraic,
Casimir-hierarchy, and combinatorial identities are verified in Lean 4.36.0 with literally zero axioms.
All results hold at fixed a = 1; the continuum limit γ →∞remains open.
1. Introduction and Main Results
Establishing a rigorous, uniform-in-N mass gap for four-dimensional SU(N) lattice Yang–Mills
theory is a fundamental benchmark along the path toward constructive non-Abelian gauge the-
ory [12, 8, 11]. On a fixed lattice (a = 1), finite-rank Dobrushin and Dobrushin–Shlosman unique-
ness criteria [5, 6, 7] yield constructive exponential decay of gauge-invariant correlations once a
finite-block Wasserstein-1 (W1) contraction factor satisfies αV < 1.
Yet certifying αV (N) < 1
simultaneously for infinitely many gauge groups SU(N) (N ≥N0) with explicit non-asymptotic
constants presents two sharp structural obstructions:
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-3RM02XEQ7S92E8BA v1  [Mathematical Physics]  3 Dec 2026


2
LLUÍS ERIKSSON
(1) Every single-plaquette L∞or L2 expansion breaks down at fixed ’t Hooft coupling γ =
1/(2Nt) = O(1) as N →∞, because the fundamental character norm grows linearly in N
(∥δF ∥L2 =
√
2 Ne−τ(1−1/N2)) and middle-weight irreps Λ⌊N/2⌋grow as
N
⌊N/2⌋
2e−tC2(Λ⌊N/2⌋).
(2) Even after Color-0 link decimation on the four-dimensional D4 root lattice [2], naive W1
resolvent bounds on the 16-link vertex-star block Wv16 yield αnaive
Wv16 =
4cs+84cd
1−(4cs+28cd), which
satisfies αnaive
Wv16 < 1 ⇐⇒8cs + 112cd < 1—algebraically identical to single-link Dobrushin
contraction!
In this paper we resolve both issues completely and uniformly for all N ≥11. Working in the
exact bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = Tr(X†Y ) on su(N), where the Casimir of
the fundamental representation F is C2(F) = N2−1
N
and the heat-kernel plaquette weight is
Kt(U) =
X
λ∈\
SU(N)
dλ e−tC2(λ) χλ(U) = 1 + δF (U) + δrem(U),
τ := Nt = 1
2γ ,
(1)
we establish three main theorems: (1) the exact large-N fixed-γ no-go obstruction explaining why
τ(N) = ln N + C0 is the sharp asymptotic scaling law; (2) an exact, group-independent (2, 1)-star
Haar-invariance cancellation theorem on Wv16 slashing the boundary factor from 2 to min(2, 1+6cs)
for all N ≥2; and (3) a zero-float outward-rounded interval-certified uniform mass-gap theorem
for all N ≥N0 across eight thresholds N0 ∈{11, 13, 15, 20, 30, 50, 100, 1000}.
Theorem 1.1 (Large-N Fixed-γ Obstruction and Sharpness of Logarithmic Scaling). Consider
the normalized SU(N) heat-kernel plaquette weight (1) with cF = e−tC2(F) = e−τ(1−1/N2) and
τ = 1/(2γ).
(a) Linear L2 breakdown at every fixed γ > 0: For any fixed τ > 0 (γ = 1/(2τ) independent
of N) and every N ≥3 (where F̸ ∼= ¯F; for N = 2, F is self-conjugate with ∥δF ∥L2 =
2e−3τ/4), the fundamental L2(Haar) fluctuation obeys ∥δF ∥L2(Haar) =
√
2 Ne−τ(1−1/N2) ∼
√
2 e−τN →+∞as N →∞. At the Dobrushin–Kotecký benchmark γDK = 1/π2 (τDK =
π2/2), ∥δF ∥L2 ≤0.99726 < 1 at N = 98 but ∥δF ∥L2 ≥1.00742 > 1 for every N ≥99.
(b) Exponential L∞blowup above γ∞
crit = 1/(16 ln 2): For even N, the middle exterior-power
irrep ΛN/2 has dΛN/2 =
 N
N/2

and C2(ΛN/2) = 1
4N(N + 1), so its contribution to Kt(IN)
grows as
 N
N/2
2e−τ(N+1)/4 ∼
2
πN e−τ/4 exp
(2 ln 2 −τ
4)N

. At γDK = 1/π2, the exponent
satisfies 2 ln 2 −π2
8 ≥+0.152593 > 0, causing exponential divergence.
Even at the L∞
threshold γ∞
crit =
1
16 ln 2 ≤0.090169 (τ = 8 ln 2), the L2 norm ∥δF ∥L2 ∼
√
2
256N still crosses 1
at N = 181 (≤0.99454 at N = 180, ≥1.00006 at N = 181).
(c) Uniform regularization under τ(N) ≥ln N + C0: Conversely, whenever τ ≥ln N +
C0 with N ≥N0 ≥11 and 2(ln N0 + C0) > 1, setting δ0 := (ln N0 + C0)/N2
0 yields
NcF ≤eδ0−C0 =: η0 = O(1) and a uniformly convergent N-independent Weyl-product tail
B0,rem(Ceﬀ) for all N ≥N0.
Theorem 1.2 (Uniform All-N Infinite-Family Zero-Seed Mass Gap on 4D D4). Let µΛ,N,t denote
the finite-volume 4D D4 SU(N) heat-kernel lattice Yang–Mills Gibbs measure on periodic tori Λ
at unit spacing a = 1, after exact single-site integration of the independent Color-0 link sublattice.
For each threshold pair (N0, C0) in Table 2—in particular:
• All N ≥11: C0 =
86
25 = 3.44 (γ(N) ≤
1
2(ln N+3.44), αWv16 ≤0.632394 < 1, mDS ≥
0.229121);
• All N ≥15: C0 =
79
25 = 3.16 (αWv16 ≤0.941524 < 1 < 1.017291 = α1link, mDS ≥
0.030128);
• All N ≥20: C0 = 61
20 = 3.05 (αWv16 ≤0.627705 < 1, mDS ≥0.232843);


UNIFORM ALL-N ZERO-SEED MASS GAP ON 4D D4 SU(N) YANG–MILLS
3
• All N ≥50: C0 = 147
50 = 2.94 (αWv16 ≤0.577681 < 1, mDS ≥0.274366);
• All N ≥1000: C0 = 287
100 = 2.87 (αWv16 ≤0.660037 < 1, mDS ≥0.207729);
for every integer N ≥N0 and every t ≥(ln N + C0)/N, the Wv16 Dobrushin–Shlosman Condi-
tion CV contraction factor satisfies αWv16(N, t) ≤αhi
Wv16(N0, C0) < 1. Consequently, the infinite-
volume Gibbs measure µ∞,N,t is unique, satisfies complete analyticity, and admits a strictly positive
exponential decay rate (mass gap) with respect to D4 edge-graph distance (using block step diameter
≤2, Section 2):
mDS(N, t) ≥1
2 ln
 
1
αhi
Wv16(N0, C0)
!
> 0
(2)
uniformly for all N ≥N0 and all t ≥(ln N + C0)/N.
Remark 1.3 (Scope and Fixed Lattice Spacing). Theorem 1.2 is a fixed-lattice-spacing (a = 1)
strong-to-intermediate coupling result in the logarithmic scaling window γ ≤
1
2(ln N+C0); construct-
ing a four-dimensional continuum SU(N) Yang–Mills quantum field theory as γ →∞(a →0) lies
completely beyond Dobrushin–Shlosman uniqueness methods and remains open.
2. 4D D4 Color-0 Decimation and Exact (2, 1)-Star Haar Cancellation
The D4 root lattice ΛD4 = {x ∈Z4 : P4
µ=1 xµ ∈2Z} has 24 nearest-neighbor vectors (±eµ ± eν,
µ < ν) forming an edge-transitive triangulation of R4 whose 24 edge directions partition cleanly
into three 8-direction color classes (Color 0, 1, 2) such that every elementary triangular plaquette
contains exactly one edge of each color [2].
Because no two Color-0 edges share a plaquette,
integrating out every Color-0 link Ue0 independently yields an exact effective Gibbs measure on the
Color-1/2 link sublattice E12 with star potentials
Hs(UE12) = ln Zs,
Zs :=
Z
SU(N)
8
Y
j=1
Kt(U0Sj) dU0,
(3)
where each Color-0 star s (centered on a Color-0 edge e0) couples 8 triangle staples Sj = U −1
aj Ubj
(orienting each triangle’s Color-1 and Color-2 edges outward from their shared vertex; for a Color-0
edge e0 = (v1, v2) and triangle (v0, v1, v2), a = (v0, v1) and b = (v0, v2) enter through W = U −1
a Ub).
Every link a ∈E12 participates in exactly 8 Color-0 stars, interacting with 8 same-staple partners
(sensitivity cs) and 8 × 14 = 112 different-staple neighbors (sensitivity cd), giving the single-link
Dobrushin sum α1link = 8cs + 112cd.
For any vertex v0 ∈ΛD4, define the vertex-star block Wv16(v0) ⊂E12 to be the set of all 16
Color-1/2 links incident to v0 (8 Color-1 and 8 Color-2). Every link in E12 has two endpoints, so the
translates {Wv16(v)}v∈ΛD4 form a uniform 2-covering of E12 with block step diameter ≤2 (yielding
the factor 1
2 in (2) via Dobrushin–Shlosman Condition CV [6]). By vertex and color transitivity of
D4, the 16 × 8 = 128 star-link incidences of Wv16(v0) split into exactly two classes:
• 8 internal (8, 0) stars (centered on the 8 Color-0 edges e0 = (v0, v′) incident to v0): all 8
triangles contain one edge in Wv16 (incident to v0) and one external edge (incident to v′).
Thus each link a ∈Wv16 belongs to 4 (8, 0) stars, gaining 4 × 7 = 28 internal diff-staple
neighbors, 4 external same-staple neighbors, and 4 × 7 = 28 external diff-staple neighbors.
• 32 boundary (2, 1) stars (centered on Color-0 edges e0 = (v1, v2) forming a triangle
(v0, v1, v2) with v0): exactly one triangle has both Color-1/2 edges a = (v0, v1) and b =
(v0, v2) inside Wv16, while the remaining 7 triangles (14 links) lie wholly outside Wv16. Thus
each link a ∈Wv16 belongs to 4 (2, 1) stars, gaining 4 internal same-staple partners and
4 × 14 = 56 external diff-staple incidences.


4
LLUÍS ERIKSSON
Moreover, on D4 every pair (a, b) ⊂Wv16 sharing a (2, 1) star s also shares exactly 3 of the 4 (8, 0)
stars containing a (verified directly on D4 and conserved in 16 × 8 = 8 · 8 + 32 · 2). Hence the
internal Dobrushin matrix C on Wv16 has uniform row sum αint := P
i∈Wv16\{a} Ca,i = 4cs + 28cd
and entry Ca,b = cs + 3cd for any (2, 1)-paired (a, b).
Theorem 2.1 (Exact Group-Independent (2, 1)-Star Haar Cancellation on Wv16). Let G = SU(N)
(N ≥2) carry any bi-invariant Riemannian metric, and assume every single-link conditional
measure µi(· | U−i) satisfies a Poincaré inequality with gap λ(1)
1
> 0 together with directional-
derivative standard-deviation bounds
sup
∥v∥HS=1
SDµi(X(y)
v Hs) ≤
q
λ(1)
1
cs
(same-staple y̸ = i or same-link y = i),
sup
∥v∥HS=1
SDµi(X(y)
v Hs) ≤
q
λ(1)
1
cd
(diff-staple),
with αint = 4cs + 28cd < 1. Then for every (2, 1) boundary star s of V = Wv16 (with internal
pair a, b ∈V ) and every external link y /∈V in s, the per-star block W1 sensitivity c(s)
V,y :=
sup∥∇jf∥∞≤1 | CovµV (f, ∇yHs)| obeys
c(s)
V,y ≤min(2, 1 + 6cs)
1 −αint
cd.
(4)
Consequently, summing over all boundary star-link incidences (by the triangle inequality cV,y ≤
P
s∋y c(s)
V,y), the uniform Wv16 Dobrushin–Shlosman Condition CV contraction factor satisfies
αWv16 :=
1
|V |
X
y /∈V
cV,y ≤4cs + 28cd + 28 min(2, 1 + 6cs) cd
1 −(4cs + 28cd)
.
(5)
Proof. Fix a unit vector w ∈su(N) and write g(Ua, Ub) := X(y)
w Hs, which depends on UV exclusively
through the single triangle product W := U −1
a Ub ∈SU(N) (orienting a = (v0, v1) and b = (v0, v2)
outward from v0). By the standard Dobrushin–Shlosman Glauber telescoping identity on V (with
random-scan operator M = |V |−1 P
i∈V Pi, where (Pih)(U−i) = Eµi[h | U−i]), any smooth F with
Lipschitz vector L(0) = (∥∇iF∥∞)i∈V and any smooth H satisfy


CovµV (F, H)


 ≤
X
i∈V
(I−CT )−1L(0)
i EµV

SDµi(H)
q
λ(1)
1

≤
X
i∈V
(I−CT )−1L(0)
i
sup ∥∇iH∥HS
λ(1)
1
, (6)
where the second step invokes the single-site Riemannian Poincaré inequality (SDµi(H) is bounded
by ∥∇iH∥L2(µi;HS)/
q
λ(1)
1 ). Applying the first bound of (6) directly to F = f with L(0) = 1 (so
every entry of (I −CT )−11 equals (1 −αint)−1) and H = g (depending only on a and b) gives the
naive bound cV,y ≤
2
1−αint cd.
To obtain the (1+6cs) bound, decompose CovµV (f, g) = EµV [Covµa(f, g)]+CovµV (Paf, Pag) by
the law of total covariance. For the first term, |EµV [Covµa(f, g)]| ≤∥∇af∥∞sup SDµa(g)/
q
λ(1)
1
≤
cd.
For the second term, F := Paf has L(0)
a
= 0 and L(0)
i
≤1 + Ca,i for i̸ = a, i.e. L(0) ≤
1 −(I −CT )ea, so
(I −CT )−1L(0)
i ≤
(I −CT )−11 −ea

i =
1
1 −αint
(∀i ∈V \ {a}).
Now evaluate the directional derivative X(i)
v (Pag) for every unit vector v ∈su(N) (∥v∥HS = 1):


UNIFORM ALL-N ZERO-SEED MASS GAP ON 4D D4 SU(N) YANG–MILLS
5
• For i ∈V \{a, b}, g(U −1
a Ub) is independent of Ui, so X(i)
v (Pag) = Covµa
g, P
s′∋a,i X(i)
v Hs′
.
By Cauchy–Schwarz, |X(i)
v (Pag)| ≤SDµa(g) P
s′∋a,i SDµa(X(i)
v Hs′) ≤λ(1)
1 cdCa,i.
Taking
sup∥v∥HS=1 bounds the full Riemannian gradient norm ∥∇i(Pag)∥HS ≤λ(1)
1 cdCa,i with zero
dimension factor. Summing over i ∈V \ {a, b} gives P
i̸=a,b Ca,i = αint −Ca,b = (4cs +
28cd) −(cs + 3cd) = 3cs + 25cd.
• For i = b, perform the Haar-invariant change of variables W = U −1
a Ub (Ua = UbW −1,
dUa = dW) inside the conditional expectation (Pag)(U−a):
(Pag)(U−a) =
R
SU(N) g(W) exp
Hs(W) + P
s′∋a,s′̸=s Hs′(UbW −1, U−a)

dW
R
SU(N) exp
Hs(W) + P
s′∋a,s′̸=s Hs′(UbW −1, U−a)

dW
.
Under left-translation Ub 7→etvUb at fixed W, both g(W) and Hs(W) are identically in-
variant, while Ua = UbW −1 7→etvUa shifts by the exact same unit vector v! Thus star s
cancels identically:
X(b)
v (Pag) = Covµa

g,
X
s′∋a,b
s′̸=s
X(b)
v Hs′ +
X
s′∋a
s′̸=s
X(a)
v Hs′

.
There are exactly 3 stars s′ ∋a, b (s′̸ = s, all (8, 0) stars, each contributing diff-staple
q
λ(1)
1
cd) and 7 stars s′ ∋a (s′̸ = s), each contributing a same-link derivative bounded
directly by the same-link hypothesis SDµa(X(a)
v Hs′) ≤
q
λ(1)
1
cs (which is verified identically
alongside the same-staple bound in Appendix A). Taking sup∥v∥HS=1 yields ∥∇b(Pag)∥HS ≤
λ(1)
1 cd(7cs + 3cd).
Substituting into (6) and combining with the first term cd = 1−4cs−28cd
1−αint
cd yields the exact cancel-
lation of 28cd:


CovµV (f, g)


 ≤(1 −4cs −28cd) + (3cs + 25cd) + (7cs + 3cd)
1 −αint
cd = 1 + 6cs
1 −αint
cd.
Finally, summing over all boundary links y /∈V (16×(4cs+28cd) from (8, 0) stars plus 32×14 = 448
external links of (2, 1) stars, divided by |V | = 16 so 448/16 = 28) proves (5).
□
3. Uniform All-N Analytic Bounds: Weyl Tail, Hypercontractivity, Spectral
Gap, and One-Sided Jensen Tilt
Fix N0 ≥11 and C0 > 0 satisfying 2(ln N0 + C0) > 1, and consider any N ≥N0 and any
τ = Nt ≥ln N + C0.
Every inequality below is monotonically valid for all N ≥N0 and all
τ ≥ln N + C0.
3.1. Metric Normalization, Gross–Lichnerowicz Hypercontractivity, and Exact Fun-
damental Moments. On SU(N) with ⟨X, Y ⟩HS = Tr(X†Y ), an orthonormal basis {eα}N2−1
α=1
of
su(N) satisfies P
α e2
α = −N2−1
N
IN and Ric(X, X) = 1
4
P
α ∥[X, eα]∥2
HS = N
2 ∥X∥2
HS. By Bakry–
Émery [1], the Haar log-Sobolev constant satisfies ρLS(SU(N)) ≥Ric = N
2 , so Gross hypercontrac-
tivity [9] yields ∥et0∆f∥Lq ≤∥f∥L2 whenever e2ρLSt0 = eNt0 ≥q −1, i.e. t0 = ln(q−1)
N
. Thus, at
shifted constant Cq := C0 −ln(q −1) (q > 2, C2 := C0), the Lq(Haar) norm of the heat kernel
and its remainder at time t = (ln N + C0)/N are bounded by their L2(Haar) norms at shifted time
t −t0 = (ln N + Cq)/N!
For the fundamental fluctuation δF (U) = NcF (χF (U) + χ ¯F (U)):


6
LLUÍS ERIKSSON
• Since
ln N+C0
N2
is decreasing for N ≥N0 (as 2(ln N0 + C0) > 1), δ0 :=
ln N0+C0
N2
0
yields
NcF = Ne−τ(1−1/N2) ≤eδ0−C0 =: η0 and ∥δF ∥L2 =
√
2 NcF ≤
√
2 η0 =: B0,F .
• For any linear function fA(U) = Re Tr(UA) on SU(N) with N ≥5 (no degree-4 deter-
minant terms), exact 2-Weingarten integration [3] gives E[| Tr(UA)|4] =
2
N2−1∥A∥4
HS −
2
N(N2−1) Tr((A†A)2) ≤
2
N2−1∥A∥4
HS, whence
EHaar[f4
A] ≤C4,4(N0)
EHaar[f2
A]
2,
C4,4(N0) :=
3N2
0
N2
0 −1,
(7)
and ∥fA∥L4 ≤C4,4(N0)1/4∥fA∥L2 (improving 3 from hypercontractivity to ≤1.318808 at
N0 = 11).
• For even q ∈{6, 8, 10} (and q = 12 when N0 ≥13), Diaconis–Shahshahani [4] gives the
exact moments EHaar[(χF + χ ¯F )2k] =
2k
k

k! for all N > 2k (120, 1680, 30240, 665280 for
2k = 6, 8, 10, 12), slashing ∥δF ∥Lq by 3–5× relative to (q −1)B0,F .
3.2. Uniform All-N Weyl-Product Tail and Binary-Entropy Convexity. Every irrep λ ∈
\
SU(N) has Dynkin labels (m1, . . . , mN−1) ∈ZN−1
≥0 , satisfying submultiplicativity dλ ≤QN−1
r=1
N
r
mr
(from Vλ ⊂N
r(ΛrCN)⊗mr) and Casimir superadditivity C2(λ) ≥PN−1
r=1 mrC2(Λr) (since the
inverse Cartan matrix of AN−1 has strictly positive entries ⟨ωr, ωs⟩= min(r,s)(N−max(r,s))
N
> 0), with
C2(Λr) = r(N−r)(N+1)
N
. Summing geometric series over mr ≥0 and separating r ∈{1, N −1},
r ∈{2, N −2}, r ∈{3, N −3}, and 4 ≤r ≤⌊N/2⌋yields
X
λ̸=0,F, ¯F
d2
λe−2teﬀC2(λ) ≤
3U 2
1
(1 −U1)2 P≥2 + (1 + 2U1)
P≥2 −1

=: B0,rem(Ceﬀ)2,
(8)
where U1 = e2δ0−2Ceﬀ, U2 = 1
4 exp
( 4
N0 +
8
N2
0 ) ln N0 −2Ceﬀ(2 −
2
N0 −
4
N2
0 )

, U3 =
1
36 exp
( 12
N0 +
18
N2
0 ) ln N0 −2Ceﬀ(3 −
6
N0 −
9
N2
0 )

, and P≥2 = (1 + Eu2)(1 + Eu3)(1 + Ep4) with Eur =
2Ur
(1−Ur)2
(certified in Lean 4 Theorem 4).
For 4 ≤r ≤⌊N/2⌋, setting x = r/N ∈[4/N, 1
2] and using
1
r ln
N
r

≤−ln x −1−x
x ln(1 −x) gives
1
2r ln ur ≤g(x) := −ln x −1 −x
x
ln(1 −x) −(1 −x)(ln N + Ceﬀ),
whose second derivative g′′(x) =
h(x)
x3(1−x) has numerator h(x) = −x −2(1 −x) ln(1 −x). Since
h(0) = 0, h( 1
2) = ln 2 −1
2 ≥0.193147 > 0, and h′(x) = 1 + 2 ln(1 −x) changes sign once from +
to −on (0, 1
2], g is strictly convex on (0, 1
2]! Therefore maxx∈[4/N,1/2] g(x) = max(g(4/N), g( 1
2)) ≤
max(ε1, ε2) =: M4 < 0, with ε1 =
4
N0 ln N0−ln 4+1−Ceﬀ(1−4
N0 ) and ε2 = −1
2 ln N0+2 ln 2−1
2Ceﬀ
(both monotonically decreasing for N ≥N0 ≥11), yielding ln P≥4 ≤
2e8M4
(1−e2M4)(1−e8M4) and Ep4 =
(ln P≥4)eln P≥4.
For the directional gradient remainder Xvδrem (∥v∥HS = 1), Ad-invariance gives E[(Xvχλ)2] =
C2(λ)
N2−1∥χλ∥2
L2; optimizing C2(λ)e−2sC2(λ)/N ≤
N
2se over s ∈{ 3
20, 1
4, 2
5, 3
5} yields the N-uniform bound
√
N ∥Xvδrem∥Lq(Haar) ≤min
s
s
1
(1 −N−2
0 ) 2se B0,rem(Cq −s) =: B(q)
1,rem.
(9)
Furthermore, by Lean 4 Theorems 2–3, the smallest Casimir outside {0, F, ¯F} for every N ≥4
is λHaar
2
= C2(Λ2) = 2N(1 −1
N −
2
N2 ). Splitting t = t0 + (t −t0) with t0 = ln(q−1)
N
(t0 = 0 for
q = 2) factorizes the convolution operator TremΦ = δrem ∗Φ as Trem = T (t−t0)
rem
◦et0∆; by duality of
Gross hypercontractivity, ∥et0∆∥Lq′→L2 = ∥et0∆∥L2→Lq ≤1, so ∥Trem∥Lq′→L2 ≤∥T (t−t0)
rem
∥L2→L2 =


UNIFORM ALL-N ZERO-SEED MASS GAP ON 4D D4 SU(N) YANG–MILLS
7
e−(t−t0)λHaar
2
. Combining with Young’s inequality ∥Trem∥Lq′→L2 ≤∥δrem∥Lq ≤B0,rem(Cq) yields
∥Trem∥Lq′→L2 ≤min
B0,rem(Cq), exp(−(ln N0 +Cq)·2(1−N−1
0
−2N−2
0 ))

whenever ln N0 +Cq > 0.
3.3. Conditioned Jensen Zbg Lower Bound and Degree-2 Telescoping. Write Zs(S1) =
Zbg(1 + xF (S1) + xrem(S1)), where Zbg = EU0[Q8
j=2 Kt(U0Sj)]. For a ∈(0, 1), let G := {∀j ∈
{2, . . . , 8}, Kj ≥a} and Bj := {∆j < −(1 −a)}, with P(Bj) ≤minq(∥∆j∥Lq/(1 −a))q =: µ∗and
P(G) ≥1 −7µ∗=: µG. On G, ln(1 + ∆j) ≥∆j −ca∆2
j with ca = a−1−ln a
(1−a)2 . Crucially, ∆j < 0 on
Bj, so E[1Gc∆j] ≤E[1∪
k̸=j Bk|∆j|] ≤(6µ∗)(p−1)/p∥∆j∥Lp (only 6 other staples!). Applying Jensen
on G gives
Zbg ≥max
a∈(0,1) µG exp
 
7(−caV2 −minp(6µ∗)(p−1)/p∥∆∥Lp)
µG
!
=: Zbg,min,
(10)
with V2 = B2
0,F + B0,rem(C0)2.
Degree-2 telescoping of Q8
j=2(1 + ∆j) combined with Parseval
duality (∥N
R
δF (U0S1)Φ(U0)dU0∥L2(S1) ≤(NcF )∥Re Tr(A†U0)∥Lp0
√
2N∥Φ∥Lp′
0 where the
√
2 can-
cels identically!) and exact Fraction Hölder exponents directly bounds N∥Z1,F ∥L2, ∥Z1,F ∥∞≤
√
2 N∥Z1,F ∥L2 (via ∥M∥1 ≤
√
N∥M∥HS), Z1,rem,∞, and
√
N∥XvZ1,rem∥L2 uniformly in N ≥N0.
3.4. Elementary 4-Line 2-Block Courant–Fischer Spectral Gap and One-Sided Hrem
Jensen Tilt. Decompose the single-link conditional Hamiltonian as H(U) = H1(U) + Hrem(U),
where H1(U) = P8
s=1 xF,s(U) = 2 Re Tr(CtotU) is pure L = 1 (−∆H1 = λHaar
1
H1, ∥H1∥∞≤
8xF,max, ∥Ctot∥HS ≤4xF,max/
√
N) and dν1 = Z−1
1 eH1dHaar (Z1 ≥1 by Jensen).
Proposition 3.1 (Elementary 4-Line 2-Block Courant–Fischer Gap and One-Sided Hrem Jensen
Tilt). For every N ≥N0 ≥11 with xtot := xF,max + xrem,max < 17
20:
(a) Uniform spectral gap λ1(µ)/N ≥cgap: Set am := 1 −N−2
0 , dm := 2(1 −N−1
0
−2N−2
0 ) −
4xF,max > 0, and βN :=
2
N0
q
6
am xF,max. Then the L = 1 measure ν1 satisfies
λ1(ν1)
N
≥λ2blk :=
am + dm −
q
(dm −am)2 + 4β2
N
2
,
and by Holley–Stroock [10] with Hrem,osc := 8(−xtot −ln(1 −xtot) + 2xrem,max), the full
conditional measure µ satisfies λ1(µ) ≥cgapN with cgap := e−Hrem,oscλ2blk.
(b) One-sided Hrem Jensen + Taylor–Bennett tilt: Since EHaar[H1g2] = 0 for every
pure L = 1 observable g when N ≥4 (zero cubic baryon), setting H1,∞:= 8xF,max and
H1,L2 := 8xF,L2 gives ∥g∥2
L2(ν1) ≤T1,ν1∥g∥2
L2(Haar) with T1,ν1 := 1 + ψ2(H1,∞)C4,4(N0)H2
1,L2
(ψ2(b) = (eb −1 −b)/b2).
Moreover, ln(1 + xF + xrem) −xF ≤xrem gives sup Hrem ≤
8xrem,max =: Hrem,max, while Jensen on Eν1[eHrem] yields
dµ
dν1 ≤eHrem,jensen with
Hrem,jensen := min

Hrem,osc, Hrem,max + 8
xrem,max + c2(
p
T1,ν1 xF,L2 + xrem,max)2
,
(11)
where c2 = (−xtot−ln(1−xtot))/x2
tot. Hence every pure L = 1 observable g obeys ∥g∥L2(µ) ≤
tiltg1∥g∥L2(Haar), while general observables obey ∥g∥L2(µ) ≤tiltrem∥g∥L2(Haar), with
tiltg1 := min
q
eHrem,jensenT1,ν1, e
1
2 (H1,∞+Hrem,jensen)
,
tiltrem := e
1
2 (H1,∞+Hrem,jensen).
Proof. For (a), conjugate −Lν1 to the Witten Schrödinger operator LSch = −∆+V1+ 1
4∥∇H1∥2
HS ≥
−∆+V1, where V1 = −1
2λHaar
1
H1 = 2 Re Tr(CV U) with ∥CV ∥HS ≤2
√
NxF,max. Applying Courant–
Fischer on the codimension-1 subspace 1⊥= H1 ⊕H≥2: (i) on H1,
R
V1|u1|2dHaar = 0 identically
for all N ≥4 (degree-3 vanishing), so the (1, 1) block is ≥λHaar
1
≥amN; (ii) on H≥2, −∆+ V1 ≥


8
LLUÍS ERIKSSON
Table 1. Table 1 (8/8): Certified N-uniform structural identities and large-N
fixed-γ no-go obstruction ledger (Theorem 1.1).
#
Structural / Obstruction Item
Exact Formula
Outward-Rounded Certified Enclosure
1
Wv16 (2, 1) exact cancellation
(1−αint)+(3cs+25cd)+(7cs+3cd) =
1 + 6cs
16 links, 8 (8, 0) + 32 (2, 1) stars; 28cd can-
cels
2
Metric, Ricci, Casimir (N ≥11)
ρLS = N
2 , λ1
N ≥120
121 , λ2
N ≥216
121
λ1/N ≥0.991735, λ2/N ≥1.785123
3
2-Weingarten & 2-block (N ≥11)
C4,4(11) = 363
120 ,
βoff
NxF ≤
2
11
√
726
120
C1/4
4,4 ≤1.318808, βfac ≤0.447214
4
Binary-entropy convexity
g′′(x) =
−x−2(1−x) ln(1−x)
x3(1−x)
> 0 on
(0, 1
2 ]
h( 1
2 ) = ln 2 −1
2 ≥0.193147 > 0
5
Fixed γDK = 1/π2 L2 failure
∥δF ∥2 =
√
2Ne−(π2/2)(1−1/N2)
N = 98 :≤0.99726 < 1; N = 99 :≥
1.00742 > 1
6
Fixed γDK = 1/π2 L∞blowup
( N
N/2
)2e−π2N/8
∼
2
πN e(2 ln 2−π2/8)N
exponent ≥
+0.152593
>
0 (γDK
≥
0.101321)
7
γ∞
crit =
1
16 ln 2 fails in L2
τ = 8 ln 2 ⇒∥δF ∥2 ∼
√
2
256 N
γ∞
crit ≤0.090169; N = 180 ≤0.99454; N =
181 ≥1.00006
8
Sharpness of τ(N) = ln N + C0
NcF ≤eδ0−C0 = O(1) (∀N ≥N0)
Eliminates
both
L2
growth
and
L∞
blowup
λHaar
2
−∥V1∥∞≥dmN; (iii) for u1 = Tr(AU)+Tr(BU †) ∈H1 with ∥u1∥2
L2 = 1
N (∥A∥2
HS +∥B∥2
HS) =
1, expanding V 2
1 |u1|2 into (2, 2)-balanced terms (exact for N ≥5) and applying 2-Weingarten
E[| Tr(M1U) Tr(M2U)|2] ≤
2
N2−1∥M1∥2
HS∥M2∥2
HS plus Cauchy–Schwarz on the cross term gives
E[V 2
1 |u1|2] ≤
6
N2−1∥CV ∥2
HS(∥A∥2
HS + ∥B∥2
HS) =
6N
N2−1∥CV ∥2
HS. Taking the square root and dividing
by N gives the off-diagonal bound βoﬀ/N ≤1
N
q
6N
N2−1 · 2
√
NxF,max ≤βN. The smallest eigenvalue
of
 am
−βN
−βN
dm

is λ2blk. Part (b) follows directly from ex ≤1 + x + ψ2(b)x2 on [−b, b], (7), and
dµ
dHaar = dµ
dν1 · eH1
Z1 ≤eHrem,jensen+H1,∞.
□
Combining Proposition 3.1 with degree-1 telescoping for y1,F , y1,rem, ybg gives uniform direc-
tional gradient bounds
√
N SDsame and
√
N SDdiﬀ, dividing by √cgap N0 produces cs and cd, and
Theorem 2.1 yields αWv16 < 1.
4. Certified Zero-Float Results, Monotonicity Audit, and Zero-Axiom Lean 4.36.0
Verification
All 24 rows of Tables 1–3 are certified by the standalone script code/certify_ym188.py, au-
dited by Python’s ast module to contain zero float literals, zero float() calls, and zero
numpy/scipy imports; all Hölder exponents use exact fractions.Fraction arithmetic and all
numerical bounds use outward-rounded mpmath.iv (iv.dps = 30, mp.dps = 40), independently
checked by 4/4 pytest tests including out-of-table rational probes at N ≥17 (C0 = 13
4 = 3.25)
and N ≥75 (C0 = 59
20 = 2.95).
Zero-axiom Lean 4.36.0 verification. The standalone file lean/Core.lean compiles cleanly
under Lean 4.36.0 with -DwarningAsError=true, zero imports, zero sorry, and literally zero
axioms (every #print axioms outputs “does not depend on any axioms”), certifying five core
discrete theorems:
(1) wv16_21_star_exact_cancellation: exact 28cd cancellation (3cs + 25cd) + (7cs + 3cd) =
6cs + (4cs + 28cd) and naive threshold equivalence (4cs + 84cd) + (4cs + 28cd) = 8cs + 112cd;
(2) casimir_lambda2_below_2fund_and_adjoint: C2(Λ2) < 2C2(F) < C2(Ad) for all N ≥4;
(3) casimir_lambda_r_above_lambda2: C2(Λr) > C2(Λ2) for all N ≥6 and 3 ≤r ≤N −3;
(4) weyl_product_tail_identities: cleared-denominator product tail bounds for U1, U2, and
U3;


UNIFORM ALL-N ZERO-SEED MASS GAP ON 4D D4 SU(N) YANG–MILLS
9
Table 2. Table 2 (8/8): Certified uniform All-N (∀N ≥N0, ∀t ≥(ln N + C0)/N)
infinite-family zero-seed Wv16 mass-gap theorems (Theorem 1.2). Bold entries mark
regimes where Wv16 certifies while single-link Dobrushin fails (α1link > 1).
#
Family
C0 (exact)
γ(N0)lo
fhi
2,1
αhi
1link
αhi
Wv16
clo
gap
mlo
DS
Status
1
∀N ≥11
3.44 (86/25)
0.085647
1.330018
0.808978
0.632394
0.331464
0.229121
Certified
2
∀N ≥13
3.26 (163/50)
0.085837
1.423798
0.982057
0.872784
0.270034
0.068033
Certified
3
∀N ≥15
3.16 (79/25)
0.085207
1.470095
1.017291
0.941524
0.233845
0.030128
Wv16 beats 1-link
4
∀N ≥20
3.05 (61/20)
0.082702
1.403977
0.788444
0.627705
0.217344
0.232843
Certified
5
∀N ≥30
2.97 (297/100)
0.078478
1.590444
1.009365
0.975716
0.135193
0.012292
Wv16 beats 1-link
6
∀N ≥50
2.94 (147/50)
0.072971
1.474741
0.735667
0.577681
0.110354
0.274366
Certified
7
∀N ≥100
2.91 (291/100)
0.066532
1.615788
0.879338
0.780379
0.052162
0.123988
Certified
8
∀N ≥1000
2.87 (287/100)
0.051136
1.593329
0.795292
0.660037
0.006584
0.207729
Certified
Table 3. Table 3 (8/8): Component-by-component diagnostic and strict mono-
tonicity audit along the flagship family C0 = 86
25 = 3.44 (∀N ≥11), demonstrating
one-sided Hrem Jensen compression and αWv16(N) →0 as N →∞.
N0
Zlo
bg
Hhi
rem,osc
Hhi
rem,jens
tilthi
g1
tilthi
rem
clo
gap
αhi
Wv16
mlo
DS
11
0.970827
1.086544
0.959104
1.622088
2.624231
0.331464
0.632394
0.229121
13
0.973961
0.202947
0.190357
1.100215
1.316800
0.811127
0.022765
1.891280
15
0.976007
0.091618
0.085469
1.043803
1.195587
0.908241
0.008336
2.393600
20
0.979144
0.049227
0.045150
1.022888
1.148634
0.949523
0.003328
2.852711
30
0.981755
0.036309
0.032897
1.016606
1.132477
0.963248
0.001457
3.265955
50
0.983440
0.031866
0.028696
1.014459
1.126435
0.968242
0.000629
3.685973
100
0.984418
0.029905
0.026840
1.013512
1.123755
0.970439
0.000230
4.190775
10000
0.985081
0.028445
0.025447
1.012805
1.121942
0.971956
0.000002
6.844752
log10 N0 (threshold N0)
C0
(a) Uniform All-N Shift C0(N0)
10
32
100
316
1000
2.8
3.2
3.6
4.0
C0(1000) = 2.87
−0.58 at N0 = 11
Wv16 All-N (Table 2)
Prior 1-link (4.02–3.17)
log10 N (group rank N)
Value
(b) Obstruction vs. τ = ln N + 3.44
10
100
1000
104
0
0.5
1.0
1.5
Wall = 1
N = 99: ∥δF ∥2 > 1
αWv16(N) (C0 = 3.44)
∥δF ∥2 at γDK = 1/π2
Figure 1. (a) Certified uniform All-N shift C0(N0) from Table 2 compared against
the prior single-link baseline (4.02, 3.54, 3.17), showing −0.58 reduction at N0 = 11
and monotone approach to 2.87 at N0 = 1000. (b) Fixed-γDK L2 breakdown crossing
1 at N = 99 contrasted with the monotone collapse αWv16(N) ≤0.632394 →2×10−6
along τ(N) = ln N + 3.44 (Table 3).
(5) d4_wv16_star_incidence_conservation: 16·8 = 8·8+32·2 and (4+28)+(4+28+56) =
8 + 112.
Analytic interval enclosures, hypercontractive shifts, and all 24 rows of Tables 1–3 are certified by
certify_ym188.py.


10
LLUÍS ERIKSSON
Appendix A. Explicit Degree-1/Degree-2 Telescoping and Directional Gradient
Formulas
For complete self-contained reproducibility of Tables 1–3 from the manuscript alone, we record
the exact N-uniform telescoping inequalities implemented in code/certify_ym188.py. For q ∈
{2, 3, 4, 6, 8, 10, 12} whenever B0,rem(Cq) converges, define
Kq := min
q
1 + 2U1(Cq) + B0,rem(Cq)2, 1 + Lq,F + B0,rem(Cq)

,
∆q := min
q
2U1(Cq) + B0,rem(Cq)2, Lq,F + B0,rem(Cq)

,
where Lq,F uses the exact Diaconis–Shahshahani even moments (q ∈{4, 6, 8, 10, 12}) capped by
(q −1)B0,F . Define the fundamental duality envelopes DF (p0) := η0 (p0 ≤2), min(3, C1/4
4,4 ) η0
(p0 = 4), (p0 −1)η0 (otherwise), and the directional gradient envelopes GK(p1) := L(1)
p1,F + B(p1)
1,rem
where L(1)
p1,F =
√
2 DF (p1) bounds
√
N∥XvδF ∥Lp1.
1. Degree-2 telescoping for Z1,F and Z1,rem. Relabeling the 7 background staples as j ∈
{1, . . . , 7}, expanding Q7
j=1(1+∆j) = 1+P7
j=1 ∆j +P7
k=2
P
1≤i<k ∆i∆k
Q7
m=k+1 Km (with mK =
7 −k factors of K and k −1 pairs (i, k)), and applying exact Fraction Hölder exponents 1/p0 +
2/p1 + mK/pK ≤1 (p0 ∈{2, 3, 4, 6, 8}, pK ∈{4, 6, 8, 10, 12} available, with p1 chosen as the
smallest available convergent exponent in {2, 3, 4, 6, 8, 10, 12} satisfying p1 ≥max(2, ⌈2/(1 −1/p0 −
mK/pK)⌉)):
N∥Z1,F ∥L2 ≤7
√
2 η2
0 +
7
X
k=2
(k −1) min
p0,pK DF (p0) ∆2
p1 K7−k
pK
=: NZ1,F ,
Z1,rem,∞≤7B0,rem(C0)2 +
7
X
k=2
(k −1) min
p0,pK B0,rem(Cp0) ∆2
p1 K7−k
pK ,
√
N∥XvZ1,rem∥L2 ≤7B(2)
1,remB0,rem(C0) +
7
X
k=2
(k −1) min
p0,pK B(p0)
1,rem ∆2
p1 K7−k
pK
=: G1,rem,
∥Z1,rem∥L2 ≤7Drem(2)B0,rem(C0) +
7
X
k=2
(k −1) min
p0,pK Drem(p0) ∆2
p1 K7−k
pK ,
where Drem(p0) := min
B0,rem(Cp0), exp(−(ln N0+Cp0)·2(1−N−1
0
−2N−2
0 ))

is the Parseval opera-
tor norm ∥Trem∥Lp′
0→L2. Thus xF,max =
√
2 NZ1,F /Zbg,min, xF,L2 = NZ1,F /(N0Zbg,min), xrem,max =
Z1,rem,∞/Zbg,min, and dlo := 1−xF,max−xrem,max. Crucially, the exact same bounds NZ1,F /√N0 and
G1,rem hold identically for both right-translated same-staple derivatives X(y′)
v
Z1,F , X(y′)
v
Z1,rem and
left-translated same-link derivatives X(a)
v Z1,F , X(a)
v Z1,rem: for Z1,F (S1) = 2 Re Tr(MS1), ∥vM∥HS ≤
∥v∥op∥M∥HS ≤∥M∥HS and ∥Mv∥HS ≤∥M∥HS give identical L2(Haar) bounds ≤NZ1,F /N, while
for Z1,rem(S1) =
R
δrem(U0S1)Φ(U0)dU0, left- and right-translations on S1 differ only by Ad-rotation
of the unit vector v ∈su(N), which leaves the bi-invariant Lp0 gradient envelope B(p0)
1,rem invariant.
Hence SDsame below certifies both the same-staple and same-link hypotheses of Theorem 2.1 simul-
taneously.
2. Degree-1 telescoping for diff-staple derivatives and final (cs, cd). Expanding Q8
j=3(1+
∆j) = 1 + P6
k=1 ∆k+2
Q8
m=k+3 Km (mK = 6 −k) with Hölder exponents 1/p0 + 1/p1 + 1/p2 +
mK/pK ≤1 (rounding p2 up to the smallest available convergent exponent in {2, 3, 4, 6, 8, 10, 12})


UNIFORM ALL-N ZERO-SEED MASS GAP ON 4D D4 SU(N) YANG–MILLS
11
gives
N3/2∥y1,F ∥L2 ≤
√
2 η2
0 +
6
X
k=1
min
p0,p1,pK DF (p0) GK(p1) ∆p2 K6−k
pK ,
√
N∥y1,rem∥L2 ≤Drem(2) B(2)
1,rem +
6
X
k=1
min
p0,p1,pK Drem(p0) GK(p1) ∆p2 K6−k
pK ,
√
N∥ybg∥∞≤
6
X
k=1
min
p1,pK GK(p1) ∆p2 K6−k
pK
 1
p1 + 1
p2 + mK
pK ≤1

.
Using XvZ1,F and y1,F , xF as pure L = 1 observables (tilted by tiltg1) and the remainder terms by
tiltrem,
√
N SDsame ≤tiltg1 (NZ1,F /√N0) + tiltrem G1,rem
Zbg,min dlo
,
√
N SDdiﬀ≤
tiltg1
 N3/2∥y1,F ∥L2
N0Zbg,min
+
√
N∥ybg∥∞NZ1,F
N0Z2
bg,min

+ tiltrem
 √
N∥y1,rem∥L2
Zbg,min
+
√
N∥ybg∥∞∥Z1,rem∥L2
Z2
bg,min

dlo
.
Finally, dividing by
p
λ1(µ) ·
√
N ≥√cgap N0 yields cs = (
√
N SDsame)/(√cgap N0) and cd =
(
√
N SDdiﬀ)/(√cgap N0), which enter Theorem 2.1 directly.
References
1. D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes in Mathe-
matics 1123 (1985), 177–206.
2. W. Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10,
2955–2964.
3. B. Collins, Moments and cumulants of polynomial random variables on unitary groups, the Itzykson–Zuber integral,
and free probability, International Mathematics Research Notices 2003 (2003), no. 17, 953–982.
4. P. Diaconis and M. Shahshahani, On the eigenvalues of random matrices, Journal of Applied Probability 31A
(1994), 49–62.
5. R. L. Dobrushin, The description of a random field by means of conditional probabilities and conditions of its
regularity, Theory of Probability and Its Applications 13 (1968), no. 2, 197–224.
6. R. L. Dobrushin and S. B. Shlosman, Constructive criterion for the uniqueness of Gibbs field, Statistical Physics
and Dynamical Systems (Kőszeg, 1984), Progress in Physics 10 (1985), 347–370.
7.
, Completely analytical interactions: constructive description, Journal of Statistical Physics 46 (1987),
no. 5–6, 983–1014.
8. J.-M. Drouffe and J.-B. Zuber, Strong coupling and mean field methods in lattice gauge theories, Physics Reports
102 (1983), no. 1–2, 1–119.
9. L. Gross, Logarithmic Sobolev inequalities, American Journal of Mathematics 97 (1975), no. 4, 1061–1083.
10. R. Holley and D. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, Journal of Statistical
Physics 46 (1987), no. 5–6, 1159–1194.
11. P. Menotti and E. Onofri, The action of SU(N) lattice gauge theory in terms of the heat kernel on the group
manifold, Nuclear Physics B 190 (1981), no. 2, 288–300.
12. K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2, 440–471.
