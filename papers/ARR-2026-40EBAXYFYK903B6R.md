# Exact Plaquette Chromatic Number, Prefix-Free Surface Entropy, and Certified Volume-Uniform String-Tension Lower Bounds for d-Dimensional SU(N) Wilson Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-40EBAXYFYK903B6R/](https://airr.science/papers/ARR-2026-40EBAXYFYK903B6R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-40EBAXYFYK903B6R/ARR-2026-40EBAXYFYK903B6R-v1.pdf](https://airr.science/papers/ARR-2026-40EBAXYFYK903B6R/ARR-2026-40EBAXYFYK903B6R-v1.pdf)
- **AIRR Identifier:** `ARR-2026-40EBAXYFYK903B6R` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, SU(N) gauge theory, Wilson loop area law, string tension, plaquette chromatic number, Kotecky-Preiss cluster expansion, t Hooft scaling, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.52/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24644536](https://doi.org/10.5281/zenodo.24644536) · **ARK:** [ark:/77985/a1arr202640ebaxyfyk903b6r.v1](https://n2t.net/ark:/77985/a1arr202640ebaxyfyk903b6r.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Plaquette Chromatic Number, Prefix-Free Surface Entropy, and Certified Volume-Uniform String-Tension Lower Bounds for d-Dimensional SU(N) Wilson Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-40EBAXYFYK903B6R (v1). https://airr.science/papers/ARR-2026-40EBAXYFYK903B6R/ https://doi.org/10.5281/zenodo.24644536

```bibtex
@article{arr_2026_40ebaxyfyk903b6r,
  author  = {Lluis Eriksson},
  title   = {{Exact Plaquette Chromatic Number, Prefix-Free Surface Entropy, and Certified Volume-Uniform String-Tension Lower Bounds for d-Dimensional SU(N) Wilson Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-40EBAXYFYK903B6R (v1)},
  url     = {https://airr.science/papers/ARR-2026-40EBAXYFYK903B6R/},
  doi     = {10.5281/zenodo.24644536},
}
```

## Abstract

We establish a sharp combinatorial-analytic framework for certifying volume-uniform Wilson-loop area-law confinement and explicit positive string-tension lower bounds sigma_rho(d, N, beta) > 0 in d-dimensional SU(N) Wilson lattice Yang-Mills theory (d >= 2, N >= 2). First, we prove that for every d >= 2 the plaquette-link adjacency graph G_plaq(Z^d) has exact chromatic number, fractional chromatic number, and clique number all equal to 2(d-1), by reducing plane-parity blocks to the cocktail-party graph K_{2,...,2} = K_{2d} \ F_0 and exhibiting its explicit round-robin 1-factorization. Second, partitioning arbitrary plaquette complexes into 2(d-1) link-disjoint classes yields an optimal L^{2(d-1)} Holder bound without reflection-positivity assumptions, cutting the coordinate-plane checkerboard exponent d(d-1) by d/2; for g_beta = w_beta/w_hat_0 - 1, kappa_d(N,beta) = ||g_beta||_{L^{2(d-1)}} obeys exact large-N 't Hooft 1/N-scaling and is evaluated rigorously to 120 digits via exact integer Pieri multiplicities V_k^{(N)}(0). Third, exploiting deg_S(e) >= 2 on interior links (|E(S) \ E(gamma)| <= 2|S|) via randomized prefix-free link-queue exploration cuts the surface entropy constant nearly in half to C_surf(d) = (4d-6)^{4d-6}/(4d-7)^{4d-7} (14.93 in 3D, 25.82 in 4D), combined with the sharp vacuum polymer floor |Y| >= 6 and half-degree Kotecky-Preiss pinning (8d-11)/2. Fourth, a five-line Z_N dual-column coboundary proof yields volume-uniform string tensions sigma_rho(d,N,beta) >= -ln(C_surf(d) kappa_d(N,beta)) - a_0 > 0 for every nonzero N-ality irrep, widening certified confinement thresholds by 5.13x in 4D SU(3) (beta <= 0.06219) up to 10.54x in 4D SU(6) (beta <= 0.12764) over classic L^infty bounds with universal 't Hooft scaling beta_conf(4,N)/N approx 0.0213. All 20 quantitative certificates and finite combinatorial theorems are mechanically verified in a standalone zero-import, zero-sorry, zero-Classical.choice Lean 4.36.0 kernel alongside 120-digit interval arithmetic.

## Full Text

AIRR.SCIENCE · ARR-2026-40EBAXYFYK903B6R v1 [Mathematical Physics] 29 Nov 2026
EXACT PLAQUETTE CHROMATIC NUMBER, PREFIX-FREE SURFACE
ENTROPY, AND CERTIFIED VOLUME-UNIFORM STRING-TENSION
LOWER BOUNDS FOR d-DIMENSIONAL SU(N) WILSON LATTICE
YANG–MILLS THEORY
LLUIS ERIKSSON
Abstract. We establish a sharp combinatorial-analytic framework for certifying volume-uniform
Wilson-loop area-law confinement and explicit positive string-tension lower bounds σρ(d, N, β) > 0
in d-dimensional SU(N) Wilson lattice Yang–Mills theory (d ≥2, N ≥2). Four results anchor the
analysis:
(1) Exact plaquette chromatic number of Zd: For every d ≥2, the plaquette-link adjacency graph
Gplaq(Zd) has exact chromatic number, fractional chromatic number, and clique number all
equal to χ(Gplaq(Zd)) = χf(Gplaq(Zd)) = ω(Gplaq(Zd)) = 2(d −1), proved in five lines by
reducing plane-parity blocks to the cocktail-party graph K2,...,2 = K2d \ F0 and exhibiting its
explicit round-robin 1-factorization.
(2) Optimal link-disjoint L2(d−1) Hölder bound and zero-quadrature Pieri evaluation: Partitioning
any plaquette complex Γ ⊂P(Λ) into 2(d −1) link-disjoint classes yields


 R Q
p∈Γ fp(Up) dU


≤Q
p∈Γ ∥fp∥L2(d−1) without reflection-positivity assumptions, cutting the coordinate-plane
checkerboard exponent d(d −1) by d/2. For gβ = wβ/ ˆw0 −1, κd(N, β) := ∥gβ∥L2(d−1) obeys
universal ’t Hooft 1/N-scaling and is evaluated rigorously to 120 digits via exact integer Pieri
multiplicities V (N)
k
(0) =
R
SU(N)(2 Re Tr U)k dU.
(3) Prefix-free double-counting surface entropy, |Y | ≥6 cube floor, and half-degree Kotecký–Preiss
cluster expansion: Exploiting degS(e) ≥2 on interior links (|E(S) \ E(γ)| ≤2|S|) via a
randomized prefix-free link-queue exploration cuts the surface entropy constant nearly in half
to Csurf(d) = (4d −6)4d−6/(4d −7)4d−7 (14.93 in 3D, 25.82 in 4D). Combining this with the
sharp vacuum polymer floor |Y | ≥6 and half-degree pinning (8d−11)/2 yields explicit cluster
convergence and ratio control.
(4) Five-line ZN dual-column area law and certified string tensions: For every representation ρ
of nonzero N-ality k(ρ) ∈{1, . . . , N −1} and every free-boundary box Λ ⊂Zd (and hence
the unique infinite-volume limit), σρ(d, N, β) ≥−ln(Csurf(d)κd(N, β)) −a0 > 0. This widens
certified confinement thresholds by 5.13× in 4D SU(3) (β ≤0.06219) up to 10.54× in 4D SU(6)
(β ≤0.12764) over classic L∞bounds, with universal ’t Hooft scaling βconf(4, N)/N ≈0.0213.
Analytical measure-theoretic and cluster-expansion proofs are given in Sections 2–5, while the uni-
versal K2,...,2 round-robin coloring identities, double-counting and cube-floor lemmas, ZN dual-
column coboundary cancellation, and all 20 quantitative string-tension certificates across d ∈
{3, 4, 5, 6} and N ∈{2, . . . , 6} are mechanically verified in a standalone zero-import, zero-sorry,
zero-Classical.choice Lean 4.36.0 kernel alongside 120-digit interval arithmetic.
1. Introduction and Honest Scope
Wilson’s area law [9] for rectangular R × T Wilson loops γR,T in representations ρ of nonzero
N-ality,
σρ(d, N, β) := lim inf
R,T→∞

−1
RT ln


⟨Wρ(γR,T )⟩β


> 0
(where the limit exists by Osterwalder–Schrader reflection positivity [7, 8]), is the canonical order
parameter of quark confinement in Euclidean SU(N) lattice Yang–Mills theory. Classic construc-
tive proofs via Osterwalder–Seiler character-polymer expansions [7, 8] and Kotecký–Preiss cluster
Date: November 29, 2026.
ORCID: 0009-0006-7494-9040 | editor@airr.science | CC-BY-4.0 / MIT | ARR-2026-40EBAXYFYK903B6R |
ym-string-tension-certs


2
LLUIS ERIKSSON
theory [6, 5] establish σρ(d, N, β) > 0 at suﬀiciently small coupling β > 0 uniformly in lattice
volume Λ ⊂Zd. Yet quantitatively, textbook bounds suffer from three simultaneous losses:
(1) bounding plaquette remainders gβ(U) := wβ(U)/ ˆw0(β) −1 in L∞(SU(N)) (∥gβ∥∞∼β)
destroys ’t Hooft 1/N-scaling (yielding N-independent thresholds βconf = O(1)), whereas
coordinate-plane checkerboard Hölder estimates [8] require the steep exponent Ld(d−1) (L12
in 4D, L30 in 6D);
(2) counting gauge surfaces S as unrestricted plaquette animals of maximum degree ∆plaq =
8d −12 inflates the combinatorial entropy constant to Cnaive(d) := (8d −13)8d−13/(8d −
14)8d−14 (50.28 in 4D), ignoring the Haar-zero constraint degS(e) ≥2 on interior links; and
(3) naive Kotecký–Preiss pinning counts each plaquette neighbor with weight 1, ignoring that
every valid vacuum polymer sharing a link with a plaquette q must contain at least two
plaquettes incident to that link.
The present paper—the fourth installment of our rigorous lattice Yang–Mills series following [4, 3,
2]—eliminates all three losses simultaneously through three self-contained structural theorems: the
exact plaquette chromatic number χ(Gplaq(Zd)) = 2(d −1) (Theorem 2.1), the resulting optimal
link-disjoint L2(d−1) Hölder bound with exact Pieri moment evaluation (Theorem 3.1), and the
prefix-free double-counting surface entropy Csurf(d) combined with the sharp |Y | ≥6 cube floor
and half-degree Kotecký–Preiss pinning (Theorem 4.1). Together with a five-line ZN dual-column
homology proof (Theorem 5.1), these results deliver explicit, volume-uniform string-tension lower
bounds across d ∈{3, 4, 5, 6} and N ∈{2, 3, 4, 5, 6}, widening certified confinement thresholds by
2.7×–10.5× over classic L∞bounds and 2.1×–2.8× over coordinate-plane checkerboard bounds.
Honest scope. All confinement and string-tension bounds in this paper hold in the strong-coupling
lattice regime at fixed lattice spacing a = 1 (specifically β ≤βconf(d, N), e.g., β ≤0.06219 for 4D
SU(3) pure lattice QCD and β ≤0.12764 for 4D SU(6)), uniformly in lattice volume Λ ⊂Zd with
free boundary conditions and therefore in the unique infinite-volume Gibbs limit Λ ↑Zd. While our
thresholds exhibit exact universal ’t Hooft N-scaling βconf(4, N) ≈0.0213 N, this paper does not
prove weak-coupling confinement (β →∞), the 4D continuum limit a →0, or the Clay Millennium
Yang–Mills Existence and Mass Gap problem.
2. Exact Plaquette Chromatic Number of Zd
Let d ≥2. Each unoriented unit link of Zd is uniquely indexed by (y, µ) ∈Zd × {0, . . . , d −1}
representing the edge connecting y to y +eµ. Each unoriented unit plaquette p ∈P(Zd) is uniquely
indexed by (x; µ, ν) with base vertex x ∈Zd and axis pair 0 ≤µ < ν ≤d −1; its four boundary
links are
E(p) =

(x, µ), (x + eν, µ), (x, ν), (x + eµ, ν)
	
.
(1)
Define the plaquette-link adjacency graph Gplaq(Zd) with vertex set P(Zd), where two distinct
plaquettes p, p′ ∈P(Zd) are adjacent (p ∼p′) if and only if E(p) ∩E(p′)̸ = ∅. Every link lies in
2(d−1) plaquettes forming a clique K2(d−1), so the clique number satisfies ω(Gplaq(Zd)) ≥2(d−1).
Theorem 2.1 (Exact plaquette chromatic number of Zd). For every integer d ≥2, the plaquette-
link adjacency graph Gplaq(Zd) has exact chromatic number, fractional chromatic number, and clique
number
χ
Gplaq(Zd)

= χf
Gplaq(Zd)

= ω
Gplaq(Zd)

= 2(d −1).
(2)
More explicitly, P(Zd) = F2(d−1)
c=1
Cc decomposes into 2(d −1) pairwise disjoint, 2-periodic color
classes Cc such that every Cc is pairwise link-disjoint and partitions 100% of all links of Zd.


EXACT PLAQUETTE CHROMATIC NUMBER AND CERTIFIED STRING-TENSION BOUNDS
3
Proof. Since each link belongs to a 2(d −1)-clique of plaquettes, χ ≥χf ≥ω ≥2(d −1). To prove
χ ≤2(d −1), define the 2d link-parity nodes
V2d := {0, . . . , d −1} × {0, 1},
and partition P(Zd) into the 4
d
2

= 2d(d −1) plane-parity blocks
B
(µ, ϵµ), (ν, ϵν)

:=

(x; µ, ν) ∈P(Zd) : xµ ≡ϵµ, xν ≡ϵν
(mod 2)
	
indexed by unordered pairs {(µ, ϵµ), (ν, ϵν)} ⊂V2d with µ̸ = ν, i.e., precisely the edge set of the
complete d-partite (cocktail-party) graph K2,2,...,2 on V2d.
Observe two exact properties of these blocks from (1):
(1) Intra-block link-disjointness: Two distinct plaquettes (x; µ, ν) and (x′; µ, ν) in the same
coordinate plane share a link if and only if x′ −x ∈{±eµ, ±eν}, which flips xµ mod 2 or
xν mod 2. Hence no two distinct plaquettes in the same block B(u, v) share a link.
(2) Exact link-parity footprint: For p = (x; µ, ν) ∈B((µ, ϵµ), (ν, ϵν)), both µ-links (x, µ) and
(x+eν, µ) satisfy yµ = xµ ≡ϵµ (mod 2), while both ν-links (x, ν) and (x+eµ, ν) satisfy yν =
xν ≡ϵν (mod 2). Moreover, as xν runs over integers ≡ϵν (mod 2), the pair {xν, xν + 1}
hits every integer exactly once, so B((µ, ϵµ), (ν, ϵν)) covers precisely all µ-links with yµ ≡ϵµ
(mod 2) and all ν-links with yν ≡ϵν (mod 2).
Consequently, two distinct blocks B(u, v) and B(u′, v′) share a link if and only if {u, v}∩{u′, v′}̸ = ∅.
Now identify V2d bijectively with Z2d−1 ∪{∞} via
ϕ(d −1, 0) = 0,
ϕ(d −1, 1) = ∞,
ϕ(µ, 0) = µ + 1,
ϕ(µ, 1) = (2d −1) −(µ + 1)
for 0 ≤µ ≤d −2. Consider the standard round-robin 1-factorization {Fc}2d−2
c=0
of K2d on Z2d−1 ∪
{∞}:
Fc :=

{c, ∞}
	
∪

{(c + k) mod (2d −1), (c −k) mod (2d −1)} : 1 ≤k ≤d −1
	
.
Because 2d −1 is odd and 2d ≡1 (mod 2d −1), every edge {a, b} ⊂Z2d−1 lies in the unique
matching Fc with c ≡d(a + b) (mod 2d −1), while {a, ∞} lies uniquely in Fa. In particular,
F0 =

{0, ∞}
	
∪

{µ + 1, (2d −1) −(µ + 1)} : 0 ≤µ ≤d −2
	
=

{ϕ(µ, 0), ϕ(µ, 1)} : 0 ≤µ ≤d −1
	
consists precisely of the d same-axis pairs missing from K2,2,...,2! Deleting F0 partitions K2,2,...,2
into the 2(d −1) edge-disjoint perfect matchings F1, . . . , F2d−2. Setting
Cc :=
[
{u,v}∈ϕ−1(Fc)
B(u, v)
1 ≤c ≤2(d −1)

partitions P(Zd) into 2(d −1) link-disjoint classes, each covering every link-parity node of V2d (and
hence 100% of all links of Zd) exactly once.
□
Remark 2.2 (Lean 4 mechanical verification of Theorem 2.1). Both universal modular matching
injectivity (rrColor_matching_injective) and F0-deletion
(same_axis_gets_color_zero) are proved for all d ≥2 in StringTensionCerts.lean, alongside
exhaustive decidable checks of all 2d(d −1) blocks for d ∈{2, 3, 4, 5, 6}.
3. Optimal Link-Disjoint L2(d−1) Hölder Bound and Exact Pieri Moments
Let G = SU(N) (N ≥2) with normalized Haar measure dU. On any finite box Λ ⊂Zd with
link set E(Λ) and plaquette set P(Λ), each link e ∈E(Λ) carries a matrix Ue ∈SU(N), and each


4
LLUIS ERIKSSON
oriented plaquette p ∈P(Λ) has boundary holonomy Up = Ue1Ue2U −1
e3 U −1
e4 . The Wilson plaquette
Boltzmann weight and its zero-mean normalized remainder are
wβ(U) := exp
 β
N Re Tr U

,
ˆw0(β) :=
Z
SU(N)
wβ(U) dU = ZSU(N)
 β
N

,
gβ(U) := wβ(U)
ˆw0(β) −1.
(3)
Theorem 3.1 (Optimal link-disjoint L2(d−1) Hölder bound and zero-quadrature Pieri evaluation).
Let d ≥2, N ≥2, and Λ ⊂Zd be any finite box.
(1) (Link-disjoint L2(d−1) Hölder inequality) For any subset of plaquettes Γ ⊂P(Λ) and any
family of measurable class functions {fp}p∈Γ ⊂L2(d−1)(SU(N)),


Z
GE(Λ)
Y
p∈Γ
fp(Up) dU


≤
Y
p∈Γ
∥fp∥L2(d−1)(SU(N)) .
(4)
In particular, with κd(N, β) := ∥gβ∥L2(d−1)(SU(N)), every polymer integral obeys


Z
GE(Λ)
Y
p∈Γ
gβ(Up) dU


≤κd(N, β)|Γ|
without requiring reflection symmetry or torus boundary conditions.
(2) (Exact binomial-Pieri evaluation with zero quadrature) For every m := d−1 ≥1 and β > 0
(t := β/N),
κd(N, β)2m =
2m
X
j=0
(−1)j
2m
j
ZSU(N)(jt)
ZSU(N)(t)j ,
(5)
where ZSU(N)(s) = P∞
k=0
V (N)
k
(0)
2kk! sk with exact nonnegative integer Pieri multiplicities
V (N)
k
(0) :=
Z
SU(N)
(2 Re Tr U)k dU = dim HomSU(N)

1, (N ⊕N)⊗k
∈Z≥0.
(6)
Truncating at any order K ≥1 yields the rigorous two-sided remainder enclosure
0 ≤ZSU(N)(s) −
K
X
k=0
V (N)
k
(0)
2kk!
sk ≤(Ns)K+1
(K + 1)! eNs
(s ≥0).
(7)
(3) (Exact weak-β asymptotic and universal ’t Hooft 1/N-scaling) As β →0+ at fixed N, d,
κd(N, β) =
V (N)
2(d−1)(0)

1
2(d−1)
2N
β + O(β2).
(8)
Moreover, by the Diaconis–Shahshahani complex-Gaussian limit [1], V (N)
2m (0) = (2m)!
m!
iden-
tically for every N > 2m (with an exact +2 determinant shift at N = 2m), yielding for
every fixed β > 0 the exact large-N ’t Hooft limit
lim
N→∞
N κd(N, β)
β
= 1
2
(2d −2)!
(d −1)!

1
2(d−1)

e.g., 1
2(120)1/6 ≈1.1105 in d = 4

.
(9)


EXACT PLAQUETTE CHROMATIC NUMBER AND CERTIFIED STRING-TENSION BOUNDS
5
Proof. (1) Partition Γ = F2(d−1)
c=1
Γc with Γc := Γ ∩Cc using Theorem 2.1. Applying the generalized
Hölder inequality with 2(d −1) equal exponents rc = 2(d −1) (P2(d−1)
c=1
r−1
c
= 1) gives


Z
GE(Λ)
Y
p∈Γ
fp(Up) dU


≤
2(d−1)
Y
c=1


Z
GE(Λ)
Y
p∈Γc
|fp(Up)|2(d−1) dU


1
2(d−1)
.
For each fixed color c, the plaquettes in Γc are pairwise link-disjoint. Choosing one distinguished
link ep ∈E(p) for each p ∈Γc, the map Uep 7→Up at fixed remaining links is Haar-preserving on
each coordinate independently, so the holonomies {Up : p ∈Γc} are mutually independent Haar-
distributed random matrices on SU(N).
Hence each color factor equals Q
p∈Γc ∥fp∥L2(d−1), and
taking the product over c = 1, . . . , 2(d −1) proves (4).
(2) Because 2m = 2(d −1) is even and gβ(U) is real, binomial expansion gives
κd(N, β)2m =
Z
SU(N)
wβ(U)
ˆw0(β) −1
2m
dU =
2m
X
j=0
(−1)2m−j
2m
j
R
SU(N) wβ(U)j dU
ˆw0(β)j
,
and wβ(U)j = exp(jt Re Tr U) yields (5).
Since 2 Re Tr U = Tr U + Tr U = χN⊕N(U), Schur
orthogonality yields (6), and every term in ZSU(N)(s) = P∞
k=0
V (N)
k
(0)
2kk! sk is nonnegative.
Since
|2 Re Tr U| ≤2N everywhere on SU(N), 0 ≤V (N)
k
(0) ≤(2N)k, giving
0 ≤
∞
X
k=K+1
V (N)
k
(0)
2kk!
sk ≤
∞
X
k=K+1
(Ns)k
k!
≤(Ns)K+1
(K + 1)! eNs,
which proves (7).
(3) Expanding gβ(U) = β
N Re Tr U + O(β2) uniformly on SU(N) gives
∥gβ∥L2m(SU(N)) = β
2N
 Z
SU(N)
(2 Re Tr U)2m dU
! 1
2m
+ O(β2),
proving (8). For N > 2m, no determinant relation det U = 1 can link a̸ = b with a + b = 2m, so
by [1]
Z
SU(N)
(Tr U)a(Tr U)b dU = δab a!,
whence V (N)
2m (0) =
2m
m

m! = (2m)!
m!
(at N = 2m, (a, b) = (2m, 0) and (0, 2m) each add 1, giving +2).
Moreover, at any fixed β > 0, setting X := Re Tr U and t := β/N →0 as N →∞, we have |tX| ≤β
and |etX −1 −tX| ≤1
2t2X2eβ pointwise. Since


X2

L2m(SU(N)) = 1
4(V (N)
4m (0))1/(2m) is independent
of N for all N > 4m and ˆw0(β) = 1 + O(t2) (via V (N)
2
(0) = 2 and 0 ≤ˆw0(β) −1 ≤1
2t2eβE[X2]),
we obtain ˆw0(β)−1wβ(U) −1 = tX + OL2m(t2), yielding (9).
□
4. Prefix-Free Double-Counting Surface Entropy and Half-Degree
Kotecký–Preiss Cluster Expansion
On a finite box Λ ⊂Zd (d ≥3), expand the normalized partition function via wβ(Up)/ ˆw0(β) =
1 + gβ(Up):
ZΛ(β) :=
Z
GE(Λ)
Y
p∈P(Λ)
1 + gβ(Up)

dU =
X
X⊂P(Λ)
Z
GE(Λ)
Y
p∈X
gβ(Up) dU.


6
LLUIS ERIKSSON
Decomposing each X into link-connected components Y1, . . . , Yr (incompatible iff E(Yi)∩E(Yj)̸ = ∅)
gives the abstract polymer partition function
ZΛ(β) =
X
{Y1,...,Yr}⊂G(Λ)
pairwise link-disjoint
r
Y
i=1
ζ(Yi),
ζ(Y ) :=
Z
GE(Y )
Y
p∈Y
gβ(Up) dU,
where G(Λ) denotes the family of non-empty link-connected subsets Y ⊂P(Λ) that are valid
vacuum polymers, meaning every link e ∈E(Y ) satisfies degY (e) := |{p ∈Y : e ∈E(p)}| ≥2 (if
any e ∈E(Y ) had degY (e) = 1, integrating over Ue would yield
R
gβ(U) dU = 0, so ζ(Y ) = 0).
Similarly, for a closed loop γ ⊂E(Λ), a finite set of plaquettes S ⊂P(Λ) is a valid gauge surface
anchored on γ if: (i) every link-connected component of S shares at least one link with γ, and
(ii) every interior link e ∈E(S) \ E(γ) satisfies degS(e) ≥2. Write S(Λ, γ) for the set of all valid
gauge surfaces anchored on γ.
Theorem 4.1 (Prefix-free surface entropy, cube floor |Y | ≥6, and half-degree Kotecký–Preiss).
Let d ≥3, N ≥2, and Λ ⊂Zd be any finite box. Define the prefix-free surface entropy constant
Csurf(d) := (4d −6)4d−6
(4d −7)4d−7 ,
u∗(d) :=
1
4d −7,
z∗(d) := Csurf(d)−1.
(10)
(1) (Prefix-free surface counting) Every S ∈S(Λ, γ) obeys |E(S) \ E(γ)| ≤2|S|, and for every
u > 0,
X
S∈S(Λ,γ)

u
(1 + u)4d−6
|S|
≤(1 + u)(2d−2)|E(γ)|.
(11)
In particular, at u = u∗(d), P
S∈S(Λ,γ) Csurf(d)−|S| ≤
1 +
1
4d−7
(2d−2)|E(γ)|.
(2) (Sharp vacuum polymer floor |Y | ≥6 and generating-function bound) Every valid vacuum
polymer Y ∈G(Λ) has |Y | ≥6 (attained by a unit 3-cube). Consequently, for every plaquette
p0 ∈P(Λ) and every z ∈(0, z∗(d)),
Φ(z) :=
X
Y ∈G(Λ)
p0∈Y
z|Y | ≤
1
4d −7
Csurf(d) z
6.
(12)
(3) (Half-degree Kotecký–Preiss cluster convergence and ratio bound) Let β > 0 and a0 > 0
satisfy Csurf(d) κd(N, β) ea0 < 1 and the half-degree Kotecký–Preiss inequality
8d −11
2(4d −7)

Csurf(d) κd(N, β) ea06
≤a0.
(13)
Then the pinned cluster sums and free-energy density |P(Λ)|−1 ln ZΛ(β) converge absolutely
and uniformly in Λ, ZΛ(β)̸ = 0, and for every finite loop γ ⊂E(Λ) and every S ∈S(Λ, γ),
setting S := {p ∈P(Λ) : E(p) ∩(E(γ) ∪E(S))̸ = ∅},


ZΛ\S(β)
ZΛ(β)


 ≤exp

a0 |S| + 2(d −1)
8d −11 a0 |E(γ)|

.
(14)
Proof. (1) For any S ∈S(Λ, γ), every interior link e ∈E(S) \ E(γ) has degS(e) ≥2, while every
plaquette has 4 links; double counting gives
2 |E(S) \ E(γ)| ≤
X
e∈E(S)\E(γ)
degS(e) ≤
X
e∈E(S)
degS(e) = 4 |S| =⇒|E(S) \ E(γ)| ≤2 |S|.
Fix a canonical total ordering on P(Λ) and E(Λ) and define a randomized breadth-first link-queue
exploration with parameter u > 0: initialize discovered plaquettes D := ∅, visited links V := E(γ),
and queue Q := list(E(γ)). While Q is non-empty, pop the front link e ∈Q, let Pcand(e) := {p ∈


EXACT PLAQUETTE CHROMATIC NUMBER AND CERTIFIED STRING-TENSION BOUNDS
7
P(Λ) \ D : e ∈E(p)} be the candidate undiscovered plaquettes incident to e, and independently
include each p ∈Pcand(e) in Ae ⊆Pcand(e) with probability
u
1+u (and exclude it with probability
1
1+u); then update D ←D ∪Ae and push all newly touched links e′ ∈S
p∈Ae E(p) \ V onto V and
Q in canonical order.
For any fixed S ∈S(Λ, γ), because every component of S touches E(γ), the deterministic replay
trajectory choosing Ae = S ∩Pcand(e) at every popped link e ∈V is a sub-event of {D = S} that
terminates with D = S, V = E(γ) ∪E(S), and P
e∈V |Ae| = |S|. Notice that me := |Pcand(e)| ≤
2d −2 for every e ∈E(γ), whereas for every e ∈E(S) \ E(γ), e entered Q via some already-
discovered parent plaquette in D, so me ≤2d −3. Hence the probability that the randomized
process outputs S satisfies
P(D = S) ≥
Y
e∈V
u|Ae|
(1 + u)me ≥
u|S|
(1 + u)(2d−2)|E(γ)|+(2d−3)|E(S)\E(γ)|
≥
u|S|
(1 + u)(2d−2)|E(γ)|+(4d−6)|S| .
Because the events {D = S} for distinct S ∈S(Λ, γ) are pairwise disjoint, P
S∈S(Λ,γ) P(D = S) ≤1,
which rearranges immediately to (11).
(2) Let Y ∈G(Λ) be non-empty, and pick any p1 ∈Y . Each of the four links of p1 must belong
to another plaquette of Y . Because two distinct unit plaquettes in Zd share at most one link, p1
must have four distinct neighbors p2, p3, p4, p5 ∈Y . Each neighbor pr (2 ≤r ≤5) shares one link
er ∈E(p1) with p1, has one opposite edge eopp
r
parallel to er at distance 1, and has two side edges
incident to the two endpoints of er. The four opposite edges eopp
2
, . . . , eopp
5
cannot coincide with any
side edge (their directions are perpendicular when meeting at a corner, and parallel side edges lie
on distinct lines), cannot coincide with each other (opposite edges of parallel er, es lie on distinct
unit-shifted lines since pr̸ = p1), and cannot lie in E(p1). Hence pairs among {p2, p3, p4, p5} can
share at most the 4 corner side-edge pairs (absorbing at most 8 of the 4 × 3 = 12 outer half-edges),
leaving at least 12−8 = 4 unmatched links that require at least one sixth plaquette p6 ∈Y (checked
in cube_floor_unmatched_edges). Thus |Y | ≥6.
Running the same randomized exploration initialized at D = {p0}, V = E(p0), Q = list(E(p0))
again embeds the deterministic replay trajectory inside {D = Y }, with me ≤2d −3 for every
link e ∈E(Y ) (since p0 ∈D already covers every link of E(p0)), P
e∈E(Y ) |Ae| = |Y | −1, and
|E(Y )| ≤2|Y |, yielding P(D = Y ) ≥u|Y |−1(1+u)−(4d−6)|Y | and hence P
p0∈Y (u/(1+u)4d−6)|Y | ≤u.
Setting u = u∗(d) gives P
p0∈Y z∗(d)|Y | ≤u∗(d), and for any z ∈(0, z∗(d)), factoring (z/z∗(d))|Y | ≤
(z/z∗(d))6 (since |Y | ≥6) proves (12).
(3) Fix any plaquette q ∈P(Λ) and let Nlink[q] := {p ∈P(Λ) : E(p) ∩E(q)̸ = ∅}; since two
distinct plaquettes share at most one link, |Nlink[q]| ≤1 + 4(2d −3) = 8d −11. Crucially, if a valid
vacuum polymer Y ∈G(Λ) shares a link e with q, then degY (e) ≥2 forces Y to contain at least
two distinct plaquettes in Nlink[q]. Therefore 1E(Y )∩E(q)̸=∅≤1
2
P
p∈Nlink[q] 1p∈Y , and similarly for
any link e ∈E(γ), 1e∈E(Y ) ≤1
2
P
p∋e 1p∈Y . Applying Theorem 3.1(1) (|ζ(Y )| ≤κd(N, β)|Y |), (12),
and (13) gives, for every q ∈P(Λ) and every e ∈E(γ),
X
Y ∈G(Λ)
E(Y )∩E(q)̸=∅
|ζ(Y )| ea0|Y | ≤8d −11
2
Φ
κd(N, β) ea0
≤a0,
(15)
X
Y ∈G(Λ)
e∈E(Y )
|ζ(Y )| ea0|Y | ≤2(d −1)
2
Φ
κd(N, β) ea0
≤2(d −1)
8d −11 a0.
(16)


8
LLUIS ERIKSSON
Summing (15) over q ∈Y0 confirms the Kotecký–Preiss condition [6, 5] P
Y ∼Y0 |ζ(Y )|ea0|Y | ≤a0|Y0|
for all Y0 ∈G(Λ). By Kotecký–Preiss cluster pinning, every Y ∈G(Λ) obeys P
C∋Y |ϕT (C)| ≤
|ζ(Y )|ea0|Y |. Letting W := {Y ∈G(Λ) : E(Y ) ∩(E(γ) ∪E(S))̸ = ∅},


ln ZΛ(β) −ln ZΛ\S(β)


 =


X
C: C∩W̸=∅
ϕT (C)


≤
X
Y ∈W
|ζ(Y )| ea0|Y | ≤a0|S| + 2(d −1)
8d −11 a0|E(γ)|
by (15)–(16). Exponentiating yields (14).
□
5. Five-Line ZN Dual-Column Area Law and Certified String Tension
Let Λ = Qd−1
µ=0([aµ, bµ] ∩Z) be any finite box in Zd (d ≥3) with free boundary conditions
containing the rectangular R×T Wilson loop γR,T := ∂([0, R]×[0, T]×{0}d−2) (so a0 ≤0 < R ≤b0,
a1 ≤0 < T ≤b1, and aµ ≤0 ≤bµ for µ ≥2). Let ρ ∈\
SU(N) be any irreducible representation
of nonzero N-ality k(ρ) ∈{1, . . . , N −1}, meaning ρ(zIN) = zk(ρ)Idρ for z := e2πi/N ∈ZN (in
particular, the fundamental quark representation ρ = N has k(N) = 1, dN = N).
Theorem 5.1 (Volume-uniform area law and certified string-tension lower bound). Let d ≥3,
N ≥2, and let β > 0 and a0 > 0 satisfy (13) together with
θ(d, N, β, a0) := Csurf(d) κd(N, β) ea0 < 1.
(17)
Then for every irreducible representation ρ ∈\
SU(N) of nonzero N-ality, every R, T ≥1, and every
free-boundary finite box Λ ⊂Zd containing γR,T ,


⟨Wρ(γR,T )⟩Λ,β


 ≤dρ
"
exp
2(d −1)
8d −11 a0

1 +
1
4d −7
2d−2#2(R+T)
· θ(d, N, β, a0)RT .
(18)
In particular, both uniformly in Λ and in the infinite-volume limit along free-boundary boxes Λ ↑Zd,
the physical string tension satisfies the explicit lower bound
σρ(d, N, β) := lim inf
R,T→∞

−1
RT ln


⟨Wρ(γR,T )⟩β


≥σcert(d, N, β, a0) := −ln
Csurf(d) κd(N, β)

−a0 > 0.
(19)
Proof. Expanding Q
p∈P(Λ)(1 + gβ(Up)) in the numerator of ⟨Wρ(γR,T )⟩Λ,β and isolating the union
S of all link-connected components sharing a link with γ = γR,T yields
⟨Wρ(γ)⟩Λ,β =
X
S∈S(Λ,γ)
ζρ(γ; S)
ZΛ\S(β)
ZΛ(β) ,
ζρ(γ; S) :=
Z
GE(Λ) χρ(Uγ)
Y
p∈S
gβ(Up) dU,
(20)
where any S containing an interior link e ∈E(S) \ E(γ) of degree 1 has ζρ(γ; S) = 0 by
R
gβ = 0.
Step 1 (Five-line ZN dual-column proof of |S| ≥RT). Fix any unit square q = (i, j) ∈{0, . . . , R−
1} × {0, . . . , T −1} inside the minimal rectangle bounded by γR,T , and define the finite link set
Cq :=
(i, y, x2, . . . , xd−1), 0

∈E(Λ) : a1 ≤y ≤j
	
.
Apply the Haar-preserving ZN center transformation Ue 7→zUe for e ∈Cq (leaving all links e /∈Cq
unchanged, where z = e2πi/N):
• Every (0, 1)-plaquette p = (x; 0, 1) ∈P(Λ) (a1 ≤x1 < b1) has bottom e0-link at y = x1 and
top e0-link at y = x1 + 1 with opposite orientation; their Cq-memberships fail to cancel if
and only if x0 = i and x1 = j (mechanically verified in dual_column_plaquette_iff).
• Every (0, µ)-plaquette (µ ≥2) has both e0-links at identical (x0, x1), so their factors z and
z−1 cancel identically. Every (µ, ν)-plaquette with 1 ≤µ < ν contains no e0-links.


EXACT PLAQUETTE CHROMATIC NUMBER AND CERTIFIED STRING-TENSION BOUNDS
9
• On γR,T , the bottom edge (y = 0, 0 ≤x0 < R) meets Cq in the single link ((i, 0, . . . , 0), 0)
since a1 ≤0 ≤j, whereas the top edge (y = T) misses Cq since j < T (verified in
dual_column_loop_hits_once), so χρ(UγR,T ) acquires the factor zk(ρ)̸ = 1.
Therefore, if S contains no plaquette in the column Pq := {(i, j, x2, . . . , xd−1; 0, 1) ∈P(Λ)}, then
ζρ(γ; S) = zk(ρ)ζρ(γ; S), forcing ζρ(γ; S) = 0. Because the RT columns {Pq} are pairwise disjoint,
every non-vanishing term in (20) satisfies |S| ≥RT.
Step 2 (Sharp area-law summation). Since |χρ(Uγ)| ≤dρ, Theorem 3.1(1) gives |ζρ(γ; S)| ≤
dρ κd(N, β)|S|. Combining this with Theorem 4.1(3) (Eq. (14)), |E(γR,T )| = 2(R + T), and the
condition |S| ≥RT yields


⟨Wρ(γR,T )⟩Λ,β


 ≤dρ exp
2(d −1)
8d −11 a0 · 2(R + T)

X
S∈S(Λ,γ)
|S|≥RT
κd(N, β) ea0|S|.
Writing
κdea0|S| = θ|S|Csurf(d)−|S| ≤θRT Csurf(d)−|S| (valid since θ < 1 and |S| ≥RT) and
applying Theorem 4.1(1) (Eq. (11) at u = u∗(d)) proves (18). Taking −1
RT ln(·) and sending R, T →
∞eliminates the prefactor dρ and the O(R + T) perimeter term, proving (19). Since Kotecký–
Preiss cluster convergence guarantees that limΛ↑Zd⟨Wρ(γR,T )⟩Λ,β exists uniquely, (18) and (19)
pass verbatim to the infinite-volume Gibbs state.
□
Remark 5.2 (Optimal confinement threshold βconf(d, N) and ’t Hooft N-scaling). Maximizing
a0e−6a0 in (13) at a0 = 1/6 yields the explicit suﬀicient confinement condition
κd(N, β) ≤
1
Csurf(d)

2(4d −7)
(8d −11) · 6e
1/6
(21)
(note that the resulting θ = Csurf(d)κde1/6 ≤
 2(4d−7)
6(8d−11)
1/6 < (1/6)1/6 < 0.742 < 1 automatically
satisfies (17) for every d ≥3!). By (9), the certified confinement threshold scales linearly with N
as βconf(d, N) = Θd(N) (specifically βconf(4, N) ≈0.0213 N in 4D).
6. Certified Quantitative Tables and Mechanized Lean 4 Verification
Tables 1–3 record the exact integer Pieri moments V (N)
k
(0), the quantitative comparison against
classic L∞and coordinate-plane Ld(d−1) checkerboard baselines across 11 pairs (d, N), and all 20
certified volume-uniform string-tension lower bounds produced by our 120-digit interval-arithmetic
certifier (src/python/certify_string_tension.py, mpmath.iv, 4/4 pytest tests passing, zero
special-function black boxes and zero numerical quadrature). For a clean controlled comparison in
Table 2, both baseline thresholds βL∞and βCB use the same |Y | ≥6 cube floor and a0 = 1/6 with
unrestricted animal entropy Cnaive(d) = (8d −13)8d−13/(8d −14)8d−14 and naive pinning weight
8d −11, solving ∥gβ∥∞≤Cnaive(d)−18d−14
(8d−11)·6e
1/6 and ∥gβ∥Ld(d−1) ≤Cnaive(d)−18d−14
(8d−11)·6e
1/6,
respectively. All displayed numerical inequalities use strict outward (directed) rounding so every
printed bound holds verbatim. Figure 1 illustrates the ’t Hooft threshold advantage in 4D and the
4D SU(3) certified string-tension curve σcert(β) across the expanded confinement window (while
Table 3 also lists the exact 2D benchmark σ2D = −ln rN(β)).
Mechanized Lean 4.36.0 Verification. Our standalone zero-import Lean 4.36.0 proof kernel
(src/lean/StringTensionCerts.lean, compiling cleanly with -DwarningAsError=true) mechan-
ically checks:
(1) the universal K2,2,...,2 round-robin 1-factorization identities for all d ≥2 (two_mul_d_mod,
rrColor_matching_injective, and same_axis_gets_color_zero), plus exhaustive decid-
able verification of all 2d(d −1) plane-parity blocks for d ∈{2, 3, 4, 5, 6};


10
LLUIS ERIKSSON
Table 1. Exact integer Pieri moments V (N)
k
(0) =
R
SU(N)(2 Re Tr U)k dU (k =
0, . . . , 8).
Notice exact agreement with the complex-Gaussian limit (2m)!/m! ∈
{1, 2, 12, 120, 1680} for 2m < N and the exact +2 determinant shift at k = N
(V (3)
3
= 2, V (4)
4
= 14, V (5)
5
= 2, V (6)
6
= 122).
Group
k = 0
k = 1
k = 2
k = 3
k = 4
k = 5
k = 6
k = 7
k = 8
SU(2)
1
0
4
0
32
0
320
0
3584
SU(3)
1
0
2
2
12
30
130
462
1946
SU(4)
1
0
2
0
14
0
168
0
2772
SU(5)
1
0
2
0
12
2
120
70
1680
SU(6)
1
0
2
0
12
0
122
0
1776
Table 2. Certified volume-uniform confinement threshold βconf(d, N) (Eq. (21))
compared against classic L∞+ naive animal (βL∞) and coordinate-plane Ld(d−1)
checkerboard + naive animal (βCB). All displayed numbers are strictly outwardly
rounded (Csurf ceiling; thresholds, gains, and β/N floor).
d
Group
Csurf(d) ≤
βL∞
βCB
βconf (ours)
Gain/L∞
Gain/CB
βconf/N
3
SU(2)
14.93
0.02090
0.03221
0.06768
3.23×
2.10×
0.03384
3
SU(3)
14.93
0.02086
0.05536
0.12678
6.07×
2.29×
0.04226
4
SU(2)
25.82
0.01211
0.01620
0.03625
2.99×
2.23×
0.01812
4
SU(3)
25.82
0.01210
0.02361
0.06219
5.13×
2.63×
0.02073
4
SU(4)
25.82
0.01210
0.03001
0.08067
6.66×
2.68×
0.02016
4
SU(5)
25.82
0.01209
0.03955
0.10635
8.79×
2.68×
0.02127
4
SU(6)
25.82
0.01209
0.04701
0.12764
10.54×
2.71×
0.02127
5
SU(2)
36.69
0.00853
0.01052
0.02416
2.83×
2.29×
0.01208
5
SU(3)
36.69
0.00852
0.01389
0.03867
4.53×
2.78×
0.01289
6
SU(2)
47.57
0.00658
0.00772
0.01791
2.71×
2.31×
0.00895
6
SU(3)
47.57
0.00658
0.00956
0.02720
4.13×
2.84×
0.00906
N
βconf(4, N)
2
3
4
5
6
0.03
0.06
0.09
0.12
0.14
Ours (K2,...,2)
−−L12 CB + naive
· · · L∞+ naive
(a) 4D ’t Hooft N-scaling of βconf(4, N)
β
σcert
0.01 0.02 0.03 0.04 0.05 0.06
0.5
1.0
1.5
2.0
2.5
βL∞
βCB
βconf
(b) 4D SU(3) certified string tension σcert(β)
Figure 1. Quantitative confinement advances in 4D SU(N) lattice Yang–Mills the-
ory. (a) Certified threshold βconf(4, N) versus N ∈{2, . . . , 6}, exhibiting universal
’t Hooft N-scaling (2.99×–10.54× over classic L∞bounds, 5.13× for SU(3), and
2.23×–2.71× over L12 checkerboard). (b) Certified 4D SU(3) string-tension lower
bound σcert(β) > 0 (dots mark the Table 3 certificates) across the expanded confine-
ment window.


EXACT PLAQUETTE CHROMATIC NUMBER AND CERTIFIED STRING-TENSION BOUNDS
11
Table 3. Twenty certified volume-uniform string-tension lower bounds σρ ≥σcert >
0 (Theorem 5.1), valid for all nonzero-N-ality irreps ρ, alongside the exact 2D bench-
mark σ2D = −ln rN(β) (strictly outwardly rounded).
d
Group
β
a0
κd(N, β) ≤
θ = Csurfκdea0 ≤
σρ ≥
Exact 2D σ2D
3
SU(2)
0.0200
1/1000
0.011893
0.17774
1.7274
5.2983
3
SU(2)
0.0500
1/50
0.029736
0.45292
0.7920
4.3821
3
SU(2)
0.0670
1/6
0.039852
0.70289
0.3525
4.0895
3
SU(3)
0.0400
1/1000
0.012499
0.18680
1.6777
6.1059
3
SU(3)
0.0900
1/50
0.028384
0.43232
0.8385
5.2908
3
SU(3)
0.1260
1/6
0.040007
0.70562
0.3486
4.9514
4
SU(2)
0.0150
1/1000
0.009808
0.25342
1.3727
5.5860
4
SU(2)
0.0360
1/6
0.023544
0.71791
0.3314
4.7105
4
SU(3)
0.0200
1/1000
0.007542
0.19485
1.6355
6.8007
4
SU(3)
0.0400
1/50
0.015162
0.39925
0.9181
6.1059
4
SU(3)
0.0500
1/20
0.019002
0.51560
0.6624
5.8819
4
SU(3)
0.0620
1/6
0.023636
0.72072
0.3275
5.6658
4
SU(4)
0.0800
1/6
0.023514
0.71699
0.3327
5.9914
4
SU(5)
0.1060
1/6
0.023631
0.72057
0.3277
6.1563
4
SU(6)
0.0600
1/100
0.011138
0.29037
1.2366
7.0900
4
SU(6)
0.1270
1/6
0.023592
0.71937
0.3293
6.3402
5
SU(2)
0.0240
1/6
0.016693
0.72350
0.3236
5.1160
5
SU(3)
0.0380
1/6
0.016512
0.71564
0.3345
6.1573
6
SU(2)
0.0170
1/6
0.012354
0.69415
0.3650
5.4608
6
SU(3)
0.0270
1/6
0.012919
0.72588
0.3203
6.5000
(2) the interior-link double-counting bound (interior_links_le_two_area), the vacuum cube
floor (cube_floor_unmatched_edges), and constructive ZN dual-column cancellation
(dual_column_plaquette_iff, dual_column_loop_hits_once); and
(3) all 20 quantitative string-tension certificates in Table 3, checking strict contraction θ < 1,
the half-degree Kotecký–Preiss inequality (13), and the exact rational exponential verifica-
tion θhi eσlo ≤1.
Running #print axioms confirms zero sorry and zero Classical.choice axioms across the entire
file.
Reproducibility and Code Availability
All verification artifacts are archived on AIRR (ARR-2026-40EBAXYFYK903B6R) and staged at
https://github.com/lluiseriksson/ym-string-tension-certs:
• Python 120-digit interval certifier: src/python/certify_string_tension.py;
• automated test suite (pytest): tests/test_string_tension.py;
• exported certificate bundle: certificates/string_tension_certs.json;
• standalone Lean 4.36.0 proof kernel: src/lean/StringTensionCerts.lean.
References
[1] Persi Diaconis and Mehrdad Shahshahani. On the eigenvalues of random matrices. Journal of Applied Probability,
31A:49–62, 1994.
[2] Lluis Eriksson. Exact reflection positivity, character diagonalization, riccati–bessel bounds, and all-coupling
transfer-matrix mass gaps for l-link SU(n) wilson cylinders and finite spatial-slab gauge theories. AIRR Record
ARR-2026-0P7ATP57G18YN90M v1, 2026.
[3] Lluis Eriksson. Extremal forward-forest gauge fixing, bakry–émery–weingarten wasserstein contraction, and strong-
coupling mass-gap thresholds for d-dimensional SU(n) wilson lattice yang–mills theory. AIRR Record ARR-2026-
641N51J0VR9NGAYK v1, 2026.
[4] Lluis Eriksson. One-factorization polymer bounds and sharp complex zero-free discs for d-dimensional SU(n)
wilson lattice yang–mills theory. AIRR Record ARR-2026-6B99M5B5GM89WV1B v1, 2026.


12
LLUIS ERIKSSON
[5] Sacha Friedli and Yvan Velenik. Statistical Mechanics of Lattice Systems: A Concrete Mathematical Introduction.
Cambridge University Press, Cambridge, 2017.
[6] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathe-
matical Physics, 103(3):491–498, 1986.
[7] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics, 110(2):440–471, 1978.
[8] Erhard Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical Mechanics,
volume 159 of Lecture Notes in Physics. Springer-Verlag, Berlin, 1982.
[9] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
The Eriksson Programme, Independent Mathematical Physics Research
Email address: editor@airr.science
