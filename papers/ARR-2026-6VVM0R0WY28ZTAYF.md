# Polynomial Subcritical Confinement, Sharp Linear k-Secant Pivot Geometry, Probabilistic k-Sum Sphere Lifting, and Exact Two-Sided Real-vs.-Complex Asymptotics for Quantum k-Antidistinguishability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6VVM0R0WY28ZTAYF/](https://airr.science/papers/ARR-2026-6VVM0R0WY28ZTAYF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6VVM0R0WY28ZTAYF/ARR-2026-6VVM0R0WY28ZTAYF-v1.pdf](https://airr.science/papers/ARR-2026-6VVM0R0WY28ZTAYF/ARR-2026-6VVM0R0WY28ZTAYF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6VVM0R0WY28ZTAYF` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Mathematical Physics, Discrete Geometry
- **Keywords:** quantum k-antidistinguishability, penalized exterior-volume confinement, polynomial subcritical ceiling, k-secant pivot geometry, Jensen sphere MGF, Erdos double alteration, real vs complex factor-2 duality, Renyi-2 purity identities, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.33/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266vvm0r0wy28ztayf.v1](https://n2t.net/ark:/77985/a1arr20266vvm0r0wy28ztayf.v1)

## How to Cite

> Lluis Eriksson (2026). Polynomial Subcritical Confinement, Sharp Linear k-Secant Pivot Geometry, Probabilistic k-Sum Sphere Lifting, and Exact Two-Sided Real-vs.-Complex Asymptotics for Quantum k-Antidistinguishability. AIRR.SCIENCE, ARR-2026-6VVM0R0WY28ZTAYF (v1). https://airr.science/papers/ARR-2026-6VVM0R0WY28ZTAYF/

```bibtex
@article{arr_2026_6vvm0r0wy28ztayf,
  author  = {Lluis Eriksson},
  title   = {{Polynomial Subcritical Confinement, Sharp Linear k-Secant Pivot Geometry, Probabilistic k-Sum Sphere Lifting, and Exact Two-Sided Real-vs.-Complex Asymptotics for Quantum k-Antidistinguishability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6VVM0R0WY28ZTAYF (v1)},
  url     = {https://airr.science/papers/ARR-2026-6VVM0R0WY28ZTAYF/},
}
```

## Abstract

For integers n > k >= 1 and F in {R, C}, let c_opt^F(n, k) denote the supremum of all thresholds c >= 0 such that every ensemble of n pure quantum states {|psi_i>}_{i=1}^n subset F^d (across all Hilbert-space dimensions d >= 1) with max_{i != j} |<psi_i|psi_j>| <= c is k-antidistinguishable. Prior work (ARR-2026-6CE92TMN2691MV84) proved unconditional convergence lim_{n->inf} c_opt^F(n, k) = 1 and the two-sided complex law 1 - c_opt^C(n, k) = Theta_k(1/ln n), but left an exponential-vs.-bounded k-gap between the greedy QR upper constant kappa_* 4^k k^3 and the Cauchy-Schwarz Woodbury lower constant C_CSW^C(k) <= 0.297553 (Open Problem 1), while omitting the matching real lower bound. We collapse both sides of this corridor via four self-contained theorems. First, we introduce a penalized exterior-volume pivot theorem: maximizing Phi_B(P):= B^{-|P|} vol_{|P|}(P) over |P| <= k' - 1 enforces simultaneous two-sided pivot height >= B and Auerbach-Cramer swap coefficients |gamma_b(j)| <= 1, eliminating QR backward-substitution blowup completely. This shatters the exponential confinement radius B(k) <= 2^k k^{3/2} down to the polynomial law B_poly(k) <= max_{1<=r<=k} (2k - 2r + 1) r^{3/2} <= (3*sqrt(30)/250)*(2k + 1)^{5/2} (B_poly(k)^2 <= (27/6250)*(2k + 1)^5 = O(k^5), yielding 24x tighter bounds at k = 3, 67.4x at k = 4, and 59,932x at k = 10), while pinning the rank-1 (k - 1)-pivot k-secant radius within a factor < 2: k <= R_pivot(k) <= 2k - 1 for all k >= 1. Second, via radial-Gaussian factorization, Gautschi's log-convexity floor (c_{D,C}^2 >= 1 - 1/(2D)), and a two-line convex-Jensen sphere-MGF inequality (zero Gaussian approximation), we pair harmonic-mean Woodbury lifting with Erdos double alteration on 3n Haar-random states to prove liminf (ln n)(1 - c_opt^C(n, k)) >= C_KSW,alt2^C(k):= sup_{t>1} (k/(k-1)) * ((t - 1 - ln t)/t) * (1 - sqrt(1 - exp(-(t - 1 - ln t)/(k-1)))), which overtakes C_CSW^C(k) at k = 11, shatters the entire deterministic ceiling C_CSW^C(inf) = 0.297553 at k = 13, and converges to 1 as k -> inf (+236% over C_CSW^C(inf)). Third, we prove an exact zero-Gamma real spherical-cap tail mu_{S^{D-1}}(|<v, w>| >= rho) <= (1/rho)*(1 - rho^2)^{(D-1)/2} (for all D >= 2), establishing the complete two-sided real asymptotic law 1 - c_opt^R(n, k) = Theta_k(1/ln n) for every fixed k >= 1 with an exact universal 2x complex-over-real ratio across both deterministic CSW and probabilistic KSW lower bounds (C^C(k) = 2 C^R(k)). Fourth, we prove exact universal Renyi-2 purity identities across all equiangular cones (Tr(rho_eq(n,k)^2) - 1/(k+1) = k(n-k-1)(n-k-2)/(n(n-1)(k+1)) >= 0, saturating 1/(k+1) iff n = k + 2 despite lambda_max(rho) = 2/(k+2) > 1/(k+1)) and all balanced tight spherical-code Woodbury lifts (via 4[(k+1)(D^3+k^2) - D(D+k)^2] = k[(2k-D)^2 + D^2(4D-9) + 4k], strictly > 1/(k+1) for all k >= 2). Verified in 30 constructive zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q checks (C01-C16), and 69 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-6VVM0R0WY28ZTAYF v1 [Quantum Information] 7 Dec 2026

Polynomial Subcritical Confinement, Sharp Linear
k-Secant Pivot Geometry,
Probabilistic k-Sum Sphere Lifting, and Exact
Two-Sided Real-vs.-Complex
Asymptotics for Quantum k-Antidistinguishability
Lluis Eriksson
Independent Researcher, Östersund, Sweden
Repository: https://github.com/lluiseriksson/quantum-k-polynomial-confinement

December 7, 2026

Abstract
For integers n > k ≥ 1 and F ∈ {R, C}, let cFopt (n, k) denote the supremum of all thresholds
c ≥ 0 such that every ensemble of n pure quantum states {|ψi ⟩}ni=1 ⊂ Fd (across all Hilbertspace dimensions d ≥ 1) with maxi̸=j |⟨ψi |ψj ⟩| ≤ c is k-antidistinguishable. Prior work
(ARR-2026-6CE92TMN2691MV84) proved unconditional convergence limn→∞ cFopt (n, k) = 1 and
the two-sided complex law 1 − cC
opt (n, k) = Θk (1/ ln n), but left an exponential-vs.-bounded
k-gap between the greedy QR upper constant κ∗ 4k k 3 and the Cauchy–Schwarz Woodbury
C
lower constant CCSW
(k) ≤ 0.297553 (Open Problem 1), while omitting the matching real lower
bound. We collapse both sides of this corridor via four self-contained theorems. First, we
introduce a penalized exterior-volume pivot theorem: maximizing ΦB (P ) := B −|P | vol|P | (P )
over |P | ≤ k ′ − 1 enforces simultaneous two-sided pivot height ≥ B and Auerbach–Cramer
swap coefficients |γb (j)| ≤ 1, eliminating QR backward-substitution blowup completely. This
shatters the exponential confinement radius
B(k) ≤ 2k k 3/2 down to the polynomial law
√
3 30
27
3/2
Bpoly (k) ≤ max1≤r≤k (2k − 2r + 1)r
≤ 250 (2k + 1)5/2 (Bpoly (k)2 ≤ 6250
(2k + 1)5 = O(k 5 ),
yielding 24× tighter bounds at k = 3, 67.4× at k = 4, and 59,932× at k = 10), while pinning
the rank-1 (k − 1)-pivot k-secant radius within a factor < 2: k ≤ Rpivot (k) ≤ 2k − 1 for
all k ≥ 1. Second, via radial-Gaussian factorization, Gautschi’s log-convexity floor (c2D,C ≥
1
1 − 2D
), and a two-line convex-Jensen sphere-MGF inequality (zero Gaussian approximation),
we pair harmonic-mean Woodbury lifting with Erdős double alteration on 3n Haar-random
k t−1−ln t
C
states to prove lim inf n→∞ (ln n)(1 − cC
(1 −
opt (n, k)) ≥ CKSW,alt2 (k) := supt>1 k−1
t
√
C
1 − e−(t−1−ln t)/(k−1) ), which overtakes CCSW (k) at k = 11, shatters the entire deterministic
C
C
ceiling CCSW
(∞) = 0.297553 at k = 13, and converges to 1 as k → ∞ (+236% over CCSW
(∞)).
Third, we prove an exact zero-Gamma real spherical-cap tail µS D−1 (|⟨v, w⟩| ≥ ρ) ≤ ρ1 (1 −
ρ2 )(D−1)/2 (∀D ≥ 2), establishing the complete two-sided real asymptotic law 1 − cR
opt (n, k) =
Θk (1/ ln n) for every fixed k ≥ 1 with an exact universal 2× complex-over-real ratio across both
deterministic CSW and probabilistic KSW lower bounds (C C (k) = 2 C R (k)). Fourth, we prove
1
exact universal Rényi-2 purity identities across all equiangular cones (Tr(ρeq (n, k)2 ) − k+1
=
k(n−k−1)(n−k−2)
1
2
1
≥ 0, saturating k+1
if and only if n = k + 2 despite λmax (ρ) = k+2
> k+1
)
n(n−1)(k+1)

and all balanced tight spherical-code Woodbury lifts (via the exact sum-of-squares identity
4[(k + 1)(D3 + k 2 ) − D(D + k)2 ] = k[(2k − D)2 + D2 (4D − 9) + 4k]). Verified in 30 constructive
zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q
checks (C01--C16), and 69 adversarial pytest checks.

1


1

Introduction and Main Results

A finite ensemble of n pure quantum states {|ψi ⟩}ni=1 ⊂ Fd (F ∈ {R,P
C}) is k-antidistinguishable
(1 ≤ k ≤ n − 1) if there exists a POVM {MS }S∈([n]) (MS ⪰ 0,
|S|=k MS = Id ) such that
k

⟨ψi |MS |ψi ⟩ = 0 for every i ∈ S, ruling out k states simultaneously [1, 2, 3, 4]. The dimension-free
optimal overlap threshold is
n
o
cFopt (n, k) := inf sup c ≥ 0 : ∀ unit {|ψi ⟩}ni=1 ⊂ Fd , max |⟨ψi |ψj ⟩| ≤ c =⇒ {|ψi ⟩} is k-anti .
d≥1

i̸=j

In companion work [7, 8], the logarithmic phase transition along k − 1 = γ ln n and unconditional
subcritical convergence limn→∞ cFopt (n, k) = 1 for every fixed k ≥ 1 were established, together with
the two-sided complex asymptotic law


C
C
2
CCSW
(k) ≤ lim inf (ln n) 1 − cC
(1)
opt (n, k) ≤ lim sup (ln n) 1 − copt (n, k) ≤ κ∗ B(k) ,
n→∞

n→∞

C
where κ∗ ∈ (5.28822, 5.28823) minimizes 4(1 + t−2 ) ln(1 + t) over t > 0, and CCSW
(k) ∈
k(1−ρ)
1
[0.206833, 0.297553] maximizes 1+(k−1)ρ ln 1−ρ2 over ρ ∈ (0, 1). However, [8] left three sharp
structural gaps:

(i) Exponential Upper Blowup (Open Problem 1 of [8]): Greedy QR backward substitution
forced B(k) ≤ 2k k 3/2 , so the upper constant κ∗ B(k)2 ≤ κ∗ 4k k 3 grew exponentially in k.
(ii) Plateaued Lower Constant and Missing Real Lower Law: Worst-case pairwise Cauchy–
C
Schwarz bounded 1⊤
k GS 1k ≤ k(1 + (k − 1)ρ), freezing CCSW (k) < 0.297554 as k → ∞, and
omitted the matching Ωk (1/ ln n) lower bound for real ensembles cR
opt (n, k).
(iii) Canonical Purity Landscape (Open Problem 2 of [8]): Whereas diagonal trace
1
averaging alone drops below k+1
for k ≥ 2, the exact purity structure of all canonical
non-k-antidistinguishable families remained uncharacterized.
We resolve all three issues via four self-contained theorems. Throughout, for a non-kantidistinguishable ensemble {|ψi ⟩}ni=1 ⊂ Cd with normalized dual witness Z = Z+ ⊕ (−|Z− |)
(rank(Z+ ) = r ∈ {1, . . . , k}, eigenvalues λ1 ≥ · · · ≥ λr > 0 summing to 1, |Z− | = diag(t1 , . . . , tm ) ≻
P
⃗ := Z −1/2 ui ∈
0 with m
+
b=1 tb < 1, |ψi ⟩ = ui ⊕ vi ), we recall the whitened coordinates ũi = (αi , βi )P
r−1
C ⊕ Cr−1 ,√ṽi := |Z− |−1/2 vi ∈ Cm , and Stage-1
Cramer-reduced
vectors
α̂
:=
α
−
j
j
a=1 ca (j)αpa
P
(|α̂j | ≤ r/ λ1 ≤ r3/2 =: M ), v̂j := ṽj − r−1
c
(j)ṽ
on
[n]
\
P
(|P
|
=
r
−
1),
satisfying
for
pa
1
1
a=1 a
′
every k := k − r + 1 subset Q ⊂ [n] \ P1 [8]:
′

∃ c ∈ Ck :

X

cj α̂j = 1

and

X
j∈Q

j∈Q

≤ 1.

cj v̂j

(2)

2

Theorem 1 (Penalized Exterior-Volume Confinement, Polynomial O(k 5 ) Ceiling, and Exact Linear
k-Secant Pivot Law).
(a) Universal Penalized Exterior-Volume Pivot Lemma: Let {v̂1 , . . . , v̂N } be any finite
family in a complex Hilbert space H, let smax ∈ Z≥0 , and let B > 0. Define the penalized
exterior-volume functional
q

ΦB (P ) := B −|P | vol|P | (P ) = B −|P | det [⟨v̂p |v̂q ⟩]p,q∈P
(ΦB (∅) := 1),
(3)
and let P ∗ = {q1 , . . . , qs } ⊆ [N ] maximize ΦB (P ) over all subsets of size 0 ≤ |P | ≤ smax , with
E := span{v̂q : q ∈ P ∗ }. Then simultaneously:

2


(all)
(i) Two-sided pivot height: For
every b ∈ {1, . . . , s}, hb := dist v̂qb , span(P ∗ \ {qb }) ≥ B;
P
hence any d ∈ Cs with ∥ sb=1 db v̂qb ∥2 ≤ 1 satisfies max1≤b≤s |db | ≤ 1/B.
(ii) Early-stop confinement: If s < smax , then ∥ΠE ⊥ v̂j ∥2 ≤ B for every j ∈ [N ].
P max
(iii) Auerbach–Cramer swap bound: If s = smax , then the expansion ΠE v̂j = sb=1
γb (j)v̂qb
obeys maxb |γb (j)| ≤ 1 for every j ∈ [N ].
(b) Polynomial Confinement Radius Bpoly (k) = O(k 5/2 ) and Exact Rank-1 Pivot Law:
Applying part (a) to (2) with smax = k ′ − 1 = k − r and the exact fixed-point threshold
B = (2k ′ − 1)M yields the confinement decomposition |ψj ⟩ = gj + yj (gj ∈ BW (0, 1 + Br,k ),
dimC (W ) ≤ r + k − 1 ≤ 2k − 1, yj ∈ Br,k ET ) with
Br,k ≤ (2k − 2r + 1) r3/2

(∀ 1 ≤ r ≤ k),

(4)

and hence the unconditional polynomial radius across all dual positive ranks 1 ≤ r ≤ k:
Bpoly (k)2 := max (2k − 2r + 1)2 r3 ≤
1≤r≤k

27
(2k + 1)5 = O(k 5 )
6250

(5)

√
(with sharp B(1) = 1, B(2) = 2 2 [8], Bpoly (3)2 = 72, Bpoly (4)2 = 243, and Bpoly (10)2 =
17,496, shattering 4k k 3 by 24×, 67.4×, and 59,932×, respectively). Moreover, for the rank-1
k-secant ball problem (dist(0, aff C (S)) ≤ 1 for every k-subset S of a finite set X ⊂ H), the
optimal pivot-span radius Rpivot (k) := supX min|P |≤k−1 maxw∈X dist(w, span(P )) satisfies the
exact factor-< 2 linear law
k ≤ Rpivot (k) ≤ 2k − 1

(∀ k ≥ 1).

(6)

(c) Polynomial Subcritical Asymptotic Ceiling: For every fixed k ≥ 1,
lim sup (ln n) 1 − cC
opt (n, k)
n→∞


≤ κ∗ Bpoly (k)2 ≤

27κ∗
(2k + 1)5 = O(k 5 ),
6250

(7)

tightening the explicit subcritical ceiling from 9,139 to 380.76 at k = 3 and from 86,643 to
1,285.05 at k = 4.
Theorem 2 (Exact Convex-Jensen Sphere-MGF Inequality and Erdős Double-Alteration k-Sum
Woodbury Lifting).
(a) Exact Non-Asymptotic Convex-Jensen Sphere-MGF Tail: Let |v1 ⟩, . . . , |vk ⟩ be i.i.d.
Haar-uniform unit vectors on S 2D−1 ⊂ CD (respectively v1 , . . . , vk i.i.d. uniform on S D−1 ⊂
RD ). Define h(t) := t − 1 − ln t > 0 for t > 1. Then for every D ≥ 1, every k ≥ 1, and every
t > 1, with zero Gaussian approximation:


2
k
X
D
1
t 
≥
PC  √
|vi ⟩
≤ t e1−t
= e−D h(t) ,
(8)
1
1 − 2D
k i=1
2


2
k
X
D/2
D
1
t 
vi
≥
(D ≥ 2).
(9)
PR  √
≤ t e1−t
= e− 2 h(t)
1
1− D
k i=1
2

C
(b) Harmonic-Mean Woodbury Lifting and CKSW,alt2
(k) → 1: For every fixed integer
P
−1
−1 ≤ 1 ∥
2
k ≥ 2, combining the harmonic-mean Woodbury bound (1⊤
i∈S |vi ⟩∥2 with
k GS 1 k )
k2
2D−1
simultaneous Erdős double alteration on N = 3n Haar-random vectors on S
yields
!
q
h(t)

k
h(t)
− k−1
C
C
lim inf (ln n) 1 − copt (n, k) ≥ CKSW,alt2 (k) := sup
·
1− 1−e
. (10)
n→∞
t
t>1 k − 1

3


Figure 1: Polynomial confinement collapse (Theorem 1). (a) Squared ellipsoid radius Bpoly (k)2 ≤
27
5
k 3
6250 (2k + 1) vs. prior QR bound 4 k , achieving 24× compression at k = 3, 67.4× at k = 4,
and 59,932× at k = 10. (b) Exact factor-< 2 linear pinning k ≤ Rpivot (k) ≤ 2k − 1 for rank-1
(k − 1)-pivot k-secant confinement vs. 2k .
C
C
In particular, CKSW,alt2
(k) overtakes CCSW
(k) at k = 11 (> 0.282 > 0.2819), shatters the
C
entire deterministic ceiling CCSW (∞) = 0.297553 at k = 13 (> 0.298), exceeds 0.510 at k = 100
and 0.719 at k = 1,000, and satisfies

C
C
lim CKSW,alt2
(k) = 1
+236% over CCSW
(∞) ,
(11)
k→∞


C
with explicit asymptotic rate 1 − CKSW,alt2
(k) = O k −1/3 (ln k)1/3 .
Theorem 3 (Exact Zero-Gamma Real Cap Bound, Complete Real Θk (1/ ln n) Law, and Universal
Factor-2 Duality).
(a) Exact Zero-Gamma Real Spherical-Cap Survival Tail: Under normalized surface
measure µS D−1 on S D−1 ⊂ RD , for every integer D ≥ 2 and every ρ ∈ (0, 1),

D−1
1
µS D−1 {v ∈ S D−1 : |⟨v, w⟩| ≥ ρ} ≤ (1 − ρ2 ) 2 .
ρ

(12)

(b) Complete Two-Sided Real Subcritical Law and Universal Factor-2 Ratio: For every
fixed integer k ≥ 1, real ensembles obey the exact two-sided asymptotic law


R
R
max CCSW
(k), CKSW,alt2
(k) ≤ lim inf (ln n) 1 − cR
(n, k)
opt
n→∞

(13)
2
≤ lim sup (ln n) 1 − cR
opt (n, k) ≤ κ∗ Bpoly (k) ,
n→∞

R
with CKSW,alt2
(1) := 0, where both real lower constants satisfy the exact universal factor-2
duality

1 C
k→∞ 1
CKSW,alt2 (k) −−−→ .
2
2
(14)
In particular, 1 − cR
(n,
k)
=
Θ
(1/
ln
n)
unconditionally
for
every
fixed
k
≥
1.
k
opt
R
CCSW
(k) =

1 C
C
(k) ∈ [0.1034, 0.1488),
2 CSW

R
CKSW,alt2
(k) =

Theorem 4 (Exact Universal Rényi-2
Purity Identities Across Equiangular and Balanced Tight
P
Woodbury Families). Let ρ = n1 ni=1 |ψi ⟩⟨ψi | denote the average ensemble state.
4


Figure 2: Probabilistic k-sum lifting and real-vs.-complex duality (Theorems 2 and 3). (a) Erdős
C
C
double alteration CKSW,alt2
(k) vs. single alteration, union bound, and deterministic CCSW
(k) ≤
C
0.2976, breaking CCSW (∞) at k = 13 and converging to 1. (b) Exact universal factor-2 ratio
C C (k) = 2 C R (k) across both lower-bound families.
(a) Exact Equiangular Boundary Purity Identity: For every k ≥ 1 and every n ≥ k + 2,
the real equiangular boundary ensemble Geq = (1 − ceq )In + ceq Jn at ceq = n−k−1
n−1 satisfies the
exact rational identity

Tr ρeq (n, k)2 −

k (n − k − 1)(n − k − 2)
1
=
≥ 0,
k+1
n(n − 1)(k + 1)

(15)

1
with equality if and only if n = k + 2. At n = k + 2, Tr(ρ2eq ) = k+1
identically for all k ≥ 1
2
1
while λmax (ρeq ) = k+2 > k+1 strictly exceeds the Cauchy–Binet spectral threshold, so every
1
non-k-antidistinguishable equiangular ensemble (c > ceq ) strictly obeys Tr(ρ2 ) > k+1
.

(b) Exact Sum-of-Squares Purity Floor for All Balanced Tight Spherical-Code
P Woodn
2D−1 ⊂ CD be any balanced tight spherical code ( 1
bury
Lifts:
Let
{v
}
⊂
S
vi = 0,
i
i=1
n
1 P
1
D+1 at
|v
⟩⟨v
|
=
I
)
with
max
Re⟨v
|v
⟩
≤
ρ
∈
[0,
1),
lifted
to
|ψ
⟩
=
a|0⟩
+
b|v
⟩
∈
C
i
i
i j
i
i
i̸=j
n
D D
k
the Woodbury threshold b2 ≤ k+D(1+(k−1)ρ)
(a2 = 1 − b2 ). At ρ = 0 (cross-polytopes n = 2D),
the purity excess obeys the exact all-(D, k) sum-of-squares factorization
h
i
h
i
3
2
2
2
2
4 (k + 1)(D + k ) − D(D + k) = k (2k − D) + D (4D − 9) + 4k ,
(16)
1
forcing Tr(ρ2 ) ≥ k+1
for all D ≥ 1, k ≥ 1, ρ ∈ [0, 1), with equality if and only if k = 1,
1
1
2
D ∈ {1, 2}, and b = D+1
(independently of ρ ∈ [0, 1)), and strict inequality Tr(ρ2 ) > k+1
for
C
C
C
C
C
every k ≥ 2 and every D ≥ 1 (including D4 , E8 , K12 , BW16 , and Leech Λ24 ). Furthermore, any
1
hypothetical counterexample to the Master Rényi-2 Purity Conjecture (Tr(ρ2 ) ≤ k+1
=⇒ k1
2
antidistinguishable) at k ≥ 2 must have rank d ≥ k + 2 and λmax (ρ) > k+1 ≥ Tr(ρ ).

2

Proof of Theorem 1: Penalized Exterior-Volume Confinement

Proof of Theorem 1. (a) Penalized exterior-volume pivot lemma. Because [N ] is finite, the
maximum of ΦB (P ) over {P ⊆ [N ] : 0 ≤ |P | ≤ smax } is attained at some P ∗ = {q1 , . . . , qs } with
ΦB (P ∗ ) ≥ ΦB (∅) = 1 > 0; in particular the vectors {v̂qb }sb=1 are linearly independent (if s ≥ 1).
For any linearly independent tuple P and any vector w ∈ H, the Gram determinant obeys the
exact base-times-height factorization vol|P |+1 (P ∪ {w}) = vol|P | (P ) · dist(w, span(P )).
5


C
Table 1: Collapse of the subcritical corridor U (k)/L(k) from [8] (exponential QR κ∗ 4k k 3 /CCSW
)
2
to Theorems 1–2 (polynomial penalized-volume κ∗ Bpoly (k) /Lnew (k) with Lnew (k) :=
C
C
C
max(CCSW
, CKSW,alt2
), surpassing CCSW
(∞) = 0.297553 at k = 13), certified in C02, C04, C06,
√
2
C13. At k = 2, (5) gives Bpoly (2) = 9 (r = 1); substituting the sharp rank-1 bound B1,2 = 5
from [8] lowers k = 2 further to B(2)2 = 8 (16.0× gain, κ∗ B(2)2 < 42.31).

k

Prior 4k k3

Bpoly (k)2

2
128
3
1,728
4
16,384
6
884,736
10 1.049 × 109
13 1.474 × 1011
20 8.796 × 1015

Upper Gain

C
CCSW
(k) Lnew (k)

9
14.2×
72
24.0×
243
67.4×
1,600
553.0×
17,496
59,932×
61,952 2.38 × 106 ×
499,392 1.76 × 1010 ×

0.2379
0.2526
0.2614
0.2718
0.2806
0.2842
0.2885

2
κ∗ Bpoly

Total Collapse

0.2379
47.60
14.2×
0.2526
380.76
24.0×
0.2614 1,285.05
67.4×
0.2718 8,461.17
553.0×
0.2806
92,523
59,932×
0.2996 3.28 × 105 2.51 × 106 ×
0.3424 2.64 × 106 2.09 × 1010 ×

(i) Two-sided pivot height: For every b ∈ {1, . . . , s}, removing qb from P ∗ leaves a valid subset
of size s − 1 ≤ smax , so optimality ΦB (P ∗ \ {qb }) ≤ ΦB (P ∗ ) reads
B −(s−1) vols−1 P ∗ \ {qb }


(all)

≤ B −s vols (P ∗ ) ⇐⇒ hb

=

vols (P ∗ )
≥ B.
vols−1 (P ∗ \ {qb })
(all)

∗
Let ub ∈ E be the unique
Psunit vector orthogonal to span(P \ {qb }) with ⟨ub |v̂qb ⟩ = hb ≥ B. For
s
any d ∈ C satisfying ∥ a=1 da v̂qa ∥2 ≤ 1, taking the inner product with ub annihilates every a ̸= b
P
(all)
(all)
and yields hb |db | = |⟨ub | sa=1 da v̂qa ⟩| ≤ ∥ub ∥2 · 1 = 1, whence |db | ≤ 1/hb ≤ 1/B.
∗
∗
(ii) Early-stop confinement (s < smax ): For every j ∈ [N ] \ P , P ∪ {j} has size s + 1 ≤ smax ,
so ΦB (P ∗ ∪{j}) ≤ ΦB (P ∗ ) gives B −(s+1) vols (P ∗ ) ∥ΠE ⊥ v̂j ∥2 ≤ B −s vols (P ∗ ), hence ∥ΠE ⊥ v̂j ∥2 ≤ B
(and 0 ≤ B for j ∈ P ∗ ). Note that if s = 0 (possible when smax ≥ 1), this simply reads ∥v̂j ∥2 ≤ B
for all j ∈ [N ].
(iii) Auerbach–Cramer swap
(s = smax ): For every j ∈ [N ] and every b ∈ {1, . . . , s},
Pbound
s
∗
write v̂j = ΠE v̂j + ΠE ⊥ v̂j =
γ
(j)v̂
qa + ΠE ⊥ v̂j . If j ∈ P , then γb (j) = δj,qb ∈ {0, 1}
a=1 a
immediately. If j ∈ [N ] \ P ∗ , then replacing qb by j preserves cardinality |P ∗ | = s, so swap
optimality vols (P ∗ \ {qb } ∪ {j}) ≤ vols (P ∗ ) holds. Letting Fb := span(P ∗ \ {qb }) ⊂ E, we have
ΠE ⊥ v̂j ⊥ E ⊇ Fb and ΠF ⊥ (ΠE v̂j ) = γb (j) ΠF ⊥ v̂qb ∈ E, so by Pythagoras in Fb⊥ ,
b

(all)

|γb (j)| hb

b

=

ΠF ⊥ (ΠE v̂j ) 2 ≤

ΠF ⊥ v̂j 2
b

∗
vols P \ {qb } ∪ {j}
vols (P ∗ )
 ≤
 = h(all)
.
=
b
∗
∗
vols−1 P \ {qb }
vols−1 P \ {qb }
b

(all)

Dividing by hb ≥ B > 0 yields |γb (j)| ≤ 1 identically!
(b)–(c) Polynomial radius Bpoly (k), rank-1 pivot law, and asymptotic ceiling. Apply
part (a) to {v̂j }j∈[n]\P1 with smax = k ′ − 1 = k − r and B := (2k ′ − 1)M , where M = r3/2
√
(|α̂j | ≤ r/ λ1 ≤ M ). If s < k ′ − 1, part (a)(ii) immediately yields ∥ΠE ⊥ v̂j ∥2 ≤ B for all
∗
j ∈ [n] \ P1 . If s = k ′ − 1, fix any j ∈ [n] \ (P
k ′ -subset Q := P ∗ ∪ {j}:
1 ∪ P ) and apply (2) to the P
P
′
s
there exists c = (c1 , . . . , cs , cj ) ∈ Ck with b=1 cb α̂qb + cj α̂j = 1 and ∥ sb=1 cb v̂qb + cj v̂j ∥2 ≤ 1.
Projecting
onto E ⊥ gives |cj | ∥ΠE ⊥ v̂j ∥2 ≤ 1. Projecting onto E with db := cb + cj γb (j) gives
Ps
∥ b=1 db v̂qb ∥2 ≤ 1, so part (a)(i) gives |db | ≤ 1/B for every b = 1, . . . , s, while part (a)(iii) gives
|γb (j)| ≤ 1. Substituting cb = db − cj γb (j) yields
!
s
s
X
X
1 =
db α̂qb + cj α̂j −
γb (j)α̂qb .
b=1

Hence

Ps

b=1 db α̂qb

′

b=1

′

k −1
≤ (k −1)M
= 2k
′ −1 and α̂j −
B

6

Ps

b=1 γb (j)α̂qb

≤ (1 + s)M = k ′ M , so by the


′

′

k −1
k
exact fixed-point identity 1 − 2k
′ −1 = 2k ′ −1 (Lean Theorem 1, C14),

|cj | ≥

k ′ /(2k ′ − 1)
1
1
1
=
=
=⇒ ∥ΠE ⊥ v̂j ∥2 ≤
≤ B = (2k − 2r + 1) r3/2 .
′
′
kM
(2k − 1)M
B
|cj |

Setting W := span({e1 , . . . , er } ∪ {vi : i ∈ P1 ∪ P ∗ }) (dimC (W ) ≤ r + (r − 1) + (k − r) =
r + k − 1 ≤ 2k − 1, Lean Theorem 8), yj := 0 for j ∈ P1 , yj := |Z− |1/2 (ΠE ⊥ v̂j ) for j ∈
/ P1 , and
gj := |ψj ⟩ − yj ∈ W gives (4). For the uniform polynomial ceiling (5), put u := 2k − 2r + 1 ≥ 1 and
v := 2r ≥ 2 (so u + v = 2k + 1); the exact degree-5 factorization (Lean Theorems 3 and 5, C02)

108(u + v)5 − 3125 u2 v 3 = (3u − 2v)2 12u3 + 76u2 v + 216uv 2 + 27v 3 ≥ 0
divides by 4 to yield 6250 (2k − 2r + 1)2 r3 ≤ 27(2k + 1)5 for all 1 ≤ r ≤ k. Feeding the resulting
decomposition |ψj ⟩ = gj + yj (yj ∈ Bpoly (k)ET ) directly into the Gamma-free Pythagoras-split
truncated AM–GM ellipsoid convolution of [8] yields (7) immediately (with κ∗ ∈ (5.28822, 5.28823)
re-certified in C04).
For the rank-1 pivot-span law (6), the upper bound Rpivot (k) ≤ 2k − 1 follows directly from
part (a) with M = 1, αi = 1 (since E = span(P ∗ ) with |P ∗ | ≤ k − 1). For the lower bound
Rpivot (k) ≥ k (k ≥ 2; k = 1 is trivial with w1 = e1 ), take X = {w1 , . . . , wk } ⊂ Rk with wa := M ea
(1 ≤ a ≤ k − 1) and wk := (−M, . . . , −M, y)⊤ , where 0 < y < k and M 2 > k − 1. Their Gram
matrix G has Ga,a = M 2 , Ga,k = −M 2 (a < k), and Gk,k = (k − 1)M 2 + y 2 . Direct substitution
verifies that Gc = 1k is solved identically by ck = k/y 2 and ca = 1/M 2 + k/y 2 (a < k, C03), giving
dist 0, aff C (X)

−2

−1
= 1⊤
k G 1k =

k − 1 k2
+ 2 ≥ 1
M2
y

for every y ≤ k (Lean Theorem 6). Now check every pivot subset P ⊂ X of size |P | ≤ k − 1: clearly
taking |P | = k − 1 minimizes maxw∈X dist(w, span(P )). If P = {w1 , . . . , wk−1 }, then span(P ) = e⊥
k
and dist(wk , span(P )) = y. If P = X \ {wb } for any 1 ≤ b ≤ k − 1, then the vector ν := eb + M
y ek
satisfies ⟨ν, wa ⟩ = 0 for all a ∈ {1, . . . , k − 1} \ {b} and ⟨ν, wk ⟩ = −M + y(M/y) = 0, so ν/∥ν∥2 is
the unit normal to span(P ) and
dist wb , span(P )


=

|⟨ν, M eb ⟩|
M
y
M →∞
= p
= p
−−−−→ y.
2
2
2
2
∥ν∥2
1 + M /y
1 + y /M

Letting M → ∞ and y ↑ k proves Rpivot (k) ≥ k, pinning k ≤ Rpivot (k) ≤ 2k − 1 (Lean Theorem 7).

3

Proof of Theorems 2 and 3: Jensen Sphere-MGF, Double Alteration, and Real-vs.-Complex Duality

Proof of Theorem 2. (a) Exact Convex-Jensen Sphere-MGF Inequality. Draw i.i.d. standard
1
complex Gaussian vectors g1 , . . . , gk ∼ CN (0, D
ID ), written in polar form gi = Ri |vi ⟩ where
Ri := ∥gi ∥2 and |vi ⟩ := gi /∥gi ∥2 are mutually independent and |vi ⟩ is Haar-uniform on S 2D−1 .
√
Since 2DRi2 ∼ χ22D , we have cD,C := E[Ri ] = Γ(D+1/2)
. By log-convexity of the Gamma function
D Γ(D)
1
(Γ(D)2 ≤ Γ(D − 12 )Γ(D + 12 ) = D−1/2
Γ(D + 12 )2 ), we obtain the exact Gautschi floor c2D,C ≥
D−1/2
1
= 1 − 2D
(C05, Lean Theorem 9).
D

For any λ ∈ (0, 1), the function w 7→ exp(λD∥w∥22 ) is convex on CD (as the composition of the
convex norm-squared map with the convex increasing exponential). Conditioning on {|vi ⟩}ki=1 and
applying Jensen’s inequality over the independent radii {Ri }ki=1 , then taking expectations over

7


{|vi ⟩}ki=1 , gives


Ev expλD c2D,C




"
# 2 
2
k
k
X
X
1
1

√
|vi ⟩  = Ev expλD ER √
Ri |vi ⟩
k i=1
k i=1
2
2



2
k
1 X
gi  = (1 − λ)−D ,
≤ Ev,R expλD √
k i=1
2

because √1k

Pk

1
i=1 gi ∼ CN (0, D ID ) identically has squared norm distributed as Gamma(D, D)! By
1
Markov’s inequality with the optimal parameter λ := 1 − 1/t ∈ (0, 1) (t > 1) and c2D,C ≥ 1 − 2D
,



k

1 X
PC  √
|vi ⟩
k i=1

2




2
k
X
t 
1
≥
≤ PC c2D,C √
|vi ⟩ ≥ t
1
1 − 2D
k i=1
2
2
D
−λDt
−D
≤ e
(1 − λ)
= t e1−t ,
2

1
1
≥ D−1
proving (8). Over RD , taking gi ∼ N (0, D
ID ) gives DRi2 ∼ χ2D , c2D,R = 2Γ((D+1)/2)
D = 1− D
DΓ(D/2)2
D+1
2
D+1 2
λD
2
(by Γ(D/2)2 ≤ Γ( D−1
2 )Γ( 2 ) = D−1 Γ( 2 ) , Lean Theorem 10), and E[exp( 2 ∥w∥2 )] = (1 −
λ)−D/2 , yielding (9).
(b) Harmonic-mean Woodbury lifting and Erdős double alteration. For any unit
vectors {|vi ⟩}ni=1 ⊂ S 2D−1 lifted to |ψi ⟩ = a|0⟩ + b|vi ⟩ ∈ CD+1 (a2 + b2 = 1), the exact Woodbury
criterion of [8] certifies non-k-antidistinguishability (via Z = diag(λ, −t0 ID ) as t0 ↓ 0+ ) whenever
2
−1
a2 1⊤
k (t0 Ik + b GS ) 1k > D for every k-subset S. By Cauchy–Schwarz on the Hermitian positive
definite matrix MS := t0 Ik + b2 GS ,
−1
1⊤
k M S 1k ≥

k2
k2
=
P
2
1⊤
kt0 + b2
k M S 1k
i∈S |vi ⟩ 2

(Lean Theorem 11). Hence if max|S|=k ∥ √1k
antidistinguishability for every

2
+
i∈S |vi ⟩∥2 ≤ Λ, then letting t0 ↓ 0 certifies non-k-

P

b2 <

k
.
k +DΛ

(17)

h(t)
1
Fix any integer k ≥ 2 and any t > 1. Define ρ ∈ (0, 1) by ln 1−ρ
2 = k−1 , i.e., ρ =
p
1 − e−h(t)/(k−1) , and for every n ≥ 1 set
&
'

(k − 1) ln n + max ln(3k+1 /k!), (k − 1) ln(27/2)
(k − 1) ln n
D :=
+2 =
1 + o(1) .
h(t)
h(t)

Draw N = 3n i.i.d. Haar-uniform vectors |v1 ⟩, . . . , |v3n ⟩ ∈ S 2D−1 , and define the two bad collections:


n
o
[3n]
B2 := {i, j} ∈
: |⟨vi |vj ⟩| ≥ ρ ,
2


2



X
[3n]
t 
1
√
Bk := S ∈
:
|vi ⟩ ≥
1 .

k
1 − 2D
k i∈S
2

By the exact Beta(1, D − 1) projective-tube probability (1 − ρ2 )D−1 and our choice of D (which
h(t)
1
27
gives (D − 1)h(t) > (k − 1) ln n + (k − 1) ln( 27
2 ), hence (D − 1) ln 1−ρ2 = (D − 1) k−1 > ln( 2 n) for
all k ≥ 2, n ≥ 1),
 


3n
9
2
n
E |B2 | =
(1 − ρ2 )D−1 < n2 ·
= .
2
2
27n
3
8


Simultaneously, by part (a) (8) and Dh(t) > (D − 1)h(t) > (k − 1) ln n + ln(3k+1 /k!),
 


3n −Dh(t)
(3n)k
n
k!
E |Bk | ≤
e
<
· k+1 k−1 = .
k
k!
3
3 n
By Markov’s inequality, P(|B2 | > n) < 31 and P(|Bk | > n) < 13 , so with probability strictly greater
than 1− 31 − 13 = 13 > 0, both |B2 | ≤ n and |Bk | ≤ n hold simultaneously (C15). Deleting one endpoint
from every bad pair in B2 and one vertex from every bad k-subset in Bk leaves at least 3n−n−n = n
vectors (Lean Theorem 12) with zero bad pairs and zero bad k-subsets! Taking n surviving vectors
t
and lifting via (17) at Λ = 1−1/(2D)
= t(1 + o(1)) gives |⟨ψi |ψj ⟩| ≤ a2 + b2 ρ = 1 − b2 (1 − ρ), whence
!
q
h(t)


k(1 − ρ)
k
h(t)
− k−1
C
1− 1−e
(ln n) 1 − copt (n, k) ≥ (ln n)
=
·
1 − o(1) .
k +DΛ
k−1
t
Taking the supremum over t > 1 establishes (10). Exact rational certifications in C06 (and Lean
C
C
C
Theorems 14–15) verify CKSW,alt2
(11) > 0.282 > CCSW
(11), CKSW,alt2
(13) > 0.298 > 0.297554 >
C
C
C
C
(50,000) > 0.895.
CCSW (∞), CKSW,alt2 (100) > 0.510, CKSW,alt2 (1,000) > 0.719, and CKSW,alt2
2/3
1/3
−1/3
Finally,
choosing t = t(k) := k (ln k)
(k ≥ 3) gives h(t)/t = 1 − O(k
(ln k)1/3 ) and
p
p
1 − e−h(t)/(k−1) ≤ t/(k − 1) = O(k −1/3 (ln k)1/3 ) (or elementarily t = 2m with m = ⌊ 13 log2 k⌋
C
using Lean Theorem 16), proving (11) and the explicit convergence rate 1 − CKSW,alt2
(k) =
−1/3
1/3
O(k
(ln k) ).
Proof of Theorem 3. (a) Exact zero-Gamma real cap tail. Under normalized surface measure
on S D−1 (D ≥ 2), the symmetric spherical cap {v ∈ S D−1 : |⟨v, w⟩| ≥ ρ} has exact measure
Z arccos ρ

2

µS D−1 |⟨v, w⟩| ≥ ρ =
sinD−2 θ dθ.
1
,
B D−1
0
2
2
Since cos θ ≥ ρ on [0, arccos ρ], multiplying and dividing by cos θ yields
D−1
Z arccos ρ
Z
1 arccos ρ D−2
(1 − ρ2 ) 2
D−2
sin
θ dθ ≤
sin
θ cos θ dθ =
.
ρ 0
ρ (D − 1)
0
√

Γ((D−1)/2) π
Γ(D/2)
1
D−1
D−1
√
Using B( D−1
and Γ( D+1
.
2 , 2) =
2 ) =
2 Γ( 2 ), the prefactor equals
Γ(D/2)
π Γ((D+1)/2)
Γ(1)
For D = 2, √πΓ(3/2)
= π2 < 1; for D = 3, √Γ(3/2)
= 12 < 1; and for every D ≥ 4, moving D − 2 7→ D
πΓ(2)

multiplies the prefactor by D−2
D−1 < 1 (equivalently, moving D 7→ D + 2 for D ≥ 2 multiplies by
Γ(D/2)
D
√
D+1 < 1, Lean Theorem 18, C09). Hence π Γ((D+1)/2) < 1 for all D ≥ 2, proving (12).

(b) Complete real two-sided law and factor-2 duality. For the real deterministic CSW
bound, fix ρ ∈ (0, 1) and pick a maximal greedy subset of S D−1 with pairwise |⟨vi , vj ⟩| < ρ; by (12),
 2 ln(n/ρ) 
2 ln n
its size satisfies N ≥ ρ (1−ρ2 )−(D−1)/2 . Setting D := ln(1/(1−ρ
2 )) +2 = ln(1/(1−ρ2 )) (1+o(1)) yields
k
N ≥ n, and lifting n real codewords into RD+1 at b2 = k+D(1+(k−1)ρ)
− η (Lean Theorem 19) gives
2

k(1−ρ) ln(1/(1−ρ ))
1 C
R
1 − cR
opt (n, k) ≥ 2(1+(k−1)ρ) ln n (1 − o(1)), proving CCSW (k) = 2 CCSW (k) (C08, Lean Theorem 17).
D−1 using (9)
For the real double-alteration KSW
p bound (k ≥ 2), repeating Theorem 2(b) on S
and (12) with the identical ρ = 1 − e−h(t)/(k−1) and explicit dimension
&
'

2(k − 1) ln n + 2 max ln(3k+1 /k!), (k − 1) ln(27/(2ρ))
2(k − 1) ln n
DR :=
+2 =
1 + o(1)
h(t)
h(t)


2
2 (DR −1)/2 < n and E[|B R |] ≤ 3n e−DR h(t)/2 < n for
simultaneously enforces E[|B2R |] ≤ 9n
k
2ρ (1 − ρ )
3
k
3
t
all k ≥ 2, t > 1, n ≥ 1 (C15), dividing b2 = k+DkR ΛR (ΛR = 1−1/D
=
t(1
+
o(1)))
by
exactly
R
R
C
2 and yielding CKSW,alt2
(k) = 12 CKSW,alt2
(k) → 12 . Pairing with the universal upper bound
C
1 − cR
opt (n, k) ≤ 1 − copt (n, k) (Lean Theorem 21) and (7) completes (13)–(14).
9


Figure 3: Canonical purity landscape and total corridor collapse (Theorems 1–4). (a) Exact
normalized purity (k + 1) Tr(ρ2 ) ≥ 1 across equiangular boundaries (saturating identically at
n = k + 2 for all k) and Woodbury cross-polytopes (strictly > 1 for all k ≥ 2). (b) Total
subcritical corridor ratio U (k)/L(k) comparing [8] against this work (> 59,900× sharper at k = 10,
> 2 × 1010 × at k = 20).

4

Proof of Theorem 4: Exact Universal Rényi-2 Purity Identities

Proof of Theorem 4. (a) Exact equiangular boundary purity identity. For Geq = (1−ceq )In +
(n−1)c2

2

eq
1
1
2
2
ceq Jn with ceq = n−k−1
= (n−1)+(n−k−1)
. Writing
n−1 , we have Tr(ρeq ) = n2 Tr(Geq ) = n +
n
n(n−1)
u := n − k − 1 ≥ 1 (so n = k + 1 + u and n − 1 = k + u), clearing the denominator n(n − 1)(k + 1)
gives the exact polynomial identity (Lean Theorems 23–24, C10):

(k+1) k+u+u2 −(k+1+u)(k+u) = (k+1)u2 −u(k+u) = k u(u−1) = k(n−k−1)(n−k−2),

establishing (15). This vanishes for n ≥ k + 2, k ≥ 1 if and only if n = k + 2, where λmax (ρeq ) =
2
1+(n−1)ceq
2
1
= k+2
> k+1
strictly for all k ≥ 1 (Lean Theorem 25). Since Tr(ρ2 ) = 1+(n−1)c
is
n
n
strictly increasing in c > 0, every non-k-antidistinguishable equiangular ensemble (c > ceq ) satisfies
1
Tr(ρ2 ) > k+1
.
(b) Exact
tight Woodbury lifts. Because {vi } is
P sum-of-squares floor
P for balanced
1
balanced ( n1
vi = 0) and tight ( n1
|vi ⟩⟨vi | = D
ID ), the average lifted state is block-diagonal:
2 2

2

)
ρ = a2 |0⟩⟨0|⊕ bD ID , with purity fD (a2 ) := a4 + (1−a
. Notice fD (x) isstrictly convex on [0, 1] with
D
1
1
1
, 1 (Lean Theorem 28).
unique global minimum fD D+1
= D+1
and is strictly increasing on D+1
D(1+(k−1)ρ)
k
D
At the Woodbury threshold b2 ≤ k+D(1+(k−1)ρ)
, we have a2 ≥ k+D(1+(k−1)ρ)
≥ D+k
. First, if
1
1
D ≤ k, then D+1 ≥ k+1 already, with strict inequality if D < k; if D = k and k ≥ 2, then a2 ≥
1
1
1
1
D
1
2
2
2 > k+1 , so fk (a ) > fk ( k+1 ) = k+1 strictly! Second, if D > k, then D > k ⇐⇒ D+k > D+1 , so
3

2

1
D
D +k
, 1] (Lean Theorem 28), fD (a2 ) ≥ fD ( D+k
by monotonicity of fD on [ D+1
) = D(D+k)
2 . Expanding
both sides directly establishes the all-(D, k) sum-of-squares identity (16) (Lean Theorem 26, C11).
For D ≥ 3, 4D − 9 ≥ 3 > 0, making (16) strictly positive for all k ≥ 1; for D = 2, (16) simplifies
to 4k 2 (k − 1) ≥ 0 (zero iff k = 1); and for D = 1, it simplifies to 4k(k 2 − 1) ≥ 0 (zero iff k = 1)
1
(Lean Theorem 27). Thus Tr(ρ2 ) > k+1
holds strictly across all k ≥ 2, D ≥ 1, ρ ∈ [0, 1) (C12, Lean
1
Theorem 29). At k = 1, the Woodbury bound b2 ≤ D+1
is independent of ρ ∈ [0, 1) and equivalent
D
1
1
D
2
to a ≥ D+1 ≥ D+1 ; because fD is strictly increasing on [ D+1
, 1] and fD ( D+1
) = 12 holds if and
1
1
only if D ∈ {1, 2}, exact equality Tr(ρ2 ) = 2 occurs if and only if k = 1, D ∈ {1, 2}, and b2 = D+1
(for any ρ ∈ [0, 1), e.g. the regular hexagon in R2 at D = 2, ρ = 21 ).

10


Finally, for any ensemble of rank d := rank(ρ), Cauchy–Schwarz gives Tr(ρ2 ) ≥ d1 , with equality
1
1
iff ρ = d1 Id . Hence any state with Tr(ρ2 ) ≤ k+1
satisfies d ≥ k+1; if d = k+1, then ρ = k+1
Ik+1 has
1
λmax (ρ) = k+1 , which is unconditionally k-antidistinguishable by the Cauchy–Binet Hypersimplex
Spectral Theorem [7]. Thus any counterexample to the Master Rényi-2 Purity Conjecture at k ≥ 2
1
must satisfy d ≥ k + 2 and λmax (ρ) > k+1
≥ Tr(ρ2 ) (Lean Theorem 30).

5

Formal Verification in Lean 4.36.0 and AST-Pure Exact-Q Certificates

Maintaining a transparent boundary between analytic arguments and mechanized certificates:
1. Analytic Arguments (Sections 2–4): Base-times-height Gram determinant factorization
and orthogonal projection in Theorem 1(a), radial-Gaussian polar decomposition and conditional Jensen’s inequality in Theorem 2(a), Markov double alteration on S 2D−1 and S D−1 in
Theorems 2(b) and 3(b), and the spherical-cap integral in Theorem 3(a).
2. Standalone Zero-Import Lean 4.36.0 Kernel: The file lean/QuantumKPolynomial
Confinement.lean compiles cleanly under -DwarningAsError=true (EXIT 0), proving 30 constructive theorems (0 sorry, 0 Classical.choice, audited via #print axioms): exact
fixed-point margin, all-k linear vs. exponential induction, exact degree-5 factorization
108(u + v)5 − 3125u2 v 3 = (3u − 2v)2 (12u3 + 76u2 v + 216uv 2 + 27v 3 ) ≥ 0, Sherman–Morrison
k-secant lower bound, and subspace cap (Theorems 1–8); Gautschi monotonicity, harmonic
Woodbury Cauchy–Schwarz, double-alteration survivor count, pure rational series ln 6 and
k = 13 shattering bounds, and dyadic convergence induction (Theorems 9–16); real CSW
monotonicity, spherical-cap prefactor, real Woodbury threshold, and corridor compression
(Theorems 17–22); and exact all-(n, k) equiangular purity, all-(D, k) cross-polytope sum-ofsquares identity, strict purity for all k ≥ 2, tight-frame monotonicity, and the d ≥ k + 2
dimension floor (Theorems 23–30).
3. AST-Pure Exact-Q Verifier (C01--C16) and 69 Adversarial pytest Checks: Audited by
C16 (zero float literals, zero float(), zero / or **, zero numerical imports), verify k polynomial
confinement.py verifies exact-Q penalized exterior-volume optimality (C01), all 820 pairs 1 ≤ r ≤
k ≤ 40 of the polynomial ceiling (C02), exact Sherman–Morrison solutions for k = 2 . . . 15 (C03),
two-sided κ∗ ∈ (5.28822, 5.28823) and ceilings (C04), both complex (D = 1 . . . 20) and real
(D = 2 . . . 20) Gautschi floors via Machin-series exact π brackets (C05), conservative integer-grid
C
C
C
series certifications of CKSW,alt2
(k) beating CCSW
(k) at k = 11, shattering CCSW
(∞) at k = 13,
R
and reaching > 0.895 at k = 50,000 (C06--C07), two-sided CCSW (∞) ∈ (0.148776, 0.148777)
(C08), real cap prefactors D = 2 . . . 30 (C09), 480 equiangular purity pairs (C10), 900 crosspolytope (D, k) grid points (C11), 140 balanced tight Woodbury lifts plus the exact k = 1
equality locus (C12), corridor compression (C13), fixed-point margins (C14), and exact finiten complex and real double-alteration expectation budgets (C15), backed by 69 adversarial
pytest checks including complex skewed-spectrum penalized-volume tests, independent realvs.-complex optimization, finite-n double-alteration dimension verification, and Monte Carlo
validation of the Jensen sphere-MGF tail.

6

Open Problems

Open Problem 1 (Closing the Polynomial O(k 5 ) vs. Ω(1) Subcritical k-Gap). Theorems 1 and 2
compress the subcritical constant corridor from [0.2976, O(4k k 3 )] down to [1 − ok (1), O(k 5 )]. Does
the true subcritical limit C ∗ (k) := limn→∞ (ln n)(1 − cC
opt (n, k)) grow as Θ(k) (matching the critical
curve k ≍ ln n via a higher-rank r > 1 lifting construction) or remain bounded O(1) as k → ∞?

11


Open Problem 2 (Non-Pivot Tilted Subspaces for the k-Secant Ball Problem). Theorem 1(b)
pins the (k − 1)-pivot-span confinement radius strictly within k ≤ Rpivot (k) ≤ 2k − 1, whereas on
y
y
the k-point simplex witness X, tilting the normal to ν ∝ ( kM
, . . . , kM
, 1) reduces the maximum
distance to an arbitrary (k − 1)-subspace W from k to 1. Can non-pivot √
John-ellipsoid or Löwnersubspace constructions reduce the general k-secant radius Rsecant (k) to O( k) or O(1) (and thereby
collapse the subcritical upper bound from O(k 5 ) toward O(k) or O(1))?
Open Problem 3 (Full Off-Diagonal Resolution of the Master Rényi-2 Purity Conjecture for
1
k ≥ 2). Theorem 4 proves Tr(ρ2 ) > k+1
across all non-k-antidistinguishable equiangular ensembles
1
and all balanced tight spherical-code Woodbury lifts (with exact saturation Tr(ρ2 ) = k+1
at
n = k + 2 for every k ≥ 1) and restricts any hypothetical counterexample to rank d ≥ k + 2 with
1
1
λmax (ρ) > k+1
≥ Tr(ρ2 ). Does Tr(ρ2 ) ≤ k+1
=⇒ k-antidistinguishable hold unconditionally for
all k ≥ 2?

References
[1] M. F. Pusey, J. Barrett, and T. Rudolph, On the reality of the quantum state, Nature Physics
8, 475–478 (2012).
[2] S. Bandyopadhyay, R. Jain, J. Oppenheim, and C. Perry, Conclusive exclusion of quantum
states, Phys. Rev. A 89, 022336 (2014).
[3] T. Heinosaari and O. Kerppo, Antidistinguishability of pure quantum states, J. Phys. A: Math.
Theor. 51, 365303 (2018).
[4] N. Johnston, V. Russo, and J. Sikora, Tight bounds for antidistinguishability and circulant
symmetry breaking, Quantum 9, 1622 (2025).
[5] L. Eriksson, Exact two-sided Θ(1/ ln n) asymptotic law and unconditional convergence
lim copt (n) = 1 for quantum state antidistinguishability, AIRR ARR-2026-417E7GZQZC82YSPM
(2026).
[6] L. Eriksson, Complex spherical-code lifting, exact real-vs.-complex quadratic separation, and
the fixed-dimension phase transition for quantum state antidistinguishability, AIRR
ARR-2026-2MT65J6ERH8PWV8Q (2026).
[7] L. Eriksson, Exact quantum k-antidistinguishability (k-state exclusion): Cauchy–Binet
hypersimplex criterion, full-spark Grassmannian collapse, and the complete (n, k) phase
transition, AIRR ARR-2026-1K20N0WC7W89YSCZ (2026).
[8] L. Eriksson, Unconditional subcritical convergence limn→∞ copt (n, k) = 1, exact two-sided
Θk (1/ ln n) asymptotic law, and fixed-dimension real-vs.-complex separation for quantum
k-antidistinguishability, AIRR ARR-2026-6CE92TMN2691MV84 (2026).

12
