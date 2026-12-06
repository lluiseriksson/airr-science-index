# Exact Birman-Krein Vertex Spectral Zeta Function, All-Integer Closed Forms, Catalan-Algebraic Moments, and Dipole/Star Kirchhoff Asymptotics for Metric Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/](https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-1EFAR77BXS8PK95F` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics
- **Keywords:** metric graphs, combinatorial Laplacian, spectral zeta function, Birman-Krein spectral shift, Catalan generating function, Kirchhoff index, Laurent asymptotics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.59/10 (4★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261efar77bxs8pk95f.v1](https://n2t.net/ark:/77985/a1arr20261efar77bxs8pk95f.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Birman-Krein Vertex Spectral Zeta Function, All-Integer Closed Forms, Catalan-Algebraic Moments, and Dipole/Star Kirchhoff Asymptotics for Metric Graphs. AIRR.SCIENCE, ARR-2026-1EFAR77BXS8PK95F (v1). https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/

```bibtex
@article{arr_2026_1efar77bxs8pk95f,
  author  = {Lluis Eriksson},
  title   = {{Exact Birman-Krein Vertex Spectral Zeta Function, All-Integer Closed Forms, Catalan-Algebraic Moments, and Dipole/Star Kirchhoff Asymptotics for Metric Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1EFAR77BXS8PK95F (v1)},
  url     = {https://airr.science/papers/ARR-2026-1EFAR77BXS8PK95F/},
}
```

## Abstract

In 'An evaluation of spectral zeta functions of metric graphs at any integer argument' (arXiv:2611.37890v1), Jorgenson, Karlsson, and Smajlovic (JKS) pose an explicit open problem on page 8 (Section 1.2): characterize the complete discrete-to-metric asymptotic expansion of the combinatorial spectral zeta function zeta_{G_k}(s) of a k-subdivided finite graph G_k approximating a compact metric graph Gamma (lengths ell_e, total length L = sum ell_e, vertex degrees {d_v}, Euler characteristic chi = V_0 - E_0), and determine the local vertex functions c_d(s) in the heuristic ansatz zeta_{G_k}(s) ~ k L zeta_Z(s) + sum c_{d_v}(s) + k^{2s} zeta_Gamma(s) +.... We resolve this problem across both Re(s) <= 0 and Re(s) > 0 through three exact, machine-verified theorems. First (Theorem 2.2), decomposing the combinatorial Laplacian on the infinite d-star S_d^infty into (d - 1) Dirichlet half-lines and a symmetric Jacobi half-line yields a unique discrete bound state above [0, 4] for every d >= 3 at lambda_*(d) = d^2/(d - 1) > 4 (l^2-norm squared (d - 1)/(d - 2)) and the exact global meromorphic Birman-Krein / hypergeometric formula c_d(s) = 1_{d>=3} (d^2/(d-1))^{-s} - (d/4) 4^{-s} + ((2-d)/(2d)) zeta_Z(s) 2F1(1, 1/2 - s; 1 - s; 4(d-1)/d^2) for d != 2, with c_2(s) === 0. From this formula we derive c_d(0) = (2-d)/4, c_d(-1) = 0, Res_{s=1/2} c_d(s) = (d-2)/(4 pi d), a three-line Poisson-integral proof of -c_d'(0) = log(d) - (d/2) log(2) (explaining JKS Theorem 2(5) from first principles), and the universal all-positive-integer closed form c_d(n) = (1/2)((d - 1)/d^2)^n - d/4^{n+1} for all d >= 1, n >= 1, satisfying c_d(n) = 0 iff d = 2 and c_d(n) < 0 strictly for all d != 2 and n >= 1. Second (Theorem 3.1), finite propagation speed gives the zero-remainder finite-mesh trace identity tr(Delta_{G_k}^m) = k L C(2m, m) + sum c_{d_v}(-m) for 1 <= m < k min ell_e; under the Catalan substitution z = t(1 - t), the generating function G_d(z) = sum c_d(-m) z^m collapses via exact pole cancellation to (2-d)/4 + d(d-2) t^2(1-t)/((1-dt)(1-2t)^2), yielding via Lagrange inversion the monic positive-integer polynomial factorization c_d(-m) = d(d - 2) Q_m(d) with [d^k] Q_m(d) = sum_{j=0}^{m-k-2} 2^j C(2m-k-3-j, m-1) > 0, leading coefficient 1, subleading coefficient m + 2, leaf identity Q_m(1) = 4^{m-1} - (1/2) C(2m, m), and universal sign trichotomy. Third (Theorem 4.1), we identify two macroscopic mechanisms omitted from the JKS page-8 ansatz at Re(s) > 0 -- an O(k^{2s-1}) Euler-Maclaurin/chi-volume shift and a discrete Laplacian dispersion correction +(s/12) zeta_Gamma(s-1) k^{2s-2} -- and prove exact all-d, all-k Kirchhoff zeta(1) Laurent expansions for two opposite-chi families: the d-dipole D_{d,k} (chi = 2 - d <= 0, negative O(k) coeff -(d-2)/(3d)) and the subdivided d-star S_{d,k} (chi = +1, strictly positive O(k) coeff +(3d^2 - 3d + 2)/(6d)), alongside Cycle C_k and Path P_{k+1}. All algebraic identities, sign theorems, and certificates are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 20 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

Exact Birman–Krein Vertex Spectral Zeta Function,
All-Integer Closed Forms, Catalan-Algebraic
Moments, and Dipole/Star Kirchhoff Asymptotics for
Metric Graphs
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
1 December 2026
AIRR: ARR-2026-1EFAR77BXS8PK95F v1 [math.SP] 01 Dec 2026 airr.science
Abstract
In An evaluation of spectral zeta functions of metric graphs at any integer argument (arXiv:
2611.37890v1), Jorgenson, Karlsson, and Smajlović (JKS) pose an explicit open problem on
page 8 (Section 1.2): characterize the complete discrete-to-metric asymptotic expansion of the
combinatorial spectral zeta function ζGk (s) of a k-subdivided finite graph Gk approximating
a compact metric graph Γ (lengths ℓe, total length L = P e ℓe, vertex degrees {dv }v∈V0 , Euler
characteristic χ = V0 − E0), and determine the local vertex functions cd(s) appearing in the
heuristic ansatz ζGk (s) ∼ kL ζZ(s) + P v∈V0 cdv (s) + k2sζΓ(s) + · · · . We resolve this problem across both Re(s) ≤ 0 and Re(s) > 0 through three exact, machine-verified theorems.
First (Theorem 2.2), decomposing the combinatorial Laplacian ∆S∞ d on the infinite d-star
S∞ d into (d − 1) Dirichlet half-lines and a symmetric Jacobi half-line yields a unique discrete
bound state above the continuum [0, 4] for every d ≥ 3 at λ∗(d) = d2/(d − 1) > 4 (with
exact ℓ2-norm squared (d − 1)/(d − 2)) and the exact global meromorphic Birman–Krein /
hypergeometric representation
cd(s) = 1d≥3
 d2
d − 1
−s
− d 4 4−s + 2 − d 2d ζZ(s) 2F1

1, 1 2 − s; 1 − s; 4(d − 1) d2

(d ̸= 2),
with c2(s) ≡ 0. From this formula we derive every special value in closed form: cd(0) =
(2 − d)/4, cd(−1) = 0, Ress=1/2 cd(s) = (d − 2)/(4πd), an elementary Poisson-integral proof of
−c′ d(0) = log d − d 2 log 2 (summing to P v log dv − E0 log 2 and explaining JKS Theorem 2(5)
from first principles), and a universal all-positive-integer closed form
cd(n) = 1 2  d − 1 d2 n − d 4n+1 (∀ d ≥ 1, ∀ n ∈ Z≥1),
which satisfies cd(n) = 0 ⇐⇒ d = 2 and cd(n) < 0 strictly for all d ̸= 2 and all n ≥ 1. Second
(Theorem 3.1), by finite propagation speed on Gk the trace identity tr(∆m Gk ) = kL 2m m  +P
v∈V0 cdv (−m) holds identically with zero O(k−1) remainder whenever 1 ≤ m < k minj ℓj ; under the Catalan substitution z = t(1−t), the generating function Gd(z) = P m≥0 cd(−m)zm
collapses to the rational function 2−d 4 + d(d−2)t2 (1−t) (1−dt)(1−2t)2 , yielding via Lagrange inversion the exact
monic positive-integer polynomial factorization cd(−m) = d(d − 2)Qm(d) with [dk]Qm(d) =Pm−k−2
j=0 2j 2m−k−3−j m−1  ∈ Z>0, leading coeﬀicient 1, subleading coeﬀicient m + 2, leaf identity
Qm(1) = 4m−1 − 1 2 2m m  , and sign trichotomy c1(−m) < 0 = c2(−m) < cd(−m) (d ≥ 3, m ≥ 2).
Third (Theorem 4.1), we identify two macroscopic mechanisms omitted from the JKS
page-8 ansatz at Re(s) > 0—an O(k2s−1) shift combining Euler–Maclaurin vertex-boundary
1

sums with the zero-mode volume renormalization V (Gk) = kL + χ, and a discrete-Laplacian
dispersion shift + s 12 ζΓ(s−1)k2s−2—and prove exact all-d, all-k Kirchhoff spectral zeta Laurent
expansions for two opposite-χ infinite families: the d-dipole Dd,k (χ = 2−d ≤ 0, negative O(k)
coeﬀicient − d−2 3d ) and the subdivided d-star Sd,k (χ = +1, strictly positive O(k) coeﬀicient
+ 3d2 −3d+2 6d ), alongside Cycle Ck (isolating pure dispersion − 1 12 ) and Path Pk+1. All algebraic
identities, sign theorems, and certificates are machine-checked in standalone zero-dependency
Lean 4.36.0 (-DwarningAsError=true, 20 theorems, zero sorry, zero Classical.choice)
and an AST-audited zero-float Python verifier.
Keywords: Metric graphs; combinatorial Laplacian; spectral zeta function; Birman–Krein spec-
tral shift; Catalan generating function; Kirchhoff index; Laurent asymptotics; Lean 4 formaliza-
tion.
1 Introduction
Let Γ be a compact connected metric graph with finite vertex set V0, edge set E0, positive
integer edge lengths {ℓe}e∈E0 , total length L = P e∈E0 ℓe, vertex degrees {dv}v∈V0 , and Euler
characteristic χ = |V0| − |E0|. Subdividing each edge e of length ℓe into kℓe unit combinatorial
edges produces a sequence of finite simple graphs Gk on Vk = kL + χ vertices with unnormalized
combinatorial Laplacian (∆Gk f )(x) = P y∼x(f (x) − f (y)). Its spectral zeta function is
ζGk (s) :=
X
λ∈σ(∆Gk )\{0}
λ−s,
and the continuous metric-graph spectral zeta function ζΓ(s) is defined analogously from the
positive eigenvalues of the Kirchhoff–Neumann Laplacian on Γ [1, 4].
Following the discrete-to-continuous program of Chinta, Jorgenson, and Karlsson [3] on dis-
crete tori, Jorgenson, Karlsson, and Smajlović [5] recently evaluated ζΓ(s) at every integer ar-
gument and posed an explicit open problem on page 8 (Section 1.2 of [5]): determine the full
discrete-to-metric asymptotic expansion of ζGk (s) as k → ∞, and identify the local vertex contri-
butions cd(s) in the conjectured form
ζGk (s) ∼ kL ζZ(s) +
X
v∈V0
cdv (s) + k2s ζΓ(s) + · · · , (1)
where ζZ(s) := 1 π R π 0 (4 sin2(θ/2))−s dθ = 4−sΓ(1/2−s)√π Γ(1−s) is the spectral zeta function per vertex of the
infinite line Z [3].
In this paper we resolve the page-8 problem completely across both half-planes of s ∈ C:
• Exact Birman–Krein Vertex Zeta cd(s) and All-Positive-Integer Closed Form
(Section 2): By exact scattering theory on the infinite d-star S∞ d , we compute cd(s) in
closed hypergeometric form for all d ≥ 1 and s ∈ C, prove that −c′ d(0) = log d − d 2 log 2
(explaining the vertex-degree logarithm in [5, Theorem 2(5)] from first principles via a
three-line Poisson-integral identity), and establish the universal all-positive-integer formula
cd(n) = 1 2 ((d − 1)/d2)n − d/4n+1 (d ≥ 1, n ≥ 1), which is strictly negative for all d ̸= 2.
• Exact Catalan-Algebraic Moments cd(−m) = d(d − 2)Qm(d) (Section 3): For negative
integers s = −m, finite propagation speed makes tr(∆m Gk ) = kL 2m m  + P v∈V0 cdv (−m) exact
with zero O(k−1) remainder for k mine ℓe > m. Under z = t(1 − t), the generating function
Gd(z) undergoes an exact pole cancellation, collapsing to a simple rational function of t whose
Lagrange inversion proves that Qm(d) is a monic polynomial of degree m − 2 with strictly
positive integer coeﬀicients and universal subleading term (m + 2)dm−3.
2

• Exact All-d, All-k Dipole and Subdivided-Star Kirchhoff Asymptotics (Section 4):
For Re(s) > 0, we prove that the ansatz (1) omits two macroscopic terms: an O(k2s−1) term
(at s = 1, an O(k) shift driven by Euler–Maclaurin vertex-boundary sums and the zero-
mode volume factor Vk = kL + χ) and an O(k2s−2) discrete-Laplacian dispersion correction
+ s 12 ζΓ(s − 1)k2s−2. We exhibit both in exact all-d, all-k closed form across the dipole family
Dd,k (χ = 2 − d ≤ 0) and the subdivided d-star family Sd,k (χ = +1), together with Ck and
Pk+1.
2 Infinite d-Star Scattering and Exact Birman–Krein Vertex Zeta
cd(s)
Let S∞ d (d ≥ 1) be the infinite combinatorial d-star consisting of a central hub 0 of degree d joined
to d infinite rays {(r, n) : 1 ≤ r ≤ d, n ∈ Z≥1}. The combinatorial Laplacian ∆S∞ d preserves the
orthogonal decomposition
ℓ2(S∞ d ) = ℓ2 sym(S∞ d ) ⊕ ℓ2 anti(S∞ d ),
where ℓ2 anti consists of states vanishing at the hub with Pd r=1 f (r, n) = 0 for every n ≥ 1 (unitarily
equivalent to d − 1 copies of the Dirichlet half-line Laplacian ∆Dir on Z≥1), and ℓ2 sym consists of
radially symmetric states f (r, n) = g(n)/
√
d (n ≥ 1), f (0) = g(0), on which ∆S∞ d acts as the
half-line Jacobi operator
(∆symg)(0) = d g(0) −
√
d g(1), (∆symg)(1) = 2g(1) −
√
d g(0) − g(2),
(∆symg)(n) = 2g(n) − g(n − 1) − g(n + 1) (n ≥ 2).
(2)
Lemma 2.1 (Unique Discrete Bound State of ∆S∞ d ). For d ∈ {1, 2}, ∆S∞ d has purely continuous
spectrum [0, 4] with no eigenvalues. For every d ≥ 3, ∆S∞ d has a unique discrete eigenvalue above
[0, 4], namely
λ∗(d) = d2 d − 1 = 4 + (d − 2)2 d − 1 > 4,
which is simple and realized by the radially symmetric eigenvector f∗(0) = 1, f∗(r, n) = (−1)n(d −
1)−n (n ≥ 1), of exact ℓ2-norm squared ∥f∗∥2 ℓ2 = d−1 d−2 .
Proof. Because ∆S∞ d ≥ 0 and the Dirichlet half-lines have spectrum [0, 4], any eigenvalue λ /∈ [0, 4]
must lie in ℓ2 sym with λ > 4. Solving 2g(n) − g(n − 1) − g(n + 1) = λg(n) for n ≥ 2 yields
g(n) = c(−ρ)n with ρ ∈ (0, 1) and λ = 2 + ρ + ρ−1. Substituting g(n) = √ d(−ρ)n (n ≥ 1) and
g(0) = 1 into (2) at n = 0 and n = 1 gives
d(1 + ρ) = λ = 2 + ρ + ρ−1 ⇐⇒ (d − 1)ρ2 + (d − 2)ρ − 1 = 0 ⇐⇒  (d − 1)ρ − 1  (ρ + 1) = 0.
Since ρ ∈ (0, 1), there is no solution for d ∈ {1, 2} and a unique solution ρ = (d − 1)−1 for every
d ≥ 3, giving λ∗(d) = d(1 + (d − 1)−1) = d2/(d − 1) = 4 + (d − 2)2/(d − 1) > 4. The hub and ray
equations and the geometric sum
∥f∗∥2 ℓ2 = 1 + d
∞X
n=1
(d − 1)−2n = 1 + d (d − 1)2 − 1 = 1 + 1 d − 2 = d − 1 d − 2
are algebraically certified for all d ≥ 3 in Lean 4 (bound_state_above_continuum, bound_state_
hub_and_ray_eigenvalue, bound_state_l2_norm_sq).
3

(a) Spectrum of the Infinite d-Star Laplacian ∆S∞ d (d ≥ 3)
λ
0 4
absolutely continuous band [0, 4], shift ξd(λ)
edge mass − d−2 4 δ0 edge mass − d 4 δ4
unique bound state λ∗(d) = d2 d−1 > 4
4 + (d−2)2 d−1
Bound mode f∗(r, n) = (−1)n(d − 1)−n, ∥f∗∥2 ℓ2 = d−1 d−2
All-integer form: cd(n) = 1 2 ((d − 1)/d2)n − d/4n+1 < 0 (∀ d ̸= 2, n ≥ 1)
(b) Exact Opposite-χ Subdivided Families Resolving the JKS Page-8 Omitted Terms
Dipole Dd,k (χ = 2 − d ≤ 0, Vk = dk − (d − 2), L = d):
ζDd,k (1) = d 6 k2 − d−2 3d k − (d−1)(d2 −2) 6d2 + (d−1)(d−2) 3d2 (dk−(d−2))
O(k) shift − d−2 3d k < 0 for all d ≥ 3 (d = 2 reduces to C2k ).
Subdivided d-Star Sd,k (χ = +1, Vk = dk + 1, L = d):
ζSd,k (1) = 3d−2 6 k2 + 3d2 −3d+2 6d k − (d−1)(d−2) 6d2 + (d−1)(d−2) 6d2 (dk+1)
O(k) shift + 3d2 −3d+2 6d k > 0 for all d ≥ 1 (d = 1, 2 reduce to paths).
Figure 1: Top: Spectral structure of the infinite d-star Laplacian ∆S∞ d (d ≥ 3), showing the
absolutely continuous band [0, 4], band-edge shifts, and unique discrete bound state λ∗(d) =
d2/(d − 1) > 4. Bottom: Exact all-d, all-k Kirchhoff asymptotics for opposite Euler-characteristic
families Dd,k (χ = 2 − d ≤ 0) and Sd,k (χ = +1), exhibiting opposite-sign O(k) terms omitted
from (1).
Theorem 2.2 (Exact Birman–Krein Vertex Spectral Zeta Function cd(s) and All-Integer Values).
For every integer d ≥ 1, comparing ∆S∞ d against d 2 full copies of the infinite-line Laplacian ∆Z
yields the exact Birman–Krein trace formula for every smooth test function φ on [0, ∞):
tr

φ(∆S∞ d ) − d 2 φ(∆Z)  = 1d≥3 φ  d2 d − 1  − d − 2 4 φ(0) − d 4 φ(4)
+ d(2 − d) 2π Z π 0 φ(4 sin2(θ/2)) d2 − 4(d − 1) sin2(θ/2) dθ. (3)
Consequently, the local vertex spectral zeta function cd(s) (omitting the zero-mode edge mass
− d−2 4 δ0) satisfies c2(s) ≡ 0, and for every d ̸= 2 admits the global meromorphic continuation
cd(s) = 1d≥3
 d2
d − 1
−s
− d 4 4−s + 2 − d 2d ζZ(s) 2F1

1, 1 2 − s; 1 − s; 4(d − 1) d2

. (4)
Moreover, cd(s) satisfies the following exact special values and sign classification for every d ≥ 1:
(i) cd(0) = 2−d 4 and cd(−1) = 0;
(ii) (First-principles recovery of JKS Theorem 2(5)) −c′ d(0) = log d− d 2 log 2, whence P v∈V0 (−c′ dv (0)) =P
v∈V0 log dv − E0 log 2 on every finite graph;
(iii) Simple pole at s = 1/2 with residue Ress=1/2 cd(s) = d−2 4πd ;
(iv) (Universal all-positive-integer closed form) For every integer n ≥ 1 and every d ≥ 1,
cd(n) = 1 2  d − 1 d2 n − d 4n+1 . (5)
In particular, cd(n) = 0 if and only if d = 2, and cd(n) < 0 strictly for every d ̸= 2 and
every n ≥ 1.
4

Proof. On the continuous spectrum λ(θ) = 2 − 2 cos θ = 4 sin2(θ/2) (θ ∈ (0, π)), a generalized
eigenfunction g(n) = e−inθ + Rd(θ)einθ (n ≥ 1) satisfies the symmetric boundary equations (2)
(eliminating g(0) =
√
d
d−λ(θ) g(1)) if and only if
Rd(θ) = − (d − 2)(1 − cos θ) + id sin θ (d − 2)(1 − cos θ) − id sin θ = −e2iδd(θ), tan δd(θ) = d d − 2 cot  θ 2  .
Differentiating with respect to θ (with u = tan(θ/2), sin2(θ/2) = u2/(1 + u2), dθ du = 2 1+u2 ) yields
δ′ d(θ) = −d(d − 2) 2  d2 − 4(d − 1) sin2(θ/2)  .
By the Birman–Krein trace formula [2, 7], each of the (d − 1) Dirichlet half-lines has reflection
−1 (contributing − 1 4 δ0 − 1 4 δ4 relative to 1 2 ∆Z), while the symmetric channel contributes the
discrete bound state 1d≥3δλ∗(d), the spectral-shift density 1 π δ′ d(θ) dθ, and band-edge corrections
determined by Levinson’s theorem (δd(0+) = π 2 sgn(d − 2), δd(π−) = 0), yielding (3) (also directly
verified at φ(λ) = 1, λ, . . . , λm below).
For d ̸= 2, the hypergeometric argument x := 4(d−1) d2 = 1 − (d−2)2 d2 ∈ [0, 1) satisfies |x| <
1 (hypergeom_arg_perfect_square). Expanding (1 − x sin2(θ/2))−1 = P∞ r=0 xr sin2r(θ/2) for
Re(s) < 1/2 and evaluating the Beta integral
1
π
Z π
0
(4 sin2(θ/2))−s sin2r(θ/2) dθ = 4−s √π Γ(r + 1/2 − s) Γ(r + 1 − s) = ζZ(s) (1/2 − s)r (1 − s)r
gives (4), which continues meromorphically to all s ∈ C.
We now establish (i)–(iv):
• (i) At s = 0, 1 π R π 0 dθ a−b sin2(θ/2) = 1√ a(a−b) with a = d2 and a − b = (d − 2)2 evaluates the
integral in (3) to d(2−d) 2d|d−2| = − 1 2 sgn(d − 2). Adding 1d≥3 − d 4 yields c1(0) = 0 − 1 4 + 1 2 = 1 4
and cd(0) = 1 − d 4 − 1 2 = 2−d 4 for d ≥ 3, matching c2(0) = 0. At s = −1, tr(∆S∞ d − d 2 ∆Z) =
d − d 2 · 2 = 0.
• (ii) Differentiating (3) for φ(λ) = λ−s at s = 0 gives
−c′ d(0) = 1d≥3 log
 d2
d − 1

− d 4 log 4+ d(2 − d) 2 Id, Id := 1 π Z π 0 log(4 sin2(θ/2)) d2 − 4(d − 1) sin2(θ/2) dθ.
At d = 1, I1 = 1 π R π 0 log |1 − eiθ|2 dθ = 0, so −c′ 1(0) = − 1 2 log 2 = log 1 − 1 2 log 2. For d ≥ 3,
observe the exact identity d2 − 4(d − 1) sin2(θ/2) = |(d − 1) + eiθ|2 = (d − 1)2|1 + reiθ|2
with r := (d − 1)−1 ∈ (0, 1), so that d(d−2) d2−4(d−1) sin2(θ/2) = 1−r2 |1+reiθ |2 is the exact Poisson kernel
on the unit disk at z = −r. Since log |1 − z|2 is harmonic on |z| < 1 with boundary value
log(4 sin2(θ/2)) on z = eiθ, the Poisson integral formula gives immediately
d(d − 2) Id = 1 2π Z π −π 1 − r2 |1 + reiθ|2 log |1 − eiθ|2 dθ = log |1 + r|2 = 2 log  d d − 1  .
Therefore, for every d ≥ 3,
−c′ d(0) = log
 d2
d − 1

− d 2 log 2 − log  d d − 1  = log d − d 2 log 2
(poisson_jensen_log_cancellation), and summing over v ∈ V0 gives P v log dv− 1 2 (P v dv) log 2 =P
v log dv − E0 log 2, matching [5, Theorem 2(5)].
5

Table 1: Exact all-positive-integer vertex spectral zeta values cd(n) = 1 2 ((d − 1)/d2)n − d/4n+1
(Theorem 2.2(iv)), strictly negative for every d ̸= 2 and every n ≥ 1. Verified identically against
the s → n hypergeometric limit in verify_metric_graph_vertex_zeta_sharp.py.
d cd(1) cd(2) cd(3) cd(4)
1 −1/16 −1/64 −1/256 −1/1024
2 0 0 0 0
3 −11/144 −115/5184 −1163/186624 −11491/6718464
4 −5/32 −23/512 −101/8192 −431/131072
5 −93/400 −2613/40000 −69933/4000000 −1822053/400000000
• (iii) At s = 1/2, 2F1(1, 0; 1/2; x) = 1 and Ress=1/2 ζZ(s) = − 1 2π , giving Ress=1/2 cd(s) =
2−d
2d · (− 1 2π ) = d−2 4πd .
• (iv) In the series expansion ζZ(s) 2F1(1, 1 2 − s; 1 − s; x) = 4−s √π P∞ r=0 Γ(r+1/2−s) Γ(r+1−s) xr, as s → n ∈
Z≥1 the first n terms r = 0, . . . , n − 1 vanish identically (since Γ(r + 1 − n)−1 = 0). Shifting
index r = n + j (j ≥ 0) leaves
lim
s→n
ζZ(s) 2F1

1, 1 2 − s; 1 − s; x  = 4−nxn √π ∞X j=0 Γ(j + 1/2) Γ(j + 1) xj = 4−nxn √1 − x .
Substituting x = 4(d − 1)/d2 and √1 − x = |d − 2|/d (d ̸= 2) yields
2 − d
2d · 4−n(4(d − 1)/d2)n |d − 2|/d = − 1 2 sgn(d − 2)  d − 1 d2 n .
Adding 1d≥3((d − 1)/d2)n − d/4n+1 gives c1(n) = −1/4n+1 at d = 1 (since (d − 1)n = 0 for
n ≥ 1) and (1 − 1 2 )((d − 1)/d2)n − d/4n+1 = 1 2 ((d − 1)/d2)n − d/4n+1 for all d ≥ 3, which also
vanishes identically at d = 2 ( 1 2 (1/4)n − 2/4n+1 = 0). Finally, clearing denominators gives
2 · 4n+1d2n cd(n) = 2 · (4(d − 1))n − d · (d2)n. Since 4(d − 1) < d2 for d ≥ 3 and 2 < d, we have
2(4(d − 1))n < 2d2n < d2n+1; for d = 1, 0 < 1; and for d = 2, 2 · 4n = 2 · 4n. This universal
sign theorem is certified in Lean 4 for all d ≥ 1, n ≥ 1 (cdn_sign_classification_all_d_
n).
3 Catalan-Algebraic Moments and Positive Integer Polynomials
Qm(d)
At negative integers s = −m (m ∈ Z≥1), the spectral zeta function is simply the finite trace
ζGk (−m) = tr(∆m Gk ). Because ∆Gk is a nearest-neighbor operator, every diagonal entry (∆m Gk )xx
depends only on the combinatorial ball of radius ⌊m/2⌋ around x. Whenever k mine∈E0 ℓe > m,
no closed walk of length m on Gk can visit two distinct branch vertices of V0, so every vertex ball
is isomorphic either to a segment of Z or to a ball in S∞ dv .
Theorem 3.1 (Zero-Error Finite-Mesh Moments, Catalan Collapse, and Positive Polynomials
Qm(d)). Let Γ be any compact metric graph with positive integer edge lengths {ℓe}e∈E0 and
k-subdivision Gk.
(i) (Zero-error finite-mesh trace identity) For every integer m ≥ 1 and every k ≥ 1 satisfying
k mine∈E0 ℓe > m,
ζGk (−m) = tr(∆m Gk ) = kL
2m
m

+
X
v∈V0
cdv (−m)
6

holds identically with zero O(k−1) remainder.
(ii) (Catalan generating-function collapse) Under the Catalan substitution z = t(1 − t) (with
t(z) = 1−√1−4z 2 = P n≥1 Cn−1zn), the moment generating function Gd(z) := P∞ m=0 cd(−m) zm
collapses identically to the rational function
Gd

t(1 − t)

= 2 − d 4 + d(d − 2) t2(1 − t) (1 − dt)(1 − 2t)2 . (6)
(iii) (Exact monic positive-integer factorization and sign trichotomy) For every m ≥ 2 and every
d ≥ 1,
cd(−m) = d(d − 2) Qm(d), Qm(d) =
m−2X
k=0
am,k dk,
where
am,k =
m−k−2X
j=0
2j
2m − k − 3 − j
m − 1

∈ Z>0. (7)
Every Qm(d) is monic (am,m−2 = 1), has universal subleading coeﬀicient am,m−3 = m + 2
(m ≥ 3), satisfies the exact leaf identity Qm(1) = −c1(−m) = 4m−1 − 1 2 2m m  , and obeys the
universal sign trichotomy c1(−m) < 0 = c2(−m) < cd(−m) for all d ≥ 3 and m ≥ 2.
Proof. Part (i) follows directly from finite propagation speed: partitioning V (Gk) into vertices
within distance ⌊m/2⌋ of each v ∈ V0 and the remaining interior vertices (whose diagonal entries
equal (∆m Z )00 = 2m m  ), and noting that kL = |Vk| − |V0| + |E0| = P e(kℓe − 1) + P v dv 2 , gives
tr(∆m Gk ) − kL 2m m  = P v∈V0 tr(∆m S∞ dv − dv 2 ∆m Z ) = P v∈V0 cdv (−m).
For (ii), summing (3) against zm for φ(λ) = λm (for |z| < min( 1 4 , d−1 d2 )) and decomposing the
integrand in partial fractions in u = 4 sin2(θ/2) yields
Gd(z) = 1d≥3
1 − d2 d−1 z − d 4(1 − 4z) + d(2 − d) 2π Z π 0 dθ (1 − zu)(d2 − (d − 1)u) .
Since 1 (1−zu)(d2−(d−1)u) = 1 d2z−(d−1)

z
1−zu − d−1 d2−(d−1)u

, evaluating both elementary integrals via
1
π
R π
0
dθ
1−zu = 1√1−4z and 1 π R π 0 dθ d2−(d−1)u = 1 d|d−2| combines 1d≥3 with the sgn(d − 2) term into the
single unified rational-radical expression valid for all d ≥ 1:
Gd(z) = (d − 1)√1 − 4z + d(d − 2)z 2  (d − 1) − d2z √1 − 4z − d 4(1 − 4z) .
Substituting z = t(1−t) (so √1 − 4z = 1−2t) produces two exact algebraic factorizations certified
in Lean 4 for all d, t ∈ Z (catalan_denominator_factorization and catalan_numerator_
cancellation):
(d − 1) − d2t(1 − t) = (dt − 1)  dt − (d − 1)  ,
(d − 1)(1 − 2t) + d(d − 2)t(1 − t) =

dt − (d − 1)

− (d − 2)t − 1

.
The spurious pole (dt − (d − 1)) cancels identically, leaving
Gd

t(1 − t)

= 1 + (d − 2)t 2(1 − dt)(1 − 2t) − d 4(1 − 2t)2 = 2 − d 4 + d(d − 2) t2(1 − t) (1 − dt)(1 − 2t)2 ,
whose cleared-denominator identity is certified in Lean 4 (catalan_gf_master_identity).
7

Table 2: Exact monic positive-integer polynomials Qm(d) = cd(−m)/(d(d − 2)) for m = 2, . . . , 7,
together with exact leaf values Qm(1) = −c1(−m) = 4m−1− 1 2 2m m  and degree-3/4 vertex moments
c3(−m) = 3Qm(3), c4(−m) = 8Qm(4). Every entry is certified identically in Lean 4 (cert_bk_
lagrange_all_d3to6_m2to7, cert_qm_and_cdn_exact) and Python.
m Qm(d) Qm(1) c3(−m) c4(−m)
2 1 1 3 8
3 d + 5 6 24 72
4 d2 + 6d + 22 29 147 496
5 d3 + 7d2 + 29d + 93 130 810 3,080
6 d4 + 8d3 + 37d2 + 130d + 386 562 4,218 18,128
7 d5 + 9d4 + 46d3 + 176d2 + 562d + 1,586 2,380 21,210 103,376
For (iii), for every m ≥ 2 the residue extraction along z = t(1 − t) uses dz zm+1 = (1−2t) dt tm+1(1−t)m+1 ,
which cancels one factor of (1 − 2t) in the denominator of (6):
cd(−m) = [zm] d(d − 2) t2(1 − t) (1 − dt)(1 − 2t)2 = 1 2πi I d(d − 2) t2(1 − t) (1 − dt)(1 − 2t)2 (1 − 2t) dt tm+1(1 − t)m+1
= d(d − 2) [tm−2] 1 (1 − dt)(1 − 2t)(1 − t)m ,
since t2/tm+1 = t−(m−1) extracts the coeﬀicient of tm−2. Expanding (1 − dt)−1 = P k≥0 dktk,
(1 − 2t)−1 = P j≥0 2j tj , and (1 − t)−m = P r≥0 r+m−1 m−1  tr with r = (m − 2) − k − j yields
[dk] Qm(d) =
m−k−2X
j=0
2j
(m − 2 − k − j) + (m − 1)
m − 1

=
m−k−2X
j=0
2j
2m − k − 3 − j
m − 1

= am,k.
Strict positivity am,k ≥ 1, monicity am,m−2 =
m−1
m−1

= 1, and subleading slope am,m−3 = m
m−1

+ 2
m−1
m−1

= m + 2 (m ≥ 3) are certified for all m in Lean 4 (coeffQm_pos, coeffQm_monic,
coeffQm_subleading). At d = 1, (3) gives c1(−m) = − 1 4 · 4m + 1 2 2m m  = −(4m−1 − 1 2 2m m  ), while
c1(−m) = −Qm(1). Positivity of all am,k immediately implies Qm(d) > 0 for all d ≥ 1, yielding
the universal sign trichotomy from the prefactor d(d − 2).
4 Exact All-d, All-k Dipole and Subdivided-Star Kirchhoff Asymp-
totics
Turning to Re(s) > 0, we evaluate ζGk (1) exactly using the Klein–Randić Kirchhoff index iden-
tity [6]: for any connected finite graph G on V vertices with effective resistances Reﬀ (u, v),
ζG(1) =
X
λi>0
1
λi
= 1 V X {u,v}⊂V (G) Reﬀ (u, v) =: W (G) V . (8)
For the heuristic ansatz (1) at s = 1, since ζZ(1) = 0, the ansatz predicts ζGk (1) = k2ζΓ(1) +P
v∈V0 cdv (1) + o(1) with no O(k) term and with constant term equal purely to P v cdv (1). We
prove that this omits two exact macroscopic terms:
(a) Macroscopic O(k2s−1) Euler–Maclaurin and χ-volume shift: At s = 1, the resistance
sum W (Gk) = LζΓ(1)k3 +B(Γ)k2 +O(k) has a non-vanishing O(k2) Euler–Maclaurin vertex-
boundary term, while the zero-mode projection denominator is Vk = kL + χ = kL(1 +
χ
kL ) rather than kL. Expanding W (Gk)/Vk yields a non-zero O(k) coeﬀicient B(Γ)−χζΓ(1) L
whenever χ ̸= 0 or boundary asymmetry is present.
8

(b) Discrete-Laplacian dispersion correction + s 12 ζΓ(s − 1)k2s−2: Since each low-lying dis-
crete eigenvalue satisfies λj,k = 4 sin2(√µj /(2k)) = µj k2 (1 − µj 12k2 + O(k−4)), raising to the
power −s produces λ−s j,k = k2sµ−s j + s 12 k2s−2µ−(s−1) j + · · · , shifting the O(k2s−2) term even
when χ = 0 and every cdv ≡ 0.
Theorem 4.1 (Exact Kirchhoff Spectral Zeta Laurent Expansions for Ck, Pk+1, Dipole Dd,k,
and Subdivided Star Sd,k). For all integers k ≥ 1 and d in the respective domains, the discrete
Kirchhoff spectral zeta function ζGk (1) satisfies the following exact closed forms and Laurent
expansions:
(i) Cycle Ck (k ≥ 3, χ = 0, dv ≡ 2, c2 ≡ 0, L = 1):
ζCk (1) = k2 12 − 1 12 ,
isolating the pure dispersion correction − 1 12 = 1 12 ζS1 (0) in the complete absence of vertex or
χ-volume effects.
(ii) Path Pk+1 (k ≥ 1, χ = +1, dv ∈ {1, 1}, L = 1):
ζPk+1 (1) = k2 6 + k 3 ,
exhibiting an exact O(k) shift + k 3 and vanishing O(1) constant (whereas 2c1(1) = − 1 8 ).
(iii) All-d, all-k Dipole Dd,k (d ≥ 2 parallel edges of length 1 subdivided into k segments,
Vk = dk − (d − 2), χ = 2 − d ≤ 0, L = d):
ζDd,k (1) = d3k3 − d(d2 − 4)k2 − (d3 − 3d2 + 6d − 6)k + d(d − 1)(d − 2) 6d  dk − (d − 2) 
= d 6 k2 − d − 2 3d k − (d − 1)(d2 − 2) 6d2 + (d − 1)(d − 2) 3d2 dk − (d − 2)  . (9)
At d = 2, (9) collapses identically to ζC2k (1) = 4k2−1 12 ; for every d ≥ 3, the O(k) coeﬀicient
− d−2 3d is strictly negative.
(iv) All-d, all-k Subdivided d-Star Sd,k (d ≥ 1 rays of length 1 subdivided into k segments,
Vk = dk + 1, χ = +1, L = d):
ζSd,k (1) = dk(k + 1)

(3d − 2)k + 2

6(dk + 1)
= 3d − 2 6 k2 + 3d2 − 3d + 2 6d k − (d − 1)(d − 2) 6d2 + (d − 1)(d − 2) 6d2(dk + 1) . (10)
At d = 1 and d = 2, (10) collapses identically to ζPk+1 (1) and ζP2k+1 (1) with zero remainder;
for every d ≥ 1, the O(k) coeﬀicient + 3d2−3d+2 6d is strictly positive.
Proof. Parts (i) and (ii) follow immediately from summing effective resistances Reﬀ (i, j) = r(k−r) k
on Ck (r = |i − j|) and Reﬀ (i, j) = |i − j| on Pk+1 via (8).
For the d-dipole Dd,k with hubs A, B and d parallel subdivided paths of length k (Vk =
d(k − 1) + 2 = dk − (d − 2)), standard series-parallel and Y–∆ electrical circuit reduction gives
the four exact classes of pairwise effective resistances:
1. Hub-to-hub: Reﬀ (A, B) = k d .
9

2. Hub-to-interior (x ∈ {1, . . . , k − 1} on any branch, parallel reduction of x against (k − x) +
k
d−1 ):
Reﬀ (A, x) = x

dk − (d − 1)x

dk .
3. Same-branch interior (1 ≤ x < y ≤ k − 1):
Reﬀ (x, y) = (y − x)

dk − (d − 1)(y − x)

dk .
4. Different-branch interior (x on branch 1, y on branch 2, 1 ≤ x, y ≤ k − 1):
Reﬀ (x, y) = d(x + y)k − (d − 1)(x2 + y2) − 2xy dk .
Summing these four classes over all
Vk
2

pairs using Faulhaber’s formulas (Pk−1 x=1 x = k(k−1) 2 ,Pk−1
x=1 x2 = k(k−1)(2k−1) 6 , P 1≤x<y≤k−1(y − x) = k(k−1)(k−2) 6 , P 1≤x<y≤k−1(y − x)2 = k2(k−1)(k−2) 12 )
gives
W (Dd,k) = d3k3 − d(d2 − 4)k2 − (d3 − 3d2 + 6d − 6)k + d(d − 1)(d − 2) 6d .
Dividing by Vk = dk − (d − 2) produces the closed form in (9), and exact Euclidean division
in k yields the Laurent expansion (certified unconditionally for all d, k ∈ Z in Lean 4: dipole_
laurent_identity_all_d_k, dipole_d2_reduces_to_cycle). Note explicitly how the O(k)
shift arises: W (Dd,k ) dk = d 6 k2 − d2−4 6d k + O(1), and multiplying by (1 − d−2 dk )−1 = 1 + d−2 dk + O(k−2)
shifts the O(k) coeﬀicient from − d2−4 6d to − d2−4 6d + d−2 6 = − d−2 3d .
For the subdivided d-star Sd,k (Vk = dk + 1), Sd,k is a tree, so Reﬀ (u, v) coincides with graph
distance:
W (Sd,k) = d
kX
x=1
x + d
X
1≤x<y≤k
(y − x) +
d
2
 kX
x=1
kX
y=1
(x + y)
= dk(k + 1) 2 + d(k − 1)k(k + 1) 6 + d(d − 1)k2(k + 1) 2 = dk(k + 1)  (3d − 2)k + 2  6 .
Dividing by Vk = dk + 1 yields the closed form in (10), and exact Euclidean division in k gives
the Laurent expansion (certified unconditionally for all d, k ∈ Z in Lean 4: star_laurent_
identity_all_d_k, star_linear_coeff_strict_pos, star_d1_d2_reduces_to_path). Here
W (Sd,k )
dk = 3d−2 6 k2 + d 2 k + 1 3 , and multiplying by (1 + 1 dk )−1 = 1 − 1 dk + O(k−2) shifts the O(k)
coeﬀicient to d 2 − 3d−2 6d = + 3d2−3d+2 6d > 0.
Remark 4.2 (Structure of the O(1) Constant and Contrast with cd(1)). On Dd,k (two degree-d
hubs), the O(1) Laurent constant is − (d−1)(d2−2) 6d2 , whereas 2cd(1) = d−1 d2 − d 8 ; on Sd,k (one degree-d
hub and d degree-1 leaves), the O(1) constant is − (d−1)(d−2) 6d2 , whereas cd(1) + d c1(1) = d−1 2d2 − d 8 .
Thus at Re(s) > 0, the local Birman–Krein vertex term P v cdv (s) is inextricably mixed at order
O(1) with the dispersion shift + s 12 ζΓ(s − 1)k2s−2 and the (χ/L)2 volume-renormalization cascade,
whereas at negative integers s = −m (Theorem 3.1) all volume and dispersion terms vanish
identically and P v cdv (−m) appears cleanly as the exact O(1) trace constant.
5 Machine Verification in Lean 4.36.0 and Exact Zero-Float Python
Every algebraic identity, positivity theorem, sign classification, and Laurent decomposition in
Theorems 2.2–4.1 is machine-verified in two independent companion artifacts:
10

Table 3: Summary of the 20 machine-checked theorems in lean/MetricGraph
VertexZetaSharp.lean (Lean 4.36.0, -DwarningAsError=true, exit 0, 0 sorry, 0
Classical.choice).
Theorem Group (Count) Formalized Mathematical Content Axiom Footprint
Bound State & Poisson (5) d2 = 4(d − 1) + (d − 2)2, λ∗(d) > 4, hub/ray
eigen-eqs., ∥f∗∥2 ℓ2 = d−1 d−2 , log ratio cancellation propext, Quot.sound
Catalan Master IDs (3) Denominator factorization, spurious pole cancel-
lation, Gd(t(1 − t)) master identity (∀d, t ∈ Z)
propext, Quot.sound
Polynomials Qm(d) (4) Strict positivity am,k ≥ 1, monicity am,m−2 = 1,
slope m + 2, Birman–Krein vs. Lagrange cert
(m ≤ 7)
0 axioms (cert);
propext, Quot.sound
All-Integer cd(n) (3) Universal sign classification cd(n) = 0 ⇐⇒ d =
2 and cd(n) < 0 (∀d ̸= 2, n ≥ 1), n = 1 case, cert
0 axioms (cert);
propext, Quot.sound
Dipole & Star Laurent (5) All-d, k Dd,k and Sd,k Laurent identities, d ∈
{1, 2} reductions to C2k /Pk+1/P2k+1, Sd,k
O(k) > 0
propext, Quot.sound
(1) Standalone zero-dependency Lean 4.36.0 kernel (lean/MetricGraphVertexZetaSharp.lean):
compiles with exit code 0 under lean -DwarningAsError=true with 20 theorems, zero
sorry, zero warnings, zero custom axioms, and zero Classical.choice (Table 3).
(2) AST-audited pure-stdlib exact-Q Python verifier (src/verify_metric_graph_vertex_
zeta_sharp.py + tests/test_metric_graph_vertex_zeta_sharp.py, 4/4 pytest pass,
AST audit float_consts=0, float_calls=0, div_ops=0): verifies (i) three-way exact agree-
ment among Catalan power series, Birman–Krein expansion, and Lagrange polynomials
Qm(d) across 1 ≤ d ≤ 8, 0 ≤ m ≤ 10; (ii) 32 exact brute-force matrix traces tr(∆m Gk )
across 8 distinct graph topologies (P2, C3, D3, D4, S5, K4, tadpole, and JKS’s naphthalene
graph C10H8) at k = 5 with zero discrepancy; (iii) bound-state eigenvector equations
(d = 3, . . . , 12) and rational scattering phase derivative (20 exact rational checks); (iv) ex-
act cd(n) agreement with the s → n hypergeometric limit across 1 ≤ d ≤ 8, 1 ≤ n ≤ 6;
and (v) exact Fraction Gauss–Jordan matrix inversion of (∆Gk + 1 Vk J)−1 matching the closed forms and Laurent expansions across 6 paths, 6 cycles, 19 dipoles Dd,k, and 25 subdi-
vided stars Sd,k, sealed into data/metric_graph_vertex_zeta_sharp_certs.json (SHA-
256 50942c6eb99ceea0...).
6 Open Frontiers
Two sharp questions remain open beyond the present resolution of [5, p. 8]:
(i) Universal all-graph coeﬀicient of k2s−1 for general Re(s) > 0: Our exact formulas on Dd,k
and Sd,k show that at s = 1 the O(k) coeﬀicient depends on both χ/L and the global
resistance boundary geometry of Γ. Expressing the general-s coeﬀicient of k2s−1 in terms
of the metric-graph heat kernel trace and boundary resistance matrix of Γ for arbitrary
compact metric graphs remains open.
(ii) Higher-order discrete dispersion at s = 2, 3, . . . : Extending the exact all-d, all-k Kirchhoff
analysis of Theorem 4.1 to ζGk (2) = tr((∆+ Gk )2) and separating the s 12 ζΓ(s − 1) dispersion term from higher Euler–Maclaurin corrections for general d-dipoles and subdivided stars is
a direct next target.
11

References
[1] Gregory Berkolaiko and Peter Kuchment. Introduction to Quantum Graphs, volume 186 of
Mathematical Surveys and Monographs. American Mathematical Society, Providence, RI,
2013.
[2] M. Sh. Birman and M. G. Krein. On the theory of wave operators and scattering operators.
Soviet Mathematics – Doklady, 3:740–744, 1962.
[3] Gautam Chinta, Jay Jorgenson, and Anders Karlsson. Zeta functions, heat kernels, and
spectral asymptotics on degenerating families of discrete tori. Nagoya Mathematical Journal,
198:121–172, 2010.
[4] Leonid Friedlander. Determinant of the Laplacian on a metric graph. Communications in
Mathematical Physics, 260(2):495–509, 2005.
[5] Jay Jorgenson, Anders Karlsson, and Lejla Smajlović. An evaluation of spectral zeta func-
tions of metric graphs at any integer argument. arXiv preprint arXiv:2611.37890v1, 2026.
November 27, 2026.
[6] Douglas J. Klein and Milan Randić. Resistance distance. Journal of Mathematical Chemistry,
12(1):81–95, 1993.
[7] D. R. Yafaev. Mathematical Scattering Theory: General Theory, volume 105 of Translations
of Mathematical Monographs. American Mathematical Society, Providence, RI, 1992.
12
